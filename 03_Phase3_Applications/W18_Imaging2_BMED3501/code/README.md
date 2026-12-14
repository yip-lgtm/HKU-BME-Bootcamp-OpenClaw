# Week 18 Code Lab — Medical Imaging II (MRI, Nuclear & Optical Imaging)

## BMED3501 Python Computational Medical Imaging Lab 醫學影像運算實驗

> **Dependencies 依賴套件**：`numpy`, `scipy`, `matplotlib`, `pandas`
> **Dependencies**: `numpy`, `scipy`, `matplotlib`, `pandas`
> **Estimated time 預計時間**：3–4 hours
> **Estimated time**: 3–4 hours
> **Learning goal 學習目標**：Simulate MRI Bloch relaxation 磁共振布洛赫弛豫、PET SUV calculation 正電子發射斷層標準攝取值計算、OCT depth profiling 光學相干斷層深度剖面，並學會檢查單位、衰變校正與解析度公式。
> **Learning goal**: Simulate MRI Bloch relaxation, PET SUV calculation, and OCT depth profiling, and learn to check units, decay correction, and resolution formulas.

本週不是把三種影像硬拼在一起，而是比較三種「把不可見的生理量變成可量測訊號」的方法。MRI 量測的是氫核磁化向量在射頻脈衝後的弛豫；PET 量測的是放射性示蹤劑衰變產生的 511 keV 湮滅光子對；OCT 量測的是低相干光在不同深度反射後形成的干涉。程式碼的任務，是把這些物理模型寫成可檢查、可改參數、可驗算單位的模擬，而不是只畫出漂亮曲線。讀完本 lab，你應能解釋為何脂肪在 T1-weighted 影像亮、腦脊液在 T2-weighted 影像亮、FDG SUV 必須校正注射至掃描時間、以及 OCT 軸向解析度由光源頻寬而非聚焦決定。

This week is not about forcing three imaging modalities together, but about comparing three ways of turning an invisible physiological quantity into a measurable signal. MRI measures the relaxation of the hydrogen nuclear magnetization vector after a radiofrequency pulse; PET measures pairs of 511 keV annihilation photons produced by the decay of a radioactive tracer; OCT measures interference formed after low-coherence light is reflected from different depths. The task of the code is to write these physical models as simulations whose parameters can be changed and whose units can be checked, rather than merely drawing attractive curves. After completing this lab, you should be able to explain why fat is bright in T1-weighted images, why cerebrospinal fluid is bright in T2-weighted images, why FDG SUV must be corrected for the time from injection to scanning, and why OCT axial resolution is determined by the source bandwidth rather than by focusing.

## 中英對照術語表 Terminology

| English | 中文 | 本週意義 |
|---|---|---|
| longitudinal relaxation | 縱向弛豫 | 磁化沿主磁場方向恢復，時間常數 T1 |
| transverse relaxation | 橫向弛豫 | 橫向磁化因失相而衰減，時間常數 T2 |
| spin echo | 自旋回波 | 90° 脈衝後以 180° 脈衝重聚焦靜態失相 |
| repetition time, TR | 重複時間 | 相鄰激發脈衝之間的時間 |
| echo time, TE | 回波時間 | 激發至回波中心取樣的時間 |
| standardized uptake value, SUV | 標準攝取值 | 組織活度濃度除以全身體平均活度濃度 |
| time-activity curve, TAC | 時間—活度曲線 | 某組織活度隨注射後時間的變化 |
| decay correction | 衰變校正 | 把量測活度換算回同一參考時刻 |
| low-coherence interferometry | 低相干干涉量測 | 只在光程差小於相干長度時產生強干涉 |
| A-scan | A 型掃描 | 沿單一光束方向的深度反射剖面 |
| axial resolution | 軸向解析度 | 沿光束方向可分辨的最小深度間距 |
| time of flight, TOF | 飛行時間 | 由兩光子到達時間差定位湮滅位置 |

## Lab 路線圖與安全邊界

三個 exercise 共用同一套科學寫作紀律：先寫物理量與單位，再寫函數，最後才畫圖。MRI 的時間用 ms、PET 的活度用 kBq/mL 與 MBq、OCT 的波長用 nm 或 m；若單位沒有在函數介面寫清楚，圖形再平滑也可能是錯的。以下程式是教學模擬，不可直接用於臨床診斷；病人資料、注射劑量與掃描參數在真實環境必須由合資格人員核對。

The three exercises share the same discipline of scientific writing: first state the physical quantities and units, then write the functions, and only then plot the figures. MRI time is expressed in ms, PET activity in kBq/mL and MBq, and OCT wavelength in nm or m; if the units are not made clear in the function interface, a smooth-looking graph may still be wrong. The following programs are teaching simulations and must not be used directly for clinical diagnosis; in a real setting, patient data, injected dose, and scan parameters must be checked by qualified personnel.

```mermaid
flowchart TD
    A[物理模型] --> B[寫出方程與單位]
    B --> C[Python 函數]
    C --> D[參數掃描]
    D --> E[圖形與數值檢查]
    E --> F[臨床意義與限制]
```

## 5 個核心心智模型

### 模型 1：磁化向量是會弛豫的集體量 — Bloch 1946

Felix Bloch 以宏觀磁化向量 **M** 描述大量核自旋的平均行為。機制上，射頻脈衝把平衡磁化由 z 軸翻向 xy 平面；之後縱向分量以 T1 恢復，橫向分量以 T2 衰減。BME 應用是組織對比設計：在 1.5 T，脂肪 T1 約 250 ms、腦脊液 CSF 約 3000 ms，所以短 TR 時脂肪恢復較多而較亮。具體數字：TR = 500 ms 時，脂肪恢復比例約 $1-e^{-2}=0.865$，CSF 只有 $1-e^{-500/3000}=0.154$，差距約 5.6 倍，尚未計質子密度與 T2 衰減。

Felix Bloch described the average behaviour of a large number of nuclear spins using the macroscopic magnetization vector **M**. Mechanistically, a radiofrequency pulse tips the equilibrium magnetization from the z axis toward the xy plane; afterwards, the longitudinal component recovers with time constant T1 and the transverse component decays with T2. The BME application is tissue-contrast design: at 1.5 T, the T1 of fat is about 250 ms and that of cerebrospinal fluid (CSF) is about 3000 ms, so at short TR fat recovers more and appears brighter. In concrete numbers, at TR = 500 ms the recovered fraction for fat is about $1-e^{-2}=0.865$, whereas CSF reaches only $1-e^{-500/3000}=0.154$, a difference of about 5.6-fold, before proton density and T2 decay are even taken into account.

### 模型 2：空間編碼把頻率與相位變成位置 — Lauterbur 1973

Paul Lauterbur 提出以梯度磁場令不同位置的核具有不同 Larmor 頻率，Peter Mansfield 1977 進一步發展快速成像與回波平面概念。機制是 k-space 採樣：梯度在時間上的積分決定 k 座標，影像是 k-space 訊號的逆傅立葉變換。BME 應用包括腦部、膝關節與心臟 MRI；1.5 T 的質子 Larmor 頻率約 63.9 MHz，3 T 約 127.7 MHz。梯度越強或採樣越久，k-space 覆蓋越廣，空間解析度通常越好，但掃描時間、渦電流與周邊神經刺激也會上升。

Paul Lauterbur proposed using gradient magnetic fields so that nuclei at different positions have different Larmor frequencies, and Peter Mansfield in 1977 further developed fast imaging and the echo-planar concept. The mechanism is k-space sampling: the integral of the gradient over time determines the k coordinates, and the image is the inverse Fourier transform of the k-space signal. BME applications include brain, knee, and cardiac MRI; the proton Larmor frequency is about 63.9 MHz at 1.5 T and about 127.7 MHz at 3 T. Stronger gradients or longer sampling generally give broader k-space coverage and better spatial resolution, but scan time, eddy currents, and peripheral nerve stimulation also increase.

### 模型 3：PET 影像是示蹤劑動力學的地圖 — Phelps 1975

Michael Phelps 等人推動 PET 把正電子湮滅定位與示蹤劑生理結合。機制上，$^{18}$F-FDG 被葡萄糖轉運蛋白帶入細胞並磷酸化後滯留，因此腫瘤、發炎與腦組織可呈高攝取。BME 應用是腫瘤分期與療效評估；注射 370 MBq、體重 70 kg 時，全身平均濃度若均勻分佈為 $370000/70000=5.29$ kBq/g，組織濃度 26.4 kBq/mL 對應 SUV 約 5.0。SUV 不是「癌症分數」，而是正規化濃度。

