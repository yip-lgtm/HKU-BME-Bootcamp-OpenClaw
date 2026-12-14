# Week 3 Deliverables — Bioenergetics, Enzymes & Metabolism

> **週次 Week**: Week 3（BMED2301）　|　**檔案用途 File purpose**: 作業交付 Deliverables：代謝計算題組、評分標準與自檢清單　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)
> Week: Week 3 (BMED2301) | File purpose: Deliverables: a metabolic calculations problem set, marking rubric and self-check checklist | Language: Bilingual (Traditional Chinese + English)

## 本週定位與學習目標 Overview and Learning Objectives

本週交付物是一份代謝計算題組（Metabolic Calculations Problem Set），期限為第 3 週結束。四題共 100 分：ATP 產量計算 25 分、β-氧化 20 分、抑制劑分析 25 分、代謝整合與 AMPK 30 分。這份文件把題目、所需理論、完整詳解與評分標準放在一起，讓你交卷前能逐項核對：每個數字都要有來源（P/O 比值、穿梭系統、活化成本），每個機制都要能說出「在哪個複合體、阻斷什麼、後果是什麼」。

This week's deliverable is a Metabolic Calculations Problem Set, due at the end of Week 3. The four questions total 100 marks: ATP yield calculation 25 marks, beta-oxidation 20 marks, inhibitor analysis 25 marks, and metabolic integration and AMPK 30 marks. This document puts the questions, the required theory, full worked solutions and the marking rubric together so that before you submit you can check item by item: every number must have a source (P/O ratio, shuttle system, activation cost), and for every mechanism you must be able to say 'at which complex, what is blocked, and what is the consequence'.

Bioenergetics is accounting with chemistry: electrons from glucose or palmitate fall down a redox ladder, the energy is stored as a proton gradient, and ATP synthase cashes that gradient out. If you can balance the books for one glucose and one palmitate, and explain why cyanide bankrupts the cell within minutes, you own this week.

完成本份教材後，你應該能夠：

After completing this material, you should be able to:

1. 逐步計算 1 分子葡萄糖完全氧化的 ATP 產量，並說明 30 與 32 兩個答案的差異來源
   Calculate step by step the ATP yield from complete oxidation of 1 molecule of glucose, and explain the source of the difference between the two answers, 30 and 32.
2. 計算棕櫚酸（C16:0）β-氧化的淨 ATP，並做每碳比較
   Calculate the net ATP from beta-oxidation of palmitate (C16:0), and make a per-carbon comparison.
3. 解釋氰化物抑制電子傳遞鏈哪個複合體、為何迅速致命
   Explain which complex of the electron transport chain cyanide inhibits, and why it is rapidly lethal.
4. 說明 AMPK 如何感測能量狀態並維持能量恆定
   Explain how AMPK senses energy status and maintains energy homeostasis.
5. 區分標準自由能與細胞內實際自由能，估算 ATP 水解的可用功
   Distinguish standard free energy from the actual free energy inside the cell, and estimate the usable work from ATP hydrolysis.

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

Suggested reading order: first read the mental models to build intuition, then do the deep questions, and only finally compare with the worked solutions; skipping the derivations and memorising answers directly will fail when the examination changes the numbers.

## 術語對照表 Bilingual Glossary

| 中文術語 | English term | 一句定義 One-line definition |
|---|---|---|
| 生物能量學 | bioenergetics | 研究生物系統能量轉換的學科 |
| 氧化磷酸化 | oxidative phosphorylation | 電子傳遞驅動 ATP 合成 |
| 化學滲透 | chemiosmosis | 質子梯度耦合 ATP 合成 |
| 電子傳遞鏈 | electron transport chain | 粒線體內膜的氧化還原複合體序列 |
| P/O 比值 | P/O ratio | 每消耗一對電子所產生的 ATP 數 |
| β-氧化 | beta-oxidation | 脂肪酸逐段切下乙醯輔酶 A 的途徑 |
| 糖解作用 | glycolysis | 葡萄糖在細胞質裂解為丙酮酸 |
| 檸檬酸循環 | citric acid cycle | 乙醯輔酶 A 氧化為 CO2 的循環 |
| 質子動力勢 | proton-motive force | 跨膜電化學梯度的總和 |
| 解偶聯 | uncoupling | 質子回流不經 ATP 合成酶 |
| 能量荷 | energy charge | ATP、ADP、AMP 的相對豐度指標 |
| 抑制劑 | inhibitor | 阻斷特定酶或複合體的分子 |

## 5 個核心心智模型 Five Core Mental Models

心智模型不是口號，而是專家用來預測與除錯的壓縮版理論：每個模型都標明提出者與年份、運作機制、
在生物醫學工程的應用，以及可核查的具體數字。數字是模型的「指紋」，記住數量級比記住小數位重要。

Mental models are not slogans but compressed theories that experts use to predict and debug: each model states its proposer and year, its mechanism, its application in biomedical engineering, and verifiable concrete numbers. Numbers are a model's 'fingerprint'; remembering the order of magnitude matters more than remembering decimal places.

### 心智模型 1：化學滲透耦合 Chemiosmotic coupling

- **學者與年份 Scholar and year**：Mitchell 1961 提出化學滲透假說，1978 年獲諾貝爾化學獎
  Scholar and year: Mitchell proposed the chemiosmotic hypothesis in 1961 and received the Nobel Prize in Chemistry in 1978.
- **機制 Mechanism**：電子傳遞鏈把質子泵到膜間隙形成質子動力勢，質子經 ATP 合成酶回流時驅動 ADP 磷酸化；能量先存成梯度、再兌現為 ATP
  Mechanism: the electron transport chain pumps protons into the intermembrane space to form the proton-motive force, and as protons flow back through ATP synthase they drive ADP phosphorylation; energy is first stored as a gradient and then cashed out as ATP.
- **BME 應用 Application**：設計粒線體靶向藥物、解偶聯劑與人工光合膜；評估藥物粒線體毒性
  BME application: designing mitochondria-targeted drugs, uncouplers and artificial photosynthetic membranes; assessing drug mitochondrial toxicity.
- **具體數字 Key numbers**：質子動力勢約 200 mV；每合成 1 ATP 約需 3–4 個質子經合成酶加磷酸轉運
  Key numbers: the proton-motive force is about 200 mV; synthesising 1 ATP requires about 3-4 protons through the synthase plus phosphate transport.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it (chemiosmotic coupling): when facing a new problem, first ask 'what direction and what order of magnitude does this model predict', then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：膜漏質子或解偶聯蛋白活化時梯度被浪費，P/O 比值下降，模型高估產量
  Where it fails: when the membrane leaks protons or uncoupling proteins are activated, the gradient is wasted, the P/O ratio falls, and the model overestimates yield.
- **證據鏈 Evidence chain**：支持「化學滲透耦合 Chemiosmotic coupling」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（質子動力勢約 200 mV；每合成 1 ATP 約需 3–4 個質子經合成酶加磷酸轉運），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: the evidence supporting 'chemiosmotic coupling' is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (proton-motive force about 200 mV; about 3-4 protons through the synthase plus phosphate transport per ATP synthesised), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。設計粒線體靶向藥物、解偶聯劑與人工光合膜；評估藥物粒線體毒性 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: when turning a model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write 'improve efficiency'; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as designing mitochondria-targeted drugs, uncouplers and artificial photosynthetic membranes, and assessing drug mitochondrial toxicity, work precisely because they turn a mechanism into a measurable specification.

### 心智模型 2：氧化還原階梯 Redox ladder

