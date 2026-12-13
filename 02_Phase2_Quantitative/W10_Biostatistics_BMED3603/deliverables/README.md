# Week 10 Deliverables — Biostatistics (BMED3603) 生物統計學作業指南

> 本週不是背公式，而是學會把臨床數據變成可辯護的結論：先描述、再檢定、後設計。
> This week is not about memorising formulae; it is about turning clinical data into
> defensible conclusions: describe first, test second, design third.
> 課程身份：BMED3603 Biostatistics，Phase 2 Quantitative，Week 10。
> 所有作業以收縮壓 systolic blood pressure (SBP, mmHg) 為主線結局。

## 本週交付總覽 Deliverables at a Glance

| 交付 | 類型 Type | 分數 Marks | 截止 Deadline | 形式 Format |
|---|---|---:|---|---|
| Deliverable 1 統計分析報告 | Data analysis report | 50 | Week 10 星期日 23:59 HKT | PDF + .ipynb |
| Deliverable 2 臨床試驗設計 | Study design + power analysis | 40 | End of Week 10 | 2-page SAP 統計分析計劃 |
| Deliverable 3 迴歸建模挑戰 | Regression modelling challenge (bonus) | Bonus 5 | End of Week 10 | Notebook + model summary |

提交命名 Submission naming：`[StudentID]_W10_[DeliverableName].[ext]`。
所有程式碼必須可重現 reproducible：固定 random seed、記錄套件版本、由原始 CSV 一鍵重跑。
評分核心不是 p 值是否小於 0.05，而是假設、效應量、信賴區間與臨床解釋是否一致。

```mermaid
flowchart TD
    A[原始臨床數據 Raw data] --> B[描述統計 Descriptive]
    B --> C[假設檢查 Assumptions]
    C --> D[假設檢定 Hypothesis tests]
    D --> E[ANOVA 與事後比較]
    E --> F[臨床解釋 Interpretation]
    F --> G[試驗設計 Trial design]
    G --> H[功效與樣本量 Power]
```

## 中英對照術語表 Terminology Table

| 中文 | English | 符號 Symbol | 本週用法 Use this week |
|---|---|---|---|
| 收縮壓 | systolic blood pressure | SBP | 主要結局 primary outcome，單位 mmHg |
| 均值 | mean | $\bar{x}$ | 集中趨勢，受極端值影響 |
| 標準差 | standard deviation | $s$ 或 SD | 個體間離散程度 |
| 標準誤 | standard error | SE | 均值估計的不確定性 |
| 中位數 | median | $M$ | 偏態分佈的中心 |
| 四分位距 | interquartile range | IQR | Q3 減 Q1，穩健離散度 |
| 信賴區間 | confidence interval | CI | 與真實參數相容的範圍 |
| 虛無假設 | null hypothesis | $H_0$ | 無效應或無差異的基準 |
| 對立假設 | alternative hypothesis | $H_1$ | 研究者主張的效應方向 |
| 顯著水準 | significance level | $\alpha$ | 第一型錯誤率上限，通常 0.05 |
| 檢定力／功效 | statistical power | $1-\beta$ | 真有效應時偵測到的機率 |
| 效應量 | effect size | $d$, $\eta^2$ | 差異大小的標準化尺度 |
| 變異數分析 | analysis of variance | ANOVA | 三組或以上均值比較 |
| 事後檢定 | post-hoc test | Tukey HSD | 定位哪兩組不同 |
| 變異數同質性 | homogeneity of variance | Levene test | ANOVA 與 t 檢定假設 |
| 臨床有意義差異 | minimum clinically important difference | MCID | 值得治療的最小 SBP 降幅 |
| 統計分析計劃 | statistical analysis plan | SAP | 預先寫明的分析規則 |
| 缺失數據 | missing data | NA | 需說明處理與敏感性分析 |
| 多重比較 | multiple comparisons | FWER / FDR | 多次檢定的錯誤膨脹 |
| 殘差 | residual | $e_i$ | 觀測值減模型預測值 |

## Deliverable 1：統計分析報告 Statistical Analysis Report（50 分）

### 數據集 Dataset

模擬臨床數據 simulated clinical dataset 包含：

- 人口學 demographics：age 年齡、sex 性別、BMI 身體質量指數
- 生命徵象 vital signs：systolic BP 收縮壓、diastolic BP 舒張壓、heart rate 心率
- 化驗 lab results：cholesterol 膽固醇、fasting glucose 空腹血糖
- 治療分配 treatment assignment：Group A、Group B、Group C

動手前先做 data dictionary 數據字典：每個變量的單位、合理範圍、缺失編碼。
例如 SBP 寫成 1200 幾乎肯定是輸入錯誤 data entry error，而非高血壓危象；
SBP 為 0 則多半是缺失值被填零。先清理、留審計軌跡 audit trail，再分析。

### Part A — 描述統計 Descriptive Statistics（15 分）

1. 所有數值變量計算 mean、SD、median、IQR、range 與 95% CI。
2. 關鍵變量畫 histogram 直方圖並疊加 normal overlay 常態曲線。
3. 用 Shapiro-Wilk test 檢定常態性 normality（Shapiro 1965 的檢定法）。
4. 用 box plot 箱形圖比較三組 SBP 分佈。
5. 標記 outliers 離群值：原作業定義為距均值超過 3 SD 的值。

