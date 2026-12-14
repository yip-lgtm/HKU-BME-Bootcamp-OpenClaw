# Week 6 Notes — Phase 1 Integration（第一階段整合）

## 本週定位 Overview

本週是 Phase 1 的收官整合週：把前五週的化學 Chemistry、生物化學 Biochemistry、
細胞生物學 Cell Biology 與生理學 Physiology 串成一條完整的因果鏈。整合的重點
不是重背名詞，而是練習同一件事在不同尺度上的講法：一條化學鍵的能量，如何變成
一個細胞的膜電位，再變成一個器官的輸出，最後變成病人的症狀與工程師要量的訊號。

This week is the closing integration week of Phase 1: it links the Chemistry, Biochemistry, Cell Biology and Physiology of the first five weeks into one complete causal chain. The point of integration is not to memorise terms again, but to practise describing the same thing at different scales: how the energy of a chemical bond becomes the membrane potential of a cell, then the output of an organ, and finally a patient's symptoms and the signal an engineer must measure.

貫穿全週的主線有兩條。第一條是能量流 energy flow：葡萄糖氧化釋放的自由能，
經電子傳遞鏈 electron transport chain 轉成質子梯度，再經 ATP 合成酶轉成 ATP，
最後被離子泵、肌肉收縮與生物合成消耗。第二條是信息流 information flow：
DNA 序列經轉錄 transcription 與翻譯 translation 變成蛋白質，蛋白質的濃度與
修飾狀態再經信號傳遞 signal transduction 回過頭調控基因表達。臨床案例以
2 型糖尿病 type 2 diabetes mellitus 為主軸，因為它同時牽涉受體、膜轉運、
粒線體、內分泌反饋與心血管併發症，是檢驗整合能力最好的試金石。

Two main threads run through the whole week. The first is energy flow: the free energy released by glucose oxidation is converted by the electron transport chain into a proton gradient, then by ATP synthase into ATP, and is finally consumed by ion pumps, muscle contraction and biosynthesis. The second is information flow: a DNA sequence becomes protein through transcription and translation, and the concentration and modification state of proteins then regulate gene expression in return through signal transduction. The clinical case is centred on type 2 diabetes mellitus, because it simultaneously involves receptors, membrane transport, mitochondria, endocrine feedback and cardiovascular complications, making it the best touchstone for testing integrative ability.

讀完本週，你應該能做到三件事：第一，給任何一個生理現象，說出它在分子、細胞、
器官、系統四個層次各自的機制；第二，給一組數字（血糖、膜電位、ATP 產量），
能親手算出數量級並判斷是否合理；第三，給一個生物醫學工程問題（感測器、
人工胰臟、藥物傳遞），能指出它介入的是哪一層、會被哪一層的反饋抵消。

After reading this week, you should be able to do three things: first, given any physiological phenomenon, state its mechanism at each of the four levels of molecule, cell, organ and system; second, given a set of numbers (blood glucose, membrane potential, ATP yield), calculate the order of magnitude by hand and judge whether it is reasonable; third, given a biomedical engineering problem (a sensor, an artificial pancreas, drug delivery), point out which level it intervenes at and by which level's feedback it will be counteracted.

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 自由能 | Gibbs free energy | 判斷反應方向，ΔG 小於零為自發 |
| 化學滲透 | chemiosmosis | 質子梯度驅動 ATP 合成 |
| 氧化磷酸化 | oxidative phosphorylation | 電子傳遞鏈加 ATP 合成酶 |
| 中心法則 | central dogma | DNA 到 RNA 到蛋白質的信息流 |
| 結構與功能 | structure-function relationship | 摺疊決定活性與結合 |
| 穩態 | homeostasis | 負反饋維持內環境 |
| 胰島素抵抗 | insulin resistance | 受體後信號減弱，GLUT4 轉位不足 |
| 膜電位 | membrane potential | 靜息約負 70 毫伏 |
| 動作電位 | action potential | 鈉鉀離子流的快速電訊號 |
| 糖酵解 | glycolysis | 細胞質中葡萄糖裂解為丙酮酸 |
| 檸檬酸循環 | citric acid cycle | 乙醯輔酶 A 氧化產生 NADH |
| 基礎代謝率 | basal metabolic rate | 甲狀腺激素的主要系統效應 |
| 代謝綜合徵 | metabolic syndrome | 五項指標中三項異常 |
| 系統生物學 | systems biology | 用網絡與模型理解湧現性質 |
| 負反饋 | negative feedback | 輸出抑制輸入，穩定設定點 |
| 滲透壓 | osmotic pressure | 腎衰竭水腫的物理化學基礎 |

## 5 個核心心智模型

### 模型 1：能量流模型 Energy Flow Model — Mitchell 1961、Boyer 1997

機制 mechanism：Mitchell 1961 提出化學滲透假說，電子傳遞鏈把質子泵到
粒線體膜間隙，形成電化學梯度；質子順梯度回流時推動 ATP 合成酶的轉子，
Boyer 1997 的結合變化機制解釋了轉子如何輪流改變三個催化位點的構象。
熱力學決定方向（ΔG 小於零才自發），酶只降低活化能、加快速率，不改變 ΔG。

Mechanism: Mitchell (1961) proposed the chemiosmotic hypothesis, in which the electron transport chain pumps protons into the mitochondrial intermembrane space, forming an electrochemical gradient; as protons flow back down the gradient they drive the rotor of ATP synthase, and Boyer (1997)'s binding-change mechanism explains how the rotor alternately changes the conformation of the three catalytic sites. Thermodynamics determines direction (a reaction is spontaneous only when ΔG is less than zero); enzymes only lower the activation energy and speed up the rate, without changing ΔG.

具體數字：ATP 水解的標準自由能 ΔG°' 約負 30.5 kJ/mol，但在細胞內因
ATP 與 ADP 比值遠離平衡，實際值約負 50 kJ/mol（見 Deep Dive 1 的計算）。
一分子葡萄糖完全氧化產生約 30 至 32 分子 ATP；成人每天水解的 ATP 總量
約等於體重，即約 50 至 75 kg，全靠不斷再合成維持。

Concrete numbers: the standard free energy of ATP hydrolysis, ΔG°', is about −30.5 kJ/mol, but inside the cell, because the ATP-to-ADP ratio is far from equilibrium, the actual value is about −50 kJ/mol (see the calculation in Deep Dive 1). Complete oxidation of one glucose molecule produces about 30 to 32 ATP molecules; the total amount of ATP hydrolysed by an adult each day is about equal to body weight, that is, about 50 to 75 kg, maintained entirely by continual resynthesis.

BME 應用：粒線體疾病的診斷要量呼吸鏈複合體活性與乳酸堆積；組織工程支架
的細胞存活取決於氧擴散距離，超過約 200 微米的細胞會因缺氧轉向糖酵解。
設計植入式葡萄糖燃料電池時，可用功率上限正比於葡萄糖氧化通量，必須先算
能量流再談電路。

BME application: diagnosis of mitochondrial disease requires measuring respiratory chain complex activity and lactate accumulation; cell survival in a tissue-engineering scaffold depends on the oxygen diffusion distance, and cells more than about 200 micrometres away will switch to glycolysis because of hypoxia. When designing an implantable glucose fuel cell, the upper limit of usable power is proportional to the glucose oxidation flux, so the energy flow must be calculated before discussing the circuit.

### 模型 2：信息流模型 Information Flow Model — Crick 1958

機制：Crick 1958 提出中心法則，序列信息由 DNA 流向 RNA 再流向蛋白質，
不能由蛋白質倒流回核酸。調控發生在每一站：轉錄因子與增強子決定哪些基因
被讀，微小 RNA 決定信使 RNA 的壽命，磷酸化等翻譯後修飾決定蛋白質活性。
表觀遺傳修飾（DNA 甲基化、組蛋白修飾）不改序列，卻能長期改變可讀性。

Mechanism: Crick (1958) proposed the central dogma, in which sequence information flows from DNA to RNA and then to protein, and cannot flow back from protein to nucleic acid. Regulation occurs at every station: transcription factors and enhancers determine which genes are read, microRNAs determine the lifetime of messenger RNA, and post-translational modifications such as phosphorylation determine protein activity. Epigenetic modifications (DNA methylation, histone modifications) do not change the sequence, yet can change readability over the long term.

具體數字：人類基因組約 30 億鹼基對、約 2 萬個蛋白質編碼基因；一個典型
哺乳動物細胞每秒可合成數千條多肽。胰島素基因只在胰臟 β 細胞高表達，
靠的是 PDX1 等轉錄因子的組合，而非基因本身在其他細胞不存在。

Concrete numbers: the human genome has about 3 billion base pairs and about 20,000 protein-coding genes; a typical mammalian cell can synthesise thousands of polypeptides per second. The insulin gene is highly expressed only in pancreatic β cells, owing to a combination of transcription factors such as PDX1, rather than because the gene itself is absent from other cells.

