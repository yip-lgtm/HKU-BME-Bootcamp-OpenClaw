# Week 7 — Biomedical Signals & LTI Systems（生物醫學信號與線性時不變系統）BMED2500

## Deliverables 作業：問題集、LTI報告與ECG挑戰

本週建立信號與系統語言：把ECG、EEG、血壓與藥物濃度寫成時間函數，分類能量功率週期隨機性，以卷積刻畫線性時不變系統，並用傅立葉級數理解週期成分。原文交付包括分類、卷積手算、穩定因果頻率響應、藥代半衰期、LTI報告與ECG產生器挑戰，重寫版保留並修正取樣題表述。

This week establishes the language of signals and systems: writing ECG, EEG, blood pressure and drug concentration as functions of time, classifying energy, power, periodicity and randomness, characterising linear time-invariant systems by convolution, and understanding periodic components through Fourier series. The original deliverables include classification, hand calculation of convolution, stability, causality and frequency response, drug half-life, an LTI report and an ECG-generator challenge; this rewrite preserves them and corrects the wording of the sampling question.

原文三交付為五十分問題集、四十分LTI報告、六十分ECG產生器挑戰含獎勵；本版保留題目結構並給範例。

The original three deliverables are a problem set worth fifty marks, an LTI report worth forty and an ECG-generator challenge worth sixty including bonuses; this version preserves the question structure and gives model answers.

## 學者與歷史定位 Scholars

Fourier（1822）諧波分析；Dirac（1930）脈衝函數形式化；Nyquist（1928）取樣思想；Shannon（1949）取樣定理；Wiener（1949）隨機信號與濾波；Oppenheim與Willsky（1997）系統化教材。閱讀歷史不是背年份，而是看每個模型解決了什麼舊問題、留下什麼新問題。考試與報告引用學者時應同時寫出年份、主張與證據類型，避免只貼名字。生物醫學工程的進步常來自量測工具使舊爭論可判別，因此歷史線索也是實驗設計線索。

Fourier (1822) developed harmonic analysis; Dirac (1930) formalised the impulse function; Nyquist (1928) introduced the sampling idea; Shannon (1949) proved the sampling theorem; Wiener (1949) treated random signals and filtering; and Oppenheim and Willsky (1997) systematised the textbook treatment. Reading this history is not about memorising years, but about seeing what old problem each model solved and what new problem it left behind. When citing scholars in examinations and reports, give the year, the claim and the type of evidence together, rather than merely attaching a name. Progress in biomedical engineering often comes from measurement tools that make old disputes decidable, so historical clues are also clues for experimental design.

## 中英對照概念表 Bilingual Glossary

| English | 中文 | 定義與判讀 |
|---|---|---|
| Signal | 信號 | 攜資訊的時間函數 |
| Continuous time | 連續時間 | 時間連續取值 |
| Discrete time | 離散時間 | 僅整數索引取值 |
| Unit step | 單位階躍 | 零前零後一 |
| Dirac delta | 狄拉克函數 | 篩選與單位面積脈衝 |
| Convolution | 卷積 | 翻轉平移乘積積分 |
| Impulse response | 脈衝響應 | 系統對脈衝輸出 |
| LTI | 線性時不變 | 滿足疊加與時移不變 |
| BIBO stability | 有界輸入有界輸出穩定 | 脈衝響應絕對可積 |
| Causality | 因果性 | 輸出不依未來輸入 |
| Energy signal | 能量信號 | 總能量有限 |
| Power signal | 功率信號 | 平均功率有限非零 |
| Fourier series | 傅立葉級數 | 週期信號諧波疊加 |
| Autocorrelation | 自相關 | 信號與時移自身相似 |
| Pharmacokinetics | 藥代動力學 | 藥濃隨時間變化 |

使用對照表時先遮住中文欄自測，再遮住英文欄反向回憶。術語定義必須連同單位、方向與適用條件一起記，單背譯名無法應付計算與判讀題。

When using the glossary, first cover the Chinese column and test yourself, then cover the English column and recall in the reverse direction. Definitions of terms must be learned together with their units, directions and conditions of applicability; memorising translated names alone will not suffice for calculation and interpretation questions.

## 五個核心心智模型 Five Mental Models

### 模型 1：信號是函數加量測鏈

ECG不是心臟本身而是電極放大濾波取樣後的函數，模型須含感測器與噪聲，否則把儀器特性誤作生理。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

