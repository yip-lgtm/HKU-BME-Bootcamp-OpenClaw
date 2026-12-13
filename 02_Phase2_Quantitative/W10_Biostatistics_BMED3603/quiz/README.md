# Week 10 Self-Quiz — Biostatistics (BMED3603) 生物統計自測

> 本測驗保留原卷的 10 道選擇題、5 道短答題與 5 道是非題，並補上心智模型、根本分歧、深度問題、Deep Dive 與逐題詳解。先獨立作答、計時 60 分鐘，再對答案；只看答案而不重算，無法分辨「背誦」與「理解」。
> This quiz preserves the original 10 MCQs, 5 short answers and 5 true/false items, and adds mental models, disagreements, deep questions, deep dives and worked solutions. Attempt it closed-book first.

## 使用方法 How to Use

1. 第一遍只做 Part A–C，記錄信心程度：確定／猶豫／猜測。
2. 對答案後，把錯題歸類為概念錯誤、公式錯誤、單位錯誤或臨床詮釋錯誤。
3. 再讀 5 個核心心智模型與 Deep Dive 1–5，最後用「10 個深度問題」口頭自測。
4. 若總分低於 32 分，重做樣本數、信賴區間、ANOVA 與 Bayes 預測值四類計算。
5. 所有血壓例子均以 mmHg 為單位；所有機率都必須寫明「在什麼條件之下」。

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 虛無假設 | null hypothesis, H0 | 無差異或無效應的基準模型 |
| 對立假設 | alternative hypothesis, H1 | 研究者希望偵測的效應 |
| 第一型錯誤 | Type I error, α | H0 為真卻拒絕 H0，假陽性 |
| 第二型錯誤 | Type II error, β | H1 為真卻未拒絕 H0，假陰性 |
| 統計檢定力 | statistical power, 1−β | 真有效應時正確拒絕 H0 的機率 |
| 信賴區間 | confidence interval, CI | 與資料相容的效應大小範圍 |
| 效應量 | effect size | 差異的實際大小，如 Cohen d |
| 變異數分析 | analysis of variance, ANOVA | 同時比較三組以上平均數 |
| 交互作用 | interaction | 一因子效應取決於另一因子水準 |
| 迴歸殘差 | regression residual | 觀測值減去模型預測值 |
| 同方差性 | homoscedasticity | 殘差變異不隨預測值改變 |
| 敏感度 | sensitivity | 病人中檢測陽性的比例 |
| 特異度 | specificity | 健康者中檢測陰性的比例 |
| 陽性預測值 | positive predictive value, PPV | 陽性者中真正患病的比例 |
| 陰性預測值 | negative predictive value, NPV | 陰性者中真正未患病的比例 |
| 盛行率 | prevalence | 族群中現有病例比例 |
| 家族錯誤率 | family-wise error rate, FWER | 多重檢定至少一次假陽性的機率 |
| 決定係數 | coefficient of determination, R² | 模型解釋的 Y 變異比例 |
| 調整後決定係數 | adjusted R² | 懲罰預測變數數目後的 R² |
| 等效性 | equivalence | 效應被證明落在預設可接受範圍內 |

## 5 個核心心智模型

### 模型 1：抽樣分布是推理的橋樑 — Fisher 1925

- 學者與年份：Fisher 1925 系統化實驗設計與顯著性檢定。
- 機制 mechanism：我們只看見一個樣本，必須想像「若 H0 為真、重複抽樣很多次，統計量會如何分布」，p 值才有意義。
- BME 應用：新血壓藥與安慰劑各 30 人，平均差 5.1 mmHg；問題不是差異是否為零，而是此差異在無效應世界中是否罕見。
- 具體數字：p = 0.04 表示 H0 為真時，得到至少同樣極端結果的機率為 4%，不是 H0 為真的機率為 4%。

### 模型 2：錯誤率是設計選擇，不是自然常數 — Neyman 1933

- 學者與年份：Neyman 1933 與 Pearson 的架構把 α、β 與檢定力變成事前設計量。
- 機制：固定樣本數時，降低 α 會提高 β；增加樣本數或降低測量變異，才可同時改善兩者。
- BME 應用：植入式感測器漏報低血糖的代價遠高於偶爾假警報，α 與 β 的取捨應由臨床後果決定。
- 具體數字：α = 0.05、power = 0.80 時，β = 0.20，即真有效應仍有 20% 機會漏檢。

