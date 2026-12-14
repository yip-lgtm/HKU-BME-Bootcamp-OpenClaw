# Week 21 Notes — Advanced Biomedical Signals (BMED4504)

> **Course 課程**: BMED4504 — Advanced Biomedical Signal Processing 進階生物醫學訊號處理
> **Course**: BMED4504 — Advanced Biomedical Signal Processing
> **Week 週次**: 21 of 24 | **Phase 階段**: 4 (Advanced Research 進階研究)
> **Week**: 21 of 24 | **Phase**: 4 (Advanced Research)
> **Prerequisites 先修**: Linear algebra 線性代數、signals and systems 訊號與系統、probability 機率、Fourier analysis 傅里葉分析
> **Prerequisites**: Linear algebra, signals and systems, probability, and Fourier analysis
> **CE advantage 土木工程優勢**: 結構健康監測 structural health monitoring 的振動分析經驗，可直接遷移到 EEG、ECG、EMG 的非平穩訊號分析。
> **CE advantage**: Vibration-analysis experience from structural health monitoring transfers directly to the analysis of non-stationary EEG, ECG, and EMG signals.

本週核心問題只有一句：當生理訊號既非平穩 non-stationary、又混有偽跡 artifact、採樣成本又高時，
我們如何用數學上站得住腳的方法，把「有臨床意義的成分」從「量測到的混合物」中分離出來？
答案不是單一演算法，而是一組互補工具：小波 wavelet 看時頻、ICA 分離獨立源、
自適應濾波 adaptive filtering 追蹤時變噪聲、壓縮感知 compressive sensing 用稀疏性換採樣量，
而時頻不確定性原理 uncertainty principle 則劃定所有工具都不能逾越的邊界。

The core question this week can be stated in one sentence: when a physiological signal is non-stationary, contaminated by artifacts, and expensive to sample, how can we use mathematically defensible methods to separate the clinically meaningful components from the measured mixture? The answer is not a single algorithm but a set of complementary tools: wavelets examine time and frequency, ICA separates independent sources, adaptive filtering tracks time-varying noise, and compressive sensing trades sparsity for a reduced sampling burden, while the time-frequency uncertainty principle defines a boundary that none of these tools can cross.

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|------|---------|----------|
| 非平穩訊號 | non-stationary signal | 統計特性隨時間改變，如癲癇發作 EEG |
| 小波變換 | wavelet transform | 多尺度時頻分解 |
| 尺度 / 平移 | scale / translation | 小波的伸縮與位置參數 a、b |
| 近似係數 | approximation coefficients | 低頻、粗尺度成分 |
| 細節係數 | detail coefficients | 高頻、細尺度成分 |
| 消失矩 | vanishing moments | 小波能消去多項式趨勢的階數 |
| 獨立成分分析 | independent component analysis, ICA | 盲源分離 blind source separation |
| 非高斯性 | non-Gaussianity | ICA 的可辨識性來源 |
| 負熵 | negentropy | 與高斯分佈的熵差 |
| 峰度 | kurtosis | 四階累積量，超高斯為正 |
| 自適應濾波 | adaptive filtering | 係數隨誤差即時更新的濾波器 |
| 步長 | step size, μ | LMS 收斂速度與穩態誤差的旋鈕 |
| 稀疏性 | sparsity | 某基底下只有少數係數非零 |
| 限制等距性 | restricted isometry property, RIP | 測量矩陣近似保距的條件 |
| 基追蹤 | basis pursuit | ℓ1 最小化重建 |
| 時頻解析度 | time-frequency resolution | 時間與頻率定位的精細程度 |
| 交叉項 | cross-terms | Wigner-Ville 分佈的干擾項 |
| 偽跡 | artifact | 眼動、肌電、工頻等非目標成分 |

## 5 個核心心智模型

### 模型 1：小波多尺度顯微鏡 — 尺度即頻率的倒數

**學者與年份**：Mallat 1989 建立多解析度分析 multiresolution analysis 與快速小波演算法；
Daubechies 1992 系統化緊支撐正交小波，dbN 家族至今仍是去噪與壓縮的主力。

**Scholars and years**: Mallat (1989) established multiresolution analysis and the fast wavelet algorithm; Daubechies (1992) systematised compactly supported orthogonal wavelets, and the dbN family remains a mainstay of denoising and compression today.

**機制 mechanism**：傅里葉變換用無限長的正弦波探測訊號，得到頻率卻丟失時間；
小波用有限長、零均值的「小波包」在不同尺度 a 與位置 b 上滑動相關。
尺度小代表波形壓縮、對應高頻、時間定位精確；尺度大代表波形拉伸、對應低頻、頻率定位精確。
這正是「顯微鏡」隱喻：放大倍率改變時，看見的細節層級也改變。

**Mechanism**: The Fourier transform probes a signal with infinitely long sinusoids, obtaining frequency while losing time; a wavelet instead uses a finite-length, zero-mean wavelet packet that slides in correlation across different scales a and positions b. A small scale means a compressed waveform, corresponding to high frequency and precise time localisation; a large scale means a stretched waveform, corresponding to low frequency and precise frequency localisation. This is exactly the microscope metaphor: as the magnification changes, the level of detail that becomes visible changes as well.

連續小波變換 continuous wavelet transform, CWT 定義為：

The continuous wavelet transform, CWT, is defined as:

$$
W_f(a,b)=\int_{-\infty}^{\infty} f(t)\,\psi_{a,b}^{*}(t)\,dt,\qquad
\psi_{a,b}(t)=\frac{1}{\sqrt{|a|}}\psi\!\left(\frac{t-b}{a}\right)
$$

其中 f(t) 是訊號、ψ 是母小波 mother wavelet、a 是尺度、b 是平移、上標 * 是共軛。
正規化因子 1/√|a| 使每個尺度的小波能量相同，係數大小才可跨尺度比較。

Here f(t) is the signal, ψ is the mother wavelet, a is the scale, b is the translation, and the superscript * denotes the conjugate. The normalisation factor 1/√|a| gives the wavelet the same energy at every scale, so coefficient magnitudes can be compared across scales.

**BME 應用與具體數字**：EEG 癲癇棘波 spike 持續約 20–70 ms、頻率成分約 14–50 Hz；
以 256 Hz 採樣、db4 小波分解 5 層，細節層 d3 約對應 16–32 Hz、d4 約對應 8–16 Hz，
棘波能量集中在 d3–d4，而慢波背景留在近似層。db4 有 4 個消失矩、支撐長度 7，
能消去三次多項式趨勢，因此基線漂移 baseline wander 不易污染細節係數。
常用小波選擇：Haar 適合階躍邊緣、dbN 通用、symN 近對稱相位較線性、
coifN 近線性相位、Morlet 適合時頻圖視覺化。

**BME application and specific numbers**: An EEG epileptic spike lasts about 20–70 ms and has frequency components of about 14–50 Hz; with sampling at 256 Hz and a five-level db4 wavelet decomposition, detail level d3 corresponds approximately to 16–32 Hz and d4 to 8–16 Hz, so spike energy is concentrated in d3–d4 while the slow-wave background remains in the approximation level. The db4 wavelet has 4 vanishing moments and a support length of 7, and can annihilate cubic polynomial trends, so baseline wander does not readily contaminate the detail coefficients. Common wavelet choices are: Haar for step edges, dbN for general use, symN for near symmetry and a more linear phase, coifN for near-linear phase, and Morlet for visualising time-frequency plots.

### 模型 2：ICA 雞尾酒會 — 獨立性就是可分離性

**學者與年份**：Bell 1995 提出 Infomax 原則；Hyvarinen 1999 提出 FastICA，
以負熵近似快速求解，成為 EEG 偽跡去除的標準工具。

**Scholars and years**: Bell (1995) proposed the Infomax principle; Hyvarinen (1999) proposed FastICA, which solves the problem rapidly using an approximation to negentropy and became the standard tool for EEG artifact removal.

**機制 mechanism**：量測 x 是未知獨立源 s 經未知混合矩陣 A 的線性混合，
ICA 尋找解混矩陣 W ≈ A⁻¹，使輸出 y = Wx 盡量統計獨立。
關鍵洞見是：高斯分佈旋轉不變，所以只有非高斯性 non-Gaussianity 能鎖定正確方向；
這也是「至多一個源可為高斯」的根本原因（詳解 2 會證明）。

**Mechanism**: The measurement x is a linear mixture, through an unknown mixing matrix A, of unknown independent sources s, and ICA seeks an unmixing matrix W ≈ A⁻¹ such that the output y = Wx is as statistically independent as possible. The key insight is that a Gaussian distribution is rotationally invariant, so only non-Gaussianity can lock onto the correct direction; this is also the fundamental reason why at most one source may be Gaussian (Detailed Solution 2 will prove this).

$$
\mathbf{x}=A\mathbf{s},\qquad \mathbf{y}=W\mathbf{x},\qquad W\approx A^{-1}
$$

