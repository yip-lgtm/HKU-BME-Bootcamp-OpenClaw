# Week 1 Deliverables — BME Intro + Chemistry Foundations

> 課程身份 Course identity：BMED1207，Phase 1 Life Sciences，Week 1 Intro Chemistry。
> 本文件是交付物總覽與評分指引 deliverables guide：習題集、緩衝液實驗報告、
> 生物醫學工程應用短文、小組匯報。四份交付物共用同一條主線——
> 原子結構決定化學鍵，化學鍵決定分子形狀與官能基行為，
> 官能基的酸鹼行為決定 pH、緩衝與血液氣體判讀，
> 而這些正是感測器、透析、藥物設計與人工器官的化學基礎。

Course identity: BMED1207, Phase 1 Life Sciences, Week 1 Intro Chemistry. This document is an overview of the
deliverables and a deliverables guide for assessment: a problem set, a buffer laboratory report, a biomedical
engineering application essay, and a group presentation. The four deliverables share a single thread — atomic
structure determines chemical bonds, chemical bonds determine molecular shape and functional-group behaviour,
and the acid–base behaviour of functional groups determines pH, buffering, and blood-gas interpretation, and
these are precisely the chemical foundations of sensors, dialysis, drug design, and artificial organs.

## 本週交付物總覽 Overview of the Four Deliverables

| 交付物 Deliverable | 類型 Type | 期限 Deadline | 核心能力 Core skill |
|---|---|---|---|
| 1. Chemistry Fundamentals Problem Set | 計算習題 problem set | Week 1 週日 23:59 HKT | 電子組態、電負度、pH、血氣、官能基 |
| 2. Lab Report — Buffer Preparation | 實驗報告 lab report | Week 2 隨 Week 2 交付物提交 | 配製 0.1 M 磷酸緩衝液 pH 7.2 並測緩衝容量 |
| 3. BME Application Essay | 短文 800–1000 words | Week 1 結束 | 把化學概念連到臨床與工程方案 |
| 4. Group Presentation Slides | 2–3 人小組匯報 | Week 2 課堂，10 分鐘 + 5 分鐘 Q&A | 化學基礎 → 生物機制 → 工程應用 |

提交方式 Submission：上載至 Moodle / Blackboard，檔名格式
`W01_[DeliverableName]_[StudentID].ext`，匯報投影片另交 PDF 並附講者備註
speaker notes；如課程要求，須簽署學術誠信聲明 plagiarism declaration。

Submission: upload to Moodle / Blackboard using the filename format `W01_[DeliverableName]_[StudentID].ext`;
submit the presentation slides separately as a PDF with speaker notes; if the course requires it, sign an
academic-integrity plagiarism declaration.

```mermaid
flowchart TD
    A[原子結構 Atomic structure] --> B[化學鍵與電負度 Bonding]
    B --> C[分子幾何與官能基 Geometry and groups]
    C --> D[酸鹼與緩衝 Acid base and buffers]
    D --> E[血氣判讀 Blood gas]
    D --> F[實驗配製 Lab buffer]
    C --> G[藥物與生物裝置 Drugs and devices]
    E --> H[臨床工程 Clinical engineering]
    F --> H
    G --> H
```

## 中英對照術語表 Bilingual Terminology Table

| 中文 Chinese | English | 本週用法 Usage this week |
|---|---|---|
| 價電子 | valence electron | 決定成鍵數目，如碳 4 個、氧 2 個 |
| 電子組態 | electron configuration | C、N、O、P、S、K⁺、Ca²⁺ 的書寫 |
| 電負度 | electronegativity, χ | Pauling 標度，判斷鍵的極性 |
| 非極性共價鍵 | nonpolar covalent bond | Δχ 小於約 0.4，如 C–C、C–H |
| 極性共價鍵 | polar covalent bond | Δχ 約 0.4–1.7，如 C–O、O–H |
| 離子鍵 | ionic bond | Δχ 大於約 1.7，如 Na–Cl、K–Cl |
| 路易斯結構 | Lewis structure | CO₂、H₂O、NH₃、CH₄ 的電子點式 |
| 價層電子對互斥 | VSEPR theory | 預測分子幾何與鍵角 |
| 氫鍵供體／受體 | H-bond donor / acceptor | 羥基、羧基、氨基的角色 |
| 官能基 | functional group | 葡萄糖、甘胺酸、ATP 的辨認 |
| 酸解離常數 | acid dissociation constant, Ka | pKa 越小酸性越強 |
| 緩衝液 | buffer | 弱酸與其共軛鹼的混合物 |
| 緩衝容量 | buffer capacity, β | 每升溶液 pH 改變 1 單位所需強酸／鹼量 |
| 亨德森–哈塞爾巴赫方程 | Henderson–Hasselbalch equation | pH 與共軛酸鹼比的關係 |
| 動脈血氣 | arterial blood gas, ABG | pH、PCO₂、HCO₃⁻ 三聯判讀 |
| 呼吸性酸中毒 | respiratory acidosis | PCO₂ 升高為原發問題 |
| 代謝性鹼中毒 | metabolic alkalosis | HCO₃⁻ 升高為原發問題 |
| 代償 | compensation | 另一系統把 pH 拉回正常 |
| 親水／疏水 | hydrophilic / hydrophobic | 藥物溶解度與膜通透性 |
| 磷酸基團轉移 | phosphoryl transfer | ATP 水解供能的化學本質 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：八隅體與價電子決定成鍵上限 — Lewis 1916

- 學者與年份 Scholar：Lewis 1916 提出共價鍵即共用電子對，
  原子傾向取得惰性氣體的八隅體 octet（氫為二隅體 duet）。
  Scholar and year: Lewis 1916 proposed that a covalent bond is a shared pair of electrons, and that atoms
  tend to attain the noble-gas octet (a duet for hydrogen).
- 機制 Mechanism：碳原子序 6，組態 1s²2s²2p²，價電子 4 個，
  需再共用 4 個電子才滿八隅體，故形成 4 條鍵；
  氧原子序 8，組態 1s²2s²2p⁴，價電子 6 個，只需 2 個，故形成 2 條鍵，
  餘下 2 對孤對電子 lone pairs 決定其氫鍵受體能力與彎曲幾何。
  Mechanism: carbon has atomic number 6, configuration 1s²2s²2p², and 4 valence electrons; it must share 4
  more electrons to complete its octet, so it forms 4 bonds. Oxygen has atomic number 8, configuration
  1s²2s²2p⁴, and 6 valence electrons; it needs only 2 more, so it forms 2 bonds, and its remaining 2 lone
  pairs determine its hydrogen-bond-acceptor ability and bent geometry.
- BME 應用 Application：判斷生物材料表面官能基的反應位點數目，
  例如水凝膠交聯 crosslinking 中每個單體可接的鍵數直接決定網絡密度。
  BME application: judging the number of reactive sites of functional groups on a biomaterial surface; for
  example, in hydrogel crosslinking, the number of bonds each monomer can form directly determines the
  network density.
- 具體數字 Numbers：CH₄ 四面體鍵角 109.5°；H₂O 因 2 對孤對電子壓縮，
  鍵角只有 104.5°；NH₃ 有 1 對孤對電子，鍵角 107°；
  CO₂ 為直線形 180°。鍵角差幾度，蛋白質折疊與酶活性位點的空間匹配就完全不同。
  Specific numbers: the tetrahedral bond angle in CH₄ is 109.5°; in H₂O, compression by 2 lone pairs makes
  the bond angle only 104.5°; NH₃ has 1 lone pair and a bond angle of 107°; CO₂ is linear at 180°. A
  difference of a few degrees in bond angle makes the spatial matching in protein folding and enzyme active
  sites completely different.

### 模型 2：電負度差是鍵極性的連續標尺 — Pauling 1932

- 學者與年份 Scholar：Pauling 1932 建立電負度標度 electronegativity scale，
  以 F = 3.98 為錨點（常用值取 4.0）。
  Scholar and year: Pauling 1932 established the electronegativity scale, anchored at F = 3.98 (commonly
  taken as 4.0).
- 機制 Mechanism：Δχ = |χA − χB| 越大，電子雲越偏向電負度高的一端；
  分類門檻是經驗慣例而非自然定律：Δχ < 0.4 非極性共價、
  0.4–1.7 極性共價、> 1.7 離子性為主。
  Mechanism: the larger Δχ = |χA − χB| is, the more the electron cloud shifts toward the more
  electronegative end; the classification thresholds are empirical conventions rather than laws of nature:
  Δχ < 0.4 is nonpolar covalent, 0.4–1.7 is polar covalent, and > 1.7 is predominantly ionic.
- BME 應用 Application：預測植入物表面是親水還是疏水、
  蛋白質會否吸附、藥物分子能否穿過脂質雙層膜。
  BME application: predicting whether an implant surface is hydrophilic or hydrophobic, whether proteins
  will adsorb, and whether a drug molecule can cross the lipid bilayer membrane.
- 具體數字 Numbers：C–C Δχ = 0.00；C–H = |2.55 − 2.20| = 0.35；
  C–O = |2.55 − 3.44| = 0.89；O–H = |3.44 − 2.20| = 1.24；
  Na–Cl = |0.93 − 3.16| = 2.23；K–Cl = |0.82 − 3.16| = 2.34。
  所以 NaCl 在水中完全解離成 Na⁺ 與 Cl⁻，而 C–H 骨架幾乎不與水作用。
  Specific numbers: C–C Δχ = 0.00; C–H = |2.55 − 2.20| = 0.35; C–O = |2.55 − 3.44| = 0.89; O–H = |3.44 −
  2.20| = 1.24; Na–Cl = |0.93 − 3.16| = 2.23; K–Cl = |0.82 − 3.16| = 2.34. Therefore NaCl dissociates
  completely in water into Na⁺ and Cl⁻, whereas a C–H skeleton hardly interacts with water.

### 模型 3：pH 是對數尺度，小數點後一位就是大事件 — Sørensen 1909

