# Week 23 Code Lab — Capstone Sprint 畢業專題衝刺程式實驗室

> **Purpose 目的**：Complete your capstone project implementation，完成畢業專題的可運行實作。
>
> **Purpose**: Complete your capstone project implementation, finishing a runnable implementation of the capstone project.
> **Deliverable 交付物**：Working code/prototype for your chosen topic，加上初步結果圖與 15 分鐘簡報草稿。
>
> **Deliverable**: Working code/prototype for your chosen topic, together with preliminary result figures and a draft of a 15-minute presentation.
> 本週不是再學一個新演算法，而是把前 22 週的模型、訊號處理與統計方法收斂成一條
> 可重現、可驗證、可解釋的 pipeline（流水線）。評分者真正檢查的是：換一台電腦、
> 換一個隨機種子、換一批合理參數，你的結論還站不站得住。
>
> This week is not about learning one more new algorithm; it is about converging the models, signal processing, and statistical methods of the previous 22 weeks into a reproducible, verifiable, and interpretable pipeline. What the assessor truly checks is this: if you change to another computer, change the random seed, and change to another set of reasonable parameters, does your conclusion still hold up?

本文件保留原 lab 的三條主線——組織工程支架（tissue engineering scaffold）、
生物醫學訊號處理（biomedical signal processing）、RNA-seq 差異表達
（differential expression）——並補上驗證框架、圖表規範與提交清單。
三條主線表面上毫不相干，底層卻是同一套工程紀律：先寫下可檢驗的模型，
再用數字檢查模型，最後誠實報告不確定性。

This document retains the three main threads of the original lab — tissue engineering scaffold, biomedical signal processing, and RNA-seq differential expression — and adds a validation framework, figure standards, and a submission checklist. On the surface the three threads seem unrelated, but underneath they share the same engineering discipline: first write down a testable model, then check the model with numbers, and finally report the uncertainty honestly.

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| capstone project | 畢業專題／總結性專題 | 整合前 22 週能力的完整實作 |
| reproducibility | 可重現性 | 固定種子、記錄版本與參數後得到相同結果 |
| porosity | 孔隙率 | 支架中孔洞體積佔總體積的比例 φ |
| scaffold modulus | 支架彈性模量 | 多孔支架的等效剛度，單位 Pa 或 MPa |
| permeability | 滲透率 | 流體穿過多孔支架的難易程度，單位 m² |
| bandpass filter | 帶通濾波器 | 只保留指定頻段，例如 ECG 的 0.5–50 Hz |
| power spectral density | 功率譜密度 PSD | 訊號功率隨頻率的分布，單位 V²/Hz |
| fold change | 倍數變化 | 處理組平均除以對照組平均 |
| false discovery rate | 假發現率 FDR | 被宣告顯著的結果中假陽性的期望比例 |
| effect size | 效應量 | 差異大小的標準化度量，如 Cohen d |
| statistical power | 統計檢定力 | 真有效應時正確拒絕虛無假設的機率 |
| sensitivity analysis | 敏感度分析 | 改變參數看結論是否翻轉 |
| baseline | 基線／對照基準 | 與文獻值或簡單方法比較的參照 |
| data leakage | 資料洩漏 | 測試資訊偷偷進入訓練或前處理 |
| confidence interval | 信賴區間 | 估計值的不確定範圍 |

## 本週工作流總覽

```mermaid
flowchart TD
    A[定義問題與成功標準] --> B[載入或生成資料]
    B --> C[前處理與品質檢查]
    C --> D[核心模型或演算法]
    D --> E[驗證與敏感度分析]
    E --> F{結論穩健嗎}
    F -->|是| G[產出圖表與報告]
    F -->|否| C
    G --> H[提交程式與簡報]
```

注意回饋箭頭：驗證失敗時回到前處理，而不是調參數調到好看為止。
這是 capstone 與一般作業最大的分別——作業追求答案，專題追求可信的答案。

Note the feedback arrow: when validation fails, go back to preprocessing, rather than tuning parameters until the results look good. This is the biggest difference between a capstone and an ordinary assignment — an assignment pursues an answer, whereas a project pursues a credible answer.

## 5 個核心心智模型

### 模型 1：冪律縮放——孔隙率同時控制剛度與滲透（Gibson 1997）

- **學者與年份**：Gibson 1997 與 Ashby 的 cellular solids 理論。
  **Scholar and year**: Gibson (1997) and Ashby's theory of cellular solids.
- **機制 mechanism**：開孔泡沫的相對模量隨相對密度以約平方關係縮放；
  孔隙率 φ 上升，相對密度 (1−φ) 下降，剛度快速崩落，但滲透率急升。
  **Mechanism**: The relative modulus of an open-cell foam scales approximately with the square of the relative density; as the porosity φ rises, the relative density (1−φ) falls, the stiffness collapses rapidly, but the permeability rises sharply.
- **BME 應用**：骨再生支架要在「夠硬能承重」與「夠通透讓細胞與養分進入」之間取捨。
  **BME application**: A bone-regeneration scaffold must trade off between being "stiff enough to bear load" and "permeable enough for cells and nutrients to enter."
- **具體數字**：PLGA 本體模量 2 GPa、φ = 0.70 時支架模量約 180 MPa；
  φ 升到 0.85 只剩 45 MPa，接近鬆質骨下限，卻換來數倍滲透率。
  **Concrete numbers**: With a PLGA bulk modulus of 2 GPa and φ = 0.70, the scaffold modulus is about 180 MPa; when φ rises to 0.85 only 45 MPa remains, close to the lower limit of cancellous bone, but in exchange the permeability increases several-fold.

### 模型 2：取樣即資訊上限——Nyquist 判準（Nyquist 1928）

- **學者與年份**：Nyquist 1928，後由 Shannon 1948 形式化為取樣定理。
  **Scholar and year**: Nyquist (1928), later formalised by Shannon (1948) as the sampling theorem.
- **機制 mechanism**：取樣頻率 fs 必須大於訊號最高頻率的兩倍，否則高頻成分
  會摺疊成假的低頻（aliasing 混疊），事後任何濾波都救不回來。
  **Mechanism**: The sampling frequency fs must be greater than twice the highest frequency in the signal; otherwise high-frequency components fold into false low frequencies (aliasing), and no amount of later filtering can recover them.
