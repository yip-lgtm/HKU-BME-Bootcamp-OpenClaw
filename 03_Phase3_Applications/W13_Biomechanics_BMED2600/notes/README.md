# Week 13 Notes — Biomechanics (Stress, Strain, Viscoelasticity)

> **Course**: BMED2600 — Biomechanics 生物力學
> **Course**: BMED2600 — Biomechanics.
> **Week**: 13 of 24 | **Phase**: 3 (Core BME Applications 核心生物醫學工程應用)
> **Week**: 13 of 24 | **Phase**: 3 (Core BME Applications).
> **Prerequisites 前置知識**: Engineering mechanics 工程力學、linear algebra 線性代數、differential equations 微分方程
> **Prerequisites**: engineering mechanics, linear algebra, and differential equations.
> **CE advantage 土木工程優勢**: Statics 靜力學與 fluid mechanics 流體力學的基礎，可直接轉移到 stress analysis 應力分析；但生物組織不是鋼材——它們是含水、非線性、各向異性而且會隨時間與載荷歷史改變的活材料。
> **CE advantage**: the foundations of statics and fluid mechanics transfer directly to stress analysis; but biological tissues are not steel — they are hydrated, nonlinear, anisotropic living materials that change with time and loading history.

本週的主線只有一句話：**先把外力翻譯成應力與應變，再問材料用甚麼本構關係回應，最後才判斷它會不會屈服、蠕變、疲勞或斷裂。** 如果跳過中間一步，只比較「力大不大」，就會把股骨柄、椎體、肌腱與軟骨混為一談。截面積、方向、載荷速率、含水量與微結構，往往比外力本身更能決定成敗。

The main thread of this week is a single sentence: **first translate external forces into stress and strain, then ask what constitutive relationship the material uses to respond, and only then judge whether it will yield, creep, fatigue, or fracture.** If you skip the middle step and merely compare whether a force is large, you will conflate a femoral stem, a vertebral body, a tendon, and cartilage. Cross-sectional area, direction, loading rate, water content, and microstructure often determine success or failure more than the external force itself.

## 中英對照術語表 Terminology

| 中文 | English | 一句定義與典型單位 |
|---|---|---|
| 應力 | stress, σ | 單位面積內力，Pa 或 MPa；1 MPa = 1 N/mm² |
| 應變 | strain, ε | 相對變形 ΔL/L₀，無因次，常以 % 或 microstrain 表示 |
| 楊氏模量 | Young's modulus, E | 線性段 σ–ε 斜率，骨約 GPa、軟骨約 MPa |
| 屈服強度 | yield strength, σ_y | 開始出現不可逆變形的應力，常用 0.2% offset 法 |
| 極限強度 | ultimate strength, σ_ult | 斷裂前可承受的最大名義應力 |
| 泊松比 | Poisson's ratio, ν | −ε_lat/ε_ax；皮質骨約 0.3 |
| 剪切模量 | shear modulus, G | 剪應力與工程剪應變之比，G = E/[2(1+ν)]（各向同性） |
| 蠕變 | creep | 恆定應力下應變隨時間增加 |
| 應力鬆弛 | stress relaxation | 恆定應變下應力隨時間下降 |
| 鬆弛時間 | relaxation time, τ | τ = η/E，黏彈性反應的特徵時間，單位 s |
| 皮質骨 | cortical / compact bone |緻密外層骨，E 約 10–20 GPa |
| 小樑骨 | trabecular / cancellous bone | 多孔內部骨，表觀 E 約 0.1–2 GPa |
| 應力遮蔽 | stress shielding | 硬植入物分走載荷，令周邊骨因少受力而流失 |
| 斷裂韌性 | fracture toughness, K_IC | 裂紋失穩擴展的臨界應力強度因子，MPa√m |
| 雙相模型 | biphasic model | 把軟骨看成固體基質加間質液體兩相 |
| 準線性黏彈性 | quasi-linear viscoelasticity, QLV | 把非線性彈性反應與時間函數分離的軟組織模型 |

## 5 個核心心智模型

### 模型 1：應力–應變是變形的通用語言（Hooke 1678；Young 1807）

**機制 mechanism**：外力本身不能跨幾何比較，必須除以截面積成為應力；變形也不能只看毫米，必須除以原長成為應變。Hooke 1678 提出線性彈性關係，Young 1807 把斜率整理成模量概念。線性段內 σ = Eε，卸載後可回復；超過屈服後出現塑性應變與微損傷，同一條直線便不再適用。

**Mechanism**: an external force by itself cannot be compared across geometries; it must be divided by cross-sectional area to become stress. Deformation likewise cannot be judged in millimetres alone; it must be divided by the original length to become strain. Hooke (1678) proposed the linear elastic relationship, and Young (1807) organised the slope into the concept of a modulus. Within the linear region σ = Eε and deformation is recoverable on unloading; beyond yield, plastic strain and microdamage appear and the same straight line no longer applies.

**具體數字**：皮質骨縱向 E 約 17–20 GPa、橫向約 10–12 GPa，拉伸極限強度約 120–160 MPa，壓縮約 170–200 MPa；小樑骨表觀 E 約 0.1–2 GPa；肌腱線性段 E 約 0.5–1.5 GPa；關節軟骨壓縮 aggregate modulus 約 0.5–1 MPa。材料相差四個數量級，所以「1 MPa 很小」這句話離開組織便沒有意義。

**Concrete numbers**: cortical bone has a longitudinal E of about 17–20 GPa and a transverse E of about 10–12 GPa, a tensile ultimate strength of about 120–160 MPa, and a compressive strength of about 170–200 MPa; trabecular bone has an apparent E of about 0.1–2 GPa; tendon in its linear region has E of about 0.5–1.5 GPa; and articular cartilage has a compressive aggregate modulus of about 0.5–1 MPa. Materials differ by four orders of magnitude, so the statement that 1 MPa is small is meaningless once removed from a specific tissue.

**BME 應用**：髖關節假體柄、骨折固定鋼板與椎體承載分析，都先把步行時約 2.5–3.5 倍體重的髖關節反作用力換算成局部應力，再與屈服、疲勞及骨重塑閾值比較。有限元軟件輸出的 von Mises 雲圖若沒有單位、邊界條件與材料方向，只是彩色圖片，不是工程證據。

**BME application**: analyses of hip prosthesis stems, fracture-fixation plates, and vertebral load bearing all begin by converting the hip joint reaction force during walking, about 2.5–3.5 times body weight, into local stress, then comparing it with yield, fatigue, and bone-remodelling thresholds. A von Mises contour plot from finite-element software, without units, boundary conditions, and material directions, is merely a coloured picture, not engineering evidence.

### 模型 2：黏彈性——材料記得時間（Maxwell 1867；Fung 1967）

**機制 mechanism**：彈簧代表瞬時可逆變形，黏壺 dashpot 代表需要時間的分子滑移與液體流動。Maxwell 1867 的串聯模型擅長描述應力鬆弛；Kelvin–Voigt 並聯模型擅長描述有界蠕變；標準線性固體 standard linear solid 同時保留瞬時應變與長期平衡。Fung 1967 把軟組織推廣為 QLV：非線性彈性部分與歸一化時間函數近似可分離。

**Mechanism**: a spring represents instantaneous reversible deformation, while a dashpot represents molecular sliding and fluid flow that require time. The series model of Maxwell (1867) is well suited to describing stress relaxation; the parallel Kelvin–Voigt model is well suited to bounded creep; and the standard linear solid retains both instantaneous strain and long-term equilibrium. Fung (1967) generalised soft tissue as QLV: the nonlinear elastic part and a normalised time function are approximately separable.

