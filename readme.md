# 問い合わせ管理アプリ (inquiry-management)

情報システム課が、社内各部署から受けた問い合わせを記録・管理するためのWebアプリです。
問い合わせ・調査・対応の経過を一元管理し、「あの件、どうなった?」を探しやすくすることを目指しています。

> 個人開発のポートフォリオです。画面や設計書は、すべてダミーデータを前提にしています。

## 作った背景

情報システム課には、似たような問い合わせが何度も届きます。
担当者が覚えていれば、同じ答えを繰り返すだけで済みますが、それも手間です。覚えていなければ、毎回調べ直す手間が加わります。

このアプリは、問い合わせへの回答・調査・対応を記録し、あとから活かせるようにするために作りました。

題材は、現職で使っている既存システムをモデルにせず、業務分析からゼロで考えられるものを選びました。
単純なCRUDにとどまらず、複数のテーブルが関わり、レコードの状態が変わっていく業務を扱うことで、設計の練習にもなると考えました。

## 主な機能

### 問い合わせ対応を記録する

- **問い合わせの登録・管理**: 受付経路、分類、緊急度、受付時の処理などを記録します。問い合わせ者が異動しても、どこからの問い合わせか分かるよう、問い合わせ当時の所属も保持します。
- **担当者の管理**: 受付担当者と対応担当者を記録し、受付から対応完了までを追跡します。
- **調査の管理**: 原因・仮説、情シス側の対応、問い合わせ者側に必要な対応、次回更新予定などを記録します。
- **問い合わせと調査の紐付け(多対多)**: 同じ時期に似た問い合わせが重なることや、1件の問い合わせに複数の調査が必要なことがあるため、多対多の関係にしています。

## 画面

![調査詳細](docs/images/201investigation-detail.png)
*調査と、紐づく問い合わせごとの状況を、一画面で確認できます。*

![問い合わせ一覧](docs/images/102inquiry-list.png)
*情シス職員の一覧。新着と、自分が対応する問い合わせが、最初に表示されます。*

<details>
<summary>その他の画面</summary>

![問い合わせ詳細](docs/images/101inquiry-detail.png)
*問い合わせの確認・登録・編集*

![調査一覧](docs/images/202investigation-list.png)
*調査の検索・一覧表示*

![ログイン](docs/images/401login.png)
*職員番号とパスワードで認証*

</details>

### 問い合わせ者とのやり取りを、システム上で完結させる

- 問い合わせた一般職員も、対応の進捗を自分で確認でき、調査へのリアクション(OK/NG)をシステム上で返せます。情シス職員が折り返し連絡する手間が要りません。

### 情報共有と、見たい情報が先に見える画面

- 問い合わせも調査も、一般職員を含む全職員が、すべてのレコードを参照できます。ログインしていない外部の人は、参照できません。
- 一覧画面の初期表示は、利用者ごとに切り替えます。
  - 情シス職員: 新着の問い合わせと、自分が対応すべき問い合わせ
  - 一般職員: 自分の問い合わせ

### 認証と権限

- **ログイン**: 職員番号とパスワードで認証します。パスワードは、総当たり攻撃に強い Argon2 でハッシュ化して保存します。
- **セッション**: ログイン後のセッションIDは、SHA-256 のハッシュで保存します。無操作期限と絶対有効期限を設けています。
- **権限チェック**: 担当者のみ可能な操作は、画面の制御だけでなく、API側でも権限をチェックしています。

### 主な画面

| 画面ID | 画面名 | 内容 |
|---|---|---|
| 101 | 問い合わせ詳細 | 問い合わせの確認・登録・編集 |
| 102 | 問い合わせ一覧・検索 | 問い合わせの検索・一覧表示・一括操作 |
| 201 | 調査詳細 | 調査と、関連する問い合わせごとの調査状況の確認・操作 |
| 202 | 調査一覧・検索 | 調査の検索・一覧表示 |
| 401 | ログイン | 利用者の認証 |

詳細な仕様は `docs/` の設計書を参照してください。

## 設計で意識したこと

### 「問い合わせ」と「調査」に分け、事実だけを記録する

当初は、よくある問題とそれへの回答をまとめる「問題」テーブルを設けて、システム上のFAQにすることを考えました。
しかし、問い合わせは一件ごとに少しずつ違います。この問い合わせを既存の問題に紐づけるのか、新しい問題を作るのかは、担当者の解釈に依存します。「問題の1レコードとは何か」を定義できず、行き詰まりました。