- **BME 應用**：ECG 取樣 500 Hz 可安全保留至 150 Hz 的診斷頻段；
  EEG 若要分析 30 Hz 以下的 beta 波，fs = 250 Hz 已有四倍餘裕。
  **BME application**: Sampling an ECG at 500 Hz safely preserves the diagnostic band up to 150 Hz; for EEG, if beta waves below 30 Hz are to be analysed, fs = 250 Hz already provides a fourfold margin.
- **具體數字**：fs = 100 Hz 量測 60 Hz 市電干擾，混疊後變成 40 Hz 假訊號，
  正好落在 gamma 頻段，足以污染腦波結論。
  **Concrete numbers**: Measuring 60 Hz mains interference at fs = 100 Hz aliases it into a false 40 Hz signal, which falls exactly in the gamma band and is enough to contaminate conclusions about brain waves.

### 模型 3：平均換取變異——Welch 譜估計（Welch 1967）

- **學者與年份**：Welch 1967 提出分段重疊平均的週期圖法。
  **Scholar and year**: Welch (1967) proposed the periodogram method with segmented, overlapping averaging.
- **機制 mechanism**：單次 FFT 的譜估計變異極大，與資料長度無關；
  把訊號切成 K 段各自估計再平均，變異約降為 1/K，代價是頻率解析度變粗。
  **Mechanism**: The spectral estimate from a single FFT has very large variance, regardless of data length; cutting the signal into K segments, estimating each separately, and then averaging reduces the variance to about 1/K, at the cost of coarser frequency resolution.
- **BME 應用**：alpha 波（8–13 Hz）與 beta 波（13–30 Hz）功率比較，
  必須先決定分段長度，否則同一段 EEG 可得出相反結論。
  **BME application**: When comparing alpha-wave (8–13 Hz) and beta-wave (13–30 Hz) power, the segment length must be decided first; otherwise the same stretch of EEG can yield opposite conclusions.
- **具體數字**：fs = 250 Hz、nperseg = 1024 時頻率解析度約 0.244 Hz；
  60 秒訊號以 50% 重疊可得約 28 段，譜變異降至單段的約 1/28。
  **Concrete numbers**: At fs = 250 Hz with nperseg = 1024, the frequency resolution is about 0.244 Hz; a 60-second signal with 50% overlap yields about 28 segments, reducing the spectral variance to about 1/28 of that of a single segment.

### 模型 4：多重檢定必有假陽性——FDR 控制（Benjamini 1995）

- **學者與年份**：Benjamini 1995 與 Hochberg 提出 false discovery rate 程序。
  **Scholar and year**: Benjamini (1995) and Hochberg proposed the false discovery rate procedure.
- **機制 mechanism**：檢定 m 個假設、每個用 α = 0.05，即使全部為真虛無，
  期望也會出現 0.05m 個假陽性；BH 程序控制的是「宣告顯著者中假的比例」。
  **Mechanism**: When testing m hypotheses, each at α = 0.05, even if all null hypotheses are true, 0.05m false positives are expected; the BH procedure controls "the proportion of false results among those declared significant."
- **BME 應用**：RNA-seq 同時檢定約 20,000 個基因，不校正會產生約 1,000 個
  假差異基因，足以淹沒真正的生物訊號。
  **BME application**: RNA-seq simultaneously tests about 20,000 genes; without correction this produces about 1,000 false differential genes, enough to drown out the true biological signal.
- **具體數字**：p 值排序後第 k 小者須滿足 p ≤ (k/m) × 0.05 才宣告顯著；
  排名第 100 的基因門檻是 0.00025，遠嚴於未校正的 0.05。
  **Concrete numbers**: After sorting the p-values, the k-th smallest must satisfy p ≤ (k/m) × 0.05 to be declared significant; the threshold for the gene ranked 100th is 0.00025, far stricter than the uncorrected 0.05.

### 模型 5：效應量先於 p 值——先問差多少，再問顯不顯著（Cohen 1988）

- **學者與年份**：Cohen 1988 系統化 effect size 與 statistical power。
  **Scholar and year**: Cohen (1988) systematised effect size and statistical power.
- **機制 mechanism**：p 值混合了效應大小與樣本數；n 夠大時微不足道的差異
  也會顯著。Cohen d 把差異除以合併標準差，給出與 n 無關的尺度。
  **Mechanism**: A p-value mixes together effect magnitude and sample size; when n is large enough, even a trivial difference becomes significant. Cohen's d divides the difference by the pooled standard deviation, giving a scale independent of n.
- **BME 應用**：支架模量差 5 MPa 在 n = 200 時 p < 0.001，
  但對骨整合毫無臨床意義；反之 d = 0.8 的大效應在 n = 8 時可能不顯著，
  卻值得追加實驗。
  **BME application**: A scaffold-modulus difference of 5 MPa gives p < 0.001 at n = 200, yet it has no clinical significance for osseointegration; conversely, a large effect of d = 0.8 may be non-significant at n = 8, yet it is worth additional experiments.
- **具體數字**：d = 0.2／0.5／0.8 約為小／中／大效應；
  偵測 d = 0.5、power = 0.8、α = 0.05 的雙組比較，每組約需 64 個樣本。
  **Concrete numbers**: d = 0.2 / 0.5 / 0.8 correspond roughly to small / medium / large effects; to detect d = 0.5 with power = 0.8 and α = 0.05 in a two-group comparison requires about 64 samples per group.

## 3 個根本分歧

### 分歧 1：合成資料驗證管線，還是只用真實資料？

- **甲方（合成優先）**：合成資料有 ground truth（已知真相），可量化演算法誤差；
  ECG 模擬中 R 波位置已知，偵測靈敏度可算到小數點後兩位。
  **Side A (synthetic first)**: Synthetic data have ground truth (the known truth), so algorithmic error can be quantified; in an ECG simulation the R-wave positions are known, and detection sensitivity can be computed to two decimal places.
- **乙方（真實優先）**：合成資料太乾淨，管線在模擬上 99% 準確率，
  遇到真實電極脫落與肌電雜訊可能崩到 80% 以下，給人虛假信心。
  **Side B (real first)**: Synthetic data are too clean; a pipeline with 99% accuracy in simulation may collapse to below 80% when it encounters real electrode detachment and electromyographic noise, giving false confidence.
- **意涵 implication**：capstone 應兩段式驗證——先用合成資料證明程式正確，
  再用真實或加噪資料證明方法穩健，報告中分開陳述兩者數字。
  **Implication**: The capstone should use two-stage validation — first use synthetic data to prove the code is correct, then use real or noise-added data to prove the method is robust, reporting the two sets of numbers separately in the report.

