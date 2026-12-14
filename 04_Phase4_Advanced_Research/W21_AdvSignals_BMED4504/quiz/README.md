# Week 21 Self-Quiz — Advanced Biomedical Signals (BMED4504) 高級生物醫學訊號自測

> **Format 形式**：Self-assessment 自我評估 | **Time 時間**：約 60 分鐘 | **Total 總分**：100 分

> **Format**: Self-assessment | **Time**: about 60 minutes | **Total**: 100 points

> **Course identity 課程定位**：BMED4504 Week 21，Phase 4 Advanced Research。本週把小波、獨立成分分析、自適應濾波、時頻分析與壓縮感知放在同一張地圖上：它們表面上是五套工具，底層其實在回答同一個問題——生理訊號是非平穩、非高斯、稀疏且被噪聲與工頻干擾污染的，我們如何在不丟失臨床資訊的前提下，把它分解、去噪、壓縮並即時處理？

> **Course identity**: BMED4504 Week 21, Phase 4 Advanced Research. This week places wavelets, independent component analysis, adaptive filtering, time-frequency analysis, and compressive sensing on the same map: on the surface they are five sets of tools, but underneath they are answering the same question — physiological signals are nonstationary, non-Gaussian, sparse, and contaminated by noise and power-line interference, so how can we decompose, denoise, compress, and process them in real time without losing clinical information?

本文件保留原測驗的全部題目與分數結構（選擇題 30 分、短答 30 分、問題求解 40 分），但修正了原答案鍵中三處計算錯誤（SQ5 的數據量、PQ1 的穩態誤差公式、PQ2 的測量數估計），並補上心智模型、根本分歧、深度問題與逐題詳解。建議先遮住答案做題，再對照詳解檢討：做錯不可怕，可怕的是不知道自己錯在概念、公式條件還是單位換算。

This document retains all questions and the score structure of the original quiz (multiple choice 30 points, short answer 30 points, problem-solving 40 points), but corrects three calculation errors in the original answer key (the data volume in SQ5, the steady-state error formula in PQ1, and the measurement-number estimate in PQ2), and adds mental models, fundamental disagreements, deep questions, and detailed solutions for each question. It is recommended that you first cover the answers while doing the questions, then check the detailed solutions to review: getting something wrong is not frightening; what is frightening is not knowing whether you went wrong on a concept, on the conditions of a formula, or on unit conversion.

---

## 中英對照術語表 Terminology

| 中文 | English | 一句話定義 |
|---|---|---|
| 離散小波變換 | Discrete Wavelet Transform, DWT | 以二進尺度把訊號分解為近似與細節係數 |
| 連續小波變換 | Continuous Wavelet Transform, CWT | 連續尺度與平移的冗餘時頻表示 |
| 近似係數 / 細節係數 | Approximation / Detail coefficients | 低頻概貌 / 各尺度高頻變化 |
| 消失矩 | Vanishing moments | 小波能「消滅」多少階多項式趨勢 |
| 獨立成分分析 | Independent Component Analysis, ICA | 尋找統計獨立的非高斯源 |
| 主成分分析 | Principal Component Analysis, PCA | 尋找方差最大的不相關方向 |
| 峰度 | Kurtosis | 分佈尾部與高斯分佈的偏離程度 |
| 混合矩陣 | Mixing matrix A | 源如何線性混合成觀測 |
| 最小均方演算法 | Least Mean Squares, LMS | 以瞬時梯度更新自適應濾波器權重 |
| 遞迴最小二乘 | Recursive Least Squares, RLS | 以全部歷史數據的最小二乘遞迴求解 |
| 步長 | Step size μ | 每次權重更新的幅度 |
| 穩態均方誤差 | Steady-state MSE | 收斂後誤差的平均平方 |
| 短時傅里葉變換 | Short-Time Fourier Transform, STFT | 固定窗長的滑動傅里葉分析 |
| 維格納—威爾分佈 | Wigner-Ville Distribution, WVD | 雙線性時頻分佈，有交叉項 |
| 交叉項 | Cross-term interference | 多成分之間產生的假時頻能量 |
| 壓縮感知 | Compressive Sensing, CS | 以遠低於奈奎斯特的測量重建稀疏訊號 |
| 稀疏性 | Sparsity | 訊號在某基底下只有少數非零係數 |
| 限制等距性質 | Restricted Isometry Property, RIP | 測量矩陣近似保持稀疏向量長度 |
| 測量矩陣 | Measurement matrix Φ | 把高維訊號投影到低維測量 |
| 正交匹配追蹤 | Orthogonal Matching Pursuit, OMP | 貪婪地逐個挑選原子重建訊號 |
| 奈奎斯特採樣率 | Nyquist rate | 至少兩倍最高頻率的採樣率 |
| 工頻干擾 | Power-line interference | 50/60 Hz 市電耦合進來的窄帶噪聲 |
| 信噪比 | Signal-to-Noise Ratio, SNR | 訊號功率與噪聲功率之比，常用 dB |
| 特徵值擴散 | Eigenvalue spread | 自相關矩陣最大與最小特徵值之比 |

---

## 5 個核心心智模型

### 模型 1：多解析度分解——訊號同時活在多個尺度上（Mallat 1989；Daubechies 1988）

- **機制 Mechanism**：Mallat 1989 的多解析度分析（multiresolution analysis）證明，任何平方可積訊號可逐層拆成粗尺度近似與各尺度細節；Daubechies 1988 構造了緊支撐正交小波，使分解可用濾波器組加下採樣在 O(N) 時間完成。低頻用長窗換頻率解析度，高頻用短窗換時間解析度，這正是固定窗 STFT 做不到的。

  - **Mechanism**: Mallat (1989)'s multiresolution analysis proved that any square-integrable signal can be decomposed layer by layer into a coarse-scale approximation and details at each scale; Daubechies (1988) constructed compactly supported orthogonal wavelets, making the decomposition achievable in O(N) time with filter banks plus downsampling. Low frequencies use long windows in exchange for frequency resolution, and high frequencies use short windows in exchange for time resolution, which is exactly what fixed-window STFT cannot do.

- **BME 應用**：ECG 的 QRS 波群是短促寬頻事件，ST 段是緩慢低頻漂移；小波去噪把工頻與肌電噪聲所在的細節層閾值化，同時保留 QRS 的尖銳邊緣。EEG 癲癇棘波同理，適合用 db4/sym4 在細節層偵測。

  - **BME application**: The ECG QRS complex is a brief broadband event, while the ST segment is slow low-frequency drift; wavelet denoising thresholds the detail levels where power-line and electromyographic noise reside, while preserving the sharp edges of the QRS. EEG epileptic spikes are analogous and are suited to detection in the detail levels with db4/sym4.

- **具體數字**：db4 有 4 個消失矩、支撐長度 2×4−1=7 個採樣點；對 360 Hz 的 ECG 做 5 層 DWT，最粗近似頻帶約 0–5.6 Hz，恰好涵蓋基線漂移，可單獨處理而不傷 QRS（主要能量 5–25 Hz）。

  - **Concrete numbers**: db4 has 4 vanishing moments and a support length of 2×4−1=7 samples; performing a 5-level DWT on a 360 Hz ECG, the coarsest approximation band is about 0–5.6 Hz, exactly covering baseline drift, so it can be handled separately without harming the QRS (whose main energy is 5–25 Hz).

### 模型 2：非高斯即資訊——獨立性比不相關更強（Comon 1994；Hyvärinen 2000）

- **機制 Mechanism**：Comon 1994 形式化 ICA：觀測 x = As，源 s 互相統計獨立且至多一個高斯。Hyvärinen 2000 的 FastICA 以負熵（negentropy）近似最大化非高斯性。關鍵洞見是高斯源旋轉後分佈不變、不可辨識；非高斯性（峰度、負熵）才是分離的鑰匙。

  - **Mechanism**: Comon (1994) formalized ICA: the observation is x = As, and the sources s are mutually statistically independent with at most one Gaussian. Hyvärinen (2000)'s FastICA maximizes non-Gaussianity by approximating negentropy. The key insight is that Gaussian sources are invariant in distribution under rotation and therefore unidentifiable; non-Gaussianity (kurtosis, negentropy) is the key to separation.

- **BME 應用**：EEG 眼動偽影（EOG）與心電偽影是非高斯、稀疏突發的成分；ICA 把 64 通道 EEG 分成 64 個獨立成分，剔除眨眼成分再投影回通道空間，是臨床前處理的標準步驟。

  - **BME application**: EEG eye-movement artefacts (EOG) and electrocardiographic artefacts are non-Gaussian, sparsely bursting components; ICA separates 64-channel EEG into 64 independent components, removes the blink component, and projects back into channel space, which is a standard step in clinical preprocessing.

- **具體數字**：高斯分佈峰度 κ=0；眨眼偽影的超額峰度常達 10–50，遠高於背景 EEG 的約 0–3，這個數量級差距使 FastICA 能在數十次迭代內鎖定偽影成分。

  - **Concrete numbers**: A Gaussian distribution has kurtosis κ=0; the excess kurtosis of blink artefacts often reaches 10–50, far higher than the roughly 0–3 of background EEG, and this order-of-magnitude gap allows FastICA to lock onto the artefact component within a few dozen iterations.

### 模型 3：梯度下降的穩定—速度—精度三角（Widrow 1960；Haykin 2002）

- **機制 Mechanism**：Widrow 1960 提出 LMS：w(n+1) = w(n) + μ e(n) x(n)，用瞬時誤差代替期望梯度。步長 μ 必須滿足 0 < μ < 2/λ_max 才穩定；μ 越大收斂越快，但權重在最優解附近的抖動（misadjustment）越大，穩態 MSE 越高。三者不可兼得。

  - **Mechanism**: Widrow (1960) proposed LMS: w(n+1) = w(n) + μ e(n) x(n), using the instantaneous error in place of the expected gradient. The step size μ must satisfy 0 < μ < 2/λ_max for stability; the larger μ is, the faster the convergence, but the more the weights jitter around the optimal solution (misadjustment) and the higher the steady-state MSE. The three cannot all be had at once.