### 模型 3：估計優先於二分判定 — Welch 1947

- 學者與年份：Welch 1947 提出不等變異 t 檢定的近似自由度。
- 機制：點估計加 CI 同時傳達效應大小與不確定性；只報告 p < 0.05 會丟失臨床資訊。
- BME 應用：平均差 CI 為 [−2.5, 5.3] mmHg，資料與輕微有害、無效應、以及 5 mmHg 益處都相容。
- 具體數字：CI 寬度 7.8 mmHg；若臨床重要差異是 3 mmHg，此研究精度不足，不能宣稱等效。

### 模型 4：變異分解而非逐對亂測 — Tukey 1949

- 學者與年份：Tukey 1949 提出誠實顯著差異法，控制成對比較的家族錯誤率。
- 機制：ANOVA 把總變異拆成組間與組內，再以 F 比率判斷組間差異是否超出隨機噪聲。
- BME 應用：四種復健裝置比較步態速度，先做 one-way ANOVA，顯著後才做 Tukey HSD 成對比較。
- 具體數字：4 組有 6 個成對比較；各用 α = 0.05 時，FWER 約 1 − 0.95⁶ = 26.5%。

### 模型 5：先驗機率改變證據意義 — Bayes 1763

- 學者與年份：Bayes 1763 的定理把盛行率、敏感度與特異度連到預測值。
- 機制：檢測性能是「已知疾病狀態時結果如何」；臨床問題卻是「已知結果時疾病機率如何」，兩者方向相反。
- BME 應用：穿戴式心房顫動篩檢在低盛行率族群中，即使敏感度高，陽性結果仍多為假陽性。
- 具體數字：敏感度 0.92、特異度 0.88、盛行率 5% 時，PPV 只有 28.7%，NPV 卻高達 99.5%。

```mermaid
mindmap
  root((Biostatistics))
    Inference
      p value
      Confidence interval
      Power
    Comparison
      t test
      ANOVA
      Interaction
    Modelling
      Regression
      Residuals
      Adjusted R2
    Diagnosis
      Sensitivity
      Specificity
      Predictive value
```

## 3 個根本分歧

### 分歧 1：p 值應否保留 0.05 門檻？

- 保留派最強論證：臨床試驗與器材審批需要事前、可稽核的決策規則；沒有門檻，事後詮釋更容易被利益驅動。Fisher 1925 的傳統亦強調證據強度需配合實驗設計。
- 反對派最強論證：p = 0.049 與 p = 0.051 的證據幾乎相同，卻得到相反結論；二分化鼓勵只追逐顯著性而忽略效應量與 CI。
- 含意 implication：報告應同時給效應量、CI、精確 p 值與事前分析計畫；門檻可作決策工具，但不可代替科學判斷。

### 分歧 2：頻率學派 CI 還是貝氏後驗區間？

- 頻率學派最強論證：不需主觀先驗，長期覆蓋率清楚，監管機構熟悉；Neyman 1933 架構適合重複抽樣的錯誤控制。
- 貝氏派最強論證：臨床者真正想問「效應大於 3 mmHg 的機率是多少」，後驗分布可直接回答，並能整合既往試驗證據。
- 含意：同一資料可給相近數值區間，但詮釋不同；寫報告時必須標明方法與先驗，不能把 95% CI 說成「真值有 95% 機率在此區間」而不加條件。

### 分歧 3：多重比較應嚴格校正還是容忍探索？

- 嚴格校正派：Bonferroni 或 Tukey 1949 的方法控制 FWER，避免在 20 個次要終點中撿出假陽性。
- 探索派：過度校正降低檢定力，早期器材可行性研究可能因此錯過真訊號；完全不報告未校正結果亦不透明。
- 含意：確認性研究事前指定主要終點並校正；探索性研究可報告未校正結果，但必須標示為 hypothesis-generating，並以獨立樣本驗證。

```mermaid
flowchart TD
  A[Research question] --> B{Confirmatory or exploratory}
  B -->|Confirmatory| C[Prespecify endpoint and alpha]
  B -->|Exploratory| D[Report all outcomes transparently]
  C --> E[Control family error]
  D --> F[Validate in new sample]
  E --> G[Clinical decision]
  F --> G
```

