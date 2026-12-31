# 星之救援者 一圖流攻略製圖工具 工作上下文
更新時間：2026-12-31 21:30

## 當前任務
12-31 晚（今日收工）：官方更新統整 58 天 + 夏拉補資料 + **資料來源改「ESPR 先、DB 補」**全部完成，已推私人 repo，等使用者回饋。

12-31：⑧ 旅程事件 + 資料庫旅程事件頁 + 阿爾克那卡面開關這一輪**全部完成、使用者確認**；排版規則已整理成 **`docs/11_排版規則.md`**（之後做新頁面 / 改版先讀）。其他排版小修使用者之後統一丟截圖再處理。下一步：累積小問題（見待續）或 N7 攻略閱讀頁，等使用者選。

⭐ 2026-12-30 寫好 **`docs/09_功能規格書.md`**（全部功能總覽：已完成 / 建議新增 N1～N16 / 待決定 P1～P12 / 後續流程），等使用者逐項決定「要 / 不要 / 調整」→ 再更新 v0.2 → 逐項實作 → 整體驗證 → 使用者驗收 UX → 統一調整。前端設計現況壓縮在 **`docs/10_前端設計現況.md`**（調畫面前先讀）。
- 文件導覽：`README.md` 總清單｜**`docs/09` 功能規格書（先讀這份）**｜`docs/10` 前端設計現況｜**`docs/11` 排版規則（使用者確認過的版型）**｜`docs/06` GUI 進度表 + 各階段實作 / 驗收紀錄（細節）｜`docs/07` 爬蟲｜`docs/08` 資料格式｜`docs/名稱對照表.md`
- 給客戶 / AI 的說明：`scraper/(AI_Read) 爬蟲安裝與使用說明.md`、`gui/(AI_Read) GUI 安裝與使用說明.md`

## 已完成
- 資料層：爬蟲 T1～T4 + 開花版 / 新星爆發（62 角色、skills 70 筆、assets 970 張）→ docs/07
- GUI G1～G7 全部驗收通過（G6 修正 23 輪）→ docs/06；G8 檢查 + GUI 安裝說明完成，待決定 6 項延後（見待續）
- 2026-12-30：萊希蝶夢 / 卡奈莉亞夜幕前夕技能資料更新（必殺技與新星爆發改動）；資料站更新檢查功能（官方韓文公告觸發 → 比對 starsavior-db → GUI 黃 / 藍提示）；補 Dance of Dawn（黎明之舞）+ 潛力 11065（生命的感知，標籤已人工補）；「執行更新」按鈕（`scraper/apply_updates.py`，Firecrawl REST API、自動備份 / 還原、`data/update-log.json` 更新日誌）+ 新潛力標籤確認框 → docs/06「資料站更新檢查」與其追加段落

- 2026-12-30 晚：累積小問題 1、2（docs/06 驗收修正 3b / 3c）：事件卡細節 + 道具 / 狀態圖示（`scrape_journey_icons.py`）、hover 說明卡；角色詳細兩個攻略按鈕；**新增攻略選擇視窗**（戰馬 / 種馬 → PVE / PVP，`components/NewBuildDialog.tsx`，種馬只顯示 ①②⑤⑥⑧）；**新模組 ⑧ 旅程事件選項**（`build.journeyEvents`）
- 2026-12-30～31：**⑧ 旅程事件時間軸**（docs/06「⑧ 旅程事件時間 / 必出」，已壓縮成最終狀態；版型見 docs/11）
  - 資料：`scraper/scrape_journey_schedule.py`（star-savior-arcana-db 困難行事曆，直連免額度）→ `data/journey-schedule.json`（slots / stages / arcanaChain），已接進 `apply_updates.py`
  - 畫面：⑧ 兩區選填；依**六階段**切換（NOA 基礎 → NOA 討伐 → 阿卡農 → NOA 競爭 → 弗洛拉 / 卡萊德 合宿訓練 → NOA 虛空 + 最終）+ 天氣 + 時間不固定；N 選 1 一排三個、機率出併排、初版強化劑最右欄、合宿左右兩欄；資料庫旅程事件頁「全部 / 依月份 / 依階段」
  - 阿爾克那事件一二三用 starsavior-db chain（塔羅共用事件是事件一）；資料庫阿爾克那頁 + ⑥ 挑卡視窗「顯示卡片技能」勾選
  - 使用者確認：評鑑戰譯名、沙灘排球準決賽 12月上旬；docs/09 加 **N17 跑旅程助手（AI 代跑，只記錄不開發）**；266 測試通過
