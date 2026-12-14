# Week 15 Code Lab — Biomaterials (Structure and Properties)
## Python Computational Biomaterials Lab — BMED3600 生物材料計算實驗

> **Dependencies 依賴**: `numpy`, `scipy`, `matplotlib`, `pandas`, `seaborn`
> **Dependencies**: `numpy`, `scipy`, `matplotlib`, `pandas`, `seaborn`.
> **Estimated time 預計時間**: 3–4 hours 小時
> **Estimated time**: 3–4 hours.
> **Learning goal 學習目標**: Analyse material properties 分析材料性質、model polymer degradation kinetics 模擬聚合物降解動力學、corrosion and wear analysis 腐蝕與磨損分析、surface energy 表面能計算。
> **Learning goal**: Analyse material properties, model polymer degradation kinetics, carry out corrosion and wear analysis, and calculate surface energy.
> **安全說明**: 本文件所有 Python 都是教學片段，請在自己環境逐段理解後執行；不要直接執行來源倉庫的任何腳本或建置指令。
> **Safety note**: All the Python in this document consists of teaching snippets; understand each section and run it in your own environment. Do not directly run any script or build command from the source repository.

生物材料學的核心困難不是「找最強的材料」，而是同時滿足互相衝突的約束：承重植入物要夠硬又不能太硬，否則遮蔽骨骼應力；關節面要耐磨又不能產生引發骨溶解的微粒；可降解支架要在組織長好之前保持強度，之後又要及時消失；表面要讓蛋白質正確吸附、讓目標細胞貼附，卻不要引發過度纖維包囊。程式的價值，是把這些定性口號變成可計算、可比較、可證偽的數字：模量比、半衰期、接觸角、磨損體積、腐蝕穿透深度。本實驗保留原有四個練習——材料性質比較、聚合物降解、表面能與接觸角、關節磨損——並修正原稿三處明顯錯誤：降解圖的力學失效線單位（應為 10 kDa 而非 10000）、磨損載荷（70 kg 人體三倍體重約 2.1 kN 而非 21 kN）、表面侵蝕速率量級。理解修正本身就是學習：單位檢查往往比模型本身更能救命。

The core difficulty of biomaterials science is not “finding the strongest material”, but simultaneously satisfying mutually conflicting constraints: a load-bearing implant must be stiff enough yet not too stiff, otherwise it shields the bone from stress; an articulating surface must resist wear yet must not generate particles that trigger osteolysis; a degradable scaffold must retain its strength until the tissue has grown in, and then disappear in good time; a surface must let proteins adsorb correctly and let target cells attach, yet must not provoke excessive fibrous encapsulation. The value of code is that it turns these qualitative slogans into numbers that can be calculated, compared and falsified: modulus ratios, half-lives, contact angles, wear volumes and corrosion penetration depths. This lab keeps the original four exercises — comparison of material properties, polymer degradation, surface energy and contact angle, and joint wear — and corrects three obvious errors in the original draft: the unit of the mechanical failure line in the degradation plot (it should be 10 kDa, not 10000), the wear load (three times the body weight of a 70 kg person is about 2.1 kN, not 21 kN), and the order of magnitude of the surface erosion rate. Understanding the corrections is itself learning: checking units often saves lives more than the model itself.

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 楊氏模量 | Young's modulus, E | 剛度，應力遮蔽的來源 |
| 屈服強度 | yield strength, σ_y | 永久變形的起點 |
| 應力遮蔽 | stress shielding | 植入物太硬，骨骼卸載而萎縮 |
| 本體侵蝕 | bulk erosion | 水滲入整體，分子量先跌 |
| 表面侵蝕 | surface erosion | 只在表面逐層消失 |
| 自催化 | autocatalysis | 酸性降解產物加速水解 |
| 數均分子量 | number-average molecular weight, Mn | 強度維持的指標 |
| 接觸角 | contact angle, θ | 親水／疏水的量度 |
| 表面能 | surface energy, γ | 分散與極性分量 |
| 磨損係數 | wear coefficient, k | Archard 方程的核心 |
| 骨溶解 | osteolysis | 磨損微粒引發的骨吸收 |
| 點蝕 | pitting corrosion | 局部腐蝕，比均勻腐蝕危險 |
| 鈍化膜 | passive film | TiO2 等氧化層保護金屬 |
| 生物活性玻璃 | bioactive glass | 與骨形成化學鍵結 |
| 異物反應 | foreign body reaction | 巨噬細胞與纖維包囊 |

## 5 個核心心智模型

### 模型 1：材料選擇是約束優化，不是排行榜（Ashby 2011）
- **機制 mechanism**：Ashby 2011 的材料選擇法把設計要求寫成性能指數 performance index，例如輕而硬的拉桿用 E/ρ，輕而強的拉桿用 σ_y/ρ；先以約束 constraint 篩走不合格者，再以指數排序。
  **Mechanism**: Ashby's (2011) materials selection method writes design requirements as a performance index; for example, a light, stiff tie rod uses E/ρ and a light, strong tie rod uses σ_y/ρ. Candidates that fail a constraint are screened out first, and the rest are then ranked by the index.
- **BME 應用**：髖關節柄要在疲勞強度、模量匹配、腐蝕、磨損四個約束下選材，單看 σ_y 會選到模量 210 GPa 的 CoCrMo，卻帶來最嚴重的應力遮蔽。
  **BME application**: A hip stem must be selected under four constraints — fatigue strength, modulus matching, corrosion and wear. Looking only at σ_y would select CoCrMo, with a modulus of 210 GPa, but that brings the most severe stress shielding.
- **具體數字**：皮質骨 E≈18 GPa；Ti-6Al-4V 110 GPa（約 6.1 倍）、SS316L 190 GPa（10.6 倍）、CoCrMo 210 GPa（11.7 倍）。比剛度 E/ρ：Ti 合金約 24.8、SS316L 約 23.8、Al2O3 約 95（單位 MPa·m³/kg 量級），陶瓷在指數上勝出卻脆。
  **Concrete numbers**: Cortical bone has E≈18 GPa; Ti-6Al-4V 110 GPa (about 6.1 times), SS316L 190 GPa (10.6 times) and CoCrMo 210 GPa (11.7 times). Specific stiffness E/ρ: titanium alloy about 24.8, SS316L about 23.8 and Al2O3 about 95 (in units of the order of MPa·m³/kg); the ceramic wins on the index but is brittle.

### 模型 2：應力遮蔽是並聯彈簧的載荷分配（Huiskes 1987）
- **機制**：Huiskes 1987 等人的有限元研究把骨與植入物視為並聯承載，載荷按剛度比例分配；Wolff 1892 的骨重塑定律再把卸載翻譯成骨吸收。
  **Mechanism**: The finite-element studies of Huiskes (1987) and others treat bone and implant as load-bearing in parallel, with the load shared in proportion to stiffness; Wolff's (1892) law of bone remodelling then translates unloading into bone resorption.
- **BME 應用**：股骨柄越硬、越粗，近端股骨越卸載，長期出現骨量流失與鬆動；這推動了低模量 β-鈦合金（E≈55–80 GPa）與多孔結構（有效模量可降至 5–20 GPa）。
  **BME application**: The stiffer and thicker a femoral stem is, the more the proximal femur is unloaded, leading over the long term to bone loss and loosening; this has driven low-modulus β-titanium alloys (E≈55–80 GPa) and porous structures (whose effective modulus can fall to 5–20 GPa).
