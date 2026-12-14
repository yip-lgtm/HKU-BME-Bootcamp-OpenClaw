# Week 20 Self-Quiz — Advanced Biomaterials (BMED4601) 自我測驗與詳解

> 六十分鐘自評：十題選擇、五題短答、兩題設計題，附修正後答案與推理
>
> A sixty-minute self-assessment: ten multiple-choice questions, five short-answer questions and two design questions, with corrected answers and reasoning.

本章以中英對照方式重寫：先保留原文的正確事實與作業結構，再補上心智模型、根本分歧、深度問題、專題深挖與編號詳解。閱讀時請把英文術語視為考試與文獻中的正式名稱，把中文解說視為理解其機制、邊界與取捨的橋樑；兩者對照使用，才能在答題、做實驗與寫報告時同時做到準確與可解釋。凡原文有明顯錯誤或過度簡化之處，本章會直接指出修正理由，而不是悄悄改掉，因為知道錯誤為何誘人，本身就是進階學習的一部分。

This chapter is rewritten bilingually: it first preserves the correct facts and assignment structure of the original, then adds mental models, fundamental disagreements, deep questions, focused deep dives and numbered solutions. Treat the English terms as the formal names used in examinations and the literature, and the Chinese exposition as a bridge to understanding mechanisms, boundaries and trade-offs; using the two together lets you be both accurate and able to explain yourself in answers, experiments and reports. Where the original contains a clear error or oversimplification, this chapter states the reason for the correction directly rather than silently changing it, because knowing why an error is tempting is itself part of advanced learning.

## 一、原文要點保留與修正（Original Points, Retained and Corrected）

- 格式保留原文：Part I 十題選擇題每題 3 分共 30 分；Part II 五題短答每題 6 分共 30 分；Part III 兩題問題解決每題 20 分共 40 分；總分 100，建議用時約 60 分鐘，先閉卷作答再核對詳解。
  - The format is retained: Part I has ten multiple-choice questions at 3 points each for 30 points; Part II has five short-answer questions at 6 points each for 30 points; Part III has two problem-solving questions at 20 points each for 40 points; the total is 100, the suggested time is about 60 minutes, and you should answer closed-book before checking the solutions.
- 修正一：Q5 原答案把 RGD 最佳間距寫成 10–20 nm；Arnold 等人（2004）顯示整合素成簇的臨界配體間距約 58–73 nm，間距小於約 70 nm 才能穩定黏附，故選項中以 50–70 nm 最接近正確。
  - Correction 1: the original answer puts the optimal RGD spacing at 10-20 nm; Arnold et al. (2004) showed the critical ligand spacing for integrin clustering is about 58-73 nm, and stable adhesion requires spacing below roughly 70 nm, so 50-70 nm is the closest option.
- 修正二：PQ1 原解以 h=0.5√MW 估得 5 kDa PEG 冠層 35 nm，量級過大；5 kDa PEG 的 Flory 半徑約 2–3 nm，刷狀層厚約 3–6 nm，80 nm 脂質體總徑約 86–92 nm，仍在 EPR 窗口內。
  - Correction 2: the original PQ1 solution estimates a 35 nm corona for 5 kDa PEG from h=0.5 times the square root of molecular weight, an order of magnitude too large; the Flory radius of 5 kDa PEG is about 2-3 nm and the brush layer about 3-6 nm, giving an 80 nm liposome a total diameter of about 86-92 nm, still inside the EPR window.
- 修正三：PQ2 原解累積釋放百分比算錯；以其方程重算第 1、7、21 天約為 24%、60%、87%。另外載藥量 8% 若指藥物佔總質量，總微球質量 62.5 μg，其中 PLGA 本身約 57.5 μg，須註明分母。
  - Correction 3: the original PQ2 cumulative release percentages were miscalculated; recomputing with its equation gives about 24%, 60% and 87% on days 1, 7 and 21. Also, if 8% drug loading means drug over total mass, total microsphere mass is 62.5 micrograms, of which PLGA itself is about 57.5 micrograms; the denominator must be stated.
