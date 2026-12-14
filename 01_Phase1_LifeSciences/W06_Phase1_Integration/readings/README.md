# Week 6 Readings — Phase 1 Integration

## 導讀 Overview：為甚麼整合週不是重讀一次

本周是 Phase 1 的整合復習週，目標不是把 Week 1–5 再抄一次，而是建立一條可計算、可預測、可設計的因果鏈：
化學鍵與水 → 生物大分子 → 酶動力學 → 生物能量學 → 膜與訊號傳導 → 細胞器與蛋白質分選 → 恆定與生理系統 → 臨床與生物醫學工程應用。
生物醫學工程師面對糖尿病監測器、人工胰腺、組織工程支架、藥物遞送微粒時，失敗往往不是不懂單一概念，而是跨層次推論斷裂：
例如只知胰島素降低血糖，卻不懂葡萄糖傳感器的酶反應受氧分壓限制；只知 ATP 是能量貨幣，卻算不出細胞在缺氧時為何乳酸上升。

This week is the Phase 1 integration and revision week. Its goal is not to copy Weeks 1–5 out again, but to build a causal chain that can be calculated, predicted, and designed around: chemical bonds and water → biological macromolecules → enzyme kinetics → bioenergetics → membranes and signal transduction → organelles and protein sorting → homeostasis and physiological systems → clinical and biomedical engineering applications. When biomedical engineers face glucose monitors for diabetes, an artificial pancreas, tissue-engineering scaffolds, or drug-delivery microparticles, failure often comes not from ignorance of a single concept but from a break in cross-level reasoning: for example, knowing only that insulin lowers blood glucose without understanding that the enzyme reaction in a glucose sensor is limited by oxygen partial pressure, or knowing only that ATP is the energy currency without being able to calculate why lactate rises in cells under oxygen deprivation.

本閱讀指南保留原有必讀書目與論文，並把每一篇閱讀對應到一個可驗證的模型、一個數字、一個工程決策。
讀完應能：由原子結構推到分子功能、由酶動力學推到代謝調節、追蹤葡萄糖到 ATP 的能量流、
解釋膜結構如何同時支持運輸與訊號、把細胞生理連到全身恆定，並應用於糖尿病與代謝綜合症。

This reading guide retains the original required books and papers and maps each reading to a verifiable model, a number, and an engineering decision. After reading it, you should be able to reason from atomic structure to molecular function, from enzyme kinetics to metabolic regulation, trace the energy flow from glucose to ATP, explain how membrane structure simultaneously supports transport and signalling, connect cellular physiology to whole-body homeostasis, and apply all of this to diabetes and metabolic syndrome.

### 必讀文本 Required Readings 與閱讀任務

| 文本 | 年份 | 整合任務 | 讀後要能算／畫甚麼 |
|---|---|---|---|
| Campbell Biology, 11th ed. Ch.1–10 | Reece 2017 | 化學、細胞、能量總覽 | 畫碳骨架、算 pH、寫糖酵解淨反應 |
| Molecular Biology of the Cell, 6th ed. Ch.1–4 | Alberts 2014 | 細胞化學、蛋白質、DNA | 估蛋白質大小、解釋摺疊自由能 |
| Guyton and Hall Medical Physiology, 14th ed. Ch.1–10 | Hall 2020 | 恆定、膜電位、訊號 | 算 Nernst 電位與回饋增益 |
| Systems Biology: A Brief Overview, Science | Kitano 2002 | 系統生物學框架 | 分辨 robustness 與 fragility |
| The Cell Theory and the Central Dogma, BioEssays | Heng 2010 | 中心法則的邊界 | 列出 RNA 修飾與表觀遺傳反例 |
| Hexosamine Pathway to Diabetic Complications, Diabetes | DeFronzo 2009 | 高血糖毒性機制 | 追蹤葡萄糖分流百分比 |
| Mitochondrial Dysfunction and Type 2 Diabetes, Science | Lowell 2005 | 線粒體與胰島素抵抗 | 估 ATP 產率下降的後果 |

注意年份寫法：正文引用學者時用 Surname YYYY 格式，例如 Mitchell 1961、Hodgkin 1952、Singer 1972、Kitano 2002。
教科書版本年份不等於原發現年份，整合時必須分清「知識來源」與「證據來源」。

Note the format for years: when scholars are cited in the main text, use the Surname YYYY format, for example Mitchell 1961, Hodgkin 1952, Singer 1972, and Kitano 2002. The year of a textbook edition is not the year of the original discovery; during integration you must clearly distinguish the "source of knowledge" from the "source of evidence."

### 中英對照術語表 Terminology

| 中文 | English | 一句定義 | 本週例子 |
|---|---|---|---|
| 恆定 | homeostasis | 受控變量被回饋維持在設定點附近 | 血糖約 4–6 mmol/L 空腹 |
| 化學滲透 | chemiosmosis | 質子梯度驅動 ATP 合成 | 線粒體內膜 Δp 約 180–220 mV |
| 酶動力學 | enzyme kinetics | 反應速率與底物、抑制劑關係 | Michaelis–Menten 方程 |
| 流動鑲嵌模型 | fluid mosaic model | 脂雙層中蛋白可側向擴散 | Singer 1972 提出 |
| 動作電位 | action potential | 膜電位快速去極化再復極化 | Hodgkin 1952 離子機制 |
| 胰島素抵抗 | insulin resistance | 同劑量胰島素降糖效應減弱 | 二型糖尿病核心 |
| 氧化磷酸化 | oxidative phosphorylation | 電子傳遞耦合 ATP 合成 | 每 NADH 約 2.5 ATP |
| 訊號轉導 | signal transduction | 受體把胞外訊號轉成胞內反應 | GPCR 與 RTK |
| 穩健性 | robustness | 擾動下功能仍維持 | 血糖回饋與冗餘通路 |
| 自由能 | Gibbs free energy | 判斷反應方向與最大有用功 | ATP 水解 ΔG 約 -30.5 kJ/mol 標準態 |

## 5 個核心心智模型

### 模型 1：能量耦合模型 Energy Coupling — Mitchell 1961

