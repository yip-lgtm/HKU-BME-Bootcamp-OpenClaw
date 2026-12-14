# Week 17 Notes — Medical Imaging I (X-ray, CT, Ultrasound) 醫學影像一

> **Course 課程**：BMED3501 — Medical Imaging 醫學影像
> **Course**: BMED3501 — Medical Imaging.
> **Week 週次**：17 of 24 | **Phase 階段**：3 (Core BME Applications 生物醫學工程核心應用)
> **Week**: 17 of 24 | **Phase**: 3 (Core BME Applications).
> **Prerequisites 先修**：Physics 物理（electricity 電學、waves 波動）、signal processing basics 訊號處理基礎、Fourier transform 傅立葉變換
> **Prerequisites**: Physics (electricity, waves), signal processing basics, and the Fourier transform.
> **CE advantage 電腦工程優勢**：線性系統與傅立葉分析可直接遷移到 CT reconstruction（電腦斷層重建）與 ultrasound beamforming（超聲波束形成）。
> **CE advantage**: Linear systems and Fourier analysis transfer directly to CT reconstruction and ultrasound beamforming.

本週的主線不是背誦儀器名稱，而是理解三種影像如何把人體內部不可見的物理量，轉換成可量測、可重建、可判讀的訊號。X 光利用不同組織對光子的衰減差異形成投影；CT 從多角度投影反推出每個體素的衰減係數；超聲則發射聲脈衝，接收界面反射的回波，再以時間換算深度、以頻移換算血流速度。三者表面上儀器完全不同，底層卻共享同一套工程語言：訊號產生、與組織作用、探測、噪聲、重建與影像品質取捨。讀完本週，應能由方程式預測改變管電壓、探頭頻率或劑量後，影像對比、解析度、穿透深度與噪聲會如何變化，並能判斷某個臨床問題應選哪一種模態。

The main thread this week is not memorising instrument names, but understanding how three kinds of imaging convert physical quantities that are invisible inside the human body into signals that can be measured, reconstructed, and interpreted. X-rays form a projection by exploiting differences in how different tissues attenuate photons; CT infers the attenuation coefficient of each voxel from projections at many angles; ultrasound emits acoustic pulses, receives echoes reflected from interfaces, then converts time into depth and frequency shift into blood-flow velocity. Superficially, the three instruments are completely different, yet underneath they share the same engineering language: signal generation, interaction with tissue, detection, noise, reconstruction, and image-quality trade-offs. After studying this week, you should be able to use the equations to predict how image contrast, resolution, penetration depth, and noise will change when tube voltage, probe frequency, or dose is changed, and to judge which modality should be chosen for a given clinical problem.

## 中英對照術語表 Terminology

| 中文 | English | 本週核心意義 |
|---|---|---|
| 衰減 | attenuation | 光子或聲波穿過組織後強度下降 |
| 線性衰減係數 | linear attenuation coefficient, μ | 每單位長度的衰減機率，單位 cm⁻¹ |
| 質量衰減係數 | mass attenuation coefficient, μ/ρ | 除去密度影響後的衰減，單位 cm²/g |
| 半值層 | half-value layer, HVL | 使強度降至一半所需厚度 |
| 光電效應 | photoelectric effect | 光子被內層電子完全吸收，強烈依賴原子序 |
| 康普頓散射 | Compton scattering | 光子與外層電子碰撞後改變方向 |
| 韌致輻射 | bremsstrahlung | 電子受原子核電場減速而產生的連續能譜 |
| 特徵輻射 | characteristic radiation | 內層電子空位被填補時放出的離散能量光子 |
| 電腦斷層掃描 | computed tomography, CT | 由多角度投影重建橫切面衰減圖 |
| 亨斯菲爾德單位 | Hounsfield unit, HU | 以水為零點的 CT 數值標尺 |
| 拉東變換 | Radon transform | 二維函數沿直線的線積分集合 |
| 濾波反投影 | filtered back projection, FBP | 先濾波、再反投影的經典 CT 重建法 |
| 斜面濾波器 | ramp filter | 頻域中乘以 \|ω\| 的高通權重 |
| 聲阻抗 | acoustic impedance, Z | 密度乘以聲速，Z = ρc |
| 脈衝回波 | pulse-echo | 發射短脈衝並以回波時間定位界面 |
| 都卜勒頻移 | Doppler shift | 運動反射體造成的接收頻率改變 |
| 脈衝重複頻率 | pulse repetition frequency, PRF | 每秒發射脈衝的次數 |
| 混疊 | aliasing | 取樣不足使高速度被誤讀為低速或反向 |
| 點擴散函數 | point spread function, PSF | 系統對理想點源的模糊響應 |
| 調制傳遞函數 | modulation transfer function, MTF | 各空間頻率對比保留比例 |
| 對比雜訊比 | contrast-to-noise ratio, CNR | 物體與背景差異相對於噪聲的大小 |
| 偵測量子效率 | detective quantum efficiency, DQE | 輸出與輸入訊噪比平方之比 |
| 合理抑低原則 | ALARA | 在合理可行範圍內把輻射劑量降至最低 |

## 5 個核心心智模型

### 模型 1：衰減即編碼 — X 光把組織差異寫進光子數目

- **學者與年份**：Roentgen 1895 發現 X 射線；其後 Bushberg 2012 系統整理了診斷影像物理。

  **Scholars and years**: Roentgen (1895) discovered X-rays; Bushberg (2012) subsequently systematised diagnostic imaging physics.

- **機制 Mechanism**：X 光管中高速電子撞擊鎢靶（tungsten, Z = 74），減速產生 bremsstrahlung 連續能譜；電子擊出 K 層電子後，外層電子躍遷填補空位，產生 characteristic radiation 離散峰。光子穿過人體時，photoelectric effect 使光子被完全吸收，機率約與 Z³/E³ 成正比；Compton scattering 則使光子偏折，機率主要隨電子密度變化。骨的等效原子序約 13.8、軟組織約 7.4，因此低能量下骨吸收遠多於軟組織，投影影像便出現明暗對比。Pair production 需光子能量高於 1.022 MeV，在診斷範圍 30–150 keV 可忽略。

  **Mechanism**: In an X-ray tube, high-speed electrons strike a tungsten target (tungsten, Z = 74) and decelerate, producing a bremsstrahlung continuous spectrum; after an electron knocks out a K-shell electron, an outer-shell electron transitions down to fill the vacancy, producing discrete characteristic-radiation peaks. As photons pass through the body, the photoelectric effect causes a photon to be completely absorbed, with probability approximately proportional to Z³/E³; Compton scattering deflects the photon, with probability varying mainly with electron density. The effective atomic number of bone is about 13.8 and that of soft tissue about 7.4, so at low energy bone absorbs far more than soft tissue, producing bright–dark contrast in the projection image. Pair production requires photon energy above 1.022 MeV and can be ignored in the diagnostic range of 30–150 keV.

- **BME 應用**：選擇 kVp 與濾過以平衡對比和劑量；設計鉛圍裙與機房屏蔽；使用碘（Z = 53）或鋇造影劑提高血管與腸道衰減；以 ALARA 原則最佳化曝光。

  **BME applications**: Choosing kVp and filtration to balance contrast and dose; designing lead aprons and room shielding; using iodine (Z = 53) or barium contrast agents to increase attenuation in blood vessels and the bowel; and optimising exposure under the ALARA principle.

- **具體數字**：60 keV 附近，水的 μ 約 0.20 cm⁻¹，緻密骨約 0.65 cm⁻¹；穿過 5 cm 水後強度剩 e⁻¹·⁰ ≈ 37%，穿過 5 cm 骨只剩 e⁻³·²⁵ ≈ 3.9%。碘的 K 邊緣為 33.2 keV，剛高於此能量的光子被碘強烈吸收，這正是 CT 血管造影選用約 70–80 kVp 提高碘對比的物理原因。

  **Specific numbers**: Near 60 keV, the μ of water is about 0.20 cm⁻¹ and that of dense bone about 0.65 cm⁻¹; after passing through 5 cm of water, the intensity remaining is e⁻¹·⁰ ≈ 37%, whereas after passing through 5 cm of bone only e⁻³·²⁵ ≈ 3.9% remains. The K edge of iodine is 33.2 keV, and photons just above this energy are strongly absorbed by iodine; this is precisely the physical reason why CT angiography uses about 70–80 kVp to increase iodine contrast.


### 模型 2：投影的逆問題 — CT 是在解一組線積分方程

