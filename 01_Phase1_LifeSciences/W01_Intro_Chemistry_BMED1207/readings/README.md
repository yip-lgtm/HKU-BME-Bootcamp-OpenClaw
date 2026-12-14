# Week 1 Readings — BME Intro + Chemistry Foundations

> 課程定位：HKU BMED1207 Introductory Chemistry for BME Students，Week 1。
> 本頁是 annotated reading guide（註解式閱讀指南），不是把書單抄一次。
> 讀法是：先建立化學鍵、酸鹼、水與碳骨架四個圖像，再用計算驗證，
> 最後把每一條概念連到 biomedical engineering（生物醫學工程，BME）
> 的感測、材料、藥物傳遞與生理緩衝問題。讀完應能做 BMED1207
> Quiz 1（Week 3，bond types 與 pH calculations）及準備 BMED2206
> Lab Report 1（buffer preparation and analysis）的前置計算。
>
> Course positioning: HKU BMED1207 Introductory Chemistry for BME Students, Week 1. This page is an annotated reading guide, not merely a copy of the reading list. The approach is: first build four pictures — chemical bonds, acids and bases, water, and the carbon skeleton — then verify them with calculations, and finally connect each concept to biomedical engineering (BME) problems in sensing, materials, drug delivery, and physiological buffering. After reading, you should be able to do BMED1207 Quiz 1 (Week 3, bond types and pH calculations) and prepare the preliminary calculations for BMED2206 Lab Report 1 (buffer preparation and analysis).

## 本週學習目標 Learning Objectives

完成本週閱讀後，你應該能夠：

After completing this week's reading, you should be able to:

1. 指出六種 bioessential elements（生物必需元素）C、H、O、N、P、S，
   並解釋它們為何能組成蛋白質、核酸、脂質與醣類。

   Identify the six bioessential elements C, H, O, N, P, and S, and explain why they can form proteins, nucleic acids, lipids, and carbohydrates.
2. 把 chemical bonds（化學鍵）分為 covalent（共價，polar／nonpolar）、
   ionic（離子）與 hydrogen bond（氫鍵），並用 electronegativity（電負度）差異預測鍵的極性與水溶性。

   Classify chemical bonds as covalent (polar/nonpolar), ionic, and hydrogen bonds, and use electronegativity differences to predict bond polarity and water solubility.
3. 應用 Henderson-Hasselbalch equation 處理 buffer（緩衝液）問題，
   包括配製比例、加酸加鹼後的 pH 變化與 buffer capacity（緩衝容量）。

   Apply the Henderson-Hasselbalch equation to buffer problems, including preparation ratios, pH changes after adding acid or base, and buffer capacity.
4. 解釋 water（水）為何是生命溶劑：cohesion（內聚）、high specific
   heat（高比熱）、solvent properties（溶劑性質）與 hydrophobic effect（疏水效應）。

   Explain why water is the solvent of life: cohesion, high specific heat, solvent properties, and the hydrophobic effect.
5. 在生物分子中辨認 functional groups（官能基）：-OH、-COOH、
   -NH2、-SH、-PO4，並預測它們在生理 pH 7.4 下的電荷狀態。

   Identify functional groups in biomolecules — -OH, -COOH, -NH2, -SH, and -PO4 — and predict their charge states at physiological pH 7.4.

一個貫穿全週的工程問題是：人體血液 pH 只容許約 7.35–7.45，偏離 0.3 個單位已可危及生命；但細胞每秒產生大量 CO2 與乳酸。化學如何用弱酸與其共軛鹼把 pH 鎖住？這個問題的答案，就是本週所有閱讀的交匯點。

An engineering question running through the whole week is this: human blood pH is allowed to be only about 7.35–7.45, and a deviation of 0.3 units can already be life-threatening; yet cells produce large amounts of CO2 and lactic acid every second. How does chemistry use a weak acid and its conjugate base to lock the pH in place? The answer to this question is the point where all of this week's reading converges.

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| electronegativity | 電負度 | 原子吸引共用電子對的傾向，Pauling scale |
| polar covalent bond | 極性共價鍵 | 電子偏向電負度較高的一端 |
| hydrogen bond | 氫鍵 | H 連在 O/N/F 上時與孤對電子的弱吸引 |
| hydrophobic effect | 疏水效應 | 非極性基團在水中聚集以釋放有序水分子 |
| functional group | 官能基 | 決定分子反應性與電荷的原子團 |
| acid dissociation constant | 酸解離常數 Ka | 弱酸釋放質子的平衡常數 |
| conjugate base | 共軛鹼 | 弱酸失去質子後剩下的物種 |
| buffer capacity | 緩衝容量 | 使 pH 改變 1 單位所需的強酸／強鹼量 |
| ionic strength | 離子強度 | 溶液中離子濃度與電荷的加權總和 |
| dielectric constant | 介電常數 | 溶劑削弱靜電作用的能力，水約 80 |
| specific heat | 比熱 | 升高 1 g 物質 1 K 所需熱量 |
| zwitterion | 兩性離子 | 同一分子同時帶正、負電荷 |
| isoelectric point | 等電點 pI | 分子淨電荷為零時的 pH |
| activity coefficient | 活度係數 | 校正離子間作用後的有效濃度比例 |
| proton hopping | 質子跳躍 | 質子沿氫鍵網絡接力傳遞的機制 |

## 必讀教材 Required Readings（註解）

### Primary Textbook 主教材

- **Campbell Biology, 11th ed.**（Reece et al., 2017）Chapters 2–4：
  Chapter 2 The Chemical Context of Life 講元素、原子與鍵；Chapter 3 Water and Life 講氫鍵與水的四種性質；Chapter 4 Carbon and the Molecular Diversity of Life 講碳骨架與官能基。讀法：先讀圖再讀文，每幅圖問自己「若把 O 換成 C 會怎樣」。預計 90 分鐘。這是建立直覺的主線，不必背元素週期表細節。

  **Campbell Biology, 11th ed.** by Reece et al. (2017), Chapters 2–4: Chapter 2, The Chemical Context of Life, covers elements, atoms, and bonds; Chapter 3, Water and Life, covers hydrogen bonds and the four properties of water; Chapter 4, Carbon and the Molecular Diversity of Life, covers the carbon skeleton and functional groups. Reading method: read the figures first and then the text, and for each figure ask yourself, "What would happen if O were replaced by C?" Estimated time: 90 minutes. This is the main thread for building intuition; there is no need to memorise details of the periodic table.
- **Lehninger Principles of Biochemistry, 8th ed.**（Nelson & Cox,
  2021）Chapter 1 The Foundations of Biochemistry：把化學放回細胞尺度，特別留意 weak interactions（弱作用力）在水中的能量尺度表（氫鍵約 12–30 kJ/mol、van der Waals 約 0.4–4 kJ/mol、共價鍵約 200–460 kJ/mol）。預計 60 分鐘，重點是能量數量級。

  **Lehninger Principles of Biochemistry, 8th ed.** by Nelson & Cox (2021), Chapter 1, The Foundations of Biochemistry: this puts chemistry back at the cellular scale; pay particular attention to the table of energy scales for weak interactions in water (hydrogen bonds about 12–30 kJ/mol, van der Waals interactions about 0.4–4 kJ/mol, and covalent bonds about 200–460 kJ/mol). Estimated time: 60 minutes; the focus is orders of magnitude of energy.
- **Chemistry: The Central Science, 15th ed.**（Brown et al., 2018）
  Chapters 2、7、8、16：原子結構、週期趨勢、鍵結與酸鹼平衡。這是計算的後盾；Chapter 16 的 buffer 例題要親手重算，不要只看答案。預計 120 分鐘，分兩次讀。

  **Chemistry: The Central Science, 15th ed.** by Brown et al. (2018), Chapters 2, 7, 8, and 16: atomic structure, periodic trends, bonding, and acid–base equilibrium. This is the backbone for calculations; recalculate the buffer worked examples in Chapter 16 by hand rather than merely looking at the answers. Estimated time: 120 minutes, read in two sittings.

### HKU Course Materials 課程材料

- BMED1207 Introductory Chemistry for BME Students（Course Outline,
  HKU）：確認 Quiz 1 範圍與 lab safety 要求，閱讀時對照本頁目標。

  BMED1207 Introductory Chemistry for BME Students (Course Outline, HKU): confirm the scope of Quiz 1 and the lab safety requirements, and check them against the objectives on this page while reading.