Michael Phelps and colleagues advanced PET by combining positron annihilation localization with tracer physiology. Mechanistically, $^{18}$F-FDG is carried into cells by glucose transporters and becomes trapped after phosphorylation, so tumours, inflammation, and brain tissue can show high uptake. The BME application is tumour staging and treatment-response assessment; with an injected activity of 370 MBq and a body weight of 70 kg, the whole-body mean concentration if uniformly distributed would be $370000/70000=5.29$ kBq/g, and a tissue concentration of 26.4 kBq/mL corresponds to an SUV of about 5.0. SUV is not a “cancer score”, but a normalized concentration.

### 模型 4：不可逆滯留可用圖形法估計淨流入 — Sokoloff 1977 與 Patlak 1983

Louis Sokoloff 建立 FDG 去氧葡萄糖模型，Clifford Patlak 提出 Patlak graphical analysis。機制是把血漿輸入函數與組織時間—活度曲線連起來；若示蹤劑近似不可逆滯留，後期 Patlak 圖斜率 $K_i$ 代表淨流入常數。BME 應用是藥物開發與腦代謝量化：單一 60 分鐘 SUV 方便臨床流程，動態 PET 加動脈或影像衍生輸入函數則更接近生理速率，但成本與噪聲更高。典型 FDG 掃描在注射後約 60 分鐘開始，是對比、衰變與病人流程之間的折衷。

Louis Sokoloff established the FDG deoxyglucose model, and Clifford Patlak proposed Patlak graphical analysis. The mechanism links the plasma input function with the tissue time–activity curve; if the tracer is approximately irreversibly trapped, the slope $K_i$ of the late Patlak plot represents the net influx constant. The BME application is drug development and quantification of brain metabolism: a single 60-minute SUV is convenient for clinical workflow, whereas dynamic PET with an arterial or image-derived input function comes closer to a physiological rate, but at higher cost and noise. A typical FDG scan beginning about 60 minutes after injection is a compromise among contrast, decay, and patient workflow.

### 模型 5：低相干干涉用光程差選深度 — Huang 1991

David Huang 等人在 1991 年發表 OCT，核心是以寬頻光源的短相干長度作深度門控。機制上，參考臂與樣本臂光程接近時才有強干涉；掃描參考鏡或分析光譜，即可得到 A-scan。BME 應用以眼科視網膜、冠狀動脈與皮膚為主。中心波長 1300 nm、頻寬 100 nm、組織折射率 1.44 時，軸向解析度約 5.2 μm，足以分辨約 50–100 μm 的視網膜層，但穿透深度通常只有約 1–3 mm。

David Huang and colleagues published OCT in 1991; its core idea is to use the short coherence length of a broadband source for depth gating. Mechanistically, strong interference occurs only when the optical path lengths of the reference arm and sample arm are close; scanning the reference mirror or analysing the spectrum then yields an A-scan. BME applications are mainly in retinal ophthalmology, coronary arteries, and skin. With a centre wavelength of 1300 nm, a bandwidth of 100 nm, and a tissue refractive index of 1.44, the axial resolution is about 5.2 μm, sufficient to resolve retinal layers of about 50–100 μm, although the penetration depth is usually only about 1–3 mm.

```mermaid
mindmap
  root((W18 Imaging II))
    MRI
      T1 recovery
      T2 decay
      Spin echo
    PET
      FDG uptake
      SUV
      Decay correction
    OCT
      Interferometry
      A-scan
      Axial resolution
```

## 3 個根本分歧

### 分歧 1：臨床 PET 應以 SUV 為主，還是以完整動力學模型為主？

SUV 派的最強論點是可操作性：一次靜態掃描、一個 ROI、一個數字，便於跨時間比較與腫瘤療效判讀。動力學派的最強論點是生理正確性：SUV 受血糖、注射後時間、體重或瘦體重正規化、部分容積效應與重建參數影響，不能等同葡萄糖代謝率。含意是：常規臨床可用 SUVmax、SUVpeak 或 SUL，但研究若宣稱「代謝率改變」，應報告攝取時間、血糖、劑量、重建與正規化方法，必要時用 Patlak $K_i$ 驗證。

The strongest argument of the SUV camp is operability: one static scan, one ROI, and one number make comparison over time and judgement of tumour response convenient. The strongest argument of the kinetic-modelling camp is physiological correctness: SUV is affected by blood glucose, time after injection, normalization by body weight or lean body mass, partial-volume effects, and reconstruction parameters, and cannot be equated with the glucose metabolic rate. The implication is that routine clinical practice may use SUVmax, SUVpeak, or SUL, but if a study claims that the “metabolic rate has changed”, it should report uptake time, blood glucose, dose, reconstruction, and normalization method, and verify with Patlak $K_i$ when necessary.

### 分歧 2：MRI 應追求更高場強，還是更聰明的序列與重建？

高場派指出訊噪比隨場強上升，7 T 可看更細的皮質層與小血管。序列派反駁：T1 隨場強改變、磁敏感偽影與比吸收率 SAR 更難控制，臨床價值未必線性增加；壓縮感知、平行成像與 AI 重建可在 1.5 T 或 3 T 縮短時間。含意是選場強不能只看 Tesla 數字，還要看目標組織、植入物安全、掃描時間與病人能否靜止完成檢查。

The high-field camp points out that signal-to-noise ratio rises with field strength, and that 7 T can reveal finer cortical layers and small vessels. The sequence camp replies that T1 changes with field strength, susceptibility artefacts and specific absorption rate (SAR) become harder to control, and clinical value does not necessarily increase linearly; compressed sensing, parallel imaging, and AI reconstruction can shorten scan time at 1.5 T or 3 T. The implication is that field strength cannot be chosen from the Tesla number alone; the target tissue, implant safety, scan time, and whether the patient can remain still to complete the examination must also be considered.

### 分歧 3：OCT 應追求更寬頻寬，還是更長波長與更深穿透？

寬頻派強調軸向解析度與頻寬成反比，200 nm 頻寬在 1300 nm 可把解析度推至約 2.6 μm。長波長派指出 1300 nm 散射較 850 nm 少、穿透較深，但水吸收與探測器成本上升，解析度公式中的 $\lambda_0^2$ 也令短波長較有利。含意是眼科常用約 840–880 nm 或掃頻 1050 nm，血管與組織 OCT 常用 1300 nm；最佳設計取決於要分辨的層厚與需要穿透的深度，而非單一規格最大化。

The broadband camp emphasizes that axial resolution is inversely proportional to bandwidth, and that a 200 nm bandwidth at 1300 nm can push the resolution to about 2.6 μm. The long-wavelength camp points out that scattering at 1300 nm is less than at 850 nm and penetration is deeper, but water absorption and detector cost increase, and the $\lambda_0^2$ term in the resolution formula also favours shorter wavelengths. The implication is that ophthalmology commonly uses about 840–880 nm or swept-source 1050 nm, whereas vascular and tissue OCT commonly uses 1300 nm; the best design depends on the layer thickness to be resolved and the depth that must be penetrated, rather than on maximizing a single specification.

## 10 個深度問題

1. 為何 T1 恢復與 T2 衰減是兩個不同過程，不能用同一條指數曲線描述所有 MRI 對比？
   1. Why are T1 recovery and T2 decay two different processes, such that a single exponential curve cannot describe all MRI contrast?
2. 自旋回波的 180° 脈衝能消除哪一種失相，又不能消除哪一種？
   2. Which kind of dephasing can the 180° pulse in a spin echo eliminate, and which kind can it not eliminate?
3. TR 與 TE 如何共同決定脂肪、灰質、白質與 CSF 的亮暗次序？
   3. How do TR and TE together determine the brightness ordering of fat, grey matter, white matter, and CSF?
4. SUV 公式中 MBq、kBq/mL 與 kg 若單位不一致，會造成多大的數量級錯誤？
   4. If the units of MBq, kBq/mL, and kg in the SUV formula are inconsistent, how large an order-of-magnitude error can result?
5. 為何 $^{18}$F-FDG 掃描延遲不只令計數變少，也可能改變腫瘤與背景的 SUV 比？
   5. Why does delaying an $^{18}$F-FDG scan not only reduce the counts, but also potentially change the tumour-to-background SUV ratio?
6. SUVmax、SUVmean 與 SUVpeak 各自對噪聲和 ROI 劃法有多敏感？
   6. How sensitive are SUVmax, SUVmean, and SUVpeak, respectively, to noise and to how the ROI is drawn?
7. PET 的空間解析度為何受正電子射程、光子非共線性與探測器尺寸共同限制？
   7. Why is PET spatial resolution jointly limited by positron range, photon non-collinearity, and detector size?