An ECG is not the heart itself but a function after electrode pickup, amplification, filtering and sampling, so the model must include the sensor and the noise, otherwise instrument characteristics are mistaken for physiology. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 2：卷積完全刻畫LTI

輸入分解為脈衝疊加，線性與時不變使輸出為脈衝響應加權和，單一h足以預測任意輸入。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The input is decomposed into a superposition of impulses, and linearity and time invariance make the output a weighted sum of impulse responses, so a single h suffices to predict any input. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 3：諧波分解揭示週期結構

週期信號寫成基頻整數倍正弦疊加，係數幅度相位決定波形，心率變異與QRS寬度反映高頻含量。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

A periodic signal is written as a superposition of sinusoids at integer multiples of the fundamental frequency, and the coefficient amplitudes and phases determine the waveform, while heart-rate variability and QRS width reflect high-frequency content. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 4：基本信號是構建塊

階躍描述開關、指數描述衰減、脈衝描述瞬時事件，複雜生理波形可由其疊加近似。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The step describes switching, the exponential describes decay, and the impulse describes an instantaneous event, and complex physiological waveforms can be approximated by their superposition. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 5：系統性質是設計約束

穩定因果記憶決定可實現性，生理系統常近似LTI但飽和適應與時變使模型有邊界。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Stability, causality and memory determine realisability; physiological systems are often approximately LTI, but saturation, adaptation and time variation set the model's boundaries. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：連續還是離散建模

連續派貼近物理生理微分方程，離散派貼近數位量測與演算法，取樣定理連接兩者但抗混疊與量化不可忽略。

The continuous-time school stays close to physical and physiological differential equations, the discrete-time school stays close to digital measurement and algorithms, and the sampling theorem connects the two, although anti-aliasing and quantisation cannot be ignored.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 2：時域還是頻域

時域擅定位R峰與事件，頻域擅分離節律噪聲與頻段功率，時頻方法在非平穩信號中折衷。

The time domain is good at locating R peaks and events, the frequency domain is good at separating rhythms, noise and band power, and time-frequency methods compromise for nonstationary signals.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 3：確定還是隨機模型

確定模型可預測波形，隨機模型描述EEG與噪聲統計，選擇取決於可重複性與問題而非信號本身。

A deterministic model can predict the waveform, while a stochastic model describes the statistics of EEG and noise; the choice depends on reproducibility and on the question, not on the signal itself.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

## 核心方程 Equations

$$y(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)d\tau$$

$$E=\int_{-\infty}^{\infty}|x(t)|^2dt,\quad P=\lim_{T\to\infty}\frac1{2T}\int_{-T}^{T}|x(t)|^2dt$$

$$x(t)=\sum_{k=-\infty}^{\infty}a_ke^{jk\omega_0t}$$

$$H(j\omega)=\int_{-\infty}^{\infty}h(t)e^{-j\omega t}dt$$

$$C(t)=C_0e^{-k_et}u(t),\quad t_{1/2}=\frac{\ln2}{k_e}$$

每條方程都要檢查單位、符號約定與極限行為。代入數字前先估量級，算完再以守恆、對稱或特殊值驗算。若結果與直覺相反，先查定義域與正負號，再懷疑理論。方程不是裝飾，而是把心智模型壓縮成可計算形式。

Every equation must be checked for units, sign conventions and limiting behaviour. Estimate the order of magnitude before substituting numbers, and after calculating, verify with conservation, symmetry or special values. If the result contradicts intuition, check the domain and the signs first, and only then doubt the theory. An equation is not decoration; it compresses a mental model into computable form.

## 圖解 Diagrams

```mermaid
flowchart TD
    N0["生理源"]
    N1["感測器"]
    N2["放大濾波"]
    N3["取樣"]
    N4["卷積模型"]
    N5["特徵"]
    N6["臨床判讀"]
    N0 --> N1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N5 --> N6
```

```mermaid
sequenceDiagram
    participant A as 輸入 Input
    participant B as 系統 System
    participant C as 輸出 Output
    A->>B: 刺激或底物
    B->>B: 轉換與調控
    B->>C: 響應或產物
    C-->>A: 回饋 Feedback
```

```mermaid
stateDiagram-v2
    [*] --> 靜息
    靜息 --> 活化: 刺激超過閾值
    活化 --> 適應: 負回饋
    適應 --> 靜息: 恢復
    活化 --> 飽和: 輸入過大
    飽和 --> 適應: 降低輸入
```

