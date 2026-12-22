# トラブルシューティング

> 出典: 公式ドキュメントの [Error Codes](https://docs.perfectcorp.com/develop/error_codes) / [FAQ](https://docs.perfectcorp.com/develop/faq) / [Debugging Guide](https://docs.perfectcorp.com/develop/debugging_guide) / [Rate Limit](https://docs.perfectcorp.com/develop/rate_limit) / [File Retention Period](https://docs.perfectcorp.com/develop/file_retention_period)（2026年12月時点）。最新の一次情報は公式を確認してください。

## よくあるエラーと対処法

| 状況 | 主な原因 | 対処 |
|---|---|---|
| 認証エラー（400 / 401 `InvalidAccessToken`） | `Authorization` ヘッダーの書き方の誤り、キーの誤り・失効 | `Authorization: Bearer <APIキー>` の形になっているか確認（`Bearer ` の付け忘れ、`<>` の消し忘れに注意）。キーが有効かを API コンソールで確認 |
| AI API が 404（Not Found）または 500（`unknown_internal_error`）になる | File API を呼んだだけで、画像をアップロードしていない | File API が返した URL に画像を `PUT` してから、AI API を呼ぶ |
| `InvalidTaskId` エラー | 保持期間を過ぎた `task_id` の状態を確認した | タスク作成後は、期間内に一定間隔でポーリングする（または Webhook を使う） |
| 429 エラー | レート制限（300 秒あたり 250 リクエスト）を超えた | 1 秒あたり約 5 リクエストに抑える |
| `InvalidParameters`（400） | パラメータの誤り。例: 肌診断で SD と HD の項目を混在、項目名のつづり間違い | リクエストの値を公式リファレンスと照らし合わせる |
| ID の値が別のものと同じに見える（Postman／ブラウザ） | JavaScript は大きな整数を正確に扱えず、丸められてしまう | `json-bigint` などを使い、ID を文字列として扱う |
| 肌診断が `error_src_face_too_small` などで失敗する | 画像の条件（顔の大きさ・解像度・明るさ）を満たしていない | [肌診断の画像の条件](examples.md#画像の条件) と [エラー](examples.md#注意点) を確認する。顔の横幅は画像の横幅の 60% より大きくする |
| 結果画像がダウンロードできない | ダウンロード URL の有効期限（2 時間）切れ | `task_id` を使って新しい URL を取り直す |

## エラーコード一覧

タスクの処理に失敗したときに返る、共通のコードです。機能ごとのコード（肌診断の `error_src_face_too_small` など）は、各機能のページを参照してください。

| コード | 意味 |
|---|---|
| `exceed_max_filesize` | 入力ファイルが大きすぎる |
| `invalid_parameter` | パラメータの値が不正 |
| `error_download_image` / `error_download_mask` / `error_download_video` | 元画像・マスク画像・動画を取得できなかった |
| `error_decode_image` / `error_decode_mask` / `error_decode_video` | 元画像・マスク画像・動画を読み込めなかった |
| `error_nsfw_content_detected` | 元画像に不適切な内容が検出された |
| `exceed_nsfw_retry_limits` | 不適切な画像の生成を避けるため、再試行の上限に達した |
| `error_no_face` | 顔が検出されなかった |
| `error_multiple_people` | 複数の人物が写っている |
| `error_large_face_angle` | 顔の角度が大きすぎる |
| `error_face_parsing` | 顔のパーツの解析に失敗した |
| `error_pose` | 体のポーズを検出できなかった |
| `error_no_shoulder` | 肩が写っていない |
| `error_hair_too_short` | 髪が短すぎる |
| `error_bald_image` | 髪がない（スキンヘッド）画像 |
| `error_unsupport_ratio` | 画像の縦横比に対応していない |
| `error_unexpected_video_duration` | 動画の長さが想定と合わない |
| `error_inference` | AI 処理中にエラーが発生した |
| `error_upload` | 結果画像のアップロードに失敗した |
| `unknown_internal_error` | その他の内部エラー |

## よくある質問

- **ユニット（Unit）とは？** YouCam API の利用に使う単位です。機能ごとに消費量が異なります（肌診断はアドオンなしで 1 回 9〜22 ユニット。[一覧](examples.md#消費ユニット)）。
- **シークレットキーをもう一度見たい** 発行時にしか表示されないため、再表示できません。発行直後に保存してください。
- **どんな環境から使える？** 標準的な REST API なので、サーバー間通信・スマホアプリ・Web ブラウザから利用できます。
- **Wix や WooCommerce の公式連携ガイドは？** 公式ガイドはありませんが、一般的な HTTP リクエストを送れる環境であれば連携できます。

## お問い合わせ

- 公式サポート（英語）: YouCamOnlineEditor_API@perfectcorp.com
- 日本国内のお問い合わせ: sales_pfj@perfectcorp.com
- 本リポジトリの内容に関する指摘: Issue / Pull Request でお願いします

## 関連ページ

- [docs/getting-started.md](getting-started.md)
- [docs/features.md](features.md)
- [docs/examples.md](examples.md)
