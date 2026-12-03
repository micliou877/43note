# 43note 交接文件（HANDOVER）

- **日期**：2026-12-03
- **分支 / Remote**：`main`（`https://github.com/micliou877/43note.git`）
- **Firebase 專案**：`note-66807`（前端為單檔 SPA `index.html` + PWA `sw.js`，雲端函式位於 `functions/`）
- **目前 Git 狀態**：`index.html`、`sw.js` 已修改完成，**尚未 `git commit` / `git push`**。

---

## 一、本次修正項目

### 1. 搜尋結果跳轉後的紅色高亮編輯後不會消失、甚至永久留存
- **問題根因**：
  - 原本 `searchJumpRequest` 的 `useEffect` 在執行當下呼叫了 `setSearchJumpRequest(null)`，導致 React 立刻重繪並觸發 cleanup 的 `clearTimeout(timer)`，2.5 秒自動清除的計時器完全沒跑。
  - 使用者開始編輯後，`bodyRef.current.innerHTML` 連同 `<mark class="search-jump-highlight">` 一起被 `updateNoteFields()` 寫入 Firestore，造成紅色高亮永久卡在筆記內文裡。
- **修正內容**（`index.html`）：
  - 新增 `isSearchJumpMark()`、`stripSearchJumpHighlightsHtml()`、`unwrapSearchJumpHighlightsInDom()`（約第 643–706 行）：
    - 搜尋跳進筆記時保留紅色高亮方便找字，不再依賴會被提早清掉的 `setTimeout`（約第 2946–2972 行）。
    - 一旦開始編輯（`onBeforeInput`、`onInput`、`onCompositionStart`、`onCompositionEnd`、`onPaste`、`onCut`、`onKeyDown`、標題 `onChange`、`applyInlineRangeOp`、`removeHighlight`、清除選取文字格式），立刻移除紅色高亮並精確保留游標位置（亦相容中文注音輸入法組字，不中斷 IME）。
    - 在 `updateNoteFields()`、`manualSaveNote()`、`doAutoSaveRef`、`saveIfDirtyRef` 與匯出／列印 `cloneBody` 中一律套用 `stripSearchJumpHighlightsHtml()`，保證搜尋高亮絕不會寫入 Firestore 或出現在 PDF。
    - 在 `toBodyHtml()` 載入筆記時自動剝除舊版已被誤存進 Firestore 的紅色高亮（舊筆記打開即可自動恢復乾淨，下次儲存後資料庫亦會一併清掉）。

### 2. 螢光筆換行自動沿用至下一行，且無法取消
- **問題根因**：
  - **換行沿用**：行尾文字包在 `<span style="background-color:...">` 內時，按 `Enter`／`Shift+Enter` 瀏覽器會自動複製螢光 `<span>` 及 Blink 內部的 `typing_style_` 到下一行。
  - **取消不掉**：原本 `removeHighlight()` 只在 `range.extractContents()` 抽出的片段內尋找 `[style]`；但當選取範圍位在螢光 `<span>` **內部**（無論全選或部分選取）時，抽出的只有純文字節點，外層螢光 `<span>` 沒被清掉，插回去後文字又回到同一個螢光 `<span>` 裡。
