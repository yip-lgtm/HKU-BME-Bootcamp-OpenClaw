# BMED3603 Week 10 — Biostatistics: Hypothesis Testing & ANOVA 假設檢定與變異數分析

> **Course 課程**: BMED3603 Biostatistics for Biomedical Engineers, HKU SBME
> **Course**: BMED3603 Biostatistics for Biomedical Engineers, HKU SBME.
> **Week 週次**: 10 — Hypothesis Testing, t-Tests, ANOVA, Non-Parametric Methods, Power Analysis
> **Week**: 10 — Hypothesis Testing, t-Tests, ANOVA, Non-Parametric Methods, Power Analysis.
> **File purpose 本文件用途**: Annotated reading guide 註解式閱讀指南。先讀核心論文與經典章節，再用心智模型、深度問題與計算詳解檢查自己是否真正理解，而非只背公式。
> **File purpose**: Annotated reading guide. First read the core papers and classic chapters, then use the mental models, deep questions and worked calculations to check whether you truly understand, rather than merely memorising formulas.

本週要回答的工程問題很具體：一種新降血壓藥、一個血糖儀、一種傷口敷料或一台呼吸機，量到的差異究竟是真效應，還是抽樣噪聲？生物醫學工程師不能只說「平均值不同」，還要量化不確定性、錯誤率、效應大小與研究設計需要多少樣本。假設檢定 hypothesis testing 提供決策語言，信賴區間 confidence interval 提供估計語言，效應量 effect size 提供臨床意義語言，檢力分析 power analysis 則在收數據之前先問研究是否有能力偵測值得偵測的差異。

The engineering question to be answered this week is very concrete: for a new antihypertensive drug, a glucose meter, a wound dressing or a ventilator, is the measured difference a real effect or sampling noise? A biomedical engineer cannot merely say "the means differ"; they must also quantify uncertainty, error rates, effect size, and how large a sample the study design needs. Hypothesis testing provides the language of decision, the confidence interval provides the language of estimation, effect size provides the language of clinical meaning, and power analysis asks, before data are collected, whether the study is capable of detecting a difference worth detecting.

閱讀順序建議如下：先讀 Student 1908 理解小樣本為何不能假裝知道母體標準差；再讀 Neyman 1933 與 Pearson 1933 的決策框架；接著 Fisher 1925 的變異數分析思想；然後 Cohen 1988 與 Cohen 1992 把效應量和檢力變成設計工具；最後 Wasserstein 2016 提醒 p 值最容易被誤讀的地方。Wilcoxon 1945、Mann 1947、Kruskal 1952 則補上秩方法 rank-based methods，讓偏斜的生物標誌物與順序量表也有合適工具。

The suggested reading order is as follows: first read Student (1908) to understand why small samples cannot pretend to know the population standard deviation; then read the decision framework of Neyman (1933) and Pearson (1933); next, Fisher's (1925) idea of analysis of variance; then Cohen (1988) and Cohen (1992), who turned effect size and power into design tools; and finally Wasserstein (2016), who warns about where p-values are most easily misread. Wilcoxon (1945), Mann (1947) and Kruskal (1952) add rank-based methods, giving skewed biomarkers and ordinal scales suitable tools as well.

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| null hypothesis | 虛無假設 | 記為 H0，通常表示無差異或無效應 |
| alternative hypothesis | 對立假設 | 記為 H1，表示研究想偵測的差異方向或存在 |
| Type I error | 第一類錯誤 | H0 為真卻拒絕，機率上限為 alpha |
| Type II error | 第二類錯誤 | H1 為真卻未拒絕，機率為 beta |
| statistical power | 統計檢力 | 1 減 beta，真有效應時偵測到的機率 |
| p-value | p 值 | 在 H0 下得到至少同樣極端結果的機率 |
| confidence interval | 信賴區間 | 與檢定對偶的參數相容範圍 |
| effect size | 效應量 | 差異大小的標準化或原始單位量度 |
| pooled standard deviation | 合併標準差 | 假設兩組變異數相同時合併估計 |
| degrees of freedom | 自由度 | 可自由變化的獨立資訊量 |
| analysis of variance | 變異數分析 | 把總變異拆成組間與組內，簡稱 ANOVA |
| post-hoc comparison | 事後比較 | ANOVA 整體顯著後找哪幾組不同 |
| family-wise error rate | 全族錯誤率 | 多重檢定中至少一次假陽性的機率 |
| false discovery rate | 錯誤發現率 | 被宣稱發現中假發現的期望比例 |
| non-parametric test | 非參數檢定 | 不依賴常態等強分佈假設，常用秩 |
| minimally clinically important difference | 最小臨床重要差異 | 值得改變臨床決策的最小差異，簡稱 MCID |

## 註解式閱讀地圖 Annotated Reading Map

### 閱讀 1：Student 1908，小樣本的誠實
Student 是 William Gosset 的筆名。重點不是背 t 分佈密度，而是理解：用樣本標準差 s 代替未知母體標準差 sigma 後，分母本身也隨機，尾部因此比常態厚。樣本只有 10 名病人時，臨界值明顯大於 1.96；若仍用 z 檢定，會系統性低估不確定性。讀時問自己：自由度為何是 n 減 1？答案是估計平均值用掉一個自由度，殘差和必須為零。

Student was the pen name of William Gosset. The key point is not memorising the density of the t distribution, but understanding this: after the sample standard deviation s replaces the unknown population standard deviation sigma, the denominator itself is also random, so the tails are therefore heavier than those of the normal distribution. When the sample contains only 10 patients, the critical value is clearly larger than 1.96; if a z test is still used, uncertainty will be systematically underestimated. While reading, ask yourself: why are the degrees of freedom n minus 1? The answer is that estimating the mean uses up one degree of freedom, and the residuals must sum to zero.

### 閱讀 2：Neyman 1933 與 Pearson 1933，錯誤率的決策框架
這篇經典把檢定看成長期決策程序：先固定可接受的假陽性率 alpha，再在該約束下盡量降低假陰性率 beta。似然比檢定 likelihood ratio test 在簡單假設下是最有檢力的。臨床試驗的預先指定 alpha、主要終點與分析計劃，正是這個框架的制度化版本。注意 alpha 是程序的長期錯誤率，不是「本次結論有 5% 機會錯」。

This classic treats testing as a long-run decision procedure: first fix the acceptable false-positive rate alpha, then, under that constraint, reduce the false-negative rate beta as far as possible. The likelihood ratio test is the most powerful under simple hypotheses. The pre-specified alpha, primary endpoint and analysis plan of a clinical trial are precisely the institutionalised version of this framework. Note that alpha is the long-run error rate of the procedure, not "there is a 5% chance that this particular conclusion is wrong".

### 閱讀 3：Fisher 1925，變異數拆解
Fisher 1925 把實驗設計與變異數分析連結起來。三組治療不要做三次 t 檢定再挑最小 p 值；應先問組間變異是否大到不能用組內噪聲解釋。F 統計量是兩個變異數估計的比值。讀時把每個平方和 sum of squares 對應到自由度，檢查 MS 等於 SS 除以 df，而不是把 F 誤解成平均值比。

Fisher (1925) linked experimental design with analysis of variance. For three treatment groups, do not run three t tests and then pick the smallest p-value; first ask whether the between-group variation is too large to be explained by within-group noise. The F statistic is the ratio of two variance estimates. While reading, match each sum of squares to its degrees of freedom and check that MS equals SS divided by df, rather than misunderstanding F as a ratio of means.

### 閱讀 4：Cohen 1988 與 Cohen 1992，效應量與檢力
Cohen 1988 給出 d 等於 0.2、0.5、0.8 的小中大慣例；Cohen 1992 把 alpha、效應量、樣本量、檢力四者關係寫成規劃工具。這些門檻只是溝通慣例，不是臨床真理：收縮壓降 2 mmHg 在大規模預防上可能重要，某罕見病生物標誌物 d 等於 0.8 也可能不改變治療。讀時務必把標準化效應換回原始單位。

Cohen (1988) gave the small, medium and large conventions of d equal to 0.2, 0.5 and 0.8; Cohen (1992) wrote the relationship among alpha, effect size, sample size and power as a planning tool. These thresholds are only communication conventions, not clinical truths: a 2 mmHg fall in systolic blood pressure may be important in large-scale prevention, while a biomarker with d equal to 0.8 in some rare disease may still not change treatment. While reading, always convert the standardised effect back into the original units.

### 閱讀 5：Wasserstein 2016，p 值聲明
美國統計協會聲明列出常見誤解：p 值不是 H0 為真的機率，不是效應大小，也不是重現機率。工程報告應同時給原始差異、信賴區間、效應量、樣本量與假設檢查。只寫 p 小於 0.05，讀者無法判斷差異是否值得做成產品或改變臨床流程。

