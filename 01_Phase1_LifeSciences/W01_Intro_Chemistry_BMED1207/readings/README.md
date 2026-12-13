# Week 1 Readings — BME Intro + Chemistry Foundations

> 課程定位：HKU BMED1207 Introductory Chemistry for BME Students，Week 1。
> 本頁是 annotated reading guide（註解式閱讀指南），不是把書單抄一次。
> 讀法是：先建立化學鍵、酸鹼、水與碳骨架四個圖像，再用計算驗證，
> 最後把每一條概念連到 biomedical engineering（生物醫學工程，BME）
> 的感測、材料、藥物傳遞與生理緩衝問題。讀完應能做 BMED1207
> Quiz 1（Week 3，bond types 與 pH calculations）及準備 BMED2206
> Lab Report 1（buffer preparation and analysis）的前置計算。

## 本週學習目標 Learning Objectives

完成本週閱讀後，你應該能夠：

1. 指出六種 bioessential elements（生物必需元素）C、H、O、N、P、S，
   並解釋它們為何能組成蛋白質、核酸、脂質與醣類。
2. 把 chemical bonds（化學鍵）分為 covalent（共價，polar／nonpolar）、
   ionic（離子）與 hydrogen bond（氫鍵），並用 electronegativity（電負度）差異預測鍵的極性與水溶性。
3. 應用 Henderson-Hasselbalch equation 處理 buffer（緩衝液）問題，
   包括配製比例、加酸加鹼後的 pH 變化與 buffer capacity（緩衝容量）。
4. 解釋 water（水）為何是生命溶劑：cohesion（內聚）、high specific
   heat（高比熱）、solvent properties（溶劑性質）與 hydrophobic effect（疏水效應）。
5. 在生物分子中辨認 functional groups（官能基）：-OH、-COOH、
   -NH2、-SH、-PO4，並預測它們在生理 pH 7.4 下的電荷狀態。

一個貫穿全週的工程問題是：人體血液 pH 只容許約 7.35–7.45，偏離 0.3 個單位已可危及生命；但細胞每秒產生大量 CO2 與乳酸。化學如何用弱酸與其共軛鹼把 pH 鎖住？這個問題的答案，就是本週所有閱讀的交匯點。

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
- **Lehninger Principles of Biochemistry, 8th ed.**（Nelson & Cox,
  2021）Chapter 1 The Foundations of Biochemistry：把化學放回細胞尺度，特別留意 weak interactions（弱作用力）在水中的能量尺度表（氫鍵約 12–30 kJ/mol、van der Waals 約 0.4–4 kJ/mol、共價鍵約 200–460 kJ/mol）。預計 60 分鐘，重點是能量數量級。
- **Chemistry: The Central Science, 15th ed.**（Brown et al., 2018）
  Chapters 2、7、8、16：原子結構、週期趨勢、鍵結與酸鹼平衡。這是計算的後盾；Chapter 16 的 buffer 例題要親手重算，不要只看答案。預計 120 分鐘，分兩次讀。

### HKU Course Materials 課程材料

- BMED1207 Introductory Chemistry for BME Students（Course Outline,
  HKU）：確認 Quiz 1 範圍與 lab safety 要求，閱讀時對照本頁目標。
- BMED2206 Biological Chemistry for Engineers（Course Outline, HKU）：
  本週的 buffer 計算會直接用在 Lab Report 1，配製前先算比例，不要到實驗室才試錯。

### Key Papers 關鍵論文（註解）

1. **Pauling 1932**「The Nature of the Chemical Bond」，
   *Journal of the American Chemical Society* 54(3), 988–1003。
   這是 electronegativity scale 與 resonance（共振）概念的源頭。只需讀懂：電負度差越大，鍵的離子性越強。現代數值中O 為 3.44、N 為 3.04、C 為 2.55、H 為 2.20、S 為 2.58。
2. **Henderson 1908** 提出酸鹼平衡的定量關係，後經
   **Hasselbalch 1917** 改寫成對數形式，即今日的
   Henderson-Hasselbalch equation。原書單列的 Henderson 1928
   *The Fitness of the Environment* 是他把緩衝概念推廣到
   生理與環境的著作，值得看其「環境適合生命」的論證方式，但公式本身應追溯到 1908 與 1917 兩步。
