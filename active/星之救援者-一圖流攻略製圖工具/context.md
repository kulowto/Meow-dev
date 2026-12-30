# 星之救援者 一圖流攻略製圖工具 工作上下文
更新時間：2026-12-30 14:00

## 當前任務
GUI 開發：G1～G7 ✅、G8 🔄（6 項延後）；12-30 插入「資料站更新檢查」功能已完成、等使用者驗收；之後進行「流程 / 排版整合」（清單見待續事項）。
- 文件導覽：`README.md` 總清單｜`docs/06` GUI 進度表 + 各階段實作 / 驗收紀錄（**細節都在這裡**）｜`docs/07` 爬蟲｜`docs/08` 資料格式｜`docs/名稱對照表.md`
- 給客戶 / AI 的說明：`scraper/(AI_Read) 爬蟲安裝與使用說明.md`、`gui/(AI_Read) GUI 安裝與使用說明.md`

## 已完成
- 資料層：爬蟲 T1～T4 + 開花版 / 新星爆發（62 角色、skills 70 筆、assets 970 張）→ docs/07
- GUI G1～G7 全部驗收通過（G6 修正 23 輪）→ docs/06；G8 檢查 + GUI 安裝說明完成，待決定 6 項延後（見待續）
- 2026-12-30：萊希蝶夢 / 卡奈莉亞夜幕前夕技能資料更新（必殺技與新星爆發改動）；資料站更新檢查功能（官方韓文公告觸發 → 比對 starsavior-db → GUI 黃 / 藍提示）→ docs/06「資料站更新檢查」

## 待續事項
- ⭐ 問使用者是否補新阿爾克那 **Dance of Dawn**（7106501，卡奈莉亞）+ 新潛力 11065：firecrawl 重抓 `espr_arcanas.html`、`espr_potentials.html`（約 2～3 credits）→ `scrape_espr.py` → `asset_sizes.py` → ESPR 已收錄才 `check_updates.py --baseline` → `check_updates.py --force` 確認黃框消失
- 等使用者驗收更新檢查功能（提示條樣式、節錄內容）→ docs/06 標 ✅
- **流程 / 排版整合**（使用者挑項目 + 補客戶需求；一次一兩項，邏輯改動先給規劃；記到 docs/06 新章節）。我建議順序：A2 + A3 → A1 → B5 → B1 + B2；A5 對客戶實用
  - A1 模組導覽列 + 已填 / 未填 / ⚠｜A2 頁首固定、缺什麼寫在存檔鈕旁、Ctrl+S｜A3 提醒彙整成檢查清單｜A4 新建先選角色｜A5 複製成新流派｜A6 清單搜尋 / 篩選｜A7 寬螢幕預覽並排
  - B1 欄位排法統一（傾向「名稱 │ 內容」）｜B2 操作說明統一（ⓘ hover 或總開關）｜B3 模組 1 兩欄｜B4 更換角色改彈窗｜B5 潛力池與三層並排或彈窗｜B6 阿爾克那空格縮小｜B7 空狀態用詞統一｜B8 技能表對齊放大
  - C1 存檔鈕反灰提示（A2 可解）｜C2 卡片截斷名稱 hover 全名（= G8 第 6 項）
  - 未列入清單的觀察（供參考）：清單頁先顯示「載入遊戲資料中…」、空清單只有文字 + 新增鈕；頁首標題固定「新增攻略」不顯示流派名；模組 5 每列只有小選單、大量留白；模組 7 空時只有新增鈕；預覽抽屜 600px；toggle / 按鈕尺寸不一
- 整合做完 → G8 待決定 6 項 → G8 標 ✅：① 種馬存檔清掉星光軌跡（建議做）② docs/08 範例補 `bloom`、`gameVersion`（建議做）③ Vite import 副檔名警告（建議不動）④ oxlint 警告（建議不動）⑤ 刪範本沒用的檔 + `gui/README.md` 指向安裝說明（建議做，`favicon.svg` 保留）⑥ = C2
- 之後：使用者提供 Figma 畫面 → 元件化；Agent + Figma MCP 讀 JSON 製圖
- 未收但可取：ESPR `bloomInfo`（SR / SSR 基礎能力值差異），使用者沒要求
- 背板議題：部分角色旅程背景只有 1 張 / 無阿爾克那點圖，使用者之後說明，先不處理
- **Git**：12-09～12-30 的程式與資料變更都未 commit（使用者決定晚點統一處理）；推之前確認 `data/raw/`（約 17 MB）加 `.gitignore`、快取檔 `data/game-version.json` / `update-check.json` 是否進版控（`update-baseline.json` 要進）
- **⚠ 交付提醒**：完成時提醒使用者另開私人 repo，工具 + assets 一起導出（Meow-dev 是 PUBLIC）

