# Webhook 與工作流程自動化

如果你想讓 KuroKit 將變更推送到 n8n、Make、Zapier 或自家服務，請使用 webhook。

這與 MCP 不同。`getEvents` 是拉取（pull）：由你的 AI 應用程式向 KuroKit 索取事件。webhook 是推送（push）：當監控項目比對到變更時，KuroKit 主動對你的網址送出 HTTP `POST`。

同一個監控項目可以同時使用兩者。

## 拉取還是推送？

| 選項 | 方向 | 適用情境 |
| --- | --- | --- |
| MCP `getEvents` | 拉取 | 需要時或依排程檢查變更的 AI 助理。不需要為每個監控項目設定通知管道。 |
| Webhook | 推送 | 需要立即反應的 n8n、Make、Zapier 或自家後端。 |
| Email / Telegram | 推送 | 想在信箱或聊天中收到通知的人。 |

MCP 沒有即時串流的監控比對結果，也沒有 `registerTrigger` 工具。若要增量讀取，請以 `since=` 輪詢 `getEvents`。

## 開始之前

你需要：

- 一個 KuroKit 帳號與一個監控項目。
- 一個公開的 `https://` 接收端網址。
- 一個能在 5 秒內回傳 `2xx` 的接收端。

localhost 與私有網路網址都會被拒絕。接收端必須能從公開網際網路存取。

## 在儀表板啟用 webhook

1. 開啟監控項目並編輯。
2. 在 **Notify me via** 下勾選 **Webhook**。
3. 貼上工作流程 webhook 節點提供的網址。
4. 儲存監控項目。
5. 簽章密鑰出現時請立即複製，它只會顯示一次。
6. 從監控項目送出測試通知，確認接收端有收到。

測試遞送的 JSON 內容會包含 `"test": true`。請用這個欄位避免把測試當成真實變更。

之後修改網址不會改變簽章密鑰。移除 webhook 通知管道後就不再遞送。

## 透過 MCP 建立 webhook 監控

AI 代理程式建立或更新監控項目時，請在 `notifyChannels` 加入 `webhook`，並提供 `webhookUrl`：

```json
{
  "notifyChannels": ["webhook"],
  "webhookUrl": "https://your-receiver.example.com/kurokit"
}
```

寫入回應會包含一次性的 `webhookSecret`。請將它存到接收端的環境變數中。`listMonitors` 會顯示最後一次的 webhook 錯誤，但永遠不會顯示密鑰。

## 請求格式

KuroKit 送出：

```text
POST /your-path HTTP/1.1
Content-Type: application/json
X-KuroKit-Event: monitor.change
X-KuroKit-Signature: t=1760000000,v1=<hex hmac>
```

內容範例：

```json
{
  "schema_version": 2,
  "monitor_id": "11111111-1111-1111-1111-111111111111",
  "event_id": "22222222-2222-2222-2222-222222222222",
  "monitor_name": "Competitor pricing",
  "subject": "KuroKit: Competitor pricing",
  "body": "The watched text changed.",
  "target_url": "https://example.com/pricing",
  "diff_summary": "The watched text changed.",
  "judged_by": "rule",
  "added": ["Pro plan: $49"],
  "removed": ["Pro plan: $39"],
  "sent_at": "2026-10-21T12:00:00.000Z"
}
```

`event_id`、`monitor_name`、`target_url`、`diff_summary`、`added`、`removed` 等欄位在沒有資料時會省略。`test: true` 只會在測試遞送中出現。

如果你的工作流程可能收到重複遞送，請以 `event_id` 作為幂等鍵（idempotency key）。

## 驗證簽章

簽章是對「時間戳、一個句點、原始請求內容」計算的 HMAC-SHA256：

```text
signature = HMAC-SHA256(secret, "<t>.<raw body>")
```

`X-KuroKit-Signature` 標頭包含 `t=<unix 秒>` 與 `v1=<hex 摘要>`。請在解析 JSON 之前，用原始內容（raw body）驗證，並拒絕過舊的時間戳以降低重播風險。

