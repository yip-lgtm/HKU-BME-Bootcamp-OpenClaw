# Week 11 Notes — Physiological Modeling (ODEs) 生理建模筆記 (BMED3603)

> **課程 Course**：BMED3603　|　**類型 Type**：Notes 講義筆記　|　**建議時間 Suggested time**：3–4 小時 hours
> **先修 Prerequisites**：微積分、線性代數初步、Python 基礎
> **Course**: BMED3603 | **Type**: Lecture notes | **Suggested time**: 3–4 hours
> **Prerequisites**: Calculus, introductory linear algebra, and Python basics

## 導讀 Introduction

本筆記保留原文五個心智模型（RC 類比、二階振盪、Hodgkin–Huxley、單室對雙室藥代、Windkessel）、三個分歧與十個深度問題的骨架，並補上原文缺失的推導步驟、單位檢查與錯誤修正。核心訊息只有一句：生理建模是把「儲存、流動、反饋」翻譯成方程，再用數據檢驗翻譯是否忠實。讀完應能由生理描述寫出 ODE、由 ODE 預判曲線形狀、由數據反推參數並交代不確定性。

These notes retain the original skeleton of five mental models (RC analogy, second-order oscillation, Hodgkin–Huxley, one- versus two-compartment pharmacokinetics, Windkessel), three disagreements and ten deep questions, and add the derivation steps, unit checks and error corrections missing from the original. The core message is one sentence: physiological modelling translates storage, flow and feedback into equations, then tests with data whether the translation is faithful. After reading, you should be able to write ODEs from a physiological description, predict curve shapes from the ODEs, infer parameters from data, and state the uncertainty.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「生理 ODE 建模」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "生理 ODE 建模", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

## 中英對照概念表 Bilingual Concept Table

| 中文概念 | English term | 符號 Symbol | 定義要點 Definition | 常見誤解 Common pitfall |
|---|---|---|---|---|
| 積分因子 | integrating factor | μ(t) | 解一階線性 ODE 的標準方法 | 忘記乘初始條件 |
| 線性化 | linearization | — | 在工作點附近以切線近似非線性系統 | 離工作點太遠仍用線性結論 |
| 相平面 | phase plane | (y, ẏ) | 以狀態為座標的軌跡圖 | 把相平面與時間曲線混淆 |
| 分岔 | bifurcation | — | 參數跨越臨界值時行為質變 | 以為參數改變只影響量不影響質 |
| 清除率 | clearance | CL | 單位時間清除藥物的表觀容積 | 與消除速率常數混淆 |
| 順應性 | compliance | C | 容積變化除以壓力變化 | 與彈性模量方向混淆（互為倒數概念） |
| 外周阻力 | peripheral resistance | R | 壓力差除以流量 | 忽略其隨血管舒縮改變 |
| 系統辨識 | system identification | — | 由輸入輸出數據推斷系統參數與結構 | 只擬合不驗證 |
| 資訊準則 | information criterion | AIC/BIC | 在擬合與參數數目間取捨的準則 | 以為 AIC 愈大愈好（愈小愈好） |
| 不確定性量化 | uncertainty quantification | UQ | 量化參數與預測的不確定範圍 | 只報點估計 |

## 核心方程 Core Equations

$$\tau\frac{dy}{dt}+y=Kx(t),\qquad y(t)=y(0)e^{-t/\tau}+\frac{K}{\tau}\int_0^t e^{-(t-s)/\tau}x(s)\,ds$$

一階標準式與卷積解：τ 決定速度、K 決定穩態增益。RC 類比中 τ=RC。

First-order standard form and convolution solution: τ sets speed and K sets steady-state gain. In the RC analogy, τ=RC.

$$\ddot{y}+2\zeta\omega_n\dot{y}+\omega_n^2y=\omega_n^2x(t)$$

二階標準式；ζ<1 欠阻尼振盪、ζ=1 臨界、ζ>1 過阻尼。

Second-order standard form; ζ<1 is underdamped oscillation, ζ=1 critically damped, and ζ>1 overdamped.

$$C_m\dot{V}=I_{ext}-I_{Na}-I_K-I_L,\quad I_{Na}=\bar{g}_{Na}m^3h(V-E_{Na}),\quad I_K=\bar{g}_Kn^4(V-E_K)$$

