# Week 1: BME Introduction + Chemistry Foundations — Quiz
## 生物醫學工程概論與化學基礎 — 第一週測驗（BMED1207）

本文件是第一週的測驗與詳解（quiz with full answers），不是只背定義的筆記。
使用方法：先遮住「詳解」部分，限時作答「10 個深度問題」與快速選擇題，
再對照詳解檢查推理鏈。生物醫學工程（biomedical engineering, BME）的化學基礎
只有一條主線：分子間作用力決定溶解、摺疊、膜結構與藥物吸收；
酸鹼平衡決定血液、透析液與體外循環能否維持生命。答題時必須寫出數字、
單位與機制，只寫名詞不算理解。

This bilingual document is the Week 1 quiz with full answers, not notes for merely memorising definitions. How to use it: first cover the "Detailed Solutions" section, answer the "10 in-depth questions" and the quick multiple-choice questions under timed conditions, and then compare your work with the detailed solutions to check your chain of reasoning. The chemistry foundations of biomedical engineering (BME) have a single main thread: intermolecular forces determine dissolution, folding, membrane structure, and drug absorption; acid–base balance determines whether blood, dialysate, and extracorporeal circulation can sustain life. When answering, you must write out numbers, units, and mechanisms; writing only terms does not count as understanding.

學習目標（learning outcomes）：完成本測驗後，你應能（1）用
Henderson–Hasselbalch 方程計算血液 pH；（2）用電負度預測鍵極性；
（3）解釋水、氫鍵與疏水效應如何組裝蛋白質與脂質雙層；
（4）用 Lipinski 規則初篩口服藥物；（5）判斷酸鹼失衡的代償是否合理。

Learning outcomes: after completing this quiz, you should be able to (1) use the Henderson–Hasselbalch equation to calculate blood pH; (2) use electronegativity to predict bond polarity; (3) explain how water, hydrogen bonds, and the hydrophobic effect assemble proteins and lipid bilayers; (4) use Lipinski's rules to make a preliminary screen of oral drugs; and (5) judge whether compensation for an acid–base imbalance is reasonable.

### 中英對照術語表 Terminology

| English | 中文 | 一句話定義 |
|---|---|---|
| electronegativity | 電負度 | 原子吸引共用電子對的能力 |
| hydrogen bond | 氫鍵 | 供體 H 與受體孤對電子的定向弱作用 |
| hydrophobic effect | 疏水效應 | 非極性基團在水中聚集以釋放有序水 |
| buffer capacity | 緩衝容量 | 使 pH 改變 1 單位所需的酸或鹼量 |
| acid dissociation constant | 酸解離常數 | Ka 越大，酸越強，pKa 越小 |
| amphipathic | 兩親性 | 同一分子兼具親水與疏水部分 |
| denaturation | 變性 | 蛋白質失去三維結構與功能 |
| bioavailability | 生體可用率 | 藥物到達全身循環的比例與速率 |
| anion gap | 陰離子間隙 | 未測量陰離子的臨床估計 |
| vitrification | 玻璃化 | 無結晶地固化，避免冰晶損傷 |

```mermaid
mindmap
  root((Week 1 Chemistry))
    Bonds
      Electronegativity
      Hydrogen bonds
    Water
      Hydrophobic effect
      Dielectric constant
    Acid base
      Bicarbonate buffer
      Compensation
    Macromolecules
      Protein folding
      DNA stability
    Drugs
      Lipinski rules
      Nanocarriers
```

## 5 個核心心智模型

### 模型 1：Henderson–Hasselbalch 緩衝框架（Henderson 1908；Hasselbalch 1916）

機制：弱酸 HA 與共軛鹼 A⁻ 的比例以對數形式決定 pH，比例每變 10 倍，
pH 變 1 單位。血液碳酸氫鹽系統表觀 pKa 為 6.10（37 °C），
正常 [HCO₃⁻] = 24 mmol/L，溶解 CO₂ = 0.0301 × 40 = 1.20 mmol/L，
比例 20:1，pH = 7.40。BME 應用：人工腎（Kolff 1943）、
心肺機（Gibbon 1953）與 ECMO（Bartlett 1977）都必須把此比例
維持在約 ±10% 內，否則酶活性與心肌收縮迅速受損。

Mechanism of this mental model: the ratio of the weak acid HA to its conjugate base A⁻ determines pH logarithmically; every 10-fold change in the ratio changes pH by 1 unit. The apparent pKa of the blood bicarbonate system is 6.10 (37 °C); normally [HCO₃⁻] = 24 mmol/L and dissolved CO₂ = 0.0301 × 40 = 1.20 mmol/L, a ratio of 20:1, giving pH = 7.40. BME applications: the artificial kidney (Kolff 1943), the heart–lung machine (Gibbon 1953), and ECMO (Bartlett 1977) must all maintain this ratio within about ±10%, otherwise enzyme activity and myocardial contraction are rapidly impaired.

$$ \mathrm{pH}=\mathrm{p}K_a+\log_{10}\frac{[\mathrm{A}^-]}{[\mathrm{HA}]} $$

變量：pH 為氫離子活度的負對數，pKa 為酸解離常數的負對數，
[A⁻] 與 [HA] 為共軛鹼與弱酸濃度。數值例見上：6.10 + log₁₀(20)
= 6.10 + 1.301 = 7.401，與臨床正常值 7.40 一致。

Variables: pH is the negative logarithm of hydrogen-ion activity, pKa is the negative logarithm of the acid dissociation constant, and [A⁻] and [HA] are the concentrations of the conjugate base and the weak acid. Numerical example, as above: 6.10 + log₁₀(20) = 6.10 + 1.301 = 7.401, consistent with the normal clinical value of 7.40.

### 模型 2：電負度驅動的極性光譜（Pauling 1932）

機制：Pauling 1932 建立電負度 χ 尺度，兩原子 Δχ 預測鍵性：
Δχ < 0.5 近乎非極性共價，0.5–1.7 為極性共價，> 1.7 偏離子性。
C–C 的 Δχ = 0.00，C–O 為 0.89，O–H 為 1.24，Na–Cl 為 2.23。
BME 應用：表面極性決定蛋白吸附與細胞貼附（Ratner 2004）；
藥物 log P 決定跨膜分配（Lipinski 1997）。同一尺度同時解釋
水的氫鍵、疏水效應（Tanford 1973）與微胞形成。

Mechanism of this mental model: Pauling 1932 established the electronegativity χ scale, and the Δχ between two atoms predicts bond character: Δχ < 0.5 is nearly nonpolar covalent, 0.5–1.7 is polar covalent, and > 1.7 is more ionic in character. The Δχ of C–C is 0.00, of C–O is 0.89, of O–H is 1.24, and of Na–Cl is 2.23. BME applications: surface polarity determines protein adsorption and cell attachment (Ratner 2004); a drug's log P determines its partitioning across membranes (Lipinski 1997). The same scale simultaneously explains the hydrogen bonds of water, the hydrophobic effect (Tanford 1973), and micelle formation.

### 模型 3：蛋白質結構階層與熱力學摺疊（Anfinsen 1972）

機制：一級結構是肽鍵序列（約 350 kJ/mol），二級結構靠氫鍵
（每鍵約 5–20 kJ/mol）形成 α 螺旋與 β 摺片（Pauling 1951），
三級結構靠疏水核心、二硫鍵與離子作用，四級結構是次單元組裝，
如血紅素四聚體（Perutz 1962）。Anfinsen 1972 證明核糖核酸酶
變性後可自發重摺疊，原生態接近自由能最低點。BME 應用：
重組蛋白藥物、酶感測器與抗體工程都以此為邊界條件。

