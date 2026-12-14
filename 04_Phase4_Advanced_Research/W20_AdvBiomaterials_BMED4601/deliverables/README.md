# Week 20 Deliverables — Advanced Biomaterials 先進生物材料作業

> **課程 Course**：BMED4601 Advanced Biomaterials 先進生物材料  
> **編號 Item**：36　|　**類型 Type**：deliverables  
> **說明**：重寫教材，保留原文正確事實與結構，修正明顯錯誤並註明；引用為真實文獻。

**Note:** Rewritten teaching material that retains the correct facts and structure of the original, corrects obvious errors and flags them as such; the citations are to real literature.

## 導讀 Introduction

先進生物材料的核心問題是界面：材料一進入體內，先遇到的是蛋白吸附與免疫細胞，而不是設計圖上的目標細胞。智能響應、納米藥物載體、免疫調節、生物打印與表面功能化，都是在不同尺度上管理這個界面。本週要求學生把每個宣稱還原為可量測的量：粒徑與半衰期、配體間距、模量、降解速率與細胞表型，並區分體外、動物與人體證據。

The core problem of advanced biomaterials is the interface: once a material enters the body, the first things it meets are adsorbed proteins and immune cells, not the target cells on the design drawing. Smart responsiveness, nanoparticle drug carriers, immunomodulation, bioprinting and surface functionalisation are all ways of managing this interface at different scales. This week requires students to reduce every claim to measurable quantities - particle size and half-life, ligand spacing, modulus, degradation rate and cell phenotype - and to distinguish in vitro, animal and human evidence.

### 作業使用方式

保留原文作業結構與評分比例，補上解題策略、範例格式與自檢清單。提交前核對：假設是否寫明、單位是否一致、圖表是否標註、結論是否回應臨床或設計含義。範例只示範格式與推理深度。

The original assignment structure and mark allocation are retained, with problem-solving strategies, an example format and a self-check list added. Before submitting, check that the assumptions are stated, the units are consistent, the figures and tables are labelled, and the conclusion addresses the clinical or design implications. The examples demonstrate only format and depth of reasoning.

學習成果：完成後應能（1）中英雙語定義核心概念；（2）說明五個心智模型的適用條件；（3）用方程式做數量級估算並檢查單位；（4）就三個分歧提出各方最強論點並裁決；（5）把結論轉譯為臨床或設計含義並指出證據限制。

Learning outcomes: on completion you should be able to (1) define the core concepts bilingually in Chinese and English; (2) state the conditions under which the five mental models apply; (3) make order-of-magnitude estimates with the equations and check the units; (4) present the strongest argument on each side of the three disagreements and adjudicate between them; and (5) translate conclusions into clinical or design implications and identify the limits of the evidence.

## 雙語概念表 Bilingual Concept Table（中英對照）

| English | 中文 | 定義與判讀 Definition |
|---|---|---|
| LCST | 低臨界溶解溫度 | PNIPAAm 等聚合物在約 32 °C 附近由親水轉疏水的相變溫度。 |
| EPR effect | 高通透長滯留效應 | 腫瘤血管通透性高、淋巴引流差使納米粒子傾向積聚的現象，人體異質性大。 |
| PEGylation | 聚乙二醇化 | 以 PEG 鏈形成水化空間位阻層，減少蛋白吸附與網狀內皮清除。 |
| Protein corona | 蛋白冠 | 納米粒子入血後吸附的蛋白層，決定其生物身份與清除路徑。 |
| PLGA degradation | PLGA 降解 | 酯鍵水解與自催化導致的本體侵蝕，速率依 LA:GA 比例與分子量而變。 |
| RGD motif | RGD 序列 | 整合素結合三肽，間距與呈現方式影響黏著斑形成。 |
| Macrophage polarization | 巨噬細胞極化 | M1 促炎與 M2 促修復表型的連續譜，受剛度與化學訊號調節。 |
| Bioink | 生物墨水 | 可打印且支持細胞存活的水凝膠體系，須平衡剪切變稀與成形性。 |
| Surface functionalization | 表面功能化 | 以化學或生物方法改變表面成分以控制蛋白與細胞反應。 |
| Stress shielding | 應力遮蔽 | 植入物模量遠高於骨使骨負荷下降、進而吸收的現象。 |

