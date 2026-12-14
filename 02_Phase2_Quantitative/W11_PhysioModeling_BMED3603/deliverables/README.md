# Week 11 Deliverables — Physiological Modeling 作業與專題 (BMED3603)

> **課程 Course**：BMED3603　|　**類型 Type**：Deliverables 作業規格與範例　|　**建議時間 Suggested time**：一週 one week
> **Course**: BMED3603 | **Type**: Deliverables — assignment specifications and worked examples | **Suggested time**: one week
> **先修 Prerequisites**：Week 11 notes 與 code lab；SciPy 參數擬合
> **Prerequisites**: the Week 11 notes and code lab; parameter fitting with SciPy

## 導讀 Introduction

本文件保留原文三份交付物的結構與分數：Deliverable 1 ODE 建模習題集（50 分，PDF + .ipynb，Week 11 週日 23:59 HKT 截止）、Deliverable 2 生理建模專題（50 分，四選一）、Deliverable 3 模型驗證挑戰（加分 5 分）。重寫版逐題給出完整範例計算與評分要點，讓學生在提交前能自我核對數量級與單位；範例是「及格線以上的示範」，不是唯一答案——參數來源不同、假設交代清楚的答案同樣得分。提交檔名沿用原文格式 [StudentID]_W11_[DeliverableName].[ext]，並附 requirements.txt。

This document retains the structure and marks of the original three deliverables: Deliverable 1, an ODE modelling problem set (50 marks, PDF + .ipynb, due Sunday of Week 11 at 23:59 HKT); Deliverable 2, a physiological modelling project (50 marks, choose one of four); and Deliverable 3, a model validation challenge (5 bonus marks). The rewrite gives complete worked calculations and marking points for each question so students can self-check magnitudes and units before submission; the examples demonstrate above-pass standard, not the only answer — answers with different parameter sources and clearly stated assumptions also score. File names follow the original format [StudentID]_W11_[DeliverableName].[ext], with requirements.txt attached.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「生理建模作業」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "生理建模作業", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

## 中英對照概念表 Bilingual Concept Table

| 中文概念 | English term | 符號 Symbol | 定義要點 Definition | 常見誤解 Common pitfall |
|---|---|---|---|---|
| 治療窗 | therapeutic window | 2–8 mg/L | 有效且毒性可接受的濃度範圍（原文 P1） | 以為窗內濃度愈高愈好 |
| 靜脈推注 | IV bolus | D | 短時間把全部劑量注入靜脈 | 與持續輸注混淆 |
| 超調量 | percent overshoot | M_p | 階躍響應峰值超出穩態的百分比 | ζ≥1 時仍套用超調公式 |
| 安定時間 | settling time | t_s | 響應進入並停留在誤差帶內的時間 | 不交代 2% 或 5% 準則 |
| 基強度 | rheobase | I_rh | 無限長刺激引發反應的最小電流 | 與閾值電壓混淆 |
| 不應期 | refractory period | — | 動作電位後不能或難以再激發的時段 | 以為是通道「疲勞」 |
| 信賴區間 | confidence interval | 95% CI | 參數估計的不確定範圍 | 解讀為「真值有 95% 機率在此區間」 |
| 決定係數 | coefficient of determination | R² | 模型解釋的變異比例 | 以為 R² 高即模型正確 |
| 敏感度分析 | sensitivity analysis | ±50% | 改變參數觀察輸出變化（原文專題要求） | 同時改多個參數而無法歸因 |
| 最小模型 | minimal model | — | 葡萄糖–胰島素調節的精簡模型（Bergman） | 以為參數少即不準確 |

## 核心方程 Core Equations

$$C(t)=\frac{D}{V_d}e^{-k_e t},\qquad t_{1/2}=\frac{\ln2}{k_e},\qquad \tau=\frac{1}{k_e}$$

P1 核心：V_d=40 L、k_e=0.15 hr⁻¹ 得 t½=4.62 hr、τ=6.67 hr；500 mg 推注 C(0)=12.5 mg/L，已高於治療窗上限 8 mg/L——這正是題目要學生察覺的臨床訊息。

Core of P1: V_d=40 L and k_e=0.15 hr⁻¹ give t½=4.62 hr and τ=6.67 hr; a 500 mg bolus gives C(0)=12.5 mg/L, already above the therapeutic-window ceiling of 8 mg/L — exactly the clinical message the question wants students to notice.

$$M_p=e^{-\zeta\pi/\sqrt{1-\zeta^2}},\quad t_p=\frac{\pi}{\omega_n\sqrt{1-\zeta^2}},\quad t_s\approx\frac{4}{\zeta\omega_n}$$

