# Week 10 Code Lab — Biostatistics: Hypothesis Testing & ANOVA (BMED3603)

> **Topics 主題**：Descriptive statistics 描述統計、t-tests、ANOVA 變異數分析、regression 迴歸、confidence intervals 信賴區間、power analysis 檢定力分析

> **Topics**: Descriptive statistics, t-tests, ANOVA (analysis of variance), regression, confidence intervals, and power analysis.
> **Prerequisites 前置工具**：`numpy`、`scipy`、`matplotlib`、`statsmodels`

> **Prerequisites**: `numpy`, `scipy`, `matplotlib`, and `statsmodels`.
> **Estimated time 預計時間**：2–3 小時

> **Estimated time**: 2–3 hours.

本實驗用兩組臨床情境貫穿全週：其一是收縮壓 systolic blood pressure（SBP, mmHg），標準藥 Drug A 與新藥 Drug B 各 30 人；其二是 0–10 分疼痛分數 pain score，安慰劑、標準止痛藥、新止痛藥各 15 人。所有數據均為教學模擬資料 simulated data，不是真實病人紀錄。學完後你應能回答三個層次的問題：第一，數據長甚麼樣（描述）；第二，差異是否超出隨機噪音（推論）；第三，差異大到值得臨床採用嗎（效應量與檢定力）。只報 p 值而答不到第三層，是生物醫學工程報告最常見的缺陷。

This lab runs through the whole week with two clinical scenarios: the first is systolic blood pressure (SBP, mmHg), with 30 people each on the standard drug Drug A and the new drug Drug B; the second is a 0–10 pain score, with 15 people each on placebo, a standard analgesic, and a new analgesic. All data are simulated teaching data, not real patient records. After studying this, you should be able to answer questions at three levels: first, what do the data look like (description); second, does the difference exceed random noise (inference); and third, is the difference large enough to be worth adopting clinically (effect size and power). Reporting only a p-value without answering the third level is the most common flaw in biomedical engineering reports.

```mermaid
flowchart TD
    A[臨床問題 Clinical question] --> B[描述統計 Descriptive]
    B --> C[檢查假設 Assumptions]
    C --> D[推論檢定 Inference]
    D --> E[效應量與信賴區間 Effect and CI]
    E --> F[臨床判斷 Clinical decision]
```

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| mean / median | 平均數 / 中位數 | 中心位置；偏態時中位數較穩健 |
| standard deviation (SD) | 標準差 | 個人之間的離散程度 |
| standard error (SE) | 標準誤 | 估計量本身的不確定性，約 SD/√n |
| null hypothesis H₀ | 虛無假設 | 通常設「無差異」，是被檢驗的基準 |
| p-value | p 值 | 若 H₀ 為真，見到至少如此極端結果的機率 |
| confidence interval (CI) | 信賴區間 | 與數據相容的參數值範圍 |
| effect size | 效應量 | 差異大小，如 Cohen d、η² |
| statistical power | 統計檢定力 | H₁ 為真時正確拒絕 H₀ 的機率 1−β |
| residual | 殘差 | 觀察值減模型預測值 |
| interaction | 交互作用 | 一因素的效果取決於另一因素的水平 |
| post-hoc test | 事後檢定 | ANOVA 顯著後定位哪幾組不同 |
| homoscedasticity | 同方差性 | 各組或各擬合值下殘差變異相近 |

## 5 個核心心智模型

### 模型 1：抽樣變異 Sampling variation — Student 1908

機制：William Gosset 以筆名 Student 1908 發表 t 分布，因為小樣本時用樣本 SD 代替未知母體 σ，會令標準化統計量的尾部比常態分布更厚。BME 應用：30 人血壓試驗的平均數本身會隨抽樣跳動，SE = 8.76/√30 ≈ 1.60 mmHg，所以「平均差 2 mmHg」可能只是噪音。記住 SD 描述病人、SE 描述估計，兩者混淆會把不確定性低估 √n 倍。

Mechanism: William Gosset published the t distribution under the pen name Student (1908), because in small samples using the sample SD in place of the unknown population σ makes the tails of the standardised statistic heavier than those of the normal distribution. BME application: the mean itself in a 30-person blood-pressure trial will jump around with sampling, with SE = 8.76/√30 ≈ 1.60 mmHg, so a “mean difference of 2 mmHg” may be mere noise. Remember that SD describes patients and SE describes the estimate; confusing the two underestimates uncertainty by a factor of √n.

### 模型 2：虛無假設的反證法 — Fisher 1925

機制：Fisher 1925 的顯著性檢定把 H₀ 當作待反駁的基準，p 值量度數據與 H₀ 的不相容程度，而非 H₀ 為真的機率。BME 應用：Drug B 與 A 差 10.7 mmHg、t ≈ 5.39、p < 0.001，意思是若兩藥其實等效，抽到這麼大差距極罕見。p = 0.04 不是「有 96% 機會藥物有效」，這是最常見的誤讀。

Mechanism: Fisher (1925)'s significance test treats H₀ as a benchmark to be refuted, and the p-value measures the degree of incompatibility between the data and H₀, not the probability that H₀ is true. BME application: Drug B differs from A by 10.7 mmHg, with t ≈ 5.39 and p < 0.001, meaning that if the two drugs were actually equivalent, drawing such a large gap would be extremely rare. p = 0.04 does not mean “there is a 96% chance the drug works”; that is the most common misreading.

### 模型 3：變異分解 Variance decomposition — Fisher 1925

機制：ANOVA 把總變異拆成組間 between-group 與組內 within-group，F = MS_between / MS_within；組間遠大於組內噪音才算訊號。BME 應用：三種止痛藥疼痛平均 7.05、4.07、1.95 分，SS_between = 197.46、SS_within = 6.43，F(2,42) ≈ 645，η² ≈ 0.97。真實臨床數據 η² 很少如此誇張，這提醒我們模擬數據的組內 SD（約 0.4）被設得異常小。