BME 應用：基因治療與 mRNA 疫苗都是在信息流的不同站點「插入訊息」；
生物感測器若量的是轉錄產物，時間延遲以小時計，若量磷酸化蛋白則以分鐘計，
選哪一站決定了閉環控制的速度上限。

BME application: gene therapy and mRNA vaccines both 'insert a message' at different stations of the information flow; if a biosensor measures a transcription product, the time delay is measured in hours, whereas if it measures a phosphorylated protein it is measured in minutes, so which station is chosen determines the speed limit of closed-loop control.

### 模型 3：結構—功能模型 Structure-Function Model — Anfinsen 1973

機制：Anfinsen 1973 的熱力學假設指出，蛋白質的一級結構（胺基酸序列）
在給定環境下決定其天然三級摺疊。α 螺旋與 β 摺疊由氫鍵穩定，疏水核心由
疏水效應驅動，活性位點的幾何形狀決定底物專一性與催化速率。摺疊錯誤會
暴露疏水面，導致聚集，見於朊病毒與澱粉樣蛋白病。

Mechanism: Anfinsen (1973)'s thermodynamic hypothesis points out that a protein's primary structure (amino acid sequence) determines its native tertiary fold in a given environment. α helices and β sheets are stabilised by hydrogen bonds, the hydrophobic core is driven by the hydrophobic effect, and the geometry of the active site determines substrate specificity and catalytic rate. Misfolding exposes hydrophobic surfaces and leads to aggregation, as seen in prion and amyloid diseases.

具體數字：一個 100 個胺基酸的蛋白質，理論構象數天文數字般大，卻能在
毫秒至秒內摺疊完成，說明摺疊走的是有偏的能量漏斗而非隨機搜尋。單一
胺基酸取代即可致病：鐮刀型紅血球貧血只是 β 珠蛋白第 6 位穀胺酸變纈胺酸。

Concrete numbers: a protein of 100 amino acids has an astronomically large number of theoretical conformations, yet can finish folding within milliseconds to seconds, showing that folding follows a biased energy funnel rather than a random search. A single amino acid substitution can cause disease: sickle cell anaemia is merely glutamate changed to valine at position 6 of β-globin.

BME 應用：基於結構的藥物設計 structure-based drug design 用冷凍電鏡
cryo-EM 解出的膜蛋白結構找結合口袋；生物材料若用蛋白質支架，必須控制
摺疊與交聯，否則機械強度與細胞黏附都會漂移。

BME application: structure-based drug design uses membrane protein structures solved by cryo-EM to find binding pockets; if a biomaterial uses a protein scaffold, folding and crosslinking must be controlled, otherwise both mechanical strength and cell adhesion will drift.

### 模型 4：穩態維持模型 Homeostasis Model — Bernard 1865、Cannon 1932

機制：Bernard 1865 提出內環境 milieu intérieur 的恆定概念，Cannon 1932
正式命名 homeostasis。標準迴路是感受器 sensor、整合中樞 integrator、
效應器 effector 加負反饋：輸出偏離設定點時，修正作用與偏離方向相反。
血糖、體溫、血壓、血鈣都是同一迴路的不同實例，差別只在感測分子與時間常數。

Mechanism: Bernard (1865) proposed the concept of the constancy of the internal environment, the milieu intérieur, and Cannon (1932) formally named it homeostasis. The standard loop is a sensor, an integrator and an effector plus negative feedback: when the output deviates from the set point, the corrective action is opposite in direction to the deviation. Blood glucose, body temperature, blood pressure and blood calcium are all different instances of the same loop, differing only in the sensing molecule and the time constant.

具體數字：空腹血糖維持在約 3.9 至 5.5 mmol/L（70 至 99 mg/dL）；核心體溫
約 37 °C，波動通常小於 0.5 °C。迴路增益越高，穩態誤差越小，但延遲越大
越容易振盪，這與控制工程的穩定性判據完全同構。

Concrete numbers: fasting blood glucose is maintained at about 3.9 to 5.5 mmol/L (70 to 99 mg/dL); core body temperature is about 37 °C, with fluctuation usually less than 0.5 °C. The higher the loop gain, the smaller the steady-state error, but the greater the delay, the more easily it oscillates, which is completely isomorphic with the stability criteria of control engineering.

BME 應用：人工胰臟 closed-loop insulin delivery 本質上是把 β 細胞的
反饋迴路外包給感測器加算法；設計時必須處理感測延遲（皮下組織液落後血液
約 5 至 15 分鐘）與胰島素作用延遲，否則會過衝造成低血糖。

BME application: an artificial pancreas, or closed-loop insulin delivery, is in essence outsourcing the β cell's feedback loop to a sensor plus an algorithm; in design, the sensing delay (subcutaneous interstitial fluid lags behind blood by about 5 to 15 minutes) and the insulin action delay must be handled, otherwise overshoot will cause hypoglycaemia.

### 模型 5：層次組織模型 Hierarchical Organization — Hodgkin 1952

機制：生命按原子、分子、生物大分子、細胞器、細胞、組織、器官、系統、
有機體逐層組織，每一層都有下一層沒有的新性質，稱為湧現 emergent
properties。Hodgkin 1952 與 Huxley 以離子通道的電導方程重建了神經軸突
的動作電位，是「由分子層參數推導細胞層行為」的典範：通道蛋白的開關
機率，積分出毫秒級的電訊號，再積分出心跳與神經傳導。

Mechanism: life is organised level by level as atoms, molecules, biological macromolecules, organelles, cells, tissues, organs, systems and organisms, and each level has new properties that the level below does not, called emergent properties. Hodgkin (1952) and Huxley reconstructed the action potential of a nerve axon with conductance equations for ion channels, a paradigm of 'deriving cell-level behaviour from molecular-level parameters': the opening and closing probabilities of channel proteins integrate into a millisecond-scale electrical signal, which then integrates into heartbeat and nerve conduction.

具體數字：尺度跨越約十個數量級——化學鍵約 0.1 nm，蛋白質約 5 nm，
細胞約 10 微米，心臟約 10 cm。時間尺度同樣跨越：通道開關在微秒至毫秒，
轉錄調控在分鐘至小時，發育與老化在年。做模型前先問尺度，是避免張冠李戴
的第一步。

Concrete numbers: scale spans about ten orders of magnitude — a chemical bond is about 0.1 nm, a protein about 5 nm, a cell about 10 micrometres, and the heart about 10 cm. Time scale spans likewise: channel opening and closing occur in microseconds to milliseconds, transcriptional regulation in minutes to hours, and development and ageing in years. Asking about scale before building a model is the first step in avoiding mismatched comparisons.

BME 應用：多尺度建模 multiscale modelling 把離子通道模型、心肌細胞模型、
組織傳導模型與心電圖連起來，用於預測抗心律失常藥的系統效應；單看分子
結合力，預測不了折返性心律失常。

BME application: multiscale modelling links ion channel models, cardiomyocyte models, tissue conduction models and the electrocardiogram, and is used to predict the systemic effects of antiarrhythmic drugs; looking only at molecular binding affinity cannot predict reentrant arrhythmia.

```mermaid
mindmap
  root((Phase 1 整合))
    能量流
      葡萄糖氧化
      質子梯度
      ATP 合成
    信息流
      DNA 轉錄
      蛋白質翻譯
      信號傳遞
    結構功能
      蛋白質摺疊
      膜與通道
      藥物結合
    穩態
      負反饋
      血糖調控
      血壓調控
    層次組織
      分子到細胞
      細胞到器官
      器官到系統
```

## 3 個根本分歧

### 分歧 1：熱力學控制還是動力學控制

A 方（熱力學派）最強論證：所有自發過程都趨向自由能最低，細胞若不持續
輸入能量必然走向平衡即死亡；代謝途徑的方向幾乎總能由 ΔG 的正負預測，
例如 ATP 驅動的離子泵之所以逆梯度，是因為耦合反應的總 ΔG 為負。

Side A (the thermodynamics school), strongest argument: all spontaneous processes tend towards the lowest free energy, and if a cell does not continually input energy it will inevitably move towards equilibrium, that is, death; the direction of metabolic pathways can almost always be predicted from the sign of ΔG, for example an ATP-driven ion pump moves against the gradient because the total ΔG of the coupled reaction is negative.

B 方（動力學派）最強論證：許多熱力學上可行的反應在無酶時慢到不存在，
例如葡萄糖在空氣中氧化 ΔG 大幅為負，卻不會自燃；細胞實際走哪條路，
由酶的濃度、Km 與調控狀態決定，速率而非方向才是生理的控制點。

Side B (the kinetics school), strongest argument: many thermodynamically feasible reactions are so slow without an enzyme as to be non-existent, for example glucose oxidation in air has a greatly negative ΔG yet does not spontaneously combust; which route a cell actually takes is determined by enzyme concentration, Km and regulatory state, and rate rather than direction is the physiological control point.

