# BMED3501 — Week 17: Medical Imaging I (X-ray, CT, Ultrasound) Quiz 醫學影像（一）測驗

> 本檔案是 BMED3501 第 17 週的 quiz（測驗）學習檔，主題為 X 光、電腦斷層掃描與超聲波。
> 用法：先遮住「詳解」自行作答 10 個深度問題，再對照計算步驟；只背公式而不會估算數量級，
> 在臨床影像物理中是不夠的。每題都要求寫出單位、假設與臨床含義。
>
> This bilingual file is the quiz study file for Week 17 of BMED3501, on the topics of X-rays, computed tomography and ultrasound. How to use it: first cover the "detailed solutions" and answer the 10 deep questions yourself, then compare with the calculation steps; merely memorising formulae without being able to estimate orders of magnitude is not enough in clinical imaging physics. Every question requires you to state units, assumptions and clinical implications.
> This quiz tests whether you can move from equations to clinical decisions: contrast,
> dose, resolution, aliasing and modality choice.

## 學習目標 Learning Objectives

- 由衰減係數推導半值層，並解釋 kVp、濾過與束硬化如何改變影像對比與劑量。
   Derive the half-value layer from the attenuation coefficient, and explain how kVp, filtration and beam hardening change image contrast and dose.
- 區分光電效應與康普頓散射，說明骨、碘造影劑為何在 CT 上變亮。
   Distinguish the photoelectric effect from Compton scattering, and explain why bone and iodinated contrast agents appear bright on CT.
- 說明 Radon 變換、傅立葉切片定理與濾波反投影之間的關係。
   Explain the relationship among the Radon transform, the Fourier slice theorem and filtered back projection.
- 用聲阻抗預測超聲反射，用都卜勒方程估算血流速度並判斷混疊。
   Use acoustic impedance to predict ultrasound reflection, use the Doppler equation to estimate blood-flow velocity, and judge aliasing.
- 在 X 光、CT、超聲之間作有理由的模態選擇，貫徹 ALARA 原則。
   Make a reasoned modality choice among X-ray, CT and ultrasound, applying the ALARA principle throughout.

## 中英對照術語表 Terminology

| English | 中文 | 符號／單位 | 一句話定義 |
|---|---|---|---|
| Linear attenuation coefficient | 線性衰減係數 | μ，cm⁻¹ | 光子束每單位路徑被移除的比例 |
| Half-value layer | 半值層 | HVL，cm 或 mm Al | 使強度減半所需厚度 |
| Photoelectric effect | 光電效應 | τ | 光子被內層電子完全吸收 |
| Compton scattering | 康普頓散射 | σ | 光子與外層電子碰撞後改向 |
| Beam hardening | 束硬化 | — | 低能光子先被吸收，平均能量上升 |
| Hounsfield unit | 亨斯菲爾德單位 | HU | 以水為 0 的 CT 數值標尺 |
| Filtered back projection | 濾波反投影 | FBP | 斜坡濾波後沿角度反投影重建 |
| Acoustic impedance | 聲阻抗 | Z，MRayl | 密度乘以聲速，決定反射 |
| Pulse repetition frequency | 脈衝重複頻率 | PRF，Hz | 每秒發射脈衝數，受深度限制 |
| Aliasing | 混疊 | — | 取樣不足使高頻訊號假裝成低頻 |
| Axial resolution | 軸向分辨率 | δz，mm | 沿波束方向可分辨的最小距離 |
| Effective dose | 有效劑量 | E，mSv | 以組織權重加權的全身風險指標 |

```mermaid
mindmap
  root((Medical Imaging I))
    X-ray
      Attenuation
      Photoelectric
      Beam quality
    CT
      Radon transform
      Hounsfield unit
      Reconstruction
    Ultrasound
      Acoustic impedance
      Doppler shift
      Aliasing
    Safety
      Dose
      ALARA
```

## 5 個核心心智模型

### 模型 1：指數衰減——光子是被「移除」的群體（Lambert 1760；Beer 1852）

機制：把 X 光束想像成大量獨立光子，每走一小段 dx 就有 μdx 的比例因吸收或散射離開主束，
因此強度服從指數律而非線性下降。Hubbell 2004 的 NIST 表給出 60 keV 附近的代表值：
脂肪 μ≈0.18 cm⁻¹、肌肉 μ≈0.22 cm⁻¹、骨 μ≈0.65 cm⁻¹、空氣近乎 0。

In this mental model, the mechanism is as follows: imagine the X-ray beam as a large number of independent photons; over each small distance dx, a fraction μdx leaves the primary beam through absorption or scattering, so the intensity follows an exponential law rather than falling linearly. The NIST tables of Hubbell 2004 give representative values near 60 keV: fat μ≈0.18 cm⁻¹, muscle μ≈0.22 cm⁻¹, bone μ≈0.65 cm⁻¹, and air almost 0.

$$I(x)=I_0 e^{-\mu x}$$

變量：I₀ 為入射強度，I(x) 為穿過厚度 x 後的強度，μ 為線性衰減係數（cm⁻¹）。
數值例子：肌肉 10 cm，I/I₀=e^(−0.22×10)=e^(−2.2)≈0.111，即約 89% 光子被移除；
骨若同厚則 e^(−6.5)≈0.0015，對比由此而生。BME 應用：曝光參數、屏蔽厚度、
CT 的對數變換全部建基於此；Brooks 1976 指出多色束的 μ 隨深度改變即束硬化。

Variables: I₀ is the incident intensity, I(x) is the intensity after passing through thickness x, and μ is the linear attenuation coefficient (cm⁻¹). Numerical example: for 10 cm of muscle, I/I₀=e^(−0.22×10)=e^(−2.2)≈0.111, that is, about 89% of the photons are removed; for bone of the same thickness, e^(−6.5)≈0.0015, and contrast arises from this difference. BME applications: exposure parameters, shielding thickness and the logarithmic transform in CT are all based on this; Brooks 1976 pointed out that the change of μ with depth for a polychromatic beam is beam hardening.

### 模型 2：光電效應的 Z 冪次——對比來自原子序數（Curry 1990）

機制：診斷能量下光電吸收截面近似 τ∝Z³–⁴/E³，因為內層電子束縛越緊、光子能量越低，
完全吸收越容易；康普頓散射只數外層電子數，近似與 Z 成正比、對能量依賴弱得多。

In this mental model, the mechanism is as follows: at diagnostic energies the photoelectric absorption cross-section is approximately τ∝Z³–⁴/E³, because the more tightly the inner-shell electrons are bound and the lower the photon energy, the more readily complete absorption occurs; Compton scattering only counts the number of outer-shell electrons, is approximately proportional to Z, and depends much more weakly on energy.

$$\tau \propto \frac{Z^{3\sim4}}{E^{3}}$$

變量：Z 為有效原子序數，E 為光子能量（keV）。數值例子：骨 Z≈13.8、軟組織 Z≈7.4，
以 3.5 次冪計比值 (13.8/7.4)^3.5≈8.9 倍；碘 Z=53，比值 (53/7.4)^3.5≈980 倍量級，
所以 mg/mL 級碘造影劑已能令血管 HU 上升數百。BME 應用：乳房攝影用 25–30 kVp
追求光電對比，胸片用約 120 kVp 穿透胸廓並減少骨影遮擋。

