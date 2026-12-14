# Week 9 Readings — FIR/IIR Filters & Signal Processing Tools (BMED2500)

> 本週是 BMED2500「Signals and Systems for Biomedical Engineers」由理論走向設計的一週：
> 你不再只是分析一個已給定的系統，而是要按臨床需求反過來決定濾波器。
> ECG 的基線漂移、50 Hz 工頻干擾、EEG 的肌電偽跡、EMG 的動作偽跡，
> 表面上是四個問題，骨子裏都是同一個問題——在通帶失真、阻帶抑制、相位、
> 延遲、穩定性與運算量之間作出可辯護的取捨。本閱讀指南把指定教材、
> 經典論文與工具文件串成一條學習路線，並指出每份材料應該讀甚麼、跳過甚麼、
> 以及讀完後要能親手算出甚麼。

> This week is the week in BMED2500, "Signals and Systems for Biomedical Engineers", when the course moves from theory to design: you no longer merely analyse a given system, but work backwards from clinical requirements to decide on a filter. ECG baseline wander, 50 Hz mains interference, EEG muscle artefacts, and EMG motion artefacts are superficially four problems, but at their core they are all the same problem — making a defensible trade-off among passband distortion, stopband suppression, phase, delay, stability, and computational load. This reading guide strings the set textbooks, classic papers, and tool documentation into a learning route, and points out what to read and what to skip in each piece of material, and what you should be able to calculate by hand after reading it.

## 本週學習目標 Pre-Week Objectives

修畢 Week 9 後，你應該能夠：

After completing Week 9, you should be able to:

1. 比較 FIR 與 IIR：線性相位 linear phase、穩定性 stability、運算複雜度。

   Compare FIR and IIR: linear phase, stability, and computational complexity.

2. 用窗函數法 windowing 設計 FIR（Rectangular、Hamming、Hann、Blackman、Kaiser）。

   Design FIR filters using the windowing method (Rectangular, Hamming, Hann, Blackman, Kaiser).

3. 用 Parks–McClellan 等波紋 optimal equiripple 方法設計 FIR。

   Design FIR filters using the Parks–McClellan optimal equiripple method.

4. 設計 IIR：Butterworth（最大平坦）、Chebyshev I/II、Elliptic。

   Design IIR filters: Butterworth (maximally flat), Chebyshev I/II, and Elliptic.

5. 把臨床需求翻譯成規格：通帶邊界 $\omega_p$、阻帶邊界 $\omega_s$、紋波、衰減。

   Translate clinical requirements into specifications: the passband edge $\omega_p$, the stopband edge $\omega_s$, ripple, and attenuation.

6. 實現結構：Direct Form I/II、Transposed、Cascade 二階節、Parallel。

   Realization structures: Direct Form I/II, Transposed, Cascade second-order sections, and Parallel.

7. 應用於生物醫學訊號：ECG 去噪、QRS 偵測、EEG 尖波、基線漂移移除。

   Apply filters to biomedical signals: ECG denoising, QRS detection, EEG spikes, and baseline-wander removal.

## 指定閱讀 Annotated Reading Guide

### 主教材 Primary Textbooks

- **Oppenheim 2010** 與 Schafer 合著《Discrete-Time Signal Processing》第 3 版，
  第 6–10 章。這是本週的理論骨幹：先讀窗函數法與等波紋的誤差定義，
  再讀雙線性變換 bilinear transform 與頻率變換。讀時要分清
  「逼近問題 approximation」與「實現問題 realization」是兩件事。

  **Oppenheim (2010)**, with Schafer, *Discrete-Time Signal Processing*, 3rd edition, Chapters 6–10. This is the theoretical backbone of the week: first read the error definitions for the windowing method and equiripple design, then read the bilinear transform and frequency transformation. While reading, clearly distinguish that the "approximation problem" and the "realization problem" are two different things.

- **Proakis 2006** 與 Manolakis 合著《Digital Signal Processing》第 4 版，
  第 7–10 章。例題密度高，適合用來練規格換算：由 dB 規格求 $\delta_p,\delta_s$，
  再估階數。與 Oppenheim 2010 對讀，可看同一公式的兩種推導次序。

  **Proakis (2006)**, with Manolakis, *Digital Signal Processing*, 4th edition, Chapters 7–10. The density of worked examples is high, making it suitable for practising specification conversion: finding $\delta_p,\delta_s$ from dB specifications, then estimating the order. Read against Oppenheim (2010), one can see two orders of derivation for the same formula.

- **Rangayyan 2015**《Biomedical Signal Analysis》第 2 版，第 4–6 章。
  這是把濾波器拉回臨床現場的關鍵：ECG 基線、工頻陷波、QRS 增強、
  EEG 偽跡。考試的應用題多半源於此書的場景，而非純數學變形。

  **Rangayyan (2015)**, *Biomedical Signal Analysis*, 2nd edition, Chapters 4–6. This is the key to pulling filters back to the clinical scene: the ECG baseline, mains notch filtering, QRS enhancement, and EEG artefacts. The application questions in the examination mostly come from the scenarios in this book, rather than from pure mathematical transformations.

### HKU 課程材料 Course Materials

- **BMED2500**（HKU SBME）Week 9 講義：FIR 設計（windowing、Parks–McClellan）、
  IIR 設計（Butterworth、Chebyshev、Elliptic）、濾波器結構與實現。

  **BMED2500** (HKU SBME) Week 9 lecture notes: FIR design (windowing, Parks–McClellan), IIR design (Butterworth, Chebyshev, Elliptic), and filter structures and realization.

- 建議次序：先講義建立地圖，再用 Oppenheim 2010 補證明，
  最後用 Rangayyan 2015 檢查「這個規格在臨床上合理嗎」。

  Recommended order: first use the lecture notes to build the map, then use Oppenheim (2010) to fill in the proofs, and finally use Rangayyan (2015) to check "is this specification clinically reasonable?"

### 經典論文 Key Papers

1. **Butterworth 1930**〈On the Theory of Filter Amplifiers〉。
   最大平坦 maximally flat 的原始想法只有幾頁，卻定義了
   $|H(j\omega)|^2=1/[1+(\omega/\omega_c)^{2n}]$。讀它要體會：
   平坦不是免費的，代價是過渡帶較寬、需要更高階數。

   **Butterworth (1930)**, "On the Theory of Filter Amplifiers". The original idea of maximal flatness takes only a few pages, yet it defines $|H(j\omega)|^2=1/[1+(\omega/\omega_c)^{2n}]$. Read it to appreciate that flatness is not free: the price is a wider transition band and the need for a higher order.

2. **Parks 1972** 與 McClellan〈A Program for the Design of Digital FIR Filters〉，
   以及 **McClellan 1972** 同期工作。等波紋設計把 Chebyshev 逼近
   與 Remez 交換演算法結合，至今 `remez`／`firpm` 仍是其後代。

   **Parks (1972)**, with McClellan, "A Program for the Design of Digital FIR Filters", together with the contemporary work of **McClellan (1972)**. Equiripple design combines Chebyshev approximation with the Remez exchange algorithm, and `remez`/`firpm` are still its descendants today.

