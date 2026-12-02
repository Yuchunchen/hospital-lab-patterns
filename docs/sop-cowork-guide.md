# Cowork 操作指南（SOP 1 & 2）

> 本文件包含兩個 SOP：
> - **SOP-CW1**：Cowork 基本操作（開專案、設定、日常使用）
> - **SOP-CW2**：Cowork Pattern Learning 流程（用 Claude in Chrome 從內網學 regex）

> **2026-05-12 後**：當前 TODO 與 brief 順序的 single source of truth 是
> Notion 的「🛠 開機 SOP (vhyl ↔ vhtt 共用)」page,**Cowork session
> 開始時先讀那邊**(細節見 PROJECT_CONTEXT § 10)。本文件留作 Cowork 基本
> 操作 + Pattern Learning 流程的參考。

---

## SOP-CW1：Cowork 基本操作

### 前置條件

- 已安裝 Claude Desktop App（從 anthropic.com 下載）
- 已登入 Anthropic 帳號
- 已 clone 三個 repos 到 workspace root（見 `docs/bootstrap.md` Phase 2）

### 步驟 1 — 開啟專案資料夾

1. 打開 Claude Desktop App
2. 點選左上角 **「選擇資料夾」**（或 Project folder 圖示）
3. 選擇你的 workspace root：`D:\self\hospital-lab\`（兩台 desktop 統一）
4. Claude 會自動偵測到三個 repo 子資料夾

### 步驟 2 — 設定 Project Instructions

1. 進入 Cowork 的 **Project Instructions** 設定畫面
2. 打開 `hospital-lab-patterns/docs/cowork-project-instructions.md`
3. 複製裡面 ` ``` ` 區塊的純文字內容（從 `# Project: Hospital Lab Data System` 開始）
4. 貼到 Project Instructions UI
5. 把 `<workspace-root>` 改成你機器的實際路徑
6. 儲存

**驗證方式：** 開新 thread 問「現有強制規則有幾條」→ 應回答 6 條。

### 步驟 3 — 日常使用流程

| 你想做的事 | 在 Cowork 怎麼做 |
|---|---|
| 討論設計方案 | 直接開 thread 描述需求，Claude 會分析並提建議 |
| 學習新 pattern | 用觸發語法（見 SOP-CW2） |
| 寫 TASK_BRIEF | 告訴 Claude 你要做什麼，請它寫 TASK_BRIEF_xxx.md |
| Code review | 貼程式碼或指定檔案路徑，請 Claude 檢查 |
| 比較方案 | 描述兩個以上方案，請 Claude 列表比較 pros/cons |
| 畫架構圖 | 請 Claude 畫 mermaid diagram 或 SVG |

### 步驟 4 — 注意事項

- Cowork **不能** 直接 git commit/push — 這些操作在 Claude Code 做
- Cowork **不能** 直接跑 `npm run release` — 也是在 Claude Code 做
- Cowork **不改** repo 內的檔案（2026-11-25 分工改版）：改程式不分大小、
  WORKLOG、ernode／opdweb live-fetch、中榮資料庫查詢都在 Claude Code 做；
  Cowork 只做思考設計、寫 TASK_BRIEF 的內容、同步 Notion
- 例外（2026-12-02）：HIS 設定表查詢（L0–L2、只讀設定、不含病人資料，例如
  `OPDUSR.EXMLIMT` 參考值設定）可以在 Cowork 直接執行，走中榮資料庫 launcher
  完整流程並寫該專案的 log，回覆中明示「本次在 Cowork 執行」；查詢結果只用來
  比對與寫 brief，改 catalog、WORKLOG、git 仍在 Claude Code。L3（病人層）查詢
  與 ernode／opdweb live-fetch 不在例外內
- 下方 SOP-CW2 的觸發語改在 Claude Code 自動啟動；在 Cowork 輸入時，Claude
  只回一段可貼到 Claude Code 的指示（現行規則見 PROJECT_CONTEXT § 1.5、§ 9）
- 每次修改程式碼後，提醒 Claude 更新 WORKLOG.md（強制規則 #2）

---

## SOP-CW2：Cowork Pattern Learning 流程

