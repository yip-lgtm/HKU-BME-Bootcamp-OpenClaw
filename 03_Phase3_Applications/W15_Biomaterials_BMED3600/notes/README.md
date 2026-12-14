# Week 15 生物材料：結構與性質 Biomaterials — Structure and Properties

> **課程 Course**: BMED3600 — Biomaterials and Biosystems 生物材料與生物系統
> **週次 Week**: 15 of 24 | **階段 Phase**: 3 (Core BME Applications 核心生物醫學工程應用)
> **先修 Prerequisites**: Materials science 材料科學、cell biology 細胞生物學（Week 4）

## 導論 Introduction

生物材料不是「放進身體也不會壞的材料」這麼簡單。一件植入物同時是力學結構、化學界面和生物訊號來源：它要承受負荷而不斷裂，要在含氯離子、蛋白質和細胞的體液中維持表面穩定，還要引導周圍組織作出可接受的反應。土木工程中混凝土、鋼材與複合材料的分類和性質分析方法可以直接遷移過來，但多了一個決定性的維度——宿主反應。同一種鈦合金做髖關節柄時成功、做血液接觸表面時卻可能引發凝血，差別不在材料本身的強度，而在它與哪一種組織、以何種方式接觸。

A biomaterial is not simply "a material that does not fail inside the body." An implant is simultaneously a mechanical structure, a chemical interface and a source of biological signals: it must carry load without fracturing, keep its surface stable in body fluid full of chloride ions, proteins and cells, and steer the surrounding tissue toward an acceptable response. The classification and property-analysis methods used for concrete, steel and composites in civil engineering transfer directly, but with one decisive extra dimension — the host response. The same titanium alloy can succeed as a hip stem yet provoke clotting as a blood-contacting surface; the difference lies not in its strength but in which tissue it contacts and how.

本章圍繞五個核心心智模型展開：三大材料類別、表面性質與生物相容性、宿主反應與異物反應、腐蝕與水解降解、以及骨科關節置換。讀完之後，你應該能夠根據解剖位置和負荷條件初步選材，解釋接觸角和粗糙度為何影響蛋白質吸附與細胞黏附，預測纖維包囊和血栓形成的時序，比較金屬腐蝕與聚合物水解的動力學，並說明磨損顆粒如何導致骨溶解與無菌性鬆動。所有數值均為教學用的典型範圍，實際設計必須查閱製造商數據與標準測試結果。

This chapter is organised around five core mental models: the three material classes, surface properties and biocompatibility, host response and the foreign body reaction, degradation by corrosion and hydrolysis, and orthopaedic joint replacement. Afterwards you should be able to make a first-pass material selection for a given anatomical site and loading condition, explain why contact angle and roughness govern protein adsorption and cell adhesion, predict the time course of fibrous encapsulation and thrombosis, compare the kinetics of metallic corrosion and polymer hydrolysis, and explain how wear particles cause osteolysis and aseptic loosening. All numbers are typical teaching ranges; real design must consult manufacturer data and standardised test results.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English | 定義與典型數值 Definition and typical values |
|---|---|---|
| 彈性模量 | Elastic modulus, $E$ | 線彈性區應力與應變之比；皮質骨約 18 GPa Stiffness in the linear region; cortical bone about 18 GPa |
| 屈服強度 | Yield strength, $\sigma_y$ | 開始塑性變形的應力 Stress at which plastic deformation begins |
| 極限抗拉強度 | Ultimate tensile strength | 斷裂前最大工程應力 Maximum engineering stress before fracture |
| 疲勞強度 | Fatigue strength | 指定循環次數下不失效的最大應力 Maximum stress surviving a stated number of cycles |
| 斷裂韌性 | Fracture toughness, $K_{IC}$ | 抵抗裂紋擴展的能力 Resistance to crack propagation |
| 硬度 | Hardness, $H$ | 抵抗壓入塑性變形；金屬約 $H \approx 3\sigma_y$ Resistance to indentation; for metals $H \approx 3\sigma_y$ |
| 磨損率 | Wear rate | 線性穿透 mm/yr 或體積 mm³/Mcycle Linear penetration or volumetric loss per million cycles |
| 摩擦係數 | Coefficient of friction, $\mu$ | $\mu = F_{friction}/F_{normal}$ |
| 表面能 | Surface energy, $\gamma$ | 單位面積界面能，mN/m Interfacial energy per unit area |
| 接觸角 | Contact angle, $\theta$ | $\theta<90^\circ$ 親水、$\theta>90^\circ$ 疏水 Hydrophilic below 90°, hydrophobic above |
| 算術平均粗糙度 | Arithmetic roughness, $R_a$ | 輪廓高度偏差絕對值平均 Mean absolute profile-height deviation |
| 蛋白質吸附 | Protein adsorption | 植入後秒至分鐘內發生 Occurs within seconds to minutes of implantation |
| Vroman 效應 | Vroman effect | 高豐度蛋白先吸附、被高親和力蛋白取代 Abundant proteins adsorb first, then are displaced by higher-affinity ones |
| 生物相容性 | Biocompatibility | 在特定應用中引發適當宿主反應的能力 Ability to perform with an appropriate host response in a specific application |
| 生物活性 | Bioactivity | 主動與組織形成化學鍵結或引導反應 Active bonding to, or guidance of, tissue |
| 異物反應 | Foreign body reaction | 巨噬細胞、異物巨細胞與纖維包囊的慢性反應 Chronic response with macrophages, giant cells and a fibrous capsule |
| 纖維包囊 | Fibrous capsule | 植入物周圍膠原層，典型 50–500 μm Collagen layer around an implant, typically 50–500 μm |
| 骨整合 | Osseointegration | 活骨與植入物表面的直接結構性接觸 Direct structural contact between living bone and implant surface |
| 鈍化膜 | Passive film | 如 TiO₂、Cr₂O₃ 的保護性氧化層 Protective oxide such as TiO₂ or Cr₂O₃ |
| 點蝕 | Pitting corrosion | 氯離子局部攻破鈍化膜 Localised chloride attack through a passive film |
| 電偶腐蝕 | Galvanic corrosion | 兩種異金屬接觸加速陽極溶解 Dissimilar-metal contact accelerating anodic dissolution |
| 本體侵蝕 | Bulk erosion | 水滲透整體、材料處處降解 Water penetrates and degradation occurs throughout |
| 表面侵蝕 | Surface erosion | 降解由表面向內推進 Degradation proceeds inward from the surface |
| 應力遮蔽 | Stress shielding | 植入物分擔過多負荷使骨吸收 Implant carries too much load and bone resorbs |
| 骨溶解 | Osteolysis | 磨損顆粒引發的骨吸收 Particle-induced bone resorption |
| 超彈性 | Superelasticity | Nitinol 相變回復大應變 Large recoverable strain via phase transformation in Nitinol |

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：三大材料類別 Mental Model 1 — Three Material Classes

金屬、陶瓷和聚合物構成生物材料的三大類別，各自的強項幾乎互補。金屬提供高強度與韌性，適合承重骨科植入物和心血管器械；陶瓷硬度極高、耐磨且化學惰性，適合關節承重面和牙科，但脆性限制了它的結構用途；聚合物模量低、可加工、可降解，適合關節襯墊、縫線、藥物載體和軟組織修復。選材的第一步不是問「哪種材料最好」，而是問「這個位置的負荷、壽命和組織環境要求哪一組性質」。

Metals, ceramics and polymers form the three great classes of biomaterials, and their strengths are almost complementary. Metals offer high strength and toughness for load-bearing orthopaedic implants and cardiovascular devices; ceramics are extremely hard, wear-resistant and chemically inert, suiting joint bearing surfaces and dentistry, but their brittleness limits structural use; polymers have low modulus, are easy to process and can be made degradable, suiting joint liners, sutures, drug carriers and soft-tissue repair. The first step in selection is not "which material is best?" but "which bundle of properties do the load, lifetime and tissue environment at this site demand?"

| 合金 Alloy | $E$ (GPa) | $\sigma_y$ (MPa) | $\sigma_{ult}$ (MPa) | $\rho$ (g/cm³) | 主要用途 Key use |
|---|---|---|---|---|---|
| SS316L 不鏽鋼 | 190 | 215 | 505 | 8.0 | 暫時性植入物、骨板 Temporary implants, bone plates |
| Ti-6Al-4V 鈦合金 | 110 | 880 | 950 | 4.43 | 髖關節柄、牙科植入物 Hip stems, dental implants |
| CoCrMo 鈷鉻鉬 | 210 | 450 | 900 | 8.3 | 膝關節、支架 Knees, stents |
| Nitinol 鎳鈦 | 30–75 | 100–500 | — | 6.5 | 血管支架（超彈性）Vascular stents (superelastic) |
| Mg 合金 | 40–45 | 100–200 | 200–300 | 1.7 | 可降解支架、骨釘 Biodegradable stents, screws |

上表數值是退火或典型加工狀態的量級，冷加工可以大幅提高 SS316L 的屈服強度，熱處理也會改變 Ti-6Al-4V 的強度與延性。值得注意的是模量與強度並不平行：CoCrMo 和 SS316L 模量接近鋼的 200 GPa 量級，Ti-6Al-4V 只有約一半，鎂合金更接近骨的兩倍左右。模量決定植入物與骨之間如何分擔負荷，強度決定它會不會屈服或斷裂，兩者必須分開評估，這正是應力遮蔽問題的根源。

The values above are orders of magnitude for annealed or typical processed conditions; cold work can raise the yield strength of SS316L substantially, and heat treatment shifts the strength and ductility of Ti-6Al-4V. Note that modulus and strength do not move together: CoCrMo and SS316L sit near steel at about 200 GPa, Ti-6Al-4V is roughly half that, and magnesium alloys are only about twice as stiff as bone. Modulus decides how load is shared between implant and bone, strength decides whether it yields or breaks, and the two must be assessed separately — this distinction is the root of the stress-shielding problem.

| 陶瓷 Ceramic | $E$ (GPa) | 抗壓強度 (MPa) | 抗拉強度 (MPa) | 硬度 $H$ (GPa) |
|---|---|---|---|---|
| Al₂O₃ 氧化鋁 | 380 | 2000–4000 | 200–300 | 18–25 |
| ZrO₂ 氧化鋯 | 200 | 1500–2000 | 500–800 | 12–15 |
| HA 羥基磷灰石 | 80 | 500–1000 | 50–200 | 5–6 |
| 玻璃陶瓷 Glass-ceramic | 100 | 約 500 | 約 100 | 約 6 |

