# Meow-Dev 工作上下文
更新時間：2026-12-08 20:15

## 當前任務
【新專案】星之救援者 — 一圖流攻略製圖工具（本地端）：逐項討論需求中，目前進行到第 3 項（素材來源）。
專案位置：`active/星之救援者-一圖流攻略製圖工具/`（README.md 有待討論清單，docs/ 有各項決策）

## 已完成
- 【遊戲腳本環境建立 — 星塔旅人】安裝 MaaStellaSora v1.8.0，建立 `SOURCE.md`（含 GitHub 連結、版本紀錄、台服已知問題追蹤表）
- 【技術調查 — 星塔旅人】確認 tw 包覆蓋模式；tw 包缺 `mail.json`、`tyrants_tower.json` 繁中覆蓋
- 【遊戲腳本環境建立 — 星之救援者】完整安裝 OCR Trigger Clicker v0.4.8（Setup + Portable 備份），下載 StarSavior 每日任務 / 跑馬輔助 JSON，建立 `SOURCE.md`，驗證工具正常運作
- 【LeetCode 刷題 — 累積進度】共 34 題（1_TwoSum ～ 34_CourseSchedule），1～25 題、概念卡均已推送；Skill 已更新至 v1.6（Meow-agent repo）
- 【製圖工具 — 2026-12-08】建立專案資料夾；第 1 項（攻略類型）已確認；第 2 項（圖上元素）初稿；第 3 項（素材來源）完成三站偵察與素材網址對照表

## 待續事項
- **【製圖工具 — 下一步】** 等使用者提供自製參考圖（放 `assets/`），擷取版面元素補完 `docs/02_圖上元素.md`
- 製圖工具第 3 項收尾：大量下載實測（放慢間隔）、套裝對照表目視核對、取得角色代號 ↔ 繁中名稱、潛力 ID ↔ 技能名稱對照（見 `docs/03_素材來源.md` 待確認）
- 製圖工具第 4～6 項尚未討論：操作方式 / 輸出格式尺寸 / 技術方案
- 比較 MaaStellaSora（MaaFramework）與 OCR Trigger Clicker 兩套腳本的優缺點，研究要開發怎樣的遊戲腳本架構給不同遊戲使用
- 星塔旅人台服測試：開啟 `MaaStellaSora\MFAAvalonia.exe`（管理員），選「台服」+「桌面端」，逐一測試並依 `SOURCE.md` 追蹤表更新狀態
- LeetCode：下次繼續直接呼叫 `/leetcode-tutor`（目前 34 題，無未推送變更）

## 本次參考的文件
（暫態，下次更新清空）
- `active/星之救援者-一圖流攻略製圖工具/docs/01～03`

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）
- ESPR.gg 網頁本體用 curl 會被 Vercel 安全驗證擋 → 用 firecrawl 可正常讀取；其 CDN `ss.esprcdn.dev` 圖片 curl 可直接下載

## 障礙 / 注意事項
- OCR Trigger Clicker v0.4.8 已知：首次安裝 `_deferred_init` 出現 `save_groups` AttributeError，非嚴重錯誤，手動匯入任務可正常使用
- OCR Trigger Clicker：StarSavior **只能前景執行**，遊戲視窗不可最小化
- 跑馬輔助：體力型 / 力量型二選一，依角色屬性自行啟停
- MaaStellaSora 台服：需管理員權限；tw 包高風險功能：`mail.json`（郵件）、`tyrants_tower.json`（魔王之塔）
- 灾变防線明確只支援官服 Windows 前台，台服不需測試
- 第三方程式本體（MaaStellaSora、OCRTriggerClicker installer）已加入 `.gitignore`，不推 GitHub（Windows Only、非自行開發）
- 製圖工具素材：圖片版權屬遊戲公司，素材包只供本地使用不散布；starsavior-db 同一角色各類圖共用代號（如 `VOYAGER_STRANIS`）
