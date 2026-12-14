# Week 18 Notes — Medical Imaging II (MRI, Nuclear & Optical Imaging)

> **Course**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging
> **Week**: 18 of 24 | **Phase**: 3 (Core BME Applications)
> **Prerequisites**: 量子物理基礎、信號處理、核物理基礎 quantum physics, signal processing, nuclear physics

Prerequisites: foundations of quantum physics, signal processing, and nuclear physics.

> **CE advantage**: 傅里葉變換知識直接轉移到 MRI k-space 編碼與重建；Fourier knowledge transfers directly to k-space.

CE advantage: knowledge of the Fourier transform transfers directly to MRI k-space encoding and reconstruction; Fourier knowledge transfers directly to k-space.

本週回答一個核心工程問題：同一人體組織，為何 MRI 看見水與脂肪的弛豫差異、PET 看見葡萄糖代謝、OCT 看見視網膜分層？答案不在「哪台機器更先進」，而在每種模態選擇了哪一種物理對比機制 contrast mechanism、付出甚麼靈敏度與分辨率代價、又引入甚麼偽影 artefact。學完應能由基本常數算出拉莫爾頻率、弛豫恢復、SUV、衰減損失與 OCT 軸向分辨率，並能為臨床問題選擇模態而非背誦清單。

This week answers one core engineering question: for the same human tissue, why does MRI see relaxation differences between water and fat, PET see glucose metabolism, and OCT see retinal layers? The answer is not which machine is more advanced, but which physical contrast mechanism each modality has chosen, what price it pays in sensitivity and resolution, and what artefacts it introduces. After studying this, you should be able to calculate from basic constants the Larmor frequency, relaxation recovery, SUV, attenuation loss, and OCT axial resolution, and to choose a modality for a clinical problem rather than reciting a list.

## 中英對照術語表 Terminology

Bilingual Chinese-English terminology table.

| 中文 | English | 本週意義 |
|---|---|---|
| 拉莫爾進動 | Larmor precession | 質子磁矩繞主磁場進動，頻率決定射頻 |
| 縱向弛豫 | longitudinal relaxation T1 | 磁化沿主磁場恢復，能量交給晶格 |
| 橫向弛豫 | transverse relaxation T2 | 橫向磁化相位分散，信號衰減 |
| 自由感應衰減 | free induction decay FID | 射頻脈衝後線圈接收的衰減信號 |
| k 空間 | k-space | MRI 原始數據所在的空間頻率域 |
| 相位編碼 | phase encoding | 用梯度脈衝令相位隨位置變化 |
| 頻率編碼 | frequency encoding | 讀出時頻率隨位置變化 |
| 正電子湮滅 | positron annihilation | 正電子與電子湮滅產生兩光子 |
| 符合探測 | coincidence detection | 同時探測兩光子定義響應線 |
| 響應線 | line of response LOR | 兩探測器連線，事件位於其上 |
| 標準攝取值 | standardized uptake value SUV | 組織活度濃度除以劑量體重比 |
| 衰減校正 | attenuation correction | 補償光子穿過身體的損失 |
| 光學相干斷層掃描 | optical coherence tomography OCT | 低相干干涉量測深度反射 |
| 斯托克斯位移 | Stokes shift | 發射波長長於激發波長 |
| 近紅外窗口 | near-infrared window | 組織吸收較低的光學波段 |
| 擴散加權成像 | diffusion-weighted imaging DWI | 對水分子擴散受限敏感 |

## 5 個核心心智模型

The five core mental models.

### 模型 1：進動與弛豫決定 MRI 對比 — Bloch 1946

Mental model 1: precession and relaxation determine MRI contrast — Bloch 1946.

Bloch 1946 建立核磁共振的宏觀磁化描述；Lauterbur 1973 加入梯度令位置可編碼。質子在主磁場 $B_0$ 中以拉莫爾頻率進動，射頻脈衝把淨磁化翻到橫向平面，線圈才收到信號。之後縱向分量以 T1 恢復、橫向分量以 T2 衰減，兩者是不同物理過程：T1 是能量交換，T2 是相位一致性喪失。1.5 T 時脂肪 T1 約 250 ms、腦白質約 600 ms、灰質約 1000 ms、腦脊液約 3000 ms；T2 則白質約 70 ms、灰質約 100 ms、腦脊液約 1500 ms。應用上短 TR 短 TE 的 T1 加權看解剖與釓增強，長 TR 長 TE 的 T2 加權看水腫與病變。記住數字關係比記「誰亮誰暗」可靠，因為亮度由 TR、TE、翻轉角共同決定。

Bloch 1946 established the macroscopic magnetisation description of nuclear magnetic resonance; Lauterbur 1973 added gradients so that position could be encoded. Protons precess at the Larmor frequency in the main magnetic field $B_0$, and a radiofrequency pulse tips the net magnetisation into the transverse plane, so that the coil receives a signal. Afterwards the longitudinal component recovers with T1 and the transverse component decays with T2, and the two are different physical processes: T1 is energy exchange, while T2 is loss of phase coherence. At 1.5 T, fat T1 is about 250 ms, cerebral white matter about 600 ms, grey matter about 1000 ms, and cerebrospinal fluid about 3000 ms; for T2, white matter is about 70 ms, grey matter about 100 ms, and cerebrospinal fluid about 1500 ms. In application, T1 weighting with short TR and short TE shows anatomy and gadolinium enhancement, while T2 weighting with long TR and long TE shows oedema and lesions. Remembering the numerical relationships is more reliable than remembering who is bright and who is dark, because brightness is determined jointly by TR, TE, and flip angle.

$$f_0=\frac{\gamma}{2\pi}B_0$$

其中 $f_0$ 為拉莫爾頻率 Hz，$\gamma/2\pi=42.58$ MHz/T 為氫核旋磁比，$B_0$ 為主磁場 T。例：3.0 T 時 $f_0=42.58\times3.0=127.74$ MHz；1.5 T 為 63.87 MHz；7 T 為 298.06 MHz。射頻必須對準此頻率，偏離即激發效率下降。

Here $f_0$ is the Larmor frequency in Hz, $\gamma/2\pi=42.58$ MHz/T is the gyromagnetic ratio of the hydrogen nucleus, and $B_0$ is the main magnetic field in T. Example: at 3.0 T, $f_0=42.58\times3.0=127.74$ MHz; at 1.5 T it is 63.87 MHz; at 7 T it is 298.06 MHz. The radiofrequency must be aligned to this frequency, and deviation reduces excitation efficiency.

### 模型 2：k-space 是圖像的傅里葉域 — Ljunggren 1983

Mental model 2: k-space is the Fourier domain of the image — Ljunggren 1983.

Ljunggren 1983 與 Twieg 1983 把 MRI 採集形式化為 k-space 軌跡。梯度不是「拍照」，而是控制採集點在空間頻率域移動的速度與方向。中心低頻決定整體對比與信噪比，外圍高頻決定邊緣與細節。相位編碼逐行填，頻率編碼沿行讀出；採樣間距決定視野，最大 k 值決定分辨率。這解釋為何運動偽影沿相位編碼方向傳播、為何截斷外圍令圖像模糊、為何並行成像可跳行採集再用線圈靈敏度補回。EPI 用快速梯度切換一次激發填滿多行，換取速度但放大磁敏感偽影。