注意：3 SD 規則在偏態數據上會誤報。膽固醇與血糖常右偏 right-skewed，
此時 median 與 IQR 比 mean 與 SD 更誠實；報告兩者並解釋差異，
正是 Part A 拿滿分的關鍵。直方圖的 bin width 箱寬也要交代，
太寬會掩蓋雙峰 bimodality，太窄則只剩噪音。

均值的 95% 信賴區間為：

$$
\bar{x} \pm t_{0.975,\,n-1}\frac{s}{\sqrt{n}}
$$

其中 $\bar{x}$ 為樣本均值、$s$ 為樣本標準差、$n$ 為樣本量、
$t_{0.975,n-1}$ 為自由度 $n-1$ 的 t 分佈 97.5 百分位數。
數值例：$n=64$、$\bar{x}=128$ mmHg、$s=16$ mmHg，
SE $=16/\sqrt{64}=2$，$t\approx2.00$，95% CI 為 $128\pm4.0$，
即 124.0 至 132.0 mmHg。注意 CI 寬度隨 $\sqrt{n}$ 收縮，
樣本量變四倍，區間才減半——這是功效計算的根源。

### Part B — 假設檢定 Hypothesis Testing（20 分）

1. One-sample t-test 單樣本 t 檢定：平均 SBP 是否異於人群常模 120 mmHg。
2. Independent two-sample t-test 獨立雙樣本 t 檢定：Group A 與 B 的 SBP 差異。
3. Paired t-test 配對 t 檢定：治療前後 SBP 是否下降。
4. 每個檢定寫明 $H_0/H_1$、t 統計量、p 值、95% CI 與 Cohen's $d$。
5. 以臨床語言解釋：降幅是否達到 MCID，而非只報「顯著／不顯著」。

雙樣本 t 統計量（Welch 版本，不假設等變異數）為：

$$
t=\frac{\bar{x}_A-\bar{x}_B}{\sqrt{s_A^2/n_A+s_B^2/n_B}}
$$

其中 $\bar{x}_A,\bar{x}_B$ 為兩組均值，$s_A,s_B$ 為兩組 SD，$n_A,n_B$ 為兩組人數。
數值例：A 組 $n=50$、均值 132、SD 15；B 組 $n=50$、均值 124、SD 14。
差異 8 mmHg，SE $=\sqrt{15^2/50+14^2/50}=\sqrt{8.42}\approx2.90$，
$t=8/2.90\approx2.76$，自由度約 97，雙尾 $p\approx0.007$。
95% CI 約為 $8\pm5.76$，即 2.24 至 13.76 mmHg——下限仍高於零，
且點估計 8 mmHg 超過常見 MCID 5 mmHg，臨床上值得重視。

效應量 Cohen's $d$（Cohen 1988）把差異標準化：

$$
d=\frac{\bar{x}_A-\bar{x}_B}{s_p},\qquad
s_p=\sqrt{\frac{(n_A-1)s_A^2+(n_B-1)s_B^2}{n_A+n_B-2}}
$$

其中 $s_p$ 為 pooled SD 合併標準差。上例 $s_p\approx14.5$，$d=8/14.5\approx0.55$，
屬中等效應 medium effect。$d$ 的好處是跨研究可比；
壞處是脫離臨床單位，所以必須與 mmHg 差異及 CI 並列報告。

配對檢定的巧妙在於先算每人差值 $d_i=$ 治療後減治療前，
再對差值做單樣本檢定，個體間的基線差異被自動消去。
若前後相關係數 $\rho=0.7$、每時點 SD 均為 15，
差值 SD $=15\sqrt{2(1-0.7)}\approx11.6$，比獨立設計的 $\sqrt{15^2+15^2}\approx21.2$ 小得多，
同樣人數功效大增——這正是 crossover 交叉設計受歡迎的原因。

### Part C — ANOVA 變異數分析（15 分）

1. One-way ANOVA 比較三組 SBP 均值。
2. 計算 $\eta^2$ 與 $\omega^2$ 效應量。
3. Post-hoc Tukey HSD 定位哪幾組不同（Tukey 1949）。
4. 驗證假設：每組常態性、Levene's test 變異數同質性（Levene 1960）。
5. 假設違反時改用 Kruskal-Wallis test 並報告（Kruskal 1952 的秩檢定）。

ANOVA 的 F 統計量是組間變異與組內變異之比：

$$
F=\frac{MS_{\text{between}}}{MS_{\text{within}}}
=\frac{SS_{\text{between}}/(k-1)}{SS_{\text{within}}/(N-k)},\qquad
\eta^2=\frac{SS_{\text{between}}}{SS_{\text{total}}}
$$

其中 $k$ 為組數、$N$ 為總人數、$SS$ 為平方和 sum of squares、$MS$ 為均方。
數值例：三組各 40 人，均值 135、128、124 mmHg，組內 SD 均為 14。
總均值 129，$SS_{\text{between}}=40[(6)^2+(-1)^2+(-5)^2]=40\times62=2480$，
$MS_{\text{between}}=2480/2=1240$，$MS_{\text{within}}=14^2=196$，
$F=1240/196\approx6.33$，自由度 (2, 117)，$p\approx0.003$。
$SS_{\text{within}}=117\times196=22932$，
$\eta^2=2480/(2480+22932)\approx0.098$，即治療分組解釋約 9.8% 的 SBP 變異。
$\omega^2$ 會再扣掉抽樣噪音的膨脹，約 0.082，更接近真實解釋力。

