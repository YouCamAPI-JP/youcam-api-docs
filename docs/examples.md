# 使用例

> 出典: [公式 AI Skin Analysis リファレンス](https://docs.perfectcorp.com/reference/ai_skin_analysis)（2026年10月時点）。

## AI 肌診断を使う

1 枚の正面の自撮り写真から、しわ・毛穴・キメ・ニキビなどの肌状態をスコア化する API です。

### 画像の条件

| 項目 | SD（標準） | HD（高精細） |
|---|---|---|
| 短辺の最小サイズ | 480px 以上 | 1080px 以上 |
| 長辺 | 2560px を超えると自動で縮小 | 同左 |
| ファイルサイズ | 10MB 未満 | 同左 |
| 形式 | jpg / jpeg / png | 同左 |

- 顔が画像の横幅の 60〜80% 程度を占める、正面向きの写真が推奨されています。
- 髪は結ばずに下ろし、カメラをまっすぐ見て撮影します。

### ステップ 1: ファイルを登録する

**リクエスト**

```bash
curl --request POST \
  --url https://yce-api-01.makeupar.com/s2s/v2.0/file \
  --header "Authorization: Bearer $YOUCAM_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "files": [
      {
        "content_type": "image/png",
        "file_name": "selfie.png",
        "file_size": 547541
      }
    ]
  }'
```

**レスポンス（抜粋）**

```json
{
  "status": 200,
  "data": {
    "files": [
      {
        "content_type": "image/png",
        "file_name": "selfie.png",
        "file_id": "SaGaqpDg...",
        "requests": [
          {
            "method": "PUT",
            "url": "https://yce-us.s3-accelerate.amazonaws.com/...",
            "headers": {
              "Content-Length": "547541",
              "Content-Type": "image/png"
            }
          }
        ]
      }
    ]
  }
}
```

### ステップ 2: 画像をアップロードする

ステップ 1 で返ってきた `requests[].url` に、指定された `headers` を付けて画像を `PUT` します。

```bash
curl --location --request PUT 'https://yce-us.s3-accelerate.amazonaws.com/...' \
  --header 'Content-Type: image/png' \
  --header 'Content-Length: 547541' \
  --data-binary @'./selfie.png'
```

### ステップ 3: 肌診断タスクを作る

**リクエスト**

```bash
curl --request POST \
  --url https://yce-api-01.makeupar.com/s2s/v2.0/task/skin-analysis \
  --header "Authorization: Bearer $YOUCAM_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "src_file_id": "SaGaqpDg...",
    "dst_actions": ["wrinkle", "pore", "texture", "acne"],
    "miniserver_args": {
      "enable_mask_overlay": true
    },
    "format": "json"
  }'
```

- `dst_actions`: 診断したい項目のリスト。
- `enable_mask_overlay`: `true` にすると、すべての診断結果を 1 枚の画像に重ねて出力します。初期値（`false`）では項目ごとに別の画像が出力されます。
- 他にも細かいオプションがあります。全項目は公式リファレンスの「Inputs & Outputs」を参照してください。

**レスポンス**

```json
{
  "status": 200,
  "data": {
    "task_id": "SaGaqpDg..._GPi6NqQ3..."
  }
}
```

### ステップ 4: 処理結果を確認する

```bash
curl --request GET \
  --url https://yce-api-01.makeupar.com/s2s/v2.0/task/skin-analysis/<task_id> \
  --header "Authorization: Bearer $YOUCAM_API_KEY" \
  --header "Content-Type: application/json"
```

**レスポンス（成功時・抜粋）**

```json
{
  "status": 200,
  "data": {
    "results": {
      "output": [
        {
          "type": "texture",
          "ui_score": 68,
          "raw_score": 57.33,
          "mask_urls": ["https://yce-us.s3-accelerate.amazonaws.com/...texture_output.jpg"]
        },
        {
          "type": "pore",
          "ui_score": 92,
          "raw_score": 95.34,
          "mask_urls": ["https://yce-us.s3-accelerate.amazonaws.com/...pore_output.jpg"]
        }
      ]
    },
    "task_status": "success"
  }
}
```

| 項目 | 意味 |
|---|---|
| `ui_score` | 画面表示向けの分かりやすいスコア |
| `raw_score` | 解析の生スコア |
| `mask_urls` | 検出結果を示すマスク画像の URL |

### 注意点

- **File API を呼んだだけで満足しない**: ステップ 2 の `PUT` を忘れると、タスク作成時に 404 / 500 エラーになります。
- **SD と HD の項目は混ぜられない**: 同じリクエストで両方を指定すると、次のエラーになります。

  ```json
  { "status": 400, "error": "cannot mix HD and SD dst_actions", "error_code": "InvalidParameters" }
  ```

- **項目名のつづり間違い**: 存在しない項目名を指定すると `"error": "Not available dst_action abc123"`（`InvalidParameters`）になります。
- **処理時間は保証されない**: 完了までの時間は決まっていないため、必ずポーリング（または Webhook）で状態を確認します。公式リファレンスでは、完了後の処理結果は 24 時間保持されると記載されています。
- **ユニットの消費**: 消費は `success` になったときだけです。`error` のときは消費されません。

---