Ljunggren 1983 and Twieg 1983 formalised MRI acquisition as a k-space trajectory. Gradients are not taking a photograph; they control the speed and direction with which the sampling point moves in the spatial-frequency domain. The low frequencies at the centre determine overall contrast and signal-to-noise ratio, while the high frequencies at the periphery determine edges and detail. Phase encoding fills line by line, and frequency encoding reads out along a line; sampling spacing determines the field of view, and the maximum k value determines resolution. This explains why motion artefacts propagate along the phase-encoding direction, why truncating the periphery blurs the image, and why parallel imaging can skip lines during acquisition and then use coil sensitivities to fill them back in. EPI uses rapid gradient switching to fill many lines after one excitation, gaining speed but amplifying magnetic susceptibility artefacts.

$$k_x(t)=\frac{\gamma}{2\pi}\int_0^t G_x(\tau)\,d\tau$$

$k_x$ 單位 cycles/m，$G_x$ 為 x 梯度 T/m，$\tau$ 為時間。例：$G_x=10$ mT/m 持續 1 ms，$k_x=42.58\times10^6\times0.010\times0.001=425.8$ cycles/m。若最大 $k$ 為 500 cycles/m，分辨率約 $1/(2\times500)=1$ mm。

$k_x$ has units of cycles/m, $G_x$ is the x gradient in T/m, and $\tau$ is time. Example: if $G_x=10$ mT/m lasts 1 ms, $k_x=42.58\times10^6\times0.010\times0.001=425.8$ cycles/m. If the maximum $k$ is 500 cycles/m, the resolution is about $1/(2\times500)=1$ mm.

### 模型 3：湮滅幾何代替準直器 — Phelps 1975

Mental model 3: annihilation geometry replaces the collimator — Phelps 1975.

Phelps 1975 推動 PET 系統化。正電子發射核素如氟-18 衰變放出正電子，行進約 0.5 mm 量級後與電子湮滅，產生兩個 511 keV 光子近乎背對背。探測器環以符合時間窗判斷兩光子同源，連線即響應線，毋須鉛準直器吸收絕大部分光子，故靈敏度遠高於 SPECT。代價是隨機符合、散射符合、衰減與正電子射程。PET 分辨率臨床約 4–5 mm，靈敏度可達皮摩爾至納摩爾示蹤劑濃度量級，適合分子過程而非精細解剖。FDG-PET 看葡萄糖代謝，用於腫瘤分期、淋巴瘤療效與腦代謝。

Phelps 1975 promoted the systematisation of PET. A positron-emitting nuclide such as fluorine-18 decays and emits a positron, which travels on the order of about 0.5 mm and then annihilates with an electron, producing two 511 keV photons almost back to back. The detector ring uses a coincidence time window to judge that the two photons come from the same source, and the line joining them is the line of response, without needing a lead collimator to absorb the vast majority of photons, so sensitivity is far higher than SPECT. The price is random coincidences, scatter coincidences, attenuation, and positron range. Clinical PET resolution is about 4–5 mm, and sensitivity can reach tracer concentrations on the order of picomolar to nanomolar, suiting it to molecular processes rather than fine anatomy. FDG-PET looks at glucose metabolism and is used for tumour staging, lymphoma treatment response, and brain metabolism.

### 模型 4：定量必須校正輸入與衰減 — Patlak 1983

Mental model 4: quantification must correct input and attenuation — Patlak 1983.

Patlak 1983 的圖形分析把不可逆攝取的組織活度與血漿輸入函數聯繫起來。SUV 是其臨床簡化版：把組織濃度除以注射劑量與體重比，理想均勻分布時為 1。但 SUV 受攝取時間、血糖、體組成、重建參數與部分容積效應影響，2.5 不是生物學定律。嚴謹定量要做衰減、散射、隨機、死時間與校準校正，必要時用動態採集與 Patlak 斜率 $K_i$ 表示淨流入率。應用包括治療前後同一協議比較；協議不同，數字不可直接比。

The graphical analysis of Patlak 1983 relates tissue activity under irreversible uptake to the plasma input function. SUV is its clinical simplified version: tissue concentration divided by the ratio of injected dose to body weight, equal to 1 under ideal uniform distribution. But SUV is affected by uptake time, blood glucose, body composition, reconstruction parameters, and the partial-volume effect, and 2.5 is not a law of biology. Rigorous quantification requires attenuation, scatter, randoms, dead-time, and calibration corrections, and when necessary dynamic acquisition with the Patlak slope $K_i$ representing the net influx rate. Applications include comparing before and after treatment under the same protocol; if the protocols differ, the numbers cannot be compared directly.

$$SUV=\frac{C_{tissue}}{D_{inj}/W}$$

$C_{tissue}$ 為組織活度濃度 kBq/g，$D_{inj}$ 為注射劑量 kBq，$W$ 為體重 g。例：濃度 5 kBq/g、劑量 370 MBq、體重 70 kg，分母 $370000/70000=5.29$ kBq/g，$SUV=5/5.29=0.95$，接近均勻分布而非「945」，單位檢查可避免千倍錯誤。

$C_{tissue}$ is the tissue activity concentration in kBq/g, $D_{inj}$ is the injected dose in kBq, and $W$ is body weight in g. Example: with a concentration of 5 kBq/g, a dose of 370 MBq, and a body weight of 70 kg, the denominator is $370000/70000=5.29$ kBq/g and $SUV=5/5.29=0.95$, close to uniform distribution rather than 945; a unit check can avoid a thousand-fold error.

### 模型 5：相干長度把光變成深度尺 — Huang 1991

Mental model 5: coherence length turns light into a depth ruler — Huang 1991.

Huang 1991 提出 OCT。低相干光源的相干長度短，只有樣品反射光與參考臂光程差在相干範圍內才干涉，因此可分辨微米深度，原理像超聲 A 模式但用光。軸向分辨率由光源帶寬決定、橫向由聚焦光學決定，兩者解耦是 OCT 的關鍵優勢。近紅外 800–1300 nm 穿透約 1–3 mm，適合視網膜與血管內成像；熒光成像則靠激發與發射波長差分離信號，穿透可達厘米但散射令分辨率差。Weissleder 1999 的分子影像框架把探針、靶點與模態連成設計問題。

Huang 1991 proposed OCT. A low-coherence light source has a short coherence length, and sample reflected light interferes with the reference arm only when their optical path difference lies within the coherence range, so micrometre depths can be resolved; the principle is like ultrasound A-mode but using light. Axial resolution is determined by the source bandwidth and lateral resolution by the focusing optics, and the decoupling of the two is OCT's key advantage. Near-infrared light at 800–1300 nm penetrates about 1–3 mm, suiting retinal and intravascular imaging; fluorescence imaging instead relies on the difference between excitation and emission wavelengths to separate the signal, and can penetrate to centimetre depths but scattering makes resolution poor. The molecular imaging framework of Weissleder 1999 connects probe, target, and modality into a design problem.

$$\delta_z=\frac{2\ln2}{\pi}\frac{\lambda_0^2}{\Delta\lambda}\approx0.44\frac{\lambda_0^2}{\Delta\lambda}$$

$\delta_z$ 為軸向分辨率，$\lambda_0$ 為中心波長，$\Delta\lambda$ 為帶寬。例：$\lambda_0=1300$ nm、$\Delta\lambda=100$ nm，$\delta_z=0.44\times1300^2/100=7436$ nm，約 7.4 μm。帶寬加倍，分辨率約改善一倍。

$\delta_z$ is the axial resolution, $\lambda_0$ is the centre wavelength, and $\Delta\lambda$ is the bandwidth. Example: with $\lambda_0=1300$ nm and $\Delta\lambda=100$ nm, $\delta_z=0.44\times1300^2/100=7436$ nm, about 7.4 μm. Doubling the bandwidth improves resolution by about a factor of two.

