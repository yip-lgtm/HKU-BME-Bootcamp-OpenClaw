# Week 19 Notes — Tissue Engineering 組織工程筆記

> **課程 Course**：BMED4604 Tissue Engineering 組織工程  
> **Course**: BMED4604 Tissue Engineering
> **編號 Item**：32　|　**類型 Type**：notes  
> **Item**: 32 | **Type**: notes
> **說明**：重寫教材，保留原文正確事實與結構，修正明顯錯誤並註明；引用為真實文獻。

**Note:** Rewritten teaching material that retains the correct facts and structure of the original, corrects obvious errors and flags them as such; the citations are to real literature.

## 導讀 Introduction

組織工程試圖以細胞、支架與訊號三者的組合修復或替代受損組織。它反覆遇到的瓶頸不是概念，而是尺度與整合：氧只能擴散約一二百微米、血管長入需要時間、免疫系統會對植入物作出反應、體外培養的組織要在體內承受真實力學負荷。本週材料要求學生同時用生物學、傳輸與力學三種語言描述同一構建物，並對臨床轉化宣稱保持證據意識。

Tissue engineering tries to repair or replace damaged tissue with a combination of cells, scaffold and signals. The bottleneck it repeatedly meets is not the concept but scale and integration: oxygen can diffuse only about one to two hundred micrometres, blood vessels take time to grow in, the immune system reacts to implants, and tissue cultured in vitro must bear real mechanical loads in vivo. This week's material requires students to describe the same construct in the three languages of biology, transport and mechanics, and to keep an evidence-conscious attitude towards claims of clinical translation.

### 筆記使用方式

先讀五個心智模型建立地圖，再用方程式做數量級估算，最後以深度問題自我檢測。每個數字都應追問來源、單位與適用條件；作答時先寫假設、再寫公式、最後檢查數量級是否生理合理。

First read the five mental models to build a map, then use the equations for order-of-magnitude estimates, and finally test yourself with the probing questions. For every number, ask about its source, units and conditions of applicability; when answering, write the assumptions first, then the formula, and finally check whether the order of magnitude is physiologically reasonable.

學習成果：完成後應能（1）中英雙語定義核心概念；（2）說明五個心智模型的適用條件；（3）用方程式做數量級估算並檢查單位；（4）就三個分歧提出各方最強論點並裁決；（5）把結論轉譯為臨床或設計含義並指出證據限制。

Learning outcomes: on completion you should be able to (1) define the core concepts bilingually in Chinese and English; (2) state the conditions under which the five mental models apply; (3) make order-of-magnitude estimates with the equations and check the units; (4) present the strongest argument on each side of the three disagreements and adjudicate between them; and (5) translate conclusions into clinical or design implications and identify the limits of the evidence.

## 雙語概念表 Bilingual Concept Table（中英對照）

| English | 中文 | 定義與判讀 Definition |
|---|---|---|
| Tissue engineering triad | 組織工程三元組 | 細胞、支架與訊號分子三者互相依存的設計框架。 |
| Scaffold porosity | 支架孔隙率 | 孔隙體積佔總體積比例，影響細胞長入、傳輸與力學強度。 |
| Pore size | 孔徑 | 骨組織工程常用約 100–500 μm 討論範圍，依材料與部位而異。 |
| Decellularization | 去細胞化 | 移除供體細胞保留細胞外基質的處理，須平衡免疫原性與基質損傷。 |
| Mesenchymal stromal cell | 間充質基質細胞 MSC | 可向骨、軟骨、脂肪等譜系分化的多能基質細胞群。 |
| Osteogenesis | 成骨分化 | 受 BMP、Wnt 與地塞米松等訊號調控的骨譜系分化。 |
| Angiogenesis | 血管新生 | 由 VEGF 等因子驅動的新血管形成，是厚組織存活前提。 |
| Controlled release | 控制釋放 | 以擴散、降解或親和作用調節生長因子釋放速率。 |
| Perfusion bioreactor | 灌流生物反應器 | 以流體灌流提供傳輸與剪切刺激的培養系統。 |
| Foreign body response | 異物反應 | 巨噬細胞與纖維包膜對植入物的慢性反應。 |

使用方法：遮住中文欄自測英文術語，再遮住定義欄用自己的話解釋；定義中出現數字者，追問該數字在甚麼條件下成立。術語首次出現應中英並列。

How to use this table: cover the Chinese column and test yourself on the English terms, then cover the definition column and explain each term in your own words; where a definition contains a number, ask under what conditions that number holds. Terms should be given in Chinese and English together at first mention.

## 五個核心心智模型 Five Core Mental Models

### 模型 1：三元組模型 Triad model

細胞提供功能、支架提供結構與黏附、訊號指導分化；缺任何一者，構建物都難以成熟。設計時須說明三者如何互相改變對方，而非並列清單。