- 修正四：Q7 軟水凝膠促進 M2 是常見趨勢而非定律，配體、孔徑、黏彈性與物種來源均可改寫結果；Q8 中降低心臟毒性主要來自脂質體封裝改變分布，PEG 化的直接目的是延長循環。
  - Correction 4: soft hydrogels promoting M2 is a common trend, not a law, and ligand, pore size, viscoelasticity and species source can all rewrite the result; in Q8, reduced cardiotoxicity comes mainly from liposomal encapsulation changing distribution, while the direct purpose of PEGylation is prolonging circulation.

使用本章的方法是：先用本節核對自己是否掌握原文事實，再用雙語表建立詞彙，繼而用五個心智模型組織推理；遇到分歧時不要急於選邊，而要寫明各方在甚麼條件下成立；最後用深度問題與詳解檢驗自己能否把知識遷移到新情境。若只能背誦名詞而不能預測改變一個參數後的結果，理解仍停留在表面。

Use this chapter as follows: first check against this section whether you have mastered the original facts, then build vocabulary with the bilingual table, then organise your reasoning with the five mental models; when you meet a disagreement, do not rush to take sides but write down the conditions under which each side holds; finally, use the deep questions and solutions to test whether you can transfer the knowledge to a new situation. If you can only recite terms and cannot predict the result of changing one parameter, your understanding is still superficial.

## 二、雙語概念表（Bilingual Concept Table）
| English | 中文 | 定義與使用邊界 |
|---|---|---|
| EPR effect | 高通透與滯留效應 | 50–200 nm 粒子較易在腫瘤血管外滲並滯留 |
| LCST | 低臨界溶解溫度 | PNIPAAm 約 32°C，升溫塌縮 |
| steric repulsion | 空間位阻排斥 | 水合 PEG 鏈壓縮熵損失阻止蛋白接近 |
| hydrolysis | 水解 | 酯鍵被水斷裂，PLGA 降解主機制 |
| integrin clustering | 整合素成簇 | 配體間距小於約 70 nm 時黏著斑得以組裝 |
| SLA surface | 噴砂酸蝕表面 | 微納粗糙度促進鈦植入物骨整合 |
| macrophage polarization | 巨噬細胞極化 | M1 偏炎症、M2 偏修復，實為連續譜 |
| stealth liposome | 隱形脂質體 | PEG 化延長循環，如 Doxil |
| shear-thinning | 剪切變稀 | 擠出打印水凝膠所需流變性質 |
| bioresorbable stent | 可吸收支架 | 鎂支架降解後由血管組織接管 |
| stress shielding | 應力遮蔽 | 硬植入物使鄰近骨受力不足而吸收 |
| burst release | 突釋 | 初期表面藥物快速釋放 |
| sustained release | 緩釋 | 擴散與降解共同控制的長期釋放 |
| focal adhesion kinase | 黏著斑激酶 | 整合素下游訊號樞紐 FAK |
| corona thickness | 冠層厚度 | PEG 層徑向厚度，決定總粒徑 |

這張表不是詞彙背誦清單，而是一組可操作的區分。每個術語都應能回答三個問題：它量度或描述甚麼、它與相鄰概念有何不同、它在甚麼條件下失效。考試中失分往往不是因為不懂大方向，而是把相近概念混用，例如把相關性當因果、把體外結果當臨床效能、把可重現當有效。把邊界寫進定義，正是為了避免這類錯誤。

This table is not a vocabulary memorisation list but a set of operable distinctions. Every term should answer three questions: what it measures or describes, how it differs from neighbouring concepts, and under what conditions it fails. Marks are often lost in examinations not because the broad direction is unknown, but because similar concepts are conflated, for example treating correlation as causation, in-vitro results as clinical efficacy, or reproducibility as validity. Writing the boundary into the definition is precisely how such errors are avoided.

## 三、五個核心心智模型（Five Core Mental Models）

### 模型 1：尺寸窗口模型

**核心直覺。** 腎清除、肝脾捕獲、外滲與擴散四道約束交集出 50–200 nm 窗口。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Renal clearance, liver-spleen capture, extravasation and diffusion intersect to form the 50-200 nm window. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「尺寸窗口模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「尺寸窗口模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 2：表面身份模型