## 本次參考的文件
（暫態，下次更新清空）

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）

## 障礙 / 注意事項
**資料來源**
- 素材版權屬遊戲公司，只供本地使用不散布；`assets/` 不推 GitHub
- ESPR 網頁 curl / Python 會被擋（429）→ firecrawl rawHtml 存 `data/raw/`（大檔自動存 tool-results，再用 Python 搬）；CDN 圖片可直接下載；firecrawl 每分鐘 10 次
- starsavior-db：不存在的檔案也回 200（HTML）→ 檢查 Content-Type；網址代稱不可靠 → 看 `data/資料夾對照表.md`；同一角色各類圖共用代號；`/changelog/` 停在 2026-08、不可當更新訊號
- Python 連 starsavior-db 憑證錯誤 → 用 `certifi`，不是關閉驗證；`python -I` 不能用在會 import 同資料夾的爬蟲；印中文用 `PYTHONIOENCODING=utf-8`
- 官方公告頁可直連（不用 firecrawl）；看韓文原文（繁中缺內容）；平衡數值多半是圖片
- ESPR bonuses 有錯 → 數值一律由升級文字推算；改爬蟲前先備份 `data/skills.json` 比對無回歸
- 更新資料後跑 `check_updates.py --force`；`--baseline` 只在 ESPR 已收錄新潛力後跑
- 多語系原則：文字資料一律存 `{語系: 文字}`，GUI 目前只顯示 zh-TW

**遊戲規則 / 用詞**
- 用詞採 ESPR 繁中 / 玩家用語（暴擊、生命力、普攻 / 特殊技 / 必殺技、突破 0～3、小畢業 / 大畢業）；旅程能力值 5 種各對應一個裝備能力值，速度 / 暴擊率 / 暴擊傷害無對應
- 套裝件數固定：4 件套 1/5/6/8/9/10/12、2 件套 2/3/4/7/11；2+2+2 可重複同一套
- 阿爾克那 `assists` = [類型, 通用 / 救援者 / 職業]（36 張為空）；篩選 key 用 labels 繁中名反查
- 潛力圖示原尺寸置中疊在 248×248 底框；套裝 / 能力值圖示近白透明底 → 墊深色底（Figma 同樣要處理）
- 製圖流程：第一份由使用者確認才讓 Subagent 擴展；長圖「模組當一頁、同座標系串接」

**GUI 開發**
- 開發伺服器：`cd gui` → `npx vite --port 5173 --strictPort --no-open`（背景）；重開機會停；改 `server/*.ts` 會自動重啟
- CSS 尺寸一律 `calc(N * var(--u))`（1px 細線例外，inline 也要）；**不要用 CSS `zoom`**（dnd-kit 拖曳會偏）
- 潛力池一排 3 個、每框 ≤ 153px（目前 151）→ 改框內元素要量寬度
- ▾ 按鈕 stopPropagation → Esc / 點外面監聽用捕獲階段；dnd-kit PointerSensor 5px 啟動距離
- `tsconfig.app.json` 沒 Node 型別 → 測試讀 data/ 用 `import x from '../../../data/xxx.json'`；前後端共用型別放 `src/types.ts`
- Vite 快取坑：一次改多檔偶爾拿到舊版 → `touch` 該檔
- Bash `rm` 被權限擋；Playwright 截圖只能存在 Meow-agent `.playwright-mcp/`
- Playwright：測完 `browser_resize` 回使用者視窗（約 1366×1269）；拖曳要 mouse.move 分多步、潛力池在視窗外先拉高視窗；有未存檔修改換頁會跳 beforeunload；預覽把手用 CSS `aside > button`
- 存檔撞名回 409；刪測試檔用 DELETE API
- 使用者偏好：選單「平時收起、點 ▾ 展開」，選完 / 點外面 / Esc 收起；列表「名稱 │ 內容」分隔線；一次提一兩個問題，邏輯改動先給規劃、排版小修直接做
