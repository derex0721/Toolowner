<div align="center">

<a href="https://toolowner.com">
  <img src="https://toolowner.com/icons/icon-192.png" width="96" height="96" alt="Toolowner">
</a>

<h1>Toolowner</h1>

<p><b>Less AI. Better System.</b><br>
本地優先的個人能力層：工具、筆記與對話收在同一個私人工作區，<br>外部 AI 只補真正需要它的空缺。</p>

<p>
  <a href="README.md">English</a> · <b>繁體中文</b>
</p>

<p>
  <a href="https://toolowner.com"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-toolowner.com-1B1E1C?style=flat-square"></a>
  <a href="https://app.toolowner.com"><img alt="體驗版" src="https://img.shields.io/badge/%E9%AB%94%E9%A9%97%E7%89%88-%E7%AB%8B%E5%8D%B3%E8%A9%A6%E7%94%A8-2E6A4E?style=flat-square"></a>
  <a href="LICENSE"><img alt="授權：封閉原始碼" src="https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-%E5%B0%81%E9%96%89%E5%8E%9F%E5%A7%8B%E7%A2%BC-675E56?style=flat-square"></a>
  <a href="SECURITY.md"><img alt="端對端加密同步" src="https://img.shields.io/badge/%E5%90%8C%E6%AD%A5-AES--256--GCM%20E2EE-4A33B3?style=flat-square"></a>
  <a href="https://buymeacoffee.com/derexlee"><img alt="請我喝杯咖啡" src="https://img.shields.io/badge/%E8%B4%8A%E5%8A%A9-Buy%20me%20a%20coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=1B1E1C"></a>
</p>

<p>
  <a href="https://toolowner.com"><b>前往官網 →</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://app.toolowner.com"><b>打開體驗版：登入或使用邀請連結 →</b></a>
</p>

</div>

---

> [!IMPORTANT]
> **Toolowner 是封閉原始碼的商業軟體（Closed-Source / Proprietary）。** 這個倉庫**不包含**產品的原始碼，
> 僅用於產品說明、[更新日誌](CHANGELOG.md)、[安全政策](SECURITY.md)與社群問題回報。
> 授權說明請見 [LICENSE](LICENSE)。

## 從這裡開始

