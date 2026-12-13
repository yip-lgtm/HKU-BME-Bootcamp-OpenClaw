# Week 13 Readings — Biomechanics (Stress, Strain, Viscoelasticity)
# 第 13 週閱讀指南 — 生物力學（應力、應變與黏彈性）

> 課程 Course：HKU BMED2600 Biomechanics（生物力學）
> 主題 Theme：Stress-Strain Analysis；Viscoelastic Models；Soft Tissue Biomechanics
> 文件性質：annotated reading guide（附註閱讀指南），不是把書目抄一次，而是告訴你
> 每份材料解決甚麼問題、先讀哪一章、讀時要驗算哪個數字、考試會怎樣考。

本週是整個 BMED2600 由「運動學 kinematics」轉向「材料力學 mechanics of
materials」的分水嶺。之前你描述關節角度、力矩與地面反作用力；本週開始你要回答
更深一層的問題：同一條力，作用在皮質骨 cortical bone、肌腱 tendon、軟骨
cartilage 上，為甚麼反應完全不同？答案不在力的大小，而在材料如何把力「翻譯」
成變形——這就是本構關係 constitutive relation。讀完本週，你應能由應力 σ 與
應變 ε 的定義出發，推導 Maxwell 與 Kelvin-Voigt 模型，解釋 Fung 的準線性
黏彈性 quasi-linear viscoelasticity（QLV），並用真實數字比較五種組織。

---

## 學習目標 Learning Objectives（BMED2600）

By the end of Week 13, students should be able to:

1. 定義應力 stress（σ）與應變 strain（ε），並用 Hooke 定律 σ = Eε 計算
   材料反應 Define stress and strain; apply Hooke's law.
2. 分辨彈性 elastic、塑性 plastic 與黏彈性 viscoelastic 變形行為
   Distinguish elastic, plastic and viscoelastic behaviour.
3. 推導並應用 Maxwell 與 Kelvin-Voigt 黏彈性模型
   Derive and apply the Maxwell and Kelvin-Voigt models.
4. 解釋 Fung 針對軟組織提出的 QLV 理論
   Explain Fung's quasi-linear viscoelastic theory for soft tissues.
5. 比較皮質骨、鬆質骨 trabecular bone、肌腱、韌帶 ligament 與軟骨的
   力學性質 Compare cortical bone, trabecular bone, tendon, ligament, cartilage.

### 評核對齊 Assessment Alignment

- BMED2600 Assignment 1（Week 15）：骨在拉伸載荷下的應力—應變分析
  Stress-strain analysis of bone under tensile loading。
- BMED2600 Mid-term（Week 16）：黏彈性模型、蠕變 creep、應力鬆弛
  stress relaxation。
- 實驗 Pre-lab：骨試件拉伸試驗 tensile testing of bone specimens；
  參考 ASTM F2193（聚合物基複合材料彎曲性質標準試驗方法）理解三點彎曲
  three-point bending 的試驗邏輯，但注意骨試件的夾持與水合條件與聚合物不同。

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

---

## 必讀材料 Required Readings（附註 Annotated）

### 主教材 Primary Textbooks

1. **Fung 1993** — Y.C. Fung, *Biomechanics: Mechanical Properties of
   Living Tissues*, 2nd ed., Springer, New York. ISBN 978-0387979472。
   讀 Chapters 1–3：應力應變理論、本構方程、黏彈性。這是本週的「憲法」：
   Fung 把工程力學語言移植到活組織，並指出活組織與鋼材的根本差別——
   非線性、黏彈性、各向異性、主動收縮。讀時特別留意他如何定義
   pseudoelasticity（擬彈性）：載入與卸載各有一條可重複的曲線。
2. **Winter 2009** — D.A. Winter, *Biomechanics and Motor Control of
   Human Movement*, 4th ed., John Wiley & Sons. ISBN 978-0470398180。
   讀 Chapters 1–4：生物力學基礎、運動學、動力學 kinetics、肌肉力學。
   Winter 的強項是把材料概念連回步態 gait 與關節力矩，適合回答
   「為甚麼臨床上要關心這個模量」。
