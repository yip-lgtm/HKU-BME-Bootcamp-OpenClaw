# Week 11 Code Lab — Physiological Modeling with ODEs 生理建模程式實驗 (BMED3603)

> **課程 Course**：BMED3603 生理建模 Physiological Modeling　|　**類型 Type**：Code Lab 程式實驗　|　**建議時間 Suggested time**：2–3 小時 hours
> **先修 Prerequisites**：Python、NumPy、Matplotlib、SciPy；一階與二階常微分方程 ODE 基礎
>
> **Course**: BMED3603 Physiological Modeling　|　**Type**: Code Lab　|　**Suggested time**: 2–3 hours
> **Prerequisites**: Python, NumPy, Matplotlib, SciPy; basics of first- and second-order ordinary differential equations (ODEs)

## 導讀 Introduction

本實驗用三個可重現的 Python 實驗把 Week 11 的方程變成可檢驗的預測：Lab 1 一室藥物動力學（one-compartment pharmacokinetics，原文參數 V_d=50 L、k_e=0.1 hr⁻¹、500 mg 靜脈推注）、Lab 2 二階心血管響應（阻尼比 ζ 與自然頻率 ω_n）、Lab 3 Hodgkin–Huxley 神經元動作電位。原文用 scipy.integrate.odeint；本重寫版同時示範現代的 solve_ivp，因為 odeint 已屬舊式介面，solve_ivp 可指定方法（如剛性系統用 BDF/Radau）、容差與事件偵測，較適合生理系統。學生應先手算數量級，再跑程式，並用解析解核對數值解——程式跑得出曲線，不等於模型正確。

This lab turns the Week 11 equations into testable predictions through three reproducible Python experiments: Lab 1, one-compartment pharmacokinetics (original parameters V_d=50 L, k_e=0.1 hr⁻¹, 500 mg IV bolus); Lab 2, second-order cardiovascular response (damping ratio ζ and natural frequency ω_n); and Lab 3, the Hodgkin–Huxley neuron action potential. The original used scipy.integrate.odeint; this rewrite also demonstrates the modern solve_ivp, because odeint is a legacy interface whereas solve_ivp lets you choose the method (for example BDF/Radau for stiff systems), tolerances and event detection, which suits physiological systems better. Estimate orders of magnitude by hand first, then run the code, and check the numerical solution against the analytic solution — code that produces a curve does not mean the model is correct.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「生理 ODE 建模」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "生理 ODE 建模", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

## 中英對照概念表 Bilingual Concept Table

| 中文概念 | English term | 符號 Symbol | 定義要點 Definition | 常見誤解 Common pitfall |
|---|---|---|---|---|
| 常微分方程 | ordinary differential equation (ODE) | dy/dt | 描述狀態隨時間變化的速率方程 | 以為 ODE 只能數值解，忽略線性系統有解析解 |
| 時間常數 | time constant | τ | 一階系統達約 63.2% 穩態所需的時間 | 與半衰期混淆（t½=0.693τ） |
| 分佈容積 | volume of distribution | V_d | 藥量除以血漿濃度的表觀容積 | 以為是真實解剖容積 |
| 消除速率常數 | elimination rate constant | k_e | 單位時間被消除的藥物分率 | 與清除率 CL 混淆（CL=k_e·V_d） |
| 阻尼比 | damping ratio | ζ | 決定二階系統振盪程度的無因次量 | 以為 ζ 愈大反應愈快 |
| 自然頻率 | natural frequency | ω_n | 無阻尼時的固有振盪頻率 rad/s | 與阻尼頻率 ω_d 混淆 |
| 門控變量 | gating variable | m, h, n | 離子通道開啟機率的狀態變量，介乎 0 與 1 | 以為 m³h 是三種不同通道 |
| 剛性系統 | stiff system | — | 時間常數相差懸殊、顯式方法需極小步長的系統 | 步長太大導致假振盪而不自知 |
| 穩態 | steady state | C_ss | 輸入與消除平衡、濃度不再系統性改變 | 以為穩態即濃度恆定不變（多劑量時仍有峰谷） |
| 參數估計 | parameter estimation | θ̂ | 由數據反推模型參數並量化不確定性 | 只報點估計不報信賴區間 |

## 核心方程 Core Equations

$$\frac{dC}{dt}=-k_e C,\qquad C(t)=\frac{D}{V_d}e^{-k_e t},\qquad t_{1/2}=\frac{\ln 2}{k_e}$$