Mechanism: primary structure is the peptide-bond sequence (about 350 kJ/mol); secondary structure relies on hydrogen bonds (about 5–20 kJ/mol per bond) to form α helices and β sheets (Pauling 1951); tertiary structure relies on the hydrophobic core, disulfide bonds, and ionic interactions; and quaternary structure is the assembly of subunits, such as the haemoglobin tetramer (Perutz 1962). Anfinsen 1972 proved that ribonuclease can refold spontaneously after denaturation, with the native state lying close to the free-energy minimum. BME applications: recombinant protein drugs, enzyme sensors, and antibody engineering all take this as a boundary condition.

$$ \Delta G_{\mathrm{fold}}=\Delta H-T\Delta S $$

變量：ΔG 為摺疊自由能變化，ΔH 為焓變，T 為絕對溫度，
ΔS 為熵變。數值例：某小蛋白 ΔH = −120 kJ/mol，
TΔS = −90 kJ/mol（摺疊使鏈熵減少），則 ΔG = −30 kJ/mol，
摺疊自發；加熱使 TΔS 項更負，ΔG 趨近零即變性。

Variables: ΔG is the change in folding free energy, ΔH is the enthalpy change, T is the absolute temperature, and ΔS is the entropy change. Numerical example: for a small protein with ΔH = −120 kJ/mol and TΔS = −90 kJ/mol (folding reduces the entropy of the chain), ΔG = −30 kJ/mol, so folding is spontaneous; heating makes the TΔS term more negative, and as ΔG approaches zero, denaturation occurs.

### 模型 4：水作為通用生物溶劑（Eisenberg 1969；Kauzmann 1959）

機制：水的高介電常數 ε ≈ 78.5（25 °C）把離子間庫侖力削弱
至真空中的 1/78.5；比熱 4.18 J·g⁻¹·K⁻¹ 緩衝體溫；
汽化焓約 44 kJ/mol（25 °C 約 44，100 °C 約 40.7）支持蒸發散熱；
冰密度 0.917 g/cm³ 小於水，冰浮於水面。BME 應用：組織工程
支架的親疏水平衡（Langer 1993）、MRI 中水質子弛豫
（Bloch 1946；Lauterbur 1973）、冷凍保存避免冰晶（Mazur 1984）。

Mechanism: water's high dielectric constant, ε ≈ 78.5 (25 °C), weakens the Coulomb force between ions to 1/78.5 of its value in vacuum; its specific heat of 4.18 J·g⁻¹·K⁻¹ buffers body temperature; its enthalpy of vaporisation of about 44 kJ/mol (about 44 at 25 °C and about 40.7 at 100 °C) supports evaporative heat loss; and ice, with a density of 0.917 g/cm³, is less dense than water, so ice floats on water. BME applications: the hydrophilic–hydrophobic balance of tissue-engineering scaffolds (Langer 1993), the relaxation of water protons in MRI (Bloch 1946; Lauterbur 1973), and the avoidance of ice crystals in cryopreservation (Mazur 1984).

$$ F=\frac{1}{4\pi\varepsilon_0\varepsilon_r}\frac{q_1q_2}{r^2} $$

變量：F 為庫侖力，q₁、q₂ 為電荷，r 為距離，εr 為相對介電常數。
數值例：同一對 Na⁺–Cl⁻ 在水中受力約為真空的 1/78.5，
故 NaCl 晶格能 787 kJ/mol 在水中有效離子作用只剩約 10 kJ/mol 量級，
鹽因此可溶，蛋白質鹽橋也因此脆弱且可逆。

Variables: F is the Coulomb force, q₁ and q₂ are the charges, r is the distance, and εr is the relative dielectric constant. Numerical example: the force between the same Na⁺–Cl⁻ pair in water is about 1/78.5 of that in vacuum, so the NaCl lattice energy of 787 kJ/mol leaves an effective ionic interaction in water of only about 10 kJ/mol in magnitude; salt is therefore soluble, and protein salt bridges are likewise weak and reversible.

### 模型 5：Lipinski 五規則與生體可用率（Lipinski 1997）

機制：Lipinski 1997 分析逾 2,000 個進入臨床試驗的化合物，
發現口服吸收佳者多滿足分子量 ≤ 500 Da、log P ≤ 5、
氫鍵供體 ≤ 5、氫鍵受體 ≤ 10；違反兩項以上吸收風險大增。
Veber 2002 補充可旋轉鍵 ≤ 10、極性表面積 ≤ 140 Å²。
BME 應用：藥物初篩、奈米載體設計；分子量 800 Da 且 log P = 6
的化合物同時違反兩項，單靠被動擴散難以口服吸收。

Mechanism: Lipinski 1997 analysed more than 2,000 compounds that had entered clinical trials and found that those with good oral absorption mostly satisfied molecular weight ≤ 500 Da, log P ≤ 5, hydrogen-bond donors ≤ 5, and hydrogen-bond acceptors ≤ 10; violating two or more of these greatly increases the risk of poor absorption. Veber 2002 added rotatable bonds ≤ 10 and polar surface area ≤ 140 Å². BME applications: preliminary drug screening and nanocarrier design; a compound with a molecular weight of 800 Da and log P = 6 violates two criteria at once and can hardly be absorbed orally by passive diffusion alone.

```mermaid
flowchart TD
  A[Drug candidate] --> B{MW at most 500}
  B -->|Yes| C{logP at most 5}
  B -->|No| D[High risk]
  C -->|Yes| E{Donors at most 5}
  C -->|No| D
  E -->|Yes| F[Likely absorbed]
  E -->|No| D
```

## 3 個根本分歧

### 分歧 1：Henderson–Hasselbalch 對 Stewart 強離子模型

甲方（臨床傳統，Boron 2017 教科書路線）：pH 與 [HCO₃⁻] 可直接
測量與滴定，方程簡單，床邊決策快。乙方（Stewart 1983；
Kellum 2005）：pH 是因變量，由強離子差 SID、弱酸總量與 PCO₂
共同決定；0.9% 食鹽水引起的高氯性酸中毒，用甲方難以解釋，
因為 [Cl⁻] 改變而 [HCO₃⁻] 未先改變。反方最強論點
（Kurtz 2014）：Stewart 只是同一組平衡的代數重排，臨床收益
未證明足以抵銷複雜度。含義：一般判讀用甲方，複雜重症與
輸液選擇需理解乙方，透析液與灌注液配方設計尤其如此。

In this fundamental disagreement, Side A (the clinical tradition, the Boron 2017 textbook approach): pH and [HCO₃⁻] can be measured and titrated directly, the equation is simple, and bedside decisions are fast. Side B (Stewart 1983; Kellum 2005): pH is a dependent variable, determined jointly by the strong ion difference SID, the total amount of weak acids, and PCO₂; the hyperchloraemic acidosis caused by 0.9% saline is hard to explain with Side A, because [Cl⁻] changes while [HCO₃⁻] has not changed first. The strongest counter-argument (Kurtz 2014): the Stewart approach is merely an algebraic rearrangement of the same set of equilibria, and its clinical benefit has not been shown to outweigh its complexity. Implication: use Side A for general interpretation, but complex critical care and fluid selection require an understanding of Side B, especially in designing dialysate and perfusion-fluid formulations.

### 分歧 2：體外循環的 pH-stat 對 α-stat 策略

甲方 pH-stat（Swan 1985）：在實際低溫下維持 pH 7.40，
向冷卻血液加 CO₂，主張腦血流增加使冷卻均勻，常用於小兒
深低溫停循環。乙方 α-stat（Rahn 1971；Reeves 1972）：
不加 CO₂，讓 pH 隨降溫自然上升，保存蛋白質組氨酸殘基的
離子化分率 α，與變溫動物生理一致，成人心臟手術多用此法。
18 °C 時水的中性 pH 約 7.94，兩策略 pH 相差約 0.5 單位。
含義：至今無決定性試驗，選擇依年齡、手術類型與中心經驗；
工程師設計氧合器氣體控制時必須先確認臨床策略，否則
CO₂ 吹掃量設定會系統性錯誤。

