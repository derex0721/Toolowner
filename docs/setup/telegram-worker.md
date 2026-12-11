# Telegram 唯寫收件匣 Worker

傳給自己 Telegram Bot 的文字或連結 → 單檔 Cloudflare Worker → Toolowner 收件匣草稿。規則與 [LINE Worker](line-worker.md) 相同：只服務白名單裡的人、只在一對一私訊、不存任何東西、只呼叫 `create_inbox_note`。

```
Telegram App ──► Telegram ──(X-Telegram-Bot-Api-Secret-Token)──► Worker ──(create_inbox_note, Bearer tlm_…)──► Toolowner
```

這份文件本身就是完整程式：第 3 步的兩個區塊複製到一個**倉庫外的新資料夾**就能部署，不 import 任何套件。

## 前提

- Node 22 以上、Cloudflare 帳號、Telegram 帳號。
- 已讀過 [README.md](README.md#安全邊界代理必須遵守) 的安全邊界。

## 1. 〔人〕建立唯寫 Token

照 [remote-mcp.md](remote-mcp.md) 第 1–2 步：名稱 `Telegram`，**只勾「寫入收件匣」**。複製 `tlm_…`。

## 2. 〔人〕用 @BotFather 建立 Bot、取得白名單 ID

1. Telegram 搜尋 **@BotFather**（認明藍色勾勾），傳 `/newbot`，依提示取名稱與 `…bot` 結尾的帳號。
2. 複製它給的 **Bot token**（`123456789:AA…`）。這是密鑰，不要貼進任何對話。
3. 傳 `/setjoingroups` › 選你的 Bot › **Disable**，Bot 不能被拉進群組。
4. 打開你的 Bot、按 **Start**，再隨便傳一句話。
5. 在終端機取得你的數字 User ID（Webhook 還沒設定時才讀得到）：

   ```sh
   read -rs TELEGRAM_BOT_TOKEN   # 貼上 Bot token，畫面不顯示
   curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" | grep -o '"from":{"id":[0-9]*' | sort -u
   ```

   `"id":` 後面的數字就是白名單要填的值。
6. 產生 Webhook 密語（只用 `A-Z a-z 0-9 _ -`，Telegram 允許 1–256 字元）：

   ```sh
   openssl rand -hex 32
   ```

## 3. 建立 Worker 資料夾

```sh
mkdir toolowner-telegram-inbox && cd toolowner-telegram-inbox
```

`wrangler.toml`：

```toml
name = "toolowner-telegram-inbox"
main = "worker.ts"
compatibility_date = "2026-12-01"
workers_dev = true

# No KV, D1, R2, Durable Object or Queue: the Worker stores nothing. Logs stay off.
[observability]
enabled = false

[vars]
TOOLOWNER_MCP_URL = "<ENDPOINT>"   # 換成 remote-mcp.md 第 1 步的端點網址（只接受 HTTPS）
REPLY_LANGUAGE = "zh-TW"
```

`worker.ts`：

```ts
// Private Telegram inbox bridge: messages the owner sends to their own bot become drafts in their Toolowner inbox through the scoped
// Remote MCP endpoint (create_inbox_note, token scope write:inbox only). Zero dependencies; secrets come from `wrangler secret put`.
//   - Every POST /webhook must carry X-Telegram-Bot-Api-Secret-Token equal to TELEGRAM_WEBHOOK_SECRET; otherwise 401.
//   - Only user ids in ALLOWED_TELEGRAM_USER_IDS, only in a private chat. Anyone else is ignored without a reply. Empty list = nobody.
//   - Nothing is stored and nothing is logged.

export interface Env {
  TELEGRAM_BOT_TOKEN?: string;
  TELEGRAM_WEBHOOK_SECRET?: string;
  ALLOWED_TELEGRAM_USER_IDS?: string;
  TOOLOWNER_MCP_URL?: string;
  TOOLOWNER_MCP_TOKEN?: string;
  REPLY_LANGUAGE?: string;
}
export interface Deps { fetch: typeof fetch; waitUntil: (work: Promise<unknown>) => void }

export const MAX_BODY_BYTES = 256 * 1024;
export const MAX_NOTE_CHARS = 20_000;
const MCP_TOKEN = /^tlm_[A-Za-z0-9_-]{43}$/;
const SECRET_SHAPE = /^[A-Za-z0-9_-]{16,256}$/;
const TIMEOUT_MS = 8_000;

const plain = (status: number, body: string) =>
  new Response(body, { status, headers: { "content-type": "text/plain; charset=utf-8", "cache-control": "no-store", "x-content-type-options": "nosniff" } });

// Constant-time: both sides are hashed first, so length and content leak nothing through timing.
export async function sameSecret(given: string | null, expected: string): Promise<boolean> {
  if (!given || !SECRET_SHAPE.test(expected)) return false;
  const digest = async (s: string) => new Uint8Array(await crypto.subtle.digest("SHA-256", new TextEncoder().encode(s)));
  const [a, b] = await Promise.all([digest(given), digest(expected)]);
  let diff = 0;
  for (let i = 0; i < a.length; i++) diff |= a[i] ^ b[i];
  return diff === 0;
}

export function allowedUserIds(raw: string | undefined): ReadonlySet<string> {
  return new Set((raw ?? "").split(/[\s,]+/).filter((s) => /^[1-9][0-9]{0,15}$/.test(s)));
}

const UNSAFE = /[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F​-‏‪-‮⁦-⁩﻿]/g;
export const cleanText = (text: string): string => text.replace(/\r\n?/g, "\n").replace(UNSAFE, "").trim();
const TRACKING = /^(utm_[a-z_]+|fbclid|gclid|igshid|igsh|mc_cid|mc_eid|si)$/i;

export function cleanUrl(raw: string): string | null {
  let u: URL;
  try { u = new URL(raw.replace(/[.,;:!?。，、！？]+$/u, "")); } catch { return null; }
  if ((u.protocol !== "https:" && u.protocol !== "http:") || u.username || u.password) return null;
  for (const key of [...u.searchParams.keys()]) if (TRACKING.test(key)) u.searchParams.delete(key);
  if (!u.search || u.search === "?") u.search = "";
  return u.href;
}

export interface InboxDraft { readonly title: string; readonly body: string; readonly kind: "link" | "text" }

export function draftFromText(text: string, now: Date = new Date()): InboxDraft | null {
  const clean = cleanText(text).slice(0, MAX_NOTE_CHARS - 20);
  if (!clean) return null;
  const only = /^\S+$/.test(clean) ? cleanUrl(clean) : null;
  if (only) return { kind: "link", title: `Telegram · ${new URL(only).hostname.replace(/^www\./, "")} · ${now.toISOString().slice(0, 10)}`, body: `${only}\n\nvia Telegram` };
  const body = clean.replace(/https?:\/\/[^\s<>"'()]+/gi, (m) => cleanUrl(m) ?? m);
  const first = body.split("\n").find((l) => l.trim())!.trim();
  return { kind: "text", title: `Telegram · ${first.length > 60 ? `${first.slice(0, 60).trimEnd()}…` : first}`.slice(0, 200), body: `${body}\n\nvia Telegram` };
}

export function mcpPayload(draft: InboxDraft, id: string | number = 1) {
  return { jsonrpc: "2.0", id, method: "tools/call", params: { name: "create_inbox_note", arguments: { title: draft.title, body: draft.body } } };
}

export type InboxResult = { ok: true } | { ok: false; reason: "not_configured" | "auth" | "inbox_full" | "refused" | "upstream" };

export async function sendToInbox(draft: InboxDraft, env: Env, doFetch: typeof fetch): Promise<InboxResult> {
  const token = env.TOOLOWNER_MCP_TOKEN?.trim() ?? "";
  let endpoint: URL;
  try { endpoint = new URL(env.TOOLOWNER_MCP_URL?.trim() ?? ""); } catch { return { ok: false, reason: "not_configured" }; }
  if (endpoint.protocol !== "https:" || endpoint.username || endpoint.password || !MCP_TOKEN.test(token)) return { ok: false, reason: "not_configured" };
  let res: Response;
  try {
    res = await doFetch(endpoint.href, {
      method: "POST", redirect: "error", signal: AbortSignal.timeout(TIMEOUT_MS),
      headers: { authorization: `Bearer ${token}`, "content-type": "application/json", accept: "application/json, text/event-stream", "mcp-protocol-version": "2025-06-18" },
      body: JSON.stringify(mcpPayload(draft, crypto.randomUUID())),
    });
  } catch { return { ok: false, reason: "upstream" }; }
  if (res.status === 401 || res.status === 403) return { ok: false, reason: "auth" };
  if (!res.ok) return { ok: false, reason: "upstream" };
  let answer: { error?: { code?: number }; result?: { isError?: boolean; content?: { text?: string }[] } };
  try { answer = await res.json(); } catch { return { ok: false, reason: "upstream" }; }
  if (answer?.error) return { ok: false, reason: answer.error.code === -32001 ? "auth" : "refused" };
  if (!answer?.result) return { ok: false, reason: "upstream" };
  if (answer.result.isError) return { ok: false, reason: /inbox is full/i.test(answer.result.content?.[0]?.text ?? "") ? "inbox_full" : "refused" };
  return { ok: true };
}

const REPLIES = {
  "zh-TW": { link: "已收進 Toolowner 收件匣 🔗", text: "已收進 Toolowner 收件匣 ✓", unsupported: "目前只收文字與連結。",
    not_configured: "沒有存進去：Worker 尚未設定好 Toolowner 端點或 Token。", auth: "沒有存進去：Remote MCP Token 無效、已撤銷，或 Remote MCP 已關閉。",
    inbox_full: "沒有存進去：收件匣已滿，請先打開 Toolowner 收進筆記。", refused: "沒有存進去：內容被拒收（太長或空白）。", upstream: "沒有存進去：暫時連不上 Toolowner，請稍後再傳一次。" },
  en: { link: "Saved to your Toolowner inbox 🔗", text: "Saved to your Toolowner inbox ✓", unsupported: "Only text and links are taken for now.",
    not_configured: "Not saved: the Worker has no Toolowner endpoint or token yet.", auth: "Not saved: the Remote MCP token is invalid or revoked, or Remote MCP is off.",
    inbox_full: "Not saved: the inbox is full. Open Toolowner to take the drafts in first.", refused: "Not saved: the text was refused (too long or empty).", upstream: "Not saved: Toolowner could not be reached. Please send it again later." },
} as const;
type ReplyKey = keyof (typeof REPLIES)["en"];
const reply = (env: Env, key: ReplyKey) => (env.REPLY_LANGUAGE?.toLowerCase().startsWith("en") ? REPLIES.en : REPLIES["zh-TW"])[key];

async function sendReply(chatId: number, replyTo: number, text: string, env: Env, doFetch: typeof fetch): Promise<void> {
  const bot = env.TELEGRAM_BOT_TOKEN?.trim();
  if (!bot) return;
  try {
    await doFetch(`https://api.telegram.org/bot${bot}/sendMessage`, {
      method: "POST", redirect: "error", signal: AbortSignal.timeout(TIMEOUT_MS), headers: { "content-type": "application/json" },
      body: JSON.stringify({ chat_id: chatId, text, reply_parameters: { message_id: replyTo, allow_sending_without_reply: true } }),
    });
  } catch { /* a lost confirmation is not retried */ }
}

