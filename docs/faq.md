# 常見問題

## KuroKit 是什麼？

KuroKit 會監控網頁、RSS feed 或官方 API，並在符合你規則的內容變更時通知你的 AI 助理。你也可以在儀表板設定 email 或 Telegram 通知。

## 我需要寫程式嗎？

不需要。用自然語言描述你想監控的內容即可。助理可以幫你建立監控項目，你也可以直接使用儀表板。

## 我需要下載 MCP server 嗎？

不需要。KuroKit 已在 `https://mcp.kurokit.com/mcp` 為你託管。

## 哪些 AI 應用程式可以連接？

Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot 與 Meta Muse 都可以使用直接的 MCP 設定（Meta Muse 在聊天中輸入「connect this mcp server: https://mcp.kurokit.com/mcp」）。OpenAI dots 使用外掛，KuroKit 尚未上架。請見[用戶端支援矩陣](client-support.md)。

## 我需要瀏覽器擴充功能嗎？

只有監控網頁時才需要。RSS 與官方 API 監控不需要擴充功能。

擴充功能負責代替 KuroKit 開啟網頁，也讓 KuroKit 能使用你已登入的瀏覽器工作階段。

## 免費方案會到期嗎？

不會。免費方案限制是即時值；請見 https://kurokit.com/pricing 或呼叫 listPlans/getAccount。

## 可以監控需要登入的頁面嗎？

可以，前提是已安裝瀏覽器擴充功能（Chrome 或 Edge）、已允許該網站，且你已登入。KuroKit 會使用你的瀏覽器工作階段，你的 AI 應用程式不會取得你的密碼或 cookie。KuroKit 不會繞過登入、MFA、CAPTCHA、付費牆或反機器人控制。若 session 失效或頁面出現 CAPTCHA／驗證挑戰，請開啟該頁面、重新登入或完成驗證，再執行 Check now。

## 可以監控大量使用 JavaScript 的頁面嗎？

可以，但頁面必須在你的瀏覽器中保持開啟。請讓瀏覽器持續執行。

## 如果關閉瀏覽器或電腦睡眠會怎樣？

瀏覽器關閉、電腦睡眠或網站存取權限被撤銷時，網頁（`css_scrape`）檢查會暫停；KuroKit 不會默默改成伺服器端抓取。重新開啟瀏覽器、擴充功能保持 Connected 且網站維持 Allowed 後，下一次成功檢查會把目前頁面與最後一次儲存的 baseline 比對，回報期間的淨變更；暫停期間的變化不會補回，所以頁面改了又改回原樣不會通知。RSS 與官方 API 監控由伺服器抓取，不會因瀏覽器關閉而停止。重開後想立刻確認，可執行 Check now。

## 哪裡可以取得 token？

開啟 https://kurokit.com/dashboard/mcp，點擊 **Create token** 或 **Create read-only token**。唯讀 token（scope `mcp:read`）是帳號層級：可呼叫 `listMonitors`、`getEvents`、`getMonitorLogs`、`testMonitorConfig` 等唯讀工具，讀取帳號內的 monitors、events 與 watchlist digests；但不能建立、修改、立即檢查、批次、排程或刪除。它無法限制只看單一 watchlist 或通知群組；寫入工具會在扣除額度前回傳 `read_only_token`。請將 token 貼到 AI 應用程式的 MCP 設定中，不要貼到對話裡。沒有 scope claim 的舊 token 維持完整權限。

## MCP 是 KuroKit 獨有的嗎？

不是。Visualping、Distill.io、ChangeTower、PageCrawl.io、Wachete、changedetection.io 也公開記載 MCP 或 AI／API 整合；請依各供應商目前方案與範圍確認。KuroKit 的重點是建立與管理自訂變更監控並拉取結構化事件，不是宣稱 MCP 獨家。

## MCP 有 prompts 與 resources 嗎？

有。伺服器透過標準 MCP prompts/resources 方法提供靜態唯讀 prompts（company_watchlist、sec_filings、industry_announcements、watchlist_digest_schedule、on_demand_watchlist_summary、monitor_health_triage、rank_list_position、color_state_watch）與 resources（kurokit://docs/overview、kurokit://docs/quickstart、kurokit://docs/agent-playbook、kurokit://docs/tool-reference、kurokit://docs/security）。它們只提供流程與安全指引，不含帳號資料，也不會變更監控或設定。

## 為什麼 `https://kurokit.com/oauth/authorize` 不能單獨使用？

該頁面需要 MCP 應用程式附加的 `?client_id=` 值。若自行開啟，就無法完成連線。請改用應用程式的連接器商店，或新增自訂遠端 server。

## 可以將變更送到 n8n、Make 或 Zapier 嗎？

可以。編輯監控項目、勾選 **Webhook**，再貼上工作流程的公開 HTTPS 網址。儲存監控項目後，將簽章密鑰複製到你的工作流程。KuroKit 會以 POST 送出已簽章的 JSON，並重試失敗的遞送。詳見[Webhook 與工作流程自動化](webhooks.md)。

