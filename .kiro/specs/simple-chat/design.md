# 技術設計書

## Overview
本設計は、リアルタイムメッセージング機能を持つWebベースのシンプルチャットアプリケーションを実現します。WebSocketによる双方向通信、Redis Pub/Subによる即座のメッセージ配信、PostgreSQLによる永続化のハイブリッドアーキテクチャを採用し、セキュアで応答性の高いチャット体験を提供します。

**Purpose**: ユーザー間のリアルタイムテキストメッセージング機能を提供し、安全で使いやすいチャット環境を実現します。
**Users**: 認証済みユーザーがWebブラウザを通じてチャットルームに参加し、他のユーザーとメッセージを送受信します。
**Impact**: 新規greenfield開発であり、既存システムへの影響はありません。

### Goals
- WebSocketによる低レイテンシなリアルタイム通信の実現
- メッセージの確実な永続化と履歴表示機能
- XSS攻撃からユーザーを保護するセキュアな実装
- 最大100件のメッセージ履歴を効率的に表示

### Non-Goals
- マルチルーム・グループチャット機能(将来拡張として考慮)
- ファイル共有・画像アップロード機能
- エンドツーエンド暗号化(E2E)
- プッシュ通知機能
- モバイルネイティブアプリ対応

## Architecture

### Architecture Pattern & Boundary Map

**選定パターン**: Monolithic 3-Layer Architecture
**選定理由**: シンプルなチャットアプリケーションに最適。開発速度が速く、保守しやすい。将来的な拡張性のため、レイヤー間の責務を明確に分離。

```mermaid
graph TB
    subgraph Client
        Browser[Web Browser]
        UI[Chat UI]
    end

    subgraph Backend
        Flask[Flask App]
        SocketIO[Flask-SocketIO]
        AuthService[Auth Service]
        ChatService[Chat Service]
        MessageRepo[Message Repository]
    end

    subgraph Data
        Redis[(Redis)]
        PostgreSQL[(PostgreSQL)]
    end

    Browser --> UI
    UI -->|WebSocket| SocketIO
    UI -->|HTTP| Flask
    Flask --> AuthService
    SocketIO --> ChatService
    ChatService --> MessageRepo
    ChatService -->|Pub/Sub| Redis
    MessageRepo --> PostgreSQL
    Redis -->|Subscribe| SocketIO
```

**ドメイン境界**:
- **Presentation Layer**: Flask routes, Socket.IO event handlers — ユーザーリクエスト受付、レスポンス返却
- **Business Logic Layer**: Auth Service, Chat Service — 認証ロジック、メッセージルーティング、ビジネスルール適用
- **Data Access Layer**: Message Repository — データベース操作の抽象化
- **Infrastructure Layer**: Redis, PostgreSQL — データ永続化、リアルタイムメッセージング基盤

**Steering Compliance**: ステアリングコンテキストが未定義のため、一般的なPythonベストプラクティスとFlask標準パターンに準拠。

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Frontend / CLI | HTML5 + JavaScript (Vanilla) + Socket.IO Client 4.x | チャットUI、WebSocket通信、メッセージ表示 | DOMPurify 3.x でXSS対策 |
| Backend / Services | Flask 3.x + Flask-SocketIO 5.x | WebSocketサーバー、HTTP API、イベントハンドリング | eventletまたはgeventで非同期I/O |
| Authentication | Flask-Login 0.6.x + bcrypt 4.x | ユーザー認証、セッション管理、パスワードハッシュ化 | JWTも選択肢だがシンプルさ優先 |
| Data / Storage | PostgreSQL 15.x + psycopg2 2.9.x | メッセージ永続化、ユーザー情報管理 | SQLAlchemy 2.x でORM |
| Messaging / Events | Redis 7.x + redis-py 5.x | Pub/Subメッセージブロードキャスト、セッションキャッシュ | リアルタイム配信の要 |
| Infrastructure / Runtime | Python 3.11+ | アプリケーションランタイム | asyncio互換性確保 |

**技術選定根拠の詳細**: `research.md`の「Design Decisions」セクション参照

## System Flows

### メッセージ送信フロー