陶瓷的抗壓強度遠高於抗拉強度，這是脆性材料的典型不對稱性：裂紋在拉應力下張開、在壓應力下閉合。氧化鋯之所以比氧化鋁韌，是因為應力誘發的四方相到單斜相轉變會在裂紋尖端產生壓應力，阻礙裂紋擴展，這稱為相變增韌。羥基磷灰石的化學成分接近骨礦物，生物活性高但力學強度不足，所以通常做成鈦植入物表面的塗層，而不是獨立承重件。

Ceramics are far stronger in compression than in tension, the classic asymmetry of brittle materials: cracks open under tension and close under compression. Zirconia is tougher than alumina because a stress-induced tetragonal-to-monoclinic phase transformation generates compressive stress at the crack tip and resists crack growth, a mechanism called transformation toughening. Hydroxyapatite is chemically close to bone mineral and highly bioactive but mechanically weak, so it is normally used as a coating on titanium rather than as a stand-alone load-bearing part.

| 聚合物 Polymer | $E$ (GPa) | $\sigma_y$ (MPa) | 降解 Degradation | 主要用途 Key use |
|---|---|---|---|---|
| UHMWPE 超高分子量聚乙烯 | 0.5–1 | 20–30 | 無（惰性）None | 髖／膝承重面 Hip/knee bearing |
| PMMA 骨水泥 | 2–3 | 30–40 | 無 None | 骨水泥 Bone cement |
| PLA/PGA | 2–4 | 50–70 | 6–24 個月 months | 縫線、支架 Sutures, scaffolds |
| PLGA | 1–2 | 40–60 | 1–12 個月 months | 藥物微粒 Drug-delivery particles |
| Silicone 矽膠 | 0.001–0.01 | 5–10 | 無 None | 乳房植入物、引流管 Breast implants, shunts |
| PTFE | 約 0.5 | 10–20 | 無 None | 血管移植物、縫線 Vascular grafts, sutures |

聚合物的模量跨越三個數量級，從矽膠的千分之一 GPa 到 PLA 的數 GPa，幾乎覆蓋軟組織到骨的整個範圍。這種可調性是聚合物在藥物傳遞和組織工程中不可替代的原因，但代價是蠕變、應力鬆弛和對溫度與滅菌方式的敏感性。Ratner (2013) 主編的《Biomaterials Science》把這三類材料與宿主反應放在同一個框架中討論，Park and Lakes (2007) 則系統整理了力學性質數據，兩者都是本章數值的主要來源。

Polymer moduli span three orders of magnitude, from a thousandth of a gigapascal for silicone to several gigapascals for PLA, covering almost the whole range from soft tissue to bone. This tunability is why polymers are irreplaceable in drug delivery and tissue engineering, at the price of creep, stress relaxation and sensitivity to temperature and sterilisation method. Ratner (2013) and colleagues' *Biomaterials Science* treats all three classes and the host response within one framework, while Park and Lakes (2007) systematically tabulate mechanical property data; both are principal sources for the numbers in this chapter.

```mermaid
flowchart TD
    BM[Biomaterials 生物材料] --> M[Metals 金屬<br/>strength + toughness]
    BM --> C[Ceramics 陶瓷<br/>hardness + wear resistance]
    BM --> P[Polymers 聚合物<br/>compliance + degradability]
    BM --> CP[Composites 複合材料<br/>tailored combinations]
    M --> M1[SS316L E=190 GPa]
    M --> M2[Ti-6Al-4V E=110 GPa]
    M --> M3[CoCrMo E=210 GPa]
    M --> M4[Nitinol superelastic]
    M --> M5[Mg alloys degradable]
    C --> C1[Al2O3 bearing]
    C --> C2[ZrO2 tough ceramic]
    C --> C3[HA bioactive coating]
    P --> P1[UHMWPE joint liner]
    P --> P2[PMMA bone cement]
    P --> P3[PLA / PLGA degradable]
    P --> P4[Silicone soft tissue]
```

### 心智模型二：表面性質與生物相容性 Mental Model 2 — Surface Properties and Biocompatibility

組織永遠不會「看見」植入物的本體，它只接觸最外層幾奈米的表面。因此表面能、化學組成、粗糙度和電荷共同決定蛋白質如何吸附，而吸附的蛋白質層又決定細胞黏附、凝血和免疫反應。Young 方程式把固–氣、固–液和液–氣界面能與接觸角聯繫起來，是量化濕潤性的出發點。接觸角小於 90° 表示親水、液體容易鋪展；大於 90° 表示疏水；等於 0° 則是完全鋪展。

Tissue never "sees" the bulk of an implant; it contacts only the outermost few nanometres of surface. Surface energy, chemistry, roughness and charge therefore jointly determine how proteins adsorb, and the adsorbed protein layer in turn determines cell adhesion, clotting and immune response. Young's equation links the solid–vapour, solid–liquid and liquid–vapour interfacial energies to the contact angle and is the starting point for quantifying wettability. A contact angle below 90° means hydrophilic and easy spreading; above 90° means hydrophobic; 0° means complete spreading.

$$\gamma_{sv} = \gamma_{sl} + \gamma_{lv}\cos\theta \qquad\Longleftrightarrow\qquad \cos\theta = \frac{\gamma_{sv}-\gamma_{sl}}{\gamma_{lv}}$$

親水表面如組織培養聚苯乙烯（TCPS，接觸角約 30°）通常促進細胞黏附，疏水表面如 PTFE（約 110°）則減少蛋白質吸附和細胞附著，但「親水一定好」是過度簡化：過度親水會形成緊密結合的水層，反而阻礙蛋白質的黏附構象。Baier (1970) 提出臨界表面張力概念，發現生物黏附在中等表面能附近出現極小值，後來被稱為 Baier 曲線。Zisman 方法用一系列液體外推得到臨界表面張力 $\gamma_c$：PTFE 約 18 mN/m、聚乙烯約 31、聚苯乙烯約 33、PMMA 約 39、TiO₂ 約 40–50 mN/m。

Hydrophilic surfaces such as tissue-culture polystyrene (TCPS, contact angle about 30°) generally promote cell adhesion, while hydrophobic surfaces such as PTFE (about 110°) reduce protein adsorption and cell attachment — but "hydrophilic is always better" is an oversimplification: an excessively hydrophilic surface binds a tight water layer that can hinder proteins from adopting adhesive conformations. Baier (1970) introduced the critical surface tension concept and found that biological adhesion passes through a minimum at intermediate surface energy, later called the Baier curve. The Zisman method extrapolates from a series of liquids to a critical surface tension $\gamma_c$: about 18 mN/m for PTFE, 31 for polyethylene, 33 for polystyrene, 39 for PMMA and 40–50 mN/m for TiO₂.

$$\cos\theta = 1 + \beta(\gamma_c - \gamma_l), \qquad \Delta G_{adhesion} = \gamma_{sc} - \gamma_{sl} - \gamma_{cl}$$

表面粗糙度用算術平均粗糙度 $R_a$ 和均方根粗糙度 $R_q$ 描述，兩者都只是高度統計量，不包含形貌的空間資訊。經驗上，$R_a$ 約 0.1–0.5 μm 的拋光面減少細菌黏附；1–5 μm 是一般機加工植入面；5–50 μm 的多孔或噴砂酸蝕面促進骨長入；大於 50 μm 則進入組織工程支架的大孔範圍。粗糙度同時放大實際表面積和蛋白質吸附量，所以它與表面化學的效應常常糾纏在一起，實驗設計必須把兩者分開控制。

Surface roughness is described by the arithmetic average $R_a$ and the root-mean-square $R_q$, both of which are height statistics that carry no spatial information about topography. Empirically, polished surfaces at $R_a$ about 0.1–0.5 μm reduce bacterial adhesion; 1–5 μm is a typical machined implant finish; 5–50 μm porous or grit-blasted and acid-etched surfaces promote bone ingrowth; above 50 μm enters the macroporous range of tissue-engineering scaffolds. Roughness also amplifies true surface area and protein adsorption, so its effects are often entangled with surface chemistry, and experiments must control the two separately.

$$R_a = \frac{1}{n}\sum_{i=1}^{n}\left|z_i - \bar{z}\right|, \qquad R_q = \sqrt{\frac{1}{n}\sum_{i=1}^{n} z_i^2}$$

蛋白質吸附遵循 Vroman 效應：植入後數秒內，高豐度但親和力低的蛋白如白蛋白先佔據表面，隨後被豐度低但親和力高的纖維蛋白原、纖連蛋白和玻連蛋白逐步取代。最終呈現給細胞的，是這層動態交換後的蛋白質薄膜，細胞透過整合素受體識別其中的 RGD 等黏附序列。Andrade and Hlady (1986) 系統總結了蛋白質吸附的動力學與構象變化，指出吸附後蛋白質可能變性，暴露或掩蓋生物活性位點。

Protein adsorption follows the Vroman effect: within seconds of implantation, abundant but low-affinity proteins such as albumin occupy the surface first, and are then progressively displaced by scarcer, higher-affinity proteins such as fibrinogen, fibronectin and vitronectin. What cells ultimately encounter is this dynamically exchanged protein film, and they read adhesion sequences such as RGD in it through integrin receptors. Andrade and Hlady (1986) systematically reviewed the kinetics and conformational changes of protein adsorption, noting that adsorbed proteins may denature, exposing or hiding biologically active sites.

因此表面改性的目標通常是「選擇性」而非「最大化」吸附：骨植入物希望纖連蛋白和骨鈣素有利的構象，血管移植物希望抑制纖維蛋白原介導的血小板黏附並促進內皮化，抗菌表面則希望在不毒害宿主細胞的前提下減少細菌附著。電漿處理、陽極氧化生成 TiO₂ 奈米管、羥基磷灰石電漿噴塗、聚乙二醇接枝抗沾黏層，都是在不改變本體力學性質的前提下重寫這層界面語言的手段。

