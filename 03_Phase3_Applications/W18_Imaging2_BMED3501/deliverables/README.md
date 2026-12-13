# Week 18 Deliverables — Medical Imaging II (MRI, Nuclear & Optical Imaging)
# 第 18 週交付清單 — 醫學影像 II（磁共振、核醫學與光學影像）

> **Course 課程**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging 醫學影像／分子影像
> **Due 截止**: End of Week 18 第 18 週結束前 | **Format 格式**: PDF or Jupyter Notebook
> **Total points 總分**: 100（problem set 習題 60 pts，imaging analysis 影像分析 40 pts）

本週的核心問題只有一個：**我們看見的影像，究竟是組織的甚麼物理量？** MRI 的亮度不是「密度」，而是質子密度、T1、T2 與序列參數共同作用的結果；PET 的亮度不是「腫瘤本身」，而是示蹤劑濃度經衰變校正、衰減校正與重建後的估計；OCT 與熒光影像的亮度，則受光的散射、吸收與探測深度嚴格限制。若不先分清「訊號來源 signal source」、「編碼方式 encoding」與「對比機制 contrast mechanism」，所有計算都只是背公式，臨床判讀也會系統性出錯。

This week is about one question: what physical quantity does each image actually map? MRI maps magnetisation dynamics, PET maps tracer concentration, and optical imaging maps photon transport within a few millimetres of tissue. Keep those three apart and every calculation below becomes a check on a physical story, not a memorised formula.

---

## 中英對照術語表 Terminology Table

| English | 中文 | 本週的精確含義 |
|---|---|---|
| Larmor frequency | 拉莫頻率 | 質子在主磁場 B0 中的進動頻率，決定射頻發射與接收頻率 |
| longitudinal relaxation T1 | 縱向弛豫 | Mz 向平衡值 M0 恢復的時間常數，反映自旋—晶格能量交換 |
| transverse relaxation T2 | 橫向弛豫 | Mxy 因失相而衰減的時間常數，反映自旋—自旋相互作用 |
| k-space | k 空間／頻率空間 | MRI 原始數據空間，中心管對比、邊緣管細節 |
| repetition time TR | 重複時間 | 兩次激發之間的間隔，控制 T1 權重 |
| echo time TE | 回波時間 | 激發至訊號採集中心的間隔，控制 T2 權重 |
| inversion time TI | 反轉時間 | FLAIR 中反轉脈衝至激發的間隔，用來抑制 CSF |
| positron annihilation | 正電子湮滅 | 正電子與電子湮滅產生兩顆約 511 keV 光子 |
| standardised uptake value SUV | 標準化攝取值 | 組織示蹤劑濃度除以全身平均濃度的無量綱比值 |
| attenuation correction | 衰減校正 | 補償光子穿過組織時被吸收造成的低估 |
| partial volume effect | 部分容積效應 | 病灶小於系統解像度時濃度被周邊組織稀釋 |
| optical coherence tomography OCT | 光學相干斷層掃描 | 以低相干干涉測量組織反射的深度剖面 |
| Stokes shift | 斯托克斯位移 | 熒光發射波長長於激發波長的差值 |
| near-infrared window | 近紅外窗口 | 組織吸收與自發熒光相對低的波段 |
| relaxivity r1 | 弛豫率 | 每單位濃度造影劑縮短 1/T1 的能力 |

---

## 交付總覽 Deliverables Overview

```mermaid
flowchart TD
    A[Week 18 Deliverables] --> B[Assignment 1 Problem Set 60 pts]
    A --> C[Assignment 2 Imaging Analysis 40 pts]
    B --> D[Section A MRI 20 pts]
    B --> E[Section B PET Nuclear 20 pts]
    B --> F[Section C Optical 20 pts]
    C --> G[Option A FDG PET Staging]
    C --> H[Option B MRI Brain Tumour]
    C --> I[Option C Hybrid PET MR]
    D --> J[Show All Working]
    E --> J
    F --> J
    G --> K[Report 2 to 3 Pages]
    H --> K
    I --> K
```

### 完成檢查清單 Completion Checklist

- [ ] Q1–Q10 每題寫出公式、代入數值、單位與一句物理解釋
- [ ] 所有 SUV 計算註明有否做衰變校正 decay correction
- [ ] 所有 MRI 計算註明場強 field strength，因為 T1 隨 B0 改變
- [ ] 影像分析報告含 abstract、figures、data tables 與 references
- [ ] Python notebook 可由上而下重跑，輸出與報告數字一致
- [ ] 每個臨床結論都寫出限制條件，例如病灶大小、血糖、運動偽影

---

## Assignment 1: MRI and PET Physics Problem Set (60 points)
## 作業一：MRI 與 PET 物理習題（60 分）

### Section A: MRI Physics 磁共振物理（20 points）

**Q1（5 pts）— Larmor Frequency 拉莫頻率** (a) Calculate ω0（rad/s）and f0（MHz）for ¹H at 3.0 T and 7.0 T, γ/2π = 42.58 MHz/T。(b) Why does SNR increase approximately linearly with B0？為何信噪比約隨場強線性上升？ (c) What is the challenge at 7 T and above？超高場的挑戰是甚麼？

