# Week 19 Deliverables — Tissue Engineering (BMED4604) 組織工程交付文件

> **Due 截止**：End of Week 19 weekend（Sunday midnight，星期日午夜）
> **Due**: End of Week 19 weekend (Sunday midnight)
> **Submission 提交**：Push to `04_Phase4_Advanced_Research/W19_TissueEng_BMED4604/deliverables/`
> **Submission**: Push to `04_Phase4_Advanced_Research/W19_TissueEng_BMED4604/deliverables/`
> **本週主線**：以臨界尺寸骨缺損（critical-sized bone defect）與骨軟骨界面（osteochondral interface）為兩個設計場景，把支架（scaffold）、細胞（cells）、生長因子（growth factors）與生物反應器（bioreactor）寫成可計算、可驗證、可被評審追問的研究提案，而不是口號式描述。
> **This week's main thread**: Using the critical-sized bone defect and the osteochondral interface as the two design scenarios, write the scaffold, cells, growth factors and bioreactor as a research proposal that can be calculated, verified and questioned by reviewers, rather than a slogan-like description.

組織工程的經典定義來自 Langer 1993 與 Vacanti 1993：把工程與生命科學原理結合，發展能恢復、維持或改善組織功能的生物替代物。三十多年後，真正困難的不是「印出一個形狀」，而是同時滿足力學承載、氧與養分運輸、降解速率、免疫反應、血管化與監管證據。本週三份交付物正好對應三種能力：第一份寫完整研究提案，第二份用 Python 做梯度支架最佳化，第三份做研究反思。三者共用同一套定量語言：孔隙率、模量、擴增倍增、釋放動力學、壁剪切應力、擴散時間與統計功效。

The classic definition of tissue engineering comes from Langer 1993 and Vacanti 1993: combining engineering and life-science principles to develop biological substitutes that can restore, maintain or improve tissue function. More than thirty years later, the real difficulty is not "printing a shape", but simultaneously satisfying mechanical load-bearing, oxygen and nutrient transport, degradation rate, immune response, vascularization and regulatory evidence. This week's three deliverables correspond exactly to three abilities: the first writes a complete research proposal, the second uses Python to optimise a graded scaffold, and the third is a research reflection. The three share the same quantitative language: porosity, modulus, expansion doublings, release kinetics, wall shear stress, diffusion time and statistical power.

## 中英對照術語表 Terminology

Bilingual terminology table

| 中文 | English | 本週用法 |
|---|---|---|
| 組織工程三要素 | tissue engineering triad | 支架、細胞、生長因子／信號 |
| 臨界尺寸缺損 | critical-sized defect | 不治療便不能自行癒合的最小缺損 |
| 支架 | scaffold | 提供三維結構、力學與降解模板 |
| 孔隙率 | porosity, ε | 孔體積佔總體積比例 |
| 孔徑 | pore size | 影響細胞遷入、血管長入與力學 |
| 間充質幹細胞 | mesenchymal stem/stromal cell, MSC | 骨髓來源、可向成骨分化 |
| 骨形態發生蛋白-2 | bone morphogenetic protein-2, BMP-2 | 強力成骨誘導因子 |
| 灌流生物反應器 | perfusion bioreactor | 以流動培養液提供運輸與剪切刺激 |
| 壁剪切應力 | wall shear stress, τw | 流體作用於孔壁的切向應力 |
| 骨體積分數 | bone volume fraction, BV/TV | μCT 主要結局指標 |
| 骨軟骨界面 | osteochondral interface | 軟骨與軟骨下骨之間的過渡區 |
| 梯度支架 | graded scaffold | 性質沿厚度連續變化 |
| 血管化 | vascularization | 新血管長入並形成可灌流網絡 |
| 卵巢切除大鼠 | ovariectomized rat, Ovx rat | 雌激素缺乏骨質疏鬆模型 |
| 自體移植 | autograft | 臨床金標準但供區有限 |
| 異體移植 | allograft | 有免疫與疾病傳播風險 |

## 全週地圖：三份交付物如何互相咬合

```mermaid
flowchart TD
    A[臨床問題 骨缺損與骨質疏鬆] --> B[交付物一 研究提案]
    B --> C[支架設計 PLGA 與 beta-TCP]
    B --> D[MSC 擴增與接種]
    B --> E[BMP-2 緩釋]
    B --> F[灌流與力學刺激]
    B --> G[Ovx 大鼠驗證]
    A --> H[交付物二 骨軟骨梯度]
    H --> I[PEGDA 與 HA 組成]
    H --> J[TGF-beta3 與 BMP-2 擴散]
    H --> K[Python 最佳化]
    B --> L[交付物三 研究反思]
    H --> L
    L --> M[血管化與轉譯判斷]
```

## 5 個核心心智模型

### 模型 1：三要素不是清單，而是耦合系統（Langer 1993）

**機制 mechanism**：支架決定細胞看見的硬度、孔徑與降解環境；細胞分泌細胞外基質並改變局部 pH 與力學；生長因子改變分化方向，同時被基質結合、被蛋白酶降解。三者任何一項改動都會改寫另外兩項的有效劑量。例如孔隙率由 54% 提高到 70%，運輸變好，但以 Gibson–Ashby 關係估算模量約由 216 MPa 降至 90 MPa（若實心模量 1 GPa），手術固定與早期負重策略必須同步修改。

**Mechanism**: The scaffold determines the stiffness, pore size and degradation environment that the cells see; the cells secrete extracellular matrix and change the local pH and mechanics; growth factors change the direction of differentiation while also being bound by matrix and degraded by proteases. Changing any one of the three rewrites the effective dose of the other two. For example, raising porosity from 54% to 70% improves transport, but estimated by the Gibson–Ashby relation the modulus falls from about 216 MPa to 90 MPa (if the solid modulus is 1 GPa), so the surgical fixation and early weight-bearing strategy must be modified at the same time.

**BME 應用**：提案不能分章各寫各的；Specific Aims 之間要有回饋：Aim 1 的孔徑決定 Aim 2 的接種效率，Aim 2 的細胞密度決定耗氧與 Aim 3 的壞死風險，BMP-2 劑量又受支架吸附面積控制。

**BME application**: A proposal cannot be written chapter by chapter in isolation; the Specific Aims must feed back into one another: the pore size in Aim 1 determines the seeding efficiency in Aim 2, the cell density in Aim 2 determines oxygen consumption and the necrosis risk in Aim 3, and the BMP-2 dose is in turn controlled by the scaffold adsorption area.

**具體數字**：本週支架目標孔隙率 70%、孔徑 300–400 μm、MSC 每支架 \(10^7\) 個、BMP-2 名義濃度 5 μg/mL，遠低於臨床載體常用 1.5 mg/mL，比例為 1:300；低劑量必須靠局部緩釋與細胞協同來補償，不能只寫「更安全」。

**Concrete numbers**: This week's scaffold targets a porosity of 70%, a pore size of 300–400 μm, \(10^7\) MSCs per scaffold, and a nominal BMP-2 concentration of 5 μg/mL, far below the 1.5 mg/mL commonly used in clinical carriers, a ratio of 1:300; the low dose must be compensated by local sustained release and cellular synergy, and it is not enough simply to write "safer".

### 模型 2：孔隙結構同時是力學結構與運輸網絡（Gibson 1997；Hollister 2005）

**機制 mechanism**：多孔固體的模量隨相對密度非線性下降，開孔泡沫近似 \(E/E_s \propto (\rho/\rho_s)^2\)；滲透率則隨孔徑平方與孔隙率上升。孔太小，細胞與血管進不去；孔太大，比表面積下降、細胞附著位點減少且支柱變細。Karageorgiou 2005 系統回顧指出骨支架常用孔徑約 200–500 μm，但最佳值依材料、部位與血管化方式而變，並非普世常數。

**Mechanism**: The modulus of a porous solid falls non-linearly with relative density, with an open-cell foam approximated by \(E/E_s \propto (\rho/\rho_s)^2\); permeability, by contrast, rises with the square of pore size and with porosity. If the pores are too small, cells and blood vessels cannot get in; if the pores are too large, the specific surface area falls, cell attachment sites decrease and the struts become thinner. The systematic review by Karageorgiou 2005 pointed out that bone scaffolds commonly use pore sizes of about 200–500 μm, but the optimum varies with material, site and mode of vascularization and is not a universal constant.

**BME 應用**：用 micro-CT 量實際孔徑分布、連通孔比例與支柱厚度，而不是只報告設計值；SEM 看表面，壓縮試驗看整體，兩者不能互相替代。

**BME application**: Use micro-CT to measure the actual pore-size distribution, the proportion of interconnected pores and the strut thickness, rather than reporting only the design values; SEM examines the surface and compression testing examines the whole, and the two cannot substitute for each other.

**具體數字**：給定 \(\rho_{scaffold}=0.65\) g/cm³、\(\rho_{material}=1.4\) g/cm³，孔隙率只有 53.6%，不是目標 70%。若真要 70%，表觀密度應約 0.42 g/cm³。這個不一致必須在提案中正面處理，否則評審會質疑所有後續力學推論。

**Concrete numbers**: Given \(\rho_{scaffold}=0.65\) g/cm³ and \(\rho_{material}=1.4\) g/cm³, the porosity is only 53.6%, not the target 70%. If 70% is truly required, the apparent density should be about 0.42 g/cm³. This inconsistency must be addressed head-on in the proposal, otherwise reviewers will question all the subsequent mechanical inferences.

### 模型 3：細胞是活的製造單元，但擴增有代價（Caplan 1991；Pittenger 1999）

**機制 mechanism**：Caplan 1991 提出 MSC 概念，Pittenger 1999 證明骨髓 MSC 可向成骨、成脂、成軟骨分化。擴增不是免費複製：傳代增加會帶來衰老、分化潛能下降與表型漂移；老年骨質疏鬆患者的自體 MSC 數量與功能又可能低於年輕供者。

**Mechanism**: Caplan 1991 proposed the MSC concept, and Pittenger 1999 proved that bone-marrow MSCs can differentiate towards osteogenic, adipogenic and chondrogenic lineages. Expansion is not free copying: increasing passage number brings senescence, reduced differentiation potential and phenotypic drift; the autologous MSCs of elderly osteoporotic patients may also be lower in number and function than those of young donors.

