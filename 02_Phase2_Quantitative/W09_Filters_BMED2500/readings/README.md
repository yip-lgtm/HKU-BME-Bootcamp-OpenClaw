# Week 9 Readings — FIR/IIR Filters & Signal Processing Tools (BMED2500)

> 本週是 BMED2500「Signals and Systems for Biomedical Engineers」由理論走向設計的一週：
> 你不再只是分析一個已給定的系統，而是要按臨床需求反過來決定濾波器。
> ECG 的基線漂移、50 Hz 工頻干擾、EEG 的肌電偽跡、EMG 的動作偽跡，
> 表面上是四個問題，骨子裏都是同一個問題——在通帶失真、阻帶抑制、相位、
> 延遲、穩定性與運算量之間作出可辯護的取捨。本閱讀指南把指定教材、
> 經典論文與工具文件串成一條學習路線，並指出每份材料應該讀甚麼、跳過甚麼、
> 以及讀完後要能親手算出甚麼。

## 本週學習目標 Pre-Week Objectives

修畢 Week 9 後，你應該能夠：

1. 比較 FIR 與 IIR：線性相位 linear phase、穩定性 stability、運算複雜度。
2. 用窗函數法 windowing 設計 FIR（Rectangular、Hamming、Hann、Blackman、Kaiser）。
3. 用 Parks–McClellan 等波紋 optimal equiripple 方法設計 FIR。
4. 設計 IIR：Butterworth（最大平坦）、Chebyshev I/II、Elliptic。
5. 把臨床需求翻譯成規格：通帶邊界 $\omega_p$、阻帶邊界 $\omega_s$、紋波、衰減。
6. 實現結構：Direct Form I/II、Transposed、Cascade 二階節、Parallel。
7. 應用於生物醫學訊號：ECG 去噪、QRS 偵測、EEG 尖波、基線漂移移除。

## 指定閱讀 Annotated Reading Guide

### 主教材 Primary Textbooks

- **Oppenheim 2010** 與 Schafer 合著《Discrete-Time Signal Processing》第 3 版，
  第 6–10 章。這是本週的理論骨幹：先讀窗函數法與等波紋的誤差定義，
  再讀雙線性變換 bilinear transform 與頻率變換。讀時要分清
  「逼近問題 approximation」與「實現問題 realization」是兩件事。
- **Proakis 2006** 與 Manolakis 合著《Digital Signal Processing》第 4 版，
  第 7–10 章。例題密度高，適合用來練規格換算：由 dB 規格求 $\delta_p,\delta_s$，
  再估階數。與 Oppenheim 2010 對讀，可看同一公式的兩種推導次序。
- **Rangayyan 2015**《Biomedical Signal Analysis》第 2 版，第 4–6 章。
  這是把濾波器拉回臨床現場的關鍵：ECG 基線、工頻陷波、QRS 增強、
  EEG 偽跡。考試的應用題多半源於此書的場景，而非純數學變形。

### HKU 課程材料 Course Materials

- **BMED2500**（HKU SBME）Week 9 講義：FIR 設計（windowing、Parks–McClellan）、
  IIR 設計（Butterworth、Chebyshev、Elliptic）、濾波器結構與實現。
- 建議次序：先講義建立地圖，再用 Oppenheim 2010 補證明，
  最後用 Rangayyan 2015 檢查「這個規格在臨床上合理嗎」。

### 經典論文 Key Papers

1. **Butterworth 1930**〈On the Theory of Filter Amplifiers〉。
   最大平坦 maximally flat 的原始想法只有幾頁，卻定義了
   $|H(j\omega)|^2=1/[1+(\omega/\omega_c)^{2n}]$。讀它要體會：
   平坦不是免費的，代價是過渡帶較寬、需要更高階數。
2. **Parks 1972** 與 McClellan〈A Program for the Design of Digital FIR Filters〉，
   以及 **McClellan 1972** 同期工作。等波紋設計把 Chebyshev 逼近
   與 Remez 交換演算法結合，至今 `remez`／`firpm` 仍是其後代。
3. **Kaiser 1974**〈Nonrecursive Digital Filter Design Using the
   $I_0$-sinh Window Function〉。Kaiser 窗用單一參數 $\beta$
   連續調節主瓣寬度與旁瓣高度，是窗函數法中最實用的設計工具。
4. **Rabiner 1975** 與 Herrmann、Chan 合著的 FIR 階數估計工作，
   給出由過渡寬與紋波估計階數的經驗公式，至今仍用於初步估算。
