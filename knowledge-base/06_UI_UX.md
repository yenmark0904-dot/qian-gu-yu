# 介面及互動設計規範

- 文件名稱：06_UI_UX.md
- 負責部門：琉璃
- 文件版本：v1.0
- 最後更新日期：2026-11-25
- 資料來源及對應程式檔案：`src/components/game/`、`src/styles.css`、`src/lib/og/site.json`；正式站 SSR HTML；琉璃 `profile.json`「現行已核准介面」；commit `2a0fff6`

## 目前正式設定

### 已核准介面原則（琉璃設定檔）

- 深色風格、手機文字清晰、全中文介面；以手機直式為主。
- 底部導航：墨門／召喚／圖鑑／墨寶閣／深宮榜／建言。
- 召喚頁有天命卡池與命器召喚兩池；天命卡池左鍵在當日免費召喚未用前顯示「今日免費召喚」，用過後變「單次召喚」（160 墨玉）。
- 命器閣分頁為裝備／淬鍊／圖鑑；首頁「更多」不含命器閣。
- 主線劇情與關卡放在一起，劇情有跳過／加速。

### 正式版可觀察結構

主要元件（`src/components/game/`）：`GameApp.tsx`、`Hall.tsx`、`Companion.tsx`、`Match3.tsx`、`CombatHud.tsx`、`CombatCoach.tsx`、`MainStory.tsx`、`StoryJourney.tsx`、`BondStoryVN.tsx`、`Cinematic.tsx`、`SummonStage.tsx`、`SummonReveal.tsx`、`ArtifactHall.tsx`、`ArtifactRefine.tsx`、`ArtifactSummon.tsx`、`Raid.tsx`、`Shengong.tsx`、`Codex.tsx`、`Letters.tsx`、`QuestBook.tsx`、`QuickEquip.tsx`、`Shop.tsx`、`CloudSave.tsx`、`Settings.tsx`、`DailyGift.tsx`、`Survey.tsx`、`AdultGate.tsx` 等。樣式含 `src/styles.css` 與各模組 css。

正式站預設大廳可見：標題「千古遇」、副標「R → S → SS → SSR」、墨玉 8000／墨痕 0、陪伴空狀態「一席清風，靜候相逢」、命器閣第 5 關鎖定、星數 0／150。

字型：Noto Serif TC 與自訂行書 `qgy-xingshu.woff2`。尊重 `prefers-reduced-motion` 的邏輯存在於召喚等演出。

## 已核准但尚未實作的內容

歷史 UI_V12 記載當時未完成瀏覽器端 360／390／430 實測與指定截圖；是否其後已補，本次未重測，不得稱為已通過。

## 尚未核准的提案

介面原型應放部門資料夾（設定檔舉例 `/workspace/liuli/`），不得直接改正式程式。

## 已知問題

- 深宮榜在 `durable === false` 時會顯示「測試版：排行榜暫存於伺服器記憶體，可能隨時重置。」正式站是否仍出現此提示，待實測（見 QGY-20261125-001）。
- 正式頁仍注入 `https://grok.com/grok-app-builder/extensions.js`（平台契約要求），對外形象待星語／製作人確認。

## 待確認事項

- 後四章鎖定文案「內容更新中，暫未開放」是否維持：見 QGY-20261125-005。
- 不同機寬溢位：待明鏡／琉璃以正式版複驗。

## 修改紀錄

- 2026-11-25：知識庫初建。依據正式版程式（git `2a0fff6`）整理。未改遊戲程式，亦未更新 `docs/`。
