# Week 13 Readings — Biomechanics (Stress, Strain, Viscoelasticity)
# 第 13 週閱讀指南 — 生物力學（應力、應變與黏彈性）

> 課程 Course：HKU BMED2600 Biomechanics（生物力學）
> Course: HKU BMED2600 Biomechanics.
> 主題 Theme：Stress-Strain Analysis；Viscoelastic Models；Soft Tissue Biomechanics
> Theme: Stress-Strain Analysis; Viscoelastic Models; Soft Tissue Biomechanics.
> 文件性質：annotated reading guide（附註閱讀指南），不是把書目抄一次，而是告訴你
> 每份材料解決甚麼問題、先讀哪一章、讀時要驗算哪個數字、考試會怎樣考。
> Nature of this document: an annotated reading guide. It does not merely copy the bibliography once over, but tells you what problem each item of material solves, which chapter to read first, which number to verify while reading, and how the examination will test it.

本週是整個 BMED2600 由「運動學 kinematics」轉向「材料力學 mechanics of
materials」的分水嶺。之前你描述關節角度、力矩與地面反作用力；本週開始你要回答
更深一層的問題：同一條力，作用在皮質骨 cortical bone、肌腱 tendon、軟骨
cartilage 上，為甚麼反應完全不同？答案不在力的大小，而在材料如何把力「翻譯」
成變形——這就是本構關係 constitutive relation。讀完本週，你應能由應力 σ 與
應變 ε 的定義出發，推導 Maxwell 與 Kelvin-Voigt 模型，解釋 Fung 的準線性
黏彈性 quasi-linear viscoelasticity（QLV），並用真實數字比較五種組織。

This week is the watershed at which the whole of BMED2600 turns from 'kinematics' to 'mechanics of materials'. Previously you described joint angles, moments and ground reaction forces; from this week you must answer a deeper question: why does the same force produce completely different responses when it acts on cortical bone, tendon and cartilage? The answer lies not in the magnitude of the force, but in how the material 'translates' force into deformation — this is the constitutive relation. After reading this week's material, you should be able to start from the definitions of stress σ and strain ε, derive the Maxwell and Kelvin-Voigt models, explain Fung's quasi-linear viscoelasticity (QLV), and compare five tissues using real numbers.

---

## 學習目標 Learning Objectives（BMED2600）

By the end of Week 13, students should be able to:

1. 定義應力 stress（σ）與應變 strain（ε），並用 Hooke 定律 σ = Eε 計算
   材料反應 Define stress and strain; apply Hooke's law.

   Define stress (σ) and strain (ε), and use Hooke's law σ = Eε to calculate the material response. Define stress and strain; apply Hooke's law.
2. 分辨彈性 elastic、塑性 plastic 與黏彈性 viscoelastic 變形行為
   Distinguish elastic, plastic and viscoelastic behaviour.

   Distinguish elastic, plastic and viscoelastic deformation behaviour. Distinguish elastic, plastic and viscoelastic behaviour.
3. 推導並應用 Maxwell 與 Kelvin-Voigt 黏彈性模型
   Derive and apply the Maxwell and Kelvin-Voigt models.

   Derive and apply the Maxwell and Kelvin-Voigt viscoelastic models. Derive and apply the Maxwell and Kelvin-Voigt models.
4. 解釋 Fung 針對軟組織提出的 QLV 理論
   Explain Fung's quasi-linear viscoelastic theory for soft tissues.

   Explain the QLV theory proposed by Fung for soft tissues. Explain Fung's quasi-linear viscoelastic theory for soft tissues.
5. 比較皮質骨、鬆質骨 trabecular bone、肌腱、韌帶 ligament 與軟骨的
   力學性質 Compare cortical bone, trabecular bone, tendon, ligament, cartilage.

   Compare the mechanical properties of cortical bone, trabecular bone, tendon, ligament and cartilage. Compare cortical bone, trabecular bone, tendon, ligament, cartilage.

### 評核對齊 Assessment Alignment

- BMED2600 Assignment 1（Week 15）：骨在拉伸載荷下的應力—應變分析
  Stress-strain analysis of bone under tensile loading。

  BMED2600 Assignment 1 (Week 15): stress–strain analysis of bone under tensile loading. Stress-strain analysis of bone under tensile loading.
- BMED2600 Mid-term（Week 16）：黏彈性模型、蠕變 creep、應力鬆弛
  stress relaxation。

  BMED2600 Mid-term (Week 16): viscoelastic models, creep and stress relaxation.
- 實驗 Pre-lab：骨試件拉伸試驗 tensile testing of bone specimens；
  參考 ASTM F2193（聚合物基複合材料彎曲性質標準試驗方法）理解三點彎曲
  three-point bending 的試驗邏輯，但注意骨試件的夾持與水合條件與聚合物不同。

  Laboratory pre-lab: tensile testing of bone specimens; refer to ASTM F2193 (the standard test method for flexural properties of polymer-matrix composites) to understand the testing logic of three-point bending, but note that the gripping and hydration conditions for bone specimens differ from those for polymers.

---

## 中英對照術語表 Bilingual Terminology

| 中文 | English | 符號 Symbol | 一句話定義 |
|---|---|---|---|
| 應力 | stress | σ | 單位面積上的內力，單位 Pa = N/m² |
| 應變 | strain | ε | 相對變形 ΔL/L₀，無因次 |
| 楊氏模量 | Young's modulus | E | 線性區 σ–ε 曲線斜率，材料剛度 |
| 屈服強度 | yield strength | σ_y | 開始出現永久變形的應力 |
| 極限強度 | ultimate strength | σ_uts | 斷裂前可承受的最大應力 |
| 蠕變 | creep | ε(t) | 恆定應力下應變隨時間增加 |
| 應力鬆弛 | stress relaxation | σ(t) | 恆定應變下應力隨時間衰減 |
| 滯後 | hysteresis | — | 載入與卸載曲線不重合，面積 = 耗散能量 |
| 黏度 | viscosity | η | 阻尼器 dashpot 的阻力係數，單位 Pa·s |
| 鬆弛時間 | relaxation time | τ = η/E | 應力衰減至 1/e ≈ 37% 所需時間 |
| 遲滯時間 | retardation time | τ_r | 蠕變接近穩態的時間常數 |
| 剪切模量 | shear modulus | G | 剪應力與剪應變之比 |
| 泊松比 | Poisson's ratio | ν | 橫向應變與軸向應變之比的負值 |
| 各向異性 | anisotropy | — | 力學性質隨方向改變，如骨與肌腱 |
| 本構方程 | constitutive equation | — | 連結應力、應變與時間的數學關係 |
| 預調理 | preconditioning | — | 試驗前反覆載入使軟組織反應可重複 |
| 趾區 | toe region | — | 肌腱 σ–ε 曲線起始的低剛度區 |
| 韌性 | toughness | U_t | 斷裂前吸收的能量，σ–ε 曲線下面積 |
| 應變能密度 | strain energy density | U | 單位體積儲存的彈性能量 |
| 準線性黏彈性 | quasi-linear viscoelasticity | QLV | Fung 提出的非線性彈性＋線性時間效應分離模型 |

---

## 閱讀地圖 Reading Map：先讀甚麼，後讀甚麼

```mermaid
flowchart TD
    A[先備 力與力矩] --> B[Fung 1993 Ch1 應力應變]
    B --> C[Winter 2009 Ch1-2 基礎與運動學]
    C --> D[Hooke 定律與骨的模量]
    D --> E[Maxwell 與 Kelvin-Voigt]
    E --> F[Fung QLV 軟組織]
    F --> G[Rho 1993 骨模量實測]
    G --> H[Assignment 1 骨拉伸分析]
    F --> I[Mid-term 蠕變與鬆弛]
```

閱讀次序的理由：先有 σ、ε 的定義，才有資格談模量；先懂線性彈性，
才看得懂黏彈性為甚麼需要加一個阻尼器；最後才進入 QLV 這種為軟組織
量身訂造的非線性模型。跳過中間直接背 QLV 公式，是本週最常見的失分方式。

The reason for the reading order is this: only once you have the definitions of σ and ε are you qualified to talk about modulus; only once you understand linear elasticity can you see why viscoelasticity needs a dashpot added; and only at the end do you enter QLV, a nonlinear model tailor-made for soft tissues. Skipping the middle and memorising the QLV formula directly is the most common way to lose marks this week.

---

## 必讀材料 Required Readings（附註 Annotated）

### 主教材 Primary Textbooks