學者與年份：Mitchell 1961 提出化學滲透假說，1978 年獲諾貝爾化學獎；後續由 Walker 1997 解析 ATP 合酶結構而強化。
機制：電子傳遞鏈把質子泵到膜間隙，形成電化學梯度 proton-motive force；質子經 ATP 合酶回流，旋轉催化 ADP + Pi → ATP。
能量不是以「高能鍵」形式直接傳遞，而是先存入梯度，再按化學計量兌換。
BME 應用：線粒體靶向藥物、缺血再灌注損傷、人工細胞與生物燃料電池的設計，都要先算梯度而非只看底物濃度。
具體數字：質子動力約 200 mV，每摩爾質子回流釋放約 19 kJ；ATP 合成在細胞內需約 50 kJ/mol，故需約 3–4 個質子（含磷酸運輸成本）。
若膜漏質子增加 20%，同樣氧耗下 ATP 產量可明顯下降，熱產量上升——這正是棕色脂肪 UCP1 產熱的原理。

Mental model 1 — Energy Coupling. Scholar and year: Mitchell 1961 proposed the chemiosmotic hypothesis and received the Nobel Prize in Chemistry in 1978; it was later strengthened when Walker 1997 resolved the structure of ATP synthase. Mechanism: the electron transport chain pumps protons into the intermembrane space, forming an electrochemical gradient, the proton-motive force; protons flow back through ATP synthase, whose rotation catalyses ADP + Pi → ATP. Energy is not transferred directly in the form of a "high-energy bond"; it is first stored in the gradient and then exchanged according to stoichiometry. BME applications: the design of mitochondria-targeted drugs, responses to ischaemia–reperfusion injury, artificial cells, and biofuel cells all require calculating the gradient first rather than looking only at substrate concentration. Specific numbers: the proton-motive force is about 200 mV, and the return flow of one mole of protons releases about 19 kJ; ATP synthesis inside the cell requires about 50 kJ/mol, so about 3–4 protons are needed (including the cost of phosphate transport). If proton leakage across the membrane increases by 20%, ATP production at the same oxygen consumption can fall markedly while heat production rises — this is precisely the principle of heat generation by UCP1 in brown fat.

### 模型 2：飽和與競爭模型 Saturation and Competition — Michaelis 1913

學者與年份：Michaelis 1913 與 Menten 建立酶動力學方程；Lineweaver 1934 提出雙倒數作圖，現多用非線性回歸。
機制：酶量有限，底物升高時速率先近線性、後飽和至 Vmax；競爭性抑制劑提高表觀 Km，非競爭性抑制降低 Vmax。
BME 應用：葡萄糖氧化酶傳感器、藥物代謝 CYP 酶、生物反應器放大，都受 Km 與 Vmax 共同限制，線性校準只在低濃度成立。
具體數字：若 Km = 5 mmol/L、Vmax = 100 μmol/min，底物 5 mmol/L 時速率 50，底物 20 mmol/L 時速率 80 而非 200。
傳感器在高血糖 20 mmol/L 讀數壓縮，正是飽和而非電子故障。

Mental model 2 — Saturation and Competition. Scholar and year: Michaelis 1913 and Menten established the enzyme-kinetics equation; Lineweaver 1934 proposed the double-reciprocal plot, whereas nonlinear regression is now more commonly used. Mechanism: the amount of enzyme is finite, so as substrate rises the rate is first nearly linear and then saturates at Vmax; a competitive inhibitor raises the apparent Km, whereas a noncompetitive inhibitor lowers Vmax. BME applications: glucose oxidase sensors, CYP enzymes in drug metabolism, and bioreactor scale-up are all jointly limited by Km and Vmax, and linear calibration holds only at low concentrations. Specific numbers: if Km = 5 mmol/L and Vmax = 100 μmol/min, the rate at a substrate concentration of 5 mmol/L is 50, and at 20 mmol/L it is 80 rather than 200. Compression of a sensor reading at a high blood glucose of 20 mmol/L is therefore saturation, not an electronic fault.

### 模型 3：膜即介面模型 Membrane as Interface — Singer 1972

學者與年份：Singer 1972 與 Nicolson 提出流動鑲嵌模型；Hodgkin 1952 與 Huxley 以電壓鉗量化鈉、鉀電導。
機制：脂雙層是選擇性屏障，膜蛋白是門、泵、受體與酶；膜電位由離子梯度與通透性共同決定，訊號靠構象改變跨膜傳遞。
BME 應用：脂質體藥物遞送、電穿孔、神經介面電極、血液透析膜，全部在設計「誰能過、過多快、以甚麼代價過」。
具體數字：靜息膜電位約 -70 mV，細胞內 K+ 約 140 mmol/L、胞外約 4 mmol/L；動作電位峰值約 +30 mV，歷時約 1 ms。
膜電容約 1 μF/cm²，去極化 100 mV 只需移動極少量離子，梯度本身幾乎不變。

Mental model 3 — Membrane as Interface. Scholar and year: Singer 1972 and Nicolson proposed the fluid mosaic model; Hodgkin 1952 and Huxley used the voltage clamp to quantify sodium and potassium conductances. Mechanism: the lipid bilayer is a selective barrier, and membrane proteins are gates, pumps, receptors, and enzymes; membrane potential is determined jointly by ion gradients and permeability, and signals cross the membrane through conformational change. BME applications: liposomal drug delivery, electroporation, neural-interface electrodes, and haemodialysis membranes are all designs of "who can pass, how fast, and at what cost." Specific numbers: the resting membrane potential is about -70 mV, intracellular K+ is about 140 mmol/L and extracellular K+ about 4 mmol/L; the peak of the action potential is about +30 mV and it lasts about 1 ms. Membrane capacitance is about 1 μF/cm², so depolarising by 100 mV requires moving only a very small number of ions, and the gradient itself barely changes.

### 模型 4：回饋控制模型 Feedback Control — Cannon 1932

學者與年份：Cannon 1932 系統化 homeostasis；Guyton 1972 以定量回饋分析心血管與體液調節，Hall 2020 教科書延續此傳統。
機制：傳感器測量受控變量，控制器比較設定點，效應器以負回饋修正；增益太低修正不足，延遲太大加高增益則振盪。
BME 應用：人工胰腺閉環、呼吸機、麻醉深度控制、透析超濾控制，本質都是生理回饋的工程複刻，必須處理傳感延遲與個體差異。
具體數字：空腹血糖約 5 mmol/L，餐後可升至 7–8 mmol/L 後回落；連續血糖監測 CGM 間質液延遲約 5–15 min。
若控制器忽略延遲而 aggressively 給胰島素，易造成低血糖振盪，即控制論的 phase lag 問題。

