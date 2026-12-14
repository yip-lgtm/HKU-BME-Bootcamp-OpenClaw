# Week 10 Notes — Biostatistics: Hypothesis Testing & ANOVA (BMED3603)

> 本週是生物醫學工程量化方法的決策核心：當我們說一台新血壓計「更準」、一種新敷料「癒合更快」、一個 ECG 分類器「更好」時，
> 我們到底憑甚麼排除「只是抽樣運氣」？本筆記把假設檢定 hypothesis testing、t 檢定、變異數分析 ANOVA、
> 非參數檢定 non-parametric tests 與檢定力分析 power analysis 連成一條可操作的推理鏈。
> 學習目標不是背公式，而是能在臨床試驗、醫療器械驗證與訊號處理實驗中，正確選擇檢定、解讀 p 值、
> 報告效應大小 effect size，並在研究開始前算出需要多少受試者。

This week is the decision-making core of quantitative methods in biomedical engineering: when we say that a new blood pressure monitor is "more accurate", a new dressing "heals faster", or an ECG classifier is "better", on what basis do we rule out that it is "just sampling luck"? These notes connect hypothesis testing, the t test, analysis of variance (ANOVA), non-parametric tests, and power analysis into one operable chain of reasoning. The learning goal is not to memorise formulas, but to be able, in clinical trials, medical device validation, and signal-processing experiments, to choose the correct test, interpret the p-value, report the effect size, and calculate before a study begins how many participants are needed.

## 本週地圖與中英對照術語表 Terminology

This week's map and bilingual terminology table (Terminology).

| 中文 | English | 定義要點 |
|---|---|---|
| 零假設 | null hypothesis H0 | 無效應、無差異的基準狀態 |
| 對立假設 | alternative hypothesis H1 | 研究者希望證據支持的方向或差異 |
| 顯著性水平 | significance level alpha | 預先容忍的第一型錯誤率，常用 0.05 |
| 第一型錯誤 | type I error | H0 為真卻拒絕 H0，假陽性 false positive |
| 第二型錯誤 | type II error | H1 為真卻未拒絕 H0，假陰性 false negative |
| 檢定力 | statistical power | 1-beta，效應真實存在時偵測到的機率 |
| p 值 | p-value | 在 H0 下得到至少同樣極端數據的機率 |
| 標準誤 | standard error SE | 樣本均值的抽樣不確定性，s 除以 sqrt n |
| 自由度 | degrees of freedom df | 可自由變動的獨立資訊量 |
| 效應大小 | effect size | 差異的實際幅度，如 Cohen d、eta squared |
| 信賴區間 | confidence interval CI | 與數據相容的參數值範圍 |
| 多重比較 | multiple comparisons | 同時做多次檢定導致錯誤率膨脹 |
| 事後檢定 | post-hoc test | ANOVA 顯著後定位哪幾組不同 |
| 配對設計 | paired design | 同一受試者前後或配對測量 |
| 非參數檢定 | non-parametric test | 不假設常態分佈、常以秩 rank 運算 |
| 臨床意義 | clinical significance | 差異是否大到改變臨床決策 |

```mermaid
mindmap
  root((Week 10 Biostatistics))
    Hypothesis testing
      H0 and H1
      alpha beta power
      p value
    t test
      one sample
      independent
      paired
      Welch
    ANOVA
      F ratio
      post hoc
      two way
    Non parametric
      Mann Whitney
      Wilcoxon
      Kruskal Wallis
    Power analysis
      effect size
      sample size
```

## 5 個核心心智模型

5 core mental models.

### 模型 1：假設檢定是「在 H0 世界裡量度意外程度」— Fisher 1925 與 Neyman 1933

Mental model 1: hypothesis testing is "measuring the degree of surprise in the H0 world" — Fisher 1925 and Neyman 1933.

**學者與年份**：Fisher 1925 提出顯著性檢定 significance testing；Neyman 1933 與 Pearson 合作建立
以 alpha、beta 與檢定力為核心的決策框架；兩者後來被教科書混合使用，理解其差異正是本週第一課。

**Scholars and years**: Fisher 1925 proposed significance testing; Neyman 1933, working with Pearson, built a decision framework centred on alpha, beta, and statistical power; the two were later mixed together in textbooks, and understanding their difference is precisely the first lesson of this week.

**機制 mechanism**：先假設一個刻意保守的世界 H0，例如新藥與安慰劑平均收縮壓相同，mu1 等於 mu2。
再問：如果這個世界為真，我們手上的樣本均值差異有多罕見？檢定統計量把「差異」除以「抽樣噪聲」，
得到一個無單位的意外指數；p 值是這個指數在 H0 分佈尾部的面積。p 小不代表 H0 機率小，
只代表數據與 H0 不相容 incompatible。決策規則必須在看數據前定下 alpha，否則事後挑門檻等於作弊。

**Mechanism**: First assume a deliberately conservative world, H0, for example that a new drug and a placebo have the same mean systolic blood pressure, mu1 equals mu2. Then ask: if this world were true, how rare would the difference in sample means in our hands be? The test statistic divides the "difference" by the "sampling noise", giving a unitless index of surprise; the p-value is the area in the tail of the distribution of this index under H0. A small p does not mean that the probability of H0 is small; it only means that the data are incompatible with H0. The decision rule must fix alpha before looking at the data, otherwise choosing the threshold afterwards is cheating.

**BME 應用與數字**：Phase III 確證性試驗常用雙側 alpha 0.05、檢定力 0.80 至 0.90。
若真實降壓效應為 5 mmHg、標準差 10 mmHg，則 Cohen d 等於 0.5，
每組約需 64 人才有 80% 機會得到 p 小於 0.05；若只招 20 人，檢定力約 34%，
即使藥物有效，三分之二機會會得到不顯著結果——這不是藥無效，而是設計太弱。

**BME application and numbers**: Phase III confirmatory trials commonly use a two-sided alpha of 0.05 and power of 0.80 to 0.90. If the true blood-pressure-lowering effect is 5 mmHg and the standard deviation is 10 mmHg, then Cohen d equals 0.5, and about 64 people per group are needed for an 80% chance of obtaining p less than 0.05; if only 20 people are recruited, the power is about 34%, and even if the drug is effective, there is a two-thirds chance of a non-significant result — this is not the drug being ineffective, but the design being too weak.

```mermaid
flowchart TD
  A[提出 H0 與 H1] --> B[預先設定 alpha]
  B --> C[收集樣本數據]
  C --> D[計算檢定統計量]
  D --> E[得到 p 值]
  E --> F{p 小於 alpha}
  F -->|是| G[拒絕 H0 報告效應與 CI]
  F -->|否| H[未拒絕 H0 檢查檢定力]
```

### 模型 2：t 檢定是「訊號除以噪聲，噪聲由樣本估計」— Student 1908

Mental model 2: the t test is "signal divided by noise, with the noise estimated from the sample" — Student 1908.

**學者與年份**：Student 1908，即 William Gosset 以筆名 Student 發表 t 分佈，
解決小樣本且總體標準差 sigma 未知時，z 檢定低估不確定性的問題。

**Scholars and years**: Student 1908, that is, William Gosset publishing the t distribution under the pen name Student, solved the problem that the z test underestimates uncertainty when the sample is small and the population standard deviation sigma is unknown.

**機制 mechanism**：分子是觀察到的均值差異訊號 signal，分母是標準誤 standard error，
即該差異在重複抽樣下自然波動的幅度。當 n 小，s 本身估計不穩，t 分佈尾部比常態分佈厚，
臨界值更大，自動懲罰小樣本的過度自信；n 趨大時 t 分佈趨近常態分佈。
三種變體只差在分母與自由度：單一樣本比對已知值、獨立兩樣本比對兩組人、
配對樣本先逐人作差再比對零。Welch 1947 的不等變異數版本不假設兩組方差相等，
現代實務多以 Welch 為預設，因為它在方差相等時損失極小、方差不等時保護第一型錯誤。