| | |
| --- | --- |
| 🌐 **官網** | [toolowner.com](https://toolowner.com) |
| 📚 **說明文件** | [toolowner.com/docs](https://toolowner.com/docs/) · [方案與配額](https://toolowner.com/docs/plans.html) |
| 📘 **產品與操作指南** | [docs/PRODUCT-GUIDE.md](docs/PRODUCT-GUIDE.md)：快速開始、各工作區操作、跨裝置情境、常見問題 |
| 🔒 **安全** | [安全與隱私白皮書](https://toolowner.com/security) · [SECURITY.md](SECURITY.md) |
| 🤖 **給 Agent** | [SKILL.md](SKILL.md) · [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md) |
| 🧩 **安裝給 Agent** | Claude Code `/plugin marketplace add derex0721/Toolowner` · Cursor · Codex · Gemini CLI · 手動 `npx skills add derex0721/Toolowner --full-depth`。各平台指令見 [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md#install-the-skills) |
| 🔌 **設定指南** | [docs/setup/](docs/setup/README.md)：Remote MCP Token 與用戶端、LINE／Telegram 唯寫收件匣 Worker |
| 📝 **更新日誌** | [CHANGELOG.md](CHANGELOG.md) |
| ✉️ **聯絡** | [support@toolowner.com](mailto:support@toolowner.com) |

## 為什麼是 Toolowner

多數 AI 工具把所有內容送上伺服器，每一次都按請求計費。Toolowner 反過來做：能用固定規則在你的裝置上算完的事，就在本機完成，不花錢，離線也能用。外部 AI 只在你自己設定之後才會用到，而且每一次呼叫都要你核准。

| | 一般的雲端 AI 工具 | Toolowner 本機工具 |
| --- | --- | --- |
| **你的內容** | 上傳到對方的伺服器 | 留在這台裝置 |
| **每次執行** | 一次網路請求，按 Token 計費 | 0 次請求 · 0 Token |
| **結果** | 同一段文字也可能不同 | 固定規則：同樣輸入，同樣輸出 |
| **離線時** | 無法使用 | 開過一次後，離線也能從頭打開 |

## 它能做什麼

**01 · 本地優先，登入即可開始。** 用好友的邀請連結或直接登入啟用帳號，就能累積早鳥積分、選擇開啟端對端加密同步。工具在你的瀏覽器裡執行，內容預設只存在這台裝置；能在本機算的，就不問 AI。

**02 · My Note：會算，也會遮。** 在筆記寫 `1200 + 350*2 =` 就有答案，`=SUM(ABOVE)` 加總上面幾行；`!!` 開頭的防窺行先遮住，點一下才顯示，5 秒後再遮回。兩種讀法：**整頁**（整篇）或**分塊**（長筆記依標題切成編號卡片，一次讀寫一塊，像電子書）；無論哪種，筆記都還是同一份 Markdown。標籤收合成一行。另外還有章節目錄、待辦的行事曆提醒（.ics）與相關舊筆記。手機上分塊的輔助工具可以收起、把畫面留給文字，從閱讀切到編輯時停在你讀到的那一段；單篇筆記可設密碼鎖（AES-256-GCM），也能匯入 Google Keep。全在本機，0 Token。

**03 · 手機採集，電腦接手。** 同步（Beta）是選用的：內容在你的裝置上用 AES-256-GCM 加密後才上傳，同步服務只拿到你所同步紀錄的密文。手機拍字（本機 OCR）、存下分享的連結或隨手速記，回到電腦直接接著寫；電腦存的長文，通勤時在手機上讀。新裝置掃一下純白 QR 或貼上一次性配對碼就加入，要同步哪些項目可以逐項勾選。臨時要在同一個網路的兩台裝置間傳檔，輸入 6 碼或掃 QR 即可：檔案以 WebRTC 點對點傳送、不經伺服器，中繼只轉發加密過的握手（Beta）。

**04 · Studio：靜態微應用與個人連結名片。** 把做好的頁面釘成純靜態微應用，打開時不執行任何程式；填好名稱與 3–8 個連結，存成一個不含程式碼的 `.html` 名片，放到你自己的空間。

其他還有：合併 PDF 與 Excel、圖片與影片壓縮、ZIP 打包、JSON 格式化、繁簡轉換、OCR、個資遮罩與連結清洗、斜線命令、可重複使用的配方，以及你自己的 AI 服務商（OpenAI、Anthropic、Google Gemini、OpenRouter，或你自己電腦上的模型）。每一項功能與它的邊界，都寫在[全部功能](https://toolowner.com/features)頁。

### 2026 年 12 月 19 日新增

- **「已沉澱」搜尋：一次找遍。** <kbd>Ctrl</kbd>／<kbd>⌘</kbd> + <kbd>K</kbd> 多了「全部／已沉澱」切換。「已沉澱」一次搜尋 My Note、收藏、工具庫與工作室，不含對話紀錄；上鎖的項目只比對標題，不顯示摘錄、連結或標籤。
- **搜尋與對話不洩漏私密行。** `!!` 防窺行與 `{{secret:}}` 內嵌機密，在建立搜尋索引前就被移除，筆記與對話內容都一樣：不會被搜尋比對，也不會出現在結果摘錄中。
- **收藏分類置頂分級。** Free 1 個、Pro 3 個，Beta 階段所有人 3 個。Beta 結束後，既有超額的置頂不會被自動取消，只是不能再新增。
- **MCP：Agent 標籤與工具篩選。** 遠端 MCP 的 Token 可以加上 Agent 名稱，清單會顯示每個 Agent 與它的權限範圍，仍然各自撤銷；收件匣草稿也會標明來源 Agent。工具數量超過門檻時，改由 `find_tools` 回傳符合需求且在權限內的工具定義。
- **編輯器與手機版打磨。** 編輯時標題只顯示一次；浮動工具列拖曳時不會超出欄位或蓋住側邊欄；Aa 面板留在視窗內；360 px 的手機版面也一併校準。

### 2026 年 12 月中旬新增

- **Chat 先用你已經知道的回答。** 問題先在裝置上同時查未上鎖的筆記、收藏、`/` 指令與內建工具（免費線競速）；有把握的命中直接回答，近乎 0 Token。知識有半衰期（個人筆記 180 天、收藏與網頁來源的文件 14 天、會變動的事不快取），你真的用過的路線以雜湊記住，原句不存。
- **Cloud BYO 回覆，預設關閉。** 在設定 › AI 打開後，裝置上接不住的問題才交給你自己的雲端 AI，串流回覆，照樣走「佔位符 → 核准卡 → 帳本」。上鎖筆記永遠不進 AI 上下文。也可以加入自己的 OpenAI 相容端點：只限 HTTPS，或本機／內網的 HTTP，並受網頁版嚴格的精確 Origin 白名單約束。
- **在 AI 旁邊思考，而不是跟著它。** 從任一則訊息開分支（原對話不變）、按 ⚡ 反方挑戰或輸入 `/反方` 看反方論點；舊筆記相符時浮現「你在 My Note 寫過」，在裝置上比對、0 Token。
- **把回覆存成 `/` 指令。** 可重複的 Chat 回覆存成 `/指令`，本體是一則普通筆記；`[0T]` 指令在本機重跑、0 Token，AI 提出的修正要你按下才寫回。
- **長對話會收合，草稿交給工作室。** 超過 30 則時，較早的部分收成規則式摘要（決定、用過的指令、連結的項目），可隨時展開；有摘要時，雲端回覆只帶摘要加最新一輪。HTML、程式碼或以連結為主的回覆可「在工作室開啟」，成為可編輯、可預覽、可釘選、可帶回 Chat 的惰性草稿。
- **語音知道你講完了。** Chat 聽寫在停頓 1.5 秒後送出，只在裝置上量音量判斷，不錄音；手動停止永遠不會送出。
- **LINE 與 Telegram 進收件匣。** 自架、零依賴的 Cloudflare Worker，用唯寫 Token 把文字與連結轉進 Toolowner 收件匣：讀不到、改不了、刪不掉筆記，也什麼都不存。見 [docs/setup/](docs/setup/README.md)。
- **Remote MCP 三種權限。** 讀取筆記、讀取收藏、寫入收件匣，最多 10 個 Token；只有唯寫 Token 時，伺服器上沒有筆記的明文。
- **裝置之間即時喚醒。** 一台推送後，其他已解鎖的裝置約 1–2 秒內拉取。喚醒訊號只有隨機裝置代號與時間，頻道名稱由同步金鑰衍生；永遠不含內容。
- **收藏封面與自訂標籤。** 縮圖存在裝置上、以本機 `blob:` 顯示，瀏覽清單不發任何圖片請求。標籤可以先建立再使用，也能在改名面板裡刪除（上鎖筆記一律不動）。
- **個人連結名片升級。** 頭像、Emoji、自動深淺色、在瀏覽器裡畫好的 OG 封面，以及選用的自架包：點擊紀錄不記 IP、不設 Cookie。
- **更安靜的細節。** 英文介面的 Time Machine 改名為 **Snapshots**（中文為「快照」）。清空本機工作區在輸入確認字或密碼之後，再以原生滑動確認收尾（滑到 95 %，鍵盤與螢幕閱讀器可用）。依然沒有廣告、分析或追蹤。

### 2026 年 12 月上旬新增

- **Remote MCP 端點（預設關閉）。** 一組只顯示一次、只存雜湊的限權 Bearer Token，讓 Claude Code、Claude Desktop／Cursor 或 OpenAI Responses API 使用四個工具：搜尋筆記、讀取筆記、搜尋收藏、新增收件匣筆記。沒有刪除工具、排除上鎖筆記，關閉或撤銷即清空。照實說：開啟期間，它讀取的未上鎖筆記以明文存在伺服器上；不支援 OAuth 網頁連接器。
- **My Note 內嵌圖片，Keep 連圖匯入。** 貼上、拖放或按鈕插入；在你的裝置上縮到長邊 1600px 並轉 WebP，拒收 SVG，同一張圖只存一份；開啟同步後加密經私有 R2 傳送。
- **雙擊編輯、分塊重排、全部標籤總覽。** 閱讀時雙擊（或快點兩下）進入編輯；分塊卡片可上移／下移；抽屜列出所有標籤與篇數，可切換置頂、批次改名（上鎖筆記保留原標籤）。筆記可記來源與 Valid Until 有效期限，過期自動降權、不刪除。
- **自備雲端空間存放備份（BYOS）。** WebDAV 或 S3 相容，只上傳加密備份、只走 HTTPS、憑證只存本機。網頁版有嚴格 CSP，端點須先列入允許清單。
- **更多項目可同步，雲端更整潔。** 書籤規則、自訂視圖與 RSS 來源各有同步開關（預設關閉）。私有 R2 單帳號上限 50 MiB，並自動清理舊 blob 與過期的刪除標記。
- **掃 QR 配對，不必輸入同步密碼（Beta）。** 已解鎖裝置的配對 QR 在 `#` 之後帶一把一次性金鑰，不經過伺服器；新手機掃碼按「配對」就開始同步。手動輸入 8 碼仍要輸入同步密碼。
- **筆記連結總表。** 所有未上鎖筆記裡的網址收成一張可搜尋的表：開啟、回到原筆記或存入收藏。上鎖筆記不列入；0 Token。
- **X、GitHub、小紅書乾淨擷取。** Chrome 擴充功能按右鍵「傳送到網頁版 My Note」，整理成結構化 Markdown 並清掉分享追蹤參數；密碼與付款頁不讀取，不發額外網路請求、不新增權限。
- **內建工作流改用正式金鑰簽章。** 公開指紋 `608E·5E8C`，測試金鑰停用。
- **手機採集，電腦接手。** 手機拍字 OCR、分享進來的連結、隨手速記，透過端對端加密同步在電腦上接著寫；同步項目可逐項勾選，剪貼簿預設不同步。
- **區網直傳改用 6 碼（Beta）。** 免帳號、不必再複製連線碼：輸入 6 碼或掃 QR 就連上。中繼只轉發加密過的握手、不寫入資料庫；檔案只走你的區網。沒有外網時仍可手動交換連線碼。
- **掃一下就配對新裝置（Beta）。** 純白 QR（至少 200px）與 8 碼一次性配對碼；伺服器只存雜湊，5 分鐘到期、用一次即失效、錯 5 次作廢。
- **My Note 行動體驗。** 分塊工具列可收起、切到編輯時保留閱讀位置、單篇筆記上鎖、Google Keep 匯入。
- **設定頂部「跨裝置與備份」。** 一張卡分流三條路：隨時自動同步、臨時同區網互傳、離線封存帶走；主密碼（本機保險庫）與同步密碼並排白話說明。
- **手機 → 電腦溫和提醒。** 手機上尚未開同步時，存下東西後出現一行提示，每次造訪最多一次。
- **同步更省空間（Beta）。** 先在裝置上 gzip 壓縮再 AES-256-GCM 加密：密文依內容約小 2–6 倍，舊資料免遷移。
- **整頁模式也能收起。** My Note 整頁模式的目錄、常用工具與相關舊筆記在手機上預設收起，和分塊一致；標籤列改為橫向滑動。
- **正式網域與 CLI 上架 npm。** [toolowner.com](https://toolowner.com) 與 [app.toolowner.com](https://app.toolowner.com)（HSTS 與 Permissions-Policy）；`npm install -g toolowner`（v1.0.0）。

一步一步的操作請見 **[docs/PRODUCT-GUIDE.md](docs/PRODUCT-GUIDE.md)**。

### 2026 年 11 月下旬新增

- **My Note 排序搜尋與第三方匯入。** 搜尋依 BM25 相關度排序，日期與代碼（`2026-11-27`、`A-102`）保持完整；可匯入 Obsidian、Notion 與 Evernote 的匯出檔，全在你的裝置上解析。
- **轉繁簡與亂碼救援。** Aa 面板用本機固定字表轉換整篇或選取（0 Token、一步復原），不動程式碼、網址與 `{{…}}`；Big5／GBK 舊檔自動以正確編碼讀取，只用瀏覽器內建的 TextDecoder。
- **偵測本機 AI 與請求次數上限。** 設定 › AI 只在你按下時，詢問 App 已允許的回環位址（11434、8080、20128）；自備金鑰的外部 AI 可設每日／每月最多請求次數，到達上限就停在核准卡前。
- **情報聚簇、OPML 與來源健康。** 多個來源報導同一件事時折成一張卡，一手來源在前。OPML 匯入只讀 `<outline>`，拒絕任何 DOCTYPE／ENTITY，只收 http／https；超過 10 個訂閱上限時讓你勾選要留哪些。匯出為完整跳脫的標準 `.opml`。連續失敗的來源以指數退避休息（15 分鐘起、倍增、上限 24 小時），低調顯示狀態標籤並可「立即重試」，不拖慢正常的來源。
- **#4 元素選取器與「加入筆記分塊」。** 視覺編輯器裡點選的區塊，從它的 HTML 字串轉成乾淨的 Markdown 存進 My Note（不執行頁面腳本）。情報可附加成既有筆記底部的 `## 標題` 新區塊，原有文字一字不動。
- **宣告式 JSON 外掛。** 在設定 › 外掛新增或匯入 JSON 設定檔：快捷片段（自訂 `/` 指令插入固定 Markdown）或文字規則（固定字詞或受限正規表示式，套用到選取或全文，一步復原）。外掛只是資料：欄位白名單、16 KB、最多 30 個片段或 50 條規則，含腳本的欄位一律拒絕，可能失控的正規表示式（巢狀量詞、回溯參照、環視）在儲存前就擋下，每次執行 1 秒後強制終止。
- **My Note 整頁與分塊。** 長筆記切到分塊，就成為編號卡片（標題、一行摘要、行數）；打開一塊直接寫，用「上一塊 · 下一塊」翻頁。存下來的筆記完全不變：同步、加密與 `.md` 匯出看到的是同一份文字。
- **送外部 AI 前的可逆佔位符。** 金鑰與 Token、`!!` 防窺行、Email、你電腦上的路徑，以及（開啟遮罩時的）電話，在核准卡與請求裡都變成 `{{SECRET_1}}`、`{{EMAIL_1}}`、`{{PATH_1}}`、`{{PHONE_1}}`。回覆在你的裝置上還原，原值對照表隨即從記憶體清空。每個動作每次都重新分為 Tier 0／1／2；會送出、刪除或呼叫服務商的，一律等你確認。
- **會冷卻的備用路線。** 自備 API 金鑰並設定備用後，回 429、伺服器錯誤或逾時的路線會先冷卻一段時間，下一次呼叫從沒有冷卻的路線開始。它只調整你核准過的路線順序。
- **AI 上下文的版本紀錄。** 附加到對話的內容在本機最多保留 20 版：任一版都能和畫面上的內容比對，也能還原（還原前會先把目前內容存成一版）。不會同步；設定主密碼後以主密碼加密。
- **防護記錄。** 設定 › 隱私列出最近 50 次外部 AI 呼叫，只有計數（路線、遮了幾項、Tier、校驗結果），沒有任何內容。
- **給 Agent 用的伴侶 CLI（v1）。** `toolowner note split / join / eval`、`toolowner card build`、`toolowner guard scan` 與 `toolowner undo`：把 App 本身的 My Note、連結名片與脫敏函式帶到命令列，離線執行，支援 `--dry-run`、`--schema`、JSON 輸出，每次寫檔都有可復原的 receipt。以 `npm install -g toolowner` 安裝（Node.js 22.18 以上，零相依；[GitHub Releases](https://github.com/derex0721/Toolowner/releases/tag/cli-v1.0.0) 也有）。請見 [SKILL.md](SKILL.md) 與 [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md)。

## 方案

Free 永久免費。Pro 目前是 Beta 階段：所有 Pro 功能對所有人開放，**Founding Supporter（開發支持者）** 方案開放中、沒有截止日期；價格與條件會在購買前清楚列出。Pro 到期後，你既有的雲端資料與加密附件永遠可以下載與刪除。詳見[方案與配額](https://toolowner.com/docs/plans.html)。

| 項目 | Free（永久免費） | Pro（Beta 期間全功能開放） |
| --- | --- | --- |
| 本機工作台（My Note、收藏、回看提醒、L0／L1 工具） | 完整提供 | 完整提供 |
| Chat 四層導航：零追蹤 Deep Link ＋ 自帶金鑰的 AI | 提供 | 提供 |
| 嚴格本機模式 | 提供 | 提供 |
| 本機 gzip 加密備份、OPFS 冷熱分層 | 提供 | 提供 |
| 區網 P2P 互傳 | 提供 | 提供 |
| BYOS（自帶 WebDAV／S3 同步與掛載） | 永久免費 | 永久免費 |
| 收藏分類置頂 | 1 個 | 3 個 |
| 多裝置 E2EE 雲端即時同步 | — | 提供 |
| 加密筆記附件 | — | 1 GB；單檔上限 10 MiB，不收影片 |
| 遠端 MCP ＋ Profiles | — | 提供 |
| Telegram Inbox Bot | — | 提供 |
| 結晶 `/` 指令 | — | 無上限 |
| 自帶 Search API（BYO Search API） | — | 提供 |

Beta 期間，所有人的收藏分類置頂都可以用到 3 個。

## 隱私與安全摘要

- **資料預設留在本機。** 筆記、待辦與工具處理的內容，預設只存在這台裝置的瀏覽器。本機工具不發出請求，離線也照樣能用。
- **同步時端對端加密。** 每筆記錄使用 AES-256-GCM 與全新的 96-bit IV；保險庫金鑰是隨機 256-bit；同步密碼以 PBKDF2-HMAC-SHA-256 迭代 600,000 次；復原金鑰只顯示一次。加密只在你的裝置上、由瀏覽器內建的 WebCrypto 執行。
- **送出去的是佔位符，不是機密。** 核准外部 AI 呼叫前，金鑰、防窺行、Email 與本機路徑都換成編號佔位符，只在你的裝置上還原。偵測是規則式的：不認得格式的機密不會被找到。
- **內容會在裝置之外被讀到的三個地方，預設都關閉。** Remote MCP：有讀取權限的 Token 存在期間，你的 AI 工具讀取的未上鎖筆記以明文存在伺服器上，關閉或撤銷 Token 即清空。LINE 與 Telegram 橋接：草稿以明文暫存在伺服器的私有收件匣，直到你的瀏覽器收進來；唯寫收件匣 Token 什麼都讀不到。你自備金鑰的外部 AI：你在核准卡上核准的內容會送到你的服務商。三者都整理在[資料流向與隱私矩陣](SECURITY.md#資料流向與隱私矩陣data-flow--privacy-matrix)。
- **Chat 裡的自備雲端 AI 也預設關閉。** 打開後只回答裝置上接不住的問題，每次呼叫都等你核准，上鎖筆記永遠不在上下文裡。自訂端點只限 HTTPS（或本機／內網的 HTTP），且必須在網頁版的精確 Origin 白名單上。
- **沒有廣告，沒有追蹤。** 不放廣告，也不裝第三方分析或追蹤程式。只有你自己設定外部 AI（BYO API）並核准那次呼叫，內容才會送到你選的服務商。
- **誠實說明：** 開啟同步後，伺服器看得到你的登入身分與方案、不透明的類別標籤、補齊級距後的記錄大小、記錄與裝置的隨機 ID，以及同步時間；看不到內容與裝置名稱。

細節、已知限制，以及如何用瀏覽器的 Network 面板自己檢查：**[SECURITY.md](SECURITY.md)** 與[安全與隱私白皮書](https://toolowner.com/security)。

## 回報問題或提出建議

- 🐞 **錯誤回報：**[開一則 Bug 回報](../../issues/new?template=bug_report.yml)
- 💡 **功能建議：**[提出功能建議](../../issues/new?template=feature_request.yml)
- 🔒 **安全性問題：**請**不要**開公開 Issue，依照 [SECURITY.md](SECURITY.md) 私下回報。

> [!WARNING]
> 請勿在 Issue 貼上任何復原金鑰、同步密碼、API 金鑰或私人筆記內容。Issue 是公開的。

## 贊助 Toolowner

Toolowner 是獨立開發的產品。如果它幫你省下時間，歡迎支持後續開發：

<a href="https://buymeacoffee.com/derexlee"><img alt="請我喝杯咖啡" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-derexlee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1B1E1C"></a>

## 授權

Copyright © 2026 Toolowner. 版權所有。Toolowner 為封閉原始碼的商業軟體；本倉庫的任何內容都不授予產品或其原始碼的使用授權。詳見 [LICENSE](LICENSE)。伴侶 CLI 附有自己的 `LICENSE`：可免費安裝並執行未經修改的版本。
