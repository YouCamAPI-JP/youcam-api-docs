# はじめに

> 出典: [公式 Quick Start Guide](https://docs.perfectcorp.com/develop/quick_start_guide) / [API Server](https://docs.perfectcorp.com/develop/api_server) / [AI Skin Analysis リファレンス](https://docs.perfectcorp.com/reference/ai_skin_analysis)（2026年12月時点の内容で確認）。最新の正式仕様は公式ドキュメントを優先してください。

## 1. アカウント登録と API キーの取得

1. [YouCam API 公式サイト](https://yce.perfectcorp.com/ja/ai-api) で無料アカウントを登録します。
2. 利用するには「ユニット（Unit）」が必要です。プランを購入・契約してユニットを用意します。AI 機能ごとに消費ユニット数が異なります（肌診断の例は [docs/examples.md](examples.md#消費ユニット) を参照）。
3. [API コンソール](https://yce.makeupar.com/api-console/ja/api-keys/) で API キーを発行します。契約プラン・残りユニット・利用履歴もここで確認できます。

> **注意:** シークレットキーは**発行したときにしか表示されません**。後から再表示できないため、発行直後に安全な場所へ保存してください（公式 FAQ より）。

## 2. 認証方法

認証は **API キーを Bearer トークンとして送る方式**です。すべてのリクエストのヘッダーに次を付けます。

```
Authorization: Bearer <あなたのAPIキー>
```

署名付きリクエストやトークン取得用の別エンドポイントは不要です。

よくある間違い（公式 Debugging Guide より）:

- `Bearer ` の部分を付け忘れる
- キーを `<` `>` で囲んだまま送ってしまう
- 無効・誤ったキーを使っている

APIキーはリポジトリやコードに直接書かず、環境変数などで管理します。

```bash
# .env の例（.gitignore に必ず追加すること）
YOUCAM_API_KEY=your_api_key_here
```

## 3. 接続先サーバー

すべての API は次のサーバーで提供されています。

```
https://yce-api-01.makeupar.com
```

## 4. API 利用の基本的な流れ

すべての AI 機能で共通の流れです。YouCam API の AI 機能は「**非同期タスク**」方式です。結果はすぐには返らず、タスクを作ってから完了を確認します。

1. **ファイル登録**: File API（`POST /s2s/v2.0/file`）にファイル情報を送り、アップロード先 URL と `file_id` を受け取る
2. **アップロード**: 受け取った URL に画像を `PUT` で送る
   - ⚠️ File API を呼ぶだけではアップロードされません。この手順を忘れると、後の AI API で 404（Not Found）または 500（`unknown_internal_error`）エラーになります。
   - アップロードの代わりに、公開されている画像 URL を直接指定することもできます。
3. **タスク作成**: 機能ごとの API（例: `POST /s2s/v2.0/task/skin-analysis`）に `file_id` を渡し、`task_id` を受け取る
4. **状態確認（ポーリング）**: `GET /s2s/v2.0/task/skin-analysis/<task_id>` を一定間隔で呼び、`task_status` が `success` か `error` になるまで待つ
   - 処理中は `running` と表示されます。ユニットが消費されるのは `success` になったときだけです。
   - ポーリングの代わりに [Webhook](https://docs.perfectcorp.com/develop/webhook) で完了通知を受け取ることもできます。
5. **結果の取得**: `success` のレスポンスに含まれる結果（スコアや画像 URL）を使う

具体的なリクエスト・レスポンス例は [docs/examples.md](examples.md) を参照してください。

## 5. 動作確認

いちばん手軽なのは、公式の [API Playground](https://yce.makeupar.com/api-console/ja/api-playground/ai-skin-analysis/) を使う方法です。ブラウザ上で API キーを設定し、機能を選んでパラメータを入れて実行でき、サンプルコードも自動で作られます。

コマンドラインで試す場合は、まず File API でファイル登録ができるか確認します。

```bash
curl --request POST \
  --url https://yce-api-01.makeupar.com/s2s/v2.0/file \
  --header "Authorization: Bearer $YOUCAM_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "files": [
      {
        "content_type": "image/png",
        "file_name": "sample.png",
        "file_size": 547541
      }
    ]
  }'
```

`"status": 200` と `file_id` が返ってくれば、認証と接続は成功です（`file_size` は実際のファイルのバイト数にしてください）。

## 6. リクエスト数の上限とファイルの保存期間

**レート制限**（[公式 Rate Limit](https://docs.perfectcorp.com/develop/rate_limit)）

| 対象 | 上限 |
|---|---|
| IP アドレスごと | 300 秒あたり 250 リクエストまで |
| アクセストークンごと | 300 秒あたり 250 リクエストまで |

- 両方の上限が同時に適用されます。どちらかを超えると HTTP 429 が返ります。
- 公式では、1 秒あたり約 5 リクエスト程度に抑えることが推奨されています。

**ファイル保持期間**（[公式 File Retention Period](https://docs.perfectcorp.com/develop/file_retention_period)）

| 対象 | 保持期間 |
|---|---|
| アップロードしたファイルと `file_id` | 30 日 |
| `task_id` | 作成から 30 日 |
| 結果のダウンロード URL | 発行から 2 時間 |
| アップロード・生成された画像／動画 | 30 日後に自動削除 |

ダウンロード URL の期限（2 時間）が切れても、`task_id` を使って新しい URL を取り直せます。

## 次に読むページ

- [docs/features.md](features.md) — 提供されている機能・API カテゴリ
- [docs/examples.md](examples.md) — リクエスト例
- [docs/mcp.md](mcp.md) — AI エージェント（MCP）からの利用
- [docs/troubleshooting.md](troubleshooting.md) — よくあるエラー
