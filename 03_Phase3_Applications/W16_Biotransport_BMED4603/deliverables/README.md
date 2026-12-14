# Week 16 Deliverables — Biotransport 生物傳輸作業

> **課程 Course**：BMED4603 Transport Processes in Biological Systems 生物系統傳輸過程  
> **編號 Item**：26　|　**類型 Type**：deliverables  
> **說明**：重寫教材，保留原文正確事實與結構，修正明顯錯誤並註明；引用為真實文獻。

**Note:** Rewritten teaching material that retains the correct facts and structure of the original, corrects obvious errors and flags them as such; the citations are to real literature.

## 導讀 Introduction

生物傳輸研究物質、動量與能量如何在血管、毛細血管壁與組織間質中移動。核心困難不在公式本身，而在尺度：同一分子在細胞內靠擴散已足夠，在器官尺度卻必須靠對流；同一條毛細血管在動脈端濾過、在靜脈端與淋巴系統共同維持間質體積平衡。理解本週內容的關鍵，是先判斷主導機制，再選模型，最後檢查單位、邊界條件與生理參數是否合理。所有估算都應報告數量級與敏感度，而非假裝精確到小數後多位。

Biotransport studies how matter, momentum and energy move through blood vessels, capillary walls and the tissue interstitium. The core difficulty is not the formulae themselves but scale: diffusion is sufficient for the same molecule inside a cell, whereas convection is essential at the organ scale; the same capillary filters at its arteriolar end and, together with the lymphatic system at the venular end, maintains interstitial volume balance. The key to understanding this week's material is first to identify the dominant mechanism, then choose a model, and finally check whether the units, boundary conditions and physiological parameters are reasonable. All estimates should report order of magnitude and sensitivity, rather than pretending to be precise to many decimal places.

### 作業使用方式

保留原文作業結構與評分比例，補上解題策略、範例格式與自檢清單。提交前核對：假設是否寫明、單位是否一致、圖表是否標註、結論是否回應臨床或設計含義。範例只示範格式與推理深度。

The original assignment structure and mark allocation are retained, with problem-solving strategies, an example format and a self-check list added. Before submitting, check that the assumptions are stated, the units are consistent, the figures and tables are labelled, and the conclusion addresses the clinical or design implications. The examples demonstrate only format and depth of reasoning.

學習成果：完成後應能（1）中英雙語定義核心概念；（2）說明五個心智模型的適用條件；（3）用方程式做數量級估算並檢查單位；（4）就三個分歧提出各方最強論點並裁決；（5）把結論轉譯為臨床或設計含義並指出證據限制。

Learning outcomes: on completion you should be able to (1) define the core concepts bilingually in Chinese and English; (2) state the conditions under which the five mental models apply; (3) make order-of-magnitude estimates with the equations and check the units; (4) present the strongest argument on each side of the three disagreements and adjudicate between them; and (5) translate conclusions into clinical or design implications and identify the limits of the evidence.

## 雙語概念表 Bilingual Concept Table（中英對照）

| English | 中文 | 定義與判讀 Definition |
|---|---|---|
| Diffusion coefficient | 擴散係數 | 單位濃度梯度下的通量比例常數，單位 m²/s；受分子大小、溫度與介質黏度影響。 |
| Fick's first law | 斐克第一定律 | 穩態通量正比於負濃度梯度，負號表示由高濃度流向低濃度。 |
| Hydraulic conductivity | 水力傳導係數 Lp | 單位壓力差產生的體積通量，反映膜對水流的通透程度。 |
| Reflection coefficient | 反射係數 σ | 溶質被膜反射的程度，0 為自由通過，1 為完全反射並產生有效滲透壓。 |
| Oncotic pressure | 膠體滲透壓 | 血漿蛋白等大分子產生的滲透壓，是保留血管內液體的重要力量。 |
| Endothelial glycocalyx | 內皮糖萼 | 內皮腔面富含蛋白聚糖的層狀結構，參與屏障、力學感測與一氧化氮訊號。 |
| Péclet number | 佩克萊數 Pe | 對流與擴散相對重要性的無因次比值，遠大於 1 時對流主導。 |
| Poiseuille flow | 泊肅葉流 | 圓管內充分發展層流的拋物線速度分布，流量正比於半徑四次方。 |
| Wall shear stress | 壁面剪應力 | 血流作用於內皮表面的切向力，影響內皮表型與血管重塑。 |
| Krogh cylinder | 克羅格圓柱 | 以單條毛細血管供應周圍圓柱組織的氧傳輸理想化模型。 |

使用方法：遮住中文欄自測英文術語，再遮住定義欄用自己的話解釋；定義中出現數字者，追問該數字在甚麼條件下成立。術語首次出現應中英並列。

How to use this table: cover the Chinese column and test yourself on the English terms, then cover the definition column and explain each term in your own words; where a definition contains a number, ask under what conditions that number holds. Terms should be given in Chinese and English together at first mention.

## 五個核心心智模型 Five Core Mental Models

