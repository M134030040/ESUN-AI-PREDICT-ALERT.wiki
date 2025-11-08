# 🧠 Feature Engineering Documentation (v10)
> **Project:** E.SUN Account Alert Prediction  
> **Version:** v10  
> **Total Features:** 124  
> **Last Updated:** 2025-11-08  

---

## 📊 類別一：行為統計與變異性 (Behavior Stats)

這類特徵主要捕捉帳戶在交易金額和頻率上的基本統計量、波動性以及異常行為模式。這些是金融風控模型中最核心且不可或缺的特徵。

---

### 1️⃣ 基本金額統計 (已存在，使用 TWD 換算後金額)

**說明**  
這些特徵描述了帳戶在流出 (outflow) 和 流入 (inflow) 交易方向上的基本金額統計量。所有金額均已換算為新台幣 (TWD)。

#### 特徵名稱
`total_outflow`, `mean_outflow`, `max_outflow`, `min_outflow`, `std_outflow`, `count_outflow`

**建構方式**
- 對每個帳戶 (`acct`)，從 `df_txn` 篩選以該帳戶為 `from_acct` 的交易。
- 對 `txn_amt_twd` 欄位計算：sum, mean, max, min, std, count。

**建構原因**
- **total_outflow**：反映帳戶資金流出規模，與洗錢/詐欺轉移資金相關。
- **mean_outflow**：單筆平均金額，異常高低可能代表異常行為。
- **max_outflow**：單筆大額交易是常見詐欺訊號。
- **min_outflow**：小額交易可能是測試帳戶活躍性。
- **std_outflow**：高波動表示不穩定交易；低波動可能為固定詐欺模式。
- **count_outflow**：交易活躍度，高筆數可能與快速資金分散有關。

#### 特徵名稱
`total_inflow`, `mean_inflow`, `max_inflow`, `min_inflow`, `std_inflow`, `count_inflow`

**建構方式**
- 類似於 outflow，但以帳戶為 `to_acct` 計算相同統計量。

**建構原因**
- 從資金流入角度捕捉帳戶異常，特別是接收詐欺資金或洗錢活動。

---

### 2️⃣ 帳戶全期金額統計 (所有交易)

**特徵名稱**  
`total_txn_amt`, `mean_txn_amt`, `std_txn_amt`, `max_txn_amt`, `min_txn_amt`

**建構方式**
- 將帳戶作為 `from_acct` 和 `to_acct` 的所有交易合併。
- 對 `txn_amt_twd` 計算 sum, mean, std, max, min。

**建構原因**
- 提供帳戶整體交易活動概覽，有助識別總體活躍度與金額規模。

---

### 3️⃣ 變異性

**特徵名稱**
`amt_cv`, `outflow_cv`, `inflow_cv`

**建構方式**
- `amt_cv = std_txn_amt / (mean_txn_amt + 1)`
- `outflow_cv = std_outflow / (mean_outflow + 1)`
- `inflow_cv = std_inflow / (mean_inflow + 1)`

**建構原因**
- 變異係數（CV）衡量相對波動性，高 CV 代表異常波動或詐欺活動。

---

### 4️⃣ 頻率與異常

**特徵名稱**
`high_txn_count_3`, `high_txn_count_4`, `high_txn_count_5`  
`high_txn_ratio_3`, `high_txn_ratio_4`, `high_txn_ratio_5`

**建構方式**
1. 計算每帳戶每日交易筆數。
2. 統計每日筆數 > 3、4、5 的天數與比例。

**建構原因**
- 短期內大量交易是典型詐欺特徵；比例化後可更穩定比較。

---

### 5️⃣ 方向性與強度

**特徵名稱**
`out_inflow_ratio`, `txn_per_active_day`

**建構方式**
- `out_inflow_ratio = total_outflow / (total_inflow + 1)`
- `txn_per_active_day = total_txn_count / (active_days + 1)`

**建構原因**
- 衡量資金流動方向性與交易密度，高比率可能代表異常單向流動。

---

### 6️⃣ 極值差異

**特徵名稱**
`max_min_outflow_gap`, `max_min_inflow_gap`

**建構方式**
- `max_min_outflow_gap = max_outflow - min_outflow`
- `max_min_inflow_gap = max_inflow - min_inflow`

**建構原因**
- 衡量帳戶交易金額跨度；極大差異可能顯示混合正常與詐欺交易。

---

**本類別特徵總數：23 個**

---

## 🔗 類別二：關聯結構 (Network / Relation)

分析帳戶與交易對手的關係、互動模式與集中程度。

---

### 1️⃣ 基本網絡結構 (3 特徵)
`out_degree`, `in_degree`, `total_degree`

- **建構方式**：統計每帳戶對手數（出入方向分別計算）。
- **建構原因**：反映帳戶交易網絡的廣度或集中度。

---

### 2️⃣ 對手性質 (4 特徵)
`from_to_acct_type_ratio_1`, `from_to_acct_type_ratio_2`,  
`to_from_acct_type_ratio_1`, `to_from_acct_type_ratio_2`

- **建構方式**：根據對手帳戶類型統計比例（玉山/他行）。
- **建構原因**：詐欺帳戶可能偏好特定銀行類型以規避監管。

---

### 3️⃣ 關係特性 (6 特徵)
`self_txn_ratio`, `top_counterparty_ratio`, `counterparty_entropy`,  
`reciprocal_txn_count`, `cross_bank_ratio`, `mutual_txn_ratio`

