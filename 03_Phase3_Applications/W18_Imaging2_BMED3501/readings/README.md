# Week 18 Readings — Medical Imaging II (MRI, Nuclear, and Optical Imaging)
# 第 18 週閱讀指南：醫學影像 II（磁共振、核醫學與光學影像）

> 課程定位 Course identity：HKU SBME BMED3501 Medical Imaging 與 BMED3504 Molecular Imaging。
> 本週不是把三種儀器背成三張清單，而是學會用同一條問題鏈閱讀任何影像模態：
> 訊號從哪裏來、怎樣編碼位置、對比從何而生、噪聲與偽影怎樣限制定量、臨床決策因此改變甚麼。
> This annotated reading guide preserves the original textbooks, papers and objectives,
> and turns them into a mechanism-first route through MRI, PET/SPECT and optical imaging.

---

## 如何使用本閱讀指南 How to Use This Guide

建議分三遍閱讀。第一遍只讀每節的「帶走一句話」，建立地圖；第二遍跟著方程做數值例子；
第三遍合上書回答「10 個深度問題」，再對照「詳解 1–10」檢查推理漏洞。

- 第一遍 Map：核心心智模型、術語表、三本教材的章節對照。
- 第二遍 Mechanism：Deep Dive 1–5，每節完成一個手算例子。
- 第三遍 Transfer：把同一病人情境分別用 MRI、PET、OCT 回答，寫出各自不能回答甚麼。
- 閱讀紀律：遇到「高解像度」「高靈敏度」等形容詞，立刻追問單位、數值、比較對象與代價。

```mermaid
mindmap
  root((Week 18 Imaging))
    MRI
      Larmor precession
      T1 and T2 contrast
      K-space encoding
    Nuclear
      PET coincidence
      SPECT collimation
      SUV quantification
    Optical
      OCT interferometry
      Fluorescence
      Near infrared window
    Translation
      Sensitivity
      Resolution
      Safety and cost
```

---

## 原始閱讀清單與註釋 Annotated Reading List

### 主教材 Primary Textbooks

1. **McRobbie 2017** — D. W. McRobbie, E. A. Moore, M. J. Graves and M. R. Prince,
   *MRI from Picture to Proton*, 3rd ed., Cambridge University Press, ISBN 978-1107707025。
   - Chapters 1–4：MRI 物理、Larmor 進動、射頻脈衝、Bloch 方程。先讀，否則後面全是名詞。
   - Chapters 5–8：弛豫機制、T1、T2、T2* 與影像對比。本週最值得精讀的部分。
   - Chapters 9–12：k 空間、影像編碼、脈衝序列。把「梯度」理解為給自旋寫地址。
   - Chapters 13–15：硬件、偽影、進階技術。考試常以偽影反推序列參數。
   - 註釋：此書強項是由臨床圖像倒推質子物理；弱項是數學推導較克制，需配合方程練習。

2. **Cherry 2012** — S. R. Cherry, J. A. Sorenson and M. E. Phelps,
   *Physics in Nuclear Medicine*, 4th ed., Elsevier/Saunders, ISBN 978-1451118381。
   - Chapters 1–4：放射性、衰變模式、放射藥物。先分清物理半衰期與生物清除。
   - Chapters 5–8：伽馬相機、PET、SPECT 物理。重點是準直與巧合偵測的取捨。
   - Chapters 9–12：影像重建、定量影像、SUV。不要把 SUV 當成絕對真相。
   - 註釋：此書把探測器物理與臨床定量連起來；讀時要不斷追問衰減、散射與部分容積效應。

### HKU 課程材料 Course Materials

- **BMED3501** — Medical Imaging，HKU SBME 課程大綱。
- **BMED3504** — Molecular Imaging，HKU SBME 課程大綱。
- Week 18 對齊主題：MRI 物理、PET/SPECT 核影像、光學影像，包括 PET、OCT 與螢光成像。

### 經典論文 Key Papers

1. **Lauterbur 1973**，“Image formation by induced local interactions: Examples employing
   nuclear magnetic resonance”，*Nature* 242, 190–191。把梯度磁場變成空間編碼，2003 年諾貝爾獎工作之一。
2. **Mansfield 1977**，“Multi-planar image formation using NMR spin echoes”，
   *Journal of Physics C* 10, L55–L58。回波平面成像 EPI 的源頭，速度來自一次激發讀完整個 k 空間。
3. **Phelps 1975**，“Application of annihilation coincidence detection to transaxial
   reconstruction tomography”，*Journal of Nuclear Medicine* 16, 210–224。PET 巧合偵測與重建的奠基論文。