使用方法：遮住中文欄自測英文術語，再遮住定義欄用自己的話解釋；定義中出現數字者，追問該數字在甚麼條件下成立。術語首次出現應中英並列。

How to use this table: cover the Chinese column and test yourself on the English terms, then cover the definition column and explain each term in your own words; where a definition contains a number, ask under what conditions that number holds. Terms should be given in Chinese and English together at first mention.

## 五個核心心智模型 Five Core Mental Models

### 模型 1：刺激響應模型 Responsive polymer

溫度、pH 或光觸發鏈構象與親疏水轉變，把環境訊號變成釋放或黏附開關；關鍵是轉變溫度與生理窗口的匹配及可逆性。

Temperature, pH or light triggers changes in chain conformation and hydrophilic-hydrophobic balance, turning an environmental signal into a release or adhesion switch; the key is matching the transition temperature to the physiological window, and reversibility.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 2：納米載體模型 Nanocarrier

粒徑、表面化學與蛋白冠共同決定循環半衰期與組織分布；EPR 只是其中一個、且人體異質性很大的因素。

Particle size, surface chemistry and the protein corona jointly determine circulation half-life and tissue distribution; the EPR effect is only one factor, and one with great heterogeneity in humans.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 3：免疫界面模型 Immune interface

材料剛度、形貌與降解產物塑造巨噬細胞表型；設計目標是引導修復而非假設材料免疫惰性。

Material stiffness, topography and degradation products shape macrophage phenotype; the design goal is to guide repair rather than assume the material is immunologically inert.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 4：打印成形模型 Bioprinting

生物墨水須剪切變稀以擠出、擠出後快速恢復以保形，同時剪切應力不殺死細胞；三者構成打印窗口。

Bioink must shear-thin to be extruded, recover rapidly after extrusion to hold its shape, and at the same time the shear stress must not kill the cells; the three together define the printing window.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 5：表面呈現模型 Surface presentation

細胞看到的是吸附蛋白層與配體間距，不是材料本體；表面改性因此能以極薄層改變生物反應。

What cells see is the adsorbed protein layer and ligand spacing, not the bulk material; surface modification can therefore change the biological response with an extremely thin layer.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：EPR 效應在人體腫瘤是否可靠？

- **甲方最強論點**：支持派：動物模型與部分人體成像顯示納米粒子確可在腫瘤積聚，脂質體藥物已臨床使用。
- **乙方最強論點**：懷疑派：人體腫瘤血管異質、間質壓力高，積聚量中位數低且個體差異大，動物 EPR 外推經常失敗。
- **裁決與判準**：裁決：把 EPR 當需逐病人驗證的變量，以影像或活檢分層，而非設計假設；報告積聚量分佈而非平均值。

- **Strongest argument for side A:** The supporters: animal models and some human imaging show that nanoparticles can indeed accumulate in tumours, and liposomal drugs are already in clinical use.
- **Strongest argument for side B:** The sceptics: human tumour vasculature is heterogeneous and interstitial pressure high, accumulated amounts have a low median and large individual variation, and extrapolation of animal EPR often fails.
- **Adjudication and criterion:** Adjudication: treat EPR as a variable to be verified patient by patient, stratified by imaging or biopsy, rather than a design assumption; report the distribution of accumulation, not the mean.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 2：可降解還是永久植入物？

- **甲方最強論點**：可降解派：避免長期異物、二次手術與應力遮蔽，適合組織再生。
- **乙方最強論點**：永久派：力學可靠、行為可預測，降解產物與速率失配反而造成失敗。
- **裁決與判準**：裁決：依負荷與癒合時間選；降解速率必須與組織承載能力增長曲線匹配並以數據證明。