```mermaid
mindmap
  root((Imaging II))
    MRI
      Larmor frequency
      T1 and T2
      k-space
    Nuclear
      PET coincidence
      SPECT collimator
      SUV quantification
    Optical
      OCT coherence
      Fluorescence shift
      NIR windows
```

## 3 個根本分歧

The three fundamental disagreements.

### 分歧 1：高場強是否必然更好

Fundamental disagreement 1: whether higher field strength is necessarily better.

支持高場一方指出信噪比大致隨 $B_0$ 上升，7 T 可做亞毫米皮層與波譜，化學位移分離更佳。反對一方指出 T1 變長、射頻波長在組織中縮短造成 $B_1$ 不均勻、磁敏感偽影與比吸收率 SAR 上升，植入物限制亦更嚴。含義：選場強是任務優化，不是越大越好；常規臨床 1.5 T 穩健，神經精細研究才值得 7 T 的成本與偽影管理。

Those supporting high field point out that signal-to-noise ratio rises roughly with $B_0$, that 7 T can perform submillimetre cortical imaging and spectroscopy, and that chemical-shift separation is better. Those opposing it point out that T1 becomes longer, the radiofrequency wavelength shortens in tissue causing $B_1$ inhomogeneity, magnetic susceptibility artefacts and specific absorption rate SAR rise, and implant restrictions are stricter. Implication: choosing field strength is task optimisation, not bigger is better; routine clinical work is robust at 1.5 T, and only fine neuroscience research is worth the cost and artefact management of 7 T.

### 分歧 2：PET 定量應否只看 SUV 閾值

Fundamental disagreement 2: whether PET quantification should look only at the SUV threshold.

臨床簡化派認為 SUVmax 易溝通，2.5 閾值方便分流。定量派指出 SUV 受血糖、攝取時間、體重組成與重建影響，炎症亦可高攝取，小病灶受部分容積低估。含義：報告應給協議條件與變化率，療效評估用同一掃描儀與時間窗，必要時以動態動力學或活檢裁決，不能把閾值當病理診斷。

The clinical simplification school holds that SUVmax is easy to communicate and that the 2.5 threshold conveniently triages cases. The quantification school points out that SUV is affected by blood glucose, uptake time, body composition, and reconstruction, that inflammation can also show high uptake, and that small lesions are underestimated by partial volume. Implication: reports should give protocol conditions and the rate of change, treatment-response assessment should use the same scanner and time window, and when necessary dynamic kinetics or biopsy should adjudicate; the threshold cannot be treated as a pathological diagnosis.

### 分歧 3：內源對比還是外源探針

Fundamental disagreement 3: endogenous contrast or exogenous probes.

內源派主張 BOLD、擴散、磁敏感加權無需注射、可重複、反映生理。外源派指出釓、放射示蹤劑與熒光探針提供靶向特異性與高靈敏度，內源信號常是間接代理。含義：問「過程是否已有可量測的內源簽名」；腦激活可用 BOLD，受體佔有率則需放射配體，腫瘤邊界術中可用熒光探針但要驗證特異性與清除動力學。

The endogenous school argues that BOLD, diffusion, and susceptibility weighting require no injection, can be repeated, and reflect physiology. The exogenous school points out that gadolinium, radiotracers, and fluorescent probes provide targeted specificity and high sensitivity, while endogenous signals are often indirect proxies. Implication: ask whether the process already has a measurable endogenous signature; brain activation can use BOLD, receptor occupancy requires a radioligand, and tumour margins intraoperatively can use a fluorescent probe but its specificity and clearance kinetics must be verified.

```mermaid
flowchart TD
  A[Clinical question] --> B{Need molecular target}
  B -->|Yes| C[PET or fluorescence probe]
  B -->|No| D{Need fine anatomy}
  D -->|Yes| E[MRI or OCT by depth]
  D -->|No| F[Endogenous MRI contrast]
  C --> G[Check dose and kinetics]
  E --> H[Check field and artefacts]
```

## 10 個深度問題

The ten deep questions.

1. 3.0 T 氫核拉莫爾頻率多少？若體素內場偏差 10 ppm，頻率偏移多少，對化學位移與失相位有何含義？

   What is the hydrogen Larmor frequency at 3.0 T? If the field deviation within a voxel is 10 ppm, how large is the frequency offset, and what are the implications for chemical shift and dephasing?

2. T1 恢復在 1、2、3 個 T1 後各達幾成？95% 恢復需多久，為何長 TR 掃描慢？

   To what fraction does T1 recovery reach after 1, 2, and 3 times T1? How long does 95% recovery take, and why are long-TR scans slow?

3. 為何脂肪 T1 遠短於腦脊液？分子運動頻譜如何解釋，TR 選擇如何利用？

   Why is fat T1 far shorter than that of cerebrospinal fluid? How does the molecular-motion spectrum explain this, and how does TR selection exploit it?

4. 為何 PET 符合事件比單光子有用？20 cm 身體衰減掉多少真符合？

   Why are PET coincidence events more useful than single photons? How many true coincidences does a 20 cm body attenuate away?

5. 腫瘤濃度 5 kBq/g、劑量 370 MBq、體重 70 kg，SUV 多少？哪些因素令它偏離真代謝率？

   With a tumour concentration of 5 kBq/g, a dose of 370 MBq, and a body weight of 70 kg, what is the SUV? Which factors make it deviate from the true metabolic rate?

6. 截去 k-space 中心與截去外圍，圖像各失去甚麼？為何並行成像不能無限加速？

   If the centre of k-space is truncated and if the periphery is truncated, what does the image lose in each case? Why can parallel imaging not accelerate without limit?

7. 比較 PET、SPECT、MRI、OCT 的分辨率、靈敏度、深度，分子影像選誰？

   Compare the resolution, sensitivity, and depth of PET, SPECT, MRI, and OCT; which should be chosen for molecular imaging?

8. 自旋回波如何重聚靜態失相位？回波幅度如何隨 TE 與 T2 變化？

   How does spin echo refocus static dephasing? How does echo amplitude vary with TE and T2?

9. 斯托克斯位移是甚麼？為何大位移有助深部熒光成像，又有甚麼代價？

   What is the Stokes shift? Why does a large shift help deep fluorescence imaging, and what is the price?

10. 時域與頻域 OCT 差別何在？為何頻域更快且靈敏度更高？

   What is the difference between time-domain and frequency-domain OCT? Why is the frequency domain faster and more sensitive?

## Deep Dive 1 — Bloch 方程與弛豫 Bloch Equations and Relaxation

Deep Dive 1 — the Bloch equations and relaxation.

中文解釋：Bloch 方程把進動與弛豫寫在同一微分方程。無射頻時縱向恢復、橫向衰減；有射頻時磁化繞有效場旋轉。翻轉角由射頻幅度與持續時間乘積決定，90 度脈衝把磁化全翻到橫向，180 度脈衝反轉方向用於重聚或反轉恢復。English: relaxation is not signal disappearing into nothing; T1 returns energy to the lattice, T2 loses phase coherence while individual spins remain.

Chinese explanation: the Bloch equations write precession and relaxation in the same differential equation. Without radiofrequency, the longitudinal component recovers and the transverse component decays; with radiofrequency, magnetisation rotates about the effective field. Flip angle is determined by the product of radiofrequency amplitude and duration; a 90-degree pulse tips magnetisation entirely into the transverse plane, and a 180-degree pulse reverses direction for refocusing or inversion recovery. English: relaxation is not signal disappearing into nothing; T1 returns energy to the lattice, T2 loses phase coherence while individual spins remain.