- **BME 應用**：自適應噪聲消除（adaptive noise cancelling）用參考電極拾取 50/60 Hz 工頻，LMS 即時學習耦合路徑並從 ECG/EEG 中減去，適合干擾隨電極阻抗緩慢漂移的床邊監護。

  - **BME application**: Adaptive noise cancelling uses a reference electrode to pick up 50/60 Hz power-line interference, and LMS learns the coupling path in real time and subtracts it from the ECG/EEG, suiting bedside monitoring where the interference drifts slowly with electrode impedance.

- **具體數字**：若 λ_max = 2.0，則 μ 必須小於 1.0；取 μ = 0.05、濾波器長度 M = 32、輸入功率 σ_x² = 1，超額 MSE 約為 μσ_x²M/2 × J_min 量級（見詳解與 PQ1 修正），μ 加倍則收斂時間約減半、超額誤差約加倍。

  - **Concrete numbers**: If λ_max = 2.0, then μ must be smaller than 1.0; taking μ = 0.05, filter length M = 32, and input power σ_x² = 1, the excess MSE is on the order of μσ_x²M/2 × J_min (see the detailed solution and the PQ1 correction), and doubling μ roughly halves the convergence time and roughly doubles the excess error.

### 模型 4：時頻不確定性——解析度是一筆固定預算（Gabor 1946；Wigner 1932；Ville 1948）

- **機制 Mechanism**：Gabor 1946 指出時間與頻率解析度的乘積有下限 Δt·Δf ≥ 1/(4π)。STFT 用固定窗在兩者間一次定死；Wigner 1932 與 Ville 1948 的 WVD 對單一線性調頻成分達到理想聚集，卻因雙線性在多成分之間產生交叉項——解析度預算不會消失，只會換一種形式收費。

  - **Mechanism**: Gabor (1946) pointed out that the product of time and frequency resolution has a lower bound Δt·Δf ≥ 1/(4π). STFT fixes the trade-off between the two once and for all with a fixed window; the WVD of Wigner (1932) and Ville (1948) achieves ideal concentration for a single linear-frequency-modulated component, yet because it is bilinear it produces cross-terms between multiple components — the resolution budget does not disappear, it only charges in a different form.

- **BME 應用**：心音、肌電爆發、癲癇發作的頻率掃描都需要時頻圖；選 STFT 窗長就是選臨床問題：看 QRS 時序用短窗，看 alpha 節律（8–13 Hz）頻譜峰用長窗。

  - **BME application**: Heart sounds, electromyographic bursts, and the frequency sweep of epileptic seizures all require time-frequency plots; choosing the STFT window length is choosing the clinical question: use a short window to look at QRS timing, and a long window to look at the spectral peak of the alpha rhythm (8–13 Hz).

- **具體數字**：EEG 採樣 500 Hz，窗長 250 ms（125 點）給出頻率解析度約 4 Hz，足以分開 theta（4–8 Hz）與 alpha，但時間上只能定位到 ±125 ms；窗長縮到 50 ms，頻率解析度惡化到 20 Hz，alpha 峰便與 beta 糊在一起。

  - **Concrete numbers**: With EEG sampled at 500 Hz, a window length of 250 ms (125 points) gives a frequency resolution of about 4 Hz, enough to separate theta (4–8 Hz) from alpha, but in time it can only localize to ±125 ms; shortening the window to 50 ms worsens the frequency resolution to 20 Hz, and the alpha peak then blurs together with beta.

### 模型 5：稀疏性換採樣率——資訊量不等於頻寬（Candès 2006；Donoho 2006）

- **機制 Mechanism**：Candès 2006 與 Donoho 2006 證明：若訊號在某基底下 K-稀疏，且測量矩陣滿足 RIP，則只需 m ≥ C·K·log(N/K) 個隨機線性測量即可精確重建，遠少於奈奎斯特要求的 N。Shannon 1948 的採樣定理並未被推翻——它假設訊號帶限，CS 假設訊號稀疏，兩者是不同的先驗。

  - **Mechanism**: Candès (2006) and Donoho (2006) proved that if a signal is K-sparse under some basis and the measurement matrix satisfies RIP, then only m ≥ C·K·log(N/K) random linear measurements are needed for exact reconstruction, far fewer than the N required by Nyquist. Shannon (1948)'s sampling theorem has not been overturned — it assumes the signal is bandlimited, whereas CS assumes the signal is sparse; the two are different priors.

- **BME 應用**：可穿戴 EEG/ECG 的功耗大頭在無線傳輸；CS 在感測端做廉價隨機投影、只傳 m 個測量，把重建計算推到接收端，直接換電池壽命。

  - **BME application**: The bulk of the power consumption of wearable EEG/ECG lies in wireless transmission; CS performs cheap random projection at the sensing end and transmits only m measurements, pushing the reconstruction computation to the receiving end and directly trading this for battery life.

- **具體數字**：N = 1000、K = 50 時，K·log(N/K) ≈ 50×3.0 = 150（自然對數），取常數 C 約 2–4 則 m 約 300–600；宣稱「10 倍壓縮」即 m = 100 已低於理論下限，必須先驗證稀疏度假設是否成立（見 PQ2 修正）。

  - **Concrete numbers**: When N = 1000 and K = 50, K·log(N/K) ≈ 50×3.0 = 150 (natural logarithm), and taking the constant C as about 2–4 gives m of about 300–600; a claim of “10-fold compression”, i.e. m = 100, is already below the theoretical lower bound, so one must first verify whether the sparsity assumption holds (see the PQ2 correction).

```mermaid
mindmap
  root((Week 21 Advanced Signals))
    Wavelet
      DWT denoising
      CWT visualisation
    ICA
      EEG artefact removal
      Non-Gaussian sources
    Adaptive filtering
      LMS
      RLS
    Time-frequency
      STFT
      Wigner-Ville
    Compressive sensing
      Sparsity
      RIP
      OMP
```

---

## 3 個根本分歧

### 分歧 1：去噪該用自適應濾波還是小波閾值？

- **自適應派最強論證**：工頻干擾是窄帶且隨時間漂移的，LMS/RLS 有參考輸入時能追蹤耦合路徑的變化，理論上可把 60 Hz 壓到噪聲底以下，且不動其他頻段；小波閾值是批處理、非因果的，無法即時輸出給監護警報。

  - **Strongest argument of the adaptive camp**: Power-line interference is narrowband and drifts over time, and when LMS/RLS have a reference input they can track changes in the coupling path and in theory suppress 60 Hz below the noise floor without touching other frequency bands; wavelet thresholding is batch processing and non-causal, so it cannot output in real time for monitoring alarms.

- **小波派最強論證**：臨床現場往往沒有乾淨的參考通道，LMS 的參考若混入 ECG 本身會把 QRS 一起消掉（訊號抵消）；小波去噪不需參考，對寬頻肌電噪聲與基線漂移同時有效，且保留波形形態的文獻證據更充分。

  - **Strongest argument of the wavelet camp**: In clinical settings there is often no clean reference channel, and if the LMS reference is mixed with the ECG itself it will cancel the QRS as well (signal cancellation); wavelet denoising needs no reference, is simultaneously effective against broadband electromyographic noise and baseline drift, and has fuller literature evidence for preserving waveform morphology.

- **意涵 Implication**：選擇取決於系統約束而非演算法優劣——即時監護且有參考電極選 LMS，離線診斷分析且無參考選小波；混合方案（先小波去寬頻、再陷波工頻）在實務上最常見。

  - **Implication**: The choice depends on system constraints rather than on algorithmic superiority — choose LMS for real-time monitoring with a reference electrode, and wavelets for offline diagnostic analysis without a reference; hybrid schemes (first wavelets to remove broadband noise, then a notch for power-line interference) are the most common in practice.

### 分歧 2：ICA 分出的成分是「真實腦源」還是數學假象？

- **實在論最強論證**：ICA 成分的頭皮地形圖常呈現單一偶極子型態，眨眼、心電、肌電成分可被生理學解釋並重複出現；若只是數學假象，不應有如此穩定的解剖對應。

  - **Strongest argument of the realist view**: The scalp topographies of ICA components often show a single-dipole pattern, and blink, electrocardiographic, and electromyographic components can be explained physiologically and recur repeatedly; if they were merely mathematical artefacts, they should not have such stable anatomical correspondence.

- **工具論最強論證**：ICA 假設瞬時線性混合與統計獨立，腦內源是分散式、相關且經容積傳導混合的，假設先天不成立；成分數等於通道數是人為設定，不同演算法（FastICA、Infomax）給出的成分並不完全一致，排序與正負號亦不可辨識。

  - **Strongest argument of the instrumentalist view**: ICA assumes instantaneous linear mixing and statistical independence, whereas sources inside the brain are distributed, correlated, and mixed by volume conduction, so the assumptions do not hold from the outset; the number of components equalling the number of channels is an artificial setting, different algorithms (FastICA, Infomax) do not give completely identical components, and ordering and sign are likewise unidentifiable.

- **意涵 Implication**：把 ICA 當偽影移除工具時證據很強；把成分直接宣稱為某腦區活動時必須附加偶極子擬合與跨被試一致性驗證，考試與論文中混淆這兩種主張是最常見的錯誤。

  - **Implication**: The evidence is strong when ICA is used as an artefact-removal tool; when a component is directly claimed to be activity of a particular brain region, dipole fitting and cross-subject consistency validation must be added, and confusing these two kinds of claim in examinations and papers is the most common error.

### 分歧 3：壓縮感知在臨床感測上是真突破還是紙上壓縮？

- **支持派最強論證**：生理訊號在小波域確實近似稀疏，隨機投影在類比前端即可完成，傳輸量與功耗按 m/N 線性下降；對植入式與可穿戴裝置，這是電池壽命的數量級差異。

  - **Strongest argument of the supporting camp**: Physiological signals are indeed approximately sparse in the wavelet domain, random projection can be completed at the analogue front end, and transmission volume and power consumption fall linearly with m/N; for implantable and wearable devices, this is an order-of-magnitude difference in battery life.

