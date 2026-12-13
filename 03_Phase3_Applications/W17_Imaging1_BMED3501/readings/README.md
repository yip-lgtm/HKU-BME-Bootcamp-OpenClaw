# Week 17 Readings — Medical Imaging I (X-ray, CT, Ultrasound)
# 第 17 週閱讀指南 — 醫學影像 I（X 光、電腦斷層、超聲波）

> 課程 Course：HKU BMED3501 Medical Imaging，Week 17
> 主題 Theme：X-ray physics；CT acquisition and reconstruction；Ultrasound physics and imaging
> 文件用途 Purpose：annotated reading guide（註解式閱讀指南），不是把教科書抄一次，
> 而是告訴你每份材料解決甚麼問題、先讀哪一章、讀時要驗算哪條式、考試會怎樣考。

本週三種影像表面上儀器完全不同，底層其實只問三條物理問題。第一，能量穿過身體時
被吸收或散射了多少，留下甚麼影子，這是 X 光與 CT 的 attenuation（衰減）問題。
第二，能量撞到界面時有多少被反射回來、隔了多久才回來，這是超聲波的
echo ranging（回聲測距）問題。第三，有限的探測器、有限的劑量與有限的時間下，
噪聲 noise 與解像度 resolution 如何互相交換，這是所有影像共同的
image quality（影像質素）問題。讀任何一章之前，先把該章放回這三條問題之一，
你就不會把公式背成孤島。

本週亦是整個 BMED3501 的分水嶺。之前學的是訊號與系統，今週開始訊號有明確的
身體來源：光子 photon、聲波 acoustic wave、組織參數 tissue parameter。
工程師的任務不是「影一張靚相」，而是在輻射劑量、掃描時間、成本與診斷準確度
之間做可辯護的取捨。每一條公式最後都要落到一個臨床決定：用幾多 kVp、
切層幾厚、用哪個探頭頻率、這個亮點究竟是真病灶還是偽影 artifact。

## 學習目標 Learning Objectives (BMED3501)

完成本週後，你應該能夠：

1. Explain X-ray production（解釋 X 光產生：bremsstrahlung 韌致輻射、
   characteristic radiation 特徵輻射）及影響 beam quality（射束質素）的因素。
2. Apply the Lambert-Beer law（應用朗伯—比爾定律）計算 X 光穿過物料後的衰減。
3. Describe CT reconstruction（描述 CT 重建：filtered back projection 濾波反投影
   FBP 與 iterative methods 迭代法）。
4. Calculate Hounsfield units（計算 HU 值）並解釋它與組織衰減系數的關係。
5. Explain ultrasound physics（解釋超聲物理：wave propagation 波傳播、
   acoustic impedance 聲阻抗、reflection/transmission 反射與透射）。
6. Apply the Doppler equation（應用多普勒方程）由頻移計算血流速度。
7. Compare X-ray/CT vs ultrasound（比較兩者的優點、限制、風險與適用場景）。
8. Define image quality metrics（定義空間解像度、對比度、噪聲、MTF）。

## 必讀材料 Required Readings（註解版）

### Primary Textbook 主教科書

- **Bushberg 2012** — Bushberg, Seibert, Leidholdt & Boone,
  *The Essential Physics of Medical Imaging*, 3rd ed., Lippincott Williams & Wilkins.
  ISBN 978-0781786108。這是本週的「物理地基」，臨床味最濃，圖多、數值多。
  - Chapters 1-4：Radiation physics；X-ray production；interaction of X-rays
    with matter。先讀這四章，特別留意 photoelectric effect（光電效應）與
    Compton scattering（康普頓散射）隨光子能量與原子序數 Z 的變化。
  - Chapters 5-7：Film-screen imaging；digital radiography；computed tomography。
    Film 部分可快速瀏覽，重點放在 digital detector 的 DQE 與 CT 的掃描幾何。
  - Chapters 8-9：Ultrasound physics；Doppler imaging。注意它用臨床例子講
    gain、TGC（time gain compensation 時間增益補償）與 Doppler angle。
  - Chapters 10-11：Image quality；noise and artifacts。這兩章是考試的
    「綜合題庫」，MTF、NPS、NEQ 的定義要能自己寫出來。
  - 閱讀策略：每章先看圖注與章末 summary，再回頭補推導；數值例子要親手驗算。

