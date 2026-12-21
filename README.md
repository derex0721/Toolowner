<div align="center">

<a href="https://toolowner.com">
  <img src="https://toolowner.com/icons/icon-192.png" width="96" height="96" alt="Toolowner">
</a>

<h1>Toolowner</h1>

<p><b>Less AI. Better System.</b><br>
A local-first personal capability layer: tools, notes and chat in one private workspace,<br>with outside AI only for the gaps it truly needs to fill.</p>

<p>
  <b>English</b> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p>
  <a href="https://toolowner.com"><img alt="Website" src="https://img.shields.io/badge/website-toolowner.com-1B1E1C?style=flat-square"></a>
  <a href="https://app.toolowner.com"><img alt="Try the web app" src="https://img.shields.io/badge/web%20app-try%20it-2E6A4E?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: proprietary" src="https://img.shields.io/badge/license-proprietary-675E56?style=flat-square"></a>
  <a href="SECURITY.md"><img alt="End-to-end encrypted sync" src="https://img.shields.io/badge/sync-AES--256--GCM%20E2EE-4A33B3?style=flat-square"></a>
  <a href="https://buymeacoffee.com/derexlee"><img alt="Buy me a coffee" src="https://img.shields.io/badge/support-buy%20me%20a%20coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=1B1E1C"></a>
</p>

<p>
  <a href="https://toolowner.com"><b>Website →</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://app.toolowner.com"><b>Open the web app: sign in or use an invite link →</b></a>
</p>

</div>

---

> [!IMPORTANT]
> **Toolowner is closed-source, proprietary software.** This repository does **not** contain the product's source code.
> It exists for the product overview, the [changelog](CHANGELOG.md), the [security policy](SECURITY.md) and community issue reports.
> See [LICENSE](LICENSE).

## Start here