- **學者與年份**：Radon 1917 提出線積分變換；Cormack 1963 建立重建的數學基礎；Hounsfield 1973 發表第一台臨床 CT。

  **Scholars and years**: Radon (1917) proposed the line-integral transform; Cormack (1963) established the mathematical foundations of reconstruction; Hounsfield (1973) published the first clinical CT scanner.

- **機制 Mechanism**：單張 X 光是三維衰減沿射線方向的積分，深度資訊被壓扁。CT 讓射線源與探測器繞病人旋轉，在上千個角度量測線積分 p(r, θ)，再以 filtered back projection 或 iterative reconstruction 反推出每個體素的 μ。因為反投影本身會把每個投影沿射線抹開造成 1/r 型模糊，必須先以 ramp filter \|ω\| 放大高空間頻率補償。重建出的 μ 再換算為 HU，使空氣為 −1000、水為 0、緻密骨約 +600 至 +1000，數值跨機器可比較。

  **Mechanism**: A single X-ray image is the integral of three-dimensional attenuation along the ray direction, so depth information is flattened. CT rotates the X-ray source and detector around the patient, measures line integrals p(r, θ) at thousands of angles, and then uses filtered back projection or iterative reconstruction to infer the μ of each voxel. Because back projection itself smears each projection back along the ray, causing 1/r-type blur, a ramp filter |ω| must first be applied to amplify high spatial frequencies in compensation. The reconstructed μ is then converted to HU, making air −1000, water 0, and dense bone about +600 to +1000, so the values are comparable across machines.

- **BME 應用**：冠狀動脈 CTA、CT 灌注、肺結節偵測、放射治療劑量計算（HU 轉電子密度）、雙能量 CT 物質分解。

  **BME applications**: Coronary CTA, CT perfusion, pulmonary nodule detection, radiotherapy dose calculation (converting HU to electron density), and dual-energy CT material decomposition.

- **具體數字**：現代 MDCT 有 64–320 排探測器，旋轉一圈約 0.25–0.5 秒，平面解析度約 0.5–1.0 mm，層厚可薄至 0.5 mm；典型腹部 CT 的 CTDIvol 約 5–30 mGy。脂肪約 −60 至 −100 HU，新鮮血液約 +50 至 +70 HU，碘造影後血管可達 +200 至 +400 HU。

  **Specific numbers**: A modern MDCT has 64–320 rows of detectors, rotates once in about 0.25–0.5 seconds, has in-plane resolution of about 0.5–1.0 mm, and can have slice thickness as thin as 0.5 mm; the CTDIvol of a typical abdominal CT is about 5–30 mGy. Fat is about −60 to −100 HU, fresh blood about +50 to +70 HU, and blood vessels after iodine contrast can reach +200 to +400 HU.


### 模型 3：界面反射即影像 — 超聲只看見聲阻抗的變化

- **學者與年份**：Wells 1969 系統化醫用超聲物理；Kremkau 2006 整理了診斷超聲的臨床物理。

  **Scholars and years**: Wells (1969) systematised medical ultrasound physics; Kremkau (2006) compiled the clinical physics of diagnostic ultrasound.

- **機制 Mechanism**：探頭壓電晶體發射 2–15 MHz 短脈衝。聲波在均勻介質中直行，遇到聲阻抗 Z = ρc 不同的界面時部分反射；回波返回時間乘以假設聲速 1540 m/s 再除以二，得到界面深度。影像亮度來自反射強度與散射，因此超聲顯示的不是組織本身，而是阻抗不連續處與散射體分布。軟組織彼此 Z 接近，反射只有百分之幾，恰好讓大部分能量繼續深入；骨與空氣的 Z 與組織相差懸殊，幾乎全反射，後方形成聲影或完全看不見。

  **Mechanism**: The piezoelectric crystal in the probe emits short pulses at 2–15 MHz. Sound travels in a straight line through a homogeneous medium and is partly reflected when it encounters an interface with different acoustic impedance Z = ρc; the echo return time, multiplied by the assumed speed of sound of 1540 m/s and divided by two, gives the interface depth. Image brightness comes from reflection strength and scattering, so ultrasound displays not the tissue itself, but the distribution of impedance discontinuities and scatterers. Soft tissues have similar Z values to one another, with reflection of only a few percent, which conveniently allows most of the energy to continue deeper; the Z of bone and air differs enormously from that of tissue, so they reflect almost everything, producing an acoustic shadow behind them or making structures completely invisible.

- **BME 應用**：產科、腹部、心臟超聲、介入穿刺引導、彈性成像（elastography）、床邊即時評估。

  **BME applications**: Obstetric, abdominal, and cardiac ultrasound, guidance for interventional needle puncture, elastography, and real-time bedside assessment.

- **具體數字**：脂肪 Z 約 1.34 MRayl、肌肉約 1.71 MRayl，界面強度反射約 1.5%；肌肉—骨界面約 36%；軟組織—空氣界面約 99.9%。5 MHz 在組織中波長約 0.31 mm，軸向解析度約 0.3 mm；但衰減約 0.5 dB/cm/MHz，往返 20 cm 路徑在 5 MHz 下損失約 50 dB，所以深部檢查必須降頻。

  **Specific numbers**: The Z of fat is about 1.34 MRayl and that of muscle about 1.71 MRayl, giving intensity reflection at the interface of about 1.5%; a muscle–bone interface reflects about 36%; and a soft-tissue–air interface reflects about 99.9%. At 5 MHz, the wavelength in tissue is about 0.31 mm and axial resolution is about 0.3 mm; however, attenuation is about 0.5 dB/cm/MHz, so a round-trip path of 20 cm at 5 MHz loses about 50 dB, and deep examinations must therefore use a lower frequency.


### 模型 4：頻移即速度 — 都卜勒把運動轉成可量測的頻率

- **學者與年份**：Baker 1970 發展脈衝都卜勒；Evans 2000 整理了都卜勒超聲的量測與誤差來源。

  **Scholars and years**: Baker (1970) developed pulsed Doppler; Evans (2000) compiled the measurements and sources of error in Doppler ultrasound.

- **機制 Mechanism**：移動的紅血球先以運動接收者身分接收聲波，再以運動聲源身分反射，雙重頻移合併為 Δf = 2fₜv cosθ/c，其中 θ 是聲束與血流方向夾角。連續波 CW 都卜勒不間斷收發，能測高速但無深度分辨；脈衝波 PW 都卜勒以時間門選定取樣容積，卻受 Nyquist 極限限制，頻移超過 PRF/2 便 aliasing。頻譜寬窄還透露流態：層流頻譜窄而有清晰包絡，狹窄處的湍流頻譜寬、填滿頻窗。

  **Mechanism**: A moving red blood cell first receives the sound wave as a moving receiver and then reflects it as a moving sound source; the double frequency shift combines into Δf = 2fₜv cosθ/c, where θ is the angle between the sound beam and the direction of blood flow. Continuous-wave (CW) Doppler transmits and receives without interruption and can measure high velocities but has no depth resolution; pulsed-wave (PW) Doppler uses a time gate to select a sample volume, but is limited by the Nyquist limit, and aliasing occurs when the frequency shift exceeds PRF/2. The width of the spectrum also reveals the flow regime: laminar flow has a narrow spectrum with a clear envelope, whereas turbulent flow at a stenosis has a broad spectrum that fills the spectral window.

- **BME 應用**：頸動脈狹窄分級、心臟瓣膜流速與壓力階差、周邊血管病變、胎兒血流監測、經顱都卜勒。

  **BME applications**: Grading carotid artery stenosis, measuring cardiac valve flow velocities and pressure gradients, peripheral vascular disease, fetal blood-flow monitoring, and transcranial Doppler.

- **具體數字**：5 MHz 探頭、血流 0.5 m/s、θ = 30° 時頻移約 2.8 kHz，落在人耳可聽範圍，這也是都卜勒聲音的來源。θ 由 0° 增至 60°，cosθ 由 1 降至 0.5；若角度估計誤差 5°，在 60° 附近造成的速度誤差遠大於在 30° 附近，因此臨床指引要求 θ 不超過 60°。

  **Specific numbers**: With a 5 MHz probe, blood flow of 0.5 m/s, and θ = 30°, the frequency shift is about 2.8 kHz, within the audible range of the human ear, which is also the source of the Doppler sound. As θ increases from 0° to 60°, cosθ falls from 1 to 0.5; if the angle estimation error is 5°, the velocity error caused near 60° is far larger than that near 30°, so clinical guidelines require θ not to exceed 60°.