**具體數字**：鬆弛時間 τ = η/E。皮質骨的表觀鬆弛多在約 0.1–10 s 量級，肌腱約 10–100 s，軟骨因液體滲流可達 100–1000 s 以上；實際值強烈依賴試樣尺寸、邊界排水與應變水平。載荷時間遠小於 τ 時材料顯得較硬，遠大於 τ 時蠕變與鬆弛不可忽略。

**Concrete numbers**: the relaxation time is τ = η/E. Apparent relaxation in cortical bone is mostly on the order of about 0.1–10 s, in tendon about 10–100 s, and in cartilage, because of fluid percolation, it can reach 100–1000 s or more; actual values depend strongly on specimen size, boundary drainage, and strain level. When the loading time is far smaller than τ the material appears stiffer; when it is far larger than τ, creep and relaxation cannot be ignored.

**BME 應用**：椎間盤在站立數小時後高度下降、血管移植物的順應性匹配、縫線結的鬆弛、脊柱融合器的長期沉降，都要用時間函數而非單一 E 預測。設計報告應同時交代瞬時模量、平衡模量與 τ，缺一不可。

**BME application**: the loss of intervertebral disc height after hours of standing, compliance matching of vascular grafts, relaxation of suture knots, and long-term subsidence of spinal fusion cages must all be predicted with a time function rather than a single E. A design report should state the instantaneous modulus, the equilibrium modulus, and τ together; none of the three can be omitted.

### 模型 3：三維應力狀態與主應力（von Mises 1913）

**機制 mechanism**：真實骨骼很少只受單軸拉伸；股骨頸同時承受壓縮、彎曲與扭轉，螺釘周邊同時有剪切與擠壓。應力張量經座標旋轉可得主應力 principal stresses 與最大剪應力。von Mises 1913 的畸變能準則適合延性金屬屈服；脆性或各向異性骨組織則常更關心最大主應變、拉伸主應力與方向。

**Mechanism**: real bone is rarely loaded in uniaxial tension alone; the femoral neck simultaneously bears compression, bending, and torsion, while the region around a screw experiences both shear and bearing compression. Rotating the stress tensor gives the principal stresses and the maximum shear stress. The distortion-energy criterion of von Mises (1913) suits yielding of ductile metals; for brittle or anisotropic bone tissue, maximum principal strain, tensile principal stress, and direction are often of greater concern.

**具體數字**：若 σ_x = −80 MPa、σ_y = 20 MPa、τ_xy = 30 MPa，主應力約為 28 MPa 與 −88 MPa；只看 σ_x 會漏掉 28 MPa 拉伸主應力，而骨的拉伸強度通常低於壓縮。圓軸扭轉最大剪應力 τ_max = Tr/J，半徑加倍、扭矩不變時 τ 降至八分之一。

**Concrete numbers**: if σ_x = −80 MPa, σ_y = 20 MPa, and τ_xy = 30 MPa, the principal stresses are about 28 MPa and −88 MPa; looking only at σ_x would miss the 28 MPa tensile principal stress, and bone is usually weaker in tension than in compression. For torsion of a circular shaft the maximum shear stress is τ_max = Tr/J; doubling the radius at unchanged torque reduces τ to one eighth.

**BME 應用**：股骨頸骨折、牙科植入物螺紋剪切、螺釘拔出與固定鋼板孔邊應力集中，都需要三維判據。對鈦合金植入物可用 von Mises 對照約 880 MPa 屈服；對周邊骨，則要另外檢查主應變是否落在重塑與損傷範圍。

**BME application**: femoral neck fracture, thread shear in dental implants, screw pull-out, and stress concentration at the edge of a hole in a fixation plate all require three-dimensional criteria. For a titanium-alloy implant, von Mises stress can be compared with a yield strength of about 880 MPa; for the surrounding bone, one must additionally check whether the principal strain lies within the remodelling and damage ranges.

### 模型 4：能量、裂紋與疲勞決定「會不會斷」（Griffith 1921；Paris 1963）

**機制 mechanism**：強度回答「完整材料何時屈服」，斷裂力學回答「已有裂紋時何時失穩」。Griffith 1921 以能量平衡說明裂紋擴展釋放的彈性能必須支付新表面能；應力強度因子 K 把遠場應力、裂紋長度與幾何濃縮成裂尖嚴重程度。Paris 1963 的冪律則描述循環載荷下每週期裂紋增量。

**Mechanism**: strength answers when an intact material yields, whereas fracture mechanics answers when an existing crack becomes unstable. Griffith (1921) used energy balance to show that the elastic energy released by crack extension must pay for the new surface energy; the stress intensity factor K condenses far-field stress, crack length, and geometry into the severity at the crack tip. The power law of Paris (1963) describes the crack increment per cycle under cyclic loading.

**具體數字**：皮質骨 K_IC 常約 2–6 MPa√m，依方向、水合與裂紋路徑而異；Paris 指數 m 約 3–6，意味 ΔK 加倍時 da/dN 可增至 8–64 倍。應變能密度 U = σ²/(2E)：皮質骨在 100 MPa、E = 18 GPa 時約 0.28 MJ/m³。

**Concrete numbers**: cortical bone K_IC is commonly about 2–6 MPa√m, varying with direction, hydration, and crack path; the Paris exponent m is about 3–6, meaning that doubling ΔK can increase da/dN by 8–64 times. The strain energy density is U = σ²/(2E): for cortical bone at 100 MPa with E = 18 GPa, it is about 0.28 MJ/m³.

**BME 應用**：骨質疏鬆髖部骨折、植入物疲勞壽命、心臟起搏器導線彎折與鋼板螺孔裂紋，都不能只用靜態安全係數交差。日常步行每年可達百萬級循環，低於屈服的應力仍可推動裂紋慢慢長大。

**BME application**: osteoporotic hip fracture, implant fatigue life, bending of pacemaker leads, and cracks at plate screw holes cannot be discharged with a static safety factor alone. Everyday walking can reach millions of cycles per year, and stress below yield can still drive a crack to grow slowly.

### 模型 5：軟組織靠纖維募集與液體承載（Mow 1980；Woo 1990）

**機制 mechanism**：肌腱與韌帶的 J 形曲線來自膠原纖維由波浪狀逐漸拉直並募集 recruitment；軟骨則由膠原網絡、蛋白聚糖固定電荷與間質液共同承載。Mow 1980 的雙相理論把液體壓力與固體基質應力分開；Woo 1990 等韌帶研究強調方向、插入點與黏彈性共同決定關節穩定。

**Mechanism**: the J-shaped curve of tendon and ligament comes from collagen fibres gradually straightening from a wavy state and being recruited; cartilage is carried jointly by the collagen network, the fixed charges of proteoglycans, and interstitial fluid. The biphasic theory of Mow (1980) separates fluid pressure from solid-matrix stress; ligament studies such as Woo (1990) emphasise that direction, insertion site, and viscoelasticity jointly determine joint stability.

**具體數字**：肌腱 toe region 約在 0–2% 應變、切線模量只有數至數十 MPa；2–4% 進入近線性段，模量升至約 0.5–1.5 GPa；約 4–6% 開始微損傷，8–15% 可至斷裂。健康軟骨摩擦係數可低至約 0.001–0.05，退化後明顯上升。

**Concrete numbers**: the tendon toe region lies at about 0–2% strain, where the tangent modulus is only a few to a few tens of MPa; at 2–4% it enters the near-linear region and the modulus rises to about 0.5–1.5 GPa; at about 4–6% microdamage begins, and 8–15% can reach rupture. Healthy cartilage can have a friction coefficient as low as about 0.001–0.05, which rises markedly after degeneration.

**BME 應用**：前十字韌帶 ACL 重建移植物的剛度、肌腱縫合張力、軟骨修復支架的滲透率與壓縮模量，都要匹配原生組織的非線性與時間反應。只把移植物做得「夠強」而剛度過高，會改變脛骨前移與關節接觸壓力。