- 學者與年份 Scholar：Sørensen 1909 引入 pH 概念（文獻常寫作 Sorensen 1909），
  把氫離子濃度取負對數。
  Scholar and year: Sørensen 1909 introduced the concept of pH (often written in the literature as Sorensen
  1909), taking the negative logarithm of the hydrogen-ion concentration.
- 機制 Mechanism：pH = −log₁₀[H⁺]，pH 每變 1 單位，[H⁺] 變 10 倍；
  變 0.30 單位約變 2 倍（因為 log₁₀2 ≈ 0.301）。
  Mechanism: pH = −log₁₀[H⁺]; every change of 1 pH unit changes [H⁺] by a factor of 10, and a change of 0.30
  units changes it by about a factor of 2 (because log₁₀2 ≈ 0.301).
- BME 應用 Application：血液 pH 正常範圍只有 7.35–7.45，
  寬度 0.10 對應 [H⁺] 約 45–35 nM；pH 7.28 已是明顯酸血症，
  酶活性、血紅蛋白氧親和力與心肌收縮力都會受影響。
  BME application: the normal range of blood pH is only 7.35–7.45, and that width of 0.10 corresponds to
  [H⁺] of about 45–35 nM; pH 7.28 is already marked acidaemia, and enzyme activity, the oxygen affinity of
  haemoglobin, and myocardial contractility are all affected.
- 具體數字 Numbers：pH 7.4 → [H⁺] = 3.98×10⁻⁸ M ≈ 40 nM；
  pH 6.8 → 1.58×10⁻⁷ M，約為正常 4 倍；pH 5.5 → 3.16×10⁻⁶ M；
  pH 8.2 → 6.31×10⁻⁹ M。胃液 pH 約 1.5–2，[H⁺] 比血液高約 10⁶ 倍。
  Specific numbers: pH 7.4 → [H⁺] = 3.98×10⁻⁸ M ≈ 40 nM; pH 6.8 → 1.58×10⁻⁷ M, about 4 times normal; pH 5.5
  → 3.16×10⁻⁶ M; pH 8.2 → 6.31×10⁻⁹ M. Gastric juice has a pH of about 1.5–2, so its [H⁺] is about 10⁶ times
  higher than that of blood.

### 模型 4：緩衝 = 弱酸與共軛鹼的比例控制 — Henderson 1908 與 Hasselbalch 1917

- 學者與年份 Scholars：Henderson 1908 推導緩衝關係，
  Hasselbalch 1917 把它寫成對數形式，即 Henderson–Hasselbalch equation。
  Scholars and years: Henderson 1908 derived the buffer relationship, and Hasselbalch 1917 put it into
  logarithmic form, namely the Henderson–Hasselbalch equation.
- 機制 Mechanism：pH 由比例 [A⁻]/[HA] 決定，而非兩者的絕對濃度；
  總濃度決定緩衝容量 β 的大小，比例決定 pH 的位置，兩者分工不同。
  Mechanism: pH is determined by the ratio [A⁻]/[HA], not by the absolute concentrations of the two; the
  total concentration determines the size of the buffer capacity β, while the ratio determines the position
  of the pH, so the two have different roles.
- BME 應用 Application：細胞內磷酸緩衝（pKa₂ = 7.21）接近細胞質 pH 約 7.2；
  血液碳酸氫鹽緩衝（表觀 pKa ≈ 6.1）看似離 7.4 很遠，
  卻靠肺排出 CO₂ 形成開放系統 open system 而異常有效。
  BME application: intracellular phosphate buffering (pKa₂ = 7.21) is close to the cytoplasmic pH of about
  7.2; the blood bicarbonate buffer (apparent pKa ≈ 6.1) looks far from 7.4, yet it is exceptionally
  effective because the lungs expel CO₂, forming an open system.
- 具體數字 Numbers：0.1 M 磷酸緩衝 pH 7.2 時比例約 0.98，
  兩種鹽各約 0.05 M；最大緩衝容量 βmax = 0.576 × Ctotal = 0.0576 mol·L⁻¹·pH⁻¹，
  即每升約需 58 mmol 強酸才把 pH 拉低 1 單位（在 pKa 附近）。
  Specific numbers: for a 0.1 M phosphate buffer at pH 7.2, the ratio is about 0.98 and each of the two
  salts is about 0.05 M; the maximum buffer capacity is βmax = 0.576 × Ctotal = 0.0576 mol·L⁻¹·pH⁻¹, meaning
  that about 58 mmol of strong acid per litre is needed to lower the pH by 1 unit (near the pKa).

### 模型 5：離子梯度即電壓，化學濃度差可直接換算成毫伏 — Nernst 1889

- 學者與年份 Scholar：Nernst 1889 的方程把濃度比換算成平衡電位；
  Hodgkin 1952 與 Huxley 1952 後來以此為基礎建立動作電位模型。
  Scholar and year: the equation of Nernst 1889 converts a concentration ratio into an equilibrium
  potential; Hodgkin 1952 and Huxley 1952 later built the action-potential model on this basis.
- 機制 Mechanism：膜兩側離子濃度差儲存化學勢能，
  離子選擇性通道打開時，化學梯度轉化為電訊號。
  Mechanism: the difference in ion concentration across a membrane stores chemical potential energy, and
  when ion-selective channels open, the chemical gradient is converted into an electrical signal.
- BME 應用 Application：心電圖 ECG、肌電圖 EMG、神經介面與離子選擇性電極
  ion-selective electrode 的 pH 計，全都建基於「濃度 → 電壓」的換算。
  BME application: the electrocardiogram ECG, electromyogram EMG, neural interfaces, and the pH meter based
  on an ion-selective electrode are all founded on the conversion from concentration to voltage.
- 具體數字 Numbers：37 °C 時單價離子每 10 倍濃度差約 61.5 mV；
  細胞外 K⁺ 約 4 mM、細胞內約 140 mM，EK ≈ −95 mV；
  Na⁺ 外 145 mM、內 12 mM，ENa ≈ +67 mV；
  靜息膜電位約 −70 mV，介乎兩者之間但靠近 EK。
  Specific numbers: at 37 °C, a tenfold concentration difference for a monovalent ion corresponds to about
  61.5 mV; extracellular K⁺ is about 4 mM and intracellular K⁺ about 140 mM, so EK ≈ −95 mV; Na⁺ is 145 mM
  outside and 12 mM inside, so ENa ≈ +67 mV; the resting membrane potential is about −70 mV, between the two
  but closer to EK.

```mermaid
mindmap
  root((Week 1 Chemistry))
    Bonding
      Electronegativity
      Lewis structures
      VSEPR geometry
    Acid base
      pH scale
      Buffers
      Blood gas
    Biomolecules
      Functional groups
      Glucose glycine ATP
      Drug design
    Devices
      pH electrode
      Dialysis
      Biosensors
```

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：鍵的分類應是離散三類，還是連續譜？

- 立場 A（教學分類派）：Δχ 門檻 0.4 與 1.7 簡單好用，
  本科習題與材料選型需要快速決策，Na–Cl 叫離子鍵、C–H 叫非極性共價，
  分類本身就是溝通工具。
  Position A (the teaching-classification school): the Δχ thresholds of 0.4 and 1.7 are simple and useful,
  undergraduate problem sets and materials selection need rapid decisions, Na–Cl is called an ionic bond and
  C–H a nonpolar covalent bond, and the classification itself is a communication tool.
- 立場 B（連續譜派）：Pauling 1932 本人給的是離子性百分比的連續函數；
  HF 的 Δχ = 1.78 按門檻應屬離子鍵，實際卻是極性共價分子；
  AlCl₃ 的 Δχ 約 1.55 卻有明顯共價性並形成二聚體。
  門檻在邊界附近必然誤判，溶劑環境也會改變實際解離程度。
  Position B (the continuum school): Pauling 1932 himself gave a continuous function for the percentage of
  ionic character; HF has Δχ = 1.78 and by the threshold should be ionic, yet in reality it is a polar
  covalent molecule; AlCl₃ has Δχ of about 1.55 yet shows clear covalent character and forms dimers.
  Thresholds inevitably misjudge near the boundaries, and the solvent environment also changes the actual
  degree of dissociation.
- 含意 Implication：做 BME 設計時不能只看標籤。
  生物材料表面基團在水溶液、pH 7.4、離子強度約 0.15 M 的環境下
  實際帶多少電荷，要用 pKa 與環境條件計算，而不是查 Δχ 分類表。
  Implication: in BME design one cannot look only at the label. How much charge surface groups on a
  biomaterial actually carry in an aqueous environment at pH 7.4 and an ionic strength of about 0.15 M must
  be calculated from the pKa and the environmental conditions, not looked up in a Δχ classification table.

### 分歧 2：血液碳酸氫鹽緩衝「化學上不合格」，為何生理上最重要？

- 立場 A（封閉系統派）：碳酸 pKa ≈ 6.1，離血液 pH 7.4 差 1.3 單位，
  按緩衝理論在 pH = pKa ± 1 之外容量大減，
  單看化學，磷酸鹽（pKa 7.21）與蛋白質才是「好緩衝」。
  Position A (the closed-system school): carbonic acid has pKa ≈ 6.1, which is 1.3 units away from blood pH
  7.4; by buffer theory, capacity falls greatly outside pH = pKa ± 1, so on chemistry alone phosphate (pKa
  7.21) and proteins are the good buffers.
- 立場 B（開放系統派）：CO₂ 可經肺呼出、HCO₃⁻ 可經腎調節，
  反應產物被不斷移走，系統永遠不達封閉平衡；
  加上 HCO₃⁻ 濃度約 24 mM 遠高於血漿磷酸鹽約 1 mM，
  有效容量反而最大。Henderson 1908 的框架要加上生理調節才完整。
  Position B (the open-system school): CO₂ can be exhaled through the lungs and HCO₃⁻ can be regulated by
  the kidneys, so reaction products are continually removed and the system never reaches closed equilibrium;
  in addition, the HCO₃⁻ concentration of about 24 mM is far higher than plasma phosphate at about 1 mM, so
  its effective capacity is in fact the largest. The framework of Henderson 1908 is complete only when
  physiological regulation is added.
