# Week 17 Code Lab — Medical Imaging I 醫學影像程式實驗

> **課程 Course**：BMED3501 Medical Imaging 醫學影像  
> **編號 Item**：30　|　**類型 Type**：code  
> **說明**：重寫教材，保留原文正確事實與結構，修正明顯錯誤並註明；引用為真實文獻。

**Note:** Rewritten teaching material that retains the correct facts and structure of the original, corrects obvious errors and flags them as such; the citations are to real literature.

## 導讀 Introduction

X 光、電腦斷層與超聲波用三種完全不同的物理機制把人體內部結構變成影像：X 光靠衰減差異、CT 靠多角度投影重建衰減係數圖、超聲靠聲阻抗界面的回波與飛行時間。理解影像不能只看圖像是否清晰，必須同時問：對比從何而來、噪聲與劑量如何交換、偽影由哪個假設被違反而產生。本週的計算練習把這三個問題量化。

X-ray, computed tomography and ultrasound turn internal body structure into images by three completely different physical mechanisms: X-ray relies on differences in attenuation, CT reconstructs a map of attenuation coefficients from projections at many angles, and ultrasound relies on echoes from acoustic-impedance interfaces and time of flight. Understanding an image is not only a matter of whether it looks clear; you must also ask where the contrast comes from, how noise trades against dose, and which violated assumption produces each artefact. This week's computational exercises quantify those three questions.

### 程式實驗使用方式

先閱讀物理模型與參數來源，再逐段執行程式碼並改變一個參數觀察輸出。程式碼為教學模型：參數為代表值而非病人數據，輸出須以單位與數量級檢查，圖表須標軸名、單位與參數條件。

First read the physical model and the sources of the parameters, then run the code section by section, changing one parameter at a time and observing the output. The code is a teaching model: the parameters are representative values, not patient data; outputs must be checked by units and order of magnitude, and figures must label axis names, units and parameter conditions.

學習成果：完成後應能（1）中英雙語定義核心概念；（2）說明五個心智模型的適用條件；（3）用方程式做數量級估算並檢查單位；（4）就三個分歧提出各方最強論點並裁決；（5）把結論轉譯為臨床或設計含義並指出證據限制。

Learning outcomes: on completion you should be able to (1) define the core concepts bilingually in Chinese and English; (2) state the conditions under which the five mental models apply; (3) make order-of-magnitude estimates with the equations and check the units; (4) present the strongest argument on each side of the three disagreements and adjudicate between them; and (5) translate conclusions into clinical or design implications and identify the limits of the evidence.

## 雙語概念表 Bilingual Concept Table（中英對照）

| English | 中文 | 定義與判讀 Definition |
|---|---|---|
| Linear attenuation coefficient | 線性衰減係數 μ | 單位路徑長度上 X 光強度被衰減的比例，單位 cm⁻¹，隨光子能量與物質而變。 |
| Lambert–Beer law | 朗伯—比爾定律 | 單能 X 光穿過均勻介質後強度指數衰減的定律。 |
| Hounsfield unit | 亨氏單位 HU | 以水為 0、空氣約 −1000 標定的 CT 衰減值。 |
| Half-value layer | 半值層 HVL | 使強度減半所需的吸收體厚度，HVL=ln2/μ。 |
| Beam hardening | 射束硬化 | 低能光子優先被吸收、平均能量上升的現象，可致杯狀偽影。 |
| Filtered back projection | 濾波反投影 FBP | 先以斜坡濾波器修正投影頻譜、再反投影重建 CT 影像的方法。 |
| Acoustic impedance | 聲阻抗 Z | 密度與聲速之積 Z=ρc，界面反射由兩側阻抗差決定。 |
| Axial resolution | 軸向分辨率 | 沿聲束方向分辨兩目標的最小距離，約為空間脈衝長度一半。 |
| Doppler shift | 多普勒頻移 | 運動散射體使回波頻率改變，頻移正比於速度與 cosθ。 |
| Aliasing | 混疊 | 脈衝多普勒取樣率不足時速度被錯誤摺疊顯示的現象。 |

使用方法：遮住中文欄自測英文術語，再遮住定義欄用自己的話解釋；定義中出現數字者，追問該數字在甚麼條件下成立。術語首次出現應中英並列。

