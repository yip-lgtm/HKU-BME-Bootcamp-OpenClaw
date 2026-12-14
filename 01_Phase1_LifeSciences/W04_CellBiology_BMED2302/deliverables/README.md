# Week 4 — Cell Biology & Membrane Transport（細胞生物學與膜運輸）BMED2302

## Deliverables 作業：概念圖、問題集與模擬報告

本週把細胞視為膜分隔、蛋白機器運作、骨架支撐的工程系統。原文目標包括流動鑲嵌模型、胞器功能、Fick定律、被動與主動運輸、鈉鉀泵、囊泡運輸及生物感測與藥物遞送應用。重寫版保留Alberts與Lodish範圍並修正擴散時間答案矛盾。

This week treats the cell as an engineering system partitioned by membranes, operated by protein machines and supported by a cytoskeleton. The original objectives include the fluid mosaic model, organelle functions, Fick's law, passive and active transport, the sodium-potassium pump, vesicular transport, and applications in biosensing and drug delivery. This rewrite preserves the scope of Alberts and Lodish and corrects the contradiction in the diffusion-time answer.

原文三交付為概念圖四十分、問題集三十五分、模擬報告二十五分，含六題計算與評分規準；本版保留結構並給範例答案框架。

The original three deliverables are a concept map worth forty marks, a problem set worth thirty-five and a simulation report worth twenty-five, including six calculation questions and marking criteria; this version preserves the structure and gives a framework for model answers.

## 學者與歷史定位 Scholars

Singer與Nicolson（1972）流動鑲嵌模型；Skou（1957）發現鈉鉀泵；Hodgkin與Huxley（1952）動作電位模型；Goldman（1943）膜電位方程；Blobel與Dobberstein（1975）訊號假說；Sutherland闡明cAMP並於1971年獲諾貝爾獎。閱讀歷史不是背年份，而是看每個模型解決了什麼舊問題、留下什麼新問題。考試與報告引用學者時應同時寫出年份、主張與證據類型，避免只貼名字。生物醫學工程的進步常來自量測工具使舊爭論可判別，因此歷史線索也是實驗設計線索。

Singer and Nicolson (1972) proposed the fluid mosaic model; Skou (1957) discovered the sodium-potassium pump; Hodgkin and Huxley (1952) modelled the action potential; Goldman (1943) gave the membrane-potential equation; Blobel and Dobberstein (1975) proposed the signal hypothesis; and Sutherland elucidated cAMP and received the Nobel Prize in 1971. Reading this history is not about memorising years, but about seeing what old problem each model solved and what new problem it left behind. When citing scholars in examinations and reports, give the year, the claim and the type of evidence together, rather than merely attaching a name. Progress in biomedical engineering often comes from measurement tools that make old disputes decidable, so historical clues are also clues for experimental design.

## 中英對照概念表 Bilingual Glossary

| English | 中文 | 定義與判讀 |
|---|---|---|
| Fluid mosaic | 流動鑲嵌模型 | 蛋白嵌於流動雙層可側移 |
| Bilayer | 磷脂雙層 | 親水頭外疏水尾內 |
| Fick law | 菲克定律 | 通量正比濃度梯度 |
| Facilitated diffusion | 促進擴散 | 經通道載體順梯度 |
| Primary active | 初級主動運輸 | 直接水解ATP逆梯度 |
| Secondary active | 次級主動運輸 | 借離子梯度驅動溶質 |
| NaK ATPase | 鈉鉀泵 | 排三鈉攝二鉀 |
| Nernst | 能斯特電位 | 單離子平衡電位 |
| Goldman | 高盛方程 | 通透加權膜電位 |
| Osmosis | 滲透 | 水朝高溶質側移動 |
| Endocytosis | 胞吞作用 | 膜內陷攝入囊泡 |
| Clathrin | 網格蛋白 | 包被小窩籠狀蛋白 |
| Cytoskeleton | 細胞骨架 | 肌動蛋白中間絲微管 |
| Second messenger | 第二信使 | 如cAMP放大訊號 |
| Amplification | 訊號放大 | 級聯產生大量效應 |

使用對照表時先遮住中文欄自測，再遮住英文欄反向回憶。術語定義必須連同單位、方向與適用條件一起記，單背譯名無法應付計算與判讀題。

When using the glossary, first cover the Chinese column and test yourself, then cover the English column and recall in the reverse direction. Definitions of terms must be learned together with their units, directions and conditions of applicability; memorising translated names alone will not suffice for calculation and interpretation questions.

## 五個核心心智模型 Five Mental Models

### 模型 1：膜是選擇性介面