- **具體數字**：若植入物與骨截面積相同，Ti 柄承擔約 110/(110+18)=86% 載荷，骨只剩 14%；換成有效模量 20 GPa 的多孔鈦，骨份額回升至約 47%。
  **Concrete numbers**: If the implant and the bone have the same cross-sectional area, a Ti stem carries about 110/(110+18)=86% of the load and the bone is left with only 14%; switching to porous titanium with an effective modulus of 20 GPa raises the bone's share back to about 47%.

### 模型 3：降解有兩種拓撲——本體侵蝕與表面侵蝕（von Burkersroda 2002）
- **機制**：von Burkersroda 2002 指出，關鍵是水滲入速率與鍵斷裂速率的競賽：水快、反應慢 → 本體侵蝕，分子量整體先跌、質量後跌；反應快、水慢 → 表面侵蝕，尺寸逐層縮小、內部完好。PLGA 屬前者，聚酸酐 polyanhydride 屬後者。
  **Mechanism**: von Burkersroda (2002) pointed out that the key is a race between the rate of water ingress and the rate of bond cleavage: fast water and slow reaction give bulk erosion, in which the molecular weight falls throughout first and the mass falls later; fast reaction and slow water give surface erosion, in which the size shrinks layer by layer while the interior remains intact. PLGA belongs to the former and polyanhydride to the latter.
- **BME 應用**：藥物釋放想要可預測的零級釋放，表面侵蝕較理想；承重支架怕本體侵蝕的突然崩塌，強度在質量幾乎未變時已喪失。
  **BME application**: Drug release wants predictable zero-order release, for which surface erosion is more ideal; a load-bearing scaffold fears the sudden collapse of bulk erosion, in which strength is already lost while the mass has barely changed.
- **具體數字**：50:50 PLGA 的 Mn 半衰期約 0.87 個月，PLA 約 13.9 個月（見下文計算）；同一材料質量半衰期可比 Mn 半衰期遲數倍，這正是臨床上「看似完好卻突然斷裂」的來源。
  **Concrete numbers**: The Mn half-life of 50:50 PLGA is about 0.87 months and that of PLA about 13.9 months (see the calculation below); the mass half-life of the same material can lag the Mn half-life by several-fold, which is exactly the source of the clinical picture of something that “looks intact yet suddenly fractures”.

### 模型 4：身體先看見的是蛋白質層，不是材料本身（Ratner 2004；Anderson 2008）
- **機制**：植入後數秒至數分鐘，血漿蛋白質吸附形成 conditioning film；Ratner 2004 強調蛋白質的種類、構象與取向決定後續細胞行為。Anderson 2008 的異物反應框架再串連巨噬細胞、異物巨細胞與纖維包囊。
  **Mechanism**: Within seconds to minutes of implantation, plasma proteins adsorb to form a conditioning film; Ratner (2004) emphasised that the type, conformation and orientation of the proteins determine subsequent cell behaviour. Anderson's (2008) foreign body reaction framework then links macrophages, foreign body giant cells and fibrous encapsulation.
- **BME 應用**：表面能與接觸角不是表面化學的裝飾，而是預測纖維蛋白原吸附、血小板黏附與成骨細胞貼附的第一道篩選。
  **BME application**: Surface energy and contact angle are not decoration from surface chemistry; they are the first screen for predicting fibrinogen adsorption, platelet adhesion and osteoblast attachment.
- **具體數字**：水的表面張力 72.8 mN/m；PTFE 水接觸角約 108°（疏水），羥基磷灰石 HA 約 20–40°（親水）；中等親水（約 40–70°）常對細胞貼附最有利，極端兩端都差。
  **Concrete numbers**: The surface tension of water is 72.8 mN/m; the water contact angle of PTFE is about 108° (hydrophobic) and that of hydroxyapatite, HA, about 20–40° (hydrophilic); moderate hydrophilicity (about 40–70°) is often most favourable for cell attachment, and both extremes are poor.

### 模型 5：磨損的傷害由微粒生物學放大，不只由體積決定（Willert 1977；Archard 1953）
- **機制**：Archard 1953 的磨損方程給出體積 V=kFL；但 Willert 1977 觀察到聚乙烯微粒與骨溶解的關聯後，學界明白 0.1–1 μm 微粒被巨噬細胞吞噬、釋放 TNF-α 等因子，驅動破骨細胞吸收骨骼。
  **Mechanism**: Archard's (1953) wear equation gives the volume V=kFL; but after Willert (1977) observed the association between polyethylene particles and osteolysis, the field understood that 0.1–1 μm particles are phagocytosed by macrophages, which release factors such as TNF-α and drive osteoclasts to resorb bone.
- **BME 應用**：高交聯 UHMWPE 把磨損率降至傳統的約四分之一到十分之一；陶瓷對陶瓷體積磨損最低，卻有脆裂與吱吱聲 squeaking 的代價。
  **BME application**: Highly crosslinked UHMWPE reduces the wear rate to about one-quarter to one-tenth of the conventional value; ceramic-on-ceramic has the lowest volumetric wear, but at the cost of brittle fracture and squeaking.
- **具體數字**：傳統金屬對 UHMWPE 線性磨損約 0.1–0.2 mm/年；高交聯後約 0.02–0.05 mm/年；陶瓷對陶瓷約 0.001–0.01 mm/年量級。體積差十倍，微粒數目可差百倍。
  **Concrete numbers**: Conventional metal-on-UHMWPE linear wear is about 0.1–0.2 mm/year; after high crosslinking about 0.02–0.05 mm/year; ceramic-on-ceramic is of the order of 0.001–0.01 mm/year. A tenfold difference in volume can mean a hundredfold difference in particle number.

```mermaid
mindmap
  root((Biomaterials W15))
    Mechanics 力學
      Modulus 模量
      Yield 屈服
      Stress shielding 應力遮蔽
    Degradation 降解
      Bulk erosion 本體侵蝕
      Surface erosion 表面侵蝕
      Autocatalysis 自催化
    Surface 表面
      Contact angle 接觸角
      Protein adsorption 蛋白吸附
      Foreign body 異物反應
    Tribology 摩擦學
      Archard wear 磨損
      Particles 微粒
      Osteolysis 骨溶解
```

## 3 個根本分歧

### 分歧 1：植入物應該「惰性隔離」還是「生物活性整合」？
- **惰性派最強論證**：Charnley 1961 以來的低摩擦關節置換證明，化學惰性、力學可靠的材料（UHMWPE、鈷鉻合金）可服役數十年；活性表面反應不可控，可能引發炎症與不可預測的降解。Williams 2008 對生物相容性的定義亦強調「在特定應用中引發適當宿主反應」，而非一律追求結合。
  **Strongest argument of the inert camp**: Low-friction joint replacement since Charnley (1961) has shown that chemically inert, mechanically reliable materials (UHMWPE, cobalt–chromium alloy) can serve for decades; reactions at an active surface are uncontrollable and may provoke inflammation and unpredictable degradation. Williams's (2008) definition of biocompatibility likewise stresses “eliciting an appropriate host response in a specific application”, rather than pursuing bonding in every case.