Variables: Z is the effective atomic number and E is the photon energy (keV). Numerical example: bone has Z≈13.8 and soft tissue Z≈7.4, so with the 3.5 power the ratio is (13.8/7.4)^3.5≈8.9; iodine has Z=53, giving a ratio (53/7.4)^3.5 of the order of ≈980, so an iodinated contrast agent at the mg/mL level can already raise the HU of blood vessels by several hundred. BME applications: mammography uses 25–30 kVp to pursue photoelectric contrast, whereas chest radiography uses about 120 kVp to penetrate the thorax and reduce obscuration by bone shadows.

### 模型 3：HU 標尺——把 μ 線性化成可讀數值（Hounsfield 1973；Cormack 1963）

機制：CT 不直接顯示原始強度，而是重建每像素的 μ，再以水為參照線性映射。
Hounsfield 1973 的 EMI 掃描儀與 Cormack 1963 的重建理論共同獲得 1979 年諾貝爾獎。

In this mental model, the mechanism is as follows: CT does not display the raw intensity directly; instead it reconstructs μ for each pixel and then maps it linearly using water as the reference. The EMI scanner of Hounsfield 1973 and the reconstruction theory of Cormack 1963 jointly received the 1979 Nobel Prize.

$$\mathrm{HU}=1000\times\frac{\mu-\mu_{\mathrm{water}}}{\mu_{\mathrm{water}}}$$

變量：μ_water 為同條件下水的衰減係數。數值例子：空氣 −1000、肺約 −700、脂肪
−100 至 −50、水 0、腦脊液約 +15、肌肉 +35 至 +55、凝血 +60 至 +100、
皮質骨 +700 至 +3000。BME 應用：窗寬窗位（window width/level）把 12-bit
（−1024 至 +3071）動態範圍映射到螢幕灰階；定量 CT 用 HU 測骨密度與肺氣腫。

Variables: μ_water is the attenuation coefficient of water under the same conditions. Numerical example: air −1000, lung about −700, fat −100 to −50, water 0, cerebrospinal fluid about +15, muscle +35 to +55, clotted blood +60 to +100, and cortical bone +700 to +3000. BME applications: window width/level maps the 12-bit (−1024 to +3071) dynamic range onto the grey scale of the screen; quantitative CT uses HU to measure bone density and emphysema.

### 模型 4：投影即傅立葉切片——重建是幾何加濾波（Radon 1917；Ramachandran 1971）

機制：Radon 1917 證明由足夠多角度的線積分可回復原函數；傅立葉切片定理說，
某角度投影的一維傅立葉變換等於物體二維傅立葉變換沿該方向的一條徑向線。

In this mental model, the mechanism is as follows: Radon 1917 proved that the original function can be recovered from line integrals at a sufficient number of angles; the Fourier slice theorem says that the one-dimensional Fourier transform of a projection at a given angle equals a radial line, along that direction, of the two-dimensional Fourier transform of the object.

$$\mathcal{F}_1\{P_\theta(s)\}(\omega)=\tilde f(\omega\cos\theta,\ \omega\sin\theta)$$

變量：P_θ(s) 為角度 θ 的投影，ω 為空間頻率，f̃ 為物體的二維頻譜。
數值例子：典型 CT 每轉約 1000 個投影、探測器約 900 單元、旋轉約 0.3 s；
極座標取樣在中心密、外圍疏，密度 ∝1/|ω|，故反投影前須乘斜坡濾波器 |ω|
（Ramachandran 1971 的卷積反投影）。BME 應用：理解重建核（kernel）如何在
銳利度與噪聲之間取捨，以及為何欠取樣產生條紋偽影。

Variables: P_θ(s) is the projection at angle θ, ω is the spatial frequency, and f̃ is the two-dimensional spectrum of the object. Numerical example: a typical CT acquires about 1000 projections per rotation with a detector of about 900 elements and a rotation time of about 0.3 s; polar-coordinate sampling is dense at the centre and sparse at the periphery, with density ∝1/|ω|, so before back projection one must multiply by the ramp filter |ω| (the convolution back projection of Ramachandran 1971). BME applications: understanding how the reconstruction kernel trades off sharpness against noise, and why undersampling produces streak artefacts.

### 模型 5：聲阻抗與都卜勒——超聲看的是界面與運動（Doppler 1842；Langevin 1917）

機制：超聲回波主要來自聲阻抗 Z=ρc 不匹配的界面；運動反射體（紅血球）造成
雙程都卜勒頻移。Langevin 1917 的壓電換能器奠定現代探頭基礎。

In this mental model, the mechanism is as follows: ultrasound echoes arise mainly from interfaces where the acoustic impedance Z=ρc is mismatched; a moving reflector (a red blood cell) causes a two-way Doppler frequency shift. The piezoelectric transducer of Langevin 1917 laid the foundation for the modern probe.

$$Z=\rho c,\qquad R=\left(\frac{Z_2-Z_1}{Z_2+Z_1}\right)^2,\qquad \Delta f=\frac{2f_t v\cos\theta}{c}$$

變量：ρ 為密度，c≈1540 m/s 為軟組織聲速，R 為強度反射係數，f_t 為發射頻率，
v 為血流速度，θ 為波束與流向夾角。數值例子：肌肉 Z≈1.71 MRayl、骨約 6.8 MRayl，
R≈0.36；軟組織—空氣 R≈0.999，故必須用耦合凝膠排走空氣。3 MHz、v=0.4 m/s、
θ=45° 時 Δf≈1.1 kHz，落在可聽範圍，這正是都卜勒音訊的來源。

Variables: ρ is density, c≈1540 m/s is the speed of sound in soft tissue, R is the intensity reflection coefficient, f_t is the transmitted frequency, v is the blood-flow velocity, and θ is the angle between the beam and the flow direction. Numerical example: muscle has Z≈1.71 MRayl and bone about 6.8 MRayl, giving R≈0.36; for soft tissue–air, R≈0.999, so coupling gel must be used to expel air. At 3 MHz with v=0.4 m/s and θ=45°, Δf≈1.1 kHz, which lies in the audible range, and this is exactly the source of Doppler audio.

```mermaid
flowchart TD
  A[Incident beam] --> B{Interaction}
  B --> C[Photoelectric absorption]
  B --> D[Compton scatter]
  B --> E[Transmission]
  C --> F[Contrast and dose]
  D --> G[Image noise]
  E --> H[Detector signal]
  H --> I[Log transform]
  I --> J[Reconstruction]
```

## 3 個根本分歧

### 分歧 1：迭代重建應否全面取代濾波反投影？

正方（McCollough 2015 等）：模型式迭代重建（MBIR、ASIR、ADMIRE）把探測器物理與
噪聲統計寫入正向模型，可在維持低對比可檢測性下減劑量約 30–60%，對兒童與重複檢查
意義重大。反方：FBP 是線性、可預測、紋理熟悉的算法；強迭代會產生「塑膠感」或
斑駁紋理，可能掩蓋肺部磨玻璃影等細微徵象，且噪聲—分辨率關係隨對比度改變，
難以用單一 MTF 描述。含義：臨床多採混合強度（如部分 ASIR），並以任務型
可檢測性指標 d′ 而非單看噪聲標準差來驗收新重建；Brenner 2007 關於 CT 劑量
公共衛生影響的論述，是推動低劑量重建的主要壓力來源。