3. **Kaiser 1974**〈Nonrecursive Digital Filter Design Using the
   $I_0$-sinh Window Function〉。Kaiser 窗用單一參數 $\beta$
   連續調節主瓣寬度與旁瓣高度，是窗函數法中最實用的設計工具。

   **Kaiser (1974)**, "Nonrecursive Digital Filter Design Using the $I_0$-sinh Window Function". The Kaiser window uses the single parameter $\beta$ to adjust the main-lobe width and sidelobe height continuously, and is the most practical design tool in the windowing method.

4. **Rabiner 1975** 與 Herrmann、Chan 合著的 FIR 階數估計工作，
   給出由過渡寬與紋波估計階數的經驗公式，至今仍用於初步估算。

   The FIR order-estimation work of **Rabiner (1975)**, with Herrmann and Chan, gives empirical formulas for estimating the order from the transition width and ripple, and is still used today for preliminary estimates.

5. **Pan 1985** 與 Tompkins〈A Real-Time QRS Detection Algorithm〉。
   5–15 Hz 帶通、微分、平方、移動窗積分的流水線，是「濾波器為
   偵測任務服務」的典範，而非追求波形保真。

   **Pan (1985)**, with Tompkins, "A Real-Time QRS Detection Algorithm". The pipeline of a 5–15 Hz band-pass filter, differentiation, squaring, and moving-window integration is the exemplar of "the filter serving the detection task", rather than pursuing waveform fidelity.

### 線上工具 Online Resources

- SciPy `scipy.signal`：`firwin`、`remez`、`butter`、`cheby1`、`cheby2`、
  `ellip`、`sosfilt`、`filtfilt`。本週實驗以此為主，理由見下文分歧二。

  SciPy `scipy.signal`: `firwin`, `remez`, `butter`, `cheby1`, `cheby2`, `ellip`, `sosfilt`, and `filtfilt`. This week's laboratory work is based mainly on this; for the reason, see Disagreement 2 below.

- MATLAB／Octave：`fir1`、`firls`、`firpm`（舊名 `remez`）、
  `butter`、`cheby1`、`cheby2`、`ellip`。注意正規化頻率以 Nyquist 為 1。

  MATLAB/Octave: `fir1`, `firls`, `firpm` (formerly named `remez`), `butter`, `cheby1`, `cheby2`, and `ellip`. Note that normalized frequency takes the Nyquist frequency as 1.

- Iowa Hills FIR 設計工具與 dsprelated.com 教程：適合直觀探索
  階數、紋波與過渡寬的互動，但不能代替手算規格換算。

  The Iowa Hills FIR design tool and the dsprelated.com tutorials: suitable for intuitively exploring the interaction of order, ripple, and transition width, but no substitute for hand-calculating specification conversions.

### 補充閱讀 Supplementary Reading

- **Antoniou 2017**《Digital Filters: Analysis, Design, and Signal
  Processing》第 2 版：結構與有限字長效應講得最細。

  **Antoniou (2017)**, *Digital Filters: Analysis, Design, and Signal Processing*, 2nd edition: the most detailed treatment of structures and finite-word-length effects.

- **Ifeachor 2002** 與 Jervis《Digital Signal Processing: A Practical
  Approach》第 2 版：工程實現與定點數的入門橋樑。

  **Ifeachor (2002)**, with Jervis, *Digital Signal Processing: A Practical Approach*, 2nd edition: an introductory bridge to engineering realization and fixed-point numbers.

- Dutta Roy 2015《Introduction to Digital Signal Processing》第 2 版：
  適合補 IIR 頻率變換的代數步驟。

  Dutta Roy (2015), *Introduction to Digital Signal Processing*, 2nd edition: suitable for filling in the algebraic steps of IIR frequency transformation.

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

  Mechanism: an ideal brick-wall filter requires an infinitely long, non-causal sinc impulse response, which does not exist in reality. Design is an exchange among four quantities: the transition width $\Delta\omega$, the passband ripple $\delta_p$, the stopband attenuation, and the order (cost).

- BME 應用：ECG 高通截止取 0.5 Hz 還是 5 Hz，取決於你要看
  ST 段形態（保真）還是只偵測 QRS（抗漂移），沒有免費的選擇。

  BME application: whether the ECG high-pass cutoff is taken as 0.5 Hz or 5 Hz depends on whether you want to look at ST-segment morphology (fidelity) or only detect the QRS (resistance to drift); there is no free choice.

- 具體數字：Butterworth 1930 的響應在 $\omega_c$ 處恒為 $-3.01$ dB，
  與階數無關；階數由 2 增至 4，$2\omega_c$ 處衰減由約 12.3 dB
  增至約 24.1 dB——每倍頻程約 $6n$ dB 是記住斜率的口訣。

  Concrete numbers: the response of Butterworth (1930) is constantly $-3.01$ dB at $\omega_c$, independent of order; as the order rises from 2 to 4, the attenuation at $2\omega_c$ rises from about 12.3 dB to about 24.1 dB — about $6n$ dB per octave is the mnemonic for remembering the slope.

### 模型 2：對稱性買到線性相位 — Oppenheim 2010

- 機制：FIR 係數對稱 $h[n]=h[M-n]$（或反對稱）時，
  相位 $\phi(\omega)=-\omega M/2$ 加上 0 或 $\pi$ 跳變，
  群延遲恒為 $M/2$ 個樣本，所有頻率成分同步延遲，波形不變形。

  Mechanism: when the FIR coefficients are symmetric, $h[n]=h[M-n]$ (or antisymmetric), the phase is $\phi(\omega)=-\omega M/2$ plus a jump of 0 or $\pi$, the group delay is constantly $M/2$ samples, and all frequency components are delayed in synchrony, so the waveform is not deformed.

- BME 應用：診斷級 ECG／EEG 要保留形態，線性相位 FIR 或
  零相位 `filtfilt` 是預設；QRS 偵測則可容忍相位失真。

  BME application: diagnostic-grade ECG/EEG must preserve morphology, so a linear-phase FIR or zero-phase `filtfilt` is the default; QRS detection, by contrast, can tolerate phase distortion.

- 具體數字：$M=100$、$f_s=500$ Hz 的 FIR 延遲 $50$ 樣本 $=100$ ms。
  即時監護報警若預算只有 50 ms，這個濾波器未算運算量已不合格。

  Concrete numbers: an FIR with $M=100$ and $f_s=500$ Hz delays by $50$ samples $=100$ ms. If a real-time monitoring alarm has a budget of only 50 ms, this filter already fails before its computational load is even counted.

### 模型 3：最優逼近是「誤差均攤」— Parks 1972