MCP `getEvents` 僅支援拉取，不需要選擇通知管道。

## 哪裡可以查看我的監控項目？

開啟 https://kurokit.com/dashboard。你也可以請助理呼叫 `listMonitors`。

## 如果網頁改版了會怎樣？

KuroKit 可能會在驗證你的 monitor 規則後，嘗試重新定位唯一符合的監看區域。同一個候選必須連續兩次檢查都出現，才會接受新的 selector；接受後會靜默重建 baseline，並記錄一筆不發送內容通知的「已自動修復」事件。若驗證失敗或符合的候選不明確，monitor 會走原本的 selector failed 流程，請你重新選取監看區域。`visual://` selector 不會自動救援。

## KuroKit 會把我的密碼或 cookie 送到伺服器嗎？

網頁檢查不會：擴充功能使用你瀏覽器既有的登入 session，不會把網站密碼或 session cookie 送到 KuroKit。它會把監看範圍的 HTML／文字與檢查 metadata 送到 KuroKit。RSS、official API 與 custom JSON（`user_api`）由 KuroKit 伺服器抓取；`user_api` 只能在 Dashboard 設定，請求憑證存在伺服器端僅 service-role 可讀的表（未做靜態欄位加密）。若你開啟 AI 過濾／同義詞 AI、產生手動摘要或收到排程 watchlist digest 摘要，相關的變更文字／diff 與條件會送到 KuroKit 設定好的 AI 供應商；數字檢查與未開啟同義詞 AI 的關鍵字檢查不會呼叫 LLM。

## 助理可以立即檢查 monitor 或讀取 logs 嗎？

可以。`checkNow` 使用與 Dashboard Check now 相同的立即檢查流程（網頁檢查排入擴充功能佇列；伺服器來源立即抓取）。`getMonitorLogs` 回傳 monitor 健康狀態、期間用量、最近 monitor_logs 與計數；KuroKit 不會為每次未變更的檢查儲存一列。`triageEvents` 可標記 seen／flagged／hidden，預設事件拉取會排除 hidden，`includeHidden=true` 可包含。

## 可以排程 watchlist 報告嗎？

可以，需選擇啟用。`scheduleWatchlistDigest` 為一個 watchlist 設定每日或每週 UTC 的 Email／Telegram 摘要；cron 依上次寄送（或上次檢視／7 天）後的事件產生摘要，並把歷史存在 `listWatchlistDigests`。它是 watchlist 報告，不是逐事件主題通知、通知群組或 webhook 遞送；Dashboard 手動摘要仍另行操作。

## 可以透過 MCP 使用色彩 monitor 或 custom JSON 嗎？

色彩／狀態模式可透過 MCP 用於網頁（`css_scrape`）monitor，但需 selector 並設定 `pickMode: "color"` 或 `visual://` box（`visual://` 座標仍以 Dashboard picker 最方便）。Custom JSON（`user_api`）只能在 Dashboard 設定，因為請求憑證不得經由對話或 MCP 傳遞；CSV export 也維持 Dashboard-only，agent 應自行用 `getEvents`／`getHistoricalDiff` 格式化。

## KuroKit 會保存變更歷史嗎？

會，保存的是事件歷史。`getHistoricalDiff` 可查詢單一 monitor 最多約 180 天的結構化歷史（預設從 180 天前起算）。KuroKit 儲存變更事件、diff、hash、清理後的 baseline／狀態摘要與 metadata，不會為每次未變更的檢查存一列，因此歷史是事件式紀錄，不是完整的逐次檢查時間序列。若你需要每次檢查的數值、完整頁面快照或長期法務保存，請使用專門的記錄、視覺 diff 或歸檔工具。

## KuroKit 有內建 AI 摘要或重要性分數嗎？

沒有逐事件的內建 AI 摘要，也沒有 0–100 重要性分數。`topic_ai` 只回傳變更是否符合你的主題描述，以及信心分數與一行符合原因。Dashboard 手動 watchlist 摘要與選擇啟用的排程 watchlist digest 報告，會用設定的 AI 供應商摘錄單一 watchlist 的事件；AI 不可用或額度用盡時退回規則式摘要。已連接的 AI agent 可以用自己的模型讀取 `getEvents` 或 `getHistoricalDiff` 後自行摘要或分類；KuroKit 不會把這些結果寫回。

## KuroKit 可以自架（self-host）嗎？

不行。KuroKit 是託管服務：Web 應用程式與 MCP 伺服器由 KuroKit 營運，瀏覽器擴充功能連線到它們。目前沒有自架版 KuroKit，也沒有資料駐留地區選項。若自架或資料駐留是硬性需求，請選擇 changedetection.io 等自架監控工具或自行維護的架構；若你需要託管式監控、MCP 與結構化事件，KuroKit 才是合適選擇。

## 哪裡可以取得協助？

- 安裝指南：https://kurokit.com/docs/mcp
- 疑難排解：[疑難排解](troubleshooting.md)
- 常見問題：https://kurokit.com/docs/faq
- 電子郵件：support@kurokit.com
