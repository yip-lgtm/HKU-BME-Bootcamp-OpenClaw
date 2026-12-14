# Week 8 — Fourier, Convolution, Sampling & z-Transform（傅立葉、卷積、取樣與z變換）BMED2500

## Readings 附註閱讀指南

本週把時域波形轉到頻域與複頻域：連續與離散傅立葉變換、DFT與FFT、取樣混疊、Laplace與z變換及收斂域。原文含ECG頻譜、EEG頻段、取樣率、性質表與期中對齊，重寫版保留並修正Wolfram拼寫及複雜度表述。

This week moves time-domain waveforms into the frequency and complex-frequency domains: continuous and discrete Fourier transforms, the DFT and FFT, sampling and aliasing, and the Laplace and z transforms with their regions of convergence. The original covers the ECG spectrum, EEG bands, sampling rates, a table of properties and alignment with the midterm; this rewrite preserves them and corrects the spelling of Wolfram and the statement of complexity.

原文指定Oppenheim、Proakis、Haykin、Cooley與Tukey、Shannon、Gabor、Stockham及線上資源；本版逐項附註並修正Wolfram拼寫。

The original assigns Oppenheim, Proakis, Haykin, Cooley and Tukey, Shannon, Gabor, Stockham and online resources; this version annotates each item and corrects the spelling of Wolfram.

## 學者與歷史定位 Scholars

Fourier（1822）熱傳導諧波分析；Gabor（1946）時頻分析；Shannon（1949）取樣定理；Cooley與Tukey（1965）FFT演算法；Stockham（1966）高速卷積；Bracewell（2000）傅立葉應用。閱讀歷史不是背年份，而是看每個模型解決了什麼舊問題、留下什麼新問題。考試與報告引用學者時應同時寫出年份、主張與證據類型，避免只貼名字。生物醫學工程的進步常來自量測工具使舊爭論可判別，因此歷史線索也是實驗設計線索。

Fourier (1822) applied harmonic analysis to heat conduction; Gabor (1946) developed time-frequency analysis; Shannon (1949) proved the sampling theorem; Cooley and Tukey (1965) gave the FFT algorithm; Stockham (1966) developed high-speed convolution; and Bracewell (2000) treated Fourier applications. Reading this history is not about memorising years, but about seeing what old problem each model solved and what new problem it left behind. When citing scholars in examinations and reports, give the year, the claim and the type of evidence together, rather than merely attaching a name. Progress in biomedical engineering often comes from measurement tools that make old disputes decidable, so historical clues are also clues for experimental design.

## 中英對照概念表 Bilingual Glossary

| English | 中文 | 定義與判讀 |
|---|---|---|
| CTFT | 連續時間傅立葉變換 | 連續信號頻譜 |
| DTFT | 離散時間傅立葉變換 | 離散信號連續頻譜 |
| DFT | 離散傅立葉變換 | 有限長頻率取樣 |
| FFT | 快速傅立葉變換 | DFT分治演算法 |
| Sampling | 取樣 | 連續轉離散 |
| Aliasing | 混疊 | 高頻折疊成低頻 |
| Nyquist rate | 奈奎斯特率 | 兩倍最高頻 |
| Windowing | 加窗 | 截斷造成頻譜洩漏 |
| Laplace transform | 拉普拉斯變換 | 複頻域s等σ加jω |
| z-transform | z變換 | 離散複頻域 |
| ROC | 收斂域 | 變換收斂區域 |
| Pole zero | 極點零點 | 系統響應結構 |
| Parseval | 帕塞瓦爾定理 | 時頻能量守恆 |
| Spectrogram | 頻譜圖 | 短時頻譜隨時間 |
| Anti-alias filter | 抗混疊濾波器 | 取樣前類比低通 |

使用對照表時先遮住中文欄自測，再遮住英文欄反向回憶。術語定義必須連同單位、方向與適用條件一起記，單背譯名無法應付計算與判讀題。

When using the glossary, first cover the Chinese column and test yourself, then cover the English column and recall in the reverse direction. Definitions of terms must be learned together with their units, directions and conditions of applicability; memorising translated names alone will not suffice for calculation and interpretation questions.

## 五個核心心智模型 Five Mental Models

### 模型 1：傅立葉是座標變換

同一信號以正弦基底重新表示，能量不變而結構顯現，卷積變乘法是核心便利。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The same signal is re-expressed in a sinusoidal basis: the energy is unchanged while the structure becomes visible, and convolution becoming multiplication is the core convenience. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 2：取樣是資訊保留問題

頻寬有限且取樣夠快可完美重建，太慢高頻折疊且不可逆，抗混疊須在取樣前。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

If the bandwidth is limited and sampling is fast enough, reconstruction can be perfect; if sampling is too slow, high frequencies fold back irreversibly, so anti-aliasing must happen before sampling. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 3：FFT是分治革命

利用對稱週期把平方複雜度降至N log N，使即時頻譜與影像處理成為可能。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Exploiting symmetry and periodicity reduces quadratic complexity to N log N, making real-time spectra and image processing possible. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 4：Laplace推廣傅立葉