雙層通氣體疏水分子而擋離子極性分子，選擇性由通道載體泵決定，流動性容受體聚集與膜融合。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The bilayer passes gases and hydrophobic molecules but blocks ions and polar molecules; selectivity is determined by channels, carriers and pumps, and fluidity permits receptor clustering and membrane fusion. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 2：梯度是細胞電池

鈉梯度驅葡萄糖共運、質子梯度驅ATP、鈣梯度作訊號，泵充電通道放電，穩態成本高。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The sodium gradient drives glucose cotransport, the proton gradient drives ATP synthesis, and the calcium gradient serves as a signal; pumps charge and channels discharge, and homeostasis is costly. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 3：擴散快於微米慢於毫米

時間隨距離平方增，跨細胞約十分之一秒，跨組織則需循環灌流，解釋肺泡與支架設計。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Time increases with the square of distance: about a tenth of a second across a cell, whereas across tissue, circulation and perfusion are required, which explains alveolar and scaffold design. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 4：胞器靠身份標籤分工

Rab與SNARE等標籤維持胞器身份與囊泡地址，LDL受體缺陷致家族高膽固醇。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

Labels such as Rab and SNARE maintain organelle identity and vesicle addresses, and defects in the LDL receptor cause familial hypercholesterolaemia. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

### 模型 5：放大與專一權衡

cAMP級聯放大百萬倍亦放大噪聲，分解與去敏感化負責關閉，系統需增益與復位。這個模型的第一個用途是預測：改變輸入、參數或邊界條件時，輸出應朝哪個方向變、時間尺度多長、哪個量保持守恆。第二個用途是診斷：當量測偏離預測，偏差型態能指出是參數錯誤、模型假設失效，還是量測鏈出問題。學習時請為每個模型寫一個正例、一個反例與一個邊界案例，正例確認理解，反例防止過度推廣，邊界案例則暴露近似條件。

The cAMP cascade amplifies a millionfold and also amplifies noise; degradation and desensitisation are responsible for switching it off, so the system needs both gain and reset. The first use of this model is prediction: when the input, parameters or boundary conditions change, in which direction should the output move, over what time scale, and which quantity remains conserved? The second use is diagnosis: when a measurement deviates from the prediction, the pattern of deviation can indicate whether the error lies in the parameters, in a failed model assumption, or in the measurement chain. When studying, write one positive example, one counterexample and one boundary case for each model: the positive example confirms understanding, the counterexample prevents overgeneralisation, and the boundary case exposes the conditions under which the approximation holds.

在生物醫學情境中，模型還必須交代尺度與噪聲。分子、細胞、組織與器官層級的同一名稱可能代表不同機制，時間常數也差異巨大。把模型寫成可檢驗形式時，應列出狀態變數、輸入輸出、參數來源與不確定度，並說明哪個實驗結果會推翻它。這種寫法比堆疊術語更接近工程師與科學家的共同語言，也使後續程式、作業與測驗能共用同一套判準。

In a biomedical setting, a model must also account for scale and noise. The same name at the molecular, cellular, tissue and organ levels may refer to different mechanisms, and time constants differ enormously. When writing a model in testable form, list the state variables, inputs and outputs, parameter sources and uncertainties, and state which experimental result would falsify it. This way of writing is closer to the shared language of engineers and scientists than stacking up terminology, and it allows the subsequent code, assignments and quizzes to share a single set of criteria.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：漂浮還是骨架圍欄

流動模型證據為融合與光漂白恢復，圍欄模型指骨架脂筏限制奈米域，現代觀點為動態異質膜。

The evidence for the fluid model is fusion and fluorescence recovery after photobleaching; the fence model holds that the cytoskeleton and lipid rafts restrict nanodomains; and the modern view is of a dynamic, heterogeneous membrane.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 2：鉀通透還是泵定電位

鉀漏即時定電位近EK，泵貢數毫伏並長期維梯度，抑制泵先小去極化後梯度慢耗。

Potassium leak sets the potential near EK almost immediately, while the pump contributes a few millivolts and maintains the gradient over the long term; inhibiting the pump causes first a small depolarisation and then slow dissipation of the gradient.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

### 分歧 3：專一受體還是胞飲

受體介導專一飽和適合LDL，胞飲量大專一低，藥物遞送須權衡靶向攝取與逃逸。

Receptor-mediated uptake is specific and saturable and suits LDL, whereas pinocytosis takes up large amounts with low specificity, so drug delivery must trade off targeting, uptake and escape.

