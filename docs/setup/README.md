# Agent 自動設定指南

這個資料夾的每一份文件都寫成「可以整份交給外部 AI 代理逐步執行」的格式：步驟有編號、指令可直接複製、每一步都有驗證方式。代理遇到需要人親手做的步驟（標示 **〔人〕**）要停下來請你操作，不要自己猜。

| 文件 | 做什麼 | 需要的 Token 權限 |
| --- | --- | --- |
| [remote-mcp.md](remote-mcp.md) | 開啟 Remote MCP、建立 `tlm_…` Token，接上 Claude Code、Claude Desktop／Cursor、ChatGPT、Cue | 依用途勾選 |
| [line-worker.md](line-worker.md) | LINE 官方帳號 → Cloudflare Worker → 收件匣 | 只勾「寫入收件匣」 |
| [telegram-worker.md](telegram-worker.md) | Telegram Bot → 單檔 Cloudflare Worker → 收件匣 | 只勾「寫入收件匣」 |

先做 [remote-mcp.md](remote-mcp.md) 的第 1–2 步，其他兩份都依賴它產生的 Token 與端點網址。

## 安全邊界（代理必須遵守）

1. **Token 只顯示一次。** 伺服器只存它的 SHA-256。不要把 Token 貼進對話、Issue、程式碼或任何會被提交的檔案；只放進用戶端的密鑰欄位、安全表單或 `wrangler secret put`。
2. **唯寫收件匣。** 機器人類用途（LINE、Telegram、回寫結果）只勾「寫入收件匣」（`write:inbox`）。這種 Token 沒有任何讀取工具：`tools/list` 只會列出 `create_inbox_note`。
3. **草稿不是筆記。** 外部寫入的內容先進伺服器上的收件匣佇列（最多 200 則待收、每則內文最多 20,000 字），要等你在已解鎖的瀏覽器打開 Toolowner，才會收進 My Note（標籤 `inbox`）並清出佇列。外部永遠改不到、刪不到既有筆記。
4. **上鎖筆記不離開裝置。** 上鎖的筆記與收藏連標題都不會出現在伺服器投影裡；沒有任何 Token 能讀到它們。
5. **最小權限。** 只有「讀取筆記」或「讀取收藏」的 Token 存在時，伺服器上才會有對應類別的明文投影。帳號裡只剩唯寫 Token 時，伺服器上沒有任何筆記或收藏的明文。
6. **關閉＝撤銷全部。** 在設定頁關掉 Remote MCP 會撤銷所有 Token 並刪除投影（會先確認一次）。收件匣裡尚未收進的草稿會保留。
7. **外洩處理。** 到設定頁撤銷該 Token，再建立新的、重新放進用戶端或 Worker secrets。
8. **不是端對端加密。** 經過 LINE、Telegram 或第三方 AI 的內容，對方伺服器看得到。機密內容請直接在 Toolowner 裡寫。

## 共用常數

| 項目 | 值 |
| --- | --- |
| 端點 | 設定 › AI 與整合 › Remote MCP 開關下方顯示的網址（Streamable HTTP，`POST`）；以下文件以 `<ENDPOINT>` 代表，只接受 HTTPS |
| 驗證 | `Authorization: Bearer tlm_…` |
| Token 格式 | `tlm_` ＋ 43 個 base64url 字元 |
| 每個帳號 | 最多 10 個有效 Token |
| 權限 | 讀取筆記 `read:notes` · 讀取收藏 `read:bookmarks` · 寫入收件匣 `write:inbox` |
| 工具 | `search_notes`、`get_note`（讀取筆記）· `search_bookmarks`（讀取收藏）· `create_inbox_note`（寫入收件匣） |