**BME application**: the stiffness of an anterior cruciate ligament (ACL) reconstruction graft, tendon suture tension, and the permeability and compressive modulus of a cartilage-repair scaffold must all match the nonlinear and time-dependent response of the native tissue. Making a graft merely strong enough while its stiffness is too high will alter anterior tibial translation and joint contact pressure.

## 3 個根本分歧

### 分歧 1：彈性模型夠用，還是必須用黏彈性／雙相模型？

**彈性派最強論證**：衝擊或步態峰值只有約 0.1–0.5 s，皮質骨與金屬植入物的時間效應相對小；線性彈性參數少、有限元收斂快，適合比較幾何方案與應力集中位置。參數愈多，若沒有實驗校準，愈容易製造虛假精確。

**Strongest argument for the elastic view**: impact or gait peaks last only about 0.1–0.5 s, so time effects in cortical bone and metal implants are relatively small; linear elasticity has few parameters, finite-element models converge quickly, and it suits comparing geometric designs and stress-concentration locations. The more parameters there are without experimental calibration, the easier it is to manufacture false precision.

**黏彈性派最強論證**：軟骨、椎間盤、肌腱與血管的載荷時間與 τ 同量級；恆定站立下液體流出、應力鬆弛與蠕變會改變接觸面積和高度。彈性模型預測的「瞬時剛度」不能回答一小時後的沉降，也不能解釋滯後 hysteresis 能量耗散。

**Strongest argument for the viscoelastic view**: in cartilage, intervertebral disc, tendon, and blood vessels, the loading time is of the same order as τ; under sustained standing, fluid outflow, stress relaxation, and creep change contact area and height. The instantaneous stiffness predicted by an elastic model cannot answer how much subsidence occurs after an hour, nor explain energy dissipation through hysteresis.

**含義 implication**：先比較載荷持續時間與 τ，再決定模型。短時金屬／皮質骨可用彈性作篩選；長時間軟組織、聚合物融合器與移植物必須報告蠕變或鬆弛曲線。模型複雜度應由時間尺度與決策問題決定，不是由軟件功能決定。

**Implication**: first compare the loading duration with τ, then choose the model. Short-duration metal or cortical bone can use elasticity for screening; long-duration soft tissue, polymer fusion cages, and grafts must report creep or relaxation curves. Model complexity should be decided by the time scale and the decision problem, not by software features.

### 分歧 2：骨密度等於骨強度，還是骨品質同等重要？

**密度派最強論證**：雙能 X 光 DXA 的骨礦密度 BMD 可重複、輻射低、臨床閾值成熟；小樑骨表觀模量與強度確實隨表觀密度以約平方至三次方上升。T-score ≤ −2.5 已被廣泛用於骨質疏鬆診斷與治療決策。

**Strongest argument for the density view**: bone mineral density (BMD) from dual-energy X-ray absorptiometry (DXA) is repeatable, involves low radiation, and has mature clinical thresholds; the apparent modulus and strength of trabecular bone do indeed rise with apparent density roughly as the square to the cube. A T-score ≤ −2.5 is widely used for diagnosing osteoporosis and making treatment decisions.

**骨品質派最強論證**：相同 BMD 可有完全不同的小樑連通性、皮質孔隙、膠原交聯、微裂紋與幾何形狀；許多脆性骨折發生在 T-score 高於 −2.5 的人身上。Wolff 1892 的重塑觀念與 Frost 1987 的 mechanostat 都提醒：骨是活的適應系統，不是一塊密度均勻的泡沫。

**Strongest argument for the bone-quality view**: the same BMD can accompany completely different trabecular connectivity, cortical porosity, collagen cross-linking, microcracks, and geometry; many fragility fractures occur in people whose T-score is above −2.5. The remodelling concept of Wolff (1892) and the mechanostat of Frost (1987) both remind us that bone is a living adaptive system, not a block of foam with uniform density.

**含義 implication**：臨床風險評估應結合 BMD、既往骨折、跌倒、年齡、皮質幾何與必要時的有限元或小樑骨評分。工程設計若只用密度換算 E，必須交代指數、方向與不確定範圍，不能把經驗式當成材料常數。

**Implication**: clinical risk assessment should combine BMD, previous fracture, falls, age, cortical geometry, and, when necessary, finite-element analysis or a trabecular bone score. If an engineering design converts density into E alone, it must state the exponent, direction, and uncertainty range, and must not treat an empirical formula as a material constant.

### 分歧 3：植入物愈硬愈穩，還是剛度匹配更重要？

**高剛度派最強論證**：骨折初期需要穩定，過大微動會妨礙骨癒合；鈦合金 E 約 110 GPa、鋼約 200 GPa，強度與疲勞性能可靠，細小截面也能承載。對不穩定骨折與骨缺損，剛度不足可能直接導致固定失敗。

**Strongest argument for high stiffness**: early fracture healing needs stability, and excessive micromotion hinders bone union; titanium alloy has E of about 110 GPa and steel about 200 GPa, with reliable strength and fatigue performance, so even a small cross-section can bear load. For unstable fractures and bone defects, insufficient stiffness may directly cause fixation failure.

**剛度匹配派最強論證**：皮質骨 E 只有約 18 GPa，硬柄分走載荷後近端骨應變下降，依重塑規律出現應力遮蔽與骨流失；長期鬆動風險上升。聚醚醚酮 PEEK 約 3–4 GPa、多孔鈦可把表觀模量降至約 20–40 GPa，更接近骨。

**Strongest argument for stiffness matching**: cortical bone has E of only about 18 GPa; after a stiff stem diverts load, proximal bone strain falls and, following remodelling rules, stress shielding and bone loss appear, raising the long-term risk of loosening. Polyether ether ketone (PEEK) is about 3–4 GPa, and porous titanium can reduce the apparent modulus to about 20–40 GPa, closer to bone.

**含義 implication**：答案不是「愈軟愈好」，而是分階段、分部位設計：初期提供足夠穩定，長期讓骨重新分擔載荷。錐形柄、表面塗層、多孔結構與截面幾何，都是在穩定與生理載荷之間調節，而非單純追求最低 E。

**Implication**: the answer is not that softer is always better, but design by stage and by site: provide enough stability early, then let bone share the load again in the long term. Tapered stems, surface coatings, porous structures, and cross-sectional geometry all tune the balance between stability and physiological loading rather than simply pursuing the lowest E.

## 10 個深度問題

1. 為甚麼皮質骨縱向模量約 18 GPa、橫向只有約 10 GPa？膠原與羥基磷灰石的排列如何造成各向異性？
   Why is the longitudinal modulus of cortical bone about 18 GPa while the transverse modulus is only about 10 GPa? How does the arrangement of collagen and hydroxyapatite create anisotropy?
2. Kelvin–Voigt 模型在階躍應力下預測瞬時應變為零，與真實肌腱不符；標準線性固體如何修正，代價是甚麼？
   The Kelvin–Voigt model predicts zero instantaneous strain under a step stress, which does not match real tendon; how does the standard linear solid correct this, and at what cost?
3. 金屬髖柄 E 約 110–200 GPa、骨約 18 GPa 時，應力遮蔽如何由載荷分配一步步導致近端骨流失？
   When a metal hip stem has E of about 110–200 GPa and bone about 18 GPa, how does stress shielding lead step by step, through load sharing, to proximal bone loss?
4. 骨質疏鬆小樑骨表觀密度為 0.30 g/cm³ 時，用 Gibson–Ashby 型關係估算 E 與強度，對椎體有何含義？
   When osteoporotic trabecular bone has an apparent density of 0.30 g/cm³, what do a Gibson–Ashby-type estimate of E and strength imply for a vertebral body?