**Q2（5 pts）— T1 and T2 Relaxation 弛豫** (a) State the T1 recovery and T2 decay equations。寫出兩條弛豫方程。(b) White matter 白質 T1 = 600 ms、T2 = 70 ms（1.5 T）：求 t = TR = 600 ms（TE = 0）的 Mz/M0，及 TE = 80 ms（TR = 3000 ms）的 Mxy/M0。(c) Why is fat T1（~250 ms）much shorter than CSF T1（~3000 ms）？為何脂肪 T1 遠短於腦脊液？

**Q3（5 pts）— K-space Encoding k 空間編碼** (a) Relationship between (kx, ky) and gradients (Gx, Gy)。梯度如何決定 k 空間位置？ (b) Centre vs periphery of k-space：中心與邊緣各編碼甚麼資訊？ (c) Gx = 20 mT/m applied for Tread = 8 ms：求 FOV 與 pixel size Δx，並註明你對採樣點數 N 的假設（見詳解 3，原文未給 N 是必須點出的缺項）。

**Q4（5 pts）— Image Contrast 影像對比** Compare T1-weighted、T2-weighted and FLAIR：(a) TR/TE（及 TI）values；(b) 用於 (i) acute MS plaques 急性多發性硬化斑塊、(ii) brain tumour after gadolinium 注射釓後腦腫瘤、(iii) acute stroke 急性中風的選擇；(c) Why does gadolinium appear bright on T1W？釓為何在 T1 加權像上變亮？

### Section B: PET and Nuclear Imaging 核醫學影像（20 points）

**Q5（5 pts）— PET Physics 正電子物理** (a) Decay equation for ¹⁸F and its half-life；(b) positron annihilation 湮滅過程，為何兩顆 511 keV 光子約成 180°；(c) three factors limiting PET spatial resolution。

**Q6（5 pts）— SUV Calculation 標準化攝取值計算** Injected dose 370 MBq、patient weight 80 kg、tumour activity concentration 8 kBq/g at 60 min post-injection：(a) SUV；(b) 是否高於惡性閾值 2.5；(c) 若 90 min 才掃描，SUV 如何變（¹⁸F T½ = 110 min）；(d) 為何肥胖者宜用 lean body mass SUV。

**Q7（5 pts）— PET Artefacts 偽影** Explain mechanism, clinical impact and one correction for each：(a) attenuation correction artefact、(b) motion artefact、(c) partial volume effect。

**Q8（5 pts）— PET vs SPECT** Cardiac myocardial perfusion 心肌灌注：(a) tracers 示蹤劑；(b) why PET sensitivity and resolution are superior；(c) SPECT 仍廣泛使用的主因。

### Section C: Optical Imaging 光學影像（20 points）

**Q9（5 pts）— OCT Axial Resolution 軸向解像度** (a) δz ≈ 0.44 λ0²/Δλ，λ0 = 1310 nm、Δλ = 100 nm，求 δz；(b) 與 B-mode ultrasound（5 MHz，λ = 0.3 mm）比較；(c) Why can OCT not penetrate as deep as ultrasound？

**Q10（5 pts）— Fluorescence Imaging 熒光影像** (a) Stokes shift 及其對 in vivo imaging 的重要性；(b) NIR window I（650–900 nm）vs window II（1000–1700 nm）；(c) one clinical application of fluorescence-guided surgery 熒光導引手術。

---

## Assignment 2: PET/MRI Imaging Analysis (40 points)
## 作業二：PET／MRI 影像分析（40 分）

Write a 2–3 page technical report analysing a molecular imaging case.撰寫 2–3 頁技術報告，分析一個分子影像病例，三選一：

### Option A: FDG-PET Cancer Staging 癌症分期
1. Identify metabolically active lesions with SUV calculations 找出代謝活躍病灶並計算 SUV
2. Assess PET image quality: noise and artefacts 評估噪聲與偽影
3. Stage the cancer: TNM or Lugano classification 以 TNM 或 Lugano 分期
4. Discuss treatment planning implications 討論治療規劃含義

### Option B: MRI Brain Tumour Characterisation 腦腫瘤特徵分析
1. T1W、T2W、FLAIR、post-gadolinium appearances 各序列表現
2. Calculate relative enhancement ratios 計算相對強化比
3. High-grade vs low-grade features 高級別與低級別特徵
4. Differential diagnosis and biopsy planning 鑑別診斷與活檢規劃

### Option C: Hybrid PET/MR Analysis 混合 PET／MR 分析
1. Correlate FDG-PET metabolism with structural MRI 代謝與結構對照
2. Quantify uptake: SUV and z-score vs reference database 定量攝取
3. MRI atrophy patterns 腦萎縮模式
4. Integrated reporting for neurodegenerative disease 神經退行性疾病整合報告

### Report Format 報告格式
- Title, author, affiliation 標題、作者、機構
- Abstract 摘要（100 words）
- Introduction 引言
- Imaging findings with figures 影像發現（附圖）
- Discussion 討論
- References 參考文獻（只引真實文獻，勿虛構）

### Grading Rubric 評分準則

| Criterion 準則 | Excellent A | Good B | Satisfactory C | Incomplete D/F |
|---|---|---|---|---|
| Quantitative analysis 定量分析（20 pts）| All calculations correct 全部正確 | Minor errors 小錯 | Partial 部分完成 | Missing 缺失 |
| Image interpretation 影像判讀（10 pts）| Detailed, insightful 詳盡深入 | Accurate 準確 | Basic 基本 | Absent 缺失 |
| Clinical significance 臨床意義（10 pts）| Strong clinical context 臨床脈絡強 | Good 良好 | Adequate 足夠 | Missing 缺失 |

