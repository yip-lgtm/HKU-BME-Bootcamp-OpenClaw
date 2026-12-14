# Week 21 Deliverables — Advanced Biomedical Signals (BMED4504) 作業規格與範例

> EEG 管線報告、自適應噪聲抵消設計與每週反思：規格、評分準則與可仿效範例
>
> The EEG pipeline report, the adaptive noise-cancellation design and the weekly reflection: specifications, grading rubrics and worked examples to emulate.

本章以中英對照方式重寫：先保留原文的正確事實與作業結構，再補上心智模型、根本分歧、深度問題、專題深挖與編號詳解。閱讀時請把英文術語視為考試與文獻中的正式名稱，把中文解說視為理解其機制、邊界與取捨的橋樑；兩者對照使用，才能在答題、做實驗與寫報告時同時做到準確與可解釋。凡原文有明顯錯誤或過度簡化之處，本章會直接指出修正理由，而不是悄悄改掉，因為知道錯誤為何誘人，本身就是進階學習的一部分。

This chapter is rewritten bilingually: it first preserves the correct facts and assignment structure of the original, then adds mental models, fundamental disagreements, deep questions, focused deep dives and numbered solutions. Treat the English terms as the formal names used in examinations and the literature, and the Chinese exposition as a bridge to understanding mechanisms, boundaries and trade-offs; using the two together lets you be both accurate and able to explain yourself in answers, experiments and reports. Where the original contains a clear error or oversimplification, this chapter states the reason for the correction directly rather than silently changing it, because knowing why an error is tempting is itself part of advanced learning.

## 一、原文要點保留與修正（Original Points, Retained and Corrected）

- 截止時間保留原文：Week 21 週末星期日午夜前，提交至本 deliverables 目錄。
  - The deadline is retained: by Sunday midnight at the end of Week 21, submitted to this deliverables directory.
- Deliverable 1 為 EEG 訊號處理管線技術報告，2000–2500 字加 Python 程式；情境是為初創公司開發運動想像 BCI，須去除眼動、肌電與工頻偽影後提取特徵。
  - Deliverable 1 is a technical report on an EEG signal-processing pipeline, 2000-2500 words plus Python code; the scenario is developing a motor-imagery BCI for a startup, removing eye, muscle and mains artifacts before feature extraction.
- 報告結構保留：引言 300 字（10-20 系統、δ θ α β γ 頻帶、ERD、即時去偽影挑戰）、數據描述 200 字（64 通道、1000 Hz、5 分鐘、健康受試者）、管線 1200 字、實作、結果與討論 500 字。
  - The report structure is retained: introduction 300 words (10-20 system, delta theta alpha beta gamma bands, ERD, real-time artifact-removal challenge), data description 200 words (64 channels, 1000 Hz, 5 minutes, healthy subject), pipeline 1200 words, implementation, and results and discussion 500 words.
- 管線五階段保留：0.5–100 Hz 帶通與陷波、FastICA、小波 db4 五層去噪、2 秒分段、alpha 8–12 Hz ERD/ERS 特徵；修正陷波頻率為香港 50 Hz，60 Hz 只適用北美數據。
  - The five pipeline stages are retained: 0.5-100 Hz bandpass and notch, FastICA, db4 wavelet denoising over five levels, 2-second epoching, and alpha 8-12 Hz ERD/ERS features; the notch frequency is corrected to Hong Kong's 50 Hz, with 60 Hz suitable only for North American data.
- 評分保留：管線完整性 25、ICA 成分分析 20、小波去噪 20、效能評估 20、程式質素 15，總分 100。
  - The rubric is retained: pipeline completeness 25, ICA component analysis 20, wavelet denoising 20, performance evaluation 20, code quality 15, total 100.