8. OCT 為何需要干涉量測，而不能只用普通相機量反射光強度來測深度？
   8. Why does OCT require interferometry, rather than simply using an ordinary camera to measure reflected-light intensity to determine depth?
9. OCT 頻寬加倍時軸向解析度如何改變？中心波長加倍又如何？
   9. When the OCT bandwidth doubles, how does the axial resolution change? What happens when the centre wavelength doubles?
10. 三種影像中，哪一種最適合回答「結構在哪裡」、哪一種回答「代謝有多活躍」、哪一種回答「微米級層狀結構如何」？理由與限制是什麼？
   10. Among the three modalities, which is most suitable for answering “where is the structure”, which for “how active is the metabolism”, and which for “what is the micrometre-scale layered structure”? What are the reasons and limitations?

## 核心方程與單位檢查

Bloch 方程的弛豫部分可寫成縱向與橫向兩個分量。$M_z$ 是縱向磁化，$M_0$ 是平衡磁化，$M_{xy}$ 是橫向磁化大小，$t$ 是脈衝後時間，T1 與 T2 的單位必須與 $t$ 相同。

The relaxation part of the Bloch equations can be written as longitudinal and transverse components. $M_z$ is the longitudinal magnetization, $M_0$ is the equilibrium magnetization, $M_{xy}$ is the magnitude of the transverse magnetization, $t$ is the time after the pulse, and the units of T1 and T2 must be the same as those of $t$.

$$
M_z(t)=M_0-\left(M_0-M_z(0)\right)e^{-t/T1},\qquad M_{xy}(t)=M_{xy}(0)e^{-t/T2}
$$

數值例子：90° 脈衝後 $M_z(0)=0$。脂肪 T1 = 250 ms，500 ms 後 $M_z/M_0=1-e^{-2}=0.865$；CSF T1 = 3000 ms，500 ms 後只有 0.154。灰質 T2 = 100 ms，TE = 80 ms 時橫向因子 $e^{-0.8}=0.449$；CSF T2 = 1500 ms，因子 $e^{-80/1500}=0.948$，所以長 TE 令 CSF 相對突出。

Numerical example: after a 90° pulse, $M_z(0)=0$. For fat with T1 = 250 ms, after 500 ms $M_z/M_0=1-e^{-2}=0.865$; for CSF with T1 = 3000 ms, after 500 ms it is only 0.154. For grey matter with T2 = 100 ms, at TE = 80 ms the transverse factor is $e^{-0.8}=0.449$; for CSF with T2 = 1500 ms, the factor is $e^{-80/1500}=0.948$, so a long TE makes CSF relatively prominent.

自旋回波的簡化訊號模型把質子密度 $\rho$、TR 恢復與 TE 衰減相乘。$S$ 是相對訊號，$k$ 吸收線圈靈敏度與增益；這是教學模型，忽略翻轉角不完美、流動、磁化轉移與多回波效應。

The simplified spin-echo signal model multiplies proton density $\rho$, TR recovery, and TE decay. $S$ is the relative signal and $k$ absorbs coil sensitivity and gain; this is a teaching model that ignores imperfect flip angles, flow, magnetization transfer, and multi-echo effects.

$$
S \approx k\rho\left(1-e^{-TR/T1}\right)e^{-TE/T2}
$$

數值例子：白質 $\rho=0.85$、T1 = 600 ms、T2 = 70 ms；T1-weighted 取 TR = 500 ms、TE = 20 ms，$S/k=0.85(1-e^{-0.833})e^{-0.286}=0.363$。CSF $\rho=1.0$、T1 = 3000 ms、T2 = 1500 ms，同參數 $S/k=0.152$，所以白質較亮。改為 TR = 3000 ms、TE = 80 ms，白質 $S/k=0.269$，CSF $S/k=0.599$，次序反轉。

Numerical example: white matter has $\rho=0.85$, T1 = 600 ms, and T2 = 70 ms; for T1-weighted imaging with TR = 500 ms and TE = 20 ms, $S/k=0.85(1-e^{-0.833})e^{-0.286}=0.363$. CSF has $\rho=1.0$, T1 = 3000 ms, and T2 = 1500 ms; with the same parameters, $S/k=0.152$, so white matter is brighter. Changing to TR = 3000 ms and TE = 80 ms gives white matter $S/k=0.269$ and CSF $S/k=0.599$, reversing the order.

SUV 的定義中，$C_{\text{tissue}}$ 是組織活度濃度，$D_{\text{inj}}$ 是注射活度，$W$ 是體重。若 $C$ 用 kBq/mL、近似組織密度 1 g/mL，$D$ 必須換成 kBq，$W$ 用 g，SUV 近似無因次。

In the definition of SUV, $C_{\text{tissue}}$ is the tissue activity concentration, $D_{\text{inj}}$ is the injected activity, and $W$ is body weight. If $C$ is in kBq/mL and tissue density is approximated as 1 g/mL, $D$ must be converted to kBq and $W$ expressed in g, so that SUV is approximately dimensionless.

$$
\mathrm{SUV}=\frac{C_{\text{tissue}}}{D_{\text{inj}}/W}
=\frac{C_{\text{tissue}}\;[\mathrm{kBq/mL}]\times W\;[\mathrm{g}]}{D_{\text{inj}}\;[\mathrm{MBq}]\times1000}
$$

數值例子：$C=26.4$ kBq/mL、$W=70000$ g、$D=370$ MBq，SUV $=26.4\times70000/370000=5.00$。若忘記 MBq 轉 kBq 的 1000 倍，結果會錯成 5000，這正是程式必須寫單位測試的原因。

Numerical example: with $C=26.4$ kBq/mL, $W=70000$ g, and $D=370$ MBq, SUV $=26.4\times70000/370000=5.00$. If the factor of 1000 for converting MBq to kBq is forgotten, the result becomes erroneously 5000, which is exactly why the program must include unit tests.

放射性衰變中，$A_0$ 是參考時刻活度，$T_{1/2}$ 是半衰期，$\Delta t$ 是經過時間。$^{18}$F 半衰期約 109.8 分鐘；60 分鐘後剩餘比例 $2^{-60/109.8}=0.685$。

In radioactive decay, $A_0$ is the activity at the reference time, $T_{1/2}$ is the half-life, and $\Delta t$ is the elapsed time. The half-life of $^{18}$F is about 109.8 minutes; after 60 minutes the remaining fraction is $2^{-60/109.8}=0.685$.

$$
A(\Delta t)=A_0\,2^{-\Delta t/T_{1/2}}=A_0 e^{-\lambda \Delta t},\qquad \lambda=\frac{\ln2}{T_{1/2}}
$$

OCT 軸向解析度中，$\lambda_0$ 是中心波長，$\Delta\lambda$ 是光源頻寬全寬半高，$n$ 是組織折射率，0.44 來自高斯光譜假設。頻寬越寬，解析度數值越小、分辨能力越好。

In OCT axial resolution, $\lambda_0$ is the centre wavelength, $\Delta\lambda$ is the full width at half maximum of the source bandwidth, $n$ is the tissue refractive index, and 0.44 comes from the Gaussian-spectrum assumption. The wider the bandwidth, the smaller the numerical resolution value and the better the resolving ability.

$$
\delta z \approx \frac{2\ln2}{\pi}\frac{\lambda_0^2}{n\Delta\lambda}
\approx 0.44\frac{\lambda_0^2}{n\Delta\lambda}
$$

數值例子：$\lambda_0=1300$ nm、$\Delta\lambda=100$ nm、$n=1.44$，$\delta z=0.44\times1300^2/(1.44\times100)$ nm $=5164$ nm $=5.16$ μm。頻寬 50 nm 時為 10.3 μm，200 nm 時為 2.58 μm。

Numerical example: with $\lambda_0=1300$ nm, $\Delta\lambda=100$ nm, and $n=1.44$, $\delta z=0.44\times1300^2/(1.44\times100)$ nm $=5164$ nm $=5.16$ μm. With a bandwidth of 50 nm it is 10.3 μm, and with 200 nm it is 2.58 μm.

OCT 干涉訊號中，$k=2\pi/\lambda$ 是波數，$R_r$ 與 $R_s$ 分別是參考臂與樣本反射率，$z$ 是樣本深度。交叉項的餘弦頻率編碼深度，對 $k$ 做傅立葉變換可還原深度剖面。

In the OCT interference signal, $k=2\pi/\lambda$ is the wavenumber, $R_r$ and $R_s$ are the reflectivities of the reference arm and the sample respectively, and $z$ is the sample depth. The cosine frequency of the cross term encodes depth, and Fourier transformation with respect to $k$ can recover the depth profile.

