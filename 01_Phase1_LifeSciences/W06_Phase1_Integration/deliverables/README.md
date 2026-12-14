# Week 6 Deliverables — Phase 1 Integration（第一階段整合交付）

## 本週定位 Overview

本週是 HKU BME Bootcamp Phase 1 Life Sciences 的綜合評估週，涵蓋模擬考試、整合論文、概念圖海報與自我反思四項交付。Phase 1 的五週分別是：W1 Chemistry 化學基礎、W2 Biomolecules 生物分子、W3 Bioenergetics 生物能量學、W4 Cell Biology 細胞生物學、W5 Homeostasis 體內平衡。本週的任務不是再學新知識，而是證明你能把五層知識連成一條因果鏈：原子與水 → 蛋白質與受體 → ATP 與代謝 → 膜運輸與細胞訊號 → 全身回饋調控 → 臨床疾病與生物醫學工程（biomedical engineering, BME）裝置。

This week is the comprehensive assessment week for Phase 1 Life Sciences of the HKU BME Bootcamp, covering four deliverables: a mock exam, an integration essay, a concept map poster, and a self-reflection. The five weeks of Phase 1 are: W1 Chemistry, W2 Biomolecules, W3 Bioenergetics, W4 Cell Biology, and W5 Homeostasis. This week's task is not to learn new knowledge, but to prove that you can connect five layers of knowledge into a single causal chain: atoms and water → proteins and receptors → ATP and metabolism → membrane transport and cell signalling → whole-body feedback regulation → clinical disease and biomedical engineering (BME) devices.


整合（integration）的判準很具體：面對一個病人數值，例如空腹血糖 180 mg/dL，你要能同時用化學（濃度換算）、生物分子（胰島素受體）、能量學（葡萄糖氧化產 ATP）、細胞生物學（GLUT4 轉位）與生理學（負回饋失效）解釋它，並指出工程師可在哪一層介入（感測、演算法、藥物輸送）。只背定義而不能跨層推論，在本週評分中屬於未達標。

The criterion for integration is very concrete: faced with a patient value, for example a fasting glucose of 180 mg/dL, you must be able to explain it simultaneously using chemistry (concentration conversion), biomolecules (the insulin receptor), energetics (ATP production from glucose oxidation), cell biology (GLUT4 translocation), and physiology (failure of negative feedback), and point out at which layer an engineer can intervene (sensing, algorithms, drug delivery). Merely memorising definitions without being able to reason across layers counts as not meeting the standard in this week's assessment.


### 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 體內平衡 | homeostasis | 血糖、血壓的負回饋調控 |
| 胰島素抗性 | insulin resistance | 周邊組織對胰島素反應下降 |
| 代謝症候群 | metabolic syndrome | 肥胖、高血糖、高血壓、血脂異常的組合 |
| 糖化血紅素 | HbA1c | 過去 2–3 個月平均血糖指標 |
| 葡萄糖轉運蛋白 4 | GLUT4 | 胰島素依賴性葡萄糖攝取通道 |
| 氧化磷酸化 | oxidative phosphorylation | 線粒體以質子梯度合成 ATP |
| 受體酪胺酸激酶 | receptor tyrosine kinase | 胰島素受體的訊號方式 |
| 內皮功能障礙 | endothelial dysfunction | 血管內皮一氧化氮下降、發炎上升 |
| 負回饋 | negative feedback | 輸出抑制輸入的調控迴路 |
| 概念圖 | concept map | 海報交付的核心圖形 |
| 評分規準 | rubric | 四項交付的配分標準 |
| 學習歷程檔案 | learning portfolio | W1–W6 成果彙編 |

## 四項交付總覽 Deliverables at a Glance

| 交付 | 內容 | 配分 | 形式 |
|---|---|---|---|
| Deliverable 1 | Phase 1 Mock Exam 模擬考試 | 40 分 | 3 小時自計時，5 節 |
| Deliverable 2 | Integration Essay 整合論文 | 30 分 | 1500–2000 字，至少 5 篇引用 |
| Deliverable 3 | Concept Map Poster 概念圖海報 | 20 分 | A1 或數位等效，PDF + PNG |
| Deliverable 4 | Self-Reflection Report 自我反思 | 10 分 | 500–800 字 |

```mermaid
flowchart TD
    A[W1 化學] --> B[W2 生物分子]
    B --> C[W3 生物能量]
    C --> D[W4 細胞生物]
    D --> E[W5 體內平衡]
    E --> F[W6 整合評估]
    F --> G[模擬考試]
    F --> H[整合論文]
    F --> I[概念海報]
    F --> J[自我反思]
```

## 5 個核心心智模型

### 模型 1：酸鹼是對數尺度，緩衝是化學的回饋（Henderson 1908；Hasselbalch 1917）

機制：pH 是氫離子濃度的負對數，pH 差 1 代表 [H+] 差 10 倍。Henderson 1908 與 Hasselbalch 1917 形式化的 Henderson–Hasselbalch 方程把緩衝液 pH 與弱酸 pKa 及共軛鹼/酸比值連結。血液碳酸氫鹽緩衝系統 pKa 約 6.1，卻能在 pH 7.4 運作，因為肺與腎持續調節 CO2 與 HCO3-，比值維持約 20:1。

Mechanism: pH is the negative logarithm of the hydrogen ion concentration, so a pH difference of 1 represents a 10-fold difference in [H+]. The Henderson–Hasselbalch equation, formalised by Henderson 1908 and Hasselbalch 1917, links the pH of a buffer to the pKa of a weak acid and the ratio of conjugate base to acid. The blood bicarbonate buffer system has a pKa of about 6.1, yet it can operate at pH 7.4 because the lungs and kidneys continuously regulate CO2 and HCO3-, keeping the ratio at about 20:1.

BME 應用：血氣分析儀、透析液配方、組織工程培養基 pH 感測都依賴此模型；pH 電極輸出電壓與 pH 成線性（約 59 mV/pH，25°C），校準錯誤 0.1 pH 即代表 [H+] 誤差約 26%。

BME application: blood gas analysers, dialysate formulation, and pH sensing in tissue-engineering culture media all depend on this model; the output voltage of a pH electrode is linear in pH (about 59 mV/pH at 25°C), and a calibration error of 0.1 pH represents an error of about 26% in [H+].

具體數字：[H+] = 3.2×10^-5 M 時 pH = 4.49；正常動脈血 pH 7.35–7.45，對應 [H+] 僅 35–45 nM，範圍極窄，說明緩衝與器官調控缺一不可。

Concrete numbers: when [H+] = 3.2×10^-5 M, pH = 4.49; normal arterial blood pH is 7.35–7.45, corresponding to [H+] of only 35–45 nM, an extremely narrow range, showing that buffering and organ regulation are both indispensable.


### 模型 2：結構決定功能，結合決定訊號（Fischer 1894；Koshland 1958）

機制：Fischer 1894 的 lock-and-key 模型強調互補形狀，Koshland 1958 的 induced fit 修正為結合時構象改變。胰島素結合受體酪胺酸激酶後自磷酸化，啟動 IRS–PI3K–Akt 路徑，促使 GLUT4 囊泡轉位到細胞膜。受體數量、親和力或下游磷酸化任一環節受損，都表現為胰島素抗性。

Mechanism: Fischer 1894's lock-and-key model emphasised complementary shape, while Koshland 1958's induced fit revised this to a conformational change upon binding. After insulin binds its receptor tyrosine kinase, the receptor autophosphorylates and activates the IRS–PI3K–Akt pathway, prompting GLUT4 vesicles to translocate to the cell membrane. Damage to receptor number, affinity, or downstream phosphorylation at any step manifests as insulin resistance.

