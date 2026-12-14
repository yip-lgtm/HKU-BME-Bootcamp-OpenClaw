# Week 3 — Bioenergetics, Enzymes & Metabolism（生物能量學、酵素與代謝）BMED2301

## Readings 附註閱讀指南

本週圍繞工程問題：細胞如何在接近恆溫恆壓下把食物化學能轉成可做功形式，並在需求驟變時維持穩態。原文目標包括 ATP 能量貨幣、糖酵解步驟與調控、檸檬酸循環、氧化磷酸化與化學滲透、葡萄糖能量產率計算。重寫版保留這些事實並連回熱力學、動力學與生物醫學量測建模。

This week centres on an engineering question: how does a cell, at nearly constant temperature and pressure, convert the chemical energy of food into a form that can do work, and maintain homeostasis when demand changes abruptly? The original objectives include ATP as an energy currency, the steps and regulation of glycolysis, the citric acid cycle, oxidative phosphorylation and chemiosmosis, and calculation of the energy yield from glucose. This rewrite preserves those facts and connects them back to thermodynamics, kinetics, and biomedical measurement and modelling.

原文指定Lehninger第八版十三至十七章、Harper第三十一版十五至十七章、Krebs、Mitchell、Boyer論文與Khan Academy資源；本版逐項附註閱讀目的與查核問題。

The original assigns chapters thirteen to seventeen of the eighth edition of Lehninger, chapters fifteen to seventeen of the thirty-first edition of Harper, the papers of Krebs, Mitchell and Boyer, and Khan Academy resources; this version annotates each item with its reading purpose and checking questions.

## 學者與歷史定位 Scholars

Krebs與Johnson（1937）提出檸檬酸循環證據；Mitchell（1961）提出化學滲透並於1978年獲諾貝爾獎；Boyer（1997）闡述ATP合酶結合變化；Warburg（1924）報告腫瘤有氧糖酵解。閱讀歷史不是背年份，而是看每個模型解決了什麼舊問題、留下什麼新問題。考試與報告引用學者時應同時寫出年份、主張與證據類型，避免只貼名字。生物醫學工程的進步常來自量測工具使舊爭論可判別，因此歷史線索也是實驗設計線索。

Krebs and Johnson (1937) presented evidence for the citric acid cycle; Mitchell (1961) proposed chemiosmosis and received the Nobel Prize in 1978; Boyer (1997) set out the binding-change mechanism of ATP synthase; and Warburg (1924) reported aerobic glycolysis in tumours. Reading this history is not about memorising years, but about seeing what old problem each model solved and what new problem it left behind. When citing scholars in examinations and reports, give the year, the claim and the type of evidence together, rather than merely attaching a name. Progress in biomedical engineering often comes from measurement tools that make old disputes decidable, so historical clues are also clues for experimental design.

## 中英對照概念表 Bilingual Glossary

| English | 中文 | 定義與判讀 |
|---|---|---|
| Bioenergetics | 生物能量學 | 生物能量轉換的熱力學 |
| Gibbs free energy | 吉布斯自由能 | 恆溫恆壓可做有用功的能量 |
| ATP hydrolysis | ATP水解 | ATP轉ADP加磷酸並耦合做功 |
| Glycolysis | 糖酵解 | 葡萄糖在胞質分解為丙酮酸 |
| PFK-1 | 磷酸果糖激酶-1 | 糖酵解主要限速調控點 |
| Citric acid cycle | 檸檬酸循環 | 粒線體氧化乙醯輔酶A |
| Oxidative phosphorylation | 氧化磷酸化 | 電子傳遞耦合ATP合成 |
| Chemiosmosis | 化學滲透 | 質子梯度驅動ATP合成 |
| Proton motive force | 質子動力勢 | 膜電位與pH梯度合成 |
| Electron transport chain | 電子傳遞鏈 | 內膜複合體依電位排列 |
| P/O ratio | 磷氧比 | 每對電子生成ATP數 |
| Substrate-level phosphorylation | 底物水平磷酸化 | 高能底物直接轉磷酸基 |
| Warburg effect | 瓦爾堡效應 | 有氧下仍偏重糖酵解 |
| Allosteric regulation | 變構調控 | 效應物結合非活性位點 |
| Uncoupling | 解偶聯 | 質子漏回並產熱耗散 |

使用對照表時先遮住中文欄自測，再遮住英文欄反向回憶。術語定義必須連同單位、方向與適用條件一起記，單背譯名無法應付計算與判讀題。