The American Statistical Association statement lists common misconceptions: a p-value is not the probability that H0 is true, is not the effect size, and is not the probability of replication. An engineering report should give the raw difference, confidence interval, effect size, sample size and assumption checks at the same time. If it only writes p less than 0.05, the reader cannot judge whether the difference is worth turning into a product or changing a clinical workflow.

### 閱讀 6：Wilcoxon 1945、Mann 1947、Kruskal 1952，秩方法
當疼痛分數是 0 至 10 順序量表，或 CRP、病毒載量嚴重右偏時，平均值可能被少數極端值支配。秩方法先排序再比較，犧牲少量常態下效率，換取穩健性。Mann-Whitney 檢定最自然的解釋是隨機抽一人來自 A 組、一人來自 B 組時誰較大的機率，而不必然是中位數差；只有在分佈形狀相近的位移模型下才可簡化為中位數比較。

When a pain score is an ordinal scale from 0 to 10, or when CRP and viral load are severely right-skewed, the mean may be dominated by a few extreme values. Rank methods first rank the data and then compare, sacrificing a small amount of efficiency under normality in exchange for robustness. The most natural interpretation of the Mann-Whitney test is the probability of who is larger when one person is drawn at random from group A and one from group B; it is not necessarily a difference in medians. Only under a shift model in which the distribution shapes are similar can it be simplified to a comparison of medians.

```mermaid
mindmap
  root((Week 10 Biostatistics))
    Decision
      Alpha
      Beta
      Power
    Estimation
      Confidence interval
      Effect size
    Tests
      t test
      ANOVA
      Rank tests
    Design
      Sample size
      Multiplicity
      Pre-registration
```

## 5 個核心心智模型

### 模型 1：Neyman-Pearson 錯誤率決策模型
- **學者與年份**：Neyman 1933；Pearson 1933。

  **Scholars and years**: Neyman (1933); Pearson (1933).
- **機制 mechanism**：預先固定 alpha，在 H0 下控制拒絕機率；在指定的 H1 效應下，beta 是漏檢機率，檢力等於 1 減 beta。檢定是程序，不是事後感覺。

  **Mechanism**: alpha is fixed in advance, controlling the probability of rejection under H0; under the specified H1 effect, beta is the probability of missing the effect, and power equals 1 minus beta. A test is a procedure, not an after-the-fact feeling.
- **BME 應用**：新型連續血糖監測儀與參考方法比較時，假陽性可能讓偏差過大的產品上市，假陰性則延誤好產品。監管決策需要預先寫明主要終點與 alpha。

  **BME application**: when a new continuous glucose monitor is compared with a reference method, a false positive could let a product with excessive bias reach the market, while a false negative would delay a good product. Regulatory decisions need the primary endpoint and alpha written down in advance.
- **具體數字**：alpha 等於 0.05、檢力等於 0.80 時，長期而言 H0 為真每 100 次約 5 次假陽性；若真效應等於設計效應，每 100 次約 20 次漏檢。這兩個百分比描述不同世界，不能相加成 25% 錯誤。

  **Concrete numbers**: when alpha equals 0.05 and power equals 0.80, in the long run there are about 5 false positives per 100 occasions when H0 is true; if the true effect equals the design effect, there are about 20 misses per 100 occasions. These two percentages describe different worlds and cannot be added together into a 25% error rate.

$$ \alpha=P(\text{reject }H_0\mid H_0\text{ true}),\qquad \beta=P(\text{fail to reject }H_0\mid H_1\text{ true}),\qquad \text{Power}=1-\beta $$

變量定義：alpha 是第一類錯誤率，beta 是第二類錯誤率。數值例：若 beta 等於 0.20，檢力等於 0.80；若增加樣本令 beta 降至 0.10，檢力升至 0.90。

Variable definitions: alpha is the Type I error rate and beta is the Type II error rate. Numerical example: if beta equals 0.20, power equals 0.80; if increasing the sample lowers beta to 0.10, power rises to 0.90.

### 模型 2：Student t 小樣本不確定性模型
- **學者與年份**：Student 1908。

  **Scholar and year**: Student (1908).
- **機制 mechanism**：母體標準差未知，用 s 估計；標準化平均值服從自由度 nu 等於 n 減 1 的 t 分佈。nu 越小尾部越厚，臨界值越大；nu 趨向無限時趨近標準常態。

  **Mechanism**: the population standard deviation is unknown and is estimated by s; the standardised mean follows a t distribution with nu equal to n minus 1 degrees of freedom. The smaller nu is, the heavier the tails and the larger the critical value; as nu tends to infinity, it approaches the standard normal.
- **BME 應用**：首批 12 名受試者測試可穿戴心率演算法，平均誤差與 s 都不穩定，必須用 t 臨界值而非 1.96。

  **BME application**: when the first 12 participants test a wearable heart-rate algorithm, both the mean error and s are unstable, so the t critical value must be used rather than 1.96.
- **具體數字**：雙側 alpha 等於 0.05 時，df 等於 5 的臨界值約 2.571，df 等於 24 約 2.064，df 等於 120 約 1.980，常態極限是 1.960。

  **Concrete numbers**: for a two-sided alpha equal to 0.05, the critical value is about 2.571 when df equals 5, about 2.064 when df equals 24, and about 1.980 when df equals 120; the normal limit is 1.960.

$$ t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}},\qquad \nu=n-1 $$

變量定義：x bar 是樣本平均，mu0 是 H0 指定平均，s 是樣本標準差，n 是樣本量。數值例：平均血糖 106.2、mu0 等於 100、s 等於 8.5、n 等於 25，標準誤等於 1.7，t 等於 6.2 除以 1.7 等於 3.65。

Variable definitions: x bar is the sample mean, mu0 is the mean specified by H0, s is the sample standard deviation, and n is the sample size. Numerical example: mean glucose 106.2, mu0 equal to 100, s equal to 8.5 and n equal to 25, so the standard error equals 1.7 and t equals 6.2 divided by 1.7, which equals 3.65.

### 模型 3：Fisher 變異數拆解模型
- **學者與年份**：Fisher 1925。

  **Scholar and year**: Fisher (1925).
- **機制 mechanism**：ANOVA 把總平方和拆成組間平方和與組內平方和；各自除以自由度得均方，F 是組間均方除以組內均方。H0 下兩者估計同一噪聲變異數，F 接近 1；組平均真有差異時分子膨脹。

  **Mechanism**: ANOVA splits the total sum of squares into the between-group sum of squares and the within-group sum of squares; dividing each by its degrees of freedom gives the mean squares, and F is the between-group mean square divided by the within-group mean square. Under H0 both estimate the same noise variance, so F is close to 1; when the group means truly differ, the numerator is inflated.
- **BME 應用**：比較三種敷料的傷口癒合時間，或四種感測器塗層的靈敏度，先做整體 F 檢定，再做受控的事後比較。

  **BME application**: when comparing the wound-healing times of three dressings, or the sensitivities of four sensor coatings, first perform the overall F test and then carry out controlled post-hoc comparisons.
- **具體數字**：三組每組 10 人，平均 142、138、134，組內變異數 64。組間 SS 等於 320，組內 SS 等於 1728，F 等於 160 除以 64 等於 2.50，df 為 2 與 27，p 約 0.10。

  **Concrete numbers**: three groups of 10 people each, with means 142, 138 and 134 and a within-group variance of 64. The between-group SS equals 320, the within-group SS equals 1728, F equals 160 divided by 64, which equals 2.50, the df are 2 and 27, and p is about 0.10.

$$ F=\frac{MS_{between}}{MS_{within}}=\frac{SS_{between}/(k-1)}{SS_{within}/(N-k)} $$

變量定義：k 是組數，N 是總樣本量，SS 是平方和，MS 是均方。數值例即上例 F 等於 2.50，小於 5% 臨界值約 3.35，因此未拒絕三組平均相等的 H0。

Variable definitions: k is the number of groups, N is the total sample size, SS is the sum of squares and MS is the mean square. The numerical example is the one above, where F equals 2.50, smaller than the 5% critical value of about 3.35, so H0, that the three group means are equal, is not rejected.

### 模型 4：Cohen 效應量透鏡
- **學者與年份**：Cohen 1988。

  **Scholar and year**: Cohen (1988).
- **機制 mechanism**：顯著性受樣本量強烈影響，效應量描述分離程度。兩組標準化差 d 等於平均差除以合併標準差；ANOVA 的 eta squared 是組間 SS 佔總 SS 比例。

  **Mechanism**: significance is strongly affected by sample size, whereas effect size describes the degree of separation. The standardised difference d between two groups equals the mean difference divided by the pooled standard deviation; ANOVA's eta squared is the proportion of the total SS accounted for by the between-group SS.