interface TelegramUpdate { message?: { message_id?: number; text?: string; from?: { id?: number; is_bot?: boolean }; chat?: { id?: number; type?: string } } }

async function handleUpdate(update: TelegramUpdate, env: Env, allowed: ReadonlySet<string>, doFetch: typeof fetch): Promise<void> {
  const m = update.message;
  if (!m || m.chat?.type !== "private" || typeof m.chat.id !== "number" || m.from?.is_bot) return;
  if (typeof m.from?.id !== "number" || !allowed.has(String(m.from.id)) || m.chat.id !== m.from.id) return;
  const replyTo = m.message_id ?? 0;
  if (typeof m.text !== "string") { await sendReply(m.chat.id, replyTo, reply(env, "unsupported"), env, doFetch); return; }
  if (m.text.trim() === "/start") return;
  const draft = draftFromText(m.text);
  if (!draft) { await sendReply(m.chat.id, replyTo, reply(env, "refused"), env, doFetch); return; }
  const result = await sendToInbox(draft, env, doFetch);
  await sendReply(m.chat.id, replyTo, result.ok ? reply(env, draft.kind) : reply(env, result.reason), env, doFetch);
}

export async function handleRequest(request: Request, env: Env, deps: Deps): Promise<Response> {
  if (new URL(request.url).pathname !== "/webhook") return plain(404, "not found");
  if (request.method !== "POST") return plain(405, "method not allowed");
  const secret = env.TELEGRAM_WEBHOOK_SECRET?.trim() ?? "";
  if (!secret) return plain(503, "not configured");
  if (!(await sameSecret(request.headers.get("x-telegram-bot-api-secret-token"), secret))) return plain(401, "unauthorized");
  if (Number(request.headers.get("content-length") ?? "0") > MAX_BODY_BYTES) return plain(413, "too large");
  const raw = await request.text();
  if (raw.length > MAX_BODY_BYTES) return plain(413, "too large");
  let update: TelegramUpdate;
  try { update = JSON.parse(raw); } catch { return plain(400, "bad request"); }
  const allowed = allowedUserIds(env.ALLOWED_TELEGRAM_USER_IDS);
  // Telegram wants a quick 2xx (otherwise it re-sends); the work continues after the answer.
  if (allowed.size) deps.waitUntil(handleUpdate(update ?? {}, env, allowed, deps.fetch).catch(() => undefined));
  return plain(200, "ok");
}