BME 應用：連續血糖監測（continuous glucose monitor, CGM）的葡萄糖氧化酶、胰島素幫浦的閉迴路演算法、以及生物感測器的抗體固定化，都建立在特異性結合上；解離常數 Kd 越小結合越強，典型抗體 Kd 可達 10^-9–10^-11 M。

BME application: the glucose oxidase in a continuous glucose monitor (CGM), the closed-loop algorithm of an insulin pump, and antibody immobilisation in biosensors are all built on specific binding; the smaller the dissociation constant Kd, the stronger the binding, and a typical antibody Kd can reach 10^-9–10^-11 M.

具體數字：空腹胰島素約 5–15 μU/mL，餐後可升至 50–100 μU/mL；若受體訊號效率減半，β 細胞須分泌約兩倍胰島素才能維持同等葡萄糖攝取，長期導致高胰島素血症與 β 細胞疲竭。

Concrete numbers: fasting insulin is about 5–15 μU/mL and can rise to 50–100 μU/mL after a meal; if receptor signalling efficiency is halved, β cells must secrete about twice as much insulin to maintain the same glucose uptake, leading over time to hyperinsulinaemia and β-cell exhaustion.


### 模型 3：化學滲透把氧化還原能變成 ATP（Mitchell 1961）

機制：Mitchell 1961 提出 chemiosmotic theory：電子傳遞鏈把質子泵入線粒體膜間隙形成電化學梯度，ATP 合成酶利用質子回流合成 ATP。現代 P/O 比為 NADH 約 2.5、FADH2 約 1.5，一分子葡萄糖完全氧化淨產約 30–32 ATP，而非舊教科書的 36–38。

Mechanism: Mitchell 1961 proposed the chemiosmotic theory: the electron transport chain pumps protons into the mitochondrial intermembrane space to form an electrochemical gradient, and ATP synthase uses proton backflow to synthesise ATP. The modern P/O ratios are about 2.5 for NADH and about 1.5 for FADH2, so complete oxidation of one glucose molecule yields a net of about 30–32 ATP, rather than the 36–38 of older textbooks.

BME 應用：組織工程支架的氧供應設計、人工器官的能量預算、以及缺血再灌注損傷模型，都要計算細胞 ATP 需求與氧輸送；大腦約佔體重 2% 卻消耗約 20% 靜息能量。

BME application: oxygen-supply design for tissue-engineering scaffolds, the energy budget of artificial organs, and models of ischaemia–reperfusion injury all require calculating cellular ATP demand and oxygen delivery; the brain accounts for about 2% of body weight yet consumes about 20% of resting energy.

具體數字：ATP 水解標準自由能 ΔG°' = -30.5 kJ/mol，細胞條件下約 -50 kJ/mol（見 Deep Dive 3 計算）；成人每日 ATP 周轉量約等於體重數量級，約 50–75 kg/day，但池量僅約 250 g，靠不斷再生。

Concrete numbers: the standard free energy of ATP hydrolysis is ΔG°' = -30.5 kJ/mol, and about -50 kJ/mol under cellular conditions (see the calculation in Deep Dive 3); an adult's daily ATP turnover is on the order of body weight, about 50–75 kg/day, but the pool is only about 250 g, sustained by constant regeneration.


### 模型 4：膜是選擇性屏障，電化學梯度是細胞電池（Hodgkin 1952；Huxley 1952）

機制：Hodgkin 1952 與 Huxley 1952 以電壓鉗定量描述動作電位：靜息膜電位約 -70 mV，由 K+ 梯度主導，Na+/K+-ATPase 每水解 1 ATP 泵出 3 Na+、泵入 2 K+。GLUT4、離子通道、鈣訊號都受膜蛋白與梯度控制。

Mechanism: Hodgkin 1952 and Huxley 1952 used the voltage clamp to describe the action potential quantitatively: the resting membrane potential is about -70 mV, dominated by the K+ gradient, and the Na+/K+-ATPase pumps out 3 Na+ and pumps in 2 K+ for every 1 ATP hydrolysed. GLUT4, ion channels, and calcium signalling are all controlled by membrane proteins and gradients.

BME 應用：ECG、EEG、EMG 的訊號源頭都是膜電位變化；心律調節器、神經刺激器與電穿孔（electroporation）設計都需理解閾值與不反應期。Phase 2 的訊號與系統課程直接承接此模型。

BME application: the signal sources of ECG, EEG, and EMG are all changes in membrane potential; the design of pacemakers, neurostimulators, and electroporation all requires understanding thresholds and refractory periods. The Phase 2 signals and systems course follows directly from this model.

具體數字：37°C 時 Nernst 斜率約 61.5 mV/十倍濃度差；細胞內 K+ 約 140 mM、細胞外約 4 mM，EK 約 -95 mV；細胞外 Na+ 約 145 mM、細胞內約 12 mM，ENa 約 +67 mV。

Concrete numbers: at 37°C the Nernst slope is about 61.5 mV per tenfold concentration difference; intracellular K+ is about 140 mM and extracellular K+ about 4 mM, giving EK of about -95 mV; extracellular Na+ is about 145 mM and intracellular Na+ about 12 mM, giving ENa of about +67 mV.


### 模型 5：負回饋維持設定點，失效即疾病（Bernard 1865；Cannon 1929）

機制：Bernard 1865 提出 milieu intérieur（內環境），Cannon 1929 命名 homeostasis。血糖迴路中，感測器（β 細胞）偵測葡萄糖上升，分泌胰島素（效應訊號），肝臟、肌肉、脂肪組織攝取或儲存葡萄糖，血糖回落後胰島素分泌減少。增益下降或延遲增加，系統便出現穩態誤差或振盪。

Mechanism: Bernard 1865 proposed the milieu intérieur (internal environment), and Cannon 1929 named homeostasis. In the glucose loop, the sensor (the β cell) detects a rise in glucose and secretes insulin (the effector signal); the liver, muscle, and adipose tissue take up or store glucose, and once blood glucose falls, insulin secretion decreases. If gain falls or delay increases, the system develops steady-state error or oscillation.

BME 應用：人工胰臟（artificial pancreas）就是工程版負回饋：CGM 感測、模型預測控制（model predictive control）計算、胰島素幫浦執行；感測延遲 5–15 分鐘與胰島素作用延遲 30–60 分鐘是控制設計的核心難題。

BME application: the artificial pancreas is an engineered version of negative feedback: CGM sensing, model predictive control computation, and insulin pump actuation; a sensing delay of 5–15 minutes and an insulin action delay of 30–60 minutes are the core difficulties of the control design.

具體數字：健康空腹血糖 70–99 mg/dL（3.9–5.5 mmol/L）；本週病例 180 mg/dL（10.0 mmol/L）與 HbA1c 8.2% 顯示設定點長期上移，估計平均血糖約 189 mg/dL。

Concrete numbers: healthy fasting glucose is 70–99 mg/dL (3.9–5.5 mmol/L); this week's case, at 180 mg/dL (10.0 mmol/L) with HbA1c 8.2%, shows a long-term upward shift of the set point, with an estimated average glucose of about 189 mg/dL.


```mermaid
mindmap
  root((Phase 1 整合))
    W1 化學
      pH與緩衝
      水與溶劑
    W2 生物分子
      蛋白質結構
      受體結合
    W3 能量學
      ATP
      氧化磷酸化
    W4 細胞
      膜運輸
      GLUT4
    W5 平衡
      負回饋
      血糖調控
    臨床
      代謝症候群
      心血管風險
```

## 3 個根本分歧

### 分歧 1：胰島素抗性源於脂質毒性還是發炎訊號？

脂質派（Shulman 2000 以來的人體磁共振波譜研究）：肌細胞內脂質與二醯甘油累積活化 PKC，抑制 IRS 酪胺酸磷酸化，是抗性的近端原因；減重與運動降低肌內脂質後敏感性改善，支持此說。