- Deliverable 2 為自適應噪聲抵消設計文件，1000 字加 Python 模擬：由母體腹部混合訊號提取胎兒 ECG，胸部母體 ECG 作參考，自選 LMS 或 RLS 並論證，含收斂分析、穩態誤差與濾波器長度優化，以 SNR 改善評估。
  - Deliverable 2 is an adaptive noise-cancellation design document, 1000 words plus Python simulation: extracting fetal ECG from the maternal abdominal mixture with chest maternal ECG as reference, choosing and justifying LMS or RLS, including convergence analysis, steady-state error and filter-length optimisation, evaluated by SNR improvement.
- Deliverable 3 為 400–600 字研究日誌反思：哪種技術最有助專題、即時處理的計算約束如何影響演算法選擇、五個心智模型自信評分 1–10 並指出深研方向。
  - Deliverable 3 is a 400-600 word research-journal reflection: which technique most helps the capstone, how real-time computational constraints affect algorithm choice, and confidence ratings of 1-10 on the five mental models with directions for deeper study.

使用本章的方法是：先用本節核對自己是否掌握原文事實，再用雙語表建立詞彙，繼而用五個心智模型組織推理；遇到分歧時不要急於選邊，而要寫明各方在甚麼條件下成立；最後用深度問題與詳解檢驗自己能否把知識遷移到新情境。若只能背誦名詞而不能預測改變一個參數後的結果，理解仍停留在表面。

Use this chapter as follows: first check against this section whether you have mastered the original facts, then build vocabulary with the bilingual table, then organise your reasoning with the five mental models; when you meet a disagreement, do not rush to take sides but write down the conditions under which each side holds; finally, use the deep questions and solutions to test whether you can transfer the knowledge to a new situation. If you can only recite terms and cannot predict the result of changing one parameter, your understanding is still superficial.

## 二、雙語概念表（Bilingual Concept Table）
| English | 中文 | 定義與使用邊界 |
|---|---|---|
| 10-20 system | 10-20 系統 | 以頭顱比例定位 EEG 電極的國際標準 |
| frequency bands | 頻帶 | δ 0.5–4、θ 4–8、α 8–13、β 13–30、γ 30 Hz 以上 |
| ERD | 事件相關去同步 | 運動想像時感覺運動皮層 α/β 功率下降 |
| epoching | 分段 | 以事件為中心切取固定長度數據段 |
| FastICA | 快速獨立成分分析 | 以非高斯性分離眼動等偽影成分 |
| wavelet denoising | 小波去噪 | 閾值化細節係數抑制噪聲 |
| adaptive noise cancellation | 自適應噪聲抵消 | 以參考噪聲估計並減去主通道噪聲 |
| fetal ECG | 胎兒心電圖 | 腹部訊號中被母體 ECG 淹沒的弱訊號 |
| convergence | 收斂 | 自適應權重趨近最優解的過程與速度 |
| steady-state error | 穩態誤差 | 收斂後仍存在的殘餘誤差與失調 |
| filter order | 濾波器階數 | 權重數目，決定建模能力與計算量 |
| SNR improvement | 信噪比改善 | 處理前後 SNR 之差，以分貝計 |
| real-time latency | 即時延遲 | 採樣至輸出特徵的時間，BCI 須低於數百毫秒 |
| rubric | 評分準則 | 把質素拆成可評分維度的量表 |
| reflection journal | 反思日誌 | 記錄決策、證據與下一步的研究日誌 |

這張表不是詞彙背誦清單，而是一組可操作的區分。每個術語都應能回答三個問題：它量度或描述甚麼、它與相鄰概念有何不同、它在甚麼條件下失效。考試中失分往往不是因為不懂大方向，而是把相近概念混用，例如把相關性當因果、把體外結果當臨床效能、把可重現當有效。把邊界寫進定義，正是為了避免這類錯誤。

This table is not a vocabulary memorisation list but a set of operable distinctions. Every term should answer three questions: what it measures or describes, how it differs from neighbouring concepts, and under what conditions it fails. Marks are often lost in examinations not because the broad direction is unknown, but because similar concepts are conflated, for example treating correlation as causation, in-vitro results as clinical efficacy, or reproducibility as validity. Writing the boundary into the definition is precisely how such errors are avoided.