- 2026-12-30：功能規格書 docs/09 + 前端設計現況 docs/10（參考 BD2 模擬器「遊戲資料更新日誌」= 官方改版摘要、StellaBase 儀表板 / 社群配隊 / 搜尋等整理成建議功能）
- 2026-12-30：左側導覽列（參考 StellaBase，`lib/routes.ts` 的 `NAV` 集中設定、hash 網址、可收合、未存檔換頁確認）+ 資料庫頁第一版（角色 / 阿爾克那 / 潛力 / 套裝 / 更新日誌）→ docs/06「左側導覽列 + 資料庫頁」

## 待續事項
- ✅ **官方更新統整改版（12-31 完成，58/58 篇）**：使用者決定 ① 依官方公告日期列、以前的公告全部列 ② 以**韓文公告**為準、AI 翻成繁中（繁中公告常缺漏，只拿來對照譯名）③ 整篇放但只留重點 ④ 版本號另找來源 → Google Play 版本歷史（APKPure 22 筆，`data/app-versions.json`）
  - 爬蟲 `scraper/scrape_official_notices.py`（直連免額度；`--dump 日期` 印原文給 AI 翻、`--build` 重組）→ `data/official-updates.json`；翻譯檔 `data/official-zh/<日期>.json`（kind / title / points / images）；官方圖 → `assets/official/`
  - 12-30 那筆資料比對改掛官方 12/17（`update-log.json` 的 `officialDate`）；`apply_updates.py` 之後自動抓公告 + 填 officialDate
  - **58 篇全部翻完**（2025-11-27～2026-12-31）。流程：`--brief 日期…` 印精簡原文 → 寫 `official-zh/<日期>.json` → `--build`；譯名以 TW 公告「TW譯名」行 + characters.json 為準，3/26 以前沒有繁中公告，查不到的阿爾克那名寫「韓文（暫譯）（繁中名稱待對照）」
  - 早期公告（2025/12/04、12/11）圖片是內嵌 base64 → `image_name()` 解碼存成 `assets/official/inline-<雜湊>.png`；`assets/official/` 約 61MB（只能放私人 repo）
  - 左欄寬 230 → 250（App 標籤不被切）；tsc / vitest 270 / oxlint 通過；截圖 9/23、2025/12/04 已傳手機
  - ⭐ **12-31 使用者改需求：不貼官方圖，全部轉成文字**（之後要換語系，圖片別的語系看不懂）→ 照 12/17 資料比對格式：新角色 / 新阿爾克那 = 技能卡（`cards`）、改動 = 改前 → 改後（`diffs`），有角色就掛頭像。型別 `OfficialCard` / `OfficialDiff`（types.ts），`OfficialBlock` 已支援；`--build` 原樣帶過
  - **MVP 5 天已轉完、截圖已傳，等使用者確認**：2026-09-17（M教授卡 + 阿爾克那 + 護符清單 + 激戰裝備）、09-23（10 角色平衡 + 旅程選項）、07-02（7 角色 + 3 張阿爾克那）、05-28（永恆誓約：卡蜜卡 + 阿爾克那卡 + 8 個 SR 護符）、2025-12-04（冷卻 / 潛力 / 套裝 / 護符 / 作弊碼 / 活動戰力 / 首領抗性）。使用者 OK 後才做其他 53 天
  - 做法：看官方圖 → 用 skills.json / potentials / sets / arcana-details / journey-events 的繁中用詞寫；技能是「上市當時滿級數值」。**3/26 以後有繁中官方公告**（`data/raw/official_tw/*.json`，42 篇），裡面的 TW 圖（檔名 TW_…）直接有官方譯名 → 之後轉其他天優先看 TW 圖，又快又準；3/26 以前查不到的名稱標「（暫譯）」
  - 順手修：重點條列的 `**字**` 原本直接顯示星號 → 改成粗體（UpdateLogPage.tsx）
  - 草稿：scratchpad `d0923.json` / `d0702.json`（已寫進正式檔，可丟）
  - **12-31 使用者逐項調過排版（9/17 為樣板，已套到 5/28、12/04；9/23、7/02 只有平衡 diff 不用動）**，之後 53 天照這套：
    - 新角色卡：左「標籤（固有被動…）換行技能名」；右描述，下面框起來的補充（**新星爆發在前、狀態在後**），不另拆列；**不寫冷卻**；頭像下屬性 / 職業圖示（info 不寫屬性職業）
    - 新阿爾克那卡：`arcana` id → 卡圖 + 主要能力值 / 類型 / 職業圖示；不寫 info；「旅程效果」標籤＋`Lv.50`，一行一項；「羈絆效果」標籤＋名稱、不寫開放等級、額外屬性用「**韌性**」標註；「旅程事件」標籤自己一行、下面每行一個事件名（不寫事件幾，依 chain 排序），右邊「能力值：…／潛力：…」兩行；潛力只說明紅 / 金 / 藍特殊潛力，感知 / 技巧 / 天賦不說明
    - 有寫明的道具（裝備、護符、作弊碼）補圖：從官方圖切出存 `assets/official/items/`，卡片列 / diff 列用 `image`；主 / 副能力值分兩行
    - 「某角色 / 阿爾克那加入標準觀測」→ `spotlights`（頭像 / 卡圖 + 金框），頁面自動排在最後一個新救援者 / 新阿爾克那 / 平衡調整區後面
    - 用詞以繁中官方公告為準（護符、指引石）
    - **限定 / 復刻標籤**：section `tags`（標題旁小標籤，`note` = 滑上去的說明；限定 = 「不會進標準觀測的限定救援者 / 阿爾克那」）
    - **復刻**：section `rerun: {code}` 或 `{arcana}` → 前端用現有資料自動組卡（`lib/officialCards.ts`：`characterCardRows` / `arcanaCardRows`，有單元測試），預設收起、按「點我看詳細資訊」展開；數值是目前資料，不是復刻當時。已標 9/23（卡蜜 + 慵懶午後的空閒）、7/02（貝爾·莉絲 + 深切哀悼）；5/28 新卡蜜標限定。判斷復刻 = 之前公告出現過「新救援者 / 新阿爾克那」
    - **阿爾克那核心效果螢光筆**（`isKeyArcanaLine`）：訓練時「額外獲得 X 能力值」「獲得額外潛力點數」「發生感應訓練機率提升」（含羈絆效果、阿爾克那調整的 diff 標籤）畫綠色螢光筆；旅程開始時給的、超感應訓練「效果」不標
    - **「標籤（換行）名稱」是通用版型**（使用者 12-31 指正：平衡調整也要）：diff 列 label 寫「必殺技｜夜之曙光」「X（狀態）」「X（新狀態）」，前端 `splitLabel` 自動拆成標籤＋名稱（diff 標題的「通用護符｜…」也一樣）；資料照舊寫法即可
    - **「額外獲得 X 能力值」的 X 一律橘色關鍵字**（`emphasizeStat`，畫面自動加，資料不用寫 `**`）；使用者確認**只標這種**：旅程開始時給的（不重要）、事件「能力值：…」清單、阿爾克那調整的事件獎勵數值（更新當下還不知道實際值）都不標
  - ⭐ 以上規則已整理成 **`docs/12_官方更新統整格式規範.md`**（轉公告前先讀；樣板 9/17）
  - **12-31 下午：58 天全部照 docs/12 轉完**（--build 58 篇 / 圖片缺 0；tsc / vitest 281 / oxlint 無新警告；每天都沒有官方圖了），截圖 all-1231、all-0319 已傳，**等使用者回饋**
    - 新角色 / 新阿爾克那卡用 officialCards.ts 產生（暫時 vitest 產生檔跑完已刪）；絲卡蕾（7/02 前）、蝶夢萊希（12/17 前）還原成上市當時技能，其他是「目前資料滿級數值」
    - 復刻 → tags + rerun；12/03 萊希與阿爾克那加限定；「加入標準觀測」全轉 spotlights
    - 盧格重做（10/29）做成完整技能卡；12/31 夏拉 + 阿爾克那資料庫沒有 → 依繁中公告圖手打（無 code / id，所以沒頭像卡圖）
    - 畫面小改：沒 arcana id 但有「旅程效果」列的卡也上螢光筆
    - 12/11、12/23、12/30 公告沒寫集中觀測名字 → 維持文字；韓文限定日的護符 / 事件名用「（暫譯）」
  - 12-31：官方更新統整頁拿掉「資料比對（技能文字改前 → 改後，繁中資料）」區塊（是我們工具自己的資料比對，不是官方內容；使用者決定）。lib/updateLog.ts 的 groupChanges / logsByOfficialDate 等函式和測試還在，頁面已不用
  - 12-31：阿爾克那 / 潛力調整左邊加卡圖（OfficialDiff.arcana 可多張；潛力一個一張 diff）：7/02、7/16、3/19、1/22、12/04；規則寫進 docs/12 第五節
  - 12-31：新角色卡拿掉 info（SSR・所屬・技能為滿級數值；復刻卡也拿掉）、潛力 diff 拿掉「帶這個潛力的阿爾克那：…」（只留 X 專屬）；docs/12 已同步
  - 12-31：新規則「官方出新角色 / 阿爾克那缺圖 → 先查 DB / ESPR」寫進 docs/12 第八節第 2 步。實查：check_updates --force 資料站無變動；ESPR 已有夏拉（ESPR ID 3004）與阿爾克那 7300401「啊啊…不小心犯錯了呢？」，DB 還沒有 → scraper 以 DB 為主所以不會自動加
    - 使用者選「先補圖」：ESPR 抓 portrait/3004.webp、arcanas/illustration/7300401.webp → assets/official/espr/；OfficialCard 新增 image 欄位（沒 code / arcana 時顯示）；12/31 阿爾克那名稱補回「？」（ESPR 官方名）
    - data/raw/espr_characters / espr_arcanas / espr_potentials.html 已更新為 12/31 版（scrape_espr 跑過，資料筆數不變）
    - 補夏拉圖示：OfficialCard 新增 badges（labels key），夏拉 element.star / class.defender；阿爾克那 jstat.vitality / arcanatag.toughness / class.defender；拿掉文字 info
    - 使用者 12-31：回覆一律用繁體中文（之前不小心換成英文）
    - ✅ 12-31 使用者選「補充清單＋改爬蟲」：`data/espr-only.json`（DB 沒有、ESPR 有的角色 / 阿爾克那）→ scrape.py `--espr-only`（代號 ESPR_3004、ssdbSlug null、esprOnly；ESPR 立繪 + portraitCrop 裁半身像）、scrape_espr（阿爾克那 88 張）、scrape_skills（只有繁中）、arcana_details（bond 用清單值 35 級 / 30 點）、旅程事件 +3（--fetch-events 1 點）、狀態效果 +2；12/31 卡改成 code ESPR_3004 + arcana 7300401 自動產生。測試數量 87→88、51→52、256→259。流程寫進爬蟲說明 §5、docs/12 §8
    - ✅ 12-31 共鳴潛力：DB 沒收錄的角色改讀 ESPR 旅程頁（`data/raw/espr_journey/<esprId>.html`，`scrape_espr.espr_journey()` / `espr_resonance_sources()`；吉萊比對 DB 完全一致）→ 夏拉 生命感知 3 / 專注感知 6 / 生命技巧 10。旅程頁另有起始屬性 baseStats、共鳴 1～10 階屬性、專屬護符 charm（目前沒收）
    - ✅ 12-31 旅程起始屬性（使用者：只抓共鳴 9）+ 專屬護符：`scrape_espr.build_character_journey()` → `data/character-journey.json`（後來 62 隻全抓，見下一項），護符圖 `assets/journey_charms/`；角色詳細視窗新增區塊（jstat 圖示用 `.jstat-icon`）。共鳴每階加成表使用者說先不用
    - ✅ 12-31 **ESPR 先、DB 補** 全面調整完成（使用者確認）：
      - 62 隻旅程頁全抓（`data/raw/espr_journey/`，62 點）→ 共鳴潛力改以 ESPR 為準（逐筆比對與 DB 完全一致）、`character-journey.json` 62 隻（起始屬性共鳴 9 + 專屬護符，圖 `assets/journey_charms/`）
      - `scrape.py`：ESPR 列表上 DB 沒有的角色**自動**建暫時資料（不用再登記；預設裁切 DEFAULT_PORTRAIT_CROP，espr-only.json 只放 portraitCrop / bond 手動設定）
      - `scrape_espr.py`：ESPR 列表上 DB 沒有的阿爾克那自動建（要詳細頁）
      - `check_updates.py`：比對資料站時另抓 ESPR 角色 / 阿爾克那列表（2 點）→ `espr: {characters.new, arcanas.new}`；GUI 提示條顯示「ESPR 新角色 / 新阿爾克那」
      - `apply_updates.py`：ESPR 新角色 → 抓詳細頁 + 旅程頁 → `scrape.py --espr-only`；新卡 → 先 `arcana_details --fetch` 再 scrape_espr 再解析；DB 新角色也順便抓旅程頁；備份支援子資料夾
      - 只有 DB 有的：英文技能、旅程背景、星芒點圖、羈絆解鎖條件、角色專屬潛力來源（unique）
      - 文件：爬蟲說明 §5「資料來源：ESPR 先、DB 補」、docs/12 §8；282 測試通過
    - 待做：DB 收錄夏拉後 → `scrape.py --new` 自動換掉暫時資料 → 刪 espr-only.json 該筆 → 12/31 卡 code 改 DB 代號
  - 待做：照使用者回饋修；push 私人 repo 要先問