P2 核心（ω_n=3 rad/s、ζ=0.3）：M_p≈37.4%、t_p≈1.10 s、t_s≈4.44 s（2% 準則）。

Core of P2 (ω_n=3 rad/s, ζ=0.3): M_p≈37.4%, t_p≈1.10 s, t_s≈4.44 s (2% criterion).

$$C_{\max,ss}=\frac{D/V_d}{1-e^{-k_e\tau_{dose}}},\qquad C_{\min,ss}=C_{\max,ss}e^{-k_e\tau_{dose}}$$

多劑量穩態峰谷。P1(e) 須先由 P1(d) 的給藥間隔代入；若間隔取 8 hr、D=200 mg，則 C_max,ss≈7.16 mg/L、C_min,ss≈2.16 mg/L——注意谷值低於 3 mg/L 目標，顯示間隔須再縮短或劑量須調整，這種自我一致性檢查是高分關鍵。

Multiple-dose steady-state peak and trough. P1(e) must use the interval from P1(d); with an 8 hr interval and D=200 mg, C_max,ss≈7.16 mg/L and C_min,ss≈2.16 mg/L — note the trough is below the 3 mg/L target, showing the interval must be shortened or the dose adjusted. This self-consistency check is key to high marks.

$$R^2=1-\frac{\sum_i (C_i-\hat{C}_i)^2}{\sum_i (C_i-\bar{C})^2}$$

P4 擬合優度。R² 必須連同殘差圖一起報告；系統性殘差圖案代表模型結構錯誤，即使 R² 接近 1 也不合格。

Goodness of fit for P4. R² must be reported together with a residual plot; a systematic residual pattern means the model structure is wrong, and the answer fails even if R² is close to 1.

## 全局流程圖 Overview Diagrams（圖 1–2）

```mermaid
flowchart TD
    A["讀題與單位檢查 Read and check units"] --> B["手算數量級 Hand-calculate magnitudes"]
    B --> C["程式模擬 Simulate"]
    C --> D["圖表與臨床詮釋 Figures and clinical interpretation"]
    D --> E["自我核對評分表 Self-check against rubric"]
    E -->|"驗證不通過 validation fails"| B
    E -->|"驗證通過 validation passes"| F["臨床或工程決策 Clinical / engineering decision"]
```