Node.js 範例：

```js
import crypto from "node:crypto";

function verifyKuroKitSignature(rawBody, header, secret, maxAgeSeconds = 300) {
  const parts = Object.fromEntries(
    header.split(",").map((part) => {
      const index = part.indexOf("=");
      return [part.slice(0, index), part.slice(index + 1)];
    })
  );

  const timestamp = Number(parts.t);
  const received = parts.v1;
  if (!Number.isFinite(timestamp) || !received) return false;
  if (Math.abs(Date.now() / 1000 - timestamp) > maxAgeSeconds) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");

  const expectedBuffer = Buffer.from(expected, "hex");
  const receivedBuffer = Buffer.from(received, "hex");
  return (
    expectedBuffer.length === receivedBuffer.length &&
    crypto.timingSafeEqual(expectedBuffer, receivedBuffer)
  );
}
```

請將密鑰保存在 server 端。不要放進瀏覽器、公開的工作流程或 AI 對話中。

## n8n

1. 新增 **Webhook** 節點。
2. 將 **HTTP Method** 設為 `POST`。
3. 將 **Respond** 設為 `Immediately`，回應碼 `200`。
4. 複製 **Production URL**。測試網址只在工作流程等待測試事件時有效。
5. 將正式環境網址貼到 KuroKit 監控項目的 **Webhook URL** 欄位並儲存。
6. 將簽章密鑰複製到 n8n 的憑證或環境變數。
7. 啟用工作流程。
8. 送出 KuroKit 測試通知。如果不希望測試事件觸發真實動作，請依 `test: true` 分流或過濾。

如果你的 n8n 版本有 raw-body 選項，請在驗證簽章時啟用。否則請在小型代理服務中驗證簽章，或者跳過簽章驗證，並將 webhook 網址本身當成密鑰保護。

請盡快回傳 `2xx`。如果工作流程需要執行較久，請先回應再非同步處理；KuroKit 會在 5 秒後逾時。

## Make 與 Zapier

- **Make：** 新增 **Custom webhook**，複製其位址並貼到 KuroKit。
- **Zapier：** 使用 **Webhooks by Zapier -> Catch Hook**，複製網址並貼到 KuroKit。

兩者都應立即回傳成功回應。如果工作流程可能收到重試，請以 `event_id` 去除重複。

## 重試與錯誤

- 逾時：每次嘗試 5 秒。
- 重試：約 1 分鐘、5 分鐘、30 分鐘、30 分鐘後。
- 上限：含第一次共 5 次嘗試。
- 之後 KuroKit 就不再重試該次遞送。

監控項目的編輯頁會顯示最後一次的 webhook 錯誤。MCP `listMonitors` 也會回傳 `webhook.lastError`。遞送失敗不代表變更遺失；事件仍在事件記錄中，可以用 `getEvents` 讀取。

## 疑難排解

**工作流程完全沒有收到內容**

- 確認已勾選 **Webhook** 且網址已儲存。
- 使用正式環境網址，不要使用 n8n 的測試網址。
- 啟用 n8n 工作流程。
- 確認接收端在 5 秒內回傳 `2xx`。
- 確認監控項目確實比對到變更。第一次檢查只會建立快照。

**KuroKit 拒絕該網址**

網址必須是公開的 `https://`。localhost、私有 IP 與非 HTTPS 網址都會被拒絕。

**測試收得到，但實際變更收不到**

- 確認工作流程已啟用。
- 確認監控項目確實比對到變更。
- 確認沒有因為要求 `test: true` 而把所有真實事件都過濾掉。

**接收端收到重複內容**

重試與至少一次遞送（at-least-once）可能造成重複。請以 `event_id` 去除重複。

**我只需要讓 AI 代理程式讀取變更**

不要使用 webhook。讓監控項目維持僅拉取，並以 `since=` 呼叫 MCP `getEvents`。

## 相關文件

- [快速開始](quickstart.md)
- [疑難排解](troubleshooting.md)
- [常見問題](faq.md)
- [供代理程式讀取的摘要](../llms.txt)