3. **Singer 1972** 與 **Nicolson 1972**「The Fluid Mosaic Model
   of the Structure of Cell Membranes」，*Science* 175, 720–731。它把本週的 hydrophobic effect 變成細胞膜結構：磷脂雙層約 4 nm 厚，疏水尾向內、親水頭向外，蛋白質如冰山浮其中。讀這篇是為了明白：膜不是牆，而是一層可流動的化學界面。

### Online Resources 線上資源（註解）

- Khan Academy Chemical Bonds：用來快速複習 bond types 與
  electronegativity，適合在讀 Campbell 前熱身 20 分鐘。
- Khan Academy Acids and Bases：pH、buffers、Henderson-Hasselbalch
  的練習題質量高，做錯的題要寫下錯在概念還是對數運算。
- MIT OpenCourseWare Chemistry of Biomolecules（MIT 5.07SC
  Biochemistry）：大學程度的補充，挑 weak interactions 一節。
- Khan Academy Water and Life：氫鍵與水性質的視覺化講解。
- PhET pH Scale（University of Colorado）：互動模擬，
  拖動濃度滑桿觀察 pH 是對數尺度——濃度變 10 倍，pH 只變 1。

### Supplementary Reading 補充閱讀

- **Atkins 2020** 與 Jones 合著 *Chemical Principles: The Quest
  for Insight*, 7th ed.：熱力學角度補充，特別是 Gibbs energy與平衡常數的關係。
- Cox 與 Lehninger 的 *Principles of Biochemistry*（2021）Chapter 1：
  與主教材 Lehninger 同源，二選一精讀即可，避免重複。
- Wikipedia Acid dissociation constant：查 Ka 數值的快速入口，
  但引用進 lab report 前要回查教科書或原始文獻，維基只作索引。

### Pre-Lab Reading 實驗前閱讀

- Laboratory safety guidelines for BMED1207（HKU）：護目鏡、
  實驗袍、廢液分類是硬性要求，進 lab 前讀完並簽署確認。
- Safe handling of acids, bases, and organic solvents：濃酸入水、
  不可水入濃酸；有機溶劑遠離火源；皮膚接觸先沖水 15 分鐘。緩衝液配製常用 HCl 與 NaOH 調 pH，滴加要慢並持續攪拌與量測。

## 5 個核心心智模型

### 模型 1：電負度差決定鍵的性格（Pauling 1932）

機制：Pauling 1932 把原子吸引電子的能力量化。電負度差ΔEN 小於約 0.5 多為 nonpolar covalent；0.5–1.7 為 polar covalent；大於約 1.7 離子性佔主導。O–H 的 ΔEN = 3.44 − 2.20 = 1.24，所以水分子有強偶極；C–H 的 ΔEN = 0.35，近乎非極性。BME 應用：設計 hydrogel（水凝膠）或感測器表面時，含 -OH、
-COOH 的表面親水、抗蛋白吸附；含長烷基鏈的表面疏水、
易吸附蛋白質。具體數字：水分子的偶極矩 1.85 D，介電常數約 80（25 °C），這正是它能溶解 NaCl 的原因——靜電作用被削弱約 80 倍。

### 模型 2：弱作用力的集體效應（Lewis 1916；Kauzmann 1959）

機制：Lewis 1916 提出共用電子對的共價鍵圖像；但生物大分子的形狀主要由大量弱作用力決定。單一氫鍵在水中淨貢獻只有約 2–6 kJ/mol（因為要先打斷水–水氫鍵），但 DNA 每個鹼基對有 2–3 條氫鍵，整條鏈疊加後極穩定，同時又容許解旋複製。Kauzmann 1959 指出疏水效應主要來自熵：非極性表面使水分子排列有序，聚集後釋放水分子、熵增加。BME 應用：蛋白質摺疊、藥物與受體結合、細胞膜自組裝都靠這套「弱而多」的邏輯；設計可逆黏附的醫療貼片時，模仿氫鍵陣列比用強共價鍵更可控。具體數字：RT 在 37 °C 約 2.58 kJ/mol，所以低於此的單一作用會被熱運動打散，必須靠數量取勝。

