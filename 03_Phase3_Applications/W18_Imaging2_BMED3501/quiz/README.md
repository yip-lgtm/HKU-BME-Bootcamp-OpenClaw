# Week 18 Quiz — Medical Imaging II (MRI, Nuclear & Optical Imaging) 醫學影像（二）：磁力共振、核醫學與光學影像測驗

> **Course 課程**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging 醫學影像／分子影像
> **Course**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging.
> **Duration 時間**: 45 minutes 分鐘 | **Total points 總分**: 50 (MCQ 選擇題 30 pts, Short Answer 短答題 20 pts)
> **Duration**: 45 minutes | **Total points**: 50 (MCQ 30 pts, Short Answer 20 pts).
> **Instructions 說明**: Scientific calculators permitted 可用科學計算機。Constants provided on last page 常數見文末。
> **Instructions**: Scientific calculators permitted. Constants provided on last page.
> **用途**: 本文件保留原測驗的全部題目與答案，並擴充為可自學的雙語詳解版：先做題，再對照核心心智模型、Deep Dive 與詳解，檢查自己是「背得出」還是「推得出」。
> **Purpose**: This document retains all questions and answers from the original quiz and expands it into a bilingual, self-study detailed-explanation edition: first attempt the questions, then compare your work against the core mental models, Deep Dives and detailed explanations, and check whether you can merely recite the material or can actually derive it.

---

## 本週地圖：三種影像，三種物理訊號

Week 17 的 X 光、CT、超聲波主要量度「結構」：衰減係數與聲阻抗。Week 18 的三種模態則各量一種完全不同的物理量。MRI 量度氫核磁化向量 $\mathbf{M}$ 的進動與弛豫，訊號來自射頻（radiofrequency, RF）感應，完全不用電離輻射；PET 量度正電子湮滅產生的 511 keV 光子對，訊號來自放射性示蹤劑的生物分佈；OCT 量度近紅外光的低相干干涉，訊號來自組織界面的背向散射。三者放在同一份測驗，正是要考你能否在「訊號從哪來、對比由甚麼決定、解像度被甚麼限制、代價是甚麼」四個問題上迅速切換物理圖像，而不是把公式混為一談。

The X-rays, CT and ultrasound of Week 17 mainly measure "structure": attenuation coefficients and acoustic impedance. The three modalities of Week 18 each measure a completely different physical quantity. MRI measures the precession and relaxation of the hydrogen nuclear magnetization vector $\mathbf{M}$, its signal comes from radiofrequency (RF) induction, and it uses no ionizing radiation at all; PET measures the 511 keV photon pairs produced by positron annihilation, and its signal comes from the biological distribution of a radioactive tracer; OCT measures the low-coherence interference of near-infrared light, and its signal comes from backscattering at tissue interfaces. Putting the three in the same quiz is precisely a test of whether you can switch physical pictures rapidly across the four questions "where does the signal come from, what determines the contrast, what limits the resolution, and what is the cost", rather than conflating their formulae.

一個貫穿全卷的對照：MRI 的空間編碼是「人造」的——梯度磁場把位置寫進頻率與相位；PET 的空間編碼是「幾何」的——兩顆光子定義一條反應線（line of response, LOR）；OCT 的深度編碼是「干涉」的——光程差寫進干涉條紋的頻率。理解這三句話，十道選擇題裏大半的干擾項會自動失效。

A contrast that runs through the whole paper: the spatial encoding of MRI is "artificial" — gradient magnetic fields write position into frequency and phase; the spatial encoding of PET is "geometric" — two photons define a line of response (LOR); the depth encoding of OCT is "interferometric" — optical path difference is written into the frequency of the interference fringes. Understand these three sentences, and most of the distractors in the ten multiple-choice questions will automatically fail.

### 中英對照術語表 Terminology

| English | 中文 | 一句話定義 |
|---|---|---|
| Larmor frequency | 拉莫頻率 | 核自旋在 $B_0$ 中進動的頻率 $f_0=(\gamma/2\pi)B_0$ |
| Longitudinal relaxation T1 | 縱向弛豫 | $M_z$ 回復至平衡值 $M_0$ 的時間常數，能量交給晶格 |
| Transverse relaxation T2 | 橫向弛豫 | $M_{xy}$ 因自旋—自旋去相位而衰減的時間常數 |
| T2-star T2* | 表觀橫向弛豫 | T2 再加上靜磁場不均勻造成的額外去相位 |
| Free induction decay (FID) | 自由感應衰減 | 90° 脈衝後線圈接收到的衰減振盪訊號 |
| Spin echo | 自旋回波 | 90°–180° 脈衝組合，180° 重聚靜態不均勻造成的相位 |
| k-space | k 空間 | MRI 原始數據的空間頻率域，傅里葉變換後得影像 |
| Positron emission tomography (PET) | 正電子發射斷層掃描 | 偵測湮滅光子對以重建示蹤劑分佈 |
| Standardized uptake value (SUV) | 標準化攝取值 | 組織活度濃度除以「全身均勻分佈」時的濃度 |
| Coincidence detection | 符合偵測 | 兩探測器在極短時間窗內同時觸發才算一事件 |
| Line of response (LOR) | 反應線 | 連接兩個同時觸發探測器的直線，湮滅點在其上 |
| Scatter / random coincidence | 散射／隨機符合 | 光子散射改向／兩個無關光子偶然同窗，皆為噪聲 |
| Optical coherence tomography (OCT) | 光學相干斷層掃描 | 低相干干涉量度背向散射光的深度剖面 |
| Coherence length | 相干長度 | 光源保持干涉能力的光程差上限，決定 OCT 軸向解像度 |
| Axial / lateral resolution | 軸向／橫向解像度 | 沿光束方向／垂直光束方向可分辨的最小距離 |

---

## Part I: Multiple Choice Questions 選擇題 (30 points — 3 pts each)

**Q1.** The Larmor frequency for ¹H at 3.0 T is approximately ¹H 在 3.0 T 的拉莫頻率約為:

**Q1.** The Larmor frequency for ¹H at 3.0 T is approximately ¹H:
- (A) 42.58 MHz
- (B) 63.9 MHz
- (C) 127.7 MHz
- (D) 298.1 MHz

**Q2.** In MRI, the T1 relaxation time represents T1 弛豫時間代表:

**Q2.** In MRI, the T1 relaxation time represents T1:
- (A) Decay of transverse magnetization due to spin-spin interactions 橫向磁化因自旋—自旋作用衰減
  (A) Decay of transverse magnetization due to spin-spin interactions.
- (B) Recovery of longitudinal magnetization to thermal equilibrium 縱向磁化回復熱平衡
  (B) Recovery of longitudinal magnetization to thermal equilibrium.
- (C) Dephasing due to static magnetic field inhomogeneities 靜磁場不均勻造成去相位
  (C) Dephasing due to static magnetic field inhomogeneities.
- (D) The decay of the free induction decay (FID) signal FID 訊號的衰減
  (D) The decay of the free induction decay (FID) signal FID.

**Q3.** The T2* (T2-star) relaxation time is T2* 是:

**Q3.** The T2* (T2-star) relaxation time is T2*:
- (A) Always equal to T2 永遠等於 T2
  (A) Always equal to T2.
- (B) Always shorter than T2 due to additional dephasing from field inhomogeneity 因場不均勻額外去相位而永遠短於 T2
  (B) Always shorter than T2 due to additional dephasing from field inhomogeneity.
- (C) Longer than T2 because it includes spin echo contributions 因包含自旋回波而長於 T2
  (C) Longer than T2 because it includes spin echo contributions.
- (D) Independent of the magnetic field strength B₀ 與主磁場強度無關
  (D) Independent of the magnetic field strength B₀.

**Q4.** The spatial resolution of PET is primarily limited by PET 空間解像度主要受限於:

**Q4.** The spatial resolution of PET is primarily limited by PET:
- (A) The speed of light in tissue 光在組織中的速度
  (A) The speed of light in tissue.
- (B) The positron range and non-colinearity of annihilation photons 正電子射程與湮滅光子非共線性
  (B) The positron range and non-colinearity of annihilation photons.
- (C) The wavelength of 511 keV γ-photons 511 keV 光子的波長
  (C) The wavelength of 511 keV γ-photons 511 keV.
- (D) The gyromagnetic ratio of ¹⁸F ¹⁸F 的旋磁比
  (D) The gyromagnetic ratio of ¹⁸F ¹⁸F.

**Q5.** The SUV for a tissue with activity concentration of 8 kBq/g, injected dose of 370 MBq, and patient weight of 80 kg is approximately 組織活度濃度 8 kBq/g、注射劑量 370 MBq、體重 80 kg，SUV 約為:

**Q5.** The SUV for a tissue with activity concentration of 8 kBq/g, injected dose of 370 MBq, and patient weight of 80 kg is approximately:
- (A) 0.9
- (B) 1.7
- (C) 8.5
- (D) 17.2

**Q6.** After a 90° RF pulse in MRI, the transverse magnetization M_xy at time t = TE (where TE >> T2) is approximately 90° 脈衝後，當 TE >> T2 時 $M_{xy}$ 約為:

After a 90° RF pulse in MRI, the transverse magnetization $M_{xy}$ at time t = TE (where TE >> T2) is approximately:
- (A) M₀ (unchanged 不變)
  (A) M₀ (unchanged).
- (B) M₀ × e^(-TE/T1)
- (C) M₀ × e^(-TE/T2)
- (D) Approximately zero 約為零
  (D) Approximately zero.

