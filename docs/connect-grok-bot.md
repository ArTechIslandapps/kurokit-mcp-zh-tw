# 將 KuroKit 連接到 Grok 或 Grok Bot

Grok 與 Grok Bot 都支援自訂遠端 MCP server。KuroKit 未列入 Grok 的連接器目錄，因此請以自訂 server 加入。

Grok Bot 是 Cursor 的雲端代理程式，與 grok.com 上的 Grok 不是同一個產品，設定畫面也不相同。

官方且隨時更新的 KuroKit 指南：https://kurokit.com/docs/mcp

## grok.com 上的 Grok

1. 開啟 https://grok.com/connectors。
2. 選擇 **New Connector**，再選 **Custom**。
3. 輸入 KuroKit 的 MCP 網址：

   ```text
   https://mcp.kurokit.com/mcp
   ```

4. 完成驗證步驟。如果 Grok 開啟 KuroKit 的登入頁，請優先使用 OAuth。如果 Grok 只提供 token 欄位，請在 https://kurokit.com/dashboard/mcp 建立 token，並貼到該欄位，不要貼到對話裡。
5. 請 Grok 呼叫 `listMonitors` 確認連線。

Grok 要求 server 必須是可從公開網際網路存取的 HTTPS 服務，KuroKit 的託管端點已符合這項要求。

Grok 官方文件：https://docs.x.ai/grok/connectors

## Grok Bot

Grok Bot 以「外掛」的形式支援自訂遠端 MCP server。server 必須可透過公開 HTTPS 存取，且支援 OAuth 登入。實際的新增流程可能因 Grok Bot 版本而異。

1. 安裝 Grok Bot 並登入。Grok Bot 需要符合資格的付費 Cursor 方案，或已連結的 SuperGrok 訂閱。
2. 在側邊欄開啟 **Connect apps**。如果 Grok Bot 提供自訂 MCP 或自訂外掛選項，請選擇該選項。
3. 輸入 `https://mcp.kurokit.com/mcp`。
4. 如果出現提示，請完成 KuroKit 的 OAuth 登入。如果應用程式另外提供憑證欄位，請使用 https://kurokit.com/dashboard/mcp 建立的 token，並避免讓它出現在對話中。
5. 如果你使用 Cursor 團隊方案，管理員可能需要在團隊的外掛或 MCP 政策中允許該連接器。
6. 請 Bot 呼叫 `listMonitors` 確認連線。

有些版本的 Grok Bot 是在對話中請 Bot 新增自訂 MCP server。如果你的版本沒有表單，請直接請它新增 KuroKit MCP server，並依提示操作。不要使用 localhost 網址；Grok Bot 執行於雲端。

Grok Bot 官方文件：

- https://docs.x.ai/grok-bot
- https://docs.x.ai/grok-bot/team-bots
- https://cursor.com/help/grok-bot/connect-plugins

## 驗證說明

- 建議優先使用 OAuth。必須由 MCP 應用程式開啟登入頁；不要自行開啟 `https://kurokit.com/oauth/authorize`。
- 如果無法使用 OAuth，而應用程式要求 token，請在 https://kurokit.com/dashboard/mcp 建立。將它貼到應用程式設定中，不要貼到對話裡。
- Grok Bot 團隊管理員可以限制連接器。如果 KuroKit 顯示為被管理員停用，請向管理員請求允許。

## 檢查連線

開啟新的對話並詢問：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果助理列出你的監控項目，代表連線正常。

## 如果無法運作

- 看不到 KuroKit 工具或出現 401：改用 OAuth 重新連線，或建立新的 token 並更新應用程式設定。
- 顯示「not in the catalog」：選擇自訂或手動遠端 server 選項。
- Grok Bot 無法連上網址：確認是公開 HTTPS，且結尾為 `/mcp`。
- 更多協助：[疑難排解](troubleshooting.md) 與 https://kurokit.com/docs/mcp。