**BME 應用**：報告 CFU-F 起始量、倍增時間、傳代數、表面標誌與三系分化驗證；接種後量 DNA 或代謝活性確認真正留在支架內的細胞數，而不是把滴上去的細胞數當成接種成功數。

**BME application**: Report the starting CFU-F amount, doubling time, passage number, surface markers and tri-lineage differentiation validation; after seeding, measure DNA or metabolic activity to confirm the number of cells truly remaining inside the scaffold, rather than treating the number of cells pipetted on as the number successfully seeded.

**具體數字**：由 50,000 個 CFU-F 擴增至 \(10^7\)，需 \(\log_2 200 = 7.64\) 次倍增；倍增時間 36 小時，理想時間 11.5 天。實務上還要加貼附遲滯、換液損失與品質檢測，排程應預留約兩至三週。

**Concrete numbers**: Expanding from 50,000 CFU-F to \(10^7\) requires \(\log_2 200 = 7.64\) doublings; with a doubling time of 36 hours, the ideal time is 11.5 days. In practice, attachment lag, medium-change losses and quality testing must be added, so the schedule should allow about two to three weeks.

### 模型 4：生長因子是時空劑量，不是濃度標籤（Urist 1965；Wozney 1988）

**機制 mechanism**：Urist 1965 的骨誘導實驗與 Wozney 1988 克隆 BMP 家族，奠定「可溶信號能招募並指令前驅細胞」的基礎。但細胞感受到的是濃度隨時間與位置的積分：突釋造成高峰與異位骨化風險，太慢則錯過分化窗口，肝素結合可延長保留卻也可能降低游離活性分率。

**Mechanism**: The bone-induction experiments of Urist 1965 and the cloning of the BMP family by Wozney 1988 laid the foundation for the idea that a soluble signal can recruit and instruct precursor cells. But what cells experience is the integral of concentration over time and position: burst release creates a peak and a risk of ectopic ossification, release that is too slow misses the differentiation window, and heparin binding can prolong retention yet may also reduce the free active fraction.

**BME 應用**：以雙相釋放模型描述微球，報告載藥量、包封率、累積釋放與生物活性（例如 ALP 誘導），不能只用 ELISA 質量代替活性。

**BME application**: Describe the microspheres with a biphasic release model, and report drug loading, encapsulation efficiency, cumulative release and biological activity (for example ALP induction); ELISA mass alone cannot substitute for activity.

**具體數字**：\(M_{fast}=0.30\)、\(M_{slow}=0.65\)、\(k_{fast}=0.5\) day⁻¹、\(k_{slow}=0.05\) day⁻¹ 時，21 天累積釋放約 72.3% 載藥量；剩餘約 27.7% 含未釋放與模型外損失，必須說明去向。

**Concrete numbers**: When \(M_{fast}=0.30\), \(M_{slow}=0.65\), \(k_{fast}=0.5\) day⁻¹ and \(k_{slow}=0.05\) day⁻¹, the cumulative release at 21 days is about 72.3% of the loaded amount; the remaining about 27.7% includes unreleased material and losses outside the model, and its fate must be explained.

### 模型 5：沒有血管，厚度就是生死線（Folkman 1971；Levenberg 2005）

**機制 mechanism**：氧在組織中邊擴散邊被消耗，有效供應距離通常只有約 100–200 μm 量級；超過此距離，核心細胞先缺氧、後壞死。Folkman 1971 提出血管生成概念，Levenberg 2005 展示預血管化肌肉構建體可與宿主血管吻合，說明「先建網絡」與「等宿主長入」是兩條不同路線。

**Mechanism**: Oxygen is consumed as it diffuses through tissue, so the effective supply distance is usually only on the order of about 100–200 μm; beyond this distance, core cells first become hypoxic and then necrotic. Folkman 1971 proposed the concept of angiogenesis, and Levenberg 2005 showed that a prevascularized muscle construct can anastomose with host blood vessels, showing that "building the network first" and "waiting for the host to grow in" are two different routes.

**BME 應用**：灌流反應器在體外暫代血管功能；植入後則要靠孔道、VEGF 信號、預血管化或原位再生接力。提案的 300–400 μm 孔徑有利血管長入，但 5 mm 缺損中心距邊緣 2.5 mm，仍遠大於氧擴散距離，時間競賽不可迴避。

**BME application**: A perfusion bioreactor temporarily substitutes for vascular function in vitro; after implantation, pore channels, VEGF signalling, prevascularization or in situ regeneration must take over in relay. The proposal's 300–400 μm pore size favours vascular ingrowth, but the centre of a 5 mm defect is 2.5 mm from the edge, still far greater than the oxygen diffusion distance, so the race against time cannot be avoided.

**具體數字**：若血管長入速度以每日 0.1–0.3 mm 作數量級估算，抵達 2.5 mm 中心需約 8–25 天；MSC 能否在低氧下存活並分泌促血管因子，決定這段空窗期成敗。

**Concrete numbers**: If the vascular ingrowth rate is estimated at an order of magnitude of 0.1–0.3 mm per day, reaching the 2.5 mm centre takes about 8–25 days; whether MSCs can survive under hypoxia and secrete pro-angiogenic factors determines success or failure during this window.

```mermaid
mindmap
  root((組織工程))
    支架
      孔隙率
      模量
      降解
    細胞
      MSC 擴增
      分化
      存活
    信號
      BMP-2
      TGF-beta3
      緩釋
    運輸
      氧擴散
      灌流
      血管化
    轉譯
      動物模型
      安全
      監管
```

## 3 個根本分歧

### 分歧 1：低劑量 BMP-2 加細胞，還是高劑量 BMP-2 簡化產品？

**甲方案最強論點**：臨床 1.5 mg/mL 高劑量雖有效，卻與腫脹、異位骨化、骨溶解與成本問題相關；5 μg/mL 低劑量配合 MSC 與肝素微球緩釋，若能達到相近 BV/TV，安全邊際與可重複給藥空間都更好。**乙方案最強論點**：細胞產品引入供者差異、擴增污染、冷鏈與監管複雜度；無細胞高劑量產品製造與品質控制簡單得多，臨床醫生也熟悉。**含義 implication**：提案必須設「支架加 BMP-2 無細胞」對照的邏輯位置，即使本週五組設計未列，也要在替代方案中承認；否則無法證明細胞的增量價值。

**Strongest argument for option A**: Although the clinical high dose of 1.5 mg/mL is effective, it is associated with swelling, ectopic ossification, osteolysis and cost problems; if the low dose of 5 μg/mL combined with MSCs and sustained release from heparin microspheres can achieve a similar BV/TV, both the safety margin and the scope for repeat dosing are better. **Strongest argument for option B**: A cell product introduces donor variability, expansion contamination, cold-chain and regulatory complexity; an acellular high-dose product is far simpler to manufacture and quality-control, and clinicians are also familiar with it. **Implication**: The proposal must give a logical place to a "scaffold plus BMP-2 without cells" control, and even if this week's five-group design does not list it, it must be acknowledged among the alternative approaches; otherwise the incremental value of the cells cannot be proved.

### 分歧 2：自體 MSC 個人化，還是異體即用型細胞庫？

**甲方案最強論點**：自體細胞免疫排斥低，符合老年患者自體修復敘事，也避開異體傳染與長期免疫監測。**乙方案最強論點**：骨質疏鬆老年人的骨髓 MSC 數量與成骨能力可能受損，等待擴增兩至三週不適合急性骨折；年輕健康供者的異體 MSC 可標準化、批量檢測、即時供應。**含義 implication**：選自體路線就要把「患者細胞品質分層」寫入納入標準與失敗備案；選異體路線則要正面處理免疫原性與效價測定（potency assay）。

**Strongest argument for option A**: Autologous cells carry low immune rejection, fit the narrative of autologous repair in elderly patients, and also avoid allogeneic infection and long-term immune monitoring. **Strongest argument for option B**: The number and osteogenic capacity of bone-marrow MSCs in elderly people with osteoporosis may be impaired, and waiting two to three weeks for expansion does not suit an acute fracture; allogeneic MSCs from young healthy donors can be standardised, batch-tested and supplied immediately. **Implication**: Choosing the autologous route means writing "stratification of patient cell quality" into the inclusion criteria and the failure contingency; choosing the allogeneic route means addressing immunogenicity and the potency assay head-on.

### 分歧 3：體外先造好組織，還是把身體當生物反應器？

**甲方案最強論點**：體外灌流加力學刺激可控制剪切、氧與分化狀態，植入時已是成熟構建體；Atala 2006 的自體膀胱構建體顯示細胞加支架路線可進入臨床。**乙方案最強論點**：體外成熟成本高、污染風險隨培養天數上升，植入後仍要面對血管吻合；原位組織工程（in situ）用可注射支架與內源細胞招募，把複雜製造交給身體，產品更像醫療器械加藥物。**含義 implication**：本週 14 天動態培養必須證明「多養 14 天換來什麼可量測優勢」，例如 ALP、礦化或植入後早期 BV/TV，否則評審會問為何不直接植入。

**Strongest argument for option A**: In vitro perfusion plus mechanical stimulation can control shear, oxygen and differentiation state, so that at implantation it is already a mature construct; the autologous bladder construct of Atala 2006 showed that the cells-plus-scaffold route can enter the clinic. **Strongest argument for option B**: In vitro maturation is costly, contamination risk rises with the number of culture days, and vascular anastomosis still has to be faced after implantation; in situ tissue engineering uses an injectable scaffold and recruitment of endogenous cells, handing the complex manufacturing to the body, so the product is more like a medical device plus a drug. **Implication**: This week's 14 days of dynamic culture must prove "what measurable advantage the extra 14 days buys", for example ALP, mineralisation or early BV/TV after implantation, otherwise reviewers will ask why not implant directly.

## 10 個深度問題

1. 給定表觀密度算出的孔隙率與 70% 目標不一致時，你改設計、改材料還是改宣稱？力學與運輸各受什麼影響？

   When the porosity calculated from the given apparent density is inconsistent with the 70% target, do you change the design, change the material or change the claim? What effects does each have on mechanics and on transport?
2. 為何線性混合律 \(E=E_s(1-\varepsilon)\) 會高估多孔支架模量？Gibson–Ashby 平方律改變了什麼決策？

   Why does the linear rule of mixtures \(E=E_s(1-\varepsilon)\) overestimate the modulus of a porous scaffold? What decision does the Gibson–Ashby square law change?