**Q7.** In a spin echo MRI sequence, the 180° pulse 自旋回波序列中的 180° 脈衝:

**Q7.** In a spin echo MRI sequence, the 180° pulse:
- (A) Eliminates T1 relaxation effects 消除 T1 效應
  (A) Eliminates T1 relaxation effects.
- (B) Refocuses spins dephased by static field inhomogeneities (but not T2 effects) 重聚靜態場不均勻造成的去相位（但不能逆轉 T2）
  (B) Refocuses spins dephased by static field inhomogeneities (but not T2 effects)
- (C) Increases the signal by a factor of 2 令訊號加倍
  (C) Increases the signal by a factor of 2.
- (D) Reverses the direction of precession 逆轉進動方向
  (D) Reverses the direction of precession.

**Q8.** The half-life of ¹⁸F used in FDG-PET is approximately FDG-PET 所用 ¹⁸F 的半衰期約為:

**Q8.** The half-life of ¹⁸F used in FDG-PET is approximately FDG-PET:
- (A) 6 hours 小時
  (A) 6 hours.
- (B) 20 minutes 分鐘
  (B) 20 minutes.
- (C) 68 minutes 分鐘
  (C) 68 minutes.
- (D) 110 minutes 分鐘
  (D) 110 minutes.

**Q9.** In T1-weighted MRI, fat appears bright because T1 加權影像中脂肪呈亮色，因為:

**Q9.** In T1-weighted MRI, fat appears bright because T1:
- (A) Fat has a very long T1, so it is still saturated at typical TR values 脂肪 T1 很長，在一般 TR 下仍被飽和
  (A) Fat has a very long T1, so it is still saturated at typical TR values.
- (B) Fat has a very short T1, so it recovers most fully between TR intervals 脂肪 T1 很短，在 TR 間隔內回復得最完全
  (B) Fat has a very short T1, so it recovers most fully between TR intervals.
- (C) Fat has a long T2, so it appears bright on T2W images 脂肪 T2 長，所以在 T2 加權呈亮
  (C) Fat has a long T2, so it appears bright on T2W images.
- (D) Fat contains gadolinium from the contrast agent 脂肪含造影劑釓
  (D) Fat contains gadolinium from the contrast agent.

**Q10.** The primary advantage of OCT over other imaging modalities is OCT 相對其他模態的主要優勢是:

**Q10.** The primary advantage of OCT over other imaging modalities is OCT:
- (A) Deep penetration (5-10 cm) 穿透深
  (A) Deep penetration (5-10 cm)
- (B) Micron-level axial resolution (3-10 μm) 微米級軸向解像度
  (B) Micron-level axial resolution (3-10 μm)
- (C) No need for coupling medium 無需耦合介質
  (C) No need for coupling medium.
- (D) Ability to image through bone 能穿透骨骼成像
  (D) Ability to image through bone.

---

## Part II: Short Answer Questions 短答題 (20 points — 4 pts each)

**Q11.** State the Larmor equation and calculate the resonance frequency f₀ for ¹H at 1.5 T. If the B₀ field varies by ±5 ppm across a 1 mm voxel, what is the resulting frequency variation? 寫出拉莫方程，計算 ¹H 在 1.5 T 的共振頻率；若 1 mm 體素內 $B_0$ 變化 ±5 ppm，頻率變化是多少？(4 pts)

State the Larmor equation and calculate the resonance frequency f₀ for ¹H at 1.5 T. If the B₀ field varies by ±5 ppm across a 1 mm voxel, what is the resulting frequency variation? (4 pts)

**Q12.** Compare the information content of the center vs. periphery of k-space in MRI. If you acquire only the outer 50% of k-space (zeroing the center), what happens to the image? 比較 k 空間中心與外圍的資訊內容；若只採集外圍 50%（中心置零），影像會怎樣？(4 pts)

Compare the information content of the center vs. periphery of k-space in MRI. If you acquire only the outer 50% of k-space (zeroing the center), what happens to the image? (4 pts)

**Q13.** Write the SUV formula and calculate SUV for: tissue activity = 12 kBq/g, injected dose = 370 MBq, patient weight = 65 kg. What does an SUV > 4 suggest about the tissue? 寫出 SUV 公式並計算（組織活度 12 kBq/g、注射 370 MBq、體重 65 kg）；SUV > 4 提示甚麼？(4 pts)

Write the SUV formula and calculate SUV for: tissue activity = 12 kBq/g, injected dose = 370 MBq, patient weight = 65 kg. What does an SUV > 4 suggest about the tissue? (4 pts)

**Q14.** Explain why PET requires coincidence detection rather than single γ-photon detection. What are the three types of coincidences in PET, and which one is the primary noise source? 為何 PET 需要符合偵測而非單光子偵測？三種符合事件是甚麼，哪種是主要噪聲？(4 pts)

Explain why PET requires coincidence detection rather than single γ-photon detection. What are the three types of coincidences in PET, and which one is the primary noise source? (4 pts)

**Q15.** Explain the principle of optical coherence tomography (OCT). Why is interferometry required rather than direct time-of-flight measurement (as in ultrasound)? 解釋 OCT 原理；為何必須用干涉法而不能像超聲波般直接量飛行時間？(4 pts)

Explain the principle of optical coherence tomography (OCT). Why is interferometry required rather than direct time-of-flight measurement (as in ultrasound)? (4 pts)

---

## Answer Key 答案與簡要理據

### Part I: MCQ Answers 選擇題答案

| Q | Answer | Topic 理據 |
|---|--------|-------|
| Q1 | **C** | $f_0 = 42.58 \times 3.0 = 127.7$ MHz；42.58 是每特斯拉的頻率，63.9 是 1.5 T 的值，298 是 7 T 的值 |
| Q2 | **B** | T1：$M_z$ 回復至 $M_0$，能量由自旋系統交給晶格（lattice） |
| Q3 | **B** | T2* < T2；$1/T_2^* = 1/T_2 + 1/T_2'$，$T_2'$ 來自靜態場不均勻 |
| Q4 | **B** | PET 解像度受正電子射程（¹⁸F 約 0.5 mm）、非共線性（約 0.5 mm）與探測器尺寸（約 4 mm）限制；511 keV 波長僅約 2.4 pm，與解像度無關 |
| Q5 | **B** | SUV $= 8 / (370000/80000) = 8/4.625 = 1.73 \approx 1.7$，注意 MBq 要換算為 kBq |
| Q6 | **D** | $M_{xy}$ 以 T2（梯度回波則以 T2*）衰減；TE >> T2 時指數項趨零，約為零 |
| Q7 | **B** | 180° 脈衝把靜態不均勻累積的相位翻轉重聚；真正的 T2 去相位是隨機的，不可逆轉 |
| Q8 | **D** | $T_{1/2}$(¹⁸F) = 109.8 min ≈ 110 min；68 min 是 ⁶⁸Ga，6 h 是 ⁹⁹ᵐTc |
| Q9 | **B** | 脂肪 T1 約 250 ms（1.5 T），短 T1 在 TR=500 ms 已回復約 86%，故 T1 加權呈亮 |
| Q10 | **B** | OCT 軸向解像度 3–10 μm，為臨床模態之最；代價是穿透僅 1–3 mm |

### Part II: Short Answer Model Answers 短答題範答（修正版）

**Q11**：拉莫方程 $\omega_0 = \gamma B_0$，即 $f_0 = (\gamma/2\pi)B_0 = 42.58 \times 1.5 = 63.87$ MHz。±5 ppm 即相對變化 $\pm5\times10^{-6}$，$\Delta B = \pm5\times10^{-6}\times1.5\ \text{T} = \pm7.5\ \mu\text{T}$，頻率變化 $\Delta f = (\gamma/2\pi)\Delta B = 42.58\times10^6 \times 7.5\times10^{-6} \approx \pm319$ Hz。（注意：$\pm2.0\times10^3$ rad/s 是角頻率變化 $\Delta\omega$，不是 $\Delta f$，這是原答案的單位錯誤。）

**Q11**: The Larmor equation is $\omega_0 = \gamma B_0$, that is, $f_0 = (\gamma/2\pi)B_0 = 42.58 \times 1.5 = 63.87$ MHz. ±5 ppm means a relative change of $\pm5\times10^{-6}$, so $\Delta B = \pm5\times10^{-6}\times1.5\ \text{T} = \pm7.5\ \mu\text{T}$, and the frequency variation is $\Delta f = (\gamma/2\pi)\Delta B = 42.58\times10^6 \times 7.5\times10^{-6} \approx \pm319$ Hz. (Note: $\pm2.0\times10^3$ rad/s is the angular-frequency variation $\Delta\omega$, not $\Delta f$; this was a unit error in the original answer.)

**Q12**：k 空間中心是低空間頻率，決定影像的整體對比與信噪比（signal-to-noise ratio, SNR）；外圍是高空間頻率，決定邊緣、細節與解像度。把中心置零等於高通濾波：影像平均亮度歸零、失去對比，只剩邊緣輪廓與振鈴（ringing）；反之只留中心則影像模糊但對比保留。

**Q12**: The center of k-space contains low spatial frequencies and determines the overall contrast and signal-to-noise ratio (SNR) of the image; the periphery contains high spatial frequencies and determines edges, detail and resolution. Zeroing the center is equivalent to high-pass filtering: the mean image brightness falls to zero, contrast is lost, and only edge outlines and ringing remain; conversely, keeping only the center makes the image blurry but preserves contrast.