- 含意 Implication：設計人工血液緩衝或透析液時，
  只抄 pKa 接近 7.4 的化學緩衝劑並不足夠；
  要同時設計「產物移除」路徑，否則封閉迴路很快飽和。
  這正是短文 Option A 要求提出 BME 方案時必須面對的核心取捨。
  Implication: when designing an artificial blood buffer or dialysis fluid, merely copying a chemical
  buffering agent whose pKa is close to 7.4 is not enough; a product-removal pathway must also be designed,
  otherwise a closed loop quickly saturates. This is precisely the core trade-off that essay Option A
  requires students to face when proposing a BME solution.

### 分歧 3：藥物「像藥性」應由硬規則篩選，還是由情境判斷？

- 立場 A（規則派）：Lipinski 1997 的 Rule of 5
  （分子量 ≤ 500、logP ≤ 5、氫鍵供體 ≤ 5、受體 ≤ 10）
  以數千個口服藥數據歸納，篩選快、可自動化，至今仍是藥物化學第一道閘。
  Position A (the rules school): the Rule of 5 of Lipinski 1997 (molecular weight ≤ 500, logP ≤ 5, hydrogen-
  bond donors ≤ 5, acceptors ≤ 10) was summarised from data on thousands of oral drugs; screening is fast
  and can be automated, and it remains the first gate in medicinal chemistry today.
- 立場 B（情境派）：許多有效藥物違反規則——
  環孢素分子量約 1203 卻口服有效，靠的是構象遮蔽極性基團；
  規則預測的是「吸收風險」而非「療效」，且對生物製劑、抗體藥完全不適用。
  把統計傾向當成物理定律會誤殺好候選分子。
  Position B (the context school): many effective drugs violate the rules — ciclosporin has a molecular
  weight of about 1203 yet is orally effective, because its conformation shields its polar groups; the rules
  predict absorption risk rather than efficacy, and they do not apply at all to biologics and antibody
  drugs. Treating a statistical tendency as a law of physics will wrongly eliminate good candidate
  molecules.
- 含意 Implication：短文 Option B 分析官能基時，
  應同時報告規則指標與例外機制（前藥 prodrug、轉運蛋白、構象效應），
  並說明你的結論適用於口服小分子這一範圍，而非所有治療方式。
  Implication: when analysing functional groups in essay Option B, students should report both the rule-
  based indicators and the exceptional mechanisms (prodrugs, transporter proteins, and conformational
  effects), and explain that the conclusion applies to the scope of oral small molecules rather than to all
  forms of treatment.

```mermaid
graph LR
    A[Discrete bond classes] --> C[Fast teaching and screening]
    B[Continuous ionic character] --> D[Accurate edge cases]
    C --> E[Design decision]
    D --> E
    E --> F[Check pKa and environment]
```

## 10 個深度問題 Ten Deep Questions

1. 碳形成 4 條鍵、氧形成 2 條鍵，表面是八隅體計數；
   為何同族的矽（Si）很少形成 C=C 式雙鍵網絡，而碳可以？
   這對以碳為骨架的生物分子與矽基植入物各意味甚麼？
   Carbon forms 4 bonds and oxygen forms 2 bonds, which on the surface is octet counting; why does silicon
   (Si), in the same group, rarely form C=C-style double-bond networks while carbon can? What does this mean
   respectively for carbon-skeleton biomolecules and for silicon-based implants?
2. C–H 的 Δχ = 0.35 被歸為非極性，但氯仿 CHCl₃ 的 C–H
   卻能作弱氫鍵供體。分類標籤在甚麼情況下會誤導溶解度預測？
   The Δχ of C–H is 0.35 and is classified as nonpolar, yet the C–H of chloroform CHCl₃ can act as a weak
   hydrogen-bond donor. Under what circumstances will a classification label mislead predictions of
   solubility?
3. 血液 pH 由 7.4 跌至 7.1，[H⁺] 只由約 40 nM 升至約 79 nM，
   絕對增量微不足道，為何臨床上卻是危險訊號？
   When blood pH falls from 7.4 to 7.1, [H⁺] rises only from about 40 nM to about 79 nM, an absolute
   increment that is negligible, so why is it clinically a danger signal?
4. 磷酸緩衝 pKa₂ = 7.21 幾乎等於目標 pH 7.2，
   配製時兩種鹽近乎等量；若目標改為 pH 6.2 或 8.2，
   緩衝容量與配製誤差敏感度如何改變？
   The phosphate buffer pKa₂ = 7.21 is almost equal to the target pH 7.2, so the two salts are used in
   nearly equal amounts in preparation; if the target is changed to pH 6.2 or 8.2, how do the buffer
   capacity and the sensitivity to preparation error change?
5. 碳酸氫鹽 pKa ≈ 6.1 遠離血液 pH 7.4，
   為何它仍是血漿最重要的緩衝？若把血液放進密封試管，
   同一系統的表現會有何不同？
   Bicarbonate has pKa ≈ 6.1, far from blood pH 7.4, so why is it still the most important buffer in plasma?
   If blood is placed in a sealed test tube, how would the performance of the same system differ?
6. ABG 顯示 pH 7.28、PCO₂ 50 mmHg、HCO₃⁻ 24 mM：
   如何用數字證明這是急性呼吸性酸中毒而非代謝性問題，
   且腎代償尚未發生？
   An ABG shows pH 7.28, PCO₂ 50 mmHg, and HCO₃⁻ 24 mM: how can numbers be used to prove that this is acute
   respiratory acidosis rather than a metabolic problem, and that renal compensation has not yet occurred?
7. 葡萄糖有 5 個羥基而極易溶於水，ATP 帶約 −4 電荷卻不能自由穿膜，
   甘胺酸在 pH 7.4 以兩性離子存在——
   三者共同說明官能基「種類」與「所處 pH 下的實際電荷狀態」有何分別？
   Glucose has 5 hydroxyl groups and is extremely soluble in water, ATP carries a charge of about −4 yet
   cannot freely cross a membrane, and glycine exists as a zwitterion at pH 7.4 — together, what distinction
   do the three illustrate between the type of a functional group and its actual charge state at the pH in
   question?
8. 水的高介電常數（約 80）與氫鍵網絡使它成為優良溶劑，
   卻同時令水基生物感測器面對蛋白質非特異吸附與離子屏蔽
   （Debye 長度在生理鹽水中只有約 0.7 nm）。兩者如何同源？
   The high dielectric constant of water (about 80) and its hydrogen-bond network make it an excellent
   solvent, yet at the same time they make water-based biosensors face nonspecific protein adsorption and
   ionic screening (the Debye length in physiological saline is only about 0.7 nm). How do the two have the
   same origin?
9. pH 計本質上是量電壓的儀器：37 °C 時每 pH 單位約 61.5 mV。
   若校準緩衝液溫度與樣本不同、或電極老化斜率變小，
   誤差會如何傳播到實驗報告的結論？
   A pH meter is essentially an instrument that measures voltage: at 37 °C each pH unit is about 61.5 mV. If
   the temperature of the calibration buffer differs from that of the sample, or if electrode ageing reduces
   the slope, how will the error propagate into the conclusions of the laboratory report?
10. Lipinski 1997 規則把氫鍵供體上限設為 5：
    從去溶劑化能 desolvation 與膜通透的物理角度，
    為何「供體太多」比「受體太多」通常更傷口服吸收？
    The rules of Lipinski 1997 set the upper limit for hydrogen-bond donors at 5: from the physical
    perspective of desolvation energy and membrane permeability, why is having too many donors usually more
    harmful to oral absorption than having too many acceptors?

## 核心方程 Core Equations

酸鹼平衡與 pH 定義（Sørensen 1909；Brønsted 1923 與 Lowry 1923 的質子轉移定義）：

Acid–base equilibrium and the definition of pH (Sørensen 1909; the proton-transfer definition of Brønsted 1923
and Lowry 1923):

$$ \mathrm{pH} = -\log_{10}[\mathrm{H}^+], \qquad K_a = \frac{[\mathrm{H}^+][\mathrm{A}^-]}{[\mathrm{HA}]}, \qquad \mathrm{p}K_a = -\log_{10}K_a $$

變量 Variables：[H⁺] 為氫離子濃度（mol/L），HA 為弱酸，A⁻ 為其共軛鹼，
Ka 為酸解離常數。數值例：[H⁺] = 3.16×10⁻⁸ M 時
pH = −log₁₀(3.16×10⁻⁸) = 8 − 0.50 = 7.50。

Variables: [H⁺] is the hydrogen-ion concentration (mol/L), HA is the weak acid, A⁻ is its conjugate base, and
Ka is the acid dissociation constant. Numerical example: when [H⁺] = 3.16×10⁻⁸ M, pH = −log₁₀(3.16×10⁻⁸) = 8 −
0.50 = 7.50.

Henderson–Hasselbalch 方程（Henderson 1908；Hasselbalch 1917）：

The Henderson–Hasselbalch equation (Henderson 1908; Hasselbalch 1917):

$$ \mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[\mathrm{A}^-]}{[\mathrm{HA}]} $$

變量 Variables：[A⁻]/[HA] 為共軛鹼與弱酸的濃度比。
數值例：磷酸緩衝 pKa = 7.21、目標 pH 7.2，
比例 = 10^(7.2−7.21) = 10^(−0.01) ≈ 0.977，
總濃度 0.1 M 時 [HPO₄²⁻] ≈ 0.0494 M、[H₂PO₄⁻] ≈ 0.0506 M。

Variables: [A⁻]/[HA] is the concentration ratio of the conjugate base to the weak acid. Numerical example: for
a phosphate buffer with pKa = 7.21 and target pH 7.2, the ratio = 10^(7.2−7.21) = 10^(−0.01) ≈ 0.977, and at a
total concentration of 0.1 M, [HPO₄²⁻] ≈ 0.0494 M and [H₂PO₄⁻] ≈ 0.0506 M.

緩衝容量 Buffer capacity：

Buffer capacity:

$$ \beta = 2.303 \, C_{\mathrm{total}} \, \frac{K_a [\mathrm{H}^+]}{(K_a + [\mathrm{H}^+])^2} $$

