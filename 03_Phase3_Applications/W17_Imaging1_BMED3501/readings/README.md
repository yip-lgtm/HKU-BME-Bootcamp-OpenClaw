# Week 17 Readings — Medical Imaging I (X-ray, CT, Ultrasound)
# 第 17 週閱讀指南 — 醫學影像 I（X 光、電腦斷層、超聲波）

> 課程 Course：HKU BMED3501 Medical Imaging，Week 17
> 主題 Theme：X-ray physics；CT acquisition and reconstruction；Ultrasound physics and imaging
> 文件用途 Purpose：annotated reading guide（註解式閱讀指南），不是把教科書抄一次，
> 而是告訴你每份材料解決甚麼問題、先讀哪一章、讀時要驗算哪條式、考試會怎樣考。

Course: HKU BMED3501 Medical Imaging, Week 17. Theme: X-ray physics; CT acquisition and reconstruction; ultrasound physics and imaging. Purpose of this document: an annotated reading guide — not a copy of the textbook, but a guide telling you what problem each piece of material solves, which chapter to read first, which equation to check while reading, and how the examination will test it.

本週三種影像表面上儀器完全不同，底層其實只問三條物理問題。第一，能量穿過身體時
被吸收或散射了多少，留下甚麼影子，這是 X 光與 CT 的 attenuation（衰減）問題。
第二，能量撞到界面時有多少被反射回來、隔了多久才回來，這是超聲波的
echo ranging（回聲測距）問題。第三，有限的探測器、有限的劑量與有限的時間下，
噪聲 noise 與解像度 resolution 如何互相交換，這是所有影像共同的
image quality（影像質素）問題。讀任何一章之前，先把該章放回這三條問題之一，
你就不會把公式背成孤島。

On the surface, this week's three imaging modalities use completely different instruments, but underneath they ask only three physics questions. First, how much energy is absorbed or scattered as it passes through the body, and what shadow is left — this is the attenuation problem of X-ray and CT. Second, how much energy is reflected back when it strikes an interface, and after how long does it return — this is the echo ranging problem of ultrasound. Third, with finite detectors, finite dose and finite time, how do noise and resolution trade against each other — this is the image quality problem common to all imaging. Before reading any chapter, first place that chapter back under one of these three questions, and you will not memorise the formulas as isolated islands.

本週亦是整個 BMED3501 的分水嶺。之前學的是訊號與系統，今週開始訊號有明確的
身體來源：光子 photon、聲波 acoustic wave、組織參數 tissue parameter。
工程師的任務不是「影一張靚相」，而是在輻射劑量、掃描時間、成本與診斷準確度
之間做可辯護的取捨。每一條公式最後都要落到一個臨床決定：用幾多 kVp、
切層幾厚、用哪個探頭頻率、這個亮點究竟是真病灶還是偽影 artifact。

This week is also the watershed of the whole of BMED3501. What was learned before was signals and systems; from this week on, signals have a definite bodily source: photons, acoustic waves and tissue parameters. The engineer's task is not to take a pretty picture, but to make defensible trade-offs among radiation dose, scan time, cost and diagnostic accuracy. Every formula must finally land on a clinical decision: how many kVp to use, how thick to cut the slice, which probe frequency to use, and whether this bright spot is a real lesion or an artifact.

## 學習目標 Learning Objectives (BMED3501)

完成本週後，你應該能夠：

After completing this week, you should be able to:

1. Explain X-ray production（解釋 X 光產生：bremsstrahlung 韌致輻射、
   characteristic radiation 特徵輻射）及影響 beam quality（射束質素）的因素。

   Explain X-ray production (bremsstrahlung and characteristic radiation) and the factors affecting beam quality.

2. Apply the Lambert-Beer law（應用朗伯—比爾定律）計算 X 光穿過物料後的衰減。

   Apply the Lambert-Beer law to calculate the attenuation of X-rays after passing through a material.

3. Describe CT reconstruction（描述 CT 重建：filtered back projection 濾波反投影
   FBP 與 iterative methods 迭代法）。

   Describe CT reconstruction (filtered back projection, FBP, and iterative methods).

4. Calculate Hounsfield units（計算 HU 值）並解釋它與組織衰減系數的關係。

   Calculate Hounsfield units and explain their relationship to the tissue attenuation coefficient.

5. Explain ultrasound physics（解釋超聲物理：wave propagation 波傳播、
   acoustic impedance 聲阻抗、reflection/transmission 反射與透射）。

   Explain ultrasound physics (wave propagation, acoustic impedance, and reflection/transmission).

6. Apply the Doppler equation（應用多普勒方程）由頻移計算血流速度。

   Apply the Doppler equation to calculate blood-flow velocity from the frequency shift.

7. Compare X-ray/CT vs ultrasound（比較兩者的優點、限制、風險與適用場景）。

   Compare X-ray/CT versus ultrasound (the advantages, limitations, risks and applicable scenarios of each).

8. Define image quality metrics（定義空間解像度、對比度、噪聲、MTF）。

   Define image quality metrics (spatial resolution, contrast, noise and MTF).


## 必讀材料 Required Readings（註解版）

### Primary Textbook 主教科書

- **Bushberg 2012** — Bushberg, Seibert, Leidholdt & Boone,
  *The Essential Physics of Medical Imaging*, 3rd ed., Lippincott Williams & Wilkins.
  ISBN 978-0781786108。這是本週的「物理地基」，臨床味最濃，圖多、數值多。

  Bushberg 2012 — Bushberg, Seibert, Leidholdt & Boone, The Essential Physics of Medical Imaging, 3rd ed., Lippincott Williams & Wilkins. ISBN 978-0781786108. This is the physics foundation for the week, with the strongest clinical flavour and many figures and numerical values.

  - Chapters 1-4：Radiation physics；X-ray production；interaction of X-rays
    with matter。先讀這四章，特別留意 photoelectric effect（光電效應）與
    Compton scattering（康普頓散射）隨光子能量與原子序數 Z 的變化。

    Chapters 1-4: Radiation physics; X-ray production; interaction of X-rays with matter. Read these four chapters first, paying particular attention to how the photoelectric effect and Compton scattering vary with photon energy and atomic number Z.

  - Chapters 5-7：Film-screen imaging；digital radiography；computed tomography。
    Film 部分可快速瀏覽，重點放在 digital detector 的 DQE 與 CT 的掃描幾何。

    Chapters 5-7: Film-screen imaging; digital radiography; computed tomography. The film part can be skimmed quickly; focus on the DQE of digital detectors and the scanning geometry of CT.

  - Chapters 8-9：Ultrasound physics；Doppler imaging。注意它用臨床例子講
    gain、TGC（time gain compensation 時間增益補償）與 Doppler angle。

    Chapters 8-9: Ultrasound physics; Doppler imaging. Note how it uses clinical examples to explain gain, TGC (time gain compensation) and Doppler angle.

  - Chapters 10-11：Image quality；noise and artifacts。這兩章是考試的
    「綜合題庫」，MTF、NPS、NEQ 的定義要能自己寫出來。

    Chapters 10-11: Image quality; noise and artifacts. These two chapters are the examination's integrated question bank, and you should be able to write out the definitions of MTF, NPS and NEQ yourself.

  - 閱讀策略：每章先看圖注與章末 summary，再回頭補推導；數值例子要親手驗算。

    Reading strategy: for each chapter, look at the figure captions and the end-of-chapter summary first, then go back and fill in the derivations; work through the numerical examples by hand.


- **Prince 2014** — Prince & Links, *Medical Imaging Signals and Systems*,
  2nd ed., Pearson. ISBN 978-0132148889。這是「數學骨架」，把影像看成線性系統。

  Prince 2014 — Prince & Links, Medical Imaging Signals and Systems, 2nd ed., Pearson. ISBN 978-0132148889. This is the mathematical skeleton, treating imaging as a linear system.

  - Chapters 3-4：Fourier transform；linear systems；convolution。
    若你對 k-space、PSF、MTF 仍模糊，先補這兩章，否則 CT 重建只會變魔術。

    Chapters 3-4: Fourier transform; linear systems; convolution. If you are still fuzzy about k-space, PSF and MTF, fill in these two chapters first, otherwise CT reconstruction will just look like magic.

  - Chapters 5-6：X-ray imaging；CT reconstruction。Radon transform 與
    Fourier slice theorem 在這裏講得最乾淨，適合與 Bushberg 2012 互補。

    Chapters 5-6: X-ray imaging; CT reconstruction. The Radon transform and Fourier slice theorem are presented most cleanly here, making it a good complement to Bushberg 2012.

  - Chapters 9-10：Ultrasound imaging；acoustic wave propagation。
    注意它如何由波動方程走到 beamforming（波束形成）與延遲求和。

    Chapters 9-10: Ultrasound imaging; acoustic wave propagation. Note how it gets from the wave equation to beamforming and delay-and-sum.

  - 閱讀策略：跟住每條推導的假設走，例如 monochromatic（單色）假設何時失效。

    Reading strategy: follow the assumptions of each derivation, for example when the monochromatic assumption breaks down.


### HKU Course Materials 課程材料

- **BMED3501** — Medical Imaging (Course Outline, HKU SBME)。
  Week 17 對應：X-ray physics；CT acquisition and reconstruction；
  Ultrasound physics and imaging。溫習時以 outline 的動詞為準：
  explain、calculate、compare、define，四種動詞對應四種答題深度。

  BMED3501 — Medical Imaging (Course Outline, HKU SBME). Week 17 corresponds to: X-ray physics; CT acquisition and reconstruction; ultrasound physics and imaging. When revising, take the verbs in the outline as the standard: explain, calculate, compare and define — four verbs corresponding to four depths of answer.