**Mechanism**: The numerator is the observed mean-difference signal, and the denominator is the standard error, that is, the magnitude by which that difference naturally fluctuates under repeated sampling. When n is small, s itself is estimated unstably, the tails of the t distribution are heavier than those of the normal distribution, and the critical value is larger, automatically penalising the overconfidence of small samples; as n grows large, the t distribution approaches the normal distribution. The three variants differ only in the denominator and degrees of freedom: the one-sample test compares against a known value, the independent two-sample test compares two groups of people, and the paired test first takes the difference for each person and then compares it with zero. The unequal-variance version of Welch 1947 does not assume that the two groups have equal variances, and modern practice mostly uses Welch as the default, because it loses very little when the variances are equal and protects the type I error rate when they are unequal.

**BME 應用與數字**：原筆記血壓例子中藥物 A 均值約 129.6 mmHg、藥物 B 約 118.9 mmHg，
差異 10.7 mmHg、合併標準差約 3.0 mmHg，t 約 8.0、df 18、p 小於 0.001、d 約 3.6。
這是教學上誇張的大效應；真實降壓藥差異多為 3 至 8 mmHg，必須同時報告差異與 95% CI，
而非只寫「顯著」。

**BME application and numbers**: In the blood pressure example in the original notes, drug A has a mean of about 129.6 mmHg and drug B about 118.9 mmHg, a difference of 10.7 mmHg, a pooled standard deviation of about 3.0 mmHg, t about 8.0, df 18, p less than 0.001, and d about 3.6. This is an exaggeratedly large effect for teaching purposes; real differences between antihypertensive drugs are mostly 3 to 8 mmHg, and the difference and its 95% CI must be reported together, rather than merely writing "significant".

### 模型 3：ANOVA 把總變異拆帳 — Fisher 1925

Mental model 3: ANOVA settles the accounts of total variation — Fisher 1925.

**學者與年份**：Fisher 1925 在《Statistical Methods for Research Workers》中系統化變異數分析；
Fisher 1935 進一步以隨機化與實驗設計鞏固其因果解讀基礎。

**Scholars and years**: Fisher 1925 systematised analysis of variance in *Statistical Methods for Research Workers*; Fisher 1935 further consolidated the basis for its causal interpretation through randomisation and experimental design.

**機制 mechanism**：比較三組以上均值時，逐對做 t 檢定會令整體假陽性率膨脹：
4 組有 6 次比較，alpha 0.05 時至少一次假陽性機率約 1 減 0.95 的 6 次方，等於 26.5%。
ANOVA 改為一次拆帳：總平方和 SS_total 等於組間 SS_between 加組內 SS_within。
若各組均值真相同，組間均方與組內均方都估計同一 sigma 平方，F 比值接近 1；
若組間均值散開，分子被效應灌大，F 遠大於 1。ANOVA 顯著只說「至少一對不同」，
定位工作交給 Tukey HSD 等事後檢定。

**Mechanism**: When comparing the means of three or more groups, doing pairwise t tests inflates the overall false-positive rate: with 4 groups there are 6 comparisons, and at alpha 0.05 the probability of at least one false positive is about 1 minus 0.95 to the power of 6, equal to 26.5%. ANOVA instead settles the accounts all at once: the total sum of squares SS_total equals the between-group SS_between plus the within-group SS_within. If the group means are truly the same, the between-group mean square and the within-group mean square both estimate the same sigma squared, and the F ratio is close to 1; if the group means spread apart, the numerator is inflated by the effect and F is far greater than 1. A significant ANOVA only says that "at least one pair differs"; the job of locating which pairs is handed to post-hoc tests such as Tukey HSD.

**BME 應用與數字**：三種鎮痛劑疼痛分數均值約 A 6.28、B 4.10、C 5.20，各 n 等於 10。
組間差異遠大於組內標準差約 0.4，F 將達數十、p 小於 0.001、eta squared 約 0.85。
但臨床上還要問：B 比 C 低 1.1 分是否達到最小臨床重要差異 MCID（疼痛量表常取 1 至 2 分）？
統計帳本與臨床帳本必須同時結算。

**BME application and numbers**: The mean pain scores for three analgesics are about A 6.28, B 4.10, and C 5.20, each with n equal to 10. The between-group differences are far larger than the within-group standard deviation of about 0.4, F will reach several dozen, p is less than 0.001, and eta squared is about 0.85. But clinically one must also ask: is B being 1.1 points lower than C enough to reach the minimal clinically important difference, MCID (often taken as 1 to 2 points on a pain scale)? The statistical ledger and the clinical ledger must both be settled.

```mermaid
graph LR
  A[SS total 總變異] --> B[SS between 組間]
  A --> C[SS within 組內]
  B --> D[MS between]
  C --> E[MS within]
  D --> F[F ratio]
  E --> F
  F --> G{顯著嗎}
  G -->|是| H[Tukey 事後比較]
  G -->|否| I[檢查效應與檢定力]
```

### 模型 4：秩檢定用排序換取穩健性 — Wilcoxon 1945、Mann 1947、Kruskal 1952

Mental model 4: rank tests exchange ordering for robustness — Wilcoxon 1945, Mann 1947, Kruskal 1952.

**學者與年份**：Wilcoxon 1945 提出符號秩檢定；Mann 1947 與 Whitney 發表 U 檢定；
Kruskal 1952 與 Wallis 把秩方法推廣至多組。

**Scholars and years**: Wilcoxon 1945 proposed the signed-rank test; Mann 1947 and Whitney published the U test; Kruskal 1952 and Wallis extended rank methods to multiple groups.

**機制 mechanism**：當數據嚴重偏態、有極端離群值、或是順序量表 ordinal scale
（如疼痛 0 至 10、Likert 滿意度）時，均值與常態假設失去意義。秩方法先把所有觀測值排序編號，
再比較各組的秩和 rank sum；一個 1000 ms 的反應時間離群值只比次大值多 1 個秩，
不會像均值那樣被拉走。代價是資訊損失：數據真常態時，Mann-Whitney 的漸近相對效率約 95.5%，
損失很小；數據重尾時它反而比 t 檢定更有力。注意它檢定的通常是分佈位置或隨機優勢，
只有在兩組形狀相近時才可解讀為中位數差異。

**Mechanism**: When data are severely skewed, contain extreme outliers, or come from an ordinal scale (such as pain from 0 to 10, or Likert satisfaction), means and normality assumptions lose their meaning. Rank methods first sort all observations and assign them ranks, then compare the rank sums of the groups; a reaction-time outlier of 1000 ms is only 1 rank above the next largest value and will not drag the result away as it would a mean. The cost is a loss of information: when the data are truly normal, the asymptotic relative efficiency of Mann-Whitney is about 95.5%, a very small loss; when the data are heavy-tailed, it is instead more powerful than the t test. Note that what it tests is usually distributional location or stochastic dominance, and only when the two groups have similar shapes can it be interpreted as a difference in medians.

**BME 應用與數字**：住院日數 length of stay 典型右偏：多數人 3 至 5 天，少數人 40 天。
比較兩種術後照護路徑時，Mann-Whitney 或對數轉換比 t 檢定穩健；
若 n 每組 30、住院日中位數 4 對 6 天，秩檢定能偵測而均值可能被兩名長期住院者掩蓋。

**BME application and numbers**: Length of stay is typically right-skewed: most people stay 3 to 5 days, while a few stay 40 days. When comparing two post-operative care pathways, Mann-Whitney or a log transformation is more robust than the t test; if n is 30 per group and the median lengths of stay are 4 versus 6 days, a rank test can detect the difference whereas the mean may be masked by two long-stay patients.

### 模型 5：檢定力分析是研究設計的預算表 — Cohen 1988

Mental model 5: power analysis is the budget sheet of study design — Cohen 1988.

**學者與年份**：Cohen 1988 出版《Statistical Power Analysis for the Behavioral Sciences》，
Cohen 1992 的入門文章令 d 等於 0.2、0.5、0.8 的小中大慣例廣為流傳——同時也被誤用至今。

**Scholars and years**: Cohen 1988 published *Statistical Power Analysis for the Behavioral Sciences*, and Cohen 1992's introductory article made the small, medium, and large conventions of d equal to 0.2, 0.5, and 0.8 widely circulated — and also misused to this day.

**機制 mechanism**：alpha、檢定力、效應大小、樣本量四者互相鎖定，固定其中三個，第四個被決定。
效應大小把原始差異除以標準差，令 mmHg、mV、疼痛分數可跨研究比較。
樣本量與效應大小平方成反比：想偵測的效應減半，所需 n 變四倍。這條平方律是
臨床試驗成本爆炸的數學根源，也是監管機構要求事前申報樣本量計算的原因——
事後以「觀察檢定力」為不顯著結果辯護在邏輯上是循環的。