變量 Variables：β 單位 mol·L⁻¹·pH⁻¹，Ctotal 為弱酸加共軛鹼總濃度。
數值例：Ctotal = 0.1 M 且 pH = pKa 時，
βmax = 2.303 × 0.1 × 0.25 = 0.0576 mol·L⁻¹·pH⁻¹。

Variables: β has units of mol·L⁻¹·pH⁻¹, and Ctotal is the total concentration of the weak acid plus its
conjugate base. Numerical example: when Ctotal = 0.1 M and pH = pKa, βmax = 2.303 × 0.1 × 0.25 = 0.0576
mol·L⁻¹·pH⁻¹.

Pauling 離子性百分比估算（Pauling 1932）：

The Pauling estimate of percentage ionic character (Pauling 1932):

$$ \%\,\mathrm{ionic} \approx \left(1 - e^{-0.25(\Delta\chi)^2}\right) \times 100\% $$

變量 Variables：Δχ 為兩原子電負度差。數值例：O–H 的 Δχ = 1.24，
離子性約 (1 − e^(−0.384)) × 100% ≈ 32%；
Na–Cl 的 Δχ = 2.23，離子性約 (1 − e^(−1.243)) × 100% ≈ 71%。

Variables: Δχ is the difference in electronegativity between the two atoms. Numerical example: for O–H, Δχ =
1.24 and the ionic character is about (1 − e^(−0.384)) × 100% ≈ 32%; for Na–Cl, Δχ = 2.23 and the ionic
character is about (1 − e^(−1.243)) × 100% ≈ 71%.

Nernst 方程（Nernst 1889），37 °C 常用形式：

The Nernst equation (Nernst 1889), in its common form at 37 °C:

$$ E = \frac{61.5\ \mathrm{mV}}{z} \log_{10}\frac{[\mathrm{ion}]_{\mathrm{out}}}{[\mathrm{ion}]_{\mathrm{in}}} $$

變量 Variables：E 為平衡電位，z 為離子價數。
數值例：K⁺ 外 4 mM、內 140 mM，
EK = 61.5 × log₁₀(4/140) = 61.5 × (−1.544) ≈ −95 mV。

Variables: E is the equilibrium potential and z is the valence of the ion. Numerical example: with K⁺ at 4 mM
outside and 140 mM inside, EK = 61.5 × log₁₀(4/140) = 61.5 × (−1.544) ≈ −95 mV.

## Deep Dive 1 電子組態與成鍵上限 Electron Configuration and Bonding Capacity

本節對應習題集第 1 部分（10 分）。書寫組態的規則是 Aufbau 原理：
電子先填低能量軌域 1s → 2s → 2p → 3s → 3p → 4s → 3d，
同一亞層內先分佔再配對（Hund 規則）。
碳 C（Z = 6）：1s²2s²2p²，價電子 4；
氮 N（Z = 7）：1s²2s²2p³，價電子 5；
氧 O（Z = 8）：1s²2s²2p⁴，價電子 6；
磷 P（Z = 15）：1s²2s²2p⁶3s²3p³，價電子 5；
硫 S（Z = 16）：1s²2s²2p⁶3s²3p⁴，價電子 6。
離子要先寫中性原子再加減電子：K（Z = 19）為 [Ar]4s¹，
K⁺ 失去 4s 電子成為 [Ar]，即 1s²2s²2p⁶3s²3p⁶，價層全滿故化學性質穩定；
Ca（Z = 20）為 [Ar]4s²，Ca²⁺ 同樣成為 [Ar]。
這解釋了為何 K⁺ 與 Ca²⁺ 在體液中以自由離子形式存在、
不形成共價網絡，卻能作訊號離子與酶輔因子——
骨骼礦化、血液凝固級聯與肌肉收縮都依賴 Ca²⁺ 的濃度跳變，
而非它的共價化學。真實案例：血清 Ca²⁺ 正常約 1.1–1.3 mM（游離態），
跌至 0.8 mM 以下可引發手足抽搐 tetany，
因為細胞外 Ca²⁺ 對電壓門控鈉通道的屏蔽效應減弱，神經興奮性上升。