4. **Huang 1991**，“Optical coherence tomography”，*Science* 254, 1178–1181。
   低相干干涉把光的飛行時間變成深度，開創 OCT。

### 線上資源 Online Resources

- MR-TIP：MRI 病例與物理，適合把序列名稱對應到真實圖像外觀。
- ISMRM：MRI 安全指引，查植入物、比吸收率 SAR 與梯度噪聲時以官方文件為準。
- Radiology Key：核醫學物理，適合複習伽馬相機與重建術語，但不能取代 Cherry 2012 的推導。

### 學習目標 Learning Objectives

完成本週後，學生應能：解釋 Larmor 進動與 MRI 訊號來源；描述 T1/T2 對比；
解釋 k 空間與傅里葉變換；比較 PET 與 SPECT；計算 SUV；描述 OCT、螢光與近紅外成像；
比較三種模態的靈敏度、解像度與臨床用途；討論分子影像探針的靶向機制。

---

## 中英對照術語表 Bilingual Terminology

| 中文 | English | 一句話定義 |
|---|---|---|
| 拉莫進動 | Larmor precession | 磁化矢量繞主磁場進動，頻率正比於磁場 |
| 縱向弛豫 | Longitudinal relaxation, T1 | 磁化沿主磁場恢復的時間常數 |
| 橫向弛豫 | Transverse relaxation, T2 | 橫向相位一致性喪失的時間常數 |
| 射頻脈衝 | Radiofrequency pulse | 把磁化翻轉到橫向平面的共振激發 |
| k 空間 | K-space | MRI 原始數據的空間頻率域 |
| 梯度磁場 | Gradient field | 令共振頻率隨位置線性改變的磁場 |
| 標準攝取值 | Standardized uptake value, SUV | 病灶濃度除以按體重歸一的注射劑量 |
| 巧合偵測 | Coincidence detection | 同時探測一對 511 keV 湮滅光子 |
| 準直器 | Collimator | 只讓特定方向光子通過的鉛柵 |
| 衰減校正 | Attenuation correction | 補償光子穿過組織時被吸收的損失 |
| 部分容積效應 | Partial volume effect | 小病灶訊號被周圍組織平均而低估 |
| 光學相干斷層掃描 | Optical coherence tomography, OCT | 以低相干干涉測量組織深度反射 |
| 螢光成像 | Fluorescence imaging | 激發光使探針發射較長波長光 |
| 近紅外窗口 | Near-infrared window | 組織吸收與散射相對低的波段 |
| 分子探針 | Molecular probe | 帶有靶向基團與可探測訊號的分子 |
| 比吸收率 | Specific absorption rate, SAR | 射頻能量在組織中沉積的功率密度 |

---

## 5 個核心心智模型

### 模型 1：共振是選擇性對話 — Bloch 1946 與 Lauterbur 1973

- 學者與年份：Bloch 1946 建立核磁共振與弛豫的宏觀描述；Lauterbur 1973 加上梯度編碼成像。
- 機制 Mechanism：質子在主磁場 B0 中以 Larmor 頻率進動；只有同頻的射頻脈衝能有效翻轉磁化。
  梯度令不同位置有不同頻率，於是「頻率」同時是「地址」。
- BME 應用：1.5 T 時質子頻率約 63.9 MHz，3 T 約 127.7 MHz；選層、頻率編碼、化學位移都由此而生。
- 具體數字：旋磁比 γ/2π = 42.58 MHz/T。梯度 10 mT/m、視野 0.25 m 時，
  頻率跨度約 42.58 × 0.010 × 0.25 = 0.106 MHz，即 106 kHz 接收帶寬量級。
- 閱讀提示：讀 McRobbie 2017 Chapters 1–4 時，把每個脈衝都問成「翻轉多少、繞哪條軸、持續多久」。

### 模型 2：對比來自時間常數的競賽 — Hahn 1950

- 學者與年份：Hahn 1950 發現自旋回波，證明部分失相可被 180 度脈衝逆轉。
- 機制：T1 是能量交換與縱向恢復，T2 是自旋間相位散失，T2* 再加上主磁場不均勻造成的額外失相。
  重複時間 TR 與回波時間 TE 決定哪一種差異被放大。
- BME 應用：短 TR、短 TE 偏 T1 加權，脂肪亮、腦脊液暗；長 TR、長 TE 偏 T2 加權，液體亮、水腫顯眼。
- 具體數字：1.5 T 腦白質 T1 約 600 ms、灰質約 900 ms、腦脊液約 4000 ms；
  T2 則分別約 80 ms、100 ms、2000 ms 量級。TR = 500 ms 時腦脊液幾乎未恢復，故在 T1 圖上很暗。