```mermaid
classDiagram
    class System { +input +state +output +respond() }
    class Sensor { +measure() }
    class Controller { +feedback() }
    Sensor --> System
    Controller --> System
```

```mermaid
gantt
    title 本週學習流程 Study Plan
    dateFormat YYYY-MM-DD
    section 基礎
    概念閱讀 :a1, 2026-01-05, 2d
    方程推導 :a2, after a1, 2d
    section 應用
    程式或題目 :a3, after a2, 2d
    複習自測 :a4, after a3, 1d
```

五圖分別承擔流程、時序、狀態、結構與計畫功能。讀圖時先找輸入輸出與回饋，再找瓶頸與狀態轉換條件。自己重畫時保留關鍵節點即可，圖的價值在關係而非裝飾。

The five diagrams serve flow, sequence, state, structure and planning functions respectively. When reading a diagram, first find the inputs, outputs and feedback, then the bottlenecks and the conditions for state transitions. When redrawing one yourself, keep only the key nodes; the value of a diagram lies in its relationships, not its decoration.

## 作業結構與範例 Deliverable Structure and Example

保留原文交付項目、分數、截止與檔案命名要求。範例寫法如下：先一句話給結論，再列已知量與假設，接著方程與代入，最後單位檢查與生理判讀。概念圖須顯示結構功能關係而非詞彙堆疊；報告須含摘要引言方法結果討論結論參考，圖表有編號標題。評分看完整、正確、整合與應用，格式正確但無判讀只能得中間分。

Preserve the original deliverable items, marks, deadlines and file-naming requirements. A model answer is written as follows: state the conclusion in one sentence, then list the known quantities and assumptions, then give the equation and substitution, and finally the unit check and physiological interpretation. A concept map must show structure-function relationships rather than a pile of vocabulary; a report must contain an abstract, introduction, methods, results, discussion, conclusion and references, with numbered and titled figures and tables. Marking looks at completeness, correctness, integration and application, and correct formatting without interpretation can earn only intermediate marks.

範例段落：本題已知條件與目標量已列於表，選用方程的理由是其假設與題幹相符。代入後得結果並以量級檢查確認，敏感度分析顯示最關鍵參數為何。若參數改變百分之十，結論方向不變但幅度改變，故臨床或工程建議應保留安全邊際。這種寫法同時呈現答案、證據與不確定度。

Model paragraph: the known conditions and the target quantity of this problem are listed in the table, and the equation was chosen because its assumptions match the question stem. Substitution gives the result, which an order-of-magnitude check confirms, and sensitivity analysis shows which parameter is most critical. If a parameter changes by ten per cent, the direction of the conclusion does not change but its magnitude does, so clinical or engineering recommendations should retain a safety margin. This way of writing presents the answer, the evidence and the uncertainty together.

## 十個深度理解問題 Ten Deep Questions

1. **脈衝函數極限不收斂為何仍有效？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

1. **Why is the impulse function still valid although its limit does not converge?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

2. **LTI假設在生理系統何時失效？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

2. **When does the LTI assumption fail in physiological systems?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

3. **能量與功率分類依觀察窗如何變？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

3. **How does the energy-versus-power classification change with the observation window?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

4. **卷積長度為何加一減一？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

4. **Why is the convolution length the sum of the lengths minus one?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

5. **穩定為何要求絕對可積？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

5. **Why does stability require absolute integrability?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

6. **因果與即時響應有何別？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

6. **What is the difference between causality and instantaneous response?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

7. **方波偶諧波為何消失？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

7. **Why do the even harmonics of a square wave vanish?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

8. **白噪自相關與譜密度關係？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

8. **What is the relation between the autocorrelation and spectral density of white noise?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

9. **取樣一百赫茲量ECG夠嗎？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

9. **Is sampling at one hundred hertz enough to measure an ECG?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

10. **藥濃指數模型忽略吸收分布有何後果？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

10. **What are the consequences of an exponential drug-concentration model ignoring absorption and distribution?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

## 五個 Deep Dive

### Deep Dive 1：脈衝篩選

積分只取該點值，是分解任意信號的數學鑰匙，實作以窄脈衝近似。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

The integral picks out only the value at that point; it is the mathematical key to decomposing an arbitrary signal, and in practice it is approximated by a narrow pulse. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 2：Windkessel模型