Cells provide function, the scaffold provides structure and adhesion, and signals direct differentiation; without any one of the three, a construct can hardly mature. In design, state how the three change one another rather than listing them side by side.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 2：傳輸限制模型 Transport limit

氧擴散距離約 100–200 μm 決定無血管構建物的存活厚度；超過此限必須預血管化、灌流或降低細胞密度。

An oxygen diffusion distance of about 100-200 micrometres determines the viable thickness of an avascular construct; beyond this limit, prevascularisation, perfusion or reduced cell density is required.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 3：支架權衡模型 Scaffold tradeoff

孔隙率升則傳輸與長入好但強度跌；降解快則釋放快但支撐早失。所有支架參數都是權衡，沒有單一最優值。

Higher porosity improves transport and ingrowth but reduces strength; faster degradation gives faster release but earlier loss of support. All scaffold parameters are trade-offs with no single optimum.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 4：訊號時序模型 Signal timing

生長因子的劑量、順序與持續時間共同決定命運；同一因子早給與晚給效果可相反，順序釋放設計因此重要。

The dose, sequence and duration of growth factors jointly determine fate; the same factor given early or late can have opposite effects, which is why sequential-release design matters.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 5：力學指導模型 Mechanical guidance

基質剛度經整合素、Rho/ROCK 與 YAP/TAZ 影響分化；力學環境是訊號，不只是支撐。

Matrix stiffness influences differentiation through integrins, Rho/ROCK and YAP/TAZ; the mechanical environment is a signal, not merely a support.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：去細胞器官還是合成支架？

- **甲方最強論點**：去細胞派：保留天然基質成分與血管網絡幾何，生物訊號最完整。
  Strongest argument for side A: the decellularisation position retains the native matrix components and the geometry of the vascular network, so its biological signals are the most complete.
- **乙方最強論點**：合成派：成分定義清楚、批次一致、可調降解與力學、較易規模化與監管。
  Strongest argument for side B: the synthetic position offers clearly defined composition, batch-to-batch consistency, tunable degradation and mechanics, and easier scale-up and regulation.
- **裁決與判準**：裁決：依器官複雜度選；全器官幾何偏去細胞，定義明確的修復任務偏合成，兩者都須報告殘留 DNA 與力學數據。
  Adjudication and criterion: choose according to organ complexity, favouring decellularisation for whole-organ geometry and synthetics for well-defined repair tasks; either way, residual DNA and mechanical data must be reported.

- **Strongest argument for side A:** The decellularisation camp: it retains native matrix components and vascular-network geometry, giving the most complete biological signals.
- **Strongest argument for side B:** The synthetic camp: composition is clearly defined, batches are consistent, degradation and mechanics are tunable, and scale-up and regulation are easier.
- **Adjudication and criterion:** Adjudication: choose by organ complexity - decellularisation for whole-organ geometry, synthetics for well-defined repair tasks - and in both cases report residual DNA and mechanical data.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 2：胚胎幹細胞還是誘導多能幹細胞？

- **甲方最強論點**：ESC 派：多能性表徵最充分、分化規程成熟。
  Strongest argument for side A: the ESC position has the most fully characterised pluripotency and mature differentiation protocols.
- **乙方最強論點**：iPSC 派：可自體來源、避開胚胎倫理爭議，惟重編程突變與分化偏倚須篩查。
  Strongest argument for side B: the iPSC position allows an autologous source and avoids embryo-ethics controversies, although reprogramming mutations and differentiation bias must be screened for.
- **裁決與判準**：裁決：臨床路徑多採 iPSC 或成體細胞並嚴格質控；研究比較時須同時報告基因組穩定性與殘留未分化細胞檢測。
  Adjudication and criterion: clinical pathways mostly use iPSCs or adult cells under strict quality control, and research comparisons must report both genomic stability and assays for residual undifferentiated cells.

- **Strongest argument for side A:** The ESC camp: pluripotency is the most fully characterised and differentiation protocols are mature.
- **Strongest argument for side B:** The iPSC camp: autologous sourcing is possible and embryo-ethics controversies are avoided, although reprogramming mutations and differentiation bias must be screened for.
- **Adjudication and criterion:** Adjudication: clinical pathways mostly use iPSCs or adult cells with strict quality control; research comparisons must report both genomic stability and testing for residual undifferentiated cells.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 3：體外培養成熟還是植入體內成熟？

- **甲方最強論點**：體外派：條件可控、可在植入前驗證功能與安全性。
  Strongest argument for side A: the in vitro position keeps conditions controllable and allows function and safety to be verified before implantation.
- **乙方最強論點**：體內派：體內血管、力學與訊號環境無法在體外複製，過度體外成熟反而延誤整合。
  Strongest argument for side B: the in vivo position holds that the vascular, mechanical and signalling environment in the body cannot be replicated in vitro, and excessive in vitro maturation instead delays integration.