**Mechanism**: Alpha, power, effect size, and sample size are locked together: fix any three and the fourth is determined. Effect size divides the raw difference by the standard deviation, allowing mmHg, mV, and pain scores to be compared across studies. Sample size is inversely proportional to the square of the effect size: halving the effect one wishes to detect makes the required n four times as large. This square law is the mathematical root of exploding clinical-trial costs, and also the reason regulators require sample-size calculations to be declared in advance — defending a non-significant result after the fact with "observed power" is logically circular.

**BME 應用與數字**：偵測 d 等於 0.8 需每組約 26 人，d 等於 0.5 需 64 人，d 等於 0.2 需 394 人
（雙側 alpha 0.05、檢定力 0.80）。招募成本若每人 5000 港元，三個設計的受試者成本
分別約 26 萬、64 萬與 394 萬港元，效應假設寫錯一位，預算差一個數量級。

**BME application and numbers**: Detecting d equal to 0.8 requires about 26 people per group, d equal to 0.5 requires 64 people, and d equal to 0.2 requires 394 people (two-sided alpha 0.05, power 0.80). If recruitment costs 5000 Hong Kong dollars per person, the participant costs of the three designs are about 260,000, 640,000, and 3,940,000 Hong Kong dollars respectively; getting the effect assumption wrong by one digit makes the budget differ by an order of magnitude.

## 3 個根本分歧

3 fundamental disagreements.

### 分歧 1：p 值二分決策 vs 信賴區間與效應量報告

Fundamental disagreement 1: dichotomous p-value decisions vs reporting confidence intervals and effect sizes.

**甲方最強論證（決策派）**：Neyman 1933 的框架本來就是為行動而設——藥批不批、器械上不上線，
必須有預先承諾的門檻，否則每個研究者事後自圓其說，假陽性率無從控制。alpha 0.05
雖是慣例，卻提供了跨研究可比的紀律，監管審批尤其需要這種可審計的規則。

**The strongest argument for Side A (the decision camp)**: The framework of Neyman 1933 was designed for action in the first place — whether a drug is approved or a device goes live must have a pre-committed threshold, otherwise every researcher rationalises after the fact and the false-positive rate cannot be controlled. Although alpha 0.05 is a convention, it provides discipline that is comparable across studies, and regulatory approval in particular needs this kind of auditable rule.

**乙方最強論證（估計派）**：p 等於 0.049 與 0.051 在證據強度上幾乎無異，卻被二分法判為相反結論；
p 值不告訴效應多大、精確度多高。信賴區間同時呈現點估計與不確定性，
例如降壓差異 5.0 mmHg、95% CI 1.2 至 8.8，臨床人員立刻能判斷是否值得換藥。

**The strongest argument for Side B (the estimation camp)**: p equal to 0.049 and 0.051 are almost identical in strength of evidence, yet dichotomisation judges them as opposite conclusions; the p-value does not say how large the effect is or how precise it is. A confidence interval presents the point estimate and the uncertainty at the same time; for example, a blood-pressure-lowering difference of 5.0 mmHg with a 95% CI of 1.2 to 8.8 lets clinicians immediately judge whether switching medication is worthwhile.

**含義 implication**：現代報告標準是兩者並陳加效應大小；決策門檻保留給監管與預註冊分析，
科學解讀以區間為主。只報 p 值的研究，在 BME 期刊審稿中已屬不合格。

**Implication**: The modern reporting standard is to present both together with the effect size; decision thresholds are reserved for regulation and pre-registered analyses, while scientific interpretation is led by intervals. A study that reports only a p-value is already unqualified in BME journal peer review.

### 分歧 2：單尾檢定是否合法 — 方向性假設 vs 保守雙尾

Fundamental disagreement 2: whether one-tailed tests are legitimate — directional hypotheses vs conservative two-tailed tests.

**甲方最強論證（單尾派）**：若新感測器的物理原理只可能降低噪聲、臨床上只關心新療法是否優於對照，
把 alpha 全放在一側可提高檢定力，同等 n 下更易偵測真效應，或同等檢定力下少招約 20% 受試者，
對罕見病與昂貴植入物試驗是實質倫理收益。

**The strongest argument for Side A (the one-tailed camp)**: If the physical principle of a new sensor can only reduce noise, and clinically one cares only about whether a new therapy is superior to the control, putting all of alpha on one side can increase power, making a true effect easier to detect at the same n, or requiring about 20% fewer participants at the same power, which is a substantive ethical benefit for trials of rare diseases and expensive implants.

**乙方最強論證（雙尾派）**：現實中「不可能變差」的宣稱屢屢被推翻；單尾檢定對反方向的大效應
（例如新藥反而升壓 10 mmHg）給出 p 接近 1，形式上「不顯著」，掩蓋安全訊號。
且研究者常在看到數據方向後才宣稱單尾，實際 alpha 翻倍。

**The strongest argument for Side B (the two-tailed camp)**: In reality, claims of "it cannot get worse" are repeatedly overturned; a one-tailed test gives p close to 1 for a large effect in the opposite direction (for example, a new drug instead raising blood pressure by 10 mmHg), formally "non-significant", masking a safety signal. Moreover, researchers often claim a one-tailed test only after seeing the direction of the data, so the actual alpha is doubled.

**含義 implication**：除非方向性假設在預註冊中寫明且反方向結果會被視為與零效應同等處理，
否則用雙尾；非劣效性 non-inferiority 設計是單尾邏輯的正規化版本，見詳解 10。

**Implication**: Unless the directional hypothesis is stated in the pre-registration and a result in the opposite direction will be treated the same as a null effect, use a two-tailed test; the non-inferiority design is the formalised version of one-tailed logic, see Detailed Explanation 10.

### 分歧 3：顯著性門檻之爭 — alpha 0.05、0.005，還是放棄門檻

Fundamental disagreement 3: the dispute over significance thresholds — alpha 0.05, 0.005, or abandoning thresholds.

**甲方最強論證（維持 0.05）**：門檻是協調工具；提高嚴格度會令所需樣本量上升約 70%
（alpha 由 0.05 改 0.005、檢定力 0.80、d 0.5 時每組由 64 增至約 108 人），
小型 BME 實驗室與早期器械研究將無力負擔，創新被扼殺，且歷史文獻可比性斷裂。

**The strongest argument for Side A (keeping 0.05)**: A threshold is a coordination tool; raising the strictness increases the required sample size by about 70% (when alpha changes from 0.05 to 0.005, with power 0.80 and d 0.5, each group increases from 64 to about 108 people), small BME laboratories and early-stage device research will be unable to afford it, innovation will be stifled, and comparability with the historical literature will break.

**乙方最強論證（改革派）**：在先驗機率低、分析自由度高的探索性研究中，p 剛小於 0.05 的發現
多數無法複製；把「顯著」門檻降至 0.005 可大幅提高陽性預測值。
更激進者主張完全放棄門檻，改報 p 值的連續證據、貝葉斯因子或區間。

**The strongest argument for Side B (the reform camp)**: In exploratory research with a low prior probability and many degrees of freedom in analysis, most discoveries with p just below 0.05 cannot be replicated; lowering the "significance" threshold to 0.005 can greatly increase the positive predictive value. More radical proponents argue for abandoning thresholds altogether and instead reporting the continuous evidence of the p-value, Bayes factors, or intervals.

**含義 implication**：務實做法是分層：確證性試驗維持預註冊 alpha 並控制多重比較；
探索性分析明示其探索性質、報告全部比較與 FDR 校正，不把 p 等於 0.04 包裝成定論。

**Implication**: The pragmatic approach is stratification: confirmatory trials keep the pre-registered alpha and control multiple comparisons; exploratory analyses explicitly state their exploratory nature, report all comparisons and FDR correction, and do not package p equal to 0.04 as a definitive conclusion.

## 10 個深度問題

1. 為甚麼 p 值不是「H0 為真的機率」？若要算後者還缺甚麼資訊？
   Why is the p-value not "the probability that H0 is true"? What further information is needed to calculate the latter?
2. 做 20 次獨立檢定、每次 alpha 0.05，至少一次假陽性的機率是多少？Bonferroni 與 FDR 如何取捨？
   If 20 independent tests are performed, each with alpha 0.05, what is the probability of at least one false positive? How should one choose between Bonferroni and FDR?
