# BMED2500 — Week 9: FIR/IIR Filters & Signal Processing（交付說明）

## 課程概覽 Course Overview

本週是 BMED2500 量化階段的濾波器週：由窗函數 FIR 設計（Hamming、Hann、Kaiser）
走到 IIR 類比原型（Butterworth、Chebyshev、Elliptic），再落到病人監護的即時
延遲預算。核心問題只有一句：**怎樣在不扭曲診斷波形的前提下，把不要的頻率
拿走，而且快到趕得上臨床警報？** 心電圖 ECG 的 QRS 波群、ST 段、腦電圖 EEG
的 alpha 節律與睡眠紡錘波，全部是「形狀即診斷」的訊號；濾波器選錯，量到的
就不是病人的生理，而是濾波器自己的性格。

This week is the filters week of the quantitative phase of BMED2500: it moves from window-function FIR design (Hamming, Hann, Kaiser) to IIR analogue prototypes (Butterworth, Chebyshev, Elliptic), and then to the real-time latency budget of patient monitoring. The core question is a single sentence: **how can unwanted frequencies be removed without distorting the diagnostic waveform, and fast enough to keep up with clinical alarms?** The QRS complex and ST segment of the electrocardiogram (ECG), and the alpha rhythm and sleep spindles of the electroencephalogram (EEG), are all signals for which "shape is diagnosis"; if the filter is chosen wrongly, what is measured is not the patient's physiology but the filter's own character.

本文件是 Week 9 的 deliverables 說明：列明要交甚麼、怎樣驗收、評分規準，
並附完整學習材料——5 個核心心智模型、3 個根本分歧、10 個深度問題與詳解、
五個 Deep Dive、可執行的 Python 實驗骨架與五張圖。所有數字都可手算複核；
凡原稿有誤之處（例如四階 Butterworth 的群延遲、雙線性預扭曲係數）已修正
並在文中標明正確推導。

This document is the deliverables guide for Week 9: it specifies what must be submitted, how it will be checked, and the marking rubric, and it includes complete learning material — 5 core mental models, 3 fundamental disagreements, 10 deep questions with detailed solutions, five Deep Dives, an executable Python lab skeleton, and five diagrams. Every number can be checked by hand; wherever the original draft was wrong (for example, the group delay of the fourth-order Butterworth filter and the bilinear prewarping coefficient), the error has been corrected and the correct derivation is shown in the text.

學習路線建議：先讀心智模型建立直覺，再做三項交付任務，之後用深度問題
自測，最後對照詳解逐題核對計算。不要先背 `scipy.signal` 的函數名；先懂
極點、零點、群延遲與過渡帶，函數只是把你已懂的數學打出來。

Suggested learning route: first read the mental models to build intuition, then do the three deliverable tasks, then test yourself with the deep questions, and finally check your calculations question by question against the detailed solutions. Do not memorise the function names in `scipy.signal` first; first understand poles, zeros, group delay, and the transition band — the functions merely type out mathematics you already understand.

## 本週交付清單 Deliverables

| 編號 | 交付物 | 內容要求 | 驗收方式 |
|---|---|---|---|
| D1 | FIR 帶通設計報告 | EEG alpha 8–13 Hz，$f_s=250$ Hz，阻帶衰減 ≥40 dB | 附幅頻響應圖與 Kaiser 階數手算 |
| D2 | IIR 極零點分析 | 分析 $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ 穩定性與因果性 | 極零點圖 + 三個頻率的增益手算 |
| D3 | ECG 去噪管線 | $f_s=500$ Hz，基線漂移 + 50 Hz 工頻 + 肌電噪聲 | 前後 SNR、群延遲、ST 段誤差三個數字 |
| D4 | 即時延遲預算表 | 證明你的管線符合 5 ms 濾波延遲預算或說明取捨 | 逐級列出群延遲樣本數與毫秒數 |
| D5 | 反思短文 | FIR 與 IIR 各選一個臨床場景並辯護 | 300 字內，必須引用本週至少兩個數字 |

提交格式：單一 PDF 或 Markdown 報告加一個 `.py` 檔案；圖必須有軸標籤與單位；
每個設計決定都要寫「為甚麼」，只貼程式輸出而無解釋視為未完成。

Submission format: a single PDF or Markdown report plus one `.py` file; figures must have axis labels and units; every design decision must state "why", and pasting program output without explanation is treated as incomplete.

### 提交前檢查清單 Checklist

- [ ] 所有頻率同時標明 Hz 與 rad/sample，並寫出換算 $\omega=2\pi f/f_s$

  All frequencies are labelled in both Hz and rad/sample, with the conversion $\omega=2\pi f/f_s$ written out.

- [ ] FIR 報告寫明窗函數、階數、$\beta$（如用 Kaiser）與線性相位群延遲

  The FIR report states the window function, the order, $\beta$ (if Kaiser is used), and the linear-phase group delay.

- [ ] IIR 報告列出全部極點模長，逐一證明小於 1

  The IIR report lists the magnitudes of all poles and proves, one by one, that each is less than 1.

- [ ] ECG 管線報告 SNR 改善量 $\Delta\mathrm{SNR}$，而非只說「看起來乾淨」

  The ECG pipeline report gives the SNR improvement $\Delta\mathrm{SNR}$, rather than merely saying it "looks clean".

- [ ] 延遲預算表把樣本數換算成毫秒，並與 5 ms 預算比較

  The latency budget table converts sample counts into milliseconds and compares them with the 5 ms budget.

- [ ] 沒有把監護級 0.5–40 Hz 濾波誤用於診斷級 ECG，並說明理由

  Monitoring-grade 0.5–40 Hz filtering has not been misapplied to diagnostic-grade ECG, and the reason is explained.

- [ ] 程式可由乾淨環境重跑，隨機種子已固定

  The program can be rerun from a clean environment, and the random seed is fixed.

### 評分規準 Rubric（100 分）

| 項目 | 分數 | 滿分標準 | 常見扣分 |
|---|---|---|---|
| 數學正確性 | 30 | 階數、極點、增益、延遲全部手算可複核 | 混淆階數與抽頭數；預扭曲漏乘 2 |
| 設計取捨論證 | 25 | 明確比較 FIR/IIR、窗函數、原型並量化 | 只說「效果好」而無數字 |
| 臨床適切性 | 20 | 區分監護級與診斷級頻寬，保護 ST 段 | 用 40 Hz 低通處理診斷 ECG |
| 實驗與圖表 | 15 | 幅頻、相位、群延遲三圖齊全且有單位 | 圖無軸標籤；SNR 無定義 |
| 寫作與引用 | 10 | 中英術語準確，引用格式一致 | 把教科書結論當自己的推導 |

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| Finite Impulse Response, FIR | 有限脈衝響應 | 係數即脈衝響應，天然穩定 |
| Infinite Impulse Response, IIR | 無限脈衝響應 | 遞迴結構，須查極點穩定性 |
| Linear phase | 線性相位 | 對稱 FIR 的相位正比於頻率 |
| Group delay | 群延遲 | 包絡延遲，$-\mathrm{d}\phi/\mathrm{d}\omega$ |
| Transition band | 過渡帶 | 通帶與阻帶之間的灰色地帶 |
| Stopband attenuation | 阻帶衰減 | 以 dB 表示，愈大壓得愈深 |
| Passband ripple | 通帶漣波 | Chebyshev 以漣波換陡峭度 |
| Pole / zero | 極點 / 零點 | 決定穩定性與陷波位置 |
| Bilinear transform | 雙線性變換 | 類比原型到數位濾波器的映射 |
| Frequency prewarping | 頻率預扭曲 | 補償雙線性變換的頻率壓縮 |
| Window function | 窗函數 | 控制頻譜洩漏與旁瓣 |
| Spectral leakage | 頻譜洩漏 | 截斷使能量散到鄰近頻率 |
| Notch filter | 陷波濾波器 | 窄帶拒斥 50/60 Hz 工頻 |
| Baseline wander | 基線漂移 | 呼吸與電極移動造成的低頻漂移 |
| Signal-to-noise ratio, SNR | 信噪比 | 去噪成效的量化指標 |
| BIBO stability | 有界輸入有界輸出穩定 | 極點全在單位圓內 |
| Equiripple design | 等漣波設計 | Parks–McClellan 最優逼近 |
| Adaptive filter | 自適應濾波器 | LMS 即時追蹤干擾頻率 |
| Nyquist frequency | 奈奎斯特頻率 | $f_s/2$，可表示的最高頻率 |
| Morphology | 波形形態 | QRS 形狀本身的診斷價值 |

## 5 個核心心智模型

### 模型 1：FIR 卷積是加權滑動平均（Oppenheim 2010）