In this fundamental disagreement, Side A, pH-stat (Swan 1985): maintain pH 7.40 at the actual low temperature by adding CO₂ to the cooled blood, arguing that increased cerebral blood flow makes cooling uniform; it is commonly used in paediatric deep hypothermic circulatory arrest. Side B, α-stat (Rahn 1971; Reeves 1972): do not add CO₂, and let pH rise naturally as temperature falls, preserving the ionised fraction α of protein histidine residues, consistent with the physiology of ectotherms; adult cardiac surgery mostly uses this method. At 18 °C the neutral pH of water is about 7.94, and the pH values of the two strategies differ by about 0.5 units. Implication: there is still no decisive trial, and the choice depends on age, type of surgery, and centre experience; when engineers design the gas control of an oxygenator, they must first confirm the clinical strategy, otherwise the CO₂ sweep setting will be systematically wrong.

### 分歧 3：疏水效應是熵驅動還是焓熵並重

甲方古典觀點（Kauzmann 1959；Tanford 1973；Dill 1990）：
水在非極性溶質周圍形成有序籠狀結構，熵損失使溶解 ΔG 為正，
非極性基團聚集釋放水、熵增，驅動蛋白摺疊與雙層形成。
乙方現代觀點（Garde 1996；Hummer 1998；Chandler 2005）：
分子動力學顯示小溶質如甲烷的疏水水合偏焓驅動，
大表面（約 1 nm 以上）才轉為熵主導，存在尺度交叉。
含義：蛋白摺疊預測、藥物結合自由能計算與抗污塗層設計，
若一律假設純熵驅動，會在小分子結合位系統性誤判 ΔG 分解。

In this fundamental disagreement, Side A, the classical view (Kauzmann 1959; Tanford 1973; Dill 1990): water forms an ordered cage-like structure around a nonpolar solute, and the entropy loss makes the ΔG of dissolution positive; when nonpolar groups aggregate, water is released and entropy increases, driving protein folding and bilayer formation. Side B, the modern view (Garde 1996; Hummer 1998; Chandler 2005): molecular dynamics shows that hydrophobic hydration of small solutes such as methane is more enthalpy-driven, and only large surfaces (about 1 nm and above) become entropy-dominated, so there is a length-scale crossover. Implication: in protein-folding prediction, calculation of drug-binding free energies, and antifouling-coating design, assuming purely entropy-driven behaviour throughout will systematically misjudge the decomposition of ΔG at small-molecule binding sites.

```mermaid
graph LR
  A[Acid base debate] --> B[Henderson view]
  A --> C[Stewart view]
  B --> D[Bedside speed]
  C --> E[Mechanism depth]
  D --> F[Dialysis design]
  E --> F
```

## 快速選擇題 Quick Check（先作答，答案在詳解後）

1. 血液 [HCO₃⁻] = 12 mmol/L、PCO₂ = 40 mmHg，pH 約為？
   A. 7.70　B. 7.40　C. 7.10　D. 6.80

   1. With blood [HCO₃⁻] = 12 mmol/L and PCO₂ = 40 mmHg, what is the approximate pH? A. 7.70 B. 7.40 C. 7.10 D. 6.80

2. 下列哪個鍵 Δχ 最大？A. C–H　B. C–O　C. O–H　D. Na–Cl

   2. Which of the following bonds has the largest Δχ? A. C–H B. C–O C. O–H D. Na–Cl

3. 蛋白質二級結構主要靠？A. 肽鍵　B. 氫鍵　C. 二硫鍵　D. 鹽橋

   3. Protein secondary structure relies mainly on what? A. Peptide bonds B. Hydrogen bonds C. Disulfide bonds D. Salt bridges

4. 冰浮於水面的主因是？A. 表面張力　B. 氫鍵定向開放晶格
   C. 介電常數　D. 比熱

   4. What is the main reason ice floats on water? A. Surface tension B. The directional open lattice formed by hydrogen bonds C. The dielectric constant D. Specific heat

5. 分子量 800 Da、log P = 6 的藥物違反 Lipinski 幾項？
   A. 0　B. 1　C. 2　D. 4

   5. How many Lipinski criteria does a drug with a molecular weight of 800 Da and log P = 6 violate? A. 0 B. 1 C. 2 D. 4

6. 磷酸緩衝在血液中作用小，主因是？A. pKa 太遠
   B. 濃度太低　C. 不溶於水　D. 溫度敏感

   6. What is the main reason phosphate buffering plays only a small role in blood? A. Its pKa is too far away B. Its concentration is too low C. It is insoluble in water D. It is temperature-sensitive

7. GC 含量越高，DNA 熔解溫度 Tm？A. 越低　B. 不變
   C. 越高　D. 先升後降

   7. As GC content increases, what happens to the DNA melting temperature Tm? A. It decreases B. It is unchanged C. It increases D. It first rises and then falls

8. 碳酸酐酶的金屬中心是？A. Fe²⁺　B. Zn²⁺　C. Cu²⁺　D. Mg²⁺

   8. What is the metal centre of carbonic anhydrase? A. Fe²⁺ B. Zn²⁺ C. Cu²⁺ D. Mg²⁺

9. 雙尾磷脂在水中形成？A. 微胞　B. 雙層　C. 晶體　D. 凝膠

   9. What do double-tailed phospholipids form in water? A. Micelles B. A bilayer C. Crystals D. A gel

10. 陰離子間隙正常值約？A. 0　B. 12 mEq/L　C. 40 mEq/L　D. 100 mEq/L

   10. What is the approximate normal value of the anion gap? A. 0 B. 12 mEq/L C. 40 mEq/L D. 100 mEq/L

## 10 個深度問題

1. 碳酸表觀 pKa = 6.10 遠高於血液 pH 7.40，為何碳酸氫鹽
   仍是血液最主要的緩衝系統？「開放系統」如何改變結論？

   1. The apparent pKa of carbonic acid is 6.10, far above the blood pH of 7.40, so why is bicarbonate still the most important buffer system in blood? How does the "open system" change the conclusion?

2. Anfinsen 1972 的核糖核酸酶重摺疊證明了什麼？
   伴護蛋白、固有無序蛋白與普利昂如何修正「序列決定結構」？

   2. What did the ribonuclease refolding experiment of Anfinsen 1972 prove? How do chaperones, intrinsically disordered proteins, and prions refine "sequence determines structure"?

3. 推導或解釋 Winter 公式，並計算 [HCO₃⁻] = 12 mmol/L 時
   預期 PCO₂ 與 pH；為何代償必然不完全？

   3. Derive or explain the Winter formula, and calculate the expected PCO₂ and pH when [HCO₃⁻] = 12 mmol/L; why is compensation necessarily incomplete?

4. Lipinski 1997 五規則在哪些現代藥物類別失效？
   Veber 2002 與 BCS 分類如何補救？

   4. For which modern classes of drugs do the Lipinski 1997 rules fail? How do Veber 2002 and the BCS classification remedy this?

5. 用氫鍵、熵與堆積參數解釋雙尾磷脂自發形成雙層，
   並連結 Singer 1972 流體鑲嵌模型。

   5. Use hydrogen bonds, entropy, and the packing parameter to explain why double-tailed phospholipids spontaneously form a bilayer, and connect this to the fluid mosaic model of Singer 1972.

6. 計算 0.1 mol/L 磷酸緩衝在 pH 7.4 的緩衝容量，
   解釋它為何在實驗室優秀、在血液中卻次要。

   6. Calculate the buffer capacity of 0.1 mol/L phosphate buffer at pH 7.4, and explain why it is excellent in the laboratory yet secondary in blood.

7. G–C 三氫鍵與 A–T 二氫鍵如何影響 DNA 穩定性？
   鹼基堆積的貢獻為何常被低估？Tm 如何隨 GC 含量變化？

   7. How do the three hydrogen bonds of G–C and the two hydrogen bonds of A–T affect DNA stability? Why is the contribution of base stacking often underestimated? How does Tm change with GC content?

