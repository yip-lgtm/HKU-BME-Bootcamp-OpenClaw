# Week 13 Self-Quiz — Biomechanics (BMED2600)

> **Format 形式**：Self-assessment 自我評估 | **Time 時間**：約 45 分鐘

> **Format**: Self-assessment | **Time**: about 45 minutes
> **Instructions 指引**：先獨立完成全部題目，再對照文末答案與詳解；不要先看答案，否則測不出自己是真懂還是只認得公式。

> **Instructions**: Complete all questions independently first, then compare with the answers and detailed explanations at the end; do not look at the answers first, otherwise you cannot tell whether you truly understand or merely recognise the formulae.
> **Scope 範圍**：骨的應力—應變、皮質骨與鬆質骨、黏彈性模型、肌腱 toe region、斷裂力學、骨重塑、應力遮蔽與骨支架設計。

> **Scope**: Bone stress–strain, cortical and trabecular bone, viscoelastic models, the tendon toe region, fracture mechanics, bone remodelling, stress shielding, and bone scaffold design.

本週測驗的核心不是背誦名詞，而是建立一條完整的推理鏈：外力如何變成組織內部的應力與應變，材料結構如何決定剛度與強度，時間如何改變軟組織的反應，以及植入物如何反過來改變骨的生物學命運。每一道題都要求你同時檢查單位、數量級與生理合理性。例如算出骨應變 13% 卻不覺得奇怪，通常代表單位或小數點出了錯；算出安全係數小於 1 卻寫「安全」，則是臨床判斷失效。生物力學的考試分數，一半在計算，一半在這種數量級直覺。

The core of this week's quiz is not memorising terms, but building a complete chain of reasoning: how an external force becomes stress and strain inside tissue, how material structure determines stiffness and strength, how time changes the response of soft tissue, and how an implant in turn changes the biological fate of bone. Every question requires you to check units, orders of magnitude, and physiological plausibility at the same time. For example, calculating a bone strain of 13% without finding it strange usually means a unit or decimal-point error; calculating a safety factor below 1 yet writing “safe” means clinical judgement has failed. Half of a biomechanics exam mark lies in calculation, and half in this order-of-magnitude intuition.

## 中英對照術語表 Terminology

Bilingual terminology table.

| 中文 | English | 本週用法 |
|---|---|---|
| 應力 | stress, σ | 單位面積受力，單位 Pa 或 MPa |
| 應變 | strain, ε | 長度變化除以原長，無單位，常用 % 或 με |
| 楊氏模量 | Young's modulus, E | 線性區應力—應變斜率，代表剛度 |
| 皮質骨 | cortical bone | 致密外層骨，E 約 15–20 GPa |
| 鬆質骨／小梁骨 | trabecular / cancellous bone | 多孔網絡，表觀 E 約 0.1–2 GPa |
| 表觀密度 | apparent density | 含孔隙的整體密度，g/cm³ |
| 孔隙率 | porosity | 孔隙體積佔總體積比例 |
| 蠕變 | creep | 恆定應力下應變隨時間增加 |
| 應力鬆弛 | stress relaxation | 恆定應變下應力隨時間下降 |
| 黏彈性 | viscoelasticity | 同時具彈性與黏性、反應依賴時間 |
| 鬆弛時間 | relaxation time, τ | η/E，單位秒 |
| 屈服 | yielding | 開始出現不可逆塑性變形 |
| 泊松比 | Poisson's ratio, ν | 橫向應變與軸向應變之比的負值 |
| 應力遮蔽 | stress shielding | 植入物分擔過多負荷令骨被卸載 |
| 骨重塑 | bone remodelling | 破骨吸收與成骨形成之間的平衡 |
| 斷裂韌性 | fracture toughness, K_IC | 抵抗裂紋擴展的能力，MPa√m |
| 安全係數 | safety factor | 失效負荷除以工作負荷 |
| 趾區 | toe region | 肌腱低剛度的初始非線性區 |
| 膠原捲曲 | collagen crimp | 膠原纖維的波浪狀捲曲結構 |
| 支架剛度 | scaffold stiffness, k | 力除以位移，N/mm |

```mermaid
mindmap
  root((Week 13 Biomechanics))
    Bone mechanics
      Stress and strain
      Cortical bone
      Trabecular bone
    Viscoelasticity
      Maxwell model
      Kelvin Voigt model
      Fung QLV
    Soft tissue
      Toe region
      Collagen crimp
    Failure
      Von Mises
      Fracture toughness
    Adaptation
      Wolff law
      Frost mechanostat
      Stress shielding
    Design
      Gibson Ashby
      Scaffold porosity
```

## 5 個核心心智模型

5 core mental models.

### 模型 1：應力—應變即材料身分證 — Hooke 1678

Mental model 1: The stress–strain curve as a material identity card — Hooke 1678.

- **機制 Mechanism**：在小應變線性區，σ = Eε。E 不是「強度」，而是斜率；屈服應力與極限應力才描述何時壞。把剛度、強度、韌性混為一談，是本週最常見的錯誤。

- **Mechanism**: In the small-strain linear region, σ = Eε. E is not “strength” but slope; yield stress and ultimate stress describe when failure occurs. Confusing stiffness, strength, and toughness is the most common error this week.
- **BME 應用**：由負荷與截面積算 σ，再由 E 預測 ε 與位移，用於骨折固定、支架與假體初步設計。

- **BME application**: Calculate σ from load and cross-sectional area, then use E to predict ε and displacement, for preliminary design of fracture fixation, scaffolds, and prostheses.
- **具體數字**：皮質骨 E 約 18 GPa、拉伸屈服約 120 MPa 量級，對應屈服應變約 0.67%；日常步行骨應變多在 500–2000 με，即 0.05–0.2%，遠低於屈服。

- **Concrete numbers**: Cortical bone E is about 18 GPa and tensile yield is of the order of about 120 MPa, corresponding to a yield strain of about 0.67%; bone strain during everyday walking is mostly 500–2000 με, i.e. 0.05–0.2%, far below yield.

### 模型 2：多孔結構的冪律縮放 — Gibson 1985

Mental model 2: Power-law scaling of porous structures — Gibson 1985.

- **機制 Mechanism**：Gibson 1985 與 Gibson 及 Ashby 的多孔固體理論指出，開孔泡沫的表觀模量隨相對密度的平方縮放，因為小梁主要以彎曲而非軸向壓縮變形。密度減半，剛度約變成四分之一。

- **Mechanism**: Gibson 1985 and the cellular-solids theory of Gibson and Ashby show that the apparent modulus of an open-cell foam scales with the square of relative density, because trabeculae deform mainly by bending rather than axial compression. Halving the density reduces stiffness to about one quarter.
- **BME 應用**：解釋骨質疏鬆時密度小幅下降卻令剛度與強度大幅跌落，也指導 3D 打印骨支架以孔隙率調節剛度。