### 模型 5：品質是取捨曲面 — 解析度、對比、噪聲與劑量互相牽制

- **學者與年份**：Rose 1948 提出偵測受量子噪聲限制的模型；Dobbins 1995 整理了數位放射影像品質指標。

  **Scholars and years**: Rose (1948) proposed a model of detection limited by quantum noise; Dobbins (1995) compiled image-quality metrics for digital radiography.

- **機制 Mechanism**：影像系統可用 PSF 描述模糊、以 MTF 描述各空間頻率的對比保留、以 NPS 描述噪聲的頻率分布、以 DQE 總結把入射量子轉成可用訊息的效率。光子計數服從 Poisson 統計，N 個光子的相對噪聲為 1/√N；想把 SNR 提高一倍，必須增加四倍光子，也就是約四倍劑量。提高解析度通常把能量分散到更小像素，每像素光子變少，噪聲上升；平滑降噪又犧牲細節。任何「更好」的宣稱都必須說明是在哪個取捨軸上變好、又付出了什麼代價。

  **Mechanism**: An imaging system can use the PSF to describe blur, the MTF to describe contrast retention at each spatial frequency, the NPS to describe the frequency distribution of noise, and the DQE to summarise the efficiency with which incident quanta are converted into usable information. Photon counting follows Poisson statistics, and the relative noise for N photons is 1/√N; to double the SNR, four times as many photons are required, that is, about four times the dose. Increasing resolution usually spreads energy over smaller pixels, so each pixel receives fewer photons and noise rises; smoothing to reduce noise in turn sacrifices detail. Any claim that something is “better” must state on which trade-off axis it has improved and what price has been paid.

- **BME 應用**：探測器驗收測試、CT 重建核選擇、劑量最佳化、低劑量肺癌篩查協定、AI 降噪演算法的客觀評估。

  **BME applications**: Detector acceptance testing, selection of CT reconstruction kernels, dose optimisation, low-dose lung-cancer screening protocols, and objective evaluation of AI denoising algorithms.

- **具體數字**：數位放射攝影解析度約 3–5 lp/mm，CT 約 0.5–1.0 lp/mm，超聲約 0.5–2.0 lp/mm。CT 劑量減半而其他條件不變，噪聲增加 √2 ≈ 1.41 倍；5 mm 物體的低對比解析度約 0.3–0.5%，即 HU 差約 3–5 也可能被分辨，前提是噪聲夠低。

  **Specific numbers**: Digital radiography has resolution of about 3–5 lp/mm, CT about 0.5–1.0 lp/mm, and ultrasound about 0.5–2.0 lp/mm. If the CT dose is halved with other conditions unchanged, noise increases by √2 ≈ 1.41 times; the low-contrast resolution for a 5 mm object is about 0.3–0.5%, meaning that an HU difference of about 3–5 may also be resolved, provided the noise is low enough.


## 3 個根本分歧

### 分歧 1：FBP 解析重建 vs 迭代重建 — 速度與真實物理模型之爭

- **FBP 一方最強論據**：FBP 是解析解，計算快、結果可預測、影像紋理數十年來為放射科醫師熟悉；急診中幾秒出圖可能決定處置。它的假設雖簡化（單能射線、忽略散射），但誤差行為穩定，品質管制容易。

  **Strongest argument for the FBP side**: FBP is an analytic solution; it computes quickly, gives predictable results, and produces an image texture that radiologists have been familiar with for decades; in an emergency, producing an image within seconds may determine management. Although its assumptions are simplified (monoenergetic rays, ignoring scatter), its error behaviour is stable and quality control is easy.

- **迭代重建一方最強論據**：真實量測含 Poisson 噪聲、射束硬化與散射，FBP 的 ramp filter 還會放大高頻噪聲。統計迭代重建把這些物理模型寫進最佳化問題，能在相同劑量下降低噪聲，或以低 30–70% 的劑量維持相近品質；深度學習重建更進一步，但可能改變噪聲紋理甚至抹除低對比病灶。

  **Strongest argument for the iterative-reconstruction side**: Real measurements contain Poisson noise, beam hardening, and scatter, and the ramp filter in FBP also amplifies high-frequency noise. Statistical iterative reconstruction writes these physical models into the optimisation problem and can reduce noise at the same dose, or maintain similar quality at a dose 30–70% lower; deep-learning reconstruction goes further, but may change the noise texture or even erase low-contrast lesions.

- **意涵 Implication**：爭論焦點已從「哪個正確」轉為「如何驗證」——低劑量協定必須以病灶偵測任務（task-based assessment）而非只看噪聲標準差來驗收，否則平滑但漏診的影像會在指標上勝出。

  **Implication**: The focus of the debate has shifted from “which is correct” to “how to validate” — low-dose protocols must be accepted using lesion-detection tasks (task-based assessment) rather than noise standard deviation alone; otherwise, a smooth image that misses diagnoses will win on the metrics.


### 分歧 2：電離輻射模態 vs 非電離模態 — 資訊量與長期風險之爭

- **X 光/CT 一方最強論據**：CT 快速、全身適用、HU 可量化，對肺、骨、急性出血與鈣化無可取代；一次頭部 CT 約 2 mSv、腹部 CT 約 8 mSv，相對於及時診斷的收益，個人癌症風險增量很小，拒絕必要檢查的危害通常更大。

  **Strongest argument for the X-ray/CT side**: CT is fast, applicable to the whole body, and quantifiable through HU, and is irreplaceable for the lungs, bone, acute haemorrhage, and calcification; one head CT is about 2 mSv and an abdominal CT about 8 mSv, and relative to the benefit of timely diagnosis, the incremental individual cancer risk is very small, while the harm of refusing a necessary examination is usually greater.

- **超聲/MRI 一方最強論據**：超聲無電離輻射、可即時動態觀察血流與胎兒、設備便宜可攜；對需要反覆追蹤的兒童、孕婦與年輕病人，累積劑量不可忽視，且 CT 的軟組織對比遠遜於 MRI，許多問題根本不需輻射便能回答。

  **Strongest argument for the ultrasound/MRI side**: Ultrasound involves no ionising radiation, can observe blood flow and the fetus dynamically in real time, and uses inexpensive, portable equipment; for children, pregnant women, and young patients who need repeated follow-up, cumulative dose cannot be ignored, and the soft-tissue contrast of CT is far inferior to that of MRI, so many questions can be answered without radiation at all.

- **意涵 Implication**：正確問題不是哪種模態「較安全」，而是每個臨床問題的資訊需求與病人年齡、懷孕狀態、追蹤頻率的組合；這正是適當性準則（appropriateness criteria）與 ALARA 的實際操作方式。

  **Implication**: The correct question is not which modality is “safer”, but the combination of the information required for each clinical problem with the patient's age, pregnancy status, and follow-up frequency; this is precisely how appropriateness criteria and ALARA operate in practice.


### 分歧 3：篩查超聲 vs 診斷超聲 — 覆蓋率與確定性之爭

- **篩查一方最強論據**：產科第一孕期篩查、腹主動脈瘤篩查以標準化切面快速覆蓋大量人群，成本低、無輻射，能在症狀出現前攔截重大異常；要求每例都做完整診斷級檢查，醫療系統負擔不起。

  **Strongest argument for the screening side**: First-trimester obstetric screening and abdominal aortic aneurysm screening use standardised views to cover large populations quickly, at low cost and without radiation, and can intercept major abnormalities before symptoms appear; requiring every case to undergo a complete diagnostic-level examination is something the healthcare system cannot afford.

- **診斷一方最強論據**：篩查切面有限、操作者經驗參差，陰性結果容易被誤解為「完全正常」；超聲高度依賴操作者與聲窗，肥胖、腸氣或骨骼遮擋時敏感度明顯下降，漏診的法律與臨床代價集中在少數個案上。

  **Strongest argument for the diagnostic side**: Screening views are limited and operator experience varies, so a negative result is easily misunderstood as “completely normal”; ultrasound depends heavily on the operator and the acoustic window, and sensitivity falls markedly when obesity, bowel gas, or bone obstructs the view, while the legal and clinical costs of a missed diagnosis are concentrated in a small number of cases.