含義 implication：工程上兩者都要算——先用熱力學確認方向與能量上限，
再用動力學（Michaelis-Menten 方程）估速率與瓶頸。只算 ΔG 的生物反應器
設計會高估產量，只看酶活性的藥物設計會忽略產物抑制把反應推回平衡。

Implication: in engineering both must be calculated — first use thermodynamics to confirm direction and the energy ceiling, then use kinetics (the Michaelis-Menten equation) to estimate rate and bottlenecks. A bioreactor design that calculates only ΔG will overestimate yield, and a drug design that looks only at enzyme activity will ignore product inhibition pushing the reaction back towards equilibrium.

### 分歧 2：基因決定論還是環境塑造

A 方（遺傳決定論）最強論證：單基因病如囊性纖維化、鐮刀型貧血，一個突變
即決定表型；雙生子研究顯示身高、2 型糖尿病易感性的遺傳度可達五至八成，
TCF7L2 等位點的風險效應在不同族群重複出現。

Side A (genetic determinism), strongest argument: in single-gene diseases such as cystic fibrosis and sickle cell anaemia, one mutation determines the phenotype; twin studies show that the heritability of height and of susceptibility to type 2 diabetes can reach fifty to eighty percent, and the risk effects of loci such as TCF7L2 recur in different populations.

B 方（環境派）最強論證：同卵雙生子也會不一致發病；2 型糖尿病在生活方式
西化後一代人內暴增，基因頻率不可能變得這麼快；表觀遺傳標記可被飲食、
壓力與年齡改寫，且部分可逆。

Side B (the environment school), strongest argument: even monozygotic twins can be discordant for disease; type 2 diabetes surged within one generation after lifestyles became Westernised, and gene frequencies cannot change that fast; epigenetic marks can be rewritten by diet, stress and age, and are partly reversible.

含義：對 BME 而言，風險預測模型必須同時放基因與環境變量，單用基因分型
的篩檢會漏掉可干預的部分；反過來，行為干預的療效評估也要按基因分層，
否則平均效應會掩蓋反應者與非反應者。

Implication: for BME, risk prediction models must include both genetic and environmental variables, and screening using genotyping alone will miss the intervenable part; conversely, evaluation of the efficacy of behavioural interventions must also be stratified by genotype, otherwise the average effect will mask responders and non-responders.

### 分歧 3：還原論還是整體論

A 方（還原論）最強論證：Hodgkin 1952 的通道模型、酶動力學、受體結合
曲線都證明，拆到分子層可以定量預測；現代藥物幾乎全部來自單一靶點的
還原論邏輯，劑量—反應關係清晰可測。

Side A (reductionism), strongest argument: Hodgkin (1952)'s channel model, enzyme kinetics and receptor binding curves all prove that dissecting down to the molecular level allows quantitative prediction; almost all modern drugs come from the reductionist logic of a single target, with clear and measurable dose-response relationships.

B 方（整體論／系統論）最強論證：心律失常、代謝綜合徵、癌症的表型不是
單一分子的函數；抑制一個節點常被網絡的補償迴路繞過，這是許多靶向藥
產生抗藥性的原因；湧現性質在定義上無法從零件清單讀出。

Side B (holism / systems theory), strongest argument: the phenotypes of arrhythmia, metabolic syndrome and cancer are not functions of a single molecule; inhibiting one node is often bypassed by the network's compensatory loops, which is why many targeted drugs develop resistance; emergent properties by definition cannot be read off a parts list.

含義：實務答案是分層還原加系統驗證——分子層找靶點，細胞與器官層用
模型和類器官驗證網絡效應，最後在人體層看終點。只做還原會在臨床試驗
後期失敗，只談整體則無法設計出可製造的干預。

Implication: the practical answer is layered reduction plus systems validation — find the target at the molecular level, validate network effects at the cell and organ levels with models and organoids, and finally look at endpoints at the human level. Doing only reduction will fail in late clinical trials, while talking only about the whole makes it impossible to design a manufacturable intervention.

## 10 個深度問題

1. 從原子結構解釋：為什麼碳是生命的骨架元素，而同族的矽不是？
   Explain from atomic structure: why is carbon the backbone element of life, while silicon, in the same group, is not?
2. 計算一分子葡萄糖完全氧化的 ATP 產量，並追蹤能量由化學鍵到 ATP 的每一步轉換與損耗。
   Calculate the ATP yield from complete oxidation of one glucose molecule, and trace every step of energy conversion and loss from chemical bonds to ATP.
3. 糖尿病如何同時造成細胞膜功能異常？把高血糖、糖基化、膜流動性與受體功能連成因果鏈。
   How does diabetes simultaneously cause abnormal cell membrane function? Link hyperglycaemia, glycation, membrane fluidity and receptor function into a causal chain.
4. 用擴散與滲透壓等物理化學原理，解釋腎衰竭的水腫、尿毒症與酸中毒症狀。
   Use physicochemical principles such as diffusion and osmotic pressure to explain the oedema, uraemia and acidosis symptoms of kidney failure.
5. 把 Hodgkin-Huxley 模型的離子基礎連到心律失常：哪個電流改變會造成哪種心律問題？
   Link the ionic basis of the Hodgkin-Huxley model to arrhythmia: which current change causes which kind of rhythm problem?
6. 甲狀腺激素如何同時影響分子層的代謝與系統層的心率？中間經過哪些層次？
   How does thyroid hormone simultaneously affect metabolism at the molecular level and heart rate at the system level? Which levels does it pass through in between?
7. 設計一個實驗，區分胰島素抵抗是出在膜受體層還是受體後信號層。
   Design an experiment to distinguish whether insulin resistance lies at the membrane receptor level or at the post-receptor signalling level.
8. 比較 Warburg 效應與正常氧化磷酸化：癌細胞為什麼放棄高效率的 ATP 產法？
   Compare the Warburg effect with normal oxidative phosphorylation: why do cancer cells abandon the highly efficient way of producing ATP?
9. 為什麼阿茲海默症等神經退行性疾病常伴隨能量代謝障礙？因果方向如何判定？
   Why are neurodegenerative diseases such as Alzheimer's disease often accompanied by disturbed energy metabolism? How is the direction of causality determined?
10. 把 Phase 1 全部概念整合進一個臨床案例：完整講述 2 型糖尿病的發病機制與工程介入點。
   Integrate all the Phase 1 concepts into one clinical case: give a complete account of the pathogenesis of type 2 diabetes and the points of engineering intervention.

## Deep Dive 1 從血糖到 ATP：完整能量流

葡萄糖進入肌肉與脂肪細胞靠 GLUT4 轉運蛋白，胰島素促使含 GLUT4 的囊泡
融合到細胞膜，轉運能力可在數分鐘內上升數倍。進入細胞後，己糖激酶
hexokinase 立即把葡萄糖磷酸化為葡萄糖-6-磷酸，帶電荷的產物出不了膜，
等於把燃料鎖在細胞內。之後糖酵解在細胞質把一分子葡萄糖裂成兩分子
丙酮酸 pyruvate，淨得 2 ATP 與 2 NADH；丙酮酸進入粒線體，經丙酮酸
脫氫酶變成乙醯輔酶 A，再進檸檬酸循環，每圈產生 3 NADH、1 FADH2、
1 GTP。NADH 與 FADH2 把電子交給電子傳遞鏈，氧是最後的電子受體。

Glucose enters muscle and fat cells via the GLUT4 transporter protein; insulin causes GLUT4-containing vesicles to fuse with the cell membrane, and transport capacity can rise several-fold within minutes. After entering the cell, hexokinase immediately phosphorylates glucose to glucose-6-phosphate, and the charged product cannot leave the membrane, which is equivalent to locking the fuel inside the cell. Glycolysis then splits one glucose molecule into two pyruvate molecules in the cytoplasm, with a net gain of 2 ATP and 2 NADH; pyruvate enters the mitochondria, is converted by pyruvate dehydrogenase into acetyl-CoA, and then enters the citric acid cycle, each turn producing 3 NADH, 1 FADH2 and 1 GTP. NADH and FADH2 hand their electrons to the electron transport chain, and oxygen is the final electron acceptor.

能量帳要這樣算：現代 P/O 比值下，NADH 約值 2.5 ATP，FADH2 約值 1.5 ATP。
糖酵解的細胞質 NADH 若經蘋果酸—天門冬胺酸穿梭進入粒線體值 2.5，
經甘油磷酸穿梭只值 1.5，這就是總產量有 30 與 32 兩種說法的原因，
不是算錯，而是穿梭路徑不同。

The energy account is calculated as follows: at modern P/O ratios, NADH is worth about 2.5 ATP and FADH2 about 1.5 ATP. If the cytoplasmic NADH from glycolysis enters the mitochondria via the malate-aspartate shuttle it is worth 2.5, whereas via the glycerol phosphate shuttle it is worth only 1.5, which is why the total yield is quoted as both 30 and 32 — not a miscalculation, but different shuttle pathways.