Tukey HSD 同時控制 family-wise error rate 家族錯誤率：
三組共 3 個兩兩比較，若各用 $\alpha=0.05$ 不校正，
至少一次假陽性的機率約 $1-0.95^3\approx14.3\%$，接近三倍膨脹。
先做 omnibus ANOVA 再做 Tukey，是本作業要求的紀律。

### 可重現程式骨架 Reproducible Code Skeleton

以下片段只作說明 explain-only，交作業時在自己的 notebook 執行並貼上輸出：

```python
import numpy as np
import pandas as pd
from scipy import stats

rng = np.random.default_rng(3603)          # 固定種子，保證可重現
df = pd.read_csv("w10_clinical.csv")       # 模擬臨床數據
sbp = df["sbp"].dropna()

# Part A: 描述統計 + Shapiro-Wilk 常態檢定
print(sbp.describe())
print("95% CI:", stats.t.interval(0.95, len(sbp) - 1,
      loc=sbp.mean(), scale=stats.sem(sbp)))
print("Shapiro-Wilk:", stats.shapiro(sbp))

# Part B: 三種 t 檢定（Welch 版不假設等變異數）
print(stats.ttest_1samp(sbp, 120))                       # 對常模 120
a = df.loc[df.group == "A", "sbp"]; b = df.loc[df.group == "B", "sbp"]
print(stats.ttest_ind(a, b, equal_var=False))            # A vs B
print(stats.ttest_rel(df["sbp_post"], df["sbp_pre"]))    # 治療前後配對

# Part C: ANOVA + Levene + Kruskal-Wallis 後備
groups = [g["sbp"].dropna() for _, g in df.groupby("group")]
print(stats.f_oneway(*groups), stats.levene(*groups))
print(stats.kruskal(*groups))
```

逐行要點：`dropna` 前先報告缺失比例，默默刪行會引入偏差；
`equal_var=False` 是 Welch 修正，現代實務的預設選擇；
配對檢定傳入順序決定差值正負號，報告時必須寫明方向。

### Deliverable 1 評分清單 Rubric Checklist

- [ ] Part A 描述統計完整且附 CI（15 分）
- [ ] Part B 三個 t 檢定附效應量與臨床解釋（20 分）
- [ ] Part C ANOVA + Tukey + 假設檢查，必要時 Kruskal-Wallis（15 分）
- [ ] 合計 Total：50 分；PDF 與 .ipynb 數字一致

## Deliverable 2：臨床試驗設計 Clinical Trial Design（40 分）

任務：設計試驗比較新降壓藥與標準治療 standard treatment。

### 試驗設計 Trial Design（10 分）

- 設計型式：parallel group 平行組、crossover 交叉或 cluster 整群，並說明理由。
- 主要結局 primary outcome：SBP 自基線的變化 change from baseline。
- 納入／排除標準 inclusion/exclusion criteria：例如基線 SBP 140–179 mmHg、
  排除繼發性高血壓、懷孕、嚴重腎功能不全者。
- 隨機化 randomisation 與盲法 blinding：分配隱藏 allocation concealment 如何落實。
- 樣本量計算 sample size 附完整 justification 理由。

平行組設計簡單、無 carry-over 殘留效應，適合降壓藥長期效應；
交叉設計每人做自己對照、樣本量小，但藥效殘留與時期效應 period effect
會污染第二期；整群設計適合診所層級干預，但需校正 intracluster correlation
組內相關，設計效應 design effect 會放大所需人數。

### 統計分析計劃 Statistical Analysis Plan（10 分）

- 主要分析 primary analysis：t 檢定還是 ANOVA？兩臂用 t 檢定或
  ANCOVA 共變數分析（以基線 SBP 為共變量，功效通常更高）。
- 次要分析 secondary analyses：亞組 subgroup、迴歸調整 regression adjustment。
- 缺失數據處理：intention-to-treat 意向治療原則、multiple imputation 多重插補。
- 多重比較校正：主要結局只有一個，次要結局用 Holm 或 Benjamini-Hochberg 方法。

### 功效分析 Power Analysis（10 分）

每組樣本量公式（雙臂、等分配、雙尾檢定）為：

$$
n=\frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2\sigma^2}{\Delta^2}
$$

其中 $\Delta$ 為 MCID 臨床有意義差異、$\sigma$ 為 SBP 變化量 SD、
$z_{1-\alpha/2}$ 與 $z_{1-\beta}$ 為標準常態分位數。
數值例：$\Delta=5$ mmHg、$\sigma=12$ mmHg、$\alpha=0.05$、功效 80%，
$z$ 值為 1.96 與 0.84，$n=2(2.80)^2(144)/25\approx90.3$，
即每組 91 人、共 182 人；預留 10% 流失 dropout 需招募約 202 人。
功效升至 90% 時 $z_{1-\beta}=1.28$，$n=2(3.24)^2(144)/25\approx120.9$，
每組 121 人，多三分之一。若真實 $\sigma$ 是 15 而非 12，
$n$ 按 $\sigma^2$ 放大 $(15/12)^2=1.56$ 倍——敏感性分析 sensitivity analysis
正是要把這種「假設錯了怎麼辦」量化給評審看。