**Q13**：SUV $= r_{\text{tissue}}/(D_{\text{inj}}/W) = 12\ \text{kBq/g} \div (370000\ \text{kBq}/65000\ \text{g}) = 12/5.69 = 2.11$。SUV > 4（尤其 SUVmax）提示代謝高度活躍，對惡性腫瘤的懷疑上升，但感染與炎症同樣攝取 FDG，不能單憑 SUV 定診。

**Q13**: SUV $= r_{\text{tissue}}/(D_{\text{inj}}/W) = 12\ \text{kBq/g} \div (370000\ \text{kBq}/65000\ \text{g}) = 12/5.69 = 2.11$. An SUV > 4 (especially SUVmax) suggests highly active metabolism and raises suspicion of a malignant tumour, but infection and inflammation also take up FDG, so a diagnosis cannot be made on SUV alone.

**Q14**：單顆 511 keV 光子不帶方向資訊，無法定位；湮滅產生的光子對近乎背對背（180°），兩探測器同時觸發便定義一條 LOR，湮滅點必在其上——這就是「電子準直」（electronic collimation），無需鉛準直器。三種事件：真符合（true，訊號）、散射符合（scatter，一光子康普頓散射改向，LOR 錯誤）、隨機符合（random，兩個無關光子偶然落入同一時間窗）。臨床 3D PET 中散射分數可達 30–40%，通常是最大的噪聲與對比損失來源；隨機符合則隨活度平方上升，在高計數率時變得重要。

**Q14**: A single 511 keV photon carries no directional information and cannot be localized; the photon pair produced by annihilation is nearly back-to-back (180°), so when two detectors trigger simultaneously they define an LOR on which the annihilation point must lie — this is "electronic collimation", requiring no lead collimator. There are three types of events: true coincidences (true, the signal), scatter coincidences (scatter, in which one photon undergoes Compton scattering and changes direction, giving a wrong LOR), and random coincidences (random, in which two unrelated photons happen to fall into the same time window). In clinical 3D PET the scatter fraction can reach 30–40% and is usually the largest source of noise and contrast loss; random coincidences, by contrast, rise with the square of the activity and become important at high count rates.

**Q15**：OCT 是低相干干涉儀：光源分束至參考臂與樣品臂，組織背向散射光與參考光干涉，干涉圖的傅里葉變換給出深度剖面。直接量飛行時間不可行：光速 $3\times10^8$ m/s，1 mm 深度的往返時間 $t = 2\times10^{-3}/3\times10^8 \approx 6.7$ ps（皮秒，不是飛秒），電子探測器無法分辨；干涉法把光程差編碼為條紋相位／頻率，繞過了電子速度極限，達到微米級解像度。

**Q15**: OCT is a low-coherence interferometer: the light source is split into a reference arm and a sample arm, light backscattered from tissue interferes with the reference light, and the Fourier transform of the interferogram gives the depth profile. Direct measurement of time of flight is not feasible: the speed of light is $3\times10^8$ m/s, so the round-trip time for a depth of 1 mm is $t = 2\times10^{-3}/3\times10^8 \approx 6.7$ ps (picoseconds, not femtoseconds), which electronic detectors cannot resolve; interferometry encodes optical path difference as fringe phase/frequency, bypassing the electronic speed limit and achieving micron-level resolution.

---

## 5 個核心心智模型

### 模型 1：共振即選址——拉莫頻率把磁場寫進頻率（Bloch 1946；Purcell 1946）

Felix Bloch 與 Edward Purcell 在 1946 年獨立發現核磁共振。機制：自旋不為零的核在 $B_0$ 中像陀螺般進動，頻率嚴格正比於局部磁場；RF 脈衝只有在頻率對準 $f_0$ 時才有效翻轉磁化向量。BME 應用：MRI 的選層（slice selection）就是在梯度場中只激發頻率對應某一薄層的自旋——1.5 T 時 ¹H 為 63.87 MHz，3 T 為 127.7 MHz，7 T 約 298 MHz。具體數字：選層梯度 10 mT/m、RF 頻寬 1.28 kHz 時層厚 $\Delta z = \Delta f/((\gamma/2\pi)G) = 1280/(42.58\times10^6\times0.01) \approx 3.0$ mm。記住這條比例關係，Q1、Q11 都只是換數字。

Mental model 1: Felix Bloch and Edward Purcell independently discovered nuclear magnetic resonance in 1946. The mechanism is that nuclei with non-zero spin precess like gyroscopes in $B_0$, at a frequency strictly proportional to the local magnetic field; an RF pulse flips the magnetization vector effectively only when its frequency is tuned to $f_0$. BME application: slice selection in MRI means exciting, within a gradient field, only the spins whose frequency corresponds to one thin slice — at 1.5 T, ¹H is at 63.87 MHz, at 3 T at 127.7 MHz, and at 7 T at about 298 MHz. A concrete number: with a slice-selection gradient of 10 mT/m and an RF bandwidth of 1.28 kHz, the slice thickness is $\Delta z = \Delta f/((\gamma/2\pi)G) = 1280/(42.58\times10^6\times0.01) \approx 3.0$ mm. Remember this proportionality, and Q1 and Q11 are merely changes of numbers.

### 模型 2：兩種弛豫，兩種對比——T1 是「充電」，T2 是「散隊」（Bloch 1946；Damadian 1971）

Bloch 方程把磁化向量拆成縱向與橫向兩個獨立的時間常數。T1 是能量交換：$M_z$ 以指數回復，脂肪約 250 ms、肌肉約 900 ms、腦脊液約 4000 ms（1.5 T 量級）。T2 是相位散失：自旋間磁場互相擾動，$M_{xy}$ 衰減，腦組織約 80–100 ms。Raymond Damadian 在 1971 年報告腫瘤組織 T1 較長，啟發了「弛豫時間即對比」的成像思想。BME 應用：短 TR、短 TE 得 T1 加權（脂肪亮、腦脊液暗）；長 TR、長 TE 得 T2 加權（水亮）。選 TR、TE 本質上是在兩條指數曲線之間挑最大差異點。

Mental model 2: The Bloch equations split the magnetization vector into two independent time constants, longitudinal and transverse. T1 is energy exchange: $M_z$ recovers exponentially, with fat at about 250 ms, muscle at about 900 ms, and cerebrospinal fluid at about 4000 ms (at the 1.5 T scale). T2 is loss of phase: the magnetic fields of neighbouring spins perturb one another and $M_{xy}$ decays, with brain tissue at about 80–100 ms. Raymond Damadian reported in 1971 that tumour tissue has a longer T1, inspiring the imaging idea that "relaxation time is contrast". BME application: a short TR and short TE give T1 weighting (fat bright, cerebrospinal fluid dark); a long TR and long TE give T2 weighting (water bright). Choosing TR and TE is essentially picking the point of maximum difference between two exponential curves.

### 模型 3：k 空間即影像的「配方表」——中心管對比，外圍管細節（Lauterbur 1973；Mansfield 1977）

Paul Lauterbur 1973 年提出用梯度編碼位置，Peter Mansfield 1977 年發展回波平面成像（echo-planar imaging, EPI）快速填滿 k 空間。機制：梯度令相位與頻率隨位置線性變化，採集到的訊號正是物體磁化分佈的傅里葉變換；k 空間每一點都貢獻到全幅影像，沒有「某點對應某像素」。具體數字：視野（field of view, FOV）240 mm、矩陣 256 時像素約 0.94 mm；k 空間採樣間距 $\Delta k = 1/\text{FOV}$，最大 $|k|$ 決定解像度 $\Delta x = 1/(2k_{\max})$。BME 應用：並行成像、壓縮感知都是在「少採 k 空間但補得回來」上做文章。

Mental model 3: Paul Lauterbur proposed using gradients to encode position in 1973, and Peter Mansfield developed echo-planar imaging (EPI) in 1977 to fill k-space rapidly. The mechanism is that gradients make phase and frequency vary linearly with position, and the acquired signal is exactly the Fourier transform of the object's magnetization distribution; every point in k-space contributes to the whole image, and there is no sense in which "a given point corresponds to a given pixel". A concrete number: with a field of view (FOV) of 240 mm and a matrix of 256, a pixel is about 0.94 mm; the k-space sampling interval is $\Delta k = 1/\text{FOV}$, and the maximum $|k|$ determines the resolution, $\Delta x = 1/(2k_{\max})$. BME application: parallel imaging and compressed sensing are both exercises in "acquiring less of k-space but being able to fill it back in".

### 模型 4：湮滅幾何即準直器——PET 用巧合換靈敏度（Phelps 1975；Ter-Pogossian 1975）

Michael Phelps 與 Michel Ter-Pogossian 等人在 1970 年代中期建成早期 PET。機制：正電子與電子湮滅產生兩顆 511 keV 光子，近乎 180° 反向；符合電路只接受時間窗（現代約 4–6 ns，飛行時間 PET 更量度到約 200–400 ps）內同時到達的事件對，於是不需要吸收式準直器，靈敏度比 SPECT 高約兩個數量級。代價：解像度下限由正電子射程（¹⁸F 平均約 0.6 mm、⁸²Rb 可達數 mm）與非共線性（約 0.25° 偏角，全身掃描器約貢獻 1–2 mm）決定。BME 應用：FDG-PET 腫瘤分期、腦代謝與心肌存活評估。