- BMED2206 Biological Chemistry for Engineers（Course Outline, HKU）：
  本週的 buffer 計算會直接用在 Lab Report 1，配製前先算比例，不要到實驗室才試錯。

  BMED2206 Biological Chemistry for Engineers (Course Outline, HKU): this week's buffer calculations will be used directly in Lab Report 1, so calculate the ratio before preparation rather than trial-and-error in the laboratory.

### Key Papers 關鍵論文（註解）

1. **Pauling 1932**「The Nature of the Chemical Bond」，
   *Journal of the American Chemical Society* 54(3), 988–1003。
   這是 electronegativity scale 與 resonance（共振）概念的源頭。只需讀懂：電負度差越大，鍵的離子性越強。現代數值中O 為 3.44、N 為 3.04、C 為 2.55、H 為 2.20、S 為 2.58。

   Pauling (1932), "The Nature of the Chemical Bond", *Journal of the American Chemical Society* 54(3), 988–1003. This is the source of the electronegativity scale and the concept of resonance. You only need to understand this: the larger the electronegativity difference, the stronger the ionic character of the bond. In modern values, O is 3.44, N is 3.04, C is 2.55, H is 2.20, and S is 2.58.
2. **Henderson 1908** 提出酸鹼平衡的定量關係，後經
   **Hasselbalch 1917** 改寫成對數形式，即今日的
   Henderson-Hasselbalch equation。原書單列的 Henderson 1928
   *The Fitness of the Environment* 是他把緩衝概念推廣到
   生理與環境的著作，值得看其「環境適合生命」的論證方式，但公式本身應追溯到 1908 與 1917 兩步。

   Henderson (1908) proposed a quantitative relationship for acid–base equilibrium, which Hasselbalch (1917) later rewrote in logarithmic form, giving today's Henderson-Hasselbalch equation. The Henderson (1928) work listed in the original reading list, *The Fitness of the Environment*, is the work in which he extended the buffer concept to physiology and the environment; its way of arguing that the environment is fit for life is worth examining, but the equation itself should be traced back to the two steps of 1908 and 1917.
3. **Singer 1972** 與 **Nicolson 1972**「The Fluid Mosaic Model
   of the Structure of Cell Membranes」，*Science* 175, 720–731。它把本週的 hydrophobic effect 變成細胞膜結構：磷脂雙層約 4 nm 厚，疏水尾向內、親水頭向外，蛋白質如冰山浮其中。讀這篇是為了明白：膜不是牆，而是一層可流動的化學界面。

   Singer (1972) and Nicolson (1972), "The Fluid Mosaic Model of the Structure of Cell Membranes", *Science* 175, 720–731. It turns this week's hydrophobic effect into cell-membrane structure: the phospholipid bilayer is about 4 nm thick, with hydrophobic tails facing inward and hydrophilic heads facing outward, and proteins floating in it like icebergs. The point of reading this paper is to understand that a membrane is not a wall, but a fluid chemical interface.

### Online Resources 線上資源（註解）

- Khan Academy Chemical Bonds：用來快速複習 bond types 與
  electronegativity，適合在讀 Campbell 前熱身 20 分鐘。

  Khan Academy Chemical Bonds: use this to review bond types and electronegativity quickly; it is suitable as a 20-minute warm-up before reading Campbell.
- Khan Academy Acids and Bases：pH、buffers、Henderson-Hasselbalch
  的練習題質量高，做錯的題要寫下錯在概念還是對數運算。

  Khan Academy Acids and Bases: the practice problems on pH, buffers, and Henderson-Hasselbalch are of high quality; for problems you get wrong, write down whether the error was in the concept or in the logarithm calculation.
- MIT OpenCourseWare Chemistry of Biomolecules（MIT 5.07SC
  Biochemistry）：大學程度的補充，挑 weak interactions 一節。

  MIT OpenCourseWare Chemistry of Biomolecules (MIT 5.07SC Biochemistry): a university-level supplement; pick the section on weak interactions.
- Khan Academy Water and Life：氫鍵與水性質的視覺化講解。

  Khan Academy Water and Life: a visual explanation of hydrogen bonds and the properties of water.
- PhET pH Scale（University of Colorado）：互動模擬，
  拖動濃度滑桿觀察 pH 是對數尺度——濃度變 10 倍，pH 只變 1。

  PhET pH Scale (University of Colorado): an interactive simulation; drag the concentration slider and observe that pH is a logarithmic scale — when the concentration changes by a factor of 10, the pH changes by only 1.

### Supplementary Reading 補充閱讀

- **Atkins 2020** 與 Jones 合著 *Chemical Principles: The Quest
  for Insight*, 7th ed.：熱力學角度補充，特別是 Gibbs energy與平衡常數的關係。

  Atkins (2020), co-authored with Jones, *Chemical Principles: The Quest for Insight*, 7th ed.: a supplement from the thermodynamics perspective, especially the relationship between Gibbs energy and the equilibrium constant.
- Cox 與 Lehninger 的 *Principles of Biochemistry*（2021）Chapter 1：
  與主教材 Lehninger 同源，二選一精讀即可，避免重複。

  *Principles of Biochemistry* by Cox and Lehninger (2021), Chapter 1: this shares its origin with the main Lehninger textbook, so read one of the two closely rather than duplicating effort.
- Wikipedia Acid dissociation constant：查 Ka 數值的快速入口，
  但引用進 lab report 前要回查教科書或原始文獻，維基只作索引。

  Wikipedia, Acid dissociation constant: a quick entry point for looking up Ka values, but before citing it in a lab report, check back against a textbook or the original literature; Wikipedia is only an index.

### Pre-Lab Reading 實驗前閱讀

- Laboratory safety guidelines for BMED1207（HKU）：護目鏡、
  實驗袍、廢液分類是硬性要求，進 lab 前讀完並簽署確認。

  Laboratory safety guidelines for BMED1207 (HKU): safety goggles, a lab coat, and waste-liquid classification are hard requirements; finish reading them and sign the acknowledgement before entering the lab.
- Safe handling of acids, bases, and organic solvents：濃酸入水、
  不可水入濃酸；有機溶劑遠離火源；皮膚接觸先沖水 15 分鐘。緩衝液配製常用 HCl 與 NaOH 調 pH，滴加要慢並持續攪拌與量測。

  Safe handling of acids, bases, and organic solvents: add concentrated acid to water, never water to concentrated acid; keep organic solvents away from sources of ignition; if skin comes into contact, rinse with water first for 15 minutes. Buffer preparation often uses HCl and NaOH to adjust pH; add them slowly while stirring and measuring continuously.

## 5 個核心心智模型

### 模型 1：電負度差決定鍵的性格（Pauling 1932）

機制：Pauling 1932 把原子吸引電子的能力量化。電負度差ΔEN 小於約 0.5 多為 nonpolar covalent；0.5–1.7 為 polar covalent；大於約 1.7 離子性佔主導。O–H 的 ΔEN = 3.44 − 2.20 = 1.24，所以水分子有強偶極；C–H 的 ΔEN = 0.35，近乎非極性。BME 應用：設計 hydrogel（水凝膠）或感測器表面時，含 -OH、
-COOH 的表面親水、抗蛋白吸附；含長烷基鏈的表面疏水、
易吸附蛋白質。具體數字：水分子的偶極矩 1.85 D，介電常數約 80（25 °C），這正是它能溶解 NaCl 的原因——靜電作用被削弱約 80 倍。

Mechanism of this mental model: Pauling (1932) quantified an atom's ability to attract electrons. An electronegativity difference ΔEN smaller than about 0.5 is mostly nonpolar covalent; 0.5–1.7 is polar covalent; and above about 1.7 ionic character dominates. For O–H, ΔEN = 3.44 − 2.20 = 1.24, so the water molecule has a strong dipole; for C–H, ΔEN = 0.35, which is nearly nonpolar. BME application: when designing a hydrogel or a sensor surface, surfaces containing -OH and -COOH are hydrophilic and resist protein adsorption, whereas surfaces containing long alkyl chains are hydrophobic and readily adsorb proteins. Specific numbers: the dipole moment of a water molecule is 1.85 D and its dielectric constant is about 80 (25 °C), which is exactly why it can dissolve NaCl — electrostatic interactions are weakened by a factor of about 80.

### 模型 2：弱作用力的集體效應（Lewis 1916；Kauzmann 1959）