### 模型 3：酸鹼是質子轉移的平衡（Bronsted 1923；Lowry 1923）

機制：Bronsted 1923 與 Lowry 1923 各自獨立提出：酸是質子供體、鹼是質子受體，反應永遠是兩對 conjugate acid-base之間的質子交接。強弱由 Ka 決定，pKa = −log Ka。醋酸 pKa
4.76、碳酸第一步 pKa 約 6.35（表觀值，含 CO2 水合）、
磷酸第二步 pKa 7.20、銨根 pKa 9.25。BME 應用：藥物分子的 pKa 決定它在胃（pH 約 1.5–2）與血液（pH 7.4）中帶不帶電，帶電者難穿膜、不帶電者易穿膜，這直接影響口服吸收。具體數字：pKa 4.76 的酸在 pH 7.4 時，[A−]/[HA] = 10^2.64 ≈ 437，即 99.8% 已解離。

### 模型 4：緩衝是「比例鎖定」而非「酸鹼中和」（Henderson 1908；Hasselbalch 1917）

機制：Henderson 1908 的關係經 Hasselbalch 1917 對數化後，pH 只取決於共軛鹼與酸的比例，而非絕對濃度。外加少量強酸只把一小部分 A− 轉回 HA，比例微變，pH 微變。BME 應用：血液靠 bicarbonate buffer（碳酸氫鹽緩衝，24 mM HCO3− 對
1.2 mM CO2，比例 20:1）加肺與腎的調節，把 pH 鎖在 7.4；
細胞培養液、PCR 反應液、pH 感測器校正液都用同一原理。具體數字：0.1 M 醋酸緩衝液在 pH = pKa 時，緩衝容量最大，約 0.058 mol/L 每 pH 單位（見 Deep Dive 3 推導）。

### 模型 5：碳骨架加官能基等於分子多樣性（Singer 1972 的膜視角延伸）

機制：碳有四個價電子，能與 C、H、O、N、S 形成穩定共價鍵，骨架可長、可分支、可成環；官能基再賦予極性、電荷與反應性。
-OH 使分子親水、-COOH 在 pH 7.4 帶負電、-NH2 多帶正電、
-SH 可形成 disulfide bond（二硫鍵）鎖定蛋白構象、-PO4
帶負電並能傳遞能量（ATP 水解約釋放 30.5 kJ/mol 標準自由能）。Singer 1972 的流體鑲嵌模型正是這套邏輯的極致：同一磷脂分子一端親水、一端疏水，於是自組裝成膜。BME 應用：liposome（脂質體）藥物載體、人工膜、組織工程支架的表面化學，全部是「骨架加官能基」的工程化。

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

### 分歧 2：pH 該用濃度還是活度定義？

濃度派最強論證：教學與稀溶液中 [H+] 足夠，計算簡單，PhET 與 Khan Academy 的練習都用濃度。活度派最強論證：生理液體離子強度約 0.15 M，活度係數 γ 約 0.75–0.83，Debye 1923 與 Huckel 1923 的理論顯示有效濃度明顯低於名義濃度；pH 電極量到的本來就是活度。含義：lab report若用濃度算 pH 而電極讀數差 0.05–0.1，未必是操作錯誤，可能是活度校正；臨床血氣分析必須用活度定義。

### 分歧 3：鍵的「離子性百分比」是真實物理量還是教學模型？

模型派最強論證：Pauling 1932 的 ΔEN 與離子性經驗公式能快速預測溶解度與反應性，工程上夠用。批判派最強論證：Mulliken 1934 與 Allred 1961 提出不同電負度尺度，數值互不一致；量子化學顯示電子密度是連續分佈，「50% 離子性」沒有可直接量測的對應物。含義：用 ΔEN 做材料選型的初篩可以，但寫進設計報告時應說明它是經驗指標，關鍵界面（如電極–組織界面）要用實測接觸角或 zeta potential 驗證。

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
2. 血液 bicarbonate 緩衝的 pKa 約 6.1，離 pH 7.4 很遠，
   為何仍是人體最重要的緩衝系統？
3. 把 0.1 M 醋酸緩衝液稀釋 10 倍，pH 近乎不變，
   但緩衝容量如何變？這對細胞培養液配製有何含義？
