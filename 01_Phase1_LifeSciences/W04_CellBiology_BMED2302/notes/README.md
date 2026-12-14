# Week 4 Notes — Cell Biology & Tissue Structure (BMED2302)

> **週次 Week**: Week 4（BMED2302）　|　**檔案用途 File purpose**: 學習筆記 Notes：細胞結構、膜轉運、骨架與訊號傳導　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)
> Week: Week 4 (BMED2302) | File purpose: study notes on cell structure, membrane transport, the cytoskeleton, and signal transduction | Language: bilingual (Traditional Chinese + English)

## 本週定位與學習目標 Overview and Learning Objectives

本週筆記圍繞一個問題：細胞如何在約十微米的尺度裡，同時做到分隔、運輸、支撐與通訊。答案是膜、區室、骨架與訊號四套系統互相咬合。原文筆記已有流動鑲嵌、區室化、骨架、轉運與訊號五個模型，本版保留其正確事實並修正幾處錯誤：Hodgkin 與 Huxley 的定量膜電流論文是 1952 年而非 1939 年（1939 年是他們首次記錄魷魚巨軸突內電位）；肌動蛋白絲有明確極性（倒刺端與尖端），並非「沒有明顯極性」；粒線體內膜蛋白含量高但「80%」應視為近似上限而非定值。

This week's notes revolve around one question: how does a cell, at a scale of about ten micrometres, simultaneously achieve separation, transport, support, and communication? The answer is that four systems—membrane, compartments, cytoskeleton, and signalling—interlock with one another. The original notes already contained five models, of fluid mosaic, compartmentalization, cytoskeleton, transport, and signalling; this edition retains their correct facts and corrects several errors: Hodgkin and Huxley's quantitative paper on membrane current is from 1952, not 1939 (1939 was when they first recorded the internal potential of the squid giant axon); actin filaments have clear polarity (barbed end and pointed end) and do not have "no obvious polarity"; and although the mitochondrial inner membrane is high in protein, "80%" should be regarded as an approximate upper limit rather than a fixed value.

Cell biology for engineers is systems design at the micrometre scale: membranes separate, compartments specialise, the cytoskeleton bears load and moves cargo, and signalling cascades amplify. Every drug-delivery, biosensor and tissue-engineering decision this term traces back to these four systems.

完成本份教材後，你應該能夠：

After completing this material, you should be able to:

1. 描述流動鑲嵌模型與膜蛋白側向擴散的量測方法
   Describe the fluid mosaic model and methods for measuring lateral diffusion of membrane proteins.
2. 用 Fick 定律與 Nernst 方程計算通量與平衡電位
   Use Fick's law and the Nernst equation to calculate flux and equilibrium potential.
3. 比較三種骨架纖維的直徑、極性與馬達蛋白
   Compare the diameters, polarity, and motor proteins of the three cytoskeletal filaments.
4. 追蹤蛋白由核糖體到溶酶體的分揀路徑
   Trace the sorting pathway of a protein from ribosome to lysosome.
5. 解釋 cAMP 第二信使的合成、放大與終止
   Explain the synthesis, amplification, and termination of the cAMP second messenger.

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

Suggested way to read: first read the mental models to build intuition, then do the deep questions, and only at the end compare with the worked solutions; skipping the derivations and memorising answers directly will fail as soon as the examination changes the numbers.

## 術語對照表 Bilingual Glossary

| 中文術語 | English term | 一句定義 One-line definition |
|---|---|---|
| 流動鑲嵌模型 | fluid mosaic model | 膜為二維液體、蛋白如島嶼漂浮 |
| 磷脂雙層 | phospholipid bilayer | 疏水尾相對的雙層膜骨架 |
| 區室化 | compartmentalization | 膜包圍的功能分區 |
| 細胞骨架 | cytoskeleton | 微管、微絲、中間纖維網絡 |
| 被動轉運 | passive transport | 順梯度不耗 ATP 的跨膜移動 |
| 主動轉運 | active transport | 逆梯度耗能的跨膜移動 |
| 胞吞作用 | endocytosis | 膜內陷攝入胞外物質 |
| 受體介導胞吞 | receptor-mediated endocytosis | 受體集中配體後內陷攝入 |
| 第二信使 | second messenger | 細胞內放大訊號的小分子 |
| 靜息膜電位 | resting membrane potential | 靜息時膜內外電位差約 −70 mV |
| 糖萼 | glycocalyx | 細胞表面碳水化合物層 |
| 核孔複合體 | nuclear pore complex | 核膜上的選擇性通道 |

## 5 個核心心智模型 Five Core Mental Models

心智模型不是口號，而是專家用來預測與除錯的壓縮版理論：每個模型都標明提出者與年份、運作機制、
在生物醫學工程的應用，以及可核查的具體數字。數字是模型的「指紋」，記住數量級比記住小數位重要。

Mental models are not slogans but compressed theories that experts use to predict and to debug: each model states its proposer and year, its operating mechanism, its application in biomedical engineering, and checkable concrete numbers. The numbers are the model's "fingerprint"; remembering the order of magnitude matters more than remembering decimal places.

### 心智模型 1：流動鑲嵌模型 Fluid mosaic

- **學者與年份 Scholar and year**：Singer 1972 與 Nicolson 1972 提出流動鑲嵌模型
  Scholar and year: Singer 1972 and Nicolson 1972 proposed the fluid mosaic model.
- **機制 Mechanism**：磷脂雙層是二維液體，整合蛋白如冰山漂浮；膽固醇調節流動性，糖鏈朝外形成糖萼
  Mechanism: The phospholipid bilayer is a two-dimensional liquid and integral proteins float like icebergs; cholesterol regulates fluidity, and sugar chains face outward to form the glycocalyx.
- **BME 應用 Application**：脂質體藥物載體、膜蛋白藥物靶點、生物感測器仿生膜
  BME application: Liposome drug carriers, membrane-protein drug targets, and biomimetic membranes for biosensors.
- **具體數字 Key numbers**：膜厚 7–10 nm；磷脂面積約 0.5 nm²；蛋白佔膜重 40–50%；側向擴散係數約 1 μm²/s 量級（蛋白較慢，約 0.01–0.1）
  Key numbers: Membrane thickness 7–10 nm; phospholipid area about 0.5 nm²; protein 40–50% of membrane weight; lateral diffusion coefficient of the order of about 1 μm²/s (proteins slower, about 0.01–0.1).
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: When facing a new problem, first ask "what direction and what order of magnitude does this model predict", then decide what to measure or calculate; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：脂筏與骨架籬笆使擴散受限，純自由漂浮高估混合速度
  Where it fails: Lipid rafts and the cytoskeletal fence restrict diffusion, so purely free floating overestimates the mixing rate.
- **證據鏈 Evidence chain**：支持「流動鑲嵌模型 Fluid mosaic」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（膜厚 7–10 nm；磷脂面積約 0.5 nm²；蛋白佔膜重 40–50%；側向擴散係數約 1 μm²/s 量級（蛋白較慢，約 0.01–0.1）），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting "the fluid mosaic model" is not a single experiment but a closed loop of measurement, perturbation, and prediction: first measure the key numbers (membrane thickness 7–10 nm; phospholipid area about 0.5 nm²; protein 40–50% of membrane weight; lateral diffusion coefficient of the order of about 1 μm²/s (proteins slower, about 0.01–0.1)), then change one variable to see whether the system moves in the direction the mechanism predicts, and finally validate with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation, or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。脂質體藥物載體、膜蛋白藥物靶點、生物感測器仿生膜 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When translating a model into an engineering specification, write the target value, the allowable deviation, and the method for detecting failure together. For example, do not write only "improve performance"; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as liposome drug carriers, membrane-protein drug targets, and biomimetic membranes for biosensors work precisely because they turn a mechanism into a measurable specification.

### 心智模型 2：區室化 Compartmentalization

- **學者與年份 Scholar and year**：de Duve 1955 發現溶酶體，奠定細胞器功能分工
  Scholar and year: de Duve 1955 discovered the lysosome, establishing the functional division of labour among organelles.