5. **Pan 1985** 與 Tompkins〈A Real-Time QRS Detection Algorithm〉。
   5–15 Hz 帶通、微分、平方、移動窗積分的流水線，是「濾波器為
   偵測任務服務」的典範，而非追求波形保真。

### 線上工具 Online Resources

- SciPy `scipy.signal`：`firwin`、`remez`、`butter`、`cheby1`、`cheby2`、
  `ellip`、`sosfilt`、`filtfilt`。本週實驗以此為主，理由見下文分歧二。
- MATLAB／Octave：`fir1`、`firls`、`firpm`（舊名 `remez`）、
  `butter`、`cheby1`、`cheby2`、`ellip`。注意正規化頻率以 Nyquist 為 1。
- Iowa Hills FIR 設計工具與 dsprelated.com 教程：適合直觀探索
  階數、紋波與過渡寬的互動，但不能代替手算規格換算。

### 補充閱讀 Supplementary Reading

- **Antoniou 2017**《Digital Filters: Analysis, Design, and Signal
  Processing》第 2 版：結構與有限字長效應講得最細。
- **Ifeachor 2002** 與 Jervis《Digital Signal Processing: A Practical
  Approach》第 2 版：工程實現與定點數的入門橋樑。
- Dutta Roy 2015《Introduction to Digital Signal Processing》第 2 版：
  適合補 IIR 頻率變換的代數步驟。

## 中英對照術語表 Terminology

| English | 中文 | 本週含義 |
|---|---|---|
| FIR filter | 有限衝激響應濾波器 | $h[n]$ 長度有限，極點全在原點 |
| IIR filter | 無限衝激響應濾波器 | 含回授，極點位置決定穩定性 |
| passband / stopband | 通帶／阻帶 | 保留／抑制的頻率範圍 |
| transition band | 過渡帶 | $\omega_p$ 與 $\omega_s$ 之間的緩衝區 |
| ripple | 紋波 | 通帶或阻帶內的增益起伏 |
| equiripple | 等波紋 | 誤差極值等幅的最優逼近 |
| linear phase | 線性相位 | 群延遲為常數，波形不變形 |
| group delay | 群延遲 | $-d\phi/d\omega$，包絡的延遲 |
| bilinear transform | 雙線性變換 | $s$ 平面到 $z$ 平面的穩定映射 |
| frequency warping | 頻率翹曲 | 雙線性變換造成的頻率壓縮 |
| windowing | 窗函數法 | 截斷理想衝激響應並加窗 |
| Gibbs phenomenon | 吉布斯現象 | 不連續點附近的過衝不隨階數消失 |
| notch filter | 陷波濾波器 | 窄帶抑制如 50 Hz 工頻 |
| baseline wander | 基線漂移 | 呼吸與電極移動造成的低頻漂移 |
| second-order section | 二階節 SOS | 級聯實現的基本單元 |
| zero-phase filtering | 零相位濾波 | 前後向濾波，如 `filtfilt` |

## 5 個核心心智模型

### 模型 1：濾波器是「規格的取捨」而非「頻率的牆」— Butterworth 1930

- 機制 mechanism：理想磚牆 brick-wall 濾波器需要無限長、非因果的
  sinc 衝激響應，現實中不存在。設計就是在四個量之間交換：
  過渡寬 $\Delta\omega$、通帶紋波 $\delta_p$、阻帶衰減、階數（成本）。
- BME 應用：ECG 高通截止取 0.5 Hz 還是 5 Hz，取決於你要看
  ST 段形態（保真）還是只偵測 QRS（抗漂移），沒有免費的選擇。
- 具體數字：Butterworth 1930 的響應在 $\omega_c$ 處恒為 $-3.01$ dB，
  與階數無關；階數由 2 增至 4，$2\omega_c$ 處衰減由約 12.3 dB
  增至約 24.1 dB——每倍頻程約 $6n$ dB 是記住斜率的口訣。

### 模型 2：對稱性買到線性相位 — Oppenheim 2010

- 機制：FIR 係數對稱 $h[n]=h[M-n]$（或反對稱）時，
  相位 $\phi(\omega)=-\omega M/2$ 加上 0 或 $\pi$ 跳變，
  群延遲恒為 $M/2$ 個樣本，所有頻率成分同步延遲，波形不變形。
