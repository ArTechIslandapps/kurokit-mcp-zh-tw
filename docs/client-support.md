# 用戶端支援

最後確認日期：2026-10-21。

KuroKit 提供一個託管的遠端 MCP 端點。有些 AI 應用程式可以直接加入，有些則只透過自家審核過的連接器或外掛目錄提供 MCP。

| 用戶端 | 使用 MCP 的方式 | KuroKit 支援狀態 | 指南 |
| --- | --- | --- | --- |
| Claude | 連接器目錄或自訂遠端 MCP | 使用直接設定 | [Claude](connect-claude.md) |
| Cursor | MCP 商店或自訂遠端 MCP | 使用直接設定 | [Cursor](connect-cursor.md) |
| ChatGPT / Codex | 連接器或自訂遠端 MCP（若可用） | 使用直接設定 | [ChatGPT / Codex](connect-chatgpt.md) |
| Grok / Grok Bot | 自訂遠端 MCP 連接器 | Grok 與 Grok Bot 皆支援；KuroKit 未列入 Grok 目錄，請以自訂 server 加入 | [Grok / Grok Bot](connect-grok-bot.md) |
| Meta Muse | 透過 Muse Connector Platform 使用 MCP 連接器；已核准的連接器會出現在 **Settings > Connectors** | KuroKit 尚未通過 Muse 連接器審核，Muse 也沒有官方說明的自助式 MCP 網址 | 請見下方 Muse 說明 |
| OpenAI dots | 為 ChatGPT 帳號安裝的外掛；外掛可以包含 MCP server | KuroKit 尚未上架為外掛，dots 也沒有官方說明的自訂 MCP 網址 | 請見下方 dots 說明 |
| 其他 MCP 用戶端 | 自訂遠端 MCP | 使用端點搭配 OAuth 或 token | [任何 MCP 用戶端](connect-any-client.md) |

## Meta Muse

Meta 有為 Muse 提供 MCP 連接器的說明，但公開的連接器必須經過 Muse Connector Platform 的審核流程。已核准的連接器可以在 Muse 的 **Settings > Connectors** 中找到。

如果某項服務不在清單中，Muse 也可以建立 Custom Connector。Meta 表示不會審核自訂連接器，而且該流程可能會要求填寫 API 資訊，而不是單純的 MCP 網址。不要假設貼上網址就足夠，也不要把 KuroKit 的 token 貼進 Muse 對話。

目前 KuroKit 尚未成為通過審核的 Muse 連接器。在 KuroKit 上架，或 Meta 提供自助式自訂 MCP 流程之前，請改用其他用戶端。

資料來源：

- https://platform.muse.ai/docs
- https://www.meta.com/help/artificial-intelligence/1687253048996149/

## OpenAI dots

OpenAI dots 使用的是安裝並啟用於你 ChatGPT 帳號的支援外掛。OpenAI 的外掛文件允許外掛包含 MCP server，但 dots 的文件並沒有提供直接填寫自訂 MCP 網址的設定。

KuroKit 目前尚未上架為 ChatGPT 外掛，因此沒有可直接提供的 dots 設定步驟。請改用支援自訂 MCP 連接器的 ChatGPT/Codex，或上方表格中的其他用戶端。如果 KuroKit 日後成為外掛，請為需要使用它的帳號與 dot 啟用該外掛。

資料來源：

- https://learn.chatgpt.com/docs/dots
- https://developers.openai.com/plugins/concepts/mcp-server

## 驗證說明

「支援 MCP」不代表 KuroKit 已列在該應用程式的目錄中。要進入目錄必須另外送審並通過審核。上表的狀態描述的是官方文件記載的支援情況，不代表 KuroKit 已實際通過測試並上架。