- **意涵 Implication**：兩者應是分層系統——篩查負責找出需要進一步檢查的人，診斷檢查負責回答具體問題；報告必須寫明檢查範圍與限制，安全上限方面 FDA 對診斷超聲的機械指數 MI 一般限制在 1.9 以下，熱指數 TI 需依應用監控。

  **Implication**: The two should form a tiered system — screening is responsible for finding the people who need further examination, and diagnostic examination is responsible for answering specific questions; the report must state the scope and limitations of the examination, and regarding safety limits, the FDA generally limits the mechanical index (MI) for diagnostic ultrasound to below 1.9, while the thermal index (TI) must be monitored according to the application.


## 10 個深度問題

1. 某物質 μ = 0.28 cm⁻¹，水的 μ = 0.20 cm⁻¹，其 HU 為多少？這個數值落在什麼組織範圍，判讀時還缺什麼資訊？

   A substance has μ = 0.28 cm⁻¹ and water has μ = 0.20 cm⁻¹; what is its HU? In what tissue range does this value fall, and what information is still missing for interpretation?

2. 5 cm 厚肌肉層 μ = 0.22 cm⁻¹，入射強度 100 單位，透射強度多少？消失的光子是否全部被吸收？

   A 5 cm thick muscle layer has μ = 0.22 cm⁻¹ and incident intensity of 100 units; what is the transmitted intensity? Are all the photons that disappear absorbed?

3. 為什麼 FBP 必須使用 ramp filter？若只做反投影而不濾波，影像會出現什麼特徵性模糊？

   Why must FBP use a ramp filter? If only back projection is performed without filtering, what characteristic blur will appear in the image?

4. 5 MHz 超聲束以 θ = 30° 射向流速 0.5 m/s 的血液，都卜勒頻移多少？角度改為 60° 時如何變化？

   A 5 MHz ultrasound beam is directed at blood flowing at 0.5 m/s with θ = 30°; what is the Doppler shift? How does it change when the angle becomes 60°?

5. 什麼是脈衝都卜勒的 aliasing？PRF = 10 kHz、fₜ = 3 MHz、θ = 0° 時，最高可測流速多少？

   What is aliasing in pulsed Doppler? When PRF = 10 kHz, fₜ = 3 MHz, and θ = 0°, what is the maximum measurable flow velocity?

6. 比較 photoelectric effect 與 Compton scattering 的能量與原子序依賴；為什麼前者決定 X 光影像對比？

   Compare the energy and atomic-number dependence of the photoelectric effect and Compton scattering; why does the former determine X-ray image contrast?

7. CT 射束硬化為何造成 cupping artifact？請由能譜觀點解釋並給出一種校正方法。

   Why does CT beam hardening cause a cupping artifact? Please explain it from the perspective of the energy spectrum and give one correction method.

8. 120 kVp 射束的 HVL 為 5 mm Al，有效能量大約多少？為什麼不等於 120 keV？

   A 120 kVp beam has an HVL of 5 mm Al; approximately what is its effective energy? Why is it not equal to 120 keV?

9. 軟組織與空氣的聲阻抗失配有多大？為什麼超聲幾乎無法直接成像充氣的肺？

   How large is the acoustic-impedance mismatch between soft tissue and air? Why can ultrasound almost never directly image air-filled lungs?

10. 由傅立葉變換推導 MTF 與 PSF 的關係；為什麼 PSF 越窄，解析度越好，卻可能伴隨噪聲上升？

    Derive the relationship between MTF and PSF from the Fourier transform; why does a narrower PSF give better resolution, yet possibly be accompanied by increased noise?


## Deep Dive 1：X 光衰減與能譜 — Lambert-Beer 定律的適用邊界

中文說明：Lambert-Beer 定律描述單能、窄射束光子穿過均勻物質時強度如何指數下降。臨床射束卻是多能譜：低能量光子先被吸收，剩餘射束平均能量上升，稱為射束硬化，因此有效 μ 隨穿透深度下降，簡單指數律只是近似。理解這一點，才能解釋濾過片、kVp 選擇與 CT 偽影。

Explanation: The Lambert-Beer law describes how the intensity of monoenergetic, narrow-beam photons falls exponentially as they pass through a homogeneous material. A clinical beam, however, has a polyenergetic spectrum: low-energy photons are absorbed first and the mean energy of the remaining beam rises, which is called beam hardening, so the effective μ falls with penetration depth and the simple exponential law is only an approximation. Understanding this point is necessary to explain filters, kVp selection, and CT artifacts.

English summary: The Lambert-Beer law is exact for a monoenergetic narrow beam; a clinical polyenergetic beam hardens with depth, so the effective attenuation coefficient falls as low-energy photons are removed first.

核心方程式與變數定義：

Core equations and variable definitions:

$$I = I_0 e^{-\mu x}, \qquad HVL = \frac{\ln 2}{\mu}$$

其中 I₀ 為入射強度，I 為透射強度，μ 為線性衰減係數（cm⁻¹），x 為厚度（cm），HVL 為使強度減半的厚度。質量衰減係數 μ/ρ 把密度因素分開，適合比較不同材料的本質吸收能力。

Here, I₀ is the incident intensity, I is the transmitted intensity, μ is the linear attenuation coefficient (cm⁻¹), x is the thickness (cm), and HVL is the thickness that halves the intensity. The mass attenuation coefficient μ/ρ separates out the density factor and is suitable for comparing the intrinsic absorption ability of different materials.

數值例題 Worked example：肌肉 μ = 0.22 cm⁻¹，HVL = 0.693/0.22 ≈ 3.15 cm。穿過 10 cm 腹部軟組織後 I/I₀ = e⁻²·² ≈ 11%；若改穿 10 cm 脂肪（μ ≈ 0.18 cm⁻¹），透射約 16.5%。兩者只差 5.5 個百分點，這說明軟組織彼此對比天生微弱，CT 必須靠精確量測與 HU 標尺把小差異放大顯示。

Worked example: For muscle, μ = 0.22 cm⁻¹ and HVL = 0.693/0.22 ≈ 3.15 cm. After passing through 10 cm of abdominal soft tissue, I/I₀ = e⁻²·² ≈ 11%; if instead it passes through 10 cm of fat (μ ≈ 0.18 cm⁻¹), transmission is about 16.5%. The two differ by only 5.5 percentage points, which shows that contrast between soft tissues is inherently weak and that CT must rely on precise measurement and the HU scale to magnify small differences for display.

真實案例 Real case：乳房攝影使用約 25–30 kVp 的低電壓與鉬靶，讓光電效應佔主導，放大脂肪與腺體之間微小的衰減差；代價是穿透力低、壓迫乳房以減少厚度與散射。相反地，胸部 X 光用 120 kVp 高電壓穿透肋骨、減少骨影遮擋肺野——同一定律，兩個相反的最佳化方向。

Real case: Mammography uses a low voltage of about 25–30 kVp and a molybdenum target so that the photoelectric effect dominates, magnifying the small attenuation difference between fat and glandular tissue; the price is low penetrating power, so the breast is compressed to reduce thickness and scatter. Conversely, chest X-ray uses a high voltage of 120 kVp to penetrate the ribs and reduce rib shadows obscuring the lung fields — the same law, with two opposite directions of optimisation.

```mermaid
flowchart TD
    A[電子撞擊鎢靶] --> B[韌致輻射連續能譜]
    A --> C[特徵輻射離散峰]
    B --> D[濾過片移除低能光子]
    C --> D
    D --> E[穿過病人組織]
    E --> F[光電吸收形成對比]
    E --> G[康普頓散射形成噪聲]
    F --> H[探測器記錄透射強度]
    G --> H
```

## Deep Dive 2：CT 重建數學 — 從 Radon 變換到濾波反投影

中文說明：CT 的每條射線量測的是 μ 沿路徑的線積分。取對數後，量測值 p = ln(I₀/I) 正比於線積分，這正是 Radon 變換。Fourier slice theorem 說明：某角度投影的一維傅立葉變換，等於物體二維傅立葉變換中穿過原點的一條切片。所有角度切片在頻域中心密集、外圍稀疏，直接反投影等於過度加重低頻，造成模糊；ramp filter 以 \|ω\| 補償這種取樣密度，正是 FBP 的數學核心。

Explanation: Each CT ray measures the line integral of μ along its path. After taking the logarithm, the measured value p = ln(I₀/I) is proportional to the line integral, which is exactly the Radon transform. The Fourier slice theorem states that the one-dimensional Fourier transform of a projection at a given angle equals a slice through the origin of the two-dimensional Fourier transform of the object. The slices from all angles are dense at the centre of frequency space and sparse at the periphery, so direct back projection over-weights low frequencies and causes blur; the ramp filter |ω| compensates for this sampling density and is the mathematical core of FBP.