$$
I(k)\propto R_r+R_s+2\sqrt{R_rR_s}\cos(2nkz)
$$

PET 飛行時間增益中，$D$ 是物體直徑，$\Delta x$ 是 TOF 定位不確定度，$\Delta t$ 是兩光子到達時間差，$c$ 是光速。200 ps 時間解析度對應 $\Delta x=c\Delta t/2\approx3.0$ cm。

In PET time-of-flight gain, $D$ is the object diameter, $\Delta x$ is the TOF localization uncertainty, $\Delta t$ is the difference in arrival times of the two photons, and $c$ is the speed of light. A timing resolution of 200 ps corresponds to $\Delta x=c\Delta t/2\approx3.0$ cm.

$$
\Delta x=\frac{c\Delta t}{2},\qquad \mathrm{SNR\ gain}\approx\sqrt{\frac{D}{\Delta x}}
$$

## Exercise 1: MRI Bloch Equation Simulation 磁共振弛豫模擬

目標是畫 T1 恢復、T2 與 T2* 衰減、自旋回波包絡，以及 T1W/T2W 對比。原版把 gradient-echo 穩態公式用在所有情境，且質子密度沒有進入訊號；修訂版改用自旋回波教學模型並乘上 $\rho$，令學生能逐項檢查。T2* 用 $1/T2^*=1/T2+1/T2'$ 表示靜態場不均勻造成的額外失相；180° 脈衝可重聚焦靜態失相，但不能逆轉真正的 T2 隨機弛豫。

The goal is to plot T1 recovery, T2 and T2* decay, the spin-echo envelope, and T1W/T2W contrast. The original version applied the gradient-echo steady-state formula to every situation and did not include proton density in the signal; the revised version uses a spin-echo teaching model multiplied by $\rho$, allowing students to check each term. T2* is expressed as $1/T2^*=1/T2+1/T2'$ to represent the additional dephasing caused by static field inhomogeneity; a 180° pulse can refocus static dephasing, but cannot reverse true random T2 relaxation.

```python
import numpy as np
import matplotlib.pyplot as plt

# Tissue values at 1.5 T: T1/T2 in ms, rho relative proton density
tissues = {
    "CSF":          {"T1": 3000, "T2": 1500, "rho": 1.00},
    "Gray Matter":  {"T1": 950,  "T2": 100,  "rho": 0.95},
    "White Matter": {"T1": 600,  "T2": 70,   "rho": 0.85},
    "Muscle":       {"T1": 900,  "T2": 40,   "rho": 1.00},
    "Fat":          {"T1": 250,  "T2": 80,   "rho": 0.90},
}

def t1_recovery(t_ms, t1_ms, m0=1.0, m_init=0.0):
    return m0 - (m0 - m_init) * np.exp(-t_ms / t1_ms)

def t2_decay(t_ms, t2_ms, mxy0=1.0):
    return mxy0 * np.exp(-t_ms / t2_ms)

def spin_echo_signal(tr_ms, te_ms, t1_ms, t2_ms, rho):
    return rho * (1 - np.exp(-tr_ms / t1_ms)) * np.exp(-te_ms / t2_ms)

for name, p in tissues.items():
    s_t1w = spin_echo_signal(500, 20, p["T1"], p["T2"], p["rho"])
    s_t2w = spin_echo_signal(3000, 80, p["T1"], p["T2"], p["rho"])
    print(f"{name:13s} T1W={s_t1w:.3f}  T2W={s_t2w:.3f}")

t = np.linspace(0, 5000, 600)
fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))
for name, p in tissues.items():
    axes[0].plot(t, t1_recovery(t, p["T1"]), label=name)
    axes[1].plot(t[:200], t2_decay(t[:200], p["T2"]), label=name)
axes[0].set(xlabel="Time (ms)", ylabel="Mz / M0", title="T1 recovery")
axes[1].set(xlabel="Time (ms)", ylabel="Mxy / M0", title="T2 decay, first 1667 ms")
for ax in axes:
    ax.grid(alpha=0.3); ax.legend(fontsize=8)
plt.tight_layout(); plt.savefig("W18_mri_bloch.png", dpi=150)
```

程式解讀：`t1_recovery` 的初始值可改為反轉恢復序列的 $-M_0$；`spin_echo_signal` 把 TR、TE、T1、T2、$\rho$ 分開，方便做敏感度分析。學生應驗算脂肪 T1W 約 $0.90(1-e^{-2})e^{-0.25}=0.606$，CSF T2W 約 0.599，並解釋兩者亮的原因完全不同。延伸時可加入 T2*：若 T2 = 70 ms、T2' = 50 ms，則 $T2^*=(1/70+1/50)^{-1}=29.2$ ms，梯度回波衰減明顯快於自旋回波。

Code interpretation: the initial value in `t1_recovery` can be changed to $-M_0$ for an inversion-recovery sequence; `spin_echo_signal` separates TR, TE, T1, T2, and $\rho$, making sensitivity analysis convenient. Students should verify that fat T1W is about $0.90(1-e^{-2})e^{-0.25}=0.606$ and CSF T2W is about 0.599, and explain why the reasons for their brightness are completely different. As an extension, T2* can be added: if T2 = 70 ms and T2' = 50 ms, then $T2^*=(1/70+1/50)^{-1}=29.2$ ms, so gradient-echo decay is markedly faster than spin-echo decay.

```mermaid
sequenceDiagram
    participant RF as RF pulse
    participant Spin as Tissue spins
    participant ADC as Receiver
    RF->>Spin: 90 degree excitation
    Spin->>Spin: Dephase by T2 star
    RF->>Spin: 180 degree refocusing
    Spin->>ADC: Echo at TE
    ADC->>ADC: Sample k-space line
```

## Exercise 2: PET SUV Calculation and Kinetic Analysis 正電子影像量化

目標是正確計算 SUV、畫時間—活度曲線，並分辨物理衰變與生物清除。修訂重點有三：第一，MBq 轉 kBq 必須乘 1000；第二，$^{18}$F 半衰期用 109.8 分鐘、$^{11}$C 約 20.4 分鐘、$^{68}$Ga 約 67.7 分鐘；第三，SUV 門檻 2.5 只是教學參考，不能單獨診斷良惡性，發炎、棕色脂肪、肌肉用力與高血糖都可改變 FDG 分佈。

The goal is to calculate SUV correctly, plot time–activity curves, and distinguish physical decay from biological clearance. There are three key revisions: first, converting MBq to kBq must multiply by 1000; second, the half-life of $^{18}$F is 109.8 minutes, that of $^{11}$C is about 20.4 minutes, and that of $^{68}$Ga is about 67.7 minutes; third, an SUV threshold of 2.5 is only a teaching reference and cannot by itself diagnose benign versus malignant disease, because inflammation, brown fat, muscle exertion, and hyperglycaemia can all alter FDG distribution.

```python
import numpy as np
import matplotlib.pyplot as plt

TRACERS = {
    "18F-FDG": {"half_life_min": 109.8, "target": "glucose metabolism"},
    "11C-raclopride": {"half_life_min": 20.4, "target": "dopamine D2"},
    "68Ga-DOTATATE": {"half_life_min": 67.7, "target": "somatostatin receptor"},
}

def suv(c_kbq_ml, injected_mbq, weight_kg):
    """SUV with explicit units; tissue density assumed 1 g/mL."""
    return c_kbq_ml * (weight_kg * 1000) / (injected_mbq * 1000)

def decay_factor(dt_min, half_life_min):
    return 2 ** (-dt_min / half_life_min)

# Worked check: 26.4 kBq/mL, 370 MBq, 70 kg -> SUV 5.0
assert abs(suv(26.4, 370, 70) - 5.0) < 0.01
print("60 min 18F remaining:", round(decay_factor(60, 109.8), 3))

tumors = {
    "Patient 1 NSCLC": (18.5, 12.3, 45),
    "Patient 2 benign lung": (6.2, 4.8, 120),
    "Patient 3 breast": (8.1, 6.5, 22),
    "Patient 4 lymphoma": (22.0, 15.1, 8),
    "Patient 5 inflammatory": (2.8, 2.1, 60),
}
for name, (smax, smean, vol) in tumors.items():
    tlg = smean * vol  # total lesion glycolysis, teaching approximation
    print(f"{name:24s} SUVmax={smax:.1f} SUVmean={smean:.1f} TLG={tlg:.0f}")

t = np.linspace(0, 180, 300)
blood = 100 * np.exp(-0.030 * t)
tumor = 80 * (1 - np.exp(-0.045 * t)) * np.exp(-0.0015 * t)
muscle = 28 * (t / 35) * np.exp(1 - t / 35)
plt.figure(figsize=(8, 4.5))
plt.plot(t, blood, label="Blood pool")
plt.plot(t, tumor, label="Tumor")
plt.plot(t, muscle, label="Muscle")
plt.axvline(60, ls="--", color="gray", label="Typical scan start")
plt.xlabel("Minutes after injection"); plt.ylabel("Activity, arbitrary units")
plt.grid(alpha=0.3); plt.legend(); plt.tight_layout()
plt.savefig("W18_pet_suv.png", dpi=150)
```