Mental model 4: Michael Phelps, Michel Ter-Pogossian and others built the early PET scanners in the mid-1970s. The mechanism is that a positron annihilates with an electron to produce two 511 keV photons travelling nearly 180° apart; the coincidence circuit accepts only event pairs arriving simultaneously within a time window (about 4–6 ns in modern systems, with time-of-flight PET further measuring to about 200–400 ps), so no absorptive collimator is needed and the sensitivity is about two orders of magnitude higher than SPECT. The cost is that the resolution floor is set by the positron range (on average about 0.6 mm for ¹⁸F, up to several mm for ⁸²Rb) and by non-collinearity (a deviation angle of about 0.25°, contributing about 1–2 mm in a whole-body scanner). BME application: FDG-PET tumour staging, and assessment of brain metabolism and myocardial viability.

### 模型 5：相干長度即深度尺——OCT 用干涉繞過電子速度（Huang 1991）

David Huang 等人 1991 年在《Science》發表 OCT。機制：寬頻低相干光源的相干長度只有數微米，只有當樣品臂與參考臂光程差在相干長度內時才出現干涉；掃描參考臂（時域）或分析光譜干涉圖（頻域）即可逐深度讀出背向散射。具體數字：中心波長 840 nm、頻寬 50 nm 時軸向解像度約 $0.44\lambda_0^2/\Delta\lambda \approx 6.2\ \mu\text{m}$（空氣中）；眼科 OCT 已達約 3–5 μm。BME 應用：視網膜分層、冠狀動脈內斑塊成像、皮膚與術中邊緣評估——解像度近組織學，穿透僅 1–3 mm。

Mental model 5: David Huang and colleagues published OCT in *Science* in 1991. The mechanism is that a broadband low-coherence source has a coherence length of only a few micrometres, so interference appears only when the optical path difference between the sample arm and the reference arm lies within the coherence length; scanning the reference arm (time domain) or analysing the spectral interferogram (frequency domain) then reads out the backscattering depth by depth. A concrete number: at a centre wavelength of 840 nm and a bandwidth of 50 nm, the axial resolution is about $0.44\lambda_0^2/\Delta\lambda \approx 6.2\ \mu\text{m}$ (in air); ophthalmic OCT has reached about 3–5 μm. BME application: retinal layer imaging, imaging of plaque inside the coronary arteries, and assessment of skin and intraoperative margins — resolution close to histology, but penetration of only 1–3 mm.

```mermaid
mindmap
  root Week 18 Imaging
    MRI
      Larmor resonance
      T1 recovery
      T2 decay
      k-space encoding
    PET
      Positron annihilation
      Coincidence LOR
      SUV quantification
    OCT
      Low coherence interferometry
      Micron axial resolution
      Millimetre penetration
```

---

## 3 個根本分歧

### 分歧 1：高場強 MRI 是不是「愈高愈好」？

支持高場（3 T、7 T）一方：SNR 近乎隨 $B_0$ 線性上升，可換取更高解像度或更短掃描；化學位移與磁敏感對比增強，功能 MRI 的 BOLD 對比亦隨場強上升。反對一方：T1 隨場強延長（腦白質 T1 由 1.5 T 約 600 ms 升至 3 T 約 850 ms），對比效率未必同步；射頻波長在組織中縮短，$B_1$ 不均勻與比吸收率（specific absorption rate, SAR）問題惡化；金屬植入物偽影與安全風險上升，造價與維護費大增。含意：臨床常規多數在 1.5–3 T 之間取捨，7 T 主要用於腦科學研究；「場強」是系統工程取捨，不是單調的美德。

The side supporting high field (3 T, 7 T) argues that SNR rises almost linearly with $B_0$ and can be traded for higher resolution or shorter scans; chemical-shift and susceptibility contrast are enhanced, and the BOLD contrast of functional MRI also rises with field strength. The opposing side argues that T1 lengthens with field strength (white-matter T1 rises from about 600 ms at 1.5 T to about 850 ms at 3 T), so contrast efficiency does not necessarily keep pace; the RF wavelength in tissue shortens, worsening $B_1$ inhomogeneity and specific absorption rate (SAR) problems; metal-implant artefacts and safety risks rise, and purchase and maintenance costs increase greatly. The implication is that routine clinical practice mostly makes its trade-off between 1.5 and 3 T, while 7 T is used mainly for brain-science research; "field strength" is a systems-engineering trade-off, not a monotonic virtue.

### 分歧 2：SUV 能否作為跨中心、跨時間的定量標準？

支持一方：SUV 計算簡單、無需動脈採血，SUVmax 對重建參數相對不敏感，臨床試驗與療效評估（如 PERCIST 框架）廣泛採用。反對一方：SUV 受注射後時間、血糖、體組成（脂肪攝取低，肥胖者 SUV 被高估，故有 SUL 瘦體重校正）、重建算法與部分容積效應影響，同一病灶跨掃描器可差 10–30%；全動力學建模（Patlak 分析、$K_i$）更準確但流程繁重。含意：SUV 適合「同一病人、同一協議」的縱向比較；把它當絕對生物常數跨院比較，是常見的過度詮釋。

The supporting side argues that SUV is simple to calculate, needs no arterial blood sampling, SUVmax is relatively insensitive to reconstruction parameters, and it is widely adopted in clinical trials and treatment-response assessment (such as the PERCIST framework). The opposing side argues that SUV is affected by the time after injection, blood glucose, body composition (fat takes up little, so SUV is overestimated in obese patients, hence the SUL lean-body-mass correction), reconstruction algorithms and the partial-volume effect, so the same lesion can differ by 10–30% across scanners; full kinetic modelling (Patlak analysis, $K_i$) is more accurate but the workflow is cumbersome. The implication is that SUV suits longitudinal comparison in "the same patient, under the same protocol"; treating it as an absolute biological constant for comparison across hospitals is a common over-interpretation.

### 分歧 3：OCT 的微米解像度能否取代組織活檢？

支持一方：OCT 是即時、在體的「光學活檢」，視網膜分層與冠脈斑塊纖維帽厚度（薄帽纖維粥樣斑塊，帽厚 < 65 μm）已直接指導臨床決策，無需取樣、無出血風險。反對一方：穿透僅 1–3 mm，看不到深部病變；對比來自散射而非細胞特異標記，無法分辨腫瘤的分子亞型與分級；血液強散射，血管內成像要沖洗造影劑。含意：OCT 與活檢是互補而非替代——OCT 回答「結構在哪一層、多厚」，病理回答「細胞是甚麼」。影像模態的競爭多數是這種錯位互補，而非贏家通吃。

The supporting side argues that OCT is a real-time, in-vivo "optical biopsy", and that retinal layering and the fibrous-cap thickness of coronary plaque (thin-cap fibroatheroma, cap thickness < 65 μm) already directly guide clinical decisions, with no sampling and no bleeding risk. The opposing side argues that penetration is only 1–3 mm, so deep lesions cannot be seen; the contrast comes from scattering rather than cell-specific labels, so the molecular subtype and grade of a tumour cannot be distinguished; and blood scatters strongly, so intravascular imaging requires flushing with contrast medium. The implication is that OCT and biopsy are complementary rather than substitutes — OCT answers "which layer is the structure in, and how thick is it", while pathology answers "what are the cells". Competition between imaging modalities is mostly this kind of offset complementarity, not winner-takes-all.

---

## 10 個深度問題

1. 為何 180° 脈衝能逆轉靜態場不均勻的去相位，卻逆轉不了真正的 T2？兩者在「相位記憶」上有何本質分別？
   Why can a 180° pulse reverse dephasing from static field inhomogeneity but not true T2? What is the essential difference between the two in terms of "phase memory"?
2. 若把 TR 由 500 ms 延長至 3000 ms，T1 加權影像中脂肪與腦脊液的亮度對比會如何變化？用指數回復量化。
   If TR is lengthened from 500 ms to 3000 ms, how does the brightness contrast between fat and cerebrospinal fluid in a T1-weighted image change? Quantify it using exponential recovery.
3. k 空間中心置零與外圍置零，影像偽影有何不同？為何前者看起來像「邊緣浮雕」而非單純變暗？
   How do the image artefacts differ between zeroing the centre of k-space and zeroing its periphery? Why does the former look like an "edge relief" rather than simply becoming darker?
4. PET 解像度為何與 511 keV 光子波長幾乎無關？列出三個真正的限制因素並估算量級。
   Why is PET resolution almost unrelated to the wavelength of 511 keV photons? List three genuine limiting factors and estimate their orders of magnitude.
5. 兩位病人同一病灶 SUV 分別為 2.1 與 4.2，能否斷言後者「代謝活躍一倍」？列出至少三個混雜因素。
   Two patients have SUVs of 2.1 and 4.2 respectively for the same lesion; can one conclude that the latter is "twice as metabolically active"? List at least three confounding factors.
6. 隨機符合率隨活度如何縮放？為何注射劑量加倍不令影像質素加倍？
   How does the random-coincidence rate scale with activity? Why does doubling the injected dose not double the image quality?
7. OCT 軸向解像度由光源頻寬決定、橫向解像度由聚焦決定——為何兩者可以解耦？這與顯微鏡有何不同？
   The axial resolution of OCT is determined by the source bandwidth and its lateral resolution by focusing — why can the two be decoupled? How does this differ from a microscope?
8. 1.5 T 與 3 T 的化學位移偽影（脂肪—水頻差）相差多少 Hz？對讀片有何實際影響？
   By how many Hz does the chemical-shift artefact (the fat–water frequency difference) differ between 1.5 T and 3 T? What is the practical effect on image reading?
9. FDG-PET 中為何要等注射後約 60 分鐘才掃描？太早與太晚各有甚麼問題？
   Why must one wait about 60 minutes after injection before scanning in FDG-PET? What problems arise from scanning too early and too late, respectively?