3. **Cowin 2007** — S.C. Cowin & S.B. Doty, *Tissue Mechanics*, 2nd ed.,
   Springer. ISBN 978-0387334408。骨與軟骨的多孔彈性 poroelasticity
   寫得最清楚，適合作為軟骨章節的第二意見。

### HKU 課程材料 HKU Course Materials

- BMED2600 — Biomechanics（Course Outline, HKU SBME）。
- Week 13 對齊：Stress-Strain Analysis；Viscoelastic Models；
  Soft Tissue Biomechanics。講義中的符號約定（拉正壓負）與本指南一致。

### 關鍵論文 Key Papers

1. **Fung 1967** 前後關於固體力學基礎與活組織力學的論述，奠定把連續介質
   力學 continuum mechanics 應用於生物組織的框架。閱讀重點不在公式，
   而在「活組織是會自我修復、會生長的材料」這個前提如何改變建模。
2. **Lakes 1999** — R.S. Lakes, "Viscoelastic Properties of Physiological
   Materials", *Biorheology* 36(4), 275–290。系統整理生理材料的黏彈性
   量測：骨、軟骨、肌腱的損耗因子 loss factor 與頻率的關係。讀圖時注意
   橫軸多為對數頻率 log frequency，斜率本身就是結論。
3. **Rho 1993** — J.Y. Rho, R.B. Ashman & C.H. Turner, "Young's modulus
   of trabecular and cortical bone material", *Journal of Biomechanics*
   26(8), 1117–1119。經典結論：皮質骨模量約 17–20 GPa，鬆質骨骨小樑
   材料本身的模量並不低，表觀模量低主要是因為多孔結構——這是
   「材料性質」與「結構性質」之分的最佳教材。
4. **Sasaki 1995** — N. Sasaki & A. Enyo, "Viscoelasticity of bone as a
   composite material", *Biorheology* 32(2–3), 243–252。把骨看成
   膠原蛋白 collagen 與羥基磷灰石 hydroxyapatite 的複合材料，
   解釋骨的黏彈性主要來自膠原相與界面滑移。

### 補充閱讀 Supplementary Reading

- **Haddad 2006** — Y.M. Haddad, *Viscoelasticity of Materials*,
  World Scientific。數學推導最完整，適合想把 Boltzmann 疊加積分
  Boltzmann superposition integral 推到底的同學。
- **Hayashi 1996** — K. Hayashi, "Experimental Methods in Biomechanics",
  *JSME International Journal* Series C, 39(3), 447–457。試驗方法學：
  夾持、應變量測、預調理的實務細節，寫 lab report 時引用。
- **Currey 2002** — J.D. Currey, *Bones: Structure and Mechanics*,
  Princeton University Press. ISBN 978-0691090962。由演化與結構角度
  講骨為何「夠硬但不脆」，與 Rho 1993 互補。

### 線上資源 Online Resources（使用時注意對應關係）

- MIT OpenCourseWare 的振動課程可補強二階系統與阻尼概念，但它不是
  生物力學課程本身，不要把振動的阻尼比直接當成組織的損耗因子。
- Khan Academy 的應力應變入門適合複習 Hooke 定律，但其例子是金屬，
  數值不可移植到軟組織。
- Stanford ME327 關於 Fung QLV 的講解影片，適合在讀完 Fung 1993
  相關章節後對照推導。
- NCBI 上骨生物力學綜述（PMC4373799）可作 Assignment 1 的背景引用，
  引用時須核對原文的試驗條件（濕/乾、方向、應變率）。

---

## 5 個核心心智模型

### 模型 1：應力—應變翻譯機（Hooke 1678；Young 1807）

- 學者與年份：Hooke 1678 提出「ut tensio, sic vis」（變形與力成正比）；
  Young 1807 把比例常數形式化為楊氏模量 E。
- 機制 mechanism：外力先除以截面積變成應力 σ = F/A，變形先除以原長
  變成應變 ε = ΔL/L₀，材料只負責一件事：給定 ε，回答 σ。線性區
  σ = Eε，E 就是這台翻譯機的「匯率」。