機制：FIR 輸出是最近 $M$ 個輸入樣本的加權和，權重就是係數 $h[k]$。
對稱係數 $h[k]=h[M-1-k]$ 使相位嚴格線性，群延遲恆為 $(M-1)/2$ 個樣本，
所有頻率一起遲到同樣的時間，波形只平移不變形。這是它在形態學診斷中
不可替代的原因：QRS 波群的寬度、EEG 棘波的時刻都不被扭曲。

Mechanism: the FIR output is a weighted sum of the most recent $M$ input samples, and the weights are the coefficients $h[k]$. Symmetric coefficients $h[k]=h[M-1-k]$ make the phase strictly linear, with group delay constantly $(M-1)/2$ samples; all frequencies arrive late by the same amount of time, so the waveform is only shifted, not deformed. This is why it is irreplaceable in morphological diagnosis: neither the width of the QRS complex nor the timing of EEG spikes is distorted.

$$
y[n]=\sum_{k=0}^{M-1} h[k]\,x[n-k], \qquad
H(e^{j\omega})=\sum_{k=0}^{M-1} h[k]\,e^{-j\omega k}
$$

變量定義：$x[n]$ 輸入、$y[n]$ 輸出、$h[k]$ 第 $k$ 個係數、$M$ 抽頭數、
$\omega$ 數位角頻率（rad/sample）。BME 應用與數字：EEG alpha 帶通
8–13 Hz、$f_s=250$ Hz、阻帶 40 dB、過渡帶 3 Hz，Kaiser 公式給出約
186 個抽頭，群延遲約 92.5 個樣本即 370 ms——離線分析無妨，即時監護
絕對不可，這個數字本身就是 FIR 與 IIR 分工的理由。

Variable definitions: $x[n]$ is the input, $y[n]$ the output, $h[k]$ the $k$-th coefficient, $M$ the number of taps, and $\omega$ the digital angular frequency (rad/sample). BME application and numbers: for an EEG alpha bandpass of 8–13 Hz with $f_s=250$ Hz, 40 dB stopband attenuation, and a 3 Hz transition band, the Kaiser formula gives about 186 taps and a group delay of about 92.5 samples, i.e. 370 ms — acceptable for offline analysis but absolutely not for real-time monitoring, and this number itself is the reason for the division of labour between FIR and IIR.

### 模型 2：IIR 是遞迴差分方程，極點決定命運（Oppenheim 2010）

機制：IIR 把過去的輸出也餵回來，因此用很少係數就能造出很陡的響應；
代價是相位非線性，而且極點一旦跑出單位圓，輸出便指數爆炸。穩定性
不是「大概沒事」，而是每個極點模長嚴格小於 1 的硬條件。

Mechanism: an IIR filter also feeds back past outputs, so it can produce a very steep response with very few coefficients; the price is nonlinear phase, and once a pole moves outside the unit circle, the output explodes exponentially. Stability is not a matter of being "probably fine"; it is the hard condition that every pole magnitude is strictly less than 1.

$$
y[n]=\sum_{k=0}^{N} b_k x[n-k]-\sum_{k=1}^{M} a_k y[n-k], \qquad
H(z)=\frac{\sum_{k=0}^{N} b_k z^{-k}}{1+\sum_{k=1}^{M} a_k z^{-k}}
$$

變量定義：$b_k$ 前饋係數、$a_k$ 反饋係數、$z$ 複變量。BME 應用與數字：
本週 D2 的 $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ 零點在 $z=-1$、極點在
$z=0.5$；直流增益為 4（12.0 dB），奈奎斯特頻率增益為 0，本質是帶
陷波的低通型響應。極點模長 0.5 距單位圓尚遠，穩定裕度充足。

Variable definitions: $b_k$ are the feedforward coefficients, $a_k$ the feedback coefficients, and $z$ the complex variable. BME application and numbers: this week's D2 filter $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ has its zero at $z=-1$ and its pole at $z=0.5$; the DC gain is 4 (12.0 dB) and the gain at the Nyquist frequency is 0, so in essence it is a lowpass-type response with a notch. The pole magnitude 0.5 is still far from the unit circle, so the stability margin is ample.

### 模型 3：加窗是頻譜洩漏的控制閥（Harris 1978）

機制：把理想無限長脈衝響應截斷，等於乘上窗函數；時域相乘即頻域卷積，
理想磚牆響應被窗的頻譜「抹開」，抹開的寬度是過渡帶，旁瓣高度決定
阻帶衰減。矩形窗主瓣最窄但旁瓣只有 −13 dB；Hann 與 Hamming 用兩倍
主瓣寬換取 −31 dB 與 −41 dB 旁瓣；Kaiser 1974 的窗以參數 $\beta$
連續調節這場交易，是工程上最實用的選擇。

Mechanism: truncating the ideal infinitely long impulse response is equivalent to multiplying by a window function; multiplication in the time domain is convolution in the frequency domain, so the ideal brick-wall response is "smeared" by the spectrum of the window — the width of the smearing is the transition band, and the sidelobe height determines the stopband attenuation. The rectangular window has the narrowest main lobe but sidelobes of only −13 dB; Hann and Hamming use twice the main-lobe width in exchange for sidelobes of −31 dB and −41 dB; the Kaiser 1974 window uses the parameter $\beta$ to adjust this trade continuously, making it the most practical choice in engineering.

$$
h_{\mathrm{FIR}}[n]=h_{\mathrm{ideal}}[n]\,w[n]\;\Longleftrightarrow\;
H_{\mathrm{FIR}}(e^{j\omega})=\frac{1}{2\pi}H_{\mathrm{ideal}}(e^{j\omega})*W(e^{j\omega})
$$

變量定義：$w[n]$ 窗函數、$W$ 其頻譜、$*$ 卷積。數字對照：阻帶衰減
矩形約 21 dB、Hann 約 44 dB、Hamming 約 53 dB、Blackman 約 75 dB。
BME 應用：EEG alpha 提取若阻帶只有 21 dB，強大的 theta 與 beta 能量
會洩漏進來，量到的「alpha 功率」有一半是鄰居的。

Variable definitions: $w[n]$ is the window function, $W$ its spectrum, and $*$ convolution. Numerical comparison: stopband attenuation is about 21 dB for rectangular, about 44 dB for Hann, about 53 dB for Hamming, and about 75 dB for Blackman. BME application: if the stopband is only 21 dB when extracting EEG alpha, strong theta and beta energy will leak in, and half of the measured "alpha power" will belong to its neighbours.

### 模型 4：類比原型加雙線性變換（Butterworth 1930）

機制：先在類比世界設計成熟的原型（Butterworth 通帶最平坦、Chebyshev
以漣波換陡峭、Elliptic 兩邊都漣波換最陡），再用雙線性變換把整個
類比頻率軸一一映射到單位圓，無混疊，但頻率被非線性壓縮，必須預扭曲
補償。映射把左半平面送進單位圓內，所以類比穩定保證數位穩定。

Mechanism: first design a mature prototype in the analogue world (Butterworth has the flattest passband, Chebyshev trades ripple for steepness, and Elliptic ripples on both sides in exchange for the steepest response), then use the bilinear transform to map the entire analogue frequency axis one-to-one onto the unit circle, with no aliasing; but frequencies are nonlinearly compressed and must be compensated by prewarping. The mapping sends the left half-plane inside the unit circle, so analogue stability guarantees digital stability.

$$
s=\frac{2}{T}\frac{1-z^{-1}}{1+z^{-1}}, \qquad
\Omega_c=\frac{2}{T}\tan\frac{\omega_c}{2}, \qquad
|H_a(j\Omega)|^2=\frac{1}{1+(\Omega/\Omega_c)^{2N}}
$$

變量定義：$T=1/f_s$ 採樣週期、$\Omega_c$ 預扭曲後的類比截止角頻率、
$N$ 階數。數字例：$f_c=40$ Hz、$f_s=500$ Hz 時 $\omega_c=0.5027$
rad/sample，$\Omega_c=1000\tan(0.2513)\approx256.8$ rad/s。注意係數
是 $2/T=1000$ 而非 $1/T$；漏掉這個 2 是本週最常見的計算錯誤。
BME 應用：ECG 基線漂移高通 0.5 Hz、肌電低通 40 Hz 都走這條路。

Variable definitions: $T=1/f_s$ is the sampling period, $\Omega_c$ the prewarped analogue cutoff angular frequency, and $N$ the order. Numerical example: with $f_c=40$ Hz and $f_s=500$ Hz, $\omega_c=0.5027$ rad/sample and $\Omega_c=1000\tan(0.2513)\approx256.8$ rad/s. Note that the coefficient is $2/T=1000$, not $1/T$; dropping this factor of 2 is the most common calculation error this week. BME application: both the 0.5 Hz high-pass for ECG baseline wander and the 40 Hz low-pass for muscle artefact take this route.