The goal of surface modification is therefore usually *selective* rather than *maximal* adsorption: bone implants want favourable conformations of fibronectin and osteocalcin, vascular grafts want to suppress fibrinogen-mediated platelet adhesion while promoting endothelialisation, and antibacterial surfaces want to reduce bacterial attachment without poisoning host cells. Plasma treatment, anodisation to form TiO₂ nanotubes, hydroxyapatite plasma spraying and polyethylene-glycol grafting as an anti-fouling layer are all ways of rewriting this interfacial language without changing bulk mechanical properties.

```mermaid
flowchart LR
    subgraph Wetting["Contact angle 接觸角"]
        D[Liquid drop 液滴] --> H1["theta > 90 deg<br/>hydrophobic 疏水<br/>PTFE about 110 deg"]
        D --> H2["theta < 90 deg<br/>hydrophilic 親水<br/>TCPS about 30 deg"]
        D --> H3["theta = 0 deg<br/>complete spreading 完全鋪展"]
    end
    subgraph Modification["Surface modification 表面改性"]
        S1[O2 plasma treatment] --> S2[higher gamma_c<br/>more cell adhesion]
        S3[Silane / methyl groups] --> S4[lower gamma_c<br/>less protein adsorption]
        S5[PEG grafting] --> S6[anti-fouling<br/>reduced thrombosis]
    end
    H2 --> S2
    H1 --> S4
```

### 心智模型三：宿主反應與異物反應 Mental Model 3 — Host Response and the Foreign Body Reaction

任何植入物都會引發宿主反應，問題只是程度和結局。Anderson (2001) 描述的時序至今仍是教學骨架：秒至分鐘內蛋白質吸附；數分鐘內血小板黏附與活化（對血液接觸器械尤其關鍵）；數小時內嗜中性球募集造成急性炎症並釋放活性氧；1–7 天單核球與巨噬細胞黏附，轉入慢性炎症；數週內巨噬細胞融合形成異物巨細胞；數週至數月成纖維細胞沉積膠原形成纖維包囊；最終達到相對穩定的平衡，包囊厚度典型為 50–500 μm。

Every implant provokes a host response; the only question is its degree and outcome. The sequence described by Anderson (2001) remains the teaching scaffold: protein adsorption within seconds to minutes; platelet adhesion and activation within minutes, especially critical for blood-contacting devices; neutrophil recruitment over hours causing acute inflammation and release of reactive oxygen species; monocyte and macrophage adhesion over 1–7 days marking chronic inflammation; macrophage fusion into foreign body giant cells over weeks; fibroblast collagen deposition forming a fibrous capsule over weeks to months; and finally a relatively stable equilibrium with a capsule typically 50–500 μm thick.

包囊厚度是生物相容性的粗略組織學指標：小於約 30 μm 視為優秀，30–100 μm 良好，100–200 μm 中等，大於 200 μm 提示慢性炎症。但厚度不是全部——包囊的血管化程度、膠原排列和肌成纖維細胞含量同樣重要。乳房植入物周圍的包囊若富含收縮性肌成纖維細胞，會逐漸收縮壓迫植入物，造成包囊攣縮，這是矽膠乳房植入物最常見的併發症之一，文獻報告比例因定義、追蹤期和植入位置而異，教學上常引用約 10–30% 的寬範圍。

Capsule thickness is a rough histological index of biocompatibility: below about 30 μm is excellent, 30–100 μm good, 100–200 μm moderate, and above 200 μm suggests chronic inflammation. But thickness is not everything — vascularisation, collagen organisation and myofibroblast content matter too. If the capsule around a breast implant is rich in contractile myofibroblasts it gradually squeezes the implant, causing capsular contracture, one of the commonest complications of silicone breast implants; reported rates vary with definition, follow-up and implant plane, and teaching texts often quote a broad range of about 10–30%.

巨噬細胞是這條反應鏈的樞紐。它們透過整合素黏附於吸附蛋白層，釋放 TNF-α、IL-1β、IL-6 等促炎細胞因子；在 IL-4 或 IL-13 刺激下融合為含數十個細胞核的異物巨細胞，釋放活性氧和水解酶，試圖降解無法吞噬的植入物表面，這種「受挫吞噬」會同時損傷周圍組織。近年研究強調巨噬細胞極化光譜：促炎表型與修復表型之間的平衡，決定了包囊是走向緻密隔離還是血管化整合。

Macrophages are the pivot of this reaction chain. They adhere to the adsorbed protein layer via integrins and release pro-inflammatory cytokines such as TNF-α, IL-1β and IL-6; under IL-4 or IL-13 stimulation they fuse into foreign body giant cells containing dozens of nuclei and release reactive oxygen species and hydrolytic enzymes in an attempt to degrade a surface they cannot engulf — this "frustrated phagocytosis" damages surrounding tissue as well. Recent work emphasises the macrophage polarisation spectrum: the balance between pro-inflammatory and reparative phenotypes decides whether the capsule becomes dense isolation or vascularised integration.

血液接觸器械還要面對血栓形成。外源性途徑由受損組織釋放的組織因子啟動，內源性（接觸）途徑由異物表面活化凝血因子 XII 啟動；血小板先經 GPIb/IX/V 受體黏附於吸附的 von Willebrand 因子，再經 GPIIb/IIIa 介導聚集。預防策略包括肝素塗層、促進內皮化、以及減少纖維蛋白原吸附的抗沾黏表面。Williams (2008) 重新定義生物相容性為「材料在特定應用中引發適當宿主反應的能力」，強調它不是材料固有屬性，而是材料—應用—宿主三者的關係。

Blood-contacting devices additionally face thrombosis. The extrinsic pathway is triggered by tissue factor from damaged tissue, the intrinsic (contact) pathway by activation of factor XII on the foreign surface; platelets first adhere via the GPIb/IX/V receptor to adsorbed von Willebrand factor, then aggregate via GPIIb/IIIa. Prevention strategies include heparin coatings, promoting endothelialisation, and anti-fouling surfaces that reduce fibrinogen adsorption. Williams (2008) redefined biocompatibility as "the ability of a material to perform with an appropriate host response in a specific application," stressing that it is not an intrinsic material property but a relation among material, application and host.

```mermaid
sequenceDiagram
    participant I as Implant 植入物
    participant P as Proteins 蛋白質
    participant N as Neutrophils 嗜中性球
    participant M as Macrophages 巨噬細胞
    participant F as Fibroblasts 成纖維細胞
    I->>P: seconds-minutes adsorption 吸附
    P->>N: hours acute inflammation 急性炎症
    N->>M: 1-7 days chronic inflammation 慢性炎症
    M->>M: weeks fusion into FBGC 融合為異物巨細胞
    M->>F: cytokines TNF-alpha IL-1 IL-6
    F->>I: weeks-months collagen capsule 膠原包囊
    Note over I,F: capsule 50-500 um, equilibrium or chronic inflammation
```

### 心智模型四：降解——腐蝕與水解 Mental Model 4 — Degradation: Corrosion and Hydrolysis

金屬在體液中的降解是電化學腐蝕。均勻腐蝕緩慢而可預測；點蝕是氯離子局部攻破鈍化膜，在 SS316L 這類靠 Cr₂O₃ 鈍化的合金上最危險，因為蝕坑深處酸化自催化；縫隙腐蝕發生在螺釘頭下等缺氧間隙；電偶腐蝕發生在兩種異金屬接觸時，較活潑的金屬加速溶解，例如不鏽鋼骨板配鈦螺釘。設計原則因此包括避免異金屬組合、消除縫隙、以及選擇鈍化膜穩定的合金。

Metal degradation in body fluid is electrochemical corrosion. Uniform corrosion is slow and predictable; pitting is localised chloride attack through the passive film and is most dangerous on alloys passivated by Cr₂O₃ such as SS316L, because acidification inside the pit is autocatalytic; crevice corrosion occurs in oxygen-depleted gaps such as under screw heads; galvanic corrosion occurs when two dissimilar metals touch, accelerating dissolution of the more active one, as with a stainless plate and titanium screws. Design rules therefore include avoiding dissimilar-metal combinations, eliminating crevices, and choosing alloys with stable passive films.

法拉第定律把腐蝕電流密度換算為穿透速率，其中 $K$ 是單位換算常數，$i_{corr}$ 是腐蝕電流密度，$M$ 是原子量，$n$ 是價電子數，$\rho$ 是密度。由極化電阻估計腐蝕電流時常用 Stern–Geary 關係 $i_{corr}=B/R_p$，$B$ 對許多活性金屬約為 0.026 V。典型穿透速率量級為：鈦合金小於 0.02 mm/yr、CoCrMo 約 0.01–0.1 mm/yr、被動狀態的 SS316L 約 0.1–0.5 mm/yr、鎂合金約 0.5–2 mm/yr——最後一項正是可降解金屬既誘人又難控制的原因。

Faraday's law converts corrosion current density into penetration rate, where $K$ is a unit-conversion constant, $i_{corr}$ the corrosion current density, $M$ the atomic weight, $n$ the number of valence electrons and $\rho$ the density. Corrosion current is often estimated from polarisation resistance by the Stern–Geary relation $i_{corr}=B/R_p$, with $B$ about 0.026 V for many active metals. Typical penetration rates are below 0.02 mm/yr for titanium alloys, about 0.01–0.1 mm/yr for CoCrMo, about 0.1–0.5 mm/yr for passive SS316L, and about 0.5–2 mm/yr for magnesium alloys — the last being exactly why biodegradable metals are both attractive and hard to control.

$$CR = \frac{K \cdot i_{corr} \cdot M}{n \cdot \rho}, \qquad i_{corr} = \frac{B}{R_p}$$

鈦合金的耐蝕性來自自發形成的 TiO₂ 鈍化膜，厚度約數奈米至數十奈米，在寬廣 pH 範圍內穩定且破損後能快速再鈍化。SS316L 的 Cr₂O₃ 膜在含氯環境中則容易局部破裂，蝕坑內氯離子濃集、pH 下降，形成自維持的酸性微環境。鎂合金腐蝕時釋放氫氣和氫氧根，局部鹼化與氣泡形成是其臨床應用的主要障礙，合金化、塗層和表面處理都在試圖把腐蝕速率壓到組織癒合所需的窗口內。

The corrosion resistance of titanium alloys comes from a spontaneously formed TiO₂ passive film, a few to a few tens of nanometres thick, stable over a wide pH range and able to repassivate quickly after damage. The Cr₂O₃ film on SS316L, by contrast, breaks down locally in chloride environments; chloride concentrates and pH falls inside the pit, creating a self-sustaining acidic microenvironment. Magnesium alloys release hydrogen gas and hydroxide as they corrode, and local alkalinisation plus bubble formation are the main barriers to clinical use; alloying, coatings and surface treatments all aim to squeeze the corrosion rate into the window tissue healing requires.