In this fundamental disagreement, the side in favour (McCollough 2015 and others) argues: model-based iterative reconstruction (MBIR, ASIR, ADMIRE) writes detector physics and noise statistics into the forward model, and can reduce dose by about 30–60% while maintaining low-contrast detectability, which is of great significance for children and for repeated examinations. Against: FBP is a linear, predictable algorithm with familiar texture; strong iteration produces a "plastic" or blotchy texture that may mask subtle signs such as ground-glass opacity in the lung, and the noise–resolution relationship changes with contrast, making it hard to describe with a single MTF. Implication: in clinical practice a hybrid strength is often used (such as partial ASIR), and new reconstructions are accepted using the task-based detectability index d′ rather than the noise standard deviation alone; the discussion by Brenner 2007 of the public-health impact of CT dose is the main source of pressure driving low-dose reconstruction.

### 分歧 2：診斷超聲對胎兒是否絕對安全？

正方謹慎派（Abramowicz 2013 等）：超聲有熱效應（TI）與機械效應（MI）兩條生物效應
路徑，FDA 上限附近長時間定點照射，理論溫升可接近 1 °C，孕早期組織尤其敏感，
故反對非醫療的紀念性 3D/4D 掃描。反方臨床派：數十年流行病學監測未證實診斷超聲
造成傷害，風險模型多由體外加熱外推並假設最壞情況；阻礙有醫學指徵的檢查，
錯失異常檢出的代價是具體的。含義：共識落在 ALARA——有指徵就做、盡量短、
留意螢幕上的 TI/MI 顯示，而不是「完全無風險」或「應避免」任一極端。

In this fundamental disagreement, the cautious camp in favour (Abramowicz 2013 and others): ultrasound has two bioeffect pathways, thermal effects (TI) and mechanical effects (MI); with prolonged fixed-point exposure near the FDA limits, the theoretical temperature rise can approach 1 °C, and tissue in early pregnancy is especially sensitive, so non-medical commemorative 3D/4D scanning is opposed. The clinical camp against: decades of epidemiological surveillance have not proven that diagnostic ultrasound causes harm, and risk models are mostly extrapolated from in-vitro heating assuming the worst case; obstructing a medically indicated examination carries the concrete cost of missing the detection of abnormalities. Implication: the consensus falls on ALARA — perform the examination when indicated, keep it as short as possible, and watch the TI/MI display on the screen, rather than either extreme of "completely risk-free" or "should be avoided".

### 分歧 3：雙能／光譜 CT 是真進步還是昂貴新奇？

正方（McCollough 2015；Marin 2014）：雙能分解可給碘圖、虛擬平掃、單能量重建，
對腎腫塊定性、痛風尿酸鹽、腎結石成分與去束硬化有增量價值。反方：多數問題可用
常規 120 kVp 多期掃描或 MRI 回答，雙能帶來專有後處理、學習曲線，有時劑量不降反升，
常規胸腹檢查增益有限。含義：價值取決於病例組合而非物理本身；光子計數 CT
（2021 年首台獲 FDA 批准）延續同一問題——新物理能力是否改變病人處置，
而不只是產生更漂亮的圖。

In this fundamental disagreement, the side in favour (McCollough 2015; Marin 2014) argues: dual-energy decomposition can provide iodine maps, virtual non-contrast images and monoenergetic reconstructions, with incremental value for characterising renal masses, urate in gout, the composition of kidney stones, and beam-hardening reduction. Against: most questions can be answered with conventional 120 kVp multiphase scanning or MRI, while dual energy brings proprietary post-processing and a learning curve, sometimes with dose rising rather than falling, and limited gain for routine chest and abdominal examinations. Implication: the value depends on the case mix rather than on the physics itself; photon-counting CT (the first unit approved by the FDA in 2021) continues the same question — whether a new physical capability changes patient management, rather than merely producing prettier images.

```mermaid
graph LR
  A[Clinical question] --> B{Need real time}
  B -->|Yes| C[Ultrasound]
  B -->|No| D{Need deep anatomy}
  D -->|Yes| E[CT]
  D -->|No| F[X-ray]
  C --> G[Doppler flow]
  E --> H[HU quantification]
  F --> I[Low dose screening]
```

## 10 個深度問題

1. 由指數衰減律推導 HVL=ln2/μ，並解釋同一組織對軟、硬射束 HVL 為何不同。
   Derive HVL=ln2/μ from the exponential attenuation law, and explain why the HVL of the same tissue differs for soft and hard beams.
2. 為何光電效應 ∝Z³–⁴ 而康普頓近似與 Z 無關？碘造影劑如何因此「點亮」血管？
   Why is the photoelectric effect ∝Z³–⁴ while Compton scattering is approximately independent of Z? How does an iodinated contrast agent thereby "light up" blood vessels?
3. FBP 為何需要斜坡濾波器 |ω|？不用它影像會變成怎樣？
   Why does FBP need the ramp filter |ω|? What would the image become without it?
4. 軸向分辨率為何約 λ/2（更嚴格說與脈衝長度有關）？分辨率與穿透深度如何取捨？
   Why is the axial resolution about λ/2 (more strictly, related to the pulse length)? How are resolution and penetration depth traded off?
5. 都卜勒方程的因子 2 從何而來？θ=90° 與 θ>60° 的實際後果是什麼？
   Where does the factor of 2 in the Doppler equation come from? What are the practical consequences of θ=90° and θ>60°?
6. 脈衝波都卜勒為何混疊？Nyquist 限與 PRF、深度三者如何互相綁定？
   Why does pulsed-wave Doppler alias? How are the Nyquist limit, PRF and depth bound together?
7. 由 I=I₀e^(−μx) 推導 HU，證明 +100 HU 代表比水多約 10% 衰減。
   Derive HU from I=I₀e^(−μx), and prove that +100 HU represents about 10% more attenuation than water.
8. 光電效應為何對成像有利、對劑量不利？能量最終去了哪裡？
   Why is the photoelectric effect favourable for imaging but unfavourable for dose? Where does the energy ultimately go?
9. 束硬化如何形成杯狀與條紋偽影？有哪些校正方法，各自代價是什麼？
   How does beam hardening form cupping and streak artefacts? What correction methods are there, and what does each cost?
10. 以輻射、實時性、軟組織對比、深度、成本、操作者依賴六軸比較三種模態並給建議。
   Compare the three modalities along the six axes of radiation, real-time capability, soft-tissue contrast, depth, cost and operator dependence, and give recommendations.

## Deep Dive 1 X 光管與射束品質 X-ray Tube and Beam Quality

