# Week 1 Notes — BME Intro + Chemistry Foundations

> 課程定位：HKU BMED1207 第一週，生物醫學工程入門與化學基礎。
> 本週不是背元素表，而是建立一套能預測分子行為的工程語言：
> 電子如何分佈、鍵有多極性、水如何組織、酸鹼如何平衡、
> 以及功能基團如何決定藥物、材料與感測器的表現。
> 學完本週，你應該能由電負度差判斷鍵型、由 pKa 判斷離子化比例、
> 由疏水效應解釋膜與蛋白質折疊，並把這些判斷轉成設計決策。

Course positioning: Week 1 of HKU BMED1207, an introduction to biomedical engineering and the foundations of chemistry. This week is not about memorising the periodic table, but about building an engineering language that can predict molecular behaviour: how electrons are distributed, how polar a bond is, how water organises itself, how acids and bases balance, and how functional groups determine the performance of drugs, materials and sensors. After this week, you should be able to judge bond type from the electronegativity difference, judge the proportion ionised from pKa, explain membranes and protein folding from the hydrophobic effect, and turn these judgements into design decisions.

## 本週學習地圖 Learning Map

生物醫學工程師每天面對的其實是化學問題，只是包裝不同：
血糖感測器要在 pH 7.4、含蛋白質的血液中保持選擇性；
藥物要在胃酸 pH 1.5–2 與腸道 pH 6–7.5 之間先溶解、再穿膜；
水凝膠支架要在 37 °C、約 290 mOsm/kg 的環境中不令細胞脫水；
人工血管表面要抵抗血小板黏附，卻又不能毒害內皮細胞。
這些問題的共同底層都是本週五個主題：原子與電子、化學鍵與極性、
水與氫鍵、pH 與緩衝、功能基團與自組裝。

What biomedical engineers face every day is in fact chemistry problems, only packaged differently: a glucose sensor must remain selective in blood at pH 7.4 that contains proteins; a drug must first dissolve and then cross a membrane between gastric acid at pH 1.5–2 and the intestine at pH 6–7.5; a hydrogel scaffold must not dehydrate cells in an environment at 37 °C and about 290 mOsm/kg; and the surface of an artificial blood vessel must resist platelet adhesion without poisoning endothelial cells. The common foundation beneath all these problems is this week's five themes: atoms and electrons, chemical bonds and polarity, water and hydrogen bonding, pH and buffers, and functional groups and self-assembly.

建議學習順序：先讀 5 個核心心智模型建立全景，再讀 3 個根本分歧
理解專家為何爭論，然後用 Deep Dive 1–5 逐個打深，
最後遮住詳解 1–10 自行作答 10 個深度問題，再對照核查。

Suggested study order: first read the 5 core mental models to build the overall picture, then read the 3 fundamental disagreements to understand why experts argue, then work through Deep Dive 1–5 one by one in depth, and finally cover up Solutions 1–10, answer the 10 deep questions yourself, and then check your answers against them.

```mermaid
mindmap
  root((Week 1 Chemistry))
    Atoms and electrons
      Valence
      Electronegativity
    Bonds and polarity
      Covalent
      Ionic
      Hydrogen bond
    Water
      Hydrophobic effect
      Osmosis
    Acid and base
      pH and pKa
      Buffers
    Functional groups
      Drugs
      Biomaterials
```

## 中英對照術語表 Terminology Table

| English | 中文 | 一句定義 | BME 例子 |
|---|---|---|---|
| Electronegativity | 電負度 | 原子在鍵中吸引共享電子的傾向 | 判斷 C–O 鍵極性 |
| Valence electron | 價電子 | 最外層、參與成鍵的電子 | 碳有 4 個價電子 |
| Covalent bond | 共價鍵 | 共享電子對形成的鍵 | 肽鍵、DNA 骨架 |
| Ionic bond | 離子鍵 | 陽離子與陰離子間靜電吸引 | NaCl 晶體、鹽橋 |
| Hydrogen bond | 氫鍵 | 與 N、O、F 相連的 H 與孤對電子的吸引 | DNA 鹼基配對 |
| Hydrophobic effect | 疏水效應 | 非極性表面在水中聚集以釋放有序水 | 膜形成、蛋白折疊 |
| Amphipathic | 兩親性 | 同一分子兼具親水與疏水部分 | 磷脂、膽鹽 |
| Acid dissociation constant | 酸解離常數 Ka | 酸給出質子的平衡常數 | pKa 決定離子化比例 |
| Buffer | 緩衝液 | 弱酸與其共軛鹼組成的抗 pH 變化系統 | 血液碳酸氫鹽系統 |
| Osmolarity | 滲透濃度 | 每升溶液中滲透活性粒子總量 | 0.9% NaCl 約 308 mOsm/L |
| Functional group | 功能基團 | 決定反應性的一組原子 | 羥基、羧基、氨基 |
| Gibbs free energy | 吉布斯自由能 | 定溫定壓下可做功的能量變化 | ΔG 小於 0 為自發 |
| Dielectric constant | 介電常數 | 介質削弱靜電作用的能力 | 水約 78.5（25 °C） |
| Zwitterion | 兩性離子 | 同時帶正、負電荷但淨電荷可為零 | 胺基酸在生理 pH |
| Self-assembly | 自組裝 | 分子靠弱作用自發形成有序結構 | 脂質體、微胞 |

## 5 個核心心智模型

### 模型 1：電子雲與電負度 Electron Cloud and Electronegativity

- 學者：Pauling 1932 提出電負度標度，Pauling 1939 系統化化學鍵理論。

  Scholars: Pauling (1932) proposed the electronegativity scale, and Pauling (1939) systematised the theory of the chemical bond.

- 機制：電子不是沿固定軌道運行，而以機率雲分佈；成鍵時，
  電負度較大的原子把共享電子拉近自己，形成部分電荷 δ− 與 δ+。
  電負度差 Δχ 越大，鍵的離子性越強。經驗分界約為：
  Δχ < 0.4 非極性共價、0.4–1.7 極性共價、> 1.7 以離子性為主，
  但這只是粗略指引，實際還受原子大小、溶劑與晶格能影響。

  Mechanism: electrons do not travel along fixed orbits, but are distributed as a probability cloud; when a bond forms, the more electronegative atom pulls the shared electrons closer to itself, forming partial charges δ− and δ+. The larger the electronegativity difference Δχ, the stronger the ionic character of the bond. The empirical boundaries are approximately: Δχ < 0.4 for non-polar covalent, 0.4–1.7 for polar covalent, and > 1.7 for predominantly ionic, but this is only a rough guide, and in reality atomic size, solvent and lattice energy also have an effect.

- 具體數字：Pauling 標度 F = 3.98、O = 3.44、N = 3.04、
  C = 2.55、H = 2.20、Na = 0.93、Cl = 3.16。
  故 C–H 的 Δχ = 0.35（近非極性），C–O 為 0.89（極性），
  O–H 為 1.24（強極性），Na–Cl 為 2.23（離子性）。

  Specific numbers: on the Pauling scale F = 3.98, O = 3.44, N = 3.04, C = 2.55, H = 2.20, Na = 0.93 and Cl = 3.16. Hence the Δχ of C–H is 0.35 (nearly non-polar), that of C–O is 0.89 (polar), that of O–H is 1.24 (strongly polar), and that of Na–Cl is 2.23 (ionic in character).

- BME 應用：預測藥物與受體的氫鍵供體/受體位置、
  聚合物表面親水性、以及感測器電極上自組裝單層的取向。
  例如把 –OH 換成 –CH3 會去掉氫鍵供體，通常降低水溶性。

  BME applications: predicting the positions of hydrogen-bond donors and acceptors between a drug and its receptor, the hydrophilicity of a polymer surface, and the orientation of a self-assembled monolayer on a sensor electrode. For example, replacing –OH with –CH3 removes a hydrogen-bond donor and usually lowers water solubility.

### 模型 2：酸鹼緩衝與 Henderson–Hasselbalch 平衡

- 學者：Henderson 1908 推導緩衝關係，Hasselbalch 1916 改寫成對數形式。

  Scholars: Henderson (1908) derived the buffer relationship, and Hasselbalch (1916) rewrote it in logarithmic form.