- **Prince 2014** — Prince & Links, *Medical Imaging Signals and Systems*,
  2nd ed., Pearson. ISBN 978-0132148889。這是「數學骨架」，把影像看成線性系統。
  - Chapters 3-4：Fourier transform；linear systems；convolution。
    若你對 k-space、PSF、MTF 仍模糊，先補這兩章，否則 CT 重建只會變魔術。
  - Chapters 5-6：X-ray imaging；CT reconstruction。Radon transform 與
    Fourier slice theorem 在這裏講得最乾淨，適合與 Bushberg 2012 互補。
  - Chapters 9-10：Ultrasound imaging；acoustic wave propagation。
    注意它如何由波動方程走到 beamforming（波束形成）與延遲求和。
  - 閱讀策略：跟住每條推導的假設走，例如 monochromatic（單色）假設何時失效。

### HKU Course Materials 課程材料

- **BMED3501** — Medical Imaging (Course Outline, HKU SBME)。
  Week 17 對應：X-ray physics；CT acquisition and reconstruction；
  Ultrasound physics and imaging。溫習時以 outline 的動詞為準：
  explain、calculate、compare、define，四種動詞對應四種答題深度。

### Key Papers 關鍵論文

1. **Hounsfield 1973** — "Computerized transverse axial scanning (tomography):
   Part I. Description of system", *British Journal of Radiology*, 46(552),
   1016-1022。CT 的系統描述，1979 年 Nobel Prize 的工作。讀時留意：
   第一代掃描器用 pencil beam 加 translate-rotate，掃一個切面要幾分鐘，
   今日的 spiral CT 一圈只需約 0.25-0.35 秒，速度差了三個數量級。
2. **Cormack 1963** — "Representation of a function by its line integrals,
   with some radiological applications", *Journal of Applied Physics*, 34,
   2722-2727。CT 的數學基礎早於儀器十年出現，說明「數學先行、工程後至」
   是醫學影像的常態。Cormack 與 Hounsfield 同獲 1979 年諾貝爾獎。
3. **Wild 1952** — Wild & Reid, "The use of pulsed ultrasound to obtain
   images", *Electronics*, 25, 174-176。脈衝超聲成像的早期臨床工作，
   由 A-mode 的一維回聲走到 B-mode 的二維亮度圖，關鍵是把時間軸換成深度軸。
4. **Kremkau 2006** — *Diagnostic Ultrasound: Principles and Instruments*,
   7th ed., Elsevier。超聲儀器的權威參考，探頭、波束、偽影講得最實用，
   做 ultrasound lab 前值得翻 Doppler 與 artifact 兩章。

### Online Resources 網上資源

- RSNA: Medical Imaging Fundamentals — https://www.rsna.org/education
  適合看臨床影像長甚麼樣，避免只懂公式不懂解剖。
- AuntMinnie: CT physics and artifacts — https://www.auntminnie.com
  偽影圖庫豐富，beam hardening、metal artifact 的真實例子在這裏找。
- YouTube: CT reconstruction animation —
  https://www.youtube.com/watch?v=ZxY-O4iHBkM
  看 sinogram 如何一步步變回影像，比讀十頁文字更直觀。
- NDT Resource Center: Ultrasound physics —
  https://www.nde-ed.org/EducationResources/CommunityCollege/Ultrasonics/Introduction/ulasonicwaves.htm
  工業超聲的講法，聲阻抗與反射系數的數值表很齊全。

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
- 機制 Mechanism：X 光探測器量到的不是某個 voxel（體素）的衰減，而是整條
  射線路徑上 μ 的積分。單一角度的投影把三維結構壓扁成二維影子，
  深度資訊遺失；多個角度的投影合起來，才足以反解每個 voxel 的 μ。
- BME 應用 Application：CT 用 360 度、每圈數百至過千個投影重建橫切面；
  普通 X 光只有一個投影，所以肋骨會遮住肺結節，CT 則能把結節定位到毫米級。
