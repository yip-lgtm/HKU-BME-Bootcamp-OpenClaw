# Week 18 Notes — Medical Imaging II (MRI, Nuclear & Optical Imaging)

> **Course**: BMED3501/BMED3504 — Medical Imaging / Molecular Imaging
> **Week**: 18 of 24 | **Phase**: 3 (Core BME Applications)
> **Prerequisites**: 量子物理基礎、信號處理、核物理基礎 quantum physics, signal processing, nuclear physics
> **CE advantage**: 傅里葉變換知識直接轉移到 MRI k-space 編碼與重建；Fourier knowledge transfers directly to k-space.

本週回答一個核心工程問題：同一人體組織，為何 MRI 看見水與脂肪的弛豫差異、PET 看見葡萄糖代謝、OCT 看見視網膜分層？答案不在「哪台機器更先進」，而在每種模態選擇了哪一種物理對比機制 contrast mechanism、付出甚麼靈敏度與分辨率代價、又引入甚麼偽影 artefact。學完應能由基本常數算出拉莫爾頻率、弛豫恢復、SUV、衰減損失與 OCT 軸向分辨率，並能為臨床問題選擇模態而非背誦清單。

## 中英對照術語表 Terminology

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

### 模型 1：進動與弛豫決定 MRI 對比 — Bloch 1946

Bloch 1946 建立核磁共振的宏觀磁化描述；Lauterbur 1973 加入梯度令位置可編碼。質子在主磁場 $B_0$ 中以拉莫爾頻率進動，射頻脈衝把淨磁化翻到橫向平面，線圈才收到信號。之後縱向分量以 T1 恢復、橫向分量以 T2 衰減，兩者是不同物理過程：T1 是能量交換，T2 是相位一致性喪失。1.5 T 時脂肪 T1 約 250 ms、腦白質約 600 ms、灰質約 1000 ms、腦脊液約 3000 ms；T2 則白質約 70 ms、灰質約 100 ms、腦脊液約 1500 ms。應用上短 TR 短 TE 的 T1 加權看解剖與釓增強，長 TR 長 TE 的 T2 加權看水腫與病變。記住數字關係比記「誰亮誰暗」可靠，因為亮度由 TR、TE、翻轉角共同決定。

$$f_0=\frac{\gamma}{2\pi}B_0$$

其中 $f_0$ 為拉莫爾頻率 Hz，$\gamma/2\pi=42.58$ MHz/T 為氫核旋磁比，$B_0$ 為主磁場 T。例：3.0 T 時 $f_0=42.58\times3.0=127.74$ MHz；1.5 T 為 63.87 MHz；7 T 為 298.06 MHz。射頻必須對準此頻率，偏離即激發效率下降。

### 模型 2：k-space 是圖像的傅里葉域 — Ljunggren 1983

Ljunggren 1983 與 Twieg 1983 把 MRI 採集形式化為 k-space 軌跡。梯度不是「拍照」，而是控制採集點在空間頻率域移動的速度與方向。中心低頻決定整體對比與信噪比，外圍高頻決定邊緣與細節。相位編碼逐行填，頻率編碼沿行讀出；採樣間距決定視野，最大 k 值決定分辨率。這解釋為何運動偽影沿相位編碼方向傳播、為何截斷外圍令圖像模糊、為何並行成像可跳行採集再用線圈靈敏度補回。EPI 用快速梯度切換一次激發填滿多行，換取速度但放大磁敏感偽影。

$$k_x(t)=\frac{\gamma}{2\pi}\int_0^t G_x(\tau)\,d\tau$$

$k_x$ 單位 cycles/m，$G_x$ 為 x 梯度 T/m，$\tau$ 為時間。例：$G_x=10$ mT/m 持續 1 ms，$k_x=42.58\times10^6\times0.010\times0.001=425.8$ cycles/m。若最大 $k$ 為 500 cycles/m，分辨率約 $1/(2\times500)=1$ mm。

### 模型 3：湮滅幾何代替準直器 — Phelps 1975