- BME 應用：皮質骨 E ≈ 17 GPa、肌腱線性區 E ≈ 1 GPa、軟骨壓縮模量
  僅約 0.5–1 MPa——同一條 100 N 的力，三種組織的變形差四個數量級，
  植入物設計必須先選對匯率，否則應力遮蔽 stress shielding 隨之而來。
- 具體數字：股骨幹截面積約 400 mm²，站立時承受約 700 N，σ ≈ 1.75 MPa，
  ε = 1.75 MPa / 17 GPa ≈ 103 microstrain，遠低於骨屈服應變約 7000
  microstrain——日常載荷只用了骨強度的一小部分。

### 模型 2：彈簧—阻尼器樂高（Maxwell 1867；Kelvin 1875）

- 學者與年份：Maxwell 1867 以串聯彈簧—阻尼器描述鬆弛；Kelvin 1875
  （與 Voigt 1890 的工作合稱 Kelvin-Voigt）以並聯描述蠕變。
- 機制：彈簧記住變形、即時回應；阻尼器記住速率、延遲回應。串聯時
  應力相同、應變相加，適合應力鬆弛；並聯時應變相同、應力相加，
  適合蠕變。所有線性黏彈性模型都是這兩塊樂高的組合。
- BME 應用：標準線性固體 standard linear solid（彈簧並聯 Maxwell 臂）
  同時捕捉瞬時彈性、鬆弛與長期平衡，是椎間盤、韌帶建模的起點。
- 具體數字：若 E = 10 MPa、η = 100 MPa·s，則 τ = η/E = 10 s；
  恆定應變下 10 秒後應力剩 37%，30 秒後剩約 5%。

### 模型 3：記憶積分——材料記得過去（Boltzmann 1874）

- 學者與年份：Boltzmann 1874 提出疊加原理 superposition principle。
- 機制：現在的應力是過去所有應變增量的加權總和，權重隨時間衰減。
  黏彈性材料有「記憶」，但記憶會遺忘，遺忘速率由鬆弛函數決定。
- BME 應用：步態中軟骨承受的是循環載荷而非單次階躍，必須用卷積
  convolution 積分把每一步的歷史疊加，才能預測接觸應力。
- 具體數字：鬆弛模量由瞬時 15 MPa 衰減至平衡 5 MPa，代表約三分之二
  的初始應力會被時間「遺忘」，只剩三分之一由固體骨架承擔。

### 模型 4：QLV 分離術——非線性歸彈性，時間歸線性（Fung 1972）

- 學者與年份：Fung 1972 提出準線性黏彈性理論，後系統化於 Fung 1993。
- 機制：軟組織的 σ–ε 曲線強烈非線性（趾區＋線性區），但鬆弛的
  「形狀」幾乎與應變大小無關。QLV 把兩者分離：非線性彈性響應
  σ^e(ε) 負責形狀，歸一化鬆弛函數 G(t) 負責時間。
- BME 應用：動脈壁、皮膚、韌帶的本構建模；血管支架 stent 擴張後
  血管壁應力如何隨時間鬆弛，直接影響再狹窄風險評估。
- 具體數字：兔子腸系膜等經典實驗中，應變由 0.2 增至 0.6，鬆弛曲線
  歸一化後幾乎重合——這正是 QLV 假設的實驗證據。

### 模型 5：結構放大器——多孔與纖維決定表觀性質（Gibson 1988；Rho 1993）

- 學者與年份：Gibson 1988（與 Ashby 的多孔固體理論）；Rho 1993 以
  超聲與納米壓痕量測骨材料模量。
- 機制：表觀模量 = 材料模量 × 結構因子。鬆質骨相對密度約 0.2 時，
  表觀模量約按密度平方縮放，於是由 GPa 級材料變成百 MPa 級結構；
  肌腱則靠膠原纖維捲曲 crimp 在趾區提供低剛度緩衝。
- BME 應用：骨質疏鬆時骨小樑變薄，密度降 30% 可使表觀模量降約一半，
  解釋骨折風險的非線性上升；組織工程支架 scaffold 孔隙率設計同理。