### Key Papers 關鍵論文

1. **Hounsfield 1973** — "Computerized transverse axial scanning (tomography):
   Part I. Description of system", *British Journal of Radiology*, 46(552),
   1016-1022。CT 的系統描述，1979 年 Nobel Prize 的工作。讀時留意：
   第一代掃描器用 pencil beam 加 translate-rotate，掃一個切面要幾分鐘，
   今日的 spiral CT 一圈只需約 0.25-0.35 秒，速度差了三個數量級。

   Hounsfield 1973 — Computerized transverse axial scanning (tomography): Part I. Description of system, British Journal of Radiology, 46(552), 1016-1022. The system description of CT, the work of the 1979 Nobel Prize. When reading, note that the first-generation scanner used a pencil beam with translate-rotate motion and took several minutes to scan one slice, whereas today's spiral CT needs only about 0.25-0.35 seconds per rotation, a speed difference of three orders of magnitude.

2. **Cormack 1963** — "Representation of a function by its line integrals,
   with some radiological applications", *Journal of Applied Physics*, 34,
   2722-2727。CT 的數學基礎早於儀器十年出現，說明「數學先行、工程後至」
   是醫學影像的常態。Cormack 與 Hounsfield 同獲 1979 年諾貝爾獎。

   Cormack 1963 — Representation of a function by its line integrals, with some radiological applications, Journal of Applied Physics, 34, 2722-2727. The mathematical foundation of CT appeared ten years before the instrument, showing that mathematics first and engineering later is the norm in medical imaging. Cormack and Hounsfield shared the 1979 Nobel Prize.

3. **Wild 1952** — Wild & Reid, "The use of pulsed ultrasound to obtain
   images", *Electronics*, 25, 174-176。脈衝超聲成像的早期臨床工作，
   由 A-mode 的一維回聲走到 B-mode 的二維亮度圖，關鍵是把時間軸換成深度軸。

   Wild 1952 — Wild & Reid, The use of pulsed ultrasound to obtain images, Electronics, 25, 174-176. Early clinical work on pulsed ultrasound imaging; the key to moving from the one-dimensional echoes of A-mode to the two-dimensional brightness image of B-mode is converting the time axis into a depth axis.

4. **Kremkau 2006** — *Diagnostic Ultrasound: Principles and Instruments*,
   7th ed., Elsevier。超聲儀器的權威參考，探頭、波束、偽影講得最實用，
   做 ultrasound lab 前值得翻 Doppler 與 artifact 兩章。

   Kremkau 2006 — Diagnostic Ultrasound: Principles and Instruments, 7th ed., Elsevier. An authoritative reference on ultrasound instruments, with the most practical treatment of probes, beams and artifacts; before the ultrasound lab it is worth browsing the Doppler and artifact chapters.


### Online Resources 網上資源

- RSNA: Medical Imaging Fundamentals — https://www.rsna.org/education
  適合看臨床影像長甚麼樣，避免只懂公式不懂解剖。

  RSNA: Medical Imaging Fundamentals — https://www.rsna.org/education — suitable for seeing what clinical images look like, avoiding knowing only the formulas and not the anatomy.

- AuntMinnie: CT physics and artifacts — https://www.auntminnie.com
  偽影圖庫豐富，beam hardening、metal artifact 的真實例子在這裏找。

  AuntMinnie: CT physics and artifacts — https://www.auntminnie.com — a rich artifact image library; look here for real examples of beam hardening and metal artifact.

- YouTube: CT reconstruction animation —
  https://www.youtube.com/watch?v=ZxY-O4iHBkM
  看 sinogram 如何一步步變回影像，比讀十頁文字更直觀。

  YouTube: CT reconstruction animation — https://www.youtube.com/watch?v=ZxY-O4iHBkM — watch how a sinogram turns back into an image step by step, which is more intuitive than reading ten pages of text.

- NDT Resource Center: Ultrasound physics —
  https://www.nde-ed.org/EducationResources/CommunityCollege/Ultrasonics/Introduction/ulasonicwaves.htm
  工業超聲的講法，聲阻抗與反射系數的數值表很齊全。

  NDT Resource Center: Ultrasound physics — https://www.nde-ed.org/EducationResources/CommunityCollege/Ultrasonics/Introduction/ulasonicwaves.htm — the industrial-ultrasound presentation, with very complete numerical tables of acoustic impedance and reflection coefficients.


## 中英對照術語表 Terminology Table

| English | 中文 | 一句定義 |
|---|---|---|
| attenuation coefficient μ | 衰減系數 | 單位路徑長度內光子被移除的比例，單位 cm⁻¹ |
| bremsstrahlung | 韌致輻射 | 高速電子被原子核減速時發出的連續譜 X 光 |
| characteristic radiation | 特徵輻射 | 內層電子空位被填補時發出的離散能量 X 光 |
| photoelectric effect | 光電效應 | 光子被完全吸收，機率約正比於 Z³/E³ |
| Compton scattering | 康普頓散射 | 光子與外層電子碰撞後改向並損失部分能量 |
| half-value layer HVL | 半值層 | 把射束強度減半所需的物料厚度 |
| Hounsfield unit HU | 亨氏單位 | 以水為 0、空氣為 −1000 的衰減標度 |
| sinogram | 正弦圖 | 投影數據以角度與探測器位置排列的圖 |
| filtered back projection | 濾波反投影 | 先濾波再反投影的 CT 重建法 |
| acoustic impedance Z | 聲阻抗 | 密度乘聲速，單位 Rayl，決定反射強弱 |
| pulse-echo | 脈衝回聲 | 發射短脈衝、量度回聲時間與強度成像 |
| Doppler shift | 多普勒頻移 | 運動反射體造成的回聲頻率改變 |
| spatial resolution | 空間解像度 | 能分辨兩個相鄰點的最小距離 |
| modulation transfer function | 調制傳遞函數 | 系統在各空間頻率保留對比度的比例 |
| artifact | 偽影 | 影像中不存在於病人體內的假結構 |
| ALARA | 合理可行盡低 | 輻射防護原則，劑量盡低但不犧牲診斷 |

## 5 個核心心智模型

### 模型 1：影子即積分 — 投影是線積分 Shadow as Line Integral

- 學者 Scholar：Radon 1917 提出 Radon transform；Cormack 1963 把它連到放射學；
  Hounsfield 1973 做成儀器。

  Scholar: Radon (1917) proposed the Radon transform; Cormack (1963) connected it to radiology; Hounsfield (1973) turned it into an instrument.

- 機制 Mechanism：X 光探測器量到的不是某個 voxel（體素）的衰減，而是整條
  射線路徑上 μ 的積分。單一角度的投影把三維結構壓扁成二維影子，
  深度資訊遺失；多個角度的投影合起來，才足以反解每個 voxel 的 μ。

  Mechanism: what an X-ray detector measures is not the attenuation of some voxel but the integral of μ over the whole ray path. A projection at a single angle flattens three-dimensional structure into a two-dimensional shadow and depth information is lost; only when projections from many angles are combined is there enough to solve inversely for the μ of each voxel.

- BME 應用 Application：CT 用 360 度、每圈數百至過千個投影重建橫切面；
  普通 X 光只有一個投影，所以肋骨會遮住肺結節，CT 則能把結節定位到毫米級。

  BME application: CT reconstructs a cross-section using 360 degrees and several hundred to over a thousand projections per rotation; ordinary X-ray has only one projection, so the ribs can obscure a lung nodule, whereas CT can localise the nodule to millimetre level.

- 具體數字 Numbers：頭部 CT 切層 0.625 mm、矩陣 512×512，
  視野 250 mm 時像素約 0.49 mm；第一代 Hounsfield 掃描器矩陣只有 80×80，
  一個切面掃約 4.5 分鐘，今日一圈約 0.3 秒。

  Specific numbers: head CT has slice thickness 0.625 mm and a 512×512 matrix, so at a field of view of 250 mm the pixel is about 0.49 mm; the first-generation Hounsfield scanner had a matrix of only 80×80 and took about 4.5 minutes to scan one slice, whereas today one rotation takes about 0.3 seconds.


### 模型 2：相互作用機率決定對比 Interaction Probability Creates Contrast

- 學者 Scholar：Roentgen 1895 發現 X 光；Compton 1923 解釋散射的粒子性。

  Scholar: Roentgen 1895 discovered X-rays; Compton 1923 explained the particle nature of scattering.

- 機制 Mechanism：光子穿過組織只有三個下場：穿過、被光電吸收、被康普頓散射。
  光電效應機率約正比於 Z³/E³，所以高 Z 的骨（鈣 Z=20）比軟組織（有效 Z≈7.4）
  吸收強得多；能量升高時光電效應急跌，康普頓散射變主導，對比下降但穿透上升。

  Mechanism: a photon passing through tissue has only three fates: pass through, be photoelectrically absorbed, or be Compton scattered. The photoelectric probability is roughly proportional to Z³/E³, so high-Z bone (calcium Z=20) absorbs far more strongly than soft tissue (effective Z≈7.4); as energy rises the photoelectric effect drops steeply, Compton scattering becomes dominant, contrast falls but penetration rises.

- BME 應用 Application：乳房攝影 mammography 用低 kVp（約 26-30 kVp）與鉬靶，
  正是為了放大軟組織之間微小的光電差異；胸部 X 光用高 kVp（約 110-125 kVp）
  壓低肋骨對比，讓肺部看得清。碘造影劑（Z=53）與鋇（Z=56）亦是利用高 Z。

  BME application: mammography uses low kVp (about 26-30 kVp) and a molybdenum target precisely to magnify the tiny photoelectric differences between soft tissues; chest X-ray uses high kVp (about 110-125 kVp) to suppress rib contrast so the lungs can be seen clearly. Iodinated contrast agent (Z=53) and barium (Z=56) likewise exploit high Z.