Phelps 1975 推動 PET 系統化。正電子發射核素如氟-18 衰變放出正電子，行進約 0.5 mm 量級後與電子湮滅，產生兩個 511 keV 光子近乎背對背。探測器環以符合時間窗判斷兩光子同源，連線即響應線，毋須鉛準直器吸收絕大部分光子，故靈敏度遠高於 SPECT。代價是隨機符合、散射符合、衰減與正電子射程。PET 分辨率臨床約 4–5 mm，靈敏度可達皮摩爾至納摩爾示蹤劑濃度量級，適合分子過程而非精細解剖。FDG-PET 看葡萄糖代謝，用於腫瘤分期、淋巴瘤療效與腦代謝。

### 模型 4：定量必須校正輸入與衰減 — Patlak 1983

Patlak 1983 的圖形分析把不可逆攝取的組織活度與血漿輸入函數聯繫起來。SUV 是其臨床簡化版：把組織濃度除以注射劑量與體重比，理想均勻分布時為 1。但 SUV 受攝取時間、血糖、體組成、重建參數與部分容積效應影響，2.5 不是生物學定律。嚴謹定量要做衰減、散射、隨機、死時間與校準校正，必要時用動態採集與 Patlak 斜率 $K_i$ 表示淨流入率。應用包括治療前後同一協議比較；協議不同，數字不可直接比。

$$SUV=\frac{C_{tissue}}{D_{inj}/W}$$

$C_{tissue}$ 為組織活度濃度 kBq/g，$D_{inj}$ 為注射劑量 kBq，$W$ 為體重 g。例：濃度 5 kBq/g、劑量 370 MBq、體重 70 kg，分母 $370000/70000=5.29$ kBq/g，$SUV=5/5.29=0.95$，接近均勻分布而非「945」，單位檢查可避免千倍錯誤。

### 模型 5：相干長度把光變成深度尺 — Huang 1991

Huang 1991 提出 OCT。低相干光源的相干長度短，只有樣品反射光與參考臂光程差在相干範圍內才干涉，因此可分辨微米深度，原理像超聲 A 模式但用光。軸向分辨率由光源帶寬決定、橫向由聚焦光學決定，兩者解耦是 OCT 的關鍵優勢。近紅外 800–1300 nm 穿透約 1–3 mm，適合視網膜與血管內成像；熒光成像則靠激發與發射波長差分離信號，穿透可達厘米但散射令分辨率差。Weissleder 1999 的分子影像框架把探針、靶點與模態連成設計問題。

$$\delta_z=\frac{2\ln2}{\pi}\frac{\lambda_0^2}{\Delta\lambda}\approx0.44\frac{\lambda_0^2}{\Delta\lambda}$$

$\delta_z$ 為軸向分辨率，$\lambda_0$ 為中心波長，$\Delta\lambda$ 為帶寬。例：$\lambda_0=1300$ nm、$\Delta\lambda=100$ nm，$\delta_z=0.44\times1300^2/100=7436$ nm，約 7.4 μm。帶寬加倍，分辨率約改善一倍。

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

### 分歧 1：高場強是否必然更好

支持高場一方指出信噪比大致隨 $B_0$ 上升，7 T 可做亞毫米皮層與波譜，化學位移分離更佳。反對一方指出 T1 變長、射頻波長在組織中縮短造成 $B_1$ 不均勻、磁敏感偽影與比吸收率 SAR 上升，植入物限制亦更嚴。含義：選場強是任務優化，不是越大越好；常規臨床 1.5 T 穩健，神經精細研究才值得 7 T 的成本與偽影管理。

### 分歧 2：PET 定量應否只看 SUV 閾值

臨床簡化派認為 SUVmax 易溝通，2.5 閾值方便分流。定量派指出 SUV 受血糖、攝取時間、體重組成與重建影響，炎症亦可高攝取，小病灶受部分容積低估。含義：報告應給協議條件與變化率，療效評估用同一掃描儀與時間窗，必要時以動態動力學或活檢裁決，不能把閾值當病理診斷。

### 分歧 3：內源對比還是外源探針

內源派主張 BOLD、擴散、磁敏感加權無需注射、可重複、反映生理。外源派指出釓、放射示蹤劑與熒光探針提供靶向特異性與高靈敏度，內源信號常是間接代理。含義：問「過程是否已有可量測的內源簽名」；腦激活可用 BOLD，受體佔有率則需放射配體，腫瘤邊界術中可用熒光探針但要驗證特異性與清除動力學。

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

