# 第6回 宿題ドラフト（発展）

> **提出前の確認メモ（提出用本文ではありません）**：課題指示に従い、特定のソフトウェアが確認できない場合の候補として VS Code / GitHub Copilot を調査対象にしています。本人が実際に使ったソフトが別の場合は、調査対象を差し替えてください。公式資料とローカル設定の照合は行いましたが、VS Code 上でサーバーを起動したり、Copilot からツールを呼び出したりする動作確認はしていません。課題は「自分で確かめたこと」を書く指定なので、提出前に内容を本人が確認してください。

## 宿題

- 取り組んだレベル：発展（本人申告）
- やったこと：VS Code の Copilot harness における MCP サーバー設定を公式資料で調べ、ローカルの `aie-public-submission/app/mcp_servers.json` と比較した。調査日：2026-11-29。
- 結果：公式の現行 Copilot 設定では、個人用の全ワークスペース設定は `$COPILOT_HOME/mcp-config.json`（未設定なら `~/.copilot/mcp-config.json`）、ワークスペース共有用はワークスペース直下の `.mcp.json` に置く。ローカルプロセスは `mcpServers` 内に `type: "stdio"`、`command`、`args` を指定し、HTTP 接続は `type: "http"` と `url` を指定する。比較した演習用 `app/mcp_servers.json` もトップレベルに `mcpServers` を持ち、`glossary` サーバーを `command: "uv"` と `args: ["run", "python", "-m", "app.mcp_server"]` で起動する構成だった。コマンドと引数の考え方は共通するが、演習用ファイルは Pydantic AI 側の設定であり、VS Code がそのファイルを直接読むわけではない。なお、現行 Copilot harness の新規設定では `.vscode/mcp.json` ではなく、上記のネイティブ設定先を使う。公式資料では `.vscode/mcp.json` は旧 Local harness の形式として扱われている。
- 気づき・疑問：同じ MCP サーバーでも、クライアントや harness によって設定ファイルの置き場所とスキーマが異なる。特に、プロジェクト共有とユーザー全体の設定範囲、および旧 `servers` 形式と現行 `mcpServers` 形式を混同しないことが重要だと分かった。実際の起動・ツール呼び出し結果は未確認。

### 参照した公式資料

- VS Code: [MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)
- VS Code: [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- 比較したローカル設定：`/workspace/aie-public-submission/app/mcp_servers.json`