**核心直覺。** 蛋白冠而非裸表面決定免疫識別與細胞攝取，PEG 以空間位阻改寫身份。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** The protein corona, not the bare surface, determines immune recognition and cellular uptake, and PEG rewrites that identity through steric repulsion. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「表面身份模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「表面身份模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 3：親水—降解模型

**核心直覺。** 共聚物親水性與結晶度決定吸水與水解速率，PLGA 50:50 通常最快。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Copolymer hydrophilicity and crystallinity determine water uptake and hydrolysis rate, and PLGA 50:50 is usually fastest. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「親水—降解模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「親水—降解模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 4：配體幾何模型

**核心直覺。** 黏附不只看配體總量，更看間距能否讓整合素成簇並組裝黏著斑。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Adhesion depends not only on total ligand amount but on whether spacing lets integrins cluster and assemble focal adhesions. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「配體幾何模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「配體幾何模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 5：力學—免疫耦合模型

**核心直覺。** 模量與黏彈性經力學傳導改變巨噬細胞表型與組織重塑走向。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Modulus and viscoelasticity change macrophage phenotype and the direction of tissue remodelling through mechanotransduction. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「力學—免疫耦合模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「力學—免疫耦合模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

## 四、三個根本分歧（Three Fundamental Disagreements）

### 分歧 1：被動靶向對主動靶向

**甲方最強論點。** EPR 加長循環已有 Doxil 臨床證明，簡單可製造。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** EPR plus long circulation is already proven clinically by Doxil and is simple to manufacture. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** 人體 EPR 異質，配體可提升內化與選擇性。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** Human EPR is heterogeneous, and ligands can improve internalisation and selectivity. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 先確保到達，再談攝取；到達不足時改局部遞送。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Ensure arrival first, then discuss uptake; if arrival is insufficient, switch to local delivery. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 2：PEG 延長循環對 PEG 阻礙攝取

**甲方最強論點。** 長循環提高腫瘤暴露時間與累積。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Long circulation raises tumour exposure time and accumulation. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** PEG 遮蔽配體、阻礙內體逃逸並可引發抗 PEG 抗體。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** PEG masks ligands, blocks endosomal escape and can induce anti-PEG antibodies. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 用可脫落 PEG 或調節接枝密度，在血液中隱形、到腫瘤後卸甲。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Use sheddable PEG or tune grafting density: stealthy in blood, unmasked at the tumour. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 3：快速降解對力學維持

**甲方最強論點。** 快降解減少長期異物與二次手術。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Fast degradation reduces long-term foreign body and second surgery. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** 降解快於組織再生會塌陷並釋放酸性產物。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** Degrading faster than tissue regeneration causes collapse and releases acidic products. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 以組織再生速率為錨，選共聚比例與分子量使兩曲線匹配。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Anchor on the tissue regeneration rate and choose copolymer ratio and molecular weight so the two curves match. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

## 五、十個深度理解問題（Ten Deep Understanding Questions）

### 問題 1：為何小於 10 nm 的粒子腫瘤累積差？

易經腎小球濾過且回流快，循環暴露不足。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Particles below about 10 nm are readily filtered by the glomerulus and wash back quickly, so circulatory exposure is insufficient. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 2：PNIPAAm 的 LCST 為何適合細胞片技術？

32°C 低於體溫，培養時細胞黏附、降溫至室溫時表面親水化使細胞片完整脫離，Okano 團隊以此建立細胞片工程。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

An LCST of 32 degrees Celsius is below body temperature: cells adhere during culture, and cooling to room temperature makes the surface hydrophilic so the cell sheet detaches intact, the basis of cell-sheet engineering from Okano's group. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 3：PEG 的隱形機制為何不是靜電排斥？

PEG 近中性，靠水合鏈被壓縮的熵損失產生空間位阻。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

PEG is near-neutral and works through the entropy loss of compressing hydrated chains, producing steric repulsion. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 4：PLGA 降解為何會自催化？

內部酸性寡聚物排出慢，局部 pH 下降加速酯鍵水解，形成自催化。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Acidic oligomers escape slowly from the interior, local pH falls and ester hydrolysis accelerates, forming autocatalysis. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 5：RGD 間距與密度如何區分？