- 具體數字 Numbers：頭部 CT 切層 0.625 mm、矩陣 512×512，
  視野 250 mm 時像素約 0.49 mm；第一代 Hounsfield 掃描器矩陣只有 80×80，
  一個切面掃約 4.5 分鐘，今日一圈約 0.3 秒。

### 模型 2：相互作用機率決定對比 Interaction Probability Creates Contrast

- 學者 Scholar：Roentgen 1895 發現 X 光；Compton 1923 解釋散射的粒子性。
- 機制 Mechanism：光子穿過組織只有三個下場：穿過、被光電吸收、被康普頓散射。
  光電效應機率約正比於 Z³/E³，所以高 Z 的骨（鈣 Z=20）比軟組織（有效 Z≈7.4）
  吸收強得多；能量升高時光電效應急跌，康普頓散射變主導，對比下降但穿透上升。
- BME 應用 Application：乳房攝影 mammography 用低 kVp（約 26-30 kVp）與鉬靶，
  正是為了放大軟組織之間微小的光電差異；胸部 X 光用高 kVp（約 110-125 kVp）
  壓低肋骨對比，讓肺部看得清。碘造影劑（Z=53）與鋇（Z=56）亦是利用高 Z。
- 具體數字 Numbers：光子能量由 30 keV 升到 60 keV，光電機率約跌至 1/8；
  軟組織在 70 keV 的 μ 約 0.19 cm⁻¹，皮質骨約 0.5-0.6 cm⁻¹，差約 3 倍。

### 模型 3：回聲時間即深度 Echo Time Is Depth

- 學者 Scholar：Wild 1952 把脈衝超聲用於臨床成像；Kremkau 2006 系統化儀器原理。
- 機制 Mechanism：探頭發射微秒級短脈衝，假設聲速在軟組織恆定為 1540 m/s，
  回聲到達時間 t 換算成深度 d = ct/2，除以 2 是因為聲波來回走了兩次。
  回聲強度決定該像素的亮度，這就是 B-mode（brightness mode）。
- BME 應用 Application：產科超聲量胎兒頭圍、腹部超聲找膽石、心臟超聲看瓣膜，
  全部建立在同一條時間換深度的假設上；聲速假設錯了，深度與大小就系統性地錯。
- 具體數字 Numbers：深度 10 cm 的界面，回聲時間約 130 μs；
  規則是每 1 cm 深度約 13 μs 來回時間，儀器每秒可發射數千個脈衝，
  所以超聲能做到 30-100 fps 的實時影像，CT 與 MRI 都做不到。

### 模型 4：阻抗不匹配才有回聲 Impedance Mismatch Makes the Echo

- 學者 Scholar：Rayleigh 1877 的聲學理論奠定阻抗概念；Kremkau 2006
  把它寫成臨床超聲的反射公式。
- 機制 Mechanism：聲波只在聲阻抗 Z = ρc 改變的界面反射。
  兩個軟組織之間 Z 差異小，反射弱，所以超聲看軟組織要靠散射與增益；
  組織與空氣的 Z 差約四千倍，幾乎全反射，所以探頭與皮膚之間必須塗耦合凝膠，
  把空氣趕走。沒有界面，就沒有影像。
- BME 應用 Application：膽石、骨面、肺氣都是強反射體，後方常出現
  acoustic shadow（聲影）；囊腫內部是均勻液體、無界面，所以呈無回聲黑色，
  後方反而因衰減少而變亮，稱為 posterior enhancement（後方增強）。
- 具體數字 Numbers：軟組織 Z 約 1.63 MRayl，骨約 7.8 MRayl，
  界面反射強度約 43%；空氣 Z 約 0.0004 MRayl，與組織界面反射超過 99.9%。

### 模型 5：噪聲、解像度、劑量三方交換 Noise-Resolution-Dose Trade-off

- 學者 Scholar：Rose 1948 提出偵測性與訊噪比的關係；Bushberg 2012
  把它整理成現代影像質素框架；Prince 2014 用傅里葉方法量化 MTF。
- 機制 Mechanism：影像由有限數目的光子或聲脈衝構成，計數服從 Poisson 統計，
  噪聲相對大小約 1/√N。想提高解像度就要把像素切小，每像素分到的光子更少，
  噪聲更大；想壓低噪聲就要加劑量、加厚切層或平滑濾波，代價是解像度或劑量。