- **BME 應用**：一萬人試驗中收縮壓只降 1 mmHg 也可 p 小於 0.001，但若標準差 20 mmHg，d 只有 0.05，未必值得藥費與副作用。

  **BME application**: in a trial of ten thousand people, a systolic blood pressure fall of only 1 mmHg can still give p less than 0.001, but if the standard deviation is 20 mmHg, d is only 0.05, which may not be worth the drug cost and side effects.
- **具體數字**：平均差 5 mmHg、合併標準差 10 mmHg 時 d 等於 0.50；平均差 5、標準差 25 時 d 等於 0.20。同一臨床差異在噪聲較大的人群中標準化效應較小。

  **Concrete numbers**: when the mean difference is 5 mmHg and the pooled standard deviation is 10 mmHg, d equals 0.50; when the mean difference is 5 and the standard deviation is 25, d equals 0.20. The same clinical difference has a smaller standardised effect in a noisier population.

$$ d=\frac{\bar{x}_1-\bar{x}_2}{s_p},\qquad s_p=\sqrt{\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}},\qquad \eta^2=\frac{SS_{between}}{SS_{total}} $$

變量定義：s1、s2 是兩組標準差，sp 是合併標準差。數值例：兩組平均差 3.6 mmHg、sp 等於 9.745，d 等於 0.37，屬小至中等。

Variable definitions: s1 and s2 are the standard deviations of the two groups, and sp is the pooled standard deviation. Numerical example: a mean difference between the two groups of 3.6 mmHg and sp equal to 9.745 give d equal to 0.37, which is small to medium.

### 模型 5：檢力四元組設計模型
- **學者與年份**：Cohen 1992。

  **Scholar and year**: Cohen (1992).
- **機制 mechanism**：alpha、效應量、樣本量、檢力四者給定其三可解第四。效應減半，所需樣本約變四倍，因為 n 與效應平方成反比。

  **Mechanism**: of alpha, effect size, sample size and power, given any three the fourth can be solved for. If the effect is halved, the required sample becomes about four times as large, because n is inversely proportional to the square of the effect.
- **BME 應用**：設計降壓藥或復康裝置試驗前，先用 MCID 而非樂觀的先導研究效應定樣本，並為脫落率膨脹招募數。

  **BME application**: before designing a trial of an antihypertensive drug or a rehabilitation device, use the MCID rather than an optimistic pilot-study effect to set the sample size, and inflate the recruitment number for the dropout rate.
- **具體數字**：雙側 alpha 等於 0.05、檢力 0.80、d 等於 0.5 時每組約 64 人；d 等於 0.2 每組約 394 人；d 等於 0.8 每組約 26 人。

  **Concrete numbers**: with a two-sided alpha equal to 0.05, power 0.80 and d equal to 0.5, about 64 people per group are needed; with d equal to 0.2, about 394 people per group; with d equal to 0.8, about 26 people per group.

$$ n_{\text{per group}}\approx \frac{2(z_{1-\alpha/2}+z_{1-\beta})^2}{d^2} $$

變量定義：z 是標準常態分位數，d 是標準化效應。數值例：alpha 等於 0.05 時 z 等於 1.96，檢力 0.80 時 z 等於 0.842，d 等於 0.5，n 約等於 2 乘 2.802 平方除以 0.25 等於 62.8，精確 t 計算約 64。

Variable definitions: z is a standard normal quantile and d is the standardised effect. Numerical example: when alpha equals 0.05, z equals 1.96; when power is 0.80, z equals 0.842; with d equal to 0.5, n is approximately 2 times 2.802 squared divided by 0.25, which equals 62.8, and the exact t calculation gives about 64.

```mermaid
flowchart TD
  A[Define endpoint and MCID] --> B[Set alpha]
  B --> C[Choose target power]
  C --> D[Estimate variance]
  D --> E[Solve sample size]
  E --> F[Inflate for dropout]
  F --> G[Pre-register analysis]
```

## 3 個根本分歧

### 分歧 1：p 值決策對貝葉斯證據
- **頻率派最強論點**：Neyman 1933 框架能預先控制長期假陽性，適合藥物與醫療器械監管這種需要一致門檻的決策；不依賴主觀先驗，審核者可重算。

  **Strongest frequentist argument**: the framework of Neyman (1933) can control the long-run false-positive rate in advance and suits decisions such as drug and medical-device regulation that require a consistent threshold; it does not depend on a subjective prior, and reviewers can recompute it.
- **貝葉斯派最強論點**：臨床者真正想問的是看到數據後治療有效的機率。Lindley 1957 指出 p 約 0.05 在不同先驗與備擇模型下可對應很不同的貝葉斯因子，單一 p 值不等于證據強度。

  **Strongest Bayesian argument**: what clinicians really want to ask is the probability that the treatment is effective after seeing the data. Lindley (1957) pointed out that a p of about 0.05 can correspond to very different Bayes factors under different priors and alternative models, so a single p-value is not equal to the strength of evidence.
- **含意 implication**：主要監管終點可用預先指定的頻率派檢定；報告同時給信賴區間、效應量，必要時加先驗敏感度分析，避免把 p 等於 0.049 與 0.051 當成真理翻轉。

  **Implication**: the primary regulatory endpoint can use a pre-specified frequentist test; the report should also give the confidence interval and effect size, adding a prior sensitivity analysis when necessary, to avoid treating p equal to 0.049 and p equal to 0.051 as a reversal of truth.

### 分歧 2：顯著性檢定對估計優先
- **檢定派最強論點**：上市與否、是否停試驗本質是二元決策，alpha 門檻迫使團隊事前承諾證據標準，減少事後搬龍門。

  **Strongest argument for testing**: whether to market a product and whether to stop a trial are essentially binary decisions, and an alpha threshold forces the team to commit in advance to a standard of evidence, reducing after-the-fact moving of the goalposts.
- **估計派最強論點**：Gardner 1986 與 Cumming 2014 主張信賴區間同時顯示方向、大小與精確度；p 值把連續證據壓成顯著或不顯著，丟失臨床判斷所需資訊。

  **Strongest argument for estimation**: Gardner (1986) and Cumming (2014) argued that a confidence interval shows direction, magnitude and precision at the same time; a p-value compresses continuous evidence into significant or not significant, discarding information needed for clinical judgement.
- **含意 implication**：報告格式應是差異估計加 95% 信賴區間加精確 p 值加效應量。若區間同時包含零與 MCID，結論不是無效，而是證據不足，需要更大樣本。

  **Implication**: the reporting format should be the estimated difference plus a 95% confidence interval plus the exact p-value plus the effect size. If the interval contains both zero and the MCID, the conclusion is not that there is no effect, but that the evidence is insufficient and a larger sample is needed.

### 分歧 3：參數法優先對秩方法優先
- **參數派最強論點**：假設成立時 t 檢定與 ANOVA 檢力最高，平均差也有直接單位；Lehmann 1975 的效率理論支持在近常態數據用參數法。樣本大時中央極限定理也讓平均值抽樣分佈近常態。

  **Strongest parametric argument**: when the assumptions hold, the t test and ANOVA have the highest power, and the mean difference also has direct units; the efficiency theory of Lehmann (1975) supports using parametric methods for near-normal data. With a large sample, the central limit theorem also makes the sampling distribution of the mean approximately normal.
- **秩方法派最強論點**：生物醫學數據常偏斜、有離群值或只是順序量表。Wilcoxon 1945 與 Mann 1947 的秩方法不讓單一極端 CRP 值支配結論，解釋也可對應隨機優越機率。

  **Strongest argument for rank methods**: biomedical data are often skewed, contain outliers, or are only ordinal scales. The rank methods of Wilcoxon (1945) and Mann (1947) do not let a single extreme CRP value dominate the conclusion, and their interpretation can also correspond to the probability of stochastic superiority.
- **含意 implication**：不要只看 Shapiro-Wilk 的 p 值機械選方法；應預先指定主要分析，檢查殘差與影響點，並以另一方法作敏感度分析。若結論翻轉，要查明是離群值、變異數不等還是 estimand 不同。

  **Implication**: do not choose a method mechanically by looking only at the Shapiro-Wilk p-value; pre-specify the primary analysis, examine residuals and influential points, and use another method as a sensitivity analysis. If the conclusion reverses, investigate whether the cause is outliers, unequal variances, or a different estimand.

```mermaid
graph LR
  A[Research question] --> B{Data type}
  B --> C[Continuous near normal]
  B --> D[Ordinal or skewed]
  C --> E[t test or ANOVA]
  D --> F[Rank test]
  E --> G[Effect and interval]
  F --> G
```

## 10 個深度問題