- **懷疑派最強論證**：真實 EEG 的稀疏度隨狀態劇烈變化（發作期 K 暴增），RIP 保證是最壞情況界、常數不小，臨床要求的重建誤差（診斷級）遠嚴於論文的相對誤差；且感測端省下的功耗可能被重建端與校準成本吃回去。

  - **Strongest argument of the sceptical camp**: The sparsity of real EEG changes drastically with state (K surges during seizures), the RIP guarantee is a worst-case bound with a non-trivial constant, the reconstruction error required clinically (diagnostic grade) is far stricter than the relative error in papers, and the power saved at the sensing end may be eaten back by reconstruction-end and calibration costs.

- **意涵 Implication**：CS 的成敗不在公式而在稀疏度假設的臨床驗證——設計時必須報告最壞情況 K、重建失敗率與診斷指標（如 QRS 偵測靈敏度）而非只報平均壓縮比。

  - **Implication**: The success or failure of CS lies not in the formula but in clinical validation of the sparsity assumption — in design one must report the worst-case K, the reconstruction failure rate, and diagnostic indices (such as QRS detection sensitivity) rather than only the average compression ratio.

```mermaid
flowchart TD
  A[Clinical signal problem] --> B{Reference channel available}
  B -->|Yes| C[LMS or RLS adaptive cancelling]
  B -->|No| D[Wavelet threshold denoising]
  C --> E[Real-time output]
  D --> F[Offline diagnostic analysis]
  A --> G{Sparse in some basis}
  G -->|Yes and verified| H[Compressive sensing]
  G -->|Uncertain| I[Nyquist sampling]
```

---

## 10 個深度問題

1. DWT 為何能用 O(N) 完成而 CWT 是冗餘的？下採樣丟掉的資訊去哪了，為何仍可完美重建？

   Why can the DWT be completed in O(N) while the CWT is redundant? Where does the information discarded by downsampling go, and why can perfect reconstruction still be achieved?

2. ICA 為何要求至多一個高斯源？若兩個源都是高斯，混合矩陣為何原則上不可辨識？

   Why does ICA require at most one Gaussian source? If two sources are both Gaussian, why is the mixing matrix unidentifiable in principle?

3. LMS 穩定條件 0 < μ < 2/λ_max 中的 λ_max 物理意義是什麼？特徵值擴散大時為何收斂慢且難調 μ？

   What is the physical meaning of λ_max in the LMS stability condition 0 < μ < 2/λ_max? When the eigenvalue spread is large, why is convergence slow and μ hard to tune?

4. WVD 交叉項出現在時頻平面的什麼位置？它為何既是缺陷、又在某些應用中被當作特徵？

   Where in the time-frequency plane does the WVD cross-term appear? Why is it both a defect and, in some applications, treated as a feature?

5. STFT 窗長如何同時決定時間與頻率解析度？給定 EEG alpha 節律與棘波，窗長該如何取捨並量化？

   How does the STFT window length simultaneously determine time and frequency resolution? Given the EEG alpha rhythm and spikes, how should the window length be traded off and quantified?

6. RIP 與「測量矩陣與稀疏基底不相干」是什麼關係？為何隨機高斯矩陣以高概率滿足 RIP？

   What is the relationship between RIP and “the measurement matrix being incoherent with the sparsity basis”? Why does a random Gaussian matrix satisfy RIP with high probability?

7. db4 的 4 個消失矩對 ECG 去噪意味著什麼？消失矩越多越好嗎，代價是什麼？

   What do the 4 vanishing moments of db4 mean for ECG denoising? Are more vanishing moments always better, and what is the cost?

8. RLS 收斂約需 M 次迭代而 LMS 需 100–1000M 次，代價體現在哪裡？遺忘因子 λ 如何改變這個交換？

   RLS convergence requires about M iterations whereas LMS requires 100–1000M; where is the cost reflected? How does the forgetting factor λ change this exchange?

9. 壓縮感知宣稱突破奈奎斯特，與 Shannon 1948 採樣定理矛盾嗎？兩者的先驗假設差在哪？

   Compressive sensing claims to break through Nyquist; does this contradict Shannon (1948)'s sampling theorem? Where do the prior assumptions of the two differ?

10. 一個 64 通道、500 Hz、10 分鐘的 EEG 原始數據有多大？若 CS 壓縮 20 倍，m 的設定要檢查哪些假設才不算自欺？

   How large is the raw data from a 64-channel, 500 Hz, 10-minute EEG? If CS compresses it 20-fold, which assumptions must be checked in setting m for it not to count as self-deception?

---

## Deep Dive 1：小波多解析度與消失矩 Wavelet Multiresolution

小波分解的核心是濾波器組：訊號同時通過低通與高通濾波器，各下採樣一半，得到近似 A1 與細節 D1；再對 A1 重複，得到 A2、D2……Mallat 1989 證明這棵樹完整且可逆：下採樣看似丟掉一半樣本，但低通與高通兩路合計樣本數不變，且正交小波保證能量守恆。CWT 不下採樣、尺度連續，係數高度冗餘，適合畫時頻圖看結構，卻不適合壓縮與去噪的閾值操作。

The core of wavelet decomposition is the filter bank: the signal passes simultaneously through low-pass and high-pass filters, each downsampled by half, giving the approximation A1 and the detail D1; repeating this on A1 gives A2, D2, and so on. Mallat (1989) proved that this tree is complete and invertible: downsampling appears to discard half the samples, but the low-pass and high-pass paths together keep the total number of samples unchanged, and orthogonal wavelets guarantee energy conservation. The CWT does not downsample and its scale is continuous, so its coefficients are highly redundant, suiting it to drawing time-frequency plots to see structure, but not to the thresholding operations of compression and denoising.

消失矩決定小波「看不見」多光滑的趨勢：db4 有 4 個消失矩，意味著它與 0–3 階多項式正交，訊號的平滑段在細節層幾乎不產生係數，只有突變（QRS、棘波、噪聲尖峰）才留下大係數——這正是閾值去噪能分開訊號與噪聲的原因。代價是支撐變長（db8 支撐 15 點），時間定位變差、邊界效應變大。

Vanishing moments determine how smooth a trend the wavelet “cannot see”: db4 has 4 vanishing moments, meaning it is orthogonal to polynomials of degree 0–3, so smooth segments of the signal produce almost no coefficients in the detail levels, and only abrupt changes (QRS, spikes, noise peaks) leave large coefficients — this is exactly why threshold denoising can separate signal from noise. The cost is a longer support (db8 has support of 15 points), worse time localization, and larger boundary effects.

小波係數的定義與能量守恆（正交小波）如下，其中 ψ 為母小波、a 為尺度、b 為平移、c_jk 為第 j 層第 k 個細節係數：

The definition of the wavelet coefficients and energy conservation (for orthogonal wavelets) are as follows, where ψ is the mother wavelet, a is the scale, b is the translation, and c_jk is the k-th detail coefficient at level j:

$$W(a,b) = \frac{1}{\sqrt{a}} \int_{-\infty}^{\infty} x(t)\, \psi^{*}\!\left(\frac{t-b}{a}\right) dt, \qquad \|x\|^2 = \sum_k |a_{Jk}|^2 + \sum_{j=1}^{J}\sum_k |d_{jk}|^2$$

**數值例**：ECG 採樣 360 Hz、長度 3600 點（10 秒）。5 層 DWT 後係數總數仍為 3600；若閾值化後只保留最大的 180 個係數（5%），因能量集中，通常可保留 99% 以上能量——這就是小波壓縮的定量基礎，也是 CS 稀疏假設的來源。

**Numerical example**: An ECG sampled at 360 Hz with length 3600 points (10 seconds). After a 5-level DWT the total number of coefficients is still 3600; if after thresholding only the largest 180 coefficients (5%) are retained, because the energy is concentrated, usually more than 99% of the energy can be retained — this is the quantitative basis of wavelet compression and also the source of the CS sparsity assumption.

**真實案例**：MIT-BIH 心律不整資料庫的經典去噪流程以 db4/sym4 做 5–6 層分解、對細節層用通用閾值，QRS 偵測靈敏度在加噪測試中明顯優於固定陷波，因為陷波會在 QRS 附近振鈴（ringing）而小波閾值不會。

**Real case**: The classic denoising pipeline for the MIT-BIH arrhythmia database uses db4/sym4 with 5–6 levels of decomposition and a universal threshold on the detail levels, and QRS detection sensitivity in noise-added tests is clearly better than a fixed notch, because a notch rings near the QRS whereas wavelet thresholding does not.

```mermaid
flowchart LR
  X[ECG input] --> L1[Lowpass and downsample]
  X --> H1[Highpass and downsample]
  H1 --> D1[Detail D1]
  L1 --> L2[Lowpass and downsample]
  L1 --> H2[Highpass and downsample]
  H2 --> D2[Detail D2]
  L2 --> A2[Approximation A2]
```

## Deep Dive 2：ICA 與非高斯性 ICA and Non-Gaussianity

ICA 模型 x = As 中，x 是觀測向量、A 是混合矩陣（其行或列如何解讀取決於約定：以 x_i = Σ_j A_ij s_j 寫時，A 的第 j 列是第 j 個源在各觀測通道的投影圖樣，即頭皮地形圖）、s 是獨立源。求解分兩步：先白化（whitening，用 PCA 使協方差為單位矩陣），再尋找正交旋轉使各成分非高斯性最大。PCA 只做到不相關——不相關是二階性質，高斯世界裡足夠，非高斯世界裡遠遠不夠。

In the ICA model x = As, x is the observation vector, A is the mixing matrix (how its rows or columns are interpreted depends on convention: when written as x_i = Σ_j A_ij s_j, the j-th column of A is the projection pattern of the j-th source onto the observation channels, i.e. the scalp topography), and s is the independent sources. Solving proceeds in two steps: first whitening (using PCA to make the covariance the identity matrix), then finding an orthogonal rotation that maximizes the non-Gaussianity of each component. PCA only achieves uncorrelatedness — uncorrelatedness is a second-order property, sufficient in a Gaussian world but far from sufficient in a non-Gaussian world.

峰度是最初的非高斯性度量，定義與高斯基準如下，其中 κ 為超額峰度、m4 為四階中心矩、σ² 為方差：