This section corresponds to Part 1 of the problem set (10 marks). The rule for writing configurations is the
Aufbau principle: electrons first fill the low-energy orbitals 1s → 2s → 2p → 3s → 3p → 4s → 3d, and within
the same subshell they occupy separate orbitals before pairing (Hund's rule). Carbon C (Z = 6): 1s²2s²2p², 4
valence electrons; nitrogen N (Z = 7): 1s²2s²2p³, 5 valence electrons; oxygen O (Z = 8): 1s²2s²2p⁴, 6 valence
electrons; phosphorus P (Z = 15): 1s²2s²2p⁶3s²3p³, 5 valence electrons; sulfur S (Z = 16): 1s²2s²2p⁶3s²3p⁴, 6
valence electrons. For ions, first write the neutral atom and then add or remove electrons: K (Z = 19) is
[Ar]4s¹, and K⁺ loses the 4s electron to become [Ar], that is, 1s²2s²2p⁶3s²3p⁶, with a full valence shell and
therefore stable chemical properties; Ca (Z = 20) is [Ar]4s², and Ca²⁺ likewise becomes [Ar]. This explains
why K⁺ and Ca²⁺ exist as free ions in body fluids and do not form covalent networks, yet can act as signalling
ions and enzyme cofactors — bone mineralisation, the blood-clotting cascade, and muscle contraction all depend
on jumps in Ca²⁺ concentration rather than on its covalent chemistry. Real case: normal serum Ca²⁺ is about
1.1–1.3 mM (in the free form), and falling below 0.8 mM can cause tetany, because the shielding effect of
extracellular Ca²⁺ on voltage-gated sodium channels weakens and neural excitability rises.

```mermaid
stateDiagram-v2
    [*] --> NeutralAtom
    NeutralAtom --> Cation: lose electrons
    NeutralAtom --> Anion: gain electrons
    Cation --> NobleGasCore: K plus and Ca 2plus reach Ar
    Anion --> NobleGasCore: Cl minus reaches Ar
    NobleGasCore --> [*]
```

## Deep Dive 2 電負度、Lewis 結構與 VSEPR 幾何 Electronegativity and Molecular Geometry

本節對應習題集第 2 部分（20 分）。先算 Δχ 再分類：
C–C 0.00 非極性共價；C–H 0.35 非極性共價（近邊界）；
C–O 0.89 極性共價；O–H 1.24 極性共價；
Na–Cl 2.23 離子；K–Cl 2.34 離子。
Lewis 結構要點：CO₂ 為 O=C=O，碳無孤對電子，VSEPR 類別 AX₂，直線形 180°；
H₂O 氧有 2 條鍵加 2 對孤對電子，AX₂E₂，彎曲形 104.5°；
NH₃ 氮有 3 條鍵加 1 對孤對電子，AX₃E，三角錐形 107°；
CH₄ 碳有 4 條鍵無孤對電子，AX₄，四面體 109.5°。
Gillespie 1957 系統化 VSEPR：孤對電子佔據空間大於成鍵電子對，
故鍵角被逐級壓縮 109.5° → 107° → 104.5°。
推導示例：判斷 H₂O 極性——兩條 O–H 鍵各有偶極指向氧，
彎曲幾何使偶極向量不抵消，分子淨偶極矩約 1.85 D；
CO₂ 雖有兩條極性 C=O 鍵，直線幾何使向量恰好抵消，淨偶極為零。
這就是「鍵極性 ≠ 分子極性」的經典判別，也是感測器表面
親疏水設計必須同時考慮基團種類與排列方向的原因。
真實案例：聚二甲基矽氧烷 PDMS 表面以甲基（C–H 非極性）為主，
水接觸角約 110°，疏水且易吸附蛋白質；
氧等離子體處理把表面氧化成 Si–OH（O–H 極性）後接觸角跌至接近 0°，
微流控晶片 bonding 與細胞培養都靠這一步切換表面化學。

This section corresponds to Part 2 of the problem set (20 marks). First calculate Δχ and then classify: C–C
0.00, nonpolar covalent; C–H 0.35, nonpolar covalent (near the boundary); C–O 0.89, polar covalent; O–H 1.24,
polar covalent; Na–Cl 2.23, ionic; K–Cl 2.34, ionic. Key points of Lewis structures: CO₂ is O=C=O, carbon has
no lone pair, the VSEPR class is AX₂, and it is linear at 180°; in H₂O, oxygen has 2 bonds plus 2 lone pairs,
AX₂E₂, bent at 104.5°; in NH₃, nitrogen has 3 bonds plus 1 lone pair, AX₃E, trigonal pyramidal at 107°; in
CH₄, carbon has 4 bonds and no lone pair, AX₄, tetrahedral at 109.5°. Gillespie 1957 systematised VSEPR: a
lone pair occupies more space than a bonding pair, so bond angles are compressed stepwise, 109.5° → 107° →
104.5°. Worked derivation: judging the polarity of H₂O — each of the two O–H bonds has a dipole pointing
toward oxygen, and the bent geometry means the dipole vectors do not cancel, so the molecule has a net dipole
moment of about 1.85 D; although CO₂ has two polar C=O bonds, its linear geometry makes the vectors cancel
exactly, so the net dipole is zero. This is the classic distinction that bond polarity is not molecular
polarity, and it is also why the design of hydrophilic and hydrophobic sensor surfaces must consider both the
type of group and its orientation. Real case: a polydimethylsiloxane PDMS surface is dominated by methyl
groups (nonpolar C–H), has a water contact angle of about 110°, and is hydrophobic and prone to protein
adsorption; after oxygen-plasma treatment oxidises the surface to Si–OH (polar O–H), the contact angle falls
to nearly 0°, and both microfluidic-chip bonding and cell culture rely on this step to switch the surface
chemistry.

## Deep Dive 3 pH 計算與磷酸緩衝設計 pH and Phosphate Buffer Design

本節對應習題集第 3 部分（30 分）與實驗報告的配製計算。
pH 換 [H⁺]：pH 7.4 → 3.98×10⁻⁸ M；6.8 → 1.58×10⁻⁷ M；
5.5 → 3.16×10⁻⁶ M；8.2 → 6.31×10⁻⁹ M。
[H⁺] 換 pH：1×10⁻⁵ M → 5.00；3.16×10⁻⁸ M → 7.50；5×10⁻¹⁰ M → 9.30。
緩衝設計完整推導：目標 pH 7.2、pKa₂ = 7.21、總濃度 0.1 M、體積 100 mL。
比例 r = [HPO₄²⁻]/[H₂PO₄⁻] = 10^(−0.01) ≈ 0.977。
由 [HPO₄²⁻] + [H₂PO₄⁻] = 0.1 解得 [HPO₄²⁻] ≈ 0.0494 M、
[H₂PO₄⁻] ≈ 0.0506 M。100 mL 需 Na₂HPO₄（FW 141.96 g/mol）
0.00494 mol × 141.96 ≈ 0.701 g；
NaH₂PO₄（FW 119.98 g/mol）0.00506 mol × 119.98 ≈ 0.607 g。
緩衝容量 β ≈ 0.0576 mol·L⁻¹·pH⁻¹（接近最大值，因 pH ≈ pKa）。
實驗驗證：以 0.1 M HCl 每次加 1 mL 滴定 100 mL 緩衝液，
每次加入 0.1 mmol H⁺，理論 ΔpH ≈ 0.1 mmol / (0.0576 mol/L/pH × 0.1 L)
≈ 0.017 pH 單位；若實測跳變遠大於此，
應懷疑秤量、定容或 pH 計校準出錯，而非理論失效。
真實案例：細胞培養基常用 10–25 mM HEPES（pKa 約 7.5）補強緩衝，
因為培養箱外 CO₂ 逸失會令碳酸氫鹽培養基 pH 漂移至 7.8 以上，傷害細胞。

This section corresponds to Part 3 of the problem set (30 marks) and to the preparation calculations in the
laboratory report. Converting pH to [H⁺]: pH 7.4 → 3.98×10⁻⁸ M; 6.8 → 1.58×10⁻⁷ M; 5.5 → 3.16×10⁻⁶ M; 8.2 →
6.31×10⁻⁹ M. Converting [H⁺] to pH: 1×10⁻⁵ M → 5.00; 3.16×10⁻⁸ M → 7.50; 5×10⁻¹⁰ M → 9.30. Complete derivation
of the buffer design: target pH 7.2, pKa₂ = 7.21, total concentration 0.1 M, volume 100 mL. The ratio r =
[HPO₄²⁻]/[H₂PO₄⁻] = 10^(−0.01) ≈ 0.977. Solving [HPO₄²⁻] + [H₂PO₄⁻] = 0.1 gives [HPO₄²⁻] ≈ 0.0494 M and
[H₂PO₄⁻] ≈ 0.0506 M. For 100 mL, Na₂HPO₄ (FW 141.96 g/mol) requires 0.00494 mol × 141.96 ≈ 0.701 g, and
NaH₂PO₄ (FW 119.98 g/mol) requires 0.00506 mol × 119.98 ≈ 0.607 g. The buffer capacity is β ≈ 0.0576
mol·L⁻¹·pH⁻¹ (close to the maximum, because pH ≈ pKa). Experimental verification: titrating 100 mL of buffer
by adding 0.1 M HCl 1 mL at a time, each addition adds 0.1 mmol of H⁺, and the theoretical ΔpH ≈ 0.1 mmol /
(0.0576 mol/L/pH × 0.1 L) ≈ 0.017 pH units; if the measured jump is far larger than this, one should suspect
an error in weighing, making up to volume, or pH-meter calibration, rather than a failure of the theory. Real
case: cell-culture media often use 10–25 mM HEPES (pKa about 7.5) to strengthen buffering, because loss of CO₂
outside the incubator makes bicarbonate medium drift to a pH above 7.8 and harms the cells.

```python
# Buffer design helper: phosphate buffer, pKa2 = 7.21
import math

def design_buffer(ph_target, pka, c_total, volume_l):
    ratio = 10 ** (ph_target - pka)          # [A-] / [HA]
    c_base = c_total * ratio / (1 + ratio)   # HPO4 2-
    c_acid = c_total - c_base                # H2PO4 -
    mass_base = c_base * volume_l * 141.96   # Na2HPO4, g
    mass_acid = c_acid * volume_l * 119.98   # NaH2PO4, g
    beta = 2.303 * c_total * ratio / (1 + ratio) ** 2
    return ratio, c_base, c_acid, mass_base, mass_acid, beta

print(design_buffer(7.2, 7.21, 0.1, 0.100))
# ratio ~0.977, masses ~0.701 g and ~0.607 g, beta ~0.0576
```

## Deep Dive 4 動脈血氣判讀 Arterial Blood Gas Interpretation

本節對應習題集第 4 部分（20 分）。判讀三步：
先看 pH 定酸鹼血症，再看 PCO₂（呼吸成分，正常 35–45 mmHg）
與 HCO₃⁻（代謝成分，正常 22–26 mM）誰與 pH 方向一致定原發，
最後用預期代償公式檢查另一成分是否「跟得上」。
案例 1：pH 7.28（酸血症）、PCO₂ 50 mmHg（升高，酸性方向）、
HCO₃⁻ 24 mM（正常）。原發為呼吸性酸中毒；
急性代償預期 HCO₃⁻ 每 PCO₂ 升 10 mmHg 約升 1 mM，
即預期約 25 mM，實測 24 mM 相符，屬急性未代償（腎代償需 3–5 日）。
臨床情境：鴉片類藥物抑制呼吸、COPD 急性惡化或氣道阻塞。
案例 2：pH 7.52（鹼血症）、PCO₂ 28 mmHg（降低，鹼性方向）、
HCO₃⁻ 22 mM（正常下限）。原發為呼吸性鹼中毒；
急性預期 HCO₃⁻ 每 PCO₂ 跌 10 mmHg 約跌 2 mM，
PCO₂ 跌 12 mmHg 預期 HCO₃⁻ 約 21.6 mM，實測 22 mM 相符。
臨床情境：疼痛、焦慮或早期敗血症引起的過度換氣 hyperventilation。
工程連結：呼吸機 ventilator 與體外膜氧合 ECMO 的控制迴路
正是以 PCO₂ 與 pH 為回饋變量，判讀邏輯就是控制器的臨床規格書。

This section corresponds to Part 4 of the problem set (20 marks). Interpretation in three steps: first look at
the pH to determine acidaemia or alkalaemia, then look at PCO₂ (the respiratory component, normally 35–45
mmHg) and HCO₃⁻ (the metabolic component, normally 22–26 mM) to see which is consistent with the direction of
the pH and thereby identify the primary disorder, and finally use the expected-compensation formulae to check
whether the other component keeps up. Case 1: pH 7.28 (acidaemia), PCO₂ 50 mmHg (raised, in the acidic
direction), HCO₃⁻ 24 mM (normal). The primary disorder is respiratory acidosis; in acute compensation, HCO₃⁻
is expected to rise by about 1 mM for every 10 mmHg rise in PCO₂, that is, to about 25 mM, and the measured 24
mM agrees, so this is acute and uncompensated (renal compensation takes 3–5 days). Clinical settings: opioid
suppression of respiration, an acute exacerbation of COPD, or airway obstruction. Case 2: pH 7.52
(alkalaemia), PCO₂ 28 mmHg (lowered, in the alkaline direction), HCO₃⁻ 22 mM (the lower limit of normal). The
primary disorder is respiratory alkalosis; acutely, HCO₃⁻ is expected to fall by about 2 mM for every 10 mmHg
fall in PCO₂, so a PCO₂ fall of 12 mmHg predicts HCO₃⁻ of about 21.6 mM, and the measured 22 mM agrees.
Clinical settings: hyperventilation caused by pain, anxiety, or early sepsis. Engineering link: the control
loops of a ventilator and of extracorporeal membrane oxygenation ECMO use precisely PCO₂ and pH as feedback
variables, so the interpretation logic is the clinical specification for the controller.

```mermaid
sequenceDiagram
    participant Lung as Lung
    participant Blood as Blood
    participant Kidney as Kidney
    Lung->>Blood: CO2 rises to 50 mmHg
    Blood->>Blood: pH falls to 7.28
    Blood->>Kidney: acid signal over days
    Kidney->>Blood: retain HCO3 and excrete H plus
    Blood->>Blood: pH returns toward 7.40
```

## Deep Dive 5 官能基：葡萄糖、甘胺酸與 ATP Functional Groups in Biomolecules

本節對應習題集第 5 部分（20 分），也是短文 Option B 的基礎。
葡萄糖 C₆H₁₂O₆（環狀形式）：5 個羥基 hydroxyl（–OH，
既是氫鍵供體也是受體）、1 個環內醚鍵 ether（C–O–C，受體）；
開鏈形式另有 1 個醛基 aldehyde。羥基密集使葡萄糖極易溶於水
（約 909 g/L，25 °C），並能被己糖激酶辨認磷酸化。
甘胺酸 H₂N–CH₂–COOH：氨基 amino（–NH₂，鹼性，pKa 約 9.6）
與羧基 carboxyl（–COOH，酸性，pKa 約 2.34）；
在 pH 7.4 兩者同時電離成 ⁺H₃N–CH₂–COO⁻ 兩性離子 zwitterion，
淨電荷 0 卻高度極性，熔點高達約 233 °C 且不溶於有機溶劑。
ATP：腺嘌呤鹼基（芳香雜環，多個氮受體）、核糖（羥基）、
三磷酸鏈（磷酸基團 phosphate，pH 7.4 約帶 −4 電荷）；
末端磷酸酐鍵水解 ΔG°′ ≈ −30.5 kJ/mol，
細胞內實際值約 −50 kJ/mol，因為 ATP/ADP 比遠離平衡。
真實案例：抗癌藥甲氨蝶呤 methotrexate 保留葉酸的羧基與氨基排列
以佔據二氫葉酸還原酶活性位點，官能基的空間圖案而非分子式決定藥效；
改動一個甲基即可把維生素變成藥物，這正是官能基思維的力量。

This section corresponds to Part 5 of the problem set (20 marks) and is also the basis for essay Option B.
Glucose C₆H₁₂O₆ (ring form): 5 hydroxyl groups (–OH, both hydrogen-bond donors and acceptors) and 1 ring ether
bond (C–O–C, an acceptor); the open-chain form additionally has 1 aldehyde group. The dense hydroxyl groups
make glucose extremely soluble in water (about 909 g/L at 25 °C) and allow it to be recognised and
phosphorylated by hexokinase. Glycine H₂N–CH₂–COOH: an amino group (–NH₂, basic, pKa about 9.6) and a carboxyl
group (–COOH, acidic, pKa about 2.34); at pH 7.4 both ionise simultaneously to form the zwitterion
⁺H₃N–CH₂–COO⁻, which has a net charge of 0 yet is highly polar, melts at about 233 °C, and is insoluble in
organic solvents. ATP: an adenine base (an aromatic heterocycle with several nitrogen acceptors), ribose
(hydroxyl groups), and a triphosphate chain (phosphate groups, carrying a charge of about −4 at pH 7.4);
hydrolysis of the terminal phosphoanhydride bond has ΔG°′ ≈ −30.5 kJ/mol, and the actual intracellular value
is about −50 kJ/mol because the ATP/ADP ratio is far from equilibrium. Real case: the anticancer drug
methotrexate retains the arrangement of carboxyl and amino groups of folate in order to occupy the active site
of dihydrofolate reductase, so the spatial pattern of functional groups rather than the molecular formula
determines drug efficacy; changing a single methyl group can turn a vitamin into a drug, and this is the power
of functional-group thinking.

```mermaid
classDiagram
    class Glucose {
        +hydroxyl x5
        +ether ring
        +aldehyde open chain
    }
    class Glycine {
        +amino group
        +carboxyl group
        +zwitterion at pH 7.4
    }
    class ATP {
        +adenine base
        +ribose hydroxyls
        +triphosphate chain
    }
    Glucose --> ATP : metabolism produces
    Glycine --> ATP : building blocks compared
```

## 詳解 1 矽為何不能取代碳 Silicon versus Carbon

碳 2p 軌域半徑小，與另一碳的 p–p 側向重疊有效，
可形成穩定的 C=C、C≡C 與芳香 π 系統，支撐多樣骨架；
矽 3p 軌域大而彌散，Si=Si 雙鍵極弱且易聚合，
而 Si–O 鍵（約 466 kJ/mol）遠強於 Si–Si（約 226 kJ/mol），
故矽在含氧環境自發走向 SiO₂ 與矽氧烷網絡。
含意：生命選碳是軌域尺寸的結果；
BME 選矽膠 PDMS 則是利用 Si–O 骨架的化學惰性與柔軟性，
兩者是同一套成鍵邏輯的兩面。

The carbon 2p orbital has a small radius, so its lateral p–p overlap with another carbon is effective and can
form stable C=C and C≡C bonds and aromatic π systems, supporting diverse skeletons; the silicon 3p orbital is
large and diffuse, the Si=Si double bond is extremely weak and prone to polymerisation, and the Si–O bond
(about 466 kJ/mol) is far stronger than Si–Si (about 226 kJ/mol), so in an oxygen-containing environment
silicon spontaneously moves toward SiO₂ and siloxane networks. Implication: life's choice of carbon is a
result of orbital size; BME's choice of silicone PDMS exploits the chemical inertness and flexibility of the
Si–O skeleton, and the two are two sides of the same bonding logic.

## 詳解 2 分類標籤的誤導邊界 When Bond Labels Mislead

CHCl₃ 中三個氯的吸電子效應經碳傳到 C–H，
令該氫帶部分正電荷，可與受體形成弱氫鍵（約 5–10 kJ/mol），
溶解行為不能只看單鍵 Δχ = 0.35。
正確做法是看整個分子的偶極矩、氫鍵供受體數目與 logP：
氯仿 logP 約 1.97，仍偏疏水，但比甲烷（logP 約 1.09 的氣體）
的溶劑行為複雜得多。標籤適合初篩，定量設計要用分子層級參數。

In CHCl₃, the electron-withdrawing effect of the three chlorine atoms is transmitted through carbon to the C–H
bond, giving that hydrogen a partial positive charge so that it can form a weak hydrogen bond with an acceptor
(about 5–10 kJ/mol), and its dissolution behaviour cannot be judged from the single-bond Δχ = 0.35 alone. The
correct approach is to look at the dipole moment of the whole molecule, the numbers of hydrogen-bond donors
and acceptors, and logP: chloroform has logP of about 1.97 and is still rather hydrophobic, but its solvent
behaviour is far more complex than that of methane (a gas with logP of about 1.09). Labels are suitable for
initial screening, while quantitative design requires molecule-level parameters.

## 詳解 3 為何 40 nM 的變化如此重要 Why Nanomolar Changes Matter

蛋白質的組胺酸殘基 pKa 約 6.0–7.0，恰在生理 pH 附近，
pH 跌 0.3 單位可令大量殘基質子化，改變電荷與構象；
血紅蛋白的 Bohr 效應正是利用 pH 下跌降低氧親和力以卸氧到組織。
同時 [H⁺] 相對變化才是關鍵：7.4 → 7.1 是 [H⁺] 翻倍（40 → 79 nM），
酶促反應速率與離子通道開閉對相對變化敏感，
絕對摩爾數小只是因為水本身 [H⁺] 基準極低（pH 7 為 100 nM）。

The histidine residues of proteins have pKa of about 6.0–7.0, exactly near physiological pH, so a fall of 0.3
pH units can protonate large numbers of residues and change charge and conformation; the Bohr effect of
haemoglobin precisely exploits a fall in pH to reduce oxygen affinity and unload oxygen to the tissues. At the
same time, the relative change in [H⁺] is what matters: 7.4 → 7.1 is a doubling of [H⁺] (40 → 79 nM), enzyme
reaction rates and ion-channel opening and closing are sensitive to relative changes, and the absolute number
of moles is small only because the baseline [H⁺] of water itself is extremely low (pH 7 is 100 nM).

## 詳解 4 目標 pH 偏離 pKa 的代價 Cost of Working Away from pKa

pH 6.2 時比例 r = 10^(6.2−7.21) ≈ 0.098，
β = 2.303 × 0.1 × r/(1+r)² ≈ 0.0187 mol·L⁻¹·pH⁻¹，
只有最大值的約 32%；pH 8.2 時 r ≈ 9.77，β 同樣約 0.019。
同時配製誤差敏感度上升：比例極端時，
秤量小質量鹽的相對誤差直接放大成 pH 誤差，
且緩衝對一個方向（加酸或加鹼）的防禦近乎耗盡。
結論：選緩衝劑的第一原則是 pKa 在目標 pH ± 0.5 之內，
磷酸鹽適合 7.2、HEPES 適合 7.5、醋酸鹽（pKa 4.76）適合酸性範圍。

At pH 6.2, the ratio r = 10^(6.2−7.21) ≈ 0.098 and β = 2.303 × 0.1 × r/(1+r)² ≈ 0.0187 mol·L⁻¹·pH⁻¹, only
about 32% of the maximum; at pH 8.2, r ≈ 9.77 and β is likewise about 0.019. At the same time, sensitivity to
preparation error rises: when the ratio is extreme, the relative error in weighing the small mass of salt is
directly amplified into a pH error, and the buffer's defence in one direction (against added acid or added
base) is almost exhausted. Conclusion: the first principle in choosing a buffering agent is that its pKa
should be within the target pH ± 0.5; phosphate suits 7.2, HEPES suits 7.5, and acetate (pKa 4.76) suits the
acidic range.