$$M_z(t)=M_0\left(1-e^{-t/T_1}\right),\qquad M_{xy}(t)=M_0e^{-t/T_2^*}$$

$M_0$ 為平衡磁化，$t$ 為脈衝後時間。例：白質 T1 600 ms，TR 600 ms 後恢復 $1-e^{-1}=63\%$；腦脊液 T1 3000 ms 只恢復 $1-e^{-0.2}=18\%$，故短 TR 下腦脊液暗。真實案例：FLAIR 用反轉脈衝與長反轉時間 TI 約 2000 ms 把腦脊液信號壓至零點，多發性硬化白質病灶才不被亮腦脊液掩蓋。設計序列本質是選 TR、TE、TI 令目標組織對比最大、干擾組織歸零。

$M_0$ is the equilibrium magnetisation and $t$ is the time after the pulse. Example: white matter T1 is 600 ms, and after TR 600 ms it recovers $1-e^{-1}=63\%$; cerebrospinal fluid T1 is 3000 ms and recovers only $1-e^{-0.2}=18\%$, so cerebrospinal fluid is dark at short TR. Real case: FLAIR uses an inversion pulse with a long inversion time TI of about 2000 ms to suppress the cerebrospinal fluid signal to its null point, so that white-matter lesions in multiple sclerosis are not masked by bright cerebrospinal fluid. Designing a sequence is essentially choosing TR, TE, and TI so that target-tissue contrast is maximal and interfering tissue is nulled.

```mermaid
stateDiagram-v2
  [*] --> Equilibrium
  Equilibrium --> Excited: RF pulse
  Excited --> Dephasing: T2 decay
  Excited --> Recovering: T1 recovery
  Dephasing --> Echo: refocus pulse
  Echo --> Equilibrium: wait TR
  Recovering --> Equilibrium
```

## Deep Dive 2 — k-space 採樣與重建 Sampling and Reconstruction

Deep Dive 2 — k-space sampling and reconstruction.

中文解釋：每行相位編碼給一個 $k_y$，讀出梯度掃 $k_x$。採樣間距 $\Delta k$ 決定視野 $FOV=1/\Delta k$，違反 Nyquist 會混疊 aliasing，身體外信號摺回圖像。最大 k 決定像素尺寸。English: zero-filling interpolates pixels but adds no information; true resolution needs larger k extent, which costs gradient area and time.

Chinese explanation: each phase-encoding line gives one $k_y$, and the readout gradient sweeps $k_x$. Sampling spacing $\Delta k$ determines the field of view $FOV=1/\Delta k$; violating Nyquist causes aliasing, with signal from outside the body folding back into the image. Maximum k determines pixel size. English: zero-filling interpolates pixels but adds no information; true resolution needs larger k extent, which costs gradient area and time.

例：FOV 256 mm、矩陣 256，像素 1 mm，$\Delta k=1/0.256=3.91$ cycles/m，$k_{max}=128\times3.91=500$ cycles/m。改 FOV 128 mm 而矩陣不變，像素 0.5 mm 但每體素信號約減半且更易混疊。真實案例：心臟 MRI 用並行成像加速 2–3 倍凍結運動，代價是幾何因子 g-factor 放大噪聲；壓縮感知利用稀疏性隨機欠採樣，適合動態造影但重建假設錯誤會抹去小病灶。

Example: with FOV 256 mm and matrix 256, the pixel is 1 mm, $\Delta k=1/0.256=3.91$ cycles/m, and $k_{max}=128\times3.91=500$ cycles/m. Changing FOV to 128 mm while keeping the matrix unchanged makes the pixel 0.5 mm but roughly halves the signal per voxel and makes aliasing more likely. Real case: cardiac MRI uses parallel imaging to accelerate 2–3 fold and freeze motion, at the price of the geometry factor g-factor amplifying noise; compressed sensing exploits sparsity with random undersampling and suits dynamic contrast imaging, but if the reconstruction assumptions are wrong it will erase small lesions.

```mermaid
sequenceDiagram
  participant RF
  participant Gradients
  participant ADC
  participant Recon
  RF->>Gradients: excite slice
  Gradients->>Gradients: phase encode step
  Gradients->>ADC: readout gradient on
  ADC->>Recon: one k-space line
  Recon->>Recon: repeat and Fourier transform
```

## Deep Dive 3 — PET 物理與校正 PET Physics and Corrections

Deep Dive 3 — PET physics and corrections.

中文解釋：真符合之外，散射令響應線錯位，隨機符合形成均勻背景，衰減令深部事件大幅減少。飛行時間 TOF 用兩光子到達時間差把事件定位在響應線一段範圍內，改善信噪比。English: corrections are not cosmetic; without attenuation correction the body centre looks falsely cold and SUV is meaningless.

Chinese explanation: besides true coincidences, scatter displaces the line of response, random coincidences form a uniform background, and attenuation greatly reduces deep events. Time of flight TOF uses the difference in arrival times of the two photons to localise the event within a segment of the line of response, improving signal-to-noise ratio. English: corrections are not cosmetic; without attenuation correction the body centre looks falsely cold and SUV is meaningless.

$$I=I_0e^{-\mu x}$$

$I_0$ 為初始強度，$\mu$ 為線衰減係數，$x$ 為路徑長。511 keV 光子在軟組織 $\mu\approx0.095$ cm$^{-1}$，穿 20 cm 後 $e^{-1.9}=0.15$，即約 85% 損失；PET 兩光子總路徑近似身體厚度，故必須用 CT 的 μ 圖校正。真實案例：FDG-PET/CT 腫瘤分期同時給代謝熱點與解剖定位，但呼吸運動令肺底病灶 PET 與 CT 錯位，需呼吸門控或配準檢查。

$I_0$ is the initial intensity, $\mu$ is the linear attenuation coefficient, and $x$ is the path length. For 511 keV photons in soft tissue $\mu\approx0.095$ cm$^{-1}$, and after traversing 20 cm, $e^{-1.9}=0.15$, that is, about 85% loss; the total path of the two PET photons approximates body thickness, so correction using the μ map from CT is essential. Real case: FDG-PET/CT tumour staging simultaneously gives metabolic hot spots and anatomical localisation, but respiratory motion misaligns PET and CT for lesions at the lung base, requiring respiratory gating or a registration check.

```mermaid
flowchart LR
  A[Positron decay] --> B[Annihilation]
  B --> C[Two photons]
  C --> D{Coincidence window}
  D -->|True| E[Correct LOR]
  D -->|Scatter| F[Wrong LOR]
  D -->|Random| G[Background noise]
  E --> H[Corrected reconstruction]
```

## Deep Dive 4 — SPECT 與準直器取捨 SPECT and Collimation

Deep Dive 4 — SPECT and the collimator trade-off.

中文解釋：SPECT 用鎝-99m 等單光子核素，140 keV、半衰期 6 小時，由發生器供應，毋須迴旋加速器。準直器只讓近乎垂直光子通過，以吸收絕大部分光子換取方向信息，效率損失約四至五個數量級。English: collimator holes trade sensitivity against resolution; longer holes and smaller diameter sharpen the image but starve counts.