### 模型 1：梯度驅動模型 Gradient-driven transport

通量由梯度驅動：濃度梯度驅動擴散、壓力梯度驅動對流、滲透壓梯度驅動水流。先寫出驅動力與阻力之比，便能預測方向與數量級。臨床上水腫、透析與藥物分布都可先用此框架定位主導梯度。

Flux is driven by gradients: a concentration gradient drives diffusion, a pressure gradient drives convection, and an osmotic pressure gradient drives water flow. Writing down the ratio of driving force to resistance lets you predict both direction and order of magnitude. Clinically, oedema, dialysis and drug distribution can all first be analysed with this framework to locate the dominant gradient.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 2：膜耦合模型 Coupled membrane transport

毛細血管壁不是獨立篩網，水與溶質互相拖曳。Kedem–Katchalsky 方程以 Lp、σ 與溶質通透係數 P 三個參數耦合兩者，解釋蛋白反射與溶劑拖曳。

The capillary wall is not an independent sieve: water and solutes drag each other along. The Kedem–Katchalsky equations couple the two through three parameters - Lp, σ and the solute permeability coefficient P - and explain protein reflection and solvent drag.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 3：尺度競爭模型 Diffusion–convection competition

擴散時間隨距離平方增長，對流時間隨距離線性增長，因此短距離擴散勝、長距離對流勝。Pe 數把這種競爭量化，是選模型的首要判據。

Diffusion time grows with the square of distance, whereas convection time grows linearly with distance, so diffusion wins over short distances and convection over long ones. The Peclet number quantifies this competition and is the primary criterion for choosing a model.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 4：血管阻力模型 Vascular resistance

Poiseuille 定律指出半徑是阻力的最強槓桿：半徑減半，阻力增至十六倍。這解釋小動脈對血壓的調控、狹窄的血流動力學後果與支架尺寸的重要性。

Poiseuille's law shows that radius is the strongest lever on resistance: halving the radius increases resistance sixteen-fold. This explains arteriolar control of blood pressure, the haemodynamic consequences of stenosis, and the importance of stent sizing.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 5：組織氧合模型 Tissue oxygenation

Krogh 模型把毛細血管間距、耗氧率與氧擴散係數連結起來，預測組織最遠點的氧分壓。腫瘤缺氧、傷口癒合與組織工程支架厚度都受同一限制。

The Krogh model links capillary spacing, oxygen consumption rate and the oxygen diffusion coefficient to predict the oxygen partial pressure at the point in tissue farthest from the capillary. Tumour hypoxia, wound healing and the thickness of tissue-engineering scaffolds are all subject to the same limit.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：只用 Fick 定律，還是必須用 Kedem–Katchalsky 全式？

- **甲方最強論點**：Fick 派最強論點：小分子 σ 接近 0、溶液稀薄時耦合項可忽略，簡單模型參數少、易驗證，過度參數化反而造成不可辨識。
- **乙方最強論點**：耦合派最強論點：白蛋白等大分子 σ 接近 0.9 以上，溶劑拖曳與滲透效應決定通量方向，忽略耦合會連符號都預測錯誤，透析與毛細血管濾過必須用全式。
- **裁決與判準**：裁決：以 σ 與 Pe 判斷；σ<0.1 且 Pe 小可用 Fick，蛋白與高濾過情境用 Kedem–Katchalsky，並報告參數來源。

- **Strongest argument for side A:** The Fick camp's strongest argument: when σ is close to 0 for small molecules and the solution is dilute, the coupling terms can be neglected; a simple model has few parameters and is easy to validate, whereas over-parameterisation causes non-identifiability.
- **Strongest argument for side B:** The coupling camp's strongest argument: for macromolecules such as albumin σ is close to 0.9 or above, and solvent drag and osmotic effects determine the direction of flux; ignoring coupling can predict even the sign wrongly, so dialysis and capillary filtration require the full equations.
- **Adjudication and criterion:** Adjudication: judge by σ and Pe; Fick's law is acceptable when σ<0.1 and Pe is small, while proteins and high-filtration situations require Kedem–Katchalsky, with the sources of the parameters reported.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 2：經典 Starling 模型對靜脈端再吸收的描述是否仍成立？

- **甲方最強論點**：經典派：動脈端濾過、靜脈端再吸收的圖像教學上清晰，在某些組織與條件下淨再吸收確可發生。
- **乙方最強論點**：修訂派：糖萼下間隙的蛋白濃度低，跨內皮滲透梯度在大部分微血管維持濾過，間質液主要靠淋巴回流；Levick 與 Michel 的工作支持修訂觀點。
- **裁決與判準**：裁決：採用修訂 Starling 框架作預設，同時承認組織差異；計算時須說明 π 應取糖萼下而非整體間質值。