- 閱讀提示：不要背「T1 圖脂肪白」；要能由恢復曲線在給定 TR 的高度推出亮度排序。

### 模型 3：k 空間是圖像的頻率食譜 — Mansfield 1977

- 學者與年份：Mansfield 1977 的 EPI 把快速梯度切換推向一次激發採集多行 k 空間。
- 機制：梯度面積決定 k 空間位置；中心決定對比與整體訊噪比，邊緣決定細節與邊界銳利度。
  傅里葉逆變換把空間頻率還原成像素。
- BME 應用：截斷 k 空間邊緣會模糊並產生振鈴；中心採集錯誤則整幅圖對比錯誤、出現重影。
- 具體數字：256 × 256 矩陣、TR = 2000 ms 的常規自旋回波若逐行採集，
  理想時間約 256 × 2 s = 512 s；EPI 可在約 50–100 ms 讀出一幅圖，代價是畸變與 T2* 模糊。
- 閱讀提示：看到運動偽影先想相位編碼方向，因為逐行採集的時間差主要沿該方向顯現。

### 模型 4：PET 用幾何換靈敏度，SPECT 用準直換方向 — Phelps 1975

- 學者與年份：Phelps 1975 把正電子湮滅巧合偵測用於斷層重建。
- 機制：正電子與電子湮滅產生兩個近乎反向的 511 keV 光子；同時探測定義一條反應線，
  無需鉛準直器吸收大部分光子。SPECT 則靠準直器選方向，絕大多數光子被丟棄。
- BME 應用：PET 靈敏度通常比 SPECT 高約 2–3 個數量級，適合 FDG 腫瘤、腦與心肌代謝成像；
  SPECT 成本較低、示蹤劑半衰期較長，適合灌注與骨掃描等場景。
- 具體數字：18F 半衰期約 110 分鐘；注射 370 MBq 後等待 60 分鐘，剩餘比例約 0.69，
  即約 255 MBq 尚未衰變，還未計生物排泄。PET 空間解像度臨床約 4–6 mm，SPECT 約 8–15 mm。
- 閱讀提示：比較模態時同時寫靈敏度、解像度、輻射劑量、示蹤劑供應鏈，缺一不可。

### 模型 5：光學成像用相干與波長換微米細節 — Huang 1991

- 學者與年份：Huang 1991 提出 OCT；其後近紅外螢光把分子靶向帶進手術導航。
- 機制：OCT 以寬頻低相干光干涉，只讓光程差在相干長度內的反射形成訊號，
  因此深度解像度由光源帶寬決定。螢光則靠激發與發射波長分離讀出探針濃度。
- BME 應用：眼科視網膜 OCT 軸向解像度約 5–10 μm，穿透約 1–2 mm；
  近紅外螢光穿透可達厘米量級但解像度差得多，適合術中邊界與淋巴結定位。
- 具體數字：中心波長 840 nm、帶寬 50 nm 的光源，空氣中軸向解像度約 6.2 μm；
  帶寬加倍，解像度約減半。這是「更寬頻、更精細」的直接後果。
- 閱讀提示：光學模態的敵人是散射；任何「深層高解像光學成像」宣稱都要追問散射怎樣被處理。

```mermaid
flowchart LR
  A[Signal source] --> B[Spatial encoding]
  B --> C[Detector]
  C --> D[Reconstruction]
  D --> E[Contrast and quantification]
  E --> F[Clinical decision]
  F --> G[Check artefact and bias]
  G --> B
```

---

## 3 個根本分歧

### 分歧 1：更高主磁場是否必然帶來更好 MRI？

- 正方最強論證：訊噪比大致隨 B0 上升，7 T 可分辨皮質層與小血管，
  化學位移與磁化率對比更強，頻譜解像度更高。
- 反方最強論證：T1 變長、射頻波長在組織中變短導致 B1 不均勻、SAR 上升、
  磁化率偽影與植入物風險增加；許多臨床問題在 1.5 T 已足夠且更穩健。
- 含意 Implication：選場強是任務優化，不是軍備競賽。問「哪個診斷決策會因 7 T 而改變」，
  而非「哪台機器數字更大」。閱讀硬件章節時把每個增益配一個代價。

### 分歧 2：PET 定量應否以 SUV 作為主要終點？

- 正方最強論證：SUV 簡單、可跨中心比較、與治療反應相關，SUVmax 對重建參數相對穩健，
  已嵌入許多療效評估流程。