聚合物降解以水解和酶解為主。PLA、PGA、PLGA 的酯鍵被水切斷，生成乳酸和乙醇酸，最終進入三羧酸循環代謝為二氧化碳和水。關鍵區別在本體侵蝕與表面侵蝕：本體侵蝕中水滲透整個材料、處處同時斷鏈，分子量先下降、質量後損失，力學強度可能突然崩塌；表面侵蝕中降解只在表面進行，如聚酸酐和聚原酸酯，器件保持幾何形狀而尺寸逐漸縮小，藥物釋放接近零級動力學。

Polymer degradation is dominated by hydrolysis and enzymatic cleavage. Water cuts the ester bonds of PLA, PGA and PLGA to lactic and glycolic acid, which ultimately enter the tricarboxylic acid cycle and are metabolised to carbon dioxide and water. The key distinction is bulk versus surface erosion: in bulk erosion water penetrates the whole material and chains break everywhere at once, so molecular weight falls before mass is lost and mechanical strength can collapse suddenly; in surface erosion, as with polyanhydrides and poly(orthoesters), degradation occurs only at the surface, the device keeps its geometry while shrinking, and drug release approaches zero-order kinetics.

一級水解動力學是最常用的教學模型，數均分子量隨時間指數衰減，半衰期由速率常數決定。但真實 PLGA 還存在自催化：降解產生的羧基在器件內部累積、降低局部 pH、加速進一步水解，所以厚器件內部往往比表面降解更快，形成中空結構。PLGA 共聚比例調節降解時間的經驗範圍為：50:50 約 1–2 個月、75:25 約 4–5 個月、85:15 約 5–6 個月、純 PLA 超過 12 個月；實際時間還受分子量、結晶度、器件尺寸和植入位置影響。

First-order hydrolysis is the standard teaching model, with number-average molecular weight decaying exponentially and half-life set by the rate constant. Real PLGA also autocatalyses: carboxylic end groups generated by degradation accumulate inside the device, lower local pH and accelerate further hydrolysis, so thick devices often degrade faster inside than at the surface and become hollow. Empirical degradation times by PLGA ratio are about 1–2 months for 50:50, 4–5 months for 75:25, 5–6 months for 85:15 and over 12 months for pure PLA; actual times also depend on molecular weight, crystallinity, device size and implantation site.

$$M_n(t) = M_{n,0}\, e^{-k_d t}, \qquad t_{50\%} = \frac{\ln 2}{k_d}, \qquad \frac{dm}{dt} = -k_m\,(m - m_\infty)$$

```mermaid
stateDiagram-v2
    [*] --> Intact: implantation 植入
    Intact --> WaterUptake: water ingress 吸水
    WaterUptake --> BulkErosion: PLA PGA PLGA
    WaterUptake --> SurfaceErosion: polyanhydrides
    BulkErosion --> MwLoss: molecular weight falls 分子量下降
    MwLoss --> MassLoss: autocatalytic mass loss 自催化質量損失
    SurfaceErosion --> Shrinking: geometry retained 保持形狀
    Shrinking --> MassLoss
    MassLoss --> Resorbed: CO2 and water 二氧化碳與水
    Resorbed --> [*]
```

### 心智模型五：骨科生物材料與關節置換 Mental Model 5 — Orthopaedic Biomaterials and Joint Replacement

全髖關節置換是材料組合的經典案例：髖臼杯是鈦外殼加 UHMWPE 內襯，股骨頭是 CoCrMo 或陶瓷（Al₂O₃／ZrO₂ 增韌氧化鋁），股骨柄多為 Ti-6Al-4V，骨水泥是含約 20% 硫酸鋇顯影劑的 PMMA。每一件都針對不同功能選材——外殼要骨長入、內襯要低摩擦磨損、股骨頭要硬而光滑、柄要疲勞強度、骨水泥要填充不規則間隙並即時固定。這種「功能分解、分別選材」正是複合器械設計的核心思想。

Total hip replacement is the classic case of material combination: the acetabular cup is a titanium shell with a UHMWPE liner, the femoral head is CoCrMo or ceramic (Al₂O₃ or zirconia-toughened alumina), the femoral stem is usually Ti-6Al-4V, and bone cement is PMMA containing about 20% barium sulfate as a radiopacifier. Each part is chosen for a different function — the shell for bone ingrowth, the liner for low-friction wear, the head for hardness and smoothness, the stem for fatigue strength, the cement for filling irregular gaps and immediate fixation. This "decompose the function, select per part" approach is the core idea of composite device design.

全膝關節置換的股骨組件多為 CoCrMo，脛骨組件是 UHMWPE 墊片置於鈦或 CoCrMo 底板上，髕骨扣多為全 UHMWPE。膝關節的接觸應力比髖關節高、運動學更複雜，UHMWPE 墊片的疲勞分層曾是早期設計的主要失效模式。Charnley 在 1960 年代開創低摩擦關節成形術，把 UHMWPE 引入髖關節承重面，奠定了現代關節置換的基礎；此後半世紀的改進主要圍繞減少 UHMWPE 磨損和改善固定方式。

In total knee replacement the femoral component is usually CoCrMo, the tibial component is a UHMWPE insert on a titanium or CoCrMo baseplate, and the patellar button is usually all-UHMWPE. Knee contact stresses are higher and kinematics more complex than in the hip, and fatigue delamination of the UHMWPE insert was a major failure mode of early designs. Charnley pioneered low-friction arthroplasty in the 1960s and introduced UHMWPE as the hip bearing surface, laying the foundation of modern joint replacement; the following half-century of improvement has centred on reducing UHMWPE wear and improving fixation.

磨損機制分為磨粒磨損、黏著磨損、第三體磨損和疲勞磨損。Archard 方程把磨損體積與負荷、滑動距離成正比、與較軟材料硬度成反比，比例常數為磨損係數。線性穿透速率的典型量級為：傳統金屬對 UHMWPE 約 0.05–0.2 mm/yr，高交聯 UHMWPE 約 0.02–0.05 mm/yr，陶瓷對陶瓷約 0.005–0.01 mm/yr。注意線性速率與體積速率不可混用，股骨頭直徑越大，同一線性穿透對應的體積越大。

Wear mechanisms divide into abrasive, adhesive, third-body and fatigue wear. The Archard equation makes wear volume proportional to load and sliding distance and inversely proportional to the hardness of the softer material, with the wear coefficient as the constant of proportionality. Typical linear penetration rates are about 0.05–0.2 mm/yr for conventional metal-on-UHMWPE, about 0.02–0.05 mm/yr for highly crosslinked UHMWPE, and about 0.005–0.01 mm/yr for ceramic-on-ceramic. Note that linear and volumetric rates must not be conflated: the larger the femoral head, the larger the volume corresponding to the same linear penetration.

$$V = \frac{K \cdot W \cdot L}{H}, \qquad d = \frac{V}{A} = \frac{K \cdot W \cdot L}{H \cdot A}$$

磨損顆粒的生物學後果比磨損本身更重要。0.1–10 μm 的 UHMWPE 顆粒被巨噬細胞吞噬後引發 TNF-α 等因子釋放，經 RANKL 通路活化破骨細胞，造成假體周圍骨溶解和無菌性鬆動，這是晚期翻修手術的主要原因。金屬對金屬髖關節曾因低體積磨損受青睞，但金屬離子和奈米顆粒引發的淋巴細胞主導反應（ALVAL）導致多款產品退市，Jacobs and colleagues (2006) 等研究記錄了這一教訓：低磨損不等於低生物反應。

The biological consequence of wear particles matters more than wear itself. UHMWPE particles of 0.1–10 μm are phagocytosed by macrophages, triggering release of TNF-α and other factors that activate osteoclasts via the RANKL pathway, causing periprosthetic osteolysis and aseptic loosening — the leading cause of late revision surgery. Metal-on-metal hips were once favoured for low volumetric wear, but lymphocyte-dominated reactions (ALVAL) to metal ions and nanoparticles forced several products off the market; work by Jacobs and colleagues (2006) and others documents the lesson that low wear does not equal low biological response.

應力遮蔽是另一個長期問題。Ti-6Al-4V 模量 110 GPa 對皮質骨約 18 GPa，比值約 6.1；股骨柄分擔過多負荷，近端股骨應變下降，骨按 Wolff 定律重塑吸收，嚴重時導致柄周圍骨量流失。對策包括多孔塗層促進骨長入分擔負荷、較低模量的 β 型鈦合金（約 55–80 GPa）、以及柄的幾何設計把負荷傳回近端。硬度方面，氧化鋁維氏硬度約 1800、CoCr 約 300–400、UHMWPE 極低，硬陶瓷對軟 UHMWPE 的組合讓聚合物以塑性變形保護對偶面。

Stress shielding is the other long-term problem. Ti-6Al-4V at 110 GPa against cortical bone at about 18 GPa gives a ratio of about 6.1; the stem carries too much load, proximal femoral strain falls, and bone remodels away following Wolff's law, in severe cases causing periprosthetic bone loss. Countermeasures include porous coatings that promote load-sharing bone ingrowth, lower-modulus beta titanium alloys (about 55–80 GPa), and stem geometries that return load to the proximal femur. In hardness terms, alumina is about HV 1800, CoCr about HV 300–400 and UHMWPE extremely low; pairing hard ceramic against soft UHMWPE lets the polymer protect the counterface by plastic deformation.

$$\text{Modulus mismatch ratio} = \frac{E_{implant}}{E_{bone}} = \frac{110\ \text{GPa}}{18\ \text{GPa}} \approx 6.1, \qquad H \approx 3\,\sigma_{yield}$$