ATP 在細胞內的實際水解自由能比標準值更負，因為細胞把 ATP／ADP 比值
維持在遠離平衡的位置：

The actual free energy of ATP hydrolysis inside the cell is more negative than the standard value, because the cell maintains the ATP/ADP ratio far from equilibrium:

$$
\Delta G = \Delta G^{\circ\prime} + RT \ln \frac{[\mathrm{ADP}][\mathrm{P_i}]}{[\mathrm{ATP}]}
$$

變量定義：ΔG°' 為標準自由能變化（約負 30.5 kJ/mol），R 為氣體常數
8.314 J/(mol·K)，T 為絕對溫度（310 K），方括號為莫耳濃度。
數值例子：取 ATP 5 mmol/L、ADP 0.5 mmol/L、無機磷酸 5 mmol/L，
比值等於 (0.0005 × 0.005) / 0.005 = 0.0005 mol/L，RT ln 比值約
2.58 × (負 7.6) = 負 19.6 kJ/mol，總 ΔG 約負 50.1 kJ/mol。
這表示細胞花能量維持高 ATP 比值，換來每個 ATP 更大的做功能力；
粒線體功能障礙時比值下降，ATP「貶值」，離子泵先受害。

Variable definitions: ΔG°' is the standard free energy change (about −30.5 kJ/mol), R is the gas constant 8.314 J/(mol·K), T is the absolute temperature (310 K), and the square brackets denote molar concentrations. Numerical example: taking ATP 5 mmol/L, ADP 0.5 mmol/L and inorganic phosphate 5 mmol/L, the ratio equals (0.0005 × 0.005) / 0.005 = 0.0005 mol/L, RT ln ratio is about 2.58 × (−7.6) = −19.6 kJ/mol, and the total ΔG is about −50.1 kJ/mol. This means the cell spends energy maintaining a high ATP ratio in exchange for greater work capacity from each ATP; when mitochondrial function is impaired the ratio falls, ATP is 'devalued', and ion pumps are the first to suffer.

真實案例：二甲雙胍 metformin 抑制電子傳遞鏈複合體 I，輕微降低肝細胞
ATP、升高 AMP，從而活化 AMPK 能量感測器，抑制肝臟糖異生。這是直接
操縱能量流來治病的藥物，也解釋了它罕見但嚴重的乳酸酸中毒副作用——
電子傳遞受阻時，丙酮酸被迫轉成乳酸。

Real case: metformin inhibits complex I of the electron transport chain, slightly lowering hepatocyte ATP and raising AMP, thereby activating the AMPK energy sensor and suppressing hepatic gluconeogenesis. It is a drug that treats disease by directly manipulating energy flow, and this also explains its rare but serious side effect of lactic acidosis — when electron transport is blocked, pyruvate is forced to convert into lactate.

```mermaid
flowchart LR
  A[血糖 Glucose] --> B[GLUT4 轉運]
  B --> C[葡萄糖-6-磷酸]
  C --> D[糖酵解 Glycolysis]
  D --> E[丙酮酸 Pyruvate]
  E --> F[乙醯輔酶 A]
  F --> G[檸檬酸循環]
  G --> H[電子傳遞鏈]
  H --> I[質子梯度]
  I --> J[ATP 合成酶]
  J --> K[ATP 供細胞工作]
```

## Deep Dive 2 膜結構—功能整合

細胞膜是磷脂雙層加蛋白質的流動鑲嵌模型：疏水尾相對形成屏障，親水頭
朝向水相。屏障功能維持離子梯度與膜電位；信息功能由受體、通道與轉運
蛋白承擔。兩種功能共用同一塊膜，所以膜脂組成一變，兩者同時受影響——
膽固醇含量改變膜流動性，進而改變受體聚集與信號效率。

The cell membrane is the fluid mosaic model of a phospholipid bilayer plus proteins: hydrophobic tails face each other to form a barrier, and hydrophilic heads face the aqueous phase. The barrier function maintains ion gradients and membrane potential; the information function is borne by receptors, channels and transporter proteins. The two functions share the same membrane, so once the membrane lipid composition changes, both are affected at the same time — cholesterol content changes membrane fluidity, which in turn changes receptor clustering and signalling efficiency.

靜息膜電位主要由鉀離子梯度決定，Nernst 1888 的方程給出單一離子的
平衡電位：

The resting membrane potential is determined mainly by the potassium ion gradient, and Nernst (1888)'s equation gives the equilibrium potential for a single ion:

$$
E_K = \frac{RT}{zF} \ln \frac{[K^+]_{out}}{[K^+]_{in}}
$$

變量定義：z 為離子價數（鉀為正 1），F 為法拉第常數 96485 C/mol，
濃度分別為膜外與膜內。數值例子：37 °C 時 RT/F 換算為常用對數係數
約 61.5 mV，膜外鉀 4 mmol/L、膜內 140 mmol/L，
E_K = 61.5 × log10(4/140) = 61.5 × (負 1.54) ≈ 負 95 mV。
實際靜息電位約負 70 mV，因為膜對鈉也有少量通透性，把電位往鈉的
平衡電位（約正 60 mV）拉。腎衰竭高血鉀時膜外鉀升到 7 mmol/L，
E_K 變為 61.5 × log10(7/140) ≈ 負 80 mV，細胞去極化、鈉通道失活，
這就是高血鉀造成心電圖改變與心律失常的分子原因。

Variable definitions: z is the ion valence (potassium is +1), F is the Faraday constant 96485 C/mol, and the concentrations are those outside and inside the membrane respectively. Numerical example: at 37 °C, RT/F converted to a common-logarithm coefficient is about 61.5 mV; with extracellular potassium 4 mmol/L and intracellular 140 mmol/L, E_K = 61.5 × log10(4/140) = 61.5 × (−1.54) ≈ −95 mV. The actual resting potential is about −70 mV, because the membrane is also slightly permeable to sodium, pulling the potential towards the sodium equilibrium potential (about +60 mV). When extracellular potassium rises to 7 mmol/L in hyperkalaemia of kidney failure, E_K becomes 61.5 × log10(7/140) ≈ −80 mV, cells depolarise and sodium channels inactivate, which is the molecular reason hyperkalaemia causes electrocardiogram changes and arrhythmia.

真實案例：囊性纖維化的 CFTR 氯離子通道突變，氣道上皮氯與水分泌不足，
黏液變稠；胰島素抵抗時受體數量與後續信號同時下調；局部麻醉藥阻斷
電壓門控鈉通道。BME 應用包括膜蛋白冷凍電鏡結構測定、脂質納米顆粒
藥物傳遞（mRNA 疫苗正是靠脂質外殼跨膜），以及用受體原理做的生物感測器。

Real case: in cystic fibrosis, mutation of the CFTR chloride channel causes insufficient chloride and water secretion by airway epithelium and thickened mucus; in insulin resistance, receptor number and downstream signalling are downregulated at the same time; local anaesthetics block voltage-gated sodium channels. BME applications include cryo-EM structure determination of membrane proteins, lipid nanoparticle drug delivery (mRNA vaccines rely precisely on a lipid shell to cross the membrane), and biosensors made using receptor principles.

```mermaid
graph TD
  A[磷脂雙層] --> B[屏障功能]
  A --> C[信息功能]
  B --> D[離子梯度]
  B --> E[膜電位負70毫伏]
  C --> F[受體信號]
  C --> G[離子通道]
  C --> H[轉運蛋白 GLUT4]
  D --> I[鈉鉀泵耗 ATP]
  F --> J[細胞反應]
  G --> J
  H --> J
```

## Deep Dive 3 從分子到系統：甲狀腺激素

甲狀腺分泌 T4，在周邊組織轉成活性更強的 T3。T3 是脂溶性小分子，
直接穿膜進核，結合核受體，改變一整批基因的轉錄速率：鈉鉀泵、粒線體
蛋白、β 腎上腺素受體的合成都上升。分子層的「多做泵、多做粒線體」，
在細胞層變成耗氧與產熱上升，在器官層變成心率與心輸出量上升，
在系統層變成基礎代謝率上升、體重下降、怕熱。

The thyroid secretes T4, which is converted in peripheral tissues into the more active T3. T3 is a small lipid-soluble molecule that crosses the membrane directly into the nucleus, binds nuclear receptors, and changes the transcription rate of a whole batch of genes: synthesis of the sodium-potassium pump, mitochondrial proteins and β-adrenergic receptors all rises. The molecular level's 'make more pumps, make more mitochondria' becomes increased oxygen consumption and heat production at the cell level, increased heart rate and cardiac output at the organ level, and increased basal metabolic rate, weight loss and heat intolerance at the system level.

心輸出量的系統帳很簡單：

The system account for cardiac output is very simple:

$$
\mathrm{CO} = \mathrm{HR} \times \mathrm{SV}
$$