```mermaid
sequenceDiagram
    participant User as User Browser
    participant SocketIO as Flask-SocketIO
    participant ChatService as Chat Service
    participant Redis as Redis Pub/Sub
    participant PostgreSQL as PostgreSQL
    participant OtherUsers as Other Connected Users

    User->>SocketIO: emit('send_message', {text, user})
    SocketIO->>ChatService: handle_message(data)
    ChatService->>ChatService: validate_message(text)
    alt Message Valid
        ChatService->>Redis: publish('chat_room', message)
        ChatService->>PostgreSQL: INSERT INTO messages
        Redis-->>SocketIO: subscribe('chat_room')
        SocketIO-->>User: emit('new_message', message)
        SocketIO-->>OtherUsers: emit('new_message', message)
        PostgreSQL-->>ChatService: confirm write
    else Message Invalid
        ChatService-->>User: emit('error', {msg: 'Invalid message'})
    end
```

**フロー決定事項**:
- メッセージ検証: 空メッセージ拒否、最大長制限(1000文字)
- 並行処理: Redis Pub/Sub配信とPostgreSQL書き込みを並列実行
- エラーハンドリング: 検証失敗時は即座にエラー返却、DB書き込み失敗時はリトライ(最大3回)

### ユーザー認証フロー

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Flask as Flask Routes
    participant AuthService as Auth Service
    participant PostgreSQL as PostgreSQL
    participant SocketIO as Flask-SocketIO

    User->>Flask: POST /login {username, password}
    Flask->>AuthService: authenticate(username, password)
    AuthService->>PostgreSQL: SELECT * FROM users WHERE username=?
    PostgreSQL-->>AuthService: user_record
    AuthService->>AuthService: bcrypt.verify(password, user.password_hash)
    alt Authentication Success
        AuthService->>Flask: create_session(user)
        Flask-->>User: redirect('/chat')
        User->>SocketIO: connect() with session cookie
        SocketIO->>SocketIO: verify_session()
        SocketIO-->>User: emit('connected')
    else Authentication Failed
        AuthService-->>User: error 'Invalid credentials'
    end