判讀分歧時要分清三層：事實層是量測到什麼，模型層是用什麼機制解釋，價值層是設計上願意付出什麼代價。許多爭論看似對立，實際在不同尺度或條件下同時成立。最強論點的寫法應替對方提出可被證據支持的版本，而非稻草人；再指出哪個判別實驗或參數範圍能區分兩者。報告中若只列結論不列條件，讀者無法判斷結論能否移植到新病人、新儀器或新資料集。

When interpreting a disagreement, distinguish three levels: the factual level is what was measured, the model level is the mechanism used to explain it, and the value level is what cost one is willing to pay in design. Many disputes appear opposed but in fact hold simultaneously at different scales or under different conditions. The strongest form of an argument presents the other side in a version that evidence could support, rather than as a straw man, and then identifies which discriminating experiment or parameter range can separate the two. If a report lists only conclusions without conditions, the reader cannot judge whether those conclusions can be transferred to a new patient, a new instrument or a new data set.

## 核心方程 Equations

$$J=-D\frac{dC}{dx}$$

$$\langle x^2\rangle=2Dt$$

$$E_X=\frac{RT}{zF}\ln\frac{[X]_o}{[X]_i}$$

$$V_m=\frac{RT}{F}\ln\frac{P_K[K]_o+P_{Na}[Na]_o+P_{Cl}[Cl]_i}{P_K[K]_i+P_{Na}[Na]_i+P_{Cl}[Cl]_o}$$

$$\Pi=iCRT$$

每條方程都要檢查單位、符號約定與極限行為。代入數字前先估量級，算完再以守恆、對稱或特殊值驗算。若結果與直覺相反，先查定義域與正負號，再懷疑理論。方程不是裝飾，而是把心智模型壓縮成可計算形式。

Every equation must be checked for units, sign conventions and limiting behaviour. Estimate the order of magnitude before substituting numbers, and after calculating, verify with conservation, symmetry or special values. If the result contradicts intuition, check the domain and the signs first, and only then doubt the theory. An equation is not decoration; it compresses a mental model into computable form.

## 圖解 Diagrams