- **裁決與判準**：裁決：多數成功策略是體外做到可處理與初步功能、體內完成重塑；須預先定義植入前放行標準。
  Adjudication and criterion: most successful strategies achieve handleability and preliminary function in vitro and complete remodelling in vivo, with pre-implantation release criteria defined in advance.

- **Strongest argument for side A:** The in vitro camp: conditions are controllable and function and safety can be verified before implantation.
- **Strongest argument for side B:** The in vivo camp: the vascular, mechanical and signalling environment in vivo cannot be replicated in vitro, and excessive in vitro maturation instead delays integration.
- **Adjudication and criterion:** Adjudication: most successful strategies achieve handleability and preliminary function in vitro and complete remodelling in vivo; pre-implantation release criteria must be defined in advance.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

## 核心方程式 Key Equations（LaTeX）

### 方程式 1

$$\phi=1-\frac{\rho}{\rho_s}$$

孔隙率：表觀密度與固體密度之比。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Porosity: the ratio involving apparent density and solid density. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 2

$$\frac{M_t}{M_\infty}=kt^n$$

Korsmeyer–Peppas 釋放模型，n 指示機制，適用範圍限首約 60% 釋放。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

The Korsmeyer–Peppas release model, where n indicates the mechanism; its range of applicability is limited to roughly the first 60% of release. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 3

$$\frac{M_t}{M_\infty}=k_H\sqrt{t}$$

Higuchi 平方根釋放模型，假設擴散主導與偽穩態。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

The Higuchi square-root release model, assuming diffusion dominance and a pseudo-steady state. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 4

$$\tau_w=\frac{4\mu Q}{\pi r^3}$$

圓管壁面剪應力，用於估算灌流孔道剪切。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Wall shear stress in a circular tube, used to estimate shear in perfusion channels. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 5

$$L\sim\sqrt{\frac{2D C_0}{\dot{M}}}$$

氧擴散穿透深度數量級估算，C0 為表面濃度、Ṁ 為體積耗氧率。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Order-of-magnitude estimate of oxygen diffusion penetration depth, where C0 is surface concentration and M-dot is volumetric oxygen consumption rate. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 6

$$E_{\mathrm{eff}}\approx E_s(1-\phi)^2$$

多孔支架有效模量的 Gibson–Ashby 型數量級關係。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

A Gibson–Ashby-type order-of-magnitude relation for the effective modulus of a porous scaffold. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

## 本文件專屬部分：筆記使用方式 Applied Section

筆記深化法：每模型讀完寫一句「在甚麼情況下失效」，再到深度問題驗證；方程式親手代入一次，圖解能不看圖重述。

How to deepen the notes: after reading each model, write one sentence on 'under what conditions it fails', then verify it against the probing questions; substitute numbers into each equation by hand once, and be able to restate each diagram without looking at it.

```python
import numpy as np

def porosity(bulk_density, solid_density):
    return 1.0 - bulk_density / solid_density

def korsmeyer_peppas(t, k, n):
    """Fraction released; valid only for the first ~60% of release."""
    return np.minimum(k * np.asarray(t, dtype=float) ** n, 1.0)

def wall_shear_stress(mu_pa_s, flow_m3_s, radius_m):
    return 4 * mu_pa_s * flow_m3_s / (np.pi * radius_m**3)

def oxygen_penetration(diffusivity, surface_conc, consumption):
    return np.sqrt(2 * diffusivity * surface_conc / consumption)

if __name__ == "__main__":
    print("porosity:", round(porosity(0.35, 1.3), 3))
    print("release:", np.round(korsmeyer_peppas([1, 4, 9], 0.2, 0.5), 3))
    print("shear Pa:", wall_shear_stress(1e-3, 2e-9 / 60, 100e-6))
    print("O2 depth m:", oxygen_penetration(2e-9, 0.2, 0.01))
```

程式碼判讀：函數命名對應物理量、參數帶單位後綴、主程式給可核對輸出。先手算一案例再對照程式，不一致時逐行檢查單位換算與指數。

Reading the code: the function names correspond to physical quantities, the parameters carry unit suffixes, and the main program gives checkable output. First calculate one case by hand and then compare it with the program; if they disagree, check the unit conversions and exponents line by line.

## 五個深度探討 Five Deep Dives

### Deep Dive 1：血管化策略的比較

預血管化、血管生成因子釋放、動靜脈環與微流道灌流各有證據與代價。比較時須用同一終點：植入後多久形成灌注、壞死分率多少、功能維持多久。只報告 CD31 染色陽性不足以證明灌注。

Prevascularisation, release of angiogenic factors, arteriovenous loops and microfluidic perfusion each have their own evidence and costs. Comparisons must use the same endpoints: how long after implantation perfusion is established, what the necrotic fraction is, and how long function is maintained. Reporting positive CD31 staining alone is not sufficient to prove perfusion.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question — what will be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 2：孔徑閾值的生物學來源