血管彈性阻力以RC近似，脈衝響應指數衰減解釋舒張壓下降。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Vascular elasticity and resistance are approximated by an RC circuit, and the exponentially decaying impulse response explains the fall in diastolic pressure. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 3：HRV頻段

低高頻功率反映自律調節但受呼吸與非平穩影響不可過度解讀。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Low- and high-frequency power reflect autonomic regulation but are affected by respiration and nonstationarity and must not be over-interpreted. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 4：相關與卷積

相關不翻轉測相似，卷積翻轉測系統響應，匹配濾波連接兩者。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Correlation does not flip and measures similarity, convolution flips and measures system response, and the matched filter connects the two. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 5：非線性辨識

飽和與閾值使疊加失效，需Volterra或狀態空間等擴充模型。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Saturation and thresholds make superposition fail, requiring extended models such as Volterra or state-space models. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

## 十題編號詳解 Numbered Solutions

### 詳解 1：階躍定義

t大於零為一小於零為零，零點取值依約定。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

It is one for t greater than zero and zero for t less than zero, and the value at zero depends on convention. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 2：篩選性質

積分x乘脈衝得該點x值。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Integrating x multiplied by the impulse gives the value of x at that point. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 3：指數能量

二倍指數平方積分得三分之二，原選項A與C數值相同屬題目瑕疵。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Integrating the square of twice the exponential gives two thirds, and the original options A and C have the same value, which is a flaw in the question. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 4：Nyquist用語

取樣一百二十奈奎斯特頻率六十，五十赫茲信號奈奎斯特率一百，須分清。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

With sampling at one hundred and twenty, the Nyquist frequency is sixty, whereas the Nyquist rate for a fifty-hertz signal is one hundred; the two must be distinguished. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 5：卷積性質

交換結合微分成立，卷積無一般除法。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Commutativity, associativity and differentiation hold, but convolution has no general division. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 6：BIBO條件

脈衝響應絕對積分有限。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The absolute integral of the impulse response is finite. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 7：卷積手算

一二一卷零點五一一零點五得零點五二二點五二零點五。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

One, two, one convolved with zero point five, one, one, zero point five gives zero point five, two, two point five, two, zero point five. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 8：一階系統

h指數衰減穩定因果，H等一除二加jω為低通。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The exponentially decaying h is stable and causal, and H equals one divided by two plus j-omega, a low-pass filter. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 9：藥代半衰期

k零點一得六點九三小時，低於百分一需四十六點一小時。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

With k equal to zero point one, the half-life is six point nine three hours, and falling below one per cent requires forty-six point one hours. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 10：ECG取樣

嚴格限頻四十赫茲時一百理論足夠，實務QRS高頻與濾波過渡需二百至五百。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

If strictly band-limited to forty hertz, one hundred is theoretically sufficient, but in practice QRS high frequencies and filter transition bands require two hundred to five hundred. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

## 總結與自查清單 Summary Checklist

- 能否不用看筆記說出五模型與各自邊界？
- 能否替三分歧各寫最強論點與判別證據？
- 能否手算十詳解並檢查單位？
- 能否解釋五圖的輸入輸出與回饋？
- 能否引用學者年份而不捏造書目？

- Can you state the five models and their respective boundaries without looking at your notes?
- Can you write the strongest argument and the discriminating evidence for each of the three disagreements?
- Can you calculate the ten worked solutions by hand and check the units?
- Can you explain the inputs, outputs and feedback of the five diagrams?
- Can you cite scholars and years without fabricating a bibliography?

完成清單後再進入下一週。未通過的項目回到對應模型與詳解重做，不以重讀全文代替提取練習。

Move on to the next week only after completing the checklist. For items not passed, return to the corresponding model and worked solution and redo them; do not substitute rereading the whole text for retrieval practice.

## 附錄：逐項自查與複習紀錄 Appendix

下表用於記錄每一項的完成狀態。複習時不要只勾選看過，而要寫出能獨立重現的證據：模型要能舉反例，方程要能手算，圖要能重畫，題目要能限時完成。若某項只能認出而不能產出，應標記為未掌握並回到對應章節做提取練習。這種紀錄能避免考前重讀全文的低效，也能讓教師或同儕快速定位弱點。

The table below records the completion status of each item. When revising, do not merely tick that you have seen something; write evidence that you can reproduce it independently: a model must allow a counterexample, an equation must be calculable by hand, a diagram must be redrawn, and a problem must be completed under time limits. If an item can only be recognised but not produced, mark it as not yet mastered and return to the corresponding section for retrieval practice. Such a record avoids the inefficiency of rereading the whole text before an examination and lets a teacher or peer locate weaknesses quickly.