- 機制：弱酸 HA 與共軛鹼 A− 共存時，加入的 H+ 大部分被 A− 接收，
  加入的 OH− 大部分與 HA 反應，pH 只隨比值 [A−]/[HA] 的對數移動。
  緩衝容量在 pH 接近 pKa 時最大；但血液是開放系統，
  肺可呼出 CO2、腎可調節 HCO3−，所以有效容量遠大於封閉試管。

  Mechanism: when a weak acid HA coexists with its conjugate base A−, most of the added H+ is taken up by A− and most of the added OH− reacts with HA, so the pH moves only with the logarithm of the ratio [A−]/[HA]. Buffer capacity is greatest when the pH is close to the pKa; but blood is an open system, the lungs can exhale CO2 and the kidneys can regulate HCO3−, so its effective capacity is far greater than that of a closed test tube.

- 具體數字：血漿 pH 7.35–7.45；碳酸系統表觀 pKa 約 6.1，
  正常 [HCO3−] 約 24 mmol/L、溶解 CO2 約 1.2 mmol/L，
  比值 20:1，log10(20) = 1.30，故 pH = 6.1 + 1.3 = 7.4。
  細胞內磷酸鹽 pKa2 約 7.2，更接近胞內 pH 約 7.0–7.2。

  Specific numbers: plasma pH is 7.35–7.45; the apparent pKa of the carbonic acid system is about 6.1, normal [HCO3−] is about 24 mmol/L and dissolved CO2 about 1.2 mmol/L, a ratio of 20:1, and log10(20) = 1.30, so pH = 6.1 + 1.3 = 7.4. The pKa2 of intracellular phosphate is about 7.2, closer to the intracellular pH of about 7.0–7.2.

- BME 應用：血氣分析儀、透析液配方、細胞培養基（常用
  bicarbonate/CO2 或 HEPES 緩衝）、pH 響應型藥物釋放載體。

  BME applications: blood gas analysers, dialysis fluid formulations, cell culture media (commonly using bicarbonate/CO2 or HEPES buffering), and pH-responsive drug-release carriers.

### 模型 3：水是主動參與者 Water as an Active Solvent

- 學者：Kauzmann 1959 闡述疏水效應與蛋白穩定性；
  Tanford 1980 系統總結疏水效應；Ball 2017 回顧水的結構爭論。

  Scholars: Kauzmann (1959) expounded the hydrophobic effect and protein stability; Tanford (1980) systematically summarised the hydrophobic effect; and Ball (2017) reviewed the debate over the structure of water.

- 機制：每個水分子有兩個 O–H 氫鍵供體與兩對孤對電子受體，
  平均形成約 3.4 個氫鍵（液態水、室溫，隨定義而異）。
  氫鍵約 15–25 kJ/mol，比共價鍵弱一個數量級，卻數量龐大。
  非極性表面迫使鄰近水分子形成較有序的籠狀排列、熵降低；
  非極性基團聚集可釋放這些水、熵增加，這就是疏水效應，
  本質上多為熵驅動，而非非極性基團彼此「相吸」。

  Mechanism: each water molecule has two O–H hydrogen-bond donors and two lone-pair acceptors, and forms on average about 3.4 hydrogen bonds (in liquid water at room temperature, depending on the definition used). A hydrogen bond is about 15–25 kJ/mol, an order of magnitude weaker than a covalent bond, yet they are enormous in number. A non-polar surface forces neighbouring water molecules into a more ordered cage-like arrangement and lowers entropy; when non-polar groups aggregate, this water is released and entropy increases, and this is the hydrophobic effect, which is in essence mostly entropy-driven rather than a matter of non-polar groups 'attracting' one another.

- 具體數字：25 °C 表面張力 72.8 mN/m、比熱容 4.18 J/(g·K)、
  蒸發焓約 2260 J/g（100 °C）或約 2400 J/g（體溫附近）、
  介電常數約 78.5、冰密度 0.917 g/cm³ 而液態水約 1.00 g/cm³。

  Specific numbers: at 25 °C the surface tension is 72.8 mN/m, the specific heat capacity is 4.18 J/(g·K), the enthalpy of vaporisation is about 2260 J/g (at 100 °C) or about 2400 J/g (near body temperature), the dielectric constant is about 78.5, and the density of ice is 0.917 g/cm³ while that of liquid water is about 1.00 g/cm³.

- BME 應用：水凝膠含水量常超過 90% 仍保持形狀；
  肺泡表面活性劑降低表面張力，否則小肺泡會塌陷；
  出汗蒸發 1 L 汗液約帶走 2400 kJ 熱量。

  BME applications: a hydrogel can keep its shape even when its water content often exceeds 90%; pulmonary surfactant lowers surface tension, without which small alveoli would collapse; and evaporating 1 L of sweat carries away about 2400 kJ of heat.

### 模型 4：功能基團決定反應性 Functional Group Hierarchy

- 學者：Woodward 1965 因有機合成獲諾貝爾獎，其工作體現
  「先認功能基團、再談骨架」的思維；Lipinski 1997 提出
  口服藥物類藥性經驗規則，把功能基團數目量化。

  Scholars: Woodward (1965) received the Nobel Prize for organic synthesis, and his work embodies the thinking of 'recognise the functional groups first, then discuss the skeleton'; Lipinski (1997) proposed empirical rules for the drug-likeness of oral drugs, quantifying the numbers of functional groups.

- 機制：碳骨架提供形狀，功能基團提供電荷、氫鍵與反應位點。
  –OH 親水且可供氫鍵；–COOH 的 pKa 約 4–5，在 pH 7.4 多為 –COO−；
  –NH2 的共軛酸 pKa 約 9–10.5，在 pH 7.4 多為 –NH3+；
  –SH 可氧化成二硫鍵 –S–S–；磷酸基在生理 pH 帶負電。

  Mechanism: the carbon skeleton provides the shape, while functional groups provide charge, hydrogen bonding and reaction sites. –OH is hydrophilic and can donate a hydrogen bond; the pKa of –COOH is about 4–5, so at pH 7.4 it is mostly –COO−; the pKa of the conjugate acid of –NH2 is about 9–10.5, so at pH 7.4 it is mostly –NH3+; –SH can be oxidised to a disulfide bond –S–S–; and the phosphate group carries a negative charge at physiological pH.

- 具體數字：Lipinski 1997 的經驗界線為分子量 ≤ 500 Da、
  log P ≤ 5、氫鍵供體 ≤ 5、受體 ≤ 10；違反越多，
  口服吸收風險越高，但抗生素與天然產物常有例外。

  Specific numbers: the empirical limits of Lipinski (1997) are a molecular weight ≤ 500 Da, log P ≤ 5, hydrogen-bond donors ≤ 5 and acceptors ≤ 10; the more violations there are, the higher the risk to oral absorption, although antibiotics and natural products are often exceptions.

- BME 應用：藥物修飾、生物材料表面官能化（例如用 –NH2
  共價固定抗體）、可降解聚酯 PLA 的酯鍵水解速率調控。

  BME applications: drug modification, functionalising the surface of biomaterials (for example using –NH2 to covalently immobilise antibodies), and controlling the hydrolysis rate of the ester bonds in the degradable polyester PLA.

### 模型 5：熱力學與自組裝 Thermodynamics and Self-Assembly

- 學者：Prigogine 1977 因耗散結構獲諾貝爾獎；
  Mitchell 1961 提出化學滲透學說，把質子梯度與 ATP 合成連結。

  Scholars: Prigogine (1977) received the Nobel Prize for dissipative structures; Mitchell (1961) proposed the chemiosmotic theory, linking the proton gradient to ATP synthesis.

- 機制：定溫定壓下 ΔG = ΔH − TΔS；ΔG < 0 的過程自發。
  磷脂在水中自發形成雙層：疏水尾避水使水熵增加，
  親水頭與水形成氫鍵與離子作用。生命並不違反熱力學，
  而是靠持續輸入能量維持非平衡穩態，廢熱與廢物排出體外。

  Mechanism: at constant temperature and pressure ΔG = ΔH − TΔS, and a process with ΔG < 0 is spontaneous. Phospholipids spontaneously form a bilayer in water: the hydrophobic tails avoiding water increases the entropy of the water, while the hydrophilic heads form hydrogen bonds and ionic interactions with water. Life does not violate thermodynamics; rather, it maintains a non-equilibrium steady state through a continuous input of energy, with waste heat and waste products discharged from the body.