4. 一個 pKa 8.0 的弱鹼藥物，在胃液 pH 2 與血液 pH 7.4
   的帶電比例各是多少？哪一處較易穿膜？
5. 為何 NaCl 在水中溶解而在油中不溶？用介電常數與
   Coulomb 定律定量說明。
6. 水的比熱 4.18 J/g·K 為何遠高於乙醇的約 2.44 J/g·K？
   這如何保護人體免於溫度劇變？
7. 胺基酸在 pH 7.4 多以 zwitterion 存在，這如何同時
   解釋它的高水溶性與蛋白質的等電點沉澱？
8. Grotthuss 1806 提出的質子跳躍機制，為何使 H+ 在水中
   的遷移率遠高於 Na+？對 pH 感測器反應速度有何意義？
9. 二硫鍵（-S-S-）與氫鍵在蛋白質結構中的角色有何不同？
   為何胰島素需要二硫鍵而非只靠氫鍵？
10. 若把細胞膜磷脂的疏水尾換成親水基團，膜還能存在嗎？
    從 Singer 1972 模型出發，預測 liposome 藥物載體的失效模式。

## Deep Dive 1：電負度、偶極與溶解度 Electronegativity and Solubility

中文講解：溶解的本質是「新作用力能否補償舊作用力」。NaCl 晶格能約 786 kJ/mol，水合能 Na+ 約 −405 kJ/mol、Cl− 約 −363 kJ/mol，合計約 −768 kJ/mol，與晶格能接近，再加上熵增，於是溶解。油的介電常數約 2–3，無法削弱離子間吸引，也無法提供水合作用，所以鹽不溶於油。

English: Coulomb attraction scales as 1/(εr). Water with ε ≈ 80 weakens ion-ion attraction roughly eightyfold, which is why salts dissociate in water but not in oil.

$$
F = \frac{1}{4\pi\varepsilon_0\varepsilon_r}\cdot\frac{q_1 q_2}{r^2}
$$

變量定義：F 為靜電力（N），q1、q2 為電荷（C），r 為距離（m），ε0 為真空介電常數，εr 為相對介電常數（水約 80、油約 2）。數值例：兩個單位電荷相距 0.3 nm，在真空中 F 約 2.6 nN；在水中除以 80，約 0.032 nN，已與熱運動同量級，離子可分離；在油中只除以 2，約 1.3 nN，離子對保持結合。

真實案例：BME 的離子選擇電極與 hydrogel 感測器都利用介電環境差異；植入式葡萄糖感測器的膜材若太疏水，離子傳輸受阻，訊號會漂移。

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

English: The hydrogen-bond network acts as an energy buffer. Heat first bends and breaks bonds, so temperature rises slowly; this stabilises body temperature and oceans.

$$
q = m c \Delta T
$$

變量定義：q 為熱量（J），m 為質量（g），c 為比熱（J/g·K），ΔT 為溫度變化（K）。數值例：70 kg 人體以水計，運動產生300 W 廢熱 10 分鐘共 180 kJ，若無散熱 ΔT = 180000 / (70000 × 4.18) ≈ 0.62 K。實際靠出汗與血流把熱帶走，這正是運動生理與穿戴式溫度感測的物理基礎。

真實案例：新生兒保溫箱、透析液加熱、冷凍保存細胞（cryopreservation）都要精算水的熱性質；冰的密度
0.917 g/mL 小於水，使湖面結冰浮起、保護水下生物，
也提醒我們冷凍組織時冰晶膨脹會刺破細胞膜。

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

English: Choose a buffer whose pKa is within one unit of the target pH, set the ratio, then verify with an electrode. Capacity rises with total concentration, not with ratio alone.

$$
K_a = \frac{[H^+][A^-]}{[HA]}, \qquad pH = pK_a + \log\frac{[A^-]}{[HA]}
$$

$$
\beta = 2.303\,C\,\frac{K_a[H^+]}{(K_a+[H^+])^2}
$$