- BME 應用：診斷級 ECG／EEG 要保留形態，線性相位 FIR 或
  零相位 `filtfilt` 是預設；QRS 偵測則可容忍相位失真。
- 具體數字：$M=100$、$f_s=500$ Hz 的 FIR 延遲 $50$ 樣本 $=100$ ms。
  即時監護報警若預算只有 50 ms，這個濾波器未算運算量已不合格。

### 模型 3：最優逼近是「誤差均攤」— Parks 1972

- 機制：Parks 1972 與 McClellan 1972 的等波紋設計最小化
  最大加權誤差（Chebyshev 準則），誤差在通帶與阻帶內等幅振盪。
  窗函數法則把誤差集中在過渡帶邊緣，通常不是最優。
- BME 應用：同樣規格下等波紋 FIR 階數常比 Hamming 窗低兩三成，
  在穿戴裝置上直接換算成功耗與延遲。
- 具體數字：過渡寬 $0.1\pi$、衰減 60 dB 時，Kaiser 估計約需
  階數 37；等波紋通常再省數階，而 Rectangular 窗衰減上限僅約 21 dB，
  加多少階都達不到 60 dB——這是「窗決定衰減天花板」的含義。

### 模型 4：穩定性是極點的位置問題 — Rangayyan 2015

- 機制：IIR 的極點必須全在單位圓內。雙線性變換把左半 $s$ 平面
  一一映射到單位圓內，故由穩定模擬原型出發的 IIR 必然穩定；
  但係數量化、直接型實現仍可把極點推出圓外。
- BME 應用：植入式或床邊監護的 IIR 必須用 SOS 級聯並驗證
  量化後極點半徑；Rangayyan 2015 反覆強調臨床訊號的非平穩性
  使「設計時穩定」不等於「運行時安全」。
- 具體數字：極點半徑 $r=0.99$ 的諧振器衰減時間常數約
  $1/(1-r)=100$ 樣本；$f_s=250$ Hz 時振鈴約持續 0.4 秒，
  足以污染下一個心跳的 ST 段判讀。

### 模型 5：濾波器服務於任務，而非訊號本身 — Pan 1985

- 機制：Pan 1985 的 QRS 偵測鏈故意「扭曲」波形：5–15 Hz 帶通
  壓制 P/T 波與肌噪，微分放大斜率，平方使全為正，
  150 ms 移動窗積分把 QRS 能量攤成單一峰。保真度為零，
  可偵測性最高。
- BME 應用：同一段 ECG，診斷顯示、QRS 偵測、心率變異分析
  需要三條不同的濾波鏈；先問任務，再定規格。
- 具體數字：QRS 寬約 80–120 ms，能量集中 5–15 Hz；
  T 波主頻約 1–5 Hz。帶通下限由 0.5 Hz 抬到 5 Hz，
  T 波相對 QRS 可被壓低一個數量級以上，誤觸發隨之大減。

## 3 個根本分歧

### 分歧 1：形態保真時，線性相位 FIR 還是零相位 IIR 前後向濾波？

- FIR 派最強論證：因果、可即時、延遲已知且恒定，
  係數對稱時量化不破壞線性相位；監護與閉環刺激只能用因果濾波。
- `filtfilt` 派最強論證：前後向各濾一次使相位嚴格為零，
  幅頻平方使衰減加倍，低階 IIR 即可達標，離線分析成本最低。
- 含義 implication：離線研究可用 `filtfilt`，但要記得有效階數翻倍、
  截止頻率下移（$-3$ dB 點變 $-6$ dB），且邊界瞬態需 padding 處理；
  即時系統則必須接受 FIR 延遲或 IIR 相位失真，二選一無捷徑。

### 分歧 2：設計工具應以 MATLAB 還是 Python／SciPy 為教學標準？

- MATLAB 派：`filterDesigner` 圖形介面、工業驗證歷史長，
  醫療器材廠商的既有驗證文件多以 MATLAB 為據。
- SciPy 派：免費、可重現、與數據科學流水線整合；
  `scipy.signal` 的 SOS 工具齊全，學生畢業後可繼續使用。
- 含義：本週以 SciPy 練習、MATLAB 對照函數名；真正要帶走的
  不是函數名，而是正規化頻率、SOS 與 `filtfilt` 的語義差異，
  這些在兩套工具中完全一致，換工具不換概念。

### 分歧 3：工頻干擾用窄帶陷波，還是用自適應／模型化扣除？

