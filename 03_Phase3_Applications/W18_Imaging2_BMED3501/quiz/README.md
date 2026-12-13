# Week 18 Quiz — Medical Imaging II (MRI, Nuclear & Optical Imaging) 醫學影像（二）：磁力共振、核醫學與光學影像測驗

> **Course 課程**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging 醫學影像／分子影像
> **Duration 時間**: 45 minutes 分鐘 | **Total points 總分**: 50 (MCQ 選擇題 30 pts, Short Answer 短答題 20 pts)
> **Instructions 說明**: Scientific calculators permitted 可用科學計算機。Constants provided on last page 常數見文末。
> **用途**: 本文件保留原測驗的全部題目與答案，並擴充為可自學的雙語詳解版：先做題，再對照核心心智模型、Deep Dive 與詳解，檢查自己是「背得出」還是「推得出」。

---

## 本週地圖：三種影像，三種物理訊號

Week 17 的 X 光、CT、超聲波主要量度「結構」：衰減係數與聲阻抗。Week 18 的三種模態則各量一種完全不同的物理量。MRI 量度氫核磁化向量 $\mathbf{M}$ 的進動與弛豫，訊號來自射頻（radiofrequency, RF）感應，完全不用電離輻射；PET 量度正電子湮滅產生的 511 keV 光子對，訊號來自放射性示蹤劑的生物分佈；OCT 量度近紅外光的低相干干涉，訊號來自組織界面的背向散射。三者放在同一份測驗，正是要考你能否在「訊號從哪來、對比由甚麼決定、解像度被甚麼限制、代價是甚麼」四個問題上迅速切換物理圖像，而不是把公式混為一談。

一個貫穿全卷的對照：MRI 的空間編碼是「人造」的——梯度磁場把位置寫進頻率與相位；PET 的空間編碼是「幾何」的——兩顆光子定義一條反應線（line of response, LOR）；OCT 的深度編碼是「干涉」的——光程差寫進干涉條紋的頻率。理解這三句話，十道選擇題裏大半的干擾項會自動失效。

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
- (A) 42.58 MHz
- (B) 63.9 MHz
- (C) 127.7 MHz
- (D) 298.1 MHz

**Q2.** In MRI, the T1 relaxation time represents T1 弛豫時間代表:
- (A) Decay of transverse magnetization due to spin-spin interactions 橫向磁化因自旋—自旋作用衰減
- (B) Recovery of longitudinal magnetization to thermal equilibrium 縱向磁化回復熱平衡
- (C) Dephasing due to static magnetic field inhomogeneities 靜磁場不均勻造成去相位
- (D) The decay of the free induction decay (FID) signal FID 訊號的衰減

**Q3.** The T2* (T2-star) relaxation time is T2* 是:
- (A) Always equal to T2 永遠等於 T2
- (B) Always shorter than T2 due to additional dephasing from field inhomogeneity 因場不均勻額外去相位而永遠短於 T2
- (C) Longer than T2 because it includes spin echo contributions 因包含自旋回波而長於 T2
- (D) Independent of the magnetic field strength B₀ 與主磁場強度無關

**Q4.** The spatial resolution of PET is primarily limited by PET 空間解像度主要受限於:
- (A) The speed of light in tissue 光在組織中的速度
- (B) The positron range and non-colinearity of annihilation photons 正電子射程與湮滅光子非共線性
- (C) The wavelength of 511 keV γ-photons 511 keV 光子的波長
- (D) The gyromagnetic ratio of ¹⁸F ¹⁸F 的旋磁比

**Q5.** The SUV for a tissue with activity concentration of 8 kBq/g, injected dose of 370 MBq, and patient weight of 80 kg is approximately 組織活度濃度 8 kBq/g、注射劑量 370 MBq、體重 80 kg，SUV 約為:
- (A) 0.9
- (B) 1.7
- (C) 8.5
- (D) 17.2

**Q6.** After a 90° RF pulse in MRI, the transverse magnetization M_xy at time t = TE (where TE >> T2) is approximately 90° 脈衝後，當 TE >> T2 時 $M_{xy}$ 約為:
- (A) M₀ (unchanged 不變)
- (B) M₀ × e^(-TE/T1)
- (C) M₀ × e^(-TE/T2)
- (D) Approximately zero 約為零