- **BME application**: This explains why a small fall in density in osteoporosis causes a large drop in stiffness and strength, and also guides 3D-printed bone scaffolds in tuning stiffness through porosity.
- **具體數字**：相對密度由 0.2 升至 0.4，E 變為 4 倍；支架題中目標 E = 500 MPa 對應表觀密度約 0.73 g/cm³、孔隙率約 61.6%。

- **Concrete numbers**: When relative density rises from 0.2 to 0.4, E becomes 4 times as large; in the scaffold question, the target E = 500 MPa corresponds to an apparent density of about 0.73 g/cm³ and a porosity of about 61.6%.

### 模型 3：彈簧—阻尼器拼出時間依賴 — Maxwell 1867

Mental model 3: Springs and dashpots building time dependence — Maxwell 1867.

- **機制 Mechanism**：Maxwell 1867 的串聯模型能鬆弛應力，Kelvin 與 Voigt 的並聯模型能描述有界蠕變。串聯代表同一應力、應變相加；並聯代表同一應變、應力相加。先想拓撲，再寫方程，幾乎不會背反。

- **Mechanism**: The series model of Maxwell 1867 can relax stress, while the parallel model of Kelvin and Voigt can describe bounded creep. Series means the same stress with strains adding; parallel means the same strain with stresses adding. Think about the topology first, then write the equations, and you will almost never reverse them.
- **BME 應用**：肌腱、韌帶、軟骨、皮膚與血管壁都呈蠕變與鬆弛，影響矯形牽引、縫合張力與組織工程支架的長期變形。

- **BME application**: Tendon, ligament, cartilage, skin, and blood-vessel walls all show creep and relaxation, affecting orthopaedic traction, suture tension, and the long-term deformation of tissue-engineering scaffolds.
- **具體數字**：E = 2 GPa、η = 10 GPa·s 時 τ = 5 s；經過一個 τ，Kelvin-Voigt 蠕變達平衡值的 63.2%，Maxwell 鬆弛則跌至初值的 36.8%。

- **Concrete numbers**: When E = 2 GPa and η = 10 GPa·s, τ = 5 s; after one τ, Kelvin-Voigt creep reaches 63.2% of its equilibrium value, while Maxwell relaxation falls to 36.8% of its initial value.

### 模型 4：軟組織的非線性來自結構招募 — Fung 1972

Mental model 4: Soft-tissue nonlinearity from structural recruitment — Fung 1972.

- **機制 Mechanism**：Fung 1972 起發展的準線性黏彈性 QLV 把瞬時彈性反應與時間鬆弛分離。肌腱 toe region 則源於膠原捲曲逐步拉直與纖維逐漸被招募，剛度隨應變上升，呈 J 形曲線。

- **Mechanism**: The quasi-linear viscoelasticity (QLV) developed by Fung 1972 onwards separates the instantaneous elastic response from time-dependent relaxation. The tendon toe region, meanwhile, arises from collagen crimp gradually straightening and fibres gradually being recruited, so stiffness rises with strain in a J-shaped curve.
- **BME 應用**：韌帶重建移植物、血管移植物與皮膚替代物都不能用單一 E 描述，必須報告應變範圍與加載速率。

- **BME application**: Ligament-reconstruction grafts, vascular grafts, and skin substitutes cannot be described by a single E; the strain range and loading rate must be reported.
- **具體數字**：肌腱 toe region 約在 0–2% 應變、模量約 5–10 MPa 量級；進入線性區後模量可達約 500–1500 MPa，相差約百倍。

- **Concrete numbers**: The tendon toe region is at about 0–2% strain with a modulus of the order of about 5–10 MPa; after entering the linear region the modulus can reach about 500–1500 MPa, a difference of about a hundredfold.

### 模型 5：骨是會讀應變的活材料 — Wolff 1892 與 Frost 1987

Mental model 5: Bone as a living material that reads strain — Wolff 1892 and Frost 1987.

- **機制 Mechanism**：Wolff 1892 提出骨結構適應力學環境；Frost 1987 的 mechanostat 把應變大小映射為吸收、維持或形成。骨細胞網絡感知流體剪切與基質應變，再調節破骨與成骨細胞。

- **Mechanism**: Wolff 1892 proposed that bone structure adapts to its mechanical environment; the mechanostat of Frost 1987 maps strain magnitude to resorption, maintenance, or formation. The osteocyte network senses fluid shear and matrix strain, then regulates osteoclasts and osteoblasts.
- **BME 應用**：解釋太空飛行與臥床的骨流失、運動的成骨效應，以及髖假體應力遮蔽造成的假體周圍骨吸收。

- **BME application**: This explains bone loss in spaceflight and bed rest, the osteogenic effect of exercise, and periprosthetic bone resorption caused by stress shielding from a hip prosthesis.
- **具體數字**：教學簡化常以約 800 με 以下偏吸收、800–1500 με 維持、1500 με 以上偏形成；文獻閾值因部位與量測方法而異，不可當作普適常數。

- **Concrete numbers**: Teaching simplifications often take below about 800 με as favouring resorption, 800–1500 με as maintenance, and above 1500 με as favouring formation; literature thresholds vary with site and measurement method and must not be treated as universal constants.

```mermaid
flowchart TD
  A[External load 外力] --> B[Stress 應力]
  B --> C[Strain 應變]
  C --> D{Strain level 應變水平}
  D -->|Too low 太低| E[Resorption 骨吸收]
  D -->|Physiological 生理區| F[Maintenance 維持]
  D -->|High but safe 偏高| G[Formation 骨形成]
  D -->|Excessive 過高| H[Damage 損傷]
  E --> I[Lower density 密度下降]
  G --> J[Higher density 密度上升]
  I --> C
  J --> C
```

## 3 個根本分歧

3 fundamental disagreements.

### 分歧 1：骨重塑的控制變量是應變、應變能，還是流體剪切？

Fundamental disagreement 1: Is the control variable in bone remodelling strain, strain energy, or fluid shear?

- **甲方**：Frost 1987 一系以峰值應變閾值為核心，簡單、可量測、能預測應力遮蔽的方向。

- **Side A**: The Frost 1987 school centres on peak-strain thresholds: simple, measurable, and able to predict the direction of stress shielding.
- **乙方**：細胞層面研究強調骨小管內流體剪切、應變速率與加載頻率；同樣峰值應變，靜態負荷幾乎不促成骨，動態負荷才有效。

- **Side B**: Cell-level research emphasises fluid shear inside canaliculi, strain rate, and loading frequency; at the same peak strain, static loading hardly promotes bone formation, whereas dynamic loading is effective.
- **含義 Implication**：設計復康負荷或植入物時，只報「應變 1000 με」並不足夠，還要交代頻率、循環次數與休息間隔。

- **Implication**: When designing rehabilitation loading or an implant, reporting only “strain 1000 με” is not enough; frequency, number of cycles, and rest intervals must also be stated.

### 分歧 2：von Mises 準則能否用於皮質骨？

Fundamental disagreement 2: Can the von Mises criterion be used for cortical bone?

- **甲方**：von Mises 1913 的畸變能準則對延性金屬極成功，計算方便，骨在某些加載下亦有屈服後變形，故有限元分析常用它作等效應力指標。

