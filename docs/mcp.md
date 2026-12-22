# MCP で AI エージェントと連携する

> 出典: [公式 MCP ページ](https://docs.perfectcorp.com/develop/mcp)（2026年12月時点）。最新の接続先・設定方法は公式を確認してください。

## MCP とは

MCP（Model Context Protocol）は、Claude、Codex、Cursor、VS Code の Copilot などの AI アシスタントが外部サービスを呼び出すための共通の仕組みです。

YouCam API の MCP サーバーを登録すると、HTTP リクエストを自分で組み立てなくても、AI アシスタントに話しかけるだけで YouCam の AI 機能を使えます。リクエストの組み立て・認証・完了待ち（ポーリング）は AI アシスタント側が行います。

## 接続先

用途ごとに 3 つのサーバーがあります。

| 用途 | URL | 主な機能 |
|---|---|---|
| Beauty（美容・スキンケア） | `https://mcp-api-01.makeupar.com/mcp/beauty` | 肌診断、肌・エイジングシミュレーション、フェイス／ボディ補正、ヘア、メイク・ネイル試着 など |
| Fashion（ファッション） | `https://mcp-api-01.makeupar.com/mcp/fashion` | 服・生地・靴・帽子・スカーフ・ジュエリー・時計・バッグの試着 |
| Creators（クリエイター） | `https://mcp-api-01.makeupar.com/mcp/creators` | 画像生成・補正、背景処理、アバター／ヘッドショット生成、顔の入れ替え、動画生成 など |

どのサーバーにも、次の 4 つの共通ツールがあります。

- `File_Upload`: ファイルのアップロード
- `Get_Running_Task_Status`: 実行中のタスクの状態確認
- `Get_Upload_API_Info`: アップロード API の情報
- `Get_Feature_Cost`: 機能ごとの消費ユニットの確認

各サーバーの説明と接続設定は公式 GitHub にあります（[beauty-skin-care-MCP](https://github.com/YouCam-API/beauty-skin-care-MCP)、[fashion-retail-MCP](https://github.com/YouCam-API/fashion-retail-MCP)、[creators-MCP](https://github.com/YouCam-API/creators-MCP)）。

## 認証

YouCam API の API キーを `Authorization: Bearer <APIキー>` の形で送ります。キーは [API コンソール](https://yce.makeupar.com/api-console/ja/api-keys/) で発行できます。

- 設定ファイルに書いたキーは、変更後に AI アシスタントを再読み込み（再起動）するまで反映されません。
- 設定ファイルを Git などで共有する場合は、キーを含めないよう注意してください。

## 設定例

以下はいずれも Beauty サーバーの例です。Fashion / Creators を使う場合は、URL とサーバー名（`youcam-beauty` の部分）を変更してください。`YOUR_API_KEY` は自分の API キーに置き換えます。

### Claude Desktop

Node.js（npm）が必要です。「Settings → Developer → Edit Config」で `claude_desktop_config.json` を開いて追記し、アプリを再起動します。

```json
{
  "mcpServers": {
    "youcam-beauty": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp-api-01.makeupar.com/mcp/beauty",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Cursor

`mcp.json` に追記し、「Settings → Tools & MCP」でツールを有効にします。

```json
{
  "mcpServers": {
    "youcam-beauty": {
      "url": "https://mcp-api-01.makeupar.com/mcp/beauty",
      "type": "http",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code の GitHub Copilot

コマンドパレットで `MCP: Open User Configuration` を実行し、`mcp.json` に追記します（`MCP: Add Server` から HTTP を選んで画面で登録することもできます）。

```json
{
  "servers": {
    "youcam-beauty": {
      "url": "https://mcp-api-01.makeupar.com/mcp/beauty",
      "type": "http",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

## Agent Skills について

MCP とは別に、AI エージェントにインストールして使う「Skills」も公開されています（[GitHub: YouCam-API/skills](https://github.com/YouCam-API/skills)、[公式 Skills ページ](https://docs.perfectcorp.com/develop/agent_skills)）。肌診断・顔の分析・メイク提案・ヘア提案・髪質診断・服の試着の 6 種類があります。

事前に必要なもの:

- Node.js（`npx` を使うため）
- Python 3 と pip
- Python のパッケージ `requests`・`PyYAML`（各スキルのフォルダで `python scripts/youcam_core.py setup` または `pip install -r scripts/requirements.txt` を実行すると入ります）
- 環境変数 `YOUCAM_API_KEY` に API キーを設定

```bash
# 入れるスキルとエージェントを対話で選ぶ
npx skills add YouCam-API/skills

# すべてのスキルを、見つかったすべてのエージェントに入れる（選ぶ手順なし）
npx skills add YouCam-API/skills --all

# 肌診断のスキルだけを Claude Code に入れる例
npx skills add YouCam-API/skills --skill skin-analysis-expert -a claude-code
```

## 関連ページ

- [docs/getting-started.md](getting-started.md)
- [docs/features.md](features.md)