Mechanism: ANOVA splits total variation into between-group and within-group components, with F = MS_between / MS_within; only when the between-group variation far exceeds the within-group noise does it count as signal. BME application: the mean pain scores for the three analgesics are 7.05, 4.07, and 1.95 points, with SS_between = 197.46 and SS_within = 6.43, giving F(2,42) ≈ 645 and η² ≈ 0.97. In real clinical data η² is rarely this exaggerated, which reminds us that the within-group SD (about 0.4) in the simulated data has been set abnormally small.

### 模型 4：迴歸即條件平均 — Galton 1886

機制：Galton 1886 研究遺傳時提出 regression to the mean；現代線性迴歸估計「給定 X 時 Y 的平均」，斜率是控制其他變量後的邊際關聯。BME 應用：SBP 對體重斜率若為 0.5 mmHg/kg，意指體重多 10 kg 的人平均 SBP 高約 5 mmHg，但這不等於減重 10 kg 必降 5 mmHg，因果需要設計而非迴歸本身。

Mechanism: Galton (1886) proposed regression to the mean while studying heredity; modern linear regression estimates “the mean of Y given X”, and the slope is the marginal association after controlling for other variables. BME application: if the slope of SBP on body weight is 0.5 mmHg/kg, it means that people weighing 10 kg more have on average an SBP about 5 mmHg higher, but this does not mean that losing 10 kg will necessarily lower SBP by 5 mmHg; causation requires design, not regression itself.

### 模型 5：檢定力是設計問題 — Cohen 1988

機制：Cohen 1988 系統化效應量與檢定力：n、效應量、α、σ 四者互相鎖定，固定其三可解第四。BME 應用：要偵測 Δ = 5 mmHg、σ = 12 mmHg、α = 0.05、power = 0.80，每組需約 91 人；本週每組 30 人對 5 mmHg 只有約 37% 檢定力。陰性結果若檢定力不足，結論應是「未能判斷」，不是「無效」。

Mechanism: Cohen (1988) systematised effect size and power: n, effect size, α, and σ are mutually locked together, so fixing any three determines the fourth. BME application: to detect Δ = 5 mmHg with σ = 12 mmHg, α = 0.05, and power = 0.80 requires about 91 people per group; this week's 30 people per group give only about 37% power for 5 mmHg. If a negative result is underpowered, the conclusion should be “unable to judge”, not “ineffective”.

## 3 個根本分歧

### 分歧 1：p < 0.05 應否作為決策門檻？

支持門檻一方（Neyman 1933 與 Pearson 1933 的決策論傳統）認為：預先訂立 α 才能控制長期錯誤率，藥物審批需要可操作規則。反對一方（Wasserstein 2016 代表的 ASA 聲明）認為：0.049 與 0.051 證據幾乎相同，硬門檻製造二分假象。含意：報告應同時給效應量與 CI，讓門檻退回輔助位置。

Those supporting a threshold (the decision-theoretic tradition of Neyman 1933 and Pearson 1933) argue that α must be set in advance to control long-run error rates, and that drug approval needs an operable rule. Those opposed (the ASA statement represented by Wasserstein 2016) argue that 0.049 and 0.051 represent almost identical evidence, and that a hard threshold creates a false dichotomy. Implication: reports should give both the effect size and the CI, letting the threshold return to an auxiliary role.

### 分歧 2：頻率學派 CI 還是貝葉斯可信區間？

頻率學派認為 CI 是程序的覆蓋率性質，95% CI 不代表參數有 95% 機率落在區間內。貝葉斯一方（Bayes 1763 的定理經現代計算復興）認為臨床決策真正需要 P(效應 > 臨床門檻 | 數據)，先驗可納入既往試驗。含意：小樣本醫療器械研究中，先驗選擇會實質改變結論，必須公開並做敏感度分析。