- **Strongest argument for side A:** The classical camp: the picture of filtration at the arteriolar end and reabsorption at the venular end is clear for teaching, and net reabsorption can indeed occur in some tissues and conditions.
- **Strongest argument for side B:** The revised camp: protein concentration in the sub-glycocalyx space is low, so the transendothelial osmotic gradient maintains filtration across most microvessels and interstitial fluid returns mainly via the lymphatics; the work of Levick and Michel supports the revised view.
- **Adjudication and criterion:** Adjudication: adopt the revised Starling framework as the default while acknowledging tissue differences; in calculations, state that pi should be the sub-glycocalyx value rather than the bulk interstitial value.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 3：一維解析模型是否足以代表三維組織氧合？

- **甲方最強論點**：解析派：Krogh 圓柱給出閉式解與清晰的參數敏感度，適合設計估算與教學。
- **乙方最強論點**：三維派：真實毛細血管網絡彎曲、血流異質、耗氧率隨氧分壓變化，一維模型會低估缺氧區比例。
- **裁決與判準**：裁決：先用解析模型定數量級與設計邊界，再以三維數值模型檢查異質性；兩者結論不一致時優先信任經實驗驗證者。

- **Strongest argument for side A:** The analytical camp: the Krogh cylinder gives a closed-form solution and clear parameter sensitivity, making it suitable for design estimates and teaching.
- **Strongest argument for side B:** The three-dimensional camp: real capillary networks are tortuous, blood flow is heterogeneous, and oxygen consumption varies with oxygen partial pressure, so a one-dimensional model underestimates the hypoxic fraction.
- **Adjudication and criterion:** Adjudication: first use the analytical model to set the order of magnitude and design boundaries, then use a three-dimensional numerical model to check heterogeneity; when the two disagree, trust the experimentally validated one.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

## 核心方程式 Key Equations（LaTeX）

### 方程式 1

$$J=-D\frac{dC}{dx}$$

斐克第一定律：J 為莫耳通量 mol/(m²·s)，D 為擴散係數 m²/s。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Fick's first law: J is the molar flux in mol/(m²·s) and D is the diffusion coefficient in m²/s. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 2

$$\frac{\partial C}{\partial t}=D\nabla^2 C-R(C)$$

斐克第二定律加反應消耗項 R(C)，描述瞬態濃度場。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Fick's second law plus a reaction consumption term R(C), describing the transient concentration field. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 3

$$J_v=L_pS\left[(P_c-P_i)-\sigma(\pi_c-\pi_i)\right]$$

Starling 方程：靜水壓差與有效膠體滲透壓差之差決定淨濾過。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

The Starling equation: the difference between the hydrostatic pressure difference and the effective colloid osmotic pressure difference determines net filtration. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 4

$$J_s=P S\Delta C+(1-\sigma)J_v\bar{C}$$

Kedem–Katchalsky 溶質通量：擴散項加對流拖曳項。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Kedem–Katchalsky solute flux: a diffusion term plus a convective drag term. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 5

$$Q=\frac{\pi r^4\Delta P}{8\mu L},\quad \tau_w=\frac{\Delta P\,R}{2L}$$

Poiseuille 流量與壁面剪應力，適用於牛頓流體、層流、剛性圓管。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Poiseuille flow rate and wall shear stress, applicable to a Newtonian fluid in laminar flow in a rigid circular tube. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 6

$$P_{O_2}(r)=P_{O_2,c}-\frac{\dot{M}}{4D\alpha}\left(R_t^2-r^2\right)-\frac{\dot{M}R_c^2}{2D\alpha}\ln\frac{R_t}{r}$$

Krogh 模型的一種寫法；原文簡化式省略對數項與邊界條件，考試須註明假設。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

One form of the Krogh model; the simplified form in the original omits the logarithmic term and the boundary conditions, and assumptions must be stated in examinations. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

## 本文件專屬部分：作業使用方式 Applied Section

作業範例格式：題目重述→假設與參數表（附來源）→方程式與代入→結果與單位→數量級檢查→臨床或設計含義→限制。建模報告另附程式碼、圖表軸標籤與敏感度分析。

Example assignment format: restate the question, then assumptions and parameter table (with sources), equation and substitution, result and units, order-of-magnitude check, clinical or design implications, and limitations. Modelling reports should additionally include code, axis labels on figures, and a sensitivity analysis.

```python
import numpy as np

def poiseuille_flow(radius_m, dp_pa, viscosity_pa_s, length_m):
    """Volumetric flow rate (m^3/s) for laminar flow in a rigid tube."""
    return np.pi * radius_m**4 * dp_pa / (8 * viscosity_pa_s * length_m)

def starling_flux(lp, pc, pi, sigma, pic, pii):
    """Net filtration per unit area; positive means filtration."""
    return lp * ((pc - pi) - sigma * (pic - pii))

def krogh_po2(r, rt, p_cap, consumption, diffusivity, solubility):
    """Simplified Krogh profile (teaching form, stated assumptions)."""
    return p_cap - consumption / (4 * diffusivity * solubility) * (rt**2 - r**2)

if __name__ == "__main__":
    q = poiseuille_flow(50e-6, 1000.0, 3.5e-3, 0.01)
    print(f"Q = {q:.3e} m^3/s")
    print("halving radius ratio:", poiseuille_flow(25e-6, 1000, 3.5e-3, 0.01) / q)
    print("Jv =", starling_flux(1e-7, 25, 0, 0.9, 25, 5))
    rs = np.linspace(0, 50e-6, 6)
    print(np.round(krogh_po2(rs, 50e-6, 40, 1e-4, 1.5e-9, 1e-3), 2))
```

