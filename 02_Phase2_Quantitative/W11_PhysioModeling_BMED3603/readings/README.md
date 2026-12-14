# Week 11 Readings — Physiological Modeling (ODEs) 附註閱讀指南 (BMED3603)

> **課程 Course**：BMED3603　|　**類型 Type**：Readings 附註閱讀指南　|　**建議時間 Suggested time**：閱讀 4–6 小時 hours
> **Course**: BMED3603 | **Type**: Readings — annotated reading guide | **Suggested time**: 4–6 hours of reading
> **先修 Prerequisites**：微積分與線性 ODE 基礎
> **Prerequisites**: foundations of calculus and linear ODEs

## 導讀 Introduction

本指南把原文閱讀清單改寫為附註版：每項閱讀交代「讀甚麼、為何讀、讀到哪裡、如何自測」。原文有兩處書目錯誤必須更正：《Mathematical Physiology》作者是 Keener & Sneyd（2009 年第二版），不是原文所寫的 Keenan et al. (2017)；Windkessel 概念出自 Otto Frank（1899），不是「Windkessel, O.」。其餘原文事實（Hodgkin & Huxley 1952、參數參考值、評估對齊）保留。閱讀順序建議：先教材建立方程直覺，再讀原始論文看參數如何由實驗得出，最後用線上資源核對數值方法。

This guide rewrites the original reading list in annotated form: each item states what to read, why, how far, and how to self-test. Two bibliographic errors in the original must be corrected: Mathematical Physiology is by Keener & Sneyd (second edition, 2009), not “Keenan et al. (2017)” as the original wrote; and the Windkessel concept comes from Otto Frank (1899), not “Windkessel, O.”. Other original facts (Hodgkin & Huxley 1952, reference parameter values, assessment alignment) are retained. Suggested order: first build equation intuition from textbooks, then read the primary papers to see how parameters came from experiments, and finally check numerical methods in online resources.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「生理建模閱讀」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "生理建模閱讀", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

## 中英對照概念表 Bilingual Concept Table

| 中文概念 | English term | 符號 Symbol | 定義要點 Definition | 常見誤解 Common pitfall |
|---|---|---|---|---|
| 電壓鉗 | voltage clamp | — | 固定膜電位量測離子電流的技術 | 以為它量測電壓變化 |
| 示蹤劑動力學 | tracer kinetics | — | 以標記物質追蹤流量與容積 | 與藥代混淆（原理相通、目的不同） |
| 特徵阻抗 | characteristic impedance | Z_c | 無反射時壓力與流量之比 | 與外周阻力混淆 |
| 脈搏波速度 | pulse wave velocity | c | 壓力波沿動脈傳播速度，僵硬時升高 | 與血流速度混淆（相差約十倍） |
| 房室模型 | compartmental model | — | 以均勻混合的房室近似分佈 | 以為房室對應解剖器官 |
| 穩態增益 | steady-state gain | K | 輸入恆定時輸出與輸入之比 | 與時間常數混淆 |
| 卷積 | convolution | * | 輸入歷史加權疊加決定輸出 | 只記公式不理解記憶效應 |
| 細胞模型標記語言 | CellML | — | 生理模型的標準交換格式（Physiome） | 以為是程式語言 |
| 模型庫 | BioModels Database | — | 經策展的定量生物模型庫 | 直接套用參數不核對條件 |
| 評估對齊 | assessment alignment | — | 閱讀與測驗考點的對應關係 | 只讀不做題 |

## 核心方程 Core Equations

$$\tau\dot{y}+y=Kx(t)$$

一階標準式（原文方程 1）：閱讀 Keener & Sneyd 第 1 章時對照此式理解 τ 與 K。

First-order standard form (original equation 1): when reading Chapter 1 of Keener & Sneyd, use this equation to understand τ and K.

$$\ddot{y}+2\zeta\omega_n\dot{y}+\omega_n^2y=\omega_n^2x(t),\qquad s=-\zeta\omega_n\pm\omega_n\sqrt{\zeta^2-1}$$

二階標準式與特徵根（原文方程 5、8）：ζ 與 1 的比較決定根的性質。

Second-order standard form and characteristic roots (original equations 5 and 8): comparison of ζ with 1 decides the nature of the roots.

$$C\dot{V}=-(I_{Na}+I_K+I_L),\quad I_{Na}=\bar{g}_{Na}m^3h(V-E_{Na}),\quad I_K=\bar{g}_Kn^4(V-E_K)$$