3. 配對 t 檢定與獨立 t 檢定何時用？配對相關 r 如何定量決定配對是否划算？
   When should the paired t test and the independent t test be used? How does the paired correlation r quantitatively determine whether pairing is worthwhile?
4. ANOVA 三大假設是甚麼？各用甚麼方法檢查，違反時有甚麼替代方案？
   What are the three major assumptions of ANOVA? What method is used to check each, and what alternatives are there when they are violated?
5. 效應大小 Cohen d、r、eta squared 各自量度甚麼？為甚麼大樣本下顯著不等於重要？
   What do the effect sizes Cohen d, r, and eta squared each measure? Why does significance in a large sample not equal importance?
6. Type I 錯誤率膨脹的數學來源是甚麼？Tukey、Bonferroni、Scheffe 三者適用場景有何不同？
   What is the mathematical source of type I error rate inflation? How do the applicable scenarios of Tukey, Bonferroni, and Scheffe differ?
7. 樣本量計算中的效應大小應如何估計？用先導研究 pilot 的觀察效應有甚麼陷阱？
   How should the effect size in a sample-size calculation be estimated? What are the pitfalls of using the observed effect from a pilot study?
8. 配對設計的方差縮減公式是甚麼？r 等於 0.3、0.5、0.7 時標準誤各縮減多少？
   What is the variance-reduction formula for a paired design? By how much is the standard error reduced when r equals 0.3, 0.5, and 0.7 respectively?
9. 如何以 APA 格式報告 t 檢定與 ANOVA 結果？一份合格報告必須包含哪五個元素？
   How should t test and ANOVA results be reported in APA format? Which five elements must a qualified report contain?
10. 優效性、非劣效性、等效性檢定的 H0 與 H1 如何寫？醫療器械試驗為何常用非劣效性？
   How are H0 and H1 written for superiority, non-inferiority, and equivalence tests? Why do medical device trials often use non-inferiority?

## Deep Dive 1 假設檢定的機率邏輯 Probability Logic of Hypothesis Testing

中英對照核心句：p 值是「假設 H0 為真時，數據有多極端」的機率，英文寫作
P(data at least as extreme given H0)，條件在右邊、數據在左邊，次序不可顛倒。
Alpha 與 beta 是一對蹺蹺板：固定 n 與真實效應，把臨界值右移令 alpha 變小，
H1 分佈落在臨界值左邊的面積 beta 必然變大。唯一同時壓低兩者的方法是增加 n
令標準誤縮小、兩個分佈分離，或用配對設計、共變量調整降低噪聲。

Core sentence in Chinese and English: the p-value is the probability of "how extreme the data are assuming H0 is true", written in English as P(data at least as extreme given H0), with the condition on the right and the data on the left; the order must not be reversed. Alpha and beta are a seesaw pair: fixing n and the true effect, moving the critical value to the right makes alpha smaller, and the area of the H1 distribution falling to the left of the critical value, beta, necessarily becomes larger. The only way to push both down at the same time is to increase n so that the standard error shrinks and the two distributions separate, or to reduce noise using a paired design or covariate adjustment.

$$ \alpha = P(\text{reject } H_0 \mid H_0 \text{ true}), \quad \beta = P(\text{fail to reject } H_0 \mid H_1 \text{ true}), \quad \text{Power} = 1 - \beta $$

變量定義：alpha 為第一型錯誤率，由研究者事前設定；beta 為第二型錯誤率，
取決於真實效應、n 與 alpha；power 為檢定力。數值例：單尾檢定、標準化效應 0.5、
alpha 0.05 時臨界值 z 等於 1.645，beta 等於 Phi(1.645 減 0.5) 等於 Phi(1.145) 約 0.874，
檢定力只有 12.6%——單一觀測的「效應」根本偵測不了，必須靠 n 把標準誤壓小：
n 等於 64 時標準誤為 sigma 的八分之一，標準化效應放大至 4.0，檢定力躍升至接近 1。

Variable definitions: alpha is the type I error rate, set by the researcher in advance; beta is the type II error rate, depending on the true effect, n, and alpha; power is the statistical power. Numerical example: in a one-tailed test with a standardised effect of 0.5 and alpha 0.05, the critical value z equals 1.645, beta equals Phi(1.645 minus 0.5) equals Phi(1.145), about 0.874, and the power is only 12.6% — the "effect" of a single observation simply cannot be detected, and one must rely on n to press the standard error down: when n equals 64, the standard error is one eighth of sigma, the standardised effect is magnified to 4.0, and the power leaps to close to 1.

真實案例：早期可穿戴心率裝置驗證常以 n 等於 10 名健康年輕人宣稱「與 ECG 無顯著差異」，
但該設計對 5 bpm 系統偏差的檢定力可能不足 30%，「不顯著」幾乎不提供任何保證；
正確做法是等效性檢定加預先定義的容忍界限，見詳解 10。

Real case: early validation of wearable heart-rate devices often claimed "no significant difference from ECG" with n equal to 10 healthy young people, but that design may have less than 30% power for a systematic bias of 5 bpm, so "non-significant" provides almost no assurance; the correct approach is an equivalence test with a pre-defined tolerance margin, see Detailed Explanation 10.

```mermaid
sequenceDiagram
  participant R as Researcher
  participant D as Data
  participant S as Statistic
  R->>R: State H0 H1 alpha
  R->>D: Collect sample
  D->>S: Compute test statistic
  S-->>R: p value and CI
  R->>R: Decide and interpret clinically
```

## Deep Dive 2 t 檢定三變體與 Welch 校正 Three t Tests and Welch

中英對照：單一樣本 one-sample 比對外部標準值，如血氧儀讀數是否偏離 98%；
獨立兩樣本 independent two-sample 比對兩組不同的人；配對 paired 比對同一人的前後差。
分母標準誤的構造決定一切：獨立設計兩組噪聲相加，配對設計先作差消去個人基線。

Chinese-English comparison: the one-sample test compares against an external standard value, such as whether a pulse oximeter reading deviates from 98%; the independent two-sample test compares two different groups of people; the paired test compares the before-and-after difference for the same person. The construction of the standard error in the denominator determines everything: in an independent design the noise of the two groups adds up, whereas in a paired design taking differences first cancels out the individual baseline.

$$ t = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{s_1^2/n_1 + s_2^2/n_2}}, \quad df \approx \frac{(s_1^2/n_1 + s_2^2/n_2)^2}{(s_1^2/n_1)^2/(n_1-1) + (s_2^2/n_2)^2/(n_2-1)} $$

變量定義：x-bar 為組均值，s 為組標準差，n 為組樣本量；上式為 Welch 1947 版本，
不假設等方差。數值例：藥物 A 均值 129.6、s 3.2、n 10；藥物 B 均值 118.9、s 2.7、n 10。
標準誤等於 sqrt(10.24/10 加 7.29/10) 等於 sqrt(1.753) 約 1.324，
t 等於 10.7 除以 1.324 約 8.08，df 約 17.5，p 小於 0.001。
95% CI 為 10.7 加減 2.11 乘 1.324，即約 7.9 至 13.5 mmHg——區間整段遠離零且遠超臨床門檻。

Variable definitions: x-bar is the group mean, s is the group standard deviation, and n is the group sample size; the formula above is the Welch 1947 version, which does not assume equal variances. Numerical example: drug A has mean 129.6, s 3.2, n 10; drug B has mean 118.9, s 2.7, n 10. The standard error equals sqrt(10.24/10 plus 7.29/10) equals sqrt(1.753), about 1.324, t equals 10.7 divided by 1.324, about 8.08, df is about 17.5, and p is less than 0.001. The 95% CI is 10.7 plus or minus 2.11 times 1.324, that is, about 7.9 to 13.5 mmHg — the whole interval is far from zero and far exceeds the clinical threshold.