- 具體數字：皮質骨 E ≈ 17 GPa；鬆質骨表觀 E 約 0.1–2 GPa，視密度與
  方向而定，差異主要來自孔隙而非骨材料本身變軟。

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
- 乙說（孔隙彈性主導）：Cowin 2007 的 poroelasticity 框架認為，
  載荷下間質液體在哈弗斯管與骨陷窩網絡中流動，流動阻力造成時間
  依賴性；試件尺寸越大鬆弛越慢，正是流動路徑變長的證據。
- 蘊含 implication：若乙說為主，實驗室小試件的鬆弛時間不可直接
  放大到整根股骨；建模時必須把尺寸效應寫進去，否則植入物界面
  應力預測會系統性偏低。

### 分歧 2：QLV 的分離假設是物理真相，還是方便的近似？

- 甲說（近似已足夠）：Fung 1972 的支持者指出，歸一化鬆弛曲線在
  生理應變範圍內高度重合，QLV 用很少參數換取很好的擬合，臨床
  建模求的是可用而非完美。
- 乙說（分離在高應變失效）：批評者發現大應變、損傷或主動收縮時，
  鬆弛速率本身隨應變改變，時間與非線性不可分離；此時需要全非線性
  黏彈性或損傷力學模型，參數數量與辨識難度大幅上升。
- 蘊含：用 QLV 預測生理範圍內的血管壁行為合理；把它外推到創傷
  載荷或組織撕裂，就會低估應力峰值，屬不安全的用法。

### 分歧 3：組織模量應該報「單一數字」，還是報「條件函數」？

- 甲說（單一數字派）：工程設計需要查表值，Rho 1993 式的標準量測
  給出可比較的 E，方便有限元模型直接取用。
- 乙說（條件函數派）：Lakes 1999 強調模量隨頻率、溫度、水合、
  方向、預調理狀態而變，脫離條件的單一數字是假精確；乾骨模量可比
  濕骨高 10–20%，方向差異更可達兩倍。
- 蘊含：寫 Assignment 1 時，每個模量數字必須附條件（濕/乾、軸向/
  橫向、應變率）；只寫「骨的 E = 17 GPa」而不註條件，在嚴謹評分下
  應扣分。

---

## 10 個深度問題

1. 為甚麼工程上用 σ 與 ε 而不用 F 與 ΔL？若試件長度加倍、截面積減半，
   哪些量不變，哪些量改變？
2. 皮質骨拉伸強度約 120 MPa、壓縮強度約 170 MPa，為甚麼壓縮較強？
   這對骨折型態有何預測？
3. Maxwell 模型在恆定應力下應變無限增長，為甚麼它不能單獨描述韌帶？
   加上甚麼元件可修正？
4. Kelvin-Voigt 模型在階躍應變下預測無限大應力，物理上錯在哪？
   實驗中如何迴避這個奇異點？
5. 同一組織，蠕變試驗與鬆弛試驗量到的時間常數為何一般不相等？
   兩者由甚麼關係連結？
6. 肌腱趾區的低剛度是「材料軟」還是「結構展開」？如何用顯微觀察
   區分兩種解釋？
7. QLV 中若歸一化鬆弛函數 G(t) 與應變無關成立，設計一個實驗
   驗證它；甚麼結果會推翻它？
8. 軟骨在快速載荷下顯得硬、慢速下顯得軟，用雙相 biphasic 觀點
   解釋，並預測關節長時間站立後的行為。
9. 有限元模型把鬆質骨設為均質 E = 500 MPa，可能在哪些位置
   系統性誤判應力？如何改進？
10. 預調理 preconditioning 為甚麼能提高軟組織試驗的可重複性？
    它改變的是材料本身，還是量測狀態？

---

## Deep Dive 1 應力應變與 Hooke 定律 Stress, Strain and Hooke's Law

### 雙語講解 Bilingual explanation

應力 stress 是「力除以面積」，應變 strain 是「變形除以原長」。
兩者都是把試件尺寸除掉之後的強度量 intensive quantities，因此
不同尺寸的試件可以互相比較。Hooke 定律只在線性彈性區成立；
超出屈服點 yield point 後，卸載會留下永久變形 permanent set。