1. alpha 等於 0.05 為何成為慣例？降到 0.005 對假陽性、檢力與樣本量有何定量後果？

   Why did alpha equal to 0.05 become the convention? What quantitative consequences does lowering it to 0.005 have for false positives, power and sample size?
2. 單側與雙側檢定如何分配 alpha？何時單側合理，何時是事後挑方向？

   How do one-sided and two-sided tests allocate alpha? When is a one-sided test reasonable, and when is it choosing the direction after the fact?
3. 何時應改用非參數檢定？Mann-Whitney 究竟檢定中位數還是隨機優越？

   When should one switch to a non-parametric test? Does Mann-Whitney actually test medians or stochastic superiority?
4. 樣本量如何影響檢力？為何效應減半需要約四倍樣本？

   How does sample size affect power? Why does halving the effect require about four times the sample?
5. 統計顯著與臨床顯著有何分別？如何用 MCID 與信賴區間判斷？

   What is the difference between statistical significance and clinical significance? How should the MCID and the confidence interval be used to judge?
6. 一因子 ANOVA 如何計算，假設是甚麼，整體顯著後為何還要事後比較？

   How is a one-way ANOVA calculated, what are its assumptions, and why are post-hoc comparisons still needed after overall significance?
7. 多重比較為何膨脹全族錯誤率？Bonferroni、Holm、Tukey 與 Benjamini-Hochberg 各控制甚麼？

   Why do multiple comparisons inflate the family-wise error rate? What do Bonferroni, Holm, Tukey and Benjamini-Hochberg each control?
8. 95% 信賴區間的正確頻率派解釋是甚麼？它與雙側檢定如何對偶？

   What is the correct frequentist interpretation of a 95% confidence interval? How is it dual to a two-sided test?
9. ANOVA 結果應如何完整報告，才能讓讀者重算效應與判斷臨床意義？

   How should ANOVA results be reported in full so that readers can recompute the effect and judge clinical meaning?
10. 臨床試驗常說的 alpha 等於 0.025 是甚麼意思？它與雙側 0.05、單側 0.025 及多重終點有何關係？

   What does the alpha equal to 0.025 often mentioned in clinical trials mean? How does it relate to a two-sided 0.05, a one-sided 0.025, and multiple endpoints?

```mermaid
sequenceDiagram
  participant Team as Study team
  participant Stat as Statistician
  participant Board as Safety board
  participant Regulator as Regulator
  Team->>Stat: Define endpoint and MCID
  Stat->>Team: Power and sample size
  Team->>Board: Interim safety data
  Board->>Team: Continue or stop
  Team->>Stat: Locked dataset
  Stat->>Regulator: Estimate interval and p value
```

## Deep Dive 1 中央極限定理與 n 大於等於 30 的迷思

中央極限定理 central limit theorem 說的是樣本平均的抽樣分佈趨近常態，不是原始數據變成常態。若觀測獨立同分佈、變異數有限，標準化平均隨 n 增大趨近標準常態。Lindeberg 1922 給出重要條件。工程上常見錯誤是把 n 等於 30 當魔法門檻：均勻分佈平均在 n 約 10 已很近常態，嚴重右偏的住院日或病毒載量在 n 等於 30 仍可偏斜，重尾分佈甚至需要轉換或穩健方法。

The central limit theorem says that the sampling distribution of the sample mean approaches normality, not that the raw data become normal. If the observations are independent and identically distributed with finite variance, the standardised mean approaches the standard normal as n grows. Lindeberg (1922) gave important conditions. A common engineering error is to treat n equal to 30 as a magic threshold: the mean of a uniform distribution is already very close to normal at about n equal to 10, severely right-skewed hospital stays or viral loads can still be skewed at n equal to 30, and heavy-tailed distributions may even require transformation or robust methods.

$$ \frac{\bar{X}_n-\mu}{\sigma/\sqrt{n}}\xrightarrow{d}N(0,1) $$

變量定義：X bar 是 n 個觀測的平均，mu 與 sigma 是母體平均與標準差。數值例：某感測器誤差標準差 12 單位，n 等於 36 時平均標準誤等於 12 除以 6 等於 2；平均誤差偏離真值 4 單位約等於 2 個標準誤。真實案例：血清肌酐與 CRP 常右偏，小樣本比較平均值前可考慮對數轉換，但轉換後估計的是幾何平均比，必須在報告中說清 estimand 已改變。Lumley 2002 提醒 t 檢定的穩健性取決於偏斜、樣本量與單雙側，不能只報一句 n 大於 30。

Variable definitions: X bar is the mean of n observations, and mu and sigma are the population mean and standard deviation. Numerical example: a sensor error has a standard deviation of 12 units; when n equals 36, the standard error of the mean equals 12 divided by 6, which equals 2; a mean error deviating from the true value by 4 units is about 2 standard errors. Real case: serum creatinine and CRP are often right-skewed, and before comparing means in a small sample one may consider a log transformation, but after transformation what is estimated is a ratio of geometric means, and the report must make clear that the estimand has changed. Lumley (2002) reminded readers that the robustness of the t test depends on skewness, sample size and whether the test is one- or two-sided, so one cannot merely report that n is greater than 30.

```mermaid
stateDiagram-v2
  [*] --> InspectData
  InspectData --> CheckSkew
  CheckSkew --> Parametric: Mild skew
  CheckSkew --> Transform: Strong skew
  CheckSkew --> RankTest: Ordinal scale
  Parametric --> Report
  Transform --> Report
  RankTest --> Report
  Report --> [*]
```

## Deep Dive 2 p 值的正確讀法與 Lindley 悖論

p 值是在 H0 與模型假設成立時，得到至少同樣極端檢定統計量的機率。它不是 H0 為真的機率。Wasserstein 2016 的聲明強調 p 值連續、依賴模型，且不量度效應大小。Lindley 1957 指出，固定 p 值時，樣本越大、效應越小，貝葉斯證據可能越不像 p 值表面那麼強，這與先驗如何分散在備擇效應上有關。

A p-value is the probability, when H0 and the model assumptions hold, of obtaining a test statistic at least as extreme as the one observed. It is not the probability that H0 is true. The statement by Wasserstein (2016) emphasises that p-values are continuous, depend on the model, and do not measure effect size. Lindley (1957) pointed out that, for a fixed p-value, the larger the sample and the smaller the effect, the more the Bayesian evidence may fail to be as strong as the p-value superficially suggests; this relates to how the prior is spread over the alternative effects.

$$ P(H_0\mid data)=\frac{P(data\mid H_0)P(H_0)}{P(data)} $$

變量定義：左邊是後驗機率，P data given H0 是似然的一部分，P H0 是先驗。數值例：若先驗勝算為 1 比 1，貝葉斯因子 BF10 等於 3 表示數據把 H1 對 H0 的勝算更新為 3 比 1，後驗 P H1 約 0.75；這不能由 p 等於 0.05 直接推出。真實案例：兩項裝置試驗都 p 等於 0.04，一項 n 等於 40、差異 8 mmHg，另一項 n 等於 4000、差異 0.8 mmHg；前者效應可能重要但不精確，後者精確卻可能臨床微小。只報 p 會把兩者混為一談。

Variable definitions: the left-hand side is the posterior probability, P(data given H0) is part of the likelihood, and P(H0) is the prior. Numerical example: if the prior odds are 1 to 1, a Bayes factor BF10 equal to 3 means the data update the odds of H1 against H0 to 3 to 1, so the posterior P(H1) is about 0.75; this cannot be derived directly from p equal to 0.05. Real case: two device trials both have p equal to 0.04, one with n equal to 40 and a difference of 8 mmHg, the other with n equal to 4000 and a difference of 0.8 mmHg; the former effect may be important but imprecise, while the latter is precise yet may be clinically tiny. Reporting only p conflates the two.

## Deep Dive 3 ANOVA 與迴歸是同一線性模型

一因子 ANOVA 可寫成帶虛擬變量的線性迴歸。k 組需要 k 減 1 個虛擬變量加截距；聯合檢定所有組別係數為零，得到的 F 與 ANOVA 相同。理解這點後，ANCOVA 只是再加入基線血壓、年齡等連續協變量；兩因子 ANOVA 則加入主效應與交互作用。交互作用 interaction 表示一種治療的效果取決於另一因素水平，例如復康裝置對輕症有效、對重症無效。

A one-way ANOVA can be written as a linear regression with dummy variables. k groups require k minus 1 dummy variables plus an intercept; jointly testing that all group coefficients are zero gives the same F as the ANOVA. Once this is understood, ANCOVA merely adds continuous covariates such as baseline blood pressure and age, while a two-way ANOVA adds main effects and an interaction. An interaction means that the effect of one treatment depends on the level of another factor, for example a rehabilitation device being effective for mild cases but ineffective for severe cases.