- 陷波派：50 Hz 陷波 $Q=30$–$50$ 簡單、確定、可驗證，
  對診斷 ECG 的形態影響局限在窄帶。
- 自適應派：工頻頻率會漂移（49.8–50.2 Hz），且 QRS 的諧波
  落在 50 Hz 附近，固定陷波會削 QRS 並產生振鈴；
  自適應噪聲消除或模板扣除可跟蹤漂移。
- 含義：規格書寫「50 Hz 抑制 40 dB」並不足夠，還要寫頻率漂移
  範圍、QRS 形態失真上限與振鈴時間，否則驗收時無從判定。

## 10 個深度問題

1. 為何 Rectangular 窗加再多階也達不到 60 dB 阻帶衰減？
2. Type I–IV 線性相位 FIR 各在 $\omega=0,\pi$ 有何強制零點，
   這如何限制它們能做低通、高通還是微分器？
3. 雙線性變換為何必然穩定，卻必然有頻率翹曲？預翹曲修復了甚麼、
   修復不了甚麼？
4. 同一規格下 Elliptic 階數最低，為何臨床 ECG 卻少用它？
5. `filtfilt` 的有效幅頻與截止點如何改變？為何不能用於即時報警？
6. 直接型高階 IIR 為何對係數量化敏感，SOS 級聯如何緩解？
7. Kaiser 窗的 $\beta$ 與階數如何分工？給定衰減與過渡寬，
   如何一步步算出兩者？
8. 群延遲非常數對 ECG 的 QRS 寬度與 ST 段量測有何具體後果？
9. 陷波器的 $Q$ 值如何同時決定工頻抑制、QRS 失真與振鈴時間？
10. 如何把「移除基線漂移但保留 ST 段」翻譯成可驗收的濾波規格？

## Deep Dive 1 窗函數法與吉布斯現象 Windowing and Gibbs

理想低通的衝激響應是無限長 sinc，截斷等於在頻域與窗的頻譜卷積：
主瓣寬度決定過渡寬，旁瓣高度決定紋波與衰減天花板。
Kaiser 1974 的洞見是讓窗形由 $\beta$ 連續調節，而非在
Hamming／Blackman 之間跳選。中文理解：窗不是「修飾」，
窗的頻譜就是你買到的誤差形狀。

$$h[n]=h_d[n]\,w[n],\qquad h_d[n]=\frac{\omega_c}{\pi}\,
\mathrm{sinc}\!\left(\frac{\omega_c}{\pi}(n-M/2)\right)$$

變量：$h_d$ 理想響應，$w$ 窗，$M$ 階數，$\omega_c$ 截止角頻率。
數值例：$f_s=500$ Hz、低通截止 40 Hz 即 $\omega_c=0.16\pi$，
$M=100$ 時 $h_d[50]=0.16$，兩側第一零點在 $\pm 1/0.16\approx\pm6.25$
樣本處。Hamming 窗旁瓣 $-41.9$ dB、衰減約 53 dB；
Blackman 旁瓣 $-58.1$ dB、衰減約 74 dB，但主瓣寬 1.5 倍，
同階數下過渡帶更寬。真實案例：肌電 EMG 帶通 20–500 Hz
常用 Hamming FIR，正因 53 dB 已足夠而過渡帶較窄。

```mermaid
flowchart LR
  A[理想 sinc] --> B[截斷加窗]
  B --> C[頻域卷積]
  C --> D[主瓣決定過渡寬]
  C --> E[旁瓣決定衰減]
```

## Deep Dive 2 等波紋最優設計 Equiripple Design

Parks 1972 的方法在加權 Chebyshev 準則下最優：
誤差 $E(\omega)=W(\omega)[H_d(\omega)-H(\omega)]$ 的極值等幅交替。
交替定理 alternation theorem 保證最優解的極值點數目，
Remez 交換演算法迭代求解。中文理解：最優不是誤差處處小，
而是「最壞處」最小，誤差被均攤到整個頻帶。

$$ \min_{h}\ \max_{\omega\in\text{通帶}\cup\text{阻帶}}
\left|W(\omega)\big(H_d(\omega)-H(\omega)\big)\right| $$

變量：$W$ 加權（常取 $W=\delta_s/\delta_p$ 平衡兩帶），
$H_d$ 理想響應。數值例：$\delta_p=0.01$（約 0.087 dB 紋波）、
$\delta_s=0.001$（60 dB）、過渡寬 $0.1\pi$，
Rabiner 1975 估計階數約 37；同規格 Hamming 窗衰減僅 53 dB 不合格，
Blackman 需約 $12\pi/(0.1\pi)=120$ 階量級的主瓣條件，
差距一目了然。真實案例：穿戴 ECG 貼片的即時帶通多用
等波紋 FIR，以較少乘法換取電池壽命。

