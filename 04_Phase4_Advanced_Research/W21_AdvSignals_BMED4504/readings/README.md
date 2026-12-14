# Week 21 Readings — Advanced Biomedical Signals (BMED4504)

## 本週定位 Week Overview

BMED4504 Advanced Biomedical Signal Processing 第 21 週處理一個共同問題：
生理訊號幾乎都不是平穩的（non-stationary），而且量到的永遠是多個來源的混合，
再加上感測器、肌肉、電源與運動造成的雜訊。心電圖 ECG 的 QRS 波群只持續約
80–120 ms，腦電圖 EEG 的癲癇棘波（spike）約 20–70 ms，肌電圖 EMG 的爆發
（burst）可在 50 ms 內出現又消失；如果只用傅立葉變換 Fourier transform
看整段訊號的平均頻譜，這些短暫事件會被稀釋到看不見。本週四條主線——
小波變換 wavelet transform、獨立成分分析 independent component analysis
（ICA）、自適應濾波 adaptive filtering、壓縮感知 compressive sensing——
其實是同一個思想的四種版本：先選一組合適的基底或模型，把訊號表示成少數
有意義的成分，再在那個表示裡做分離、去噪或重建。

Week 21 of BMED4504 Advanced Biomedical Signal Processing addresses a common problem: physiological signals are almost never stationary (non-stationary), what is measured is always a mixture of multiple sources, and on top of that there is noise caused by sensors, muscles, mains power and movement. The QRS complex of the electrocardiogram ECG lasts only about 80–120 ms, an epileptic spike in the electroencephalogram EEG lasts about 20–70 ms, and a burst in the electromyogram EMG can appear and disappear within 50 ms; if one uses only the Fourier transform to look at the average spectrum of the whole signal, these brief events are diluted until they become invisible. This week's four main threads — the wavelet transform, independent component analysis (ICA), adaptive filtering, and compressive sensing — are in fact four versions of the same idea: first choose a suitable basis or model, represent the signal as a small number of meaningful components, and then carry out separation, denoising or reconstruction within that representation.

This annotated reading guide keeps the original required readings and key
papers, but tells you what to extract from each, in what order, and how each
one maps onto a concrete biomedical task: EEG artifact removal, ECG noise
cancellation, and accelerated MRI. 讀完本週，你應該能判斷一個新問題該用哪種
表示法，而不是只會背演算法名稱。

After reading this week, you should be able to judge which representation a new problem calls for, rather than merely being able to recite the names of algorithms.

### 學習目標 Learning Objectives (BMED4504)

1. Apply wavelet transforms (CWT and DWT) for time-frequency analysis of
   biomedical signals，能解釋尺度 scale 與頻率的倒數關係。

   Apply wavelet transforms (CWT and DWT) for time-frequency analysis of biomedical signals, and be able to explain the reciprocal relationship between scale and frequency.

2. Implement ICA for blind source separation (EEG artifact removal)，
   能說出可辨識性 identifiability 的條件。

   Implement ICA for blind source separation (EEG artifact removal), and be able to state the conditions for identifiability.

3. Design LMS and RLS adaptive filters for noise cancellation，
   能比較收斂速度與計算量。

   Design LMS and RLS adaptive filters for noise cancellation, and be able to compare convergence speed and computational cost.

4. Understand compressive sensing and its application to biomedical imaging，
   能用稀疏度 sparsity 估算所需量測數。

   Understand compressive sensing and its application to biomedical imaging, and be able to use sparsity to estimate the number of measurements required.

5. Compare time-frequency representations for non-stationary signals，
   能用不確定性原理 uncertainty principle 說明取捨。

   Compare time-frequency representations for non-stationary signals, and be able to use the uncertainty principle to explain the trade-offs.

### 中英對照術語表 Terminology

| English | 中文 | 一句話定義 |
|---|---|---|
| non-stationary signal | 非平穩訊號 | 統計性質隨時間改變的訊號 |
| time-frequency representation | 時頻表示 | 同時顯示事件發生時間與頻率 |
| continuous wavelet transform | 連續小波變換 | 用不同尺度的小波掃描訊號 |
| discrete wavelet transform | 離散小波變換 | 二進尺度與平移的多解析度分解 |
| mother wavelet | 母小波 | 被縮放和平移的原型函數 |
| scale | 尺度 | 小波寬度，與頻率成反比 |
| multiresolution analysis | 多解析度分析 | 把訊號拆成近似與細節子空間 |
| blind source separation | 盲源分離 | 只靠混合訊號還原未知來源 |
| independent component analysis | 獨立成分分析 | 找統計獨立的成分 |
| non-Gaussianity | 非高斯性 | 偏離常態分佈的程度，ICA 的線索 |
| adaptive filter | 自適應濾波器 | 係數隨誤差即時更新的濾波器 |
| least mean squares | 最小均方 | 沿瞬時梯度下降更新權重 |
| recursive least squares | 遞迴最小平方 | 用全部歷史資料的精確最小平方 |
| step size | 步長 | LMS 每次更新的幅度 |
| compressive sensing | 壓縮感知 | 由遠少於 Nyquist 的量測重建稀疏訊號 |
| sparsity | 稀疏性 | 在某基底下只有少數係數非零 |
| incoherence | 非相干性 | 量測基底與稀疏基底盡量不對齊 |
| restricted isometry property | 限制等距性質 | 量測矩陣近似保留稀疏向量長度 |
| artifact | 偽影 | 非生理來源的污染成分，如眼動 |
| dictionary | 字典 | 過完備的原子集合，如匹配追蹤所用 |

## 閱讀地圖 Reading Map

先讀 Daubechies 1990 第 1–4 章建立時頻直覺，再讀 Mallat 1993 理解字典
與貪婪分解；接著 Bell 1995 與 Hyvarinen 2000 處理盲源分離；Haykin 2001
第 4–6 章給自適應濾波的工程工具；最後 Donoho 2006 與 Candes 2008 把
稀疏性推到量測設計本身。這個順序的好處是每一步都重用上一步的概念：
小波給稀疏表示，ICA 找獨立表示，自適應濾波即時追蹤表示，
壓縮感知則問「如果表示夠稀疏，量測能不能更少」。

First read Chapters 1–4 of Daubechies 1990 to build time-frequency intuition, then read Mallat 1993 to understand dictionaries and greedy decomposition; next, Bell 1995 and Hyvarinen 2000 deal with blind source separation; Chapters 4–6 of Haykin 2001 provide the engineering tools for adaptive filtering; finally, Donoho 2006 and Candes 2008 push sparsity into the design of measurement itself. The advantage of this order is that each step reuses the concepts of the previous one: wavelets give a sparse representation, ICA finds an independent representation, adaptive filtering tracks a representation in real time, and compressive sensing then asks, "if the representation is sparse enough, can the measurements be fewer?"

```mermaid
flowchart TD
    A[Non-stationary biosignals] --> B[Wavelet time-frequency]
    B --> C[Sparse representation]
    C --> D[ICA source separation]
    C --> E[Adaptive filtering]
    C --> F[Compressive sensing]
    D --> G[Clean EEG]
    E --> H[Clean ECG]
    F --> I[Fast MRI]
```

```mermaid
mindmap
  root((Week 21))
    Wavelets
      CWT
      DWT
      Denoising
    ICA
      FastICA
      Infomax
      EEG artifacts
    Adaptive
      LMS
      RLS
      Noise cancelling
    Sensing
      Sparsity
      RIP
      MRI
```

## 指定閱讀 Annotated Required Readings

### 1. Daubechies 1990 — Ten Lectures on Wavelets