Mental model 4 — Feedback Control. Scholar and year: Cannon 1932 systematised homeostasis; Guyton 1972 used quantitative feedback analysis for cardiovascular and body-fluid regulation, and the Hall 2020 textbook continues this tradition. Mechanism: a sensor measures the controlled variable, a controller compares it with the set point, and an effector corrects it through negative feedback; if the gain is too low the correction is insufficient, whereas high gain combined with excessive delay produces oscillation. BME applications: the closed-loop artificial pancreas, ventilators, depth-of-anaesthesia control, and dialysis ultrafiltration control are in essence engineering replicas of physiological feedback and must handle sensor delay and individual differences. Specific numbers: fasting blood glucose is about 5 mmol/L and can rise to 7–8 mmol/L after a meal before falling back; the interstitial-fluid delay of continuous glucose monitoring (CGM) is about 5–15 min. If a controller ignores the delay and administers insulin aggressively, it easily causes hypoglycaemic oscillation — the phase-lag problem of control theory.

### 模型 5：系統穩健與脆弱模型 Robustness and Fragility — Kitano 2002

學者與年份：Kitano 2002 在 Science 提出系統生物學概覽；Crick 1958 提出中心法則，Heng 2010 討論其與細胞理論的張力。
機制：生物系統以冗餘、模組化、回饋獲得穩健性，但穩健性有代價，並在特定方向變成脆弱：例如長期高胰島素補償維持血糖，卻加速受體下調。
BME 應用：多靶點藥物、合成生物學基因迴路、疾病網絡分析，不能只找單一「壞基因／壞蛋白」，要看網絡拓撲與補償路徑。
具體數字：人體約 37 兆細胞、約 20,000 蛋白編碼基因，卻有遠多於此的蛋白異構體與修飾狀態；
葡萄糖代謝至少有糖酵解、磷酸戊糖、己糖胺、糖原合成四條分流，單點抑制常被分流繞過。

Mental model 5 — Robustness and Fragility. Scholar and year: Kitano 2002 presented an overview of systems biology in Science; Crick 1958 proposed the central dogma, and Heng 2010 discussed its tension with cell theory. Mechanism: biological systems achieve robustness through redundancy, modularity, and feedback, but robustness has a cost and becomes fragility in particular directions: for example, long-term compensatory hyperinsulinaemia maintains blood glucose yet accelerates receptor downregulation. BME applications: multi-target drugs, synthetic-biology gene circuits, and disease-network analysis cannot look only for a single "bad gene / bad protein"; they must examine network topology and compensatory pathways. Specific numbers: the human body has about 37 trillion cells and about 20,000 protein-coding genes, yet far more protein isoforms and modification states than that; glucose metabolism has at least four branches — glycolysis, the pentose phosphate pathway, the hexosamine pathway, and glycogen synthesis — so single-point inhibition is often bypassed by rerouting.

```mermaid
flowchart TD
    A[化學鍵與水] --> B[生物大分子]
    B --> C[酶動力學]
    C --> D[ATP與代謝]
    D --> E[膜與訊號]
    E --> F[細胞功能]
    F --> G[恆定與生理]
    G --> H[臨床與BME設計]
    H --> A
```

```mermaid
mindmap
  root((Phase1整合))
    化學
      pH與緩衝
      碳骨架
    能量
      糖酵解
      氧化磷酸化
    細胞
      膜運輸
      訊號轉導
    生理
      回饋控制
      血糖調節
```

## 3 個根本分歧

### 分歧 1：還原論 vs 系統論 Reductionism vs Systems Biology

還原論最強論證：Hodgkin 1952 只用鈉、鉀電導就定量預測動作電位；單分子酶學能測到每一步速率。沒有還原，模型不可證偽。
系統論最強論證：Kitano 2002 指出，知道所有零件不等於知道穩健性來源；糖尿病是肝、肌肉、脂肪、胰島、腸、腦多器官網絡失調，單靶點常被補償。
意涵：BME 設計要分層驗證——零件層用還原論定參數，系統層用網絡模型測補償與副作用，兩者缺一不可。

Fundamental disagreement 1 — Reductionism vs Systems Biology. The strongest reductionist argument: Hodgkin 1952 quantitatively predicted the action potential using only sodium and potassium conductances, and single-molecule enzymology can measure the rate of every step. Without reduction, models cannot be falsified. The strongest systems argument: Kitano 2002 pointed out that knowing all the parts is not the same as knowing the source of robustness; diabetes is a multi-organ network disorder involving the liver, muscle, fat, pancreatic islets, gut, and brain, and single targets are often compensated for. Implication: BME design requires layered validation — reductionism to set parameters at the component level and network models to test compensation and side effects at the system level; neither alone is sufficient.

### 分歧 2：線粒體功能障礙是因還是果 Cause or Consequence

因果派：Lowell 2005 整理證據，認為線粒體氧化能力下降先於胰島素抵抗，脂質中間產物累積干擾胰島素訊號。
後果派：高血糖、高脂本身損傷線粒體；部分研究顯示胰島素抵抗者線粒體 ATP 合成下降可能是適應性下調，而非原發缺陷。
意涵：若是因，增強線粒體生物合成的藥物應預防糖尿病；若是果，首要仍是減重、運動與降糖，線粒體指標只作生物標誌物。
臨床試驗設計必須用時間序列與介入研究分辨，不能只看橫斷面相關。

Fundamental disagreement 2 — Mitochondrial Dysfunction: Cause or Consequence. The causal camp: Lowell 2005 reviewed the evidence and argued that a decline in mitochondrial oxidative capacity precedes insulin resistance, with accumulating lipid intermediates interfering with insulin signalling. The consequence camp: high glucose and high lipid levels themselves damage mitochondria, and some studies show that reduced mitochondrial ATP synthesis in insulin-resistant people may be an adaptive downregulation rather than a primary defect. Implication: if it is a cause, drugs that enhance mitochondrial biogenesis should prevent diabetes; if it is a consequence, the priority remains weight loss, exercise, and glucose lowering, with mitochondrial measures serving only as biomarkers. Clinical-trial design must use time series and intervention studies to distinguish the two and cannot rely only on cross-sectional correlations.

### 分歧 3：中心法則是否足夠 Central Dogma Sufficiency

經典派：Crick 1958 的 DNA → RNA → 蛋白質方向性至今未被推翻，逆轉錄與朊病毒也不違反「序列資訊流」原意。
擴展派：Heng 2010 強調細胞層次資訊、染色體結構、表觀遺傳、RNA 修飾與蛋白質構象傳遞，使基因組不是唯一藍圖。
意涵：基因治療與合成生物學若只改序列、不管染色質環境與細胞狀態，表達量可差數十倍；BME 需同時設計載體、啟動子與細胞微環境。