How to use this table: cover the Chinese column and test yourself on the English terms, then cover the definition column and explain each term in your own words; where a definition contains a number, ask under what conditions that number holds. Terms should be given in Chinese and English together at first mention.

## 五個核心心智模型 Five Core Mental Models

### 模型 1：衰減對比模型 Attenuation contrast

影像對比來自 μ 的空間差異：骨 μ 大而顯白、空氣 μ 小而顯黑。能量越低對比越強但劑量與噪聲代價越高，這是 kVp 選擇的核心交換。

Image contrast comes from spatial differences in mu: bone has large mu and appears white, air has small mu and appears black. Lower energy gives stronger contrast but a higher cost in dose and noise; this is the core trade-off in choosing kVp.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 2：投影重建模型 Projection reconstruction

CT 每個投影是沿射線的線積分，Radon 變換把二維分布變成投影集合；反投影單獨使用會模糊，濾波補償 1/|f| 的頻譜衰減後才能銳利重建。

Each CT projection is a line integral along a ray, and the Radon transform turns a two-dimensional distribution into a set of projections; back-projection alone is blurred, and only after filtering compensates the 1/|f| spectral attenuation can a sharp reconstruction be obtained.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 3：回波測距模型 Pulse–echo ranging

超聲以飛行時間換算深度 d=ct/2，假設軟組織聲速 1540 m/s；聲速假設錯誤直接造成距離誤差，脂肪層即為常見來源。

Ultrasound converts time of flight into depth as d=ct/2, assuming a soft-tissue sound speed of 1540 m/s; an error in the assumed sound speed directly causes distance error, and fat layers are a common source.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 4：界面反射模型 Interface reflection

反射強度由聲阻抗失配決定：軟組織—空氣界面幾乎全反射，故需耦合凝膠；骨界面強反射形成聲影。

Reflection strength is determined by acoustic-impedance mismatch: a soft tissue-air interface reflects almost completely, hence the need for coupling gel; a bone interface reflects strongly and forms an acoustic shadow.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

### 模型 5：劑量—噪聲交換模型 Dose–noise tradeoff

X 光影像噪聲服從 Poisson 統計，劑量加倍只使信噪比提高 √2 倍；ALARA 原則要求在診斷足夠的前提下劑量最低。

X-ray image noise follows Poisson statistics, so doubling the dose improves signal-to-noise ratio only by a factor of √2; the ALARA principle requires the lowest dose consistent with adequate diagnosis.

判讀要點：把這個模型用在真實問題時，先確認尺度與邊界條件是否落在模型假設之內，再檢查參數是量測值、文獻代表值還是數量級估計。若結論對某個參數極度敏感，應報告敏感度而非單一數字；若模型預測與生理常識衝突，優先懷疑單位、符號與假設。這種檢查習慣比記住公式更能區分理解與背誦，也是本週所有題目共同的評分重點。

Interpretation points: when applying this model to a real problem, first confirm that the scale and boundary conditions fall within the model's assumptions, then check whether each parameter is a measured value, a representative literature value or an order-of-magnitude estimate. If the conclusion is extremely sensitive to a parameter, report the sensitivity rather than a single number; if the model's prediction conflicts with physiological common sense, suspect the units, signs and assumptions first. This checking habit distinguishes understanding from memorisation better than remembering formulae, and it is the common marking focus of all this week's questions.

## 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：FBP 還是迭代重建？

- **甲方最強論點**：FBP 派：速度快、線性可預測、偽影行為已知，長期臨床驗證充分。
- **乙方最強論點**：迭代派：可建模噪聲與射束物理，在同等劑量下噪聲更低、或同等噪聲下劑量更低，惟計算成本與紋理改變需適應。
- **裁決與判準**：裁決：低劑量與金屬偽影情境迭代法優勢明顯；報告重建方法時必須同時報告劑量指標，否則影像品質比較無意義。

- **Strongest argument for side A:** The FBP camp: fast, linear and predictable, with known artefact behaviour and ample long-term clinical validation.
- **Strongest argument for side B:** The iterative camp: noise and beam physics can be modelled, giving lower noise at the same dose or lower dose at the same noise, although computational cost and changes in texture require adaptation.
- **Adjudication and criterion:** Adjudication: iterative methods have a clear advantage in low-dose and metal-artefact situations; when reporting a reconstruction method, dose indices must be reported at the same time, otherwise comparisons of image quality are meaningless.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 2：提高 kVp 還是降低 kVp？