其中 x 是 m 通道量測、s 是 n 個源、A 是 m×n 混合矩陣、W 是解混矩陣。
假設有三：源統計獨立、至多一個高斯源、量測數 m ≥ 源數 n。

Here x is the m-channel measurement, s comprises n sources, A is the m×n mixing matrix, and W is the unmixing matrix. There are three assumptions: the sources are statistically independent, at most one source is Gaussian, and the number of measurements m is at least the number of sources n.

非高斯性的量度有峰度 kurtosis 與負熵 negentropy：

Measures of non-Gaussianity include kurtosis and negentropy:

$$
\kappa_4(y)=E[y^4]-3\big(E[y^2]\big)^2,\qquad J(y)=H(y_{\text{gauss}})-H(y)
$$

其中 E 是期望值、H 是微分熵 differential entropy。κ>0 為超高斯 super-Gaussian（如語音、眼動尖峰），
κ<0 為次高斯 sub-Gaussian（如正弦波），κ=0 為高斯。J(y) ≥ 0，越大越非高斯。

Here E is the expected value and H is differential entropy. κ>0 indicates a super-Gaussian distribution (such as speech or eye-movement spikes), κ<0 a sub-Gaussian distribution (such as a sinusoid), and κ=0 a Gaussian distribution. J(y) ≥ 0, and the larger it is, the more non-Gaussian the distribution.

**BME 應用與具體數字**：64 通道 EEG 以 500 Hz 記錄，眨眼偽跡在額極通道可達 100–200 μV，
遠大於腦電本身 10–50 μV；ICA 分離後，眼動成分的地形圖 topomap 集中在 Fp1/Fp2，
移除該成分再重建，可保留其餘腦訊號而非整段丟棄。其他應用：ECG 去基線漂移、
EMG 去心電干擾、fMRI 去心跳與呼吸噪聲。注意 ICA 成分有排列與尺度不確定性，
成分編號與正負號本身沒有生理意義，必須用地形圖與頻譜判讀。

**BME application and specific numbers**: In 64-channel EEG recorded at 500 Hz, a blink artifact can reach 100–200 μV in the frontopolar channels, far larger than the brain activity itself at 10–50 μV; after ICA separation, the topomap of the eye-movement component is concentrated at Fp1/Fp2, and removing that component before reconstruction preserves the remaining brain signal rather than discarding the whole segment. Other applications include removing baseline wander from ECG, cardiac interference from EMG, and heartbeat and respiratory noise from fMRI. Note that ICA components have permutation and scale indeterminacy: component numbers and signs have no physiological meaning in themselves and must be interpreted using topomaps and spectra.

### 模型 3：自適應濾波 — 用誤差即時修正自己

**學者與年份**：Widrow 1960 與 Hoff 提出 LMS 演算法，最初用於自適應線性神經元；
其後 Widrow 1975 將自適應噪聲消除 adaptive noise cancellation 系統化。

**Scholars and years**: Widrow (1960), together with Hoff, proposed the LMS algorithm, originally for the adaptive linear neuron; Widrow (1975) later systematised adaptive noise cancellation.

**機制 mechanism**：當噪聲特性未知或隨時間改變，固定濾波器無能為力。
自適應濾波器維護一組權重 w(n)，用參考噪聲 x(n) 預測主通道中的噪聲 y(n)，
誤差 e(n)=d(n)−y(n) 既是輸出（乾淨訊號），也是更新權重的梯度訊號。
這是一個閉迴路：估計得越準，誤差越小；環境改變時，誤差變大並推動權重追蹤。

**Mechanism**: When the noise characteristics are unknown or change over time, a fixed filter is powerless. An adaptive filter maintains a set of weights w(n), uses reference noise x(n) to predict the noise y(n) in the primary channel, and the error e(n)=d(n)−y(n) is both the output (the clean signal) and the gradient signal used to update the weights. This is a closed loop: the more accurate the estimate, the smaller the error; when the environment changes, the error grows and drives the weights to track it.

最小均方 least mean squares, LMS 更新式為：

The least mean squares, LMS, update equations are:

$$
e(n)=d(n)-\mathbf{w}^{T}(n)\mathbf{x}(n),\qquad
\mathbf{w}(n+1)=\mathbf{w}(n)+\mu\,e(n)\,\mathbf{x}(n)
$$

其中 d(n) 是主輸入、x(n) 是參考輸入向量、w(n) 是濾波器權重、μ 是步長 step size。
穩定條件為 0 < μ < 2/λmax，λmax 是輸入自相關矩陣 R=E[xxᵀ] 的最大特徵值。

Here d(n) is the primary input, x(n) is the reference input vector, w(n) is the filter weight vector, and μ is the step size. The stability condition is 0 < μ < 2/λmax, where λmax is the largest eigenvalue of the input autocorrelation matrix R=E[xxᵀ].

**BME 應用與具體數字**：胎兒心電 fetal ECG 振幅約 10–50 μV，母體心電約 1 mV，
相差 20–100 倍；以母體胸部電極為參考、腹部電極為主輸入，LMS 或 RLS 自適應消除母體成分後，
才看得見胎兒 QRS。步長典型值 μ=0.001–0.1：μ 太大發散或穩態誤差大，μ 太小追蹤慢。
遞迴最小平方 recursive least squares, RLS 每步用逆相關矩陣 P(n) 加權，
約 M 步（M 為濾波器長度）即可收斂，代價是 O(M²) 運算量；LMS 只有 O(M) 但收斂慢得多。

**BME application and specific numbers**: Fetal ECG has an amplitude of about 10–50 μV, whereas maternal ECG is about 1 mV, a difference of 20–100 times; using a maternal chest electrode as the reference and an abdominal electrode as the primary input, the fetal QRS becomes visible only after LMS or RLS adaptively cancels the maternal component. Typical step sizes are μ=0.001–0.1: if μ is too large the algorithm diverges or the steady-state error is large, and if μ is too small tracking is slow. Recursive least squares, RLS, weights each step with the inverse correlation matrix P(n) and can converge in about M steps (where M is the filter length), at the cost of O(M²) computation; LMS requires only O(M) but converges much more slowly.

### 模型 4：壓縮感知 — 稀疏性可以代替採樣率

**學者與年份**：Candes 2006 與 Tao 證明在 RIP 條件下 ℓ1 最小化可精確重建稀疏訊號；
Donoho 2006 同期獨立建立壓縮感知 compressed sensing 的理論框架。

**Scholars and years**: Candes (2006), together with Tao, proved that under the RIP condition ℓ1 minimisation can exactly reconstruct a sparse signal; Donoho (2006) independently established the theoretical framework of compressed sensing at the same time.

**機制 mechanism**：奈奎斯特 Nyquist 要求 f_s ≥ 2f_max，但多數生理訊號在合適基底下是稀疏的：
MRI 影像在小波域、EEG 在時空域、CT 在梯度域都只有少數大係數。
壓縮感知先用隨機測量矩陣 Φ 把 N 維訊號壓到 m ≪ N 維，再靠稀疏先驗與 ℓ1 最小化重建，
把「採樣後壓縮」反轉為「採樣即壓縮」。

**Mechanism**: Nyquist requires f_s ≥ 2f_max, but most physiological signals are sparse in a suitable basis: MRI images in the wavelet domain, EEG in the spatiotemporal domain, and CT in the gradient domain all have only a few large coefficients. Compressive sensing first uses a random measurement matrix Φ to compress an N-dimensional signal to m ≪ N dimensions, then reconstructs it using a sparsity prior and ℓ1 minimisation, reversing sample-then-compress into sampling as compression.

$$
\mathbf{x}=\Psi\boldsymbol{\alpha},\quad \|\boldsymbol{\alpha}\|_0=K\ll N,\qquad
\mathbf{y}=\Phi\mathbf{x},\quad m\ge c\,K\log(N/K)
$$

其中 Ψ 是稀疏基底、α 是稀疏係數、K 是非零係數數、Φ 是 m×N 測量矩陣、c 是常數。
重建以基追蹤 basis pursuit 求解：

Here Ψ is the sparsity basis, α is the sparse coefficient vector, K is the number of non-zero coefficients, Φ is the m×N measurement matrix, and c is a constant. Reconstruction is solved by basis pursuit:

$$
\min_{\boldsymbol{\alpha}}\ \|\boldsymbol{\alpha}\|_1
\quad\text{s.t.}\quad \|\mathbf{y}-\Phi\Psi\boldsymbol{\alpha}\|_2<\varepsilon
$$

其中 ε 是容許的量測噪聲水平。貪婪替代法是正交匹配追蹤 orthogonal matching pursuit, OMP：
每步選與殘差最相關的原子、更新殘差，直到殘差夠小。

Here ε is the allowable measurement-noise level. A greedy alternative is orthogonal matching pursuit, OMP: at each step, choose the atom most correlated with the residual and update the residual until it is small enough.