Kurtosis is the original measure of non-Gaussianity, with its definition and Gaussian baseline as follows, where κ is the excess kurtosis, m4 is the fourth central moment, and σ² is the variance:

$$\kappa = \frac{E[(x-\bar{x})^4]}{\sigma^4} - 3, \qquad \kappa_{\text{Gaussian}} = 0$$

**數值例**：眨眼偽影在前額通道呈稀疏大尖峰，κ 可達 20 以上；背景 alpha 節律近似正弦，κ 約為 −1.5（亞高斯）。FastICA 對超高斯與亞高斯成分用不同的非線性函數，正是為了同時抓這兩類源。Hyvärinen 2000 指出峰度對離群值敏感，實務上改用負熵近似（如 log cosh）更穩健。

**Numerical example**: Blink artefacts present as sparse large spikes in frontal channels, with κ reaching above 20; the background alpha rhythm approximates a sinusoid, with κ about −1.5 (sub-Gaussian). FastICA uses different nonlinear functions for super-Gaussian and sub-Gaussian components precisely in order to capture both kinds of source at the same time. Hyvärinen (2000) pointed out that kurtosis is sensitive to outliers, and in practice using a negentropy approximation (such as log cosh) is more robust.

**真實案例**：EEG 前處理中，ICA 剔除眨眼成分後，前額通道的偽影幅度可下降一個數量級，而保留的 alpha 功率幾乎不變；若改用 PCA 剔除最大方差方向，往往同時削掉額葉腦活動，因為眨眼與腦源在方差方向上並不分離。

**Real case**: In EEG preprocessing, after ICA removes the blink component, the artefact amplitude in frontal channels can fall by an order of magnitude while the retained alpha power is almost unchanged; if instead PCA is used to remove the largest-variance direction, frontal brain activity is often cut away at the same time, because blinks and brain sources are not separated along variance directions.

```mermaid
sequenceDiagram
  participant EEG as EEG channels
  participant W as Whitening PCA
  participant F as FastICA rotation
  participant R as Artefact rejection
  EEG->>W: 64 channel recording
  W->>F: White data unit covariance
  F->>R: Independent components
  R->>EEG: Clean signal projected back
```

## Deep Dive 3：LMS 與 RLS 自適應濾波 Adaptive Filtering

自適應噪聲消除的結構是：主輸入 d(n) = s(n) + n0(n)（訊號加工頻），參考輸入 x(n) 只含與 n0 相關的工頻，濾波器輸出 y(n) 估計 n0，誤差 e(n) = d(n) − y(n) 即去噪結果，同時驅動權重更新。LMS 用瞬時梯度近似最陡下降，RLS 則精確求解加權最小二乘並遞迴更新逆自相關矩陣。

The structure of adaptive noise cancelling is: the primary input d(n) = s(n) + n0(n) (signal plus power-line interference), the reference input x(n) contains only power-line interference correlated with n0, the filter output y(n) estimates n0, and the error e(n) = d(n) − y(n) is the denoised result and simultaneously drives the weight update. LMS uses the instantaneous gradient to approximate steepest descent, whereas RLS exactly solves the weighted least-squares problem and recursively updates the inverse autocorrelation matrix.

LMS 更新與穩定條件如下，其中 w 為權重向量、e 為誤差、x 為參考輸入向量、μ 為步長、λ_max 為自相關矩陣 R = E[xx^T] 的最大特徵值：

The LMS update and stability condition are as follows, where w is the weight vector, e is the error, x is the reference input vector, μ is the step size, and λ_max is the largest eigenvalue of the autocorrelation matrix R = E[xx^T]:

$$w(n+1) = w(n) + \mu\, e(n)\, x(n), \qquad 0 < \mu < \frac{2}{\lambda_{\max}}$$

**數值例**：λ = [0.1, 0.5, 1.0, 2.0] 時 λ_max = 2.0，μ 上限為 1.0；但實務取 μ 接近上限會使權重抖動劇烈，通常取上限的 1/10 到 1/50。特徵值擴散 λ_max/λ_min = 20，意味著最慢模式的收斂時間常數約為最快模式的 20 倍，這是 LMS 在有色輸入（工頻是極端有色）上收斂慢的根本原因；RLS 用逆矩陣白化了輸入，故約 M 次迭代即收斂，代價是每步 O(M²) 運算與數值穩定性風險。

**Numerical example**: When λ = [0.1, 0.5, 1.0, 2.0], λ_max = 2.0 and the upper limit for μ is 1.0; but in practice taking μ close to the limit makes the weights jitter violently, so usually 1/10 to 1/50 of the limit is taken. The eigenvalue spread λ_max/λ_min = 20 means that the convergence time constant of the slowest mode is about 20 times that of the fastest mode, which is the fundamental reason LMS converges slowly on coloured inputs (power-line interference is extremely coloured); RLS whitens the input with the inverse matrix, so it converges in about M iterations, at the cost of O(M²) computation per step and numerical-stability risk.

**真實案例**：胎兒 ECG 提取中，母體 ECG 是強干擾，胸部參考電極提供母體心電參考，LMS/RLS 自適應抵消後才能看見幅度小一個數量級的胎兒 QRS；此場景參考與干擾高度相關、與目標訊號近乎不相關，正是自適應抵消的理想條件。

**Real case**: In fetal ECG extraction, the maternal ECG is strong interference, a chest reference electrode provides a maternal electrocardiographic reference, and only after LMS/RLS adaptive cancellation can the fetal QRS, an order of magnitude smaller in amplitude, be seen; in this scenario the reference is highly correlated with the interference and nearly uncorrelated with the target signal, which is exactly the ideal condition for adaptive cancellation.

```mermaid
stateDiagram-v2
  [*] --> InitialiseWeights
  InitialiseWeights --> ComputeOutput
  ComputeOutput --> ComputeError
  ComputeError --> UpdateWeights
  UpdateWeights --> ComputeOutput
  ComputeError --> Converged
  Converged --> [*]
```

## Deep Dive 4：STFT 與 WVD 時頻分析 Time-Frequency Analysis

STFT 把訊號切成重疊窗段逐段做 FFT，窗長一次定死時間—頻率解析度的交換；WVD 是雙線性分佈，對單成分線性調頻訊號能量沿瞬時頻率軌跡理想聚集，但兩個成分 x1、x2 的 WVD 包含交叉項 2Re{W_{x1,x2}}，位置在兩成分時頻中心的中點、且振盪正負交替。平滑偽 WVD（smoothed pseudo-WVD）用時頻平滑壓交叉項，代價是解析度下降——又回到預算守恆。

STFT cuts the signal into overlapping windowed segments and performs an FFT on each segment, with the window length fixing the time–frequency resolution trade-off once and for all; the WVD is a bilinear distribution, and for a single-component linear-frequency-modulated signal the energy concentrates ideally along the instantaneous-frequency trajectory, but the WVD of two components x1 and x2 contains the cross-term 2Re{W_{x1,x2}}, located at the midpoint of the two components' time-frequency centres and oscillating with alternating sign. The smoothed pseudo-WVD uses time-frequency smoothing to suppress cross-terms, at the cost of reduced resolution — returning again to conservation of the budget.

STFT 與不確定性下限如下，其中 w 為窗函數、X(τ,f) 為時間 τ、頻率 f 處的係數、Δt 與 Δf 為時間與頻率解析度（均方根意義）：

The STFT and the uncertainty lower bound are as follows, where w is the window function, X(τ,f) is the coefficient at time τ and frequency f, and Δt and Δf are the time and frequency resolutions (in the root-mean-square sense):

$$X(\tau, f) = \int_{-\infty}^{\infty} x(t)\, w(t-\tau)\, e^{-j2\pi f t}\, dt, \qquad \Delta t \cdot \Delta f \geq \frac{1}{4\pi}$$

**數值例**：窗長 1 秒的 STFT 頻率解析度約 1 Hz，能分辨 10 Hz alpha 與 12 Hz 峰，但癲癇棘波（約 70 ms）會被抹成 1 秒寬的糊斑；窗長 100 ms 則頻率解析度約 10 Hz，棘波定位準確但 alpha 與 beta 無法分開。同一份 EEG 兩種問題要用兩種窗長，沒有免費午餐。

**Numerical example**: An STFT with a window length of 1 second has frequency resolution of about 1 Hz and can distinguish 10 Hz alpha from a 12 Hz peak, but an epileptic spike (about 70 ms) will be smeared into a 1-second-wide blur; a window length of 100 ms gives frequency resolution of about 10 Hz, with accurate spike localization but no separation of alpha from beta. The same EEG requires two window lengths for two kinds of question; there is no free lunch.

**真實案例**：心音 S1/S2 與雜音的時頻分析中，WVD 交叉項曾被誤讀為額外心音成分；現代做法以重排譜圖（reassigned spectrogram）或同步壓縮（synchrosqueezing）在保留聚集性的同時避免交叉項，是本週工具的直接延伸。

**Real case**: In time-frequency analysis of heart sounds S1/S2 and murmurs, WVD cross-terms were once misread as extra heart-sound components; modern practice uses the reassigned spectrogram or synchrosqueezing to avoid cross-terms while preserving concentration, which is a direct extension of this week's tools.

```mermaid
graph TD
  A[Nonstationary signal] --> B[STFT fixed window]
  A --> C[Wigner-Ville bilinear]
  A --> D[Wavelet variable window]
  B --> E[Tradeoff fixed once]
  C --> F[Sharp but cross-terms]
  D --> G[Scale dependent tradeoff]
```

## Deep Dive 5：壓縮感知與 RIP Compressive Sensing

CS 的流程是：訊號 x 在基底 Ψ 下稀疏（x = Ψs，s 只有 K 個大係數），感測端用測量矩陣 Φ 做 m 次隨機投影 y = Φx，接收端以 ℓ1 最小化或 OMP 貪婪演算法重建。RIP 保證 Φ 不會把兩個不同的 K-稀疏訊號映到同一個 y——即稀疏向量長度近似保持，資訊不丟失。

