# 螢幕截圖清單

請將檔案放在這個資料夾。使用 PNG、裁剪到相關視窗，並移除 token、email 地址、監控項目名稱及其他個人資料。

## 必要

| 檔名 | 要呈現的內容 | 不可出現 |
| --- | --- | --- |
| `extension-connected-allowed.png` | 在被監控分頁上的瀏覽器擴充功能小視窗。Account 顯示 Connected，This site 對該網站顯示 Allowed for。 | Email、token、無關的分頁 |
| `dashboard-create-token.png` | https://kurokit.com/dashboard/mcp，且看得到 Create token 按鈕。 | token 本身 |
| `connector-store-kurokit.png` | 某個 AI 應用程式的連接器或 MCP 商店中的 KuroKit 項目。 | 帳號 email、帳務資訊 |
| `connection-success.png` | 加入連線後的 AI 對話，列出使用者的監控項目。 | 若涉及隱私，請隱藏監控項目名稱或網址 |

如果 KuroKit 目前未列在任何公開商店中，`connector-store-kurokit.png` 是選用項目。不要偽造或編輯商店頁面。

## 選用

| 檔名 | 要呈現的內容 |
| --- | --- |
| `wikipedia-target-url.png` | 從回傳的 `targetUrl` 開啟的 Wikipedia 近期變更頁面，且看得到 KuroKit 擴充功能圖示。 |
| `dashboard-monitor.png` | 儀表板中的監控項目，帶有最近的 Last check 時間。請隱藏私密的監控項目名稱與網址。 |
| `troubleshooting-allow-site.png` | 擴充功能面板中針對 `en.wikipedia.org` 顯示 Allow 按鈕。 |

## 圖片規則

- 格式：PNG。
- 寬度：1200–1600 px 即可。
- 大小：盡量讓每個檔案保持在約 500 KB 以內。
- 除非瀏覽器介面有助於說明點擊位置，否則請裁掉。
- 檔名使用小寫字母與連字號。
- 絕對不要包含真實的 Bearer token、email 地址、密碼或卡號。

## 提交圖片

一般 PNG 不需要 Git LFS。請讓每個檔案維持在上述大小建議範圍內。

不要先推送含機密的圖片再事後補救。即使檔案被替換，它仍會留在 Git 歷史中。

在文件中引用圖片時請使用相對路徑。`docs/` 中的頁面使用 `../assets/extension-connected-allowed.png`。