- **修正內容**（`index.html`）：
  - 新增 `BLOCK_LINE_TAGS`、`isProtectedHighlightEl()`、`hasUserBgColor()`、`splitInlineBgAncestors()`、`stripBgInsideFragment()`（約第 4492–4594 行）。
  - 新增 `cleanHighlightCarryover()`（約第 4595–4691 行），並於 `onInput`（非組字時）呼叫：
    - 按 `Enter` 產生新空行、刪光螢光行文字留空、或在螢光行開頭按 `Enter` 時，自動清除新空行的螢光背景、拆掉多餘空 `<span>` 並重設游標 `Range` 以清掉 Chrome 隱藏的 `typing_style_`。
    - 按 `Shift+Enter`（`insertLineBreak`）在螢光 `<span>` 尾端換行時，將 `<br>` 與游標移出 `<span>` 外，確保下一行不帶螢光色。
  - 重寫 `applyHighlight()` 與 `removeHighlight()`（約第 4692–4766 行），並簡化工具列「清除選取文字格式」（約第 7426 行）：
    - 反白螢光區內的**整段或部分文字**按「取消螢光標記」或「改色」時，會先以 `splitInlineBgAncestors()` 拆開外層螢光 `<span>`，只移除／改動選取區間的背景色，並清除多餘無屬性空 `<span>`。
    - 支援清除舊版誤套在整行區塊元素（`<div>` / `<p>` / `<li>`）上的 `background-color`。
    - 即使**沒反白選字**、僅將游標停在螢光文字上直接按「取消螢光標記」，也能直接清除該段螢光並保持游標位置。

### 3. 跨多行（如一次選取 5 行）與特定結構筆記畫螢光筆失效
- **問題根因**：
  - 舊版 `applyInlineRangeOp` 假設每一行都是 `body` 的直接子 `<div>`，並透過 `lineOf(start)` → `nextSibling` → `lineOf(end)` 逐行套用；但只要遇到**第一行是裸文字接續 `<div>`**、**`<br>` 換行舊筆記**、**外層包裹巢狀 `<div>`**、**清單 `<ul>/<ol>/<li>`**、**左右並排欄 `<table>`**、**Ctrl+A（選取端點為 `body`）**、或**先前已受污染的 `<span><div>...</div></span>` 舊筆記**，就會退回把多個區塊元素塞進單一 `<span>`（或把文字節點 range 縮成空範圍），導致畫螢光完全失效。
  - 手機觸控點擊「螢光標記」工具列按鈕時，選取區間也可能因 blur 而遺失。
- **修正內容**（`index.html`）：
  - 新增 `healBlockWrappingBgSpansHtml()` 並在 `toBodyHtml()` 載入筆記時自動修復舊筆記殘留的非法 `<span><div>...</div></span>` 巢狀結構。
  - 將 `applyInlineRangeOp()` 改寫為**文字節點切片演算法**（`collectSelectedTextSlices()`），使用 `TreeWalker` 與 `Range.comparePoint` 精確蒐集選取區間內每個可編輯文字節點（跳過空行、清單／表格結構性換行空白與受保護元素如 `.note-tag`／收合隱藏區），逐段在合法行內位置上色／去色，徹底杜絕 `<span>` 包區塊。
  - 在 `splitInlineBgAncestors()` 加入 `pruneEmptyInlines()` 清除 `extractContents()` 留下的空行內殼層（如 `<b></b>`）。
  - 新增 `highlightRangeRef`、`saveHighlightRange()`、`getActiveBodyRange()`，於開啟螢光選單時備份選取區間並支援觸控操作，避免點擊色塊時選取遺失。

### 4. 指定固定本機備份資料夾（支援存至 Google 雲端硬碟 `備份檔案`）
- 由於瀏覽器安全性限制，網頁不能寫死本機絕對路徑（例如 `G:\...\備份檔案`），改以標準 File System Access API（`showDirectoryPicker`）搭配 IndexedDB 持久化目錄控制代碼實作：
  - 在 `SettingsModal`「資料備份與還原」加入「選擇資料夾／更換／清除」（電腦版 Chrome / Edge 顯示；手機／Safari／Firefox 自動隱藏並維持原本下載行為）。
  - 使用者設定一次選擇 `G:\我的雲端硬碟\43\000-公司資料\00-CODE\0-43note\備份檔案` 後，之後按「匯出備份檔」會直接把 `照片筆記備份_YYYY-MM-DD.json` 寫入該資料夾（在點擊當下立刻確認／請求寫入權限，避免等 Firestore 抓完後超過 user activation 時限；若寫入失敗或磁碟未掛載會自動退回一般瀏覽器下載）。
  - 已在 `.gitignore` 加入 `備份檔案/`，避免私人筆記備份 JSON 被誤推到 GitHub。