- **Strongest argument for side A:** The degradable camp: it avoids long-term foreign body, second surgery and stress shielding, suiting tissue regeneration.
- **Strongest argument for side B:** The permanent camp: mechanics are reliable and behaviour predictable, whereas degradation products and rate mismatch instead cause failure.
- **Adjudication and criterion:** Adjudication: choose according to load and healing time; the degradation rate must match the growth curve of tissue load-bearing capacity, demonstrated with data.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 3：RGD 臨界間距是否普遍為 70 nm？

- **甲方最強論點**：幾何派：整合素頭部尺寸與黏著斑組裝要求配體間距低於約 70 nm。
- **乙方最強論點**：情境派：配體親和力、基質剛度、細胞類型與配體流動性都改變閾值，原文同時出現小於 20 nm 與 70 nm 兩種說法，須註明來源條件。
- **裁決與判準**：裁決：報告間距時必須同時報告細胞、配體、剛度與量測方法；單一數字不可跨系統引用。

- **Strongest argument for side A:** The geometric camp: integrin head size and focal-adhesion assembly require ligand spacing below about 70 nm.
- **Strongest argument for side B:** The context camp: ligand affinity, matrix stiffness, cell type and ligand mobility all change the threshold; the original gives both below 20 nm and 70 nm, so source conditions must be stated.
- **Adjudication and criterion:** Adjudication: when reporting spacing, also report cell, ligand, stiffness and measurement method; a single number cannot be cited across systems.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

## 核心方程式 Key Equations（LaTeX）

### 方程式 1

$$\frac{M_t}{M_\infty}=k_H\sqrt{t}$$

Higuchi 釋放：擴散主導、偽穩態假設。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Higuchi release: diffusion-dominated, with a pseudo-steady-state assumption. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 2

$$\frac{M_t}{M_\infty}=kt^n$$

Korsmeyer–Peppas：n 指示擴散與鬆弛相對貢獻。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Korsmeyer–Peppas: n indicates the relative contributions of diffusion and relaxation. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 3

$$M_w(t)=M_{w0}e^{-k_{\mathrm{deg}}t}$$

PLGA 分子量指數衰減的簡化模型，實際含自催化加速。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

A simplified model of exponential decay of PLGA molecular weight; in reality it includes autocatalytic acceleration. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 4

$$h\sim N^{3/5}a\ \text{(mushroom)},\quad h\sim N a\,(a/D)^{2/3}\ \text{(brush)}$$

PEG 層厚度標度：蘑菇與刷狀兩種構象區間。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Scaling of PEG layer thickness: the mushroom and brush conformation regimes. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 5

$$d\approx\sqrt{\frac{1}{\Gamma}}$$

配體平均間距與表面密度 Γ 的數量級關係。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Order-of-magnitude relation between mean ligand spacing and surface density Gamma. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 6

$$\text{load share}\propto \frac{E_iA_i}{E_iA_i+E_bA_b}$$

應力遮蔽的並聯剛度數量級模型。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

A parallel-stiffness order-of-magnitude model of stress shielding. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

## 本文件專屬部分：作業使用方式 Applied Section

作業範例格式：題目重述→假設與參數表（附來源）→方程式與代入→結果與單位→數量級檢查→臨床或設計含義→限制。建模報告另附程式碼、圖表軸標籤與敏感度分析。

Example assignment format: restate the question, then assumptions and parameter table (with sources), equation and substitution, result and units, order-of-magnitude check, clinical or design implications, and limitations. Modelling reports should additionally include code, axis labels on figures, and a sensitivity analysis.