### 分歧 2：p 值門檻，還是效應量加信賴區間？

- **甲方（門檻派）**：p < 0.05 是社群共同語言，審稿與答辯都易溝通；
  RNA-seq 的 |log2FC| > 1 加 FDR < 0.05 已是業界慣例。
  **Side A (threshold camp)**: p < 0.05 is the community's shared language, easy to communicate in peer review and in a defence; |log2FC| > 1 together with FDR < 0.05 in RNA-seq is already industry convention.
- **乙方（估計派）**：二元門檻把連續證據切成「有／無」，p = 0.049 與 0.051
  本質相同卻結論相反；應報告效應量與 95% 信賴區間。
  **Side B (estimation camp)**: A binary threshold cuts continuous evidence into "present / absent"; p = 0.049 and 0.051 are essentially identical yet lead to opposite conclusions; the effect size and the 95% confidence interval should be reported instead.
- **意涵 implication**：本週報告兩者都給——門檻用於篩選，
  效應量與區間用於詮釋，並在結論中說明邊界案例如何處理。
  **Implication**: This week's report gives both — thresholds for screening, and effect sizes with intervals for interpretation — and explains in the conclusions how borderline cases are handled.

### 分歧 3：單一最佳參數，還是參數穩健區間？

- **甲方（最佳化派）**：工程交付需要一個確定設計點，
  例如孔隙率 70%、孔徑 300 μm，製造與品管都以此為準。
  **Side A (optimisation camp)**: Engineering delivery needs one definite design point, for example a porosity of 70% and a pore size of 300 μm, which manufacturing and quality control both use as their reference.
- **乙方（穩健派）**：最佳點常是懸崖邊緣，製造誤差 ±5% 就失效；
  應交付一段「結論不翻轉」的參數區間，如 φ ∈ [0.65, 0.75] 模量皆 > 100 MPa。
  **Side B (robustness camp)**: The optimum is often at the edge of a cliff, where a manufacturing error of ±5% causes failure; what should be delivered is a parameter interval over which "the conclusion does not flip," such as φ ∈ [0.65, 0.75], where the modulus is always > 100 MPa.
- **意涵 implication**：capstone 圖表至少要有一張敏感度曲線，
  標出設計點與安全區間，讓評分者看到你理解製造現實。
  **Implication**: The capstone figures must include at least one sensitivity curve, marking the design point and the safe interval, so that the assessor can see that you understand manufacturing reality.

## 10 個深度問題

1. 為什麼孔隙率從 70% 升到 85%，模量不是線性下降而是掉到四分之一？
  Why, when porosity rises from 70% to 85%, does the modulus not fall linearly but drop to one quarter?
2. 濾波器階數越高越好嗎？4 階 Butterworth 帶通的相位失真如何影響 R 波定位？
  Is a higher filter order always better? How does the phase distortion of a 4th-order Butterworth bandpass filter affect R-wave localisation?
3. Welch 分段越短，譜越平滑，為什麼 alpha／beta 功率比反而可能失真？
  Shorter Welch segments make the spectrum smoother, so why can the alpha/beta power ratio instead become distorted?
4. 20,000 個基因各用 p < 0.05 篩選，期望假陽性多少？BH 校正改變了什麼問題？
  If 20,000 genes are each screened at p < 0.05, how many false positives are expected? What question does BH correction change?
5. log2FC = 1 與 log2FC = −1 對稱嗎？為什麼不用原始 fold change 做門檻？
  Are log2FC = 1 and log2FC = −1 symmetric? Why not use the raw fold change as the threshold?
6. 固定隨機種子 42 就等於可重現嗎？還有哪些因素會讓結果漂移？
  Does fixing the random seed at 42 amount to reproducibility? What other factors can make the results drift?
7. 資料洩漏（data leakage）在訊號前處理中如何發生？標準化該在切分前還是後？
  How does data leakage occur in signal preprocessing? Should standardisation be done before or after splitting?
8. 樣本數翻倍但效應量減半，p 值與臨床意義各如何變化？
  If the sample size doubles but the effect size halves, how do the p-value and the clinical significance each change?
9. 支架滲透率與模量互相拉扯，如何用一張圖同時呈現並選出設計點？
  Scaffold permeability and modulus pull against each other; how can one figure present both at once and select a design point?
10. 若你的結果與文獻差 30%，如何區分是程式錯誤、參數差異還是真發現？
  If your result differs from the literature by 30%, how do you distinguish a coding error, a parameter difference, and a genuine discovery?

## 專案結構 Project Structure

```mermaid
graph TD
    Root[capstone 專案根目錄] --> Code[code 程式碼]
    Root --> Data[data 資料]
    Root --> Fig[figures 圖表]
    Root --> Deliv[deliverables 交付物]
    Code --> Main[main 主程式]
    Code --> Utils[utils 工具函數]
    Deliv --> Report[結果報告草稿]
    Deliv --> Slides[簡報草稿]
```

主程式建議五段式：資料生成／載入、前處理、核心分析、結果視覺化、結論輸出。
每段開頭用註解標明輸入、輸出與單位——單位是 BME 程式最常見的 bug 來源，
例如孔徑 300 μm 寫成 300 而非 300e-6，滲透率立刻差 10¹² 倍。

The main program is recommended to have five sections: data generation/loading, preprocessing, core analysis, results visualisation, and conclusion output. At the start of each section, use comments to state the inputs, outputs, and units — units are the most common source of bugs in BME code; for example, writing a pore size of 300 μm as 300 rather than 300e-6 immediately makes the permeability wrong by a factor of 10¹².

```python
"""
Capstone Sprint 主程式骨架
===========================
五段式結構：資料 -> 前處理 -> 分析 -> 視覺化 -> 結論
"""
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy import stats

np.random.seed(42)  # 固定種子只是可重現的第一步，見詳解 6

def main():
    print("=" * 60)
    print("CAPSTONE PROJECT START")
    print("=" * 60)
    # SECTION 1: DATA GENERATION / LOADING 資料生成或載入
    # SECTION 2: DATA PREPROCESSING 前處理
    # SECTION 3: ANALYSIS / MAIN ALGORITHM 核心分析
    # SECTION 4: RESULTS & VISUALIZATION 結果與視覺化
    # SECTION 5: CONCLUSIONS 結論
    print("CAPSTONE PROJECT COMPLETE")

if __name__ == "__main__":
    main()
```

## Deep Dive 1 支架力學：Gibson-Ashby 冪律與滲透率取捨