Fundamental disagreement 3 — Central Dogma Sufficiency. The classical camp: the directionality of DNA → RNA → protein in Crick 1958 has still not been overturned, and neither reverse transcription nor prions violate the original meaning of "sequence information flow." The expansionist camp: Heng 2010 emphasised cell-level information, chromosome structure, epigenetics, RNA modification, and the transmission of protein conformation, so that the genome is not the only blueprint. Implication: if gene therapy and synthetic biology change only the sequence without regard to the chromatin environment and cell state, expression can differ by tens of fold; BME must design the vector, the promoter, and the cellular microenvironment together.

```mermaid
graph LR
    A[還原論] --> B[定量參數]
    C[系統論] --> D[網絡補償]
    B --> E[BME分層設計]
    D --> E
    F[線粒體因] --> G[預防藥物]
    H[線粒體果] --> I[先降糖減重]
```

## 10 個深度問題

1. 為何 ATP 水解在細胞內釋放的自由能遠大於標準態 -30.5 kJ/mol？這對傳感器與人工細胞設計有何意涵？

   Why is the free energy released by ATP hydrolysis inside the cell far greater than the standard-state value of -30.5 kJ/mol? What does this imply for the design of sensors and artificial cells?

2. 葡萄糖氧化酶傳感器在 20 mmol/L 時讀數不再線性，如何用 Km 與氧限制分辨兩種飽和？

   When a glucose oxidase sensor reading is no longer linear at 20 mmol/L, how can Km and oxygen limitation be used to distinguish the two kinds of saturation?

3. 若線粒體內膜質子漏增加，氧耗、ATP、熱、活性氧 ROS 各如何變？為何不能只看氧耗判斷能量狀態？

   If proton leakage across the inner mitochondrial membrane increases, how do oxygen consumption, ATP, heat, and reactive oxygen species (ROS) each change? Why can energy status not be judged from oxygen consumption alone?

4. 靜息膜電位 -70 mV 主要由 K+ 決定，為何動作電位上升相卻由 Na+ 主導？用通透性而非濃度解釋。

   The resting membrane potential of -70 mV is determined mainly by K+, so why is the rising phase of the action potential dominated by Na+? Explain using permeability rather than concentration.

5. 人工胰腺為何會振盪？把 CGM 延遲、胰島素作用延遲與回饋增益連成控制論解釋。

   Why does an artificial pancreas oscillate? Connect CGM delay, insulin-action delay, and feedback gain into a control-theory explanation.

6. 二型糖尿病中，己糖胺通路 DeFronzo 2009 如何把「葡萄糖過多」轉成「訊號錯誤」？

   In type 2 diabetes, how does the hexosamine pathway of DeFronzo 2009 turn "too much glucose" into "erroneous signalling"?

7. 為何抑制單一酶常治不好代謝病？用分流、冗餘與補償三個機制回答。

   Why does inhibiting a single enzyme often fail to cure a metabolic disease? Answer using the three mechanisms of rerouting, redundancy, and compensation.

8. 脂質體藥物遞送為何既要膜穩定、又要膜融合？這對 Singer 1972 流動鑲嵌模型提出甚麼設計張力？

   Why must liposomal drug delivery achieve both membrane stability and membrane fusion? What design tension does this pose for the fluid mosaic model of Singer 1972?

9. 運動為何能改善胰島素敏感性，即使體重未變？連到 GLUT4、AMPK 與線粒體。

   Why can exercise improve insulin sensitivity even when body weight has not changed? Connect this to GLUT4, AMPK, and mitochondria.

10. 若要設計 Phase 1 整合模擬項目，如何用一個臨床案例同時考核化學、酶、能量、膜、生理五層？

    If you were to design a Phase 1 integration simulation project, how would you use one clinical case to assess all five levels — chemistry, enzymes, energy, membranes, and physiology — at the same time?

## Deep Dive 1 化學到分子功能 Chemistry to Molecular Function

雙語要點：水的高介電常數 dielectric constant 約 80，削弱離子間靜電作用；疏水效應 hydrophobic effect 驅動蛋白摺疊與膜自組裝。
pH 不是「酸鹼感覺」，而是氫離子活度的負對數；血液 pH 7.40 對應 [H+] 約 40 nmol/L，pH 7.10 則約 79 nmol/L，近乎兩倍。
碳酸氫鹽緩衝 bicarbonate buffer 是血液主力，肺調 CO2、腎調 HCO3-，這已是化學與生理的整合。

Bilingual key points: the high dielectric constant of water, about 80, weakens electrostatic interactions between ions; the hydrophobic effect drives protein folding and membrane self-assembly. pH is not a "sensation of acidity or alkalinity" but the negative logarithm of hydrogen-ion activity; blood pH 7.40 corresponds to [H+] of about 40 nmol/L, whereas pH 7.10 corresponds to about 79 nmol/L, nearly twice as much. The bicarbonate buffer is the main buffer in blood, with the lungs regulating CO2 and the kidneys regulating HCO3- — this is already an integration of chemistry and physiology.

推導：Henderson–Hasselbalch 方程，變量 pKa 為酸解離常數負對數，[A-] 為共軛鹼，[HA] 為弱酸。

Derivation: the Henderson–Hasselbalch equation, where the variable pKa is the negative logarithm of the acid dissociation constant, [A-] is the conjugate base, and [HA] is the weak acid.

$$
pH = pK_a + \log_{10}\frac{[A^-]}{[HA]}
$$

數值例：碳酸系統 pKa 約 6.1，血漿 [HCO3-] 約 24 mmol/L，溶解 CO2 約 1.2 mmol/L，比值 20，log10 20 = 1.30，故 pH = 7.40。
若通氣不足 CO2 升至 2.4 mmol/L，比值 10，pH = 7.10，屬呼吸性酸中毒。呼吸機設計調的正是分母。
真實案例：糖尿病酮酸中毒時酮酸消耗 HCO3- 至 8 mmol/L，即使 CO2 代償降至 0.6，比值 13.3，pH 約 7.22，仍需胰島素與補液治本。

Numerical example: for the carbonic acid system, pKa is about 6.1, plasma [HCO3-] is about 24 mmol/L, and dissolved CO2 is about 1.2 mmol/L, giving a ratio of 20; log10 20 = 1.30, so pH = 7.40. If inadequate ventilation raises CO2 to 2.4 mmol/L, the ratio is 10 and pH = 7.10, which is respiratory acidosis. What ventilator design adjusts is precisely the denominator. Real case: in diabetic ketoacidosis, ketoacids consume HCO3- down to 8 mmol/L; even if CO2 falls compensatorily to 0.6, the ratio is 13.3 and pH is about 7.22, so insulin and fluid replacement are still needed to treat the root cause.