- **機制 Mechanism**：不同膜包區室維持不同 pH 與酶組合：溶酶體 pH 約 4.5–5、粒線體基質約 7.8、細胞質約 7.2
  Mechanism: Different membrane-bound compartments maintain different pH values and enzyme combinations: lysosomes at pH about 4.5–5, the mitochondrial matrix at about 7.8, and the cytosol at about 7.2.
- **BME 應用 Application**：溶酶體靶向藥物、粒線體疾病治療、pH 響應釋放系統
  BME application: Lysosome-targeted drugs, treatment of mitochondrial disease, and pH-responsive release systems.
- **具體數字 Key numbers**：粒線體內膜摺疊成嵴擴大面積；核孔複合體直徑約 120 nm
  Key numbers: The mitochondrial inner membrane folds into cristae to enlarge its area; the nuclear pore complex is about 120 nm in diameter.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: With a new problem, begin by asking which direction and which order of magnitude the model predicts, and only then decide what to measure or compute; if the outcome departs from the prediction by over tenfold, examine the assumptions rather than suspecting the apparatus first.
- **失效邊界 Where it fails**：區室之間大量囊泡往來，分隔不是靜態牆而是流量平衡
  Where it fails: Large amounts of vesicular traffic pass between compartments, so separation is not a static wall but a balance of fluxes.
- **證據鏈 Evidence chain**：支持「區室化 Compartmentalization」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（粒線體內膜摺疊成嵴擴大面積；核孔複合體直徑約 120 nm），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: Support for "compartmentalization" comes not from one experiment but from a closed loop of measuring, perturbing, and predicting: first obtain the key figures (the mitochondrial inner membrane folds into cristae to enlarge its area; the nuclear pore complex is about 120 nm in diameter), then vary a single variable and check whether the system moves as the mechanism predicts, and lastly test it on fresh data not used in constructing the model. Tagging every paper you read as measurement, perturbation, or prediction will show you at once where the gap in evidence is.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。溶酶體靶向藥物、粒線體疾病治療、pH 響應釋放系統 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: Turning a model into an engineering specification means stating the target, the permitted tolerance, and how failure will be detected, all together. Rather than writing merely "raise performance", specify the measurement conditions, the starting and finishing numbers, and the sensor or assay that will verify them. Uses such as lysosome-targeted drugs, treatment of mitochondrial disease, and pH-responsive release systems succeed exactly because the mechanism has been converted into a measurable specification.

### 心智模型 3：細胞骨架 Cytoskeleton

- **學者與年份 Scholar and year**：Porter 1984 推廣細胞骨架概念與電子顯微鏡證據
  Scholar and year: Porter 1984 promoted the cytoskeleton concept and its electron-microscope evidence.
- **機制 Mechanism**：微管（25 nm）作軌道、肌動蛋白絲（7 nm）作收縮與突起、中間纖維（10 nm）抗拉；馬達蛋白沿軌道運貨
  Mechanism: Microtubules (25 nm) serve as tracks, actin filaments (7 nm) provide contraction and protrusion, and intermediate filaments (10 nm) resist tension; motor proteins carry cargo along the tracks.
- **BME 應用 Application**：細胞力學量測、組織工程支架剛度設計、抗癌遷移藥物
  BME application: Measurement of cell mechanics, stiffness design of tissue-engineering scaffolds, and anticancer anti-migration drugs.
- **具體數字 Key numbers**：微管生長約 1 μm/min 量級；kinesin 向正端、dynein 向負端；myosin 沿肌動蛋白移動
  Key numbers: Microtubule growth of the order of about 1 μm/min; kinesin toward the plus end, dynein toward the minus end; myosin moving along actin.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: On meeting a new question, ask first what direction and scale this model predicts, then choose what to measure or calculate; a result more than an order of magnitude from prediction should send you to the assumptions before the instrument.
- **失效邊界 Where it fails**：骨架在活細胞中不斷重組，固定標本的圖像會誤導剛度估計
  Where it fails: The cytoskeleton continually remodels in living cells, so images of fixed specimens mislead stiffness estimates.
- **證據鏈 Evidence chain**：支持「細胞骨架 Cytoskeleton」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（微管生長約 1 μm/min 量級；kinesin 向正端、dynein 向負端；myosin 沿肌動蛋白移動），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting "the cytoskeleton" is not a single experiment but a closed loop of measurement, perturbation, and prediction: first measure the key numbers (microtubule growth of the order of about 1 μm/min; kinesin toward the plus end, dynein toward the minus end; myosin moving along actin), then change one variable to see whether the system moves in the direction the mechanism predicts, and finally validate with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation, or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。細胞力學量測、組織工程支架剛度設計、抗癌遷移藥物 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When translating a model into an engineering specification, write the target value, the allowable deviation, and the method for detecting failure together. For example, do not write only "improve performance"; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as measurement of cell mechanics, stiffness design of tissue-engineering scaffolds, and anticancer anti-migration drugs work precisely because they turn a mechanism into a measurable specification.

### 心智模型 4：膜轉運 Membrane transport

- **學者與年份 Scholar and year**：Skou 1957 發現 Na/K-ATPase，1997 年獲諾貝爾化學獎
  Scholar and year: Skou 1957 discovered Na/K-ATPase and received the Nobel Prize in Chemistry in 1997.
- **機制 Mechanism**：通道以 10⁶–10⁸ 離子/秒順梯度放行；泵以每秒約 100 次循環、每 ATP 送出 3 Na 換入 2 K 逆梯度工作
  Mechanism: Channels let through 10⁶–10⁸ ions per second down the gradient; pumps work against the gradient at about 100 cycles per second, exporting 3 Na and importing 2 K per ATP.
- **BME 應用 Application**：離子通道藥物、血腦屏障穿越設計、透析膜與人工腎
  BME application: Ion-channel drugs, design for crossing the blood–brain barrier, and dialysis membranes and artificial kidneys.
- **具體數字 Key numbers**：靜息電位約 −70 mV；細胞內 K 約 140 mM、Na 約 12 mM；胞外 Na 約 145 mM
  Key numbers: Resting potential about −70 mV; intracellular K about 140 mM and Na about 12 mM; extracellular Na about 145 mM.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: For any new problem, first ask "in what direction, and at what order of magnitude, does the model predict an effect", then decide on measurement or calculation; if the result is over tenfold away from prediction, check assumptions before questioning the equipment.
- **失效邊界 Where it fails**：通道與泵的速率受電壓、磷酸化與膜張力調節，非常數
  Where it fails: Channel and pump rates are regulated by voltage, phosphorylation, and membrane tension and are not constants.
- **證據鏈 Evidence chain**：支持「膜轉運 Membrane transport」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（靜息電位約 −70 mV；細胞內 K 約 140 mM、Na 約 12 mM；胞外 Na 約 145 mM），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: Support for "membrane transport" comes not from one experiment but from a closed loop of measuring, perturbing, and predicting: first obtain the key figures (resting potential about −70 mV; intracellular K about 140 mM and Na about 12 mM; extracellular Na about 145 mM), then vary a single variable and check whether the system moves as the mechanism predicts, and lastly test it on fresh data not used in constructing the model. Tagging every paper you read as measurement, perturbation, or prediction will show you at once where the gap in evidence is.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。離子通道藥物、血腦屏障穿越設計、透析膜與人工腎 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: Turning a model into an engineering specification means stating the target, the permitted tolerance, and how failure will be detected, all together. Rather than writing merely "raise performance", specify the measurement conditions, the starting and finishing numbers, and the sensor or assay that will verify them. Uses such as ion-channel drugs, design for crossing the blood–brain barrier, and dialysis membranes and artificial kidneys succeed exactly because the mechanism has been converted into a measurable specification.

### 心智模型 5：訊號傳導與第二信使 Signalling

- **學者與年份 Scholar and year**：Sutherland 1958 與 Rall 1958 確立 cAMP 為第二信使
  Scholar and year: Sutherland 1958 and Rall 1958 established cAMP as a second messenger.