- 具體數字：ATP 水解標準轉化自由能 ΔG°′ 約 −30.5 kJ/mol，
  細胞內因 ATP/ADP 比值高，實際約 −50 kJ/mol；
  線粒體質子驅動力約 180–220 mV，每個質子回流約釋放
  17–21 kJ/mol，合成 1 個 ATP 約需 3–4 個質子（含轉運成本）。

  Specific numbers: the standard transformed free energy of ATP hydrolysis, ΔG°′, is about −30.5 kJ/mol, but inside the cell, because the ATP/ADP ratio is high, the actual value is about −50 kJ/mol; the mitochondrial proton motive force is about 180–220 mV, each proton flowing back releases about 17–21 kJ/mol, and synthesising 1 ATP requires about 3–4 protons (including transport costs).

- BME 應用：脂質體與微胞藥物載體、組織工程自組裝肽水凝膠、
  以及人工細胞與生物反應器的能量預算設計。

  BME applications: liposome and micelle drug carriers, self-assembling peptide hydrogels for tissue engineering, and energy-budget design for artificial cells and bioreactors.

```mermaid
flowchart TD
  A[Electron distribution] --> B[Bond polarity]
  B --> C[Hydrogen bonding]
  C --> D[Water structure]
  D --> E[Hydrophobic effect]
  E --> F[Membrane and folding]
  B --> G[Functional groups]
  G --> H[pKa and charge]
  H --> I[Drug absorption]
  F --> J[BME design]
  I --> J
```

## 3 個根本分歧

### 分歧 1：液態水的結構——連續網絡還是兩態混合？

- A 方（連續網絡觀）：水是單一、快速重組的氫鍵網絡，
  局部密度與鍵角連續分佈，沒有兩種截然不同的「水物種」。
  最強論據是超快光譜顯示氫鍵在皮秒尺度不斷斷裂重組，
  且多數熱力學量可由連續模型解釋。Ball 2017 提醒，
  「兩態」語言容易被誤讀為存在兩種化學物質。

  Side A (the continuous-network view): water is a single, rapidly reorganising hydrogen-bond network, with local density and bond angles distributed continuously and no two sharply distinct 'species of water'. The strongest evidence is that ultrafast spectroscopy shows hydrogen bonds continually breaking and reforming on the picosecond timescale, and that most thermodynamic quantities can be explained by a continuous model. Ball (2017) warns that 'two-state' language is easily misread as meaning that two chemical substances exist.

- B 方（兩態/局部有序觀）：水中存在低密度、四面體有序的
  局部結構與高密度、扭曲的局部結構之間的漲落，
  這能解釋水的密度極大值（4 °C）、等溫壓縮率異常等反常性質。

  Side B (the two-state/local-order view): within water there are fluctuations between low-density, tetrahedrally ordered local structures and high-density, distorted local structures, and this can explain anomalous properties such as the density maximum of water (at 4 °C) and the anomaly in isothermal compressibility.

- 含意：對 BME 而言，爭論影響藥物水合自由能與蛋白質表面
  水分子置換的計算模型選擇；工程上應報告所用力場與水模型
  （例如 TIP3P、SPC/E），而非宣稱已「看見」水的真實結構。

  Implication: for BME, the debate affects the choice of computational model for drug hydration free energies and the displacement of water molecules at protein surfaces; in engineering work one should report the force field and water model used (for example TIP3P or SPC/E) rather than claiming to have 'seen' the true structure of water.

### 分歧 2：pKa 是分子的固有常數，還是環境的函數？

- A 方（熱力學觀）：pKa 由標準狀態定義，是平衡常數，
  在給定溫度、溶劑與離子強度下可精確測量與製表。
  最強論據是稀溶液滴定重現性高，Henderson 1908 與
  Hasselbalch 1916 的框架至今仍是臨床血氣判讀基礎。

  Side A (the thermodynamic view): pKa is defined by the standard state and is an equilibrium constant that, at a given temperature, solvent and ionic strength, can be measured precisely and tabulated. The strongest evidence is the high reproducibility of titration in dilute solution, and the framework of Henderson (1908) and Hasselbalch (1916) remains to this day the basis for interpreting clinical blood gases.

- B 方（環境/動力學觀）：蛋白質內部、膜界面或酶活性位點的
  局部介電環境與鄰近電荷可令表觀 pKa 移動數個單位；
  酶催化中真正重要的是過渡態的質子化，而非基態 pKa。
  例如溶菌酶活性位點谷氨酸的 pKa 因疏水環境而明顯升高。

  Side B (the environmental/kinetic view): the local dielectric environment and neighbouring charges inside a protein, at a membrane interface or in an enzyme active site can shift the apparent pKa by several units; in enzyme catalysis what truly matters is the protonation of the transition state, not the ground-state pKa. For example, the pKa of the glutamate in the active site of lysozyme is markedly raised because of its hydrophobic environment.

- 含意：用水中 pKa 預測藥物在膜或靶點的電荷狀態會出錯；
  設計 pH 響應載體時，必須在目標介質（血清、腫瘤間質液）
  中實測表觀 pKa，而不能只查表。

  Implication: using the pKa in water to predict the charge state of a drug at a membrane or target will lead to errors; when designing a pH-responsive carrier, the apparent pKa must be measured in the target medium (serum or tumour interstitial fluid) and cannot simply be looked up in a table.

### 分歧 3：電負度是真實物理量，還是方便的經驗標度？

- A 方（Pauling 1932 經驗標度）：電負度由鍵能差推導，
  無單位、相對值，但預測鍵極性與反應性的實用性極高，
  教學與快速篩選無可替代。

  Side A (the empirical scale of Pauling (1932)): electronegativity is derived from differences in bond energy, is dimensionless and relative, but is extremely useful for predicting bond polarity and reactivity, and is irreplaceable in teaching and rapid screening.

- B 方（Allred 1958 等物理標度）：Allred 與 Rochow 以原子
  表面有效核電荷產生的電場定義電負度，有明確物理圖像；
  Mulliken 則以電離能與電子親和能平均定義。
  最強論據是不同標度在過渡金屬與高氧化態下排序可不一致，
  證明電負度並非單一可觀測量。

  Side B (physical scales such as that of Allred (1958)): Allred and Rochow defined electronegativity through the electric field produced by the effective nuclear charge at the surface of the atom, giving a clear physical picture; Mulliken, by contrast, defined it as the average of the ionisation energy and the electron affinity. The strongest evidence is that different scales can give inconsistent orderings for transition metals and high oxidation states, proving that electronegativity is not a single observable quantity.

- 含意：計算化學報告應註明標度來源；把 Δχ = 1.7 當作
  離子/共價的硬界線會誤判例如 HF（Δχ 約 1.78 卻為極性共價氣體）
  與 AlCl3 等中間情形。

  Implication: computational chemistry reports should state the source of the scale; treating Δχ = 1.7 as a hard boundary between ionic and covalent will misjudge intermediate cases such as HF (with Δχ of about 1.78 yet a polar covalent gas) and AlCl3.

```mermaid
graph LR
  A[Water structure debate] --> B[Continuous network]
  A --> C[Two state fluctuation]
  D[pKa debate] --> E[Intrinsic constant]
  D --> F[Environment dependent]
  G[Electronegativity debate] --> H[Empirical scale]
  G --> I[Physical definition]
  B --> J[Model choice matters]
  C --> J
  E --> J
  F --> J
  H --> J
  I --> J
```

## 10 個深度問題

1. 為什麼碳能成為生命骨架，而同族的矽不能形成同等豐富的有機世界？

   Why can carbon serve as the skeleton of life, while silicon in the same group cannot form an equally rich organic world?

2. 若氫鍵網絡被高鹽、尿素或極端溫度大幅擾動，細胞內反應會如何改變？

   If the hydrogen-bond network is greatly disturbed by high salt, urea or extreme temperature, how will reactions inside the cell change?

3. 血液緩衝在呼吸代償與腎功能衰竭時有何不同？為何 pKa 6.1 的系統仍有效？

   How does blood buffering differ between respiratory compensation and kidney failure? Why is a system with pKa 6.1 still effective?

4. 為什麼多數蛋白質在 40–60 °C 變性，而 DNA 熔解常需 80–95 °C？

   Why do most proteins denature at 40–60 °C, whereas DNA melting often requires 80–95 °C?

5. 血漿 pH 由 7.4 降至 7.2，[H+] 增加多少百分比？為何臨床上已屬嚴重？

   If plasma pH falls from 7.4 to 7.2, by what percentage does [H+] increase? Why is this already clinically serious?