10. 若要成像「深 5 cm、解像度 100 μm、即時」的腦組織，三種模態各在哪一項指標上失敗？這說明甚麼普遍規律？
   If one wanted to image brain tissue that is "5 cm deep, at 100 μm resolution, in real time", on which metric would each of the three modalities fail? What general rule does this illustrate?

```mermaid
flowchart TD
  A[臨床問題] --> B{需要甚麼資訊}
  B --> C[軟組織對比與解剖]
  B --> D[代謝與分子分佈]
  B --> E[微米級層狀結構]
  C --> F[MRI 無電離輻射]
  D --> G[PET 需示蹤劑]
  E --> H[OCT 穿透淺]
  F --> I[檢查金屬植入物]
  G --> J[檢查血糖與攝取時間]
  H --> K[檢查目標深度]
```

---

## Deep Dive 1 拉莫共振與空間編碼 Larmor Resonance and Spatial Encoding

MRI 的一切由一條比例關係出發：進動頻率正比於局部磁場。主磁場 $B_0$ 提供基準頻率，梯度場 $G$ 在其上疊加位置依賴的微小變化，於是「頻率即位置」。選層、頻率編碼（frequency encoding）與相位編碼（phase encoding）是同一原理的三種用法：選層在激發時用，頻率編碼在讀出時用，相位編碼在兩者之間用短暫梯度把位置寫進相位。

Everything in MRI starts from one proportionality: the precession frequency is proportional to the local magnetic field. The main field $B_0$ provides the reference frequency, and the gradient field $G$ superimposes a small position-dependent variation on it, so that "frequency is position". Slice selection, frequency encoding and phase encoding are three uses of the same principle: slice selection is used at excitation, frequency encoding during readout, and phase encoding in between, where a brief gradient writes position into phase.

$$f_0 = \frac{\gamma}{2\pi} B_0, \qquad \omega_0 = \gamma B_0$$

其中 $\gamma$ 為旋磁比（gyromagnetic ratio），¹H 的 $\gamma/2\pi = 42.58$ MHz/T；$f_0$ 單位 Hz，$\omega_0$ 單位 rad/s。數值例：$B_0 = 3.0$ T 時 $f_0 = 127.7$ MHz（Q1）；場不均勻 ±5 ppm 於 1.5 T 造成 $\Delta f = \pm319$ Hz（Q11 修正值），這已與每像素頻寬（典型約 100–500 Hz/pixel）同量級，所以勻場（shimming）不好會直接造成幾何扭曲與訊號丟失。真實案例：功能 MRI 的 EPI 序列對場不均勻極敏感，耳道與額竇附近的磁敏感界面造成訊號丟失，正是 T2* 縮短與像素位移的臨床表現。

Here $\gamma$ is the gyromagnetic ratio, and for ¹H, $\gamma/2\pi = 42.58$ MHz/T; $f_0$ is in Hz and $\omega_0$ in rad/s. A numerical example: at $B_0 = 3.0$ T, $f_0 = 127.7$ MHz (Q1); a field inhomogeneity of ±5 ppm at 1.5 T produces $\Delta f = \pm319$ Hz (the corrected value in Q11), which is already of the same order as the bandwidth per pixel (typically about 100–500 Hz/pixel), so poor shimming directly causes geometric distortion and signal loss. A real case: the EPI sequence in functional MRI is extremely sensitive to field inhomogeneity, and the signal loss near susceptibility interfaces at the ear canals and frontal sinuses is precisely the clinical manifestation of T2* shortening and pixel displacement.

```mermaid
sequenceDiagram
  participant RF as RF pulse
  participant Spin as Hydrogen spins
  participant Grad as Gradient coils
  participant Coil as Receiver coil
  Grad->>Spin: Slice gradient on
  RF->>Spin: 90 degree pulse at f0
  Grad->>Spin: Phase encoding blip
  Grad->>Spin: Readout gradient on
  Spin-->>Coil: FID signal with position coded
  Coil->>Coil: Fill one k-space line
```

## Deep Dive 2 T1、T2 與對比生成 Relaxation and Contrast

90° 脈衝把 $M_z$ 全部翻到橫向平面。此後兩個過程同時進行、互不干擾：$M_z$ 以 T1 回復（自旋—晶格弛豫，spin-lattice relaxation），$M_{xy}$ 以 T2 衰減（自旋—自旋弛豫，spin-spin relaxation）。梯度回波量到的是 T2*，因為靜態場不均勻額外加速去相位；自旋回波用 180° 脈衝把這部分「可逆去相位」重聚，量到真正的 T2。

A 90° pulse flips $M_z$ entirely into the transverse plane. Thereafter two processes proceed simultaneously without interfering with each other: $M_z$ recovers with T1 (spin-lattice relaxation) and $M_{xy}$ decays with T2 (spin-spin relaxation). What gradient echo measures is T2*, because static field inhomogeneity additionally accelerates dephasing; spin echo uses a 180° pulse to refocus this "reversible dephasing" and measures the true T2.

$$M_z(t) = M_0\left(1 - e^{-t/T_1}\right), \qquad M_{xy}(t) = M_0\, e^{-t/T_2}$$

變量定義：$M_0$ 為熱平衡磁化（正比於質子密度與 $B_0$），$t$ 為脈衝後時間。自旋回波訊號近似 $S \propto \rho\,(1-e^{-TR/T_1})\,e^{-TE/T_2}$，$\rho$ 為質子密度。數值例：TR = 500 ms 時脂肪（T1 ≈ 250 ms）回復 $1-e^{-2} = 86\%$，腦脊液（T1 ≈ 4000 ms）只回復 $1-e^{-0.125} = 12\%$，故 T1 加權脂肪亮、腦脊液暗（Q9）；TE = 100 ms 時腦脊液（T2 ≈ 2000 ms）保留 $e^{-0.05} = 95\%$，肌肉（T2 ≈ 50 ms）只剩 $e^{-2} = 14\%$，故 T2 加權水亮。真實案例：急性腦梗塞的擴散加權成像（diffusion-weighted imaging, DWI）在 T2 對比之上再疊加水分子擴散受限的訊號，數分鐘內即可顯影，遠早於 CT。

Variable definitions: $M_0$ is the thermal-equilibrium magnetization (proportional to proton density and $B_0$), and $t$ is the time after the pulse. The spin-echo signal is approximately $S \propto \rho\,(1-e^{-TR/T_1})\,e^{-TE/T_2}$, where $\rho$ is the proton density. A numerical example: at TR = 500 ms, fat (T1 ≈ 250 ms) recovers $1-e^{-2} = 86\%$, while cerebrospinal fluid (T1 ≈ 4000 ms) recovers only $1-e^{-0.125} = 12\%$, so in T1 weighting fat is bright and cerebrospinal fluid is dark (Q9); at TE = 100 ms, cerebrospinal fluid (T2 ≈ 2000 ms) retains $e^{-0.05} = 95\%$, while muscle (T2 ≈ 50 ms) retains only $e^{-2} = 14\%$, so in T2 weighting water is bright. A real case: diffusion-weighted imaging (DWI) for acute cerebral infarction superimposes the signal of restricted water diffusion on T2 contrast and can show the lesion within minutes, far earlier than CT.

```mermaid
stateDiagram-v2
  [*] --> Equilibrium
  Equilibrium --> Excited: 90 degree RF pulse
  Excited --> Dephasing: T2 and T2 star decay
  Dephasing --> Refocused: 180 degree pulse
  Refocused --> Echo: Signal peak at TE
  Echo --> Equilibrium: T1 recovery during TR
  Dephasing --> Equilibrium: No refocusing pulse
```

## Deep Dive 3 k 空間與傅里葉重建 k-Space and Fourier Reconstruction

MRI 採集的不是影像，而是影像的傅里葉變換。k 空間座標 $k = (\gamma/2\pi)\int G\,dt$，單位為 cycles/m；每條讀出線填一行，相位編碼步進填滿二維平面，逆傅里葉變換即得影像。中心低頻決定對比與 SNR，外圍高頻決定邊緣銳度——這解釋了 Q12，也解釋了運動偽影的形態：病人動一下，錯誤寫進整行 k 空間，偽影便沿相位編碼方向以鬼影（ghosting）形式散佈全圖。

What MRI acquires is not the image but the Fourier transform of the image. The k-space coordinate is $k = (\gamma/2\pi)\int G\,dt$, in units of cycles/m; each readout line fills one row, phase-encoding steps fill the two-dimensional plane, and the inverse Fourier transform gives the image. The low frequencies at the centre determine contrast and SNR, and the high frequencies at the periphery determine edge sharpness — this explains Q12, and also explains the form of motion artefacts: if the patient moves once, the error is written into an entire row of k-space, and the artefact spreads across the whole image as ghosting along the phase-encoding direction.

數值例：FOV = 240 mm、矩陣 256 × 256，像素 0.94 mm；若只採中心一半 k 空間（128 行）再補零，名義像素不變但有效解像度降為約 1.9 mm，影像變糊；若只採外圍一半並把中心置零，影像平均值歸零、只剩邊緣，且出現振鈴。真實案例：壓縮感知（compressed sensing）利用影像在小波域的稀疏性，隨機欠採 k 空間至約 25–40% 仍可重建，已用於心臟與肝臟快速成像；但它欠採的是「可由先驗補回」的資訊，與 Q12 把中心整塊刪走完全不同——中心資訊無可替代。