### Submission Instructions 提交說明
1. **Problem Set 習題**: PDF or handwritten scan showing all working，須顯示全部演算。
2. **Imaging Analysis Report 報告**: PDF with embedded figures and data tables。
3. **Code 程式**: Python notebook (.ipynb) for computational sections。
4. **Late policy 遲交**: 10% per day, max 3 days，每日扣 10%，最多遲 3 天。

---

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：進動與共振 — 頻率就是地址（Bloch 1946；Purcell 1946）
- **機制 Mechanism**: 質子磁矩在 B0 中以拉莫頻率進動；只有同頻的射頻 B1才能有效翻轉磁化向量。Bloch 1946 以現象學方程描述磁化向量的運動與弛豫，Purcell 1946 則在凝聚態物質中獨立觀測到核磁共振吸收。
- **BME 應用**: 3 T 時 ¹H 頻率 127.74 MHz，射頻線圈、放大器與屏蔽室都圍繞此頻率設計；化學位移 chemical shift 使脂肪與水相差約 3.5 ppm，即 3 T 下約 447 Hz，這正是脂肪抑制與化學位移偽影的來源。
- **具體數字**: γ/2π = 42.58 MHz/T；場強加倍，頻率加倍，但組織 T1 也隨之延長。

### 模型 2：弛豫即對比 — 時間常數決定亮度（Lauterbur 1973；Mansfield 1977）
- **機制**: Lauterbur 1973 證明梯度可把空間位置編碼進頻率，Mansfield 1977 的回波平面成像 EPI 把採集加速到單次激發。但「亮不亮」由 TR、TE、TI 與組織 T1/T2 的相對大小決定，與編碼是兩回事。
- **BME 應用**: 短 TR／短 TE 得 T1 加權；長 TR／長 TE 得 T2 加權；FLAIR 以 TI ≈ 0.693 × T1(CSF) ≈ 2079 ms 把腦脊液訊號歸零，使腦室旁 MS 斑塊不再被亮 CSF 掩蓋。
- **具體數字**: 白質 T1 600 ms、T2 70 ms；CSF T1 約 3000 ms、T2 約 2000 ms（1.5 T 量級）。

### 模型 3：k 空間是頻率帳本 — 中心管對比，邊緣管銳度（Mansfield 1977）
- **機制**: 每個梯度面積把採樣點放到 k 空間某個座標；影像是 k 空間的二維傅里葉逆變換。低頻（中心）振幅大，決定整體對比與信噪比；高頻（邊緣）振幅小，決定邊緣銳度與最小可分辨結構。
- **BME 應用**: 運動偽影若污染 k 空間中心，整幅圖對比全毀；若只污染邊緣，圖像只是略模糊。加速採集（欠採樣邊緣）犧牲銳度換速度，欠採樣中心則不可接受。
- **具體數字**: FOV = 1/Δk；Δx = 1/(2 kmax)。FOV 240 mm、矩陣 256，Δx ≈ 0.94 mm，kmax ≈ 533 m⁻¹。

### 模型 4：湮滅即定位 — 一條線而非一個點（Phelps 1975；Ter-Pogossian 1975）
- **機制**: Phelps 1975 與 Ter-Pogossian 1975 奠定 PET 的符合探測 coincidence detection：¹⁸F 衰變放出正電子，正電子在組織中走約 0.5–1 mm 後與電子湮滅，兩顆 511 keV 光子近乎背對背飛出；同時探測到兩者，只知道湮滅發生在連線上，不知道線上哪一點，必須靠多角度投影重建。
- **BME 應用**: FDG-PET 以葡萄糖代謝定量 SUV；TOF-PET 以兩光子到達時間差（約 200–400 ps 解析度對應約 3–6 cm 定位不確定度）縮小重建範圍、提升 SNR。
- **具體數字**: ¹⁸F 半衰期 109.8 min（習題取 110 min）；511 keV = 電子靜止質量能 mₑc²。

### 模型 5：光子預算 — 光學影像受散射支配（Huang 1991；Stokes 1852；Frangioni 2003）
- **機制**: Huang 1991 提出 OCT，以低相干干涉只接收與參考臂光程匹配的彈道光子，故軸向解像度由光源帶寬決定而非聚焦；Stokes 1852 描述熒光發射紅移，使激發光與發射光可用濾光片分開；Frangioni 2003 系統論述近紅外熒光的臨床前景。
- **BME 應用**: OCT 看視網膜與冠狀動脈壁（深度 1–3 mm、解像度約 5–10 µm）；ICG 熒光導引手術看淋巴結與腫瘤邊界。兩者都贏在解像度、輸在穿透深度。
- **具體數字**: 1310 nm／100 nm 帶寬 OCT 的 δz ≈ 7.6 µm；組織散射使可用深度僅約 1–3 mm，遠不及超聲的 10 cm 以上。

```mermaid
mindmap
  root((Imaging II))
    MRI
      Larmor frequency
      T1 T2 relaxation
      k-space encoding
      Gadolinium contrast
    PET Nuclear
      Positron annihilation
      SUV quantification
      Attenuation correction
      Partial volume
    Optical
      OCT coherence gating
      Stokes shift
      NIR windows
      Guided surgery
```