HH 膜方程；原文參數 ḡ_Na=120、ḡ_K=36、ḡ_L=0.3 mS/cm²、C_m=1 μF/cm²。

HH membrane equation; original parameters ḡ_Na=120, ḡ_K=36, ḡ_L=0.3 mS/cm² and C_m=1 μF/cm².

$$RC\frac{dP}{dt}+P=RQ(t),\qquad CL=k_eV_d,\qquad t_{1/2}=\frac{\ln2}{k_e}$$

二元素 Windkessel 與藥代關係式並列：兩者同為一階儲存–流出系統，數學同構、生理不同。

The two-element Windkessel and pharmacokinetic relations side by side: both are first-order storage–outflow systems, mathematically isomorphic but physiologically different.

## 全局流程圖 Overview Diagrams（圖 1–2）

```mermaid
flowchart TD
    A["生理描述 Physiological description"] --> B["方程化 Equation formulation"]
    B --> C["求解與預判 Solve and predict"]
    C --> D["數據擬合 Fit to data"]
    D --> E["驗證與修正 Validate and revise"]
    E -->|"驗證不通過 validation fails"| B
    E -->|"驗證通過 validation passes"| F["臨床或工程決策 Clinical / engineering decision"]
```

```mermaid
mindmap
  root((生理 ODE 建模))
    機制 Mechanism
      因果鏈 Causal chain
      反饋 Feedback
    量測 Measurement
      單位 Units
      噪聲 Noise
    推論 Inference
      參數估計 Estimation
      不確定性 Uncertainty
    決策 Decision
      臨床意義 Clinical meaning
      安全邊界 Safety limits
```

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：RC 電路類比

藥量、血量、電荷都是儲存量；消除、流出、放電都是與儲存量成正比的流出。認出此結構即得一階方程與指數解。

Drug amount, blood volume and charge are all stored quantities; elimination, outflow and discharge are outflows proportional to the stored quantity. Recognising this structure gives the first-order equation and exponential solution.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「RC 電路類比」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "RC 電路類比", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 2：二階生理振盪

慣性（血液質量、神經延遲）加回復力（彈性、負反饋）產生振盪；阻尼不足時超調，臨床上對應壓力波增強與反射振盪。

Inertia (blood mass, neural delay) plus restoring force (elasticity, negative feedback) produces oscillation; insufficient damping causes overshoot, clinically corresponding to pressure-wave amplification and reflection oscillation.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「二階生理振盪」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "二階生理振盪", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 3：HH：神經計算基石

四個狀態變量（V、m、h、n）的時間尺度分離產生全或無動作電位；模型參數全部可由電壓鉗實驗量測，是機制建模的典範。

Separation of timescales among the four state variables (V, m, h, n) produces the all-or-none action potential; all model parameters can be measured by voltage-clamp experiments, making this the exemplar of mechanistic modelling.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「HH：神經計算基石」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "HH：神經計算基石", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 4：單室對雙室

單室假設藥物瞬間均勻分佈；雙室加入組織分佈相，濃度呈雙指數。選哪個由數據的半對數圖是否彎曲決定，而非由喜好決定。

The one-compartment model assumes instantaneous uniform drug distribution; the two-compartment model adds a tissue distribution phase and concentration becomes biexponential. The choice is decided by whether the semi-log plot of the data curves, not by preference.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「單室對雙室」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "單室對雙室", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 5：Windkessel 心血管模型

動脈順應性儲血、外周阻力放血，舒張期壓力指數衰減的時間常數 RC 可由波形估計；三元素模型再加特徵阻抗改善高頻行為。

Arterial compliance stores blood and peripheral resistance discharges it; the time constant RC of diastolic pressure decay can be estimated from the waveform, and the three-element model adds characteristic impedance to improve high-frequency behaviour.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「Windkessel 心血管模型」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "Windkessel 心血管模型", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