- **機制 Mechanism**：受體活化腺苷酸環化酶產 cAMP，逐級激酶放大：一分子激素可最終活化上萬效應分子
  Mechanism: The receptor activates adenylyl cyclase to produce cAMP, with stepwise kinase amplification: one hormone molecule can ultimately activate tens of thousands of effector molecules.
- **BME 應用 Application**：GPCR 藥物（約三分之一上市藥物靶點）、酪氨酸激酶抑制劑如 imatinib
  BME application: GPCR drugs (targets of about one third of marketed drugs) and tyrosine kinase inhibitors such as imatinib.
- **具體數字 Key numbers**：人類 GPCR 約 800 個基因；放大倍數可達 10⁴–10⁶
  Key numbers: About 800 human GPCR genes; amplification can reach 10⁴–10⁶.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: When a new problem arises, first ask what direction and order of magnitude the model predicts, and then decide what to measure or calculate; if the result deviates by more than an order of magnitude, inspect the assumptions before blaming the instrument.
- **失效邊界 Where it fails**：放大同時放大噪聲，細胞靠負反饋與去敏感化壓制
  Where it fails: Amplification also amplifies noise, and the cell suppresses it through negative feedback and desensitisation.
- **證據鏈 Evidence chain**：支持「訊號傳導與第二信使 Signalling」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（人類 GPCR 約 800 個基因；放大倍數可達 10⁴–10⁶），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting "signalling and second messengers" is not a single experiment but a closed loop of measurement, perturbation, and prediction: first measure the key numbers (about 800 human GPCR genes; amplification can reach 10⁴–10⁶), then change one variable to see whether the system moves in the direction the mechanism predicts, and finally validate with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation, or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。GPCR 藥物（約三分之一上市藥物靶點）、酪氨酸激酶抑制劑如 imatinib 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When translating a model into an engineering specification, write the target value, the allowable deviation, and the method for detecting failure together. For example, do not write only "improve performance"; state under what measurement conditions, from which number to which number, and with what sensing or assay it will be confirmed. Applications such as GPCR drugs (targets of about one third of marketed drugs) and tyrosine kinase inhibitors such as imatinib work precisely because they turn a mechanism into a measurable specification.

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

A disagreement is not a vote on who is right and who is wrong, but different readings of the same body of evidence under different assumptions. Each disagreement gives the strongest argument on each side and what new evidence could genuinely advance the debate—this is the watershed between research thinking and memorisation thinking.

### 根本分歧 1：膜蛋白擴散：自由漂浮還是籬笆受限

- **甲方的最強論點 Position A, strongest form**：流動鑲嵌原版預測自由側向擴散，FRAP 量到整體恢復支持流動性
  Position A, strongest form: The original fluid mosaic predicts free lateral diffusion, and the bulk recovery measured by FRAP supports fluidity.
- **乙方的最強論點 Position B, strongest form**：單粒子追蹤顯示蛋白在約 40–300 nm 區間內跳躍式移動，受肌動蛋白籬笆與錨定蛋白限制
  Position B, strongest form: Single-particle tracking shows proteins moving by hopping within compartments of about 40–300 nm, restricted by the actin fence and anchoring proteins.
- **關鍵證據 Decisive evidence**：Kusumi 1993 的單粒子追蹤與後續 hop diffusion 量測
  Decisive evidence: The single-particle tracking of Kusumi 1993 and subsequent measurements of hop diffusion.
- **對 BME 的含義 Implication**：藥物靶點在膜上的聚集狀態影響給藥與抗體設計，不能假設均勻分布
  Implication for BME: The clustering state of a drug target in the membrane affects dosing and antibody design, so uniform distribution cannot be assumed.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  Do not stop after writing "both sides have a point"; state under what conditions Position A prevails and under what conditions Position B prevails, and give a measurable discriminating indicator.

### 根本分歧 2：胞吞主道：clathrin 還是 caveolae

- **甲方的最強論點 Position A, strongest form**：Pearse 1975 發現 clathrin 包被小泡，是受體介導胞吞主道，速度快、容量大
  Position A, strongest form: Pearse 1975 discovered clathrin-coated vesicles, the main route of receptor-mediated endocytosis, fast and high in capacity.
- **乙方的最強論點 Position B, strongest form**：Rothberg 1992 等顯示 caveolae 介導另一條不經溶酶體的路徑，對毒素與病毒重要
  Position B, strongest form: Rothberg 1992 and others showed that caveolae mediate another route that does not pass through lysosomes, important for toxins and viruses.
- **關鍵證據 Decisive evidence**：不同貨物的攝入動力學與抑制劑敏感性對照
  Decisive evidence: Comparison of uptake kinetics and inhibitor sensitivity for different cargoes.
- **對 BME 的含義 Implication**：奈米藥物選哪條路決定它進溶酶體被分解還是繞過去，粒徑與表面化學是開關
  Implication for BME: Which route a nanomedicine takes decides whether it enters the lysosome and is degraded or bypasses it; particle size and surface chemistry are the switch.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  Do not end with "both sides are reasonable"; indicate the conditions under which A has the advantage and those under which B does, and provide a measurable criterion for telling them apart.

### 根本分歧 3：粒線體起源：內共生還是內生

- **甲方的最強論點 Position A, strongest form**：Margulis 1967 主張粒線體源於內共生 α-變形菌：雙層膜、環形 DNA、70S 核糖體皆支持
  Position A, strongest form: Margulis 1967 argued that mitochondria originated from endosymbiotic α-proteobacteria: the double membrane, circular DNA, and 70S ribosomes all support this.
- **乙方的最強論點 Position B, strongest form**：少數理論主張內膜系統內生演化，但基因組系統發生分析強烈支持細菌起源
  Position B, strongest form: A minority of theories propose autogenous evolution from the endomembrane system, but genomic phylogenetic analysis strongly supports a bacterial origin.
- **關鍵證據 Decisive evidence**：粒線體基因與 α-變形菌的序列親緣；大多數粒線體蛋白已轉移至核基因組
  Decisive evidence: The sequence relatedness of mitochondrial genes to α-proteobacteria; most mitochondrial proteins have been transferred to the nuclear genome.
- **對 BME 的含義 Implication**：抗生素對粒線體核糖體的交叉毒性、粒線體置換療法的倫理與設計都源於此
  Implication for BME: Cross-toxicity of antibiotics toward mitochondrial ribosomes, and the ethics and design of mitochondrial replacement therapy, both stem from this.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  Writing "there is merit on both sides" is not enough; specify when Position A wins, when Position B wins, and what measurable indicator discriminates between them.

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

Answer independently first, writing down numbers and units, and only then look at the worked solutions that follow. Every question deliberately demands a calculation or a design judgement, because purely qualitative statements cannot expose gaps in understanding.

1. 膜流動性為何對功能至關重要？流動性改變如何影響訊號與轉運？
   Why is membrane fluidity essential to function? How does a change in fluidity affect signalling and transport?
2. 分子在半徑 10 μm 細胞內擴散橫越需 1 秒，半徑 20 μm 時需多久？用 t 正比 r² 計算。
   A molecule takes 1 second to diffuse across a cell of radius 10 μm; how long at a radius of 20 μm? Calculate using t proportional to r².
3. Na/K-ATPase 每 ATP 淨輸出一個正電荷，如何建立靜息膜電位？給出 Nernst 計算。
   The Na/K-ATPase exports a net one positive charge per ATP; how does it establish the resting membrane potential? Give the Nernst calculation.
4. 比較受體介導胞吞與吞噬作用的機制與效率。
   Compare the mechanisms and efficiencies of receptor-mediated endocytosis and phagocytosis.
5. 為何多數口服藥物設計成脂溶性？用分配係數與 Fick 定律說明。
   Why are most oral drugs designed to be lipid-soluble? Explain using the partition coefficient and Fick's law.
