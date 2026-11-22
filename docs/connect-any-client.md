# 連接任何 MCP 用戶端

如果你的應用程式不是 Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot 或 Meta Muse，或者 KuroKit 不在該應用程式的連接器商店中，請使用本頁。Meta Muse 在聊天中輸入「connect this mcp server: https://mcp.kurokit.com/mcp」即可連線。若是 OpenAI dots，請先查看[用戶端支援矩陣](client-support.md)；dots 使用已安裝的外掛，且沒有自訂 MCP 網址。

## 1. 先檢查應用程式的商店

開啟應用程式的連接器或 MCP 商店，搜尋 KuroKit。如果有出現，請直接從那裡加入並完成登入。這通常是最簡單的方式。

## 2. 新增自訂遠端 server

如果沒有列出 KuroKit，請新增遠端 MCP server：

| 欄位 | 值 |
| --- | --- |
| 名稱 | KuroKit |
| 網址 | `https://mcp.kurokit.com/mcp` |
| 標頭 | `Authorization: Bearer <your token>` |

請在 https://kurokit.com/dashboard/mcp 建立 token。

有些應用程式使用 JSON 或 YAML 設定檔，而不是表單。請見[範例](../examples/)。

## 3. 測試連線

重新載入應用程式的 MCP 連線，或重新啟動應用程式。開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果助理列出監控項目，代表連線正常。

## 驗證說明

- 如果應用程式支援 OAuth，且開啟的登入頁網址列帶有 `?client_id=`，請在該頁面完成授權。你可能不需要 token。
- 如果應用程式要求 token，請貼到應用程式的 MCP 設定中。不要貼到對話裡。
- 不要自行開啟 `https://kurokit.com/oauth/authorize`。沒有 MCP 應用程式附加的 `?client_id=` 值，這個網址不會有任何作用。
- 如果應用程式顯示「not in the MCP catalog」，請選擇 **Add custom** 或 **manual remote server**。

## 下一步

- [快速開始](quickstart.md)
- [用戶端支援矩陣](client-support.md)
- [Grok / Grok Bot](connect-grok-bot.md)
- [疑難排解](troubleshooting.md)
- [範例設定](../examples/)