```

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1.1 | ユーザー名とパスワード検証 | Auth Service, PostgreSQL | AuthService.authenticate() | 認証フロー |
| 1.2 | 認証成功時チャット画面リダイレクト | Flask Routes | GET /chat | 認証フロー |
| 1.3 | 認証失敗時エラー表示 | Flask Routes, Auth Service | AuthService.authenticate() | 認証フロー |
| 1.4 | ユーザーセッション管理 | Flask-Login, Redis | SessionManager | 認証フロー |
| 2.1 | メッセージ送信 | Chat Service, Flask-SocketIO | send_message event | メッセージ送信フロー |
| 2.2 | メッセージ表示 | Chat Service, UI | new_message event | メッセージ送信フロー |
| 2.3 | 空メッセージ拒否 | Chat Service | validate_message() | メッセージ送信フロー |
| 2.4 | 送信者名とタイムスタンプ付与 | Chat Service | Message.create() | メッセージ送信フロー |
| 2.5 | ローディングインジケーター | UI Component | - | メッセージ送信フロー |
| 3.1 | リアルタイムメッセージ配信 | Redis Pub/Sub, Flask-SocketIO | Redis.publish() | メッセージ送信フロー |
| 3.2 | メッセージ自動追加 | UI Component | new_message event handler | メッセージ送信フロー |
| 3.3 | 時系列順表示 | Message Repository | get_recent_messages() | 履歴取得フロー |
| 3.4 | メッセージ内容表示 | UI Component | render_message() | メッセージ送信フロー |
| 4.1 | 最新メッセージ履歴表示 | Message Repository, Chat Service | get_recent_messages() | 履歴取得フロー |
| 4.2 | 時系列順表示 | Message Repository | ORDER BY created_at | 履歴取得フロー |
| 4.3 | 最大100件表示 | Message Repository | LIMIT 100 | 履歴取得フロー |
| 4.4 | ローディング状態表示 | UI Component | - | 履歴取得フロー |
| 5.1 | メッセージ入力フィールド | UI Component | input#message-text | - |
| 5.2 | チャット履歴表示エリア | UI Component | div#chat-history | - |
| 5.3 | ログアウトボタン | UI Component | button#logout | - |
| 5.4 | レスポンシブデザイン | CSS | @media queries | - |
| 5.5 | 自動スクロール | UI Component | scrollIntoView() | - |
| 6.1 | 接続エラー表示 | Flask-SocketIO | disconnect event | - |
| 6.2 | 送信失敗エラー表示 | Chat Service | error event | メッセージ送信フロー |
| 6.3 | サーバーエラー表示 | Flask Error Handlers | @app.errorhandler(500) | - |
| 6.4 | エラーログ記録 | Python logging | logger.error() | - |
| 7.1 | パスワードハッシュ化 | Auth Service | bcrypt.hashpw() | - |
| 7.2 | HTTPS通信 | Nginx/Infrastructure | TLS 1.2+ | - |
| 7.3 | XSS対策入力サニタイズ | UI Component | DOMPurify.sanitize() | - |
| 7.4 | セッショントークン管理 | Flask-Login | session cookie | - |

## Components and Interfaces

### Component Summary

| Component | Domain/Layer | Intent | Req Coverage | Key Dependencies (P0/P1) | Contracts |
|-----------|--------------|--------|--------------|--------------------------|-----------|
| AuthService | Business Logic | ユーザー認証とセッション管理 | 1.1, 1.2, 1.3, 1.4, 7.1, 7.4 | PostgreSQL (P0), bcrypt (P0) | Service, API |
| ChatService | Business Logic | メッセージルーティングとビジネスロジック | 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.4, 6.2 | Redis (P0), MessageRepo (P0) | Service, Event |
| MessageRepository | Data Access | メッセージデータベース操作 | 3.3, 4.1, 4.2, 4.3 | PostgreSQL (P0), SQLAlchemy (P0) | Service |
| ChatUI | Presentation | チャットインターフェース | 5.1, 5.2, 5.3, 5.4, 5.5, 7.3 | Socket.IO Client (P0), DOMPurify (P0) | State |
| FlaskRoutes | Presentation | HTTP エンドポイント | 1.2, 1.3, 6.3 | Flask (P0), AuthService (P0) | API |
| SocketIOHandlers | Presentation | WebSocket イベントハンドラ | 2.1, 3.1, 6.1 | Flask-SocketIO (P0), ChatService (P0) | Event |

### Business Logic Layer

#### AuthService

| Field | Detail |
|-------|--------|
| Intent | ユーザー認証、パスワード検証、セッション管理を担当 |
| Requirements | 1.1, 1.2, 1.3, 1.4, 7.1, 7.4 |

**Responsibilities & Constraints**
- ユーザー認証: パスワード検証、セッション作成
- セキュリティ: bcryptによるパスワードハッシュ化、セッショントークン管理
- トランザクション境界: 単一認証リクエスト

**Dependencies**
- Outbound: PostgreSQL — ユーザー情報取得 (P0)
- External: bcrypt — パスワードハッシュ化 (P0)
- External: Flask-Login — セッション管理 (P0)

**Contracts**: [x] Service [ ] API [ ] Event [ ] Batch [ ] State

##### Service Interface
```python
from typing import Optional
from dataclasses import dataclass

@dataclass
class AuthResult:
    success: bool
    user_id: Optional[int]
    error_message: Optional[str]

class AuthService:
    def authenticate(self, username: str, password: str) -> AuthResult:
        """
        ユーザー名とパスワードを検証する

        Preconditions:
        - username: 非空文字列、最大50文字
        - password: 非空文字列、最大100文字

        Postconditions:
        - 成功時: AuthResult(success=True, user_id=<id>, error_message=None)
        - 失敗時: AuthResult(success=False, user_id=None, error_message=<reason>)

        Invariants:
        - パスワードは平文で保存されない
        - セッションは安全に管理される
        """
        pass

    def hash_password(self, password: str) -> str:
        """パスワードをbcryptでハッシュ化"""
        pass

    def create_user(self, username: str, password: str) -> AuthResult:
        """新規ユーザー作成"""
        pass