Ingrid Daubechies 的 *Ten Lectures on Wavelets*（SIAM, 1990）是本週地基。
只精讀第 1–4 章：傅立葉的限制、連續小波變換、離散化與框架 frame。
讀的時候抓住三件事：第一，小波必須零均值且能量有限，否則不能定位；
第二，尺度放大一倍，中心頻率減半，時間寬度加倍；第三，正交小波讓
分解不重複計數能量，適合壓縮與去噪。跳過框架界的嚴格證明，
但要能自己算：取樣率 256 Hz 的 EEG，DWT 第 5 層細節大約對應
4–8 Hz 的 theta 頻段（256/2^6=4 到 256/2^5=8），這正是睡眠分期
常用的量級。Daubechies 1990 的緊支撐正交小波（db4、db8）在 ECG
去噪文獻裡反覆出現，因為 QRS 的形狀與 db4 的波形相近。

Ingrid Daubechies's *Ten Lectures on Wavelets* (SIAM, 1990) is the foundation of this week. Read only Chapters 1–4 closely: the limitations of Fourier analysis, the continuous wavelet transform, discretization, and frames. While reading, hold on to three things: first, a wavelet must have zero mean and finite energy, otherwise it cannot localize; second, when the scale doubles, the centre frequency halves and the time width doubles; third, orthogonal wavelets ensure that the decomposition does not count energy twice, which suits compression and denoising. Skip the rigorous proofs of the frame bounds, but be able to calculate for yourself: for EEG sampled at 256 Hz, the level-5 detail of the DWT corresponds roughly to the 4–8 Hz theta band (256/2^6=4 to 256/2^5=8), which is exactly the order of magnitude commonly used in sleep staging. The compactly supported orthogonal wavelets of Daubechies 1990 (db4, db8) appear repeatedly in the ECG denoising literature because the shape of the QRS resembles the waveform of db4.

### 2. Hyvarinen 2000 — Independent Component Analysis

Hyvarinen 2000 與 Oja 的綜述 "Independent Component Analysis:
Algorithms and Applications"（*Neural Networks* 13, 411–430）是 ICA 的
操作手冊。精讀 FastICA 的定點迭代與負熵 negentropy 近似，
以及前處理 whitening 為何必要：白化先把混合變成正交旋轉，
搜尋空間由一般矩陣縮小到正交矩陣，參數由 n 平方降到 n(n-1)/2。
對 32 通道 EEG，這是 1024 個參數降到 496 個。注意論文的假設清單：
來源互相獨立、至多一個高斯來源、混合為瞬時線性。EEG 的容積傳導
volume conduction 近似瞬時，所以假設合理；但 EMG 與 EEG 頻段重疊
且來源數遠多於電極數時，模型只是近似，這點在分歧一會再談。

The review by Hyvarinen 2000 and Oja, "Independent Component Analysis: Algorithms and Applications" (*Neural Networks* 13, 411–430), is the operating manual for ICA. Read closely the fixed-point iteration of FastICA and the negentropy approximation, and why the preprocessing step of whitening is necessary: whitening first turns the mixture into an orthogonal rotation, so the search space shrinks from general matrices to orthogonal matrices, and the number of parameters falls from n squared to n(n-1)/2. For 32-channel EEG, this is a reduction from 1024 parameters to 496. Note the paper's list of assumptions: the sources are mutually independent, at most one source is Gaussian, and the mixing is instantaneous and linear. Volume conduction in EEG is approximately instantaneous, so the assumptions are reasonable; but when EMG and EEG overlap in frequency band and the number of sources far exceeds the number of electrodes, the model is only an approximation, a point that will be discussed again in Disagreement 1.

### 3. Haykin 2001 — Adaptive Filter Theory

Haykin 2001 *Adaptive Filter Theory* 第 4 版第 4–6 章講 LMS、RLS 與
頻域自適應濾波。精讀 LMS 的梯度推導與步長穩定界、RLS 的遺忘因子
forgetting factor 與矩陣求逆引理。工程上要記住量級：32 抽頭 LMS
每樣本約 64 次乘加，256 Hz 取樣下每秒不到 2 萬次運算，任何微控制器
都跑得動；RLS 每樣本 O(N^2)=1024 次乘加，仍便宜，但數值穩定性要小心。
Haykin 2001 的自適應雜訊消除器結構——主輸入含訊號加雜訊，參考輸入
只含相關雜訊——正是 ECG 消除 50 Hz 電源干擾與運動偽影的原型。

Chapters 4–6 of the 4th edition of Haykin 2001, *Adaptive Filter Theory*, cover LMS, RLS and frequency-domain adaptive filtering. Read closely the gradient derivation of LMS and the step-size stability bound, and the forgetting factor of RLS and the matrix inversion lemma. In engineering terms, remember the orders of magnitude: a 32-tap LMS needs about 64 multiply-adds per sample, which at a sampling rate of 256 Hz is fewer than 20,000 operations per second, something any microcontroller can run; RLS needs O(N^2)=1024 multiply-adds per sample, still cheap, but numerical stability requires care. The adaptive noise canceller structure of Haykin 2001 — the primary input contains signal plus noise, while the reference input contains only correlated noise — is exactly the prototype for removing 50 Hz mains interference and motion artifacts from the ECG.

### 4. Candes 2008 — An Introduction to Compressive Sampling

Candes 2008 與 Wakin 的 "An Introduction to Compressive Sampling"
（*IEEE Signal Processing Magazine* 25, 21–30）是全週最易讀的一篇，
建議通讀。它用稀疏性與非相干性兩個詞講完整個理論，並給出 MRI
加速的直覺：影像在小波或梯度域稀疏，k-space 隨機欠取樣產生的是
類雜訊偽影而非結構性混疊，重建時用 L1 最小化把偽影壓掉。
讀完要能估算：256x256 影像若有效稀疏度約 5%，即約 3300 個重要係數，
量測數取 4 倍稀疏度約 13000，遠少於 65536 個像素，加速約 5 倍，
這與臨床壓縮感知 MRI 報導的 2–4 倍加速同量級（實際受 SNR 限制）。

"An Introduction to Compressive Sampling" by Candes 2008 and Wakin (*IEEE Signal Processing Magazine* 25, 21–30) is the most readable paper of the whole week, and reading it in full is recommended. It explains the entire theory with the two words sparsity and incoherence, and gives the intuition for MRI acceleration: the image is sparse in the wavelet or gradient domain, random undersampling of k-space produces noise-like artifacts rather than structured aliasing, and L1 minimization during reconstruction suppresses those artifacts. After reading it, you should be able to estimate: if a 256x256 image has an effective sparsity of about 5%, that is about 3300 important coefficients, taking the number of measurements as 4 times the sparsity gives about 13000, far fewer than 65536 pixels, an acceleration of about 5 times, which is the same order of magnitude as the 2–4 times acceleration reported for clinical compressive sensing MRI (in practice limited by SNR).

## 關鍵論文 Key Papers

1. Mallat 1993 與 Zhang 的 "Matching pursuits with time-frequency
   dictionaries"（*IEEE Trans. Signal Processing* 41, 3397–3415）：
   貪婪地逐一挑與殘差最相關的原子。讀它理解過完備字典如何用
   很少原子表示瞬態事件，例如 10 個 Gabor 原子可抓住一段癲癇棘波串。

   Mallat 1993 and Zhang's "Matching pursuits with time-frequency dictionaries" (*IEEE Trans. Signal Processing* 41, 3397–3415): greedily pick, one by one, the atom most correlated with the residual. Read it to understand how an overcomplete dictionary can represent transient events with very few atoms; for example, 10 Gabor atoms can capture a train of epileptic spikes.