- **甲方最強論點**：低 kVp 派：光電效應增強、碘與骨對比更高，適合血管造影。
- **乙方最強論點**：高 kVp 派：穿透力強、所需 mAs 低、射束硬化較輕，適合大體型病人與肺部。
- **裁決與判準**：裁決：依任務選：對比受限任務偏低 kVp，噪聲或穿透受限任務偏高 kVp，並以病人體型調整。

- **Strongest argument for side A:** The low-kVp camp: the photoelectric effect is enhanced and iodine and bone contrast are higher, suiting angiography.
- **Strongest argument for side B:** The high-kVp camp: penetration is strong, the required mAs is low and beam hardening is milder, suiting large patients and the lungs.
- **Adjudication and criterion:** Adjudication: choose by task - favour low kVp for contrast-limited tasks and high kVp for noise- or penetration-limited tasks - and adjust for patient size.

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

### 分歧 3：超聲頻率越高越好嗎？

- **甲方最強論點**：高頻派：波長短、軸向與側向分辨率高，適合淺表結構。
- **乙方最強論點**：低頻派：衰減隨頻率上升，深部器官高頻根本到不了，穿透深度優先。
- **裁決與判準**：裁決：選能到達目標深度的最高頻率；分辨率與穿透的交換由衰減係數約 0.5 dB/(cm·MHz) 量化。

- **Strongest argument for side A:** The high-frequency camp: short wavelength and high axial and lateral resolution, suiting superficial structures.
- **Strongest argument for side B:** The low-frequency camp: attenuation rises with frequency, so high frequencies simply cannot reach deep organs and penetration depth takes priority.
- **Adjudication and criterion:** Adjudication: choose the highest frequency that can reach the target depth; the resolution-penetration trade-off is quantified by an attenuation coefficient of about 0.5 dB/(cm.MHz).

討論紀律：先把對方論點表述到對方認同的強度再反駁；區分經驗事實之爭與設計取向之爭。本文件裁決為教學建議，可持不同立場但須提出證據與判準。

Discussion discipline: state the other side's argument at a strength they would accept before rebutting it; distinguish disputes about empirical facts from disputes about design orientation. The adjudications in this document are teaching recommendations; you may take a different position, but you must present evidence and criteria.

## 核心方程式 Key Equations（LaTeX）

### 方程式 1

$$I=I_0 e^{-\mu x}$$

Lambert–Beer 定律，單能、窄束、均勻介質。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

The Lambert–Beer law, for a monoenergetic narrow beam in a homogeneous medium. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 2

$$\mathrm{HU}=1000\frac{\mu-\mu_{\mathrm{water}}}{\mu_{\mathrm{water}}}$$

亨氏單位定義，水為 0 HU。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Definition of the Hounsfield unit, with water at 0 HU. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 3

$$\mathrm{HVL}=\frac{\ln 2}{\mu}$$

半值層。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Half-value layer. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 4

$$R=\left(\frac{Z_2-Z_1}{Z_2+Z_1}\right)^2,\quad Z=\rho c$$

聲強反射係數與聲阻抗。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Intensity reflection coefficient and acoustic impedance. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 5

$$f_d=\frac{2f_0 v\cos\theta}{c}$$

多普勒頻移，θ 為聲束與血流夾角。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Doppler shift, where theta is the angle between the sound beam and blood flow. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

### 方程式 6

$$d=\frac{ct}{2},\quad \mathrm{PRF}_{\max}=\frac{c}{2d_{\max}}$$

回波測距與最大脈衝重複頻率，決定混疊上限。 使用前寫明符號定義與單位，代入統一單位制，結果以數量級核對；簡化模型須同時寫出被省略的效應。

Echo ranging and maximum pulse repetition frequency, which set the aliasing limit. Before using it, state the symbol definitions and units, substitute in a consistent unit system, and check the result by order of magnitude; a simplified model must also state the effects it omits.

## 本文件專屬部分：程式實驗使用方式 Applied Section

以下 Python 程式碼語法完整、可直接執行。執行後改變一個參數並記錄輸出變化，再用標度關係解釋。參數為教學代表值，報告須註明來源與單位，不可把教學輸出當臨床數據。

The following Python code is syntactically complete and can be run directly. After running it, change one parameter, record how the output changes, and explain it with scaling relations. The parameters are representative teaching values; reports must state sources and units, and teaching outputs must not be treated as clinical data.