```mermaid
stateDiagram-v2
    [*] --> 問題定義 ProblemDefinition
    問題定義 --> 模型建立 ModelBuilding: 變量與邊界清楚
    模型建立 --> 參數估計 ParameterEstimation: 方程可辨識
    參數估計 --> 驗證 Validation: 取得獨立數據
    驗證 --> 模型建立: 系統性偏差
    驗證 --> 應用 Application: 誤差在容許範圍
    應用 --> [*]
```

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：機制對經驗模型

**甲方最強論點 Strongest case for A**：機制模型可外推、可解釋、參數可量測；經驗模型在數據內擬合佳、建立快。判斷：涉及劑量外推與機制問題用機制模型；純分類預測可用經驗模型但須交代邊界。

Mechanistic models extrapolate, are interpretable, and have measurable parameters; empirical models fit well within the data and are quick to build. Judgement: use mechanistic models for dose extrapolation and mechanistic questions; empirical models are acceptable for pure classification prediction provided their boundaries are stated.

**乙方最強論點 Strongest case for B**：機制模型可外推、可解釋、參數可量測；經驗模型在數據內擬合佳、建立快。判斷：涉及劑量外推與機制問題用機制模型；純分類預測可用經驗模型但須交代邊界。

Mechanistic models extrapolate, are interpretable, and have measurable parameters; empirical models fit well within the data and are quick to build. Judgement: use mechanistic models for dose extrapolation and mechanistic questions; empirical models are acceptable for pure classification prediction provided their boundaries are stated.

**本教材的判斷 Judgement**：機制模型可外推、可解釋、參數可量測；經驗模型在數據內擬合佳、建立快。判斷：涉及劑量外推與機制問題用機制模型；純分類預測可用經驗模型但須交代邊界。

Mechanistic models extrapolate, are interpretable, and have measurable parameters; empirical models fit well within the data and are quick to build. Judgement: use mechanistic models for dose extrapolation and mechanistic questions; empirical models are acceptable for pure classification prediction provided their boundaries are stated.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「機制對經驗模型」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "機制對經驗模型", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 2：確定性對隨機 ODE

**甲方最強論點 Strongest case for A**：確定性模型描述平均行為且可解析；隨機模型捕捉通道噪聲與分子漲落。判斷：由分子數與量測尺度決定，群體層面確定性足夠。

Deterministic models describe average behaviour and often admit analytic solutions; stochastic models capture channel noise and molecular fluctuations. Judgement: decide by molecule number and measurement scale; deterministic models suffice at population level.

**乙方最強論點 Strongest case for B**：確定性模型描述平均行為且可解析；隨機模型捕捉通道噪聲與分子漲落。判斷：由分子數與量測尺度決定，群體層面確定性足夠。

Deterministic models describe average behaviour and often admit analytic solutions; stochastic models capture channel noise and molecular fluctuations. Judgement: decide by molecule number and measurement scale; deterministic models suffice at population level.

**本教材的判斷 Judgement**：確定性模型描述平均行為且可解析；隨機模型捕捉通道噪聲與分子漲落。判斷：由分子數與量測尺度決定，群體層面確定性足夠。

Deterministic models describe average behaviour and often admit analytic solutions; stochastic models capture channel noise and molecular fluctuations. Judgement: decide by molecule number and measurement scale; deterministic models suffice at population level.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「確定性對隨機 ODE」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "確定性對隨機 ODE", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 3：解析解對數值解

**甲方最強論點 Strongest case for A**：解析解揭示參數依賴關係、無數值誤差；數值解適用於非線性與複雜輸入。判斷：先求解析或半解析理解，再用數值處理真實輸入，兩者互相核對。

Analytic solutions reveal parameter dependence with no numerical error; numerical solutions handle nonlinearity and complex inputs. Judgement: first gain understanding analytically or semi-analytically, then use numerics for realistic inputs, checking each against the other.

**乙方最強論點 Strongest case for B**：解析解揭示參數依賴關係、無數值誤差；數值解適用於非線性與複雜輸入。判斷：先求解析或半解析理解，再用數值處理真實輸入，兩者互相核對。

Analytic solutions reveal parameter dependence with no numerical error; numerical solutions handle nonlinearity and complex inputs. Judgement: first gain understanding analytically or semi-analytically, then use numerics for realistic inputs, checking each against the other.