```mermaid
flowchart TD
    N0["胞外"]
    N1["膜"]
    N2["通道"]
    N3["載體"]
    N4["泵"]
    N5["胞質"]
    N6["胞器"]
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

1. **葡萄糖雖小為何難穿脂雙層？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

1. **Why does glucose, though small, cross the lipid bilayer with difficulty?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

2. **擴散時間為何隨距離平方增？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

2. **Why does diffusion time increase with the square of distance?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

3. **靜息電位為何近EK？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

3. **Why is the resting potential close to EK?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

4. **抑制鈉鉀泵後電位濃度如何變？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

4. **After the sodium-potassium pump is inhibited, how do potential and concentrations change?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

5. **三種滲透液如何改紅血球？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

5. **How do the three kinds of osmotic solution change red blood cells?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

6. **內體pH如何控LDL分選？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

6. **How does endosomal pH control LDL sorting?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

7. **兩種骨架藥機制為何相反？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

7. **Why are the mechanisms of the two cytoskeletal drugs opposite?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

8. **cAMP如何兼顧放大專一關閉？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

8. **How does cAMP combine amplification, specificity and switching off?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

9. **脂筏證據爭議各何？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

9. **What are the respective points of controversy over the evidence for lipid rafts?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

10. **奈米藥如何平衡通透靶向毒性？** 思考路徑：先寫定義與守恆量，再寫機制鏈，最後給一個可量測預測與反例。只背結論不算理解，能指出條件改變時結論如何翻轉才算掌握。建議以三百字作答並附一條方程或一幅小圖。

10. **How should a nanomedicine balance permeability, targeting and toxicity?** Thinking path: first write the definitions and the conserved quantities, then write the chain of mechanisms, and finally give one measurable prediction and one counterexample. Merely memorising a conclusion does not count as understanding; mastery means being able to state how the conclusion reverses when the conditions change. Answer in about three hundred words, with one equation or one small diagram.

## 五個 Deep Dive

### Deep Dive 1：肺泡交換

通量取決面積厚度分壓，纖維化增厚氣腫減面積皆降交換。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Flux depends on area, thickness and partial-pressure difference; fibrosis thickens the barrier and emphysema reduces the area, and both reduce exchange. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 2：Goldman加權

電位為通透加權，靜息鉀主導，動作電位鈉驟增衝向ENa。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

The potential is permeability-weighted: potassium dominates at rest, and during the action potential sodium permeability rises abruptly and drives it towards ENa. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 3：內體分選

酸化解離LDL受體，受體回收LDL降解，V型ATP酶維pH。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Acidification dissociates LDL from its receptor; the receptor is recycled and the LDL degraded, while the V-type ATPase maintains the pH. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 4：骨架動力學

踏車與動態不穩定容快速重塑，藥物破動態平衡阻分裂。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Treadmilling and dynamic instability permit rapid remodelling, and drugs disrupt the dynamic balance and block division. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

### Deep Dive 5：電位量測

電極染料基因指示劑在解析侵入光毒間取捨需校準。深入時要追問證據來源：是直接量測、模型推論還是類比？參數來自哪個物種、組織或儀器？把結論移植到人體或臨床裝置時，尺度、噪聲與安全邊際如何改變？寫下一個能判別替代解釋的實驗，並預測兩種解釋各自的結果型態。這一步把閱讀轉成研究能力，也是生物醫學工程區別於純背誦的關鍵。

Electrodes, dyes and genetically encoded indicators trade off resolution, invasiveness and phototoxicity, and all require calibration. Going deeper, ask where the evidence comes from: is it direct measurement, model inference, or analogy? From which species, tissue or instrument do the parameters come? When the conclusion is transferred to the human body or a clinical device, how do scale, noise and safety margins change? Write down an experiment that could discriminate between alternative explanations, and predict the pattern of results each explanation would produce. This step turns reading into research ability, and it is also the key that distinguishes biomedical engineering from pure memorisation.

## 十題編號詳解 Numbered Solutions

### 詳解 1：氧通量

原文數據得三點一二乘十負四摩爾每平方米秒，總量約零點零一六四摩爾。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The original data give three point one two times ten to the minus four moles per square metre per second, for a total of about zero point zero one six four moles. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 2：擴散時間修正

二十微米除二倍擴散係數約零點一秒選A，原文C與摘要B矛盾以計算準。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Twenty micrometres divided by twice the diffusion coefficient gives about zero point one seconds, so option A is chosen; the original key C contradicts the summary B, and the calculation is authoritative. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 3：平衡電位

EK負九十ENa正六十ECl負七十ECa正一百二十毫伏最負為鉀。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

EK is minus ninety, ENa plus sixty, ECl minus seventy and ECa plus one hundred and twenty millivolts, so the most negative is potassium. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 4：Goldman電位

代原文值得約負七十毫伏，等通透時近零。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Substituting the original values gives about minus seventy millivolts, and with equal permeabilities it is near zero. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 5：泵能量

三鈉二鉀化學電學功約四十至五十千焦近ATP水解。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

The chemical and electrical work for three sodium and two potassium is about forty to fifty kilojoules, close to ATP hydrolysis. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 6：滲透

蒸餾水溶血、等滲鹽水保體積、高滲皺縮。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Distilled water causes haemolysis, isotonic saline preserves volume, and a hypertonic solution causes shrinkage. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 7：logP通透

脂溶高通透大，葡萄糖羥基氫鍵成本高，藥物約一至三為宜。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Lipid solubility gives high permeability, the hydroxyl groups of glucose impose a high hydrogen-bonding cost, and a value of about one to three is suitable for a drug. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 8：LDL胞吞

結合小窩dynamin切斷酸化解離回收降解。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Binding, coated pits, dynamin-mediated scission, acid dissociation, recycling and degradation follow in sequence. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 9：cAMP放大

一百乘一萬得一百萬倍未計下游級聯。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

One hundred multiplied by ten thousand gives a millionfold amplification, not counting downstream cascades. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

### 詳解 10：主動比較

初級直接ATP如鈉鉀泵，次級借鈉梯度如SGLT1。解題步驟固定為辨認已知與目標、選模型並寫假設、代入計算、單位與量級檢查、回到生理或工程情境判讀。若數值看似合理但單位錯誤，仍屬未完成；若公式正確但未說明適用條件，報告分數亦會被扣。建議把本題改一個參數重算，確認自己理解的是關係而非記住數字。

Primary active transport uses ATP directly, as in the sodium-potassium pump, whereas secondary active transport borrows the sodium gradient, as in SGLT1. The solution procedure is fixed: identify the knowns and the target, choose a model and state its assumptions, substitute and calculate, check units and order of magnitude, and finally interpret the result back in its physiological or engineering context. If a value looks reasonable but its units are wrong, the work is still unfinished; if a formula is correct but its conditions of applicability are not stated, marks will also be lost in a report. Redo this problem with one parameter changed, to confirm that you understand the relationship rather than merely remembering a number.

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

1. Singer & Nicolson (1972). Science, 175, 720-731.
2. Hodgkin & Huxley (1952). J Physiol, 117, 500-544.
3. Goldman, D.E. (1943). J Gen Physiol, 27, 37-60.
4. Alberts et al. (2015). Molecular Biology of the Cell, 6th ed.
5. Lodish et al. (2016). Molecular Cell Biology, 8th ed.