```

**Implementation Notes**
- Integration: Flask-Loginと統合してセッション管理
- Validation: ユーザー名重複チェック、パスワード強度検証
- Risks: ブルートフォース攻撃 → Rate Limitingで緩和

#### ChatService

| Field | Detail |
|-------|--------|
| Intent | メッセージ送受信、検証、ルーティングを担当 |
| Requirements | 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.4, 6.2 |

**Responsibilities & Constraints**
- メッセージ検証: 空メッセージ拒否、最大長制限(1000文字)
- リアルタイム配信: Redis Pub/Subによるブロードキャスト
- 永続化: MessageRepositoryを通じてPostgreSQLに保存

**Dependencies**
- Outbound: MessageRepository — メッセージ永続化 (P0)
- Outbound: Redis — Pub/Sub配信 (P0)
- Inbound: SocketIOHandlers — イベント受信 (P0)

**Contracts**: [x] Service [x] Event [ ] API [ ] Batch [ ] State

##### Service Interface
```python
from typing import List
from dataclasses import dataclass
from datetime import datetime

@dataclass
class Message:
    id: int
    username: str
    text: str
    created_at: datetime

@dataclass
class SendMessageResult:
    success: bool
    message: Optional[Message]
    error: Optional[str]

class ChatService:
    def send_message(self, username: str, text: str) -> SendMessageResult:
        """
        メッセージを検証、配信、永続化する

        Preconditions:
        - username: 非空文字列
        - text: 非空文字列、最大1000文字

        Postconditions:
        - 成功時: メッセージがRedis Pub/SubとPostgreSQLに保存される
        - 失敗時: エラーメッセージを返却

        Invariants:
        - メッセージIDは一意
        - created_atはUTC
        """
        pass

    def validate_message(self, text: str) -> tuple[bool, Optional[str]]:
        """メッセージ検証: 空チェック、長さチェック"""
        pass
```

##### Event Contract
- **Published events**:
  - `new_message`: 新規メッセージ配信 — `{id, username, text, created_at}`
  - `message_error`: メッセージエラー — `{error: str}`
- **Subscribed events**:
  - `send_message`: メッセージ送信リクエスト — `{username: str, text: str}`
- **Ordering / delivery guarantees**: Redis Pub/Subはat-most-once配信、接続断時は再送信なし(PostgreSQL永続化で補完)

**Implementation Notes**
- Integration: Redis Pub/Subチャンネル名は`chat_room`固定
- Validation: DOMPurifyによるクライアント側サニタイズと組み合わせた多層防御
- Risks: Redis接続断 → Socket.IO自動再接続、PostgreSQL永続化で履歴保証

### Data Access Layer

#### MessageRepository

| Field | Detail |
|-------|--------|
| Intent | メッセージCRUD操作とデータベースアクセス抽象化 |
| Requirements | 3.3, 4.1, 4.2, 4.3 |

**Responsibilities & Constraints**
- データベース操作: INSERT, SELECT、トランザクション管理
- クエリ最適化: インデックス活用、最大100件制限
- データ整合性: ACID保証

**Dependencies**
- Outbound: PostgreSQL — データ永続化 (P0)
- External: SQLAlchemy — ORM (P0)
- Inbound: ChatService — メッセージ保存・取得 (P0)

**Contracts**: [x] Service [ ] API [ ] Event [ ] Batch [ ] State

##### Service Interface
```python
class MessageRepository:
    def save_message(self, username: str, text: str) -> Message:
        """
        メッセージをデータベースに保存

        Preconditions:
        - username, text: 非NULL

        Postconditions:
        - メッセージがmessagesテーブルに永続化される
        - 自動生成されたIDとタイムスタンプを持つMessageオブジェクト返却

        Invariants:
        - created_atはUTC
        - IDは自動インクリメント
        """
        pass

    def get_recent_messages(self, limit: int = 100) -> List[Message]:
        """
        最新メッセージをlimit件取得(時系列順)

        Preconditions:
        - limit: 1以上100以下

        Postconditions:
        - 最大limit件のメッセージを古い順に返却

        Invariants:
        - ORDER BY created_at ASC
        """
        pass