```mermaid
sequenceDiagram
    participant Lung as 肺
    participant Blood as 血液
    participant Kidney as 腎
    Lung->>Blood: 排出CO2
    Blood->>Blood: pH上升
    Kidney->>Blood: 重吸收HCO3
    Blood->>Kidney: pH回饋
```

## Deep Dive 2 酶動力學與代謝調節 Enzyme Kinetics

雙語要點：Michaelis 1913 方程描述初速率；細胞內酶常受變構調節 allosteric regulation、共價修飾與底物供應三重控制。
己糖激酶 hexokinase Km 低、親和力高但受產物抑制；葡萄糖激酶 glucokinase Km 約 8–10 mmol/L，專為感知血糖而設，肝與胰島 β 細胞用它作傳感器。
這是「Km 本身就是生理設計參數」的最佳例子。

Bilingual key points: the equation of Michaelis 1913 describes the initial rate; enzymes inside the cell are often under the triple control of allosteric regulation, covalent modification, and substrate supply. Hexokinase has a low Km and high affinity but is inhibited by its product; glucokinase has a Km of about 8–10 mmol/L and is designed specifically to sense blood glucose, with the liver and pancreatic β cells using it as a sensor. This is the best example of "Km itself being a physiological design parameter."

推導與方程：v 為速率，Vmax 為最大速率，[S] 底物濃度，Km 為半最大速率時底物濃度。

Derivation and equation: v is the rate, Vmax is the maximum rate, [S] is the substrate concentration, and Km is the substrate concentration at half the maximum rate.

$$
v = \frac{V_{max}[S]}{K_m + [S]}
$$

數值例：Vmax = 100，Km = 5 mmol/L。[S]=1 時 v=16.7；[S]=5 時 v=50；[S]=20 時 v=80。
競爭性抑制劑使表觀 Km 升至 15 時，[S]=5 的 v 降至 25，但 [S]=60 時 v 回升至 80——提高底物可克服競爭抑制。
真實案例：甲氨蝶呤競爭抑制二氫葉酸還原酶治癌與自體免疫，劑量與葉酸救援的平衡正是競爭動力學的臨床版。

Numerical example: Vmax = 100 and Km = 5 mmol/L. At [S] = 1, v = 16.7; at [S] = 5, v = 50; at [S] = 20, v = 80. When a competitive inhibitor raises the apparent Km to 15, v at [S] = 5 falls to 25, but at [S] = 60, v rises back to 80 — raising the substrate can overcome competitive inhibition. Real case: methotrexate competitively inhibits dihydrofolate reductase in the treatment of cancer and autoimmune disease, and the balance between dose and folate rescue is precisely the clinical version of competitive kinetics.

## Deep Dive 3 葡萄糖到 ATP 能量流 Glucose to ATP

雙語要點：糖酵解 glycolysis 在胞質淨產 2 ATP 與 2 NADH；丙酮酸入線粒體經 Krebs cycle 與電子傳遞鏈 oxidative phosphorylation，
每葡萄糖總產約 30–32 ATP，視胞質 NADH 穿梭系統而定。舊教科書 36–38 ATP 高估了 P/O 比，現代值 NADH 約 2.5、FADH2 約 1.5。
Mitchell 1961 化學滲透把「氧化」與「磷酸化」由梯度耦合，解耦劑使氧化照常、ATP 卻減少。

Bilingual key points: glycolysis in the cytosol yields a net 2 ATP and 2 NADH; pyruvate enters the mitochondria and passes through the Krebs cycle and the electron transport chain of oxidative phosphorylation, giving a total of about 30–32 ATP per glucose depending on the shuttle system for cytosolic NADH. Older textbooks giving 36–38 ATP overestimated the P/O ratio; the modern values are about 2.5 for NADH and about 1.5 for FADH2. The chemiosmosis of Mitchell 1961 couples "oxidation" and "phosphorylation" through a gradient, and an uncoupler lets oxidation proceed as usual while ATP falls.

方程：ATP 水解自由能，R 氣體常數，T 絕對溫度，Q 反應商。

Equation: the free energy of ATP hydrolysis, where R is the gas constant, T is the absolute temperature, and Q is the reaction quotient.

$$
\Delta G = \Delta G^{\circ\prime} + RT\ln\frac{[ADP][P_i]}{[ATP]}
$$

數值例：細胞內 [ATP] 約 5 mmol/L、[ADP] 約 0.05 mmol/L、[Pi] 約 5 mmol/L，Q 約 5×10^-5，RT ln Q 約 -25 kJ/mol，
加標準 -30.5 得約 -55 kJ/mol。ATP/ADP 比越高，每摩爾 ATP 越「值錢」。
真實案例：缺血心肌 ATP 下降、ADP 與 Pi 上升，ΔG 絕對值縮小，離子泵先失效，鈣超載隨之而來——能量危機先表現為梯度崩潰。

Numerical example: inside the cell, [ATP] is about 5 mmol/L, [ADP] about 0.05 mmol/L, and [Pi] about 5 mmol/L, so Q is about 5×10^-5 and RT ln Q is about -25 kJ/mol; adding the standard value of -30.5 gives about -55 kJ/mol. The higher the ATP/ADP ratio, the more each mole of ATP is "worth." Real case: in ischaemic myocardium, ATP falls while ADP and Pi rise, the absolute value of ΔG shrinks, ion pumps fail first, and calcium overload follows — an energy crisis first manifests as collapse of the gradients.

```mermaid
flowchart LR
    A[葡萄糖] --> B[糖酵解2ATP]
    B --> C[丙酮酸]
    C --> D[Krebs循環]
    D --> E[電子傳遞鏈]
    E --> F[質子梯度]
    F --> G[ATP合酶]
    G --> H[約30ATP]
```

## Deep Dive 4 膜、運輸與訊號 Membrane Transport and Signaling

雙語要點：Singer 1972 流動鑲嵌模型中，脂雙層厚約 4 nm，蛋白側向擴散係數約 0.01–0.1 μm²/s。
被動運輸順梯度、主動運輸耗 ATP、囊泡運輸 vesicular transport 處理大分子。GPCR 經 G 蛋白放大訊號，
RTK 經磷酸化級聯放大，兩者都以「少量受體、大量第二信使」實現增益，同時引入噪聲與脫敏。
Hodgkin 1952 定量模型證明，膜電位是電導加權平均，而非單一離子決定。