export default {
  fetch(request: Request, env: Env, ctx: { waitUntil(work: Promise<unknown>): void }): Promise<Response> {
    return handleRequest(request, env, { fetch: (input, init) => fetch(input, init), waitUntil: (work) => ctx.waitUntil(work) });
  },
};
```

## 4. 〔人〕寫入密鑰

每一行執行後，Wrangler 會提示貼上值。**只在這個提示裡貼**。

```sh
npx wrangler login
npx wrangler secret put TELEGRAM_BOT_TOKEN          # 2.2 的 Bot token
npx wrangler secret put TELEGRAM_WEBHOOK_SECRET     # 2.6 產生的密語
npx wrangler secret put ALLOWED_TELEGRAM_USER_IDS   # 2.5 的數字 ID；多個用逗號分隔
npx wrangler secret put TOOLOWNER_MCP_TOKEN         # 第 1 步的 tlm_…
```

## 5. 部署並設定 Webhook

```sh
npx wrangler deploy
```

再把 Webhook 指向 Worker，同時帶上密語（Telegram 之後每次呼叫都會在 `X-Telegram-Bot-Api-Secret-Token` 標頭送回它）：

```sh
read -rs TELEGRAM_BOT_TOKEN        # Bot token
read -rs TELEGRAM_WEBHOOK_SECRET   # 2.6 的密語
curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/setWebhook" \
  -d "url=https://<你的 Worker 網域>/webhook" \
  -d "secret_token=$TELEGRAM_WEBHOOK_SECRET" \
  -d 'allowed_updates=["message"]' \
  -d "drop_pending_updates=true"