The lipid camp (human magnetic resonance spectroscopy research since Shulman 2000): accumulation of intramyocellular lipid and diacylglycerol activates PKC and inhibits IRS tyrosine phosphorylation, and is the proximal cause of resistance; the improvement in sensitivity after weight loss and exercise reduce intramuscular lipid supports this view.

發炎派（Hotamisligil 1993 發現肥胖脂肪組織 TNF-α 上升）：慢性低度發炎以細胞激素干擾胰島素訊號，巨噬細胞浸潤脂肪組織是上游驅動者；抗發炎介入在部分試驗改善血糖。

The inflammation camp (Hotamisligil 1993 discovered raised TNF-α in obese adipose tissue): chronic low-grade inflammation interferes with insulin signalling through cytokines, and macrophage infiltration of adipose tissue is the upstream driver; anti-inflammatory interventions have improved blood glucose in some trials.

含意：兩者可能串聯而非互斥（脂質累積招募發炎、發炎惡化脂質代謝）。論文寫作時應呈現證據層級與人體資料，而非選邊站；工程上，感測目標不同：脂質派指向肝臟/肌肉脂肪定量影像，發炎派指向 CRP、IL-6 等生物標記監測。

Implication: the two may be linked in series rather than mutually exclusive (lipid accumulation recruits inflammation, and inflammation worsens lipid metabolism). In essay writing, present the hierarchy of evidence and the human data rather than taking sides; in engineering terms, the sensing targets differ: the lipid camp points to quantitative imaging of liver/muscle fat, while the inflammation camp points to monitoring biomarkers such as CRP and IL-6.


### 分歧 2：血糖控制目標應多嚴格？

嚴格派：DCCT 1993 與 UKPDS 1998 顯示降低 HbA1c 減少微血管併發症（視網膜、腎、神經），年輕、病程短者應接近正常，目標常為 HbA1c 小於 7%。

The strict camp: DCCT 1993 and UKPDS 1998 showed that lowering HbA1c reduces microvascular complications (retina, kidney, nerves), so younger patients with a short disease duration should aim close to normal, with a target often of HbA1c below 7%.

謹慎派：ACCORD 2008 中強化降糖組（目標 HbA1c 小於 6%）死亡率反而上升，低血糖風險不可忽視；年長、多重共病者目標應放寬至 7.5–8.5%。

The cautious camp: in ACCORD 2008, mortality actually rose in the intensive glucose-lowering group (target HbA1c below 6%), so the risk of hypoglycaemia cannot be ignored; for older patients with multiple comorbidities, the target should be relaxed to 7.5–8.5%.

含意：目標是個人化風險平衡，不是越低越好。人工胰臟演算法因此不能只最小化平均血糖，必須把低血糖（小於 70 mg/dL）懲罰權重設得遠高於高血糖，這是控制工程的成本函數設計問題。

Implication: the target is a personalised balance of risks, not the lower the better. An artificial pancreas algorithm therefore cannot simply minimise mean glucose; it must weight the penalty for hypoglycaemia (below 70 mg/dL) far more heavily than that for hyperglycaemia, which is a cost-function design problem in control engineering.


### 分歧 3：代謝症候群是真實疾病實體還是風險因子集合？

實體派：腹型肥胖、胰島素抗性、高血壓、血脂異常、高血糖常同時出現且共享機制，命名有助篩檢與衛教，ATP III 與 IDF 均給出操作定義（五項中三項）。

The entity camp: abdominal obesity, insulin resistance, hypertension, dyslipidaemia, and hyperglycaemia often occur together and share mechanisms, and naming the syndrome aids screening and health education; both ATP III and IDF give operational definitions (three of five criteria).

懷疑派（Kahn 2005 等批評）：各定義切點不一致、預測力未明顯超越單一因子總和，標籤可能造成過度醫療化；應直接治療每個因子。

The sceptical camp (criticisms by Kahn 2005 and others): the cut-offs of the various definitions are inconsistent, and predictive power does not clearly exceed the sum of the individual factors, so the label may cause over-medicalisation; each factor should be treated directly.

含意：海報與論文應寫明採用哪套定義與切點（例如腰圍、血壓 130/85 mmHg、三酸甘油酯 150 mg/dL、HDL、空腹血糖 100 mg/dL），並承認定義爭議，這比含糊使用名詞更顯學術嚴謹。

Implication: the poster and essay should state clearly which definition and cut-offs are adopted (for example waist circumference, blood pressure 130/85 mmHg, triglycerides 150 mg/dL, HDL, and fasting glucose 100 mg/dL) and acknowledge the definitional controversy; this shows more academic rigour than using the term vaguely.


```mermaid
graph LR
    A[肥胖] --> B[脂質毒性]
    A --> C[慢性發炎]
    B --> D[胰島素抗性]
    C --> D
    D --> E[高血糖]
    D --> F[血脂異常]
    D --> G[高血壓]
    E --> H[心血管風險]
    F --> H
    G --> H
```

## 10 個深度問題

1. 為什麼 pH 4.49 與 4.50 的差異在考試可接受，但在血氣分析儀校準上 0.01 pH 卻值得追究？對數尺度如何改變誤差的意義？

   Why is the difference between pH 4.49 and 4.50 acceptable in an exam, yet 0.01 pH is worth scrutinising in blood gas analyser calibration? How does a logarithmic scale change the meaning of error?

2. 水是 universal solvent 的說法哪裡不準確？水的極性、氫鍵與高介電常數如何同時支持蛋白質摺疊與膜形成？

   Where is the claim that water is a universal solvent inaccurate? How do water's polarity, hydrogen bonding, and high dielectric constant simultaneously support protein folding and membrane formation?

3. 若胰島素受體數量正常但 GLUT4 轉位受損，空腹血糖與餐後血糖哪個先異常？為什麼？

   If insulin receptor numbers are normal but GLUT4 translocation is impaired, which becomes abnormal first, fasting glucose or postprandial glucose? Why?

4. 為什麼現代 ATP 產量是 30–32 而非 38？P/O 比非整數背後是哪個機制事實？

   Why is the modern ATP yield 30–32 rather than 38? What mechanistic fact lies behind the non-integer P/O ratio?

5. ATP 水解 ΔG 在細胞內約 -50 kJ/mol 而非標準值 -30.5，差異來自哪三個濃度項？若 ATP/ADP 比下降十倍，ΔG 如何變？

   The ΔG of ATP hydrolysis inside the cell is about -50 kJ/mol rather than the standard value of -30.5; from which three concentration terms does the difference arise? If the ATP/ADP ratio falls tenfold, how does ΔG change?

6. 靜息膜電位為何接近 EK 而非 ENa？膜通透性如何加權決定電位？

   Why is the resting membrane potential close to EK rather than ENa? How does membrane permeability weight the potential?

7. 用負回饋語言描述血糖調控：感測器、控制器、致動器、延遲與增益各是什麼？胰島素抗性是增益下降還是設定點改變？

   Describe glucose regulation in negative-feedback language: what are the sensor, controller, actuator, delay, and gain? Is insulin resistance a fall in gain or a change in set point?

8. HbA1c 8.2% 與空腹血糖 180 mg/dL 各告訴你什麼時間尺度的資訊？貧血或血紅素變異如何扭曲 HbA1c？

   What time-scale information do HbA1c 8.2% and fasting glucose 180 mg/dL each tell you? How can anaemia or a haemoglobin variant distort HbA1c?

9. 為什麼胰島素抗性同時造成高三酸甘油酯、低 HDL 與高血壓？請給出至少兩條獨立機制鏈。

   Why does insulin resistance simultaneously cause high triglycerides, low HDL, and hypertension? Give at least two independent mechanistic chains.