A numerical example: with FOV = 240 mm and a 256 × 256 matrix, the pixel is 0.94 mm; if only the central half of k-space (128 rows) is acquired and the rest is zero-filled, the nominal pixel is unchanged but the effective resolution falls to about 1.9 mm and the image becomes blurry; if only the outer half is acquired and the centre is zeroed, the image mean falls to zero, only edges remain, and ringing appears. A real case: compressed sensing exploits the sparsity of the image in the wavelet domain, so randomly undersampling k-space to about 25–40% still allows reconstruction, and it is already used for rapid cardiac and liver imaging; but what it undersamples is information that "can be filled back in from priors", which is completely different from deleting the whole centre in Q12 — the central information is irreplaceable.

```mermaid
graph LR
  A[k-space centre low frequency] --> B[Image contrast and SNR]
  C[k-space periphery high frequency] --> D[Edges and fine detail]
  B --> E[Inverse Fourier transform]
  D --> E
  E --> F[Reconstructed image]
  G[Zero the centre] --> H[Edge-only ringing image]
  I[Zero the periphery] --> J[Blurry high contrast image]
```

## Deep Dive 4 PET 符合偵測與 SUV 定量 Coincidence Detection and SUV

PET 的物理鏈：¹⁸F 衰變放出正電子，正電子在組織中行進約 0.5–1 mm 後與電子湮滅，產生兩顆 511 keV 光子背對背飛出；探測器環以符合電路記錄事件對，定義 LOR；大量 LOR 經迭代重建（ordered subsets expectation maximization, OSEM）還原活度分佈。衰減是主要物理損失：511 keV 光子在軟組織的線性衰減係數 $\mu \approx 0.095\ \text{cm}^{-1}$，穿過 20 cm 身體的存活率僅 $e^{-1.9} \approx 15\%$，故必須用 CT 做衰減校正（attenuation correction）——這是 PET/CT 一體機的根本理由。

The physical chain of PET is as follows: ¹⁸F decays and emits a positron, the positron travels about 0.5–1 mm in tissue and then annihilates with an electron, producing two 511 keV photons flying out back-to-back; the detector ring records event pairs with coincidence circuitry and defines LORs; and a large number of LORs are turned back into an activity distribution by iterative reconstruction (ordered subsets expectation maximization, OSEM). Attenuation is the main physical loss: the linear attenuation coefficient of 511 keV photons in soft tissue is $\mu \approx 0.095\ \text{cm}^{-1}$, so the survival rate through 20 cm of body is only $e^{-1.9} \approx 15\%$, and CT must therefore be used for attenuation correction — this is the fundamental reason for combined PET/CT scanners.

$$\text{SUV} = \frac{r_{\text{tissue}}}{D_{\text{inj}}/W}, \qquad R_{\text{random}} = 2\tau\, N_1 N_2$$

變量定義：$r_{\text{tissue}}$ 為組織活度濃度（kBq/g），$D_{\text{inj}}$ 為注射活度（kBq），$W$ 為體重（g）；$R_{\text{random}}$ 為隨機符合率，$\tau$ 為符合時間窗半寬，$N_1, N_2$ 為兩探測器單計數率。數值例：Q5 得 SUV = 1.73，Q13 得 2.11；隨機符合率正比於兩單計數率之積，即正比於活度平方，而真符合只正比於活度——劑量加倍，隨機噪聲相對變差。真實案例：飛行時間 PET 量度兩光子到達時間差約 200 ps，對應 LOR 上約 3 cm 的定位不確定度收窄，顯著改善大體型病人 SNR。

Variable definitions: $r_{\text{tissue}}$ is the tissue activity concentration (kBq/g), $D_{\text{inj}}$ is the injected activity (kBq), and $W$ is the body weight (g); $R_{\text{random}}$ is the random-coincidence rate, $\tau$ is the half-width of the coincidence time window, and $N_1, N_2$ are the singles count rates of the two detectors. Numerical examples: Q5 gives SUV = 1.73 and Q13 gives 2.11; the random-coincidence rate is proportional to the product of the two singles rates, that is, to the square of the activity, whereas the true-coincidence rate is only proportional to the activity — double the dose and the random noise becomes relatively worse. A real case: time-of-flight PET measures the arrival-time difference of the two photons to about 200 ps, corresponding to narrowing the localization uncertainty along the LOR to about 3 cm, which significantly improves SNR in large patients.

```mermaid
flowchart LR
  A[FDG injection] --> B[Uptake about 60 min]
  B --> C[Positron emission]
  C --> D[Annihilation 511 keV pair]
  D --> E{Coincidence within window}
  E --> F[True event keep]
  E --> G[Scatter wrong LOR]
  E --> H[Random unrelated pair]
  F --> I[OSEM reconstruction]
  I --> J[SUV measurement]
```

## Deep Dive 5 OCT 低相干干涉與解像度極限 Low-Coherence Interferometry

OCT 本質是邁克爾遜干涉儀（Michelson interferometer）配上寬頻光源。光源相干長度短至數微米，干涉只在兩臂光程差近乎相等時出現，於是「干涉條紋」本身就是一把深度尺。頻域 OCT 記錄光譜干涉圖，一次傅里葉變換同時讀出所有深度，速度比逐點掃描參考臂的時域 OCT 快約百倍，現為主流。

OCT is in essence a Michelson interferometer combined with a broadband light source. The coherence length of the source is as short as a few micrometres, and interference appears only when the optical path difference between the two arms is nearly zero, so the "interference fringes" themselves are a depth ruler. Frequency-domain OCT records the spectral interferogram and reads out all depths simultaneously with a single Fourier transform, about a hundred times faster than time-domain OCT, which scans the reference arm point by point, and it is now the mainstream approach.

$$\delta z \approx \frac{2\ln 2}{\pi}\cdot\frac{\lambda_0^2}{\Delta\lambda} \approx 0.44\,\frac{\lambda_0^2}{\Delta\lambda}$$

變量定義：$\delta z$ 為空氣中軸向解像度，$\lambda_0$ 為中心波長，$\Delta\lambda$ 為光源頻寬（半高全寬）；組織中再除以折射率 $n \approx 1.38$。數值例：$\lambda_0 = 840$ nm、$\Delta\lambda = 50$ nm 得 $\delta z \approx 6.2\ \mu\text{m}$（空氣）、組織中約 4.5 μm；若頻寬增至 100 nm，解像度改善至約 3.1 μm。橫向解像度則由聚焦光斑決定，與軸向完全解耦——這是 OCT 與顯微鏡最不同之處。真實案例：眼科 OCT 在門診數秒內掃出視網膜十層結構，黃斑水腫與青光眼神經纖維層變薄的監測已成為標準流程，完全無創、無輻射。

Variable definitions: $\delta z$ is the axial resolution in air, $\lambda_0$ is the centre wavelength, and $\Delta\lambda$ is the source bandwidth (full width at half maximum); in tissue it is further divided by the refractive index $n \approx 1.38$. A numerical example: $\lambda_0 = 840$ nm and $\Delta\lambda = 50$ nm give $\delta z \approx 6.2\ \mu\text{m}$ (in air), or about 4.5 μm in tissue; if the bandwidth is increased to 100 nm, the resolution improves to about 3.1 μm. The lateral resolution, by contrast, is determined by the focused spot and is completely decoupled from the axial resolution — this is where OCT differs most from a microscope. A real case: ophthalmic OCT scans the ten-layer structure of the retina within seconds in the clinic, and monitoring of macular oedema and thinning of the retinal nerve fibre layer in glaucoma has become standard practice, entirely non-invasive and radiation-free.

```mermaid
classDiagram
  class OCTSystem {
    +Broadband light source
    +Beam splitter
    +Reference arm
    +Sample arm
    +Spectrometer detector
    +Fourier reconstruction
  }
  class MRI {
    +Main magnet B0
    +Gradient coils
    +RF coil
    +k-space acquisition
  }
  class PET {
    +Detector ring
    +Coincidence circuit
    +CT attenuation correction
    +SUV quantification
  }
  OCTSystem --> MRI : complementary
  PET --> MRI : hybrid PET MR
  OCTSystem --> PET : complementary
```

---

## 詳解 1 180° 脈衝為何逆轉不了 T2

靜態場不均勻造成的相位累積是「確定性」的：某自旋在強場區快轉 $\Delta\phi = \gamma\Delta B\,t$，180° 脈衝把相位翻成 $-\Delta\phi$，其後同一 $\Delta B$ 再累積 $+\Delta\phi$，在 TE 時刻恰好抵消——自旋「記得」自己走過的路。真正的 T2 來自鄰近自旋隨機漲落的微觀磁場，每一瞬間的 $\Delta B$ 都不同，相位是一場隨機遊走（random walk），翻轉後的新隨機步與舊步無關，無法抵消。一句話：可逆的是「系統性誤差」，不可逆的是「隨機噪聲」；這與訊號處理中校準與平均的分別完全同構。

The phase accumulation caused by static field inhomogeneity is "deterministic": a spin in a stronger-field region rotates faster by $\Delta\phi = \gamma\Delta B\,t$, the 180° pulse flips the phase to $-\Delta\phi$, and thereafter the same $\Delta B$ accumulates a further $+\Delta\phi$, so the two cancel exactly at TE — the spin "remembers" the path it has travelled. True T2 comes from the randomly fluctuating microscopic magnetic fields of neighbouring spins, where $\Delta B$ is different at every instant and the phase is a random walk; after the flip, the new random steps are unrelated to the old ones and cannot cancel them. In one sentence: what is reversible is "systematic error", and what is irreversible is "random noise"; this is completely isomorphic to the distinction between calibration and averaging in signal processing.