```mermaid
graph TD
  A[規格] --> B[估計階數]
  B --> C[Remez 交換]
  C --> D[檢查極值交替]
  D -->|未收斂| C
  D -->|收斂| E[係數輸出]
```

## Deep Dive 3 IIR 原型與雙線性變換 Bilinear Transform

Butterworth 1930、Chebyshev、Elliptic 先在模擬域設計原型，
再經雙線性變換映射到數位域。映射把整個 $j\Omega$ 軸壓進
單位圓一圈，故無混疊 aliasing，卻有頻率翹曲，須預翹曲。

$$s=\frac{2}{T}\frac{1-z^{-1}}{1+z^{-1}},\qquad
\Omega=\frac{2}{T}\tan\frac{\omega}{2}$$

變量：$T$ 採樣週期，$\Omega$ 模擬角頻率，$\omega$ 數位角頻率。
數值例：$f_s=500$ Hz、數位截止 50 Hz 即 $\omega=0.2\pi$，
預翹曲 $\Omega_c=1000\tan(0.1\pi)\approx324.9$ rad/s，
對應模擬頻率約 51.7 Hz；若不預翹曲直接用 50 Hz 原型，
實際數位截止會偏低約 3%。真實案例：EEG 0.5–50 Hz 帶通
若截止漂移，50 Hz 工頻恰落在邊界，抑制量對翹曲極敏感。

```mermaid
sequenceDiagram
  participant S as 規格
  participant P as 模擬原型
  participant Z as 數位濾波器
  S->>P: 預翹曲截止頻率
  P->>Z: 雙線性變換
  Z->>S: 驗證幅頻與極點
```

## Deep Dive 4 線性相位四型與群延遲 Linear Phase Types

Oppenheim 2010 的四型分類由對稱／反對稱與 $M$ 奇偶決定。
Type I（對稱、$M$ 偶）無強制零點，可做低通／高通；
Type II（對稱、$M$ 奇）在 $\omega=\pi$ 強制為零，不能做高通；
Type III（反對稱、$M$ 偶）在 $0,\pi$ 皆為零，適合微分器；
Type IV（反對稱、$M$ 奇）在 $\omega=0$ 為零。
注意原稿把 Type I 誤寫為在 $\pi$ 有零點，此處已更正。

$$\tau_g(\omega)=-\frac{d\phi}{d\omega}=\frac{M}{2}\ \text{樣本}$$

變量：$\phi$ 相位，$\tau_g$ 群延遲。數值例：$M=64$、
$f_s=250$ Hz，延遲 $32$ 樣本 $=128$ ms；若與另一條
$M=32$ 的通道做差分比較，兩通道須先對齊 16 樣本，
否則 R 波峰位置差會被誤讀為傳導延遲。真實案例：
多導聯 ECG 的導聯間時序量測必須統一延遲，否則
QRS 電軸與傳導時間的結論全錯。

```mermaid
stateDiagram-v2
  [*] --> 對稱
  [*] --> 反對稱
  對稱 --> TypeI
  對稱 --> TypeII
  反對稱 --> TypeIII
  反對稱 --> TypeIV
```

## Deep Dive 5 生物醫學濾波鏈與驗證 Biomedical Chains

Rangayyan 2015 的臨床鏈通常分工：高通去基線、陷波去工頻、
低通去肌噪，各級規格獨立驗收。Pan 1985 則示範偵測鏈
與顯示鏈分離。中文理解：不要用一個濾波器解決所有問題，
級聯讓每級的失真可被單獨量測與辯護。

$$H_{\text{total}}(z)=H_{\text{HP}}(z)\,H_{\text{notch}}(z)\,
H_{\text{LP}}(z),\qquad \tau_{\text{total}}=\sum_i \tau_i$$

變量：各級傳遞函數與群延遲，總延遲為各級之和（線性相位時）。
數值例：ECG 顯示鏈高通 0.5 Hz（IIR 二階）、50 Hz 陷波
$Q=35$、低通 40 Hz（FIR $M=50$，$f_s=500$ Hz 延遲 50 ms）；
總延遲約 50 ms 加 IIR 的頻變延遲，報警路徑應另走
低延遲偵測鏈。真實案例：FDA Class II 監護儀的濾波器
變更需重新驗證 ST 段量測誤差，規格文件要寫明
測試訊號、容許誤差與邊界條件，而非只寫截止頻率。