10. 設計人工胰臟時，感測延遲與胰島素作用延遲如何限制控制增益？為什麼單純比例控制會造成低血糖振盪？

   When designing an artificial pancreas, how do sensing delay and insulin action delay limit control gain? Why does simple proportional control cause hypoglycaemic oscillation?


## 關鍵方程與數值範例 Key Equations

方程一，pH 定義。變量：[H+] 為氫離子莫耳濃度（mol/L）。

Equation 1, the definition of pH. Variable: [H+] is the molar concentration of hydrogen ions (mol/L).


$$pH = -\log_{10}[H^+]$$

數值範例：[H+] = 3.2×10^-5 M，log10(3.2×10^-5) = 0.505 - 5 = -4.495，故 pH = 4.49，約 4.50。原題選項 B 正確；9.51 是誤用 pOH 的陷阱。

Numerical example: [H+] = 3.2×10^-5 M, log10(3.2×10^-5) = 0.505 - 5 = -4.495, so pH = 4.49, approximately 4.50. Option B in the original question is correct; 9.51 is the trap of mistakenly using pOH.


方程二，Henderson–Hasselbalch。變量：pKa 為弱酸解離常數負對數，[A-] 與 [HA] 為共軛鹼與酸濃度。

Equation 2, Henderson–Hasselbalch. Variables: pKa is the negative logarithm of the dissociation constant of the weak acid, and [A-] and [HA] are the concentrations of the conjugate base and the acid.


$$pH = pK_a + \log_{10}\frac{[A^-]}{[HA]}$$

數值範例：碳酸氫鹽系統 pKa = 6.1、[HCO3-] = 24 mM、溶解 CO2 對應 H2CO3 約 1.2 mM，比值 20，log10(20)=1.30，pH = 7.40，與正常動脈血一致。

Numerical example: for the bicarbonate system, pKa = 6.1, [HCO3-] = 24 mM, and dissolved CO2 corresponds to H2CO3 of about 1.2 mM, giving a ratio of 20; log10(20) = 1.30, so pH = 7.40, consistent with normal arterial blood.


方程三，ATP 水解自由能。變量：ΔG°' 標準變換自由能，R = 8.314 J/mol·K，T 絕對溫度，Q 反應商。

Equation 3, the free energy of ATP hydrolysis. Variables: ΔG°' is the standard transformed free energy, R = 8.314 J/mol·K, T is the absolute temperature, and Q is the reaction quotient.


$$\Delta G = \Delta G^{\circ\prime} + RT\ln Q, \quad Q = \frac{[ADP][P_i]}{[ATP]}$$

數值範例見 Deep Dive 3，結果約 -50.1 kJ/mol。

See Deep Dive 3 for the numerical example; the result is about -50.1 kJ/mol.


方程四，Nernst 電位。變量：z 離子價數，[ion]out 與 [ion]in 為膜外內濃度，37°C 時 RT/F 換算為 61.5 mV。

Equation 4, the Nernst potential. Variables: z is the ion valence, [ion]out and [ion]in are the concentrations outside and inside the membrane, and at 37°C RT/F converts to 61.5 mV.


$$E_{ion} = \frac{61.5\ \mathrm{mV}}{z}\log_{10}\frac{[ion]_{out}}{[ion]_{in}}$$

數值範例：K+ 外 4 mM、內 140 mM，E_K = 61.5×log10(4/140) = 61.5×(-1.544) = -95 mV。

Numerical example: K+ is 4 mM outside and 140 mM inside, so E_K = 61.5×log10(4/140) = 61.5×(-1.544) = -95 mV.


方程五，HOMA-IR 胰島素抗性指標。變量：空腹胰島素 μU/mL、空腹血糖 mg/dL，常數 405 為單位換算。

Equation 5, HOMA-IR, an index of insulin resistance. Variables: fasting insulin in μU/mL and fasting glucose in mg/dL, with the constant 405 being a unit conversion.


$$HOMA\text{-}IR = \frac{\text{fasting insulin}\times\text{fasting glucose}}{405}$$

數值範例：若病例空腹胰島素假設 18 μU/mL、血糖 180 mg/dL，HOMA-IR = 18×180/405 = 8.0，遠高於通常切點約 2.5，顯示嚴重抗性。此胰島素值為教學假設，論文中須註明非病例實測。

Numerical example: if the case's fasting insulin is assumed to be 18 μU/mL and glucose 180 mg/dL, HOMA-IR = 18×180/405 = 8.0, far above the usual cut-off of about 2.5, indicating severe resistance. This insulin value is a teaching assumption, and the essay must note that it is not a measured value from the case.


方程六，BMI。變量：體重 kg、身高 m。

Equation 6, BMI. Variables: body mass in kg and height in m.


$$BMI = \frac{mass}{height^2}$$

數值範例：BMI 32 屬肥胖（obesity，切點 30）；若身高 1.70 m，體重 = 32×2.89 = 92.5 kg；減至 BMI 27 需減約 14.5 kg，量化目標比「多運動」更可執行。

Numerical example: a BMI of 32 counts as obesity (cut-off 30); if height is 1.70 m, body mass = 32×2.89 = 92.5 kg; reducing to a BMI of 27 requires losing about 14.5 kg, and a quantified target is more actionable than 'exercise more'.


## Deep Dive 1 化學基礎：pH、水與緩衝（W1）

雙語要點：水的高介電常數（dielectric constant 約 80）削弱離子間靜電作用，氫鍵網絡帶來高比熱與表面張力，疏水效應（hydrophobic effect）驅動蛋白質摺疊與脂質雙層自組裝。說水是 universal solvent 並不準確：它不溶解非極性物質，而正是這種「不溶解」塑造了膜。

Bilingual key points: water's high dielectric constant (about 80) weakens electrostatic interactions between ions, its hydrogen-bond network brings high specific heat and surface tension, and the hydrophobic effect drives protein folding and lipid bilayer self-assembly. Saying that water is a universal solvent is not accurate: it does not dissolve non-polar substances, and it is precisely this 'failure to dissolve' that shapes membranes.

推導：pH 題先取對數再變號；[H+] 每變 10 倍 pH 變 1。緩衝容量在 pH = pKa 時最大，但血液靠開放系統（肺排出 CO2）突破此限。

Derivation: for a pH question, take the logarithm first and then change the sign; every 10-fold change in [H+] changes pH by 1. Buffer capacity is maximal when pH = pKa, but blood breaks through this limit by being an open system (the lungs expel CO2).

真實案例：糖尿病酮酸中毒（diabetic ketoacidosis）時酮體使 pH 跌至 7.1 以下，呼吸代償加深加快（Kussmaul breathing），血氣分析儀的 pH 與 HCO3- 數值直接決定補液與胰島素治療節奏。

Real case: in diabetic ketoacidosis, ketone bodies drive pH below 7.1, respiratory compensation deepens and quickens breathing (Kussmaul breathing), and the pH and HCO3- values from the blood gas analyser directly determine the pace of fluid replacement and insulin therapy.


```mermaid
sequenceDiagram
    participant Lab as 檢驗
    participant Blood as 血液
    participant Lung as 肺
    participant Kidney as 腎
    Blood->>Lab: pH 7.10 HCO3 低
    Lab->>Lung: 呼吸代償 CO2 下降
    Lung-->>Blood: pH 部分回升
    Kidney->>Blood: 排出 H 保留 HCO3
    Blood-->>Lab: pH 趨向 7.40
```

## Deep Dive 2 生物分子：胰島素受體與 GLUT4（W2–W4）

雙語要點：胰島素是 51 個胺基酸的雙鏈胜肽，Banting 1922 等人分離胰島素開啟治療時代。受體為四聚體酪胺酸激酶，訊號經 IRS、PI3K、Akt 促使 GLUT4 囊泡融合；肌肉與脂肪是主要葡萄糖處置組織，肝臟則抑制糖質新生與肝醣分解。