### 推導與算例 Derivation and worked example

軸向拉伸的定義與本構關係：

$$
\sigma = \frac{F}{A_0}, \qquad \varepsilon = \frac{\Delta L}{L_0}, \qquad \sigma = E\varepsilon
$$

其中 F 為軸向力（N），A₀ 為初始截面積（m²），ΔL 為伸長量（m），
L₀ 為原長（m），E 為楊氏模量（Pa）。

算例：皮質骨試件截面積 20 mm²、原長 50 mm，受拉力 2000 N。
σ = 2000 N / 20×10⁻⁶ m² = 100 MPa。取 E = 17 GPa，
ε = 100 MPa / 17 GPa ≈ 0.00588，即 5880 microstrain，
ΔL = 0.00588 × 50 mm ≈ 0.294 mm。此應力已接近拉伸強度
約 120 MPa 的八成，屬高載荷；日常步行股骨應變約 1000–2000
microstrain，安全係數由此可見。

應變能密度（韌性的線性近似）為：

$$
U = \int_0^{\varepsilon} \sigma \, d\varepsilon = \frac{\sigma^2}{2E}
$$

代入上例：U = (100×10⁶)² / (2×17×10⁹) ≈ 294 kJ/m³。
骨的韌性高於同等強度的陶瓷，正是膠原相提供裂紋橋接的結果
（Currey 2002 的核心論點）。

### 真實案例 Real case

髖關節置換 hip replacement 中，鈦合金股骨柄 E ≈ 110 GPa，
遠高於皮質骨 17 GPa，載荷被金屬「搶走」，周圍骨因應力遮蔽而
萎縮。低模量鈦合金（如 Ti-13Nb-13Zr，E 約 80 GPa）與多孔塗層
正是針對這個匯率失配的工程回應。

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

### 推導 Derivation

總應變率為兩元件應變率之和：

$$
\dot{\varepsilon} = \frac{\dot{\sigma}}{E} + \frac{\sigma}{\eta}
$$

其中 η 為黏度 viscosity（Pa·s）。恆定應變（ε̇ = 0）時解得：

$$
\sigma(t) = \sigma_0 \, e^{-t/\tau}, \qquad \tau = \frac{\eta}{E}
$$

τ 為鬆弛時間 relaxation time。算例：韌帶試件 E = 300 MPa、
η = 3000 MPa·s，則 τ = 10 s。階躍應變 4% 產生初始應力
σ₀ = 300 MPa × 0.04 = 12 MPa；10 s 後剩 12/e ≈ 4.4 MPa；
30 s 後剩 12e⁻³ ≈ 0.6 MPa。真實韌帶不會鬆弛到零，因為還有
平衡彈性——這正是標準線性固體要加一根並聯彈簧的原因。

恆定應力下 Maxwell 模型給出 ε(t) = σ₀/E + σ₀t/η，後項隨時間
線性無限增長，代表流體行為 fluid-like，不適合固體組織。

### 真實案例 Real case

牙齒矯正 orthodontics 中，牙周韌帶 periodontal ligament 的
鬆弛決定矯正力衰減速率：加力後數小時內力值下降，臨床上因此
需要定期複診加力。鬆弛太快則牙齒移動效率低，太慢則牙根吸收
風險上升，τ 是兩者之間的設計參數。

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

### 推導 Derivation

並聯的應力平衡：

$$
\sigma = E\varepsilon + \eta\dot{\varepsilon}
$$

恆定應力 σ₀、初始應變為零時解得：

$$
\varepsilon(t) = \frac{\sigma_0}{E}\left(1 - e^{-t/\tau_r}\right), \qquad \tau_r = \frac{\eta}{E}
$$

τ_r 為遲滯時間 retardation time。算例：椎間盤纖維環試件
E = 5 MPa、η = 50 MPa·s，τ_r = 10 s。施加 σ₀ = 0.5 MPa，
平衡應變 = 0.1（10%）；10 s 時達 63% 即 6.3%；30 s 時達
95% 即 9.5%。這解釋了為甚麼久坐後身高可減少約 1–2 cm：
椎間盤在體重下蠕變，躺下卸載後夜間回復。