When using the glossary, first cover the Chinese column and test yourself, then cover the English column and recall in the reverse direction. Definitions of terms must be learned together with their units, directions and conditions of applicability; memorising translated names alone will not suffice for calculation and interpretation questions.

## 五個核心心智模型 Five Mental Models

### 模型 1：ATP是貨幣而非倉庫

ATP價值來自水解整體自由能與高ATP/ADP比，細胞每日周轉量大而庫存小，像即時支付系統。真正儲備是糖原、脂肪與磷酸肌酸，產能耗能須持續匹配。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The value of ATP comes from the overall free energy of its hydrolysis and from a high ATP/ADP ratio; the cell turns over a large amount each day while holding only a small inventory, like a real-time payment system. The true reserves are glycogen, fat and phosphocreatine, and energy production and consumption must be continuously matched. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 2：化學滲透把氧化還原轉成勢能

電子傳遞泵質子形成電化學梯度，ATP合酶讓質子回流並旋轉催化。內膜漏質子時呼吸仍行卻難產ATP，如水壩漏水失去壓差。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Electron transport pumps protons to form an electrochemical gradient, and ATP synthase lets protons flow back, rotating as it catalyses synthesis. When the inner membrane leaks protons, respiration continues yet ATP is hard to produce, like a leaking dam losing its pressure difference. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 3：代謝是受控流量網絡

各路徑共享中間物與輔因子，PFK-1同時感受AMP、ATP、檸檬酸與果糖二磷酸，整合需求與原料訊息。瓶頸與回饋是網絡而非直線的自然結果。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The pathways share intermediates and cofactors, and PFK-1 simultaneously senses AMP, ATP, citrate and fructose bisphosphate, integrating signals of demand and raw-material supply. Bottlenecks and feedback are the natural result of a network rather than a straight line. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 4：還原當量價值取決於進入點

NADH由複合體I進入泵更多質子，FADH2繞過首泵，現代P/O比約2.5與1.5而非舊整數3與2。差異來自還原電位與化學計量。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

NADH enters at complex I and pumps more protons, whereas FADH2 bypasses the first pump, so the modern P/O ratios are about 2.5 and 1.5 rather than the old integers 3 and 2. The difference comes from reduction potentials and stoichiometry. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 5：穩態靠回饋而非固定產率

30至32ATP取決於穿梭、質子漏與運輸成本。細胞優先維持ATP/ADP與氧化還原平衡，運動缺氧疾病都會改實際產率。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The yield of 30 to 32 ATP depends on the shuttle used, proton leak and transport costs. The cell gives priority to maintaining the ATP/ADP ratio and redox balance, and exercise, hypoxia and disease all change the actual yield. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：化學中間物還是質子梯度

化學耦合派主張高能中間物驅動磷酸化，理由是生物合成多靠化學中間物；化學滲透派以Mitchell一九六一年模型指出封閉膜與梯度足以重建合成，解偶聯劑消散梯度即拆耦合。脂質體重建與Boyer機制使後者成共識，局部質子傳導仍在研究。

The chemical-coupling school argued that a high-energy intermediate drives phosphorylation, on the grounds that biosynthesis mostly relies on chemical intermediates; the chemiosmotic school, following Mitchell's 1961 model, pointed out that a sealed membrane and a gradient are sufficient to reconstitute synthesis, and that uncouplers, by dissipating the gradient, break the coupling. Liposome reconstitution and Boyer's mechanism made the latter the consensus, although local proton conduction is still under study.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 2：三十、三十二還是三十八ATP

舊算法以P/O比三與二得三十六至三十八，整數易教；現代量測顯示非整數化學計量得三十至三十二，差異含穿梭與運輸成本。嚴謹說法應給條件範圍而非單一常數。

The old calculation, with P/O ratios of three and two, gave thirty-six to thirty-eight, and integers are easy to teach; modern measurements show non-integer stoichiometry giving thirty to thirty-two, the difference including shuttle and transport costs. A rigorous statement should give a conditional range rather than a single constant.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 3：Warburg效應是缺陷還是適應

缺陷派指粒線體受損迫使糖酵解；適應派指高速糖酵解供增殖碳骨架且粒線體常完整。現代觀點視為增殖訊號與微環境共同選擇的代謝重編程。

The defect school holds that mitochondrial damage forces glycolysis; the adaptation school holds that high-rate glycolysis supplies carbon skeletons for proliferation while the mitochondria often remain intact. The modern view treats it as metabolic reprogramming jointly selected by proliferative signalling and the microenvironment.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