```mermaid
flowchart TD
    subgraph THR["Total hip replacement 全髖置換"]
        Cup[Acetabular cup 髖臼杯] --> Shell[Ti shell porous coating<br/>bone ingrowth 骨長入]
        Shell --> Liner[UHMWPE liner 內襯<br/>wear surface 磨損面]
        Head[Femoral head 股骨頭<br/>CoCrMo or ceramic 28-36 mm] --> Liner
        Stem[Femoral stem 股骨柄<br/>Ti-6Al-4V E=110 GPa] --> Shield[stress shielding<br/>應力遮蔽]
    end
    subgraph Debris["Wear debris pathway 磨損顆粒通路"]
        Particles[UHMWPE particles 0.1-10 um] --> Macro[Macrophage phagocytosis<br/>巨噬細胞吞噬]
        Macro --> Cyto[TNF-alpha IL-1 IL-6]
        Cyto --> Osteo[Osteoclast activation<br/>破骨細胞活化]
        Osteo --> Lysis[Osteolysis 骨溶解]
        Lysis --> Loose[Aseptic loosening<br/>無菌性鬆動]
    end
    Liner --> Particles
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：生物惰性還是可吸收 Fundamental Disagreement 1 — Bioinert versus Bioresorbable

支持生物惰性材料的最強論證是可預測性。不鏽鋼、鈦、氧化鋁和 UHMWPE 不與組織形成化學鍵，組織以纖維包囊或骨長入的方式適應它們，力學性質在數十年尺度上基本不變。對髖關節柄、牙科植入物這類要求二十年以上服役的承重件，任何降解都意味著強度隨時間不可控地下降，而降解速率又受患者個體差異影響，設計安全裕度難以保證。臨床註冊數據也主要來自惰性材料，證據基礎最厚。

The strongest argument for bioinert materials is predictability. Stainless steel, titanium, alumina and UHMWPE form no chemical bond with tissue; tissue adapts to them by fibrous encapsulation or bone ingrowth, and their mechanical properties stay essentially constant over decades. For load-bearing parts such as hip stems and dental implants that must serve twenty years or more, any degradation means strength falling uncontrollably with time, at a rate that varies between patients, making design safety margins hard to guarantee. Clinical registry data also come mainly from inert materials, giving them the thickest evidence base.

支持可吸收材料的最強論證是「用完即消失」。PLA、PGA、PLGA 和鎂合金在組織癒合期間提供支撐，之後降解消失，不留下永久異物，免除二次取出手術，也消除長期感染灶和應力遮蔽的源頭。對縫線、藥物載體、骨支架和血管支架，永久存在本身就是缺點：支架在血管重塑完成後只剩下血栓和再狹窄的風險。可吸收支架的設計目標正是把支撐時間與癒合時間匹配。

The strongest argument for bioresorbable materials is "disappear when done." PLA, PGA, PLGA and magnesium alloys provide support while tissue heals and then degrade away, leaving no permanent foreign body, avoiding removal surgery and eliminating a long-term nidus for infection and stress shielding. For sutures, drug carriers, bone scaffolds and vascular stents, permanent presence is itself the defect: once vessel remodelling is complete, a stent leaves only thrombosis and restenosis risk. The design goal of a resorbable stent is precisely to match support time to healing time.

反方對可吸收材料的質疑集中在降解產物和速率控制：PLGA 酸性產物可引發局部炎症，鎂腐蝕釋放氫氣，強度衰減曲線與組織強度增長曲線若不重疊會出現「強度低谷」。反方對惰性材料的質疑則是包囊隔離和長期磨損顆粒。綜合判斷是按服役期分工：永久承重用惰性或生物活性塗層，暫時支撐和藥物傳遞用可吸收，生物活性玻璃和羥基磷灰石塗層等「生物互動」材料則試圖在降解的同時主動與骨鍵結，Hench (1991) 的生物活性玻璃工作是這一方向的源頭。

Critics of resorbables focus on degradation products and rate control: acidic PLGA products can provoke local inflammation, magnesium corrosion releases hydrogen, and if the strength-decay curve and tissue-strength-gain curve fail to overlap, a "strength valley" appears. Critics of inert materials point to capsular isolation and long-term wear particles. The synthesis is division of labour by service life: permanent load-bearing uses inert materials or bioactive coatings, temporary support and drug delivery use resorbables, and "biointeractive" materials such as bioactive glass and hydroxyapatite coatings try to bond actively with bone while degrading — the direction pioneered by Hench (1991) with bioactive glass.

### 根本分歧二：金屬還是陶瓷承重面 Fundamental Disagreement 2 — Metal versus Ceramic Bearing Surfaces

支持金屬對 UHMWPE 的最強論證是五十年臨床紀錄和手術容錯性。CoCrMo 股骨頭不易碎裂，對髖臼杯安放角度的偏差較寬容，成本較低，翻修時處理經驗豐富。交聯 UHMWPE 出現後，傳統組合的磨損已大幅下降，許多註冊數據顯示其長期存活率與陶瓷組合接近。對高齡、低活動量患者，磨損從來不是限制壽命的因素，脫位和感染才是，選最熟悉的組合最合理。

The strongest argument for metal-on-UHMWPE is fifty years of clinical record and surgical forgiveness. CoCrMo heads do not shatter, tolerate imperfect cup positioning better, cost less, and surgeons have deep revision experience with them. Since crosslinked UHMWPE arrived, wear of the traditional couple has fallen sharply, and many registry datasets show long-term survivorship close to ceramic couples. For older, low-demand patients wear was never the life-limiting factor — dislocation and infection are — so choosing the most familiar couple is rational.

支持陶瓷的最強論證是磨損量級和化學惰性。陶瓷對陶瓷的線性磨損約為傳統組合的十分之一，不釋放金屬離子，表面親水、潤滑性好、抗刮傷。年輕高活動量患者預期壽命長、步數多，累積磨損顆粒是其翻修主因，陶瓷的低磨損直接針對這一風險。氧化鋯增韌氧化鋁把碎裂率壓到很低，現代陶瓷的脆性風險已遠低於早期氧化鋁。

The strongest argument for ceramic is wear magnitude and chemical inertness. Ceramic-on-ceramic linear wear is roughly a tenth of the traditional couple, it releases no metal ions, and its surface is hydrophilic, well lubricated and scratch-resistant. Young, active patients live longer and take more steps, so cumulative wear particles are their main revision driver, and ceramic's low wear targets exactly that risk. Zirconia-toughened alumina has pushed fracture rates very low, so modern ceramic brittleness risk is far below that of early alumina.

陶瓷的反方論證包括碎裂後果嚴重、陶瓷對陶瓷可能產生異響（squeaking）、對安放角度敏感和價格高。金屬的反方論證包括金屬離子釋放和 UHMWPE 顆粒骨溶解。目前的主流折衷是陶瓷頭對高交聯 UHMWPE：保留低磨損和無金屬離子，同時用聚合物內襯吸收衝擊、避免陶瓷碎裂和異響。純陶瓷對陶瓷多保留給年輕高需求患者。這一分歧的實質是「以哪種失效模式換取哪種失效模式」，沒有免費的選擇。

The case against ceramic includes the severe consequences of fracture, possible squeaking in ceramic-on-ceramic couples, sensitivity to positioning, and price. The case against metal includes metal-ion release and UHMWPE-particle osteolysis. The current mainstream compromise is a ceramic head on highly crosslinked UHMWPE: it keeps low wear and no metal ions while the polymer liner absorbs impact and avoids ceramic fracture and squeaking. Pure ceramic-on-ceramic is reserved mostly for young, high-demand patients. The essence of this disagreement is trading one failure mode for another; there is no free choice.

### 根本分歧三：改表面還是改本體 Fundamental Disagreement 3 — Surface Modification versus Bulk Material Change

支持表面改性的最強論證是解耦：本體負責強度、韌性和疲勞，表面負責生物反應，兩者分別優化。電漿處理、離子注入、PVD 塗層如 TiN 和類金剛石碳、陽極氧化 TiO₂ 奈米管、羥基磷灰石電漿噴塗，都能在保留鈦合金本體性質的同時改變蛋白質吸附和骨整合。改性層薄、工藝成熟、監管路徑相對清晰，是大多數產品迭代的首選。

The strongest argument for surface modification is decoupling: the bulk provides strength, toughness and fatigue resistance while the surface governs biological response, and each is optimised separately. Plasma treatment, ion implantation, PVD coatings such as TiN and diamond-like carbon, anodised TiO₂ nanotubes and hydroxyapatite plasma spraying all change protein adsorption and osseointegration while preserving the titanium bulk. The modified layer is thin, the processes are mature and the regulatory path is relatively clear, making this the first choice for most product iterations.

支持改本體材料的最強論證是表面改性治標不治本：塗層可能剝落、磨穿或在滅菌和植入摩擦中受損，一旦露出基底，生物反應立刻回到未改性狀態；而且有些性質如整體模量、降解速率和磁共振相容性根本無法靠表面層改變。需要低模量貫穿整個器件時，只能用多孔鈦、β 型鈦合金或複合材料重做本體；需要可降解時，表面塗層再好也救不了不降解的基底。

The strongest argument for changing the bulk material is that surface modification treats symptoms: coatings can delaminate, wear through or be damaged by sterilisation and insertion friction, and once substrate is exposed the biological response reverts instantly; moreover some properties — overall modulus, degradation rate, MRI compatibility — cannot be changed by a surface layer at all. When low modulus is needed through the whole device, only porous titanium, beta titanium alloys or composites will do; when degradability is needed, no coating rescues a non-degrading substrate.

綜合判斷取決於失效模式的歸屬：若本體力學已滿足要求、問題只在界面反應，先改表面；若問題在模量匹配、降解時序或整體化學組成，必須改本體。實務上兩者常疊加，例如多孔鈦髖臼杯（本體結構改變）再加羥基磷灰石塗層（表面改性）。評估任何方案時都要問：改性層在十年磨損和腐蝕後還在不在，剝落的碎片去哪裡，這兩個問題決定了表面方案的真實壽命。

The synthesis depends on where the failure mode lives: if bulk mechanics already meet requirements and the problem is only interfacial response, modify the surface first; if the problem is modulus matching, degradation timing or overall chemistry, the bulk must change. In practice the two are often stacked, as in a porous titanium cup (bulk structural change) plus a hydroxyapatite coating (surface modification). For any proposal, ask whether the modified layer survives ten years of wear and corrosion and where delaminated fragments go; those two questions determine the real lifetime of a surface solution.

```mermaid
graph TD
    Q{Where is the failure mode?<br/>失效模式在哪裡?} -->|Interface only 界面| S[Surface modification<br/>plasma, PVD, HA spray]
    Q -->|Modulus / degradation<br/>模量或降解| B[Bulk change<br/>porous Ti, beta alloy, composite]
    S --> S1[Check delamination<br/>檢查剝落]
    S --> S2[Check wear-through<br/>檢查磨穿]
    B --> B1[Check new failure modes<br/>檢查新失效模式]
    B --> B2[Check manufacturability<br/>檢查可製造性]
    S1 --> D[Combined design<br/>組合設計]
    B1 --> D