## 詳解 5 開放系統如何救活碳酸氫鹽 Open-System Buffering

封閉試管中加酸：H⁺ + HCO₃⁻ → CO₂ + H₂O，CO₂ 累積推高 PCO₂，
按 Henderson–Hasselbalch 形式 pH = 6.1 + log([HCO₃⁻]/(0.03 × PCO₂))，
分子跌、分母升，pH 雙重下跌。
活體內肺把 CO₂ 呼出，分母被鉗制在約 40 mmHg，
pH 只隨 [HCO₃⁻] 單獨變化，有效容量放大约一個數量級；
腎再以數日尺度調節 [HCO₃⁻] 本身。
數字驗證：正常 [HCO₃⁻] 24 mM、PCO₂ 40，
pH = 6.1 + log(24/1.2) = 6.1 + 1.30 = 7.40，與實測吻合。

When acid is added in a sealed test tube, H⁺ + HCO₃⁻ → CO₂ + H₂O, and accumulating CO₂ raises PCO₂; in the
Henderson–Hasselbalch form pH = 6.1 + log([HCO₃⁻]/(0.03 × PCO₂)), the numerator falls and the denominator
rises, so the pH falls doubly. In the living body the lungs exhale CO₂, the denominator is clamped at about 40
mmHg, and the pH changes only with [HCO₃⁻] alone, amplifying the effective capacity by about an order of
magnitude; the kidneys then regulate [HCO₃⁻] itself on a timescale of days. Numerical verification: with
normal [HCO₃⁻] of 24 mM and PCO₂ of 40, pH = 6.1 + log(24/1.2) = 6.1 + 1.30 = 7.40, which agrees with
measurement.

## 詳解 6 案例 1 的定量證明 Quantitative Proof for Case 1

pH 7.28 < 7.35 為酸血症；PCO₂ 50 > 45 為呼吸性酸負荷；
HCO₃⁻ 24 在正常範圍，代謝成分無原發異常。
急性呼吸性酸中毒預期：ΔHCO₃⁻ ≈ +1 mM / 每 +10 mmHg PCO₂，
PCO₂ 升 10 mmHg，預期 HCO₃⁻ ≈ 25 mM，實測 24 mM 在誤差內；
若是慢性，預期升幅約 +3.5 mM / 10 mmHg，即約 27.5 mM，
實測明顯低於此，故判定急性、腎代償未發生。
反證：若原發是代謝性酸中毒，HCO₃⁻ 應先下跌且 PCO₂ 代償性下降，
與數據方向相反，排除。