3. 由 50,000 CFU-F 擴增至 \(10^7\) 細胞，理想 11.5 天為何在老年患者身上可能變成三週以上？

   Expanding from 50,000 CFU-F to \(10^7\) cells, why might the ideal 11.5 days become more than three weeks in an elderly patient?
4. BMP-2 21 天釋放 72.3% 是好是壞？如何區分突釋高峰、治療窗口與異位骨化風險？

   Is BMP-2 releasing 72.3% in 21 days good or bad? How do you distinguish the burst-release peak, the therapeutic window and the risk of ectopic ossification?
5. 300 μm 半徑孔道要達到 0.08 Pa 壁剪切應力需約 102 μL/min，為何與題目 1–2 μL/min 差兩個數量級？

   A pore channel of 300 μm radius needs about 102 μL/min to reach a wall shear stress of 0.08 Pa; why does this differ by two orders of magnitude from the 1–2 μL/min in the brief?
6. 5 mm 缺損中心距血管來源 2.5 mm，氧擴散只能覆蓋約 0.1–0.2 mm，細胞靠什麼活過空窗期？

   The centre of a 5 mm defect is 2.5 mm from the vascular source and oxygen diffusion can cover only about 0.1–0.2 mm; what do the cells rely on to survive the window period?
7. Ovx 大鼠 5 mm 股骨髁缺損能證明什麼、不能證明什麼？如何外推到人類 2 cm 以上缺損？

   What can a 5 mm femoral condyle defect in an Ovx rat prove, and what can it not prove? How do you extrapolate to a human defect larger than 2 cm?
8. 五組動物實驗如何用功效分析決定每組隻數？BV/TV 差 15 個百分點、標準差 10 時需幾隻？

   How does a five-group animal experiment use power analysis to decide the number of animals per group? How many are needed when the BV/TV difference is 15 percentage points and the standard deviation is 10?
9. 骨軟骨界面模量跨四個數量級，線性、指數與階梯梯度哪種最能避免界面應力集中？

   The modulus at the osteochondral interface spans four orders of magnitude; which of the linear, exponential and stepped gradients best avoids interfacial stress concentration?
10. TGF-β3 與 BMP-2 在 2 mm 梯度中互相擴散，如何防止軟骨側骨化與骨側軟骨化？

   When TGF-β3 and BMP-2 diffuse into each other within a 2 mm gradient, how do you prevent ossification on the cartilage side and chondrification on the bone side?


## Deep Dive 1 支架孔隙率與模量：先把數字對齊

支架設計 scaffold design 的第一課是誠實面對量測。孔隙率定義為孔體積分率；若已知表觀密度與實心材料密度，可反推：

The first lesson of scaffold design is to face the measurements honestly. Porosity is defined as the pore volume fraction; if the apparent density and the solid material density are known, it can be back-calculated:

$$
\varepsilon = 1 - \frac{\rho_{scaffold}}{\rho_{material}}
$$

其中 \(\varepsilon\) 無因次，\(\rho_{scaffold}\) 是含孔的表觀密度，\(\rho_{material}\) 是支柱材料本身密度。代入 0.65 與 1.4 g/cm³：

Here \(\varepsilon\) is dimensionless, \(\rho_{scaffold}\) is the apparent density including the pores, and \(\rho_{material}\) is the density of the strut material itself. Substituting 0.65 and 1.4 g/cm³:

$$
\varepsilon = 1 - \frac{0.65}{1.4} = 1 - 0.464 = 0.536
$$

即 53.6%。題目 Aim 1 寫 70% 孔隙率，兩者不能同時成立：70% 時表觀密度應為 \(1.4 \times 0.30 = 0.42\) g/cm³。複合材料 PLGA/β-TCP 70:30 的實心密度又高於純 PLGA，因為 β-TCP 密度約 3 g/cm³ 量級；若用複合實心密度重算，推得孔隙率會更高。因此提案必須寫明密度基準：是純 PLGA、複合支柱，還是含微球的整體構建體。Hutmacher 2000 早已強調支架表徵要同時報告材料、結構與力學，單一數字沒有意義。

That is, 53.6%. Aim 1 in the brief states 70% porosity, and the two cannot hold at the same time: at 70%, the apparent density should be \(1.4 \times 0.30 = 0.42\) g/cm³. The solid density of the composite PLGA/β-TCP 70:30 is also higher than that of pure PLGA, because the density of β-TCP is on the order of about 3 g/cm³; if the calculation is redone with the composite solid density, the inferred porosity will be higher. The proposal must therefore state the density basis clearly: is it pure PLGA, the composite struts, or the whole construct including the microspheres? Hutmacher 2000 already emphasised that scaffold characterisation must report material, structure and mechanics together; a single number is meaningless.

模量估算有兩層。入門線性式 \(E = E_s(1-\varepsilon)\) 給出 \(1\ \text{GPa} \times 0.464 = 464\) MPa；開孔泡沫 Gibson–Ashby 式則為：

Modulus estimation has two levels. The introductory linear formula \(E = E_s(1-\varepsilon)\) gives \(1\ \text{GPa} \times 0.464 = 464\) MPa; the Gibson–Ashby formula for an open-cell foam is:

$$
\frac{E}{E_s} = C \left(\frac{\rho_{scaffold}}{\rho_{material}}\right)^2
$$

取 \(C \approx 1\)，得 \(E \approx 1\ \text{GPa} \times 0.464^2 = 216\) MPa。真實 3D 列印支架支柱排列規則、節點剛硬，結果可能介乎兩者，甚至因列印方向呈各向異性。松質骨模量約 0.1–2 GPa 量級、皮質骨約 10–20 GPa；216–464 MPa 對股骨髁松質骨區可接受，但對承重骨幹缺損必須配合內固定，不能宣稱支架單獨承重。真實案例上，Hollister 2005 以拓撲最佳化設計孔結構，在給定孔隙率下提高剛度，證明「孔隙率相同、架構不同、力學可差數倍」。

Taking \(C \approx 1\) gives \(E \approx 1\ \text{GPa} \times 0.464^2 = 216\) MPa. In a real 3D-printed scaffold the struts are regularly arranged and the nodes are stiff, so the result may lie between the two, and may even be anisotropic depending on the printing direction. The modulus of cancellous bone is on the order of about 0.1–2 GPa and that of cortical bone about 10–20 GPa; 216–464 MPa is acceptable for the cancellous-bone region of the femoral condyle, but for a load-bearing shaft defect it must be combined with internal fixation, and it cannot be claimed that the scaffold alone bears the load. In a real case, Hollister 2005 used topology optimisation to design the pore structure and raise stiffness at a given porosity, proving that "with the same porosity but a different architecture, the mechanics can differ several-fold".

```mermaid
graph LR
    A[表觀密度] --> B[孔隙率]
    B --> C[相對密度]
    C --> D[線性估算 464 MPa]
    C --> E[平方律估算 216 MPa]
    D --> F[壓縮試驗驗證]
    E --> F
    F --> G[修正列印參數]
```

## Deep Dive 2 MSC 擴增：倍增算術與生物現實

細胞擴增 cell expansion 的理想模型是指數生長：

The ideal model of cell expansion is exponential growth:

$$
N(t) = N_0 \cdot 2^{t/T_d}
$$

\(N_0\) 為起始可增殖細胞數，\(T_d\) 為倍增時間 doubling time。由 50,000 到 \(10^7\)，倍數 200，倍增次數 \(\log_2 200 = 7.64\)；\(T_d=36\) 小時，總時 275 小時，即 11.5 天。若接種效率只有 60%，要留在支架上 \(10^7\)，實際需準備約 \(1.67 \times 10^7\)，多 0.74 次倍增，約多 1.1 天；若老年供者 \(T_d\) 變 48 小時，理想時間已拉長至 15.3 天，再加遲滯期與檢測，臨床排程三週並不誇張。

\(N_0\) is the starting number of proliferative cells and \(T_d\) is the doubling time. From 50,000 to \(10^7\) is a factor of 200, so the number of doublings is \(\log_2 200 = 7.64\); with \(T_d=36\) hours, the total time is 275 hours, that is, 11.5 days. If the seeding efficiency is only 60%, then to have \(10^7\) remaining on the scaffold about \(1.67 \times 10^7\) must actually be prepared, which is 0.74 more doublings, about 1.1 more days; if an elderly donor's \(T_d\) becomes 48 hours, the ideal time already stretches to 15.3 days, and adding the lag phase and testing, a clinical schedule of three weeks is not an exaggeration.

方法細節要寫全：5 mL 骨髓抽吸液以 Ficoll 密度梯度（1.077 g/mL）分離單核細胞，α-MEM 加 10% FBS 與 FGF-2 5 ng/mL 擴增，目標傳代至 passage 3。注意 CFU-F 是能形成集落的前驅細胞估計，不等於全部單核細胞；50,000 這個起點本身有供者差異。品質控制至少包括無菌、支原體、內毒素、存活率、CD73/CD90/CD105 陽性與造血標誌陰性、三系分化。Bruder 1998 的 MSC 骨修復工作顯示擴增細胞可參與骨形成，但效價取決於細胞狀態而非單純數量。

The methodological details must be written in full: 5 mL of bone-marrow aspirate is separated into mononuclear cells by a Ficoll density gradient (1.077 g/mL), expanded in α-MEM plus 10% FBS and FGF-2 5 ng/mL, with the target of passaging to passage 3. Note that CFU-F is an estimate of precursor cells able to form colonies and is not equal to all mononuclear cells; the starting point of 50,000 itself varies between donors. Quality control includes at least sterility, mycoplasma, endotoxin, viability, CD73/CD90/CD105 positivity and haematopoietic-marker negativity, and tri-lineage differentiation. The MSC bone-repair work of Bruder 1998 showed that expanded cells can participate in bone formation, but potency depends on the state of the cells rather than simply on their number.

接種密度 \(10^6\) cells/mL、每支架 \(10^7\) 個，隱含支架有效體積約 10 mL 或多次接種濃縮；若大鼠支架只有約 0.1 mL 量級，密度換算完全不同。提案要分清人體構想劑量與大鼠實驗劑量，按缺損體積縮放並報告 cells per mm³，否則動物結果無法外推。

