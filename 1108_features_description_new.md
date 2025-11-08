# 🧱 特徵工程說明文件 (Feature Engineering Overview)

---

## 特徵類別一：行為統計與變異性 (Behavior Stats)

這類特徵主要捕捉帳戶在交易金額和頻率上的基本統計量、波動性以及異常行為模式。這些是金融風控模型中最核心且不可或缺的特徵。

---

### 1. 基本金額統計 (使用 TWD 換算後金額)

**特徵名稱：**  
`total_outflow`, `mean_outflow`, `max_outflow`, `min_outflow`, `std_outflow`, `count_outflow`  
`total_inflow`, `mean_inflow`, `max_inflow`, `min_inflow`, `std_inflow`, `count_inflow`

**建構方式：**
- 流出：針對每個帳戶 (acct)，從 `df_txn` 中篩選 `from_acct` = 該帳戶的交易，計算金額欄位的 `sum`, `mean`, `max`, `min`, `std`, `count`。
- 流入：針對每個帳戶 (acct)，篩選 `to_acct` = 該帳戶的交易，計算相同的統計量。

**建構原因：**
- 反映帳戶資金進出規模與典型金額。
- 大額交易可能與詐欺資金轉移有關，小額交易可能是測試帳戶行為。
- 高波動性表示不穩定模式；低波動性可能為固定模式的詐欺行為。

---

### 2. 帳戶全期金額統計

**特徵名稱：**  
`total_txn_amt`, `mean_txn_amt`, `std_txn_amt`, `max_txn_amt`, `min_txn_amt`

**建構方式：**
- 將每個帳戶所有流入與流出交易合併，計算金額欄位的 `sum`, `mean`, `std`, `max`, `min`。

**建構原因：**
- 提供帳戶整體交易活動概覽，作為其他分析的基礎。

---

### 3. 變異性

**特徵名稱：**  
`amt_cv`, `outflow_cv`, `inflow_cv`

**建構方式：**
- `amt_cv = std_txn_amt / (mean_txn_amt + 1)`
- `outflow_cv = std_outflow / (mean_outflow + 1)`
- `inflow_cv = std_inflow / (mean_inflow + 1)`

**建構原因：**
- 衡量交易金額的相對波動性。高 CV 表示異常波動，低 CV 表示固定模式。

---

### 4. 頻率與異常

**特徵名稱：**  
`high_txn_count_3`, `high_txn_count_4`, `high_txn_count_5`  
`high_txn_ratio_3`, `high_txn_ratio_4`, `high_txn_ratio_5`

**建構方式：**
1. 計算每帳戶每日交易筆數。  
2. 統計每日交易筆數超過 3、4、5 筆的天數。  
3. 將次數除以活躍天數 (`active_days + 1`) 以獲得比例。

**建構原因：**
- 高頻交易次數與比例可反映潛在的異常快速操作行為。

---

### 5. 方向性與強度

**特徵名稱：**  
`out_inflow_ratio`, `txn_per_active_day`

**建構方式：**
- `out_inflow_ratio = total_outflow / (total_inflow + 1)`
- `txn_per_active_day = total_txn_count / (active_days + 1)`

**建構原因：**
- 衡量資金流向不平衡與每日平均交易強度。

---

### 6. 極值差異

**特徵名稱：**  
`max_min_outflow_gap`, `max_min_inflow_gap`

**建構方式：**
- `max_min_outflow_gap = max_outflow - min_outflow`  
- `max_min_inflow_gap = max_inflow - min_inflow`

**建構原因：**
- 捕捉帳戶交易金額的跨度。極大的差距可能表示多用途或異常交易行為。

---

📊 **本類別特徵數量：23 個**

---

## 特徵類別二：關聯結構 (Network / Relation)

這類特徵著重於帳戶與交易對手的關係、互動模式與集中度。

---

### 1. 基本網絡結構 (3 個特徵)
`out_degree`, `in_degree`, `total_degree`

---

### 2. 對手性質 (4 個特徵)
`from_to_acct_type_ratio_1`, `from_to_acct_type_ratio_2`  
`to_from_acct_type_ratio_1`, `to_from_acct_type_ratio_2`

---

### 3. 關係特性 (6 個特徵)
`self_txn_ratio`, `top_counterparty_ratio`, `counterparty_entropy`,  
`reciprocal_txn_count`, `cross_bank_ratio`, `mutual_txn_ratio`

---

📊 **本類別特徵數量：13 個**

---

## 特徵類別三：時間維度 (Temporal Pattern)

分析帳戶交易活動的時間規律與變化趨勢，所有時間特徵皆已經過「安全時間重構」。

---

### 1. 基本時間特性 (5 個特徵)
`activity_decay_rate`, `active_days`, `avg_txn_interval`, `total_txn_count`, `account_lifespan`

---

### 2. 週期性與活躍度 (2 個特徵)
`relative_night_activity`, `inactive_gap_mean`

---

### 3. 漸變性 (9 個特徵)
`rolling_change_zscore_all_{3,7,14}d`,  
`rolling_change_zscore_outflow_{3,7,14}d`,  
`rolling_change_zscore_inflow_{3,7,14}d`

---

### 4. 交易集中度 (1 個特徵)
`density_zscore_by_period`

---

📊 **本類別特徵數量：17 個**

---

## 特徵類別四：通路與通貨分布 (Channel / Currency)

分析帳戶交易時使用的通路與幣別偏好。

---

### 1. 通路使用 (23 個特徵)
`channel_ratio_{01,...,99,UNK}`  
`dominant_channel_{01,...,99,UNK}`  
`dominant_channel_txn_count`, `channel_entropy`,  
`channel_switch_count`, `channel_switch_rate`

---

### 2. 通貨類型 (33 個特徵)
`currency_ratio_{AUD,...,ZAR}`,  
`mean_amt_currency_{AUD,...,ZAR}`,  
`cross_currency_txn_flag`

---

📊 **本類別特徵數量：56 個**

---

## 特徵類別五：組合特徵與異常比率 (Interaction / Anomaly)

結合不同維度以捕捉更複雜的異常行為。

---

### 1. 組合特徵 (9 個特徵)
`mean_amt_channel_{01,...,99,UNK}`

---

### 2. 異常度量 (3 個特徵)
`zscore_outflow_max`, `zscore_inflow_max`, `zscore_txn_amt_mean`

---

### 3. 雙向關聯 (1 個特徵)
`reciprocal_txn_flag`

---

### 4. 混合信號 (2 個特徵)
`relative_amt_change`, `entropy_ratio`

---

📊 **本類別特徵數量：15 個**

---

## 📋 總結：特徵類別與數量一覽

| 類別 | 中文名稱 | 英文名稱 | 特徵數量 |
|------|-----------|-----------|-----------|
| 一 | 行為統計與變異性 | Behavior Stats | 23 |
| 二 | 關聯結構 | Network / Relation | 13 |
| 三 | 時間維度 | Temporal Pattern | 17 |
| 四 | 通路與通貨分布 | Channel / Currency | 56 |
| 五 | 組合特徵與異常比率 | Interaction / Anomaly | 15 |

---

📊 **特徵總數：124 個**

---