- **學者與年份 Scholar and year**：Chance 1955 以光譜法追蹤呼吸鏈載體的氧化還原狀態
  Scholar and year: Chance used spectroscopy in 1955 to track the redox states of respiratory-chain carriers.
- **機制 Mechanism**：電子由 NADH（E°′ 約 −320 mV）逐級落向 O2（約 +820 mV），總落差約 1.14 V，分段釋放避免一次燒掉
  Mechanism: electrons fall stepwise from NADH (E°' about -320 mV) to O2 (about +820 mV), a total drop of about 1.14 V, released in stages to avoid burning it all at once.
- **BME 應用 Application**：氧感測器與呼吸測量儀的校準原理；缺氧組織工程支架的氧供應估算
  BME application: the calibration principle of oxygen sensors and respirometers; estimating oxygen supply for hypoxic tissue-engineering scaffolds.
- **具體數字 Key numbers**：每對電子落差 1.14 V 對應 ΔG 約 −220 kJ/mol，足以合成約 2.5 ATP
  Key numbers: a drop of 1.14 V per pair of electrons corresponds to a ΔG of about -220 kJ/mol, enough to synthesise about 2.5 ATP.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it (redox ladder): when facing a new problem, first ask 'what direction and what order of magnitude does this model predict', then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：載體電位隨底物濃度與 pH 移動，標準電位只給方向不給精確速率
  Where it fails: carrier potentials shift with substrate concentration and pH, so standard potentials give direction, not exact rates.
- **證據鏈 Evidence chain**：支持「氧化還原階梯 Redox ladder」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（每對電子落差 1.14 V 對應 ΔG 約 −220 kJ/mol，足以合成約 2.5 ATP），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: the evidence supporting 'the redox ladder' is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (a drop of 1.14 V per pair of electrons corresponds to a ΔG of about -220 kJ/mol, enough to synthesise about 2.5 ATP), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。氧感測器與呼吸測量儀的校準原理；缺氧組織工程支架的氧供應估算 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: when turning a model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write 'improve efficiency'; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as the calibration principle of oxygen sensors and respirometers and estimating oxygen supply for hypoxic tissue-engineering scaffolds work precisely because they turn a mechanism into a measurable specification.

### 心智模型 3：檸檬酸循環是代謝十字路口 TCA hub

- **學者與年份 Scholar and year**：Krebs 1937 發表檸檬酸循環，1953 年獲諾貝爾獎
  Scholar and year: Krebs published the citric acid cycle in 1937 and received the Nobel Prize in 1953.
- **機制 Mechanism**：乙醯輔酶 A 與草醯乙酸縮合，經兩次脫羧與四次氧化產出 3 NADH、1 FADH2、1 GTP 並再生草醯乙酸
  Mechanism: acetyl-CoA condenses with oxaloacetate, and through two decarboxylations and four oxidations produces 3 NADH, 1 FADH2 and 1 GTP while regenerating oxaloacetate.
- **BME 應用 Application**：代謝工程與腫瘤代謝藥物；同位素示蹤 flux 分析的模型骨架
  BME application: metabolic engineering and tumour-metabolism drugs; the model skeleton for isotope-tracer flux analysis.
- **具體數字 Key numbers**：每圈淨產 10 ATP 當量（3×2.5＋1.5＋1）；葡萄糖兩圈共 20
  Key numbers: each turn nets 10 ATP equivalents (3x2.5+1.5+1); two turns from glucose give 20 in total.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it (TCA hub): when facing a new problem, first ask 'what direction and what order of magnitude does this model predict', then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：循環需要草醯乙酸補充（anaplerosis）；中間物被抽走做合成時產量不再是 10
  Where it fails: the cycle needs oxaloacetate replenishment (anaplerosis); when intermediates are drawn off for synthesis, the yield is no longer 10.
- **證據鏈 Evidence chain**：支持「檸檬酸循環是代謝十字路口 TCA hub」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（每圈淨產 10 ATP 當量（3×2.5＋1.5＋1）；葡萄糖兩圈共 20），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: the evidence supporting 'the citric acid cycle as a metabolic crossroads (TCA hub)' is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (each turn nets 10 ATP equivalents (3x2.5+1.5+1); two turns from glucose give 20 in total), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。代謝工程與腫瘤代謝藥物；同位素示蹤 flux 分析的模型骨架 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: when turning a model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write 'improve efficiency'; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as metabolic engineering and tumour-metabolism drugs and the model skeleton for isotope-tracer flux analysis work precisely because they turn a mechanism into a measurable specification.

### 心智模型 4：能量荷與 AMPK 恆定 Energy charge and AMPK

- **學者與年份 Scholar and year**：Hardie 1998 系統闡述 AMPK 作為細胞能量感測器
  Scholar and year: Hardie systematically set out AMPK as a cellular energy sensor in 1998.
- **機制 Mechanism**：AMP/ATP 比值上升時 AMPK 被活化，關閉合成代謝、開啟分解代謝，把能量荷拉回約 0.85–0.95
  Mechanism: when the AMP/ATP ratio rises, AMPK is activated, switching off anabolic metabolism and switching on catabolic metabolism, pulling the energy charge back to about 0.85-0.95.
- **BME 應用 Application**：糖尿病藥物二甲雙胍的作用機制之一；運動生理與代謝疾病裝置監測
  BME application: one mechanism of action of the diabetes drug metformin; exercise physiology and metabolic-disease device monitoring.
- **具體數字 Key numbers**：能量荷健康細胞約 0.9；AMP 對 ATP 變化極敏感，ATP 跌 10% 可使 AMP 升數倍
  Key numbers: the energy charge of a healthy cell is about 0.9; AMP is extremely sensitive to ATP changes, and a 10% fall in ATP can raise AMP several-fold.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it (energy charge and AMPK): when facing a new problem, first ask 'what direction and what order of magnitude does this model predict', then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：AMPK 不是唯一感測器，mTOR 與鈣訊號會改寫其決策
  Where it fails: AMPK is not the only sensor; mTOR and calcium signalling can rewrite its decisions.
- **證據鏈 Evidence chain**：支持「能量荷與 AMPK 恆定 Energy charge and AMPK」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（能量荷健康細胞約 0.9；AMP 對 ATP 變化極敏感，ATP 跌 10% 可使 AMP 升數倍），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: the evidence supporting 'energy charge and AMPK homeostasis' is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (the energy charge of a healthy cell is about 0.9; AMP is extremely sensitive to ATP changes, and a 10% fall in ATP can raise AMP several-fold), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。糖尿病藥物二甲雙胍的作用機制之一；運動生理與代謝疾病裝置監測 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: when turning a model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write 'improve efficiency'; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as one mechanism of action of the diabetes drug metformin and exercise physiology and metabolic-disease device monitoring work precisely because they turn a mechanism into a measurable specification.

### 心智模型 5：燃料選擇的經濟學 Fuel economics

- **學者與年份 Scholar and year**：Lehninger 1948 證明脂肪酸 β-氧化在粒線體進行
  Scholar and year: Lehninger proved in 1948 that fatty-acid beta-oxidation takes place in the mitochondria.
- **機制 Mechanism**：脂肪酸每碳產 ATP 高於葡萄糖但需氧更多、速度較慢；葡萄糖可無氧產 ATP，脂肪酸不能
  Mechanism: fatty acids yield more ATP per carbon than glucose but need more oxygen and are slower; glucose can produce ATP anaerobically, fatty acids cannot.
- **BME 應用 Application**：營養輸注配方、人工心臟與缺血組織的燃料策略
  BME application: nutritional infusion formulations, and fuel strategies for artificial hearts and ischaemic tissue.
- **具體數字 Key numbers**：棕櫚酸淨 106 ATP、每碳 6.6；葡萄糖 32 ATP、每碳 5.3
  Key numbers: palmitate nets 106 ATP, 6.6 per carbon; glucose gives 32 ATP, 5.3 per carbon.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it (fuel economics): when facing a new problem, first ask 'what direction and what order of magnitude does this model predict', then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：每碳比較忽略氧成本與反應速度，缺氧時結論反轉
  Where it fails: the per-carbon comparison ignores oxygen cost and reaction speed, and under hypoxia the conclusion reverses.
- **證據鏈 Evidence chain**：支持「燃料選擇的經濟學 Fuel economics」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（棕櫚酸淨 106 ATP、每碳 6.6；葡萄糖 32 ATP、每碳 5.3），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: the evidence supporting 'the economics of fuel choice (fuel economics)' is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (palmitate nets 106 ATP, 6.6 per carbon; glucose gives 32 ATP, 5.3 per carbon), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。營養輸注配方、人工心臟與缺血組織的燃料策略 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: when turning a model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write 'improve efficiency'; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as nutritional infusion formulations and fuel strategies for artificial hearts and ischaemic tissue work precisely because they turn a mechanism into a measurable specification.

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

A disagreement is not a vote on who is right or wrong, but different readings of the same body of evidence under different assumptions. Each disagreement gives each side's strongest argument and what new evidence could genuinely advance the debate - this is the watershed between research thinking and memorisation thinking.

### 根本分歧 1：葡萄糖 ATP 產量是 30 還是 32

- **甲方的最強論點 Position A, strongest form**：用甘油磷酸穿梭時細胞質 NADH 只值 1.5 ATP，總計 30；肌肉與腦多用此穿梭
  Position A, strongest form: with the glycerol-phosphate shuttle, cytosolic NADH is worth only 1.5 ATP, totalling 30; muscle and brain mostly use this shuttle.
- **乙方的最強論點 Position B, strongest form**：用蘋果酸–天冬胺酸穿梭時細胞質 NADH 值 2.5 ATP，總計 32；肝與心臟多用此穿梭
  Position B, strongest form: with the malate-aspartate shuttle, cytosolic NADH is worth 2.5 ATP, totalling 32; liver and heart mostly use this shuttle.
- **關鍵證據 Decisive evidence**：穿梭系統的組織分布與實測 P/O 比值（NADH 約 2.5、FADH2 約 1.5，非整數）
  Decisive evidence: the tissue distribution of the shuttle systems and the measured P/O ratios (NADH about 2.5, FADH2 about 1.5, non-integers).
- **對 BME 的含義 Implication**：答案必須註明穿梭假設；寫死單一數字而不交代假設，在工程報告中等於未標單位
  Implication for BME: the answer must state the shuttle assumption; fixing a single number without stating the assumption is, in an engineering report, equivalent to omitting the units.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say (30 versus 32): do not stop after writing 'both sides have a point'; state under what conditions side A prevails, under what conditions side B prevails, and give a measurable discriminating indicator.

### 根本分歧 2：解偶聯是浪費還是調控

- **甲方的最強論點 Position A, strongest form**：解偶聯把梯度變熱，看似降低效率，棕色脂肪靠 UCP1 產熱是其生理功能
  Position A, strongest form: uncoupling turns the gradient into heat, seemingly lowering efficiency, while brown fat relying on UCP1 to produce heat is its physiological function.
- **乙方的最強論點 Position B, strongest form**：輕度解偶聯降低膜電位、減少活性氧產生，可能保護細胞
  Position B, strongest form: mild uncoupling lowers membrane potential and reduces reactive oxygen species production, possibly protecting the cell.
- **關鍵證據 Decisive evidence**：UCP1 敲除小鼠怕冷；膜電位與 ROS 產生的非線性關係量測
  Decisive evidence: UCP1-knockout mice are cold-sensitive; measurements of the non-linear relationship between membrane potential and ROS production.
- **對 BME 的含義 Implication**：減重藥 2,4-二硝基苯酚（DNP）因不可控解偶聯致命，劑量窗極窄
  Implication for BME: the weight-loss drug 2,4-dinitrophenol (DNP) is lethal through uncontrolled uncoupling, with an extremely narrow dose window.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say (uncoupling): do not stop after writing 'both sides have a point'; state under what conditions side A prevails, under what conditions side B prevails, and give a measurable discriminating indicator.

### 根本分歧 3：Warburg 效應：癌細胞為何偏好糖解

- **甲方的最強論點 Position A, strongest form**：即使有氧也大量產乳酸，糖解速度快、提供合成前驅物，利於增殖
  Position A, strongest form: even with oxygen present, large amounts of lactate are produced; glycolysis is fast and supplies synthetic precursors, favouring proliferation.
- **乙方的最強論點 Position B, strongest form**：粒線體功能未必損壞，許多腫瘤仍依賴氧化磷酸化，效應是調控選擇而非缺陷
  Position B, strongest form: mitochondrial function is not necessarily damaged, many tumours still depend on oxidative phosphorylation, and the effect is a regulatory choice rather than a defect.
- **關鍵證據 Decisive evidence**：同位素示蹤顯示多數腫瘤碳流仍進檸檬酸循環；OXPHOS 抑制劑對部分腫瘤有效
  Decisive evidence: isotope tracing shows that most tumour carbon flux still enters the citric acid cycle; OXPHOS inhibitors are effective against some tumours.
- **對 BME 的含義 Implication**：代謝藥物需分型，不能假設所有腫瘤都只靠糖解
  Implication for BME: metabolic drugs need subtyping; one cannot assume all tumours rely only on glycolysis.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say (Warburg effect): do not stop after writing 'both sides have a point'; state under what conditions side A prevails, under what conditions side B prevails, and give a measurable discriminating indicator.

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

Answer independently first, writing down numbers and units, and only then look at the worked solutions that follow. Every question deliberately demands a calculation or a design judgement, because purely qualitative statements cannot expose gaps in understanding.

1. 逐步計算 1 分子葡萄糖完全氧化為 CO2 與水時的 ATP 產量，分別用兩種穿梭系統給出答案並解釋差異。
   Calculate step by step the ATP yield when 1 molecule of glucose is completely oxidised to CO2 and water, giving answers for both shuttle systems and explaining the difference.
2. 計算棕櫚酸（C16:0）完全氧化的淨 ATP，扣除活化成本，並與葡萄糖做每碳比較。
   Calculate the net ATP from complete oxidation of palmitate (C16:0), deducting the activation cost, and compare it with glucose per carbon.
3. 氰化物抑制電子傳遞鏈哪個複合體？為何中毒後血液呈鮮紅色且迅速致命？
   Which complex of the electron transport chain does cyanide inhibit? Why is the blood bright red after poisoning, and why is it rapidly lethal?
4. 細胞如何維持能量恆定？說明 AMPK 的感測機制與上下游效應。
   How does the cell maintain energy homeostasis? Explain AMPK's sensing mechanism and its upstream and downstream effects.
5. 若 ATP 水解標準自由能為 −30.5 kJ/mol，細胞內 ATP 5 mM、ADP 0.5 mM、Pi 5 mM，實際 ΔG 約多少？
   If the standard free energy of ATP hydrolysis is -30.5 kJ/mol, and intracellular ATP is 5 mM, ADP 0.5 mM and Pi 5 mM, approximately what is the actual ΔG?
6. 每對電子由 NADH 落到 O2 釋放約 220 kJ/mol，為何只合成約 2.5 ATP 而非 4 個以上？
   Each pair of electrons falling from NADH to O2 releases about 220 kJ/mol; why does it synthesise only about 2.5 ATP rather than 4 or more?
7. 魚藤酮抑制複合體 I 時，為何琥珀酸仍能支持呼吸？這對 P/O 比值有何影響？
   When rotenone inhibits complex I, why can succinate still support respiration? What effect does this have on the P/O ratio?
8. 計算 1 g 葡萄糖與 1 g 棕櫚酸完全氧化各產多少 mmol ATP，並解釋脂肪為何是長期儲能形式。
   Calculate how many mmol of ATP complete oxidation of 1 g of glucose and 1 g of palmitate each produce, and explain why fat is the long-term energy-storage form.
9. 新生兒棕色脂肪靠 UCP1 產熱：若質子回流一半經 UCP1，ATP 產量與產熱如何改變？
   Newborn brown fat produces heat via UCP1: if half the proton backflow goes through UCP1, how do ATP yield and heat production change?
10. 設計一個實驗區分細胞死亡是因 ATP 耗竭還是因活性氧累積，寫出對照組與判讀標準。
   Design an experiment to distinguish whether cell death is due to ATP depletion or to reactive oxygen species accumulation, stating the control groups and interpretation criteria.

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$\Delta G = \Delta G^{\circ\prime} + RT\ln\frac{[ADP][P_i]}{[ATP]}$$

- **變量定義 Variables**：ΔG 實際自由能（kJ/mol）；ΔG°′ 標準值 −30.5；R 氣體常數；T 絕對溫度；括號為莫耳濃度
  Variables: ΔG is the actual free energy (kJ/mol); ΔG°' is the standard value -30.5; R is the gas constant; T is absolute temperature; brackets denote molar concentrations.
- **數字例 Worked numbers**：ATP 5 mM、ADP 0.5 mM、Pi 5 mM、37 °C 時反應商約 5×10⁻⁴，RT lnQ 約 −19.6，ΔG 約 −50 kJ/mol，遠比標準值更負
  Worked numbers: with ATP 5 mM, ADP 0.5 mM, Pi 5 mM at 37 °C, the reaction quotient is about 5x10⁻⁴, RT lnQ is about -19.6, and ΔG is about -50 kJ/mol, far more negative than the standard value.

### 方程 2

$$ATP_{glucose}=4+2\times2.5+2\times10+2\times(1.5\ \mathrm{or}\ 2.5)-2$$

- **變量定義 Variables**：糖解淨 2 加丙酮酸脫氫 2 NADH 加兩圈檸檬酸循環，加細胞質 NADH 穿梭值，扣投資步驟已含於淨值
  Variables: glycolysis nets 2, plus 2 NADH from pyruvate dehydrogenation, plus two turns of the citric acid cycle, plus the shuttle value of cytosolic NADH; the investment steps are already included in the net value.
- **數字例 Worked numbers**：蘋果酸穿梭：2＋5＋20＋5＝32；甘油磷酸穿梭：2＋5＋20＋3＝30
  Worked numbers: malate shuttle: 2+5+20+5=32; glycerol-phosphate shuttle: 2+5+20+3=30.

### 方程 3

$$ATP_{palmitate}=7(2.5+1.5)+8\times10-2=106$$

- **變量定義 Variables**：7 輪 β-氧化各產 1 NADH 與 1 FADH2，8 個乙醯輔酶 A 各入循環得 10，扣活化 2 個 ATP 當量
  Variables: 7 rounds of beta-oxidation each produce 1 NADH and 1 FADH2, 8 acetyl-CoA each enter the cycle for 10, and 2 ATP equivalents of activation are deducted.
- **數字例 Worked numbers**：28＋80−2＝106；每碳 106/16＝6.6，高於葡萄糖 32/6＝5.3
  Worked numbers: 28+80-2=106; per carbon 106/16=6.6, higher than glucose at 32/6=5.3.

### 方程 4

$$\Delta G^{\circ\prime}=-nF\Delta E^{\circ\prime}$$

- **變量定義 Variables**：n 電子數（2）；F 法拉第常數 96485 C/mol；ΔE 電位差（V）
  Variables: n is the number of electrons (2); F is the Faraday constant, 96485 C/mol; ΔE is the potential difference (V).
- **數字例 Worked numbers**：ΔE＝1.14 V 時 ΔG＝−2×96485×1.14≈−220 kJ/mol
  Worked numbers: when ΔE=1.14 V, ΔG=-2x96485x1.14, approximately -220 kJ/mol.

## Deep Dive 1–5 深度專題

### Deep Dive 1：ATP 帳本：30 與 32 之爭

**中文講解**：舊教科書用整數 P/O（NADH=3、FADH2=2）得到 38 ATP，現代實測 P/O 約 2.5 與 1.5，因為質子數不是整數倍關係。交作業時寫 30–32 並註明穿梭系統，才是正確的工程交代。

Chinese explanation: older textbooks used integer P/O values (NADH=3, FADH2=2) to obtain 38 ATP; modern measured P/O values are about 2.5 and 1.5, because the proton numbers are not in an integer-multiple relationship. In your assignment, writing 30-32 and stating the shuttle system is the correct engineering account.

**English**：Older textbooks used integer P/O ratios and obtained 38 ATP. Measured values near 2.5 and 1.5 reflect proton stoichiometry, giving 30 or 32 depending on the shuttle.

**推導或例題 Derivation / worked example**：蘋果酸穿梭：糖解淨 2＋細胞質 NADH 5＋丙酮酸脫氫 5＋循環 20＝32。甘油磷酸穿梭把 5 換成 3，得 30。

Derivation / worked example: malate shuttle: glycolysis net 2 + cytosolic NADH 5 + pyruvate dehydrogenation 5 + cycle 20 = 32. The glycerol-phosphate shuttle replaces 5 with 3, giving 30.

**真實案例 Real case**：肝細胞以蘋果酸穿梭為主，骨骼肌偏甘油磷酸穿梭；同一葡萄糖在不同組織產量不同。

Real case: hepatocytes mainly use the malate shuttle, while skeletal muscle favours the glycerol-phosphate shuttle; the same glucose yields different amounts in different tissues.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check (the ATP ledger: 30 versus 32): close the material and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「ATP 帳本：30 與 32 之爭」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: when reading 'the ATP ledger: 30 versus 32', the most common errors are treating correlation as causation, treating an average as the value for every individual, or carrying numbers obtained under a model's ideal conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension (the ATP ledger: 30 versus 32): compare this topic with the five mental models above, identifying which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 2：β-氧化逐步拆解

**中文講解**：棕櫚酸先花 2 個 ATP 當量活化為棕櫚醯輔酶 A，經肉鹼穿梭進粒線體，7 輪切出 8 個乙醯輔酶 A。每輪的 NADH 與 FADH2 直接進電子傳遞鏈。

Chinese explanation: palmitate first spends 2 ATP equivalents to be activated to palmitoyl-CoA, enters the mitochondria via the carnitine shuttle, and is cut in 7 rounds into 8 acetyl-CoA. The NADH and FADH2 from each round enter the electron transport chain directly.

**English**：Palmitate is activated at a cost of two ATP equivalents, imported via the carnitine shuttle, and cleaved in seven rounds into eight acetyl-CoA.

**推導或例題 Derivation / worked example**：7×(2.5+1.5)=28；8×10=80；28+80−2=106。氧消耗：每 NADH/FADH2 耗 0.5 O2，總計約 23 O2，與燃燒方程式 C16H32O2+23O2 一致。

Derivation / worked example: 7x(2.5+1.5)=28; 8x10=80; 28+80-2=106. Oxygen consumption: each NADH/FADH2 consumes 0.5 O2, totalling about 23 O2, consistent with the combustion equation C16H32O2+23O2.

**真實案例 Real case**：肉鹼棕櫚醯轉移酶缺陷患者禁食時低血糖，顯示長鏈脂肪酸進不了粒線體的臨床後果。

Real case: patients with carnitine palmitoyltransferase deficiency become hypoglycaemic when fasting, showing the clinical consequence of long-chain fatty acids being unable to enter the mitochondria.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check (beta-oxidation step by step): close the material and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「β-氧化逐步拆解」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: when reading 'beta-oxidation step by step', the most common errors are treating correlation as causation, treating an average as the value for every individual, or carrying numbers obtained under a model's ideal conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension (beta-oxidation step by step): compare this topic with the five mental models above, identifying which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 3：氰化物與複合體 IV

**中文講解**：氰離子緊密結合細胞色素 c 氧化酶（複合體 IV）的血紅素 a3 鐵，阻斷電子交給氧。氧還在血液裡但細胞用不到，稱為組織中毒性缺氧，靜脈血因此鮮紅。

Chinese explanation: cyanide ions bind tightly to the haem a3 iron of cytochrome c oxidase (complex IV), blocking electron transfer to oxygen. Oxygen is still in the blood but cells cannot use it, which is called histotoxic hypoxia, so venous blood is therefore bright red.

**English**：Cyanide binds the haem a3 iron of complex IV, blocking electron transfer to oxygen. Tissues cannot use delivered oxygen, so venous blood stays bright red.

**推導或例題 Derivation / worked example**：電子停滯使上游載體全還原，質子泵停工，膜電位崩潰，ATP 在數分鐘內耗竭；腦與心臟耗氧最高，先衰竭。

Derivation / worked example: electron stalling leaves upstream carriers fully reduced, the proton pumps stop, membrane potential collapses, and ATP is depleted within minutes; the brain and heart, with the highest oxygen consumption, fail first.

**真實案例 Real case**：解毒用羥鈷胺素結合氰離子，或亞硝酸鹽把血紅素氧化為高鐵血紅蛋白作誘餌。

Real case: antidotes use hydroxocobalamin to bind cyanide ions, or nitrites to oxidise haemoglobin to methaemoglobin as a decoy.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check (cyanide and complex IV): close the material and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「氰化物與複合體 IV」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: when reading 'cyanide and complex IV', the most common errors are treating correlation as causation, treating an average as the value for every individual, or carrying numbers obtained under a model's ideal conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension (cyanide and complex IV): compare this topic with the five mental models above, identifying which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 4：AMPK：燃料錶與總開關

**中文講解**：腺苷酸激酶使 AMP 對 ATP 下跌極度敏感；AMP 結合 AMPK 的 γ 次單元並促進其磷酸化活化。AMPK 磷酸化乙醯輔酶 A 羧化酶關閉脂肪合成，同時促進葡萄糖攝取與脂肪酸氧化。

Chinese explanation: adenylate kinase makes AMP extremely sensitive to a fall in ATP; AMP binds AMPK's gamma subunit and promotes its activating phosphorylation. AMPK phosphorylates acetyl-CoA carboxylase to switch off fat synthesis, while simultaneously promoting glucose uptake and fatty-acid oxidation.

**English**：AMP rises steeply when ATP falls. AMPK switches off synthesis and switches on catabolism, restoring energy charge.

**推導或例題 Derivation / worked example**：ATP 跌 10%（5→4.5 mM）經腺苷酸激酶平衡可使 AMP 由約 0.05 升至 0.15 mM，約三倍，足以活化 AMPK。

Derivation / worked example: a 10% fall in ATP (5 to 4.5 mM), through the adenylate kinase equilibrium, can raise AMP from about 0.05 to 0.15 mM, about threefold, enough to activate AMPK.

**真實案例 Real case**：二甲雙胍輕度抑制複合體 I、升高 AMP 而活化 AMPK，是第二型糖尿病一線藥物機制之一。

Real case: metformin mildly inhibits complex I, raises AMP and thereby activates AMPK, which is one mechanism of this first-line drug for type 2 diabetes.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check (AMPK: fuel gauge and master switch): close the material and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「AMPK：燃料錶與總開關」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: when reading 'AMPK: fuel gauge and master switch', the most common errors are treating correlation as causation, treating an average as the value for every individual, or carrying numbers obtained under a model's ideal conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension (AMPK: fuel gauge and master switch): compare this topic with the five mental models above, identifying which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 5：效率與熱：人體不是熱機

**中文講解**：葡萄糖燃燒焓約 2870 kJ/mol，32 ATP 以細胞內約 50 kJ/mol 計回收約 1600 kJ，效率約 55%，其餘為熱。肌肉收縮再轉換一次，整體機械效率約 20–25%。

Chinese explanation: the enthalpy of glucose combustion is about 2870 kJ/mol; 32 ATP at an intracellular value of about 50 kJ/mol recover about 1600 kJ, an efficiency of about 55%, with the rest as heat. Muscle contraction converts it once more, giving an overall mechanical efficiency of about 20-25%.

**English**：About 55 percent of glucose combustion energy is captured in ATP under cellular conditions; the rest becomes heat, which also maintains body temperature.

**推導或例題 Derivation / worked example**：32×50=1600；1600/2870≈0.56。若用標準值 30.5 計算只得 34%，低估了細胞維持高 ATP/ADP 比值的效果。

Derivation / worked example: 32x50=1600; 1600/2870 is about 0.56. Calculating with the standard value 30.5 gives only 34%, underestimating the effect of the cell maintaining a high ATP/ADP ratio.

**真實案例 Real case**：運動時產熱是限制因素：馬拉松選手需散掉約 80% 代謝能，脫水與中暑由此而來。

Real case: heat production during exercise is a limiting factor: marathon runners must dissipate about 80% of metabolic energy, which is where dehydration and heatstroke come from.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check (efficiency and heat: the human body is not a heat engine): close the material and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「效率與熱：人體不是熱機」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: when reading 'efficiency and heat: the human body is not a heat engine', the most common errors are treating correlation as causation, treating an average as the value for every individual, or carrying numbers obtained under a model's ideal conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension (efficiency and heat: the human body is not a heat engine): compare this topic with the five mental models above, identifying which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis, and something every BME design report should do.

## 交付物規格、評分標準與自檢 Deliverable Spec, Rubric and Checklist

### 題組構成（共 100 分，期限第 3 週結束）

| 題 | 主題 | 分數 | 必備要素 |
|---|---|---|---|
| 1 | ATP 產量計算 | 25 | 分段帳本、穿梭假設、P/O 來源 |
| 2 | β-氧化 | 20 | 活化成本、輪數、每碳比較 |
| 3 | 抑制劑分析 | 25 | 複合體編號、結合位點、臨床表現 |
| 4 | 代謝整合與 AMPK | 30 | 感測機制、上游激酶、下游效應各舉二例 |

### 繳交格式

- 每題先寫結論數字，再寫推導；閱卷者先看數字再查步驟。
  For each question, write the concluding number first, then the derivation; the marker looks at the number first and then checks the steps.
- 所有 ATP 數字註明採用的 P/O 比值（2.5／1.5），不要混用舊制 3／2。
  State the P/O ratios used (2.5/1.5) for all ATP numbers; do not mix in the old 3/2 system.
- 方程式配平並標單位；每碳比較要同時給每氧比較，顯示你懂取捨。
  Balance equations and label units; a per-carbon comparison must also give a per-oxygen comparison, showing that you understand the trade-off.
- 抑制劑題必須寫出複合體 IV 與血紅素 a3，只寫「抑制呼吸」不得分。
  The inhibitor question must state complex IV and haem a3; writing only 'inhibits respiration' earns no marks.

### 評分標準 Rubric

| 準則 | 權重 | 滿分表現 |
|---|---|---|
| 數字正確 | 40% | 30–32、106、每碳 6.6 對 5.3，假設明示 |
| 機制完整 | 30% | 質子梯度、穿梭、AMPK 上下游齊全 |
| 單位與配平 | 15% | 方程式配平、kJ/mol 與 mmol 不混淆 |
| 表達 | 15% | 結論先行、表格呈現帳本 |

### 常見扣分點

- 忘扣棕櫚酸活化的 2 個 ATP 當量，得 108 而非 106。
  Forgetting to deduct the 2 ATP equivalents for palmitate activation, giving 108 rather than 106.
- 把 FADH2 算成 2.5，或把細胞質 NADH 無條件算 2.5。
  Counting FADH2 as 2.5, or counting cytosolic NADH unconditionally as 2.5.
- 說氰化物抑制複合體 I（那是魚藤酮）或複合體 III（抗黴素 A）。
  Saying cyanide inhibits complex I (that is rotenone) or complex III (antimycin A).
- 把 AMPK 說成直接感測 ATP；實際關鍵是 AMP/ATP 比值與 LKB1 磷酸化。
  Saying AMPK directly senses ATP; the actual key is the AMP/ATP ratio and phosphorylation by LKB1.

## 圖解總覽 Diagrams（五種不同類型）

### 圖 1：葡萄糖氧化流程 flowchart

```mermaid
flowchart LR
 A[葡萄糖] --> B[糖解作用]
 B --> C[丙酮酸]
 C --> D[乙醯輔酶A]
 D --> E[檸檬酸循環]
 E --> F[電子傳遞鏈]
 F --> G[質子梯度]
 G --> H[ATP合成酶]
```

### 圖 2：電子傳遞時序 sequence

```mermaid
sequenceDiagram
 participant N as NADH
 participant C as 複合體鏈
 participant O as 氧
 participant A as ATP合成酶
 N->>C: 交出電子
 C->>O: 電子落至氧
 C->>A: 建立質子梯度
 A-->>N: 產出ATP
```

### 圖 3：能量狀態 state

```mermaid
stateDiagram-v2
 [*] --> 能量充足
 能量充足 --> 能量不足: AMP上升
 能量不足 --> AMPK活化
 AMPK活化 --> 分解代謝開啟
 分解代謝開啟 --> 能量充足: ATP回升
```

### 圖 4：本週工作排程 gantt

```mermaid
gantt
 title Week3 交付排程
 dateFormat YYYY-MM-DD
 section 計算
 ATP帳本 :a1, 2026-01-05, 2d
 脂肪酸計算 :a2, after a1, 1d
 section 寫作
 抑制劑分析 :a3, after a2, 2d
 AMPK整合 :a4, after a3, 2d
```

### 圖 5：代謝概念圖 mindmap

```mermaid
mindmap
 root((生物能量學))
  燃料
   葡萄糖
   脂肪酸
  梯度
   質子動力勢
   解偶聯
  調控
   AMPK
   能量荷
```

## 詳解 1–10 Worked Solutions

每題先重述要找的量，再列步驟與單位檢查，最後給結論。單位對不上時，答案幾乎必然錯誤——先修單位，再修數字。

For each question, first restate the quantity to be found, then list the steps and unit check, and finally give the conclusion. When the units do not match, the answer is almost certainly wrong - fix the units first, then the numbers.

### 詳解 1

**題目重述 Restatement**：葡萄糖完全氧化的 ATP 產量，兩種穿梭各給一數

Restatement: the ATP yield from complete oxidation of glucose, giving one number for each of the two shuttles.

**步驟 Steps**：

Steps:

- 糖解：淨 2 ATP＋2 細胞質 NADH
  Glycolysis: net 2 ATP + 2 cytosolic NADH.
- 丙酮酸脫氫：2 NADH×2.5＝5
  Pyruvate dehydrogenation: 2 NADH x 2.5 = 5.
- 檸檬酸循環兩圈：2×(3×2.5＋1.5＋1)＝20
  Two turns of the citric acid cycle: 2x(3x2.5+1.5+1)=20.
- 蘋果酸穿梭細胞質 NADH 得 5，總 32；甘油磷酸穿梭得 3，總 30
  With the malate shuttle, cytosolic NADH gives 5, total 32; with the glycerol-phosphate shuttle it gives 3, total 30.

**結論 Answer**：30–32 ATP，差異全在細胞質 NADH 的穿梭方式，必須註明假設。

Answer: 30-32 ATP; the difference lies entirely in how cytosolic NADH is shuttled, and the assumption must be stated.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 1): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 2

