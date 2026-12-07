# 程式架構與技術規格

- 文件名稱：07_TECH_ARCHITECTURE.md
- 負責部門：天工
- 文件版本：v1.2
- 最後更新日期：2026-12-08
- 資料來源及對應程式檔案：`package.json`、`vite.config.ts`、`tsconfig.json`、`vercel.json`、`netlify.toml`、`src/routes/`、`src/lib/`、`src/game/store.ts`、`shengong-store.server.ts`、`migrations/`、`.gitignore`；git 設定（唯讀）；天工 r2 提交＋天樞審核；製作人 2026-12-08 核准

## 目前正式設定

- 應用：React 19 + TypeScript（strict）+ Vite 8 + TanStack Start／Router／Query + Tailwind 4 + Zustand + Zod + Radix UI。
- 建置：`vite.config.ts` 使用 `tanstackStart`、`nitro({ preset: "vercel", serverDir: "./server" })`、PWA／auth popup 外掛。開發伺服器契約為 `0.0.0.0:8080`（根目錄平台 `AGENTS.md`）。
- 路由：`/` 掛 `GameApp`；另有 `/login`、`/api/auth/$`、`/api/cloud`、`/api/presence`、`/api/story-voice`。Better Auth（`/api/auth`）與雲端存檔（Google Identity Services + `/api/cloud`）是兩套機制；本地 `VITE_AUTH_ENABLED=false` 只關閉前者。
- 資料：Better Auth、Kysely；有 `DATABASE_URL` 走 Postgres／Neon，否則 PGLite。遷移 `migrations/0001_auth.sql`–`0005_shengong.sql`。
- 深宮榜儲存：優先 Upstash Redis（`KV_REST_API_*` 或 `UPSTASH_REDIS_REST_*`），否則資料庫；無 `DATABASE_URL` 時 PGLite，文件註明在 Vercel 上可能隨實例消失（`shengong-store.server.ts`）。
- 語音 API 讀 `ELEVENLABS_API_KEY`（環境變數，原始碼未寫死密鑰）。
- 部署設定：`vercel.json`（僅 `installCommand`）；另有 `netlify.toml`。Vercel 專案名見本地 `.vercel/project.json`（gitignored）：`qian-gu-yu`。
- Git：僅 `main` 與 `origin/main`，同為 `2a0fff6`；`main` 未設 upstream；無 tag、無 stash。遠端 `https://github.com/yenmark0904-dot/qian-gu-yu.git`。
- `presence` API 以 `VERCEL_ENV` 區隔 preview 與 production 資料。
- 此工作複本盤點時無 `node_modules/`。`.env`／`.env.local` 被 gitignore，未進版本庫。無 `.env.example`。
- `startup.sh` 內容為 `cd /workspace`，與此複本路徑 `/workspace/qgy-new` 不一致。

## 已核准但尚未實作的內容

待補充。

## 尚未核准的提案

不得把平行工作目錄或未核准方案整併進正式程式。同時存在 Vercel 與 Netlify 設定，若不使用 Netlify，去留待製作人決定。

## 已知問題

- 原始碼未發現寫死的 API 金鑰；本地 gitignored 的 `.env.local` 含 `VERCEL_OIDC_TOKEN`（不摘錄內容）。D-20261208-005 已核准輪換該 token 並刪除本機檔，**待天工執行**；本輪不刪檔、不接觸憑證。
- 預設 `npm test` 含平台／OG 腳本測試，歷史紀錄有失敗；遊戲測試另有分項指令，與預設指令不完全重合。
- H08 #17（天樞 2026-11-26 核實，情況未變）：`.gitignore` 第 27 行 `artifacts/` 為未定位規則，仍排除 `public/artifacts/`，git 追蹤為 0。D-20261208-001 已核准：先做專案外備份，再修正 `.gitignore`（只忽略根目錄 scratch），把 `public/artifacts` 納入 git。**待天工執行**；本輪不改 `.gitignore` 或程式、不做 git 寫入。

## 待確認事項

- 正式站 Redis／DATABASE_URL 是否已設定：已核准唯讀調查（D-20261208-003／QGY-20261125-001），待天工執行。
- 知識庫納入 git（先不含 `_submissions/`）已由 D-20261208-002 核准，待天工執行。本輪未執行 git 寫入。
- auth 在正式環境的實際開關。

## 修改紀錄

- 2026-11-25：知識庫初建。依據正式版程式（git `2a0fff6`）與製作人同日已核准決策整理。未改遊戲程式，亦未更新 `docs/`。

- 2026-11-26（天樞）：
  - 更新日期：2026-11-26（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：07_TECH_ARCHITECTURE.md
  - 修改內容：補登入／雲端存檔兩套機制，以及已核實的 H08 #17。未寫入上正式版口令或部署步驟（B8）。
  - 資料來源：天工 r2 提交＋天樞審核
  - 修改原因：天工歷史移轉 r2（`_submissions/tiangong/20261126-history-r2/`）C 類 9 項複核通過後，寫入已證實或已標可信度的 A 類客觀資料；B 類未寫入。
  - 是否涉及正式規格變更：否（補錄客觀歷程、索引與待決事項；未改正式規則或數值）
  - 是否已取得製作人核准：A 類由製作人指定天樞寫入；B 類未寫入，仍待裁決

- 2026-12-08（天樞）：
  - 更新日期：2026-12-08（台北時間 UTC+8）
  - 負責部門：天樞（指定寫入人）
  - 修改文件：07_TECH_ARCHITECTURE.md
  - 修改內容：將命器圖入 git、知識庫入 git、OIDC 輪換與深宮榜調查改為已核准／待天工執行。
  - 資料來源：製作人 2026-12-08 核准
  - 修改原因：登錄製作人同日以自己的話核准之五項決策（D-20261208-001～005）。本輪只更新知識庫，不做 git 寫入，不改程式或 `.gitignore`，不刪除任何檔案。
  - 是否涉及正式規格變更：是（政策與授權；執行仍待天工。閘門加強做法尚待提案核准）
  - 是否已取得製作人核准：是（D-20261208-001～005）；B1–B6、B8 仍待裁決，未改動