---

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：超高場 MRI（7 T+）值得嗎？SNR 增益 vs 偽影與成本
- **正方最強論點**: SNR 約隨 B0 線性上升，7 T 的 SNR 約為 3 T 的 2.3 倍，可換取更高解像度或更短掃描；化學位移與磁化率對比同步放大，微出血、皮質分層等結構在 7 T 才看得清。
- **反方最強論點**: 波長效應使 B1 不均勻（人體組織中射頻波長在 7 T 約 12 cm，與頭顱尺寸相若），SAR 按 B0² 上升，磁化率偽影與 T2* 縮短加劇，裝置與屏蔽成本數倍於 3 T，臨床產出卻未必成比例。
- **含義 Implication**: 7 T 目前定位於神經與肌骨專科及研究；常規臨床以 1.5–3 T 為主力。答 Q1(c) 時須同時寫增益與代價，只寫一邊扣分。

### 分歧 2：SUV 閾值 2.5 是診斷標準還是歷史慣例？
- **正方**: 固定閾值簡單、可重複、便於跨中心溝通；SUV > 2.5 對惡性病灶在早期 FDG 文獻中有合理靈敏度，適合作篩查起點。
- **反方**: SUV 受血糖、攝取時間、體重、重建參數、病灶大小（部分容積）影響，炎症與感染同樣高攝取；小病灶 SUV 被系統性低估。以單一閾值二分良惡性，在肺結節與淋巴瘤療效評估中已被 PERCIST、Deauville 評分等相對／參考組織標準取代。
- **含義**: 報告 SUV 時必須附攝取時間、血糖、校正方式與病灶大小；「2.53 > 2.5 所以惡性」這類結論在本作業屬不合格推理（見詳解 6）。

### 分歧 3：NIR-II 熒光會取代 NIR-I 成為術中導引主流嗎？
- **正方**: 1000–1700 nm 散射隨波長下降，背景自發熒光近乎消失，動物實驗顯示更深穿透與更高信背比，血管與腫瘤邊界更銳利。
- **反方**: 水吸收在 1400 nm 附近形成吸收峰，真正可用子窗口較窄；InGaAs 相機昂貴、噪聲較高；已獲批的 ICG（NIR-I）有數十年安全數據，新染料的毒理與審批路徑漫長。
- **含義**: 近期臨床是「NIR-I 染料 + 更好相機」與「NIR-II 研究系統」並行；寫 Q10 時要分清物理優勢與臨床可及性。

```mermaid
graph LR
    A[Higher Field] --> B[More SNR]
    A --> C[More SAR and Artefacts]
    D[Fixed SUV Threshold] --> E[Simple Communication]
    D --> F[Ignores Biology and Size]
    G[NIR II Window] --> H[Less Scattering]
    G --> I[Costly Cameras and Dyes]
```

---

## 10 個深度問題 Ten Deep Questions

1. 若 B0 由 3 T 升至 7 T，SNR 約升 2.3 倍，為何臨床影像未必好 2.3 倍？至少寫出三個隨場強惡化的物理量及其標度關係。
2. 脂肪 T1 短、CSF T1 長，根本原因是分子運動頻譜與拉莫頻率的匹配。請以相關時間 correlation time 解釋，並預測場強升高時 T1 如何變。
3. k 空間中心被運動污染與邊緣被污染，影像表現有何本質差別？為何加速成像寧可欠採樣邊緣也不欠採樣中心？
4. FLAIR 的 TI 為何約為 CSF T1 的 0.693 倍？若 TR 不夠長，此公式如何修正？
5. 釓造影劑本身不發出訊號，為何能使組織變亮？劑量過高時為何反而變暗？
6. 本作業 Q6 的 SUV 究竟是 1.73 還是 2.53？衰變校正的參照時刻應如何定義，才使不同掃描時間的 SUV 可比較？
7. PET 解像度下限由哪三個不可消除的物理因素決定？為何把探測器晶體做得更小，收益會遞減？
8. 部分容積效應如何使 6 mm 病灶的 SUVmax 被低估一半以上？報告小病灶時應如何措辭才不誤導臨床？
9. OCT 軸向解像度由帶寬而非中心波長主導，這與超聲有何根本不同？為何 OCT 深度只有毫米級而超聲可達十厘米？
10. 大斯托克斯位移對 in vivo 熒光為何重要？ NIR-II 的物理優勢要兌現為臨床優勢，還缺哪三個條件？

---

## Deep Dive 1 — 拉莫進動與 SNR 標度 Larmor Precession and SNR Scaling

磁化向量 M 在主磁場 B0 中繞 z 軸進動，Bloch 1946 方程寫作dM/dt = γ M × B 加上弛豫項。共振條件即拉莫方程：

$$
\omega_0 = \gamma B_0, \qquad f_0 = \frac{\gamma}{2\pi} B_0
$$

其中 ω0 為角頻率（rad/s），γ 為旋磁比 gyromagnetic ratio，¹H 的 γ/2π = 42.58 MHz/T。**數值例**：3.0 T 時 f0 = 42.58 × 3.0 = 127.74 MHz，ω0 = 2π × 127.74 × 10⁶ ≈ 8.03 × 10⁸ rad/s；7.0 T 時 f0 = 298.06 MHz，ω0 ≈ 1.87 × 10⁹ rad/s。射頻脈衝必須在此頻率附近，偏離數 kHz 已明顯失諧，這也是 MRI 室需要射頻屏蔽的原因。