孔太小細胞與血管無法長入、孔太大比表面積低且力學弱；約 100 μm 常被引為骨長入下限，但最佳值隨材料、部位與負荷而變。原文把單一數字當普遍最優應予修正：應報告範圍與條件。

If the pores are too small, cells and blood vessels cannot grow in; if they are too large, the specific surface area is low and the mechanics are weak. About 100 μm is often cited as the lower limit for bone ingrowth, but the optimum varies with material, site and loading. The original text's treatment of a single number as a universal optimum should be corrected: report a range and the conditions.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question — what will be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 3：地塞米松的劑量窗口

奈摩爾濃度地塞米松經糖皮質激素受體促進成骨相關基因表現，微摩爾則抑制增殖與礦化。劑量—反應呈窗口形，實驗報告必須給濃度與暴露時間，否則結果不可比。

Dexamethasone at nanomolar concentrations promotes expression of osteogenesis-related genes through the glucocorticoid receptor, whereas at micromolar concentrations it inhibits proliferation and mineralisation. The dose–response relationship is window-shaped, so experimental reports must give both concentration and exposure time, otherwise the results are not comparable.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question — what will be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 4：異物反應與纖維包膜

蛋白吸附、巨噬細胞黏附、異物巨細胞與纖維包膜是連續過程；表面化學、剛度與降解產物都可調節。目標未必是完全抑制免疫，而是引導至促修復表型並與功能終點連結。

Protein adsorption, macrophage adhesion, foreign-body giant cells and the fibrous capsule form a continuous process; surface chemistry, stiffness and degradation products can all modulate it. The goal is not necessarily to suppress immunity completely, but to guide it towards a pro-repair phenotype and link that to functional endpoints.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question — what will be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 5：臨床轉化的真正瓶頸

血管化、規模化製造、細胞來源一致性、監管分類與成本共同決定轉化；器官打印的瓶頸還包括多細胞圖案化、成熟時間與血管吻合。評估宣稱時要求人體證據等級而非動物照片。

Vascularisation, scale-up of manufacturing, consistency of cell source, regulatory classification and cost jointly determine translation; the bottlenecks for organ printing also include multicellular patterning, maturation time and vascular anastomosis. When assessing claims, demand a level of human evidence rather than photographs from animal studies.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question — what will be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

## 十個深度理解問題 Ten Probing Questions

1. 三元組中訊號為何被稱為資訊成分？缺失時發生甚麼？
   Why are signals in the triad called the informational component? What happens when they are absent?
2. 骨支架孔徑約 100 μm 下限的生物學機制是甚麼？
   What is the biological mechanism behind the lower limit of about 100 μm for pore size in bone scaffolds?
3. 氧擴散限制如何決定構建物厚度？三種克服策略各有何代價？
   How does the oxygen diffusion limit determine construct thickness? What are the costs of three strategies for overcoming it?
4. MSC 三系分化各由哪些關鍵訊號控制？
   Which key signals control each of the three lineages of MSC differentiation?
5. Korsmeyer–Peppas 指數 n=0.35 表示甚麼？適用條件是甚麼？
   What does a Korsmeyer–Peppas exponent of n=0.35 indicate? What are its conditions of applicability?
6. 灌流反應器剪應力如何估算？生物學意義是甚麼？
   How is shear stress in a perfusion bioreactor estimated? What is its biological significance?
7. PLGA 水解與膠原酶降解的釋放曲線有何不同？
   How do the release curves for PLGA hydrolysis and collagenase-mediated degradation differ?
8. 基質剛度如何經 YAP/TAZ 影響 MSC 命運？
   How does matrix stiffness influence MSC fate through YAP/TAZ?
9. 去細胞支架的放行標準應包括哪些量測？
   Which measurements should the release criteria for a decellularised scaffold include?
10. 為何器官打印預測反覆落空？列出可驗證的瓶頸。
   Why have predictions about organ printing repeatedly fallen short? List verifiable bottlenecks.

作答紀律：先結論、再機制、最後證據或數量級；數字給範圍與條件，臨床宣稱區分體外、動物與人體證據。

Answering discipline: conclusion first, then mechanism, and finally evidence or order of magnitude; give numbers as ranges with conditions, and for clinical claims distinguish in vitro, animal and human evidence.

## 十題編號詳解 Ten Numbered Solutions

### 詳解 1：資訊成分

生長因子與基質結合訊號告訴細胞分化方向與時序；缺訊號時細胞存活但不形成目標組織功能，支架只剩填充作用。

Growth factors and matrix-bound signals tell cells the direction and timing of differentiation; without signals, cells may survive but do not form the target tissue function, and the scaffold is left serving only as a filler.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 2：孔徑下限

孔須容許細胞遷移、血管芽長入與營養交換；過小形成緻密包膜、中心壞死。最佳範圍依組織而異，不應把 100 μm 當普遍常數。