2. Bell 1995 與 Sejnowski 的資訊最大化 Infomax 論文
   （*Neural Computation* 7, 1129–1159）：ICA 的源頭之一，
   用輸出熵最大化等價於最小化互資訊。讀它理解 ICA 為何不是
   主成分分析 PCA 的變體——PCA 只去相關，ICA 還要獨立。

   The information-maximization Infomax paper by Bell 1995 and Sejnowski (*Neural Computation* 7, 1129–1159): one of the origins of ICA, using maximization of output entropy, which is equivalent to minimizing mutual information. Read it to understand why ICA is not a variant of principal component analysis PCA — PCA only decorrelates, whereas ICA additionally requires independence.

3. Donoho 2006 的 "Compressed sensing"（*IEEE Trans. Inform. Theory*
   52, 1289–1306）：理論奠基，給出量測數下界與 L1 重建的保證。
   精讀定理陳述與條件，證明細節可略讀。

   Donoho 2006's "Compressed sensing" (*IEEE Trans. Inform. Theory* 52, 1289–1306): the theoretical foundation, giving a lower bound on the number of measurements and guarantees for L1 reconstruction. Read the theorem statements and conditions closely; the details of the proofs can be skimmed.

```mermaid
sequenceDiagram
    participant S as Signal
    participant W as Wavelet
    participant I as ICA
    participant A as Adaptive
    participant R as Report
    S->>W: decompose scales
    W->>I: remove artifacts
    I->>A: cancel residual noise
    A->>R: features and alarms
```

## 5 個核心心智模型

### 模型 1：時頻原子與不確定性（Gabor 1946）

Dennis Gabor 1946 提出用高斯窗調變的正弦波作為訊號原子，
並指出時間寬度與頻率寬度的乘積有下界。機制：任何表示法都不能
同時把事件的時間與頻率定位到任意精確，短窗看時間、長窗看頻率。
BME 應用：分析 30 ms 癲癇棘波要用短窗，分析 10 Hz alpha 節律的
頻率漂移要用長窗，兩者不可兼得。具體數字：不確定性下界
Δt·Δf ≥ 1/(4π) ≈ 0.08；若時間解析度要 10 ms，頻率解析度最好
也只能約 8 Hz，所以宣稱「5 ms 內分辨 10 Hz 與 12 Hz」必然有詐，
多半是把插值當解析度。

Dennis Gabor 1946 proposed using Gaussian-windowed sinusoids as signal atoms, and pointed out that the product of time width and frequency width has a lower bound. Mechanism: no representation can localize both the time and the frequency of an event arbitrarily precisely; a short window looks at time, a long window looks at frequency. BME application: analysing a 30 ms epileptic spike requires a short window, while analysing the frequency drift of a 10 Hz alpha rhythm requires a long window, and the two cannot be had at once. Concrete numbers: the uncertainty lower bound is Δt·Δf ≥ 1/(4π) ≈ 0.08; if the time resolution must be 10 ms, the best possible frequency resolution is only about 8 Hz, so a claim to "distinguish 10 Hz from 12 Hz within 5 ms" is necessarily fraudulent, mostly mistaking interpolation for resolution.

### 模型 2：多解析度與稀疏表示（Daubechies 1990）

Daubechies 1990 的心智模型是：平滑訊號在小波域自動變稀疏。
機制：逐層把訊號拆成低頻近似與高頻細節，平滑段的細節係數接近零，
只有邊緣與瞬態留下大係數。BME 應用：ECG 去噪時對細節係數做軟門檻
soft thresholding，雜訊的小係數被清掉，QRS 的大係數保留。
具體數字：360 Hz、10 秒 ECG 共 3600 樣本，db4 分解 5 層後，
保留最大 5% 係數（180 個）通常可重建出肉眼難辨差異的波形，
壓縮比約 20:1，這是遠距心電監測能用低頻寬傳輸的基礎。

The mental model of Daubechies 1990 is this: smooth signals automatically become sparse in the wavelet domain. Mechanism: layer by layer, the signal is split into a low-frequency approximation and high-frequency details; the detail coefficients of smooth segments are close to zero, and only edges and transients leave large coefficients. BME application: in ECG denoising, soft thresholding is applied to the detail coefficients, so the small coefficients of noise are cleared away while the large coefficients of the QRS are retained. Concrete numbers: a 360 Hz, 10-second ECG has 3600 samples in total; after a 5-level db4 decomposition, retaining the largest 5% of coefficients (180 of them) usually reconstructs a waveform whose difference is hard to see with the naked eye, a compression ratio of about 20:1, which is the basis for transmitting remote ECG monitoring over low bandwidth.

### 模型 3：獨立性即資訊（Bell 1995）

Bell 1995 的模型是：混合會讓分佈變得更像高斯，逆混合還原
非高斯性就是還原來源。機制：中心極限定理使混合訊號趨向高斯，
所以最大化輸出非高斯性（或資訊量）能盲目地反解混合矩陣，
不需要知道來源長相。BME 應用：32 通道 EEG 中，眼動偽影集中在
少數 ICA 成分，移除該成分再逆變換即可清掉眨眼而不傷腦波。
具體數字：眨眼偽影在 Fp1 可達 100–200 μV，遠大於 10–50 μV 的
背景 EEG，這種超高斯（尖峰厚尾）分佈正是 FastICA 最容易抓的成分，
通常 1–3 個成分就涵蓋大部分眼動能量。

The model of Bell 1995 is this: mixing makes distributions more Gaussian-like, and unmixing to restore non-Gaussianity is precisely restoring the sources. Mechanism: the central limit theorem makes mixed signals tend towards Gaussianity, so maximizing the non-Gaussianity (or information content) of the outputs can blindly invert the mixing matrix without needing to know what the sources look like. BME application: in 32-channel EEG, eye-movement artifacts are concentrated in a small number of ICA components; removing that component and applying the inverse transform clears away blinks without harming the brain waves. Concrete numbers: a blink artifact at Fp1 can reach 100–200 μV, far larger than the 10–50 μV background EEG; this super-Gaussian (peaked, heavy-tailed) distribution is exactly the kind of component FastICA finds most easily, and usually 1–3 components cover most of the eye-movement energy.

### 模型 4：誤差驅動的即時學習（Widrow 1960）

Bernard Widrow 1960 提出 LMS，心智模型是：不知道雜訊模型沒關係，
用當下誤差沿梯度走一小步，濾波器會自己追上。機制：權重更新
正比於誤差乘輸入，步長決定速度與穩定；輸入自相關的特徵值分散
eigenvalue spread 越大，收斂越慢。BME 應用：穿戴式 ECG 用加速度計
當參考輸入，即時消除步行造成的基線漂移與運動偽影。
具體數字：取樣 250 Hz、32 抽頭、步長取穩定上限的十分之一，
典型收斂約數百到數千樣本，即 1–4 秒；RLS 則約 2N=64 樣本收斂，
快一個量級，代價是每樣本 O(N^2) 運算與數值敏感。

Bernard Widrow 1960 proposed LMS, and the mental model is this: it does not matter if the noise model is unknown; take a small step along the gradient using the current error, and the filter will catch up by itself. Mechanism: the weight update is proportional to the error times the input, and the step size determines speed and stability; the larger the eigenvalue spread of the input autocorrelation, the slower the convergence. BME application: a wearable ECG uses an accelerometer as the reference input to remove, in real time, the baseline drift and motion artifacts caused by walking. Concrete numbers: with sampling at 250 Hz, 32 taps, and a step size of one tenth of the stability limit, typical convergence takes several hundred to several thousand samples, that is, 1–4 seconds; RLS, by contrast, converges in about 2N=64 samples, an order of magnitude faster, at the cost of O(N^2) computation per sample and numerical sensitivity.