- **Side A**: The distortion-energy criterion of von Mises 1913 is extremely successful for ductile metals and convenient to calculate, and bone also shows post-yield deformation under some loading, so finite-element analysis often uses it as an equivalent-stress index.
- **乙方**：皮質骨是各向異性、拉壓不對稱且偏脆的材料，拉伸強度低於壓縮強度；單一 von Mises 值會掩蓋方向與拉壓差異，Tsai-Wu 或最大主應變等準則可能更合適。

- **Side B**: Cortical bone is anisotropic, asymmetric in tension and compression, and relatively brittle, with tensile strength lower than compressive strength; a single von Mises value hides direction and tension–compression differences, and criteria such as Tsai-Wu or maximum principal strain may be more suitable.
- **含義 Implication**：考試選「延性材料」是對的；做研究設計時則必須說明準則的適用邊界，不能把金屬準則無條件搬到骨。

- **Implication**: Choosing “ductile materials” in the exam is correct; in research design, however, the applicable limits of the criterion must be stated, and a metal criterion cannot be transferred unconditionally to bone.

### 分歧 3：骨支架應追求剛度匹配，還是生物學優先？

Fundamental disagreement 3: Should a bone scaffold pursue stiffness matching, or put biology first?

- **甲方**：剛度匹配派認為支架 E 應接近鬆質骨約 500 MPa，避免應力遮蔽與界面微動，力學環境對了骨才長得好。

- **Side A**: The stiffness-matching school holds that scaffold E should approach trabecular bone at about 500 MPa, avoiding stress shielding and interfacial micromotion; only with the right mechanical environment will bone grow well.
- **乙方**：生物學派指出孔徑、連通性、滲透率與降解速率同樣決定血管長入與細胞遷移；一塊剛度完美但孔隙不連通的支架，臨床上仍會失敗。

- **Side B**: The biology school points out that pore size, connectivity, permeability, and degradation rate equally determine vascular ingrowth and cell migration; a scaffold with perfect stiffness but unconnected pores will still fail clinically.
- **含義 Implication**：PQ2 的正確答案不是單一密度數字，而是密度、孔隙率、強度、疲勞、滲透與降解的多目標折衷。

- **Implication**: The correct answer to PQ2 is not a single density number, but a multi-objective compromise among density, porosity, strength, fatigue, permeability, and degradation.

```mermaid
graph LR
  A[Scaffold design 支架設計] --> B[Stiffness 剛度]
  A --> C[Strength 強度]
  A --> D[Porosity 孔隙率]
  A --> E[Permeability 滲透率]
  A --> F[Degradation 降解]
  B --> G[Load sharing 負荷分擔]
  D --> H[Cell migration 細胞遷移]
  E --> I[Nutrient transport 營養輸送]
  F --> J[New bone growth 新骨生長]
  G --> K[Clinical success 臨床成功]
  H --> K
  I --> K
  J --> K
```

## 10 個深度問題

1. 為什麼 E 高不代表強度高？請用皮質骨與肌腱的數字說明剛度、強度、韌性三者的分別。

1. Why does a high E not mean high strength? Use numbers for cortical bone and tendon to explain the differences among stiffness, strength, and toughness.
2. 鬆質骨密度只跌 20%，剛度卻跌約 36%，為什麼？這對骨質疏鬆篩查有何含義？

2. Trabecular bone density falls by only 20%, yet stiffness falls by about 36%. Why? What does this imply for osteoporosis screening?
3. Maxwell 與 Kelvin-Voigt 各自「做不到」什麼？為何真實組織通常需要 Standard Linear Solid 或更複雜模型？

3. What can Maxwell and Kelvin-Voigt each “not do”? Why do real tissues usually need a Standard Linear Solid or a more complex model?
4. 同一塊肌腱在 toe region 與線性區的模量相差百倍，報告「肌腱 E」時必須附上甚麼條件才有意義？

4. The modulus of the same tendon differs a hundredfold between the toe region and the linear region. What conditions must accompany a reported “tendon E” for it to be meaningful?
5. QLV 的可分離假設 σ(t) = G(t)σ^e(ε) 在甚麼情況下會失效？如何用實驗檢驗？

5. Under what circumstances does the QLV separability assumption σ(t) = G(t)σ^e(ε) fail? How can it be tested experimentally?
6. 為何裂紋長度以平方根進入斷裂公式？裂紋由 3 mm 增至 12 mm，斷裂應力變成多少？

6. Why does crack length enter the fracture formula as a square root? If a crack grows from 3 mm to 12 mm, what does the fracture stress become?
7. 髖假體用更硬的鈷鉻合金而非鈦合金，力學與生物學後果各是甚麼？

7. If a hip prosthesis uses stiffer cobalt-chromium alloy rather than titanium alloy, what are the mechanical and biological consequences respectively?
8. 安全係數 0.82 代表甚麼？臨床上你會如何向醫生報告，而非只報一個數字？

8. What does a safety factor of 0.82 mean? Clinically, how would you report it to a doctor rather than giving only a number?
9. 支架孔隙率由 62% 提高到 80%，剛度、滲透率與強度分別如何變？何時值得這樣做？

9. If scaffold porosity rises from 62% to 80%, how do stiffness, permeability, and strength each change? When is this worthwhile?
10. 步行時骨應變只有約 1000 με，為何 Frost 閾值與日常活動不矛盾？靜態站立與跳躍的差別在哪？

10. Bone strain during walking is only about 1000 με, so why do the Frost thresholds not contradict everyday activity? What is the difference between static standing and jumping?

## 核心方程 Core Equations

應力與應變的基本定義，F 為軸向力，A 為截面積，ΔL 為伸長，L₀ 為原長：

The basic definitions of stress and strain, where F is axial force, A is cross-sectional area, ΔL is elongation, and L₀ is original length:

$$
\sigma = \frac{F}{A}, \qquad \varepsilon = \frac{\Delta L}{L_0}, \qquad \sigma = E\varepsilon
$$

**數值例**：d = 6 mm 時 A = π(3 mm)² = 28.27 mm²；F = 8482 N，σ = 8482 / 28.27 = 300 N/mm² = 300 MPa。記住 1 N/mm² = 1 MPa，這是本週最省時的單位換算。

**Numerical example**: When d = 6 mm, A = π(3 mm)² = 28.27 mm²; with F = 8482 N, σ = 8482 / 28.27 = 300 N/mm² = 300 MPa. Remember that 1 N/mm² = 1 MPa; this is the most time-saving unit conversion this week.

Kelvin-Voigt 蠕變方程，σ₀ 為階躍應力，τ = η/E 為遲滯時間：

The Kelvin-Voigt creep equation, where σ₀ is the step stress and τ = η/E is the retardation time:

$$
\varepsilon(t) = \frac{\sigma_0}{E}\left(1 - e^{-t/\tau}\right), \qquad \tau = \frac{\eta}{E}
$$

**數值例**：σ₀ = 20 MPa、E = 2 GPa、η = 10 GPa·s，τ = 5 s，平衡應變為 1%；t = 5 s 時 ε = 0.632%。

