# KuroKit MCP

KuroKit 會監控網頁、RSS feed 與官方 API，並在內容有變更時通知你的 AI 助理。

本儲存庫是託管版 KuroKit MCP server 的安裝指南與範例集中地。你不需要下載或自行執行 server。

- 官方安裝指南：https://kurokit.com/docs/mcp
- 儀表板：https://kurokit.com
- 價格方案：https://kurokit.com/pricing
- Chrome 擴充功能：https://chromewebstore.google.com/detail/kurokit-webpage-change-mo/fndfgkdjhbaoiadepfhgmhbgfjgfpiao
- Edge 擴充功能：https://microsoftedge.microsoft.com/addons/detail/kurokit-webpage-change-/oiohkchggekefhcdamceinpmabpfiifk
- MCP 端點：https://mcp.kurokit.com/mcp

## 快速開始

1. 建立免費的 KuroKit 帳號，並保持登入狀態。
2. 若要監控網頁，請安裝瀏覽器擴充功能（Chrome 或 Edge）。RSS 與官方 API 監控則不需要。
3. 將 KuroKit 加入你的 AI 應用程式。如果應用程式的連接器商店中已有 KuroKit，請直接使用該項目並登入；否則請將它新增為自訂遠端 MCP server。
4. 請助理列出你的監控項目。如果列得出來，代表連線正常。
5. 為你自己的頁面、feed 或 API 建立監控。

完整的操作說明（包含 Wikipedia 測試）請見 https://kurokit.com/docs/mcp。

## 連接你的 AI 應用程式

請優先使用商店中的項目：

1. 開啟 AI 應用程式的連接器或 MCP 商店。
2. 搜尋 KuroKit。
3. 加入後完成登入。

如果商店中沒有 KuroKit，請新增自訂遠端 MCP server：

- 網址：`https://mcp.kurokit.com/mcp`
- 驗證方式：`Authorization: Bearer <your KuroKit token>`

請在 https://kurokit.com/dashboard/mcp 建立 token，並貼到應用程式的 MCP 設定中，不要貼到對話裡。也可以建立唯讀 token（scope `mcp:read`）；它是帳號層級（無法限制只看單一 watchlist 或通知群組），只能呼叫 `listMonitors`、`getEvents`、`getMonitorLogs`、`testMonitorConfig` 等唯讀工具，不能建立、修改、立即檢查、批次、排程或刪除。OAuth client 可要求 `scope=mcp:read`；沒有 scope claim 的舊 token 維持完整權限。  MCP 並非 KuroKit 獨有：其他變更監控工具也提供 MCP 或 AI／API 整合；請比較監控模型、來源支援與結構化事件輸出。伺服器也提供靜態唯讀 MCP prompts 與 resources 作為流程指引。

大多數應用程式只需要 token 或 OAuth 登入其中一種，不需要兩者並用。如果應用程式開啟的登入頁網址列帶有 `?client_id=`，請在該頁面完成授權。不要自行開啟 `https://kurokit.com/oauth/authorize`；這個網址只有由 MCP 應用程式開啟時才會運作。

各用戶端說明：

- [Claude](docs/connect-claude.md)
- [Cursor](docs/connect-cursor.md)
- [ChatGPT / Codex](docs/connect-chatgpt.md)
- [Grok / Grok Bot](docs/connect-grok-bot.md)
- [其他 MCP 用戶端](docs/connect-any-client.md)

Meta Muse 可在聊天中輸入「connect this mcp server: https://mcp.kurokit.com/mcp」直接連線（已實測）。OpenAI dots 使用外掛且沒有官方說明的自訂 MCP 網址，KuroKit 尚未上架為外掛。請見[用戶端支援矩陣](docs/client-support.md)。

## 將變更送往工作流程

如果你希望 n8n、Make、Zapier 或自家服務立即反應，請使用 webhook。編輯監控項目、勾選 **Webhook**，再貼上工作流程的公開 HTTPS 網址。KuroKit 會以 POST 送出已簽章的 JSON，並重試失敗的遞送。詳見[Webhook 與工作流程自動化](docs/webhooks.md)。

MCP `getEvents` 僅支援拉取（pull），不需要選擇通知管道。

## 可以監控哪些內容

- **網頁變更**：透過瀏覽器擴充功能（Chrome 或 Edge）。公開頁面以及你已登入的頁面皆可監控。
- **RSS feed**：不需要擴充功能。
- **官方 API**：不需要擴充功能。

免費方案不會到期。目前限制請見 https://kurokit.com/pricing。

### 網頁改版時會怎樣

KuroKit 可能會嘗試高信心 selector 救援：擴充功能會尋找唯一的挑選時文字錨點，或從脆弱 selector 放寬候選，接著依每個啟用中 monitor 的規則驗證，且必須在連續兩次檢查看到同一個候選才會接受。接受後會保存新 selector、靜默重建 baseline，並記錄一筆不發通知的「已自動修復」事件。被拒絕或不明確的候選會走原本的 selector failed 流程，請你重新選取監看區域。`visual://` selector 不會自動救援。

### 資料流與隱私