The pores must allow cell migration, ingrowth of vascular sprouts and nutrient exchange; pores that are too small lead to a dense capsule and central necrosis. The optimal range varies by tissue, and 100 μm should not be treated as a universal constant.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 3：厚度限制

穿透深度數量級約 100–200 μm；預血管化、灌流通道、降低細胞密度或氧載體可延伸，但分別增加複雜度、剪切損傷或功能稀釋。

The penetration depth is of the order of 100–200 μm; prevascularisation, perfusion channels, reduced cell density or oxygen carriers can extend it, but they respectively add complexity, shear damage or dilution of function.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 4：三系訊號

成骨：BMP、Wnt、地塞米松；成軟骨：TGF-β 家族與低氧；成脂肪：PPARγ 激動與胰島素。訊號組合與時序共同作用，單因子解釋不足。

Osteogenesis: BMP, Wnt and dexamethasone; chondrogenesis: the TGF-β family and hypoxia; adipogenesis: PPARγ activation and insulin. Signal combinations and timing act together, so a single-factor explanation is insufficient.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 5：釋放指數

平板幾何 n 約 0.5 為 Fick 擴散，n=0.35 提示擴散主導但幾何或多分散影響；模型只適用首約 60% 釋放且須註明幾何。

For slab geometry, n of about 0.5 indicates Fickian diffusion, while n=0.35 suggests diffusion dominance with geometric or polydispersity effects; the model applies only to roughly the first 60% of release and the geometry must be stated.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 6：剪應力

以 τ=4μQ/(πr³) 估算單孔道剪切；適度剪切促進傳輸與成骨訊號，過高造成細胞脫落與損傷，須與流量分布一併報告。

Use τ=4μQ/(πr³) to estimate the shear in a single channel; moderate shear promotes transport and osteogenic signalling, whereas excessive shear causes cell detachment and damage, and it must be reported together with the flow distribution.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 7：降解機制

PLGA 本體水解、自催化加速，釋放可出現突釋與後期加速；膠原酶降解由細胞局部調控、與重塑耦合，曲線更依細胞活性。

PLGA undergoes bulk hydrolysis with autocatalytic acceleration, so release can show a burst and late-stage acceleration; collagenase-mediated degradation is locally regulated by cells and coupled to remodelling, so the curve depends more on cell activity.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 8：剛度感測

硬基質促進黏著斑成熟、Rho/ROCK 張力與 YAP/TAZ 核轉位，偏成骨；軟基質偏神經或脂肪方向。效應依配體密度與黏彈性而變。

A stiff matrix promotes focal-adhesion maturation, Rho/ROCK tension and YAP/TAZ nuclear translocation, favouring osteogenesis; a soft matrix favours neural or adipogenic directions. The effect varies with ligand density and viscoelasticity.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 9：放行標準

殘留 DNA 量與片段長度、內毒素、力學強度、基質成分保留、無菌與病毒清除驗證；標準須在實驗前定義。

The amount and fragment length of residual DNA, endotoxin, mechanical strength, retention of matrix components, sterility and validation of viral clearance; the criteria must be defined before the experiment.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

### 詳解 10：打印瓶頸

多細胞活性與圖案精度、血管網絡吻合、成熟時間、規模化質控與監管證據；每一項都需量化終點而非口號。

Multicellular viability and patterning precision, anastomosis of the vascular network, maturation time, quality control at scale and regulatory evidence; each of these needs a quantified endpoint rather than a slogan.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion without a mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion — mechanism — order of magnitude — limitations'; this is the key to how marking distinguishes grades.

## 圖解 Mermaid Diagrams（五種不同類型）

### 圖 1 流程圖 Flowchart
```mermaid
flowchart TD
    A[讀題並列出已知量] --> B[判斷主導機制]
    B --> C{假設成立嗎}
    C -->|成立| D[選模型與方程式]
    C -->|不成立| E[換模型或加修正]
    D --> F[代入數值檢查單位]
    E --> F
    F --> G[數量級檢查]
    G --> H[結論與限制]
```

### 圖 2 時序圖 Sequence Diagram
```mermaid
sequenceDiagram
    participant S as 學生 Student
    participant M as 模型 Model
    participant D as 數據 Data
    S->>M: 提出假設與參數
    M->>S: 給出可檢驗預測
    S->>D: 量測或查文獻
    D->>S: 回傳數據與不確定度
    S->>M: 比較並修正
```

### 圖 3 狀態圖 State Diagram
```mermaid
stateDiagram-v2
    [*] --> 直覺
    直覺 --> 定量: 寫出方程式
    定量 --> 驗證: 對照數據
    驗證 --> 直覺: 假設錯誤
    驗證 --> 應用: 預測成立
    應用 --> [*]
```

