# Security policy

**English** · [繁體中文](#安全政策繁體中文)

Toolowner is closed-source, so this page states exactly what the product does with your data and how you can check it yourself, without reading the code. It summarises the [security & privacy whitepaper](https://toolowner.com/security) (**v2.0 · 2026-12-21**, Web implementation as of December 2026). If what you observe differs from this document, that is a problem we want to fix.

> [!IMPORTANT]
> **Toolowner is closed-source, proprietary software, and it has not commissioned an independent third-party manual security audit.** Nothing in this document is the result of an outside audit. What stands behind it is the automated checks below and your own ability to check the behaviour with your browser, which is not the same thing; please weigh it accordingly.

**Automated checks in use today**

| Check | How it runs |
| --- | --- |
| Type check (`typecheck`) | In CI |
| Lint ratchet (`lint:ratchet`) | Automated check |
| SkillSpector scan of the agent skills (`skill-scan`) | Automated check |
| Unit tests named `security-*`, and the row-level-security (RLS) audit tests | Automated tests |
| `npm audit` | By hand, from time to time; not automated |
| CodeQL and Dependabot | **Not enabled in CI yet** |

These checks catch mistakes; they do not prove there are none. To check what the app does with your data without trusting this page, follow [Verify it yourself with the Network panel](#verify-it-yourself-with-the-network-panel).

**What changed in v2.0 (2026-12-21)**

- States up front that Toolowner is closed-source and has no independent third-party manual audit, and lists the automated checks actually in use.
- Adds the [Data Flow & Privacy Matrix](#data-flow--privacy-matrix).
- Adds the [Remote MCP Threat Model & Token Lifecycle](#remote-mcp-threat-model--token-lifecycle): token lifetimes, a per-token rate limit, `last_used_at`, and separate lifecycles for the projection and for inbox drafts.
- Bring-your-own storage: states the web app's connection limit, and that the 50 MiB sync space and the 1 GB Pro attachment quota are separate.
- Known limits updated to match; the line saying there is no per-token rate limit is replaced.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Use GitHub's private vulnerability reporting: open the **[Security](../../security)** tab of this repository and choose **Report a vulnerability**. Only the maintainer can see the report.

Please include what you found, how to reproduce it (browser, device, steps) and what an attacker could do with it. **Never include a real recovery key, sync passphrase, API key or private note content**, yours or anyone else's: use test accounts and fake values.

We will reply in the advisory, keep you updated while it is being fixed, and credit you when it is published unless you prefer not to be named. Please give us a reasonable time to fix the problem before disclosing it.

In scope: the web app at https://app.toolowner.com, the website at https://toolowner.com, the companion CLI (`toolowner` on npm) and the sync service they use. Out of scope: reports that need an already compromised device or browser, social engineering, denial of service by volume, and missing headers with no demonstrated impact.

## What stays on your device

By default everything you create (notes, to-dos, saved skills, tool results) is kept in the browser on this device. On-device tools (compression, conversion, PDF and Excel merging, OCR, personal-data masking, Reader typesetting and so on) process content in the browser and send it nowhere.

Outside AI is used only if you set up a provider yourself (BYO API), and every call shows what will be sent and waits for your approval. Locked notes are never part of what is sent, and known secret shapes are replaced with placeholders first (rule-based, so see [Known limits](#known-limits-stated-plainly)).

**No ads and no tracking.** Toolowner contains no advertising and no third-party analytics or tracking scripts. The features below keep to the same line: browsing bookmarks requests no image from any site, voice input measures loudness without recording, chat route memory keeps a hash instead of your sentence, and the self-host link card logs no IP address and sets no cookie.

**Clearing the local workspace** asks for the confirm word (or your passphrase) and then a native slide-to-confirm control: it fires only when slid to 95 % or more, springs back short of that, ignores a tap on the far end, and works with the keyboard and screen readers.

## Data Flow & Privacy Matrix

Where your content goes, how it is protected on the way, and who can read it. Read the Encryption column literally: "not end-to-end encrypted" means exactly that.

| Path | Where the content goes | Encryption | Who can read it | Default |
| --- | --- | --- | --- | --- |
| **Local tools** | Processed in this browser; nothing is sent | None needed: there is no transmission | Whoever can use this device and browser | Always local; works offline |
| **Local notes (My Note)** | Kept in this browser on this device | A note you lock with a password is sealed with AES-256-GCM. A `!!` line is a screen cover, not encryption | Whoever can use this device and browser; a locked note only with its password | Local only |
| **E2EE Sync (Beta)** | Ciphertext to Toolowner's sync service (database; private R2 for records over 16 KiB) | End-to-end: sealed with AES-256-GCM on your device before upload | The server sees [metadata](#end-to-end-encrypted-sync-beta) only, never content | Off until you turn it on |
| **BYOK AI** | From your browser to the provider you set up, after you approve the call on the approval card; known secret shapes become placeholders first. A custom endpoint goes through no Toolowner server | Placeholders (rule-based), then HTTPS, or plain HTTP only to this computer or a private network. **Not end-to-end encrypted** | The provider you chose sees what the approval card shows; locked notes are never included | Off |
| **Remote MCP** | Unlocked notes or bookmarks, as far as the token scope reaches, are copied to the server as a projection that your AI tool reads through four tools | **Not end-to-end encrypted:** the projection is stored in plaintext while a read-scope token exists | Anyone holding a read-scope token; the server side can read it; locked notes are never in it | Off |
| **Telegram / LINE bridges** | Your message goes through LINE or Telegram, then a Worker in your own Cloudflare account, then a write-only inbox token into a draft | **Not end-to-end encrypted:** the draft waits in plaintext until your unlocked browser collects it, and only then enters sync | LINE or Telegram, your Cloudflare account, and the server's private inbox while the draft waits | Off; you deploy the Worker |
| **BYOS (WebDAV / S3)** | Encrypted backups from your browser to your own storage | AES-256-GCM before upload; a plain backup cannot be sent; HTTPS only; credentials stay on this device | Your storage provider sees ciphertext only | Off; web app limited to allowed origins (see [BYOS](#your-own-storage-for-backups-byos)) |
| **LAN direct transfer (Beta)** | Device to device on the same network; a relay forwards only the encrypted handshake | One-time ECDH key and AES-256-GCM, SHA-256 checked on arrival | The two devices; the relay sees no plaintext and stores nothing | Only when you start a transfer; no account needed |

**Where content can be read outside your device, all of it listed above:** a Remote MCP projection, an inbox draft waiting to be collected, and the outside AI you approve call by call. Every "never" in this document is about one named path (locked notes, for example), not a promise about all paths.

## End-to-end encrypted sync (Beta)

Sync is optional and off until you turn it on. Encryption and decryption happen only on your device, with the browser's built-in WebCrypto; there is no home-made cryptography.

| | |
| --- | --- |
| **Record encryption** | AES-256-GCM, a fresh random 96-bit IV for every record. The associated data binds the user, collection, record id and key version, so the server cannot move or replay ciphertext. |
| **Vault Key** | A random 256-bit key made on the first device. Each collection gets its own subkey via HKDF-SHA-256. |
| **Sync passphrase** | PBKDF2-HMAC-SHA-256, 600,000 iterations, a random salt of at least 16 bytes; NFKC-normalised, at least 12 characters, strength-checked at creation. |
| **Recovery key** | A random 256-bit key shown once, turned into a second lock with HKDF-SHA-256. |
| **Locking the key** | The Vault Key is wrapped with AES-GCM under both locks; only the locked copies reach the server. There is no password verifier on the server to attack. |
| **On the device** | The Vault Key is a non-exportable key object; its raw bytes exist only while unlocking. Since 4 December 2026 the device also keeps one copy sealed under a non-exportable local AES-256-GCM key, so that it can be handed over by QR (see below); it is deleted on sign-out or when the device is removed. |
| **New devices** | Either the new device scans the pairing QR of an unlocked device and receives the Vault Key through it (Beta, below), or it unlocks the Vault Key itself with the passphrase or recovery key and waits for approval: an already approved device taps Approve, or shows a one-time pairing code (Beta) that the new device pastes. |
| **Compression (Beta)** | Since 3 December 2026, a record of 512 bytes or more is gzipped on the device (the browser's own `CompressionStream`, only when smaller) before AES-256-GCM. The compressed flag sits inside the encrypted, authenticated frame; decompression stops at the 4 MiB record limit; earlier records open with no migration. CRIME-style attacks do not apply: each record holds only your own data, sealed on your device, with its size padded into buckets. |
| **Large records (R2)** | Since 4 December 2026, a record over 16 KiB once encrypted is stored in a private Cloudflare R2 bucket (4 MiB at most) and the database keeps a small pointer. R2 sees only ciphertext, its size and its SHA-256. Uploads and reads need a verified sign-in, and the server picks the storage place from that account; an upload must match its own SHA-256. Reads check the SHA-256, then the AES-256-GCM tag; a mismatch stops the pull. If R2 is unavailable the record stays in the database. Each account also has a 50 MiB limit in private R2 by default (to prevent abuse); older blobs are removed in the background when a note is updated or the cloud copy is reset, and the server regularly clears expired deletion markers (tombstones). |
| **Sync order** | Since 4 December 2026, a device skips downloading its own just-pushed records only when the server's sequence range proves no other device wrote in between; a new device shows the latest 30 records first and fills in older history step by step. Only the server-visible sequence number is used; no ciphertext is read. |
| **Live wake-up** | Since 6 December 2026, after a device has actually pushed records it sends a realtime signal with two fields only: a random device code and a time. Other unlocked devices then run their usual encrypted pull and show the change within about 1–2 seconds. The signal carries no content, e-mail or account id. The channel name is derived from the Vault Key with HKDF-SHA-256 (128 bits), so the server sees an opaque name that maps to no account. A device ignores its own signals, the sender is throttled (at least 2 seconds apart) and nothing is pulled while you are typing or have unsaved edits; the timed sync stays as a fallback. |
| **Optional items** | Bookmark rules, saved views and RSS sources each have their own switch, off by default. Only the rules, views and subscriptions themselves are synced, encrypted like every other record; cached articles and keys are not. Custom tags you create (including ones no note uses yet) sync together with tag pins, encrypted like every other record. Deleting a tag only removes it from unlocked notes; locked notes are left untouched and no note is ever deleted. |
| **Database access** | Every table has row-level security enabled and forced; rows are readable only by their own account and every write goes through a function that checks the caller. Audited on a real PostgreSQL in December 2026. Since 4 December 2026 each device is bound to the sign-in that created it, so a revoked device that is still signed in cannot act as another approved device on the account. |
| **Pairing codes (Beta)** | 8 characters, shown with a plain white QR. The server keeps only a SHA-256 hash bound to the account (one live code per account), expires it after 5 minutes, deletes it on the first correct use and voids it after 5 wrong tries. In the QR link the code sits after `#`, so it never reaches a server log. The 8 characters carry no key. |
| **QR key transfer (Beta)** | Since 4 December 2026. The showing device makes a one-time 256-bit key that is written only after `#` in the QR link (`#pair=<code>&k=<key>`), so browsers never send it; the new device removes it from the address bar at once and keeps it in that tab for 5 minutes. The Vault Key is sealed with AES-256-GCM under a key derived from it with HKDF-SHA-256 (random 96-bit IV, associated data bound to the account and the code's hash) and stored with the pairing code: same 5-minute expiry, deleted on redemption, void after 5 wrong tries. The server sees only the code's hash and that ciphertext; without the one-time key it can neither open it nor forge a replacement that passes GCM authentication. A typed code never receives the key, and any failure falls back to the sync passphrase. |
| **Built-in workflows** | Signed with the production key, public fingerprint `608E·5E8C` (since 4 December 2026; the test key is no longer used). Checked like an imported pack: signature, every item's hash, steps from the device's own table, permissions worked out on the device; another signer is left out. The fingerprint ships with the app, so it proves integrity, not protection against someone who can change the app itself. |

**What the server can see (metadata):** your sign-in identity and plan, opaque collection labels (not names), record sizes padded into buckets, one-way record ids, random device ids and sync timestamps. Device names are encrypted before upload. The server never sees the content of synced records. The one exception is the Remote MCP endpoint below, and only while you keep it on.

**LAN direct transfer (Beta)** needs no account. Two devices on the same network find each other with a one-time 6-digit code (valid 5 minutes) or its QR code. A relay forwards only the encrypted handshake: the code is stretched with PBKDF2-SHA-256 (150,000 iterations) and HKDF derives an opaque channel name and a separate AES-256-GCM key, so the relay sees no plaintext, and it stores nothing. The file itself makes a one-time key per connection with ECDH, is sealed with AES-256-GCM, checked with a SHA-256 hash on arrival and goes only over the local network, never through a server, and never touches the sync key. A manual exchange of connection codes works with no internet and no relay at all.

## Remote MCP endpoint (off by default)

An endpoint for your own AI tools (Claude Code, Claude Desktop / Cursor, the OpenAI Responses API). It is off until you turn it on.

| | |
| --- | --- |
| **Token** | A scoped Bearer token made in your browser and shown once; the server keeps only its SHA-256. Three scopes (read notes, read bookmarks, write to the inbox) are checked at the endpoint and again in the database. Up to 10 live tokens per account, each revocable at any time. Lifetime of 7, 30 or 90 days, or permanent (default 90 days), and a limit of 60 requests a minute per token; see the [threat model](#remote-mcp-threat-model--token-lifecycle). |
| **Tools** | Four only: `search_notes`, `get_note`, `search_bookmarks` and `create_inbox_note`. No tool edits or deletes existing content. |
| **Inbox drafts** | `create_inbox_note` writes only a draft to a server-side inbox (up to 200 waiting drafts, 20,000 characters each; a draft nobody collects expires and is cleaned up after 30 days). A draft becomes a note (tagged `inbox`) only when your unlocked browser collects it, and then enters end-to-end encrypted sync. |
| **Write-only tokens** | A token with only the inbox scope lists only `create_inbox_note` and can read nothing. A plaintext projection of notes or bookmarks exists on the server only while a token with the matching read scope exists. |
| **Locked notes** | Always left out, titles included. |
| **Off or revoked** | Turning the endpoint off revokes every token and deletes the projection in one transaction; revoking the last token deletes it too. Drafts not yet collected stay in the inbox unless you choose to clear them when you revoke (see below). The endpoint keeps no log of request content; each token records only a `last_used_at` time. |
| **Not supported** | OAuth web connectors. |

**Trade-off, stated plainly.** The tools need something the server can read. While the endpoint is on, the projection they read, your unlocked notes included, is stored on the server in plaintext, outside end-to-end encryption. Anyone holding the token can read it through the four tools. Keep it off if you do not use it.

Step-by-step set-up, written so an AI agent can follow it: [docs/setup/remote-mcp.md](docs/setup/remote-mcp.md).

## Remote MCP Threat Model & Token Lifecycle

**The trade-off behind it.** The tools can only read what the server can read, so the endpoint keeps a plaintext projection of your unlocked notes and bookmarks. The design answer is to keep the token safe, keep the projection to what the scopes need, and make everything end.

| Threat | What could happen | What limits it |
| --- | --- | --- |
| **A token leaks** (pasted into a chat, a log or a shared config) | Whoever holds it reads the projection within its scopes until it expires or you revoke it | Shown once; the server stores only its SHA-256; three scopes checked at the endpoint and in the database; a lifetime; revocation of each token on its own; at most 10 live tokens |
| **Server-side access to the projection** | Unlocked notes and bookmarks are readable there in plaintext while the projection exists | It exists only while a token with the matching read scope exists; locked notes are never in it; it is deleted when the endpoint is turned off or the last such token is revoked; no log of request content is kept |
| **A note holds instructions an agent follows** (prompt injection) | An agent could be steered by text inside a note it reads | No tool edits or deletes existing content; the only write is `create_inbox_note`, which makes a draft that does nothing until your unlocked browser collects it. This does not control what the agent's other tools do |
| **The inbox is flooded** | Many or very large drafts pile up | At most 200 waiting drafts, 20,000 characters each, 60 requests a minute per token, 30-day expiry |
| **A token is forgotten** | It keeps working | Default lifetime 90 days; the token list shows `last_used_at` so an unused one stands out; a permanent token is the one that never ends on its own |

**Token lifecycle**

| Stage | What happens |
| --- | --- |
| **Create** | Made in your browser and shown once. You choose its scopes, an optional agent label and a lifetime: 7, 30 or 90 days, or permanent. The default is 90 days. |
| **Use** | The scope is checked at the endpoint and again in the database. Each token is limited to 60 requests a minute; the limit takes effect with the database migration that adds it, so a deployment that has not applied it yet has no per-token limit. Each use updates the token's `last_used_at`; request content is not logged. |
| **Expire** | When its lifetime ends the token is no longer accepted. A permanent token never expires; revoke it yourself. |
| **Revoke** | Any token can be revoked on its own at any time. Revoking the last read-scope token deletes the projection. Turning the endpoint off revokes every token and deletes the projection in one transaction. |

**The projection and the inbox draft are two different things with two different lifecycles.** Clearing one does not clear the other.

| | Projection (plaintext copy of notes or bookmarks) | Inbox draft (written by `create_inbox_note`) |
| --- | --- | --- |
| **Made by** | Having a token with a read scope | A token or a bridge with the inbox scope |
| **Size** | Only what the token's scopes cover; locked notes never | Up to 200 waiting drafts, 20,000 characters each |
| **Ends when** | The last read-scope token is revoked, or the endpoint is turned off: deleted at once | Your unlocked browser collects it (it becomes a note tagged `inbox` and enters end-to-end encrypted sync), or it expires and is cleaned up after 30 days |
| **When you revoke** | Cleared (see the row above) | Not cleared by default: when you revoke, you are offered to clear the uncollected drafts as well; otherwise they wait for collection or the 30-day expiry |

## LINE and Telegram inbox bridges (self-hosted)

You can forward text and links from LINE or Telegram into your Toolowner inbox through a small, zero-dependency Cloudflare Worker that **you deploy on your own Cloudflare account**. Neither the web app nor the extension contains it. Guides: [docs/setup/line-worker.md](docs/setup/line-worker.md) · [docs/setup/telegram-worker.md](docs/setup/telegram-worker.md).

| | |
| --- | --- |
| **Write-only** | The Worker calls only `create_inbox_note`, with a token that has only the inbox scope: it can read no note and cannot change or delete one. A draft becomes a note only when your unlocked browser collects it. |
| **Every request checked first** | LINE: `X-Line-Signature` is checked with HMAC-SHA256 in constant time. Telegram: the `X-Telegram-Bot-Api-Secret-Token` header is compared in constant time. A mismatch gets 401 and the body is never parsed. |
| **Allow-list only** | Only allow-listed one-to-one chats are served. Groups, strangers and an empty allow-list are met with silence. |
| **Stores nothing** | No database, key-value store or queue; logs stay off. Secrets live only in Wrangler secrets, never in a file. |

**Not end-to-end encrypted.** Messages pass through LINE or Telegram and your Cloudflare account, and a draft waits in plain text in the server's private inbox until your browser collects it. Write anything confidential directly in Toolowner.

## Chat: local answers first, your own AI only when you allow it

| | |
| --- | --- |
| **Free-lane race** | A sentence the router cannot place is first looked up on the device: your unlocked notes, unlocked bookmarks, `/` commands and the built-in tools are searched at the same time (BM25F in the browser; no vector store, no embedding model). Only a confident hit answers, marked as about 0 tokens. Questions about things that change (today, latest, price, weather, news…) are never answered from older knowledge. When a model is used after all, it receives at most the title, a summary of up to 50 characters and the id of 3 items, never the body. Locked notes and bookmarks are not indexed. |
| **Route memory** | When you actually use a hit (open the note, run the command, open the tool), the winning route is remembered on this device so the next similar question goes straight there. What is kept is a hash of the sentence's words, never the sentence; up to 200 entries; cloud answers are never remembered. |
| **Knowledge half-life** | Personal notes, `/` commands and tools fade with a 180-day half-life; bookmarks and notes tagged or sourced as specs, docs or web pages with 14 days; questions about things that change with 0 (never cached). A note's Valid Until date ends it sooner. This only changes ranking; nothing is deleted. |
| **Cloud BYO replies (off by default)** | Settings › AI has a switch to let your own cloud AI answer in chat. It is off until you turn it on, and even then only sentences that nothing on the device can answer reach it. Every call takes the same path as any outside-AI call: placeholders, then the approval card (which also shows the earlier turns sent with it: 0, 2, 4 or 6, default 2), then the ledger. Declining sends nothing; Stop ends a streaming reply. Chat memory lives only in page memory. Locked notes never reach the AI context. |
| **Custom endpoint** | On the web app you can add your own OpenAI-compatible endpoint (address, model and key). It must use HTTPS, or plain HTTP only to this computer or a local or private network, so a key never crosses the internet unencrypted. Addresses with credentials, a query or a fragment are refused. The web app's Content-Security-Policy stays a strict, exact-origin allow-list with no wildcard: an address not on it is blocked by the browser before anything is sent. The key stays in this device's key vault and is never synced; requests go straight from your browser to your address, through no Toolowner server. The extension does not offer it. |
| **`/` commands** | A chat reply can be saved as a `/command`, kept as an ordinary note. Listing, running and name checks all pass one parser that returns nothing for a locked note. `[0T]` commands run on the device with no AI call; `[AI]` commands and repair requests are masked and approved as usual, and a repaired version is written back only when you tap it, with the old text kept in the note's history. |
| **Branch and ⚡ challenge** | "Branch from here" copies the conversation on the device and leaves the original untouched. ⚡ Challenge (also `/counter`, `/反方`) and Think-First call AI only when you press them, through the same approval path. "You wrote this in My Note" suggestions are matched on the device, 0 tokens, with locked notes excluded. |
| **Conversation compaction** | Past 30 messages or about 8,000 tokens, earlier messages fold in place into one digest (tap to expand). The digest is rule-based (stated decisions, `/` commands used, item ids), uses no model, is rebuilt in page memory and is never stored or synced. Locked notes, sentences naming them and replies citing them are left out. With a digest, a cloud reply receives the digest plus the latest full turn, as shown on the approval card. |
| **Studio drafts** | A reply that is an HTML page, code, mostly links or a structured draft can be opened in Studio. There is one draft, kept in page memory only. HTML is shown as an inert preview (scripts removed, an empty sandbox, `default-src 'none'`); "Back to Chat" only fills the chat box and sends nothing. |
| **Voice auto-stop** | The microphone opens only when you press it. Web Audio measures loudness every 100 ms; nothing is recorded, stored or sent, and the stream is closed at the end. After you stop speaking for 1.5 seconds, the text takes the same route as typed text (local first). Stopping by hand never sends anything. There is no audio model. |

**Packs for outside agents.** A task blueprint in My Note can be packed as a Prompt Pack, `SKILL.md` or a Remote MCP task card. Packing uses fixed templates and calls no model; locked notes are refused at one gate; shield lines, keys, e-mails, local paths and invisible characters are removed first, and you see the full text before export. Nothing is sent for you.

**xAI (Grok), if you choose it.** The web app's connection policy gains exactly one origin for it, `https://api.x.ai`. The key stays in this device's key vault, and every call is still masked and approved.

## Bookmark covers and the personal link card

- **Cover thumbnails:** WebP images in this device's IndexedDB, shown through `blob:` URLs. Browsing the list requests no image from any site. Covers and icons are fetched only when you save a bookmark or press Fetch again, through Toolowner's own fetch proxy: HTTPS on every hop, private and cloud-metadata addresses blocked, only checked image headers (SVG always refused), 2 MiB at most, no cookie or referrer.
- **Personal link card:** made on your device in Studio. Photos are redrawn locally at 256 px (SVG refused). The single `index.html` contains no script and carries `default-src 'none'`. The optional self-host pack uses fixed, hand-written templates that the app never runs; its click log keeps only a time and a link slug, with no IP address and no cookie, and its stats page needs a password.

## Your own storage for backups (BYOS)

Settings › Backup & restore can upload backups to WebDAV or to an S3-compatible bucket. S3 requests are signed in the browser with Web Crypto (SigV4).

- Only AES-256-GCM encrypted backups are uploaded; a plain backup cannot be sent.
- HTTPS only; `http://` endpoints are refused.
- Storage credentials stay on this device: they are not synced and not uploaded.
- **Limit on the web app.** By default the web app's Content-Security-Policy allows no direct connection to an outside host: only its own origin, plus at most 10 public `https` origins that are listed at build time in `NEXT_PUBLIC_BYOS_ORIGINS`. A storage endpoint not on that list is blocked by the browser before anything is sent. Use through the extension or with designated endpoints is for later.
- **Two separate quotas.** The 50 MiB per-account limit is for the sync space (large encrypted records in private R2, images in notes included). Pro encrypted note attachments have their own quota of 1 GB (10 MiB per file, no video). Neither draws on the other.

## Images in notes

Images pasted, dropped or inserted into My Note, and images from Google Keep imports, are scaled on the device to at most 1600 px on the long side and re-encoded as WebP. SVG is refused. Images are kept in this device's IndexedDB, each identical image once. With sync on they are encrypted on the device and stored as ciphertext through private R2, under the same checks and per-account limit as other large records.

## Web app security headers

Every response from https://app.toolowner.com carries a Content-Security-Policy (`default-src 'none'`, `frame-ancestors 'none'`, no wildcard sources), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Robots-Tag: noindex, nofollow` (the app stays out of search results), and since 3 December 2026:

- `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- `Permissions-Policy: camera=(), microphone=(self), geolocation=(), payment=(), usb=(), serial=(), hid=(), midi=(), display-capture=(), browsing-topics=()`: the microphone is kept for voice input; photographing a pairing code uses the system's photo picker, not the camera permission.

**Visual editor preview.** Pages are previewed in a sandboxed frame with no origin, under a policy that allows only the editor's own script. Since 3 December 2026 that policy is always placed before any page markup, so a script put before `<head>` (or with `<head>` hidden in a comment or attribute) no longer runs. Exported pages are unchanged.

**Persistent local storage.** The web app asks the browser once to keep its data persistent (`navigator.storage.persist()`). It is a request: the browser may decline, and clearing site data still deletes local data.

## Before anything goes to an outside AI

Outside AI is used only with your own API key (BYOK) and only after you approve the call on the approval card. Since 25 November 2026:

- **Reversible placeholders.** Keys and tokens, My Note shield lines (`!! …`), e-mails, paths on your computer and, with masking on, phone numbers are replaced with `{{SECRET_1}}`, `{{EMAIL_1}}`, `{{PATH_1}}`, `{{PHONE_1}}` and so on, in the sentence and in every field. The approval card shows exactly what is sent. The answer is put back on your device; a placeholder the model dropped or invented is left as it is. The table of originals lives in memory for that one call and is then cleared; it is never written to storage, a log, a trace or sync.
- **Risk tiers.** Every action is graded again each time from its own definition: Tier 0 reads, Tier 1 writes on this device (path arguments may not contain `..`, an absolute path, `~`, a drive letter, a URL scheme or NUL, URL-encoded forms included), Tier 2 sends, deletes or calls a provider and always waits for your confirmation. A caller or a model cannot lower a tier.
- **Bounded output check.** An answer that does not match the expected shape is asked for once more at most, then shown as unverified and not applied.
- **Backup routes that rest.** A route that answers 429, a server error or nothing in time rests (60 s or Retry-After; 30 s doubling up to 5 minutes) and later calls start with one that is not resting. Only the order of routes you approved changes.
- **Guard log.** Settings › Privacy keeps the last 50 outside-AI calls on this device: trace id, time, route, how many items were masked, tier and check result. There is no field that can hold text. It is not synced or exported.

## Private lines (`!!`) and inline secrets (`{{secret:}}`)

Two markers you write yourself: a My Note line that starts with `!!` (a shield line) and an inline `{{secret:…}}` value. Since 19 December 2026:

| | |
| --- | --- |
| **Search** | Both are removed before anything is indexed for <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd> (*All* and *Saved* alike), in notes and in chat. They cannot be matched and never appear in a result's title or excerpt. A note or message made only of such content is not indexed at all. |
| **Chat** | Chat content is filtered the same way before it is indexed, so these lines are not found by a search or shown in a result. Before an approved outside-AI call, shield lines are also replaced by placeholders (see above). |
| **Packs for outside agents** | In a task-blueprint pack, `!!` lines and `{{secret:…}}` values are hidden first, then keys, e-mails, paths and invisible characters are removed. You see the full text before export. |
| **Locked notes** | Unchanged: always left out of AI context and packs; *Saved* search matches their title only and shows no excerpt, link or tags. |

A `{{secret:…}}` you write is not the same thing as the `{{SECRET_1}}` placeholders made automatically before an outside-AI call.

**Boundary, stated plainly.** A `!!` line is a cover on the screen, not encryption: its text stays in the note like any other line. To encrypt a whole note, lock it with a password. The markers are recognised by rule (the `!!` prefix and the `{{secret:…}}` syntax); a secret written any other way is not recognised.

## AI context version history

What you attach to a chat as context keeps up to 20 versions per target on this device, with a content hash checked when read back (a tampered version is dropped). Restoring first keeps what is on screen as a version. The history is never synced, and it is stored like your Library: encrypted with your master password when one is set, and unreadable while locked.

## Companion CLI

`toolowner` (v1 spec) runs the app's own My Note, link-card and masking functions on a computer. It makes no network request and reads no sign-in session, API key or cloud setting. `guard scan` prints only placeholders and counts, never the originals, and an error never repeats its input. Every file it writes (`--out`) must stay inside the chosen root folder (`..`, outside paths and symbolic links are refused with exit code 2); what was there is backed up first and a receipt id lets `toolowner undo` put it back. See [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md).

## Verify it yourself with the Network panel

Open your browser's developer tools (F12, or ⌥⌘I on a Mac), go to the **Network** tab and clear the list.

1. **Local tools send nothing.** Compress a photo, pack a ZIP or format some JSON. No new request should appear (at most a GET for one of the site's own files, such as a script or dictionary, with no request payload).
2. **Search for what you typed.** Type a unique marker such as `TOOLOWNER-CHECK-7F3A` into a local tool and run it, then search the Network panel (Ctrl+F / ⌘F). Expect 0 results in any URL, header, payload or response. The only exception is a call you approved to an outside AI you set up yourself.
3. **It works offline.** Use a tool once, set the throttling menu to **Offline** and repeat. If it still completes, it cannot be sending your content anywhere.
4. **Synced content is ciphertext.** With sync on, open a sync request and look at Payload and Response: you see unreadable data, and the marker from step 2 still finds 0 results.
5. **No trackers.** Reload the page with the Network panel open and check the domains: there are no analytics, advertising or tracking hosts.

## Known limits, stated plainly

- If a sign-in session is stolen, an attacker can fetch the locked Vault Key and guess your sync passphrase offline. PBKDF2 at 600,000 iterations and a strong passphrase are the barrier, so please use a long, unique one.
- The metadata listed above is visible to the server.
- "Start over", for when every old device is lost, needs only a signed-in session, so a stolen session could delete the cloud copy of your sync data (never the notes on any device). A cancellable delay is not built yet.
- Recovery-key takeover is rate-limited: five wrong tries in a row lock it for an hour, and every try is logged.
- Key rotation is not implemented yet.
- While the Remote MCP endpoint is on, the projection it reads, your unlocked notes included, is stored on the server in plaintext, and anyone holding the token can read it. Turning it off or revoking the token clears it; locked notes are never in it.
- Bring-your-own storage works only with endpoints the web app's Content-Security-Policy allows: by default none, only the app's own origin and up to 10 public `https` origins set at build time.
- Private R2 has a 50 MiB limit per account by default for the sync space. Pro encrypted note attachments have a separate 1 GB quota.
- Revoking a device does not rotate keys: a revoked device keeps what it already downloaded and the Vault Key; the server can only stop it from getting new ciphertext. A device revoked before the 4 December 2026 hardening that has not connected since is not yet covered by the sign-in binding.
- QR key transfer needs a local copy of the Vault Key on each unlocked device (sealed under a non-exportable key). A malicious script running in an unlocked page, which could already read the synced data there, could now also carry the raw key away. The copy is made at every unlock, whether or not you pair by QR; a device last unlocked before 4 December 2026 has none and shows the older QR until it is unlocked again.
- The 6-digit LAN code has a million combinations. Someone watching the relay could try them offline to find the channel; PBKDF2 and the 5-minute life slow this but do not rule it out, and a correct guess in time could in theory impersonate one end. The manual exchange avoids the relay entirely. Guest networks or AP isolation may block direct transfer.
- Masking before outside AI is rule-based. A secret in a shape the rules do not know (a password written out in words, for example) is not found. The placeholders keep known shapes from leaving; they do not prove that nothing sensitive leaves.
- Private-line filtering (`!!` and `{{secret:…}}`) is rule-based, and a `!!` line is only covered on screen: its text stays in the note. A secret written in any other form is not recognised.
- Live wake-up lets the server see that some device code pushed on an opaque channel at some time, never the content. It is live only while both devices are open and unlocked; otherwise the timed sync catches up.
- The LINE and Telegram bridges are not end-to-end encrypted, and their safety also depends on your Cloudflare account. The Worker keeps no state and so does not de-duplicate; keep LINE's webhook redelivery off.
- A custom endpoint over plain HTTP on a local or private network is not encrypted on that network; use it only on a network you trust. Endpoints work only once they are on the web app's connection allow-list.
- The conversation digest uses keyword rules: it can miss a decision that was never stated outright, or pick up a quoted sentence. Expand it to see every original message.
- "✓ Update /name" appears only under free-text model replies.
- When you save a bookmark or fetch its cover again, the target site sees one request from Cloudflare (not your IP). The fetch endpoint's rate limit is best effort.
- The Remote MCP projection can lag a few seconds. The per-token limit of 60 requests a minute takes effect with the database migration that adds it; before it is applied there is no per-token limit.
- A permanent Remote MCP token stays valid until you revoke it, and revoking a token does not clear uncollected inbox drafts unless you choose that.
- The guard log and the AI context version history live only on this device: clearing site data or changing devices removes them.
- A compressed sync record can be read only by devices updated to the 3 December 2026 build or later; older builds skip it (no misreading, no damage) until they are updated.
- Persistent storage is a request the browser may decline.
- No independent third-party manual security audit has been commissioned, so there is no audit report to link. The automated checks listed at the top are not a substitute for one.
- A compromised device or browser is out of scope: local data can be read in that case too.

---

# 安全政策（繁體中文）

Toolowner 不公開原始碼，所以這份文件直接說清楚產品怎麼處理你的資料，以及你不必讀程式碼、也能自己檢查的方法。內容整理自[安全與隱私白皮書](https://toolowner.com/security)（**v2.0 · 2026-12-21**，2026 年 12 月的 Web 版實作）。如果你觀察到的與這裡寫的不同，那就是我們該修的問題。

> [!IMPORTANT]
> **Toolowner 是閉源的專有軟體，且尚未委託獨立第三方進行人工安全稽核。** 本文件的任何內容都不是外部稽核的結果。它背後是下列自動化檢查，以及你自己用瀏覽器檢查行為的能力；這兩者不等於外部稽核，請據此評估。

**目前實際採用的自動化檢查**

| 檢查 | 執行方式 |
| --- | --- |
| 型別檢查（`typecheck`） | 在 CI 執行 |
| Lint ratchet（`lint:ratchet`） | 自動化檢查 |
| SkillSpector 掃描 Agent 技能（`skill-scan`） | 自動化檢查 |
| 名稱為 `security-*` 的單元測試，以及資料列層級安全（RLS）稽核測試 | 自動化測試 |
| `npm audit` | 定期手動執行，未自動化 |
| CodeQL 與 Dependabot | **CI 尚未啟用** |

這些檢查能抓出錯誤，不能證明沒有錯誤。想不靠這份文件、自己確認 App 怎麼處理你的資料，請照著[用 Network 面板自己驗證](#用-network-面板自己驗證)做。

**v2.0（2026-12-21）變更摘要**

- 開頭明確說明 Toolowner 為閉源軟體、沒有獨立第三方人工稽核，並列出實際採用的自動化檢查。
- 新增[資料流向與隱私矩陣](#資料流向與隱私矩陣data-flow--privacy-matrix)。
- 新增 [Remote MCP 威脅模型與 Token 生命週期](#remote-mcp-威脅模型與-token-生命週期)：Token 有效期限、每個 Token 的限流、`last_used_at`，以及投影與收件匣草稿各自獨立的生命週期。
- 自備雲端空間：說明網頁版的連線限制，並釐清 50 MiB 同步空間與 Pro 1 GB 附件配額是兩個獨立配額。
- 已知限制同步更新；「沒有每個 Token 的請求速率限制」一句已改寫。

## 回報安全漏洞

**請不要為安全性問題開公開 Issue。**

請使用 GitHub 的私密漏洞回報：打開本倉庫的 **[Security](../../security)** 分頁，選擇 **Report a vulnerability**。只有維護者看得到你的回報。

請附上你發現的問題、重現方式（瀏覽器、裝置、步驟），以及攻擊者可能做到的事。**絕對不要附上真實的復原金鑰、同步密碼、API 金鑰或私人筆記內容**，不論是你的還是別人的；請用測試帳號與假資料。

我們會在該則 advisory 中回覆、在修復期間持續更新，並在公開時列名致謝（若你不希望具名也可以）。公開揭露前，請給我們合理的修復時間。

範圍：網頁版 https://app.toolowner.com、官網 https://toolowner.com、伴侶 CLI（npm 上的 `toolowner`），以及它們使用的同步服務。不在範圍內：需要裝置或瀏覽器已遭入侵才成立的問題、社交工程、大量請求造成的阻斷服務，以及沒有實際影響的標頭缺漏。

## 留在你裝置上的資料

預設情況下，你建立的一切（筆記、待辦、已存的技能、工具結果）都只存在這台裝置的瀏覽器。本機工具（壓縮、轉檔、合併 PDF 與 Excel、OCR、個資遮罩、Reader 排版等）都在瀏覽器裡處理，不會把內容送到任何地方。

只有你自己設定外部 AI 服務商（BYO API）時才會用到外部 AI，而且每一次呼叫都會先顯示要送出的內容，等你核准。上鎖筆記永遠不在送出的內容裡，已知格式的機密會先換成佔位符（這是規則式的，請見[已知限制](#已知限制直接說明)）。

**沒有廣告，沒有追蹤。** Toolowner 不放廣告，也沒有任何第三方分析或追蹤程式。下方的功能守同一條線：瀏覽收藏時不向任何網站請求圖片、語音輸入只量音量不錄音、Chat 的路徑記憶只存雜湊不存原句、自架的連結名片不記 IP、不設 Cookie。

**清空本機工作區**要先輸入確認字（或你的密碼），再用原生的滑動確認：滑到 95 % 以上才執行、不到就彈回、點擊最右端無效，鍵盤與螢幕閱讀器都能操作。

## 資料流向與隱私矩陣（Data Flow & Privacy Matrix）

你的內容去哪裡、路上怎麼保護、誰讀得到。請照字面讀「加密」那一欄：寫「不是端對端加密」就是不是。

| 路徑 | 內容去向 | 加密 | 誰讀得到 | 預設 |
| --- | --- | --- | --- | --- |
| **本機工具** | 在這個瀏覽器處理，不送出任何東西 | 不需要：沒有傳輸 | 能使用這台裝置與瀏覽器的人 | 一律在本機；離線可用 |
| **本機筆記（My Note）** | 存在這台裝置的瀏覽器 | 用密碼鎖上的筆記以 AES-256-GCM 封存；`!!` 防窺行只是畫面遮蓋，不是加密 | 能使用這台裝置與瀏覽器的人；上鎖筆記要有密碼才讀得到 | 只在本機 |
| **E2EE 同步（Beta）** | 密文送到 Toolowner 的同步服務（資料庫；超過 16 KiB 的紀錄放私有 R2） | 端對端：在你的裝置上以 AES-256-GCM 封存後才上傳 | 伺服器只看得到[中繼資料](#端對端加密同步beta)，看不到內容 | 你開啟前都是關閉 |
| **BYOK AI** | 核准卡核准後，由你的瀏覽器送到你設定的服務商；已知格式的機密先換成佔位符。自訂端點不經任何 Toolowner 伺服器 | 佔位符（規則式），再走 HTTPS；純 HTTP 只限這台電腦或內網。**不是端對端加密** | 你選的服務商看得到核准卡上顯示的內容；上鎖筆記永遠不在其中 | 關閉 |
| **Remote MCP** | 在 Token 權限範圍內，未上鎖的筆記或收藏以投影複製到伺服器，你的 AI 工具透過四個工具讀取 | **不是端對端加密：** 有讀取權限的 Token 存在期間，投影以明文存放 | 持有讀取權限 Token 的人；伺服器端讀得到；上鎖筆記永遠不在其中 | 關閉 |
| **Telegram / LINE 橋接** | 訊息經 LINE 或 Telegram，再經你自己 Cloudflare 帳號的 Worker，用唯寫收件匣 Token 寫成草稿 | **不是端對端加密：** 草稿以明文等到你已解鎖的瀏覽器收進來，之後才進入同步 | LINE 或 Telegram、你的 Cloudflare 帳號，以及草稿等待期間伺服器的私有收件匣 | 關閉；Worker 由你自己部署 |
| **BYOS（WebDAV / S3）** | 加密備份從你的瀏覽器送到你自己的儲存空間 | 上傳前 AES-256-GCM；未加密備份無法送出；只走 HTTPS；憑證只留在這台裝置 | 你的儲存空間供應商只看得到密文 | 關閉；網頁版只能連允許的來源（見 [BYOS](#自備雲端空間存放備份byos)） |
| **區域網路直傳（Beta）** | 同一網段的裝置之間直傳；中繼只轉發加密過的握手 | 一次性 ECDH 金鑰與 AES-256-GCM，收到後驗證 SHA-256 | 兩台裝置；中繼看不到明文，也不保存任何東西 | 只在你發起傳輸時；不需要帳號 |

**內容會在你的裝置之外被讀到的地方，全都列在上面：** Remote MCP 的投影、等待被收進來的收件匣草稿，以及你逐次核准的外部 AI。本文件裡每一個「永遠不」，指的都是某一條具體的路徑（例如上鎖筆記），不是對所有路徑的承諾。

## 端對端加密同步（Beta）

同步是選用的，預設關閉。加密與解密只發生在你的裝置上，由瀏覽器內建的 WebCrypto 執行，沒有自製的密碼學。

| | |
| --- | --- |
| **記錄加密** | AES-256-GCM，每筆記錄使用全新的隨機 96-bit IV。附帶資料綁定使用者、類別、記錄 ID 與金鑰版本，伺服器無法搬移或重放密文。 |
| **保險庫金鑰** | 第一台裝置產生的隨機 256-bit 金鑰；每個類別再以 HKDF-SHA-256 衍生子金鑰。 |
| **同步密碼** | PBKDF2-HMAC-SHA-256、600,000 次迭代、至少 16 bytes 的隨機鹽；先做 NFKC 正規化，建立時至少 12 個字元並檢查強度。 |
| **復原金鑰** | 只顯示一次的隨機 256-bit 金鑰，以 HKDF-SHA-256 轉成第二把鎖。 |
| **上鎖金鑰** | 保險庫金鑰以 AES-GCM 分別用兩把鎖上鎖，伺服器只收到上鎖的版本；伺服器上沒有可供攻擊的密碼驗證值。 |
| **裝置上** | 保險庫金鑰是不可匯出的金鑰物件，原始位元組只在解鎖的瞬間存在。自 2026 年 12 月 4 日起，裝置另以一把不可匯出的本機 AES-256-GCM 金鑰把它封存一份在本機，供 QR 交付使用（見下方）；登出或裝置被移除時刪除。 |
| **新裝置** | 兩條路：新裝置掃描已解鎖裝置的配對 QR，經由它拿到保險庫金鑰（Beta，見下方）；或用同步密碼、復原金鑰自己解開保險庫金鑰，再等待核准：由一台已核准的裝置按下「核准」，或顯示一次性配對碼（Beta）讓新裝置貼上。 |
| **壓縮（Beta）** | 自 2026 年 12 月 3 日起，512 位元組以上的紀錄在裝置上先以 gzip 壓縮（瀏覽器內建的 `CompressionStream`，變小才用）再以 AES-256-GCM 加密。「已壓縮」標記在加密與驗證範圍內；解壓超過單筆上限 4 MiB 即中止；先前的紀錄免遷移。CRIME 類攻擊不適用：每筆紀錄只有你自己的資料、在你的裝置上封存，大小另外補齊到級距。 |
| **大型紀錄（R2）** | 自 2026 年 12 月 4 日起，加密後超過 16 KiB 的紀錄存到私有的 Cloudflare R2 儲存桶（上限 4 MiB），資料庫只留一個小指標。R2 只看到密文、它的大小與 SHA-256。上傳與讀取都需要經過驗證的登入，伺服器依該帳號決定存放位置；上傳內容必須與它的 SHA-256 相符。讀回時先驗 SHA-256，再驗 AES-256-GCM 標籤，不符就停止拉取。R2 不可用時紀錄照舊存在資料庫。每個帳號在私有 R2 另有 預設上限 50 MiB（防止濫用）；筆記更新或重置雲端副本時，舊 blob 在背景清掉，伺服器也會定期清理過期的刪除標記（tombstone）。 |
| **同步順序** | 自 2026 年 12 月 4 日起，只有在伺服器回報的序號區間證明這段期間沒有別台寫入時，裝置才略過下載自己剛推送的紀錄；新裝置先顯示最近 30 筆，再分段補齊較舊的歷史。只用伺服器本來就看得到的序號，不讀密文。 |
| **即時喚醒** | 自 2026 年 12 月 6 日起，一台裝置確實推送紀錄後，會在即時頻道送出只有兩個欄位的訊號：隨機的裝置代號與時間。其他已解鎖的裝置收到後照舊執行一次加密的增量拉取，約 1–2 秒內出現。訊號不含任何內容、Email 或帳號 ID。頻道名稱以 HKDF-SHA-256 從保險庫金鑰衍生（128 位元），伺服器只看到對應不到帳號的不透明名稱。自己送出的訊號一律忽略、送出端至少相隔 2 秒、正在輸入或有未儲存的編輯時不拉取；原本的定時同步保留作為後備。 |
| **選擇性項目** | 書籤規則、自訂視圖與 RSS 來源各有獨立開關，預設關閉。只同步規則、視圖與訂閱來源本身，和其他紀錄一樣加密；文章快取與金鑰不同步。你建立的自訂標籤（包含還沒有筆記使用的）跟著標籤置頂一起同步，同樣加密。刪除標籤只會從未上鎖的筆記移除它；上鎖筆記原封不動，也永遠不會刪除任何筆記。 |
| **資料庫存取** | 每張資料表都開啟並強制 RLS，只能讀自己帳號的列，寫入一律經過檢查呼叫者的函式；2026 年 12 月在真實 PostgreSQL 上完成稽核。自 2026 年 12 月 4 日起，每台裝置與建立它的登入綁在一起，被撤銷但仍登入的裝置不能再冒用同帳號的其他已核准裝置。 |
| **配對碼（Beta）** | 8 碼，搭配純白 QR 顯示。伺服器只存綁定帳號的 SHA-256 雜湊（每個帳號同時只有一組），5 分鐘到期、正確使用一次即刪除、錯 5 次作廢。QR 連結中的碼放在 `#` 之後，不會進入伺服器紀錄。8 碼本身不含任何金鑰。 |
| **QR 交付金鑰（Beta）** | 自 2026 年 12 月 4 日起。顯示配對碼的裝置產生一把 256-bit 一次性金鑰，只寫在 QR 連結的 `#` 之後（`#pair=<碼>&k=<金鑰>`），瀏覽器不會送出；新裝置讀到後立刻從網址列移除，只暫存在該分頁 5 分鐘。保險庫金鑰以它經 HKDF-SHA-256 衍生的金鑰、用 AES-256-GCM 加密（隨機 96-bit IV，附帶資料綁定帳號與配對碼雜湊），跟著配對碼存放：同樣 5 分鐘到期、兌換即刪除、錯 5 次作廢。伺服器只看得到配對碼雜湊與這份密文；沒有一次性金鑰，既解不開，也偽造不出能通過 GCM 驗證的替代密文。手動輸入的碼拿不到金鑰；任何失敗都退回輸入同步密碼。 |
| **內建工作流** | 以正式金鑰簽章，公開指紋 `608E·5E8C`（2026 年 12 月 4 日起，不再使用測試金鑰）。檢查方式與匯入的工作流包相同：簽章、每一項的雜湊、步驟必須在裝置自己的步驟表內、權限在裝置上推算；其他簽章者一律略過。指紋與 App 一起出貨，所以它證明的是內容完整，不能防範能修改 App 本身的人。 |

**伺服器看得到的（metadata）：**你的登入身分與方案、不透明的類別標籤（不是名稱）、補齊級距後的記錄大小、單向的記錄 ID、隨機的裝置 ID 與同步時間。裝置名稱在上傳前已加密。伺服器看不到同步紀錄的內容。唯一的例外是下方的 Remote MCP 端點，而且只在你開啟它的期間。

**區域網路直傳（Beta）**：不需要帳號。同一網段的兩台裝置用一次性 6 碼（5 分鐘有效）或它的 QR Code 找到彼此。中繼只轉發加密過的握手：配對碼以 PBKDF2-SHA-256（15 萬次）延展，再用 HKDF 衍生不透明的頻道名稱與獨立的 AES-256-GCM 金鑰，中繼看不到明文，也不保存任何東西。檔案本身每次連線以 ECDH 產生一次性金鑰、以 AES-256-GCM 加密、收到後驗證 SHA-256，只走區網、不經過任何伺服器，也不會碰到同步金鑰。沒有外網時可手動交換連線碼，完全不經中繼。

## Remote MCP 端點（預設關閉）

給你自己的 AI 工具（Claude Code、Claude Desktop／Cursor、OpenAI Responses API）使用的端點，開啟前完全不運作。

| | |
| --- | --- |
| **Token** | 限權的 Bearer Token 在你的瀏覽器產生、只顯示一次；伺服器只保存它的 SHA-256。三種權限（讀取筆記、讀取收藏、寫入收件匣）在端點與資料庫各檢查一次。每個帳號最多 10 個有效 Token，可隨時撤銷。有效期限可選 7、30、90 天或永久（預設 90 天），每個 Token 每分鐘最多 60 次請求；見[威脅模型](#remote-mcp-威脅模型與-token-生命週期)。 |
| **工具** | 只有四個：`search_notes`、`get_note`、`search_bookmarks`、`create_inbox_note`。沒有修改或刪除既有內容的工具。 |
| **收件匣草稿** | `create_inbox_note` 只把草稿寫進伺服器上的收件匣（最多 200 則待收、每則最多 20,000 字；沒有人收進來的草稿 30 天後到期並清理）。要等你已解鎖的瀏覽器收進來，才成為筆記（標籤 `inbox`），之後才進端對端加密的同步。 |
| **唯寫 Token** | 只有「寫入收件匣」權限的 Token，工具清單只有 `create_inbox_note`，什麼都讀不到。只有在存在對應讀取權限的 Token 時，伺服器上才會有筆記或收藏的明文投影。 |
| **上鎖筆記** | 一律排除，連標題都不送。 |
| **關閉或撤銷** | 關閉端點會在同一個交易裡撤銷所有 Token 並刪除投影；撤銷最後一個 Token 也會刪除。尚未收進的草稿保留在收件匣，除非你在撤銷時選擇一併清除（見下節）。端點不記錄請求內容；每個 Token 只記錄一個 `last_used_at` 時間。 |
| **不支援** | OAuth 網頁連接器。 |

**取捨，照實說。** 這些工具需要伺服器讀得到的資料。端點開啟期間，工具讀取的投影（包含你未上鎖的筆記）以明文存在伺服器上，不在端對端加密的範圍內；持有 Token 的人都能透過這四個工具讀到。不用時請保持關閉。

逐步設定（寫成可以交給 AI 代理照做的格式）：[docs/setup/remote-mcp.md](docs/setup/remote-mcp.md)。

## Remote MCP 威脅模型與 Token 生命週期

**背後的取捨。** 工具只能讀伺服器讀得到的東西，所以端點會保留你未上鎖的筆記與收藏的明文投影。設計上的回答是：保護好 Token、讓投影只涵蓋權限所需的範圍、讓每一樣東西都會結束。

| 威脅 | 可能發生的事 | 怎麼限制 |
| --- | --- | --- |
| **Token 外洩**（貼進對話、日誌或共用設定） | 持有的人在它的權限範圍內讀取投影，直到它到期或你撤銷 | 只顯示一次；伺服器只存它的 SHA-256；三種權限在端點與資料庫各檢查一次；有效期限；每個 Token 可單獨撤銷；最多 10 個有效 Token |
| **伺服器端存取投影** | 投影存在期間，未上鎖的筆記與收藏在那裡以明文可讀 | 只有存在對應讀取權限的 Token 時才有投影；上鎖筆記永遠不在其中；關閉端點或撤銷最後一個這類 Token 即刪除；不記錄請求內容 |
| **筆記裡藏著 Agent 會照做的指令**（提示注入） | Agent 可能被它讀到的筆記文字牽著走 | 沒有修改或刪除既有內容的工具；唯一的寫入是 `create_inbox_note`，它只產生草稿，要等你已解鎖的瀏覽器收進來才有作用。這管不到 Agent 自己的其他工具 |
| **收件匣被灌爆** | 大量或超大的草稿堆積 | 待收草稿最多 200 則、每則 20,000 字，每個 Token 每分鐘 60 次請求，30 天到期 |
| **忘了某個 Token** | 它一直有效 | 預設有效期限 90 天；Token 清單顯示 `last_used_at`，沒在用的一眼看得出來；只有「永久」的 Token 不會自己結束 |

**Token 生命週期**

| 階段 | 發生什麼 |
| --- | --- |
| **建立** | 在你的瀏覽器產生、只顯示一次。你選擇權限、選填的 Agent 標籤與有效期限：7、30、90 天或永久，預設 90 天。 |
| **使用** | 權限在端點與資料庫各檢查一次。每個 Token 每分鐘最多 60 次請求；這個限制隨資料庫遷移啟用，尚未套用該遷移的部署還沒有每個 Token 的限制。每次使用都會更新該 Token 的 `last_used_at`；不記錄請求內容。 |
| **到期** | 有效期限結束後，Token 不再被接受。永久 Token 不會到期，請自己撤銷。 |
| **撤銷** | 任何 Token 都能隨時單獨撤銷。撤銷最後一個讀取權限的 Token 會刪除投影。關閉端點會在同一個交易裡撤銷所有 Token 並刪除投影。 |

**投影與收件匣草稿是兩件事，各有各的生命週期。** 清掉其中一個，不會清掉另一個。

| | 投影（筆記或收藏的明文副本） | 收件匣草稿（由 `create_inbox_note` 寫入） |
| --- | --- | --- |
| **誰產生** | 存在有讀取權限的 Token | 有「寫入收件匣」權限的 Token 或橋接 |
| **大小** | 只涵蓋 Token 權限所及的範圍；上鎖筆記永遠不在 | 最多 200 則待收、每則最多 20,000 字 |
| **何時結束** | 最後一個讀取權限的 Token 被撤銷，或端點被關閉：立即刪除 | 你已解鎖的瀏覽器收進來（成為標籤 `inbox` 的筆記並進入端對端加密同步），或 30 天後到期並清理 |
| **撤銷時** | 清除（見上一列） | 預設不清除：撤銷時會提供一併清除尚未收進的草稿；不選的話，它們等到被收進來或 30 天到期 |

## LINE 與 Telegram 收件橋接（自架）

你可以透過一個零依賴的小型 Cloudflare Worker，把 LINE 或 Telegram 上的文字與連結轉進 Toolowner 收件匣。Worker **由你部署在自己的 Cloudflare 帳號**；網頁版與擴充功能都不包含它。指南：[docs/setup/line-worker.md](docs/setup/line-worker.md) · [docs/setup/telegram-worker.md](docs/setup/telegram-worker.md)。

| | |
| --- | --- |
| **唯寫** | Worker 只呼叫 `create_inbox_note`，用的 Token 只有「寫入收件匣」權限：讀不到任何筆記，也不能修改或刪除；草稿要等你已解鎖的瀏覽器收進來才成為筆記。 |
| **每個請求先驗證** | LINE：以 HMAC-SHA256 常數時間比對 `X-Line-Signature`。Telegram：常數時間比對 `X-Telegram-Bot-Api-Secret-Token` 標頭。不符一律 401，不解析內容。 |
| **只服務白名單** | 只服務白名單內的一對一對話；群組、陌生人與空白白名單全部靜默。 |
| **什麼都不存** | 不用資料庫、KV 或佇列，日誌關閉。密鑰只放在 Wrangler secrets，不寫進任何檔案。 |

**不是端對端加密。** 訊息會經過 LINE 或 Telegram 與你的 Cloudflare 帳號；草稿在被瀏覽器收進之前，以明文暫存在伺服器的私有收件匣。機密內容請直接在 Toolowner 裡寫。

## Chat：先在本機回答，只有你允許才用自己的 AI

| | |
| --- | --- |
| **免費線競速** | Router 接不住的句子，先在裝置上查：未上鎖的筆記、未上鎖的收藏、`/` 指令與內建工具同時檢索（瀏覽器內的 BM25F；沒有向量庫，也沒有 Embedding 模型）。只有有把握的命中才直接回答，標示「近乎 0 Token」。問的是會變動的事（今天、最新、價格、天氣、新聞…）時，永遠不拿舊知識回答。最後仍要用模型時，最多只帶 3 則項目的標題、≤ 50 字摘要與 ID，永遠不帶正文。上鎖的筆記與收藏不進索引。 |
| **最優路徑記憶** | 你真的用了命中結果（打開筆記、執行指令、開啟工具）之後，這台裝置才記住勝出的路線，下次同類問題直接走它。存的是句中詞語的雜湊，原句不存；最多 200 筆；雲端答案不記。 |
| **知識半衰期** | 個人筆記、`/` 指令與工具的半衰期 180 天；收藏，以及標籤或來源為規格、文件、網頁的筆記 14 天；會變動的問題為 0（不快取）。筆記的「有效期限」會提前截止。只影響排序，不刪除任何東西。 |
| **Cloud BYO 回覆（預設關閉）** | 設定 › AI 有一個開關，讓你自己的雲端 AI 在 Chat 裡回答。預設關閉；打開後也只有裝置上接不住的句子才會送到它。每次呼叫都走和其他外部 AI 呼叫相同的路：先換成佔位符、再上核准卡（一併顯示同時送出的前幾輪：0、2、4 或 6 輪，預設 2）、再記入帳本。按「不核准」什麼都不送；「停止」可中止串流中的回覆。對話記憶只在頁面記憶體。上鎖筆記永遠不進 AI 上下文。 |
| **自訂端點** | 網頁版可以加入你自己的 OpenAI 相容端點（位址、模型與金鑰）。只接受 HTTPS；純 HTTP 只限這台電腦或本機、內網位址，金鑰絕不以明文經過網際網路。位址不得含帳密、查詢字串或 `#`。網頁版的 Content-Security-Policy 維持嚴格的精確 Origin 白名單，沒有萬用字元：不在清單上的位址，瀏覽器在送出前就攔下。金鑰只在這台裝置的金鑰保險庫、不同步；請求由你的瀏覽器直接送到你的位址，不經過任何 Toolowner 伺服器。擴充功能不提供此選項。 |
| **`/` 指令** | Chat 回覆可存成 `/指令`，本體是一則普通筆記。列出、執行與名稱檢查都只經過同一個解析函式，它對上鎖筆記一律回空。`[0T]` 指令在本機套用、不呼叫 AI；`[AI]` 指令與修正請求照舊遮罩與核准，修正版要你按下才寫回，舊內容留在筆記歷史。 |
| **分支與 ⚡ 反方挑戰** | 「從這裡開分支」在裝置上複製對話，原對話原封不動。⚡ 反方挑戰（或 `/反方`、`/counter`）與「先寫直覺」只在你按下時才呼叫 AI，走同一條核准路線。「你在 My Note 寫過」的浮現是本機比對、0 Token，排除上鎖筆記。 |
| **對話壓縮** | 超過 30 則訊息或約 8,000 Token 時，較早的訊息在原位收成一個摘要區塊（點開可展開）。摘要是規則式的（明講的決定、用過的 `/` 指令、項目 ID），不用任何模型，只在頁面記憶體中重算，從不儲存或同步。上鎖筆記、點名它們的句子與引用它們的回覆都排除。有摘要時，雲端回覆只帶摘要加最新一輪完整對話，核准卡上照實顯示。 |
| **模板工作室草稿** | 單頁 HTML、程式碼、以連結為主或結構化的回覆，可以「在工作室開啟」。草稿只有一份、只在頁面記憶體。HTML 以惰性預覽顯示（移除腳本、空 sandbox、`default-src 'none'`）；「帶回 Chat」只把內容放進輸入框，不自動送出。 |
| **語音停頓自動送出** | 只有你按下麥克風才開啟。Web Audio 每 100 ms 量一次音量；不錄音、不儲存、不送出，結束即關閉串流。說完停頓 1.5 秒後，文字走和打字相同的路線（本機優先）。手動停止永遠不會自動送出。沒有任何音訊模型。 |

**交給外部 Agent 的打包。** My Note 的任務藍圖可打包成 Prompt Pack、`SKILL.md` 或 Remote MCP 任務卡。打包是固定模板、不呼叫任何模型；上鎖筆記在同一道門就被拒絕；防窺行、金鑰、Email、本機路徑與不可見字元先移除，匯出前你會看到全文。不會替你自動送出。

**自選 xAI（Grok）。** 網頁版的連線政策只為它多一個精確來源 `https://api.x.ai`。金鑰只在這台裝置的金鑰保險庫，每次呼叫照樣遮罩與核准。

## 收藏封面與個人連結名片

- **封面縮圖：**存在這台裝置 IndexedDB 的 WebP，以 `blob:` 顯示；瀏覽清單時不向任何網站請求圖片。封面與圖示只在存入書籤或按「重新抓取」時，經 Toolowner 自己的抓取代理取得：每一跳都必須 HTTPS、封鎖私網與雲端中繼資料位址、只收檢查過檔頭的圖片（SVG 一律拒收）、上限 2 MiB、不帶 Cookie 或 Referrer。
- **個人連結名片：**在模板工作室、於你的裝置上產生。頭像在本機重繪成 256 px（拒收 SVG）。單檔 `index.html` 不含腳本，安全政策為 `default-src 'none'`。選用的自架包是固定的手寫範本，App 從不執行；點擊紀錄只有時間與連結代稱，不記 IP、不設 Cookie，統計頁需要密碼。

## 自備雲端空間存放備份（BYOS）

**設定 › 備份與還原** 可以把備份上傳到 WebDAV 或 S3 相容的儲存桶。S3 請求在瀏覽器內以 Web Crypto 完成 SigV4 簽章。

- 只上傳 AES-256-GCM 加密過的備份；未加密的備份無法送出。
- 只走 HTTPS，`http://` 端點一律拒絕。
- 儲存空間的憑證只存在這台裝置，不同步、不上傳。
- **網頁版的限制。** 網頁版的 Content-Security-Policy 預設不允許直接連到外部主機：只有它自己的同源，加上在建置時列在 `NEXT_PUBLIC_BYOS_ORIGINS` 的公開 `https` 來源，最多 10 個。不在清單上的儲存端點，瀏覽器在送出任何東西之前就會攔下。搭配擴充功能或指定端點使用是之後的事。
- **兩個獨立配額。** 50 MiB 的單帳號上限是同步空間（私有 R2 裡的大型加密紀錄，包含筆記內的圖片）。Pro 的加密筆記附件另有 1 GB 配額（單檔 10 MiB、不收影片）。兩者互不佔用。

## 筆記內的圖片

貼上、拖放或按按鈕插入 My Note 的圖片，以及 Google Keep 匯入帶進來的圖片，都會在裝置上縮到長邊最多 1600px 並重新編碼成 WebP；SVG 一律拒收。圖片存在這台裝置的 IndexedDB，相同的圖只存一份。開啟同步後，先在裝置上加密，再以密文經私有 R2 存放，檢查方式與單帳號上限和其他大型紀錄相同。

## 網頁版安全標頭

https://app.toolowner.com 的每個回應都帶有 Content-Security-Policy（`default-src 'none'`、`frame-ancestors 'none'`、沒有萬用字元來源）、`X-Frame-Options: DENY`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、`X-Robots-Tag: noindex, nofollow`（網頁版不進搜尋結果），並自 2026 年 12 月 3 日起加上：

- `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- `Permissions-Policy: camera=(), microphone=(self), geolocation=(), payment=(), usb=(), serial=(), hid=(), midi=(), display-capture=(), browsing-topics=()`：麥克風保留給語音輸入；拍配對碼用系統的拍照選檔，不需要相機權限。

**視覺化編輯器預覽。** 頁面在沒有來源的 sandbox 框架中預覽，並套用只允許編輯器自己腳本的政策。自 2026 年 12 月 3 日起，這個政策一律插在頁面任何標記之前，放在 `<head>` 之前（或把 `<head>` 藏在註解、屬性裡）的腳本不再執行。匯出的頁面內容不變。

**本機持久保存。** 網頁版會向瀏覽器請求一次持久保存（`navigator.storage.persist()`）。這只是請求：瀏覽器可以不答應，清除網站資料仍會刪除本機資料。

## 送到外部 AI 之前

外部 AI 只在你自備 API 金鑰（BYOK）、並在核准卡上核准該次呼叫後才使用。自 2026 年 11 月 25 日起：

- **可逆佔位符。** 金鑰與 Token、My Note 防窺行（`!! …`）、Email、你電腦上的路徑，以及開啟遮罩時的電話，在句子與每個欄位裡都換成 `{{SECRET_1}}`、`{{EMAIL_1}}`、`{{PATH_1}}`、`{{PHONE_1}}` 等。核准卡顯示的就是實際送出的內容。回覆在你的裝置上還原；模型遺漏或捏造的佔位符原樣保留。原值對照表只在該次呼叫的記憶體裡，用完即清空，從不寫入儲存、日誌、追蹤或同步。
- **風險分級。** 每個動作每次都依其定義重新分級：Tier 0 唯讀；Tier 1 在本機寫入（路徑參數不得含 `..`、絕對路徑、`~`、磁碟代號、URL scheme 或 NUL，包含 URL 編碼形式）；Tier 2 會送出、刪除或呼叫服務商，一律等你確認。呼叫端或模型都無法降級。
- **有上限的輸出校驗。** 回覆格式不符時最多再要一次，仍不符就標示為未通過校驗、不套用。
- **會冷卻的備用路線。** 回 429、伺服器錯誤或逾時的路線會冷卻（60 秒或依 Retry-After；30 秒起連續加倍、最多 5 分鐘），之後的呼叫從沒有冷卻的路線開始。只改變你核准過的路線順序。
- **防護記錄。** 設定 › 隱私在本機保留最近 50 次外部 AI 呼叫：追蹤 id、時間、路線、遮了幾項、Tier 與校驗結果，沒有任何可以放文字的欄位，不同步也不匯出。

## 私密行（`!!`）與內嵌機密（`{{secret:}}`）

兩種由你自己寫下的標記：My Note 中以 `!!` 開頭的行（防窺行），以及內嵌的 `{{secret:…}}` 機密。自 2026 年 12 月 19 日起：

| | |
| --- | --- |
| **搜尋** | <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd> 的「全部」與「已沉澱」，建立索引之前都會先移除這兩種內容，筆記與對話內容都一樣。它們不會被比對到，也不會出現在結果的標題或摘錄中。只由這類內容組成的筆記或訊息，根本不會進入索引。 |
| **對話** | 對話內容在建立索引前同樣先濾掉這些內容，所以搜尋找不到、結果也不會顯示。送出已核准的外部 AI 呼叫之前，防窺行另會換成佔位符（見上節）。 |
| **交給外部 Agent 的打包** | 任務藍圖打包時，`!!` 防窺行與 `{{secret:…}}` 先遮蔽，再去除金鑰、Email、路徑與不可見字元；匯出前顯示全文。 |
| **上鎖筆記** | 照舊：一律不進 AI 上下文與打包；「已沉澱」搜尋只比對標題，不顯示摘錄、連結或標籤。 |

你自己寫的 `{{secret:…}}`，與送往外部 AI 前自動產生的 `{{SECRET_1}}` 佔位符是兩回事。

**邊界，直接說明。** `!!` 防窺行只是畫面上的遮蓋，不是加密：文字仍和其他行一樣留在筆記裡。要加密整篇筆記，請用密碼鎖。這兩種標記以規則辨認（`!!` 開頭與 `{{secret:…}}` 語法）；用其他寫法放進去的機密，不會被認出。

## AI 上下文版本紀錄

附加到對話的上下文，每個對象在本機最多保留 20 版，讀回時重算內容雜湊（被改過的版本直接丟棄）。還原前會先把畫面上的內容存成一版。版本紀錄從不同步，保護方式與工具庫相同：設定主密碼後以主密碼加密，鎖定時無法讀取。

## 伴侶 CLI

`toolowner`（v1 規格）在電腦上執行 App 本身的 My Note、連結名片與脫敏函式。它不發出任何網路請求，也不讀取登入狀態、API 金鑰或雲端設定。`guard scan` 只輸出佔位符與計數，絕不輸出原值；錯誤訊息也不會重複輸入內容。每次寫檔（`--out`）都必須留在指定的根目錄內（`..`、目錄外路徑與符號連結一律以結束碼 2 拒絕），寫入前先備份原檔，並回傳 receipt 編號，可用 `toolowner undo` 復原。請見 [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md)。

## 用 Network 面板自己驗證

打開瀏覽器的開發者工具（F12，Mac 為 ⌥⌘I），切到 **Network** 分頁並清空清單。

1. **本機工具不外送。** 壓縮一張照片、打包一個 ZIP 或格式化一段 JSON。清單不應出現新的請求（最多是載入網站自己檔案的 GET，例如程式或詞庫，而且沒有 Request Payload）。
2. **搜尋你輸入的文字。** 在本機工具輸入獨一無二的標記，例如 `TOOLOWNER-CHECK-7F3A` 並執行，再在 Network 面板按 Ctrl+F／⌘F 搜尋。所有網址、標頭、內容與回應都應該是 0 筆。唯一的例外，是你核准、送往你自己設定的外部 AI 的那次呼叫。
3. **離線也能用。** 先用一次工具，再把節流選單改成 **Offline** 重做一次。離線仍能完成，就不可能把內容送出去。
4. **同步內容是密文。** 開啟同步後，點開同步請求查看 Payload 與 Response：看到的是無法閱讀的資料，用步驟 2 的標記搜尋仍是 0 筆。
5. **沒有追蹤器。** 開著 Network 面板重新整理頁面，檢查所有網域：沒有分析、廣告或追蹤服務。

## 已知限制，直接說明

- 如果登入 session 被竊，攻擊者可以取得上鎖的保險庫金鑰，離線猜測你的同步密碼。PBKDF2 600,000 次迭代加上高強度密碼是唯一的屏障，請使用夠長、不重複的密碼。
- 上面列出的 metadata 伺服器看得到。
- 所有舊裝置都遺失時的「重新開始」只需要登入的 session，因此被竊的 session 可以刪除同步資料的雲端副本（但永遠刪不到任何裝置上的筆記）。可取消的延遲刪除尚未實作。
- 復原金鑰接管有速率限制：連續錯 5 次會鎖一小時，每次嘗試都有紀錄。
- 金鑰輪替尚未實作。
- Remote MCP 端點開啟期間，它讀取的投影（包含你未上鎖的筆記）以明文存在伺服器上，持有 Token 的人都能讀到。關閉或撤銷 Token 即清空；上鎖筆記永遠不在其中。
- 自備雲端空間只能使用網頁版 Content-Security-Policy 允許的端點：預設一個都沒有，只有 App 自己的同源，加上建置時設定的最多 10 個公開 `https` 來源。
- 私有 R2 預設每個帳號上限 50 MiB，指的是同步空間；Pro 的加密筆記附件另有獨立的 1 GB 配額。
- 撤銷裝置不會換鑰：被撤銷的裝置仍留著它已經下載的內容與保險庫金鑰，伺服器只能擋它取得之後的新密文。在 2026 年 12 月 4 日加固之前就被撤銷、之後沒有再連線的裝置，登入綁定對它尚未生效。
- QR 交付金鑰需要每台已解鎖的裝置在本機封存一份保險庫金鑰（以不可匯出的金鑰加密）。能在已解鎖頁面執行惡意腳本的人原本就能讀到那裡的同步資料，現在也能把金鑰原文帶走。這份暫存在每次解鎖時建立，與是否使用 QR 配對無關；2026 年 12 月 4 日之前解鎖、之後還沒重新解鎖的裝置沒有它，會先顯示舊版 QR。
- 區網直傳的 6 碼只有一百萬種組合。能監看中繼的人可以離線逐一嘗試來對應頻道；PBKDF2 與 5 分鐘壽命只讓它變慢、不能排除，若在時限內猜中，理論上可冒充一端。手動交換完全不經中繼。訪客網路或 AP 隔離也可能擋下直傳。
- 送外部 AI 前的遮罩是規則式的。規則不認得的機密格式（例如用文字寫出的密碼）不會被找到。佔位符阻止「已知格式」的機密出站，不保證沒有任何敏感內容出站。
- 私密行過濾（`!!` 與 `{{secret:…}}`）是規則式的，而且 `!!` 防窺行只是畫面上的遮蓋，文字仍留在筆記裡；用其他形式寫下的機密不會被認出。
- 即時喚醒讓伺服器看得到「某個不透明頻道上，某個裝置代號在某時刻推送了」，看不到內容。兩台裝置都開著且已解鎖才會即時，否則照舊由定時同步補上。
- LINE 與 Telegram 收件橋接不是端對端加密，安全性也取決於你的 Cloudflare 帳號。Worker 不存狀態，因此不去重；LINE 的 Webhook 重送請保持關閉。
- 自訂端點若在本機或內網走純 HTTP，在那個網路上不加密；只在你信任的網路使用。端點要先列入網頁版的連線白名單才能使用。
- 對話摘要是關鍵字規則：沒有明講的決定可能漏掉，也可能收進一句引述。展開即可看到每一則原文。
- 「✓ 更新到 /名稱」只出現在自由文字的模型回覆之下。
- 存入書籤或重新抓取封面時，目標網站會看到一次來自 Cloudflare 的請求（看不到你的 IP）。抓取端點的限流是盡力而為。
- Remote MCP 投影最多落後幾秒。每個 Token 每分鐘 60 次的限制隨資料庫遷移啟用；套用之前沒有每個 Token 的限制。
- 永久的 Remote MCP Token 在你撤銷之前一直有效；撤銷 Token 也不會清除尚未收進的收件匣草稿，除非你選擇一併清除。
- 防護記錄與 AI 上下文版本紀錄只在這台裝置上：清除網站資料或換裝置就會消失。
- 壓縮過的同步紀錄，要等裝置更新到 2026 年 12 月 3 日之後的版本才讀得到；舊版會先略過（不誤讀、不寫壞）。
- 持久保存是向瀏覽器提出的請求，瀏覽器可以不答應。
- 目前沒有委託獨立第三方進行人工安全稽核，所以沒有稽核報告可附；開頭列出的自動化檢查不能取代它。
- 裝置或瀏覽器本身遭入侵不在保護範圍內，這種情況下本機資料一樣會被讀取。