- 具體數字 Numbers：光子能量由 30 keV 升到 60 keV，光電機率約跌至 1/8；
  軟組織在 70 keV 的 μ 約 0.19 cm⁻¹，皮質骨約 0.5-0.6 cm⁻¹，差約 3 倍。

  Specific numbers: as photon energy rises from 30 keV to 60 keV, the photoelectric probability falls to about 1/8; the μ of soft tissue at 70 keV is about 0.19 cm⁻¹ and that of cortical bone about 0.5-0.6 cm⁻¹, a difference of about 3-fold.


### 模型 3：回聲時間即深度 Echo Time Is Depth

- 學者 Scholar：Wild 1952 把脈衝超聲用於臨床成像；Kremkau 2006 系統化儀器原理。

  Scholar: Wild 1952 applied pulsed ultrasound to clinical imaging; Kremkau 2006 systematised the instrument principles.

- 機制 Mechanism：探頭發射微秒級短脈衝，假設聲速在軟組織恆定為 1540 m/s，
  回聲到達時間 t 換算成深度 d = ct/2，除以 2 是因為聲波來回走了兩次。
  回聲強度決定該像素的亮度，這就是 B-mode（brightness mode）。

  Mechanism: the probe emits a microsecond-scale short pulse and assumes the speed of sound in soft tissue is constant at 1540 m/s; the echo arrival time t is converted to depth d = ct/2, dividing by 2 because the sound wave travels the path twice, out and back. Echo intensity determines the brightness of that pixel, which is B-mode (brightness mode).

- BME 應用 Application：產科超聲量胎兒頭圍、腹部超聲找膽石、心臟超聲看瓣膜，
  全部建立在同一條時間換深度的假設上；聲速假設錯了，深度與大小就系統性地錯。

  BME application: obstetric ultrasound measuring fetal head circumference, abdominal ultrasound looking for gallstones, and cardiac ultrasound viewing the valves are all built on the same assumption converting time to depth; if the assumed speed of sound is wrong, depth and size are systematically wrong.

- 具體數字 Numbers：深度 10 cm 的界面，回聲時間約 130 μs；
  規則是每 1 cm 深度約 13 μs 來回時間，儀器每秒可發射數千個脈衝，
  所以超聲能做到 30-100 fps 的實時影像，CT 與 MRI 都做不到。

  Specific numbers: for an interface at a depth of 10 cm, the echo time is about 130 μs; the rule is about 13 μs of round-trip time per 1 cm of depth, and the instrument can emit several thousand pulses per second, so ultrasound can achieve real-time imaging at 30-100 fps, which neither CT nor MRI can do.


### 模型 4：阻抗不匹配才有回聲 Impedance Mismatch Makes the Echo

- 學者 Scholar：Rayleigh 1877 的聲學理論奠定阻抗概念；Kremkau 2006
  把它寫成臨床超聲的反射公式。

  Scholar: the acoustics theory of Rayleigh 1877 laid the foundation for the impedance concept; Kremkau 2006 wrote it into the reflection formulas of clinical ultrasound.

- 機制 Mechanism：聲波只在聲阻抗 Z = ρc 改變的界面反射。
  兩個軟組織之間 Z 差異小，反射弱，所以超聲看軟組織要靠散射與增益；
  組織與空氣的 Z 差約四千倍，幾乎全反射，所以探頭與皮膚之間必須塗耦合凝膠，
  把空氣趕走。沒有界面，就沒有影像。

  Mechanism: sound waves reflect only at interfaces where acoustic impedance Z = ρc changes. Between two soft tissues the difference in Z is small and reflection is weak, so ultrasound imaging of soft tissue relies on scattering and gain; the difference in Z between tissue and air is about four thousand-fold, giving almost total reflection, so coupling gel must be applied between probe and skin to drive the air away. With no interface, there is no image.

- BME 應用 Application：膽石、骨面、肺氣都是強反射體，後方常出現
  acoustic shadow（聲影）；囊腫內部是均勻液體、無界面，所以呈無回聲黑色，
  後方反而因衰減少而變亮，稱為 posterior enhancement（後方增強）。

  BME application: gallstones, bone surfaces and lung air are all strong reflectors, often with an acoustic shadow behind them; the interior of a cyst is uniform fluid with no interfaces, so it appears anechoic black, while behind it the image instead brightens because of reduced attenuation, called posterior enhancement.

- 具體數字 Numbers：軟組織 Z 約 1.63 MRayl，骨約 7.8 MRayl，
  界面反射強度約 43%；空氣 Z 約 0.0004 MRayl，與組織界面反射超過 99.9%。

  Specific numbers: soft tissue has Z of about 1.63 MRayl and bone about 7.8 MRayl, giving an interface reflected intensity of about 43%; air has Z of about 0.0004 MRayl, and reflection at an interface with tissue exceeds 99.9%.


### 模型 5：噪聲、解像度、劑量三方交換 Noise-Resolution-Dose Trade-off

- 學者 Scholar：Rose 1948 提出偵測性與訊噪比的關係；Bushberg 2012
  把它整理成現代影像質素框架；Prince 2014 用傅里葉方法量化 MTF。

  Scholar: Rose 1948 proposed the relationship between detectability and signal-to-noise ratio; Bushberg 2012 organised it into the modern image-quality framework; Prince 2014 used Fourier methods to quantify MTF.

- 機制 Mechanism：影像由有限數目的光子或聲脈衝構成，計數服從 Poisson 統計，
  噪聲相對大小約 1/√N。想提高解像度就要把像素切小，每像素分到的光子更少，
  噪聲更大；想壓低噪聲就要加劑量、加厚切層或平滑濾波，代價是解像度或劑量。

  Mechanism: an image is formed from a finite number of photons or acoustic pulses, the counting follows Poisson statistics, and the relative size of the noise is about 1/√N. To raise resolution the pixels must be cut smaller, each pixel receives fewer photons, and noise grows; to suppress noise one must add dose, thicken the slice or smooth-filter, at the cost of resolution or dose.

- BME 應用 Application：低劑量肺部 CT 篩查用約 1-2 mSv，標準胸部 CT 約 5-7 mSv，
  兩者的濾波與迭代重建設定完全不同；超聲提高頻率解像度變好，
  但衰減隨頻率上升，穿透深度變差，深部器官只能用低頻探頭。

  BME application: low-dose lung CT screening uses about 1-2 mSv while standard chest CT is about 5-7 mSv, and the filtering and iterative-reconstruction settings of the two are completely different; raising the ultrasound frequency improves resolution, but attenuation rises with frequency and penetration depth worsens, so deep organs can only use low-frequency probes.

- 具體數字 Numbers：劑量減半，噪聲約升 41%（√2 倍）；
  5 MHz 超聲波長約 0.31 mm，軸向解像度約 0.3-0.6 mm；
  15 MHz 波長約 0.10 mm，但有效穿透只剩約 3-4 cm。

  Specific numbers: halving the dose raises noise by about 41% (a factor of √2); 5 MHz ultrasound has a wavelength of about 0.31 mm and axial resolution of about 0.3-0.6 mm; 15 MHz has a wavelength of about 0.10 mm, but effective penetration is only about 3-4 cm.


```mermaid
mindmap
  root((Week 17 Imaging))
    X-ray
      Bremsstrahlung
      Photoelectric
      Compton
    CT
      Sinogram
      FBP
      Iterative
      HU scale
    Ultrasound
      Pulse echo
      Impedance
      Doppler
    Image quality
      MTF
      Noise
      Dose
```

## 3 個根本分歧

### 分歧 1：FBP 還是迭代與深度學習重建 FBP vs Iterative and AI Reconstruction

- 一方最強論據：FBP 是線性、可預測、速度快的解析解，Hounsfield 1973 以來
  的臨床經驗與 HU 定量都建基於它；影像質素的變化可追溯到濾波核，
  法規審批與跨院比較都容易。換了非線性重建，同一病灶的紋理與 HU
  可能隨劑量與周圍組織改變，定量可信度受質疑。

  One side's strongest argument: FBP is a linear, predictable and fast analytic solution, and the clinical experience and HU quantification since Hounsfield 1973 are built on it; changes in image quality can be traced to the filter kernel, making regulatory approval and cross-hospital comparison easy. With nonlinear reconstruction, the texture and HU of the same lesion may change with dose and surrounding tissue, casting doubt on quantitative trustworthiness.

- 另一方最強論據：FBP 假設理想幾何與單色射束，忽略了光子統計與系統模型；
  迭代重建把 Poisson 噪聲模型與探測器幾何寫進優化，同一劑量下噪聲可降
  30-60%，或同等質素下劑量可降約一半。深度學習重建再進一步，
  在低劑量下回復細節的速度接近即時。

  The other side's strongest argument: FBP assumes ideal geometry and a monochromatic beam and ignores photon statistics and the system model; iterative reconstruction writes the Poisson noise model and detector geometry into the optimisation, so at the same dose noise can fall by 30-60%, or at equivalent quality the dose can fall by about half. Deep-learning reconstruction goes further, restoring detail at low dose at near-real-time speed.

- 含意 Implication：爭論焦點已由「邊個靚啲」轉為「邊個可信啲」。
  未來標準很可能是混合式：AI 負責降噪，但保留可驗證的物理模型與
  HU 一致性測試，工程師要同時懂優化與驗證設計。

  Implication: the focus of the debate has shifted from which looks better to which is more trustworthy. The future standard is very likely hybrid: AI is responsible for noise reduction, but a verifiable physical model and HU consistency testing are retained, and engineers must understand both optimisation and validation design.