### 圖 4 類別圖 Class Diagram
```mermaid
classDiagram
    class 核心概念 {
        +定義 Definition
        +單位 Units
        +適用條件 Conditions
    }
    class 心智模型 {
        +預測 Prediction
        +限制 Limitations
    }
    class 方程式 {
        +參數 Parameters
        +邊界條件 Boundary
    }
    心智模型 --> 核心概念 : 使用
    心智模型 --> 方程式 : 量化
```

### 圖 5 甘特圖 Gantt
```mermaid
gantt
    title 本週學習計劃 Weekly Plan
    dateFormat YYYY-MM-DD
    section 概念
    雙語概念表與心智模型 :a1, 2026-12-15, 2d
    方程式推導與估算 :a2, after a1, 2d
    section 應用
    深度問題與詳解 :b1, after a2, 2d
    自我測驗與檢討 :b2, after b1, 1d
```

### 圖 6 心智圖 Mindmap
```mermaid
mindmap
  root((Week 19 Notes))
    概念 Concepts
      組織工程三元組
      支架孔隙率
    應用 Applications
      臨床 Clinical
      設計 Design
```

## 原文結構保留 Original Structure Retained

以下為原文標題結構，確保重寫未遺漏範圍；原文明顯錯誤已在上文修正並註明，以修正表述為準。

Below is the heading structure of the original text, ensuring that the rewrite has not omitted any scope; obvious errors in the original have been corrected and flagged above, and the corrected statements take precedence.

- # Week 19 Notes — Tissue Engineering (BMED4604)
  # Week 19 Notes — Tissue Engineering (BMED4604)
- ## 問題 1：5 個核心心智模型 (5 Mental Models)
  ## Question 1: 5 Core Mental Models (5 Mental Models)
- ### 1. The Tissue Engineering Triad / 組織工程三元組
  ### 1. The Tissue Engineering Triad / The Tissue Engineering Triad
- ### 2. Scaffold Design Principles / 支架設計原理
  ### 2. Scaffold Design Principles / Scaffold Design Principles
- ### 3. Stem Cell Trilineage Differentiation / 幹細胞三系分化
  ### 3. Stem Cell Trilineage Differentiation / Stem Cell Trilineage Differentiation
- ### 4. Growth Factor Signaling & Release Kinetics / 生長因子信號與釋放動力學
  ### 4. Growth Factor Signaling & Release Kinetics / Growth Factor Signaling & Release Kinetics
- ### 5. Bioreactor Mechanics & Mechanical Stimulation / 生物反應器力學與機械刺激
  ### 5. Bioreactor Mechanics & Mechanical Stimulation / Bioreactor Mechanics & Mechanical Stimulation
- ## 問題 2：3 個根本分歧 (3 Fundamental Disagreements)
  ## Question 2: 3 Fundamental Disagreements (3 Fundamental Disagreements)
- ### 分歧 1：Decellularized Organs vs. Synthetic Scaffolds — Which Paradigm Wins?
  ### Disagreement 1: Decellularized Organs vs. Synthetic Scaffolds — Which Paradigm Wins?
- ### 分歧 2：Embryonic Stem Cells (ESCs) vs. Induced Pluripotent Stem Cells (iPSCs)
  ### Disagreement 2: Embryonic Stem Cells (ESCs) vs. Induced Pluripotent Stem Cells (iPSCs)
- ### 分歧 3：In Vivo vs. In Vitro Tissue Engineering — Where to Grow Tissue?
  ### Disagreement 3: In Vivo vs. In Vitro Tissue Engineering — Where to Grow Tissue?
- ## 問題 3：10 個深度問題 (10 Probing Questions)
  ## Question 3: 10 Probing Questions (10 Probing Questions)
- ### Q1: Why is the minimum pore size for bone tissue engineering scaffolds ~100 μm? What is the biological mechanism that sets this threshold?
  ### Q1: Why is the minimum pore size for bone tissue engineering scaffolds ~100 μm? What is the biological mechanism that sets this threshold?
- ### Q2: The diffusion limit for oxygen in tissue is ~200 μm. How does this constrain the maximum thickness of engineered tissue? What strategies have been developed to overcome this?
  ### Q2: The diffusion limit for oxygen in tissue is ~200 μm. How does this constrain the maximum thickness of engineered tissue? What strategies have been developed to overcome this?
- ### Q3: In MSC osteogenesis, dexamethasone is required at nM concentrations but is toxic at μM. What is the molecular mechanism of dexamethasone's pro-osteogenic effect?
  ### Q3: In MSC osteogenesis, dexamethasone is required at nM concentrations but is toxic at μM. What is the molecular mechanism of dexamethasone's pro-osteogenic effect?
- ### Q4: Design a sequential delivery system for BMP-2 (fast release) and TGF-β3 (slow release) for osteochondral interface engineering. What polymer system would you use and why?
  ### Q4: Design a sequential delivery system for BMP-2 (fast release) and TGF-β3 (slow release) for osteochondral interface engineering. What polymer system would you use and why?