- 反方最強論證：SUV 受攝取時間、血糖、體重組成、重建、部分容積效應影響；
  同一病灶可因掃描延遲 30 分鐘而改變一至兩成，SUVmax 又對噪聲敏感。
- 含意：報告 SUV 必須同時報告注射劑量、攝取時間、血糖、重建方法與病灶大小；
  研究級定量應考慮 SUVpeak、代謝腫瘤體積或動力學模型，而非單一最大值。

### 分歧 3：分子影像的未來在全身深層探測，還是術中即時導航？

- 正方深層派：PET/MRI 已能全身定量分子過程，探針靈敏度達皮摩爾量級，
  適合早期診斷、療效預測與藥物開發。
- 正方術中派：光學螢光即時、便宜、無輻射，能在切除當下回答「邊界在哪」，
  這是全身掃描無法替代的時間價值。
- 含意：兩者回答不同問題。把探針設計、監管、成本與臨床工作流一起評估，
  不要用解像度單一指標裁決。BMED3504 的閱讀應特別留意探針從動物到人的轉化鴻溝。

```mermaid
graph TD
  A[Imaging choice] --> B[Higher field MRI]
  A --> C[Robust 1.5T MRI]
  A --> D[PET quantification]
  A --> E[Optical guidance]
  B --> F[Detail versus artefact]
  C --> F
  D --> G[Sensitivity versus dose]
  E --> H[Speed versus depth]
```

---

## 10 個深度問題

1. 為甚麼 MRI 訊號主要來自水與脂肪的質子，而非人體中含量更高的其他原子核？
2. 若把 TR 從 500 ms 延長到 4000 ms、TE 保持短，T1 對比為何消失？用恢復分數證明。
3. 自旋回波的 180 度脈衝能逆轉甚麼失相、不能逆轉甚麼？這如何區分 T2 與 T2*？
4. k 空間中心與邊緣各被污染時，圖像分別怎樣壞？為甚麼運動偽影常沿相位編碼方向？
5. PET 為何不需要準直器仍能定位？隨機巧合與散射巧合怎樣侵蝕這份幾何優勢？
6. 一個 SUV = 8 的病灶，在甚麼條件下可能只是測量偏差而非高代謝？列出可核查清單。
7. SPECT 的靈敏度損失主要發生在哪一步？為甚麼提高注射劑量不能無限補償？
8. OCT 軸向解像度為何由帶寬而非物鏡數值孔徑主導？橫向解像度又由甚麼決定？
9. 近紅外螢光為何穿透較深卻難以定量？吸收、散射與自體螢光各扮演甚麼角色？
10. 給同一名疑似腫瘤復發病人，怎樣在 MRI、PET/CT 與術中螢光之間分工，而非三選一？

---

## Deep Dive 1 拉莫進動與選層：頻率即地址

中文解釋：主磁場把原本隨機指向的質子磁矩整理出微小淨磁化。射頻脈衝不是「照亮」組織，
而是與進動同頻的旋轉磁場，把淨磁化扳離平衡。梯度加入後，每個位置的共振頻率不同，
選層脈衝的頻帶便只翻轉一層自旋。

English mechanism: resonance is frequency-selective excitation. A gradient converts
position into frequency, so slice selection, frequency encoding and chemical shift
are the same physics viewed from three directions.

核心方程 Larmor equation：

$$
f_0 = \frac{\gamma}{2\pi} B_0
$$

變量定義：f0 是共振頻率，單位 Hz；γ/2π 對質子約 42.58 MHz/T；B0 是主磁場，單位 T。
數值例子：B0 = 3 T 時 f0 = 42.58 × 3 = 127.74 MHz。若選層梯度為 10 mT/m、
射頻帶寬為 1.278 kHz，層厚 Δz = 1278 / (42.58e6 × 0.010) ≈ 0.003 m，即 3 mm。
帶寬加倍而梯度不變，層厚加倍；這就是序列設計的基本交換。

真實案例：脂肪與水的化學位移約 3.5 ppm。3 T 時頻差約 127.74 MHz × 3.5e-6 ≈ 447 Hz。
若每像素帶寬只有 200 Hz，脂肪訊號會錯位約 2.2 像素，在腎臟或眼眶邊界形成亮暗邊。
提高帶寬可減錯位，卻降低訊噪比；放射科醫生看到的「邊界」有一部分是頻率帳本。

```mermaid
sequenceDiagram
  participant RF as RF pulse
  participant Spin as Proton spins
  participant Grad as Gradient
  participant Coil as Receive coil
  RF->>Spin: Excite at Larmor frequency
  Grad->>Spin: Encode position as frequency
  Spin-->>Coil: Emit decaying signal
  Coil->>Coil: Digitise and fill k-space
```