```python
import numpy as np

def higuchi_release(t, k_h):
    return np.minimum(k_h * np.sqrt(np.asarray(t, dtype=float)), 1.0)

def korsmeyer_peppas(t, k, n):
    return np.minimum(k * np.asarray(t, dtype=float) ** n, 1.0)

def plga_mw(t_days, mw0, k_deg):
    """Simplified exponential molecular-weight decay."""
    return mw0 * np.exp(-k_deg * np.asarray(t_days, dtype=float))

def rgd_spacing_nm(surface_density_per_nm2):
    """Mean spacing estimate from surface density."""
    return 1.0 / np.sqrt(surface_density_per_nm2)

def peg_corona_nm(mw_da):
    """Order-of-magnitude teaching estimate, not a design rule."""
    return 0.5 * np.sqrt(mw_da) / 10.0

if __name__ == "__main__":
    print("Higuchi:", np.round(higuchi_release([1, 4, 9, 16], 0.2), 3))
    print("KP:", np.round(korsmeyer_peppas([1, 4, 9], 0.2, 0.45), 3))
    print("PLGA Mw:", np.round(plga_mw([0, 14, 28], 50000, 0.03), 0))
    print("RGD spacing nm:", rgd_spacing_nm(0.0025))
    print("PEG corona nm (estimate):", peg_corona_nm(5000))
```

程式碼判讀：函數命名對應物理量、參數帶單位後綴、主程式給可核對輸出。先手算一案例再對照程式，不一致時逐行檢查單位換算與指數。

Reading the code: function names correspond to physical quantities, parameters carry unit suffixes, and the main program gives checkable output. First calculate one case by hand and then compare it with the program; if they disagree, check the unit conversions and exponents line by line.

## 五個深度探討 Five Deep Dives

### Deep Dive 1：蛋白冠決定生物身份

納米粒子入血數秒內吸附蛋白，細胞識別的是蛋白冠而非合成表面。PEG 減少但不消除吸附，抗 PEG 抗體可加速重複給藥清除。設計與報告須包括血清條件下的粒徑與吸附量，純水數據不足。

Within seconds of entering the blood, a nanoparticle adsorbs proteins, and what cells recognise is the protein corona rather than the synthetic surface. PEG reduces but does not eliminate adsorption, and anti-PEG antibodies can accelerate clearance on repeated dosing. Design and reporting must include particle size and adsorbed amount under serum conditions; data in pure water are insufficient.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: turn the discussion into a testable question - what is measured, what is the control group, and what result would overturn the current understanding? Being able to pose such a question marks progress to research-level understanding; before choosing a topic, check whether the literature has already answered it.

### Deep Dive 2：PLGA 自催化與中空殼

本體侵蝕中酸性降解產物在內部積聚、加速內部水解，形成外殼尚存、內部已空的結構，釋放曲線出現後期突釋。粒徑越大自催化越明顯，這是尺寸效應而非材料常數。

In bulk erosion, acidic degradation products accumulate inside and accelerate internal hydrolysis, forming a structure whose outer shell remains while the interior is already hollow, so the release curve shows a late burst. The larger the particle, the more pronounced the autocatalysis; this is a size effect, not a material constant.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: convert the discussion into a question that can be tested - what would be measured, what serves as the control, and what outcome would overturn the present view? Posing that kind of question signals research-level understanding; check first whether existing literature already answers it before selecting the topic.

### Deep Dive 3：巨噬細胞表型的連續譜

M1/M2 是簡化標籤，實際表型連續且可逆；剛度小於約 1 kPa 偏 M2 的說法依體系而異，原文表述過於絕對。應以多標誌物與功能終點（細胞因子、組織修復）共同判定。

M1/M2 are simplified labels; the actual phenotype is a continuum and reversible. The claim that stiffness below about 1 kPa favours M2 varies with the system, and the original statement is too absolute. Judgement should use multiple markers together with functional endpoints (cytokines, tissue repair).

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: recast the discussion as a testable question - what is the measurement, what is the control group, and what finding would falsify the current understanding? The ability to ask this shows progress towards research-style understanding; verify whether the literature has answered it before committing to the topic.

### Deep Dive 4：生物墨水的打印窗口

黏度、屈服應力、恢復時間與細胞存活率構成多目標權衡；提高濃度改善成形卻提高擠出剪切。報告打印參數時須同時給噴嘴直徑、壓力、速度與存活率量測時間點。

Viscosity, yield stress, recovery time and cell viability form a multi-objective trade-off; raising the concentration improves shape fidelity but increases extrusion shear. When reporting printing parameters, also give the nozzle diameter, pressure, speed and the time point at which viability was measured.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: make the discussion testable by specifying what to measure, what the control is, and what result would overturn the current interpretation. Formulating such a question indicates research-level understanding; before choosing it, search whether published work already provides the answer.