**Numerical example**: With σ₀ = 20 MPa, E = 2 GPa, and η = 10 GPa·s, τ = 5 s and the equilibrium strain is 1%; at t = 5 s, ε = 0.632%.

Gibson-Ashby 多孔縮放，ρ 為表觀密度，ρ_s 為固體密度，C 為結構常數：

Gibson-Ashby cellular scaling, where ρ is apparent density, ρ_s is solid density, and C is a structural constant:

$$
\frac{E}{E_s} = C\left(\frac{\rho}{\rho_s}\right)^2
$$

**數值例**：本卷支架式 E = 3390(ρ/1.9)² MPa；ρ = 0.73 g/cm³ 時 E ≈ 500 MPa，正是 PQ2 的目標。

**Numerical example**: The scaffold relation in this paper is E = 3390(ρ/1.9)² MPa; when ρ = 0.73 g/cm³, E ≈ 500 MPa, which is exactly the target in PQ2.

斷裂力學的應力強度因子，Y 為幾何因子，a 為裂紋長度：

The stress-intensity factor in fracture mechanics, where Y is a geometry factor and a is crack length:

$$
K = Y\sigma\sqrt{\pi a}, \qquad \sigma_f = \frac{K_{IC}}{Y\sqrt{\pi a}}
$$

**數值例**：K_IC = 4 MPa√m、a = 3 mm、Y = 1，σ_f ≈ 41.2 MPa；若工作應力 50 MPa，安全係數只有 0.82。

**Numerical example**: With K_IC = 4 MPa√m, a = 3 mm, and Y = 1, σ_f ≈ 41.2 MPa; if the working stress is 50 MPa, the safety factor is only 0.82.

```mermaid
sequenceDiagram
  participant L as Load 負荷
  participant B as Bone 骨
  participant C as Cells 細胞
  participant R as Remodelling 重塑
  L->>B: Apply force 施力
  B->>B: Stress and strain 應力應變
  B->>C: Fluid shear 流體剪切
  C->>R: Signals 訊號
  R->>B: Formation or resorption 形成或吸收
  B-->>L: New stiffness 新剛度
```

## Part I: Multiple Choice Questions (10 × 3 pts = 30 pts)

**Q1.** 骨試樣直徑 d = 6 mm，拉伸力 F = 8482 N，拉伸應力 σ 是多少？

**Q1.** A bone specimen has diameter d = 6 mm and tensile force F = 8482 N. What is the tensile stress σ?
- (A) 50 MPa
- (B) 150 MPa
- (C) 200 MPa
- (D) 300 MPa
- (E) 450 MPa

**Q2.** 皮質骨楊氏模量與鬆質骨表觀模量的關係最接近哪一項？

**Q2.** Which option is closest to the relationship between the Young's modulus of cortical bone and the apparent modulus of trabecular bone?
- (A) 兩者相近

- (A) The two are similar
- (B) 皮質骨約 10 倍

- (B) Cortical bone is about 10 times as large
- (C) 皮質骨約 20 倍

- (C) Cortical bone is about 20 times as large
- (D) 皮質骨約 100 倍

- (D) Cortical bone is about 100 times as large
- (E) 鬆質骨較高

- (E) Trabecular bone is higher

**Q3.** Kelvin-Voigt 模型在恆定應力 σ₀ 下，應變會如何？

**Q3.** In the Kelvin-Voigt model under constant stress σ₀, how does strain behave?
- (A) 無界線性增加

- (A) It increases linearly without bound
- (B) 漸近 σ₀/E

- (B) It asymptotically approaches σ₀/E
- (C) 瞬間跳到 σ₀/E

- (C) It jumps instantaneously to σ₀/E
- (D) 指數下降

- (D) It decreases exponentially
- (E) 保持不變

- (E) It remains unchanged

**Q4.** 哪個模型預測恆定應變下的應力鬆弛？

**Q4.** Which model predicts stress relaxation under constant strain?
- (A) 只有 Kelvin-Voigt

- (A) Only Kelvin-Voigt
- (B) 只有 Maxwell

- (B) Only Maxwell
- (C) 兩者皆可

- (C) Both can
- (D) 兩者皆不可

- (D) Neither can
- (E) 只有 Standard Linear Solid

- (E) Only the Standard Linear Solid

**Q5.** Fung 準線性黏彈性 QLV 中，t 時刻應力的核心形式是？

**Q5.** In Fung's quasi-linear viscoelasticity (QLV), what is the core form of stress at time t?
- (A) σ = Eε
- (B) σ(t) = G(t)σ^e(ε)，彈性與鬆弛可分離

- (B) σ(t) = G(t)σ^e(ε), with elasticity and relaxation separable
- (C) σ(t) = σ₀e^(−t/τ)
- (D) σ(t) = σ₀t/η
- (E) 一般卷積積分形式

- (E) The general convolution-integral form

**Q6.** von Mises 應力準則最適合預測哪類材料屈服？

**Q6.** For which type of material is the von Mises stress criterion most suitable for predicting yielding?
- (A) 脆性陶瓷

- (A) Brittle ceramics
- (B) 延性材料如金屬

- (B) Ductile materials such as metals
- (C) 只有黏彈性材料

- (C) Only viscoelastic materials
- (D) 只有複合材料

- (D) Only composite materials
- (E) 所有材料同等適用

- (E) It applies equally to all materials

**Q7.** 皮質骨泊松比約為多少？

**Q7.** Approximately what is Poisson's ratio of cortical bone?
- (A) 0.05
- (B) 0.15
- (C) 0.30
- (D) 0.60
- (E) 0.90

**Q8.** Gibson-Ashby 模型 E ∝ ρ²，表觀密度由 0.2 增至 0.4 g/cm³，表觀模量變為？

**Q8.** In the Gibson-Ashby model E ∝ ρ², if apparent density increases from 0.2 to 0.4 g/cm³, by what factor does the apparent modulus change?
- (A) 2 倍

- (A) 2 times
- (B) 3 倍

- (B) 3 times
- (C) 4 倍

- (C) 4 times
- (D) √2 倍

- (D) √2 times
- (E) 8 倍

- (E) 8 times

**Q9.** 股骨髖假體的「應力遮蔽」指甚麼？

**Q9.** What does “stress shielding” of a femoral hip prosthesis mean?
- (A) 骨吸收過多應力

- (A) Bone absorbs too much stress
- (B) 植入物承擔本應由骨承擔的負荷，令骨吸收

- (B) The implant carries load that bone should carry, causing bone resorption
- (C) 骨折處應力集中

- (C) Stress concentration at a fracture site
- (D) 彈性失配令假體疲勞

- (D) Elastic mismatch causes prosthesis fatigue
- (E) 骨水泥界面剪應力

- (E) Shear stress at the bone-cement interface

**Q10.** Maxwell 模型鬆弛時間 τ = η/E 的單位是？

**Q10.** What are the units of the Maxwell-model relaxation time τ = η/E?
- (A) Pa·s
- (B) Pa/s
- (C) s
- (D) 1/s
- (E) 無單位