6. 為什麼葡萄糖與 Na+ 都不能自由穿過脂質雙層，各需要什麼轉運蛋白？

   Why can neither glucose nor Na+ cross the lipid bilayer freely, and what transport proteins does each require?

7. 如何利用功能基團 pKa 優化口服藥吸收？弱酸與弱鹼的策略有何相反之處？

   How can functional-group pKa be used to optimise the absorption of an oral drug? In what opposite ways do the strategies for weak acids and weak bases differ?

8. 為什麼脂肪溶於非極性溶劑而不溶於水？這對藥物遞送有何啟示？

   Why does fat dissolve in non-polar solvents but not in water? What does this imply for drug delivery?

9. ATP 合成為何需要跨膜質子梯度，而不能直接用氧化反應的能量？

   Why does ATP synthesis require a transmembrane proton gradient, rather than directly using the energy of the oxidation reaction?

10. 若所有氫鍵瞬間消失，蛋白質、DNA 與細胞膜會分別發生什麼變化？

   If all hydrogen bonds disappeared instantaneously, what changes would occur respectively in proteins, DNA and the cell membrane?

## Deep Dive 1 原子結構與生命元素 Atomic Structure

生命主要由 C、H、O、N、P、S 六種元素構成，另需 Na、K、Ca、
Mg、Cl、Fe 等離子。電子排布決定成鍵數目：C（原子序 6）
為 1s²2s²2p²，4 個價電子；N（7）5 個價電子，通常成 3 鍵
並保留一對孤對電子；O（8）6 個價電子，通常成 2 鍵；
H（1）1 個價電子，成 1 鍵；P 可形成磷酸基的四面體結構；
S 與 O 同族，–SH 可氧化成二硫鍵。八隅體規則是實用指引，
但 P、S 在某些化合物可擴展八隅體，過渡金屬更不適用。

Life is composed mainly of the six elements C, H, O, N, P and S, and also requires ions such as Na, K, Ca, Mg, Cl and Fe. Electron configuration determines the number of bonds formed: C (atomic number 6) is 1s²2s²2p², with 4 valence electrons; N (7) has 5 valence electrons, usually forms 3 bonds and retains one lone pair; O (8) has 6 valence electrons and usually forms 2 bonds; H (1) has 1 valence electron and forms 1 bond; P can form the tetrahedral structure of the phosphate group; and S is in the same group as O, and –SH can be oxidised to a disulfide bond. The octet rule is a practical guide, but P and S can expand the octet in some compounds, and it does not apply at all to transition metals.

同位素是質子數相同、中子數不同的原子，化學性質近乎相同，
可用於追蹤與成像：¹⁴C 半衰期約 5730 年用於年代測定與示蹤，
⁹⁹ᵐTc 半衰期約 6.0 小時，廣泛用於心肌與骨骼 SPECT 掃描，
短半衰期意味輻射劑量隨時間迅速衰減。工程上選同位素要同時
考慮半衰期、射線能量、化學形態與供應鏈，而非只看訊號強度。

Isotopes are atoms with the same number of protons but different numbers of neutrons; their chemical properties are nearly identical, and they can be used for tracing and imaging: ¹⁴C has a half-life of about 5730 years and is used for dating and tracing, while ⁹⁹ᵐTc has a half-life of about 6.0 hours and is widely used in myocardial and bone SPECT scans, its short half-life meaning that the radiation dose decays rapidly with time. In engineering, choosing an isotope requires considering the half-life, the radiation energy, the chemical form and the supply chain together, rather than looking only at signal strength.

工作例：硫原子序 16，排布 1s²2s²2p⁶3s²3p⁴，6 個價電子，
與氧同族；半胱氨酸側鏈 –CH2–SH 兩分子氧化形成胱氨酸
–CH2–S–S–CH2–，二硫鍵約 240 kJ/mol，穩定胰島素等
分泌蛋白的三級結構。還原環境（細胞質含穀胱甘肽）不利二硫鍵，
故多數二硫鍵在內質網腔或胞外形成——這是區室化學的典型例子。

Worked example: sulfur has atomic number 16, the configuration 1s²2s²2p⁶3s²3p⁴ and 6 valence electrons, and is in the same group as oxygen; two molecules of the cysteine side chain –CH2–SH are oxidised to form cystine, –CH2–S–S–CH2–, and the disulfide bond, at about 240 kJ/mol, stabilises the tertiary structure of secreted proteins such as insulin. A reducing environment (the cytoplasm contains glutathione) does not favour disulfide bonds, so most disulfide bonds form in the lumen of the endoplasmic reticulum or outside the cell — a classic example of compartmental chemistry.

```mermaid
classDiagram
  class Carbon {
    valence 4
    bonds 4
  }
  class Nitrogen {
    valence 5
    bonds 3
  }
  class Oxygen {
    valence 6
    bonds 2
  }
  class Sulfur {
    valence 6
    bonds 2
  }
  Carbon --> Nitrogen : peptide bond
  Carbon --> Oxygen : hydroxyl or carbonyl
  Sulfur --> Sulfur : disulfide bond
```

## Deep Dive 2 化學鍵、極性與分子幾何 Bonds and Polarity

鍵能給出數量級感：C–C 約 348、C–H 約 413、C–O 約 360、
O–H 約 463、C=O 約 745、C≡N 約 891 kJ/mol；
氫鍵約 15–25、范德華作用每對原子約 0.4–4 kJ/mol。
共價鍵負責「結構不散」，弱作用負責「可逆識別」：
酶與底物、抗體與抗原、DNA 兩股之間若全是共價鍵，
就無法在生理溫度下快速結合與分離。Watson 1953 與
Crick 1953 的 DNA 雙螺旋模型正是靠 A–T 兩條、G–C 三條
氫鍵實現可逆配對與複製時解旋。

Bond energies give a sense of orders of magnitude: C–C about 348, C–H about 413, C–O about 360, O–H about 463, C=O about 745 and C≡N about 891 kJ/mol; a hydrogen bond is about 15–25, and a van der Waals interaction about 0.4–4 kJ/mol per pair of atoms. Covalent bonds are responsible for 'the structure not falling apart', while weak interactions are responsible for 'reversible recognition': if the contacts between an enzyme and its substrate, an antibody and an antigen, or the two strands of DNA were all covalent bonds, they could not bind and separate rapidly at physiological temperature. The DNA double-helix model of Watson (1953) and Crick (1953) relies precisely on two hydrogen bonds in A–T and three in G–C to achieve reversible pairing and unwinding during replication.

分子極性是鍵偶極的向量和：CO2 兩條 C=O 鍵偶極方向相反，
淨偶極為零，屬非極性分子；H2O 呈約 104.5° 彎曲形，
淨偶極約 1.85 D。判斷溶解度先看「相似相溶」，
再看氫鍵供體/受體與離子化：甲醇 CH3OH 的 –OH 可與水
互供氫鍵，故與水任意混溶；甲烷 CH4 無極性基團，
水中溶解度極低。K+ 通道選擇性則展示精確幾何的威力：
通道選擇性濾器羰基氧的間距恰好補償 K+ 脫水代價，
對較小的 Na+ 補償不足，故 K+ 通透性可高出約 1000 倍。

Molecular polarity is the vector sum of the bond dipoles: the two C=O bond dipoles in CO2 point in opposite directions, so the net dipole is zero and it is a non-polar molecule; H2O has a bent shape of about 104.5°, with a net dipole of about 1.85 D. To judge solubility, look first at 'like dissolves like', and then at hydrogen-bond donors and acceptors and ionisation: the –OH of methanol, CH3OH, can mutually donate hydrogen bonds with water, so methanol is miscible with water in all proportions; methane, CH4, has no polar group and its solubility in water is extremely low. The selectivity of the K+ channel, by contrast, displays the power of precise geometry: the spacing of the carbonyl oxygens in the channel's selectivity filter exactly compensates for the dehydration cost of K+, but compensates insufficiently for the smaller Na+, so the permeability to K+ can be about 1000 times higher.

偶極與靜電作用可用庫侖定律估算，介電常數越大、作用越弱，
這解釋為何離子鍵在晶體中強、在水中卻被水合作用拆散：

Dipole and electrostatic interactions can be estimated with Coulomb's law: the larger the dielectric constant, the weaker the interaction, and this explains why an ionic bond is strong in a crystal yet is pulled apart by hydration in water:

$$F = \frac{1}{4\pi\varepsilon_0\varepsilon_r}\frac{q_1 q_2}{r^2}$$

其中 F 為力（N），q1、q2 為電荷（C），r 為距離（m），
εr 為相對介電常數（水約 78.5、蛋白質內部約 4–10）。
數值例：同距、同電荷下，蛋白質疏水核心中的鹽橋作用力
約為水中的 78.5/5 ≈ 16 倍——這就是埋藏電荷代價高、
但一旦形成鹽橋又特別穩定的原因。

Here F is the force (N), q1 and q2 are the charges (C), r is the distance (m), and εr is the relative dielectric constant (about 78.5 for water and about 4–10 inside a protein). Numerical example: at the same distance and with the same charges, the force of a salt bridge in the hydrophobic core of a protein is about 78.5/5 ≈ 16 times that in water — this is why burying a charge is costly, but why a salt bridge, once formed, is especially stable.

## Deep Dive 3 pH、pKa 與緩衝計算 pH and Buffers

pH 定義為氫離子活度的負對數，稀溶液可近似用濃度：

pH is defined as the negative logarithm of the hydrogen-ion activity, and in dilute solution the concentration can be used as an approximation:

$$\mathrm{pH} = -\log_{10}[\mathrm{H}^+], \quad \mathrm{p}K_a = -\log_{10}K_a$$

Henderson–Hasselbalch 方程由 Ka 定義直接推導：

The Henderson–Hasselbalch equation is derived directly from the definition of Ka:

$$\mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[\mathrm{A}^-]}{[\mathrm{HA}]}$$

變量說明：[A−] 為共軛鹼濃度、[HA] 為弱酸濃度，
單位同為 mol/L，比值無單位。數值例（血液）：
pKa = 6.1、[HCO3−] = 24 mmol/L、[CO2] = 1.2 mmol/L，
pH = 6.1 + log10(20) = 6.1 + 1.30 = 7.40，與實測吻合。
反例檢驗：若 [HCO3−] 降至 12 而 CO2 不變，
pH = 6.1 + log10(10) = 7.10，屬嚴重代謝性酸中毒；
呼吸代償把 CO2 降至 0.6，比值回升至 20，pH 回到 7.40，
但代價是過度換氣與呼吸肌疲勞——代償不等於治癒。

Explanation of the variables: [A−] is the concentration of the conjugate base and [HA] the concentration of the weak acid, both in mol/L, and their ratio is dimensionless. Numerical example (blood): pKa = 6.1, [HCO3−] = 24 mmol/L and [CO2] = 1.2 mmol/L, so pH = 6.1 + log10(20) = 6.1 + 1.30 = 7.40, in agreement with measurement. Counter-example check: if [HCO3−] falls to 12 while CO2 is unchanged, pH = 6.1 + log10(10) = 7.10, which is severe metabolic acidosis; respiratory compensation lowers CO2 to 0.6, the ratio rises back to 20 and the pH returns to 7.40, but at the cost of hyperventilation and respiratory-muscle fatigue — compensation is not the same as cure.

緩衝容量例：0.10 mol/L 醋酸/醋酸鹽（pKa 4.74）等比混合，
pH = 4.74。加入 0.01 mol/L HCl 後，[A−] = 0.09、
[HA] = 0.11，pH = 4.74 + log10(0.09/0.11) = 4.65，
只跌 0.09；若同量 HCl 加入純水，pH 由 7 跌至 2。
臨床對應：糖尿病酮症酸中毒 pH < 7.3、HCO3− < 18 mmol/L；
COPD 呼吸性酸中毒 PaCO2 > 45 mmHg；判讀血氣必須同時看
pH、PaCO2、HCO3− 三者，單看 pH 無法分辨原發與代償。

Buffer-capacity example: 0.10 mol/L acetic acid/acetate (pKa 4.74) mixed in equal proportions gives pH = 4.74. After adding 0.01 mol/L HCl, [A−] = 0.09 and [HA] = 0.11, so pH = 4.74 + log10(0.09/0.11) = 4.65, a fall of only 0.09; if the same amount of HCl were added to pure water, the pH would fall from 7 to 2. Clinical correspondences: in diabetic ketoacidosis pH < 7.3 and HCO3− < 18 mmol/L; in COPD respiratory acidosis PaCO2 > 45 mmHg; and interpreting a blood gas requires looking at pH, PaCO2 and HCO3− all three together, since pH alone cannot distinguish the primary disturbance from compensation.

```mermaid
sequenceDiagram
  participant Body as Body
  participant Blood as Blood buffer
  participant Lung as Lungs
  participant Kidney as Kidney
  Body->>Blood: Add acid load
  Blood->>Blood: HCO3 binds H
  Blood->>Lung: CO2 rises
  Lung->>Body: Exhale CO2 in minutes
  Blood->>Kidney: Signal acid excess
  Kidney->>Body: Excrete H and remake HCO3 in days
```

## Deep Dive 4 水、滲透與疏水效應 Water and Osmosis

水的反常性質多源於氫鍵網絡：高比熱容使體溫不易波動，
高蒸發焓使出汗有效，冰密度較低使湖面結冰後水下仍可生存，
高介電常數使離子易溶解，高表面張力則需肺泡表面活性劑
（主要為二棕櫚醯磷脂醯膽鹼）降低，否則依 Laplace 定律，
小肺泡壓力過高會塌陷進大肺泡。早產兒表面活性劑不足
導致呼吸窘迫綜合症，外源補充表面活性劑是化學直接救命的例子。

Most of the anomalous properties of water arise from its hydrogen-bond network: its high specific heat capacity keeps body temperature from fluctuating easily, its high enthalpy of vaporisation makes sweating effective, the lower density of ice allows life to survive under water after a lake surface freezes, its high dielectric constant makes ions dissolve readily, and its high surface tension must be lowered by pulmonary surfactant (mainly dipalmitoylphosphatidylcholine), otherwise, by Laplace's law, the pressure in small alveoli would be too high and they would collapse into larger alveoli. Insufficient surfactant in premature infants causes respiratory distress syndrome, and giving exogenous surfactant is an example of chemistry directly saving lives.

滲透壓由滲透活性粒子總濃度決定，稀溶液近似 van't Hoff 關係：

Osmotic pressure is determined by the total concentration of osmotically active particles, and for dilute solutions the van't Hoff relation is an approximation:

$$\Pi = iCRT$$

其中 Π 為滲透壓（Pa 或 atm），i 為 van't Hoff 因子，
C 為莫耳濃度（mol/L），R = 0.08206 L·atm/(mol·K)，T 為絕對溫度。
數值例：0.9% NaCl 即 9 g/L，除以莫耳質量 58.44 g/mol
得 0.154 mol/L，i 約 2（實際略低於 2），滲透濃度約
308 mOsm/L，接近血漿約 285–295 mOsm/kg，故稱生理鹽水。
5% 葡萄糖為 50 g/L ÷ 180 g/mol = 0.278 mol/L，
約 278 mOsm/L，輸注時等滲，但葡萄糖被代謝後留下自由水，
實際變成低滲——輸液選擇必須考慮代謝後的命運。

Here Π is the osmotic pressure (Pa or atm), i is the van't Hoff factor, C is the molar concentration (mol/L), R = 0.08206 L·atm/(mol·K), and T is the absolute temperature. Numerical example: 0.9% NaCl is 9 g/L, which divided by the molar mass of 58.44 g/mol gives 0.154 mol/L, and with i of about 2 (in reality slightly less than 2) the osmolarity is about 308 mOsm/L, close to plasma at about 285–295 mOsm/kg, which is why it is called physiological saline. 5% glucose is 50 g/L ÷ 180 g/mol = 0.278 mol/L, about 278 mOsm/L, and is isotonic when infused, but after the glucose is metabolised free water is left behind and it effectively becomes hypotonic — the choice of infusion fluid must take into account its fate after metabolism.

疏水效應的工程翻譯：把非極性藥物裝進脂質體雙層或微胞核心，
把親水藥物裝進脂質體水相核心；把水凝膠交聯密度提高可降低
溶脹與溶質擴散；把材料表面做成超親水可減少蛋白吸附，
但細胞黏附也隨之下降，組織工程常需再接上 RGD 等黏附肽。