SNR 為何約隨 B0 線性上升？平衡磁化 M0 ∝ B0（居里定律，熱平衡極化率在 3 T 僅約 10⁻⁵ 量級，即每十萬個質子只有約一個淨貢獻）；感應電動勢又 ∝ ω0 ∝ B0，故訊號 ∝ B0²。噪聲主要來自人體的熱噪聲，其電阻損耗隨頻率上升，噪聲電壓約 ∝ B0，兩者相除得 SNR ∝ B0。**真實案例**：7 T 腦部成像能分辨皮質層與微小血管，但 B1 不均勻造成顳葉訊號脫落，SAR 限制又迫使序列降低翻轉角或拉長 TR，實際 SNR 增益往往只有理論值的六至八成。

```mermaid
sequenceDiagram
    participant P as Proton Spins
    participant RF as RF Coil
    participant G as Gradient System
    participant R as Receiver
    P->>P: Precess at Larmor Frequency
    RF->>P: 90 Degree Excitation Pulse
    G->>P: Phase and Frequency Encoding
    P->>R: Free Induction Decay Signal
    R->>R: Fill k-space and Reconstruct
```

## Deep Dive 2 — 弛豫、對比與釓造影 Relaxation, Contrast and Gadolinium

激發後 Mz 以 T1 恢復、Mxy 以 T2 衰減：

$$
M_z(t) = M_0 \left(1 - e^{-t/T_1}\right), \qquad M_{xy}(t) = M_0 e^{-t/T_2}
$$

變量定義：M0 為熱平衡磁化，t 為激發後時間（對 Mz 取 TR、對 Mxy 取 TE 的近似）。**數值例（Q2）**：白質 T1 = 600 ms，TR = 600 ms 時Mz/M0 = 1 − e⁻¹ = 0.632；T2 = 70 ms，TE = 80 ms 時Mxy/M0 = e^(−80/70) = e^(−1.143) ≈ 0.319。注意第二式假設 TR 足夠長使 Mz 已完全恢復；TR = 3000 ms = 5 × T1，恢復達 99.3%，假設成立。

脂肪 T1 短（~250 ms）因為脂肪酸鏈的分子翻滾頻率接近拉莫頻率，自旋—晶格能量交換高效；CSF 幾乎是純水，分子運動太快、頻譜在拉莫頻率處成分少，能量交換低效，T1 長達約 3000 ms。這是「運動太快與太慢都不利於弛豫」的中間最優原理。

釓 Gd³⁺ 有 7 個未成對電子，是強順磁性離子，其波動磁場大幅縮短鄰近水質子的 T1：1/T1,obs = 1/T1,0 + r1·[Gd]，r1 約 4–5 mM⁻¹s⁻¹。T1 縮短使組織在短 TR 內恢復更多 Mz，訊號變亮；但釓同時縮短 T2，濃度過高時 T2 效應主導，訊號反而變暗——這解釋了高劑量或腎功能不全者膀胱內造影劑呈低訊號的現象。**真實案例**：血腦屏障破壞的膠質母細胞瘤在注射釓後呈環形強化，強化範圍反映屏障破壞而非腫瘤細胞的真實邊界，浸潤性腫瘤細胞可延伸到強化區外數厘米，手術規劃不可只切強化區。

| Sequence 序列 | TR | TE | TI | 主要用途 |
|---|---|---|---|---|
| T1-weighted | 短 400–700 ms | 短 10–20 ms | — | 解剖、注射釓後強化 |
| T2-weighted | 長 >2000 ms | 長 80–120 ms | — | 水腫、CSF 亮 |
| FLAIR | 長 >6000 ms | 長 100–140 ms | ~2000–2500 ms | 抑制 CSF，看腦室旁病灶 |

## Deep Dive 3 — k 空間編碼與採樣定理 k-Space Encoding and Sampling

梯度使位置變成頻率：kx = (γ/2π) ∫ Gx dt，ky 同理以相位編碼步進累積。採樣間隔 Δk 決定視野，最大 k 值決定解像度：

$$
\mathrm{FOV} = \frac{1}{\Delta k}, \qquad \Delta x = \frac{1}{2 k_{\max}}, \qquad \Delta k = \frac{\gamma}{2\pi} G_x \Delta t
$$

變量定義：Δt 為相鄰採樣點的時間間隔（dwell time），Gx 為讀出梯度強度。**數值例（Q3，須補假設）**：Gx = 20 mT/m、Tread = 8 ms，k 空間總跨度 = 42.58 × 10⁶ × 0.020 × 0.008 ≈ 6813 m⁻¹。若矩陣 N = 256，則 Δt = 31.25 µs，Δk ≈ 26.6 m⁻¹，FOV = 1/26.6 ≈ 37.6 mm，Δx = 37.6/256 ≈ 0.147 mm。這在臨床上不切實際——FOV 太小會造成摺疊偽影 aliasing，真實頭部成像 FOV 約 240 mm、Δx 約 0.94 mm，所需讀出梯度遠小於此例。原文未給 N，正確答法是先指出缺項、再給出含 N 的通式，而不是硬湊一個 FOV 數字。**真實案例**：平行成像 parallel imaging利用線圈靈敏度欠採樣 k 空間，以 SNR 換速度，g-factor 噪聲放大是其代價。

## Deep Dive 4 — PET 定量：衰變、衰減與 SUV PET Quantification

¹⁸F 以 β⁺ 衰變為 ¹⁸O：¹⁸F → ¹⁸O + e⁺ + νe，半衰期 109.8 min。活度隨時間指數衰減，SUV 定義為組織濃度除以全身平均濃度：