變量定義：CO 為心輸出量（L/min），HR 為心率（次/min），SV 為每搏
輸出量（L/次）。數值例子：靜息 HR 70、SV 0.07 L，CO 約 4.9 L/min。
甲狀腺功能亢進時 HR 升到 100、SV 升到 0.08 L，CO 約 8.0 L/min，
增幅超過六成，心臟長期超負荷可致心房顫動與心衰竭——一個核受體的
轉錄效應，最後以心臟科急症收場，這就是層次整合的威力。

Variable definitions: CO is cardiac output (L/min), HR is heart rate (beats/min), and SV is stroke volume (L/beat). Numerical example: at rest HR 70 and SV 0.07 L, so CO is about 4.9 L/min. In hyperthyroidism HR rises to 100 and SV to 0.08 L, so CO is about 8.0 L/min, an increase of more than sixty percent, and long-term cardiac overload can lead to atrial fibrillation and heart failure — a transcriptional effect of a nuclear receptor ends as a cardiology emergency, which is the power of level integration.

真實案例：甲狀腺功能減退患者怕冷、體重上升、心率慢、反應遲鈍，
補充左旋甲狀腺素後數週內逐層逆轉；劑量過高則複製甲亢症狀。
工程含義：穿戴式裝置量到的靜息心率與皮膚溫度長期漂移，可以是
甲狀腺狀態的早期訊號，但必須排除感染、壓力與睡眠等混雜因素，
這是把生理模型放進訊號處理的典型練習。

Real case: patients with hypothyroidism feel cold, gain weight, have a slow heart rate and sluggish responses, and these reverse level by level within weeks after levothyroxine supplementation; too high a dose replicates the symptoms of hyperthyroidism. Engineering implication: long-term drift in resting heart rate and skin temperature measured by a wearable device can be an early signal of thyroid status, but confounding factors such as infection, stress and sleep must be excluded, which is a typical exercise in putting a physiological model into signal processing.

```mermaid
sequenceDiagram
  participant T as 甲狀腺
  participant B as 血液 T4
  participant N as 細胞核受體
  participant M as 粒線體與離子泵
  participant H as 心臟
  T->>B: 分泌 T4
  B->>N: 轉成 T3 進核結合
  N->>M: 轉錄上升 合成增加
  M->>H: 耗氧產熱上升
  H->>H: 心率與輸出量上升
```

## Deep Dive 4 系統生物學視角

還原論逐個研究分子，系統生物學研究網絡行為。反覆出現的網絡模體
network motifs 有三種基本型：負反饋帶來穩定與適應，正反饋帶來
雙穩態與記憶（細胞分化、血液凝固），前饋環路控制信號的時間與幅度
（例如胰島素同時啟動葡萄糖攝取與抑制肝糖輸出）。同一個模體在不同
組織重複使用，認出模體就能預測擾動的傳播方式。

Reductionism studies molecules one by one, while systems biology studies network behaviour. Recurring network motifs come in three basic types: negative feedback brings stability and adaptation, positive feedback brings bistability and memory (cell differentiation, blood clotting), and feedforward loops control the timing and amplitude of signals (for example insulin simultaneously activates glucose uptake and suppresses hepatic glucose output). The same motif is reused in different tissues, and recognising the motif lets one predict how a perturbation will propagate.

酶動力學是網絡的邊權重，Michaelis 1913 與 Menten 的方程描述
單一酶的速率飽和：

Enzyme kinetics is the edge weight of the network, and the equation of Michaelis (1913) and Menten describes the rate saturation of a single enzyme:

$$
v = \frac{V_{max}[S]}{K_m + [S]}
$$

變量定義：v 為反應速率，Vmax 為底物飽和時的最大速率，[S] 為底物
濃度，Km 為速率達一半時的底物濃度。數值例子：己糖激酶 Km 約
0.1 mmol/L，細胞內葡萄糖約 5 mmol/L，遠高於 Km，酶近乎飽和，
速率由酶量決定；肝臟葡萄糖激酶 Km 約 10 mmol/L，在生理血糖範圍內
速率隨血糖近線性上升，正好做血糖感測器。同一個方程，參數不同，
一個做「鎖燃料」，一個做「量血糖」，這是參數即功能的最佳示範。

Variable definitions: v is the reaction rate, Vmax is the maximum rate when substrate is saturating, [S] is the substrate concentration, and Km is the substrate concentration at which the rate reaches half. Numerical example: hexokinase has a Km of about 0.1 mmol/L and intracellular glucose is about 5 mmol/L, far above Km, so the enzyme is nearly saturated and the rate is determined by enzyme amount; hepatic glucokinase has a Km of about 10 mmol/L, and within the physiological blood glucose range its rate rises almost linearly with blood glucose, exactly suiting it to be a blood glucose sensor. The same equation with different parameters: one 'locks in fuel', the other 'measures blood glucose' — the best demonstration that parameters are function.

真實案例：抗癌藥抑制單一激酶後，網絡常經平行路徑恢復信號，臨床上
改用聯合用藥同時堵兩條路；生物標誌物也由單一分子走向組合面板。
對 BME 的含義是：設計閉環控制器或藥物傳遞系統前，先畫網絡圖找
補償迴路，否則干預會被系統「繞過去」。

Real case: after an anticancer drug inhibits a single kinase, the network often restores signalling via a parallel pathway, and clinically combination therapy is used to block two routes at once; biomarkers are likewise moving from single molecules to combined panels. The implication for BME is: before designing a closed-loop controller or a drug delivery system, first draw the network diagram to find compensatory loops, otherwise the intervention will be 'bypassed' by the system.

```mermaid
stateDiagram-v2
  [*] --> 穩態
  穩態 --> 擾動: 進食或壓力
  擾動 --> 補償: 負反饋啟動
  補償 --> 穩態: 回到設定點
  擾動 --> 失代償: 反饋不足
  失代償 --> 疾病: 慢性高血糖
  疾病 --> 補償: 藥物與生活干預
```

## Deep Dive 5 臨床案例：代謝綜合徵

代謝綜合徵是五項指標中三項以上異常：腰圍增加（亞洲標準男 90 cm、
女 80 cm 以上）、血壓 130/85 mmHg 以上、空腹血糖 100 mg/dL 以上、
三酸甘油酯 150 mg/dL 以上、HDL 膽固醇偏低（男低於 40、女低於
50 mg/dL）。它不是單一疾病，而是胰島素抵抗在不同器官的投影：
脂肪組織發炎釋放細胞因子，肝臟過量生產 VLDL，血管內皮功能受損，
最終走向動脈粥樣硬化與心血管事件。

Metabolic syndrome is abnormality in three or more of five indicators: increased waist circumference (Asian standard, men 90 cm or above, women 80 cm or above), blood pressure 130/85 mmHg or above, fasting blood glucose 100 mg/dL or above, triglycerides 150 mg/dL or above, and low HDL cholesterol (men below 40, women below 50 mg/dL). It is not a single disease but the projection of insulin resistance onto different organs: adipose tissue inflammation releases cytokines, the liver overproduces VLDL, and vascular endothelial function is impaired, ultimately leading to atherosclerosis and cardiovascular events.

酸鹼與緩衝是同一案例的另一面，Henderson 與 Hasselbalch 的方程
把 pH 與緩衝對比例連起來：

Acid-base and buffering are another face of the same case, and the equation of Henderson and Hasselbalch links pH to the ratio of a buffer pair:

$$
\mathrm{pH} = \mathrm{p}K_a + \log_{10} \frac{[\mathrm{A^-}]}{[\mathrm{HA}]}
$$

變量定義：pKa 為酸的解離常數負對數，[A-] 與 [HA] 為共軛鹼與酸的
濃度。數值例子：碳酸氫鹽系統 pKa 約 6.1，血漿碳酸氫鹽 24 mmol/L、
溶解二氧化碳約 1.2 mmol/L，比例 20，log10 約 1.3，pH 約 7.4，
與實測吻合。糖尿病酮酸中毒時酮酸消耗碳酸氫鹽至 10 mmol/L，
比例降到約 8.3，pH 約 7.0，病人以深快呼吸（Kussmaul 呼吸）
排出二氧化碳代償——化學方程直接預測了床邊體徵。

Variable definitions: pKa is the negative logarithm of the acid dissociation constant, and [A-] and [HA] are the concentrations of the conjugate base and acid. Numerical example: the bicarbonate system has a pKa of about 6.1, plasma bicarbonate is 24 mmol/L and dissolved carbon dioxide about 1.2 mmol/L, giving a ratio of 20, log10 about 1.3, and pH about 7.4, matching the measured value. In diabetic ketoacidosis, ketoacids consume bicarbonate down to 10 mmol/L, the ratio falls to about 8.3 and pH to about 7.0, and the patient compensates with deep, rapid breathing (Kussmaul breathing) to expel carbon dioxide — a chemical equation directly predicts a bedside sign.

治療也按層次排：分子層二甲雙胍活化 AMPK，細胞層噻唑烷二酮類提高
胰島素敏感性，器官層 ACE 抑制劑降壓護腎，系統層飲食運動減重。
工程介入包括連續血糖監測 CGM、智能胰島素泵、以及用腰圍與血壓的
長期趨勢做風險預警的穿戴系統。