## 三、五個核心心智模型（Five Core Mental Models）

### 模型 1：管線即假設鏈

**核心直覺。** 每階段假設須逐段驗證，最終準確率不能掩蓋中段錯誤。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Each stage's assumption must be validated stage by stage; final accuracy cannot hide a mid-pipeline error. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「管線即假設鏈」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「管線即假設鏈」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 2：參考通道上限

**核心直覺。** 自適應抵消的上限由參考與噪聲的相關性決定，參考含訊號則誤刪訊號。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** The ceiling of adaptive cancellation is set by the correlation between reference and noise, and a reference containing signal deletes signal by mistake. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「參考通道上限」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「參考通道上限」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 3：收斂—失調取捨

**核心直覺。** 步長大收斂快但穩態失調大，步長小則相反。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** A large step size converges fast with large steady-state misadjustment, and a small step size does the opposite. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「收斂—失調取捨」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「收斂—失調取捨」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 4：特徵先於分類器

**核心直覺。** ERD 特徵的生理合理性比複雜分類器更決定泛化。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** The physiological plausibility of ERD features determines generalisation more than a complex classifier. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「特徵先於分類器」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「特徵先於分類器」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 5：評分準則即設計圖

**核心直覺。** 把 rubric 當規格書寫，逐項對應證據位置。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Treat the rubric as a specification and map each item to the location of its evidence. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「評分準則即設計圖」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「評分準則即設計圖」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

## 四、三個根本分歧（Three Fundamental Disagreements）

### 分歧 1：離線最佳對即時可行

**甲方最強論點。** 離線可用非因果濾波與全數據 ICA，效果最佳。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Offline processing can use non-causal filtering and whole-data ICA for the best effect. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** BCI 須因果、低延遲，離線方法可能無法部署。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** A BCI must be causal and low-latency, and offline methods may not deploy. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 報告同時給離線結果與因果版本延遲，說明落差來源。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Report offline results together with the causal version's latency and explain the gap. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 2：LMS 對 RLS（胎兒 ECG）

**甲方最強論點。** LMS 簡單穩健、計算量低，適合長時間監測。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** LMS is simple, robust and cheap, suiting long monitoring. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** RLS 收斂快，適合母體心率快速變化。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** RLS converges fast, suiting rapid maternal heart-rate change. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 以收斂曲線與穩態 SNR 實測比較後選擇，不憑偏好。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Choose after measuring convergence curves and steady-state SNR, not by preference. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 3：去偽影強度對訊號保真

**甲方最強論點。** 強力去除成分使波形乾淨、SNR 高。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Aggressive component removal gives clean waveforms and high SNR. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** 過度去除抹除腦訊號，ERD 可分性反而下降。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** Over-removal erases brain signal and ERD separability falls instead. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 以 ERD 分類與波形保真雙指標決定去除門檻。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Set the removal threshold by both ERD classification and waveform fidelity. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

## 五、十個深度理解問題（Ten Deep Understanding Questions）

### 問題 1：為何帶通下限取 0.5 Hz？

去除漂移與汗液偽影，同時保留 delta；下限太高會扭曲慢波。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

It removes drift and sweat artifacts while preserving delta; too high a lower cutoff distorts slow waves. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 2：64 通道對 ICA 有何意義？

可分離的源數上限與通道數相關，但計算與過擬合風險亦上升。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

The number of separable sources relates to channel count, but computation and overfitting risk also rise. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 3：1000 Hz 取樣對 alpha 特徵是否必要？

alpha 只需遠低取樣率，高取樣率服務肌電與工頻分析，可降採樣減計算。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Alpha needs a far lower rate; high sampling serves muscle and mains analysis, and downsampling can cut computation. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 4：ERD 為何用基線相對變化？

個體絕對功率差異大，相對變化使跨受試者可比。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Absolute power varies greatly between individuals, and relative change makes subjects comparable. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 5：胎兒 ECG 為何難提取？