8. 冰為何浮於水面？此異常如何決定冷凍保存的冷卻速率
   與玻璃化策略（Mazur 1984）？

   8. Why does ice float on water? How does this anomaly determine the cooling rate and vitrification strategy in cryopreservation (Mazur 1984)?

9. 定量比較 NaCl、C≡O 與 G–C 鹼基對的鍵型、鍵長與鍵能，
   解釋 CO 為何近乎非極性卻劇毒。

   9. Compare quantitatively the bond types, bond lengths, and bond energies of NaCl, C≡O, and the G–C base pair, and explain why CO is almost nonpolar yet highly toxic.

10. 碳酸酐酶如何把 CO₂ 水合加速約 10⁶–10⁷ 倍？
    對透析、ECMO 與氧合器設計有何含義？

   10. How does carbonic anhydrase accelerate CO₂ hydration by about 10⁶–10⁷-fold? What are the implications for the design of dialysis, ECMO, and oxygenators?

## Deep Dive 1 氫鍵的本質與歷史

氫鍵（hydrogen bond）由 Latimer 1920 提出概念，
Pauling 1939 在《化學鍵的本質》中系統化：供體 X–H 中
X 為 O、N 等高電負度原子，H 帶部分正電，與受體孤對電子
形成定向作用，鍵長（重原子間）約 2.5–3.2 Å，
能量約 5–40 kJ/mol，介於共價鍵（約 350 kJ/mol）與
凡得瓦作用（約 1 kJ/mol）之間。Jeffrey 1997 將其分為
強、中、弱三類，呈現連續光譜而非二分。

The hydrogen bond was proposed as a concept by Latimer 1920 and systematised by Pauling 1939 in The Nature of the Chemical Bond: in the donor X–H, X is a highly electronegative atom such as O or N, H carries a partial positive charge, and it forms a directional interaction with a lone pair of electrons on the acceptor; the bond length (between heavy atoms) is about 2.5–3.2 Å and the energy is about 5–40 kJ/mol, between a covalent bond (about 350 kJ/mol) and van der Waals interactions (about 1 kJ/mol). Jeffrey 1997 divided hydrogen bonds into strong, moderate, and weak classes, presenting a continuous spectrum rather than a dichotomy.

推導要點：氫鍵強度隨角度接近 180° 而增大，偏離 30°
能量明顯下降；這解釋了蛋白 α 螺旋每 3.6 個殘基一圈的
幾何必然性——i 與 i+4 殘基的 C=O···H–N 恰好對齊。
真實案例：Watson 1953 與 Crick 1953 的 DNA 雙螺旋靠
鹼基對氫鍵編碼互補性；Pauling 1951 的 α 螺旋與 β 摺片
靠主鏈氫鍵穩定。BME 案例：水凝膠（hydrogel）的物理交聯
常靠氫鍵，可自癒但強度低，設計時須與共價交聯取捨。

Key points of the derivation: hydrogen-bond strength increases as the angle approaches 180°, and deviating by 30° markedly reduces the energy; this explains the geometric necessity of the protein α helix having one turn every 3.6 residues — the C=O···H–N of residues i and i+4 happen to align exactly. Real cases: the DNA double helix of Watson 1953 and Crick 1953 encodes complementarity through base-pair hydrogen bonds; the α helix and β sheet of Pauling 1951 are stabilised by main-chain hydrogen bonds. BME case: the physical crosslinking of a hydrogel often relies on hydrogen bonds, which allows self-healing but gives low strength, so in design this must be traded off against covalent crosslinking.

```mermaid
sequenceDiagram
  participant D as Donor OH
  participant A as Acceptor O
  D->>A: Partial positive H attracted
  A-->>D: Lone pair alignment
  Note over D,A: Angle near 180 degrees
```

## Deep Dive 2 水的異常性質與疏水效應

水至少有十餘項異常性質（Franks 1972）：4 °C 密度最大、
表面張力 71.97 mN/m（25 °C）、介電常數 78.5、
比熱與汽化焓異常高。根源都是氫鍵網絡：每個水分子
可供出與接受各兩個氫鍵，形成四面體配位。

Water has at least a dozen or so anomalous properties (Franks 1972): maximum density at 4 °C, surface tension of 71.97 mN/m (25 °C), a dielectric constant of 78.5, and anomalously high specific heat and enthalpy of vaporisation. The root of all of these is the hydrogen-bond network: each water molecule can donate and accept two hydrogen bonds each, forming tetrahedral coordination.

疏水效應 worked example：把己烷放入水，溶解 ΔG 為正，
古典解釋是水在其周圍形成有序籠、ΔS 為負，
−TΔS 項使 ΔG 上升；非極性基團聚集後釋放這些水，
熵增驅動組裝。真實案例：脂質雙層、蛋白疏水核心、
微胞（Hartley 1936）皆由此組裝。BME 案例：微流體
液滴靠疏水/親水圖案化操控（Whitesides 2001）；
抗污生物材料表面須抵抗疏水驅動的蛋白吸附（Ratner 2004）。

Worked example of the hydrophobic effect: put hexane into water and the ΔG of dissolution is positive; the classical explanation is that water forms an ordered cage around it, ΔS is negative, and the −TΔS term raises ΔG; after nonpolar groups aggregate, these water molecules are released, and the entropy increase drives assembly. Real cases: lipid bilayers, the hydrophobic core of proteins, and micelles (Hartley 1936) are all assembled in this way. BME cases: microfluidic droplets are manipulated by hydrophobic/hydrophilic patterning (Whitesides 2001); antifouling biomaterial surfaces must resist hydrophobically driven protein adsorption (Ratner 2004).

$$ \beta = 2.303\,C_T\frac{K_a[\mathrm{H}^+]}{(K_a+[\mathrm{H}^+])^2} $$

變量：β 為緩衝容量（mol·L⁻¹·pH⁻¹），C_T 為緩衝總濃度，
Ka 為酸解離常數，[H⁺] 為氫離子濃度。數值例在詳解 6 完整計算：
0.1 mol/L 磷酸在 pH 7.4 時 β ≈ 0.055 mol·L⁻¹·pH⁻¹。

Variables: β is the buffer capacity (mol·L⁻¹·pH⁻¹), C_T is the total buffer concentration, Ka is the acid dissociation constant, and [H⁺] is the hydrogen-ion concentration. The numerical example is calculated in full in Detailed Solution 6: for 0.1 mol/L phosphate at pH 7.4, β ≈ 0.055 mol·L⁻¹·pH⁻¹.

## Deep Dive 3 酸鹼生理與臨床判讀

臨床判讀三步（Narins 1980）：先看 pH 定酸血症或鹼血症，
再看 PCO₂ 與 [HCO₃⁻] 定呼吸性或代謝性，
最後用代償公式與陰離子間隙檢查是否混合失衡。

Three steps in clinical interpretation (Narins 1980): first look at pH to determine acidaemia or alkalaemia, then look at PCO₂ and [HCO₃⁻] to determine whether it is respiratory or metabolic, and finally use the compensation formulae and the anion gap to check whether there is a mixed disorder.

$$ \mathrm{AG}=[\mathrm{Na}^+]-([\mathrm{Cl}^-]+[\mathrm{HCO}_3^-]) $$

變量：AG 為陰離子間隙，正常約 12 ± 4 mEq/L。
數值例：Na⁺ 140、Cl⁻ 104、HCO₃⁻ 24，AG = 12，正常；
若 HCO₃⁻ 降至 12 而 Cl⁻ 不變，AG = 24，提示乳酸或酮酸
等未測量陰離子累積。真實案例：COPD 病人 pH 7.32、
PCO₂ 55 mmHg、HCO₃⁻ 30 mmol/L；慢性呼吸性酸中毒預期
HCO₃⁻ = 24 + 0.35 × 15 = 29.25 ≈ 30，代償合理，
診斷為慢性呼吸性酸中毒合併適當代謝代償，而非混合失衡。