Treatment is also arranged by level: at the molecular level metformin activates AMPK, at the cell level thiazolidinediones improve insulin sensitivity, at the organ level ACE inhibitors lower blood pressure and protect the kidneys, and at the system level diet and exercise reduce weight. Engineering interventions include continuous glucose monitoring (CGM), smart insulin pumps, and wearable systems that use long-term trends in waist circumference and blood pressure for risk early warning.

```mermaid
classDiagram
  class 代謝綜合徵
  class 胰島素抵抗
  class 血脂異常
  class 高血壓
  class 高血糖
  class 心血管疾病
  代謝綜合徵 --> 胰島素抵抗
  代謝綜合徵 --> 血脂異常
  代謝綜合徵 --> 高血壓
  代謝綜合徵 --> 高血糖
  胰島素抵抗 --> 心血管疾病
  血脂異常 --> 心血管疾病
  高血壓 --> 心血管疾病
```

## 詳解 1 碳為什麼是生命骨架

碳原子序 6，價電子 4 個，能同時形成四條共價鍵，幾何上可排成鏈、環、
分支與雙鍵三鍵，組合數遠超其他元素。碳—碳鍵能約 348 kJ/mol，
碳—氫、碳—氧鍵能相近，分子既穩定又能在酶催化下重排；氧化產物
二氧化碳是氣體，易排出體外。同族的矽雖也有四個價電子，但矽—矽鍵
弱得多（約 226 kJ/mol），矽—氧鍵卻過強，氧化產物二氧化矽是固體
石英，無法循環。再加上碳與氫、氧、氮的電負度差適中，能形成氫鍵
網絡維持蛋白質與 DNA 的弱相互作用——強共價鍵做骨架、弱鍵做調控，
這個組合矽給不了。所以碳基生命是化學性質的必然，而非偶然。

Carbon has atomic number 6 and 4 valence electrons, and can form four covalent bonds simultaneously, geometrically arranged as chains, rings, branches and double and triple bonds, with far more combinations than other elements. The carbon-carbon bond energy is about 348 kJ/mol, and carbon-hydrogen and carbon-oxygen bond energies are similar, so molecules are both stable and able to rearrange under enzyme catalysis; the oxidation product carbon dioxide is a gas and is easily expelled from the body. Silicon, in the same group, also has four valence electrons, but the silicon-silicon bond is much weaker (about 226 kJ/mol) while the silicon-oxygen bond is too strong, and the oxidation product silicon dioxide is solid quartz, which cannot cycle. In addition, the electronegativity differences between carbon and hydrogen, oxygen and nitrogen are moderate, allowing hydrogen-bond networks that maintain the weak interactions of proteins and DNA — strong covalent bonds as the backbone and weak bonds for regulation is a combination silicon cannot provide. Carbon-based life is therefore a necessity of chemical properties, not a coincidence.

## 詳解 2 葡萄糖氧化的 ATP 帳

逐步清點（每分子葡萄糖）：糖酵解淨得 2 ATP 加 2 細胞質 NADH；
丙酮酸脫氫酶兩圈得 2 NADH；檸檬酸循環兩圈得 6 NADH、2 FADH2、
2 GTP。合計 NADH 10（其中細胞質 2）、FADH2 2、底物層磷酸化
4（2 ATP 加 2 GTP）。以 NADH 值 2.5、FADH2 值 1.5 計算：
粒線體 NADH 8 × 2.5 = 20，FADH2 2 × 1.5 = 3，底物層 4，
細胞質 NADH 經蘋果酸穿梭 2 × 2.5 = 5，總計 32；經甘油磷酸
穿梭則 2 × 1.5 = 3，總計 30。能量效率：葡萄糖完全氧化 ΔG 約
負 2870 kJ/mol，32 個 ATP 以細胞內每 個約 50 kJ 計共保存約
1600 kJ，效率約 56%，其餘以熱散失並維持體溫。損耗點包括質子
漏、穿梭成本與把丙酮酸等代謝物搬進粒線體的運輸成本。

Counting step by step (per glucose molecule): glycolysis nets 2 ATP plus 2 cytoplasmic NADH; two turns of pyruvate dehydrogenase give 2 NADH; two turns of the citric acid cycle give 6 NADH, 2 FADH2 and 2 GTP. In total there are 10 NADH (of which 2 are cytoplasmic), 2 FADH2, and 4 from substrate-level phosphorylation (2 ATP plus 2 GTP). Calculating with NADH worth 2.5 and FADH2 worth 1.5: mitochondrial NADH 8 × 2.5 = 20, FADH2 2 × 1.5 = 3, substrate-level 4, and cytoplasmic NADH via the malate shuttle 2 × 2.5 = 5, for a total of 32; via the glycerol phosphate shuttle it is 2 × 1.5 = 3, for a total of 30. Energy efficiency: complete glucose oxidation has a ΔG of about −2870 kJ/mol, and 32 ATP at about 50 kJ each inside the cell store about 1600 kJ in total, an efficiency of about 56%, with the rest lost as heat and maintaining body temperature. Points of loss include proton leak, shuttle costs, and the transport cost of moving metabolites such as pyruvate into the mitochondria.

## 詳解 3 糖尿病與細胞膜異常

因果鏈分四步。第一，慢性高血糖使蛋白質非酶糖基化，生成晚期糖基化
終產物 AGEs，修飾膜蛋白與受體，改變其構象與壽命。第二，膜脂組成
改變：膽固醇與飽和脂肪酸比例上升，膜流動性下降，胰島素受體聚集與
GLUT4 囊泡融合效率降低。第三，氧化應激上升，活性氧攻擊膜脂造成
脂質過氧化，通道與泵的巰基被氧化失活。第四，紅血球膜糖基化使
HbA1c 上升，它同時是監測指標：估計平均血糖 eAG（mg/dL）約等於
28.7 × HbA1c 百分比減 46.7，HbA1c 7% 對應約 154 mg/dL。
所以膜異常既是高血糖的結果，又反過來加重胰島素抵抗，形成正反饋
惡性循環；工程上量測膜流動性或 AGE 自體螢光，可做併發症的早期指標。

The causal chain has four steps. First, chronic hyperglycaemia causes non-enzymatic glycation of proteins, generating advanced glycation end products (AGEs) that modify membrane proteins and receptors and change their conformation and lifetime. Second, membrane lipid composition changes: the proportions of cholesterol and saturated fatty acids rise, membrane fluidity falls, and the efficiency of insulin receptor clustering and GLUT4 vesicle fusion decreases. Third, oxidative stress rises, and reactive oxygen species attack membrane lipids causing lipid peroxidation, while the sulfhydryl groups of channels and pumps are oxidised and inactivated. Fourth, glycation of the red blood cell membrane raises HbA1c, which is also a monitoring indicator: estimated average glucose, eAG (mg/dL), is approximately 28.7 × the HbA1c percentage minus 46.7, so HbA1c 7% corresponds to about 154 mg/dL. Membrane abnormality is thus both a result of hyperglycaemia and, in turn, aggravates insulin resistance, forming a positive-feedback vicious cycle; in engineering, measuring membrane fluidity or AGE autofluorescence can serve as an early indicator of complications.

## 詳解 4 腎衰竭的物理化學

腎臟做四件事：排廢物、調水鹽、調酸鹼、分泌激素（紅血球生成素、
活化維生素 D）。衰竭後逐項對應症狀：尿素與肌酐排不出，血中堆積
造成尿毒症（噁心、瘙癢、意識障礙）；鈉水排不出，細胞外液擴張，
造成水腫與高血壓；氫離子排不出、碳酸氫鹽重吸收不足，造成代謝性
酸中毒與代償性深呼吸；鉀排不出造成高血鉀，心肌膜電位去極化
（見 Deep Dive 2 的 Nernst 計算），心電圖 T 波高尖甚至心搏停止。
滲透壓可用 van't Hoff 關係估算：

The kidneys do four things: excrete waste, regulate water and salt, regulate acid-base, and secrete hormones (erythropoietin, activated vitamin D). After failure, the symptoms correspond item by item: urea and creatinine cannot be excreted and accumulate in the blood, causing uraemia (nausea, itching, disturbed consciousness); sodium and water cannot be excreted, extracellular fluid expands, causing oedema and hypertension; hydrogen ions cannot be excreted and bicarbonate reabsorption is insufficient, causing metabolic acidosis and compensatory deep breathing; potassium cannot be excreted, causing hyperkalaemia, depolarisation of the cardiomyocyte membrane potential (see the Nernst calculation in Deep Dive 2), tall peaked T waves on the electrocardiogram and even cardiac arrest. Osmotic pressure can be estimated with the van't Hoff relation:

$$
\pi = RT \sum_i c_i
$$