```

**Implementation Notes**
- Integration: SQLAlchemy ORMでPostgreSQL接続、接続プーリング設定
- Validation: limit値検証、SQLインジェクション対策(パラメータ化クエリ)
- Risks: PostgreSQL接続断 → リトライロジック(最大3回、指数バックオフ)

### Presentation Layer

#### ChatUI

| Field | Detail |
|-------|--------|
| Intent | チャットインターフェース、メッセージ表示、ユーザー入力処理 |
| Requirements | 5.1, 5.2, 5.3, 5.4, 5.5, 7.3 |

**Responsibilities & Constraints**
- ユーザー入力: メッセージ入力フィールド、送信ボタン
- メッセージ表示: チャット履歴エリア、自動スクロール
- XSS対策: DOMPurifyによる入力サニタイズ

**Dependencies**
- External: Socket.IO Client — WebSocket通信 (P0)
- External: DOMPurify — XSS対策 (P0)

**Contracts**: [ ] Service [ ] API [ ] Event [x] State

##### State Management
- **State model**:
  ```typescript
  interface ChatState {
    messages: Message[];
    currentUser: string;
    isConnected: boolean;
    isLoading: boolean;
  }
  ```
- **Persistence & consistency**: ローカルステート管理(Vanilla JS)、サーバーはステートレス
- **Concurrency strategy**: Socket.IOイベント駆動で状態更新、競合なし

**Implementation Notes**
- Integration: Socket.IO Clientでバックエンド接続、`new_message`イベント購読
- Validation: DOMPurify.sanitize()で全メッセージサニタイズ、textContent使用
- Risks: XSS脆弱性 → CSP設定、DOMPurify + textContentの多層防御

#### FlaskRoutes

| Field | Detail |
|-------|--------|
| Intent | HTTP APIエンドポイント、ページ表示 |
| Requirements | 1.2, 1.3, 6.3 |

**Responsibilities & Constraints**
- 認証エンドポイント: `/login` POST, `/logout` GET
- ページ表示: `/chat` GET(認証必須)
- エラーハンドリング: 500エラーページ

**Dependencies**
- Outbound: AuthService — 認証処理 (P0)
- External: Flask — ルーティングフレームワーク (P0)

**Contracts**: [ ] Service [x] API [ ] Event [ ] Batch [ ] State

##### API Contract

| Method | Endpoint | Request | Response | Errors |
|--------|----------|---------|----------|--------|
| POST | /login | `{username: str, password: str}` | redirect('/chat') または error page | 401 Unauthorized, 500 Server Error |
| GET | /logout | - | redirect('/login') | - |
| GET | /chat | - (session required) | HTML page | 401 Unauthorized (未認証), 500 Server Error |

**Implementation Notes**
- Integration: Flask-Loginで認証状態管理、`@login_required`デコレータ使用
- Validation: CSRF保護(Flask-WTF)、入力検証
- Risks: CSRF攻撃 → Flask-WTFによるトークン検証

#### SocketIOHandlers

| Field | Detail |
|-------|--------|
| Intent | WebSocketイベントハンドリング、リアルタイム通信 |
| Requirements | 2.1, 3.1, 6.1 |

**Responsibilities & Constraints**
- イベントハンドラ: `connect`, `disconnect`, `send_message`
- セッション検証: WebSocket接続時に認証確認
- メッセージルーティング: ChatServiceへの委譲

**Dependencies**
- Outbound: ChatService — メッセージ処理 (P0)
- External: Flask-SocketIO — WebSocketフレームワーク (P0)

**Contracts**: [ ] Service [ ] API [x] Event [ ] Batch [ ] State

##### Event Contract
- **Published events**:
  - `connected`: 接続成功 — `{username: str}`
  - `new_message`: 新規メッセージ — `{id: int, username: str, text: str, created_at: str}`
  - `error`: エラー通知 — `{message: str}`
- **Subscribed events**:
  - `send_message`: メッセージ送信 — `{text: str}` (usernameはセッションから取得)
- **Ordering / delivery guarantees**: Socket.IOはat-least-once配信、順序保証なし(タイムスタンプで補完)

**Implementation Notes**
- Integration: Flask-Loginセッションと統合、`@login_required`相当の検証
- Validation: セッション有効性確認、メッセージはChatServiceで検証
- Risks: 接続断 → Socket.IO自動再接続、切断イベントでUI更新

## Data Models

### Domain Model

**Aggregates**:
- **User Aggregate**: ユーザー情報とセッション(認証境界)
- **Message Aggregate**: メッセージとメタデータ(チャット履歴境界)

**Entities**:
- `User`: ユーザーID、ユーザー名、パスワードハッシュ、作成日時
- `Message`: メッセージID、送信者名、本文、作成日時

**Business Rules & Invariants**:
- ユーザー名は一意
- メッセージは削除不可(監査証跡)
- パスワードは平文保存禁止
- メッセージテキストは最大1000文字

### Logical Data Model

**Structure Definition**:
```
User
├── id: INTEGER (PK, AUTO_INCREMENT)
├── username: VARCHAR(50) (UNIQUE, NOT NULL)
├── password_hash: VARCHAR(255) (NOT NULL)
└── created_at: TIMESTAMP (DEFAULT CURRENT_TIMESTAMP)