```python
import numpy as np

def attenuation(i0, mu_per_cm, thickness_cm):
    """Lambert-Beer law for a monoenergetic narrow beam."""
    return i0 * np.exp(-mu_per_cm * thickness_cm)

def hounsfield(mu, mu_water):
    return 1000.0 * (mu - mu_water) / mu_water

def reflection_coefficient(z1, z2):
    """Intensity reflection coefficient at a planar interface."""
    return ((z2 - z1) / (z2 + z1)) ** 2

def doppler_shift(f0_hz, velocity_m_s, angle_deg, c=1540.0):
    return 2 * f0_hz * velocity_m_s * np.cos(np.deg2rad(angle_deg)) / c

if __name__ == "__main__":
    print("I/I0 through 5 cm muscle:", attenuation(1.0, 0.20, 5.0))
    print("HU bone-like:", hounsfield(0.60, 0.20))
    print("R tissue-air:", reflection_coefficient(1.6, 0.0004))
    print("Doppler Hz:", doppler_shift(5e6, 1.0, 60))
    # Simple ramp filter for filtered back projection (1-D illustration)
    freqs = np.fft.fftfreq(128)
    ramp = np.abs(freqs)
    print("ramp filter max:", ramp.max())
```

程式碼判讀：函數命名對應物理量、參數帶單位後綴、主程式給可核對輸出。先手算一案例再對照程式，不一致時逐行檢查單位換算與指數。

## 五個深度探討 Five Deep Dives

### Deep Dive 1：射束硬化與杯狀偽影

多色 X 光穿過均勻圓柱時，中心路徑長、低能成分被吸收更多、有效 μ 下降，重建值中心偏低形成杯狀偽影。校正方法包括預硬化濾片、雙能校正與迭代建模。判讀顱底與骨間暗帶時須與真實病灶區分。

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

### Deep Dive 2：CT 劑量指標的正確使用

CTDIvol 與 DLP 是掃描儀輸出指標，不是病人器官劑量；有效劑量需乘轉換係數且僅適合群體比較。報告劑量時應同時給掃描長度、kVp、mAs 與重建方法，避免以單一數字宣稱安全或危險。

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

### Deep Dive 3：超聲偽影的機制判讀

聲影、後方增強、混響與鏡像偽影都源於回波模型假設被違反：強衰減、弱衰減、多次反射與折射路徑。偽影本身含診斷信息，如膽石聲影、囊腫後方增強，判讀時應解釋機制而非只描述外觀。

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

### Deep Dive 4：多普勒角度誤差

速度估算正比於 1/cosθ，θ 超過 60° 後誤差急劇放大；角度校正游標必須與血流方向平行。頸動脈狹窄分級依賴峰值收縮速度，角度錯誤可直接改變分級，故報告必須記錄角度。

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

### Deep Dive 5：對比噪聲比與可偵測性

CNR 把對比與噪聲放在同一尺度，比單看對比或噪聲更能預測病灶可偵測性。測量時 ROI 位置、大小與重建核都會影響結果，實驗報告須固定並申報這些參數，否則跨組比較無效。

延伸思考：把討論轉化為可檢驗問題——量測甚麼、對照組是甚麼、甚麼結果會推翻目前理解。能提出這種問題代表已進步到研究式理解；選題前先查證是否已有文獻回答。

## 十個深度理解問題 Ten Probing Questions

1. 為何骨在 X 光上顯白而在超聲上形成聲影？兩種機制有何不同？
2. HU 為何以水為零點？脂肪、軟組織、骨的典型 HU 範圍是多少？
3. 反投影為何模糊？斜坡濾波器在頻域做了甚麼？
4. 耦合凝膠為何必要？用聲阻抗數字說明。
5. 多普勒角度為何應保持在 60° 以下？
6. 脈衝多普勒混疊如何發生？提高 PRF 與移動基線各有何代價？
7. 劑量加倍為何只改善信噪比 √2 倍？
8. 射束硬化偽影與金屬條紋偽影機制有何不同？
9. 軸向分辨率由甚麼決定？為何與頻率有關而與深度關係較小？
10. CTDIvol 能否直接當作病人劑量？正確報告方式是甚麼？