pH 7.28 < 7.35 indicates acidaemia; PCO₂ 50 > 45 indicates a respiratory acid load; HCO₃⁻ 24 is within the
normal range, so the metabolic component shows no primary abnormality. The expectation in acute respiratory
acidosis is ΔHCO₃⁻ ≈ +1 mM per +10 mmHg PCO₂; PCO₂ has risen by 10 mmHg, so the expected HCO₃⁻ is about 25 mM
and the measured 24 mM is within error; if it were chronic, the expected rise would be about +3.5 mM / 10
mmHg, that is, about 27.5 mM, and the measured value is clearly below this, so it is judged acute with renal
compensation not yet occurring. Counter-proof: if the primary disorder were metabolic acidosis, HCO₃⁻ should
fall first and PCO₂ should fall in compensation, which is opposite to the direction of the data, so that is
excluded.

## 詳解 7 官能基種類與實際電荷狀態 Group Identity versus Charge State

官能基「種類」是結構標籤，「電荷狀態」由 pH 與 pKa 的相對位置決定：
羧基 pKa 約 4–5，在 pH 7.4 幾乎全為 COO⁻；
氨基 pKa 約 9–10，在 pH 7.4 幾乎全為 NH₃⁺；
磷酸基團 pKa₂ 約 7.2，在 pH 7.4 約六成帶第二個負電荷。
葡萄糖羥基 pKa 約 12–14，生理 pH 下保持中性，只作氫鍵；
ATP 因此帶約 −4 電荷，被脂質雙層排斥而困在細胞內——
這正是細胞把能量貨幣「鎖」在需要它的地方的化學策略，
藥物設計中帶電基團同樣決定分子能否穿膜或被轉運蛋白處理。

The type of a functional group is a structural label, whereas its charge state is determined by the relative
positions of pH and pKa: a carboxyl group has pKa of about 4–5 and at pH 7.4 is almost entirely COO⁻; an amino
group has pKa of about 9–10 and at pH 7.4 is almost entirely NH₃⁺; a phosphate group has pKa₂ of about 7.2 and
at pH 7.4 about six-tenths of it carries the second negative charge. The hydroxyl groups of glucose have pKa
of about 12–14, remain neutral at physiological pH, and only take part in hydrogen bonding; ATP therefore
carries a charge of about −4, is repelled by the lipid bilayer, and is trapped inside the cell — this is
precisely the chemical strategy by which the cell locks its energy currency where it is needed, and in drug
design charged groups likewise determine whether a molecule can cross a membrane or be handled by transporter
proteins.

## 詳解 8 水的恩賜與感測器的詛咒同源 Water and Biosensor Limits

水介電常數約 80，屏蔽電荷使鹽類解離、蛋白質摺疊；
但同一高離子強度環境（約 0.15 M）令 Debye 屏蔽長度只有約 0.7 nm，
場效應電晶體 FET 感測器表面結合的蛋白質（尺寸 5–15 nm）
其電荷大部分被屏蔽，訊號大幅衰減。
氫鍵網絡同時驅動疏水效應：非極性表面在水中會吸附蛋白質以減少界面，
造成非特異訊號。對策包括抗污染塗層（如 PEG、兩性離子聚合物）、
稀釋樣本降低離子強度、或改用光學／機械式傳感而非電荷傳感——
短文 Option C 的創新提案應明確對應其中一條物理限制。

Water has a dielectric constant of about 80, and its shielding of charge allows salts to dissociate and
proteins to fold; but the same high-ionic-strength environment (about 0.15 M) makes the Debye shielding length
only about 0.7 nm, so most of the charge of a protein bound to the surface of a field-effect transistor FET
sensor (protein size 5–15 nm) is shielded and the signal is greatly attenuated. The hydrogen-bond network
simultaneously drives the hydrophobic effect: a nonpolar surface in water adsorbs protein to reduce the
interface, causing nonspecific signals. Countermeasures include antifouling coatings (such as PEG and
zwitterionic polymers), diluting the sample to lower the ionic strength, or switching to optical or mechanical
sensing rather than charge sensing — the innovative proposal in essay Option C should correspond explicitly to
one of these physical limits.

## 詳解 9 pH 計誤差傳播 pH Meter Error Propagation

pH 電極斜率理論值 25 °C 約 59.16 mV/pH、37 °C 約 61.5 mV/pH。
若以 25 °C 校準、量 37 °C 樣本而儀器無溫度補償，
pH 7.2 附近誤差可達約 0.1–0.2 單位，足以把「配製成功」
誤判為失敗。老化電極斜率跌至理論值 90% 時，
離校準點越遠誤差越大，故實驗要求三點校準（pH 4、7、10）
並記錄斜率百分比；報告討論部分應把斜率、溫度與漂移
列為誤差來源，並用滴定曲線形狀交叉驗證，而非只報單點 pH。

The theoretical slope of a pH electrode is about 59.16 mV/pH at 25 °C and about 61.5 mV/pH at 37 °C. If it is
calibrated at 25 °C and used to measure a 37 °C sample without temperature compensation in the instrument, the
error near pH 7.2 can reach about 0.1–0.2 units, enough to misjudge a successful preparation as a failure.
When the slope of an ageing electrode falls to 90% of the theoretical value, the error grows the farther one
is from the calibration point, so the experiment requires three-point calibration (pH 4, 7, and 10) and
recording of the slope percentage; the discussion section of the report should list slope, temperature, and
drift as sources of error and cross-check with the shape of the titration curve, rather than reporting only a
single-point pH.

## 詳解 10 為何供體比受體更傷吸收 Donors versus Acceptors

氫鍵供體（–OH、–NH）在水中被強力溶劑化，
進入膜的非極性核心前必須先「脫水」，
每個供體的去溶劑化代價約 15–25 kJ/mol 量級，
且膜內無對應受體補償；受體（羰基氧、醚氧）溶劑化較弱、
代價較低。Lipinski 1997 因此把供體上限壓到 5、受體放寬到 10。
工程對策包括前藥遮蔽供體（如酯化羧基）、
分子內氫鍵 intramolecular H-bond 自我遮蔽，
這也是環孢素等「違規藥物」仍能口服吸收的物理解釋。

Hydrogen-bond donors (–OH and –NH) are strongly solvated in water and must first be dehydrated before entering
the nonpolar core of a membrane; the desolvation cost of each donor is on the order of 15–25 kJ/mol, and there
is no corresponding acceptor inside the membrane to compensate, whereas acceptors (carbonyl oxygen and ether
oxygen) are more weakly solvated and cost less. Lipinski 1997 therefore pressed the donor limit down to 5 and
relaxed the acceptor limit to 10. Engineering countermeasures include masking donors with a prodrug (such as
esterifying a carboxyl group) and self-masking through an intramolecular H-bond, which is also the physical
explanation for why rule-violating drugs such as ciclosporin can still be absorbed orally.

```mermaid
flowchart LR
    A[Problem set] --> E[Week 1 submission]
    B[Essay] --> E
    C[Buffer lab] --> F[Week 2 submission]
    D[Presentation] --> F
    E --> G[Feedback and revision]
    F --> G
```

## 交付物 1 詳情與評分表 Deliverable 1 Details and Rubric

習題集五部分分數分配：電子組態 10 分、化學鍵分析 20 分、
pH 與緩衝計算 30 分、血氣判讀 20 分、官能基 20 分，合共 100 分。
每題必須展示逐步運算 step-by-step working，
有效數字 significant figures 與科學記數法正確，
單位齊全。範例格式 Sample answer format：

The marks for the five parts of the problem set are allocated as follows: electron configuration 10 marks,
chemical-bond analysis 20 marks, pH and buffer calculations 30 marks, blood-gas interpretation 20 marks, and
functional groups 20 marks, for a total of 100 marks. Every question must show step-by-step working, with
correct significant figures and scientific notation and complete units. Sample answer format:

```text
Section 3.2: pH Calculation
Given: [H+] = 1 x 10^-5 M
Using: pH = -log[H+]
Solution: pH = -log(1 x 10^-5) = -(-5) = 5
Answer: pH = 5.00
```

評分表 Rubric（百分比）：

Rubric (percentages):

- [ ] 五部分全部作答 All 5 sections attempted（10%）
  All 5 sections attempted (10%).
- [ ] Henderson–Hasselbalch 方程應用正確（20%）
  The Henderson–Hasselbalch equation is applied correctly (20%).
- [ ] 電負度計算準確、單位正確（20%）
  Electronegativity calculations are accurate and units are correct (20%).
- [ ] 有效數字與科學記數法恰當（10%）
  Significant figures and scientific notation are appropriate (10%).
- [ ] 每步運算清晰展示（20%）
  Every step of the working is shown clearly (20%).
- [ ] 血氣判讀正確（20%）
  The blood-gas interpretation is correct (20%).

## 交付物 2 詳情與評分表 Deliverable 2 Lab Report and Rubric

背景 Background：血液碳酸氫鹽緩衝維持 pH 7.35–7.45；
本實驗配製細胞內式的磷酸緩衝並實測其容量。
目標 Objectives：配製 100 mL、0.1 M、pH 7.2 磷酸緩衝；
pH 計驗證；以 0.1 M HCl 逐 1 mL 滴定測容量；理論與實測對照。
材料 Materials：Na₂HPO₄（FW 141.96 g/mol）、NaH₂PO₄（FW 119.98 g/mol）、
0.1 M HCl、0.1 M NaOH、pH 計、量筒、燒杯、磁力攪拌器。
程序 Procedure：計算兩鹽質量（見 Deep Dive 3：約 0.701 g 與 0.607 g）；
以約 80 mL 蒸餾水溶解後定容至 100 mL；
pH 計以 pH 4、7、10 標準液校準；量度實際 pH；
逐 1 mL 加 HCl 並記錄 pH；繪滴定曲線 titration curve。
報告結構 Report sections：標題與摘要（≤100 words）、
引言（500 words，含方程推導與磷酸緩衝生理意義）、
材料與方法（300 words）、結果（數據表、滴定曲線、理論對照）、
討論（400 words，誤差來源、容量分析、生物相關性）、
結論（150 words）、參考文獻（至少 3 篇）。

