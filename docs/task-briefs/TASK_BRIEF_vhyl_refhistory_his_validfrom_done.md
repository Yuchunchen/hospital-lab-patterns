# TASK_BRIEF：玉里 refHistory 起日依 HIS 設定表校正（18 筆）

- 建立：2026-12-02，Cowork（vhyl）。執行：Claude Code（vhyl）。
- 依據：中榮資料庫任務 `vhyl-lab-reflimit-all-v01`（L2，只讀設定表 `OPDUSR.EXMLIMT`，2026-12-02 實跑 1,469 列）。成果包：Dropbox `中榮資料庫/SQL_Results/20261202_檢驗參考值_EXMLIMT全表設定`（整理後可能移入主題資料夾）。
- 前情：2026-11-25 ALP 已依同一張表由 2025-06-04 改為 2025-05-23；WORKLOG 當時記「另有 17 筆 `validFrom:'2025-06-04'` 未查」。本 brief 處理這 17 筆，另加 GOT 第三版 1 筆。

## 要做的事

只改 `patterns/catalog.js` 內 `machine:'vhyl'` 的 `validFrom` 與 `source`，**上下限一律不動**。

### A. `validFrom:'2025-06-04'` → `'2025-05-23'`（17 筆）

HIS 這 16 個項目的新版設定 BEGINDATE 都是 20250523，舊版 ENDDATE 都是 20250522。

| catalog id | HIS 院內碼／項目 | HIS 新版數值（男；女） | 與 catalog |
| --- | --- | --- | --- |
| TP | 90111100／RTTP | 6.4–8.3 | 一致 |
| Albumin | 90111100／RTALB | 3.5–5.2 | 一致 |
| GOT（第二版） | 90111200／RTGOT | 11–34 | 一致 |
| GPT | 90111200／RTGPT | 0–44；0–33（原文 M:<45,F:<34） | 見「邊界」 |
| RGT | 90111612／RTRGT | 0–54；0–37（原文 M:<55,F:<38） | 見「邊界」 |
| TBIL | 90111200／RTBILT | 0.2–1.2 | 一致 |
| DBIL | 90111200／RTBILD | 0–0.5 | 一致 |
| HDLC | 90111617／RTHDLC | 下限 41；51（原文 M:>40,F:>50） | 見「邊界」 |
| GluAC | 90121701、90131199／RTGLU | 74–100 | 一致 |
| BUN（<50 歲、≥50 歲兩筆） | 90111100、90111101／RTBUN | 原文 <50y F7.0–18.7,M8.9–20.6；>50y F9.8–20.1,M8.4–25.7 | 一致（HIS 數值欄不分年齡，catalog 依原文分齡） |
| CREAT | 90111100／RTCREAT | 0.6–1.2；0.5–1.0 | 一致 |
| UA | 90111200、90111208／RTUA | 3.3–7.7；2.5–6.2 | 一致 |
| Ca | 90111100／RTCA | 8.4–10.2 | 一致 |
| Fe | 90111400／RTFE | 65–175；50–170 | 一致 |
| TIBC | 90111400／RTTIBC | 數值欄 135–415；120–480，原文 M:135-485,F:119-410 | catalog 同原文；HIS 自相矛盾，**不改值**，待 YC 問檢驗科 |
| AFP | 91141314／RTRADI01 | 0.89–8.78 | 一致 |

### B. GOT 第三版 `validFrom:'2026-02-02'` → `'2026-01-19'`（1 筆）

HIS：90111200／RTGOT 第二版 ENDDATE 20260118，第三版 BEGINDATE 20260119，5–34。

### C. `source` 改寫

比照 ALP：`HIS OPDUSR.EXMLIMT 設定(PFKEY <院內碼>／<項目>,BEGINDATE <8碼>;2026-12-02 中榮資料庫 vhyl-lab-reflimit-all-v01)`。原 source 內有用的上下文（例如「30pt full cohort」）可留在後面。

### D. 「邊界」只查不改，回報給 YC

GPT、RGT、HDLC 三項，catalog 把原文的 `<45`、`<38`、`>40` 存成 `refHi:45`、`refHi:38`、`refLo:40`。請讀 viewer 判讀程式確認比較方式：若 `value > refHi` 才標紅，則男性 GPT 剛好 45 不會標，而 HIS（上限 44）會標。確認後在回報中寫明「一致／差一個邊界值」，是否改值由 YC 決定。PSA（catalog `<4`，HIS `≤4.0`）、CA125（catalog `<35`，HIS `≤35`）同一類，一併回報。

## 成功標準

1. catalog 中 `machine:'vhyl'` 且 `validFrom:'2025-06-04'` 的筆數為 0；`'2025-05-23'` 的筆數為 18（原 ALP 1 筆＋本次 17 筆）。
2. GOT 的 vhyl 三筆 validFrom 依序為 1900-01-01、2025-05-23、2026-01-19。
3. `git diff` 中 catalog.js 只有 `validFrom` 與 `source` 兩種欄位變動，沒有任何 `refLo`／`refHi`（含 M／F、age）變動；vhtt 與 `*` 筆完全沒動。
4. `npm run validate`、`npm run release`、`npm run test:refhistory` 全過；viewer、reporter 各跑 `sync-patterns`。
5. WORKLOG.md（三個 repo）已更新；本 brief 改名 `_done`，與最後一個 commit 同一輪。

## 測試清單（每條對應一個判讀行為，用真實檔跑 `resolveRef`）

1. 玉里 2025-05-22 的 TP 套舊值 6.6–8.7；2025-05-23 套新值 6.4–8.3。
2. 玉里 2025-05-30 女性 CREAT 套新值 0.5–1.0（修正前會套舊值 0.5–0.9）。
3. 玉里 2025-05-25 男性 Fe 套 65–175（修正前套 33–193）。
4. 玉里 2025-05-25、45 歲男性 BUN 套 8.9–20.6；60 歲女性套 9.8–20.1。
5. 玉里 2026-01-18 的 GOT 套 11–34；2026-01-19 與 2026-01-25 套 5–34（修正前 1/25 套 11–34）。
6. 玉里 2025-05-23 的 AFP 下限為 0.89。
7. 台東同日期的 TP、GOT、CREAT 結果與修改前相同（不受影響）。
8. 民國年日期輸入（例如 114/05/23）得到與西元相同結果。

## 注意

- 三個 repo 本機都有 2026-11-25 ALP 的未推送 commit（GitHub main 停在 11/09）。push 之前先問 YC；可與本次一併推。
- reporter 三個 HTML 都會有 diff（inline 整份 catalog）。
- push 成功後告知 Cowork，同步 Notion Dashboard。

## 本次查核的其他結果（不需動作，供 WORKLOG 引用）

- 穩定項目與 HIS 現行設定一致：WBC、RBC、Hb、HCT、MCV、Platelet（CBC(YL) 91440020）、CHOL、TG、LDL、HbA1c、Na、K、Cl、P、Mg、TSAT、Ferritin、iPTH、VitB12、FolicAcid、TSH、FreeT4、CEA、CA199、UACR（<30）、UPCR（<150）。
- catalog 最後一版之後，HIS 沒有再改這些項目；2026 年的設定異動（Free T3、腎利先鋒 UACR 的 microalbumin、登革熱、呼吸道 PCR、LA、VMA、CKMB、IgG）都不是 catalog 判讀上下限的項目。
- 未在 HIS 找到對應設定、未核對：Aluminum、FreeCa、UIBC。
- CD4 在 HIS 有參考值（292–1366 cells/µL，2024-10-01 起），catalog 沒有；要不要加由 YC 決定。