English summary: Each CT ray measures a line integral of μ; the Fourier slice theorem shows projections fill frequency space with density falling as 1/|ω|, and the ramp filter exactly compensates that density.

核心方程式與變數定義：

Core equations and variable definitions:

$$p(r,\theta) = \iint f(x,y)\,\delta(r - x\cos\theta - y\sin\theta)\,dx\,dy, \qquad HU = 1000 \times \frac{\mu_{tissue} - \mu_{water}}{\mu_{water}}$$

其中 f(x,y) 為待重建的衰減分布，r 為射線到旋轉中心的距離，θ 為投影角度，δ 為 Dirac 函數，挑選出滿足直線方程的點。HU 公式把 μ 正規化到以水為零點的標尺。

Here, f(x,y) is the attenuation distribution to be reconstructed, r is the distance from the ray to the centre of rotation, θ is the projection angle, and δ is the Dirac function, which selects the points satisfying the line equation. The HU formula normalises μ to a scale with water as the zero point.

數值例題 Worked example：某體素 μ = 0.28 cm⁻¹，μ_water = 0.20 cm⁻¹，HU = 1000 × 0.08/0.20 = +400，接近造影後的血管或緻密骨下限。若重建噪聲 σ = 10 HU，則脂肪（−80 HU）與水（0 HU）的 CNR = 80/10 = 8，輕易可見；灰質（+40 HU）與白質（+28 HU）差 12 HU，CNR 僅 1.2，這解釋了早期腦梗塞在 CT 上為何難以分辨。

Worked example: A voxel has μ = 0.28 cm⁻¹ and μ_water = 0.20 cm⁻¹, so HU = 1000 × 0.08/0.20 = +400, close to a contrast-enhanced blood vessel or the lower limit of dense bone. If the reconstruction noise is σ = 10 HU, then the CNR between fat (−80 HU) and water (0 HU) is 80/10 = 8, easily visible; grey matter (+40 HU) and white matter (+28 HU) differ by 12 HU, giving a CNR of only 1.2, which explains why early cerebral infarction is difficult to distinguish on CT.

真實案例 Real case：低劑量肺癌篩查 CT 以約 1–2 mSv 完成全肺掃描，靠迭代或深度學習重建壓制噪聲；肺實質約 −800 HU、結節約 0 至 +50 HU，對比本身巨大，所以低劑量可行。腹部軟組織對比小得多，同樣劑量削減便不可接受——協定設計必須依任務對比而定。

Real case: Low-dose lung-cancer screening CT completes a whole-lung scan at about 1–2 mSv, relying on iterative or deep-learning reconstruction to suppress noise; lung parenchyma is about −800 HU and nodules about 0 to +50 HU, so the contrast itself is enormous and low dose is feasible. Abdominal soft-tissue contrast is much smaller, so the same dose reduction would be unacceptable — protocol design must depend on the contrast of the task.

```mermaid
sequenceDiagram
    participant S as 射線源
    participant P as 病人
    participant D as 探測器
    participant R as 重建電腦
    S->>P: 多角度發射 X 光
    P->>D: 衰減後的透射強度
    D->>R: 對數轉換為線積分
    R->>R: 斜面濾波與反投影
    R->>R: 換算為 HU 影像
```

## Deep Dive 3：超聲聲學 — 聲阻抗、反射與解析度取捨

中文說明：超聲影像的每一個亮點都來自聲阻抗不連續處的反射或組織微結構的散射。反射強度由兩側 Z 的差決定；回波時間決定深度；脈衝長度決定軸向解析度；聲束寬度決定側向解析度。頻率升高使波長變短、解析度變好，但衰減隨頻率線性增加，穿透深度下降，這是探頭選擇的第一原則：淺表結構用高頻線陣，深部腹部用低頻凸陣。

Explanation: Every bright point in an ultrasound image comes from reflection at an acoustic-impedance discontinuity or scattering from tissue microstructure. Reflection strength is determined by the difference in Z on the two sides; echo time determines depth; pulse length determines axial resolution; and beam width determines lateral resolution. As frequency increases, wavelength shortens and resolution improves, but attenuation increases linearly with frequency and penetration depth falls; this is the first principle of probe selection: superficial structures use a high-frequency linear array, and the deep abdomen uses a low-frequency convex array.

English summary: Ultrasound brightness encodes impedance mismatch, echo time encodes depth, and frequency trades resolution against penetration through wavelength and attenuation.

核心方程式與變數定義：

Core equations and variable definitions:

$$Z = \rho c, \qquad R = \left(\frac{Z_2 - Z_1}{Z_2 + Z_1}\right)^2, \qquad \lambda = \frac{c}{f}$$

其中 ρ 為密度，c 為聲速，Z 為聲阻抗（MRayl），R 為強度反射係數，λ 為波長，f 為探頭頻率。注意 R 是強度比例；壓力反射係數是括號內未平方的量，兩者不可混淆。

Here, ρ is density, c is the speed of sound, Z is acoustic impedance (MRayl), R is the intensity reflection coefficient, λ is wavelength, and f is the probe frequency. Note that R is an intensity ratio; the pressure reflection coefficient is the unsquared quantity inside the parentheses, and the two must not be confused.

數值例題 Worked example：脂肪 Z₁ = 1.34、肌肉 Z₂ = 1.71 MRayl，R = (0.37/3.05)² ≈ 1.5%，即 98.5% 能量繼續前進，所以深層結構仍可見。肌肉—骨界面 Z₂ = 6.8，R = (5.09/8.51)² ≈ 36%，骨後方能量大減形成聲影。頻率方面，3.5 MHz 波長約 0.44 mm、軸向解析度約 0.44 mm；10 MHz 波長 0.154 mm、解析度約 0.15 mm，但衰減係數約為 3.5 MHz 的 2.9 倍。

Worked example: Fat has Z₁ = 1.34 and muscle Z₂ = 1.71 MRayl, so R = (0.37/3.05)² ≈ 1.5%, meaning that 98.5% of the energy continues onwards and deep structures remain visible. At a muscle–bone interface, Z₂ = 6.8 and R = (5.09/8.51)² ≈ 36%, so the energy behind the bone is greatly reduced, forming an acoustic shadow. In terms of frequency, 3.5 MHz has a wavelength of about 0.44 mm and axial resolution of about 0.44 mm; 10 MHz has a wavelength of 0.154 mm and resolution of about 0.15 mm, but its attenuation coefficient is about 2.9 times that at 3.5 MHz.

真實案例 Real case：甲狀腺超聲用 10–15 MHz 線陣探頭，因為目標只在皮下 2–4 cm，高頻衰減可接受，換得亞毫米解析度分辨微小鈣化；肥胖病人的肝臟檢查則改用 2–5 MHz 凸陣並以諧波成像改善信噪比。探頭與病人之間必須塗耦合凝膠，目的正是消除空氣層，避免 99.9% 反射。

Real case: Thyroid ultrasound uses a 10–15 MHz linear-array probe because the target lies only 2–4 cm below the skin, so high-frequency attenuation is acceptable in exchange for sub-millimetre resolution to distinguish tiny calcifications; liver examination in an obese patient instead uses a 2–5 MHz convex array with harmonic imaging to improve the signal-to-noise ratio. Coupling gel must be applied between the probe and the patient precisely to eliminate the air layer and avoid 99.9% reflection.

```mermaid
graph LR
    A[探頭發射脈衝] --> B[耦合凝膠消除空氣]
    B --> C[脂肪與肌肉界面]
    C --> D[弱反射約百分之一點五]
    C --> E[大部分能量繼續深入]
    E --> F[骨或空氣界面]
    F --> G[強反射與聲影]
    D --> H[回波時間換算深度]
    H --> I[B 模式灰階影像]
```

## Deep Dive 4：都卜勒量測 — 角度、混疊與流速估計誤差

中文說明：都卜勒方程式看似簡單，臨床誤差卻幾乎全來自 cosθ。角度由操作者在二維影像上估計血流方向而定；血管彎曲、射流偏心時，估計角度與真實三維流向不符，速度便系統性偏差。PW 都卜勒另受取樣定理限制：PRF 決定最高可測頻移，深度決定最高可用 PRF，因為必須等回波返回才能發射下一脈衝，於是深度與最高流速互相牽制，這是脈衝都卜勒的基本限制。