Bilingual key points: in the fluid mosaic model of Singer 1972, the lipid bilayer is about 4 nm thick and the lateral diffusion coefficient of proteins is about 0.01–0.1 μm²/s. Passive transport follows the gradient, active transport consumes ATP, and vesicular transport handles macromolecules. A GPCR amplifies a signal through a G protein and an RTK amplifies it through a phosphorylation cascade; both achieve gain through "few receptors, many second messengers," while also introducing noise and desensitisation. The quantitative model of Hodgkin 1952 proved that membrane potential is a conductance-weighted average rather than being determined by a single ion.

方程：Nernst 電位，z 離子價，[ion]out 與 [ion]in 為膜外內濃度，37°C 時常數約 61.5 mV。

Equation: the Nernst potential, where z is the ion valence, [ion]out and [ion]in are the concentrations outside and inside the membrane, and the constant at 37°C is about 61.5 mV.

$$
E_{ion} = \frac{61.5}{z}\log_{10}\frac{[ion]_{out}}{[ion]_{in}}\ \mathrm{mV}
$$

數值例：K+ 外 4、內 140 mmol/L，E_K = 61.5 × log10(4/140) = 61.5 × (-1.54) ≈ -95 mV。
Na+ 外 145、內 12，E_Na ≈ +66 mV。靜息通透性 P_K 遠大於 P_Na，故靜息 -70 mV 靠近 E_K；
動作電位時 P_Na 暴增，電位衝向 E_Na 但未到達即被 K+ 外流拉回，峰值約 +30 mV。
真實案例：高血鉀使 E_K 變不負，靜息電位去極化，心肌興奮性先升後降，可致致命心律失常——透析與胰島素降鉀都有電生理依據。

Numerical example: with K+ at 4 outside and 140 mmol/L inside, E_K = 61.5 × log10(4/140) = 61.5 × (-1.54) ≈ -95 mV. With Na+ at 145 outside and 12 inside, E_Na ≈ +66 mV. Resting permeability P_K is far greater than P_Na, so the resting potential of -70 mV lies close to E_K; during an action potential P_Na surges and the potential rushes toward E_Na but is pulled back by K+ efflux before reaching it, peaking at about +30 mV. Real case: hyperkalaemia makes E_K less negative and depolarises the resting potential, so myocardial excitability first rises and then falls, potentially causing fatal arrhythmia — both dialysis and insulin-mediated potassium lowering have an electrophysiological basis.

```mermaid
stateDiagram-v2
    [*] --> 靜息
    靜息 --> 去極化: Na通道開
    去極化 --> 復極化: K通道開
    復極化 --> 不應期: Na通道失活
    不應期 --> 靜息: 恢復
```

## Deep Dive 5 恆定、糖尿病與人工胰腺 Homeostasis and Diabetes

雙語要點：Cannon 1932 恆定與 Kitano 2002 系統觀在此匯合：血糖由胰島素 insulin 降、胰高血糖素 glucagon 升，
肝產糖、肌肉攝糖、脂肪脂解互相耦合。DeFronzo 2009 己糖胺通路與 Lowell 2005 線粒體學說，
分別從葡萄糖分流與氧化能力解釋併發症與胰島素抵抗。BME 的人工胰腺 artificial pancreas 把 CGM、算法、胰島素泵連成閉環。

Bilingual key points: the homeostasis of Cannon 1932 and the systems view of Kitano 2002 converge here: blood glucose is lowered by insulin and raised by glucagon, while hepatic glucose production, muscle glucose uptake, and adipose lipolysis are coupled to one another. The hexosamine pathway of DeFronzo 2009 and the mitochondrial theory of Lowell 2005 explain complications and insulin resistance from glucose rerouting and oxidative capacity respectively. The BME artificial pancreas links a CGM, an algorithm, and an insulin pump into a closed loop.

方程：簡化回饋增益，Δoutput 為受控變量變化，Δdisturbance 為擾動，G 為開環增益。

Equation: simplified feedback gain, where Δoutput is the change in the controlled variable, Δdisturbance is the disturbance, and G is the open-loop gain.

$$
\Delta output = \frac{\Delta disturbance}{1+G}
$$

數值例：餐後葡萄糖負荷若無回饋可升 10 mmol/L，增益 G=4 時只升 2 mmol/L；二型糖尿病增益下降至 G=1，升幅 5 mmol/L。
延遲再加高增益則過衝振盪，故人工胰腺算法多用模型預測控制 MPC 預判 30–60 min 後血糖。
真實案例：閉環系統臨床試驗顯示目標範圍時間 time in range 可由約 60% 升至 70% 以上，低血糖時間同時下降，前提是傳感延遲被模型補償。

Numerical example: if the postprandial glucose load could raise glucose by 10 mmol/L without feedback, a gain of G = 4 makes it rise by only 2 mmol/L; in type 2 diabetes the gain falls to G = 1 and the rise is 5 mmol/L. Delay combined with high gain produces overshoot and oscillation, so artificial-pancreas algorithms mostly use model predictive control (MPC) to anticipate blood glucose 30–60 min ahead. Real case: clinical trials of closed-loop systems show that time in range can rise from about 60% to above 70% while time in hypoglycaemia falls at the same time, provided that sensor delay is compensated for by the model.

```mermaid
classDiagram
    class CGM傳感器 {
        +讀數 mmol每L
        +延遲 分鐘
    }
    class 控制器 {
        +預測模型
        +計算劑量
    }
    class 胰島素泵 {
        +輸注速率
    }
    CGM傳感器 --> 控制器
    控制器 --> 胰島素泵
```

## 詳解 1 ATP 自由能為何更大

標準態假設所有溶質 1 mol/L，細胞內 ATP 高、ADP 低，Q 遠小於 1，RT ln Q 為負且絕對值大。
上文算得 ΔG 約 -55 kJ/mol，而非 -30.5。意涵：人工細胞若只裝 ATP 而不再生，ATP/ADP 比一跌，每摩爾可用功同步縮水；
傳感器測 ATP 濃度不夠，要測 ATP/ADP 比或能荷 energy charge。設計再生系統時目標是維持比值，而非堆高總量。