母體 ECG 幅值大數倍至十倍且頻譜重疊，簡單濾波無效。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Maternal ECG is several to ten times larger with overlapping spectra, so simple filtering fails. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 6：參考電極位置如何影響抵消？

胸部參考與腹部母體成分相關性越高、胎兒成分越少，抵消越好。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

The higher the correlation between the chest reference and the abdominal maternal component, and the less fetal component it contains, the better the cancellation. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 7：濾波器太長有何代價？

收斂慢、失調大、計算量高，且可能擬合胎兒訊號本身。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Convergence slows, misadjustment and computation grow, and the filter may fit the fetal signal itself. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 8：SNR 改善如何量度才公平？

須以已知胎兒訊號的合成或標註數據計算，並報告量測窗。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

It must be computed on synthetic or annotated data with known fetal signal, with the measurement window reported. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 9：反思日誌為何要評分自信？

量化自信並與表現對照可校準自我評估，找出盲點。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Quantified confidence compared with performance calibrates self-assessment and exposes blind spots. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 10：報告字數分配反映甚麼？

管線佔比最高，顯示方法與論證重於背景鋪陳。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

The pipeline takes the largest share, showing that method and argument outweigh background exposition. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

## 六、五個 Deep Dive 專題（Five Deep Dives）

### Deep Dive 1：ERD 的生理基礎

Pfurtscheller 與 Lopes da Silva（1999）系統化 ERD/ERS，運動想像使感覺運動皮層 mu/beta 節律去同步。

Pfurtscheller and Lopes da Silva (1999) systematised ERD/ERS: motor imagery desynchronises mu/beta rhythms over sensorimotor cortex.

深入「ERD 的生理基礎」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 2：ICA 在 EEG 的經典應用

Makeig 等人（1996）以 ICA 分離 EEG 成分，眼動成分以額部地形與眨眼波形辨識。

Makeig et al. (1996) separated EEG components with ICA, identifying eye components by frontal topography and blink waveform.

深入「ICA 在 EEG 的經典應用」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 3：自適應抵消的胎兒 ECG 應用

Widrow 等人（1975）的自適應噪聲抵消框架被用於胎兒 ECG，參考品質決定上限。

The adaptive noise-cancelling framework of Widrow et al. (1975) is applied to fetal ECG, with reference quality setting the ceiling.

深入「自適應抵消的胎兒 ECG 應用」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 4：即時 BCI 的延遲預算

採樣、濾波群延遲、ICA 投影與分類各佔預算，總延遲影響使用者控制感。

Sampling, filter group delay, ICA projection and classification each consume budget, and total latency affects the user's sense of control.

深入「即時 BCI 的延遲預算」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 5：評分準則的效度

準則須對應學習目標且評分者一致性可檢驗，否則分數只是儀式。

A rubric must map to learning objectives with testable inter-rater consistency, otherwise scores are mere ritual.

深入「評分準則的效度」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

## 七、十個編號詳解（Ten Numbered Solutions）

### 詳解 1：寫引言

**解法。** 三百字內交代 10-20、頻帶、ERD 與即時挑戰，每概念一句。

**Solution.** Within 300 words cover the 10-20 system, bands, ERD and the real-time challenge, one sentence per concept.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 2：寫數據描述

**解法。** 通道、取樣率、時長、受試者與偽影種類齊全，並註明工頻 50 Hz。

**Solution.** Give channels, sampling rate, duration, subject and artifact types, noting 50 Hz mains.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 3：設計管線圖

**解法。** 五階段流程圖加每階段參數表，參數須有理由。

**Solution.** Provide a five-stage flowchart plus a parameter table per stage, with reasons for parameters.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 4：ICA 成分判定

**解法。** 地形、波形、頻譜三證據齊全才移除，記錄移除數目。

**Solution.** Remove a component only with topography, waveform and spectrum evidence together, recording how many were removed.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 5：小波參數

**解法。** db4 五層、閾值公式與噪聲估計方法寫明。

**Solution.** State db4 with five levels, the threshold formula and the noise estimation method.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 6：ERD 計算