$$ Y_{ij}=\beta_0+\beta_1X_{1i}+\beta_2X_{2i}+\varepsilon_{ij} $$

變量定義：Y 是第 i 組第 j 人結果，X1 與 X2 是三組模型的虛擬變量，beta 是組平均差，epsilon 是殘差。數值例：對照組平均 146.5，低劑量差負 4.2，高劑量差負 8.3，則三組平均為 146.5、142.3、138.2。真實案例：若基線血壓高者降幅天然較大，ANCOVA 調整基線可減少殘差變異並提高精確度；但協變量應預先指定且在隨機化前量度，不能調整治療後變量而阻斷效應路徑。

Variable definitions: Y is the outcome of person j in group i, X1 and X2 are the dummy variables of the three-group model, beta represents group mean differences, and epsilon is the residual. Numerical example: the control group mean is 146.5, the low-dose difference is minus 4.2 and the high-dose difference is minus 8.3, so the three group means are 146.5, 142.3 and 138.2. Real case: if people with higher baseline blood pressure naturally show larger falls, adjusting for baseline with ANCOVA can reduce residual variation and improve precision; but covariates should be pre-specified and measured before randomisation, and post-treatment variables must not be adjusted for in a way that blocks the effect pathway.

```mermaid
classDiagram
  class LinearModel
  class TTest
  class ANOVA
  class ANCOVA
  class RankTest
  LinearModel <|-- TTest
  LinearModel <|-- ANOVA
  ANOVA <|-- ANCOVA
  class RankTest
  TTest ..> RankTest : robust alternative
  ANOVA ..> RankTest : robust alternative
```

## Deep Dive 4 參數檢定假設的診斷順序

四個假設按重要性通常是獨立性、模型形式、變異數結構、殘差分佈。獨立性 independence 最難靠統計檢定補救：同一病人重複量測、同一病房群聚、同一批次感測器都會令有效樣本量小於名義 n。常態性應看殘差 residuals，而非把不同組原始數據混在一起。Shapiro 1965 的檢定在小樣本檢出力低，在大樣本又會把無關緊要的偏離判為顯著，因此要配合 Q-Q 圖與影響點分析。

The four assumptions, in order of importance, are usually independence, model form, variance structure and the residual distribution. Independence is the hardest to rescue with a statistical test: repeated measurements on the same patient, clustering within the same ward, and sensors from the same batch all make the effective sample size smaller than the nominal n. Normality should be examined in the residuals, not by mixing the raw data from different groups together. The test of Shapiro (1965) has low power in small samples and, in large samples, will judge trivial departures as significant, so it must be combined with Q-Q plots and influential-point analysis.

$$ s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2},\qquad SE_{Welch}=\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}} $$

變量定義：sp squared 是合併變異數，Welch 標準誤不假設兩組變異數相等。數值例：s1 等於 9.1、n1 等於 30、s2 等於 10.4、n2 等於 28，Welch 標準誤等於根號 6.623 等於 2.574。真實案例：Levene 1960 檢定提示變異數不等時，Welch 1947 的 t 檢定通常比先做等變異數檢定再二選一更穩妥；現代實務常直接預設 Welch。ANOVA 變異數不等可用 Welch ANOVA，嚴重偏斜可用 Kruskal 1952 的 H 檢定。

Variable definitions: sp squared is the pooled variance, and the Welch standard error does not assume that the two group variances are equal. Numerical example: s1 equal to 9.1, n1 equal to 30, s2 equal to 10.4 and n2 equal to 28 give a Welch standard error equal to the square root of 6.623, which equals 2.574. Real case: when the test of Levene (1960) suggests unequal variances, the t test of Welch (1947) is usually more robust than first testing equal variances and then choosing one of two options; modern practice often defaults directly to Welch. ANOVA with unequal variances can use Welch ANOVA, and severe skewness can use the H test of Kruskal (1952).

## Deep Dive 5 FDA 式樣本量論證與脫落率

可審核的樣本量論證至少包括主要終點、MCID、alpha、檢力、變異數來源、脫落率與多重性處理。Cohen 1992 的四元組是起點，不是把先導研究觀察效應原封不動代入。先導研究常因選擇與發表偏差高估效應，Button 2013 警告低檢力研究即使顯著，效應估計也常膨脹。較穩健做法是用 MCID 或保守效應，並做敏感度表。

An auditable sample-size justification includes at least the primary endpoint, the MCID, alpha, power, the source of the variance, the dropout rate and the handling of multiplicity. The quartet of Cohen (1992) is a starting point, not a licence to substitute the observed effect from a pilot study unchanged. Pilot studies often overestimate effects because of selection and publication bias, and Button (2013) warned that even when low-power studies are significant, their effect estimates are often inflated. A more robust approach is to use the MCID or a conservative effect and to present a sensitivity table.

$$ n_{\text{per arm}}=\frac{2\sigma^2(z_{1-\alpha/2}+z_{1-\beta})^2}{\Delta^2},\qquad n_{\text{recruit}}=\frac{n_{\text{per arm}}}{1-\text{dropout}} $$

變量定義：Delta 是要偵測的平均差，sigma 是組內標準差，dropout 是脫落比例。數值例：Delta 等於 5 mmHg、sigma 等於 12、雙側 alpha 等於 0.05、檢力 0.80，z 和等於 2.802，n 等於 2 乘 144 乘 7.851 除以 25 等於 90.4，即每組 91 人；脫落 15% 時招募 91 除以 0.85 等於 107.1，即每組 108 人。真實案例：若把 alpha 改為雙側 0.025，z 變 2.241，檢力 0.90 時每組約 143 人，說明監管門檻與檢力要求會實質改變成本與招募期。

Variable definitions: Delta is the mean difference to be detected, sigma is the within-group standard deviation, and dropout is the proportion dropping out. Numerical example: with Delta equal to 5 mmHg, sigma equal to 12, a two-sided alpha equal to 0.05 and power 0.80, the sum of the z values equals 2.802, and n equals 2 times 144 times 7.851 divided by 25, which equals 90.4, that is 91 people per group; with 15% dropout, recruitment is 91 divided by 0.85, which equals 107.1, that is 108 people per group. Real case: if alpha is changed to a two-sided 0.025, z becomes 2.241, and at power 0.90 about 143 people per group are needed, showing that regulatory thresholds and power requirements materially change cost and the recruitment period.

```mermaid
graph TD
  A[MCID] --> E[Sample size]
  B[Alpha] --> E
  C[Power] --> E
  D[Variance] --> E
  E --> F[Dropout inflation]
  F --> G[Recruitment target]
```

## 詳解 1 alpha 慣例與降至 0.005 的代價

Fisher 1925 把約兩個標準差、p 約 0.05 寫成方便界線，Neyman 1933 框架再把 alpha 形式化為長期假陽性率；它不是自然常數。Benjamin 2018 提議把新發現的顯著門檻降至 p 小於 0.005，理由是 0.05 下假陽性與效應膨脹太常見。代價可用檢力公式量化：d 等於 0.5、每組 64 人、雙側 alpha 等於 0.05 時檢力約 0.80。alpha 降至 0.005，臨界 z 由 1.96 升至 2.807；非中心參數約 d 乘根號 n 除以 2 等於 0.5 乘 5.657 等於 2.828，檢力約 Phi 2.828 減 2.807 等於 Phi 0.021 約 0.51，精確 t 計算相近但略有差異。換言之不加樣本，漏檢率由約 20% 升至約 49%。

Fisher (1925) wrote about two standard deviations, p about 0.05, as a convenient boundary, and the framework of Neyman (1933) then formalised alpha as the long-run false-positive rate; it is not a constant of nature. Benjamin (2018) proposed lowering the significance threshold for new discoveries to p less than 0.005, on the grounds that false positives and effect inflation are too common at 0.05. The cost can be quantified with the power formula: with d equal to 0.5, 64 people per group and a two-sided alpha equal to 0.05, power is about 0.80. If alpha is lowered to 0.005, the critical z rises from 1.96 to 2.807; the noncentrality parameter is about d times the square root of n divided by 2, which equals 0.5 times 5.657, which equals 2.828, so power is about Phi(2.828 minus 2.807), which equals Phi(0.021), about 0.51, and the exact t calculation is similar but slightly different. In other words, without adding sample, the miss rate rises from about 20% to about 49%.

若要維持檢力 0.80，樣本比例約為 2.807 加 0.842 的平方除以 1.96 加 0.842 的平方，等於 13.32 除以 7.85 等於 1.70，即每組由 64 增至約 109 人，增幅約 70%，不是小修小補。臨床與器械試驗因此不能只喊更嚴格；要同時預算招募、時間與病人暴露。合理做法是按假陽性成本定 alpha：篩選型先導研究可容忍較高 alpha 作探索，確認性監管試驗則預先鎖定較嚴格門檻並配足樣本。

