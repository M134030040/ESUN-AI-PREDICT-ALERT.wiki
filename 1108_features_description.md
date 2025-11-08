  特徵類別一：行為統計與變異性 (Behavior Stats)

  這類特徵主要捕捉帳戶在交易金額和頻率上的基本統計量、波動性以及異常行為模式。這些是金融風控模型中最核心且不可或缺的
  特徵。

  1. 基本金額統計 (已存在，使用 TWD 換算後金額)

  這些特徵描述了帳戶在流出 (outflow) 和 流入 (inflow) 交易方向上的基本金額統計量。所有金額均已換算為新台幣 (TWD)。

   * 特徵名稱：total_outflow, mean_outflow, max_outflow, min_outflow, std_outflow, count_outflow
       * 建構方式：針對每個帳戶 (acct)，從 df_txn 中篩選出以該帳戶為 from_acct 的交易，然後對 txn_amt_twd 欄位計算總和
         (sum)、平均值 (mean)、最大值 (max)、最小值 (min)、標準差 (std) 和交易筆數 (count)。
       * 建構原因：
           * 總金額 (total_outflow)：反映帳戶的總體資金流出規模。高額流出可能與洗錢或詐欺轉移資金有關。
           * 平均值 (mean_outflow)：反映單筆交易的典型金額。異常高或低的平均值可能預示異常行為。
           * 最大值 (max_outflow)：捕捉單筆大額交易。大額交易往往是詐欺的常見模式。
           * 最小值 (min_outflow)：捕捉單筆小額交易。極小額交易可能用於測試帳戶是否活躍。
           * 標準差 (std_outflow)：衡量交易金額的波動性。高波動性可能表示不穩定的交易模式，低波動性則可能表示固定模式的
             詐欺行為。
           * 筆數 (count_outflow)：反映帳戶的交易活躍度。異常高的筆數可能與快速分散資金有關。

   * 特徵名稱：total_inflow, mean_inflow, max_inflow, min_inflow, std_inflow, count_inflow
       * 建構方式：與流出特徵類似，但針對每個帳戶 (acct)，篩選出以該帳戶為 to_acct 的交易，然後對 txn_amt_twd
         欄位計算相應的統計量。
       * 建構原因：與流出特徵類似，但從資金流入的角度捕捉帳戶行為。異常的流入模式可能與接收詐欺資金或洗錢活動有關。

  2. 帳戶全期金額統計 (所有交易，不分流入流出)

  這些特徵綜合了帳戶所有交易（無論是流入還是流出）的金額統計量。

   * 特徵名稱：total_txn_amt, mean_txn_amt, std_txn_amt, max_txn_amt, min_txn_amt
       * 建構方式：將每個帳戶作為 from_acct 和 to_acct 的所有交易合併，然後對 txn_amt_twd
         欄位計算總和、平均值、標準差、最大值和最小值。
       * 建構原因：提供帳戶整體交易活動的概覽，不區分方向。有助於識別帳戶的總體活躍度和金額規模，作為更細緻分析的基礎。

  3. 變異性

  這些特徵衡量交易金額的相對波動程度。

   * 特徵名稱：amt_cv (交易金額波動程度)
       * 建構方式：amt_cv = std_txn_amt / (mean_txn_amt + 1)。在計算時，分母加上 1 是為了避免除以零，並增加數值穩定性。
       * 建構原因：變異係數 (Coefficient of Variation, CV) 是一個標準化的離散度量，它消除了金額絕對值的影響。高 CV
         表示交易金額波動大，可能是不穩定或異常行為的信號；低 CV 可能表示固定模式的交易。

   * 特徵名稱：outflow_cv, inflow_cv (流出/流入金額波動程度)
       * 建構方式：
           * outflow_cv = std_outflow / (mean_outflow + 1)
           * inflow_cv = std_inflow / (mean_inflow + 1)
           * 分母加上 1 增加數值穩定性。
       * 建構原因：分別衡量流出和流入金額的相對波動性。詐欺帳戶可能在單一方向上表現出異常的波動模式，例如，流出金額高度
         波動但流入金額穩定。

  4. 頻率與異常

  這些特徵捕捉帳戶在短時間內交易頻率的異常情況。

   * 特徵名稱：high_txn_count_3, high_txn_count_4, high_txn_count_5 (每日交易筆數超過閾值的次數)
       * 建構方式：
           1. 首先，計算每個帳戶每天的交易總筆數。
           2. 然後，對於每個帳戶，統計其每日交易筆數超過 3、4 或 5 筆的天數。
       * 建構原因：詐欺帳戶常在短時間內進行大量交易以分散資金或快速完成操作。這些特徵直接量化了這種高頻交易的發生次數。

   * 特徵名稱：high_txn_ratio_3, high_txn_ratio_4, high_txn_ratio_5 (每日交易筆數超過閾值的比例)
       * 建構方式：high_txn_ratio_X = high_txn_count_X / (active_days + 1)。分母加上 1 增加數值穩定性。
       * 建構原因：將高頻交易的次數標準化為佔總活躍天數的比例。這比單純的次數更穩定，因為它考慮了帳戶的總體活躍程度。一
         個活躍天數很少但高頻交易次數多的帳戶，其比例會更高，更能凸顯異常。

  5. 方向性與強度

  這些特徵衡量帳戶資金流動的方向性不平衡和交易活躍的強度。

   * 特徵名稱：out_inflow_ratio (出入金額不平衡度)
       * 建構方式：out_inflow_ratio = total_outflow / (total_inflow + 1)。分母加上 1 增加數值穩定性。
       * 建構原因：反映帳戶資金是主要流出還是主要流入。詐欺帳戶可能表現出極端的不平衡，例如只進不出（收款詐欺）或只出不
         進（資金轉移）。

   * 特徵名稱：txn_per_active_day (平均每日交易筆數)
       * 建構方式：txn_per_active_day = total_txn_count / (active_days + 1)。分母加上 1 增加數值穩定性。
       * 建構原因：衡量帳戶在活躍期間的平均交易強度。高強度可能與自動化或快速操作的詐欺行為有關。

  6. 極值差異

  這些特徵捕捉帳戶交易金額的極端範圍。

   * 特徵名稱：max_min_outflow_gap, max_min_inflow_gap (流出/流入極值差異)
       * 建構方式：
           * max_min_outflow_gap = max_outflow - min_outflow
           * max_min_inflow_gap = max_inflow - min_inflow
       * 建構原因：反映帳戶在單一方向上交易金額的跨度。極大的差異可能表示帳戶被用於多種目的，包括正常交易和異常大額或小
         額的詐欺交易。