6. 組織滲透壓升高時細胞如何應對？計算 300 mOsm 升至 360 mOsm 的體積變化。
   How does a cell respond when tissue osmotic pressure rises? Calculate the volume change from 300 mOsm to 360 mOsm.
7. 比較微管與肌動蛋白絲的組裝動力學與極性（注意：兩者都有極性）。
   Compare the assembly dynamics and polarity of microtubules and actin filaments (note: both have polarity).
8. 追蹤溶酶體酶由核糖體到溶酶體的分揀路徑，標出 mannose-6-phosphate 標記在哪一步加上。
   Trace the sorting pathway of a lysosomal enzyme from ribosome to lysosome, marking at which step the mannose-6-phosphate tag is added.
9. 說明 cAMP 的合成、放大與降解，並計算三級各放大 100 倍的總放大。
   Explain the synthesis, amplification, and degradation of cAMP, and calculate the total amplification of three stages each amplifying 100-fold.
10. 設計實驗量測紅血球膜流動性，寫出方法、對照與判讀。
   Design an experiment to measure red-blood-cell membrane fluidity, giving the method, controls, and interpretation.

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$J=-D\frac{dC}{dx}$$

- **變量定義 Variables**：J 通量（mol/m²/s）；D 擴散係數（m²/s）；dC/dx 濃度梯度
  Variables: J is flux (mol/m²/s); D is the diffusion coefficient (m²/s); dC/dx is the concentration gradient.
- **數字例 Worked numbers**：D=10⁻⁹ m²/s、梯度 1 mol/m⁴ 時 J=10⁻⁹ mol/m²/s，顯示擴散在微米尺度快、毫米尺度慢
  Worked numbers: With D = 10⁻⁹ m²/s and a gradient of 1 mol/m⁴, J = 10⁻⁹ mol/m²/s, showing that diffusion is fast at the micrometre scale and slow at the millimetre scale.

### 方程 2

$$E_K=\frac{RT}{F}\ln\frac{[K^+]_{out}}{[K^+]_{in}}\approx 61.5\log_{10}\frac{5}{140}\approx -89\ \mathrm{mV}$$

- **變量定義 Variables**：E_K 鉀平衡電位；R、T、F 為常數；37 °C 時每十倍濃度差約 61.5 mV
  Variables: E_K is the potassium equilibrium potential; R, T, and F are constants; at 37 °C each tenfold concentration difference gives about 61.5 mV.
- **數字例 Worked numbers**：胞外 K 5 mM、胞內 140 mM 得 −89 mV；靜息電位 −70 mV 較正，因 Na 漏電導拉向其平衡電位 +60 mV
  Worked numbers: Extracellular K of 5 mM and intracellular 140 mM give −89 mV; the resting potential of −70 mV is more positive because Na leak conductance pulls it toward its equilibrium potential of +60 mV.

### 方程 3

$$\Pi=iCRT$$

- **變量定義 Variables**：Π 滲透壓；i 解離因子；C 莫耳濃度；R、T 常數
  Variables: Π is osmotic pressure; i is the dissociation factor; C is molar concentration; R and T are constants.
- **數字例 Worked numbers**：0.3 Osm、310 K 時 Π≈0.3×0.0821×310≈7.6 atm，細胞靠等滲環境與泵漏平衡維持體積
  Worked numbers: At 0.3 Osm and 310 K, Π ≈ 0.3 × 0.0821 × 310 ≈ 7.6 atm; cells maintain volume through an isotonic environment and pump–leak balance.

### 方程 4

$$t\approx\frac{r^2}{6D}$$

- **變量定義 Variables**：t 三維擴散橫越時間；r 距離；D 擴散係數
  Variables: t is the time to diffuse across in three dimensions; r is distance; D is the diffusion coefficient.
- **數字例 Worked numbers**：蛋白 D=10 μm²/s、r=10 μm 時 t≈1.7 s；r 加倍 t 變四倍，約 6.7 s
  Worked numbers: For a protein with D = 10 μm²/s and r = 10 μm, t ≈ 1.7 s; doubling r quadruples t, to about 6.7 s.

## Deep Dive 1–5 深度專題

### Deep Dive 1：Na/K-ATPase 細胞離子泵

**中文講解**：每循環水解 1 ATP、送出 3 Na、換入 2 K，淨輸出正電荷且維持滲透平衡。強心苷類藥物抑制此泵，提高胞內 Na、間接升高 Ca 而增強心肌收縮，治療窗窄。

**Explanation**: Each cycle hydrolyses 1 ATP, exports 3 Na, and imports 2 K, giving a net export of positive charge and maintaining osmotic balance. Cardiac glycosides inhibit this pump, raising intracellular Na and indirectly raising Ca so as to strengthen myocardial contraction, with a narrow therapeutic window.

**English**：The pump exports three sodium ions and imports two potassium ions per ATP, maintaining gradients that power secondary transport and excitability.

**推導或例題 Derivation / worked example**：泵每秒約 100 循環，細胞膜上約 10⁶ 個泵時每秒送出 3×10⁸ Na；與通道漏入平衡，靜息耗能約佔細胞 ATP 預算的兩至三成，神經元更高。

**Derivation / worked example**: The pump cycles about 100 times per second; with about 10⁶ pumps in the cell membrane it exports 3×10⁸ Na per second. Balanced against channel leak inward, resting energy use accounts for about two to three tenths of the cell's ATP budget, and more in neurons.

**真實案例 Real case**：地高辛中毒時高血鉀與心律不整並存，正是泵被過度抑制的臨床簽名。

**Real case**: In digoxin poisoning, hyperkalaemia and arrhythmia coexist—precisely the clinical signature of excessive pump inhibition.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Close the textbook and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation paragraph rather than the concluding sentence.

**常見誤解 Common misconception**：讀「Na/K-ATPase 細胞離子泵」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: When reading "the Na/K-ATPase cellular ion pump", the most common errors are mistaking correlation for causation, taking an average as the value for every individual, or transferring numbers obtained under ideal model conditions directly to clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size, or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; getting the direction right but being off by a factor of ten is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Compare this topic with the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to write down the falsifying condition in advance is real understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result, and judge whether the conclusion still holds—this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 2：骨架三纖維與力學

**中文講解**：微管抗壓、肌動蛋白抗拉與收縮、中間纖維抗大變形。細胞剛度多在 0.1–10 kPa，遠軟於骨（約 10 GPa）與鈦植入物（約 110 GPa），這是組織工程支架剛度匹配的核心數字。

**Explanation**: Microtubules resist compression, actin provides tension and contraction, and intermediate filaments resist large deformation. Cell stiffness is mostly 0.1–10 kPa, far softer than bone (about 10 GPa) and titanium implants (about 110 GPa); these are the core numbers for stiffness matching in tissue-engineering scaffolds.

**English**：Microtubules resist compression, actin generates tension, intermediate filaments bear large strain; together they set cell stiffness in the kilopascal range.

**推導或例題 Derivation / worked example**：肌動蛋白絲直徑 7 nm、微管 25 nm、中間纖維 10 nm；紫杉醇穩定微管阻止分裂，秋水仙素促解聚，兩者相反機制同為抗癌或抗痛風藥。

**Derivation / worked example**: Actin filaments are 7 nm in diameter, microtubules 25 nm, and intermediate filaments 10 nm; paclitaxel stabilises microtubules and prevents division, whereas colchicine promotes depolymerisation—opposite mechanisms that both serve as anticancer or antigout drugs.

**真實案例 Real case**：lamin 突變致早衰症，顯示中間纖維缺陷如何使核膜脆弱。

**Real case**: Lamin mutations cause progeria, showing how an intermediate-filament defect makes the nuclear envelope fragile.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: With the book closed, give in a single sentence the input, output, and weakest assumption of this topic; if that fails, go back to the derivation, not to the conclusion.