機制：Lewis 1916 提出共用電子對的共價鍵圖像；但生物大分子的形狀主要由大量弱作用力決定。單一氫鍵在水中淨貢獻只有約 2–6 kJ/mol（因為要先打斷水–水氫鍵），但 DNA 每個鹼基對有 2–3 條氫鍵，整條鏈疊加後極穩定，同時又容許解旋複製。Kauzmann 1959 指出疏水效應主要來自熵：非極性表面使水分子排列有序，聚集後釋放水分子、熵增加。BME 應用：蛋白質摺疊、藥物與受體結合、細胞膜自組裝都靠這套「弱而多」的邏輯；設計可逆黏附的醫療貼片時，模仿氫鍵陣列比用強共價鍵更可控。具體數字：RT 在 37 °C 約 2.58 kJ/mol，所以低於此的單一作用會被熱運動打散，必須靠數量取勝。

Mechanism of this mental model: Lewis (1916) proposed the picture of a covalent bond as a shared electron pair; but the shapes of biological macromolecules are determined mainly by large numbers of weak interactions. A single hydrogen bond makes a net contribution in water of only about 2–6 kJ/mol (because water–water hydrogen bonds must first be broken), yet each DNA base pair has 2–3 hydrogen bonds, and when the whole chain is stacked up it is extremely stable while still allowing unwinding for replication. Kauzmann (1959) pointed out that the hydrophobic effect comes mainly from entropy: a nonpolar surface makes water molecules arrange in an ordered way, and when such surfaces aggregate, water molecules are released and entropy increases. BME application: protein folding, drug–receptor binding, and cell-membrane self-assembly all rely on this "weak but numerous" logic; when designing a reversibly adhesive medical patch, imitating an array of hydrogen bonds is more controllable than using strong covalent bonds. Specific numbers: RT at 37 °C is about 2.58 kJ/mol, so a single interaction weaker than this will be scattered by thermal motion and must win through numbers.

### 模型 3：酸鹼是質子轉移的平衡（Bronsted 1923；Lowry 1923）

機制：Bronsted 1923 與 Lowry 1923 各自獨立提出：酸是質子供體、鹼是質子受體，反應永遠是兩對 conjugate acid-base之間的質子交接。強弱由 Ka 決定，pKa = −log Ka。醋酸 pKa
4.76、碳酸第一步 pKa 約 6.35（表觀值，含 CO2 水合）、
磷酸第二步 pKa 7.20、銨根 pKa 9.25。BME 應用：藥物分子的 pKa 決定它在胃（pH 約 1.5–2）與血液（pH 7.4）中帶不帶電，帶電者難穿膜、不帶電者易穿膜，這直接影響口服吸收。具體數字：pKa 4.76 的酸在 pH 7.4 時，[A−]/[HA] = 10^2.64 ≈ 437，即 99.8% 已解離。

Mechanism of this mental model: Bronsted (1923) and Lowry (1923) independently proposed that an acid is a proton donor and a base is a proton acceptor, and that a reaction is always a proton handover between two conjugate acid–base pairs. Strength is determined by Ka, with pKa = −log Ka. Acetic acid has pKa 4.76, the first step of carbonic acid has pKa about 6.35 (an apparent value, including CO2 hydration), the second step of phosphoric acid has pKa 7.20, and ammonium has pKa 9.25. BME application: a drug molecule's pKa determines whether it is charged in the stomach (pH about 1.5–2) and in blood (pH 7.4); charged species cross membranes with difficulty and uncharged species cross easily, which directly affects oral absorption. Specific numbers: for an acid with pKa 4.76 at pH 7.4, [A−]/[HA] = 10^2.64 ≈ 437, that is, 99.8% is already dissociated.

### 模型 4：緩衝是「比例鎖定」而非「酸鹼中和」（Henderson 1908；Hasselbalch 1917）

機制：Henderson 1908 的關係經 Hasselbalch 1917 對數化後，pH 只取決於共軛鹼與酸的比例，而非絕對濃度。外加少量強酸只把一小部分 A− 轉回 HA，比例微變，pH 微變。BME 應用：血液靠 bicarbonate buffer（碳酸氫鹽緩衝，24 mM HCO3− 對
1.2 mM CO2，比例 20:1）加肺與腎的調節，把 pH 鎖在 7.4；
細胞培養液、PCR 反應液、pH 感測器校正液都用同一原理。具體數字：0.1 M 醋酸緩衝液在 pH = pKa 時，緩衝容量最大，約 0.058 mol/L 每 pH 單位（見 Deep Dive 3 推導）。

Mechanism of this mental model: after the relationship of Henderson (1908) was put into logarithmic form by Hasselbalch (1917), pH depends only on the ratio of conjugate base to acid, not on the absolute concentration. Adding a small amount of strong acid converts only a small portion of A− back to HA, so the ratio changes slightly and the pH changes slightly. BME application: blood relies on the bicarbonate buffer (24 mM HCO3− against 1.2 mM CO2, a ratio of 20:1), together with regulation by the lungs and kidneys, to lock pH at 7.4; cell culture media, PCR reaction solutions, and pH-sensor calibration solutions all use the same principle. Specific numbers: for a 0.1 M acetate buffer at pH = pKa, buffer capacity is maximal, at about 0.058 mol/L per pH unit (see the derivation in Deep Dive 3).

### 模型 5：碳骨架加官能基等於分子多樣性（Singer 1972 的膜視角延伸）

機制：碳有四個價電子，能與 C、H、O、N、S 形成穩定共價鍵，骨架可長、可分支、可成環；官能基再賦予極性、電荷與反應性。
-OH 使分子親水、-COOH 在 pH 7.4 帶負電、-NH2 多帶正電、
-SH 可形成 disulfide bond（二硫鍵）鎖定蛋白構象、-PO4
帶負電並能傳遞能量（ATP 水解約釋放 30.5 kJ/mol 標準自由能）。Singer 1972 的流體鑲嵌模型正是這套邏輯的極致：同一磷脂分子一端親水、一端疏水，於是自組裝成膜。BME 應用：liposome（脂質體）藥物載體、人工膜、組織工程支架的表面化學，全部是「骨架加官能基」的工程化。

Mechanism of this mental model: carbon has four valence electrons and can form stable covalent bonds with C, H, O, N, and S; its skeleton can be long, branched, or cyclic, and functional groups then confer polarity, charge, and reactivity. -OH makes a molecule hydrophilic, -COOH carries a negative charge at pH 7.4, -NH2 mostly carries a positive charge, -SH can form a disulfide bond that locks a protein conformation, and -PO4 carries a negative charge and can transfer energy (ATP hydrolysis releases about 30.5 kJ/mol of standard free energy). The fluid mosaic model of Singer (1972) is precisely the ultimate expression of this logic: one end of the same phospholipid molecule is hydrophilic and the other is hydrophobic, so it self-assembles into a membrane. BME application: liposome drug carriers, artificial membranes, and the surface chemistry of tissue-engineering scaffolds are all engineering versions of "skeleton plus functional groups".

```mermaid
mindmap
  root((Week 1 Chemistry))
    Bonds
      Electronegativity
      Polar covalent
      Hydrogen bond
    Water
      Cohesion
      Solvent
      Hydrophobic effect
    Acid base
      Ka and pKa
      Buffers
      Blood pH 7.4
    Carbon
      Functional groups
      Membranes
      Drug delivery
```

## 3 個根本分歧

### 分歧 1：疏水效應是熵驅動還是焓驅動？

熵派（Kauzmann 1959 的傳統）最強論證：非極性溶質溶入水時ΔH 小、ΔS 大幅為負，溫度升高溶解度變化符合熵主導；蛋白質摺疊釋放有序水，熵增是主要驅動力。焓派（以Tanford 1973 等人的量熱分析為代表）最強論證：小尺度非極性表面周圍的水氫鍵並未斷裂而是重排，焓與熱容變化不可忽略，大尺度疏水表面則出現 dewetting（去濕）行為。含義：設計抗污塗層或蛋白質穩定劑時，不能只用一個 ΔG 數字，要分清溶質尺度；奈米尺度的 BME 器件表面行為與小分子不同。

In this fundamental disagreement, the strongest argument of the entropy camp (the tradition of Kauzmann (1959)) is: when a nonpolar solute dissolves in water, ΔH is small and ΔS is strongly negative, and the change in solubility with rising temperature is consistent with entropy dominance; protein folding releases ordered water, and the entropy increase is the main driving force. The strongest argument of the enthalpy camp (represented by the calorimetric analyses of Tanford (1973) and others) is: the hydrogen bonds of water around a small-scale nonpolar surface are not broken but rearranged, enthalpy and heat-capacity changes cannot be ignored, and large-scale hydrophobic surfaces show dewetting behaviour. Implication: when designing antifouling coatings or protein stabilisers, you cannot use a single ΔG number alone; you must distinguish solute scale, because the surface behaviour of nanoscale BME devices differs from that of small molecules.