- 機制：Parks 1972 與 McClellan 1972 的等波紋設計最小化
  最大加權誤差（Chebyshev 準則），誤差在通帶與阻帶內等幅振盪。
  窗函數法則把誤差集中在過渡帶邊緣，通常不是最優。

  Mechanism: the equiripple design of Parks (1972) and McClellan (1972) minimizes the maximum weighted error (the Chebyshev criterion), with the error oscillating at equal magnitude in the passband and the stopband. The windowing method, by contrast, concentrates the error at the edge of the transition band and is usually not optimal.

- BME 應用：同樣規格下等波紋 FIR 階數常比 Hamming 窗低兩三成，
  在穿戴裝置上直接換算成功耗與延遲。

  BME application: under the same specification, an equiripple FIR order is often twenty to thirty percent lower than that of a Hamming window, which on a wearable device converts directly into power consumption and delay.

- 具體數字：過渡寬 $0.1\pi$、衰減 60 dB 時，Kaiser 估計約需
  階數 37；等波紋通常再省數階，而 Rectangular 窗衰減上限僅約 21 dB，
  加多少階都達不到 60 dB——這是「窗決定衰減天花板」的含義。

  Concrete numbers: with a transition width of $0.1\pi$ and 60 dB of attenuation, the Kaiser estimate needs an order of about 37; an equiripple design usually saves a few more orders, while the Rectangular window's attenuation ceiling is only about 21 dB, and no number of added orders can reach 60 dB — this is the meaning of "the window determines the attenuation ceiling".

### 模型 4：穩定性是極點的位置問題 — Rangayyan 2015

- 機制：IIR 的極點必須全在單位圓內。雙線性變換把左半 $s$ 平面
  一一映射到單位圓內，故由穩定模擬原型出發的 IIR 必然穩定；
  但係數量化、直接型實現仍可把極點推出圓外。

  Mechanism: all IIR poles must lie inside the unit circle. The bilinear transform maps the left-half $s$ plane one-to-one into the inside of the unit circle, so an IIR starting from a stable analogue prototype is necessarily stable; but coefficient quantization and a direct-form realization can still push poles outside the circle.

- BME 應用：植入式或床邊監護的 IIR 必須用 SOS 級聯並驗證
  量化後極點半徑；Rangayyan 2015 反覆強調臨床訊號的非平穩性
  使「設計時穩定」不等於「運行時安全」。

  BME application: an IIR in an implantable or bedside monitor must use an SOS cascade and verify the pole radii after quantization; Rangayyan (2015) repeatedly emphasizes that the non-stationarity of clinical signals means "stable at design time" is not the same as "safe at run time".

- 具體數字：極點半徑 $r=0.99$ 的諧振器衰減時間常數約
  $1/(1-r)=100$ 樣本；$f_s=250$ Hz 時振鈴約持續 0.4 秒，
  足以污染下一個心跳的 ST 段判讀。

  Concrete numbers: a resonator with pole radius $r=0.99$ has a decay time constant of about $1/(1-r)=100$ samples; at $f_s=250$ Hz the ringing lasts about 0.4 seconds, enough to contaminate interpretation of the ST segment of the next heartbeat.

### 模型 5：濾波器服務於任務，而非訊號本身 — Pan 1985

- 機制：Pan 1985 的 QRS 偵測鏈故意「扭曲」波形：5–15 Hz 帶通
  壓制 P/T 波與肌噪，微分放大斜率，平方使全為正，
  150 ms 移動窗積分把 QRS 能量攤成單一峰。保真度為零，
  可偵測性最高。

  Mechanism: the QRS detection chain of Pan (1985) deliberately "distorts" the waveform: a 5–15 Hz band-pass suppresses the P/T waves and muscle noise, differentiation amplifies the slope, squaring makes everything positive, and a 150 ms moving-window integration spreads the QRS energy into a single peak. The fidelity is zero, and the detectability is the highest.

- BME 應用：同一段 ECG，診斷顯示、QRS 偵測、心率變異分析
  需要三條不同的濾波鏈；先問任務，再定規格。

  BME application: for the same stretch of ECG, diagnostic display, QRS detection, and heart-rate-variability analysis need three different filter chains; ask about the task first, then set the specification.

- 具體數字：QRS 寬約 80–120 ms，能量集中 5–15 Hz；
  T 波主頻約 1–5 Hz。帶通下限由 0.5 Hz 抬到 5 Hz，
  T 波相對 QRS 可被壓低一個數量級以上，誤觸發隨之大減。

  Concrete numbers: the QRS is about 80–120 ms wide, with its energy concentrated at 5–15 Hz; the dominant frequency of the T wave is about 1–5 Hz. Raising the lower band-pass limit from 0.5 Hz to 5 Hz can suppress the T wave relative to the QRS by more than an order of magnitude, and false triggers decrease greatly as a result.

## 3 個根本分歧

### 分歧 1：形態保真時，線性相位 FIR 還是零相位 IIR 前後向濾波？

- FIR 派最強論證：因果、可即時、延遲已知且恒定，
  係數對稱時量化不破壞線性相位；監護與閉環刺激只能用因果濾波。

  The strongest argument of the FIR camp: causal, usable in real time, with a known and constant delay, and quantization does not destroy linear phase when the coefficients are symmetric; monitoring and closed-loop stimulation can only use causal filtering.

- `filtfilt` 派最強論證：前後向各濾一次使相位嚴格為零，
  幅頻平方使衰減加倍，低階 IIR 即可達標，離線分析成本最低。

  The strongest argument of the `filtfilt` camp: filtering once forwards and once backwards makes the phase strictly zero, squaring the magnitude response doubles the attenuation, and a low-order IIR can already meet the specification, giving the lowest cost for offline analysis.

- 含義 implication：離線研究可用 `filtfilt`，但要記得有效階數翻倍、
  截止頻率下移（$-3$ dB 點變 $-6$ dB），且邊界瞬態需 padding 處理；
  即時系統則必須接受 FIR 延遲或 IIR 相位失真，二選一無捷徑。

  Implication: offline research may use `filtfilt`, but remember that the effective order doubles, the cutoff frequency moves down (the $-3$ dB point becomes $-6$ dB), and boundary transients need padding; a real-time system, by contrast, must accept either FIR delay or IIR phase distortion — one of the two, with no shortcut.

### 分歧 2：設計工具應以 MATLAB 還是 Python／SciPy 為教學標準？

- MATLAB 派：`filterDesigner` 圖形介面、工業驗證歷史長，
  醫療器材廠商的既有驗證文件多以 MATLAB 為據。

  The MATLAB camp: the `filterDesigner` graphical interface and a long history of industrial validation, with most existing validation documents from medical-device manufacturers based on MATLAB.

- SciPy 派：免費、可重現、與數據科學流水線整合；
  `scipy.signal` 的 SOS 工具齊全，學生畢業後可繼續使用。

  The SciPy camp: free, reproducible, and integrated with the data-science pipeline; the SOS tools in `scipy.signal` are complete, and students can keep using them after graduating.