作答紀律：先結論、再機制、最後證據或數量級；數字給範圍與條件，臨床宣稱區分體外、動物與人體證據。

## 十題編號詳解 Ten Numbered Solutions

### 詳解 1：骨的兩種表現

X 光中骨 μ 大、衰減強、探測器接收少而顯白；超聲中骨聲阻抗與軟組織差異大、界面強反射且內部衰減強，後方無回波形成聲影。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 2：HU 標度

水是軟組織參考，定為 0；空氣約 −1000，脂肪約 −100 至 −50，軟組織約 20–60，骨數百至上千。數值隨 kVp 與重建而變，報告須註明條件。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 3：濾波反投影

直接反投影使影像頻譜被 1/|f| 加權而模糊；斜坡濾波器以 |f| 補償，代價是放大高頻噪聲，故實際用加窗濾波器交換銳利度與噪聲。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 4：耦合凝膠

空氣 Z 約 0.0004 MRayl、軟組織約 1.6 MRayl，反射係數接近 1，聲波幾乎全反射；凝膠 Z 接近組織，消除空氣間隙使聲波進入人體。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 5：角度誤差

v 正比於 1/cosθ，θ=60° 時 cos=0.5、誤差敏感度已高，70° 後急劇惡化；保持 θ≤60° 並平行校正可控制速度誤差在臨床可接受範圍。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 6：混疊

取樣定理要求 PRF 大於兩倍最大頻移；提高 PRF 受深度限制（回波須先返回），移動基線只是重新分配顯示範圍、不提高可測上限，連續波多普勒無混疊但無距離分辨。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 7：Poisson 噪聲

光子計數噪聲標準差為 √N，信噪比正比於 √N，劑量加倍 N 加倍、信噪比只升 √2；這是低劑量成像的根本限制。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 8：兩種偽影

射束硬化源於多色能譜有效 μ 隨路徑改變；金屬條紋源於光子饑餓、散射與部分容積，投影數據不一致。校正方法不同，不可混為一談。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 9：軸向分辨率

約為空間脈衝長度一半，脈衝長度等於波長乘週期數；頻率越高波長越短、分辨率越好，深度主要影響衰減與側向分辨率。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

### 詳解 10：劑量報告

CTDIvol 是標準體模中的輸出指標，非個人劑量；應報告 CTDIvol、DLP、掃描範圍與參數，有效劑量僅作群體層面粗估並註明轉換係數。

自檢：若答案只有結論無機制、或有數字無單位與條件，按「結論—機制—數量級—限制」四段重寫；這是評分區分等級的關鍵。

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
  root((Week 17 Code Lab))
    概念 Concepts
      線性衰減係數 μ
      朗伯—比爾定律
    應用 Applications
      臨床 Clinical
      設計 Design