### 分歧 2：pH 該用濃度還是活度定義？

濃度派最強論證：教學與稀溶液中 [H+] 足夠，計算簡單，PhET 與 Khan Academy 的練習都用濃度。活度派最強論證：生理液體離子強度約 0.15 M，活度係數 γ 約 0.75–0.83，Debye 1923 與 Huckel 1923 的理論顯示有效濃度明顯低於名義濃度；pH 電極量到的本來就是活度。含義：lab report若用濃度算 pH 而電極讀數差 0.05–0.1，未必是操作錯誤，可能是活度校正；臨床血氣分析必須用活度定義。

In this fundamental disagreement, the strongest argument of the concentration camp is: in teaching and in dilute solutions, [H+] is sufficient and the calculations are simple, and the exercises in PhET and Khan Academy all use concentration. The strongest argument of the activity camp is: the ionic strength of physiological fluids is about 0.15 M and the activity coefficient γ is about 0.75–0.83, and the theory of Debye (1923) and Huckel (1923) shows that the effective concentration is markedly lower than the nominal concentration; what a pH electrode measures is activity in the first place. Implication: if a lab report calculates pH from concentration and the electrode reading differs by 0.05–0.1, it is not necessarily an operational error but may be an activity correction; clinical blood-gas analysis must use the activity definition.

### 分歧 3：鍵的「離子性百分比」是真實物理量還是教學模型？

模型派最強論證：Pauling 1932 的 ΔEN 與離子性經驗公式能快速預測溶解度與反應性，工程上夠用。批判派最強論證：Mulliken 1934 與 Allred 1961 提出不同電負度尺度，數值互不一致；量子化學顯示電子密度是連續分佈，「50% 離子性」沒有可直接量測的對應物。含義：用 ΔEN 做材料選型的初篩可以，但寫進設計報告時應說明它是經驗指標，關鍵界面（如電極–組織界面）要用實測接觸角或 zeta potential 驗證。

In this fundamental disagreement, the strongest argument of the model camp is: the ΔEN and empirical ionic-character formula of Pauling (1932) can rapidly predict solubility and reactivity, which is good enough for engineering. The strongest argument of the critical camp is: Mulliken (1934) and Allred (1961) proposed different electronegativity scales whose values are mutually inconsistent, and quantum chemistry shows that electron density is a continuous distribution, so "50% ionic character" has no directly measurable counterpart. Implication: using ΔEN for preliminary screening in materials selection is acceptable, but when writing it into a design report you should state that it is an empirical indicator, and key interfaces (such as an electrode–tissue interface) should be verified with measured contact angles or zeta potential.

```mermaid
flowchart TD
  A[Week 1 concept] --> B{Question type}
  B --> C[Bond polarity]
  B --> D[Buffer pH]
  B --> E[Water behaviour]
  C --> F[Check delta EN]
  D --> G[Check ratio and pKa]
  E --> H[Check hydrogen bonds]
  F --> I[Predict solubility]
  G --> J[Predict pH shift]
  H --> K[Predict assembly]
```

## 10 個深度問題

1. 為何氫鍵在真空中約 20 kJ/mol，在水中淨貢獻卻小得多，
   但 DNA 仍靠它維持鹼基配對特異性？

   Why is a hydrogen bond about 20 kJ/mol in a vacuum, yet its net contribution in water is much smaller, while DNA still relies on it to maintain base-pairing specificity?
2. 血液 bicarbonate 緩衝的 pKa 約 6.1，離 pH 7.4 很遠，
   為何仍是人體最重要的緩衝系統？

   The pKa of the blood bicarbonate buffer is about 6.1, far from pH 7.4, so why is it still the body's most important buffer system?
3. 把 0.1 M 醋酸緩衝液稀釋 10 倍，pH 近乎不變，
   但緩衝容量如何變？這對細胞培養液配製有何含義？

   If a 0.1 M acetate buffer is diluted tenfold, the pH hardly changes, but how does the buffer capacity change? What does this imply for preparing cell culture media?
4. 一個 pKa 8.0 的弱鹼藥物，在胃液 pH 2 與血液 pH 7.4
   的帶電比例各是多少？哪一處較易穿膜？

   For a weak-base drug with pKa 8.0, what are its charged fractions in gastric fluid at pH 2 and in blood at pH 7.4, respectively? At which site does it cross membranes more easily?
5. 為何 NaCl 在水中溶解而在油中不溶？用介電常數與
   Coulomb 定律定量說明。

   Why does NaCl dissolve in water but not in oil? Explain quantitatively using the dielectric constant and Coulomb's law.
6. 水的比熱 4.18 J/g·K 為何遠高於乙醇的約 2.44 J/g·K？
   這如何保護人體免於溫度劇變？

   Why is the specific heat of water, 4.18 J/g·K, far higher than that of ethanol, about 2.44 J/g·K? How does this protect the human body from abrupt temperature changes?
7. 胺基酸在 pH 7.4 多以 zwitterion 存在，這如何同時
   解釋它的高水溶性與蛋白質的等電點沉澱？

   Amino acids exist mostly as zwitterions at pH 7.4; how does this simultaneously explain their high water solubility and the isoelectric precipitation of proteins?
8. Grotthuss 1806 提出的質子跳躍機制，為何使 H+ 在水中
   的遷移率遠高於 Na+？對 pH 感測器反應速度有何意義？

   Why does the proton-hopping mechanism proposed by Grotthuss (1806) make the mobility of H+ in water far higher than that of Na+? What does this mean for the response speed of pH sensors?
9. 二硫鍵（-S-S-）與氫鍵在蛋白質結構中的角色有何不同？
   為何胰島素需要二硫鍵而非只靠氫鍵？

   How do the roles of disulfide bonds (-S-S-) and hydrogen bonds differ in protein structure? Why does insulin need disulfide bonds rather than relying only on hydrogen bonds?
10. 若把細胞膜磷脂的疏水尾換成親水基團，膜還能存在嗎？
    從 Singer 1972 模型出發，預測 liposome 藥物載體的失效模式。

   If the hydrophobic tails of membrane phospholipids were replaced with hydrophilic groups, could the membrane still exist? Starting from the model of Singer (1972), predict the failure modes of a liposome drug carrier.

## Deep Dive 1：電負度、偶極與溶解度 Electronegativity and Solubility

中文講解：溶解的本質是「新作用力能否補償舊作用力」。NaCl 晶格能約 786 kJ/mol，水合能 Na+ 約 −405 kJ/mol、Cl− 約 −363 kJ/mol，合計約 −768 kJ/mol，與晶格能接近，再加上熵增，於是溶解。油的介電常數約 2–3，無法削弱離子間吸引，也無法提供水合作用，所以鹽不溶於油。

Explanation: the essence of dissolution is "whether new interactions can compensate for the old ones". The lattice energy of NaCl is about 786 kJ/mol, the hydration energy of Na+ is about −405 kJ/mol and that of Cl− about −363 kJ/mol, totalling about −768 kJ/mol, close to the lattice energy, and with the additional entropy increase it therefore dissolves. Oil has a dielectric constant of about 2–3, so it can neither weaken the attraction between ions nor provide hydration, and salt therefore does not dissolve in oil.

English: Coulomb attraction scales as 1/(εr). Water with ε ≈ 80 weakens ion-ion attraction roughly eightyfold, which is why salts dissociate in water but not in oil.

$$
F = \frac{1}{4\pi\varepsilon_0\varepsilon_r}\cdot\frac{q_1 q_2}{r^2}
$$

變量定義：F 為靜電力（N），q1、q2 為電荷（C），r 為距離（m），ε0 為真空介電常數，εr 為相對介電常數（水約 80、油約 2）。數值例：兩個單位電荷相距 0.3 nm，在真空中 F 約 2.6 nN；在水中除以 80，約 0.032 nN，已與熱運動同量級，離子可分離；在油中只除以 2，約 1.3 nN，離子對保持結合。

Variable definitions: F is the electrostatic force (N), q1 and q2 are the charges (C), r is the distance (m), ε0 is the permittivity of free space, and εr is the relative permittivity (about 80 for water and about 2 for oil). Numerical example: two unit charges 0.3 nm apart have F of about 2.6 nN in a vacuum; in water this is divided by 80, giving about 0.032 nN, already of the same order as thermal motion, so the ions can separate; in oil it is divided by only 2, giving about 1.3 nN, so the ion pair stays bound.