Frequentists hold that a CI is a coverage property of a procedure, and that a 95% CI does not mean the parameter has a 95% probability of lying inside the interval. The Bayesian side (Bayes' 1763 theorem revived by modern computation) holds that clinical decisions truly need P(effect > clinical threshold | data), and that priors can incorporate previous trials. Implication: in small-sample medical-device studies, the choice of prior can materially change the conclusion, so it must be disclosed and subjected to sensitivity analysis.

### 分歧 3：先驗證常態假設，還是預設穩健方法？

傳統流程先做 Shapiro 1965 與 Wilk 1965 的常態檢定再選檢定；反對者指出 n 小時常態檢定檢定力低、n 大時又對無關緊要的偏離過敏，且「先檢定再選方法」改變了名義錯誤率。Welch 1947 的不等方差 t 檢定支持者主張預設 Welch、不做 Levene 1960 前置檢定。含意：本實驗預設 Welch，並以圖形（Q-Q plot）而非單一 p 值判斷假設。

The traditional workflow first runs the normality test of Shapiro 1965 and Wilk 1965 and then chooses a test; critics point out that when n is small the normality test has low power, when n is large it is oversensitive to irrelevant departures, and that “test first, then choose the method” changes the nominal error rate. Supporters of Welch's 1947 unequal-variance t-test advocate defaulting to Welch without a Levene 1960 pre-test. Implication: this lab defaults to Welch and judges assumptions graphically (Q-Q plot) rather than by a single p-value.

## 10 個深度問題

1. 為甚麼 SD 與 SE 差 √n 倍，報告「mean ± SE」會如何誤導臨床讀者？

1. Why do SD and SE differ by a factor of √n, and how would reporting “mean ± SE” mislead clinical readers?
2. p = 0.03 的正確解讀是甚麼？為甚麼不能說 H₀ 有 3% 機率為真？

2. What is the correct interpretation of p = 0.03? Why can we not say that H₀ has a 3% probability of being true?
3. 配對設計為何能用較少病人達到相同檢定力？關鍵在於哪個相關係數？

3. Why can a paired design achieve the same power with fewer patients? Which correlation coefficient is the key?
4. ANOVA 的 F 顯著後，為甚麼不能直接做三次 t 檢定而不修正？

4. After ANOVA's F is significant, why can we not simply run three t-tests without correction?
5. η² = 0.97 在真實止痛試驗中可信嗎？你會先懷疑甚麼？

5. Is η² = 0.97 credible in a real analgesic trial? What would you suspect first?
6. 兩因素 ANOVA 中交互作用顯著時，為甚麼主效應的解讀要小心？

6. When the interaction in a two-factor ANOVA is significant, why must main effects be interpreted carefully?
7. 迴歸斜率顯著但 R² 只有 0.09，對個人預測與群體推論分別意味甚麼？

7. If a regression slope is significant but R² is only 0.09, what does that mean for individual prediction and for population inference, respectively?
8. 殘差圖出現漏斗形時，係數估計與其 SE 各受甚麼影響？

8. When a residual plot shows a funnel shape, how are the coefficient estimates and their SEs each affected?
9. Δ 從 5 改為 2.5 mmHg，所需樣本量變多少倍？為甚麼？

9. If Δ changes from 5 to 2.5 mmHg, by what factor does the required sample size change? Why?
10. 一項 n = 30/組、p = 0.20 的陰性試驗，能否結論「兩藥等效」？還需甚麼？

10. Can a negative trial with n = 30 per group and p = 0.20 conclude that “the two drugs are equivalent”? What else is needed?

## Deep Dive 1：描述統計與常態性 Descriptive Statistics and Normality

描述統計先於一切檢定：平均數與 SD 假設大致對稱，中位數與 IQR 對偏態與離群值穩健。Drug A 平均 131.8、SD 8.76、中位數 131.5；Drug B 平均 121.1、SD 6.43、中位數 121.0。平均與中位數接近，提示分布大致對稱。注意原稿用 1.96×SE 做 95% CI；n = 30 時應使用 t 臨界值 t₀.₉₇₅,₂₉ = 2.045，區間略寬，這是小樣本的誠實代價。

Descriptive statistics come before all tests: the mean and SD assume approximate symmetry, whereas the median and IQR are robust to skewness and outliers. Drug A has mean 131.8, SD 8.76, and median 131.5; Drug B has mean 121.1, SD 6.43, and median 121.0. The closeness of mean and median suggests the distributions are roughly symmetric. Note that the original draft used 1.96×SE for the 95% CI; with n = 30 the t critical value t₀.₉₇₅,₂₉ = 2.045 should be used, giving a slightly wider interval — the honest price of a small sample.

$$ \bar{x} \pm t_{0.975,\,n-1}\frac{s}{\sqrt{n}} $$

變量定義：x̄ 樣本平均，s 樣本 SD，n 樣本量。數值例：Drug A 的 95% CI = 131.8 ± 2.045 × 1.60 = [128.5, 135.1] mmHg。常態性檢查以 Q-Q plot 為主、Shapiro-Wilk 為輔；Shapiro 1965 與 Wilk 1965 的 W 比較有序統計量與常態期望的相關。真實案例：血壓本身近似常態，但住院日數、醫療費用高度右偏，此時平均數會被少數長住院病人拉高，應報告中位數。

Variable definitions: x̄ is the sample mean, s is the sample SD, and n is the sample size. Numerical example: Drug A's 95% CI = 131.8 ± 2.045 × 1.60 = [128.5, 135.1] mmHg. Normality checking relies mainly on the Q-Q plot, supplemented by Shapiro-Wilk; the W of Shapiro 1965 and Wilk 1965 compares the correlation between ordered statistics and normal expectations. Real example: blood pressure itself is approximately normal, but length of hospital stay and medical costs are highly right-skewed; in that case the mean will be pulled up by a few long-stay patients, and the median should be reported.

```python
import numpy as np
from scipy import stats

drug_A = np.array([128,135,142,118,131,145,122,138,127,133,
                   140,119,136,129,144,124,137,130,126,141,
                   132,139,125,134,143,120,147,123,131,115], dtype=float)
drug_B = np.array([118,125,122,115,120,128,112,127,119,124,
                   121,114,126,118,130,116,129,122,117,133,
                   119,124,113,121,127,111,134,115,123,110], dtype=float)

def describe(data, name):
    n = len(data); mean = data.mean(); sd = data.std(ddof=1)
    se = sd / np.sqrt(n)
    tcrit = stats.t.ppf(0.975, n - 1)          # 用 t 而非 1.96
    q1, q3 = np.percentile(data, [25, 75])
    print(f"{name}: n={n} mean={mean:.2f} SD={sd:.2f} median={np.median(data):.1f}")
    print(f"  IQR=[{q1:.1f}, {q3:.1f}]  95% CI=[{mean-tcrit*se:.2f}, {mean+tcrit*se:.2f}]")
    print(f"  skew={stats.skew(data):.3f}  Shapiro p={stats.shapiro(data).pvalue:.4f}")

describe(drug_A, "Drug A (standard)")
describe(drug_B, "Drug B (new)")
```

預期輸出要點：A 約 131.80 ± 8.76，B 約 121.10 ± 6.43，兩組 Shapiro p 均大於 0.05，與 Q-Q 圖大致直線一致。切記「p > 0.05」只是未發現非常態證據，不是證明常態。

Key points of the expected output: A is about 131.80 ± 8.76 and B is about 121.10 ± 6.43, and both groups have Shapiro p greater than 0.05, consistent with roughly straight Q-Q plots. Remember that “p > 0.05” is only a failure to find evidence of non-normality, not proof of normality.

```mermaid
sequenceDiagram
    participant D as Data 數據
    participant S as Summary 描述
    participant Q as QQ Plot 圖形檢查
    participant T as Test 檢定選擇
    D->>S: mean SD median IQR
    S->>Q: 檢查偏態與離群值
    Q->>T: 近似常態用 t 檢定
    Q->>T: 明顯偏態用秩檢定
```

## Deep Dive 2：t 檢定三兄弟 One-sample, Independent and Paired t-tests

三種 t 檢定共用同一骨架：估計值除以其 SE。單樣本比較平均與固定基準 μ₀ = 130；獨立雙樣本比較兩組平均差；配對檢定先算每人差值再做單樣本檢定。

The three kinds of t-test share the same skeleton: an estimate divided by its SE. The one-sample test compares a mean with a fixed benchmark μ₀ = 130; the independent two-sample test compares the mean difference between two groups; and the paired test first computes each person's difference and then runs a one-sample test.

$$ t = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{s_1^2/n_1+s_2^2/n_2}} $$