### Deep Dive 5：藥物洗脫支架的塗層權衡

塗層須控制抗增殖藥釋放、支持內皮化且不引發晚期血栓；可降解塗層、無聚合物與智能塗層各有證據。比較時終點應包括再狹窄、血栓與內皮覆蓋，而非只看釋放曲線。

The coating must control release of the antiproliferative drug, support endothelialisation and not provoke late thrombosis; degradable coatings, polymer-free designs and smart coatings each have evidence. Endpoints for comparison should include restenosis, thrombosis and endothelial coverage, not only the release curve.

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

Further thought: translate the discussion into an examinable question - the quantity measured, the control group, and the result that would overturn current understanding. Being able to frame it this way is a step to research understanding; check the literature for an existing answer before adopting the topic.

## 十個深度理解問題 Ten Probing Questions

1. PNIPAAm 的 LCST 約 32 °C，為何適合又為何不直接適合人體應用？

   The LCST of PNIPAAm is about 32 °C; why is that suitable, and why is it not directly suitable, for applications in the human body?
2. EPR 效應的粒徑窗口為何常引 50–200 nm？人體證據限制是甚麼？

   Why is the particle-size window for the EPR effect often quoted as 50-200 nm? What are the limitations of the human evidence?
3. PEG 分子量與接枝密度如何決定蘑菇—刷狀轉變？

   How do PEG molecular weight and grafting density determine the mushroom-to-brush transition?
4. PLGA 50:50 為何比 PLA 降解快？

   Why does PLGA 50:50 degrade faster than PLA?
5. RGD 間距閾值的幾何與力學解釋各是甚麼？

   What are the geometric and mechanical explanations, respectively, for the RGD spacing threshold?
6. 軟水凝膠偏 M2 的機制與證據限制是甚麼？

   What are the mechanism and the limits of the evidence for soft hydrogels favouring M2?
7. Higuchi 模型在高載藥量下為何失效？

   Why does the Higuchi model fail at high drug loading?
8. 生物墨水剪切變稀與細胞存活如何權衡？

   How is the trade-off between bioink shear-thinning and cell viability managed?
9. 應力遮蔽如何量化？降低模量有何代價？

   How is stress shielding quantified? What is the cost of lowering the modulus?
10. 表面改性品質控制應量測甚麼？XPS 與接觸角各告訴甚麼？

   What should be measured for quality control of surface modification? What do XPS and contact angle each tell you?

作答紀律：先結論、再機制、最後證據或數量級；數字給範圍與條件，臨床宣稱區分體外、動物與人體證據。

Answering discipline: conclusion first, then mechanism, and finally evidence or order of magnitude; give numbers as ranges with conditions, and for clinical claims distinguish in vitro, animal and human evidence.

## 十題編號詳解 Ten Numbered Solutions

### 詳解 1：LCST 窗口

32 °C 低於體溫，材料在體內已塌縮；共聚親水單體可把 LCST 調至約 37 °C 附近，須報告轉變寬度與遲滯，而非單點溫度。

32 °C is below body temperature, so the material is already collapsed in the body; copolymerising a hydrophilic monomer can tune the LCST to near about 37 °C, and the transition width and hysteresis must be reported rather than a single temperature point.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if the answer has only a conclusion without mechanism, or numbers without units and conditions, rewrite it in the four parts 'conclusion - mechanism - order of magnitude - limitations'; this is the key that distinguishes grades in marking.

### 詳解 2：EPR 窗口

太小易腎清除、太大被脾肝截留，50–200 nm 為常用窗口；人體腫瘤異質使積聚不可靠，Wilhelm 等人（2016）的分析顯示送達腫瘤的劑量分率中位數很低，須分層驗證。

