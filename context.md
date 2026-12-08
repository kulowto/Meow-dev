# Meow-Dev 工作上下文
更新時間：2026-12-08 23:33

## 當前任務
【新專案】星之救援者 — 一圖流攻略製圖工具（本地端）：6 項需求討論方向皆已定，技術方案選 A（本地網頁 + Agent 填 Figma）。
目前停在「階段 2 爬蟲計畫」等使用者確認（`docs/07_爬蟲計畫.md`）。
專案位置：`active/星之救援者-一圖流攻略製圖工具/`（README.md 有總清單，docs/01～07 + 名稱對照表 有各項決策）

## 已完成
- 【遊戲腳本環境建立 — 星塔旅人】安裝 MaaStellaSora v1.8.0，建立 `SOURCE.md`（含 GitHub 連結、版本紀錄、台服已知問題追蹤表）
- 【技術調查 — 星塔旅人】確認 tw 包覆蓋模式；tw 包缺 `mail.json`、`tyrants_tower.json` 繁中覆蓋
- 【遊戲腳本環境建立 — 星之救援者】完整安裝 OCR Trigger Clicker v0.4.8（Setup + Portable 備份），下載 StarSavior 每日任務 / 跑馬輔助 JSON，建立 `SOURCE.md`，驗證工具正常運作
- 【LeetCode 刷題 — 累積進度】共 34 題（1_TwoSum ～ 34_CourseSchedule），1～25 題、概念卡均已推送；Skill 已更新至 v1.6（Meow-agent repo）
- 【製圖工具 — 2026-12-08】需求 6 項討論完：1 攻略類型 ✅、2 圖上元素 🟡、3 素材來源 🟡、4 操作方式 🟡、5 輸出 ✅（1080 px，長圖 + 分頁圖）、6 技術方案 ✅（方案 A）；已下載屬性 / 職業 / 攻擊類型圖示 15 張至 `assets/icons/`；繁中名稱對照（ESPR 原文）寫入 `docs/名稱對照表.md`

## 待續事項
- **【製圖工具 — 下一步】** 使用者確認 `docs/07_爬蟲計畫.md` 兩個問題：① 旅程背景 / 阿爾克那點圖 / portraits 要不要抓 ② 圖片不推 GitHub（`assets/` 加入 `.gitignore`）→ 確認後依 T1～T4 在 Playground 逐步實作
- 製圖工具階段 1：等使用者做 Figma 參考圖（模板雛型），再拆模組、補完 `docs/02` 與 `docs/04` 待討論項
- 製圖工具階段 3～5：資料文件格式 → 本地網頁介面 → Agent + Figma MCP 跑通單一角色
- 比較 MaaStellaSora（MaaFramework）與 OCR Trigger Clicker 兩套腳本的優缺點，研究要開發怎樣的遊戲腳本架構給不同遊戲使用
- 星塔旅人台服測試：開啟 `MaaStellaSora\MFAAvalonia.exe`（管理員），選「台服」+「桌面端」，逐一測試並依 `SOURCE.md` 追蹤表更新狀態
- LeetCode：下次繼續直接呼叫 `/leetcode-tutor`（目前 34 題，無未推送變更）

## 本次參考的文件
（暫態，下次更新清空）
- `active/星之救援者-一圖流攻略製圖工具/docs/01～07`、`docs/名稱對照表.md`

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）
- ESPR.gg 網頁本體用 curl 會被 Vercel 安全驗證擋 → 用 firecrawl 可正常讀取；其 CDN `ss.esprcdn.dev` 圖片 curl 可直接下載
- firecrawl 存檔的 rawHtml 在 Git Bash 終端印中文會亂碼 → 用 Python 寫成 UTF-8 檔再 Read 即正常（檔案本身沒壞）
- ESPR 角色頁 rawHtml 內嵌角色 JSON（`gameId`、`name.zh-TW`、class、element）與翻譯字典（classes / elements / attackTypes / combatStats / mainStats）

## 障礙 / 注意事項
- OCR Trigger Clicker v0.4.8 已知：首次安裝 `_deferred_init` 出現 `save_groups` AttributeError，非嚴重錯誤，手動匯入任務可正常使用
- OCR Trigger Clicker：StarSavior **只能前景執行**，遊戲視窗不可最小化
- 跑馬輔助：體力型 / 力量型二選一，依角色屬性自行啟停
- MaaStellaSora 台服：需管理員權限；tw 包高風險功能：`mail.json`（郵件）、`tyrants_tower.json`（魔王之塔）
- 灾变防線明確只支援官服 Windows 前台，台服不需測試
- 第三方程式本體（MaaStellaSora、OCRTriggerClicker installer）已加入 `.gitignore`，不推 GitHub（Windows Only、非自行開發）
- 製圖工具素材：圖片版權屬遊戲公司，素材包只供本地使用不散布；starsavior-db 同一角色各類圖共用代號（如 `VOYAGER_STRANIS`）
- starsavior-db **不存在的檔案也回 200（HTML）**，下載必須檢查 Content-Type 是 image/*
- 製圖工具用詞一律採 ESPR 繁中（暴擊、生命力…）；旅程能力值 5 種（力量 / 體力 / 韌性 / 專注 / 保護）各對應一個裝備能力值，速度 / 暴擊率 / 暴擊傷害無對應
- 製圖流程原則：第一份做完由使用者確認，才讓 Subagent 照格式擴展；長圖以「模組當一頁、同座標系串接」