一室靜脈推注模型：原文 D=500 mg、V_d=50 L 得 C(0)=10 mg/L；k_e=0.1 hr⁻¹ 得 t½=6.93 hr、τ=10 hr。半對數圖上應為直線，斜率即 −k_e，這是最快的圖形核對方法。

One-compartment IV bolus model: with the original D=500 mg and V_d=50 L, C(0)=10 mg/L; with k_e=0.1 hr⁻¹, t½=6.93 hr and τ=10 hr. On a semi-log plot this should be a straight line with slope −k_e, which is the fastest graphical check.

$$\ddot{y}+2\zeta\omega_n\dot{y}+\omega_n^2 y=\omega_n^2 u(t),\qquad M_p=e^{-\zeta\pi/\sqrt{1-\zeta^2}}$$

二階標準式與超調量 M_p（ζ<1 才適用）。ζ=0.3 時 M_p≈37.4%，不是原文 quiz 誤標的 73%——本重寫版已在 quiz 文件修正。

Second-order standard form and overshoot M_p (valid only for ζ<1). For ζ=0.3, M_p≈37.4%, not the 73% mislabelled in the original quiz — this rewrite corrects it in the quiz file.

$$C_m\frac{dV}{dt}=I_{ext}-\bar{g}_{Na}m^3h(V-E_{Na})-\bar{g}_K n^4(V-E_K)-\bar{g}_L(V-E_L)$$

Hodgkin–Huxley 膜方程（Hodgkin & Huxley, 1952）。原文參數 C_m=1 μF/cm²、ḡ_Na=120、ḡ_K=36、ḡ_L=0.3 mS/cm²；注意原論文電位以靜息電位為零點，現代教材多改用絕對電位（靜息約 −65 至 −70 mV），混用兩套約定是常見錯誤來源。

The Hodgkin–Huxley membrane equation (Hodgkin & Huxley, 1952). Original parameters: C_m=1 μF/cm², ḡ_Na=120, ḡ_K=36, ḡ_L=0.3 mS/cm². Note that the original paper measured potentials relative to rest, whereas modern textbooks use absolute potentials (rest about −65 to −70 mV); mixing the two conventions is a common source of error.

$$\frac{dx}{dt}=\alpha_x(V)(1-x)-\beta_x(V)x,\qquad x\in\{m,h,n\}$$

門控動力學：穩態值 x∞=α/(α+β)，時間常數 τ_x=1/(α+β)。m 快、h 與 n 慢，這種時間尺度分離正是動作電位上升與不應期的機制來源。

Gating dynamics: steady state x∞=α/(α+β) and time constant τ_x=1/(α+β). m is fast while h and n are slow; this separation of timescales is the mechanism behind the action-potential upstroke and the refractory period.

## 全局流程圖 Overview Diagrams（圖 1–2）