X 光管是真空二極管：鎢燈絲加熱至約 2000–2700 K，熱電子發射服從
Richardson–Dushman 關係，電子被 30–150 kVp 加速撞向旋轉鎢錸陽極。
撞擊產生兩種輻射：制動輻射（bremsstrahlung）是 0 至 kVp 的連續譜，
峰值約在三分之二 kVp 處；特性輻射是內層空位被填補時的離散譜線，
鎢 Kα≈59.3 keV、Kβ≈67.2 keV。效率極低是關鍵數量級：

The X-ray tube is a vacuum diode: a tungsten filament is heated to about 2000–2700 K, thermionic emission follows the Richardson–Dushman relation, and the electrons are accelerated by 30–150 kVp to strike a rotating tungsten–rhenium anode. The impact produces two kinds of radiation: bremsstrahlung is a continuous spectrum from 0 to kVp, peaking at about two-thirds of the kVp; characteristic radiation consists of discrete spectral lines emitted when inner-shell vacancies are filled, with tungsten Kα≈59.3 keV and Kβ≈67.2 keV. The extremely low efficiency is the key order of magnitude:

$$\eta \approx 9\times10^{-10}\, Z\, V$$

變量：η 為電子動能轉 X 光的比例，Z 為靶原子序數（鎢 74），V 為管電壓（伏特）。
例：100 kVp 時 η≈9×10⁻¹⁰×74×100000≈0.0067，即不足 1%，其餘成熱——
這解釋了陽極旋轉、油冷卻與管熱容量額定。射束品質由 kVp 與濾過（mm Al 當量）
共同決定；濾過移除只增加皮膚劑量、不穿透病人的低能光子，現代系統常用
大於 2.5 mm Al 加 0.1–0.5 mm Cu。輸出近似 I∝Z·I_tube·V²，由 mA 與曝光時間
（合稱 mAs）調節。真實案例：乳房攝影改用鉬／銠靶與 25–30 kVp，
讓特性輻射落在約 17–20 keV，正好放大軟組織間微小 μ 差異。

Variables: η is the fraction of the electron kinetic energy converted into X-rays, Z is the atomic number of the target (tungsten 74), and V is the tube voltage (volts). Example: at 100 kVp, η≈9×10⁻¹⁰×74×100000≈0.0067, that is, less than 1%, and the rest becomes heat — this explains anode rotation, oil cooling and tube heat-capacity ratings. Beam quality is determined jointly by kVp and filtration (mm Al equivalent); filtration removes low-energy photons that only increase skin dose without penetrating the patient, and modern systems commonly use more than 2.5 mm Al plus 0.1–0.5 mm Cu. The output is approximately I∝Z·I_tube·V², adjusted by mA and exposure time (together, mAs). Real case: mammography instead uses a molybdenum/rhodium target and 25–30 kVp, so that the characteristic radiation falls at about 17–20 keV, exactly magnifying the small differences in μ between soft tissues.

```mermaid
sequenceDiagram
  participant Cathode
  participant Anode
  participant Patient
  participant Detector
  Cathode->>Anode: Electron beam
  Anode->>Patient: X-ray spectrum
  Patient->>Detector: Transmitted photons
  Detector->>Detector: Log transform
```

## Deep Dive 2 CT 重建流程 CT Reconstruction Pipeline

現代 CT 以約 0.3 s 旋轉 X 光源與弧形探測器（約 900 單元），每轉約 1000 個投影。
流程六步：採集、預處理（壞像素、增益、空氣校準）、對數變換、濾波反投影、
可選迭代細化、後處理（窗寬窗位、多平面重建、三維渲染）。對數變換不可或缺，
因為 Radon 變換要求投影是 μ 的線積分而非原始強度：

Modern CT rotates the X-ray source and an arc-shaped detector (about 900 elements) in about 0.3 s, acquiring about 1000 projections per rotation. The pipeline has six steps: acquisition, preprocessing (bad pixels, gain, air calibration), logarithmic transformation, filtered back projection, optional iterative refinement, and post-processing (window width/level, multiplanar reconstruction, three-dimensional rendering). The logarithmic transform is indispensable, because the Radon transform requires the projection to be a line integral of μ rather than the raw intensity:

$$P_\theta(s)=-\ln\frac{I}{I_0}=\int_{\text{ray}}\mu\,dl$$

變量：dl 為沿射線路徑元。例：穿過 20 cm 水（μ≈0.20 cm⁻¹）時 P=4.0，
I/I₀=e⁻⁴≈0.018，探測器動態範圍必須容納約兩個數量級的強度變化，
這正是 CT 探測器要求高動態範圍與低電子噪聲的原因。影像品質以 MTF 描述
空間分辨率、NPS 描述噪聲紋理、任務型可檢測性 d′ 統合兩者（Samei 2010）。
真實案例：頭部外傷 CT 用骨窗（W≈2000、L≈400）看骨折、腦窗（W≈80、L≈40）
看出血，同一組 HU 數據、兩種臨床問題。

Variables: dl is the path element along the ray. Example: passing through 20 cm of water (μ≈0.20 cm⁻¹) gives P=4.0 and I/I₀=e⁻⁴≈0.018, so the detector dynamic range must accommodate about two orders of magnitude of intensity variation, which is exactly why CT detectors require a high dynamic range and low electronic noise. Image quality is described by the MTF for spatial resolution, the NPS for noise texture, and the task-based detectability d′ integrating the two (Samei 2010). Real case: CT for head injury uses a bone window (W≈2000, L≈400) to look for fractures and a brain window (W≈80, L≈40) to look for haemorrhage — the same set of HU data, two clinical questions.

## Deep Dive 3 超聲探頭與波束形成 Ultrasound Transducers and Beamforming

探頭是壓電陣列（PZT 或弛豫鐵電材料）。發射時脈衝器施加約 ±100 V、2–3 個週期的
射頻脈衝；對各陣元施加不同延遲即可電子轉向與聚焦波束（相控陣）。
接收時回波以不同時間到達各陣元，動態接收聚焦隨深度連續調整延遲，
數碼波束形成把延遲後訊號相加成一條 A 線；128–256 條 A 線拼成一幀，
30–60 fps 即實時影像。分辨率三軸各有主宰因素：

The probe is a piezoelectric array (PZT or relaxor ferroelectric material). On transmission, the pulser applies an RF pulse of about ±100 V lasting 2–3 cycles; applying different delays to each element electronically steers and focuses the beam (phased array). On reception, echoes arrive at the elements at different times, dynamic receive focusing continuously adjusts the delays with depth, and digital beamforming sums the delayed signals into one A-line; 128–256 A-lines make up one frame, and 30–60 fps is real-time imaging. Each of the three resolution axes has its own governing factor:

$$\delta_z\approx\frac{\lambda}{2}=\frac{c}{2f_t},\qquad \delta_{\text{lat}}\approx\lambda\frac{z}{D}$$

變量：z 為深度，D 為有效孔徑。例：5 MHz 時 δz≈1540/(2×5×10⁶)=0.154 mm；
深度 10 cm、孔徑 2 cm 時橫向分辨率約 0.31×5≈1.5 mm，遠差於軸向——
這解釋了為何超聲影像「沿波束銳、橫向糊」，也解釋了聚焦區外影像變差。
真實案例：心臟超聲用 2–3.5 MHz 相控陣穿過肋間小窗看深部心腔，
甲狀腺用 10–15 MHz 線陣換取表淺高分辨率，同一物理、相反取捨。