## Deep Dive 2 T1、T2 與對比設計：把時間常數變成亮度

中文解釋：90 度脈衝後，縱向磁化按 T1 恢復，橫向磁化按 T2 衰減。
序列設計師用 TR 決定「恢復了多少才再激發」，用 TE 決定「等多久才讀訊號」。
對比不是組織的固有顏色，而是採樣時刻的函數。

English mechanism: contrast is sampled relaxation. Change TR or TE and the same
tissue pair can reverse brightness without any change in anatomy.

自旋回波訊號近似方程：

$$
S \propto \rho \left(1-e^{-TR/T_1}\right) e^{-TE/T_2}
$$

變量定義：S 是訊號強度；ρ 是質子密度；TR 是重複時間；TE 是回波時間；
T1、T2 分別是縱向與橫向弛豫時間。數值例子：白質 T1 = 600 ms、腦脊液 T1 = 4000 ms，
TR = 500 ms 時恢復分數分別為 1 − e^(−0.833) = 0.565 與 1 − e^(−0.125) = 0.118，
白質約亮 4.8 倍。若 TR = 4000 ms，兩者分別為 0.999 與 0.632，差距大幅縮小。
再取 TE = 100 ms，白質 T2 = 80 ms 衰減至 e^(−1.25) = 0.287，
腦脊液 T2 = 2000 ms 仍有 e^(−0.05) = 0.951，於是 T2 加權下液體反超。

真實案例：急性腦梗塞在擴散加權成像數分鐘內變亮，早於常規 T2 變化；
而血管源性水腫在 T2/FLAIR 顯眼，FLAIR 用反轉恢復壓掉腦脊液，
避免腦室旁病灶被亮液體淹沒。讀圖時先報序列，再報亮度，順序不可倒置。

```mermaid
stateDiagram-v2
  [*] --> Equilibrium
  Equilibrium --> Excited: RF pulse
  Excited --> Dephasing: T2 decay
  Dephasing --> Echo: Refocusing pulse
  Echo --> Recovering: T1 recovery
  Recovering --> Equilibrium: Wait TR
```

## Deep Dive 3 k 空間與重建：先寫頻率，再看圖像

中文解釋：MRI 採集的不是像素，而是空間頻率樣本。相位編碼梯度逐行改變，
頻率編碼在讀出期間連續採集；填滿 k 空間後做二維傅里葉逆變換得到圖像。
理解這一點，偽影便從玄學變成可定位的數據錯誤。

English mechanism: every gradient moment moves the acquisition point in k-space.
The image is the inverse Fourier transform of that sampled frequency grid.

k 空間位置方程：

$$
k_x = \frac{\gamma}{2\pi} \int G_x(t)\,dt
$$

變量定義：kx 是 x 方向空間頻率，單位 cycles/m；Gx 是 x 梯度強度，單位 T/m；
積分是梯度面積。數值例子：γ/2π = 42.58 MHz/T，梯度 20 mT/m 持續 1 ms，
kx = 42.58e6 × 0.020 × 0.001 = 851.6 cycles/m，對應波長約 1.17 mm。
要分辨約 1 mm 細節，k 空間必須延伸到此量級；視野 256 mm、256 矩陣時像素為 1 mm，
與此一致。縮小視野而不改矩陣，像素變小但訊噪比下降、折疊風險上升。

真實案例：EPI 快速切換梯度在一次激發內走完 k 空間，功能 MRI 因此能每 2 秒採一幅全腦圖；
代價是磁化率差異造成幾何畸變，額竇附近的腦區被拉伸。Mansfield 1977 的速度
與現代 fMRI 的畸變，是同一設計選擇的兩面。

```mermaid
flowchart TD
  A[Excite slice] --> B[Phase encode row]
  B --> C[Read frequency line]
  C --> D{All rows done}
  D -->|No| B
  D -->|Yes| E[Inverse Fourier transform]
  E --> F[Image pixels]
```

## Deep Dive 4 PET 與 SPECT：巧合、準直與 SUV 定量

中文解釋：PET 的定位來自兩個光子的連線，SPECT 的定位來自鉛孔的方向。
前者把幾何交給物理事件，後者把幾何交給機械遮擋；靈敏度差距由此而生。
定量則還要穿過衰減、散射、隨機巧合與部分容積四道關卡。

English mechanism: PET defines a line of response by coincidence timing.
SPECT defines direction by absorbing almost every photon that disagrees.

SUV 方程：

$$
\mathrm{SUV} = \frac{C_{\mathrm{tissue}}}{D_{\mathrm{injected}} / W}
$$

