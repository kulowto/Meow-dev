# Meow-Dev 工作上下文
更新時間：2026-10-29 19:30

## 當前任務
遊戲腳本研究 — 針對現有兩套腳本（MaaStellaSora、OCR Trigger Clicker）的優缺點進行比較，規劃未來自製腳本的方向與架構。

## 已完成
- 【遊戲腳本環境建立 — 星塔旅人】安裝 MaaStellaSora v1.8.0，建立 `SOURCE.md`（含 GitHub 連結、版本紀錄、台服已知問題追蹤表）
- 【技術調查 — 星塔旅人】確認 tw 包覆蓋模式；tw 包缺 `mail.json`、`tyrants_tower.json` 繁中覆蓋
- 【遊戲腳本環境建立 — 星之救援者】完整安裝 OCR Trigger Clicker v0.4.8（Setup + Portable 備份），下載 StarSavior 每日任務 / 跑馬輔助 JSON，建立 `SOURCE.md`，驗證工具正常運作
- 【LeetCode 刷題 — 累積進度】共 34 題（1_TwoSum ～ 34_CourseSchedule），1～25 題、概念卡、Skill v1.3 均已推送

## 待續事項
- **【下一步】** 比較 MaaStellaSora（MaaFramework）與 OCR Trigger Clicker 兩套腳本的優缺點，研究要開發怎樣的遊戲腳本架構給不同遊戲使用
- 星塔旅人台服測試：開啟 `MaaStellaSora\MFAAvalonia.exe`（管理員），選「台服」+「桌面端」，逐一測試並依 `SOURCE.md` 追蹤表更新狀態
- LeetCode：下次繼續直接呼叫 `/leetcode-tutor`（目前 34 題，無未推送變更）

## 本次參考的文件
（暫態，下次更新清空）

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）

## 障礙 / 注意事項
- OCR Trigger Clicker v0.4.8 已知：首次安裝 `_deferred_init` 出現 `save_groups` AttributeError，非嚴重錯誤，手動匯入任務可正常使用
- OCR Trigger Clicker：StarSavior **只能前景執行**，遊戲視窗不可最小化
- 跑馬輔助：體力型 / 力量型二選一，依角色屬性自行啟停
- MaaStellaSora 台服：需管理員權限；tw 包高風險功能：`mail.json`（郵件）、`tyrants_tower.json`（魔王之塔）
- 灾变防線明確只支援官服 Windows 前台，台服不需測試