Variables: z is depth and D is the effective aperture. Example: at 5 MHz, δz≈1540/(2×5×10⁶)=0.154 mm; at a depth of 10 cm with an aperture of 2 cm, the lateral resolution is about 0.31×5≈1.5 mm, far worse than the axial resolution — this explains why ultrasound images are "sharp along the beam and blurry across it", and also why the image degrades outside the focal zone. Real case: cardiac ultrasound uses a 2–3.5 MHz phased array to view the deep cardiac chambers through the small intercostal window, while the thyroid is imaged with a 10–15 MHz linear array in exchange for high superficial resolution — the same physics, opposite trade-offs.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Transmit
  Transmit --> Receive
  Receive --> Beamform
  Beamform --> Display
  Display --> Idle
```

## Deep Dive 4 HU 與定量 CT Quantitative CT

CT 的獨特價值是數值本身有物理意義。骨密度定量（QCT-BMD）在病人下放含已知濃度
羥基磷灰石（0、50、100、200 mg/cm³）的校準體模，HU 與體積骨密度近似線性，
可分鬆質骨與皮質骨，比 DXA 的面積密度更早反映骨質疏鬆變化。
肺氣腫量化用直方圖：正常肺約 −800 至 −700 HU，低於 −950 HU 的體素百分比
即氣腫程度指標（Madani 2007）。碘定量用增強前後 HU 差除以斜率，
120 kVp 下約 25 HU 每 mg/mL。工作例：腫瘤增強前 40 HU、增強後 115 HU，
差 75 HU，碘濃度約 75/25=3.0 mg/mL，提示血供豐富。注意事項：HU 隨 kVp、
重建核、病人體型（束硬化）漂移，定量工作必須有體模校準；
日常品質控制要求水模 HU 穩定在 0±5 HU 內。

The unique value of CT is that the numbers themselves have physical meaning. Quantitative bone densitometry (QCT-BMD) places a calibration phantom containing known concentrations of hydroxyapatite (0, 50, 100, 200 mg/cm³) beneath the patient; HU is approximately linear with volumetric bone density, can separate cancellous from cortical bone, and reflects osteoporotic change earlier than the areal density of DXA. Emphysema quantification uses the histogram: normal lung is about −800 to −700 HU, and the percentage of voxels below −950 HU is an index of the degree of emphysema (Madani 2007). Iodine quantification divides the HU difference before and after enhancement by the slope, about 25 HU per mg/mL at 120 kVp. Worked example: a tumour measures 40 HU before enhancement and 115 HU after, a difference of 75 HU, giving an iodine concentration of about 75/25=3.0 mg/mL, suggesting a rich blood supply. Caution: HU drifts with kVp, reconstruction kernel and patient size (beam hardening), so quantitative work must have phantom calibration; routine quality control requires the HU of a water phantom to be stable within 0±5 HU.

| 組織 Tissue | HU 範圍 | 臨床提示 |
|---|---|---|
| 空氣 Air | −1000 | 肺、腸氣 |
| 脂肪 Fat | −100 至 −50 | 脂肪瘤、腎上腺腺瘤 |
| 水 Water | 0 | 囊腫近水密度 |
| 肌肉 Muscle | +35 至 +55 | 軟組織基準 |
| 凝血 Clot | +60 至 +100 | 急性出血 |
| 皮質骨 Cortical bone | +700 至 +3000 | 骨折、鈣化 |

## Deep Dive 5 生物效應、劑量與 ALARA Bioeffects and Dose

電離輻射風險分兩類。隨機效應（stochastic）無閾值，癌症概率近似與劑量成正比
（線性無閾值模型），ICRP 2007 給出的標稱致命癌風險約每西弗 5%。
確定性效應（deterministic）有閾值：皮膚紅斑約 2 Gy、脫髮約 3 Gy、
白內障閾值約 0.5 Gy。典型有效劑量數量級：胸片 PA 約 0.02 mSv、
乳房攝影約 0.4 mSv、頭部 CT 約 2 mSv、胸部 CT 約 7 mSv、
腹盆 CT 約 10–20 mSv。CT 劑量指標：

Ionising-radiation risk falls into two classes. Stochastic effects have no threshold, and the probability of cancer is approximately proportional to dose (the linear no-threshold model); ICRP 2007 gives a nominal fatal-cancer risk of about 5% per sievert. Deterministic effects have thresholds: skin erythema at about 2 Gy, hair loss at about 3 Gy, and a cataract threshold of about 0.5 Gy. Typical orders of magnitude of effective dose: PA chest radiograph about 0.02 mSv, mammography about 0.4 mSv, head CT about 2 mSv, chest CT about 7 mSv, and abdomen–pelvis CT about 10–20 mSv. CT dose indices:

$$E \approx k \times \mathrm{DLP},\qquad \mathrm{DLP}=\mathrm{CTDI}_{\mathrm{vol}}\times L$$

變量：CTDI_vol 為體積 CT 劑量指數（mGy），L 為掃描長度（cm），
k 為部位係數（成人胸部約 0.014、腹部約 0.015 mSv 每 mGy·cm）。
例：胸部 CT 的 DLP=500 mGy·cm，E≈0.014×500=7 mSv，與上表一致。
ALARA（合理可達盡低）操作化為三步：檢查合理化（適應證）、技術最優化
（kVp、mAs、迭代重建、掃描範圍）、劑量限值（職業人員 20 mSv/年）。
超聲無電離輻射，但 TI/MI 顯示提醒熱與機械效應仍需留意。

Variables: CTDI_vol is the volume CT dose index (mGy), L is the scan length (cm), and k is a region coefficient (adult chest about 0.014, abdomen about 0.015 mSv per mGy·cm). Example: for a chest CT with DLP=500 mGy·cm, E≈0.014×500=7 mSv, consistent with the figures above. ALARA (as low as reasonably achievable) is operationalised in three steps: justification of the examination (indication), optimisation of technique (kVp, mAs, iterative reconstruction, scan range), and dose limits (20 mSv/year for occupational personnel). Ultrasound involves no ionising radiation, but the TI/MI display is a reminder that thermal and mechanical effects still need attention.

```mermaid
classDiagram
  class Modality
  class Xray
  class CT
  class Ultrasound
  Modality <|-- Xray
  Modality <|-- CT
  Modality <|-- Ultrasound
  class Patient
  Modality --> Patient
