# Security policy

**English** · [繁體中文](#安全政策繁體中文)

Toolowner is closed-source, so this page states exactly what the product does with your data and how you can check it yourself, without reading the code. It summarises the [security & privacy whitepaper](https://toolowner.com/security) (v1.7, Web implementation as of December 2026). If what you observe differs from this document, that is a problem we want to fix.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Use GitHub's private vulnerability reporting: open the **[Security](../../security)** tab of this repository and choose **Report a vulnerability**. Only the maintainer can see the report.

Please include what you found, how to reproduce it (browser, device, steps) and what an attacker could do with it. **Never include a real recovery key, sync passphrase, API key or private note content**, yours or anyone else's: use test accounts and fake values.

We will reply in the advisory, keep you updated while it is being fixed, and credit you when it is published unless you prefer not to be named. Please give us a reasonable time to fix the problem before disclosing it.

In scope: the web app at https://app.toolowner.com, the website at https://toolowner.com, the companion CLI (`toolowner` on npm) and the sync service they use. Out of scope: reports that need an already compromised device or browser, social engineering, denial of service by volume, and missing headers with no demonstrated impact.

## What stays on your device

By default everything you create (notes, to-dos, saved skills, tool results) is kept in the browser on this device. On-device tools (compression, conversion, PDF and Excel merging, OCR, personal-data masking, Reader typesetting and so on) process content in the browser and send it nowhere.

Outside AI is used only if you set up a provider yourself (BYO API), and every call shows what will be sent and waits for your approval. Highly sensitive data is never sent.

**No ads and no tracking.** Toolowner contains no advertising and no third-party analytics or tracking scripts.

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
| **Optional items** | Bookmark rules, saved views and RSS sources each have their own switch, off by default. Only the rules, views and subscriptions themselves are synced, encrypted like every other record; cached articles and keys are not. |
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
| **Token** | A scoped Bearer token, shown once; the server keeps only its hash. |
| **Tools** | Four only: `search_notes`, `get_note`, `search_bookmarks` and `create_inbox_note`. There is no delete tool. |
| **Locked notes** | Always left out. |
| **Off or revoked** | Turning the endpoint off or revoking the token clears the projection on the server. |
| **Not supported** | OAuth web connectors. |

**Trade-off, stated plainly.** The tools need something the server can read. While the endpoint is on, the projection they read, your unlocked notes included, is stored on the server in plaintext, outside end-to-end encryption. Anyone holding the token can read it through the four tools. Keep it off if you do not use it.

## Your own storage for backups (BYOS)

Settings › Backup & restore can upload backups to WebDAV or to an S3-compatible bucket. S3 requests are signed in the browser with Web Crypto (SigV4).

- Only AES-256-GCM encrypted backups are uploaded; a plain backup cannot be sent.
- HTTPS only; `http://` endpoints are refused.
- Storage credentials stay on this device: they are not synced and not uploaded.
- **Limit:** the web app's strict Content-Security-Policy blocks any host not on its allow-list, so a storage endpoint must be allowed first. Use through the extension or with designated endpoints is for later.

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
- Bring-your-own storage works only with endpoints the web app's Content-Security-Policy allows.
- Private R2 has a 50 MiB limit per account by default.
- Revoking a device does not rotate keys: a revoked device keeps what it already downloaded and the Vault Key; the server can only stop it from getting new ciphertext. A device revoked before the 4 December 2026 hardening that has not connected since is not yet covered by the sign-in binding.
- QR key transfer needs a local copy of the Vault Key on each unlocked device (sealed under a non-exportable key). A malicious script running in an unlocked page, which could already read the synced data there, could now also carry the raw key away. The copy is made at every unlock, whether or not you pair by QR; a device last unlocked before 4 December 2026 has none and shows the older QR until it is unlocked again.
- The 6-digit LAN code has a million combinations. Someone watching the relay could try them offline to find the channel; PBKDF2 and the 5-minute life slow this but do not rule it out, and a correct guess in time could in theory impersonate one end. The manual exchange avoids the relay entirely. Guest networks or AP isolation may block direct transfer.
- Masking before outside AI is rule-based. A secret in a shape the rules do not know (a password written out in words, for example) is not found. The placeholders keep known shapes from leaving; they do not prove that nothing sensitive leaves.
- The guard log and the AI context version history live only on this device: clearing site data or changing devices removes them.
- A compressed sync record can be read only by devices updated to the 3 December 2026 build or later; older builds skip it (no misreading, no damage) until they are updated.
- Persistent storage is a request the browser may decline.
- No third-party security audit report is available at this time.
- A compromised device or browser is out of scope: local data can be read in that case too.

---

# 安全政策（繁體中文）

Toolowner 不公開原始碼，所以這份文件直接說清楚產品怎麼處理你的資料，以及你不必讀程式碼、也能自己檢查的方法。內容整理自[安全與隱私白皮書](https://toolowner.com/security)（v1.7，2026 年 12 月的 Web 版實作）。如果你觀察到的與這裡寫的不同，那就是我們該修的問題。

## 回報安全漏洞

**請不要為安全性問題開公開 Issue。**

請使用 GitHub 的私密漏洞回報：打開本倉庫的 **[Security](../../security)** 分頁，選擇 **Report a vulnerability**。只有維護者看得到你的回報。

請附上你發現的問題、重現方式（瀏覽器、裝置、步驟），以及攻擊者可能做到的事。**絕對不要附上真實的復原金鑰、同步密碼、API 金鑰或私人筆記內容**，不論是你的還是別人的；請用測試帳號與假資料。

我們會在該則 advisory 中回覆、在修復期間持續更新，並在公開時列名致謝（若你不希望具名也可以）。公開揭露前，請給我們合理的修復時間。

範圍：網頁版 https://app.toolowner.com、官網 https://toolowner.com、伴侶 CLI（npm 上的 `toolowner`），以及它們使用的同步服務。不在範圍內：需要裝置或瀏覽器已遭入侵才成立的問題、社交工程、大量請求造成的阻斷服務，以及沒有實際影響的標頭缺漏。

## 留在你裝置上的資料

預設情況下，你建立的一切（筆記、待辦、已存的技能、工具結果）都只存在這台裝置的瀏覽器。本機工具（壓縮、轉檔、合併 PDF 與 Excel、OCR、個資遮罩、Reader 排版等）都在瀏覽器裡處理，不會把內容送到任何地方。

只有你自己設定外部 AI 服務商（BYO API）時才會用到外部 AI，而且每一次呼叫都會先顯示要送出的內容，等你核准；高度敏感的資料不會外送。

**沒有廣告，沒有追蹤。** Toolowner 不放廣告，也沒有任何第三方分析或追蹤程式。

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
| **選擇性項目** | 書籤規則、自訂視圖與 RSS 來源各有獨立開關，預設關閉。只同步規則、視圖與訂閱來源本身，和其他紀錄一樣加密；文章快取與金鑰不同步。 |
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
| **Token** | 限權的 Bearer Token，只顯示一次；伺服器只保存它的雜湊。 |
| **工具** | 只有四個：`search_notes`、`get_note`、`search_bookmarks`、`create_inbox_note`，沒有刪除工具。 |
| **上鎖筆記** | 一律排除。 |
| **關閉或撤銷** | 關閉端點或撤銷 Token，伺服器上的投影就會清空。 |
| **不支援** | OAuth 網頁連接器。 |

**取捨，照實說。** 這些工具需要伺服器讀得到的資料。端點開啟期間，工具讀取的投影（包含你未上鎖的筆記）以明文存在伺服器上，不在端對端加密的範圍內；持有 Token 的人都能透過這四個工具讀到。不用時請保持關閉。

## 自備雲端空間存放備份（BYOS）

**設定 › 備份與還原** 可以把備份上傳到 WebDAV 或 S3 相容的儲存桶。S3 請求在瀏覽器內以 Web Crypto 完成 SigV4 簽章。

- 只上傳 AES-256-GCM 加密過的備份；未加密的備份無法送出。
- 只走 HTTPS，`http://` 端點一律拒絕。
- 儲存空間的憑證只存在這台裝置，不同步、不上傳。
- **限制：** 網頁版的嚴格 Content-Security-Policy 會擋下不在允許清單上的主機，所以端點必須先列入允許清單；搭配擴充功能或指定端點使用是之後的事。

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
- 自備雲端空間只能使用網頁版 Content-Security-Policy 允許的端點。
- 私有 R2 預設每個帳號上限 50 MiB。
- 撤銷裝置不會換鑰：被撤銷的裝置仍留著它已經下載的內容與保險庫金鑰，伺服器只能擋它取得之後的新密文。在 2026 年 12 月 4 日加固之前就被撤銷、之後沒有再連線的裝置，登入綁定對它尚未生效。
- QR 交付金鑰需要每台已解鎖的裝置在本機封存一份保險庫金鑰（以不可匯出的金鑰加密）。能在已解鎖頁面執行惡意腳本的人原本就能讀到那裡的同步資料，現在也能把金鑰原文帶走。這份暫存在每次解鎖時建立，與是否使用 QR 配對無關；2026 年 12 月 4 日之前解鎖、之後還沒重新解鎖的裝置沒有它，會先顯示舊版 QR。
- 區網直傳的 6 碼只有一百萬種組合。能監看中繼的人可以離線逐一嘗試來對應頻道；PBKDF2 與 5 分鐘壽命只讓它變慢、不能排除，若在時限內猜中，理論上可冒充一端。手動交換完全不經中繼。訪客網路或 AP 隔離也可能擋下直傳。
- 送外部 AI 前的遮罩是規則式的。規則不認得的機密格式（例如用文字寫出的密碼）不會被找到。佔位符阻止「已知格式」的機密出站，不保證沒有任何敏感內容出站。
- 防護記錄與 AI 上下文版本紀錄只在這台裝置上：清除網站資料或換裝置就會消失。
- 壓縮過的同步紀錄，要等裝置更新到 2026 年 12 月 3 日之後的版本才讀得到；舊版會先略過（不誤讀、不寫壞）。
- 持久保存是向瀏覽器提出的請求，瀏覽器可以不答應。
- 目前沒有第三方安全稽核報告。
- 裝置或瀏覽器本身遭入侵不在保護範圍內，這種情況下本機資料一樣會被讀取。