變量定義：π 為滲透壓，c_i 為各溶質莫耳濃度。血漿滲透壓約
285 mOsm/kg，換算約 7.3 atm；白蛋白提供的膠體滲透壓只有約
25 mmHg，卻是決定水分留在血管內的關鍵小量——腎病症候群漏蛋白
時膠體滲透壓下降，水分外滲成水腫。透析機的原理正是把這條方程
工程化：用半透膜與透析液濃度梯度，替腎臟做擴散與超濾。

Variable definitions: π is the osmotic pressure and c_i is the molar concentration of each solute. Plasma osmotic pressure is about 285 mOsm/kg, equivalent to about 7.3 atm; the colloid osmotic pressure provided by albumin is only about 25 mmHg, yet it is the key small quantity that determines whether water stays inside blood vessels — when protein leaks in nephrotic syndrome, colloid osmotic pressure falls and water seeps out to form oedema. The principle of the dialysis machine is precisely engineering this equation: using a semipermeable membrane and a dialysate concentration gradient to perform diffusion and ultrafiltration in place of the kidneys.

## 詳解 5 Hodgkin-Huxley 與心律失常

Hodgkin 1952 的模型把膜電流拆成鈉、鉀、漏電流三部分，各由電導與
驅動力決定。心室肌動作電位分五期：0 期快鈉內流快速去極化，
1 期瞬時鉀外流，2 期平台期鈣內流與鉀外流平衡，3 期延遲整流鉀
外流復極，4 期靜息。對應到心律失常：鈉通道功能下降使傳導變慢，
易形成折返迴路；鉀電流減弱使動作電位延長，QT 間期拉長，易觸發
尖端扭轉型室速；鈣處理異常（肌漿網漏鈣）產生延遲後去極化，
觸發異位搏動。心室顫動是多個折返子波在心室亂竄，電除顫的原理是
一次大電流讓所有細胞同時去極化、同時進入不應期，熄滅所有子波，
讓竇房結重新接管。抗心律失常藥分類正對應電流：I 類堵鈉、II 類
阻 β 受體、III 類堵鉀延長不應期、IV 類堵鈣。

Hodgkin (1952)'s model splits membrane current into three parts — sodium, potassium and leak currents — each determined by conductance and driving force. The ventricular muscle action potential has five phases: phase 0 is rapid depolarisation from fast sodium influx, phase 1 is transient potassium efflux, phase 2 is the plateau phase where calcium influx and potassium efflux balance, phase 3 is repolarisation from delayed rectifier potassium efflux, and phase 4 is rest. Corresponding to arrhythmia: reduced sodium channel function slows conduction and easily forms reentrant circuits; weakened potassium current prolongs the action potential and lengthens the QT interval, easily triggering torsades de pointes ventricular tachycardia; abnormal calcium handling (sarcoplasmic reticulum calcium leak) produces delayed afterdepolarisations and triggers ectopic beats. Ventricular fibrillation is multiple reentrant wavelets running chaotically in the ventricles, and the principle of electrical defibrillation is that one large current depolarises all cells simultaneously and puts them into the refractory period simultaneously, extinguishing all wavelets and letting the sinoatrial node take over again. The classification of antiarrhythmic drugs corresponds exactly to the currents: class I blocks sodium, class II blocks β receptors, class III blocks potassium to prolong the refractory period, and class IV blocks calcium.

## 詳解 6 甲狀腺激素的跨層次作用

分子層：T3 結合核受體，改變轉錄，鈉鉀泵與粒線體蛋白合成上升，
β 受體數量上升使組織對腎上腺素更敏感。細胞層：泵耗 ATP 上升，
粒線體呼吸加快，耗氧與產熱上升，脂肪分解與糖異生加速。器官層：
心率與收縮力上升，心輸出量由約 5 L/min 可升到 8 L/min 以上；
腸蠕動加快；骨轉換加速。系統層：基礎代謝率上升、體重下降、
怕熱多汗、手抖、情緒亢奮。關鍵在於同一個轉錄程序在不同組織讀出
不同表型，因為各組織的受體亞型與輔因子不同。反饋在垂體層：
T3 抑制 TSH 分泌，所以甲亢時 TSH 低、甲減時 TSH 高，臨床量 TSH
比直接量 T3 更敏感，這是負反饋迴路增益的直接應用。

Molecular level: T3 binds nuclear receptors and changes transcription, synthesis of the sodium-potassium pump and mitochondrial proteins rises, and increased β receptor number makes tissues more sensitive to adrenaline. Cell level: pump ATP consumption rises, mitochondrial respiration speeds up, oxygen consumption and heat production rise, and lipolysis and gluconeogenesis accelerate. Organ level: heart rate and contractility rise, and cardiac output can rise from about 5 L/min to above 8 L/min; intestinal peristalsis speeds up; bone turnover accelerates. System level: basal metabolic rate rises, weight falls, with heat intolerance, sweating, hand tremor and emotional excitement. The key is that the same transcriptional programme reads out different phenotypes in different tissues, because receptor subtypes and cofactors differ among tissues. Feedback is at the pituitary level: T3 suppresses TSH secretion, so TSH is low in hyperthyroidism and high in hypothyroidism, and clinically measuring TSH is more sensitive than measuring T3 directly, which is a direct application of negative-feedback loop gain.

## 詳解 7 區分受體層與受體後抵抗的實驗

設計思路是沿信號鏈逐站量測。取受試者肌肉或脂肪組織（或用患者來源
細胞），在體外給一系列胰島素濃度，同時量三個讀數：受體酪胺酸
磷酸化（受體層）、Akt 磷酸化（受體後近端）、GLUT4 轉位與葡萄糖
攝取（功能終點）。判讀邏輯：若受體磷酸化本身就低、且受體數量
（結合實驗 Bmax）下降，問題在受體層；若受體磷酸化正常但 Akt
磷酸化與 GLUT4 轉位低，問題在受體後。對照組用健康供者細胞，
並加正對照（已知受體突變的細胞）與負對照（無胰島素）。
還可加繞過實驗：用直接活化 Akt 的藥物或運動刺激（AMPK 路徑）
看葡萄糖攝取能否恢復——能恢復說明 GLUT4 機器本身完好，病灶在
上游信號。劑量—反應曲線的 EC50 右移代表敏感性下降，Emax 下降
代表反應能力喪失，兩者指向不同機制，必須分開報告。

The design idea is to measure station by station along the signalling chain. Take muscle or adipose tissue from the subject (or use patient-derived cells), apply a series of insulin concentrations in vitro, and simultaneously measure three readouts: receptor tyrosine phosphorylation (receptor level), Akt phosphorylation (proximal post-receptor), and GLUT4 translocation and glucose uptake (functional endpoint). Interpretation logic: if receptor phosphorylation itself is low and receptor number (binding experiment Bmax) has fallen, the problem is at the receptor level; if receptor phosphorylation is normal but Akt phosphorylation and GLUT4 translocation are low, the problem is post-receptor. The control group uses cells from healthy donors, with a positive control (cells with a known receptor mutation) and a negative control (no insulin) added. A bypass experiment can also be added: use a drug that directly activates Akt or exercise stimulation (the AMPK pathway) to see whether glucose uptake can recover — recovery shows that the GLUT4 machinery itself is intact and the lesion is in upstream signalling. A rightward shift of the dose-response curve's EC50 represents decreased sensitivity, while a fall in Emax represents loss of response capacity; the two point to different mechanisms and must be reported separately.

## 詳解 8 Warburg 效應的取捨

Warburg 1924 觀察到癌細胞即使在有氧時也大量做糖酵解，把葡萄糖
轉成乳酸。表面看浪費：糖酵解每分子葡萄糖淨得 2 ATP，氧化磷酸化
可得約 30。但癌細胞的瓶頸不是 ATP 效率，而是生長速度與建材供應：
糖酵解中間產物是核苷酸、胺基酸與脂質的前體，分流到生物合成；
高速糖酵解即使低效，單位時間 ATP 產量可以更高，因為酶量大、
路徑短；乳酸排出酸化微環境，抑制免疫細胞並促進侵襲。代價是
葡萄糖消耗量大增，這正是 FDG-PET 影像的原理——標記葡萄糖類似物
在腫瘤高攝取而顯影。治療含義：抑制糖酵解關鍵酶或乳酸轉運蛋白
MCT 是抗癌策略，但正常快速增殖細胞（如腸上皮、活化 T 細胞）
也用同一招，治療窗狹窄，必須靠腫瘤特異的同工酶或遞送方式拉開。