## 10 個深度問題

1. 為何 p = 0.03 不能讀成「H0 有 3% 機率為真」？要回答後者還缺什麼？
2. 95% CI [−2.5, 5.3] mmHg 為何既不證明有效，也不證明等效？等效需要什麼額外條件？
3. 四組逐對做 t 檢定時，FWER 如何由 5% 膨脹到約 26.5%？ANOVA 又解決了哪一部分？
4. 固定樣本數時 α 與 β 為何此消彼長？哪些設計改變能同時降低兩者？
5. Levene 檢定 p = 0.008 時為何選 Welch t 檢定？若先看 Levene 才選檢定，有何方法學爭議？
6. 雙因子 ANOVA 交互作用顯著時，為何不能只報告兩個主效應的平均結論？
7. R² = 0.64、r = −0.72、adjusted R² < R² 三者各說明什麼，又各不說明什麼？
8. 殘差非常態時，係數估計、標準誤、p 值與預測區間分別受何影響？補救方法如何選？
9. 敏感度 0.92、特異度 0.88 的檢測，為何在盛行率 5% 時 PPV 只有 28.7%？盛行率升至 30% 會如何？
10. Δ = 10 mmHg、σ = 20 mmHg、α = 0.05、power = 0.80 時，每組為何約需 63 人？脫落率 15% 時如何調整？

---

# Part A：選擇題 Multiple Choice（10 題，每題 2 分，共 20 分）

**1. 臨床試驗主要終點 p = 0.03，正確詮釋是：**

- A. H0 為真的機率是 3%
- B. 若 H0 為真，得到至少同樣極端結果的機率是 3%
- C. 治療組效應大 3%
- D. 結果具臨床顯著性

**答案 Answer：B。** p 值以 H0 為條件，不給 H0 本身的機率，也不量度臨床重要性。臨床顯著性要看效應量與病人結局。

**2. 比較 4 個治療組的血壓平均數，適當檢定是：**

- A. 四個分開的 t 檢定
- B. One-way ANOVA
- C. Paired t-test
- D. Chi-square test

**答案 Answer：B。** 4 組共有 6 個成對比較，逐對 t 檢定使 FWER 約 1 − 0.95⁶ = 26.5%。ANOVA 先做整體檢定，顯著後以 Tukey HSD 等事後檢定定位差異。

**3. Type I 與 Type II error 的關係是：**

- A. α 增加時，固定樣本數下 β 減少
- B. α 增加時 β 增加
- C. α 與 β 互不相關
- D. Type I error 永遠較嚴重

**答案 Answer：A。** 移動決策門檻造成取捨；嚴重性取決於臨床後果。增加樣本數、降低變異或增大可偵測效應，可同時改善 α 與 β 的實際表現。

**4. 簡單線性迴歸 R² = 0.64，正確詮釋是：**

- A. 64% 資料點落在迴歸線上
- B. Y 變異的 64% 由模型解釋
- C. 相關係數是 0.64
- D. 殘差標準誤是 0.64

**答案 Answer：B。** R² = 1 − SS_res/SS_tot。簡單迴歸中 R² = r²，因此 |r| = 0.80，但正負號已遺失。

**5. 兩治療平均差的 95% CI 為 [−2.5, 5.3] mmHg，正確結論是：**

- A. 在 α = 0.05 下不顯著，且尚未證明等效
- B. B 治療較優，因 CI 大多為正
- C. 在 α = 0.05 下顯著
- D. A 治療較好，因 CI 含負值

**答案 Answer：A。** CI 含 0 對應雙尾檢定不顯著；但 CI 也含 5.3 mmHg 的可能益處，所以不能說兩者等效。原稿把「含 0」寫成等效是錯誤，已在此修正。

**6. Levene 等變異檢定 p = 0.008，應使用：**

- A. 假設等變異的標準獨立 t 檢定
- B. Welch t-test
- C. Paired t-test
- D. One-sample t-test

**答案 Answer：B。** p < 0.05 拒絕等變異假設；Welch 1947 的方法調整標準誤與自由度。實務上許多統計學者建議預設使用 Welch 檢定，而非先做預檢定再選方法。

**7. Two-way ANOVA 交互作用 p < 0.001，表示：**