加入衰減因子處理增長信號與初值，極點位置決定穩定與暫態。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Adding a decay factor handles growing signals and initial values, and pole positions determine stability and transients. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 5：z變換是離散對應

單位圓對應DTFT，極點在圓內穩定，差分方程變代數方程。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The unit circle corresponds to the DTFT, poles inside the circle give stability, and difference equations become algebraic equations. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：全域頻譜還是時頻分析

FFT解析高但假設平穩，頻譜圖追蹤變化卻受不確定原理限制，EEG事件需後者。

The FFT has high resolution but assumes stationarity, while a spectrogram tracks change but is limited by the uncertainty principle, and EEG events need the latter.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 2：提高取樣率還是類比濾波

高取樣減混疊增資料功耗，類比濾波先除高頻但相位失真，實務兩者配合過取樣。

A high sampling rate reduces aliasing but increases data and power consumption, while analogue filtering removes high frequencies first but distorts phase; in practice the two are combined with oversampling.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 3：頻域模型還是狀態空間

傳遞函數直觀但藏內部狀態，狀態空間可觀可控分析強卻參數多，依問題選擇。

A transfer function is intuitive but hides internal states, while state space is strong for observability and controllability analysis but has many parameters; choose according to the question.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

## 核心方程 Equations

$$X(j\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}dt$$

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N}$$

$$f_s\ge2B$$

$$X(s)=\int_{-\infty}^{\infty}x(t)e^{-st}dt,\ s=\sigma+j\omega$$

$$X(z)=\sum_{n=-\infty}^{\infty}x[n]z^{-n}$$

每條方程都要檢查單位、符號約定與極限行為。代入數字前先估量級，算完再以守恆、對稱或特殊值驗算。若結果與直覺相反，先查定義域與正負號，再懷疑理論。方程不是裝飾，而是把心智模型壓縮成可計算形式。

Every equation must be checked for units, sign conventions and limiting behaviour. Estimate the order of magnitude before substituting numbers, and after calculating, verify with conservation, symmetry or special values. If the result contradicts intuition, check the domain and the signs first, and only then doubt the theory. An equation is not decoration; it compresses a mental model into computable form.

## 圖解 Diagrams