### 模型 5：稀疏先驗改變量測設計（Donoho 2006）

Donoho 2006 的模型是：若訊號在某基底稀疏，量測不必先完整採集
再壓縮，可以直接量測壓縮後的版本。機制：隨機量測把資訊攤開，
L1 最小化在所有與量測一致的解中挑最稀疏者，限制等距性質保證
它就是原訊號。BME 應用：壓縮感知 MRI 欠取樣 k-space，
縮短掃描時間，減少兒童鎮靜需求與運動偽影。具體數字：量測數
m 約需 4k log(n/k) 量級；n=65536、k=3300 時 m 約 4×3300×3 ≈ 40000
是保守界，實務因影像結構與 SNR 多用加速 2–4 倍而非理論上限。

The model of Donoho 2006 is this: if a signal is sparse in some basis, measurement need not first acquire it in full and then compress it; one can directly measure the compressed version. Mechanism: random measurements spread the information out, L1 minimization picks the sparsest among all solutions consistent with the measurements, and the restricted isometry property guarantees that it is the original signal. BME application: compressive sensing MRI undersamples k-space, shortening scan time and reducing the need for sedation in children and motion artifacts. Concrete numbers: the number of measurements m needs to be on the order of 4k log(n/k); when n=65536 and k=3300, m of about 4×3300×3 ≈ 40000 is a conservative bound, and in practice, because of image structure and SNR, acceleration of 2–4 times is used rather than the theoretical limit.

```mermaid
stateDiagram-v2
    [*] --> Raw
    Raw --> Decomposed
    Decomposed --> Cleaned
    Cleaned --> Features
    Features --> Decision
    Decision --> Raw
```

## 3 個根本分歧

### 分歧 1：ICA 成分是真來源，還是數學方便？

正方（Bell 1995、Hyvarinen 2000 傳統）：容積傳導近似瞬時線性混合，
眼動、心電、肌電各有獨立產生器，ICA 成分的地形圖 topomap 常與
已知解剖位置吻合，所以成分可解釋為來源。反方：皮層來源數以千計，
電極只有 32–64 個，系統嚴重欠定 underdetermined，成分只是把
子空間旋轉到統計方便的方向，同一資料換隨機種子或通道子集，
成分就可能分裂或合併。含意：臨床報告應把 ICA 當偽影移除工具，
而非宣稱「找到某腦區活動」；要談來源定位，必須加前向模型與
正則化，並報告成分穩定性（如重跑多次的一致性）。

For (the tradition of Bell 1995 and Hyvarinen 2000): volume conduction is approximately instantaneous linear mixing, eye movements, cardiac activity and muscle activity each have independent generators, and the topomaps of ICA components often agree with known anatomical locations, so components can be interpreted as sources. Against: cortical sources number in the thousands while there are only 32–64 electrodes, so the system is severely underdetermined, and components merely rotate the subspace into statistically convenient directions; with the same data but a different random seed or subset of channels, components may split or merge. Implication: clinical reports should treat ICA as an artifact-removal tool rather than claiming to have "found the activity of a certain brain region"; to talk about source localization, one must add a forward model and regularization, and report component stability (such as consistency across repeated runs).

### 分歧 2：自適應濾波該用 LMS 的簡單，還是 RLS 的快速？

正方 LMS（Widrow 1960 以來工程派）：運算 O(N)、數值穩健、
步長調好就不易發散，穿戴裝置功耗低。反方 RLS（Haykin 2001
系統整理）：收斂快一個量級、追蹤突變雜訊能力強，
在非平穩的運動偽影下誤差明顯較小。含意：選擇取決於雜訊變化
速度與硬體預算；心臟節律器等安全關鍵裝置偏好可預測的 LMS，
離線 EEG 處理則可用 RLS 甚至批次最佳化。折衷方案如 NLMS 與
仿射投影 affine projection 正是這場分歧的產物。

For LMS (the engineering school since Widrow 1960): computation is O(N), it is numerically robust, with a well-tuned step size it does not easily diverge, and power consumption in wearable devices is low. Against, for RLS (systematically presented by Haykin 2001): convergence is an order of magnitude faster, the ability to track abruptly changing noise is strong, and the error under non-stationary motion artifacts is clearly smaller. Implication: the choice depends on how fast the noise changes and on the hardware budget; safety-critical devices such as cardiac pacemakers prefer predictable LMS, while offline EEG processing can use RLS or even batch optimization. Compromise schemes such as NLMS and affine projection are precisely products of this disagreement.

### 分歧 3：壓縮感知是革命，還是被深度學習取代的過渡？

正方（Candes 2008、Donoho 2006）：有可證明保證、不需訓練資料、
對分布外病人不失效，監管上易驗證。反方：學習式重建（如 unrolled
networks）在相同加速倍數下影像品質與速度通常更好，
且能學到解剖先驗而非僅稀疏先驗。含意：實務走向混合——
以壓縮感知的隨機取樣與資料一致性 data consistency 為骨架，
以學習式去噪器為先驗；評估時除 PSNR 外還要看病灶偵測率，
避免重建「看起來平滑卻抹掉小病灶」。

For (Candes 2008, Donoho 2006): there are provable guarantees, no training data are needed, it does not fail on out-of-distribution patients, and it is easy to validate for regulatory purposes. Against: learned reconstruction (such as unrolled networks) usually gives better image quality and speed at the same acceleration factor, and can learn anatomical priors rather than only sparsity priors. Implication: practice is moving towards a hybrid — using the random sampling and data consistency of compressive sensing as the skeleton, and a learned denoiser as the prior; in evaluation, besides PSNR one must also look at lesion detection rates, to avoid reconstructions that "look smooth but erase small lesions".

```mermaid
graph LR
    A[ICA components] --> B{True sources}
    B --> C[Artifact removal]
    B --> D[Source claims]
    E[LMS vs RLS] --> F[Speed]
    E --> G[Robustness]
    H[Sensing vs Learning] --> I[Guarantees]
    H --> J[Image quality]
```

## 10 個深度問題

1. 為什麼傅立葉頻譜相同，兩段 EEG 的臨床意義可以完全不同？

   Why can two segments of EEG with the same Fourier spectrum have completely different clinical meanings?

2. 小波尺度加倍時，時間與頻率解析度各發生什麼變化，總量守恆嗎？

   When the wavelet scale doubles, what happens to the time resolution and the frequency resolution respectively, and is the total conserved?

3. 為什麼 ICA 要求至多一個高斯來源？兩個高斯來源會發生什麼事？

   Why does ICA require at most one Gaussian source? What happens with two Gaussian sources?

4. 白化 whitening 之後，ICA 還剩下什麼自由度要解？

   After whitening, what degrees of freedom remain for ICA to solve?

5. LMS 步長太大會發散、太小收斂慢，穩定界由什麼量決定？

   An LMS step size that is too large diverges and one that is too small converges slowly; by what quantity is the stability bound determined?

6. RLS 的遺忘因子 λ 接近 1 與接近 0.9，各適合什麼雜訊？

   For the RLS forgetting factor λ close to 1 and close to 0.9, what kinds of noise is each suited to?

7. 自適應雜訊消除器中，參考輸入若混入心電訊號會有什麼災難？

   In an adaptive noise canceller, what disaster occurs if the reference input is contaminated with the ECG signal?

8. 壓縮感知為何用 L1 而不用 L0 或 L2？三者的解有何不同？

   Why does compressive sensing use L1 rather than L0 or L2? How do the solutions of the three differ?

