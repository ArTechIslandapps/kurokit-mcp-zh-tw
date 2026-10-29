# 範例

這些是**自訂遠端 MCP server** 的備用設定檔。如果 KuroKit 已出現在你的 AI 應用程式連接器商店中，請優先使用該項目。

| 檔案 | 適用時機 |
| --- | --- |
| [mcp.json](mcp.json) | 應用程式使用 JSON，並要求 token |
| [mcp-oauth.json](mcp-oauth.json) | 應用程式使用 JSON，且能自行開啟 OAuth 登入 |
| [hermes.yaml](hermes.yaml) | Hermes 使用 YAML，並要求 token |
| [hermes-oauth.yaml](hermes-oauth.yaml) | Hermes 使用 YAML，且能自行開啟 OAuth 登入 |

## 儲存之前

1. 在 https://kurokit.com/dashboard/mcp 建立 token。
2. 將 `PASTE_TOKEN_FROM_DASHBOARD_MCP` 替換成該 token。
3. 如果檔案中已經有其他 server，只需加入 `kurokit` 區塊，不要取代整個檔案。
4. 重新載入 MCP 或重新啟動應用程式。

絕對不要提交真實的 token。

## 檢查連線

開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果助理列出你的監控項目，代表連線正常。

更多協助：[快速開始](../docs/quickstart.md) 與 [疑難排解](../docs/troubleshooting.md)。