變量定義：x̄₁、x̄₂ 兩組平均，s₁、s₂ 兩組 SD，n₁、n₂ 兩組人數（Welch 1947 形式，不假設等方差）。數值例：差 = 131.8 − 121.1 = 10.7，SE = √(8.76²/30 + 6.43²/30) ≈ 1.98，t ≈ 5.39，Welch 自由度約 53.2，p < 0.001，95% CI 約 [6.7, 14.7] mmHg，Cohen d = 10.7/7.69 ≈ 1.39（大效應）。單樣本方面，Drug A 對 130 的 t = 1.8/1.60 ≈ 1.13，p ≈ 0.27，不能宣稱與常模不同——原稿結論方向寫反，此處更正：平均高於 130 且不顯著，更談不上「顯著降低」。

Variable definitions: x̄₁ and x̄₂ are the two group means, s₁ and s₂ are the two group SDs, and n₁ and n₂ are the two group sizes (the Welch 1947 form, which does not assume equal variances). Numerical example: difference = 131.8 − 121.1 = 10.7, SE = √(8.76²/30 + 6.43²/30) ≈ 1.98, t ≈ 5.39, Welch degrees of freedom about 53.2, p < 0.001, 95% CI about [6.7, 14.7] mmHg, and Cohen d = 10.7/7.69 ≈ 1.39 (a large effect). For the one-sample test, Drug A against 130 gives t = 1.8/1.60 ≈ 1.13 and p ≈ 0.27, so we cannot claim it differs from the norm — the original draft had the direction of the conclusion reversed, corrected here: the mean is above 130 and not significant, let alone a “significant reduction”.

配對設計的威力來自人內相關：差值 SD = √(s₁² + s₂² − 2ρs₁s₂)，ρ 越高差值越穩定。真實案例：同一病人用藥前後量血壓，基線高低被差值消去；但前後設計無對照組時，時間趨勢與 regression to the mean 會混雜療效，隨機對照仍不可取代。

The power of a paired design comes from within-person correlation: the SD of the differences is √(s₁² + s₂² − 2ρs₁s₂), and the higher ρ is, the more stable the differences. Real example: when the same patient's blood pressure is measured before and after medication, the baseline level is cancelled out by the difference; but in a before–after design without a control group, time trends and regression to the mean will confound the treatment effect, so a randomised control remains irreplaceable.

```python
# 沿用 Deep Dive 1 的 drug_A, drug_B
one = stats.ttest_1samp(drug_A, 130.0)
welch = stats.ttest_ind(drug_A, drug_B, equal_var=False)   # 預設 Welch
diff = drug_A.mean() - drug_B.mean()
se = np.sqrt(drug_A.var(ddof=1)/30 + drug_B.var(ddof=1)/30)
pooled = np.sqrt((29*drug_A.var(ddof=1) + 29*drug_B.var(ddof=1)) / 58)
print(f"one-sample vs 130: t={one.statistic:.3f} p={one.pvalue:.4f}")
print(f"Welch A-B: diff={diff:.2f} t={welch.statistic:.3f} p={welch.pvalue:.2e}")
print(f"95% CI approx [{diff-2.006*se:.2f}, {diff+2.006*se:.2f}]  Cohen d={diff/pooled:.3f}")

rng = np.random.default_rng(456)
before = drug_B[:25]
after = before - 8 - 3*rng.standard_normal(25)   # 模擬平均降 8 mmHg
paired = stats.ttest_rel(after, before)
print(f"paired: mean diff={np.mean(after-before):.2f} t={paired.statistic:.3f} p={paired.pvalue:.2e}")
```

```mermaid
stateDiagram-v2
    [*] --> Question
    Question --> OneSample: 與固定基準比較
    Question --> Independent: 兩組不同病人
    Question --> Paired: 同一病人前後
    OneSample --> Report
    Independent --> Report
    Paired --> Report
    Report --> [*]
```

## Deep Dive 3：ANOVA 與事後檢定 ANOVA and Post-hoc Tests

三組以上不能逐對 t 檢定：三次檢定各 α = 0.05，至少一次假陽性的機率約 1 − 0.95³ ≈ 14.3%。ANOVA 先做總檢定 omnibus test，再以 Tukey 1949 的 HSD 控制所有成對比較的 family-wise error，或用 Bonferroni 把 α 除以比較次數（保守但簡單）；Holm 1979 的逐步修正通常比 Bonferroni 更有檢定力。

With three or more groups we cannot run pairwise t-tests: with three tests each at α = 0.05, the probability of at least one false positive is about 1 − 0.95³ ≈ 14.3%. ANOVA first runs an omnibus test, and then either uses Tukey's 1949 HSD to control the family-wise error over all pairwise comparisons, or uses Bonferroni to divide α by the number of comparisons (conservative but simple); Holm's 1979 stepwise correction usually has more power than Bonferroni.

$$ F = \frac{SS_{between}/(k-1)}{SS_{within}/(N-k)}, \qquad \eta^2 = \frac{SS_{between}}{SS_{total}} $$

變量定義：k 組數，N 總人數，SS 平方和。數值例：疼痛數據 SS_between = 197.46（df 2）、SS_within = 6.43（df 42），F ≈ 645，η² ≈ 0.968。Tukey HSD 會顯示三對差異（3.0、5.1、2.1 分）全部顯著。真實案例：三種傷口敷料比較癒合天數時，組內 SD 通常與組間差同量級，η² 多在 0.05–0.30；見到 0.97 應先檢查數據是否模擬得過於乾淨、量表是否被截斷、或有無資料洩漏。