**BME 應用與具體數字**：若 N=10000、K=200，取 c≈2，則 m ≥ 2×200×log(50) ≈ 1565，
即約 6.4 倍壓縮仍可重建。臨床上壓縮感知 MRI 已達 5–10 倍加速、CT 劑量降 4–6 倍、
EEG 壓縮 10–50 倍，fMRI 亦可即時重建；代價是重建運算與對稀疏假設的依賴——
訊號若不稀疏（例如寬頻肌電污染的 EEG），重建品質會急劇下降。

**BME application and specific numbers**: If N=10000 and K=200, taking c≈2 gives m ≥ 2×200×log(50) ≈ 1565, so roughly 6.4-fold compression can still be reconstructed. Clinically, compressive-sensing MRI has achieved 5–10-fold acceleration, CT dose has fallen 4–6-fold, EEG can be compressed 10–50-fold, and fMRI can also be reconstructed in real time; the costs are reconstruction computation and dependence on the sparsity assumption—if the signal is not sparse (for example, EEG contaminated by broadband muscle activity), reconstruction quality deteriorates sharply.

### 模型 5：時頻不確定性 — 解析度是一筆守恆的預算

**學者與年份**：Gabor 1946 將不確定性原理引入訊號分析並提出 Gabor 原子；
Wigner 1932 與 Ville 1948 分別提出 Wigner-Ville 分佈 WVD。

**Scholars and years**: Gabor (1946) introduced the uncertainty principle into signal analysis and proposed Gabor atoms; Wigner (1932) and Ville (1948) respectively proposed the Wigner-Ville distribution, WVD.

**機制 mechanism**：時間定位越精確，頻率定位必然越模糊，反之亦然，
這不是儀器不夠好，而是傅里葉對偶的數學必然。所有時頻工具只是在這筆預算內分配：
STFT 用固定窗口、每處同樣的時間/頻率解析度；CWT 用多尺度、高頻處時間精、頻率粗，
低頻處相反；WVD 名義上解析度最佳，卻付出交叉項干擾的代價。

**Mechanism**: The more precise the time localisation, the more blurred the frequency localisation necessarily becomes, and vice versa; this is not a matter of inadequate instrumentation but a mathematical necessity of Fourier duality. Every time-frequency tool merely allocates within this budget: the STFT uses a fixed window with the same time and frequency resolution everywhere; the CWT uses multiple scales, with precise time and coarse frequency at high frequencies and the reverse at low frequencies; the WVD nominally has the best resolution but pays the price of cross-term interference.

$$
\sigma_t\,\sigma_\omega \ge \frac{1}{2}
$$

其中 σ_t 是時間寬度的標準差、σ_ω 是角頻率寬度的標準差；等號僅對高斯包絡 Gabor 原子成立。
例如要分辨相距 2 Hz 的兩個節律，窗口至少約 0.5 s，此時 50 ms 的棘波在時間上必然被抹平。

Here σ_t is the standard deviation of the time width and σ_ω is the standard deviation of the angular-frequency width; equality holds only for a Gaussian-envelope Gabor atom. For example, resolving two rhythms separated by 2 Hz requires a window of at least about 0.5 s, at which point a 50 ms spike is necessarily smeared out in time.

Wigner-Ville 分佈與短時傅里葉變換 STFT 分別為：

The Wigner-Ville distribution and the short-time Fourier transform, STFT, are respectively:

$$
W_x(t,\omega)=\int x(t+\tau/2)x^{*}(t-\tau/2)e^{-j\omega\tau}d\tau,\qquad
STFT_x(t,\omega)=\int x(\tau)w(t-\tau)e^{-j\omega\tau}d\tau
$$

其中 w 是分析窗口、τ 是時間延遲變數。WVD 對單成分訊號解析度完美，
但多成分時每對成分產生一個交叉項，位置在兩成分的時頻中點且振盪正負交替。

Here w is the analysis window and τ is the time-lag variable. The WVD has perfect resolution for a single-component signal, but with multiple components each pair of components produces a cross-term located at the time-frequency midpoint of the two components and oscillating between positive and negative values.

**BME 應用與具體數字**：癲癇 EEG 用 Morlet 小波 CWT 追蹤 3 Hz 棘慢波的起始時刻；
EMG 爆發 burst 持續 50–200 ms，用 32–64 ms 短窗口 STFT；心率變異 HRV 在平穩片段直接用傅里葉。
選工具前先問：臨床問題需要多精的時間定位？需要多精的頻率分辨？兩者乘積是否違反上式？

**BME application and specific numbers**: Epileptic EEG uses Morlet-wavelet CWT to track the onset time of 3 Hz spike-and-slow-wave activity; an EMG burst lasts 50–200 ms and uses a short 32–64 ms STFT window; heart-rate variability, HRV, in a stationary segment is analysed directly with the Fourier transform. Before choosing a tool, ask first: how precise must the time localisation be for the clinical question? How precise must the frequency resolution be? Does the product of the two violate the equation above?

```mermaid
mindmap
  root((進階生物訊號))
    小波分析
      CWT 時頻圖
      DWT 去噪壓縮
    ICA 分離
      眼動偽跡
      肌電偽跡
    自適應濾波
      LMS 穩健
      RLS 快速
    壓縮感知
      MRI 加速
      EEG 壓縮
    不確定性原理
      解析度預算
```

## 3 個根本分歧

### 分歧 1：DWT 對 CWT — 效率與可讀性誰優先？

**DWT 派最強論證**：離散小波變換 discrete wavelet transform 每層二抽取 downsampling，
Mallat 1989 的快速演算法複雜度 O(N)，且可完美重建 perfect reconstruction；
尺度固定為二進 dyadic（a=2^j）不是缺點而是規格，適合即時去噪、壓縮與特徵萃取，
植入式裝置的功耗預算根本容不下冗餘表示。

**The strongest DWT argument**: The discrete wavelet transform downsamples by two at each level, Mallat (1989)'s fast algorithm has O(N) complexity and allows perfect reconstruction; fixing the scales to dyadic values (a=2^j) is not a defect but a specification, suited to real-time denoising, compression, and feature extraction, and the power budget of an implantable device simply cannot accommodate a redundant representation.

**CWT 派最強論證**：連續小波變換不抽取、尺度與平移連續，時頻圖平滑可讀，
奇異點 singularity 的位置與強度可由係數隨尺度的衰減直接讀出；
探索性分析時，二進尺度太粗，會漏掉介於兩層之間的節律頻率（例如 11 Hz 的 μ 節律）。

**The strongest CWT argument**: The continuous wavelet transform does not downsample, its scale and translation are continuous, and its time-frequency plot is smooth and readable; the location and strength of a singularity can be read directly from how the coefficients decay with scale. In exploratory analysis, dyadic scales are too coarse and can miss rhythm frequencies lying between two levels (for example, the 11 Hz μ rhythm).

**意涵 implication**：這不是對錯之爭而是階段之分——先用 CWT 理解訊號特性與選參數，
再用 DWT（或平移不變的 SWT）部署。把探索工具直接上線會浪費算力，
把部署工具拿來探索則會看不見細節；考試與論文中必須說明選擇的理由而非只報名稱。

**Implication**: This is not a dispute about right and wrong but a division by stage—first use the CWT to understand the signal characteristics and choose parameters, then deploy with the DWT (or the shift-invariant SWT). Putting an exploratory tool directly into production wastes computation, while using a deployment tool for exploration makes details invisible; in examinations and papers, the reason for the choice must be explained rather than merely naming the method.

### 分歧 2：ICA 對 PCA — 方差大就等於重要嗎？

**PCA 派最強論證**：主成分分析 principal component analysis 找最大方差的正交方向，
有閉式解、結果唯一、穩定可重現，降維與壓縮效果可量化（保留方差百分比）；
ICA 則有排列/尺度不確定性、對初始值與成分數敏感、結果難以跨受試者對齊。

**The strongest PCA argument**: Principal component analysis finds orthogonal directions of maximum variance, has a closed-form solution, gives unique, stable, and reproducible results, and its dimensionality-reduction and compression effects can be quantified (as the percentage of variance retained); ICA, by contrast, has permutation and scale indeterminacy, is sensitive to initial values and the number of components, and its results are difficult to align across participants.

**ICA 派最強論證**：方差大不等於生理上獨立——眨眼偽跡方差最大卻不是腦訊號，
PCA 的正交約束更不符合真實源的混合方式（眼動與腦電地形圖並不正交）。
ICA 只要求統計獨立、不要求正交，才能真正分離物理上不同的源；
PCA 充其量是 ICA 前的白化 whitening 步驟。

**The strongest ICA argument**: Large variance does not mean physiologically independent—a blink artifact has the largest variance yet is not a brain signal, and PCA's orthogonality constraint does not match how real sources mix (the topomaps of eye movement and brain activity are not orthogonal). ICA requires only statistical independence, not orthogonality, so it can genuinely separate physically distinct sources; PCA is at most a whitening step before ICA.