1. 3.0 T 氫核拉莫爾頻率多少？若體素內場偏差 10 ppm，頻率偏移多少，對化學位移與失相位有何含義？
2. T1 恢復在 1、2、3 個 T1 後各達幾成？95% 恢復需多久，為何長 TR 掃描慢？
3. 為何脂肪 T1 遠短於腦脊液？分子運動頻譜如何解釋，TR 選擇如何利用？
4. 為何 PET 符合事件比單光子有用？20 cm 身體衰減掉多少真符合？
5. 腫瘤濃度 5 kBq/g、劑量 370 MBq、體重 70 kg，SUV 多少？哪些因素令它偏離真代謝率？
6. 截去 k-space 中心與截去外圍，圖像各失去甚麼？為何並行成像不能無限加速？
7. 比較 PET、SPECT、MRI、OCT 的分辨率、靈敏度、深度，分子影像選誰？
8. 自旋回波如何重聚靜態失相位？回波幅度如何隨 TE 與 T2 變化？
9. 斯托克斯位移是甚麼？為何大位移有助深部熒光成像，又有甚麼代價？
10. 時域與頻域 OCT 差別何在？為何頻域更快且靈敏度更高？

## Deep Dive 1 — Bloch 方程與弛豫 Bloch Equations and Relaxation

中文解釋：Bloch 方程把進動與弛豫寫在同一微分方程。無射頻時縱向恢復、橫向衰減；有射頻時磁化繞有效場旋轉。翻轉角由射頻幅度與持續時間乘積決定，90 度脈衝把磁化全翻到橫向，180 度脈衝反轉方向用於重聚或反轉恢復。English: relaxation is not signal disappearing into nothing; T1 returns energy to the lattice, T2 loses phase coherence while individual spins remain.

$$M_z(t)=M_0\left(1-e^{-t/T_1}\right),\qquad M_{xy}(t)=M_0e^{-t/T_2^*}$$

$M_0$ 為平衡磁化，$t$ 為脈衝後時間。例：白質 T1 600 ms，TR 600 ms 後恢復 $1-e^{-1}=63\%$；腦脊液 T1 3000 ms 只恢復 $1-e^{-0.2}=18\%$，故短 TR 下腦脊液暗。真實案例：FLAIR 用反轉脈衝與長反轉時間 TI 約 2000 ms 把腦脊液信號壓至零點，多發性硬化白質病灶才不被亮腦脊液掩蓋。設計序列本質是選 TR、TE、TI 令目標組織對比最大、干擾組織歸零。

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

中文解釋：每行相位編碼給一個 $k_y$，讀出梯度掃 $k_x$。採樣間距 $\Delta k$ 決定視野 $FOV=1/\Delta k$，違反 Nyquist 會混疊 aliasing，身體外信號摺回圖像。最大 k 決定像素尺寸。English: zero-filling interpolates pixels but adds no information; true resolution needs larger k extent, which costs gradient area and time.

例：FOV 256 mm、矩陣 256，像素 1 mm，$\Delta k=1/0.256=3.91$ cycles/m，$k_{max}=128\times3.91=500$ cycles/m。改 FOV 128 mm 而矩陣不變，像素 0.5 mm 但每體素信號約減半且更易混疊。真實案例：心臟 MRI 用並行成像加速 2–3 倍凍結運動，代價是幾何因子 g-factor 放大噪聲；壓縮感知利用稀疏性隨機欠採樣，適合動態造影但重建假設錯誤會抹去小病灶。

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

中文解釋：真符合之外，散射令響應線錯位，隨機符合形成均勻背景，衰減令深部事件大幅減少。飛行時間 TOF 用兩光子到達時間差把事件定位在響應線一段範圍內，改善信噪比。English: corrections are not cosmetic; without attenuation correction the body centre looks falsely cold and SUV is meaningless.

$$I=I_0e^{-\mu x}$$

$I_0$ 為初始強度，$\mu$ 為線衰減係數，$x$ 為路徑長。511 keV 光子在軟組織 $\mu\approx0.095$ cm$^{-1}$，穿 20 cm 後 $e^{-1.9}=0.15$，即約 85% 損失；PET 兩光子總路徑近似身體厚度，故必須用 CT 的 μ 圖校正。真實案例：FDG-PET/CT 腫瘤分期同時給代謝熱點與解剖定位，但呼吸運動令肺底病灶 PET 與 CT 錯位，需呼吸門控或配準檢查。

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