```mermaid
flowchart TD
    A["定義問題與單位 Define problem and units"] --> B["寫出 ODE 與初始條件 Write ODEs and initial conditions"]
    B --> C["數值求解 Numerical integration"]
    C --> D["與解析解或文獻核對 Compare with analytic or literature values"]
    D --> E["敏感度與不確定性分析 Sensitivity and uncertainty"]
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

### 心智模型 1：RC 類比 RC-circuit analogy

一階生理系統與 RC 電路同構：儲存量（藥量、電荷、血量）除以流出阻力決定時間常數。先認出「儲存」與「流出」兩個角色，方程幾乎自動寫出。

First-order physiological systems are isomorphic to RC circuits: the stored quantity (drug amount, charge, blood volume) divided by the outflow resistance sets the time constant. Identify the roles of storage and outflow first, and the equation almost writes itself.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「RC 類比 RC-circuit analogy」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "RC 類比 RC-circuit analogy", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 2：峰谷與累積 Accumulation

多劑量給藥的穩態峰值由累積因子 1/(1−e^(−k_e·τ_dose)) 決定；達穩態時間約 4–5 個半衰期，與劑量大小無關。原文 Lab 1 以 100 mg 每 12 小時示範此點。

The steady-state peak under multiple dosing is set by the accumulation factor 1/(1−e^(−k_e·τ_dose)); the time to steady state is about 4–5 half-lives, independent of dose size. The original Lab 1 demonstrates this with 100 mg every 12 hours.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「峰谷與累積 Accumulation」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "峰谷與累積 Accumulation", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 3：極點即行為 Poles are behaviour

二階系統極點 s=−ζω_n±jω_n√(1−ζ²) 的實部決定衰減、虛部決定振盪。看極點圖即可預判超調與安定時間，不必先跑模擬。

For second-order poles s=−ζω_n±jω_n√(1−ζ²), the real part sets decay and the imaginary part sets oscillation. Reading the pole plot lets you predict overshoot and settling time before running any simulation.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「極點即行為 Poles are behaviour」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "極點即行為 Poles are behaviour", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 4：興奮性是動力系統 Excitability as dynamics

HH 模型中動作電位不是「被觸發的開關」，而是四維狀態空間中一條大振幅軌跡；閾值是分界線而非固定電壓值。

In the HH model the action potential is not a triggered switch but a large-amplitude trajectory in four-dimensional state space; threshold is a separatrix rather than a fixed voltage.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「興奮性是動力系統 Excitability as dynamics」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "興奮性是動力系統 Excitability as dynamics", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 5：擬合不是驗證 Fitting is not validation

curve_fit 給出最佳參數只說明模型能描述這批數據；殘差結構、參數可辨識性與獨立數據預測才構成驗證。

Best-fit parameters from curve_fit only show that the model can describe this dataset; residual structure, parameter identifiability and prediction on independent data constitute validation.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「擬合不是驗證 Fitting is not validation」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "擬合不是驗證 Fitting is not validation", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 分歧 1：odeint 對 solve_ivp：舊介面是否該淘汰？

**甲方最強論點 Strongest case for A**：odeint 簡潔、舊教材與舊程式碼大量使用，教學上上手快。

odeint is concise and widely used in older textbooks and code, so it is quick to learn.

**乙方最強論點 Strongest case for B**：solve_ivp 介面統一、可選 RK45/BDF/Radau/LSODA、可設容差與事件，SciPy 官方文件亦推薦新程式用 solve_ivp；HH 等剛性系統尤其需要方法選擇。

solve_ivp has a unified interface, offers RK45/BDF/Radau/LSODA, tolerances and events, and the SciPy documentation recommends it for new code; stiff systems such as HH especially need method choice.

**本教材的判斷 Judgement**：新教材應以 solve_ivp 為主、odeint 只作閱讀舊碼的對照；本實驗兩者並列並比較誤差。

New teaching material should centre on solve_ivp, with odeint only as a reference for reading old code; this lab presents both and compares their errors.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「odeint 對 solve_ivp：舊介面是否該淘汰？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "odeint 對 solve_ivp：舊介面是否該淘汰？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 2：機制模型對經驗模型 Mechanistic vs empirical

**甲方最強論點 Strongest case for A**：機制模型參數有生理意義，可外推到未測劑量與病理狀態。

Mechanistic parameters have physiological meaning and can extrapolate to untested doses and pathological states.

**乙方最強論點 Strongest case for B**：經驗模型（如多項式、機器學習）在數據範圍內擬合更佳、建立更快。

Empirical models (such as polynomials or machine learning) fit better within the data range and are faster to build.

**本教材的判斷 Judgement**：臨床劑量決策需要外推，機制模型優先；純預測任務且數據充足時經驗模型可接受，但須交代適用範圍。

Clinical dosing decisions require extrapolation, so mechanistic models take priority; empirical models are acceptable for pure prediction with ample data, provided their scope is stated.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「機制模型對經驗模型 Mechanistic vs empirical」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "機制模型對經驗模型 Mechanistic vs empirical", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 3：確定性 ODE 對隨機模型 Deterministic vs stochastic

**甲方最強論點 Strongest case for A**：確定性 ODE 簡單、可解析、參數易解釋，群體平均行為描述良好。

Deterministic ODEs are simple, often analytic, easy to interpret, and describe population-average behaviour well.

**乙方最強論點 Strongest case for B**：單細胞離子通道噪聲、分子數少時，隨機性本身就是生理訊號（如通道噪聲決定閾值抖動）。

With single-cell ion-channel noise and small molecule numbers, randomness itself is a physiological signal (for example, channel noise sets threshold jitter).

**本教材的判斷 Judgement**：尺度決定選擇：器官與藥代層面確定性足夠；單通道與基因表達層面應考慮隨機微分方程。

Scale decides the choice: deterministic models suffice at organ and pharmacokinetic levels; stochastic differential equations should be considered at single-channel and gene-expression levels.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「確定性 ODE 對隨機模型 Deterministic vs stochastic」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "確定性 ODE 對隨機模型 Deterministic vs stochastic", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

## 程式實驗 Code Labs（真 Python，可直接複製執行）

### Lab 1：一室藥物動力學 One-compartment PK

```python
import numpy as np
from scipy.integrate import solve_ivp