## 詳解 2 TR 延長對 T1 對比的量化影響

脂肪 T1 ≈ 250 ms、腦脊液 T1 ≈ 4000 ms。TR = 500 ms：脂肪回復 $1-e^{-2}=86\%$，腦脊液 $1-e^{-0.125}=12\%$，比值約 7.3 倍，對比強烈。TR = 3000 ms：脂肪 $1-e^{-12}\approx100\%$，腦脊液 $1-e^{-0.75}=53\%$，比值降至約 1.9 倍。TR 愈長，兩者都趨近完全回復，T1 對比消失，影像轉為質子密度加權。臨床含意：T1 加權必須用短 TR「故意不讓慢組織回復」，對比來自未回復的差異；這也是為何注射釓造影劑縮短病灶 T1 後，病灶在短 TR 影像上變亮。

Fat has T1 ≈ 250 ms and cerebrospinal fluid has T1 ≈ 4000 ms. At TR = 500 ms, fat recovers $1-e^{-2}=86\%$ and cerebrospinal fluid $1-e^{-0.125}=12\%$, a ratio of about 7.3, so the contrast is strong. At TR = 3000 ms, fat recovers $1-e^{-12}\approx100\%$ and cerebrospinal fluid $1-e^{-0.75}=53\%$, and the ratio falls to about 1.9. The longer the TR, the closer both come to full recovery, T1 contrast disappears, and the image becomes proton-density weighted. The clinical implication is that T1 weighting must use a short TR to "deliberately not let slow tissues recover", with the contrast coming from the difference in what has not yet recovered; this is also why, after gadolinium contrast agent shortens the T1 of a lesion, the lesion becomes bright on short-TR images.

## 詳解 3 k 空間中心與外圍置零的偽影分別

中心置零是高通濾波：影像直流與低頻成分消失，平均亮度歸零，大面積均勻區變黑，只剩邊緣以正負振盪（振鈴）形式保留，看起來像浮雕。外圍置零是低通濾波：等效於影像與寬 sinc 函數卷積，邊緣變糊、小結構消失，但整體亮度與對比保留。分別的根源：傅里葉域的乘法等於影像域的卷積，高通核是「中心正、周圍負」的邊緣偵測器，低通核是平滑平均。記住這一點，Q12 與一切濾波偽影題都可現場推導。

Zeroing the centre is high-pass filtering: the DC and low-frequency components of the image disappear, the mean brightness falls to zero, large uniform regions turn black, and only the edges are retained in the form of positive–negative oscillation (ringing), looking like a relief. Zeroing the periphery is low-pass filtering: it is equivalent to convolving the image with a wide sinc function, edges become blurry and small structures disappear, but the overall brightness and contrast are preserved. The root of the difference is that multiplication in the Fourier domain equals convolution in the image domain: the high-pass kernel is an edge detector that is "positive in the centre and negative around it", while the low-pass kernel is a smoothing average. Remember this point, and Q12 and every question about filtering artefacts can be derived on the spot.

## 詳解 4 PET 解像度的真正限制

511 keV 光子波長 $\lambda = hc/E \approx 2.4$ pm，比解像度小六個數量級，衍射完全不是瓶頸。真正的三項限制：其一，正電子射程——湮滅點偏離衰變點，¹⁸F 約 0.5 mm、⁶⁸Ga 約 1–2 mm、⁸²Rb 數 mm；其二，非共線性——湮滅時電子對仍有殘餘動量，光子夾角偏離 180° 約 0.25°，在直徑 80 cm 掃描器上貢獻約 1.8 mm；其三，探測器晶體尺寸——臨床約 4 mm，是目前主導項。三者以平方和開根號合成，臨床全身 PET 解像度約 4–5 mm，專用腦 PET 可達約 2–3 mm。

The wavelength of a 511 keV photon is $\lambda = hc/E \approx 2.4$ pm, six orders of magnitude smaller than the resolution, so diffraction is not the bottleneck at all. The three genuine limits are these: first, the positron range — the annihilation point is displaced from the decay point, by about 0.5 mm for ¹⁸F, about 1–2 mm for ⁶⁸Ga, and several mm for ⁸²Rb; second, non-collinearity — the electron pair still has residual momentum at annihilation, so the angle between the photons deviates from 180° by about 0.25°, contributing about 1.8 mm in a scanner 80 cm in diameter; and third, the detector crystal size — about 4 mm clinically, which is currently the dominant term. Combined in quadrature (the square root of the sum of squares), the resolution of clinical whole-body PET is about 4–5 mm, and dedicated brain PET can reach about 2–3 mm.

## 詳解 5 SUV 2.1 與 4.2 能否直接比較

不能直接斷言代謝相差一倍。混雜因素至少包括：注射後攝取時間不同（腫瘤 SUV 隨時間上升，60 與 90 分鐘可差 10–20%）；血糖水平（高血糖與 FDG 競爭，壓低腫瘤攝取）；體組成（SUV 以總體重歸一，脂肪攝取低，肥胖者被高估，應用 SUL）；重建參數與部分容積效應（小病灶 SUV 被低估，點擴散函數建模又會抬高 SUVmax）；以及病灶本身是炎症而非腫瘤。正確做法：同一病人、同一掃描器、同一協議下縱向比較，並報告攝取時間與血糖。

One cannot directly conclude that the metabolism differs by a factor of two. The confounding factors include at least the following: different uptake times after injection (tumour SUV rises with time, and 60 versus 90 minutes can differ by 10–20%); blood glucose level (high blood glucose competes with FDG and suppresses tumour uptake); body composition (SUV is normalized by total body weight, fat uptake is low, and obese patients are overestimated, so SUL should be used); reconstruction parameters and the partial-volume effect (the SUV of a small lesion is underestimated, while point-spread-function modelling raises SUVmax); and the possibility that the lesion itself is inflammation rather than a tumour. The correct approach is longitudinal comparison in the same patient, on the same scanner and under the same protocol, with the uptake time and blood glucose reported.

## 詳解 6 隨機符合的平方律與劑量取捨

隨機符合率 $R = 2\tau N_1 N_2$，單計數率 $N$ 正比於活度 $A$，故 $R \propto A^2$；真符合率只正比於 $A$。劑量加倍：真事件加倍（SNR 理想上改善 $\sqrt{2}$ 倍），但隨機事件變四倍，散射與死時間亦上升，淨噪聲等效計數率（noise-equivalent count rate, NECR）存在峰值，超過峰值再加劑量反而變差。這解釋了為何 PET 劑量有最佳工作點，也解釋了縮短符合時間窗（更快閃爍晶體如 LSO/LYSO、飛行時間技術）為何如此值錢：$\tau$ 減半，隨機符合直接減半。

The random-coincidence rate is $R = 2\tau N_1 N_2$, and the singles rate $N$ is proportional to the activity $A$, so $R \propto A^2$; the true-coincidence rate is only proportional to $A$. If the dose is doubled, true events double (SNR ideally improves by a factor of $\sqrt{2}$), but random events quadruple, and scatter and dead time also rise, so the net noise-equivalent count rate (NECR) has a peak, beyond which adding more dose makes things worse instead. This explains why PET dose has an optimal operating point, and why shortening the coincidence time window (faster scintillation crystals such as LSO/LYSO, and time-of-flight technology) is so valuable: halving $\tau$ directly halves the random coincidences.

## 詳解 7 OCT 軸向與橫向解像度為何解耦

OCT 的軸向資訊來自干涉：深度由光程差編碼，解像度由相干長度（即頻寬）決定，與聚焦無關。橫向資訊來自光束掃描位置，解像度由聚焦光斑大小決定，與頻寬無關。兩條資訊通道物理上獨立，故可同時做到軸向 5 μm、橫向 15 μm，或用寬頻光源把軸向壓到 3 μm 而不動光學聚焦。顯微鏡則不同：軸向（景深）與橫向解像度都由數值孔徑決定，互相牽制。解耦的代價是 OCT 必須逐點掃描橫向位置，成像速度受掃描鏡與探測器讀出限制。

The axial information in OCT comes from interference: depth is encoded by optical path difference, and the resolution is determined by the coherence length (that is, the bandwidth), independently of focusing. The lateral information comes from the scanning position of the beam, and the resolution is determined by the size of the focused spot, independently of bandwidth. The two information channels are physically independent, so one can achieve an axial resolution of 5 μm together with a lateral resolution of 15 μm, or use a broadband source to compress the axial resolution to 3 μm without touching the optical focusing. A microscope is different: its axial resolution (depth of field) and lateral resolution are both determined by the numerical aperture and constrain each other. The cost of this decoupling is that OCT must scan the lateral position point by point, so its imaging speed is limited by the scanning mirror and detector readout.

## 詳解 8 化學位移偽影的場強依賴

脂肪與水質子的共振頻率相差約 3.5 ppm。1.5 T 時 $f_0 = 63.87$ MHz，頻差約 $3.5\times10^{-6}\times63.87\times10^6 \approx 224$ Hz；3 T 時約 448 Hz。頻率編碼把頻差誤讀為位置差：若每像素頻寬 200 Hz/pixel，1.5 T 時脂肪影像偏移約 1.1 像素，3 T 時約 2.2 像素，在腎臟、眼眶等脂肪—水界面形成黑白邊。對策：提高讀出頻寬（代價是 SNR 下降）、脂肪抑制（fat saturation）或 Dixon 水脂分離。場強翻倍不只帶來 SNR，也把所有以 ppm 計的效應（化學位移、磁敏感）以 Hz 計翻倍。