The engineering translation of the hydrophobic effect: load a non-polar drug into the bilayer of a liposome or the core of a micelle, and load a hydrophilic drug into the aqueous core of a liposome; increasing the crosslinking density of a hydrogel can reduce swelling and solute diffusion; and making a material surface superhydrophilic can reduce protein adsorption, but cell adhesion falls along with it, so tissue engineering often requires further attachment of adhesion peptides such as RGD.

```mermaid
stateDiagram-v2
  [*] --> Isotonic
  Isotonic --> Hypotonic: water enters cell
  Isotonic --> Hypertonic: water leaves cell
  Hypotonic --> Swollen: volume rises
  Hypertonic --> Shrunken: volume falls
  Swollen --> Isotonic: solute restored
  Shrunken --> Isotonic: water restored
```

## Deep Dive 5 功能基團、自由能與藥物設計 Functional Groups

六個必認基團：羥基 –OH（醇、糖）、羧基 –COOH（脂肪酸、
胺基酸）、氨基 –NH2（蛋白、鹼基）、硫氫基 –SH（半胱氨酸）、
磷酸基 –PO4²−（ATP、DNA、磷脂）、酯基 –COO–（三酸甘油酯、
磷脂），另加醯胺鍵 –CONH–（肽鍵）與甲基 –CH3。
葡萄糖與果糖同為 C6H12O6，卻因羰基位置不同
（葡萄糖為醛糖、果糖為酮糖）而代謝途徑迥異，
證明「分子式相同不等於功能相同」，結構與基團位置才是關鍵。

Six groups that must be recognised: the hydroxyl group –OH (alcohols and sugars), the carboxyl group –COOH (fatty acids and amino acids), the amino group –NH2 (proteins and bases), the sulfhydryl group –SH (cysteine), the phosphate group –PO4²− (ATP, DNA and phospholipids) and the ester group –COO– (triglycerides and phospholipids), plus the amide bond –CONH– (the peptide bond) and the methyl group –CH3. Glucose and fructose are both C6H12O6, yet because the position of the carbonyl group differs (glucose is an aldose and fructose a ketose) their metabolic pathways are entirely different, proving that 'the same molecular formula does not mean the same function' and that structure and the positions of groups are what matter.

自由能把反應方向量化：

Free energy quantifies the direction of a reaction:

$$\Delta G = \Delta H - T\Delta S, \quad \Delta G = \Delta G^{\circ\prime} + RT\ln Q$$

其中 ΔH 為焓變、T 為絕對溫度（K）、ΔS 為熵變，
Q 為反應商。數值例：ATP 水解 ΔG°′ = −30.5 kJ/mol；
細胞內 [ATP] 約 5 mmol/L、[ADP] 約 0.5 mmol/L、
[Pi] 約 5 mmol/L，Q = (0.0005 × 0.005)/0.005 = 5 × 10⁻⁴，
RT ln Q（310 K）約 −19.6 kJ/mol，故實際 ΔG 約 −50 kJ/mol。
這解釋為何教科書值低估 ATP 的做功能力：細胞靠維持
遠離平衡的濃度比「儲能」，能量儲存在系統狀態而非某條「高能鍵」。

Here ΔH is the enthalpy change, T is the absolute temperature (K), ΔS is the entropy change, and Q is the reaction quotient. Numerical example: for ATP hydrolysis ΔG°′ = −30.5 kJ/mol; inside the cell [ATP] is about 5 mmol/L, [ADP] about 0.5 mmol/L and [Pi] about 5 mmol/L, so Q = (0.0005 × 0.005)/0.005 = 5 × 10⁻⁴, RT ln Q (at 310 K) is about −19.6 kJ/mol, and the actual ΔG is therefore about −50 kJ/mol. This explains why the textbook value underestimates the capacity of ATP to do work: the cell 'stores energy' by maintaining concentration ratios far from equilibrium, and the energy is stored in the state of the system rather than in any single 'high-energy bond'.

藥物設計例：阿斯匹靈羧基 pKa 約 3.5，在胃液 pH 1.5 多為
非離子 HA、易穿膜吸收；在血漿 pH 7.4 多為 A−、易溶於水
並與血漿蛋白結合。同一基團在不同區室扮演不同角色，
這正是詳解 7 的 pH 分配假說核心，也是前藥設計
（例如把羧基酯化以提高穿膜、入血後水解還原）的依據。

Drug-design example: the carboxyl group of aspirin has a pKa of about 3.5, so in gastric fluid at pH 1.5 it is mostly the non-ionised HA and readily crosses membranes to be absorbed; in plasma at pH 7.4 it is mostly A−, dissolves readily in water and binds to plasma proteins. The same group plays different roles in different compartments, and this is exactly the core of the pH-partition hypothesis in Solution 7, as well as the basis of prodrug design (for example esterifying a carboxyl group to improve membrane crossing, then hydrolysing it back after it enters the blood).

## 詳解 1 碳與矽之別

碳的優勢是組合性的：四價、可形成單/雙/三鍵、C–C 鍵能
348 kJ/mol 與 C–O、C–N、C–H 鍵能相近，骨架在水與氧
存在下仍穩定；C–C 鏈可長、可支化、可成環，產生近乎無限
的結構多樣性。矽同為四價，但 Si–Si 鍵能僅約 226 kJ/mol，
Si–O 鍵卻約 466 kJ/mol 極強，矽化合物傾向生成惰性的
二氧化矽網絡（砂、石英），難以維持多樣的可溶有機分子；
矽原子較大，p 軌道重疊差，難以形成穩定的 C=C 式雙鍵；
且 SiO2 是固體，無法像 CO2 氣體般在生物圈循環。
結論：不是矽「不能成鍵」，而是其鍵能格局把化學推向岩石
而非可演化的分子多樣性。

The advantages of carbon are combinatorial: it is tetravalent, can form single, double and triple bonds, and the C–C bond energy of 348 kJ/mol is similar to the C–O, C–N and C–H bond energies, so the skeleton remains stable in the presence of water and oxygen; C–C chains can be long, branched and ring-forming, producing almost unlimited structural diversity. Silicon is likewise tetravalent, but the Si–Si bond energy is only about 226 kJ/mol while the Si–O bond, at about 466 kJ/mol, is extremely strong, so silicon compounds tend to form an inert silicon dioxide network (sand and quartz) and can hardly maintain diverse soluble organic molecules; the silicon atom is larger, p-orbital overlap is poor, and stable C=C-type double bonds are hard to form; and SiO2 is a solid that cannot cycle through the biosphere as the gas CO2 does. Conclusion: it is not that silicon 'cannot form bonds', but that its pattern of bond energies pushes its chemistry towards rock rather than towards evolvable molecular diversity.

## 詳解 2 氫鍵網絡受擾動的後果

高鹽會屏蔽靜電並改變水活度，蛋白質可能鹽析沉澱；
尿素（6–8 mol/L 常用於變性）與蛋白骨架競爭氫鍵並
改善非極性基團溶解，令蛋白展開；高溫增加熱運動，
氫鍵與疏水作用的平衡被打破，酶先失去三級結構與活性，
繼而聚集。細胞層面：膜流動性、離子通道門控、DNA 解旋
溫度、分子擁擠效應全部改變，反應速率與專一性同時受損。
極端例子是嗜熱菌靠增加離子對、縮短表面環圈與特殊脂質
在 80 °C 以上維持蛋白穩定——演化是圍繞水化學做工程。

High salt shields electrostatic interactions and changes water activity, and proteins may salt out and precipitate; urea (6–8 mol/L is commonly used for denaturation) competes with the protein backbone for hydrogen bonds and improves the solubility of non-polar groups, causing the protein to unfold; high temperature increases thermal motion, the balance between hydrogen bonding and the hydrophobic effect is broken, and an enzyme first loses its tertiary structure and activity and then aggregates. At the cellular level, membrane fluidity, ion-channel gating, the DNA unwinding temperature and molecular crowding effects all change, and reaction rates and specificity are impaired at the same time. An extreme example is that thermophilic bacteria maintain protein stability above 80 °C by increasing ion pairs, shortening surface loops and using special lipids — evolution is engineering built around the chemistry of water.

## 詳解 3 血液緩衝、呼吸與腎臟