```python
import numpy as np
from scipy import stats

drug_a = np.array([125, 130, 128, 135, 132, 127, 131, 129, 133, 126])
drug_b = np.array([118, 122, 115, 120, 117, 119, 121, 116, 123, 118])
# Welch t test is the safe default: equal_var False
t_stat, p_value = stats.ttest_ind(drug_a, drug_b, equal_var=False)
diff = drug_a.mean() - drug_b.mean()
se = np.sqrt(drug_a.var(ddof=1) / len(drug_a) + drug_b.var(ddof=1) / len(drug_b))
print(f"diff={diff:.1f} mmHg, t={t_stat:.2f}, p={p_value:.2e}, SE={se:.2f}")
# Paired example: same patients before and after device fitting
before = np.array([142, 138, 150, 145, 140, 148, 139, 144])
after = np.array([134, 132, 141, 138, 133, 140, 131, 137])
t_paired, p_paired = stats.ttest_rel(before, after)
print(f"paired t={t_paired:.2f}, p={p_paired:.2e}, mean drop={np.mean(before-after):.1f}")
```

真實案例：Gosset 在 Guinness 釀酒廠以小批量麥芽實驗改良品質控制，
樣本量常只有個位數，sigma 未知，z 檢定的常態近似會系統性高估顯著性；
t 分佈正是為「小樣本加未知方差」這個 BME 早期原型實驗的常態而生。

Real case: Gosset improved quality control at the Guinness brewery with small-batch malt experiments; sample sizes were often in single digits and sigma was unknown, so the normal approximation of the z test would systematically overstate significance; the t distribution was born precisely for "small samples plus unknown variance", the normal state of early BME prototype experiments.

## Deep Dive 3 ANOVA 拆帳與事後比較 Variance Decomposition and Post-hoc Tests

中英對照：組間變異 between-group variation 反映處理效應加噪聲，
組內變異 within-group variation 只反映個體噪聲；F 比值是兩者的均方之比。
雙因子 ANOVA two-way ANOVA 再加一個因子與交互作用 interaction：
例如敷料種類乘糖尿病狀態，交互顯著代表敷料效果因人而異，主效應不可單獨解讀。

Chinese-English comparison: between-group variation reflects the treatment effect plus noise, while within-group variation reflects only individual noise; the F ratio is the ratio of the two mean squares. Two-way ANOVA adds another factor and an interaction: for example, dressing type multiplied by diabetes status, where a significant interaction means that the dressing effect differs from person to person and the main effects cannot be interpreted alone.

$$ F = \frac{MS_{between}}{MS_{within}} = \frac{SS_{between}/(k-1)}{SS_{within}/(N-k)}, \quad \eta^2 = \frac{SS_{between}}{SS_{total}} $$

變量定義：k 為組數，N 為總樣本量，SS 為平方和，MS 為均方，eta squared 為效應大小。
數值例：三種鎮痛劑均值 6.28、4.10、5.20，總均值 5.19，每組 n 10。
SS_between 等於 10 乘 [(1.09)平方 加 (負1.09)平方 加 (0.01)平方] 約 23.8，
MS_between 約 11.9；組內方差約 0.16，MS_within 約 0.16，F 約 74，df 為 2 與 27，
p 遠小於 0.001，eta squared 約 0.85。Tukey HSD 再逐對比較並控制整體錯誤率，
三對差異 2.18、1.08、1.10 分均顯著，但後兩者是否達 MCID 仍需臨床判斷。

Variable definitions: k is the number of groups, N is the total sample size, SS is the sum of squares, MS is the mean square, and eta squared is the effect size. Numerical example: the three analgesics have means 6.28, 4.10, and 5.20, the grand mean is 5.19, and each group has n 10. SS_between equals 10 times [(1.09) squared plus (negative 1.09) squared plus (0.01) squared], about 23.8, and MS_between is about 11.9; the within-group variance is about 0.16, MS_within is about 0.16, F is about 74, the df are 2 and 27, p is far less than 0.001, and eta squared is about 0.85. Tukey HSD then compares each pair while controlling the overall error rate; the three pairwise differences of 2.18, 1.08, and 1.10 points are all significant, but whether the latter two reach the MCID still requires clinical judgement.

```python
import pandas as pd
import statsmodels.api as sm
from statsmodels.formula.api import ols
from statsmodels.stats.multicomp import pairwise_tukeyhsd

pain = pd.DataFrame({
    "drug": ["A"] * 10 + ["B"] * 10 + ["C"] * 10,
    "score": [6.2, 5.8, 7.1, 6.5, 5.9, 6.3, 6.8, 5.7, 6.1, 6.4,
              4.2, 3.9, 4.5, 4.1, 3.8, 4.3, 4.0, 3.7, 4.4, 4.1,
              5.1, 5.3, 4.9, 5.5, 5.2, 4.8, 5.4, 5.0, 5.6, 5.2],
})
model = ols("score ~ C(drug)", data=pain).fit()
print(sm.stats.anova_lm(model, typ=2))
print(pairwise_tukeyhsd(pain["score"], pain["drug"]))
```

真實案例：多中心器械試驗常以中心 center 為因子做雙因子分析；
若某中心療效方向相反，交互作用會暴露培訓或校準問題，
這是單因子分析把所有數據混在一起時看不見的品質訊號。

Real case: multicentre device trials often use centre as a factor in a two-way analysis; if the treatment effect at one centre runs in the opposite direction, the interaction will expose training or calibration problems, a quality signal invisible when a one-way analysis mixes all the data together.

```mermaid
stateDiagram-v2
  [*] --> CheckAssumptions
  CheckAssumptions --> OneWayANOVA: normal and equal variance
  CheckAssumptions --> WelchANOVA: unequal variance
  CheckAssumptions --> KruskalWallis: skewed or ordinal
  OneWayANOVA --> PostHoc: F significant
  WelchANOVA --> GamesHowell: F significant
  KruskalWallis --> DunnTest: H significant
  PostHoc --> Report
  GamesHowell --> Report
  DunnTest --> Report
  Report --> [*]
```

## Deep Dive 4 非參數檢定與秩的邏輯 Rank Based Inference

中英對照：Mann-Whitney U 對應獨立 t，Wilcoxon signed-rank 對應配對 t，
Kruskal-Wallis 對應單因子 ANOVA，Friedman 對應重複測量 ANOVA。
選檢定先看設計（獨立或配對、組數），再看分佈形狀與量表類型。

Chinese-English comparison: Mann-Whitney U corresponds to the independent t test, Wilcoxon signed-rank corresponds to the paired t test, Kruskal-Wallis corresponds to one-way ANOVA, and Friedman corresponds to repeated-measures ANOVA. To choose a test, look first at the design (independent or paired, and the number of groups), then at the shape of the distribution and the type of scale.

$$ U_1 = R_1 - \frac{n_1(n_1+1)}{2}, \quad H = \frac{12}{N(N+1)} \sum_i \frac{R_i^2}{n_i} - 3(N+1) $$

變量定義：R 為秩和，n 為組樣本量，N 為總樣本量；U 取兩組中較小者與臨界值比較，
H 在 H0 下近似 df 等於 k 減 1 的卡方分佈。數值例：組一秩和 R1 等於 15、n1 等於 5，
U1 等於 15 減 15 等於 0，代表組一所有值都小於組二，完全分離，
雙側 p 約 0.008。Kruskal-Wallis 例中三組秩和相差懸殊時 H 可達 20 以上，
df 2 的卡方臨界值 5.99，輕易顯著，其後以 Dunn 檢定加 Bonferroni 校正定位組別。

Variable definitions: R is the rank sum, n is the group sample size, and N is the total sample size; U takes the smaller of the two groups and compares it with the critical value, and H under H0 approximately follows a chi-square distribution with df equal to k minus 1. Numerical example: group one has rank sum R1 equal to 15 and n1 equal to 5, so U1 equals 15 minus 15 equals 0, meaning that all values in group one are smaller than those in group two, complete separation, with a two-sided p of about 0.008. In a Kruskal-Wallis example, when the rank sums of three groups differ enormously, H can reach above 20, while the chi-square critical value with df 2 is 5.99, so it is easily significant, after which the Dunn test with Bonferroni correction is used to locate the groups.

```python
import numpy as np
from scipy import stats

group1 = np.array([12, 15, 18, 14, 16])
group2 = np.array([20, 22, 25, 23, 21])
u_stat, p_u = stats.mannwhitneyu(group1, group2, alternative="two-sided")
print(f"Mann-Whitney U={u_stat:.0f}, p={p_u:.4f}")

before = np.array([100, 95, 102, 98, 101, 97, 99, 103])
after = np.array([90, 88, 92, 89, 91, 87, 90, 93])
w_stat, p_w = stats.wilcoxon(before, after)
print(f"Wilcoxon W={w_stat:.0f}, p={p_w:.4f}")

# Kruskal-Wallis for three skewed biomarker groups
rng = np.random.default_rng(42)
g = [rng.exponential(2, 30), rng.exponential(3, 30), rng.exponential(2.5, 30)]
h_stat, p_h = stats.kruskal(*g)
print(f"Kruskal-Wallis H={h_stat:.2f}, p={p_h:.4f}")
```