```mermaid
mindmap
  root((生理建模作業))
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

### 心智模型 1：先算後跑 Calculate before coding

每題先手算 C(0)、t½、峰值等錨點，程式結果與錨點不符時先查程式而非改手算。

Hand-calculate anchors such as C(0), t½ and peak values for each question first; if program results disagree with the anchors, check the program before changing the hand calculation.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「先算後跑 Calculate before coding」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "先算後跑 Calculate before coding", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 2：治療窗思維 Therapeutic-window thinking

劑量設計是把峰谷同時放進窗內的約束問題：峰值受毒性約束、谷值受療效約束、間隔受病人依從性約束。

Dose design is a constraint problem that places both peak and trough inside the window: the peak is constrained by toxicity, the trough by efficacy, and the interval by patient adherence.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「治療窗思維 Therapeutic-window thinking」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "治療窗思維 Therapeutic-window thinking", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 3：阻尼即臨床表型 Damping as phenotype

ζ 與 ω_n 不是抽象參數：血管僵硬提高 ω_n、心衰降低有效阻尼，P2(c) 要把參數變化翻譯回病理生理。

ζ and ω_n are not abstract parameters: stiff vessels raise ω_n and heart failure lowers effective damping; P2(c) requires translating parameter changes back into pathophysiology.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「阻尼即臨床表型 Damping as phenotype」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "阻尼即臨床表型 Damping as phenotype", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 4：門控即機制 Gating as mechanism

P3 要求由 m、h、n 的時間尺度解釋不應期，而非背誦定義；能畫出三者時間曲線者通常能答對。

P3 requires explaining the refractory period from the timescales of m, h and n rather than reciting definitions; students who can sketch the three time courses usually answer correctly.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「門控即機制 Gating as mechanism」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "門控即機制 Gating as mechanism", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 心智模型 5：專題四選一的取捨 Project choice

二室口服（A）數據易得、Windkessel（B）圖形直觀、葡萄糖最小模型（C）臨床連結強、呼吸氣體交換（D）方程較多；選題應以「能取得驗證數據」為首要準則。

Two-compartment oral dosing (A) has readily available data, Windkessel (B) gives intuitive figures, the glucose minimal model (C) has strong clinical links, and respiratory gas exchange (D) has more equations; choose primarily by whether validation data can be obtained.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「專題四選一的取捨 Project choice」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "專題四選一的取捨 Project choice", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 分歧 1：範例答案會否扼殺創意？

**甲方最強論點 Strongest case for A**：給範例讓學生模仿格式、減少無謂失分，評分更公平。

Examples let students imitate the format, reduce pointless mark loss, and make marking fairer.

**乙方最強論點 Strongest case for B**：範例可能被抄襲或使答案趨同，掩蓋真實理解。

Examples may be copied or make answers converge, hiding genuine understanding.

**本教材的判斷 Judgement**：本教材範例只給計算錨點與評分要點，專題部分只給結構與檢查表；評分獎勵假設交代與獨立驗證，抄格式拿不到這些分。

The examples here give only calculation anchors and marking points, and for the project only structure and checklists; marking rewards stated assumptions and independent validation, which copying the format cannot earn.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「範例答案會否扼殺創意？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "範例答案會否扼殺創意？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 2：R² 對殘差分析：哪個是驗證標準？

**甲方最強論點 Strongest case for A**：R² 單一數字易比較、易寫進評分表。

R² as a single number is easy to compare and to write into a rubric.

**乙方最強論點 Strongest case for B**：R² 對系統性偏差不敏感，參數愈多 R² 愈高，必須看殘差與資訊準則。

R² is insensitive to systematic bias and rises with more parameters, so residuals and information criteria must be examined.

**本教材的判斷 Judgement**：P4 與加分挑戰同時要求兩者；只報 R² 者扣分，這是原文評分表的合理延伸。

P4 and the bonus challenge require both; reporting only R² loses marks, a reasonable extension of the original rubric.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「R² 對殘差分析：哪個是驗證標準？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "R² 對殘差分析：哪個是驗證標準？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 分歧 3：專題應否強制臨床應用段落？

**甲方最強論點 Strongest case for A**：強制連結臨床可訓練轉譯思維，避免純數學練習。

Forcing a clinical link trains translational thinking and avoids pure mathematics exercises.

**乙方最強論點 Strongest case for B**：本科生臨床知識有限，段落易流於空泛口號。

Undergraduates have limited clinical knowledge, so the section easily becomes empty slogans.

**本教材的判斷 Judgement**：保留但要求具體：寫明哪個決策、哪個閾值、錯誤代價；空泛者不給分（原文 10 分）。

Keep it but require specifics: which decision, which threshold, and the cost of error; vague answers score nothing (10 marks in the original).

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「專題應否強制臨床應用段落？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "專題應否強制臨床應用段落？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

## 交付物結構與範例 Deliverable Structure and Worked Examples

### Deliverable 1：ODE 建模習題集（50 分）

**P1 一室藥代（15 分）**：V_d=40 L、k_e=0.15 hr⁻¹。(a) t½=ln2/0.15=4.62 hr，τ=6.67 hr。(b) 500 mg 推注 C(0)=12.5 mg/L，高於治療窗 2–8 mg/L，應在答案中指出。(c) 繪 48 hr 曲線並標 t½ 與治療窗。(d) 維持 C>3 mg/L：由 12.5e^(−0.15t)=3 得 t≈9.52 hr，故間隔須 ≤約 9.5 hr（實務取 8 hr）。(e) 200 mg、間隔 8 hr 穩態：C_max,ss≈7.16、C_min,ss≈2.16 mg/L，谷值不達標，須討論縮短間隔至 6 hr（C_max,ss≈8.43 略超窗）或調整劑量——能指出此張力者得滿分討論分。

**P1 One-compartment pharmacokinetics (15 marks)**: V_d=40 L, k_e=0.15 hr⁻¹. (a) t½=ln2/0.15=4.62 hr, τ=6.67 hr. (b) A 500 mg bolus gives C(0)=12.5 mg/L, above the therapeutic window of 2–8 mg/L, which should be pointed out. (c) Plot 48 hr and mark t½ and the window. (d) To keep C>3 mg/L, 12.5e^(−0.15t)=3 gives t≈9.52 hr, so the interval must be at most about 9.5 hr (8 hr in practice). (e) At steady state with 200 mg every 8 hr: C_max,ss≈7.16 and C_min,ss≈2.16 mg/L; the trough misses the target, so discuss shortening the interval to 6 hr (C_max,ss≈8.43, slightly above the window) or adjusting the dose — noticing this tension earns full discussion marks.

**P2 二階心血管（15 分）**：ω_n=3 rad/s。(a) ζ=0.3：M_p≈37.4%、t_p=π/(3√0.91)≈1.10 s、t_s≈4/(0.9)=4.44 s、上升時間（0–100%）約 (π−arccos ζ)/ω_d≈0.66 s。(b) ζ=0.1 超調約 73%、ζ=0.5 約 16.3%、ζ=1 與 2 無超調；上升最快為 ζ 最小者。(c) 高血壓 ω_n=5 rad/s：所有時間尺度按 3/5 縮短，超調百分比不變（只由 ζ 決定）。(d) 五條曲線同圖並標峰值與安定帶。

**P2 Second-order cardiovascular model (15 marks)**: ω_n=3 rad/s. (a) For ζ=0.3: M_p≈37.4%, t_p=π/(3√0.91)≈1.10 s, t_s≈4/0.9=4.44 s, rise time (0–100%) about (π−arccos ζ)/ω_d≈0.66 s. (b) ζ=0.1 gives about 73% overshoot, ζ=0.5 about 16.3%, and ζ=1 and 2 give none; the smallest ζ rises fastest. (c) In hypertension with ω_n=5 rad/s, all timescales shrink by 3/5 while percent overshoot is unchanged (set by ζ alone). (d) Plot all five curves together and mark peaks and the settling band.

**P3 HH 分析（10 分）**：(a) m 鈉活化（快）、h 鈉失活（慢）、n 鉀活化（中慢）。(b) 在 V=0 mV 以現代約定公式計算六個速率常數，須寫明所用約定（原文未指定約定，是題目缺陷；答案交代約定即可得分）。(c) I=10 μA/cm²、1 ms 刺激峰值約 +30 至 +40 mV、寬度約 1–2 ms。(d) 基強度以二分搜尋刺激幅度求得，報告搜尋方法。(e) h 未恢復 + n 仍開啟造成不應期。

**P3 Hodgkin–Huxley analysis (10 marks)**: (a) m is sodium activation (fast), h sodium inactivation (slow), n potassium activation (medium-slow). (b) Compute the six rate constants at V=0 mV with modern-convention formulas and state the convention used (the original did not specify one, a flaw in the question; stating the convention earns the marks). (c) With I=10 μA/cm² for 1 ms, peak is about +30 to +40 mV with width about 1–2 ms. (d) Find rheobase by bisection on stimulus amplitude and report the search method. (e) Unrecovered h plus still-open n cause the refractory period.

**P4 參數擬合（10 分）**：數據 t=[0.5,1,2,4,8,12,24] hr、C=[9.1,8.5,7.4,5.8,3.4,2.0,0.5] mg/L。以 curve_fit 擬合 C(t)=(D/V_d)e^(−k_e t) 的等價形式 C0·e^(−k_e t)，報告 C0、k_e、95% CI、R²、48 hr 預測與達穩態一半的時間；注意題目 (e) 原文「time to reach 50% of steady-state」在單次給藥語境下含糊，應詮釋為濃度降至初值一半即 t½，並在答案中明言此詮釋。

**P4 Parameter fitting (10 marks)**: data t=[0.5,1,2,4,8,12,24] hr, C=[9.1,8.5,7.4,5.8,3.4,2.0,0.5] mg/L. Fit C0·e^(−k_e t), the equivalent of C(t)=(D/V_d)e^(−k_e t), with curve_fit; report C0, k_e, 95% confidence intervals, R², the 48 hr prediction and the time to half of steady state. Note that part (e) in the original, “time to reach 50% of steady-state”, is ambiguous for a single dose and should be interpreted as the time for concentration to fall to half its initial value, i.e. t½, with this interpretation stated in the answer.

評分表沿用原文：P1 半衰期 3、初濃度 2、圖 3、間隔 3、穩態 4；P2 特性 4、比較 3、圖 4、臨床詮釋 4；P3 門控 3、速率常數 3、模擬 2、閾值 2；P4 擬合 3、CI 2、R² 2、預測 3。

The rubric follows the original: P1 half-life 3, initial concentration 2, plot 3, interval 3, steady state 4; P2 characteristics 4, comparison 3, plot 4, clinical interpretation 4; P3 gating 3, rate constants 3, simulation 2, threshold 2; P4 fit 3, confidence intervals 2, R² 2, prediction 3.

### Deliverable 2：生理建模專題（50 分）

四選一：A 二室口服藥代、B Windkessel 心血管、C 葡萄糖–胰島素最小模型、D 呼吸氣體交換。結構沿用原文：模型推導 10 分（ODE、參數生理意義、方塊圖）、數值模擬 15 分（SciPy、真實參數、狀態圖、文獻驗證）、敏感度分析 10 分（關鍵參數 ±50%）、臨床應用 10 分、程式質素 5 分。範例提綱（選 B）：寫二元素 Windkessel 方程 RC·dP/dt+P=R·Q(t)，取 R≈1.0 mmHg·s/mL、C≈1.5 mL/mmHg，模擬心動週期壓力波，改變 C ±50% 顯示脈壓變化，連結動脈僵硬與收縮壓升高。

Choose one of four: A two-compartment oral pharmacokinetics, B Windkessel cardiovascular model, C glucose–insulin minimal model, D respiratory gas exchange. The structure follows the original: model derivation 10 marks (ODEs, physiological meaning of parameters, block diagram), numerical simulation 15 marks (SciPy, realistic parameters, state plots, literature validation), sensitivity analysis 10 marks (key parameter ±50%), clinical application 10 marks, code quality 5 marks. Example outline (option B): write the two-element Windkessel equation RC·dP/dt+P=R·Q(t), take R≈1.0 mmHg·s/mL and C≈1.5 mL/mmHg, simulate the cardiac-cycle pressure wave, vary C by ±50% to show pulse-pressure changes, and link arterial stiffness to raised systolic pressure.

### Deliverable 3：模型驗證挑戰（加分 5 分）

以最小二乘擬合噪聲數據並做殘差分析；最佳擬合者加 5 分。重寫版補充：評比應同時看殘差隨機性與參數合理性，避免以過參數化換取表面最佳擬合。

Fit noisy data by least squares and analyse residuals; the best fit earns 5 bonus marks. This rewrite adds: judging should consider residual randomness and parameter plausibility together, avoiding superficial best fits bought by overparameterisation.

### 提交 Submission

檔名 [StudentID]_W11_[DeliverableName].[ext]，附 requirements.txt；PDF 與 .ipynb 內容須一致，圖表含單位與圖例。

File name [StudentID]_W11_[DeliverableName].[ext] with requirements.txt attached; PDF and .ipynb must agree, and figures must include units and legends.

## 十個深度理解問題 Ten Deep Understanding Questions

### 深度問題 1：P1 為何先算 C(0) 再繪圖？

C(0)=12.5 mg/L 已超治療窗，繪圖前已知劑量偏高，圖表詮釋方向隨之確定；先算錨點可避免畫完圖才發現參數抄錯。

C(0)=12.5 mg/L already exceeds the therapeutic window, so before plotting it is known that the dose is high and the direction of figure interpretation is set; calculating anchors first avoids discovering a copied parameter only after plotting.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「P1 為何先算 C(0) 再繪圖？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "P1 為何先算 C(0) 再繪圖？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 2：給藥間隔由峰值還是谷值決定？

兩者同時約束：間隔太長谷值失效、太短峰值中毒且累積過高。設計是求同時滿足兩約束的間隔與劑量組合。

Both constrain together: too long an interval makes the trough ineffective, too short makes the peak toxic with excessive accumulation. Design means finding an interval and dose combination satisfying both constraints.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「給藥間隔由峰值還是谷值決定？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "給藥間隔由峰值還是谷值決定？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 3：ω_n 改變為何不改變超調百分比？

超調只由 ζ 決定；ω_n 只縮放時間軸。這是無因次分析的直接結果，也是 P2(c) 的考點。

Overshoot is set by ζ alone; ω_n only scales the time axis. This is a direct result of nondimensional analysis and the point tested in P2(c).

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「ω_n 改變為何不改變超調百分比？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "ω_n 改變為何不改變超調百分比？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 4：HH 速率常數為何必須交代電位約定？

原論文以靜息為零點、現代教材用絕對電位，同一 V=0 在兩套約定下速率常數完全不同；不交代約定，數字無法核對。

The original paper used rest as zero while modern textbooks use absolute potentials, so the same V=0 gives completely different rate constants under the two conventions; without stating the convention, numbers cannot be checked.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「HH 速率常數為何必須交代電位約定？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "HH 速率常數為何必須交代電位約定？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 5：95% CI 很寬代表甚麼？

數據對參數資訊不足或參數強相關；應增加採樣點（尤其分佈相早期）或固定部分參數為文獻值，並如實報告。

The data carry little information about the parameters or the parameters are strongly correlated; add sampling points (especially early in the distribution phase) or fix some parameters at literature values, and report this honestly.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「95% CI 很寬代表甚麼？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "95% CI 很寬代表甚麼？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 6：專題敏感度為何只改一個參數？

逐一改變才能歸因；同時改變多參數的效應無法拆分。進階者可再做全域敏感度（如 Sobol 指數）並說明差異。

Changing one at a time allows attribution; effects of changing several parameters together cannot be separated. Advanced students may add global sensitivity analysis (such as Sobol indices) and explain the difference.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「專題敏感度為何只改一個參數？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "專題敏感度為何只改一個參數？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 7：最小模型 C 選項的風險是甚麼？

葡萄糖–胰島素數據不易取得，參數可辨識性差；選此題須先確認有公開數據或文獻參數可驗證。

Glucose–insulin data are hard to obtain and parameter identifiability is poor; before choosing this topic, confirm that public data or literature parameters are available for validation.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「最小模型 C 選項的風險是甚麼？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "最小模型 C 選項的風險是甚麼？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 8：requirements.txt 為何重要？

SciPy 版本差異可改變求解器行為；鎖定版本使結果可重現，是程式質素 5 分的一部分。

SciPy version differences can change solver behaviour; locking versions makes results reproducible and is part of the 5 marks for code quality.

把這一概念放回人體尺度思考：分子、細胞、組織、器官與全身調節的時間常數相差幾個數量級。選錯尺度，會把快速電生理事件誤當慢速代謝過程，或把局部梯度誤當全身平均值。建模前先估計數量級（order-of-magnitude），是生物醫學工程師的基本功。 就「requirements.txt 為何重」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

Think about this concept at body scale: molecular, cellular, tissue, organ and whole-body regulation have time constants differing by orders of magnitude. Choosing the wrong scale mistakes fast electrophysiological events for slow metabolic processes, or local gradients for whole-body averages. Estimating orders of magnitude before modelling is a basic skill for biomedical engineers. For "requirements.txt 為何重", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 9：加分挑戰如何避免過擬合取勝？

評比加入殘差結構與參數生理合理性，並以留出數據預測誤差為準，而非訓練擬合誤差。

Judging includes residual structure and physiological plausibility of parameters, based on held-out prediction error rather than training fit error.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「加分挑戰如何避免過擬合取勝？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "加分挑戰如何避免過擬合取勝？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### 深度問題 10：PDF 與 ipynb 不一致會怎樣？

評分以兩者較差者為準是常見做法；提交前應由 ipynb 直接匯出 PDF 保證一致。

Marking by the worse of the two is common practice; export the PDF directly from the ipynb before submission to guarantee consistency.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「PDF 與 ipynb 不一致會怎樣？」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "PDF 與 ipynb 不一致會怎樣？", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### Deep Dive 1：治療窗設計的完整流程

由目標谷值反推間隔、由峰值上限反推劑量、再檢查依從性（間隔是否配合作息）與腎功能調整；P1 是此流程的縮影。

Derive the interval from the target trough, the dose from the peak ceiling, then check adherence (whether the interval fits daily routine) and renal-function adjustment; P1 is a miniature of this workflow.

臨床轉譯時還要問：這個量測或預測會改變哪一個決策？若答案含糊，即使統計顯著也未必有臨床價值。效應大小、信賴區間、假陽性代價與病人負擔要一併考慮，這正是 Phase 2 把信號、統計與建模放在一起訓練的原因。 就「治療窗設計的完整流程」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

For clinical translation, ask: which decision will this measurement or prediction change? If the answer is vague, statistical significance alone does not imply clinical value. Effect size, confidence intervals, the cost of false positives and patient burden must be considered together; this is exactly why Phase 2 trains signals, statistics and modelling together. For "治療窗設計的完整流程", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 2：上升時間的多種定義

0–100%、10–90% 兩種定義數值不同，報告必須註明；P2 未指定定義，答案交代定義即可。

The 0–100% and 10–90% definitions give different values and the report must state which is used; P2 does not specify, so stating the definition earns the marks.

數值實作上要警惕剛性（stiffness）、步長與收斂性。顯式方法簡單但可能不穩定；隱式或自適應步長方法較穩健，卻需要檢查容差設定。可靠的習慣是：用解析解或守恆量做基準測試，改變步長確認結果不變，並把隨機種子與軟件版本寫進報告。 就「上升時間的多種定義」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

In numerical implementation, watch for stiffness, step size and convergence. Explicit methods are simple but may be unstable; implicit or adaptive-step methods are more robust but require tolerance checks. Reliable habits are: benchmark against an analytic solution or a conserved quantity, change the step size to confirm the result is unchanged, and record the random seed and software versions in the report. For "上升時間的多種定義", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 3：基強度的數值搜尋

以二分法改變刺激幅度、偵測峰值是否超過閾值（如 0 mV），收斂至所需精度；同時報告刺激時寬，因基強度依賴時寬定義。

Use bisection on stimulus amplitude, detecting whether the peak crosses a threshold (such as 0 mV), converging to the required precision; also report stimulus duration, because rheobase depends on its definition.

理解這一概念時，先分清「狀態變量」與「參數」：前者隨時間或空間改變，後者在本題的時間尺度內近似常數。若把兩者混淆，方程即使數值上能跑，生理含義也會錯位。做題時應先寫單位，再寫方程，最後才代入數字；單位檢查往往比複雜積分更快暴露錯誤。 就「基強度的數值搜尋」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

When understanding this concept, first distinguish state variables from parameters: the former change with time or space, while the latter are approximately constant on the timescale of the problem. Confusing the two makes the equations physiologically meaningless even if they run numerically. In problem solving, write the units first, then the equations, and only then substitute numbers; a unit check often exposes errors faster than complex integration. For "基強度的數值搜尋", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 4：Bergman 最小模型

Bergman 等（1979）以葡萄糖與胰島素作用的耦合 ODE 估計胰島素敏感度 S_I，至今仍是代謝建模教材範例。

Bergman et al. (1979) estimated insulin sensitivity S_I with coupled ODEs for glucose and insulin action; it remains a textbook example in metabolic modelling.

這一環節最容易犯的錯，是只看曲線形狀、不問量測條件。採樣率、濾波設定、初始條件與邊界條件都會改變結論，因此報告必須同時交代數據來源與處理步驟。換言之，圖表不是裝飾，而是證據鏈的一環：讀者要能由圖追溯到原始量測與假設。 就「Bergman 最小模型」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

The most common mistake at this stage is to look only at the shape of a curve without asking about measurement conditions. Sampling rate, filter settings, initial conditions and boundary conditions all change the conclusion, so a report must state the data source and processing steps. In other words, a figure is not decoration but part of the evidence chain: the reader must be able to trace it back to the raw measurements and assumptions. For "Bergman 最小模型", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

### Deep Dive 5：殘差圖的判讀

殘差應隨機散佈於零附近；呈 U 形或漏斗形分別提示模型結構錯誤或異方差，需加權擬合或改模型。

Residuals should scatter randomly around zero; U-shaped or funnel-shaped patterns indicate wrong model structure or heteroscedasticity, requiring weighted fitting or a different model.

從工程角度看，模型的好壞不在於參數多寡，而在於它能否在未見過的條件下仍給出可信預測。參數愈多，訓練數據的擬合通常愈好，但過擬合與不可辨識的風險亦愈高。成熟的做法是保留獨立驗證集，並報告殘差結構而非只報一個相關係數。 就「殘差圖的判讀」而言，考試與專題的評分通常同時看三件事：機制解釋是否正確、計算是否連單位一起呈現、以及結論有否交代適用範圍與限制。只給數字不給理由，或只給定性描述不給數量級，都只能拿到部分分數。

From an engineering standpoint, a model is judged not by how many parameters it has but by whether it still predicts credibly under unseen conditions. More parameters usually improve the fit to training data, but raise the risks of overfitting and non-identifiability. Mature practice reserves an independent validation set and reports the residual structure rather than a single correlation coefficient. For "殘差圖的判讀", assessment in examinations and projects usually looks at three things together: whether the mechanistic explanation is correct, whether calculations are presented with units, and whether the conclusion states its scope and limitations. Giving numbers without reasons, or qualitative description without orders of magnitude, earns only partial credit.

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

### 詳解 1 Solution 1：P1(a) t½ 與 τ

4.62 hr；6.67 hr。

### 詳解 2 Solution 2：P1(b) C(0)

12.5 mg/L，高於治療窗上限。

12.5 mg/L, above the therapeutic-window ceiling.

### 詳解 3 Solution 3：P1(d) 最長間隔

約 9.52 hr，實務取 8 hr。

About 9.52 hr; 8 hr in practice.

### 詳解 4 Solution 4：P1(e) 穩態峰谷（8 hr 間隔）

C_max,ss≈7.16、C_min,ss≈2.16 mg/L，谷值未達 3 mg/L 目標。

C_max,ss≈7.16 and C_min,ss≈2.16 mg/L; the trough misses the 3 mg/L target.

### 詳解 5 Solution 5：P2(a) ζ=0.3 特性

M_p≈37.4%、t_p≈1.10 s、t_s≈4.44 s。

### 詳解 6 Solution 6：P2(b) 無超調條件

ζ≥1（臨界與過阻尼）。

ζ≥1 (critically damped and overdamped).

### 詳解 7 Solution 7：P2(c) ω_n=5 的變化

時間尺度乘 3/5，超調百分比不變。

Timescales multiply by 3/5; percent overshoot is unchanged.

### 詳解 8 Solution 8：P3 峰值與寬度

約 +30 至 +40 mV，寬度約 1–2 ms（依參數約定）。

About +30 to +40 mV, width about 1–2 ms (depending on parameter convention).

### 詳解 9 Solution 9：P4 擬合要點

報告 C0、k_e、95% CI、R² 與殘差圖；48 hr 預測接近零但須給不確定範圍。

Report C0, k_e, 95% confidence intervals, R² and a residual plot; the 48 hr prediction is near zero but needs an uncertainty range.

### 詳解 10 Solution 10：專題敏感度

關鍵參數 ±50% 逐一改變，報告輸出變化百分比與生理詮釋。

Vary key parameters one at a time by ±50% and report percentage changes in outputs with physiological interpretation.

## 學者與歷史脈絡 Scholars and Historical Context

- Hodgkin, A.L. & Huxley, A.F. (1952) 動作電位定量模型，P3 的理論來源。
  Hodgkin, A.L. & Huxley, A.F. (1952): the quantitative model of the action potential, the theoretical source for P3.
- Bergman, R.N. et al. (1979) 葡萄糖最小模型，專題選項 C 的來源。
  Bergman, R.N. et al. (1979): the glucose minimal model, the source of project option C.
- Frank, O. (1899) Windkessel 概念，專題選項 B 的來源（原文誤植作者名，見 readings 重寫版）。
  Frank, O. (1899): the Windkessel concept, the source of project option B (the author's name was misprinted in the original; see the readings rewrite).
- Sheiner, L.B. & Beal, S.L. (1980) 群體藥代方法，P4 參數不確定性的統計背景。
  Sheiner, L.B. & Beal, S.L. (1980): population pharmacokinetic methods, the statistical background for parameter uncertainty in P4.

- Hodgkin, A.L. & Huxley, A.F. (1952), the quantitative action-potential model and theoretical source of P3.
- Bergman, R.N. et al. (1979), the glucose minimal model and source of project option C.
- Frank, O. (1899), the Windkessel concept and source of project option B (author name misprinted in the original; see the readings rewrite).
- Sheiner, L.B. & Beal, S.L. (1980), population pharmacokinetic methods and the statistical background for parameter uncertainty in P4.

## 自我檢查清單 Self-Check Checklist

- [ ] 四題錨點手算與程式一致
  The hand-calculated anchors for the four questions agree with the program.
- [ ] 圖表標治療窗、t½、超調與安定帶
  Figures mark the therapeutic window, t½, overshoot, and settling band.
- [ ] HH 約定已交代
  The HH convention has been stated.
- [ ] 擬合附 CI、R²、殘差圖
  The fit is accompanied by confidence intervals, R², and a residual plot.
- [ ] 專題含推導、模擬、敏感度、臨床四部分
  The project contains the four parts: derivation, simulation, sensitivity, and clinical application.
- [ ] 檔名格式正確並附 requirements.txt
  The file-name format is correct and requirements.txt is attached.
- [ ] PDF 由 ipynb 匯出、內容一致
  The PDF is exported from the ipynb and their contents agree.
- [ ] 結論交代適用範圍與限制
  The conclusion states the scope of applicability and the limitations.

- [ ] Hand-calculated anchors for all four questions agree with the code
- [ ] Figures mark the therapeutic window, t½, overshoot and settling band
- [ ] HH convention stated
- [ ] Fit includes confidence intervals, R² and residual plot
- [ ] Project includes derivation, simulation, sensitivity and clinical sections
- [ ] File-name format correct with requirements.txt attached
- [ ] PDF exported from the ipynb and consistent with it
- [ ] Conclusion states scope and limitations

## References

- Hodgkin, A.L. & Huxley, A.F. (1952). Journal of Physiology, 117(4), 500–544.
- Bergman, R.N., Ider, Y.Z., Bowden, C.R. & Cobelli, C. (1979). Quantitative estimation of insulin sensitivity. American Journal of Physiology, 236(6), E667–E677.
- Rowland, M. & Tozer, T.N. (2011). Clinical Pharmacokinetics and Pharmacodynamics (4th ed.).
- Keener, J. & Sneyd, J. (2009). Mathematical Physiology (2nd ed.). Springer.
- Cobelli, C. & Carson, E. (2008). Introduction to Modeling in Physiology and Medicine. Academic Press.
- Ogata, K. (2010). Modern Control Engineering (5th ed.). Prentice Hall.

---
*本文件為 HKU BME Bootcamp 教材重寫版，保留原文正確事實並修正明顯錯誤；引用均為真實出版物，學生引用前應核對圖書館館藏版本。This rewrite preserves correct facts from the original, corrects clear errors, and cites only real publications.*

*This document is the rewritten HKU BME Bootcamp teaching material; it preserves the correct facts from the original and corrects clear errors. All citations are real publications, and students should check the library holdings version before citing them.*