Variables: AG is the anion gap, normally about 12 ± 4 mEq/L. Numerical example: with Na⁺ 140, Cl⁻ 104, and HCO₃⁻ 24, AG = 12, which is normal; if HCO₃⁻ falls to 12 while Cl⁻ is unchanged, AG = 24, suggesting accumulation of unmeasured anions such as lactate or ketoacids. Real case: a COPD patient with pH 7.32, PCO₂ 55 mmHg, and HCO₃⁻ 30 mmol/L; for chronic respiratory acidosis the expected HCO₃⁻ = 24 + 0.35 × 15 = 29.25 ≈ 30, so compensation is reasonable, and the diagnosis is chronic respiratory acidosis with appropriate metabolic compensation rather than a mixed disorder.

```mermaid
stateDiagram-v2
  [*] --> Normal
  Normal --> Acidosis: pH below 7.35
  Normal --> Alkalosis: pH above 7.45
  Acidosis --> Compensated: Ventilation rises
  Compensated --> Normal: Kidney regenerates bicarbonate
  Alkalosis --> Normal: Ventilation falls
```

## Deep Dive 4 蛋白摺疊與錯摺疾病

摺疊漏斗模型（Bryngelson 1987；Dill 1990）：未摺疊態
熵高、自由能高，沿漏斗下降至原生態最低點；
Levinthal 1969 指出隨機搜尋不可能，漏斗的偏向性
使摺疊在毫秒至秒級完成。AlphaFold2（Jumper 2021）
以深度學習預測結構達近實驗準確度，但預測的是靜態
結構，不等於理解摺疊動力學與錯摺路徑。

The folding-funnel model (Bryngelson 1987; Dill 1990): the unfolded state has high entropy and high free energy, and descends along the funnel to the minimum of the native state; Levinthal 1969 pointed out that random searching is impossible, and the bias of the funnel allows folding to be completed on a millisecond-to-second timescale. AlphaFold2 (Jumper 2021) predicts structures by deep learning to near-experimental accuracy, but what it predicts is a static structure, which is not the same as understanding folding kinetics and misfolding pathways.

真實案例：鐮狀細胞貧血源於血紅素 β 鏈 E6V 突變
（Pauling 1949 首個「分子疾病」），去氧 HbS 聚合成纖維；
普利昂 PrP 由正常構形轉為 β 摺片富集構形並自我傳播
（Prusiner 1982）；阿茲海默症與類澱粉 β 聚集相關
（Glenner 1984）。BME 應用：Aβ42 生物感測器、
穩定轉甲狀腺素四聚體的 tafamidis（Bulawa 2012）、
定向演化設計穩定酶（Arnold 1996）。

Real cases: sickle-cell anaemia arises from the E6V mutation in the haemoglobin β chain (Pauling 1949, the first "molecular disease"), and deoxygenated HbS polymerises into fibres; the prion PrP converts from its normal conformation to a β-sheet-rich conformation and propagates itself (Prusiner 1982); Alzheimer's disease is associated with amyloid-β aggregation (Glenner 1984). BME applications: Aβ42 biosensors, tafamidis, which stabilises the transthyretin tetramer (Bulawa 2012), and directed evolution to design stable enzymes (Arnold 1996).

## Deep Dive 5 從 Lipinski 到奈米藥物傳遞

藥物傳遞演化：自由藥物受 Lipinski 1997 與 BCS
（Amidon 1995）規範；控釋劑型靠聚合物基質，
Higuchi 1961 給出釋放量與時間平方根成正比；
標靶傳遞用配體或抗體藥物複合體；奈米載體包括
脂質體（Bangham 1965）、聚合物奈米粒（Langer 1990）。

The evolution of drug delivery: free drugs are governed by Lipinski 1997 and the BCS (Amidon 1995); controlled-release dosage forms rely on a polymer matrix, and Higuchi 1961 showed that the amount released is proportional to the square root of time; targeted delivery uses ligands or antibody–drug conjugates; and nanocarriers include liposomes (Bangham 1965) and polymer nanoparticles (Langer 1990).

$$ \frac{M_t}{M_\infty}=1-e^{-kt} $$

變量：M_t 為 t 時累積釋放量，M_∞ 為總量，k 為一階速率常數。
數值例：k = 0.10 h⁻¹，t = 10 h，釋放分率 = 1 − e⁻¹ = 0.63，
即 63% 已釋放。真實案例：Doxil 脂質體 doxorubicin
半衰期約 73 小時，遠長於自由藥物；Onpattro（2018）
為首個核准 siRNA 脂質奈米粒；mRNA 疫苗靠可離子化脂質
在 pH 7.4 中性、內體 pH 約 5 帶正電而逃逸內體
（Maier 2013；Pardi 2015），解決核酸遞送的關鍵瓶頸。

Variables: M_t is the cumulative amount released at time t, M_∞ is the total amount, and k is the first-order rate constant. Numerical example: with k = 0.10 h⁻¹ and t = 10 h, the fraction released = 1 − e⁻¹ = 0.63, that is, 63% has been released. Real cases: the Doxil liposomal doxorubicin has a half-life of about 73 hours, far longer than the free drug; Onpattro (2018) was the first approved siRNA lipid nanoparticle; and mRNA vaccines rely on ionisable lipids that are neutral at pH 7.4 and positively charged at endosomal pH of about 5, allowing endosomal escape (Maier 2013; Pardi 2015), solving the key bottleneck in nucleic-acid delivery.

```mermaid
classDiagram
  class Nanocarrier {
    +size nm
    +surface charge
    +release rate
  }
  class Liposome
  class PolymerParticle
  class LipidNanoparticle
  Nanocarrier <|-- Liposome
  Nanocarrier <|-- PolymerParticle
  Nanocarrier <|-- LipidNanoparticle
```

## 詳解 1 碳酸 pKa 與開放緩衝系統

先糾正常見誤解：碳酸表觀 pKa = 6.10 不是「比羧酸低」，
而是比乙酸 pKa 4.76 高。真實 H₂CO₃ 的 pKa 約 3.6，
但水中絕大部分是溶解 CO₂ 而非 H₂CO₃，表觀 pKa 因此
被推高至 6.10。封閉系統中，緩衝最佳在 pH = pKa ± 1，
7.40 距 6.10 已 1.3 單位，本應效率平平。

First correct a common misconception: the apparent pKa of carbonic acid, 6.10, is not "lower than that of carboxylic acids"; it is higher than the pKa of acetic acid, 4.76. The pKa of true H₂CO₃ is about 3.6, but the vast majority in water is dissolved CO₂ rather than H₂CO₃, so the apparent pKa is pushed up to 6.10. In a closed system, buffering is best at pH = pKa ± 1, and 7.40 is already 1.3 units from 6.10, so it should be only moderately efficient.

關鍵在開放性：肺持續排出 CO₂，腎再生 HCO₃⁻，
比例 20:1 被主動維持。計算驗證：[HCO₃⁻] 24、
溶解 CO₂ 1.20，pH = 6.10 + log₁₀(20) = 7.40。
若加入 10 mmol/L 強酸，HCO₃⁻ 降至 14，CO₂ 被呼出
維持 1.20，pH = 6.10 + log₁₀(14/1.20) = 7.17；
封閉系統中 CO₂ 會累積至 11.2，pH = 6.10 + log₁₀(14/11.2)
= 6.20，差距巨大。Van Slyke 1922 的緩衝容量分析
顯示開放碳酸氫鹽有效 β 約 30 mmol·L⁻¹·pH⁻¹，
占血液總緩衝約 65%。結論：效率來自動態開放，
不是 pKa 接近。