**常見誤解 Common misconception**：讀「骨架三纖維與力學」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: The errors most often made with "the three cytoskeletal filaments and mechanics" are treating correlation as causation, treating a mean as every individual's value, and carrying figures from idealised model conditions straight into clinical or experimental settings. Correct this by always quoting the conditions alongside any conclusion—temperature, concentration, sampling rate, sample number, or material batch—because numbers lacking conditions are not comparable. A further misconception is retaining direction alone without magnitude; the right direction but tenfold off counts as wrong in engineering.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Set this topic against the preceding five mental models, noting the model it chiefly rests on and the point at which it modifies that model. Next, devise a counterexample: which experimental outcome would lead you to give up the present explanation? Stating the overturning condition beforehand marks genuine understanding, not retrospective justification. Lastly, double or halve one constant in the derivation, recompute, and decide whether the conclusion survives—this is sensitivity analysis in miniature, and every BME design report ought to include it.

### Deep Dive 3：受體介導胞吞與 LDL

**中文講解**：LDL 受體在 clathrin 包被小凹集中，內陷後在酸性內體釋放 LDL，受體回收再用。一輪約十分鐘，受體可重複使用數百次，效率遠高於非特異攝入。

**Explanation**: LDL receptors concentrate in clathrin-coated pits; after invagination they release LDL in the acidic endosome and the receptors are recycled for reuse. One round takes about ten minutes and a receptor can be reused hundreds of times, far more efficiently than non-specific uptake.

**English**：Receptors concentrate cargo in clathrin-coated pits, release it in acidified endosomes, and recycle, achieving high uptake at low extracellular concentration.

**推導或例題 Derivation / worked example**：包被小泡直徑約 100 nm；家族性高膽固醇血症患者 LDL 受體缺陷，血 LDL 數倍升高，年輕即心肌梗塞。

**Derivation / worked example**: Coated vesicles are about 100 nm in diameter; patients with familial hypercholesterolaemia have defective LDL receptors, blood LDL several-fold elevated, and myocardial infarction while young.

**真實案例 Real case**：Brown 1985 與 Goldstein 1985 因 LDL 受體研究獲諾貝爾獎，並催生他汀類藥物時代。

**Real case**: Brown 1985 and Goldstein 1985 received the Nobel Prize for research on the LDL receptor, which also ushered in the era of statin drugs.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Shut the textbook and summarise this topic's input, output, and most vulnerable assumption in one sentence; if you cannot, reread the worked derivation instead of the final claim.

**常見誤解 Common misconception**：讀「受體介導胞吞與 LDL」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: When reading "receptor-mediated endocytosis and LDL", the most common errors are mistaking correlation for causation, taking an average as the value for every individual, or transferring numbers obtained under ideal model conditions directly to clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size, or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; getting the direction right but being off by a factor of ten is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Compare this topic with the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to write down the falsifying condition in advance is real understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result, and judge whether the conclusion still holds—this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 4：膜電位與 Hodgkin-Huxley

**中文講解**：靜息電位由 K 漏電導主導，動作電位由電壓門控 Na 通道正反饋開啟、K 通道延遲開啟復極。Hodgkin 1952 與 Huxley 1952 的方程至今仍是神經工程模型的骨架。

**Explanation**: The resting potential is dominated by K leak conductance; the action potential arises from positive-feedback opening of voltage-gated Na channels and repolarisation through delayed opening of K channels. The equations of Hodgkin 1952 and Huxley 1952 remain the skeleton of neural-engineering models today.

**English**：Resting potential is set mainly by potassium leak; voltage-gated sodium and potassium channels generate the action potential described quantitatively in 1952.

**推導或例題 Derivation / worked example**：Na 平衡電位約 +60 mV、K 約 −89 mV，動作電位峰值約 +40 mV，未達 Na 平衡因 K 電導已開啟。

**Derivation / worked example**: The Na equilibrium potential is about +60 mV and that of K about −89 mV; the action-potential peak is about +40 mV and does not reach the Na equilibrium because K conductance has already opened.

**真實案例 Real case**：深腦刺激與人工耳蝸的刺激參數設計都建立在此電生理模型上。

**Real case**: Stimulation-parameter design for both deep brain stimulation and cochlear implants is built on this electrophysiological model.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Without looking at the text, state in one sentence what goes into this topic, what comes out, and which assumption is most fragile; if you cannot, revisit the derivation paragraph rather than the concluding line.

**常見誤解 Common misconception**：讀「膜電位與 Hodgkin-Huxley」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: The errors most often made with "membrane potential and Hodgkin–Huxley" are treating correlation as causation, treating a mean as every individual's value, and carrying figures from idealised model conditions straight into clinical or experimental settings. Correct this by always quoting the conditions alongside any conclusion—temperature, concentration, sampling rate, sample number, or material batch—because numbers lacking conditions are not comparable. A further misconception is retaining direction alone without magnitude; the right direction but tenfold off counts as wrong in engineering.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Set this topic against the preceding five mental models, noting the model it chiefly rests on and the point at which it modifies that model. Next, devise a counterexample: which experimental outcome would lead you to give up the present explanation? Stating the overturning condition beforehand marks genuine understanding, not retrospective justification. Lastly, double or halve one constant in the derivation, recompute, and decide whether the conclusion survives—this is sensitivity analysis in miniature, and every BME design report ought to include it.

### Deep Dive 5：GPCR 與 cAMP 放大

**中文講解**：腎上腺素結合受體、活化 Gs、腺苷酸環化酶產 cAMP、蛋白激酶 A 磷酸化下游酶。每級放大約百倍，三級即百萬倍，代價是需要磷酸二酯酶與受體去敏感化及時煞車。

**Explanation**: Adrenaline binds the receptor, activates Gs, adenylyl cyclase produces cAMP, and protein kinase A phosphorylates downstream enzymes. Each stage amplifies about a hundredfold, so three stages give a millionfold amplification; the cost is the need for phosphodiesterase and receptor desensitisation to apply the brakes in time.

**English**：One hormone-receptor event can yield millions of product molecules through cascaded amplification, terminated by phosphodiesterases and desensitisation.

**推導或例題 Derivation / worked example**：咖啡因抑制磷酸二酯酶延長 cAMP 訊號；霍亂毒素鎖定 Gs 在活化態，腸細胞持續分泌氯與水致嚴重腹瀉。

**Derivation / worked example**: Caffeine inhibits phosphodiesterase and prolongs the cAMP signal; cholera toxin locks Gs in its active state, so intestinal cells continually secrete chloride and water, causing severe diarrhoea.

**真實案例 Real case**：β 阻斷劑與多數抗精神病藥都靶向 GPCR，顯示此家族的藥理權重。

**Real case**: β-blockers and most antipsychotic drugs target GPCRs, showing the pharmacological weight of this family.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Close the book and put this topic's input, output, and weakest assumption into a single sentence; if that is beyond you, reread the derivation, not the conclusion.

**常見誤解 Common misconception**：讀「GPCR 與 cAMP 放大」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: When reading "GPCRs and cAMP amplification", the most common errors are mistaking correlation for causation, taking an average as the value for every individual, or transferring numbers obtained under ideal model conditions directly to clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size, or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; getting the direction right but being off by a factor of ten is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Compare this topic with the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to write down the falsifying condition in advance is real understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate the result, and judge whether the conclusion still holds—this is the smallest version of sensitivity analysis and something every BME design report should do.

## 筆記整理：組織層級與複習地圖 Notes Organisation

### 由細胞到組織 From cell to tissue

- 上皮組織：極性細胞緊密連接，屏障與分泌；緊密連接決定藥物旁細胞通透。
  Epithelial tissue: polarised cells joined tightly, providing barrier and secretion; tight junctions determine paracellular drug permeability.
- 結締組織：細胞外基質為主，膠原抗拉、彈性蛋白回彈、蛋白聚醣保水。
  Connective tissue: dominated by extracellular matrix, with collagen resisting tension, elastin recoiling, and proteoglycans retaining water.
- 肌肉組織：肌動蛋白與肌球蛋白滑動，骨骼肌、心肌、平滑肌調控各異。
  Muscle tissue: actin and myosin slide past each other, with skeletal, cardiac, and smooth muscle regulated differently.