### 分歧 2：劑量要幾低才算夠 ALARA vs Diagnostic Yield

- 一方最強論據：輻射致癌風險採 linear no-threshold（線性無閾值）假設，
  劑量每降一點，群體風險就降一點，尤其兒童與重複掃描者。
  低劑量肺癌篩查試驗證明約 1.5 mSv 的 CT 已能降低死亡率，
  證明「夠用」可以遠低於傳統劑量。

  One side's strongest argument: radiation cancer risk adopts the linear no-threshold assumption, so every small reduction in dose reduces population risk a little, especially for children and people scanned repeatedly. Low-dose lung-cancer screening trials proved that CT at about 1.5 mSv already reduces mortality, showing that good enough can be far below the traditional dose.

- 另一方最強論據：劑量太低，噪聲淹沒低對比病灶，漏診的即時傷害
  遠大於輻射的統計風險；而且 LNT 模型在低劑量區的證據本身有爭議，
  把劑量壓到影像不可診斷，反而要重掃，總劑量更高。

  The other side's strongest argument: if the dose is too low, noise drowns low-contrast lesions, and the immediate harm of a missed diagnosis far exceeds the statistical risk of radiation; moreover, the evidence for the LNT model in the low-dose region is itself disputed, and pressing the dose down to where the image is non-diagnostic instead forces a rescan, giving a higher total dose.

- 含意 Implication：正確問題不是「最低劑量」，而是「每種檢查的
  diagnostic reference level（診斷參考水平）與適應症是否匹配」。
  BME 的工作是設計劑量調制、自動曝光控制與質素指標，讓劑量花在刀刃上。

  Implication: the right question is not the lowest dose, but whether the diagnostic reference level for each type of examination matches its indication. The work of BME is to design dose modulation, automatic exposure control and quality indicators so that dose is spent where it matters most.


### 分歧 3：超聲的價值在操作者還是機器 Operator Skill vs Automation

- 一方最強論據：超聲是實時、互動的檢查，操作者一邊掃一邊思考，
  探頭角度、壓力與切面選擇本身就是診斷的一部分；Kremkau 2006
  亦強調儀器設定與手法不可分割。自動化若取代判斷，會丟失動態資訊，
  例如可壓縮性、滑動徵象這些要靠手感與即時觀察的徵象。

  One side's strongest argument: ultrasound is a real-time, interactive examination in which the operator thinks while scanning, and probe angle, pressure and choice of section are themselves part of the diagnosis; Kremkau 2006 likewise emphasises that instrument settings and technique are inseparable. If automation replaced judgement, dynamic information would be lost, such as compressibility and the sliding sign, which rely on touch and real-time observation.

- 另一方最強論據：操作者依賴正是超聲最大的弱點，同一病人不同人掃
  結果可以差很遠，培訓成本高、偏遠地區無人會掃。
  AI 引導探頭定位、自動量度與 point-of-care ultrasound（床邊超聲）
  的普及，證明把專家技能編碼進機器能擴大可及性。

  The other side's strongest argument: operator dependence is precisely ultrasound's greatest weakness; the same patient scanned by different people can give very different results, training is costly, and in remote areas nobody can scan. AI-guided probe positioning, automatic measurement and the spread of point-of-care ultrasound prove that encoding expert skill into the machine can expand accessibility.

- 含意 Implication：分歧的出路是分工而非取代：機器負責定位、量度、
  質素控制，人負責臨床整合與異常判斷。設計自動化時要量度的是
  「新手加 AI 是否達到專家水平」，而不是 AI 單獨的準確率。

  Implication: the way out of this disagreement is division of labour rather than replacement: the machine is responsible for positioning, measurement and quality control, while the human is responsible for clinical integration and judging abnormalities. When designing automation, what should be measured is whether a novice plus AI reaches expert level, not the accuracy of AI alone.


## 10 個深度問題

1. 為甚麼 CT 能分辨 X 光分不開的軟組織？是探測器更靈敏，還是幾何與重建的功勞？

   Why can CT distinguish soft tissues that X-ray cannot separate? Is it because the detector is more sensitive, or because of geometry and reconstruction?

2. kVp 升高時影像對比下降、穿透上升，這條取捨在乳房攝影與胸部攝影
   為何選了相反方向？

   When kVp rises, image contrast falls and penetration rises; why did mammography and chest radiography choose opposite directions in this trade-off?

3. Beer-Lambert 定律假設單色射束，臨床多色射束為何會出現
   beam hardening（射束硬化）偽影，怎樣校正？

   The Beer-Lambert law assumes a monochromatic beam; why does a clinical polychromatic beam produce beam hardening artifacts, and how are they corrected?

4. HU 標度為何以水為 0、空氣為 −1000？同一組織的 HU 為何會隨 kVp 與掃描器改變？

   Why does the HU scale take water as 0 and air as −1000? Why does the HU of the same tissue change with kVp and scanner?

5. FBP 為何要先濾波才反投影？不濾波直接反投影的影像會變成甚麼樣？

   Why must FBP filter before back projection? What would an image from direct back projection without filtering look like?

6. 超聲探頭為何要塗凝膠？用反射公式量化空氣層造成的損失。

   Why must gel be applied to an ultrasound probe? Use the reflection formula to quantify the loss caused by an air layer.

7. 提高超聲頻率解像度變好但穿透變差，背後的衰減與波長關係如何量化？

   Raising the ultrasound frequency improves resolution but worsens penetration; how is the underlying relationship between attenuation and wavelength quantified?

8. Doppler 量血流時角度為何要控制在 60 度以內？角度誤差怎樣放大速度誤差？

   When measuring blood flow with Doppler, why must the angle be controlled within 60 degrees? How does angle error amplify velocity error?

9. MTF、噪聲與 DQE 三者如何共同決定一幅影像「看得見」細小低對比病灶？

   How do MTF, noise and DQE jointly determine whether an image can show a small, low-contrast lesion?

10. 同一個腹部症狀，何時選超聲、何時選 CT？用物理、風險、成本與速度逐項辯護。

   For the same abdominal symptoms, when should ultrasound be chosen and when CT? Defend the choice item by item using physics, risk, cost and speed.


## Deep Dive 1 — X 光產生與相互作用 X-ray Production and Interaction

X 光管是把電能轉成光子的低效率機器。陰極燈絲加熱釋放電子，
高壓 kVp 把電子加速撞向陽極靶，絕大部分動能變成熱，只有約 1% 變成 X 光，
所以陽極要旋轉散熱、管殼要浸油冷卻。電子被靶原子核的庫侖場減速時
發出 bremsstrahlung（韌致輻射），能量連續分佈，最高等於電子動能；
電子把內層軌道電子撞走後，外層電子填補空位，發出能量固定的
characteristic radiation（特徵輻射），鎢靶 K 線約 59 與 67 keV。

The X-ray tube is a low-efficiency machine that converts electrical energy into photons. The heated cathode filament releases electrons, and the high voltage kVp accelerates the electrons into the anode target; the great majority of the kinetic energy becomes heat and only about 1% becomes X-rays, so the anode must rotate to dissipate heat and the tube housing is immersed in oil for cooling. When electrons are decelerated by the Coulomb field of target nuclei they emit bremsstrahlung, with a continuous energy distribution whose maximum equals the electron kinetic energy; after an electron knocks out an inner-shell orbital electron, an outer electron fills the vacancy and emits characteristic radiation of fixed energy, with tungsten-target K lines at about 59 and 67 keV.

光子進入身體後，photoelectric effect（光電效應）把光子完全吸收，
機率約正比於 Z³/E³，是軟組織與骨、造影劑與組織之間對比的主要來源；
Compton scattering（康普頓散射）把光子打偏方向並帶走部分能量，
機率主要取決於電子密度、隨能量緩慢下降，散射光子到達探測器只會
降低對比、增加霧化。能量太低，光子全被吸收、劑量高而影像無訊號；
能量太高，幾乎全部穿過、對比消失。臨床 kVp 的選擇就是在這兩端之間找窗口。

After photons enter the body, the photoelectric effect absorbs the photon completely, with probability roughly proportional to Z³/E³, and is the main source of contrast between soft tissue and bone and between contrast agent and tissue; Compton scattering deflects the photon and carries away part of its energy, with probability depending mainly on electron density and falling slowly with energy, and scattered photons reaching the detector only reduce contrast and increase fogging. If the energy is too low, the photons are all absorbed, the dose is high and the image has no signal; if the energy is too high, almost all pass through and contrast disappears. The clinical choice of kVp is a search for a window between these two extremes.

最高光子能量由管電壓決定，稱為 Duane-Hunt law：

The maximum photon energy is determined by the tube voltage and is known as the Duane-Hunt law:

$$E_{max} = e \cdot kVp$$

其中 e 是電子電荷，kVp 是峰值管電壓（kV），E_max 以 keV 計數值相等。
例：80 kVp 時最高光子能量 80 keV，最短波長 λ_min = 1.24/80 nm ≈ 0.0155 nm；
但連續譜的平均能量只有約 1/3 至 1/2，即約 30-40 keV，
所以講「80 kVp 射束」不等於「80 keV 光子」，這是初學者最常見的誤解。

Here e is the electron charge, kVp is the peak tube voltage (kV), and E_max expressed in keV has the same numerical value. Example: at 80 kVp the maximum photon energy is 80 keV and the shortest wavelength is λ_min = 1.24/80 nm ≈ 0.0155 nm; but the mean energy of the continuous spectrum is only about 1/3 to 1/2 of that, roughly 30-40 keV, so speaking of an 80 kVp beam is not the same as 80 keV photons — the most common misunderstanding among beginners.