中文解釋：SPECT 用鎝-99m 等單光子核素，140 keV、半衰期 6 小時，由發生器供應，毋須迴旋加速器。準直器只讓近乎垂直光子通過，以吸收絕大部分光子換取方向信息，效率損失約四至五個數量級。English: collimator holes trade sensitivity against resolution; longer holes and smaller diameter sharpen the image but starve counts.

分辨率約 8–15 mm，靈敏度低於 PET 約一個數量級，但成本與可及性佔優。真實案例：心肌灌注 SPECT 用鎝-99m sestamibi 看缺血，骨掃描用鎝-99m MDP 看成骨活性；這些問題不需要 PET 的定量精度，示蹤劑可及性更重要。設計教訓：物理上較差的模態可因供應鏈與成本在臨床勝出。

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

中文解釋：OCT 量反射、熒光量發射。OCT 分辨率微米級但深度毫米級；熒光深度厘米級但散射模糊。近紅外一窗 650–900 nm 血紅蛋白與水吸收較低，二窗 1000–1700 nm 散射更少、自發熒光更低，但水吸收峰要避開且探測器成本高。English: optical imaging is a depth-resolution-specificity triangle; no probe chemistry repeals tissue scattering.

例：中心 850 nm、帶寬 50 nm，軸向分辨率 $0.44\times850^2/50=6358$ nm，約 6.4 μm。真實案例：視網膜 OCT 分辨神經纖維層與黃斑水腫，改變眼科診療；吲哚菁綠熒光術中看淋巴引流與組織灌注。兩者同屬光學，臨床價值卻來自完全不同的對比來源，選型先問深度與靶點。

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

$f_0=42.58\times3.0=127.74$ MHz。10 ppm 即 $127.74\times10^6\times10\times10^{-6}=1277$ Hz 偏移。脂肪與水化學位移約 3.5 ppm，在 3 T 約 447 Hz，若每像素帶寬 200 Hz，脂肪影像移位約 2.2 像素，出現化學位移偽影。體素內頻率分散亦令自旋失相位、T2 星衰減加快。場均勻性規格以 ppm 寫，正因絕對 Hz 隨場強放大。

## 詳解 2

恢復比例 $1-e^{-t/T_1}$：1 個 T1 為 63.2%，2 個為 86.5%，3 個為 95.0%，5 個為 99.3%。95% 需約 $3T_1$，腦脊液即 9 秒量級。長 TR 等待恢復令掃描時間約 TR 乘相位編碼行數，256 行、TR 4 秒即約 17 分鐘未計層數，故要用多層交錯、快速自旋回波或並行成像。對比與時間永遠交換。

## 詳解 3

T1 效率取決於分子翻滾頻率是否接近拉莫爾頻率。脂肪大分子運動頻譜在該頻率有強分量，能量交換快，T1 約 250 ms；自由水翻滾太快、頻譜在拉莫爾頻率處弱，T1 約 3000 ms。TR 400–800 ms 時脂肪近乎全恢復而腦脊液只恢復小部分，T1 加權脂肪亮、腦脊液暗。場強升高拉莫爾頻率改變，T1 一般變長，協議不能照搬。

## 詳解 4

單光子不知方向，需準直器；符合事件由兩探測器定義響應線，方向信息來自幾何而非吸收，故靈敏度高且可定量。衰減：$\mu=0.095$ cm$^{-1}$、總路徑 20 cm，存活 $e^{-1.9}=15\%$，損失約 85%。若不校正，深部腫瘤 SUV 被嚴重低估且身體輪廓呈邊緣亮、中心暗。散射與隨機校正同理，定量先於判讀。

## 詳解 5

$SUV=5/(370000/70000)=5/5.29=0.95$。偏離因素：注射後攝取時間不同、血糖高競爭 FDG、肥胖者脂肪攝取低令體重歸一化高估、病灶小於約兩倍分辨率時部分容積低估、重建濾波與 SUVmax 噪聲偏差。用瘦體重 SUL 與固定時間窗可減部分偏差，但不能把 SUV 變成絕對葡萄糖代謝率，後者需輸入函數與動力學模型。