變量定義：Ka 為酸解離常數，[H+]、[A−]、[HA] 為濃度（mol/L），β 為緩衝容量（mol/L 每 pH 單位），C 為緩衝總濃度。數值例：醋酸 pKa 4.76，要配 pH 5.06 的緩衝液，比例 [A−]/[HA] = 10^(5.06−4.76) = 10^0.30 ≈ 2.0。若總濃度 0.1 M，則 A− 約 0.067 M、HA 約 0.033 M。在 pH = pKa 時 β = 2.303 × 0.1 / 4 ≈ 0.058 mol/L/pH，即加入 0.0058 mol/L 強酸只令 pH 下降約 0.1。

真實案例：BMED2206 Lab Report 1 配 phosphate buffer（pKa2 7.20）作 pH 7.4 培養液：比例 = 10^0.20 ≈ 1.58，即 HPO4^2− 與 H2PO4− 約 61:39。血液 bicarbonate 系統比例 20:1 看似偏離最佳點，但肺可排出 CO2、腎可回收HCO3−，開放系統使它有效容量遠超封閉試管的計算。

## Deep Dive 4：官能基、電荷與藥物穿膜 Functional Groups and Drugs

中文講解：官能基的電荷狀態隨 pH 改變。-COOH（pKa 約 4–5）在 pH 7.4 帶負電；-NH2 的共軛酸 -NH3+（pKa 約 9–10）在 pH 7.4 多帶正電；-SH（pKa 約 8.3）多不帶電但可氧化成二硫鍵；-PO4 在生理 pH 帶 1–2 個負電。不帶電物種較易穿過脂質膜，帶電物種水溶性高但被膜阻擋——這是藥物設計的核心權衡（trade-off）。

English: Ionisation controls membrane crossing. The neutral form partitions into lipid; the charged form stays in water. pKa and local pH set the balance.

$$
f_{HA} = \frac{1}{1 + 10^{pH - pK_a}}
$$

變量定義：f_HA 為弱酸以不帶電 HA 形式存在的分率，pH 為環境酸鹼度，pKa 為該酸的解離常數負對數。數值例：阿士匹靈（aspirin）pKa 約 3.5，在胃液 pH 2：f_HA = 1/(1+10^(−1.5)) ≈ 0.97，97% 不帶電，易被胃壁吸收；在血液 pH 7.4：f_HA = 1/(1+10^3.9) ≈ 0.00013，幾乎全帶電而留在血中。這解釋了弱酸藥物在胃吸收、弱鹼藥物（如部分局部麻醉藥，pKa 約 8）在小腸吸收的規律。

真實案例：離子捕捉（ion trapping）可被利用或成為風險：酸中毒時弱鹼藥物更易進入細胞；設計口服藥與經皮貼片時，工程師用 pKa 調整吸收部位與速度。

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

English: Amphiphiles self-assemble because burying hydrophobic tails releases ordered water. The bilayer is fluid, self-sealing, and selectively permeable.

$$
\Delta G = \Delta H - T\Delta S
$$

變量定義：ΔG 為 Gibbs 自由能變化（kJ/mol），ΔH 為焓變，T 為絕對溫度（K），ΔS 為熵變（kJ/mol·K）。數值例：把一條 CH2 基團從水移到疏水核心，ΔG 約 −3 kJ/mol；一條 16 碳脂肪酸尾約 −48 kJ/mol，兩條尾近 −96 kJ/mol，遠超 RT 約 2.58 kJ/mol，所以雙層極穩定；但單個脂質側向移動只需小能量，膜因此保持流動。

真實案例：liposome 藥物載體、mRNA 疫苗的 lipid nanoparticle（脂質奈米粒子）、人工皮膚與透析膜，都是流體鑲嵌邏輯的工程版本。失效模式也相同：溫度過低膜變凝膠相、通透性異常；膽固醇含量改變流動性；氧化損傷脂肪酸尾會令膜漏。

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

## 詳解 2：Bicarbonate 緩衝為何有效

封閉系統中，pKa 6.1 的緩衝在 pH 7.4 的容量確實偏低。但人體是開放系統：CO2 可由肺排出，HCO3− 可由腎調節。血液中 [HCO3−] 約 24 mM、溶解 CO2 約 1.2 mM，比例20:1，log 20 = 1.30，pH = 6.1 + 1.30 = 7.40，正好。運動產生乳酸時，H+ + HCO3− → CO2 + H2O，CO2 被呼出，比例得以維持。換言之，肺與腎把緩衝的「廢物」移走，使 Le Chatelier 平衡持續右移。工程類比：感測器若有持續排廢的流道，表觀容量遠大於靜態體積的計算。