**Q7.** In a spin echo MRI sequence, the 180° pulse 自旋回波序列中的 180° 脈衝:
- (A) Eliminates T1 relaxation effects 消除 T1 效應
- (B) Refocuses spins dephased by static field inhomogeneities (but not T2 effects) 重聚靜態場不均勻造成的去相位（但不能逆轉 T2）
- (C) Increases the signal by a factor of 2 令訊號加倍
- (D) Reverses the direction of precession 逆轉進動方向

**Q8.** The half-life of ¹⁸F used in FDG-PET is approximately FDG-PET 所用 ¹⁸F 的半衰期約為:
- (A) 6 hours 小時
- (B) 20 minutes 分鐘
- (C) 68 minutes 分鐘
- (D) 110 minutes 分鐘

**Q9.** In T1-weighted MRI, fat appears bright because T1 加權影像中脂肪呈亮色，因為:
- (A) Fat has a very long T1, so it is still saturated at typical TR values 脂肪 T1 很長，在一般 TR 下仍被飽和
- (B) Fat has a very short T1, so it recovers most fully between TR intervals 脂肪 T1 很短，在 TR 間隔內回復得最完全
- (C) Fat has a long T2, so it appears bright on T2W images 脂肪 T2 長，所以在 T2 加權呈亮
- (D) Fat contains gadolinium from the contrast agent 脂肪含造影劑釓

**Q10.** The primary advantage of OCT over other imaging modalities is OCT 相對其他模態的主要優勢是:
- (A) Deep penetration (5-10 cm) 穿透深
- (B) Micron-level axial resolution (3-10 μm) 微米級軸向解像度
- (C) No need for coupling medium 無需耦合介質
- (D) Ability to image through bone 能穿透骨骼成像

---

## Part II: Short Answer Questions 短答題 (20 points — 4 pts each)

**Q11.** State the Larmor equation and calculate the resonance frequency f₀ for ¹H at 1.5 T. If the B₀ field varies by ±5 ppm across a 1 mm voxel, what is the resulting frequency variation? 寫出拉莫方程，計算 ¹H 在 1.5 T 的共振頻率；若 1 mm 體素內 $B_0$ 變化 ±5 ppm，頻率變化是多少？(4 pts)

**Q12.** Compare the information content of the center vs. periphery of k-space in MRI. If you acquire only the outer 50% of k-space (zeroing the center), what happens to the image? 比較 k 空間中心與外圍的資訊內容；若只採集外圍 50%（中心置零），影像會怎樣？(4 pts)

**Q13.** Write the SUV formula and calculate SUV for: tissue activity = 12 kBq/g, injected dose = 370 MBq, patient weight = 65 kg. What does an SUV > 4 suggest about the tissue? 寫出 SUV 公式並計算（組織活度 12 kBq/g、注射 370 MBq、體重 65 kg）；SUV > 4 提示甚麼？(4 pts)

**Q14.** Explain why PET requires coincidence detection rather than single γ-photon detection. What are the three types of coincidences in PET, and which one is the primary noise source? 為何 PET 需要符合偵測而非單光子偵測？三種符合事件是甚麼，哪種是主要噪聲？(4 pts)

**Q15.** Explain the principle of optical coherence tomography (OCT). Why is interferometry required rather than direct time-of-flight measurement (as in ultrasound)? 解釋 OCT 原理；為何必須用干涉法而不能像超聲波般直接量飛行時間？(4 pts)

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

**Q12**：k 空間中心是低空間頻率，決定影像的整體對比與信噪比（signal-to-noise ratio, SNR）；外圍是高空間頻率，決定邊緣、細節與解像度。把中心置零等於高通濾波：影像平均亮度歸零、失去對比，只剩邊緣輪廓與振鈴（ringing）；反之只留中心則影像模糊但對比保留。

**Q13**：SUV $= r_{\text{tissue}}/(D_{\text{inj}}/W) = 12\ \text{kBq/g} \div (370000\ \text{kBq}/65000\ \text{g}) = 12/5.69 = 2.11$。SUV > 4（尤其 SUVmax）提示代謝高度活躍，對惡性腫瘤的懷疑上升，但感染與炎症同樣攝取 FDG，不能單憑 SUV 定診。