- ✅ **12-30 手機驗收 7 頁全部完成**（截圖逐頁傳手機）：導覽列 / 角色 / 阿爾克那 / 潛力 / 套裝 / 官方更新統整 / 未存檔保護。過程中依使用者回饋做了：
  - 阿爾克那等級數值 + 旅程事件 + 新頁 `#/events`（docs/06 驗收修正 3；87 頁約 88 credits）
  - 旅程事件分類更正：最上列「阿爾克那事件（看帶哪張卡，跟旅程無關）／其他旅程事件」，選後者才出現「旅程 001」；資料改 `{arcanaEvents, journeys:[{id, name, events}]}`
  - 潛力頁拿掉「取得方式」（後端用，玩家不看）；套裝頁 OK
  - **官方更新統整改版 = N2 第一版**（docs/06 驗收修正 4）：左版本清單、右分區、角色頭像、改前 / 改後並排 + 改到處底色 + 關鍵字橘 / 數字藍、同樣改法的等級合併成「必殺技」一列、不顯示額度
  - **技能關鍵字說明卡**（docs/06 驗收修正 5）：`data/status-effects.json` 95 種（狀態總表 1 credit）、滑鼠移入 / 手機點一下；出處只給角色專屬狀態；套在官方更新統整 + SkillPopup（角色頁 / 編輯器）
  - 未存檔保護實測：導覽列 / 提示條按鈕 / 瀏覽器上一頁都會問，取消後內容還在；沒修改不問 ✅
  - 排版（角色頁、阿爾克那、旅程事件）留到 UX 階段，docs/10 有 ⏰ 提醒
  - 參考：最終評鑑戰準備 / 旅程的終點不在行事曆 → 依使用者規則算「時間不固定」
  - 下一步（12-31）：使用者選 → 累積小問題：角色頁加基礎能力值 / 阿爾克那「哪些攻略用到」+ 角色名可點 / 提示條縮小 → ④N7 攻略閱讀頁
  - 未回答：技能說明橘 / 藍上色 OK？拿掉「找到 N 個」？耐力綠 / 狀態粉配色 OK？攻略清單「使用情境」欄種馬要不要顯示「種馬」？
  - 用詞：「跑馬」= 跑旅程（動作），「種馬」= 攻略類型，不可全站互換
  - 📐 之後重排版照 `docs/11_排版規則.md`（含搜尋置頂、不顯示數量）；⑧ 一圖流輸出方式（選區塊或分頁）做輸出時再決定
