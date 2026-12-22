# 使用例

> 出典: [公式 AI Skin Analysis リファレンス](https://docs.perfectcorp.com/reference/ai_skin_analysis)（2026年12月時点）。

## AI 肌診断を使う

1 枚の正面の自撮り写真から、しわ・毛穴・キメ・ニキビなどの肌状態をスコア化する API です。

### 画像の条件

| 項目 | SD（標準） | HD（高精細） |
|---|---|---|
| 短辺の最小サイズ | 480px 以上 | 1080px 以上 |
| 長辺 | 2560px を超えると自動で縮小 | 同左 |
| ファイルサイズ | 10MB 未満 | 同左 |
| 形式 | jpg / jpeg / png | 同左 |

- 顔の横幅が、画像の横幅の **60% より大きい** 必要があります（満たさないと `error_src_face_too_small` になります）。目安は画像の横幅の 60〜80% です。
- 横長より縦長（ポートレート）の写真が強く推奨されています。正面を向き、ぶれや顔の隠れがないようにします。
- 髪は結ばずに下ろし、カメラをまっすぐ見て撮影します。

### 診断できる項目（`dst_actions`）

SD と HD でそれぞれ 16 項目あります。HD の項目名には `hd_` が付きます。

| 内容 | SD | HD |
|---|---|---|
| しわ | `wrinkle` | `hd_wrinkle` |
| 上まぶたのたるみ | `droopy_upper_eyelid` | `hd_droopy_upper_eyelid` |
| 下まぶたのたるみ | `droopy_lower_eyelid` | `hd_droopy_lower_eyelid` |
| ハリ | `firmness` | `hd_firmness` |
| ニキビ | `acne` | `hd_acne` |
| うるおい | `moisture` | `hd_moisture` |
| 目の下のふくらみ | `eye_bag` | `hd_eye_bag` |
| クマ | `dark_circle_v2` | `hd_dark_circle` |
| シミ | `age_spot` | `hd_age_spot` |
| 明るさ・つや | `radiance` | `hd_radiance` |
| 赤み | `redness` | `hd_redness` |
| 皮脂 | `oiliness` | `hd_oiliness` |
| 毛穴 | `pore` | `hd_pore` |
| キメ | `texture` | `hd_texture` |
| 目の下のくぼみ（ティアトラフ） | `tear_trough` | `hd_tear_trough` |
| 肌タイプ | `skin_type` | `hd_skin_type` |

- SD のクマだけ名前が `dark_circle_v2` です（HD は `hd_dark_circle`）。つづりを間違えるとエラーになります。
- HD の毛穴（額・鼻・頬・全体）としわ（額・眉間・目尻・目の周り・ほうれい線・マリオネットライン・全体）は、部位ごとにも評価されます。肌タイプは SD・HD とも、全体・T ゾーン・U ゾーンで評価されます。
- 1 回のリクエストに SD と HD の項目を混ぜることはできません。

### 消費ユニット

1 回の診断で消費するユニットは、指定した項目の数で決まります。

| 項目の数 | SD | HD |
|---|---|---|
| 1〜4 | 9 | 12 |
| 5〜8 | 12 | 16 |
| 9〜12 | 14 | 20 |
| 13〜16 | 16 | 22 |

この消費量は V2.0（`/s2s/v2.0/task/skin-analysis`）と V2.1 で同じです。V2.1 では、アドオンを付けるとさらに加算されます。

| 項目の数 | Advanced Skin Report | Product Recommendation |
|---|---|---|
| 1〜4 | +15 | +10 |
| 5〜8 | +25 | +15 |
| 9〜12 | +35 | +20 |
| 13〜16 | +40 | +25 |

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

- `dst_actions`: 診断したい項目のリスト（[診断できる項目](#診断できる項目dst_actions) を参照）。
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

- 成功時には、結果画像を再アップロードせずに次の AI タスクへ渡せる `dst_id` も返ります。
- 公式リファレンスにある ZIP 形式の結果では、`score_info.json` に項目ごとのスコアのほか、総合スコア（`all.score`、1〜100）と肌年齢（`skin_age`）が入ります。

### 注意点

- **File API を呼んだだけで満足しない**: ステップ 2 の `PUT` を忘れると、タスク作成時に 404（Not Found）または 500（`unknown_internal_error`）エラーになります。
- **SD と HD の項目は混ぜられない**: 同じリクエストで両方を指定すると、次のエラーになります。

  ```json
  { "status": 400, "error": "cannot mix HD and SD dst_actions", "error_code": "InvalidParameters" }
  ```

- **項目名のつづり間違い**: 存在しない項目名を指定すると `"error": "Not available dst_action abc123"`（`InvalidParameters`）になります。
- **処理時間は保証されない**: 完了までの時間は決まっていないため、必ずポーリング（または Webhook）で状態を確認します。`task_id` は作成から 30 日有効です。結果のダウンロード URL の有効期限は 2 時間なので、切れたら `task_id` で取り直します。
- **画像が条件を満たさないときのエラー**: 肌診断では、次のエラーが返ることがあります。

  | コード | 意味 |
  |---|---|
  | `error_below_min_image_size` | 画像の解像度が小さすぎる |
  | `error_exceed_max_image_size` | 画像の解像度が大きすぎる |
  | `error_src_face_too_small` | 顔が小さすぎる（顔の横幅が画像の横幅の 60% 以下） |
  | `error_src_face_out_of_bound` | 顔が画像の外にはみ出している |
  | `error_lighting_dark` | 画像が暗すぎる |

- **ユニットの消費**: 消費は `success` になったときだけです。`error` のときは消費されません。消費量は [消費ユニット](#消費ユニット) を参照してください。

---