9. 非相干性 incoherence 為何要求隨機取樣，而非均勻欠取樣？

   Why does incoherence require random sampling rather than uniform undersampling?

10. 同一段 ECG，用小波去噪、ICA、適應濾波各能處理哪種雜訊，
    哪種處理不了，為什麼？

   For the same segment of ECG, which kinds of noise can wavelet denoising, ICA and adaptive filtering each handle, which can they not handle, and why?

## Deep Dive 1 小波變換與時頻解析度

連續小波變換把母小波 ψ 縮放平移後與訊號做內積：

The continuous wavelet transform scales and translates the mother wavelet ψ and takes its inner product with the signal:

$$W(a,b)=\frac{1}{\sqrt{|a|}}\int x(t)\,\psi^{*}\left(\frac{t-b}{a}\right)dt$$

其中 a 是尺度、b 是時間平移、星號為共軛。a 小則小波窄，
對應高頻與精細時間定位；a 大則寬，對應低頻。離散小波變換取
a=2^j、b=k·2^j，用濾波器組 filter bank 逐層下取樣實現，
Mallat 1989 的多解析度框架證明這等價於子空間的正交分解。
數值例子：取樣率 256 Hz，Morlet 小波中心頻率參數使 a=1 對應
約 128 Hz，則 a=16 對應約 8 Hz（alpha 邊界），時間寬度約放大
16 倍——這就是 alpha 節律能定位到頻率卻定位不到毫秒的原因。
真實案例：癲癇偵測系統用 DWT 第 3–5 層細節能量當特徵，
因為棘波能量集中在 8–32 Hz 且持續短，正常背景則分散；
文獻報導此類特徵配合分類器可達九成以上敏感度，
但跨病人泛化仍是主要落差來源。

Here a is the scale, b is the time translation, and the asterisk denotes conjugation. A small a makes the wavelet narrow, corresponding to high frequency and fine time localization; a large a makes it wide, corresponding to low frequency. The discrete wavelet transform takes a=2^j and b=k·2^j, implemented by a filter bank with layer-by-layer downsampling, and the multiresolution framework of Mallat 1989 proves that this is equivalent to an orthogonal decomposition of subspaces. Numerical example: at a sampling rate of 256 Hz, if the centre-frequency parameter of the Morlet wavelet makes a=1 correspond to about 128 Hz, then a=16 corresponds to about 8 Hz (the alpha boundary), and the time width is magnified about 16 times — this is why the alpha rhythm can be localized in frequency but not to the millisecond. Real case: epilepsy detection systems use the detail energy at DWT levels 3–5 as features, because spike energy is concentrated at 8–32 Hz and is brief in duration, whereas the normal background is dispersed; the literature reports that such features combined with a classifier can achieve sensitivity above ninety percent, but generalization across patients remains the main source of the gap.

```python
import numpy as np
# DWT detail bands for fs=256 Hz: level j covers fs/2^(j+1) to fs/2^j
fs = 256
for j in range(1, 7):
    print(j, fs / 2**(j+1), fs / 2**j)  # Hz band of detail level j
```

## Deep Dive 2 ICA 的可辨識性與 FastICA

ICA 模型假設觀測是來源的瞬時線性混合：

The ICA model assumes that the observations are an instantaneous linear mixture of the sources:

$$\mathbf{x}=\mathbf{A}\mathbf{s},\qquad \hat{\mathbf{s}}=\mathbf{W}\mathbf{x}$$

x 是 n 通道觀測，s 是獨立來源，A 是混合矩陣，W 是待求的解混矩陣。
可辨識性來自非高斯性：若 s 有兩個以上高斯成分，任何正交旋轉後
分佈不變，W 無法唯一決定（只差旋轉）。FastICA 以負熵近似
J(y) ∝ [E{G(y)} − E{G(ν)}]^2 為目標，用定點迭代求極值，
G 常取 log cosh，對離群值穩健。數值例子：眨眼成分的峰度 kurtosis
可達 10 以上（高斯為 0），alpha 節律接近正弦、峰度約 −1.5，
兩者都非高斯但方向相反，所以只用峰度會漏掉次高斯成分，
負熵近似同時處理兩端。真實案例：EEGLAB 的 Infomax ICA 是
EEG 研究的標準前處理，移除眼動成分後，前額通道的眨眼偽影
可由約 150 μV 降到背景量級，同時保留額葉 theta 活動；
代價是成分判定需人工或分類器（如 ICLabel）把關。

x is the n-channel observation, s is the independent sources, A is the mixing matrix, and W is the unmixing matrix to be found. Identifiability comes from non-Gaussianity: if s has two or more Gaussian components, the distribution is unchanged under any orthogonal rotation, and W cannot be uniquely determined (it is determined only up to rotation). FastICA takes the negentropy approximation J(y) ∝ [E{G(y)} − E{G(ν)}]^2 as its objective and uses fixed-point iteration to find the extremum, with G often taken as log cosh, which is robust to outliers. Numerical example: the kurtosis of a blink component can reach above 10 (Gaussian is 0), while the alpha rhythm is close to a sinusoid with kurtosis about −1.5; both are non-Gaussian but in opposite directions, so using kurtosis alone would miss sub-Gaussian components, whereas the negentropy approximation handles both ends at once. Real case: Infomax ICA in EEGLAB is the standard preprocessing for EEG research; after removing the eye-movement component, the blink artifact in frontal channels can fall from about 150 μV to background level while frontal theta activity is retained; the cost is that component judgement requires human oversight or a classifier (such as ICLabel).

## Deep Dive 3 LMS 與 RLS 自適應濾波

LMS 權重更新是最陡下降的隨機近似：

The LMS weight update is a stochastic approximation of steepest descent:

$$\mathbf{w}(n+1)=\mathbf{w}(n)+\mu\,e(n)\,\mathbf{x}(n)$$

w 是濾波器權重，μ 是步長，e 是誤差（期望訊號減輸出），x 是輸入向量。
均值收斂要求 0 < μ < 2/λmax，λmax 是輸入自相關矩陣最大特徵值；
實務用 μ < 2/(N·Px) 的保守界，Px 是輸入功率。數值例子：
N=32、Px=1 時 μ 上限約 0.0625，取 μ=0.01 通常穩定；
若輸入是強相關的低頻漂移，特徵值分散大，慢模態的時間常數
約 1/(μ·λmin) 可達數千樣本。RLS 改解加權最小平方，
遺忘因子 λ 控制記憶長度約 1/(1−λ)：λ=0.99 記憶約 100 樣本，
λ=0.999 約 1000 樣本。真實案例：胎兒心電 fECG 擷取用母親胸前
ECG 當參考，以 RLS 消除母親 QRS（振幅常為胎兒的 5–10 倍），
再偵測胎兒心率；參考混入胎兒成分時會把胎兒訊號一起消掉，
這正是深度問題 7 的災難情境。