變量定義：C_tissue 是病灶放射性濃度，單位 kBq/mL；D_injected 是經衰變校正的注射劑量，
單位 kBq；W 是體重，單位 g，近似把全身平均濃度作分母。
數值例子：注射 300 MBq、體重 60 kg，分母為 300000 kBq / 60000 g = 5 kBq/g；
病灶濃度 40 kBq/mL 時 SUV = 40 / 5 = 8.0。若實際攝取時間由 60 分鐘延至 90 分鐘，
腫瘤 FDG 仍在累積而背景清除，SUV 可上升一至兩成，跨次比較必須鎖定時間窗。

放射性衰變方程同時支配排程：

$$
A(t) = A_0 \left(\frac{1}{2}\right)^{t/T_{1/2}}
$$

變量定義：A(t) 是 t 時刻活度，A0 是初始活度，T1/2 是物理半衰期。
18F 的 T1/2 約 110 分鐘，延遲 110 分鐘活度減半；回旋加速器生產、運輸與病人排程
因此是一個衰變時鐘下的物流問題。Cherry 2012 的定量章節要與此方程一起讀。

真實案例：肺結節 FDG PET 中，8 mm 病灶因部分容積效應 SUV 被低估，
可能低於傳統 2.5 閾值卻仍是惡性；呼吸運動再把訊號攤開。臨床結論必須結合 CT 形態、
病灶大小與病史，不能讓單一數字越權。

```mermaid
classDiagram
  class PET {
    +coincidence detection
    +high sensitivity
    +511 keV photons
  }
  class SPECT {
    +collimator
    +lower sensitivity
    +longer lived tracers
  }
  class Quantification {
    +attenuation correction
    +scatter correction
    +SUV reporting
  }
  PET --> Quantification
  SPECT --> Quantification
```

## Deep Dive 5 OCT 與螢光：相干長度與近紅外窗口

中文解釋：OCT 不等光飛回來計時，而是用干涉挑出光程與參考臂相等的反射。
光源越寬頻，相干長度越短，深度切片越薄。螢光成像則不做深度切片，
而是讀探針發出的光，靈敏但受散射與吸收扭曲。

English mechanism: OCT gates depth by coherence length. Fluorescence reports
probe emission after excitation, with depth information blurred by scattering.

OCT 軸向解像度方程：

$$
\Delta z = \frac{2\ln 2}{\pi}\frac{\lambda_0^2}{\Delta\lambda}
$$

變量定義：Δz 是空氣中軸向解像度；λ0 是中心波長；Δλ 是光源帶寬，取半高全寬。
數值例子：λ0 = 840 nm、Δλ = 50 nm 時，
Δz = 0.441 × 840^2 / 50 nm ≈ 0.441 × 14112 nm ≈ 6223 nm，即約 6.2 μm。
在組織中除以折射率約 1.38，得約 4.5 μm。若帶寬增至 100 nm，解像度再減半。
橫向解像度則由聚焦光斑決定，提高數值孔徑可改善，卻縮短焦深，兩者需權衡。

真實案例：視網膜 OCT 能分辨約 250 μm 厚視網膜內的層狀結構，黃斑水腫的囊腔與
視網膜下液一目了然，改變了抗 VEGF 注射的隨訪方式。術中近紅外螢光則用於
前哨淋巴結與甲狀旁腺定位：它回答「在哪裏切」，不回答「濃度是多少」。

```mermaid
graph LR
  A[Broadband light] --> B[Beam splitter]
  B --> C[Reference arm]
  B --> D[Tissue sample]
  C --> E[Interference signal]
  D --> E
  E --> F[Depth profile]
  F --> G[OCT image]
```

---

## 模態比較總表 Modality Comparison

| 指標 | MRI | PET | SPECT | OCT | 近紅外螢光 |
|---|---|---|---|---|---|
| 主要訊號 | 質子磁化 | 湮滅光子對 | 單光子 | 反射干涉 | 探針發射光 |
| 空間解像度 | 約 0.5–1 mm | 約 4–6 mm | 約 8–15 mm | 軸向約 5–10 μm | 毫米至厘米 |
| 靈敏度 | 較低，毫摩爾量級 | 極高，皮摩爾量級 | 高，納摩爾量級 | 不適用於分子濃度 | 高但難定量 |
| 穿透深度 | 全身 | 全身 | 全身 | 約 1–2 mm | 厘米量級 |
| 輻射 | 無電離輻射 | 有 | 有 | 無 | 無 |
| 典型用途 | 腦、關節、軟組織 | 腫瘤代謝、腦、心臟 | 灌注、骨、甲狀腺 | 眼、皮膚、血管壁 | 術中導航 |
| 主要代價 | 時間、噪聲、植入物限制 | 成本、示蹤劑供應 | 解像度與靈敏度 | 穿透淺 | 散射與定量偏差 |

