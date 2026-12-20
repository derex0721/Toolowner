# Changelog

**English** · [繁體中文](#更新日誌繁體中文)

What has shipped in the Toolowner web app (https://app.toolowner.com), newest first. Every feature comes with its boundary; anything marked **Beta** is still being checked on real devices. The full list is on the [features page](https://toolowner.com/features).

## 19 December 2026

### New
- **"Saved" search in <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd>.** The palette has an **All / Saved** switch. *Saved* searches My Note, Bookmarks, the tool library and the studio in one go, never chat history. Locked items match by title only, with no excerpt, link or tags.
- **Search and chat no longer leak private lines.** Lines starting with `!!` and inline `{{secret:}}` values are removed before anything is indexed, in notes and in chat alike, so they cannot be matched or shown in a result excerpt. See [SECURITY.md](SECURITY.md#private-lines--and-inline-secrets-secret).
- **Remote MCP: agent labels and a tool filter.** A token can carry an agent name; the list shows each agent with its scopes, and every token is still revoked on its own. Inbox drafts name the agent that wrote them. When a token can use more than 16 tools, the list offers one read-only `find_tools`, which returns up to 8 matching tool definitions that fit the token's scopes (word overlap, no model call). With today's four tools this mode does not apply.
- **Pinned bookmark categories by plan.** Free 1, Pro 3, and 3 for everyone during Beta. When Beta ends, pins already over the limit are not removed automatically; you just cannot add more. See [Plans & quotas](https://toolowner.com/docs/plans.html).
- **Editor and phone polish.** The title shows once while editing; the floating toolbar stays inside its column and clear of the side bar when dragged; the Aa panel stays inside the window; the 360 px phone layout is tuned too.

### Security
- **Private lines stay out of search.** A `!!` line is a display cover, not encryption: the text stays in the note. To encrypt a note, lock it with a password. Matching is rule-based on the `!!` prefix and the `{{secret:}}` syntax.
- **"Saved" never reads chat history, and locked items match by title only.**

## 18 December 2026

### New
- **Beta is open with every feature; the early-bird support plan is open.** During Beta every feature is free to try. The early-bird support plan is open alongside it with no countdown; price and conditions are shown before any purchase. Details on the [plans page](https://toolowner.com/docs/plans.html).
- **Chat's four-layer navigation and strict local mode.** As you type, an intent-preview pill says which layer a sentence will take: on the device at 0 tokens, a zero-tracking Deep Link (or your own Search API), or an AI chat. Strict local mode answers only from your notes: no support is marked `UNKNOWN`, notes that disagree are marked `CONFLICT`. A quiet hint to save a `/command` appears only when something is worth saving, and the choice is yours.
- **More room, and notes that come back to you.** Local encrypted backups and BYOS are gzip-compressed before they are encrypted, shrinking text content by about 6.5×–34×; local OPFS storage is split into hot and cold tiers. An empty page fills with a sample in one tap, and My Note's "Revisit" reminder brings older notes back.
- **A Telegram way in.** A Telegram Mini App and an Inbox capture entry send text and links into your Toolowner inbox from inside Telegram. The Inbox Bot is part of Pro (every feature is open during Beta).

### Security
- **A least-privilege gate for MCP.** MCP Profiles start at the smallest set, "read-only research"; anything more is added by you. Before each approval a short summary shows where it goes, what leaves your device and whether it can be undone.
- **Telegram is not end-to-end encrypted.** Messages pass through Telegram. See [SECURITY.md](SECURITY.md#line-and-telegram-inbox-bridges-self-hosted).

## 7 December 2026

### New
- **Save a Chat reply as a `/command`, and repair it in one tap.** A repeatable task becomes a `[0T]` (local template, 0 tokens) or `[AI]` (short instruction) slash command in 3 seconds, kept as an ordinary note in My Note; type `/` to list them. When one drifts, one tap asks AI for a fix, written back into the same command only when you press it.
- **Personal link card, upgraded.** A photo, an emoji per link, automatic light and dark, and a 1200×630 Open Graph cover drawn on your device. Export one `index.html`, or a self-host pack `.zip` with `links.json` and a `/go/:slug` redirect.
- **Collections overview, long-press reorder, one-tap copy link.** A Raindrop-style overview with live counts: create, rename or remove categories (no bookmark is deleted). Hold a row for about 0.3 s to drag it into place; the order travels with encrypted sync. Every bookmark copies its full address in one tap.

### Security
- **Locked notes are never listed as commands**, and an AI-proposed repair is applied only when you tap it.
- **The link card's redirect logs no IP and sets no cookie.**

## 6 December 2026

### New
- **Live, seamless sync across devices (Beta).** Change something on the phone and the computer updates quietly within about 1–2 seconds. What you are editing is never overwritten.

### Security
- **The wake-up signal carries no content.** Two fields only: a random device code and a time, on a channel name derived from your sync key; no content, e-mail or account id. See [SECURITY.md](SECURITY.md#end-to-end-encrypted-sync-beta).

## 5 December 2026 (third round)

### New
- **Progressive sedimentation: task blueprints and cross-agent packs.** Mark steps in My Note as `## [AI]` or `## [0T]`; the blueprint drawer in Chat settles stable results into 0-token steps, then packs them as a Prompt Pack, `SKILL.md` or Remote MCP task card for an outside agent. xAI (Grok) is an option.
- **Bookmark cover thumbnails and row shortcuts.** A cover is fetched once through Toolowner's own proxy when you save and kept as a WebP on this device; icons fall back to `/favicon.ico`, and you can fetch again. List rows end with ✎ / ↗, and grid cards without a cover line up at the same height.
- **My Note: tags with 0 notes, and safe tag delete.** The **+** in the All tags drawer creates a tag before any note uses it; deleting it in the ✎ panel removes the tag from unlocked notes only. No note is deleted.
- **A private LINE inbox bot and clean Instagram capture.** A Cloudflare Worker template you host turns text and links sent to your own LINE Official Account into inbox drafts. The Chrome extension captures Instagram posts cleanly, with no new permission. See [docs/setup/](docs/setup/README.md).

### Security
- **Packs leave out locked notes, and hide private lines first.** Packing uses fixed templates and calls no model; `!!` lines and `{{secret:}}` values are hidden, then keys, e-mails, paths on your computer and invisible characters are removed. You see the full text and a deliberately high token estimate before export, and nothing is sent for you.
- **xAI only at `https://api.x.ai`.** Its key stays on this device and is never synced; every call is still masked and approved.
- **Bookmark covers: 0 third-party requests while browsing.** Browsing shows local `blob:` images.
- **The LINE bridge writes only to your inbox,** every message must pass the signature check and allow-list, and it is not end-to-end encrypted (messages pass through LINE).

## 4–5 December 2026 (second round)

### New
- **Remote MCP endpoint for your own AI tools (off by default).** Turn it on to create a scoped Bearer token, shown once. It offers four tools: `search_notes`, `get_note`, `search_bookmarks` and `create_inbox_note`; there is no delete tool. Locked notes are always left out. It works with Claude Code, Claude Desktop / Cursor and the OpenAI Responses API. OAuth web connectors are not supported.
- **Bookmark rules, saved views and RSS sources can sync (each off by default).** Separate switches in Settings. Only the rules, the views and the feed subscriptions themselves sync, end-to-end encrypted like every other item; cached articles and keys do not.
- **Bring your own storage for backups (BYOS).** Settings › Backup & restore can upload to WebDAV or to an S3-compatible bucket, with S3 requests signed in the browser (Web Crypto, SigV4). Only AES-256-GCM encrypted backups are uploaded, only over HTTPS, and the storage credentials stay on this device. Stated plainly: the web app's strict Content-Security-Policy blocks any host that is not on its allow-list, so an endpoint has to be allowed first; use through the extension or with designated endpoints is for later.
- **Images in My Note, and Google Keep notes with their images.** Paste, drop or use the button to put an image in a note, and Keep imports now bring their images. Each image is scaled on your device to at most 1600 px on the long side and converted to WebP; SVG is refused. Images are kept in this device's IndexedDB, each identical image once; with sync on they are encrypted on the device and stored through private R2.
- **My Note: source and Valid Until.** A note can carry its source and a Valid Until date; once that date passes, the note ranks lower. Nothing is deleted.
- **My Note: double-click to edit.** In reading mode, double-click (double-tap on a phone) to start editing. Taps on links, to-dos and images keep doing what they did.
- **My Note: reorder sections.** In Sections view, move a section card up or down; the text of each section is kept exactly.
- **My Note: all tags in one drawer.** The first button on the tag strip opens every tag with its note count, a pin switch and batch rename. Locked notes keep their original tags.

### Security
- **Remote MCP: scoped, revocable, and a trade-off stated plainly.** The token is stored only as a hash and is shown once; it reaches only the four tools above. Turning the endpoint off or revoking the token clears the server's copy. While it is on, the projection the tools read, your unlocked notes included, is stored on the server in plaintext: that part is outside end-to-end encryption. Locked notes are never in it. See [SECURITY.md](SECURITY.md#remote-mcp-endpoint-off-by-default).
- **Private R2: a per-account limit and automatic clean-up.** Each account has a 50 MiB limit in private R2 by default, to prevent abuse. When a note is updated or the cloud copy is reset, older blobs are removed in the background, and the server regularly clears expired deletion markers (tombstones).
- **Images in notes.** SVG is refused, every image is re-encoded as WebP on your device, and synced images travel only as ciphertext through private R2.
- **BYOS uploads only ciphertext.** Plain backups cannot be sent to your storage, plain `http://` endpoints are refused, and the storage credentials are never synced or uploaded.

## 4 December 2026

### New
- **Pair by scanning, with no sync passphrase to type (Beta).** On an unlocked, approved device, "Show pairing code" now puts a one-time 256-bit key into the QR link, after `#` (`#pair=<code>&k=<key>`). The new phone signs in to the same account, scans, taps **Pair** and starts syncing without typing the sync passphrase. Typing the 8 characters by hand works as before: that code carries no key, so the new device enters the sync passphrase first. If anything fails during a scan (wrong key, swapped data, server not yet updated), the device stays approved and the screen asks for the sync passphrase to finish.
- **My Note: Links in notes.** One list of every web address written in your unlocked notes, newest note first. Search as you type across the address, domain, surrounding text and note title; open a link in a new tab, jump back to its note, or save it to Bookmarks (marked when it is already there). Open it from the link icon in the My Note title row (the tool row on phones) or type "links" in <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd>. Locked notes are skipped whole and only http(s) addresses are listed. Built on your device, 0 tokens; no new shortcut, and <kbd>Ctrl</kbd>+<kbd>L</kbd> stays the browser's.
- **Chrome extension: clean capture from X, GitHub and Xiaohongshu.** Right-click a page, with nothing selected, and choose **Send to My Note on the Web**: an X post, a GitHub repository, issue or pull request, and a Xiaohongshu note become structured Markdown; any other page keeps the title and description as before. Share-tracking parameters are removed from links and `javascript:`, `vbscript:` and `data:` links are blocked. A page with a password or payment field is never read. Only the right-clicked tab is read, reading and formatting make no network request, and the extension's permissions did not change.
- **Leaner sync, recent notes first on a new device.** After a push, a device no longer downloads and decrypts the records it just sent; it skips them only when the server's sequence numbers prove no other device wrote in between, and otherwise pulls as usual, so nothing is missed. A new device's first sync shows the latest 30 records at once and fills in older history in the background, step by step; each step is saved, so a closed tab or a dropped connection resumes where it stopped. Ordering uses only the sequence number the server already sees: no new field, no ciphertext read.
- **Chrome extension: the right-click menu is now "Send to Toolowner".** The top-level menu and its "Ask Toolowner" item no longer use the old name; the items under it are unchanged.

### Security
- **The QR key never reaches the server.** Browsers do not send what follows `#`, so the one-time key stays out of requests, Referer headers and access logs; the new device removes it from the address bar at once and keeps it only in that tab for 5 minutes. The server receives only the Vault Key sealed with AES-256-GCM under a key derived from it with HKDF-SHA-256 (random 96-bit IV, associated data bound to the account and the pairing code's hash), stored with the pairing code: 5 minutes, deleted on redemption, void after 5 wrong tries. Without the one-time key the server can neither open it nor forge a replacement that passes authentication.
- **Trade-off, stated plainly.** The Vault Key cannot be exported from a device, so each unlocked device now keeps one copy sealed under a non-exportable local key, opened only while a pairing code is shown and deleted on sign-out or removal. On an unlocked device, a malicious script running in the page could already read synced data there; now it could also carry the raw key away. A device last unlocked before this update shows the older QR (which asks for the passphrase) until it is unlocked again. See [SECURITY.md](SECURITY.md#end-to-end-encrypted-sync-beta).
- **Built-in workflows signed with the production key.** The workflow navigator's built-in list is now signed with the production key, public fingerprint `608E·5E8C`, in place of the test key. The app checks it as it checks an imported pack (signature, every item's hash, steps from the device's own table) and leaves out anything from another signer. The fingerprint is shown on the built-in workflows.
- **Large ciphertext goes to private R2.** A sync record over 16 KiB once encrypted is stored in a private Cloudflare R2 bucket (4 MiB per record at most), with only a small pointer in the database. It is encrypted on your device first; R2 sees the ciphertext, its size and its SHA-256, never the content or a file name. Uploads and reads need your sign-in, which the server verifies before choosing where the blob is kept. On the way back the SHA-256 is checked, then the AES-256-GCM tag (bound to user, collection and record id); if either fails, the pull stops instead of skipping or applying it. If R2 is not set up or an upload fails, the record stays whole in the database as before.
- **Database access audited; revoked devices bound to their sign-in.** Every table's row-level security and every function's permissions were tested one by one on a real PostgreSQL against an attacker holding a valid sign-in. The one exploitable issue is fixed: a revoked device that was still signed in could use the id of another approved device on the same account to keep syncing, or even empty the cloud copy. Each device is now bound to the sign-in that created it. Revoking still does not rotate keys: a revoked device keeps what it already downloaded. See [SECURITY.md](SECURITY.md#end-to-end-encrypted-sync-beta).

## 3 December 2026

### New
- **Official domains.** The website is now https://toolowner.com and the web app https://app.toolowner.com. Contact: support@toolowner.com.
- **Companion CLI v1.0.0 on npm.** `npm install -g toolowner` (Node.js 22.18 or newer, no dependencies, no network request). The same build is on GitHub Releases (tag `cli-v1.0.0`) as `.tgz`, `.tar.gz` and `.zip`, checked against `SHA256SUMS.txt`. It contains only the CLI and the local functions it calls (My Note sections and math, the link card, the guard scan, undo receipts); no sync, cloud, key or app code. See [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md).
- **"Across devices" at the top of Settings.** One card, three needs: *Sync automatically* (notes, bookmarks and clipboard, end-to-end encrypted), *Send on the same Wi-Fi* (no account, device to device, never through a server) and *Take an offline copy* (an encrypted `.zip` or `.json`). Each leads straight to the Account page or the right section of Settings › Backup & restore; nothing new behind it.
- **Your two passwords, side by side.** Settings › Privacy & security and the sync passphrase / unlock screens explain both in plain words: the **master password** (this device) is optional, locks the data on this device and is asked each time it opens here; the **sync passphrase** encrypts what goes to the cloud and is typed once on each new device. They are separate. No cryptography or key flow changed.
- **A quiet nudge from phone to computer.** On a phone with sync off, right after you add a note or finish reading text from a photo, one line above the bottom tabs says it is saved on this device and that encrypted sync lets you pick it up on the computer. At most once per visit, "Got it" closes it for good, the install banner comes first, and it covers nothing.
- **My Note on phones.** Page view now folds its extras (contents, the math / shield / `.ics` tools and related older notes) behind the same row as Sections: folded under 768 px, open on wider screens, kept when you switch views. At 360 px the writing area in Page grows from 319 px to 473 px. The tag strip is one row that scrolls sideways, and "Translate to Agent format" sits at the right end of the My Note title row. A tap on the tools no longer brings up the phone keyboard toolbar mid-tap.

### Security
- **Sync compresses, then encrypts (Beta).** Records of 512 bytes or more are gzipped on your device with the browser's own `CompressionStream`, only when that makes them smaller, then sealed with AES-256-GCM as before. Measured ciphertext is roughly 2–6× smaller depending on content (about 2× for Chinese Markdown, about 6× for JSON); smaller records are unchanged. The "compressed" flag sits inside the encrypted, authenticated frame. Earlier records open with no migration; a device not yet updated skips compressed records (it never misreads or damages them) until it is. Decompression stops at the 4 MiB record limit, so a crafted record cannot exhaust memory. No dependency was added.
- **Local data kept from automatic clean-up.** The web app asks the browser once to keep its data persistent (`navigator.storage.persist()`), with no prompt of its own; the answer shows as a `Storage:` line in "Copy debug info". The browser may decline, and clearing site data still deletes it: keep encrypted backups.
- **Web app headers.** https://app.toolowner.com now sends `Strict-Transport-Security: max-age=31536000; includeSubDomains`, a `Permissions-Policy` that turns off camera, geolocation, payment, USB, serial, HID, MIDI, display capture and browsing-topics (the microphone stays for voice input), and `X-Robots-Tag: noindex, nofollow`, next to the existing CSP, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` and `nosniff`.
- **Visual editor preview fixed.** A page script placed before `<head>` (or with `<head>` hidden in a comment or attribute) could run in the preview before its script policy applied. The policy now always comes before any page markup; exported pages are unchanged.

## 2 December 2026

### New
- **LAN transfer pairs with one 6-digit code (Beta).** The sender shows a code (`XXX-XXX`, valid 5 minutes) and its QR; the receiver types or scans it and joins at once, with no Offer / Answer to copy by hand. The screen says it plainly: only the encrypted handshake is relayed, files never pass through a server.
- **Manual exchange kept as the offline fallback.** "Exchange connection codes manually (works offline)" is folded under the code; when the relay is unavailable, a short alert opens it in one tap.
- **My Note: section tools fold away on phones.** In Sections, math and shield lines, the reminder, contents, related notes and "AI tidy this section" sit behind one row, folded by default under 768 px and open on wider screens. At 360 px the writing area grows from 230 px to 404 px; Previous · All · Next always stay in view, and a running AI tidy-up keeps its place while folded.

### Security
- **The relay sees no plaintext and keeps nothing.** The code is stretched with PBKDF2-SHA-256 (150,000 iterations); HKDF then derives an opaque channel name and a separate AES-256-GCM key for the handshake, each message with a fresh IV. The relay is a live broadcast with no table and no storage, left as soon as the devices connect, on cancel or on timeout. Files still go only over the local DataChannel with the existing ECDH + AES-256-GCM session key.
- **Limit, stated plainly.** Six digits are a million combinations: someone watching the relay could try them offline within the 5 minutes. PBKDF2 slows this; it does not rule it out. Use the manual exchange when you need the stronger guarantee.

## 1 December 2026

### New
- **Pair a new device with a QR code or a one-time pairing code (Beta).** On an approved device, "Show pairing code" shows a short-link QR and the same 8-character code (`XXXX-XXXX`, 5-minute countdown, copy button). The waiting device opens the link and presses Pair once, or pastes the code (spaces, hyphens and full-width characters are fine). The previous approval link stays under Advanced.
- **QR codes a phone camera can read.** Plain white ground and black modules on every theme, a four-module quiet zone, level M error correction and at least 200 px.
- **Devices and sync never fail silently.** Approve, Remove and Sync now show that they are working, time out after 15 seconds and say why when they fail (offline, sign-in expired, device not approved, device limit reached, storage full) and what to do next.
- **Phone to computer handoff.** With sync on, what you capture on the phone (OCR text, shared links, quick jots) is on the computer to keep writing, and a long read saved at the desk is there on the phone. "What syncs" is ticked item by item; "Turn all on" leaves the clipboard out.
- **A calmer workspace.** One primary colour, one page title per page, four plain first tasks on a phone's first screen, and pinned tools that wait for hover on desktop.

### Security
- **Pairing codes are hashed, single-use and locked out.** The server keeps only a SHA-256 hash bound to the account, one live code per account, expired after 5 minutes by the server's clock, deleted on the first correct use and void after 5 wrong tries. In the QR link the code sits after `#`, so browsers never send it; it is removed from the address bar at once.
- **No key moves.** The new device has already opened the Vault Key with your sync passphrase; the code only stands in for tapping Approve.

## 30 November 2026

### New
- **My Note: your reading place is kept.** Edit from a note you are reading, or Back to writing from the preview, puts the caret at the start of the paragraph you were reading.
- **Share to Bookmarks.** Links shared from other apps on Android land in Bookmarks (http / https only); a link you already have opens its card instead of a duplicate.

## 29 November 2026

### New
- **A password lock per note and bookmark.** Set a password and the text is sealed with AES-256-GCM (PBKDF2-HMAC-SHA-256, 600,000 iterations, a fresh salt and IV). The title you choose, tags, colour, pin and dates stay visible; the text stays out of search, AI, exports and sync in the clear. The password is never stored and cannot be recovered.
- **Google Keep import.** A Takeout `.zip` or `.json`: titles, text, checklists as to-dos, labels, pins, created time and colours, with a preview of new, duplicate and skipped notes. Trashed notes are left out; images are not imported yet.
- **Bookmarks as their own section.** Paste a link to save it with a readable snapshot, categories and tags, auto-tag rules, saved searches, Raindrop / RSS / OPML in and out, and a full backup with images.
- **Nested to-dos** with a "(N) completed" fold.

## 28 November 2026

### New
- **My Note: "AI tidy this section".** In the Sections view, one open section can be tidied by your own AI. Only that section is sent, never the rest of the note, through the same placeholders, per-call budget, request limits and approval card as every outside call, and each batch is approved on its own. The result is shown first; "Apply to this section" puts it in as one undo step.
- **Slow models get smaller batches.** When a long section or a thinking model runs out of time or is cut off, the rest is sent in halves (down to 500 characters), and the size that worked is remembered for that model on your device only (not synced).
- **Sources under an answer.** When an answer used notes you quoted with `@`, it ends with quiet chips, "note › section", that open the note in My Note at that section. Sources are found on your device from the lines you actually quoted and the notes that exist; a title or id written by the model is never used.
- **Encrypted capsule with an expiry.** A note's share sheet can save it as an encrypted `.html` with a passphrase and an optional expiry (24 hours, 7 days, 30 days or none). It opens offline in any browser with no network request; after the expiry it says "This share has expired" and shows none of the note. The text toolkit's capsule has the same choice.

### Security
- **The expiry is inside the ciphertext.** It is sealed with the note in AES-256-GCM, so changing or removing it breaks the authentication tag, and relabelling the file as an older version still has it checked. Limit: the check runs in the reader's browser against the reader's clock; someone with the passphrase who rewrites the page or sets the clock back can still read it. It stops showing; it is not remote deletion.
- **Capsule page in dark mode.** The decrypt card no longer turns white behind light text in a dark theme.

## 27 November 2026

### New
- **My Note: ranked search and imports.** Search ranks notes by BM25 relevance and keeps dates and codes (`2026-11-27`, `A-102`) whole. Exports from Obsidian, Notion and Evernote import, parsed on your device.
- **Traditional ↔ Simplified, and garbled files rescued.** The Aa panel converts the note or the selection from a fixed table on your device (0 tokens, one undo step), leaving code, web addresses and `{{…}}` alone. Old Big5 / GBK files are read with the right encoding, using only the browser's own TextDecoder.
- **Find AI on your computer, and request limits.** Settings › AI asks only the loopback addresses the app already allows (11434, 8080, 20128), and only when you press the button. Outside AI with your own key can have a daily / monthly request limit that stops before the approval card.
- **Intel: clusters, OPML and feed health.** The same event from several feeds is one card, the first-hand source on top. OPML import reads only `<outline>` tags, refuses any DOCTYPE / ENTITY and keeps http / https addresses only; past the 10-subscription limit you tick which to keep. Export writes a standard, fully escaped `.opml`. A feed that keeps failing rests with exponential backoff (15 minutes, doubling, up to 24 hours), shows a quiet status tag and has a Retry now button, without slowing the healthy feeds.
- **#4 element picker and "Add to a note section".** A block tapped in the visual editor is saved to My Note as clean Markdown, read from its HTML string (no page script runs). An intel item can be appended to an existing note as a new `## title` section at its end; the note's earlier text is kept exactly.
- **Declarative JSON plugins.** In Settings › Plugins, add or import a JSON manifest: snippets (your own `/` commands that insert fixed Markdown) or text rules (fixed words or guarded regular expressions, applied to the selection or the whole note, undone in one step). Plugins are data only: a closed list of fields, 16 KB, up to 30 snippets or 50 rules, any script field refused, risky patterns (nested quantifiers, back-references, look-around) refused before saving, and every run ended after 1 second.

### Security
- **JSON plugins cannot run code.** No `eval`, no `new Function`, no script loading: a manifest is checked field by field before it is stored, re-checked every time it is read, and a pattern is compiled only after a static complexity check; the rules then run in their own Worker with network and storage switched off, ended after 1 second.
- **OPML without an XML parser.** Subscription lists are read as text: DOCTYPE / ENTITY declarations are refused (no external entities, no entity expansion), only the five XML entities and numeric references are decoded, and only http / https addresses without a user name or password are kept.

## 25 November 2026

### New
- **My Note: Page and Sections (e-book) view.** A long note splits at its `##` / `###` headings and `---` rules into numbered section cards; one section opens in the same editor (math and shield lines work inside it) with Previous · All sections · Next. Page is the default and the choice is remembered on the device. The note is still one Markdown text: sync, encryption, the table of contents and `.md` export are unchanged.
- **My Note: tags fold to one line.** The first tag and "+N" with an arrow; the arrow shows every tag and the favourites to apply.
- **Backup routes rest after a failure (your own API key).** 429: at least 60 s (or Retry-After); a server error or timeout: 30 s, doubling in a row up to 5 minutes; one good answer clears it. Timeouts now move a call to the next backup too. Only the order of routes you approved changes. Settings shows who answered and which route is resting.
- **OmniRoute gateway (Web only).** A gateway on your own computer at `http://localhost:20128/v1`. It forwards to the cloud, so it is masked and approved one call at a time like any outside AI.
- **Version history for the AI context.** Up to 20 versions of what you attach to a chat, on this device only: compare any version with the screen, save one by hand, restore one (what you had is kept first). Not synced; encrypted with your master password when one is set.
- **Companion CLI for agents, v1 spec.** `toolowner note split / join / eval`, `card build`, `guard scan` and `undo`, offline, with `--usage`, `--schema`, `--dry-run`, `--output-format json`, exit codes 0 / 1 / 2 and an undo receipt for every file it writes. See [SKILL.md](SKILL.md) and [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md).

### Security
- **Reversible placeholders before outside AI.** Keys and tokens, My Note shield lines, e-mails, paths and (with masking on) phone numbers become `{{SECRET_n}}`, `{{EMAIL_n}}`, `{{PATH_n}}`, `{{PHONE_n}}` on the approval card and in the request, fields included. The answer is restored on this device and the table is cleared from memory; it is never stored, logged or synced.
- **Risk tiers recomputed every time.** Tier 0 (read only), Tier 1 (local writes, with path checks: no `..`, absolute paths, `~`, drive letters, URL schemes or NUL), Tier 2 (sends, deletes or calls a provider: always waits for your confirmation).
- **One bounded retry.** An answer that does not match the expected shape is asked for once more at most, then shown as unverified and not applied.
- **Guard log.** The last 50 outside-AI calls in Settings › Privacy, counts only, never synced, cleared with two taps.

## November 2026

### New
- **My Note extras.** Math lines (`1200 + 350*2 =`, `=SUM(ABOVE)`), screen-shield lines (`!!` lines stay covered until tapped and cover themselves again after 5 seconds), chapters for long notes, a calendar reminder (.ics) for a to-do and related older notes. All on the device, 0 tokens, each switchable in Settings › Data.
- **LAN direct transfer (Beta).** Two devices on the same network pair with a one-time 6-digit code and QR codes and send a file over WebRTC, sealed again with AES-256-GCM and checked with SHA-256. 50 MB per file, no server in between, no STUN or TURN, so guest networks or AP isolation may block it.
- **Early-bird invites.** Share your invite link or QR code from the Account page; once a friend has set up sync, you get +30 and they get +15 early-bird points. You may choose your own invite code once.
- **Personal link card.** Template Studio makes a link-in-bio page from a name, one line and 3–8 links, in a warm-paper or deep-ink theme, saved as one static `.html` with no script in it and every input escaped.
- **Template Studio.** Code templates, skills, your own models and pinned mini-apps on one page; a visual page editor; static mini-apps that run nothing when opened.
- **More local tools.** Encrypted capsule, watermark, shadow-free scan and long screenshot; intel feeds parsed on the device.
- **Two ways back in when every old device is lost.** Take over with your recovery key (five wrong tries lock it for an hour), or clear the cloud copy and start over.
- **Your own AI provider.** OpenAI, Anthropic, Google Gemini, OpenRouter and BeatAPI (Web only), or a model on your own machine (Ollama, llama.cpp, PocketPal). Every call needs your approval.
- **Notes and to-dos.** Round to-dos with an agenda switch, links inserted with tracking removed, numbered lists, 12–48 pt and imported fonts.
- **Two-track OCR, the caged `/code` command, @ references, a to-confirm inbox.** The core app opens offline after one visit (about 3 MB).

### Security
- Sync (Beta) is end-to-end encrypted: AES-256-GCM per record, PBKDF2-HMAC-SHA-256 at 600,000 iterations for the passphrase, a recovery key shown once. See [SECURITY.md](SECURITY.md).
- The website runs under a strict Content Security Policy with no outside requests.

---

# 更新日誌（繁體中文）

Toolowner 體驗版（https://app.toolowner.com）已上線的內容，由新到舊。每一項都附上邊界；標了 **Beta** 的仍在實機驗證。完整清單請見[全部功能](https://toolowner.com/features)。

## 2026 年 12 月 19 日

### 新增
- **「已沉澱」搜尋：<kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd> 一次找遍。** 面板多了「全部／已沉澱」切換。「已沉澱」一次搜尋 My Note、收藏、工具庫與工作室，不含對話紀錄；上鎖的項目只比對標題，不顯示摘錄、連結或標籤。
- **搜尋與對話不洩漏私密行。** 以 `!!` 開頭的防窺行與 `{{secret:}}` 內嵌機密，在建立索引之前就先移除，筆記與對話內容都一樣，所以不會被比對到，也不會出現在結果摘錄中。詳見 [SECURITY.md](SECURITY.md)。
- **遠端 MCP：Agent 標籤與工具篩選。** Token 可以加上 Agent 名稱，清單會顯示每個 Agent 與它的權限範圍，仍然各自撤銷；收件匣草稿也會標明來源 Agent。Token 可用的工具超過 16 個時，清單只先提供一個唯讀的 `find_tools`，回傳最多 8 個符合需求、且在該 Token 權限範圍內的工具定義（只比對字詞，不呼叫任何模型）；目前四個工具不會進入這個模式。
- **收藏分類置頂分級。** Free 1 個、Pro 3 個，Beta 階段所有人 3 個。Beta 結束後，既有超額的置頂不會被自動取消，只是不能再新增。見[方案與配額](https://toolowner.com/docs/plans.html)。
- **編輯器與手機版打磨。** 編輯時標題只顯示一次；浮動工具列拖曳時不會超出欄位或蓋住側邊欄；Aa 面板留在視窗內；360px 的手機版面也一併校準。

### 安全
- **私密行不進搜尋。** `!!` 防窺行只是畫面上的遮蓋，不是加密：文字仍在筆記裡；要加密整篇筆記請用密碼鎖。比對規則是 `!!` 開頭與 `{{secret:}}` 語法。
- **「已沉澱」不讀對話紀錄，上鎖的項目只比對標題。**

## 2026 年 12 月 18 日

### 新增
- **Beta 全功能開放，早鳥支持方案開放中。** Beta 期間所有功能免費體驗；早鳥支持方案同步開放，沒有倒數截止；價格與條件在購買前都會先顯示。內容見[方案頁](https://toolowner.com/docs/plans.html)。
- **Chat 四層導航與嚴格本機模式。** 輸入時即時出現意圖預覽藥丸，先告訴你這句話會走哪一層：本機 0 Token、零追蹤的 Deep Link（或你自己的 Search API），或 AI 對話。嚴格本機模式只回答你的筆記：查無依據標 `UNKNOWN`，筆記互相矛盾標 `CONFLICT`。只有在值得存成 `/指令` 時才會輕輕提示，由你決定。
- **容量與筆記升級。** 本機加密備份與 BYOS 先 gzip 壓縮再加密，文字內容體積縮小約 6.5×–34×；本機 OPFS 分冷熱兩層存放。空白頁一鍵放入範例，My Note 的「溫故知新」會提醒你回看舊筆記。
- **Telegram 入口。** Telegram Mini App 與 Inbox 收集入口：在 Telegram 裡把文字與連結送進 Toolowner 的收件匣。Inbox Bot 屬於 Pro（Beta 期間全功能開放）。

### 安全
- **MCP 最小權限閘門。** MCP Profiles 預設是「唯讀研究」這組最小權限，要更多權限由你自己加。每次審批前先給一段摘要：送往哪裡、哪些內容會離開本機、事後能不能復原。
- **Telegram 不是端對端加密。** 訊息會經過 Telegram。詳見 [SECURITY.md](SECURITY.md)。

## 2026 年 12 月 7 日

### 新增
- **Chat 回覆存成 `/指令`，跑偏時一鍵自癒回寫。** 可重複的任務 3 秒存成 `[0T]`（本機範本，0 Token）或 `[AI]`（精簡指令）斜線指令，本體就是 My Note 裡的一則筆記；輸入 `/` 就列出。跑偏時按一下請 AI 提出修正，你按下才寫回同一則指令。
- **個人連結名片升級。** 頭像、每條連結的 Emoji、自動深淺色，並在本機畫出 1200×630 的 OG 封面圖。匯出單檔 `index.html`，或自架包 `.zip`（含 `links.json` 與 `/go/:slug` 轉址）。
- **收藏夾總覽、長按拖曳排序、一鍵複製連結。** Raindrop 式的收藏夾總覽，數量一眼看清，可新增、改名、移除分類（書籤不刪）；清單長按約 0.3 秒即可拖曳排序，順序隨加密同步；每筆收藏都能一鍵複製完整網址。

### 安全
- **上鎖筆記一律不列為指令**，AI 提出的修正要你按下才寫回。
- **連結名片的轉址不記 IP、不設 Cookie。**

## 2026 年 12 月 6 日

### 新增
- **即時無感的跨裝置同步（Beta）。** 手機改完，電腦約 1–2 秒內自動靜默更新；編輯中的內容不會被覆蓋。

### 安全
- **喚醒訊號不含任何內容。** 只有兩個欄位：隨機的裝置代號與時間，頻道名稱由同步金鑰衍生；沒有內容、Email 或帳號 ID。詳見 [SECURITY.md](SECURITY.md)。

## 2026 年 12 月 5 日（第三輪）

### 新增
- **漸進式沉澱：任務藍圖與跨 Agent 打包。** My Note 裡的步驟標成 `## [AI]` 或 `## [0T]`，Chat 藍圖抽屜把穩定的結果沉澱成 0 Token，再打包成 Prompt Pack、`SKILL.md` 或 Remote MCP 任務卡交給外部 Agent。可自選 xAI（Grok）。
- **收藏封面縮圖與列上快捷鈕。** 存入時經 Toolowner 自家代理抓一次封面，存成這台裝置上的 WebP；圖示最後退回 `/favicon.ico`，可重新抓取。清單列右側有 ✎ ／ ↗，格狀卡片沒有封面也等高對齊。
- **My Note：先建 0 篇的標籤，安全刪除標籤。** 「全部標籤」抽屜的 **+** 可先建立還沒有筆記的標籤；在 ✎ 面板內刪除，只從未上鎖筆記移除標籤，筆記本身不刪。
- **私人 LINE 收件 Bot 與 Instagram 乾淨擷取。** 自架的 Cloudflare Worker 範本把傳給自己 LINE 官方帳號的文字與連結變成收件匣草稿。Chrome 擴充功能乾淨擷取 Instagram 貼文，不新增權限。見 [docs/setup/](docs/setup/README.md)。

### 安全
- **打包一律排除上鎖筆記，並先遮蔽私密行。** 打包是固定模板、不呼叫任何模型；`!!` 防窺行與 `{{secret:}}` 先遮蔽，再去除金鑰、Email、你電腦上的路徑與不可見字元。匯出前顯示全文與刻意高估的 Token 數，不會自己送出。
- **xAI 只放行 `https://api.x.ai`。** 金鑰只在這台裝置，不同步；每次呼叫照樣遮罩與核准。
- **收藏封面：瀏覽時 0 第三方請求。** 瀏覽時顯示的是本機的 `blob:` 圖片。
- **LINE 橋接只寫入你的收件匣**，每則訊息都要通過驗簽與白名單，且不是端對端加密（訊息會經過 LINE）。

## 2026 年 12 月 4–5 日（第二輪）

### 新增
- **Remote MCP 端點，給你自己的 AI 工具（預設關閉）。** 開啟後可產生一組限權的 Bearer Token，只顯示一次。它只提供四個工具：`search_notes`、`get_note`、`search_bookmarks`、`create_inbox_note`，沒有任何刪除工具；上鎖的筆記一律排除。支援 Claude Code、Claude Desktop／Cursor 與 OpenAI Responses API；不支援 OAuth 網頁連接器。
- **書籤規則、自訂視圖與 RSS 來源可選擇同步（各自預設關閉）。** 設定頁各有獨立開關。只同步規則、視圖與訂閱來源本身，和其他項目一樣端對端加密；文章快取與金鑰不同步。
- **自備雲端空間存放備份（BYOS）。** **設定 › 備份與還原** 可上傳到 WebDAV 或 S3 相容的儲存桶，S3 請求在瀏覽器內以 Web Crypto 完成 SigV4 簽章。只上傳 AES-256-GCM 加密過的備份、只走 HTTPS，儲存空間的憑證只存在這台裝置。照實說：網頁版的嚴格 Content-Security-Policy 會擋下不在允許清單上的主機，所以端點必須先列入允許清單；搭配擴充功能或指定端點使用是之後的事。
- **My Note 內嵌圖片，Google Keep 連圖一起匯入。** 可貼上、拖放或按按鈕把圖片放進筆記，Keep 匯入也會帶入圖片。每張圖在你的裝置上縮到長邊最多 1600px 並轉成 WebP；SVG 一律拒收。圖片存在這台裝置的 IndexedDB，相同的圖只存一份；開啟同步後，先在裝置上加密，再經私有 R2 存放。
- **My Note：來源標記與有效期限（Valid Until）。** 筆記可以記下來源與 Valid Until 日期；過了日期，這篇筆記的排序會自動往後，不會被刪除。
- **My Note：雙擊進入編輯。** 閱讀模式下雙擊（手機上快點兩下）就進入編輯；點連結、待辦或圖片時照舊，不會誤觸。
- **My Note：分塊上移／下移。** 分塊模式可把一張分塊卡片上移或下移，每一塊的內容一字不變。
- **My Note：全部標籤總覽。** 標籤列最左側的按鈕打開抽屜：列出每個標籤與筆記篇數，可切換置頂、批次重新命名；上鎖的筆記保留原本的標籤。

### 安全
- **Remote MCP：限權、可撤銷，取捨照實說。** Token 只以雜湊保存、只顯示一次，只能使用上述四個工具。關閉端點或撤銷 Token，伺服器上的副本就會清空。開啟期間，工具讀取的投影（包含你未上鎖的筆記）以明文存在伺服器上：這部分不在端對端加密的範圍內。上鎖筆記永遠不會進入投影。詳見 [SECURITY.md](SECURITY.md#remote-mcp-端點預設關閉)。
- **私有 R2：單帳號上限與自動清理。** 每個帳號在私有 R2 預設上限 50 MiB，防止濫用。筆記更新或重置雲端副本時，舊的 blob 會在背景清掉；伺服器也會定期清理過期的刪除標記（tombstone）。
- **筆記內的圖片。** SVG 一律拒收，每張圖都在你的裝置上重新編碼成 WebP，同步時只以密文經私有 R2 傳送。
- **BYOS 只上傳密文。** 未加密的備份無法送到你的空間，`http://` 端點一律拒絕，憑證不同步也不上傳。

## 2026 年 12 月 4 日

### 新增
- **掃 QR 配對，不必輸入同步密碼（Beta）。** 在已解鎖、已核准的裝置按「顯示配對碼」，QR 連結會在 `#` 之後多帶一把 256-bit 一次性金鑰（`#pair=<碼>&k=<金鑰>`）。新手機登入同一帳號、掃碼按「**配對**」，就開始同步，不必輸入同步密碼。手動輸入 8 碼的流程不變：這組碼不含金鑰，新裝置仍先輸入同步密碼。掃碼過程中任何一步失敗（金鑰錯、資料被換、伺服器尚未更新），裝置仍已核准，畫面改為請你輸入同步密碼完成。
- **My Note「筆記連結總表」。** 把所有未上鎖筆記裡寫過的網址列成一張表，新筆記在前。可即時搜尋網址、網域、上下文與筆記標題；每個連結可開新分頁、回到原筆記，或存入收藏（已收過的會標示）。從 My Note 標題列的連結圖示（手機在工具列）打開，或在 <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>K</kbd> 輸入「連結」。上鎖的筆記整篇略過，只列 http(s) 網址。在你的裝置上整理，0 Token；不新增快捷鍵，<kbd>Ctrl</kbd>+<kbd>L</kbd> 照舊屬於瀏覽器。
- **Chrome 擴充功能：X、GitHub、小紅書乾淨擷取。** 不必選取文字，在頁面上按右鍵選「**傳送到網頁版 My Note**」：X 貼文、GitHub 的 Repo 與 Issue／PR、小紅書筆記會整理成有結構的 Markdown；其他頁面照舊存標題與描述。連結會去掉分享追蹤參數，`javascript:`、`vbscript:`、`data:` 連結一律擋下。含密碼或付款欄位的頁面完全不讀取。只讀你按右鍵的那個分頁，讀取與整理不發出任何網路請求，擴充功能的權限沒有改變。

- **同步更省流量，新裝置先看到近期筆記。** 推送完成後，裝置不再把剛送出的紀錄下載、解密一遍；只有在伺服器的序號證明這段期間沒有別台寫入時才略過，否則照常拉取，不會漏掉。新裝置第一次同步先顯示最近 30 筆，較舊的歷史在背景分段補齊；每段都存檔，關掉分頁或斷線後從中斷處接續。排序只用伺服器本來就看得到的序號，不新增欄位、不讀密文。
- **Chrome 擴充功能：右鍵選單改名為「傳送至 Toolowner」。** 頂層選單與其中的「詢問 Toolowner」不再使用舊名，底下的其他項目不變。
### 安全
- **QR 裡的金鑰不會到伺服器。** 瀏覽器不會送出 `#` 之後的內容，所以這把一次性金鑰不進任何請求、Referer 或存取紀錄；新裝置讀到後立刻從網址列移除，只暫存在該分頁 5 分鐘。伺服器只收到用它經 HKDF-SHA-256 衍生的金鑰、以 AES-256-GCM 加密過的保險庫金鑰（隨機 96-bit IV，附帶資料綁定帳號與配對碼雜湊），跟著配對碼存放：5 分鐘到期、兌換即刪除、錯 5 次作廢。沒有一次性金鑰，伺服器解不開，也偽造不出能通過驗證的替代密文。
- **取捨，照實說。** 保險庫金鑰在裝置上不可匯出，所以每台已解鎖的裝置現在會用一把不可匯出的本機金鑰，把它封存一份在本機，只在顯示配對碼時短暫打開，登出或裝置被移除時刪除。在已解鎖的裝置上，能在頁面執行惡意腳本的人原本就能讀到那裡的同步資料，現在也能把金鑰原文帶走。這次更新前解鎖、之後還沒重新解鎖的裝置，會先顯示舊版 QR（仍要輸入同步密碼）。詳見 [SECURITY.md](SECURITY.md#端對端加密同步beta)。
- **內建工作流改用正式金鑰簽章。** 工作流導航的內建清單改用正式金鑰簽章，公開指紋 `608E·5E8C`，不再使用測試金鑰。App 檢查它的方式和檢查匯入的工作流包相同（簽章、每一項的雜湊、步驟必須在裝置自己的步驟表內），簽章者不符就略過。內建流程上會顯示這個指紋。
- **大檔密文改存私有 R2。** 加密後超過 16 KiB 的同步紀錄存到私有的 Cloudflare R2 儲存桶（單筆上限 4 MiB），資料庫只留一個小指標。上傳前先在你的裝置上加密；R2 只看到密文、它的大小與 SHA-256，看不到內容或檔名。上傳與讀取都需要你的登入，伺服器驗證後才決定存放位置。讀回時先驗 SHA-256，再驗 AES-256-GCM 標籤（綁定使用者、類別與記錄 ID）；任何一步不符，這次拉取就停下，不跳過、不套用。R2 沒有設定或上傳失敗時，紀錄照舊整筆存在資料庫。
- **資料庫權限全面稽核，被撤銷的裝置綁定登入。** 每張資料表的 RLS 與每支函式的權限，都在真實 PostgreSQL 上以「持有有效登入的攻擊者」逐一實測。唯一可利用的問題已修好：被撤銷但仍登入的裝置，原本能用同帳號其他已核准裝置的 id 繼續同步，甚至清空雲端副本；現在每台裝置與建立它的登入綁在一起。撤銷仍不會換鑰：被撤銷的裝置留著它已經下載的內容。詳見 [SECURITY.md](SECURITY.md#端對端加密同步beta)。

## 2026 年 12 月 3 日

### 新增
- **正式網域。** 官網改為 https://toolowner.com，網頁版改為 https://app.toolowner.com。聯絡信箱：support@toolowner.com。
- **伴侶 CLI v1.0.0 上架 npm。** `npm install -g toolowner`（Node.js 22.18 以上，零相依、不發出任何網路請求）。同一份建置也在 GitHub Releases（標籤 `cli-v1.0.0`），提供 `.tgz`、`.tar.gz` 與 `.zip`，可用 `SHA256SUMS.txt` 核對。內容只有 CLI 與它呼叫的本機函式（My Note 分塊與算式、連結名片、guard 脫敏、undo receipt），不含同步、雲端、金鑰或 App 程式碼。請見 [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md)。
- **設定頂部的「跨裝置與備份」。** 一張卡、三種需求：「隨時自動同步」（筆記、收藏、剪貼簿，端對端加密）、「臨時同區網互傳」（免帳號，點對點直傳，不經伺服器）、「離線封存帶走」（`.zip`／`.json` 加密檔）。點了直接到帳號頁或 **設定 › 備份與還原** 的對應區段；背後沒有新功能，只是更好找。
- **兩組密碼並排說清楚。** **設定 › 隱私與安全**、同步密碼與解鎖畫面都白話對照：**主密碼（本機保險庫）** 是選用的，鎖住這台裝置上的資料、每次在這台裝置開啟時輸入；**同步密碼** 加密送上雲端的資料，每台新裝置第一次連上時輸入一次。兩組各自獨立，加密方式與金鑰流程都沒有改變。
- **手機記下、電腦接手的溫和提醒。** 在手機上、尚未開啟同步，而且剛新增筆記或完成拍照辨識時，底部分頁上方出現一行「已存在這支裝置；開啟加密同步即可在電腦直接接手」。每次造訪最多一次，按「知道了」就永久關閉；安裝提示優先，不遮住任何內容。
- **My Note 行動版。** 整頁模式的輔助區（目錄、算式／防窺／`.ics` 等常用工具、相關舊筆記）也和分塊模式一樣收進一列：768px 以下預設收起、較寬的螢幕展開，切換模式時保持。360px 下整頁的編輯區從 319px 增加到 473px。標籤列改為一行橫向滑動；「轉譯為 Agent 格式」移到「My Note」標題列右側。點工具列時不會再中途叫出手機鍵盤工具列。

### 安全
- **同步先壓縮再加密（Beta）。** 512 位元組以上的紀錄，先在你的裝置上用瀏覽器內建的 `CompressionStream` 以 gzip 壓縮、確定變小才用，再照舊以 AES-256-GCM 加密。實測密文依內容小約 2–6 倍（中文 Markdown 約 2 倍、JSON 約 6 倍），較小的紀錄不變。「已壓縮」的標記在加密與驗證範圍內。先前的紀錄免遷移照常開啟；尚未更新的舊版裝置會先略過壓縮紀錄（不誤讀、不寫壞），更新後即可讀取。解壓一超過單筆上限 4 MiB 就中止，防止惡意紀錄耗盡記憶體。不新增任何相依套件。
- **本機資料不被輕易清除。** 網頁版會向瀏覽器請求一次持久保存（`navigator.storage.persist()`），不跳任何視窗；結果只出現在「複製除錯資訊」的 `Storage:` 一行。瀏覽器可以不答應，自己清除網站資料時仍會刪除，請定期建立加密備份。
- **網頁版安全標頭。** https://app.toolowner.com 新增 `Strict-Transport-Security: max-age=31536000; includeSubDomains`、關閉相機、定位、付款、USB、序列埠、HID、MIDI、螢幕擷取與 browsing-topics 的 `Permissions-Policy`（麥克風保留給語音輸入），以及 `X-Robots-Tag: noindex, nofollow`；原有的 CSP、`X-Frame-Options: DENY`、`Referrer-Policy: no-referrer` 與 `nosniff` 照舊。
- **修正視覺化編輯器預覽。** 頁面把腳本放在 `<head>` 之前（或把 `<head>` 藏在註解、屬性裡）時，腳本可能比預覽的政策先執行。現在政策一律插在頁面任何標記之前；匯出的頁面內容不變。

## 2026 年 12 月 2 日

### 新增
- **區網直傳改用一組 6 碼配對（Beta）。** 傳送端顯示配對碼（`XXX-XXX`，5 分鐘有效）與它的 QR；接收端輸入或掃描就立即加入，不必再手動複製 Offer／Answer。畫面直接寫明：只轉發加密過的握手，檔案從不經過伺服器。
- **保留手動交換作為無外網備援。** 「手動交換連線碼（無外網備援）」收在配對碼下方；中繼無法使用時，提示列可一鍵展開。
- **My Note：手機上的分塊工具可收起。** 分塊模式的算式與防窺、提醒、目錄、相關筆記與「AI 整理這一塊」收進一列，768px 以下預設收起、較寬的螢幕預設展開。360px 下編輯區從 230px 增加到 404px；「上一塊 · 全部 · 下一塊」始終可見，收起時正在執行的 AI 整理也不會中斷。

### 安全
- **中繼看不到明文，也不保存任何東西。** 配對碼先以 PBKDF2-SHA-256（15 萬次）延展，再用 HKDF 分別衍生不透明的頻道名稱與握手用的 AES-256-GCM 金鑰，每則訊息使用新的 IV。中繼是即時廣播，沒有資料表、不儲存；兩端連上、取消或逾時就立即離開。檔案仍只走區網 DataChannel，沿用原本的 ECDH + AES-256-GCM 金鑰。
- **限制直接說。** 6 碼只有一百萬種組合，能監看中繼的人可以在 5 分鐘內離線嘗試；PBKDF2 只能讓它變慢，不能排除。需要更強保證時請用手動交換。

## 2026 年 12 月 1 日

### 新增
- **用 QR 或一次性配對碼加入新裝置（Beta）。** 已核准的裝置按「顯示配對碼」，畫面出現短連結 QR 與同一組 8 碼配對碼（`XXXX-XXXX`，5 分鐘倒數，可複製）。等待中的裝置開啟連結按一次「配對」，或貼上配對碼（空白、連字號、全形字都可以）。原本的核准連結保留在「進階模式」。
- **手機相機讀得到的 QR。** 每種主題都是純白底、黑色模組，四格留白、M 級容錯，至少 200px。
- **裝置與同步不再默默失敗。** 核准、移除與「立即同步」會顯示處理中、15 秒逾時，失敗時說明原因（離線、登入過期、裝置未核准、裝置數已達上限、空間不足）與下一步。
- **手機採集，電腦接手。** 開啟同步後，手機上採集的內容（OCR 文字、分享的連結、速記）在電腦上可以直接接著寫；電腦存的長文，手機上也讀得到。「同步內容」可逐項勾選，「全部開啟」不含剪貼簿。
- **更安靜的工作區。** 統一主色與頁面標題、手機首屏四個簡單的起始任務、桌面版的釘選鈕在滑過時才出現。

### 安全
- **配對碼只存雜湊、用一次即失效、錯誤鎖定。** 伺服器只存綁定帳號的 SHA-256 雜湊，每個帳號同時只有一組有效的碼；以伺服器時間 5 分鐘到期，正確使用一次即刪除，錯 5 次作廢。QR 連結中的碼放在 `#` 之後，瀏覽器不會送出，頁面讀到後立即從網址列移除。
- **沒有任何金鑰移動。** 新裝置在這之前已用你的同步密碼解開保險庫金鑰；配對碼只代替「按下核准」。

## 2026 年 11 月 30 日

### 新增
- **My Note：保留閱讀位置。** 從正在閱讀的筆記按「編輯」，或從預覽回到寫作，游標會停在你正在讀的那一段開頭。
- **分享到收藏。** 在 Android 其他 App 分享的連結會存進收藏（只收 http／https）；已經存過的連結會直接打開原本那張卡片，不會重複。

## 2026 年 11 月 29 日

### 新增
- **單篇筆記與收藏的密碼鎖。** 設定密碼後，內文以 AES-256-GCM 封存（PBKDF2-HMAC-SHA-256 迭代 600,000 次，每次都有新的 salt 與 IV）。你選的標題、標籤、顏色、釘選與日期仍看得到；內文不會以明文出現在搜尋、AI、匯出與同步裡。密碼不會存放在任何地方，忘記無法復原。
- **Google Keep 匯入。** Takeout 的 `.zip` 或 `.json`：標題、內文、核取清單（轉成待辦）、標籤、釘選、建立時間與顏色，匯入前先預覽新增、重複與略過的數量。垃圾桶裡的筆記不匯入；圖片暫不匯入。
- **收藏成為獨立分頁。** 貼上連結即可存下可閱讀的快照，支援分類與標籤、自動標籤規則、動態收藏集、Raindrop／RSS／OPML 匯入匯出，以及含圖片的完整備份。
- **巢狀待辦**，全部完成的群組收進「(N) 已完成項目」。

## 2026 年 11 月 28 日

### 新增
- **My Note「AI 整理此區塊」。** 分塊模式下，可用你自己的 AI 整理目前開啟的這一塊。只送出這一塊、不送整篇筆記，並經過與所有外部呼叫相同的可逆佔位符、單次預算、請求上限與核准卡，每一批各自核准。結果先顯示，按「套用至此區塊」才寫回，可一步復原。
- **慢模型自動改小批次。** 長區塊或思考模型逾時、回覆被截斷時，剩下的內容自動減半分批送出（最小 500 字），並在你的裝置上為該模型記住合適的大小（不同步）。
- **回答附上出處。** 用 `@` 引用筆記後得到的回答，下方附「筆記 › 區塊」淡色膠囊，點一下就在 My Note 打開那則筆記的那一塊。出處只由本機比對你真正引用的筆記行與目前存在的筆記決定，不採信模型寫的標題或 ID。
- **限時加密膠囊。** 筆記的分享面板可存成加密 `.html`：設定密碼與選填有效期限（24 小時、7 天、30 天或不限期）。任何瀏覽器離線就能開啟、零網路請求；到期後顯示「此分享已過期」，不呈現任何原文。文字工具的加密膠囊也有同樣的選項。

### 安全
- **到期時間封在密文裡。** 與筆記一起用 AES-256-GCM 加密，改動或移除都會讓認證標籤驗證失敗；把檔案改標成舊版本也照樣檢查。限制：檢查在讀者的瀏覽器、依讀者的時鐘進行；持有密碼又改寫頁面或調回時鐘的人仍可讀取。這是「到期不再顯示」，不是遠端刪除。
- **膠囊頁的深色模式。** 解密卡片在深色主題下不再變成白底配淺色字。

## 2026 年 11 月 27 日

### 新增
- **My Note 排序搜尋與第三方匯入。** 搜尋依 BM25 相關度排序，日期與代碼（`2026-11-27`、`A-102`）保持完整；可匯入 Obsidian、Notion 與 Evernote 的匯出檔，全在你的裝置上解析。
- **轉繁簡與亂碼救援。** Aa 面板用本機固定字表轉換整篇或選取（0 Token、一步復原），不動程式碼、網址與 `{{…}}`；Big5／GBK 舊檔自動以正確編碼讀取，只用瀏覽器內建的 TextDecoder。
- **偵測本機 AI 與請求次數上限。** 設定 › AI 只在你按下時，詢問 App 已允許的回環位址（11434、8080、20128）；自備金鑰的外部 AI 可設每日／每月最多請求次數，到達上限就停在核准卡前。
- **情報聚簇、OPML 與來源健康。** 多個來源報導同一件事時折成一張卡，一手來源在前。OPML 匯入只讀 `<outline>`，拒絕任何 DOCTYPE／ENTITY，只收 http／https；超過 10 個訂閱上限時讓你勾選要留哪些。匯出為完整跳脫的標準 `.opml`。連續失敗的來源以指數退避休息（15 分鐘起、倍增、上限 24 小時），低調顯示狀態標籤並可「立即重試」，不拖慢正常的來源。
- **#4 元素選取器與「加入筆記分塊」。** 視覺編輯器裡點選的區塊，從它的 HTML 字串轉成乾淨的 Markdown 存進 My Note（不執行頁面腳本）。情報可附加成既有筆記底部的 `## 標題` 新區塊，原有文字一字不動。
- **宣告式 JSON 外掛。** 在設定 › 外掛新增或匯入 JSON 設定檔：快捷片段（自訂 `/` 指令插入固定 Markdown）或文字規則（固定字詞或受限正規表示式，套用到選取或全文，一步復原）。外掛只是資料：欄位白名單、16 KB、最多 30 個片段或 50 條規則，含腳本的欄位一律拒絕，可能失控的正規表示式（巢狀量詞、回溯參照、環視）在儲存前就擋下，每次執行 1 秒後強制終止。

### 安全
- **JSON 外掛不能執行程式碼。** 沒有 `eval`、`new Function` 或動態載入腳本：設定檔儲存前逐欄檢查、每次讀取再檢查一次，正規表示式先通過靜態複雜度檢查才編譯；規則在獨立的 Worker 執行（關閉網路與儲存），1 秒後強制終止。
- **OPML 不交給 XML 解析器。** 訂閱清單以純文字讀取：拒絕 DOCTYPE／ENTITY 宣告（沒有外部實體、沒有實體展開），只解碼五個 XML 實體與數字參照，只保留不含帳號密碼的 http／https 網址。

## 2026 年 11 月 25 日

### 新增
- **My Note 整頁與分塊（電子書）模式。** 長筆記依 `##`／`###` 標題與 `---` 分隔線切成編號區塊卡片；打開一塊就在同一個編輯器裡寫（算式與防窺行照常運作），用「上一塊 · 所有區塊 · 下一塊」翻頁。預設為整頁，選擇記在本機。筆記仍是同一份 Markdown：同步、加密、目錄與 `.md` 匯出都不變。
- **My Note 標籤收合成一行。** 顯示第一個標籤與「+N」及箭頭；點箭頭展開全部標籤與可套用的常用標籤。
- **失敗後會冷卻的備用路線（自備 API 金鑰）。** 429：至少 60 秒（或依 Retry-After）；伺服器錯誤或逾時：30 秒，連續失敗加倍、最多 5 分鐘；成功一次即解除。逾時現在也會轉到下一條備用。只改變你核准過的路線順序。設定會顯示由誰回答、哪條路線冷卻中。
- **OmniRoute 閘道（僅 Web 版）。** 你自己電腦上的閘道 `http://localhost:20128/v1`。它會轉送到雲端，所以和任何外部 AI 一樣逐次遮罩、逐次核准。
- **AI 上下文的版本紀錄。** 附加到對話的內容最多保留 20 版，只在本機：任一版都能與畫面比對、手動存一版、還原此版本（會先保留目前內容）。不同步；設定主密碼後以主密碼加密。
- **給 Agent 用的伴侶 CLI，v1 規格。** `toolowner note split / join / eval`、`card build`、`guard scan` 與 `undo`，離線執行，支援 `--usage`、`--schema`、`--dry-run`、`--output-format json`，結束碼 0／1／2，每次寫檔都留下可復原的 receipt。請見 [SKILL.md](SKILL.md) 與 [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md)。

### 安全性
- **送外部 AI 前的可逆佔位符。** 金鑰與 Token、My Note 防窺行、Email、路徑與（開啟遮罩時的）電話，在核准卡與請求中（包含欄位）都變成 `{{SECRET_n}}`、`{{EMAIL_n}}`、`{{PATH_n}}`、`{{PHONE_n}}`。回覆在本機還原，對照表隨即從記憶體清空，不儲存、不記錄、不同步。
- **每次重算的風險分級。** Tier 0（唯讀）、Tier 1（本機寫入，並檢查路徑：不得含 `..`、絕對路徑、`~`、磁碟代號、URL scheme 或 NUL）、Tier 2（會送出、刪除或呼叫服務商：一律等你確認）。
- **有上限的重試。** 回覆格式不符時最多再要一次，仍不符就標示為未通過校驗、不套用。
- **防護記錄。** 設定 › 隱私列出最近 50 次外部 AI 呼叫，只有計數，不同步，點兩下即可清除。

## 2026 年 11 月

### 新增
- **My Note 黑科技。** 算式行（`1200 + 350*2 =`、`=SUM(ABOVE)`）、防窺行（`!!` 開頭的行先遮住，點一下才顯示，5 秒後再遮回）、長筆記的章節目錄、待辦的行事曆提醒（.ics）與相關舊筆記。全在本機、0 Token，可在設定 › 資料逐項開關。
- **區域網路直傳（Beta）。** 同一網段的兩台裝置用一次性 6 碼配對與 QR Code，以 WebRTC 直接傳檔，再加一層 AES-256-GCM 並驗證 SHA-256。單檔 50 MB，不經過伺服器，也不使用 STUN／TURN，因此訪客網路或 AP 隔離時可能連不上。
- **早鳥邀請。** 在帳號頁分享邀請連結或 QR Code；好友完成同步設定後，你得 +30、好友得 +15 早鳥積分。邀請碼可以自訂一次。
- **個人連結名片。** 模板工作室用名稱、一句話與 3–8 個連結做出 Link-in-Bio 頁，提供暖白紙感與深墨極簡兩種主題，存成一個不含任何程式碼、所有輸入都經過轉義的靜態 `.html`。
- **模板工作室。** 程式碼模板、Skill、你自己的模型與釘選的微應用集中在一頁；視覺化網頁編輯器；打開時不執行任何程式的純靜態微應用。
- **更多本機工具。** 加密膠囊、浮水印、去陰影掃描與長截圖；情報訂閱在本機解析。
- **舊裝置全遺失時的兩條復原路。** 用復原金鑰接管（連續錯 5 次鎖一小時），或清除雲端副本重新開始。
- **你自己的 AI 服務商。** OpenAI、Anthropic、Google Gemini、OpenRouter 與 BeatAPI（僅 Web 版），或你自己電腦上的模型（Ollama、llama.cpp、PocketPal）。每一次呼叫都要你核准。
- **筆記與待辦。** 回合待辦與議程開關、插入連結時自動移除追蹤參數、編號清單、12–48 pt 與匯入字型。
- **雙軌 OCR、鐵籠 `/code` 指令、@ 引用、待確認收件匣。** 開過一次後，核心 App 離線也能打開（約 3 MB）。

### 安全性
- 同步（Beta）採端對端加密：每筆記錄 AES-256-GCM、同步密碼以 PBKDF2-HMAC-SHA-256 迭代 600,000 次、復原金鑰只顯示一次。詳見 [SECURITY.md](SECURITY.md)。
- 官網在嚴格的內容安全政策（CSP）下執行，不發出任何外部請求。