1. **Fung 1993** — Y.C. Fung, *Biomechanics: Mechanical Properties of
   Living Tissues*, 2nd ed., Springer, New York. ISBN 978-0387979472。
   讀 Chapters 1–3：應力應變理論、本構方程、黏彈性。這是本週的「憲法」：
   Fung 把工程力學語言移植到活組織，並指出活組織與鋼材的根本差別——
   非線性、黏彈性、各向異性、主動收縮。讀時特別留意他如何定義
   pseudoelasticity（擬彈性）：載入與卸載各有一條可重複的曲線。

   **Fung (1993)** — Y.C. Fung, *Biomechanics: Mechanical Properties of Living Tissues*, 2nd ed., Springer, New York. ISBN 978-0387979472. Read Chapters 1–3: stress–strain theory, constitutive equations and viscoelasticity. This is this week's 'constitution': Fung transplants the language of engineering mechanics into living tissues and points out the fundamental differences between living tissue and steel — nonlinearity, viscoelasticity, anisotropy and active contraction. While reading, pay particular attention to how he defines pseudoelasticity: loading and unloading each have a repeatable curve.
2. **Winter 2009** — D.A. Winter, *Biomechanics and Motor Control of
   Human Movement*, 4th ed., John Wiley & Sons. ISBN 978-0470398180。
   讀 Chapters 1–4：生物力學基礎、運動學、動力學 kinetics、肌肉力學。
   Winter 的強項是把材料概念連回步態 gait 與關節力矩，適合回答
   「為甚麼臨床上要關心這個模量」。

   **Winter 2009** — D.A. Winter, *Biomechanics and Motor Control of Human Movement*, 4th ed., John Wiley & Sons. ISBN 978-0470398180. Read Chapters 1–4: foundations of biomechanics, kinematics, kinetics and muscle mechanics. Winter's strength is connecting material concepts back to gait and joint moments, which suits answering 'why should one care clinically about this modulus?'
3. **Cowin 2007** — S.C. Cowin & S.B. Doty, *Tissue Mechanics*, 2nd ed.,
   Springer. ISBN 978-0387334408。骨與軟骨的多孔彈性 poroelasticity
   寫得最清楚，適合作為軟骨章節的第二意見。

   **Cowin 2007** — S.C. Cowin & S.B. Doty, *Tissue Mechanics*, 2nd ed., Springer. ISBN 978-0387334408. It gives the clearest account of the poroelasticity of bone and cartilage, and is suitable as a second opinion for the cartilage chapter.

### HKU 課程材料 HKU Course Materials

- BMED2600 — Biomechanics（Course Outline, HKU SBME）。

  BMED2600 — Biomechanics (Course Outline, HKU SBME).
- Week 13 對齊：Stress-Strain Analysis；Viscoelastic Models；
  Soft Tissue Biomechanics。講義中的符號約定（拉正壓負）與本指南一致。

  Week 13 alignment: Stress-Strain Analysis; Viscoelastic Models; Soft Tissue Biomechanics. The sign convention in the lecture notes (tension positive, compression negative) is consistent with this guide.

### 關鍵論文 Key Papers

1. **Fung 1967** 前後關於固體力學基礎與活組織力學的論述，奠定把連續介質
   力學 continuum mechanics 應用於生物組織的框架。閱讀重點不在公式，
   而在「活組織是會自我修復、會生長的材料」這個前提如何改變建模。

   The discussions by **Fung (1967)** and around that time on the foundations of solid mechanics and the mechanics of living tissues established the framework for applying continuum mechanics to biological tissues. The focus of the reading is not the formulae, but how the premise that 'living tissue is a material that can repair itself and grow' changes the modelling.
2. **Lakes 1999** — R.S. Lakes, "Viscoelastic Properties of Physiological
   Materials", *Biorheology* 36(4), 275–290。系統整理生理材料的黏彈性
   量測：骨、軟骨、肌腱的損耗因子 loss factor 與頻率的關係。讀圖時注意
   橫軸多為對數頻率 log frequency，斜率本身就是結論。

   **Lakes (1999)** — R.S. Lakes, "Viscoelastic Properties of Physiological Materials", *Biorheology* 36(4), 275–290. It systematically organises measurements of the viscoelasticity of physiological materials: the relationship between the loss factor and frequency for bone, cartilage and tendon. When reading the figures, note that the horizontal axis is mostly log frequency, and the slope itself is the conclusion.
3. **Rho 1993** — J.Y. Rho, R.B. Ashman & C.H. Turner, "Young's modulus
   of trabecular and cortical bone material", *Journal of Biomechanics*
   26(8), 1117–1119。經典結論：皮質骨模量約 17–20 GPa，鬆質骨骨小樑
   材料本身的模量並不低，表觀模量低主要是因為多孔結構——這是
   「材料性質」與「結構性質」之分的最佳教材。

   **Rho (1993)** — J.Y. Rho, R.B. Ashman & C.H. Turner, "Young's modulus of trabecular and cortical bone material", *Journal of Biomechanics* 26(8), 1117–1119. The classic conclusion is that the modulus of cortical bone is about 17–20 GPa, and that the modulus of the trabecular bone material itself is not low; the apparent modulus is low mainly because of the porous structure — this is the best teaching material for the distinction between 'material properties' and 'structural properties'.
4. **Sasaki 1995** — N. Sasaki & A. Enyo, "Viscoelasticity of bone as a
   composite material", *Biorheology* 32(2–3), 243–252。把骨看成
   膠原蛋白 collagen 與羥基磷灰石 hydroxyapatite 的複合材料，
   解釋骨的黏彈性主要來自膠原相與界面滑移。

   **Sasaki (1995)** — N. Sasaki & A. Enyo, "Viscoelasticity of bone as a composite material", *Biorheology* 32(2–3), 243–252. It treats bone as a composite material of collagen and hydroxyapatite, and explains that the viscoelasticity of bone comes mainly from the collagen phase and interfacial sliding.

### 補充閱讀 Supplementary Reading

- **Haddad 2006** — Y.M. Haddad, *Viscoelasticity of Materials*,
  World Scientific。數學推導最完整，適合想把 Boltzmann 疊加積分
  Boltzmann superposition integral 推到底的同學。

  **Haddad 2006** — Y.M. Haddad, *Viscoelasticity of Materials*, World Scientific. It has the most complete mathematical derivations, and suits students who want to work the Boltzmann superposition integral through to the end.
- **Hayashi 1996** — K. Hayashi, "Experimental Methods in Biomechanics",
  *JSME International Journal* Series C, 39(3), 447–457。試驗方法學：
  夾持、應變量測、預調理的實務細節，寫 lab report 時引用。

  **Hayashi (1996)** — K. Hayashi, "Experimental Methods in Biomechanics", *JSME International Journal* Series C, 39(3), 447–457. Experimental methodology: the practical details of gripping, strain measurement and preconditioning, to be cited when writing a lab report.
- **Currey 2002** — J.D. Currey, *Bones: Structure and Mechanics*,
  Princeton University Press. ISBN 978-0691090962。由演化與結構角度
  講骨為何「夠硬但不脆」，與 Rho 1993 互補。

  **Currey 2002** — J.D. Currey, *Bones: Structure and Mechanics*, Princeton University Press. ISBN 978-0691090962. From the perspectives of evolution and structure, it explains why bone is 'hard enough but not brittle', complementing Rho (1993).

### 線上資源 Online Resources（使用時注意對應關係）

- MIT OpenCourseWare 的振動課程可補強二階系統與阻尼概念，但它不是
  生物力學課程本身，不要把振動的阻尼比直接當成組織的損耗因子。

  MIT OpenCourseWare's vibration course can strengthen the concepts of second-order systems and damping, but it is not itself a biomechanics course, so do not treat the damping ratio from vibration directly as the loss factor of a tissue.
- Khan Academy 的應力應變入門適合複習 Hooke 定律，但其例子是金屬，
  數值不可移植到軟組織。

  Khan Academy's introduction to stress and strain is suitable for revising Hooke's law, but its examples are metals, and the values cannot be transplanted to soft tissues.
- Stanford ME327 關於 Fung QLV 的講解影片，適合在讀完 Fung 1993
  相關章節後對照推導。

  The Stanford ME327 lecture videos on Fung QLV are suitable for comparing derivations after reading the relevant chapters of Fung (1993).
- NCBI 上骨生物力學綜述（PMC4373799）可作 Assignment 1 的背景引用，
  引用時須核對原文的試驗條件（濕/乾、方向、應變率）。

  The review of bone biomechanics on NCBI (PMC4373799) can serve as a background citation for Assignment 1; when citing it, you must check the test conditions in the original text (wet/dry, direction, strain rate).

---

## 5 個核心心智模型

### 模型 1：應力—應變翻譯機（Hooke 1678；Young 1807）

- 學者與年份：Hooke 1678 提出「ut tensio, sic vis」（變形與力成正比）；
  Young 1807 把比例常數形式化為楊氏模量 E。

  Scholar and year: Hooke (1678) proposed 'ut tensio, sic vis' (deformation is proportional to force); Young (1807) formalised the proportionality constant as Young's modulus E.
- 機制 mechanism：外力先除以截面積變成應力 σ = F/A，變形先除以原長
  變成應變 ε = ΔL/L₀，材料只負責一件事：給定 ε，回答 σ。線性區
  σ = Eε，E 就是這台翻譯機的「匯率」。

  Mechanism: an external force is first divided by the cross-sectional area to become stress σ = F/A, and deformation is first divided by the original length to become strain ε = ΔL/L₀; the material is responsible for only one thing: given ε, it answers with σ. In the linear region σ = Eε, and E is the 'exchange rate' of this translation machine.