The CS pipeline is: the signal x is sparse under a basis Ψ (x = Ψs, with s having only K large coefficients), the sensing end uses a measurement matrix Φ to make m random projections y = Φx, and the receiving end reconstructs with ℓ1 minimization or the OMP greedy algorithm. RIP guarantees that Φ will not map two different K-sparse signals to the same y — that is, the lengths of sparse vectors are approximately preserved and information is not lost.

RIP 與測量數下限如下，其中 δ_K 為 RIP 常數（越小越好，通常要求 δ_{2K} < √2 − 1 ≈ 0.414 一類條件）、C 為與成功概率相關的常數：

RIP and the lower bound on the number of measurements are as follows, where δ_K is the RIP constant (the smaller the better; conditions such as δ_{2K} < √2 − 1 ≈ 0.414 are usually required) and C is a constant related to the success probability:

$$(1-\delta_K)\|s\|_2^2 \leq \|\Phi\Psi s\|_2^2 \leq (1+\delta_K)\|s\|_2^2, \qquad m \geq C\, K \log\!\left(\frac{N}{K}\right)$$

**數值例**：N = 1000、K = 50，K·ln(N/K) = 50×ln20 ≈ 50×3.00 = 150。即使取樂觀的 C = 1，m 也至少約 150；取實務 C = 2–4 則 m = 300–600。原答案鍵寫「m ≈ 1150（但實際 m = 50）」是自相矛盾的：1150 已超過 N 本身，50 又遠低於下限，兩者都不能成立。正確結論是：在 K = 50 的假設下，10 倍壓縮（m = 100）不被理論支持，必須降低壓縮比或證明 K 更小。

**Numerical example**: With N = 1000 and K = 50, K·ln(N/K) = 50×ln20 ≈ 50×3.00 = 150. Even taking an optimistic C = 1, m is at least about 150; taking a practical C = 2–4 gives m = 300–600. The original answer key's statement “m ≈ 1150 (but the actual m = 50)” is self-contradictory: 1150 already exceeds N itself, and 50 is far below the lower bound, so neither can hold. The correct conclusion is that under the assumption K = 50, 10-fold compression (m = 100) is not supported by theory, and one must reduce the compression ratio or prove that K is smaller.

**真實案例**：CS-MRI 是 CS 最成功的臨床落地——MR 影像在小波域稀疏、傅里葉採樣天然不相干，掃描時間可縮短數倍且已進入商用序列；相對地 CS-EEG 的稀疏度隨腦狀態變化大，落地明顯較慢，這個對照正說明先驗驗證比演算法本身更關鍵。

**Real case**: CS-MRI is the most successful clinical deployment of CS — MR images are sparse in the wavelet domain and Fourier sampling is naturally incoherent, so scan time can be shortened several-fold and it has entered commercial sequences; by contrast, the sparsity of CS-EEG varies greatly with brain state and its deployment has been clearly slower, and this contrast shows exactly that prior validation matters more than the algorithm itself.

```mermaid
classDiagram
  class Signal {
    length N
    sparsity K
  }
  class MeasurementMatrix {
    rows m
    RIP constant
  }
  class Reconstruction {
    OMP iterations K
    L1 minimisation
  }
  Signal --> MeasurementMatrix : projected
  MeasurementMatrix --> Reconstruction : measurements y
```

---

## Part I：選擇題 Multiple Choice（10 × 3 分 = 30 分）

**Q1.** 離散小波變換 DWT 把訊號分解為：
- (A) 只有頻帶（像 FFT）　(B) 時頻瓦片（多尺度近似＋細節）　(C) 時域樣本　(D) 統計矩　(E) 主成分

**Q1.** The discrete wavelet transform (DWT) decomposes a signal into: (A) frequency bands only (like the FFT) (B) time-frequency tiles (multiscale approximations plus details) (C) time-domain samples (D) statistical moments (E) principal components

**Q2.** ICA 模型 x = As 中，矩陣 A 的行（列約定見 Deep Dive 2）代表：
- (A) 獨立源　(B) 混合係數　(C) 解混係數　(D) 主成分　(E) 小波係數

**Q2.** In the ICA model x = As, the rows of matrix A (for the column convention see Deep Dive 2) represent: (A) independent sources (B) mixing coefficients (C) unmixing coefficients (D) principal components (E) wavelet coefficients

**Q3.** LMS 自適應濾波中步長 μ 必須滿足：
- (A) μ > 2/λ_max　(B) 0 < μ < 2/λ_max　(C) μ = λ_max/2　(D) μ = 0　(E) 任意正數

**Q3.** In LMS adaptive filtering the step size μ must satisfy: (A) μ > 2/λ_max (B) 0 < μ < 2/λ_max (C) μ = λ_max/2 (D) μ = 0 (E) any positive number

**Q4.** 維格納—威爾分佈 WVD 時頻解析度極佳，但受何者困擾：
- (A) 低頻偽影　(B) 交叉項干擾　(C) 相位失真　(D) 吉布斯現象　(E) 混疊

**Q4.** The Wigner-Ville distribution (WVD) has excellent time-frequency resolution, but is plagued by what: (A) low-frequency artefacts (B) cross-term interference (C) phase distortion (D) the Gibbs phenomenon (E) aliasing

**Q5.** 壓縮感知要求訊號：
- (A) 以奈奎斯特率採樣　(B) 在某基底下稀疏　(C) 高斯分佈　(D) 平穩　(E) 週期

**Q5.** Compressive sensing requires the signal to be: (A) sampled at the Nyquist rate (B) sparse under some basis (C) Gaussian distributed (D) stationary (E) periodic

**Q6.** Daubechies 小波 db4 具有：
- (A) 2 個消失矩、支撐 3　(B) 4 個消失矩、支撐 7　(C) 8 個消失矩、支撐 15　(D) 1 個消失矩、支撐 1　(E) 16 個消失矩、支撐 31

**Q6.** The Daubechies wavelet db4 has: (A) 2 vanishing moments, support 3 (B) 4 vanishing moments, support 7 (C) 8 vanishing moments, support 15 (D) 1 vanishing moment, support 1 (E) 16 vanishing moments, support 31

**Q7.** ICA 中峰度度量的是：
- (A) 均值　(B) 方差　(C) 非高斯性　(D) 頻率成分　(E) 譜熵

**Q7.** In ICA, kurtosis measures: (A) the mean (B) the variance (C) non-Gaussianity (D) frequency components (E) spectral entropy

**Q8.** 訊號頻率成分為 0–50 Hz，奈奎斯特採樣率為：
- (A) 50 Hz　(B) 100 Hz　(C) 200 Hz　(D) 25 Hz　(E) 500 Hz

**Q8.** A signal has frequency components of 0–50 Hz; the Nyquist sampling rate is: (A) 50 Hz (B) 100 Hz (C) 200 Hz (D) 25 Hz (E) 500 Hz

**Q9.** 短時傅里葉變換 STFT 的根本取捨在於：
- (A) 時間與頻率解析度　(B) 幅度與相位　(C) 訊號與噪聲　(D) 線性與非線性處理　(E) 實部與虛部

**Q9.** The fundamental trade-off of the short-time Fourier transform (STFT) lies in: (A) time and frequency resolution (B) amplitude and phase (C) signal and noise (D) linear and nonlinear processing (E) real and imaginary parts

**Q10.** RLS 的收斂迭代次數約為：
- (A) 100–1000 倍濾波器長度　(B) 約 1 倍濾波器長度　(C) 10 倍濾波器長度　(D) 濾波器長度平方　(E) 不收斂

**Q10.** The number of iterations for RLS to converge is about: (A) 100–1000 times the filter length (B) about 1 times the filter length (C) 10 times the filter length (D) the square of the filter length (E) it does not converge

### 選擇題答案鍵 MCQ Answer Key

| Q | 答案 | 說明 |
|---|---|---|
| 1 | **B** | DWT 產生多尺度近似（低頻）與細節（高頻）係數 |
| 2 | **B** | A 為混合係數，描述源如何組合成觀測；解混矩陣是其逆 W ≈ A⁻¹ |
| 3 | **B** | LMS 穩定性要求 0 < μ < 2/λ_max |
| 4 | **B** | 多成分之間在 WVD 中出現交叉項 |
| 5 | **B** | CS 要求訊號在某表示基底下稀疏 |
| 6 | **B** | dbN 有 N 個消失矩、支撐長度 2N−1，db4 即 4 與 7 |
| 7 | **C** | 峰度度量與高斯分佈的偏離（高斯 κ = 0） |
| 8 | **B** | f_s ≥ 2f_max = 2×50 = 100 Hz（實務上還需抗混疊濾波餘量） |
| 9 | **A** | 不確定性原理：時間與頻率解析度不可同時完美 |
| 10 | **B** | RLS 約 M 次迭代收斂；LMS 需 100–1000M 次量級 |

---

## Part II：短答題 Short Answer（5 × 6 分 = 30 分）

**SQ1.** 說明 DWT 與 CWT 的差別，各在何時使用？

**SQ1.** Explain the difference between DWT and CWT, and when each is used.

**SQ2.** 雞尾酒會問題（分離多個聲音）中，ICA 為何比 PCA 好？

**SQ2.** In the cocktail party problem (separating multiple voices), why is ICA better than PCA?

**SQ3.** 推導 LMS 穩定條件 0 < μ < 2/λ_max。

**SQ3.** Derive the LMS stability condition 0 < μ < 2/λ_max.

**SQ4.** 說明壓縮感知中限制等距性質 RIP 的意義與其對重建的重要性。

**SQ4.** Explain the meaning of the restricted isometry property (RIP) in compressive sensing and its importance for reconstruction.

**SQ5.** 64 通道 EEG 以 500 Hz 採樣 10 分鐘，計算數據量（MB）；若以 CS 壓縮 20 倍，每通道需多少測量？

**SQ5.** A 64-channel EEG is sampled at 500 Hz for 10 minutes; calculate the data volume (MB). If CS compresses it 20-fold, how many measurements are needed per channel?

### 短答題參考答案（修正版）