| | |
| --- | --- |
| 🌐 **Website** | [toolowner.com](https://toolowner.com) |
| 📚 **Docs** (Traditional Chinese) | [toolowner.com/docs](https://toolowner.com/docs/) · [Plans & quotas](https://toolowner.com/docs/plans.html) |
| 📘 **Product guide** (Traditional Chinese) | [docs/PRODUCT-GUIDE.md](docs/PRODUCT-GUIDE.md): getting started, every workspace, cross-device scenarios, FAQ |
| 🔒 **Security** | [Security & privacy whitepaper](https://toolowner.com/security) · [SECURITY.md](SECURITY.md) |
| 🤖 **For agents** | [SKILL.md](SKILL.md) · [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md) |
| 🧩 **Install for agents** | Claude Code `/plugin marketplace add derex0721/Toolowner` · Cursor · Codex · Gemini CLI · manual `npx skills add derex0721/Toolowner --full-depth`. Each command: [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md#install-the-skills) |
| 🔌 **Setup guides** (Traditional Chinese) | [docs/setup/](docs/setup/README.md): Remote MCP tokens and clients, LINE and Telegram write-only inbox Workers |
| 📝 **What's new** | [CHANGELOG.md](CHANGELOG.md) |
| ✉️ **Contact** | [support@toolowner.com](mailto:support@toolowner.com) |

## Why Toolowner

Most AI tools send everything to a server and bill you per request. Toolowner does the opposite: whatever your device can work out with fixed rules, it does locally, for free, and offline. Outside AI is used only when you set it up yourself, and every call waits for your approval.

| | A typical cloud AI tool | Toolowner local tools |
| --- | --- | --- |
| **Your content** | Uploaded to their server | Stays on this device |
| **Each run** | A network request, billed by tokens | 0 requests · 0 tokens |
| **Result** | Can differ for the same text | Fixed rules: same input, same output |
| **Offline** | Stops working | Opens from scratch after one visit |

## What it does

**01 · Local first, sign in to begin.** Activate your account with a friend’s invite link, or simply sign in, then collect early-bird points and choose whether to turn on end-to-end encrypted sync. Tools run in your browser, and what you make stays on this device by default. If the device can do it, AI is not asked.

**02 · My Note that adds up, and covers up.** Write `1200 + 350*2 =` in a note and the answer is offered; `=SUM(ABOVE)` adds up the lines above. A line starting with `!!` stays covered until tapped, and covers itself again after 5 seconds. Two ways to read: **Page** (the whole note) or **Sections** (a long note split at its headings into numbered cards, read and written one section at a time, like an e-book). The note stays one Markdown text either way. Tags fold to one line. Chapters, a calendar reminder (.ics) for a to-do and related older notes are there too. On a phone, the section tools fold away to give the text the screen, and switching from reading to writing keeps your paragraph. A single note can be locked with a password (AES-256-GCM), and Google Keep exports import. All on the device, 0 tokens.

**03 · Capture on the phone, pick up on the computer.** Sync (Beta) is optional: content is sealed with AES-256-GCM on your device before it is uploaded, and the sync service only ever holds ciphertext of the records you sync. Photograph text (OCR on the device), save a shared link or jot a note on the phone, and keep writing on the computer; a long read saved at the desk is there on the phone. A new device joins with a plain white QR code or a one-time pairing code, and you tick which items sync. For a quick file between two devices on the same network, type a 6-digit code or scan its QR: the file goes peer to peer over WebRTC and never through a server, and the relay passes only an encrypted handshake (Beta).

**04 · Studio: static mini-apps and a personal link card.** Pin a page you made as a static mini-app that runs nothing when opened. Fill in a name and 3–8 links and save one `.html` link card with no code in it, to host wherever you like.

### New on 19 December 2026

- **“Saved” search: one box across tabs.** <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>K</kbd> now has an All / Saved switch. “Saved” searches My Note, Bookmarks, the tool library and the studio in one go, never chat history. Locked items match by title only, with no excerpt, link or tags.
- **Search and chat no longer leak private lines.** Lines starting with `!!` and inline `{{secret:}}` values are removed before search indexing, in notes and in chat alike, so they cannot be matched or shown in a result excerpt.
- **Pinned bookmark categories by plan.** Free 1, Pro 3, and 3 for everyone during Beta. When Beta ends, pins already over the limit are not removed automatically; you just cannot add more.
- **Remote MCP: agent labels and a tool filter.** A token can carry an agent name; the list shows each agent with its scopes, and each token is still revoked on its own. Inbox drafts name the agent that wrote them. Above a tool-count threshold, `find_tools` returns only the matching tool definitions that fit the token's scopes.
- **Editor and phone polish.** The title shows once while editing, the floating toolbar stays inside its column and clear of the side bar when dragged, the Aa panel stays inside the window, and the 360 px phone layout is tuned.

### New in mid-December 2026

- **Chat answers from what you already know first.** A question is looked up on the device across your unlocked notes, bookmarks, `/` commands and built-in tools at the same time (a free-lane race); a confident hit answers for about 0 tokens. Knowledge fades with a half-life (180 days for personal notes, 14 days for bookmarks and web-sourced docs, never cached for things that change), and the route you actually used is remembered as a hash, never as your sentence.
- **Cloud BYO replies, off by default.** Turn it on in Settings › AI and your own cloud AI answers what nothing on the device can, streamed, through the same placeholders → approval card → ledger path. Locked notes never reach the AI context. You can also add your own OpenAI-compatible endpoint: HTTPS, or HTTP only on this computer or a private network, behind the web app's strict exact-origin allow-list.
- **Think beside the AI, not behind it.** Branch a conversation from any message (the original stays as it was), press ⚡ Challenge or type `/counter` for the opposing view, and see "You wrote this in My Note" when an older note matches, found on the device for 0 tokens.
- **`/` commands from your replies.** Save a repeatable chat reply as a `/command`, kept as an ordinary note; `[0T]` commands rerun on the device for 0 tokens, and an AI-proposed repair is written back only when you tap it.
- **Long chats fold, drafts go to Studio.** Past 30 messages the earlier part folds into a rule-based digest (decisions, commands used, linked items) that you can expand; with a digest, a cloud reply sends the digest plus the latest turn. An HTML, code or link-heavy reply opens in Studio as an inert draft you can edit, preview, pin or bring back to Chat.
- **Voice that knows when you are done.** Chat dictation sends after 1.5 seconds of silence, measured on the device from loudness only; nothing is recorded. Stopping by hand never sends.
- **LINE and Telegram to your inbox.** Self-hosted, zero-dependency Cloudflare Workers forward text and links into your Toolowner inbox with a write-only token: they cannot read, change or delete a note, and store nothing. See [docs/setup/](docs/setup/README.md).
- **Remote MCP with three scopes.** Read notes, read bookmarks or write to the inbox, up to 10 tokens; a write-only token leaves no plaintext notes on the server.
- **Devices wake each other.** After a push, other unlocked devices pull within about 1–2 seconds. The wake-up signal carries only a random device code and a time, on a channel name derived from your sync key; never content.
- **Bookmark covers and custom tags.** Thumbnails are kept on the device and shown from local `blob:` URLs, so browsing makes no image request. Create tags before any note uses them, and delete a tag from its rename panel (locked notes are never touched).
- **Personal link card, upgraded.** Photo, emoji, automatic light and dark, an Open Graph cover drawn in the browser, and an optional self-host pack whose click log keeps no IP and sets no cookie.
- **Quieter details.** Time Machine is now **Snapshots** in English. Clearing the local workspace ends with a native slide-to-confirm (95 %, keyboard and screen-reader friendly), after the confirm word or passphrase. Still no ads, analytics or trackers.

### New in early December 2026

- **Remote MCP endpoint (off by default).** A scoped Bearer token, shown once and stored only as a hash, gives Claude Code, Claude Desktop / Cursor or the OpenAI Responses API four tools: search notes, get a note, search bookmarks, add an inbox note. No delete tool, locked notes left out, cleared when turned off or revoked. Stated plainly: while it is on, the unlocked notes it reads are stored on the server in plaintext. OAuth web connectors are not supported.
- **Images in My Note and Keep imports with images.** Paste, drop or insert; scaled to 1600 px on the long side and converted to WebP on your device, SVG refused, stored once per image; encrypted through private R2 when sync is on.
- **Double-click to edit, reorder sections, all tags in one drawer.** Double-click (or double-tap) a note you are reading to edit it; move section cards up or down; see every tag with its note count, pin it or rename it in one go (locked notes keep their tags). Notes can carry a source and a Valid Until date, after which they rank lower; nothing is deleted.
- **Bring your own storage (BYOS) for backups.** WebDAV or S3-compatible, encrypted backups only, HTTPS only, credentials kept on the device. The web app's strict CSP means an endpoint must be on its allow-list first.
- **More that can sync, and tidier storage.** Bookmark rules, saved views and RSS sources each have their own sync switch (off by default). Private R2 has a 50 MiB per-account limit and cleans up old blobs and expired deletion markers on its own.
- **Scan the QR, skip the passphrase (Beta).** The pairing QR from an unlocked device carries a one-time key after `#`, never sent to a server; the new phone scans, taps Pair and starts syncing. Typing the 8 characters still asks for the sync passphrase.
- **Links in notes.** Every web address in your unlocked notes in one searchable list: open it, go back to its note or save it to Bookmarks. Locked notes are left out; 0 tokens.
- **Clean capture from X, GitHub and Xiaohongshu.** In the Chrome extension, right-click "Send to My Note on the Web" for structured Markdown with share-tracking parameters removed; password and payment pages are never read, no extra network request, no new permission.
- **Built-in workflows signed with the production key.** Public fingerprint `608E·5E8C`; the test key is retired.
- **Phone to computer handoff.** Capture on the phone (OCR, shared links, quick jots) and pick it up on the computer through end-to-end encrypted sync; choose item by item what syncs. The clipboard is off by default.
- **LAN transfer with a 6-digit code (Beta).** No account, no copying connection codes: type 6 digits or scan a QR. Only the encrypted handshake is relayed and nothing is stored; files go only over your local network. A manual exchange still works with no internet.
- **Pair a new device with one scan (Beta).** A plain white QR (at least 200 px) and an 8-character one-time code. The server keeps only a hash; the code expires in 5 minutes, works once and is void after 5 wrong tries.
- **My Note on phones.** Section tools fold away, your reading place is kept when you start editing, per-note password locks and Google Keep import.
- **"Across devices" in Settings.** One card at the top: sync automatically, send on the same Wi-Fi, or take an encrypted offline copy. The master password (this device) and the sync passphrase are explained side by side.
- **Phone → computer nudge.** On a phone with sync off, one quiet line after you save something, at most once per visit.
- **Smaller encrypted sync (Beta).** Records are gzipped on your device before AES-256-GCM: roughly 2–6× less ciphertext depending on content, older records open with no migration.
- **Page view folds too.** In My Note's Page view the contents, tools and related notes fold away on phones, like Sections; the tag strip scrolls sideways.
- **Official domains and the CLI on npm.** [toolowner.com](https://toolowner.com) and [app.toolowner.com](https://app.toolowner.com) (with HSTS and a Permissions-Policy); `npm install -g toolowner` (v1.0.0).

The step-by-step guide is in **[docs/PRODUCT-GUIDE.md](docs/PRODUCT-GUIDE.md)**.

### New in late November 2026

- **My Note: ranked search and imports.** Search ranks notes by BM25 relevance and keeps dates and codes (`2026-11-27`, `A-102`) whole. Exports from Obsidian, Notion and Evernote import, parsed on your device.
- **Traditional ↔ Simplified, and garbled files rescued.** The Aa panel converts the note or the selection from a fixed table on your device (0 tokens, one undo step), leaving code, web addresses and `{{…}}` alone. Old Big5 / GBK files are read with the right encoding, using only the browser's own TextDecoder.
- **Find AI on your computer, and request limits.** Settings › AI asks only the loopback addresses the app already allows (11434, 8080, 20128), and only when you press the button. Outside AI with your own key can have a daily / monthly request limit that stops before the approval card.
- **Intel: clusters, OPML and feed health.** The same event from several feeds is one card, the first-hand source on top. OPML import reads only `<outline>` tags, refuses any DOCTYPE / ENTITY and keeps http / https addresses only; past the 10-subscription limit you tick which to keep. Export writes a standard, fully escaped `.opml`. A feed that keeps failing rests with exponential backoff (15 minutes, doubling, up to 24 hours), shows a quiet status tag and has a Retry now button, without slowing the healthy feeds.
- **#4 element picker and "Add to a note section".** A block tapped in the visual editor is saved to My Note as clean Markdown, read from its HTML string (no page script runs). An intel item can be appended to an existing note as a new `## title` section at its end; the note's earlier text is kept exactly.
- **Declarative JSON plugins.** In Settings › Plugins, add or import a JSON manifest: snippets (your own `/` commands that insert fixed Markdown) or text rules (fixed words or guarded regular expressions, applied to the selection or the whole note, undone in one step). Plugins are data only: a closed list of fields, 16 KB, up to 30 snippets or 50 rules, any script field refused, risky patterns (nested quantifiers, back-references, look-around) refused before saving, and every run ended after 1 second.
- **My Note: Page and Sections.** Switch a long note to Sections and it becomes numbered cards (title, a one-line summary, line count); open one, write in it, and step Previous · Next. Nothing about the saved note changes: sync, encryption and `.md` export see the same text.
- **Reversible placeholders before outside AI.** Keys and tokens, `!!` shield lines, e-mails, paths on your computer and (when masking is on) phone numbers become `{{SECRET_1}}`, `{{EMAIL_1}}`, `{{PATH_1}}`, `{{PHONE_1}}` on the approval card and in the request. The answer is put back on your device, and the table of originals is cleared in memory right after. Actions are graded Tier 0 / 1 / 2 every time; anything that sends, deletes or calls a provider waits for you.
- **Backup routes that rest.** With your own API key and backups set up, a route that answers 429, a server error or nothing in time rests for a while, and the next call starts with one that is not resting. It only reorders the routes you approved.
- **Version history for the AI context.** What you attach to a chat keeps up to 20 versions on this device: compare any of them with what is on screen, and restore one (what you had is kept as a version first). It is never synced, and it is encrypted with your master password when you have set one.
- **Guard log.** Settings › Privacy lists the last 50 outside-AI calls as counts only (route, how many items were masked, tier, check result), never their content.
- **Companion CLI for agents (v1).** `toolowner note split / join / eval`, `toolowner card build`, `toolowner guard scan` and `toolowner undo`: the app's own My Note, link-card and masking functions on the command line, offline, with `--dry-run`, `--schema`, JSON output and an undo receipt for every file it writes. Install with `npm install -g toolowner` (Node.js 22.18+, no dependencies; also on [GitHub Releases](https://github.com/derex0721/Toolowner/releases/tag/cli-v1.0.0)). See [SKILL.md](SKILL.md) and [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md).

More: PDF and Excel merging, image and video compression, ZIP packing, JSON formatting, Chinese conversion, OCR, personal-data masking and link cleaning, slash commands, reusable recipes, and your own AI provider (OpenAI, Anthropic, Google Gemini, OpenRouter or a model on your own machine). The full list, each with its boundary, is on the [features page](https://toolowner.com/features).

## Plans

Free is permanent. Pro is in Beta: every Pro feature is open to everyone for now, and the **Founding Supporter** plan is open with no end date; price and conditions are shown before any purchase. After Pro ends, your existing cloud data and encrypted attachments can always be downloaded and deleted. Details: [Plans & quotas](https://toolowner.com/docs/plans.html).

| | Free (permanent) | Pro (open during Beta) |
| --- | --- | --- |
| Local workspace: My Note, Bookmarks, revisit reminders, L0 / L1 tools | Full | Full |
| Chat's four-layer navigation: zero-tracking Deep Links plus your own AI key | ✓ | ✓ |
| Strict local mode | ✓ | ✓ |
| Local gzip-compressed encrypted backups, OPFS hot / cold tiers | ✓ | ✓ |
| LAN peer-to-peer transfer | ✓ | ✓ |
| BYOS: your own WebDAV / S3 sync and mounting | Free for good | Free for good |
| Pinned bookmark categories | 1 | 3 |
| Multi-device E2EE live cloud sync | — | ✓ |
| Encrypted note attachments | — | 1 GB; 10 MiB per file; no video |
| Remote MCP with Profiles | — | ✓ |
| Telegram Inbox Bot | — | ✓ |
| Crystallized `/` commands | — | Unlimited |
| BYO Search API | — | ✓ |

During Beta everyone can use 3 pinned categories.

## Privacy and security at a glance

- **Kept on this device by default.** Notes, to-dos and whatever the tools process stay in your browser on this device. Local tools send nothing and keep working offline.
- **End-to-end encrypted when you sync.** AES-256-GCM with a fresh 96-bit IV per record, a random 256-bit Vault Key, PBKDF2-HMAC-SHA-256 at 600,000 iterations for the sync passphrase, and a recovery key shown once. Encryption happens only on your device, with the browser's built-in WebCrypto.
- **Placeholders, not secrets, go out.** Before an approved outside-AI call, keys, shield lines, e-mails and local paths are replaced with numbered placeholders and restored only on your device. Detection is rule-based: a secret in a shape it does not know is not found.
- **Three places where content can be read outside your device, all off by default.** Remote MCP: while a read-scope token exists, the unlocked notes your AI tools read are stored on the server in plaintext, and turning it off or revoking the token clears them. LINE and Telegram bridges: a draft waits in plaintext in the server's private inbox until your browser collects it; the write-only inbox token reads nothing. Outside AI with your own key: what you approve on the approval card goes to your provider. Each is laid out in the [Data Flow & Privacy Matrix](SECURITY.md#data-flow--privacy-matrix).
- **Your own cloud AI in chat is off by default, too.** Turned on, it answers only what the device cannot, every call waits for your approval, and locked notes are never part of its context. A custom endpoint must be HTTPS (or HTTP only on a local or private network) and on the web app's exact-origin allow-list.
- **No ads, no tracking.** No third-party analytics or tracking scripts. Content goes to an outside AI only when you set one up yourself (BYO API) and approve the call.
- **Stated plainly:** with sync on, the server can see your sign-in identity and plan, opaque collection labels, padded record sizes, record and device ids, and sync timestamps; never the content or the device names.

Details, known limits and how to check all of this yourself with your browser's Network panel: **[SECURITY.md](SECURITY.md)** and the [security & privacy whitepaper](https://toolowner.com/security).

## Report a problem or suggest a feature

- 🐞 **Bug:** [open a bug report](../../issues/new?template=bug_report.yml)
- 💡 **Idea:** [suggest a feature](../../issues/new?template=feature_request.yml)
- 🔒 **Security issue:** please do **not** open a public issue. Follow [SECURITY.md](SECURITY.md).

> [!WARNING]
> Never paste a recovery key, a sync passphrase, an API key or the content of private notes into an issue. Issues are public.

## Support Toolowner

Toolowner is built independently. If it saves you time, you can support its development:

<a href="https://buymeacoffee.com/derexlee"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-derexlee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1B1E1C"></a>

## License

Copyright © 2026 Toolowner. All rights reserved. Toolowner is proprietary software; nothing in this repository grants a licence to the product or its source code. See [LICENSE](LICENSE). The companion CLI carries its own `LICENSE`: free to install and run unmodified.