5. 載荷速率由 0.001 s⁻¹ 升至 1 s⁻¹，骨的表觀模量與強度為何上升，韌性又為何未必同步上升？
   As the loading rate rises from 0.001 s⁻¹ to 1 s⁻¹, why do the apparent modulus and strength of bone rise, while toughness does not necessarily rise in step?
6. Fung QLV 把時間函數與非線性彈性反應相乘，生物學與數學上各自假設了甚麼，何時失效？
   Fung QLV multiplies a time function by the nonlinear elastic response; what does it assume biologically and mathematically, and when does it fail?
7. 軟骨為甚麼必須用雙相模型？表層區的膠原方向與潤滑蛋白如何同時影響摩擦和磨損？
   Why must cartilage be modelled as biphasic? How do collagen direction and lubricating proteins in the superficial zone simultaneously affect friction and wear?
8. K 與 G 的正確關係是甚麼？為甚麼「K = G/σ₀」一般不成立，平面應力與平面應變有何差別？
   What is the correct relationship between K and G? Why does K = G/σ₀ generally not hold, and what is the difference between plane stress and plane strain?
9. ACL 移植物應否只匹配原生約 200 N/mm 的結構剛度？長度、截面積、固定方式與預張力如何改變答案？
   Should an ACL graft match only the native structural stiffness of about 200 N/mm? How do length, cross-sectional area, fixation method, and pretension change the answer?
10. 膠原纖維體積分數為 0.6、E_col = 5 GPa、基質 E_gs = 0.5 MPa 時，Voigt 與 Reuss 界限相差多少，說明甚麼？
   When the collagen fibre volume fraction is 0.6, E_col = 5 GPa, and the matrix E_gs = 0.5 MPa, how far apart are the Voigt and Reuss bounds, and what does that show?

## Deep Dive 1 應力、應變與三維本構

中文理解：應力是「力被攤到多少面積」，應變是「長度被拉長了幾分之幾」。English terms 是 normal stress 法向應力、shear stress 剪應力、principal stress 主應力。單位檢查是第一道防線：1 GPa = 1000 MPa = 1000 N/mm²；把 mm 與 m 混用，答案可差一百萬倍。

Understanding in Chinese: stress is how much area a force is spread over, and strain is by what fraction a length is stretched. The English terms are normal stress, shear stress, and principal stress. A unit check is the first line of defence: 1 GPa = 1000 MPa = 1000 N/mm²; mixing mm and m can make the answer wrong by a factor of a million.

基本定義與 Hooke 定律如下，σ 為應力、F 為軸向力、A 為截面積、ε 為應變、ΔL 為伸長、L₀ 為原長、E 為楊氏模量：

The basic definitions and Hooke's law are as follows, where σ is stress, F is axial force, A is cross-sectional area, ε is strain, ΔL is elongation, L₀ is original length, and E is Young's modulus:

$$
\sigma=\frac{F}{A},\qquad \varepsilon=\frac{\Delta L}{L_0},\qquad \sigma=E\varepsilon
$$

**worked example 計算例**：皮質骨試樣 L₀ = 50 mm、直徑 d = 8 mm、拉力 F = 5000 N。截面積 A = π(4 mm)² = 50.3 mm²，故 σ = 5000/50.3 ≈ 99.5 MPa。若 E = 18 GPa = 18000 MPa，ε = 99.5/18000 = 0.00553，即 0.553%，伸長 ΔL = 0.277 mm。這已接近皮質骨拉伸屈服範圍；若同一力改由直徑 4 mm 試樣承受，應力變成四倍，必然先斷裂，說明幾何與材料不可分開談。

**Worked example**: a cortical bone specimen has L₀ = 50 mm, diameter d = 8 mm, and tensile force F = 5000 N. The cross-sectional area is A = π(4 mm)² = 50.3 mm², so σ = 5000/50.3 ≈ 99.5 MPa. If E = 18 GPa = 18000 MPa, then ε = 99.5/18000 = 0.00553, that is 0.553%, and the elongation is ΔL = 0.277 mm. This is already close to the tensile yield range of cortical bone; if the same force were carried by a specimen 4 mm in diameter, the stress would quadruple and it would necessarily fracture first, showing that geometry and material cannot be discussed separately.

各向同性材料的三維關係只需 E 與 ν；骨更接近正交各向異性 orthotropic，完整描述需 9 個獨立彈性常數。剪切與體積模量為：

The three-dimensional relations for an isotropic material need only E and ν; bone is closer to orthotropic, and a complete description requires 9 independent elastic constants. The shear and bulk moduli are:

$$
G=\frac{E}{2(1+\nu)},\qquad K_{bulk}=\frac{E}{3(1-2\nu)}
$$

以 E = 18 GPa、ν = 0.30 估算，G ≈ 6.92 GPa、K_bulk ≈ 15 GPa。這只是各向同性近似；若用於股骨有限元，應標明縱向、橫向與剪切方向，否則扭轉反應會被系統性高估或低估。

Estimating with E = 18 GPa and ν = 0.30 gives G ≈ 6.92 GPa and K_bulk ≈ 15 GPa. This is only an isotropic approximation; if used in a femoral finite-element model, the longitudinal, transverse, and shear directions should be labelled, otherwise the torsional response will be systematically overestimated or underestimated.

**real case 真實案例**：髖關節置換後步行髖反作用力約 2.5–3.5 倍體重。80 kg 人約 2.0–2.7 kN；柄截面積若 300 mm²，平均壓應力只有約 7–9 MPa，但偏心彎曲與柄尖應力集中可把局部應力推至百 MPa 量級。設計者真正要查的是彎矩、截面模量與界面接觸，而非平均壓應力。

**Real case**: after hip replacement, the hip reaction force during walking is about 2.5–3.5 times body weight. For an 80 kg person this is about 2.0–2.7 kN; if the stem cross-sectional area is 300 mm², the mean compressive stress is only about 7–9 MPa, but eccentric bending and stress concentration at the stem tip can push local stress into the hundreds of MPa. What the designer truly needs to check is the bending moment, section modulus, and interface contact, not the mean compressive stress.

```mermaid
flowchart TD
    A[外力與力矩] --> B[截面幾何]
    B --> C[應力張量]
    C --> D[主應力與主應變]
    D --> E[材料方向]
    E --> F[屈服或損傷判據]
    F --> G[設計修改]
    G --> B
```

## Deep Dive 2 黏彈性：Maxwell、Kelvin–Voigt 與標準線性固體

中文理解：蠕變 creep 是「壓住不放，愈壓愈沉」；應力鬆弛 stress relaxation 是「拉到固定長度，拉力慢慢變小」。兩者是同一時間依賴性的兩種實驗，不是兩種互斥材料性質。

Understanding in Chinese: creep is pressing and holding while the material sinks further and further; stress relaxation is stretching to a fixed length while the pulling force gradually decreases. The two are two experiments on the same time dependence, not two mutually exclusive material properties.

Maxwell 串聯模型中應力相同、應變相加；η 為黏度、τ = η/E 為鬆弛時間、σ₀ 為階躍應力、ε₀ 為階躍應變：

In the Maxwell series model the stress is the same and the strains add; η is viscosity, τ = η/E is the relaxation time, σ₀ is the step stress, and ε₀ is the step strain:

$$
\dot{\varepsilon}=\frac{\dot{\sigma}}{E}+\frac{\sigma}{\eta},\qquad
\varepsilon(t)=\frac{\sigma_0}{E}+\frac{\sigma_0 t}{\eta},\qquad
\sigma(t)=\sigma_0 e^{-t/\tau}
$$

Kelvin–Voigt 並聯模型中應變相同、應力相加，蠕變有界但瞬時應變為零：

In the Kelvin–Voigt parallel model the strain is the same and the stresses add; creep is bounded but the instantaneous strain is zero:

$$
\sigma=E\varepsilon+\eta\dot{\varepsilon},\qquad
\varepsilon(t)=\frac{\sigma_0}{E}\left(1-e^{-t/\tau}\right)
$$

**worked example 計算例**：Kelvin–Voigt 元件 E = 1 GPa、η = 10 GPa·s、σ₀ = 10 MPa，則 τ = 10 s，平衡應變為 1%。t = 1 s 時 ε ≈ 0.095%，t = 10 s 時約 0.632%，t = 30 s 時約 0.950%。若改用 Maxwell 模型，t = 30 s 時蠕變項 σ₀t/η = 3%，加上瞬時 1% 共 4%，且永不停止；這適合流體式鬆弛，不適合有平衡形狀的肌腱。

**Worked example**: a Kelvin–Voigt element has E = 1 GPa, η = 10 GPa·s, and σ₀ = 10 MPa, so τ = 10 s and the equilibrium strain is 1%. At t = 1 s, ε ≈ 0.095%; at t = 10 s, about 0.632%; and at t = 30 s, about 0.950%. With a Maxwell model instead, at t = 30 s the creep term σ₀t/η = 3%, which with the instantaneous 1% gives 4% in total and never stops; that suits fluid-like relaxation, not a tendon with an equilibrium shape.

標準線性固體把瞬時彈簧與 Kelvin 臂並聯或串聯組合，可同時給出瞬時應變、延遲蠕變與非零平衡模量。Prony series 以多個 τ 描述寬頻譜：E(t) = E_∞ + ΣE_i e^(−t/τ_i)。參數必須由同一水合、溫度與應變水平的實驗擬合；把乾骨參數套到 37°C 生理鹽水中的軟骨，是常見錯誤。

The standard linear solid combines an instantaneous spring with a Kelvin arm in parallel or in series, giving instantaneous strain, delayed creep, and a nonzero equilibrium modulus at the same time. A Prony series describes a broad spectrum with multiple τ values: E(t) = E_∞ + ΣE_i e^(−t/τ_i). Parameters must be fitted from experiments at the same hydration, temperature, and strain level; applying dry-bone parameters to cartilage in physiological saline at 37°C is a common error.

**real case 真實案例**：脊柱融合器若用未增強 PEEK，E 約 3–4 GPa，長期壓縮蠕變與終板沉降 subsidence 會令椎間高度流失。碳纖維增強可提高模量與抗蠕變，但同時改變影像偽影與應力分配；選材要看數月尺度的變形，而非出廠當日的靜態強度。

**Real case**: if a spinal fusion cage uses unreinforced PEEK, with E of about 3–4 GPa, long-term compressive creep and endplate subsidence will cause loss of intervertebral height. Carbon-fibre reinforcement can raise the modulus and creep resistance, but it also changes imaging artefacts and stress distribution; material selection must consider deformation over months, not static strength on the day of manufacture.

```mermaid
sequenceDiagram
    participant L as 載荷
    participant S as 彈簧
    participant D as 黏壺
    participant T as 組織反應
    L->>S: 階躍應力
    S->>T: 瞬時應變
    L->>D: 持續應力
    D->>T: 延遲蠕變
    L->>T: 卸載
    T->>T: 部分回復與滯後
```

## Deep Dive 3 骨的層次結構、密度與重塑

中文理解：骨不是均勻陶瓷，也不是均勻蛋白質，而是羥基磷灰石 hydroxyapatite 提供剛度與抗壓、I 型膠原 collagen type I 提供韌性與抗拉的納米複合材料。按重量計皮質骨約 65% 礦物、約 25% 有機物、約 10% 水；按體積計比例不同，引用時必須說明基準。原筆記把礦物寫成 35–45% 重量是錯誤的，應予修正。

Understanding in Chinese: bone is neither a uniform ceramic nor a uniform protein, but a nanocomposite in which hydroxyapatite provides stiffness and compressive resistance while collagen type I provides toughness and tensile resistance. By weight, cortical bone is about 65% mineral, about 25% organic matter, and about 10% water; the proportions differ by volume, so the basis must be stated when quoting them. The original notes wrote mineral as 35–45% by weight, which is wrong and should be corrected.

Gibson 1988 與 Ashby 的多孔固體框架可用表觀密度 ρ* 估算小樑骨模量；ρ_s 為骨組織本身密度、n 常約 2–3、C 為依結構與方向而變的係數：

The porous-solid framework of Gibson (1988) and Ashby can estimate trabecular bone modulus from the apparent density ρ*; ρ_s is the density of bone tissue itself, n is commonly about 2–3, and C is a coefficient that varies with structure and direction:

$$
E = C\left(\frac{\rho^*}{\rho_s}\right)^n
$$

**worked example 計算例**：取教學用關係 E ≈ 3.39 GPa × (ρ*/1.9)²，ρ* = 0.30 g/cm³ 時 E ≈ 3.39 × 0.0249 ≈ 0.085 GPa，即 85 MPa。若密度降至 0.20 g/cm³，E 降至約 38 MPa；密度只跌三分之一，模量跌超過一半。這解釋了椎體在骨質疏鬆時為何對日常彎腰載荷如此敏感，也提醒經驗式係數不可跨部位亂套。

**Worked example**: using the teaching relation E ≈ 3.39 GPa × (ρ*/1.9)², when ρ* = 0.30 g/cm³, E ≈ 3.39 × 0.0249 ≈ 0.085 GPa, that is 85 MPa. If the density falls to 0.20 g/cm³, E falls to about 38 MPa; the density drops by only one third while the modulus drops by more than half. This explains why a vertebral body in osteoporosis is so sensitive to everyday bending loads, and it also warns that empirical coefficients must not be transferred carelessly between anatomical sites.

Frost 1987 的 mechanostat 把應變環境與重塑聯繫起來：過低應變偏向吸收，日常範圍維持平衡，較高但未損傷的應變刺激形成，過高則微損傷累積。常用教學閾值約為數百至千餘 microstrain，但不是跨年齡、部位與荷爾蒙狀態的普適常數。

The mechanostat of Frost (1987) links the strain environment to remodelling: excessively low strain favours resorption, the everyday range maintains balance, higher but non-damaging strain stimulates formation, and excessive strain accumulates microdamage. Common teaching thresholds are on the order of hundreds to over a thousand microstrain, but they are not universal constants across age, site, and hormonal status.

**real case 真實案例**：椎體成形術注入 PMMA 骨水泥，E 約 2–3 GPa，可即時穩定骨折椎體；但水泥團與周邊小樑骨剛度差異會改變載荷路徑，鄰近椎體骨折風險需要臨床證據評估，不能只憑「變硬了」宣稱全面有益。

**Real case**: vertebroplasty injects PMMA bone cement, with E of about 2–3 GPa, which can stabilise a fractured vertebral body immediately; but the stiffness difference between the cement mass and the surrounding trabecular bone changes the load path, and the risk of adjacent vertebral fracture needs assessment from clinical evidence rather than a claim of overall benefit merely because it became stiffer.

```mermaid
mindmap
  root((骨力學))
    納米尺度
      膠原纖維
      羥基磷灰石
    微米尺度
      骨板
      骨單位
    毫米尺度
      皮質骨
      小樑骨
    器官尺度
      幾何形狀
      載荷方向
    活體反應
      重塑
      微損傷修復
```

## Deep Dive 4 應變能、斷裂與疲勞

中文理解：韌性 toughness 是斷裂前吸收的能量，強度 strength 是能承受的應力，剛度 stiffness 是變形阻力；三者經常被混用，卻可朝相反方向變化。礦化增加通常提高剛度與強度，但過度礦化或膠原老化可降低韌性。