程式解讀：`assert` 是單位守門員；若有人改錯 1000 倍，程式立即失敗。時間—活度曲線是示意模型，不應把任意單位當成病人活度。衰變校正的方向也要小心：掃描器通常把影像校正回注射時刻或掃描開始時刻，報告 SUV 時必須知道參考時刻；重複手動校正會把 SUV 人為放大。60 分鐘時校正倍率約 $1/0.685=1.46$，120 分鐘約 2.13。

Code interpretation: `assert` is the unit gatekeeper; if someone changes the factor of 1000 incorrectly, the program fails immediately. The time–activity curves are illustrative models, and their arbitrary units must not be treated as patient activity. The direction of decay correction also requires care: the scanner usually corrects the image back to the injection time or scan start time, and the reference time must be known when reporting SUV; repeating manual correction will artificially inflate SUV. At 60 minutes the correction factor is about $1/0.685=1.46$, and at 120 minutes about 2.13.

```mermaid
stateDiagram-v2
    [*] --> Injected
    Injected --> Uptake: FDG distribution
    Uptake --> Scan: about 60 min
    Scan --> Reconstruction: attenuation correction
    Reconstruction --> SUV: ROI analysis
    SUV --> Report: clinical context
    Report --> [*]
```

## Exercise 3: Optical Imaging — OCT Depth Profile 光學相干斷層

目標是由頻寬計算軸向解析度，並以高斯點擴散函數模擬多層組織 A-scan。原版有三個教學上重要的錯誤：標題把窄頻寬寫成較好、波長單位換算方向錯誤、以及深度重建公式不穩定。修訂版用直接模型：每一反射界面產生一個以該深度為中心、寬度由 $\delta z$ 決定的高斯峰；這清楚顯示解析度與層間距的關係。真實 spectral-domain OCT 則是先取得 $I(k)$，重採樣至均勻 k、去背景、加窗，再傅立葉變換。

The goal is to calculate axial resolution from bandwidth and to simulate a multilayer tissue A-scan using Gaussian point-spread functions. The original version had three pedagogically important errors: the title described narrow bandwidth as better, the wavelength unit conversion was in the wrong direction, and the depth-reconstruction formula was unstable. The revised version uses a direct model: each reflecting interface produces a Gaussian peak centred at that depth, with width determined by $\delta z$; this clearly shows the relationship between resolution and layer spacing. Real spectral-domain OCT first acquires $I(k)$, resamples it to uniform k, removes the background, applies a window, and then performs a Fourier transform.

```python
import numpy as np
import matplotlib.pyplot as plt

def axial_resolution_um(lambda0_nm=1300, bandwidth_nm=100, n=1.44):
    return 0.44 * lambda0_nm**2 / (n * bandwidth_nm) / 1000

for bw in (50, 100, 200):
    print(bw, "nm ->", round(axial_resolution_um(1300, bw), 2), "um")

# Reflecting interfaces: depth in mm, relative amplitude
interfaces = [
    ("Surface", 0.00, 1.00),
    ("Layer A", 0.35, 0.45),
    ("Layer B", 0.70, 0.65),
    ("Deep layer", 1.45, 0.35),
    ("Choroid side", 1.80, 0.50),
]

z_mm = np.linspace(0, 2.2, 2200)
for bw, style in [(50, "--"), (100, "-"), (200, ":")]:
    dz_um = axial_resolution_um(1300, bw)
    sigma_mm = (dz_um / 1000) / (2 * np.sqrt(2 * np.log(2)))
    ascan = np.zeros_like(z_mm)
    for _, z0, amp in interfaces:
        ascan += amp * np.exp(-((z_mm - z0) ** 2) / (2 * sigma_mm**2))
    plt.plot(z_mm, ascan, style, label=f"Bandwidth {bw} nm, dz={dz_um:.1f} um")

plt.xlabel("Depth in tissue (mm)")
plt.ylabel("A-scan amplitude, arbitrary units")
plt.title("OCT A-scan: broader bandwidth gives finer axial resolution")
plt.grid(alpha=0.3); plt.legend(); plt.tight_layout()
plt.savefig("W18_oct_imaging.png", dpi=150)
```

程式解讀：高斯峰的半高全寬就是 $\delta z$，所以 $\sigma=\delta z/(2\sqrt{2\ln2})$。若兩界面相距 8 μm，50 nm 頻寬的 10.3 μm 解析度會把它們糊成一峰，200 nm 的 2.58 μm 則可分開。橫向解析度不同，主要由聚焦光斑與數值孔徑決定；把軸向與橫向解析度混為一談，是 OCT 初學者最常見錯誤。組織散射與吸收還會令深層峰變弱，模擬若要更真實，可乘上 $\exp(-2\mu_t z)$ 的往返衰減。

Code interpretation: the full width at half maximum of the Gaussian peak is $\delta z$, so $\sigma=\delta z/(2\sqrt{2\ln2})$. If two interfaces are separated by 8 μm, the 10.3 μm resolution at 50 nm bandwidth will blur them into one peak, whereas the 2.58 μm resolution at 200 nm can separate them. Lateral resolution is different and is mainly determined by the focal spot and numerical aperture; confusing axial with lateral resolution is the most common beginner's error in OCT. Tissue scattering and absorption also weaken deeper peaks; for a more realistic simulation, a round-trip attenuation factor $\exp(-2\mu_t z)$ can be multiplied in.

```mermaid
graph LR
    Source[Broadband source] --> Splitter[Beam splitter]
    Splitter --> Reference[Reference arm]
    Splitter --> Sample[Sample arm]
    Reference --> Detector[Spectrometer]
    Sample --> Detector
    Detector --> FFT[Fourier transform]
    FFT --> Ascan[A-scan depth profile]
```

## 三種影像的工程比較

| 面向 | MRI | PET | OCT |
|---|---|---|---|
| 主要訊號 | 質子磁化弛豫 | 湮滅光子對 | 低相干干涉 |
| 典型解析度 | 約 0.5–2 mm | 約 4–6 mm | 軸向約 2–10 μm |
| 穿透或覆蓋 | 全身 | 全身 | 約 1–3 mm 深度 |
| 主要對比 | T1、T2、質子密度、擴散 | 示蹤劑攝取與代謝 | 反射率與層狀結構 |
| 主要風險或限制 | 磁場安全、時間長、噪聲 | 輻射劑量、示蹤劑供應 | 散射、穿透淺、運動偽影 |
| 本週程式輸出 | 弛豫與對比曲線 | SUV 與 TAC | A-scan 與解析度 |

```mermaid
classDiagram
    class ImagingModality {
        +signalSource
        +spatialResolution
        +contrastMechanism
        +simulate()
    }
    class MRI {
        +T1
        +T2
        +spinEcho()
    }
    class PET {
        +tracer
        +halfLife
        +calculateSUV()
    }
    class OCT {
        +centreWavelength
        +bandwidth
        +axialResolution()
    }
    ImagingModality <|-- MRI
    ImagingModality <|-- PET
    ImagingModality <|-- OCT
```

## Deep Dive 1：Bloch 方程與組織對比 Bloch Relaxation and Contrast

Bloch 1946 的模型把自旋系綜分成縱向恢復與橫向失相。T1 是能量交換到晶格的過程，T2 是自旋之間相位一致性喪失；兩者都用指數，但物理機制不同。脂肪質子受大分子環境影響，T1 短；CSF 接近自由水，T1 與 T2 都長。程式設計時應把組織參數表與序列參數分開，因為同一組織在不同場強、溫度與病理狀態下 T1/T2 會改變。