HH 方程（原文 12–14）：注意原文平衡電位 V_Na=+60、V_K=−90、V_L=−70 mV 為近似教材值，與原論文約定不同，閱讀時須註明。

HH equations (original 12–14): note that the original equilibrium potentials V_Na=+60, V_K=−90 and V_L=−70 mV are approximate textbook values differing from the original paper's convention, and this must be stated when reading.

$$RC\dot{P}+P=RQ(t),\qquad Z_c=\frac{\rho c}{A}$$

二元素 Windkessel 與特徵阻抗（原文 22、24）：Z_c 由血液密度 ρ、脈搏波速度 c 與截面積 A 決定。

Two-element Windkessel and characteristic impedance (original 22 and 24): Z_c is set by blood density ρ, pulse-wave velocity c and cross-sectional area A.

## 全局流程圖 Overview Diagrams（圖 1–2）

```mermaid
flowchart TD
    A["教材建立直覺 Textbook intuition"] --> B["原始論文看證據 Primary papers"]
    B --> C["線上資源核對方法 Online verification"]
    C --> D["做題自測 Self-testing"]
    D --> E["整理參數表 Compile parameter table"]
    E -->|"驗證不通過 validation fails"| B
    E -->|"驗證通過 validation passes"| F["臨床或工程決策 Clinical / engineering decision"]
```

