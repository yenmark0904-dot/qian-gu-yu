# 《千古遇》多 AI 協作知識庫使用說明及索引

- 文件名稱：README.md
- 負責部門：天樞（專案總監）維護；全體 AI 開工作業前必讀
- 文件版本：v1.2
- 最後更新日期：2026-12-08
- 資料來源及對應程式檔案：製作人 2026-11-25 知識庫建置需求；正式版程式位於 `/workspace/qgy-new`（git `2a0fff6`）；正式站 https://qian-gu-yu.vercel.app；天工 r2 提交＋天樞審核；製作人 2026-12-08 核准

## 目前正式設定

本目錄是《千古遇》十個部門 AI 的共用知識來源，位置為 `/workspace/qgy-new/knowledge-base/`。

**規格依據（2026-11-25 製作人已核准）：** `knowledge-base/` 是唯一現行規格依據。專案根目錄 `docs/` 降級為歷史紀錄，只供查證，不再更新；不得修改、移動或刪除 `docs/` 內既有檔案。若 `docs/` 與本知識庫或正式程式衝突，以知識庫所載之正式設定（並以程式與決策紀錄為準）為現行依據，`docs/` 僅作溯源。

全體 AI 並須遵守製作人 2026-11-25 已核准之〈共用專案知識庫存取規範〉（全文見 `AGENTS.md`，決策見 `10_DECISION_LOG.md`）：每次任務先讀最新知識庫，不得只靠過往記憶；記憶與已核准文件衝突時以文件為準；文件與程式不一致須回報、不得擅自修正；完成後更新職責範圍內文件並留交接紀錄；無法存取知識庫須通知製作人；未核准提案不得寫入正式規格。


**兩份 AGENTS.md 不可混淆：**

| 檔案 | 性質 |
|---|---|
| `/workspace/qgy-new/AGENTS.md` | 平台契約（Grok App Builder／沙盒預覽、Vite 埠口、授權開關等）。非本遊戲工作室規範。 |
| `/workspace/qgy-new/knowledge-base/AGENTS.md` | 《千古遇》AI 工作室最高共同規範與協作流程。 |

版本用語（必須嚴格區分）：

- **正式版**：已部署於 https://qian-gu-yu.vercel.app，對應 git 分支 `main`、commit `2a0fff6a4df0538c1b2189f0decfb22ec2691b28`。前端靜態資源雜湊與本地 `.vercel/output/static/assets/` 既有產物相符。部署 ID `dpl_Q8dxUJDLZag1DApfwv7B9e6HJ72K` 為 2026-11-08 t594 的正式部署；2026-11-15 是把該正式版同步進 git 的日期，不是部署日。線上是否仍為同一部署 ID 尚未由 HTTP 標頭獨立核對。
- **開發版**：git 目前只有 `main`，沒有獨立 develop 分支。共用電腦上 `/workspace/qgy-*` 等平行工作目錄**不是**正式版，也尚未核可整併。
- **測試版**：單元測試、Playwright 腳本、根目錄 gitignored 測試紀錄，以及深宮榜在非耐久儲存時的「測試版」提示。測試通過 ≠ 正式上線。
- **未核准提案**：文件、設定檔或平行目錄中的方案，在製作人核准並由天工依授權實作之前，不得寫成已完成。

### 開始工作前（必做）

1. 閱讀本 README。
2. 閱讀 `AGENTS.md`（本目錄，非根目錄平台契約）。
3. 閱讀 `14_CURRENT_STATUS.md`。
4. 閱讀自身 `agents/` 職責文件。
5. 閱讀本次任務相關知識庫文件。
6. 確認目前程式版本（`git log -1`、`git status`）及相關規格。
7. 檢查 `11_TASK_HANDOFF.md` 是否已有其他 AI 正在處理的衝突任務（同一程式檔不得並行修改，除非已有經核准的分支／合併計畫）。

### 完成工作後（必做）

1. 更新自身負責的知識庫文件。
2. 記錄實際修改內容、影響範圍、測試結果及證據、已知風險。
3. 更新 `11_TASK_HANDOFF.md`，並提供下一位負責 AI 所需資料與可轉交提示詞。
4. 若涉及重大規格變更，必須等待製作人核准。不得擅自改正式程式、刪資料或部署。

### 文件索引