```

## 十個深度問題 Ten Deep Questions

1. 深度問題一：UHMWPE 為何需要γ射線交聯來提高耐磨性，交聯與氧化降解之間有何權衡？Deep question 1: Why does UHMWPE need gamma-radiation crosslinking for wear resistance, and what is the trade-off with oxidative degradation?
2. 深度問題二：PLGA 50:50 微粒分子量 50,000 Da，一級降解常數 $k_d=0.5$ month⁻¹，多久降到 10,000 Da 的力學失效門檻？Deep question 2: A PLGA 50:50 particle starts at 50,000 Da with $k_d=0.5$ month⁻¹; how long until it reaches the 10,000 Da mechanical-failure threshold?
3. 深度問題三：為何 Ti-6Al-4V 的 TiO₂ 層提供穩定耐蝕性，而 SS316L 在氯環境中易點蝕？Deep question 3: Why does the TiO₂ layer on Ti-6Al-4V give stable corrosion resistance while SS316L pits in chloride?
4. 深度問題四：Ti-6Al-4V 髖柄（110 GPa）與皮質骨（18 GPa）的模量失配比是多少，對骨重塑有何後果？Deep question 4: What is the modulus mismatch ratio between a Ti-6Al-4V stem (110 GPa) and cortical bone (18 GPa), and what follows for remodelling?
5. 深度問題五：Vroman 效應為何對設計重要，如何設計選擇性吸附纖連蛋白的表面？Deep question 5: Why does the Vroman effect matter for design, and how would you design a surface for selective fibronectin adsorption?
6. 深度問題六：羥基磷灰石骨整合的機制是什麼，為何電漿噴塗 HA 比裸鈦更利於骨鍵結？Deep question 6: What is the mechanism of hydroxyapatite osseointegration, and why does plasma-sprayed HA bond bone better than bare titanium?
7. 深度問題七：比較 PLA 本體水解與聚酸酐表面侵蝕，差異如何影響藥物傳遞？Deep question 7: Compare PLA bulk hydrolysis with polyanhydride surface erosion; how does the difference affect drug delivery?
8. 深度問題八：ePTFE 血管移植物節間距 30 μm，內皮化的最佳節間距是多少，為什麼？Deep question 8: An ePTFE graft has internodal distance 30 μm; what internodal distance is optimal for endothelialisation, and why?
9. 深度問題九：「生物相容性」與「生物活性」有何區別，各舉一個骨修復例子。Deep question 9: What distinguishes biocompatibility from bioactivity? Give a bone-repair example of a bioactive material.
10. 深度問題十：矽膠乳房植入物包囊攣縮，提出兩種表面改性策略並解釋生物機制。Deep question 10: For capsular contracture around silicone breast implants, propose two surface-modification strategies and explain their biomechanisms.

## 深度探討 Deep Dives

### Deep Dive 1：交聯 UHMWPE 的分子圖像 Deep Dive 1 — The Molecular Picture of Crosslinked UHMWPE

UHMWPE 的磨損主要來自表面分子鏈被對偶面拉出、取向和斷裂。γ射線或電子束輻照產生自由基，自由基彼此結合形成交聯網絡，把長鏈鎖在一起，表面鏈難以被拉出，磨損率因此下降數倍。劑量越高交聯越密，但殘留自由基會與氧反應，引發氧化鏈斷裂，使材料變脆——這正是早期 γ 射線空氣滅菌 UHMWPE 在體內氧化失效的原因。現代工藝用輻照後熔融或退火消除自由基，或摻入維生素 E 作為抗氧化劑，在交聯與抗氧化之間取得平衡。

UHMWPE wear arises mainly from surface chains being pulled out, oriented and broken by the counterface. Gamma or electron-beam irradiation generates free radicals that combine into a crosslinked network, locking the long chains together so surface chains resist pull-out and wear rate falls severalfold. Higher dose means denser crosslinking, but residual radicals react with oxygen and drive oxidative chain scission that embrittles the material — exactly why early gamma-in-air sterilised UHMWPE oxidised and failed in vivo. Modern processing melts or anneals after irradiation to quench radicals, or blends in vitamin E as an antioxidant, balancing crosslinking against oxidation resistance.

### Deep Dive 2：蛋白質層作為「真實表面」 Deep Dive 2 — The Protein Layer as the Real Surface

細胞整合素結合的不是材料原子，而是吸附蛋白質的黏附序列，所以蛋白質層的組成、構象和力學呈現方式才是「真實表面」。同一種纖連蛋白，吸附在親水面和疏水面時摺疊方式不同，RGD 序列的暴露程度隨之改變，細胞黏附強度可以相差數倍。設計選擇性吸附的思路包括：預吸附或共價固定目標蛋白、接枝 RGD 肽段繞過吸附競爭、用抗沾黏背景加特異性配體做「隱形加信標」表面。Ratner (1993) 的表面改性綜述系統整理了這些策略。

Cell integrins bind not material atoms but adhesion sequences in adsorbed proteins, so the composition, conformation and mechanical presentation of the protein layer constitute the "real surface." The same fibronectin folds differently on hydrophilic versus hydrophobic surfaces, changing RGD exposure and altering cell adhesion strength severalfold. Strategies for selective adsorption include pre-adsorbing or covalently fixing the target protein, grafting RGD peptides to bypass adsorption competition, and building "stealth plus beacon" surfaces with an anti-fouling background and specific ligands. Ratner (1993) systematically reviewed these surface-modification strategies.

### Deep Dive 3：鎂合金降解的氣體與鹼化問題 Deep Dive 3 — Gas and Alkalinisation in Magnesium Degradation

鎂腐蝕反應生成氫氧化鎂和氫氣，每溶解一摩爾鎂釋放一摩爾氫氣。若腐蝕太快，氫氣在組織中形成氣泡腔，局部 pH 上升，兩者都阻礙癒合並引發炎症。控制手段包括合金化（Ca、Zn、稀土元素調節腐蝕電位）、表面塗層（氟化物、羥基磷灰石、聚合物）延緩初期腐蝕、以及幾何設計使氣體能擴散排出。評價可降解金屬不能只看失重速率，必須同時量測氫氣釋放、pH 變化和力學強度保持曲線。

Magnesium corrosion produces magnesium hydroxide and hydrogen gas, one mole of hydrogen per mole of magnesium dissolved. If corrosion is too fast, hydrogen forms gas pockets in tissue and local pH rises, both hindering healing and provoking inflammation. Controls include alloying (Ca, Zn and rare-earth elements tuning corrosion potential), surface coatings (fluoride, hydroxyapatite, polymers) delaying early corrosion, and geometries that let gas diffuse away. Evaluating a biodegradable metal requires measuring hydrogen evolution, pH change and strength-retention curves, not mass-loss rate alone.

$$\mathrm{Mg + 2H_2O \rightarrow Mg(OH)_2 + H_2\uparrow}$$

### Deep Dive 4：血管移植物的孔徑與內皮化 Deep Dive 4 — Pore Size and Endothelialisation of Vascular Grafts

膨脹 PTFE（ePTFE）的微結構由節點和纖維組成，節間距決定細胞能否長入。節間距太小（如 30 μm）時，內皮細胞和微血管難以穿透管壁，內表面只能靠吻合口兩端爬行內皮化，長段移植物中段長期裸露、易血栓；節間距增大到約 60 μm 量級時，毛細血管和細胞長入改善，內皮化更完整，但管壁強度和抗滲漏性下降。Dacron 移植物則靠編織孔隙讓成纖維細胞長入形成新內膜，孔隙率需在止血與組織長入之間折衷——它並非「100% 孔隙」，而是纖維間空隙的網絡。

Expanded PTFE (ePTFE) microstructure consists of nodes and fibrils, and internodal distance decides whether cells can grow in. When internodal distance is small (such as 30 μm), endothelial cells and microvessels can barely penetrate the wall, the lumen endothelialises only by crawling from the two anastomoses, and the midsection of a long graft stays bare and thrombogenic; around 60 μm, capillary and cell ingrowth improve and endothelialisation is more complete, but wall strength and leak resistance fall. Dacron grafts instead rely on woven interstices for fibroblast ingrowth forming a neointima, with porosity balanced between haemostasis and tissue ingrowth — it is not "100% porous" but a network of interfibre spaces.

### Deep Dive 5：磨損顆粒的尺寸生物學 Deep Dive 5 — The Size Biology of Wear Particles

顆粒的生物活性強烈依賴尺寸。約 0.1–10 μm 的顆粒最容易被巨噬細胞吞噬並引發細胞因子釋放，是骨溶解的主要驅動者；奈米級金屬顆粒可經淋巴引流至淋巴結，引發淋巴細胞反應；大於約 10 μm 的顆粒無法被單個細胞吞噬，引發異物巨細胞反應但單位體積活性較低。因此只報告磨損體積是不夠的，必須同時報告顆粒尺寸分佈和數量。陶瓷顆粒單位體積的炎症活性低於 UHMWPE 和金屬顆粒，這是陶瓷承重面除低磨損外的第二重優勢。

Particle bioactivity depends strongly on size. Particles of about 0.1–10 μm are most readily phagocytosed by macrophages and trigger cytokine release, making them the main drivers of osteolysis; nanometre-scale metal particles drain via lymphatics to lymph nodes and provoke lymphocyte responses; particles above about 10 μm cannot be engulfed by single cells and elicit foreign body giant cell reactions but lower activity per unit volume. Reporting wear volume alone is therefore insufficient; particle size distribution and number must be reported too. Ceramic particles have lower inflammatory activity per unit volume than UHMWPE and metal particles, a second advantage of ceramic bearings beyond low wear.

```mermaid
mindmap
  root((Wear particles 磨損顆粒))
    Size 尺寸
      Nano 奈米: lymphatic drainage
      0.1-10 um: macrophage activation
      Over 10 um: giant cells
    Chemistry 化學
      UHMWPE: osteolysis
      Metal ions: ALVAL
      Ceramic: low activity
    Dose 劑量
      Volume 體積
      Number 數量
      Surface area 表面積