```mermaid
mindmap
  root((生理建模閱讀))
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

### 心智模型 1：先方程後論文 Equations first

先掌握一階、二階、HH、房室、Windkessel 五組方程的形狀，再讀論文看參數來源，閱讀效率最高。

First master the shapes of the five equation sets — first-order, second-order, HH, compartmental and Windkessel — then read papers for parameter sources; this is the most efficient reading order.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「先方程後論文 Equations first」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "先方程後論文 Equations first", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 2：參數表即地圖 Parameter table as map

原文參數表（C=1 μF/cm²、ḡ_Na=120、ḡ_K=36、ḡ_L=0.3 mS/cm²、R=1.0–1.5、順應性 1.5–2.0）是全週數量級地圖，專題參數偏離此範圍須解釋。

The original parameter table (C=1 μF/cm², ḡ_Na=120, ḡ_K=36, ḡ_L=0.3 mS/cm², R=1.0–1.5, compliance 1.5–2.0) is the order-of-magnitude map for the whole week; project parameters deviating from this range must be explained.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「參數表即地圖 Parameter table as map」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "參數表即地圖 Parameter table as map", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 3：歷史論文讀方法 Historical papers for method

Hodgkin & Huxley（1952）值得讀的是電壓鉗如何分離鈉鉀電流，而非背誦公式；方法遷移性高於結論。

What is worth reading in Hodgkin & Huxley (1952) is how voltage clamp separated sodium and potassium currents, not memorising formulas; methods transfer better than conclusions.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「歷史論文讀方法 Historical papers for method」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "歷史論文讀方法 Historical papers for method", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 4：模型庫讀假設 Model repositories for assumptions

CellML 與 BioModels 的模型附帶假設與單位，閱讀時先看假設段落再看方程，避免誤用。

Models in CellML and BioModels come with assumptions and units; read the assumptions section before the equations to avoid misuse.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「模型庫讀假設 Model repositories for assumptions」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "模型庫讀假設 Model repositories for assumptions", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 5：評估對齊讀書 Assessment-aligned reading

原文列明 Problem Set 2、Quiz 2、Lab 2 的對齊關係；每讀完一節即做對應題目，是最有效的複習。

The original lists the alignment of Problem Set 2, Quiz 2 and Lab 2; doing the corresponding questions after each section is the most effective revision.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「評估對齊讀書 Assessment-aligned reading」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "評估對齊讀書 Assessment-aligned reading", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 分歧 1：讀教材還是讀原始論文？

**甲方最強論點 Strongest case for A**：教材整理過、符號統一、附習題，適合建立框架。

Textbooks are organised, use unified notation and include exercises, suiting framework building.

**乙方最強論點 Strongest case for B**：原始論文呈現證據與不確定性，避免教材的過度簡化。

Primary papers present evidence and uncertainty and avoid textbook oversimplification.

**本教材的判斷 Judgement**：兩者都要：教材建框架、論文學判斷；時間有限時教材優先，專題引用必須追溯原始來源。

Both are needed: textbooks for the framework and papers for judgement; with limited time, textbooks come first, and project citations must trace back to primary sources.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「讀教材還是讀原始論文？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "讀教材還是讀原始論文？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 2：MATLAB 還是 Python 資源？

**甲方最強論點 Strongest case for A**：原文同時列 MATLAB ode45 與 SciPy；MATLAB 在部分醫院與實驗室仍常見。

The original lists both MATLAB ode45 and SciPy; MATLAB remains common in some hospitals and laboratories.

**乙方最強論點 Strongest case for B**：Python 免費、可重現、與本 bootcamp 程式一致。

Python is free, reproducible, and consistent with the code in this bootcamp.

**本教材的判斷 Judgement**：概念相通（ode45≈RK45、ode15s≈BDF）；本課程以 Python 為主，閱讀 MATLAB 文件時對照方法名稱即可。

The concepts correspond (ode45≈RK45, ode15s≈BDF); this course centres on Python, and MATLAB documentation can be read by matching method names.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「MATLAB 還是 Python 資源？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "MATLAB 還是 Python 資源？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 3：參數參考值可否直接用於專題？

**甲方最強論點 Strongest case for A**：參考值來自文獻、量級可信，可節省查證時間。

Reference values come from the literature with credible magnitudes and save verification time.

**乙方最強論點 Strongest case for B**：參數依物種、溫度、人群而異，直接套用可能系統性錯誤。

Parameters vary with species, temperature and population, so direct adoption can be systematically wrong.

**本教材的判斷 Judgement**：可作初始值與數量級核對，專題報告須註明來源並做敏感度分析。

They can serve as initial values and magnitude checks; project reports must state sources and perform sensitivity analysis.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「參數參考值可否直接用於專題？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "參數參考值可否直接用於專題？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

## 附註閱讀清單 Annotated Reading List

### 主要教材 Primary Textbooks
- **Keener, J. & Sneyd, J. (2009)**《Mathematical Physiology》第二版，Springer，第 1–4 章。附註：原文誤寫作者與年份，已更正。讀法：先讀細胞動力學章節的方程推導，習題選做與 HH、房室相關者；自測：能不看書寫出膜方程。
  Keener, J. & Sneyd, J. (2009), Mathematical Physiology, second edition, Springer, Chapters 1–4. Note: the original misstated the authors and year; this has been corrected. How to read: begin with the equation derivations in the cellular-dynamics chapters, select the exercises relating to HH and compartments, and self-test by writing out the membrane equation without looking at the book.
- **Cobelli, C. & Carson, E. (2008)**《Introduction to Modeling in Physiology and Medicine》，Academic Press，第 1–6 章。附註：系統辨識與模型驗證的權威入門；自測：能列出驗證四層。
  Cobelli, C. & Carson, E. (2008), Introduction to Modeling in Physiology and Medicine, Academic Press, Chapters 1–6. Note: an authoritative introduction to system identification and model validation; self-test by listing the four layers of validation.
- **Murray, J.D. (2002)**《Mathematical Biology I》第三版，Springer，第 1–3 章。附註：數學推導最完整，適合想補積分因子與穩定性分析者。
  Murray, J.D. (2002), Mathematical Biology I, third edition, Springer, Chapters 1–3. Note: the mathematical derivations are the most complete here, suiting readers who want to strengthen integrating factors and stability analysis.

English annotations for the primary textbooks: Keener & Sneyd (2009), Mathematical Physiology, second edition, Springer, Chapters 1–4 — the original miswrote author and year, now corrected; read the equation derivations in the cellular-dynamics chapters first, choose HH- and compartment-related exercises, and self-test by writing the membrane equation from memory. Cobelli & Carson (2008), Introduction to Modeling in Physiology and Medicine, Academic Press, Chapters 1–6 — an authoritative introduction to system identification and model validation; self-test by listing the four validation layers. Murray (2002), Mathematical Biology I, third edition, Springer, Chapters 1–3 — the most complete mathematical derivations, for readers strengthening integrating factors and stability analysis.

### HKU 課程材料 HKU Course Materials
- BMED3603（HKU SBME）：一階 ODE、二階系統、房室模型、HH、心血管模型。附註：以課程講義的符號為準，教材符號不同時在筆記旁註對照表。
  BMED3603 (HKU SBME): first-order ODEs, second-order systems, compartmental models, HH, and cardiovascular models. Note: follow the notation in the course lecture notes, and where textbook notation differs, annotate a conversion table beside your notes.

English annotation for HKU course materials: BMED3603 (HKU SBME) covers first-order ODEs, second-order systems, compartmental models, HH and cardiovascular models; follow the notation of the course notes and annotate a conversion table where textbook notation differs.

### 關鍵論文 Key Papers
1. **Hodgkin & Huxley (1952)**《Journal of Physiology》117(4):500–544，1963 年諾貝爾獎。附註：重點讀電流分離方法與 m³h、n⁴ 的擬合理由。
   Hodgkin & Huxley (1952), Journal of Physiology 117(4):500–544; Nobel Prize in 1963. Note: focus on the method for separating currents and the reasoning behind fitting m³h and n⁴.
2. **Frank, O. (1899)** Windkessel 概念來源。附註：原文作者名誤植；現代綜述可讀 Westerhof et al. (2009)。
   Frank, O. (1899), the source of the Windkessel concept. Note: the author's name was misprinted in the original; for a modern review, read Westerhof et al. (2009).
3. **Kety, S.S. (1948/1951)** 示蹤劑量測局部血流。附註：原文引 1948 年方法論文；廣為引用的是 1951 年腦血流工作，引用時註明版本。
   Kety, S.S. (1948/1951), tracer measurement of local blood flow. Note: the original cited the 1948 methods paper; the widely cited work is the 1951 cerebral blood flow study, so state the version when citing it.
4. **Sheppard, C.W. (1948)** 示蹤劑電流與指示劑稀釋理論（原文標題拼寫 Properties of Tracer Currents）。
   Sheppard, C.W. (1948), the theory of tracer currents and indicator dilution (the original title spelling is Properties of Tracer Currents).

English annotations for the key papers: (1) Hodgkin & Huxley (1952), Journal of Physiology 117(4):500–544, Nobel Prize 1963 — focus on the current-separation method and the rationale for fitting m³h and n⁴. (2) Frank, O. (1899), source of the Windkessel concept — author name misprinted in the original; for a modern review read Westerhof et al. (2009). (3) Kety, S.S. (1948/1951), tracer measurement of local blood flow — the original cited the 1948 methods paper, while the widely cited work is the 1951 cerebral blood flow study; state the version when citing. (4) Sheppard, C.W. (1948), tracer currents and indicator-dilution theory.

### 線上資源 Online Resources
- SciPy 文件 solve_ivp：查方法選擇與容差設定。MATLAB ODE 文件：對照 ode45/ode15s 概念。Wolfram Alpha：核對解析解。NIH Physiome / CellML 與 BioModels：查已策展模型及其假設。
  The SciPy documentation for solve_ivp: look up method selection and tolerance settings. The MATLAB ODE documentation: compare the concepts behind ode45/ode15s. Wolfram Alpha: verify analytic solutions. NIH Physiome / CellML and BioModels: look up curated models and their assumptions.

Models in CellML and BioModels come with assumptions and units; read the assumptions section before the equations to avoid misuse.

### 補充閱讀 Supplementary
Artoli (2013)《Physiological Modeling with MATLAB》；Guyton & Hall (2020)《Textbook of Medical Physiology》第 14 版（生理背景）。原文另列 Michaels (1985)，館藏較罕見，建議以 Keener & Sneyd 替代並在引用時核對館藏。

English annotations for supplementary reading: Artoli (2013), Physiological Modeling with MATLAB; Guyton & Hall (2020), Textbook of Medical Physiology, 14th edition, for physiological background. The original also listed Michaels (1985), which is rarely held in libraries; Keener & Sneyd is recommended instead, with holdings checked when citing.

## 週目標與評估對齊 Objectives and Assessment
原文八項目標保留：建立一階 ODE、積分因子求解、二階分類、單/雙室藥代、HH 結構、Windkessel 二/三元素、歐拉與 RK4、敏感度分析。評估：Problem Set 2、Quiz 2、Lab 2（HH 模擬）。

English version of the weekly objectives and assessment alignment: the original eight objectives are retained — formulating first-order ODEs, solving by integrating factor, classifying second-order systems, one- and two-compartment pharmacokinetics, HH structure, two- and three-element Windkessel models, Euler and RK4 methods, and sensitivity analysis. Assessment: Problem Set 2, Quiz 2, and Lab 2 (HH simulation).

## 十個深度理解問題 Ten Deep Understanding Questions

### 深度問題 1：為何更正 Keener & Sneyd 的書目？

錯誤書目使學生查不到書、引用被扣分；學術寫作中書目準確性是基本要求，本指南逐項核對作者與年份。

Wrong bibliography means students cannot find the book and lose citation marks; bibliographic accuracy is a basic requirement in academic writing, and this guide checks every author and year.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「為何更正 Keener & Sneyd 」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "為何更正 Keener & Sneyd ", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 2：HH 平衡電位為何有多套數值？

物種、溫度、離子濃度與電位約定不同；引用時必須連同條件一起報告，孤立數字無意義。

Species, temperature, ion concentrations and potential conventions differ; citations must report the conditions together with the values, because isolated numbers are meaningless.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「HH 平衡電位為何有多套數值？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "HH 平衡電位為何有多套數值？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 3：閱讀原始論文的重點是甚麼？

方法如何產生證據、假設在哪裡、不確定性多大；結論數字反而最易過時。

How the method produced the evidence, where the assumptions lie, and how large the uncertainty is; conclusion numbers date fastest.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「閱讀原始論文的重點是甚麼？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "閱讀原始論文的重點是甚麼？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 4：CellML 模型可直接用於專題嗎？

可作起點，但須核對單位、物種與參數條件，並在報告中引用模型來源與版本。

They can be a starting point, but units, species and parameter conditions must be checked, and the model source and version cited in the report.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「CellML 模型可直接用於專題嗎？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "CellML 模型可直接用於專題嗎？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 5：τ 與頻寬的關係？

一階系統截止頻率 f_c=1/(2πτ)；τ 愈小頻寬愈大、反應愈快，原文反思題 5 的答案。

First-order cutoff frequency f_c=1/(2πτ); smaller τ means wider bandwidth and faster response — the answer to original reflection question 5.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「τ 與頻寬的關係？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "τ 與頻寬的關係？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 6：m³h 冪次的來源？

擬合鈉電導上升延遲的經驗冪次，後由多亞基通道結構獲得機制詮釋。

Empirical powers fitting the delayed rise of sodium conductance, later given a mechanistic interpretation by multi-subunit channel structure.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「m³h 冪次的來源？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "m³h 冪次的來源？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 7：Windkessel 為何至今仍用？

參數少、可由臨床波形辨識、抓住了儲血–放血的主要物理；複雜模型未必帶來成比例的臨床增益。

Few parameters, identifiable from clinical waveforms, and capturing the main physics of blood storage and discharge; complex models do not necessarily bring proportional clinical gain.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「Windkessel 為何至今仍用？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "Windkessel 為何至今仍用？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 8：房室與解剖器官的關係？

房室是動力學近似而非解剖劃分；同一器官可分屬多個房室，同一房室可包含多個組織。

Compartments are dynamical approximations, not anatomical divisions; one organ can belong to several compartments and one compartment can contain several tissues.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「房室與解剖器官的關係？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "房室與解剖器官的關係？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 9：如何自測閱讀成效？

合上書寫出五組方程、解釋每個參數、做一題對應習題；做不到即未讀懂。

Close the book, write the five equation sets, explain every parameter, and do one corresponding exercise; if you cannot, you have not understood the reading.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「如何自測閱讀成效？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "如何自測閱讀成效？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 10：補充閱讀如何取捨？

先確保必讀與評估對齊，補充閱讀按專題選項挑選，避免平均用力。

First secure the required reading and assessment alignment; choose supplementary reading by project option rather than spreading effort evenly.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「補充閱讀如何取捨？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "補充閱讀如何取捨？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### Deep Dive 1：電壓鉗如何分離電流

固定電位後，鈉鉀電流時間過程不同，加上離子取代與藥物阻斷，可分別量測；HH 參數全部由此而來。

With potential fixed, sodium and potassium currents have different time courses, and with ion substitution and drug blockade they can be measured separately; all HH parameters come from this.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「電壓鉗如何分離電流」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "電壓鉗如何分離電流", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 2：指示劑稀釋原理

注入已知量示蹤劑、量測濃度–時間曲線，曲線下面積反比於流量；Kety 與 Sheppard 的工作奠定此法。

Inject a known amount of tracer and measure the concentration–time curve; the area under the curve is inversely proportional to flow. The work of Kety and Sheppard founded this method.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「指示劑稀釋原理」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "指示劑稀釋原理", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 3：三元素 Windkessel 方程

原文方程 23 形式較繁，閱讀時先理解 Z_c 的高頻角色，再處理代數；專題可用二元素並說明取捨。

Original equation 23 is algebraically involved; when reading, first understand the high-frequency role of Z_c, then handle the algebra. Projects may use the two-element model and explain the trade-off.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「三元素 Windkessel 方程」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "三元素 Windkessel 方程", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 4：線性化與工作點

心血管與神經系統皆非線性，線性分析只在工作點附近成立；閱讀教材時標出每處線性化假設。

Cardiovascular and nervous systems are both nonlinear, and linear analysis holds only near an operating point; mark every linearisation assumption when reading textbooks.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「線性化與工作點」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "線性化與工作點", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 5：模型庫的策展標準

BioModels 模型經策展核對可重現性；引用時報告模型編號與版本，方便他人追溯。

BioModels models are curated for reproducibility; report the model identifier and version when citing so others can trace it.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「模型庫的策展標準」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "模型庫的策展標準", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 詳解 1 Solution 1：一階標準式

τẏ+y=Kx(t)。

### 詳解 2 Solution 2：特徵根

s=−ζω_n±ω_n√(ζ²−1)。

### 詳解 3 Solution 3：HH 鈉電流

ḡ_Na m³h(V−E_Na)。

### 詳解 4 Solution 4：清除率

CL=k_e·V_d。

### 詳解 5 Solution 5：半衰期

ln2/k_e≈0.693τ。

### 詳解 6 Solution 6：Windkessel 二元素

RC·dP/dt+P=RQ(t)。

### 詳解 7 Solution 7：特徵阻抗

Z_c=ρc/A。

### 詳解 8 Solution 8：截止頻率

f_c=1/(2πτ)。

### 詳解 9 Solution 9：口服一室方程

dC/dt=−k_eC+k_aD·e^(−k_a t)/V_d（原文方程 18，F=1 時）。

dC/dt=−k_eC+k_aD·e^(−k_a t)/V_d (original equation 18, for F=1).

### 詳解 10 Solution 10：門控穩態

x∞=α_x/(α_x+β_x)。

## 學者與歷史脈絡 Scholars and Historical Context

- Hodgkin, A.L. & Huxley, A.F. (1952) 動作電位定量描述。
  Hodgkin, A.L. & Huxley, A.F. (1952): the quantitative description of the action potential.
- Frank, O. (1899) Windkessel 概念。
  Frank, O. (1899): the Windkessel concept.
- Keener, J. & Sneyd, J. (2009)《Mathematical Physiology》第二版。
  Keener, J. & Sneyd, J. (2009): Mathematical Physiology, second edition.
- Cobelli, C. & Carson, E. (2008) 生理與醫學建模入門。
  Cobelli, C. & Carson, E. (2008): an introduction to modelling in physiology and medicine.

- Hodgkin, A.L. & Huxley, A.F. (1952), the quantitative description of the action potential.
- Frank, O. (1899), the Windkessel concept.
- Keener, J. & Sneyd, J. (2009), Mathematical Physiology, second edition.
- Cobelli, C. & Carson, E. (2008), an introduction to physiological and medical modelling.

## 自我檢查清單 Self-Check Checklist

- [ ] 書目已更正並能查到館藏
  The bibliography has been corrected and the holdings can be found.
- [ ] 五組核心方程能默寫
  The five core sets of equations can be written from memory.
- [ ] 參數表數量級熟記
  The orders of magnitude in the parameter table are memorised.
- [ ] 每項必讀有自測題
  Every required reading item has a self-test question.
- [ ] 評估對齊清楚
  The assessment alignment is clear.
- [ ] 引用格式統一
  The citation format is uniform.

- [ ] Bibliography corrected and holdings findable
- [ ] Five core equation sets can be written from memory
- [ ] Parameter-table magnitudes memorised
- [ ] Every required item has a self-test question
- [ ] Assessment alignment clear
- [ ] Citation format uniform

## References

- Hodgkin, A.L. & Huxley, A.F. (1952). Journal of Physiology, 117(4), 500–544.
- Keener, J. & Sneyd, J. (2009). Mathematical Physiology (2nd ed.). Springer.
- Cobelli, C. & Carson, E. (2008). Introduction to Modeling in Physiology and Medicine. Academic Press.
- Murray, J.D. (2002). Mathematical Biology I (3rd ed.). Springer.
- Westerhof, N. et al. (2009). The arterial Windkessel. Medical & Biological Engineering & Computing, 47, 131–141.
- Guyton, A.C. & Hall, J.E. (2020). Textbook of Medical Physiology (14th ed.). Elsevier.

---
*本文件為 HKU BME Bootcamp 教材重寫版，保留原文正確事實並修正明顯錯誤；引用均為真實出版物，學生引用前應核對圖書館館藏版本。This rewrite preserves correct facts from the original, corrects clear errors, and cites only real publications.*