Explanation: The Doppler equation looks simple, but clinical error comes almost entirely from cosθ. The angle is determined by the operator estimating the direction of blood flow on a two-dimensional image; when a vessel curves or a jet is eccentric, the estimated angle does not match the true three-dimensional flow direction and velocity is systematically biased. PW Doppler is additionally limited by the sampling theorem: the PRF determines the maximum measurable frequency shift, and depth determines the maximum usable PRF, because the echo must return before the next pulse can be emitted, so depth and maximum flow velocity constrain each other; this is a fundamental limitation of pulsed Doppler.

English summary: Doppler velocity accuracy is dominated by angle estimation, while pulsed Doppler couples maximum measurable velocity to depth through the Nyquist limit.

核心方程式與變數定義：

Core equations and variable definitions:

$$\Delta f = \frac{2 f_t v \cos\theta}{c}, \qquad v_{max} = \frac{PRF \cdot c}{4 f_t \cos\theta}$$

其中 Δf 為都卜勒頻移，fₜ 為發射頻率，v 為血流速度，θ 為聲束與流向夾角，c ≈ 1540 m/s，PRF 為脈衝重複頻率，v_max 為不發生 aliasing 的最高流速。

Here, Δf is the Doppler shift, fₜ is the transmitted frequency, v is blood-flow velocity, θ is the angle between the sound beam and the flow direction, c ≈ 1540 m/s, PRF is the pulse repetition frequency, and v_max is the maximum flow velocity at which aliasing does not occur.

數值例題 Worked example：fₜ = 5 MHz、v = 0.5 m/s、θ = 30°，Δf = 2 × 5×10⁶ × 0.5 × 0.866 / 1540 ≈ 2810 Hz。若 θ 實際為 60° 而操作者誤設 50°，估計速度將偏高 cos60/cos50 的倒數關係約 22%。混疊方面，PRF = 10 kHz、fₜ = 3 MHz、θ = 0° 時 v_max = 10000 × 1540/(4 × 3×10⁶) ≈ 1.28 m/s；主動脈瓣狹窄射流可達 4 m/s，必須改用 CW 都卜勒。

Worked example: With fₜ = 5 MHz, v = 0.5 m/s, and θ = 30°, Δf = 2 × 5×10⁶ × 0.5 × 0.866 / 1540 ≈ 2810 Hz. If θ is actually 60° but the operator mistakenly sets it to 50°, the estimated velocity will be too high by about 22% through the reciprocal relationship of cos60/cos50. Regarding aliasing, when PRF = 10 kHz, fₜ = 3 MHz, and θ = 0°, v_max = 10000 × 1540/(4 × 3×10⁶) ≈ 1.28 m/s; an aortic-valve stenosis jet can reach 4 m/s, so CW Doppler must be used instead.

真實案例 Real case：頸動脈狹窄分級以收縮期峰值流速為主要指標，流速超過約 2.3 m/s 提示重度狹窄；但若角度校正錯誤，病人可能被誤判而接受不必要的手術。因此實驗室品質管制要求角度不超過 60°、取樣容積置於狹窄最窄處、並以流速比值交叉驗證。

Real case: Grading of carotid artery stenosis uses peak systolic velocity as the main indicator, and a velocity exceeding about 2.3 m/s suggests severe stenosis; but if angle correction is wrong, a patient may be misjudged and undergo unnecessary surgery. Laboratory quality control therefore requires the angle not to exceed 60°, the sample volume to be placed at the narrowest point of the stenosis, and cross-validation with velocity ratios.

```mermaid
stateDiagram-v2
    [*] --> 層流
    層流 --> 加速: 血管狹窄
    加速 --> 湍流: 狹窄後擴張
    湍流 --> 混疊: 頻移超過奈奎斯特極限
    混疊 --> 連續波量測: 改用 CW 都卜勒
    連續波量測 --> [*]
    層流 --> [*]
```

## Deep Dive 5：影像品質工程 — MTF、噪聲與劑量的定量語言

中文說明：主觀的「影像清晰」必須轉成可量測的量。PSF 描述點源被模糊成多大；MTF 是 PSF 傅立葉變換的模，描述每個空間頻率的對比保留；NPS 描述噪聲功率隨頻率的分布；DQE 把三者結合成系統利用入射量子的效率。重建核的選擇本質上是重塑 MTF 與 NPS：銳利核提高高頻 MTF、看清骨小梁，卻同時放大高頻噪聲；平滑核相反。AI 降噪的評估也必須在此框架下進行，否則只會獎勵過度平滑。

Explanation: The subjective notion of a “clear image” must be converted into measurable quantities. The PSF describes how much a point source is blurred; the MTF is the modulus of the Fourier transform of the PSF and describes contrast retention at each spatial frequency; the NPS describes how noise power is distributed with frequency; and the DQE combines the three into the efficiency with which the system uses incident quanta. Choosing a reconstruction kernel is essentially reshaping the MTF and NPS: a sharp kernel raises high-frequency MTF and reveals bone trabeculae, but simultaneously amplifies high-frequency noise; a smooth kernel does the opposite. Evaluation of AI denoising must also be conducted within this framework, otherwise it will merely reward excessive smoothing.

English summary: PSF, MTF, NPS and DQE give objective language for image quality; reconstruction kernels and AI denoisers reshape the MTF–noise trade-off rather than abolishing it.

核心方程式與變數定義：

Core equations and variable definitions:

$$MTF(f) = \frac{|\mathcal{F}\{PSF(x)\}|}{|\mathcal{F}\{PSF(x)\}|_{f=0}}, \qquad CNR = \frac{|I_{object} - I_{background}|}{\sigma_{noise}}, \qquad SNR \propto \sqrt{N}$$

其中 f 為空間頻率，ℱ 為傅立葉變換，I 為影像強度或 HU，σ 為噪聲標準差，N 為每像素偵測到的光子數。MTF 在 f = 0 時正規化為 1，隨頻率上升而下降。

Here, f is spatial frequency, ℱ is the Fourier transform, I is image intensity or HU, σ is the noise standard deviation, and N is the number of photons detected per pixel. The MTF is normalised to 1 at f = 0 and falls as frequency rises.

數值例題 Worked example：某 CT 協定噪聲 σ = 12 HU，肝轉移灶與正常肝組織差 30 HU，CNR = 2.5，接近 Rose 偵測門檻約 3–5，病灶可能被漏看。劑量加倍使 σ 降至 12/√2 ≈ 8.5 HU，CNR 升至 3.5；或改用迭代重建在同劑量下把 σ 降至 8 HU，效果相近。這正是劑量最佳化會議中實際計算的取捨。

Worked example: A CT protocol has noise σ = 12 HU, and a liver metastasis differs from normal liver tissue by 30 HU, so CNR = 2.5, close to the Rose detection threshold of about 3–5, and the lesion may be missed. Doubling the dose reduces σ to 12/√2 ≈ 8.5 HU and raises the CNR to 3.5; alternatively, using iterative reconstruction to reduce σ to 8 HU at the same dose has a similar effect. This is precisely the trade-off actually calculated in dose-optimisation meetings.

真實案例 Real case：數位乳房攝影驗收測試以模體量測 MTF 與 DQE，確保微鈣化（約 0.1–0.3 mm）所需的高頻對比沒有被探測器模糊吞沒；同一台機器若 DQE 下降，代表需要更高劑量才能維持相同 SNR，應維修或更換而非單純調高曝光。

Real case: Acceptance testing of digital mammography uses a phantom to measure MTF and DQE, ensuring that the high-frequency contrast required for microcalcifications (about 0.1–0.3 mm) has not been swallowed by detector blur; if the DQE of the same machine falls, it means a higher dose is needed to maintain the same SNR, and it should be repaired or replaced rather than simply increasing the exposure.

```mermaid
classDiagram
    class 影像系統 {
        +點擴散函數 PSF
        +調制傳遞函數 MTF
        +噪聲功率譜 NPS
        +偵測量子效率 DQE
    }
    class 劑量 {
        +光子數 N
        +訊噪比隨根號 N 增長
    }
    class 臨床任務 {
        +病灶大小
        +病灶對比
        +可接受噪聲
    }
    劑量 --> 影像系統 : 決定噪聲水平
    影像系統 --> 臨床任務 : 決定可偵測性
```

## 詳解 1：HU 計算與判讀