真實案例：BME 的離子選擇電極與 hydrogel 感測器都利用介電環境差異；植入式葡萄糖感測器的膜材若太疏水，離子傳輸受阻，訊號會漂移。

Real case: BME ion-selective electrodes and hydrogel sensors both exploit differences in dielectric environment; if the membrane material of an implantable glucose sensor is too hydrophobic, ion transport is obstructed and the signal drifts.

```mermaid
graph LR
  A[NaCl crystal] --> B[Water dipoles orient]
  B --> C[Hydration shells form]
  C --> D[Ions separated]
  A --> E[Oil low dielectric]
  E --> F[Ions stay paired]
```

## Deep Dive 2：水的氫鍵網絡與熱性質 Water and Hydrogen Bonding

中文講解：每個水分子最多形成 4 條氫鍵（2 供、2 受），液態水中平均約 3.4 條。加熱時先要扭曲或打斷氫鍵，能量被「存」進網絡而非只提高動能，所以比熱高達
4.18 J/g·K。蒸發要打斷幾乎全部氫鍵，汽化熱約
2260 J/g，是汗液散熱高效的原因：蒸發 1 L 汗約帶走2260 kJ，足以冷卻 70 kg 人體約 9 K（若無其他熱交換）。

Explanation: each water molecule can form at most 4 hydrogen bonds (2 as donor and 2 as acceptor), and in liquid water the average is about 3.4. On heating, hydrogen bonds must first be twisted or broken, so energy is "stored" in the network rather than only raising kinetic energy, and the specific heat is therefore as high as 4.18 J/g·K. Evaporation must break almost all hydrogen bonds, and the heat of vaporisation is about 2260 J/g, which is why sweating dissipates heat so efficiently: evaporating 1 L of sweat carries away about 2260 kJ, enough to cool a 70 kg human body by about 9 K (if there were no other heat exchange).

English: The hydrogen-bond network acts as an energy buffer. Heat first bends and breaks bonds, so temperature rises slowly; this stabilises body temperature and oceans.

$$
q = m c \Delta T
$$

變量定義：q 為熱量（J），m 為質量（g），c 為比熱（J/g·K），ΔT 為溫度變化（K）。數值例：70 kg 人體以水計，運動產生300 W 廢熱 10 分鐘共 180 kJ，若無散熱 ΔT = 180000 / (70000 × 4.18) ≈ 0.62 K。實際靠出汗與血流把熱帶走，這正是運動生理與穿戴式溫度感測的物理基礎。

Variable definitions: q is heat (J), m is mass (g), c is specific heat (J/g·K), and ΔT is the temperature change (K). Numerical example: treating a 70 kg human body as water, exercise producing 300 W of waste heat for 10 minutes gives 180 kJ in total, and with no heat dissipation ΔT = 180000 / (70000 × 4.18) ≈ 0.62 K. In reality, sweating and blood flow carry the heat away, and this is precisely the physical basis of exercise physiology and wearable temperature sensing.

真實案例：新生兒保溫箱、透析液加熱、冷凍保存細胞（cryopreservation）都要精算水的熱性質；冰的密度
0.917 g/mL 小於水，使湖面結冰浮起、保護水下生物，
也提醒我們冷凍組織時冰晶膨脹會刺破細胞膜。

Real case: neonatal incubators, dialysis-fluid heating, and cryopreservation of cells all require precise calculation of water's thermal properties; ice has a density of 0.917 g/mL, less than water, so lake surfaces freeze and float, protecting aquatic life below, and this also reminds us that when tissue is frozen, expanding ice crystals can puncture cell membranes.

```mermaid
sequenceDiagram
  participant Body
  participant Sweat
  participant Air
  Body->>Sweat: heat produced by exercise
  Sweat->>Air: water evaporates
  Air-->>Body: heat carried away
  Body->>Body: temperature stabilised
```

## Deep Dive 3：Ka、Henderson-Hasselbalch 與緩衝容量 Buffers

中文講解：弱酸 HA ⇌ H+ + A− 的平衡常數 Ka 決定 pKa。取對數整理即得 Henderson-Hasselbalch equation：pH 由比例決定。緩衝容量 β 在 pH = pKa 時最大，且正比於總濃度 C。配製緩衝液的工程流程是：先選 pKa 接近目標 pH 的酸，再算比例，最後用 pH 電極微調。

Explanation: the equilibrium constant Ka of the weak acid HA ⇌ H+ + A− determines pKa. Taking logarithms and rearranging gives the Henderson-Hasselbalch equation: pH is determined by the ratio. Buffer capacity β is maximal at pH = pKa and is proportional to the total concentration C. The engineering procedure for preparing a buffer is: first choose an acid whose pKa is close to the target pH, then calculate the ratio, and finally fine-tune with a pH electrode.

English: Choose a buffer whose pKa is within one unit of the target pH, set the ratio, then verify with an electrode. Capacity rises with total concentration, not with ratio alone.

$$
K_a = \frac{[H^+][A^-]}{[HA]}, \qquad pH = pK_a + \log\frac{[A^-]}{[HA]}
$$

$$
\beta = 2.303\,C\,\frac{K_a[H^+]}{(K_a+[H^+])^2}
$$

變量定義：Ka 為酸解離常數，[H+]、[A−]、[HA] 為濃度（mol/L），β 為緩衝容量（mol/L 每 pH 單位），C 為緩衝總濃度。數值例：醋酸 pKa 4.76，要配 pH 5.06 的緩衝液，比例 [A−]/[HA] = 10^(5.06−4.76) = 10^0.30 ≈ 2.0。若總濃度 0.1 M，則 A− 約 0.067 M、HA 約 0.033 M。在 pH = pKa 時 β = 2.303 × 0.1 / 4 ≈ 0.058 mol/L/pH，即加入 0.0058 mol/L 強酸只令 pH 下降約 0.1。

Variable definitions: Ka is the acid dissociation constant, [H+], [A−], and [HA] are concentrations (mol/L), β is buffer capacity (mol/L per pH unit), and C is the total buffer concentration. Numerical example: acetic acid has pKa 4.76, and to prepare a buffer at pH 5.06 the ratio [A−]/[HA] = 10^(5.06−4.76) = 10^0.30 ≈ 2.0. If the total concentration is 0.1 M, then A− is about 0.067 M and HA about 0.033 M. At pH = pKa, β = 2.303 × 0.1 / 4 ≈ 0.058 mol/L/pH, that is, adding 0.0058 mol/L of strong acid lowers the pH by only about 0.1.

真實案例：BMED2206 Lab Report 1 配 phosphate buffer（pKa2 7.20）作 pH 7.4 培養液：比例 = 10^0.20 ≈ 1.58，即 HPO4^2− 與 H2PO4− 約 61:39。血液 bicarbonate 系統比例 20:1 看似偏離最佳點，但肺可排出 CO2、腎可回收HCO3−，開放系統使它有效容量遠超封閉試管的計算。

Real case: in BMED2206 Lab Report 1, a phosphate buffer (pKa2 7.20) is prepared as a pH 7.4 culture medium: the ratio = 10^0.20 ≈ 1.58, that is, HPO4^2− and H2PO4− are about 61:39. The blood bicarbonate system, with a ratio of 20:1, looks as if it deviates from the optimum, but the lungs can expel CO2 and the kidneys can reclaim HCO3−, and this open system makes its effective capacity far exceed the calculation for a closed test tube.

## Deep Dive 4：官能基、電荷與藥物穿膜 Functional Groups and Drugs

中文講解：官能基的電荷狀態隨 pH 改變。-COOH（pKa 約 4–5）在 pH 7.4 帶負電；-NH2 的共軛酸 -NH3+（pKa 約 9–10）在 pH 7.4 多帶正電；-SH（pKa 約 8.3）多不帶電但可氧化成二硫鍵；-PO4 在生理 pH 帶 1–2 個負電。不帶電物種較易穿過脂質膜，帶電物種水溶性高但被膜阻擋——這是藥物設計的核心權衡（trade-off）。

Explanation: the charge state of a functional group changes with pH. -COOH (pKa about 4–5) carries a negative charge at pH 7.4; the conjugate acid of -NH2, -NH3+ (pKa about 9–10), mostly carries a positive charge at pH 7.4; -SH (pKa about 8.3) is mostly uncharged but can be oxidised into a disulfide bond; and -PO4 carries 1–2 negative charges at physiological pH. Uncharged species cross lipid membranes more easily, whereas charged species are highly water-soluble but blocked by membranes — this is the core trade-off in drug design.

