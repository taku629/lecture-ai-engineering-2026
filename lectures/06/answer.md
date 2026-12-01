# 第6回 宿題（発展）

## 調査内容

- 取り組んだレベル：発展
- 調査・比較したこと：VS Code の GitHub Copilot における MCP サーバー設定を公式資料で調べ、演習リポジトリの `app/mcp_servers.json` と比較した。調査日：2026-11-29。
- 確認した内容：公式の現行 Copilot 設定では、個人用の全ワークスペース設定は `$COPILOT_HOME/mcp-config.json`（未設定なら `~/.copilot/mcp-config.json`）、ワークスペース共有用はワークスペース直下の `.mcp.json` に置く。ローカルプロセスは `mcpServers` 内に `type: "stdio"`、`command`、`args` を指定し、HTTP 接続は `type: "http"` と `url` を指定する。演習用 `app/mcp_servers.json` もトップレベルに `mcpServers` を持ち、`glossary` サーバーを `command: "uv"` と `args: ["run", "python", "-m", "app.mcp_server"]` で起動する構成だった。コマンドと引数の考え方は共通するが、演習用ファイルは Pydantic AI 側の設定であり、VS Code がそのファイルを直接読むわけではない。現行 Copilot harness の新規設定では `.vscode/mcp.json` ではなく、上記のネイティブ設定先を使う。公式資料では `.vscode/mcp.json` は旧 Local harness の形式として扱われている。
- 気づき・疑問：同じ MCP サーバーでも、クライアントや harness によって設定ファイルの置き場所とスキーマが異なる。特に、プロジェクト共有とユーザー全体の設定範囲、および旧 `servers` 形式と現行 `mcpServers` 形式を混同しないことが重要だと分かった。実際の起動・ツール呼び出し結果は未確認。

### 参照した資料

- VS Code: [MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)
- VS Code: [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- 比較した演習用設定：`app/mcp_servers.json`