A seeding density of \(10^6\) cells/mL and \(10^7\) per scaffold imply an effective scaffold volume of about 10 mL or multiple concentrated seedings; if a rat scaffold is only on the order of about 0.1 mL, the density conversion is completely different. The proposal must distinguish the envisioned human dose from the rat experimental dose, scale by defect volume and report cells per mm³, otherwise the animal results cannot be extrapolated.

## Deep Dive 3 BMP-2 雙相釋放：突釋與緩釋的取捨

生長因子釋放 growth factor release 用雙相一級動力學 biphasic first-order kinetics 描述：

Growth factor release is described by biphasic first-order kinetics:

$$
\frac{M(t)}{M_{\infty}} = M_{fast}\left(1-e^{-k_{fast}t}\right) + M_{slow}\left(1-e^{-k_{slow}t}\right)
$$

\(M_{fast}=0.30\) 為快速相分率，\(M_{slow}=0.65\) 為慢速相分率，兩者合計 0.95，暗示約 5% 不可釋放或降解損失。\(t=21\) 天：

\(M_{fast}=0.30\) is the fast-phase fraction and \(M_{slow}=0.65\) is the slow-phase fraction; together they total 0.95, implying about 5% unreleasable material or degradation loss. At \(t=21\) days:

$$
\frac{M(21)}{M_{\infty}} = 0.30(1-e^{-10.5}) + 0.65(1-e^{-1.05}) \approx 0.300 + 0.423 = 0.723
$$

即 72.3%。第 1 天釋放約 \(0.30(1-e^{-0.5}) + 0.65(1-e^{-0.05}) = 0.118 + 0.032 = 15.0\%\)，並非敘述中的 30% 突釋；30% 是快速相總量，要數天才釋完。寫提案時要區分「快速相分率」與「第 1 天累積釋放」，這是評審最愛抓的定義滑移。

That is, 72.3%. The release on day 1 is about \(0.30(1-e^{-0.5}) + 0.65(1-e^{-0.05}) = 0.118 + 0.032 = 15.0\%\), not the 30% burst release in the narrative; 30% is the total amount of the fast phase, which takes several days to finish releasing. When writing the proposal, distinguish the "fast-phase fraction" from the "cumulative release on day 1"; this is the definitional slippage reviewers most love to catch.

若總載藥量以 5 μg 計，21 天釋出約 3.61 μg；若以 5 μg/mL 乘支架孔體積計，必須先定義體積。肝素功能化 PLGA 微球（200–300 μm）靠肝素–BMP-2 親和力減慢擴散，Meinel 2005 等工作顯示親和結合可降低突釋並保持活性。對照臨床 1.5 mg/mL，5 μg/mL 低 300 倍；低劑量論證要靠「局部保留時間長、細胞放大信號、異位骨化低」三點，並以劑量反應實驗（例如 0、1、5、25 μg/mL）證明 5 是甜蜜點而非隨手挑的數字。

If the total drug loading is taken as 5 μg, about 3.61 μg is released in 21 days; if it is taken as 5 μg/mL multiplied by the scaffold pore volume, the volume must first be defined. Heparin-functionalised PLGA microspheres (200–300 μm) rely on heparin–BMP-2 affinity to slow diffusion, and work such as Meinel 2005 showed that affinity binding can reduce burst release and preserve activity. Compared with the clinical 1.5 mg/mL, 5 μg/mL is 300 times lower; the low-dose argument must rest on the three points of "long local retention time, cellular amplification of the signal, and low ectopic ossification", and a dose–response experiment (for example 0, 1, 5 and 25 μg/mL) must prove that 5 is the sweet spot rather than a casually chosen number.

```mermaid
sequenceDiagram
    participant M as 微球
    participant S as 支架孔隙
    participant C as MSC
    participant B as 新骨
    M->>S: 快速相釋放 BMP-2
    S->>C: 受體結合與 Smad 信號
    C->>C: 成骨分化與 ALP 上升
    M->>S: 慢速相持續釋放
    C->>B: 基質分泌與礦化
    B->>B: 重塑與血管長入
```

## Deep Dive 4 灌流剪切：一個差兩個數量級的檢查

灌流生物反應器 perfusion bioreactor 中，圓管層流的壁剪切應力為：

In a perfusion bioreactor, the wall shear stress for laminar flow in a circular tube is:

$$
\tau_w = \frac{4\mu Q}{\pi r^3}
$$

\(\mu\) 為培養液黏度（約 1 mPa·s），\(Q\) 為單一孔道流量，\(r\) 為孔道半徑。解出 \(Q\)：

\(\mu\) is the viscosity of the culture medium (about 1 mPa·s), \(Q\) is the flow rate in a single pore channel, and \(r\) is the pore-channel radius. Solving for \(Q\):

$$
Q = \frac{\tau_w \pi r^3}{4\mu} = \frac{0.08 \times \pi \times (300\times10^{-6})^3}{4 \times 10^{-3}} \approx 1.70\times10^{-9}\ \text{m}^3/\text{s}
$$

換算約 102 μL/min（每條孔道）。題目寫 Q = 1–2 μL/min、目標剪切 0.05–0.1 Pa，兩者在 r = 300 μm 下不一致：1 μL/min 只給約 0.00079 Pa。若孔徑是 300 μm（半徑 150 μm），所需流量降為約 12.7 μL/min，仍高於 1–2。真實支架是多孔網絡，總流量分攤到許多平行孔道，單孔剪切更低；反之，局部狹窄處剪切可高數倍。

Converted, this is about 102 μL/min (per channel). The brief states Q = 1–2 μL/min and a target shear of 0.05–0.1 Pa, and the two are inconsistent at r = 300 μm: 1 μL/min gives only about 0.00079 Pa. If the pore diameter is 300 μm (radius 150 μm), the required flow falls to about 12.7 μL/min, still higher than 1–2. A real scaffold is a porous network, so the total flow is shared among many parallel pore channels and the shear in a single pore is even lower; conversely, the shear at a local constriction can be several times higher.

這不是要推翻題目，而是提案的加分位：明確寫出模型假設，指出名義流量與目標剪切需靠孔道尺寸、黏度或流速重新校準，並用粒子影像或壓降量測驗證。骨細胞對流體剪切敏感，約 0.01–1 Pa 範圍常被用作刺激窗口；5% 循環壓縮、1 Hz、每日 1 小時是另一種力學刺激，兩者疊加時要設單一刺激對照，否則分不清誰的功勞。14 天動態培養的終點指標應包括 DNA、ALP、鈣沉積與基因表現（RUNX2、osteocalcin）。

This is not meant to overturn the brief, but is a place where the proposal can gain marks: state the model assumptions explicitly, point out that the nominal flow rate and the target shear need to be recalibrated through pore-channel size, viscosity or flow velocity, and verify them with particle imaging or pressure-drop measurement. Bone cells are sensitive to fluid shear, and a range of about 0.01–1 Pa is often used as the stimulation window; 5% cyclic compression, 1 Hz, 1 hour per day is another kind of mechanical stimulation, and when the two are superimposed a single-stimulation control must be set, otherwise it is impossible to tell who deserves the credit. The endpoint indicators for 14 days of dynamic culture should include DNA, ALP, calcium deposition and gene expression (RUNX2, osteocalcin).

## Deep Dive 5 骨軟骨梯度與擴散：界面是設計核心

骨軟骨界面 osteochondral interface 在 2–3 mm 內由軟骨（E 約 0.01–0.1 MPa 量級，設計目標 0.1–1 MPa）過渡到軟骨下骨（E 1–5 GPa），跨度達四至五個數量級。PEGDA 光聚合水凝膠可調交聯密度，HA 納米粒子（20–50 nm）提高骨側剛度與成骨性；軟骨側孔徑 20–100 μm、孔隙率大於 70%，骨側孔徑 200–500 μm、孔隙率 60–70%。

The osteochondral interface transitions within 2–3 mm from cartilage (E on the order of about 0.01–0.1 MPa, with a design target of 0.1–1 MPa) to subchondral bone (E 1–5 GPa), a span of four to five orders of magnitude. A PEGDA photopolymerised hydrogel allows the crosslink density to be tuned, and HA nanoparticles (20–50 nm) raise the stiffness and osteogenicity of the bone side; on the cartilage side the pore size is 20–100 μm and the porosity is greater than 70%, while on the bone side the pore size is 200–500 μm and the porosity is 60–70%.

梯度形狀決定應力集中。指數梯度讓每單位厚度模量乘上固定倍數：

The shape of the gradient determines the stress concentration. An exponential gradient multiplies the modulus by a fixed factor per unit thickness:

$$
E(z) = E_{cartilage}\left(\frac{E_{bone}}{E_{cartilage}}\right)^{z/L}
$$

若 \(E_{cartilage}=0.5\) MPa、\(E_{bone}=2\) GPa、\(L=2\) mm，比值 4000；每 0.5 mm 模量乘 \(4000^{0.25}\approx 8.0\) 倍。線性梯度在軟骨端跳升太快，階梯梯度在每個界面產生剪切應力峰；指數梯度相對平滑，但製造需連續調光強或組成，品質控制較難。Lutolf 2005 的合成基質概念提醒：硬度、降解與配體密度可獨立調控，梯度不應只做模量一條曲線。

If \(E_{cartilage}=0.5\) MPa, \(E_{bone}=2\) GPa and \(L=2\) mm, the ratio is 4000; every 0.5 mm the modulus is multiplied by \(4000^{0.25}\approx 8.0\). A linear gradient rises too fast at the cartilage end, and a stepped gradient produces a shear-stress peak at each interface; an exponential gradient is relatively smooth, but manufacturing requires continuously adjusting the light intensity or composition, making quality control harder. The synthetic-matrix concept of Lutolf 2005 is a reminder that stiffness, degradation and ligand density can be tuned independently, and that the gradient should not be just a single modulus curve.

生長因子擴散 diffusion 以 Fick 定律估算時間尺度 \(t \sim L^2/(2D)\)。蛋白在水凝膠中 \(D\) 約 \(10^{-11}\) 至 \(10^{-10}\) m²/s；取 \(5\times10^{-11}\)、\(L=1\) mm，\(t \approx 2.8\) 小時。也就是說，若 TGF-β3 與 BMP-2 只是自由溶解，數小時便互相串擾，21 天培養下梯度早已消失。解法是微球包封、親和結合、共價固定或降解觸發釋放，並以螢光標記因子量測實際濃度剖面。Hubbell 1995 提出的生物活性材料思路正是把信號固定在材料中，讓位置資訊不被擴散抹除。