閱讀方法：先用臨床問題選行，再用物理限制淘汰。需要軟組織解剖選 MRI；
需要全身分子過程選 PET；需要微米層狀結構選 OCT；需要即時邊界選螢光。

---

## 詳解 1 為何訊號主要來自水與脂肪質子

人體約六成是水，每個水分子兩個氫核；脂肪含大量 CH2 基團。氫核自旋 1/2、
旋磁比高、天然豐度近 100%，三者相乘令訊號遠勝碳-13（豐度約 1.1%）與磷-31。
鈉-23 雖有訊號，濃度與靈敏度低得多，需專用線圈與長採集。
結論：MRI 圖本質上是水與脂肪質子的地圖，再被 T1、T2 與擴散等權重重新著色。

## 詳解 2 TR 延長令 T1 對比消失的證明

用恢復分數 1 − e^(−TR/T1)。TR = 500 ms 時白質（T1 = 600 ms）恢復 0.565，
腦脊液（T1 = 4000 ms）只恢復 0.118，比值約 4.8。TR = 4000 ms 時分別為 0.999 與 0.632，
比值降至 1.58；TR 趨向無限時兩者都趨向 1，比值趨向 1，T1 對比消失。
所以 T1 加權必須用短 TR 主動「未等恢復就再激發」，對比來自未完成程度的差異。

## 詳解 3 180 度脈衝能與不能逆轉的失相

靜態磁場不均勻令各位置進動頻率固定偏移，相位差隨時間線性累積；
180 度脈衝把相位翻轉，之後累積方向相反，在回波時刻重新對齊，這是 T2* 中可逆的部分。
隨機分子運動與自旋間相互作用造成的相位變化不可預測、不可逆，構成真正的 T2。
梯度回波沒有重聚脈衝，訊號按 T2* 衰減，故對出血、鐵沉積與磁化率界面特別敏感；
自旋回波則量到較純的 T2。Hahn 1950 的回波正是這條分界線的實驗證明。

## 詳解 4 k 空間中心與邊緣受污染的後果

中心是低空間頻率，決定整體亮度、對比與大部分訊噪比；中心一行錯誤會令全圖
出現條紋或重影、對比失真。邊緣是高空間頻率，決定邊界銳利度；邊緣缺失令圖像模糊、
邊界振鈴，但整體對比大致保留。相位編碼逐行採集、每行相隔一個 TR，
運動在行與行之間改變相位，傅里葉變換把錯誤攤到相位方向形成重影；
頻率方向在一行內快速讀完，運動影響小得多。交換相位與頻率方向可把重影移離病灶。

## 詳解 5 PET 無準直定位與兩類假巧合

正電子湮滅的兩個 511 keV 光子近乎背對背飛行；環形探測器同時記錄兩者，
連線即反應線，沿線位置再由飛行時間或重建分配。隨機巧合是兩個無關衰變的
光子偶然同窗，機率隨活度平方上升；散射巧合是光子在組織中康普頓散射後
改變方向，連線指向錯誤位置。兩者都加入背景、降低對比，需以延遲窗估計隨機、
以能量窗與模型校正散射。提高劑量會同時提高真巧合與隨機巧合，收益遞減。

## 詳解 6 SUV = 8 的偏差核查清單

逐項核查：攝取時間是否偏長；血糖是否偏低令腫瘤攝取相對上升；注射是否外滲
令實際劑量被高估或低估；體重是否因肥胖令分母失真，應否用瘦體重 SUV；
重建迭代次數與濾波是否改變峰值；病灶是否小於約兩倍系統解像度而受部分容積影響；
呼吸運動是否攤開訊號；衰減校正用的 CT 是否與 PET 錯位。
任一項成立，SUV = 8 都可能部分是測量系統的自傳，而非腫瘤代謝的自傳。

## 詳解 7 SPECT 靈敏度損失與劑量上限

損失主犯是準直器：為定義方向，它吸收絕大多數偏離孔道方向的光子，
只有約萬分之一量級的發射光子能通過並被探測。提高注射劑量可增加計數，
但受輻射劑量、探測器死時間、病人輻射防護與示蹤劑藥理量限制；
而且孔徑加大雖提高靈敏度，卻直接犧牲解像度。SPECT 的設計是在
靈敏度、解像度與劑量三者之間簽的妥協合約，Cherry 2012 的伽馬相機章節正是這份合約。