The resonance frequencies of fat and water protons differ by about 3.5 ppm. At 1.5 T, $f_0 = 63.87$ MHz and the frequency difference is about $3.5\times10^{-6}\times63.87\times10^6 \approx 224$ Hz; at 3 T it is about 448 Hz. Frequency encoding misreads this frequency difference as a position difference: with a bandwidth of 200 Hz/pixel, the fat image is shifted by about 1.1 pixels at 1.5 T and about 2.2 pixels at 3 T, forming black-and-white borders at fat–water interfaces such as those in the kidney and orbit. Countermeasures include increasing the readout bandwidth (at the cost of lower SNR), fat saturation, and Dixon water–fat separation. Doubling the field strength does not only bring SNR; it also doubles, in Hz, every effect measured in ppm (chemical shift and magnetic susceptibility).

## 詳解 9 FDG 攝取時間的取捨

FDG 注射後先隨血液分佈，再被細胞攝取並磷酸化「困住」（metabolic trapping）。太早掃描（< 45 分鐘）：血池與正常組織背景仍高，腫瘤對比未建立，SUV 低估且不穩定。約 60 分鐘是腫瘤攝取與背景清除的實用平衡點，成為標準協議。太晚（> 90–120 分鐘）：腫瘤 SUV 繼續緩升、對比或更好，但 ¹⁸F 半衰期 110 分鐘令計數率衰減、噪聲上升，病人亦更難保持不動；延遲顯像偶用於區分炎症與腫瘤（腫瘤 SUV 隨時間升、炎症趨平或降），但必須與基線同協議比較才有意義。

After injection, FDG first distributes with the blood, and is then taken up by cells and phosphorylated and "trapped" (metabolic trapping). Scanning too early (< 45 minutes) means that the blood-pool and normal-tissue background are still high, tumour contrast has not yet been established, and SUV is underestimated and unstable. About 60 minutes is the practical balance point between tumour uptake and background clearance and has become the standard protocol. Scanning too late (> 90–120 minutes) means that tumour SUV continues to rise slowly and contrast may be better, but the 110-minute half-life of ¹⁸F reduces the count rate and raises the noise, and the patient also finds it harder to keep still; delayed imaging is occasionally used to distinguish inflammation from tumour (tumour SUV rises with time, while inflammation plateaus or falls), but it is meaningful only when compared with the baseline under the same protocol.

## 詳解 10 解像度、深度、速度的普遍取捨

目標「深 5 cm、100 μm、即時」：MRI 深度無限、速度可即時，但 100 μm 體素的訊號體積比臨床 1 mm 體素小約 1000 倍，SNR 崩潰——失敗在靈敏度。PET 深度無限，但解像度下限約 4 mm 且需數分鐘採集——失敗在解像度與速度。OCT 解像度達標、即時，但光在組織散射令穿透僅 1–3 mm——失敗在深度。這反映普遍規律：穿透深度、解像度、靈敏度／速度三者受物理定律（衰減、衍射、噪聲統計）共同約束，模態選擇本質是在這張取捨面上選點，而非尋找全能儀器；多模態融合（PET/CT、PET/MR）正是承認這一點後的工程答案。

For the target "5 cm deep, 100 μm resolution, real time": MRI has unlimited depth and can be real-time in speed, but the signal volume of a 100 μm voxel is about 1000 times smaller than that of a clinical 1 mm voxel, so SNR collapses — it fails on sensitivity. PET has unlimited depth, but its resolution floor is about 4 mm and it needs several minutes of acquisition — it fails on resolution and speed. OCT meets the resolution requirement and is real-time, but scattering of light in tissue limits its penetration to only 1–3 mm — it fails on depth. This reflects a general rule: penetration depth, resolution, and sensitivity/speed are jointly constrained by physical laws (attenuation, diffraction and noise statistics), and choosing a modality is in essence choosing a point on this trade-off surface rather than searching for an all-powerful instrument; multimodal fusion (PET/CT, PET/MR) is precisely the engineering answer that follows from acknowledging this point.

---

## Constants and Equations 常數與公式（測驗提供）

| Constant 常數 | Value 數值 |
|----------|-------|
| γ/2π (¹H) | 42.58 MHz/T |
| Speed of light c 光速 | 3×10⁸ m/s |
| Speed of sound in tissue 組織聲速 | 1540 m/s |
| ¹⁸F half-life 半衰期 | 110 min |
| 511 keV γ attenuation (soft tissue) 軟組織衰減 | μ ≈ 0.095 cm⁻¹ |
| OCT 軸向解像度 | δz ≈ 0.44·λ₀²/Δλ (n=1) |
| Larmor 拉莫方程 | ω₀ = γB₀，f₀ = (γ/2π)·B₀ |
| SUV | SUV = r_tissue / (D_inj/W) |
| 脂肪—水化學位移 | 約 3.5 ppm（1.5 T 約 224 Hz） |

## Bloom's Taxonomy Distribution 認知層次分佈

| Level 層次 | Questions 題目 | Points 分數 |
|-------|----------|--------|
| Knowledge (recall) 記憶 | Q1, Q8, Q9 | 9 pts |
| Comprehension 理解 | Q2, Q3, Q7, Q10 | 12 pts |
| Application 應用 | Q4, Q5, Q6, Q11–15 | 29 pts |

## Common Student Errors 常見錯誤

1. **Q2**：混淆 T1（縱向回復，能量交給晶格）與 T2（橫向去相位）。口訣：T1 是「充電」，T2 是「散隊」。
   **Q2**: Confusing T1 (longitudinal recovery, energy given to the lattice) with T2 (transverse dephasing). Mnemonic: T1 is "charging", T2 is "the team dispersing".
2. **Q4**：以為 PET 解像度受 511 keV 波長（約 2.4 pm）限制；真正限制是正電子射程、非共線性與探測器尺寸。
   **Q4**: Thinking that PET resolution is limited by the wavelength of 511 keV photons (about 2.4 pm); the genuine limits are the positron range, non-collinearity and detector size.
3. **Q5/Q13**：SUV 單位混亂，370 MBq 必須換算為 370,000 kBq 才與 kBq/g 相除。
   **Q5/Q13**: Confusing the units in SUV: 370 MBq must be converted to 370,000 kBq before it can be divided by kBq/g.
4. **Q11**：把角頻率變化 $\Delta\omega \approx 2000$ rad/s 誤作頻率變化；正確 $\Delta f \approx 319$ Hz，相差 $2\pi$ 倍。
   **Q11**: Mistaking the angular-frequency variation $\Delta\omega \approx 2000$ rad/s for the frequency variation; the correct $\Delta f \approx 319$ Hz differs by a factor of $2\pi$.
5. **Q15**：以為 OCT 像超聲波量飛行時間；1 mm 往返僅約 6.7 ps（皮秒），電子無法量度，必須用干涉法。
   **Q15**: Thinking that OCT measures time of flight like ultrasound; the 1 mm round trip takes only about 6.7 ps (picoseconds), which electronics cannot measure, so interferometry must be used.
6. **Q6**：忘記梯度回波量 T2*、自旋回波量 T2；TE >> T2 時兩者訊號都趨零，但原因與可逆性不同。
   **Q6**: Forgetting that gradient echo measures T2* and spin echo measures T2; when TE >> T2 both signals tend to zero, but for different reasons and with different reversibility.
7. **Q12**：以為 k 空間某點對應影像某像素；實際上每一點貢獻全圖，中心管對比、外圍管細節。
   **Q12**: Thinking that a point in k-space corresponds to a pixel in the image; in fact every point contributes to the whole image, the centre governs contrast and the periphery governs detail.

## 自測清單 Self-Check

- [ ] 能默寫拉莫方程並在 1.5 T、3 T、7 T 之間換算頻率與 ppm 頻差
  Be able to write down the Larmor equation from memory and convert frequency and ppm frequency differences among 1.5 T, 3 T and 7 T.
- [ ] 能用指數函數量化 TR、TE 如何生成 T1／T2 對比（脂肪、肌肉、腦脊液）
  Be able to quantify, using exponential functions, how TR and TE generate T1/T2 contrast (fat, muscle and cerebrospinal fluid).
- [ ] 能解釋 180° 脈衝重聚甚麼、不能重聚甚麼，並聯繫 T2 與 T2*
  Be able to explain what the 180° pulse refocuses and what it cannot refocus, and to relate this to T2 and T2*.
- [ ] 能畫出 k 空間中心／外圍置零的影像後果並用卷積解釋
  Be able to sketch the image consequences of zeroing the centre/periphery of k-space and explain them using convolution.
- [ ] 能計算 SUV 並列出至少三個令 SUV 不可跨中心比較的因素
  Be able to calculate SUV and list at least three factors that make SUV incomparable across centres.
- [ ] 能區分真、散射、隨機符合，並寫出隨機符合的平方律
  Be able to distinguish true, scatter and random coincidences, and write down the square law for random coincidences.
- [ ] 能用相干長度公式估算 OCT 軸向解像度，並解釋飛行時間法為何不可行
  Be able to estimate the axial resolution of OCT using the coherence-length formula, and explain why the time-of-flight method is not feasible.
- [ ] 能在「深度—解像度—速度／靈敏度」取捨面上為臨床問題選模態並辯護
  Be able to choose a modality for a clinical problem on the "depth–resolution–speed/sensitivity" trade-off surface and defend the choice.