Too small and particles are readily cleared by the kidneys, too large and they are trapped by the spleen and liver, so 50-200 nm is the commonly used window; heterogeneity of human tumours makes accumulation unreliable, and the analysis by Wilhelm et al. (2016) shows that the median fraction of dose delivered to tumours is very low, so stratified verification is required.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: where an answer offers a conclusion but no mechanism, or figures lacking units and conditions, rewrite it as conclusion, mechanism, order of magnitude and limitations; this distinction is central to the marking grades.

### 詳解 3：PEG 構象

接枝間距大於鏈迴轉半徑為蘑菇、小於則鏈被迫伸展成刷；刷狀空間位阻強、抗蛋白吸附好，但過密影響配體呈現與細胞攝取。

When graft spacing exceeds the chain radius of gyration the conformation is a mushroom; when it is smaller the chains are forced to stretch into a brush. The brush gives strong steric hindrance and good resistance to protein adsorption, but excessive density impairs ligand presentation and cellular uptake.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if there is a conclusion with no mechanism, or a number with no unit or condition, redo the answer in four sections - conclusion, mechanism, order of magnitude, limitations - since this is what separates the grade bands.

### 詳解 4：PLGA 降解

GA 含量高使結晶度低、親水性高、水滲入快，50:50 降解最快；PLA 結晶與疏水使水解慢。分子量與端基同樣影響速率。

High GA content lowers crystallinity, raises hydrophilicity and lets water penetrate quickly, so 50:50 degrades fastest; the crystallinity and hydrophobicity of PLA slow hydrolysis. Molecular weight and end groups likewise affect the rate.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: an answer that is conclusion-only, or numeric without units and conditions, should be rewritten in the four-part form of conclusion, mechanism, order of magnitude and limitations; this is the key grading discriminator.

### 詳解 5：RGD 閾值

幾何上整合素聚集需要配體足夠接近；力學上黏著斑成熟需要張力傳遞。閾值隨細胞與剛度變，引用時須註明條件，原文 20 nm 與 70 nm 並存即顯示情境依賴。

Geometrically, integrin clustering requires ligands to be close enough together; mechanically, focal-adhesion maturation requires tension transmission. The threshold varies with cell type and stiffness, so conditions must be stated when citing it; the coexistence of 20 nm and 70 nm in the original itself shows context dependence.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: should the answer contain a conclusion without mechanism, or numbers without units and conditions, rewrite it following conclusion, mechanism, order of magnitude and limitations; markers use exactly this to distinguish levels.

### 詳解 6：M2 偏向

軟基質降低細胞張力與促炎訊號、偏向修復表型；但標誌物單一、體系差異大，應以多標誌物與功能終點判定，不可把 1 kPa 當普遍界線。

A soft substrate lowers cell tension and pro-inflammatory signalling and biases towards a repair phenotype; but single markers and large differences between systems mean judgement should rest on multiple markers and functional endpoints, and 1 kPa must not be treated as a universal boundary.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if mechanism is missing from the conclusion, or units and conditions are missing from the numbers, rewrite in four parts - conclusion, mechanism, order of magnitude, limitations - as this decides the grade distinction.

### 詳解 7：Higuchi 失效

高載藥量時藥物體積分率大、基質孔隙隨釋放改變、偽穩態與均勻分散假設崩潰，曲線偏離平方根；應改用含孔隙演化的模型或經驗模型並註明範圍。

At high drug loading the drug volume fraction is large, matrix porosity changes as release proceeds, and the pseudo-steady-state and uniform-dispersion assumptions collapse, so the curve departs from square-root behaviour; use instead a model with pore evolution or an empirical model, and state its range.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: where only a conclusion is given, or figures appear without units and conditions, recast the answer as conclusion, mechanism, order of magnitude and limitations; this is the principal point separating grades.

### 詳解 8：打印權衡

剪切變稀降低擠出壓力，恢復快保形；濃度升改善成形卻升剪切與營養傳輸阻力。以存活率、成形精度與功能三終點共同定窗口。

Shear-thinning lowers extrusion pressure and fast recovery preserves shape; raising concentration improves shape fidelity but increases shear and resistance to nutrient transport. Define the window jointly by three endpoints: viability, shape accuracy and function.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if the response lacks mechanism behind its conclusion, or units and conditions behind its numbers, rewrite it in the four sections of conclusion, mechanism, order of magnitude and limitations; grading turns on this.