The key lies in openness: the lungs continuously expel CO₂ and the kidneys regenerate HCO₃⁻, so the 20:1 ratio is actively maintained. Checking by calculation: with [HCO₃⁻] 24 and dissolved CO₂ 1.20, pH = 6.10 + log₁₀(20) = 7.40. If 10 mmol/L of strong acid is added, HCO₃⁻ falls to 14 and CO₂ is exhaled so as to maintain 1.20, giving pH = 6.10 + log₁₀(14/1.20) = 7.17; in a closed system CO₂ would accumulate to 11.2, giving pH = 6.10 + log₁₀(14/11.2) = 6.20, a huge difference. The buffer-capacity analysis of Van Slyke 1922 shows that the effective β of open bicarbonate is about 30 mmol·L⁻¹·pH⁻¹, accounting for about 65% of the total buffering of blood. Conclusion: the efficiency comes from dynamic openness, not from closeness of pKa.

## 詳解 2 Anfinsen 實驗與現代修正

Anfinsen 1972 用 8 mol/L 尿素加 β-巰基乙醇變性並還原
核糖核酸酶 A（124 個胺基酸、4 個二硫鍵），移除變性劑
並氧化後，酶活性自發恢復。證明：原生結構的全部資訊
在胺基酸序列中，熱力學假說成立——原生態是生理條件下
自由能最低點。Sanger 1955 測序胰島素是其前置基礎。

Anfinsen 1972 used 8 mol/L urea plus β-mercaptoethanol to denature and reduce ribonuclease A (124 amino acids, 4 disulfide bonds); after the denaturant was removed and the protein oxidised, enzyme activity recovered spontaneously. This proved that all the information for the native structure lies in the amino-acid sequence and that the thermodynamic hypothesis holds — the native state is the free-energy minimum under physiological conditions. The sequencing of insulin by Sanger 1955 was its prerequisite foundation.

三項修正：（1）伴護蛋白（Hartl 1994）：大型蛋白在細胞內
需 ATP 依賴伴護蛋白避免聚集，熱力學終點不變，
動力學路徑被協助。（2）固有無序蛋白（Dunker 2001）：
真核蛋白約三至四成含無序區，功能不靠固定結構，
「一序列一結構」不成立。（3）普利昂（Prusiner 1982）：
同一序列兩種構形，錯摺構形自我傳播，是動力學陷阱
而非熱力學最低點。BME 含義：重組蛋白生產須同時
設計序列、摺疊環境與純化路徑。

Three refinements: (1) Chaperones (Hartl 1994): large proteins inside the cell need ATP-dependent chaperones to avoid aggregation; the thermodynamic endpoint is unchanged, but the kinetic pathway is assisted. (2) Intrinsically disordered proteins (Dunker 2001): about three to four tenths of eukaryotic proteins contain disordered regions, and their function does not rely on a fixed structure, so "one sequence, one structure" does not hold. (3) Prions (Prusiner 1982): the same sequence has two conformations, and the misfolded conformation propagates itself; it is a kinetic trap rather than the thermodynamic minimum. BME implication: recombinant protein production must design the sequence, the folding environment, and the purification pathway together.

## 詳解 3 Winter 公式與不完全代償

Winter 1973 公式：代謝性酸中毒預期 PCO₂
= 1.5 × [HCO₃⁻] + 8 ± 2 mmHg。經驗斜率反映
通氣對酸負荷的反應：HCO₃⁻ 每降 1 mmol/L，
PCO₂ 約降 1.2–1.5 mmHg。

The Winter 1973 formula: in metabolic acidosis the expected PCO₂ = 1.5 × [HCO₃⁻] + 8 ± 2 mmHg. The empirical slope reflects the ventilatory response to an acid load: for every 1 mmol/L fall in HCO₃⁻, PCO₂ falls by about 1.2–1.5 mmHg.

$$ P_{\mathrm{CO_2}}^{\mathrm{expected}}=1.5[\mathrm{HCO_3^-}]+8\pm2 $$

變量：PCO₂ 單位 mmHg，[HCO₃⁻] 單位 mmol/L。
數值例：[HCO₃⁻] = 12，預期 PCO₂ = 26 mmHg；
pH = 6.10 + log₁₀(12 / (0.0301 × 26))
= 6.10 + log₁₀(15.3) = 7.29，仍酸血症。
若 PCO₂ 實測 40，代表合併呼吸性酸中毒；
若 15，代表合併呼吸性鹼中毒。代償不完全的原因：
周邊化學感受器對 [H⁺] 反應呈飽和曲線，
且通氣過度本身受呼吸肌疲勞與中樞設定點限制；
完全恢復 pH 須靠腎臟數天再生 HCO₃⁻，
慢性腎衰竭時此路徑受損，酸血症更重。

Variables: PCO₂ is in mmHg and [HCO₃⁻] is in mmol/L. Numerical example: with [HCO₃⁻] = 12, the expected PCO₂ = 26 mmHg; pH = 6.10 + log₁₀(12 / (0.0301 × 26)) = 6.10 + log₁₀(15.3) = 7.29, still acidaemia. If the measured PCO₂ is 40, this indicates concurrent respiratory acidosis; if it is 15, concurrent respiratory alkalosis. The reasons compensation is incomplete: the peripheral chemoreceptors respond to [H⁺] along a saturating curve, and excessive ventilation is itself limited by respiratory-muscle fatigue and the central set point; complete restoration of pH requires the kidneys to regenerate HCO₃⁻ over several days, and in chronic renal failure this pathway is impaired, making the acidaemia more severe.

## 詳解 4 Lipinski 規則的失效與補救

Lipinski 1997 假設被動擴散跨脂質雙層（Artursson 1991），
故在四類藥物失效：（1）生物製劑：抗體分子量約
150,000 Da，靠胞吞轉運，注射給藥，規則不適用。
（2）主動轉運受質：如 PepT1 轉運的二肽類藥物
（Fei 1994），吸收優於規則預測。（3）外排泵受質：
P-醣蛋白（Juliano 1976）把藥物泵回腸腔，
吸收劣於預測。（4）前藥：valacyclovir（Beauchamp 1992）
先以可吸收形式跨膜再水解，規則應套用於前藥本身。

Lipinski 1997 assumed passive diffusion across the lipid bilayer (Artursson 1991), so it fails for four classes of drugs: (1) Biologics: an antibody has a molecular weight of about 150,000 Da, relies on transcytosis, and is given by injection, so the rules do not apply. (2) Substrates of active transport: such as the dipeptide drugs transported by PepT1 (Fei 1994), whose absorption is better than the rules predict. (3) Substrates of efflux pumps: P-glycoprotein (Juliano 1976) pumps the drug back into the intestinal lumen, so absorption is worse than predicted. (4) Prodrugs: valacyclovir (Beauchamp 1992) first crosses the membrane in an absorbable form and is then hydrolysed, so the rules should be applied to the prodrug itself.

補救框架：Veber 2002（可旋轉鍵 ≤ 10、TPSA ≤ 140 Å²）
捕捉柔性與極性；Egan 2000 蛋模型以 log P 對 TPSA
劃吸收區；BCS（Amidon 1995）以溶解度與通透性分類；
PAMPA（Kansy 1994）提供實驗通透性。實務結論：
Lipinski 是初篩過濾器，不是生體可用率的預言機；
違反兩項應觸發轉運與製劑研究，而非直接淘汰。

Remedial frameworks: Veber 2002 (rotatable bonds ≤ 10, TPSA ≤ 140 Å²) captures flexibility and polarity; the egg model of Egan 2000 delineates the absorption region by plotting log P against TPSA; the BCS (Amidon 1995) classifies by solubility and permeability; and PAMPA (Kansy 1994) provides experimental permeability. Practical conclusion: Lipinski is a preliminary screening filter, not an oracle of bioavailability; violating two criteria should trigger transport and formulation studies rather than outright elimination.

## 詳解 5 磷脂雙層自組裝

磷脂醯膽鹼是兩親分子：極性頭（磷酸加膽鹼）與
兩條約 16 碳疏水尾。單分子溶於水時，尾部迫使水
形成有序籠（Frank 1945；Tanford 1973），熵損失大；
聚集使尾部互相遮蔽、釋放水分子，ΔG 下降。