Bilingual key points: insulin is a two-chain peptide of 51 amino acids, and the isolation of insulin by Banting 1922 and others opened the treatment era. The receptor is a tetrameric tyrosine kinase, and signalling through IRS, PI3K, and Akt prompts GLUT4 vesicle fusion; muscle and fat are the main glucose-disposal tissues, while the liver suppresses gluconeogenesis and glycogenolysis.

推導：葡萄糖處置率約與膜上 GLUT4 數量及血糖濃度乘積成正比；轉位效率減半時，即使血糖升至 180 mg/dL，攝取仍可能不足，解釋餐後高血糖先於空腹異常的早期型態。

Derivation: the glucose disposal rate is approximately proportional to the product of the number of GLUT4 transporters on the membrane and the blood glucose concentration; when translocation efficiency is halved, uptake may still be insufficient even when glucose rises to 180 mg/dL, explaining the early pattern in which postprandial hyperglycaemia precedes fasting abnormality.

真實案例：DeFronzo 2009 的 ominous octet 指出八個器官參與第二型糖尿病，包括腸泌素效應減弱與腎臟葡萄糖再吸收增加，後者催生 SGLT2 抑制劑，使腎臟每日排出數十克葡萄糖。

Real case: DeFronzo 2009's ominous octet points out that eight organs participate in type 2 diabetes, including a weakened incretin effect and increased renal glucose reabsorption, the latter giving rise to SGLT2 inhibitors, which make the kidneys excrete tens of grams of glucose per day.


## Deep Dive 3 生物能量：ATP 產量與自由能（W3）

雙語要點：糖解作用淨產 2 ATP 與 2 NADH，丙酮酸去氫與檸檬酸循環產生 NADH、FADH2 與 GTP，電子傳遞鏈以 P/O 比換算。胞質 NADH 經 malate–aspartate shuttle 得 2.5、經 glycerol phosphate shuttle 得 1.5，故總量 32 或 30。

Bilingual key points: glycolysis yields a net 2 ATP and 2 NADH, pyruvate dehydrogenation and the citric acid cycle produce NADH, FADH2, and GTP, and the electron transport chain converts these via the P/O ratio. Cytosolic NADH yields 2.5 via the malate–aspartate shuttle and 1.5 via the glycerol phosphate shuttle, so the total is 32 or 30.

完整計算：ΔG°' = -30.5 kJ/mol，[ATP]=10 mM、[ADP]=1 mM、[Pi]=5 mM、T=310 K。Q = (0.001×0.005)/0.01 = 0.0005。RT = 8.314×310 = 2577 J/mol。ln(0.0005) = -7.60。ΔG = -30500 + 2577×(-7.60) = -30500 - 19585 = -50085 J/mol，約 -50.1 kJ/mol。細胞維持高 ATP/ADP 比，使水解更放能，這是代謝的能量貨幣設計。

Full calculation: ΔG°' = -30.5 kJ/mol, [ATP] = 10 mM, [ADP] = 1 mM, [Pi] = 5 mM, T = 310 K. Q = (0.001×0.005)/0.01 = 0.0005. RT = 8.314×310 = 2577 J/mol. ln(0.0005) = -7.60. ΔG = -30500 + 2577×(-7.60) = -30500 - 19585 = -50085 J/mol, about -50.1 kJ/mol. The cell maintains a high ATP/ADP ratio, making hydrolysis more exergonic; this is the energy-currency design of metabolism.

真實案例：缺血心肌 ATP 下降使 Na+/K+-ATPase 失效，細胞腫脹與鈣超載， reperfusion 時活性氧爆發；心肌保護策略本質上是能量供需管理。

Real case: in ischaemic myocardium, falling ATP disables the Na+/K+-ATPase, causing cell swelling and calcium overload, and reactive oxygen species burst forth during reperfusion; myocardial protection strategies are essentially the management of energy supply and demand.


## Deep Dive 4 細胞生物：膜電位與運輸（W4）

雙語要點：膜運輸分被動擴散、促進擴散（GLUT 家族）、主動運輸（ATPase）與囊泡運輸。GLUT1 廣泛表現維持基礎攝取，GLUT4 受胰島素調控，GLUT2 在肝與 β 細胞作感測用途，Km 較高使攝取隨血糖比例變化。

Bilingual key points: membrane transport is divided into passive diffusion, facilitated diffusion (the GLUT family), active transport (ATPases), and vesicular transport. GLUT1 is widely expressed and maintains basal uptake, GLUT4 is regulated by insulin, and GLUT2 serves a sensing role in the liver and β cells, its higher Km making uptake vary in proportion to blood glucose.

推導：Goldman 方程以通透性加權各離子梯度；靜息時 P_K 遠大於 P_Na，故電位近 -70 mV，介於 EK -95 與 ENa +67 之間但偏向鉀。

Derivation: the Goldman equation weights each ion gradient by permeability; at rest P_K is far greater than P_Na, so the potential is near -70 mV, between EK at -95 and ENa at +67 but biased towards potassium.

真實案例：囊性纖維化 CFTR 氯離子通道缺陷使分泌物黏稠，調節劑藥物修復通道摺疊與開放，展示「單一膜蛋白—全身疾病—精準藥物」的 BME 與藥學交界。

Real case: a defect in the CFTR chloride channel in cystic fibrosis makes secretions viscous, and modulator drugs repair channel folding and opening, displaying the BME–pharmacy interface of 'a single membrane protein—a whole-body disease—a precision drug'.


```mermaid
stateDiagram-v2
    [*] --> 靜息
    靜息 --> 去極化: Na 通道開啟
    去極化 --> 再極化: K 通道開啟
    再極化 --> 不反應期: 通道失活
    不反應期 --> 靜息: 泵恢復梯度
```

## Deep Dive 5 體內平衡與病例整合：張先生（W5–W6）

病例：52 歲男性，BMI 32，空腹血糖 180 mg/dL（正常小於 100），HbA1c 8.2%（正常小於 5.7%），血壓 145/92 mmHg，LDL 165 mg/dL，三酸甘油酯 220 mg/dL。此為典型代謝症候群合併第二型糖尿病。

Case: a 52-year-old man with BMI 32, fasting glucose 180 mg/dL (normal below 100), HbA1c 8.2% (normal below 5.7%), blood pressure 145/92 mmHg, LDL 165 mg/dL, and triglycerides 220 mg/dL. This is typical metabolic syndrome combined with type 2 diabetes.

因果鏈：腹型肥胖 → 脂肪組織發炎與游離脂肪酸上升 → 肌肉肝臟胰島素抗性 → β 細胞代償高胰島素分泌 → 代償失敗後空腹與餐後高血糖 → 肝臟 VLDL 分泌增加與脂蛋白脂酶活性下降 → 高三酸甘油酯、低 HDL、LDL 顆粒變小而密 → 內皮功能障礙、交感與 RAAS 活化 → 高血壓與動脈粥樣硬化風險上升。Kahn 2006 等綜述強調抗性與 β 細胞功能下降兩者皆為必要條件。

Causal chain: abdominal obesity → adipose tissue inflammation and raised free fatty acids → insulin resistance in muscle and liver → compensatory hyperinsulinaemia from β cells → fasting and postprandial hyperglycaemia after compensation fails → increased hepatic VLDL secretion and decreased lipoprotein lipase activity → high triglycerides, low HDL, and smaller, denser LDL particles → endothelial dysfunction and sympathetic and RAAS activation → hypertension and increased atherosclerosis risk. Reviews such as Kahn 2006 emphasise that both resistance and declining β-cell function are necessary conditions.

單位換算：血糖 mg/dL 除以 18 得 mmol/L，180/18 = 10.0 mmol/L；膽固醇 mg/dL 除以 38.67，LDL 165 約 4.27 mmol/L；三酸甘油酯除以 88.57，220 約 2.48 mmol/L。香港臨床報告多用 mmol/L，考試與論文應雙標單位避免誤讀。

