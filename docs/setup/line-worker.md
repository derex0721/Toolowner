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

這份文件本身就是完整程式：下面兩個區塊複製到一個**倉庫外的新資料夾**就能部署，不 import 任何套件。

```sh
mkdir toolowner-line-inbox && cd toolowner-line-inbox
```

`wrangler.toml`（`TOOLOWNER_MCP_URL` 換成 [remote-mcp.md](remote-mcp.md) 第 1 步的端點網址；回覆語言 `zh-TW` 或 `en`）：

```toml
name = "toolowner-line-inbox"
main = "worker.ts"
compatibility_date = "2026-12-01"
workers_dev = true

# No KV, D1, R2, Durable Object or Queue binding: the Worker stores nothing.
# Observability stays off so no request is kept in Workers Logs.
[observability]
enabled = false

[vars]
TOOLOWNER_MCP_URL = "<ENDPOINT>"   # 換成 remote-mcp.md 第 1 步的端點網址（只接受 HTTPS）
REPLY_LANGUAGE = "zh-TW"
```

`worker.ts`：

```ts
// Private LINE inbox bridge: a zero-dependency Cloudflare Worker. Messages the owner sends to their own LINE Official Account
// become drafts in their Toolowner inbox through the scoped Remote MCP endpoint (create_inbox_note, token scope write:inbox only).
//
//   - Every POST /webhook must carry a valid X-Line-Signature (HMAC-SHA256 of the exact body under the channel secret); otherwise 401.
//   - Only LINE user ids listed in ALLOWED_LINE_USER_IDS are served, and only in a one-to-one chat. Anyone else is ignored without a reply.
//     An empty or missing list serves nobody.
//   - Nothing is stored: no database, no KV, no log of any message. Secrets come from Wrangler secrets, never from this file.
//   - The Worker can only add an inbox draft; the endpoint has no tool that reads, changes or deletes a locked note (none is ever on it).
//
// Self-contained on purpose: it imports nothing, so this one file can be deployed on its own.

export interface Env {
  LINE_CHANNEL_SECRET?: string;
  LINE_CHANNEL_ACCESS_TOKEN?: string;
  ALLOWED_LINE_USER_IDS?: string;
  TOOLOWNER_MCP_URL?: string;
  TOOLOWNER_MCP_TOKEN?: string;
  REPLY_LANGUAGE?: string;
}

export interface Deps {
  fetch: typeof fetch;
  waitUntil: (work: Promise<unknown>) => void;
}

interface WorkerContext { waitUntil(work: Promise<unknown>): void }

export const MAX_BODY_BYTES = 256 * 1024;
export const MAX_NOTE_CHARS = 20_000;
export const LINE_REPLY_URL = "https://api.line.me/v2/bot/message/reply";
const LINE_USER_ID = /^U[0-9a-f]{32}$/;
const MCP_TOKEN = /^tlm_[A-Za-z0-9_-]{43}$/;
const UPSTREAM_TIMEOUT_MS = 8_000;

const plain = (status: number, body: string, extra: Record<string, string> = {}) =>
  new Response(body, { status, headers: { "content-type": "text/plain; charset=utf-8", "cache-control": "no-store", "x-content-type-options": "nosniff", ...extra } });

// ---------- signature ----------

function base64ToBytes(value: string): Uint8Array | null {
  if (!/^[A-Za-z0-9+/]+={0,2}$/.test(value) || value.length % 4 !== 0) return null;
  try {
    const bin = atob(value);
    const out = new Uint8Array(bin.length);
    for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
    return out;
  } catch { return null; }
}

// True only when `signature` is the base64 HMAC-SHA256 of `body` under `secret`. crypto.subtle.verify compares in constant time.
export async function verifyLineSignature(body: Uint8Array, signature: string | null, secret: string): Promise<boolean> {
  if (!secret || !signature) return false;
  const mac = base64ToBytes(signature.trim());
  if (!mac || mac.length !== 32) return false;
  const key = await crypto.subtle.importKey("raw", new TextEncoder().encode(secret), { name: "HMAC", hash: "SHA-256" }, false, ["verify"]);
  return crypto.subtle.verify("HMAC", key, mac as BufferSource, body as BufferSource);
}

// ---------- allow list ----------

export function allowedUserIds(raw: string | undefined): ReadonlySet<string> {
  return new Set((raw ?? "").split(/[\s,]+/).map((s) => s.trim()).filter((s) => LINE_USER_ID.test(s)));
}

// ---------- text → inbox draft ----------

// Control characters (but newline and tab), zero-width characters and bidi overrides, as the endpoint removes them too.
const UNSAFE = /[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F​-‏‪-‮⁦-⁩﻿]/g;
export const cleanText = (text: string): string => text.replace(/\r\n?/g, "\n").replace(UNSAFE, "").trim();

const TRACKING = /^(utm_[a-z_]+|fbclid|gclid|igshid|igsh|mc_cid|mc_eid|_hsenc|_hsmi|si|openExternalBrowser)$/i;
const URL_IN_TEXT = /https?:\/\/[^\s<>"'「」『』（）()]+/gi;

// An http(s) address without tracking parameters, or null when the text is not one.
export function cleanUrl(raw: string): string | null {
  let u: URL;
  try { u = new URL(raw.replace(/[.,;:!?。，、！？]+$/u, "")); } catch { return null; }
  if (u.protocol !== "https:" && u.protocol !== "http:") return null;
  if (u.username || u.password) return null;
  for (const key of [...u.searchParams.keys()]) if (TRACKING.test(key)) u.searchParams.delete(key);
  if (!u.search || u.search === "?") u.search = "";
  return u.href;
}

export interface InboxDraft { readonly title: string; readonly body: string; readonly kind: "link" | "text" }

// A LINE text message as an inbox draft: a message that is only an address becomes a link draft titled by its site; anything else keeps
// its words, with every address in it cleaned. Null when nothing is left.
export function draftFromText(text: string, now: Date = new Date()): InboxDraft | null {
  const clean = cleanText(text).slice(0, MAX_NOTE_CHARS);
  if (!clean) return null;
  const stamp = now.toISOString().slice(0, 10);
  const only = /^\S+$/.test(clean) ? cleanUrl(clean) : null;
  if (only) return { kind: "link", title: `LINE · ${new URL(only).hostname.replace(/^www\./, "")} · ${stamp}`, body: `${only}\n\nvia LINE` };
  const body = clean.replace(URL_IN_TEXT, (m) => cleanUrl(m) ?? m);
  const first = body.split("\n").find((l) => l.trim())!.trim();
  const title = `LINE · ${first.length > 60 ? `${first.slice(0, 60).trimEnd()}…` : first}`;
  return { kind: "text", title: title.slice(0, 200), body: `${body}\n\nvia LINE` };
}

export function mcpPayload(draft: InboxDraft, id: number | string = 1) {
  return { jsonrpc: "2.0" as const, id, method: "tools/call" as const, params: { name: "create_inbox_note" as const, arguments: { title: draft.title, body: draft.body } } };
}

// ---------- the Toolowner call ----------

export type InboxResult = { ok: true } | { ok: false; reason: "not_configured" | "auth" | "inbox_full" | "refused" | "upstream" };

export async function sendToInbox(draft: InboxDraft, env: Env, doFetch: typeof fetch): Promise<InboxResult> {
  const token = env.TOOLOWNER_MCP_TOKEN?.trim() ?? "";
  let endpoint: URL;
  try { endpoint = new URL(env.TOOLOWNER_MCP_URL?.trim() ?? ""); } catch { return { ok: false, reason: "not_configured" }; }
  // The token never travels in clear text or with credentials in the address.
  if (endpoint.protocol !== "https:" || endpoint.username || endpoint.password || !MCP_TOKEN.test(token)) return { ok: false, reason: "not_configured" };
  let res: Response;
  try {
    res = await doFetch(endpoint.href, {
      method: "POST",
      redirect: "error",
      headers: { authorization: `Bearer ${token}`, "content-type": "application/json", accept: "application/json, text/event-stream", "mcp-protocol-version": "2025-06-18" },
      body: JSON.stringify(mcpPayload(draft, crypto.randomUUID())),
      signal: AbortSignal.timeout(UPSTREAM_TIMEOUT_MS),
    });
  } catch { return { ok: false, reason: "upstream" }; }
  if (res.status === 401 || res.status === 403) return { ok: false, reason: "auth" };
  if (!res.ok) return { ok: false, reason: "upstream" };
  let answer: { error?: { code?: number; message?: string }; result?: { isError?: boolean; content?: { text?: string }[] } };
  try { answer = await res.json(); } catch { return { ok: false, reason: "upstream" }; }
  if (answer?.error) return { ok: false, reason: answer.error.code === -32001 ? "auth" : "refused" };
  if (!answer?.result) return { ok: false, reason: "upstream" };
  if (answer.result.isError) return { ok: false, reason: /inbox is full/i.test(answer.result.content?.[0]?.text ?? "") ? "inbox_full" : "refused" };
  return { ok: true };
}

// ---------- replies ----------

const REPLIES = {
  "zh-TW": {
    link: "已收進 Toolowner 收件匣 🔗", text: "已收進 Toolowner 收件匣 ✓", unsupported: "目前只收文字與連結。",
    not_configured: "沒有存進去：Worker 尚未設定好 Toolowner 端點或 Token。", auth: "沒有存進去：Remote MCP Token 無效、已撤銷，或 Remote MCP 已關閉。",
    inbox_full: "沒有存進去：收件匣已滿，請先打開 Toolowner 收進筆記。", refused: "沒有存進去：內容被拒收（太長或空白）。", upstream: "沒有存進去：暫時連不上 Toolowner，請稍後再傳一次。",
  },
  en: {
    link: "Saved to your Toolowner inbox 🔗", text: "Saved to your Toolowner inbox ✓", unsupported: "Only text and links are taken for now.",
    not_configured: "Not saved: the Worker has no Toolowner endpoint or token yet.", auth: "Not saved: the Remote MCP token is invalid or revoked, or Remote MCP is off.",
    inbox_full: "Not saved: the inbox is full. Open Toolowner to take the drafts in first.", refused: "Not saved: the text was refused (too long or empty).", upstream: "Not saved: Toolowner could not be reached. Please send it again later.",
  },
} as const;
type ReplyKey = keyof (typeof REPLIES)["en"];
const reply = (env: Env, key: ReplyKey) => (env.REPLY_LANGUAGE?.toLowerCase().startsWith("en") ? REPLIES.en : REPLIES["zh-TW"])[key];

async function sendReply(replyToken: string, text: string, env: Env, doFetch: typeof fetch): Promise<void> {
  const access = env.LINE_CHANNEL_ACCESS_TOKEN?.trim();
  if (!access || !replyToken) return;
  try {
    await doFetch(LINE_REPLY_URL, {
      method: "POST",
      redirect: "error",
      headers: { authorization: `Bearer ${access}`, "content-type": "application/json" },
      body: JSON.stringify({ replyToken, messages: [{ type: "text", text }] }),
      signal: AbortSignal.timeout(UPSTREAM_TIMEOUT_MS),
    });
  } catch { /* a lost confirmation is not retried: the draft is already saved or already reported */ }
}

// ---------- webhook ----------

interface LineEvent {
  type?: string;
  mode?: string;
  replyToken?: string;
  source?: { type?: string; userId?: string };
  message?: { type?: string; text?: string };
}

async function handleEvent(event: LineEvent, env: Env, allowed: ReadonlySet<string>, doFetch: typeof fetch): Promise<void> {
  // One-to-one chats with an allowed person only; a group or room is never answered, even when the owner is in it.
  if (event.type !== "message" || (event.mode && event.mode !== "active")) return;
  if (event.source?.type !== "user" || !event.source.userId || !allowed.has(event.source.userId)) return;
  const replyToken = typeof event.replyToken === "string" ? event.replyToken : "";
  if (event.message?.type !== "text" || typeof event.message.text !== "string") { await sendReply(replyToken, reply(env, "unsupported"), env, doFetch); return; }
  const draft = draftFromText(event.message.text);
  if (!draft) { await sendReply(replyToken, reply(env, "refused"), env, doFetch); return; }
  const result = await sendToInbox(draft, env, doFetch);
  await sendReply(replyToken, result.ok ? reply(env, draft.kind) : reply(env, result.reason), env, doFetch);
}

async function readCapped(request: Request): Promise<Uint8Array | null> {
  const declared = Number(request.headers.get("content-length") ?? "0");
  if (Number.isFinite(declared) && declared > MAX_BODY_BYTES) return null;
  if (!request.body) return new Uint8Array();
  const reader = request.body.getReader();
  const chunks: Uint8Array[] = [];
  let size = 0;
  for (;;) {
    const { done, value } = await reader.read();
    if (done) break;
    size += value.byteLength;
    if (size > MAX_BODY_BYTES) { await reader.cancel().catch(() => {}); return null; }
    chunks.push(value);
  }
  const out = new Uint8Array(size);
  let at = 0;
  for (const c of chunks) { out.set(c, at); at += c.byteLength; }
  return out;
}

export async function handleRequest(request: Request, env: Env, deps: Deps): Promise<Response> {
  const { pathname } = new URL(request.url);
  if (pathname !== "/webhook") return plain(404, "not found");
  if (request.method !== "POST") return plain(405, "method not allowed", { allow: "POST" });
  const secret = env.LINE_CHANNEL_SECRET?.trim() ?? "";
  if (!secret) return plain(503, "not configured");
  const body = await readCapped(request);
  if (body === null) return plain(413, "too large");
  if (!(await verifyLineSignature(body, request.headers.get("x-line-signature"), secret))) return plain(401, "invalid signature");

  let payload: { events?: unknown };
  try { payload = JSON.parse(new TextDecoder().decode(body)); } catch { return plain(400, "bad request"); }
  const events = Array.isArray(payload?.events) ? (payload.events as LineEvent[]).slice(0, 20) : [];
  const allowed = allowedUserIds(env.ALLOWED_LINE_USER_IDS);
  // LINE wants a quick 200 (its "Verify" button sends no events); the work continues after the answer.
  if (events.length && allowed.size) deps.waitUntil(Promise.allSettled(events.map((e) => handleEvent(e ?? {}, env, allowed, deps.fetch))));
  return plain(200, "ok");
}

const worker = {
  fetch(request: Request, env: Env, ctx: WorkerContext): Promise<Response> {
    return handleRequest(request, env, { fetch: (input, init) => fetch(input, init), waitUntil: (work) => ctx.waitUntil(work) });
  },
};

export default worker;
```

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