真實案例：乳房攝影用約 26-30 kVp 加鉬或銠靶，特徵輻射約 17-20 keV，
正好落在脂肪與腺體光電差異最大的能量區；若改用胸部攝影的 120 kVp，
微鈣化點與腫瘤邊緣的對比會幾乎消失。同一物理，相反設定，服務相反任務。

Real case: mammography uses about 26-30 kVp with a molybdenum or rhodium target, giving characteristic radiation of about 17-20 keV, which falls exactly in the energy region where the photoelectric difference between fat and glandular tissue is greatest; if the 120 kVp of chest radiography were used instead, the contrast of microcalcifications and tumour margins would almost disappear. The same physics, with opposite settings, serves opposite tasks.

```mermaid
flowchart TD
  A[Electron accelerated] --> B[Hits anode target]
  B --> C[Bremsstrahlung spectrum]
  B --> D[Characteristic lines]
  B --> E[Heat about 99 percent]
  C --> F[Beam filtration]
  D --> F
  F --> G[Patient interaction]
  G --> H[Photoelectric absorption]
  G --> I[Compton scatter]
  G --> J[Transmission to detector]
```

## Deep Dive 2 — 衰減定律與 HU 標度 Attenuation Law and Hounsfield Units

單色射束穿過均勻物料，強度按指數衰減，這是 Lambert-Beer law：

When a monochromatic beam passes through a uniform material, its intensity attenuates exponentially; this is the Lambert-Beer law:

$$I = I_0 e^{-\mu x}$$

其中 I_0 是入射強度，I 是穿透強度，μ 是 linear attenuation coefficient
（線性衰減系數，cm⁻¹），x 是路徑長度（cm）。推導來自一個簡單假設：
每一薄層 dx 移除固定比例 μ dx 的光子，即 dI/I = −μ dx，積分即得指數式。
半值層 HVL = ln2/μ，是把強度減半的厚度，臨床用來描述 beam quality。

Here I_0 is the incident intensity, I is the transmitted intensity, μ is the linear attenuation coefficient (cm⁻¹), and x is the path length (cm). The derivation comes from a simple assumption: each thin layer dx removes a fixed proportion μ dx of the photons, that is, dI/I = −μ dx, and integrating gives the exponential form. The half-value layer HVL = ln2/μ is the thickness that halves the intensity, and clinically it is used to describe beam quality.

數值例：70 keV 光子在水中 μ ≈ 0.19 cm⁻¹，穿過 10 cm 腹部組織，
I/I_0 = e^(−1.9) ≈ 0.15，即只有約 15% 光子到達探測器；
若路徑中有 2 cm 皮質骨（μ ≈ 0.55 cm⁻¹）代替組織，
指數變成 −(0.19×8 + 0.55×2) = −2.62，穿透跌至約 7.3%，
骨影因此明顯變暗（在傳統顯示下變白）。

Numerical example: for 70 keV photons in water, μ ≈ 0.19 cm⁻¹; passing through 10 cm of abdominal tissue, I/I_0 = e^(−1.9) ≈ 0.15, so only about 15% of the photons reach the detector. If 2 cm of cortical bone (μ ≈ 0.55 cm⁻¹) replaces tissue in the path, the exponent becomes −(0.19×8 + 0.55×2) = −2.62 and transmission falls to about 7.3%, so the bone shadow becomes markedly darker (white under conventional display).

CT 把每個 voxel 的 μ 換算成 Hounsfield unit：

CT converts the μ of each voxel into a Hounsfield unit:

$$HU = 1000 \times \frac{\mu - \mu_{water}}{\mu_{water}}$$

水定義為 0 HU，空氣 μ≈0 所以約 −1000 HU，脂肪 μ 略低於水，約 −50 至 −100 HU，
軟組織約 +20 至 +60 HU，皮質骨可達 +1000 HU 以上。
數值例：某組織 μ = 0.21 cm⁻¹，μ_water = 0.19 cm⁻¹，
HU = 1000×(0.02/0.19) ≈ +105，屬增強後組織或鈣化範圍，讀片時要結合形態判斷。

Water is defined as 0 HU; air has μ≈0 and so is about −1000 HU; fat has μ slightly below water, about −50 to −100 HU; soft tissue is about +20 to +60 HU; and cortical bone can reach above +1000 HU. Numerical example: a tissue with μ = 0.21 cm⁻¹ and μ_water = 0.19 cm⁻¹ gives HU = 1000×(0.02/0.19) ≈ +105, in the range of enhanced tissue or calcification, and image reading must combine this with morphology to judge.

真實案例：急性腦出血在 CT 上約 +60 至 +80 HU，明顯高於腦實質約 +30 至 +40 HU，
所以不用造影劑也看得見；腦梗塞早期只差幾 HU，要靠窄窗寬 window width
把灰階拉開。窗寬窗位不是美術設定，而是把 HU 數值映射到人眼可分辨範圍的工程決定。

Real case: acute cerebral haemorrhage is about +60 to +80 HU on CT, clearly higher than brain parenchyma at about +30 to +40 HU, so it can be seen without contrast agent; early cerebral infarction differs by only a few HU and requires a narrow window width to stretch the grey levels apart. Window width and level are not artistic settings but an engineering decision that maps HU values into a range the human eye can distinguish.

```mermaid
graph LR
  A[Incident beam I0] --> B[Layer 1 tissue]
  B --> C[Layer 2 bone]
  C --> D[Layer 3 tissue]
  D --> E[Detector signal I]
  E --> F[Log transform]
  F --> G[Line integral of mu]
```

## Deep Dive 3 — CT 重建：由投影到影像 CT Reconstruction

CT 的數學核心是 Radon 1917 的變換：每個投影值 p(θ, s) 是衰減系數
沿一條直線的積分，θ 是投影角度，s 是探測器位置。把所有角度的投影
排成圖就是 sinogram（正弦圖），一個點在 sinogram 中描出一條正弦曲線，
這正是名稱的由來。重建就是反解這個積分方程，求每個 voxel 的 μ。

The mathematical core of CT is the transform of Radon 1917: each projection value p(θ, s) is the integral of the attenuation coefficient along a straight line, where θ is the projection angle and s is the detector position. Arranging the projections from all angles into a picture gives the sinogram; a point traces out a sinusoidal curve in the sinogram, which is exactly the origin of the name. Reconstruction is the inverse solution of this integral equation, finding the μ of each voxel.

$$p(\theta, s) = \int_{L(\theta,s)} \mu(x, y) \, dl$$

其中 L(θ, s) 是角度 θ、偏移 s 的射線路徑，dl 是沿路徑的長度元。
對 p 取 log 變換後，探測器訊號正好變成這個線積分，
所以 log 步驟不是數學裝飾，而是把指數衰減線性化的關鍵。

Here L(θ, s) is the ray path at angle θ with offset s, and dl is the length element along the path. After taking the log transform of p, the detector signal becomes exactly this line integral, so the log step is not mathematical decoration but the key to linearising exponential attenuation.

Filtered back projection（FBP）分兩步：先用 ramp filter（斜坡濾波器）
在頻域把每個投影的高頻放大，補償反投影造成的 1/r 模糊；
再把濾波後的投影沿原路徑「塗」回影像平面，所有角度疊加即得重建圖。
Fourier slice theorem 說明為何可行：投影的一維傅里葉變換，
等於物體二維傅里葉變換沿同方向的一條切片，收齊所有角度即填滿頻域。
Iterative reconstruction 則反覆猜測影像、模擬投影、與實測比較、修正誤差，
並加入噪聲模型與正則化，代價是運算量大得多。

Filtered back projection (FBP) has two steps: first, a ramp filter amplifies the high frequencies of each projection in the frequency domain, compensating for the 1/r blurring caused by back projection; then the filtered projections are smeared back along their original paths onto the image plane, and summing all angles gives the reconstructed image. The Fourier slice theorem explains why this works: the one-dimensional Fourier transform of a projection equals one slice, along the same direction, of the two-dimensional Fourier transform of the object, so collecting all angles fills the frequency domain. Iterative reconstruction, by contrast, repeatedly guesses an image, simulates projections, compares them with the measurements and corrects the error, incorporating a noise model and regularisation, at the cost of far greater computation.

真實案例：金屬植入物如髖關節假體造成 streak artifact（條紋偽影），
因為金屬把光子幾乎全吸收，投影數據缺失且射束硬化嚴重，
FBP 把誤差塗成放射狀條紋；metal artifact reduction 演算法
先分割金屬、插值補回投影，再重建，條紋明顯減少。
理解偽影的來源，才分得清病灶與假象。

Real case: metal implants such as hip prostheses cause streak artifacts, because metal absorbs almost all the photons, the projection data are missing and beam hardening is severe, so FBP smears the error into radial streaks; metal artifact reduction algorithms first segment the metal, interpolate to fill in the projections, and then reconstruct, markedly reducing the streaks. Only by understanding the source of an artifact can one distinguish a lesion from a false appearance.

```mermaid
sequenceDiagram
  participant Tube as Xray tube
  participant Patient as Patient
  participant Detector as Detector array
  participant Recon as Reconstruction
  Tube->>Patient: Rotating fan beam
  Patient->>Detector: Attenuated photons
  Detector->>Recon: Projection data
  Recon->>Recon: Log transform
  Recon->>Recon: Ramp filter
  Recon->>Recon: Back projection
  Recon-->>Detector: HU image ready
```

## Deep Dive 4 — 超聲物理與聲阻抗 Ultrasound Physics and Impedance