- **活性派最強論證**：Hench 1971 的生物活性玻璃與 Kokubo 1990 的仿生磷灰石塗層能與骨形成化學鍵結，界面強度遠高於纖維包囊隔離；牙種植體與骨整合 osseointegration 的成功顯示「被身體接納」比「被身體容忍」更耐久。
  **Strongest argument of the bioactive camp**: Hench's (1971) bioactive glass and Kokubo's (1990) biomimetic apatite coating can form a chemical bond with bone, with an interface strength far higher than isolation by a fibrous capsule; the success of dental implants and osseointegration shows that “being accepted by the body” is more durable than “being tolerated by the body”.
- **含義 implication**：選擇取決於界面功能：關節面要惰性低磨損，骨界面要活性整合；同一植入物不同部位可用不同策略，例如鈦柄表面粗化促骨長入、關節面保持光滑惰性。
  **Implication**: The choice depends on the function of the interface: an articulating surface should be inert and low-wearing, while a bone interface should integrate actively; different parts of the same implant can use different strategies, for example a roughened titanium stem surface to promote bone ingrowth with the articulating surface kept smooth and inert.

### 分歧 2：可降解支架的強度喪失應該快還是慢？
- **慢派最強論證**：骨癒合需 3–6 個月、血管重塑需數月，支架太早軟化會塌陷；PLA 類材料 Mn 半衰期以年計，力學保險係數高。
  **Strongest argument of the slow camp**: Bone healing takes 3–6 months and vascular remodelling takes several months, so a scaffold that softens too early will collapse; PLA-type materials have Mn half-lives measured in years and a high mechanical safety factor.
- **快派最強論證**：長期存在的異物持續引發炎症與應力遮蔽，酸性降解產物遲放不如早而分散地釋放；50:50 PLGA 約 2 個月大致吸收，適合藥物載體與軟組織。
  **Strongest argument of the fast camp**: A long-lived foreign body keeps provoking inflammation and stress shielding, and acidic degradation products are better released early and in a dispersed way than late; 50:50 PLGA is largely absorbed in about 2 months and suits drug carriers and soft tissue.
- **含義**：沒有「最佳降解速率」，只有與組織再生速率的匹配問題；設計時要畫兩條曲線——支架強度下降曲線與新生組織強度上升曲線——兩者之和在任何時刻都不能低於生理載荷。
  **Implication**: There is no “optimal degradation rate”, only the problem of matching the rate of tissue regeneration; in design, draw two curves — the scaffold strength falling and the new tissue strength rising — and their sum must never fall below the physiological load at any moment.

### 分歧 3：金屬對金屬大頭關節是進步還是災難？
- **支持方最強論證**：大直徑金屬頭降低脫位風險、體積磨損遠低於傳統聚乙烯，年輕活躍患者理論上受益；早期登記數據曾顯示良好存活率。
  **Strongest argument of the supporters**: A large-diameter metal head lowers the risk of dislocation and its volumetric wear is far lower than that of conventional polyethylene, so young, active patients should in theory benefit; early registry data once showed good survival.
- **反對方最強論證**：金屬離子與奈米微粒引發假瘤 pseudotumor 與淋巴細胞反應，邊緣載荷 edge loading 時磨損暴增；多款產品被召回，登記數據顯示翻修率顯著高於其他配對。
  **Strongest argument of the opponents**: Metal ions and nanoparticles provoke pseudotumours and lymphocytic reactions, and wear surges under edge loading; several products were recalled, and registry data show revision rates significantly higher than for other bearings.
- **含義**：實驗室磨損模擬器 under ideal alignment 的低磨損，不保證臨床中手術角度偏差、微分離 microseparation 下的表現；選材證據必須包含最壞工況，而非平均工況。
  **Implication**: The low wear of a laboratory wear simulator under ideal alignment does not guarantee clinical performance under surgical angle deviations and microseparation; evidence for material selection must include the worst-case condition, not the average condition.

## 10 個深度問題

1. 為何模量最高的材料往往不是承重骨植入物的最佳選擇？用並聯彈簧模型量化。
   Why is the material with the highest modulus often not the best choice for a load-bearing bone implant? Quantify this with the parallel-spring model.
2. Ashby 指數 E/ρ 與 σ_y/ρ 分別對應哪種載荷模式？用錯指數會選錯什麼？
   Which loading modes do the Ashby indices E/ρ and σ_y/ρ correspond to respectively? What goes wrong if the wrong index is used?
3. 本體侵蝕材料為何質量未變、強度已喪失？Mn 與質量哪個先跌，為何？
   Why has a bulk-eroding material already lost its strength while its mass is unchanged? Which falls first, Mn or mass, and why?
4. PLGA 中乙醇酸比例提高為何降解加快，但 50:50 又比純 PGA 快？結晶度如何介入？
   Why does increasing the glycolic acid fraction in PLGA speed up degradation, yet 50:50 degrades faster than pure PGA? How does crystallinity intervene?
5. 自催化如何令厚試樣的中心比表面降解更快？這對支架尺寸設計有何含義？
   How does autocatalysis make the centre of a thick specimen degrade faster than the surface? What does this imply for scaffold size design?
6. 接觸角 30° 與 110° 的表面，哪個更適合骨細胞貼附？為何答案不是「越親水越好」？
   Of surfaces with contact angles of 30° and 110°, which is more suitable for bone cell attachment? Why is the answer not “the more hydrophilic, the better”?
7. Owens–Wendt 法需要兩種測試液體，為何一種不夠？方程未知數是什麼？
   The Owens–Wendt method needs two test liquids; why is one not enough? What are the unknowns in the equations?
8. Archard 方程預測磨損體積，為何臨床骨溶解與體積相關性不完美？微粒尺寸如何修正？
   The Archard equation predicts wear volume, so why is clinical osteolysis imperfectly correlated with volume? How does particle size modify this?
9. 不鏽鋼均勻腐蝕率低，為何點蝕與縫隙腐蝕仍令它在長期植入中落後於鈦合金？
   Stainless steel has a low uniform corrosion rate, so why do pitting and crevice corrosion still leave it behind titanium alloy for long-term implantation?
10. 若要設計可降解冠狀動脈支架，你會如何用降解曲線與組織再生曲線證明任何時刻都不塌陷？
   If you were designing a degradable coronary artery stent, how would you use the degradation curve and the tissue regeneration curve to prove that it never collapses at any moment?

```mermaid
flowchart TD
  A[Define function 定義功能] --> B[Constraints 約束篩選]
  B --> C[Modulus match 模量匹配]
  B --> D[Corrosion 腐蝕]
  B --> E[Degradation 降解速率]
  C --> F[Ashby index 指數排序]
  D --> F
  E --> F
  F --> G[Surface design 表面設計]
  G --> H[Wear and particles 磨損微粒]
  H --> I[Preclinical test 臨床前測試]
```

## 核心方程總覽 Key Equations

**方程一：應力遮蔽載荷分配（並聯彈簧）**

**Equation 1: Stress-shielding load sharing (parallel springs)**

$$ \frac{F_{bone}}{F_{total}} = \frac{E_b A_b}{E_b A_b + E_i A_i} $$

其中 E_b、A_b 為骨的模量與截面積，E_i、A_i 為植入物者。例：E_b=18 GPa、E_i=110 GPa、面積相等 → 骨份額 = 18/128 = 14.1%。

Here E_b and A_b are the modulus and cross-sectional area of bone, and E_i and A_i are those of the implant. Example: E_b=18 GPa, E_i=110 GPa and equal areas give a bone share of 18/128 = 14.1%.