代入 HU = 1000 × (0.28 − 0.20)/0.20 = 1000 × 0.40 = **+400 HU**。此值高於軟組織（約 +20 至 +70 HU），接近碘造影後的血管或海綿骨與緻密骨之間。判讀還缺的資訊包括：掃描是否使用造影劑與時相、管電壓（低 kVp 會放大碘的 HU）、體素是否含部分容積效應、以及臨床位置。單一 HU 數字不能單獨定性，必須配合形態與病史；這也是 HU 雖可量化、仍不能取代判讀的原因。

Substituting, HU = 1000 × (0.28 − 0.20)/0.20 = 1000 × 0.40 = **+400 HU**. This value is higher than soft tissue (about +20 to +70 HU) and close to a blood vessel after iodine contrast, or between cancellous bone and dense bone. Information still missing for interpretation includes whether the scan used a contrast agent and its phase, the tube voltage (low kVp amplifies the HU of iodine), whether the voxel contains partial-volume effects, and the clinical location. A single HU number cannot by itself characterise tissue and must be combined with morphology and medical history; this is why, although HU is quantifiable, it still cannot replace interpretation.

## 詳解 2：透射強度與光子去向

I = 100 × e^(−0.22×5) = 100 × e^(−1.1) ≈ **33.3 單位**，即約 66.7% 光子未到達探測器。但「未到達」不等於「被吸收」：光電效應使光子能量沉積在組織（形成劑量），康普頓散射使光子偏折，部分散射光子仍可能到達探測器的錯誤位置形成霧狀噪聲，降低對比。劑量估算與影像對比必須分開考慮吸收與散射兩條路徑；防散射柵格的作用正是攔截偏折的散射光子。

I = 100 × e^(−0.22×5) = 100 × e^(−1.1) ≈ **33.3 units**, meaning that about 66.7% of photons do not reach the detector. But “not reaching” does not equal “being absorbed”: the photoelectric effect deposits photon energy in tissue (forming dose), while Compton scattering deflects photons, and some scattered photons may still reach the wrong position on the detector, forming fog-like noise and reducing contrast. Dose estimation and image contrast must consider the absorption and scattering pathways separately; the function of an anti-scatter grid is precisely to intercept deflected scattered photons.

## 詳解 3：Ramp filter 的必要性

反投影把每個投影值沿整條射線均勻抹開，單一角度的反投影是一條無限延伸的條紋；所有角度疊加後，點源變成中心亮、向外以約 1/r 衰減的模糊斑。頻域上看，投影切片在原點附近密集、高頻處稀疏，等效於乘上 1/|ω| 的低通權重。乘以 ramp filter |ω| 恰好抵消此權重，恢復各頻率的正確幅度。實務上純 ramp 會過度放大高頻噪聲，因此乘上窗函數（Hanning、Hamming 或廠商重建核）做 apodization，在銳利與噪聲之間取捨。不濾波的影像特徵是整體霧化、邊緣拖尾、低對比結構被淹沒。

Back projection smears each projection value uniformly along the entire ray, so the back projection from a single angle is an infinitely extending streak; after all angles are superimposed, a point source becomes a blurred spot that is bright at the centre and decays outwards at about 1/r. Viewed in the frequency domain, projection slices are dense near the origin and sparse at high frequencies, equivalent to multiplying by a low-pass weight of 1/|ω|. Multiplying by the ramp filter |ω| exactly cancels this weight and restores the correct amplitude at each frequency. In practice, a pure ramp over-amplifies high-frequency noise, so it is multiplied by a window function (Hanning, Hamming, or a vendor reconstruction kernel) for apodization, trading off sharpness against noise. The characteristic features of an unfiltered image are overall fogging, trailing edges, and low-contrast structures being submerged.

## 詳解 4：都卜勒頻移計算

Δf = 2 × 5×10⁶ × 0.5 × cos30° / 1540 = 2 × 5×10⁶ × 0.5 × 0.866 / 1540 ≈ **2.81 kHz**。θ 改為 60° 時 cosθ = 0.5，Δf ≈ 1.62 kHz；θ = 90° 時頻移為零，即使血流很快也測不到。反過來說，由量測 Δf 反推 v 時必須除以 cosθ，θ 越大分母越小、誤差放大越嚴重，這就是角度上限 60° 的定量理由。

Δf = 2 × 5×10⁶ × 0.5 × cos30° / 1540 = 2 × 5×10⁶ × 0.5 × 0.866 / 1540 ≈ **2.81 kHz**. When θ changes to 60°, cosθ = 0.5 and Δf ≈ 1.62 kHz; when θ = 90°, the frequency shift is zero, and even very fast blood flow cannot be measured. Conversely, when inferring v from the measured Δf, one must divide by cosθ; the larger θ is, the smaller the denominator and the more severely error is amplified, which is the quantitative reason for the 60° angle limit.

## 詳解 5：Aliasing 與最高可測流速

PW 都卜勒以 PRF 的速率取樣頻移訊號，依 Nyquist 定理只能無歧義表示 PRF/2 以下的頻率；超過時頻譜峰值「摺回」到另一側，表現為流速突然變低甚至反向，即 aliasing。v_max = PRF·c/(4fₜcosθ) = 10000 × 1540/(4 × 3×10⁶ × 1) ≈ **1.28 m/s**。改善方法包括提高 PRF（但受深度限制）、降低 fₜ、移動基線、或改用 CW 都卜勒量測高速射流。

PW Doppler samples the frequency-shift signal at the PRF rate, and by the Nyquist theorem can unambiguously represent only frequencies below PRF/2; above that, the spectral peak “folds back” to the other side, appearing as flow velocity suddenly becoming low or even reversed, which is aliasing. v_max = PRF·c/(4fₜcosθ) = 10000 × 1540/(4 × 3×10⁶ × 1) ≈ **1.28 m/s**. Improvement methods include increasing the PRF (but this is limited by depth), lowering fₜ, shifting the baseline, or switching to CW Doppler to measure high-velocity jets.

## 詳解 6：光電效應 vs 康普頓散射

光電效應：光子被內層電子完全吸收，機率約 ∝ Z³/E³，對原子序與能量極敏感。康普頓散射：光子與外層電子碰撞後散射，機率主要 ∝ 電子密度、隨能量緩慢下降，對 Z 不敏感。影像對比來自組織間衰減差異：骨（Z 約 13.8）與軟組織（Z 約 7.4）的 Z³ 比值約 (13.8/7.4)³ ≈ 6.5 倍，光電效應把這種差異放大成明顯對比；康普頓散射在各種軟組織中相近，只貢獻背景霧與劑量。降低 kVp 使光電比例上升、對比增加，但吸收劑量也上升；碘造影劑正是利用高 Z 與 K 邊緣把光電效應推到極致。

Photoelectric effect: the photon is completely absorbed by an inner-shell electron, with probability approximately ∝ Z³/E³, extremely sensitive to atomic number and energy. Compton scattering: the photon collides with an outer-shell electron and is scattered, with probability mainly ∝ electron density, falling slowly with energy and insensitive to Z. Image contrast comes from differences in attenuation between tissues: the Z³ ratio between bone (Z about 13.8) and soft tissue (Z about 7.4) is about (13.8/7.4)³ ≈ 6.5 times, and the photoelectric effect magnifies this difference into clear contrast; Compton scattering is similar in various soft tissues and contributes only background fog and dose. Lowering kVp raises the photoelectric proportion and increases contrast, but absorbed dose also rises; iodine contrast agent exploits high Z and the K edge to push the photoelectric effect to its extreme.

## 詳解 7：射束硬化與 cupping artifact

臨床射束是多能譜。射線穿過均勻圓柱體中心時路徑最長，低能光子被優先吸收，射束逐漸硬化、有效 μ 下降，因此中心量測的衰減小於依邊緣 μ 預測的值。重建假設 μ 恆定，結果中心 HU 系統性偏低、邊緣偏高，剖面呈杯狀，即 cupping artifact。校正方法包括：預先以濾過片硬化射束、依水等效路徑長度做多項式校正（water correction）、雙能量分解、或在迭代重建中直接建模能譜。顱骨之間出現的暗帶是同一機制的極端版本。

A clinical beam is polyenergetic. When a ray passes through the centre of a homogeneous cylinder, its path is longest, low-energy photons are preferentially absorbed, the beam gradually hardens, and the effective μ falls, so the attenuation measured at the centre is less than the value predicted from the μ at the edge. Reconstruction assumes μ is constant, with the result that HU at the centre is systematically too low and at the edge too high, and the profile is cup-shaped, which is the cupping artifact. Correction methods include pre-hardening the beam with a filter, polynomial correction based on water-equivalent path length (water correction), dual-energy decomposition, or directly modelling the energy spectrum in iterative reconstruction. The dark band appearing between the skull bones is an extreme version of the same mechanism.