**題目重述 Restatement**：棕櫚酸淨 ATP 與每碳比較

Restatement: net ATP from palmitate and the per-carbon comparison.

**步驟 Steps**：

Steps:

- 活化扣 2；7 輪 β-氧化得 7 NADH＋7 FADH2＝28
  Deduct 2 for activation; 7 rounds of beta-oxidation give 7 NADH + 7 FADH2 = 28.
- 8 乙醯輔酶 A 入循環得 80
  8 acetyl-CoA entering the cycle give 80.
- 淨 106；每碳 6.6，葡萄糖每碳 5.3
  Net 106; 6.6 per carbon, against 5.3 per carbon for glucose.

**結論 Answer**：淨 106 ATP，每碳比葡萄糖高約 25%，但每氧產量較低。

Answer: net 106 ATP, about 25% higher per carbon than glucose, but lower per oxygen.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 2): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 3

**題目重述 Restatement**：氰化物抑制何處、為何致命

Restatement: where cyanide inhibits, and why it is lethal.

**步驟 Steps**：

Steps:

- 氰離子結合複合體 IV 血紅素 a3 的鐵
  Cyanide ions bind the iron of haem a3 in complex IV.
- 電子無法交給氧，質子泵停工，ATP 耗竭
  Electrons cannot be passed to oxygen, the proton pumps stop, and ATP is depleted.
