# 機能一覧

> 出典: [YouCam API 公式サイト](https://yce.perfectcorp.com/ja/ai-api)、[公式ドキュメント](https://docs.perfectcorp.com/develop/introduction) の API リファレンス（2026年10月時点）。機能は随時追加されるため、最新の一覧は公式ドキュメントを確認してください。

YouCam API は、AI を使った美容・ファッション・画像／動画編集の機能を REST API で提供しています。Web サイト、EC サイト、スマホアプリ、ミニプログラムなどに組み込めます。

## 公式ドキュメントの基本ページ

| ページ | 内容 |
|---|---|
| [Introduction](https://docs.perfectcorp.com/develop/introduction) | サービス概要 |
| [Quick Start Guide](https://docs.perfectcorp.com/develop/quick_start_guide) | 最短で動かすための手順 |
| [API Server](https://docs.perfectcorp.com/develop/api_server) | 接続先サーバー（`https://yce-api-01.makeupar.com`） |
| [Rate Limit](https://docs.perfectcorp.com/develop/rate_limit) | リクエスト数の上限 |
| [File Retention Period](https://docs.perfectcorp.com/develop/file_retention_period) | アップロード・生成したファイルの保存期間 |

日本語での要点は [docs/getting-started.md](getting-started.md) にまとめています。

## AI 機能

### 共通機能

- ユニットの管理、タスク管理、ファイル管理

### 肌・顔・ボディ

- AI 肌診断
- AI 肌シミュレーション
- AI 顔色トーン分析
- AI 顔属性・比率分析
- AI エイジングシミュレーション
- AI フェイスシェイプ調整
- AI フェイスリフト
- AI スマイル
- AI ボディシェイプ調整
- AI バストシミュレーター
- AI フィッツパトリック肌タイプ分析
- AI 腹筋

### ビューティー

- AI メイクトランスファー
- AI メイクバーチャル試着
- AI ルックバーチャル試着
- AI ネイル再現
- AI ネイルバーチャル試着
- AI カラコンバーチャル試着
- AI ホワイトニング

### ヘア & ひげ

- AI ヘアスタイルバーチャル試着
- AI ヘアカラーバーチャル試着
- AI エクステバーチャル試着
- AI 前髪バーチャル試着
- AI ボリュームアップバーチャル試着
- AI ウェーブヘアバーチャル試着
- AI ひげスタイル生成
- AI 髪タイプ分析
- AI 髪の長さ分析
- AI くせ毛解析
- AI 毛髪密度分析

### ファッション

- AI 洋服バーチャル試着
- AI ファブリックバーチャル試着
- AI バッグバーチャル試着
- AI スカーフバーチャル試着
- AI シューズバーチャル試着
- AI 帽子バーチャル試着

### ジュエリー & ウォッチ

- AI 指輪バーチャル試着
- AI ブレスレットバーチャル試着
- AI 腕時計バーチャル試着
- AI イヤリングバーチャル試着
- AI ネックレスバーチャル試着

### 画像

- AI 顔入れ替え
- AI 画像拡張
- AI オブジェクト削除
- AI フォト高画質化
- AI 背景削除
- AI モノクロ写真のカラー化
- AI 写真ライティング
- AI カラー補正
- AI 背景変更
- AI 背景ぼかし
- AI 差し替え
- AI アバター生成
- AI ヘッドショット生成
- AI スタジオ生成
- AI 画像生成
- AI 透かし除去

### 動画

- AI 動画生成
- AI 動画高画質化
- AI 動画フェイススワップ
- AI 動画スタイル転送
- AI 動画消しゴム
- AI 動画背景置換

## 開発補助ツール

| ツール | 内容 |
|---|---|
| [API プレイグラウンド](https://docs.perfectcorp.com/develop/api_playground) | ブラウザ上で API を試し、サンプルコードを作れる環境 |
| [Webhook](https://docs.perfectcorp.com/develop/webhook) | AI タスクの完了（`success` / `error`）を HTTPS で通知する仕組み。[API コンソール](https://yce.makeupar.com/api-console/ja/webhook/) で最大 10 件まで登録できる。`webhook-signature` ヘッダーの署名（`v1,` に続く base64 の HMAC-SHA256）で正当性を確認できる。通知の本文には `created_at`・`data.task_id`・`data.task_status` が入る |
| [Skills](https://docs.perfectcorp.com/develop/agent_skills) | AI エージェント向けの「スキル」集（[GitHub: YouCam-API/skills](https://github.com/YouCam-API/skills)）。肌診断・メイク提案・ヘア・服の試着など 6 種類 |
| [CLI](https://docs.perfectcorp.com/develop/cli) | コマンドラインから AI タスクの実行・状態確認・残りユニットの確認ができるツール（`npm install -g @youcam_cli/youcam-cli`、Node.js 18 以上）。`youcam auth login <APIキー>` で保存した鍵（`~/.youcam-cli/credentials.json` に平文で保存）か、環境変数 `YOUCAM_CLI_API_KEY`（こちらが優先。`YOUCAM_API_KEY` とは名前が違う）を使う |
| [MCP](https://docs.perfectcorp.com/develop/mcp) | AI アシスタントから YouCam API を呼び出せる MCP サーバー。詳しくは [docs/mcp.md](mcp.md) |

## トラブルシューティング

公式ドキュメントには、エラーコード一覧・よくある質問・デバッグガイドがあります。日本語での要点は [docs/troubleshooting.md](troubleshooting.md) にまとめています。