### 模型 5：SNR 是臨床濾波的成績單（Laguna 2005）

機制：濾波好壞不能靠眼睛，要用乾淨參考訊號 $s[n]$ 量化：輸出與參考
的誤差能量相對參考能量有多大。$\Delta\mathrm{SNR}$ 至少約 10 dB，
QRS 偵測才通常可靠；但 SNR 高不保證形態正確，過度平滑也能刷高 SNR
卻抹掉 ST 段，所以必須同時報告形態相關係數與 ST 誤差。

Mechanism: whether filtering is good cannot be judged by eye; it must be quantified with a clean reference signal $s[n]$: how large is the error energy between output and reference relative to the reference energy? $\Delta\mathrm{SNR}$ must be at least about 10 dB before QRS detection is usually reliable; but a high SNR does not guarantee correct morphology, because over-smoothing can also inflate SNR while erasing the ST segment, so the morphology correlation coefficient and the ST error must be reported at the same time.

$$
\mathrm{SNR}_{\mathrm{out}}=10\log_{10}
\frac{\sum_n |s[n]|^2}{\sum_n |y[n]-s[n]|^2}, \qquad
\Delta\mathrm{SNR}=\mathrm{SNR}_{\mathrm{out}}-\mathrm{SNR}_{\mathrm{in}}
$$

變量定義：$s[n]$ 乾淨參考、$y[n]$ 濾波輸出。數字例：輸入 SNR 0 dB、
噪聲全在阻帶且衰減 30 dB，理想 $\Delta\mathrm{SNR}$ 上限 30 dB；
實務因頻譜重疊多落在 15–25 dB。BME 應用：D3 要求同時交出
$\Delta\mathrm{SNR}$、群延遲與 ST 段誤差，三者缺一不可。

Variable definitions: $s[n]$ is the clean reference and $y[n]$ the filter output. Numerical example: with an input SNR of 0 dB, all noise in the stopband, and 30 dB attenuation, the ideal upper limit of $\Delta\mathrm{SNR}$ is 30 dB; in practice, because of spectral overlap, it mostly falls in the range 15–25 dB. BME application: D3 requires $\Delta\mathrm{SNR}$, group delay, and ST-segment error to be submitted together; none of the three can be omitted.

## 3 個根本分歧

### 分歧 1：線性相位 FIR 對低延遲 IIR——即時監護用誰？

甲方（形態優先）：線性相位保證波形不變形，R 波時刻、ST 段、EEG 棘波
時序全部可信；延遲可以事後在時間軸上扣回。心律分類中幾毫秒的 QRS
時刻誤差足以混淆室性與室上性心動過速，形態錯了，診斷就錯了。

Side A (morphology first): linear phase guarantees that the waveform is not deformed, so R-wave timing, the ST segment, and the timing of EEG spikes are all trustworthy; the delay can be subtracted afterwards on the time axis. In rhythm classification, a QRS timing error of a few milliseconds is enough to confuse ventricular with supraventricular tachycardia — if the morphology is wrong, the diagnosis is wrong.

乙方（延遲優先，Tompkins 1993）：監護儀的延遲是安全問題。186 抽頭 FIR
在 $f_s=250$ Hz 遲到 370 ms；201 抽頭在 500 Hz 遲到 200 ms，是 5 ms
預算的 40 倍。低階 IIR 只用數個樣本的群延遲就能完成偵測，相位非線性
對「有沒有 QRS」這個問題幾乎無害。

Side B (latency first, Tompkins 1993): monitor delay is a safety issue. A 186-tap FIR at $f_s=250$ Hz is 370 ms late; a 201-tap FIR at 500 Hz is 200 ms late, 40 times the 5 ms budget. A low-order IIR can complete detection with a group delay of only a few samples, and nonlinear phase is almost harmless for the question "is there a QRS or not?".

意涵：這不是誰對誰錯，而是任務分工——偵測用 IIR、診斷記錄用 FIR，
現代監護儀普遍雙路並行。考試若只答一邊而無條件句，視為未理解。

Implication: this is not a matter of who is right and who is wrong, but of division of labour between tasks — IIR for detection, FIR for the diagnostic record, and modern monitors generally run both paths in parallel. In an examination, answering only one side without a conditional clause is treated as not having understood.

### 分歧 2：Chebyshev 漣波對 Butterworth 平坦——陷波與低通選誰？

甲方（陡峭優先，Antoniou 1993）：Chebyshev I 型以通帶等漣波換取同階
更陡的過渡帶，穿戴式 Holter 的運算與功耗預算緊，少一階就是少一份
電流；陷波頻帶附近 ECG 本來能量低，漣波代價小。

Side A (steepness first, Antoniou 1993): Chebyshev Type I trades equiripple passband behaviour for a steeper transition band at the same order; a wearable Holter has tight computation and power budgets, and one fewer order means that much less current; ECG energy near the notch band is low to begin with, so the cost of the ripple is small.

乙方（平坦優先）：通帶漣波直接改寫 QRS 振幅分佈，依振幅分類的心律
失常演算法會被系統性誤導；Butterworth 1930 的最大平坦通帶保護振幅
保真度，多付一至兩階的代價在多數場景可接受。

Side B (flatness first): passband ripple directly rewrites the QRS amplitude distribution, and arrhythmia algorithms that classify by amplitude will be systematically misled; the maximally flat passband of Butterworth 1930 protects amplitude fidelity, and paying one or two extra orders is acceptable in most scenarios.

意涵：階數愈高，兩者差距愈小；四階以上 Butterworth 陷波已可達 50 dB
以上且振幅失真可忽略。選擇應由下游演算法對振幅誤差的敏感度決定，
而非背誦「Chebyshev 比較陡」。

Implication: the higher the order, the smaller the difference between the two; a Butterworth notch of fourth order or above can already reach more than 50 dB with negligible amplitude distortion. The choice should be determined by how sensitive the downstream algorithm is to amplitude error, not by reciting "Chebyshev is steeper".

### 分歧 3：積極濾波對保留診斷資訊——ST 段的命運

甲方（積極去噪，Tompkins 1993）：可穿戴 ECG 的運動偽影可達 ±2 mV，
是 QRS 振幅的十倍；不做 0.5 Hz 高通加 40 Hz 低通，R 波偵測直接
失效，監護功能歸零。先活下來，再談精緻。

Side A (aggressive denoising, Tompkins 1993): motion artefact in wearable ECG can reach ±2 mV, ten times the QRS amplitude; without a 0.5 Hz high-pass plus a 40 Hz low-pass, R-wave detection fails outright and the monitoring function drops to zero. Survive first, then talk about refinement.

乙方（保守保留，Kligfield 2007）：ST 段是心肌缺血的診斷標誌，40 Hz
低通會削掉 ST 段內的高頻切跡，混淆 STEMI 與 NSTEMI。診斷級 ECG
應保留 0.05–150 Hz 頻寬，這是 AHA 標準化建議的底線。

Side B (conservative preservation, Kligfield 2007): the ST segment is a diagnostic marker of myocardial ischaemia, and a 40 Hz low-pass will cut away the high-frequency notching within the ST segment, confusing STEMI with NSTEMI. Diagnostic-grade ECG should preserve a bandwidth of 0.05–150 Hz; this is the bottom line of the AHA standardisation recommendations.

意涵：監護級（0.5–40 Hz）與診斷級（0.05–150 Hz）是兩種產品、兩套
濾波；把監護濾波套到診斷記錄上是已知的 ST 誤判來源。D3 必須聲明
你的管線屬於哪一級。

Implication: monitoring grade (0.5–40 Hz) and diagnostic grade (0.05–150 Hz) are two products with two sets of filtering; applying monitoring filtering to a diagnostic record is a known source of ST misjudgement. D3 must state which grade your pipeline belongs to.

## 10 個深度問題

1. 為甚麼 Type I 線性相位 FIR 要奇數長度加對稱係數？偶數長度會被迫在
   哪個頻率出現零點，對 alpha 帶通有何影響？

   Why does a Type I linear-phase FIR require odd length together with symmetric coefficients? At which frequency is an even length forced to have a zero, and what effect does that have on an alpha bandpass?

2. $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ 的零點在單位圓上、極點在圓內：
   它是低通還是高通？為甚麼零點在圓上不威脅穩定、卻使逆濾波器不穩定？

   The zero of $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ lies on the unit circle and its pole lies inside the circle: is it lowpass or highpass? Why does a zero on the circle not threaten stability, yet make the inverse filter unstable?