**解法。** 任務與基線功率比轉百分比，報告通道與頻帶。

**Solution.** Convert the task-to-baseline power ratio to a percentage, reporting channels and band.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 7：LMS/RLS 選擇

**解法。** 以收斂曲線、穩態誤差與計算量三證據論證。

**Solution.** Argue from convergence curves, steady-state error and computation as three pieces of evidence.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 8：濾波器長度掃描

**解法。** 掃描階數對 SNR 的曲線，選拐點而非最大值。

**Solution.** Sweep order against SNR and choose the knee, not the maximum.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 9：效能評估

**解法。** SNR 前後、分類準確率與延遲三指標齊報。

**Solution.** Report SNR before and after, classification accuracy and latency together.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 10：寫反思

**解法。** 自信評分附證據，指出一項下週深研行動。

**Solution.** Attach evidence to confidence ratings and name one deep-study action for next week.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

## 八、關鍵方程（Key Equations）

$$\mathrm{ERD}\%=100\times\frac{P_{task}-P_{base}}{P_{base}}$$

ERD 百分比，負值為去同步。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The ERD percentage, negative for desynchronisation. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$e(n)=d(n)-\mathbf{w}^T(n)\mathbf{x}(n)$$

自適應抵消誤差，d 為主通道、x 為參考。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The adaptive-cancellation error, with d the primary channel and x the reference. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$\mathbf{w}(n+1)=\mathbf{w}(n)+2\mu e(n)\mathbf{x}(n)$$

LMS 更新，μ 控制收斂與失調。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The LMS update, with mu controlling convergence and misadjustment. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$\mathrm{SNR}_{imp}=\mathrm{SNR}_{out}-\mathrm{SNR}_{in}$$

SNR 改善量，以分貝計。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

SNR improvement in decibels. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

## 九、圖解總覽（Mermaid Diagrams）

以下五圖分別以流程、時序、狀態、類別與甘特圖呈現同一主題的不同切面。讀圖時注意箭頭方向代表的是因果、時間還是依賴關係；混淆這三者，是把相關誤讀為因果的常見來源。

The five diagrams below present different facets of the same topic as a flowchart, sequence diagram, state diagram, class diagram and Gantt chart. When reading them, note whether an arrow represents causation, time or dependency; confusing these three is a common source of misreading correlation as causation.

### 圖 1 流程圖 Flowchart
```mermaid
flowchart TD
 A[64通道 EEG] --> B[帶通與50Hz陷波]
 B --> C[FastICA]
 C --> D[小波去噪]
 D --> E[2秒分段]
 E --> F[ERD特徵]
```

### 圖 2 時序圖 Sequence Diagram
```mermaid
sequenceDiagram
 participant S as 學生
 participant R as 報告
 participant G as 評分者
 S->>R: 提交管線與程式
 R-->>G: 證據對應準則
 G-->>S: 分項回饋
```

### 圖 3 狀態圖 State Diagram
```mermaid
stateDiagram-v2
 [*] --> 草稿
 草稿 --> 實作驗證
 實作驗證 --> 修訂
 修訂 --> 提交
 提交 --> [*]
```

### 圖 4 類別圖 Class Diagram
```mermaid
classDiagram
 class Report
 class Pipeline
 class Evaluation
 Report --> Pipeline
 Report --> Evaluation
```

### 圖 5 甘特圖 Gantt Chart
```mermaid
gantt
 title Week21 交付
 dateFormat YYYY-MM-DD
 section 報告
 管線實作 :a1, 2026-12-15, 3d
 設計文件 :a2, after a1, 2d
 反思 :a3, after a2, 1d
```

## 十、作業結構與範例（Assignment Structure and Worked Example）

| 交付 | 形式 | 字數 | 核心證據 |
|---|---|---|---|
| EEG 管線報告 | 技術報告加程式 | 2000–2500 字 | SNR、ERD、延遲 |
| 自適應抵消設計 | 設計文件加模擬 | 1000 字 | 收斂曲線、穩態誤差 |
| 每週反思 | 研究日誌 | 400–600 字 | 自信評分與行動 |