- BME 應用 Application：低劑量肺部 CT 篩查用約 1-2 mSv，標準胸部 CT 約 5-7 mSv，
  兩者的濾波與迭代重建設定完全不同；超聲提高頻率解像度變好，
  但衰減隨頻率上升，穿透深度變差，深部器官只能用低頻探頭。
- 具體數字 Numbers：劑量減半，噪聲約升 41%（√2 倍）；
  5 MHz 超聲波長約 0.31 mm，軸向解像度約 0.3-0.6 mm；
  15 MHz 波長約 0.10 mm，但有效穿透只剩約 3-4 cm。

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
- 另一方最強論據：FBP 假設理想幾何與單色射束，忽略了光子統計與系統模型；
  迭代重建把 Poisson 噪聲模型與探測器幾何寫進優化，同一劑量下噪聲可降
  30-60%，或同等質素下劑量可降約一半。深度學習重建再進一步，
  在低劑量下回復細節的速度接近即時。
- 含意 Implication：爭論焦點已由「邊個靚啲」轉為「邊個可信啲」。
  未來標準很可能是混合式：AI 負責降噪，但保留可驗證的物理模型與
  HU 一致性測試，工程師要同時懂優化與驗證設計。

### 分歧 2：劑量要幾低才算夠 ALARA vs Diagnostic Yield

- 一方最強論據：輻射致癌風險採 linear no-threshold（線性無閾值）假設，
  劑量每降一點，群體風險就降一點，尤其兒童與重複掃描者。
  低劑量肺癌篩查試驗證明約 1.5 mSv 的 CT 已能降低死亡率，
  證明「夠用」可以遠低於傳統劑量。
- 另一方最強論據：劑量太低，噪聲淹沒低對比病灶，漏診的即時傷害
  遠大於輻射的統計風險；而且 LNT 模型在低劑量區的證據本身有爭議，
  把劑量壓到影像不可診斷，反而要重掃，總劑量更高。
- 含意 Implication：正確問題不是「最低劑量」，而是「每種檢查的
  diagnostic reference level（診斷參考水平）與適應症是否匹配」。
  BME 的工作是設計劑量調制、自動曝光控制與質素指標，讓劑量花在刀刃上。

### 分歧 3：超聲的價值在操作者還是機器 Operator Skill vs Automation

- 一方最強論據：超聲是實時、互動的檢查，操作者一邊掃一邊思考，
  探頭角度、壓力與切面選擇本身就是診斷的一部分；Kremkau 2006
  亦強調儀器設定與手法不可分割。自動化若取代判斷，會丟失動態資訊，
  例如可壓縮性、滑動徵象這些要靠手感與即時觀察的徵象。
- 另一方最強論據：操作者依賴正是超聲最大的弱點，同一病人不同人掃
  結果可以差很遠，培訓成本高、偏遠地區無人會掃。
  AI 引導探頭定位、自動量度與 point-of-care ultrasound（床邊超聲）
  的普及，證明把專家技能編碼進機器能擴大可及性。
- 含意 Implication：分歧的出路是分工而非取代：機器負責定位、量度、
  質素控制，人負責臨床整合與異常判斷。設計自動化時要量度的是
  「新手加 AI 是否達到專家水平」，而不是 AI 單獨的準確率。

## 10 個深度問題

1. 為甚麼 CT 能分辨 X 光分不開的軟組織？是探測器更靈敏，還是幾何與重建的功勞？
2. kVp 升高時影像對比下降、穿透上升，這條取捨在乳房攝影與胸部攝影
   為何選了相反方向？
3. Beer-Lambert 定律假設單色射束，臨床多色射束為何會出現
   beam hardening（射束硬化）偽影，怎樣校正？