- 含義：本週以 SciPy 練習、MATLAB 對照函數名；真正要帶走的
  不是函數名，而是正規化頻率、SOS 與 `filtfilt` 的語義差異，
  這些在兩套工具中完全一致，換工具不換概念。

  Implication: this week, practise with SciPy and cross-check function names against MATLAB; what must really be taken away is not the function names, but the semantic differences concerning normalized frequency, SOS, and `filtfilt`, which are completely identical in the two toolsets — changing tools does not change the concepts.

### 分歧 3：工頻干擾用窄帶陷波，還是用自適應／模型化扣除？

- 陷波派：50 Hz 陷波 $Q=30$–$50$ 簡單、確定、可驗證，
  對診斷 ECG 的形態影響局限在窄帶。

  The notch camp: a 50 Hz notch with $Q=30$–$50$ is simple, deterministic, and verifiable, and its effect on diagnostic ECG morphology is confined to a narrow band.

- 自適應派：工頻頻率會漂移（49.8–50.2 Hz），且 QRS 的諧波
  落在 50 Hz 附近，固定陷波會削 QRS 並產生振鈴；
  自適應噪聲消除或模板扣除可跟蹤漂移。

  The adaptive camp: the mains frequency drifts (49.8–50.2 Hz), and QRS harmonics fall near 50 Hz, so a fixed notch will shave the QRS and produce ringing; adaptive noise cancellation or template subtraction can track the drift.

- 含義：規格書寫「50 Hz 抑制 40 dB」並不足夠，還要寫頻率漂移
  範圍、QRS 形態失真上限與振鈴時間，否則驗收時無從判定。

  Implication: writing "40 dB of suppression at 50 Hz" in a specification is not enough; the frequency-drift range, the upper limit on QRS morphology distortion, and the ringing time must also be written, otherwise there is no way to judge at acceptance.

## 10 個深度問題

1. 為何 Rectangular 窗加再多階也達不到 60 dB 阻帶衰減？

   Why can a Rectangular window, however many orders are added, not reach 60 dB of stopband attenuation?

2. Type I–IV 線性相位 FIR 各在 $\omega=0,\pi$ 有何強制零點，
   這如何限制它們能做低通、高通還是微分器？

   What forced zeros do Type I–IV linear-phase FIR filters each have at $\omega=0,\pi$, and how does this limit whether they can make a low-pass filter, a high-pass filter, or a differentiator?

3. 雙線性變換為何必然穩定，卻必然有頻率翹曲？預翹曲修復了甚麼、
   修復不了甚麼？

   Why is the bilinear transform necessarily stable yet necessarily subject to frequency warping? What does prewarping repair, and what can it not repair?

4. 同一規格下 Elliptic 階數最低，為何臨床 ECG 卻少用它？

   Under the same specification the Elliptic filter has the lowest order, so why is it seldom used for clinical ECG?

5. `filtfilt` 的有效幅頻與截止點如何改變？為何不能用於即時報警？

   How do the effective magnitude response and cutoff point of `filtfilt` change? Why can it not be used for real-time alarms?

6. 直接型高階 IIR 為何對係數量化敏感，SOS 級聯如何緩解？

   Why is a direct-form high-order IIR sensitive to coefficient quantization, and how does an SOS cascade relieve this?

7. Kaiser 窗的 $\beta$ 與階數如何分工？給定衰減與過渡寬，
   如何一步步算出兩者？

   How do the Kaiser window's $\beta$ and order divide the work? Given the attenuation and transition width, how are the two calculated step by step?

8. 群延遲非常數對 ECG 的 QRS 寬度與 ST 段量測有何具體後果？

   What concrete consequences does non-constant group delay have for measuring ECG QRS width and the ST segment?

9. 陷波器的 $Q$ 值如何同時決定工頻抑制、QRS 失真與振鈴時間？

   How does a notch filter's $Q$ value simultaneously determine mains suppression, QRS distortion, and ringing time?

10. 如何把「移除基線漂移但保留 ST 段」翻譯成可驗收的濾波規格？

   How can "remove baseline wander but preserve the ST segment" be translated into an acceptable filter specification?

## Deep Dive 1 窗函數法與吉布斯現象 Windowing and Gibbs

理想低通的衝激響應是無限長 sinc，截斷等於在頻域與窗的頻譜卷積：
主瓣寬度決定過渡寬，旁瓣高度決定紋波與衰減天花板。
Kaiser 1974 的洞見是讓窗形由 $\beta$ 連續調節，而非在
Hamming／Blackman 之間跳選。中文理解：窗不是「修飾」，
窗的頻譜就是你買到的誤差形狀。

The impulse response of an ideal low-pass filter is an infinitely long sinc, and truncation is equivalent to convolution in the frequency domain with the spectrum of the window: the main-lobe width determines the transition width, and the sidelobe height determines the ripple and the attenuation ceiling. The insight of Kaiser (1974) is to let the window shape be adjusted continuously by $\beta$, rather than jumping between Hamming and Blackman. In plain terms: the window is not a "decoration"; the spectrum of the window is exactly the error shape you are buying.

$$h[n]=h_d[n]\,w[n],\qquad h_d[n]=\frac{\omega_c}{\pi}\,
\mathrm{sinc}\!\left(\frac{\omega_c}{\pi}(n-M/2)\right)$$

變量：$h_d$ 理想響應，$w$ 窗，$M$ 階數，$\omega_c$ 截止角頻率。
數值例：$f_s=500$ Hz、低通截止 40 Hz 即 $\omega_c=0.16\pi$，
$M=100$ 時 $h_d[50]=0.16$，兩側第一零點在 $\pm 1/0.16\approx\pm6.25$
樣本處。Hamming 窗旁瓣 $-41.9$ dB、衰減約 53 dB；
Blackman 旁瓣 $-58.1$ dB、衰減約 74 dB，但主瓣寬 1.5 倍，
同階數下過渡帶更寬。真實案例：肌電 EMG 帶通 20–500 Hz
常用 Hamming FIR，正因 53 dB 已足夠而過渡帶較窄。

Variables: $h_d$ is the ideal response, $w$ is the window, $M$ is the order, and $\omega_c$ is the cutoff angular frequency. Numerical example: with $f_s=500$ Hz and a low-pass cutoff of 40 Hz, that is, $\omega_c=0.16\pi$, when $M=100$, $h_d[50]=0.16$, and the first zeros on the two sides are at $\pm 1/0.16\approx\pm6.25$ samples. The Hamming window has sidelobes of $-41.9$ dB and an attenuation of about 53 dB; Blackman has sidelobes of $-58.1$ dB and an attenuation of about 74 dB, but its main lobe is 1.5 times as wide, so at the same order its transition band is wider. Real case: an EMG band-pass filter of 20–500 Hz often uses a Hamming FIR, precisely because 53 dB is already enough and the transition band is narrower.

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