組織工程支架（tissue engineering scaffold）是多孔固體。
Gibson 1997 的開孔泡沫模型指出，相對模量由相對密度的平方決定，
因為孔壁以彎曲（bending）而非拉伸方式承載，彎曲剛度對厚度極敏感。

A tissue engineering scaffold is a porous solid. Gibson (1997)'s open-cell foam model points out that the relative modulus is determined by the square of the relative density, because the pore walls carry load by bending rather than by stretching, and bending stiffness is extremely sensitive to thickness.

$$ \frac{E^*}{E_s} = C \left( \frac{\rho^*}{\rho_s} \right)^2 = C (1-\phi)^2 $$

其中 E* 是支架等效模量，E_s 是材料本體模量，ρ*/ρ_s 是相對密度，
φ 是孔隙率，C 是接近 1 的幾何常數。數值例：PLGA 的 E_s = 2 GPa、
φ = 0.70、C = 1，則 E* = 2×10⁹ × 0.3² = 1.8×10⁸ Pa = 180 MPa，
落在鬆質骨（cancellous bone，約 100–500 MPa）範圍內，合理。

Here E* is the equivalent scaffold modulus, E_s is the bulk modulus of the material, ρ*/ρ_s is the relative density, φ is the porosity, and C is a geometric constant close to 1. Numerical example: for PLGA with E_s = 2 GPa, φ = 0.70, and C = 1, E* = 2×10⁹ × 0.3² = 1.8×10⁸ Pa = 180 MPa, which falls within the range of cancellous bone (about 100–500 MPa), as expected.

滲透率用 Kozeny-Carman 關係估計，孔徑 d 與孔隙率同時進入：

Permeability is estimated with the Kozeny-Carman relation, in which the pore size d and the porosity both enter:

$$ k = \frac{d^2 \phi^3}{180 (1-\phi)^2} $$

其中 k 單位 m²，d 是孔徑（m）。d = 300 μm、φ = 0.70 時
k = (9×10⁻⁸ × 0.343) / (180 × 0.09) ≈ 1.9×10⁻⁹ m²，
與文獻中骨支架 10⁻⁹–10⁻¹¹ m² 量級一致。真實案例：臨床骨填充支架
常選 φ ≈ 0.6–0.8、孔徑 200–500 μm，正是模量與細胞遷移的折衷區。

Here k has units of m² and d is the pore size (m). For d = 300 μm and φ = 0.70, k = (9×10⁻⁸ × 0.343) / (180 × 0.09) ≈ 1.9×10⁻⁹ m², consistent with the order of magnitude of 10⁻⁹–10⁻¹¹ m² for bone scaffolds in the literature. Real case: clinical bone-filling scaffolds often choose φ ≈ 0.6–0.8 and pore sizes of 200–500 μm, which is exactly the compromise region between modulus and cell migration.

```python
import numpy as np

def analyze_scaffold(porosity=0.70, pore_size=300e-6, material_modulus=2e9):
    """Gibson-Ashby 模量 + Kozeny-Carman 滲透率，全部使用 SI 單位。"""
    scaffold_modulus = material_modulus * (1 - porosity) ** 2
    permeability = pore_size**2 * porosity**3 / (180 * (1 - porosity) ** 2)
    print(f"Porosity 孔隙率: {porosity*100:.0f}%")
    print(f"Pore size 孔徑: {pore_size*1e6:.0f} um")
    print(f"Scaffold modulus 支架模量: {scaffold_modulus/1e6:.1f} MPa")
    print(f"Permeability 滲透率: {permeability:.2e} m^2")
    return scaffold_modulus, permeability

for phi in [0.50, 0.60, 0.70, 0.80, 0.85]:
    analyze_scaffold(porosity=phi)
```

掃描 φ 而非只算單點，是分歧 3 的實踐：你會看到模量 500 → 320 → 180 →
80 → 45 MPa 的加速下滑，以及滲透率的反向攀升，設計點因此有依據。

Scanning φ rather than computing only a single point is Disagreement 3 in practice: you will see the modulus fall at an accelerating rate, 500 → 320 → 180 → 80 → 45 MPa, together with the reverse climb of the permeability, so the design point has a basis.

## Deep Dive 2 訊號管線：取樣、濾波與 Welch 譜估計

生物醫學訊號處理（biomedical signal processing）的順序不能亂：
先確認取樣率足夠（Nyquist 1928），再濾波，最後才估計頻譜。
Butterworth 1930 的濾波器以通帶平坦著稱，4 階帶通 0.5–50 Hz
是 ECG／EEG 的常見起點；filtfilt 做零相位前後向濾波，
避免 R 波峰值被相位延遲推歪，代價是有效階數加倍。

The order of biomedical signal processing must not be scrambled: first confirm that the sampling rate is sufficient (Nyquist (1928)), then filter, and only finally estimate the spectrum. The Butterworth (1930) filter is known for its flat passband, and a 4th-order bandpass of 0.5–50 Hz is a common starting point for ECG/EEG; filtfilt performs zero-phase forward-and-backward filtering, preventing R-wave peaks from being pushed out of shape by phase delay, at the cost of doubling the effective order.

$$ f_s > 2 f_{max}, \qquad \hat{P}(f) = \frac{1}{K} \sum_{j=1}^{K} P_j(f) $$

左式是 Nyquist 判準：fs 是取樣頻率，f_max 是欲保留的最高頻率。
右式是 Welch 1967 平均：K 段週期圖 P_j(f) 平均得到功率譜密度估計。
數值例：fs = 250 Hz、訊號含 10 Hz alpha 與 20 Hz beta，
nperseg = 1024 給出解析度 250/1024 ≈ 0.244 Hz，
足以分開兩峰；60 秒資料 50% 重疊約 28 段，變異大幅下降。
真實案例：睡眠分期系統以 delta／theta／alpha／beta 頻段功率比判讀，
譜估計不穩會直接造成分期跳動。

The expression on the left is the Nyquist criterion: fs is the sampling frequency and f_max is the highest frequency to be retained. The expression on the right is the Welch (1967) average: the periodograms P_j(f) of K segments are averaged to obtain the power spectral density estimate. Numerical example: with fs = 250 Hz and a signal containing 10 Hz alpha and 20 Hz beta, nperseg = 1024 gives a resolution of 250/1024 ≈ 0.244 Hz, enough to separate the two peaks; 60 seconds of data with 50% overlap give about 28 segments, and the variance falls substantially. Real case: sleep-staging systems interpret the power ratios of the delta/theta/alpha/beta bands, so an unstable spectral estimate directly causes the staging to jump around.