範例段落（管線論證）：本管線先以 0.5–100 Hz 帶通去除漂移與高頻肌電，再以 50 Hz 陷波處理香港市電干擾；FastICA 分離的成分中，兩個呈額部地形與眨眼波形者被移除，其餘保留；db4 五層小波以通用閾值抑制殘餘瞬態噪聲。處理後 alpha 帶 ERD 在 C3、C4 通道呈現與運動想像側別一致的下降，SNR 改善與分類準確率同時報告，避免以單一指標宣稱成功。

Example paragraph (pipeline argument): this pipeline first removes drift and high-frequency muscle activity with a 0.5-100 Hz bandpass, then handles Hong Kong mains interference with a 50 Hz notch; among the FastICA components, two showing frontal topography and blink waveforms are removed and the rest retained; a five-level db4 wavelet with a universal threshold suppresses residual transient noise. After processing, alpha-band ERD at C3 and C4 falls consistently with the side of motor imagery, and SNR improvement and classification accuracy are reported together to avoid claiming success on a single indicator.

範例段落（LMS 論證）：選擇 LMS 而非 RLS 的理由是長時間腹部監測的計算預算與穩健性；模擬顯示步長適中時收斂於數百個樣本內，穩態誤差可接受，濾波器階數掃描在中等階數出現拐點，繼續加長只增加失調。

Example paragraph (LMS argument): LMS is chosen over RLS for the computation budget and robustness of long abdominal monitoring; simulation shows convergence within a few hundred samples at a moderate step size with acceptable steady-state error, and the filter-order sweep shows a knee at moderate order, beyond which lengthening only adds misadjustment.

## 十一、自我檢核清單（Self-Check）

- [ ] 能不用看筆記說出五個心智模型各自的預測與失效條件
  - I can state, without looking at my notes, the prediction and the failure conditions of each of the five mental models.
- [ ] 能為三個分歧各寫出雙方最強論點與條件式裁決
  - I can write out, for each of the three disagreements, the strongest argument on both sides and a conditional verdict.
- [ ] 能回答十個深度問題並指出證據與邊界
  - I can answer the ten deep questions and point out the evidence and the boundaries.
- [ ] 能獨立重做十個編號詳解並完成單位與量級檢查
  - I can independently redo the ten numbered solutions and complete the checks on units and orders of magnitude.
- [ ] 能解釋每條方程的符號、單位與假設
  - I can explain the symbols, units and assumptions of every equation.
- [ ] 能把本章方法遷移到一個未見過的臨床或研究情境
  - I can transfer this chapter's methods to an unseen clinical or research situation.

勾選時要誠實：能認出答案不等於能生成答案。建議隔日閉卷重做一次，把卡住的位置標記為下一次複習的起點。學習的進步往往不是多讀一遍，而是把「看懂」轉化為「能預測、能設計、能反駁」。

Be honest when ticking: recognising an answer is not the same as generating it. Redo the work closed-book the next day and mark where you got stuck as the starting point of the next review. Progress in learning is often not reading once more, but turning 'I understand when I see it' into 'I can predict, design and refute'.

## References

- Pfurtscheller, G. & Lopes da Silva, F.H. (1999). Event-related EEG/MEG synchronization and desynchronization. Clinical Neurophysiology, 110, 1842-1857.
- Makeig, S. et al. (1996). Independent component analysis of electroencephalographic data. Advances in Neural Information Processing Systems, 8.
- Widrow, B. et al. (1975). Adaptive noise cancelling: principles and applications. Proceedings of the IEEE, 63, 1692-1716.
- Hyvarinen, A. & Oja, E. (2000). Independent component analysis: algorithms and applications. Neural Networks, 13, 411-430.
- Donoho, D.L. & Johnstone, I.M. (1994). Ideal spatial adaptation by wavelet shrinkage. Biometrika, 81, 425-455.