3. Kaiser 窗憑甚麼勝過 Hann 與 Hamming？當規格恰好是 40 dB 時，
   「可調」如何換算成更少的抽頭？

   On what grounds does the Kaiser window beat Hann and Hamming? When the specification is exactly 40 dB, how does "adjustability" translate into fewer taps?

4. 四階 Butterworth 低通 $f_c=40$ Hz、$f_s=500$ Hz 的群延遲到底是
   多少樣本？它真的符合 5 ms 預算嗎？若不符合，改哪個參數最划算？

   Exactly how many samples is the group delay of a fourth-order Butterworth low-pass with $f_c=40$ Hz and $f_s=500$ Hz? Does it really meet the 5 ms budget? If not, which parameter is most cost-effective to change?

5. 雙線性變換與衝激不變法各犧牲甚麼？為甚麼生物醫學 IIR 幾乎都選前者，
   而甚麼情況下後者反而合理？

   What do the bilinear transform and the impulse-invariance method each sacrifice? Why do biomedical IIR filters almost always choose the former, and in what circumstances is the latter instead reasonable?

6. 如何客觀比較 100 抽頭 Hann FIR 與四階 Butterworth IIR 在 ECG 去噪
   上的優劣？至少提出四個互不重疊的量化軸。

   How can a 100-tap Hann FIR and a fourth-order Butterworth IIR be compared objectively for ECG denoising? Propose at least four non-overlapping quantitative axes.

7. 為甚麼 201 抽頭 FIR 在 500 Hz 即時監護中不可能符合 5 ms 預算？
   最小相位分解能救多少？運算量又是多少？

   Why can a 201-tap FIR in 500 Hz real-time monitoring never meet a 5 ms budget? How much can minimum-phase factorisation save? And what is the computational load?

8. 50/60 Hz 工頻干擾的物理來源是甚麼？為甚麼要用陷波而非低通處理？
   陷波的 $r$ 值如何控制頻寬與振鈴？

   What is the physical source of 50/60 Hz powerline interference? Why should it be handled with a notch rather than a low-pass? How does the notch value $r$ control bandwidth and ringing?

9. Kaiser 階數公式為甚麼會低估所需階數？Parks–McClellan 等漣波設計
   在甚麼條件下能省下約三成抽頭？

   Why does the Kaiser order formula underestimate the required order? Under what conditions can Parks–McClellan equiripple design save about thirty percent of the taps?

10. 設計一條可證明保留 ST 段、同時去除 50 Hz 干擾的管線：每一級的
    截止頻率、階數與驗證方法各是甚麼？

   Design a pipeline that provably preserves the ST segment while removing 50 Hz interference: what are the cutoff frequency, order, and validation method of each stage?

## Deep Dive 1 — 線性相位的幾何意義 Linear Phase Geometry

中文講解：對稱係數把頻率響應拆成「純延遲乘上實數振幅」。把第 $k$ 項
與第 $M-1-k$ 項配對，兩項的相位平均恰好是 $-\omega(M-1)/2$，剩下
餘弦因子是實數，只可能翻轉正負號（相位跳 $\pi$），不產生隨頻率
彎曲的相位。因此群延遲對所有頻率恆等，波形只整體平移。

Explanation in Chinese: symmetric coefficients factor the frequency response into "a pure delay times a real amplitude". Pairing term $k$ with term $M-1-k$, the average phase of the two terms is exactly $-\omega(M-1)/2$, and the remaining cosine factor is real, so it can only flip the sign (a phase jump of $\pi$) and produces no phase that bends with frequency. The group delay is therefore identical at all frequencies, and the waveform is only shifted as a whole.

$$
H(e^{j\omega})=e^{-j\omega(M-1)/2}\left[h\!\left(\tfrac{M-1}{2}\right)
+2\sum_{k=0}^{(M-3)/2} h[k]\cos\left(\omega\left(k-\tfrac{M-1}{2}\right)\right)\right]
$$

English: symmetric coefficients factor the response into a pure delay times
a real amplitude. Group delay is exactly $(M-1)/2$ samples at every
frequency, so morphology is preserved and only latency is paid.

推導要點：四種線性相位 FIR 中，Type I（對稱、奇數長）無強制零點，
用途最廣；Type II（對稱、偶數長）在 $\omega=\pi$ 必為零，只能做低通；
Type III（反對稱、奇數長）在 $\omega=0$ 與 $\pi$ 皆為零，適合微分器與
Hilbert 變換；Type IV（反對稱、偶數長）在 $\omega=0$ 為零，適合高通
與微分。數字例：31 抽頭對稱 FIR 群延遲 15 樣本，$f_s=1000$ Hz 時
即 15 ms。真實案例：癲癇 EEG 棘波的出現時刻用於定位致癇灶，IIR 的
非線性相位會讓不同頻率成分錯位，棘波看起來被「拉寬」，定位隨之偏移；
離線 EEG 分析因此普遍用零相位或線性相位 FIR。

Derivation points: among the four types of linear-phase FIR, Type I (symmetric, odd length) has no forced zero and is the most widely used; Type II (symmetric, even length) must be zero at $\omega=\pi$ and can only be lowpass; Type III (antisymmetric, odd length) is zero at both $\omega=0$ and $\pi$ and suits differentiators and the Hilbert transform; Type IV (antisymmetric, even length) is zero at $\omega=0$ and suits high-pass filters and differentiators. Numerical example: a 31-tap symmetric FIR has a group delay of 15 samples, which at $f_s=1000$ Hz is 15 ms. Real case: the time of occurrence of epileptic EEG spikes is used to localise the epileptogenic focus; the nonlinear phase of an IIR misaligns different frequency components, the spike appears to be "stretched wider", and the localisation shifts with it; offline EEG analysis therefore generally uses zero-phase or linear-phase FIR filters.

## Deep Dive 2 — IIR 穩定性與 Jury 判據 Stability and the Jury Test

中文講解：IIR 穩定若且唯若全部極點嚴格在單位圓內。低階可直接因式
分解；高階多項式求根在數值上敏感，Jury 1964 的表格判據不求根也能
判定：先查 $A(1)>0$ 與 $(-1)^N A(-1)>0$，再逐列構造 Jury 表，
首欄全正才穩定。實務上更常見的做法是把高階 IIR 拆成二階節 SOS
級聯，每節極點一目了然，也避免係數敏感度爆炸。

Explanation in Chinese: an IIR filter is stable if and only if all poles lie strictly inside the unit circle. Low orders can be factorised directly; root-finding for high-order polynomials is numerically sensitive, and the tabular criterion of Jury 1964 can decide stability without finding roots: first check $A(1)>0$ and $(-1)^N A(-1)>0$, then construct the Jury table row by row — it is stable only if the first column is entirely positive. In practice, the more common approach is to split a high-order IIR into a cascade of second-order sections (SOS), so that the poles of each section are visible at a glance and coefficient sensitivity does not explode.

$$
H(z)=\frac{B(z)}{A(z)},\qquad \text{BIBO stable}\iff |p_k|<1\ \forall k,
\qquad A(z)=a_0+a_1 z+\cdots+a_N z^N
$$

English: stability is a hard geometric condition on poles. Second-order
sections keep each pole pair visible and numerically tame, which is why
production biomedical firmware rarely implements direct-form high-order IIR.

數字例：$H(z)=(0.5+z^{-1})/(1-0.8z^{-1}+0.15z^{-2})$ 的分母乘 $z^2$
得 $z^2-0.8z+0.15=0$，判別式 $0.64-0.60=0.04$，根為 0.5 與 0.3，
模長皆小於 1，穩定且無諧振峰。真實案例：0.5 Hz 高通在 $f_s=500$ Hz
時極點極靠近單位圓（模長約 0.9956），係數量化到 16 位元定點就可能
把極點推出圓外，監護儀在開機數分鐘後基線緩慢發散——這是 SOS 加
雙精度或提高採樣抽取比的經典理由。

Numerical example: multiplying the denominator of $H(z)=(0.5+z^{-1})/(1-0.8z^{-1}+0.15z^{-2})$ by $z^2$ gives $z^2-0.8z+0.15=0$, with discriminant $0.64-0.60=0.04$ and roots 0.5 and 0.3, both with magnitude less than 1, so it is stable with no resonance peak. Real case: for a 0.5 Hz high-pass at $f_s=500$ Hz, the pole is extremely close to the unit circle (magnitude about 0.9956), and quantising the coefficients to 16-bit fixed point can push the pole outside the circle, so that minutes after the monitor is switched on the baseline slowly diverges — this is the classic reason for SOS together with double precision, or for raising the sampling decimation ratio.

## Deep Dive 3 — 陷波濾波器的幾何構造 Notch Filter Geometry