The Bloch (1946) model separates the spin ensemble into longitudinal recovery and transverse dephasing. T1 is the process of energy exchange with the lattice, whereas T2 is the loss of phase coherence among spins; both are exponential, but their physical mechanisms differ. Fat protons are influenced by a macromolecular environment and have a short T1; CSF is close to free water and has long T1 and T2. In programming, the tissue-parameter table should be kept separate from the sequence parameters, because the T1/T2 of the same tissue changes with field strength, temperature, and pathological state.

 worked example 已在方程段完成：TR = 500 ms、TE = 20 ms 時脂肪訊號約 0.606、CSF 約 0.152；TR = 3000 ms、TE = 80 ms 時 CSF 約 0.599、白質約 0.269。真實案例是腦部 MRI：T1W 適合看解剖與脂肪，T2W 令 CSF 與許多水腫病灶變亮，FLAIR 再抑制 CSF 以突出腦室旁病灶。限制是簡化模型忽略流入效應、脂肪化學位移與多成分弛豫。

The worked example has already been completed in the equations section: at TR = 500 ms and TE = 20 ms, the fat signal is about 0.606 and CSF about 0.152; at TR = 3000 ms and TE = 80 ms, CSF is about 0.599 and white matter about 0.269. A real example is brain MRI: T1W is suitable for anatomy and fat, T2W makes CSF and many oedematous lesions bright, and FLAIR further suppresses CSF to highlight periventricular lesions. The limitation is that the simplified model ignores inflow effects, fat chemical shift, and multi-component relaxation.

## Deep Dive 2：k-space、梯度與重建成本 K-space and Reconstruction

Lauterbur 1973 與 Mansfield 1977 的共同洞見，是影像不是逐點掃描出來的，而是先在 k-space 採樣空間頻率。k-space 中心決定整體對比與訊噪比，外圍決定邊緣與細節。截斷外圍 k-space 會令影像變糊並可能產生 Gibbs ringing；欠採樣則可能產生 aliasing 或在平行成像中放大噪聲。

The common insight of Lauterbur (1973) and Mansfield (1977) is that an image is not scanned point by point, but spatial frequencies are first sampled in k-space. The centre of k-space determines overall contrast and signal-to-noise ratio, while the periphery determines edges and detail. Truncating the periphery of k-space blurs the image and may produce Gibbs ringing; undersampling may produce aliasing or amplify noise in parallel imaging.

數值例子：視野 FOV = 256 mm、矩陣 256 時像素約 1.0 mm；若只採中心一半 k-space，名義解析度約變成 2.0 mm。真實案例是心臟 MRI 以平行成像把掃描縮短至一次屏氣內，但加速因子過高會令 g-factor 噪聲上升。程式延伸可建立 2D 幻影、做 FFT、遮罩 k-space 外圍，再逆 FFT 比較邊緣銳利度。

Numerical example: with a field of view FOV = 256 mm and a matrix of 256, the pixel size is about 1.0 mm; if only the central half of k-space is sampled, the nominal resolution becomes about 2.0 mm. A real example is cardiac MRI, where parallel imaging shortens the scan to within a single breath-hold, but an excessive acceleration factor raises g-factor noise. As a programming extension, a 2D phantom can be created, FFT applied, the periphery of k-space masked, and inverse FFT used to compare edge sharpness.

## Deep Dive 3：FDG 動力學與 SUV 的邊界 FDG Kinetics and SUV Limits

Sokoloff 1977 模型把 FDG 視為葡萄糖類似物：輸送入細胞、被己糖激酶磷酸化、因缺少進一步代謝路徑而滯留。Patlak 1983 圖形法在不可逆假設下估計 $K_i$。SUV 只取單一時間點濃度並以注射劑量與體重正規化，因此它同時受輸送、磷酸化、血漿清除、血糖競爭與攝取時間影響。

The Sokoloff (1977) model treats FDG as a glucose analogue: it is transported into the cell, phosphorylated by hexokinase, and trapped because it lacks a further metabolic pathway. The Patlak (1983) graphical method estimates $K_i$ under the irreversible assumption. SUV takes the concentration at a single time point and normalizes it by injected dose and body weight, so it is simultaneously affected by transport, phosphorylation, plasma clearance, glucose competition, and uptake time.

數值例子：同一腫瘤 60 分鐘 SUV = 5.0，若延至 90 分鐘且腫瘤濃度因持續滯留上升 10%、背景下降，SUV 可能變成 5.5，即使腫瘤生物學沒有改變。真實案例是淋巴瘤療效評估使用 Deauville score 比較病灶與縱隔、肝臟攝取，而非只用絕對 SUV 門檻。程式報告必須記錄注射時間、掃描時間、血糖、劑量與重建方法。

Numerical example: if the same tumour has SUV = 5.0 at 60 minutes, and scanning is delayed to 90 minutes while tumour concentration rises by 10% because of continued trapping and background falls, SUV may become 5.5 even though the tumour biology has not changed. A real example is lymphoma response assessment using the Deauville score, which compares lesion uptake with mediastinal and liver uptake rather than relying only on an absolute SUV threshold. Program reports must record injection time, scan time, blood glucose, dose, and reconstruction method.

## Deep Dive 4：PET 解析度、衰減與 TOF PET Resolution and Corrections

PET 探測一對近乎反向的 511 keV 光子，事件被定位在 line of response 上。解析度限制包括正電子在湮滅前行走的射程、兩光子非完全 180°、探測器晶體尺寸、深度效應與重建平滑。$^{18}$F 正電子射程較短，適合高解析度；某些同位素射程較長，影像較糊。衰減校正同樣關鍵：身體深處光子更容易被吸收，若不以 CT 或透射資料校正，中心器官會被低估。

PET detects a pair of nearly opposite 511 keV photons, and the event is localized on a line of response. Resolution limits include the range travelled by the positron before annihilation, the fact that the two photons are not exactly 180° apart, detector crystal size, depth effects, and reconstruction smoothing. The positron range of $^{18}$F is relatively short and suitable for high resolution; some isotopes have longer ranges and produce blurrier images. Attenuation correction is equally critical: photons from deep within the body are more likely to be absorbed, and without correction using CT or transmission data, central organs will be underestimated.

數值例子：200 ps TOF 對應 $\Delta x\approx3$ cm；物體直徑 35 cm 時，理想 SNR 增益約 $\sqrt{35/3}=3.4$，實際增益受計數與重建影響。真實案例是全身 PET/CT 以低劑量 CT 做衰減校正與解剖定位；金屬植入物或對比劑可造成校正偽影，判讀時要看非校正影像核對。

Numerical example: 200 ps TOF corresponds to $\Delta x\approx3$ cm; for an object diameter of 35 cm, the ideal SNR gain is about $\sqrt{35/3}=3.4$, although the actual gain is affected by counts and reconstruction. A real example is whole-body PET/CT, which uses low-dose CT for attenuation correction and anatomical localization; metal implants or contrast agents can cause correction artefacts, so the non-corrected images should be checked during interpretation.

## Deep Dive 5：OCT 干涉、頻寬與穿透取捨 OCT Interference and Trade-offs

Huang 1991 的 OCT 把寬頻光分成參考與樣本兩臂。樣本不同深度的反射與參考光干涉，光譜中的餘弦頻率編碼深度；傅立葉變換後得到 A-scan，橫向掃描多條 A-scan 組成 B-scan。軸向解析度由相干長度決定，橫向解析度由聚焦決定，兩者可獨立設計，這是 OCT 與普通顯微鏡的重要分別。

Huang (1991) OCT splits broadband light into reference and sample arms. Reflections from different depths in the sample interfere with the reference light, and the cosine frequency in the spectrum encodes depth; Fourier transformation yields an A-scan, and laterally scanning many A-scans forms a B-scan. Axial resolution is determined by coherence length and lateral resolution by focusing, so the two can be designed independently, an important distinction between OCT and ordinary microscopy.

數值例子：1300 nm、100 nm 頻寬、n = 1.44 時 $\delta z=5.16$ μm；改用 850 nm、100 nm 頻寬，$\delta z=0.44\times850^2/(1.44\times100)/1000=2.21$ μm，解析度更好但散射較強、穿透較淺。真實案例是視網膜 OCT 量測黃斑水腫與視網膜神經纖維層厚度，血管內 OCT 則以 1300 nm 看支架貼壁與纖維帽。限制包括運動偽影、陰影、折射率假設與深度衰減。

Numerical example: at 1300 nm with 100 nm bandwidth and n = 1.44, $\delta z=5.16$ μm; using 850 nm with 100 nm bandwidth gives $\delta z=0.44\times850^2/(1.44\times100)/1000=2.21$ μm, better resolution but stronger scattering and shallower penetration. Real examples include retinal OCT measuring macular oedema and retinal nerve fibre layer thickness, and intravascular OCT using 1300 nm to examine stent apposition and the fibrous cap. Limitations include motion artefacts, shadowing, refractive-index assumptions, and depth attenuation.