The method of Parks (1972) is optimal under the weighted Chebyshev criterion: the extrema of the error $E(\omega)=W(\omega)[H_d(\omega)-H(\omega)]$ alternate with equal magnitude. The alternation theorem guarantees the number of extremal points of the optimal solution, and the Remez exchange algorithm solves for it iteratively. In plain terms: optimal does not mean the error is small everywhere, but that the "worst place" is minimized, with the error spread evenly across the whole band.

$$ \min_{h}\ \max_{\omega\in\text{通帶}\cup\text{阻帶}}
\left|W(\omega)\big(H_d(\omega)-H(\omega)\big)\right| $$

變量：$W$ 加權（常取 $W=\delta_s/\delta_p$ 平衡兩帶），
$H_d$ 理想響應。數值例：$\delta_p=0.01$（約 0.087 dB 紋波）、
$\delta_s=0.001$（60 dB）、過渡寬 $0.1\pi$，
Rabiner 1975 估計階數約 37；同規格 Hamming 窗衰減僅 53 dB 不合格，
Blackman 需約 $12\pi/(0.1\pi)=120$ 階量級的主瓣條件，
差距一目了然。真實案例：穿戴 ECG 貼片的即時帶通多用
等波紋 FIR，以較少乘法換取電池壽命。

Variables: $W$ is the weighting (often taking $W=\delta_s/\delta_p$ to balance the two bands) and $H_d$ is the ideal response. Numerical example: with $\delta_p=0.01$ (about 0.087 dB of ripple), $\delta_s=0.001$ (60 dB), and a transition width of $0.1\pi$, Rabiner (1975) estimates an order of about 37; under the same specification a Hamming window's attenuation is only 53 dB and fails, while Blackman requires a main-lobe condition of the order of about $12\pi/(0.1\pi)=120$ in order, so the gap is obvious at a glance. Real case: the real-time band-pass filter in a wearable ECG patch mostly uses an equiripple FIR, exchanging fewer multiplications for battery life.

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

Butterworth (1930), Chebyshev, and Elliptic filters are first designed as prototypes in the analogue domain and then mapped into the digital domain through the bilinear transform. The mapping compresses the entire $j\Omega$ axis into one circuit of the unit circle, so there is no aliasing, but there is frequency warping, and prewarping is required.

$$s=\frac{2}{T}\frac{1-z^{-1}}{1+z^{-1}},\qquad
\Omega=\frac{2}{T}\tan\frac{\omega}{2}$$

變量：$T$ 採樣週期，$\Omega$ 模擬角頻率，$\omega$ 數位角頻率。
數值例：$f_s=500$ Hz、數位截止 50 Hz 即 $\omega=0.2\pi$，
預翹曲 $\Omega_c=1000\tan(0.1\pi)\approx324.9$ rad/s，
對應模擬頻率約 51.7 Hz；若不預翹曲直接用 50 Hz 原型，
實際數位截止會偏低約 3%。真實案例：EEG 0.5–50 Hz 帶通
若截止漂移，50 Hz 工頻恰落在邊界，抑制量對翹曲極敏感。

Variables: $T$ is the sampling period, $\Omega$ is the analogue angular frequency, and $\omega$ is the digital angular frequency. Numerical example: with $f_s=500$ Hz and a digital cutoff of 50 Hz, that is, $\omega=0.2\pi$, prewarping gives $\Omega_c=1000\tan(0.1\pi)\approx324.9$ rad/s, corresponding to an analogue frequency of about 51.7 Hz; if a 50 Hz prototype is used directly without prewarping, the actual digital cutoff will be about 3% too low. Real case: in an EEG 0.5–50 Hz band-pass filter, if the cutoff drifts, the 50 Hz mains interference falls exactly on the boundary, and the amount of suppression is extremely sensitive to warping.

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

The four-type classification of Oppenheim (2010) is determined by symmetry/antisymmetry and by whether $M$ is odd or even. Type I (symmetric, $M$ even) has no forced zero and can make a low-pass or high-pass filter; Type II (symmetric, $M$ odd) is forced to zero at $\omega=\pi$ and cannot make a high-pass filter; Type III (antisymmetric, $M$ even) is zero at both $0$ and $\pi$ and suits a differentiator; Type IV (antisymmetric, $M$ odd) is zero at $\omega=0$. Note that the original draft mistakenly wrote that Type I has a zero at $\pi$; this has been corrected here.

$$\tau_g(\omega)=-\frac{d\phi}{d\omega}=\frac{M}{2}\ \text{樣本}$$

變量：$\phi$ 相位，$\tau_g$ 群延遲。數值例：$M=64$、
$f_s=250$ Hz，延遲 $32$ 樣本 $=128$ ms；若與另一條
$M=32$ 的通道做差分比較，兩通道須先對齊 16 樣本，
否則 R 波峰位置差會被誤讀為傳導延遲。真實案例：
多導聯 ECG 的導聯間時序量測必須統一延遲，否則
QRS 電軸與傳導時間的結論全錯。

Variables: $\phi$ is the phase and $\tau_g$ is the group delay. Numerical example: with $M=64$ and $f_s=250$ Hz, the delay is $32$ samples $=128$ ms; if a differential comparison is made with another channel with $M=32$, the two channels must first be aligned by 16 samples, otherwise the difference in R-wave peak positions will be misread as a conduction delay. Real case: inter-lead timing measurements in multi-lead ECG must use a unified delay, otherwise the conclusions about the QRS electrical axis and conduction times will all be wrong.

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

The clinical chain of Rangayyan (2015) is usually divided by labour: a high-pass removes the baseline, a notch removes the mains interference, and a low-pass removes muscle noise, with each stage's specification accepted independently. Pan (1985), in turn, demonstrates the separation of the detection chain from the display chain. In plain terms: do not use one filter to solve every problem; cascading lets the distortion of each stage be measured and defended separately.

$$H_{\text{total}}(z)=H_{\text{HP}}(z)\,H_{\text{notch}}(z)\,
H_{\text{LP}}(z),\qquad \tau_{\text{total}}=\sum_i \tau_i$$

變量：各級傳遞函數與群延遲，總延遲為各級之和（線性相位時）。
數值例：ECG 顯示鏈高通 0.5 Hz（IIR 二階）、50 Hz 陷波
$Q=35$、低通 40 Hz（FIR $M=50$，$f_s=500$ Hz 延遲 50 ms）；
總延遲約 50 ms 加 IIR 的頻變延遲，報警路徑應另走
低延遲偵測鏈。真實案例：FDA Class II 監護儀的濾波器
變更需重新驗證 ST 段量測誤差，規格文件要寫明
測試訊號、容許誤差與邊界條件，而非只寫截止頻率。