**SQ1**：DWT 用二進尺度加下採樣，係數總數等於 N、運算 O(N)，適合去噪與壓縮；CWT 用連續尺度不下採樣，係數冗餘、運算約 O(N²) 量級（或以 FFT 加速），適合時頻視覺化與特徵定位。判準：要「處理」訊號選 DWT，要「看清」結構選 CWT。

**SQ1**: The DWT uses dyadic scales plus downsampling, the total number of coefficients equals N and the computation is O(N), suiting denoising and compression; the CWT uses continuous scales without downsampling, its coefficients are redundant and the computation is on the order of O(N²) (or accelerated with the FFT), suiting time-frequency visualisation and feature localization. The criterion is: choose the DWT to “process” a signal, and the CWT to “see clearly” its structure.

**SQ2**：PCA 只找不相關方向（二階統計），旋轉後的高斯分量不可辨識；ICA 最大化統計獨立性（非高斯性），物理上不同的源（不同說話者、眨眼、心電）正是非高斯且近似獨立的，故 ICA 能分離而 PCA 只能去相關。

**SQ2**: PCA only finds uncorrelated directions (second-order statistics), and rotated Gaussian components are unidentifiable; ICA maximizes statistical independence (non-Gaussianity), and physically distinct sources (different speakers, blinks, electrocardiogram) are precisely non-Gaussian and approximately independent, so ICA can separate them whereas PCA can only decorrelate.

**SQ3**：見詳解 3 的完整推導。原答案鍵的式子把均值收斂與均方收斂混為一談：權重誤差均值的遞迴是 E[v(n+1)] = (I − μR)E[v(n)]，在 R 的特徵基底下每個模式乘上 (1 − μλ_i)，要求 |1 − μλ_i| < 1 對所有 i 成立，得 0 < μ < 2/λ_max。均方（MSE）收斂的條件更嚴，涉及四階矩。

**SQ3**: See the full derivation in Detailed Solution 3. The formula in the original answer key conflated mean convergence with mean-square convergence: the recursion for the mean of the weight error is E[v(n+1)] = (I − μR)E[v(n)], and in the eigenbasis of R each mode is multiplied by (1 − μλ_i); requiring |1 − μλ_i| < 1 for all i gives 0 < μ < 2/λ_max. The condition for mean-square (MSE) convergence is stricter and involves fourth-order moments.

**SQ4**：RIP：對所有 K-稀疏向量 s，(1−δ)||s||² ≤ ||ΦΨs||² ≤ (1+δ)||s||²。它的意義是測量近似保持稀疏訊號的長度與距離，因此兩個不同稀疏訊號不會映到同一組測量，重建唯一且對噪聲穩定（誤差有界）。

**SQ4**: RIP: for all K-sparse vectors s, (1−δ)||s||² ≤ ||ΦΨs||² ≤ (1+δ)||s||². Its meaning is that the measurements approximately preserve the lengths and distances of sparse signals, so two different sparse signals will not map to the same set of measurements, and reconstruction is unique and stable to noise (with bounded error).

**SQ5（修正）**：樣本數 = 64 通道 × 500 Hz × 600 秒 = 19,200,000 樣本；每樣本 16 bit = 2 byte，數據量 = 38,400,000 byte ≈ 38.4 MB（約 36.6 MiB）。原答案鍵寫「500×60×128×16 bit = 9.2 MB/分鐘」同時錯了通道數（128 而非 64）與時間（1 分鐘而非 10 分鐘），且未換算 bit 與 byte。CS 壓縮 20 倍：每秒每通道 N = 500，m = 500/20 = 25 個測量/秒/通道——但這只是算術，是否可行取決於稀疏度 K：需 m ≥ C·K·ln(N/K)，m = 25 只支持 K 約 3–5 的極稀疏訊號，一般 EEG 達不到，必須在答卷上指出這個檢查。

**SQ5 (corrected)**: The number of samples = 64 channels × 500 Hz × 600 seconds = 19,200,000 samples; each sample is 16 bit = 2 byte, so the data volume = 38,400,000 byte ≈ 38.4 MB (about 36.6 MiB). The original answer key's “500×60×128×16 bit = 9.2 MB/minute” got both the channel count wrong (128 rather than 64) and the time wrong (1 minute rather than 10 minutes), and did not convert between bit and byte. With CS compression of 20-fold: per second per channel N = 500 and m = 500/20 = 25 measurements/second/channel — but this is only arithmetic; whether it is feasible depends on the sparsity K: m ≥ C·K·ln(N/K) is required, and m = 25 supports only an extremely sparse signal with K of about 3–5, which ordinary EEG cannot achieve, and this check must be pointed out in the answer.

---

## Part III：問題求解 Problem-Solving（2 × 20 分 = 40 分）

**PQ1.** [20 分] **LMS 自適應濾波器設計**：為 ECG 去除 60 Hz 工頻噪聲。

**PQ1.** [20 points] **LMS adaptive filter design**: removing 60 Hz power-line noise from an ECG.

(a) 自相關矩陣 R 特徵值 λ = [0.1, 0.5, 1.0, 2.0]，μ 上限為何？

(a) The autocorrelation matrix R has eigenvalues λ = [0.1, 0.5, 1.0, 2.0]; what is the upper limit for μ?

(b) μ = 0.05、濾波器長度 M = 32，估計穩態 MSE。

(b) With μ = 0.05 and filter length M = 32, estimate the steady-state MSE.

(c) 增大 μ 如何影響 (i) 收斂速度、(ii) 穩態誤差？

(c) How does increasing μ affect (i) convergence speed and (ii) steady-state error?

(d) 改用小波去噪的替代方案：選哪個小波、為什麼？

(d) An alternative scheme using wavelet denoising: which wavelet should be chosen, and why?

(e) 模擬並比較 LMS 與固定 FIR 濾波器的 SNR 改善。

(e) Simulate and compare the SNR improvement of LMS and a fixed FIR filter.

**PQ2.** [20 分] **EEG 壓縮感知**：128 通道、1000 Hz 系統欲以 CS 壓縮 10 倍降低無線傳輸功耗。

**PQ2.** [20 points] **EEG compressive sensing**: a 128-channel, 1000 Hz system wishes to use CS compression of 10-fold to reduce wireless transmission power consumption.

(a) 1000 Hz × 128 通道 × 16 bit 的數據率？

(a) What is the data rate for 1000 Hz × 128 channels × 16 bit?

(b) 壓縮 10 倍後的目標數據率？

(b) What is the target data rate after 10-fold compression?

(c) EEG 在小波域 K = 50 個非零係數/通道，每通道需多少測量 m？

(c) The EEG has K = 50 non-zero coefficients per channel in the wavelet domain; how many measurements m are needed per channel?

(d) 設計測量矩陣 Φ：需何性質？RIP 條件為何？

(d) Design the measurement matrix Φ: what properties are needed? What is the RIP condition?

(e) 以 OMP 重建 K = 50，需多少迭代？運算複雜度？

(e) Reconstructing K = 50 with OMP, how many iterations are needed? What is the computational complexity?

### 問題求解參考答案（修正版）

**PQ1**：(a) λ_max = 2.0，μ < 2/2.0 = 1.0，即上限（不含）1.0；實務取值遠小於此。

**PQ1**: (a) λ_max = 2.0, so μ < 2/2.0 = 1.0, i.e. the upper limit (exclusive) is 1.0; practical values are far smaller than this.

(b)（修正）原答案鍵的「MSE_ss ≈ μσ_x²M/4 = 0.4」公式與數字都不可靠。正確的近似是超額 MSE：J_ex ≈ (μ/2)·tr(R)·J_min（小 μ 近似），其中 J_min 為維納解的最小 MSE、tr(R) = Mσ_x²。題目未給 J_min，因此只能給相對量：失調量 ℳ = J_ex/J_min ≈ μ·tr(R)/2 = 0.05×32×1/2 = 0.8，即穩態 MSE 約為 J_min 的 1.8 倍——這說明 μ = 0.05 對 M = 32 已偏大。若假設 J_min = 0.01（去噪後殘差），則 MSE_ss ≈ 0.018。答卷必須先指出缺 J_min 這個前提。

(b) (Corrected) The original answer key's “MSE_ss ≈ μσ_x²M/4 = 0.4” is unreliable in both formula and number. The correct approximation is the excess MSE: J_ex ≈ (μ/2)·tr(R)·J_min (small-μ approximation), where J_min is the minimum MSE of the Wiener solution and tr(R) = Mσ_x². The question does not give J_min, so only a relative quantity can be given: the misadjustment ℳ = J_ex/J_min ≈ μ·tr(R)/2 = 0.05×32×1/2 = 0.8, i.e. the steady-state MSE is about 1.8 times J_min — showing that μ = 0.05 is already too large for M = 32. If J_min = 0.01 is assumed (the residual after denoising), then MSE_ss ≈ 0.018. An answer must first point out this missing premise of J_min.

(c) μ 增大：收斂加快（時間常數約 1/(μλ)），但失調量線性增大、穩態誤差上升，且過大會不穩定。

(c) Increasing μ: convergence speeds up (the time constant is about 1/(μλ)), but the misadjustment increases linearly, the steady-state error rises, and too large a value becomes unstable.

(d) db4 或 sym4：4 個消失矩壓平滑基線、支撐短（7 點）保 QRS 定位，sym4 近對稱、相位失真更小；5–6 層分解後對含 60 Hz 的細節層（360 Hz 採樣時約 D2–D3）閾值化或置零再重建。

(d) db4 or sym4: 4 vanishing moments flatten the smooth baseline, the short support (7 points) preserves QRS localization, and sym4 is nearly symmetric with smaller phase distortion; after 5–6 levels of decomposition, threshold or zero the detail levels containing 60 Hz (about D2–D3 at 360 Hz sampling) and then reconstruct.

(e) 合理預期：有乾淨參考時 LMS 對 60 Hz 的抑制可達 20–40 dB 且能追蹤漂移；固定陷波 FIR 抑制深度相近但會振鈴且無法適應頻率偏移（如 59.8 Hz），SNR 改善通常差 5–15 dB；無參考時 LMS 方案不成立，比較本身即不公平——指出這一點比報數字更重要。