真實案例：疼痛、生活品質等病人報告結果 patient-reported outcomes 是順序量表，
均值 4.37 分沒有臨床對應物；秩檢定配合中位數與四分位距報告，
是監管文件接受的標準做法。注意秩檢定不自動檢定中位數：
兩組形狀差異很大時，顯著可能來自離散程度而非位置。

Real case: patient-reported outcomes such as pain and quality of life are ordinal scales, and a mean of 4.37 points has no clinical counterpart; reporting rank tests together with the median and interquartile range is the standard practice accepted in regulatory documents. Note that a rank test does not automatically test the median: when the shapes of the two groups differ greatly, significance may come from dispersion rather than location.

## Deep Dive 5 檢定力、效應大小與樣本量 Power Effect Size Sample Size

中英對照：檢定力分析 power analysis 是在收數據前做的設計計算，
與收數據後用觀察效應反算的 post-hoc power 完全不同，後者只是 p 值的變裝。
輸入端四個量：alpha、目標檢定力、最小值得偵測的效應、預期標準差；
輸出端是每組 n，再按預期脫落率 dropout 上調。

Chinese-English comparison: power analysis is a design calculation done before collecting data, completely different from post-hoc power back-calculated from the observed effect after collecting data, the latter being merely the p-value in disguise. The four input quantities are alpha, the target power, the smallest effect worth detecting, and the expected standard deviation; the output is the n per group, then adjusted upward for the expected dropout rate.

$$ n = \frac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2}{d^2}, \quad d = \frac{\mu_1 - \mu_2}{\sigma_{pooled}} $$

變量定義：z 為標準常態分位數，雙側 alpha 0.05 時 z 等於 1.96；
檢定力 0.80 時 z 等於 0.84；d 為 Cohen 標準化效應。
數值例：降壓差異 5 mmHg、sigma 10 mmHg，d 等於 0.5，
n 等於 2 乘 (1.96 加 0.84) 平方除以 0.25，等於 2 乘 7.84 除以 0.25，約 62.7，
向上取整並以 t 分佈微調後每組 64 人；考慮 15% 脫落，招募 64 除以 0.85 約 76 人每組。
若 sigma 實際是 12 而非 10，d 降至 0.417，n 升至約 91 人——標準差估計誤差的代價是平方級的。

Variable definitions: z is a standard normal quantile; for two-sided alpha 0.05, z equals 1.96; for power 0.80, z equals 0.84; d is the Cohen standardised effect. Numerical example: a blood-pressure-lowering difference of 5 mmHg with sigma 10 mmHg gives d equal to 0.5, and n equals 2 times (1.96 plus 0.84) squared divided by 0.25, equal to 2 times 7.84 divided by 0.25, about 62.7, which rounds up and, after slight adjustment with the t distribution, gives 64 people per group; allowing for 15% dropout, recruit 64 divided by 0.85, about 76 people per group. If sigma is actually 12 rather than 10, d falls to 0.417 and n rises to about 91 people — the cost of error in estimating the standard deviation is quadratic.

```python
from statsmodels.stats.power import TTestIndPower

analysis = TTestIndPower()
for d in [0.2, 0.5, 0.8]:
    n = analysis.solve_power(effect_size=d, alpha=0.05, power=0.80, ratio=1)
    print(f"d={d}: n per group = {n:.1f}")
# Sensitivity: what power does a fixed budget of 40 per group buy at d=0.5?
print("power at n=40, d=0.5:", round(analysis.power(0.5, 40, 0.05), 3))
```

真實案例：FDA 與歐盟 MDR 對臨床評估要求樣本量理據寫入臨床研究計劃 CIP，
效應假設須引文獻或先導數據；把 d 寫成 0.8 只為令 n 變小，
審查時會被要求敏感度分析 sensitivity analysis，展示 d 等於 0.5 時檢定力跌至多少。

Real case: the FDA and the EU MDR require the sample-size rationale for clinical evaluation to be written into the clinical investigation plan, CIP, and the effect assumption must cite literature or pilot data; writing d as 0.8 merely to make n smaller will, on review, prompt a demand for a sensitivity analysis showing how far the power falls when d equals 0.5.

```mermaid
classDiagram
  class StudyDesign {
    alpha
    power
    effectSize
    sampleSize
  }
  class TTest {
    independent
    paired
    welch
  }
  class ANOVA {
    oneWay
    twoWay
    postHoc
  }
  class NonParametric {
    mannWhitney
    wilcoxon
    kruskalWallis
  }
  StudyDesign --> TTest
  StudyDesign --> ANOVA
  StudyDesign --> NonParametric
```

## 詳解 1 p 值不是 H0 為真的機率

p 值定義為 P(數據至少同樣極端 given H0)，是數據的機率；「H0 為真的機率」
是 P(H0 given 數據)，條件與事件對調，兩者之間隔著貝葉斯定理與先驗機率 prior。
數值例：某新生物標誌物篩檢研究中，先驗上只有 10% 候選標誌物真有效，
檢定力 80%、alpha 5%。陽性結果中真陽性比例等於 0.10 乘 0.80 除以
(0.10 乘 0.80 加 0.90 乘 0.05)，等於 0.08 除以 0.125，等於 64%。
即 p 小於 0.05 的「發現」仍有 36% 機會是假陽性——這正是探索性組學研究複製率低的數學原因。
所以 p 等於 0.03 不等於「97% 機率效應為真」，缺的是先驗與檢定力兩項資訊。

The p-value is defined as P(data at least as extreme given H0), a probability about the data; "the probability that H0 is true" is P(H0 given data), with the condition and the event swapped, and between the two lie Bayes' theorem and the prior probability. Numerical example: in a screening study of a new biomarker, a priori only 10% of candidate biomarkers are truly effective, with power 80% and alpha 5%. The proportion of true positives among positive results equals 0.10 times 0.80 divided by (0.10 times 0.80 plus 0.90 times 0.05), equal to 0.08 divided by 0.125, equal to 64%. That is, a "discovery" with p less than 0.05 still has a 36% chance of being a false positive — this is precisely the mathematical reason for the low replication rate of exploratory omics research. So p equal to 0.03 does not equal "a 97% probability that the effect is true"; what is missing is the two pieces of information, the prior and the power.

## 詳解 2 多重比較與校正方法的取捨

20 次獨立檢定至少一次假陽性機率等於 1 減 0.95 的 20 次方，約 64.2%；
100 次時約 99.4%，「總有一項顯著」幾乎必然。Bonferroni 把 alpha 除以比較次數 m，
控制整體錯誤率 family-wise error rate，簡單但保守，m 大時檢定力損失嚴重。
Benjamini 1995 與 Hochberg 提出的 FDR 方法控制「顯著結果中假陽性的期望比例」，
例如 q 等於 0.05 表示宣稱顯著的清單中平均至多 5% 是假的，適合基因表達、
影像體素等探索場景。確證性試驗的主要終點用 Bonferroni 或階層檢定，
探索性次要分析用 FDR 並明示，兩者不可混用來挑最好看的結果。

The probability of at least one false positive in 20 independent tests equals 1 minus 0.95 to the power of 20, about 64.2%; with 100 tests it is about 99.4%, so "something is bound to be significant" is almost inevitable. Bonferroni divides alpha by the number of comparisons m, controlling the family-wise error rate; it is simple but conservative, and when m is large the loss of power is severe. The FDR method proposed by Benjamini 1995 and Hochberg controls "the expected proportion of false positives among significant results"; for example, q equal to 0.05 means that on average at most 5% of the list declared significant is false, suitable for exploratory settings such as gene expression and imaging voxels. The primary endpoint of a confirmatory trial uses Bonferroni or hierarchical testing, exploratory secondary analyses use FDR and state so explicitly, and the two must not be mixed to pick the best-looking result.

## 詳解 3 配對與獨立的選擇及相關的定量作用