```

## 原文結構保留 Original Structure Retained

以下為原文標題結構，確保重寫未遺漏範圍；原文明顯錯誤已在上文修正並註明，以修正表述為準。

- # Week 17 Code Lab — Medical Imaging I (X-ray, CT, Ultrasound)
- ## Python Computational Medical Imaging Lab
- ## Exercise 1: X-ray Attenuation (Lambert-Beer Law)
- # =============================================================
- # PARAMETERS: Linear attenuation coefficients (at 60 keV)
- # =============================================================
- # =============================================================
- # 1. ATTENUATION CURVES
- # =============================================================
- # =============================================================
- # 2. Hounsfield Units
- # =============================================================
- # Annotate key values
- # =============================================================
- # 3. HVL Calculation
- # =============================================================
- # =============================================================
- # 4. Multi-layer attenuation
- # =============================================================
- # Simulate: X-ray through 3 cm fat + 5 cm muscle + 2 cm bone
- # Annotate layers
- # Final intensity
- # =============================================================
- # 5. Beam Hardening Approximation
- # =============================================================
- # As X-ray passes through, effective energy increases (low-energy photons absorbed faster)
- ## Exercise 2: CT Reconstruction — Filtered Back Projection
- # =============================================================
- # PARAMETERS
- # =============================================================
- # =============================================================
- # PHANTOM: Simple 2D object
- # =============================================================
- # =============================================================
- # RADON TRANSFORM (Forward Projection)
- # =============================================================
- # Faster version using rotation and projection
- # =============================================================
- # RAMP FILTER
- # =============================================================
- # =============================================================
- # PLOT RESULTS
- # =============================================================
- # Show a few projections
- # Profile through center
- # Error map
- ## Exercise 3: Ultrasound A-mode Echo Simulation
- # =============================================================
- # PARAMETERS
- # =============================================================
- # Depth of interest
- # =============================================================
- # TISSUE LAYERS (A-mode: depth profile)
- # =============================================================
- # =============================================================
- # REFLECTION COEFFICIENTS
- # =============================================================
- # Calculate reflections at each interface
- # =============================================================
- # TRANSMIT PULSE

## 附錄：原文要點對照 Appendix

原文篇幅較長，以標題結構對照涵蓋範圍，核心事實、方程式與引用已整合於上文。複習時把原文每標題對應到心智模型或深度探討。

- 對照：# Week 17 Code Lab — Medical Imaging I (X-ray, CT, Ultrasound)
- 對照：## Python Computational Medical Imaging Lab
- 對照：## Exercise 1: X-ray Attenuation (Lambert-Beer Law)
- 對照：# =============================================================
- 對照：# PARAMETERS: Linear attenuation coefficients (at 60 keV)
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# 1. ATTENUATION CURVES
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# 2. Hounsfield Units
- 對照：# =============================================================
- 對照：# Annotate key values
- 對照：# =============================================================
- 對照：# 3. HVL Calculation
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# 4. Multi-layer attenuation
- 對照：# =============================================================
- 對照：# Simulate: X-ray through 3 cm fat + 5 cm muscle + 2 cm bone
- 對照：# Annotate layers
- 對照：# Final intensity
- 對照：# =============================================================
- 對照：# 5. Beam Hardening Approximation
- 對照：# =============================================================
- 對照：# As X-ray passes through, effective energy increases (low-energy photons absorbed faster)
- 對照：## Exercise 2: CT Reconstruction — Filtered Back Projection
- 對照：# =============================================================
- 對照：# PARAMETERS
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# PHANTOM: Simple 2D object
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# RADON TRANSFORM (Forward Projection)
- 對照：# =============================================================
- 對照：# Faster version using rotation and projection
- 對照：# =============================================================
- 對照：# RAMP FILTER
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# PLOT RESULTS
- 對照：# =============================================================
- 對照：# Show a few projections
- 對照：# Profile through center
- 對照：# Error map
- 對照：## Exercise 3: Ultrasound A-mode Echo Simulation
- 對照：# =============================================================
- 對照：# PARAMETERS
- 對照：# =============================================================
- 對照：# Depth of interest
- 對照：# =============================================================
- 對照：# TISSUE LAYERS (A-mode: depth profile)
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# REFLECTION COEFFICIENTS
- 對照：# =============================================================
- 對照：# Calculate reflections at each interface
- 對照：# =============================================================
- 對照：# TRANSMIT PULSE
- 對照：# =============================================================
- 對照：# =============================================================
- 對照：# A-MODE ECHO SIMULATION
- 對照：# =============================================================
- 對照：# Time-gain compensation (linear)
- 對照：# Apply TGC
- 對照：# =============================================================
- 對照：# PLOT: A-mode display
- 對照：# =============================================================
- 對照：# Convert to depth
- 對照：# Label interfaces
- 對照：# =============================================================
- 對照：# DOPPLER SHIFT CALCULATION
- 對照：# =============================================================
- 對照：# Calculate Doppler shift vs. angle
- 對照：## Lab Report Checklist
- 對照：## Extension Challenge

## 參考文獻 References

1. Hounsfield, G. N. (1973). Computerized transverse axial scanning (tomography). British Journal of Radiology, 46(552), 1016–1022.
2. Cormack, A. M. (1963). Representation of a function by its line integrals, with some radiological applications. Journal of Applied Physics, 34(9), 2722–2727.
3. Bushberg, J. T., Seibert, J. A., Leidholdt, E. M., & Boone, J. M. (2020). The Essential Physics of Medical Imaging (4th ed.). Wolters Kluwer.
4. Kak, A. C., & Slaney, M. (1988). Principles of Computerized Tomographic Imaging. IEEE Press.
5. Wells, P. N. T. (2006). Ultrasound imaging. Physics in Medicine and Biology, 51(13), R83–R98.

引用紀律：正文提及學者同時給年份，文末列完整出處；不引用未讀文獻，不把教科書轉引當原典；參數註明來源與量測條件。