Growth factor diffusion uses Fick's law to estimate the time scale \(t \sim L^2/(2D)\). For a protein in a hydrogel, \(D\) is about \(10^{-11}\) to \(10^{-10}\) m²/s; taking \(5\times10^{-11}\) and \(L=1\) mm gives \(t \approx 2.8\) hours. In other words, if TGF-β3 and BMP-2 are merely freely dissolved, they cross-talk with each other within a few hours, and under 21 days of culture the gradient has long since disappeared. The solutions are microsphere encapsulation, affinity binding, covalent immobilisation or degradation-triggered release, with fluorescently labelled factors used to measure the actual concentration profile. The bioactive-materials idea proposed by Hubbell 1995 is precisely to fix the signal within the material so that positional information is not erased by diffusion.

```mermaid
stateDiagram-v2
    [*] --> 軟骨側
    軟骨側 --> 過渡區: TGF-beta3 主導
    過渡區 --> 骨側: BMP-2 主導
    骨側 --> 礦化骨: HA 與血管長入
    過渡區 --> 界面失敗: 剪切應力過高
    界面失敗 --> 重新設計梯度
    重新設計梯度 --> 過渡區
```

## Deliverable 1 交付物一：骨缺損修復研究提案

**類型 Type**：Research Proposal，3000–4000 字，PDF 加 Python 程式。

**Type**: Research Proposal, 3000–4000 words, PDF plus Python code.
**情境 Scenario**：你是 Langer Lab（MIT）博士後，為老年骨質疏鬆患者臨界尺寸股骨缺損提出組織工程策略，委員會要求完整處理三要素。

**Scenario**: You are a postdoctoral researcher in the Langer Lab (MIT), proposing a tissue-engineering strategy for a critical-sized femoral defect in an elderly osteoporotic patient, and the committee requires the triad to be handled in full.

### 必備章節 Required Sections

1. **Abstract 摘要**（200 字）：問題、方法、三個 Aim、預期結果一句話講完。

   **Abstract** (200 words): State the problem, the method, the three Aims and the expected results in a single pass.
2. **Specific Aims 具體目標**（300 字）：Aim 1 製造 3D 列印 PLGA/β-TCP 支架，孔隙率 70%、孔徑 300–400 μm；Aim 2 最佳化 MSC 接種密度與 BMP-2 遞送；Aim 3 在 Ovx 大鼠臨界缺損模型 12 週驗證。

   **Specific Aims** (300 words): Aim 1 manufactures a 3D-printed PLGA/β-TCP scaffold with 70% porosity and a pore size of 300–400 μm; Aim 2 optimises the MSC seeding density and BMP-2 delivery; Aim 3 validates it over 12 weeks in an Ovx rat critical-sized defect model.
3. **Background and Significance 背景與意義**（800 字）：臨界尺寸缺損定義（人類大於約 2 cm 不能自癒）；骨質疏鬆全球約 2 億患者、每年約 890 萬骨折；自體移植金標準但供量有限且供區發病，異體移植有免疫風險，高劑量 BMP-2 有副作用；組織工程同時回應三者。

   **Background and Significance** (800 words): The definition of a critical-sized defect (in humans, larger than about 2 cm and unable to heal by itself); osteoporosis affects about 200 million patients worldwide with about 8.9 million fractures each year; autograft is the gold standard but supply is limited and there is donor-site morbidity, allograft carries immune risk, and high-dose BMP-2 has side effects; tissue engineering answers all three at once.
4. **Research Design and Methods 研究設計與方法**（1500 字），見下五小節。

   **Research Design and Methods** (1500 words); see the five subsections below.
5. **Expected Outcomes 預期結果**（300 字）：量化寫 BV/TV、力學強度與組織學預期，不寫空泛「促進癒合」。

   **Expected Outcomes** (300 words): Write the BV/TV, mechanical strength and histology expectations quantitatively, not a vague "promotes healing".
6. **Limitations and Alternative Approaches 限制與替代方案**（200 字）：血管化、細胞品質、劑量失敗時的備案。

   **Limitations and Alternative Approaches** (200 words): Contingencies for vascularization, cell quality and dose failure.
7. **Budget Justification 預算理由**（200 字）：動物、μCT、微球與細胞培養成本對應 Aim。

   **Budget Justification** (200 words): The costs of animals, μCT, microspheres and cell culture mapped to the Aims.

### 方法五小節 Methods

- **4a 支架**：PLGA 50:50 / β-TCP 70:30，擠出式 3D 列印，300 μm 噴嘴，目標孔隙率 70%；SEM、micro-CT、壓縮試驗表徵；計算給定密度下孔隙率與模量，並解釋 53.6% 與 70% 的落差。

  **4a Scaffold**: PLGA 50:50 / β-TCP 70:30, extrusion-based 3D printing, a 300 μm nozzle, a target porosity of 70%; characterisation by SEM, micro-CT and compression testing; calculate the porosity and modulus at the given densities and explain the gap between 53.6% and 70%.
- **4b 細胞**：自體骨髓 MSC，Ficoll 1.077 g/mL 分離，α-MEM 加 10% FBS 加 FGF-2 5 ng/mL 擴增，每支架 \(10^7\) 個、接種密度 \(10^6\) cells/mL；計算由 50,000 CFU-F 至 \(10^7\) 的倍增次數與天數。

  **4b Cells**: Autologous bone-marrow MSCs, separated with Ficoll 1.077 g/mL, expanded in α-MEM plus 10% FBS plus FGF-2 5 ng/mL, \(10^7\) per scaffold at a seeding density of \(10^6\) cells/mL; calculate the number of doublings and the number of days from 50,000 CFU-F to \(10^7\).
- **4c 生長因子**：BMP-2 5 μg/mL（臨床 1.5 mg/mL 的三百分之一），肝素功能化 PLGA 微球 200–300 μm，突釋加緩釋；以雙相模型計算 21 天累積釋放。

  **4c Growth factor**: BMP-2 5 μg/mL (one three-hundredth of the clinical 1.5 mg/mL), heparin-functionalised PLGA microspheres of 200–300 μm, burst release plus sustained release; calculate the 21-day cumulative release with the biphasic model.
- **4d 生物反應器**：灌流 Q = 1–2 μL/min 名義值，目標壁剪切 0.05–0.1 Pa，14 天動態培養，5% 循環壓縮、1 Hz、每日 1 小時；計算 τw = 0.08 Pa、r = 300 μm 所需流量並校準不一致。

  **4d Bioreactor**: A nominal perfusion Q = 1–2 μL/min, a target wall shear of 0.05–0.1 Pa, 14 days of dynamic culture, 5% cyclic compression, 1 Hz, 1 hour per day; calculate the flow required for τw = 0.08 Pa and r = 300 μm and calibrate the inconsistency.
- **4e 體內驗證**：Ovx 大鼠（8 週齡、約 200 g），5 mm 股骨髁臨界缺損；五組為空缺損陰性對照、支架、支架加 MSC、支架加 MSC 加 BMP-2、自體移植陽性對照；12 週終點，X 光、μCT BV/TV、三點彎曲力學測試。

  **4e In vivo validation**: Ovx rats (8 weeks old, about 200 g), a 5 mm femoral condyle critical-sized defect; the five groups are an empty-defect negative control, scaffold, scaffold plus MSCs, scaffold plus MSCs plus BMP-2, and an autograft positive control; a 12-week endpoint, with X-ray, μCT BV/TV and three-point bending mechanical testing.

### 必做計算 Calculations Required（show all work 展示全過程）

1. 孔隙率 \(\varepsilon = 1 - \rho_{scaffold}/\rho_{material}\)。

   Porosity \(\varepsilon = 1 - \rho_{scaffold}/\rho_{material}\).
2. 支架模量：線性式與 Gibson–Ashby 式並列比較。

   Scaffold modulus: compare the linear formula and the Gibson–Ashby formula side by side.
3. MSC 擴增：50,000 至 \(10^7\)，\(T_d=36\) 小時需幾天。

   MSC expansion: from 50,000 to \(10^7\), how many days are needed when \(T_d=36\) hours.
4. BMP-2 累積釋放 \(M(21)\)。

   BMP-2 cumulative release \(M(21)\).
5. 灌流流量：τw = 0.08 Pa、r = 300 μm、μ = 1 mPa·s。

   Perfusion flow: τw = 0.08 Pa, r = 300 μm, μ = 1 mPa·s.

### 評分標準 Rubric 1

| Criterion 標準 | Points 分數 | Description 說明 |
|---|---:|---|
| Scientific rigor 科學嚴謹 | 30 | 計算正確、假設明示、落差有解釋 |
| Scaffold design rationale 支架理據 | 20 | 證據導向、文獻支持 |
| Trilineage integration 三系整合 | 15 | MSC 生物學完整 |
| Growth factor kinetics 因子動力學 | 15 | 定量模型、真實參數 |
| Bioreactor engineering 反應器工程 | 10 | 力學刺激有理據 |
| Clinical relevance 臨床相關 | 10 | 通往骨質疏鬆骨折治療的路徑清晰 |
| **Total 總分** | **100** | |

## Deliverable 2 交付物二：支架設計最佳化報告

**類型 Type**：Technical Report with Python Analysis，1500 字加程式。

**Type**: Technical Report with Python Analysis, 1500 words plus code.
**任務 Task**：為骨軟骨界面設計最佳支架；界面厚 2–3 mm，連接軟骨下骨（E = 1–5 GPa）與關節軟骨（E = 0.01–0.1 MPa），剛度梯度約一萬倍。

**Task**: Design the optimal scaffold for the osteochondral interface; the interface is 2–3 mm thick and connects subchondral bone (E = 1–5 GPa) with articular cartilage (E = 0.01–0.1 MPa), a stiffness gradient of about ten-thousand-fold.

### 設計要求 Requirements

- 軟骨側：E = 0.1–1 MPa，孔隙率大於 70%，孔徑 20–100 μm。

  Cartilage side: E = 0.1–1 MPa, porosity greater than 70%, pore size 20–100 μm.
- 骨側：E = 1–5 GPa，孔隙率 60–70%，孔徑 200–500 μm。注意 PEGDA 水凝膠本身達不到 GPa，骨側需高 HA 含量或複合骨架，報告要承認材料上限並提出複合策略。

  Bone side: E = 1–5 GPa, porosity 60–70%, pore size 200–500 μm. Note that a PEGDA hydrogel by itself cannot reach the GPa range, so the bone side needs a high HA content or a composite framework; the report must acknowledge the material limit and propose a composite strategy.