Variable definitions: k is the number of groups, N is the total number of people, and SS is the sum of squares. Numerical example: for the pain data SS_between = 197.46 (df 2) and SS_within = 6.43 (df 42), giving F ≈ 645 and η² ≈ 0.968. Tukey HSD will show that all three pairwise differences (3.0, 5.1, and 2.1 points) are significant. Real example: when comparing healing days across three wound dressings, the within-group SD is usually of the same order of magnitude as the between-group differences, and η² is mostly in the range 0.05–0.30; on seeing 0.97 one should first check whether the data were simulated too cleanly, whether the scale was truncated, or whether there is data leakage.

兩因素 ANOVA 加入交互作用：藥物 × 劑量。原稿的模擬平均公式把基線重複計算三次，此處更正為「基線 − 藥效 − 劑量效應 − 交互效應」。交互作用顯著表示高劑量的額外好處因藥而異，此時報告每個 cell 的平均比報告主效應更誠實。非參數備案是 Kruskal 1952 與 Wallis 1952 的秩檢定，成對跟進可用 Mann 1947 與 Whitney 1947 的 U 檢定並修正多重比較。

Two-factor ANOVA adds an interaction: drug × dose. The original draft's simulation mean formula counted the baseline three times; it is corrected here to “baseline − drug effect − dose effect − interaction effect”. A significant interaction means that the extra benefit of a high dose differs by drug, in which case reporting each cell mean is more honest than reporting main effects. The non-parametric fallback is the rank test of Kruskal 1952 and Wallis 1952, and pairwise follow-up can use the U test of Mann 1947 and Whitney 1947 with correction for multiple comparisons.

```python
import statsmodels.api as sm
from statsmodels.formula.api import ols
from statsmodels.stats.multicomp import pairwise_tukeyhsd

pain_A = np.array([7.2,6.8,7.5,6.9,7.1,7.3,6.5,7.4,7.0,6.7,7.6,6.4,7.8,6.6,7.0])
pain_B = np.array([4.2,3.9,4.5,4.1,3.8,4.3,4.0,3.7,4.4,4.1,3.6,4.8,3.5,4.2,3.9])
pain_C = np.array([2.1,1.8,2.4,1.9,2.2,1.7,2.5,1.6,2.3,1.5,2.0,1.4,2.6,1.3,1.9])
f_stat, p_anova = stats.f_oneway(pain_A, pain_B, pain_C)
all_pain = np.concatenate([pain_A, pain_B, pain_C])
groups = np.array(["A"]*15 + ["B"]*15 + ["C"]*15)
print(f"one-way ANOVA F={f_stat:.1f} p={p_anova:.2e}")
print(pairwise_tukeyhsd(all_pain, groups, alpha=0.05).summary())
print("Kruskal-Wallis:", stats.kruskal(pain_A, pain_B, pain_C))

rng = np.random.default_rng(789)
rows = []
drug_eff = {"A": 0.0, "B": 2.5, "C": 5.0}
dose_eff = {"Low": 0.0, "High": 3.0}
inter = {("C", "High"): 2.0, ("A", "High"): 0.5, ("B", "High"): 1.0}
for drug in "ABC":
    for dose in ["Low", "High"]:
        mu = 10.0 - drug_eff[drug] - dose_eff[dose] - inter.get((drug, dose), 0.0)
        for score in mu + 0.8*rng.standard_normal(10):
            rows.append({"Drug": drug, "Dose": dose, "Score": score})
import pandas as pd
model = ols("Score ~ C(Drug) * C(Dose)", data=pd.DataFrame(rows)).fit()
print(sm.stats.anova_lm(model, typ=2))
```

```mermaid
graph TD
    A[總變異 Total SS] --> B[組間 Between SS]
    A --> C[組內 Within SS]
    B --> D[MS between]
    C --> E[MS within]
    D --> F[F ratio]
    E --> F
    F --> G[事後檢定 Tukey]
```

## Deep Dive 4：迴歸與診斷 Regression and Diagnostics

簡單迴歸 SBP ~ Weight 的斜率回答「體重每多 1 kg，平均 SBP 多多少」；多元迴歸 SBP ~ Age + Weight 的每個斜率是控制另一變量後的關聯。模型真值設定為 SBP = 90 + 0.3·Age + 0.5·Weight + ε，ε 的 SD = 8。n = 50 時估計斜率會在真值附近跳動，SE 量度這種跳動。

The slope in the simple regression SBP ~ Weight answers “for each additional 1 kg of body weight, how much higher is mean SBP”; each slope in the multiple regression SBP ~ Age + Weight is the association after controlling for the other variable. The true model is set as SBP = 90 + 0.3·Age + 0.5·Weight + ε, with ε having SD = 8. With n = 50 the estimated slopes will jump around near the true values, and the SE measures that jumping.

$$ \hat{\beta} = (X^{T}X)^{-1}X^{T}y, \qquad R^2 = 1 - \frac{SS_{res}}{SS_{tot}} $$

變量定義：X 設計矩陣（含截距欄），y 結果向量，β̂ 係數估計。數值例：若體重斜率估計 0.48、SE 0.09，t ≈ 5.3 顯著；但殘差 SD 約 8 mmHg 意味個人預測區間寬約 ±16 mmHg——群體斜率精確不等於個人預測精確。診斷三圖：殘差對擬合值（漏斗形 = 異方差）、殘差 Q-Q 圖（尾部彎曲 = 非常態或離群值）、scale-location 圖。Breusch 與 Pagan 1979 檢定異方差時，statsmodels 需要含截距的完整 X，原稿把截距欄切掉是錯誤用法，此處更正。真實案例：穿戴式血壓估計模型若在高血壓區間殘差變大，平均 RMSE 會掩蓋最危險區間的誤差，必須分層報告。