Background: blood bicarbonate buffering maintains pH 7.35–7.45; in this experiment an intracellular-style
phosphate buffer is prepared and its capacity is measured. Objectives: prepare 100 mL of 0.1 M phosphate
buffer at pH 7.2; verify it with a pH meter; measure its capacity by titrating with 0.1 M HCl in 1 mL
increments; and compare theory with measurement. Materials: Na₂HPO₄ (FW 141.96 g/mol), NaH₂PO₄ (FW 119.98
g/mol), 0.1 M HCl, 0.1 M NaOH, a pH meter, a measuring cylinder, a beaker, and a magnetic stirrer. Procedure:
calculate the masses of the two salts (see Deep Dive 3: about 0.701 g and 0.607 g); dissolve them in about 80
mL of distilled water and then make up to 100 mL; calibrate the pH meter with pH 4, 7, and 10 standard
solutions; measure the actual pH; add HCl 1 mL at a time and record the pH; and plot the titration curve.
Report sections: title and abstract (≤100 words), introduction (500 words, including derivation of the
equations and the physiological significance of phosphate buffering), materials and methods (300 words),
results (data table, titration curve, and comparison with theory), discussion (400 words, sources of error,
capacity analysis, and biological relevance), conclusion (150 words), and references (at least 3).

評分表 Rubric（百分比）：

Rubric (percentages):

- [ ] 標題與摘要清楚概括目的與發現（5%）
  The title and abstract clearly summarise the purpose and findings (5%).
- [ ] 計算準確、有效數字恰當（20%）
  Calculations are accurate and significant figures are appropriate (20%).
- [ ] 數據表完整並附單位（10%）
  The data table is complete and includes units (10%).
- [ ] 滴定曲線標示正確（10%）
  The titration curve is labelled correctly (10%).
- [ ] 誤差討論具批判性（15%）
  The discussion of error is critical (15%).
- [ ] 連結生物系統（10%）
  Connections are made to biological systems (10%).
- [ ] 科學寫作風格恰當（10%）
  The scientific writing style is appropriate (10%).
- [ ] 參考文獻格式正確（5%）
  The reference format is correct (5%).
- [ ] 原始數據、無捏造結果（15%）
  Raw data are given, with no fabricated results (15%).

## 交付物 3 詳情與評分表 Deliverable 3 Essay and Rubric

短文 800–1000 words，三選一：
Option A「血液 pH 化學與臨床含意」——碳酸氫鹽機制、
酸／鹼中毒後果、BME 方案（人工緩衝、透析）；
Option B「藥物設計中的官能基」——選 2–3 種 FDA 批准藥物，
分析溶解度、受體結合、代謝穩定性與 Lipinski 1997 Rule of 5；
Option C「水：生命與生物裝置的基礎」——水的生物角色、
水基生物感測器挑戰、利用水性質的工程創新。
要求 Requirements：至少 5 個 Week 1 術語、至少 2 條附解釋的方程、
至少 3 個來源引用；雙倍行距、Times New Roman 12pt、1 吋邊距。

The essay is 800–1000 words, with a choice of one of three options: Option A, Blood pH Chemistry and Clinical
Implications — the bicarbonate mechanism, the consequences of acidosis and alkalosis, and a BME solution
(artificial buffering or dialysis); Option B, Functional Groups in Drug Design — choose 2–3 FDA-approved drugs
and analyse solubility, receptor binding, metabolic stability, and the Rule of 5 of Lipinski 1997; Option C,
Water: The Foundation of Life and Biomedical Devices — the biological role of water, the challenges of water-
based biosensors, and an engineering innovation that exploits the properties of water. Requirements: at least
5 Week 1 terms, at least 2 equations with explanations, and at least 3 cited sources; double spacing, Times
New Roman 12pt, and 1-inch margins.

評分表 Rubric（百分比）：

Rubric (percentages):

- [ ] 引言有清晰論點 thesis statement（10%）
  The introduction has a clear thesis statement (10%).
- [ ] 術語使用準確（20%）
  Terminology is used accurately (20%).
- [ ] 結構邏輯、過渡流暢（15%）
  The structure is logical and the transitions are smooth (15%).
- [ ] 理解深度超越背誦（20%）
  The depth of understanding goes beyond memorisation (20%).
- [ ] 含 BME 應用／工程視角（15%）
  A BME application or engineering perspective is included (15%).
- [ ] 引用與參考文獻恰當（10%）
  Citations and references are appropriate (10%).
- [ ] 文法、拼寫與格式（10%）
  Grammar, spelling, and formatting (10%).

## 交付物 4 詳情與評分表 Deliverable 4 Presentation and Rubric

小組 2–3 人，10 分鐘匯報加 5 分鐘問答，題目五選一：
神經傳導 nerve conduction（離子梯度、膜電位）、
肌肉收縮 muscle contraction（鈣訊號、ATP 水解）、
血液凝固 blood clotting（酶級聯、鈣輔因子）、
酶催化 enzyme catalysis（活性位點、過渡態）、
光合作用 photosynthesis（光反應、電子傳遞）。
投影片結構 Slides：1 標題與組員；2–3 化學基礎；
4–5 生物機制；6–7 臨床／工程應用；8 總結；9 參考文獻。
設計指引 Design：一致配色、至少 3 幅圖表、
每頁文字不超過 30 words、專業字體（Calibri 或 Arial）。

Groups of 2–3 students give a 10-minute presentation plus 5 minutes of questions and answers, choosing one of
five topics: nerve conduction (ion gradients and membrane potential), muscle contraction (calcium signalling
and ATP hydrolysis), blood clotting (enzyme cascades and calcium as a cofactor), enzyme catalysis (active
sites and transition states), and photosynthesis (light reactions and electron transfer). Slide structure: 1,
title and group members; 2–3, chemical foundations; 4–5, biological mechanism; 6–7, clinical or engineering
applications; 8, summary; 9, references. Design guidance: a consistent colour scheme, at least 3 figures or
tables, no more than 30 words of text per slide, and a professional font (Calibri or Arial).

評分表 Rubric（百分比）：

Rubric (percentages):

- [ ] 內容科學準確（25%）
  The content is scientifically accurate (25%).
- [ ] 講解清晰（20%）
  The explanation is clear (20%).
- [ ] 視覺設計與組織（15%）
  Visual design and organisation (15%).
- [ ] BME／工程連結（15%）
  BME or engineering connections (15%).
- [ ] 時間管理（10%）
  Time management (10%).
- [ ] 團隊分工（10%）
  Teamwork and division of labour (10%).
- [ ] 問答應對（5%）
  Handling of questions and answers (5%).

## 提交前檢查清單 Submission Checklist

- [ ] 習題集五部分完成並展示運算 Problem set complete with working
  The five parts of the problem set are complete and the working is shown.
- [ ] 實驗報告各節齊全並附原始數據 Lab report with raw data
  Every section of the laboratory report is complete and raw data are included.
- [ ] 短文字數核實、引用齊全 Essay word count and citations checked
  The essay word count has been verified and the citations are complete.
- [ ] 投影片 PDF 附講者備註 Slides PDF with speaker notes
  The slides PDF includes speaker notes.
- [ ] 檔名格式 `W01_[DeliverableName]_[StudentID].ext`
  The filename format is `W01_[DeliverableName]_[StudentID].ext`.
- [ ] 學術誠信聲明已簽署（如適用）Plagiarism declaration signed if required
  The academic-integrity plagiarism declaration has been signed, if applicable.
- [ ] 所有 pH、濃度、質量數值經單位與有效數字覆核
  All pH, concentration, and mass values have been checked for units and significant figures.
- [ ] 圖表軸標籤、單位與圖例齊全，滴定曲線可讀
  Figure axis labels, units, and legends are complete, and the titration curve is readable.

## 參考學者與年份 Scholar References

- Lewis 1916 — 共價鍵與八隅體概念的提出者。
  Lewis 1916 — originator of the concepts of the covalent bond and the octet.
- Pauling 1932 — 電負度標度與鍵的離子性估算。
  Pauling 1932 — the electronegativity scale and the estimate of bond ionic character.
- Henderson 1908 — 緩衝方程的原始推導。
  Henderson 1908 — the original derivation of the buffer equation.
- Hasselbalch 1917 — 緩衝方程的對數形式。
  Hasselbalch 1917 — the logarithmic form of the buffer equation.
- Sorensen 1909 — pH 標度的引入（Sørensen）。
  Sorensen 1909 — introduction of the pH scale (Sørensen).
- Bronsted 1923 — 酸鹼的質子轉移定義（Brønsted）。
  Bronsted 1923 — the proton-transfer definition of acids and bases (Brønsted).
- Lowry 1923 — 與 Brønsted 同年獨立提出相同定義。
  Lowry 1923 — independently proposed the same definition in the same year as Brønsted.
- Gillespie 1957 — VSEPR 分子幾何理論的系統化。
  Gillespie 1957 — systematisation of VSEPR molecular-geometry theory.
- Nernst 1889 — 濃度差與電位的換算方程。
  Nernst 1889 — the equation converting concentration differences into potentials.
- Hodgkin 1952 — 動作電位離子機制的實驗基礎。
  Hodgkin 1952 — the experimental basis of the ionic mechanism of the action potential.
- Huxley 1952 — 與 Hodgkin 共同建立神經傳導模型。
  Huxley 1952 — built the model of nerve conduction jointly with Hodgkin.
- Lipinski 1997 — 口服藥物 Rule of 5 經驗規則。
  Lipinski 1997 — the empirical Rule of 5 for oral drugs.

本週所有交付物最終指向同一種工程思維：
先用化學算清楚「分子會做甚麼」，
再用生理與裝置設計回答「我們如何利用或補償它」。
把每一條方程的變量、單位與適用範圍寫清楚，
就是 BMED1207 第一週最值得帶走的習慣。

All of this week's deliverables ultimately point to the same engineering way of thinking: first use chemistry
to calculate clearly what a molecule will do, and then use physiology and device design to answer how we can
exploit or compensate for it. Writing out clearly the variables, units, and range of applicability of every
equation is the habit most worth taking away from the first week of BMED1207.
