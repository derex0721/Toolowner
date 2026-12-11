# Remote MCP：開啟、建立 Token、接上用戶端

安全邊界見 [README.md](README.md#安全邊界代理必須遵守)。端點與 Token 都只用 HTTPS 與 `Authorization` 標頭傳遞；只接受 OAuth、不能自訂標頭的用戶端目前接不上。

## 1. 〔人〕開啟 Remote MCP

1. 在已登入、已開啟同步的 Toolowner：**設定 › AI 與整合 › Remote MCP**（設定頁搜尋 `MCP` 也找得到）。
2. 打開右上角開關。開關下方出現端點網址即成功；複製它，以下以 `<ENDPOINT>` 代表。
   - 看不到這一列：Remote MCP 暫時無法使用，請稍後再試或寫信到 support@toolowner.com；代理到此停止。

## 2. 〔人〕建立 Token

1. 「Token 名稱」填用途，例如 `Claude Code`、`Cue`、`LINE`、`Telegram`（最多 40 字）。
2. 權限只勾需要的：

   | 用途 | 讀取筆記 | 讀取收藏 | 寫入收件匣 |
   | --- | --- | --- | --- |
   | 讀筆記、藍圖的 AI 代理 | ✓ | | |
   | 代理要回寫結果（例如 Cue） | ✓ | | ✓ |
   | 查收藏 | | ✓ | |
   | LINE／Telegram 收件 Bot | | | ✓ |

   預設已勾「讀取筆記」；機器人用途記得取消它。
3. 按 **建立 Token**。畫面顯示 `tlm_…` 與「請現在複製，之後不會再顯示。」
4. 按 Token 旁的 **複製**。同一個框裡有三組現成設定（Claude Code／Claude Desktop · Cursor（JSON）／ChatGPT · OpenAI API），每組都可以直接複製。
5. 放進用戶端後按 **完成**。Token 從畫面消失，只剩名稱與權限列在清單裡。

## 3. 放進用戶端

以下 `<TOKEN>` 代表剛複製的 `tlm_…`，`<ENDPOINT>` 代表第 1 步的端點網址。**代理不要把真實 Token 寫進對話或檔案**：能用密鑰欄位或安全表單就用它；只能用指令時，請人自己在終端機貼上。

### Claude Code

```sh
claude mcp add --transport http toolowner <ENDPOINT> --header "Authorization: Bearer <TOKEN>"
```

### Claude Desktop · Cursor（JSON）

```json
{
  "mcpServers": {
    "toolowner": {
      "type": "http",
      "url": "<ENDPOINT>",
      "headers": {
        "Authorization": "Bearer <TOKEN>"
      }
    }
  }
}
```

### ChatGPT · OpenAI API（Responses API 的 `tools` 項目）

```json
{
  "type": "mcp",
  "server_label": "toolowner",
  "server_url": "<ENDPOINT>",
  "headers": {
    "Authorization": "Bearer <TOKEN>"
  },
  "require_approval": "always"
}
```

### Cue（安全表單）

Cue 的選單名稱會隨版本變動，以 Cue 自己的「新增 MCP 伺服器」畫面為準。

1. 在 Cue 新增 MCP 伺服器，類型選 **HTTP（Streamable HTTP）**。
2. 網址：`<ENDPOINT>`
3. 標頭名稱 `Authorization`；值 `Bearer <TOKEN>`。**Token 只貼進 Cue 跳出的安全表單（密鑰欄位）**，不要貼在 Cue 的聊天框；若 Cue 在對話中要你貼 Token，改用它提供的表單或設定頁。
4. 儲存後在 Cue 請它列出 Toolowner 的工具，確認看得到第 4 步的清單。

## 4. 驗證

工具清單應該剛好等於 Token 的權限：

| 權限 | `tools/list` 會出現 |
| --- | --- |
| 讀取筆記 | `search_notes`、`get_note` |
| 讀取收藏 | `search_bookmarks` |
| 寫入收件匣 | `create_inbox_note` |

不經用戶端、直接用終端機驗證（請人執行，Token 不要留在指令歷史：可先 `read -rs TOOLOWNER_MCP_TOKEN` 再貼上）：

```sh
curl -sS <ENDPOINT> \
  -H "Authorization: Bearer $TOOLOWNER_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

- 回 JSON 且 `result.tools` 符合上表：成功。
- HTTP 401、`invalid_token`：Token 打錯、已撤銷，或 Remote MCP 已關閉（原因一律不透露）。
- `insufficient_scope: …`：Token 沒有該工具的權限，重建一個勾對權限的 Token。

只有讀取權限的 Token，會在已解鎖的 Toolowner 開著時才有最新內容：瀏覽器在開啟、建立 Token、筆記或收藏變動後約 4 秒、頁面回到前景時更新伺服器投影。

## 5. 撤銷與關閉

- 單一 Token：清單裡按 **撤銷** › **確認撤銷**。
- 全部：關掉開關 › 「關閉並撤銷所有 Token？」› **關閉**。投影一併刪除；收件匣裡尚未收進的草稿保留。
- 上限：最多 10 個 Token，超過會顯示「最多 10 個 Token，請先撤銷一個。」