## 詳解 8 OCT 軸向與橫向解像度的不同主宰

軸向解像度由相干長度決定，相干長度反比於光源帶寬，故方程中只有 λ0 與 Δλ，
與物鏡無關。橫向解像度由聚焦光斑大小決定，約正比於 λ/NA，提高數值孔徑 NA
可縮小光斑，卻縮短焦深並減少可用成像範圍。掃頻 OCT 與譜域 OCT 以傅里葉變換
一次讀出整條深度剖面，速度遠勝逐點掃描的時域 OCT；Huang 1991 之後的發展
主要在採集速度與靈敏度，而非推翻相干門控原理。

## 詳解 9 近紅外螢光深而不準的原因

700–900 nm 近紅外窗口避開血紅蛋白與水的強吸收峰，散射亦隨波長增加而減弱，
光子可穿透厘米量級。但散射令光子路徑隨機化，表面亮度同時受深度、吸收、
散射、探針濃度與激發光強影響，單一亮度無法唯一反推濃度。
組織自體螢光加入背景，探針聚集又可能自淬滅。螢光因此擅長「有或無、在哪裏」，
不擅長「是多少」；定量研究需用多波長、時間分辨或模型反演，並報告不確定度。

## 詳解 10 同一病人的模態分工而非三選一

情境：結腸癌術後疑似肝轉移復發。先用 PET/CT 全身掃描找代謝活躍病灶並排除遠處轉移，
回答「病在哪裏、值不值得手術」；再用肝臟 MRI（包括擴散與肝膽期）精確描繪
病灶與血管、膽管的關係，回答「怎樣切、留多少肝」；手術中用近紅外螢光
（例如吲哚菁綠）即時顯示肝段邊界與表淺小病灶，回答「現在切到哪裏」。
三者分別佔據決策鏈的發現、規劃、執行三段；任何單一模態越權回答三段，
都會在靈敏度、解像度或即時性上付出代價。這正是 BMED3501 與 BMED3504 合流之處。

---

## 本週閱讀排程與自測清單 Study Schedule and Checklist

### 七日排程 Seven-Day Plan

- 第 1 日：McRobbie 2017 Chapters 1–4，默寫 Larmor 方程並算 1.5 T 與 3 T 頻率。
- 第 2 日：McRobbie 2017 Chapters 5–8，手算三種組織在兩組 TR/TE 下的亮度排序。
- 第 3 日：McRobbie 2017 Chapters 9–12，畫 k 空間填寫順序並解釋運動重影方向。
- 第 4 日：Cherry 2012 Chapters 1–8，比較 PET 與 SPECT 的定位原理與靈敏度來源。
- 第 5 日：Cherry 2012 Chapters 9–12，完成一個 SUV 計算並列偏差清單。
- 第 6 日：Huang 1991 與光學章節，算兩組帶寬下的 OCT 軸向解像度。
- 第 7 日：合書回答 10 個深度問題，每題限時五分鐘，再對照詳解修訂。

### 自測清單 Self-Check

- [ ] 能由 B0 算出共振頻率，並由梯度與帶寬算層厚。
- [ ] 能由 T1、T2、TR、TE 預測亮度排序，而非背誦圖像外觀。
- [ ] 能指出 k 空間中心與邊緣各自的圖像責任。
- [ ] 能解釋巧合偵測、隨機巧合、散射巧合與衰減校正。
- [ ] 能完整計算 SUV 並報告其偏差來源。
- [ ] 能由光源帶寬計算 OCT 軸向解像度。
- [ ] 能為一個臨床問題寫出模態分工與各自不能回答的部分。

### 延伸閱讀方向 Further Reading

- 讀完 Lauterbur 1973 後，追問梯度編碼為何等了二十年才變成臨床常規：
  磁體、梯度放大器與計算重建缺一不可。
- 讀完 Phelps 1975 後，比較飛行時間 PET 如何用約 200 ps 時間解像度
  把定位不確定度收窄至約 3 cm 量級，改善訊噪比而非直接給出像素。
- 讀完 Huang 1991 後，追蹤 OCT 從眼科走向心血管與皮膚的條件：
  導管化、掃頻光源與即時處理如何改變可用場景。

---

## 本週一句話總結 One-Sentence Summary

MRI 用頻率寫地址、用弛豫寫對比；PET 用巧合幾何換靈敏度、用 SUV 冒險定量；
OCT 用相干長度切出微米深度、螢光用近紅外窗口換取即時導航——
讀懂每種交換的代價，才算讀懂 Week 18。