- A. 兩因子主效應都顯著
- B. 一因子的效應取決於另一因子的水準
- C. 資料非常態
- D. 樣本數不相等

**答案 Answer：B。** 例如藥物低劑量有效、高劑量無效甚至有害，劑量效應隨藥物種類而變。此時應報告各組合的 simple effects，而非只看邊際平均。

**8. 統計檢定力 power 的定義是：**

- A. P(reject H0 | H0 true)
- B. P(reject H0 | H1 true)
- C. P(fail to reject H0 | H1 true)
- D. P(H0 true)

**答案 Answer：B。** Power = 1 − β。A 是 α，C 是 β。Power 受效應量、樣本數、α 與變異共同影響，Cohen 1988 的效應量框架常用於事前規劃。

**9. 運動頻率與 BMI 的 Pearson r = −0.72，何者為真？**

- A. BMI 高導致運動少
- B. 運動解釋 BMI 變異的 72%
- C. 存在強負線性關係
- D. 關係不顯著

**答案 Answer：C。** R² = 0.72² = 0.518，即約 51.8% 變異被線性模型解釋。相關不證明因果；顯著性還需樣本數。

**10. 多元迴歸有 3 個預測變數、n = 50，adjusted R² = 0.55、R² = 0.58，為何 adjusted R² 較低？**

- A. 模型必然過度擬合
- B. 預測變數必然高度相關
- C. Adjusted R² 懲罰預測變數數目
- D. 樣本數必然太小

**答案 Answer：C。** 加入變數永遠不會降低未調整 R²；adjusted R² 以自由度懲罰複雜度。差距 0.03 提示部分解釋力可能來自增加參數，但不能單憑此斷定嚴重過度擬合。

```mermaid
sequenceDiagram
  participant R as Researcher
  participant D as Data
  participant M as Model
  R->>D: Prespecify hypothesis
  D->>M: Estimate effect and CI
  M-->>R: p value and effect size
  R->>R: Judge clinical importance
```

# Part B：短答題 Short Answer（5 題，每題 4 分，共 20 分）

**1. 新藥 n = 30 對安慰劑 n = 30，t = 2.10、p = 0.04；收縮壓下降平均藥物 8.2 mmHg、安慰劑 3.1 mmHg。研究者宣稱藥物有效，是否充分？還需什麼資訊？**

**答案：** 平均差 = 5.1 mmHg，p = 0.04 在 α = 0.05 下拒絕 H0，但證據接近門檻，且未給精度。若 pooled SD 約 10 mmHg，Cohen d ≈ 0.51，屬中等效應；5 mmHg 在族群層面可能有意義，個人層面則需配合基線風險。還需：平均差的 95% CI、不良事件、脫落與缺失資料處理、追蹤期間、主要終點是否事前指定、多重終點校正、隨機化與盲法品質、利益衝突。結論應寫「有統計證據顯示平均下降較多」，而非無條件宣稱臨床有效。

**2. 為何多個 t 檢定膨脹 Type I error？ANOVA 如何處理？**

**答案：** k 個獨立檢定各有 α 時，FWER = 1 − (1 − α)^k。4 組 6 個成對比較、α = 0.05 時，FWER = 1 − 0.95⁶ ≈ 26.5%。ANOVA 以單一整體檢定 H0：μ1 = μ2 = μ3 = μ4 控制整體錯誤；拒絕後再用 Tukey HSD、Bonferroni 或 Dunnett 等方法，以校正後門檻定位差異。注意 ANOVA 顯著只表示至少一組不同，不指出哪一組。

**3. 血壓迴歸殘差非常態，Shapiro-Wilk p < 0.01，有何含意與補救？**

**答案：** 係數本身在線性與外生性成立時仍可無偏，但小樣本 t/F 檢定、CI 與預測區間可能不準，極端值亦可能主導擬合。先畫殘差圖、QQ 圖並查離群值與資料錯誤；可考慮對 Y 做 log 或 Box-Cox 轉換、使用 robust standard errors、bootstrap CI、Huber robust regression 或 quantile regression。大樣本時中央極限定理使平均效應推論較穩健，但不自動修正預測區間或異方差問題。

**4. 敏感度 0.92、特異度 0.88、盛行率 5%，計算 PPV 與 NPV 並詮釋。**