- (E) Dimensionless

## Part II: Short Answer Questions (5 × 6 pts = 30 pts)

**SQ1.** 皮質骨試樣 L₀ = 40 mm、直徑 10 mm，負荷 F = 18850 N。

**SQ1.** A cortical-bone specimen has L₀ = 40 mm, diameter 10 mm, and load F = 18850 N.
(a) 工程應力 σ；(b) E = 18 GPa 時工程應變 ε；(c) σ_yield = 120 MPa，是否已屈服？

(a) The engineering stress σ; (b) the engineering strain ε when E = 18 GPa; (c) with σ_yield = 120 MPa, has it yielded?

**SQ2.** 比較 Maxwell 與 Kelvin-Voigt：(a) 微分方程；(b) 階躍應力下的瞬時應變；(c) 各自較適合描述體內哪種行為。

**SQ2.** Compare Maxwell and Kelvin-Voigt: (a) differential equations; (b) instantaneous strain under a step stress; (c) which in-vivo behaviour each is better suited to describe.

**SQ3.** 定義肌腱／韌帶的 toe region，說明微結構機制、近似應變範圍與該區模量。

**SQ3.** Define the toe region of tendon/ligament, and explain its microstructural mechanism, approximate strain range, and modulus in that region.

**SQ4.** 股骨頸裂紋 a = 3 mm，K = Yσ√(πa)，Y = 1.0，K_IC = 4 MPa√m。求斷裂應力；若體重造成 σ = 50 MPa，安全係數多少？

**SQ4.** A femoral-neck crack has a = 3 mm, K = Yσ√(πa), Y = 1.0, and K_IC = 4 MPa√m. Find the fracture stress; if body weight produces σ = 50 MPa, what is the safety factor?

**SQ5.** 解釋 Frost mechanostat 骨重塑理論，包括應變閾值區與形成、吸收、靜止反應。

**SQ5.** Explain Frost's mechanostat theory of bone remodelling, including the strain-threshold zones and the formation, resorption, and quiescent responses.

## Part III: Problem-Solving Questions (2 × 20 pts = 40 pts)

**PQ1. [20 pts] Viscoelastic Model Fitting 黏彈性模型擬合**

**PQ1. [20 pts] Viscoelastic Model Fitting**

Kelvin-Voigt 元件 E = 2 GPa、η = 10 GPa·s，t = 0 施加階躍應力 σ₀ = 20 MPa。

A Kelvin-Voigt element has E = 2 GPa and η = 10 GPa·s, and a step stress σ₀ = 20 MPa is applied at t = 0.
(a) 鬆弛／遲滯時間 τ；(b) ε(t) 方程及 t = 1、5、10 s 的 ε；(c) t = 0 與 10 s 的應變率；

(a) The relaxation/retardation time τ; (b) the equation for ε(t) and ε at t = 1, 5, and 10 s; (c) the strain rates at t = 0 and 10 s;
(d) 標距 L₀ = 25 mm，t = 10 s 的 ΔL；(e) 應變達平衡值 63.2% 的時間；(f) 此材料較像骨、肌腱還是軟骨？以 E 大小論證。

(d) with gauge length L₀ = 25 mm, ΔL at t = 10 s; (e) the time for strain to reach 63.2% of its equilibrium value; (f) is this material more like bone, tendon, or cartilage? Argue from the magnitude of E.

**PQ2. [20 pts] Trabecular Bone Scaffold Design 鬆質骨支架設計**

**PQ2. [20 pts] Trabecular Bone Scaffold Design**

設計 3D 打印支架填補脛骨缺損，尺寸 10 × 10 × 15 mm。

Design a 3D-printed scaffold to fill a tibial defect, with dimensions 10 × 10 × 15 mm.
(a) 用 E = 3390(ρ/1.9)² MPa，求匹配鬆質骨 E_target = 500 MPa 的表觀密度；

(a) Using E = 3390(ρ/1.9)² MPa, find the apparent density that matches trabecular bone at E_target = 500 MPa;
(b) 孔隙率 P = 1 − ρ/ρ_solid，ρ_solid = 1.9 g/cm³；

(b) the porosity P = 1 − ρ/ρ_solid, with ρ_solid = 1.9 g/cm³;
(c) 支架剛度 k = EA/L，L = 15 mm、A = 100 mm²；

(c) the scaffold stiffness k = EA/L, with L = 15 mm and A = 100 mm²;
(d) 早期活動負荷 F = 500 N，求 σ 與 ε，是否在彈性限內；

(d) for an early-activity load F = 500 N, find σ and ε and state whether it is within the elastic limit;
(e) 除剛度外，舉兩項關鍵力學性質並說明臨床重要性。

(e) apart from stiffness, give two key mechanical properties and explain their clinical importance.

```mermaid
stateDiagram-v2
  [*] --> Unloaded 未負荷
  Unloaded --> Elastic 彈性變形: small load 小負荷
  Elastic --> Toe 拉直捲曲: tendon stretch 肌腱拉伸
  Toe --> Linear 線性區: fibres recruited 纖維招募
  Linear --> Yield 屈服: high stress 高應力
  Yield --> Failure 失效: overload 過載
  Elastic --> Unloaded: unload 卸載
  Failure --> [*]
```

## Deep Dive 1：骨的應力、應變與數量級直覺

皮質骨 E 約 18 GPa，鬆質骨表觀 E 約 0.1–2 GPa，兩者相差約一個數量級以上，本卷以約 20 倍為典型答案。注意「表觀」二字：鬆質骨小梁本身的組織模量並不低，低的是含孔隙整體結構的等效模量。這正是 Gibson 1985 多孔模型的用武之地——結構決定等效性質。

Cortical bone E is about 18 GPa and trabecular-bone apparent E is about 0.1–2 GPa, a difference of more than an order of magnitude; this paper takes about 20 times as the typical answer. Note the word “apparent”: the tissue modulus of trabecular bone itself is not low; what is low is the equivalent modulus of the whole porous structure. This is exactly where the Gibson 1985 cellular model is useful — structure determines equivalent properties.

**Worked example 例題**：SQ1 中 A = π(5 mm)² = 78.54 mm²，σ = 18850 / 78.54 = 240 MPa，ε = 240 / 18000 = 1.33%。屈服應力只有 120 MPa，故線性外推的 1.33% 其實不會以彈性形式出現，骨早已屈服甚至斷裂。考試陷阱正在於此：算得出數字不等於物理上成立，必須回頭檢查屈服。

**Worked example**: In SQ1, A = π(5 mm)² = 78.54 mm², σ = 18850 / 78.54 = 240 MPa, and ε = 240 / 18000 = 1.33%. The yield stress is only 120 MPa, so the linearly extrapolated 1.33% would not actually occur elastically; the bone would already have yielded or even fractured. This is the exam trap: being able to calculate a number does not mean it is physically valid, and yielding must be checked afterwards.

**Real case 真實案例**：老年人跌倒時股骨頸承受彎曲加扭轉，局部拉應力遠高於平均壓應力；只用 F/A 估算會嚴重低估風險。這也是為何髖部骨折多發生在股骨頸而非骨幹。