```mermaid
classDiagram
  class 濾波鏈 {
    +高通去基線
    +陷波去工頻
    +低通去肌噪
  }
  class 顯示鏈
  class 偵測鏈
  濾波鏈 <|-- 顯示鏈
  濾波鏈 <|-- 偵測鏈
```

```mermaid
mindmap
  root((Week 9 濾波器))
    FIR
      窗函數法
      等波紋
    IIR
      Butterworth
      Chebyshev
      Elliptic
    應用
      ECG
      EEG
      EMG
```

## 核心公式彙總 Core Equations

FIR 與 IIR 的傳遞函數（注意 FIR 極點全在原點，故恒穩定）：

$$H_{\text{FIR}}(z)=\sum_{k=0}^{M}b_k z^{-k},\qquad
H_{\text{IIR}}(z)=\frac{\sum_{k=0}^{M}b_k z^{-k}}
{1+\sum_{k=1}^{N}a_k z^{-k}}$$

Butterworth 1930 幅頻與 Chebyshev I 型幅頻：

$$|H(j\Omega)|^2=\frac{1}{1+(\Omega/\Omega_c)^{2n}},\qquad
|H(j\Omega)|^2=\frac{1}{1+\varepsilon^2 T_n^2(\Omega/\Omega_p)}$$

變量：$n$ 階數，$\varepsilon$ 紋波因子，$T_n$ Chebyshev 多項式。
數值例：通帶紋波 1 dB 時
$\varepsilon=\sqrt{10^{0.1}-1}\approx0.509$；
$n=4$ Chebyshev 在 $2\Omega_p$ 處
$T_4(2)=97$，衰減約 $10\log_{10}(1+0.259\times9409)\approx33.9$ dB，
同階 Butterworth 約 24.1 dB——紋波換來的斜率約 10 dB。

Kaiser 階數估計（原稿誤標為 Chebyshev 公式，此處更正）：

$$M\approx\frac{A-8}{2.285\,\Delta\omega},\qquad
A=-20\log_{10}\delta$$

變量：$A$ 衰減 dB，$\Delta\omega$ 過渡寬 rad。
數值例：$A=60$ dB、$\Delta\omega=0.1\pi\approx0.314$，
$M\approx52/(2.285\times0.314)\approx72$。
注意此式給的是 Kaiser 窗階數；等波紋階數通常更低，
兩者不可混用。$\beta$ 由 $A$ 決定：$A>50$ 時
$\beta=0.1102(A-8.7)$，$A=60$ 得 $\beta\approx5.65$。

## 窗函數比較表 Window Comparison

| Window | 主瓣寬 Main lobe | 峰值旁瓣 Peak sidelobe | 衰減 Attenuation |
|---|---|---|---|
| Rectangular | $4\pi/(M+1)$ | $-13.3$ dB | 約 21 dB |
| Hann | $8\pi/(M+1)$ | $-31.5$ dB | 約 44 dB |
| Hamming | $8\pi/(M+1)$ | $-41.9$ dB | 約 53 dB |
| Blackman | $12\pi/(M+1)$ | $-58.1$ dB | 約 74 dB |
| Kaiser $\beta=8$ | 可調 | 約 $-56$ dB | 約 70 dB |

讀表要點：主瓣寬決定同階數的過渡寬，衰減欄是「天花板」——
階數只能收窄過渡帶，不能突破窗的衰減上限（Gibbs 現象的本質）。

## BME 應用規格速查 Applications

- ECG 基線漂移：高通 0.5 Hz（診斷）至 5 Hz（監護偵測）。
- ECG 工頻：50／60 Hz 陷波，$Q=30$–$50$，注意振鈴。
- QRS 偵測：帶通 5–15 Hz（Pan 1985），其後微分、平方、積分。
- EMG：帶通 20–500 Hz，採樣率至少 1000 Hz。
- EEG：帶通 0.5–50 Hz，偽跡常需 ICA 輔助，濾波不能解決一切。
- 延遲預算：即時系統先定總延遲，再分配給各級濾波器。
- 相位要求：形態量測用線性相位或零相位；偵測可用最小相位。

## 工具速查 Tools