Unit conversions: dividing glucose in mg/dL by 18 gives mmol/L, so 180/18 = 10.0 mmol/L; dividing cholesterol in mg/dL by 38.67 gives LDL 165 as about 4.27 mmol/L; dividing triglycerides by 88.57 gives 220 as about 2.48 mmol/L. Hong Kong clinical reports mostly use mmol/L, so exams and essays should give both units to avoid misreading.

工程介入點：CGM 每 1–5 分鐘量測間質葡萄糖，胰島素幫浦與演算法閉迴路，血壓與血脂則靠藥物與生活型態；減重 5–10% 已能明顯改善敏感性，DiRECT 試驗顯示大幅減重可使部分患者糖尿病緩解。

Engineering intervention points: a CGM measures interstitial glucose every 1–5 minutes, an insulin pump and algorithm form a closed loop, while blood pressure and lipids rely on drugs and lifestyle; losing 5–10% of body weight already markedly improves sensitivity, and the DiRECT trial showed that substantial weight loss can put diabetes into remission in some patients.


```mermaid
classDiagram
    class 病例 {
        BMI 32
        HbA1c 8.2
        血壓 145/92
    }
    class 機制 {
        胰島素抗性
        GLUT4轉位下降
        內皮障礙
    }
    class 介入 {
        CGM感測
        閉迴路幫浦
        減重與藥物
    }
    病例 --> 機制
    機制 --> 介入
```

## Deliverable 1 詳規：模擬考試 Mock Exam

形式：3 小時自計時，5 節對應 W1–W5，每節 10 題 MCQ 加 2 題短答（short answer, SA），含計算題。建議配時每節 32 分鐘、最後 20 分鐘檢查；先做計算題並寫單位，MCQ 不留空。

Format: 3 hours, self-timed, with 5 sections corresponding to W1–W5, each section containing 10 MCQs plus 2 short answer (SA) questions, including calculation questions. The suggested timing is 32 minutes per section and the final 20 minutes for checking; do the calculation questions first and write the units, and leave no MCQ blank.


| 節 | 週 | 主題 | 題量 |
|---|---|---|---|
| Section A | W1 | Chemistry 化學 | 10 MCQ + 2 SA |
| Section B | W2 | Biomolecules 生物分子 | 10 MCQ + 2 SA |
| Section C | W3 | Bioenergetics 生物能量 | 10 MCQ + 2 SA |
| Section D | W4 | Cell Biology 細胞生物 | 10 MCQ + 2 SA |
| Section E | W5 | Homeostasis 體內平衡 | 10 MCQ + 2 SA |

範例題與答案：A 節 pH 題答案 B（4.49 約 4.50，計算見方程一）；C 節 ATP 題答案 C（30–32，現代 P/O 比）；C 節 ΔG 計算約 -50.1 kJ/mol（Deep Dive 3）；E 節第二型糖尿病主要缺陷答案 B（胰島素抗性合併進行性 β 細胞衰竭），A 是第一型自體免疫破壞，D 非主要機制。

Example questions and answers: the Section A pH question answer is B (4.49, approximately 4.50; see Equation 1 for the calculation); the Section C ATP question answer is C (30–32, the modern P/O ratio); the Section C ΔG calculation gives about -50.1 kJ/mol (Deep Dive 3); the answer on the main defect in type 2 diabetes in Section E is B (insulin resistance combined with progressive β-cell failure), A is autoimmune destruction in type 1 diabetes, and D is not the main mechanism.

短答評分要點：水為溶劑題須提極性、氫鍵、高介電常數、疏水效應與溫度緩衝，每點配生物例子；只寫「能溶解很多物質」最高得半分。答案卷須逐節標示，SA 寫出關鍵詞與因果連接詞，計算題列公式、代入、單位與合理性檢查。

Short-answer marking points: the question on water as a solvent must mention polarity, hydrogen bonding, high dielectric constant, the hydrophobic effect, and temperature buffering, with a biological example for each point; writing only 'it can dissolve many substances' earns at most half marks. The answer script must be labelled section by section, SA answers should write out keywords and causal connectives, and calculation questions should set out the formula, substitution, units, and a plausibility check.


## Deliverable 2 詳規：整合論文 Integration Essay

題目：連接五週概念解釋張先生病例，回答五問：胰島素抗性的分子基礎（W2–W4）、如何導致高血糖（W5）、與血脂異常的連結（W3–W4）、心血管風險原因（W4–W5）、代謝症候群的整合理解（全週）。

Topic: connect the concepts of the five weeks to explain Mr Zhang's case, answering five questions: the molecular basis of insulin resistance (W2–W4), how it leads to hyperglycaemia (W5), its link with dyslipidaemia (W3–W4), the causes of cardiovascular risk (W4–W5), and an integrated understanding of metabolic syndrome (all weeks).

規格：1500–2000 字，學術論文結構（引言、正文、結論），至少 5 篇引用，必須明示跨週連結。建議大綱：摘要 200 字、引言 300 字、分子基礎 400 字、全身後果 400 字、心血管連結 300 字、結論 200 字、引用表。

Specification: 1500–2000 words, in academic essay structure (introduction, body, conclusion), with at least 5 references, and cross-week links must be made explicit. Suggested outline: abstract 200 words, introduction 300 words, molecular basis 400 words, systemic consequences 400 words, cardiovascular link 300 words, conclusion 200 words, and a reference list.

寫作檢查：每個臨床數值至少被解釋一次；每個機制主張有引用或標明教科書來源；單位雙標（mg/dL 與 mmol/L）；結尾提出一項 BME 介入並承認其限制（例如 CGM 延遲與校準）。避免把相關寫成因果，避免引用不存在的文獻。

Writing checks: every clinical value is explained at least once; every mechanistic claim has a reference or is marked as coming from a textbook source; units are given in both forms (mg/dL and mmol/L); the ending proposes one BME intervention and acknowledges its limitations (for example CGM delay and calibration). Avoid writing correlation as causation, and avoid citing literature that does not exist.


## Deliverable 3 詳規：概念圖海報 Poster

主題 From Atoms to Organisms（從原子到生物體），A1（594×841 mm）或數位等效，繳交 PDF 與至少 300 DPI 的 PNG，檔名 W06_concept_poster.pdf 與 W06_concept_poster.png。

The theme is From Atoms to Organisms, A1 (594×841 mm) or a digital equivalent, submitting a PDF and a PNG of at least 300 DPI, with file names W06_concept_poster.pdf and W06_concept_poster.png.

必備元素：W1–W2 化學與分子基礎、W3 能量代謝、W4 細胞結構與運輸、W5 生理系統、各區之間的整合箭頭（箭頭須標動詞，如「驅動」「抑制」「感測」）、每區一項臨床或工程應用。字體在 A1 閱讀距離可辨，顏色對比足夠，圖例說明箭頭意義；中心放病例數值而非裝飾圖，讓整合有落點。

Required elements: the chemical and molecular foundations of W1–W2, the energy metabolism of W3, the cell structure and transport of W4, the physiological systems of W5, integration arrows between the zones (arrows must be labelled with verbs, such as 'drives', 'inhibits', and 'senses'), and one clinical or engineering application per zone. The type must be legible at A1 reading distance, colour contrast must be sufficient, and a legend must explain the meaning of the arrows; place the case values at the centre rather than a decorative image, so that the integration has a focal point.


## Deliverable 4 詳規：自我反思 Reflection

500–800 字，自由形式加條列，回答五問：最沒把握的主題、已掌握的概念、最有效的學習策略、Phase 2 準備方式、BME 職涯應用想像。反思須具體：寫出錯題類型與修正行動（例如「P/O 比背成整數，下週用推導卡複習」），而非「我學到很多」。