```mermaid
flowchart LR
    Question[臨床問題] --> Structure{需要何種資訊}
    Structure -->|全身解剖與軟組織| MRI[MRI]
    Structure -->|代謝或受體| PET[PET]
    Structure -->|微米層狀結構| OCT[OCT]
    MRI --> Decision[診斷與治療決策]
    PET --> Decision
    OCT --> Decision
```

## 詳解 1：T1 與 T2 為何不同

T1 描述縱向磁化恢復至平衡，需要自旋系統與周圍晶格交換能量；T2 描述橫向磁化相位一致性喪失，可由自旋間相互作用與局部場波動造成。兩者數值也不同：灰質 T1 約 950 ms、T2 約 100 ms；CSF T1 約 3000 ms、T2 約 1500 ms。短 TR 主要懲罰長 T1 組織，長 TE 主要懲罰短 T2 組織，所以序列參數能選擇要放大哪一種差異。把 T1 與 T2 當成同一「弛豫速度」會無法預測 CSF 在 T1W 暗、T2W 亮的反轉。

T1 describes the recovery of longitudinal magnetization toward equilibrium and requires energy exchange between the spin system and the surrounding lattice; T2 describes the loss of transverse magnetization phase coherence and can arise from spin–spin interactions and local field fluctuations. Their values also differ: grey matter T1 is about 950 ms and T2 about 100 ms; CSF T1 is about 3000 ms and T2 about 1500 ms. Short TR mainly penalizes tissues with long T1, whereas long TE mainly penalizes tissues with short T2, so sequence parameters can select which difference to amplify. Treating T1 and T2 as the same “relaxation speed” would make it impossible to predict the reversal in which CSF is dark on T1W and bright on T2W.

## 詳解 2：180° 脈衝能與不能消除的失相

自旋回波在 TE/2 施加 180° 脈衝，把由靜態磁場不均勻造成的相位差反轉，令自旋在 TE 重新同相；因此回波包絡主要由真正 T2 決定。隨機分子運動與不可逆自旋相互作用造成的相位變化不能被簡單反轉，所以訊號仍按 $e^{-TE/T2}$ 衰減。數值上，T2 = 70 ms、TE = 80 ms 的回波因子為 $e^{-1.143}=0.319$；若梯度回波受 T2* = 29 ms 控制，因子只有 $e^{-2.76}=0.063$。

A spin echo applies a 180° pulse at TE/2, reversing the phase differences caused by static magnetic-field inhomogeneity and bringing the spins back into phase at TE; the echo envelope is therefore governed mainly by true T2. Phase changes caused by random molecular motion and irreversible spin interactions cannot be simply reversed, so the signal still decays as $e^{-TE/T2}$. Numerically, for T2 = 70 ms and TE = 80 ms the echo factor is $e^{-1.143}=0.319$; if a gradient echo is governed by T2* = 29 ms, the factor is only $e^{-2.76}=0.063$.

## 詳解 3：TR 與 TE 如何決定亮暗次序

用 $S=\rho(1-e^{-TR/T1})e^{-TE/T2}$ 計算。T1W 取 TR = 500 ms、TE = 20 ms：脂肪約 0.606、白質 0.363、灰質 0.316、CSF 0.152。T2W 取 TR = 3000 ms、TE = 80 ms：CSF 0.599、脂肪 0.331、灰質 0.410、白質 0.269。短 TR 令短 T1 脂肪勝出；長 TR 消除大部分 T1 差異後，長 TE 令長 T2 的 CSF 勝出。這就是「權重」一詞的定量意義。

Calculate using $S=\rho(1-e^{-TR/T1})e^{-TE/T2}$. For T1W with TR = 500 ms and TE = 20 ms: fat is about 0.606, white matter 0.363, grey matter 0.316, and CSF 0.152. For T2W with TR = 3000 ms and TE = 80 ms: CSF is 0.599, fat 0.331, grey matter 0.410, and white matter 0.269. Short TR lets short-T1 fat win; after long TR removes most T1 differences, long TE lets long-T2 CSF win. This is the quantitative meaning of the word “weighting”.

## 詳解 4：SUV 單位錯誤的數量級

正確式是 SUV $=C[\mathrm{kBq/mL}]\times W[\mathrm{g}]/(D[\mathrm{MBq}]\times1000)$。例子 $C=26.4$、$W=70000$ g、$D=370$ MBq 得 5.0。若把體重誤用 70 kg 而不轉 g，結果小 1000 倍；若注射劑量不轉 kBq，結果大 1000 倍。程式應在函數名或參數名寫明單位，並用已知例子做 assert；臨床軟件還應檢查劑量、體重與時間是否落在合理範圍。

The correct formula is SUV $=C[\mathrm{kBq/mL}]\times W[\mathrm{g}]/(D[\mathrm{MBq}]\times1000)$. With $C=26.4$, $W=70000$ g, and $D=370$ MBq, the result is 5.0. If body weight is mistakenly entered as 70 kg without converting to g, the result is 1000 times too small; if the injected dose is not converted to kBq, the result is 1000 times too large. Programs should state units in function or parameter names and use a known example as an assert; clinical software should also check whether dose, weight, and time fall within reasonable ranges.

## 詳解 5：掃描延遲如何改變 SUV 比

物理衰變令所有活度按 $2^{-\Delta t/109.8}$ 下降，衰變校正可把尺度拉回同一參考時刻；但生物分佈仍在變。FDG 在腫瘤中持續滯留，血液與部分背景組織清除，所以延遲掃描常提高腫瘤對背景比，同時總計數下降、噪聲上升。60 至 90 分鐘的物理剩餘比例由 0.685 降至 0.566，相對少約 17% 計數；若腫瘤濃度校正後上升 10%，SUV 仍可由 5.0 變 5.5。比較療效時必須統一攝取時間。

Physical decay causes all activity to fall as $2^{-\Delta t/109.8}$, and decay correction can scale it back to the same reference time; but the biological distribution is still changing. FDG continues to be trapped in the tumour while blood and some background tissues clear, so delayed scanning often increases the tumour-to-background ratio while total counts fall and noise rises. From 60 to 90 minutes, the physical remaining fraction falls from 0.685 to 0.566, about 17% fewer counts in relative terms; if the corrected tumour concentration rises by 10%, SUV can still change from 5.0 to 5.5. Uptake time must be standardized when comparing treatment response.

## 詳解 6：SUVmax、SUVmean 與 SUVpeak

SUVmax 是 ROI 內單一最高體素，對噪聲、重建銳利度與體素大小敏感，但不受 ROI 邊界劃法太大影響。SUVmean 是 ROI 平均，較穩定，卻強烈依賴閾值與是否包含壞死或背景。SUVpeak 是圍繞高攝取區的小體積平均，兼顧穩定與代表性，常用於療效評估。例子中 Patient 4 SUVmax = 22.0、SUVmean = 15.1、體積 8 mL，TLG 約 121；Patient 1 SUVmean = 12.3、體積 45 mL，TLG 約 554，顯示總病灶負荷不能只看最高點。

SUVmax is the single highest voxel within the ROI; it is sensitive to noise, reconstruction sharpness, and voxel size, but is not greatly affected by how the ROI boundary is drawn. SUVmean is the ROI average and is more stable, but depends strongly on the threshold and on whether necrosis or background is included. SUVpeak is the average over a small volume surrounding the high-uptake region, balancing stability and representativeness, and is commonly used for response assessment. In the example, Patient 4 has SUVmax = 22.0, SUVmean = 15.1, and volume 8 mL, giving TLG of about 121; Patient 1 has SUVmean = 12.3 and volume 45 mL, giving TLG of about 554, showing that total lesion burden cannot be judged from the highest point alone.

## 詳解 7：PET 解析度限制

PET 不是直接拍到衰變點，而是由兩個探測器定義一條響應線。正電子先在組織中行走一段距離才湮滅，令定位偏離放射性核位置；湮滅光子因殘餘動量不完全共線，角度偏差約 0.5° 量級，在大環徑系統造成毫米級模糊；探測器晶體尺寸與光子入射深度再加限制。臨床全身 PET 解析度約 4–6 mm，因此小於約 1 cm 的病灶易受部分容積效應低估 SUV。TOF 改善的是沿響應線的定位不確定度與 SNR，不會消除正電子射程。