Variable definitions: X is the design matrix (including the intercept column), y is the outcome vector, and β̂ is the coefficient estimate. Numerical example: if the estimated weight slope is 0.48 with SE 0.09, then t ≈ 5.3 is significant; but a residual SD of about 8 mmHg means the individual prediction interval is about ±16 mmHg wide — a precise population slope does not mean precise individual prediction. The three diagnostic plots are: residuals versus fitted values (a funnel shape = heteroscedasticity), the residual Q-Q plot (bent tails = non-normality or outliers), and the scale-location plot. When Breusch and Pagan 1979 test for heteroscedasticity, statsmodels needs the complete X including the intercept; the original draft's cutting off of the intercept column was incorrect usage, corrected here. Real example: if a wearable blood-pressure estimation model has larger residuals in the hypertensive range, the average RMSE will hide the error in the most dangerous range, so results must be reported in strata.

```python
from statsmodels.stats.diagnostic import het_breuschpagan

rng = np.random.default_rng(321)
n = 50
age = rng.normal(55, 10, n); weight = rng.normal(75, 12, n)
sbp = 90 + 0.3*age + 0.5*weight + 8*rng.standard_normal(n)

simple = stats.linregress(weight, sbp)
print(f"SBP ~ Weight: slope={simple.slope:.3f} r={simple.rvalue:.3f} R2={simple.rvalue**2:.3f}")

X = sm.add_constant(np.column_stack([age, weight]))
fit = sm.OLS(sbp, X).fit()
print(fit.summary())   # 係數、SE、t、p、R2、adjusted R2 一次看清
print("Shapiro residuals p =", stats.shapiro(fit.resid).pvalue)
print("Breusch-Pagan p =", het_breuschpagan(fit.resid, X)[1])  # X 含截距
```

```mermaid
classDiagram
    class RegressionModel {
        +coefficients beta
        +residuals
        +fit()
        +predict()
    }
    class Diagnostics {
        +qq_plot()
        +residual_plot()
        +breusch_pagan()
    }
    RegressionModel --> Diagnostics : checked by
```

## Deep Dive 5：檢定力與樣本量 Power and Sample Size

檢定力分析必須在收數據前做，事後用觀察效應算 power 只是 p 值的換裝。設計時先訂最小臨床重要差異 MCID，再用先導研究的 σ 估計。Cohen 1988 的慣例 power = 0.80 是約定而非自然律；Ioannidis 2005 指出低檢定力加發表偏倚會令文獻充滿誇大效應。

Power analysis must be done before collecting data; computing power afterwards from the observed effect is merely the p-value in disguise. In design, first set the minimum clinically important difference (MCID), then estimate σ from a pilot study. Cohen's 1988 convention of power = 0.80 is a convention, not a law of nature; Ioannidis 2005 pointed out that low power combined with publication bias fills the literature with exaggerated effects.

$$ n_{\text{per group}} = \frac{2\,(z_{1-\alpha/2}+z_{1-\beta})^2\,\sigma^2}{\Delta^2} $$

變量定義：Δ 目標差異，σ 組內 SD，α 顯著水平，1−β 檢定力。數值例：Δ = 5、σ = 12、α = 0.05（z = 1.96）、power 0.80（z = 0.84）：n = 2×(2.80)²×144/25 ≈ 90.4，即每組 91 人；power 0.90 需 122 人/組，0.95 需 150 人/組。此式是常態近似，正式方案可用非中心 t 分布微調，通常多 1–2 人。真實案例：醫療器械可行性研究常只有 15–30 人，其定位應是估計 σ 與可行性，而非宣稱療效；把 pilot 當 pivotal trial 是審查常見退件原因。還要為脫落率 dropout 膨脹樣本：預期脫落 10% 時，91/0.9 ≈ 102 人/組。

Variable definitions: Δ is the target difference, σ is the within-group SD, α is the significance level, and 1−β is the power. Numerical example: with Δ = 5, σ = 12, α = 0.05 (z = 1.96), and power 0.80 (z = 0.84): n = 2×(2.80)²×144/25 ≈ 90.4, i.e. 91 people per group; power 0.90 requires 122 people per group, and 0.95 requires 150 people per group. This formula is a normal approximation; a formal protocol can fine-tune it with the non-central t distribution, usually adding 1–2 people. Real example: medical-device feasibility studies often have only 15–30 people, and their role should be to estimate σ and feasibility, not to claim efficacy; treating a pilot as a pivotal trial is a common reason for rejection in review. The sample must also be inflated for dropout: with an expected dropout of 10%, 91/0.9 ≈ 102 people per group.

```python
def n_per_group(delta, sigma, alpha=0.05, power=0.80):
    z_a = stats.norm.ppf(1 - alpha/2)
    z_b = stats.norm.ppf(power)
    return int(np.ceil(2 * ((z_a + z_b) * sigma / delta) ** 2))

def power_at(n, delta, sigma, alpha=0.05):
    se = sigma * np.sqrt(2 / n)
    z_a = stats.norm.ppf(1 - alpha/2)
    ncp = delta / se
    return 1 - stats.norm.cdf(z_a - ncp) + stats.norm.cdf(-z_a - ncp)

for pw in [0.80, 0.90, 0.95]:
    print(f"power {pw:.2f}: n/group = {n_per_group(5.0, 12.0, power=pw)}")
print(f"n=30/group, delta=5: power = {power_at(30, 5.0, 12.0):.3f}")
print(f"n=30/group, delta=10.7: power = {power_at(30, 10.7, 12.0):.3f}")
```

```mermaid
mindmap
  root((Power 檢定力))
    效應量 Delta
    變異 Sigma
    樣本量 n
    顯著水平 Alpha
    脫落率 Dropout
```

## 詳解 1：SD 與 SE