- 使用者 12-30 起出國一陣子，只用手機 Remote Control → 電腦要保持開機不睡眠；進度要能在手機上看到（用 SendUserFile 傳截圖）
- 使用者決定：日誌分玩家版（官方改了什麼，N2）/ 開發者版（工具改了什麼，N4）
- **溝通方式（使用者要求，手機遠端）**：一次只講一項、寫詳細（理念 + 原因），使用者回覆調整，全部確認後才動手。8 項順序：①執行更新實測 ✅ ②導覽列 / 資料庫驗收（使用者選 A：AI 逐頁傳截圖 + 說明；7 頁中 1/7 導覽列 ✅ 已依決定修正：順序、官方 Logo、日誌拆兩份；2/7 角色頁內容 ✅、排版之後調整（UX 階段要提醒使用者）；角色頁 3 個小問題使用者未回答，驗收完一起再問：詳細加「這隻角色的攻略 / 用這隻角色新增攻略」按鈕、篩選拿掉 R、補基礎能力值） ③N2 ④N7 ⑤N6 ⑥其他建議功能 ⑦流程 / 排版整合 ⑧G8 + Git
- ⭐⭐ 使用者閱讀 docs/09 → §5 填決定欄、§6 P4 / P6 決定 → AI 更新規格書 v0.2（把「要」的寫成細規格）→ 依優先度實作（AI 建議 P1：N2 遊戲更新日誌升級、N7 攻略閱讀頁、N6 清單卡片化）
- ✅ 執行更新整段實測已通過（12-30 15:53，`.env` 已設金鑰）
- ⭐ 等使用者驗收左側導覽列 + 資料庫頁（內容參考 ESPR、風格之後調整）；使用者之後會更新分頁規劃，再逐步加頁面（加法見 `lib/routes.ts` 檔頭）
- 等使用者驗收更新檢查 / 執行更新 / 更新日誌 / 標籤確認框 → docs/06 標 ✅
- **流程 / 排版整合**（使用者挑項目 + 補客戶需求；一次一兩項，邏輯改動先給規劃；記到 docs/06 新章節）。我建議順序：A2 + A3 → A1 → B5 → B1 + B2；A5 對客戶實用
  - A1 模組導覽列 + 已填 / 未填 / ⚠｜A2 頁首固定、缺什麼寫在存檔鈕旁、Ctrl+S｜A3 提醒彙整成檢查清單｜A4 新建先選角色｜A5 複製成新流派｜A6 清單搜尋 / 篩選｜A7 寬螢幕預覽並排
  - B1 欄位排法統一（傾向「名稱 │ 內容」）｜B2 操作說明統一（ⓘ hover 或總開關）｜B3 模組 1 兩欄｜B4 更換角色改彈窗｜B5 潛力池與三層並排或彈窗｜B6 阿爾克那空格縮小｜B7 空狀態用詞統一｜B8 技能表對齊放大
  - C1 存檔鈕反灰提示（A2 可解）｜C2 卡片截斷名稱 hover 全名（= G8 第 6 項）
  - 未列入清單的觀察（供參考）：清單頁先顯示「載入遊戲資料中…」、空清單只有文字 + 新增鈕；頁首標題固定「新增攻略」不顯示流派名；模組 5 每列只有小選單、大量留白；模組 7 空時只有新增鈕；預覽抽屜 600px；toggle / 按鈕尺寸不一