## 核心方程 Equations

$$\Delta G=\Delta G^{\circ\prime}+RT\ln Q$$

$$\Delta G^{\circ\prime}=-nF\Delta E^{\circ\prime}$$

$$\Delta p=\Delta\psi-\frac{2.303RT}{F}\Delta\mathrm{pH}$$

$$v=\frac{V_{\max}[S]}{K_m+[S]}$$

$$\mathrm{Yield}\approx4+10(2.5)+2(1.5)=32$$

每條方程都要檢查單位、符號約定與極限行為。代入數字前先估量級，算完再以守恆、對稱或特殊值驗算。若結果與直覺相反，先查定義域與正負號，再懷疑理論。方程不是裝飾，而是把心智模型壓縮成可計算形式。

Every equation must be checked for units, sign conventions and limiting behaviour. Estimate the order of magnitude before substituting numbers, and after calculating, verify with conservation, symmetry or special values. If the result contradicts intuition, check the domain and the signs first, and only then doubt the theory. An equation is not decoration; it compresses a mental model into computable form.

## 圖解 Diagrams

```mermaid
flowchart TD
    N0["Glucose葡萄糖"]
    N1["Glycolysis糖酵解"]
    N2["Pyruvate丙酮酸"]
    N3["Acetyl-CoA乙醯輔酶A"]
    N4["Krebs循環"]
    N5["ETC電子傳遞"]
    N6["ATP合酶"]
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

1. **為何細胞內ATP水解實際自由能比標準值更負？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

1. **Why is the actual free energy of ATP hydrolysis inside the cell more negative than the standard value?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

2. **內膜質子通透增加時耗氧與ATP產率如何變？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

2. **When proton permeability of the inner membrane increases, how do oxygen consumption and ATP yield change?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

3. **PFK-1為何同時感受四種效應物？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

3. **Why does PFK-1 sense four effectors at once?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

4. **兩種穿梭如何造成三十與三十二差異？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

4. **How do the two shuttles produce the difference between thirty and thirty-two?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

5. **缺氧時乳酸生成為何不可或缺？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

5. **Why is lactate production indispensable under hypoxia?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

6. **粒線體突變為何先傷高耗能組織？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

6. **Why do mitochondrial mutations injure high-energy-demand tissues first?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

7. **棕色脂肪解偶聯為何是功能非浪費？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

7. **Why is uncoupling in brown fat a function rather than waste?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

8. **Km與Vmax各答什麼調控問題？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

8. **What regulatory question does each of Km and Vmax answer?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

9. **檸檬酸循環哪些步釋放二氧化碳？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

9. **Which steps of the citric acid cycle release carbon dioxide?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

10. **如何實驗區分底物不足、傳遞受阻與質子漏？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

10. **How can an experiment distinguish substrate shortage, blocked transport and proton leak?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

## 五個 Deep Dive

### Deep Dive 1：質子動力勢兩分量

膜電位與pH梯度可互換，只量其一會誤判能量狀態，探針校準是量測關鍵。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Membrane potential and the pH gradient are interchangeable, so measuring only one can misjudge the energy state, and probe calibration is the key to measurement. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 2：果糖二磷酸訊號

它非糖酵解中間物而是專門調控訊號，激素經雙功能酵素切換肝臟糖酵解與糖質新生。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

It is not a glycolytic intermediate but a dedicated regulatory signal, and hormones switch hepatic glycolysis and gluconeogenesis through a bifunctional enzyme. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 3：穿梭與組織差異

蘋果酸穿梭產率高，甘油磷酸穿梭較快，組織選擇反映流量與穩態權衡。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

The malate shuttle gives a higher yield and the glycerol-phosphate shuttle is faster, so a tissue's choice reflects a trade-off between flux and homeostasis. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 4：粒線體閾值效應

突變比例未達閾值表型可正常，超過後呼吸陡降，建模須用異質性比例。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

When the mutant proportion has not reached the threshold, the phenotype can be normal; beyond it, respiration falls steeply, so modelling must use the heteroplasmy proportion. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 5：代謝流量分析

同位素追蹤估實際流量，濃度高可能是產量大或下游堵塞，流量才能分辨。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Isotope tracing estimates actual flux; a high concentration may mean large production or a downstream blockage, and only flux can tell them apart. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

## 十題編號詳解 Numbered Solutions

### 詳解 1：細胞條件自由能

標準值約負三十點五，代入高ATP低ADP得約負五十六千焦每摩爾。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The standard value is about minus thirty point five, and substituting high ATP and low ADP gives about minus fifty-six kilojoules per mole. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 2：葡萄糖產率

底物水平四加十NADH與二FADH2以二點五與一點五計得三十二，甘油磷酸穿梭得三十。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Substrate-level phosphorylation contributes four, and ten NADH and two FADH2 counted at two point five and one point five give thirty-two, while the glycerol-phosphate shuttle gives thirty. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 3：NADH氧化

電位差約一點一四伏，二電子自由能約負二百二十千焦，支持約二點五ATP。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The potential difference is about one point one four volts, and the free energy for two electrons is about minus two hundred and twenty kilojoules, supporting about two point five ATP. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 4：酵素動力學

底物等Km時速率半Vmax，四倍Km時零點八Vmax，競爭抑制升表觀Km。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

When substrate equals Km the rate is half of Vmax, at four times Km it is zero point eight of Vmax, and competitive inhibition raises the apparent Km. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 5：乳酸再生NAD

丙酮酸還原為乳酸再生NAD加，使缺氧糖酵解淨二ATP得以持續。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Reduction of pyruvate to lactate regenerates NAD+, allowing hypoxic glycolysis, with a net two ATP, to continue. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 6：質子漏

呼吸加快耗氧升但每氧ATP降，能量以熱耗散。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Respiration accelerates and oxygen consumption rises, but ATP per oxygen falls and the energy is dissipated as heat. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 7：PFK-1整合

ATP表充足、AMP表不足、檸檬酸表原料足、果糖二磷酸傳激素狀態。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

ATP signals sufficiency, AMP signals shortage, citrate signals ample raw material, and fructose bisphosphate conveys hormonal state. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 8：循環計量

每乙醯輔酶A產三NADH、一FADH2、一GTP、二二氧化碳。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Each acetyl-CoA produces three NADH, one FADH2, one GTP and two carbon dioxide. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 9：解偶聯實驗

質子載體使呼吸升、電位降、ATP減，證梯度為耦合中介。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

A proton carrier makes respiration rise, potential fall and ATP decrease, proving that the gradient is the coupling intermediary. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 10：代謝量測設計

同時量耗氧乳酸ATP比與膜電位並以抑制劑定位瓶頸。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Measure oxygen consumption, lactate, the ATP ratio and membrane potential simultaneously, and use inhibitors to locate the bottleneck. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

## 總結與自查清單 Summary Checklist

- 能否不用看筆記說出五模型與各自邊界？
  Can you state the five models and their respective boundaries without looking at your notes?
- 能否替三分歧各寫最強論點與判別證據？
  Can you write the strongest argument and the discriminating evidence for each of the three disagreements?
- 能否手算十詳解並檢查單位？
  Can you calculate the ten worked solutions by hand and check the units?
- 能否解釋五圖的輸入輸出與回饋？
  Can you explain the inputs, outputs and feedback of the five diagrams?
- 能否引用學者年份而不捏造書目？
  Can you cite scholars and years without fabricating a bibliography?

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
  Write the model and assumptions first, then the equations and numbers.
- 每個結論附條件、單位與量級檢查。
  Attach conditions, units and an order-of-magnitude check to every conclusion.
- 分歧題寫雙方最強論點與判別證據。
  For disagreement questions, write both sides' strongest arguments and the discriminating evidence.
- 計算題改參數驗算，判讀題給反例。
  For calculation questions, change a parameter and verify; for interpretation questions, give a counterexample.
- 引用寫作者年份，圖表寫軸名單位。
  Cite author and year; label axes and units on figures.
- 未掌握項回到自查表逐項清除。
  Return items not yet mastered to the self-check table and clear them one by one.

- Write the model and assumptions first, then the equations and numbers.
- Attach conditions, units and an order-of-magnitude check to every conclusion.
- For disagreement questions, write both sides' strongest arguments and the discriminating evidence.
- For calculation questions, change a parameter and verify; for interpretation questions, give a counterexample.
- Cite author and year; label axes and units on figures.
- Return items not yet mastered to the self-check table and clear them one by one.

## References

1. Krebs & Johnson (1937). Enzymologia, 4, 148-156.
2. Mitchell, P. (1961). Nature, 191, 144-148.
3. Boyer, P.D. (1997). Annual Review of Biochemistry, 66, 717-749.
4. Nelson & Cox (2021). Lehninger Principles of Biochemistry, 8th ed.
5. Rodwell et al. (2018). Harper's Illustrated Biochemistry, 31st ed.