English: Ionisation controls membrane crossing. The neutral form partitions into lipid; the charged form stays in water. pKa and local pH set the balance.

$$
f_{HA} = \frac{1}{1 + 10^{pH - pK_a}}
$$

變量定義：f_HA 為弱酸以不帶電 HA 形式存在的分率，pH 為環境酸鹼度，pKa 為該酸的解離常數負對數。數值例：阿士匹靈（aspirin）pKa 約 3.5，在胃液 pH 2：f_HA = 1/(1+10^(−1.5)) ≈ 0.97，97% 不帶電，易被胃壁吸收；在血液 pH 7.4：f_HA = 1/(1+10^3.9) ≈ 0.00013，幾乎全帶電而留在血中。這解釋了弱酸藥物在胃吸收、弱鹼藥物（如部分局部麻醉藥，pKa 約 8）在小腸吸收的規律。

Variable definitions: f_HA is the fraction of a weak acid present in the uncharged HA form, pH is the acidity of the environment, and pKa is the negative logarithm of that acid's dissociation constant. Numerical example: aspirin has pKa about 3.5; in gastric fluid at pH 2, f_HA = 1/(1+10^(−1.5)) ≈ 0.97, so 97% is uncharged and is readily absorbed by the stomach wall; in blood at pH 7.4, f_HA = 1/(1+10^3.9) ≈ 0.00013, so almost all of it is charged and stays in the blood. This explains the pattern that weak-acid drugs are absorbed in the stomach and weak-base drugs (such as some local anaesthetics, with pKa about 8) are absorbed in the small intestine.

真實案例：離子捕捉（ion trapping）可被利用或成為風險：酸中毒時弱鹼藥物更易進入細胞；設計口服藥與經皮貼片時，工程師用 pKa 調整吸收部位與速度。

Real case: ion trapping can be exploited or can become a risk: in acidosis, weak-base drugs enter cells more easily; when designing oral drugs and transdermal patches, engineers use pKa to adjust the site and rate of absorption.

```mermaid
stateDiagram-v2
  [*] --> Neutral
  Neutral --> Charged: pH rises above pKa
  Charged --> Neutral: pH falls below pKa
  Neutral --> Membrane: crosses lipid bilayer
  Charged --> Water: stays dissolved
```

## Deep Dive 5：流體鑲嵌膜與自組裝 Fluid Mosaic and Self-Assembly

中文講解：Singer 1972 與 Nicolson 1972 的模型把磷脂看成雙親分子（amphiphile）：磷酸頭親水、脂肪酸尾疏水。在水中它們自發排成雙層，尾對尾避水、頭朝水，厚度約4 nm。膜蛋白靠疏水跨膜段錨定，側向可擴散，擴散係數約 1 µm²/s 量級（脂質更快）。這不是外力組裝，而是疏水效應的熵驅動自組裝，Tanford 1973 的疏水作用分析為其提供了定量基礎。

Explanation: the model of Singer (1972) and Nicolson (1972) treats phospholipids as amphiphiles: the phosphate head is hydrophilic and the fatty-acid tails are hydrophobic. In water they spontaneously arrange into a bilayer, tails against tails avoiding water and heads facing the water, with a thickness of about 4 nm. Membrane proteins are anchored by hydrophobic transmembrane segments and can diffuse laterally, with a diffusion coefficient of the order of 1 µm²/s (lipids are faster). This is not assembly by an external force, but entropy-driven self-assembly from the hydrophobic effect, and the hydrophobic-interaction analysis of Tanford (1973) provided its quantitative basis.

English: Amphiphiles self-assemble because burying hydrophobic tails releases ordered water. The bilayer is fluid, self-sealing, and selectively permeable.

$$
\Delta G = \Delta H - T\Delta S
$$

變量定義：ΔG 為 Gibbs 自由能變化（kJ/mol），ΔH 為焓變，T 為絕對溫度（K），ΔS 為熵變（kJ/mol·K）。數值例：把一條 CH2 基團從水移到疏水核心，ΔG 約 −3 kJ/mol；一條 16 碳脂肪酸尾約 −48 kJ/mol，兩條尾近 −96 kJ/mol，遠超 RT 約 2.58 kJ/mol，所以雙層極穩定；但單個脂質側向移動只需小能量，膜因此保持流動。

Variable definitions: ΔG is the change in Gibbs free energy (kJ/mol), ΔH is the enthalpy change, T is the absolute temperature (K), and ΔS is the entropy change (kJ/mol·K). Numerical example: moving one CH2 group from water into a hydrophobic core gives ΔG of about −3 kJ/mol; a 16-carbon fatty-acid tail gives about −48 kJ/mol, and two tails nearly −96 kJ/mol, far exceeding RT of about 2.58 kJ/mol, so the bilayer is extremely stable; but lateral movement of a single lipid requires only a small amount of energy, so the membrane remains fluid.

真實案例：liposome 藥物載體、mRNA 疫苗的 lipid nanoparticle（脂質奈米粒子）、人工皮膚與透析膜，都是流體鑲嵌邏輯的工程版本。失效模式也相同：溫度過低膜變凝膠相、通透性異常；膽固醇含量改變流動性；氧化損傷脂肪酸尾會令膜漏。

Real case: liposome drug carriers, the lipid nanoparticles of mRNA vaccines, artificial skin, and dialysis membranes are all engineering versions of the fluid mosaic logic. Their failure modes are the same: at too low a temperature the membrane enters a gel phase and permeability becomes abnormal; changes in cholesterol content alter fluidity; and oxidative damage to fatty-acid tails makes the membrane leak.

```mermaid
classDiagram
  class Phospholipid {
    +hydrophilic head
    +hydrophobic tails
  }
  class Bilayer {
    +thickness 4 nm
    +fluid lateral diffusion
  }
  class MembraneProtein {
    +hydrophobic span
    +transport function
  }
  Phospholipid --> Bilayer : self assembles
  MembraneProtein --> Bilayer : embedded in
```

## 詳解 1：氫鍵在水中的淨貢獻與 DNA 特異性

形成一條 DNA 鹼基間氫鍵前，必須先打斷鹼基與水、以及水與水之間的氫鍵。真空氫鍵約 20 kJ/mol，但淨交換只賺約 2–6 kJ/mol。DNA 穩定主要靠鹼基堆疊（base stacking，疏水與 van der Waals 作用），氫鍵的真正角色是特異性：A–T 兩條、G–C 三條，幾何不合就配不上。定量看：每個鹼基對淨穩定約 −5 至 −10 kJ/mol，1000 個鹼基對即 −5000 kJ/mol 量級，足以穩定；解旋時酶逐段打開，不必一次付清。這正是「弱而多、可逆而特異」的設計，PCR 的退火溫度控制也利用此平衡。

Before a hydrogen bond between DNA bases can form, the hydrogen bonds between the bases and water, and between water molecules themselves, must first be broken. A hydrogen bond in a vacuum is about 20 kJ/mol, but the net exchange gains only about 2–6 kJ/mol. DNA stability comes mainly from base stacking (hydrophobic and van der Waals interactions), and the true role of hydrogen bonds is specificity: A–T has two and G–C has three, and if the geometry does not fit, they cannot pair. Quantitatively, the net stabilisation per base pair is about −5 to −10 kJ/mol, and 1000 base pairs amount to the order of −5000 kJ/mol, which is enough for stability; during unwinding, enzymes open it section by section rather than paying the whole cost at once. This is precisely the design of being "weak but numerous, reversible yet specific", and control of the annealing temperature in PCR also exploits this equilibrium.

## 詳解 2：Bicarbonate 緩衝為何有效

封閉系統中，pKa 6.1 的緩衝在 pH 7.4 的容量確實偏低。但人體是開放系統：CO2 可由肺排出，HCO3− 可由腎調節。血液中 [HCO3−] 約 24 mM、溶解 CO2 約 1.2 mM，比例20:1，log 20 = 1.30，pH = 6.1 + 1.30 = 7.40，正好。運動產生乳酸時，H+ + HCO3− → CO2 + H2O，CO2 被呼出，比例得以維持。換言之，肺與腎把緩衝的「廢物」移走，使 Le Chatelier 平衡持續右移。工程類比：感測器若有持續排廢的流道，表觀容量遠大於靜態體積的計算。