### 前置條件

- Claude in Chrome extension 已安裝並與 Cowork 配對
  （在 Chrome 裝 Claude extension → 回 Cowork 點配對）
- 你的機器連得到醫院內網（`ernode.vghb12.<host>.gov.tw:8000`）
- 預設 opsid = `A123456789`

### 觸發語法

在 Cowork thread 直接輸入以下格式，Claude 會**自動選擇對應 SOP**：

| 你輸入的訊息 | Claude 啟動的流程 |
|---|---|
| `vhyl/[病歷號] WBC` | SOP A — 新增 pattern |
| `vhtt/[病歷號] AFP 沒抓到` | SOP F→B/D — 偵錯 |
| `Fe ref range 改成 50/175` | SOP C — 修 reference range |
| `把 Mg 從 viewer 拿掉` | SOP E — 從 manifest 移除 |

### SOP A 完整流程（以新增 pattern 為例）

```
步驟 1：你輸入觸發訊息
         例：vhyl/[病歷號] Vitamin_D

步驟 2：Claude 用 Claude in Chrome 自動操作
         ├── 開新 tab → 導航到 ernode lab page
         ├── 用 searchItem 參數過濾（比翻頁快）
         ├── 找到該 test 的真實 label 樣式
         └── 讀取 HTML 內容

步驟 3：Claude 提議 regex
         ├── 顯示找到的 label 文字
         ├── 提議 regex（含負向前瞻、alternation）
         ├── 建議 displayName / shortLabel / unit / hi / lo
         └── 確認 vhtt 跟 vhyl 命名是否相同

步驟 4：你確認
         ├── 檢查 regex 是否正確
         ├── 確認 reference range
         └── 決定放進 viewer / reporter / 兩者 / track-only

步驟 5：Claude 輸出修改指引
         ├── 完整的 catalog.js 新 entry
         ├── manifest entry（viewer.js / reporter.js）
         └── 給你貼到 Claude Code 的指令
```

### 步驟 5 輸出格式範例

Claude 確認後會印出類似這樣的內容：

```
✅ 已找到 label 樣式：「Vit. D-25(OH): 24.6 ng/mL」
建議 regex：/Vit\.\s*D[^:]*:\s*([\d.]+)/i
（vhtt 也適用 / 需要 alternation：否）

要做的修改：
1. patterns/catalog.js 新增條目：{ id:'VitD', ... }
2. patterns/viewer.js manifest 加上：{ id:'VitD', page:1, col:3, section:'維生素' }

接下來在 Claude Code 跑：
  cd hospital-lab-patterns && npm run release
  git add ... && git commit ...
```

### Chrome 自動化技巧（Claude 內部使用）

- `searchItem=<keyword>` 可過濾，比翻頁快
- 英文名搜不到時試中文（例如 `searchItem=鋁`）
- 翻頁：`&limit=20&offset=N`
- 0 筆結果 → 該病人沒做過此檢查，換病人

### 注意事項

- **隱私**：regex pattern 本身不含 PHI；真實數值只在 Cowork 對話中出現，
  不會進入 repo
- **跨醫院**：如果 vhtt 跟 vhyl label 不同，用 alternation 合併成一條
  regex，不要建兩條 catalog entry
- **確認後才動手**：Claude 提議 regex 後會等你說「OK」才繼續

---

## 快速參考卡

```
┌──────────────────────────────────────────┐
│  Cowork 能做              Cowork 不能做   │
├──────────────────────────────────────────┤
│  ✓ 討論、設計             ✗ git commit    │
│  ✓ 寫 TASK_BRIEF 內容     ✗ git push      │
│  ✓ Code review（給意見）  ✗ npm run xxx   │
│  ✓ 同步 Notion            ✗ 改任何檔案    │
│  ✓ 複述狀態               ✗ sync-patterns │
│                           ✗ Chrome 抓院內 │
└──────────────────────────────────────────┘
（2026-11-25 分工改版：右欄各項都在 Claude Code 做）
（2026-12-02 例外：HIS 設定表查詢 L0–L2、只讀設定、不含病人資料，Cowork 可做）
```

