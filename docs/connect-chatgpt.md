# 將 KuroKit 連接到 ChatGPT 或 Codex

ChatGPT 與 Codex 的遠端 MCP 支援取決於你的方案、地區與應用程式版本。如果你的應用程式沒有提供自訂連接器，請改用其他支援 MCP 的用戶端，或使用 KuroKit 儀表板。

官方且隨時更新的指南：https://kurokit.com/docs/mcp

## 如果 KuroKit 在應用程式的連接器商店中

1. 開啟應用程式的連接器或 MCP 商店。
2. 搜尋 KuroKit。
3. 加入並完成登入。

有這個選項時請優先使用。你不需要貼上 token。

## 如果應用程式支援自訂連接器

新增遠端 MCP server：

- 網址：`https://mcp.kurokit.com/mcp`
- 標頭：`Authorization: Bearer <your token>`

請在 https://kurokit.com/dashboard/mcp 建立 token。將 token 貼到應用程式的 MCP 設定中，不要貼到對話裡。

如果應用程式要求 JSON 設定，請使用 [examples/mcp.json](../examples/mcp.json) 並替換其中的佔位符。

## 檢查連線

開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果助理列出你的監控項目，代表連線正常。

## 如果沒有自訂連接器可用

你仍然可以從 https://kurokit.com 的儀表板使用 KuroKit，或改用其他 MCP 用戶端，例如 Claude、Cursor 或 Grok/Grok Bot。

OpenAI dots 與 ChatGPT 的自訂 MCP 設定是兩件事。dots 使用已安裝的外掛，而 KuroKit 目前尚未上架為外掛。請見[用戶端支援矩陣](client-support.md)。

## 疑難排解

- 看不到 KuroKit 工具或出現 401：建立新的 token，並貼到 MCP 設定中。
- 顯示「not in the MCP catalog」：選擇自訂或手動遠端 server 選項。
- 不要自行開啟 `https://kurokit.com/oauth/authorize`。只有應用程式在網址列帶上 `?client_id=` 開啟時才會運作。
- 更多協助：[疑難排解](troubleshooting.md)。