**Q14**：單顆 511 keV 光子不帶方向資訊，無法定位；湮滅產生的光子對近乎背對背（180°），兩探測器同時觸發便定義一條 LOR，湮滅點必在其上——這就是「電子準直」（electronic collimation），無需鉛準直器。三種事件：真符合（true，訊號）、散射符合（scatter，一光子康普頓散射改向，LOR 錯誤）、隨機符合（random，兩個無關光子偶然落入同一時間窗）。臨床 3D PET 中散射分數可達 30–40%，通常是最大的噪聲與對比損失來源；隨機符合則隨活度平方上升，在高計數率時變得重要。

**Q15**：OCT 是低相干干涉儀：光源分束至參考臂與樣品臂，組織背向散射光與參考光干涉，干涉圖的傅里葉變換給出深度剖面。直接量飛行時間不可行：光速 $3\times10^8$ m/s，1 mm 深度的往返時間 $t = 2\times10^{-3}/3\times10^8 \approx 6.7$ ps（皮秒，不是飛秒），電子探測器無法分辨；干涉法把光程差編碼為條紋相位／頻率，繞過了電子速度極限，達到微米級解像度。

---

## 5 個核心心智模型

### 模型 1：共振即選址——拉莫頻率把磁場寫進頻率（Bloch 1946；Purcell 1946）

Felix Bloch 與 Edward Purcell 在 1946 年獨立發現核磁共振。機制：自旋不為零的核在 $B_0$ 中像陀螺般進動，頻率嚴格正比於局部磁場；RF 脈衝只有在頻率對準 $f_0$ 時才有效翻轉磁化向量。BME 應用：MRI 的選層（slice selection）就是在梯度場中只激發頻率對應某一薄層的自旋——1.5 T 時 ¹H 為 63.87 MHz，3 T 為 127.7 MHz，7 T 約 298 MHz。具體數字：選層梯度 10 mT/m、RF 頻寬 1.28 kHz 時層厚 $\Delta z = \Delta f/((\gamma/2\pi)G) = 1280/(42.58\times10^6\times0.01) \approx 3.0$ mm。記住這條比例關係，Q1、Q11 都只是換數字。

### 模型 2：兩種弛豫，兩種對比——T1 是「充電」，T2 是「散隊」（Bloch 1946；Damadian 1971）

Bloch 方程把磁化向量拆成縱向與橫向兩個獨立的時間常數。T1 是能量交換：$M_z$ 以指數回復，脂肪約 250 ms、肌肉約 900 ms、腦脊液約 4000 ms（1.5 T 量級）。T2 是相位散失：自旋間磁場互相擾動，$M_{xy}$ 衰減，腦組織約 80–100 ms。Raymond Damadian 在 1971 年報告腫瘤組織 T1 較長，啟發了「弛豫時間即對比」的成像思想。BME 應用：短 TR、短 TE 得 T1 加權（脂肪亮、腦脊液暗）；長 TR、長 TE 得 T2 加權（水亮）。選 TR、TE 本質上是在兩條指數曲線之間挑最大差異點。

### 模型 3：k 空間即影像的「配方表」——中心管對比，外圍管細節（Lauterbur 1973；Mansfield 1977）

Paul Lauterbur 1973 年提出用梯度編碼位置，Peter Mansfield 1977 年發展回波平面成像（echo-planar imaging, EPI）快速填滿 k 空間。機制：梯度令相位與頻率隨位置線性變化，採集到的訊號正是物體磁化分佈的傅里葉變換；k 空間每一點都貢獻到全幅影像，沒有「某點對應某像素」。具體數字：視野（field of view, FOV）240 mm、矩陣 256 時像素約 0.94 mm；k 空間採樣間距 $\Delta k = 1/\text{FOV}$，最大 $|k|$ 決定解像度 $\Delta x = 1/(2k_{\max})$。BME 應用：並行成像、壓縮感知都是在「少採 k 空間但補得回來」上做文章。

### 模型 4：湮滅幾何即準直器——PET 用巧合換靈敏度（Phelps 1975；Ter-Pogossian 1975）

Michael Phelps 與 Michel Ter-Pogossian 等人在 1970 年代中期建成早期 PET。機制：正電子與電子湮滅產生兩顆 511 keV 光子，近乎 180° 反向；符合電路只接受時間窗（現代約 4–6 ns，飛行時間 PET 更量度到約 200–400 ps）內同時到達的事件對，於是不需要吸收式準直器，靈敏度比 SPECT 高約兩個數量級。代價：解像度下限由正電子射程（¹⁸F 平均約 0.6 mm、⁸²Rb 可達數 mm）與非共線性（約 0.25° 偏角，全身掃描器約貢獻 1–2 mm）決定。BME 應用：FDG-PET 腫瘤分期、腦代謝與心肌存活評估。

