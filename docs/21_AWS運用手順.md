# AWS運用手順

AWS(東京リージョン)への構築、日常の運用、DBのバックアップと復元、既知の制約をまとめた手順書です。全体構成と設計判断は、[README](../README.md) を参照してください。

## 目次

1. [前提](#1-前提)
2. [構築](#2-構築)
3. [日常の運用](#3-日常の運用)
4. [DBのバックアップと復元](#4-dbのバックアップと復元)
5. [既知の制約](#5-既知の制約)

---

## 1. 前提

### 1.1 構成の要点

- EC2(Amazon Linux 2023)1台に、Docker Composeで `web`(Caddy)、`backend`(FastAPI)、`db`(PostgreSQL)を動かします。
- 使うときだけEC2を起動する運用です。起動から3時間後に、自動で停止します(止め忘れによる課金を防ぐため)。
- 起動のたびにIPアドレスが変わるため、DuckDNS(無料のDDNS)へ、起動時に新しいIPを通知します。
- 管理接続とデプロイは、SSHではなくSSM(Session Manager / Run Command)で行います。22番ポートの受信は許可していません。

### 1.2 必要なもの

| 必要なもの | 用途 |
|---|---|
| AWSアカウントと、管理用のIAMユーザー | Terraformの実行、コンソール操作。ルートユーザーは日常的に使わず、MFAを設定する |
| DuckDNSのアカウント、サブドメイン、トークン | EC2のIPを、固定の名前で引けるようにする |
| このリポジトリのGitHubアカウント | CI/CD(GitHub Actions) |

### 1.3 秘密情報の扱い

次の2つのファイルは、秘密情報を含むため、**サーバー上で手作業で作ります**。コードにも、Terraformの状態ファイルにも残さない、という意図的な設計です。

| ファイル | 内容 |
|---|---|
| `/home/ec2-user/inquiry-management/.env.docker` | DBのパスワード、サイトのドメイン、ECRのレジストリ |
| `/etc/duckdns.env` | DuckDNSのサブドメイン名とトークン |

---

## 2. 構築

### 2.1 全体の流れ

| 順 | 作業 | 実行する場所 |
|---|---|---|
| 1 | Terraformの状態用S3バケットを作る(最初に1回だけ) | CloudShell |
| 2 | Terraformで、AWSのインフラを作る | CloudShell |
| 3 | GitHubに、Actions用の設定を入れる | GitHub |
| 4 | ECRにイメージを作る(`main` へのpushでActionsを動かす) | GitHub |
| 5 | EC2に、秘密情報のファイルを置き、アプリを起動する | EC2(Session Manager) |

### 2.2 状態用S3バケットを作る(最初に1回だけ)

Terraformの状態ファイル(`terraform.tfstate`)は、S3に保存します。状態を預けるバケットは、Terraformでは作れません(保存先が先にないと、Terraform自体が動かないため)。そのため、最初に一度だけ、AWS CloudShellで次を実行します。

バケット名は世界で1つだけの名前にする必要があるので、ランダムな文字列を付けます。

```bash
BUCKET=inquiry-tfstate-$(openssl rand -hex 4)
echo $BUCKET   # 作成したバケット名を控える(次の手順で使う)

# バケットの作成(東京リージョン)
aws s3api create-bucket --bucket $BUCKET --region ap-northeast-1 \
  --create-bucket-configuration LocationConstraint=ap-northeast-1

# パブリックアクセスをすべてブロックする
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# バージョニングを有効にする(上書きしても、過去の版が残る)
aws s3api put-bucket-versioning --bucket $BUCKET \
  --versioning-configuration Status=Enabled
```

作成したバケット名は、`infra/backend.tf` の `bucket` に書き、コミットしてpushします。

- このバケットは **Terraformの管理外**です。そのため、`terraform destroy` を実行しても削除されません。
- 同時に実行しても状態が壊れないよう、`use_lockfile` を使っています。

### 2.3 Terraformでインフラを作る

Terraformは、AWS CloudShell(ブラウザ上のターミナル)から実行します。CloudShellは、ログイン中のIAMユーザーの権限で動くため、アクセスキーを発行する必要がありません。

コードの編集は、手元のPCで行い、GitHubにpushします。**CloudShellでは、取得して実行するだけ**です(GitHubやAWS上のコードを、直接編集しない運用です)。

```bash
git clone https://github.com/tarny778/inquiry-management.git ~/repo
cd ~/repo/infra
terraform init     # 状態の保存先(S3)に接続し、必要な部品を取得する
terraform plan     # 何を作る(変える・消す)予定かを表示する。何も変更しない
terraform apply    # 実際に作る
```

- `apply` の前に、`plan` の内容を必ず確認します。
- SSH鍵の登録や、自分のIPアドレスの指定は不要です。
- 作られるリソースの一覧は、[README](../README.md) の「インフラのコード化」を参照してください。

#### `user_data` が、EC2の初回起動時にやること

| 作業 | 補足 |
|---|---|
| Docker、Git、Docker Compose、buildx のインストール | |
| アプリのリポジトリを `/home/ec2-user/inquiry-management` に取得する | |
| 起動から一定時間(初期値は180分)後に、自動で停止する設定 | `auto-shutdown.service`(起動時に有効) |
| DuckDNSのドメインを新しいIPに更新する仕組み | `duckdns-update.service`。**`/etc/duckdns.env` があるときだけ動く** |
| 起動のたびに最新のイメージに更新する仕組み | `inquiry-deploy.service`。`scripts/deploy.sh` を実行する |

> `user_data` は、**初回起動時にしか実行されません**。さらに、`main.tf` の `ignore_changes` に `user_data` を入れているため、`user_data.sh.tftpl` を編集しても `plan` に差分が出ず、稼働中のEC2は置き換わりません。変更は、次にEC2を作り直したときに、初めて反映されます。
>
> 初回起動の時点では、`duckdns-update.service` と `inquiry-deploy.service` は「次回の起動から動くように登録(`enable`)」されるだけで、その場では実行されません。そのため、初回構築では、下記2.6のとおり、DNS更新を手動で実行します。

### 2.4 GitHubの設定

GitHub Actionsが動くために、リポジトリに次の設定が必要です。

| 種類 | 名前 | 内容 |
|---|---|---|
| Actions の Variables | `AWS_ROLE_ARN` | GitHub Actions用のIAMロール(`inquiry-github-actions`)のARN |
| Actions の Secrets | `E2E_TEST_PASSWORD` | CIのE2Eテストで使うアカウントのパスワード |

- ロールの引き受けは、**このリポジトリの `main` ブランチからだけ**に限定しています(`infra/github_oidc.tf` の `github_oidc_subject`)。別のリポジトリで構築するときは、この値を、そのリポジトリのものに変える必要があります。

### 2.5 ECRにイメージを作る

ECRにイメージが1つもない状態では、サーバーでの `deploy.sh` の `pull` が失敗します(取得先がないため)。サーバーを起動する前に、`main` へpushして、ActionsのCI、Deployを成功させ、ECRにイメージを作っておきます。EC2が停止中、または未起動の場合、Deployの「サーバーの更新」はスキップされます。

### 2.6 EC2の初期設定(Session Managerで接続)

AWSマネジメントコンソールからEC2を選択し、Session Managerで接続します。入ったあと、`sudo -iu ec2-user` で `ec2-user` に切り替えます。

#### 順序の考え方

守る必要があるのは、次の2点です。

- **`cloud-init` の完了後に作業を始める。** リポジトリの取得と、サービスの登録が、`user_data` で行われるため。
- **DNS更新(手順2)は、`deploy.sh`(手順4)より前に行う。** `deploy.sh` がCaddyを起動すると、Let's Encryptが証明書を取得しに来る。そのとき、ドメインが今のEC2のIPを指している必要があるため。

`.env.docker` と `/etc/duckdns.env` は、互いを参照しないので、作る順序は問いません(`deploy.sh` の実行前に、両方揃っていればよい)。

#### 手順

**1. `cloud-init` の完了を待つ**

```bash
sudo cloud-init status --wait
```

**2. `/etc/duckdns.env` を作り、DNS更新を実行する**

値だけを書きます(`<` `>` は付けない。シェルが読み込むファイルのため)。

```bash
sudo tee /etc/duckdns.env > /dev/null <<'EOF'
DUCKDNS_DOMAIN=サブドメイン名
DUCKDNS_TOKEN=トークン
EOF
sudo chmod 600 /etc/duckdns.env

# DNS更新を実行する(初回は、起動時に自動実行されていないため、手動で行う)
sudo systemctl start duckdns-update.service
sudo journalctl -u duckdns-update.service --no-pager -n 5   # OK と出れば成功
```

- `DUCKDNS_DOMAIN` には、`.duckdns.org` を除いたサブドメイン名を書きます。
- 2回目以降の起動では、`inquiry-deploy.service` が `duckdns-update.service` の後に動く設定のため、この手順は自動で行われます。

**3. `.env.docker` を作る**

```bash
cd /home/ec2-user/inquiry-management
cp .env.docker.example .env.docker   # 例ファイルがある場合
```

| 変数 | 内容 |
|---|---|
| `DOCKER_POSTGRES_PASSWORD` | DBのパスワード。`openssl rand -hex 16` で生成する。英数字だけにする(記号があると、URLとして読めなくなるため) |
| `DATABASE_URL` | 上と同じパスワードを含む接続先 |
| `SITE_ADDRESS` | DuckDNSのドメイン(例: `サブドメイン名.duckdns.org`) |
| `ECR_REGISTRY` | `<アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com` |

- 値だけを書きます(`<` `>` は付けない)。
- `.env.docker` は、Gitの管理外です。

**4. `deploy.sh` を実行する**

```bash
bash scripts/deploy.sh
```

ECRにログインし、イメージを取得して、コンテナを起動します。最後に `deploy OK` と出れば成功です。

**5. マイグレーションとアカウント登録**

```bash
# テーブルを作る(dbmate をコンテナで実行。DBがなければ作成される)
docker compose --env-file .env.docker -f compose.prod.yaml --profile tools run --rm migrate

# デモ用のアカウントを登録する(パスワードの入力を求められる)
docker compose --env-file .env.docker -f compose.prod.yaml exec backend python scripts/setup_demo_accounts.py
```

**6. 動作確認**

ブラウザで `https://<サブドメイン名>.duckdns.org` を開き、ログインできることを確認します。

---

## 3. 日常の運用

| やること | 内容 |
|---|---|
| 起動 | EC2を開始するだけです。起動時に、DNS更新(`duckdns-update`)、続いて `deploy.sh`(`inquiry-deploy`)が自動で動き、最新のイメージに更新されます |
| 停止 | 起動から3時間後に、自動で停止します。手動で止めてもかまいません。**停止前にDBのバックアップを取ります**([4章](#4-dbのバックアップと復元)) |
| デプロイ | `main` へのpushで自動実行されます。手動で行うときは、サーバーで `bash scripts/deploy.sh [タグ]` を実行します(タグを省略すると `latest`) |
| ロールバック | イメージはコミットSHAでタグ付けされているため、`bash scripts/deploy.sh <コミットSHA>` で、その版に戻せます |
| マイグレーション | 構築時と同じコマンドです(2.6の手順5) |
| 管理接続 | Session Manager(SSHは使いません) |

### デプロイの動き(Actions)

1. CIが `main` で成功すると、Deployのworkflowが始まる。
2. テストを通ったコミットを取得し、イメージをビルドして、ECRに保存する(コミットSHAと `latest` の2つのタグ)。
3. EC2が `running` なら、SSMの登録が完了する(`PingStatus=Online`)まで最大5分待ち、SSM経由で `deploy.sh` を実行する。
4. EC2が `running` 以外なら、更新をスキップする。次の起動時に、`inquiry-deploy` が最新のイメージに追いつく。

---

## 4. DBのバックアップと復元

DBは、EC2上のDockerボリューム(`postgres_data`)にあるため、**EC2を作り直すと消えます**。そのため、`pg_dump` で取ったダンプをS3に保存します。

- バックアップ用のバケットは、Terraform(`infra/s3_backup.tf`)で作成します。バージョニング、暗号化、公開ブロックを設定し、`db/` 配下は30日で期限切れになります。
- EC2のロールには、バックアップの書き込みと読み取りだけを付け、**削除は許可していません**。上書きされた旧版を取得する権限(`s3:GetObjectVersion`)も付けていません。通常の復元には現行の版で足り、旧版が必要になる場面は稀なため、その作業は管理者が手動で行う方針です(権限を広げるリスクとの兼ね合い)。
- バックアップは**手動実行**です(自動実行は未実装)。

### 4.1 バックアップ(EC2で実行)

```bash
bash scripts/backup.sh <バックアップ用バケット名>
```

バケット名は、CloudShellで `terraform output backup_bucket_name` を実行すると分かります。保存先のキーは、`db/<UTC時刻>.dump` です。

形式は `pg_dump` の custom 形式です。圧縮され、`pg_restore --list` で、復元せずに破損を検査できます。

### 4.2 復元(EC2で実行)

空のDBへ戻す想定です。次は、**本番DBに触れずに検証する手順**です。

```bash
compose=(docker compose --env-file .env.docker -f compose.prod.yaml)
BUCKET=<バケット名>
KEY=db/<戻したい時点>.dump

aws s3 cp "s3://${BUCKET}/${KEY}" /tmp/restore.dump
"${compose[@]}" exec -T db psql -U inquiry_app -d postgres -c 'CREATE DATABASE restore_test;'
"${compose[@]}" exec -T db pg_restore -U inquiry_app -d restore_test --no-owner < /tmp/restore.dump
```

確認後は、`DROP DATABASE restore_test;` と `rm /tmp/restore.dump` で片付けます。

### 4.3 検証した範囲

- S3のダンプから、別DB(`restore_test`)へ復元できた
- 全7テーブルの行数が、本番と一致した
- 問い合わせテーブルは、内容のハッシュ(md5)も一致した(日本語の文字列を含む)

### 4.4 検証していない範囲

- 「調査」「問い合わせ調査」テーブルの内容の一致(件数のみ確認)
- EC2を作り直した後の、新しいサーバーでの復元
- 本番DBそのものへの上書き復元

---

## 5. 既知の制約

作ってみて分かった弱点、設計上の限界です。**観測した事実**と、**設計から想定したこと**を区別して書いています。

| 項目 | 内容 | 影響・今後 |
|---|---|---|
| DBのバックアップは手動実行 | `scripts/backup.sh` を手で実行する。自動実行は未実装 | 実行を忘れると、直近の変更が失われる。自動停止の前や、EC2を作り直す前に実行する。自動化(systemd timer)は、`user_data` の変更を伴うため、次回の作り直し時に入れる予定 |
| バックアップは、ダンプを取った時点にしか戻せない | バックアップ間の変更は戻せない | 上と同じ |
| バックアップの保管場所 | 同じAWSアカウント・同じリージョンにある | リージョン障害や、アカウントへの侵害には弱い。常時稼働の本番では、別リージョンやアカウントへのコピーを検討する |
| 再構築後のEC2への復元は未検証 | 再構築すると、DBのデータと証明書は消える。DBは、事前に取ったバックアップから復元できる想定 | 4.4を参照 |
| ドメインに無料DDNS(DuckDNS)を使用 | 検証用の選択。無料で、EC2の起動ごとに変わるIPを、起動時の自動通知で追従させている。運営は個人で、可用性の保証はない。DuckDNSの障害時は、名前解決とLet's Encryptの証明書取得に影響する | 検証・デモ用途では実害はない。本番運用では、独自ドメインとRoute 53(またはElastic IP)の利用を想定している |
| 初回構築では、DNS更新を手動で実行する | `user_data` の時点では `/etc/duckdns.env` がなく、起動時のDNS更新は何もせず終わる | 2.6の手順2に含めている。2回目以降の起動では自動 |
| 初回構築の手作業 | `.env.docker` と `/etc/duckdns.env` は、秘密情報のため、手で置く | 意図した設計(コードにも状態にも残さない) |
| 再構築の手順 | `terraform apply -replace="aws_instance.this"` で、EC2を作り直して検証済み。`user_data` と手作業だけで、環境を再現できた | 作り直すと、DBのデータと証明書が消える |
| `user_data` の変更 | 初回起動時にしか実行されず、`ignore_changes` で `plan` にも出ない。変更は、EC2を作り直したときに初めて反映される | コードと実機が食い違う。反映前のコードは一度も動かしていないため、作り直しのときに初めて不具合が出る恐れがある。そのため、変更は作り直しのときにまとめて行い、事前に手動のバックアップと復元を確認する。ずれは `plan` では検出できない |
| OSのパッケージ更新は未実施 | AMIは、SSMのパブリックパラメーター(`al2023-ami-kernel-default-x86_64`)で、起動時の最新版を取得する。`ignore_changes` で更新を無視している。起動後は、初回のパッケージ導入以外に、OSの更新を行っていない(`dnf history` で確認、2026年12月) | 作り直すまで、起動時のAMIの版のまま。作り直しを前提とした運用にするには、バックアップの自動化と、新しいサーバーでの復元の検証が先に必要 |
| `main` ブランチの保護は未設定 | ブランチ保護もRulesetも設定していない(一人開発のため)。`main` に入ったコードは、CIを通れば、そのままデプロイされる | `main` が乗っ取られると、悪意のあるコードが、正規の経路でサーバーに届く。直接pushの禁止やレビュー必須などを検討する |
| 更新の順序(想定) | 連続してpushすると、CIの終了順が前後し、古いコミットのDeployが後から動く可能性がある。その場合、ECRの `latest` が古い版を指す、起動中のサーバーが古い版に更新される、といったことが起こりうる。GitHub Actionsには、複数のworkflowやジョブ全体を、push順に実行する仕組みがない。**コードから読み取った理論上の可能性で、実際には観測していない** | 対処案: Deployの冒頭で、自分のコミットが `main` の先頭かを確認し、違えばスキップする(実行順に依存しない設計) |
| Terraformの実行者の権限 | 実行者(IAMユーザー)は、グループ経由で `AdministratorAccess` を持つ | 構築時の権限は広く、実行時のロール(EC2、Actions)とは別。本番では、Terraform専用のロールに絞ることを検討する |
| IMDSのホップ数 | `http_tokens = "required"`(IMDSv2必須)はTerraformで指定している。ホップ数は指定しておらず、AL2023のAMIの既定値(2)のまま。コンテナの中からも、メタデータに届くことを実機で確認した(2026年12月) | コンテナはAWSのAPIを使っていない(コードと依存関係を検索して確認)ため、`http_put_response_hop_limit = 1` に絞る余地がある |
| 起動時は `latest` で動く | 起動時の更新は、ECRの `latest` タグを取得するため、どのコミットで動いているかが `.env.docker` から分からない | 動作には影響しない。ECRの `latest` が指すコミットを調べる形に改良できる |
| 起動直後のpush(想定) | 起動直後、SSMへの登録が済む前にpushすると、更新の指示が失敗する可能性がある。**設計上の想定で、実際の失敗は観測していない**。登録完了(`PingStatus=Online`)を最大5分待つステップを追加した。通常ケースでの動作は確認済み。登録前の状態は、再現を試みたが再現できず、未確認 | 待機が5分を超えると、更新ジョブは失敗する。その場合も、起動時の `inquiry-deploy` が最新に追いつく |
| 起動処理中(`pending`)のpush | 状態が `pending` のときは、待機せずスキップされる | 起動時の `inquiry-deploy` に任される。完全に塞ぐなら、`pending` も待つ対象にする |
| SSMのコマンド実行権限 | GitHub Actionsのロールは、`AWS-RunShellScript` で、このEC2に任意のシェルコマンドを送れる | 実際の防御線は、ロールを引き受けられる条件(`main` ブランチからだけ)。改良案として、`deploy.sh` だけを実行するカスタムSSMドキュメントに絞る方法がある |