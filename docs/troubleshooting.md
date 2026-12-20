# 疑難排解

如果本頁無法解決問題，請先參考官方指南：https://kurokit.com/docs/mcp

## 應用程式找不到 KuroKit 工具，或回應 401

1. 開啟 https://kurokit.com/dashboard/mcp
2. 建立新的 token。
3. 貼到應用程式的 MCP 設定中。
4. 重新載入 MCP 或重新啟動應用程式。
5. 再次詢問：`Call the KuroKit MCP tool listMonitors.`

不要把 token 貼到對話裡。

如果你是從商店加入 KuroKit，請先移除再重新加入，然後登入。

## 我的應用程式是 Meta Muse 或 OpenAI dots

Meta Muse 在聊天中輸入「connect this mcp server: https://mcp.kurokit.com/mcp」即可連線（已實測）。OpenAI dots 使用已安裝的外掛，且沒有官方說明的自訂 MCP 網址；KuroKit 尚未上架為外掛，所以請改用 Claude、Cursor、ChatGPT/Codex、Grok/Grok Bot 或 Meta Muse。請見[用戶端支援矩陣](client-support.md)。

## 應用程式顯示「not in the MCP catalog」

請選擇 **Add custom** 或 **manual remote server**，然後使用：

```text
https://mcp.kurokit.com/mcp
```

請使用小寫，不要在 `/mcp` 後加上結尾斜線或路徑。

## 應用程式要求 token 或 OAuth

- 如果應用程式開啟的登入頁網址列帶有 `?client_id=`，請在該頁面完成授權。你可能不需要 token。
- 如果應用程式要求 token，請在 https://kurokit.com/dashboard/mcp 建立，並貼到應用程式的 MCP 設定中。
- 不要自行開啟 `https://kurokit.com/oauth/authorize`。沒有 MCP 應用程式附加的 `?client_id=` 值，這個網址不會有任何作用。

## 網頁監控項目的 Last check 一直空白

瀏覽器擴充功能（Chrome 或 Edge）負責開啟頁面。請在被監控的頁面上檢查：

1. 保持被監控的頁面開啟。
2. 在該分頁點擊 KuroKit 圖示，不要點儀表板分頁。
3. 確認 **This site** 對被監控網站顯示 **Allowed**。
4. 如果看到 **Allow** 按鈕，請點擊並在瀏覽器提示中核准。
5. 保持瀏覽器開啟。關閉瀏覽器或讓電腦休眠都會停止檢查。

**Connected** 只表示擴充功能已登入，不代表已允許該網站。

如果曾關閉瀏覽器或電腦睡眠，檢查會暫停。重新開啟並維持擴充功能 Connected、網站 Allowed 後，下一次成功檢查會把目前頁面與最後儲存的 baseline 比對，回報期間的淨變更，不會重播中間的每一次變化。重開後想立刻確認，可執行 Check now。RSS 與官方 API 監控由伺服器端繼續執行，不需要瀏覽器。

## 第一次檢查顯示 0 個事件

這是正常現象。第一次檢查會儲存快照，第二次檢查才可能偵測到變更。請等待 5–10 分鐘，然後再次查詢事件。

## 監控項目數量已達上限

你的方案已達啟用中 monitor 上限。請刪除舊的監控項目，或將它移到 **Saved shelf**，然後再試一次。目前限制請見 https://kurokit.com/pricing。

## 頁面需要登入

當已安裝瀏覽器擴充功能（Chrome 或 Edge）且已允許該網站時，KuroKit 可以監控你已登入的頁面。AI 應用程式不會取得你的密碼或工作階段 cookie。KuroKit 不會繞過登入、MFA、CAPTCHA 或反機器人控制。若 session 過期或頁面出現 CAPTCHA／驗證挑戰，請開啟頁面、重新登入或完成驗證，再執行 Check now。

## 頁面是用 JavaScript 建構的

請助理使用瀏覽器分頁轉譯模式，並讓頁面在你的瀏覽器中保持開啟。瀏覽器必須持續執行。

## 助理找不到頁面中的正確區塊

請助理呼叫 `requestSelectorPick`。它會回傳挑選連結與設定指引；若偵測不到擴充功能，也會附上 Chrome／Edge 下載連結。請在已安裝且已連線 KuroKit 擴充功能的同一個瀏覽器中開啟挑選連結、允許該網站，並點選要監控的區域，再請助理呼叫 `getSelectorPickResult`。Dashboard 的點選工具仍可作為備用；若缺少擴充功能，挑選頁面會顯示安裝／連線檢查清單。

## n8n、Make、Zapier 或我的 webhook 收不到任何內容

1. 編輯監控項目，確認已勾選 **Webhook** 且網址已儲存。
2. 使用工作流程的正式環境網址，不要使用只會短暫監聽的測試網址。
3. 啟用工作流程。
4. 在 5 秒內回應 `2xx`。若工作流程需要執行較久，應先回應再繼續處理。
5. 確認監控項目確實比對到變更。第一次檢查只會建立快照。

KuroKit 會重試失敗的遞送，但若接收端一直未回應 `2xx`，最終將不再收到重試。請檢查監控項目最後一次的 webhook 錯誤。詳見[Webhook 與工作流程自動化](webhooks.md)。

## 我的 webhook 網址被拒絕

網址必須是公開的 `https://`。localhost 與私有網路位址都會被拒絕。接收端必須能從公開網際網路存取。

## webhook 測試收得到，但實際變更收不到

- 確認工作流程已啟用。
- 確認監控項目已比對到變更。
- 確認篩選條件沒有要求 `test: true`；實際遞送不會包含此欄位。
- 使用 `event_id` 去除重試造成的重複。

## 我只需要讓 AI 代理程式讀取變更

不要使用 webhook。讓監控項目維持僅拉取，並以 `since=` 呼叫 MCP `getEvents`，不需要選擇通知管道。

## 仍然無法解決

- 常見問題：https://kurokit.com/docs/faq
- 聯絡方式：support@kurokit.com
- 請附上監控項目名稱、頁面網址與錯誤訊息。不要傳送你的 token。