- 組織用不到氧，靜脈血鮮紅，腦心先衰竭
  Tissues cannot use oxygen, venous blood is bright red, and the brain and heart fail first.

**結論 Answer**：複合體 IV 被阻斷造成組織中毒性缺氧，數分鐘內致命。

Answer: blockade of complex IV causes histotoxic hypoxia, lethal within minutes.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 3): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 4

**題目重述 Restatement**：AMPK 如何維持能量恆定

Restatement: how AMPK maintains energy homeostasis.

**步驟 Steps**：

Steps:

- 腺苷酸激酶放大 AMP 訊號
  Adenylate kinase amplifies the AMP signal.
- AMP 結合 γ 次單元，LKB1 磷酸化活化 AMPK
  AMP binds the gamma subunit, and LKB1 phosphorylates and activates AMPK.
- 關閉脂肪與膽固醇合成，開啟葡萄糖攝取與脂肪酸氧化
  It switches off fat and cholesterol synthesis and switches on glucose uptake and fatty-acid oxidation.

**結論 Answer**：AMPK 以 AMP/ATP 比值為燃料錶，雙向調控合成與分解。

Answer: AMPK uses the AMP/ATP ratio as a fuel gauge, regulating synthesis and breakdown in both directions.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 4): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 5

**題目重述 Restatement**：細胞內 ATP 水解實際自由能