SD = 8.76 mmHg 描述病人間差異，不隨 n 系統性縮小；SE = 8.76/√30 = 1.60 描述平均數估計誤差，n 變四倍才減半。圖表若畫 mean ± SE 而不標明，誤差棒看起來比 mean ± SD 窄 5.5 倍，讀者會誤以為病人很整齊。規範做法：描述樣本用 SD，表達估計不確定性用 95% CI，並在圖注寫明。

SD = 8.76 mmHg describes differences between patients and does not systematically shrink with n; SE = 8.76/√30 = 1.60 describes the estimation error of the mean, and only halves when n quadruples. If a chart plots mean ± SE without labelling it, the error bars look 5.5 times narrower than mean ± SD, and readers will mistakenly think the patients are very homogeneous. Standard practice: use SD to describe the sample, use a 95% CI to express estimation uncertainty, and state this in the figure caption.

## 詳解 2：p 值的正確解讀

p = P(數據至少如此極端 | H₀ 為真)，條件方向不能倒轉。p = 0.03 只說數據與 H₀ 不相容；H₀ 的後驗機率還取決於先驗與檢定力。Greenland 2016 等人列舉的誤讀中，「p = 0.03 即 97% 機會效應真實」最普遍。正確報告句式：「差異 10.7 mmHg，95% CI [6.7, 14.7]，p < 0.001」，讓效應量承擔主角。

p = P(data at least this extreme | H₀ is true); the direction of conditioning cannot be reversed. p = 0.03 only says the data are incompatible with H₀; the posterior probability of H₀ also depends on the prior and on power. Among the misreadings listed by Greenland 2016 and others, “p = 0.03 means a 97% chance the effect is real” is the most common. The correct reporting form is: “difference 10.7 mmHg, 95% CI [6.7, 14.7], p < 0.001”, letting the effect size take the leading role.

## 詳解 3：配對設計的威力

差值變異 Var(d) = s₁² + s₂² − 2ρs₁s₂。若 s₁ = s₂ = 10、ρ = 0.7，差值 SD = √(200 − 140) = 7.75，遠小於獨立設計的 √(200) = 14.14。血壓的 ρ 常在 0.6–0.8，故前後量測省人。但配對不能消除時間效應；有對照組時應比較兩組的變化量，或用 ANCOVA 調整基線，通常更有效率。

The variance of the differences is Var(d) = s₁² + s₂² − 2ρs₁s₂. If s₁ = s₂ = 10 and ρ = 0.7, the SD of the differences is √(200 − 140) = 7.75, far smaller than the √(200) = 14.14 of an independent design. For blood pressure ρ is often in the range 0.6–0.8, so before–after measurement saves people. But pairing cannot eliminate time effects; when there is a control group, one should compare the changes in the two groups, or use ANCOVA to adjust for baseline, which is usually more efficient.

## 詳解 4：多重比較的代價

三次獨立 t 檢定、每次 α = 0.05，family-wise error = 1 − 0.95³ ≈ 0.143。Bonferroni 用 α/3 = 0.0167 保守控制；Tukey 1949 HSD 利用學生化全距分布，專為所有成對比較設計，檢定力較佳。Benjamini 1995 與 Hochberg 1995 的 FDR 控制則適用於基因組學等大規模篩選，容忍一定比例假發現換取檢定力。

With three independent t-tests, each at α = 0.05, the family-wise error is 1 − 0.95³ ≈ 0.143. Bonferroni uses α/3 = 0.0167 for conservative control; Tukey's 1949 HSD uses the studentised range distribution, is designed specifically for all pairwise comparisons, and has better power. The FDR control of Benjamini 1995 and Hochberg 1995, by contrast, suits large-scale screening such as genomics, tolerating a certain proportion of false discoveries in exchange for power.

## 詳解 5：η² = 0.97 可信嗎

先懷疑數據生成方式：組內 SD 約 0.4 分而組間差達 5 分，等於每位病人反應幾乎一模一樣，真實疼痛評分的主觀變異遠大於此。再查量表截斷、評分者是否盲法、是否有重複紀錄。統計上還應報告偏誤校正的 ω²；本例 ω² 仍約 0.967，因為效應相對噪音實在巨大——問題不在公式，在數據現實性。

First suspect how the data were generated: a within-group SD of about 0.4 points with between-group differences of up to 5 points means every patient responds almost identically, whereas the subjective variation in real pain ratings is far larger than this. Next check for scale truncation, whether the raters were blinded, and whether there are duplicate records. Statistically one should also report the bias-corrected ω²; in this example ω² is still about 0.967, because the effect is simply enormous relative to the noise — the problem is not the formula but the realism of the data.

## 詳解 6：交互作用優先

若新藥高劑量額外降痛 2 分、安慰劑高劑量只降 0.5 分，「劑量主效應」平均掉這種差異，臨床上無意義。正確做法：先看交互作用與 cell 平均圖，線條不平行即提示交互；顯著時逐藥報告劑量效果。不顯著也不等於無交互，可能只是檢定力不足，交互作用通常需要約四倍樣本才偵測得到同等大小效應。

If a high dose of the new drug reduces pain by an extra 2 points while a high dose of placebo reduces it by only 0.5 points, the “dose main effect” averages away this difference and is clinically meaningless. The correct approach: first look at the interaction and the cell-mean plot — non-parallel lines suggest an interaction — and if it is significant, report the dose effect separately for each drug. Non-significance also does not mean there is no interaction; it may simply reflect insufficient power, as interactions usually need about four times the sample size to detect an effect of the same magnitude.

## 詳解 7：顯著斜率與低 R²

R² = 0.09 表示體重解釋 9% 的 SBP 變異，個人預測仍很不準；但 n 大時斜率 SE 小，群體層面「體重與血壓正相關」可以很確定。公共衛生決策看斜率與可歸因風險，個人診斷看預測區間，兩者不可互換。報告迴歸時同時給斜率 CI、R² 與殘差 SD，讀者才能分辨。