Warburg (1924) observed that cancer cells carry out extensive glycolysis even in the presence of oxygen, converting glucose into lactate. Superficially this looks wasteful: glycolysis nets 2 ATP per glucose molecule, while oxidative phosphorylation can yield about 30. But the cancer cell's bottleneck is not ATP efficiency but growth speed and building-material supply: glycolytic intermediates are precursors of nucleotides, amino acids and lipids and are diverted to biosynthesis; high-speed glycolysis, even if inefficient, can produce more ATP per unit time because enzyme amounts are large and the pathway is short; lactate export acidifies the microenvironment, suppressing immune cells and promoting invasion. The cost is greatly increased glucose consumption, which is precisely the principle of FDG-PET imaging — a labelled glucose analogue is taken up avidly by tumours and shows up on imaging. Therapeutic implication: inhibiting key glycolytic enzymes or the lactate transporter MCT is an anticancer strategy, but normal rapidly proliferating cells (such as intestinal epithelium and activated T cells) use the same trick, so the therapeutic window is narrow and must be widened by tumour-specific isoenzymes or delivery methods.

## 詳解 9 神經退行性疾病與能量代謝

大腦只佔體重約 2%，卻耗掉約 20% 的靜息能量，且幾乎不能儲存燃料，
對粒線體功能極度敏感。阿茲海默症腦中可見葡萄糖代謝下降（FDG-PET
在症狀前數年已異常）、電子傳遞鏈複合體活性下降、氧化損傷上升；
帕金森氏症與複合體 I 抑制劑 MPTP 的毒性直接相關，粒線體品質控制
基因 PINK1、Parkin 突變造成早發型帕金森氏症。因果判定靠三類證據：
遺傳學（粒線體相關基因突變先於疾病）、時間順序（代謝異常早於
認知症狀）、干預實驗（改善粒線體功能在動物模型減輕病理）。
但也要防反向因果：神經元死亡本身就會降低該區代謝訊號。
目前共識是雙向放大：能量不足使蛋白質清除與突觸維護失敗，聚集的
異常蛋白又進一步毒害粒線體。工程介入包括腦代謝影像監測與
針對粒線體的藥物遞送，難點在血腦屏障。

The brain accounts for only about 2% of body weight yet consumes about 20% of resting energy, can store almost no fuel, and is extremely sensitive to mitochondrial function. In the Alzheimer's disease brain one can see decreased glucose metabolism (FDG-PET is already abnormal years before symptoms), decreased electron transport chain complex activity and increased oxidative damage; Parkinson's disease is directly related to the toxicity of the complex I inhibitor MPTP, and mutations in the mitochondrial quality-control genes PINK1 and Parkin cause early-onset Parkinson's disease. Causal determination relies on three kinds of evidence: genetics (mutations in mitochondria-related genes precede disease), temporal order (metabolic abnormality precedes cognitive symptoms), and intervention experiments (improving mitochondrial function lessens pathology in animal models). But reverse causality must also be guarded against: neuronal death itself lowers the metabolic signal in that region. The current consensus is bidirectional amplification: energy insufficiency causes protein clearance and synaptic maintenance to fail, and aggregated abnormal proteins further poison the mitochondria. Engineering interventions include brain metabolic imaging monitoring and mitochondria-targeted drug delivery, with the difficulty lying in the blood-brain barrier.

## 詳解 10 整合案例：2 型糖尿病全程

把五個模型疊在同一病人身上。層次與基因：TCF7L2 等易感基因加
肥胖與久坐，脂肪組織發炎，游離脂肪酸與細胞因子干擾肌肉與肝臟的
胰島素信號（信息流在受體後被截斷）。結構—功能：膜脂組成改變、
受體下調，GLUT4 轉位不足，肌肉葡萄糖攝取下降。穩態：β 細胞以
高胰島素代償多年，空腹血糖勉強正常；β 細胞在糖脂毒性與內質網
應激下逐漸凋亡，代償崩潰，血糖失控。能量流：肌肉粒線體氧化能力
下降、代謝不靈活，肝臟糖異生不受抑制，空腹高血糖與餐後高血糖
並存。系統後果：高血糖糖基化血管蛋白、氧化應激傷內皮，走向
視網膜病變、腎病變、神經病變與心血管事件。

Superimpose the five models on the same patient. Levels and genes: susceptibility genes such as TCF7L2 plus obesity and sedentary behaviour cause adipose tissue inflammation, and free fatty acids and cytokines interfere with insulin signalling in muscle and liver (information flow is cut off post-receptor). Structure-function: membrane lipid composition changes and receptors are downregulated, GLUT4 translocation is insufficient, and muscle glucose uptake falls. Homeostasis: β cells compensate with high insulin for many years and fasting blood glucose stays barely normal; under glucotoxicity, lipotoxicity and endoplasmic reticulum stress, β cells gradually undergo apoptosis, compensation collapses, and blood glucose goes out of control. Energy flow: muscle mitochondrial oxidative capacity falls and metabolism becomes inflexible, hepatic gluconeogenesis is not suppressed, and fasting hyperglycaemia and postprandial hyperglycaemia coexist. System consequences: hyperglycaemia glycates vascular proteins and oxidative stress injures the endothelium, leading to retinopathy, nephropathy, neuropathy and cardiovascular events.

工程介入點逐層對應：分子層藥物（二甲雙胍、GLP-1 受體激動劑）、
細胞層細胞治療與類器官藥篩、器官層人工胰臟閉環控制、系統層
連續血糖監測加行為回饋。評估任何介入時都要問三句：它改的是哪一層？
其他層的反饋會如何補償？量測的終點（血糖、HbA1c、心血管事件）
與機制之間隔了幾層？能回答這三句，就是 Phase 1 整合真正過關。

Engineering intervention points correspond level by level: molecular-level drugs (metformin, GLP-1 receptor agonists), cell-level cell therapy and organoid drug screening, organ-level artificial pancreas closed-loop control, and system-level continuous glucose monitoring plus behavioural feedback. When evaluating any intervention, ask three questions: which level does it change? How will feedback from other levels compensate? How many levels separate the measured endpoint (blood glucose, HbA1c, cardiovascular events) from the mechanism? Being able to answer these three questions is truly passing Phase 1 integration.

```mermaid
flowchart TB
  A[遺傳與生活方式] --> B[胰島素抵抗]
  B --> C[高胰島素代償]
  C --> D[β細胞衰竭]
  D --> E[慢性高血糖]
  E --> F[膜與血管損傷]
  F --> G[併發症]
  E --> B
```

## 本週公式速查 Formula Summary

- 自由能：ΔG = ΔH 減 TΔS；耦合反應看總 ΔG 正負。
   Free energy: ΔG = ΔH minus TΔS; for coupled reactions, look at the sign of the total ΔG.
- ATP 實際水解能：標準值加 RT ln 比值，細胞內約負 50 kJ/mol。
   Actual ATP hydrolysis energy: the standard value plus the RT ln ratio term, about −50 kJ/mol inside the cell.
- Nernst 方程：37 °C 時每十倍濃度差約 61.5 mV（單價離子）。
   Nernst equation: at 37 °C, each tenfold concentration difference is about 61.5 mV (for a monovalent ion).
- Michaelis-Menten：速率在底物等於 Km 時為 Vmax 一半。
   Michaelis-Menten: the rate is half of Vmax when substrate equals Km.
- Fick 1855 擴散定律：通量正比於濃度梯度，J = 負 D 乘 dC/dx。
   Fick (1855)'s law of diffusion: flux is proportional to the concentration gradient, J = negative D times dC/dx.
- 心輸出量：CO = HR × SV，靜息約 5 L/min。
   Cardiac output: CO = HR × SV, about 5 L/min at rest.
- 滲透壓：π = RT 乘溶質總濃度，血漿約 285 mOsm/kg。
   Osmotic pressure: π = RT times the total solute concentration, plasma about 285 mOsm/kg.
- HbA1c 換算：eAG 約 28.7 乘 HbA1c 百分比減 46.7（mg/dL）。
   HbA1c conversion: eAG is about 28.7 times the HbA1c percentage minus 46.7 (mg/dL).

## 複習檢查清單 Review Checklist

- 能默寫葡萄糖氧化 ATP 帳，並解釋 30 與 32 的差別來自穿梭路徑。
   Able to write out the glucose oxidation ATP account from memory, and explain that the difference between 30 and 32 comes from the shuttle pathway.
- 能用 Nernst 方程算高血鉀的膜電位變化，並連到心電圖。
   Able to use the Nernst equation to calculate the membrane potential change in hyperkalaemia, and link it to the electrocardiogram.
- 能畫出血糖負反饋迴路，標出感測、整合、效應三站的分子。
   Able to draw the blood glucose negative-feedback loop, labelling the molecules at the three stations of sensing, integration and effect.
- 能比較 Warburg 效應與氧化磷酸化的效率、速度與建材供應。
   Able to compare the efficiency, speed and building-material supply of the Warburg effect and oxidative phosphorylation.
- 能以代謝綜合徵五指標判讀一個案例，並按層次提出干預。
   Able to interpret a case using the five metabolic syndrome indicators, and propose interventions by level.
- 能說明還原論與系統論各自最強的證據，以及工程上的折衷做法。
   Able to explain the strongest evidence for reductionism and for systems theory respectively, and the engineering compromise between them.

*Phase 1 Integration Complete | HKU BME Bootcamp | Week 6*
