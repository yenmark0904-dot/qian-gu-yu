# 美術素材及風格規範

- 文件名稱：05_ART_GUIDELINES.md
- 負責部門：丹青
- 文件版本：v1.1
- 最後更新日期：2026-11-26
- 資料來源及對應程式檔案：`public/` 實際檔案；`public/cg/README.md`；丹青 `profile.json`「統一美術風格」與「現行已核准美術規則」；commit `2a0fff6`（李白、周瑜、蘭陵王立繪與角色圖更新；墨厄動畫改回原影片不去背）；天工 r2 提交＋天樞審核

## 目前正式設定

### 風格（丹青設定檔，已寫入職責）

純二次元日系乙女畫風，融合中國歷史服飾與唯美古風。拒絕真人感、照片感、寫實、3D 建模感及過度塑膠質感。角色不得撞臉；修改既有圖不得擅自改色調、構圖、服裝、表情或姿勢。製作人提供的圖片一律照原圖使用。

### 已核准製作規則（丹青設定檔）

- 一般角色圖 `/portraits/{id}.jpg` 保留原圖背景，絕不去背。
- 站立去背立繪 `/sprites/{id}.png` 只用在故事劇情與首頁陰伴（設定檔用字）。
- 去背時服裝上的黑色、白色、米色部位不得挖空或降低透明度；只挖髮絲縫隙。
- 墨厄動畫使用原始影片（含原背景，不去背）。commit `2a0fff6` 亦載「墨厄動畫改回原影片（不去背）」。
- 未經製作人提供，不得自行設定或生成 SS 定情 CG。
- SSR 專屬 CG 放 `public/cg/<id>.jpg`，建議長邊約 ≤1920、直式 9:16 為原則（見 `public/cg/README.md`）。

### 正式版現有素材盤點（2026-11-25）

- 角色 JPG：65 + `hall.jpg`；額外 PNG：lanling、libai、liuche、zhouyu。
- 陪伴縮圖 65；命器圖 27 + `placeholder.svg`（共 28 檔，位於工作樹 `public/artifacts/`）。其中 `tiema-hanfeng.png`（約 1.7 MB）、`wangyue-yinling.png`（約 2.0 MB）**檔案存在**，不是 `placeholder.svg`（1,234 bytes）；是否為製作人正式圖，待丹青目視確認，不得再寫「缺圖」。這 28 個檔目前不被 git 追蹤（原因見 07／14 的 H08 #17）。
- 玉石：`public/jade/`（含回春玉 `jade-6-chun@2x.webp` 等）。
- 鎮厄司影像／影片：`public/raid/moe-{normal,elite,sovereign}.{mp4,png,webp}`。
- 背景：`public/bg/` 3 張；墨紋 `public/effects/mo-wen.webp`；召喚門 `public/summon/gate-closed.webp`。
- 字型：`public/fonts/qgy-xingshu.woff2`（附 OFL）。
- 圖示與分享圖：`moyu`／`mohen`、`favicon.svg`、`og.jpg`、`x-banner.jpg`。
- 語音 45 個 mp3（僅 15 位 SSR+SS）；序章 CG 在 `public/cg/prologue/`。
- `public/enemies/` 不存在（歷史文件曾規劃墨厄靜態圖槽位）。

## 已核准但尚未實作的內容

去背站立圖實際檔案：`public/sprites/` 只有 `lanling`、`libai`、`liuche`、`zhouyu` 四張；秦始皇故事／陪伴用 `/cg/prologue/qin.png`（`src/game/companion-art.ts`），沒有 `/sprites/qin.png`。其餘約 60 位尚無去背立繪。S／R 無專屬語音。五朝故事主視覺等，歷史 UI 報告列為選配、非阻擋項。

## 尚未核准的提案

待補充。丹青成品應放在部門資料夾（設定檔舉例 `/workspace/danqing/`）交付，不得直接覆蓋 `/workspace/qgy-new`；入庫僅天工得做，且須製作人授權。

## 已知問題

- 歷史文件提到的部分截圖目錄（如 `/workspace/bg/home-screenshots/` 的 ui-v12）當時標示未生成，非正式素材。
- 共用電腦另有 `qgy-art-t*` 平行目錄，非正式版。

## 待確認事項

- 立繪更新後（李白、周瑜、蘭陵王）全介面是否已一致：待丹青／琉璃目視核對。
- 鐵馬寒鋒、望月銀鈴命器圖是否為製作人正式圖：待丹青目視確認。


## 修改紀錄

- 2026-11-25：知識庫初建。依據正式版程式（git `2a0fff6`）整理。未改遊戲程式，亦未更新 `docs/`。

- 2026-11-26（天樞）：
  - 更新日期：2026-11-26（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：05_ART_GUIDELINES.md
  - 修改內容：補站立圖實際檔案清單；命器圖鐵馬寒鋒／望月銀鈴改為檔案存在、待丹青目視確認。未改玉石名稱（B3）。
  - 資料來源：天工 r2 提交＋天樞審核
  - 修改原因：天工歷史移轉 r2（`_submissions/tiangong/20261126-history-r2/`）C 類 9 項複核通過後，寫入已證實或已標可信度的 A 類客觀資料；B 類未寫入。
  - 是否涉及正式規格變更：否（補錄客觀歷程、索引與待決事項；未改正式規則或數值）
  - 是否已取得製作人核准：A 類由製作人指定天樞寫入；B 類未寫入，仍待裁決