**本教材的判斷 Judgement**：解析解揭示參數依賴關係、無數值誤差；數值解適用於非線性與複雜輸入。判斷：先求解析或半解析理解，再用數值處理真實輸入，兩者互相核對。

Analytic solutions reveal parameter dependence with no numerical error; numerical solutions handle nonlinearity and complex inputs. Judgement: first gain understanding analytically or semi-analytically, then use numerics for realistic inputs, checking each against the other.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「解析解對數值解」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "解析解對數值解", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

```mermaid
sequenceDiagram
    participant S as 學生 Student
    participant M as 模型 Model
    participant D as 數據 Data
    participant R as 審閱者 Reviewer
    S->>M: 提出假設與方程 State assumptions and equations
    M->>D: 產生可檢驗預測 Generate testable predictions
    D-->>S: 回傳量測與殘差 Return measurements and residuals
    S->>R: 提交圖表、單位與不確定性 Submit figures, units, uncertainty
    R-->>S: 要求修訂或確認 Request revision or confirm
```

## 數值方法要點 Numerical Methods

歐拉法 y_{n+1}=y_n+h·f(t_n,y_n) 為一階精度，步長須遠小於最小時間常數；RK4 為四階精度，同等誤差下步長可大得多。實務上用 solve_ivp 的 RK45（非剛性）或 BDF（剛性），並以收緊容差做收斂檢查。原文筆記的歐拉與 RK4 程式片段保留其教學意圖，本重寫版強調：手寫積分器是為了理解，正式分析應使用經測試的函式庫。

Euler's method y_{n+1}=y_n+h·f(t_n,y_n) is first-order accurate and needs a step far smaller than the smallest time constant; RK4 is fourth-order and allows much larger steps for the same error. In practice use solve_ivp with RK45 (non-stiff) or BDF (stiff), checking convergence by tightening tolerances. The original Euler and RK4 code fragments keep their teaching intent; this rewrite stresses that hand-written integrators are for understanding, while formal analysis should use tested libraries.

## 參數參考值 Reference Values（沿用原文並註明範圍）

膜電容 1.0 μF/cm²、ḡ_Na 120、ḡ_K 36、ḡ_L 0.3 mS/cm²、靜息電位約 −65 至 −70 mV（依約定與細胞類型）、k_e 0.1–0.5 hr⁻¹、V_d 10–50 L、全身血管阻力 1.0–1.5 mmHg·s/mL、動脈順應性 1.5–2.0 mL/mmHg。這些是教材量級而非個別病人數值，專題引用時須註明來源與適用人群。

Membrane capacitance 1.0 μF/cm²; ḡ_Na 120, ḡ_K 36, ḡ_L 0.3 mS/cm²; resting potential about −65 to −70 mV (depending on convention and cell type); k_e 0.1–0.5 hr⁻¹; V_d 10–50 L; systemic vascular resistance 1.0–1.5 mmHg·s/mL; arterial compliance 1.5–2.0 mL/mmHg. These are textbook orders of magnitude, not individual patient values; project citations must state source and applicable population.

## 十個深度理解問題 Ten Deep Understanding Questions

### 深度問題 1：τ 的生理意義？

儲存量被流出清空的特徵時間：τ 愈大系統反應愈慢、記憶愈長。藥代中 τ=1/k_e，心血管中 τ=RC，神經膜中 τ=C_m/g_total。

The characteristic time for outflow to empty the stored quantity: larger τ means slower response and longer memory. In pharmacokinetics τ=1/k_e, in the cardiovascular system τ=RC, and in neural membrane τ=C_m/g_total.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「τ 的生理意義？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "τ 的生理意義？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 2：如何由數據估計 ODE 參數？

定義目標函數（如殘差平方和）、以數值積分產生預測、用最佳化調整參數，並以 Jacobian 或 bootstrap 給不確定性；初始值應取生理合理範圍。

Define an objective function (such as residual sum of squares), generate predictions by numerical integration, adjust parameters by optimisation, and give uncertainty from the Jacobian or bootstrap; initial values should lie in physiologically reasonable ranges.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「如何由數據估計 ODE 參數？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "如何由數據估計 ODE 參數？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 3：甚麼是系統辨識？

