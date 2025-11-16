# Implementation Plan

## プロジェクトセットアップ

- [ ] 1. 開発環境とプロジェクト構造の初期化
- [ ] 1.1 Pythonプロジェクトと依存関係の設定
  - Python 3.11+の仮想環境を作成
  - requirements.txtに必要なパッケージを定義: Flask 3.x, Flask-SocketIO 5.x, Flask-Login 0.6.x, bcrypt 4.x, SQLAlchemy 2.x, psycopg2 2.9.x, redis-py 5.x, eventlet
  - プロジェクト構造を作成: app/(models, services, routes), static/, templates/
  - _Requirements: 7.2_

- [ ] 1.2 (P) PostgreSQLデータベースのセットアップ
  - PostgreSQL 15.xをローカル環境にインストール
  - チャットアプリ用データベース作成
  - usersテーブルとmessagesテーブルのDDLを実行(idx_users_username, idx_messages_created_atインデックス含む)
  - SQLAlchemy接続設定を環境変数で管理
  - _Requirements: 1.4, 7.1_

- [ ] 1.3 (P) Redisのセットアップとテスト
  - Redis 7.xをローカル環境にインストール
  - Redis接続テスト(Pub/Sub動作確認)
  - Redis接続設定を環境変数で管理
  - _Requirements: 3.1_

## データモデルと永続化層

- [ ] 2. データベースモデルの実装
- [ ] 2.1 UserモデルとMessageモデルの作成
  - SQLAlchemy ORMでUserモデル定義: id, username, password_hash, created_at
  - SQLAlchemy ORMでMessageモデル定義: id, username, text, created_at
  - モデルのバリデーション制約を実装(username一意性、text最大1000文字)
  - データベースマイグレーション(Alembicまたは手動DDL)
  - _Requirements: 1.1, 2.4, 7.1_

- [ ] 2.2 MessageRepositoryの実装
  - save_message()メソッド: PostgreSQLへのINSERT操作、トランザクション管理
  - get_recent_messages()メソッド: 最大100件取得、created_at ASC順
  - SQLインジェクション対策(パラメータ化クエリ)
  - 接続プーリング設定
  - エラーハンドリングとリトライロジック(最大3回、指数バックオフ)
  - _Requirements: 3.3, 4.1, 4.2, 4.3_

- [ ] 2.3* MessageRepositoryの単体テスト
  - save_message()のテスト: 正常系、エラー系、トランザクション確認
  - get_recent_messages()のテスト: 100件制限、時系列順、空の場合
  - _Requirements: 3.3, 4.1, 4.2, 4.3_

## 認証システム

- [ ] 3. ユーザー認証機能の実装
- [ ] 3.1 AuthServiceの実装
  - authenticate()メソッド: ユーザー名でDB検索、bcryptパスワード検証
  - hash_password()メソッド: bcryptハッシュ化(コスト係数12)
  - create_user()メソッド: 新規ユーザー登録、重複チェック
  - AuthResult型の定義とエラーメッセージ管理
  - _Requirements: 1.1, 1.3, 7.1_

- [ ] 3.2 Flask-Loginセッション管理の設定
  - Flask-Loginの初期化とUserLoaderの実装
  - セッションシークレットキーの環境変数設定
  - Redisをセッションストアとして設定(Flask-Sessionライブラリ使用)
  - セッションCookieにSecure/HttpOnlyフラグ設定
  - _Requirements: 1.4, 7.4_

- [ ] 3.3* AuthServiceの単体テスト
  - authenticate()のテスト: 正常認証、パスワード不一致、ユーザー不存在
  - hash_password()のテスト: bcrypt検証
  - create_user()のテスト: 正常登録、重複ユーザー名エラー
  - _Requirements: 1.1, 1.3, 7.1_

## HTTP APIとルーティング

- [ ] 4. Flask HTTPエンドポイントの実装
- [ ] 4.1 ログインページとログアウト機能
  - GET /login: ログインフォーム表示
  - POST /login: AuthServiceで認証、成功時にセッション作成、/chatへリダイレクト
  - 認証失敗時のエラーメッセージ表示
  - GET /logout: セッション破棄、/loginへリダイレクト
  - Flask-WTFによるCSRF保護
  - _Requirements: 1.1, 1.2, 1.3_

- [ ] 4.2 チャット画面の表示
  - GET /chat: @login_requiredデコレータで認証必須化
  - 未認証時のログインページリダイレクト
  - チャットUIのHTMLテンプレート表示
  - _Requirements: 1.2, 1.3_

- [ ] 4.3 エラーハンドラの実装
  - 500エラーページ: ユーザーフレンドリーなエラーメッセージ
  - Pythonロギング設定: logs/app.logへの出力
  - /healthエンドポイント: Redis/PostgreSQL接続状態確認
  - _Requirements: 6.3, 6.4_

- [ ] 4.4* HTTPエンドポイントの統合テスト
  - ログインフロー: 正常ログイン、無効な認証情報
  - 認証ミドルウェア: 未認証時の/chatアクセスリダイレクト
  - CSRF保護の動作確認
  - _Requirements: 1.1, 1.2, 1.3_

## チャットビジネスロジック

- [ ] 5. ChatServiceとメッセージ処理
- [ ] 5.1 ChatServiceのメッセージ検証機能
  - validate_message()メソッド: 空メッセージ拒否、1000文字制限
  - 検証エラー時の詳細メッセージ生成
  - _Requirements: 2.3_