Restatement: the actual free energy of ATP hydrolysis inside the cell.

**步驟 Steps**：

Steps:

- 反應商 Q＝(0.5×5)/5 mM 換算為 5×10⁻⁴ M
  The reaction quotient Q=(0.5x5)/5 mM converts to 5x10⁻⁴ M.
- RT lnQ（310 K）約 −19.6 kJ/mol
  RT lnQ (310 K) is about -19.6 kJ/mol.
- ΔG＝−30.5−19.6≈−50 kJ/mol

**結論 Answer**：約 −50 kJ/mol，細胞靠維持高 ATP/ADP 比值放大可用功。

Answer: about -50 kJ/mol; the cell amplifies usable work by maintaining a high ATP/ADP ratio.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 5): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 6

**題目重述 Restatement**：220 kJ 為何只得 2.5 ATP

Restatement: why 220 kJ yields only 2.5 ATP.

**步驟 Steps**：

Steps:

- 每 ATP 連轉運約需 4 個質子
  Each ATP, including transport, requires about 4 protons.
- NADH 電子泵出約 10 個質子（複合體 I、III、IV 合計）
  Electrons from NADH pump out about 10 protons (complexes I, III and IV combined).
- 10/4＝2.5；其餘能量以熱與梯度維持成本散失
  10/4=2.5; the remaining energy is dissipated as heat and gradient-maintenance costs.