Variables: the transfer function and group delay of each stage, with the total delay being the sum of the stages (in the linear-phase case). Numerical example: an ECG display chain with a 0.5 Hz high-pass (second-order IIR), a 50 Hz notch with $Q=35$, and a 40 Hz low-pass (FIR with $M=50$, delaying 50 ms at $f_s=500$ Hz); the total delay is about 50 ms plus the frequency-varying delay of the IIR, so the alarm path should take a separate low-delay detection chain. Real case: a filter change in an FDA Class II monitor requires revalidation of the ST-segment measurement error, and the specification document must state the test signal, the allowable error, and the boundary conditions, rather than only the cutoff frequency.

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

The transfer functions of FIR and IIR (note that all FIR poles are at the origin, so an FIR filter is always stable):

$$H_{\text{FIR}}(z)=\sum_{k=0}^{M}b_k z^{-k},\qquad
H_{\text{IIR}}(z)=\frac{\sum_{k=0}^{M}b_k z^{-k}}
{1+\sum_{k=1}^{N}a_k z^{-k}}$$

Butterworth 1930 幅頻與 Chebyshev I 型幅頻：

The magnitude response of Butterworth (1930) and the Type I Chebyshev magnitude response:

$$|H(j\Omega)|^2=\frac{1}{1+(\Omega/\Omega_c)^{2n}},\qquad
|H(j\Omega)|^2=\frac{1}{1+\varepsilon^2 T_n^2(\Omega/\Omega_p)}$$

變量：$n$ 階數，$\varepsilon$ 紋波因子，$T_n$ Chebyshev 多項式。
數值例：通帶紋波 1 dB 時
$\varepsilon=\sqrt{10^{0.1}-1}\approx0.509$；
$n=4$ Chebyshev 在 $2\Omega_p$ 處
$T_4(2)=97$，衰減約 $10\log_{10}(1+0.259\times9409)\approx33.9$ dB，
同階 Butterworth 約 24.1 dB——紋波換來的斜率約 10 dB。

Variables: $n$ is the order, $\varepsilon$ is the ripple factor, and $T_n$ is the Chebyshev polynomial. Numerical example: with a passband ripple of 1 dB, $\varepsilon=\sqrt{10^{0.1}-1}\approx0.509$; an $n=4$ Chebyshev filter at $2\Omega_p$ has $T_4(2)=97$ and an attenuation of about $10\log_{10}(1+0.259\times9409)\approx33.9$ dB, while a Butterworth filter of the same order gives about 24.1 dB — the slope bought with ripple is about 10 dB.

Kaiser 階數估計（原稿誤標為 Chebyshev 公式，此處更正）：

The Kaiser order estimate (mislabelled as a Chebyshev formula in the original draft, corrected here):

$$M\approx\frac{A-8}{2.285\,\Delta\omega},\qquad
A=-20\log_{10}\delta$$

變量：$A$ 衰減 dB，$\Delta\omega$ 過渡寬 rad。
數值例：$A=60$ dB、$\Delta\omega=0.1\pi\approx0.314$，
$M\approx52/(2.285\times0.314)\approx72$。
注意此式給的是 Kaiser 窗階數；等波紋階數通常更低，
兩者不可混用。$\beta$ 由 $A$ 決定：$A>50$ 時
$\beta=0.1102(A-8.7)$，$A=60$ 得 $\beta\approx5.65$。

Variables: $A$ is the attenuation in dB and $\Delta\omega$ is the transition width in rad. Numerical example: with $A=60$ dB and $\Delta\omega=0.1\pi\approx0.314$, $M\approx52/(2.285\times0.314)\approx72$. Note that this formula gives the Kaiser-window order; the equiripple order is usually lower, and the two must not be used interchangeably. $\beta$ is determined by $A$: when $A>50$, $\beta=0.1102(A-8.7)$, and $A=60$ gives $\beta\approx5.65$.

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

Key points in reading the table: the main-lobe width determines the transition width at a given order, and the attenuation column is a "ceiling" — the order can only narrow the transition band and cannot break through the window's attenuation limit (the essence of the Gibbs phenomenon).

## BME 應用規格速查 Applications

- ECG 基線漂移：高通 0.5 Hz（診斷）至 5 Hz（監護偵測）。

  ECG baseline wander: high-pass at 0.5 Hz (diagnosis) to 5 Hz (monitoring and detection).

- ECG 工頻：50／60 Hz 陷波，$Q=30$–$50$，注意振鈴。

  ECG mains interference: a 50/60 Hz notch with $Q=30$–$50$; watch out for ringing.

- QRS 偵測：帶通 5–15 Hz（Pan 1985），其後微分、平方、積分。

  QRS detection: band-pass 5–15 Hz (Pan (1985)), followed by differentiation, squaring, and integration.

- EMG：帶通 20–500 Hz，採樣率至少 1000 Hz。

  EMG: band-pass 20–500 Hz, with a sampling rate of at least 1000 Hz.

- EEG：帶通 0.5–50 Hz，偽跡常需 ICA 輔助，濾波不能解決一切。

  EEG: band-pass 0.5–50 Hz; artefacts often need ICA assistance, and filtering cannot solve everything.

- 延遲預算：即時系統先定總延遲，再分配給各級濾波器。

  Delay budget: in a real-time system, fix the total delay first, then allocate it among the filter stages.

- 相位要求：形態量測用線性相位或零相位；偵測可用最小相位。

  Phase requirement: use linear phase or zero phase for morphology measurement; minimum phase may be used for detection.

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

Key points in reading the code: the cutoff of `firwin` is the $-6$ dB point; the cutoff of `butter` is the $-3$ dB point; `sosfiltfilt` squares the magnitude response. These semantic differences are the most common source of lost marks in laboratory reports, so be sure to state them in the methods section.

## 評核對齊 Assessment Alignment

- BMED2500 Problem Set 3（Week 10）：濾波器設計專題。

  BMED2500 Problem Set 3 (Week 10): a special topic on filter design.

- BMED2500 Midterm（Week 10）：FIR／IIR 比較與設計方法。

  BMED2500 Midterm (Week 10): comparison of FIR/IIR and design methods.

- HKU SBME Lab 3：即時 ECG 濾波實現，延遲與穩定性實測。

  HKU SBME Lab 3: real-time ECG filter implementation, with measured delay and stability.

## 詳解 1 Rectangular 窗的衰減天花板

截斷等於頻域卷積 Rectangular 窗的 Dirichlet 核，
旁瓣峰值固定約 $-13.3$ dB，積分效應使阻帶紋波約 $-21$ dB。
增加階數只壓縮主瓣寬度（過渡帶變窄），旁瓣相對高度不變，
故衰減停在約 21 dB。這正是 Gibbs 現象：不連續點附近約 9%
過衝不隨階數消失，只向不連續點靠攏。要 60 dB 必須換窗
（Kaiser $\beta\approx5.65$）或改用等波紋設計。