### 報告 Report（10 分）

2 頁 SAP：假設、樣本量、功效、分析方法，數字前後一致。
常見扣分：MCID 沒引用臨床理由、功效只寫 80% 卻不給 $\Delta$ 與 $\sigma$、
缺失數據只寫「刪除」二字。每一項都要有數字與理由。

### Deliverable 2 評分清單 Rubric Checklist

- [ ] 試驗設計附 justification（10 分）
- [ ] 統計分析計劃完整（10 分）
- [ ] 功效分析附計算與敏感性分析（10 分）
- [ ] 2 頁書面報告（10 分）；合計 Total：40 分

## Deliverable 3：迴歸建模挑戰 Regression Modelling Challenge（Bonus 5 分）

用提供的數據建立最佳臨床結局預測模型。評判準則 criteria：
$R^2$、adjusted $R^2$ 調整後決定係數、residual diagnostics 殘差診斷、
clinical interpretability 臨床可解釋性。最佳模型加 bonus 5 分。

多元線性迴歸模型為：

$$
y_i=\beta_0+\beta_1 x_{i1}+\beta_2 x_{i2}+\cdots+\beta_p x_{ip}+\varepsilon_i,
\qquad
R^2=1-\frac{SS_{\text{residual}}}{SS_{\text{total}}}
$$

其中 $y_i$ 為第 $i$ 人 SBP、$x_{ij}$ 為預測變量（年齡、BMI、膽固醇等）、
$\beta_j$ 為偏迴歸係數、$\varepsilon_i$ 為誤差項。
數值例：以 age、BMI、cholesterol 預測 SBP 得 $R^2=0.42$，
$n=180$、$p=3$ 時 adjusted $R^2=1-(1-0.42)(179)/(176)\approx0.410$。
若再塞入 20 個噪音變量，$R^2$ 只升至 0.45 但 adjusted $R^2$ 跌至約 0.38，
顯示過擬合 overfitting。殘差圖要檢查線性、同變異與常態性；
係數解釋要帶單位，例如「BMI 每高 1 kg/m²，SBP 平均高 0.8 mmHg（調整年齡與膽固醇後）」。

```mermaid
mindmap
  root((W10 生物統計))
    描述統計
      均值與中位數
      信賴區間
      常態檢定
    假設檢定
      t 檢定
      ANOVA
      效應量
    試驗設計
      隨機化
      功效分析
      樣本量
    迴歸模型
      R 平方
      殘差診斷
      可解釋性
```


## 5 個核心心智模型 Five Core Mental Models

### 模型 1：抽樣分佈——不確定性有形狀 Sampling Distribution

- 學者 Scholar：Fisher 1925 在《Statistical Methods for Research Workers》
  系統化標準誤與顯著性檢定。
- 機制 Mechanism：樣本均值本身是隨機變量；重複抽樣時均值圍繞真實
  $\mu$ 呈常態散佈，散佈寬度 SE $=\sigma/\sqrt{n}$。
- BME 應用：血壓計驗證研究中，100 人平均誤差 1.2 mmHg、SD 6 mmHg，
  SE $=0.6$，95% CI 約 0.0 至 2.4 mmHg，剛好壓在可接受偏差邊界，
  必須報告 CI 而非只報點估計。
- 具體數字：$n$ 由 25 增至 100，SE 由 $\sigma/5$ 降至 $\sigma/10$，減半。

### 模型 2：信號對噪音——t 與 F 都是比值 Signal-to-Noise Ratio

- 學者 Scholar：Gosset 1908 以筆名 Student 發表 t 分佈，
  解決小樣本下 $\sigma$ 未知的問題。
- 機制 Mechanism：t $=$ 觀測差異除以差異的標準誤；
  F $=$ 組間變異除以組內變異。分子是信號，分母是噪音。
- BME 應用：新降壓藥降 8 mmHg、SE 2.9，t $=2.76$；
  若儀器噪音使 SE 翻倍至 5.8，同樣療效 t 只剩 1.38，不再顯著。
  改善量測精度與增加人數同樣能提升檢定力。
- 具體數字：差異固定 5 mmHg，SD 由 10 降至 8，所需 $n$ 降約 36%。

### 模型 3：錯誤率的長期主義——$\alpha$、$\beta$ 與功效 Error Rates

- 學者 Scholar：Neyman 1933 與 Pearson 合作建立假設檢定的
  錯誤率框架，定義第一型與第二型錯誤。
- 機制 Mechanism：$\alpha$ 是 $H_0$ 為真時誤報的長期比例；
  功效 $1-\beta$ 是真有效應時偵測到的長期比例，兩者由 $\Delta$、
  $\sigma$、$n$ 共同決定，改一個牽動全部。
- BME 應用：植入式感測器警報閾值設定就是 $\alpha/\beta$ 取捨：
  太敏感天天假警報 alarm fatigue，太遲鈍漏掉真事件。
- 具體數字：$\alpha=0.05$、功效 80%、$\Delta=5$、$\sigma=12$
  需每組 91 人；功效 90% 需每組 121 人。

### 模型 4：效應量優先於 p 值 Effect Size over p-value

- 學者 Scholar：Cohen 1988 的《Statistical Power Analysis》
  給出 $d$、$\eta^2$ 等效應量的慣例尺度。