**結論 Answer**：質子化學計量決定非整數 P/O，不是效率低落的失誤。

Answer: proton stoichiometry determines the non-integer P/O; it is not a lapse in efficiency.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 6): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 7

**題目重述 Restatement**：魚藤酮抑制複合體 I 後琥珀酸的作用

Restatement: the role of succinate after rotenone inhibits complex I.

**步驟 Steps**：

Steps:

- 琥珀酸經複合體 II（琥珀酸脫氫酶）把電子交給泛醌
  Succinate passes electrons to ubiquinone via complex II (succinate dehydrogenase).
- 繞過複合體 I，呼吸可繼續
  It bypasses complex I, so respiration can continue.
- 少泵 4 個質子，P/O 由 2.5 降至約 1.5
  Four fewer protons are pumped, and the P/O falls from 2.5 to about 1.5.

**結論 Answer**：琥珀酸走複合體 II 入鏈，產量較低但不停工。

Answer: succinate enters the chain via complex II, with lower yield but without stopping.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 7): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 8

**題目重述 Restatement**：每克燃料的 ATP 產量

Restatement: ATP yield per gram of fuel.

**步驟 Steps**：

Steps:

- 葡萄糖 180 g/mol，1 g 為 5.56 mmol，×32＝178 mmol ATP
  Glucose is 180 g/mol, so 1 g is 5.56 mmol, x32 = 178 mmol ATP.