4. HU 標度為何以水為 0、空氣為 −1000？同一組織的 HU 為何會隨 kVp 與掃描器改變？
5. FBP 為何要先濾波才反投影？不濾波直接反投影的影像會變成甚麼樣？
6. 超聲探頭為何要塗凝膠？用反射公式量化空氣層造成的損失。
7. 提高超聲頻率解像度變好但穿透變差，背後的衰減與波長關係如何量化？
8. Doppler 量血流時角度為何要控制在 60 度以內？角度誤差怎樣放大速度誤差？
9. MTF、噪聲與 DQE 三者如何共同決定一幅影像「看得見」細小低對比病灶？
10. 同一個腹部症狀，何時選超聲、何時選 CT？用物理、風險、成本與速度逐項辯護。

## Deep Dive 1 — X 光產生與相互作用 X-ray Production and Interaction

X 光管是把電能轉成光子的低效率機器。陰極燈絲加熱釋放電子，
高壓 kVp 把電子加速撞向陽極靶，絕大部分動能變成熱，只有約 1% 變成 X 光，
所以陽極要旋轉散熱、管殼要浸油冷卻。電子被靶原子核的庫侖場減速時
發出 bremsstrahlung（韌致輻射），能量連續分佈，最高等於電子動能；
電子把內層軌道電子撞走後，外層電子填補空位，發出能量固定的
characteristic radiation（特徵輻射），鎢靶 K 線約 59 與 67 keV。

光子進入身體後，photoelectric effect（光電效應）把光子完全吸收，
機率約正比於 Z³/E³，是軟組織與骨、造影劑與組織之間對比的主要來源；
Compton scattering（康普頓散射）把光子打偏方向並帶走部分能量，
機率主要取決於電子密度、隨能量緩慢下降，散射光子到達探測器只會
降低對比、增加霧化。能量太低，光子全被吸收、劑量高而影像無訊號；
能量太高，幾乎全部穿過、對比消失。臨床 kVp 的選擇就是在這兩端之間找窗口。

最高光子能量由管電壓決定，稱為 Duane-Hunt law：

$$E_{max} = e \cdot kVp$$

其中 e 是電子電荷，kVp 是峰值管電壓（kV），E_max 以 keV 計數值相等。
例：80 kVp 時最高光子能量 80 keV，最短波長 λ_min = 1.24/80 nm ≈ 0.0155 nm；
但連續譜的平均能量只有約 1/3 至 1/2，即約 30-40 keV，
所以講「80 kVp 射束」不等於「80 keV 光子」，這是初學者最常見的誤解。

真實案例：乳房攝影用約 26-30 kVp 加鉬或銠靶，特徵輻射約 17-20 keV，
正好落在脂肪與腺體光電差異最大的能量區；若改用胸部攝影的 120 kVp，
微鈣化點與腫瘤邊緣的對比會幾乎消失。同一物理，相反設定，服務相反任務。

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

$$I = I_0 e^{-\mu x}$$

其中 I_0 是入射強度，I 是穿透強度，μ 是 linear attenuation coefficient
（線性衰減系數，cm⁻¹），x 是路徑長度（cm）。推導來自一個簡單假設：
每一薄層 dx 移除固定比例 μ dx 的光子，即 dI/I = −μ dx，積分即得指數式。
半值層 HVL = ln2/μ，是把強度減半的厚度，臨床用來描述 beam quality。

數值例：70 keV 光子在水中 μ ≈ 0.19 cm⁻¹，穿過 10 cm 腹部組織，
I/I_0 = e^(−1.9) ≈ 0.15，即只有約 15% 光子到達探測器；
若路徑中有 2 cm 皮質骨（μ ≈ 0.55 cm⁻¹）代替組織，
指數變成 −(0.19×8 + 0.55×2) = −2.62，穿透跌至約 7.3%，
骨影因此明顯變暗（在傳統顯示下變白）。

CT 把每個 voxel 的 μ 換算成 Hounsfield unit：

$$HU = 1000 \times \frac{\mu - \mu_{water}}{\mu_{water}}$$

水定義為 0 HU，空氣 μ≈0 所以約 −1000 HU，脂肪 μ 略低於水，約 −50 至 −100 HU，
軟組織約 +20 至 +60 HU，皮質骨可達 +1000 HU 以上。
數值例：某組織 μ = 0.21 cm⁻¹，μ_water = 0.19 cm⁻¹，
HU = 1000×(0.02/0.19) ≈ +105，屬增強後組織或鈣化範圍，讀片時要結合形態判斷。