- 機制 Mechanism：p 值混合了效應大小與樣本量；$n$ 夠大時
  0.3 mmHg 的無意義差異也能「顯著」。效應量與 CI 分開回答
  「多大」與「多確定」兩個問題。
- BME 應用：可穿戴裝置研究 $n=20000$，步數差異 $p<0.001$
  但 $d=0.04$，臨床上毫無意義；報告必須同時給兩者。
- 具體數字：$d=0.2$ 小、$0.5$ 中、$0.8$ 大只是慣例，
  SBP 降 5 mmHg 對應 $\sigma=12$ 時 $d\approx0.42$，已具臨床價值。

### 模型 5：設計先於分析——隨機化買到因果 Design before Analysis

- 學者 Scholar：Fisher 1935 在《The Design of Experiments》
  提出隨機化、重複與區組三大原則。
- 機制 Mechanism：隨機分配使已知與未知混雜因子在期望上平衡，
  差異才能歸因於治療；事後迴歸調整只能處理量到的混雜。
- BME 應用：比較兩種傷口敷料時，若重症患者全進新敷料組，
  再精密的模型也救不回選擇偏差 selection bias。
- 具體數字：基線 SBP 差 6 mmHg 的非隨機比較，
  可完全掩蓋真實 5 mmHg 的藥效，結論甚至反轉。

```mermaid
graph LR
    A[效應量 Delta] --> E[功效 Power]
    B[噪音 sigma] --> E
    C[樣本量 n] --> E
    D[顯著水準 alpha] --> E
    E --> F[設計決策 Design]
```

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：p 值該不該保留？Should p-values be abandoned?

- 正方（保留）：p 值是連續的證據尺度，配合 CI 與效應量能傳達
  與 $H_0$ 的相容程度；廢除只會換上另一個被誤用的門檻。
  Fisher 1925 本人視 p 為證據強度，而非自動決策開關。
- 反方（廢除或降級）：實務上 p $<0.05$ 被當成真理開關，
  造成發表偏差 publication bias 與 p-hacking 數據挖掘；
  應改報 CI、貝葉斯後驗或似然比。
- 含意 Implication：本作業要求 p、CI、效應量三者並列，
  正是折衷紀律——任何單一數字都不許單獨下結論。

### 分歧 2：常態性檢定要不要做？Test normality or just look?

- 正方（要檢定）：Shapiro 1965 的檢定客觀、可寫入 SAP、
  審稿人容易核查；小樣本時非常態會實質扭曲 t 檢定。
- 反方（看圖即可）：大樣本時 Shapiro-Wilk 對無害的輕微偏態
  也會顯著，小樣本時又檢不出嚴重偏態——檢定結果與實際風險脫節；
  Q-Q 圖加穩健方法（Welch、bootstrap）更誠實。
- 含意 Implication：Part A 要求做 Shapiro-Wilk，但報告要同時
  附直方圖與 Q-Q 圖，並說明 $n$ 對檢定結論的影響，
  不能寫「p 大於 0.05 所以數據常態」。

### 分歧 3：頻率學派還是貝葉斯？Frequentist or Bayesian trials?

- 正方（頻率學派）：錯誤率有長期保證、監管機構熟悉、
  設計時功效計算透明；Neyman 1933 的框架適合確證性試驗。
- 反方（貝葉斯）：可納入先驗證據 prior、直接回答
  「藥效大於 5 mmHg 的機率」，序貫監測更自然；
  Bayes 1763 的定理提供了更新信念的完整語言。
- 含意 Implication：Deliverable 2 採頻率學派功效設計，
  但 SAP 可加貝葉斯敏感性分析，展示結論對先驗的穩健程度，
  這是現代試驗報告的加分寫法。

```mermaid
sequenceDiagram
    participant R as 研究者 Researcher
    participant D as 數據 Data
    participant S as 統計學家 Statistician
    R->>S: 提出臨床問題 Question
    S->>R: 寫明 SAP 與樣本量
    R->>D: 隨機分組並收集 SBP
    D->>S: 鎖定數據庫 Database lock
    S->>R: 報告效應量與 CI
```

## 10 個深度問題 Ten Deep Questions

1. 95% CI 的「95%」到底指什麼？為什麼不能說「真實均值有 95% 機率落在區間內」？
2. p $=0.04$ 與 p $=0.06$ 的證據強度差多少？把 0.05 當生死線錯在哪？
3. 配對 t 檢定為何比獨立檢定功效高？前後相關 $\rho$ 為負時會怎樣？
4. ANOVA 顯著但 Tukey 全部不顯著，可能嗎？這說明什麼？
5. Shapiro-Wilk 在 $n=20$ 與 $n=2000$ 時各有什麼盲點？
6. 功效 80% 的試驗結果不顯著，能否結論「藥物無效」？該看什麼？
7. $\eta^2$ 與 $\omega^2$ 差在哪？為什麼 $\eta^2$ 系統性偏高？
8. 樣本量公式中 $\Delta$ 取 MCID 還是預期效應？取錯各有什麼後果？
9. 迴歸中 $R^2$ 上升但 adjusted $R^2$ 下降，代表什麼？該刪變量嗎？
10. 缺失數據直接刪除 complete-case 何時無偏、何時嚴重偏差？

