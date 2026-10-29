# 將 KuroKit 連接到 Claude

選單名稱可能會因 Claude 應用程式與方案而異。官方且隨時更新的指南是 https://kurokit.com/docs/mcp。

## 如果 KuroKit 在 Claude 的連接器目錄中

1. 開啟 Claude 的連接器或 MCP 設定。
2. 搜尋 KuroKit。
3. 加入並完成登入。

有這個選項時請優先使用。你不需要貼上 token。

## 如果沒有列出 KuroKit

請將 KuroKit 新增為自訂遠端 MCP server：

- 網址：`https://mcp.kurokit.com/mcp`
- 標頭：`Authorization: Bearer <your token>`

請在 https://kurokit.com/dashboard/mcp 建立 token。將 token 貼到 Claude 的 MCP 設定中，不要貼到對話裡。

如果 Claude 要求 JSON 設定檔，請使用 [examples/mcp.json](../examples/mcp.json) 並替換其中的佔位符。

## 檢查連線

開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果 Claude 列出你的監控項目，代表連線正常。

## 疑難排解

- 看不到 KuroKit 工具或出現 401：建立新的 token，並貼到 MCP 設定中。
- 顯示「not in the MCP catalog」：選擇自訂或手動遠端 server 選項。
- 不要自行開啟 `https://kurokit.com/oauth/authorize`。只有 Claude 在網址列帶上 `?client_id=` 開啟時才會運作。
- 更多協助：[疑難排解](troubleshooting.md)。