程式碼判讀：函數命名對應物理量、參數帶單位後綴、主程式給可核對輸出。先手算一案例再對照程式，不一致時逐行檢查單位換算與指數。

Reading the code: the function names correspond to physical quantities, the parameters carry unit suffixes, and the main program gives output that can be checked. Calculate one case by hand first and then compare it with the program; if they disagree, check the unit conversions and exponents line by line.

## 五個深度探討 Five Deep Dives

### Deep Dive 1：糖萼與修訂 Starling 原則

糖萼是內皮腔面的多糖—蛋白層，決定跨壁蛋白梯度的有效位置。敗血症、缺血再灌注與高血糖可使糖萼脫落，Lp 上升、σ 下降，濾過失控。這解釋為何大量輸液在糖萼受損時更易造成組織水腫，也提示保護糖萼是液體復甦研究的方向。判讀文獻時要區分體外測得的糖萼厚度與活體功能厚度，兩者方法學差異很大。

The glycocalyx is a polysaccharide-protein layer on the luminal surface of the endothelium, and it determines the effective location of the transmural protein gradient. Sepsis, ischaemia-reperfusion and hyperglycaemia can cause the glycocalyx to shed, so that Lp rises, σ falls and filtration runs out of control. This explains why large-volume fluid infusion more readily causes tissue oedema when the glycocalyx is damaged, and it also suggests that protecting the glycocalyx is a direction for fluid resuscitation research. When reading the literature, distinguish the glycocalyx thickness measured in vitro from its functional thickness in vivo, because the methodologies for the two differ greatly.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is to be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 2：Fåhræus–Lindqvist 效應與血液流變學

當血管直徑小於約 300 μm，紅血球向軸心遷移、近壁形成貧細胞層，表觀黏度下降。血液是非牛頓流體，剪切率低時紅血球聚集使黏度上升。用 Poiseuille 公式估算微血管阻力時，必須用表觀黏度而非大血管黏度，否則系統性高估阻力。

When the vessel diameter is smaller than about 300 μm, red blood cells migrate towards the axis and a cell-poor layer forms near the wall, so the apparent viscosity falls. Blood is a non-Newtonian fluid, and at low shear rates red-cell aggregation raises the viscosity. When using the Poiseuille formula to estimate microvascular resistance, the apparent viscosity must be used rather than the large-vessel viscosity, otherwise the resistance is systematically overestimated.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is to be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 3：腫瘤缺氧與放射治療抗性

腫瘤毛細血管間距大、灌注異質，Krogh 半徑被拉長，遠端組織氧分壓低。缺氧細胞對放射治療較不敏感，因為氧參與固定 DNA 損傷。模型預測縮短間距或提高灌注比單純提高吸入氧濃度更有效，但臨床證據須逐腫瘤類型驗證，不可由模型直接外推療效。

Tumour capillary spacing is large and perfusion is heterogeneous, so the Krogh radius is stretched and the oxygen partial pressure in distant tissue is low. Hypoxic cells are less sensitive to radiotherapy because oxygen takes part in fixing DNA damage. The model predicts that shortening the spacing or improving perfusion is more effective than simply raising the inspired oxygen concentration, but the clinical evidence must be verified tumour type by tumour type, and efficacy must not be extrapolated directly from the model.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is to be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 4：透析中的耦合傳輸

尿素 σ 接近 0、通透係數高，擴散即可清除；白蛋白 σ 高、通透係數低而被保留。高通量透析增加對流清除中分子，但同時要注意白蛋白流失與反濾過。Kedem–Katchalsky 框架能定量比較兩類溶質，是設計透析膜孔徑與超濾率的基礎。

Urea has σ close to 0 and a high permeability coefficient, so diffusion alone can clear it; albumin has a high σ and a low permeability coefficient and is therefore retained. High-flux dialysis increases the convective clearance of middle molecules, but attention must also be paid to albumin loss and back-filtration. The Kedem–Katchalsky framework can compare the two classes of solute quantitatively and is the basis for designing dialysis membrane pore size and ultrafiltration rate.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is to be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

### Deep Dive 5：肺水腫的定量建模

急性呼吸窘迫症候群中 Lp 上升、σ 下降，Starling 平衡被打破，濾過超過淋巴引流上限即形成肺水腫。建模練習應做敏感度分析：逐一改變 Lp、Pc、σ，比較哪個參數對濾過率影響最大，並討論降低 Pc 的臨床代價。

