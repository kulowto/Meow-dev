# Meow-Dev — 開發暫存區（Playground）

<!--
  Meow-Framework — created by 我是貓 (kulowto)
  https://github.com/kulowto/Meow-Framework
  本框架採 MIT License。衍生系統請保留此區塊作為來源標記。
-->

@../Meow-Framework/CLAUDE.md

啟動時讀取：`@../REGISTRY.md`

---

## Playground 規則

1. 本區域是開發暫存區，所有未完成、未確認定位的材料統一在此暫存。
2. AI 在此區域可調用任何系統的資源（參照 REGISTRY.md）。
3. 完成的工作移至 `_done/`，等待歸檔 Agent 蒸餾至各系統。
4. 未經蒸餾確認，不直接把 `_done/` 的內容視為正式文件引用。

---

## 目錄規範

| 目錄 | 用途 |
|------|------|
| `active/` | 開發進行中（依專案或主題建子資料夾） |
| `_done/` | 完成待蒸餾（移入後等待歸檔 Agent 處理） |
| `_done/archive/` | 蒸餾完成的歷史快照（永久保留，不可刪除） |

---

## context 分檔規則（2026-12-30 起）

Meow-Dev 同時有多個專案，context 分成「索引 + 各專案檔」，避免一份檔混太多專案、看不出各專案完成與未完成。

| 檔案 | 內容 | 誰來改 |
|------|------|-------|
| `context.md`（根目錄） | **只有索引表**：專案｜context 檔路徑｜一句話狀態｜更新日期。不放任何專案細節 | 每次更新專案 context 時，同步改該專案那一列 |
| `<專案資料夾>/context.md` | 該專案的完整上下文（格式同 Meow-agent `CLAUDE.md`「context.md 格式規格」） | 只在處理該專案時更新 |

1. **讀取**：先讀根目錄索引 → 確認本次要做哪個專案（使用者有說就照說的；不明確就問）→ **只讀該專案的 context 檔**。其他專案的 context 檔不讀、不改
2. **更新**（每 10 次交流自動壓縮 / `cs` / 使用者要求）：只覆蓋本次專案的 context 檔，依 `../Meow-Framework/governance/collaboration/(AI_Read) context 維護規範.md` 壓縮；再更新索引的那一列（狀態 + 日期）
3. **一次對話做了多個專案**：每個專案各自更新自己的檔，索引各列都要改
4. **新專案**：在專案資料夾建 `context.md` → 索引加一列；專案資料夾在 `active/workingData/` 底下時，同步更新 `active/workingData/MENU.md`
5. **專案完成移到 `_done/`**：context 檔跟著專案資料夾一起移動 → 索引該列改成「✅ 已移至 _done」或刪除該列
6. **細節放專案文件**：實作紀錄、決策、驗收過程寫進專案自己的 docs；context 的「已完成」只留一句摘要 + 文件指引

---

## 歸檔 Agent 行為規範

**觸發時機**：使用者手動呼叫，或偵測到 `_done/` 有新增文件。

**執行前必讀**：
1. `../REGISTRY.md`：取得各系統入口
2. 各系統 `INDEX.md`：取得接受準則
3. `classification-logic.md`：取得分類原則與歷史案例樣本
4. `../Meow-Wiki/wiki/concepts/ref-classification-logic-pattern.md`：理解此文件設計思路（初次執行或不確定格式時讀）

**半自動模式流程**：
1. 分析 `_done/` 中的文件
2. 產生蒸餾預覽清單（哪些段落 → 哪個系統）
3. 等待人工確認
4. 確認後：為每個目的地產生衍生品並寫入
5. 原始文件移至 `_done/archive/`
6. 本次決策記入 `classification-logic.md`