**答案：** PPV = 0.92×0.05 / [0.92×0.05 + 0.12×0.95] = 0.046/0.160 = 28.7%。NPV = 0.88×0.95 / [0.88×0.95 + 0.08×0.05] = 0.836/0.840 = 99.5%。陽性者中約七成其實未患病，必須確認檢測；陰性結果則相當可靠。低盛行率篩檢的瓶頸通常是假陽性負擔，而非只看敏感度。

**5. Δ = 10 mmHg、σ = 20 mmHg、α = 0.05 雙尾、power = 0.80，計算每組樣本數。**

**答案：** z_{0.025} = 1.96，z_{0.80} = 0.84。每組 n = 2[(1.96 + 0.84)×20/10]² = 2×5.6² = 62.72，向上取整為 63 人，總數 126 人。若 power 提高至 0.90，z = 1.28，n = 2[(1.96 + 1.28)×2]² ≈ 84.1，即每組 85 人、總數 170 人。樣本數必須向上取整，不能四捨五入向下。

```mermaid
stateDiagram-v2
  [*] --> H0True
  [*] --> H1True
  H0True --> Reject: alpha false positive
  H0True --> Retain: correct
  H1True --> Reject: power correct
  H1True --> Retain: beta false negative
```

# Part C：是非題 True or False（5 題，每題 1 分，共 5 分）

**1. 多元迴歸加入更多預測變數，R² 永遠不下降。**
**答案：True。** 新變數至少可取係數零，故 SS_res 不增、R² 不減；adjusted R² 卻可下降。

**2. p = 0.06 應結論治療無效。**
**答案：False。** 只能說在 α = 0.05 下證據不足；應報告效應量與 CI，判斷是否只是精度不足。

**3. Bonferroni 通常比 Tukey HSD 對全部成對比較更保守。**
**答案：True（一般而言）。** Bonferroni 以 α/k 分割；Tukey 1949 利用 studentized range 分布，專為全部成對比較設計，檢定力通常較高。

**4. Residual standard error 代表平均預測誤差尺度。**
**答案：True。** RSE = sqrt[SS_res/(n − p − 1)]，單位與 Y 相同；約 68% 殘差落在 ±1 RSE 內的前提是殘差近似常態。

**5. Homoscedasticity 表示殘差變異在預測變數各水準保持恒定。**
**答案：True。** 異方差會使標準誤與 CI 失準；可用 residuals vs fitted 圖與 Breusch-Pagan 檢定檢查，再考慮 robust SE 或轉換。

## 評分指南 Score Guide

| 分數 Score | 等級 Grade | 詮釋 Interpretation |
|---|---|---|
| 40–45 | A | 優秀，可進入 Week 11 生理建模 |
| 32–39 | B | 良好，重溫錯題概念 |
| 24–31 | C | 先重讀 Week 10 再前進 |
| < 24 | D | 重做 Week 10 code labs 與本卷計算 |

---

## Deep Dive 1：p 值、CI 與臨床顯著性

中文說明：p 值回答「H0 世界中資料有多罕見」，CI 回答「哪些效應大小與資料相容」，臨床顯著性回答「效應是否大到值得改變照護」。三者不可互相替代。Gosset 1908 的 t 分布處理小樣本平均數不確定性，是本週 t 檢定的基礎。

雙尾檢定的近似關係可寫為：

$$z = \frac{\hat{\Delta} - 0}{SE(\hat{\Delta})}$$

其中 $\hat{\Delta}$ 是估計平均差，$SE$ 是標準誤。工作例子：平均差 5.1 mmHg、SE = 2.43 mmHg，則 z ≈ 2.10，雙尾 p ≈ 0.036，與原題 t = 2.10、p = 0.04 相近。95% CI 約 5.1 ± 1.96×2.43 = [0.34, 9.86] mmHg；下限接近零，顯示益處可能很小。

真實案例：降壓藥平均多降 5 mmHg，若不良事件增加跌倒風險，淨益處取決於年齡與基線心血管風險。只寫 p < 0.05 會掩蓋這種取捨。

```mermaid
graph LR
  A[Effect estimate] --> B[Confidence interval]
  A --> C[p value]
  B --> D[Clinical judgement]
  C --> D
  E[Harms and cost] --> D
```

## Deep Dive 2：ANOVA、FWER 與交互作用