- 神經組織：神經元傳訊、膠質細胞支援；髓鞘使傳導速度由約 1 m/s 升至可達 100 m/s。
  Nervous tissue: neurons transmit signals and glial cells provide support; myelin raises conduction velocity from about 1 m/s to as much as 100 m/s.

### 筆記使用法

1. 先畫一張細胞圖，把五個模型標在對應位置，講得出每個位置的數字才算懂。
   First draw a cell diagram and mark the five models at their corresponding locations; you understand it only when you can state the number at each location.
2. 每個轉運方式各舉一藥物例子：通道（局部麻醉劑）、泵（地高辛）、載體（葡萄糖轉運蛋白）、胞吞（抗體藥物偶聯物）。
   Give one drug example for each transport mode: channels (local anaesthetics), pumps (digoxin), carriers (glucose transporters), and endocytosis (antibody–drug conjugates).
3. 把原文錯誤更正寫在頁邊：1952 而非 1939、肌動蛋白有極性、蛋白擴散係數分脂質與蛋白兩級。
   Write the corrections to the original errors in the margin: 1952 not 1939, actin has polarity, and protein diffusion coefficients fall into two tiers, lipid and protein.

### 高頻考點

| 考點 | 必背數字 |
|---|---|
| 膜厚 | 7–10 nm |
| 靜息電位 | 約 −70 mV |
| 泵化學計量 | 3 Na 出、2 K 入、1 ATP |
| 纖維直徑 | 微管 25、微絲 7、中間纖維 10 nm |
| 溶酶體 pH | 4.5–5 |

## 圖解總覽 Diagrams（五種不同類型）

### 圖 1：膜結構 flowchart

```mermaid
flowchart LR
 A[胞外空間] --> B[糖萼]
 B --> C[磷脂雙層]
 C --> D[整合蛋白]
 C --> E[膽固醇]
 D --> F[細胞質]
```

### 圖 2：蛋白分揀 sequence

```mermaid
sequenceDiagram
 participant R as 核糖體
 participant E as 內質網
 participant G as 高爾基體
 participant L as 溶酶體
 R->>E: 共轉譯輸入
 E->>G: 囊泡運輸
 G->>L: 甘露糖磷酸標記分揀
```

### 圖 3：膜電位狀態 state

```mermaid
stateDiagram-v2
 [*] --> 靜息
 靜息 --> 去極化: 刺激達閾值
 去極化 --> 復極化: 鈉通道失活
 復極化 --> 過極化
 過極化 --> 靜息
```

### 圖 4：本週複習 gantt

```mermaid
gantt
 title Week4 複習
 dateFormat YYYY-MM-DD
 section 概念
 膜與區室 :a1, 2026-01-12, 2d
 骨架與轉運 :a2, after a1, 2d
 section 計算
 電位與滲透 :a3, after a2, 2d
```

### 圖 5：細胞系統 mindmap

```mermaid
mindmap
 root((細胞))
  膜
   雙層
   通道與泵
  區室
   粒線體
   溶酶體
  骨架
   微管
   肌動蛋白
  訊號
   受體
   第二信使
```

## 詳解 1–10 Worked Solutions

每題先重述要找的量，再列步驟與單位檢查，最後給結論。單位對不上時，答案幾乎必然錯誤——先修單位，再修數字。

For each question, first restate the quantity to be found, then set out the steps and a unit check, and finally give the conclusion. When the units do not match, the answer is almost certainly wrong—fix the units first, then the numbers.

### 詳解 1

**題目重述 Restatement**：膜流動性與功能

**Restatement**: Membrane fluidity and function.

**步驟 Steps**：

**Steps**:

- 流動性使受體聚集、囊泡融合、蛋白構象變化得以進行
  Fluidity allows receptors to cluster, vesicles to fuse, and proteins to change conformation.
- 過硬則訊號複合體組裝慢、轉運蛋白翻轉受阻
  If the membrane is too rigid, signalling complexes assemble slowly and transporter turnover is impeded.
- 膽固醇在高溫限制流動、低溫防止結晶，起緩衝作用
  Cholesterol restricts fluidity at high temperature and prevents crystallisation at low temperature, acting as a buffer.

**結論 Answer**：流動性是膜蛋白工作的物理前提，膽固醇是其恆溫器。

**Answer**: Fluidity is the physical prerequisite for membrane proteins to work, and cholesterol is its thermostat.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the units of the answer in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, first look for a missed conversion or an activation/background subtraction rather than rushing to change the conclusion. Marks lost in examinations and laboratory reports are usually not from conceptual errors but from errors in units, exponents, or the definition of the denominator, and this step catches most of them.

### 詳解 2

**題目重述 Restatement**：擴散時間與半徑

**Restatement**: Diffusion time and radius.

**步驟 Steps**：

**Steps**:

- t 正比 r²，半徑加倍時間四倍
  t is proportional to r², so doubling the radius quadruples the time.
- 10 μm 需 1 s，則 20 μm 需 4 s
  If 10 μm takes 1 s, then 20 μm takes 4 s.
- 這解釋細胞大小上限與循環系統的必要性
  This explains the upper limit on cell size and the necessity of a circulatory system.

**結論 Answer**：4 秒；距離加倍、時間四倍是擴散的鐵律。

**Answer**: 4 seconds; doubling the distance and quadrupling the time is the iron law of diffusion.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write out the answer's units completely and check them against the quantity required; then cross-check the order of magnitude by an independent route, such as per unit, per minute, or as a percentage. When the two routes differ by more than twofold, search first for an omitted conversion or activation/background correction instead of immediately revising the conclusion. In exams and lab reports, most lost marks come not from wrong concepts but from units, exponents, or denominator definitions, and this check intercepts most of those errors.

### 詳解 3

**題目重述 Restatement**：泵與靜息電位

**Restatement**: The pump and the resting potential.

**步驟 Steps**：

**Steps**:

- K 平衡電位約 −89 mV、Na 約 +60 mV
  The K equilibrium potential is about −89 mV and that of Na about +60 mV.
- 靜息膜對 K 通透性最高，電位接近 K 平衡但被 Na 漏拉正
  The resting membrane is most permeable to K, so the potential lies close to the K equilibrium but is pulled positive by Na leak.
- 泵維持濃度梯度並以 3:2 計量直接貢獻數 mV
  The pump maintains the concentration gradients and, through its 3:2 stoichiometry, directly contributes a few mV.

**結論 Answer**：約 −70 mV 由選擇性通透與泵共同建立。

**Answer**: About −70 mV is established jointly by selective permeability and the pump.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: State the units of the result in full and compare them with what the question requires; next, estimate the magnitude by a second route—per unit, per minute, or as a percentage—for cross-checking. If the estimates differ by more than a factor of two, look for a missing conversion or an activation/background subtraction before changing the conclusion. Examination and laboratory-report deductions usually arise from units, powers of ten, or denominator definitions rather than concepts, and this step catches the majority.

### 詳解 4

**題目重述 Restatement**：胞吞與吞噬比較

**Restatement**: Comparison of endocytosis and phagocytosis.

**步驟 Steps**：

**Steps**:

- 受體介導胞吞：100 nm 小泡、特異、高效、可回收受體
  Receptor-mediated endocytosis: 100 nm vesicles, specific, efficient, with recyclable receptors.
- 吞噬：大於 0.5 μm 顆粒、肌動蛋白驅動、免疫清除
  Phagocytosis: particles larger than 0.5 μm, actin-driven, for immune clearance.
- 前者以濃縮機制在低濃度下仍高效攝入
  The former, through its concentrating mechanism, still takes up material efficiently at low concentration.

**結論 Answer**：特異濃縮使受體介導胞吞效率遠高於非特異攝入。

**Answer**: Specific concentration makes receptor-mediated endocytosis far more efficient than non-specific uptake.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Give the answer's units in full and match them to the requested quantity; then use another route, such as per unit, per minute, or percentage, to verify the order of magnitude. A discrepancy greater than twofold should prompt a search for a missed conversion or activation/background subtraction, not an immediate change of conclusion. Most marks lost in examinations and lab reports reflect unit, exponent, or denominator errors rather than conceptual ones, and this step prevents most of them.