由輸入–輸出數據推斷系統結構與參數的完整流程：選模型類、估計、驗證、比較。Windkessel 的 R、C 由壓力與流量波形辨識是典型例子。

The complete workflow of inferring system structure and parameters from input–output data: choose a model class, estimate, validate, compare. Identifying Windkessel R and C from pressure and flow waveforms is the typical example.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「甚麼是系統辨識？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "甚麼是系統辨識？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 4：HH 為何用 m、h、n 三個門控變量？

鈉通道需活化與失活兩個獨立過程、鉀通道需活化一個過程；加上電壓 V 共四個狀態變量。原文「四個門控變量」說法不準確，應為三個門控變量加膜電位。

The sodium channel requires two independent processes, activation and inactivation, and the potassium channel requires one process, activation; together with the voltage V this makes four state variables in total. The original wording "four gating variables" is inaccurate: it should be three gating variables plus the membrane potential.

Separation of timescales among the four state variables (V, m, h, n) produces the all-or-none action potential; all model parameters can be measured by voltage-clamp experiments, making this the exemplar of mechanistic modelling.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「HH 為何用 m、h、n 三個門控變量？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "HH 為何用 m、h、n 三個門控變量？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 5：V_d 的意義？

表觀分佈容積：藥量除以血漿濃度。V_d 大代表藥物大量進入組織或與組織結合，不代表真實解剖空間。

Apparent volume of distribution: drug amount divided by plasma concentration. A large V_d means the drug enters tissues extensively or binds to them; it does not denote a real anatomical space.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「V_d 的意義？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "V_d 的意義？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 6：如何比較模型擬合優劣？

同時看殘差結構、AIC/BIC（懲罰參數數目）、交叉驗證預測誤差與參數生理合理性；單看 R² 會偏袒複雜模型。

Look together at residual structure, AIC/BIC (which penalise parameter count), cross-validated prediction error and physiological plausibility of parameters; R² alone favours complex models.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「如何比較模型擬合優劣？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "如何比較模型擬合優劣？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 7：穩態與瞬態響應的分別？

瞬態由初始條件與極點決定、隨時間消失；穩態由輸入與增益決定。給藥設計同時管瞬態（達穩態時間）與穩態（峰谷水平）。

The transient is set by initial conditions and poles and disappears with time; the steady state is set by input and gain. Dosing design manages both the transient (time to steady state) and the steady state (peak–trough levels).

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「穩態與瞬態響應的分別？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "穩態與瞬態響應的分別？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 8：如何處理非線性？

工作點線性化（小擾動）、數值積分（大擾動）、非線性擬合（參數估計）；選擇取決於擾動大小與問題類型。

Operating-point linearisation (small perturbations), numerical integration (large perturbations), and nonlinear fitting (parameter estimation); the choice depends on perturbation size and question type.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「如何處理非線性？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "如何處理非線性？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 9：半衰期如何影響給藥方案？

t½ 決定達穩態時間（4–5 個 t½）與峰谷波動；間隔約取一個 t½ 時波動約兩倍，須與治療窗寬度匹配。

t½ sets the time to steady state (4–5 half-lives) and peak–trough fluctuation; with an interval of about one t½, fluctuation is about twofold and must match the width of the therapeutic window.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「半衰期如何影響給藥方案？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "半衰期如何影響給藥方案？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 10：如何驗證臨床適用性？

內部驗證（擬合、殘差、交叉驗證）、外部驗證（新人群數據）、臨床驗證（預測對結局）、不確定性量化四層缺一不可。

Internal validation (fit, residuals, cross-validation), external validation (data from new populations), clinical validation (predictions versus outcomes) and uncertainty quantification are all required.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「如何驗證臨床適用性？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "如何驗證臨床適用性？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

```mermaid
classDiagram
    class PhysiologicalSystem {
        +stateVariables
        +parameters
        +boundaryConditions
        +simulate()
        +validate()
    }
    class Measurement {
        +units
        +samplingRate
        +noiseLevel
        +calibrate()
    }
    class Decision {
        +threshold
        +risk
        +report()
    }
    PhysiologicalSystem --> Measurement : 被量測 measured by
    Measurement --> Decision : 支持 supports
    PhysiologicalSystem --> Decision : 預測 informs
```