$$
A(t) = A_0 \, 2^{-t/T_{1/2}}, \qquad \mathrm{SUV} = \frac{C_{\text{tissue}}}{A_{\text{injected, decay-corrected}} / W}
$$

變量定義：C 為組織活度濃度（kBq/g），W 為體重（g），分母的注射活度必須衰變校正到掃描時刻。**數值例（Q6）**：370 MBq 經 60 min 衰減為 370 × 2^(−60/110) ≈ 370 × 0.685 ≈ 253 MBq；全身平均濃度 = 253,000 kBq / 80,000 g ≈ 3.17 kBq/g；SUV = 8 / 3.17 ≈ 2.53。若忘記衰變校正，分母用 370 MBq 得 SUV = 1.73，結論由「邊界」變「良性」——這是本作業最關鍵的陷阱。

光子穿過組織的衰減服從比爾—朗伯定律 I = I0 e^(−μx)，511 keV 光子在軟組織的 μ 約 0.096 cm⁻¹，穿過 20 cm 身體只剩 e^(−1.92) ≈ 15%，故衰減校正不是選項而是必需，CT 圖提供 μ 圖。**真實案例**：PET/CT 中金屬植入物使 CT 的 μ 值高估，衰減校正過度，植入物旁出現假性高攝取，判讀時須對照未校正圖像。

```mermaid
stateDiagram-v2
    [*] --> Injected
    Injected --> Uptake: 60 min rest
    Uptake --> Scanning: emission scan
    Scanning --> Reconstruction: corrections applied
    Reconstruction --> Reporting: SUV measured
    Reporting --> [*]
```

## Deep Dive 5 — 光學影像：相干門控與熒光窗口 Optical Imaging

OCT 以低相干干涉作「光學尺」：只有光程與參考臂相差小於相干長度的反射光子才產生干涉條紋，軸向解像度由光源帶寬決定：

$$
\delta z \approx 0.44 \, \frac{\lambda_0^2}{\Delta \lambda}
$$

變量定義：λ0 為中心波長，Δλ 為光源光譜帶寬（FWHM），0.44 為高斯光譜的係數。**數值例（Q9）**：λ0 = 1310 nm、Δλ = 100 nm，δz = 0.44 × 1310² / 100 nm = 0.44 × 17,161 nm ≈ 7551 nm ≈ 7.6 µm。對比 5 MHz 超聲 λ = 0.3 mm，軸向解像度約為脈衝長度一半，即 0.3–0.6 mm，OCT 細約 40–80 倍。但光在組織中散射極強，彈道光子在 1–3 mm 後幾乎耗盡；超聲衰減約 0.5 dB/cm/MHz，5 MHz 穿 10 cm 仍可回波。解像度與穿透深度的取捨，是所有影像模態的共同主線。

熒光方面，Stokes 1852 的紅移使激發與發射可被濾光片分離，位移越大，激發光洩漏的背景越低。NIR-I（650–900 nm）組織吸收低、ICG 已臨床使用；NIR-II（1000–1700 nm）散射更低、自發熒光近乎為零，但水吸收峰與 InGaAs 相機成本限制普及。**真實案例**：ICG 熒光導引前哨淋巴結活檢與肝腫瘤切除已是常規，腫瘤邊界的熒光信背比常達 2–5 倍，但熒光只到表面數毫米，深部切緣仍須靠術中超聲與病理。

```mermaid
classDiagram
    class Modality {
        +signalSource
        +resolution
        +penetration
    }
    class MRI {
        +T1 T2 contrast
        +millimetre scale
    }
    class PET {
        +tracer concentration
        +SUV value
    }
    class OCT {
        +coherence gating
        +micrometre scale
    }
    Modality <|-- MRI
    Modality <|-- PET
    Modality <|-- OCT
```

---

## 詳解 1 — 超高場為何未必好 2.3 倍

SNR ∝ B0 只是第一項。隨場強惡化的量包括：(1) SAR ∝ B0²（同翻轉角下射頻功率上升），迫使序列降速；(2) B1 不均勻：組織中射頻波長在 3 T 約 26 cm、7 T 約 12 cm，與頭顱尺寸相若，駐波效應造成訊號空洞；(3) 磁化率偽影 ∝ B0，氣—組織界面附近訊號脫落加劇；(4) T1 延長使同一 TR 下訊號恢復更少，部分抵銷 SNR 增益；(5) T2* 縮短使 EPI 幾何變形與模糊加重。淨結果：7 T 適合針對性問題（皮質、微血管、代謝波譜），不適合作為常規篩查的直接升級。Lauterbur 1973 的編碼原理在任何場強成立，瓶頸在射頻工程與生理限制，而非編碼本身。

## 詳解 2 — 相關時間與 T1 的中間最優

弛豫需要分子運動在拉莫頻率處有功率譜成分。相關時間 τc 描述分子翻滾的快慢：純水 τc 極短（運動太快），譜密度在拉莫頻率處低，T1 長；固體 τc 極長（運動太慢），同樣低效，T1 也長；脂肪與蛋白結合水 τc 居中，ω0τc ≈ 1 時弛豫最有效，T1 最短。場強升高使 ω0 上升，最優 τc 變短，多數組織偏離最優點，故 T1 隨 B0 延長：白質 T1 由 1.5 T 的約 600 ms 升至 3 T 的約 850 ms、7 T 的約 1200 ms 量級。答題時寫出 ω0τc ≈ 1 這個條件，比背「脂肪 T1 短」高一個層次。