碳酸系統 pKa 6.1 距血漿 pH 7.4 有 1.3 個單位，
在封閉試管中緩衝容量並非最佳；但它是開放系統：
肺在數分鐘內調節 PaCO2（分母），腎在數小時至數天內
調節 HCO3− 再生與 H+ 排泄（分子），比值可被主動重置。
呼吸代償快而有限，腎代償慢而徹底。腎功能衰竭時，
固定酸（硫酸、磷酸）排不出、HCO3− 再生不足，
出現高陰離子間隙代謝性酸中毒，呼吸加深（Kussmaul 呼吸）
只能部分代償，最終需透析或鹼劑治療。血紅蛋白與血漿蛋白
提供即時緩衝，磷酸鹽在尿液中充當可滴定酸載體。

The carbonic acid system has a pKa of 6.1, which is 1.3 units away from plasma pH 7.4, so in a closed test tube its buffer capacity is not optimal; but it is an open system: the lungs regulate PaCO2 (the denominator) within minutes, and the kidneys regulate HCO3− regeneration and H+ excretion (the numerator) over hours to days, so the ratio can be actively reset. Respiratory compensation is fast but limited, while renal compensation is slow but thorough. In kidney failure, fixed acids (sulfuric and phosphoric acid) cannot be excreted and HCO3− regeneration is insufficient, producing a high-anion-gap metabolic acidosis, and deepened breathing (Kussmaul breathing) can only partly compensate, so dialysis or alkali therapy is ultimately required. Haemoglobin and plasma proteins provide immediate buffering, and phosphate serves in the urine as a carrier of titratable acid.

## 詳解 4 蛋白與 DNA 的熱穩定性差異

蛋白質三級結構靠大量弱作用維持：疏水核心、氫鍵、鹽橋、
范德華作用，每條肽鏈的穩定自由能通常只有 20–60 kJ/mol，
相當於少數氫鍵，40–60 °C 的熱運動足以令多數中溫生物
蛋白展開並聚集（煮熟的蛋白變白即凝固）。DNA 雙股間
除氫鍵外還有鹼基堆疊作用（疏水與范德華），且長分子
協同熔解，熔解溫度 Tm 隨 GC 含量上升（G–C 三條氫鍵、
堆疊更強），典型 80–95 °C；PCR 正是利用 94–98 °C
變性、再降溫退火的循環。注意例外：嗜熱菌蛋白與
某些膠原蛋白穩定性高得多，DNA 的 Tm 也受鹽濃度強烈影響。

The tertiary structure of a protein is maintained by large numbers of weak interactions — a hydrophobic core, hydrogen bonds, salt bridges and van der Waals interactions — and the stabilising free energy of each polypeptide chain is usually only 20–60 kJ/mol, equivalent to a few hydrogen bonds, so thermal motion at 40–60 °C is enough to unfold and aggregate most proteins of mesophilic organisms (cooked egg white turning white is exactly this coagulation). Between the two strands of DNA, besides hydrogen bonds there is also base stacking (hydrophobic and van der Waals interactions), and a long molecule melts cooperatively, with the melting temperature Tm rising with GC content (G–C has three hydrogen bonds and stronger stacking), typically 80–95 °C; PCR precisely exploits the cycle of denaturing at 94–98 °C and then cooling to anneal. Note the exceptions: proteins of thermophilic bacteria and some collagens are far more stable, and the Tm of DNA is also strongly affected by salt concentration.

## 詳解 5 pH 7.4 到 7.2 的計算

[H+] = 10^−pH。pH 7.4 時 [H+] = 10^−7.4 ≈ 3.98 × 10⁻⁸ mol/L，
即約 40 nmol/L；pH 7.2 時為 10^−7.2 ≈ 6.31 × 10⁻⁸ mol/L，
即約 63 nmol/L。增幅 = (63 − 40)/40 × 100% ≈ 58%，
亦可由 10^(7.4−7.2) = 10^0.2 ≈ 1.58 直接得出。
看似只差 0.2，氫離子濃度卻增近六成；酶活性位點與離子通道
的質子化比例隨之改變，心肌收縮力下降、血管對兒茶酚胺
反應減弱、血鉀向胞外移動，故 pH 7.2 已屬需緊急處理的酸血症。
對數尺度的教訓：pH 差 1 = 濃度差 10 倍，永遠不要線性解讀。

[H+] = 10^−pH. At pH 7.4, [H+] = 10^−7.4 ≈ 3.98 × 10⁻⁸ mol/L, that is about 40 nmol/L; at pH 7.2 it is 10^−7.2 ≈ 6.31 × 10⁻⁸ mol/L, that is about 63 nmol/L. The increase is (63 − 40)/40 × 100% ≈ 58%, which can also be obtained directly from 10^(7.4−7.2) = 10^0.2 ≈ 1.58. It looks like a difference of only 0.2, yet the hydrogen-ion concentration has risen by nearly sixty percent; the protonation proportions of enzyme active sites and ion channels change accordingly, myocardial contractility falls, the response of blood vessels to catecholamines weakens, and potassium moves out of cells, so pH 7.2 is already an acidaemia requiring emergency treatment. The lesson of the logarithmic scale: a pH difference of 1 is a tenfold difference in concentration, and it must never be read linearly.

## 詳解 6 葡萄糖與鈉離子的跨膜轉運

脂質雙層核心是非極性烴鏈區，極性與帶電溶質進入核心
需付出高額脫水與介電代價。Na+ 半徑小、電荷密度高，
水合能約 −405 kJ/mol，裸離子穿膜的能障極高，
必須經離子通道或轉運體，且多由 Na+/K+-ATPase
以每水解 1 ATP 泵出 3 Na+、泵入 2 K+ 維持梯度。
葡萄糖雖不帶電，但有 5 個羥基、強親水，同樣不能自由
穿膜（通透係數約 10⁻⁷ cm/s 量級），需 GLUT 家族
易化擴散（順濃度梯度）或腸道/腎小管的 SGLT
Na+ 耦合主動轉運。修正常見誤解：葡萄糖不是「快速自由穿膜」，
胰島素正是靠把 GLUT4 轉運體移至肌肉與脂肪細胞膜來加速攝取。

The core of the lipid bilayer is a non-polar hydrocarbon-chain region, and for polar and charged solutes to enter the core they must pay a high dehydration and dielectric cost. Na+ has a small radius and a high charge density, with a hydration energy of about −405 kJ/mol, so the energy barrier for a bare ion to cross the membrane is extremely high; it must pass through ion channels or transporters, and the gradient is mostly maintained by the Na+/K+-ATPase, which for each ATP hydrolysed pumps out 3 Na+ and pumps in 2 K+. Glucose is uncharged, but it has 5 hydroxyl groups and is strongly hydrophilic, so it likewise cannot cross the membrane freely (its permeability coefficient is of the order of 10⁻⁷ cm/s) and requires facilitated diffusion through the GLUT family (down the concentration gradient) or Na+-coupled active transport through SGLT in the intestine and renal tubules. Correcting a common misconception: glucose does not 'cross the membrane freely and quickly'; insulin accelerates its uptake precisely by moving GLUT4 transporters to the membranes of muscle and fat cells.

## 詳解 7 用 pKa 優化口服吸收

原則是 pH 分配假說：非離子型較易穿過脂質膜，
離子型較易溶於水，設計要在溶解與穿膜之間取平衡。
弱酸（pKa 約 3–5）在胃液多為 HA、易吸收，
入血（pH 7.4）離子化被「困住」；弱鹼（共軛酸 pKa 約 8–10）
在胃中離子化溶解、到小腸 pH 6–7.5 非離子比例上升才吸收，
小腸表面積巨大，故多數藥物主要在小腸吸收。
定量工具：弱酸離子化比例 = 1/(1 + 10^(pKa−pH))；
pKa 4.5 的酸在 pH 7.4 離子化約 99.87%，在 pH 1.5 僅約 0.1%。
工程手段包括鹽型選擇、粒徑減小、前藥酯化、
以及 Lipinski 1997 規則所提醒的供體/受體數目控制。

The principle is the pH-partition hypothesis: the non-ionised form crosses lipid membranes more readily, while the ionised form dissolves in water more readily, and design must strike a balance between dissolution and membrane crossing. A weak acid (pKa about 3–5) is mostly HA in gastric fluid and is readily absorbed, and on entering the blood (pH 7.4) it becomes ionised and is 'trapped'; a weak base (conjugate-acid pKa about 8–10) is ionised and dissolves in the stomach, and is absorbed only when the non-ionised proportion rises in the small intestine at pH 6–7.5, and since the surface area of the small intestine is enormous, most drugs are absorbed mainly in the small intestine. Quantitative tool: the ionised proportion of a weak acid = 1/(1 + 10^(pKa−pH)); an acid with pKa 4.5 is about 99.87% ionised at pH 7.4 and only about 0.1% ionised at pH 1.5. Engineering approaches include salt-form selection, particle-size reduction, prodrug esterification, and controlling the numbers of donors and acceptors as reminded by the rules of Lipinski (1997).