此模型的缺陷：階躍應變要求阻尼器瞬間變形，預測應力無限大；
且它沒有瞬時彈性應變。真實組織兩者皆有，故實務上用
標準線性固體或廣義模型 generalized model（多個 Kelvin 臂串聯）。

### 真實案例 Real case

長時間站立後軟骨蠕變使關節間隙變窄，接觸面積增大、峰值應力
下降——蠕變在此是保護機制。但若蠕變過度（如韌帶鬆弛症），
關節穩定性下降，半月板剪切應力上升。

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

### 推導與算例 Derivation and worked example

QLV 的卷積形式：

$$
\sigma(t) = \int_0^{t} G(t-s)\, \frac{\partial \sigma^e[\varepsilon(s)]}{\partial s} \, ds
$$

其中 σ^e(ε) 為瞬時彈性響應 instantaneous elastic response，
G(t) 為歸一化鬆弛函數 reduced relaxation function，G(0) = 1，
長時間趨於 G(∞) < 1。

算例：皮膚試件 σ^e = 0.5(e^{8ε} − 1) MPa。階躍應變 ε = 0.3 時
σ^e = 0.5(e^{2.4} − 1) ≈ 0.5(11.02 − 1) = 5.01 MPa。
若 G(t) = 0.4 + 0.6e^{−t/20}（t 以秒計），則 20 s 後
G = 0.4 + 0.6/e ≈ 0.62，應力 ≈ 3.11 MPa；長時間平衡應力
= 0.4 × 5.01 ≈ 2.0 MPa。注意：換一個應變值，衰減比例不變，
這正是 QLV 可用一組 G(t) 描述所有應變水準的原因。

切線模量 tangent modulus E_t = dσ/dε = 4e^{8ε} MPa：
ε = 0 時 4 MPa，ε = 0.3 時約 44 MPa——剛度隨應變增加
十倍，這是軟組織「越拉越硬」的自我保護。

### 真實案例 Real case

皮膚擴張器 tissue expander 用於重建手術：注入鹽水後皮膚應力
先衝高再鬆弛，醫生分次注水正是利用 QLV 式鬆弛，讓組織在
不撕裂的前提下逐步生長。一次注滿會使應力停留在高位，
導致皮膚缺血壞死。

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

鬆質骨密度效應：表觀模量近似 E ∝ ρ²。若骨密度下降 30%
（ρ 變 0.7 倍），E 變 0.49 倍，約減半；同樣載荷下應變
約加倍，骨小樑屈曲風險非線性上升（Gibson 1988 的縮放律）。

### 真實案例 Real case

人工韌帶 graft 選擇：自體髕腱 graft 初始剛度接近原生前十字
韌帶 ACL，但植入後經歷壞死—再血管化—重塑，模量先降後升，
復健載荷必須跟隨這條時間曲線，而非只看手術當日的數字。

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

## 詳解 2 骨為何壓縮強於拉伸

骨是礦物—膠原複合材料：羥基磷灰石抗壓、膠原抗拉。拉伸時
微裂紋張開 mode I 開裂，裂紋尖端應力集中使斷裂提前；
壓縮時裂紋閉合，破壞需靠剪切滑移與屈曲，門檻較高。
數字：皮質骨拉伸強度約 120 MPa、壓縮約 170 MPa、剪切
僅約 65 MPa。預測：長骨受彎曲時，拉伸側先開裂——臨床上
脛骨骨折的蝶形碎片 butterfly fragment 出現在壓縮側，
正是拉伸側先斷、壓縮側後碎的證據。設計骨釘時也要避免
在骨上製造拉伸應力集中孔。

## 詳解 3 Maxwell 模型為何不能單獨描述韌帶

恆定應力下 Maxwell 應變 ε(t) = σ₀/E + σ₀t/η 隨時間無限
增長，意味著韌帶在體重下會像蜂蜜一樣流走，這與事實不符：
韌帶蠕變會趨於平台。修正方法：在 Maxwell 臂旁並聯一根
平衡彈簧 E∞，得到標準線性固體。算例：E∞ = 100 MPa、
Maxwell 臂 E₁ = 200 MPa、η = 2000 MPa·s。瞬時模量
= 300 MPa，長期模量 = 100 MPa；階躍應變 4% 時應力由
12 MPa 鬆弛至 4 MPa 而非零，τ = η/E₁ = 10 s。
既保留鬆弛，又保證固體性，這是韌帶建模的最低配置。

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