**Real case**: When an older person falls, the femoral neck experiences bending plus torsion, and local tensile stress is far higher than the mean compressive stress; estimating with F/A alone would seriously underestimate risk. This is also why hip fractures mostly occur at the femoral neck rather than the shaft.

## Deep Dive 2：Maxwell、Kelvin-Voigt 與 Standard Linear Solid

Maxwell 串聯：σ + τσ̇ = ηε̇。階躍應力下有瞬時彈性應變 σ₀/E，之後以 σ₀/η 線性蠕變，無界；恆定應變下應力指數鬆弛。Kelvin-Voigt 並聯：σ = Eε + ηε̇。階躍應力下應變由零漸近 σ₀/E，有界蠕變；但它不能描述真正的應力鬆弛，因為恆定應變下 ε̇ = 0，σ = Eε 恆定。

Maxwell in series: σ + τσ̇ = ηε̇. Under a step stress there is an instantaneous elastic strain σ₀/E, followed by unbounded linear creep at σ₀/η; under constant strain, stress relaxes exponentially. Kelvin-Voigt in parallel: σ = Eε + ηε̇. Under a step stress, strain rises from zero asymptotically to σ₀/E, giving bounded creep; but it cannot describe true stress relaxation, because under constant strain ε̇ = 0 and σ = Eε is constant.

真實組織兩者兼有：既有瞬時反應，又有有界蠕變與鬆弛，故 Standard Linear Solid 把一個 Maxwell 支路與彈簧並聯，三參數即可同時捕捉三種現象。Fung 1972 的 QLV 更進一步，容許大應變非線性彈性與時間鬆弛分離，適合血管、皮膚等軟組織。

Real tissues have both: an instantaneous response as well as bounded creep and relaxation, so the Standard Linear Solid places a Maxwell branch in parallel with a spring, and three parameters can capture all three phenomena at once. The QLV of Fung 1972 goes further, allowing large-strain nonlinear elasticity to be separated from time-dependent relaxation, suitable for soft tissues such as blood vessels and skin.

**Worked example 例題**：PQ1 中 τ = 5 s，ε(1) = 0.18%、ε(5) = 0.63%、ε(10) = 0.86%，應變率由 0.002 /s 跌至 0.00027 /s。E = 2 GPa 遠高於軟骨約 0.5–1 MPa 的平衡模量，接近鬆質骨上限或肌腱線性區量級，絕非軟骨；原答案稱「接近骨」應修正為「接近鬆質骨／肌腱量級，遠低於皮質骨 18 GPa」。

**Worked example**: In PQ1, τ = 5 s, ε(1) = 0.18%, ε(5) = 0.63%, and ε(10) = 0.86%, while the strain rate falls from 0.002 /s to 0.00027 /s. E = 2 GPa is far above the equilibrium modulus of cartilage at about 0.5–1 MPa and close to the upper end for trabecular bone or the order of the tendon linear region, and is definitely not cartilage; the original answer's “close to bone” should be corrected to “close to the trabecular-bone/tendon order, far below cortical bone at 18 GPa.”

## Deep Dive 3：肌腱 toe region 與膠原招募

肌腱應力—應變呈 J 形：toe region 約 0–2% 應變，膠原捲曲逐步拉直，模量僅約 5–10 MPa；線性區纖維全被招募，模量升至約 500–1500 MPa；再往上是屈服與漸進撕裂，失效应變約 8–12%。低剛度 toe 區的功能是容許關節小幅活動而不產生過大張力，線性區則有效傳力。

The tendon stress–strain curve is J-shaped: in the toe region at about 0–2% strain, collagen crimp gradually straightens and the modulus is only about 5–10 MPa; in the linear region the fibres are fully recruited and the modulus rises to about 500–1500 MPa; above that come yielding and progressive tearing, with failure strain of about 8–12%. The function of the low-stiffness toe region is to allow small joint movements without generating excessive tension, while the linear region transmits force effectively.

**Real case 真實案例**：前十字韌帶重建若移植物預張力過大，會消除 toe region 的緩衝，令膝關節過緊、軟骨接觸壓上升；預張力不足則關節鬆弛。手術張力調節本質上是在 J 形曲線上選工作點。

**Real case**: In anterior cruciate ligament reconstruction, excessive graft pretension eliminates the buffering of the toe region, making the knee too tight and raising cartilage contact pressure; insufficient pretension leaves the joint lax. Adjusting surgical tension is essentially choosing an operating point on the J-shaped curve.

```mermaid
classDiagram
  class ViscoelasticModel {
    +modulus E
    +viscosity eta
    +timeConstant tau
    +creep()
    +relaxation()
  }
  class Maxwell {
    +series spring dashpot
    +stress relaxation
  }
  class KelvinVoigt {
    +parallel spring dashpot
    +bounded creep
  }
  class StandardLinearSolid {
    +three parameters
    +creep and relaxation
  }
  ViscoelasticModel <|-- Maxwell
  ViscoelasticModel <|-- KelvinVoigt
  ViscoelasticModel <|-- StandardLinearSolid
```

## Deep Dive 4：斷裂力學與安全係數的臨床語言

Griffith 1921 的能量觀點與 Irwin 1957 的應力強度因子指出，裂紋尖端應力集中令整體斷裂應力遠低於材料理論強度。K_IC = 4 MPa√m 的皮質骨，3 mm 裂紋已令 σ_f 跌至約 41 MPa。安全係數 41.2 / 50 = 0.82，小於 1，代表預測在日常負荷下即斷裂，屬高風險，臨床上應考慮保護性負重、影像追蹤或預防性固定，而非只寫「不安全」三字。

The energy viewpoint of Griffith 1921 and the stress-intensity factor of Irwin 1957 show that stress concentration at a crack tip makes the overall fracture stress far lower than the theoretical strength of the material. For cortical bone with K_IC = 4 MPa√m, a 3 mm crack already reduces σ_f to about 41 MPa. The safety factor 41.2 / 50 = 0.82, below 1, means fracture is predicted under everyday loading and the risk is high; clinically, protected weight-bearing, imaging follow-up, or prophylactic fixation should be considered, rather than merely writing the words “unsafe.”

**Worked example 例題**：裂紋增至 12 mm，σ_f = 4 / √(π × 0.012) ≈ 20.6 MPa，恰為原來一半，因為 σ_f ∝ 1/√a。裂紋長度四倍、強度減半，這條平方根律是深度問題 6 的答案核心。

**Worked example**: If the crack grows to 12 mm, σ_f = 4 / √(π × 0.012) ≈ 20.6 MPa, exactly half the original, because σ_f ∝ 1/√a. A fourfold crack length halves the strength; this square-root law is the core of the answer to Deep Question 6.

## Deep Dive 5：應力遮蔽、Wolff 定律與支架設計

Huiskes 1987 等人的有限元研究量化了髖假體應力遮蔽：鈦合金 E 約 110 GPa、鈷鉻合金約 210 GPa，均遠高於皮質骨約 18 GPa，假體分擔負荷令近端股骨應變跌入吸收區，出現假體周圍骨流失。對策包括低模量鈦合金、多孔表面促骨長入、以及更貼近生理的負荷傳遞設計。