中文講解：陷波就是在干擾頻率 $\omega_0$ 處把零點放在單位圓上，響應
在該點嚴格為零；再把極點放在同一角度、半徑 $r<1$ 處，把零點挖出的
坑「填窄」。$r$ 愈接近 1，坑愈窄愈深，但衝激響應振鈴愈久，QRS 的
寬頻能量會激起 50 Hz 衰減振盪，冒充肌電噪聲。

Explanation in Chinese: a notch places zeros on the unit circle at the interference frequency $\omega_0$, so the response is strictly zero at that point; poles are then placed at the same angle with radius $r<1$ to "narrow" the pit dug by the zeros. The closer $r$ is to 1, the narrower and deeper the pit, but the longer the impulse response rings, and the broadband energy of the QRS will excite a decaying 50 Hz oscillation that masquerades as muscle noise.

$$
H_{\mathrm{notch}}(z)=\frac{1-2\cos\omega_0\,z^{-1}+z^{-2}}
{1-2r\cos\omega_0\,z^{-1}+r^2 z^{-2}},\qquad
\omega_0=\frac{2\pi f_0}{f_s}
$$

English: zeros on the unit circle create the null; poles at radius $r$
set the notch width, roughly $(1-r)f_s/\pi$ Hz. Widrow 1975 adaptive
notches track mains drift instead of assuming exactly 50.00 Hz.

數字例：$f_0=50$ Hz、$f_s=500$ Hz 得 $\omega_0=0.628$ rad/sample、
$\cos\omega_0=0.809$；取 $r=0.95$，分子係數為 $[1,-1.618,1]$，
分母為 $[1,-1.537,0.9025]$，−3 dB 頻寬約 8 Hz，50 Hz 處衰減理論上
無限深，實務受係數精度限制約 40 dB 以上。真實案例：香港市電 50 Hz，
電網頻率全日漂移可達 ±0.2 Hz，固定陷波若太窄會漏，太寬又傷 ECG；
LMS 自適應陷波以市電參考或正弦參考即時追蹤，是 Holter 的常見解法。

Numerical example: $f_0=50$ Hz and $f_s=500$ Hz give $\omega_0=0.628$ rad/sample and $\cos\omega_0=0.809$; taking $r=0.95$, the numerator coefficients are $[1,-1.618,1]$ and the denominator coefficients are $[1,-1.537,0.9025]$, the −3 dB bandwidth is about 8 Hz, and the attenuation at 50 Hz is theoretically infinitely deep, in practice limited by coefficient precision to about 40 dB or more. Real case: Hong Kong mains electricity is 50 Hz, and grid frequency can drift by up to ±0.2 Hz over a day, so a fixed notch leaks if it is too narrow and harms the ECG if it is too wide; an LMS adaptive notch that tracks in real time using a mains reference or a sinusoidal reference is a common Holter solution.

## Deep Dive 4 — 即時延遲預算 Real-Time Latency Budgets

中文講解：延遲預算要逐級加總：ADC 約 1 ms、濾波群延遲、Pan–Tompkins
偵測約 1 ms、警報決策與傳輸數毫秒。Week 9 給濾波級 5 ms，在
$f_s=500$ Hz 即 2.5 個樣本——這是非常苛刻的數字，必須誠實計算，
不能用「IIR 大概兩三個樣本」含糊帶過。

Explanation in Chinese: the latency budget must be summed stage by stage: the ADC takes about 1 ms, then the filter group delay, Pan–Tompkins detection about 1 ms, and alarm decision and transmission several milliseconds. Week 9 gives the filter stage 5 ms, which at $f_s=500$ Hz is 2.5 samples — a very harsh number that must be calculated honestly and cannot be glossed over with "an IIR is roughly two or three samples".

$$
\tau_g(\omega)=-\frac{\mathrm{d}}{\mathrm{d}\omega}\angle H(e^{j\omega}),
\qquad \tau_{\mathrm{ms}}=\frac{\tau_g\ \text{samples}}{f_s}\times 1000
$$

English: latency is a budget, not a vibe. Every stage spends samples, and
the filter stage at 500 Hz may spend only 2.5 of them under a 5 ms cap.

數字例（實算）：四階 Butterworth 低通 $f_c=40$ Hz、$f_s=500$ Hz 的
直流群延遲約 5.09 樣本，即 10.2 ms，**不符合** 5 ms 預算；二階約
2.75 樣本（5.5 ms）仍略超；一階約 1.95 樣本（3.9 ms）才合格。
把截止頻率提高到 100 Hz，四階降至約 1.80 樣本（3.6 ms）。結論：
要嘛降階、要嘛放寬截止、要嘛承認預算需重新談判並在警報時間戳上
扣除已知延遲。真實案例：除顫器與監護儀的室顫偵測允許數秒級決策
窗，5 ms 是教學用的嚴苛預算，目的在逼你算而不是猜。

Numerical example (actually computed): the DC group delay of a fourth-order Butterworth low-pass with $f_c=40$ Hz and $f_s=500$ Hz is about 5.09 samples, i.e. 10.2 ms, which **does not meet** the 5 ms budget; second order is about 2.75 samples (5.5 ms) and still slightly exceeds it; only first order, at about 1.95 samples (3.9 ms), qualifies. Raising the cutoff frequency to 100 Hz brings the fourth-order filter down to about 1.80 samples (3.6 ms). Conclusion: either reduce the order, or relax the cutoff, or admit that the budget must be renegotiated and subtract the known delay from the alarm timestamp. Real case: ventricular fibrillation detection in defibrillators and monitors allows a decision window of several seconds; 5 ms is a harsh teaching budget whose purpose is to force you to calculate rather than guess.

## Deep Dive 5 — 睡眠 EEG 濾波 Sleep EEG and Transient Preservation

中文講解：睡眠分期靠三種暫態波形：紡錘波 12–15 Hz、K-複合波
（0.5–1.5 Hz 主導，內嵌紡錘）、慢振盪 0.5–1 Hz。天真的 0.5 Hz 高通
會削掉慢振盪，30 Hz 低通會壓低紡錘峰值，兩者都直接改寫分期依據。
AASM 建議的管線是 0.3 Hz 二階高通、35 Hz 四階低通、50 Hz 陷波，
再以眼電 EOG 回歸去除眼動偽影，而非用更狠的濾波硬壓。

Explanation in Chinese: sleep staging relies on three kinds of transient waveform: sleep spindles at 12–15 Hz, K-complexes (dominated by 0.5–1.5 Hz, with an embedded spindle), and slow oscillations at 0.5–1 Hz. A naive 0.5 Hz high-pass cuts away the slow oscillations, and a 30 Hz low-pass depresses spindle peaks; both directly rewrite the basis for staging. The pipeline recommended by the AASM is a 0.3 Hz second-order high-pass, a 35 Hz fourth-order low-pass, and a 50 Hz notch, followed by electro-oculogram (EOG) regression to remove eye-movement artefact, rather than pressing it down with harsher filtering.

English: sleep staging is transient morphology recognition. Filter corners
must sit outside the physiology: 0.3 Hz high-pass protects slow
oscillations, 35 Hz low-pass protects spindle harmonics, and regression
handles ocular artifact without touching EEG bands.

數字例：紡錘波上限 15 Hz，35 Hz 低通在其二次諧波 30 Hz 處仍接近
通帶；若改用 20 Hz 低通，紡錘峰值可被壓低兩成以上，自動偵測的
靈敏度隨之下降。真實案例：整夜多導睡眠圖 PSG 以 256 Hz 採樣，
離線分析可用零相位 `filtfilt` 消除相位扭曲，但要注意它把有效階數
加倍、截止頻率的 −3 dB 點下移，設計時須預先補償。

Numerical example: the upper limit of sleep spindles is 15 Hz, and a 35 Hz low-pass is still close to the passband at their second harmonic of 30 Hz; if a 20 Hz low-pass is used instead, spindle peaks can be depressed by more than twenty percent, and the sensitivity of automatic detection falls with them. Real case: all-night polysomnography (PSG) is sampled at 256 Hz, and offline analysis can use zero-phase `filtfilt` to eliminate phase distortion, but note that it doubles the effective order and shifts the −3 dB point of the cutoff frequency downward, so this must be compensated in advance during design.

## 10 個深度問題詳解

### 詳解 1 — Type I 的奇數長度與對稱性

對稱條件 $h[k]=h[M-1-k]$ 使每一對係數共享相位因子
$e^{-j\omega(M-1)/2}$，剩餘部分為實數餘弦和，故相位嚴格等於
$-\omega(M-1)/2$（外加實數變號時的 $\pi$ 跳變），群延遲恆為
$(M-1)/2$。$M$ 為奇數時中心抽頭存在，$\omega=\pi$ 處響應不受約束；
$M$ 為偶數（Type II）時配對項在 $\omega=\pi$ 兩兩抵消，強制
$H(e^{j\pi})=0$。對 8–13 Hz alpha 帶通而言，奈奎斯特在 125 Hz，
強制零點不礙事，Type II 甚至可用；但 Type I 無任何強制零點，
同一套設計流程可重用到高通與帶阻，故為預設選擇。數字例：186 抽頭
為偶數，實作時取 187 抽頭得整數群延遲 93 樣本，時間對齊最方便。