In a closed system, the capacity of a buffer with pKa 6.1 at pH 7.4 is indeed rather low. But the human body is an open system: CO2 can be expelled by the lungs and HCO3− can be regulated by the kidneys. In blood, [HCO3−] is about 24 mM and dissolved CO2 about 1.2 mM, a ratio of 20:1; log 20 = 1.30, so pH = 6.1 + 1.30 = 7.40, exactly right. When exercise produces lactic acid, H+ + HCO3− → CO2 + H2O, and the CO2 is exhaled, so the ratio is maintained. In other words, the lungs and kidneys remove the buffer's "waste", keeping the Le Chatelier equilibrium shifting continuously to the right. Engineering analogy: if a sensor has a flow channel that continuously discharges waste, its apparent capacity is far greater than the calculation based on static volume.

## 詳解 3：稀釋對 pH 與緩衝容量的不同影響

pH 由比例決定，稀釋 10 倍時 [A−] 與 [HA] 同步縮小，比例不變，pH 近乎不變（極稀時水自解離才介入）。但 β 正比於總濃度 C：0.1 M 時 βmax 約 0.058，稀釋至 0.01 M 時 βmax 約 0.0058 mol/L/pH。加入同樣 0.005 mol/L 強酸，前者 pH 變約 0.09，後者變約 0.9。含義：細胞培養液不能為省試劑任意稀釋緩衝成分；細胞代謝產酸是固定通量，容量不足時 pH會在數小時內漂移，實驗結果隨之失真。配液記錄要寫總濃度，不只寫 pH。

pH is determined by the ratio, and on tenfold dilution [A−] and [HA] shrink in step, so the ratio does not change and the pH hardly changes (only at extreme dilution does the self-dissociation of water come into play). But β is proportional to the total concentration C: at 0.1 M, βmax is about 0.058, and diluted to 0.01 M, βmax is about 0.0058 mol/L/pH. Adding the same 0.005 mol/L of strong acid changes the pH of the former by about 0.09 and that of the latter by about 0.9. Implication: cell culture media cannot have their buffer components diluted arbitrarily to save reagents; cellular metabolism produces acid at a fixed flux, and with insufficient capacity the pH drifts within a few hours and the experimental results are distorted accordingly. Preparation records must state the total concentration, not only the pH.

## 詳解 4：弱鹼藥物的帶電比例

弱鹼 B 的共軛酸 BH+ 的 pKa 為 8.0。帶電分率f_BH+ = 1/(1+10^(pH−pKa))。胃液 pH 2：f = 1/(1+10^(−6)) ≈ 1.000，幾乎全帶電，留在胃液中難穿膜。血液 pH 7.4：f = 1/(1+10^(−0.6)) ≈ 0.80，80% 帶電、20% 不帶電；不帶電部分穿膜後，平衡再補充，於是總量可持續吸收。小腸 pH 約 6–7.5 且表面積巨大，是弱鹼藥物主要吸收部位。設計含義：把 pKa 從8 調到 7，血液中不帶電分率升至約 72%，穿膜更快，但水溶性與毒性也要重新評估。

The pKa of the conjugate acid BH+ of the weak base B is 8.0. The charged fraction is f_BH+ = 1/(1+10^(pH−pKa)). In gastric fluid at pH 2: f = 1/(1+10^(−6)) ≈ 1.000, so almost all of it is charged, stays in the gastric fluid, and crosses membranes with difficulty. In blood at pH 7.4: f = 1/(1+10^(−0.6)) ≈ 0.80, so 80% is charged and 20% is uncharged; after the uncharged portion crosses the membrane, the equilibrium replenishes it, so the total amount can continue to be absorbed. The small intestine, at pH about 6–7.5 with an enormous surface area, is the main absorption site for weak-base drugs. Design implication: lowering the pKa from 8 to 7 raises the uncharged fraction in blood to about 72% and speeds membrane crossing, but water solubility and toxicity must also be reassessed.

## 詳解 5：介電常數與鹽的溶解

Coulomb 力與 εr 成反比：水 εr 約 80，油約 2–3，同一對離子在油中的吸引力約為水中的 27–40 倍。再看能量帳：NaCl 晶格能約 +786 kJ/mol（拆開要付），水合能合計約 −768 kJ/mol（形成水合殼回收），淨焓約 +18 kJ/mol 略不利，但溶解熵增使 ΔG 為負，於是可溶，溶解度約 360 g/L。在油中沒有水合回收，ΔG 大幅為正，鹽不溶。BME 含義：植入物表面的鹽析、感測膜的離子通透、透析液配製，都要先問介電環境，再問濃度。

The Coulomb force is inversely proportional to εr: water has εr of about 80 and oil about 2–3, so the attraction of the same pair of ions in oil is about 27–40 times that in water. Next, look at the energy account: the lattice energy of NaCl is about +786 kJ/mol (the cost of pulling it apart), the total hydration energy is about −768 kJ/mol (recovered by forming hydration shells), and the net enthalpy is about +18 kJ/mol, slightly unfavourable, but the entropy increase on dissolution makes ΔG negative, so it is soluble, with a solubility of about 360 g/L. In oil there is no hydration recovery, ΔG is strongly positive, and salt does not dissolve. BME implication: for salt precipitation on implant surfaces, ion permeability of sensing membranes, and preparation of dialysis fluid, always ask about the dielectric environment first and the concentration second.

## 詳解 6：水的比熱與體溫穩定

乙醇分子間也有氫鍵，但每分子只有一個 -OH，網絡連通性低；水每分子可形成 4 條氫鍵，網絡三維連通。加熱水的能量大量用於扭曲氫鍵角度與打斷部分鍵，動能（溫度）上升較慢，比熱 4.18 對乙醇 2.44 J/g·K。人體約 60% 是水，70 kg 人熱容約 70 × 3.5 ≈ 245 kJ/K（以組織平均比熱計）。發燒升 1 K 需多存約 245 kJ，這解釋了發燒時寒顫產熱要持續一段時間，也說明穿戴溫度感測器量到的是被大熱容平滑過的訊號，不能期望秒級反映代謝變化。

Ethanol also has hydrogen bonds between its molecules, but each molecule has only one -OH, so network connectivity is low; each water molecule can form 4 hydrogen bonds, and the network is connected in three dimensions. Much of the energy used to heat water goes into twisting hydrogen-bond angles and breaking some bonds, so kinetic energy (temperature) rises more slowly: a specific heat of 4.18 versus ethanol's 2.44 J/g·K. The human body is about 60% water, and the heat capacity of a 70 kg person is about 70 × 3.5 ≈ 245 kJ/K (using the average specific heat of tissue). Raising the temperature by 1 K in a fever requires storing about 245 kJ more, which explains why shivering to produce heat during a fever must continue for a period of time, and also shows that what a wearable temperature sensor measures is a signal smoothed by a large heat capacity, so it cannot be expected to reflect metabolic changes on a timescale of seconds.

## 詳解 7：Zwitterion 與等電點

胺基酸的 -COOH（pKa 約 2.3）在 pH 7.4 已去質子化帶 −1，-NH3+（pKa 約 9.6）仍帶 +1，淨電荷 0，但分子同時有正負電荷，即 zwitterion。它與水的作用強，水溶性高。當 pH 降至等電點 pI（甘氨酸約 5.97，為兩個 pKa 的平均）附近，分子間淨排斥最小，最易聚集沉澱；蛋白質在 pI 時溶解度最低。工程應用：等電聚焦電泳（isoelectric focusing）利用此原理分離蛋白；透析與蛋白純化要避開 pI 以防沉澱堵塞膜孔。

The -COOH of an amino acid (pKa about 2.3) is already deprotonated and carries −1 at pH 7.4, while -NH3+ (pKa about 9.6) still carries +1, so the net charge is 0, but the molecule has both positive and negative charges at once, that is, it is a zwitterion. It interacts strongly with water and has high water solubility. When the pH falls near the isoelectric point pI (about 5.97 for glycine, the average of the two pKa values), net repulsion between molecules is minimal and they aggregate and precipitate most easily; a protein's solubility is lowest at its pI. Engineering applications: isoelectric focusing uses this principle to separate proteins, and dialysis and protein purification must avoid the pI to prevent precipitation from clogging membrane pores.

## 詳解 8：質子跳躍與感測速度

Grotthuss 1806 提出質子沿氫鍵網絡接力：H3O+ 把質子交給鄰近水分子，自己變回 H2O，電荷移動了，原子卻沒有長途遷移。結果 H+ 極限遷移率約
36.3 × 10^−8 m²/V·s，約為 Na+（5.2 × 10^−8）的 7 倍；
Eigen 1964 的研究進一步描繪了質子水合結構的動力學。對 pH 感測器：玻璃電極與 ISFET 的反應速度受界面質子交換限制，網絡暢通時反應在秒級；若感測膜脫水，氫鍵網絡斷裂，讀數變慢且漂移——保存 pH 電極要保持濕潤正是這個道理。