(e) Reasonable expectation: with a clean reference, LMS suppression of 60 Hz can reach 20–40 dB and can track drift; a fixed notch FIR has similar suppression depth but rings and cannot adapt to frequency offset (such as 59.8 Hz), so its SNR improvement is usually 5–15 dB worse; without a reference the LMS scheme does not hold and the comparison itself is unfair — pointing this out is more important than reporting numbers.

**PQ2**：(a) 1000×128×16 = 2,048,000 bit/s = 2.048 Mbps。(b) 10 倍壓縮後 204.8 kbps（未計協議開銷）。

**PQ2**: (a) 1000×128×16 = 2,048,000 bit/s = 2.048 Mbps. (b) After 10-fold compression, 204.8 kbps (excluding protocol overhead).

(c)（修正）以每秒為一幀 N = 1000、K = 50：m ≥ C·K·ln(N/K) = C×50×ln20 ≈ C×150。C = 1 時 m ≈ 150（壓縮比約 6.7 倍），C = 2 時 m ≈ 300（約 3.3 倍）。原答案鍵以 N = 500 代入得 1150、又稱實際 m = 50，兩者皆錯。結論：10 倍壓縮（m = 100）在 K = 50 假設下不被理論支持，須放寬壓縮比或實測證明 K 更小。

(c) (Corrected) Taking one second as a frame, N = 1000 and K = 50: m ≥ C·K·ln(N/K) = C×50×ln20 ≈ C×150. With C = 1, m ≈ 150 (a compression ratio of about 6.7-fold), and with C = 2, m ≈ 300 (about 3.3-fold). The original answer key substituted N = 500 to get 1150 and also claimed the actual m = 50; both are wrong. The conclusion is that 10-fold compression (m = 100) is not supported by theory under the assumption K = 50, and one must relax the compression ratio or prove by measurement that K is smaller.

(d) Φ 取隨機高斯或 ±1 伯努利矩陣（元素獨立、與小波基底不相干），以高概率滿足 RIP：對所有 K-稀疏 s，(1−δ)||s||² ≤ ||ΦΨs||² ≤ (1+δ)||s||²，δ_{2K} 需足夠小（如 < 0.414 一類充分條件）。硬體受限時可用稀疏二值矩陣換取感測端簡化，代價是 m 需更大。

(d) Take Φ as a random Gaussian or ±1 Bernoulli matrix (independent entries, incoherent with the wavelet basis), which satisfies RIP with high probability: for all K-sparse s, (1−δ)||s||² ≤ ||ΦΨs||² ≤ (1+δ)||s||², with δ_{2K} sufficiently small (such as the sufficient condition < 0.414). When hardware is constrained, a sparse binary matrix can be used in exchange for sensing-end simplicity, at the cost of requiring a larger m.

(e) OMP 每迭代挑一個原子，K = 50 需 50 次迭代；每迭代主要成本是與全部 N 個原子做內積 O(mN)，總複雜度 O(K·m·N)；代入 m = 300、N = 1000 得約 1.5×10⁷ 次乘加/通道/秒，128 通道約 1.9×10⁹，接收端需 GPU 或專用硬體——這正是 CS 把功耗從傳輸端搬到計算端的定量表現。

(e) OMP selects one atom per iteration, so K = 50 requires 50 iterations; the main cost of each iteration is inner products with all N atoms, O(mN), giving total complexity O(K·m·N); substituting m = 300 and N = 1000 gives about 1.5×10⁷ multiply-adds/channel/second, and for 128 channels about 1.9×10⁹, so the receiving end needs a GPU or dedicated hardware — this is exactly the quantitative expression of CS moving power consumption from the transmission end to the computation end.

---

## 詳解 1：DWT 為何 O(N) 且可逆

每層濾波器組把長度 N 的訊號變成兩個長度 N/2 的子帶，下一層只處理近似支路：總運算量 N + N/2 + N/4 + … < 2N，故 O(N)。下採樣丟掉的不是資訊而是冗餘：低通與高通兩路合計仍是 N 個係數，正交小波（Daubechies 1988）保證變換是正交的，逆變換即轉置，完美重建。CWT 在每個尺度保留全部 N 個平移、尺度又連續，係數數遠大於 N，相鄰係數高度相關——冗餘換來平移不變性與精細時頻圖，適合分析不適合壓縮。還要注意 DWT 本身不是平移不變的，訊號平移一個樣本係數分佈會變，這是去噪時用循環平移平均（cycle spinning）的原因。

Each level of the filter bank turns a signal of length N into two subbands of length N/2, and the next level processes only the approximation branch: the total computation is N + N/2 + N/4 + … < 2N, hence O(N). What downsampling discards is not information but redundancy: the low-pass and high-pass paths together still amount to N coefficients, and orthogonal wavelets (Daubechies (1988)) guarantee that the transform is orthogonal, so the inverse transform is the transpose and reconstruction is perfect. The CWT retains all N translations at each scale and its scale is continuous, so the number of coefficients is far greater than N and adjacent coefficients are highly correlated — the redundancy buys translation invariance and fine time-frequency plots, suiting analysis but not compression. Note also that the DWT itself is not translation invariant: shifting the signal by one sample changes the coefficient distribution, which is the reason for using cycle spinning in denoising.

## 詳解 2：高斯源為何不可辨識

兩個獨立高斯源的聯合分佈是圓對稱的二維高斯，任意正交旋轉後分佈完全不變，因此觀測數據對旋轉角度不提供任何資訊，混合矩陣在原則上（而非演算法上）不可辨識。Comon 1994 的可辨識性定理正是：源獨立且至多一個高斯時，A 可辨識至排列與尺度。這也解釋了 ICA 成分的固有模糊：順序、正負號、幅度都無法由數據決定，解讀成分地形圖時只能談相對圖樣。

The joint distribution of two independent Gaussian sources is a circularly symmetric two-dimensional Gaussian, completely invariant under any orthogonal rotation, so the observed data provide no information about the rotation angle and the mixing matrix is unidentifiable in principle (not merely algorithmically). Comon (1994)'s identifiability theorem is exactly this: when the sources are independent with at most one Gaussian, A is identifiable up to permutation and scale. This also explains the inherent ambiguities of ICA components: order, sign, and amplitude cannot be determined from the data, and in interpreting component topographies one can only speak of relative patterns.

## 詳解 3：LMS 穩定條件推導

定義權重誤差 v(n) = w(n) − w_opt，其中 w_opt 為維納解。由更新式 w(n+1) = w(n) + μe(n)x(n) 與 e(n) = e_opt(n) − v(n)^T x(n)，在獨立性假設下取期望得 E[v(n+1)] = (I − μR)E[v(n)]，R = E[xx^T]。把 R 對角化 R = QΛQ^T，誤差在特徵方向 i 上每步乘 (1 − μλ_i)；均值收斂要求 |1 − μλ_i| < 1 對所有 i 成立，即 0 < μ < 2/λ_max。數值例：λ_max = 2.0 時 μ < 1.0；若取 μ = 0.05，最慢模式 λ_min = 0.1 的時間常數約 1/(μλ_min) = 200 步，最快模式僅 10 步——特徵值擴散 20 直接變成收斂時間的 20 倍差距。注意這是均值收斂；均方收斂還要求 μ 更小，且穩態失調量約 μ·tr(R)/2。

Define the weight error v(n) = w(n) − w_opt, where w_opt is the Wiener solution. From the update w(n+1) = w(n) + μe(n)x(n) and e(n) = e_opt(n) − v(n)^T x(n), taking expectations under the independence assumption gives E[v(n+1)] = (I − μR)E[v(n)], with R = E[xx^T]. Diagonalizing R = QΛQ^T, the error in eigendirection i is multiplied by (1 − μλ_i) at each step; mean convergence requires |1 − μλ_i| < 1 for all i, i.e. 0 < μ < 2/λ_max. Numerical example: when λ_max = 2.0, μ < 1.0; if μ = 0.05 is taken, the slowest mode λ_min = 0.1 has a time constant of about 1/(μλ_min) = 200 steps, while the fastest mode has only 10 steps — an eigenvalue spread of 20 turns directly into a 20-fold difference in convergence time. Note that this is mean convergence; mean-square convergence further requires a smaller μ, and the steady-state misadjustment is about μ·tr(R)/2.

## 詳解 4：WVD 交叉項的位置與雙面性

兩成分時頻中心為 (t1,f1) 與 (t2,f2) 時，交叉項位於中點 ((t1+t2)/2, (f1+f2)/2)，並以與兩成分距離成正比的頻率振盪、正負交替。缺陷面：它製造不存在的能量，誤導臨床判讀（如誤認額外心音）。特徵面：交叉項的位置與振盪編碼了兩成分的相對相位與距離，某些雷達與故障診斷方法刻意利用它。壓制方法（平滑偽 WVD、Choi-Williams 分佈）本質都是在模糊函數域低通，代價是主項變寬——解析度預算再次守恆。

When the time-frequency centres of two components are (t1,f1) and (t2,f2), the cross-term lies at the midpoint ((t1+t2)/2, (f1+f2)/2) and oscillates at a frequency proportional to the distance between the two components, with alternating sign. The defect side: it creates energy that does not exist and misleads clinical interpretation (such as mistakenly identifying an extra heart sound). The feature side: the position and oscillation of the cross-term encode the relative phase and distance of the two components, and some radar and fault-diagnosis methods deliberately exploit it. Suppression methods (the smoothed pseudo-WVD, the Choi-Williams distribution) are essentially low-pass filtering in the ambiguity-function domain, at the cost of widening the main terms — the resolution budget is conserved once again.

## 詳解 5：STFT 窗長的量化取捨

窗長 T 給出時間解析度約 T、頻率解析度約 1/T（矩形窗主瓣寬度量級）。EEG 兩種需求：分辨 alpha 峰（10 Hz 與 12 Hz 相差 2 Hz）需 1/T ≤ 2 Hz 即 T ≥ 0.5 秒；定位 70 ms 棘波需 T ≤ 約 0.1 秒。兩者不可兼得，解法是多窗分析或小波（高頻短窗、低頻長窗自動切換）。答題要點：先由臨床問題定出需要的 Δf 與 Δt，再驗證乘積是否違反 Δt·Δf ≥ 1/(4π) ≈ 0.08（以秒·Hz 計的均方根意義），違反則問題本身無解，必須改問法。