Understanding in Chinese: toughness is the energy absorbed before fracture, strength is the stress that can be borne, and stiffness is resistance to deformation; the three are often conflated yet can change in opposite directions. Increased mineralisation usually raises stiffness and strength, but excessive mineralisation or collagen ageing can reduce toughness.

線性彈性應變能密度 u 與裂紋能量釋放率 G、應力強度因子 K 的關係如下；a 為裂紋長度、Y 為幾何因子、E' 依平面應力或平面應變而定：

The relations among linear elastic strain energy density u, crack energy release rate G, and stress intensity factor K are as follows; a is crack length, Y is a geometry factor, and E' depends on plane stress or plane strain:

$$
u=\frac{1}{2}\sigma\varepsilon=\frac{\sigma^2}{2E},\qquad
K_I=Y\sigma\sqrt{\pi a},\qquad
G=\frac{K_I^2}{E'}
$$

**worked example 計算例**：表面裂紋 a = 2 mm、遠場拉應力 σ = 50 MPa、Y = 1.0，則 K = 50√(π×0.002) ≈ 3.96 MPa√m。若 K_IC = 5 MPa√m，靜態安全係數只有 1.26；考慮跌倒衝擊、裂紋方向與疲勞擴展，這並不寬裕。若裂紋長至 4 mm，K 升至約 5.6 MPa√m，已越過臨界值。

**Worked example**: for a surface crack a = 2 mm, far-field tensile stress σ = 50 MPa, and Y = 1.0, K = 50√(π×0.002) ≈ 3.96 MPa√m. If K_IC = 5 MPa√m, the static safety factor is only 1.26; allowing for fall impact, crack direction, and fatigue growth, this is not generous. If the crack grows to 4 mm, K rises to about 5.6 MPa√m, already beyond the critical value.

Paris 1963 疲勞律 da/dN = C(ΔK)^m 中，N 為循環數，C 與 m 必須連同單位、應力比與環境一起報告。骨的裂紋還會被骨單位邊界偏折、被膠原纖維橋接，並在活體內被重塑修復；因此體外疲勞曲線不能直接當作體內壽命。

In the Paris (1963) fatigue law da/dN = C(ΔK)^m, N is the number of cycles, and C and m must be reported together with units, stress ratio, and environment. Cracks in bone are also deflected by osteon boundaries, bridged by collagen fibres, and repaired by remodelling in vivo; an in vitro fatigue curve therefore cannot be taken directly as in vivo life.

**real case 真實案例**：老年股骨頸骨折常在跌倒的側向衝擊下發生，拉伸側皮質薄、骨小樑流失與既有微裂紋共同降低容錯。髖部保護器與防跌倒訓練降低的是衝擊能量與載荷方向，與提高 BMD 的藥物作用在不同環節，兩者互補而非互相替代。

**Real case**: femoral neck fracture in older adults often occurs under the lateral impact of a fall, where thin tensile-side cortex, trabecular loss, and pre-existing microcracks jointly reduce tolerance. Hip protectors and fall-prevention training reduce impact energy and alter load direction, acting at a different link from drugs that raise BMD; the two complement rather than replace each other.

```mermaid
stateDiagram-v2
    [*] --> 完整組織
    完整組織 --> 微裂紋: 循環載荷
    微裂紋 --> 穩定擴展: K低於臨界值
    微裂紋 --> 修復重塑: 生理應變
    修復重塑 --> 完整組織
    穩定擴展 --> 失穩斷裂: K達到臨界值
    失穩斷裂 --> [*]
```

## Deep Dive 5 肌腱、韌帶與軟骨的非線性力學

中文理解：肌腱的 toe region 不是「材料壞了」，而是波浪狀膠原逐漸拉直；linear region 才是纖維真正承載；yield 後微纖維滑移與損傷開始。韌帶纖維方向較分散，插入骨的界面有纖維軟骨過渡，令剛度逐步變化，減少應力集中。

Understanding in Chinese: the tendon toe region does not mean the material is damaged; it is the gradual straightening of wavy collagen. The linear region is where fibres truly bear load, and after yield, microfibril sliding and damage begin. Ligament fibres are more dispersed in direction, and the interface inserting into bone has a fibrocartilage transition that changes stiffness gradually and reduces stress concentration.

一個教學用指數模型可描述應變硬化；A、B 為擬合常數，必須註明應變範圍，不可外推至斷裂後：

A teaching exponential model can describe strain hardening; A and B are fitting constants, the strain range must be stated, and the model must not be extrapolated beyond rupture:

$$
\sigma=A\left(e^{B\varepsilon}-1\right),\qquad
E_{tan}=\frac{d\sigma}{d\varepsilon}=ABe^{B\varepsilon}
$$

**worked example 計算例**：肌腱截面積 50 mm²、線性段 E = 0.8 GPa、長度 100 mm，結構剛度 k = EA/L = 800×50/100 = 400 N/mm。受 1000 N 拉力時伸長約 2.5 mm，應變 2.5%，應力 20 MPa。若長度減半而材料相同，k 變成 800 N/mm；所以比較移植物時必須區分材料模量 E 與結構剛度 k。

**Worked example**: a tendon has cross-sectional area 50 mm², linear-region E = 0.8 GPa, and length 100 mm, so its structural stiffness is k = EA/L = 800×50/100 = 400 N/mm. Under a tensile force of 1000 N it elongates by about 2.5 mm, with strain 2.5% and stress 20 MPa. If the length is halved with the same material, k becomes 800 N/mm; comparing grafts therefore requires distinguishing material modulus E from structural stiffness k.

軟骨雙相模型中，總應力由固體基質應力與液體壓力共同承擔；滲透率 permeability 低令液體在快速載荷下被困住並承載，慢速載荷下液體流出、固體基質變形增加。表層膠原平行於關節面，抵抗剪切與磨損；中層較隨機；深層近乎垂直並錨定於鈣化軟骨。蛋白聚糖的固定負電荷吸水膨脹，膠原網絡則約束膨脹，兩者平衡決定壓縮行為。

In the biphasic model of cartilage, total stress is carried jointly by solid-matrix stress and fluid pressure; low permeability traps fluid under rapid loading so that it bears load, while under slow loading fluid flows out and solid-matrix deformation increases. Superficial collagen runs parallel to the articular surface and resists shear and wear; the middle layer is more random; the deep layer is nearly perpendicular and anchored to calcified cartilage. The fixed negative charges of proteoglycans draw in water and swell, while the collagen network restrains swelling, and the balance between the two determines compressive behaviour.

**real case 真實案例**：ACL 重建若移植物過鬆，脛骨前移與旋轉不穩持續；過緊或隧道位置不良則限制伸展、提高接觸壓力。手術目標是恢復運動學與載荷分配，而非把移植物拉到最大張力。復康載荷亦要配合移植物血管化與重塑時間，不能只按靜態拉斷力排程。

**Real case**: if an ACL reconstruction graft is too lax, anterior tibial translation and rotational instability persist; if it is too tight or the tunnel position is poor, extension is restricted and contact pressure rises. The surgical goal is to restore kinematics and load sharing, not to pull the graft to maximum tension. Rehabilitation loading must also match graft revascularisation and remodelling time, and cannot be scheduled from static rupture force alone.

```mermaid
classDiagram
    class 軟組織 {
        +膠原方向
        +含水量
        +鬆弛時間
        +非線性模量
    }
    class 肌腱 {
        +纖維募集
        +結構剛度
    }
    class 韌帶 {
        +多方向纖維
        +骨插入界面
    }
    class 軟骨 {
        +蛋白聚糖
        +間質液壓力
        +滲透率
    }
    軟組織 <|-- 肌腱
    軟組織 <|-- 韌帶
    軟組織 <|-- 軟骨
```

## 深度問題詳解

### 詳解 1 皮質骨各向異性的來源

骨單位 osteon 與膠原纖維大致沿長骨縱軸排列，羥基磷灰石晶體亦有擇優取向；縱向拉伸時纖維與礦物共同承載，橫向則更多依賴較弱的界面與骨板間結合。因此縱向 E 約 17–20 GPa、橫向約 10–12 GPa，橫向強度亦較低。設計含義是：螺釘、鋼板與有限元材料軸必須對準解剖方向；把骨當各向同性 18 GPa 會高估橫向與扭轉剛度。數量級檢查：若橫向應力 50 MPa、E = 10 GPa，應變為 0.5%；誤用 18 GPa 只得 0.28%，誤差接近一半。

Osteons and collagen fibres are arranged roughly along the long axis of a long bone, and hydroxyapatite crystals also have preferred orientation; in longitudinal tension fibres and mineral bear load together, whereas transversely the load depends more on weaker interfaces and bonding between lamellae. Hence longitudinal E is about 17–20 GPa and transverse E about 10–12 GPa, with lower transverse strength as well. The design implication is that screws, plates, and finite-element material axes must align with the anatomical direction; treating bone as isotropic at 18 GPa overestimates transverse and torsional stiffness. Order-of-magnitude check: at a transverse stress of 50 MPa with E = 10 GPa, strain is 0.5%; wrongly using 18 GPa gives only 0.28%, an error of nearly half.

### 詳解 2 標準線性固體如何修正 Kelvin–Voigt

Kelvin–Voigt 中黏壺與彈簧並聯，階躍應力下黏壺阻止瞬時變形，故 ε(0+) = 0。標準線性固體加入可瞬時伸長的彈簧，階躍應力下先有 ε(0+) = σ₀/E_instant，之後延遲臂蠕變至平衡應變；階躍應變下應力由瞬時高值鬆弛至非零平台。代價是多一個參數，且瞬時、延遲與平衡模量需由蠕變和鬆弛兩類實驗共同辨識。例：σ₀ = 10 MPa、瞬時模量 2 GPa、平衡模量 1 GPa，則瞬時應變 0.5%、長期 1.0%，比 Kelvin–Voigt 的 0% 起點合理。

In Kelvin–Voigt, the dashpot is in parallel with the spring, so under a step stress the dashpot prevents instantaneous deformation and ε(0+) = 0. The standard linear solid adds a spring that can extend instantaneously: under a step stress there is first ε(0+) = σ₀/E_instant, after which the delayed arm creeps to the equilibrium strain; under a step strain, stress relaxes from an instantaneous high value to a nonzero plateau. The cost is one more parameter, and the instantaneous, delayed, and equilibrium moduli must be identified jointly from both creep and relaxation experiments. Example: with σ₀ = 10 MPa, instantaneous modulus 2 GPa, and equilibrium modulus 1 GPa, the instantaneous strain is 0.5% and the long-term strain 1.0%, which is more reasonable than the Kelvin–Voigt starting point of 0%.

### 詳解 3 應力遮蔽的載荷分配

把柄與骨近似看成並聯彈簧，總載荷按軸向剛度 EA 分配。鈦柄 E = 110 GPa、A = 300 mm²，EA = 33 MN；周邊骨 E = 18 GPa、有效 A = 600 mm²，EA = 10.8 MN。骨只分到約 10.8/(33+10.8) = 25% 載荷，遠低於完整股骨。若骨應變長期低於維持範圍，破骨吸收多於形成，近端皮質變薄，界面微動與鬆動風險上升。多孔或較細、錐形設計降低有效 EA，可把更多應變還給骨，但必須同時滿足疲勞與初期穩定。

Approximating the stem and bone as springs in parallel, total load is shared according to axial stiffness EA. A titanium stem with E = 110 GPa and A = 300 mm² has EA = 33 MN; the surrounding bone with E = 18 GPa and effective A = 600 mm² has EA = 10.8 MN. The bone receives only about 10.8/(33+10.8) = 25% of the load, far below an intact femur. If bone strain stays below the maintenance range for a long time, osteoclastic resorption exceeds formation, the proximal cortex thins, and the risks of interface micromotion and loosening rise. Porous, thinner, or tapered designs reduce effective EA and return more strain to bone, but must simultaneously satisfy fatigue and early stability.

### 詳解 4 小樑骨密度、模量與椎體強度

用教學式 E ≈ 3.39(ρ*/1.9)² GPa，ρ* = 0.30 g/cm³ 得 E ≈ 0.085 GPa。若椎體有效截面積 1000 mm²、軸向載荷 2000 N，平均應力 2 MPa，應變約 2/85 = 2.35%，已接近小樑骨屈服應變量級；再加彎腰彎矩，前柱應力更高。這說明骨質疏鬆椎體可在無重大外傷下壓縮骨折。經驗式只作數量級估算，實際強度還受皮質殼、終板、小樑方向與載荷速率影響。

Using the teaching formula E ≈ 3.39(ρ*/1.9)² GPa, ρ* = 0.30 g/cm³ gives E ≈ 0.085 GPa. If a vertebral body has an effective cross-sectional area of 1000 mm² and an axial load of 2000 N, the mean stress is 2 MPa and the strain is about 2/85 = 2.35%, already close to the order of trabecular yield strain; adding the bending moment from stooping raises anterior-column stress further. This shows why an osteoporotic vertebral body can sustain a compression fracture without major trauma. The empirical formula is only an order-of-magnitude estimate; actual strength is also affected by the cortical shell, endplates, trabecular direction, and loading rate.

### 詳解 5 載荷速率與骨的表觀性質

速率升高時，膠原黏性滑移與孔隙液體流動來不及發生，材料顯得更硬、更強；文獻中模量與強度可隨應變率每十倍增加數個至十餘個百分點，跨三個數量級可達數十個百分點。可是高速下微裂紋來不及偏折與橋接，變形更局部化，斷裂應變與能量吸收未必上升，甚至下降。跌倒衝擊因此同時有「強度上升」與「韌性下降」兩面；用慢速壓縮試驗預測跌倒骨折，必須交代速率修正與不確定性。

As rate rises, viscous sliding of collagen and flow of pore fluid have no time to occur, so the material appears stiffer and stronger; in the literature, modulus and strength can increase by a few to more than ten percent for each tenfold increase in strain rate, reaching tens of percent across three orders of magnitude. At high speed, however, microcracks have less opportunity to deflect and bridge, deformation becomes more localised, and fracture strain and energy absorption do not necessarily rise and may even fall. A fall impact therefore has both rising strength and falling toughness; using a slow compression test to predict fall fracture requires stating the rate correction and its uncertainty.

### 詳解 6 QLV 分離假設的意義與失效

Fung 1967 的 QLV 假設：組織的非線性瞬時彈性反應 σ^e(ε) 與歸一化鬆弛函數 G(t) 可分離，歷史效應以卷積積分表示。生物學上，它近似表示膠原網絡決定應變非線性，基質黏性與液體流動決定時間尺度。數學好處是只需一條彈性曲線加一條鬆弛曲線。失效情況包括大應變下鬆弛譜隨應變改變、纖維損傷、主動肌肉收縮與明顯各向異性；此時要用非線性黏彈性或纖維增強模型，並以多應變水平實驗驗證。

The QLV of Fung (1967) assumes that the nonlinear instantaneous elastic response σ^e(ε) of tissue and a normalised relaxation function G(t) are separable, with history effects expressed as a convolution integral. Biologically, it approximates the collagen network as determining strain nonlinearity and matrix viscosity and fluid flow as determining the time scale. Its mathematical advantage is that only one elastic curve and one relaxation curve are needed. Failure cases include a relaxation spectrum that changes with strain at large strain, fibre damage, active muscle contraction, and marked anisotropy; a nonlinear viscoelastic or fibre-reinforced model is then required, validated by experiments at multiple strain levels.

### 詳解 7 軟骨雙相承載與表層潤滑

軟骨受壓時，間質液因滲透率低而產生壓力，初期可承擔大部分載荷；液體慢慢流出後，膠原–蛋白聚糖固體基質承擔更多，組織蠕變至平衡。卸載後固定電荷的滲透壓把水吸回，厚度回復。表層膠原平行於表面，抵抗滑動剪切；lubricin 等表面分子降低邊界摩擦。表層一旦磨損，摩擦與剪切上升，液體加壓更難維持，形成退化正反饋。雙相模型因此同時解釋承載、蠕變、回復與潤滑，單一彈性 E 做不到。

When cartilage is compressed, interstitial fluid generates pressure because permeability is low and can initially carry most of the load; as fluid slowly flows out, the collagen–proteoglycan solid matrix carries more and the tissue creeps to equilibrium. After unloading, the osmotic pressure of fixed charges draws water back in and thickness recovers. Superficial collagen runs parallel to the surface and resists sliding shear; surface molecules such as lubricin reduce boundary friction. Once the superficial layer wears, friction and shear rise, fluid pressurisation becomes harder to maintain, and a degenerative positive feedback forms. The biphasic model thus explains load bearing, creep, recovery, and lubrication together, which a single elastic E cannot do.

### 詳解 8 K 與 G 的正確關係

正確關係是 G = K_I²/E'，平面應力 E' = E，平面應變 E' = E/(1−ν²)。單位檢查：K 的單位 MPa√m，平方除以 MPa 得 MPa·m = N/m = J/m²，正是 G 的單位。K = G/σ₀ 的單位為 (N/m)/(N/m²) = m，不可能是 MPa√m，所以一般不成立。數值例：K = 4 MPa√m、E = 18 GPa，平面應力 G = 16/18000 MPa·m ≈ 889 J/m²；平面應變 ν = 0.3 時 E' ≈ 19.8 GPa，G ≈ 808 J/m²。

The correct relationship is G = K_I²/E', with E' = E in plane stress and E' = E/(1−ν²) in plane strain. Unit check: K has units MPa√m, and its square divided by MPa gives MPa·m = N/m = J/m², exactly the units of G. The units of K = G/σ₀ would be (N/m)/(N/m²) = m, which cannot be MPa√m, so it generally does not hold. Numerical example: with K = 4 MPa√m and E = 18 GPa, plane-stress G = 16/18000 MPa·m ≈ 889 J/m²; in plane strain with ν = 0.3, E' ≈ 19.8 GPa and G ≈ 808 J/m².

### 詳解 9 ACL 移植物剛度匹配

原生 ACL 結構剛度常引述約 200 N/mm，但這是特定長度、截面積、應變範圍與測試條件下的結構量，不是材料常數。移植物 k = EA/L：若 E = 0.6 GPa、A = 40 mm²、L = 120 mm，k = 200 N/mm；若有效長度只有 60 mm，同一移植物 k = 400 N/mm。固定方式的滑移、隧道位置、預張力與膝屈角都會改變功能剛度。設計目標應是恢復脛骨前移與旋轉穩定，同時避免過度約束；只追逐 200 N/mm 而不報告長度與固定，是不完整的工程規格。

The native ACL structural stiffness is often quoted as about 200 N/mm, but that is a structural quantity for a particular length, cross-sectional area, strain range, and test condition, not a material constant. For a graft, k = EA/L: if E = 0.6 GPa, A = 40 mm², and L = 120 mm, then k = 200 N/mm; if the effective length is only 60 mm, the same graft has k = 400 N/mm. Fixation slippage, tunnel position, pretension, and knee flexion angle all change functional stiffness. The design goal should be to restore anterior tibial translation and rotational stability while avoiding overconstraint; chasing 200 N/mm alone without reporting length and fixation is an incomplete engineering specification.

### 詳解 10 複合材料上下界

Voigt 等應變上界：E_V = 0.6×5000 + 0.4×0.5 ≈ 3000 MPa，即 3.0 GPa。Reuss 等應力下界：1/E_R = 0.6/5000 + 0.4/0.5 ≈ 0.80012 MPa⁻¹，故 E_R ≈ 1.25 MPa。兩界相差約 2400 倍，說明纖維是否沿載荷方向連續承載，比體積分數本身更關鍵。肌腱縱向接近纖維主導，橫向接近基質主導；這正是各向異性的數學來源。纖維直徑 100 nm 本身不直接進入簡單混合律，界面剪切傳遞與纖維長度才決定效率。

The Voigt equal-strain upper bound is E_V = 0.6×5000 + 0.4×0.5 ≈ 3000 MPa, that is 3.0 GPa. The Reuss equal-stress lower bound is 1/E_R = 0.6/5000 + 0.4/0.5 ≈ 0.80012 MPa⁻¹, so E_R ≈ 1.25 MPa. The two bounds differ by about 2400 times, showing that whether fibres bear load continuously along the loading direction matters more than volume fraction itself. Tendon longitudinally approaches fibre domination and transversely approaches matrix domination; this is precisely the mathematical origin of anisotropy. A fibre diameter of 100 nm does not itself enter the simple rule of mixtures directly; interfacial shear transfer and fibre length determine efficiency.

## 圖解總覽：由載荷到臨床決策

```mermaid
graph LR
    A[生理載荷] --> B[幾何與方向]
    B --> C[應力應變]
    C --> D[本構模型]
    D --> E[時間反應]
    E --> F[損傷判據]
    F --> G[臨床決策]
    G --> H[復康與追蹤]
    H --> A
```

## 本週檢查清單與總結

- 每次計算先寫單位：MPa = N/mm²，GPa = 1000 N/mm²，應變無因次。
   Write the units first in every calculation: MPa = N/mm², GPa = 1000 N/mm², and strain is dimensionless.
- 區分材料性質 E、σ_y、K_IC 與結構性質 k、截面模量、疲勞壽命。
   Distinguish material properties E, σ_y, and K_IC from structural properties k, section modulus, and fatigue life.
- 報告骨性質時交代方向、密度、水合、溫度與應變率；報告軟組織時交代應變範圍與時間。
   When reporting bone properties, state direction, density, hydration, temperature, and strain rate; when reporting soft tissue, state strain range and time.
- 金屬植入物可用 von Mises 查屈服，周邊骨還要查主應變、應力遮蔽與重塑。
   For a metal implant, von Mises stress can be used to check yielding; for the surrounding bone, also check principal strain, stress shielding, and remodelling.
- 裂紋問題用 K、G 與 Paris 律，不要用完整試樣的極限強度代替。
   For crack problems use K, G, and the Paris law; do not substitute the ultimate strength of an intact specimen.
- 軟骨與椎間盤要用雙相或黏彈性思維，解釋液體壓力、蠕變與回復。
   For cartilage and intervertebral disc, use biphasic or viscoelastic thinking to explain fluid pressure, creep, and recovery.
- 所有經驗式都標明適用部位與不確定範圍；數量級正確比小數點後三位更重要。
   Label every empirical formula with its applicable site and uncertainty range; getting the order of magnitude right matters more than three decimal places.

**一句總結**：生物力學不是把人體當成一台鋼製機器，而是把力學語言用在會生長、會修復、含水且有方向的活材料上；應力–應變給出語言，黏彈性給出時間，斷裂力學給出失效邊界，層次結構則解釋為甚麼同一塊骨、同一條肌腱在不同方向與速率下像完全不同的材料。

**One-sentence summary**: biomechanics is not treating the human body as a steel machine, but applying the language of mechanics to living materials that grow, repair, contain water, and have direction; stress–strain provides the language, viscoelasticity provides time, fracture mechanics provides the failure boundary, and hierarchical structure explains why the same bone and the same tendon behave like completely different materials in different directions and at different rates.