```python
import numpy as np
from scipy import signal

fs = 500.0
# FIR: Hamming 窗低通 40 Hz, 101 taps
fir = signal.firwin(101, 40, fs=fs, window="hamming")
# FIR: 等波紋 (Parks-McClellan), 通帶 0-40, 阻帶 60-250
remez = signal.remez(61, [0, 40, 60, 250], [1, 0], fs=fs)
# IIR: 4 階 Butterworth 高通 0.5 Hz, 用 SOS 實現
sos = signal.butter(4, 0.5, btype="highpass", fs=fs, output="sos")
y = signal.sosfilt(sos, ecg)          # 因果, 有相位失真
y0 = signal.sosfiltfilt(sos, ecg)     # 零相位, 僅供離線
# 50 Hz 陷波, Q=35
b, a = signal.iirnotch(50, 35, fs=fs)
```

讀碼要點：`firwin` 的截止是 $-6$ dB 點；`butter` 的截止是
$-3$ dB 點；`sosfiltfilt` 使幅頻平方。這些語義差異是
實驗報告最常見的失分點，務必在方法部分寫明。

## 評核對齊 Assessment Alignment

- BMED2500 Problem Set 3（Week 10）：濾波器設計專題。
- BMED2500 Midterm（Week 10）：FIR／IIR 比較與設計方法。
- HKU SBME Lab 3：即時 ECG 濾波實現，延遲與穩定性實測。

## 詳解 1 Rectangular 窗的衰減天花板

截斷等於頻域卷積 Rectangular 窗的 Dirichlet 核，
旁瓣峰值固定約 $-13.3$ dB，積分效應使阻帶紋波約 $-21$ dB。
增加階數只壓縮主瓣寬度（過渡帶變窄），旁瓣相對高度不變，
故衰減停在約 21 dB。這正是 Gibbs 現象：不連續點附近約 9%
過衝不隨階數消失，只向不連續點靠攏。要 60 dB 必須換窗
（Kaiser $\beta\approx5.65$）或改用等波紋設計。

## 詳解 2 四型線性相位的強制零點

對稱且 $M$ 偶（Type I）：無強制零點。對稱且 $M$ 奇
（Type II）：$H(\pi)=0$，不能做高通。反對稱且 $M$ 偶
（Type III）：$H(0)=H(\pi)=0$，相位含 $\pi/2$ 偏移，
適合微分器與 Hilbert 變換。反對稱且 $M$ 奇（Type IV）：
$H(0)=0$，可做高通型微分。推導只需把 $h[n]=\pm h[M-n]$
代入 $H(e^{j\omega})$ 並在 $\omega=0,\pi$ 求值，
成對項相消即得零點。選型先看任務需要哪端不為零。

## 詳解 3 雙線性變換的穩定與翹曲

$s=(2/T)(1-z^{-1})/(1+z^{-1})$ 把左半平面一一映射到單位圓內：
$\mathrm{Re}(s)<0\iff|z|<1$，故穩定原型必得穩定數位濾波器，
且無混疊。代價是 $\Omega=(2/T)\tan(\omega/2)$ 的非線性：
高頻被壓縮。預翹曲只能令指定的關鍵頻率（如截止點）精確對齊，
其餘頻率仍翹曲，通帶形狀（如 Chebyshev 紋波邊界）會輕微變形。
數值見 Deep Dive 3：50 Hz 在 $f_s=500$ Hz 時翹曲約 3.4%。

## 詳解 4 Elliptic 為何少用於臨床 ECG

Elliptic 在通帶與阻帶皆等波紋，階數最低，但相位非線性最嚴重、
群延遲在截止附近尖峰最高，且阻帶零點對係數量化敏感。
ECG 形態量測怕相位失真與振鈴，省下的幾階運算不值得
ST 段誤差與驗證成本。Elliptic 的主場是通訊通道濾波，
那裡只關心頻帶隔離。臨床鏈寧用 Butterworth 的平坦通帶
或線性相位 FIR，把失真預算花在可解釋之處。

## 詳解 5 filtfilt 的有效響應

前向濾波 $H(z)$、反轉、再濾、再反轉，等效傳遞函數
$|H(e^{j\omega})|^2$，相位嚴格為零。後果：衰減 dB 數翻倍、
階數翻倍、原 $-3$ dB 截止點變 $-6$ dB，設計時要把截止
預先放寬。不能即時的原因是非因果：輸出依賴未來樣本，
且邊界需 padding 猜測訊號延續。離線研究可用，
但方法部分必須報告 padding 長度與有效截止。