### 詳解 9：應力遮蔽

以並聯剛度比估算骨負荷分率；降低植入物模量或用多孔結構可減遮蔽，但強度與疲勞壽命下降，須同時驗證。

Estimate the fraction of load borne by bone from the parallel stiffness ratio; lowering the implant modulus or using a porous structure can reduce shielding, but strength and fatigue life fall, so these must be verified at the same time.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: an answer with conclusion alone, or numbers alone without units and conditions, needs rewriting in four parts - conclusion, mechanism, order of magnitude, limitations - the key to distinguishing grades.

### 詳解 10：表面 QC

XPS 給表面元素與化學態、接觸角給潤濕性、橢圓偏振給厚度、細胞黏附給功能；單一量測不足以證明 RGD 密度與活性。

XPS gives surface elements and chemical states, contact angle gives wettability, ellipsometry gives thickness, and cell adhesion gives function; no single measurement suffices to prove RGD density and activity.

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

Self-check: if there is no mechanism with the conclusion, or no units and conditions with the numbers, rewrite following conclusion, mechanism, order of magnitude and limitations; this is what markers use to separate levels.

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
  root((Week 20 Deliverables))
    概念 Concepts
      低臨界溶解溫度
      高通透長滯留效應
    應用 Applications
      臨床 Clinical
      設計 Design