そこで、解釈を必要としない「問い合わせ」と「調査」という、事実を淡々と記録する構成にしました。
知識が蓄積しない最大の原因は「記録を残さないこと」なので、担当者が解釈で迷わないこと、気軽に記録できることを最優先にした

### 安全に使い続けられること

- パスワードはハッシュ化して保存し、セッションには無操作期限と絶対有効期限を設定
- 開発用スクリプトは、接続先DBや実行環境を確認してから動き、何度実行しても安全
- 秘密情報は環境変数で管理し、リポジトリには含めない

## 技術スタック

| 領域 | 技術 |
|---|---|
| バックエンド | Python / FastAPI |
| データベース | PostgreSQL |
| フロントエンド | React / TypeScript |
| テスト | pytest(API) / Playwright(E2E) |
| 実行環境 | Docker / Docker Compose |
| CI | GitHub Actions |

学習目的で、実務でよく見かける構成を選びました。

## ディレクトリ構成

```
.
├── .github/workflows/   # GitHub Actions
├── db/                  # DB関連
├── docs/                # 設計書
├── frontend/            # React + TypeScript
├── infra/               # Terraform(AWSのインフラ)
├── routers/             # FastAPI ルーター
├── schemas/             # リクエスト/レスポンスのスキーマ
├── scripts/             # 補助スクリプト(アカウント登録、dbmate、デプロイ)
├── sql/                 # SQL
├── test/                # テスト(pytest / Playwright)
├── compose.yaml         # 開発用 Docker Compose
├── Dockerfile           # 開発用
├── Dockerfile.prod      # 本番用
├── config.py            # 設定
└── main.py              # FastAPI エントリポイント
```

## 設計書

`docs/` に置いています。

| ファイル | 内容 |
|---|---|
| `11_要件定義.md` | 要件定義 |
| `12_業務フロー・状態遷移.md` | 業務フローと状態遷移 |
| `13_データベース設計.md` | データベース設計 |
| `14_画面設計.md` | 画面設計 |
| `15_API設計.md` | API設計 |
| `16_Playwrightテスト仕様書.md` | E2Eテストの仕様 |

## ローカルでの実行方法

自分のPCで、このアプリを動かしたり、テストしたりする手順です。

### どこで何が動くか

実行の目的によって、アプリとDBが動く場所が変わります。

| やりたいこと | バックエンド / フロントエンド | DB |
|---|---|---|
| 画面を触って試す | コンテナ | コンテナ |
| API テスト(pytest) | 自分のPC(テストの中から直接呼び出す) | コンテナ |
| E2E テスト(Playwright) | 自分のPC(テスト開始時に自動で起動・終了) | コンテナ |

DBは、どの場合も、Dockerの `db` コンテナを使います(PCには、PostgreSQLを入れる必要はありません)。

使用するポートは、次のとおりです。**他のアプリや、別のコンテナが同じポートを使っていると、起動できません。**

| ポート | 用途 |
|---|---|
| 5433 | PostgreSQL(コンテナ) |
| 8000 | バックエンド(FastAPI) |
| 5173 | フロントエンド(Vite) |

画面を触って試す場合と、E2Eテストは、8000番と5173番を使うので、同時には実行できません。

### 事前に必要なもの