500–800 words, in free form plus bullet points, answering five questions: the topic you are least confident about, the concepts you have mastered, the most effective learning strategy, how you will prepare for Phase 2, and your imagining of BME career applications. The reflection must be concrete: write down the types of mistakes and the corrective actions (for example, 'I memorised the P/O ratio as integers; next week I will revise with derivation cards'), rather than 'I learned a lot'.

Phase 2 預覽：W7 Signals and Systems 訊號與系統、W8 Fourier Analysis 傅立葉分析、W9 Filters and Transfer Functions 濾波器與傳遞函數、W10 Biostatistics 生物統計、W11 Physiological Modeling 生理建模、W12 Phase 2 Integration。Phase 1 前置知識對應：膜電位（W4–W5）通往 ECG/EEG 訊號，代謝路徑（W3）通往藥物動力學建模，體內平衡（W5）通往回饋控制系統。

Phase 2 preview: W7 Signals and Systems, W8 Fourier Analysis, W9 Filters and Transfer Functions, W10 Biostatistics, W11 Physiological Modeling, and W12 Phase 2 Integration. The Phase 1 prerequisite knowledge maps as follows: membrane potential (W4–W5) leads to ECG/EEG signals, metabolic pathways (W3) lead to pharmacokinetic modelling, and homeostasis (W5) leads to feedback control systems.


## 繳交清單與評分規準 Checklist and Rubric

- [ ] 模擬考試完成並自計時，答案卷逐節核對

   The mock exam is completed and self-timed, and the answer script is checked section by section.

- [ ] 整合論文 1500–2000 字，至少 5 篇真實引用

   The integration essay is 1500–2000 words, with at least 5 genuine references.

- [ ] 概念海報 PDF 與 300 DPI PNG 兩檔齊全

   Both files of the concept poster, the PDF and the 300 DPI PNG, are complete.

- [ ] 自我反思 500–800 字，含具體修正行動

   The self-reflection is 500–800 words and contains concrete corrective actions.

- [ ] W1–W5 交付彙編完成

   The compilation of the W1–W5 deliverables is complete.

- [ ] Git commit 附 Phase 1 摘要

   The Git commit includes a Phase 1 summary.


| 交付 | 分數 | 權重 | 達標描述 |
|---|---|---|---|
| Mock Exam 模擬考試 | 40 | 40% | 計算有單位與步驟，SA 有因果鏈 |
| Integration Essay 整合論文 | 30 | 30% | 五週概念明示連結，引用真實 |
| Concept Map 概念圖 | 20 | 20% | 箭頭有標籤，臨床應用齊全 |
| Self-Reflection 自我反思 | 10 | 10% | 具體弱點與可執行計畫 |

學習歷程檔案結構：Phase1_Portfolio 下分 01_Chemistry、02_Biomolecules、03_Bioenergetics、04_CellBiology、05_Homeostasis、06_Integration（含 integration_essay.pdf、concept_poster.pdf、self_reflection.md）、code_labs 與 portfolio_summary.md。可選加入 BME 應用研究、真實案例與工程背景連結。

Learning portfolio structure: under Phase1_Portfolio are 01_Chemistry, 02_Biomolecules, 03_Bioenergetics, 04_CellBiology, 05_Homeostasis, and 06_Integration (containing integration_essay.pdf, concept_poster.pdf, and self_reflection.md), code_labs, and portfolio_summary.md. Optionally add BME application research, real cases, and links to engineering background.


## 詳解 1

對數尺度使絕對誤差與相對誤差脫鉤。pH 差 0.01 對應 [H+] 相對差約 2.3%（10^0.01 = 1.023），考試選項間距 0.01 只是捨入；但血氣 pH 正常範圍僅 7.35–7.45，0.01 已佔範圍十分之一，且治療閾值（如 pH 小於 7.10 考慮重碳酸鹽）附近誤差可改變決策。結論：同一數字在不同決策脈絡下精度要求不同，工程師須以臨床閾值反推感測器規格。

A logarithmic scale decouples absolute error from relative error. A pH difference of 0.01 corresponds to a relative difference in [H+] of about 2.3% (10^0.01 = 1.023), and an exam option spacing of 0.01 is merely rounding; but the normal range for blood gas pH is only 7.35–7.45, so 0.01 already occupies one tenth of the range, and near a treatment threshold (for example, considering bicarbonate when pH is below 7.10) the error can change the decision. Conclusion: the same number demands different precision in different decision contexts, and engineers must work backwards from clinical thresholds to sensor specifications.


## 詳解 2

水溶解離子與極性分子靠水合作用（hydration），但排斥非極性分子，後者被迫聚集以減少有序水殼，熵增驅動疏水效應。蛋白質疏水核心、脂質雙層、膜蛋白跨膜區段都由此形成；氫鍵網絡給予高比熱（4.18 J/g·K）緩衝溫度。故 universal solvent 是教學簡化，準確說法是「極性物質的優良溶劑、非極性結構的組織者」。

Water dissolves ions and polar molecules through hydration, but repels non-polar molecules, which are forced to aggregate to reduce the ordered water shell, with the entropy increase driving the hydrophobic effect. The hydrophobic core of proteins, lipid bilayers, and the transmembrane segments of membrane proteins all form this way; the hydrogen-bond network gives a high specific heat (4.18 J/g·K) that buffers temperature. Universal solvent is therefore a teaching simplification; the accurate statement is 'an excellent solvent for polar substances, and an organiser of non-polar structures'.


## 詳解 3

餐後血糖先異常。空腹時葡萄糖主要由肝臟輸出，基礎胰島素即可抑制；餐後需肌肉 GLUT4 大量攝取處置負荷，轉位受損使餐後峰值升高且回落延遲。早期第二型糖尿病常見空腹正常而口服葡萄糖耐量試驗 2 小時值異常（140–199 mg/dL 為耐量受損），正是此理。CGM 的餐後曲線下面積因此比空腹值更早暴露抗性。

Postprandial glucose becomes abnormal first. In the fasting state, glucose comes mainly from hepatic output, which basal insulin suffices to suppress; after a meal, muscle GLUT4 must take up and dispose of a large load, and impaired translocation makes the postprandial peak higher and its fall delayed. Early type 2 diabetes commonly shows normal fasting glucose but an abnormal 2-hour value on the oral glucose tolerance test (140–199 mg/dL indicates impaired tolerance), for exactly this reason. The area under the postprandial curve on a CGM therefore exposes resistance earlier than the fasting value.


## 詳解 4

舊值 38 假設 NADH = 3、FADH2 = 2 ATP。Mitchell 1961 化學滲透機制顯示 ATP 產量由質子數比決定：NADH 泵出約 10 個質子、合成並運輸 1 ATP 約需 4 個質子，比值 2.5；FADH2 約 6 個質子，比值 1.5。非整數源於間接耦合（質子梯度為中介），加上胞質 NADH 穿梭方式不同，總量 30–32。背整數是背過時模型。

The old value of 38 assumed NADH = 3 and FADH2 = 2 ATP. Mitchell 1961's chemiosmotic mechanism shows that ATP yield is determined by proton-number ratios: NADH pumps out about 10 protons, and synthesising and transporting 1 ATP requires about 4 protons, giving a ratio of 2.5; FADH2 involves about 6 protons, giving a ratio of 1.5. The non-integers arise from indirect coupling (the proton gradient as intermediary), and together with the different shuttles for cytosolic NADH, the total is 30–32. Memorising integers is memorising an outdated model.


## 詳解 5