Message
├── id: INTEGER (PK, AUTO_INCREMENT)
├── username: VARCHAR(50) (NOT NULL)
├── text: TEXT (NOT NULL, MAX 1000 chars)
└── created_at: TIMESTAMP (DEFAULT CURRENT_TIMESTAMP)
```

**Referential Integrity**:
- `Message.username`は外部キー制約なし(削除ユーザーのメッセージ保持のため)

**Consistency & Integrity**:
- **Transaction boundaries**: 単一メッセージ挿入はアトミック
- **Temporal aspects**: `created_at`はUTC、監査用タイムスタンプ

### Physical Data Model

**For Relational Databases (PostgreSQL)**:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);

CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    text TEXT NOT NULL CHECK (length(text) <= 1000),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_messages_created_at ON messages(created_at DESC);
```

**Indexes and Performance**:
- `idx_users_username`: ログイン時のユーザー検索高速化
- `idx_messages_created_at`: 最新メッセージ取得高速化(DESC順)

**Partitioning Strategy**: 初期実装では不要。将来的にメッセージ数増加時は`created_at`による月次パーティション検討

### Data Contracts & Integration

**API Data Transfer**:
```python
# Login Request
class LoginRequest:
    username: str  # 非空、最大50文字
    password: str  # 非空、最大100文字

# Message DTO
class MessageDTO:
    id: int
    username: str
    text: str  # DOMPurifyでサニタイズ済み
    created_at: str  # ISO 8601 format
```

**Event Schemas**:
- **new_message Event**:
  ```json
  {
    "id": 123,
    "username": "user1",
    "text": "Hello, world!",
    "created_at": "2025-11-16T10:30:00Z"
  }
  ```
- **Schema versioning**: 初期バージョンv1、将来的な拡張は新フィールド追加(後方互換性維持)

## Error Handling

### Error Strategy
3層エラーハンドリング: クライアント側検証 → サーバー側検証 → データベース制約

### Error Categories and Responses

**User Errors (4xx)**:
- `401 Unauthorized`: 認証失敗 → ログインページリダイレクト、エラーメッセージ表示
- `400 Bad Request`: 無効なメッセージ(空、長すぎる) → クライアント側でエラー表示、再入力促進
- `403 Forbidden`: セッション無効 → ログインページリダイレクト

**System Errors (5xx)**:
- `500 Internal Server Error`: データベース接続エラー → ユーザーフレンドリーなエラーページ、管理者通知
- `503 Service Unavailable`: Redis接続断 → 一時的にメッセージ送信不可通知、自動再接続試行

**Business Logic Errors (422)**:
- メッセージ長超過: 「メッセージは1000文字以内で入力してください」表示
- 重複ユーザー名: 「このユーザー名は既に使用されています」表示

### Error Flow

```mermaid
flowchart TD
    Start[ユーザー操作] --> Validate{クライアント側検証}
    Validate -->|失敗| ClientError[エラー表示]
    Validate -->|成功| SendRequest[サーバーリクエスト]
    SendRequest --> ServerValidate{サーバー側検証}
    ServerValidate -->|失敗| ServerError[エラーレスポンス]
    ServerValidate -->|成功| DBOperation[データベース操作]
    DBOperation --> DBCheck{DB操作成功?}
    DBCheck -->|失敗| DBError[500エラー + リトライ]
    DBCheck -->|成功| Success[成功レスポンス]

    ClientError --> End[終了]
    ServerError --> End
    DBError --> Retry{リトライ回数 < 3?}
    Retry -->|Yes| DBOperation
    Retry -->|No| FinalError[最終エラー表示]
    Success --> End
    FinalError --> End
```