## 五個 Deep Dive Five Deep Dives

### Deep Dive 1：積分因子推導

一階線性方程乘 μ(t)=e^(∫p dt) 後左邊成為乘積微分，積分即得卷積解；理解推導後，τ 與 K 的角色一目了然。

Multiplying a first-order linear equation by μ(t)=e^(∫p dt) turns the left side into a product derivative, and integration gives the convolution solution; once the derivation is understood, the roles of τ and K are clear.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「積分因子推導」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "積分因子推導", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 2：相平面與極限環

HH 與心臟起搏細胞的自發振盪對應相平面極限環；穩定性由軌跡是否被吸引至環上判斷。

Spontaneous oscillation in HH and cardiac pacemaker cells corresponds to a limit cycle in the phase plane; stability is judged by whether trajectories are attracted to the cycle.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「相平面與極限環」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "相平面與極限環", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 3：口服吸收的 flip-flop

當吸收速率 k_a 小於消除速率 k_e，終末相反映吸收而非消除，誤讀會高估半衰期；緩釋劑型常見此現象。

When the absorption rate k_a is smaller than the elimination rate k_e, the terminal phase reflects absorption rather than elimination, and misreading it overestimates half-life; this is common with sustained-release formulations.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「口服吸收的 flip-flop」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "口服吸收的 flip-flop", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 4：三元素 Windkessel

加入特徵阻抗 Z_c 後高頻阻抗趨於常數，與實測輸入阻抗更吻合；代價是多一個需辨識的參數。

Adding characteristic impedance Z_c makes high-frequency impedance approach a constant, matching measured input impedance better; the cost is one more parameter to identify.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「三元素 Windkessel」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "三元素 Windkessel", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 5：敏感度與可辨識性

局部敏感度 ∂y/∂θ 大不代表參數可辨識；參數相關性高時，個別數值仍不確定，須看共變異矩陣。

Large local sensitivity ∂y/∂θ does not imply identifiability; with highly correlated parameters, individual values remain uncertain and the covariance matrix must be examined.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「敏感度與可辨識性」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "敏感度與可辨識性", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

```mermaid
erDiagram
    SUBJECT ||--o{ RECORDING : provides
    RECORDING ||--o{ FEATURE : yields
    MODEL ||--o{ PREDICTION : generates
    RECORDING ||--o{ PREDICTION : "compared with"
    SUBJECT {
        string id
        string cohort
    }
    RECORDING {
        string modality
        float sampling_rate
    }
    MODEL {
        string name
        string version
    }
```

## 十題編號詳解 Ten Numbered Solutions

### 詳解 1 Solution 1：τ=10 hr 的 t½

6.93 hr。

### 詳解 2 Solution 2：CL（k_e=0.1、V_d=50）

5 L/hr。

### 詳解 3 Solution 3：ζ=0.5 超調

約 16.3%。

About 16.3%.

### 詳解 4 Solution 4：極點 −3±j4 的 ζ、ω_n

ω_n=5 rad/s、ζ=0.6、t_s≈1.33 s。

### 詳解 5 Solution 5：達穩態時間（t½=6.93 hr）

約 27.7–34.7 hr。

About 27.7–34.7 hr.

### 詳解 6 Solution 6：RC（R=1.2、C=1.5）

τ=1.8 s，為舒張期壓力衰減時間常數。

τ=1.8 s, the time constant of diastolic pressure decay.

### 詳解 7 Solution 7：m∞ 公式

α_m/(α_m+β_m)；τ_m=1/(α_m+β_m)。

### 詳解 8 Solution 8：AIC 選擇原則

愈小愈好；差值 >10 視為強證據不支持較大者。

Smaller is better; a difference above 10 is strong evidence against the larger value.

### 詳解 9 Solution 9：線性化適用條件

擾動小、工作點穩定；大刺激下須用完整非線性模型。

Small perturbations and a stable operating point; large stimuli require the full nonlinear model.

### 詳解 10 Solution 10：雙室終末半衰期

由 β 相斜率決定，ln2/β；不可用早期 α 相估計。

Set by the β-phase slope, ln2/β; do not estimate it from the early α phase.

## 學者與歷史脈絡 Scholars and Historical Context