```python
import numpy as np
from scipy import signal

def signal_processing_pipeline(raw_signal, fs):
    """帶通濾波 -> Welch PSD -> alpha/beta 頻段功率。"""
    nyquist = fs / 2
    b, a = signal.butter(4, [0.5 / nyquist, 50 / nyquist], btype="band")
    filtered = signal.filtfilt(b, a, raw_signal)
    freqs, psd = signal.welch(filtered, fs, nperseg=1024)
    df = freqs[1] - freqs[0]  # 頻率間隔，積分功率時必須乘上
    alpha = np.sum(psd[(freqs > 8) & (freqs < 13)]) * df
    beta = np.sum(psd[(freqs > 13) & (freqs < 30)]) * df
    print(f"Alpha power: {alpha:.4f}, Beta power: {beta:.4f}")
    print(f"Alpha/Beta ratio: {alpha / beta:.2f}")
    return filtered, freqs, psd

if __name__ == "__main__":
    fs = 250
    t = np.arange(0, 60, 1 / fs)
    rng = np.random.default_rng(42)
    synthetic = np.sin(2 * np.pi * 10 * t) + 0.5 * np.sin(2 * np.pi * 20 * t)
    synthetic += 0.3 * rng.standard_normal(len(t))
    signal_processing_pipeline(synthetic, fs)
```

注意原模板直接 sum(psd) 而未乘 df：比值雖不受影響，
但絕對功率單位錯誤，跨研究比較時會差一個解析度倍數——典型 capstone 扣分點。

Note that the original template directly computed sum(psd) without multiplying by df: although the ratio is unaffected, the absolute power has the wrong units, and cross-study comparisons will be off by a resolution factor — a typical capstone mark-losing point.

## Deep Dive 3 差異表達：t 檢定、倍數變化與 FDR 校正

RNA-seq 差異表達（differential expression）對每個基因比較處理組與對照組。
教學版用 t 檢定示範邏輯（正式分析應用負二項模型如 DESeq2），
但三個概念必須正確：log2 倍數變化、多重檢定校正、效應門檻。

RNA-seq differential expression compares the treatment group with the control group for each gene. The teaching version uses a t-test to demonstrate the logic (a formal analysis should use a negative-binomial model such as DESeq2), but three concepts must be correct: log2 fold change, multiple-testing correction, and the effect threshold.

$$ \log_2 FC = \log_2 \frac{\bar{x}_{treat}}{\bar{x}_{control}}, \qquad
p_{(k)} \le \frac{k}{m} q $$

左式：FC 是倍數變化，取 log2 後上調 2 倍為 +1、下調一半為 −1，對稱。
右式是 Benjamini 1995 的 BH 程序：m 個 p 值排序後，
第 k 小者與 (k/m)q 比較，q 是目標 FDR（如 0.05）。
數值例：m = 20,000、排名第 100 的基因門檻為 100/20000 × 0.05 = 0.00025；
若其 p = 0.001，未校正時「顯著」，校正後不顯著。
真實案例：癌症轉錄組研究若不做 FDR 校正，假陽性基因會被送去做
昂貴的 qPCR 驗證，浪費數月與經費。

On the left: FC is the fold change, and after taking log2, a twofold up-regulation is +1 and a halving down-regulation is −1, which is symmetric. On the right is the BH procedure of Benjamini (1995): after sorting m p-values, the k-th smallest is compared with (k/m)q, where q is the target FDR (for example 0.05). Numerical example: with m = 20,000, the threshold for the gene ranked 100th is 100/20000 × 0.05 = 0.00025; if its p = 0.001, it is "significant" without correction but not significant after correction. Real case: if a cancer transcriptome study does not perform FDR correction, false-positive genes will be sent for expensive qPCR validation, wasting months and funding.

```python
import numpy as np
import pandas as pd
from scipy import stats

def bh_adjust(p_values):
    """Benjamini-Hochberg FDR 校正，回傳調整後 p 值。"""
    p = np.asarray(p_values, dtype=float)
    m = len(p)
    order = np.argsort(p)
    ranked = p[order] * m / (np.arange(m) + 1)
    adjusted = np.minimum.accumulate(ranked[::-1])[::-1]
    out = np.empty(m)
    out[order] = np.clip(adjusted, 0, 1)
    return out

def differential_expression_analysis(counts_df, groups):
    """逐基因 t 檢定 + log2FC + FDR 校正。"""
    rows = []
    for gene in counts_df.columns:
        control = counts_df.loc[groups == "control", gene]
        treatment = counts_df.loc[groups == "treatment", gene]
        _, p_value = stats.ttest_ind(control, treatment)
        fc = treatment.mean() / control.mean() if control.mean() > 0 else 0
        log2fc = np.log2(fc) if fc > 0 else 0.0
        rows.append({"gene": gene, "log2FC": log2fc, "p_value": p_value})
    result = pd.DataFrame(rows)
    result["padj"] = bh_adjust(result["p_value"])
    result["significant"] = (result["padj"] < 0.05) & (result["log2FC"].abs() > 1)
    return result.sort_values("padj")
```

## Deep Dive 4 驗證框架：一致性、重現性與文獻對照

驗證（validation）分四層：內部一致性（缺值、範圍、單位）、
可重現性（種子、版本、參數記錄）、文獻對照（與已知基準的偏差）、
統計穩健性（效應量、信賴區間、敏感度）。Wilson 1927 的區間
提醒我們：比例估計在小樣本時不能用常態近似硬算。

Validation has four layers: internal consistency (missing values, ranges, units), reproducibility (seeds, versions, parameter records), literature comparison (deviation from known baselines), and statistical robustness (effect size, confidence interval, sensitivity). The interval of Wilson (1927) reminds us that a proportion estimate with a small sample cannot be forced through a normal approximation.

$$ d = \frac{\bar{x}_1 - \bar{x}_2}{s_{pooled}}, \qquad
\text{deviation} = \frac{|x - x_{ref}|}{x_{ref}} \times 100\% $$