In acute respiratory distress syndrome Lp rises and σ falls, the Starling balance is broken, and pulmonary oedema forms once filtration exceeds the upper limit of lymphatic drainage. Modelling exercises should include a sensitivity analysis: vary Lp, Pc and σ one at a time, compare which parameter has the greatest effect on the filtration rate, and discuss the clinical cost of lowering Pc.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is to be measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to a research-level understanding; before choosing a topic, first check whether the literature has already answered it.

## 十個深度理解問題 Ten Probing Questions

1. 為何擴散時間正比於距離平方而非距離本身？這對細胞大小上限有何含義？
   Why is diffusion time proportional to the square of distance rather than to distance itself? What does this imply for the upper limit on cell size?
2. σ=0 與 σ=1 分別代表甚麼物理圖像？為何葡萄糖與白蛋白的 σ 差異如此大？
   What physical pictures do σ=0 and σ=1 respectively represent? Why do glucose and albumin differ so greatly in σ?
3. 修訂 Starling 原則下，間質液主要靠甚麼途徑回流？證據是甚麼？
   Under the revised Starling principle, by what route does interstitial fluid mainly return? What is the evidence?
4. 半徑減半使 Poiseuille 流量降至十六分之一，為何生理上小動脈收縮卻不會使組織血流歸零？
   Halving the radius reduces Poiseuille flow to one sixteenth, so why does physiological arteriolar constriction not reduce tissue blood flow to zero?
5. Pe 數如何決定藥物在腫瘤間質中的分布？提高間質壓力有何後果？
   How does the Pe number determine the distribution of a drug in the tumour interstitium? What are the consequences of raising interstitial pressure?
6. Krogh 模型中哪些參數在腫瘤與靜息肌肉之間差異最大？方向如何？
   In the Krogh model, which parameters differ most between tumour and resting muscle? In which direction?
7. 血液表觀黏度隨血管直徑下降，對微循環阻力估算有何影響？
   The apparent viscosity of blood falls as vessel diameter falls; what effect does this have on estimates of microcirculatory resistance?
8. 透析膜如何同時清除尿素又保留白蛋白？用 σ 與 P 定量說明。
   How does a dialysis membrane clear urea while retaining albumin at the same time? Explain quantitatively using σ and P.
9. 糖萼脫落如何同時改變 Lp 與 σ？對液體復甦策略有何啟示？
   How does glycocalyx shedding change Lp and σ at the same time? What does this imply for fluid resuscitation strategy?
10. 一維 Krogh 模型在哪些條件下會嚴重誤判缺氧比例？如何驗證？
    Under what conditions will a one-dimensional Krogh model seriously misjudge the hypoxic fraction? How can this be verified?

作答紀律：先結論、再機制、最後證據或數量級；數字給範圍與條件，臨床宣稱區分體外、動物與人體證據。

Answering discipline: conclusion first, then mechanism, and finally evidence or order of magnitude; give numbers as ranges with their conditions, and for clinical claims distinguish in vitro, animal and human evidence.

## 十題編號詳解 Ten Numbered Solutions

### 詳解 1：擴散時間尺度

由 ⟨x²⟩=2Dt 得 τ∼L²/(2D)。距離增十倍，時間增百倍，故細胞尺度（10 μm）擴散只需毫秒至秒，毫米尺度卻需數分鐘，器官必須靠循環對流。這也是組織工程構建物厚度受限的根本原因。

From ⟨x²⟩=2Dt we obtain τ∼L²/(2D). A tenfold increase in distance gives a hundredfold increase in time, so diffusion at the cellular scale (10 μm) takes only milliseconds to seconds, whereas at the millimetre scale it takes several minutes, and organs must rely on circulatory convection. This is also the fundamental reason why the thickness of tissue-engineering constructs is limited.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 2：反射係數

σ=0 表示溶質與水同等通過、不產生有效滲透壓；σ=1 表示完全反射。葡萄糖分子小、通路多，σ 接近 0；白蛋白大、被糖萼與接合限制，σ 約 0.9 以上。

σ=0 means the solute passes as freely as water and generates no effective osmotic pressure; σ=1 means complete reflection. Glucose is a small molecule with many pathways, so σ is close to 0; albumin is large and is restricted by the glycocalyx and junctions, so σ is about 0.9 or above.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 3：修訂 Starling

多數微血管維持低速率濾過，間質液靠淋巴系統回流。證據包括糖萼下蛋白濃度低、靜脈端再吸收難以持續測得、淋巴流量與濾過量匹配。

Most microvessels maintain filtration at a low rate, and interstitial fluid returns via the lymphatic system. The evidence includes the low protein concentration beneath the glycocalyx, the difficulty of measuring sustained reabsorption at the venular end, and the matching of lymph flow to the amount filtered.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 4：半徑四次方

單條血管流量大跌，但網絡有並聯血管、側支循環與自體調節，且壓力梯度會代償上升；小動脈收縮的生理目的是重新分配血流與調節血壓，而非關閉單一通路。

Flow in a single vessel falls sharply, but the network has parallel vessels, collateral circulation and autoregulation, and the pressure gradient rises in compensation; the physiological purpose of arteriolar constriction is to redistribute blood flow and regulate blood pressure, not to close off a single pathway.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 5：Pe 與腫瘤分布