密度是單位面積配體數，間距是相鄰配體距離；相同密度可因排列不同而間距分布不同。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Density is ligands per unit area and spacing is the distance between neighbouring ligands; the same density can have different spacing distributions depending on arrangement. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 6：SLA 表面為何優於拋光鈦？

微納粗糙增加骨接觸與機械互鎖，潤濕性改變蛋白吸附。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Micro-nano roughness increases bone contact and mechanical interlocking, and wettability changes protein adsorption. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 7：M1/M2 二分法有何局限？

真實表型是連續譜且隨時間演化，單一標記不足以定義功能。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Real phenotypes form a continuum that evolves over time, and a single marker cannot define function. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 8：Doxil 降低心毒性的主因是甚麼？

脂質體封裝改變藥物分布、減少心肌游離藥暴露；PEG 延長循環是其前提。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Liposomal encapsulation changes drug distribution and reduces free-drug exposure of the myocardium; PEG-prolonged circulation is its precondition. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 9：剪切變稀為何保護打印中的細胞？

高剪切下黏度下降，所需擠出壓力與細胞所受應力降低。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

At high shear, viscosity falls, so the required extrusion pressure and the stress borne by cells both decrease. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 10：鎂支架設計的關鍵速率問題是甚麼？

降解須慢於血管重塑與內皮化，否則力學支撐喪失與氫氣積聚。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Degradation must be slower than vascular remodelling and endothelialisation, otherwise mechanical support is lost and hydrogen accumulates. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

## 六、五個 Deep Dive 專題（Five Deep Dives）

### Deep Dive 1：EPR 的人體證據

影像與活檢研究顯示人類腫瘤納米粒子累積高度異質，Wilhelm 等人（2016）估計中位遞送效率約 0.7% 注射劑量。

Imaging and biopsy studies show nanoparticle accumulation in human tumours is highly heterogeneous, and Wilhelm et al. (2016) estimated a median delivery efficiency of about 0.7% of the injected dose.

深入「EPR 的人體證據」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 2：PEG 困境與抗 PEG 抗體

重複給藥可引發加速血液清除，設計上以可降解或可脫落親水層替代。

Repeated dosing can trigger accelerated blood clearance, and designs replace PEG with degradable or sheddable hydrophilic layers.

深入「PEG 困境與抗 PEG 抗體」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 3：PLGA 自催化與酸性微環境

大尺寸植入物內部 pH 可顯著下降，影響蛋白藥物穩定性，緩衝鹽與孔隙設計可緩解。

Internal pH in large implants can fall markedly and affect protein-drug stability; buffering salts and pore design can mitigate this.

深入「PLGA 自催化與酸性微環境」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 4：整合素成簇的奈米圖案證據

Arnold 等人（2004）以金奈米點陣列證明約 73 nm 以上間距黏附與鋪展受損。

Arnold et al. (2004) used gold nanopattern arrays to show that adhesion and spreading are impaired above roughly 73 nm spacing.

深入「整合素成簇的奈米圖案證據」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 5：力學免疫學

基質硬度、黏彈性與形貌共同調節巨噬細胞，Engler 等人（2006）的力學指令概念延伸至免疫細胞。

Matrix stiffness, viscoelasticity and topography jointly regulate macrophages, extending the mechanical-instruction concept of Engler et al. (2006) to immune cells.

深入「力學免疫學」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

## 七、十個編號詳解（Ten Numbered Solutions）

### 詳解 1：Q1 EPR 尺寸

**解法。** 答案 B，50–200 nm。

**Solution.** Answer B, 50-200 nm.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 2：Q2 PNIPAAm LCST

**解法。** 答案 C，約 32°C。

**Solution.** Answer C, about 32 degrees Celsius.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 3：Q3 PEG 隱形機制

**解法。** 答案 C，空間位阻阻止蛋白吸附。

**Solution.** Answer C, steric repulsion preventing protein adsorption.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 4：Q4 PLGA 50:50 快降解

**解法。** 答案 A，乙交酯較親水、吸水快且結晶度低。

**Solution.** Answer A: glycolide is more hydrophilic, absorbs water faster and has lower crystallinity.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 5：Q5 RGD 間距（修正）