| 項目 | 自查證據 | 通過標準 | 複習日期 |
|---|---|---|---|
| 模型一 | 正例反例邊界 | 三者皆能口述 | 自行填寫 |
| 模型二 | 正例反例邊界 | 三者皆能口述 | 自行填寫 |
| 模型三 | 正例反例邊界 | 三者皆能口述 | 自行填寫 |
| 模型四 | 正例反例邊界 | 三者皆能口述 | 自行填寫 |
| 模型五 | 正例反例邊界 | 三者皆能口述 | 自行填寫 |
| 分歧一 | 雙方最強論點 | 能寫判別證據 | 自行填寫 |
| 分歧二 | 雙方最強論點 | 能寫判別證據 | 自行填寫 |
| 分歧三 | 雙方最強論點 | 能寫判別證據 | 自行填寫 |
| 方程組 | 手算與單位檢查 | 量級正確 | 自行填寫 |
| 圖解組 | 重畫五圖 | 關係完整 | 自行填寫 |
| 深度問題 | 限時作答 | 含預測反例 | 自行填寫 |
| 詳解組 | 改參數重算 | 結果合理 | 自行填寫 |

複習節奏建議採用間隔提取：當天完成一輪，隔天只做錯題，一週後限時重做代表題，考前只看自查表未通過項。每次提取後立即核對並寫下錯誤原因，原因分類比正確率更重要。概念錯誤回到模型，計算錯誤回到方程，閱讀錯誤回到題幹條件，單位錯誤建立固定檢查清單。

For revision rhythm, use spaced retrieval: complete one round on the day, do only the wrong problems the next day, redo representative problems under time limits a week later, and before the examination look only at the items not passed on the self-check table. After each retrieval, check immediately and write down the cause of each error; classifying causes matters more than the percentage correct. Conceptual errors go back to the models, calculation errors to the equations, reading errors to the conditions in the question stem, and unit errors to a fixed checking list.

同儕互教是另一種高效率方法。講解者必須把隱含假設說出口，聽者專門追問條件與反例；若講解只能照念筆記，代表理解仍停留在認出層次。互教後雙方各寫一題新題並交換作答，能檢驗是否真正掌握關係而非記住原題數字。

Peer teaching is another highly efficient method. The explainer must voice the implicit assumptions, while the listener specifically probes conditions and counterexamples; if the explanation can only recite the notes, understanding is still at the level of recognition. After peer teaching, each person writes a new problem and they exchange answers, which tests whether the relationship is truly mastered rather than the numbers of the original problem remembered.

最後提醒學術誠信：引用教材論文須標來源，程式與圖表須說明自己完成的部分，作業範例只作結構參考而不可抄襲結論。把來源、方法與不確定度寫清楚，既是評分要求，也是生物醫學工程專業倫理的一部分。

Finally, a reminder on academic integrity: sources must be cited when quoting textbooks and papers, code and figures must state which parts you completed yourself, and assignment examples serve only as structural references and must not have their conclusions copied. Writing sources, methods and uncertainties clearly is both a marking requirement and part of professional ethics in biomedical engineering.

## 考前一頁摘要 One-Page Summary

- 先寫模型與假設，再寫方程與數字。
- 每個結論附條件、單位與量級檢查。
- 分歧題寫雙方最強論點與判別證據。
- 計算題改參數驗算，判讀題給反例。
- 引用寫作者年份，圖表寫軸名單位。
- 未掌握項回到自查表逐項清除。

- Write the model and assumptions first, then the equations and numbers.
- Attach conditions, units and an order-of-magnitude check to every conclusion.
- For disagreement questions, write both sides' strongest arguments and the discriminating evidence.
- For calculation questions, change a parameter and verify; for interpretation questions, give a counterexample.
- Cite author and year; label axes and units on figures.
- Return items not yet mastered to the self-check table and clear them one by one.

## References

1. Oppenheim & Willsky (1997). Signals and Systems, 2nd ed.
2. Shannon, C.E. (1949). Proc IRE, 37, 10-21.
3. Nyquist, H. (1928). Trans AIEE, 47, 617-644.
4. Wiener, N. (1949). Extrapolation, Interpolation, and Smoothing of Stationary Time Series.
5. Proakis & Manolakis (2006). Digital Signal Processing, 4th ed.