Pe 大表示對流主導；腫瘤間質壓力高、跨壁壓力梯度小，對流輸送弱，大分子藥物主要靠慢擴散，分布不均。降低間質壓力或用小分子可改善穿透。

A large Pe means convection dominates; tumour interstitial pressure is high and the transmural pressure gradient is small, so convective transport is weak and macromolecular drugs rely mainly on slow diffusion and are unevenly distributed. Lowering interstitial pressure or using small molecules can improve penetration.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 6：Krogh 參數

腫瘤毛細血管間距增大、毛細血管氧分壓因灌注不良而降低、耗氧異質、間質擴散受壓迫基質限制；結果最遠點氧分壓大幅下降、缺氧分率上升。

In tumours the capillary spacing increases, capillary oxygen partial pressure falls because of poor perfusion, oxygen consumption is heterogeneous, and interstitial diffusion is limited by the compressed matrix; as a result the oxygen partial pressure at the farthest point falls greatly and the hypoxic fraction rises.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 7：表觀黏度

Fåhræus–Lindqvist 效應使微血管表觀黏度低於大血管值，用全血黏度估算會高估微血管阻力、低估流量；應按直徑與血細胞比容選表觀黏度。

The Fåhræus–Lindqvist effect makes the apparent viscosity in microvessels lower than the large-vessel value, so estimating with whole-blood viscosity overestimates microvascular resistance and underestimates flow; the apparent viscosity should be chosen according to diameter and haematocrit.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 8：透析選擇性

尿素 P 高、σ≈0，擴散通量大；白蛋白 P 低約四個數量級、σ≈0.9，對流拖曳也被 (1−σ) 壓低，故被保留。高通量膜提高對流清除中分子，須監測白蛋白流失。

Urea has a high P and σ≈0, so its diffusive flux is large; albumin has a P lower by about four orders of magnitude and σ≈0.9, and its convective drag is also suppressed by (1−σ), so it is retained. High-flux membranes increase the convective clearance of middle molecules, and albumin loss must be monitored.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 9：糖萼脫落

屏障完整性下降使 Lp 上升、有效 σ 下降，同一靜水壓下濾過劇增；液體復甦應避免過量與快速輸注造成糖萼進一步損傷，並以灌注終點而非固定量為目標。

Loss of barrier integrity raises Lp and lowers the effective σ, so filtration increases sharply at the same hydrostatic pressure; fluid resuscitation should avoid excessive volume and rapid infusion causing further glycocalyx damage, and should target perfusion endpoints rather than a fixed volume.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

### 詳解 10：模型失效

血管網絡異質、血流時變、耗氧率隨氧分壓下降而減少時，一維穩態模型誤判；應以氧電極或磷光淬滅成像測量分布，與模型預測的缺氧分率對比驗證。

When the vascular network is heterogeneous, blood flow varies with time, and the oxygen consumption rate falls as oxygen partial pressure falls, a one-dimensional steady-state model misjudges the situation; the distribution should be measured with oxygen electrodes or phosphorescence-quenching imaging and compared with the hypoxic fraction predicted by the model for validation.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if an answer has a conclusion but no mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key to how marking distinguishes grades.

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
  root((Week 16 Deliverables))
    概念 Concepts
      擴散係數
      斐克第一定律
    應用 Applications
      臨床 Clinical
      設計 Design