超聲是頻率高於 20 kHz 的機械波，診斷用約 2-15 MHz。
壓電晶體 piezoelectric crystal 把電壓脈衝變成聲脈衝，
亦把回聲變回電訊號，同一元件兼任發射與接收。聲速在軟組織
約定為 1540 m/s，波長 λ = c/f 決定解像度的下限：
頻率越高波長越短、解像度越好，但衰減約隨頻率線性上升，
軟組織衰減約 0.5 dB/cm/MHz，來回路徑要計兩次。

Ultrasound is a mechanical wave with frequency above 20 kHz, and diagnostic use is about 2-15 MHz. A piezoelectric crystal converts a voltage pulse into an acoustic pulse and also converts echoes back into electrical signals, so the same element serves for both transmission and reception. The speed of sound in soft tissue is conventionally taken as 1540 m/s, and the wavelength λ = c/f determines the lower limit of resolution: the higher the frequency, the shorter the wavelength and the better the resolution, but attenuation rises roughly linearly with frequency, with soft-tissue attenuation about 0.5 dB/cm/MHz, and the round-trip path must be counted twice.

界面反射由聲阻抗決定。聲阻抗 Z = ρc，垂直入射時
反射強度系數為：

Interface reflection is determined by acoustic impedance. Acoustic impedance Z = ρc, and at normal incidence the reflected intensity coefficient is:

$$R = \left(\frac{Z_2 - Z_1}{Z_2 + Z_1}\right)^2$$

其中 Z_1、Z_2 是界面兩側的聲阻抗（MRayl），R 是反射能量比例，
透射比例約 1−R（忽略吸收）。數值例：軟組織 Z_1 = 1.63 MRayl，
骨 Z_2 = 7.8 MRayl，R = (6.17/9.43)² ≈ 0.43，即 43% 能量被反射，
骨後方因此幾乎無訊號，形成聲影；脂肪與肌肉之間 Z 差異小，
R 只有約 1%，大部分能量穿過去繼續成像，超聲看軟組織靠的正是這種弱反射。

Here Z_1 and Z_2 are the acoustic impedances on the two sides of the interface (MRayl), R is the proportion of reflected energy, and the transmitted proportion is about 1−R (ignoring absorption). Numerical example: soft tissue Z_1 = 1.63 MRayl and bone Z_2 = 7.8 MRayl, so R = (6.17/9.43)² ≈ 0.43, meaning 43% of the energy is reflected; there is therefore almost no signal behind bone, forming an acoustic shadow. Between fat and muscle the difference in Z is small and R is only about 1%, so most of the energy passes through and continues imaging; ultrasound imaging of soft tissue relies precisely on such weak reflections.

真實案例：肺部充滿空氣，組織與空氣界面反射超過 99.9%，
傳統觀念認為超聲看不了肺；但床邊超聲利用胸膜線與 B-lines 等偽影
診斷肺水腫與氣胸，把「偽影」變成診斷訊號，這是理解物理後反用物理的典範。
相反，膽囊內的膽石強反射加後方聲影，是腹部超聲最經典的陽性徵象。

Real case: the lungs are full of air and reflection at the tissue-air interface exceeds 99.9%, so the traditional view held that ultrasound cannot examine the lungs; but bedside ultrasound uses artifacts such as the pleural line and B-lines to diagnose pulmonary oedema and pneumothorax, turning artifacts into diagnostic signals — a model of understanding the physics and then using it in reverse. Conversely, a gallstone inside the gallbladder, with strong reflection and a posterior acoustic shadow, is the most classic positive sign in abdominal ultrasound.

```mermaid
flowchart LR
  A[Transducer pulse] --> B[Coupling gel]
  B --> C[Skin and fat]
  C --> D[Organ boundary]
  D --> E[Weak echo to probe]
  D --> F[Transmitted deeper]
  F --> G[Stone strong echo]
  G --> H[Acoustic shadow]
```

## Deep Dive 5 — 多普勒與影像質素 Doppler and Image Quality

運動的反射體如紅血球會改變回聲頻率，Doppler equation 為：

A moving reflector such as a red blood cell changes the echo frequency, and the Doppler equation is:

$$f_d = \frac{2 f_0 v \cos\theta}{c}$$

其中 f_d 是頻移（Hz），f_0 是發射頻率，v 是血流速度，
θ 是聲束與血流方向的夾角，c = 1540 m/s。因數 2 來自雙程效應：
血球先以運動接收者身份令頻率改變，再以運動聲源身份反射，
兩次效應疊加。朝向探頭的血流頻移為正，遠離為負，
彩色多普勒用紅藍表示方向而非動脈靜脈，這是常見誤解。

Here f_d is the frequency shift (Hz), f_0 is the transmitted frequency, v is the blood-flow velocity, θ is the angle between the sound beam and the direction of blood flow, and c = 1540 m/s. The factor 2 comes from the double-pass effect: the red blood cell first changes the frequency in its capacity as a moving receiver, then reflects it in its capacity as a moving sound source, and the two effects add together. Blood flow towards the probe gives a positive frequency shift and flow away gives a negative one; colour Doppler uses red and blue to indicate direction rather than artery versus vein, which is a common misunderstanding.

數值例：f_0 = 5 MHz，v = 0.5 m/s，θ = 60°（cosθ = 0.5），
f_d = 2×5×10⁶×0.5×0.5/1540 ≈ 1623 Hz，落在人耳可聽範圍，
所以 Doppler 儀器可以把頻移直接播成聲音，操作者聽聲也能判斷血流。
若 θ 接近 90°，cosθ 趨近 0，再快的血流也量不到，這是角度校正的物理根源。

Numerical example: f_0 = 5 MHz, v = 0.5 m/s, θ = 60° (cosθ = 0.5), so f_d = 2×5×10⁶×0.5×0.5/1540 ≈ 1623 Hz, which falls within the audible range of the human ear, so a Doppler instrument can play the frequency shift directly as sound and the operator can judge blood flow by listening. If θ approaches 90°, cosθ tends to 0 and even the fastest blood flow cannot be measured; this is the physical root of angle correction.

影像質素方面，spatial resolution 由 PSF（點擴散函數）寬度或 MTF 描述：
MTF 是系統輸出對比與輸入對比之比隨空間頻率的函數，MTF 跌到 0.1 的頻率
常作解像度指標。Contrast resolution 則受噪聲限制，
Rose 1948 的準則指出，病灶要被可靠偵測，訊噪比需約 5 以上。
DQE（detective quantum efficiency）把兩者合併，描述探測器
把入射光子資訊轉成影像訊號的效率，理想值為 1，現代平板探測器約 0.5-0.7。

In terms of image quality, spatial resolution is described by the width of the PSF (point spread function) or by MTF: MTF is the ratio of system output contrast to input contrast as a function of spatial frequency, and the frequency at which MTF falls to 0.1 is often used as a resolution index. Contrast resolution, in turn, is limited by noise, and the criterion of Rose 1948 states that for a lesion to be reliably detected, the signal-to-noise ratio needs to be about 5 or above. DQE (detective quantum efficiency) combines the two, describing the efficiency with which a detector converts incident-photon information into image signal; the ideal value is 1, and modern flat-panel detectors are about 0.5-0.7.

真實案例：頸動脈狹窄的超聲診斷用峰值收縮速度分級，
速度超過約 2.3 m/s 提示重度狹窄；但角度校正若由 60° 誤設為 70°，
cos 值由 0.5 變 0.34，計算速度會高估約 47%，足以把中度誤判為重度。
量度技術本身就是診斷準確度的一部分，工程與臨床在此不可分割。

Real case: ultrasound diagnosis of carotid stenosis grades it by peak systolic velocity, and a velocity above about 2.3 m/s suggests severe stenosis; but if angle correction is mistakenly set from 60° to 70°, the cos value changes from 0.5 to 0.34 and the calculated velocity is overestimated by about 47%, enough to misjudge moderate stenosis as severe. Measurement technique itself is part of diagnostic accuracy, and engineering and clinical practice are inseparable here.

```mermaid
stateDiagram-v2
  [*] --> Bmode
  Bmode --> ColorDoppler: Flow suspected
  ColorDoppler --> SpectralDoppler: Measure velocity
  SpectralDoppler --> AngleCorrection: Align cursor
  AngleCorrection --> Diagnosis: Peak velocity
  Diagnosis --> Bmode: Next vessel
```

## 詳解 1 — CT 為何分辨到軟組織

普通 X 光把三維壓成二維，軟組織之間 μ 只差百分之幾，
又被骨與其他組織的影子疊加，對比被淹沒。CT 的功勞主要是幾何與重建：
多角度投影反解出每個 voxel 的 μ，消除疊加；探測器動態範圍與
HU 標度把百分之幾的 μ 差異量化成可分辨的灰階，再用窄窗寬顯示。
量化例：腦灰質與白質 μ 相差約 0.5%，HU 差約 5-10，
在窗寬 80 的腦窗下佔灰階範圍約 6-12%，人眼可分辨；
在胸部 X 光上同樣的差異被肋骨投影完全蓋過。
所以答案是：靈敏度有幫助，但決定性的是斷層幾何加定量重建。

Ordinary X-ray compresses three dimensions into two; μ differs between soft tissues by only a few percent, and the shadows of bone and other tissues are superimposed, so contrast is drowned out. The credit for CT belongs mainly to geometry and reconstruction: multi-angle projections solve inversely for the μ of each voxel, eliminating superposition; the detector dynamic range and the HU scale quantify μ differences of a few percent into distinguishable grey levels, which are then displayed with a narrow window width. Quantitative example: grey matter and white matter in the brain differ in μ by about 0.5%, an HU difference of about 5-10, which under a brain window of width 80 occupies about 6-12% of the grey-scale range and is distinguishable by the human eye; on a chest X-ray the same difference is completely covered by the projection of the ribs. So the answer is: sensitivity helps, but the decisive factors are tomographic geometry plus quantitative reconstruction.