To maintain power at 0.80, the sample-size ratio is approximately the square of 2.807 plus 0.842 divided by the square of 1.96 plus 0.842, which equals 13.32 divided by 7.85, which equals 1.70, that is, each group grows from 64 to about 109 people, an increase of about 70%, which is no minor adjustment. Clinical and device trials therefore cannot merely call for greater stringency; recruitment, time and patient exposure must be budgeted at the same time. A reasonable approach is to set alpha according to the cost of a false positive: screening-type pilot studies can tolerate a higher alpha for exploration, whereas confirmatory regulatory trials should lock in a stricter threshold in advance and provide an adequate sample.

## 詳解 2 單側與雙側檢定

雙側檢定把 alpha 分到兩尾，H1 是參數不等於 H0；單側檢定把全部 alpha 放一尾，H1 是參數大於或小於某界線。df 等於 20、alpha 等於 0.05 時，雙側臨界絕對值約 2.086，單側上尾臨界值約 1.725。同一 t 等於 1.90，單側 p 約 0.036，雙側 p 約 0.072；差別來自事前承諾只關心一個方向，而不是數據變強。

A two-sided test splits alpha between the two tails, with H1 stating that the parameter is not equal to H0; a one-sided test puts all of alpha in one tail, with H1 stating that the parameter is greater than or less than some boundary. With df equal to 20 and alpha equal to 0.05, the two-sided critical absolute value is about 2.086, while the one-sided upper-tail critical value is about 1.725. For the same t equal to 1.90, the one-sided p is about 0.036 and the two-sided p is about 0.072; the difference comes from committing in advance to caring about only one direction, not from the data becoming stronger.

單側合理情境包括非劣效 non-inferiority 檢定：新裝置只需證明不比舊裝置差超過預設界值，方向與界值都在收數據前寫明。若看到結果偏向一邊才改單側，等於偷偷把 alpha 近乎加倍。優效性試驗即使預期降壓，也通常用雙側 0.05 或等價的單側 0.025，因為升壓傷害同樣重要。報告必須寫明方向、界值與預先指定來源。

Reasonable one-sided settings include non-inferiority testing: a new device need only prove that it is not worse than the old device by more than a pre-set margin, with both the direction and the margin written down before data are collected. If one switches to a one-sided test only after seeing that the result leans to one side, that is equivalent to secretly almost doubling alpha. Even when a blood-pressure fall is expected, superiority trials usually use a two-sided 0.05 or the equivalent one-sided 0.025, because harm from a rise in blood pressure matters just as much. The report must state the direction, the margin and the source of the pre-specification.

## 詳解 3 非參數檢定的選擇與解釋

先看數據類型與 estimand，再看分佈。疼痛 0 至 10 分、腫瘤分級、心衰竭 NYHA 分級是順序數據，平均差未必有臨床單位；CRP、病毒載量、住院日常右偏且有離群值。對應關係是：獨立兩組用 Mann-Whitney，配對用 Wilcoxon signed-rank，三組以上獨立用 Kruskal-Wallis，區組重複用 Friedman。Wilcoxon 1945、Mann 1947、Kruskal 1952 是三個源頭。

Look first at the data type and the estimand, and only then at the distribution. Pain scores from 0 to 10, tumour grades and NYHA heart-failure classes are ordinal data, for which a mean difference may not have clinical units; CRP, viral load and hospital stay are often right-skewed with outliers. The correspondences are: Mann-Whitney for two independent groups, Wilcoxon signed-rank for paired data, Kruskal-Wallis for three or more independent groups, and Friedman for blocked repeated measures. Wilcoxon (1945), Mann (1947) and Kruskal (1952) are the three sources.

Mann-Whitney 的 U 可換成隨機優越機率。例：A 組疼痛 4、5、6、3、7、5，B 組 6、7、8、9、7。合併排序後 A 秩和 23.5，U_A 等於 30 加 21 減 23.5 等於 27.5，另一 U 等於 2.5。較小 U 等於 2.5，n1 等於 6、n2 等於 5 時單側 0.05 臨界約 5，故拒絕相等分佈。rank-biserial r 等於 1 減 2U 除以 n1n2 等於 1 減 5 除以 30 等於 0.83，表示隨機配對中 B 高於 A 的傾向很強。常態成立時 Mann-Whitney 相對 t 的漸近效率約 0.955，損失小；重尾時反而可更有檢力。

The U of Mann-Whitney can be converted into a probability of stochastic superiority. Example: group A pain scores are 4, 5, 6, 3, 7, 5, and group B scores are 6, 7, 8, 9, 7. After combined ranking, the rank sum for A is 23.5, U_A equals 30 plus 21 minus 23.5, which equals 27.5, and the other U equals 2.5. The smaller U equals 2.5; with n1 equal to 6 and n2 equal to 5, the one-sided 0.05 critical value is about 5, so equality of distributions is rejected. The rank-biserial r equals 1 minus 2U divided by n1n2, which equals 1 minus 5 divided by 30, which equals 0.83, indicating a very strong tendency for B to exceed A in random pairing. When normality holds, the asymptotic efficiency of Mann-Whitney relative to t is about 0.955, a small loss; with heavy tails it can instead be more powerful.

## 詳解 4 樣本量、效應與檢力的非線性關係

檢力不是隨 n 線性增加，而是隨根號 n 推進。雙側 alpha 等於 0.05 時，d 等於 0.2、0.5、0.8 達到檢力 0.80 的每組樣本約 394、64、26。驗算比例：0.5 除以 0.2 等於 2.5，平方等於 6.25，64 乘 6.25 等於 400，接近 394；小差異來自 t 分佈精確計算。效應減半需要四倍樣本，是設計預算最重要的一條尺度律。

Power does not increase linearly with n, but advances with the square root of n. With a two-sided alpha equal to 0.05, the per-group sample sizes needed for d equal to 0.2, 0.5 and 0.8 to reach power 0.80 are about 394, 64 and 26. Checking the ratio: 0.5 divided by 0.2 equals 2.5, whose square equals 6.25, and 64 times 6.25 equals 400, close to 394; the small difference comes from the exact t-distribution calculation. That halving the effect requires four times the sample is the most important scaling law in design budgeting.

以血壓為例，sigma 等於 12 mmHg、Delta 等於 5，d 等於 0.417。雙側 alpha 等於 0.05、檢力 0.90 時 z 和等於 1.96 加 1.282 等於 3.242，每組 n 等於 2 乘 144 乘 10.51 除以 25 等於 121.1，即 122 人。若 Delta 改為 2.5，n 變約 484 人。所謂最低樣本沒有脫離效應的答案；先定 MCID，再談 n。脫落率 15% 時 122 除以 0.85 等於 143.5，招募每組 144 人。

Taking blood pressure as an example, sigma equals 12 mmHg and Delta equals 5, so d equals 0.417. With a two-sided alpha equal to 0.05 and power 0.90, the sum of the z values equals 1.96 plus 1.282, which equals 3.242, and the per-group n equals 2 times 144 times 10.51 divided by 25, which equals 121.1, that is 122 people. If Delta is changed to 2.5, n becomes about 484 people. There is no answer to a so-called minimum sample size that is detached from the effect; set the MCID first, then talk about n. With a dropout rate of 15%, 122 divided by 0.85 equals 143.5, so 144 people per group should be recruited.

## 詳解 5 統計顯著不等於臨床顯著

統計顯著問差異是否與零相容，臨床顯著問差異是否大到改變決策。設一萬人試驗收縮壓差 1 mmHg、標準差 20、每組 5000 人，標準誤等於 20 乘根號 2 除以 5000 等於 0.4，z 等於 2.5，p 約 0.012；若差 1.6 mmHg，z 等於 4，p 小於 0.001。但 d 分別只有 0.05 與 0.08，遠低於常見 MCID 5 mmHg。

Statistical significance asks whether the difference is compatible with zero, while clinical significance asks whether the difference is large enough to change a decision. Suppose a trial of ten thousand people finds a systolic blood pressure difference of 1 mmHg, a standard deviation of 20 and 5000 people per group; the standard error equals 20 times the square root of 2 divided by 5000, which equals 0.4, z equals 2.5 and p is about 0.012; if the difference is 1.6 mmHg, z equals 4 and p is less than 0.001. But d is only 0.05 and 0.08 respectively, far below a common MCID of 5 mmHg.

判斷時把 95% 信賴區間與 MCID 同時畫在數線上：區間完全高於 MCID 才支持臨床重要；區間跨零又跨 MCID 表示證據不足；區間窄且完全低於 MCID，即使 p 很小，也支持效應太小。Cohen 1988 的 0.2、0.5、0.8 只是粗略語言，不能代替疾病專屬 MCID、成本、副作用與病人偏好。報告應給原始單位差異、區間、d 與絕對風險等可決策量。