The symmetry condition $h[k]=h[M-1-k]$ makes each pair of coefficients share the phase factor $e^{-j\omega(M-1)/2}$, and the remainder is a real cosine sum, so the phase is strictly equal to $-\omega(M-1)/2$ (plus a $\pi$ jump when the real part changes sign) and the group delay is constantly $(M-1)/2$. When $M$ is odd, a centre tap exists and the response at $\omega=\pi$ is unconstrained; when $M$ is even (Type II), the paired terms cancel in pairs at $\omega=\pi$, forcing $H(e^{j\pi})=0$. For an 8–13 Hz alpha bandpass, the Nyquist frequency is at 125 Hz, so the forced zero does no harm and Type II can even be used; but Type I has no forced zero at all, and the same design procedure can be reused for high-pass and band-stop filters, so it is the default choice. Numerical example: 186 taps is even, so in implementation 187 taps are used to obtain an integer group delay of 93 samples, which makes time alignment most convenient.

### 詳解 2 — 極零點判讀：它是低通型

$H(z)=(z+1)/(z-0.5)$：零點 $z=-1$ 在單位圓上對應 $\omega=\pi$，
響應在奈奎斯特嚴格為零；極點 $z=0.5$ 靠近 $\omega=0$ 方向，
直流增益 $|H(e^{j0})|=2/0.5=4$（12.0 dB）；$\omega=\pi/2$ 時
$|H|=|1-j|/|1+0.5j|=\sqrt{2}/\sqrt{1.25}\approx1.265$（2.0 dB）。
增益由直流向奈奎斯特單調下降，是低通型而非高通。穩定性只由極點
決定：$|0.5|<1$ 故 BIBO 穩定。零點在單位圓上使逆濾波器
$1/H(z)$ 的極點落在圓上，逆系統邊界穩定、實務不可用；這也是
非最小相位零點的典型代價。差分方程 $y[n]=x[n]+x[n-1]+0.5y[n-1]$
只用現在與過去，故因果。

$H(z)=(z+1)/(z-0.5)$: the zero $z=-1$ on the unit circle corresponds to $\omega=\pi$, and the response is strictly zero at the Nyquist frequency; the pole $z=0.5$ is near the $\omega=0$ direction, and the DC gain is $|H(e^{j0})|=2/0.5=4$ (12.0 dB); at $\omega=\pi/2$, $|H|=|1-j|/|1+0.5j|=\sqrt{2}/\sqrt{1.25}\approx1.265$ (2.0 dB). The gain decreases monotonically from DC to Nyquist, so it is lowpass-type rather than highpass. Stability is determined by the pole alone: $|0.5|<1$, so it is BIBO stable. A zero on the unit circle puts the pole of the inverse filter $1/H(z)$ on the circle, so the inverse system is marginally stable and unusable in practice; this is also the typical price of a non-minimum-phase zero. The difference equation $y[n]=x[n]+x[n-1]+0.5y[n-1]$ uses only the present and the past, so it is causal.

### 詳解 3 — Kaiser 窗的可調性如何省抽頭

Kaiser 1974 以 $\beta$ 連續交換主瓣寬與旁瓣高：阻帶衰減 $A$ 決定
$\beta$，過渡帶 $\Delta\omega$ 與 $A$ 共同決定階數。$A=40$ dB 時
$\beta=0.5842(40-21)^{0.4}+0.07886(40-21)\approx3.40$，階數約
$(40-8)/(2.285\times0.0754)\approx186$。Hann 窗衰減約 44 dB 雖達標，
但主瓣寬固定，為滿足 3 Hz 過渡帶需要的抽頭更多；Hamming 衰減
53 dB 是過度設計，同樣浪費抽頭。Kaiser 恰好買到規格所需的衰減，
不多不少。代價是係數需算修正 Bessel 函數 $I_0$，但這只在設計時
付一次，運行時與其他 FIR 無異。

Kaiser 1974 uses $\beta$ to trade main-lobe width against sidelobe height continuously: the stopband attenuation $A$ determines $\beta$, and the transition band $\Delta\omega$ together with $A$ determines the order. For $A=40$ dB, $\beta=0.5842(40-21)^{0.4}+0.07886(40-21)\approx3.40$ and the order is about $(40-8)/(2.285\times0.0754)\approx186$. Although the Hann window's attenuation of about 44 dB meets the specification, its main-lobe width is fixed, so more taps are needed to satisfy a 3 Hz transition band; the Hamming attenuation of 53 dB is over-design and likewise wastes taps. Kaiser buys exactly the attenuation the specification requires, no more and no less. The price is that the coefficients require computing the modified Bessel function $I_0$, but this is paid only once at design time; at run time it is no different from any other FIR.

### 詳解 4 — 四階 Butterworth 的真實群延遲

先糾正一個常見誤算：四階 Butterworth 低通 $f_c=40$ Hz、$f_s=500$ Hz
的群延遲不是約 2 樣本。實算（`scipy.signal.group_delay`）直流處約
5.09 樣本，10 Hz 處約 5.24 樣本，截止頻率 40 Hz 處升至約 7.67 樣本；
換算毫秒為 10.2、10.5、15.3 ms，全部超過 5 ms 預算。原因是截止
頻率相對採樣率很低，極點擠在 $z=1$ 附近，包絡延遲自然大。改法
按性價比排序：降至二階得 2.75 樣本（5.5 ms，仍略超）；一階得
1.95 樣本（3.9 ms，合格但過渡帶緩）；保持四階但截止升至 100 Hz
得 1.80 樣本（3.6 ms）；或接受延遲並在警報時間戳扣除。答題必須
給出實算數字與取捨，只寫公式不得分。

First, correct a common miscalculation: the group delay of a fourth-order Butterworth low-pass with $f_c=40$ Hz and $f_s=500$ Hz is not about 2 samples. Actually computed (`scipy.signal.group_delay`), it is about 5.09 samples at DC, about 5.24 samples at 10 Hz, and rises to about 7.67 samples at the cutoff frequency of 40 Hz; converted to milliseconds these are 10.2, 10.5, and 15.3 ms, all exceeding the 5 ms budget. The reason is that the cutoff frequency is very low relative to the sampling rate, so the poles are crowded near $z=1$ and the envelope delay is naturally large. Remedies in order of cost-effectiveness: reducing to second order gives 2.75 samples (5.5 ms, still slightly over); first order gives 1.95 samples (3.9 ms, qualifying but with a gentle transition band); keeping fourth order but raising the cutoff to 100 Hz gives 1.80 samples (3.6 ms); or accept the delay and subtract it from the alarm timestamp. An answer must give actually computed numbers and the trade-off; writing only the formula earns no marks.

### 詳解 5 — 雙線性變換對衝激不變法

衝激不變法把類比衝激響應直接採樣，極點映射 $z=e^{sT}$，時域波形
保真；但類比頻譜無限延伸，採樣造成混疊，阻帶在高頻處被混疊能量
墊高，50 Hz 陷波這類「要在某頻率壓到極深」的規格無法保證。雙線性
變換把整個類比頻率軸壓進單位圓，無混疊，代價是頻率扭曲，須以
$\Omega_c=(2/T)\tan(\omega_c/2)$ 預扭曲補償。生物醫學規格多以
頻率定義（0.5 Hz 高通、50 Hz 陷波、40 Hz 低通），故雙線性勝出；
衝激不變只在類比頻譜本來就遠低於奈奎斯特、且時域波形保真優先時
合理，例如極低頻基線估計。

The impulse-invariance method samples the analogue impulse response directly, with pole mapping $z=e^{sT}$, and preserves the time-domain waveform; but the analogue spectrum extends infinitely, so sampling causes aliasing, the stopband is padded up at high frequencies by aliased energy, and a specification such as a 50 Hz notch — "press down extremely deeply at a particular frequency" — cannot be guaranteed. The bilinear transform compresses the entire analogue frequency axis into the unit circle, with no aliasing; the price is frequency warping, which must be compensated by prewarping with $\Omega_c=(2/T)\tan(\omega_c/2)$. Biomedical specifications are mostly defined in frequency terms (0.5 Hz high-pass, 50 Hz notch, 40 Hz low-pass), so the bilinear transform wins; impulse invariance is reasonable only when the analogue spectrum is already far below Nyquist and time-domain waveform fidelity takes priority, for example in very-low-frequency baseline estimation.