- ### Q5: In a perfusion bioreactor with flow rate Q = 1 mL/min through a cylindrical scaffold (diameter = 5 mm, length = 10 mm), calculate the wall shear stress. What is the biological significance of this shear stress?
  ### Q5: In a perfusion bioreactor with flow rate Q = 1 mL/min through a cylindrical scaffold (diameter = 5 mm, length = 10 mm), calculate the wall shear stress. What is the biological significance of this shear stress?
- ### Q6: Compare the degradation mechanisms of PLGA (hydrolytic ester cleavage) vs. collagenase-mediated degradation of collagen scaffolds. How do these different mechanisms affect the release profile of encapsulated cells?
  ### Q6: Compare the degradation mechanisms of PLGA (hydrolytic ester cleavage) vs. collagenase-mediated degradation of collagen scaffolds. How do these different mechanisms affect the release profile of encapsulated cells?
- ### Q7: What is the "foreign body response" to tissue engineering scaffolds? How do you design a scaffold to minimize fibrous encapsulation?
  ### Q7: What is the "foreign body response" to tissue engineering scaffolds? How do you design a scaffold to minimize fibrous encapsulation?
- ### Q8: The field has been predicting "organ printing will replace transplants in 10 years" since 2000. What are the fundamental barriers that have prevented this from happening? Be specific about cellular, vascular, and regulatory challenges.
  ### Q8: The field has been predicting "organ printing will replace transplants in 10 years" since 2000. What are the fundamental barriers that have prevented this from happening? Be specific about cellular, vascular, and regulatory challenges.
- ### Q9: How does the mechanical stiffness of a hydrogel scaffold (E ~ 0.1–100 kPa) influence MSC fate decisions? What are the proposed molecular mechanisms (YAP/TAZ, Rho/ROCK)?
  ### Q9: How does the mechanical stiffness of a hydrogel scaffold (E ~ 0.1–100 kPa) influence MSC fate decisions? What are the proposed molecular mechanisms (YAP/TAZ, Rho/ROCK)?

## 附錄：原文要點對照 Appendix

原文篇幅較長，以標題結構對照涵蓋範圍，核心事實、方程式與引用已整合於上文。複習時把原文每標題對應到心智模型或深度探討。

The original text is long, so its coverage is mapped by heading structure, while the core facts, equations and citations have been integrated above. When revising, map each heading of the original to a mental model or a deep dive.

- 對照：# Week 19 Notes — Tissue Engineering (BMED4604)
  Comparison: # Week 19 Notes — Tissue Engineering (BMED4604)
- 對照：## 問題 1：5 個核心心智模型 (5 Mental Models)
  Comparison: ## Question 1: 5 Core Mental Models (5 Mental Models)
- 對照：### 1. The Tissue Engineering Triad / 組織工程三元組
  Comparison: ### 1. The Tissue Engineering Triad / The Tissue Engineering Triad
- 對照：### 2. Scaffold Design Principles / 支架設計原理
  Comparison: ### 2. Scaffold Design Principles / Scaffold Design Principles
- 對照：### 3. Stem Cell Trilineage Differentiation / 幹細胞三系分化
  Comparison: ### 3. Stem Cell Trilineage Differentiation / Stem Cell Trilineage Differentiation
- 對照：### 4. Growth Factor Signaling & Release Kinetics / 生長因子信號與釋放動力學
  Comparison: ### 4. Growth Factor Signaling & Release Kinetics / Growth Factor Signaling & Release Kinetics
- 對照：### 5. Bioreactor Mechanics & Mechanical Stimulation / 生物反應器力學與機械刺激
  Comparison: ### 5. Bioreactor Mechanics & Mechanical Stimulation / Bioreactor Mechanics & Mechanical Stimulation
- 對照：## 問題 2：3 個根本分歧 (3 Fundamental Disagreements)
  Comparison: ## Question 2: 3 Fundamental Disagreements (3 Fundamental Disagreements)
- 對照：### 分歧 1：Decellularized Organs vs. Synthetic Scaffolds — Which Paradigm Wins?
  Comparison: ### Disagreement 1: Decellularized Organs vs. Synthetic Scaffolds — Which Paradigm Wins?
- 對照：### 分歧 2：Embryonic Stem Cells (ESCs) vs. Induced Pluripotent Stem Cells (iPSCs)
  Comparison: ### Disagreement 2: Embryonic Stem Cells (ESCs) vs. Induced Pluripotent Stem Cells (iPSCs)
- 對照：### 分歧 3：In Vivo vs. In Vitro Tissue Engineering — Where to Grow Tissue?
  Comparison: ### Disagreement 3: In Vivo vs. In Vitro Tissue Engineering — Where to Grow Tissue?
