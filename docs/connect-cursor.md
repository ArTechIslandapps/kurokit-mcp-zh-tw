# 將 KuroKit 連接到 Cursor

設定畫面可能會因 Cursor 版本而異。官方且隨時更新的指南是 https://kurokit.com/docs/mcp。

## 如果 KuroKit 在 Cursor 的 MCP 商店中

1. 開啟 Cursor 的 MCP 設定或商店。
2. 搜尋 KuroKit。
3. 加入並完成登入。

有這個選項時請優先使用。你不需要貼上 token。

## 如果沒有列出 KuroKit

請在 Cursor 的 MCP 設定中新增自訂遠端 MCP server：

- 網址：`https://mcp.kurokit.com/mcp`
- 標頭：`Authorization: Bearer <your token>`

或將以下內容貼到 MCP 設定檔：

```json
{
  "mcpServers": {
    "kurokit": {
      "url": "https://mcp.kurokit.com/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_TOKEN_FROM_DASHBOARD_MCP"
      }
    }
  }
}
```

請在 https://kurokit.com/dashboard/mcp 建立 token。儲存前請先替換 `PASTE_TOKEN_FROM_DASHBOARD_MCP`。不要將 token 貼到對話裡。

同樣的範例也可在 [examples/mcp.json](../examples/mcp.json) 取得。

## 檢查連線

開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果 Cursor 列出你的監控項目，代表連線正常。

## 疑難排解

- 看不到 KuroKit 工具或出現 401：建立新的 token，並貼到 MCP 設定中。
- 如果設定檔中已經有其他 server，只需加入 `kurokit` 區塊，不要取代整個檔案。
- 不要自行開啟 `https://kurokit.com/oauth/authorize`。只有 Cursor 在網址列帶上 `?client_id=` 開啟時才會運作。
- 更多協助：[疑難排解](troubleshooting.md)。