w is the filter weight, μ is the step size, e is the error (the desired signal minus the output), and x is the input vector. Convergence in the mean requires 0 < μ < 2/λmax, where λmax is the largest eigenvalue of the input autocorrelation matrix; in practice the conservative bound μ < 2/(N·Px) is used, where Px is the input power. Numerical example: when N=32 and Px=1, the upper limit for μ is about 0.0625, and taking μ=0.01 is usually stable; if the input is strongly correlated low-frequency drift, the eigenvalue spread is large, and the time constant of the slow mode, about 1/(μ·λmin), can reach several thousand samples. RLS instead solves a weighted least-squares problem, with the forgetting factor λ controlling a memory length of about 1/(1−λ): λ=0.99 gives a memory of about 100 samples, and λ=0.999 about 1000 samples. Real case: fetal ECG (fECG) extraction uses the mother's chest ECG as the reference and uses RLS to cancel the mother's QRS (whose amplitude is often 5–10 times the fetus's), then detects the fetal heart rate; when the reference is contaminated with a fetal component, the fetal signal is cancelled along with it, which is exactly the disaster scenario of Deep Question 7.

## Deep Dive 4 壓縮感知與 L1 重建

壓縮感知量測模型是：

The measurement model of compressive sensing is:

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}=\mathbf{\Phi}\mathbf{\Psi}\mathbf{s},
\qquad \hat{\mathbf{s}}=\arg\min \|\mathbf{s}\|_1 \ \text{s.t.}\ 
\|\mathbf{y}-\mathbf{\Phi}\mathbf{\Psi}\mathbf{s}\|_2\le\epsilon$$

y 是 m 個量測，Φ 是量測矩陣，Ψ 是稀疏基底，s 是稀疏係數，
ε 是雜訊容忍。L0（非零個數）最直接但組合爆炸、NP-hard；
L2 給最小能量解，會把能量攤開、不稀疏；L1 是凸鬆弛，
在限制等距性質下與 L0 同解。數值例子：n=1000、k=20 稀疏，
m=100 個隨機高斯量測通常足以精確重建，加速 10 倍；
但若訊號只是近似稀疏（係數快速衰減而非嚴格零），
誤差由尾部能量決定。真實案例：壓縮感知 MRI 已進入商用掃描儀
（如 GE 的 HyperSense、Siemens 的 Compressed Sensing），
心臟與腹部成像加速 2–4 倍，關鍵不在理論上限，
而在 SNR 與運動下仍保持診斷品質。

y is the m measurements, Φ is the measurement matrix, Ψ is the sparsity basis, s is the sparse coefficients, and ε is the noise tolerance. L0 (the number of nonzeros) is the most direct but suffers combinatorial explosion and is NP-hard; L2 gives the minimum-energy solution, which spreads the energy out and is not sparse; L1 is a convex relaxation and, under the restricted isometry property, has the same solution as L0. Numerical example: with n=1000 and k=20 sparse, m=100 random Gaussian measurements are usually enough for exact reconstruction, an acceleration of 10 times; but if the signal is only approximately sparse (coefficients decaying rapidly rather than being strictly zero), the error is determined by the tail energy. Real case: compressive sensing MRI has entered commercial scanners (such as GE's HyperSense and Siemens's Compressed Sensing), accelerating cardiac and abdominal imaging by 2–4 times; the key is not the theoretical limit but maintaining diagnostic quality under SNR constraints and motion.

```python
import numpy as np
rng = np.random.default_rng(0)
n, k, m = 1000, 20, 120
s = np.zeros(n); s[rng.choice(n, k, replace=False)] = rng.standard_normal(k)
Phi = rng.standard_normal((m, n)) / np.sqrt(m)
y = Phi @ s
print("measurements", m, "signal length", n, "sparsity", k)
```

## Deep Dive 5 表示法選擇的決策框架

四種方法其實回答四個不同問題：事件何時發生且頻率多少（小波）、
混合裡有哪些來源（ICA）、雜訊模型未知但有參考（自適應濾波）、
量測太貴但訊號稀疏（壓縮感知）。決策先看雜訊結構：
電源干擾是窄頻且有參考可量，用適應濾波或陷波；
眨眼是空間集中的瞬態，用 ICA；肌電污染寬頻且與腦波重疊，
小波門檻只能部分處理；掃描時間太長，用壓縮感知改取樣。
數值例子：一段 32 通道、256 Hz、10 分鐘 EEG 共約 490 萬樣本，
ICA 前處理約分鐘級運算，LMS 即時處理每秒約 16 萬次乘加，
兩者成本差三個量級，部署位置（床邊即時 vs 離線分析）因此不同。
真實案例：腦機介面 BCI 線上系統常用小波或濾波器組加分類器
追求低延遲（小於 250 ms），離線研究則用 ICA 精細清理，
同一資料兩種管線，結論不可直接互換。

The four methods in fact answer four different questions: when an event occurs and at what frequency (wavelets), what sources are in the mixture (ICA), the noise model is unknown but a reference is available (adaptive filtering), and measurement is too expensive but the signal is sparse (compressive sensing). The decision starts with the noise structure: mains interference is narrowband and has a measurable reference, so use adaptive filtering or a notch filter; blinks are spatially concentrated transients, so use ICA; EMG contamination is broadband and overlaps with brain waves, so wavelet thresholding can handle it only partially; scan time is too long, so use compressive sensing to change the sampling. Numerical example: a segment of 32-channel, 256 Hz, 10-minute EEG has about 4.9 million samples in total; ICA preprocessing takes on the order of minutes of computation, while LMS real-time processing needs about 160,000 multiply-adds per second, a cost difference of three orders of magnitude, so the deployment locations (real-time at the bedside vs offline analysis) differ accordingly. Real case: online brain-computer interface (BCI) systems commonly use wavelets or filter banks plus a classifier in pursuit of low latency (less than 250 ms), while offline research uses ICA for fine cleaning; the same data with two pipelines yields conclusions that cannot be directly interchanged.

```mermaid
classDiagram
    class Biosignal
    class Wavelet
    class ICA
    class AdaptiveFilter
    class CompressiveSensing
    Biosignal --> Wavelet
    Biosignal --> ICA
    Biosignal --> AdaptiveFilter
    Biosignal --> CompressiveSensing
```

## 詳解 1 頻譜相同而意義不同

傅立葉變換丟棄時間定位：一段 EEG 前半是 alpha、後半是棘波，
與兩者交錯出現的訊號，平均功率譜可以幾乎相同，但前者可能是
睡眠轉換、後者是癲癇活動。相位資訊也關鍵：相同振幅譜、
不同相位可組成尖峰或平滑波。計算上，10 秒、256 Hz 訊號的
FFT 頻率解析度 0.1 Hz 看似精細，卻把 30 ms 棘波的能量攤到
整段，峰值被稀釋約 300 倍。這就是 Daubechies 1990 開篇批評
純頻域分析、主張時頻表示的理由。

The Fourier transform discards time localization: a segment of EEG whose first half is alpha and second half is spikes, and a signal in which the two appear interleaved, can have almost identical average power spectra, yet the former may be a sleep transition and the latter epileptic activity. Phase information is also crucial: the same amplitude spectrum with different phases can form a sharp spike or a smooth wave. Computationally, the FFT frequency resolution of a 10-second, 256 Hz signal, 0.1 Hz, looks fine, yet it spreads the energy of a 30 ms spike over the whole segment, diluting the peak by about 300 times. This is the reason Daubechies 1990 opens by criticizing purely frequency-domain analysis and advocating time-frequency representations.

## 詳解 2 尺度加倍的解析度交換

尺度 a 加倍，中心頻率減半、時間寬度加倍，時頻面積（不確定性
乘積）不變，只是矩形形狀由高瘦變矮胖。DWT 每層把頻帶切半：
256 Hz 取樣下第 1 層細節 64–128 Hz、第 2 層 32–64 Hz、
第 3 層 16–32 Hz（beta）、第 4 層 8–16 Hz（alpha）、
第 5 層 4–8 Hz（theta）。所以問「alpha 能量何時上升」，
時間解析度受第 4 層係數間隔限制：下取樣 16 倍後每 62.5 ms
一個係數，這是硬限制，插值畫圖不會增加真資訊。