真實案例：急性腦出血在 CT 上約 +60 至 +80 HU，明顯高於腦實質約 +30 至 +40 HU，
所以不用造影劑也看得見；腦梗塞早期只差幾 HU，要靠窄窗寬 window width
把灰階拉開。窗寬窗位不是美術設定，而是把 HU 數值映射到人眼可分辨範圍的工程決定。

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

$$p(\theta, s) = \int_{L(\theta,s)} \mu(x, y) \, dl$$

其中 L(θ, s) 是角度 θ、偏移 s 的射線路徑，dl 是沿路徑的長度元。
對 p 取 log 變換後，探測器訊號正好變成這個線積分，
所以 log 步驟不是數學裝飾，而是把指數衰減線性化的關鍵。

Filtered back projection（FBP）分兩步：先用 ramp filter（斜坡濾波器）
在頻域把每個投影的高頻放大，補償反投影造成的 1/r 模糊；
再把濾波後的投影沿原路徑「塗」回影像平面，所有角度疊加即得重建圖。
Fourier slice theorem 說明為何可行：投影的一維傅里葉變換，
等於物體二維傅里葉變換沿同方向的一條切片，收齊所有角度即填滿頻域。
Iterative reconstruction 則反覆猜測影像、模擬投影、與實測比較、修正誤差，
並加入噪聲模型與正則化，代價是運算量大得多。

真實案例：金屬植入物如髖關節假體造成 streak artifact（條紋偽影），
因為金屬把光子幾乎全吸收，投影數據缺失且射束硬化嚴重，
FBP 把誤差塗成放射狀條紋；metal artifact reduction 演算法
先分割金屬、插值補回投影，再重建，條紋明顯減少。
理解偽影的來源，才分得清病灶與假象。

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

界面反射由聲阻抗決定。聲阻抗 Z = ρc，垂直入射時
反射強度系數為：

$$R = \left(\frac{Z_2 - Z_1}{Z_2 + Z_1}\right)^2$$

其中 Z_1、Z_2 是界面兩側的聲阻抗（MRayl），R 是反射能量比例，
透射比例約 1−R（忽略吸收）。數值例：軟組織 Z_1 = 1.63 MRayl，
骨 Z_2 = 7.8 MRayl，R = (6.17/9.43)² ≈ 0.43，即 43% 能量被反射，
骨後方因此幾乎無訊號，形成聲影；脂肪與肌肉之間 Z 差異小，
R 只有約 1%，大部分能量穿過去繼續成像，超聲看軟組織靠的正是這種弱反射。

真實案例：肺部充滿空氣，組織與空氣界面反射超過 99.9%，
傳統觀念認為超聲看不了肺；但床邊超聲利用胸膜線與 B-lines 等偽影
診斷肺水腫與氣胸，把「偽影」變成診斷訊號，這是理解物理後反用物理的典範。
相反，膽囊內的膽石強反射加後方聲影，是腹部超聲最經典的陽性徵象。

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

$$f_d = \frac{2 f_0 v \cos\theta}{c}$$

其中 f_d 是頻移（Hz），f_0 是發射頻率，v 是血流速度，
θ 是聲束與血流方向的夾角，c = 1540 m/s。因數 2 來自雙程效應：
血球先以運動接收者身份令頻率改變，再以運動聲源身份反射，
兩次效應疊加。朝向探頭的血流頻移為正，遠離為負，
彩色多普勒用紅藍表示方向而非動脈靜脈，這是常見誤解。

數值例：f_0 = 5 MHz，v = 0.5 m/s，θ = 60°（cosθ = 0.5），
f_d = 2×5×10⁶×0.5×0.5/1540 ≈ 1623 Hz，落在人耳可聽範圍，
所以 Doppler 儀器可以把頻移直接播成聲音，操作者聽聲也能判斷血流。
若 θ 接近 90°，cosθ 趨近 0，再快的血流也量不到，這是角度校正的物理根源。