- 界面區：2 mm 內連續梯度，比較線性、指數、階梯三種形狀。

  Interface region: a continuous gradient within 2 mm, comparing the three shapes of linear, exponential and stepped.
- 材料系統：PEGDA 光聚合基底、HA 納米粒子 20–50 nm、軟骨側 TGF-β3、骨側 BMP-2。

  Material system: a PEGDA photopolymerised base, HA nanoparticles of 20–50 nm, TGF-β3 on the cartilage side and BMP-2 on the bone side.
- 分析任務：不同 PEGDA/HA 組成的力學性質、雙因子擴散、雙相釋放曲線、梯度最佳化，全部以 Python 完成並附圖與文字詮釋。

  Analysis tasks: the mechanical properties of different PEGDA/HA compositions, two-factor diffusion, biphasic release curves and gradient optimisation, all completed in Python with figures and written interpretation.

### Python 範例程式（可執行邏輯，附中文註解）

```python
import numpy as np

# 1) 支架孔隙率與模量 porosity and modulus
rho_scaf, rho_mat, E_mat = 0.65, 1.4, 1.0  # g/cm3, g/cm3, GPa
eps = 1 - rho_scaf / rho_mat
E_linear = E_mat * (1 - eps) * 1000          # MPa
E_ga = E_mat * (rho_scaf / rho_mat) ** 2 * 1000  # Gibson-Ashby, MPa
print(f"porosity={eps:.3f}, E_linear={E_linear:.0f} MPa, E_GA={E_ga:.0f} MPa")

# 2) MSC 擴增 doublings
doublings = np.log2(1e7 / 5e4)
days = doublings * 36 / 24
print(f"doublings={doublings:.2f}, ideal days={days:.1f}")

# 3) BMP-2 雙相釋放 biphasic release
t = np.linspace(0, 21, 211)
M = 0.30 * (1 - np.exp(-0.5 * t)) + 0.65 * (1 - np.exp(-0.05 * t))
print(f"M(1)={np.interp(1, t, M):.3f}, M(21)={M[-1]:.3f}")

# 4) 灌流流量 perfusion flow for target shear
tau, r, mu = 0.08, 300e-6, 1e-3  # Pa, m, Pa s
Q = tau * np.pi * r**3 / (4 * mu)        # m3/s per channel
print(f"Q={Q * 1e9 * 60:.1f} uL/min per channel")

# 5) 骨軟骨指數梯度 exponential gradient
z = np.linspace(0, 2, 9)                 # mm from cartilage to bone
E_grad = 0.5 * (2000 / 0.5) ** (z / 2)   # MPa, 0.5 MPa to 2 GPa
print("E(z) MPa:", np.round(E_grad, 2))

# 6) 擴散時間尺度 diffusion time scale
D, L = 5e-11, 1e-3                       # m2/s, m
print(f"diffusion time={L**2 / (2 * D) / 3600:.1f} h")
```

程式輸出應與手算一致：孔隙率 0.536、線性模量 464 MPa、平方律 216 MPa、倍增 7.64 次約 11.5 天、M(21) 約 0.723、單孔道流量約 102 μL/min、擴散時間約 2.8 小時。報告圖表至少包括模量–組成曲線、雙因子濃度剖面、釋放曲線、三種梯度比較；每張圖要有軸標籤、單位與一句結論。

The program output should agree with the hand calculations: a porosity of 0.536, a linear modulus of 464 MPa, a square-law modulus of 216 MPa, 7.64 doublings in about 11.5 days, M(21) of about 0.723, a single-channel flow of about 102 μL/min, and a diffusion time of about 2.8 hours. The report figures must include at least a modulus–composition curve, two-factor concentration profiles, a release curve and a comparison of the three gradients; every figure must have axis labels, units and a one-sentence conclusion.

```mermaid
classDiagram
    class Scaffold {
        porosity
        poreSize
        modulus
        degradationRate
    }
    class CellPopulation {
        seedingDensity
        viability
        differentiation
    }
    class GrowthFactor {
        dose
        releaseRate
        activity
    }
    class Bioreactor {
        flowRate
        shearStress
        compression
    }
    Scaffold --> CellPopulation
    Scaffold --> GrowthFactor
    Bioreactor --> Scaffold
    GrowthFactor --> CellPopulation
```

### 評分標準 Rubric 2

| Criterion 標準 | Points 分數 |
|---|---:|
| Mechanical gradient design 力學梯度設計 | 25 |
| Diffusion modeling 雙因子擴散建模 | 25 |
| Release kinetics optimization 釋放動力學最佳化 | 25 |
| Code quality and reproducibility 程式品質與可重現性 | 15 |
| Written interpretation 文字詮釋 | 10 |
| **Total 總分** | **100** |

## Deliverable 3 交付物三：每週研究反思

**類型 Type**：Research Journal，400–600 字。

**Type**: Research Journal, 400–600 words.

### 反思題目 Prompts

1. 血管化、規模化、免疫反應、監管四個挑戰中，哪個最根本？必須具體，引用本週數字。

   Among the four challenges of vascularization, scale-up, immune response and regulation, which is the most fundamental? It must be specific, citing this week's numbers.
2. Langer 1993 與 Vacanti 1993 已逾三十年：哪些預測成真、哪些未成真？領域如何改變？

   Langer 1993 and Vacanti 1993 are now more than thirty years old: which predictions came true and which did not? How has the field changed?
3. 若向 NIH 寫骨組織工程計畫，innovation 創新陳述寫什麼？兩至三句。

   If you were writing a bone tissue-engineering proposal to the NIH, what would the innovation statement say? Two to three sentences.
4. 選本週一篇閱讀文獻寫三句註解，說明為何會引用它。

   Choose one reading from this week and write a three-sentence annotation explaining why you would cite it.
5. 為 5 個核心心智模型自評信心 1–10；低於 7 分者寫明補強計劃。

   Self-rate your confidence in the 5 core mental models from 1–10; for any below 7, state a plan to strengthen it.

### 範例段落 Sample Entry（改寫示範）

「組織工程最根本的挑戰是血管化。沒有血管，厚於約 200 μm 的組織中心會因氧擴散限制而壞死。我讀過預血管化策略，包括 VEGF 遞送、微流體網絡與器官晶片，但實驗室到臨床的跳躍仍然巨大。Atala 2006 的自體膀胱構建體用了簡單路線：讓身體本身充當支架的生物反應器。這提示原位組織工程可能比體外製造複雜器官更具臨床可行性；本週 5 mm 缺損中心距邊緣 2.5 mm 的計算，正好量化了這場與血管長入速度的競賽。」

"The most fundamental challenge in tissue engineering is vascularization. Without blood vessels, the centre of tissue thicker than about 200 μm will necrose because of the oxygen diffusion limit. I have read about prevascularization strategies, including VEGF delivery, microfluidic networks and organ-on-a-chip, but the leap from the laboratory to the clinic is still enormous. The autologous bladder construct of Atala 2006 used a simple route: letting the body itself act as the scaffold's bioreactor. This suggests that in situ tissue engineering may be more clinically feasible than manufacturing complex organs in vitro; this week's calculation that the centre of a 5 mm defect is 2.5 mm from the edge exactly quantifies this race against the vascular ingrowth rate."

寫反思時避免只表態：每個判斷後面跟一個數字或一篇文獻。例如主張監管最根本，就要舉細胞產品效價測定與批次一致性的具體門檻；主張規模化最根本，就要算 \(10^7\) 細胞乘以每年病例數的產能缺口。

When writing the reflection, avoid merely taking a stance: every judgement should be followed by a number or a paper. For example, if you argue that regulation is the most fundamental, you must cite the specific thresholds for potency assays and batch consistency in cell products; if you argue that scale-up is the most fundamental, you must calculate the production-capacity gap of \(10^7\) cells multiplied by the number of cases per year.

```mermaid
flowchart LR
    A[閱讀文獻] --> B[提出判斷]
    B --> C[用數字檢驗]
    C --> D{證據足夠}
    D -->|是| E[寫入提案]
    D -->|否| F[設計補充實驗]
    F --> A
```

## 提交前檢查清單 Submission Checklist

- [ ] 交付物一 3000–4000 字，七章齊全，五項計算展示全過程並註明假設。

  Deliverable 1 is 3000–4000 words, all seven sections are complete, and the five calculations show the full working with the assumptions stated.
- [ ] 孔隙率 53.6% 與 70% 目標的落差有正面解釋，密度基準寫明。

  The gap between the 53.6% porosity and the 70% target is explained head-on, and the density basis is stated.
- [ ] BMP-2 區分快速相分率與第 1 天累積釋放，載藥總量定義清楚。

  For BMP-2, the fast-phase fraction is distinguished from the cumulative release on day 1, and the total drug loading is clearly defined.
- [ ] 灌流流量與剪切目標重新校準，單孔道與總流量分開報告。

  The perfusion flow and the shear target are recalibrated, and the single-channel flow and the total flow are reported separately.
- [ ] 動物組別、終點、BV/TV 與力學測試齊全，每組隻數有效果量理據。

  The animal groups, endpoint, BV/TV and mechanical testing are complete, and the number of animals per group has an effect-size rationale.
- [ ] 交付物二 Python 程式可重現，四類圖表有單位與結論句。

  The Deliverable 2 Python code is reproducible, and the four kinds of figures have units and conclusion sentences.
- [ ] 梯度比較包含線性、指數、階梯，並討論界面應力與製造可行性。

  The gradient comparison includes linear, exponential and stepped, and discusses interfacial stress and manufacturing feasibility.
- [ ] 交付物三 400–600 字，五題全答，判斷附數字或文獻。

  Deliverable 3 is 400–600 words, all five questions are answered, and the judgements are accompanied by numbers or literature.
- [ ] 所有引用為真實學者與正確年份，無虛構文獻。

  All citations are real scholars with correct years, with no fabricated literature.
- [ ] 檔案推至 deliverables 目錄，檔名與格式符合課程要求。

  The files are pushed to the deliverables directory, and the file names and formats meet the course requirements.


## 深度問題詳解總覽

以下逐題回答 10 個深度問題，每題給出計算或推理鏈、常見誤答與提案寫法。評分者看的不是結論本身，而是你能否把數字、機制與決策連起來。