V_d, k_e, dose = 50.0, 0.1, 500.0      # L, 1/hr, mg（原文參數）
C0 = dose / V_d                        # 10 mg/L
print(f"t_half = {np.log(2)/k_e:.2f} hr, tau = {1/k_e:.2f} hr")

def rhs(t, y):
    return [-k_e * y[0]]

sol = solve_ivp(rhs, (0, 48), [C0], t_eval=np.linspace(0, 48, 481),
                rtol=1e-9, atol=1e-12)
analytic = C0 * np.exp(-k_e * sol.t)
print("max |numeric-analytic| =", np.max(np.abs(sol.y[0] - analytic)))
print(f"C(24) = {C0*np.exp(-k_e*24):.4f} mg/L")   # 約 0.907 mg/L

# 多劑量穩態：100 mg 每 12 小時（原文設定）
tau_dose, D = 12.0, 100.0
accum = 1.0 / (1.0 - np.exp(-k_e * tau_dose))
c_max_ss = (D / V_d) * accum
c_min_ss = c_max_ss * np.exp(-k_e * tau_dose)
print(f"steady-state Cmax={c_max_ss:.3f}, Cmin={c_min_ss:.3f} mg/L")
```

預期輸出要點：半衰期 6.93 hr；數值與解析解最大誤差接近機器精度量級；穩態峰谷比為 e^(k_e·τ)=e^1.2≈3.32，提示給藥間隔相對半衰期偏長、波動大。

Expected output: half-life 6.93 hr; maximum error between numerical and analytic solutions near machine precision; steady-state peak-to-trough ratio e^(k_e·τ)=e^1.2≈3.32, indicating that the dosing interval is long relative to the half-life and fluctuation is large.

### Lab 2：二階系統掃描 ζ Second-order sweep

```python
import numpy as np
from scipy.integrate import solve_ivp

def step_response(zeta, wn=3.0, t_end=6.0):
    def rhs(t, y):
        return [y[1], wn**2 * (1.0 - y[0]) - 2 * zeta * wn * y[1]]
    t = np.linspace(0, t_end, 1201)
    sol = solve_ivp(rhs, (0, t_end), [0.0, 0.0], t_eval=t, rtol=1e-9)
    return t, sol.y[0]

for zeta in [0.1, 0.3, 0.5, 1.0, 2.0]:
    t, y = step_response(zeta)
    overshoot = max(0.0, (y.max() - 1.0) * 100)
    print(f"zeta={zeta:.1f}  overshoot={overshoot:5.1f}%  peak_t={t[np.argmax(y)]:.2f} s")
# 理論值：zeta=0.3 -> 37.4%; zeta=0.5 -> 16.3%; zeta>=1 -> 0%
```

### Lab 3：Hodgkin–Huxley（現代電位約定）

```python
import numpy as np
from scipy.integrate import solve_ivp

# 參數沿用原文量級；電位採現代約定（靜息約 -65 mV）
Cm, gNa, gK, gL = 1.0, 120.0, 36.0, 0.3
ENa, EK, EL = 50.0, -77.0, -54.4

def rates(V):
    am = 0.1 * (V + 40) / (1 - np.exp(-(V + 40) / 10)) if abs(V + 40) > 1e-7 else 1.0
    bm = 4 * np.exp(-(V + 65) / 18)
    ah = 0.07 * np.exp(-(V + 65) / 20)
    bh = 1 / (1 + np.exp(-(V + 35) / 10))
    an = 0.01 * (V + 55) / (1 - np.exp(-(V + 55) / 10)) if abs(V + 55) > 1e-7 else 0.1
    bn = 0.125 * np.exp(-(V + 65) / 80)
    return am, bm, ah, bh, an, bn

def rhs(t, y, I_ext):
    V, m, h, n = y
    am, bm, ah, bh, an, bn = rates(V)
    I_Na = gNa * m**3 * h * (V - ENa)
    I_K = gK * n**4 * (V - EK)
    I_L = gL * (V - EL)
    return [(I_ext(t) - I_Na - I_K - I_L) / Cm,
            am * (1 - m) - bm * m,
            ah * (1 - h) - bh * h,
            an * (1 - n) - bn * n]