**方程二：本體侵蝕分子量衰減（一級動力學）**

**Equation 2: Molecular-weight decay in bulk erosion (first-order kinetics)**

$$ M_n(t) = M_{n0} e^{-k_d t}, \qquad t_{1/2} = \frac{\ln 2}{k_d} $$

M_n0 為初始數均分子量，k_d 為降解速率常數（month⁻¹）。例：50:50 PLGA，k_d=0.8 → t_1/2=0.693/0.8=0.87 個月；PLA，k_d=0.05 → 13.9 個月。

M_n0 is the initial number-average molecular weight and k_d is the degradation rate constant (month⁻¹). Example: for 50:50 PLGA, k_d=0.8 gives t_1/2=0.693/0.8=0.87 months; for PLA, k_d=0.05 gives 13.9 months.

**方程三：Archard 磨損方程**

**Equation 3: The Archard wear equation**

$$ V = k F L $$

V 為磨損體積（mm³），k 為磨損係數（mm³/(N·m)），F 為法向載荷（N），L 為滑動距離（m）。例：金屬對 UHMWPE，k=2.0×10⁻⁶、F=2100 N、每步 L=0.7 m → 每步 V=2.94×10⁻³ mm³；一千萬步共 29,400 mm³（即 29.4 cm³）。

V is the wear volume (mm³), k is the wear coefficient (mm³/(N·m)), F is the normal load (N) and L is the sliding distance (m). Example: for metal-on-UHMWPE with k=2.0×10⁻⁶, F=2100 N and L=0.7 m per step, V per step is 2.94×10⁻³ mm³; ten million steps give 29,400 mm³ in total (that is, 29.4 cm³).

**方程四：Owens–Wendt 表面能方程**

**Equation 4: The Owens–Wendt surface energy equation**

$$ \gamma_l (1+\cos\theta) = 2\left(\sqrt{\gamma_s^d \gamma_l^d} + \sqrt{\gamma_s^p \gamma_l^p}\right) $$

上標 d 為分散分量 dispersive，p 為極性分量 polar，θ 為接觸角。例見 Deep Dive 3 的逐步計算。

The superscript d denotes the dispersive component, p the polar component, and θ is the contact angle. See the step-by-step calculation in Deep Dive 3 for an example.

**方程五：法拉第腐蝕穿透率**

**Equation 5: Faraday corrosion penetration rate**

$$ CR = \frac{i_{corr} M}{n F \rho} $$

i_corr 為腐蝕電流密度，M 為摩爾質量，n 為電子數，F 為法拉第常數 96485 C/mol，ρ 為密度。它提醒我們：腐蝕率不是材料常數，而是電化學系統（材料＋環境＋應力）的輸出。

i_corr is the corrosion current density, M is the molar mass, n is the number of electrons, F is the Faraday constant, 96485 C/mol, and ρ is the density. It reminds us that a corrosion rate is not a material constant but the output of an electrochemical system (material + environment + stress).


## Python 實作實驗 Python Labs

以下四個練習對應原稿四個主題：材料性質比較、聚合物降解、表面能與接觸角、關節磨損與腐蝕。每段程式都先定義參數與單位，再計算，最後印出可核對的數字；請逐段閱讀後在自己的環境執行，並把輸出與文中手算例對照。若兩者不一致，先檢查單位，不要先懷疑模型——生物材料計算最常見的錯誤是 GPa 與 MPa、kDa 與 Da、每步與每年混淆。程式只用 numpy 與 matplotlib 的基本功能，避免把學習重點淹沒在套件細節裡。

The four exercises below correspond to the four themes of the original draft: comparison of material properties, polymer degradation, surface energy and contact angle, and joint wear and corrosion. Each piece of code first defines the parameters and units, then calculates, and finally prints numbers that can be checked; read each section, run it in your own environment, and compare the output with the hand-worked examples in the text. If the two disagree, check the units first rather than suspecting the model — the commonest errors in biomaterials calculation are confusing GPa with MPa, kDa with Da, and per-step with per-year quantities. The code uses only basic numpy and matplotlib functions, so that the learning focus is not drowned in package details.

### 練習一：材料性質與應力遮蔽 Materials and stress shielding

這個練習把皮質骨與四種植入材料放在同一張表，計算模量比、比剛度與並聯彈簧載荷份額。注意 Al2O3 的比剛度最高，但它脆、抗拉強度與斷裂韌性低，Ashby 圖上「勝出」不等於臨床勝出；這正是模型一所說的約束優化：先用韌性、腐蝕、疲勞等約束篩選，再用指數排序。程式印出的骨份額假設骨與植入物截面積相等，屬教學簡化；真實股骨柄的截面積、形狀與界面結合都會改變分配，Huiskes 1987 的有限元分析正是為了處理這種幾何效應。做完後試把植入物截面積改為骨的一半，觀察骨份額如何回升，理解為何「細柄」與「低模量」是兩條獨立的減遮蔽路線。

This exercise puts cortical bone and four implant materials in the same table and calculates modulus ratios, specific stiffness and the parallel-spring load share. Note that Al2O3 has the highest specific stiffness, but it is brittle, with low tensile strength and fracture toughness, so “winning” on an Ashby chart is not the same as winning clinically; this is exactly the constrained optimisation of Model 1: screen first with constraints such as toughness, corrosion and fatigue, then rank by index. The bone share printed by the code assumes equal cross-sectional areas for bone and implant, which is a teaching simplification; the cross-section, shape and interfacial bonding of a real femoral stem all change the sharing, and Huiskes's (1987) finite-element analysis exists precisely to handle such geometric effects. Afterwards, try halving the implant cross-sectional area relative to the bone and observe how the bone share recovers, to understand why a “slim stem” and a “low modulus” are two independent routes to reducing shielding.

```python
import numpy as np

# E: Young's modulus (GPa); rho: density (g/cm^3); sigma_y: yield strength (MPa)
materials = {
    "Cortical bone 皮質骨": dict(E=18, rho=1.9, sigma_y=120),
    "Ti-6Al-4V 鈦合金": dict(E=110, rho=4.43, sigma_y=880),
    "SS316L 不鏽鋼": dict(E=190, rho=8.0, sigma_y=290),
    "CoCrMo 鈷鉻鉬": dict(E=210, rho=8.3, sigma_y=900),
    "Al2O3 氧化鋁陶瓷": dict(E=380, rho=3.95, sigma_y=400),
    "Porous Ti 多孔鈦": dict(E=20, rho=2.5, sigma_y=300),
}
E_bone = materials["Cortical bone 皮質骨"]["E"]
for name, m in materials.items():
    specific_stiffness = m["E"] * 1000 / (m["rho"] * 1000)  # MPa*m^3/kg
    bone_share = E_bone / (E_bone + m["E"])  # equal cross-section areas
    print(f"{name:22s} E/rho={specific_stiffness:6.1f}  bone load share={bone_share:.1%}")
# Expected: Ti-6Al-4V bone share about 14.1%; porous Ti about 47.4%
```

### 練習二：聚合物降解動力學 Polymer degradation kinetics

