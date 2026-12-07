# 《千古遇》專案總綱

- 文件名稱：00_PROJECT_OVERVIEW.md
- 負責部門：天樞
- 文件版本：v1.1
- 最後更新日期：2026-11-26
- 資料來源及對應程式檔案：正式程式 `/workspace/qgy-new`（git `2a0fff6`）；正式站 https://qian-gu-yu.vercel.app；`package.json`、`src/game/data.ts`、`src/routes/index.tsx`；製作人 2026-11-25 知識庫與協作規範決策；天工 r2 提交＋天樞審核

## 目前正式設定

《千古遇》是國風乙女向網頁遊戲：以中國歷史男性角色為核心，結合乙女戀愛劇情、三消戰鬥、抽卡、角色養成、命器與排行榜。

- 正式站：https://qian-gu-yu.vercel.app（頁面標題「千古遇」，`lang="zh-Hant"`）。
- 程式與版本庫：`/workspace/qgy-new`，遠端 `https://github.com/yenmark0904-dot/qian-gu-yu.git`，目前僅 `main`，HEAD `2a0fff6`。工作樹在知識庫建立前為乾淨狀態。
- 技術棧：React 19、TypeScript、Vite 8、TanStack Start／Router、Tailwind CSS 4、Zustand、Zod；部署於 Vercel（另有未使用確認的 `netlify.toml`）。
- 現行規格依據：本知識庫（`knowledge-base/`）。根目錄 `docs/` 為歷史紀錄，只供查證，不再更新。
- 製作人為唯一最高決策者。十個部門 AI：天樞、玄策、墨言、司命、天工、衡玉、明鏡、丹青、琉璃、星語。改程式與部署僅天工可做，且須製作人授權。
- 角色 65 人（SSR 5／SS 10／S 20／R 30）。主線目前只開放序章與秦朝篇。

## 已核准但尚未實作的內容

見各專題文件與 `13_ROADMAP.md`。材料「溯緣露」在正式程式標為待開放。後四章劇情資料已在庫但對玩家鎖定（11-08 t572 部署、11-15 git 記錄）。

## 尚未核准的提案

見 `11_TASK_HANDOFF.md` 中「待製作人核准」任務。共用電腦上 `/workspace/qgy-*` 等平行目錄非正式版，不得視為已核准方案。

## 已知問題

- 根目錄 `docs/` 與現行程式有多處衝突，已降級，不得再當現行規格。
- `package.json` 的 `name` 仍為 `app-builder-workspace`。
- 專案根目錄無遊戲 README。
- 各部門設定檔「團隊實況」彼此不一致。

## 待確認事項

- 知識庫是否納入 git：待製作人決定。
- 正式環境深宮榜是否已接耐久儲存：見 QGY-20261125-001。
- 正式部署 ID 是否仍為 `dpl_Q8dxUJDLZag1DApfwv7B9e6HJ72K`：前端產物高度吻合，部署 ID 未由 HTTP 標頭獨立核對。

## 修改紀錄

- 2026-11-25：知識庫初建。依據正式版程式（git `2a0fff6`，git 記錄 2026-11-15 15:59:15 台北時間 UTC+8；對應正式部署 2026-11-08 t594）、正式站 https://qian-gu-yu.vercel.app，以及製作人同日已核准決策整理。未改遊戲程式，亦未更新 `docs/`（已降級為歷史紀錄）。

- 2026-11-26（天樞）：
  - 更新日期：2026-11-26（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：00_PROJECT_OVERVIEW.md
  - 修改內容：註明正式部署為 11-08、git 記錄為 11-15。
  - 資料來源：天工 r2 提交＋天樞審核
  - 修改原因：天工歷史移轉 r2（`_submissions/tiangong/20261126-history-r2/`）C 類 9 項複核通過後，寫入已證實或已標可信度的 A 類客觀資料；B 類未寫入。
  - 是否涉及正式規格變更：否（補錄客觀歷程、索引與待決事項；未改正式規則或數值）
  - 是否已取得製作人核准：A 類由製作人指定天樞寫入；B 類未寫入，仍待裁決