### 模型 5：相干長度即深度尺——OCT 用干涉繞過電子速度（Huang 1991）

David Huang 等人 1991 年在《Science》發表 OCT。機制：寬頻低相干光源的相干長度只有數微米，只有當樣品臂與參考臂光程差在相干長度內時才出現干涉；掃描參考臂（時域）或分析光譜干涉圖（頻域）即可逐深度讀出背向散射。具體數字：中心波長 840 nm、頻寬 50 nm 時軸向解像度約 $0.44\lambda_0^2/\Delta\lambda \approx 6.2\ \mu\text{m}$（空氣中）；眼科 OCT 已達約 3–5 μm。BME 應用：視網膜分層、冠狀動脈內斑塊成像、皮膚與術中邊緣評估——解像度近組織學，穿透僅 1–3 mm。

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

### 分歧 2：SUV 能否作為跨中心、跨時間的定量標準？

支持一方：SUV 計算簡單、無需動脈採血，SUVmax 對重建參數相對不敏感，臨床試驗與療效評估（如 PERCIST 框架）廣泛採用。反對一方：SUV 受注射後時間、血糖、體組成（脂肪攝取低，肥胖者 SUV 被高估，故有 SUL 瘦體重校正）、重建算法與部分容積效應影響，同一病灶跨掃描器可差 10–30%；全動力學建模（Patlak 分析、$K_i$）更準確但流程繁重。含意：SUV 適合「同一病人、同一協議」的縱向比較；把它當絕對生物常數跨院比較，是常見的過度詮釋。

### 分歧 3：OCT 的微米解像度能否取代組織活檢？

支持一方：OCT 是即時、在體的「光學活檢」，視網膜分層與冠脈斑塊纖維帽厚度（薄帽纖維粥樣斑塊，帽厚 < 65 μm）已直接指導臨床決策，無需取樣、無出血風險。反對一方：穿透僅 1–3 mm，看不到深部病變；對比來自散射而非細胞特異標記，無法分辨腫瘤的分子亞型與分級；血液強散射，血管內成像要沖洗造影劑。含意：OCT 與活檢是互補而非替代——OCT 回答「結構在哪一層、多厚」，病理回答「細胞是甚麼」。影像模態的競爭多數是這種錯位互補，而非贏家通吃。

---

## 10 個深度問題

1. 為何 180° 脈衝能逆轉靜態場不均勻的去相位，卻逆轉不了真正的 T2？兩者在「相位記憶」上有何本質分別？
2. 若把 TR 由 500 ms 延長至 3000 ms，T1 加權影像中脂肪與腦脊液的亮度對比會如何變化？用指數回復量化。
3. k 空間中心置零與外圍置零，影像偽影有何不同？為何前者看起來像「邊緣浮雕」而非單純變暗？
4. PET 解像度為何與 511 keV 光子波長幾乎無關？列出三個真正的限制因素並估算量級。
5. 兩位病人同一病灶 SUV 分別為 2.1 與 4.2，能否斷言後者「代謝活躍一倍」？列出至少三個混雜因素。
6. 隨機符合率隨活度如何縮放？為何注射劑量加倍不令影像質素加倍？
7. OCT 軸向解像度由光源頻寬決定、橫向解像度由聚焦決定——為何兩者可以解耦？這與顯微鏡有何不同？
8. 1.5 T 與 3 T 的化學位移偽影（脂肪—水頻差）相差多少 Hz？對讀片有何實際影響？
9. FDG-PET 中為何要等注射後約 60 分鐘才掃描？太早與太晚各有甚麼問題？
10. 若要成像「深 5 cm、解像度 100 μm、即時」的腦組織，三種模態各在哪一項指標上失敗？這說明甚麼普遍規律？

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

$$f_0 = \frac{\gamma}{2\pi} B_0, \qquad \omega_0 = \gamma B_0$$