Finite-element studies by Huiskes 1987 and others quantified stress shielding by hip prostheses: titanium alloy E is about 110 GPa and cobalt-chromium alloy about 210 GPa, both far above cortical bone at about 18 GPa, so the prosthesis shares the load and proximal femoral strain falls into the resorption zone, producing periprosthetic bone loss. Countermeasures include low-modulus titanium alloys, porous surfaces to promote bone ingrowth, and load-transfer designs closer to physiology.

支架設計是同一原理的反面：PQ2 目標 E = 500 MPa 對應 ρ ≈ 0.73 g/cm³、孔隙率約 61.6%、k ≈ 3333 N/mm；F = 500 N 時 σ = 5 MPa、ε = 1%，在鬆質骨彈性範圍附近但已不算寬裕。除剛度外，抗壓強度決定會否塌陷，疲勞抗力決定步行循環下能否存活，滲透率決定細胞與血管能否長入，降解速率須與新骨形成匹配。

Scaffold design is the reverse side of the same principle: the PQ2 target E = 500 MPa corresponds to ρ ≈ 0.73 g/cm³, porosity of about 61.6%, and k ≈ 3333 N/mm; at F = 500 N, σ = 5 MPa and ε = 1%, near the elastic range of trabecular bone but no longer generous. Apart from stiffness, compressive strength determines whether it collapses, fatigue resistance determines whether it survives walking cycles, permeability determines whether cells and blood vessels can grow in, and degradation rate must match new-bone formation.

**Real case 真實案例**：脛骨平台缺損支架若孔隙率太低，剛度達標但中央缺血壞死；孔隙率太高則早期塌陷。61.6% 是力學與生物學之間的折衷點，而非唯一正確數字。

**Real case**: If porosity in a tibial-plateau defect scaffold is too low, stiffness meets the target but the centre becomes ischaemic and necrotic; if porosity is too high, it collapses early. 61.6% is a compromise point between mechanics and biology, not the only correct number.

## 詳解 1：剛度、強度、韌性不可混談

E 是斜率，強度是峰值應力，韌性是曲線下面積。皮質骨 E 約 18 GPa、拉伸強度約 120–150 MPa；肌腱線性區 E 約 1 GPa、強度約 50–100 MPa。骨剛而脆，肌腱較柔但失效应變大。選材料時三者要分開報告。

E is slope, strength is peak stress, and toughness is the area under the curve. Cortical bone E is about 18 GPa with tensile strength about 120–150 MPa; tendon linear-region E is about 1 GPa with strength about 50–100 MPa. Bone is stiff but brittle, while tendon is more compliant but has a large failure strain. The three must be reported separately when selecting a material.

## 詳解 2：密度跌 20%，剛度跌 36%

E ∝ ρ²，0.8² = 0.64，故剛度跌 36%。含義是骨密度量測的小誤差會放大為力學風險的大誤差，篩查閾值附近的病人需要結合跌倒風險與微結構資訊，不能只看單一 T 值。

E ∝ ρ², and 0.8² = 0.64, so stiffness falls by 36%. The implication is that a small error in bone-density measurement is amplified into a large error in mechanical risk, and patients near a screening threshold need fall risk and microstructural information as well, not a single T-score alone.

## 詳解 3：兩模型各自的盲點

Maxwell 蠕變無界，像流體；Kelvin-Voigt 無瞬時應變且不鬆弛。真實組織有瞬時反應、有界蠕變與鬆弛，故需 Standard Linear Solid 或 QLV。判斷模型先看拓撲：串聯鬆弛、並聯蠕變。

Maxwell creep is unbounded, like a fluid; Kelvin-Voigt has no instantaneous strain and does not relax. Real tissues show an instantaneous response, bounded creep, and relaxation, so a Standard Linear Solid or QLV is needed. Judge a model first by topology: series relaxes, parallel creeps.

## 詳解 4：報告肌腱模量必須附條件

必須附應變範圍、加載速率、預處理循環與量測方向。toe 區約 5–10 MPa、線性區約 500–1500 MPa，只寫「E = 1 GPa」而不寫區間，等於沒有報告。

The strain range, loading rate, preconditioning cycles, and measurement direction must be stated. The toe region is about 5–10 MPa and the linear region about 500–1500 MPa; writing only “E = 1 GPa” without the interval is equivalent to not reporting it.

## 詳解 5：QLV 可分離假設的檢驗

若不同應變水平下歸一化鬆弛曲線 G(t) 重合，可分離成立；若高應變鬆弛明顯較快或較慢，假設失效，需非線性黏彈性模型。實驗上做多階躍鬆弛並疊加比較即可檢驗。

If normalised relaxation curves G(t) at different strain levels coincide, separability holds; if relaxation at high strain is clearly faster or slower, the assumption fails and a nonlinear viscoelastic model is needed. Experimentally, this can be tested by performing multi-step relaxation and comparing the superimposed curves.

## 詳解 6：平方根律的由來與計算

裂紋尖端應力場強度 K ∝ σ√a，K 達 K_IC 即擴展，故 σ_f ∝ 1/√a。a 由 3 mm 增至 12 mm，σ_f 由 41.2 MPa 跌至約 20.6 MPa。

The crack-tip stress-field intensity K ∝ σ√a, and the crack extends when K reaches K_IC, so σ_f ∝ 1/√a. As a increases from 3 mm to 12 mm, σ_f falls from 41.2 MPa to about 20.6 MPa.

## 詳解 7：更硬假體的代價

鈷鉻合金 E 約 210 GPa 約為鈦合金 110 GPa 的兩倍，假體本身更不易變形，但應力遮蔽更嚴重，近端骨吸收與鬆動風險上升。力學「更強」不等於生物學「更好」。

Cobalt-chromium alloy E of about 210 GPa is about twice that of titanium alloy at 110 GPa; the prosthesis itself deforms less readily, but stress shielding is more severe and the risks of proximal bone resorption and loosening rise. Being mechanically “stronger” does not mean being biologically “better.”

## 詳解 8：安全係數 0.82 的報告方式

應報告：預測斷裂應力約 41 MPa，低於估計工作應力 50 MPa，安全係數 0.82，日常負荷下有斷裂風險，建議保護性負重並轉介骨科評估。數字加行動，才是臨床語言。

Report as follows: the predicted fracture stress is about 41 MPa, below the estimated working stress of 50 MPa, giving a safety factor of 0.82 and a risk of fracture under everyday loading; protected weight-bearing and referral for orthopaedic assessment are recommended. A number plus an action is clinical language.

## 詳解 9：孔隙率升至 80% 的取捨

相對密度由 0.384 跌至 0.2，E 按平方跌至約 500 × (0.2/0.384)² ≈ 136 MPa，強度同步大跌，但滲透率與血管長入改善。非負重部位或已有固定分擔負荷時，這種取捨可能值得。