- 對照：## 問題 3：10 個深度問題 (10 Probing Questions)
  Comparison: ## Question 3: 10 Probing Questions (10 Probing Questions)
- 對照：### Q1: Why is the minimum pore size for bone tissue engineering scaffolds ~100 μm? What is the biological mechanism that sets this threshold?
  Comparison: ### Q1: Why is the minimum pore size for bone tissue engineering scaffolds ~100 μm? What is the biological mechanism that sets this threshold?
- 對照：### Q2: The diffusion limit for oxygen in tissue is ~200 μm. How does this constrain the maximum thickness of engineered tissue? What strategies have been developed to overcome this?
  Comparison: ### Q2: The diffusion limit for oxygen in tissue is ~200 μm. How does this constrain the maximum thickness of engineered tissue? What strategies have been developed to overcome this?
- 對照：### Q3: In MSC osteogenesis, dexamethasone is required at nM concentrations but is toxic at μM. What is the molecular mechanism of dexamethasone's pro-osteogenic effect?
  Comparison: ### Q3: In MSC osteogenesis, dexamethasone is required at nM concentrations but is toxic at μM. What is the molecular mechanism of dexamethasone's pro-osteogenic effect?
- 對照：### Q4: Design a sequential delivery system for BMP-2 (fast release) and TGF-β3 (slow release) for osteochondral interface engineering. What polymer system would you use and why?
  Comparison: ### Q4: Design a sequential delivery system for BMP-2 (fast release) and TGF-β3 (slow release) for osteochondral interface engineering. What polymer system would you use and why?
- 對照：### Q5: In a perfusion bioreactor with flow rate Q = 1 mL/min through a cylindrical scaffold (diameter = 5 mm, length = 10 mm), calculate the wall shear stress. What is the biological significance of this shear stress?
  Comparison: ### Q5: In a perfusion bioreactor with flow rate Q = 1 mL/min through a cylindrical scaffold (diameter = 5 mm, length = 10 mm), calculate the wall shear stress. What is the biological significance of this shear stress?
- 對照：### Q6: Compare the degradation mechanisms of PLGA (hydrolytic ester cleavage) vs. collagenase-mediated degradation of collagen scaffolds. How do these different mechanisms affect the release profile of encapsulated cells?
  Comparison: ### Q6: Compare the degradation mechanisms of PLGA (hydrolytic ester cleavage) vs. collagenase-mediated degradation of collagen scaffolds. How do these different mechanisms affect the release profile of encapsulated cells?
- 對照：### Q7: What is the "foreign body response" to tissue engineering scaffolds? How do you design a scaffold to minimize fibrous encapsulation?
  Comparison: ### Q7: What is the "foreign body response" to tissue engineering scaffolds? How do you design a scaffold to minimize fibrous encapsulation?
- 對照：### Q8: The field has been predicting "organ printing will replace transplants in 10 years" since 2000. What are the fundamental barriers that have prevented this from happening? Be specific about cellular, vascular, and regulatory challenges.
  Comparison: ### Q8: The field has been predicting "organ printing will replace transplants in 10 years" since 2000. What are the fundamental barriers that have prevented this from happening? Be specific about cellular, vascular, and regulatory challenges.
- 對照：### Q9: How does the mechanical stiffness of a hydrogel scaffold (E ~ 0.1–100 kPa) influence MSC fate decisions? What are the proposed molecular mechanisms (YAP/TAZ, Rho/ROCK)?
  Comparison: ### Q9: How does the mechanical stiffness of a hydrogel scaffold (E ~ 0.1–100 kPa) influence MSC fate decisions? What are the proposed molecular mechanisms (YAP/TAZ, Rho/ROCK)?

## 參考文獻 References

1. Langer, R., & Vacanti, J. P. (1993). Tissue engineering. Science, 260(5110), 920–926.
2. Lutolf, M. P., & Hubbell, J. A. (2005). Synthetic biomaterials as instructive extracellular microenvironments for morphogenesis in tissue engineering. Nature Biotechnology, 23(1), 47–55.
3. Khademhosseini, A., & Langer, R. (2007). Microengineered hydrogels for tissue engineering. Biomaterials, 28(32), 5087–5092.
4. Engler, A. J., Sen, S., Sweeney, H. L., & Discher, D. E. (2006). Matrix elasticity directs stem cell lineage specification. Cell, 126(4), 677–689.
5. Atala, A. (2009). Engineering tissues, organs and cells. Journal of Tissue Engineering and Regenerative Medicine, 3(2), 83–96.

引用紀律：正文提及學者同時給年份，文末列完整出處；不引用未讀文獻，不把教科書轉引當原典；參數註明來源與量測條件。

Citation discipline: when a scholar is mentioned in the main text, give the year as well, and list the full source at the end; do not cite literature you have not read, and do not treat a textbook's secondary citation as the primary source; state the source and measurement conditions for parameters.