Truncation is equivalent to convolution in the frequency domain with the Dirichlet kernel of the Rectangular window; the sidelobe peak is fixed at about $-13.3$ dB, and the integration effect makes the stopband ripple about $-21$ dB. Increasing the order only compresses the main-lobe width (narrowing the transition band) while the relative sidelobe height stays unchanged, so the attenuation stops at about 21 dB. This is exactly the Gibbs phenomenon: the roughly 9% overshoot near a discontinuity does not disappear with order, but only moves closer to the discontinuity. To reach 60 dB one must change the window (Kaiser $\beta\approx5.65$) or switch to an equiripple design.

## 詳解 2 四型線性相位的強制零點

對稱且 $M$ 偶（Type I）：無強制零點。對稱且 $M$ 奇
（Type II）：$H(\pi)=0$，不能做高通。反對稱且 $M$ 偶
（Type III）：$H(0)=H(\pi)=0$，相位含 $\pi/2$ 偏移，
適合微分器與 Hilbert 變換。反對稱且 $M$ 奇（Type IV）：
$H(0)=0$，可做高通型微分。推導只需把 $h[n]=\pm h[M-n]$
代入 $H(e^{j\omega})$ 並在 $\omega=0,\pi$ 求值，
成對項相消即得零點。選型先看任務需要哪端不為零。

Symmetric with $M$ even (Type I): no forced zero. Symmetric with $M$ odd (Type II): $H(\pi)=0$, so it cannot make a high-pass filter. Antisymmetric with $M$ even (Type III): $H(0)=H(\pi)=0$, and the phase contains a $\pi/2$ offset, making it suitable for differentiators and the Hilbert transform. Antisymmetric with $M$ odd (Type IV): $H(0)=0$, so it can make a high-pass-type differentiator. The derivation only requires substituting $h[n]=\pm h[M-n]$ into $H(e^{j\omega})$ and evaluating at $\omega=0,\pi$; the paired terms cancel and give the zeros. When choosing a type, first look at which end the task needs to be nonzero.

## 詳解 3 雙線性變換的穩定與翹曲

$s=(2/T)(1-z^{-1})/(1+z^{-1})$ 把左半平面一一映射到單位圓內：
$\mathrm{Re}(s)<0\iff|z|<1$，故穩定原型必得穩定數位濾波器，
且無混疊。代價是 $\Omega=(2/T)\tan(\omega/2)$ 的非線性：
高頻被壓縮。預翹曲只能令指定的關鍵頻率（如截止點）精確對齊，
其餘頻率仍翹曲，通帶形狀（如 Chebyshev 紋波邊界）會輕微變形。
數值見 Deep Dive 3：50 Hz 在 $f_s=500$ Hz 時翹曲約 3.4%。

$s=(2/T)(1-z^{-1})/(1+z^{-1})$ maps the left half-plane one-to-one into the inside of the unit circle: $\mathrm{Re}(s)<0\iff|z|<1$, so a stable prototype necessarily yields a stable digital filter, with no aliasing. The price is the nonlinearity of $\Omega=(2/T)\tan(\omega/2)$: high frequencies are compressed. Prewarping can only align specified critical frequencies (such as the cutoff point) exactly; the remaining frequencies are still warped, and the passband shape (such as the Chebyshev ripple boundary) deforms slightly. For the numbers, see Deep Dive 3: 50 Hz is warped by about 3.4% when $f_s=500$ Hz.

## 詳解 4 Elliptic 為何少用於臨床 ECG

Elliptic 在通帶與阻帶皆等波紋，階數最低，但相位非線性最嚴重、
群延遲在截止附近尖峰最高，且阻帶零點對係數量化敏感。
ECG 形態量測怕相位失真與振鈴，省下的幾階運算不值得
ST 段誤差與驗證成本。Elliptic 的主場是通訊通道濾波，
那裡只關心頻帶隔離。臨床鏈寧用 Butterworth 的平坦通帶
或線性相位 FIR，把失真預算花在可解釋之處。

An Elliptic filter is equiripple in both the passband and the stopband and has the lowest order, but its phase nonlinearity is the most severe, its group-delay peak near the cutoff is the highest, and its stopband zeros are sensitive to coefficient quantization. ECG morphology measurement fears phase distortion and ringing, and the few orders of computation saved are not worth the ST-segment error and the validation cost. The Elliptic filter's home ground is communications channel filtering, where only band isolation matters. A clinical chain would rather use the flat passband of a Butterworth filter or a linear-phase FIR, spending the distortion budget where it can be explained.

## 詳解 5 filtfilt 的有效響應

前向濾波 $H(z)$、反轉、再濾、再反轉，等效傳遞函數
$|H(e^{j\omega})|^2$，相位嚴格為零。後果：衰減 dB 數翻倍、
階數翻倍、原 $-3$ dB 截止點變 $-6$ dB，設計時要把截止
預先放寬。不能即時的原因是非因果：輸出依賴未來樣本，
且邊界需 padding 猜測訊號延續。離線研究可用，
但方法部分必須報告 padding 長度與有效截止。

Forward filtering with $H(z)$, reversing, filtering again, and reversing again gives an equivalent transfer function $|H(e^{j\omega})|^2$ with strictly zero phase. The consequences are that the attenuation in dB doubles, the order doubles, and the original $-3$ dB cutoff point becomes $-6$ dB, so the cutoff must be relaxed in advance during design. It cannot be real-time because it is non-causal: the output depends on future samples, and the boundaries require padding that guesses how the signal continues. It may be used in offline research, but the methods section must report the padding length and the effective cutoff.

## 詳解 6 直接型敏感度與 SOS

高階多項式係數的微小量化誤差可大幅移動根的位置，
尤其極點擠在單位圓附近時。SOS 把濾波器分解為二階節級聯，
每節只管一對極點，量化誤差局部化；再配合節排序與增益分配，
可控制溢出與噪聲。經驗法則：IIR 階數大於 4 一律用 SOS，
直接型只用於教學演示。驗證時要檢查量化後每節極點半徑 $<1$。

Small quantization errors in the coefficients of a high-order polynomial can move the roots a great deal, especially when the poles are crowded near the unit circle. SOS decomposes the filter into a cascade of second-order sections, each section governing only one pole pair, so quantization error is localized; combined with section ordering and gain allocation, overflow and noise can be controlled. The rule of thumb is: always use SOS for an IIR of order greater than 4, and use direct form only for teaching demonstrations. During verification, check that every section's pole radius after quantization is $<1$.

## 詳解 7 Kaiser 的 beta 與階數分工

$\beta$ 決定窗形，即衰減天花板；階數決定主瓣寬，
即過渡帶。步驟：先由衰減 $A$ 求 $\beta$
（$A=60$ dB 得 $\beta\approx5.65$），再由
$M\approx(A-8)/(2.285\Delta\omega)$ 求階數
（$\Delta\omega=0.1\pi$ 得 $M\approx72$）。
兩者不可互換：加大 $\beta$ 不收窄過渡帶，
加大階數不提高衰減上限。設計報告要同時寫出兩步。