| 文件 | 內容 | 維護部門 |
|---|---|---|
| [README.md](README.md) | 使用說明與索引 | 天樞 |
| [AGENTS.md](AGENTS.md) | 最高共同規範與協作流程 | 天樞 |
| [00_PROJECT_OVERVIEW.md](00_PROJECT_OVERVIEW.md) | 專案總綱 | 天樞 |
| [01_WORLD_AND_STORY.md](01_WORLD_AND_STORY.md) | 世界觀與劇情 | 墨言 |
| [02_CHARACTERS.md](02_CHARACTERS.md) | 角色資料庫 | 司命 |
| [03_GAME_SYSTEMS.md](03_GAME_SYSTEMS.md) | 遊戲系統規格 | 玄策 |
| [04_COMBAT_BALANCE.md](04_COMBAT_BALANCE.md) | 戰鬥數值、技能及公式 | 衡玉 |
| [05_ART_GUIDELINES.md](05_ART_GUIDELINES.md) | 美術素材及風格規範 | 丹青 |
| [06_UI_UX.md](06_UI_UX.md) | 介面及互動設計 | 琉璃 |
| [07_TECH_ARCHITECTURE.md](07_TECH_ARCHITECTURE.md) | 程式架構與技術規格 | 天工 |
| [08_QA_REPORTS.md](08_QA_REPORTS.md) | 測試報告及 BUG 紀錄 | 明鏡 |
| [09_MARKETING.md](09_MARKETING.md) | 行銷與營運 | 星語 |
| [10_DECISION_LOG.md](10_DECISION_LOG.md) | 製作人決策紀錄 | 天樞 |
| [11_TASK_HANDOFF.md](11_TASK_HANDOFF.md) | 跨部門任務交接 | 天樞（會辦各部） |
| [12_CHANGELOG.md](12_CHANGELOG.md) | 版本更新紀錄 | 天工／天樞 |
| [13_ROADMAP.md](13_ROADMAP.md) | 開發路線圖 | 天樞 |
| [14_CURRENT_STATUS.md](14_CURRENT_STATUS.md) | 目前專案實際狀態 | 天樞 |

### 部門職責文件索引

| 檔案 | 部門 | 代號 |
|---|---|---|
| [agents/01_tianshu.md](agents/01_tianshu.md) | 專案總監 | 天樞 |
| [agents/02_xuance.md](agents/02_xuance.md) | 遊戲系統企劃 | 玄策 |
| [agents/03_moyan.md](agents/03_moyan.md) | 劇情編劇 | 墨言 |
| [agents/04_siming.md](agents/04_siming.md) | 角色設計 | 司命 |
| [agents/05_tiangong.md](agents/05_tiangong.md) | 程式工程 | 天工 |
| [agents/06_hengyu.md](agents/06_hengyu.md) | 戰鬥數值策劃 | 衡玉 |
| [agents/07_mingjing.md](agents/07_mingjing.md) | 獨立 QA 測試 | 明鏡 |
| [agents/08_danqing.md](agents/08_danqing.md) | 美術總監 | 丹青 |
| [agents/09_liuli.md](agents/09_liuli.md) | UI／UX 設計 | 琉璃 |
| [agents/10_xingyu.md](agents/10_xingyu.md) | 行銷營運 | 星語 |

讀取權限：全體可讀本知識庫與 `/workspace/qgy-new`（了解現況）。寫入本知識庫時只更新自己維護範圍，不得改遊戲程式、素材、Git 或部署；改程式與部署僅天工可做，且須製作人授權。

## 已核准但尚未實作的內容

待補充（知識庫本身已建立；遊戲功能面見各專題文件）。

## 尚未核准的提案

見 `11_TASK_HANDOFF.md` 中狀態為「待製作人核准」的任務單。

## 已知問題

- 根目錄 `docs/` 多份文件已過期，與正式程式不一致；知識庫以程式與有證據的決策為準，並標出衝突。
- 各部門 `profile.json` 的「目前團隊實況」彼此不一致（例如是否已建立其他機器人、天工顯示名稱）。以 2026-11-25 實況為準：十份設定檔均存在於共用電腦。

## 待確認事項

- 知識庫納入 git（先不含 `_submissions/`）已由 D-20261208-002 核准，待天工執行。本輪未執行任何 git 寫入。
- 正式環境深宮榜是否已接耐久儲存：QGY-20261125-001 已核准唯讀調查（D-20261208-003），待天工執行。

## 修改紀錄

- 2026-11-25：知識庫初建。

- 2026-11-26（天樞）：
  - 更新日期：2026-11-26（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：README.md
  - 修改內容：正式版用語改為：部署於 2026-11-08 t594，git 同步於 2026-11-15。
  - 資料來源：天工 r2 提交＋天樞審核
  - 修改原因：天工歷史移轉 r2（`_submissions/tiangong/20261126-history-r2/`）C 類 9 項複核通過後，寫入已證實或已標可信度的 A 類客觀資料；B 類未寫入。
  - 是否涉及正式規格變更：否（補錄客觀歷程、索引與待決事項；未改正式規則或數值）
  - 是否已取得製作人核准：A 類由製作人指定天樞寫入；B 類未寫入，仍待裁決

- 2026-12-08（天樞）：
  - 更新日期：2026-12-08（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：README.md
  - 修改內容：將知識庫入 git、深宮榜調查的待決定字樣改為已核准／待天工執行，並註明知識庫先不含 `_submissions/`。
  - 資料來源：製作人 2026-12-08 核准
  - 修改原因：登錄製作人同日以自己的話核准之五項決策（D-20261208-001～005）。本輪只更新知識庫，不做 git 寫入，不改程式或 `.gitignore`，不刪除任何檔案。
  - 是否涉及正式規格變更：是（政策與授權；執行仍待天工。閘門加強做法尚待提案核准）
  - 是否已取得製作人核准：是（D-20261208-001～005）；B1–B6、B8 仍待裁決，未改動