- 棕櫚酸 256 g/mol，1 g 為 3.9 mmol，×106＝414 mmol ATP
  Palmitate is 256 g/mol, so 1 g is 3.9 mmol, x106 = 414 mmol ATP.
- 脂肪無水儲存且還原程度高
  Fat is stored without water and is highly reduced.

**結論 Answer**：每克脂肪產 ATP 約為葡萄糖 2.3 倍，故為長期儲能形式。

Answer: per gram, fat produces about 2.3 times as much ATP as glucose, hence it is the long-term energy-storage form.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 8): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 9

**題目重述 Restatement**：UCP1 解偶聯一半質子的後果

Restatement: the consequence of UCP1 uncoupling half the protons.

**步驟 Steps**：

Steps:

- 一半質子不經合成酶，ATP 產量約減半
  Half the protons bypass the synthase, so ATP yield is roughly halved.
- 梯度能量改以熱釋放
  The gradient energy is instead released as heat.
- 呼吸速率代償上升以維持梯度
  Respiration rate rises compensatorily to maintain the gradient.

**結論 Answer**：ATP 減半、產熱大增，正是棕色脂肪的生理目的。

Answer: ATP is halved and heat production greatly increases, which is exactly brown fat's physiological purpose.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 9): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 10

**題目重述 Restatement**：區分 ATP 耗竭與 ROS 致死實驗

Restatement: an experiment to distinguish ATP depletion from ROS killing.

**步驟 Steps**：

Steps:

- 設抑制劑組、抑制劑加抗氧化劑組、抑制劑加外源 ATP 支持組
  Set up an inhibitor group, an inhibitor-plus-antioxidant group, and an inhibitor-plus-exogenous-ATP-support group.
- 量測 ATP、ROS 探針螢光與存活率
  Measure ATP, ROS-probe fluorescence and survival rate.
- 若抗氧化劑救回而 ATP 未回升，主因是 ROS；反之為能量耗竭
  If the antioxidant rescues while ATP does not recover, the main cause is ROS; conversely, it is energy depletion.

**結論 Answer**：用救援實驗拆解因果，並以雙指標量測判讀。

Answer: use rescue experiments to dissect causation, interpreted with dual-indicator measurements.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check (solution 10): write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. When the two routes differ by more than twofold, first look for a missed conversion or activation/background deduction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

When revising, do not re-read section by section; walk along a single causal chain: first use the five mental models to predict system behaviour, then use the three fundamental disagreements to check which contested assumptions the predictions depend on, then use the calculations of the ten deep questions to turn predictions into numbers, and finally return to the real cases in the Deep Dives to see how those numbers are rewritten in reality by noise, individual differences and measurement limits. Being able to walk this whole chain, and at each step to say 'if the assumption is wrong, which way and by how much will the conclusion shift', is the evidence of meeting this week's standard.

**串連 1（化學滲透耦合 Chemiosmotic coupling）**：機制的核心是「電子傳遞鏈把質子泵到膜間隙形成質子動力勢，質子經 ATP 合成酶回流時驅動 ADP 磷酸化；能量先存成梯度、再兌現為 ATP」。它給出的可核查數字是「質子動力勢約 200 mV；每合成 1 ATP 約需 3–4 個質子經合成酶加磷酸轉運」。
在應用上它支撐「設計粒線體靶向藥物、解偶聯劑與人工光合膜；評估藥物粒線體毒性」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：膜漏質子或解偶聯蛋白活化時梯度被浪費，P/O 比值下降，模型高估產量。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

Link 1 (chemiosmotic coupling): the core of the mechanism is 'the electron transport chain pumps protons into the intermembrane space to form the proton-motive force, and as protons flow back through ATP synthase they drive ADP phosphorylation; energy is first stored as a gradient and then cashed out as ATP'. The verifiable numbers it gives are 'proton-motive force about 200 mV; about 3-4 protons through the synthase plus phosphate transport per ATP synthesised'. In application it supports 'designing mitochondria-targeted drugs, uncouplers and artificial photosynthetic membranes; assessing drug mitochondrial toxicity'. When revising, recalculate that number by hand and write down its most fragile assumption: when the membrane leaks protons or uncoupling proteins are activated, the gradient is wasted, the P/O ratio falls, and the model overestimates yield. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than reciting the conclusion, and is exactly where understanding and memory part ways.

**串連 2（氧化還原階梯 Redox ladder）**：機制的核心是「電子由 NADH（E°′ 約 −320 mV）逐級落向 O2（約 +820 mV），總落差約 1.14 V，分段釋放避免一次燒掉」。它給出的可核查數字是「每對電子落差 1.14 V 對應 ΔG 約 −220 kJ/mol，足以合成約 2.5 ATP」。
在應用上它支撐「氧感測器與呼吸測量儀的校準原理；缺氧組織工程支架的氧供應估算」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：載體電位隨底物濃度與 pH 移動，標準電位只給方向不給精確速率。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