### 詳解 5

**題目重述 Restatement**：脂溶性與藥物設計

**Restatement**: Lipid solubility and drug design.

**步驟 Steps**：

**Steps**:

- 膜核心疏水，水溶分子分配係數低、通量小
  The membrane core is hydrophobic, so water-soluble molecules have a low partition coefficient and small flux.
- 通量正比分配係數乘擴散係數除膜厚
  Flux is proportional to the partition coefficient multiplied by the diffusion coefficient and divided by membrane thickness.
- 但過脂溶則水溶性差、易被脂肪組織扣留，需平衡 logP 約 1–3
  Yet excessive lipid solubility means poor water solubility and ready sequestration by adipose tissue, so a logP of about 1–3 must be balanced.

**結論 Answer**：口服藥需在水溶與脂溶之間取平衡，不是越脂溶越好。

**Answer**: An oral drug must balance water solubility against lipid solubility; more lipid-soluble is not always better.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the final units completely and compare them with the quantity demanded; then cross-check the scale by an alternative calculation, for example per unit, per minute, or as a percentage. If the two differ by more than a factor of two, first find any omitted conversion or activation/background correction rather than altering the conclusion. Deductions in exams and experimental reports are mostly for units, exponents, or denominator definitions, not concepts, and this check catches most such slips.

### 詳解 6

**題目重述 Restatement**：高滲與體積變化

**Restatement**: Hypertonicity and volume change.

**步驟 Steps**：

**Steps**:

- 滲透壓 300 升 360 mOsm，細胞失水
  As osmotic pressure rises from 300 to 360 mOsm, the cell loses water.
- 理想滲透計體積比約 300/360＝0.83
  The ideal osmometer volume ratio is about 300/360 = 0.83.
- 細胞以攝入離子與有機滲透質做調節性體積增加
  The cell performs regulatory volume increase by taking up ions and organic osmolytes.

**結論 Answer**：體積先縮至約 83%，再靠溶質累積回復。

**Answer**: The volume first shrinks to about 83%, then recovers through solute accumulation.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Record the answer's units in full against the quantity asked for, and estimate its order of magnitude by another route, such as per unit, per minute, or percentage, as a cross-check. Where the routes differ by over twofold, look first for a missed conversion or activation/background subtraction instead of hastily revising the conclusion. In examinations and laboratory reports, deductions are usually for units, exponents, or the definition of the denominator rather than concepts; this step intercepts most of them.

### 詳解 7

**題目重述 Restatement**：微管與肌動蛋白動力學

**Restatement**: Microtubule and actin-filament dynamics.

**步驟 Steps**：

**Steps**:

- 兩者都有極性：微管正負端、肌動蛋白倒刺端與尖端
  Both have polarity: microtubules have plus and minus ends, and actin filaments have barbed and pointed ends.
- 微管動態不穩定、GTP 帽；肌動蛋白踏車運動、ATP 水解
  Microtubules show dynamic instability with a GTP cap; actin undergoes treadmilling with ATP hydrolysis.
- 生長速率與臨界濃度兩端不同，藥物可分別靶向
  Growth rates and critical concentrations differ between the two ends, and drugs can target them separately.

**結論 Answer**：極性是兩者的共同設計，差別在核苷酸與動態模式。

**Answer**: Polarity is a design common to both; the difference lies in the nucleotide and the mode of dynamics.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Set out the units of the answer fully and compare them with the required quantity; then verify the magnitude by a second route, for instance per unit, per minute, or as a percentage. If the two routes disagree by more than a factor of two, search for a missing conversion or activation/background subtraction before changing the conclusion. Most examination and lab-report marks are lost over units, exponents, or denominator definitions, not concepts, and this check catches the bulk of them.

### 詳解 8

**題目重述 Restatement**：溶酶體酶分揀路徑

**Restatement**: The lysosomal-enzyme sorting pathway.

**步驟 Steps**：

**Steps**:

- 核糖體合成、內質網摺疊
  Synthesis on ribosomes and folding in the endoplasmic reticulum.
- 高爾基體加上 mannose-6-phosphate 標記
  Addition of the mannose-6-phosphate tag in the Golgi apparatus.
- 受體辨識、囊泡送至晚期內體、酸性環境釋放
  Receptor recognition, vesicular delivery to the late endosome, and release in the acidic environment.

**結論 Answer**：標記在高爾基體加上，是分揀的郵遞區號。

**Answer**: The tag is added in the Golgi apparatus and is the postal code for sorting.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the result's units in full and match them against the quantity sought; then cross-check the order of magnitude by another route, such as per unit, per minute, or percentage. A difference of more than twofold means first hunting for an omitted conversion or activation/background correction, not immediately changing the conclusion. Examination and experimental-report deductions are generally for units, exponents, or denominator definitions rather than concepts, and this step catches most of them.

### 詳解 9

**題目重述 Restatement**：cAMP 放大計算

**Restatement**: Calculation of cAMP amplification.

**步驟 Steps**：

**Steps**:

- 腺苷酸環化酶每受體產大量 cAMP
  Adenylyl cyclase produces large amounts of cAMP per receptor.
- 激酶級聯每級約百倍
  Each stage of the kinase cascade amplifies by about a hundredfold.
- 三級總放大 100³＝10⁶
  Total amplification over three stages is 100³ = 10⁶.

**結論 Answer**：百萬倍放大，靠磷酸二酯酶與去磷酸化終止。

**Answer**: A millionfold amplification, terminated by phosphodiesterase and dephosphorylation.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: State the answer's units completely and compare them with the quantity required; next estimate the scale independently, per unit, per minute, or as a percentage, to cross-check it. If the two estimates differ by more than a factor of two, look for a missed conversion or activation/background subtraction before revising the conclusion. Marks in exams and lab reports are usually lost on units, exponents, or denominator definitions rather than concepts, and this step intercepts most such errors.

### 詳解 10

**題目重述 Restatement**：量測紅血球膜流動性

**Restatement**: Measuring red-blood-cell membrane fluidity.

**步驟 Steps**：

**Steps**:

- 螢光探針 DPH 插入膜，量螢光各向異性
  Insert the fluorescent probe DPH into the membrane and measure fluorescence anisotropy.
- 各向異性越低、流動性越高
  The lower the anisotropy, the higher the fluidity.
- 對照：膽固醇增減、溫度梯度、已知流動化劑
  Controls: increasing and decreasing cholesterol, a temperature gradient, and a known fluidising agent.

**結論 Answer**：以 DPH 各向異性量化流動性並設溫度與膽固醇對照。

**Answer**: Quantify fluidity with DPH anisotropy, with temperature and cholesterol controls.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Give the final units in full and check them against the requested quantity; then use a second route, such as per unit, per minute, or percentage, to verify the order of magnitude. When the routes differ by over twofold, first seek a missing conversion or activation/background subtraction rather than changing the conclusion at once. Most deductions in examinations and laboratory reports concern units, exponents, or denominator definitions, not concepts, and this check catches the majority.

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

When revising, do not reread section by section; instead follow a single causal chain: first use the five mental models to predict the system's behaviour, then use the three fundamental disagreements to check which contested assumptions the prediction depends on, then use the calculations in the ten deep questions to turn the prediction into numbers, and finally return to the real cases in the Deep Dives to see how those numbers are rewritten in reality by noise, individual differences, and measurement limits. Being able to walk this whole chain and, at each step, state "if the assumption is wrong, in which direction and by how much will the conclusion be biased" is the evidence that this week's standard has been reached.