## 詳解 8 脂肪溶解性與藥物遞送

脂肪酸烴鏈非極性，與非極性溶劑間的范德華作用足以
補償溶劑重組代價；放入水中則迫使水形成有序籠、
熵大幅下降，ΔG 不利，故脂肪聚集成油滴以最小化
與水的接觸面積。藥物遞送直接利用這一點：疏水藥物
（如紫杉醇）可載入脂質體雙層、微胞核心或白蛋白奈米粒；
親水藥物載入脂質體水相核心；兩親性聚合物自組裝成
聚合物微胞，核心載藥、親水外殼（常為 PEG）延長循環時間。
設計參數包括臨界微胞濃度、粒徑（約 50–200 nm 較易
避開腎清除並進入腫瘤組織）、以及釋放速率與載體降解匹配。

The hydrocarbon chains of fatty acids are non-polar, and the van der Waals interactions between them and a non-polar solvent are enough to compensate for the cost of reorganising the solvent; placed in water, however, they force the water to form ordered cages, entropy falls sharply and ΔG is unfavourable, so fat aggregates into oil droplets to minimise its area of contact with water. Drug delivery uses this directly: a hydrophobic drug (such as paclitaxel) can be loaded into the bilayer of a liposome, the core of a micelle or an albumin nanoparticle; a hydrophilic drug is loaded into the aqueous core of a liposome; and an amphipathic polymer self-assembles into a polymeric micelle whose core carries the drug while its hydrophilic shell (often PEG) prolongs the circulation time. Design parameters include the critical micelle concentration, the particle size (about 50–200 nm more readily avoids renal clearance and enters tumour tissue), and matching the release rate to the degradation of the carrier.

## 詳解 9 質子梯度與 ATP 合成

Mitchell 1961 的化學滲透學說指出：電子傳遞鏈把氧化
釋放的能量轉存為跨膜質子電化學梯度（膜電位加 pH 差），
ATP 合酶再讓質子順梯度回流，驅動其旋轉催化 ADP + Pi
合成 ATP。不能「直接」用氧化能量的原因有三：
一是能量面額不匹配，NADH 氧化釋放約 220 kJ/mol，
遠超單個 ATP 所需約 50 kJ/mol，直接耦合會大量浪費；
二是梯度是通用貨幣，同一梯度可供 ATP 合成、主動轉運
與產熱共用；三是空間分隔令調控成為可能。
定量上質子驅動力約 200 mV，每質子約 19 kJ/mol，
約 3–4 個質子合成 1 ATP，與實測 P/O 比大致吻合。

The chemiosmotic theory of Mitchell (1961) points out that the electron transport chain stores the energy released by oxidation as a transmembrane proton electrochemical gradient (membrane potential plus pH difference), and ATP synthase then lets protons flow back down the gradient, driving its rotation to catalyse the synthesis of ATP from ADP + Pi. There are three reasons why the energy of oxidation cannot be used 'directly': first, the denominations of energy do not match, since oxidation of NADH releases about 220 kJ/mol, far more than the about 50 kJ/mol needed for a single ATP, so direct coupling would waste a great deal; second, the gradient is a universal currency, and the same gradient can be shared by ATP synthesis, active transport and heat production; and third, spatial separation makes regulation possible. Quantitatively, the proton motive force is about 200 mV, about 19 kJ/mol per proton, and about 3–4 protons synthesise 1 ATP, in broad agreement with the measured P/O ratio.

## 詳解 10 氫鍵消失的思想實驗

蛋白質：α 螺旋與 β 摺疊靠骨架氫鍵維持，氫鍵消失後
二級結構崩解，疏水核心雖仍聚集，卻無法形成精確活性位點，
酶與抗體功能喪失。DNA：鹼基配對消失，雙螺旋解開成
兩條單股，遺傳資訊無法可靠複製與轉錄；鹼基堆疊仍在，
但專一性全失。細胞膜：磷脂頭部與水及彼此的氫鍵消失，
但疏水效應本身也會因水網絡崩解而消失，雙層失去
形成驅動力，膜溶解、細胞內容物外洩。水本身沸點會
降至遠低於 0 °C（同族 H2S 沸點約 −60 °C），
地球表面液態水不復存在。結論：氫鍵的弱與可逆，
正是生命能在體溫下同時保持結構與動態的關鍵。

Proteins: α helices and β sheets are maintained by backbone hydrogen bonds, so if hydrogen bonds disappeared the secondary structure would collapse, and although the hydrophobic core would still aggregate, no precise active site could form and the functions of enzymes and antibodies would be lost. DNA: base pairing would disappear and the double helix would unwind into two single strands, so genetic information could not be reliably replicated or transcribed; base stacking would remain, but all specificity would be lost. The cell membrane: the hydrogen bonds of phospholipid heads with water and with one another would disappear, but the hydrophobic effect itself would also disappear as the water network collapsed, so the bilayer would lose its driving force for formation, the membrane would dissolve and the cell contents would leak out. The boiling point of water itself would fall to far below 0 °C (H2S in the same group boils at about −60 °C), and liquid water would no longer exist on the Earth's surface. Conclusion: it is the weakness and reversibility of the hydrogen bond that allow life to maintain both structure and dynamics at body temperature.

## 本週總結與考試重點 Summary

- 六大生命元素 C、H、O、N、P、S；價電子決定成鍵數目。

  The six major elements of life are C, H, O, N, P and S; valence electrons determine the number of bonds formed.

- Δχ 判斷鍵極性；分子極性是鍵偶極的向量和，勿混淆兩者。

  Δχ judges bond polarity; molecular polarity is the vector sum of the bond dipoles, and the two must not be confused.

- 強鍵管結構、弱作用管識別；氫鍵約 20 kJ/mol 是黃金中間值。

  Strong bonds govern structure and weak interactions govern recognition; the hydrogen bond, at about 20 kJ/mol, is the golden intermediate value.

- Henderson–Hasselbalch 必須能正算、反算與臨床判讀三者並行。

  The Henderson–Hasselbalch equation must be usable for forward calculation, reverse calculation and clinical interpretation in parallel.

- 水的異常性質、滲透壓與疏水效應是膜、折疊、輸液的共同底層。

  The anomalous properties of water, osmotic pressure and the hydrophobic effect are the common foundation of membranes, folding and infusion fluids.

- 功能基團加 pKa 決定電荷、溶解度、穿膜與靶點結合。

  Functional groups together with pKa determine charge, solubility, membrane crossing and target binding.

- ΔG 判斷自發性；ATP 的能量在濃度比，不在單條鍵。

  ΔG judges spontaneity; the energy of ATP lies in the concentration ratio, not in a single bond.

常見陷阱：把 pH 差當線性差；以為葡萄糖自由穿膜；
以為疏水基團彼此相吸；把 Δχ = 1.7 當硬界線；
用水中 pKa 直接推斷蛋白質內部的質子化狀態；
混淆滲透濃度（mOsm/L）與滲透壓（mmHg 或 atm）。

Common traps: treating a pH difference as a linear difference; thinking that glucose crosses the membrane freely; thinking that hydrophobic groups attract one another; treating Δχ = 1.7 as a hard boundary; using the pKa in water to directly infer the protonation state inside a protein; and confusing osmolarity (mOsm/L) with osmotic pressure (mmHg or atm).

下週預習：胺基酸分類與兩性離子、蛋白質四級結構、
Michaelis–Menten 酶動力學——本週的功能基團與 pKa
將直接成為理解酶活性位點的工具。

Preview of next week: amino-acid classification and zwitterions, the quaternary structure of proteins, and Michaelis–Menten enzyme kinetics — this week's functional groups and pKa will directly become tools for understanding enzyme active sites.

```mermaid
flowchart LR
  A[Atoms] --> B[Bonds]
  B --> C[Water and pH]
  C --> D[Functional groups]
  D --> E[Proteins next week]
  E --> F[Enzyme kinetics]
```