```

## 深度問題詳解 Detailed Solutions

### 詳解 1 Solution 1 — 交聯與氧化 Crosslinking and Oxidation

γ射線輻照在 UHMWPE 長鏈上產生自由基，相鄰自由基結合形成共價交聯，把原本可滑移、取向和被拉出的分子鏈鎖成網絡。關節承重面的多向滑動原本會使表面鏈取向軟化並產生磨屑，交聯抑制了這種取向和鏈拉出，實驗室髖關節模擬器中磨損率可下降約四至十倍，臨床線性穿透由約 0.1–0.2 mm/yr 降至約 0.02–0.05 mm/yr 量級。

Gamma irradiation creates free radicals on UHMWPE chains, and neighbouring radicals combine into covalent crosslinks that lock otherwise slippable, orientable, pull-out-prone chains into a network. Multidirectional sliding at a joint bearing normally orients and softens surface chains and generates debris; crosslinking suppresses that orientation and chain pull-out, cutting wear severalfold in hip simulators and bringing clinical linear penetration from about 0.1–0.2 mm/yr down to the 0.02–0.05 mm/yr range.

代價有二：一是交聯降低延性、斷裂韌性和疲勞裂紋擴展抗力，薄內襯和邊緣負荷下更脆弱；二是殘留自由基與氧反應引發氧化斷鏈，長期使材料脆化。對策是輻照後熔融消除自由基（犧牲部分結晶度和強度）、退火保留結晶（自由基消除不完全）、或摻入維生素 E 淬滅自由基。設計本質是在磨損、韌性和氧化穩定性三者之間取捨，不存在三者同時最優的劑量。

There are two costs: crosslinking reduces ductility, fracture toughness and fatigue-crack-propagation resistance, making thin liners and edge loading more dangerous; and residual radicals react with oxygen, causing oxidative chain scission and long-term embrittlement. Countermeasures are post-irradiation melting to quench radicals (sacrificing some crystallinity and strength), annealing to preserve crystallinity (incomplete radical quenching), or blending vitamin E to scavenge radicals. Design is a three-way trade among wear, toughness and oxidative stability; no dose optimises all three at once.

### 詳解 2 Solution 2 — PLGA 降解時間計算 PLGA Degradation Time

用一級模型 $M_n(t)=M_{n,0}e^{-k_dt}$，代入 $M_{n,0}=50{,}000$ Da、$M_n=10{,}000$ Da、$k_d=0.5$ month⁻¹，解得 $t=\ln(5)/0.5\approx1.609/0.5\approx3.2$ 個月。半衰期 $t_{50\%}=\ln2/0.5\approx1.39$ 個月，降到五分之一需要約 2.32 個半衰期，與 3.2 個月一致。注意這是分子量到達門檻的時間，質量損失和藥物釋放完成通常更晚，且自催化會使實際曲線偏離純指數。

Using the first-order model $M_n(t)=M_{n,0}e^{-k_dt}$ with $M_{n,0}=50{,}000$ Da, $M_n=10{,}000$ Da and $k_d=0.5$ month⁻¹ gives $t=\ln(5)/0.5\approx1.609/0.5\approx3.2$ months. The half-life is $t_{50\%}=\ln2/0.5\approx1.39$ months, and falling to one fifth takes about 2.32 half-lives, consistent with 3.2 months. Note this is the time for molecular weight to reach the threshold; mass loss and complete drug release usually finish later, and autocatalysis bends the real curve away from a pure exponential.

$$t = \frac{\ln(M_{n,0}/M_n)}{k_d} = \frac{\ln(50{,}000/10{,}000)}{0.5} = \frac{\ln 5}{0.5} \approx 3.2\ \text{months}$$

### 詳解 3 Solution 3 — 鈦與不鏽鋼的鈍化 Passivation of Titanium versus Stainless Steel

鈦對氧親和力極高，表面自發形成緻密的 TiO₂ 膜，厚度數奈米至數十奈米，在生理 pH 和氯環境中熱力學穩定，機械破損後在含氧體液中迅速再鈍化，因此腐蝕速率低於 0.02 mm/yr 量級。SS316L 靠富鉻的 Cr₂O₃ 膜鈍化，但氯離子能局部吸附並攻破這層膜，形成蝕坑；坑內金屬溶解、水解產酸、氯離子遷入維持電中性，pH 可降到很低，點蝕自催化擴展。鉬的加入（316L 中的 Mo）正是為了提高抗點蝕能力，但仍不及鈦的氧化膜穩定。

Titanium has extremely high oxygen affinity and spontaneously forms a dense TiO₂ film, a few to a few tens of nanometres thick, thermodynamically stable at physiological pH in chloride and rapidly repassivating in oxygenated body fluid after mechanical damage, giving corrosion rates below the 0.02 mm/yr range. SS316L passivates via a chromium-rich Cr₂O₃ film, but chloride locally adsorbs and breaks through it to form pits; inside the pit, metal dissolution and hydrolysis generate acid, chloride migrates in to maintain charge neutrality, pH falls sharply, and pitting propagates autocatalytically. Molybdenum in 316L is added precisely to improve pitting resistance, yet it still falls short of titanium's oxide stability.

### 詳解 4 Solution 4 — 模量失配與應力遮蔽 Modulus Mismatch and Stress Shielding

失配比為 $110/18\approx6.1$，即鈦柄比皮質骨硬約六倍。在複合樑模型中，負荷按各組件的軸向或彎曲剛度分配，柄越硬，近端股骨分擔的應變越小。骨細胞感知應變下降後，破骨吸收超過成骨形成，近端骨量流失，這就是應力遮蔽；嚴重時骨支撐減弱、柄鬆動風險上升。緩解方法包括多孔塗層讓骨長入共同承載、低模量 β 鈦合金、較細或較短的柄、以及錐形設計把負荷傳至近端。

The mismatch ratio is $110/18\approx6.1$: the titanium stem is about six times stiffer than cortical bone. In a composite-beam model, load is shared in proportion to each component's axial or bending stiffness, so the stiffer the stem, the less strain the proximal femur carries. Sensing reduced strain, bone resorbs faster than it forms and proximal bone stock is lost — stress shielding; in severe cases bony support weakens and loosening risk rises. Mitigations include porous coatings for load-sharing ingrowth, low-modulus beta titanium alloys, slimmer or shorter stems, and tapered designs that transfer load proximally.

### 詳解 5 Solution 5 — Vroman 效應與選擇性吸附 Vroman Effect and Selective Adsorption

Vroman 效應意味著植入後最初吸附的蛋白質不是最終呈現給細胞的蛋白質，設計若只測量總吸附量或只考慮白蛋白，會誤判細胞反應。表面化學決定交換的終點：疏水面傾向吸附並變性纖維蛋白原，促進血小板黏附；中等親水面較能保留纖連蛋白的活性構象。時間尺度同樣重要，血漿蛋白交換在分鐘到小時內進行，細胞到達時面對的已是交換後的薄膜。

The Vroman effect means the first proteins to adsorb are not the ones finally presented to cells, so designs that measure only total adsorption or consider only albumin will mispredict cell response. Surface chemistry decides the endpoint of exchange: hydrophobic surfaces tend to adsorb and denature fibrinogen, promoting platelet adhesion; moderately hydrophilic surfaces better preserve fibronectin's active conformation. Timescale matters too — plasma protein exchange proceeds over minutes to hours, so arriving cells face the already-exchanged film.

設計選擇性吸附纖連蛋白的表面可走三條路：化學路，調節表面能與電荷使纖連蛋白親和力相對白蛋白和纖維蛋白原最高；生物路，共價固定纖連蛋白或其 RGD 肽段，直接呈現黏附序列；抗沾黏加信標路，先用 PEG 層抑制非特異吸附，再在其中稀疏接枝特異配體。第三條路選擇性最高，但工藝和長期穩定性最具挑戰。

Three routes can select for fibronectin: the chemical route, tuning surface energy and charge so fibronectin affinity exceeds that of albumin and fibrinogen; the biological route, covalently fixing fibronectin or its RGD peptide to present the adhesion sequence directly; and the anti-fouling-plus-beacon route, first suppressing non-specific adsorption with a PEG layer, then sparsely grafting specific ligands within it. The third route gives the highest selectivity but the hardest manufacturing and long-term stability challenges.

### 詳解 6 Solution 6 — 羥基磷灰石骨整合 Hydroxyapatite Osseointegration

羥基磷灰石 $\mathrm{Ca_{10}(PO_4)_6(OH)_2}$ 與骨礦物化學相近，植入後表面部分溶解、再沉澱形成含碳酸根的磷灰石層，吸附骨形態發生蛋白等生長因子，成骨細胞直接在其表面沉積骨基質，形成化學鍵結式的骨整合，而非纖維組織隔離。電漿噴塗 HA 把這種生物活性加到鈦的力學強度之上，粗糙多孔的塗層同時提供機械嵌合，早期固定強度和骨接觸率因此高於光滑裸鈦。

Hydroxyapatite, $\mathrm{Ca_{10}(PO_4)_6(OH)_2}$, is chemically close to bone mineral; after implantation its surface partially dissolves and reprecipitates as a carbonated apatite layer, adsorbs growth factors such as bone morphogenetic proteins, and osteoblasts deposit bone matrix directly on it, forming chemical-bonding osseointegration rather than fibrous isolation. Plasma-sprayed HA adds this bioactivity onto titanium's mechanical strength, and the rough porous coating also provides mechanical interlock, so early fixation strength and bone-contact fraction exceed those of smooth bare titanium.

風險在塗層本身：電漿噴塗會產生無定形相和結晶度梯度，溶解太快會使塗層在骨長入前消失，塗層與基底結合強度不足會剝落，剝落顆粒進入關節腔造成第三體磨損。因此現代趨勢是更薄、結晶度受控的 HA 塗層，或用粗糙化鈦表面加薄層生物活性處理替代厚噴塗層。

The risk lies in the coating itself: plasma spraying creates amorphous phases and crystallinity gradients, overly fast dissolution removes the coating before bone grows in, weak coating–substrate bonding allows delamination, and delaminated particles entering the joint space cause third-body wear. The modern trend is therefore thinner HA coatings with controlled crystallinity, or roughened titanium with a thin bioactive treatment instead of a thick sprayed layer.

### 詳解 7 Solution 7 — 本體侵蝕與表面侵蝕 Bulk versus Surface Erosion

PLA 的酯鍵水解速率與水滲透速率相比偏慢，水先滲透整個器件，然後處處斷鏈，屬本體侵蝕：分子量整體下降，質量起初不變，強度維持一段時間後突然崩塌，藥物釋放常呈「突釋—平台—二次突釋」的三相曲線，且內部自催化酸化可能損害酸敏感藥物。聚酸酐的酸酐鍵水解極快，水來不及滲透就已在表面斷鏈，屬表面侵蝕：器件尺寸線性縮小，藥物按表面積近似零級釋放，內部藥物保持乾燥穩定。

In PLA, ester hydrolysis is slow compared with water ingress, so water first permeates the whole device and chains then break everywhere — bulk erosion: molecular weight falls throughout, mass initially stays constant, strength holds then collapses suddenly, drug release often follows a burst–plateau–second-burst three-phase curve, and internal autocatalytic acidification can damage acid-sensitive drugs. In polyanhydrides, anhydride bonds hydrolyse so fast that chains break at the surface before water can penetrate — surface erosion: the device shrinks linearly, drug releases at near zero order proportional to surface area, and interior drug stays dry and stable.

因此需要恆定釋放和保護不穩定藥物時選表面侵蝕材料，需要可調節的數週至數月釋放和成熟工藝時選 PLGA 本體侵蝕，並用共聚比例、分子量和微粒尺寸調節曲線。判據是水滲透時間與鍵水解時間之比：滲透快於水解則本體侵蝕，水解快於滲透則表面侵蝕，器件尺寸增大會把同一材料推向表面侵蝕一側或加劇內部自催化。

Choose surface-eroding materials when constant release and protection of unstable drugs matter; choose PLGA bulk erosion when tunable weeks-to-months release and mature processing matter, adjusting the curve by copolymer ratio, molecular weight and particle size. The criterion is the ratio of water-ingress time to bond-hydrolysis time: ingress faster than hydrolysis gives bulk erosion, hydrolysis faster than ingress gives surface erosion, and increasing device size shifts the same material toward surface behaviour or worsens internal autocatalysis.

### 詳解 8 Solution 8 — ePTFE 節間距 Internodal Distance of ePTFE

節間距 30 μm 的 ePTFE 管壁太緻密，毛細血管和成纖維細胞難以穿透，管腔內皮化只能由吻合口向中段爬行，人體長段移植物中段長期無內皮覆蓋，血栓和內膜增生風險高。動物實驗顯示節間距增大到約 60 μm 量級時，跨壁微血管長入和內皮化明顯改善；再增大則管壁強度、縫合保持力和抗滲血能力下降。最佳值是長入與力學完整之間的折衷，且人體內皮化能力弱於動物模型，外推時必須保守。

At 30 μm internodal distance the ePTFE wall is too dense for capillaries and fibroblasts to penetrate, so luminal endothelialisation can only crawl from the anastomoses toward the midsection, leaving the middle of a long human graft uncovered and prone to thrombosis and intimal hyperplasia. Animal studies show that increasing internodal distance to around 60 μm markedly improves transmural microvessel ingrowth and endothelialisation; beyond that, wall strength, suture retention and leak resistance decline. The optimum is a compromise between ingrowth and mechanical integrity, and because human endothelialisation is weaker than in animal models, extrapolation must be conservative.

### 詳解 9 Solution 9 — 生物相容性與生物活性 Biocompatibility versus Bioactivity

生物相容性按 Williams (2008) 的定義是材料在特定應用中引發適當宿主反應並完成預期功能的能力，它是關係屬性而非材料標籤：同一矽膠做引流管可能相容、做承重關節面則不相容。生物活性則指材料主動與組織形成化學鍵結或引導特定生物反應，如生物活性玻璃表面形成磷灰石層並與骨鍵結，羥基磷灰石塗層促進成骨細胞直接沉積骨基質。惰性材料可以生物相容但不生物活性，生物活性材料若引發過強炎症也可以不相容，兩者是不同維度。

Biocompatibility, in the definition of Williams (2008), is the ability of a material to perform its intended function with an appropriate host response in a specific application — a relational property, not a material label: the same silicone may be compatible as a shunt but not as a load-bearing joint surface. Bioactivity means the material actively forms chemical bonds with tissue or guides a specific biological response, as when bioactive glass forms an apatite layer and bonds to bone, or a hydroxyapatite coating promotes direct bone-matrix deposition by osteoblasts. An inert material can be biocompatible without being bioactive, and a bioactive material that provokes excessive inflammation can be incompatible; the two are different dimensions.

### 詳解 10 Solution 10 — 減少包囊攣縮 Reducing Capsular Contracture

包囊攣縮的機制是植入物周圍包囊中肌成纖維細胞過多、膠原排列整齊並持續收縮，亞臨床細菌生物膜和血腫被認為是重要誘因。策略一是表面紋理化：微紋理表面打亂成纖維細胞和膠原的平行排列，使收縮力方向分散、難以形成整體收縮環，歷史上紋理面植入物的攣縮率低於光面；但粗紋理與乳房植入物相關間變性大細胞淋巴瘤的關聯使監管趨嚴，紋理尺度必須在效益與風險之間重新權衡。

The mechanism of capsular contracture is an excess of myofibroblasts in the peri-implant capsule with aligned collagen contracting persistently, with subclinical bacterial biofilm and haematoma considered important triggers. Strategy one is surface texturing: a microtextured surface disrupts parallel fibroblast and collagen alignment so contractile forces point in dispersed directions and cannot form a coherent constricting ring; historically textured implants had lower contracture rates than smooth ones. However, the association of coarse texturing with breast-implant-associated anaplastic large cell lymphoma has tightened regulation, and texture scale must be rebalanced between benefit and risk.

策略二是抗菌與抗沾黏表面：抗菌塗層或抗生素沖洗減少亞臨床生物膜這一炎症驅動源，PEG 類抗沾黏層減少蛋白質吸附和巨噬細胞活化，從上游降低肌成纖維細胞分化訊號。兩種策略分別作用於力學排列和炎症驅動兩個環節，可與手術因素（乳房後平面放置、無菌操作、避免血腫）疊加。任何新塗層都必須證明不增加矽膠破裂、滲漏和長期毒性風險。

Strategy two is antibacterial and anti-fouling surfaces: antibacterial coatings or antibiotic irrigation reduce the subclinical biofilm that drives inflammation, while PEG-type anti-fouling layers reduce protein adsorption and macrophage activation, lowering myofibroblast differentiation signals upstream. The two strategies act on mechanical alignment and inflammatory drive respectively and can stack with surgical factors such as submuscular placement, aseptic technique and haematoma avoidance. Any new coating must prove it does not increase risks of silicone rupture, leakage or long-term toxicity.

## 總結 Summary

本章的主線是「本體決定力學、表面決定生物、降解決定壽命」。金屬、陶瓷、聚合物三大類別提供互補的性質組合；接觸角、粗糙度和蛋白質吸附把表面物理化學翻譯成細胞行為；異物反應時序和包囊厚度量化宿主代價；腐蝕與水解動力學預測器件何時、以何種方式消失或失效；關節置換則把磨損、骨溶解和應力遮蔽這些長期失效模式集中展示。選材永遠是失效模式之間的權衡，而不是尋找全能材料。

The thread of this chapter is "bulk decides mechanics, surface decides biology, degradation decides lifetime." The three classes — metals, ceramics and polymers — offer complementary property bundles; contact angle, roughness and protein adsorption translate surface physicochemistry into cell behaviour; the foreign-body-reaction timeline and capsule thickness quantify the host cost; corrosion and hydrolysis kinetics predict when and how a device disappears or fails; and joint replacement concentrates the long-term failure modes of wear, osteolysis and stress shielding. Material selection is always a trade among failure modes, never a search for an all-purpose material.

| 主題 Topic | 關鍵方程式 Key equation |
|---|---|
| Young 方程式 Young's equation | $\gamma_{sv}=\gamma_{sl}+\gamma_{lv}\cos\theta$ |
| 粗糙度 Roughness | $R_a=(1/n)\sum|z_i-\bar{z}|$ |
| 硬度—屈服 Hardness–yield | $H\approx3\sigma_{yield}$ |
| 聚合物降解 Polymer degradation | $M_n(t)=M_{n,0}e^{-k_dt}$ |
| 腐蝕速率 Corrosion rate | $CR=K\,i_{corr}M/(n\rho)$ |
| Archard 磨損 Wear | $V=KWL/H$ |
| 模量失配 Modulus mismatch | $E_{implant}/E_{bone}\approx6.1$ for Ti-6Al-4V |
| Basquin 疲勞 Fatigue | $\sigma_a=\sigma_f'(2N)^b$ |

## 參考文獻 References

- Anderson, J. M. (2001). Biological responses to materials. *Annual Review of Materials Research*, 31, 81–110.
- Andrade, J. D., & Hlady, V. (1986). Protein adsorption and materials biocompatibility: A tutorial review and suggested hypotheses. *Advances in Polymer Science*, 79, 1–63.
- Baier, R. E. (1970). Surface properties influencing biological adhesion. In R. F. Gould (Ed.), *Adhesion in Biological Systems*. American Chemical Society.
- Black, J., & Hastings, G. (Eds.). (1998). *Handbook of Biomaterial Properties*. Chapman & Hall.
- Hench, L. L. (1991). Bioceramics: From concept to clinic. *Journal of the American Ceramic Society*, 74(7), 1487–1510.
- Jacobs, J. J., Hallab, N. J., Urban, R. M., & Wimmer, M. A. (2006). Wear particles. *Journal of Bone and Joint Surgery (American)*, 88(Suppl 2), 99–102.
- Park, J., & Lakes, R. S. (2007). *Biomaterials: An Introduction* (3rd ed.). Springer.
- Ratner, B. D. (1993). New ideas in biomaterials science — A path to engineered biomaterials. *Journal of Biomedical Materials Research*, 27(7), 837–850.
- Ratner, B. D., Hoffman, A. S., Schoen, F. J., & Lemons, J. E. (Eds.). (2013). *Biomaterials Science: An Introduction to Materials in Medicine* (3rd ed.). Academic Press.
- Williams, D. F. (2008). On the mechanisms of biocompatibility. *Biomaterials*, 29(20), 2941–2953.
