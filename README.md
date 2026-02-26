# Go学習ロードマップ

Railsエンジニアが副業案件獲得を目指してGoを学ぶためのロードマップ。

## 技術選定の方針

- 最初はフレームワークなし（標準ライブラリ `net/http`）で始める
- GraphQLよりREST APIを優先（Go案件の大半はREST）

**技術選定の進め方：**
1. `net/http` + 標準ライブラリのみ（REST API）
2. 軽量ルーター（chi）を導入
3. 必要に応じてGin or Echo（副業案件に合わせて）
4. 興味があればgqlgenでGraphQL

---

## Phase 1: Go言語の基礎（1〜2週間）

**目標:** Goの構文・型システム・並行処理の基本を理解する

### 教材
1. [A Tour of Go](https://go.dev/tour/) - まず1周
2. [Go by Example](https://gobyexample.com/) - 辞書的に使う
3. [Effective Go](https://go.dev/doc/effective_go) - Phase 1の終わりに読む

### Ruby/Rails → Go 対比表

| Ruby/Rails | Go |
|---|---|
| 動的型付け | 静的型付け（コンパイル時にエラー検出） |
| クラス・継承 | 構造体・インターフェース・コンポジション |
| 例外（raise/rescue） | エラー値を返す（error型） |
| 暗黙の変換 | 明示的な変換のみ |
| nil安全でない | ゼロ値 + ポインタで明示的に扱う |
| メタプログラミング多用 | コード生成（go generate） |
| GC + スレッド | GC + goroutine（軽量スレッド） |

### 練習コード
- CLIツール（JSONファイルの変換、CSVパーサーなど）
- 簡単なHTTPサーバー（net/httpで Hello World → JSONレスポンス）

---

## Phase 2: REST API開発（2〜4週間）

**目標:** Goで実用的なWeb APIを1つ作り切る

**作るもの:** タスク管理API（TODOアプリのバックエンド）

### 技術スタック
| 用途 | 技術 |
|---|---|
| HTTP | net/http（標準ライブラリ） |
| ルーティング | 最初はServeMux、次にchi |
| DB | database/sql + MySQL driver |
| マイグレーション | golang-migrate |
| 設定管理 | envconfig or viper |
| テスト | testing（標準ライブラリ）+ testify |

### 実装ステップ
1. `GET /tasks`, `POST /tasks`（インメモリ）
2. MySQLに接続してCRUD
3. ミドルウェア（ログ、リカバリー）
4. JWT認証
5. バリデーション
6. テスト（テーブル駆動テスト）

### 教材
- [Let's Go](https://lets-go.alexedwards.net/) by Alex Edwards（$30）
- [Let's Go Further](https://lets-go-further.alexedwards.net/) by Alex Edwards（$30）

---

## Phase 3: 設計力の強化（4〜8週間）

**目標:** レイヤードアーキテクチャでAPI設計ができるようになる

**作るもの:** 簡易ECサイトのバックエンドAPI

### ドメイン
- ユーザー（認証・認可）
- 商品（CRUD + 検索）
- 注文（ステートマシン）
- 決済（外部API連携のモック）

### 学ぶこと
- レイヤードアーキテクチャ（handler → service → repository）
- インターフェースによる依存性逆転
- テスタビリティの高い設計
- エラーハンドリングの戦略

### ディレクトリ構成
```
myapp/
├── cmd/
│   └── api/
│       └── main.go          # エントリーポイント
├── internal/
│   ├── handler/             # HTTPハンドラー（≒ controller）
│   ├── service/             # ビジネスロジック（≒ service）
│   ├── repository/          # DB操作（≒ model/query）
│   ├── model/               # ドメインモデル（構造体）
│   └── middleware/          # 認証、ログ等
├── pkg/                     # 外部公開してもよいユーティリティ
├── go.mod
└── go.sum
```

### 教材
- [Standard Go Project Layout](https://github.com/golang-standards/project-layout)（参考程度）
- [How I write HTTP services in Go after 13 years](https://grafana.com/blog/2024/02/09/how-i-write-http-services-in-go-after-13-years/) by Mat Ryer

---

## Phase 4: 副業で使えるレベルへ（8週間〜）

### 必須スキル
- REST API開発
- RDB操作（MySQL or PostgreSQL）
- Docker
- テスト（単体・結合）
- 認証（JWT / OAuth）

### あると強いスキル
- gRPC（マイクロサービス案件で多い）
- OpenAPI（Swagger）でのAPI設計
- AWS / GCPの基本サービス
- CI/CD（GitHub Actions）
- 並行処理（goroutine / channelの実践的な使い方）

### ポートフォリオ候補

| プロジェクト | アピールポイント |
|---|---|
| URL短縮サービス | Redis、有効期限、リダイレクト、アクセス解析 |
| チャットAPI（WebSocket） | 並行処理、goroutine、リアルタイム通信 |
| ファイルアップロードAPI | S3連携、マルチパート、プログレス管理 |
| マイクロサービス2サービス構成 | gRPC、サービス間通信、Docker Compose |

---

## 日常の学習習慣

### 毎日（30分〜1時間）
- [Go Playground](https://go.dev/play/) で小さいコードを書く
- 標準ライブラリのソースコードを読む（net/http、encoding/json、io）
- 練習問題を1問解く：[Exercism Go Track](https://exercism.org/tracks/go) / [Gophercises](https://gophercises.com/)

### 週末（2〜3時間）
- 作っているアプリに1機能追加
- テストを書く
- READMEを整備してGitHubに公開

---

## 心がけ

- **net/http + database/sql + MySQL** でGoの本質を理解してから拡張する
- チュートリアルを読み続けるより **小さいAPIを作り切る → 改善 → 次のAPI**
- Railsと同じ感覚で書かず **Goの流儀に従う**（エラーは返り値、interfaceで抽象化、シンプルに保つ）