## 詳解 5 蠕變與鬆弛時間常數為何不同

兩者量的是同一材料的兩種邊界條件，時間常數由不同組合決定。
標準線性固體中，鬆弛時間 τ_σ = η/E₁；蠕變遲滯時間
τ_ε = η(E∞ + E₁)/(E∞E₁)，恆大於 τ_σ。算例取詳解 3 參數：
τ_σ = 2000/200 = 10 s；τ_ε = 2000×300/(100×200) = 30 s。
直覺：蠕變時平衡彈簧與 Maxwell 臂共同抵抗，系統「更硬」，
阻尼器流動更慢。兩函數由 Laplace 變換互為倒數關係連結：
蠕變柔量 J(t) 與鬆弛模量 E(t) 滿足 ∫₀ᵗ E(t−s)J(s)ds = t。
考試若把兩者當成同一常數，必然失分。

## 詳解 6 趾區是材料軟還是結構展開

主要是結構展開。偏光顯微鏡顯示未載入肌腱膠原纖維呈波浪狀
捲曲 crimp，週期約 10–20 μm；趾區應變（約 0–2%）對應
捲曲被拉直，纖維本身幾乎未被拉伸，故剛度低。進入線性區後
纖維軸向受拉，模量跳升至約 1 GPa。區分實驗：若是材料軟，
顯微下纖維應同步伸長；實際觀察到的是捲曲角度減小而纖維
長度不變，支持結構說。工程類比：捲曲纖維像電話線，
先拉直、後拉伸。人工肌腱若要複製趾區，必須複製捲曲幾何，
只調材料模量做不到。

## 詳解 7 如何驗證或推翻 QLV 分離假設

實驗設計：同一試件在多個應變水準（如 ε = 0.1、0.2、0.3、0.4）
各做階躍鬆弛試驗，階躍間充分回復並重新預調理；把每條
σ(t) 除以其峰值 σ(0⁺) 得歸一化曲線。QLV 預測所有曲線重合
為同一 G(t)。推翻證據：歸一化曲線系統性分離，例如高應變
鬆弛明顯更快，代表 G 依賴 ε，分離假設失效。
統計上應比較曲線間差異與試件內重複量測變異，避免把噪聲
誤判為效應。Fung 1972 的原始數據在生理範圍內支持重合，
但損傷後組織通常不重合——這正是分歧 2 的實驗判準。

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

---

## 本週自查清單 Self-Check Checklist

- [ ] 能默寫 σ、ε 定義與 Hooke 定律，並完成 Deep Dive 1 算例
- [ ] 能由串並聯關係推導 Maxwell 鬆弛與 Kelvin-Voigt 蠕變
- [ ] 能解釋 τ = η/E 的物理意義與 37% 判準
- [ ] 能寫出 QLV 卷積式並說明 G(t) 歸一化的含義
- [ ] 能背出五種組織模量的數量級並附條件
- [ ] 能比較 Fung 1993、Winter 2009、Cowin 2007 的定位差異
- [ ] 能指出 Rho 1993「材料模量 vs 表觀模量」之分
- [ ] 能設計驗證 QLV 分離假設的實驗（詳解 7）

## 引用格式提醒 Citation Notes

- 教科書引用須含版次與 ISBN：Fung 1993（2nd ed.）、Winter 2009
  （4th ed.）、Cowin 2007（2nd ed.）、Currey 2002。
- 論文引用須核對期刊名拼寫：*Biorheology*（非 Biorehology）、
  *Journal of Biomechanics*。
- 線上資源引用須註明存取日期，且不可把振動或金屬材料的
  數值移植為組織性質。
- 所有模量與強度數字必須附條件：水合狀態、方向、應變率、
  溫度。這是本週閱讀最重要的一課：數字離開條件，就不是科學。
