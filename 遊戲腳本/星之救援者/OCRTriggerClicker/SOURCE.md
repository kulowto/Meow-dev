# 星之救援者自動助手 — 來源與更新紀錄

## 專案資訊

| 項目 | 內容 |
|------|------|
| 工具名稱 | OCR Trigger Clicker |
| 適用遊戲 | 星之救援者（StarSavior） |
| 框架 | Electron（Windows App） |
| 原作者 | Sid-1996 |
| 目前版本 | v0.4.8（2026-10-24 發布） |

## 重要連結

- **GitHub 主頁**：https://github.com/Sid-1996/ocr-trigger-clicker
- **Releases 頁面**：https://github.com/Sid-1996/ocr-trigger-clicker/releases
- **最新 Release API**：https://api.github.com/repos/Sid-1996/ocr-trigger-clicker/releases/latest
- **任務頁面（含 JSON 下載）**：https://sid-1996.github.io/ocr-trigger-clicker/starsavior.html
- **任務說明（Discussion #1）**：https://github.com/Sid-1996/ocr-trigger-clicker/discussions/1

## 目錄結構

```
OCRTriggerClicker\
├── installer\
│   ├── OCRTriggerClicker-win-Setup-v0.4.8.exe     ← 安裝型（202 MB），裝後自動更新
│   └── OCRTriggerClicker-win-Portable-v0.4.8.zip  ← 免安裝型（194 MB），解壓即用
├── tasks\
│   ├── StarSavior-每日任務.json
│   └── StarSavior-跑馬輔助.json
└── SOURCE.md
```

## 安裝程式版本紀錄

| 版本 | 發布日期 | 下載日期 | 類型 | 檔案名稱 |
|------|---------|---------|------|---------|
| v0.4.8 | 2026-10-24 | 2026-10-29 | Setup | OCRTriggerClicker-win-Setup-v0.4.8.exe |
| v0.4.8 | 2026-10-24 | 2026-10-29 | Portable | OCRTriggerClicker-win-Portable-v0.4.8.zip |

## 安裝驗證紀錄

| 版本 | 安裝日期 | 安裝方式 | 狀態 | 備注 |
|------|---------|---------|------|------|
| v0.4.8 | 2026-10-29 | Setup | ✓ 正常運作 | 任務匯入、視窗選擇、啟動均驗證通過 |

**已知問題（v0.4.8）**：首次安裝的初始化階段（`_deferred_init`）會出現 `save_groups` AttributeError，屬非嚴重錯誤，不影響正常操作。若任務清單未自動顯示，手動透過「匯入任務」載入即可。

## 安裝方式

### 方式 A：Setup 安裝型（推薦，日常使用）

1. 執行 `installer\OCRTriggerClicker-win-Setup-v0.4.8.exe`
2. 安裝至 `%LOCALAPPDATA%\OCRTriggerClicker\current\`
3. App 資料目錄：`%APPDATA%\ocr-trigger-clicker\tasks\`（任務 JSON 存放位置）
4. 之後工具會自動更新，無需手動重新下載

### 方式 B：Portable 免安裝型（搬機 / 無安裝權限用）

1. 解壓 `installer\OCRTriggerClicker-win-Portable-v0.4.8.zip` 至目標資料夾
2. 執行解壓後的 `OCRTriggerClicker.exe`
3. Portable 版本不自動更新，需手動下載新版覆蓋

## 工具更新方式

安裝版：工具啟動後自動更新，無需手動操作。

Portable 版：
1. 前往 [Releases 頁面](https://github.com/Sid-1996/ocr-trigger-clicker/releases) 下載新版 `OCRTriggerClicker-win-Portable.zip`
2. 解壓覆蓋舊版目錄
3. 下載新版存至 `installer\` 並更新上方版本紀錄表格

## 任務 JSON 版本紀錄

| 任務名稱 | 下載日期 | 來源更新日期 | 群組數 | 規則數 | 備注 |
|---------|---------|------------|-------|-------|------|
| StarSavior-每日任務.json | 2026-10-29 | 2026-10-25 | 16 | 71 | 掛機獎勵、派遣、戰鬥探索、星際迴廊、商店、好友、信件、每日 PVP |
| StarSavior-跑馬輔助.json | 2026-10-29 | 2026-10-25 | 6 | 81 | 跑馬事件並行偵測：固定事件、體力/力量型跑馬、支援卡事件 |

## 任務 JSON 更新方式

1. 前往 [任務頁面](https://sid-1996.github.io/ocr-trigger-clicker/starsavior.html) 確認是否有新版
2. 下載新版 JSON 覆蓋 `tasks\` 目錄下對應檔案
3. 更新上方版本紀錄表格的下載日期與來源更新日期

## 使用方式

### 每日任務

1. 啟動工具 → 左上工具列 → 「匯入任務」 → 選 `tasks\StarSavior-每日任務.json`
2. 工具列選擇「StarSavior」遊戲視窗
3. 確保遊戲處於主畫面（大廳）
4. 在群組頁面依序啟動各 `once` 群組 → 按「啟動」

### 跑馬輔助

1. 匯入 `tasks\StarSavior-跑馬輔助.json`
2. 確認角色屬性，體力型或力量型跑馬二選一啟用
3. 使用 parallel 模式，自動偵測跑馬事件觸發

> **注意**：StarSavior 只能前景執行，遊戲視窗需保持可見（不可最小化）

## 解析度說明

| 解析度 | 支援狀態 |
|-------|---------|
| 1920×1080 | 完整支援（任務來源解析度） |
| 1600×900 | 支援（同為 16:9） |
| 其他 16:9 | 通常支援 |
| 非 16:9 | 需重新框選 ROI |

## 問題回報

前往 [GitHub Issues](https://github.com/Sid-1996/ocr-trigger-clicker/issues)，標題加上「StarSavior」方便分類。