**串連 1（流動鑲嵌模型 Fluid mosaic）**：機制的核心是「磷脂雙層是二維液體，整合蛋白如冰山漂浮；膽固醇調節流動性，糖鏈朝外形成糖萼」。它給出的可核查數字是「膜厚 7–10 nm；磷脂面積約 0.5 nm²；蛋白佔膜重 40–50%；側向擴散係數約 1 μm²/s 量級（蛋白較慢，約 0.01–0.1）」。
在應用上它支撐「脂質體藥物載體、膜蛋白藥物靶點、生物感測器仿生膜」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：脂筏與骨架籬笆使擴散受限，純自由漂浮高估混合速度。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 1 (fluid mosaic model)**: The core of the mechanism is that "the phospholipid bilayer is a two-dimensional liquid and integral proteins float like icebergs; cholesterol regulates fluidity, and sugar chains face outward to form the glycocalyx." The checkable numbers it gives are "membrane thickness 7–10 nm; phospholipid area about 0.5 nm²; protein 40–50% of membrane weight; lateral diffusion coefficient of the order of about 1 μm²/s (proteins slower, about 0.01–0.1)." In application it supports "liposome drug carriers, membrane-protein drug targets, and biomimetic membranes for biosensors." When revising, recalculate that number by hand once and write down its most fragile assumption: lipid rafts and the cytoskeletal fence restrict diffusion, so purely free floating overestimates the mixing rate. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion and is exactly where understanding is distinguished from memory.

**串連 2（區室化 Compartmentalization）**：機制的核心是「不同膜包區室維持不同 pH 與酶組合：溶酶體 pH 約 4.5–5、粒線體基質約 7.8、細胞質約 7.2」。它給出的可核查數字是「粒線體內膜摺疊成嵴擴大面積；核孔複合體直徑約 120 nm」。
在應用上它支撐「溶酶體靶向藥物、粒線體疾病治療、pH 響應釋放系統」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：區室之間大量囊泡往來，分隔不是靜態牆而是流量平衡。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 2 (compartmentalization)**: The core of the mechanism is that "different membrane-bound compartments maintain different pH values and enzyme combinations: lysosomes at pH about 4.5–5, the mitochondrial matrix at about 7.8, and the cytosol at about 7.2." The checkable numbers it gives are "the mitochondrial inner membrane folds into cristae to enlarge its area; the nuclear pore complex is about 120 nm in diameter." In application it supports "lysosome-targeted drugs, treatment of mitochondrial disease, and pH-responsive release systems." When revising, recalculate that number by hand once and write down its most fragile assumption: large amounts of vesicular traffic pass between compartments, so separation is not a static wall but a balance of fluxes. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion and is exactly where understanding is distinguished from memory.

**串連 3（細胞骨架 Cytoskeleton）**：機制的核心是「微管（25 nm）作軌道、肌動蛋白絲（7 nm）作收縮與突起、中間纖維（10 nm）抗拉；馬達蛋白沿軌道運貨」。它給出的可核查數字是「微管生長約 1 μm/min 量級；kinesin 向正端、dynein 向負端；myosin 沿肌動蛋白移動」。
在應用上它支撐「細胞力學量測、組織工程支架剛度設計、抗癌遷移藥物」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：骨架在活細胞中不斷重組，固定標本的圖像會誤導剛度估計。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 3 (cytoskeleton)**: The core of the mechanism is that "microtubules (25 nm) serve as tracks, actin filaments (7 nm) provide contraction and protrusion, and intermediate filaments (10 nm) resist tension; motor proteins carry cargo along the tracks." The checkable numbers it gives are "microtubule growth of the order of about 1 μm/min; kinesin toward the plus end, dynein toward the minus end; myosin moving along actin." In application it supports "measurement of cell mechanics, stiffness design of tissue-engineering scaffolds, and anticancer anti-migration drugs." When revising, recalculate that number by hand once and write down its most fragile assumption: the cytoskeleton continually remodels in living cells, so images of fixed specimens mislead stiffness estimates. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion and is exactly where understanding is distinguished from memory.

**串連 4（膜轉運 Membrane transport）**：機制的核心是「通道以 10⁶–10⁸ 離子/秒順梯度放行；泵以每秒約 100 次循環、每 ATP 送出 3 Na 換入 2 K 逆梯度工作」。它給出的可核查數字是「靜息電位約 −70 mV；細胞內 K 約 140 mM、Na 約 12 mM；胞外 Na 約 145 mM」。
在應用上它支撐「離子通道藥物、血腦屏障穿越設計、透析膜與人工腎」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：通道與泵的速率受電壓、磷酸化與膜張力調節，非常數。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 4 (membrane transport)**: The core of the mechanism is that "channels let through 10⁶–10⁸ ions per second down the gradient; pumps work against the gradient at about 100 cycles per second, exporting 3 Na and importing 2 K per ATP." The checkable numbers it gives are "resting potential about −70 mV; intracellular K about 140 mM and Na about 12 mM; extracellular Na about 145 mM." In application it supports "ion-channel drugs, design for crossing the blood–brain barrier, and dialysis membranes and artificial kidneys." When revising, recalculate that number by hand once and write down its most fragile assumption: channel and pump rates are regulated by voltage, phosphorylation, and membrane tension and are not constants. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion and is exactly where understanding is distinguished from memory.

**串連 5（訊號傳導與第二信使 Signalling）**：機制的核心是「受體活化腺苷酸環化酶產 cAMP，逐級激酶放大：一分子激素可最終活化上萬效應分子」。它給出的可核查數字是「人類 GPCR 約 800 個基因；放大倍數可達 10⁴–10⁶」。
在應用上它支撐「GPCR 藥物（約三分之一上市藥物靶點）、酪氨酸激酶抑制劑如 imatinib」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：放大同時放大噪聲，細胞靠負反饋與去敏感化壓制。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 5 (signalling and second messengers)**: The core of the mechanism is that "the receptor activates adenylyl cyclase to produce cAMP, with stepwise kinase amplification: one hormone molecule can ultimately activate tens of thousands of effector molecules." The checkable numbers it gives are "about 800 human GPCR genes; amplification can reach 10⁴–10⁶." In application it supports "GPCR drugs (targets of about one third of marketed drugs) and tyrosine kinase inhibitors such as imatinib." When revising, recalculate that number by hand once and write down its most fragile assumption: amplification also amplifies noise, and the cell suppresses it through negative feedback and desensitisation. If an examination or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion and is exactly where understanding is distinguished from memory.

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

Error classification matters more than the number of errors: conceptual errors require returning to the mental models, unit errors require building a checklist, and arithmetic errors require slowing down and writing line by line. Tally the three kinds of error separately and you will find your weakness usually concentrated in one kind; a week of targeted correction yields more than a month of blindly drilling questions.

## 本週收尾 Checklist

- [ ] 五個模型各能說出學者年份與一個數字
  For each of the five models, be able to state the scholar, the year, and one number.
- [ ] Nernst 與 Fick 計算連單位完成
  Complete the Nernst and Fick calculations with units.
- [ ] 原文三處錯誤已更正並註記
  The three errors in the original text have been corrected and annotated.
- [ ] 蛋白分揀路徑能默寫
  Be able to write out the protein-sorting pathway from memory.
- [ ] cAMP 合成放大終止齊全
  cAMP synthesis, amplification, and termination are all complete.

## References 參考文獻

- Singer 1972 and Nicolson 1972, The fluid mosaic model of the structure of cell membranes, Science 175, 720-731
- Hodgkin 1952 and Huxley 1952, A quantitative description of membrane current and its application to conduction and excitation in nerve, Journal of Physiology 117, 500-544
- Skou 1957, The influence of some cations on an adenosine triphosphatase from peripheral nerves, Biochimica et Biophysica Acta 23, 394-401
- Margulis 1967, On the origin of mitosing cells, Journal of Theoretical Biology 14, 255-274
- Brown 1985 and Goldstein 1985, A receptor-mediated pathway for cholesterol homeostasis, Science 232, 34-47
- Alberts 2022, Molecular Biology of the Cell, 7th edition, W. W. Norton
- Kusumi 1993, Confined lateral diffusion of membrane receptors as studied by single particle tracking, Biophysical Journal 65, 2021-2040