The 10 deep questions are answered one by one below, each giving the calculation or chain of reasoning, common wrong answers and how to write it in the proposal. What the grader looks at is not the conclusion itself, but whether you can connect the numbers, the mechanism and the decision.

### 詳解 1 孔隙率不一致時改什麼

先算：\(\varepsilon = 1 - 0.65/1.4 = 53.6\%\)。三個選項：改宣稱（承認實際 54%，論證此值仍容許血管長入）、改設計（降低列印填充至表觀密度 0.42 g/cm³ 達 70%）、改基準（複合支柱密度高於純 PLGA，用正確實心密度重算）。最專業的做法是三者並行核查：量支柱材料真密度、micro-CT 量孔隙率、稱重算表觀密度，三法互證。力學上孔隙率 54% 模量約 216 MPa（平方律），70% 時相對密度 0.30，模量約 90 MPa，下降近六成；運輸上 70% 滲透率更高、細胞遷入更快。誤答是把兩個數字都抄進提案而不察覺矛盾；正確寫法是把落差變成 Aim 1 的最佳化變量，設 55%、65%、75% 三個孔隙率組比較力學與 BV/TV。

First calculate: \(\varepsilon = 1 - 0.65/1.4 = 53.6\%\). There are three options: change the claim (acknowledge that the actual value is 54% and argue that this value still permits vascular ingrowth), change the design (reduce the print infill to an apparent density of 0.42 g/cm³ to reach 70%), or change the basis (the composite strut density is higher than that of pure PLGA, so recalculate with the correct solid density). The most professional approach is to check all three in parallel: measure the true density of the strut material, measure the porosity by micro-CT, and calculate the apparent density by weighing, with the three methods corroborating one another. Mechanically, at 54% porosity the modulus is about 216 MPa (square law), while at 70% the relative density is 0.30 and the modulus is about 90 MPa, a fall of nearly sixty percent; in transport terms, 70% gives higher permeability and faster cell ingress. The wrong answer is to copy both numbers into the proposal without noticing the contradiction; the correct way to write it is to turn the gap into an optimisation variable in Aim 1, setting three porosity groups of 55%, 65% and 75% to compare mechanics and BV/TV.

### 詳解 2 線性混合律為何高估

線性式假設所有材料沿載荷方向平行承載，如同實心柱並聯；多孔支架的支柱多受彎曲，彎曲剛度隨支柱厚度四次方變化，整體模量因而隨相對密度平方下降。數字對比：相對密度 0.464，線性給 464 MPa，平方律給 216 MPa，相差 2.1 倍。決策影響：若用線性值宣稱可承重而實際只有一半，植入後支架塌陷、孔道閉塞、血管長入失敗，連鎖反應比單一數字錯誤嚴重。提案應以壓縮試驗實測為準，模型只作設計預測，並報告列印方向的各向異性。Gibson 1997 的泡沫力學框架與 Hollister 2005 的架構設計共同說明：提高模量的槓桿不只加材料，還可改支柱走向與節點設計。

The linear formula assumes that all the material carries load in parallel along the loading direction, like solid columns in parallel; the struts of a porous scaffold are mostly in bending, bending stiffness varies with the fourth power of strut thickness, and the overall modulus therefore falls with the square of the relative density. The numerical comparison: at a relative density of 0.464, the linear formula gives 464 MPa and the square law gives 216 MPa, a difference of 2.1-fold. The decision impact: if the linear value is used to claim load-bearing capacity while the actual value is only half, after implantation the scaffold collapses, the pore channels close and vascular ingrowth fails, a chain reaction more serious than a single numerical error. The proposal should take compression-test measurements as authoritative, use the model only for design prediction, and report the anisotropy with printing direction. The foam-mechanics framework of Gibson 1997 and the architecture design of Hollister 2005 together show that the lever for raising the modulus is not only adding material, but also changing the strut orientation and node design.

### 詳解 3 擴增時間為何拉長

理想算術：\(\log_2(10^7/5\times10^4) = 7.64\) 次倍增，36 小時一次共 11.5 天。拉長因素逐項加：起始 CFU-F 若只有 20,000 而非 50,000，多 1.32 次倍增約 2 天；老年供者倍增時間 48 小時，總時變 15.3 天；接種效率 60% 需多備 1.67 倍細胞，多約 1.1 天；每次傳代有貼附遲滯與消化損失；品質檢測（無菌、支原體、三系分化）需數天且不能跳過。合計三週合理。更深一層：傳代越多，衰老標誌上升、成骨潛能下降，所以「養久一點湊夠數」可能換來數量達標但效價不足。對策包括 FGF-2 維持增殖、低氧預處理、或改用異體細胞庫；提案要設放行標準 release criteria，數量與效價同時達標才植入。

The ideal arithmetic: \(\log_2(10^7/5\times10^4) = 7.64\) doublings, at 36 hours each totalling 11.5 days. Add the lengthening factors one by one: if the starting CFU-F is only 20,000 rather than 50,000, that is 1.32 more doublings, about 2 days; with an elderly donor doubling time of 48 hours, the total time becomes 15.3 days; a seeding efficiency of 60% requires preparing 1.67 times as many cells, about 1.1 more days; each passage has attachment lag and digestion losses; quality testing (sterility, mycoplasma, tri-lineage differentiation) takes several days and cannot be skipped. In total, three weeks is reasonable. At a deeper level, the more passages there are, the more senescence markers rise and osteogenic potential falls, so "culturing a bit longer to make up the number" may buy a quantity that meets the target but insufficient potency. Countermeasures include FGF-2 to maintain proliferation, hypoxic preconditioning, or switching to an allogeneic cell bank; the proposal must set release criteria, implanting only when both quantity and potency meet the target.

### 詳解 4 釋放 72.3% 的判讀

雙相模型 \(M(21)=0.30(1-e^{-10.5})+0.65(1-e^{-1.05})=72.3\%\)。判讀三層：第一，快速相 30% 在約一週內基本釋完（\(k_{fast}=0.5\)，半衰期 1.39 天），第 1 天累積僅約 15%，突釋高峰比敘述溫和；第二，慢速相半衰期約 13.9 天，21 天釋出慢相的 65%，覆蓋 MSC 成骨分化的關鍵兩至三週；第三，未釋放 27.7% 若在支架降解後期突然釋出，可能造成遲發異位骨化，需追蹤至 12 週終點並做異位骨組織學檢查。好壞取決於濃度–時間曲線是否落在治療窗口：太高引發腫脹與異位骨，太低無效。寫法上附劑量反應與生物活性數據，ELISA 質量加 ALP 活性雙報告。

The biphasic model gives \(M(21)=0.30(1-e^{-10.5})+0.65(1-e^{-1.05})=72.3\%\). There are three layers to the interpretation: first, the 30% fast phase is basically fully released within about a week (\(k_{fast}=0.5\), half-life 1.39 days), and the cumulative release on day 1 is only about 15%, so the burst-release peak is gentler than the narrative suggests; second, the slow phase has a half-life of about 13.9 days, and by 21 days 65% of the slow phase has been released, covering the critical two to three weeks of MSC osteogenic differentiation; third, if the unreleased 27.7% is suddenly released in the late stage of scaffold degradation, it may cause delayed ectopic ossification, so follow-up to the 12-week endpoint and histological examination for ectopic bone are needed. Whether it is good or bad depends on whether the concentration–time curve falls within the therapeutic window: too high causes swelling and ectopic bone, too low is ineffective. In writing, attach dose–response and biological-activity data, reporting both ELISA mass and ALP activity.

### 詳解 5 流量差兩個數量級的來源

公式 \(\tau_w = 4\mu Q/(\pi r^3)\) 對半徑三次方敏感。r = 300 μm、τw = 0.08 Pa 解得 Q 約 102 μL/min；1–2 μL/min 只給 0.0008–0.0016 Pa。差距來源可能是：題目把孔徑 300 μm 誤作半徑、流量指總流量而非單孔道、或剪切目標來自其他孔徑設計。即使半徑 150 μm，所需仍約 12.7 μL/min。工程處理：先定義幾何（孔徑分布、平行孔道數），再以達西定律估壓降、用實驗校準；若要維持低流量，就接受低剪切並改以循環壓縮為主要力學刺激，或縮小孔道、提高培養液黏度。最忌諱把不一致的數字並列而不自知；主動指出並校準，反而展示工程判斷力。

The formula \(\tau_w = 4\mu Q/(\pi r^3)\) is sensitive to the cube of the radius. With r = 300 μm and τw = 0.08 Pa, Q solves to about 102 μL/min; 1–2 μL/min gives only 0.0008–0.0016 Pa. The source of the gap may be that the brief mistook a pore diameter of 300 μm for the radius, that the flow rate refers to the total flow rather than a single pore channel, or that the shear target came from a different pore-size design. Even with a radius of 150 μm, about 12.7 μL/min is still required. The engineering treatment: first define the geometry (pore-size distribution, number of parallel pore channels), then estimate the pressure drop with Darcy's law and calibrate experimentally; if a low flow rate is to be maintained, accept low shear and instead use cyclic compression as the main mechanical stimulation, or shrink the pore channels and raise the viscosity of the culture medium. What must most be avoided is placing inconsistent numbers side by side without realising it; pointing it out and calibrating it proactively instead demonstrates engineering judgement.

### 詳解 6 血管空窗期的存活策略

氧有效擴散距離約 100–200 μm，缺損半徑 2.5 mm，中心細胞植入初期必然缺氧。存活靠四條線：MSC 本身耐低氧並分泌 VEGF 等促血管因子，低氧預處理可上調 HIF 通路；支架孔道 300–400 μm 引導血管沿孔長入，速度數量級每日 0.1–0.3 mm，抵達中心約 8–25 天；降低初始細胞密度減少耗氧，避免「接種越多、死得越快」的悖論；預血管化或共培養內皮細胞先建網絡，Levenberg 2005 證明可與宿主吻合。實驗上以 HIF-1α、VEGF、CD31 血管密度與細胞存活染色追蹤空窗期，而不是只看 12 週終點。提案若只寫終點 BV/TV，評審會問中間發生什麼事；加 2 週與 6 週中間時間點，故事才完整。