**解法。** 答案 C，50–70 nm；臨界值約 70 nm，原文 B 不正確。

**Solution.** Corrected answer C, 50-70 nm; the critical value is about 70 nm and the original B is incorrect.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 6：Q6 鈦牙植體表面

**解法。** 答案 B，噴砂加酸蝕 SLA。

**Solution.** Answer B, sandblasting plus acid etching (SLA).

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 7：Q7 軟水凝膠與巨噬細胞

**解法。** 答案 B 偏 M2，但須註明情境依賴。

**Solution.** Answer B, leaning M2, with context dependence stated.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 8：Q8 Doxil PEG 化目的

**解法。** 答案 C，延長循環半衰期。

**Solution.** Answer C, prolonging circulation half-life.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 9：Q9 打印流變

**解法。** 答案 B，剪切變稀。

**Solution.** Answer B, shear-thinning.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 10：Q10 鎂支架

**解法。** 答案 B，鎂離子為必需元素且支持內皮修復、支架可降解。

**Solution.** Answer B: magnesium ions are essential, support endothelial repair, and the stent is degradable.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

## 八、關鍵方程（Key Equations）

$$R_F\approx aN^{3/5}$$

PEG Flory 半徑，5 kDa 約 2–3 nm。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The Flory radius of PEG, about 2-3 nm for 5 kDa. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$M(t)/M_\infty=0.30(1-e^{-1.0t})+0.70(1-e^{-0.08t})$$

雙相釋放方程，t 以天計。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The biphasic release equation, with t in days. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$M_w(t)=M_{w0}e^{-kt}$$

PLGA 分子量衰減近似。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The approximate decay of PLGA molecular weight. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$E_{bone}\approx18\ \mathrm{GPa}\ll E_{Ti}\approx110\ \mathrm{GPa}$$

骨與鈦模量失配導致應力遮蔽。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The modulus mismatch between bone and titanium causing stress shielding. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

## 九、圖解總覽（Mermaid Diagrams）

以下五圖分別以流程、時序、狀態、類別與甘特圖呈現同一主題的不同切面。讀圖時注意箭頭方向代表的是因果、時間還是依賴關係；混淆這三者，是把相關誤讀為因果的常見來源。

The five diagrams below present different facets of the same topic as a flowchart, sequence diagram, state diagram, class diagram and Gantt chart. When reading them, note whether an arrow represents causation, time or dependency; confusing these three is a common source of misreading correlation as causation.

### 圖 1 流程圖 Flowchart
```mermaid
flowchart TD
 A[注射納米粒子] --> B{尺寸窗口?}
 B -->|50-200 nm| C[長循環]
 C --> D[腫瘤外滲]
 B -->|否| E[腎清除或肝脾捕獲]
```

### 圖 2 時序圖 Sequence Diagram
```mermaid
sequenceDiagram
 participant S as 學生
 participant Q as 試題
 participant K as 詳解
 S->>Q: 閉卷作答
 S->>K: 核對
 K-->>S: 標記概念錯誤
```

### 圖 3 狀態圖 State Diagram
```mermaid
stateDiagram-v2
 [*] --> 蛋白吸附
 蛋白吸附 --> 巨噬細胞識別
 巨噬細胞識別 --> 清除
 巨噬細胞識別 --> 滯留修復
```

### 圖 4 類別圖 Class Diagram
```mermaid
classDiagram
 class Nanoparticle
 class PEGCorona
 class DrugCore
 Nanoparticle --> PEGCorona
 Nanoparticle --> DrugCore
```

### 圖 5 甘特圖 Gantt Chart
```mermaid
gantt
 title 六十分鐘測驗
 dateFormat HH:mm
 axisFormat %H:%M
 section 作答
 選擇題 :a1, 00:00, 20m
 短答 :a2, after a1, 20m
 設計題 :a3, after a2, 20m
```

## 十、原題保留與完整詳解（Original Questions and Full Solutions）

### Part I 選擇題原題

Q1 EPR 效應最佳納米粒子尺寸：(A) 5–20 nm (B) 50–200 nm (C) 500–1000 nm (D) 大於 1 μm (E) 任何尺寸。答案 B。