**意涵 implication**：目標決定工具：壓縮與降維用 PCA，盲源分離與偽跡去除用 ICA。
更深一層，這場分歧提醒我們「數學上方便的約束（正交）」與「生理上真實的約束（獨立）」
經常不一致，研究設計時應優先尊重後者，再處理計算困難。

**Implication**: The goal determines the tool: use PCA for compression and dimensionality reduction, and ICA for blind source separation and artifact removal. At a deeper level, this dispute reminds us that mathematically convenient constraints (orthogonality) and physiologically real constraints (independence) often disagree; research design should respect the latter first and then deal with the computational difficulty.

### 分歧 3：LMS 對 RLS — 簡單穩健還是快速精確？

**LMS 派最強論證**：每步 O(M) 運算、無矩陣求逆、數值穩健、對噪聲不敏感，
在嵌入式與植入式裝置（如耳蝸植入、即時噪聲消除）上是唯一現實選擇；
步長 μ 一個參數即可調校，行為可預測，失效模式溫和。

**The strongest LMS argument**: Each step requires O(M) computation, involves no matrix inversion, is numerically robust and insensitive to noise, and is the only realistic choice on embedded and implantable devices (such as cochlear implants and real-time noise cancellation); the single step-size parameter μ can be tuned, its behaviour is predictable, and its failure modes are gentle.

**RLS 派最強論證**：RLS 約 M 步收斂，LMS 卻需 100–1000 倍濾波器長度的迭代，
在快速時變環境（胎兒心電、移動中的電極接觸）中 LMS 還沒收斂環境已改變；
遺忘因子 forgetting factor λ 還能精確控制記憶長度，追蹤能力本質上更強。

**The strongest RLS argument**: RLS converges in about M steps, whereas LMS needs iterations amounting to 100–1000 times the filter length; in a rapidly time-varying environment (fetal ECG, moving electrode contact), the environment has already changed before LMS converges. The forgetting factor λ can also precisely control the memory length, so its tracking ability is fundamentally stronger.

**意涵 implication**：選擇取決於環境變化速度與算力預算的比值，而非演算法本身的優劣。
實務上常見混合策略：LMS 初始化求穩、RLS 精修求快，或用正規化 LMS（NLMS）作折衷。
報告自適應濾波結果時必須同時給 μ（或 λ）、M 與收斂曲線，否則結果不可重現。

**Implication**: The choice depends on the ratio between the speed of environmental change and the computational budget, not on the intrinsic superiority of the algorithm. In practice, hybrid strategies are common: initialise with LMS for stability and refine with RLS for speed, or use normalised LMS (NLMS) as a compromise. When reporting adaptive-filtering results, μ (or λ), M, and the convergence curve must all be given, otherwise the results cannot be reproduced.

```mermaid
flowchart TD
    A[收到生理訊號] --> B{主要問題}
    B -->|時頻定位| C[CWT 或 STFT]
    B -->|偽跡混合| D[ICA 分離]
    B -->|噪聲時變| E[自適應濾波]
    B -->|採樣太貴| F[壓縮感知]
    C --> G[檢查不確定性預算]
    D --> G
    E --> G
    F --> G
    G --> H[臨床判讀]
```

## 10 個深度問題

1. 推導 Mallat 演算法：低通與高通濾波器如何把訊號分解為近似與細節係數？為何每層可二抽取而不遺失資訊？

   Derive the Mallat algorithm: how do the low-pass and high-pass filters decompose a signal into approximation and detail coefficients? Why can each level be downsampled by two without losing information?

2. 為何 ICA 要求源非高斯？若所有源皆為高斯，混合後會發生什麼事？用旋轉不變性證明。

   Why does ICA require non-Gaussian sources? If all sources are Gaussian, what happens after mixing? Prove it using rotational invariance.

3. 推導 LMS 穩定條件 0 < μ < 2/λmax，並量化收斂速度與穩態誤差之間的取捨。

   Derive the LMS stability condition 0 < μ < 2/λmax, and quantify the trade-off between convergence speed and steady-state error.

4. 128 通道 EEG 以 1000 Hz 記錄 10 分鐘，資料量多少？用壓縮感知壓縮 10 倍需要多少測量？

   A 128-channel EEG is recorded at 1000 Hz for 10 minutes: how much data is that? How many measurements are needed to compress it 10-fold with compressive sensing?

5. 比較 STFT 與 CWT 的時頻解析度：何時為 EEG 選前者、何時選後者？給出窗口/尺度數字。

   Compare the time-frequency resolution of the STFT and the CWT: when should the former be chosen for EEG and when the latter? Give window and scale numbers.

6. 什麼是匹配追蹤 matching pursuits？它與小波分解在字典、貪婪性與重建上有何不同？

   What is matching pursuits? How does it differ from wavelet decomposition in dictionary, greediness, and reconstruction?

7. Wigner-Ville 分佈的交叉項從何而來？為何出現在兩成分中點？如何抑制且代價是什麼？

   Where do the cross-terms of the Wigner-Ville distribution come from? Why do they appear at the midpoint of two components? How can they be suppressed, and what is the cost?

8. 設計從母體腹部記錄提取胎兒 ECG 的自適應噪聲消除系統，指出至少三個實際挑戰與對策。

   Design an adaptive noise-cancellation system to extract fetal ECG from a maternal abdominal recording, identifying at least three practical challenges and countermeasures.

9. 什麼是限制等距性 RIP？為何它保證 ℓ1 重建成功？舉一個滿足 RIP 的矩陣例子並說明理由。

   What is the restricted isometry property, RIP? Why does it guarantee successful ℓ1 reconstruction? Give an example of a matrix satisfying RIP and explain why.

10. 設計去除 60 Hz 工頻干擾的自適應陷波器，並與固定 FIR 陷波器在頻率漂移與訊號失真上比較。

   Design an adaptive notch filter to remove 60 Hz power-line interference, and compare it with a fixed FIR notch filter in terms of frequency drift and signal distortion.

## Deep Dive 1 小波分解與 Mallat 快速演算法

小波分解的引擎是雙通道濾波器組 two-channel filter bank：低通 h 取平均趨勢、
高通 g 取差異細節，兩者互為正交鏡像 quadrature mirror。Mallat 1989 證明，
只要 h、g 滿足完美重建條件，每層輸出可二抽取而資訊不遺失，
總係數數仍為 N，因此 DWT 是可逆的正交變換而非有損壓縮。

The engine of wavelet decomposition is the two-channel filter bank: the low-pass filter h captures the average trend and the high-pass filter g captures the difference details, and the two are quadrature mirrors of each other. Mallat (1989) proved that as long as h and g satisfy the perfect-reconstruction conditions, the output at each level can be downsampled by two without losing information and the total number of coefficients remains N, so the DWT is an invertible orthogonal transform rather than lossy compression.

$$
c_{j+1}[k]=\sum_n h[n-2k]\,c_j[n],\qquad d_{j+1}[k]=\sum_n g[n-2k]\,c_j[n]
$$

其中 c_j 是第 j 層近似係數、d_{j+1} 是細節係數、h 與 g 是低通與高通分解濾波器。
重建時上抽樣後用對應合成濾波器相加即可還原。數值例：N=1024 點訊號分解 4 層，
係數數依序為近似 64、細節 64/128/256/512，總和 64+64+128+256+512=1024，不多不少。
去噪時對細節係數做軟門檻 soft thresholding：門檻常取 σ√(2 log N)，
N=1024、噪聲 σ=5 μV 時門檻約 5×3.72=18.6 μV，小於此的係數多半是噪聲。

Here c_j is the approximation coefficient at level j, d_{j+1} is the detail coefficient, and h and g are the low-pass and high-pass decomposition filters. For reconstruction, upsample and add using the corresponding synthesis filters. Numerical example: a signal of N=1024 points decomposed over 4 levels has coefficient counts of 64 for the approximation and 64/128/256/512 for the details, totalling 64+64+128+256+512=1024, no more and no less. For denoising, soft thresholding is applied to the detail coefficients: the threshold is commonly taken as σ√(2 log N), so for N=1024 and noise σ=5 μV the threshold is about 5×3.72=18.6 μV, and coefficients smaller than this are mostly noise.

真實案例：癲癇偵測系統對 256 Hz EEG 做 db4 五層分解，
只保留 d3（16–32 Hz）與 d4（8–16 Hz）能量作特徵，分類器輸入由每秒 256 維降為 2 維，
且對基線漂移天然免疫——這正是消失矩與多尺度分解的實務價值。

Real case: an epilepsy-detection system performs a five-level db4 decomposition of 256 Hz EEG and retains only the energy in d3 (16–32 Hz) and d4 (8–16 Hz) as features, reducing the classifier input from 256 dimensions per second to 2 dimensions while being naturally immune to baseline wander—this is precisely the practical value of vanishing moments and multiscale decomposition.

```mermaid
graph LR
    S[原始訊號 N 點] --> L1[近似 c1]
    S --> H1[細節 d1]
    L1 --> L2[近似 c2]
    L1 --> H2[細節 d2]
    L2 --> L3[近似 c3]
    L2 --> H3[細節 d3]
    H1 --> T[門檻去噪]
    H2 --> T
    H3 --> T
    T --> R[重建乾淨訊號]
    L3 --> R
```