三項濃度：[ADP]、[Pi] 在分子，[ATP] 在分母。細胞維持 ATP 高、ADP 低，Q = 0.0005 遠小於 1，RT ln Q 為負大幅拉低 ΔG 至約 -50.1 kJ/mol。若 ATP/ADP 比下降十倍，Q 升十倍，ΔG 增加 RT ln 10 = 2577×2.303 ≈ 5.9 kJ/mol，變為約 -44 kJ/mol；能量貨幣「購買力」下降，耗能反應逐步停滯，這是缺血細胞死亡的熱力學語言。

The three concentration terms: [ADP] and [Pi] in the numerator, and [ATP] in the denominator. The cell keeps ATP high and ADP low, so Q = 0.0005, far below 1, and RT ln Q is negative, pulling ΔG down substantially to about -50.1 kJ/mol. If the ATP/ADP ratio falls tenfold, Q rises tenfold and ΔG increases by RT ln 10 = 2577×2.303 ≈ 5.9 kJ/mol, becoming about -44 kJ/mol; the 'purchasing power' of the energy currency falls and energy-consuming reactions gradually stall, which is the thermodynamic language of ischaemic cell death.


## 詳解 6

靜息時鉀通透性遠高於鈉，膜電位被拉向 EK（-95 mV），少量鈉漏入使其停在約 -70 mV。Goldman 方程本質是通透性加權平均。動作電位上升期鈉通透性暴增，電位衝向 ENa（+67 mV）但在約 +30 mV 因鈉通道失活與鉀外流而反轉。Hodgkin 1952 與 Huxley 1952 的貢獻正是把通透性寫成電壓與時間的函數。

At rest, potassium permeability is far higher than sodium permeability, so the membrane potential is pulled towards EK (-95 mV), with a small sodium leak holding it at about -70 mV. The Goldman equation is essentially a permeability-weighted average. During the rising phase of the action potential, sodium permeability surges and the potential rushes towards ENa (+67 mV), but reverses at about +30 mV because sodium channels inactivate and potassium flows out. The contribution of Hodgkin 1952 and Huxley 1952 was precisely to write permeability as a function of voltage and time.


## 詳解 7

感測器是 β 細胞的葡萄糖感測（GLUT2 與葡萄糖激酶），控制器是胰島素分泌的劑量反應，致動器是肝臟、肌肉、脂肪的葡萄糖處置，延遲包括胰島素分泌與作用時間，增益是單位血糖上升引起的處置增量。胰島素抗性主要是致動器增益下降，系統以更高胰島素與更高血糖的穩態誤差補償；設定點本身未被「重設」，而是回饋能力不足的結果，此區分影響治療選擇（增敏劑對增益、胰島素補充對輸出）。

The sensor is glucose sensing by the β cell (GLUT2 and glucokinase), the controller is the dose–response of insulin secretion, the actuator is glucose disposal by the liver, muscle, and fat, the delay includes insulin secretion and action time, and the gain is the increment in disposal caused by a unit rise in glucose. Insulin resistance is mainly a fall in actuator gain, and the system compensates with a steady-state error of higher insulin and higher glucose; the set point itself has not been 'reset', and the result is instead insufficient feedback capacity, a distinction that affects treatment choice (sensitisers for gain, insulin replacement for output).


## 詳解 8

空腹血糖是單點快照，受前夜飲食、壓力、藥物影響；HbA1c 是血紅素在紅血球壽命（約 120 天）內累積糖化的比例，反映 2–3 個月平均，8.2% 估計平均血糖約 189 mg/dL（公式 28.7×8.2 - 46.7）。貧血、輸血、血紅素變異或紅血球壽命改變會使 HbA1c 失真，此時應改用 CGM 指標如 time in range（70–180 mg/dL 時間比例，目標通常大於 70%）。

Fasting glucose is a single-point snapshot, affected by the previous night's diet, stress, and medication; HbA1c is the proportion of haemoglobin glycated cumulatively over the red blood cell lifespan (about 120 days) and reflects the average over 2–3 months, with 8.2% giving an estimated average glucose of about 189 mg/dL (formula 28.7×8.2 - 46.7). Anaemia, transfusion, a haemoglobin variant, or a change in red blood cell lifespan will distort HbA1c, in which case CGM metrics such as time in range (the proportion of time at 70–180 mg/dL, usually targeted above 70%) should be used instead.


## 詳解 9

鏈一（脂質）：抗性肝臟在高胰島素下持續脂質新生，VLDL 分泌增加；脂肪組織脂解抑制失效使游離脂肪酸湧入肝臟，進一步推高三酸甘油酯（病例 220 mg/dL），並經脂質交換使 HDL 下降、LDL 小而密。

Chain 1 (lipid): under high insulin, the resistant liver continues lipogenesis and VLDL secretion increases; failure to suppress lipolysis in adipose tissue floods the liver with free fatty acids, further pushing up triglycerides (220 mg/dL in the case), and through lipid exchange HDL falls and LDL becomes small and dense.

鏈二（血管）：胰島素的 PI3K–NO 血管舒張路徑受損而 MAPK 增生路徑相對保留，交感神經與腎臟鈉再吸收上升，血壓升至 145/92 mmHg；高血糖糖化與氧化壓力傷害內皮，三者共同加速動脈粥樣硬化。

Chain 2 (vascular): insulin's PI3K–NO vasodilatory pathway is impaired while the MAPK proliferative pathway is relatively preserved, sympathetic activity and renal sodium reabsorption rise, and blood pressure climbs to 145/92 mmHg; hyperglycaemic glycation and oxidative stress injure the endothelium, and the three together accelerate atherosclerosis.


## 詳解 10

總延遲約感測 5–15 分鐘加胰島素起效 30–60 分鐘，迴路中延遲使高增益控制必然振盪：血糖高時大量給藥，藥效到達時血糖已回落，衝入低血糖，再被迫補糖反彈。解法是模型預測控制預估未來血糖、限制胰島素總量（insulin on board）、低血糖預測暫停（predictive low-glucose suspend）。這正是 Phase 2 傳遞函數與穩定性分析的臨床預演：先有 Phase 1 的生理，再有 Phase 2 的數學。

The total delay is about 5–15 minutes of sensing plus 30–60 minutes for insulin to take effect, and delay in a loop makes high-gain control inevitably oscillatory: a large dose is given when glucose is high, and by the time the drug effect arrives glucose has already fallen, plunging into hypoglycaemia and forcing a rebound with glucose supplementation. The solutions are model predictive control to forecast future glucose, limiting total insulin (insulin on board), and predictive low-glucose suspend. This is precisely the clinical rehearsal for Phase 2 transfer functions and stability analysis: first the physiology of Phase 1, then the mathematics of Phase 2.


## 參考學者與文獻線索 References

Bernard 1865 內環境；Fischer 1894 鎖鑰模型；Henderson 1908 與 Hasselbalch 1917 緩衝方程；Banting 1922 胰島素分離；Cannon 1929 體內平衡；Hodgkin 1952 與 Huxley 1952 動作電位定量模型；Koshland 1958 誘導契合；Mitchell 1961 化學滲透；Hotamisligil 1993 脂肪組織 TNF-α；Kahn 2006 胰島素抗性與 β 細胞綜述；DeFronzo 2009 ominous octet。論文引用時須查原文書目資訊，不得憑記憶編造卷期頁碼。

Bernard 1865, the internal environment; Fischer 1894, the lock-and-key model; Henderson 1908 and Hasselbalch 1917, the buffer equation; Banting 1922, the isolation of insulin; Cannon 1929, homeostasis; Hodgkin 1952 and Huxley 1952, the quantitative model of the action potential; Koshland 1958, induced fit; Mitchell 1961, chemiosmosis; Hotamisligil 1993, TNF-α in adipose tissue; Kahn 2006, a review of insulin resistance and β cells; DeFronzo 2009, the ominous octet. When citing in the essay, check the original bibliographic information; do not fabricate volume, issue, or page numbers from memory.


*Phase 1 Complete | HKU BME Bootcamp | 2026-07*