## 詳解 3 — k 空間中心與邊緣的污染後果

中心低頻決定大面積對比與整體亮度，邊緣高頻決定邊界銳度。運動若發生在採集中心行時（相位編碼早期或晚期，視序列而定），整幅圖出現重影 ghosting 與對比崩壞；只污染邊緣行，圖像僅略模糊。加速成像欠採樣邊緣（或以平行成像、壓縮感知重建），是因為邊緣資訊可由先驗知識部分補回，中心資訊一旦缺失無從補救。同理，截斷 k 空間邊緣造成 Gibbs 振鈴 ringing，出現在高對比邊界（如脊髓—CSF 界面），可被誤判為病灶，增加矩陣或加濾波可減輕，代價是解像度或掃描時間。

## 詳解 4 — FLAIR 的 TI 推導

反轉恢復序列中，Mz(t) = M0(1 − 2e^(−TI/T1) + e^(−TR/T1))。TR 足夠長時末項可忽略，令 Mz = 0 得 e^(−TI/T1) = 1/2，TI = T1 ln 2 ≈ 0.693 T1。CSF T1 約 3000 ms（1.5 T），TI ≈ 2079 ms；3 T 時 CSF T1 更長，TI 約 2500 ms，與臨床參數吻合。若 TR 不夠長（例如 TR = 6000 ms），末項 e^(−2) ≈ 0.135 不可忽略，解得 TI 略短，硬套 0.693 公式會使 CSF 抑制不完全，腦室旁出現假性高訊號，誤判為 MS 斑塊。急性 MS 斑塊與部分慢性斑塊在 FLAIR 上呈高訊號；急性中風則以 DWI 為首選，FLAIR 高訊號出現較晚，FLAIR 陰性而 DWI 陽性的「不匹配」可估計中風發生在約 4.5 小時內，指導溶栓決策——這正是 Q4(b)(iii) 的完整答案，而非只寫「用 FLAIR」。

## 詳解 5 — 釓的雙面效應與劑量

釓離子不產生訊號，它改變水質子的弛豫環境：1/T1,obs = 1/T1,0 + r1[Gd]。取 r1 = 4.5 mM⁻¹s⁻¹、組織 [Gd] = 0.1 mM，Δ(1/T1) = 0.45 s⁻¹；若原本 T1 = 1000 ms（1/T1 = 1 s⁻¹），新 T1 = 1/1.45 ≈ 690 ms，短 TR 下恢復更多，訊號上升。但 r2 同樣存在，濃度升至數 mM 時 T2 縮短至數十毫秒，TE 期間訊號衰減殆盡，呈低訊號。Weissleder 1999 所倡導的分子影像觀點在此適用：造影劑報告的是「遞送與滯留」而非疾病本身，強化 ≠ 腫瘤細胞存在，炎症與術後改變同樣強化。

## 詳解 6 — SUV 的 1.73 與 2.53 之爭

正確定義要求分母衰變校正到掃描時刻，否則 SUV 隨掃描延遲而系統性下降，跨時間、跨病人不可比。故 Q6 答案為 SUV ≈ 2.53，處於 2.5 閾值邊界，不能單憑此數判定惡性，須結合病灶大小、血糖、形態與臨床背景。若 90 min 才掃描且生物學不變，腫瘤濃度物理衰減為 8 × 2^(−30/110) ≈ 6.6 kBq/g，分母同步衰減，衰變校正後 SUV 不變；但實際 FDG 在腫瘤內被己糖激酶磷酸化滯留，腫瘤 SUV 隨時間緩升、背景清除下降，延遲成像信背比常更好，這是雙時相 dual-time-point 成像的原理。肥胖者脂肪組織 FDG 攝取低，體重分母被脂肪稀釋，SUV 被高估；以 lean body mass 或體表面積歸一化（SUL）更公平，PERCIST 標準即採 SUL。

## 詳解 7 — PET 解像度的物理下限

三個不可消除因素：(1) 正電子射程 positron range：¹⁸F 正電子平均在組織中走約 0.6 mm 才湮滅，湮滅點偏離衰變點，模糊來源於物理本身；(2) 非共線性 non-collinearity：湮滅時電子—正電子對有殘餘動量，兩光子夾角偏離 180° 約 0.25°，在 80 cm 直徑探測環上造成約 1.8 mm 模糊，環越大越差；(3) 探測器晶體尺寸與深度視差 depth-of-interaction，晶體越小靈敏度越低、成本越高。臨床 PET 解像度約 4–6 mm，專用腦 PET 可達約 2–3 mm。SPECT 因需準直器 collimator 丟棄絕大部分光子，靈敏度低 PET 約 2–3 個數量級、解像度約 8–12 mm；但 SPECT 示蹤劑半衰期長（如 ⁹⁹ᵐTc 6 小時）、成本低、無需迴旋加速器，心肌灌注等檢查仍廣泛使用，這回答 Q8(c)。

## 詳解 8 — 部分容積效應的定量後果