## Deep Dive 2 ICA 的可辨識性與 FastICA

ICA 能成立靠的是非高斯性。白化後問題化為尋找正交旋轉，
使各輸出方向的非高斯性最大。Hyvarinen 1999 的 FastICA 用負熵的穩健近似
（例如 G(u)=log cosh u）作對比函數 contrast function，以不動點迭代快速收斂，
避免了梯度法步長難調的問題。

ICA works because of non-Gaussianity. After whitening, the problem becomes finding an orthogonal rotation that maximises the non-Gaussianity in each output direction. Hyvarinen (1999)'s FastICA uses a robust approximation to negentropy (for example, G(u)=log cosh u) as the contrast function and converges rapidly by fixed-point iteration, avoiding the difficulty of tuning the step size in gradient methods.

$$
\mathbf{w}^{+}=E\{\mathbf{x}\,g(\mathbf{w}^{T}\mathbf{x})\}-E\{g'(\mathbf{w}^{T}\mathbf{x})\}\mathbf{w},
\qquad \mathbf{w}\leftarrow \mathbf{w}/\|\mathbf{w}\|
$$

其中 w 是單一成分的解混向量、g 是 G 的導數、E 是樣本平均。
數值直覺：眼動成分峰度 κ 可達 10 以上（強超高斯），腦電背景 κ 約 0–1，
對比函數對前者的梯度遠大於後者，迭代自然被吸向眼動方向。
Bell 1995 的 Infomax 則從資訊理論出發：最大化輸出熵等價於最小化成分間互資訊。

Here w is the unmixing vector for a single component, g is the derivative of G, and E is the sample average. Numerical intuition: the kurtosis κ of an eye-movement component can reach 10 or more (strongly super-Gaussian), while the brain-activity background has κ of about 0–1, so the gradient of the contrast function for the former is far larger than for the latter and the iteration is naturally drawn toward the eye-movement direction. Bell (1995)'s Infomax starts from information theory instead: maximising output entropy is equivalent to minimising the mutual information among components.

真實案例：睡眠 EEG 研究中，ICA 分離出眼動、肌電與心電三類偽跡成分後移除，
自動睡眠分期準確率由約 82% 提升至 88% 上下；但若成分數設得比真實源多，
單一腦源會被拆成兩個成分，誤刪其一反而扭曲訊號——成分數選擇本身就是研究決策。

Real case: in a sleep-EEG study, after ICA separated and removed three classes of artifact components—eye movement, muscle activity, and cardiac activity—the accuracy of automatic sleep staging rose from about 82% to around 88%; but if the number of components is set higher than the true number of sources, a single brain source is split into two components, and mistakenly deleting one of them instead distorts the signal—the choice of component number is itself a research decision.

```mermaid
sequenceDiagram
    participant S as 獨立源
    participant A as 混合矩陣
    participant X as 量測通道
    participant W as 解混矩陣
    participant Y as 估計成分
    S->>A: 腦電與眼動
    A->>X: 線性混合
    X->>W: 白化後輸入
    W->>Y: 最大化非高斯性
    Y->>Y: 判讀地形圖
    Y->>X: 移除偽跡後重建
```

## Deep Dive 3 LMS 與 RLS 的收斂分析

LMS 是隨機梯度下降 stochastic gradient descent：用瞬時誤差平方代替期望值，
每步沿梯度估計走 μ。權重誤差的每個特徵模態以 (1−μλ_i) 的因子衰減，
λ_i 是自相關矩陣 R 的特徵值；最慢模態由最小特徵值決定，
這解釋了輸入相關性強（特徵值分散 eigenvalue spread 大）時 LMS 收斂極慢。

LMS is stochastic gradient descent: it replaces the expected value with the instantaneous squared error and moves by μ along the gradient estimate at each step. Each eigenmode of the weight error decays by a factor of (1−μλ_i), where λ_i is an eigenvalue of the autocorrelation matrix R; the slowest mode is determined by the smallest eigenvalue, which explains why LMS converges extremely slowly when the input is strongly correlated (that is, when the eigenvalue spread is large).

$$
0<\mu<\frac{2}{\lambda_{\max}},\qquad
\text{MSE}_{\min}\approx\frac{\mu\,\sigma_x^2 M}{4}\ \text{（量級估計）}
$$

其中 σ_x² 是輸入功率、M 是濾波器長度。數值例：M=32、σ_x²=1、λmax=4，
則 μ 必須小於 0.5；取 μ=0.05，穩態超額誤差量級約 0.05×32/4=0.4（相對單位），
取 μ=0.005 則降為 0.04，但收斂時間約拉長 10 倍——這就是速度與精度的定量取捨。

Here σ_x² is the input power and M is the filter length. Numerical example: with M=32, σ_x²=1, and λmax=4, μ must be smaller than 0.5; taking μ=0.05 gives a steady-state excess error of order 0.05×32/4=0.4 (in relative units), while taking μ=0.005 reduces it to 0.04 but lengthens the convergence time roughly 10-fold—this is the quantitative trade-off between speed and precision.

RLS 則最小化指數加權的歷史誤差和，遺忘因子 λ（0.95–0.999）決定有效記憶長度約 1/(1−λ) 個樣本：
λ=0.99 時記憶約 100 樣本，適合追蹤秒級變化；λ 太小則估計噪聲大、易數值不穩。
真實案例：耳蝸植入的即時噪聲消除用 NLMS（正規化 LMS）而非 RLS，
因為每樣本只有微秒級運算預算，O(M²) 不可接受；胎兒心電離線分析則可用 RLS 換取快速收斂。

RLS instead minimises an exponentially weighted sum of historical errors, and the forgetting factor λ (0.95–0.999) determines an effective memory length of about 1/(1−λ) samples: with λ=0.99 the memory is about 100 samples, suitable for tracking changes on a scale of seconds; if λ is too small, the estimate is noisy and prone to numerical instability. Real case: real-time noise cancellation in a cochlear implant uses NLMS (normalised LMS) rather than RLS, because each sample has only a microsecond-scale computation budget and O(M²) is unacceptable; offline fetal-ECG analysis, by contrast, can use RLS in exchange for fast convergence.

```mermaid
stateDiagram-v2
    [*] --> 初始化權重
    初始化權重 --> 計算誤差
    計算誤差 --> 更新權重
    更新權重 --> 計算誤差
    計算誤差 --> 收斂追蹤
    收斂追蹤 --> 計算誤差
    收斂追蹤 --> [*]
```

## Deep Dive 4 壓縮感知的 RIP 與重建保證

RIP 的直覺是：測量矩陣 Φ 對所有 K-稀疏向量近似保距，
即稀疏訊號之間的距離在壓縮後幾乎不變，因此不同稀疏訊號不會被壓成同一個 y，
重建在資訊上才有可能。Candes 2006 證明 RIP 同時保證 ℓ1 最小化能找回最稀疏解，
把組合爆炸的 ℓ0 問題換成凸最佳化 convex optimization。

The intuition behind RIP is that the measurement matrix Φ approximately preserves distances for all K-sparse vectors, so distances between sparse signals remain almost unchanged after compression and different sparse signals are therefore not compressed into the same y, making reconstruction information-theoretically possible. Candes (2006) proved that RIP also guarantees that ℓ1 minimisation recovers the sparsest solution, replacing the combinatorially explosive ℓ0 problem with convex optimisation.

$$
(1-\delta_K)\|\boldsymbol{\alpha}\|_2^2\le\|\Phi\Psi\boldsymbol{\alpha}\|_2^2
\le(1+\delta_K)\|\boldsymbol{\alpha}\|_2^2
$$

其中 δ_K 是 K 階等距常數 isometry constant，越小越接近保距；
經驗上 δ_{2K} < √2−1 ≈ 0.414 是 ℓ1 精確重建的充分條件之一。
隨機高斯矩陣、隨機伯努利矩陣與部分傅里葉矩陣在 m ≥ cK log(N/K) 時以高機率滿足 RIP，
這是隨機化採樣（如 MRI 的隨機 k-space 軌跡）背後的理論依據。

Here δ_K is the isometry constant of order K; the smaller it is, the closer the mapping is to distance-preserving. Empirically, δ_{2K} < √2−1 ≈ 0.414 is one sufficient condition for exact ℓ1 reconstruction. Random Gaussian matrices, random Bernoulli matrices, and partial Fourier matrices satisfy RIP with high probability when m ≥ cK log(N/K), which is the theoretical basis for randomised sampling (such as random k-space trajectories in MRI).

數值例：256×256 MRI 影像 N=65536，在小波域約 K=5000 個大係數，
m ≥ 2×5000×log(13.1) ≈ 25700，約 2.6 倍加速的理論下限；
實務配合全變分 total variation 正則化可達 5–10 倍。
真實案例：兒童 MRI 用壓縮感知縮短掃描時間，減少鎮靜需求，
但重建的「卡通化」紋理可能掩蓋細微病灶，放射科醫師對加速倍數的接受度仍是臨床分歧。

Numerical example: a 256×256 MRI image has N=65536 and about K=5000 large coefficients in the wavelet domain, so m ≥ 2×5000×log(13.1) ≈ 25700, a theoretical lower bound of about 2.6-fold acceleration; in practice, combined with total variation regularisation, 5–10-fold acceleration can be achieved. Real case: paediatric MRI uses compressive sensing to shorten scan time and reduce the need for sedation, but the cartoon-like texture of the reconstruction may mask subtle lesions, and radiologists' acceptance of the acceleration factor remains a clinical disagreement.

## Deep Dive 5 時頻工具的選擇與交叉項抑制

STFT、CWT、WVD 的差異本質是解析度預算的分配方式。Gabor 1946 的原子達到不確定性下界，
Morlet 小波即高斯包絡調變的複指數，接近此最優。WVD 對線性調頻 chirp 訊號能量完全集中在瞬時頻率曲線上，
解析度無可比擬；但兩個成分 x1、x2 的 WVD 含有自項 W11、W22 與交叉項 2Re{W12}，
交叉項位於時頻中點、振盪且可為負，判讀時極易誤認為真實成分。

The difference among STFT, CWT, and WVD is essentially how they allocate the resolution budget. Gabor (1946)'s atom attains the uncertainty lower bound, and the Morlet wavelet—a complex exponential modulated by a Gaussian envelope—comes close to this optimum. For a linear chirp signal, WVD energy is concentrated entirely on the instantaneous-frequency curve and its resolution is unmatched; but the WVD of two components x1 and x2 contains the auto-terms W11 and W22 as well as the cross-term 2Re{W12}, and the cross-term lies at the time-frequency midpoint, oscillates, and can be negative, so it is easily mistaken for a real component during interpretation.

抑制交叉項的方法是在模糊域 ambiguity domain 低通濾波，即平滑偽 WVD smoothed pseudo-WVD，
代價是解析度下降、回到不確定性預算之內——天下沒有免費的解析度。
數值例：EEG 中 10 Hz α 節律與 20 Hz β 節律共存，WVD 交叉項出現在 15 Hz 並以 10 Hz 振盪，
若不抑制，可能誤報「15 Hz 紡錘波」；改用 Morlet CWT 則兩成分乾淨分開，只是頻率峰較寬。

The way to suppress cross-terms is low-pass filtering in the ambiguity domain, namely the smoothed pseudo-WVD, at the cost of reduced resolution and a return to within the uncertainty budget—there is no such thing as free resolution. Numerical example: when a 10 Hz α rhythm and a 20 Hz β rhythm coexist in EEG, the WVD cross-term appears at 15 Hz and oscillates at 10 Hz; without suppression, a 15 Hz spindle could be falsely reported, whereas switching to Morlet CWT separates the two components cleanly, albeit with broader frequency peaks.

真實案例：心音 phonocardiogram 的雜音分析中，收縮期雜音是寬頻短暫事件，
CWT 時頻圖能同時定位其起始時刻與頻帶，協助區分主動脈瓣狹窄與二尖瓣逆流；
固定窗口 STFT 則在短雜音與低頻心音之間顧此失彼。

Real case: in the analysis of murmurs in a phonocardiogram, a systolic murmur is a broadband transient event, and a CWT time-frequency plot can localise both its onset time and its frequency band, helping to distinguish aortic stenosis from mitral regurgitation; a fixed-window STFT, by contrast, cannot attend to both the short murmur and the low-frequency heart sounds at once.

```mermaid
classDiagram
    class 時頻工具 {
        +時間解析度
        +頻率解析度
        +分析訊號
    }
    class STFT {
        +固定窗口
    }
    class CWT {
        +多尺度
    }
    class WVD {
        +交叉項
        +平滑抑制
    }
    時頻工具 <|-- STFT
    時頻工具 <|-- CWT
    時頻工具 <|-- WVD
```

## 實作示意 Python 概念片段

以下片段只示意參數與流程（不執行來源 repo 的任何程式），
重點是把本週公式對應到可檢查的程式結構：

The following snippet only illustrates the parameters and workflow (it does not execute any program from the source repository); the point is to map this week's formulae onto a checkable program structure:

```python
import numpy as np

def lms_anc(d, x, mu=0.01, M=32):
    # d 主輸入, x 參考噪聲, mu 步長, M 濾波器長度
    w = np.zeros(M)
    e = np.zeros_like(d)
    for n in range(M, len(d)):
        xvec = x[n-M:n][::-1]
        e[n] = d[n] - w @ xvec          # 誤差即乾淨訊號估計
        w = w + mu * e[n] * xvec        # LMS 更新
    return e, w

def cs_measurements_needed(N, K, c=2.0):
    # m >= c K log(N/K)
    return int(np.ceil(c * K * np.log(N / K)))

print(cs_measurements_needed(10000, 200))  # 約 1565
```

檢查要點：μ 必須滿足穩定條件；M 太小無法建模延遲、太大則穩態誤差與運算量上升；
壓縮感知公式給的是量級下限，實際 m 還要考慮噪聲與重建演算法。

Checkpoints: μ must satisfy the stability condition; if M is too small it cannot model the delay, and if it is too large the steady-state error and computational load rise; the compressive-sensing formula gives an order-of-magnitude lower bound, and the actual m must also account for noise and the reconstruction algorithm.

## 詳解 1 Mallat 演算法推導

多解析度分析把訊號空間寫成巢狀子空間 V_{j+1} ⊂ V_j，差集 W_{j+1} 承載細節。
投影到 V_{j+1} 等價於低通濾波 h 後二抽取，投影到 W_{j+1} 等價於高通濾波 g 後二抽取；
因為 h、g 構成正交鏡像濾波器組，兩子空間正交且直和為 V_j，
所以抽取丟棄的樣本可由另一通道補回，總係數數守恆、完美重建成立。
重建式為上抽樣後以合成濾波器相加：c_j = ↑2[h_rev * c_{j+1}] + ↑2[g_rev * d_{j+1}]。
數值驗證見 Deep Dive 1：1024 點四層分解係數總和恰為 1024。
理解判準：能解釋「二抽取為何不遺失資訊」靠的是兩通道互補，而非訊號本身冗餘。

Multiresolution analysis writes the signal space as nested subspaces V_{j+1} ⊂ V_j, with the difference set W_{j+1} carrying the details. Projection onto V_{j+1} is equivalent to low-pass filtering with h followed by downsampling by two, and projection onto W_{j+1} is equivalent to high-pass filtering with g followed by downsampling by two; because h and g form a quadrature-mirror filter bank, the two subspaces are orthogonal and their direct sum is V_j, so the samples discarded by downsampling can be recovered from the other channel, the total coefficient count is conserved, and perfect reconstruction holds. The reconstruction equation upsamples and then adds with the synthesis filters: c_j = ↑2[h_rev * c_{j+1}] + ↑2[g_rev * d_{j+1}]. Numerical verification is given in Deep Dive 1: the coefficients of a four-level decomposition of 1024 points sum to exactly 1024. Criterion for understanding: being able to explain that downsampling by two loses no information because the two channels complement each other, not because the signal itself is redundant.

## 詳解 2 ICA 為何需要非高斯源

設兩源皆為標準高斯且獨立，聯合分佈是圓對稱的二維高斯；
經任何正交混合 A 後分佈不變，量測 x 的分佈與源 s 完全相同，
因此無數組 A 都能解釋同一批數據，源方向不可辨識——這就是旋轉不變性。
只要源非高斯（例如峰度 κ=6 的超高斯眼動），聯合分佈在源軸方向有尖峰，
旋轉後尖峰方向改變，ICA 才能以最大化非高斯性鎖定正確旋轉。
推論：至多一個源可為高斯；若兩個以上高斯源，它們張成的子空間內方向永遠分不開。
實務上 EEG 背景近高斯、偽跡強非高斯，正是 ICA 在 EEG 特別成功的原因。

Suppose both sources are standard Gaussian and independent, so their joint distribution is a circularly symmetric two-dimensional Gaussian; after any orthogonal mixing A the distribution is unchanged, and the distribution of the measurement x is exactly the same as that of the sources s, so infinitely many matrices A can explain the same data and the source directions are unidentifiable—this is rotational invariance. As soon as a source is non-Gaussian (for example, super-Gaussian eye movement with kurtosis κ=6), the joint distribution has a peak along the source axis, the peak direction changes under rotation, and ICA can lock onto the correct rotation by maximising non-Gaussianity. Corollary: at most one source may be Gaussian; with two or more Gaussian sources, directions within the subspace they span can never be separated. In practice, the EEG background is nearly Gaussian while artifacts are strongly non-Gaussian, which is exactly why ICA is particularly successful for EEG.

## 詳解 3 LMS 穩定條件與取捨推導

權重誤差 v(n)=w(n)−w_opt 的期望演化為 E[v(n+1)]=(I−μR)E[v(n)]，
其中 R=E[xxᵀ]。在 R 的特徵基底下，第 i 個模態每步乘上 (1−μλ_i)；
收斂要求 |1−μλ_i|<1 對所有 i 成立，即 0<μ<2/λmax，此即穩定條件。
收斂時間常數約 τ_i ≈ 1/(μλ_i)：μ 加倍、收斂快一倍；
但穩態超額均方誤差約與 μ 成正比（Deep Dive 3 的量級式），
μ 加倍、穩態誤差也約加倍。數值例：λmax=4、λmin=0.04（特徵值分散 100），
取 μ=0.1 時快模態 τ≈2.5 步、慢模態 τ≈250 步，慢模態主導總收斂時間；
這解釋了為何輸入預白化 pre-whitening 能大幅加速 LMS。

The expected evolution of the weight error v(n)=w(n)−w_opt is E[v(n+1)]=(I−μR)E[v(n)], where R=E[xxᵀ]. In the eigenbasis of R, the i-th mode is multiplied by (1−μλ_i) at each step; convergence requires |1−μλ_i|<1 for all i, that is, 0<μ<2/λmax, which is the stability condition. The convergence time constant is approximately τ_i ≈ 1/(μλ_i): doubling μ makes convergence twice as fast, but the steady-state excess mean-square error is approximately proportional to μ (the order-of-magnitude expression in Deep Dive 3), so doubling μ also roughly doubles the steady-state error. Numerical example: with λmax=4 and λmin=0.04 (an eigenvalue spread of 100), taking μ=0.1 gives a fast-mode τ≈2.5 steps and a slow-mode τ≈250 steps, so the slow mode dominates the total convergence time; this explains why input pre-whitening can greatly accelerate LMS.

## 詳解 4 EEG 資料量與壓縮感知測量數

128 通道 × 1000 Hz × 600 s = 76,800,000 個樣本；
每樣本 16 位元（2 bytes）計，資料量 = 153.6 MB（約 146.5 MiB），
若 24 位元則為 230.4 MB。壓縮 10 倍後測量數約 7,680,000 個，
儲存約 15.36 MB。用稀疏公式檢查合理性：每通道每秒 N=1000，
若 K=50（5% 稀疏），m ≥ 2×50×log(20) ≈ 300，即每秒每通道約 300 個測量、
壓縮約 3.3 倍有理論保證；要達 10 倍需更強稀疏（K≈15）或接受有損重建。
結論：宣傳的壓縮倍數必須連同稀疏假設與重建誤差一起報告，單報倍數沒有意義。

128 channels × 1000 Hz × 600 s = 76,800,000 samples; at 16 bits (2 bytes) per sample, the data volume is 153.6 MB (about 146.5 MiB), or 230.4 MB at 24 bits. After 10-fold compression the number of measurements is about 7,680,000, requiring about 15.36 MB of storage. Check plausibility with the sparsity formula: for each channel and each second, N=1000, and if K=50 (5% sparsity), then m ≥ 2×50×log(20) ≈ 300, that is, about 300 measurements per second per channel, so roughly 3.3-fold compression has a theoretical guarantee; reaching 10-fold requires stronger sparsity (K≈15) or acceptance of lossy reconstruction. Conclusion: an advertised compression factor must be reported together with the sparsity assumption and the reconstruction error; reporting the factor alone is meaningless.

## 詳解 5 STFT 與 CWT 的解析度比較

STFT 窗口長度 T 決定時間解析度約 T、頻率解析度約 1/T，乘積固定；
例如 256 Hz EEG 用 128 點窗口（0.5 s），頻率解析度約 2 Hz，
足以分辨 10 Hz α 與 12 Hz 紡錘波，但 50 ms 棘波被抹在 0.5 s 內。
CWT 在高頻用短小波、低頻用長小波：Morlet 小波在 30 Hz 時時間寬度約 30 ms、
在 3 Hz 時約 300 ms，頻率相對解析度 Δf/f 近似常數（等 Q 特性）。
選擇判準：問題問「節律頻率多少」用長窗口 STFT 或傅里葉；
問「事件何時發生、頻帶多寬」用 CWT。癲癇起始定位屬後者，睡眠分期的頻帶功率屬前者。

The STFT window length T determines a time resolution of about T and a frequency resolution of about 1/T, with a fixed product; for example, 256 Hz EEG with a 128-point window (0.5 s) has a frequency resolution of about 2 Hz, enough to distinguish 10 Hz α from a 12 Hz spindle, but a 50 ms spike is smeared within the 0.5 s window. The CWT uses short wavelets at high frequencies and long wavelets at low frequencies: a Morlet wavelet has a time width of about 30 ms at 30 Hz and about 300 ms at 3 Hz, with an approximately constant relative frequency resolution Δf/f (the constant-Q property). Selection criterion: if the question asks what the rhythm frequency is, use a long-window STFT or the Fourier transform; if it asks when an event occurs and how wide its frequency band is, use the CWT. Localising seizure onset belongs to the latter, while band power for sleep staging belongs to the former.

## 詳解 6 匹配追蹤與小波分解的差異

匹配追蹤 matching pursuits（Mallat 1993 與 Zhang 提出）使用過完備字典 overcomplete dictionary：
每步在字典中貪婪選與殘差最相關的原子、減去其投影、重複至殘差夠小。
與小波分解的差異有三：其一，字典可任意設計（Gabor 原子、小波包、學習字典），
不要求正交基；其二，貪婪選擇使表示通常更稀疏，但無完美重建的快速演算法保證、
計算量大；其三，原子可自適應訊號（如選最匹配棘波形狀的原子）。
代價是每步搜尋整個字典，N=1024、字典 10000 個原子、選 50 個原子約需 5 億次內積量級，
實務需快速演算法或限制字典。適用場景：EMG 運動單位動作電位 MUAP 的分解，
波形形狀已知但出現時刻未知，匹配追蹤天然適合。

Matching pursuits (proposed by Mallat (1993) and Zhang) uses an overcomplete dictionary: at each step it greedily selects the atom in the dictionary most correlated with the residual, subtracts its projection, and repeats until the residual is small enough. It differs from wavelet decomposition in three ways: first, the dictionary can be designed arbitrarily (Gabor atoms, wavelet packets, learned dictionaries) and need not be an orthogonal basis; second, greedy selection usually makes the representation sparser, but there is no fast-algorithm guarantee of perfect reconstruction and the computational cost is large; third, atoms can adapt to the signal (for example, choosing the atom that best matches a spike shape). The cost is searching the entire dictionary at each step: for N=1024, a dictionary of 10000 atoms, and 50 atoms selected, on the order of 500 million inner products are required, so in practice fast algorithms or a restricted dictionary are needed. A suitable application is decomposing EMG motor-unit action potentials, MUAPs, whose waveform shape is known but whose occurrence times are unknown, for which matching pursuits is naturally suited.

## 詳解 7 WVD 交叉項的來源與抑制

WVD 是二次型分佈：對 x=x1+x2 展開，交叉項 2Re{W_{x1,x2}} 必然出現，
其時頻位置在兩成分的幾何中點，振幅可達自項的兩倍且正負振盪、積分為零。
例：10 Hz 與 20 Hz 兩純音，交叉項在 15 Hz 以 10 Hz 振盪（Deep Dive 5）。
抑制方法：在模糊域乘上低通核（Choi-Williams 分佈、平滑偽 WVD），
因為自項集中在模糊域原點附近、交叉項遠離原點，低通可濾掉大部分交叉項；
代價是時頻解析度下降。判讀原則：WVD 圖上負值區域與快速振盪的「成分」幾乎必是交叉項，
不可當作生理節律報告。

The WVD is a quadratic distribution: expanding it for x=x1+x2 inevitably produces the cross-term 2Re{W_{x1,x2}}, whose time-frequency location is at the geometric midpoint of the two components, whose amplitude can reach twice that of the auto-terms, and which oscillates between positive and negative values with zero integral. Example: for pure tones at 10 Hz and 20 Hz, the cross-term oscillates at 10 Hz around 15 Hz (Deep Dive 5). Suppression method: multiply by a low-pass kernel in the ambiguity domain (the Choi-Williams distribution, the smoothed pseudo-WVD), because the auto-terms are concentrated near the origin of the ambiguity domain while the cross-terms lie far from the origin, so low-pass filtering removes most of the cross-terms; the cost is reduced time-frequency resolution. Interpretation principle: negative regions and rapidly oscillating components in a WVD plot are almost certainly cross-terms and must not be reported as physiological rhythms.

## 詳解 8 胎兒 ECG 自適應提取設計

系統設計：主輸入為腹部電極（母體 ECG 約 1 mV + 胎兒 ECG 10–50 μV + 肌電與運動偽跡），
參考輸入為母體胸部電極（幾乎純母體 ECG）；自適應濾波器 M=32–64、取樣 500–1000 Hz，
以 LMS（μ≈0.005–0.02）或 RLS（λ≈0.995）估計母體成分傳遞到腹部的波形並相減，
誤差 e(n) 即胎兒 ECG 估計。挑戰一：母體與胎兒心率偶爾接近甚至重疊，
此時自適應消除可能誤傷胎兒 QRS，需以心率追蹤邏輯保護。
挑戰二：母體 ECG 傳到腹部的路徑隨呼吸與姿勢改變，濾波器必須持續追蹤，μ 不能太小。
挑戰三：胎兒位置改變使胎兒訊號振幅與極性漂移，且子宮收縮帶來大振幅低頻干擾，
需前置高通與多腹部通道選擇。驗證標準：與頭皮電極（分娩時）或超音波心率對照，
報告胎兒 QRS 偵測靈敏度與陽性預測值，而非只展示一張漂亮波形。

System design: the primary input is an abdominal electrode (maternal ECG of about 1 mV + fetal ECG of 10–50 μV + muscle and motion artifacts), and the reference input is a maternal chest electrode (almost pure maternal ECG); the adaptive filter has M=32–64 and a sampling rate of 500–1000 Hz, and uses LMS (μ≈0.005–0.02) or RLS (λ≈0.995) to estimate the waveform by which the maternal component is transmitted to the abdomen and subtract it, so the error e(n) is the fetal-ECG estimate. Challenge one: the maternal and fetal heart rates occasionally approach or even overlap each other, in which case adaptive cancellation may harm the fetal QRS and heart-rate tracking logic is needed for protection. Challenge two: the path by which maternal ECG reaches the abdomen changes with breathing and posture, so the filter must track continuously and μ cannot be too small. Challenge three: changes in fetal position make the fetal signal amplitude and polarity drift, and uterine contractions introduce large-amplitude low-frequency interference, requiring front-end high-pass filtering and selection among multiple abdominal channels. Validation standard: compare against a scalp electrode (during delivery) or ultrasound heart rate, and report the sensitivity and positive predictive value of fetal QRS detection rather than merely displaying one attractive waveform.

## 詳解 9 RIP 的意義與滿足的矩陣

RIP 要求 Φ 對所有 K-稀疏向量近似保距（公式見 Deep Dive 4），
等價於 Φ 的任意 2K 列近似正交，因此兩個不同 K-稀疏訊號的差（2K-稀疏）
不會被 Φ 映射到零，測量 y 唯一決定稀疏解；Candes 2006 進一步證明
δ_{2K} 夠小時 ℓ1 最小化的解就是最稀疏解，把不可解的 ℓ0 換成凸問題。
滿足 RIP 的例子：元素為 ±1/√m 的隨機伯努利矩陣、標準高斯隨機矩陣、
以及隨機抽取傅里葉列的部分傅里葉矩陣（如 MRI 隨機 k-space 採樣），
條件都是 m ≥ cK log(N/K)。反例：只取前 m 個座標的截斷矩陣不滿足 RIP，
因為稀疏訊號若支撐在後段座標，測量全為零——隨機化正是為了避免這種對齊。

RIP requires Φ to approximately preserve distances for all K-sparse vectors (see the formula in Deep Dive 4), which is equivalent to any 2K columns of Φ being approximately orthogonal, so the difference between two different K-sparse signals (which is 2K-sparse) is not mapped to zero by Φ and the measurement y uniquely determines the sparse solution; Candes (2006) further proved that when δ_{2K} is small enough, the solution of ℓ1 minimisation is the sparsest solution, turning the intractable ℓ0 problem into a convex one. Examples satisfying RIP include random Bernoulli matrices with entries ±1/√m, standard Gaussian random matrices, and partial Fourier matrices formed by randomly selecting Fourier columns (such as random k-space sampling in MRI), all under the condition m ≥ cK log(N/K). Counterexample: a truncation matrix that keeps only the first m coordinates does not satisfy RIP, because if a sparse signal is supported on the later coordinates, all its measurements are zero—randomisation exists precisely to avoid such alignment.

## 詳解 10 自適應陷波器對固定 FIR 陷波器

自適應陷波 adaptive notch：以 60 Hz 正弦/餘弦參考（或鎖相迴路追蹤實際工頻）
為 x(n)，LMS 估計工頻的振幅與相位並相減；工頻在電網上實際漂移約 59.9–60.1 Hz，
自適應版本能追蹤，陷波寬度可窄至約 1 Hz，對 55–65 Hz 附近的肌電與 EEG γ 頻帶傷害小。
固定 FIR 陷波器設計簡單、相位可線性、行為可預測，
但陷波中心固定且為保證衰減常需較寬頻帶（Q 低）或長濾波器（延遲大），
工頻漂移時衰減迅速惡化。數值比較：取樣 1000 Hz、M=2 的自適應陷波每步僅數次乘法；
同等衰減 40 dB、寬度 2 Hz 的 FIR 約需數百階、延遲約 100 ms 以上。
選擇：即時監測且工頻漂移明顯時用自適應；離線分析且需嚴格線性相位時用零相位 FIR。
兩者都要注意：陷波會移除真實訊號在 60 Hz 的成分，報告頻譜時須註明。

Adaptive notch filtering uses a 60 Hz sine/cosine reference (or a phase-locked loop tracking the actual power-line frequency) as x(n), and LMS estimates the amplitude and phase of the power-line interference and subtracts it; the power-line frequency on the grid actually drifts over about 59.9–60.1 Hz, the adaptive version can track it, and the notch width can be as narrow as about 1 Hz, causing little harm to muscle activity and the EEG γ band near 55–65 Hz. A fixed FIR notch filter is simple to design, can have linear phase, and behaves predictably, but its notch centre is fixed and guaranteeing attenuation often requires a wider band (low Q) or a long filter (large delay), and its attenuation deteriorates rapidly when the power-line frequency drifts. Numerical comparison: at a sampling rate of 1000 Hz, an adaptive notch with M=2 needs only a few multiplications per step; an FIR filter with equivalent 40 dB attenuation and 2 Hz width needs several hundred taps and a delay of about 100 ms or more. Selection: use the adaptive version for real-time monitoring with noticeable power-line drift, and zero-phase FIR for offline analysis requiring strict linear phase. In both cases, note that notching removes genuine signal components at 60 Hz, which must be stated when reporting spectra.

## 總結 Summary

| 主題 Topic | 關鍵方程式 Key equation | 一句話判準 |
|------------|--------------------------|------------|
| CWT | W_f(a,b)=∫f(t)ψ*((t−b)/a)/√a dt | 尺度即頻率倒數 |
| ICA | x=As，y=Wx，W≈A⁻¹ | 非高斯才可分 |
| LMS | w(n+1)=w(n)+μe(n)x(n) | μ 定速度與精度 |
| 壓縮感知 | m ≥ cK log(N/K) | 稀疏換採樣 |
| 不確定性 | σ_t σ_ω ≥ 1/2 | 解析度守恆 |

Week 21 核心 takeaways：

Week 21 core takeaways:

1. 小波提供多尺度時頻分析——CWT 用於探索與判讀，DWT 用於計算與部署（Mallat 1989；Daubechies 1992）。

   Wavelets provide multiscale time-frequency analysis—the CWT for exploration and interpretation, the DWT for computation and deployment — Mallat (1989); Daubechies (1992).

2. ICA 以統計獨立與非高斯性解決盲源分離，是 EEG 偽跡去除的主力（Bell 1995；Hyvarinen 1999）。

   ICA solves blind source separation through statistical independence and non-Gaussianity and is the mainstay of EEG artifact removal — Bell (1995); Hyvarinen (1999).

3. LMS 簡單穩健、RLS 快速精確，選擇取決於環境變化速度與算力（Widrow 1960）。

   LMS is simple and robust while RLS is fast and precise, and the choice depends on the speed of environmental change and the computational budget — Widrow (1960).

4. 壓縮感知以稀疏性突破奈奎斯特採樣，RIP 是重建保證的理論核心（Candes 2006；Donoho 2006）。

   Compressive sensing uses sparsity to break through Nyquist sampling, and RIP is the theoretical core of the reconstruction guarantee — Candes (2006); Donoho (2006).

5. 時頻不確定性原理劃定所有工具的邊界，任何「超解析度」都付出交叉項或先驗假設的代價（Gabor 1946）。

   The time-frequency uncertainty principle defines the boundary for every tool, and any super-resolution is paid for with cross-terms or prior assumptions — Gabor (1946).

複習建議：先用詳解 2 與詳解 3 的推導檢查自己是否真懂「為何」，
再用詳解 4 的數字估算訓練量級感；能獨立完成這三題，才算掌握本週而非背誦名詞。

Revision advice: first use the derivations in Detailed Solutions 2 and 3 to check whether you truly understand why, then use the numerical estimates in Detailed Solution 4 to train your sense of orders of magnitude; only when you can complete these three problems independently have you mastered this week rather than merely memorising terminology.