## 詳解 6

截中心失去低頻，圖像整體亮度與大面積對比消失，只剩邊緣，像高通濾波；截外圍失去高頻，圖像模糊但對比保留。並行成像跳行令混疊，靠線圈靈敏度差異解開，加速倍數越高 g-factor 噪聲越大且線圈幾何不支援時殘餘混疊。信息守恆：加速必須由先驗、線圈編碼或稀疏性補回，不能免費。

## 詳解 7

OCT 分辨率 3–10 μm、深度 1–3 mm；MRI 約 0.5–1 mm、全身深度、靈敏度低至毫摩爾量級；PET 4–5 mm、靈敏度皮至納摩爾；SPECT 8–15 mm、靈敏度介乎其間但低於 PET。分子影像選 PET 或熒光，因靶分子濃度低；解剖分層選 OCT 或 MRI。最佳模態取決於靶濃度、深度與所需分辨率三者乘積。

## 詳解 8

90 度脈衝後靜態場不均勻令自旋以不同速率失相位；$\tau$ 時 180 度脈衝反轉相位，快慢自旋互換，$2\tau$ 時重聚成回波，TE 等於 $2\tau$。不可逆的自旋-自旋相互作用不能重聚，幅度 $S(TE)=S_0e^{-TE/T_2}$。例 T2 80 ms、TE 80 ms 剩 37%，TE 160 ms 剩 14%。梯度回波無 180 度脈衝，衰減按 T2 星，更快但序列更快且對磁敏感敏感。

## 詳解 9

熒光分子吸收高能短波光子，振動弛豫損失部分能量，再發射低能長波光子，波長差即斯托克斯位移。大位移令濾光片易分離激發光、減少自吸收與背景，深部成像信噪比佳。代價是能量損失、探針設計受限，且發射太紅可能進入水吸收區。近紅外探針設計是在位移、量子產率、光穩定性與清除率之間取捨。

## 詳解 10

時域 OCT 移動參考鏡逐點掃深度，每次只量一個深度，光子利用率低。頻域 OCT 用光譜儀一次記錄干涉光譜，傅里葉變換同時得全深度 A 掃描，無移動部件、速度與靈敏度大幅提升；掃頻源 OCT 以快速調諧激光逐波長掃描，速度更快且穿透較佳。關鍵是多路複用 multiplex advantage：同時量所有深度，散粒噪聲不按深度數同比例放大。

## 總結與自查 Summary

關鍵方程式：拉莫爾 $f_0=42.58B_0$ MHz；T1 恢復 $1-e^{-t/T_1}$；T2 衰減 $e^{-TE/T_2}$；k 空間 $k=(\gamma/2\pi)\int G\,dt$；SUV 為濃度除以劑量體重比；衰減 $e^{-\mu x}$；OCT 軸向 $0.44\lambda_0^2/\Delta\lambda$。自查標準：給任一臨床問題，能先說對比來源、再估分辨率與靈敏度量級、最後列主要偽影與校正。若只記得機器名稱而算不出數字，尚未掌握本週。MRI 看弛豫與編碼，PET 看湮滅幾何與定量校正，SPECT 看準直器取捨，OCT 看相干長度，熒光看波長位移——五種物理，五種工程代價。

參考學者：Bloch 1946、Lauterbur 1973、Ljunggren 1983、Patlak 1983、Phelps 1975、Huang 1991、Weissleder 1999。閱讀時對照原始論文的假設：宏觀磁化、梯度編碼、不可逆攝取、低相干干涉，每個模型都有失效邊界，工程師的任務是知道邊界在哪。

## 附錄 A：模態比較表 Modality Comparison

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
判讀原則二：再問深度，毫米深度才可用 OCT。
判讀原則三：再問時間，急性卒中要快，擴散 MRI 或 CT 優先。
判讀原則四：再問禁忌，起搏器與金屬異物影響 MRI 安全。
判讀原則五：最後問定量，療效比較必須協議一致。
判讀原則六：輻射劑量要與診斷收益成比例。
判讀原則七：混合成像解決定位，不自動解決特異性。
判讀原則八：偽影方向常指向物理來源，要回溯採集過程。