判斷標準是數據結構而非偏好：同一受試者兩個測量、或刻意配對的兩名受試者，用配對；
兩組互不相干的人，用獨立。誤用獨立檢定分析配對數據會把個人基線差異當噪聲，
檢定力大跌；誤用配對檢定分析獨立數據則是虛構配對，結果無效。
配對差的方差等於 sigma1 平方加 sigma2 平方減 2 r sigma1 sigma2。
兩組 sigma 均為 10、r 等於 0.7 時，差的標準差等於 sqrt(100 加 100 減 140) 等於 sqrt 60 約 7.75，
而獨立設計差的標準差為 sqrt 200 約 14.14，配對令噪聲近乎減半，
同等檢定力所需人數約減至四分之一。r 接近零或為負時配對無益且損失自由度，
例如左右手臂血壓 r 約 0.8 極適合配對，兩台儀器在不同病人身上的讀數則不然。

The criterion is the structure of the data, not preference: two measurements on the same participant, or two deliberately matched participants, call for a paired test; two unrelated groups of people call for an independent test. Mistakenly analysing paired data with an independent test treats individual baseline differences as noise and power plummets; mistakenly analysing independent data with a paired test fabricates pairings and the result is invalid. The variance of the paired difference equals sigma1 squared plus sigma2 squared minus 2 r sigma1 sigma2. When both sigmas are 10 and r equals 0.7, the standard deviation of the difference equals sqrt(100 plus 100 minus 140) equals sqrt 60, about 7.75, whereas the standard deviation of the difference in an independent design is sqrt 200, about 14.14, so pairing nearly halves the noise and the number of people needed for the same power falls to about one quarter. When r is close to zero or negative, pairing brings no benefit and loses degrees of freedom; for example, blood pressure in the left and right arms, with r about 0.8, is extremely suitable for pairing, whereas readings from two instruments on different patients are not.

## 詳解 4 ANOVA 假設檢查與替代方案

三大假設：一、獨立性 independence，由隨機化與設計保證，統計檢定救不回來，
同一病人多次測量當獨立樣本是偽重複 pseudoreplication；二、殘差常態性 normality，
以 Shapiro-Wilk 檢定或 Q-Q 圖檢查，注意檢定的是殘差而非原始數據，
n 大時中央極限定理令均值近似常態，ANOVA 對輕微非常態穩健；
三、方差同質性 homogeneity of variance，以 Levene 檢定檢查。
違反處置：方差不等用 Welch ANOVA 加 Games-Howell 事後檢定；
嚴重偏態或順序量表用 Kruskal-Wallis 加 Dunn 檢定；可轉換數據先試對數轉換。
範例數據三組各 n 5 時 Shapiro-Wilk 檢定力極低，「不顯著」不等於證明常態，
應同時看圖形與數據生成機制，如住院日數天生右偏，不必等檢定告訴你。

The three major assumptions are: first, independence, guaranteed by randomisation and design and not recoverable by statistical testing, where treating multiple measurements on the same patient as independent samples is pseudoreplication; second, normality of the residuals, checked with the Shapiro-Wilk test or a Q-Q plot, noting that what is tested is the residuals rather than the raw data, and that when n is large the central limit theorem makes the mean approximately normal, so ANOVA is robust to mild non-normality; third, homogeneity of variance, checked with Levene's test. Remedies for violations: for unequal variances use Welch ANOVA with the Games-Howell post-hoc test; for severe skewness or ordinal scales use Kruskal-Wallis with the Dunn test; for transformable data try a log transformation first. When the example data have n 5 in each of three groups, the Shapiro-Wilk test has extremely low power, and "non-significant" does not prove normality; one should also look at the plots and the data-generating mechanism, as length of stay is naturally right-skewed and there is no need to wait for a test to tell you.

## 詳解 5 效應大小三兄弟的分工

Cohen d 量度兩組均值差的標準化幅度，0.2、0.5、0.8 為小中大慣例；
r 量度關聯強度，r 平方是解釋變異比例，r 等於 0.3 即解釋 9%；
eta squared 量度 ANOVA 中組別解釋的總變異比例，0.01、0.06、0.14 為慣例門檻。
三者可互換：d 等於 0.5 在等組 n 時約對應 r 等於 0.24。
大樣本陷阱數值例：n 每組 10000、降壓差異 0.5 mmHg、sigma 10，
標準誤約 0.141，t 約 3.54，p 約 0.0004 極顯著，但 d 等於 0.05，
臨床上無人會為半個 mmHg 換藥。反之 n 每組 8、差異 8 mmHg、d 等於 0.8 的研究
可能 p 等於 0.07 不顯著，卻值得擴大樣本追蹤。顯著性回答「有沒有」，
效應大小加 CI 回答「有多大、多確定」，後者才是工程與臨床決策的輸入。

Cohen d measures the standardised magnitude of the difference between two group means, with 0.2, 0.5, and 0.8 as the small, medium, and large conventions; r measures the strength of association, r squared is the proportion of variance explained, and r equal to 0.3 means 9% explained; eta squared measures the proportion of total variance in ANOVA explained by group membership, with 0.01, 0.06, and 0.14 as conventional thresholds. The three are interconvertible: d equal to 0.5 with equal group n corresponds approximately to r equal to 0.24. Numerical example of the large-sample trap: with n 10000 per group, a blood-pressure-lowering difference of 0.5 mmHg, and sigma 10, the standard error is about 0.141, t is about 3.54, and p is about 0.0004, extremely significant, but d equals 0.05 and clinically nobody would change medication for half a mmHg. Conversely, a study with n 8 per group, a difference of 8 mmHg, and d equal to 0.8 may have p equal to 0.07, non-significant, yet be worth following up with a larger sample. Significance answers "whether there is an effect", while effect size plus the CI answers "how large and how certain", and the latter is the input to engineering and clinical decisions.

## 詳解 6 錯誤率膨脹與三種事後校正

膨脹來源是機率的補集運算：每次檢定 5% 假陽性，m 次全不犯錯的機率是 0.95 的 m 次方，
隨 m 指數衰減。Tukey HSD 專為 ANOVA 後所有成對比較設計，用學生化全距分佈
一次控制整體錯誤率，比較次數多時比 Bonferroni 有力；Bonferroni 通用於任何檢定組合、
包括不同終點，代價保守；Scheffe 保護所有可能對比 contrast，包括事後想到的複雜組合，
最保守，只在需要任意對比時值得。選擇原則：計劃內的成對比較用 Tukey，
少量預先指定比較用 Bonferroni 或 Holm，探索性大量比較用 FDR，
並在方法章節事前寫明，避免看完 p 值再挑校正方法。

The source of the inflation is the complement operation in probability: each test has a 5% false-positive rate, and the probability that m tests all make no error is 0.95 to the power of m, decaying exponentially with m. Tukey HSD is designed specifically for all pairwise comparisons after ANOVA, using the studentised range distribution to control the overall error rate in one go, and is more powerful than Bonferroni when there are many comparisons; Bonferroni applies generally to any combination of tests, including different endpoints, at the cost of being conservative; Scheffe protects all possible contrasts, including complex combinations thought of after the fact, is the most conservative, and is only worthwhile when arbitrary contrasts are needed. Selection principles: use Tukey for planned pairwise comparisons, Bonferroni or Holm for a small number of pre-specified comparisons, and FDR for large numbers of exploratory comparisons, and state this in advance in the methods section, avoiding choosing the correction method after seeing the p-values.

## 詳解 7 效應大小估計與先導研究陷阱

四個來源按可信度排序：同類研究的統合分析 meta-analysis、已發表文獻的效應與標準差、
臨床專家定義的最小重要差異 MCID、先導研究 pilot。先導陷阱在於小樣本效應估計極不穩，
且只有「看起來有希望」的先導結果會被推進正式試驗，觀察效應系統性高估，
稱為贏家詛咒 winners curse。數值例：先導 n 每組 12 得到 d 等於 0.9，
據此算正式試驗每組只需 20 人；若真實 d 是 0.5，該設計檢定力只有約 34%。
穩健做法：以 MCID 而非先導觀察值定效應、用先導數據主要估計標準差與脫落率、
並做敏感度表列出 d 等於 0.3、0.5、0.8 三種情境的 n，讓資助方看見風險。