左式是 Cohen 1988 的 d：兩組平均差除以合併標準差。
數值例：支架模量處理組 180 ± 30 MPa、對照組 150 ± 30 MPa，
d = 30/30 = 1.0，屬大效應；即使 n = 6 每組 p 可能約 0.11，
結論應寫「效應大但證據不足，需追加樣本」，而非「無差異」。
右式是與文獻基準的相對偏差：算得 180 MPa、文獻同條件 200 MPa，
偏差 10%，在製造與模型簡化範圍內可接受；偏差 60% 則先查單位。
真實案例：醫療器材軟體驗證（software validation）要求每項輸出
可追溯到需求與測試案例，capstone 的驗證表就是縮小版。

The expression on the left is Cohen (1988)'s d: the difference between the two group means divided by the pooled standard deviation. Numerical example: a scaffold modulus of 180 ± 30 MPa in the treatment group and 150 ± 30 MPa in the control group gives d = 30/30 = 1.0, a large effect; even if p is about 0.11 with n = 6 per group, the conclusion should read "the effect is large but the evidence is insufficient, and more samples are needed," rather than "no difference." The expression on the right is the relative deviation from a literature baseline: a computed 180 MPa against 200 MPa in the literature under the same conditions is a 10% deviation, acceptable within the scope of manufacturing and model simplification; a 60% deviation means checking the units first. Real case: medical-device software validation requires every output to be traceable to requirements and test cases, and the capstone validation table is a scaled-down version of that.

```mermaid
sequenceDiagram
    participant S as 學生
    participant P as 管線程式
    participant V as 驗證模組
    participant R as 報告
    S->>P: 執行主程式並固定種子
    P->>V: 傳入結果與文獻基準
    V->>V: 一致性與偏差檢查
    V-->>S: 回報警告與效應量
    S->>R: 寫入通過驗證的數字
```

```python
import numpy as np
import pandas as pd

def validate_results(results, expected_baseline=None):
    """四層驗證：一致性、重現性、文獻對照、統計穩健性。"""
    print("1. Internal consistency 內部一致性")
    print(f"   Data points 資料點: {len(results)}")
    if isinstance(results, pd.Series):
        print(f"   Missing values 缺值: {results.isna().sum()}")
    print("2. Reproducibility 可重現性: seed=42, versions recorded")
    if expected_baseline is not None:
        value = float(np.mean(results))
        deviation = abs(value - expected_baseline) / expected_baseline * 100
        print(f"3. Literature deviation 文獻偏差: {deviation:.1f}%")
    print("4. Robustness 穩健性: report effect size and CI, not p alone")
    return True
```

## Deep Dive 5 圖表與交付：讓數字自己說話

圖表是 capstone 的門面，也是最容易暴露不嚴謹的地方。
原則：軸標籤含單位、誤差棒說明是 SD 還是 SEM、圖注寫明 n 與檢定方法、
解析度 300 dpi、色盲友善配色。Tufte 1983 提倡的 data-ink ratio
提醒我們刪去裝飾性格線與 3D 效果，讓資料本身佔據版面。

Figures are the face of the capstone, and also the place where a lack of rigour is most easily exposed. Principles: axis labels include units, error bars state whether they are SD or SEM, captions state n and the test method, resolution is 300 dpi, and colours are colour-blind friendly. The data-ink ratio advocated by Tufte (1983) reminds us to delete decorative gridlines and 3D effects, letting the data themselves occupy the page.

敏感度圖同時畫模量與滲透率對孔隙率的曲線（雙軸或正規化），
標出設計點 φ = 0.70 與安全區間，一張圖回應分歧 3。
火山圖（volcano plot）以 log2FC 為 x 軸、−log10(padj) 為 y 軸，
一眼看出差異基因的效應與證據強度，是 RNA-seq 報告的標配。
真實案例：期刊編輯常因圖注缺 n 或誤差棒定義不明退回稿件，
capstone 答辯同理——圖注不全等於結論不可檢驗。

A sensitivity figure plots the curves of both modulus and permeability against porosity (dual axes or normalised), marking the design point φ = 0.70 and the safe interval, answering Disagreement 3 in a single figure. A volcano plot uses log2FC as the x-axis and −log10(padj) as the y-axis, showing at a glance the effect and the strength of evidence for differential genes, and is standard equipment in an RNA-seq report. Real case: journal editors often return manuscripts because captions lack n or the definition of the error bars is unclear, and the same holds for a capstone defence — an incomplete caption means the conclusion cannot be tested.

```mermaid
stateDiagram-v2
    [*] --> 草稿圖
    草稿圖 --> 檢查單位與標籤
    檢查單位與標籤 --> 補上誤差棒與圖注
    補上誤差棒與圖注 --> 匯出300dpi
    匯出300dpi --> 放入報告
    放入報告 --> [*]
```

```python
import os
import matplotlib.pyplot as plt
import numpy as np

def generate_figures(phi, modulus_mpa, output_dir="figures"):
    """敏感度圖：模量對孔隙率，標出設計點，300 dpi 匯出。"""
    os.makedirs(output_dir, exist_ok=True)
    fig, ax = plt.subplots(figsize=(8, 6))
    ax.plot(phi, modulus_mpa, marker="o", label="Scaffold modulus")
    ax.axvline(0.70, linestyle="--", label="Design point phi=0.70")
    ax.axhline(100, linestyle=":", label="Cancellous bone lower bound")
    ax.set_xlabel("Porosity phi (dimensionless)")
    ax.set_ylabel("Scaffold modulus (MPa)")
    ax.set_title("Figure 1: Modulus sensitivity to porosity")
    ax.legend()
    fig.savefig(f"{output_dir}/fig1_sensitivity.png", dpi=300,
                bbox_inches="tight")
    plt.close(fig)
    print(f"Figures saved to {output_dir}")
```

## 詳解 1 孔隙率冪律的數值直覺

相對密度由 0.30 降到 0.15（φ 由 0.70 升到 0.85）只是減半，
但模量正比於相對密度平方，於是變成四分之一：180 → 45 MPa。
機制上孔壁變薄，彎曲剛度正比於厚度三次方，宏觀縮放約為平方。
推論：高孔隙區間對製造誤差極敏感，φ 誤差 +0.05 在 φ = 0.70 時
模量由 180 降到 125 MPa（−31%），品管公差必須寫進設計規格。

The relative density falling from 0.30 to 0.15 (φ rising from 0.70 to 0.85) is only a halving, but the modulus is proportional to the square of the relative density, so it becomes one quarter: 180 → 45 MPa. Mechanistically, the pore walls become thinner, bending stiffness is proportional to the cube of the thickness, and the macroscopic scaling is approximately quadratic. Inference: the high-porosity region is extremely sensitive to manufacturing error; a φ error of +0.05 at φ = 0.70 drops the modulus from 180 to 125 MPa (−31%), so quality-control tolerances must be written into the design specification.