Q1. Optimal nanoparticle size for the EPR effect: (A) 5-20 nm (B) 50-200 nm (C) 500-1000 nm (D) above 1 micrometre (E) any size. Answer B.

Q2 PNIPAAm 的 LCST 約為：(A) 4°C (B) 25°C (C) 32°C (D) 50°C (E) 70°C。答案 C。

Q2. The LCST of PNIPAAm is about: (A) 4 (B) 25 (C) 32 (D) 50 (E) 70 degrees Celsius. Answer C.

Q3 PEG 化提供隱形性主要靠：(A) 靜電排斥 (B) 共價結合抗體 (C) 空間位阻阻止蛋白吸附 (D) 主動靶向免疫細胞 (E) 補體激活。答案 C。

Q3. PEGylation provides stealth mainly through: (A) electrostatic repulsion (B) covalent antibody binding (C) steric repulsion preventing protein adsorption (D) active immune-cell targeting (E) complement activation. Answer C.

Q4 PLGA 50:50 比 85:15 降解快因為：(A) 乙交酯較親水吸水多 (B) 乳酸較疏水降解快 (C) 85:15 玻璃轉化溫度高 (D) 85:15 更結晶 (E) 50:50 分子量低。答案 A，D 亦有部分道理但主因是親水與結晶度共同作用，考試取 A。

Q4. PLGA 50:50 degrades faster than 85:15 because: (A) glycolide is more hydrophilic and absorbs more water (B) lactic acid is more hydrophobic and degrades faster (C) 85:15 has a higher glass transition temperature (D) 85:15 is more crystalline (E) 50:50 has lower molecular weight. Answer A; D has partial truth, but the main cause is hydrophilicity and crystallinity acting together, and the examination answer is A.

Q5 強細胞黏附的 RGD 最佳間距：(A) 小於 5 nm (B) 10–20 nm (C) 50–70 nm (D) 大於 100 nm (E) 任何間距。修正答案 C。

Q5. Optimal RGD spacing for strong cell adhesion: (A) below 5 nm (B) 10-20 nm (C) 50-70 nm (D) above 100 nm (E) any spacing. Corrected answer C.

Q6 鈦牙植體促骨整合的標準表面：(A) 鏡面拋光 (B) 噴砂加酸蝕 SLA (C) 鍍金 (D) PTFE 塗層 (E) 類鑽碳。答案 B。

Q6. The standard titanium dental-implant surface promoting osseointegration: (A) mirror polish (B) sandblasted plus acid-etched SLA (C) gold plating (D) PTFE coating (E) diamond-like carbon. Answer B.

Q7 軟水凝膠（E 小於 1 kPa）傾向促進：(A) M1 (B) M2 (C) M0 (D) 異物巨細胞 (E) 無效應。答案 B，情境依賴。

Q7. Soft hydrogels (E below 1 kPa) tend to promote: (A) M1 (B) M2 (C) M0 (D) foreign-body giant cells (E) no effect. Answer B, context-dependent.

Q8 Doxil PEG 化主要為：(A) 增載藥 (B) 減心毒性 (C) 延長循環半衰期 (D) 靶向肝 (E) 熱激活。答案 C；減心毒性是脂質體分布改變的結果。

Q8. Doxil is PEGylated mainly to: (A) increase loading (B) reduce cardiotoxicity (C) prolong circulation half-life (D) target the liver (E) allow thermal activation. Answer C; reduced cardiotoxicity results from altered liposomal distribution.

Q9 擠出打印水凝膠理想流變：(A) 剪切增稠 (B) 剪切變稀 (C) 牛頓流體 (D) 彈性固體 (E) 賓漢塑性。答案 B。

Q9. Ideal rheology for extrusion-printed hydrogels: (A) shear-thickening (B) shear-thinning (C) Newtonian (D) elastic solid (E) Bingham plastic. Answer B.

Q10 可降解鎂血管支架吸引力：(A) 永久不降解 (B) 鎂離子必需且促內皮修復 (C) 比不鏽鋼硬 (D) 比鎳鈦便宜 (E) 永不炎症。答案 B。

Q10. The attraction of degradable magnesium vascular stents: (A) permanent and never degrading (B) magnesium ions are essential and promote endothelial repair (C) stiffer than stainless steel (D) cheaper than nitinol (E) never inflammatory. Answer B.