中文說明：ANOVA 不是「比較變異數誰大」，而是借組間與組內變異的比率檢定平均數。Fisher 1925 的變異分解思想使多組比較能在單一整體檢定下進行。

$$F = \frac{MS_{between}}{MS_{within}} = \frac{SS_{between}/(k-1)}{SS_{within}/(N-k)}$$

其中 k 是組數，N 是總樣本數，MS 是均方。工作例子：k = 4、N = 80、SS_between = 270、SS_within = 1520，則 MS_between = 90、MS_within = 20、F = 4.50，自由度 (3, 76)，p 約 0.006，整體差異顯著，之後才做成對比較。

真實案例：兩種外骨骼裝置在年輕與年長病人中的步速改善方向相反，交互作用顯著；若只報告裝置平均效應，會對年長病人給出誤導建議。

## Deep Dive 3：迴歸、R² 與殘差診斷

中文說明：迴歸係數是「其他變數固定時，X 增加一單位，Y 平均改變多少」；R² 是解釋變異比例，不是因果證明，也不是預測準確度的唯一指標。Pearson 1900 的卡方與相關傳統提醒我們，模型適合度必須檢查。

$$R^2 = 1 - \frac{SS_{res}}{SS_{tot}}, \quad R^2_{adj} = 1 - (1-R^2)\frac{n-1}{n-p-1}$$

其中 p 是預測變數數目。工作例子：n = 50、p = 3、R² = 0.58，則 adjusted R² = 1 − 0.42×49/46 = 1 − 0.447 = 0.553，與題目 0.55 一致。

真實案例：以年齡、BMI 與鈉攝取預測血壓，R² = 0.58 仍留下 42% 未解釋變異；若殘差隨預測血壓呈漏斗形，異方差使高血壓病人的 CI 過窄，應使用 robust SE 或轉換。

```mermaid
classDiagram
  class RegressionModel {
    +coefficients
    +residuals
    +R2
    +checkAssumptions()
  }
  class DiagnosticPlot {
    +QQplot
    +residualPlot
  }
  RegressionModel --> DiagnosticPlot
```

## Deep Dive 4：診斷檢測與 Bayes 更新

中文說明：敏感度與特異度以真實疾病狀態為條件，PPV 與 NPV 以檢測結果為條件。盛行率改變時，前兩者（在相同族群譜下）相對穩定，後兩者大幅改變。

$$PPV = \frac{Se \times Prev}{Se \times Prev + (1-Sp)(1-Prev)}$$

其中 Se 是敏感度、Sp 是特異度、Prev 是盛行率。工作例子已在短答 4 完成：Se = 0.92、Sp = 0.88、Prev = 0.05，PPV = 28.7%。若 Prev 升至 0.30，PPV = 0.276/(0.276 + 0.084) = 76.7%。

真實案例：同一穿戴式心律警報用於一般消費者與心臟科門診病人，後者盛行率較高，陽性警報可信度完全不同；器材驗證必須報告目標族群。

## Deep Dive 5：檢定力與樣本數設計

中文說明：樣本數不是越大越「科學」，而是為偵測事前指定的臨床重要差異，平衡錯誤率、成本與病人負擔。Cohen 1988 把效應量標準化，使不同單位的研究可比較。

$$n_{per\ group} = 2\left[\frac{(z_{1-\alpha/2}+z_{power})\sigma}{\Delta}\right]^2$$

其中 σ 是組內標準差，Δ 是最小臨床重要差異。工作例子：α = 0.05、power = 0.80、σ = 20、Δ = 10，得每組 62.72 → 63 人。若預期脫落 15%，招募數 = 63/0.85 = 74.1 → 每組 75 人。

真實案例：復健機器人試驗若以過小的 Δ 設計，樣本數膨脹且延誤上市；若 Δ 過大，則可能漏掉對病人有意義的步速改善。Δ 必須由臨床與病人價值決定，不能事後按結果倒推。

```mermaid
flowchart LR
  A[Clinical difference] --> D[Sample size]
  B[Variability sigma] --> D
  C[Alpha and power] --> D
  D --> E[Adjust for dropout]
  E --> F[Recruitment target]
```

---

## 詳解 1：p 值的條件方向