- BME 應用：皮質骨 E ≈ 17 GPa、肌腱線性區 E ≈ 1 GPa、軟骨壓縮模量
  僅約 0.5–1 MPa——同一條 100 N 的力，三種組織的變形差四個數量級，
  植入物設計必須先選對匯率，否則應力遮蔽 stress shielding 隨之而來。

  BME application: cortical bone has E ≈ 17 GPa, tendon in its linear region has E ≈ 1 GPa, and the compressive modulus of cartilage is only about 0.5–1 MPa — for the same 100 N force, the deformations of the three tissues differ by four orders of magnitude, so implant design must first choose the right exchange rate, otherwise stress shielding follows.
- 具體數字：股骨幹截面積約 400 mm²，站立時承受約 700 N，σ ≈ 1.75 MPa，
  ε = 1.75 MPa / 17 GPa ≈ 103 microstrain，遠低於骨屈服應變約 7000
  microstrain——日常載荷只用了骨強度的一小部分。

  Specific numbers: the femoral shaft has a cross-sectional area of about 400 mm² and bears about 700 N when standing, so σ ≈ 1.75 MPa and ε = 1.75 MPa / 17 GPa ≈ 103 microstrain, far below the yield strain of bone of about 7000 microstrain — everyday loading uses only a small part of bone strength.

### 模型 2：彈簧—阻尼器樂高（Maxwell 1867；Kelvin 1875）

- 學者與年份：Maxwell 1867 以串聯彈簧—阻尼器描述鬆弛；Kelvin 1875
  （與 Voigt 1890 的工作合稱 Kelvin-Voigt）以並聯描述蠕變。

  Scholar and year: Maxwell (1867) described relaxation with a spring and dashpot in series; Kelvin (1875) (whose work together with that of Voigt (1890) is collectively called Kelvin-Voigt) described creep with them in parallel.
- 機制：彈簧記住變形、即時回應；阻尼器記住速率、延遲回應。串聯時
  應力相同、應變相加，適合應力鬆弛；並聯時應變相同、應力相加，
  適合蠕變。所有線性黏彈性模型都是這兩塊樂高的組合。

  Mechanism: a spring remembers deformation and responds immediately; a dashpot remembers rate and responds with delay. In series, the stress is the same and the strains add, which suits stress relaxation; in parallel, the strain is the same and the stresses add, which suits creep. All linear viscoelastic models are combinations of these two building blocks.
- BME 應用：標準線性固體 standard linear solid（彈簧並聯 Maxwell 臂）
  同時捕捉瞬時彈性、鬆弛與長期平衡，是椎間盤、韌帶建模的起點。

  BME application: the standard linear solid (a spring in parallel with a Maxwell arm) simultaneously captures instantaneous elasticity, relaxation and long-term equilibrium, and is the starting point for modelling intervertebral discs and ligaments.
- 具體數字：若 E = 10 MPa、η = 100 MPa·s，則 τ = η/E = 10 s；
  恆定應變下 10 秒後應力剩 37%，30 秒後剩約 5%。

  Specific numbers: if E = 10 MPa and η = 100 MPa·s, then τ = η/E = 10 s; under constant strain, after 10 seconds 37% of the stress remains, and after 30 seconds about 5% remains.

### 模型 3：記憶積分——材料記得過去（Boltzmann 1874）

- 學者與年份：Boltzmann 1874 提出疊加原理 superposition principle。

  Scholar and year: Boltzmann (1874) proposed the superposition principle.
- 機制：現在的應力是過去所有應變增量的加權總和，權重隨時間衰減。
  黏彈性材料有「記憶」，但記憶會遺忘，遺忘速率由鬆弛函數決定。

  Mechanism: the present stress is the weighted sum of all past strain increments, with the weights decaying over time. A viscoelastic material has 'memory', but the memory is forgotten, and the rate of forgetting is determined by the relaxation function.
- BME 應用：步態中軟骨承受的是循環載荷而非單次階躍，必須用卷積
  convolution 積分把每一步的歷史疊加，才能預測接觸應力。

  BME application: during gait, cartilage bears cyclic loading rather than a single step, so a convolution integral must be used to superpose the history of each step in order to predict contact stress.
- 具體數字：鬆弛模量由瞬時 15 MPa 衰減至平衡 5 MPa，代表約三分之二
  的初始應力會被時間「遺忘」，只剩三分之一由固體骨架承擔。

  Specific numbers: the relaxation modulus decays from an instantaneous 15 MPa to an equilibrium 5 MPa, meaning that about two-thirds of the initial stress will be 'forgotten' with time, leaving only one-third to be borne by the solid skeleton.

### 模型 4：QLV 分離術——非線性歸彈性，時間歸線性（Fung 1972）

- 學者與年份：Fung 1972 提出準線性黏彈性理論，後系統化於 Fung 1993。

  Scholar and year: Fung (1972) proposed quasi-linear viscoelasticity theory, later systematised in Fung (1993).
- 機制：軟組織的 σ–ε 曲線強烈非線性（趾區＋線性區），但鬆弛的
  「形狀」幾乎與應變大小無關。QLV 把兩者分離：非線性彈性響應
  σ^e(ε) 負責形狀，歸一化鬆弛函數 G(t) 負責時間。

  Mechanism: the σ–ε curve of soft tissue is strongly nonlinear (toe region plus linear region), but the 'shape' of relaxation is almost independent of the magnitude of strain. QLV separates the two: the nonlinear elastic response σ^e(ε) is responsible for the shape, and the normalised relaxation function G(t) is responsible for time.
- BME 應用：動脈壁、皮膚、韌帶的本構建模；血管支架 stent 擴張後
  血管壁應力如何隨時間鬆弛，直接影響再狹窄風險評估。

  BME application: constitutive modelling of arterial walls, skin and ligaments; how arterial-wall stress relaxes over time after expansion of a vascular stent directly affects the assessment of restenosis risk.
- 具體數字：兔子腸系膜等經典實驗中，應變由 0.2 增至 0.6，鬆弛曲線
  歸一化後幾乎重合——這正是 QLV 假設的實驗證據。

  Specific numbers: in classic experiments such as those on rabbit mesentery, when the strain increased from 0.2 to 0.6, the relaxation curves almost coincided after normalisation — this is precisely the experimental evidence for the QLV assumption.

### 模型 5：結構放大器——多孔與纖維決定表觀性質（Gibson 1988；Rho 1993）