When judging, plot the 95% confidence interval and the MCID on the same number line: only if the interval lies entirely above the MCID does it support clinical importance; an interval crossing both zero and the MCID indicates insufficient evidence; and a narrow interval lying entirely below the MCID, even with a very small p, supports the conclusion that the effect is too small. The 0.2, 0.5 and 0.8 of Cohen (1988) are only rough language and cannot replace a disease-specific MCID, cost, side effects and patient preference. The report should give the difference in original units, the interval, d, and decision-ready quantities such as absolute risk.

## 詳解 6 一因子 ANOVA 完整計算與假設

三組每組 10 人，平均 142、138、134，總平均 138，組內變異數估計 64。組間 SS 等於 10 乘 16 加 0 加 16 等於 320；組內 SS 等於 df 27 乘 64 等於 1728；總 SS 等於 2048。MS between 等於 320 除以 2 等於 160，MS within 等於 1728 除以 27 等於 64，F 等於 2.50，df 為 2 與 27，p 約 0.10，eta squared 等於 320 除以 2048 等於 0.156。結論是未拒絕三平均相等，但效應比例不小，可能檢力不足，不能宣稱三療法等效。

Three groups of 10 people each have means 142, 138 and 134, a grand mean of 138 and an estimated within-group variance of 64. The between-group SS equals 10 times 16 plus 0 plus 16, which equals 320; the within-group SS equals df 27 times 64, which equals 1728; the total SS equals 2048. MS between equals 320 divided by 2, which equals 160; MS within equals 1728 divided by 27, which equals 64; F equals 2.50 with df 2 and 27, p is about 0.10, and eta squared equals 320 divided by 2048, which equals 0.156. The conclusion is that equality of the three means is not rejected, but the proportion of effect is not small and power may be insufficient, so the three therapies cannot be declared equivalent.

假設包括觀測獨立、殘差近常態、組間變異數相近、結果為連續量。整體 F 只說至少一組不同，不說哪一組；事後比較可用 Tukey 1949 的 HSD 控制所有成對比較的全族錯誤率。若變異數不等用 Welch ANOVA 加 Games-Howell；若嚴重偏斜用 Kruskal-Wallis。Kruskal 例：三組 CRP 秩和 23.5、62.5、34，N 等於 15，H 等於 12 除以 240 乘 1122.9 減 48 等於 8.145，df 等於 2，p 約 0.017。

The assumptions include independent observations, approximately normal residuals, similar variances across groups, and a continuous outcome. The overall F only says that at least one group differs, not which one; post-hoc comparisons can use the HSD of Tukey (1949) to control the family-wise error rate over all pairwise comparisons. If variances are unequal, use Welch ANOVA with Games-Howell; if skewness is severe, use Kruskal-Wallis. Kruskal example: the CRP rank sums of three groups are 23.5, 62.5 and 34, with N equal to 15; H equals 12 divided by 240 times 1122.9 minus 48, which equals 8.145, with df equal to 2 and p about 0.017.

## 詳解 7 多重比較與錯誤率控制

做 m 個獨立檢定、每個 alpha 等於 0.05，全族錯誤率等於 1 減 0.95 的 m 次方。m 等於 20 時等於 1 減 0.358 等於 0.642，即純噪聲下也有 64% 機會至少一個假陽性，期望假陽性數等於 1。Bonferroni 把每檢定 alpha 設為 0.05 除以 20 等於 0.0025，簡單但保守。Holm 1979 逐步放寬，控制 FWER 且檢力較高。Tukey 1949 專為 ANOVA 所有成對比較設計，利用學生化全距分佈。

If m independent tests are performed, each with alpha equal to 0.05, the family-wise error rate equals 1 minus 0.95 to the power m. When m equals 20, this equals 1 minus 0.358, which equals 0.642, that is, even under pure noise there is a 64% chance of at least one false positive, and the expected number of false positives equals 1. Bonferroni sets the per-test alpha to 0.05 divided by 20, which equals 0.0025, which is simple but conservative. Holm (1979) relaxes the thresholds stepwise, controlling the FWER with higher power. Tukey (1949) was designed specifically for all pairwise comparisons in ANOVA, using the studentised range distribution.

Benjamini 1995 的 FDR 控制的是被拒絕假設中假發現的期望比例，適合基因組學、影像體素、感測器特徵篩選等大量探索。例：m 等於 10、q 等於 0.05，排序後第 i 個 p 值門檻是 i 除以 10 乘 0.05；第 1 名需 p 小於等於 0.005，第 5 名需 p 小於等於 0.025。選 FWER 還是 FDR 取決於錯誤成本：確認性主要終點偏 FWER，探索性篩選偏 FDR，但探索結果仍需獨立驗證。

The FDR of Benjamini (1995) controls the expected proportion of false discoveries among the rejected hypotheses, and suits large-scale exploration such as genomics, imaging voxels and sensor-feature screening. Example: with m equal to 10 and q equal to 0.05, the threshold for the i-th ranked p-value is i divided by 10 times 0.05; the first must have p less than or equal to 0.005, and the fifth must have p less than or equal to 0.025. Choosing FWER or FDR depends on the cost of error: confirmatory primary endpoints favour FWER, exploratory screening favours FDR, but exploratory results still require independent validation.

## 詳解 8 信賴區間的解釋與檢定對偶

95% 信賴區間的頻率派解釋是程序性質：若用同一方法在無數重複樣本構區間，約 95% 區間覆蓋真參數。已算出的單一區間要麼包含真值要麼不包含，不能在不引入先驗下說真值有 95% 機率落在其中。貝葉斯可信區間 credible interval 才作後驗機率陳述，且依賴先驗與模型。

The frequentist interpretation of a 95% confidence interval is a property of the procedure: if the same method is used to construct intervals in countless repeated samples, about 95% of the intervals cover the true parameter. A single interval already computed either contains the true value or does not; without introducing a prior, one cannot say that the true value has a 95% probability of lying inside it. Only a Bayesian credible interval makes a posterior probability statement, and it depends on the prior and the model.

對偶關係：雙側 alpha 等於 0.05 檢定拒絕 theta0，當且僅當 theta0 不在 95% 信賴區間內。例：血壓差 5.2 mmHg，95% 區間 1.1 至 9.3，零不在區間內，故 p 小於 0.05，實際約 0.022。區間寬度 8.2 顯示精確度有限；下限 1.1 可能低於 MCID，上限 9.3 又很可觀，所以結論應是有效應證據，但大小仍不確定。若區間為負 1 至 11，p 大於 0.05 卻不能說無效，因為重要效益仍相容。

The duality relationship is this: a two-sided test at alpha equal to 0.05 rejects theta0 if and only if theta0 is not inside the 95% confidence interval. Example: a blood pressure difference of 5.2 mmHg with a 95% interval from 1.1 to 9.3 does not contain zero, so p is less than 0.05, in fact about 0.022. The interval width of 8.2 shows limited precision; the lower limit of 1.1 may be below the MCID while the upper limit of 9.3 is quite substantial, so the conclusion should be that there is evidence of an effect but its size remains uncertain. If the interval were from minus 1 to 11, p would be greater than 0.05 yet one could not say there is no effect, because an important benefit would still be compatible with the data.

## 詳解 9 ANOVA 與 t 檢定的完整報告

完整報告至少包括設計、每組 n、平均、標準差、檢定名稱、統計量、自由度、精確 p 值、效應量與信賴區間、假設檢查、事後比較與多重性控制。範例寫法：三治療臂收縮壓一因子 ANOVA 顯示組別效應 F 2,87 等於 5.34，p 等於 0.006，eta squared 等於 0.11。高劑量組平均 138.2、標準差 9.1，低於安慰劑 146.5、標準差 8.7，Tukey 校正 p 等於 0.004；高劑量與低劑量 142.3、標準差 10.2 差異 p 等於 0.18。此寫法讓讀者看到方向、大小與不確定性。

A complete report includes at least the design, the n, mean and standard deviation of each group, the name of the test, the statistic, the degrees of freedom, the exact p-value, the effect size and confidence interval, assumption checks, post-hoc comparisons and multiplicity control. Example wording: a one-way ANOVA of systolic blood pressure across three treatment arms showed a group effect of F(2,87) equal to 5.34, p equal to 0.006 and eta squared equal to 0.11. The high-dose group mean was 138.2 with a standard deviation of 9.1, lower than placebo at 146.5 with a standard deviation of 8.7, with a Tukey-adjusted p equal to 0.004; the difference between the high-dose group and the low-dose group at 142.3 with a standard deviation of 10.2 had p equal to 0.18. This wording lets readers see the direction, magnitude and uncertainty.

