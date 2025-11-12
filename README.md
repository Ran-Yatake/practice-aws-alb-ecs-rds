# ALB + ECS + RDS 練習用サンプル（Spring Boot + PostgreSQL）

このリポジトリは、AWSコンソールで ALB (Application Load Balancer) + ECS (Fargate) + RDS (PostgreSQL) を練習するための最小のサンプルアプリケーションです。

目的
- Spring Boot アプリ（PostgreSQL を使用）を簡単に立ち上げる
- Docker イメージ化して ECR にプッシュ、ECS + ALB で公開する流れを学ぶ
- RDS(Postgres) をコンソールで作成してアプリから接続する

目次
- 準備
- ローカルでの実行
- Docker イメージを作って ECR に push
- AWS コンソールでの手順（RDS, ECR, ECS, ALB）

---

## 準備
- VS Code + Remote - Containers を使うと開発環境がすぐ整います（`.devcontainer` を用意しています）。
- Java 17 と Maven を使いますが、devcontainer を使えばローカルの環境に依存しません。

## ローカルでの実行（開発）
1. devcontainer を使わない場合（ローカルに Java と Maven がある想定）:

```bash
mvn -q -DskipTests package
java -jar target/demo-0.0.1-SNAPSHOT.jar
# アプリはデフォルトで http://localhost:8080
```

2. devcontainer を使う場合
- VS Code でこのフォルダを開き、Remote-Containers でコンテナを開きます。コンテナ内で同じコマンドで動作します。

API
- GET /api/books  -> 全件取得
- POST /api/books -> JSONで {"title":"..."} を送ると保存される

DB 接続は環境変数で行います（ローカル開発ではデフォルトでローカルPostgresを参照するようになっています）。

環境変数（例）:
- JDBC_DATABASE_URL: jdbc:postgresql://<HOST>:<PORT>/<DBNAME>
- JDBC_DATABASE_USERNAME
- JDBC_DATABASE_PASSWORD
- PORT (アプリのポート、デフォルト 8080)

---

## Docker イメージの作成（ローカル）
```
docker build -t my-demo-app:latest .
```

---

## ECR / ECS / ALB / RDS を AWS コンソールで作る（初心者向け手順）

この節では、初心者の方が AWS コンソールのみで下記構成を作れるように手順を示します。

構成の概要
- RDS: PostgreSQL（ publicly accessible は推奨しない — 今回は練習用のため内部接続を想定）
- ECR: Docker イメージを格納
- ECS (Fargate): タスクでコンテナを実行
- ALB: 外部アクセスの受け口、ECS Service にトラフィックをルーティング

前提: AWS アカウント、適切な権限（ECS, ECR, RDS, IAM, VPC 操作）

1) VPC とサブネット
- 通常、デフォルト VPC があるならそのままでも構いません。より実践的にはプライベートサブネット（RDS）とパブリックサブネット（ALB）を持つ VPC を使います。

2) RDS（PostgreSQL）の作成
 - AWS コンソール > RDS > データベース作成
 - エンジン: PostgreSQL
 - テンプレート: 無料利用枠または試験用の小さい構成を選択（例: db.t3.micro）
 - DB識別子: demo-postgres
 - マスターユーザー名/パスワードを設定（後で ECS タスク定義の環境変数に入れます）
 - ネットワーク設定: VPC を選択
   - セキュリティグループ: 後でアプリ（ECS）からのアクセスを許可するセキュリティグループを作成します。通常は Postgres のポート 5432 を ECS サービスの SG からのみ許可します。
 - 公開/非公開: 練習ならパブリックアクセスを有効にしても良いですが、実務では非公開（プライベートサブネット）を推奨します。
 - 作成後、エンドポイントとポート（通常 5432）をメモします。

3) ECR レポジトリの作成
 - ECR > リポジトリ > リポジトリを作成
 - 名前: demo-app

4) Docker イメージを ECR に push（ローカル）
 - AWS CLI を設定している前提です（`aws configure`）。
 - ログイン、タグ、push の例:

```bash
aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com
docker build -t demo-app:latest .
docker tag demo-app:latest <aws_account_id>.dkr.ecr.<region>.amazonaws.com/demo-app:latest
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/demo-app:latest
```

5) IAM ロール（ECS タスク実行ロール）
 - ECS のタスク実行に必要な IAM ロールを自動で作成するオプションがあります。

6) ECS クラスター作成（Fargate）
 - ECS > クラスター > クラスター作成 > Networking only (Fargate)
 - 名前: demo-cluster

7) タスク定義作成（Fargate）
 - タスク定義 > 作成 > Fargate
 - タスク定義名: demo-task
 - コンテナ追加:
   - イメージ: ECR に push した image URI
   - ポートマッピング: コンテナポート 8080
   - 環境変数: RDS の情報を渡す
     - JDBC_DATABASE_URL=jdbc:postgresql://<RDS_ENDPOINT>:5432/<DBNAME>
     - JDBC_DATABASE_USERNAME=<username>
     - JDBC_DATABASE_PASSWORD=<password>
 - リソース: メモリ/CPU を適宜設定

8) セキュリティグループの設定
 - RDS 用 SG: 5432 を ECS サービスの SG からのみ許可
 - ALB 用 SG: 80/443 をインターネットから許可
 - ECS 用 SG: ALB のターゲットグループからのトラフィック（アプリのポート 8080）を許可

9) ALB (Application Load Balancer) 作成
 - EC2 > ロードバランサー > 作成 > Application Load Balancer
 - リスナー: HTTP 80
 - サブネット: パブリックサブネットを選択
 - セキュリティグループ: 80 を許可した SG

10) ターゲットグループ作成
 - ターゲットタイプ: ip (Fargate の場合)
 - プロトコル: HTTP
 - ポート: 8080
 - ヘルスチェック: /actuator/health または /actuator/health/readiness があれば指定。今回のサンプルは `/` の 200 を想定

11) ECS サービス作成
 - クラスター > サービス > 作成
 - ランチタイプ: Fargate
 - タスク定義: 先ほど作った `demo-task`
 - サービス名: demo-service
 - ロードバランサーのタイプ: Application Load Balancer を選び、作成済みのターゲットグループを指定します。

12) 動作確認
 - ALB の DNS 名をブラウザで開くと `GET /api/books` などのエンドポイントにアクセスできます（POST等は Postman などで試してください）。

---

## 注意点（練習時の安全とコスト）
- RDS は削除を忘れると課金が続きます。練習後は必ずリソース（ECS サービス、タスク、ECR リポジトリ、RDS インスタンス）を削除してください。
- セキュリティグループは最小権限にすること（公開ポートをむやみに開けない）。

---

## 参考
- Spring Boot: https://spring.io/projects/spring-boot
- AWS ECS/Fargate 入門: AWS ドキュメント

---

## ファイル一覧（主なもの）:
- `pom.xml` - Maven ビルド
- `src/main/java/...` - サンプルソース
- `Dockerfile` - イメージを作るため
- `.devcontainer/devcontainer.json` - 開発用コンテナ設定

以上。疑問点や、CI（GitHub Actions）での自動デプロイを追加したい等の要望があれば教えてください。