本體侵蝕的分子量衰減用一級動力學近似，Mn 隨時間指數下降；但質量流失要等分子量跌至可溶寡聚體門檻（約 10 kDa 量級）後才明顯，所以質量曲線遲於 Mn 曲線。程式同時畫出 50:50 PLGA 與 PLA 的 Mn 曲線，並標出 10 kDa 力學失效線；原稿把這條線寫成 10000（單位混淆），正確寫法是 10 kDa。讀圖時要分清三個時間：Mn 半衰期、跌破失效線的時間、質量大致消失的時間，三者可相差數倍。von Burkersroda 2002 的框架提醒我們，厚試樣內部酸性產物排不出去，自催化令中心降解更快，一級模型只是起點；支架設計若只用薄膜數據外推到厚壁植入物，會系統性低估崩塌風險。

The molecular-weight decay of bulk erosion is approximated by first-order kinetics, with Mn falling exponentially with time; but mass loss only becomes obvious once the molecular weight has fallen to the threshold of soluble oligomers (of the order of 10 kDa), so the mass curve lags the Mn curve. The code plots the Mn curves of 50:50 PLGA and PLA together and marks the 10 kDa mechanical failure line; the original draft wrote this line as 10000 (a unit confusion), whereas the correct form is 10 kDa. When reading the plot, distinguish three times: the Mn half-life, the time to fall below the failure line, and the time for the mass roughly to disappear; the three can differ several-fold. von Burkersroda's (2002) framework reminds us that acidic products cannot escape from the interior of a thick specimen, so autocatalysis makes the centre degrade faster and the first-order model is only a starting point; a scaffold design that extrapolates thin-film data directly to a thick-walled implant will systematically underestimate the risk of collapse.

```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 24, 241)          # months
Mn0 = 100.0                           # kDa, initial number-average MW
polymers = {"PLGA 50:50": 0.8, "PLA": 0.05}   # kd in 1/month
for name, kd in polymers.items():
    Mn = Mn0 * np.exp(-kd * t)
    t_half = np.log(2) / kd
    t_fail = np.log(Mn0 / 10.0) / kd  # time to reach 10 kDa
    print(f"{name}: t_half={t_half:.2f} months, reaches 10 kDa at {t_fail:.2f} months")
    plt.plot(t, Mn, label=name)
plt.axhline(10, ls="--", label="10 kDa failure line 力學失效線")
plt.xlabel("Time (months)"); plt.ylabel("Mn (kDa)")
plt.legend(); plt.tight_layout(); plt.show()
# Expected: PLGA t_half about 0.87 months; PLA about 13.86 months
```

### 練習三：Owens–Wendt 表面能 Surface energy

一種測試液體只給一條方程，卻有分散與極性兩個未知數，所以至少需要兩種液體（常用水與二碘甲烷）。把方程改寫成線性形式後，兩條方程聯立即可解出固體的分散分量與極性分量。程式用一組教學數據示範求解，並檢查解是否為正：若解出負分量，通常代表接觸角量測有誤、表面粗糙或化學不均勻，Wenzel 與 Cassie–Baxter 效應使表觀接觸角偏離楊氏接觸角。Ratner 2004 的觀點是，表面能數字本身不是目的，它預測蛋白質吸附的傾向；把表面能、接觸角與細胞貼附實驗三者對照，才算完成一次完整的表面表徵。做完後試把水接觸角由 65 度改為 110 度，觀察極性分量如何消失。

One test liquid gives only one equation, yet there are two unknowns, the dispersive and polar components, so at least two liquids are needed (commonly water and diiodomethane). Rewriting the equation in linear form, the two equations can be solved simultaneously for the solid's dispersive and polar components. The code demonstrates the solution with a set of teaching data and checks whether the solution is positive: if a negative component comes out, it usually means the contact-angle measurement is in error, or the surface is rough or chemically heterogeneous, with Wenzel and Cassie–Baxter effects making the apparent contact angle deviate from the Young contact angle. Ratner's (2004) point is that the surface energy number is not itself the goal; it predicts the tendency for protein adsorption, and only by comparing surface energy, contact angle and cell attachment experiments together is a complete surface characterisation achieved. Afterwards, try changing the water contact angle from 65 degrees to 110 degrees and observe how the polar component disappears.

```python
import numpy as np

# Test liquids: total, dispersive, polar surface tension (mN/m)
liquids = {
    "water 水": dict(gamma=72.8, d=21.8, p=51.0, theta_deg=65),
    "diiodomethane 二碘甲烷": dict(gamma=50.8, d=50.8, p=0.0, theta_deg=40),
}
rows, rhs = [], []
for liq in liquids.values():
    theta = np.deg2rad(liq["theta_deg"])
    rows.append([np.sqrt(liq["d"]), np.sqrt(liq["p"])])
    rhs.append(liq["gamma"] * (1 + np.cos(theta)) / 2)
x, y = np.linalg.solve(np.array(rows), np.array(rhs))
gamma_d, gamma_p = x**2, y**2
print(f"dispersive 分散分量 = {gamma_d:.1f} mN/m")
print(f"polar 極性分量      = {gamma_p:.1f} mN/m")
print(f"total 總表面能      = {gamma_d + gamma_p:.1f} mN/m")
```

### 練習四：Archard 磨損與法拉第腐蝕 Wear and corrosion

磨損與腐蝕都是「速率乘時間」的問題，但單位陷阱最多。Archard 方程中載荷用牛頓、滑動距離用米、磨損係數用 mm³/(N·m)，三者一致才得到 mm³。原稿把 70 kg 人體三倍體重的關節載荷寫成 21 kN，正確約為 70×9.81×3 ≈ 2.06 kN，即約 2.1 kN，差了十倍，磨損體積亦會差十倍。腐蝕穿透率由法拉第定律換算，i_corr 用 A/cm²、密度用 g/cm³ 時，結果是 cm/s，要再換算成年穿透量；程式把換算寫清楚，避免把每秒數字誤讀成年率。最後比較不鏽鋼與鈦合金的均勻腐蝕率，並思考：均勻率低不代表安全，點蝕的局部穿透可以快幾個數量級，這正是長期植入偏好鈦合金的原因之一。

Wear and corrosion are both “rate multiplied by time” problems, but they have the most unit traps. In the Archard equation the load is in newtons, the sliding distance in metres and the wear coefficient in mm³/(N·m); only when all three are consistent does one obtain mm³. The original draft wrote the joint load of three times the body weight of a 70 kg person as 21 kN, whereas the correct value is about 70×9.81×3 ≈ 2.06 kN, that is about 2.1 kN — a tenfold difference, and the wear volume would likewise differ tenfold. The corrosion penetration rate is converted by Faraday's law: with i_corr in A/cm² and density in g/cm³, the result is in cm/s and must be converted further to an annual penetration; the code writes the conversion out clearly so that a per-second number is not misread as an annual rate. Finally, compare the uniform corrosion rates of stainless steel and titanium alloy and reflect: a low uniform rate does not mean safety, because the local penetration of pitting can be orders of magnitude faster, which is one reason long-term implants favour titanium alloy.