其中 $\gamma$ 為旋磁比（gyromagnetic ratio），¹H 的 $\gamma/2\pi = 42.58$ MHz/T；$f_0$ 單位 Hz，$\omega_0$ 單位 rad/s。數值例：$B_0 = 3.0$ T 時 $f_0 = 127.7$ MHz（Q1）；場不均勻 ±5 ppm 於 1.5 T 造成 $\Delta f = \pm319$ Hz（Q11 修正值），這已與每像素頻寬（典型約 100–500 Hz/pixel）同量級，所以勻場（shimming）不好會直接造成幾何扭曲與訊號丟失。真實案例：功能 MRI 的 EPI 序列對場不均勻極敏感，耳道與額竇附近的磁敏感界面造成訊號丟失，正是 T2* 縮短與像素位移的臨床表現。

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

$$M_z(t) = M_0\left(1 - e^{-t/T_1}\right), \qquad M_{xy}(t) = M_0\, e^{-t/T_2}$$

變量定義：$M_0$ 為熱平衡磁化（正比於質子密度與 $B_0$），$t$ 為脈衝後時間。自旋回波訊號近似 $S \propto \rho\,(1-e^{-TR/T_1})\,e^{-TE/T_2}$，$\rho$ 為質子密度。數值例：TR = 500 ms 時脂肪（T1 ≈ 250 ms）回復 $1-e^{-2} = 86\%$，腦脊液（T1 ≈ 4000 ms）只回復 $1-e^{-0.125} = 12\%$，故 T1 加權脂肪亮、腦脊液暗（Q9）；TE = 100 ms 時腦脊液（T2 ≈ 2000 ms）保留 $e^{-0.05} = 95\%$，肌肉（T2 ≈ 50 ms）只剩 $e^{-2} = 14\%$，故 T2 加權水亮。真實案例：急性腦梗塞的擴散加權成像（diffusion-weighted imaging, DWI）在 T2 對比之上再疊加水分子擴散受限的訊號，數分鐘內即可顯影，遠早於 CT。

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

數值例：FOV = 240 mm、矩陣 256 × 256，像素 0.94 mm；若只採中心一半 k 空間（128 行）再補零，名義像素不變但有效解像度降為約 1.9 mm，影像變糊；若只採外圍一半並把中心置零，影像平均值歸零、只剩邊緣，且出現振鈴。真實案例：壓縮感知（compressed sensing）利用影像在小波域的稀疏性，隨機欠採 k 空間至約 25–40% 仍可重建，已用於心臟與肝臟快速成像；但它欠採的是「可由先驗補回」的資訊，與 Q12 把中心整塊刪走完全不同——中心資訊無可替代。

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

$$\text{SUV} = \frac{r_{\text{tissue}}}{D_{\text{inj}}/W}, \qquad R_{\text{random}} = 2\tau\, N_1 N_2$$

變量定義：$r_{\text{tissue}}$ 為組織活度濃度（kBq/g），$D_{\text{inj}}$ 為注射活度（kBq），$W$ 為體重（g）；$R_{\text{random}}$ 為隨機符合率，$\tau$ 為符合時間窗半寬，$N_1, N_2$ 為兩探測器單計數率。數值例：Q5 得 SUV = 1.73，Q13 得 2.11；隨機符合率正比於兩單計數率之積，即正比於活度平方，而真符合只正比於活度——劑量加倍，隨機噪聲相對變差。真實案例：飛行時間 PET 量度兩光子到達時間差約 200 ps，對應 LOR 上約 3 cm 的定位不確定度收窄，顯著改善大體型病人 SNR。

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

$$\delta z \approx \frac{2\ln 2}{\pi}\cdot\frac{\lambda_0^2}{\Delta\lambda} \approx 0.44\,\frac{\lambda_0^2}{\Delta\lambda}$$

變量定義：$\delta z$ 為空氣中軸向解像度，$\lambda_0$ 為中心波長，$\Delta\lambda$ 為光源頻寬（半高全寬）；組織中再除以折射率 $n \approx 1.38$。數值例：$\lambda_0 = 840$ nm、$\Delta\lambda = 50$ nm 得 $\delta z \approx 6.2\ \mu\text{m}$（空氣）、組織中約 4.5 μm；若頻寬增至 100 nm，解像度改善至約 3.1 μm。橫向解像度則由聚焦光斑決定，與軸向完全解耦——這是 OCT 與顯微鏡最不同之處。真實案例：眼科 OCT 在門診數秒內掃出視網膜十層結構，黃斑水腫與青光眼神經纖維層變薄的監測已成為標準流程，完全無創、無輻射。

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