```

## 原文結構保留 Original Structure Retained

以下為原文標題結構，確保重寫未遺漏範圍；原文明顯錯誤已在上文修正並註明，以修正表述為準。

The following is the heading structure of the original text, ensuring that the rewrite has not omitted any of its scope; obvious errors in the original have been corrected and flagged above, and the corrected statements take precedence.

- # Week 16 Deliverables — Biotransport (Diffusion and Fluid Mechanics)
- ## Assignment 1: Biotransport Problem Set (60 points)
- ### Section A: Fick's Laws of Diffusion (20 points)
- ### Section B: Starling Forces and Microcirculation (20 points)
- ### Section C: Fluid Mechanics and Oxygen Transport (20 points)
- ## Assignment 2: Microcirculation Modeling Report (40 points)
- ### Overview
- ### Option A: Pulmonary Edema Modeling
- ### Option B: Tumor Oxygenation and Hypoxia
- ### Option C: Kedem-Katchalsky Analysis of Dialysis
- ### Report Format
- ### Grading Rubric
- ## Submission Instructions

## 附錄：原文全文 Appendix — Original Text

（保留原文題目、作業結構或閱讀清單供對照；與上文修正衝突時以上文為準。）

(The original questions, assignment structure or reading list are retained for comparison; where they conflict with the corrections above, the text above takes precedence.)

# Week 16 Deliverables — Biotransport (Diffusion and Fluid Mechanics)

> **Course**: BMED4603 — Transport Processes in Biological Systems  
> **Due**: End of Week 16 | **Format**: PDF or Jupyter Notebook  
> **Total points**: 100 (problem set: 60 pts, modeling report: 40 pts)

---

## Assignment 1: Biotransport Problem Set (60 points)

### Section A: Fick's Laws of Diffusion (20 points)

**Q1** (5 pts) — Diffusion distance calculation  
Oxygen (D = 2×10⁻⁵ cm²/s in tissue) diffuses from a capillary into surrounding muscle tissue.

(a) Calculate the characteristic diffusion time τ = L²/D for L = 50 μm, 100 μm, 200 μm.  
(b) If the tissue surface concentration is maintained at C_s = 10⁻⁷ mol/cm³ and the deep tissue concentration is 0, calculate the steady-state flux J (mol/m²·s) for a 100 μm tissue slab.  
(c) How long does it take for the concentration at x = 50 μm to reach 50% of its steady-state value? Use the error function solution for a semi-infinite medium.

**Q2** (5 pts) — Molecular size and diffusivity  
Use the Stokes-Einstein relation D = k_B T / (6πμr) to answer:

(a) Calculate the diffusivity of glucose (r ≈ 0.37 nm) in water at 37°C (μ = 0.7 cP).  
(b) Compare to the diffusivity of hemoglobin (r ≈ 3.1 nm, 64 kDa). How much slower is hemoglobin diffusion?  
(c) Estimate the time for glucose to diffuse across a cell membrane thickness of 8 nm (D in lipid = 10⁻⁸ cm²/s).  

**Q3** (5 pts) — Transient diffusion  
A drug patch releases drug into the skin (D = 5×10⁻⁸ cm²/s). The drug concentration at the patch-tissue interface is maintained at C₀ = 10⁻⁴ mol/cm³. Initially, the tissue concentration is 0. After 1 hour, what is the concentration at depths of x = 0.1 mm and x = 0.5 mm?

**Q4** (5 pts) — Concentration profile derivation  
Derive the steady-state concentration profile C(x) for a tissue slab (0 ≤ x ≤ L) with surface concentrations C(0) = C₁ and C(L) = C₂, using Fick's first law. Show all steps.

---

### Section B: Starling Forces and Microcirculation (20 points)

**Q5** (5 pts) — Net filtration calculation  
For a systemic capillary with:
- P_c (arteriolar) = 35 mmHg, P_c (venular) = 15 mmHg  
- P_i = -2 mmHg (interstitial)  
- π_c = 25 mmHg (plasma oncotic pressure)  
- π_i = 2 mmHg (interstitial)  
- L_p = 0.01 mL/min/mmHg/cm², σ = 0.95 (for albumin)  

(a) Calculate net effective pressure ΔP_eff at both ends.  
(b) If the capillary surface area is 500 cm² per 100g of tissue, calculate the filtration rate at the arteriolar end.  
(c) State whether net filtration or reabsorption occurs at the venular end.

**Q6** (5 pts) — Edema pathophysiology  
Left-sided heart failure increases mean capillary pressure from 25 mmHg to 45 mmHg.

(a) Calculate the new net filtration rate (per 100g tissue).  
(b) If lymphatic return can compensate for only 2 mL/min/100g of filtration, how much fluid accumulates per hour?  
(c) Name two other conditions that can cause edema through different mechanisms.

**Q7** (5 pts) — Reflection coefficient significance  
The reflection coefficient σ for glucose is approximately 0, while for albumin σ ≈ 0.95. Explain this difference in physical terms. What does σ = 0.95 mean about albumin transport across the capillary wall?

**Q8** (5 pts) — Glycocalyx and revised Starling hypothesis  
Explain the role of the endothelial glycocalyx layer (EGL, ~0.5 μm thick) in the revised Starling hypothesis. Why does the EGL make the simple Starling equation incomplete for quantitative predictions?

---

### Section C: Fluid Mechanics and Oxygen Transport (20 points)

**Q9** (5 pts) — Poiseuille's law  
Blood flows through an arteriole of radius R = 100 μm, length L = 5 mm, at a pressure gradient ΔP = 20 mmHg.

(a) Calculate the volumetric flow rate Q (μL/s). Blood viscosity μ = 3 cP.  
(b) Calculate the average velocity u_avg and maximum velocity u_max.  
(c) What is the wall shear stress τ_w?  
(d) If the arteriole vasoconstricts to R = 70 μm, by what factor does Q change?

**Q10** (5 pts) — Krogh cylinder oxygenation  
A capillary (R_c = 3 μm) supplies a cylindrical tissue volume (R_t = 25 μm radius) in resting skeletal muscle.

(a) Using the Krogh model P(r) = P_cap - Ṁr²/(4Dα), calculate P_O₂ at r = 15 μm. Given: P_cap = 40 mmHg, Ṁ = 3.5 mL O₂/100g/min, D = 1.5×10⁻⁵ cm²/s, α = 3×10⁻² mL O₂/100g/mmHg.  
(b) Is this tissue region hypoxic (P_O₂ < 10 mmHg)?  
(c) Calculate the critical capillary P_O₂ above which the entire tissue cylinder remains above the hypoxic threshold.

**Q11** (5 pts) — Convective vs. diffusive transport  
The Peclet number Pe = J_v(1-σ)/P characterizes the relative importance of convective vs. diffusive solute transport.

(a) For albumin (σ = 0.95, P = 10⁻⁷ cm/s) at a filtration rate J_v = 10⁻⁵ cm/s, calculate Pe.  
(b) For glucose (σ ≈ 0, P = 10⁻³ cm/s) at the same J_v, calculate Pe.  
(c) Interpret both results in terms of dominant transport mechanism for each solute.

**Q12** (5 pts) — Reynolds number and flow regime  
Calculate the Reynolds number for:
(a) Blood flow in the aorta (D = 2.5 cm, u_avg = 30 cm/s, ρ = 1.06 g/cm³, μ = 3 cP)  
(b) Blood flow in a venule (D = 100 μm, u_avg = 2 mm/s)  

State the flow regime for each and explain the physiological significance.

---

## Assignment 2: Microcirculation Modeling Report (40 points)

### Overview
Write a 2-3 page technical report (including figures) on a topic chosen from below.

### Option A: Pulmonary Edema Modeling
Model the development of pulmonary edema in acute respiratory distress syndrome (ARDS). Using the Starling equation:

1. Collect literature values for normal and ARDS pulmonary capillary parameters (L_p, P_c, σ, π_c)
2. Calculate the filtration rate under normal and ARDS conditions
3. Plot the change in filtration rate vs. time (assume lymphatic compensation of 20 mL/h)
4. Discuss the clinical implications

### Option B: Tumor Oxygenation and Hypoxia
Using the Krogh cylinder model:

1. Model oxygen tension in a solid tumor with intercapillary distance of 150 μm
2. Compare with normal muscle (intercapillary distance = 50 μm)
3. Plot P_O₂ profiles from capillary to tissue midpoint for both cases
4. Discuss implications for radiation therapy resistance

### Option C: Kedem-Katchalsky Analysis of Dialysis
Analyze the removal of urea vs. albumin in hemodialysis using the Kedem-Katchalsky framework:

1. Given: Urea σ ≈ 0, P_urea = 10⁻³ cm/s; Albumin σ ≈ 0.9, P_alb = 10⁻⁷ cm/s
2. For a filtration rate of J_v = 10⁻⁴ cm/s, calculate solute flux for both
3. Discuss why hemodialysis effectively removes urea but not albumin
4. Explain the role of convective transport in high-flux dialysis

### Report Format
- Title, author, affiliation
- Abstract (100 words)
- Introduction (1 paragraph)
- Methods (Starling/Krogh calculations)
- Results (figures + 1 paragraph)
- Discussion (1-2 paragraphs)
- References (3+ primary literature)

### Grading Rubric

| Criterion | Excellent (A) | Good (B) | Satisfactory (C) | Incomplete (D/F) |
|-----------|--------------|---------|-----------------|-----------------|
| Quantitative analysis (20 pts) | All calculations correct, complete | Minor errors | Partial attempt | Missing |
| Figures (10 pts) | Clear, labeled, informative | Readable | Basic | Missing |
| Discussion (10 pts) | Insightful, connected to BME | Descriptive | Brief | Missing |

---

## Submission Instructions

1. **Problem Set**: Submit as PDF or handwritten scan. Show all working for partial credit.
2. **Modeling Report**: Submit as PDF. Include Python code in appendix or supplementary file.
3. **Code outputs**: Attach generated figures as PNG/PDF files.

**Late policy**: 10% penalty per day late. Max 3 days late.

## 參考文獻 References

1. Starling, E. H. (1896). On the absorption of fluids from the connective tissue spaces. Journal of Physiology, 19, 312–326.
2. Krogh, A. (1922). The number and distribution of capillaries in muscles with calculations of the oxygen pressure head necessary for supplying the tissue. Journal of Physiology, 52, 409–415.
3. Kedem, O., & Katchalsky, A. (1958). Thermodynamic analysis of the permeability of biological membranes to non-electrolytes. Biochimica et Biophysica Acta, 27, 229–246.
4. Michel, C. C., & Curry, F. E. (1999). Microvascular permeability. Physiological Reviews, 79(3), 703–761.
5. Truskey, G. A., Yuan, F., & Katz, D. F. (2009). Transport Phenomena in Biological Systems (2nd ed.). Prentice Hall.
6. Levick, J. R., & Michel, C. C. (2010). Microvascular fluid exchange and the revised Starling principle. Cardiovascular Research, 87(2), 198–210.

引用紀律：正文提及學者同時給年份，文末列完整出處；不引用未讀文獻，不把教科書轉引當原典；參數註明來源與量測條件。

Citation discipline: when a scholar is mentioned in the main text, give the year as well, and list the full source at the end; do not cite literature you have not read, and do not treat a textbook's secondary citation as the original source; state the source and measurement conditions of parameters.