```python
# Archard wear: V = k * F * L
k = 2.0e-6          # mm^3/(N*m), metal-on-UHMWPE teaching value
F = 70 * 9.81 * 3   # N, about 2.1 kN (not 21 kN)
L_step = 0.7        # m sliding per step
steps = 10_000_000  # ten million steps
V = k * F * L_step * steps
print(f"Joint load 載荷 = {F:.0f} N; wear volume 磨損體積 = {V:.1f} mm^3 per 10M steps")

# Faraday corrosion penetration rate
F_const = 96485     # C/mol
def penetration_mm_per_year(i_corr_uA_cm2, M, n, rho):
    i = i_corr_uA_cm2 * 1e-6                 # A/cm^2
    cm_per_s = i * M / (n * F_const * rho)   # cm/s
    return cm_per_s * 10 * 365.25 * 24 * 3600  # mm/year

print("SS316L  :", round(penetration_mm_per_year(0.05, 56, 2, 8.0), 4), "mm/year")
print("Ti alloy:", round(penetration_mm_per_year(0.01, 48, 4, 4.43), 4), "mm/year")
```

```mermaid
sequenceDiagram
  participant Body as Body 身體
  participant Surface as Implant surface 植入物表面
  participant Protein as Proteins 蛋白質
  participant Cell as Cells 細胞
  Body->>Surface: implantation 植入
  Protein->>Surface: adsorption within minutes 數分鐘吸附
  Cell->>Protein: reads protein layer 辨讀蛋白層
  Cell-->>Body: integration or fibrous capsule 整合或纖維包囊
```

```mermaid
stateDiagram-v2
  [*] --> Intact 完好
  Intact --> BulkErosion 本體侵蝕: water ingress 水滲入
  BulkErosion --> MnDrop 分子量下跌
  MnDrop --> StrengthLoss 強度喪失
  StrengthLoss --> MassLoss 質量流失
  MassLoss --> Absorbed 吸收完成
  Intact --> SurfaceErosion 表面侵蝕: fast surface reaction
  SurfaceErosion --> Shrinking 逐層縮小
  Shrinking --> Absorbed
```

```mermaid
gantt
  title Scaffold degradation vs tissue healing 支架降解與組織癒合
  dateFormat YYYY-MM-DD
  section Scaffold 支架
  Strength maintained 強度維持 :a1, 2026-01-01, 90d
  Gradual softening 逐漸軟化 :a2, after a1, 90d
  section Tissue 組織
  Early healing 早期癒合 :b1, 2026-01-01, 60d
  Load-bearing tissue 承重組織 :b2, after b1, 120d
```

## Deep Dive 專題深挖

### Deep Dive 1：應力遮蔽的量化與對策

應力遮蔽不是「鈦太硬」一句話可以概括的。並聯彈簧模型顯示，載荷份額由剛度乘截面積決定，所以減遮蔽有三條路線：降低材料模量（β-鈦合金約 55–80 GPa）、減小截面積（細柄、短柄）、降低有效模量（多孔結構可達 5–20 GPa）。三條路線的代價不同：低模量合金的疲勞與耐磨要重新驗證，細柄提高界面應力與鬆動風險，多孔結構的孔隙率與強度互相牽制。Huiskes 1987 的有限元工作顯示，近端骨卸載最嚴重，骨吸收亦由近端開始；Wolff 1892 的重塑定律則提供生物學翻譯：骨按應變歷史增減。設計練習是把三條路線各算一次骨份額，再列出各自的失效模式，體會 Ashby 2011 所說的「約束先於指數」。臨床登記數據亦提醒，影像上看見骨量流失不等於必然翻修，功能與症狀要一併判讀。

Stress shielding cannot be summed up in the phrase “titanium is too stiff”. The parallel-spring model shows that the load share is determined by stiffness multiplied by cross-sectional area, so there are three routes to reducing shielding: lowering the material modulus (β-titanium alloys are about 55–80 GPa), reducing the cross-sectional area (slim stems, short stems), and lowering the effective modulus (porous structures can reach 5–20 GPa). The costs of the three routes differ: the fatigue and wear resistance of a low-modulus alloy must be revalidated, a slim stem raises interfacial stress and the risk of loosening, and in a porous structure porosity and strength constrain each other. Huiskes's (1987) finite-element work showed that unloading of the proximal bone is the most severe and that bone resorption likewise begins proximally; Wolff's (1892) remodelling law provides the biological translation: bone is gained or lost according to its strain history. As a design exercise, calculate the bone share for each of the three routes and then list the failure mode of each, to appreciate Ashby's (2011) dictum that “constraints come before indices”. Clinical registry data also remind us that bone loss seen on imaging does not necessarily mean revision; function and symptoms must be judged together.

### Deep Dive 2：本體侵蝕的自催化與尺寸效應

PLGA 水解產生乳酸與乙醇酸，酸性產物若排不出去，會催化更多酯鍵斷裂，形成正回饋。薄膜中酸容易擴散走，降解均勻；厚試樣中心酸積聚，中心比表面更快，於是出現外殼完整、內部已成黏液的異質降解。von Burkersroda 2002 把這歸納為擴散與反應的競賽，並指出臨界尺寸概念：小於臨界厚度均勻降解，大於則異質。對藥物載體，這意味粒徑改變釋放曲線；對承重支架，這意味實驗室薄片的半衰期不能直接外推到毫米級支柱。對策包括加入鹼性填料緩衝、設計多孔通道幫助產物排出、或選用表面侵蝕的聚酸酐。計算上，一級動力學只描述平均 Mn，無法描述空間梯度；若要建模，需要反應擴散方程，這是把本週程式推向研究級的自然下一步。

PLGA hydrolysis produces lactic acid and glycolic acid, and if the acidic products cannot escape they catalyse further ester-bond cleavage, forming positive feedback. In a thin film the acid diffuses away easily and degradation is uniform; in a thick specimen acid accumulates at the centre, the centre degrades faster than the surface, and heterogeneous degradation appears, with the shell intact and the interior already a viscous liquid. von Burkersroda (2002) summarised this as a race between diffusion and reaction and introduced the concept of a critical size: below the critical thickness degradation is uniform, and above it, heterogeneous. For a drug carrier this means particle size changes the release curve; for a load-bearing scaffold it means the half-life of a laboratory thin sheet cannot be extrapolated directly to millimetre-scale struts. Countermeasures include adding alkaline fillers as a buffer, designing porous channels to help products escape, or choosing a surface-eroding polyanhydride. Computationally, first-order kinetics describes only the average Mn and cannot describe a spatial gradient; modelling that requires a reaction–diffusion equation, which is the natural next step in taking this week's code towards research level.

### Deep Dive 3：Owens–Wendt 逐步計算

設固體分散分量與極性分量為未知數 x² 與 y²（x、y 為其平方根）。二碘甲烷極性分量近乎零，接觸角 40 度時方程簡化為 50.8×(1+cos40°)=2×x×√50.8，解得 x 約 6.30，分散分量約 39.7 mN/m。再代入水接觸角 65 度：72.8×(1+cos65°)=2×(x√21.8 + y√51.0)，解得 y 約 3.14，極性分量約 9.8 mN/m，總表面能約 49.4 mN/m。這個表面以分散作用為主、極性弱，屬中等親水，與蛋白質吸附的判讀要結合纖維蛋白原與白蛋白的競爭吸附。注意接觸角量測的遲滯（前進角與後退角之差）可達十度以上，粗糙表面更令表觀角度偏離楊氏角度；報告表面能時必須同時報告量測方法與遲滯，否則數字不可比較。練習三的程式正是把這兩步聯立求解，讀者應手算一次再對照輸出。

