# BIM Clash Detection Workflow 自動化方案

## 目標
將 Navisworks clash detection workflow（步驟 1-8）自動化，並整合 Claude API 作為流程協調器。

---

## 現有 Workflow 分析

| 步驟 | 動作 | 自動化方法 | 複雜度 |
|------|------|-----------|--------|
| 1 | 打開 Navisworks | Python subprocess + pyautogui | 低 |
| 2 | 打開 BIM 360 Glue | pyautogui UI 自動化（需要輸入密碼） | 中 |
| 3 | 打開 .nwf 檔案 | Navisworks .NET API | 中 |
| 4 | 另存為 .nwd | FiletoolsTaskRunner.exe 或 .NET API | 低 |
| 5 | Run clash test | Navisworks .NET API | 高 |
| 6 | BIM Track group results | BIM Track API | 中 |
| 7 | 導出 HTML report | Navisworks .NET API | 中 |
| 8 | 儲存 .nwd | Navisworks .NET API | 低 |

---

## 建議架構

```
┌─────────────────────────────────────────────────────────────┐
│                     用戶觸發                                 │
│           (手動執行 / Windows Task Scheduler)                │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                 Python 主控腳本                              │
│            (main_orchestrator.py)                            │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ Claude API  │  │ Navisworks  │  │  BIM Track  │          │
│  │  (決策層)   │  │  .NET API   │  │    API      │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

---

## 實施計劃

### Phase 1: 環境設置
1. 安裝 Python 3.10+ 及必要套件
   - `pip install anthropic pyautogui pywinauto pythonnet requests`
2. 安裝 Visual Studio 2022 (Community 免費版)
3. 下載 Navisworks 2024 SDK
4. 獲取 BIM Track API credentials
5. 獲取 Claude API key

### Phase 2: Navisworks .NET Plugin 開發 (C#)
開發一個 C# plugin 處理步驟 3-5, 7-8：

**檔案**: `ClashAutomationPlugin.cs`
- `OpenNwfFile(string path)` - 打開 .nwf
- `SaveAsNwd(string path)` - 儲存為 .nwd
- `RunClashTests()` - 執行已設定嘅 clash test
- `ExportHtmlReport(string outputPath)` - 導出 HTML
- `SaveDocument()` - 儲存文件

### Phase 3: Python Orchestrator 開發
**檔案**: `main_orchestrator.py`

```python
# 主要功能模組
├── navisworks_controller.py   # 控制 Navisworks 啟動/關閉
├── bim360_handler.py          # BIM 360 Glue 登入處理
├── bimtrack_api.py            # BIM Track API 整合
├── claude_brain.py            # Claude API 決策層
└── config.py                  # 設定檔（路徑、credentials）
```

### Phase 4: Claude API 整合
Claude 負責：
1. **錯誤分析**: 當步驟失敗時分析原因並建議解決方案
2. **流程決策**: 根據 clash 數量決定是否需要人工介入
3. **Report 生成**: 分析 clash results 並生成摘要

### Phase 5: BIM Track API 整合
- 使用 BIM Track REST API 處理 clash grouping
- 將 Navisworks clash results 推送到 BIM Track
- 從 BIM Track 拉取 grouped results

---

## 需要開發嘅檔案

### C# (.NET Plugin)
```
C:\Claude\NavisClashPlugin\
├── NavisClashPlugin.sln
├── NavisClashPlugin\
│   ├── ClashAutomationPlugin.cs    # 主要 plugin 邏輯
│   ├── ClashTestRunner.cs          # Clash test 執行
│   ├── DocumentHandler.cs          # 文件操作
│   └── ReportExporter.cs           # HTML 導出
```

### Python (Orchestrator)
```
C:\Claude\bim_automation\
├── main.py                         # 入口點
├── config.py                       # 設定
├── orchestrator\
│   ├── __init__.py
│   ├── navisworks_controller.py    # NW 控制
│   ├── bim360_handler.py           # BIM 360 處理
│   ├── bimtrack_api.py             # BIM Track API
│   └── claude_brain.py             # Claude 決策
├── utils\
│   ├── __init__.py
│   ├── file_utils.py               # 檔案操作
│   └── logger.py                   # 日誌
└── requirements.txt
```

---

## BIM 360 登入處理

由於需要電郵 + 密碼登入，有兩個選項：

**選項 A (推薦)**: 手動預先登入
- 每日第一次手動登入 BIM 360
- 之後嘅自動化可以利用 session

**選項 B**: UI 自動化
- 用 pyautogui 自動輸入密碼
- 需要安全地儲存密碼（例如 Windows Credential Manager）
- 風險：密碼更新時需要修改

---

## 排程執行

使用 Windows Task Scheduler：
```
觸發器: 每日 9:00 AM
動作: pythonw.exe C:\Claude\bim_automation\main.py --scheduled
```

---

## 驗證方法

1. **單元測試**: 每個模組獨立測試
2. **整合測試**: 用測試 .nwf 檔案執行完整流程
3. **End-to-end 測試**:
   - 手動觸發完整 workflow
   - 確認 HTML report 正確生成
   - 確認 BIM Track 有收到 grouped results
   - 確認 .nwd 正確儲存

---

## 風險及緩解

| 風險 | 緩解措施 |
|------|---------|
| BIM 360 session timeout | 加入 session 檢查及自動重新登入 |
| Navisworks crash | 加入 process 監控及自動重啟 |
| BIM Track API rate limit | 加入 retry logic 及 backoff |
| 網絡問題 | 加入重試機制，Claude 分析錯誤 |

---

## BIM Track API 備註

需要確認 BIM Track API 存取權限：
- 聯絡 BIM Track 支援或查看 https://developers.bimtrack.co/
- 如果無法獲得 API，備選方案：
  - 使用 UI 自動化 (pyautogui) 操作 BIM Track plugin
  - 直接喺 Navisworks 用 .NET API 做 custom grouping（唔經 BIM Track）

---

## 實施順序

### Step 1: 環境設置 ✓ (你已有安裝權限)
- [ ] 安裝 Python 3.10+
- [ ] 安裝 Visual Studio 2022 Community
- [ ] 安裝 Navisworks 2024 SDK
- [ ] 申請 Claude API key (https://console.anthropic.com/)
- [ ] 查詢 BIM Track API 權限

### Step 2: 開發 Navisworks Plugin (C#)
- [ ] 建立 Visual Studio 專案
- [ ] 實作文件操作功能
- [ ] 實作 clash test 執行
- [ ] 實作 HTML 導出
- [ ] 測試 plugin

### Step 3: 開發 Python Orchestrator
- [ ] 設定 Python 專案結構
- [ ] 實作 Navisworks 控制
- [ ] 實作 BIM 360 處理
- [ ] 整合 Claude API
- [ ] 整合 BIM Track API（或 UI 自動化）

### Step 4: 整合及測試
- [ ] 整合所有模組
- [ ] 用測試檔案驗證
- [ ] 設定排程執行

---

## 預計成果

完成後，你只需要：
1. **手動模式**: 執行 `python main.py` 一鍵完成步驟 1-8
2. **排程模式**: Windows Task Scheduler 自動執行

Claude API 會：
- 監控每個步驟嘅狀態
- 分析錯誤並提供解決方案
- 生成執行報告