## 詳解 3：稀釋對 pH 與緩衝容量的不同影響

pH 由比例決定，稀釋 10 倍時 [A−] 與 [HA] 同步縮小，比例不變，pH 近乎不變（極稀時水自解離才介入）。但 β 正比於總濃度 C：0.1 M 時 βmax 約 0.058，稀釋至 0.01 M 時 βmax 約 0.0058 mol/L/pH。加入同樣 0.005 mol/L 強酸，前者 pH 變約 0.09，後者變約 0.9。含義：細胞培養液不能為省試劑任意稀釋緩衝成分；細胞代謝產酸是固定通量，容量不足時 pH會在數小時內漂移，實驗結果隨之失真。配液記錄要寫總濃度，不只寫 pH。

## 詳解 4：弱鹼藥物的帶電比例

弱鹼 B 的共軛酸 BH+ 的 pKa 為 8.0。帶電分率f_BH+ = 1/(1+10^(pH−pKa))。胃液 pH 2：f = 1/(1+10^(−6)) ≈ 1.000，幾乎全帶電，留在胃液中難穿膜。血液 pH 7.4：f = 1/(1+10^(−0.6)) ≈ 0.80，80% 帶電、20% 不帶電；不帶電部分穿膜後，平衡再補充，於是總量可持續吸收。小腸 pH 約 6–7.5 且表面積巨大，是弱鹼藥物主要吸收部位。設計含義：把 pKa 從8 調到 7，血液中不帶電分率升至約 72%，穿膜更快，但水溶性與毒性也要重新評估。

## 詳解 5：介電常數與鹽的溶解

Coulomb 力與 εr 成反比：水 εr 約 80，油約 2–3，同一對離子在油中的吸引力約為水中的 27–40 倍。再看能量帳：NaCl 晶格能約 +786 kJ/mol（拆開要付），水合能合計約 −768 kJ/mol（形成水合殼回收），淨焓約 +18 kJ/mol 略不利，但溶解熵增使 ΔG 為負，於是可溶，溶解度約 360 g/L。在油中沒有水合回收，ΔG 大幅為正，鹽不溶。BME 含義：植入物表面的鹽析、感測膜的離子通透、透析液配製，都要先問介電環境，再問濃度。

## 詳解 6：水的比熱與體溫穩定

乙醇分子間也有氫鍵，但每分子只有一個 -OH，網絡連通性低；水每分子可形成 4 條氫鍵，網絡三維連通。加熱水的能量大量用於扭曲氫鍵角度與打斷部分鍵，動能（溫度）上升較慢，比熱 4.18 對乙醇 2.44 J/g·K。人體約 60% 是水，70 kg 人熱容約 70 × 3.5 ≈ 245 kJ/K（以組織平均比熱計）。發燒升 1 K 需多存約 245 kJ，這解釋了發燒時寒顫產熱要持續一段時間，也說明穿戴溫度感測器量到的是被大熱容平滑過的訊號，不能期望秒級反映代謝變化。

## 詳解 7：Zwitterion 與等電點

胺基酸的 -COOH（pKa 約 2.3）在 pH 7.4 已去質子化帶 −1，-NH3+（pKa 約 9.6）仍帶 +1，淨電荷 0，但分子同時有正負電荷，即 zwitterion。它與水的作用強，水溶性高。當 pH 降至等電點 pI（甘氨酸約 5.97，為兩個 pKa 的平均）附近，分子間淨排斥最小，最易聚集沉澱；蛋白質在 pI 時溶解度最低。工程應用：等電聚焦電泳（isoelectric focusing）利用此原理分離蛋白；透析與蛋白純化要避開 pI 以防沉澱堵塞膜孔。

## 詳解 8：質子跳躍與感測速度

