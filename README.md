# Everyone's Store

## 開発環境の構築

### 前提ツール

- Git
- Docker（Docker Compose v2 を含む）

### 初回起動

リポジトリをクローンし、プロジェクトルートに移動します。

```bash
git clone https://github.com/mikuta001/everyones-store.git
cd everyones-store
```

環境変数ファイルを作成します。

```bash
cp .env.example .env
```

Docker イメージをビルドし、各サービスを起動します。

```bash
docker compose up -d --build
```

起動後、以下の URL にアクセスしてください。

| サービス | URL |
| --- | --- |
| Frontend（Next.js） | http://localhost:3000 |
| Backend（NestJS） | http://localhost:3001 |

### 停止

```bash
docker compose down
```

停止後もデータベースのデータは保持されます。