Chinese explanation: SPECT uses single-photon nuclides such as technetium-99m, at 140 keV with a half-life of 6 hours, supplied by a generator without needing a cyclotron. The collimator lets through only nearly perpendicular photons, exchanging absorption of the vast majority of photons for directional information, with an efficiency loss of about four to five orders of magnitude. English: collimator holes trade sensitivity against resolution; longer holes and smaller diameter sharpen the image but starve counts.

分辨率約 8–15 mm，靈敏度低於 PET 約一個數量級，但成本與可及性佔優。真實案例：心肌灌注 SPECT 用鎝-99m sestamibi 看缺血，骨掃描用鎝-99m MDP 看成骨活性；這些問題不需要 PET 的定量精度，示蹤劑可及性更重要。設計教訓：物理上較差的模態可因供應鏈與成本在臨床勝出。

Resolution is about 8–15 mm and sensitivity is about an order of magnitude lower than PET, but cost and accessibility are advantageous. Real cases: myocardial perfusion SPECT uses technetium-99m sestamibi to look at ischaemia, and bone scanning uses technetium-99m MDP to look at osteoblastic activity; these problems do not need PET's quantitative precision, and tracer accessibility matters more. Design lesson: a physically inferior modality can win clinically because of supply chain and cost.

```mermaid
graph TD
  A[Gamma emitter] --> B[Lead collimator]
  B --> C[Accepted photons]
  B --> D[Absorbed photons]
  C --> E[Gamma camera]
  E --> F[Projection angles]
  F --> G[Tomographic reconstruction]
```

## Deep Dive 5 — OCT 與熒光光學成像 Optical Imaging

Deep Dive 5 — OCT and fluorescence optical imaging.

中文解釋：OCT 量反射、熒光量發射。OCT 分辨率微米級但深度毫米級；熒光深度厘米級但散射模糊。近紅外一窗 650–900 nm 血紅蛋白與水吸收較低，二窗 1000–1700 nm 散射更少、自發熒光更低，但水吸收峰要避開且探測器成本高。English: optical imaging is a depth-resolution-specificity triangle; no probe chemistry repeals tissue scattering.

Chinese explanation: OCT measures reflection and fluorescence measures emission. OCT resolution is at the micrometre level but depth is at the millimetre level; fluorescence depth is at the centimetre level but scattering blurs it. In the first near-infrared window, 650–900 nm, haemoglobin and water absorption are lower; in the second window, 1000–1700 nm, scattering is less and autofluorescence is lower, but water absorption peaks must be avoided and detector cost is high. English: optical imaging is a depth-resolution-specificity triangle; no probe chemistry repeals tissue scattering.

例：中心 850 nm、帶寬 50 nm，軸向分辨率 $0.44\times850^2/50=6358$ nm，約 6.4 μm。真實案例：視網膜 OCT 分辨神經纖維層與黃斑水腫，改變眼科診療；吲哚菁綠熒光術中看淋巴引流與組織灌注。兩者同屬光學，臨床價值卻來自完全不同的對比來源，選型先問深度與靶點。

Example: with centre 850 nm and bandwidth 50 nm, axial resolution is $0.44\times850^2/50=6358$ nm, about 6.4 μm. Real cases: retinal OCT resolves the nerve fibre layer and macular oedema, changing ophthalmic diagnosis and treatment; indocyanine green fluorescence intraoperatively shows lymphatic drainage and tissue perfusion. Both belong to optics, yet their clinical value comes from completely different contrast sources, so selection should first ask about depth and target.

```mermaid
classDiagram
  class OpticalImaging
  class OCT
  class Fluorescence
  class DiffuseTomography
  OpticalImaging <|-- OCT
  OpticalImaging <|-- Fluorescence
  OpticalImaging <|-- DiffuseTomography
  OCT : axial microns
  Fluorescence : probe specific
  DiffuseTomography : deep but blurry
```

## 詳解 1

Detailed solution 1.

$f_0=42.58\times3.0=127.74$ MHz。10 ppm 即 $127.74\times10^6\times10\times10^{-6}=1277$ Hz 偏移。脂肪與水化學位移約 3.5 ppm，在 3 T 約 447 Hz，若每像素帶寬 200 Hz，脂肪影像移位約 2.2 像素，出現化學位移偽影。體素內頻率分散亦令自旋失相位、T2 星衰減加快。場均勻性規格以 ppm 寫，正因絕對 Hz 隨場強放大。

$f_0=42.58\times3.0=127.74$ MHz. 10 ppm is an offset of $127.74\times10^6\times10\times10^{-6}=1277$ Hz. The fat-water chemical shift is about 3.5 ppm, about 447 Hz at 3 T; if the bandwidth per pixel is 200 Hz, the fat image shifts by about 2.2 pixels, producing a chemical-shift artefact. Frequency dispersion within a voxel also makes spins dephase and T2-star decay accelerate. Field homogeneity specifications are written in ppm precisely because the absolute Hz scales up with field strength.

## 詳解 2

Detailed solution 2.

恢復比例 $1-e^{-t/T_1}$：1 個 T1 為 63.2%，2 個為 86.5%，3 個為 95.0%，5 個為 99.3%。95% 需約 $3T_1$，腦脊液即 9 秒量級。長 TR 等待恢復令掃描時間約 TR 乘相位編碼行數，256 行、TR 4 秒即約 17 分鐘未計層數，故要用多層交錯、快速自旋回波或並行成像。對比與時間永遠交換。

The recovery fraction $1-e^{-t/T_1}$ is 63.2% at one T1, 86.5% at two, 95.0% at three, and 99.3% at five. 95% requires about $3T_1$, which for cerebrospinal fluid is on the order of 9 seconds. Waiting for recovery at long TR makes scan time roughly TR multiplied by the number of phase-encoding lines; 256 lines at TR 4 seconds is about 17 minutes before counting slices, so multislice interleaving, fast spin echo, or parallel imaging must be used. Contrast and time are always exchanged.

## 詳解 3

Detailed solution 3.

T1 效率取決於分子翻滾頻率是否接近拉莫爾頻率。脂肪大分子運動頻譜在該頻率有強分量，能量交換快，T1 約 250 ms；自由水翻滾太快、頻譜在拉莫爾頻率處弱，T1 約 3000 ms。TR 400–800 ms 時脂肪近乎全恢復而腦脊液只恢復小部分，T1 加權脂肪亮、腦脊液暗。場強升高拉莫爾頻率改變，T1 一般變長，協議不能照搬。

T1 efficiency depends on whether the molecular tumbling frequency is close to the Larmor frequency. The motion spectrum of fat macromolecules has a strong component at that frequency, energy exchange is fast, and T1 is about 250 ms; free water tumbles too fast and its spectrum is weak at the Larmor frequency, so T1 is about 3000 ms. At TR 400–800 ms fat has almost fully recovered while cerebrospinal fluid has recovered only a small part, so on T1 weighting fat is bright and cerebrospinal fluid is dark. When field strength rises the Larmor frequency changes and T1 generally becomes longer, so protocols cannot be copied over directly.

## 詳解 4

Detailed solution 4.

單光子不知方向，需準直器；符合事件由兩探測器定義響應線，方向信息來自幾何而非吸收，故靈敏度高且可定量。衰減：$\mu=0.095$ cm$^{-1}$、總路徑 20 cm，存活 $e^{-1.9}=15\%$，損失約 85%。若不校正，深部腫瘤 SUV 被嚴重低估且身體輪廓呈邊緣亮、中心暗。散射與隨機校正同理，定量先於判讀。