R² = 0.09 means body weight explains 9% of the variation in SBP, so individual prediction remains very inaccurate; but when n is large the slope's SE is small, so at the population level “body weight is positively associated with blood pressure” can be very certain. Public-health decisions look at the slope and attributable risk, while individual diagnosis looks at the prediction interval; the two are not interchangeable. When reporting a regression, give the slope CI, R², and residual SD together so readers can tell them apart.

## 詳解 8：異方差的後果

漏斗形殘差表示誤差變異隨擬合值改變。OLS 係數仍無偏（在線性與外生性成立時），但標準 SE 公式失效，p 值與 CI 不可信，效率也下降。對策：穩健 SE（HC3）、加權最小二乘、變量變換（如 log 費用），或改用廣義線性模型。Breusch-Pagan p < 0.05 是警號，但圖形判斷優先。

Funnel-shaped residuals indicate that the error variance changes with the fitted values. The OLS coefficients remain unbiased (when linearity and exogeneity hold), but the standard SE formulas break down, p-values and CIs become untrustworthy, and efficiency also falls. Remedies: robust SEs (HC3), weighted least squares, variable transformation (such as log cost), or switching to a generalised linear model. A Breusch-Pagan p < 0.05 is a warning sign, but graphical judgement takes priority.

## 詳解 9：Δ 減半、n 四倍

n 與 1/Δ² 成正比：Δ 由 5 變 2.5，n 由 91 變約 362/組。這是檢定力公式最殘酷的一課：追求偵測微小效應成本以平方上升。設計會議應先爭論 MCID 是否值得，再談 n；把 Δ 訂得不切實際地大來壓低 n，只會做出註定陰性的試驗。

n is proportional to 1/Δ²: when Δ goes from 5 to 2.5, n goes from 91 to about 362 per group. This is the cruellest lesson of the power formula: the cost of pursuing detection of tiny effects rises quadratically. Design meetings should first argue about whether the MCID is worthwhile, and only then discuss n; setting Δ unrealistically large to push n down will only produce a trial destined to be negative.

## 詳解 10：陰性結果不等於等效

n = 30/組、σ = 12 時，差異的 95% CI 半寬約 2.006 × 12 × √(2/30) ≈ 6.2 mmHg；p = 0.20 的 CI 可能同時包含 0 與臨床重要的 5 mmHg，結論只能是「證據不足」。要宣稱等效需預設等效界值 margin 並做 TOST 雙單側檢定，證明 CI 完全落在界值內。事後 power 計算幫不上忙，CI 寬度才是誠實答案。

With n = 30 per group and σ = 12, the half-width of the 95% CI for the difference is about 2.006 × 12 × √(2/30) ≈ 6.2 mmHg; the CI for p = 0.20 may contain both 0 and a clinically important 5 mmHg, so the only conclusion is “insufficient evidence”. To claim equivalence one must pre-specify an equivalence margin and run a TOST two-one-sided-tests procedure, proving that the CI lies entirely within the margin. Post-hoc power calculations do not help; the width of the CI is the honest answer.

## 實驗交付清單 Deliverables Checklist

- [ ] Lab 1：兩組描述統計表（mean、SD、median、IQR、95% CI）與 Q-Q 圖，註明 CI 用 t 臨界值。

- [ ] Lab 1: A descriptive-statistics table for the two groups (mean, SD, median, IQR, 95% CI) and Q-Q plots, noting that the CI uses the t critical value.
- [ ] Lab 1：單樣本、Welch 獨立、配對三種 t 檢定，各附效應量與 CI，不只 p 值。

- [ ] Lab 1: The three t-tests — one-sample, Welch independent, and paired — each with an effect size and CI, not only a p-value.
- [ ] Lab 2：ANOVA 表（SS、df、MS、F、p、η²）與 Tukey HSD 結果，解釋多重比較修正。

- [ ] Lab 2: An ANOVA table (SS, df, MS, F, p, η²) and the Tukey HSD results, explaining the multiple-comparison correction.
- [ ] Lab 2：兩因素 ANOVA 交互作用圖，以 cell 平均解讀，不濫報主效應。

- [ ] Lab 2: A two-factor ANOVA interaction plot, interpreted using cell means without over-reporting main effects.
- [ ] Lab 3：多元迴歸係數表、R² 與 adjusted R²、殘差診斷圖與 Breusch-Pagan 結果。

- [ ] Lab 3: A multiple-regression coefficient table, R² and adjusted R², residual diagnostic plots, and the Breusch-Pagan result.
- [ ] Lab 3：以 Δ = 5、σ = 12 計算 power 0.80/0.90/0.95 的 n，並加上 10% 脫落膨脹。

- [ ] Lab 3: Using Δ = 5 and σ = 12, calculate n for power 0.80/0.90/0.95, and add 10% dropout inflation.
- [ ] 全份報告：每項結論同時寫效應大小、CI 與臨床意義，避免「顯著即重要」。

- [ ] The full report: every conclusion states the effect size, the CI, and the clinical meaning together, avoiding “significant means important”.

## References 參考文獻

- Student 1908. The probable error of a mean. *Biometrika*.
- Fisher 1925. *Statistical Methods for Research Workers*.
- Welch 1947. The generalization of Student's problem. *Biometrika*.
- Tukey 1949. Comparing individual means in the analysis of variance. *Biometrics*.
- Kruskal 1952; Wallis 1952. Use of ranks in one-criterion variance analysis. *JASA*.
- Shapiro 1965; Wilk 1965. An analysis of variance test for normality. *Biometrika*.
- Cohen 1988. *Statistical Power Analysis for the Behavioral Sciences*, 2nd ed.
- Benjamini 1995; Hochberg 1995. Controlling the false discovery rate. *JRSS-B*.
- Ioannidis 2005. Why most published research findings are false. *PLoS Medicine*.
- Wasserstein 2016; Lazar 2016. The ASA statement on p-values. *The American Statistician*.

**Maintainer**：BME Bootcamp | **Week 10** | **BMED3603: Biostatistics**