配對例子：10 名病人降壓差平均 5.6 mmHg，差值標準差 1.838，標準誤 0.581，t9 等於 9.64，p 小於 0.001，95% 區間 4.29 至 6.91，配對 d 等於 3.05。Wilcoxon 符號秩中正秩和 53、負秩和 0，近似 Z 約 2.61，r 約 0.83。兩法同向，但配對 d 用差值標準差，不能與獨立組 d 直接混比。臨床試驗另需預註冊、隨機化、盲法與缺失數據處理，格式可參考 CONSORT 原則。

Paired example: 10 patients had a mean blood-pressure fall difference of 5.6 mmHg, a standard deviation of the differences of 1.838 and a standard error of 0.581, giving t9 equal to 9.64, p less than 0.001, a 95% interval from 4.29 to 6.91 and a paired d equal to 3.05. In the Wilcoxon signed-rank test, the positive rank sum was 53 and the negative rank sum was 0, with an approximate Z of about 2.61 and r of about 0.83. The two methods point in the same direction, but the paired d uses the standard deviation of the differences and cannot be directly mixed or compared with an independent-groups d. Clinical trials additionally require pre-registration, randomisation, blinding and handling of missing data, for which the format can follow the CONSORT principles.

## 詳解 10 alpha 等於 0.025 的正確理解

常見說法有兩種，必須分清。第一，優效性試驗常用單側 alpha 等於 0.025，它與雙側 alpha 等於 0.05 等價，因為雙側把 0.05 分成兩尾各 0.025；這不是額外把門檻減半。第二，若有多個主要終點或多個劑量比較，研究者可能把總 alpha 拆分，例如兩個比較各用 Bonferroni alpha 等於 0.025，令全族錯誤率不超過 0.05。兩者數字相同，理由不同，報告必須說明。

There are two common usages, and they must be distinguished. First, superiority trials commonly use a one-sided alpha equal to 0.025, which is equivalent to a two-sided alpha equal to 0.05, because the two-sided version splits 0.05 into two tails of 0.025 each; this is not an extra halving of the threshold. Second, if there are multiple primary endpoints or multiple dose comparisons, researchers may split the total alpha, for example using a Bonferroni alpha equal to 0.025 for each of two comparisons, so that the family-wise error rate does not exceed 0.05. The two numbers are the same but the reasons differ, and the report must explain which applies.

數值例：血壓差 Delta 等於 5、sigma 等於 12、檢力 0.90。若雙側 alpha 等於 0.05，每組約 122 人；若雙側 alpha 改為 0.025，z 由 1.96 變 2.241，n 等於 2 乘 144 乘 3.523 平方除以 25 等於 142.9，即 143 人。階層檢定 hierarchical testing 可在主要終點通過後才以完整 alpha 檢次要終點，前提是順序事前鎖定；不能在看到 p 值後重排順序。非劣效試驗則用單側 0.025 對應雙側 95% 信賴區間下限是否高於負界值。

Numerical example: a blood pressure difference Delta equal to 5, sigma equal to 12 and power 0.90. With a two-sided alpha equal to 0.05, about 122 people per group are needed; if the two-sided alpha is changed to 0.025, z changes from 1.96 to 2.241, and n equals 2 times 144 times 3.523 squared divided by 25, which equals 142.9, that is 143 people. Hierarchical testing can test a secondary endpoint at the full alpha only after the primary endpoint has passed, provided the order is locked in advance; the order cannot be rearranged after seeing the p-values. A non-inferiority trial instead uses a one-sided 0.025, corresponding to whether the lower limit of the two-sided 95% confidence interval is above the negative margin.

## 自我檢查清單與延伸閱讀方向

- 能否不用公式背誦，解釋 alpha、beta、p 值、信賴區間各自條件在哪個世界？

  Can you explain, without reciting formulas, in which world alpha, beta, the p-value and the confidence interval are each conditioned?
- 能否由平均、標準差、n 手算單樣本、獨立樣本、配對 t 與一因子 ANOVA？

  Can you calculate by hand, from means, standard deviations and n, a one-sample, independent-samples and paired t test and a one-way ANOVA?
- 能否把 d、eta squared 換回 mmHg、mg/dL、秒等原始單位並對照 MCID？

  Can you convert d and eta squared back into original units such as mmHg, mg/dL and seconds, and compare them with the MCID?
- 能否為偏斜、順序、變異數不等與多重比較各選一種方法並說明控制的錯誤率？

  Can you choose one method each for skewness, ordinal data, unequal variances and multiple comparisons, and state which error rate it controls?
- 能否在收數據前寫出終點、alpha、檢力、效應、變異數、脫落率與主要分析？

  Can you write down, before collecting data, the endpoint, alpha, power, effect, variance, dropout rate and primary analysis?

延伸閱讀按問題選：決策框架讀 Neyman 1933；小樣本讀 Student 1908；實驗設計讀 Fisher 1925；效應與檢力讀 Cohen 1988 與 Cohen 1992；p 值誤讀讀 Wasserstein 2016；秩方法讀 Wilcoxon 1945、Mann 1947、Kruskal 1952；多重性讀 Benjamini 1995。讀每篇時記錄三件事：作者要解決的決策問題、方法依賴的假設、一個可用本週血壓或血糖數字重算的例子。這樣閱讀才會變成可遷移的工程判斷。

Choose further reading by question: for the decision framework read Neyman (1933); for small samples read Student (1908); for experimental design read Fisher (1925); for effect and power read Cohen (1988) and Cohen (1992); for misreading p-values read Wasserstein (2016); for rank methods read Wilcoxon (1945), Mann (1947) and Kruskal (1952); and for multiplicity read Benjamini (1995). For each paper, record three things: the decision problem the author wanted to solve, the assumptions the method depends on, and one example that can be recomputed with this week's blood-pressure or glucose numbers. Only then does reading become transferable engineering judgement.

## 附錄：本週數值速查表

| 情境 | 關鍵數字 | 判讀 |
|---|---|---|
| 單樣本血糖 | t24 等於 3.65，p 約 0.0013 | 拒絕平均等於 100 |
| 兩藥血壓 | t56 等於 1.42，p 約 0.16 | 未拒絕，不等於等效 |
| Welch 校正 | df 約 53，t 等於 1.40 | 結論不變，區間略寬 |
| 配對降壓 | t9 等於 9.64，差 5.6 mmHg | 效應大且區間不含零 |
| 三組 ANOVA | F 2,27 等於 2.50，p 約 0.10 | 整體證據不足 |
| Mann-Whitney | U 等於 2.5，r 等於 0.83 | 疼痛分佈明顯分離 |
| Kruskal-Wallis | H 等於 8.145，p 約 0.017 | 三組 CRP 有差異 |
| 檢力設計 | d 等於 0.5 每組約 64 人 | 檢力約 0.80 |
| 嚴格 alpha | 0.005 需約 1.7 倍樣本 | 維持同一檢力 |
| 多重檢定 | 20 次 FWER 約 0.64 | 必須校正或預先限定 |

速查表只用來核對數量級，不能代替原始數據檢查。真正分析時先畫圖、看缺失與離群值、確認每名受試者只貢獻合適的獨立單位，再選檢定。最後把結論寫成一句可審核的話：在預先指定的主要終點上，估計差異是多少，95% 信賴區間多寬，p 值多少，效應相對 MCID 如何，假設檢查是否支持模型。這一句比單獨的顯著二字包含多得多的工程資訊。

The quick-reference table is only for checking orders of magnitude and cannot replace inspection of the raw data. In a real analysis, first plot the data, look at missing values and outliers, and confirm that each participant contributes an appropriate independent unit, and only then choose a test. Finally, write the conclusion as one auditable sentence: on the pre-specified primary endpoint, what the estimated difference is, how wide the 95% confidence interval is, what the p-value is, how the effect compares with the MCID, and whether the assumption checks support the model. That one sentence contains far more engineering information than the single word "significant".

本週閱讀的終點不是記住十個檢定名稱，而是形成順序感：先定義臨床或工程決策，再定 estimand 與 MCID，再選設計與樣本量，最後才選檢定統計量。若順序倒轉，先掃描數據找最小 p 值，再編故事，alpha 與檢力的名義保證都會失效。把這個順序帶到之後的迴歸、存活分析與診斷檢測評估，仍然成立。

The endpoint of this week's reading is not memorising the names of ten tests, but forming a sense of order: first define the clinical or engineering decision, then set the estimand and the MCID, then choose the design and sample size, and only finally choose the test statistic. If the order is reversed — first scanning the data for the smallest p-value and then inventing a story — the nominal guarantees of alpha and power both fail. Carry this order into the regression, survival analysis and diagnostic-test evaluation that follow, and it still holds.