A single photon does not know its direction and needs a collimator; a coincidence event has its line of response defined by two detectors, and directional information comes from geometry rather than absorption, so sensitivity is high and quantification is possible. Attenuation: with $\mu=0.095$ cm$^{-1}$ and a total path of 20 cm, survival is $e^{-1.9}=15\%$, a loss of about 85%. Without correction, deep tumour SUV is severely underestimated and the body outline appears bright at the edges and dark in the centre. The same applies to scatter and randoms correction: quantification comes before interpretation.

## 詳解 5

Detailed solution 5.

$SUV=5/(370000/70000)=5/5.29=0.95$。偏離因素：注射後攝取時間不同、血糖高競爭 FDG、肥胖者脂肪攝取低令體重歸一化高估、病灶小於約兩倍分辨率時部分容積低估、重建濾波與 SUVmax 噪聲偏差。用瘦體重 SUL 與固定時間窗可減部分偏差，但不能把 SUV 變成絕對葡萄糖代謝率，後者需輸入函數與動力學模型。

$SUV=5/(370000/70000)=5/5.29=0.95$. Deviation factors: different uptake times after injection, high blood glucose competing with FDG, low fat uptake in obese people causing body-weight normalisation to overestimate, partial-volume underestimation when the lesion is smaller than about twice the resolution, reconstruction filtering, and SUVmax noise bias. Using lean-body-mass SUL and a fixed time window can reduce some bias, but cannot turn SUV into the absolute glucose metabolic rate; the latter requires an input function and a kinetic model.

## 詳解 6

Detailed solution 6.

截中心失去低頻，圖像整體亮度與大面積對比消失，只剩邊緣，像高通濾波；截外圍失去高頻，圖像模糊但對比保留。並行成像跳行令混疊，靠線圈靈敏度差異解開，加速倍數越高 g-factor 噪聲越大且線圈幾何不支援時殘餘混疊。信息守恆：加速必須由先驗、線圈編碼或稀疏性補回，不能免費。

Truncating the centre loses low frequencies, so overall image brightness and large-area contrast disappear and only edges remain, like a high-pass filter; truncating the periphery loses high frequencies, so the image blurs but contrast is retained. Parallel imaging skips lines and causes aliasing, undone by differences in coil sensitivity; the higher the acceleration factor, the larger the g-factor noise, and residual aliasing occurs when coil geometry does not support it. Information conservation: acceleration must be repaid by priors, coil encoding, or sparsity; it cannot be free.

## 詳解 7

Detailed solution 7.

OCT 分辨率 3–10 μm、深度 1–3 mm；MRI 約 0.5–1 mm、全身深度、靈敏度低至毫摩爾量級；PET 4–5 mm、靈敏度皮至納摩爾；SPECT 8–15 mm、靈敏度介乎其間但低於 PET。分子影像選 PET 或熒光，因靶分子濃度低；解剖分層選 OCT 或 MRI。最佳模態取決於靶濃度、深度與所需分辨率三者乘積。

OCT resolution is 3–10 μm with depth 1–3 mm; MRI is about 0.5–1 mm with whole-body depth and sensitivity down to the millimolar order; PET is 4–5 mm with picomolar to nanomolar sensitivity; SPECT is 8–15 mm with sensitivity in between but lower than PET. Molecular imaging chooses PET or fluorescence because target-molecule concentration is low; anatomical layering chooses OCT or MRI. The best modality depends on the product of target concentration, depth, and required resolution.

## 詳解 8

Detailed solution 8.

90 度脈衝後靜態場不均勻令自旋以不同速率失相位；$\tau$ 時 180 度脈衝反轉相位，快慢自旋互換，$2\tau$ 時重聚成回波，TE 等於 $2\tau$。不可逆的自旋-自旋相互作用不能重聚，幅度 $S(TE)=S_0e^{-TE/T_2}$。例 T2 80 ms、TE 80 ms 剩 37%，TE 160 ms 剩 14%。梯度回波無 180 度脈衝，衰減按 T2 星，更快但序列更快且對磁敏感敏感。

After a 90-degree pulse, static field inhomogeneity makes spins dephase at different rates; a 180-degree pulse at $\tau$ reverses phase, fast and slow spins swap, and at $2\tau$ they refocus into an echo, with TE equal to $2\tau$. Irreversible spin-spin interactions cannot be refocused, and amplitude is $S(TE)=S_0e^{-TE/T_2}$. Example: with T2 80 ms, TE 80 ms leaves 37% and TE 160 ms leaves 14%. Gradient echo has no 180-degree pulse and decays according to T2-star, faster but with a faster sequence and sensitivity to magnetic susceptibility.

## 詳解 9

Detailed solution 9.

熒光分子吸收高能短波光子，振動弛豫損失部分能量，再發射低能長波光子，波長差即斯托克斯位移。大位移令濾光片易分離激發光、減少自吸收與背景，深部成像信噪比佳。代價是能量損失、探針設計受限，且發射太紅可能進入水吸收區。近紅外探針設計是在位移、量子產率、光穩定性與清除率之間取捨。

A fluorescent molecule absorbs a high-energy short-wavelength photon, loses part of the energy through vibrational relaxation, and then emits a low-energy long-wavelength photon; the wavelength difference is the Stokes shift. A large shift makes it easy for filters to separate excitation light, reduces self-absorption and background, and gives good signal-to-noise ratio for deep imaging. The price is energy loss, constrained probe design, and, if emission is too red, possible entry into a water absorption region. Near-infrared probe design is a trade-off among shift, quantum yield, photostability, and clearance rate.

## 詳解 10

Detailed solution 10.

時域 OCT 移動參考鏡逐點掃深度，每次只量一個深度，光子利用率低。頻域 OCT 用光譜儀一次記錄干涉光譜，傅里葉變換同時得全深度 A 掃描，無移動部件、速度與靈敏度大幅提升；掃頻源 OCT 以快速調諧激光逐波長掃描，速度更快且穿透較佳。關鍵是多路複用 multiplex advantage：同時量所有深度，散粒噪聲不按深度數同比例放大。

Time-domain OCT moves the reference mirror to scan depth point by point, measuring only one depth at a time, with low photon utilisation. Frequency-domain OCT uses a spectrometer to record the interference spectrum at once, and Fourier transformation simultaneously gives the full-depth A-scan, with no moving parts and greatly improved speed and sensitivity; swept-source OCT scans wavelength by wavelength with a rapidly tunable laser, with still faster speed and better penetration. The key is the multiplex advantage: measuring all depths simultaneously, so shot noise does not scale up in proportion to the number of depths.

## 總結與自查 Summary

Summary and self-check.

關鍵方程式：拉莫爾 $f_0=42.58B_0$ MHz；T1 恢復 $1-e^{-t/T_1}$；T2 衰減 $e^{-TE/T_2}$；k 空間 $k=(\gamma/2\pi)\int G\,dt$；SUV 為濃度除以劑量體重比；衰減 $e^{-\mu x}$；OCT 軸向 $0.44\lambda_0^2/\Delta\lambda$。自查標準：給任一臨床問題，能先說對比來源、再估分辨率與靈敏度量級、最後列主要偽影與校正。若只記得機器名稱而算不出數字，尚未掌握本週。MRI 看弛豫與編碼，PET 看湮滅幾何與定量校正，SPECT 看準直器取捨，OCT 看相干長度，熒光看波長位移——五種物理，五種工程代價。