The standard state assumes that all solutes are at 1 mol/L; inside the cell ATP is high and ADP is low, so Q is far smaller than 1 and RT ln Q is negative with a large absolute value. As calculated above, ΔG is about -55 kJ/mol rather than -30.5. Implication: if an artificial cell is loaded only with ATP and does not regenerate it, then as soon as the ATP/ADP ratio falls, the usable work per mole shrinks in step; measuring ATP concentration with a sensor is not enough — the ATP/ADP ratio or the energy charge must be measured. When designing a regeneration system, the goal is to maintain the ratio rather than pile up the total amount.

## 詳解 2 傳感器飽和的兩種成因

先做稀釋與加氧實驗：若提高氧分壓讀數上升，是氧共底物限制；若氧充足仍平台，是酶本身 Km 飽和。
用方程擬合：Vmax=100、Km=5 時，20 mmol/L 速率 80、40 mmol/L 速率 88.9，增幅只剩約 11%，校準曲線必須非線性。
工程解法包括稀釋膜限制葡萄糖通量、改用介體 mediator 傳電子、或用 Km 更高的酶突變體。

First perform dilution and oxygenation experiments: if the reading rises when oxygen partial pressure is increased, the limitation is the oxygen co-substrate; if it still plateaus when oxygen is plentiful, it is saturation of the enzyme's own Km. Fit with the equation: with Vmax = 100 and Km = 5, the rate at 20 mmol/L is 80 and at 40 mmol/L is 88.9, an increase of only about 11%, so the calibration curve must be nonlinear. Engineering solutions include a diffusion-limiting membrane that restricts glucose flux, switching to a mediator to transfer electrons, or using an enzyme variant with a higher Km.

## 詳解 3 質子漏的四個後果

漏增加 → 梯度下降 → ATP 合酶速率下降；電子傳遞鏈為補梯度加速 → 氧耗上升；能量以熱散失 → 產熱上升；
膜電位下降通常使 ROS 生成減少，因電子回流驅動力減弱。四者方向不一，故氧耗上升可以是「更努力」也可以是「更浪費」。
判斷要同時量 ATP 產率 P/O 比：正常每 O 原子約 2.5 ATP，漏大時可跌至 1.5 以下。

Increased leakage → the gradient falls → the rate of ATP synthase falls; the electron transport chain accelerates to restore the gradient → oxygen consumption rises; energy is lost as heat → heat production rises; and the fall in membrane potential usually reduces ROS generation, because the driving force for electron backflow is weakened. The four changes do not all point the same way, so a rise in oxygen consumption can mean either "working harder" or "being more wasteful." Judgement requires measuring the ATP yield, the P/O ratio, at the same time: normally about 2.5 ATP per O atom, which can fall below 1.5 when leakage is large.

## 詳解 4 通透性決定膜電位

濃度梯度提供電池電壓 E_K 約 -95 mV、E_Na 約 +66 mV，通透性決定哪顆電池接上電路。
靜息 P_K:P_Na 約 25:1，電位 -70 mV；刺激使電壓門控 Na 通道開，P_Na 增至 P_K 的約 20 倍，電位衝向 +30 mV。
通道失活與 K 通道開啟使 P_K 重新主導，復極化。背誦濃度而不懂通透性，無法解釋高血鉀與局麻藥作用。

Concentration gradients provide the battery voltages, E_K of about -95 mV and E_Na of about +66 mV, while permeability determines which battery is connected to the circuit. At rest P_K:P_Na is about 25:1 and the potential is -70 mV; a stimulus opens voltage-gated Na channels, P_Na rises to about 20 times P_K, and the potential rushes toward +30 mV. Channel inactivation and the opening of K channels make P_K dominant again, producing repolarisation. Memorising concentrations without understanding permeability cannot explain hyperkalaemia or the action of local anaesthetics.

## 詳解 5 人工胰腺振盪

CGM 延遲 5–15 min、皮下胰島素起效 15–30 min、峰值 60–90 min，總延遲可達 1 小時以上。
控制器看見高血糖時，之前劑量尚未完全作用，若再加量，兩劑疊加造成遲發低血糖，繼而反彈高血糖。
解法：MPC 模型預測、胰島素在體量 insulin on board 扣減、增益隨血糖變化率調節、以及低血糖預測暫停。

The CGM delay is 5–15 min, subcutaneous insulin takes 15–30 min to take effect and peaks at 60–90 min, so the total delay can exceed 1 hour. When the controller sees high blood glucose, the previous dose has not yet fully acted; if it adds more, the two doses stack and cause delayed hypoglycaemia, followed by rebound hyperglycaemia. Solutions: MPC model prediction, deduction of insulin on board, gain adjustment according to the rate of change of blood glucose, and predictive suspension for hypoglycaemia.

## 詳解 6 己糖胺通路如何扭曲訊號

正常約 2–3% 葡萄糖經己糖胺通路 hexosamine pathway 產 UDP-GlcNAc，用於蛋白 O-GlcNAc 修飾。
高血糖時分流比例上升，轉錄因子與訊號蛋白被過度修飾，胰島素訊號與血管功能被改寫，DeFronzo 2009 將此連到糖尿病併發症。
關鍵洞見：毒性不是葡萄糖本身「腐蝕」，而是代謝分流把營養狀態誤譯成訊號狀態。

Normally about 2–3% of glucose passes through the hexosamine pathway to produce UDP-GlcNAc, which is used for O-GlcNAc modification of proteins. In hyperglycaemia the proportion diverted rises, transcription factors and signalling proteins are excessively modified, and insulin signalling and vascular function are rewritten; DeFronzo 2009 linked this to diabetic complications. The key insight: the toxicity is not glucose itself "corroding" tissue, but metabolic rerouting mistranslating nutritional state into signalling state.

## 詳解 7 單靶點為何常失敗

分流：抑制一條路，底物改走其他路；冗餘：同工酶 isozyme 替補；補償：回饋上調上游產量或受體表達。
例：只抑肝糖輸出，腎糖重吸收與食慾可能補償；故現代糖尿病治療常聯合二甲雙胍、GLP-1 受體激動劑、SGLT2 抑制劑多機制。
Kitano 2002 的穩健性概念預測了這種失敗模式，藥物設計應先畫網絡再選靶點。

Rerouting: inhibit one pathway and the substrate takes another; redundancy: an isozyme substitutes; compensation: feedback upregulates upstream production or receptor expression. Example: if only hepatic glucose output is inhibited, renal glucose reabsorption and appetite may compensate; modern diabetes treatment therefore often combines multiple mechanisms — metformin, GLP-1 receptor agonists, and SGLT2 inhibitors. The robustness concept of Kitano 2002 predicted this failure mode: drug design should draw the network first and only then choose the target.