Relative density falls from 0.384 to 0.2, E falls by the square to about 500 × (0.2/0.384)² ≈ 136 MPa, and strength drops sharply at the same time, but permeability and vascular ingrowth improve. In a non-weight-bearing site, or where fixation already shares the load, this trade-off may be worthwhile.

## 詳解 10：Frost 閾值與日常活動

步行應變約 500–1500 με 正落在維持區，故日常活動足以維持骨量；靜態站立應變雖有但無動態流體流動，成骨刺激弱；跳躍應變更高且速率快，刺激形成。這解釋了為何運動處方強調動態與多樣負荷。

Walking strain of about 500–1500 με falls squarely in the maintenance zone, so everyday activity is enough to maintain bone mass; static standing produces strain but no dynamic fluid flow, so the osteogenic stimulus is weak; jumping produces higher strain at a faster rate and stimulates formation. This explains why exercise prescription emphasises dynamic and varied loading.

## Answer Key 答案表

### MCQ Answers

| Q | Answer | Explanation 說明 |
|---|---|---|
| 1 | **D** 300 MPa | A = 28.27 mm²，σ = 8482 / 28.27 = 300 MPa |
| 2 | **C** 約 20 倍 | 皮質骨約 18 GPa，鬆質骨表觀約 0.1–2 GPa |
| 3 | **B** | Kelvin-Voigt 蠕變漸近 σ₀/E |
| 4 | **B** | Maxwell 恆應變下指數鬆弛 |
| 5 | **B** | QLV 可分離形式；E 為一般卷積表述，非 QLV 特徵 |
| 6 | **B** | von Mises 為延性材料畸變能準則 |
| 7 | **C** | 皮質骨 ν 約 0.28–0.35 |
| 8 | **C** 4 倍 | E ∝ ρ²，密度加倍剛度四倍 |
| 9 | **B** | 假體卸載骨，依 Wolff 定律骨吸收 |
| 10 | **C** s | (Pa·s) / Pa = s |

### Short Answer Solutions

**SQ1**：(a) σ = 240 MPa；(b) ε = 1.33%（線性外推）；(c) 240 > 120 MPa，已屈服並可能斷裂，線性應變不再成立。

**SQ1**: (a) σ = 240 MPa; (b) ε = 1.33% (linear extrapolation); (c) 240 > 120 MPa, so it has yielded and may fracture, and the linear strain no longer holds.

**SQ2**：Maxwell 串聯，σ + τσ̇ = ηε̇，有瞬時應變，擅長鬆弛；Kelvin-Voigt 並聯，σ = Eε + ηε̇，無瞬時應變，擅長有界蠕變，常見於聚合物與軟組織蠕變描述。

**SQ2**: Maxwell is in series, σ + τσ̇ = ηε̇, has instantaneous strain, and is good for relaxation; Kelvin-Voigt is in parallel, σ = Eε + ηε̇, has no instantaneous strain, is good for bounded creep, and is commonly used to describe creep in polymers and soft tissues.

**SQ3**：toe region 約 0–2% 應變，膠原捲曲拉直與纖維招募造成低剛度，模量約 5–10 MPa，遠低於線性區。

**SQ3**: The toe region is at about 0–2% strain; collagen-crimp straightening and fibre recruitment produce low stiffness, with a modulus of about 5–10 MPa, far below the linear region.

**SQ4**：σ_f = 4 / √(π × 0.003) ≈ 41.2 MPa；安全係數 = 41.2 / 50 = 0.82，小於 1，高斷裂風險。

**SQ4**: σ_f = 4 / √(π × 0.003) ≈ 41.2 MPa; safety factor = 41.2 / 50 = 0.82, below 1, indicating high fracture risk.

**SQ5**：教學簡化：約 800 με 以下偏吸收、800–1500 με 維持、1500 με 以上偏形成、過高則損傷。文獻閾值因部位與方法而異，Frost 1987 原意是應變控制的重塑開關，而非普適常數表。

**SQ5**: Teaching simplification: below about 800 με favours resorption, 800–1500 με is maintenance, above 1500 με favours formation, and excessively high strain causes damage. Literature thresholds vary with site and method; the original intent of Frost 1987 was a strain-controlled remodelling switch, not a universal table of constants.

### Problem Solutions

**PQ1**：(a) τ = 10 / 2 = 5 s。(b) ε(t) = 0.01(1 − e^(−t/5))；ε(1) = 0.0018、ε(5) = 0.0063、ε(10) = 0.0086。(c) 應變率 t = 0 時 0.002 /s，t = 10 s 時約 0.00027 /s。(d) ΔL = 0.0086 × 25 = 0.215 mm。(e) t = τ = 5 s。(f) E = 2 GPa 接近鬆質骨上限／肌腱線性區量級，遠高於軟骨、遠低於皮質骨。

**PQ1**: (a) τ = 10 / 2 = 5 s. (b) ε(t) = 0.01(1 − e^(−t/5)); ε(1) = 0.0018, ε(5) = 0.0063, ε(10) = 0.0086. (c) The strain rate is 0.002 /s at t = 0 and about 0.00027 /s at t = 10 s. (d) ΔL = 0.0086 × 25 = 0.215 mm. (e) t = τ = 5 s. (f) E = 2 GPa is close to the upper end for trabecular bone / the tendon linear-region order, far above cartilage and far below cortical bone.

**PQ2**：(a) ρ = 1.9√(500/3390) ≈ 0.73 g/cm³。(b) P = 1 − 0.73/1.9 ≈ 61.6%。(c) k = 500 × 100 / 15 ≈ 3333 N/mm。(d) σ = 5 MPa、ε = 1%，在彈性範圍附近但餘裕不大。(e) 抗壓強度防塌陷、疲勞抗力耐步行循環、滲透率利細胞遷移、降解速率配新骨形成，任選兩項並說明臨床理由。

**PQ2**: (a) ρ = 1.9√(500/3390) ≈ 0.73 g/cm³. (b) P = 1 − 0.73/1.9 ≈ 61.6%. (c) k = 500 × 100 / 15 ≈ 3333 N/mm. (d) σ = 5 MPa and ε = 1%, near the elastic range but with little margin. (e) Compressive strength prevents collapse, fatigue resistance withstands walking cycles, permeability aids cell migration, and degradation rate matches new-bone formation; choose any two and explain the clinical reason.

## Self-Scoring Guide 自我評分

| Score 分數 | Grade 等級 | Interpretation 解讀 |
|---|---|---|
| 85–100 | A | 優秀，可進入 Week 14 |
| 70–84 | B | 良好，重溫低分題型 |
| 55–69 | C | 合格，重讀筆記再做題 |
| < 55 | D | 需大幅重溫 Week 13 全部材料 |

最後提醒：交卷前逐題檢查三件事——單位是否一致、數量級是否合理、結論是否回答了臨床問題。生物力學的專業判斷，正是這三件事的總和。

Final reminder: before submitting, check three things question by question — whether units are consistent, whether the order of magnitude is reasonable, and whether the conclusion answers the clinical question. Professional judgement in biomechanics is the sum of these three things.
