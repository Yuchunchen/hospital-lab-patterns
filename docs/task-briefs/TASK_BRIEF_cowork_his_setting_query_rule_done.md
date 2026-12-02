# TASK_BRIEF：分工規則增修 — HIS 設定表查詢可在 Cowork 執行

- 建立：2026-12-02，Cowork（vhyl）。執行：Claude Code。
- 裁定：YC 2026-12-02 在 Cowork 對話中選擇「這裡跑，並改分工規則」。當次已在 Cowork 經 Desktop Commander 呼叫中榮資料庫 launcher 完成 `vhyl-lab-reflimit-all-v01`（L2，只讀 `OPDUSR.EXMLIMT`）。

## 要改的規則

2026-11-25 的分工是「中榮資料庫查詢一律在 Claude Code」。增加一項例外：

> **HIS 設定表查詢（L0–L2、只讀設定、不涉及病人資料，例如 `OPDUSR.EXMLIMT` 參考值設定）可以在 Cowork 直接執行**，走中榮資料庫 launcher 完整流程（register → check → triage → prepare → run → collect）並寫該專案的 log；回覆中明示「本次在 Cowork 執行」。查詢結果只用來比對與寫 brief，**改 catalog、WORKLOG、git 仍在 Claude Code**。L3（病人層）查詢、ernode／opdweb live-fetch 不在此例外內。

## 要改的檔

1. `hospital-lab-patterns/docs/cowork-project-instructions.md`（git 正本）：強制規則 #5、Modes 的 Cowork 段與「例外」段、參考值生效日那一段。維護紀錄加一列。
2. `PROJECT_CONTEXT.md`：§ 0 加 2026-12-02 milestone；§ 1.5 工具分工、§ 5 Mode split、§ 9 SOP C／C-crawl 的執行歸屬同步。
3. `docs/sop-cowork-guide.md`、`docs/sop-claude-code-guide.md` 的能力表與快速參考卡。
4. `docs/workflow-changelog.md` 加一條。
5. `WORKLOG.md`。

## 成功標準

1. 上述檔案對「HIS 設定表查詢在哪裡做」的說法一致，搜尋「中榮資料庫」沒有互相矛盾的句子。
2. 例外的邊界寫清楚三件事：等級上限 L2、只讀設定不含病人資料、改檔與 git 仍歸 Claude Code。
3. `cowork-project-instructions.md` 可整份貼進 Cowork Project Instructions（無殘留舊句）。
4. 本 brief 改名 `_done`。

## 測試清單

1. 拿「`vhyl/ALP ref range 是否最新`」情境對照新規則：能判定在 Cowork 查 EXMLIMT、在 Claude Code 改 catalog。
2. 拿「`vhyl/<chartno> ALP ref`」（SOP C-crawl，要開 opdweb）對照：仍判定在 Claude Code。
3. 拿「查某醫師門診病人的 ALP 結果」（L3）對照：仍判定在 Claude Code。
4. 改過的 md 相對連結無失效。

## 完成後

- push 之前先問 YC。
- `cowork-project-instructions.md` 變更後，兩台 Cowork UI 都要重貼；push 成功後告知 Cowork 更新 Notion「開機 SOP」§ 1.0 paste 追蹤表（兩台設為 ⏳）與 Dashboard。
