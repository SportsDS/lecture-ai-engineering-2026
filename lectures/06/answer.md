# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：2026年11月30日（日本時間）に、Codex CLI の公式ドキュメントと、講座の [`app/mcp_servers.json`](../../app/mcp_servers.json) および [演習手順](problem.md) を照合した。設定の置き場所、コマンド起動、URL 接続、適用範囲の4点を比較した。

### 結果

MCP（Model Context Protocol）は、エージェントが外部ツールやデータに接続するためのプロトコル。STDIO では起動した子プロセスの標準入出力を使い、Streamable HTTP では既に稼働しているサーバーの URL に接続する。

| 比較項目 | 講座の演習 | Codex CLI |
| --- | --- | --- |
| 設定の置き場所 | リポジトリ内の `app/mcp_servers.json`。JSON の `mcpServers` の下にサーバー名を置く。 | `~/.codex/config.toml` またはプロジェクトの `.codex/config.toml`。TOML の `[mcp_servers.<名前>]` に設定を書く。 |
| コマンドで起動 | `glossary` は `"command": "uv"` と `"args": ["run", "python", "-m", "app.mcp_server"]`。 | `[mcp_servers.glossary]` に同じ `command` と `args` を記述する。必要に応じて `cwd` で作業ディレクトリを指定できる。 |
| URL で接続 | STEP 4 で `"aws": {"url": "https://knowledge-mcp.global.api.aws"}` を追加する。 | `[mcp_servers.aws]` に `url = "https://knowledge-mcp.global.api.aws"` を記述する。 |
| 有効になる範囲 | この設定ファイルを読み込む講座の `app.mcp_agent` に適用される。 | ユーザー設定は複数プロジェクトに共通する。プロジェクト設定は信頼済みのプロジェクト内で読み込まれ、ユーザー設定より優先される。 |

講座の初期ファイルにある用語集サーバーと、STEP 4 で追加する AWS の接続を Codex の形式に写すと以下のようになる。用語集の例は、講座リポジトリのルートから起動する前提。

```toml
[mcp_servers.glossary]
command = "uv"
args = ["run", "python", "-m", "app.mcp_server"]

[mcp_servers.aws]
url = "https://knowledge-mcp.global.api.aws"
```

### 気づき・疑問

同じコマンドや URL を使えるので、設定形式と読み込まれる範囲を確認すれば、講座の設定を Codex に移せる。特に用語集ツールは講座リポジトリ内の Python モジュールに依存するため、共通設定に登録すると別のディレクトリで起動した際にモジュールを解決できるかが気になった。今回はファイルと公式文書を照合した。Codex への登録と接続は実行していない。接続を試す場合は、`codex mcp list` で登録を確認した後、Codex 上で用語検索を呼び出して応答を確認する。

### 参照した公式ドキュメント

1. OpenAI [Model Context Protocol（Codex CLI）](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) — 設定形式、STDIO、Streamable HTTP。
2. OpenAI [Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) — 設定ファイルの優先順位、信頼済みプロジェクトの条件。
