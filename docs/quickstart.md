# 快速開始

本指南說明如何將 KuroKit 連接到 Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot，或其他支援 MCP 的應用程式。整個流程約需 10 分鐘。

你不需要下載 MCP server。KuroKit 已在 `https://mcp.kurokit.com/mcp` 為你託管。

## 事前準備

- KuroKit 帳號：https://kurokit.com/login
- 支援 MCP 的 AI 應用程式
- KuroKit 瀏覽器擴充功能（Chrome 或 Edge），僅在需要監控網頁時才需要

RSS 與官方 API 監控不需要擴充功能。

## 1. 建立帳號

請至 https://kurokit.com/login 註冊，並保持登入狀態。

免費方案不會到期。目前方案限制請見 https://kurokit.com/pricing。

## 2. 準備擴充功能與 token

### 瀏覽器擴充功能（Chrome 或 Edge）

若你只需要 RSS 或官方 API 監控，可略過本節。

1. 安裝 KuroKit 瀏覽器擴充功能：
   - Chrome：https://chromewebstore.google.com/detail/kurokit-webpage-change-mo/fndfgkdjhbaoiadepfhgmhbgfjgfpiao
   - Edge：https://microsoftedge.microsoft.com/addons/detail/kurokit-webpage-change-/oiohkchggekefhcdamceinpmabpfiifk
2. 開啟擴充功能並點擊 Connect。
3. 登入 KuroKit 並授權擴充功能。
4. 擴充功能彈出視窗應顯示 Connected。

擴充功能會代替 KuroKit 開啟網頁。MCP 本身無法使用你的瀏覽器工作階段。

### Token

1. 開啟 https://kurokit.com/dashboard/mcp
2. 點擊 **Create token**。
3. 複製 token。

請將 token 貼到 AI 應用程式的 MCP 設定中，不要貼到對話裡。如果你的應用程式使用 OAuth 並開啟登入頁，可能不需要 token。

## 3. 將 KuroKit 加入 AI 應用程式

### 應用程式的連接器商店已有 KuroKit

1. 開啟應用程式的連接器或 MCP 商店。
2. 搜尋 KuroKit。
3. 加入後完成登入。

若可使用，這是最建議的方式。

### 商店中沒有列出 KuroKit

請新增自訂遠端 MCP server：

- 網址：`https://mcp.kurokit.com/mcp`
- 標頭：`Authorization: Bearer <your token>`

有些應用程式將此選項稱為「Add custom」、「Add remote server」或「Manual configuration」。如果應用程式要求設定檔，請使用 [examples](../examples/) 中的 JSON 或 YAML 範例。

Grok 與 Grok Bot 接受自訂遠端 MCP server，請見 [Grok / Grok Bot](connect-grok-bot.md)。Meta Muse 在聊天中輸入「connect this mcp server: https://mcp.kurokit.com/mcp」即可連線。OpenAI dots 使用外掛，KuroKit 尚未上架。請查看[用戶端支援矩陣](client-support.md)。

不要自行開啟 `https://kurokit.com/oauth/authorize`。只有當 MCP 應用程式在網址列帶有 `?client_id=` 開啟時，這個網址才會運作。

## 4. 檢查連線

重新載入應用程式的 MCP 連線，或重新啟動應用程式。開啟新的對話並貼上：

```text
Call the KuroKit MCP tool listMonitors. Do not fetch any web pages.
Tell me how many monitors I have and their names.
```

如果助理列出你的監控項目，代表連線正常。清單是空的也沒關係。

如果出現驗證錯誤，請建立新的 token 並貼到應用程式設定中，不要貼到對話裡。

## 5. 執行 Wikipedia 測試

這個測試會檢查完整流程：AI 應用程式 → KuroKit → 瀏覽器擴充功能 → 網頁。

1. 請助理為 `https://en.wikipedia.org/wiki/Special:RecentChanges` 建立監控項目。
2. 在瀏覽器中開啟回傳的 `targetUrl`。
3. 在該 Wikipedia 分頁點擊 KuroKit 圖示。
4. 如果面板顯示 **Allow en.wikipedia.org**，請點擊它。「This site」必須顯示 **Allowed**。
5. 保持瀏覽器開啟，等待 5–10 分鐘。
6. 再次請助理檢查是否有變更。

第一次檢查會儲存快照，第二次檢查才可能偵測到變更。

## 6. 監控自己的頁面

請助理為你的頁面、feed 或 API 建立監控項目。請清楚說明什麼情況算作變更。

例如：

```text
Watch this page: https://example.com/pricing
Tell me when the monthly price changes.
Create a KuroKit webpage monitor.
I will allow this site in the browser extension and keep the browser open.
```

如果助理無法正確選取頁面中的區塊，請助理呼叫 `requestSelectorPick`，在已安裝並連線 KuroKit 擴充功能的瀏覽器中開啟回傳的挑選連結、允許網站，並點選要監控的區域，再請助理呼叫 `getSelectorPickResult`。KuroKit 儀表板的點選工具仍可作為備用。

## 7. 將變更送往工作流程（選用）

如果你使用 n8n、Make、Zapier 或自家服務，請編輯監控項目、勾選 **Webhook**，再貼上工作流程的公開 HTTPS 網址。KuroKit 會以 POST 送出已簽章的 JSON，並重試失敗的遞送。詳見[Webhook 與工作流程自動化](webhooks.md)。

MCP `getEvents` 僅支援拉取，不需要選擇通知管道。

## 下一步

- [連接任何 MCP 用戶端](connect-any-client.md)
- [Webhook 與工作流程自動化](webhooks.md)
- [用戶端支援矩陣](client-support.md)
- [疑難排解](troubleshooting.md)
- [常見問題](faq.md)
- 官方指南：https://kurokit.com/docs/mcp