## 詳解 2 — kVp 取捨的相反選擇

kVp 升高，光子平均能量上升，光電效應機率按 1/E³ 急跌，
組織間對比下降，但穿透上升、所需 mAs 下降、劑量效率改善。
乳房攝影的任務是分辨脂肪、腺體與微鈣化，組織本身薄、對比天生低，
必須用低 kVp（26-30）保住光電對比，代價是劑量效率低，
靠壓迫乳房減薄路徑補償。胸部攝影任務相反：肺是空氣、對比天生高，
敵人是肋骨遮擋與心臟後方盲區，所以用高 kVp（110-125）
壓低骨對比、提高穿透。選擇方向由「對比是否稀缺」決定，
這是所有影像參數設定的通用原則。

As kVp rises, the mean photon energy rises, the photoelectric probability falls steeply as 1/E³, contrast between tissues falls, but penetration rises, the required mAs falls, and dose efficiency improves. The task of mammography is to distinguish fat, glandular tissue and microcalcifications; the tissue itself is thin and the contrast is inherently low, so low kVp (26-30) must be used to preserve photoelectric contrast, at the cost of low dose efficiency, compensated by compressing the breast to thin the path. The task of chest radiography is the opposite: the lung is air and the contrast is inherently high, and the enemies are rib obscuration and the blind area behind the heart, so high kVp (110-125) is used to suppress bone contrast and increase penetration. The direction of choice is determined by whether contrast is scarce, which is a general principle for setting all imaging parameters.

## 詳解 3 — 射束硬化與校正

臨床射束是多色譜，低能光子先被吸收，穿過身體後平均能量上升，
稱為 beam hardening。Beer-Lambert 的單色假設失效後，
同一物料的表觀 μ 隨路徑長度改變：穿過頭顱中心的射線路徑長、硬化多，
重建出的中心 HU 偏低，出現 cupping artifact（杯狀偽影）；
岩骨之間出現暗帶，則是硬化加光子饑餓的結果。
校正方法包括：加銅或鋁濾片預先移除低能光子；
用已知物料做校準曲線作 polynomial correction；
雙能量 CT 用兩個能譜分解物料，從根本上消除硬化。
考試答法要點：先講多色譜，再講低能先吸收，最後講表觀 μ 不再是常數。

The clinical beam is polychromatic, and low-energy photons are absorbed first, so after passing through the body the mean energy rises; this is called beam hardening. Once the monochromatic assumption of Beer-Lambert fails, the apparent μ of the same material changes with path length: rays passing through the centre of the skull travel a long path and harden more, so the reconstructed central HU is too low and a cupping artifact appears; the dark band between the petrous bones is the result of hardening plus photon starvation. Correction methods include adding copper or aluminium filters to remove low-energy photons in advance, using known materials to build a calibration curve for polynomial correction, and using dual-energy CT with two spectra to decompose materials and eliminate hardening at its root. Key points for an examination answer: first discuss the polychromatic spectrum, then the preferential absorption of low energies, and finally that the apparent μ is no longer constant.

## 詳解 4 — HU 標度與其變動

HU 以水為 0、空氣為 −1000，是為了讓數值跨掃描器、跨病人可比，
並把 μ 的相對差異放大 1000 倍方便讀數。脂肪約 −80 HU、
血液約 +40 HU、鈣化約 +400 HU 以上，這些範圍是臨床速查表。
但 HU 不是物料常數：μ 本身隨光子能量改變，kVp 不同，
碘的 HU 變化尤其大，因為碘的 K 邊緣在 33.2 keV，
低 kVp 時光電吸收暴增，造影增強更明顯，雙能量與低 kVp 掃描
正是利用這一點減造影劑用量。掃描器校準漂移、射束硬化與部分容積效應
亦會令同一組織 HU 差幾至幾十。結論：HU 是標準化標度，不是絕對真理，
定量研究必須報告 kVp 與重建設定。

HU takes water as 0 and air as −1000 so that values are comparable across scanners and across patients, and so that the relative differences in μ are magnified 1000-fold for convenient reading. Fat is about −80 HU, blood about +40 HU, and calcification about +400 HU or above; these ranges form a clinical quick-reference table. But HU is not a material constant: μ itself changes with photon energy, and at different kVp the HU of iodine changes especially greatly, because iodine's K edge is at 33.2 keV; at low kVp photoelectric absorption surges and contrast enhancement becomes more obvious, and dual-energy and low-kVp scanning exploit exactly this to reduce the amount of contrast agent. Scanner calibration drift, beam hardening and the partial-volume effect can also make the HU of the same tissue differ by a few to a few tens. Conclusion: HU is a standardised scale, not absolute truth, and quantitative studies must report the kVp and reconstruction settings.

## 詳解 5 — 為何要濾波才反投影

直接反投影把每個投影值沿射線塗回平面，一個點的能量會攤成
1/r 衰減的模糊光暈，所有角度疊加後影像嚴重模糊、邊緣消失。
數學上，反投影相當於在頻域乘上 1/|f| 的低通權重，
低頻被過度放大。Ramp filter 在頻域乘上 |f|，
正好抵消這個 1/|f|，回復各頻率的正確權重。
但 ramp filter 同時放大高頻噪聲，所以臨床用 apodized filter
如 Shepp-Logan 或 Hann 窗口，在解像度與噪聲之間取捨：
骨演算法用銳利核、解像度高但噪聲大；軟組織演算法用平滑核、
噪聲低但邊緣鈍。濾波核的選擇就是模型 5 的三方交換在 CT 的具體化。

Direct back projection smears each projection value back along its ray onto the plane, so the energy of a point spreads into a blurred halo decaying as 1/r; after summing all angles the image is severely blurred and edges disappear. Mathematically, back projection amounts to multiplying in the frequency domain by a 1/|f| low-pass weighting, so low frequencies are excessively amplified. The ramp filter multiplies by |f| in the frequency domain, exactly cancelling this 1/|f| and restoring the correct weighting at each frequency. But the ramp filter also amplifies high-frequency noise, so clinically an apodized filter such as a Shepp-Logan or Hann window is used to trade off resolution against noise: bone algorithms use a sharp kernel with high resolution but large noise, while soft-tissue algorithms use a smooth kernel with low noise but blunt edges. The choice of filter kernel is the concrete form, in CT, of the three-way trade-off in Model 5.

## 詳解 6 — 凝膠的量化理由

空氣 Z ≈ 0.0004 MRayl，軟組織 Z ≈ 1.63 MRayl，
反射系數 R = ((1.63−0.0004)/(1.63+0.0004))² ≈ 0.999，
即超過 99.9% 能量在皮膚表面被反射，進入身體的不足 0.1%，
回聲還要再穿一次空氣層，總損失超過 60 dB，影像只剩噪聲。
耦合凝膠的 Z 接近水與軟組織，把界面反射降至百分之幾，
能量順利進出。探頭面與皮膚之間的微小氣泡亦會造成局部聲影，
所以掃描時要推走氣泡、補足凝膠。這條計算說明：
超聲的「接觸」不是衛生或舒適問題，而是聲學匹配問題，
與光學鍍膜、電路阻抗匹配是同一工程思想。

Air has Z ≈ 0.0004 MRayl and soft tissue Z ≈ 1.63 MRayl, so the reflection coefficient R = ((1.63−0.0004)/(1.63+0.0004))² ≈ 0.999, meaning that more than 99.9% of the energy is reflected at the skin surface and less than 0.1% enters the body; the echo must cross the air layer again, so the total loss exceeds 60 dB and only noise remains in the image. Coupling gel has a Z close to that of water and soft tissue, reducing interface reflection to a few percent so that energy passes in and out smoothly. Tiny air bubbles between the probe face and the skin also cause local acoustic shadows, so during scanning the bubbles must be pushed away and enough gel applied. This calculation shows that contact in ultrasound is not a matter of hygiene or comfort but of acoustic matching, the same engineering idea as optical coatings and electrical impedance matching.

## 詳解 7 — 頻率、波長與衰減的量化

波長 λ = c/f：3 MHz 時 λ ≈ 0.51 mm，5 MHz 約 0.31 mm，
10 MHz 約 0.15 mm，軸向解像度約為脈衝長度一半，
約 2-3 個波長，所以高頻能分辨更細的結構。
衰減方面，軟組織約 0.5 dB/cm/MHz，深度 10 cm 來回 20 cm：
3 MHz 總衰減約 30 dB，10 MHz 約 100 dB，超出儀器動態範圍，
深部訊號消失。實務規則：腹部深部器官用 2-5 MHz 曲陣探頭，
甲狀腺、乳房等淺表器官用 7-15 MHz 線陣探頭，
血管與心臟按深度在 2-8 MHz 之間選。先問深度，再選頻率，
順序不可倒轉，這是超聲儀器設計與臨床操作共同的結論。

Wavelength λ = c/f: at 3 MHz, λ ≈ 0.51 mm; at 5 MHz about 0.31 mm; at 10 MHz about 0.15 mm. Axial resolution is about half the pulse length, roughly 2-3 wavelengths, so higher frequencies can resolve finer structures. For attenuation, soft tissue is about 0.5 dB/cm/MHz; at a depth of 10 cm the round trip is 20 cm: total attenuation at 3 MHz is about 30 dB, and at 10 MHz about 100 dB, exceeding the dynamic range of the instrument so that deep signals disappear. Practical rule: use a 2-5 MHz curved-array probe for deep abdominal organs, a 7-15 MHz linear-array probe for superficial organs such as the thyroid and breast, and choose between 2-8 MHz for vessels and the heart according to depth. Ask about depth first, then choose the frequency; the order cannot be reversed, and this is the shared conclusion of ultrasound instrument design and clinical operation.