## 詳解 2 濾波階數與相位失真

階數越高，截止越陡，但暫態振鈴（ringing）與相位非線性越嚴重。
Butterworth 1930 濾波器通帶平坦但相位非線性，單向濾波會把
R 波峰值延遲數個毫秒，心率變異（HRV）計算直接受污染。
解法是 filtfilt 前後向各濾一次，相位抵消、有效階數加倍，
所以設計 4 階 filtfilt 等效 8 階幅度響應，報告須註明。
即時監測不能用 filtfilt（需要未來樣本），須改用線性相位 FIR。

A higher order gives a steeper cutoff, but transient ringing and phase non-linearity become more severe. The Butterworth (1930) filter has a flat passband but non-linear phase, and one-directional filtering delays R-wave peaks by several milliseconds, directly contaminating heart-rate variability (HRV) calculations. The solution is filtfilt, filtering once forwards and once backwards so that the phases cancel and the effective order doubles; thus a designed 4th-order filtfilt is equivalent to an 8th-order magnitude response, which the report must state. Real-time monitoring cannot use filtfilt (it needs future samples) and must instead use a linear-phase FIR filter.

## 詳解 3 Welch 分段長度的取捨

分段越短，段數 K 越多、變異越低，但每段頻率解析度 fs/nperseg 越粗。
nperseg = 256、fs = 250 Hz 時解析度約 0.98 Hz，alpha 峰（寬約 2–3 Hz）
被抹平，功率洩漏進相鄰頻段，alpha/beta 比被壓縮。
nperseg = 1024 解析度 0.244 Hz 較能分辨峰形，代價是段數減少。
原則：解析度至少比目標頻段寬度的五分之一更細，再用重疊補段數。

Shorter segments mean more segments K and lower variance, but the frequency resolution fs/nperseg of each segment becomes coarser. With nperseg = 256 and fs = 250 Hz, the resolution is about 0.98 Hz, the alpha peak (about 2–3 Hz wide) is flattened, power leaks into neighbouring bands, and the alpha/beta ratio is compressed. With nperseg = 1024 the resolution of 0.244 Hz resolves the peak shape better, at the cost of fewer segments. Principle: make the resolution at least five times finer than the width of the target band, then use overlap to make up the number of segments.

## 詳解 4 多重檢定的期望假陽性

20,000 個基因全部無差異時，每個檢定 α = 0.05，
期望假陽性 = 20,000 × 0.05 = 1,000 個，標準差約 √950 ≈ 31。
BH 程序把問題從「每個檢定的錯誤率」改成「宣告顯著清單中假的比例」：
q = 0.05 表示清單中期望至多 5% 是假的，換取遠高於 Bonferroni 的檢定力。
報告須同時給未校正 p、校正後 padj 與篩選門檻，讓讀者自行判斷。

When all 20,000 genes are non-differential and each test uses α = 0.05, the expected number of false positives is 20,000 × 0.05 = 1,000, with a standard deviation of about √950 ≈ 31. The BH procedure changes the question from "the error rate of each test" to "the proportion of false entries in the list declared significant": q = 0.05 means that at most 5% of the list is expected to be false, in exchange for far higher power than Bonferroni. The report must give the uncorrected p, the corrected padj, and the screening thresholds together, so that readers can judge for themselves.

## 詳解 5 log2 倍數變化的對稱性

原始 FC 不對稱：上調 2 倍是 2.0，下調一半是 0.5，
距離 1.0 分別為 +1 與 −0.5，用 |FC − 1| > 1 做門檻永遠篩不到下調基因。
log2 變換後 +1 與 −1 對稱，門檻 |log2FC| > 1 公平對待兩方向，
且變異較穩定、適合繪火山圖。注意低表現基因的 FC 噪聲大，
應先過濾平均計數過低者，或用收縮估計（shrinkage）。

The raw FC is asymmetric: a twofold up-regulation is 2.0 and a halving down-regulation is 0.5, at distances of +1 and −0.5 respectively from 1.0, so using |FC − 1| > 1 as a threshold can never screen in down-regulated genes. After the log2 transformation, +1 and −1 are symmetric, the threshold |log2FC| > 1 treats both directions fairly, the variance is more stable, and it suits volcano plots. Note that the FC of lowly expressed genes is noisy; genes with too low a mean count should be filtered out first, or shrinkage estimation should be used.

## 詳解 6 可重現性不只種子

固定種子 42 只保證同一程式、同一函式庫版本下隨機數相同。
還須記錄：Python 與套件版本、資料檔案雜湊或版本、參數檔、
作業系統浮點差異（通常可忽略）、以及平行運算的非確定性。
實務做法是 requirements 檔加一份 run log，寫明種子、參數與輸出路徑。
答辯時能當場重跑得到相同圖表，是 capstone 最有力的可信度證明。

Fixing the seed at 42 only guarantees the same random numbers under the same code and the same library versions. You must also record: the Python and package versions, a hash or version of the data files, the parameter file, operating-system floating-point differences (usually negligible), and the non-determinism of parallel computation. In practice, use a requirements file plus a run log stating the seed, the parameters, and the output paths. Being able to re-run on the spot at the defence and obtain the same figures is the most powerful proof of credibility a capstone can offer.

## 詳解 7 資料洩漏與標準化順序

若先用全部資料算平均與標準差做標準化、再切分訓練／測試，
測試集的分布資訊已洩漏進訓練流程，準確率被高估。
正確順序：先切分，只用訓練集估計標準化參數，再套用到測試集。
訊號處理同理：濾波器設計或門檻調校若看過測試段標籤，
就是洩漏。交叉驗證的每一折內部都要重做前處理參數估計。

If the mean and standard deviation are computed from all the data for standardisation first, and the data are only then split into training and test sets, distributional information from the test set has already leaked into the training pipeline, and accuracy is overestimated. The correct order is: split first, estimate the standardisation parameters using only the training set, then apply them to the test set. The same holds in signal processing: if filter design or threshold tuning has seen the labels of the test segment, that is leakage. Within every fold of cross-validation, preprocessing parameter estimation must be redone.

## 詳解 8 樣本數與效應量的互動