Grotthuss 1806 提出質子沿氫鍵網絡接力：H3O+ 把質子交給鄰近水分子，自己變回 H2O，電荷移動了，原子卻沒有長途遷移。結果 H+ 極限遷移率約
36.3 × 10^−8 m²/V·s，約為 Na+（5.2 × 10^−8）的 7 倍；
Eigen 1964 的研究進一步描繪了質子水合結構的動力學。對 pH 感測器：玻璃電極與 ISFET 的反應速度受界面質子交換限制，網絡暢通時反應在秒級；若感測膜脫水，氫鍵網絡斷裂，讀數變慢且漂移——保存 pH 電極要保持濕潤正是這個道理。

## 詳解 9：二硫鍵與氫鍵的分工

氫鍵弱（淨 2–6 kJ/mol）、可逆、對溫度與 pH 敏感，適合維持可調的二級結構（α 螺旋、β 摺疊）。二硫鍵是共價鍵，鍵能約 240 kJ/mol，由兩個 -SH氧化形成，在細胞外氧化環境中穩定。胰島素由兩條肽鏈靠兩條鏈間二硫鍵加一條鏈內二硫鍵鎖定；若只靠氫鍵，血液稀釋與溫度波動足以令其解體失活。還原劑（如 DTT）打斷二硫鍵後胰島素失活，是教科書級驗證。BME 含義：設計長效蛋白藥物與組織黏合劑時，共價交聯給強度，氫鍵給可逆性，兩者比例決定產品性格。

## 詳解 10：膜失效模式預測

若磷脂尾改為親水基團，分子整體親水，將溶解於水而非自組裝成雙層，膜不存在，細胞內容物與外界無界限。Singer 1972 模型的預測是：雙親性是膜的必要條件。Liposome 載體的失效模式同理：(1) 脂質被氧化或水解，尾部變短或變極性，膜漏藥；(2) 溫度低於相變溫度，膜進入凝膠相，釋放行為突變；(3) 血清蛋白抽走脂質，載體逐漸解體；(4) pH 改變頭部電荷，聚集或融合。設計對策包括加膽固醇調流動性、選飽和脂肪酸尾抗氧化、PEG 化表面減少蛋白吸附——每項都回到本週的官能基與疏水效應概念。

## 本週閱讀計劃與自我檢查 Reading Plan

建議節奏（共約 6–7 小時，分三天）：

- 第一天：Campbell Chapters 2–3 加 Khan Academy
  Chemical Bonds 與 Water and Life；做完 Deep Dive 1–2，手算 Coulomb 與比熱兩題。
- 第二天：Campbell Chapter 4、Lehninger Chapter 1、
  Singer 1972 與 Nicolson 1972 原文；對照術語表自測官能基電荷。
- 第三天：Brown et al. Chapter 16、Khan Academy Acids
  and Bases 練習、PhET pH Scale 模擬；完成 Deep Dive 3–5與詳解 2–4 的手算，預習 BMED2206 buffer 配製。

自我檢查清單（能口頭回答才算讀完）：

- [ ] 能寫出 Henderson-Hasselbalch equation 並解釋比例意義
- [ ] 能由 ΔEN 判斷 O–H、C–H、Na–Cl 的鍵性格
- [ ] 能算 pKa 7.20 的 phosphate buffer 在 pH 7.4 的比例
- [ ] 能解釋 bicarbonate 緩衝為何靠肺與腎才有效
- [ ] 能預測弱酸／弱鹼藥物在胃與血液的帶電分率
- [ ] 能說明疏水效應的熵來源與膜自組裝的關係
- [ ] 已讀 BMED1207 lab safety 與酸鹼溶劑安全守則

## Assessment Alignment 評核對齊

- BMED1207 Quiz 1（Week 3）：bond types、pH calculations。
  本頁模型 1、3、4 與詳解 3、4 是直接考點，練習時限時手算對數，不要只用計算機跳步。
- BMED2206 Lab Report 1：buffer preparation and analysis。
  報告要交代選酸理由（pKa 接近目標）、比例計算、總濃度與容量、電極校正與活度誤差討論，對應分歧 2 的濃度與活度之爭。

讀完本週，你帶走的不是一串名詞，而是一套可計算的圖像：電負度決定極性，極性決定氫鍵與溶解，酸鹼平衡決定電荷，電荷與疏水性決定分子去向。後續每一週的蛋白質、膜、感測與材料內容，都是這套圖像的展開。
