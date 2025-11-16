# Research & Design Decisions

## Summary
- **Feature**: `simple-chat`
- **Discovery Scope**: New Feature (Greenfield)
- **Key Findings**:
  - WebSocketベースのリアルタイム通信が必須、Flask-SocketIOまたはFastAPI WebSocketが最適
  - Redis Pub/Subによるメッセージブロードキャスト + PostgreSQLによる永続化のハイブリッドアーキテクチャが標準パターン
  - XSS対策としてDOMPurifyによる入力サニタイズ、CSP設定、textContent使用が重要

## Research Log

### リアルタイム通信技術の選定
- **Context**: チャットアプリケーションにおけるリアルタイムメッセージング実装方法の調査
- **Sources Consulted**:
  - WebSocket chat application architecture best practices 2024
  - Python real-time chat frameworks comparison
- **Findings**:
  - WebSocketは双方向永続接続を確立し、HTTPポーリングと比較して大幅なオーバーヘッド削減を実現
  - Flask-SocketIO: Flask拡張、Socket.IOライブラリ使用、イベント駆動通信、ルーム管理機能内蔵
  - FastAPI WebSocket: ネイティブWebSocketサポート、ASGI互換、高性能非同期処理、asyncio活用
  - Node.js Socket.IOも人気だがPythonプロジェクトではFlask-SocketIOまたはFastAPIが推奨
- **Implications**:
  - シンプルさと既存Flask知識活用ならFlask-SocketIO
  - 高性能と非同期処理重視ならFastAPI WebSocket
  - 今回はシンプルなチャットアプリのためFlask-SocketIOを選定

### スケーラブルなメッセージストレージアーキテクチャ
- **Context**: メッセージの永続化と高速配信を両立するストレージ戦略の調査
- **Sources Consulted**:
  - Scalable chat architecture PostgreSQL Redis patterns
  - Redis Pub/Sub for real-time messaging
- **Findings**:
  - **Redis**: インメモリストア、Pub/Subによるリアルタイムブロードキャスト、一時メッセージキャッシュ(TTL設定)、サブミリ秒レイテンシ
  - **PostgreSQL**: ACID保証による永久メッセージストレージ、構造化データ管理、データ整合性保証
  - **ハイブリッドパターン**: メッセージ受信 → Redis Pub/Subで即座配信 → 非同期でPostgreSQLに永続化 → 履歴取得時はRedisキャッシュ優先、ミス時はPostgreSQL検索
  - メッセージキューイング: 高負荷時はKafka/RabbitMQでバッファリング可能(今回は不要)
- **Implications**:
  - Redis: リアルタイム配信 + 最近メッセージキャッシュ(最大100件)
  - PostgreSQL: 全メッセージ履歴の永続化
  - シンプルな実装のためキューイングは省略、直接PostgreSQL書き込み

### セキュリティベストプラクティス
- **Context**: チャットアプリケーションのセキュリティ脅威と対策の調査
- **Sources Consulted**:
  - Chat application security authentication XSS prevention
  - OWASP security guidelines for messaging apps
- **Findings**:
  - **認証**: パスワードハッシュ化(bcrypt/Argon2)、セッショントークン管理、HTTPS通信必須
  - **XSS対策**:
    - 入力サニタイズ: ホワイトリスト方式、特殊文字エンコード(`<` → `&lt;`)
    - DOMPurifyライブラリ使用推奨
    - `innerHTML`回避、`textContent`使用
    - Content Security Policy (CSP)設定でインラインスクリプト実行防止
  - **データ暗号化**: TLS 1.2以上、AES-256による保存時暗号化
  - **追加対策**: CSRF保護、Rate Limiting、SQLインジェクション対策(パラメータ化クエリ)
- **Implications**:
  - フロントエンドでDOMPurifyによるメッセージサニタイズ実装
  - バックエンドでFlask-WTFによるCSRF保護
  - bcryptによるパスワードハッシュ化
  - Flask-LoginまたはJWTによるセッション管理

### アーキテクチャパターンの評価
- **Context**: シンプルなチャットアプリに適したアーキテクチャパターンの選定
- **Sources Consulted**: WebSocket architecture patterns, Flask application structure best practices
- **Findings**:
  - **マイクロサービス**: 大規模アプリ向け、複雑性増大、今回は不要
  - **モノリシック + 層分離**: Flask標準パターン、シンプルで保守しやすい、小中規模に適合
  - **レイヤー構成**: Presentation(Flask routes) → Business Logic(services) → Data Access(repositories) → Database
