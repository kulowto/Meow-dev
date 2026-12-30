# 遊戲腳本 工作上下文
更新時間：2026-12-30 14:00

## 當前任務
暫停中（使用者目前專注製圖工具）。範圍：星塔旅人（MaaStellaSora）、星之救援者（OCR Trigger Clicker）、兩套腳本架構比較。

## 已完成
- 星塔旅人：安裝 MaaStellaSora v1.8.0；`星塔旅人/SOURCE.md`（GitHub 連結、版本紀錄、台服已知問題追蹤表）；確認 tw 包覆蓋模式，缺 `mail.json`、`tyrants_tower.json` 繁中覆蓋
- 星之救援者：安裝 OCR Trigger Clicker v0.4.8（Setup + Portable 備份）、下載 StarSavior 每日任務 / 跑馬輔助 JSON、`星之救援者/SOURCE.md`，驗證可正常運作

## 待續事項
- 星塔旅人台服測試：管理員開 `MaaStellaSora\MFAAvalonia.exe` → 選「台服」+「桌面端」→ 逐一測試，依 `SOURCE.md` 追蹤表更新狀態
- 比較 MaaStellaSora（MaaFramework）與 OCR Trigger Clicker 的優缺點，研究適合多款遊戲的腳本架構

## 本次參考的文件
（暫態，下次更新清空）

## 嘗試過的路徑（含錯誤與結論）
（暫態，下次更新清空）

## 障礙 / 注意事項
- 第三方程式本體（MaaStellaSora、OCRTriggerClicker installer）已加入 `.gitignore`（Windows Only、非自行開發）
- OCR Trigger Clicker v0.4.8：首次安裝 `_deferred_init` 出現 `save_groups` AttributeError，非嚴重錯誤，手動匯入任務可用；StarSavior **只能前景執行**，遊戲視窗不可最小化
- 跑馬輔助：體力型 / 力量型二選一，依角色屬性自行啟停
- MaaStellaSora 台服：需管理員權限；tw 包高風險功能 `mail.json`（郵件）、`tyrants_tower.json`（魔王之塔）
- 灾变防線只支援官服 Windows 前台，台服不需測試