### 詳解 6 — 客觀比較 FIR 與 IIR 的六個軸

其一幅頻響應：過渡帶寬與阻帶衰減，Hann FIR 約 44 dB，IIR 可調。
其二相位與群延遲：FIR 恆定，IIR 隨頻率變化數樣本。其三
$\Delta\mathrm{SNR}$：同一合成 ECG 加噪聲，量輸出 SNR 改善。
其四形態保真：QRS 窗內與乾淨參考的相關係數 $\rho$，FIR 應大於
0.95，IIR 常在 0.85–0.95。其五延遲：FIR 100 抽頭在 500 Hz 遲到
99 ms 量級，IIR 數毫秒。其六運算量：FIR 每秒乘法 $M f_s=50{,}000$，
IIR 約 $(N+M)f_s\approx4{,}000$。結論寫成 Pareto 前沿：IIR 勝成本
與延遲，FIR 勝相位與形態；再依場景加權，而非宣稱單一贏家。

First, the magnitude response: transition-band width and stopband attenuation — about 44 dB for the Hann FIR, adjustable for the IIR. Second, phase and group delay: constant for the FIR, varying by several samples with frequency for the IIR. Third, $\Delta\mathrm{SNR}$: with the same synthetic ECG plus noise, measure the output SNR improvement. Fourth, morphology fidelity: the correlation coefficient $\rho$ with the clean reference within the QRS window should be greater than 0.95 for the FIR and is often 0.85–0.95 for the IIR. Fifth, latency: a 100-tap FIR at 500 Hz is late by on the order of 99 ms, while the IIR takes a few milliseconds. Sixth, computational load: FIR multiplications per second are $M f_s=50{,}000$, while the IIR takes about $(N+M)f_s\approx4{,}000$. Write the conclusion as a Pareto frontier: the IIR wins on cost and latency, the FIR wins on phase and morphology; then weight them according to the scenario rather than declaring a single winner.

### 詳解 7 — 201 抽頭 FIR 的延遲與運算量

群延遲 $(201-1)/2=100$ 樣本，$f_s=500$ Hz 即 200 ms，是 5 ms 預算
的 40 倍。最小相位分解把零點反射進單位圓，可把有效延遲降至約
三成，仍約 60 ms，且犧牲線性相位——FIR 的主要賣點也沒了。
運算量每級 $201\times500=100{,}500$ 次乘法每秒，三級級聯逾
300k 次，桌面處理器輕鬆，低功耗穿戴 MCU 則要認真算功耗。
結論：即時路徑用低階 IIR，FIR 留給儲存後的診斷重處理；這正是
分歧 1 的雙路架構。

The group delay is $(201-1)/2=100$ samples, which at $f_s=500$ Hz is 200 ms, 40 times the 5 ms budget. Minimum-phase factorisation reflects the zeros inside the unit circle and can reduce the effective delay to about thirty percent, still about 60 ms, while sacrificing linear phase — the FIR's main selling point is gone too. The computational load per stage is $201\times500=100{,}500$ multiplications per second, and a cascade of three stages exceeds 300k; a desktop processor handles this easily, but a low-power wearable MCU must calculate the power consumption seriously. Conclusion: use a low-order IIR on the real-time path and leave the FIR for diagnostic reprocessing after storage; this is exactly the dual-path architecture of Disagreement 1.

### 詳解 8 — 工頻干擾來源與陷波選擇

病人身體與導聯線在市電電場中充當天線，容性耦合把 50 Hz（香港、
歐洲）或 60 Hz（北美）正弦疊進微伏級 ECG，並伴隨整流產生的
100/150 Hz 諧波。用 40 Hz 低通固然能除工頻，卻同時削掉 QRS 的
高頻切跡，傷及束支傳導阻滯等診斷。陷波只挖 50 Hz 附近數 Hz：
零點在 $e^{\pm j\omega_0}$、極點在 $r e^{\pm j\omega_0}$，
$r=0.95$、$f_s=500$ Hz 時頻寬約 $(1-r)f_s/\pi\approx8$ Hz；
$r$ 愈大坑愈窄，但 QRS 激起的振鈴愈久。實務常以自適應陷波追蹤
電網漂移，再輔以溫和低通處理諧波。

The patient's body and lead wires act as an antenna in the mains electric field, and capacitive coupling superimposes a 50 Hz (Hong Kong, Europe) or 60 Hz (North America) sinusoid onto the microvolt-level ECG, accompanied by 100/150 Hz harmonics produced by rectification. A 40 Hz low-pass can certainly remove the powerline interference, but at the same time it cuts away the high-frequency notching of the QRS, harming diagnoses such as bundle branch block. A notch digs out only a few Hz around 50 Hz: the zeros are at $e^{\pm j\omega_0}$ and the poles at $r e^{\pm j\omega_0}$, and with $r=0.95$ and $f_s=500$ Hz the bandwidth is about $(1-r)f_s/\pi\approx8$ Hz; the larger $r$ is, the narrower the pit, but the longer the ringing excited by the QRS. In practice, an adaptive notch is often used to track grid drift, supplemented by a gentle low-pass to handle the harmonics.

### 詳解 9 — Kaiser 公式為何低估，Parks–McClellan 何時勝出

Kaiser 階數式是經驗迴歸的下限估計，且窗函數設計的阻帶衰減隨頻率
起伏 1–3 dB，並非等漣波；過渡帶極窄時誤差更明顯。實務對策：
階數加約兩成裕度、設計後實測衰減再迭代、或改用 Parks 1972 與
McClellan 1973 的等漣波最優設計——它在通帶與阻帶同時等漣波，
以同樣規格通常少用約三成抽頭，衰減要求愈高（50 dB 以上）優勢
愈明顯。數字例：60 dB 競賽規格下，Kaiser 估計抽頭逾 300，
等漣波常可省下數十個抽頭；但等漣波的通帶漣波須確認不傷振幅
量測，這又回到分歧 2 的取捨。

The Kaiser order formula is a lower-bound estimate from empirical regression, and the stopband attenuation of a window-function design fluctuates by 1–3 dB with frequency rather than being equiripple; the error is more obvious when the transition band is extremely narrow. Practical countermeasures: add about twenty percent margin to the order, measure the attenuation after design and iterate, or switch to the equiripple optimal design of Parks 1972 and McClellan 1973 — it is equiripple in both passband and stopband and typically uses about thirty percent fewer taps for the same specification, with the advantage becoming more obvious the higher the attenuation requirement (50 dB and above). Numerical example: under a 60 dB competition specification, the Kaiser estimate exceeds 300 taps, while equiripple design can often save dozens of taps; but the passband ripple of equiripple design must be checked to ensure it does not harm amplitude measurement, which returns to the trade-off of Disagreement 2.

### 詳解 10 — 保護 ST 段的去噪管線

管線四級：一、0.05 Hz 二階 Butterworth 高通除基線漂移，截止低於
AHA 診斷下限，不動 ST 段的低頻成分。二、50 Hz 自適應陷波，
$Q$ 約 30、頻寬約 1.7 Hz，只挖工頻不碰 ST 諧波。三、150 Hz
低通除肌電，離線可用零相位 `filtfilt` 並補償有效階數加倍。
四、明確禁用 40 Hz 低通於診斷記錄。驗證：注入已知 0.1 mV ST
抬高的合成 ECG，量測處理前後 ST 振幅誤差須小於 0.02 mV；
QRS 形態相關 $\rho>0.98$；再以公開診斷資料庫的標註波形做
臨床對照。三項驗證缺一，管線只是「看起來乾淨」。

The pipeline has four stages: first, a 0.05 Hz second-order Butterworth high-pass removes baseline wander, with a cutoff below the AHA diagnostic lower limit, so it does not touch the low-frequency components of the ST segment. Second, a 50 Hz adaptive notch with $Q$ about 30 and bandwidth about 1.7 Hz digs out only the powerline interference without touching ST harmonics. Third, a 150 Hz low-pass removes muscle artefact; offline, zero-phase `filtfilt` can be used, compensating for the doubling of the effective order. Fourth, a 40 Hz low-pass is explicitly forbidden for diagnostic records. Validation: inject a synthetic ECG with a known 0.1 mV ST elevation and measure the ST amplitude error before and after processing, which must be less than 0.02 mV; the QRS morphology correlation must satisfy $\rho>0.98$; then make a clinical comparison against annotated waveforms from a public diagnostic database. If any of the three validations is missing, the pipeline merely "looks clean".

## 程式實驗 Code Lab（Python）

以下骨架對應 D1–D4，可直接改參數重跑；重點是每一步都印出可核對的
數字，而不是只畫圖。先設計 alpha 帶通並核對群延遲：