Link 2 (redox ladder): the core of the mechanism is 'electrons fall stepwise from NADH (E°' about -320 mV) to O2 (about +820 mV), a total drop of about 1.14 V, released in stages to avoid burning it all at once'. The verifiable numbers it gives are 'a drop of 1.14 V per pair of electrons corresponds to a ΔG of about -220 kJ/mol, enough to synthesise about 2.5 ATP'. In application it supports 'the calibration principle of oxygen sensors and respirometers; estimating oxygen supply for hypoxic tissue-engineering scaffolds'. When revising, recalculate that number by hand and write down its most fragile assumption: carrier potentials shift with substrate concentration and pH, so standard potentials give direction, not exact rates. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than reciting the conclusion, and is exactly where understanding and memory part ways.

**串連 3（檸檬酸循環是代謝十字路口 TCA hub）**：機制的核心是「乙醯輔酶 A 與草醯乙酸縮合，經兩次脫羧與四次氧化產出 3 NADH、1 FADH2、1 GTP 並再生草醯乙酸」。它給出的可核查數字是「每圈淨產 10 ATP 當量（3×2.5＋1.5＋1）；葡萄糖兩圈共 20」。
在應用上它支撐「代謝工程與腫瘤代謝藥物；同位素示蹤 flux 分析的模型骨架」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：循環需要草醯乙酸補充（anaplerosis）；中間物被抽走做合成時產量不再是 10。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

Link 3 (the citric acid cycle as a metabolic crossroads, TCA hub): the core of the mechanism is 'acetyl-CoA condenses with oxaloacetate, and through two decarboxylations and four oxidations produces 3 NADH, 1 FADH2 and 1 GTP while regenerating oxaloacetate'. The verifiable numbers it gives are 'each turn nets 10 ATP equivalents (3x2.5+1.5+1); two turns from glucose give 20 in total'. In application it supports 'metabolic engineering and tumour-metabolism drugs; the model skeleton for isotope-tracer flux analysis'. When revising, recalculate that number by hand and write down its most fragile assumption: the cycle needs oxaloacetate replenishment (anaplerosis); when intermediates are drawn off for synthesis, the yield is no longer 10. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than reciting the conclusion, and is exactly where understanding and memory part ways.

**串連 4（能量荷與 AMPK 恆定 Energy charge and AMPK）**：機制的核心是「AMP/ATP 比值上升時 AMPK 被活化，關閉合成代謝、開啟分解代謝，把能量荷拉回約 0.85–0.95」。它給出的可核查數字是「能量荷健康細胞約 0.9；AMP 對 ATP 變化極敏感，ATP 跌 10% 可使 AMP 升數倍」。
在應用上它支撐「糖尿病藥物二甲雙胍的作用機制之一；運動生理與代謝疾病裝置監測」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：AMPK 不是唯一感測器，mTOR 與鈣訊號會改寫其決策。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

Link 4 (energy charge and AMPK homeostasis): the core of the mechanism is 'when the AMP/ATP ratio rises, AMPK is activated, switching off anabolic metabolism and switching on catabolic metabolism, pulling the energy charge back to about 0.85-0.95'. The verifiable numbers it gives are 'the energy charge of a healthy cell is about 0.9; AMP is extremely sensitive to ATP changes, and a 10% fall in ATP can raise AMP several-fold'. In application it supports 'one mechanism of action of the diabetes drug metformin; exercise physiology and metabolic-disease device monitoring'. When revising, recalculate that number by hand and write down its most fragile assumption: AMPK is not the only sensor; mTOR and calcium signalling can rewrite its decisions. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than reciting the conclusion, and is exactly where understanding and memory part ways.

**串連 5（燃料選擇的經濟學 Fuel economics）**：機制的核心是「脂肪酸每碳產 ATP 高於葡萄糖但需氧更多、速度較慢；葡萄糖可無氧產 ATP，脂肪酸不能」。它給出的可核查數字是「棕櫚酸淨 106 ATP、每碳 6.6；葡萄糖 32 ATP、每碳 5.3」。
在應用上它支撐「營養輸注配方、人工心臟與缺血組織的燃料策略」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：每碳比較忽略氧成本與反應速度，缺氧時結論反轉。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

Link 5 (the economics of fuel choice, fuel economics): the core of the mechanism is 'fatty acids yield more ATP per carbon than glucose but need more oxygen and are slower; glucose can produce ATP anaerobically, fatty acids cannot'. The verifiable numbers it gives are 'palmitate nets 106 ATP, 6.6 per carbon; glucose gives 32 ATP, 5.3 per carbon'. In application it supports 'nutritional infusion formulations, and fuel strategies for artificial hearts and ischaemic tissue'. When revising, recalculate that number by hand and write down its most fragile assumption: the per-carbon comparison ignores oxygen cost and reaction speed, and under hypoxia the conclusion reverses. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than reciting the conclusion, and is exactly where understanding and memory part ways.

### 七日複習排程 Seven-day review plan

| 日 | 任務 | 產出 |
|---|---|---|
| 1 | 重讀五個心智模型 | 每個模型一句話加一個數字 |
| 2 | 三個根本分歧各寫正反論點 | 每方最強論點各三行 |
| 3 | 限時做深度問題 1–5 | 完整計算連單位 |
| 4 | 限時做深度問題 6–10 | 完整計算連單位 |
| 5 | 對照詳解訂正 | 錯誤分類表：概念／單位／算術 |
| 6 | 重做 Deep Dive 例題並改一個常數 | 敏感度分析短段 |
| 7 | 模擬口頭講解十分鐘 | 不看教材講完整條因果鏈 |

錯誤分類比錯誤數量更重要：概念錯誤要回心智模型，單位錯誤要建立檢查清單，算術錯誤要放慢並分行書寫。
把三類錯誤分別統計，你會發現自己的弱點通常集中在一類，針對性修正一週的收益高於盲目刷題一個月。

Error classification matters more than error count: conceptual errors send you back to the mental models, unit errors call for a checking list, and arithmetic errors call for slowing down and writing line by line. Tally the three error types separately and you will find your weakness usually concentrates in one type; a week of targeted correction yields more than a month of blind drilling.

## 本週收尾 Checklist

- [ ] 四題結論數字先行，P/O 假設明示
  All four questions lead with the concluding numbers, with P/O assumptions stated.
- [ ] 棕櫚酸已扣活化成本 2
  Palmitate has had the activation cost of 2 deducted.
- [ ] 氰化物寫明複合體 IV 與血紅素 a3
  Cyanide is stated as complex IV and haem a3.
- [ ] AMPK 上游 LKB1 與下游效應各舉二例
  AMPK's upstream LKB1 and downstream effects are each given two examples.
- [ ] 方程式配平、單位齊全
  Equations are balanced and units are complete.

## References 參考文獻

- Mitchell 1961, Coupling of phosphorylation to electron and hydrogen transfer by a chemiosmotic type of mechanism, Nature 191, 144–148
- Krebs 1937, The role of citric acid in intermediate metabolism in animal tissues, Enzymologia 4, 148–156
- Hardie 1998, The AMP-activated protein kinase, Biochimica et Biophysica Acta 1366, 1–12
- Nelson and Cox 2021, Lehninger Principles of Biochemistry, 8th edition, Macmillan
- Chance 1955, Spectrophotometry of intracellular respiratory pigments, Science 120, 767-775
- Carling 1987, Purification and characterization of the AMP-activated protein kinase, FEBS Letters 223, 217-222
- Warburg 1956, On the origin of cancer cells, Science 123, 309-314