The effective oxygen diffusion distance is about 100–200 μm and the defect radius is 2.5 mm, so the central cells are inevitably hypoxic in the early stage after implantation. Survival rests on four lines: MSCs themselves tolerate hypoxia and secrete pro-angiogenic factors such as VEGF, and hypoxic preconditioning can upregulate the HIF pathway; the scaffold pore channels of 300–400 μm guide blood vessels to grow in along the pores at a rate on the order of 0.1–0.3 mm per day, reaching the centre in about 8–25 days; reducing the initial cell density reduces oxygen consumption, avoiding the paradox of "the more seeded, the faster they die"; and prevascularization or co-culture with endothelial cells builds the network first, which Levenberg 2005 proved can anastomose with the host. Experimentally, track the window period with HIF-1α, VEGF, CD31 vascular density and cell-viability staining, rather than looking only at the 12-week endpoint. If the proposal writes only the endpoint BV/TV, reviewers will ask what happened in between; adding intermediate time points at 2 weeks and 6 weeks makes the story complete.

### 詳解 7 Ovx 大鼠模型的外推邊界

能證明：雌激素缺乏背景下，支架加細胞加因子相對空缺損與自體移植的療效排序、劑量反應、材料降解與局部安全。不能直接證明：人類 2 cm 以上缺損的力學承載、數年重塑、老年多重共病與藥物交互、以及人體免疫反應。尺度差異是核心：大鼠 5 mm 缺損血管長入距離 2.5 mm，人類 2 cm 缺損達 10 mm，空窗期四倍；大鼠骨重塑速度亦快於人。8 週齡大鼠行卵巢切除後需等待骨量流失建立模型，提案應寫明 Ovx 後等待期與骨密度確認，否則「骨質疏鬆模型」只是標籤。外推寫法：大鼠結果支持進入大動物（如羊或豬）臨界缺損研究，而非直接宣稱臨床療效；這是轉譯誠實，也是評審信任的來源。

What it can prove: against a background of oestrogen deficiency, the ranking of efficacy of scaffold plus cells plus factor relative to the empty defect and the autograft, the dose–response, material degradation and local safety. What it cannot directly prove: the mechanical load-bearing of a human defect larger than 2 cm, remodelling over several years, multimorbidity and drug interactions in the elderly, and the human immune response. The difference in scale is the core: the vascular ingrowth distance for a 5 mm rat defect is 2.5 mm, while for a 2 cm human defect it reaches 10 mm, a window period four times as long; the rate of bone remodelling in rats is also faster than in humans. After ovariectomy at 8 weeks of age, rats need time for bone loss to establish the model, and the proposal should state the waiting period after Ovx and the confirmation of bone density, otherwise the "osteoporosis model" is only a label. The way to write the extrapolation: the rat results support proceeding to a large-animal (such as sheep or pig) critical-sized defect study, rather than directly claiming clinical efficacy; this is translational honesty and also the source of reviewer trust.

### 詳解 8 功效分析與每組隻數

兩組比較、雙側 α = 0.05、功效 80% 時，每組隻數近似：

For a two-group comparison with a two-sided α = 0.05 and 80% power, the number of animals per group is approximately:

$$
n = \frac{2(z_{1-\alpha/2}+z_{1-\beta})^2\sigma^2}{\Delta^2}
$$

\(\Delta=15\) 個百分點 BV/TV 差、\(\sigma=10\)，\(z\) 值 1.96 與 0.84：\(n = 2(2.80)^2(100)/225 \approx 7.0\)，每組 7 隻；加 15% 損耗約 8 隻，五組共 40 隻。若標準差其實 15，n 升至約 16 隻一組，總數翻倍，預算與倫理審查完全不同。因此提案要引用先導數據或文獻的 BV/TV 變異，並預設主要比較（例如第四組對第二組）與多重比較校正，避免五組任意兩兩檢驗灌水顯著性。動物數太少是假陰性，太多違反 3R 原則；功效分析是倫理與科學的交匯點。

With \(\Delta=15\) percentage points of BV/TV difference and \(\sigma=10\), the \(z\) values are 1.96 and 0.84: \(n = 2(2.80)^2(100)/225 \approx 7.0\), so 7 animals per group; adding 15% attrition gives about 8 animals, for a total of 40 across the five groups. If the standard deviation is actually 15, n rises to about 16 animals per group and the total doubles, making the budget and ethics review completely different. The proposal must therefore cite pilot data or literature values for BV/TV variability, and pre-specify the primary comparison (for example group four versus group two) and the correction for multiple comparisons, avoiding arbitrary pairwise testing among the five groups to inflate significance. Too few animals means a false negative, and too many violates the 3R principles; power analysis is where ethics and science meet.

### 詳解 9 梯度形狀的選擇

三種梯度比較：階梯式製造最易（分層澆鑄），但每個界面模量突變，剪切應力集中、易分層剝離；線性式在軟骨端由 0.5 MPa 快速上升，前 0.5 mm 已達約 500 MPa，相對軟骨是千倍跳變；指數式每 0.5 mm 乘約 8 倍，相對變化均勻，界面應力最平滑。結論通常選指數或分段指數，並以有限元分析驗證界面剪切峰值。製造上以連續調光強、HA 濃度梯度或微流體混合實現，品質控制量測每層模量與 HA 含量。還要記得生物梯度與力學梯度同步：孔徑由 20–100 μm 過渡至 200–500 μm、因子由 TGF-β3 過渡至 BMP-2，單做模量曲線不夠。報告圖表應同時畫 E(z)、孔徑(z) 與因子濃度(z) 三條剖面。

Comparing the three gradients: the stepped type is the easiest to manufacture (layer-by-layer casting), but the modulus changes abruptly at each interface, shear stress concentrates and delamination is likely; the linear type rises rapidly from 0.5 MPa at the cartilage end and has already reached about 500 MPa in the first 0.5 mm, a thousand-fold jump relative to cartilage; the exponential type multiplies by about 8 every 0.5 mm, so the relative change is uniform and the interfacial stress is the smoothest. The conclusion is usually to choose an exponential or piecewise-exponential gradient and to verify the interfacial shear peak with finite-element analysis. In manufacturing it is achieved by continuously adjusting the light intensity, an HA concentration gradient or microfluidic mixing, with quality control measuring the modulus and HA content of each layer. Remember also that the biological gradient and the mechanical gradient must be synchronised: the pore size transitions from 20–100 μm to 200–500 μm and the factor transitions from TGF-β3 to BMP-2, so making only a modulus curve is not enough. The report figures should plot the three profiles of E(z), pore size(z) and factor concentration(z) at the same time.

### 詳解 10 雙因子串擾的防治

自由擴散下 1 mm 距離只需約 2.8 小時（D = \(5\times10^{-11}\) m²/s），培養 14–21 天梯度必然抹平，軟骨側 BMP-2 串擾可致肥大與骨化，骨側 TGF-β3 過多可抑制礦化。防治四招：微球包封讓釋放受降解控制而非擴散；肝素或親和配體結合降低游離分率，Hubbell 1995 的固定化信號思路；共價接枝使因子只在原位作用；中間設屏障層或降解速率不同的過渡區。驗證方法：螢光標記 TGF-β3 與 BMP-2 量濃度剖面隨時間變化，配合軟骨側膠原 II 型與骨側膠原 I 型、礦化染色，證明表型邊界維持。Python 擴散模型應含結合項（reaction–diffusion），純 Fick 模型會高估串擾或低估保留，報告要討論模型邊界。

Under free diffusion, a distance of 1 mm takes only about 2.8 hours (D = \(5\times10^{-11}\) m²/s), so over 14–21 days of culture the gradient will inevitably be flattened; BMP-2 cross-talk on the cartilage side can cause hypertrophy and ossification, and too much TGF-β3 on the bone side can inhibit mineralisation. There are four countermeasures: microsphere encapsulation so that release is controlled by degradation rather than diffusion; binding to heparin or affinity ligands to reduce the free fraction, following the immobilised-signal idea of Hubbell 1995; covalent grafting so that the factor acts only in situ; and a barrier layer in the middle or a transition zone with a different degradation rate. The verification method: fluorescently label TGF-β3 and BMP-2 to measure how the concentration profiles change over time, together with type II collagen on the cartilage side and type I collagen and mineralisation staining on the bone side, to prove that the phenotypic boundary is maintained. The Python diffusion model should include a binding term (reaction–diffusion); a pure Fick model will overestimate cross-talk or underestimate retention, and the report must discuss the boundaries of the model.

## 參考學者與文獻線索 References

- Urist 1965：骨誘導現象，BMP 研究起點。
- Folkman 1971：血管生成概念。
- Wozney 1988：BMP 家族分子克隆。
- Caplan 1991：MSC 概念與治療潛力。
- Langer 1993 與 Vacanti 1993：組織工程綱領性綜述。
- Hubbell 1995：生物活性材料與固定化信號。
- Gibson 1997：細胞固體力學，泡沫平方律。
- Bruder 1998：擴增 MSC 骨修復。
- Pittenger 1999：骨髓 MSC 多系分化。
- Hutmacher 2000：支架設計與表徵。
- Hollister 2005：多孔支架架構設計。
- Karageorgiou 2005：孔隙率與孔徑對骨再生的影響。
- Levenberg 2005：預血管化構建體。
- Lutolf 2005：合成細胞外基質。
- Meinel 2005：生長因子遞送與保留策略。
- Atala 2006：自體膀胱構建體臨床報告。

## 本週自評結語

完成三份交付物後，你應能不看筆記講清一條鏈：孔隙率決定模量與運輸，細胞數量決定耗氧與效價，釋放動力學決定信號窗口，灌流剪切決定體外成熟品質，血管長入速度決定植入存活，功效分析決定證據可信度。任何一環只寫形容詞而沒有數字，都是提案的弱點。把每個宣稱綁一個可量測指標、每個指標綁一個對照組、每個對照綁一個決策門檻，這就是 BMED4604 第 19 週要訓練的工程思維。

After completing the three deliverables, you should be able to explain one chain without looking at your notes: porosity determines modulus and transport, cell number determines oxygen consumption and potency, release kinetics determines the signal window, perfusion shear determines the quality of in vitro maturation, the vascular ingrowth rate determines survival after implantation, and power analysis determines the credibility of the evidence. Any link written only with adjectives and no numbers is a weakness of the proposal. Binding every claim to a measurable indicator, every indicator to a control group, and every control to a decision threshold is the engineering thinking that Week 19 of BMED4604 is meant to train.