```

## 詳解 1 HVL 推導與軟硬射束

由 I=I₀e^(−μx)，令 I/I₀=1/2，取自然對數得 −ln2=−μ·HVL，故 HVL=ln2/μ≈0.693/μ。
肌肉在 60 keV 時 μ≈0.22 cm⁻¹，HVL≈0.693/0.22≈3.15 cm；能量升至約 120 keV，
光電成分按 E⁻³ 急跌、總 μ 約降至四分之一量級，HVL 增至約 12 cm。
物理直覺：軟射束光子易被吸收、穿透差但對比高，適合乳房攝影（25–30 kVp）；
硬射束穿透 20 cm 以上胸廓，適合胸片（約 120 kVp）。多色束穿過組織時
低能成分先被移除，平均能量上升、有效 μ 下降、HVL 變長，這就是束硬化，
也是「HVL 隨深度改變」的原因——單一 μ 只是有效近似。

From I=I₀e^(−μx), setting I/I₀=1/2 and taking natural logarithms gives −ln2=−μ·HVL, so HVL=ln2/μ≈0.693/μ. For muscle at 60 keV, μ≈0.22 cm⁻¹ and HVL≈0.693/0.22≈3.15 cm; when the energy rises to about 120 keV, the photoelectric component falls steeply as E⁻³, the total μ drops to roughly a quarter of its former order of magnitude, and the HVL increases to about 12 cm. Physical intuition: photons in a soft beam are readily absorbed, with poor penetration but high contrast, suiting mammography (25–30 kVp); a hard beam penetrates a thorax more than 20 cm thick, suiting chest radiography (about 120 kVp). As a polychromatic beam passes through tissue, the low-energy components are removed first, the mean energy rises, the effective μ falls and the HVL lengthens; this is beam hardening, and it is also the reason why "the HVL changes with depth" — a single μ is only an effective approximation.

## 詳解 2 光電 Z 依賴與碘造影

光電效應是光子與緊束縛內層電子的相互作用，核電荷越大、電子束縛越緊，
截面以 Z³–⁴ 增長、隨 E³ 下跌。康普頓散射對象是近自由的外層電子，
每原子截面近似正比電子數 Z，換算到每克物質後各軟組織相近，故幾乎不產生
組織間對比，只產生散射噪聲。數值：骨與肌肉 (13.8/7.4)³≈6.5 倍（Z⁴ 則約 12 倍，
實際指數在 3–4 之間）；碘 Z=53，(53/7.4)^3.5≈980 倍。碘在血液中即使只有
數 mg/mL，混合後的有效 μ 仍明顯上升，HU 增加數百，血管因此「點亮」。
碘 K 邊緣 33.2 keV 也解釋了為何低 kVp（80–100）CT 血管造影對比更強：
光子能量更接近 K 邊緣上方，光電截面更大。

The photoelectric effect is the interaction of a photon with a tightly bound inner-shell electron; the greater the nuclear charge, the more tightly the electron is bound, and the cross-section grows as Z³–⁴ and falls as E³. The targets of Compton scattering are nearly free outer-shell electrons; the cross-section per atom is approximately proportional to the number of electrons, Z, and when converted to per gram of material the various soft tissues are similar, so it produces almost no contrast between tissues, only scattered noise. Numerically: bone versus muscle gives (13.8/7.4)³≈6.5 (with Z⁴, about 12; the actual exponent lies between 3 and 4); iodine has Z=53, and (53/7.4)^3.5≈980. Even when iodine is present in blood at only a few mg/mL, the effective μ after mixing still rises markedly, HU increases by several hundred, and the blood vessels are thereby "lit up". The iodine K edge at 33.2 keV also explains why low-kVp (80–100) CT angiography has stronger contrast: the photon energy is closer to just above the K edge, and the photoelectric cross-section is larger.

## 詳解 3 斜坡濾波器的由來

反投影把每條投影沿原角度「抹」回影像平面。單一點源的反投影在平面上形成
1/r 型模糊（星狀拖尾），因為極座標取樣在頻率空間中心密、外圍疏，
等效加權為 1/|ω|。傅立葉切片定理要求每個頻率成分權重均勻，
故投影先乘 |ω|（斜坡濾波）再反投影，兩者相消得回原物體。
不用濾波器：影像嚴重模糊、亮點周圍 1/r 光暈、邊緣消失。
但 |ω| 無上限放大高頻噪聲，實務上乘 apodization 窗（Hann、Shepp–Logan 等）
形成不同重建核：銳利核保邊緣但噪聲大，柔和核噪聲小但糊——
這正是「骨核」與「軟組織核」存在的理由。

Back projection "smears" each projection back across the image plane along its original angle. The back projection of a single point source forms a 1/r-type blur in the plane (star-like tails), because polar-coordinate sampling is dense at the centre of frequency space and sparse at the periphery, with an equivalent weighting of 1/|ω|. The Fourier slice theorem requires every frequency component to be weighted uniformly, so the projection is first multiplied by |ω| (ramp filtering) and then back-projected, and the two cancel to recover the original object. Without the filter: the image is severely blurred, bright points are surrounded by a 1/r halo, and edges disappear. But |ω| amplifies high-frequency noise without limit, so in practice it is multiplied by an apodisation window (Hann, Shepp–Logan, etc.) to form different reconstruction kernels: a sharp kernel preserves edges but has large noise, while a smooth kernel has small noise but is blurry — this is exactly the reason why "bone kernels" and "soft-tissue kernels" exist.

## 詳解 4 軸向分辨率與穿透取捨

探頭髮射 2–3 週期短脈衝，空間長度 L=Nλ。兩反射體回波不重疊的條件是
距離差使往返路程差至少約一個脈衝長度；理想化取 N≈1 時 δz≈λ/2=c/(2f_t)，
實務 N=2–3 時約為 λ 至 1.5λ，λ/2 是下限量級。計算：2 MHz 心臟探頭
δz≈1540/(4×10⁶)=0.385 mm；7.5 MHz 血管探頭約 0.103 mm；
15 MHz 表淺探頭約 0.051 mm。代價在衰減：軟組織衰減約 0.5 dB/cm/MHz，
10 MHz 穿 10 cm 往返損失約 100 dB，訊號淹沒於噪聲；
2 MHz 同深度只損失約 20 dB。故口訣：深部用低頻、表淺用高頻，
先滿足穿透、再追求分辨率。

The probe transmits a short pulse of 2–3 cycles, with spatial length L=Nλ. The condition for the echoes from two reflectors not to overlap is that their separation makes the round-trip path difference at least about one pulse length; idealising with N≈1 gives δz≈λ/2=c/(2f_t), while in practice with N=2–3 it is about λ to 1.5λ, so λ/2 is a lower-bound order of magnitude. Calculations: a 2 MHz cardiac probe gives δz≈1540/(4×10⁶)=0.385 mm; a 7.5 MHz vascular probe about 0.103 mm; and a 15 MHz superficial probe about 0.051 mm. The cost lies in attenuation: soft-tissue attenuation is about 0.5 dB/cm/MHz, so 10 MHz travelling 10 cm round trip loses about 100 dB and the signal is buried in noise; 2 MHz at the same depth loses only about 20 dB. Hence the mnemonic: use low frequency for deep structures and high frequency for superficial ones, satisfying penetration first and pursuing resolution second.

## 詳解 5 都卜勒因子 2 與角度

紅血球先以運動接收者身份接收波（第一次頻移），再以運動聲源身份反射波
（第二次頻移），兩次近似相等，相加得 Δf=2f_t v cosθ/c。
cosθ 只取速度沿波束的分量。例：3 MHz、v=0.4 m/s、θ=45°，
Δf=2×3×10⁶×0.4×0.707/1540≈1102 Hz。θ=90° 時 cosθ=0，無論流速多快
頻移為零，探頭與血管垂直是掃描大忌。θ>60° 時 cosθ<0.5，
角度誤差被 1/cosθ 放大：θ=70° 附近 1° 誤差造成約 5–6% 速度誤差，
故臨床規範要求 θ≤60° 並作角度校正；估算狹窄程度的峰值流速尤其敏感。

A red blood cell first receives the wave as a moving receiver (the first frequency shift) and then reflects it as a moving source (the second frequency shift); the two are approximately equal, and adding them gives Δf=2f_t v cosθ/c. The cosθ term takes only the component of velocity along the beam. Example: at 3 MHz with v=0.4 m/s and θ=45°, Δf=2×3×10⁶×0.4×0.707/1540≈1102 Hz. At θ=90°, cosθ=0 and the frequency shift is zero however fast the flow; having the probe perpendicular to the vessel is a cardinal scanning error. At θ>60°, cosθ<0.5 and angle errors are amplified by 1/cosθ: near θ=70°, a 1° error causes about a 5–6% velocity error, so clinical standards require θ≤60° with angle correction; peak velocities used to estimate the degree of stenosis are especially sensitive.

## 詳解 6 混疊、Nyquist 與 PRF

脈衝波都卜勒以 PRF 取樣回波相位，取樣定理要求 PRF≥2Δf_max，
Nyquist 限即 PRF/2；超過時頻譜「摺疊」到反方向，看似逆流。
PRF 又受深度綁定：須等最深回波返回才發下一脈衝，PRF_max=c/(2d)。
例：Δf_max=5 kHz 需 PRF≥10 kHz；但深度 20 cm 時
PRF_max=1540/0.40=3850 Hz，Nyquist 只有 1925 Hz，必然混疊。
解法：減小深度、降低 f_t（Δf 隨之減小）、移基線（baseline shift），
或改用連續波都卜勒——無 PRF 故不混疊，但失去深度分辨，
適合主動脈瓣狹窄約 4 m/s 的高速射流。

Pulsed-wave Doppler samples the echo phase at the PRF, and the sampling theorem requires PRF≥2Δf_max, with the Nyquist limit being PRF/2; beyond this the spectrum "folds" into the opposite direction and looks like reversed flow. The PRF is in turn bound by depth: one must wait for the deepest echo to return before transmitting the next pulse, so PRF_max=c/(2d). Example: Δf_max=5 kHz requires PRF≥10 kHz; but at a depth of 20 cm, PRF_max=1540/0.40=3850 Hz and the Nyquist limit is only 1925 Hz, so aliasing is inevitable. Solutions: reduce the depth, lower f_t (Δf decreases accordingly), shift the baseline, or switch to continuous-wave Doppler — which has no PRF and therefore does not alias, but loses depth resolution, suiting the high-velocity jet of about 4 m/s in aortic stenosis.

## 詳解 7 HU 推導與 +100 HU 的意義

由 I=I₀e^(−μx) 得 μ=−(1/x)ln(I/I₀)，CT 重建出每像素 μ 後與水比較：
HU=1000(μ−μ_w)/μ_w=1000(μ/μ_w−1)。HU=+100 時 μ/μ_w=1.10，
即衰減係數比水大 10%。工作例（修正數量級）：病灶 μ=0.242 cm⁻¹、
水 μ_w=0.220 cm⁻¹，HU=1000×0.022/0.220=+100。注意 μ 必須用真實量級
（約 0.2 cm⁻¹），若誤用 0.025 與 0.020 會得到 +250 HU 但物理上不合理。
線性標尺使 CT 可定量：骨密度、碘濃度、肺氣腫比例都建基於此；
但 HU 隨 kVp 與束硬化漂移，跨掃描儀比較須校準。

From I=I₀e^(−μx) one obtains μ=−(1/x)ln(I/I₀); after CT reconstructs μ for each pixel it compares it with water: HU=1000(μ−μ_w)/μ_w=1000(μ/μ_w−1). At HU=+100, μ/μ_w=1.10, that is, the attenuation coefficient is 10% greater than that of water. Worked example (with the order of magnitude corrected): a lesion with μ=0.242 cm⁻¹ and water with μ_w=0.220 cm⁻¹ gives HU=1000×0.022/0.220=+100. Note that μ must be of a realistic order of magnitude (about 0.2 cm⁻¹); mistakenly using 0.025 and 0.020 would give +250 HU, which is physically unreasonable. The linear scale makes CT quantitative: bone density, iodine concentration and the proportion of emphysema are all based on it; but HU drifts with kVp and beam hardening, so comparisons across scanners require calibration.

## 詳解 8 光電效應的成像—劑量悖論

光電吸收把光子全部能量交給光電子，電子在微米尺度內耗散能量，
即能量沉積在病人體內形成劑量，尤其骨髓與高 Z 界面附近。
但正因為「全有或全無」，高 Z 區域光子被完全移除、低 Z 區域通過，
對比最乾淨。康普頓散射只轉移部分能量，散射光子偏離原路徑，
有的仍到達探測器卻落在錯誤位置，形成霧狀噪聲——付出劑量卻不帶資訊。
理想成像是純光電吸收，但軟組織在約 80 keV 以上康普頓已主導，
故實務靠防散射濾線柵、準直與較高 kVp 在對比、劑量、散射之間平衡。
兒童與乳腺組織對劑量更敏感，參數選擇更保守。

Photoelectric absorption hands the photon's entire energy to the photoelectron, and the electron dissipates its energy over a micrometre scale, so the energy is deposited in the patient's body as dose, especially in bone marrow and near high-Z interfaces. But precisely because it is "all or nothing", photons are completely removed in high-Z regions and pass through low-Z regions, giving the cleanest contrast. Compton scattering transfers only part of the energy, and the scattered photon deviates from its original path; some still reach the detector but land in the wrong position, forming fog-like noise — dose is paid but no information is carried. Ideal imaging would be pure photoelectric absorption, but in soft tissue Compton scattering already dominates above about 80 keV, so in practice one relies on anti-scatter grids, collimation and higher kVp to balance contrast, dose and scatter. Children and breast tissue are more sensitive to dose, so parameter choices are more conservative.

## 詳解 9 束硬化偽影與校正

120 kVp 管產生的能譜約 40–120 keV。穿過組織時低能光子按 μ(E) 較大而
先被吸收，射束平均能量隨路徑上升（硬化）。重建算法假設單一 μ，
於是穿過最厚路徑的中心射線被低估 μ，影像中心偏暗，稱杯狀偽影（cupping）；
兩塊緻密骨之間的射線硬化最嚴重，產生暗帶條紋。校正四法：
一、蝶形濾過器（bowtie filter）預先硬化邊緣射束並均勻化強度；
二、水等效線性化校準，把測量值按路徑長度修正；
三、迭代式束硬化校正，分割骨後重算；
四、雙能 CT 合成單能量影像，原理上最徹底但設備與流程成本高。
現代掃描儀前兩者已內建，杯狀偽影少見，顱底等骨密集區仍最易出現。

The spectrum produced by a 120 kVp tube spans about 40–120 keV. As it passes through tissue, the low-energy photons, for which μ(E) is larger, are absorbed first, and the mean energy of the beam rises with path length (hardening). The reconstruction algorithm assumes a single μ, so the central rays passing through the thickest path have their μ underestimated and the centre of the image appears darker, which is called the cupping artefact; rays passing between two pieces of dense bone harden the most, producing dark-band streaks. There are four correction methods: first, a bowtie filter pre-hardens the peripheral rays and evens out the intensity; second, water-equivalent linearisation calibration corrects the measured values according to path length; third, iterative beam-hardening correction segments bone and recomputes; fourth, dual-energy CT synthesises monoenergetic images, which is in principle the most thorough but costly in equipment and workflow. In modern scanners the first two are already built in and cupping artefacts are uncommon, but bone-dense regions such as the skull base remain the most prone to them.

## 詳解 10 三模態六軸比較與選擇

| 軸線 | X 光 | CT | 超聲 |
|---|---|---|---|
| 電離輻射 | 有，低（胸片約 0.02 mSv） | 有，較高（約 2–20 mSv） | 無 |
| 實時性 | 靜態 | 近實時重建、非連續 | 實時，大於 30 fps |
| 軟組織對比 | 差 | 良好，HU 定量 | 優秀且動態 |
| 深度 | 全身 | 全身 | 約 25 cm 內，受氣體骨骼阻擋 |
| 成本 | 極低 | 中高 | 低，可床邊 |
| 操作者依賴 | 低 | 低 | 高 |

情境建議：肢體骨折篩查用 X 光，快而足夠；頭部外傷、中風、內出血用 CT，
速度與骨／血對比俱佳；產科、膽囊、FAST 創傷評估、血管血流用超聲，
無輻射加都卜勒；癌症分期與肺結節用 CT；引流置管導引與重複檢查用超聲。
總原則是 ALARA 的臨床版：用能回答問題的最低輻射模態，
而不是用最先進的模態回答所有問題。

Scenario recommendations: use X-ray for limb-fracture screening, which is fast and sufficient; use CT for head injury, stroke and internal bleeding, where speed and bone/blood contrast are both excellent; use ultrasound for obstetrics, the gallbladder, FAST trauma assessment and vascular blood flow, with no radiation plus Doppler; use CT for cancer staging and pulmonary nodules; and use ultrasound for drainage-catheter guidance and repeated examinations. The general principle is the clinical version of ALARA: use the lowest-radiation modality that can answer the question, rather than using the most advanced modality to answer every question.

## 自測計算題 Self-Test Calculations

1. 6 cm 組織 μ=0.30 cm⁻¹、入射 800 單位，出射強度？
   解：I=800e^(−1.8)=800×0.165≈132 單位；HVL=2.31 cm，6 cm≈2.6 HVL，2^(−2.6)≈0.165 一致。
   Solution: I=800e^(−1.8)=800×0.165≈132 units; HVL=2.31 cm, 6 cm≈2.6 HVL, and 2^(−2.6)≈0.165, which is consistent. (Question: for 6 cm of tissue with μ=0.30 cm⁻¹ and an incident intensity of 800 units, what is the transmitted intensity?)
2. 肌肉 Z₁=1.71 MRayl、骨 Z₂=6.8 MRayl，反射係數？
   解：R=((6.8−1.71)/(6.8+1.71))²=(0.598)²≈0.358，即 35.8% 能量反射。
   Solution: R=((6.8−1.71)/(6.8+1.71))²=(0.598)²≈0.358, that is, 35.8% of the energy is reflected. (Question: with muscle Z₁=1.71 MRayl and bone Z₂=6.8 MRayl, what is the reflection coefficient?)
3. 軟組織 ρ=1060 kg/m³、c=1540 m/s，聲阻抗？
   解：Z=1060×1540≈1.63×10⁶ Rayl=1.63 MRayl。
   Solution: Z=1060×1540≈1.63×10⁶ Rayl=1.63 MRayl. (Question: for soft tissue with ρ=1060 kg/m³ and c=1540 m/s, what is the acoustic impedance?)
4. 80 kVp 射束在鋁中 HVL=2.5 mm，μ 為何？加濾過後有效 μ 降至 0.7 倍，新 HVL？
   解：μ=0.693/0.25=2.77 cm⁻¹；新 μ=1.94 cm⁻¹，新 HVL=0.693/1.94≈3.57 mm。
   Solution: μ=0.693/0.25=2.77 cm⁻¹; the new μ is 1.94 cm⁻¹ and the new HVL=0.693/1.94≈3.57 mm. (Question: an 80 kVp beam has HVL=2.5 mm in aluminium; what is μ? After added filtration the effective μ falls to 0.7 times its value; what is the new HVL?)
5. CT 投影 1200 個角度，角取樣限制的矩陣上限？
   解：N_θ≥πN/2，故 N≤2×1200/π≈764，實務另受探測器單元數限制。
   Solution: N_θ≥πN/2, so N≤2×1200/π≈764, and in practice it is further limited by the number of detector elements. (Question: with 1200 projection angles in CT, what is the upper limit on the matrix imposed by angular sampling?)

```mermaid
flowchart LR
  A[Quiz attempt] --> B[Check units]
  B --> C[Estimate magnitude]
  C --> D[Compare 詳解]
  D --> E{Correct reasoning}
  E -->|Yes| F[Next topic]
  E -->|No| G[Review model]
  G --> A