When the scale a doubles, the centre frequency halves and the time width doubles; the time-frequency area (the uncertainty product) is unchanged, only the rectangle changes shape from tall and thin to short and fat. Each DWT level halves the frequency band: at 256 Hz sampling, the level-1 detail is 64–128 Hz, level 2 is 32–64 Hz, level 3 is 16–32 Hz (beta), level 4 is 8–16 Hz (alpha), and level 5 is 4–8 Hz (theta). So when asking "when does alpha energy rise", the time resolution is limited by the spacing of the level-4 coefficients: after downsampling by a factor of 16, there is one coefficient every 62.5 ms, and this is a hard limit that interpolation in plotting will not turn into real information.

## 詳解 3 高斯來源的不可辨識性

兩個獨立高斯來源的聯合分佈是圓對稱的，任意正交旋轉後仍是
同分佈的獨立高斯，觀測完全相同，因此解混矩陣只差一個未知旋轉，
無法還原個別來源。一個高斯來源可以容忍：非高斯成分先被定出，
剩下的一維子空間就是高斯成分。實務含意：熱雜訊與多源疊加的
背景 EEG 接近高斯，ICA 不會（也不應）把它拆成有意義成分；
宣稱拆出「高斯腦源」多半是過度解讀。Hyvarinen 2000 把此列為
ICA 的基本假設而非演算法缺陷。

The joint distribution of two independent Gaussian sources is circularly symmetric, and after any orthogonal rotation it remains independent Gaussians with the same distribution; the observations are completely identical, so the unmixing matrix differs by an unknown rotation and the individual sources cannot be recovered. One Gaussian source can be tolerated: the non-Gaussian components are determined first, and the remaining one-dimensional subspace is the Gaussian component. Practical implication: thermal noise and the background EEG formed by the superposition of many sources are close to Gaussian, and ICA will not (and should not) split them into meaningful components; claims to have extracted a "Gaussian brain source" are mostly over-interpretation. Hyvarinen 2000 lists this as a basic assumption of ICA rather than a defect of the algorithm.

## 詳解 4 白化後的自由度

白化用 PCA 把觀測變成單位共變異：z = Λ^(−1/2)U^T x。
混合矩陣隨之變成正交矩陣，因為來源單位變異且獨立時，
共變異條件只允許正交變換。於是搜尋空間由一般 n×n 矩陣
（n 平方參數）縮到正交群（n(n−1)/2 參數）；n=32 時由 1024
降到 496，且可用對稱去相關同時求多成分。白化同時降維：
特徵值小的方向多為雜訊，可截斷到例如 25 維，
但截斷太多會把弱來源（如深部腦源）一併丟棄。

Whitening uses PCA to turn the observations into unit covariance: z = Λ^(−1/2)U^T x. The mixing matrix thereby becomes an orthogonal matrix, because when the sources have unit variance and are independent, the covariance condition permits only orthogonal transformations. The search space thus shrinks from general n×n matrices (n squared parameters) to the orthogonal group (n(n−1)/2 parameters); for n=32 this falls from 1024 to 496, and symmetric decorrelation can be used to find multiple components simultaneously. Whitening also reduces dimensionality: directions with small eigenvalues are mostly noise and can be truncated to, for example, 25 dimensions, but truncating too much discards weak sources (such as deep brain sources) along with the noise.

## 詳解 5 LMS 步長穩定界

LMS 均值收斂條件 0 < μ < 2/λmax，λmax 為輸入自相關矩陣
最大特徵值；λmax 不易即時得知，實務用跡的界 μ < 2/(N·Px)。
例：N=32、輸入功率 Px=0.25（振幅約 0.5），上限 μ<0.25，
取 μ=0.02 留十倍餘裕。步長加倍，收斂約快一倍，但穩態
超量均方誤差 excess MSE 約正比於 μ，權重抖動變大；
這是速度與精度的基本交換，NLMS 以輸入功率正規化步長，
讓選擇不依賴訊號振幅，穿戴裝置多用 NLMS。

The LMS mean-convergence condition is 0 < μ < 2/λmax, where λmax is the largest eigenvalue of the input autocorrelation matrix; λmax is not easily known in real time, so in practice the trace bound μ < 2/(N·Px) is used. Example: with N=32 and input power Px=0.25 (amplitude about 0.5), the upper limit is μ<0.25, and taking μ=0.02 leaves a tenfold margin. Doubling the step size makes convergence about twice as fast, but the steady-state excess mean-square error, excess MSE, is roughly proportional to μ, so the weight jitter grows; this is the fundamental trade-off between speed and accuracy, and NLMS normalizes the step size by the input power so that the choice does not depend on signal amplitude, which is why wearable devices mostly use NLMS.

## 詳解 6 遺忘因子的記憶長度

RLS 目標是加權誤差平方和，權重 λ^(n−i)，有效記憶約
1/(1−λ) 個樣本。λ=0.9 記憶約 10 樣本，追蹤極快但估計
變異大、易被雜訊牽著走；λ=0.99 記憶約 100 樣本，
250 Hz 下約 0.4 秒，適合運動偽影這類秒級變化；
λ=0.999 記憶約 1000 樣本（4 秒），適合緩變的電極阻抗漂移。
選 λ 本質是選「相信舊資料多久」，與卡爾曼濾波的程序雜訊
設定同理；Haykin 2001 建議非平穩環境 λ 取 0.98–0.995 起跳再調。

The RLS objective is a weighted sum of squared errors with weights λ^(n−i), giving an effective memory of about 1/(1−λ) samples. λ=0.9 gives a memory of about 10 samples, tracking extremely fast but with large estimation variance, easily led astray by noise; λ=0.99 gives a memory of about 100 samples, about 0.4 seconds at 250 Hz, suited to second-scale changes such as motion artifacts; λ=0.999 gives a memory of about 1000 samples (4 seconds), suited to slowly varying electrode impedance drift. Choosing λ is essentially choosing "how long to trust old data", analogous to setting the process noise in a Kalman filter; Haykin 2001 suggests starting with λ of 0.98–0.995 in non-stationary environments and then tuning.

## 詳解 7 參考混入訊號的災難

雜訊消除器最小化輸出功率；若參考輸入含有與主輸入相關的
心電成分，濾波器會學會用參考把心電也減掉，輸出看似乾淨
實則訊號被消。胎兒心電擷取若參考電極太靠近腹部，
胎兒 QRS 進入參考，RLS 會主動消除胎兒心跳，
造成假陰性。防範：參考感測器物理上遠離訊號源、
檢查參考與主輸入的相干性 coherence、或改用約束式結構。
一般原則：自適應消除只認相關性，不認生理意義，
相關性設計錯了，演算法越強、傷害越大。

A noise canceller minimizes output power; if the reference input contains an ECG component correlated with the primary input, the filter will learn to use the reference to subtract the ECG as well, so the output looks clean while the signal has in fact been cancelled. In fetal ECG extraction, if the reference electrode is too close to the abdomen, the fetal QRS enters the reference and RLS actively cancels the fetal heartbeat, causing a false negative. Prevention: place the reference sensor physically far from the signal source, check the coherence between the reference and the primary input, or switch to a constrained structure. General principle: adaptive cancellation recognizes only correlation, not physiological meaning; if the correlation is designed wrongly, the stronger the algorithm, the greater the harm.

## 詳解 8 L0、L1、L2 的解

L0 數非零個數，最符合稀疏定義，但搜尋子集是 NP-hard，
n=1000、k=20 的組合數天文數字。L2 最小能量解把係數攤開，
重建模糊、偽影結構化。L1 是凸函數，可用線性規劃或迭代
門檻高效求解，且幾何上 L1 球的尖角恰落在座標軸上，
與量測超平面相切時自然落在稀疏點。Donoho 2006 與
Candes 2008 的核心定理：在限制等距性質下，L1 解等於
L0 解。實務加雜訊容忍 ε 與正則參數，變成 Lasso 型問題。