The skeleton below corresponds to D1–D4 and can be rerun directly with changed parameters; the point is that every step prints numbers that can be checked, rather than only drawing figures. First design the alpha bandpass and check the group delay:

```python
import numpy as np
from scipy.signal import firwin, kaiserord, freqz, butter, group_delay

fs = 250.0
# D1: Kaiser order estimate for 40 dB, 3 Hz transition
numtaps, beta = kaiserord(40, 3.0 / (fs / 2))
if numtaps % 2 == 0:
    numtaps += 1  # Type I: odd length, integer group delay
h = firwin(numtaps, [8, 13], pass_zero=False, fs=fs,
           window=("kaiser", beta))
print("taps", numtaps, "beta", round(beta, 2),
      "delay_ms", (numtaps - 1) / 2 / fs * 1000)
w, H = freqz(h, worN=8192, fs=fs)
stop = (w <= 5) | (w >= 16)
print("worst stopband dB", 20 * np.log10(np.max(np.abs(H[stop]))))
```

再核對 IIR 延遲預算——這一步會親手推翻「四階 IIR 只要 4 ms」的誤算：

Next check the IIR latency budget — this step will overturn with your own hands the miscalculation that "a fourth-order IIR takes only 4 ms":

```python
fs = 500.0
for order, fc in [(4, 40), (2, 40), (1, 40), (4, 100)]:
    b, a = butter(order, fc, fs=fs)
    _, gd = group_delay((b, a), w=[1e-4])
    print(order, fc, "gd_samples", round(float(gd[0]), 2),
          "gd_ms", round(float(gd[0]) / fs * 1000, 1))
# D2 pole-zero check
print("zero at -1, pole at 0.5, DC gain", (1 + 1) / (1 - 0.5))
```

最後是 ECG 管線與 SNR 量測；合成訊號必須固定隨機種子，報告才可重現：

Finally, the ECG pipeline and SNR measurement; the synthetic signal must have a fixed random seed so that the report is reproducible:

```python
rng = np.random.default_rng(42)
t = np.arange(0, 10, 1 / fs)
clean = np.exp(-((t % 1.0) - 0.2) ** 2 / 0.0008)  # synthetic QRS-like
noisy = clean + 0.3 * np.sin(2 * np.pi * 50 * t) \
        + 0.2 * np.sin(2 * np.pi * 0.3 * t) + 0.05 * rng.standard_normal(t.size)
b_hp, a_hp = butter(2, 0.5, btype="highpass", fs=fs)
from scipy.signal import lfilter, iirnotch
b_n, a_n = iirnotch(50, 30, fs=fs)
y = lfilter(b_n, a_n, lfilter(b_hp, a_hp, noisy))
def snr(ref, est):
    return 10 * np.log10(np.sum(ref**2) / np.sum((est - ref) ** 2))
print("SNR in", round(snr(clean, noisy), 1),
      "SNR out", round(snr(clean, y), 1))
```

程式閱讀要點：`kaiserord` 的第二個參數是正規化過渡帶寬（相對奈奎斯特），
傳錯單位是 D1 最常見的失分；`iirnotch` 的 $Q=30$ 對應頻寬約 1.7 Hz；
即時管線用 `lfilter` 而非 `filtfilt`，因為後者需要未來樣本，
只能離線使用。

Code-reading points: the second argument of `kaiserord` is the normalised transition bandwidth (relative to Nyquist), and passing the wrong units is the most common way to lose marks in D1; $Q=30$ in `iirnotch` corresponds to a bandwidth of about 1.7 Hz; a real-time pipeline uses `lfilter` rather than `filtfilt`, because the latter needs future samples and can only be used offline.

## 圖解總覽 Diagrams

### 圖 1：ECG 去噪管線流程

```mermaid
flowchart LR
    A[Raw ECG 500 Hz] --> B{Baseline wander}
    B -- Yes --> C[Highpass 0.5 Hz]
    B -- No --> D{Powerline 50 Hz}
    C --> D
    D -- Yes --> E[Adaptive notch]
    D -- No --> F{EMG noise}
    E --> F
    F -- Yes --> G[Lowpass by grade]
    F -- No --> H[Clean ECG]
    G --> H
```

### 圖 2：濾波器運行狀態

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Acquiring: start
    Acquiring --> Filtering: buffer full
    Filtering --> OutputReady: delay elapsed
    OutputReady --> Acquiring: next window
    Filtering --> Overrun: late arrival
    Overrun --> Filtering: drop samples
    OutputReady --> [*]: stop
```

### 圖 3：即時偵測時序

```mermaid
sequenceDiagram
    participant ADC
    participant Filter
    participant Detector
    participant Alarm
    ADC->>Filter: sample every 2 ms
    Filter->>Detector: filtered sample
    Detector->>Detector: threshold check
    alt QRS found
        Detector->>Alarm: RR interval
        Alarm-->>ADC: alarm if abnormal
    else no QRS
        Detector->>Filter: continue
    end
```

### 圖 4：濾波器類別階層

```mermaid
classDiagram
    class Filter {
        +float fs
        +design()
        +apply()
        +groupDelay()
    }
    class FIRFilter {
        +int taps
        +string window
    }
    class IIRFilter {
        +list poles
        +list zeros
        +isStable()
    }
    Filter <|-- FIRFilter
    Filter <|-- IIRFilter
```

### 圖 5：本週知識地圖

```mermaid
mindmap
  root Week 9 Filters
    FIR
      Convolution
      Linear phase
      Kaiser window
    IIR
      Poles and zeros
      Butterworth 1930
      Bilinear transform
    Clinical
      ECG ST segment
      EEG alpha band
      Latency budget
```

### 圖 6：設計決策分支

```mermaid
graph TD
    A[Filter task] --> B{Real time}
    B -- Yes --> C[Low order IIR]
    B -- No --> D{Morphology critical}
    D -- Yes --> E[Linear phase FIR]
    D -- No --> F[IIR or FIR by cost]
    C --> G[Check group delay]
    E --> G
    F --> G
    G --> H[Measure SNR]
```

## 本週自測清單 Self-Check

- [ ] 能默寫 FIR 卷積、IIR 差分方程、雙線性變換與預扭曲公式

  Can write from memory the FIR convolution, the IIR difference equation, the bilinear transform, and the prewarping formula.

- [ ] 能手算 Kaiser 階數與 $\beta$，並解釋偶數抽頭為何要加一

  Can calculate the Kaiser order and $\beta$ by hand, and explain why one must be added to an even number of taps.

- [ ] 能判讀任意二階 $H(z)$ 的極零點、穩定性與低通/高通性質

  Can interpret the poles and zeros, stability, and lowpass/highpass character of any second-order $H(z)$.

- [ ] 能說出四階 Butterworth 40 Hz 在 500 Hz 的真實群延遲與改法

  Can state the true group delay of a fourth-order Butterworth 40 Hz filter at 500 Hz and how to fix it.

- [ ] 能區分監護級與診斷級 ECG 頻寬，並引用 ST 段保護管線

  Can distinguish monitoring-grade from diagnostic-grade ECG bandwidth, and cite the ST-segment protection pipeline.

- [ ] 能用 $\Delta\mathrm{SNR}$ 加形態相關證明去噪成效

  Can prove denoising effectiveness using $\Delta\mathrm{SNR}$ together with morphology correlation.

## 參考文獻 References

- Antoniou 1993, *Digital Signal Processing*, McGraw-Hill.
- Butterworth 1930, On the theory of filter amplifiers, *Wireless Engineer*.
- Harris 1978, On the use of windows for harmonic analysis, *Proc. IEEE*.
- Jury 1964, *Theory and Application of the z-Transform Method*, Wiley.
- Kaiser 1974, Nonrecursive digital filter design using the I0-sinh window.
- Kligfield 2007, Recommendations for standardization and interpretation
  of the electrocardiogram, *Journal of the American College of Cardiology*.
- Laguna 2005, *Bioelectrical Signal Processing in Cardiac and
  Neurological Applications*（與 Sörnmo 合著）, Academic Press.
- McClellan 1973, A computer program for designing optimum FIR linear
  phase digital filters, *IEEE Trans. Audio Electroacoustics*.
- Oppenheim 2010, *Discrete-Time Signal Processing*（與 Schafer 合著）.
- Parks 1972, Chebyshev approximation for nonrecursive digital filters
  with linear phase, *IEEE Trans. Circuit Theory*.
- Tompkins 1993, *Biomedical Digital Signal Processing*, Prentice Hall.
- Widrow 1975, Adaptive noise cancelling, *Proceedings of the IEEE*.

*BMED2500 Week 9 deliverables — FIR/IIR Filters & Signal Processing.*