Phosphatidylcholine is an amphipathic molecule: a polar head (phosphate plus choline) and two hydrophobic tails of about 16 carbons. When a single molecule dissolves in water, the tails force water to form an ordered cage (Frank 1945; Tanford 1973), with a large entropy loss; aggregation lets the tails shield one another and releases water molecules, so ΔG falls.

幾何由堆積參數決定（Israelachvili 1976）：

The geometry is determined by the packing parameter (Israelachvili 1976):

$$ P=\frac{v}{a_0 l_c} $$

變量：v 為尾部體積，a₀ 為頭部面積，l_c 為尾長。
P < 1/3 形成微胞（單尾去污劑），P 約 1/2 形成雙層
（雙尾磷脂近圓柱形），P > 1 形成反微胞。
數值例：v = 1.0 nm³、a₀ = 0.70 nm²、l_c = 1.9 nm，
P = 1.0 / 1.33 = 0.75，屬雙層區間。Singer 1972
流體鑲嵌模型：雙層是二維流體，脂質與蛋白側向擴散，
FRAP 實驗（Frye 1970）證實；膽固醇調節流動性。
BME 應用：脂質體藥物傳遞（Bangham 1965；
Gregoriadis 1976）直接複製此自組裝。

Variables: v is the tail volume, a₀ is the head-group area, and l_c is the tail length. P < 1/3 forms micelles (single-tailed detergents), P of about 1/2 forms bilayers (double-tailed phospholipids are nearly cylindrical), and P > 1 forms reverse micelles. Numerical example: with v = 1.0 nm³, a₀ = 0.70 nm², and l_c = 1.9 nm, P = 1.0 / 1.33 = 0.75, which lies in the bilayer range. The fluid mosaic model of Singer 1972: the bilayer is a two-dimensional fluid in which lipids and proteins diffuse laterally, as confirmed by FRAP experiments (Frye 1970); cholesterol regulates fluidity. BME application: liposomal drug delivery (Bangham 1965; Gregoriadis 1976) directly replicates this self-assembly.

## 詳解 6 磷酸緩衝容量計算

磷酸第二解離 pKa₂ = 7.21，總濃度 C_T = 0.1 mol/L，
pH 7.4 時 [H⁺] = 3.98 × 10⁻⁸，Ka = 6.17 × 10⁻⁸。
代入 Deep Dive 2 的 β 公式：分子 2.303 × 0.1 ×
6.17 × 10⁻⁸ × 3.98 × 10⁻⁸ = 5.66 × 10⁻¹⁶；
分母 (1.015 × 10⁻⁷)² = 1.03 × 10⁻¹⁴；
β ≈ 0.055 mol·L⁻¹·pH⁻¹，即 55 mmol·L⁻¹·pH⁻¹。

The second dissociation of phosphate has pKa₂ = 7.21 and the total concentration C_T = 0.1 mol/L; at pH 7.4, [H⁺] = 3.98 × 10⁻⁸ and Ka = 6.17 × 10⁻⁸. Substituting into the β formula of Deep Dive 2: the numerator 2.303 × 0.1 × 6.17 × 10⁻⁸ × 3.98 × 10⁻⁸ = 5.66 × 10⁻¹⁶; the denominator (1.015 × 10⁻⁷)² = 1.03 × 10⁻¹⁴; β ≈ 0.055 mol·L⁻¹·pH⁻¹, that is, 55 mmol·L⁻¹·pH⁻¹.

為何血液中次要：血漿磷酸僅約 1 mmol/L，
β 按濃度比例縮至約 0.55 mmol·L⁻¹·pH⁻¹，
遠低於開放碳酸氫鹽的約 30。pKa 接近救不了濃度不足；
磷酸的生理舞台是細胞內（濃度高）。實驗室優秀的原因：
pKa₂ 7.21 接近生理 pH、溫度係數小（約 −0.0028/°C）、
不吸收紫外光，適合細胞培養與蛋白純化。
教訓：緩衝能力 = pKa 距離 × 濃度 × 系統開放性，三者缺一不可。

Why it is secondary in blood: plasma phosphate is only about 1 mmol/L, so β scales down with concentration to about 0.55 mmol·L⁻¹·pH⁻¹, far below the roughly 30 of open bicarbonate. Closeness of pKa cannot rescue insufficient concentration; the physiological stage for phosphate is inside cells (where its concentration is high). Why it is excellent in the laboratory: pKa₂ 7.21 is close to physiological pH, its temperature coefficient is small (about −0.0028/°C), and it does not absorb ultraviolet light, making it suitable for cell culture and protein purification. Lesson: buffering ability = distance of pKa × concentration × openness of the system; none of the three can be missing.

## 詳解 7 DNA 穩定性與 Tm

Watson 1953 與 Crick 1953 模型中，A–T 以 2 個氫鍵、
G–C 以 3 個氫鍵配對，重原子距離約 2.8–3.0 Å。
但每對鹼基的氫鍵淨貢獻僅約 5–10 kJ/mol 量級，
相鄰鹼基對的堆積作用（π–π 與疏水）每步約
10–20 kJ/mol（Crothers 1964；Yakovchuk 2006），
才是雙螺旋穩定性的主要來源；氫鍵的主要角色是
專一性（正確配對），堆積提供強度。

In the model of Watson 1953 and Crick 1953, A–T pairs through 2 hydrogen bonds and G–C through 3 hydrogen bonds, with heavy-atom distances of about 2.8–3.0 Å. But the net contribution of the hydrogen bonds of each base pair is only about 5–10 kJ/mol in magnitude, whereas the stacking interaction between adjacent base pairs (π–π and hydrophobic) is about 10–20 kJ/mol per step (Crothers 1964; Yakovchuk 2006) and is the main source of double-helix stability; the main role of hydrogen bonds is specificity (correct pairing), while stacking provides strength.

$$ T_m = 81.5 + 16.6\log_{10}[\mathrm{Na}^+] + 0.41(\%\mathrm{GC}) - \frac{600}{N} $$

變量：Tm 為熔解溫度（°C），[Na⁺] 為鈉濃度，
%GC 為 GC 百分比，N 為鏈長。Marmur 1962 關係式
數值例：長 DNA、1 mol/L Na⁺ 時 Tm ≈ 69.3 + 0.41 × %GC；
50% GC 得約 90 °C，0% GC 得約 69 °C，每增 10% GC
Tm 升約 4.1 °C。應用：PCR 引物設計（Mullis 1985）
以 GC 含量設定退火溫度；嗜熱菌 Thermus aquaticus
（Brock 1969）基因組與 Taq 聚合酶的耐熱性同源於此。

Variables: Tm is the melting temperature (°C), [Na⁺] is the sodium concentration, %GC is the GC percentage, and N is the chain length. Numerical example using the Marmur 1962 relationship: for long DNA at 1 mol/L Na⁺, Tm ≈ 69.3 + 0.41 × %GC; 50% GC gives about 90 °C and 0% GC gives about 69 °C, so Tm rises by about 4.1 °C for every 10% increase in GC. Applications: PCR primer design (Mullis 1985) sets the annealing temperature from GC content; the genome of the thermophile Thermus aquaticus (Brock 1969) and the heat resistance of Taq polymerase derive from the same source.

## 詳解 8 冰浮、冷凍保存與玻璃化

水分子四面體氫鍵在冰中全部完整且定向，形成開放
六角晶格（Pauling 1935），O···O 距離約 2.76 Å，
留有大空隙；液態水中氫鍵部分斷裂，分子可更緊密
堆積。故冰密度 0.917 < 水 1.000 g/cm³，結冰膨脹約 9%，
冰浮水面、湖泊由上而下結冰，水下生命得以存活。

In ice, the tetrahedral hydrogen bonds of water molecules are all complete and directional, forming an open hexagonal lattice (Pauling 1935) with an O···O distance of about 2.76 Å and large voids; in liquid water the hydrogen bonds are partly broken and the molecules can pack more tightly. Hence the density of ice, 0.917, is less than that of water, 1.000 g/cm³; freezing expands water by about 9%, ice floats on the surface, lakes freeze from the top down, and life underwater can survive.