```mermaid
stateDiagram-v2
    [*] --> Design
    Design --> Recruit
    Recruit --> Randomise
    Randomise --> FollowUp
    FollowUp --> Analyse
    Analyse --> Report
    Report --> [*]
```


## Deep Dive 1 描述統計與信賴區間 Descriptive Statistics and Confidence Intervals

中文要點：描述統計是分析的地基。mean 回答「平均在哪」，
SD 回答「個體多分散」，SE 回答「均值估得多準」，
三者混淆是初學者最常見的錯誤——把 SD 除以 $\sqrt{n}$ 誤報成 SD，
會讓數據看起來精確十倍。英文術語：central tendency 集中趨勢、
dispersion 離散程度、precision 精確度。

推導 Derivation：由中央極限定理 central limit theorem，
$\bar{x}$ 近似服從均值 $\mu$、SD 為 $\sigma/\sqrt{n}$ 的常態分佈；
$\sigma$ 未知以 $s$ 代替並用 t 分佈校正小樣本的額外不確定性，
得到前文 CI 公式。Gosset 1908 的 t 分佈尾巴比常態厚，
$n$ 越小校正越大：$n=10$ 時 $t_{0.975,9}=2.26$，
比 1.96 寬 15%；$n=100$ 時 1.98，幾乎回到常態。

真實案例 Real case：血壓計臨床驗證通常要求平均偏差在
$\pm5$ mmHg 內、SD 不超過 8 mmHg。某裝置 85 人驗證得
平均誤差 2.1 mmHg、SD 7.5，SE $=0.81$，95% CI 為 0.5 至 3.7，
整段落在可接受範圍內，結論穩健；若只報「平均誤差 2.1」，
審查者無法判斷這是精確估計還是僥倖。

## Deep Dive 2 t 檢定家族 The t-test Family

中文要點：三種 t 檢定其實是同一個公式換分子分母：
單樣本比常模、獨立雙樣本比兩組、配對先做差值再比零。
選錯檢定的代價是功效流失或錯誤率失控——把配對數據當獨立分析，
等於主動丟棄個體內相關帶來的精度。

推導 Derivation：配對差值變異數
$\text{Var}(d)=\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2$。
$\sigma_1=\sigma_2=15$、$\rho=0.7$ 時差值 SD 約 11.6；
$\rho=0$ 時回到 21.2，與獨立設計相同；
$\rho$ 為負（罕見，如補償性生理反應）時配對反而更差。
數值例：30 人治療前後平均降 6 mmHg、差值 SD 11.6，
SE $=11.6/\sqrt{30}\approx2.12$，t $=6/2.12\approx2.83$，
自由度 29，$p\approx0.008$，95% CI 約 1.7 至 10.3 mmHg。

真實案例 Real case：降壓藥早期 II 期試驗常用交叉設計，
每位患者輪流服新藥與安慰劑，個體內比較使 24 人達到
平行組 60 人的功效；代價是必須洗脫期 washout 排除殘留效應，
並在模型中檢查 period effect 時期效應。

## Deep Dive 3 ANOVA、Tukey 與非參數後備 ANOVA and Its Fallbacks

中文要點：ANOVA 把總變異拆成組間與組內，
F 大代表組間差異超出隨機噪音能解釋的程度。
它只回答「至少一組不同」，定位差異要靠 Tukey HSD
這類控制家族錯誤率的事後方法（Tukey 1949）。
假設不成立時，Kruskal 1952 的秩方法比較的是分佈位置而非均值。

推導 Derivation：前文例子 $F=6.33$、$\eta^2\approx0.098$。
Tukey 的臨界差異 HSD $=q\sqrt{MS_{\text{within}}/n}$，
$k=3$、自由度 117 時 $q\approx3.36$，
HSD $=3.36\sqrt{196/40}\approx7.44$ mmHg。
組均值差：A-B $=7$、A-C $=11$、B-C $=4$，
只有 A-C 超過 7.44 達顯著——ANOVA 顯著但多數兩兩比較不顯著，
正是效應集中在一對組別的典型圖案。

真實案例 Real case：三種透析膜的清除率比較中，
ANOVA 顯著但 Tukey 只分出最高與最低兩組，
中間組與兩者都不顯著；正確結論是「證據只支持極端兩組有別」，
而非把三組硬排成一二三名。Levene 1960 的檢定若顯示變異數
相差數倍，應改用 Welch ANOVA 或 Kruskal-Wallis 並說明。

```mermaid
classDiagram
    class Trial {
        +primaryOutcome SBP
        +randomise()
        +analyse()
    }
    class Arm {
        +n
        +mean
        +sd
    }
    class SAP {
        +alpha
        +power
        +missingDataPlan
    }
    Trial --> Arm
    Trial --> SAP
```

## Deep Dive 4 功效、樣本量與 MCID Power and Sample Size

中文要點：功效分析是設計階段的誠實契約：
先定 MCID（臨床上值得的最小差異），再算需要多少人
才能以 80% 或 90% 機率偵測到它。把 $\Delta$ 定得比 MCID 大
來縮小樣本量，是把試驗設計成「只看得見奇蹟」的自欺。