p 值約隨效應量乘以 √n 變化：n 翻倍（√n 增 41%）而效應減半，
檢定統計量約變為原來的 0.71 倍，p 值反而變大。
但臨床意義只看效應量本身：模量差由 30 MPa 變 15 MPa，
即使 p 仍顯著，價值已減半。反之小樣本大效應（d = 1.0、n = 6）
p ≈ 0.11 不顯著，卻是最值得追加經費的方向。
結論句型：報告 d 與信賴區間，再補 p，不要只寫顯著／不顯著。

The p-value varies roughly with the effect size multiplied by √n: if n doubles (√n increases by 41%) while the effect halves, the test statistic becomes about 0.71 times its original value, and the p-value instead grows larger. But clinical significance depends only on the effect size itself: if the modulus difference changes from 30 MPa to 15 MPa, even if p remains significant, the value has halved. Conversely, a large effect with a small sample (d = 1.0, n = 6) gives p ≈ 0.11, not significant, yet it is the direction most worth additional funding. Conclusion sentence pattern: report d and the confidence interval, then add p; do not write only significant / not significant.

## 詳解 9 模量與滲透率的雙目標圖

把 φ 從 0.5 掃到 0.85，模量 500 → 45 MPa 下滑，
滲透率由約 6.3×10⁻¹⁰ 升到 2.1×10⁻⁸ m²（約 33 倍）。
雙軸圖或正規化曲線交點附近即折衷區；再畫水平線標鬆質骨下限 100 MPa、
垂直線標設計點 0.70，安全區間一目了然。
進階做法是 Pareto 前緣：不存在另一設計同時更硬又更通透的點集合，
答辯時用它回應「為什麼選這個孔隙率」最有說服力。

Sweeping φ from 0.5 to 0.85, the modulus slides from 500 → 45 MPa while the permeability rises from about 6.3×10⁻¹⁰ to 2.1×10⁻⁸ m² (about 33-fold). The neighbourhood of the intersection of the dual-axis or normalised curves is the compromise region; adding a horizontal line marking the cancellous-bone lower limit of 100 MPa and a vertical line marking the design point 0.70 makes the safe interval clear at a glance. The advanced approach is the Pareto frontier: the set of points for which no other design is simultaneously stiffer and more permeable; using it at the defence to answer "why choose this porosity" is the most persuasive option.

## 詳解 10 與文獻差 30% 的診斷流程

先查單位與定義：孔徑用 μm 還是 m、模量是壓縮還是拉伸、孔隙率量測法。
再查參數：材料本體模量、幾何常數 C、邊界條件是否與文獻相同。
再做敏感度：把每個參數在其合理範圍內擾動，看輸出能否涵蓋文獻值。
三步都排除後仍差 30%，才考慮真差異，並在報告中提出可檢驗的解釋
（例如孔形狀由球形變橢球）。順序不可顛倒——先宣稱新發現、後查單位，
是 capstone 答辯最常見的自傷。

First check units and definitions: whether the pore size is in μm or m, whether the modulus is compressive or tensile, and how the porosity was measured. Next check the parameters: whether the bulk material modulus, the geometric constant C, and the boundary conditions match the literature. Next perform sensitivity analysis: perturb each parameter within its reasonable range and see whether the output can cover the literature value. Only if a 30% difference remains after all three steps are excluded should a genuine difference be considered, with a testable explanation proposed in the report (for example, the pore shape changing from spherical to ellipsoidal). The order must not be reversed — claiming a new discovery first and checking the units later is the most common self-inflicted wound in a capstone defence.

## 提交清單 Documentation Checklist

```mermaid
mindmap
  root((Week 23 交付))
    程式碼
      可直接運行
      函數有 docstring
      變數命名清楚
    結果
      圖表 300 dpi
      圖注含 n 與方法
      數字與報告一致
    簡報
      15 分鐘大綱
      敏感度圖
      驗證表
```

- [ ] Code runs without errors 程式無錯誤運行
  Code runs without errors — the code runs without errors.
- [ ] All functions documented 函數皆有 docstring 說明輸入輸出與單位
  All functions documented — every function has a docstring explaining its inputs, outputs, and units.
- [ ] Variables named clearly 變數命名清楚，避免單字母魔法數字
  Variables named clearly — variable names are clear, avoiding single-letter magic numbers.
- [ ] Figures saved at 300 dpi 圖表以 300 dpi 儲存且軸標籤含單位
  Figures saved at 300 dpi — figures are saved at 300 dpi and axis labels include units.
- [ ] Output clearly labeled 輸出有標籤，數字可追溯到圖表
  Output clearly labeled — the output is labelled, and the numbers can be traced back to the figures.
- [ ] Results match written report 結果與書面報告完全一致
  Results match written report — the results agree completely with the written report.
- [ ] Random seed and versions recorded 種子與套件版本已記錄
  Random seed and versions recorded — the seed and the package versions have been recorded.
- [ ] Sensitivity analysis included 附敏感度分析與安全區間
  Sensitivity analysis included — a sensitivity analysis and the safe interval are included.

## Submission Instructions 提交說明

1. **Code 程式碼**（`code/` 資料夾）：完整可運行實作、註解清楚、
   附 README 說明安裝與執行方式。
  **Code** (the `code/` folder): a complete, runnable implementation with clear comments, plus a README explaining how to install and run it.
2. **Preliminary Results 初步結果**（`deliverables/` 資料夾）：
   結果章節草稿、全部圖表與圖注、統計分析摘要（效應量加信賴區間）。
  **Preliminary Results** (the `deliverables/` folder): a draft results chapter, all figures with captions, and a statistical analysis summary (effect sizes plus confidence intervals).
3. **Presentation 簡報**（`deliverables/` 資料夾）：
   簡報草稿與 15 分鐘講稿大綱，含一張敏感度圖與一張驗證表。
  **Presentation** (the `deliverables/` folder): a draft presentation and an outline for a 15-minute talk, including one sensitivity figure and one validation table.

Submit all to the deliverables folder by Sunday midnight.
全部於週日午夜前提交至 deliverables 資料夾。

Submit all to the deliverables folder by Sunday midnight.

最後提醒：capstone sprint 的勝負不在程式行數，而在你能否用三句話說清
問題、方法與證據強度，並在被追問參數時拿出敏感度曲線。
把驗證做在前面，衝刺週的最後一晚才不會變成除錯馬拉松。

A final reminder: the capstone sprint is won or lost not on the number of lines of code, but on whether you can state the problem, the method, and the strength of the evidence clearly in three sentences, and produce a sensitivity curve when questioned about parameters. Do the validation up front, and the last night of sprint week will not turn into a debugging marathon.