V0 = -65.0
am, bm, ah, bh, an, bn = rates(V0)
y0 = [V0, am/(am+bm), ah/(ah+bh), an/(an+bn)]
pulse = lambda t: 10.0 if 5.0 <= t <= 6.0 else 0.0   # uA/cm^2, 1 ms
sol = solve_ivp(rhs, (0, 50), y0, args=(pulse,),
                t_eval=np.linspace(0, 50, 5001), method="BDF",
                rtol=1e-8, atol=1e-10)
print(f"peak V = {sol.y[0].max():.1f} mV at t = {sol.t[np.argmax(sol.y[0])]:.2f} ms")
```

注意 α_m、α_n 在奇點（V=−40、−55 mV）有可去奇異性，程式必須處理，否則會出現除零或 NaN——這是原文程式未交代、學生最常卡住的地方。

Note that α_m and α_n have removable singularities (at V=−40 and −55 mV) which the code must handle, otherwise division by zero or NaN occurs — this is what the original code did not explain and where students most often get stuck.

## 十個深度理解問題 Ten Deep Understanding Questions

### 深度問題 1：為何半對數圖能一眼檢驗一室模型？

一室靜脈推注濃度為指數衰減，ln C 對 t 為直線，斜率 −k_e、截距 ln(D/V_d)。若圖形明顯彎曲，代表分佈相或非線性消除，單室假設不成立，應考慮二室模型。

One-compartment IV bolus concentration decays exponentially, so ln C versus t is a straight line with slope −k_e and intercept ln(D/V_d). Clear curvature indicates a distribution phase or nonlinear elimination, so the one-compartment assumption fails and a two-compartment model should be considered.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「為何半對數圖能一眼檢驗一室模型？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "為何半對數圖能一眼檢驗一室模型？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 2：τ 與 t½ 為何差 ln 2 倍？

τ 是衰減至 1/e≈36.8% 的時間，t½ 是衰減至 50% 的時間；由 e^(−t/τ)=0.5 得 t½=τ·ln2≈0.693τ。兩者描述同一過程，臨床溝通多用 t½，工程分析多用 τ。

τ is the time to decay to 1/e≈36.8%, while t½ is the time to decay to 50%; from e^(−t/τ)=0.5, t½=τ·ln2≈0.693τ. They describe the same process; clinical communication usually uses t½ and engineering analysis uses τ.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「τ 與 t½ 為何差 ln 2 倍？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "τ 與 t½ 為何差 ln 2 倍？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 3：ζ 由 0.3 增至 1，反應一定變快嗎？

上升變慢但超調消失；安定時間 t_s≈4/(ζω_n) 在 ζ<1 時隨 ζ 增大而縮短，ζ>1 後主導極點靠近原點，安定反而變慢。臨界阻尼是「無超調中最快」，不是「整體最快」。

The rise becomes slower but overshoot disappears; settling time t_s≈4/(ζω_n) shortens as ζ increases while ζ<1, but for ζ>1 the dominant pole approaches the origin and settling slows again. Critical damping is the fastest without overshoot, not the fastest overall.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「ζ 由 0.3 增至 1，反應一定變快嗎」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "ζ 由 0.3 增至 1，反應一定變快嗎", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 4：HH 模型為何需要 m³h 而非 mh？

Hodgkin 與 Huxley（1952）以冪次擬合鈉電導上升的 S 形延遲；現代詮釋為通道有多個電壓感測亞基須同時活化。冪次是經驗擬合結果，後來單通道記錄支持多亞基圖像。

Hodgkin and Huxley (1952) used powers to fit the S-shaped delay in sodium conductance rise; the modern interpretation is that several voltage-sensing subunits must activate together. The powers were an empirical fit, later supported by single-channel recordings of multi-subunit structure.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「HH 模型為何需要 m³h 而非 mh？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "HH 模型為何需要 m³h 而非 mh？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 5：參數擬合的信賴區間從何而來？

由 Jacobian 與殘差方差估計參數共變異矩陣；區間寬代表數據對該參數資訊不足。curve_fit 的 pcov 只是線性近似，參數強相關時應改用剖面似然或 bootstrap。

The parameter covariance matrix is estimated from the Jacobian and residual variance; wide intervals mean the data carry little information about that parameter. The pcov from curve_fit is only a linear approximation; with strongly correlated parameters, use profile likelihood or bootstrap instead.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「參數擬合的信賴區間從何而來？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "參數擬合的信賴區間從何而來？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 6：何時必須用剛性求解器？

當系統同時含快慢時間常數（如 HH 的 m 與 h、或藥代吸收與消除相差百倍），顯式 RK 需極小步長維持穩定；BDF/Radau/LSODA 更合適，並應以容差收斂測試核對。

When a system contains both fast and slow time constants (such as m and h in HH, or absorption and elimination differing a hundredfold in pharmacokinetics), explicit RK needs a very small step for stability; BDF/Radau/LSODA are more suitable and should be checked by tolerance convergence tests.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「何時必須用剛性求解器？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "何時必須用剛性求解器？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 7：穩態濃度由甚麼決定？

平均穩態濃度 C_ss,avg = 給藥速率 / 清除率 = (F·D/τ_dose)/CL。劑量與間隔決定平均值，半衰期決定達穩態時間與峰谷波動，三者角色不可混淆。

Mean steady-state concentration C_ss,avg = dosing rate / clearance = (F·D/τ_dose)/CL. Dose and interval set the mean, while half-life sets the time to steady state and peak–trough fluctuation; these three roles must not be confused.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「穩態濃度由甚麼決定？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "穩態濃度由甚麼決定？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 8：極點在右半平面代表甚麼？

系統不穩定，擾動指數放大。生理系統通常穩定，但正反饋（如凝血、動作電位上升相）可暫時呈現局部不穩定，這正是興奮性的來源。

The system is unstable and perturbations grow exponentially. Physiological systems are usually stable, but positive feedback (such as coagulation or the action-potential upstroke) can show temporary local instability, which is precisely the source of excitability.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「極點在右半平面代表甚麼？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "極點在右半平面代表甚麼？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 9：如何檢查數值解可信？

三步：與解析解或守恆量比較；縮小步長或收緊容差看結果是否不變；檢查極端參數下行為是否符合生理常識。三者缺一，圖表都只是「程式的輸出」而非證據。

Three steps: compare with an analytic solution or conserved quantity; shrink the step size or tighten tolerances and check the result is unchanged; and check behaviour at extreme parameters against physiological common sense. Without all three, a figure is only program output, not evidence.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「如何檢查數值解可信？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "如何檢查數值解可信？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 10：敏感度分析應如何報告？

逐一改變參數 ±10–50% 並記錄關鍵輸出變化百分比，畫 tornado 圖排序；同時交代基準值來源。只報「有影響」而不給方向與量級，無法支持設計決策。

Vary parameters one at a time by ±10–50%, record the percentage change in key outputs, rank them in a tornado plot, and state the source of baseline values. Reporting only that something has an effect, without direction and magnitude, cannot support design decisions.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「敏感度分析應如何報告？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "敏感度分析應如何報告？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### Deep Dive 1：從 odeint 遷移到 solve_ivp

兩者差異不在精度而在控制權：solve_ivp 可選方法、設容差、用事件偵測峰值與閾值穿越。遷移時注意函數簽名由 f(y,t) 變為 f(t,y)，這是移植舊碼最常見的靜默錯誤。

The difference is not accuracy but control: solve_ivp lets you choose the method, set tolerances, and use events to detect peaks and threshold crossings. When migrating, note that the function signature changes from f(y,t) to f(t,y), the most common silent error when porting old code.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「從 odeint 遷移到 solve_ivp」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "從 odeint 遷移到 solve_ivp", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 2：Bode 圖與生理共振

二階系統頻率響應在 ω≈ω_n√(1−2ζ²) 附近出現共振峰；動脈系統約 5–10 Hz 的共振與壓力波形增強有關。原文 Lab 2 的 Bode 段落應與極點圖對照閱讀。

The second-order frequency response peaks near ω≈ω_n√(1−2ζ²); arterial resonance around 5–10 Hz relates to pressure-wave amplification. The Bode section of the original Lab 2 should be read alongside the pole plot.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「Bode 圖與生理共振」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "Bode 圖與生理共振", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 3：閾值與強度–時間曲線

基強度（rheobase）是無限長刺激下引發動作電位的最小電流，時值（chronaxie）是兩倍基強度下所需的最短時寬。兩者把「閾值」由單一數字變成一條曲線，是電刺激設計的基礎。

Rheobase is the smallest current of infinite duration that triggers an action potential, and chronaxie is the shortest duration needed at twice rheobase. Together they turn threshold from a single number into a curve, the basis of electrical stimulation design.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「閾值與強度–時間曲線」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "閾值與強度–時間曲線", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 4：二室模型的雙指數

二室靜脈推注濃度為 A·e^(−αt)+B·e^(−βt)：α 相為分佈、β 相為終末消除。用終末半衰期推算給藥間隔時，須確認已進入 β 相，否則會高估消除速度。

Two-compartment IV bolus concentration is A·e^(−αt)+B·e^(−βt): the α phase is distribution and the β phase is terminal elimination. When using the terminal half-life to set dosing intervals, confirm the β phase has been reached, otherwise elimination speed is overestimated.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「二室模型的雙指數」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "二室模型的雙指數", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 5：可辨識性 Identifiability

若兩個參數永遠以乘積形式出現，數據只能辨識乘積而非各自數值。此時應固定其中一個為文獻值或重新參數化，並在報告中明言，否則信賴區間會假性地窄或寬。

If two parameters always appear as a product, the data can identify only the product, not each value. Fix one at a literature value or reparameterise, and state this in the report, otherwise confidence intervals will be falsely narrow or wide.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「可辨識性 Identifiability」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "可辨識性 Identifiability", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 詳解 1 Solution 1：k_e=0.1 hr⁻¹ 的半衰期

t½=ln2/0.1=6.93 hr；τ=10 hr。

### 詳解 2 Solution 2：500 mg、V_d=50 L 的 C(0)

C(0)=500/50=10 mg/L。

### 詳解 3 Solution 3：24 小時後濃度

C(24)=10e^(−2.4)≈0.907 mg/L，約為初值的 9.07%。

C(24)=10e^(−2.4)≈0.907 mg/L, about 9.07% of the initial value.

### 詳解 4 Solution 4：ζ=0.3 超調量

M_p=e^(−0.3π/√0.91)=e^(−0.988)≈37.2–37.4%。

### 詳解 5 Solution 5：ω_n=10、ζ=0.5 的極點

s=−5±j8.66，欠阻尼，振盪衰減。

s=−5±j8.66, underdamped with decaying oscillation.

### 詳解 6 Solution 6：100 mg 每 12 小時穩態峰值

累積因子 1/(1−e^(−1.2))≈1.431；C_max,ss=2×1.431≈2.86 mg/L，C_min,ss≈0.86 mg/L。

Accumulation factor 1/(1−e^(−1.2))≈1.431; C_max,ss=2×1.431≈2.86 mg/L and C_min,ss≈0.86 mg/L.

### 詳解 7 Solution 7：達穩態時間

約 4–5 個 t½，即 27.7–34.7 hr，與劑量無關。

About 4–5 half-lives, i.e. 27.7–34.7 hr, independent of dose.

### 詳解 8 Solution 8：清除率 CL

CL=k_e·V_d=0.1×50=5 L/hr。

### 詳解 9 Solution 9：HH 去極化電流

鈉離子內流（m 快速活化）；再極化主要靠鉀離子外流與鈉通道失活（h 下降）。

Sodium influx (fast m activation); repolarisation is mainly potassium efflux and sodium-channel inactivation (falling h).

### 詳解 10 Solution 10：安定時間 ζ=0.6、ω_n=5

t_s≈4/(0.6×5)=1.33 s（2% 準則）。

t_s≈4/(0.6×5)=1.33 s (2% criterion).

## 學者與歷史脈絡 Scholars and Historical Context

- Hodgkin, A.L. & Huxley, A.F. (1952) 以電壓鉗數據建立動作電位的定量模型，1963 年獲諾貝爾生理學或醫學獎。
  Hodgkin, A.L. & Huxley, A.F. (1952) used voltage-clamp data to build a quantitative model of the action potential and received the Nobel Prize in Physiology or Medicine in 1963.
- Frank, O. (1899) 提出 Windkessel（氣室）概念描述動脈彈性儲血——原文誤寫為「Windkessel, O.」，應更正為 Otto Frank。
  Frank, O. (1899) proposed the Windkessel (air-chamber) concept to describe arterial elastic blood storage — the original incorrectly wrote “Windkessel, O.”, which should be corrected to Otto Frank.
- Sheiner, L.B. & Beal, S.L. (1980) 提出群體藥物動力學的非線性混合效應方法，奠定 NONMEM 的統計基礎。
  Sheiner, L.B. & Beal, S.L. (1980) proposed the nonlinear mixed-effects approach for population pharmacokinetics, laying the statistical foundation for NONMEM.
- Keener, J. & Sneyd, J. (2009)《Mathematical Physiology》——原文誤寫為「Keenan et al. (2017)」，作者與年份均應更正。
  Keener, J. & Sneyd, J. (2009), Mathematical Physiology — the original incorrectly wrote “Keenan et al. (2017)”; both the author name and the year should be corrected.

- Hodgkin, A.L. & Huxley, A.F. (1952) built a quantitative model of the action potential from voltage-clamp data and received the Nobel Prize in Physiology or Medicine in 1963.
- Frank, O. (1899) proposed the Windkessel (air-chamber) concept for arterial elastic blood storage — the original miswrote this as “Windkessel, O.” and it should be corrected to Otto Frank.
- Sheiner, L.B. & Beal, S.L. (1980) proposed nonlinear mixed-effects methods for population pharmacokinetics, laying the statistical foundation of NONMEM.
- Keener, J. & Sneyd, J. (2009), Mathematical Physiology — the original miswrote this as “Keenan et al. (2017)”; both author and year should be corrected.

## 自我檢查清單 Self-Check Checklist

- [ ] 能手算 t½、τ、CL 並互換
  Be able to calculate t½, τ and CL by hand and convert among them.
- [ ] 能用 solve_ivp 解一室與二階系統並與解析解核對
  Be able to use solve_ivp to solve one-compartment and second-order systems and check the results against analytic solutions.
- [ ] 能解釋 ζ 對超調、峰值時間、安定時間的影響
  Be able to explain how ζ affects overshoot, peak time and settling time.
- [ ] 能寫出 HH 膜方程並說明 m、h、n 的生理角色
  Be able to write the HH membrane equation and explain the physiological roles of m, h and n.
- [ ] 處理 α_m、α_n 奇點而不產生 NaN
  Handle the α_m and α_n singularities without producing NaN.
- [ ] 擬合後報告殘差與參數不確定性
  After fitting, report the residuals and parameter uncertainty.
- [ ] 圖表含單位、圖例與參數來源
  Figures include units, legends and parameter sources.
- [ ] 程式可由他人以相同種子重現
  The code can be reproduced by others using the same seed.

- [ ] Can hand-calculate t½, τ and CL and convert between them
- [ ] Can solve one-compartment and second-order systems with solve_ivp and check against analytic solutions
- [ ] Can explain the effects of ζ on overshoot, peak time and settling time
- [ ] Can write the HH membrane equation and explain the physiological roles of m, h and n
- [ ] Handles the α_m and α_n singularities without NaN
- [ ] Reports residuals and parameter uncertainty after fitting
- [ ] Figures include units, legends and parameter sources
- [ ] Code is reproducible by others with the same seed

## References

- Hodgkin, A.L. & Huxley, A.F. (1952). A quantitative description of membrane current and its application to conduction and excitation in nerve. Journal of Physiology, 117(4), 500–544.
- Keener, J. & Sneyd, J. (2009). Mathematical Physiology (2nd ed.). Springer.
- Cobelli, C. & Carson, E. (2008). Introduction to Modeling in Physiology and Medicine. Academic Press.
- Rowland, M. & Tozer, T.N. (2011). Clinical Pharmacokinetics and Pharmacodynamics (4th ed.). Lippincott Williams & Wilkins.
- Sheiner, L.B. & Beal, S.L. (1980). Evaluation of methods for estimating population pharmacokinetic parameters. Journal of Pharmacokinetics and Biopharmaceutics, 8(6), 553–571.
- Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. Nature Methods, 17, 261–272.

---
*本文件為 HKU BME Bootcamp 教材重寫版，保留原文正確事實並修正明顯錯誤；引用均為真實出版物，學生引用前應核對圖書館館藏版本。This rewrite preserves correct facts from the original, corrects clear errors, and cites only real publications.*

*This document is the HKU BME Bootcamp teaching-material rewrite; it preserves the correct facts from the original and corrects clear errors. All citations are real publications, and students should check the library holdings edition before citing them.*
