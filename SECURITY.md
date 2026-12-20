# 安全性

## 回報漏洞

發現安全性問題時，請勿開立公開的 issue。請寄電子郵件至 support@kurokit.com，並附上：

- 簡短說明
- 重現步驟
- 受影響的網址或用戶端
- 相關記錄（請先移除 token 與個人資料）

我們會盡快回覆。

## Token 與機密資訊

KuroKit MCP 使用 Bearer token，請將它視為密碼看待。

- 切勿將真實 token 提交到本儲存庫。
- 切勿將 token 貼進 AI 對話。
- 在 https://kurokit.com/dashboard/mcp 建立與撤銷 token。
- 範例中請使用預留值 `PASTE_TOKEN_FROM_DASHBOARD_MCP`。

## 資料流與憑證

- 網頁（`css_scrape`）檢查由使用者的瀏覽器透過擴充功能執行，使用瀏覽器既有的登入 session。密碼與網站 session cookie 留在瀏覽器，不會送到 KuroKit；擴充功能會把監看範圍的 HTML／文字與檢查 metadata（來源 URL、hash、signature、診斷資訊、裝置資訊）送到 KuroKit。
- 網頁檢查需要瀏覽器保持執行、擴充功能保持連線且網站已 Allow。瀏覽器關閉／睡眠或權限被撤銷時會暫停網頁檢查；KuroKit 不會默默把網頁來源改成伺服器端抓取。重新開啟並維持擴充功能 Connected、網站 Allowed 後，下一次成功檢查會把目前頁面與最後一次儲存的 baseline 比對，回報期間的淨變更；暫停期間的中間變化不會補回。RSS、official API 與 `user_api` 由伺服器抓取，不受影響。
- RSS、official API 與 custom JSON（`user_api`）由 KuroKit 伺服器抓取。`user_api` 只能在 Dashboard 設定（請求憑證不得經由對話或 MCP 傳遞）；請求憑證存在伺服器端的 `watched_source_api_keys`（僅 service-role 可讀，沒有 authenticated RLS／PostgREST 存取；未套用靜態欄位加密）。
- AI 語意／主題過濾、關鍵字同義詞 AI（僅在字面關鍵字比對未命中時使用）、手動 watchlist 摘要與排程 watchlist digest 摘要會把相關的變更文字／diff 與條件送到 KuroKit 設定好的 AI 供應商。數字檢查與未開啟同義詞 AI 的關鍵字檢查不會呼叫 LLM。MCP token 可為完整權限（`mcp`／`mcp:write`）或唯讀（`mcp:read`）；唯讀 token 是帳號層級，會以結構化錯誤 `read_only_token` 阻擋帳號內寫入工具，且無法限制只看單一 watchlist 或通知群組；舊 token 沒有 scope claim 時維持完整權限。MCP token 是 bearer 憑證，應視為密碼。
- KuroKit 儲存事件、diff、hash、清理後的 baseline／狀態摘要、來源設定（包含挑選時的 textAnchor）與 metadata；不儲存完整頁面 HTML 封存或截圖影像。變更歷史以事件為基礎：`getHistoricalDiff` 回傳單一 monitor 最多約 180 天，不儲存每次未變更檢查的一列，也沒有逐事件 AI 摘要或 0–100 重要性分數。

## 付款

僅在 KuroKit 或 Stripe 頁面核准付款。不要在 AI 對話中傳送卡號。