- 學者與年份：Gibson 1988（與 Ashby 的多孔固體理論）；Rho 1993 以
  超聲與納米壓痕量測骨材料模量。

  Scholar and year: Gibson (1988) (with Ashby's theory of cellular solids); Rho (1993) measured bone material modulus using ultrasound and nanoindentation.
- 機制：表觀模量 = 材料模量 × 結構因子。鬆質骨相對密度約 0.2 時，
  表觀模量約按密度平方縮放，於是由 GPa 級材料變成百 MPa 級結構；
  肌腱則靠膠原纖維捲曲 crimp 在趾區提供低剛度緩衝。

  Mechanism: apparent modulus = material modulus × structural factor. When the relative density of trabecular bone is about 0.2, the apparent modulus scales roughly with the square of density, so a GPa-level material becomes a structure of the order of hundreds of MPa; tendon, meanwhile, uses collagen fibre crimp to provide low-stiffness buffering in the toe region.
- BME 應用：骨質疏鬆時骨小樑變薄，密度降 30% 可使表觀模量降約一半，
  解釋骨折風險的非線性上升；組織工程支架 scaffold 孔隙率設計同理。

  BME application: in osteoporosis, trabeculae become thinner, and a 30% drop in density can reduce the apparent modulus by about half, explaining the nonlinear rise in fracture risk; the same applies to designing the porosity of tissue-engineering scaffolds.
- 具體數字：皮質骨 E ≈ 17 GPa；鬆質骨表觀 E 約 0.1–2 GPa，視密度與
  方向而定，差異主要來自孔隙而非骨材料本身變軟。

  Specific numbers: cortical bone has E ≈ 17 GPa; the apparent E of trabecular bone is about 0.1–2 GPa, depending on density and direction, and the difference comes mainly from porosity rather than from the bone material itself becoming softer.

```mermaid
mindmap
  root((本週心智模型))
    翻譯機
      應力
      應變
      模量
    樂高
      Maxwell 串聯
      Kelvin 並聯
    記憶
      Boltzmann 疊加
      鬆弛函數
    分離術
      QLV
      趾區
    結構放大
      多孔骨
      纖維捲曲
```

---

## 3 個根本分歧

### 分歧 1：骨的黏彈性主要來自膠原，還是來自水與孔隙流動？

- 甲說（膠原相主導）：Sasaki 1995 等複合材料觀點認為，骨的鬆弛來自
  膠原纖維的黏性滑移與界面剪切；乾骨仍保留明顯黏彈性，支持此說。

  View A (collagen phase dominates): composite-material viewpoints such as Sasaki (1995) hold that bone relaxation comes from viscous sliding of collagen fibres and interfacial shear; dry bone still retains clear viscoelasticity, supporting this view.
- 乙說（孔隙彈性主導）：Cowin 2007 的 poroelasticity 框架認為，
  載荷下間質液體在哈弗斯管與骨陷窩網絡中流動，流動阻力造成時間
  依賴性；試件尺寸越大鬆弛越慢，正是流動路徑變長的證據。

  View B (poroelasticity dominates): Cowin 2007's poroelasticity framework holds that under load, interstitial fluid flows through the Haversian canal and lacunar network, and flow resistance causes the time dependence; the larger the specimen, the slower the relaxation, which is precisely evidence that the flow path has become longer.
- 蘊含 implication：若乙說為主，實驗室小試件的鬆弛時間不可直接
  放大到整根股骨；建模時必須把尺寸效應寫進去，否則植入物界面
  應力預測會系統性偏低。

  Implication: if View B is dominant, the relaxation time of a small laboratory specimen cannot be scaled up directly to a whole femur; the size effect must be written into the modelling, otherwise predictions of stress at an implant interface will be systematically too low.

### 分歧 2：QLV 的分離假設是物理真相，還是方便的近似？

- 甲說（近似已足夠）：Fung 1972 的支持者指出，歸一化鬆弛曲線在
  生理應變範圍內高度重合，QLV 用很少參數換取很好的擬合，臨床
  建模求的是可用而非完美。

  View A (the approximation is sufficient): supporters of Fung (1972) point out that the normalised relaxation curves coincide to a high degree within the physiological strain range, and QLV exchanges very few parameters for a very good fit; clinical modelling seeks usability rather than perfection.
- 乙說（分離在高應變失效）：批評者發現大應變、損傷或主動收縮時，
  鬆弛速率本身隨應變改變，時間與非線性不可分離；此時需要全非線性
  黏彈性或損傷力學模型，參數數量與辨識難度大幅上升。

  View B (separability fails at high strain): critics have found that under large strain, damage or active contraction, the relaxation rate itself changes with strain, so time and nonlinearity cannot be separated; a fully nonlinear viscoelastic or damage-mechanics model is then needed, and the number of parameters and the difficulty of identification rise sharply.
- 蘊含：用 QLV 預測生理範圍內的血管壁行為合理；把它外推到創傷
  載荷或組織撕裂，就會低估應力峰值，屬不安全的用法。

  Implication: using QLV to predict arterial-wall behaviour within the physiological range is reasonable; extrapolating it to traumatic loading or tissue tearing will underestimate peak stress and is an unsafe use.

### 分歧 3：組織模量應該報「單一數字」，還是報「條件函數」？

- 甲說（單一數字派）：工程設計需要查表值，Rho 1993 式的標準量測
  給出可比較的 E，方便有限元模型直接取用。

  View A (the single-number school): engineering design needs look-up values, and standard measurements in the style of Rho (1993) give comparable values of E that finite element models can take up directly.
- 乙說（條件函數派）：Lakes 1999 強調模量隨頻率、溫度、水合、
  方向、預調理狀態而變，脫離條件的單一數字是假精確；乾骨模量可比
  濕骨高 10–20%，方向差異更可達兩倍。

  View B (the conditional-function school): Lakes (1999) emphasises that modulus varies with frequency, temperature, hydration, direction and preconditioning state, and that a single number detached from conditions is false precision; the modulus of dry bone can be 10–20% higher than that of wet bone, and directional differences can reach a factor of two.
- 蘊含：寫 Assignment 1 時，每個模量數字必須附條件（濕/乾、軸向/
  橫向、應變率）；只寫「骨的 E = 17 GPa」而不註條件，在嚴謹評分下
  應扣分。

  Implication: when writing Assignment 1, every modulus number must be accompanied by its conditions (wet/dry, axial/transverse, strain rate); writing only 'the E of bone = 17 GPa' without stating conditions should lose marks under rigorous assessment.

---

## 10 個深度問題

1. 為甚麼工程上用 σ 與 ε 而不用 F 與 ΔL？若試件長度加倍、截面積減半，
   哪些量不變，哪些量改變？

   Why does engineering use σ and ε rather than F and ΔL? If the specimen length is doubled and the cross-sectional area is halved, which quantities remain unchanged and which change?
2. 皮質骨拉伸強度約 120 MPa、壓縮強度約 170 MPa，為甚麼壓縮較強？
   這對骨折型態有何預測？

   Cortical bone has a tensile strength of about 120 MPa and a compressive strength of about 170 MPa; why is it stronger in compression? What does this predict about fracture patterns?
3. Maxwell 模型在恆定應力下應變無限增長，為甚麼它不能單獨描述韌帶？
   加上甚麼元件可修正？

   In the Maxwell model, strain grows without bound under constant stress; why can it not describe a ligament on its own? What element can be added to correct it?
4. Kelvin-Voigt 模型在階躍應變下預測無限大應力，物理上錯在哪？
   實驗中如何迴避這個奇異點？

   The Kelvin-Voigt model predicts infinite stress under a step strain; where is this physically wrong? How is this singularity avoided experimentally?
5. 同一組織，蠕變試驗與鬆弛試驗量到的時間常數為何一般不相等？
   兩者由甚麼關係連結？

   For the same tissue, why are the time constants measured in a creep test and a relaxation test generally not equal? By what relationship are the two linked?
6. 肌腱趾區的低剛度是「材料軟」還是「結構展開」？如何用顯微觀察
   區分兩種解釋？

   Is the low stiffness of the tendon toe region due to a 'soft material' or to 'structural unfolding'? How can microscopic observation distinguish the two explanations?
7. QLV 中若歸一化鬆弛函數 G(t) 與應變無關成立，設計一個實驗
   驗證它；甚麼結果會推翻它？

   If, in QLV, the normalised relaxation function G(t) is indeed independent of strain, design an experiment to verify this; what result would refute it?
8. 軟骨在快速載荷下顯得硬、慢速下顯得軟，用雙相 biphasic 觀點
   解釋，並預測關節長時間站立後的行為。

   Cartilage appears stiff under rapid loading and soft under slow loading; explain this from the biphasic viewpoint, and predict the behaviour of a joint after prolonged standing.
9. 有限元模型把鬆質骨設為均質 E = 500 MPa，可能在哪些位置
   系統性誤判應力？如何改進？

   If a finite element model treats trabecular bone as homogeneous with E = 500 MPa, at which locations might it systematically misjudge stress? How can this be improved?
10. 預調理 preconditioning 為甚麼能提高軟組織試驗的可重複性？
    它改變的是材料本身，還是量測狀態？

   Why can preconditioning improve the repeatability of soft-tissue tests? Does it change the material itself, or the measurement state?

---

## Deep Dive 1 應力應變與 Hooke 定律 Stress, Strain and Hooke's Law

### 雙語講解 Bilingual explanation

應力 stress 是「力除以面積」，應變 strain 是「變形除以原長」。
兩者都是把試件尺寸除掉之後的強度量 intensive quantities，因此
不同尺寸的試件可以互相比較。Hooke 定律只在線性彈性區成立；
超出屈服點 yield point 後，卸載會留下永久變形 permanent set。

Stress is 'force divided by area' and strain is 'deformation divided by original length'. Both are intensive quantities obtained after dividing out the specimen size, so specimens of different sizes can be compared with one another. Hooke's law holds only in the linear elastic region; beyond the yield point, unloading leaves a permanent set.

### 推導與算例 Derivation and worked example

軸向拉伸的定義與本構關係：

The definitions and constitutive relation for axial tension are:

$$
\sigma = \frac{F}{A_0}, \qquad \varepsilon = \frac{\Delta L}{L_0}, \qquad \sigma = E\varepsilon
$$

其中 F 為軸向力（N），A₀ 為初始截面積（m²），ΔL 為伸長量（m），
L₀ 為原長（m），E 為楊氏模量（Pa）。

Here F is the axial force (N), A₀ is the initial cross-sectional area (m²), ΔL is the elongation (m), L₀ is the original length (m), and E is Young's modulus (Pa).

算例：皮質骨試件截面積 20 mm²、原長 50 mm，受拉力 2000 N。
σ = 2000 N / 20×10⁻⁶ m² = 100 MPa。取 E = 17 GPa，
ε = 100 MPa / 17 GPa ≈ 0.00588，即 5880 microstrain，
ΔL = 0.00588 × 50 mm ≈ 0.294 mm。此應力已接近拉伸強度
約 120 MPa 的八成，屬高載荷；日常步行股骨應變約 1000–2000
microstrain，安全係數由此可見。

Worked example: a cortical bone specimen has a cross-sectional area of 20 mm² and an original length of 50 mm, and is subjected to a tensile force of 2000 N. σ = 2000 N / 20×10⁻⁶ m² = 100 MPa. Taking E = 17 GPa, ε = 100 MPa / 17 GPa ≈ 0.00588, i.e. 5880 microstrain, and ΔL = 0.00588 × 50 mm ≈ 0.294 mm. This stress is already close to eighty percent of the tensile strength of about 120 MPa, so it is a high load; during everyday walking, femoral strain is about 1000–2000 microstrain, from which the safety factor can be seen.

應變能密度（韌性的線性近似）為：

The strain energy density (the linear approximation to toughness) is:

$$
U = \int_0^{\varepsilon} \sigma \, d\varepsilon = \frac{\sigma^2}{2E}
$$

代入上例：U = (100×10⁶)² / (2×17×10⁹) ≈ 294 kJ/m³。
骨的韌性高於同等強度的陶瓷，正是膠原相提供裂紋橋接的結果
（Currey 2002 的核心論點）。

Substituting the example above: U = (100×10⁶)² / (2×17×10⁹) ≈ 294 kJ/m³. Bone is tougher than a ceramic of equivalent strength precisely as a result of the collagen phase providing crack bridging (the central argument of Currey 2002).

### 真實案例 Real case

髖關節置換 hip replacement 中，鈦合金股骨柄 E ≈ 110 GPa，
遠高於皮質骨 17 GPa，載荷被金屬「搶走」，周圍骨因應力遮蔽而
萎縮。低模量鈦合金（如 Ti-13Nb-13Zr，E 約 80 GPa）與多孔塗層
正是針對這個匯率失配的工程回應。

In hip replacement, a titanium-alloy femoral stem has E ≈ 110 GPa, far higher than cortical bone at 17 GPa, so the load is 'stolen' by the metal and the surrounding bone atrophies through stress shielding. Low-modulus titanium alloys (such as Ti-13Nb-13Zr, with E of about 80 GPa) and porous coatings are precisely the engineering response to this exchange-rate mismatch.

```mermaid
graph LR
    A[外力 F] --> B[除以面積得應力]
    B --> C[材料本構關係]
    C --> D[應變]
    D --> E[乘以原長得變形]
    C --> F[模量 E 決定匯率]
```

---

## Deep Dive 2 Maxwell 模型與應力鬆弛 Maxwell Model and Stress Relaxation

### 雙語講解 Bilingual explanation

Maxwell 模型 = 彈簧與阻尼器串聯 series。串聯意味著兩元件受力
相同、變形相加。給定階躍應變後，彈簧先被拉開，隨後阻尼器
慢慢流動，把彈簧的伸長「吃掉」，應力因此指數衰減——這就是
應力鬆弛 stress relaxation。

The Maxwell model consists of a spring and a dashpot in series. Series means that the two elements bear the same force and their deformations add. After a step strain is imposed, the spring is first stretched, and then the dashpot slowly flows, 'eating up' the extension of the spring, so the stress decays exponentially — this is stress relaxation.

### 推導 Derivation

總應變率為兩元件應變率之和：

The total strain rate is the sum of the strain rates of the two elements:

$$
\dot{\varepsilon} = \frac{\dot{\sigma}}{E} + \frac{\sigma}{\eta}
$$

其中 η 為黏度 viscosity（Pa·s）。恆定應變（ε̇ = 0）時解得：

Here η is the viscosity (Pa·s). For constant strain (ε̇ = 0), the solution is:

$$
\sigma(t) = \sigma_0 \, e^{-t/\tau}, \qquad \tau = \frac{\eta}{E}
$$

τ 為鬆弛時間 relaxation time。算例：韌帶試件 E = 300 MPa、
η = 3000 MPa·s，則 τ = 10 s。階躍應變 4% 產生初始應力
σ₀ = 300 MPa × 0.04 = 12 MPa；10 s 後剩 12/e ≈ 4.4 MPa；
30 s 後剩 12e⁻³ ≈ 0.6 MPa。真實韌帶不會鬆弛到零，因為還有
平衡彈性——這正是標準線性固體要加一根並聯彈簧的原因。

τ is the relaxation time. Worked example: a ligament specimen has E = 300 MPa and η = 3000 MPa·s, so τ = 10 s. A step strain of 4% produces an initial stress σ₀ = 300 MPa × 0.04 = 12 MPa; after 10 s, 12/e ≈ 4.4 MPa remains, and after 30 s, 12e⁻³ ≈ 0.6 MPa remains. A real ligament does not relax to zero, because there is also equilibrium elasticity — this is exactly why the standard linear solid adds a spring in parallel.

恆定應力下 Maxwell 模型給出 ε(t) = σ₀/E + σ₀t/η，後項隨時間
線性無限增長，代表流體行為 fluid-like，不適合固體組織。

Under constant stress, the Maxwell model gives ε(t) = σ₀/E + σ₀t/η, and the second term grows linearly without bound over time, representing fluid-like behaviour that is not suitable for solid tissues.

### 真實案例 Real case

牙齒矯正 orthodontics 中，牙周韌帶 periodontal ligament 的
鬆弛決定矯正力衰減速率：加力後數小時內力值下降，臨床上因此
需要定期複診加力。鬆弛太快則牙齒移動效率低，太慢則牙根吸收
風險上升，τ 是兩者之間的設計參數。

In orthodontics, relaxation of the periodontal ligament determines the rate at which orthodontic force decays: the force value falls within a few hours after loading, so clinically, regular follow-up visits are needed to reapply force. If relaxation is too fast, tooth movement is inefficient; if it is too slow, the risk of root resorption rises, and τ is the design parameter between the two.

```mermaid
sequenceDiagram
    participant L as 載荷 Load
    participant S as 彈簧 Spring
    participant D as 阻尼器 Dashpot
    L->>S: 階躍應變 step strain
    S->>D: 應力傳遞
    D-->>S: 緩慢流動釋放伸長
    S-->>L: 應力指數衰減
```

---

## Deep Dive 3 Kelvin-Voigt 模型與蠕變 Kelvin-Voigt Model and Creep

### 雙語講解 Bilingual explanation

Kelvin-Voigt 模型 = 彈簧與阻尼器並聯 parallel。並聯意味著兩
元件變形相同、受力相加。恆定應力下，阻尼器拖慢彈簧伸長，
應變以指數方式逼近平衡值——這就是蠕變 creep。卸載後應變
逐漸回復，稱為蠕變回復 creep recovery。

The Kelvin-Voigt model consists of a spring and a dashpot in parallel. Parallel means that the two elements undergo the same deformation and their forces add. Under constant stress, the dashpot slows the extension of the spring, and the strain approaches its equilibrium value exponentially — this is creep. After unloading, the strain gradually recovers, which is called creep recovery.

### 推導 Derivation

並聯的應力平衡：

The stress balance for the parallel arrangement is:

$$
\sigma = E\varepsilon + \eta\dot{\varepsilon}
$$

恆定應力 σ₀、初始應變為零時解得：

For constant stress σ₀ and zero initial strain, the solution is:

$$
\varepsilon(t) = \frac{\sigma_0}{E}\left(1 - e^{-t/\tau_r}\right), \qquad \tau_r = \frac{\eta}{E}
$$

τ_r 為遲滯時間 retardation time。算例：椎間盤纖維環試件
E = 5 MPa、η = 50 MPa·s，τ_r = 10 s。施加 σ₀ = 0.5 MPa，
平衡應變 = 0.1（10%）；10 s 時達 63% 即 6.3%；30 s 時達
95% 即 9.5%。這解釋了為甚麼久坐後身高可減少約 1–2 cm：
椎間盤在體重下蠕變，躺下卸載後夜間回復。

τ_r is the retardation time. Worked example: for a specimen of the annulus fibrosus of an intervertebral disc, E = 5 MPa and η = 50 MPa·s, so τ_r = 10 s. Applying σ₀ = 0.5 MPa gives an equilibrium strain of 0.1 (10%); at 10 s it reaches 63%, i.e. 6.3%, and at 30 s it reaches 95%, i.e. 9.5%. This explains why body height can decrease by about 1–2 cm after prolonged sitting: the intervertebral discs creep under body weight and recover overnight after unloading while lying down.

此模型的缺陷：階躍應變要求阻尼器瞬間變形，預測應力無限大；
且它沒有瞬時彈性應變。真實組織兩者皆有，故實務上用
標準線性固體或廣義模型 generalized model（多個 Kelvin 臂串聯）。

The defect of this model is that a step strain requires the dashpot to deform instantaneously, predicting infinite stress; moreover, it has no instantaneous elastic strain. Real tissues have both, so in practice the standard linear solid or a generalized model (multiple Kelvin arms in series) is used.

### 真實案例 Real case

長時間站立後軟骨蠕變使關節間隙變窄，接觸面積增大、峰值應力
下降——蠕變在此是保護機制。但若蠕變過度（如韌帶鬆弛症），
關節穩定性下降，半月板剪切應力上升。

After prolonged standing, cartilage creep narrows the joint space, increasing the contact area and reducing the peak stress — here creep is a protective mechanism. But if creep is excessive (for example, in ligament laxity syndromes), joint stability decreases and the shear stress on the meniscus rises.

```mermaid
stateDiagram-v2
    [*] --> 未載入
    未載入 --> 蠕變中: 施加恆定應力
    蠕變中 --> 平衡: 應變逼近穩態
    平衡 --> 回復中: 卸載
    回復中 --> 未載入: 應變歸零
```

---

## Deep Dive 4 Fung QLV 與軟組織非線性 Fung QLV and Soft-Tissue Nonlinearity

### 雙語講解 Bilingual explanation

肌腱、皮膚、動脈的 σ–ε 曲線先平後陡：趾區 toe region 來自
膠原纖維捲曲展開，線性區來自纖維本身被拉伸。指數型本構
exponential constitutive law 常寫成 σ = A(e^{Bε} − 1)。
Fung 1972 的洞見是：非線性形狀與時間衰減可以分離處理。

The σ–ε curves of tendon, skin and arteries are first flat and then steep: the toe region comes from the uncrimping of collagen fibres, and the linear region comes from stretching of the fibres themselves. An exponential constitutive law is often written as σ = A(e^{Bε} − 1). Fung (1972)'s insight was that the nonlinear shape and the time decay can be treated separately.

### 推導與算例 Derivation and worked example

QLV 的卷積形式：

The convolution form of QLV is:

$$
\sigma(t) = \int_0^{t} G(t-s)\, \frac{\partial \sigma^e[\varepsilon(s)]}{\partial s} \, ds
$$

其中 σ^e(ε) 為瞬時彈性響應 instantaneous elastic response，
G(t) 為歸一化鬆弛函數 reduced relaxation function，G(0) = 1，
長時間趨於 G(∞) < 1。

Here σ^e(ε) is the instantaneous elastic response and G(t) is the reduced relaxation function, with G(0) = 1 and G(∞) < 1 at long times.

算例：皮膚試件 σ^e = 0.5(e^{8ε} − 1) MPa。階躍應變 ε = 0.3 時
σ^e = 0.5(e^{2.4} − 1) ≈ 0.5(11.02 − 1) = 5.01 MPa。
若 G(t) = 0.4 + 0.6e^{−t/20}（t 以秒計），則 20 s 後
G = 0.4 + 0.6/e ≈ 0.62，應力 ≈ 3.11 MPa；長時間平衡應力
= 0.4 × 5.01 ≈ 2.0 MPa。注意：換一個應變值，衰減比例不變，
這正是 QLV 可用一組 G(t) 描述所有應變水準的原因。

Worked example: for a skin specimen, σ^e = 0.5(e^{8ε} − 1) MPa. At a step strain of ε = 0.3, σ^e = 0.5(e^{2.4} − 1) ≈ 0.5(11.02 − 1) = 5.01 MPa. If G(t) = 0.4 + 0.6e^{−t/20} (with t in seconds), then after 20 s, G = 0.4 + 0.6/e ≈ 0.62 and the stress is ≈ 3.11 MPa; the long-time equilibrium stress is 0.4 × 5.01 ≈ 2.0 MPa. Note that if a different strain value is used, the proportion of decay is unchanged; this is exactly why QLV can describe all strain levels with a single G(t).

切線模量 tangent modulus E_t = dσ/dε = 4e^{8ε} MPa：
ε = 0 時 4 MPa，ε = 0.3 時約 44 MPa——剛度隨應變增加
十倍，這是軟組織「越拉越硬」的自我保護。

The tangent modulus E_t = dσ/dε = 4e^{8ε} MPa: it is 4 MPa at ε = 0 and about 44 MPa at ε = 0.3 — the stiffness increases tenfold with strain, which is the self-protection by which soft tissues become 'harder the more they are stretched'.

### 真實案例 Real case

皮膚擴張器 tissue expander 用於重建手術：注入鹽水後皮膚應力
先衝高再鬆弛，醫生分次注水正是利用 QLV 式鬆弛，讓組織在
不撕裂的前提下逐步生長。一次注滿會使應力停留在高位，
導致皮膚缺血壞死。

A tissue expander is used in reconstructive surgery: after saline is injected, the skin stress first rises sharply and then relaxes, and doctors inject in stages precisely by exploiting QLV-type relaxation so that the tissue grows gradually without tearing. Filling it all at once would keep the stress at a high level and cause ischaemic necrosis of the skin.

```mermaid
flowchart LR
    A[應變歷史] --> B[非線性彈性響應]
    B --> C[卷積鬆弛函數]
    C --> D[實際應力]
    E[趾區纖維展開] --> B
    F[時間衰減] --> C
```

---

## Deep Dive 5 五種組織的力學地圖 Mechanical Map of Five Tissues

### 雙語講解 Bilingual explanation

把組織放在同一張表上，數量級差異一目了然。注意每個數字都
附條件：濕潤、生理溫度、沿纖維或骨軸方向、準靜態載荷。
脫離條件比較數字，正是分歧 3 所批評的假精確。

Putting the tissues in a single table makes the differences in order of magnitude clear at a glance. Note that every number comes with conditions: hydrated, at physiological temperature, along the fibre or bone-axis direction, and under quasi-static loading. Comparing numbers detached from their conditions is exactly the false precision criticised in Disagreement 3.

| 組織 Tissue | 模量 E | 強度 Strength | 主要變形機制 |
|---|---|---|---|
| 皮質骨 cortical bone | 15–20 GPa | 拉 100–150 MPa | 礦物相承壓、膠原抗拉 |
| 鬆質骨 trabecular bone | 0.1–2 GPa（表觀） | 2–20 MPa | 骨小樑彎曲與屈曲 |
| 肌腱 tendon | 線性區 0.8–1.5 GPa | 50–100 MPa | 纖維展開後拉伸 |
| 韌帶 ligament | 0.2–0.5 GPa | 20–50 MPa | 纖維募集 recruitment |
| 軟骨 cartilage | 0.5–1 MPa（壓縮） | 壓縮約 5–10 MPa | 液體加壓與固體骨架 |

### 算例 Worked example

跟腱 Achilles tendon 截面積約 70 mm²，跑步時承受約 4000 N，
σ = 4000 / 70×10⁻⁶ ≈ 57 MPa，已達強度下限附近；取線性區
E = 1.2 GPa，ε ≈ 4.8%，接近肌腱生理應變上限約 4–6%。
這解釋了跟腱斷裂多發生在爆發性起跳：應變率上升使表觀模量
與峰值應力同時上升，安全邊際被吃掉。

The Achilles tendon has a cross-sectional area of about 70 mm² and bears about 4000 N during running, so σ = 4000 / 70×10⁻⁶ ≈ 57 MPa, already close to the lower bound of its strength; taking the linear-region E = 1.2 GPa gives ε ≈ 4.8%, close to the upper limit of physiological tendon strain of about 4–6%. This explains why Achilles tendon rupture mostly occurs during explosive take-off: as the strain rate rises, the apparent modulus and the peak stress rise together, and the safety margin is consumed.

鬆質骨密度效應：表觀模量近似 E ∝ ρ²。若骨密度下降 30%
（ρ 變 0.7 倍），E 變 0.49 倍，約減半；同樣載荷下應變
約加倍，骨小樑屈曲風險非線性上升（Gibson 1988 的縮放律）。

The density effect in trabecular bone: the apparent modulus approximately follows E ∝ ρ². If bone density falls by 30% (ρ becomes 0.7 times its original value), E becomes 0.49 times its original value, roughly halving; under the same load the strain roughly doubles, and the risk of trabecular buckling rises nonlinearly (Gibson (1988)'s scaling law).

### 真實案例 Real case

人工韌帶 graft 選擇：自體髕腱 graft 初始剛度接近原生前十字
韌帶 ACL，但植入後經歷壞死—再血管化—重塑，模量先降後升，
復健載荷必須跟隨這條時間曲線，而非只看手術當日的數字。

Choice of ligament graft: an autologous patellar tendon graft initially has a stiffness close to that of the native anterior cruciate ligament (ACL), but after implantation it undergoes necrosis, revascularisation and remodelling, with the modulus first falling and then rising, so rehabilitation loading must follow this time curve rather than looking only at the number on the day of surgery.

```mermaid
classDiagram
    class 組織 {
        模量
        強度
        黏彈性
    }
    class 皮質骨
    class 鬆質骨
    class 肌腱
    class 韌帶
    class 軟骨
    組織 <|-- 皮質骨
    組織 <|-- 鬆質骨
    組織 <|-- 肌腱
    組織 <|-- 韌帶
    組織 <|-- 軟骨
```

---

## 詳解 1 為甚麼用應力應變而非力與變形

F 與 ΔL 依賴試件尺寸：同一材料做成兩倍長，ΔL 加倍；截面積
減半，F 減半，但材料本身沒有變。σ = F/A 與 ε = ΔL/L₀ 把
尺寸除掉，得到可跨試件、跨實驗室比較的強度量。
算例：試件 A：L₀ = 50 mm、A = 20 mm²，F = 2000 N 時
ΔL = 0.294 mm（見 Deep Dive 1）。試件 B：L₀ = 100 mm、
A = 10 mm²，同材料受 F = 1000 N，σ 同為 100 MPa，
ε 同為 0.588%，但 ΔL = 0.588 mm。不變的是 σ、ε、E；
改變的是 F 與 ΔL。有限元與植入物設計查的永遠是前者。

F and ΔL depend on specimen size: if the same material is made twice as long, ΔL doubles; if the cross-sectional area is halved, F is halved, but the material itself has not changed. σ = F/A and ε = ΔL/L₀ divide out the size, giving intensive quantities that can be compared across specimens and across laboratories. Worked example: specimen A has L₀ = 50 mm and A = 20 mm², and at F = 2000 N, ΔL = 0.294 mm (see Deep Dive 1). Specimen B has L₀ = 100 mm and A = 10 mm²; the same material under F = 1000 N has the same σ of 100 MPa and the same ε of 0.588%, but ΔL = 0.588 mm. What stays unchanged is σ, ε and E; what changes is F and ΔL. Finite element analysis and implant design always look up the former.

## 詳解 2 骨為何壓縮強於拉伸

骨是礦物—膠原複合材料：羥基磷灰石抗壓、膠原抗拉。拉伸時
微裂紋張開 mode I 開裂，裂紋尖端應力集中使斷裂提前；
壓縮時裂紋閉合，破壞需靠剪切滑移與屈曲，門檻較高。
數字：皮質骨拉伸強度約 120 MPa、壓縮約 170 MPa、剪切
僅約 65 MPa。預測：長骨受彎曲時，拉伸側先開裂——臨床上
脛骨骨折的蝶形碎片 butterfly fragment 出現在壓縮側，
正是拉伸側先斷、壓縮側後碎的證據。設計骨釘時也要避免
在骨上製造拉伸應力集中孔。

Bone is a mineral–collagen composite: hydroxyapatite resists compression and collagen resists tension. In tension, microcracks open in mode I cracking, and stress concentration at the crack tip brings fracture forward; in compression, cracks close and failure requires shear sliding and buckling, so the threshold is higher. The numbers: cortical bone has a tensile strength of about 120 MPa, a compressive strength of about 170 MPa, and a shear strength of only about 65 MPa. Prediction: when a long bone is bent, the tensile side cracks first — clinically, the butterfly fragment in a tibial fracture appears on the compressive side, which is precisely evidence that the tensile side breaks first and the compressive side fragments afterwards. When designing bone screws, one must also avoid creating tensile stress-concentration holes in the bone.

## 詳解 3 Maxwell 模型為何不能單獨描述韌帶

恆定應力下 Maxwell 應變 ε(t) = σ₀/E + σ₀t/η 隨時間無限
增長，意味著韌帶在體重下會像蜂蜜一樣流走，這與事實不符：
韌帶蠕變會趨於平台。修正方法：在 Maxwell 臂旁並聯一根
平衡彈簧 E∞，得到標準線性固體。算例：E∞ = 100 MPa、
Maxwell 臂 E₁ = 200 MPa、η = 2000 MPa·s。瞬時模量
= 300 MPa，長期模量 = 100 MPa；階躍應變 4% 時應力由
12 MPa 鬆弛至 4 MPa 而非零，τ = η/E₁ = 10 s。
既保留鬆弛，又保證固體性，這是韌帶建模的最低配置。

Under constant stress, the Maxwell strain ε(t) = σ₀/E + σ₀t/η grows without bound over time, meaning that a ligament under body weight would flow away like honey, which does not match reality: ligament creep levels off at a plateau. The fix is to place an equilibrium spring E∞ in parallel with the Maxwell arm, giving the standard linear solid. Worked example: E∞ = 100 MPa, the Maxwell arm has E₁ = 200 MPa and η = 2000 MPa·s. The instantaneous modulus is 300 MPa and the long-term modulus is 100 MPa; at a step strain of 4%, the stress relaxes from 12 MPa to 4 MPa rather than to zero, with τ = η/E₁ = 10 s. This retains relaxation while guaranteeing solid-like behaviour, and it is the minimum configuration for modelling a ligament.

## 詳解 4 Kelvin-Voigt 的無限應力奇異點

並聯阻尼器的應力為 ηε̇。階躍應變要求 ε 在零時間內跳變，
ε̇ → ∞，故 σ → ∞。物理上錯在假設載荷可瞬間施加且阻尼器
是理想線性黏壺。實驗迴避方法：載荷以有限速率 ramp 施加，
並把 ramp 段數據納入擬合而非假裝是階躍；或改用標準線性
固體，其瞬時反應由彈簧承擔，應力有限。
算例：η = 50 MPa·s，若應變在 0.1 s 內升至 10%，
平均 ε̇ = 1 s⁻¹，阻尼應力 = 50 MPa，遠大於彈簧應力
5 MPa——量測到的「瞬時模量」其實主要是黏性假象，
報告時必須註明載入速率。

The stress in the parallel dashpot is ηε̇. A step strain requires ε to jump in zero time, so ε̇ → ∞ and hence σ → ∞. Physically, the error lies in assuming that the load can be applied instantaneously and that the dashpot is an ideal linear viscous pot. Ways to avoid this experimentally: apply the load as a ramp at a finite rate and include the ramp-segment data in the fit rather than pretending it is a step; or switch to the standard linear solid, whose instantaneous response is borne by a spring, so the stress is finite. Worked example: with η = 50 MPa·s, if the strain rises to 10% within 0.1 s, the average ε̇ = 1 s⁻¹ and the dashpot stress is 50 MPa, far larger than the spring stress of 5 MPa — the measured 'instantaneous modulus' is actually mostly a viscous artefact, and the loading rate must be stated when reporting it.

## 詳解 5 蠕變與鬆弛時間常數為何不同

兩者量的是同一材料的兩種邊界條件，時間常數由不同組合決定。
標準線性固體中，鬆弛時間 τ_σ = η/E₁；蠕變遲滯時間
τ_ε = η(E∞ + E₁)/(E∞E₁)，恆大於 τ_σ。算例取詳解 3 參數：
τ_σ = 2000/200 = 10 s；τ_ε = 2000×300/(100×200) = 30 s。
直覺：蠕變時平衡彈簧與 Maxwell 臂共同抵抗，系統「更硬」，
阻尼器流動更慢。兩函數由 Laplace 變換互為倒數關係連結：
蠕變柔量 J(t) 與鬆弛模量 E(t) 滿足 ∫₀ᵗ E(t−s)J(s)ds = t。
考試若把兩者當成同一常數，必然失分。

The two tests measure two boundary conditions of the same material, and their time constants are determined by different combinations. In the standard linear solid, the relaxation time is τ_σ = η/E₁, while the creep retardation time is τ_ε = η(E∞ + E₁)/(E∞E₁), which is always greater than τ_σ. Taking the parameters from Detailed Explanation 3 as an example: τ_σ = 2000/200 = 10 s and τ_ε = 2000×300/(100×200) = 30 s. Intuition: during creep, the equilibrium spring and the Maxwell arm resist together, the system is 'stiffer', and the dashpot flows more slowly. The two functions are linked by a reciprocal relationship through the Laplace transform: the creep compliance J(t) and the relaxation modulus E(t) satisfy ∫₀ᵗ E(t−s)J(s)ds = t. In an exam, treating the two as the same constant will certainly lose marks.

## 詳解 6 趾區是材料軟還是結構展開

主要是結構展開。偏光顯微鏡顯示未載入肌腱膠原纖維呈波浪狀
捲曲 crimp，週期約 10–20 μm；趾區應變（約 0–2%）對應
捲曲被拉直，纖維本身幾乎未被拉伸，故剛度低。進入線性區後
纖維軸向受拉，模量跳升至約 1 GPa。區分實驗：若是材料軟，
顯微下纖維應同步伸長；實際觀察到的是捲曲角度減小而纖維
長度不變，支持結構說。工程類比：捲曲纖維像電話線，
先拉直、後拉伸。人工肌腱若要複製趾區，必須複製捲曲幾何，
只調材料模量做不到。

It is mainly structural unfolding. Polarised-light microscopy shows that the collagen fibres of an unloaded tendon are wavy and crimped, with a period of about 10–20 μm; the toe-region strain (about 0–2%) corresponds to the crimp being pulled straight, while the fibres themselves are hardly stretched at all, so the stiffness is low. Once the linear region is entered, the fibres are loaded axially in tension and the modulus jumps to about 1 GPa. An experiment to distinguish the explanations: if the material were soft, the fibres should lengthen in step under the microscope; what is actually observed is that the crimp angle decreases while the fibre length stays unchanged, supporting the structural account. An engineering analogy: a crimped fibre is like a telephone cord — first it is pulled straight, then it is stretched. If an artificial tendon is to reproduce the toe region, it must reproduce the crimp geometry; adjusting the material modulus alone cannot do it.

## 詳解 7 如何驗證或推翻 QLV 分離假設

實驗設計：同一試件在多個應變水準（如 ε = 0.1、0.2、0.3、0.4）
各做階躍鬆弛試驗，階躍間充分回復並重新預調理；把每條
σ(t) 除以其峰值 σ(0⁺) 得歸一化曲線。QLV 預測所有曲線重合
為同一 G(t)。推翻證據：歸一化曲線系統性分離，例如高應變
鬆弛明顯更快，代表 G 依賴 ε，分離假設失效。
統計上應比較曲線間差異與試件內重複量測變異，避免把噪聲
誤判為效應。Fung 1972 的原始數據在生理範圍內支持重合，
但損傷後組織通常不重合——這正是分歧 2 的實驗判準。

Experimental design: on the same specimen, perform step-relaxation tests at several strain levels (for example ε = 0.1, 0.2, 0.3, 0.4), allowing full recovery and re-preconditioning between steps; divide each σ(t) by its peak σ(0⁺) to obtain a normalised curve. QLV predicts that all the curves coincide as a single G(t). Evidence that would refute it: the normalised curves separate systematically, for example with markedly faster relaxation at high strain, showing that G depends on ε and the separability assumption fails. Statistically, the differences between curves should be compared with the within-specimen repeat-measurement variability, to avoid mistaking noise for an effect. Fung (1972)'s original data support coincidence within the physiological range, but damaged tissue usually does not coincide — this is exactly the experimental criterion in Disagreement 2.

## 詳解 8 軟骨的雙相反應與久站行為

軟骨由膠原—蛋白聚醣固體骨架與約 70–80% 水分組成。
快速載荷時水來不及流出，液體加壓承擔大部分載荷，
表觀模量高（動態模量可達 10–20 MPa 量級）；慢速載荷時水
滲出，載荷轉移至固體骨架，平衡模量僅約 0.5–1 MPa。
久站預測：軟骨持續蠕變、變薄，接觸面積增大使峰值應力
下降，但固體骨架應變上升；若站立過久後突然跑動，
尚未回復的軟骨保護能力下降。步行時載荷循環卸載，
液體回吸，這是關節「越走越潤滑」的力學基礎，
也是 Cowin 2007 多孔彈性框架的典型應用。

Cartilage consists of a collagen–proteoglycan solid skeleton and about 70–80% water. Under rapid loading, the water has no time to flow out, fluid pressurisation carries most of the load, and the apparent modulus is high (the dynamic modulus can reach the order of 10–20 MPa); under slow loading, water exudes, the load transfers to the solid skeleton, and the equilibrium modulus is only about 0.5–1 MPa. Prediction for prolonged standing: the cartilage keeps creeping and thinning, the contact area grows so the peak stress falls, but the strain in the solid skeleton rises; if one suddenly runs after standing for too long, the not-yet-recovered cartilage has reduced protective capacity. During walking, the load is cyclically removed and fluid is re-imbibed; this is the mechanical basis of the joint becoming 'more lubricated the more one walks', and a typical application of Cowin 2007's poroelastic framework.

## 詳解 9 均質鬆質骨假設的系統性誤判

把鬆質骨設為均質 E = 500 MPa 有三個系統性問題。
其一，忽略密度梯度：椎體中央密度低、邊緣高，均質模型
高估中央剛度、低估邊緣應力。其二，忽略各向異性：骨小樑
沿主應力方向排列，橫向模量可低兩至三倍，均質模型誤判
剪切傳遞。其三，忽略局部屈曲：表觀應變 1% 時，細長骨小樑
局部應變可放大數倍，均質模型看不到微損傷起點。
改進：由 CT 灰度映射密度再以 E ∝ ρ² 賦值（heterogeneous
mapping），或用微有限元 micro-FE 直接建模骨小樑幾何，
代價是計算量與分割誤差敏感度上升。

Treating trabecular bone as homogeneous with E = 500 MPa has three systematic problems. First, it ignores the density gradient: the centre of a vertebral body has low density and the periphery high density, so a homogeneous model overestimates the central stiffness and underestimates the peripheral stress. Second, it ignores anisotropy: trabeculae are aligned along the principal stress direction, and the transverse modulus can be two to three times lower, so a homogeneous model misjudges shear transfer. Third, it ignores local buckling: at an apparent strain of 1%, the local strain in slender trabeculae can be amplified several-fold, and a homogeneous model cannot see where microdamage begins. Improvements: map density from CT grey values and then assign values using E ∝ ρ² (heterogeneous mapping), or use micro-finite-element (micro-FE) modelling to model the trabecular geometry directly, at the cost of increased computation and sensitivity to segmentation error.

## 詳解 10 預調理改變的是材料還是量測狀態

兩者都有，但主要是把材料帶到可重複的參考狀態。
未預調理的軟組織首次載入曲線與後續不同：纖維重排、水分
重新分布、黏彈性歷史未消退。反覆載入 5–10 次後，滯後環
hysteresis loop 穩定，稱為擬彈性 pseudoelastic 狀態
（Fung 1993）。算例概念：首次循環耗散能量可比穩定循環
高 30–50%，若不預調理就量模量，同一試件重測結果可差
一至兩成。注意預調理本身也是干預：過度預調理可能造成
微損傷，使模量下降。報告方法時須寫明預調理的應變幅值、
次數與速率，否則數據不可比較——這呼應分歧 3 的條件函數觀。

Both, but mainly it brings the material to a repeatable reference state. The first loading curve of unpreconditioned soft tissue differs from subsequent ones: fibres rearrange, water redistributes, and the viscoelastic history has not yet faded. After 5–10 cycles of repeated loading, the hysteresis loop stabilises, in what is called the pseudoelastic state (Fung (1993)). An illustrative calculation: the energy dissipated in the first cycle can be 30–50% higher than in the stabilised cycle, and if the modulus is measured without preconditioning, repeat measurements on the same specimen can differ by ten to twenty percent. Note that preconditioning is itself an intervention: excessive preconditioning may cause microdamage and reduce the modulus. When reporting methods, the strain amplitude, number of cycles and rate of preconditioning must be stated, otherwise the data are not comparable — this echoes the conditional-function view in Disagreement 3.

---

## 本週自查清單 Self-Check Checklist

- [ ] 能默寫 σ、ε 定義與 Hooke 定律，並完成 Deep Dive 1 算例
  - [ ] Can write from memory the definitions of σ and ε and Hooke's law, and complete the Deep Dive 1 worked example.
- [ ] 能由串並聯關係推導 Maxwell 鬆弛與 Kelvin-Voigt 蠕變
  - [ ] Can derive Maxwell relaxation and Kelvin-Voigt creep from the series and parallel relationships.
- [ ] 能解釋 τ = η/E 的物理意義與 37% 判準
  - [ ] Can explain the physical meaning of τ = η/E and the 37% criterion.
- [ ] 能寫出 QLV 卷積式並說明 G(t) 歸一化的含義
  - [ ] Can write the QLV convolution equation and explain what the normalisation of G(t) means.
- [ ] 能背出五種組織模量的數量級並附條件
  - [ ] Can recall the orders of magnitude of the moduli of the five tissues, together with their conditions.
- [ ] 能比較 Fung 1993、Winter 2009、Cowin 2007 的定位差異
  - [ ] Can compare the respective roles of Fung (1993), Winter 2009 and Cowin 2007.
- [ ] 能指出 Rho 1993「材料模量 vs 表觀模量」之分
  - [ ] Can point out Rho (1993)'s distinction between 'material modulus vs apparent modulus'.
- [ ] 能設計驗證 QLV 分離假設的實驗（詳解 7）
  - [ ] Can design an experiment to test the QLV separability assumption (Detailed Explanation 7).

## 引用格式提醒 Citation Notes

- 教科書引用須含版次與 ISBN：Fung 1993（2nd ed.）、Winter 2009
  （4th ed.）、Cowin 2007（2nd ed.）、Currey 2002。

  Textbook citations must include the edition and ISBN: Fung (1993) (2nd ed.), Winter 2009 (4th ed.), Cowin 2007 (2nd ed.) and Currey 2002.
- 論文引用須核對期刊名拼寫：*Biorheology*（非 Biorehology）、
  *Journal of Biomechanics*。

  Paper citations must check the spelling of journal names: *Biorheology* (not Biorehology) and *Journal of Biomechanics*.
- 線上資源引用須註明存取日期，且不可把振動或金屬材料的
  數值移植為組織性質。

  Citations of online resources must state the access date, and values from vibration or metal materials must not be transplanted as tissue properties.
- 所有模量與強度數字必須附條件：水合狀態、方向、應變率、
  溫度。這是本週閱讀最重要的一課：數字離開條件，就不是科學。

  All modulus and strength numbers must be accompanied by conditions: hydration state, direction, strain rate and temperature. This is the most important lesson of this week's reading: a number detached from its conditions is not science.