## 詳解 8 — Doppler 角度誤差放大

由 v = f_d c/(2 f_0 cosθ)，速度與 1/cosθ 成正比，
對 θ 求微分得相對誤差 dv/v = tanθ · dθ（dθ 以弧度計）。
θ = 60° 時 tanθ = 1.73，角度誤差 5°（0.087 rad）造成速度誤差約 15%；
θ = 80° 時 tanθ = 5.67，同樣 5° 誤差造成約 49% 速度誤差，
足以改變狹窄分級。所以指引要求角度控制在 60 度以內，
並用角度校正游標對準血流方向；角度太大時寧可換聲窗、換探頭位置，
也不要硬量。彩色多普勒先顯示血流方向，正是為了幫操作者選好角度，
再切換到頻譜多普勒量速度，流程本身內嵌了誤差控制。

From v = f_d c/(2 f_0 cosθ), velocity is proportional to 1/cosθ, and differentiating with respect to θ gives the relative error dv/v = tanθ · dθ (with dθ in radians). At θ = 60°, tanθ = 1.73, so an angle error of 5° (0.087 rad) causes a velocity error of about 15%; at θ = 80°, tanθ = 5.67, and the same 5° error causes a velocity error of about 49%, enough to change the stenosis grade. Guidelines therefore require the angle to be controlled within 60 degrees, with the angle-correction cursor aligned to the direction of blood flow; if the angle is too large, it is better to change the acoustic window or probe position than to force a measurement. Colour Doppler first displays the direction of blood flow precisely to help the operator choose a good angle before switching to spectral Doppler to measure velocity, so error control is built into the workflow itself.

## 詳解 9 — MTF、噪聲與 DQE 如何共同決定可見度

看得見一個細小低對比病灶，需要三件事同時成立：
系統把病灶的空間頻率傳過去（MTF 不能太低）、
病灶對比高於噪聲（Rose 準則訊噪比約 ≥5）、
探測器沒有浪費入射光子的資訊（DQE 高）。
MTF 高但噪聲大，影像銳利卻滿是雪花，細病灶被噪聲淹沒；
噪聲低但 MTF 差，影像平滑卻把病灶抹掉。
DQE 把兩者合成單一效率指標：DQE 低的系統要用更高劑量
才能達到同等偵測性。現代平板探測器 DQE 約 0.5-0.7，
舊式影像增強器低得多，這是數碼放射取代傳統系統的量化理由，
亦是採購與驗收測試時要量度的核心參數。

Seeing a small, low-contrast lesion requires three things to hold at once: the system must transmit the lesion's spatial frequencies (MTF must not be too low), the lesion contrast must be higher than the noise (the Rose criterion, signal-to-noise ratio about ≥5), and the detector must not waste the information in the incident photons (high DQE). With high MTF but large noise, the image is sharp yet full of snow, and small lesions are drowned by noise; with low noise but poor MTF, the image is smooth yet the lesion is wiped away. DQE combines the two into a single efficiency index: a system with low DQE needs a higher dose to achieve the same detectability. Modern flat-panel detectors have a DQE of about 0.5-0.7, whereas older image intensifiers are much lower; this is the quantitative reason digital radiography replaced conventional systems, and it is also the core parameter to measure in procurement and acceptance testing.

## 詳解 10 — 超聲與 CT 的選擇辯護

以急性腹痛為例逐項比較。物理：超聲看膽石、膽囊壁、游離液體極佳，
但腸氣遮擋胰腺與腸道，肥胖病人穿透差；CT 全腹一覽無遺，
對腸穿孔、缺血、腫瘤分期可靠。風險：超聲無電離輻射，
孕婦與兒童首選，可重複做；CT 腹部約 8-10 mSv，
年輕病人要慎重。速度與成本：超聲床邊即做、儀器便宜，
但依賴操作者、夜間未必有人；CT 掃描數秒、結果客觀，
但要搬運病人、可能要用碘造影劑，腎功能差者有風險。
辯護結論：疑膽道或婦科問題先超聲；疑穿孔、創傷或超聲無結論時用 CT；
選擇理由要寫進報告，因為影像檢查的適應症本身就是醫療決策的一部分。

Taking acute abdominal pain as an example, compare them item by item. Physics: ultrasound is excellent for gallstones, the gallbladder wall and free fluid, but bowel gas obscures the pancreas and intestines, and penetration is poor in obese patients; CT gives an unobstructed view of the whole abdomen and is reliable for bowel perforation, ischaemia and tumour staging. Risk: ultrasound involves no ionising radiation, is the first choice for pregnant women and children, and can be repeated; abdominal CT is about 8-10 mSv, so caution is needed in young patients. Speed and cost: ultrasound can be done at the bedside and the equipment is inexpensive, but it depends on the operator and someone may not be available at night; CT scanning takes a few seconds and the result is objective, but the patient must be transported, iodinated contrast may be needed, and there is risk for those with poor renal function. Defence conclusion: if a biliary or gynaecological problem is suspected, use ultrasound first; if perforation or trauma is suspected, or ultrasound is inconclusive, use CT; the reasons for the choice should be written into the report, because the indication for an imaging examination is itself part of medical decision-making.

```mermaid
classDiagram
  class ImagingModality
  class XrayCT
  class Ultrasound
  ImagingModality <|-- XrayCT
  ImagingModality <|-- Ultrasound
  XrayCT : attenuation mu
  XrayCT : HU scale
  XrayCT : ionizing radiation
  Ultrasound : impedance Z
  Ultrasound : pulse echo
  Ultrasound : real time
```

## 閱讀次序建議 Suggested Reading Order

1. 先讀 Bushberg 2012 Chapters 1-4 建立 X 光物理，驗算衰減與 HVL。

   First, read Bushberg 2012 Chapters 1-4 to establish X-ray physics, and check the attenuation and HVL calculations.

2. 再讀 Prince 2014 Chapters 5-6 的 Radon 與 FBP，配合動畫看 sinogram。

   Next, read the Radon transform and FBP material in Prince 2014 Chapters 5-6, together with the animation showing a sinogram.

3. 回 Bushberg 2012 Chapters 5-7 補 CT 儀器與劑量，讀 Hounsfield 1973 原文。

   Return to Bushberg 2012 Chapters 5-7 to fill in CT instrumentation and dose, and read the original Hounsfield 1973 paper.

4. 轉超聲：Bushberg 2012 Chapters 8-9 加 Kremkau 2006 的儀器章，
   親手計反射系數與 Doppler 頻移各一次。

   Switch to ultrasound: Bushberg 2012 Chapters 8-9 plus the instrumentation chapter of Kremkau 2006, and calculate a reflection coefficient and a Doppler frequency shift once each by hand.

5. 最後讀 Bushberg 2012 Chapters 10-11 的影像質素，
   把 MTF、噪聲、DQE 與前面三種影像逐一對照。

   Finally, read Bushberg 2012 Chapters 10-11 on image quality, and compare MTF, noise and DQE one by one against the three imaging modalities covered earlier.

6. 合上書，用「10 個深度問題」自測，答不出來的回到「詳解」對照，
   再回教科書找原文段落，這個閉環才是閱讀指南的正確用法。

   Close the book and test yourself with the 10 deep questions; for those you cannot answer, go back to the detailed explanations to compare, then return to the textbook to find the original passage — this closed loop is the correct way to use a reading guide.


## 本週檢查清單 Weekly Checklist

- [ ] 能寫出 Beer-Lambert 定律、HU 公式、Doppler 方程、反射系數公式

  Be able to write out the Beer-Lambert law, the HU formula, the Doppler equation and the reflection-coefficient formula.

- [ ] 能解釋 bremsstrahlung 與 characteristic radiation 的譜形差異

  Be able to explain the difference in spectral shape between bremsstrahlung and characteristic radiation.

- [ ] 能畫出 sinogram 概念圖並說明 ramp filter 的作用

  Be able to sketch the concept of a sinogram and explain the role of the ramp filter.

- [ ] 能計算給定 Z 的反射比例與給定角度的血流速度

  Be able to calculate the reflected proportion for a given Z and the blood-flow velocity for a given angle.

- [ ] 能比較 X-ray、CT、ultrasound 的風險、速度、成本與盲區

  Be able to compare the risks, speed, cost and blind spots of X-ray, CT and ultrasound.

- [ ] 能定義 spatial resolution、contrast、noise、MTF、DQE

  Be able to define spatial resolution, contrast, noise, MTF and DQE.

- [ ] 讀完 Hounsfield 1973 與 Cormack 1963 的摘要與結論

  Finish reading the abstracts and conclusions of Hounsfield 1973 and Cormack 1963.

- [ ] 用 RSNA 或 AuntMinnie 看至少五幅真實影像並指出偽影

  Use RSNA or AuntMinnie to view at least five real images and point out the artifacts.


影像物理的終點不是公式，而是判斷：這幅圖可信嗎、缺了甚麼、
下一步做甚麼檢查。把本週的三條問題——衰減、回聲、噪聲交換——
帶進之後每一週，MRI、核醫學與光學影像都只是換了能量形式，
工程師的思考方式不變。

The endpoint of imaging physics is not the formula but judgement: is this image trustworthy, what is missing, and what examination should be done next? Carry this week's three questions — attenuation, echoes, and the noise trade-off — into every later week; MRI, nuclear medicine and optical imaging merely change the form of energy, while the engineer's way of thinking does not change.