Key equations: Larmor $f_0=42.58B_0$ MHz; T1 recovery $1-e^{-t/T_1}$; T2 decay $e^{-TE/T_2}$; k-space $k=(\gamma/2\pi)\int G\,dt$; SUV is concentration divided by the dose-to-body-weight ratio; attenuation $e^{-\mu x}$; OCT axial resolution $0.44\lambda_0^2/\Delta\lambda$. Self-check standard: given any clinical problem, be able first to state the contrast source, then estimate the orders of magnitude of resolution and sensitivity, and finally list the main artefacts and corrections. If you remember only machine names but cannot calculate the numbers, you have not yet mastered this week. MRI looks at relaxation and encoding, PET at annihilation geometry and quantitative correction, SPECT at the collimator trade-off, OCT at coherence length, and fluorescence at wavelength shift — five kinds of physics, five kinds of engineering price.

參考學者：Bloch 1946、Lauterbur 1973、Ljunggren 1983、Patlak 1983、Phelps 1975、Huang 1991、Weissleder 1999。閱讀時對照原始論文的假設：宏觀磁化、梯度編碼、不可逆攝取、低相干干涉，每個模型都有失效邊界，工程師的任務是知道邊界在哪。

Reference scholars: Bloch 1946, Lauterbur 1973, Ljunggren 1983, Patlak 1983, Phelps 1975, Huang 1991, Weissleder 1999. When reading, compare the assumptions of the original papers: macroscopic magnetisation, gradient encoding, irreversible uptake, and low-coherence interference; every model has a boundary where it fails, and the engineer's task is to know where the boundary lies.

## 附錄 A：模態比較表 Modality Comparison

Appendix A: modality comparison table.

| 模態 | 對比來源 | 分辨率 | 深度 | 靈敏度 | 輻射 | 主要限制 |
|---|---|---|---|---|---|---|
| MRI | T1 T2 擴散 磁敏感 | 0.5-1 mm | 全身 | 毫摩爾量級 | 無電離輻射 | 時間長 金屬禁忌 |
| PET | 放射示蹤劑代謝 | 4-5 mm | 全身 | 皮摩爾量級 | 有 | 成本 衰減校正 |
| SPECT | 單光子示蹤劑 | 8-15 mm | 全身 | 納摩爾量級 | 有 | 準直器效率低 |
| OCT | 光學反射 | 3-10 μm | 1-3 mm | 結構性 | 無 | 穿透淺 |
| 熒光 | 探針發射 | 毫米量級 | 厘米量級 | 高 | 無或低 | 散射模糊 |
| CT 對照 | X 光衰減 | 0.5 mm | 全身 | 結構性 | 有 | 軟組織對比弱 |
| 超聲對照 | 聲阻抗 | 0.1-1 mm | 厘米至十厘米 | 結構性 | 無 | 操作者依賴 |

判讀原則一：先問靶點濃度，濃度低必須用示蹤劑或熒光。

Interpretation principle one: first ask about target concentration; if concentration is low, a tracer or fluorescence must be used.

判讀原則二：再問深度，毫米深度才可用 OCT。

Interpretation principle two: next ask about depth; OCT can be used only at millimetre depth.

判讀原則三：再問時間，急性卒中要快，擴散 MRI 或 CT 優先。

Interpretation principle three: next ask about time; acute stroke needs speed, so diffusion MRI or CT takes priority.

判讀原則四：再問禁忌，起搏器與金屬異物影響 MRI 安全。

Interpretation principle four: next ask about contraindications; pacemakers and metallic foreign bodies affect MRI safety.

判讀原則五：最後問定量，療效比較必須協議一致。

Interpretation principle five: finally ask about quantification; treatment-response comparisons must use consistent protocols.

判讀原則六：輻射劑量要與診斷收益成比例。

Interpretation principle six: radiation dose must be proportional to diagnostic benefit.

判讀原則七：混合成像解決定位，不自動解決特異性。

Interpretation principle seven: hybrid imaging solves localisation, but does not automatically solve specificity.

判讀原則八：偽影方向常指向物理來源，要回溯採集過程。

Interpretation principle eight: artefact direction often points to the physical source, so trace back through the acquisition process.

## 附錄 B：MRI 序列參數速查 Sequence Parameters

Appendix B: quick reference for MRI sequence parameters.

| 序列 | TR | TE | TI 或翻轉角 | 亮的組織 | 臨床用途 |
|---|---|---|---|---|---|
| T1 加權 | 400-800 ms | 10-20 ms | 大翻轉角 | 脂肪 釓增強 | 解剖 術後 |
| T2 加權 | 3000-6000 ms | 80-150 ms | 不適用 | 腦脊液 水腫 | 病變 炎症 |
| FLAIR | 8000-11000 ms | 100-160 ms | TI 約 2000 ms | 白質病灶 | 多發性硬化 |
| DWI | 依協議 | 短 | b 值 1000 | 急性梗塞 | 卒中 |
| GRE T2 星 | 短 | 20-40 ms | 小翻轉角 | 出血邊緣暗 | 微出血 鐵沉積 |
| BOLD fMRI | 1000-3000 ms | 約 30 ms 於 3T | 小翻轉角 | 激活皮層 | 腦功能定位 |
| MR 血管成像 | 短 | 短 | 流動增強 | 流動血液 | 血管狹窄 |

參數檢查一：TR 太短令長 T1 組織信號低。

Parameter check one: TR that is too short makes signal from long-T1 tissue low.

參數檢查二：TE 太長令短 T2 組織信號消失。

Parameter check two: TE that is too long makes signal from short-T2 tissue disappear.

參數檢查三：翻轉角接近 Ernst 角時穩態信號最佳。

Parameter check three: steady-state signal is best when the flip angle is close to the Ernst angle.

參數檢查四：帶寬提高減化學位移但降信噪比。

Parameter check four: increasing bandwidth reduces chemical shift but lowers signal-to-noise ratio.

參數檢查五：矩陣提高增分辨率但延長相位編碼時間。

Parameter check five: increasing the matrix increases resolution but lengthens phase-encoding time.

參數檢查六：層厚減半令體素信號約減半。

Parameter check six: halving slice thickness roughly halves voxel signal.

參數檢查七：平均次數加倍只令信噪比升根號二倍。

Parameter check seven: doubling the number of averages raises signal-to-noise ratio only by a factor of the square root of two.

參數檢查八：脂肪抑制失敗常因場不均勻。

Parameter check eight: fat-suppression failure is often due to field inhomogeneity.

## 附錄 C：常用示蹤劑 Tracers

Appendix C: common tracers.

| 示蹤劑 | 核素半衰期 | 靶過程 | 典型用途 |
|---|---|---|---|
| FDG | 氟-18 110 分鐘 | 葡萄糖代謝 | 腫瘤分期 |
| PSMA 配體 | 鎵-68 68 分鐘 | 前列腺特異膜抗原 | 前列腺癌 |
| DOTATATE | 鎵-68 68 分鐘 | 生長抑素受體 | 神經內分泌瘤 |
| 氧-15 水 | 2 分鐘 | 血流灌注 | 腦血流研究 |
| 碳-11 raclopride | 20 分鐘 | 多巴胺 D2 受體 | 神經受體研究 |
| 鎝-99m MDP | 6 小時 | 成骨活性 | 骨掃描 |
| 鎝-99m sestamibi | 6 小時 | 心肌灌注 | 缺血評估 |
| 碘-123 | 13 小時 | 甲狀腺攝取 | 甲狀腺功能 |

供應鏈一：氟-18 可由區域迴旋加速器配送。

Supply chain one: fluorine-18 can be delivered from a regional cyclotron.

供應鏈二：氧-15 必須現場生產。