$\beta$ determines the window shape, that is, the attenuation ceiling; the order determines the main-lobe width, that is, the transition band. The steps are: first find $\beta$ from the attenuation $A$ ($A=60$ dB gives $\beta\approx5.65$), then find the order from $M\approx(A-8)/(2.285\Delta\omega)$ ($\Delta\omega=0.1\pi$ gives $M\approx72$). The two cannot be interchanged: increasing $\beta$ does not narrow the transition band, and increasing the order does not raise the attenuation ceiling. A design report must show both steps.

## 詳解 8 群延遲與 ECG 量測

群延遲隨頻率變化時，QRS 的高頻成分與 ST 段的低頻成分
延遲不同，波形被「拉扯」：QRS 可變寬或出現假切跡，
ST 段抬高／壓低的量測點移位。數量級：IIR 高通 0.5 Hz
在 1 Hz 附近群延遲可達數百毫秒量級且陡變，
正是診斷標準限制高通截止的原因。對策是線性相位 FIR、
零相位離線濾波，或把量測定義在濾波後波形上並全程一致。

When group delay varies with frequency, the high-frequency components of the QRS and the low-frequency components of the ST segment are delayed by different amounts and the waveform is "pulled": the QRS can widen or develop false notches, and the measurement point for ST-segment elevation or depression shifts. In order of magnitude, an IIR high-pass at 0.5 Hz can have a group delay of the order of hundreds of milliseconds near 1 Hz, changing steeply, which is exactly why diagnostic standards limit the high-pass cutoff. The countermeasures are a linear-phase FIR, zero-phase offline filtering, or defining the measurement on the filtered waveform and keeping that definition consistent throughout.

## 詳解 9 陷波 Q 值的三方取捨

$Q=f_0/\Delta f$。$f_0=50$ Hz、$Q=35$ 時頻寬約 1.43 Hz，
工頻漂移 $\pm0.2$ Hz 仍在陷口內。$Q$ 太高：陷口太窄、
跟不上漂移，且衝激響應衰減時間約 $Q/(\pi f_0)\approx0.22$ 秒，
QRS 後振鈴污染 ST 段。$Q$ 太低：削掉更多 QRS 諧波，
形態失真。$Q=30$–$50$ 是抑制、失真、振鈴三者的折衷，
規格應同時給出三者的驗收上限。

$Q=f_0/\Delta f$. When $f_0=50$ Hz and $Q=35$, the bandwidth is about 1.43 Hz, so a mains drift of $\pm0.2$ Hz still lies inside the notch. If $Q$ is too high, the notch is too narrow to follow the drift, and the impulse-response decay time is about $Q/(\pi f_0)\approx0.22$ seconds, so ringing after the QRS contaminates the ST segment. If $Q$ is too low, more QRS harmonics are cut away and the morphology is distorted. $Q=30$–$50$ is a compromise among suppression, distortion, and ringing, and the specification should give acceptance limits for all three at the same time.

## 詳解 10 把臨床需求寫成可驗收規格

「移除基線漂移但保留 ST 段」須翻譯為：通帶 0.5–40 Hz
紋波 $\le0.5$ dB；0.1 Hz 以下衰減 $\ge20$ dB；
群延遲變化或線性相位延遲上限；用標準測試訊號
（如含已知 ST 抬高的合成 ECG）量測 ST 誤差 $\le25\ \mu$V；
邊界瞬態與報警延遲上限。每一項都要有測試方法與通過準則，
否則「截止 0.5 Hz」一句話無法驗收，也無法在供應商之間比較。

"Remove baseline wander but preserve the ST segment" must be translated into: passband 0.5–40 Hz with ripple $\le0.5$ dB; attenuation of $\ge20$ dB below 0.1 Hz; an upper limit on group-delay variation or on linear-phase delay; measurement, using a standard test signal (such as a synthetic ECG containing a known ST elevation), of an ST error $\le25\ \mu$V; and upper limits on boundary transients and alarm delay. Every item must have a test method and a pass criterion; otherwise the single phrase "0.5 Hz cutoff" cannot be accepted, nor can it be compared across vendors.

## 本週閱讀檢查清單 Reading Checklist

- [ ] Oppenheim 2010 第 7 章：窗函數法與 Kaiser 設計步驟

  Chapter 7 of Oppenheim (2010): the windowing method and the Kaiser design steps.

- [ ] Oppenheim 2010 第 7 章：等波紋與交替定理的陳述

  Chapter 7 of Oppenheim (2010): the statement of equiripple design and the alternation theorem.

- [ ] Proakis 2006：由 dB 規格求 $\delta_p,\delta_s$ 的例題

  Proakis (2006): worked examples of finding $\delta_p,\delta_s$ from dB specifications.

- [ ] Rangayyan 2015 第 4–6 章：ECG／EEG 濾波案例

  Chapters 4–6 of Rangayyan 2015: ECG/EEG filtering cases.

- [ ] Butterworth 1930 原文：最大平坦的定義

  The original Butterworth (1930) paper: the definition of maximal flatness.

- [ ] Parks 1972：等波紋程式的輸入輸出格式

  Parks (1972): the input and output format of the equiripple program.

- [ ] Pan 1985：QRS 偵測鏈每級的參數與理由

  Pan (1985): the parameters and rationale of each stage of the QRS detection chain.

- [ ] SciPy 文件：`firwin`、`remez`、`butter`、`sosfiltfilt` 語義

  The SciPy documentation: the semantics of `firwin`, `remez`, `butter`, and `sosfiltfilt`.

## 反思問題 Reflection Questions

1. 何時為生物醫學應用選 FIR 而非 IIR？用延遲與相位數字回答。

   When should FIR rather than IIR be chosen for a biomedical application? Answer using delay and phase numbers.

2. 雙線性變換如何處理頻率翹曲？預翹曲的極限在哪？

   How does the bilinear transform handle frequency warping? Where are the limits of prewarping?

3. 為何生物醫學濾波常用級聯結構而非單一高階濾波器？

   Why is a cascade structure commonly used in biomedical filtering rather than a single high-order filter?

4. 相位失真對 ECG 分析的臨床後果是甚麼？舉 ST 段為例。

   What are the clinical consequences of phase distortion for ECG analysis? Use the ST segment as an example.

5. Kaiser 窗的 $\beta$ 如何控制響應？與階數如何分工？

   How does the Kaiser window's $\beta$ control the response? How does it divide the work with the order?

> 讀完本週材料，你應該能把任何一句臨床需求，
> 翻譯成 $\omega_p,\omega_s,\delta_p,\delta_s$、階數、結構與驗收方法。
> 這正是 Week 10 設計專題與期中考的共同核心。

> After finishing this week's material, you should be able to translate any clinical requirement into $\omega_p,\omega_s,\delta_p,\delta_s$, an order, a structure, and an acceptance method. This is precisely the shared core of the Week 10 design project and the midterm examination.