- Docker / Docker Compose
- Python 3.10 以上
- Node.js(E2Eテストのみ)
- [dbmate](https://github.com/amacneil/dbmate)(マイグレーションツール)

### 1. 準備(最初に1回)

リポジトリを取得し、Python の仮想環境を作って、ライブラリをインストールします。

```bash
git clone https://github.com/tarny778/inquiry-management.git
cd inquiry-management
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

次に、環境変数ファイルを作ります。`.env.docker.example` を `.env.docker` という名前でコピーし、パスワードを書き換えます。

- パスワードは、`DOCKER_POSTGRES_PASSWORD` と `DATABASE_URL` の2か所に、同じ値を書きます。
- パスワードには、英数字だけを使ってください(記号があると、URLとして読めなくなります)。

`.env.docker` は、Git の管理外です。

### 2. 画面を触って試す

1. コンテナを起動する(DB、バックエンド、フロントエンドの3つが起動します)

   ```bash
   docker compose --env-file .env.docker up -d --build
   ```

2. テーブルを作成する(DB名の入力を求められます)

   ```bash
   python scripts/dbmate_safe.py docker migrate
   ```

3. 開発用の職員データとアカウントを登録する(パスワードの入力を求められます)

   ```bash
   python scripts/setup_docker_accounts.py
   ```

4. ブラウザで開く

   | 内容 | URL |
   |---|---|
   | フロントエンド | http://localhost:5173 |
   | API(Swagger UI) | http://localhost:8000/docs |

   ログインには、手順3で登録した職員番号(`J0001`、`J0002`、`T0001`)と、入力したパスワードを使います。

5. 終わったら、コンテナを止める

   ```bash
   docker compose --env-file .env.docker stop
   ```

   DBのデータは、残ります。データごと消す場合は、`docker compose --env-file .env.docker down -v` を実行します。

### 3. テストを実行する

テストに必要なのは、DBのコンテナだけです。DBだけを起動します。

```bash
docker compose --env-file .env.docker up -d db
```

#### API テスト(pytest)

1. `.env.test.example` を `.env.test` としてコピーし、`DATABASE_URL` のパスワードを、`.env.docker` と同じ値にする
2. テスト用DBを作成して、テーブルを作る(DBがなければ自動で作成されます)

   ```bash
   python scripts/dbmate_safe.py test up
   ```

3. テストを実行する(職員データは、テストが自動で用意します)

   ```bash
   python -m pytest -v
   ```

#### E2E テスト(Playwright)

E2Eテストは、専用のDB(`inquiry_management_e2e`)と、専用の設定ファイル(`.env.e2e`)を使うので、開発用のデータには影響しません。

1. 「2 画面を触って試す」で、バックエンドとフロントエンドのコンテナを起動していた場合は、止める(ポートが重なるため)

   ```bash
   docker compose --env-file .env.docker stop backend frontend
   ```

2. `.env.e2e.example` を `.env.e2e` としてコピーし、`DATABASE_URL` のパスワードを、`.env.docker` と同じ値にする。`E2E_TEST_PASSWORD`(E2E用アカウントのパスワード)も設定する
3. E2E用DBを作成して、テーブルを作る

   ```bash
   python scripts/dbmate_safe.py e2e up
   ```

4. E2E用のアカウントを登録する(パスワードは `.env.e2e` から読み込みます)

   ```bash
   python scripts/setup_e2e_accounts.py
   ```

5. テストを実行する(初回のみ、テスト用ブラウザの取得に時間がかかります)

   ```bash
   cd frontend
   npm install
   npx playwright install
   npm run test:e2e
   ```

   テスト開始時に、バックエンドとフロントエンドが自動で起動し、終了時に自動で停止します。

これらのテストは、GitHub Actions でも、自動で実行されます。

## AWSでの運用

AWS(EC2)に、Docker Composeでデプロイしています。使うときだけ起動する運用で、停止中は、コンピューターの料金がかかりません。

### 全体構成

```mermaid
flowchart TB
  subgraph GH[GitHub]
    PUSH[main へ push]
    CI[CI: テスト]
    CD[Deploy: ビルドと保存]
    PUSH --> CI --> CD
  end

  subgraph AWS[AWS 東京リージョン]
    ECR[(ECR<br/>backend / web)]
    subgraph EC2[EC2 t3.small]
      SCRIPT[deploy.sh]
      subgraph DC[Docker Compose]
        WEB[web: Caddy]
        BE[backend: FastAPI]
        DB[(db: PostgreSQL)]
      end
      SCRIPT --> DC
    end
    SSM[SSM]
  end

  DNS[DuckDNS]
  USER[ブラウザ]

  CD -->|OIDC で認証して<br/>イメージを保存| ECR
  CD -->|EC2 が起動中なら<br/>更新を指示| SSM
  SSM -->|deploy.sh を実行| SCRIPT
  ECR -->|イメージを取得| SCRIPT
  EC2 -.->|起動のたびに<br/>IPを登録| DNS
  USER -->|HTTPS 443| WEB
  WEB -->|/api/*| BE --> DB
```

- 実線の矢印は、通常の流れです。点線は、EC2の起動時に動く処理です。
- 外部からの受信は、80番と443番だけです。SSH(22番)は閉じています。
- EC2が停止中の push では、ECRへの保存までで終わり、次の起動時に `deploy.sh` が最新のイメージを取得します。

### 開発用との違い

| | 開発(`compose.yaml`) | AWS(`compose.prod.yaml`) |
|---|---|---|
| フロントエンド | Vite の開発用サーバー | ビルド済みのファイルを Caddy で配信 |
| 通信 | HTTP | HTTPS(ログインの Cookie は `Secure`) |
| 環境名とDB | `development` / `inquiry_management_dev` | `production` / `inquiry_management` |
| 公開ポート | 5173、8000、5433 | 80、443のみ |

画面と API を、同じ入口(同じURL)で配信しているため、CORSの設定に依存せず、APIの宛先もビルド時に固定する必要がありません。

### 運用

| やること | 内容 |
|---|---|
| 起動 | EC2を開始するだけです。起動時に systemd のサービス(`inquiry-deploy`)が `scripts/deploy.sh` を実行し、ECRの最新イメージを取得してコンテナを更新します |
| ドメインの更新 | 起動のたびに、systemd のサービスが、DuckDNS に新しいIPを登録します(停止して起動するとIPが変わるため) |
| 自動停止 | 起動から3時間後に、サーバーが自動で停止します(止め忘れによる課金を防ぐため) |
| デプロイ | `main` へのプッシュで自動実行されます(次節「自動デプロイ(CD)」)。手動で行うときは、サーバーで `bash scripts/deploy.sh [タグ]` を実行します |
| マイグレーション | `docker compose -f compose.prod.yaml --profile tools run --rm migrate`(dbmate をコンテナで実行。DBがなければ作成します) |
| アカウント登録 | `docker compose -f compose.prod.yaml exec backend python scripts/setup_demo_accounts.py` |

### 自動デプロイ(CD)

`main` にプッシュすると、テスト、イメージの作成、サーバーの更新までが自動で実行されます。

```mermaid
flowchart TD
  A[main へ push] --> B[CI: テスト]
  B -->|成功| C[Deploy: イメージをビルド]
  C --> D[ECR に保存<br/>コミットSHA と latest のタグ]
  D --> E{EC2 は起動中?}
  E -->|はい| F[SSM で deploy.sh を実行]
  E -->|いいえ| G[何もしない]
  F --> H[ECR から取得して<br/>コンテナを更新]
  G -.->|次の起動時| F[inquiry-deploy が<br/>deploy.sh を実行]
```

| 設計判断 | 理由 |
|---|---|
| OIDC で AWS に認証する | アクセスキーを発行・保管しない。ロールは、このリポジトリの `main` ブランチからだけ引き受けられる |
| イメージをECRに保存し、EC2では取得だけ行う | サーバー上でビルドしないので、t3.small の負荷とディスクを節約できる。CIを通ったイメージが、そのまま動く |
| コミットSHAをタグにする | どの版かが分かる。タグを戻せば、ロールバックできる |
| SSM でサーバーに更新を指示する | SSH の鍵を GitHub に渡さずに、サーバーでコマンドを実行できる。権限は、このEC2とシェル実行だけに絞っている |
| 停止中は何もせず、起動時に追いつく | 使うときだけ起動する運用のため。起動のたびに、`deploy.sh` が最新のイメージを取得する |
| 更新の手順を `deploy.sh` に集約する | 手動、起動時、Actions の3つの経路が、同じ手順になる。`flock` で同時実行も防ぐ |
| ビルド時に来歴データを出さない(`--provenance=false`) | 1回のpushでECRに増えるイメージを、1件にするため。付随データが別イメージとして保存され、ライフサイクルポリシーの「最新5件」を早く使い切っていた |
| DBは `pg_dump` の custom 形式で、別のS3バケットへ保存する | 圧縮され、`pg_restore --list` で復元せずに破損を検査できる(`backup.sh` が実行)。バケットは状態ファイル用と分け、権限と保持期間を独立させた |
| バックアップ用バケットは Terraform で作る | 公開ブロック、暗号化、30日の期限切れを、コードとして残すため。状態用バケットと違い、鶏と卵の問題がない |
| EC2のロールに、バックアップの削除権限を付けない | EC2が侵害されても、バックアップを消されない。古いものは、バケットのライフサイクルが消す |

検討して選ばなかったもの

| 選択肢 | 選ばなかった理由 | 採用する条件 |
|---|---|---|
| RDS | 停止しても、7日で自動的に再起動し、時間課金が始まる。DBは約8MBで、コンテナで足りる | バックアップや障害対応の手間を減らしたいとき。常時稼働する本番 |
| ALB | サーバーが1台のため、振り分けが不要。HTTPS終端とパスの振り分けは、Caddyで足りている。起動している間、時間課金がかかる | 複数台で運用するとき。無停止で入れ替えたいとき |
| ECS | 1台のEC2とDocker Composeで足りる。再起動は `restart` 設定、更新は `deploy.sh` が担っており、複数台の管理や無停止の入れ替えは必要としない | 複数台、自動復旧、無停止の入れ替えが必要なとき |
| Elastic IP | 停止中も確保した分の料金がかかり、使うときだけ起動する運用に合わない。IPの変動は、DuckDNSの起動時通知で吸収した | 常時稼働し、固定IPが必要なとき |

IAM の権限は、次のように最小限にしています。

- EC2のロール: 2つのECRリポジトリからの取得と、SSMの管理対象になる権限のみ
- GitHub Actions のロール: 2つのECRリポジトリへの保存と、このEC2へのSSMコマンド送信のみ

## DBのバックアップと復元

DBは、EC2上の Docker ボリューム(`postgres_data`)にあるため、EC2を作り直すと消えます。そのため、`pg_dump` で取ったダンプを S3 に保存します。

### バックアップ(EC2で実行)

```bash
bash scripts/backup.sh <バックアップ用バケット名>
```

バケット名は、`terraform output backup_bucket_name` で分かります。キーは、`db/<UTC時刻>.dump` になります。

### 復元(EC2で実行)

空のDBへ戻す想定です。次は、本番DBに触れない検証手順です。

```bash
compose=(docker compose --env-file .env.docker -f compose.prod.yaml)
BUCKET=<バケット名>
KEY=db/<戻したい時点>.dump

aws s3 cp "s3://${BUCKET}/${KEY}" /tmp/restore.dump
"${compose[@]}" exec -T db psql -U inquiry_app -d postgres -c 'CREATE DATABASE restore_test;'
"${compose[@]}" exec -T db pg_restore -U inquiry_app -d restore_test --no-owner < /tmp/restore.dump
```

確認後は、`DROP DATABASE restore_test;` と `rm /tmp/restore.dump` で片付けます。

### 検証した範囲

- S3のダンプから、別DB(`restore_test`)へ復元できた
- 全7テーブルの行数が、本番と一致した
- 問い合わせテーブルは、内容のハッシュ(md5)も一致した(日本語の文字列を含む)

### 検証していない範囲

- 「調査」「問い合わせ調査」テーブルの内容の一致(件数のみ確認)
- EC2を作り直した後の、新しいサーバーでの復元
- 本番DBそのものへの上書き復元

### セキュリティ面で意識したこと

- 管理用のIAMユーザーを作り、ルートユーザーと、IAMユーザーの両方に、多要素認証(MFA)を設定しました。
- AWS Budgets で、予算の通知を設定しました。
- 秘密情報(DBパスワード、DuckDNSのトークン)は、環境変数ファイルに置き、リポジトリには含めていません。
- 公開しているデータは、ダミーのみです。
- `config.py` が、環境名とDB名の組み合わせを検証するため、本番の設定で、開発用のDBに接続することはありません。
- GitHub Actions は、アクセスキーを使わず、OIDC で一時的な認証情報を受け取ります。ロールは、このリポジトリの `main` ブランチからだけ引き受けられます。
- IAM の権限は最小限にしています。EC2 のロールは、2つのECRリポジトリからの取得のみ。Actions のロールは、2つのECRリポジトリへの保存と、このEC2へのSSMコマンド送信のみです。
- EC2 のメタデータは、トークンを必須にしています(IMDSv2)。
- サーバーへの更新の指示は、SSH ではなく SSM で行います(SSHの鍵を GitHub に渡さないため)。

## インフラのコード化(Terraform)

AWS(東京リージョン)の EC2 は、Terraform で構築しています。コードは `infra/` にあります。画面の手作業で作るのではなく、コードにしたことで、同じ環境を何度でも作り直せて、不要になれば1コマンドで削除できます。

### 作成するもの

| ファイル | リソース | 内容 |
|---|---|---|
| `main.tf` | セキュリティグループ | HTTP(80番)とHTTPS(443番)を全体に公開。SSH(22番)の受信は許可しない |
| `main.tf` | EC2 | `t3.small`、Amazon Linux 2023、ディスク20GiB(gp3) |
| `ecr.tf` | ECRリポジトリ(backend、web) | イメージの保存先。脆弱性スキャンを有効にし、古いイメージは自動で削除する(最新5件を残す) |
| `iam.tf` | EC2用のIAMロールとインスタンスプロファイル | EC2がECRからイメージを取得し、Systems Managerの管理対象になるための権限 |
| `github_oidc.tf` | GitHub OIDCプロバイダ、Actions用のIAMロール | GitHub Actionsが、アクセスキーなしでAWSに認証するための設定 |
| `github_oidc.tf` | Actions用ロールの権限 | ECRへのイメージ保存と、このEC2へのSSMコマンド送信だけを許可 |

EC2 には、次の設定を入れています。

- メタデータの取得に、トークンを必須にする(IMDSv2)
- OS からシャットダウンしたときは、削除ではなく「停止」にする
- AMI の更新では、EC2 を作り直さない(`ignore_changes`。最新のAMIが出るたびに、稼働中のサーバーが置き換わるのを防ぐため)

### 起動時の自動設定(`user_data`)

EC2 の初回起動時に、次の作業が自動で実行されます。

- Docker、Git、Docker Compose、buildx のインストール
- アプリのリポジトリの取得
- 起動から一定時間(初期値は180分)後に、自動で停止する設定
- 起動のたびに、DuckDNS のドメインを新しい IP に更新する設定(`/etc/duckdns.env` があるときだけ動く)
- 起動のたびに、最新のイメージに更新する設定(`inquiry-deploy`。`scripts/deploy.sh` を実行する)

秘密情報(DB のパスワード、DuckDNS のトークン)は、コードにも状態ファイルにも残らないように、`user_data` には含めていません。サーバーができたあとに、手作業で設定します。
`user_data` は、EC2の初回起動時にしか実行されません。そのため、稼働中のEC2に対する `user_data` の変更は、Terraformで反映しても動作には影響しません(将来の再構築用の記録になります)。

### 状態ファイルの管理

Terraform の状態ファイル(`terraform.tfstate`)は、S3 に保存しています(`infra/backend.tf`)。

- バージョニングを有効にし、上書きしても過去の版が残る
- パブリックアクセスをすべてブロックしている
- `use_lockfile` により、同時に実行しても状態が壊れない

状態を預けるバケットは、Terraform では作れません(状態の保存先が先にないと、Terraform 自体が動かないため)。そのため、最初に一度だけ、次のコマンドで作成します。バケット名は世界で1つだけの名前にする必要があるので、ランダムな文字列を付けます。

```bash
BUCKET=inquiry-tfstate-$(openssl rand -hex 4)
aws s3api create-bucket --bucket $BUCKET --region ap-northeast-1 \
  --create-bucket-configuration LocationConstraint=ap-northeast-1
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket $BUCKET \
  --versioning-configuration Status=Enabled
```

作成したバケット名は、`infra/backend.tf` の `bucket` に書きます。このバケットは Terraform の管理外のため、`terraform destroy` を実行しても削除されません。

### 実行の手順

Terraform は、AWS CloudShell(ブラウザ上のターミナル)から実行します。CloudShell は、ログイン中の IAM ユーザーの権限で動くため、アクセスキーを発行する必要がありません。

コードの編集は手元で行い、GitHub にプッシュします。CloudShell では、取得して実行するだけです。

```bash
git clone https://github.com/tarny778/inquiry-management.git ~/repo
cd ~/repo/infra
terraform init
terraform plan
terraform apply
```
- SSH鍵の登録や、自分のIPアドレスの指定は不要です。
- EC2への管理接続には、AWS Systems Manager の Session Manager を使用します。
- `terraform plan` は、何を作る(変える・消す)予定かを表示するだけで、実際には何も変更しません。`apply` の前に、必ず内容を確認します。

### サーバーができたあとの手作業

AWSマネジメントコンソールからEC2を選択し、
Session Managerで接続して、次の作業を行います。

1. `.env.docker` を作る(`DOCKER_POSTGRES_PASSWORD`、`SITE_ADDRESS`、`ECR_REGISTRY`。パスワードは `openssl rand -hex 16` で生成。`ECR_REGISTRY` は `<アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com`)
2. `/etc/duckdns.env` を作る(DuckDNS のサブドメイン名とトークン。権限は `600`)
3. `bash scripts/deploy.sh` を実行する(ECRにログインして、イメージを取得し、コンテナを起動する)
4. マイグレーションとアカウント登録を実行する(前節の「運用」を参照))
- 接続は、SSHではなく、SSMのセッションマネージャーで行います。入ったあと、`sudo -iu ec2-user` で `ec2-user` に切り替えます。
- `/etc/duckdns.env` と `.env.docker` には、`<` `>` を付けず、値だけを書きます(シェルが読み込むファイルのため)。
- 手順の順序: `cloud-init` の完了待ち → `/etc/duckdns.env`(DNS更新) → `.env.docker` → `deploy.sh` → マイグレーション → アカウント登録。

### 設計で意識したこと

- 秘密情報をコードや状態に残さないため、手作業の部分を、あえて残している
- 状態ファイルは、実行環境(CloudShell)が消えても失われないよう、S3 に置いている
- `terraform plan` で内容を確認してから、`apply` を実行する

## 既知の制約

作ってみて分かった弱点です。

| 項目 | 内容 | 影響 |
|---|---|---|
| 起動時は `latest` で動く | 起動時の更新は、ECRの `latest` タグを取得するため、どのコミットで動いているかが `.env.docker` から分からない | 動作には影響しない。ECRの `latest` が指すコミットを調べる形に改良できる |
| 起動直後の push | 起動直後は、SSMへの登録が済んでいないことがあり、その間の push では、更新のジョブが失敗する | 起動時のサービスが最新に追いつくので、実害はない |
| `user_data` の変更 | 稼働中のEC2には反映されない(初回起動時にしか実行されない) | サーバーを作り直すまで、コードと実機が食い違う可能性がある |
| ドメインに無料DDNS(DuckDNS)を使用 | 検証用の選択。無料で、EC2の起動ごとに変わるIPを、起動時の自動通知で追従させている。運営は個人で、可用性の保証はない。DuckDNSの障害時は、名前解決とLet's Encryptの証明書取得に影響する | 検証・デモ用途では実害はない。本番運用では、独自ドメインとRoute 53(またはElastic IP)の利用を想定している |
| 再構築の手順 | `terraform apply -replace="aws_instance.this"` で、EC2を作り直して検証済み。`user_data` と手作業(秘密ファイル2つ、マイグレーション、アカウント登録)だけで、環境を再現できた | 作り直すと、DBのデータと証明書は消える。DBは、事前に取ったバックアップから復元できる(下の「DBのバックアップ」を参照)。ただし、再構築後のEC2への復元は未検証 |
| 初回構築の手作業 | `.env.docker` と `/etc/duckdns.env` は、秘密情報のため、手で置く | 意図した設計(コードにも状態にも残さない) |
| DBのバックアップは手動実行 | `scripts/backup.sh` を手で実行する。自動実行は未実装 | 実行を忘れると、直近の変更が失われる。自動停止の前や、EC2を作り直す前に実行する。自動化(systemd timer)は、`user_data` の変更を伴うため、次回の作り直し時に入れる予定 | バックアップ間の変更は戻せない、ダンプを取った時点にしか戻せない |

## 今後の予定

- [x] AWS での公開(EC2、Docker Compose、HTTPS)
- [x] Terraform によるインフラのコード化(状態ファイルは S3 で管理)
- [x] GitHub Actions による自動デプロイ(CD。イメージはECRに保存し、SSMでサーバーを更新)
- [x] SSHを開けない運用(AWS Systems ManagerのSession Managerで管理接続・デプロイを実施。22番ポートの受信は許可しない)
- [ ] サービスを分けた構成(マネージドDB、ロードバランサーなど)の検証
- [ ] 記録の活用(将来構想): 蓄積した記録を定期的に(年1回など)出力し、生成AIの力を借りて、似た項目のまとめや意味づけを行い、汎用的なFAQとして整理する。FAQが充実すれば、一般職員は自分で調べられ、情シス職員も即答できるようになる

## 作者

tarny778 / [GitHub](https://github.com/tarny778)