Let the solid's dispersive and polar components be the unknowns x² and y² (x and y being their square roots). The polar component of diiodomethane is almost zero, so at a contact angle of 40 degrees the equation simplifies to 50.8×(1+cos40°)=2×x×√50.8, giving x of about 6.30 and a dispersive component of about 39.7 mN/m. Substituting next the water contact angle of 65 degrees, 72.8×(1+cos65°)=2×(x√21.8 + y√51.0), gives y of about 3.14, a polar component of about 9.8 mN/m and a total surface energy of about 49.4 mN/m. This surface is dominated by dispersive interactions with weak polarity and is moderately hydrophilic, and its interpretation for protein adsorption must be combined with the competitive adsorption of fibrinogen and albumin. Note that the hysteresis of a contact-angle measurement (the difference between advancing and receding angles) can exceed ten degrees, and a rough surface makes the apparent angle deviate further from the Young angle; when reporting surface energy one must also report the measurement method and the hysteresis, otherwise the numbers are not comparable. The code in Exercise 3 solves these two steps simultaneously; readers should do the hand calculation once and then compare it with the output.

### Deep Dive 4：磨損微粒的生物學放大

Archard 方程預測體積，但骨溶解由微粒數目、尺寸與形狀驅動。0.1–1 μm 的聚乙烯微粒最易被巨噬細胞吞噬並觸發 TNF-α、IL-1、IL-6 等因子，進而活化破骨細胞；太大吞不下形成異物巨細胞，太小則反應較弱。Willert 1977 的組織學觀察把微粒與骨溶解連起來，改變了關節置換的設計方向：高交聯 UHMWPE 降低磨損率，維生素 E 穩定化對抗氧化，陶瓷與金屬配對追求更低體積卻帶來脆裂、吱吱聲與金屬離子等新問題。金屬對金屬大頭關節的召回史說明，磨損模擬器的理想對位條件不能代表臨床邊緣載荷。判讀磨損數據時要問四件事：體積、微粒尺寸分布、離子釋放、最壞工況表現；只報體積是把生物學問題誤當力學問題。

The Archard equation predicts volume, but osteolysis is driven by particle number, size and shape. Polyethylene particles of 0.1–1 μm are most readily phagocytosed by macrophages and trigger factors such as TNF-α, IL-1 and IL-6, which in turn activate osteoclasts; particles that are too large cannot be ingested and form foreign body giant cells, while those that are too small provoke a weaker response. Willert's (1977) histological observations linked particles to osteolysis and changed the design direction of joint replacement: highly crosslinked UHMWPE lowers the wear rate, vitamin E stabilisation resists oxidation, and ceramic and metal bearings pursue still lower volumes but bring new problems such as brittle fracture, squeaking and metal ions. The recall history of large-head metal-on-metal joints shows that the ideal alignment conditions of a wear simulator cannot represent clinical edge loading. When interpreting wear data, ask four things: volume, particle size distribution, ion release, and worst-case performance; reporting volume alone mistakes a biological problem for a mechanical one.

### Deep Dive 5：腐蝕、鈍化與點蝕

鈦合金的耐腐蝕來自自發形成的 TiO2 鈍化膜，膜破損後在含氧環境中可再鈍化；不鏽鋼靠鉻氧化膜，但在氯離子環境與縫隙缺氧條件下，局部膜破裂後難以修復，形成點蝕與縫隙腐蝕，局部穿透遠快於均勻率。法拉第換算給出的是均勻腐蝕的平均穿透，適合比較材料量級，不適合預測點蝕壽命。臨床上還要考慮微動腐蝕：模組化錐形接頭在微動下反覆刮走鈍化膜，金屬離子與微粒釋放增加。Anderson 2008 的異物反應框架與腐蝕產物相連：離子與微粒既是化學刺激，也是免疫刺激。材料選擇因此要在力學、腐蝕、磨損、生物反應四個約束下同時求解，回到模型一的約束優化；任何單一指標的冠軍，都可能在另一個約束下出局。

The corrosion resistance of titanium alloy comes from the spontaneously formed TiO2 passive film, which can repassivate in an oxygen-containing environment after damage; stainless steel relies on a chromium oxide film, but in a chloride environment and under the oxygen-starved conditions of a crevice, the film, once locally broken, is hard to repair, producing pitting and crevice corrosion whose local penetration is far faster than the uniform rate. The Faraday conversion gives the average penetration of uniform corrosion, which is suitable for comparing materials by order of magnitude but not for predicting pitting life. Clinically, fretting corrosion must also be considered: at a modular tapered junction, micromotion repeatedly scrapes away the passive film, increasing the release of metal ions and particles. Anderson's (2008) foreign body reaction framework connects with corrosion products: ions and particles are both chemical stimuli and immune stimuli. Material selection must therefore be solved simultaneously under the four constraints of mechanics, corrosion, wear and biological response, returning to the constrained optimisation of Model 1; the champion on any single index may be eliminated under another constraint.

## 詳解 Worked Solutions

### 詳解 1：骨載荷份額
骨與鈦柄截面積相等時，骨份額 = 18/(18+110) = 14.1%，植入物承擔 85.9%。換成有效模量 20 GPa 的多孔鈦，骨份額 = 18/(18+20) = 47.4%。結論：降低有效模量比換合金更能減遮蔽，但要同時檢查多孔結構強度。

When bone and the titanium stem have equal cross-sectional areas, the bone share is 18/(18+110) = 14.1% and the implant carries 85.9%. Switching to porous titanium with an effective modulus of 20 GPa, the bone share is 18/(18+20) = 47.4%. Conclusion: lowering the effective modulus reduces shielding more than changing alloy, but the strength of the porous structure must be checked at the same time.

### 詳解 2：Ashby 指數選擇
輕而硬的拉桿用 E/ρ，輕而強的拉桿用 σ_y/ρ，受彎構件指數含平方根項。用錯指數等於用錯載荷模式：髖柄主要受彎與扭轉，只用 E/ρ 會高估陶瓷、低估韌性要求。先寫載荷模式，再選指數。

A light, stiff tie rod uses E/ρ, a light, strong tie rod uses σ_y/ρ, and the index for a member in bending contains a square-root term. Using the wrong index is using the wrong loading mode: a hip stem is mainly in bending and torsion, so using only E/ρ overvalues ceramics and undervalues the toughness requirement. Write down the loading mode first, then choose the index.

### 詳解 3：Mn 與質量先後
本體侵蝕中水先滲入整體，酯鍵隨機斷裂，Mn 立即下跌；質量要等鏈短至可溶寡聚體才流失，所以 Mn 先跌、質量後跌。強度跟 Mn 走，故出現質量未變、強度已喪失的危險窗口。

In bulk erosion, water first permeates the whole material and ester bonds break at random, so Mn falls immediately; mass is lost only once the chains are short enough to be soluble oligomers, so Mn falls first and mass later. Strength follows Mn, hence the dangerous window in which the mass is unchanged but the strength is already lost.

### 詳解 4：PLGA 比例與結晶度
乙醇酸較親水，提高其比例通常加快吸水與水解；但純 PGA 結晶度高，水難以滲入晶區，反而慢於非晶的 50:50 PLGA。速率由親水性與結晶度共同決定，非單調，這是常見考點。

Glycolic acid is more hydrophilic, so increasing its fraction usually speeds up water uptake and hydrolysis; but pure PGA is highly crystalline and water can hardly penetrate the crystalline regions, so it is slower than amorphous 50:50 PLGA. The rate is determined jointly by hydrophilicity and crystallinity and is non-monotonic, which is a common examination point.