```

應回 `{"ok":true,"result":true,…}`。

## 6. 驗證

```sh
# 不帶密語：預期 401
curl -sS -o /dev/null -w "%{http_code}\n" -X POST https://<你的 Worker 網域>/webhook -d '{}'
# Telegram 端：pending_update_count 應為 0、沒有 last_error_message
curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getWebhookInfo"
```

〔人〕傳一段文字給 Bot → 收到「已收進 Toolowner 收件匣 ✓」；傳一個網址 → 「🔗」。打開已解鎖的 Toolowner，My Note 出現標籤 `inbox` 的草稿。

回覆與疑難排解同 [LINE Worker](line-worker.md#疑難排解)；Telegram 特有：

| 狀況 | 原因 | 處理 |
| --- | --- | --- |
| 完全沒回覆、`getWebhookInfo` 顯示 401 | 密語不一致 | 重設 `TELEGRAM_WEBHOOK_SECRET` 後再跑一次 `setWebhook` |
| 完全沒回覆、沒有錯誤 | User ID 不在白名單、或在群組裡傳 | 檢查 2.5 與第 4 步 |
| 2.5 的 `getUpdates` 是空的 | 已設過 Webhook | 先 `deleteWebhook`，傳一句話再讀 |

## 7. 選用：Telegram Mini App

可以在 @BotFather 用 `/newapp`（或 Bot 設定的 Menu Button）把 `https://app.toolowner.com` 掛成 Mini App，從 Telegram 直接打開 Toolowner。這**不是**收件功能的必要步驟；若要開：

- Mini App 是 Telegram 內建瀏覽器，儲存空間與你平常的瀏覽器分開：要在裡面另外登入、解鎖，上鎖筆記的金鑰也只在那台裝置。
- 不要在 Mini App 網址帶任何 Token 或密語；Worker 不處理 Mini App 的資料，也不讀 `initData`。
- 只想收件就不要開，少一個登入面。

## 撤銷

Toolowner 設定頁撤銷 `Telegram` Token；`curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/deleteWebhook"`；`npx wrangler delete`；Bot token 外洩時到 @BotFather `/revoke`。