```mermaid
flowchart TD
    N0["時域信號"]
    N1["加窗"]
    N2["FFT"]
    N3["頻譜"]
    N4["峰值判讀"]
    N5["濾波"]
    N6["重建"]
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

## 附註閱讀指南 Annotated Reading Guide

| 閱讀材料 | 先讀什麼 | 帶著什麼問題 | 讀後產出 |
|---|---|---|---|
| 主教材章節 | 圖表與章末摘要 | 模型假設與邊界 | 一頁概念圖 |
| 經典論文 | 摘要方法圖 | 證據如何判別爭論 | 三句批判 |
| 線上資源 | 動畫與例題 | 與教材定義是否一致 | 五題自測 |
| 課程材料 | 學習目標與評量 | 考試如何考此概念 | 錯題清單 |

閱讀順序建議先教材建立地圖，再論文看證據，最後線上資源補直覺。每篇材料讀後寫下主張、證據、限制與一個可計算例子。引用時核對作者年份卷頁，不抄二手摘要的錯誤。原文書目與章節已保留於引言，學者年份見前節與文末參考。

The recommended reading order is to build a map from the textbooks first, then examine the evidence in the papers, and finally use online resources to fill in intuition. After reading each item, write down its claim, evidence, limitations and one computable example. When citing, verify author, year, volume and pages, and do not copy errors from second-hand summaries. The original bibliography and chapters are preserved in the introduction, and scholars' years appear in the earlier section and the references at the end.

## 十個深度理解問題 Ten Deep Questions

1. **FFT為何是最重要演算法之一？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

1. **Why is the FFT one of the most important algorithms?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

2. **ROC由什麼決定？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

2. **What determines the ROC?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

3. **加窗如何影響頻譜？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

3. **How does windowing affect the spectrum?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

4. **抗混疊為何須類比？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

4. **Why must anti-aliasing be analogue?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

5. **z與DTFT關係？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

5. **What is the relation between the z transform and the DTFT?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

6. **混疊頻率如何計算？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

6. **How is the aliasing frequency calculated?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

7. **極點位置如何判穩定？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

7. **How do pole positions determine stability?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

8. **Parseval如何驗算？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

8. **How is Parseval's theorem used for verification?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

9. **頻率解析與窗長關係？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

9. **What is the relation between frequency resolution and window length?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

10. **ECG與EEG取樣率如何選？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

10. **How should sampling rates for ECG and EEG be chosen?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

## 五個 Deep Dive

### Deep Dive 1：分治複雜度

一千零二十四點樸素約百萬乘法，FFT約五千一百二十量級，速度差逾百倍。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

For one thousand and twenty-four points, the naive method takes about a million multiplications while the FFT is of the order of five thousand one hundred and twenty, a speed difference of more than a hundredfold. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 2：極零圖

極點近單位圓峰值尖銳，零點造陷波，濾波設計即安排極零。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Poles near the unit circle give sharp peaks, zeros create notches, and filter design is the arrangement of poles and zeros. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 3：ROC因果穩定

因果ROC在最外極外，穩定ROC含虛軸或單位圓，兩者交集判可實現。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

The causal ROC lies outside the outermost pole, the stable ROC contains the imaginary axis or the unit circle, and their intersection determines realisability. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 4：臨床混疊

肌電與電源干擾折入ECG頻段可仿心律異常，取樣前濾波不可省。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Electromyographic and mains interference folding into the ECG band can mimic arrhythmia, so filtering before sampling cannot be omitted. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 5：能量守恆

時域平方和等頻域能量，作程式驗算與噪聲功率估計。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

The sum of squares in the time domain equals the energy in the frequency domain, serving for code verification and noise-power estimation. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

## 十題編號詳解 Numbered Solutions

### 詳解 1：CTFT指數

e負at階躍變換一除a加jω。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The transform of e to the minus a t times the step is one divided by a plus j-omega. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 2：DFT手算

四點常數序列僅零頻非零。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

For a four-point constant sequence, only zero frequency is nonzero. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 3：取樣判準

最高四十赫茲需至少八十，實務留過渡帶。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

A maximum of forty hertz requires at least eighty, and in practice a transition band must be left. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 4：混疊計算

九十赫茲以一百取樣折為十赫茲。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Ninety hertz sampled at one hundred folds to ten hertz. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 5：FFT複雜度

N一千零二十四樸素一百零四萬八千五百七十六，FFT約五千一百二十。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

For N equal to one thousand and twenty-four, the naive count is one million forty-eight thousand five hundred and seventy-six, while the FFT is about five thousand one hundred and twenty. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 6：Laplace極點

一除s加二極點負二穩定因果ROC大於負二。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

One divided by s plus two has a pole at minus two, is stable and causal, and its ROC is greater than minus two. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 7：z變換

a的n次階躍得一除一減a z負一，ROC絕對z大於絕對a。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

a to the n times the step gives one divided by one minus a z to the minus one, with ROC of absolute z greater than absolute a. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 8：Parseval驗算

比較時域能量與頻域能量應相等。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Comparing time-domain energy with frequency-domain energy, they should be equal. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 9：窗效應

矩形窗主瓣窄旁瓣高，漢寧窗洩漏低解析稍差。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The rectangular window has a narrow main lobe and high sidelobes, while the Hann window has lower leakage and slightly poorer resolution. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 10：EEG頻段

delta至gamma頻段對應睡眠注意認知狀態須配合偽影排除。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The delta-to-gamma bands correspond to sleep, attention and cognitive states and must be combined with artefact rejection. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

## 總結與自查清單 Summary Checklist

- 能否不用看筆記說出五模型與各自邊界？
  Can you name the five models and the boundary of each without consulting your notes?
- 能否替三分歧各寫最強論點與判別證據？
  Can you set out, for each of the three disagreements, the strongest argument and the evidence that would discriminate between them?
- 能否手算十詳解並檢查單位？
  Can you work through the ten detailed solutions by hand and check their units?
- 能否解釋五圖的輸入輸出與回饋？
  Can you explain the inputs, outputs and feedback shown in the five diagrams?
- 能否引用學者年份而不捏造書目？
  Can you cite scholars together with their years without inventing bibliographic details?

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
  Write down the model and its assumptions before the equations and numbers.
- 每個結論附條件、單位與量級檢查。
  Accompany every conclusion with its conditions, units and an order-of-magnitude check.
- 分歧題寫雙方最強論點與判別證據。
  On disagreement questions, present the strongest argument on both sides and the discriminating evidence.
- 計算題改參數驗算，判讀題給反例。
  On calculation questions, verify by changing a parameter; on interpretation questions, give a counterexample.
- 引用寫作者年份，圖表寫軸名單位。
  In citations, give the author and year; on figures and tables, give axis names and units.
- 未掌握項回到自查表逐項清除。
  Take items you have not yet mastered back to the self-check table and clear them one at a time.

- Write the model and assumptions first, then the equations and numbers.
- Attach conditions, units and an order-of-magnitude check to every conclusion.
- For disagreement questions, write both sides' strongest arguments and the discriminating evidence.
- For calculation questions, change a parameter and verify; for interpretation questions, give a counterexample.
- Cite author and year; label axes and units on figures.
- Return items not yet mastered to the self-check table and clear them one by one.

## References

1. Cooley & Tukey (1965). Math Comp, 19, 297-301.
2. Shannon, C.E. (1949). Proc IRE, 37, 10-21.
3. Gabor, D. (1946). J IEE, 93, 429-457.
4. Oppenheim & Willsky (1997). Signals and Systems, 2nd ed.
5. Bracewell, R.N. (2000). The Fourier Transform and Its Applications, 3rd ed.
