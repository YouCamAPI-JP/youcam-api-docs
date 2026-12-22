# YouCam API 公式日本語ドキュメント

> 本リポジトリは、パーフェクト株式会社（Perfect Corp. 日本法人）が運営する **YouCam API 日本向け公式アカウント（[@YouCamAPI-JP](https://github.com/YouCamAPI-JP)）** によるドキュメントです。
> 最新の一次情報・正式な仕様は英語版の[公式ドキュメント](https://docs.perfectcorp.com/develop/introduction)もあわせてご確認ください。

## YouCam API概要

YouCam API は、画像・動画生成をはじめ、AI肌解析やバーチャル試着など、50種類以上の最先端AI機能をAPIとして提供する開発者向けサービスです。マルチプラットフォームに対応しており、Webサイトやアプリへスムーズに組み込むことが可能。大手企業で採用されている高度な解析・試着サービスを、ゼロから開発することなく実装でき、品質と開発スピードを両立します。

本リポジトリでは、公式ドキュメントの内容を日本語で分かりやすく解説し、実装時に役立つ補足情報やサンプルをまとめています。

## 特徴

- 公式ドキュメントに準拠した日本語ガイド
- 日本語での問い合わせ・サポート窓口の案内
- クイックスタート〜トラブルシューティングまでを一気通貫でカバー

## このドキュメントについて

| 項目 | 内容 |
|---|---|
| 運営 | パーフェクト株式会社（Perfect Corp. 日本法人）マーケティング担当 |
| 対象読者 | YouCam API を初めて使う日本の開発者 |
| 前提 | YouCam APIへのユーザー登録ならびにAPIアクセスキーの取得（[公式サイト](https://yce.perfectcorp.com/ja/ai-api)から申請） |
| APIドキュメント（英語原文） | [公式ドキュメント](https://docs.perfectcorp.com/develop/introduction) |

## ご利用にあたって

- APIキーやアクセストークンは**絶対にコードやリポジトリに含めないでください**（`.env` 等で管理し、`.gitignore` で除外）。
- 内容の正確性には注意していますが、最新の正式仕様は英語版公式ドキュメントを優先してください。
- 内容の誤り・改善提案は Issue でお知らせください。

## クイックスタート

詳細は [docs/getting-started.md](docs/getting-started.md) を参照してください。

1. [公式サイト](https://yce.perfectcorp.com/ja/ai-api)でアカウント登録・API キーを取得
2. 認証情報を環境変数に設定
3. サンプルリクエストを実行して疎通確認

## ドキュメント一覧

- [docs/getting-started.md](docs/getting-started.md) — 環境構築とはじめの一歩
- [docs/features.md](docs/features.md) — 提供されている機能・API カテゴリ一覧
- [docs/examples.md](docs/examples.md) — リクエスト／レスポンスの実例
- [docs/troubleshooting.md](docs/troubleshooting.md) — よくあるエラーと対処法
- [docs/mcp.md](docs/mcp.md) — AI エージェント（MCP）から使う

## 参考リンク

- [YouCam API 公式ドキュメント（英語）](https://docs.perfectcorp.com/develop/introduction)
- [YouCam API 公式ドキュメント（日本語版・開発者ガイド）](https://docs.perfectcorp.com/ja/develop/introduction)
- [YouCam API 公式サイト](https://yce.perfectcorp.com/ja/ai-api)
- [YouCam API 公式 GitHub（MCP サーバー・Skills、英語）](https://github.com/YouCam-API)
- 日本国内お問い合わせ: sales_pfj@perfectcorp.com

## ライセンス

本リポジトリの内容は [Copyright (c) 2026 Perfect Corp.](LICENSE.md) の下で提供しています。転載・二次利用については事前にお問い合わせください。