- **建構方式**：
  - 自環交易比例
  - 最常交易對手筆數比例
  - Shannon Entropy 計算對手多樣性
  - 雙向交易數與比例

- **建構原因**：
  - 測試帳戶、共犯集中交易、跨行頻繁互動皆為可疑行為。

---

**本類別特徵總數：13 個**

---

## ⏰ 類別三：時間維度 (Temporal Pattern)

分析帳戶交易活動的時間分布、週期性與變化趨勢。  
已依據「安全時間特徵重構」進行調整以避免時間洩漏。

---

### 1️⃣ 基本時間特性 (5 特徵)
`activity_decay_rate`, `active_days`, `avg_txn_interval`,  
`total_txn_count`, `account_lifespan`

- **建構方式**：
  - `activity_decay_rate = 1 / (days_since_last_txn + 1)`
  - 活躍天數與交易間隔計算
  - `account_lifespan = last_txn_date - first_txn_date + 1`

- **建構原因**：
  - 捕捉帳戶活躍跨度與最近活動程度，避免時間洩漏。

---

### 2️⃣ 週期性與活躍度 (2 特徵)
`relative_night_activity`, `inactive_gap_mean`

- **建構方式**：
  - 夜間交易比例轉換為相對活躍度
  - 計算交易間隔平均天數

- **建構原因**：
  - 非典型時間交易或間歇活躍是詐欺特徵。

---

### 3️⃣ 漸變性 (9 特徵)
`rolling_change_zscore_all_{3,7,14}d`,  
`rolling_change_zscore_outflow_{3,7,14}d`,  
`rolling_change_zscore_inflow_{3,7,14}d`

- **建構方式**：
  - 每帳戶計算最近 N 日交易金額變化，轉為 Z-score。
- **建構原因**：
  - 觀察短期內金額異常變化，捕捉短暫詐欺行為。

---

### 4️⃣ 交易集中度 (1 特徵)
`density_zscore_by_period`

- **建構方式**：
  - `(total_txn_count / (account_lifespan + 1))` → Z-score。
- **建構原因**：
  - 高密度交易代表異常集中活動。

---

**本類別特徵總數：17 個**

---

## 💳 類別四：通路與通貨分布 (Channel / Currency)

分析帳戶在不同通路與幣別的使用偏好與多樣性。

---

### 1️⃣ 通路使用 (23 特徵)

`channel_ratio_{01~07,99,UNK}`,  
`dominant_channel_{01~07,99,UNK}`,  
`dominant_channel_txn_count`,  
`channel_entropy`, `channel_switch_count`, `channel_switch_rate`

- **建構方式**：
  - 通路比例、主要通路 One-Hot 編碼、多樣性 (Entropy)
  - 通路切換頻率統計

- **建構原因**：
  - 詐欺帳戶可能集中或頻繁切換特定通路以規避偵測。

---

### 2️⃣ 通貨類型 (33 特徵)

`currency_ratio_{AUD~ZAR}`,  
`mean_amt_currency_{AUD~ZAR}`,  
`cross_currency_txn_flag`

- **建構方式**：
  - 計算各幣別交易比例與平均金額。
  - 是否使用多種幣別的二元旗標。

- **建構原因**：
  - 跨幣別操作或偏好特定外幣可能揭示詐欺行為。

---

**本類別特徵總數：56 個**

---

## ⚡ 類別五：組合特徵與異常比率 (Interaction / Anomaly)

捕捉多維特徵交互作用與群體相對異常程度。

---

### 1️⃣ 組合特徵 (9 特徵)

`mean_amt_channel_{01~07,99,UNK}`  
- **建構方式**：計算各通路平均交易金額 (TWD)。
- **建構原因**：特定通路異常金額偏高可揭示詐欺傾向。

---

### 2️⃣ 異常度量 (3 特徵)

`zscore_outflow_max`, `zscore_inflow_max`, `zscore_txn_amt_mean`

- **建構方式**：各帳戶相對全體 Z-score。
- **建構原因**：量化帳戶金額異常程度，高分數為異常警訊。

---

### 3️⃣ 雙向關聯 (1 特徵)
`reciprocal_txn_flag`

- **建構方式**：若帳戶存在雙向交易則標 1。
- **建構原因**：雙向互動異常多或少皆可能為詐欺信號。

---

### 4️⃣ 混合信號 (2 特徵)
`relative_amt_change`, `entropy_ratio`

- **建構方式**：
  - `(mean_outflow - mean_inflow) / (mean_outflow + mean_inflow + 1e-6)`
  - `counterparty_entropy / (channel_entropy + 1e-6)`

- **建構原因**：
  - 結合資金流動與行為多樣性，用於捕捉多維異常。

---

**本類別特徵總數：15 個**

---

## 🧾 總結 Summary

| 類別 | 特徵數 | 主題 |
|------|--------|------|
| 行為統計與變異性 | 23 | 金額統計與波動 |
| 關聯結構 | 13 | 對手關係與網絡 |
| 時間維度 | 17 | 活躍度與時間模式 |
| 通路與通貨分布 | 56 | 通路與幣別使用偏好 |
| 組合特徵與異常比率 | 15 | 多維交互與異常行為 |

**總特徵數：124 個**

---

📌 **備註**
- 所有金額統一以新台幣 (TWD) 換算。
- 所有比例特徵以 `(x / (denominator + 1e-6))` 形式計算。
- 滾動與 Z-score 特徵依訓練集統計量標準化，以防時間洩漏。
- 本版本對應 feature_engineering.py v10。