PET does not directly image the decay point; instead, two detectors define a line of response. The positron first travels some distance in tissue before annihilating, displacing the localization from the radionuclide position; because of residual momentum, the annihilation photons are not perfectly collinear, with an angular deviation on the order of 0.5°, causing millimetre-scale blur in large-ring systems; detector crystal size and photon incidence depth impose further limits. Clinical whole-body PET resolution is about 4–6 mm, so lesions smaller than about 1 cm are prone to SUV underestimation from partial-volume effects. TOF improves localization uncertainty and SNR along the line of response, but does not eliminate positron range.

## 詳解 8：OCT 為何需要干涉

普通反射強度只告訴我們「有多少光回來」，不能分辨光是從 0.3 mm 還是 1.3 mm 深度回來，因為飛行時間差只有皮秒量級。干涉把光程差轉成相位與光譜條紋：只有樣本反射與參考光程差在相干長度內時才有強干涉，寬頻光令相干長度短至微米量級。分析 $I(k)$ 中 $\cos(2nkz)$ 的頻率即可反推出 z。這是一種用光學相位做超快計時的巧妙方法。

Ordinary reflected intensity only tells us “how much light came back”; it cannot distinguish whether the light returned from a depth of 0.3 mm or 1.3 mm, because the difference in travel time is only on the picosecond scale. Interference converts optical path difference into phase and spectral fringes: strong interference occurs only when the path difference between the sample reflection and the reference light lies within the coherence length, and broadband light makes that coherence length as short as the micrometre scale. Analysing the frequency of $\cos(2nkz)$ in $I(k)$ then allows z to be inferred. This is an ingenious way of using optical phase for ultrafast timing.

## 詳解 9：頻寬與中心波長的定量影響

$\delta z\propto\lambda_0^2/(n\Delta\lambda)$。1300 nm、n = 1.44 時，頻寬 50、100、200 nm 分別給 10.3、5.16、2.58 μm，頻寬加倍令解析度數值減半。若頻寬固定 100 nm、中心波長由 1300 nm 降至 850 nm，解析度由 5.16 μm 改進至 2.21 μm，比例 $(850/1300)^2=0.427$。但短波長散射較強、穿透較淺，所以眼科與血管 OCT 的最佳波長不同。

$\delta z\propto\lambda_0^2/(n\Delta\lambda)$. At 1300 nm with n = 1.44, bandwidths of 50, 100, and 200 nm give 10.3, 5.16, and 2.58 μm respectively; doubling the bandwidth halves the numerical resolution value. If the bandwidth is fixed at 100 nm and the centre wavelength is reduced from 1300 nm to 850 nm, resolution improves from 5.16 μm to 2.21 μm, a ratio of $(850/1300)^2=0.427$. However, shorter wavelengths scatter more strongly and penetrate less deeply, so the optimal wavelength differs between ophthalmic and vascular OCT.

## 詳解 10：三種影像如何分工

問「全身軟組織結構與病灶位置」首選 MRI，因無電離輻射、軟組織對比豐富，解析度約毫米級；限制是時間、磁場安全與運動。問「腫瘤代謝、受體表達或全身轉移」首選 PET，因示蹤劑可報告分子過程；限制是輻射、解析度約 4–6 mm 與 SUV 混雜因素。問「視網膜或血管壁微米層狀結構」首選 OCT，軸向解析度可達約 2–10 μm；限制是穿透只有約 1–3 mm。成熟的 BME 設計不是問哪種影像最先進，而是把臨床問題、尺度、對比機制與風險配對。

For the question “where are whole-body soft-tissue structures and lesions located”, MRI is preferred because it involves no ionizing radiation, provides rich soft-tissue contrast, and has millimetre-scale resolution; its limitations are time, magnetic-field safety, and motion. For “tumour metabolism, receptor expression, or whole-body metastases”, PET is preferred because tracers can report molecular processes; its limitations are radiation, resolution of about 4–6 mm, and SUV confounders. For “micrometre-scale layered structures of the retina or vessel wall”, OCT is preferred, with axial resolution reaching about 2–10 μm; its limitation is penetration of only about 1–3 mm. Mature BME design does not ask which imaging modality is most advanced, but matches the clinical question, scale, contrast mechanism, and risk.

## Lab Report Checklist 實驗報告清單

| Task | Description 描述 | File 檔案 |
|---|---|---|
| ☐ Ex 1 | T1/T2 curves, spin-echo reasoning, T1W vs T2W values | `W18_mri_bloch.png` |
| ☐ Ex 2 | SUV unit check, tumor table, TAC, decay correction | `W18_pet_suv.png` |
| ☐ Ex 3 | OCT bandwidth sweep, A-scan, resolution calculation | `W18_oct_imaging.png` |
| ☐ Written | Explain interferometry and PET resolution limits with numbers | Report text |

報告必須附三個手算驗證：脂肪與 CSF 在兩組 TR/TE 的訊號、SUV = 5.0 的單位換算、1300 nm 與 100 nm 頻寬的 5.16 μm 解析度。若圖與手算不一致，先查單位與參數，不要調整圖軸掩蓋錯誤。

The report must include three hand-calculation checks: the signals of fat and CSF at the two sets of TR/TE, the unit conversion giving SUV = 5.0, and the 5.16 μm resolution at 1300 nm with 100 nm bandwidth. If a figure disagrees with the hand calculation, check the units and parameters first; do not adjust the axes to conceal the error.

## Extension Challenges 延伸挑戰

**Challenge 1 — k-space MRI**：建立 2D 數位幻影，FFT 至 k-space，依序保留中心 100%、50%、25% 頻率並逆 FFT；量度邊緣寬度與均方誤差，解釋中心與外圍 k-space 的不同角色。

**Challenge 1 — k-space MRI**: Create a 2D digital phantom, FFT it into k-space, retain in turn the central 100%, 50%, and 25% of frequencies and inverse-FFT; measure edge width and mean squared error, and explain the different roles of central and peripheral k-space.

**Challenge 2 — PET TOF**：物體直徑取 35 cm，時間解析度取 600、400、200 ps，計算 $\Delta x$ 約 9.0、6.0、3.0 cm 與理想 SNR 增益約 2.0、2.4、3.4；討論為何實際增益低於理想值。

**Challenge 2 — PET TOF**: Take an object diameter of 35 cm and timing resolutions of 600, 400, and 200 ps; calculate $\Delta x$ of about 9.0, 6.0, and 3.0 cm and ideal SNR gains of about 2.0, 2.4, and 3.4; discuss why the actual gain is lower than the ideal value.

**Challenge 3 — OCT 衰減**：在 A-scan 模型加入往返衰減 $\exp(-2\mu_t z)$，比較 $\mu_t=1$ 與 $3\ \mathrm{mm^{-1}}$ 時 1.8 mm 深處峰值比例，說明解析度好不等於深層訊號強。

**Challenge 3 — OCT attenuation**: Add round-trip attenuation $\exp(-2\mu_t z)$ to the A-scan model, compare the peak ratio at a depth of 1.8 mm for $\mu_t=1$ and $3\ \mathrm{mm^{-1}}$, and explain why good resolution does not imply a strong deep signal.

## 參考學者與閱讀入口

- Bloch 1946：核感應與磁化弛豫的基礎框架。
   Bloch (1946): the foundational framework for nuclear induction and magnetization relaxation.
- Lauterbur 1973：以梯度形成影像的原始構想。
   Lauterbur (1973): the original idea of forming images using gradients.
- Mansfield 1977：快速 MRI 與回波平面成像相關工作。
   Mansfield (1977): work related to fast MRI and echo-planar imaging.
- Phelps 1975：PET 斷層成像與示蹤劑量化的早期發展。
   Phelps (1975): early development of PET tomography and tracer quantification.
- Sokoloff 1977：FDG 去氧葡萄糖代謝模型。
   Sokoloff (1977): the FDG deoxyglucose metabolic model.
- Patlak 1983：不可逆示蹤劑的圖形分析法。
   Patlak (1983): graphical analysis for irreversible tracers.
- Huang 1991：OCT 低相干干涉深度成像的代表性論文。
   Huang (1991): the representative paper on OCT low-coherence interferometric depth imaging.

閱讀時請把每位學者的貢獻對應到本週程式的一個函數：Bloch 對應弛豫、Lauterbur 與 Mansfield 對應 k-space、Phelps 與 Sokoloff 對應 SUV 與 TAC、Patlak 對應動力學邊界、Huang 對應 A-scan。這樣引用不是裝飾，而是模型來源的追溯。

When reading, map each scholar's contribution to one function in this week's code: Bloch corresponds to relaxation, Lauterbur and Mansfield to k-space, Phelps and Sokoloff to SUV and TAC, Patlak to the boundaries of kinetics, and Huang to the A-scan. In this way, citations are not decoration, but a trace of the models' origins.