The four sources ranked by credibility are: a meta-analysis of similar studies, the effects and standard deviations in published literature, the minimal important difference MCID defined by clinical experts, and a pilot study. The pilot trap is that effect estimates from small samples are extremely unstable, and only pilot results that "look promising" are advanced to a formal trial, so the observed effect is systematically overestimated, known as the winner's curse. Numerical example: a pilot with n 12 per group yields d equal to 0.9, on which basis the formal trial would need only 20 people per group; if the true d is 0.5, that design has power of only about 34%. The robust approach is to set the effect using the MCID rather than the pilot observed value, to use pilot data mainly to estimate the standard deviation and dropout rate, and to present a sensitivity table listing n for the three scenarios d equal to 0.3, 0.5, and 0.8, so that the funder can see the risk.

## 詳解 8 配對方差縮減的完整計算

配對差標準差公式 sigma_d 等於 sqrt(sigma1 平方加 sigma2 平方減 2 r sigma1 sigma2)，
sigma 相等時簡化為 sigma 乘 sqrt(2 乘 (1 減 r))。與獨立設計相比，
標準誤縮減因子為 sqrt(1 減 r)：r 等於 0.3 時因子 0.84，噪聲減 16%；
r 等於 0.5 時因子 0.71，減 29%；r 等於 0.7 時因子 0.55，減 45%；
r 等於 0.9 時因子 0.32，減 68%。由於 n 與標準誤平方成正比，
r 等於 0.7 時所需樣本量約為獨立設計的 30%。代價是自由度減半與脫落風險：
配對中一人退出損失一整對。ECG 演算法比較是典型配對場景——同一批心電圖
分別跑新舊演算法，病人差異完全消去，r 往往高於 0.8。

The formula for the standard deviation of the paired difference, sigma_d, equals sqrt(sigma1 squared plus sigma2 squared minus 2 r sigma1 sigma2), which simplifies when the sigmas are equal to sigma times sqrt(2 times (1 minus r)). Compared with an independent design, the standard-error reduction factor is sqrt(1 minus r): when r equals 0.3 the factor is 0.84, reducing noise by 16%; when r equals 0.5 the factor is 0.71, a reduction of 29%; when r equals 0.7 the factor is 0.55, a reduction of 45%; and when r equals 0.9 the factor is 0.32, a reduction of 68%. Because n is proportional to the square of the standard error, when r equals 0.7 the required sample size is about 30% of that of an independent design. The costs are halved degrees of freedom and dropout risk: if one person in a pair withdraws, a whole pair is lost. Comparing ECG algorithms is a typical paired scenario — the same set of electrocardiograms is run through the old and new algorithms, patient differences cancel out completely, and r is often higher than 0.8.

## 詳解 9 APA 格式報告的五個元素

合格報告包含：描述統計（各組 M 與 SD 或中位數與 IQR）、檢定統計量連自由度、
精確 p 值、效應大小、以及差異的信賴區間。t 檢定範例：
藥物 B 組收縮壓顯著低於藥物 A 組，A 組 M 等於 129.6、SD 等於 3.2，
B 組 M 等於 118.9、SD 等於 2.7，Welch t(17.5) 等於 8.08，p 小於 .001，
差異 10.7 mmHg，95% CI 7.9 至 13.5，d 等於 3.6。
ANOVA 範例：單因子 ANOVA 顯示鎮痛劑種類對疼痛分數有顯著效應，
F(2, 27) 約 74，p 小於 .001，eta squared 約 .85；
Tukey HSD 顯示 B 組低於 A 組 2.18 分、B 組低於 C 組 1.10 分，均顯著。
注意 APA 寫法 p 值省略前導零、統計符號斜體、精確 p 優先於星號。

A qualified report contains: descriptive statistics (M and SD for each group, or the median and IQR), the test statistic with its degrees of freedom, the exact p-value, the effect size, and the confidence interval for the difference. t test example: systolic blood pressure in drug group B was significantly lower than in drug group A, with group A M equal to 129.6 and SD equal to 3.2, group B M equal to 118.9 and SD equal to 2.7, Welch t(17.5) equal to 8.08, p less than .001, a difference of 10.7 mmHg, 95% CI 7.9 to 13.5, and d equal to 3.6. ANOVA example: a one-way ANOVA showed that analgesic type had a significant effect on pain scores, F(2, 27) about 74, p less than .001, eta squared about .85; Tukey HSD showed that group B was 2.18 points lower than group A and 1.10 points lower than group C, both significant. Note the APA conventions: p-values omit the leading zero, statistical symbols are italicised, and exact p-values are preferred over asterisks.

## 詳解 10 優效性、非劣效性與等效性

優效性 superiority：H0 為新療法不優於對照，差異小於或等於零；H1 為差異大於零，
標準雙側檢定即屬此類。非劣效性 non-inferiority：H0 為新療法比對照差至少 delta，
H1 為差異大於負 delta；delta 是事前定義、可接受的最大損失界限 margin。
等效性 equivalence：H0 為差異絕對值大於或等於 delta，H1 為差異落在正負 delta 之內，
以兩個單尾檢定 TOST 實施。醫療器械常用非劣效性的原因是新器械的賣點常是
更便宜、更微創或更易用，療效只需「不差於」現有標準超過界限即可接受；
例如新一代傷口敷料以癒合時間非劣效界限 2 天設計試驗。
關鍵紀律：delta 必須事前由臨床理據定下，事後放寬界限等於移動球門，
且非劣效性分析同時看意向治療與符合方案兩個族群，因為依從性差會把差異沖淡、
反而有利於非劣效結論。

Superiority: H0 is that the new therapy is not superior to the control, the difference being less than or equal to zero; H1 is that the difference is greater than zero, and the standard two-sided test belongs to this category. Non-inferiority: H0 is that the new therapy is worse than the control by at least delta, and H1 is that the difference is greater than negative delta; delta is a pre-defined margin, the maximum acceptable loss. Equivalence: H0 is that the absolute value of the difference is greater than or equal to delta, and H1 is that the difference lies within plus or minus delta, implemented with two one-sided tests, TOST. The reason medical devices often use non-inferiority is that the selling point of a new device is often that it is cheaper, less invasive, or easier to use, so its efficacy need only be "not worse than" the existing standard by more than the margin to be acceptable; for example, a new generation of wound dressing might design a trial with a non-inferiority margin of 2 days for healing time. The key discipline is that delta must be set in advance on clinical grounds, widening the margin afterwards is moving the goalposts, and a non-inferiority analysis examines both the intention-to-treat and per-protocol populations, because poor adherence dilutes the difference and thereby favours a non-inferiority conclusion.

## 本週總結與自測清單 Summary Checklist

| 概念 | 關鍵公式或規則 | BME 應用 |
|---|---|---|
| 假設檢定 | alpha、beta、power 三角 | 臨床試驗設計與監管申報 |
| t 檢定 | 差異除以標準誤，Welch 為預設 | 兩組器械或藥物比較 |
| ANOVA | F 等於組間均方除以組內均方 | 多組劑量、裝置型號比較 |
| 非參數檢定 | 秩和、U、H 統計量 | 偏態、順序量表、住院日數 |
| 檢定力分析 | n 與 d 平方成反比 | 預算、招募與倫理審查 |

自測時逐項確認：能否不看筆記寫出三種 t 檢定的分母、解釋 p 值條件方向、
算出 20 次檢定的假陽性機率、為三組鎮痛劑選對檢定加事後方法、
以及用 d 等於 0.5 反推每組 64 人的來源。五項全過，才算真正掌握本週，
而非只認得公式的形狀。下一週的迴歸分析 regression 將把本週的「組別差異」
推廣為「連續變量關係」，ANOVA 其實是迴歸的特例——帶著這個伏筆進入 Week 11。

When self-testing, confirm item by item: whether you can write out the denominators of the three t tests without looking at the notes, explain the direction of conditioning in the p-value, calculate the false-positive probability for 20 tests, choose the correct test plus post-hoc method for the three analgesics, and work backwards from d equal to 0.5 to the source of 64 people per group. Only when all five are passed have you truly mastered this week, rather than merely recognising the shape of the formulas. Next week's regression analysis will generalise this week's "group differences" into "relationships between continuous variables", and ANOVA is in fact a special case of regression — carry this foreshadowing into Week 11.

**Maintainer**: BME Bootcamp Agent | **Week 10** | **BMED3603: Biostatistics**