## 詳解 8：HVL 與有效能量

HVL = 5 mm Al 對應 μ_Al = ln2/0.5 cm ≈ 1.39 cm⁻¹。查鋁的衰減表，此 μ 約對應單能光子約 40–45 keV，即有效能量約 **40–50 keV**，大約是 kVp 的三分之一至二分之一，而非 120 keV。原因是 120 kVp 只表示能譜的最高能量（電子以 120 kV 加速的最大動能），能譜主體由大量低能韌致輻射光子組成，平均能量遠低於峰值。把有效能量誤當 120 keV 會嚴重低估組織吸收與劑量。

HVL = 5 mm Al corresponds to μ_Al = ln2/0.5 cm ≈ 1.39 cm⁻¹. Checking the attenuation table for aluminium, this μ corresponds approximately to monoenergetic photons of about 40–45 keV, so the effective energy is about **40–50 keV**, roughly one-third to one-half of the kVp, not 120 keV. The reason is that 120 kVp indicates only the maximum energy of the spectrum (the maximum kinetic energy of electrons accelerated through 120 kV), while the bulk of the spectrum consists of large numbers of low-energy bremsstrahlung photons, so the mean energy is far below the peak. Mistaking the effective energy for 120 keV would seriously underestimate tissue absorption and dose.

## 詳解 9：聲阻抗失配與肺超聲

軟組織 Z ≈ 1.63 MRayl，空氣 Z ≈ 0.0004 MRayl，比值超過 4000 倍。強度反射 R = ((1.63 − 0.0004)/(1.63 + 0.0004))² ≈ **99.9%**，幾乎沒有聲能進入肺實質，充氣肺的內部結構因此無法以常規超聲成像；探頭與皮膚間的空氣層同理，必須以凝膠排除。但這不代表肺超聲無用：臨床上正是利用氣—液界面產生的偽影（A 線、B 線）間接判斷肺水腫與氣胸，偽影本身成為診斷訊息。

Soft tissue has Z ≈ 1.63 MRayl and air has Z ≈ 0.0004 MRayl, a ratio of more than 4000 times. The intensity reflection is R = ((1.63 − 0.0004)/(1.63 + 0.0004))² ≈ **99.9%**, so almost no acoustic energy enters the lung parenchyma, and the internal structure of air-filled lungs therefore cannot be imaged with conventional ultrasound; the same applies to the air layer between probe and skin, which must be excluded with gel. But this does not mean lung ultrasound is useless: clinically, artifacts produced by air–fluid interfaces (A-lines and B-lines) are used precisely to judge pulmonary oedema and pneumothorax indirectly, so the artifact itself becomes diagnostic information.

## 詳解 10：MTF 與 PSF 的傅立葉關係

影像形成可建模為物體與 PSF 的卷積：g(x) = f(x) * PSF(x)。傅立葉變換把卷積變成乘積：G(ω) = F(ω)·ℱ{PSF}(ω)，因此每個空間頻率的幅度被乘上 |ℱ{PSF}(ω)|，正規化後即 MTF。由傅立葉縮放性質，PSF 在空間域越窄，其變換在頻域越寬，高頻成分保留越多，細節與邊緣越清晰，解析度越好。代價是：更窄的 PSF 通常意味著更小像素或更銳利的重建核，每像素光子數減少、或高頻噪聲被放大，SNR 下降。解析度與噪聲的取捨因此不是工程缺陷，而是傅立葉關係與量子統計共同決定的邊界。

Image formation can be modelled as convolution of the object with the PSF: g(x) = f(x) * PSF(x). The Fourier transform turns convolution into multiplication: G(ω) = F(ω)·ℱ{PSF}(ω), so the amplitude at each spatial frequency is multiplied by |ℱ{PSF}(ω)|, which after normalisation is the MTF. By the Fourier scaling property, the narrower the PSF is in the spatial domain, the wider its transform is in the frequency domain, so more high-frequency components are retained, details and edges are clearer, and resolution is better. The price is that a narrower PSF usually means smaller pixels or a sharper reconstruction kernel, so the number of photons per pixel falls or high-frequency noise is amplified, and SNR drops. The trade-off between resolution and noise is therefore not an engineering defect, but a boundary jointly determined by Fourier relationships and quantum statistics.

## 總結與自我檢查 Summary and Self-Check

| 主題 Topic | 關鍵方程式 Key equation | 一句話判讀 |
|---|---|---|
| 衰減 Attenuation | I = I₀e^(−μx) | 對比來自 μ 差異，劑量來自吸收 |
| 半值層 HVL | HVL = ln2/μ | 屏蔽與射束品質的量尺 |
| CT 數值 HU | HU = 1000(μ−μ_water)/μ_water | 空氣 −1000、水 0、骨數百以上 |
| 聲阻抗 Impedance | Z = ρc | 界面反射由 Z 差決定 |
| 反射 Reflection | R = ((Z₂−Z₁)/(Z₂+Z₁))² | 空氣界面約全反射 |
| 都卜勒 Doppler | Δf = 2fₜv cosθ/c | 角度誤差主導速度誤差 |
| 混疊 Aliasing | v_max = PRF·c/(4fₜcosθ) | 深度與最高流速互相牽制 |
| 品質 Quality | CNR = ΔI/σ，SNR ∝ √N | 劑量加倍只換得 √2 的 SNR |

本週五個 takeaways：第一，X 光對比源於光電效應的 Z³ 依賴，kVp 選擇是在對比與劑量之間下注。第二，CT 是線積分的逆問題，ramp filter 補償頻域取樣密度，HU 使衰減可量化比較。第三，超聲只看見聲阻抗界面，弱反射讓能量深入、強反射造成聲影，頻率決定解析度與穿透的平衡。第四，都卜勒把速度編碼為頻移，角度校正與 Nyquist 極限決定量測可信度。第五，所有模態共享同一品質取捨曲面：解析度、對比、噪聲、劑量與速度不能同時最佳化，工程師的工作是依臨床任務選定取捨點並以 MTF、CNR、DQE 等指標驗證。

This week's five takeaways: first, X-ray contrast originates from the Z³ dependence of the photoelectric effect, and choosing kVp is a bet between contrast and dose. Second, CT is the inverse problem of line integrals, the ramp filter compensates for frequency-domain sampling density, and HU makes attenuation quantifiable and comparable. Third, ultrasound sees only acoustic-impedance interfaces; weak reflection lets energy penetrate deeply, strong reflection causes acoustic shadowing, and frequency determines the balance between resolution and penetration. Fourth, Doppler encodes velocity as a frequency shift, and angle correction and the Nyquist limit determine measurement credibility. Fifth, all modalities share the same image-quality trade-off surface: resolution, contrast, noise, dose, and speed cannot all be optimised simultaneously, and the engineer's job is to select the trade-off point according to the clinical task and verify it with metrics such as MTF, CNR, and DQE.

自我檢查：能否不看筆記寫出八條關鍵方程式並定義每個變數？能否估算穿過 10 cm 軟組織的透射比例、5 MHz 探頭的波長、以及 PRF 給定時的最高流速？能否向臨床同事解釋為什麼乳房攝影用低 kVp、胸部 X 光用高 kVp、甲狀腺超聲用高頻而肝臟超聲用低頻？三者皆能，才算把本週物理轉化為工程判斷。

Self-check: Can you write out the eight key equations and define every variable without looking at the notes? Can you estimate the transmission fraction through 10 cm of soft tissue, the wavelength of a 5 MHz probe, and the maximum flow velocity for a given PRF? Can you explain to a clinical colleague why mammography uses low kVp, chest X-ray uses high kVp, thyroid ultrasound uses high frequency, and liver ultrasound uses low frequency? Only when you can do all three have you turned this week's physics into engineering judgement.

```mermaid
mindmap
  root((醫學影像一))
    X 光
      衰減與能譜
      光電效應
      劑量與屏蔽
    CT
      拉東變換
      濾波反投影
      亨斯菲爾德單位
    超聲
      聲阻抗界面
      脈衝回波
      都卜勒頻移
    品質
      解析度與噪聲
      對比雜訊比
      劑量取捨
```