推導 Derivation：由檢定統計量在 $H_1$ 下的位移
$\Delta/(\sigma\sqrt{2/n})$ 必須達到
$z_{1-\alpha/2}+z_{1-\beta}$，解出前文 $n$ 公式。
敏感性表 sensitivity table 應列 $\sigma=10,12,15$ 與
$\Delta=4,5,6$ 的九格 $n$：$\Delta=4$、$\sigma=15$ 時
$n=2(2.80)^2(225)/16\approx221$ 人每組，
是基準情境 91 人的 2.4 倍。預算與招募期都該按悲觀格規劃。

真實案例 Real case：大型降壓試驗常以心血管事件而非 SBP 為結局，
事件率低使 $n$ 膨脹至數千人；本作業用連續型 SBP 結局，
百人規模即可，這正是替代結局 surrogate outcome 的效率誘惑
與效度風險——血壓降了，不等於中風少了，報告要承認這條界線。

## Deep Dive 5 迴歸建模與殘差診斷 Regression and Residual Diagnostics

中文要點：迴歸回答「調整其他變量後，某因子與結局的關聯」。
係數 $\beta_j$ 的單位是「$x_j$ 每增一單位、$y$ 的平均變化」，
報告時必須帶單位與 CI。$R^2$ 是解釋變異比例，
adjusted $R^2$ 按變量數罰分，兩者背離就是過擬合警號。

推導 Derivation：最小平方法 ordinary least squares
最小化 $\sum e_i^2$。殘差診斷三圖：殘差對擬合值看線性與同變異、
Q-Q 圖看常態性、槓桿值 leverage 看影響點 influential points。
數值例：age、BMI、cholesterol 預測 SBP，$R^2=0.42$；
BMI 係數 0.8 mmHg 每 kg/m²、SE 0.15，t $\approx5.3$，
95% CI 0.5 至 1.1。若殘差呈漏斗形 funnel shape，
表示高 SBP 者變異更大，應考慮對數轉換或穩健標準誤。

真實案例 Real case：Framingham 心臟研究以迴歸建立
心血管風險評分，係數被轉成臨床計分表；
其成功不在 $R^2$ 多高，而在外部驗證 external validation
顯示校準 calibration 良好。本作業的 bonus 模型同理：
留出驗證集 hold-out validation 比訓練集 $R^2$ 更能證明實力。

```mermaid
flowchart LR
    A[候選變量 Candidates] --> B[擬合模型 Fit]
    B --> C[殘差診斷 Diagnostics]
    C --> D{假設成立 Assumptions}
    D -->|是 Yes| E[報告係數與 CI]
    D -->|否 No| F[轉換或穩健方法]
    F --> B
```


## 詳解 1 信賴區間的正確解釋 Interpreting a Confidence Interval

95% 指的是程序 procedure 的長期覆蓋率：
若重複抽樣無數次、每次用同一公式造區間，約 95% 的區間
會罩住固定的真實 $\mu$。單一已算出的區間要麼罩住、要麼沒有，
機率是 0 或 1，所以「$\mu$ 有 95% 機率在此區間」在頻率學派不成立。
正確寫法：「95% CI 為 124.0 至 132.0 mmHg，與數據相容的
真實均值範圍大致在此」。貝葉斯 credible interval 可信區間
才支持機率陳述，但那需要先驗，兩者不可混寫。

## 詳解 2 p 值的連續性 p-values Are Continuous

p $=0.04$ 與 0.06 的證據強度幾乎相同：
換算成 z 值約 2.05 對 1.88，似然比相差不到兩倍。
把 0.05 當生死線，會讓「降 5.1 mmHg、p $=0.049$」與
「降 5.0 mmHg、p $=0.051$」得到相反結論，荒謬且鼓勵
事後操弄分析去跨線。正確做法：報告精確 p 值、效應量與 CI，
讓讀者看見證據是漸變的；決策門檻只屬於監管與設計階段的
$\alpha$ 預先承諾，不屬於科學解釋本身。

## 詳解 3 配對設計的功效來源 Why Pairing Gains Power

關鍵在差值變異數公式中的 $-2\rho\sigma_1\sigma_2$ 項：
同一人的前後 SBP 高度相關（$\rho\approx0.7$），
基線高的人治療後仍偏高，差值卻穩定，噪音被相關性抵消。
$\sigma=15$ 時差值 SD 由獨立設計的 21.2 降至 11.6，
等效樣本量放大约 $(21.2/11.6)^2\approx3.3$ 倍。
若 $\rho$ 為負（前高後低的補償反應），差值 SD 反而大於 21.2，
配對有害；實務上生理量測 $\rho$ 多為正，但報告應附上實際 $\rho$。

## 詳解 4 ANOVA 顯著而 Tukey 全不顯著 Omnibus versus Pairwise

完全可能。ANOVA 匯集所有組間差異的證據，
Tukey 則為控制家族錯誤率把每對比較的門檻抬高，
且只用該對的差異。例：四組均值 130、130、136、136，
整體 F 顯著，但任一對差異 6 mmHg 未過 Tukey 臨界值 6.5。
這說明效應圖案是「兩簇」而非單對差異；
應報告均值圖案與 CI，並考慮預先計劃的對比 contrast
（前兩組對後兩組），而非宣稱「ANOVA 錯了」。

## 詳解 5 Shapiro-Wilk 的雙重盲點 Normality Testing Pitfalls