### 詳解 5：自催化與尺寸
厚試樣中心酸性產物擴散路徑長，積聚催化水解，中心降解快於表面。設計含義：支架支柱厚度有臨界值，超過會異質崩塌；多孔通道與鹼性填料可緩解。薄膜數據不可直接外推。

In a thick specimen the acidic products at the centre have a long diffusion path and accumulate to catalyse hydrolysis, so the centre degrades faster than the surface. Design implication: scaffold strut thickness has a critical value, above which heterogeneous collapse occurs; porous channels and alkaline fillers can relieve this. Thin-film data cannot be extrapolated directly.

### 詳解 6：接觸角與細胞貼附
30 度親水表面通常較利蛋白質以有利構象吸附與細胞貼附；110 度疏水表面蛋白質易變性。但過度親水亦可能令蛋白層不穩定，中等親水約 40–70 度常最佳。答案不是越親水越好，而是存在窗口。

A hydrophilic surface at 30 degrees is usually more favourable for proteins to adsorb in a favourable conformation and for cells to attach; on a hydrophobic surface at 110 degrees proteins readily denature. But excessive hydrophilicity may also make the protein layer unstable, and moderate hydrophilicity of about 40–70 degrees is often best. The answer is not that more hydrophilic is better, but that a window exists.

### 詳解 7：Owens–Wendt 未知數
未知數是固體分散分量與極性分量共兩個，一種液體只給一條方程，無法聯立。兩種液體（其一極性近零）給兩條方程，解出兩分量。量測須報告遲滯與粗糙度，否則不可比較。

There are two unknowns, the solid's dispersive component and polar component, and one liquid gives only one equation, so they cannot be solved simultaneously. Two liquids (one of them with near-zero polarity) give two equations, from which the two components are obtained. Measurements must report hysteresis and roughness, otherwise they are not comparable.

### 詳解 8：Archard 與骨溶解
以 k=2.0×10⁻⁶ mm³/(N·m)、F=2100 N、每步 0.7 m 計，每步磨損 2.94×10⁻³ mm³，一千萬步約 29,400 mm³。但骨溶解還取決於微粒尺寸：0.1–1 μm 最具生物活性，體積相同、尺寸不同，臨床後果可差很遠。

With k=2.0×10⁻⁶ mm³/(N·m), F=2100 N and 0.7 m per step, the wear per step is 2.94×10⁻³ mm³ and ten million steps give about 29,400 mm³. But osteolysis also depends on particle size: 0.1–1 μm is the most biologically active range, and at the same volume a different size can lead to very different clinical consequences.

### 詳解 9：不鏽鋼點蝕
不鏽鋼均勻腐蝕率低，但氯離子與縫隙缺氧令鈍化膜局部破裂後難以修復，點蝕局部穿透快。鈦合金 TiO2 膜再鈍化能力強，故長期植入佔優。判讀腐蝕要看局部失效，不只看平均率。

Stainless steel has a low uniform corrosion rate, but chloride ions and oxygen starvation in crevices make the passive film hard to repair once it breaks locally, so the local penetration of pitting is fast. The TiO2 film of titanium alloy repassivates strongly, so it has the advantage for long-term implantation. In judging corrosion, look at local failure, not only at the average rate.

### 詳解 10：可降解支架證明
畫兩條曲線：支架強度隨 Mn 下降，組織強度隨癒合上升；要求任何時刻兩者之和大於生理載荷乘安全係數。用練習二的 kd 估算支架跌破失效線時間，再與組織承重時間對照，調整材料比例或支柱尺寸直至曲線不交叉出危險區。

Draw two curves: scaffold strength falling with Mn, and tissue strength rising with healing; require that at every moment their sum exceeds the physiological load multiplied by a safety factor. Use the kd from Exercise 2 to estimate when the scaffold falls below the failure line, compare that with the time at which the tissue can bear load, and adjust the material ratio or strut dimensions until the curves no longer cross into the danger zone.

## 總結與自我檢查 Summary and Self-Check

本週把生物材料選擇寫成約束優化：模量匹配對抗應力遮蔽，降解拓撲決定強度與質量的先後，蛋白質層翻譯表面化學，微粒生物學放大磨損後果，鈍化與點蝕決定長期腐蝕命運。四個程式練習分別量化這四組關係，輸出數字應與手算例一致：骨份額約 14.1%、PLGA 半衰期約 0.87 個月、表面能約 49.4 mN/m、千萬步磨損約 29,400 mm³。若任何一項對不上，先查單位。自我檢查時，試不用看文稿回答十條深度問題，並指出每條問題對應哪個心智模型；答不出來的，正是下週複習的起點。

This week, biomaterials selection has been written as constrained optimisation: modulus matching counters stress shielding, degradation topology decides the order of strength and mass loss, the protein layer translates surface chemistry, particle biology amplifies the consequences of wear, and passivation and pitting decide the long-term corrosion fate. The four code exercises quantify these four sets of relationships respectively, and their output numbers should agree with the hand-worked examples: a bone share of about 14.1%, a PLGA half-life of about 0.87 months, a surface energy of about 49.4 mN/m, and wear over ten million steps of about 29,400 mm³. If any of them does not match, check the units first. In self-checking, try answering the ten deep questions without looking at the text and point out which mental model each question corresponds to; the ones you cannot answer are exactly the starting point for next week's revision.

## References 參考文獻

- Anderson, J. M. (2008). Biological responses to materials. Annual Review of Materials Research, 38, 363–391.
- Archard, J. F. (1953). Contact and rubbing of flat surfaces. Journal of Applied Physics, 24, 981–988.
- Ashby, M. F. (2011). Materials Selection in Mechanical Design (4th ed.). Butterworth-Heinemann.
- Charnley, J. (1961). Arthroplasty of the hip: a new operation. The Lancet, 277, 1129–1132.
- Hench, L. L. (1971). Bioceramics and the origin of life. （生物活性玻璃經典工作，見 Hench & Wilson 1993 專著。）
- Huiskes, R., Weinans, H., & van Rietbergen, B. (1992). The relationship between stress shielding and bone resorption around total hip stems. Clinical Orthopaedics and Related Research, 274, 124–134.
- Kokubo, T., Kushitani, H., et al. (1990). Solutions able to reproduce in vivo surface-structure changes in bioactive glass-ceramic A-W. Journal of Biomedical Materials Research, 24, 721–734.
- Owens, D. K., & Wendt, R. C. (1969). Estimation of the surface free energy of polymers. Journal of Applied Polymer Science, 13, 1741–1747.
- Ratner, B. D. (2004). Biomaterials science: an interdisciplinary endeavor. （見 Ratner et al., Biomaterials Science, Academic Press。）
- von Burkersroda, F., Schedl, L., & Göpferich, A. (2002). Why degradable polymers undergo surface erosion or bulk erosion. Biomaterials, 23, 4221–4231.
- Willert, H. G., & Semlitsch, M. (1977). Reactions of the articular capsule to wear products of artificial joint prostheses. Journal of Biomedical Materials Research, 11, 157–164.
- Williams, D. F. (2008). On the mechanisms of biocompatibility. Biomaterials, 29, 2941–2953.
- Wolff, J. (1892). Das Gesetz der Transformation der Knochen. Berlin: Hirschwald.