L0 counts the number of nonzeros, which best matches the definition of sparsity, but searching over subsets is NP-hard, and for n=1000 and k=20 the number of combinations is astronomical. The L2 minimum-energy solution spreads the coefficients out, giving blurred reconstructions with structured artifacts. L1 is a convex function that can be solved efficiently by linear programming or iterative thresholding, and geometrically the sharp corners of the L1 ball fall exactly on the coordinate axes, so when it is tangent to the measurement hyperplane it naturally lands on a sparse point. The core theorem of Donoho 2006 and Candes 2008 is that, under the restricted isometry property, the L1 solution equals the L0 solution. In practice, adding a noise tolerance ε and a regularization parameter turns it into a Lasso-type problem.

## 詳解 9 為何必須隨機取樣

均勻欠取樣產生結構性混疊 aliasing：高頻成分折疊到固定低頻，
與真訊號不可區分，L1 也救不回。隨機取樣把混疊攤成類雜訊
的非相干偽影，稀疏訊號的能量集中、偽影能量分散，
L1 重建能把分散偽影壓掉。MRI 中隨機欠取樣 k-space 正是此理；
但完全隨機在硬體上受梯度軌跡限制，實務用變密度隨機
（中心密、邊緣疏）兼顧 SNR 與非相干性。非相干性量化上
要求量測與稀疏基底的內積小，隨機矩陣以高機率滿足。

Uniform undersampling produces structured aliasing: high-frequency components fold onto fixed low frequencies and become indistinguishable from the true signal, and even L1 cannot recover them. Random sampling spreads the aliasing into noise-like incoherent artifacts; the energy of the sparse signal is concentrated while the artifact energy is dispersed, so L1 reconstruction can suppress the dispersed artifacts. Random undersampling of k-space in MRI follows exactly this principle; but fully random sampling is limited in hardware by gradient trajectories, so in practice variable-density random sampling (dense at the centre, sparse at the edges) is used to balance SNR and incoherence. Quantitatively, incoherence requires the inner products between the measurement basis and the sparsity basis to be small, which random matrices satisfy with high probability.

## 詳解 10 三種方法處理 ECG 雜訊的分工

小波去噪處理寬頻隨機雜訊與基線漂移：門檻清掉小係數，
但與 QRS 同頻段同時間的肌電雜訊會被當訊號保留。
ICA 處理空間可分的來源：多導聯 ECG 中眼動或單一電極
運動偽影集中於少數成分可移除；單導聯穿戴裝置沒有空間
自由度，ICA 無從施展。自適應濾波處理有參考的相關雜訊：
50 Hz 電源干擾、加速度計可量的運動偽影效果最佳，
但無參考的隨機肌電無能為力。結論：先分類雜訊的結構
（時間、空間、參考可用性），再選方法；沒有萬用去噪器，
管線常是三者串聯且順序影響結果。

Wavelet denoising handles broadband random noise and baseline drift: thresholding clears away small coefficients, but EMG noise in the same frequency band and at the same time as the QRS is retained as if it were signal. ICA handles spatially separable sources: in multi-lead ECG, eye movements or motion artifacts from a single electrode are concentrated in a few components and can be removed; a single-lead wearable device has no spatial degrees of freedom, so ICA has nothing to work with. Adaptive filtering handles correlated noise for which a reference exists: it works best for 50 Hz mains interference and motion artifacts measurable by an accelerometer, but is powerless against random EMG with no reference. Conclusion: first classify the structure of the noise (time, space, reference availability), then choose the method; there is no universal denoiser, and pipelines are often a concatenation of the three, with the order affecting the result.

## 一週閱讀計畫與自我檢查 Study Plan

- 第 1 天：Daubechies 1990 第 1–2 章加 Deep Dive 1，
  手算 256 Hz EEG 的 DWT 頻帶表。

  Day 1: Chapters 1–2 of Daubechies 1990 plus Deep Dive 1; hand-calculate the DWT frequency-band table for 256 Hz EEG.

- 第 2 天：Daubechies 1990 第 3–4 章與 Mallat 1993 摘要與結論，
  用小波門檻想像 ECG 去噪的係數分佈。

  Day 2: Chapters 3–4 of Daubechies 1990 and the abstract and conclusions of Mallat 1993; imagine the coefficient distribution of ECG denoising with wavelet thresholding.

- 第 3 天：Bell 1995 核心段落與 Hyvarinen 2000 的 FastICA 節，
  回答深度問題 3、4。

  Day 3: the core passages of Bell 1995 and the FastICA section of Hyvarinen 2000; answer Deep Questions 3 and 4.

- 第 4 天：Haykin 2001 第 4–5 章，推導 LMS 更新並算步長界，
  回答深度問題 5、6、7。

  Day 4: Chapters 4–5 of Haykin 2001; derive the LMS update and calculate the step-size bound; answer Deep Questions 5, 6 and 7.

- 第 5 天：Candes 2008 通讀，Donoho 2006 定理陳述，
  估算一個 MRI 加速例子，回答深度問題 8、9。

  Day 5: read Candes 2008 in full and the theorem statements of Donoho 2006; estimate an MRI acceleration example; answer Deep Questions 8 and 9.

- 第 6 天：重讀 3 個根本分歧，寫一頁自己的立場與證據。

  Day 6: re-read the 3 fundamental disagreements and write one page of your own position and evidence.

- 第 7 天：閉卷回答 10 個深度問題，再對照詳解訂正。

  Day 7: answer the 10 deep questions closed-book, then check against the detailed solutions and correct them.

自我檢查標準：能不看筆記畫出四種方法的輸入、假設、輸出與
失效模式；能對任一新雜訊情境說出首選方法與理由；
能算出 DWT 頻帶、LMS 步長界、壓縮感知量測量級三個數字。
做到這三點，本週閱讀才算完成，而非僅僅讀過。

Self-check standard: be able, without looking at notes, to draw the inputs, assumptions, outputs and failure modes of the four methods; be able, for any new noise scenario, to state the preferred method and the reason; and be able to calculate the three numbers — the DWT frequency bands, the LMS step-size bound, and the order of magnitude of compressive sensing measurements. Only when these three things are achieved is this week's reading complete, rather than merely having been read through.

## 參考文獻 References

- Gabor 1946, "Theory of communication," *J. IEE* 93, 429–457.
- Widrow 1960 與 Hoff, "Adaptive switching circuits," IRE WESCON.
- Mallat 1989, "A theory for multiresolution signal decomposition,"
  *IEEE Trans. Pattern Anal. Mach. Intell.* 11, 674–693.
- Daubechies 1990, *Ten Lectures on Wavelets*, SIAM.
- Mallat 1993 與 Zhang, "Matching pursuits with time-frequency
  dictionaries," *IEEE Trans. Signal Processing* 41, 3397–3415.
- Bell 1995 與 Sejnowski, "An information-maximization approach to
  blind separation," *Neural Computation* 7, 1129–1159.
- Hyvarinen 2000 與 Oja, "Independent component analysis: algorithms
  and applications," *Neural Networks* 13, 411–430.
- Haykin 2001, *Adaptive Filter Theory*, 4th ed., Prentice Hall.
- Donoho 2006, "Compressed sensing," *IEEE Trans. Inform. Theory*
  52, 1289–1306.
- Candes 2008 與 Wakin, "An introduction to compressive sampling,"
  *IEEE Signal Processing Magazine* 25, 21–30.