- 整合做完 → G8 待決定 6 項 → G8 標 ✅：① 種馬存檔清掉星光軌跡（建議做）② docs/08 範例補 `bloom`、`gameVersion`（建議做）③ Vite import 副檔名警告（建議不動）④ oxlint 警告（建議不動）⑤ 刪範本沒用的檔 + `gui/README.md` 指向安裝說明（建議做，`favicon.svg` 保留）⑥ = C2
- 之後：使用者提供 Figma 畫面 → 元件化；Agent + Figma MCP 讀 JSON 製圖
- 未收但可取：ESPR `bloomInfo`（SR / SSR 基礎能力值差異），使用者沒要求
- 背板議題：部分角色旅程背景只有 1 張 / 無阿爾克那點圖，使用者之後說明，先不處理
- **Git（12-31 起）**：專案已推到**私人 repo `github.com/kulowto/StarSavior-Guide`**（使用者要的名字「StarSavior攻略網站」GitHub 不收中文，名稱改英文、中文放說明；可在 GitHub 設定改名）。含 assets / data / 程式 / 文件；不含 `.env`、node_modules、`data/backup/`（專案根目錄 `.gitignore`）
  - ⚠ 這個 repo 的 git 資料夾放在**專案外** `D:/Meow-Env/StarSavior-repo.git`（因為專案在公開的 Meow-Dev 裡，不能巢狀 .git）。之後推送一律：`git --git-dir="D:/Meow-Env/StarSavior-repo.git" add -A / commit / push`（worktree 已設好）；**不要**在專案資料夾直接打 `git`（會打到公開的 Meow-Dev）
  - 12-31 21:30 使用者說「上傳 GIT」→ 推私人 repo（含 ESPR 先、DB 補整套改動）；公開 Meow-Dev 只 commit context 檔
  - 公開 Meow-Dev 這邊的專案程式 / 資料仍未 commit（assets 已被 Meow-Dev .gitignore 排除；data/raw 約 40MB 第三方網頁）；要不要也同步到 Meow-Dev 由使用者決定

