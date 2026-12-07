# 版本更新紀錄

- 文件名稱：12_CHANGELOG.md
- 負責部門：天工／天樞
- 文件版本：v1.1
- 最後更新日期：2026-11-26
- 資料來源及對應程式檔案：git log（唯讀）：`3b12d52`、`2a0fff6`；正式站檢查紀錄 2026-11-25；天工 r2 提交＋天樞審核；H06 僅採納 A 級部署列

## 目前正式設定

Git 可查版本僅兩筆（時間已換算為台北時間 UTC+8）：

### 2026-11-05 21:39:16　`3b12d52`

- 說明：千古遇 initial public release
- 作者：yenmark0904-dot
- 細項清單：待補充（無更詳細的已核准變更說明可引用）。

### 2026-11-15 15:59:15　`2a0fff6`（目前正式版對應 commit；此日為 git 同步，不是部署日）

- 說明：千古遇 2026-11-15：同步正式版 dpl_Q8dxUJDLZag1DApfwv7B9e6HJ72K
- 對應正式部署為 2026-11-08 t594（見下表最後一列）。要點見 `10_DECISION_LOG.md` D-20261115-001。
- 分支：`main`（與本地所知 `origin/main` 相同）。無 tag。t597 是此次 git 記錄，不是一筆新的 production 部署。

### 2026-11-08 正式部署歷程（僅 A 級／已證實；時間為台北時間 UTC+8）

來源：提交稿 H06。只寫入部署 ID 與時間有佐證、且內容另有 `PROD-DEPLOY.md`、報告或 git 佐證的列。部分證實（B）與待確認（C）列不寫入本檔；完整分級見 H06。

| 時間 | 部署 ID | 內容（報告／git 摘要） | 內容來源 |
|---|---|---|---|
| 11-08 16:41 | dpl_6wNPftP3yGywkk6aPKevkssrtnPY | t527：方案 C、深宮下限 30、劇情關卡同頁 | `/workspace/qgy-story-levels-t525/PROD-DEPLOY.md` |
| 11-08 17:02 | dpl_EymdYxtvM1eouEEzCZi2jfhv2hJM | t528–t530 戰鬥 HUD／補血 | `/workspace/qgy-combat-hud-t528/PROD-DEPLOY.md` |
| 11-08 17:20 | dpl_BaayNwmPJDTYUG8F3V9QDCUxj4fq | t531–t533 四位 SSR 去背 | `/workspace/qgy-ssr-cutout-t531/PROD-DEPLOY.md` |
| 11-08 17:30 | dpl_953T4Yp1G7mwR5WPwBNWZsF3f3cB | t542 命器機率、角色圖用法 | `/workspace/qgy-prod-deploy-t542/PROD-DEPLOY.md` |
| 11-08 17:36 | dpl_DA7FrQtoHZVKh2NA35ZxW9vMz7m7 | t546 陪伴／故事站立圖 | `/workspace/qgy-prod-deploy-t546/PROD-DEPLOY.md` |
| 11-08 17:41 | dpl_3mfvuTXMYZhRLUHJXExWDzgduoVj | t548 站立圖去黑底 | `/workspace/qgy-prod-deploy-t548/PROD-DEPLOY.md` |
| 11-08 19:06 | dpl_2bP7pUJ7Pq9hz941FdnmEknDfFRe | t552 李白素材 | `/workspace/qgy-prod-deploy-t552/PROD-DEPLOY.md` |
| 11-08 19:08 | dpl_5sfBwhhqW1v1uTMNq8bx25ieaXxQ | t553 站立圖與李白角色圖 | `/workspace/qgy-prod-deploy-t553/PROD-DEPLOY.md` |
| 11-08 19:40 | dpl_3YPVsmbUeQhDKYj9kvcqTKMycYtw | t556 殘黑／髮縫 | `/workspace/qgy-prod-deploy-t556/PROD-DEPLOY.md` |
| 11-08 20:45 | dpl_AubJHAktgQZgPkchbDMR42gRGiAZ | t566 戰鬥、聲線、墨厄去背版 | `/workspace/qgy-prod-deploy-t566/PROD-DEPLOY.md` |
| 11-08 21:12 | dpl_FcQQ8QneS1MywfaasZJ4TELR4F6i | t570 主線中文語音 | `/workspace/qgy-prod-deploy-t570/PROD-DEPLOY.md` |
| 11-08 21:27 | dpl_HZzdWPSzrjqhgPo9i7u8Znz9TJq5 | t572 後四章鎖定 | `/workspace/qgy-prod-deploy-t572/PROD-DEPLOY.md` |
| 11-08 21:39 | dpl_3VXwJZiXfLnSFUE4acL4uMRUn11C | t576 蘭陵王站立圖 | `/workspace/qgy-prod-deploy-t576/PROD-DEPLOY.md` |
| 11-08 22:42 | dpl_Q8dxUJDLZag1DApfwv7B9e6HJ72K | t594 免費召喚併入單次鍵（現行正式版） | `/workspace/bg/prev_prod.txt`；git `2a0fff6` 訊息 |

### 2026-11-25 知識庫

- 新增 `/workspace/qgy-new/knowledge-base/`（尚未決定是否納入 git）。不構成遊戲版本變更。

## 已核准但尚未實作的內容

無。

## 尚未核准的提案

不得把未整合的平行目錄變更寫進本changelog，以免被誤認為已上線。

## 已知問題

Git 僅兩筆 commit。11-08 當日另有多筆正式部署；本檔只收 A 級。B／C 級（含 t588／t590 內容與部分回滾點）見提交稿 H06，不當作確定紀錄。

## 待確認事項

後續正式版更新是否改以語意化版本號（例如 v1.x）：待補充。

## 修改紀錄

- 2026-11-25：知識庫初建。僅收錄有 git 或製作人證據的版本與狀態，不編造路線或發布說明。

- 2026-11-26（天樞）：
  - 更新日期：2026-11-26（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：12_CHANGELOG.md
  - 修改內容：註明 11-15 為 git 同步、11-08 為部署日；只寫入 H06 的 14 筆 A 級正式部署。
  - 資料來源：天工 r2 提交＋天樞審核
  - 修改原因：天工歷史移轉 r2（`_submissions/tiangong/20261126-history-r2/`）C 類 9 項複核通過後，寫入已證實或已標可信度的 A 類客觀資料；B 類未寫入。
  - 是否涉及正式規格變更：否（補錄客觀歷程、索引與待決事項；未改正式規則或數值）
  - 是否已取得製作人核准：A 類由製作人指定天樞寫入；B 類未寫入，仍待裁決