```

## 原文結構保留 Original Structure Retained

以下為原文標題結構，確保重寫未遺漏範圍；原文明顯錯誤已在上文修正並註明，以修正表述為準。

The following is the original heading structure, ensuring the rewrite has not omitted any scope; obvious errors in the original have been corrected and flagged above, and the corrected statements prevail.

- # Week 20 Deliverables — Advanced Biomaterials (BMED4601)
- ## Deliverable 1: Biomaterials Selection Report — Drug-Eluting Stent Coating
- ### Type
- ### Scenario
- ### Required Sections
- ### Rubric
- ## Deliverable 2: Surface Functionalization Protocol
- ### Type
- ### Task
- ### Calculations Required
- ## Deliverable 3: Weekly Reflection
- ### Type
- ### Prompts

## 附錄：原文全文 Appendix — Original Text

（保留原文題目、作業結構或閱讀清單供對照；與上文修正衝突時以上文為準。）

(The original questions, assignment structure or reading list are retained for comparison; where they conflict with the corrections above, the text above prevails.)

# Week 20 Deliverables — Advanced Biomaterials (BMED4601)

> **Due**: End of Week 20 weekend (Sunday midnight)  
> **Submission**: Push to `04_Phase4_Advanced_Research/W20_AdvBiomaterials_BMED4601/deliverables/`

---

## Deliverable 1: Biomaterials Selection Report — Drug-Eluting Stent Coating

### Type
**Technical Design Report** (2000-2500 words + Python analysis)

### Scenario

You are a biomaterials engineer at a medical device company designing the next-generation drug-eluting stent (DES). The current DES (everolimus-eluting XIENCE stent) uses a durable polymer coating. Your team is evaluating three approaches:

1. **Biodegradable polymer coating** (PLGA-based)
2. **Multifunctional "smart" coating** (temperature-responsive)
3. **Polymer-free drug delivery** (nanoparticle-based)

### Required Sections

**1. Clinical Need** (400 words)
- Coronary artery disease: 16 million deaths/year globally
- Bare metal stents (BMS): 20-30% restenosis rate
- First-gen DES (sirolimus/paclitaxel): 5-10% restenosis
- Next-gen DES: target < 3% restenosis, no late stent thrombosis

**2. Design Requirements** (300 words)
- Drug: Everolimus (mW = 914 g/mol, IC₅₀ = 0.1-1 nM for mTOR)
- Dose: 80-100 μg/cm² (100-130 μg per stent)
- Release: 80% in first 30 days, remaining over 90 days
- Coating thickness: < 10 μm
- Polymer: must be biocompatible, FDA-approved or equivalency

**3. Material Comparison** (800 words)

For each approach, analyze:

| Property | Biodegradable PLGA | Smart Polymer | Nanoparticle |
|----------|-------------------|--------------|--------------|
| Polymer choice | PLGA 50:50 | PNIPAAm blend | None |
| Drug loading | 5-10% w/w | 5-15% w/w | 20-50% w/w |
| Coating thickness | 5-10 μm | 8-15 μm | 2-5 μm |
| Degradation | 6-12 months | Stable | N/A |
| Drug release | Fickian diffusion | Thermally triggered | Sustained |

**4. Calculations** (Python required):
- Estimate coating mass needed for 80 μg drug at 8% loading
- Calculate coating thickness (density PLGA = 1.3 g/cm³)
- Model release profile using Korsmeyer-Peppas equation
- Compare burst release percentage for each design

**5. Recommendation** (200 words)

### Rubric

| Criterion | Points |
|-----------|--------|
| Clinical rationale | 15 |
| Material properties accuracy | 25 |
| Release kinetics modeling | 25 |
| Design optimization | 20 |
| Written quality | 15 |
| **Total** | **100** |

---

## Deliverable 2: Surface Functionalization Protocol

### Type
**Lab Protocol** (1000 words)

### Task

Write a detailed protocol for functionalizing a titanium implant surface with RGD peptide to enhance osteointegration. Include:

1. **Surface preparation steps** (cleaning, activation)
2. **Silane chemistry** for RGD coupling (APTES + EDC/NHS coupling)
3. **RGD density calculation** (target: 10-20 nm spacing)
4. **Quality control** methods (XPS, contact angle, cell adhesion assay)
5. **Sterilization** method

### Calculations Required
- Calculate RGD surface density for 15 nm spacing
- Estimate peptide mass per cm²
- Determine coupling efficiency

---

## Deliverable 3: Weekly Reflection

### Type
**Research Journal** (400-600 words)

### Prompts

1. Which advanced biomaterial approach (smart polymers, NP delivery, 3D printing) has the most potential to transform clinical medicine in the next 10 years? Be specific.

2. The field has seen many "revolutionary" biomaterials that failed in clinical translation. What are the key reasons for failure? Which approach is most likely to succeed and why?

3. What role does your civil engineering background play in understanding biomaterials? Give one specific connection.

4. Identify one question from this week's material that you want to explore further for your capstone project.

## 參考文獻 References

1. Matsumura, Y., & Maeda, H. (1986). A new concept for macromolecular therapeutics in cancer chemotherapy. Cancer Research, 46(12 Pt 1), 6387–6392.
2. Higuchi, T. (1963). Mechanism of sustained-action medication. Journal of Pharmaceutical Sciences, 52(12), 1145–1149.
3. Korsmeyer, R. W., Gurny, R., Doelker, E., Buri, P., & Peppas, N. A. (1983). Mechanisms of solute release from porous hydrophilic polymers. International Journal of Pharmaceutics, 15(1), 25–35.
4. Arnold, M., Cavalcanti-Adam, E. A., Glass, R., Blümmel, J., Eck, W., Kantlehner, M., Kessler, H., & Spatz, J. P. (2004). Activation of integrin function by nanopatterned adhesive interfaces. ChemPhysChem, 5(3), 383–388.
5. Ratner, B. D., Hoffman, A. S., Schoen, F. J., & Lemons, J. E. (2013). Biomaterials Science (3rd ed.). Elsevier.
6. Wilhelm, S., Tavares, A. J., Dai, Q., Ohta, S., Audet, J., Dvorak, H. F., & Chan, W. C. W. (2016). Analysis of nanoparticle delivery to tumours. Nature Reviews Materials, 1, 16014.

引用紀律：正文提及學者同時給年份，文末列完整出處；不引用未讀文獻，不把教科書轉引當原典；參數註明來源與量測條件。

Citation discipline: when scholars are mentioned in the text, give the year as well, and list the full source at the end; do not cite literature you have not read, do not treat a textbook's secondary citation as the original source, and state the source and measurement conditions for parameters.