## 詳解 6 直接型敏感度與 SOS

高階多項式係數的微小量化誤差可大幅移動根的位置，
尤其極點擠在單位圓附近時。SOS 把濾波器分解為二階節級聯，
每節只管一對極點，量化誤差局部化；再配合節排序與增益分配，
可控制溢出與噪聲。經驗法則：IIR 階數大於 4 一律用 SOS，
直接型只用於教學演示。驗證時要檢查量化後每節極點半徑 $<1$。

## 詳解 7 Kaiser 的 beta 與階數分工

$\beta$ 決定窗形，即衰減天花板；階數決定主瓣寬，
即過渡帶。步驟：先由衰減 $A$ 求 $\beta$
（$A=60$ dB 得 $\beta\approx5.65$），再由
$M\approx(A-8)/(2.285\Delta\omega)$ 求階數
（$\Delta\omega=0.1\pi$ 得 $M\approx72$）。
兩者不可互換：加大 $\beta$ 不收窄過渡帶，
加大階數不提高衰減上限。設計報告要同時寫出兩步。

## 詳解 8 群延遲與 ECG 量測

群延遲隨頻率變化時，QRS 的高頻成分與 ST 段的低頻成分
延遲不同，波形被「拉扯」：QRS 可變寬或出現假切跡，
ST 段抬高／壓低的量測點移位。數量級：IIR 高通 0.5 Hz
在 1 Hz 附近群延遲可達數百毫秒量級且陡變，
正是診斷標準限制高通截止的原因。對策是線性相位 FIR、
零相位離線濾波，或把量測定義在濾波後波形上並全程一致。

## 詳解 9 陷波 Q 值的三方取捨

$Q=f_0/\Delta f$。$f_0=50$ Hz、$Q=35$ 時頻寬約 1.43 Hz，
工頻漂移 $\pm0.2$ Hz 仍在陷口內。$Q$ 太高：陷口太窄、
跟不上漂移，且衝激響應衰減時間約 $Q/(\pi f_0)\approx0.22$ 秒，
QRS 後振鈴污染 ST 段。$Q$ 太低：削掉更多 QRS 諧波，
形態失真。$Q=30$–$50$ 是抑制、失真、振鈴三者的折衷，
規格應同時給出三者的驗收上限。

## 詳解 10 把臨床需求寫成可驗收規格

「移除基線漂移但保留 ST 段」須翻譯為：通帶 0.5–40 Hz
紋波 $\le0.5$ dB；0.1 Hz 以下衰減 $\ge20$ dB；
群延遲變化或線性相位延遲上限；用標準測試訊號
（如含已知 ST 抬高的合成 ECG）量測 ST 誤差 $\le25\ \mu$V；
邊界瞬態與報警延遲上限。每一項都要有測試方法與通過準則，
否則「截止 0.5 Hz」一句話無法驗收，也無法在供應商之間比較。

## 本週閱讀檢查清單 Reading Checklist

- [ ] Oppenheim 2010 第 7 章：窗函數法與 Kaiser 設計步驟
- [ ] Oppenheim 2010 第 7 章：等波紋與交替定理的陳述
- [ ] Proakis 2006：由 dB 規格求 $\delta_p,\delta_s$ 的例題
- [ ] Rangayyan 2015 第 4–6 章：ECG／EEG 濾波案例
- [ ] Butterworth 1930 原文：最大平坦的定義
- [ ] Parks 1972：等波紋程式的輸入輸出格式
- [ ] Pan 1985：QRS 偵測鏈每級的參數與理由
- [ ] SciPy 文件：`firwin`、`remez`、`butter`、`sosfiltfilt` 語義

## 反思問題 Reflection Questions

1. 何時為生物醫學應用選 FIR 而非 IIR？用延遲與相位數字回答。
2. 雙線性變換如何處理頻率翹曲？預翹曲的極限在哪？
3. 為何生物醫學濾波常用級聯結構而非單一高階濾波器？
4. 相位失真對 ECG 分析的臨床後果是甚麼？舉 ST 段為例。
5. Kaiser 窗的 $\beta$ 如何控制響應？與階數如何分工？

> 讀完本週材料，你應該能把任何一句臨床需求，
> 翻譯成 $\omega_p,\omega_s,\delta_p,\delta_s$、階數、結構與驗收方法。
> 這正是 Week 10 設計專題與期中考的共同核心。