### Part II 短答詳解

SQ1 可生物降解指經水解或酵素斷鏈；可生物吸收指降解產物被吸收代謝。PLGA 為前者典型，鎂合金為後者；兩詞不可互換，Williams（2009）對定義演變有專文討論。

SQ1. Biodegradable means chain cleavage by hydrolysis or enzymes; bioresorbable means degradation products are absorbed and metabolised. PLGA typifies the former and magnesium alloy the latter; the terms are not interchangeable, and Williams (2009) discusses the evolution of the definitions.

SQ2 異物反應時間軸：數秒蛋白吸附，數小時至數天中性粒細胞與單核細胞浸潤，數天至數週巨噬細胞與異物巨細胞，數週肉芽組織，數月纖維囊。主導細胞依次為中性粒細胞、巨噬細胞、成纖維與肌成纖維細胞。

SQ2. Foreign-body timeline: protein adsorption within seconds, neutrophil and monocyte infiltration over hours to days, macrophages and foreign-body giant cells over days to weeks, granulation tissue over weeks, and a fibrous capsule over months. The dominant cells are in turn neutrophils, macrophages, and fibroblasts with myofibroblasts.

SQ3 pH 響應選聚 β-胺基酯等含可質子化胺基的高分子：pH 7.4 時去質子化而疏水收縮，腫瘤 pH 約 6.5 或內體 pH 5–6 時質子化、親水膨脹並釋藥。須報告 pKa 與兩 pH 下釋放比，否則只是宣稱響應。

SQ3. For pH response choose a polymer with protonatable amines such as poly(beta-amino ester): at pH 7.4 it is deprotonated, hydrophobic and contracted; at tumour pH around 6.5 or endosomal pH 5-6 it protonates, becomes hydrophilic, swells and releases drug. Report the pKa and the release ratio at the two pH values, otherwise responsiveness is mere assertion.

SQ4 皮質骨模量約 10–20 GPa，Ti-6Al-4V 約 110 GPa，PLGA 約 1–3 GPa。鈦過硬造成應力遮蔽與骨吸收；對策包括多孔結構降低有效模量、β 型鈦合金與梯度塗層。

SQ4. Cortical bone modulus is about 10-20 GPa, Ti-6Al-4V about 110 GPa and PLGA about 1-3 GPa. Overly stiff titanium causes stress shielding and bone resorption; countermeasures include porous structures lowering effective modulus, beta-type titanium alloys and graded coatings.

SQ5 RGD 結合 α5β1、αvβ3 等整合素，經黏著斑激酶 FAK、Src 與樁蛋白訊號重組肌動蛋白骨架，促鋪展與存活訊號；αIIbβ3 主要在血小板，答題時應區分組織情境。

SQ5. RGD binds integrins such as alpha5beta1 and alphavbeta3, reorganising the actin cytoskeleton through focal adhesion kinase (FAK), Src and paxillin signalling and promoting spreading and survival signals; alphaIIbbeta3 is mainly on platelets, and the tissue context should be distinguished in an answer.

### Part III 設計題詳解

PQ1 修正解：(a) 5 kDa PEG 冠層約 3–6 nm；(b) 80 nm 核心總徑約 86–92 nm；(c) PEG 化脂質體循環可達數十小時量級，遠超 6 小時門檻，但實際值取決於接枝密度、脂質組成與抗 PEG 抗體，不應以原文經驗式偽造精確值；(d) 20 kDa 冠層更厚、循環或更長，但總徑增大、攝取與釋藥受阻；(e) 加葉酸、RGD 或抗體配體、pH 可脫落 PEG、聚焦超聲或磁靶向，並以腫瘤累積百分比而非僅半衰期驗證。

PQ1 corrected solution: (a) the 5 kDa PEG corona is about 3-6 nm; (b) an 80 nm core gives a total diameter of about 86-92 nm; (c) PEGylated liposome circulation can reach the order of tens of hours, far above the 6-hour threshold, but the actual value depends on grafting density, lipid composition and anti-PEG antibodies and must not be fabricated from the original empirical formula; (d) 20 kDa gives a thicker corona and possibly longer circulation, but a larger total diameter and hindered uptake and release; (e) add folate, RGD or antibody ligands, pH-sheddable PEG, focused ultrasound or magnetic targeting, and validate by percentage tumour accumulation rather than half-life alone.