## 附錄 B：MRI 序列參數速查 Sequence Parameters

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
參數檢查二：TE 太長令短 T2 組織信號消失。
參數檢查三：翻轉角接近 Ernst 角時穩態信號最佳。
參數檢查四：帶寬提高減化學位移但降信噪比。
參數檢查五：矩陣提高增分辨率但延長相位編碼時間。
參數檢查六：層厚減半令體素信號約減半。
參數檢查七：平均次數加倍只令信噪比升根號二倍。
參數檢查八：脂肪抑制失敗常因場不均勻。

## 附錄 C：常用示蹤劑 Tracers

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
供應鏈二：氧-15 必須現場生產。
供應鏈三：鎵-68 可由鍺-68 發生器淋洗。
供應鏈四：鎝-99m 由鉬-99 發生器供應，全球供應曾多次緊張。
供應鏈五：半衰期決定預約彈性與廢物管理。
供應鏈六：放射化學純度影響背景與定量。
供應鏈七：注射殘留劑量必須量測並扣除。
供應鏈八：衰減校正時間點必須與注射時間同步記錄。

## 附錄 D：數值練習 Numerical Drills

練習一：1.5 T 拉莫爾頻率等於 63.87 MHz。
練習二：0.5 T 拉莫爾頻率等於 21.29 MHz。
練習三：T1 等於 900 ms，TR 等於 900 ms 恢復 63%。
練習四：T2 等於 50 ms，TE 等於 100 ms 剩 13.5%。
練習五：FOV 320 mm 矩陣 320 像素尺寸 1 mm。
練習六：FOV 240 mm 矩陣 256 像素尺寸約 0.94 mm。
練習七：衰減係數 0.095 穿 10 cm 存活約 39%。
練習八：衰減係數 0.095 穿 30 cm 存活約 5.8%。
練習九：OCT 中心 1050 nm 帶寬 100 nm 分辨率約 4.9 μm。
練習十：OCT 中心 850 nm 帶寬 100 nm 分辨率約 3.2 μm。
練習十一：劑量 300 MBq 體重 60 kg 均勻濃度 5 kBq/g。
練習十二：上題 SUV 等於 1.0，可作單位檢查。
練習十三：病灶濃度加倍而劑量不變，SUV 加倍。
練習十四：體重高估一成，SUV 約高估一成。
練習十五：化學位移 3.5 ppm 於 1.5 T 約 224 Hz。
練習十六：化學位移 3.5 ppm 於 7 T 約 1043 Hz。
練習十七：相位編碼 192 行 TR 500 ms 約 96 秒。
練習十八：並行加速二倍時間約減半但噪聲上升。
練習十九：平均四次信噪比約升二倍時間升四倍。
練習二十：層厚由 4 mm 減至 2 mm 信號約減半。

## 附錄 E：偽影診斷清單 Artefact Checklist

- 運動偽影：沿相位編碼方向重影，處理是門控或縮短掃描。
- 混疊偽影：視野外結構摺回，處理是擴大 FOV 或過採樣。
- 化學位移：脂肪沿頻率方向移位，處理是提高帶寬或脂肪抑制。
- 磁敏感偽影：空氣骨界面信號丟失，處理是自旋回波或縮短 TE。
- 截斷偽影：高對比邊緣振鈴，處理是提高矩陣。
- PET 呼吸錯位：肺底熱點與 CT 不重合，處理是門控。
- PET 金屬偽影：CT 衰減圖高估，處理是金屬偽影校正。
- SPECT 衰減偽影：下壁心肌假缺損，處理是衰減校正與俯臥位。
- OCT 陰影偽影：血管遮擋下方信號，判讀時要標記。
- 熒光自發背景：組織自發熒光混入，處理是光譜分離。
- 釓增強假象：血管與炎症亦增強，不等於腫瘤特異。
- BOLD 大血管效應：信號可偏離神經活動位置。
- 部分容積效應：小病灶被周圍組織稀釋。
- 重建濾波效應：過平滑降 SUVmax 過銳化升噪聲。

完成清單後回到十道深度問題，逐題寫出公式、代入數字、單位檢查與臨床含義四步；四步齊全才算掌握，缺一步即指出缺口並重做該題。