網頁（`css_scrape`）檢查由使用者的瀏覽器透過擴充功能執行，使用瀏覽器既有的登入 session。密碼與網站 session cookie 留在瀏覽器，不會送到 KuroKit；監看範圍的 HTML／文字與檢查 metadata 會送到 KuroKit。RSS、official API 與 custom JSON 由 KuroKit 伺服器抓取；custom JSON（`user_api`）只能在 Dashboard 設定，因為請求憑證不得經由對話或 MCP 傳遞，憑證存在伺服器端僅 service-role 可讀的表（未做靜態欄位加密）。網頁檢查需要瀏覽器保持運作、擴充功能保持連線且網站已允許；KuroKit 不會默默把網頁檢查改成伺服器端抓取。重新開啟瀏覽器、擴充功能保持 Connected 且網站維持 Allowed 後，下一次成功檢查會把目前頁面與最後一次儲存的 baseline 比對，回報期間的淨變更；暫停期間的中間變化不會補回。AI 過濾、關鍵字同義詞 AI、手動摘要與排程 watchlist digest 摘要可能會把相關變更文字／diff 與條件送到 KuroKit 設定好的 AI 供應商。CSV export 只能在 Dashboard 操作；agent 可用 `getEvents`／`getHistoricalDiff` 自行格式化。詳見 [SECURITY.md](SECURITY.md)。

Topic 是一種引導式多來源流程，會建立一個 topic watchlist 與每個來源各一個 monitor；相關 MCP 工具包括 `createTopic`、`getTopicSummary`、`listWatchlists` 與 `getEvents({ watchlistId })`。Topic 不會新增逐事件主題通知或 webhook digest。排程 watchlist digest 是另外 opt-in 的定期 Email／Telegram 報告（`scheduleWatchlistDigest`，歷史用 `listWatchlistDigests`），不是通知群組。

檢查、logs、事件與報告：`checkNow` 可立即檢查一個 monitor；`getMonitorLogs` 回傳健康狀態、用量、最近 logs 與計數（不儲存每次未變更檢查）；`triageEvents` 可標記 seen／flagged／hidden；`batchMonitorAction`／`batchWatchlistAction` 可批次操作（最多 50 個；刪除 watchlist 需 `confirm:true` 且保留 monitors）。`updateMonitorSource` 更新 css_scrape／rss／official_api 來源設定（不改 source_type，變更目標會重建 baseline）；`testMonitorConfig` 只預覽公開頁面 selector（own-login／live_tab／`visual://` 回傳 `browser_required`）。`user_api` 與 CSV export 維持 Dashboard-only。

## 範例

[examples](examples/) 資料夾內含備用的自訂 server 設定檔：

- [含 token 的 MCP JSON](examples/mcp.json)
- [僅使用 OAuth 的 MCP JSON](examples/mcp-oauth.json)
- [含 token 的 Hermes YAML](examples/hermes.yaml)
- [使用 OAuth 的 Hermes YAML](examples/hermes-oauth.yaml)

儲存前請先替換 `PASTE_TOKEN_FROM_DASHBOARD_MCP`。切勿將真實 token 提交到儲存庫。

## 常見問題

**應用程式找不到 KuroKit 工具，或回應 401。**
請在 https://kurokit.com/dashboard/mcp 建立新的 token，貼到應用程式設定中，然後重新載入應用程式。

**應用程式顯示「not in the MCP catalog」。**
請選擇 **Add custom** 或 **manual remote server**，然後以小寫輸入 `https://mcp.kurokit.com/mcp`。

**監控項目的 Last check 一直空白。**
開啟被監控的頁面，在該分頁點擊 KuroKit 擴充功能圖示，並確認「This site」顯示 Allowed。瀏覽器必須保持開啟。如果曾關閉瀏覽器或電腦睡眠，檢查會暫停；重新開啟並維持擴充功能 Connected、網站 Allowed 後，下一次成功檢查會與最後儲存的 baseline 比對並回報淨變更（不補回中間每次變化）。RSS 與官方 API 監控由伺服器端繼續執行。

**第一次檢查沒有事件。**
這是正常現象。第一次檢查會儲存快照，第二次檢查才可能偵測到變更。

**n8n、Make 或 Zapier 收不到任何內容。**
請確認監控項目已勾選 **Webhook**、使用工作流程的正式環境 HTTPS 網址、啟用工作流程，並在短時間內回應 `2xx`。詳見[Webhook 與工作流程自動化](docs/webhooks.md)。

更多協助：[疑難排解](docs/troubleshooting.md) 與 https://kurokit.com/docs/faq。

## 安全性

- 不要將密碼、token 或卡號貼進 AI 對話。
- 在 https://kurokit.com/dashboard/mcp 建立與撤銷 token。
- 僅在 KuroKit 或 Stripe 頁面核准付款。
- 資料流／憑證說明與漏洞回報方式請見 [SECURITY.md](SECURITY.md)。

## 文件

- [快速開始](docs/quickstart.md)
- [用戶端支援矩陣](docs/client-support.md)
- [連接任何 MCP 用戶端](docs/connect-any-client.md)
- [Webhook 與工作流程自動化](docs/webhooks.md)
- [疑難排解](docs/troubleshooting.md)
- [常見問題](docs/faq.md)
- [螢幕截圖檢查清單](assets/README.md)
- [供代理程式讀取的摘要](llms.txt)

## 授權條款

文件與圖片採用 [CC BY 4.0](LICENSE) 授權。JSON、YAML 與其他程式碼範例採用 [MIT License](LICENSE-CODE) 授權。

## 關於本儲存庫

本儲存庫是從 KuroKit 私有儲存庫產生的文件鏡像，僅包含文件。MCP server、Web 應用程式與擴充功能的原始碼並未在此公開。直接在本儲存庫所做的變更，可能會在下次同步時被覆寫。