## 詳解 2 TR 延長對 T1 對比的量化影響

脂肪 T1 ≈ 250 ms、腦脊液 T1 ≈ 4000 ms。TR = 500 ms：脂肪回復 $1-e^{-2}=86\%$，腦脊液 $1-e^{-0.125}=12\%$，比值約 7.3 倍，對比強烈。TR = 3000 ms：脂肪 $1-e^{-12}\approx100\%$，腦脊液 $1-e^{-0.75}=53\%$，比值降至約 1.9 倍。TR 愈長，兩者都趨近完全回復，T1 對比消失，影像轉為質子密度加權。臨床含意：T1 加權必須用短 TR「故意不讓慢組織回復」，對比來自未回復的差異；這也是為何注射釓造影劑縮短病灶 T1 後，病灶在短 TR 影像上變亮。

## 詳解 3 k 空間中心與外圍置零的偽影分別

中心置零是高通濾波：影像直流與低頻成分消失，平均亮度歸零，大面積均勻區變黑，只剩邊緣以正負振盪（振鈴）形式保留，看起來像浮雕。外圍置零是低通濾波：等效於影像與寬 sinc 函數卷積，邊緣變糊、小結構消失，但整體亮度與對比保留。分別的根源：傅里葉域的乘法等於影像域的卷積，高通核是「中心正、周圍負」的邊緣偵測器，低通核是平滑平均。記住這一點，Q12 與一切濾波偽影題都可現場推導。

## 詳解 4 PET 解像度的真正限制

511 keV 光子波長 $\lambda = hc/E \approx 2.4$ pm，比解像度小六個數量級，衍射完全不是瓶頸。真正的三項限制：其一，正電子射程——湮滅點偏離衰變點，¹⁸F 約 0.5 mm、⁶⁸Ga 約 1–2 mm、⁸²Rb 數 mm；其二，非共線性——湮滅時電子對仍有殘餘動量，光子夾角偏離 180° 約 0.25°，在直徑 80 cm 掃描器上貢獻約 1.8 mm；其三，探測器晶體尺寸——臨床約 4 mm，是目前主導項。三者以平方和開根號合成，臨床全身 PET 解像度約 4–5 mm，專用腦 PET 可達約 2–3 mm。

## 詳解 5 SUV 2.1 與 4.2 能否直接比較

不能直接斷言代謝相差一倍。混雜因素至少包括：注射後攝取時間不同（腫瘤 SUV 隨時間上升，60 與 90 分鐘可差 10–20%）；血糖水平（高血糖與 FDG 競爭，壓低腫瘤攝取）；體組成（SUV 以總體重歸一，脂肪攝取低，肥胖者被高估，應用 SUL）；重建參數與部分容積效應（小病灶 SUV 被低估，點擴散函數建模又會抬高 SUVmax）；以及病灶本身是炎症而非腫瘤。正確做法：同一病人、同一掃描器、同一協議下縱向比較，並報告攝取時間與血糖。

## 詳解 6 隨機符合的平方律與劑量取捨

隨機符合率 $R = 2\tau N_1 N_2$，單計數率 $N$ 正比於活度 $A$，故 $R \propto A^2$；真符合率只正比於 $A$。劑量加倍：真事件加倍（SNR 理想上改善 $\sqrt{2}$ 倍），但隨機事件變四倍，散射與死時間亦上升，淨噪聲等效計數率（noise-equivalent count rate, NECR）存在峰值，超過峰值再加劑量反而變差。這解釋了為何 PET 劑量有最佳工作點，也解釋了縮短符合時間窗（更快閃爍晶體如 LSO/LYSO、飛行時間技術）為何如此值錢：$\tau$ 減半，隨機符合直接減半。

## 詳解 7 OCT 軸向與橫向解像度為何解耦

OCT 的軸向資訊來自干涉：深度由光程差編碼，解像度由相干長度（即頻寬）決定，與聚焦無關。橫向資訊來自光束掃描位置，解像度由聚焦光斑大小決定，與頻寬無關。兩條資訊通道物理上獨立，故可同時做到軸向 5 μm、橫向 15 μm，或用寬頻光源把軸向壓到 3 μm 而不動光學聚焦。顯微鏡則不同：軸向（景深）與橫向解像度都由數值孔徑決定，互相牽制。解耦的代價是 OCT 必須逐點掃描橫向位置，成像速度受掃描鏡與探測器讀出限制。