```

## 總結 Summary

本週一條主線貫穿三種模態：影像對比來自物理相互作用的差異——
X 光看 μ 與 Z、CT 把 μ 線性化成 HU 並用投影幾何重建、
超聲看聲阻抗界面與都卜勒頻移。掌握指數衰減、Z 冪次、斜坡濾波、
λ/2 分辨率與 Nyquist 限五個數量級工具，再以 ALARA 做模態選擇，
即達到 BMED3501 本週的考核核心：由方程推到臨床決策。

One main thread runs through the three modalities this week: image contrast comes from differences in physical interaction — X-ray looks at μ and Z, CT linearises μ into HU and reconstructs using projection geometry, and ultrasound looks at acoustic-impedance interfaces and the Doppler shift. Master the five order-of-magnitude tools of exponential attenuation, the Z power law, ramp filtering, λ/2 resolution and the Nyquist limit, and then use ALARA to choose the modality, and you reach the core of this week's BMED3501 assessment: moving from equations to clinical decisions.

參考學者與年份（正文已引）：Lambert 1760、Doppler 1842、Beer 1852、
Radon 1917、Langevin 1917、Cormack 1963、Ramachandran 1971、
Hounsfield 1973、Brooks 1976、Curry 1990、Hubbell 2004、
Brenner 2007、Madani 2007、Samei 2010、Abramowicz 2013、
Marin 2014、McCollough 2015。

Scholars and years cited (already cited in the main text): Lambert 1760, Doppler 1842, Beer 1852, Radon 1917, Langevin 1917, Cormack 1963, Ramachandran 1971, Hounsfield 1973, Brooks 1976, Curry 1990, Hubbell 2004, Brenner 2007, Madani 2007, Samei 2010, Abramowicz 2013, Marin 2014, McCollough 2015.