Supply chain two: oxygen-15 must be produced on site.

供應鏈三：鎵-68 可由鍺-68 發生器淋洗。

Supply chain three: gallium-68 can be eluted from a germanium-68 generator.

供應鏈四：鎝-99m 由鉬-99 發生器供應，全球供應曾多次緊張。

Supply chain four: technetium-99m is supplied by a molybdenum-99 generator, and global supply has repeatedly been tight.

供應鏈五：半衰期決定預約彈性與廢物管理。

Supply chain five: half-life determines scheduling flexibility and waste management.

供應鏈六：放射化學純度影響背景與定量。

Supply chain six: radiochemical purity affects background and quantification.

供應鏈七：注射殘留劑量必須量測並扣除。

Supply chain seven: residual dose in the injection must be measured and subtracted.

供應鏈八：衰減校正時間點必須與注射時間同步記錄。

Supply chain eight: the attenuation-correction time point must be recorded in synchrony with the injection time.

## 附錄 D：數值練習 Numerical Drills

Appendix D: numerical drills.

練習一：1.5 T 拉莫爾頻率等於 63.87 MHz。

Drill one: the Larmor frequency at 1.5 T equals 63.87 MHz.

練習二：0.5 T 拉莫爾頻率等於 21.29 MHz。

Drill two: the Larmor frequency at 0.5 T equals 21.29 MHz.

練習三：T1 等於 900 ms，TR 等於 900 ms 恢復 63%。

Drill three: with T1 equal to 900 ms and TR equal to 900 ms, recovery is 63%.

練習四：T2 等於 50 ms，TE 等於 100 ms 剩 13.5%。

Drill four: with T2 equal to 50 ms and TE equal to 100 ms, 13.5% remains.

練習五：FOV 320 mm 矩陣 320 像素尺寸 1 mm。

Drill five: with FOV 320 mm and matrix 320, pixel size is 1 mm.

練習六：FOV 240 mm 矩陣 256 像素尺寸約 0.94 mm。

Drill six: with FOV 240 mm and matrix 256, pixel size is about 0.94 mm.

練習七：衰減係數 0.095 穿 10 cm 存活約 39%。

Drill seven: with an attenuation coefficient of 0.095 traversing 10 cm, survival is about 39%.

練習八：衰減係數 0.095 穿 30 cm 存活約 5.8%。

Drill eight: with an attenuation coefficient of 0.095 traversing 30 cm, survival is about 5.8%.

練習九：OCT 中心 1050 nm 帶寬 100 nm 分辨率約 4.9 μm。

Drill nine: with OCT centre 1050 nm and bandwidth 100 nm, resolution is about 4.9 μm.

練習十：OCT 中心 850 nm 帶寬 100 nm 分辨率約 3.2 μm。

Drill ten: with OCT centre 850 nm and bandwidth 100 nm, resolution is about 3.2 μm.

練習十一：劑量 300 MBq 體重 60 kg 均勻濃度 5 kBq/g。

Drill eleven: with a dose of 300 MBq and body weight of 60 kg, the uniform concentration is 5 kBq/g.

練習十二：上題 SUV 等於 1.0，可作單位檢查。

Drill twelve: in the previous drill SUV equals 1.0, which can serve as a unit check.

練習十三：病灶濃度加倍而劑量不變，SUV 加倍。

Drill thirteen: if lesion concentration doubles while dose is unchanged, SUV doubles.

練習十四：體重高估一成，SUV 約高估一成。

Drill fourteen: if body weight is overestimated by ten percent, SUV is overestimated by about ten percent.

練習十五：化學位移 3.5 ppm 於 1.5 T 約 224 Hz。

Drill fifteen: a chemical shift of 3.5 ppm at 1.5 T is about 224 Hz.

練習十六：化學位移 3.5 ppm 於 7 T 約 1043 Hz。

Drill sixteen: a chemical shift of 3.5 ppm at 7 T is about 1043 Hz.

練習十七：相位編碼 192 行 TR 500 ms 約 96 秒。

Drill seventeen: 192 phase-encoding lines at TR 500 ms take about 96 seconds.

練習十八：並行加速二倍時間約減半但噪聲上升。

Drill eighteen: twofold parallel acceleration roughly halves the time but raises noise.

練習十九：平均四次信噪比約升二倍時間升四倍。

Drill nineteen: averaging four times raises signal-to-noise ratio about twofold and raises time fourfold.

練習二十：層厚由 4 mm 減至 2 mm 信號約減半。

Drill twenty: reducing slice thickness from 4 mm to 2 mm roughly halves the signal.

## 附錄 E：偽影診斷清單 Artefact Checklist

Appendix E: artefact diagnosis checklist.

- 運動偽影：沿相位編碼方向重影，處理是門控或縮短掃描。

  Motion artefact: ghosting along the phase-encoding direction; management is gating or shortening the scan.

- 混疊偽影：視野外結構摺回，處理是擴大 FOV 或過採樣。

  Aliasing artefact: structures outside the field of view fold back; management is enlarging FOV or oversampling.

- 化學位移：脂肪沿頻率方向移位，處理是提高帶寬或脂肪抑制。

  Chemical shift: fat shifts along the frequency direction; management is increasing bandwidth or fat suppression.

- 磁敏感偽影：空氣骨界面信號丟失，處理是自旋回波或縮短 TE。

  Magnetic susceptibility artefact: signal loss at air-bone interfaces; management is spin echo or shortening TE.

- 截斷偽影：高對比邊緣振鈴，處理是提高矩陣。

  Truncation artefact: ringing at high-contrast edges; management is increasing the matrix.

- PET 呼吸錯位：肺底熱點與 CT 不重合，處理是門控。

  PET respiratory misalignment: a hot spot at the lung base does not coincide with CT; management is gating.

- PET 金屬偽影：CT 衰減圖高估，處理是金屬偽影校正。

  PET metal artefact: the CT attenuation map overestimates; management is metal-artefact correction.

- SPECT 衰減偽影：下壁心肌假缺損，處理是衰減校正與俯臥位。

  SPECT attenuation artefact: a false inferior-wall myocardial defect; management is attenuation correction and prone positioning.

- OCT 陰影偽影：血管遮擋下方信號，判讀時要標記。

  OCT shadowing artefact: a blood vessel blocks signal below it; mark this when interpreting.

- 熒光自發背景：組織自發熒光混入，處理是光譜分離。

  Fluorescence autofluorescence background: tissue autofluorescence mixes in; management is spectral separation.

- 釓增強假象：血管與炎症亦增強，不等於腫瘤特異。

  Gadolinium-enhancement illusion: blood vessels and inflammation also enhance, which does not equal tumour specificity.

- BOLD 大血管效應：信號可偏離神經活動位置。

  BOLD large-vessel effect: signal can be displaced from the location of neural activity.

- 部分容積效應：小病灶被周圍組織稀釋。

  Partial-volume effect: a small lesion is diluted by surrounding tissue.

- 重建濾波效應：過平滑降 SUVmax 過銳化升噪聲。

  Reconstruction-filter effect: oversmoothing lowers SUVmax and oversharpening raises noise.

完成清單後回到十道深度問題，逐題寫出公式、代入數字、單位檢查與臨床含義四步；四步齊全才算掌握，缺一步即指出缺口並重做該題。

After completing the checklist, return to the ten deep questions and for each question write out the four steps of formula, substituting numbers, unit check, and clinical implication; only when all four steps are complete does it count as mastery, and if a step is missing, identify the gap and redo that question.