## 本次參考的文件
（暫態，下次更新清空）

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）

## 障礙 / 注意事項
**行事曆資料（star-savior-arcana-db，作者 kanohban）**
- 資料檔 `/data/schedules.json`（44 回合）、`/data/journeys.json`（id 跟我們同一套）；`journey.json` 不存在（回 HTML）
- 三難度同一張表，用「(어려움)」「(쉬움,보통)」標；「行動前」事件的 times 會記在前一旬（迷宮探勘、襲擊、慶典的不速之客），以行事曆為準
- 行事曆上 10 個必出事件我們沒有（各種之禮、討伐的戰利品…），都沒選項 → ⑧ 不用列
- 目前只對旅程 001（爬蟲有 TODO：旅程 002 出來要補）
**資料來源**
- 素材版權屬遊戲公司，只供本地使用不散布；`assets/` 不推 GitHub
- ESPR 網頁 curl / Python 會被擋（429）→ firecrawl rawHtml 存 `data/raw/`（大檔自動存 tool-results，再用 Python 搬）；CDN 圖片可直接下載；firecrawl 每分鐘 10 次
- starsavior-db：不存在的檔案也回 200（HTML）→ 檢查 Content-Type；網址代稱不可靠 → 看 `data/資料夾對照表.md`；同一角色各類圖共用代號；`/changelog/` 停在 2026-08、不可當更新訊號
- Python 連 starsavior-db 憑證錯誤 → 用 `certifi`，不是關閉驗證；`python -I` 不能用在會 import 同資料夾的爬蟲；印中文用 `PYTHONIOENCODING=utf-8`
- 官方公告頁可直連（不用 firecrawl）；看韓文原文（繁中缺內容）；平衡數值多半是圖片
- ESPR bonuses 有錯 → 數值一律由升級文字推算；改爬蟲前先備份 `data/skills.json` 比對無回歸
- 有些測試寫死真資料數量（阿爾克那 87 張、潛力池 65 個、力量+體力 51 張）→ 更新資料後 `npm test` 失敗屬正常，確認差異後改數字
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