當病灶直徑小於約 2 倍系統 FWHM 時，恢復係數 recovery coefficient 急跌：6 mm 病灶在 FWHM 5 mm 系統中，測得 SUVmax 可只有真值的四至六成。本作業 SUV 2.53 若來自 6 mm 病灶，真值可能接近 4–5；若來自 25 mm 病灶，則接近真值。報告措辭應寫明病灶大小與此限制，例如「6 mm 結節 SUVmax 2.5，受部分容積效應低估，不排除惡性」，而非「SUV < 2.5，良性」。校正方法包括以 CT 大小做恢復係數校正、點擴散函數 PSF 重建，但噪聲放大是代價。運動偽影同理：呼吸使肺底病灶在 PET 採集的數分鐘內被塗抹，SUV 低估且與 CT 位置錯配，呼吸門控 gating 或淺呼吸 CT 可減輕。

## 詳解 9 — OCT 與超聲的根本差別

超聲軸向解像度由脈衝長度決定，約為數個波長；提高頻率縮短波長、改善解像度，但衰減 ∝ 頻率，穿透同步下降，5 MHz 看腹部、15 MHz 看淺表，取捨由頻率一手包辦。OCT 軸向解像度由光源帶寬決定（δz ∝ λ0²/Δλ），與聚焦光學的橫向解像度解耦：加寬帶寬即可改善軸向解像度，不必犧牲工作距離。Huang 1991 的設計正是利用低相干門控只收彈道光子；但散射使彈道光子在毫米級深度耗盡，這是光與組織相互作用的物理上限，不是儀器不夠好。臨床分工因此清晰：OCT 看視網膜分層與冠脈斑塊纖維帽（微米級、毫米深），超聲看全器官（毫米級、十厘米深）。

## 詳解 10 — 斯托克斯位移與 NIR-II 的兌現條件

熒光發射光子能量低於激發光子，差額以振動弛豫散失，發射波長因此更長。位移越大，濾光片越容易把強激發光與弱熒光分開，背景洩漏越低，信背比越高；位移太小（如某些量子點以外的傳統染料）則需陡峭濾光片且仍有串擾。NIR-II 物理優勢兌現還缺：(1) 獲批且毒理清楚的 NIR-II 染料（現多為研究化合物）；(2) 低噪聲、價格可及的 InGaAs 相機與手術整合；(3) 證明其改變手術決策或病人結局的臨床試驗，而不只是圖像更漂亮。Frangioni 2003 預見的近紅外手術導引已在 NIR-I 的 ICG 上實現，NIR-II 是同一路線的下一站，但「物理更好」與「臨床採用」之間隔著監管、成本與證據三道門。

---

## 計算核對程式 Calculation Check (Python)

以下程式核對本作業全部關鍵數字；提交時放入 notebook 並確保輸出一致。The script below verifies every key number in this deliverable. It is provided for checking your own working, not as a substitute for it.

```python
import math

gamma_bar = 42.58  # MHz/T for proton
for B0 in (3.0, 7.0):
    f0 = gamma_bar * B0
    print(f"B0={B0} T  f0={f0:.2f} MHz  w0={2*math.pi*f0*1e6:.3e} rad/s")

# Q2 white matter relaxation
print("Mz/M0 =", 1 - math.exp(-600/600))        # 0.632
print("Mxy/M0 =", math.exp(-80/70))             # 0.319

# Q4 FLAIR null point for CSF
print("TI_FLAIR ms =", 3000 * math.log(2))       # 2079 ms

# Q6 SUV with and without decay correction
dose_60 = 370 * 2 ** (-60/110)                  # MBq at scan time
suv = 8 / (dose_60 * 1000 / 80000)              # kBq/g over kBq/g
suv_uncorrected = 8 / (370 * 1000 / 80000)
print(f"SUV decay-corrected = {suv:.2f}, uncorrected = {suv_uncorrected:.2f}")

# Q9 OCT axial resolution
dz_nm = 0.44 * 1310**2 / 100
print(f"OCT dz = {dz_nm:.0f} nm = {dz_nm/1000:.2f} um")
```

預期輸出要點：f0 為 127.74 與 298.06 MHz；Mz/M0 = 0.632；Mxy/M0 ≈ 0.319；TI ≈ 2079 ms；SUV 校正後 2.53、未校正 1.73；OCT δz ≈ 7.55 µm。若你的數字不同，先檢查單位（MBq 與 kBq、ms 與 s、nm 與 µm），再檢查衰變校正的參照時刻——本週九成計算錯誤出自這兩處。

---

## 提交前最後檢查 Final Pre-Submission Check

```mermaid
flowchart LR
    A[Draft Answers] --> B[Units Checked]
    B --> C[Decay Correction Stated]
    C --> D[Field Strength Stated]
    D --> E[Figures Labelled]
    E --> F[Notebook Reruns Clean]
    F --> G[Submit PDF and Notebook]
```

- 每題結尾有一句物理或臨床解釋，而非只有數字
- SUV、TI、δz 三個關鍵數字與程式輸出一致
- 報告的每個結論都附限制條件與下一步建議
- 引用只用真實文獻：Bloch 1946、Purcell 1946、Lauterbur 1973、Mansfield 1977、Phelps 1975、Huang 1991、Stokes 1852、Frangioni 2003
- 檔案命名含學號與週次，PDF 與 notebook 內容一致

影像的本質是「以物理量換取臨床決策」：MRI 以弛豫換對比，PET 以湮滅換代謝定量，光學以散射的代價換微米解像度。本週交付的合格線不是算對數字，而是每個數字背後都站得住一個機制、一個限制與一個臨床含義。做到這一點，Week 18 才算真正完成。