p = P(資料至少同樣極端 | H0)，不是 P(H0 | 資料)。後者需要先驗 P(H0) 與 H1 下的資料機率，用 Bayes 定理更新。把兩者混淆稱為 transposed conditional fallacy。例子：p = 0.03 的罕見疾病篩檢，若先驗盛行率極低，陽性後真正患病機率仍可低於 50%。

## 詳解 2：不顯著不等於等效

CI [−2.5, 5.3] 同時包含 0 與臨床重要益處 5 mmHg，因此資料不足以判定。等效研究須事前設定 margin，例如 ±3 mmHg，並要求整個 CI 落在 [−3, 3] 內（或用 TOST 雙單側檢定）。本 CI 超出上限，故等效未成立。

## 詳解 3：FWER 膨脹與 ANOVA

4 組成對比較數 = 4×3/2 = 6。假設檢定獨立，至少一次假陽性機率 = 1 − 0.95⁶ = 0.265。ANOVA 先以單一 F 檢定控制整體 α；事後 Tukey HSD 再控制全部成對比較的 FWER。ANOVA 本身不指出哪對不同。

## 詳解 4：α、β 與設計槓桿

門檻越嚴，拒絕 H0 越難，α 降而 β 升。增加 n 使抽樣分布變窄；降低 σ（標準化量測、配對設計、調整基線共變量）提高訊噪比；增大真效應亦提高 power。三者都能在同一 α 下降低 β。配對設計尤其適合 BME 的同一受試者前後量測。

## 詳解 5：Welch 檢定與預檢定爭議

Levene p = 0.008 顯示變異不等，Welch 檢定以各組自身變異計算 SE 並調整自由度，避免 pooled variance 扭曲。爭議在於「先檢定假設、再選方法」會改變最終錯誤率，且 Levene 檢定本身檢定力隨 n 變化；因此許多指南建議直接預設 Welch 檢定。

## 詳解 6：交互作用優先詮釋

交互作用顯著表示效應大小或方向隨另一因子改變。應畫 interaction plot，報告每個組合的平均與 CI，再做 simple effects。例如裝置 A 對年輕人 +0.20 m/s、對年長人 −0.05 m/s，邊際平均 +0.075 m/s 對兩群都不具代表性。

## 詳解 7：R²、r 與 adjusted R²

R² = 0.64 表示模型解釋 Y 變異 64%。r = −0.72 表示強負線性關係，r² = 0.518。Adjusted R² < R² 是自由度懲罰的必然結果，不自動證明過度擬合；判斷過度擬合要看交叉驗證、校準與外部驗證表現。

## 詳解 8：殘差非常態的後果分層

係數點估計主要依賴線性與外生性；標準誤與 p 值依賴抽樣分布近似；預測區間最依賴殘差分布本身。先查離群值與模型誤設，再選轉換、robust SE、bootstrap 或 robust regression。若問題是異方差而非常態，轉換未必是首選。

## 詳解 9：盛行率如何改寫 PPV

盛行率 5% 時，每 1000 人約 50 名病人、950 名健康者；真陽性 46 人、假陽性 114 人，PPV = 46/160 = 28.7%。盛行率 30% 時，真陽性 276 人、假陽性 84 人，PPV = 276/360 = 76.7%。檢測本身未變，族群改變了陽性結果的意義。

## 詳解 10：樣本數與脫落調整

每組 n = 2[(1.96 + 0.84)×20/10]² = 62.72 → 63。脫落 15% 表示只有 85% 完成，招募 n = 63/0.85 = 74.12 → 75 人，總招募 150 人。若脫落與治療或結局相關，單純膨脹樣本數不能消除偏倚，還需意向治療分析與缺失資料敏感度分析。

## 最後檢查清單 Final Checklist

- [ ] 能用一句話正確定義 p 值、α、β 與 power，並寫明條件方向。
- [ ] 能由 CI 判斷顯著性，並區分不顯著、等效與精度不足。
- [ ] 能計算 FWER、PPV、NPV 與兩組比較樣本數，且向上取整。
- [ ] 能解釋 ANOVA、交互作用、Tukey HSD 與 Bonferroni 的分工。
- [ ] 能區分 r、R²、adjusted R²、RSE 與殘差診斷。
- [ ] 能為 BME 試驗寫出事前分析計畫：主要終點、Δ、σ、α、power、脫落率。

**Maintainer**: BME Bootcamp Agent | **Week 10** | **BMED3603: Biostatistics**