- [ ] 5.2 ChatServiceのメッセージ送信機能
  - send_message()メソッド: 検証 → Redis Pub/Sub配信 → PostgreSQL永続化
  - メッセージオブジェクト生成(username, text, created_at UTC)
  - SendMessageResult型の定義
  - Redis Pub/Subチャンネル名: "chat_room"
  - 並列処理: Redis配信とPostgreSQL書き込みを同時実行
  - _Requirements: 2.1, 2.2, 2.4, 3.1_

- [ ] 5.3 Redis接続とエラーハンドリング
  - Redis接続プール設定
  - Redis接続断時の自動再接続ロジック
  - PostgreSQL書き込み失敗時のリトライ(最大3回)
  - _Requirements: 6.2_

- [ ] 5.4* ChatServiceの単体テスト
  - validate_message(): 空、1000文字超、有効メッセージ
  - send_message(): 正常送信、検証エラー、DB/Redis接続エラー
  - _Requirements: 2.1, 2.3, 2.4, 3.1, 6.2_

## WebSocketリアルタイム通信

- [ ] 6. Flask-SocketIO設定とイベントハンドラ
- [ ] 6.1 Flask-SocketIOの初期化
  - SocketIOインスタンス作成: async_mode='eventlet'
  - CORS設定(開発環境では'*'、本番環境では制限)
  - eventletによる非同期I/O設定
  - _Requirements: 2.1, 3.1_

- [ ] 6.2 WebSocketイベントハンドラの実装
  - connectイベント: セッション検証、connectedイベント送信
  - disconnectイベント: 切断ログ記録
  - send_messageイベント: ChatServiceへの委譲、new_messageイベントブロードキャスト
  - errorイベント: エラー通知送信
  - _Requirements: 2.1, 3.1, 6.1_

- [ ] 6.3 Redis Pub/Subサブスクライバの実装
  - "chat_room"チャンネルの購読
  - 受信メッセージの全接続クライアントへのブロードキャスト
  - Socket.IOのat-least-once配信保証活用
  - _Requirements: 3.1, 3.2_

- [ ] 6.4* WebSocketイベントの統合テスト
  - メッセージ送信フロー: クライアント送信 → サーバー配信 → 他クライアント受信
  - 接続/切断イベントの動作確認
  - _Requirements: 2.1, 3.1, 3.2, 6.1_

## フロントエンドUI

- [ ] 7. チャットUIの実装
- [ ] 7.1 HTML構造とレスポンシブデザイン
  - チャット履歴表示エリア(div#chat-history)
  - メッセージ入力フィールド(input#message-text)と送信ボタン
  - ログアウトボタン
  - CSSメディアクエリでレスポンシブ対応(モバイル/デスクトップ)
  - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [ ] 7.2 Socket.IO Clientの統合
  - Socket.IO Client 4.xライブラリの読み込み
  - WebSocket接続確立: connectedイベント購読
  - send_messageイベント送信機能
  - new_messageイベント購読とメッセージ表示
  - _Requirements: 2.1, 3.1, 3.2_

- [ ] 7.3 XSS対策とメッセージサニタイズ
  - DOMPurify 3.xライブラリの読み込み
  - 全メッセージテキストのサニタイズ処理(ALLOWED_TAGS: [], ALLOWED_ATTR: [])
  - textContentを使用したDOM操作
  - Content Security Policy (CSP)ヘッダー設定(インラインスクリプト禁止)
  - _Requirements: 7.3_

- [ ] 7.4 メッセージ表示とUI動作
  - メッセージ一覧の時系列順表示(古い順 → 新しい順)
  - 新規メッセージ追加時の自動スクロール(scrollIntoView())
  - ローディングインジケーター表示(メッセージ送信中、履歴読み込み中)
  - 送信者名、メッセージ本文、タイムスタンプの表示フォーマット
  - _Requirements: 2.5, 3.2, 3.3, 3.4, 4.4, 5.5_

- [ ] 7.5 クライアント側エラーハンドリング
  - 空メッセージ送信時のクライアント側検証とエラー表示
  - WebSocket接続断時のエラーメッセージ表示
  - サーバーエラー受信時のユーザーフレンドリーなメッセージ表示
  - _Requirements: 2.3, 6.1, 6.2_

- [ ] 7.6 チャット履歴の初期ロード
  - ページ読み込み時のMessageRepository.get_recent_messages()呼び出し
  - 最大100件のメッセージ取得と表示
  - ローディング状態の管理
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

## 統合とエンドツーエンドテスト

- [ ] 8. システム全体の統合
- [ ] 8.1 システム全体の配線
  - Flask, Flask-SocketIO, AuthService, ChatService, MessageRepositoryの統合
  - 環境変数管理(.envファイルまたはシステム環境変数)
  - 設定ファイルの整理(config.py)
  - アプリケーションエントリーポイント(app.py)の作成
  - _Requirements: 1.4, 6.4_

- [ ] 8.2 E2Eテストシナリオ
  - ユーザー登録 → ログイン → メッセージ送信 → 他ユーザー受信確認
  - ページリロード後のメッセージ履歴100件表示確認
  - XSS攻撃テスト: `<script>alert('XSS')</script>`送信時のサニタイズ確認
  - モバイル/デスクトップでのレスポンシブUI確認
  - WebSocket切断後の自動再接続動作確認
  - _Requirements: 1.1, 1.2, 2.1, 3.1, 3.2, 4.1, 4.2, 5.4, 7.3_
