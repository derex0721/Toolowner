# LINE 唯寫收件匣 Worker

傳給自己 LINE 官方帳號的文字或連結 → Cloudflare Worker → Toolowner 收件匣草稿。Worker 是單檔、零依賴的範本，由你部署在自己的 Cloudflare 帳號；規則與 [Telegram Worker](telegram-worker.md) 相同。這份只列代理可照做的步驟。

```
LINE App ──► LINE Platform ──(X-Line-Signature)──► Worker ──(create_inbox_note, Bearer tlm_…)──► Toolowner
```

## 前提

- Node 22 以上、Cloudflare 帳號、LINE 帳號。
- 已讀過 [README.md](README.md#安全邊界代理必須遵守) 的安全邊界。

## 1. 〔人〕建立唯寫 Token

照 [remote-mcp.md](remote-mcp.md) 第 1–2 步：名稱 `LINE`，**只勾「寫入收件匣」**（取消預設的「讀取筆記」）。複製 `tlm_…`，先不要關掉畫面。

## 2. 〔人〕建立 LINE Messaging API Channel

1. [LINE Developers Console](https://developers.line.biz/console/) › 建立 Provider › **Messaging API** Channel。
2. **Basic settings**：複製 **Channel secret**；頁面最下方 **Your user ID**（`U` 開頭、33 字元）就是你的 LINE User ID。
3. **Messaging API**：發行 **Channel access token (long-lived)** 並複製。**Allow bot to join group chats** 保持關閉。
4. [LINE Official Account Manager](https://manager.line.biz/) › 回應設定：關閉「自動回應訊息」與「加入好友的歡迎訊息」，開啟 **Webhook**。
5. 用 LINE 掃 Messaging API 分頁的 QR code，把官方帳號加為好友。

## 3. 準備 Worker

在**倉庫外的新資料夾**放入 LINE Worker 範本的 `worker.ts` 與 `wrangler.toml`（寫法與 [Telegram Worker](telegram-worker.md) 第 3 步相同：不綁任何儲存、日誌關閉、密鑰不寫進檔案）。

`wrangler.toml` 的 `[vars]`：`TOOLOWNER_MCP_URL` 填 [remote-mcp.md](remote-mcp.md) 第 1 步的 `<ENDPOINT>`（只接受 HTTPS），回覆語言 `REPLY_LANGUAGE` 預設 `zh-TW`。

## 4. 〔人〕寫入密鑰

每一行執行後，Wrangler 會提示貼上值。**只在這個提示裡貼**，不要寫進任何檔案或對話。

```sh
npx wrangler login
npx wrangler secret put LINE_CHANNEL_SECRET          # 2.2 的 Channel secret
npx wrangler secret put LINE_CHANNEL_ACCESS_TOKEN    # 2.3 的長期 access token
npx wrangler secret put ALLOWED_LINE_USER_IDS        # 2.2 的 User ID；多個用逗號分隔
npx wrangler secret put TOOLOWNER_MCP_TOKEN          # 第 1 步的 tlm_…
```

白名單空白＝誰都不服務。群組與聊天室一律忽略，即使你本人在裡面。

## 5. 部署並接上 Webhook

```sh
npx wrangler deploy
```

1. 〔人〕把部署網址加上 `/webhook`，填進 LINE Developers › Messaging API › **Webhook URL**。
2. 按 **Verify** → 應顯示 Success。
3. 打開 **Use webhook**。

## 6. 驗證

```sh
# 沒簽章的請求必須被拒絕（預期 401 invalid signature）
curl -sS -o /dev/null -w "%{http_code}\n" -X POST https://<你的 Worker 網域>/webhook -d '{}'
# 其他路徑一律 404
curl -sS -o /dev/null -w "%{http_code}\n" https://<你的 Worker 網域>/
```

〔人〕在 LINE 傳一段文字給官方帳號 → 收到「已收進 Toolowner 收件匣 ✓」；傳一個網址 → 收到「已收進 Toolowner 收件匣 🔗」。打開已解鎖的 Toolowner，My Note 出現標籤 `inbox` 的草稿。

## 疑難排解

| LINE 收到的回覆 | 原因 | 處理 |
| --- | --- | --- |
| 沒有任何回覆 | User ID 不在白名單、在群組裡傳、或 Webhook 未開 | 檢查 4、5 步 |
| Remote MCP Token 無效…… | Token 打錯／已撤銷，或 Remote MCP 已關閉 | 重建唯寫 Token，`npx wrangler secret put TOOLOWNER_MCP_TOKEN` |
| 收件匣已滿…… | 200 則草稿未收 | 打開已解鎖的 Toolowner 收進筆記 |
| Worker 尚未設定好…… | 端點不是 https，或 Token 格式不對 | 檢查 `wrangler.toml` 與 secret |
| 目前只收文字與連結。 | 貼圖、圖片、檔案 | 這是設計上的限制 |

## 撤銷

Toolowner 設定頁撤銷 `LINE` Token；或 `npx wrangler delete` 移除 Worker；LINE Developers 關閉 **Use webhook**。