A window length T gives time resolution of about T and frequency resolution of about 1/T (on the order of the main-lobe width of a rectangular window). EEG has two kinds of requirement: distinguishing alpha peaks (10 Hz and 12 Hz differ by 2 Hz) requires 1/T ≤ 2 Hz, i.e. T ≥ 0.5 seconds; localizing a 70 ms spike requires T ≤ about 0.1 seconds. The two cannot both be had, and the solution is multi-window analysis or wavelets (automatically switching between short windows at high frequencies and long windows at low frequencies). The key points for answering are: first determine the required Δf and Δt from the clinical question, then verify whether their product violates Δt·Δf ≥ 1/(4π) ≈ 0.08 (in the root-mean-square sense, in seconds·Hz); if it does, the question itself has no solution and must be reformulated.

## 詳解 6：RIP 與不相干性

不相干（incoherence）指測量基底與稀疏基底之間的最大內積小：傅里葉與時域最不相干（μ = 1），時域與時域最相干。Candès 2006 的理論鏈是：不相干 + 隨機採樣 ⇒ 以高概率滿足 RIP ⇒ ℓ1 重建精確。隨機高斯矩陣與任何固定基底都不相干，且 Johnson-Lindenstrauss 型集中不等式保證它近似保持有限個向量長度，推廣到全部 K-稀疏向量即得 m ≥ C·K·log(N/K)。實務含義：Φ 的隨機性不是偷懶，而是可證明性的來源；用結構化矩陣（如下採樣傅里葉）必須重新驗證不相干性。

Incoherence means that the maximum inner product between the measurement basis and the sparsity basis is small: Fourier and time domain are the most incoherent (μ = 1), while time domain and time domain are the most coherent. Candès (2006)'s theoretical chain is: incoherence plus random sampling implies RIP with high probability, which implies exact ℓ1 reconstruction. A random Gaussian matrix is incoherent with any fixed basis, and Johnson-Lindenstrauss-type concentration inequalities guarantee that it approximately preserves the lengths of finitely many vectors; extending this to all K-sparse vectors gives m ≥ C·K·log(N/K). The practical implication is that the randomness of Φ is not laziness but the source of provability; using a structured matrix (such as subsampled Fourier) requires re-verifying incoherence.

## 詳解 7：消失矩的意義與代價

db4 的 4 個消失矩意味著小波與常數、線性、二次、三次多項式正交：ECG 平滑段（近似低階多項式）在細節層係數近乎零，只有 QRS 突變與噪聲產生大係數，閾值因此能分開兩者。消失矩越多，頻率選擇性越好、平滑段壓得越乾淨；代價是支撐長度 2N−1 變長（db8 為 15 點），時間定位變差、邊界效應擴大、對短促棘波的匹配變差。ECG/EEG 實務多選 db4–db6 或 sym4–sym6，正是這個交換的經驗最優點，而非「越多越好」。

The 4 vanishing moments of db4 mean that the wavelet is orthogonal to constant, linear, quadratic, and cubic polynomials: smooth segments of the ECG (approximating low-degree polynomials) have coefficients near zero in the detail levels, and only QRS abrupt changes and noise produce large coefficients, so thresholding can separate the two. More vanishing moments give better frequency selectivity and cleaner suppression of smooth segments; the cost is a longer support length 2N−1 (15 points for db8), worse time localization, expanded boundary effects, and poorer matching to brief spikes. ECG/EEG practice mostly chooses db4–db6 or sym4–sym6, which is the empirical optimum of this exchange rather than “the more the better”.

## 詳解 8：RLS 快的代價與遺忘因子

RLS 每步維護逆自相關矩陣 P(n) = R⁻¹(n)，等效於對輸入白化，特徵值擴散被消除，故約 M 次迭代收斂；代價是每步 O(M²) 運算（LMS 為 O(M)）、有限精度下 P 可能失去正定性而發散、且對初始條件敏感。遺忘因子 λ（0 < λ ≤ 1，注意與特徵值同名不同義）給舊數據權重 λ^(n−k)：λ = 1 是無限記憶、適合平穩環境；λ = 0.98 的有效記憶約 1/(1−λ) = 50 個樣本，能追蹤漂移但穩態誤差上升。λ 的選擇與 LMS 的 μ 是同一種交換：追蹤能力對穩態精度。

RLS maintains the inverse autocorrelation matrix P(n) = R⁻¹(n) at each step, equivalent to whitening the input, so the eigenvalue spread is eliminated and convergence takes about M iterations; the cost is O(M²) computation per step (LMS is O(M)), P possibly losing positive definiteness and diverging under finite precision, and sensitivity to initial conditions. The forgetting factor λ (0 < λ ≤ 1; note it shares a name with eigenvalues but has a different meaning) weights old data by λ^(n−k): λ = 1 is infinite memory, suiting stationary environments; λ = 0.98 has an effective memory of about 1/(1−λ) = 50 samples and can track drift, but steady-state error rises. The choice of λ and the μ of LMS are the same kind of exchange: tracking ability versus steady-state accuracy.

## 詳解 9：CS 與 Shannon 定理不矛盾

Shannon 1948 採樣定理的先驗是「訊號帶限於 f_max」，結論是採樣率須 ≥ 2f_max 才能對所有此類訊號無失真重建。CS 的先驗是「訊號在已知基底下 K-稀疏」，這是更強的結構假設，適用訊號集合小得多，因此測量數可以更少。兩者都沒有被推翻：若訊號不稀疏（K ≈ N），CS 公式給出 m ≥ C·N·log(1) 量級、退化回奈奎斯特甚至更差。考試陷阱是把「突破奈奎斯特」說成推翻 Shannon；正確說法是換了先驗、換了適用集合。

The prior of Shannon (1948)'s sampling theorem is “the signal is bandlimited to f_max”, and its conclusion is that the sampling rate must be ≥ 2f_max for distortionless reconstruction of all such signals. The prior of CS is “the signal is K-sparse under a known basis”, which is a stronger structural assumption applying to a much smaller set of signals, so the number of measurements can be smaller. Neither has been overturned: if the signal is not sparse (K ≈ N), the CS formula gives m on the order of C·N·log(1) and degenerates back to Nyquist or worse. The examination trap is to describe “breaking through Nyquist” as overturning Shannon; the correct statement is that the prior and the applicable set have been changed.

## 詳解 10：EEG 數據量與 20 倍壓縮的假設檢查

數據量：64 × 500 × 600 = 19.2×10⁶ 樣本，16 bit 即 2 byte，共 38.4 MB（36.6 MiB）。CS 20 倍壓縮即每秒每通道 m = 25。檢查清單：(1) 稀疏度——m ≥ C·K·ln(N/K)，N = 500、m = 25 只支持 K 約 3–5，實測 EEG 小波係數的有效 K 通常數十，假設不成立；(2) 幀長——以 1 秒為幀的稀疏性與以 10 秒為幀不同，K 隨幀長增長；(3) 重建指標——相對誤差小不等於診斷指標（棘波偵測、alpha 功率）達標；(4) 狀態依賴——發作期 K 暴增時固定 m 會重建失敗，系統需有失敗偵測與回退到全採樣的機制。能列出這四項檢查，才算理解 CS 而非背誦公式。

Data volume: 64 × 500 × 600 = 19.2×10⁶ samples, and at 16 bit, i.e. 2 byte, a total of 38.4 MB (36.6 MiB). CS compression of 20-fold means m = 25 per second per channel. The checklist is: (1) sparsity — m ≥ C·K·ln(N/K), and with N = 500 and m = 25 only K of about 3–5 is supported, whereas the effective K of measured EEG wavelet coefficients is usually in the dozens, so the assumption does not hold; (2) frame length — sparsity with a 1-second frame differs from that with a 10-second frame, and K grows with frame length; (3) reconstruction indices — small relative error does not mean diagnostic indices (spike detection, alpha power) meet requirements; (4) state dependence — when K surges during seizures, a fixed m will fail to reconstruct, and the system needs failure detection and a mechanism to fall back to full sampling. Being able to list these four checks is what counts as understanding CS rather than reciting formulas.

---

## 自我評分指南 Self-Scoring Guide

| 分數 Score | 等級 Grade | 解讀 Interpretation |
|---|---|---|
| 85–100 | A | 優秀 Excellent：可進入 Phase 4 研究專題 |
| 70–84 | B | 良好 Good：回顧錯題對應的 Deep Dive |
| 55–69 | C | 及格 Satisfactory：重做詳解 1–10 的推導 |
| < 55 | D | 需複習 Needs review：先重讀 5 個核心心智模型 |

**檢討建議**：把錯題按三類歸檔——概念錯誤（回心智模型）、公式條件錯誤（回 Deep Dive 的條件陳述）、單位與算術錯誤（SQ5、PQ2 的 bit/byte、通道數、幀長）。本週最常見的失分不是不會公式，而是沒檢查公式的適用條件：μ 的上限、K 的實測值、J_min 是否給定、參考通道是否存在。把「先查條件、再代數字」養成習慣，是 BMED4504 後半程最重要的能力。

**Review advice**: File wrong questions into three categories — conceptual errors (return to the mental models), formula-condition errors (return to the condition statements in the Deep Dives), and unit and arithmetic errors (the bit/byte, channel counts, and frame lengths of SQ5 and PQ2). The most common loss of marks this week is not not knowing the formulas, but not checking the conditions under which formulas apply: the upper limit for μ, the measured value of K, whether J_min is given, and whether a reference channel exists. Making “check the conditions first, then substitute numbers” a habit is the most important ability for the second half of BMED4504.

```mermaid
flowchart TD
  A[Finish quiz closed book] --> B[Score with answer key]
  B --> C{Score at least 85}
  C -->|Yes| D[Proceed to research project]
  C -->|No| E[Classify errors]
  E --> F[Concept errors to mental models]
  E --> G[Condition errors to deep dives]
  E --> H[Arithmetic errors to worked examples]
  F --> A
  G --> A
  H --> A
```