## 詳解 8 化學位移偽影的場強依賴

脂肪與水質子的共振頻率相差約 3.5 ppm。1.5 T 時 $f_0 = 63.87$ MHz，頻差約 $3.5\times10^{-6}\times63.87\times10^6 \approx 224$ Hz；3 T 時約 448 Hz。頻率編碼把頻差誤讀為位置差：若每像素頻寬 200 Hz/pixel，1.5 T 時脂肪影像偏移約 1.1 像素，3 T 時約 2.2 像素，在腎臟、眼眶等脂肪—水界面形成黑白邊。對策：提高讀出頻寬（代價是 SNR 下降）、脂肪抑制（fat saturation）或 Dixon 水脂分離。場強翻倍不只帶來 SNR，也把所有以 ppm 計的效應（化學位移、磁敏感）以 Hz 計翻倍。

## 詳解 9 FDG 攝取時間的取捨

FDG 注射後先隨血液分佈，再被細胞攝取並磷酸化「困住」（metabolic trapping）。太早掃描（< 45 分鐘）：血池與正常組織背景仍高，腫瘤對比未建立，SUV 低估且不穩定。約 60 分鐘是腫瘤攝取與背景清除的實用平衡點，成為標準協議。太晚（> 90–120 分鐘）：腫瘤 SUV 繼續緩升、對比或更好，但 ¹⁸F 半衰期 110 分鐘令計數率衰減、噪聲上升，病人亦更難保持不動；延遲顯像偶用於區分炎症與腫瘤（腫瘤 SUV 隨時間升、炎症趨平或降），但必須與基線同協議比較才有意義。

## 詳解 10 解像度、深度、速度的普遍取捨

目標「深 5 cm、100 μm、即時」：MRI 深度無限、速度可即時，但 100 μm 體素的訊號體積比臨床 1 mm 體素小約 1000 倍，SNR 崩潰——失敗在靈敏度。PET 深度無限，但解像度下限約 4 mm 且需數分鐘採集——失敗在解像度與速度。OCT 解像度達標、即時，但光在組織散射令穿透僅 1–3 mm——失敗在深度。這反映普遍規律：穿透深度、解像度、靈敏度／速度三者受物理定律（衰減、衍射、噪聲統計）共同約束，模態選擇本質是在這張取捨面上選點，而非尋找全能儀器；多模態融合（PET/CT、PET/MR）正是承認這一點後的工程答案。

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
2. **Q4**：以為 PET 解像度受 511 keV 波長（約 2.4 pm）限制；真正限制是正電子射程、非共線性與探測器尺寸。
3. **Q5/Q13**：SUV 單位混亂，370 MBq 必須換算為 370,000 kBq 才與 kBq/g 相除。
4. **Q11**：把角頻率變化 $\Delta\omega \approx 2000$ rad/s 誤作頻率變化；正確 $\Delta f \approx 319$ Hz，相差 $2\pi$ 倍。
5. **Q15**：以為 OCT 像超聲波量飛行時間；1 mm 往返僅約 6.7 ps（皮秒），電子無法量度，必須用干涉法。
6. **Q6**：忘記梯度回波量 T2*、自旋回波量 T2；TE >> T2 時兩者訊號都趨零，但原因與可逆性不同。
7. **Q12**：以為 k 空間某點對應影像某像素；實際上每一點貢獻全圖，中心管對比、外圍管細節。

## 自測清單 Self-Check

- [ ] 能默寫拉莫方程並在 1.5 T、3 T、7 T 之間換算頻率與 ppm 頻差
- [ ] 能用指數函數量化 TR、TE 如何生成 T1／T2 對比（脂肪、肌肉、腦脊液）
- [ ] 能解釋 180° 脈衝重聚甚麼、不能重聚甚麼，並聯繫 T2 與 T2*
- [ ] 能畫出 k 空間中心／外圍置零的影像後果並用卷積解釋
- [ ] 能計算 SUV 並列出至少三個令 SUV 不可跨中心比較的因素
- [ ] 能區分真、散射、隨機符合，並寫出隨機符合的平方律
- [ ] 能用相干長度公式估算 OCT 軸向解像度，並解釋飛行時間法為何不可行
- [ ] 能在「深度—解像度—速度／靈敏度」取捨面上為臨床問題選模態並辯護