### Monitoring
- **Error Tracking**: Python loggingモジュールでログ記録、ログレベル(ERROR, WARNING, INFO)
- **Logging**: 全エラーをファイル出力(`logs/app.log`)、本番環境では集約ログサービス(例: Sentry)統合推奨
- **Health Monitoring**: `/health`エンドポイントでRedis/PostgreSQL接続状態確認

## Testing Strategy

### Unit Tests
1. `AuthService.authenticate()`: パスワード検証ロジック、ハッシュ化、エラーケース
2. `ChatService.validate_message()`: 空メッセージ、長すぎるメッセージ、有効メッセージ
3. `MessageRepository.save_message()`: データベース書き込み、トランザクション
4. `MessageRepository.get_recent_messages()`: 最大100件取得、時系列順確認
5. bcryptハッシュ化: パスワードハッシュ化と検証の正確性

### Integration Tests
1. ログインフロー統合テスト: `/login` POSTからセッション作成まで
2. メッセージ送信フロー: WebSocket送信 → Redis Pub/Sub → PostgreSQL永続化
3. メッセージ受信フロー: Redis購読 → クライアント配信
4. 認証ミドルウェア: 未認証時の`/chat`アクセスリダイレクト
5. エラーハンドリング: 無効メッセージ送信時のエラーレスポンス

### E2E/UI Tests
1. ユーザー登録 → ログイン → メッセージ送信 → 他ユーザーが受信確認
2. メッセージ履歴表示: ページリロード後の履歴100件表示確認
3. XSS攻撃テスト: `<script>alert('XSS')</script>`送信時のサニタイズ確認
4. レスポンシブデザイン: モバイル/デスクトップでのUI表示確認
5. 接続断・再接続: WebSocket切断後の自動再接続動作確認

### Performance/Load Tests (将来的)
1. 同時接続100ユーザー: WebSocket接続安定性
2. 秒間100メッセージ送信: Redis Pub/Subスループット
3. PostgreSQL書き込み負荷: 秒間50件挿入時のレイテンシ
4. メッセージ履歴取得: 10,000件蓄積時の100件取得速度

## Security Considerations

### Threat Modeling
- **XSS攻撃**: DOMPurify + CSP + textContentの多層防御
- **CSRF攻撃**: Flask-WTFによるトークン検証
- **SQLインジェクション**: SQLAlchemyパラメータ化クエリ
- **セッションハイジャック**: HTTPS通信、Secure/HttpOnlyフラグ付きCookie

### Security Controls
- **Authentication**: bcryptパスワードハッシュ化(コスト係数12)、Flask-Loginセッション管理
- **Authorization**: ログイン必須ページは`@login_required`デコレータで保護
- **Data Protection**: HTTPS通信(TLS 1.2+)、パスワード平文保存禁止

### Compliance
- **GDPR**: ユーザーデータ削除機能(将来拡張)、データ保持ポリシー
- **Security Headers**: CSP, X-Content-Type-Options, X-Frame-Options設定

## Performance & Scalability

### Target Metrics
- **メッセージ配信レイテンシ**: <100ms (Redis Pub/Sub)
- **履歴取得時間**: <200ms (PostgreSQLインデックス活用)
- **同時接続数**: 100ユーザー(初期目標)

### Scaling Approaches
- **Horizontal Scaling**: Flask-SocketIOをeventletで実行、Nginx負荷分散
- **Redis Clustering**: 接続数増加時はRedis Cluster導入
- **PostgreSQL最適化**: 接続プーリング(PgBouncer)、インデックス最適化

### Caching Strategies
- **Redis**: 最近100件メッセージキャッシュ(TTL 1時間)
- **Flask Sessions**: Redisバックエンドでセッションストア

## Supporting References

### PostgreSQL Schema DDL
詳細なDDL定義は「Physical Data Model」セクション参照

### DOMPurify Configuration
```javascript
// XSS対策: 全HTMLタグ除去、テキストのみ許可
const cleanText = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: [],
  ALLOWED_ATTR: []
});
```

### Flask-SocketIO Configuration
```python
# eventletによる非同期I/O設定
socketio = SocketIO(app,
                    async_mode='eventlet',
                    cors_allowed_origins='*',  # 本番環境では制限必須
                    logger=True,
                    engineio_logger=True)
```