$n=20$ 時檢定力低：即使數據明顯右偏，p 仍常大於 0.05，
「不顯著」只是「看不出來」，不是「證明常態」。
$n=2000$ 時檢定力過高：偏度 0.1 這種對 t 檢定毫無影響的
輕微偏離也會 p $<0.001$。加上中央極限定理，
大樣本均值的抽樣分佈本就近常態，原始數據非常態未必有礙。
正解：看直方圖與 Q-Q 圖判斷偏離程度與型態，
小樣本且嚴重偏態時用對數轉換、秩檢定或 bootstrap，
並在報告寫明判斷理由，而非只貼 Shapiro-Wilk 的 p 值。

## 詳解 6 不顯著不等於無效 Absence of Evidence

功效 80% 表示真有效應 $\Delta=5$ 時仍有 20% 機率不顯著，
所以不顯著結果有兩種解讀：藥真的沒用，或試驗沒看清。
分辨靠 CI：若差異估計 1 mmHg、95% CI 為 -2 至 4，
整段低於 MCID 5，可結論「排除臨床有意義效應」；
若 CI 為 -3 至 9，則與無效及大效應都相容，
結論只能是「證據不足 inconclusive」，需要更大試驗。
把後者寫成「藥物無效」是文獻中最常見的誤讀之一。

## 詳解 7 $\eta^2$ 為何偏高 Bias in Eta-squared

$\eta^2=SS_{\text{between}}/SS_{\text{total}}$ 在樣本中
永遠為正：即使三組真實均值相同，抽樣噪音也會造出
組間平方和，期望值約 $(k-1)/(N-1)$。
$N=120$、$k=3$ 時純噪音的 $\eta^2$ 期望約 0.017。
$\omega^2$ 扣掉這份噪音：
$\omega^2=(SS_{\text{between}}-(k-1)MS_{\text{within}})/
(SS_{\text{total}}+MS_{\text{within}})$，
前文例子由 0.098 修正至約 0.082。
小樣本時差距更大，報告兩者並以 $\omega^2$ 為主要解釋。

## 詳解 8 $\Delta$ 的選擇 Choosing the Target Difference

$\Delta$ 應取 MCID——小到再小就不值得治療的差異——
而非樂觀的預期效應。若預期降 8 mmHg 就用 $\Delta=8$ 算 $n$，
真實效應只有 5（仍具臨床價值）時功效會崩跌：
$n$ 按 $1/\Delta^2$ 縮放，用 8 算的人數只有用 5 算的
$(5/8)^2\approx39\%$，功效由 80% 跌至約 42%。
反之 $\Delta$ 定得比 MCID 還小，會招募過多人、
浪費資源並讓受試者承擔不必要的試驗負擔。
SAP 要引用文獻或臨床共識為 MCID 背書。

## 詳解 9 $R^2$ 與 adjusted $R^2$ 背離 Overfitting Signal

新增變量永遠不會降低訓練集 $R^2$，哪怕變量是純噪音，
因為最小平方法總能用它多擬合一點隨機波動。
adjusted $R^2$ 以自由度罰分：新變量帶來的 $R^2$ 增幅
若小於罰分，adjusted $R^2$ 下降，提示該變量不值得保留。
前文例：3 變量 $R^2=0.42$、adjusted 約 0.410；
塞入 20 個噪音變量後 $R^2=0.45$、adjusted 跌至約 0.38。
但刪變量不能只看數字：臨床上重要的混雜因子即使不顯著
也應保留，否則係數偏差；用交叉驗證 cross-validation
評估預測表現，用臨床知識決定調整集，兩者分工。

## 詳解 10 完整病例分析的偏差 Complete-case Bias

直接刪除缺失者 complete-case analysis 無偏的條件很嚴：
缺失必須與結局及所有變量完全無關（MCAR 完全隨機缺失），
例如試管隨機破裂。若缺失與已觀測變量有關（MAR），
如高齡者較常缺席覆診，刪除會扭曲年齡分佈；
若與未觀測的結局本身有關（MNAR），如血壓失控者退出試驗，
刪除會系統性高估療效——這是降壓試驗最危險的缺失型態。
正解：報告各組缺失率與原因、採 intention-to-treat 原則、
以 multiple imputation 多重插補為主要處理，
再以 tipping-point 分析檢查結論對缺失假設的敏感程度。

## 提交前最終檢查 Final Submission Checklist

- [ ] 檔名符合 `[StudentID]_W10_[DeliverableName].[ext]`
- [ ] PDF 與 .ipynb 的每個數字一致，notebook 可由上而下重跑
- [ ] 每個檢定齊備 $H_0/H_1$、統計量、p 值、95% CI、效應量
- [ ] 圖表有標題、軸標籤與單位（mmHg），直方圖註明箱寬
- [ ] ANOVA 附 Levene 與常態檢查，違反時附 Kruskal-Wallis
- [ ] SAP 的 $\Delta$、$\sigma$、$\alpha$、功效與 $n$ 前後一致
- [ ] 敏感性分析涵蓋 $\sigma$ 偏大與流失率偏高情境
- [ ] 迴歸模型附 adjusted $R^2$、殘差圖與係數臨床解釋
- [ ] 結論以臨床語言書寫，區分統計顯著與臨床有意義

**Maintainer**: BME Bootcamp Agent | **Week 10** | **BMED3603: Biostatistics**