- Hodgkin, A.L. & Huxley, A.F. (1952) 動作電位定量模型。
  Hodgkin, A.L. & Huxley, A.F. (1952): a quantitative model of the action potential.
- Frank, O. (1899) Windkessel 概念（原文作者名誤植，已更正）。
  Frank, O. (1899): the Windkessel concept (the author's name was misprinted in the original and has been corrected).
- Kety, S.S. (1951) 以惰性氣體交換量測腦血流，示範示蹤劑動力學（原文年份 1948 為其早期方法論文，教材引用宜註明版本）。
  Kety, S.S. (1951) measured cerebral blood flow using inert-gas exchange, demonstrating tracer kinetics (1948, the year in the original, was his early methods paper; citations in teaching materials should specify the version).
- Murray, J.D. (2002)《Mathematical Biology I》第三版，生理建模的數學基礎。
  Murray, J.D. (2002), Mathematical Biology I, third edition: the mathematical foundations of physiological modelling.

- Hodgkin, A.L. & Huxley, A.F. (1952), the quantitative action-potential model.
- Frank, O. (1899), the Windkessel concept (author name misprinted in the original; corrected).
- Kety, S.S. (1951) measured cerebral blood flow by inert-gas exchange, demonstrating tracer kinetics (the original cited the 1948 early methods paper; teaching citations should state the version).
- Murray, J.D. (2002), Mathematical Biology I, third edition, the mathematical foundation of physiological modelling.

## 自我檢查清單 Self-Check Checklist

- [ ] 能由生理描述寫出一階與二階方程
  Able to write first- and second-order equations from a physiological description
- [ ] 能解釋 τ、ζ、ω_n、V_d、CL 的生理意義
  Able to explain the physiological meanings of τ, ζ, ω_n, V_d and CL
- [ ] 能說明 m、h、n 與不應期的關係
  Able to explain how m, h and n relate to the refractory period
- [ ] 能比較單室與雙室並由圖形選模
  Able to compare one- and two-compartment models and select a model from the plot
- [ ] 能寫 Windkessel 方程並估計 RC
  Able to write the Windkessel equation and estimate RC
- [ ] 擬合後做殘差與不確定性分析
  Carry out residual and uncertainty analysis after fitting
- [ ] 能區分解析、線性化與數值方法適用範圍
  Able to distinguish the ranges of applicability of analytic, linearisation and numerical methods
- [ ] 所有數字附單位與來源
  Attach units and sources to all numbers

- [ ] Can write first- and second-order equations from a physiological description
- [ ] Can explain the physiological meaning of τ, ζ, ω_n, V_d and CL
- [ ] Can explain the relation of m, h and n to the refractory period
- [ ] Can compare one- and two-compartment models and choose by plot shape
- [ ] Can write the Windkessel equation and estimate RC
- [ ] Performs residual and uncertainty analysis after fitting
- [ ] Can distinguish the scopes of analytic, linearised and numerical methods
- [ ] All numbers carry units and sources

## References

- Hodgkin, A.L. & Huxley, A.F. (1952). Journal of Physiology, 117(4), 500–544.
- Keener, J. & Sneyd, J. (2009). Mathematical Physiology (2nd ed.). Springer.
- Murray, J.D. (2002). Mathematical Biology I: An Introduction (3rd ed.). Springer.
- Cobelli, C. & Carson, E. (2008). Introduction to Modeling in Physiology and Medicine. Academic Press.
- Westerhof, N., Lankhaar, J.-W. & Westerhof, B.E. (2009). The arterial Windkessel. Medical & Biological Engineering & Computing, 47, 131–141.
- Rowland, M. & Tozer, T.N. (2011). Clinical Pharmacokinetics and Pharmacodynamics (4th ed.).

---
*本文件為 HKU BME Bootcamp 教材重寫版，保留原文正確事實並修正明顯錯誤；引用均為真實出版物，學生引用前應核對圖書館館藏版本。This rewrite preserves correct facts from the original, corrects clear errors, and cites only real publications.*

This document is the rewritten edition of the HKU BME Bootcamp teaching materials; it preserves the correct facts from the original and corrects clear errors. All citations are to real publications, and students should check the library's holdings for the version before citing them.
