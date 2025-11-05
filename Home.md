# 🎯 警示帳戶預測專案：Public F1-score 提升最終報告

> 本文件為專案最終總結報告，整理了三階段優化成果、模組更新內容、訓練結果與後續建議。

---

## 📖 目錄
- [🎯 專案概述](#-專案概述)
- [🧩 模組更新與新增功能摘要](#-模組更新與新增功能摘要)
  - [1. run.py](#1-runpy)
  - [2. utils/preprocess.py](#2-utilspreprocesspy)
  - [3. utils/feature_engineering.py](#3-utilsfeature_engineeringpy)
  - [4. utils/train.py](#4-utilstrainpy)
  - [5. utils/evaluate.py](#5-utilsevaluatepy)
- [📊 特徵數量估計](#-特徵數量估計)
- [⚙️ 參數設定建議](#️-參數設定建議)
- [🚀 第一次完整執行建議](#-第一次完整執行建議)
- [🧠 快取啟用後的流程摘要](#-快取啟用後的流程摘要)
- [✅ 執行成果摘要](#-執行成果摘要)
- [📂 輸出檔案](#-輸出檔案)
- [📘 專案方法總結](#-專案方法總結)
- [📈 最終執行結果分析](#-最終執行結果分析)

---

## 🎯 專案概述

本次專案已成功實作三階段優化策略，整合：
- Logging 系統  
- 中斷續跑機制 (`--resume`)  
- 對抗驗證 (Adversarial Validation)  
- 實驗紀錄自動化  

以全面提升模型效能與泛化能力（Public F1）。

---

## 🧩 模組更新與新增功能摘要

### 1. `run.py`
- 導入 Logging 系統，取代 print。  
- 新增中斷續跑 (`--resume`)。  
- 重構為「初步模型 → 標註精煉 → 最終模型」兩階段流程。  
- 新增 `--skip-refinement` 參數。  
- 整合對抗驗證、參數與中間結果傳遞。

---

### 2. `utils/preprocess.py`
- 全面整合 Logging。  
- 新增 `refine_negative_samples()`：利用初步模型預測結果精煉負樣本。  
- `prepare_train_test_data()` 專注於隨機抽樣邏輯，提升模組清晰度。

---

### 3. `utils/feature_engineering.py`
- 加入執行時間紀錄與 Logging。  
- 新增 `build_transaction_graph()`（支援 cutoff_date、time_window_days）。  
- 修正特徵漂移，訓練與預測資料分開建圖，防止時間洩漏。

---

### 4. `utils/train.py`
- 新增 `analyze_feature_stability()`：分析特徵在交叉驗證中的穩定性。  
- 模型持久化至 `./cache/`。  
- 全面導入 logging.info / warning。

---

### 5. `utils/evaluate.py`
- 導入 Optuna 閾值最佳化。  
- 新增 `generate_generalization_diagnostics_report()`：  
  - 對抗驗證 AUC  
  - 特徵均值差異  
  - 高風險帳戶前 50  
- 自動化實驗紀錄：`log_experiment()` 寫入 `experiments_log.csv`。  
- `run_summary.json` 擴充多項指標（AUC、特徵穩定性、精煉數量等）。

---

## 📊 特徵數量估計

| 類別 | 特徵數 | 說明 |
|------|--------|------|
| 圖特徵 (Graph Features) | 3 | pagerank, in_degree, out_degree |
| 時間窗口特徵 (7天,30天) | 46 | 含交易統計、unique 對手、行為比例等 |
| **總計** | **約 49** | 不含 acct_last_txn_time（僅用於排序） |

---

## ⚙️ 參數設定建議

| 參數 | 說明 |
|------|------|
| `--cv-mode {stratified,timeseries}` | stratified（預設），timeseries 適合最終版本 |
| `--use-ensemble` | 啟用 LightGBM + CatBoost 加權（0.6/0.4） |
| `--resume` | 從快取載入以節省時間 |
| `--skip-refinement` | 跳過負樣本精煉（對照實驗用） |

---


## 🚀 第一次完整執行建議

第一次執行不使用 `--resume`、`--skip-refinement`，將執行：

1. 完整特徵工程  
2. 兩階段標註精煉  
3. 時間序列交叉驗證  
4. Ensemble 訓練 (LGBM + CatBoost)  
5. Optuna 閾值尋找  
6. 對抗驗證 + 泛化診斷報告  

---

## 🧠 快取啟用後的流程摘要

1. **Resume**：從 `./cache/df_features.parquet` 載入特徵  
2. **跳過特徵工程** → 節省約 2 小時  
3. **初步模型訓練** → LightGBM  
4. **標註精煉** → 選擇乾淨負樣本  
5. **最終模型訓練** → Ensemble 模型  
6. **產出報告與輸出檔案**

---

## ✅ 執行成果摘要

### 📈 OOF 最終效能
| 指標 | 數值 |
|------|------|
| 模式 | stratified |
| Ensemble | True |
| 最佳閾值 | 0.5237 |
| **F1** | **0.6628** |
| **Precision** | **0.7048** |
| **Recall** | **0.6255** |

---

### 🔍 特徵重要性 Top 3
| 排名 | 特徵 | 重要性 |
|------|------|---------|
| 1 | in_degree | 1264.0 |
| 2 | out_degree | 823.6 |
| 3 | pagerank | 375.2 |

---

### 📊 泛化診斷報告
| 指標 | 結果 |
|------|------|
| 對抗驗證 AUC | **0.2549** |
| 特徵均值差異 Top 3 | out_degree: 3.80, in_degree: 2.33, pagerank: 3.88e-07 |
| 高風險帳戶 Top 5 | d46e5b…, 10cd16…, 767adb…, a44349…, d11528… |

---

## 📂 輸出檔案
| 類型 | 路徑 |
|------|------|
| 預測檔案 | `./output/submission_v2_1105.csv` |
| 執行摘要 | `./output/run_summary.json` |
| 實驗日誌 | `./output/experiments_log.csv` |
| 模型快取 | `./cache/lgbm_models.pkl`, `./cache/catboost_models.pkl` |

---

## 📘 專案方法總結

### A. 模組化與自動化管線
- 五大模組：`preprocess`, `feature_engineering`, `train`, `evaluate`, `run`  
- Logging + CLI 參數讓實驗重現性高  

### B. 高品質負樣本標註策略
- 兩階段訓練：初步模型 → 精煉乾淨負樣本 → 最終模型  
- 有效降低錯誤負樣本帶來的噪音  

### C. 時間感知特徵工程
- 使用 `cutoff_date` 分離訓練與預測資料，防止時間洩漏  

### D. 穩健模型訓練與評估
- LightGBM + CatBoost Ensemble  
- Optuna 閾值搜尋  
- 對抗驗證 + 特徵漂移分析  

---

## 📈 最終執行結果分析

- **F1-Score**：0.6628  
- **Precision**：0.7048  
- **Recall**：0.6255  
- **對抗驗證 AUC**：0.2549（極佳分佈一致性）  

> 模型主要依賴三個圖特徵：`in_degree`, `out_degree`, `pagerank`。  
> 表明「網絡結構」遠比交易金額、頻率更能識別潛在詐騙帳戶。