## 詳解 8 脂質體的穩定與融合張力

血液中要穩定：膽固醇與 PEG 化提高循環時間、減少洩漏；到靶細胞又要融合或內吞釋放：pH 敏感脂質在內體酸性環境改變構象。
Singer 1972 模型提醒我們膜是動態流體，設計參數是相變溫度、脂質組成與表面電荷的平衡。
過穩則不釋放、過活則未到靶先漏，治療窗來自這組張力的定量調校，如脂質體阿黴素的臨床取捨。

In the blood it must be stable: cholesterol and PEGylation increase circulation time and reduce leakage; at the target cell it must fuse or be endocytosed and release its contents: pH-sensitive lipids change conformation in the acidic environment of the endosome. The model of Singer 1972 reminds us that a membrane is a dynamic fluid, and the design parameters are a balance of phase-transition temperature, lipid composition, and surface charge. Too stable and it does not release; too active and it leaks before reaching the target; the therapeutic window comes from quantitative tuning of this tension, as in the clinical trade-offs of liposomal doxorubicin.

## 詳解 9 運動改善胰島素敏感性

肌肉收縮活化 AMPK 與鈣訊號，不依賴胰島素即促使 GLUT4 轉位到膜上攝糖；運動後數小時至一天胰島素敏感性仍提高。
長期訓練增加線粒體數量與氧化酶，脂質中間產物清除加快，呼應 Lowell 2005 的線粒體框架。
數字上，單次中等強度運動後葡萄糖攝取可增數倍；這也是為何活動量是糖尿病處方而非生活建議。

Muscle contraction activates AMPK and calcium signalling and, independently of insulin, causes GLUT4 to translocate to the membrane to take up glucose; insulin sensitivity remains raised for several hours to a day after exercise. Long-term training increases mitochondrial number and oxidative enzymes and speeds the clearance of lipid intermediates, echoing the mitochondrial framework of Lowell 2005. Numerically, glucose uptake after a single bout of moderate-intensity exercise can increase several-fold; this is why physical activity is a diabetes prescription rather than lifestyle advice.

## 詳解 10 整合模擬項目設計

案例：一名二型糖尿病患者餐後血糖 14 mmol/L、血 pH 7.32、血鉀 5.6 mmol/L，佩戴 CGM 與胰島素泵。
化學層算緩衝與 pH；酶層算葡萄糖激酶與傳感器飽和；能量層估 ATP 產率與乳酸；膜層算 E_K 與心電風險；生理層設計閉環增益與延遲補償。
評分 rubric 每層 20 分，跨層推論額外加分，單層背誦封頂——這正是 Phase 1 整合的考核哲學。

Case: a patient with type 2 diabetes has postprandial blood glucose of 14 mmol/L, blood pH 7.32, and blood potassium of 5.6 mmol/L, and is wearing a CGM and an insulin pump. At the chemistry level, calculate buffering and pH; at the enzyme level, calculate glucokinase and sensor saturation; at the energy level, estimate ATP yield and lactate; at the membrane level, calculate E_K and electrocardiographic risk; at the physiology level, design closed-loop gain and delay compensation. The scoring rubric gives 20 points per level, with extra points for cross-level reasoning and a cap for single-level memorisation — this is precisely the assessment philosophy of Phase 1 integration.

## 閱讀排程與自測清單 Study Plan

| 天 | 閱讀 | 產出 |
|---|---|---|
| Day 1 | Campbell Ch.1–5，Reece 2017 | pH 與緩衝計算一頁 |
| Day 2 | Alberts Ch.2–3，Alberts 2014 | 蛋白摺疊與酶動力學圖 |
| Day 3 | Campbell Ch.6–10 | 葡萄糖到 ATP 能量帳 |
| Day 4 | Guyton Ch.1–5，Hall 2020 | Nernst 與回饋增益計算 |
| Day 5 | Kitano 2002；Heng 2010 | 還原 vs 系統辯論提綱 |
| Day 6 | DeFronzo 2009；Lowell 2005 | 糖尿病機制網絡圖 |
| Day 7 | 全週回顧 | 限時模擬考試與訂正 |

自測清單：

Self-test checklist:

- [ ] 不看書畫出化學→分子→酶→ATP→膜→生理因果鏈，並標數字

  Without looking at the book, draw the causal chain chemistry → molecules → enzymes → ATP → membranes → physiology, and label it with numbers.

- [ ] 手算 pH、Michaelis–Menten、Nernst、ATP ΔG 各一題

  Calculate by hand one problem each for pH, Michaelis–Menten, Nernst, and ATP ΔG.

- [ ] 解釋 Singer 1972、Mitchell 1961、Hodgkin 1952、Cannon 1932、Kitano 2002 各自貢獻

  Explain the respective contributions of Singer 1972, Mitchell 1961, Hodgkin 1952, Cannon 1932, and Kitano 2002.

- [ ] 用 DeFronzo 2009 與 Lowell 2005 解釋同一名糖尿病患者

  Use DeFronzo 2009 and Lowell 2005 to explain the same patient with diabetes.

- [ ] 設計一個閉環人工胰腺並指出延遲與增益取捨

  Design a closed-loop artificial pancreas and point out the trade-offs between delay and gain.

- [ ] 完成 Phase 1 Mock Exam、Integration Essay、Portfolio Review

  Complete the Phase 1 Mock Exam, Integration Essay, and Portfolio Review.

## 結語：整合即工程能力

Phase 1 的五週不是五個科目，而是同一台機器的五個尺度。化學給出可能性邊界，酶給出速率，
能量學給出帳本，膜給出介面，生理給出控制，系統生物學給出整體行為。
生物醫學工程師的價值，正在於能在這五個尺度之間自由換算——把 mmol/L 換成 mV、把 mV 換成 kJ/mol、
把 kJ/mol 換成傳感器讀數與臨床決策。Week 6 讀完這份指南，請帶著這張換算表進入 Phase 2。

The five weeks of Phase 1 are not five subjects but five scales of the same machine. Chemistry gives the boundary of what is possible, enzymes give the rates, energetics gives the ledger, membranes give the interface, physiology gives the control, and systems biology gives the overall behaviour. The value of a biomedical engineer lies precisely in being able to convert freely among these five scales — converting mmol/L into mV, mV into kJ/mol, and kJ/mol into sensor readings and clinical decisions. Having finished reading this Week 6 guide, take this conversion table with you into Phase 2.