PQ2 修正解：(a) 載藥量 8% 計總微球 62.5 μg，PLGA 本身約 57.5 μg；(b) PLGA 50:50 分子量衰減以週計，質量損失通常在數週後加速，確切半衰期須由分子量、端基與尺寸實測，不可套用單一 k 值當定律；(c) 雙相方程見方程節；(d) 第 1、7、21 天累積約 24%、60%、87%，注意第 21 天未達 100% 是漸近模型的必然結果；(e) 以 ELISA 或 HPLC 量 BMP-2、鹼性磷酸酶生物活性試驗驗功能，並做質量平衡。

PQ2 corrected solution: (a) at 8% loading, total microsphere mass is 62.5 micrograms and PLGA itself about 57.5 micrograms; (b) PLGA 50:50 molecular weight decays over weeks and mass loss usually accelerates after several weeks, and the exact half-life must be measured for the given molecular weight, end groups and size rather than treating a single k as a law; (c) the biphasic equation is in the equations section; (d) cumulative release on days 1, 7 and 21 is about 24%, 60% and 87%, noting that not reaching 100% by day 21 is a necessary consequence of an asymptotic model; (e) quantify BMP-2 by ELISA or HPLC, verify function with an alkaline phosphatase bioactivity assay, and perform a mass balance.

### 自評等級

85–100 優秀可進研究；70–84 良好，複習低分主題；55–69 合格邊緣，重做設計題；低於 55 需系統重讀教材章節。

85-100 is excellent and ready for research; 70-84 is good, review the low-scoring topics; 55-69 is a borderline pass, redo the design questions; below 55 requires systematic rereading of the textbook chapters.

## 十一、自我檢核清單（Self-Check）

- [ ] 能不用看筆記說出五個心智模型各自的預測與失效條件
  - I can state, without looking at my notes, the predictions and failure conditions of each of the five mental models.
- [ ] 能為三個分歧各寫出雙方最強論點與條件式裁決
  - I can write, for each of the three disagreements, the strongest arguments of both sides and a conditional verdict.
- [ ] 能回答十個深度問題並指出證據與邊界
  - I can answer the ten deep questions and point out the evidence and the boundaries.
- [ ] 能獨立重做十個編號詳解並完成單位與量級檢查
  - I can independently redo the ten numbered solutions and complete the unit and order-of-magnitude checks.
- [ ] 能解釋每條方程的符號、單位與假設
  - I can explain the symbols, units and assumptions of every equation.
- [ ] 能把本章方法遷移到一個未見過的臨床或研究情境
  - I can transfer the methods of this chapter to an unseen clinical or research situation.

勾選時要誠實：能認出答案不等於能生成答案。建議隔日閉卷重做一次，把卡住的位置標記為下一次複習的起點。學習的進步往往不是多讀一遍，而是把「看懂」轉化為「能預測、能設計、能反駁」。

Be honest when ticking: recognising an answer is not the same as generating it. Redo the work closed-book the next day and mark where you got stuck as the starting point of the next review. Progress in learning is often not reading once more, but turning 'I understand when I see it' into 'I can predict, design and refute'.

## References

- Ratner, B.D. et al. (2013). Biomaterials Science, 3rd ed. Elsevier.
- Arnold, M. et al. (2004). Activation of integrin function by nanopatterned adhesive interfaces. ChemPhysChem, 5, 383–388.
- Wilhelm, S. et al. (2016). Analysis of nanoparticle delivery to tumours. Nature Reviews Materials, 1, 16014.
- Engler, A.J. et al. (2006). Matrix elasticity directs stem cell lineage specification. Cell, 126, 677–689.
- Williams, D.F. (2009). On the nature of biomaterials. Biomaterials, 30, 5897–5909.
- Lutolf, M.P. & Hubbell, J.A. (2005). Synthetic biomaterials as instructive extracellular microenvironments. Nature Biotechnology, 23, 47–55.