影像質素方面，spatial resolution 由 PSF（點擴散函數）寬度或 MTF 描述：
MTF 是系統輸出對比與輸入對比之比隨空間頻率的函數，MTF 跌到 0.1 的頻率
常作解像度指標。Contrast resolution 則受噪聲限制，
Rose 1948 的準則指出，病灶要被可靠偵測，訊噪比需約 5 以上。
DQE（detective quantum efficiency）把兩者合併，描述探測器
把入射光子資訊轉成影像訊號的效率，理想值為 1，現代平板探測器約 0.5-0.7。

真實案例：頸動脈狹窄的超聲診斷用峰值收縮速度分級，
速度超過約 2.3 m/s 提示重度狹窄；但角度校正若由 60° 誤設為 70°，
cos 值由 0.5 變 0.34，計算速度會高估約 47%，足以把中度誤判為重度。
量度技術本身就是診斷準確度的一部分，工程與臨床在此不可分割。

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

## 詳解 2 — kVp 取捨的相反選擇

kVp 升高，光子平均能量上升，光電效應機率按 1/E³ 急跌，
組織間對比下降，但穿透上升、所需 mAs 下降、劑量效率改善。
乳房攝影的任務是分辨脂肪、腺體與微鈣化，組織本身薄、對比天生低，
必須用低 kVp（26-30）保住光電對比，代價是劑量效率低，
靠壓迫乳房減薄路徑補償。胸部攝影任務相反：肺是空氣、對比天生高，
敵人是肋骨遮擋與心臟後方盲區，所以用高 kVp（110-125）
壓低骨對比、提高穿透。選擇方向由「對比是否稀缺」決定，
這是所有影像參數設定的通用原則。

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

## 詳解 8 — Doppler 角度誤差放大

由 v = f_d c/(2 f_0 cosθ)，速度與 1/cosθ 成正比，
對 θ 求微分得相對誤差 dv/v = tanθ · dθ（dθ 以弧度計）。
θ = 60° 時 tanθ = 1.73，角度誤差 5°（0.087 rad）造成速度誤差約 15%；
θ = 80° 時 tanθ = 5.67，同樣 5° 誤差造成約 49% 速度誤差，
足以改變狹窄分級。所以指引要求角度控制在 60 度以內，
並用角度校正游標對準血流方向；角度太大時寧可換聲窗、換探頭位置，
也不要硬量。彩色多普勒先顯示血流方向，正是為了幫操作者選好角度，
再切換到頻譜多普勒量速度，流程本身內嵌了誤差控制。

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
2. 再讀 Prince 2014 Chapters 5-6 的 Radon 與 FBP，配合動畫看 sinogram。
3. 回 Bushberg 2012 Chapters 5-7 補 CT 儀器與劑量，讀 Hounsfield 1973 原文。
4. 轉超聲：Bushberg 2012 Chapters 8-9 加 Kremkau 2006 的儀器章，
   親手計反射系數與 Doppler 頻移各一次。
5. 最後讀 Bushberg 2012 Chapters 10-11 的影像質素，
   把 MTF、噪聲、DQE 與前面三種影像逐一對照。
6. 合上書，用「10 個深度問題」自測，答不出來的回到「詳解」對照，
   再回教科書找原文段落，這個閉環才是閱讀指南的正確用法。

## 本週檢查清單 Weekly Checklist

- [ ] 能寫出 Beer-Lambert 定律、HU 公式、Doppler 方程、反射系數公式
- [ ] 能解釋 bremsstrahlung 與 characteristic radiation 的譜形差異
- [ ] 能畫出 sinogram 概念圖並說明 ramp filter 的作用
- [ ] 能計算給定 Z 的反射比例與給定角度的血流速度
- [ ] 能比較 X-ray、CT、ultrasound 的風險、速度、成本與盲區
- [ ] 能定義 spatial resolution、contrast、noise、MTF、DQE
- [ ] 讀完 Hounsfield 1973 與 Cormack 1963 的摘要與結論
- [ ] 用 RSNA 或 AuntMinnie 看至少五幅真實影像並指出偽影

影像物理的終點不是公式，而是判斷：這幅圖可信嗎、缺了甚麼、
下一步做甚麼檢查。把本週的三條問題——衰減、回聲、噪聲交換——
帶進之後每一週，MRI、核醫學與光學影像都只是換了能量形式，
工程師的思考方式不變。