冷凍保存的兩因素假說（Mazur 1984）：冷卻太快，
細胞內水來不及排出，胞內結冰刺破膜；冷卻太慢，
胞外冰使溶質濃縮，細胞長時間脫水受損。
每種細胞有最佳冷卻速率。玻璃化（Fahy 1984）以高濃度
冷凍保護劑如 DMSO（Lovelock 1959）加超快冷卻，
使溶液無結晶地玻璃化，避開冰晶問題，應用於卵子
（Trounson 1983）與組織保存。工程含義：設計冷凍
協議先問水如何結冰，再問細胞能耐受什麼。

The two-factor hypothesis of cryopreservation (Mazur 1984): if cooling is too fast, intracellular water has no time to leave, and intracellular ice formation punctures the membrane; if cooling is too slow, extracellular ice concentrates solutes and the cell is damaged by prolonged dehydration. Each cell type has an optimal cooling rate. Vitrification (Fahy 1984) uses a high concentration of a cryoprotectant such as DMSO (Lovelock 1959) together with ultrafast cooling, so that the solution vitrifies without crystallisation and avoids the ice-crystal problem; it is applied to oocytes (Trounson 1983) and tissue preservation. Engineering implication: in designing a freezing protocol, first ask how water freezes, then ask what the cell can tolerate.

## 詳解 9 三種鍵的定量比較

NaCl：離子鍵，Δχ = 2.23，晶格能約 787 kJ/mol，
Na⁺–Cl⁻ 距離約 2.36 Å（Bragg 1913）；在水中被
ε = 78.5 屏蔽，有效作用降至約 10 kJ/mol 量級，
故可溶且離子可自由移動。C≡O：一氧化碳三鍵
（1 σ + 2 π），鍵長 1.128 Å，鍵能 1072 kJ/mol，
是已知最強化學鍵之一；雖 Δχ(C–O) = 0.89，
氧孤對電子向碳的配位使碳端帶部分負電，
分子偶極近乎抵消，故近乎非極性。CO 劇毒因其與
血紅素結合親和力約為 O₂ 的 200 倍（Haldane 1895），
佔據氧結合位。G–C 鹼基對：3 個氫鍵合計約
20 kJ/mol 量級，距離約 2.9 Å，高度定向；
穩定性主要靠堆積而非氫鍵本身。

NaCl: an ionic bond, Δχ = 2.23, lattice energy about 787 kJ/mol, and Na⁺–Cl⁻ distance about 2.36 Å (Bragg 1913); in water it is shielded by ε = 78.5, so the effective interaction falls to about 10 kJ/mol in magnitude, and it is therefore soluble and its ions can move freely. C≡O: the carbon monoxide triple bond (1 σ + 2 π), bond length 1.128 Å, bond energy 1072 kJ/mol, one of the strongest known chemical bonds; although Δχ(C–O) = 0.89, donation from the oxygen lone pair towards carbon gives the carbon end a partial negative charge, so the molecular dipole nearly cancels and it is almost nonpolar. CO is highly toxic because its binding affinity for haemoglobin is about 200 times that of O₂ (Haldane 1895), occupying the oxygen-binding site. The G–C base pair: 3 hydrogen bonds totalling about 20 kJ/mol in magnitude, at a distance of about 2.9 Å, highly directional; its stability relies mainly on stacking rather than on the hydrogen bonds themselves.

| 鍵 | 類型 | 鍵能 kJ/mol | 鍵長 Å |
|---|---|---|---|
| Na–Cl | 離子 | 787 真空，約 10 水中 | 2.36 |
| C≡O | 共價三鍵 | 1072 | 1.128 |
| G–C | 氫鍵 × 3 | 約 20 | 約 2.9 |

結論：鍵強跨越兩個數量級，生物系統在弱作用區運作，
因為可逆性正是摺疊、配對與調控的前提。

Conclusion: bond strengths span two orders of magnitude, and biological systems operate in the weak-interaction regime, because reversibility is precisely the prerequisite for folding, pairing, and regulation.

## 詳解 10 碳酸酐酶機制與 BME 含義

碳酸酐酶是鋅金屬酶（Keilin 1940），Zn²⁺ 由三個
組氨酸配位（Lindskog 1997）。機制三步：
（1）Zn²⁺ 把結合水的 pKa 由約 14 降至約 7，
生理 pH 下生成 Zn–OH⁻ 親核試劑；
（2）OH⁻ 攻擊 CO₂ 的親電碳，生成結合的碳酸氫根；
（3）新水分子置換碳酸氫根，循環再生。
未催化 CO₂ 水合速率常數約 0.03 s⁻¹，
碳酸酐酶 II 的 kcat/KM 約 10⁸ L·mol⁻¹·s⁻¹
（Khalifah 1971），加速約 10⁶–10⁷ 倍；
無此酶，組織 CO₂ 無法及時轉為 HCO₃⁻ 運輸。

Carbonic anhydrase is a zinc metalloenzyme (Keilin 1940), with Zn²⁺ coordinated by three histidines (Lindskog 1997). The mechanism has three steps: (1) Zn²⁺ lowers the pKa of bound water from about 14 to about 7, generating the Zn–OH⁻ nucleophile at physiological pH; (2) OH⁻ attacks the electrophilic carbon of CO₂, generating bound bicarbonate; (3) a new water molecule displaces the bicarbonate, regenerating the cycle. The rate constant of uncatalysed CO₂ hydration is about 0.03 s⁻¹, whereas the kcat/KM of carbonic anhydrase II is about 10⁸ L·mol⁻¹·s⁻¹ (Khalifah 1971), an acceleration of about 10⁶–10⁷-fold; without this enzyme, tissue CO₂ could not be converted to HCO₃⁻ in time for transport.

BME 含義：透析液用碳酸氫鹽須控制 PCO₂ 防 CaCO₃
沉澱，醋酸鹽透析液在重症病人代謝不及可致不耐受
（Schiffl 1983）；ECMO 與氧合器（Kolobow 1969）
CO₂ 傳輸受限於溶解與平衡速率，膜表面固定碳酸酐酶
（Broun 1990）可提升有效傳輸；碳酸酐酶抑制劑
acetazolamide（Maren 1967）用於青光眼與高山症。
一個酶同時連結物理化學、生理與裝置設計，正是
本週測驗的主線。

BME implications: when bicarbonate is used in dialysate, PCO₂ must be controlled to prevent CaCO₃ precipitation, and acetate dialysate, if metabolised too slowly in critically ill patients, can cause intolerance (Schiffl 1983); CO₂ transfer in ECMO and oxygenators (Kolobow 1969) is limited by dissolution and equilibration rates, and immobilising carbonic anhydrase on the membrane surface (Broun 1990) can improve effective transfer; the carbonic anhydrase inhibitor acetazolamide (Maren 1967) is used for glaucoma and altitude sickness. A single enzyme simultaneously links physical chemistry, physiology, and device design, which is precisely the main thread of this week's quiz.

### 快速選擇題答案

1. C（6.10 + log₁₀(12/1.20) = 7.10）　2. D　3. B　4. B　5. C
6. B　7. C　8. B　9. B　10. B

### 評分標準 Rubric

每道深度問題 10 分：機制正確 4 分，定量計算含單位 3 分，
BME 連結 2 分，指出邊界或反例 1 分。總分 85 分以上
代表能把化學用於裝置與臨床推理；60–84 分需重做
計算題；60 分以下先重讀 5 個核心心智模型再重測。

Each in-depth question is worth 10 marks: correct mechanism 4 marks, quantitative calculation including units 3 marks, BME connection 2 marks, and pointing out a boundary or counterexample 1 mark. A total score of 85 marks or above means you can apply chemistry to device and clinical reasoning; 60–84 marks means you need to redo the calculation questions; below 60 marks, first reread the 5 core mental models and then retake the quiz.