- **Implications**:
  - モノリシック3層アーキテクチャを採用
  - 将来の拡張性のため、レイヤー間の責務を明確に分離

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Monolithic 3-Layer | Flask routes → Services → Repositories → Database | シンプル、開発速度速い、小中規模に適合 | 大規模化時のスケーラビリティ制約 | **選定**: シンプルなチャットアプリに最適 |
| Microservices | Chat/Auth/Notificationサービス分離 | スケーラビリティ高い、独立デプロイ可能 | 複雑性増大、運用コスト高、過剰設計 | 今回は不要 |
| Event-Driven | メッセージキュー中心アーキテクチャ | 非同期処理、高スループット | 実装複雑、デバッグ困難 | 高負荷想定外のため不要 |

## Design Decisions

### Decision: Flask-SocketIO vs FastAPI WebSocket
- **Context**: リアルタイム通信フレームワークの選定
- **Alternatives Considered**:
  1. Flask-SocketIO — Flask拡張、Socket.IO機能、イベント駆動、ルーム管理内蔵
  2. FastAPI WebSocket — ネイティブWebSocket、高性能、asyncio、モダン
- **Selected Approach**: Flask-SocketIO
- **Rationale**:
  - シンプルなチャットアプリには十分な性能
  - Flaskエコシステムとの統合が容易
  - ルーム管理、イベントハンドリングが標準機能
  - Socket.IOのフォールバック機能(ロングポーリング)でブラウザ互換性向上
- **Trade-offs**: FastAPIほどの最大性能は不要、シンプルさと開発速度を優先
- **Follow-up**: 将来的な高負荷対応時はFastAPIへの移行検討可能

### Decision: Redis + PostgreSQL ハイブリッドストレージ
- **Context**: メッセージストレージとリアルタイム配信の両立
- **Alternatives Considered**:
  1. PostgreSQL単独 — シンプルだがリアルタイム性に課題
  2. Redis単独 — 高速だが永続性とデータ量制約
  3. Redis + PostgreSQL — ハイブリッドアプローチ
- **Selected Approach**: Redis Pub/Sub + PostgreSQL永続化
- **Rationale**:
  - Redis Pub/Subで全接続クライアントへの即座配信実現
  - PostgreSQLで全メッセージ履歴の永久保存保証
  - Redisに最近100件キャッシュで履歴取得高速化
  - 標準的なスケーラブルチャットパターン
- **Trade-offs**: 2つのデータストア管理が必要だが、性能と信頼性のメリットが上回る
- **Follow-up**: Redis TTL設定、PostgreSQLインデックス最適化

### Decision: DOMPurifyによるXSS対策
- **Context**: ユーザー入力メッセージのXSS攻撃防止
- **Alternatives Considered**:
  1. サーバー側のみでサニタイズ — 不十分、クライアント側でも必要
  2. 手動エスケープ — エラーが発生しやすい
  3. DOMPurifyライブラリ — 実績あるライブラリ使用
- **Selected Approach**: DOMPurify + CSP + textContent
- **Rationale**:
  - DOMPurifyは業界標準XSS対策ライブラリ
  - CSPでインラインスクリプト実行をブラウザレベルで防止
  - textContentでDOM操作時の安全性確保
  - 多層防御アプローチ
- **Trade-offs**: ライブラリ依存追加だがセキュリティが最優先
- **Follow-up**: サーバー側でも追加検証実装(Flask-WTF)

## Risks & Mitigations
- **リスク1: WebSocket接続切断時のメッセージロス** — 対策: Socket.IO自動再接続機能、クライアント側キューイング、サーバー側メッセージ永続化確認
- **リスク2: 同時接続数増加時のRedisボトルネック** — 対策: Redis Clusteringによる水平スケーリング、接続プーリング最適化
- **リスク3: XSS脆弱性** — 対策: DOMPurify + CSP + textContentの多層防御、定期的なセキュリティ監査
- **リスク4: PostgreSQL書き込み遅延** — 対策: 非同期書き込み、接続プーリング(PgBouncer)、インデックス最適化

## References
- [WebSocket Chat Architecture Best Practices](https://codestack.dev) — マイクロサービスアーキテクチャとスケーリング戦略
- [Flask-SocketIO Documentation](https://flask-socketio.readthedocs.io/) — Flask-SocketIO公式ドキュメント
- [Redis Pub/Sub Patterns](https://redis.io/topics/pubsub) — Redis Pub/Sub機能とユースケース
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — XSS対策ガイドライン
- [PostgreSQL Scalability Best Practices](https://www.postgresql.org/docs/current/performance-tips.html) — PostgreSQL性能最適化