### 5. PWA 快取版本更新
- `sw.js`：`CACHE` 升版為 `43note-v19`。

---

## 二、變更檔案清單

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 搜尋跳轉高亮清除與防存檔保護；螢光筆文字節點切片引擎（支援跨多行／各種結構）、舊筆記非法巢狀修復、換行不沿用、拆層取消／改色與游標單點取消；指定本機備份資料夾 |
| `sw.js` | Service Worker 快取版本 `43note-v16` → `43note-v19` |
| `.gitignore` | 新增忽略 `備份檔案/`，避免私人備份檔進入 Git |

> 備註：工作目錄中另有未追蹤的 `.claude/` 資料夾（既有設定），與本次修改無關。

---

## 三、已完成驗證

1. **JS 語法檢查**：擷取 `index.html` 主 `<script type="module">` 並以 `node --check` 驗證通過，無語法錯誤。
2. **真實 Chromium 編輯器驗證**：以與 `index.html` 相同邏輯建立獨立驗證頁，在 Chromium 實測：
   - 模擬搜尋跳轉高亮 `DDAA` + 綠色螢光 `8516鄭小姐`，游標置於 `8516鄭小姐` 行尾。
   - 實際按下 `Enter` 並輸入 `next line test`：`DDAA` 紅色高亮立即消失，新行產生乾淨的 `<div>next line test</div>`（無綠色背景、無 `typing_style_` 殘留），上一行 `8516鄭小姐` 保留綠色。
   - 實際按下 `Shift+Enter` 並輸入 `shift enter line`：`DDAA` 紅色高亮立即消失，新行文字落在綠色 `<span>` 之外。

---

## 四、後續待辦事項（Next Steps）

1. **檢查 diff 並提交／部署**：
   ```powershell
   git diff index.html sw.js
   git add index.html sw.js
   git commit -m "修正搜尋高亮編輯後未消失與螢光筆換行沿用／無法取消問題（快取升至v17）"
   git push origin main
   ```
   （若是 GitHub Pages／自動部署，推送後待部署完成並重新整理瀏覽器，確認 Service Worker 更新為 `43note-v17`。）
2. **正式環境（登入後）手動回歸測試建議**：
   - [ ] 打開原本卡住紅色 `DDAA` 的「報備」筆記，確認載入後紅底已自動消失；隨意微調並儲存，重新整理後確認紅底不再出現。
   - [ ] 使用全域搜尋關鍵字跳進筆記 → 確認紅色高亮顯示並捲動到位 → 用中文注音開始輸入編輯，確認紅底立即消失且不影響注音選字。
   - [ ] 對現有被誤塗綠的下一行文字，分別測試「反白整行 → 取消螢光標記」、「反白中間幾個字 → 取消螢光標記」、「游標直接點在綠字上 → 取消螢光標記」，確認都能正常消掉。
   - [ ] 在行尾文字畫上螢光筆 → 按 `Enter` 及 `Shift+Enter` 繼續打字，確認下一行不會自動變綠。
   - [ ] 測試「改色」（例如綠字中間選一段改成黃色，再取消黃色）確認不會露出底層舊綠色。

---

## 五、開發注意事項（給下一位接手者 / AI）

- 本專案前端完全集中在單檔 `index.html`（約 8,000 行，React + `h = React.createElement` 無建置流程），修改完後**務必同步遞增 `sw.js` 的 `CACHE` 版本號**，避免 PWA 舊版快取殘留。
- 修改 `contentEditable` 的事件處理（`onBeforeInput` / `onInput` / `onKeyDown`）時，務必考量台灣繁體中文注音輸入法的 `isComposing` 狀態，不可在游標所在組字節點上直接改動 DOM。
- `applyHighlight` / `removeHighlight` 不可影響受保護元素（`.note-tag`、`.page-break`、`.print-stop`、`.li-toggle-mark`、`.search-jump-highlight`）。