Grotthuss (1806) proposed that protons relay along the hydrogen-bond network: H3O+ hands a proton to a neighbouring water molecule and itself turns back into H2O, so charge has moved but atoms have not migrated over a long distance. As a result, the limiting mobility of H+ is about 36.3 × 10^−8 m²/V·s, about 7 times that of Na+ (5.2 × 10^−8); the research of Eigen (1964) further depicted the dynamics of proton hydration structures. For pH sensors: the response speed of glass electrodes and ISFETs is limited by interfacial proton exchange, and when the network is unobstructed the response is on the order of seconds; if the sensing membrane dehydrates, the hydrogen-bond network breaks and readings become slow and drift — this is exactly why pH electrodes must be kept moist in storage.

## 詳解 9：二硫鍵與氫鍵的分工

氫鍵弱（淨 2–6 kJ/mol）、可逆、對溫度與 pH 敏感，適合維持可調的二級結構（α 螺旋、β 摺疊）。二硫鍵是共價鍵，鍵能約 240 kJ/mol，由兩個 -SH氧化形成，在細胞外氧化環境中穩定。胰島素由兩條肽鏈靠兩條鏈間二硫鍵加一條鏈內二硫鍵鎖定；若只靠氫鍵，血液稀釋與溫度波動足以令其解體失活。還原劑（如 DTT）打斷二硫鍵後胰島素失活，是教科書級驗證。BME 含義：設計長效蛋白藥物與組織黏合劑時，共價交聯給強度，氫鍵給可逆性，兩者比例決定產品性格。

Hydrogen bonds are weak (net 2–6 kJ/mol), reversible, and sensitive to temperature and pH, making them suitable for maintaining adjustable secondary structure (α helices and β sheets). A disulfide bond is a covalent bond with a bond energy of about 240 kJ/mol, formed by oxidation of two -SH groups, and it is stable in the oxidising extracellular environment. Insulin consists of two peptide chains locked by two interchain disulfide bonds plus one intrachain disulfide bond; if it relied only on hydrogen bonds, dilution in blood and temperature fluctuations would be enough to make it fall apart and lose activity. That a reducing agent (such as DTT) inactivates insulin by breaking its disulfide bonds is a textbook-level verification. BME implication: when designing long-acting protein drugs and tissue adhesives, covalent crosslinking gives strength and hydrogen bonds give reversibility, and the ratio of the two determines the character of the product.

## 詳解 10：膜失效模式預測

若磷脂尾改為親水基團，分子整體親水，將溶解於水而非自組裝成雙層，膜不存在，細胞內容物與外界無界限。Singer 1972 模型的預測是：雙親性是膜的必要條件。Liposome 載體的失效模式同理：(1) 脂質被氧化或水解，尾部變短或變極性，膜漏藥；(2) 溫度低於相變溫度，膜進入凝膠相，釋放行為突變；(3) 血清蛋白抽走脂質，載體逐漸解體；(4) pH 改變頭部電荷，聚集或融合。設計對策包括加膽固醇調流動性、選飽和脂肪酸尾抗氧化、PEG 化表面減少蛋白吸附——每項都回到本週的官能基與疏水效應概念。

If the phospholipid tails were changed to hydrophilic groups, the molecule as a whole would be hydrophilic and would dissolve in water rather than self-assembling into a bilayer; the membrane would not exist, and there would be no boundary between the cell contents and the outside. The prediction of the model of Singer (1972) is that amphiphilicity is a necessary condition for a membrane. The failure modes of a liposome carrier follow the same logic: (1) lipids are oxidised or hydrolysed, the tails become shorter or more polar, and the membrane leaks drug; (2) the temperature falls below the phase-transition temperature, the membrane enters a gel phase, and release behaviour changes abruptly; (3) serum proteins extract lipids and the carrier gradually disintegrates; (4) pH changes the head-group charge, causing aggregation or fusion. Design countermeasures include adding cholesterol to adjust fluidity, choosing saturated fatty-acid tails to resist oxidation, and PEGylating the surface to reduce protein adsorption — each of these comes back to this week's concepts of functional groups and the hydrophobic effect.

## 本週閱讀計劃與自我檢查 Reading Plan

建議節奏（共約 6–7 小時，分三天）：

Suggested pace (about 6–7 hours in total, spread over three days):

- 第一天：Campbell Chapters 2–3 加 Khan Academy
  Chemical Bonds 與 Water and Life；做完 Deep Dive 1–2，手算 Coulomb 與比熱兩題。

  Day 1: Campbell Chapters 2–3 plus Khan Academy Chemical Bonds and Water and Life; finish Deep Dive 1–2 and hand-calculate the two problems on Coulomb's law and specific heat.
- 第二天：Campbell Chapter 4、Lehninger Chapter 1、
  Singer 1972 與 Nicolson 1972 原文；對照術語表自測官能基電荷。

  Day 2: Campbell Chapter 4, Lehninger Chapter 1, and the original papers by Singer (1972) and Nicolson (1972); test yourself on functional-group charges against the terminology table.
- 第三天：Brown et al. Chapter 16、Khan Academy Acids
  and Bases 練習、PhET pH Scale 模擬；完成 Deep Dive 3–5與詳解 2–4 的手算，預習 BMED2206 buffer 配製。

  Day 3: Brown et al. Chapter 16, Khan Academy Acids and Bases exercises, and the PhET pH Scale simulation; complete the hand calculations in Deep Dive 3–5 and Detailed Explanations 2–4, and preview BMED2206 buffer preparation.

自我檢查清單（能口頭回答才算讀完）：

Self-check list (you have finished reading only when you can answer aloud):

- [ ] 能寫出 Henderson-Hasselbalch equation 並解釋比例意義

  Can write out the Henderson-Hasselbalch equation and explain the meaning of the ratio
- [ ] 能由 ΔEN 判斷 O–H、C–H、Na–Cl 的鍵性格

  Can judge the bond character of O–H, C–H, and Na–Cl from ΔEN
- [ ] 能算 pKa 7.20 的 phosphate buffer 在 pH 7.4 的比例

  Can calculate the ratio for a phosphate buffer with pKa 7.20 at pH 7.4
- [ ] 能解釋 bicarbonate 緩衝為何靠肺與腎才有效

  Can explain why the bicarbonate buffer is effective only by relying on the lungs and kidneys
- [ ] 能預測弱酸／弱鹼藥物在胃與血液的帶電分率

  Can predict the charged fractions of weak-acid and weak-base drugs in the stomach and in blood
- [ ] 能說明疏水效應的熵來源與膜自組裝的關係

  Can explain the entropic origin of the hydrophobic effect and its relationship to membrane self-assembly
- [ ] 已讀 BMED1207 lab safety 與酸鹼溶劑安全守則

  Have read the BMED1207 lab safety and acid, base, and solvent safety rules

## Assessment Alignment 評核對齊

- BMED1207 Quiz 1（Week 3）：bond types、pH calculations。
  本頁模型 1、3、4 與詳解 3、4 是直接考點，練習時限時手算對數，不要只用計算機跳步。

  BMED1207 Quiz 1 (Week 3): bond types and pH calculations. Models 1, 3, and 4 and Detailed Explanations 3 and 4 on this page are direct examination points; when practising, hand-calculate logarithms against the clock rather than skipping steps with a calculator alone.
- BMED2206 Lab Report 1：buffer preparation and analysis。
  報告要交代選酸理由（pKa 接近目標）、比例計算、總濃度與容量、電極校正與活度誤差討論，對應分歧 2 的濃度與活度之爭。

  BMED2206 Lab Report 1: buffer preparation and analysis. The report must set out the reason for choosing the acid (pKa close to the target), the ratio calculation, the total concentration and capacity, electrode calibration, and a discussion of activity error, corresponding to the concentration-versus-activity dispute in Disagreement 2.

讀完本週，你帶走的不是一串名詞，而是一套可計算的圖像：電負度決定極性，極性決定氫鍵與溶解，酸鹼平衡決定電荷，電荷與疏水性決定分子去向。後續每一週的蛋白質、膜、感測與材料內容，都是這套圖像的展開。

After finishing this week, what you take away is not a string of terms but a calculable picture: electronegativity determines polarity, polarity determines hydrogen bonding and dissolution, acid–base equilibrium determines charge, and charge and hydrophobicity determine where a molecule goes. The content on proteins, membranes, sensing, and materials in every following week is an unfolding of this picture.
