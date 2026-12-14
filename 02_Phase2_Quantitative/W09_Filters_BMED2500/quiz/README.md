# Week 9 Self-Quiz — FIR/IIR Filters (BMED2500)｜第九週自測：有限與無限脈衝響應濾波器

> **課程定位 Course identity**：BMED2500 第九週，Phase 2 Quantitative。本文件係一份有完整答案嘅自測 quiz，唔係淨係背定義：你要識得喺心電圖 ECG、腦電圖 EEG、肌電圖 EMG 呢啲生物醫學訊號入面，判斷用 FIR 定 IIR、用幾多階、用邊種窗函數，同埋點樣喺頻率選擇性、相位保真度、延遲同數值穩定性之間取捨。
>
> **Course identity**: BMED2500 Week 9, Phase 2 Quantitative. This document is a self-quiz with complete answers; it is not merely about memorising definitions: you must be able, for biomedical signals such as the electrocardiogram ECG, electroencephalogram EEG and electromyogram EMG, to judge whether to use FIR or IIR, what order to use, which window function to use, and how to trade off frequency selectivity, phase fidelity, delay and numerical stability.
>
> **點用 How to use**：先唔好睇答案，限時 45 分鐘做完原版 45 分題目（選擇題 20 分、短答 20 分、是非題 5 分）；再做「10 個深度問題」，對照「詳解 1–10」逐題計數；最後用 Deep Dive 1–5 補返推導。做錯邊題，就返去對應嘅心智模型，唔好只係記住正確選項字母。
>
> **How to use**: First do not look at the answers; complete the original 45-mark questions under a 45-minute time limit (multiple choice 20 marks, short answers 20 marks, true/false 5 marks); then do the “10 deep questions”, marking each against “Detailed Solutions 1–10”; finally use Deep Dives 1–5 to fill in the derivations. For whichever question you get wrong, go back to the corresponding mental model rather than merely remembering the correct option letter.

濾波器 filter 嘅本質，唔係「刪走唔想要嘅頻率」咁簡單。每一支濾波器都同時改三樣嘢：幅度 magnitude、相位 phase、時間延遲 delay。喺生物醫學工程入面，QRS 波群嘅形狀、ST 段嘅水平、EEG alpha 節律嘅相位關係，全部都係診斷資訊；一個幅度響應好靚但相位扭曲嚴重嘅濾波器，可以將正常波形改到似病理波形。呢一週嘅核心技能，就係用數字講清楚呢啲取捨，而唔係靠感覺揀濾波器。

The essence of a filter is not as simple as “deleting unwanted frequencies”. Every filter simultaneously changes three things: magnitude, phase and time delay. In biomedical engineering, the shape of the QRS complex, the level of the ST segment and the phase relationships of the EEG alpha rhythm are all diagnostic information; a filter with a beautiful magnitude response but severe phase distortion can turn a normal waveform into one resembling a pathological waveform. The core skill of this week is to state these trade-offs clearly in numbers, rather than choosing a filter by feel.

## 中英對照術語表 Terminology

| 中文 | English | 一句定義 |
|---|---|---|
| 有限脈衝響應 | FIR, finite impulse response | 脈衝響應 h[n] 長度有限，極點全喺原點 |
| 無限脈衝響應 | IIR, infinite impulse response | 有回饋 feedback，脈衝響應理論上無限長 |
| 傳遞函數 | transfer function H(z) | 輸出 z 變換除以輸入 z 變換 |
| 極點／零點 | pole / zero | 分母／分子多項式嘅根，決定穩定性同陷波位置 |
| 通帶／阻帶 | passband / stopband | 容許通過／要衰減嘅頻帶 |
| 過渡帶 | transition band | 通帶邊緣到阻帶邊緣之間嘅頻寬 |
| 通帶波紋 | passband ripple | 通帶幅度上下波動嘅幅度 |
| 群延遲 | group delay | 相位對頻率微分嘅負值，單位係樣本或秒 |
| 線性相位 | linear phase | 所有頻率延遲相同，波形形狀不變 |
| 窗函數 | window function | 截斷理想脈衝響應時用嚟控制旁瓣嘅加權 |
| 旁瓣 | sidelobe | 窗函數頻譜主瓣以外嘅次峰 |
| 陷波濾波器 | notch filter | 喺單一頻率（例如 50 Hz）做深衰減 |
| 雙線性變換 | bilinear transform | 將類比 s 平面映射到數位 z 平面嘅方法 |
| 頻率翹曲 | frequency warping | 雙線性變換造成嘅非線性頻率壓縮 |
| 預翹曲 | prewarping | 設計前先修正截止頻率，抵銷翹曲 |
| 二階節串聯 | SOS, second-order sections | 將高階 IIR 拆成二階節串聯，改善數值穩定性 |
| 零相位濾波 | zero-phase filtering, filtfilt | 正向加反向各濾一次，相位互相抵銷 |
| 品質因數 | Q factor | 中心頻率除以頻寬，Q 越高陷波越窄 |

## 5 個核心心智模型

### 心智模型 1：極點決定命運，零點決定陷阱（Pole–Zero Geometry）

- **學者 Scholar**：Oppenheim 1999 系統整理咗 z 平面幾何同頻率響應嘅關係；穩定性判據本身源自經典控制同訊號理論。
  **Scholar**: Oppenheim (1999) systematically organised the relationship between z-plane geometry and frequency response; the stability criterion itself originates from classical control and signal theory.
- **機制 Mechanism**：H(z) 嘅極點位置決定穩定性同衰減速度，零點位置決定邊啲頻率被完全壓到零。因果系統要 BIBO 穩定，全部極點必須喺單位圓入面，即 |p| < 1。極點越接近單位圓，脈衝響應衰減越慢、諧振越尖；零點正正放喺單位圓上某個角度，該頻率響應就係零。
  **Mechanism**: The pole positions of H(z) determine stability and decay rate, and the zero positions determine which frequencies are completely suppressed to zero. For a causal system to be BIBO stable, all poles must lie inside the unit circle, i.e. |p| < 1. The closer a pole is to the unit circle, the slower the impulse response decays and the sharper the resonance; if a zero is placed exactly on the unit circle at some angle, the response at that frequency is zero.
- **BME 應用**：50 Hz 工頻陷波就係將一對共軛零點放喺 z = e^{±jω0}，再將極點放喺同角度、半徑 r ≈ 0.95–0.99 處，令陷波窄而深，又唔會影響 8–13 Hz alpha 節律。
  **BME application**: A 50 Hz mains notch places a pair of conjugate zeros at z = e^{±jω0}, and then places the poles at the same angle with radius r ≈ 0.95–0.99, making the notch narrow and deep without affecting the 8–13 Hz alpha rhythm.
- **具體數字 Numbers**：fs = 250 Hz 時 50 Hz 對應 ω0 = 2π×50/250 = 0.4π ≈ 1.257 rad/sample。r = 0.95 時陷波頻寬約 (1−r)/π × fs ≈ 4.0 Hz；r = 0.99 時約 0.8 Hz，但暫態衰減時間常數約 1/(1−r) = 100 個樣本，即 400 ms，開機或者電極移動之後要等好耐先穩定。
  **Numbers**: At fs = 250 Hz, 50 Hz corresponds to ω0 = 2π×50/250 = 0.4π ≈ 1.257 rad/sample. At r = 0.95 the notch bandwidth is about (1−r)/π × fs ≈ 4.0 Hz; at r = 0.99 it is about 0.8 Hz, but the transient decay time constant is about 1/(1−r) = 100 samples, i.e. 400 ms, so after switch-on or electrode movement one must wait a long time for it to settle.

### 心智模型 2：對稱性換取線性相位，長度換取選擇性（Symmetry Buys Linear Phase）

- **學者 Scholar**：Rabiner 1975 系統比較咗 FIR 設計方法；Parks 1972 同 McClellan 1973 提出等波紋最佳化設計。
  **Scholar**: Rabiner (1975) systematically compared FIR design methods; Parks (1972) and McClellan (1973) proposed the equiripple optimal design.
- **機制 Mechanism**：FIR 只要 h[n] 對稱或反對稱，相位就嚴格線性，群延遲恆定等於 (M−1)/2 個樣本。代價係：要窄過渡帶就要長濾波器，延遲同運算量一齊上升。窗函數法入面，窗嘅旁瓣水平決定阻帶衰減上限，長度只決定主瓣闊度即過渡帶闊度。
  **Mechanism**: Provided an FIR h[n] is symmetric or antisymmetric, its phase is strictly linear and its group delay is constant, equal to (M−1)/2 samples. The price is that a narrow transition band requires a long filter, so delay and computation rise together. In the window method, the window's sidelobe level determines the upper limit of stopband attenuation, while the length determines only the main-lobe width, i.e. the transition-band width.
- **BME 應用**：離線分析 ECG 波形形態、量度 QT 間期時，線性相位 FIR 保證 QRS 形狀唔變形；但即時病人監護要延遲低過 20 ms，201 抽頭 FIR 喺 500 Hz 下延遲 100 個樣本即 200 ms，完全唔合格。
  **BME application**: When analysing ECG waveform morphology offline and measuring the QT interval, a linear-phase FIR guarantees that the QRS shape is not deformed; but real-time patient monitoring requires delay below 20 ms, and a 201-tap FIR at 500 Hz delays by 100 samples, i.e. 200 ms, which completely fails.
- **具體數字 Numbers**：Hann 窗旁瓣約 −31 dB，阻帶衰減就封頂約 −31 dB，加長都無用；要 −60 dB 就要用 Kaiser 窗（Kaiser 1974）或者等波紋設計。過渡帶 Δf = 5 Hz、fs = 500 Hz 時，Hann 窗 FIR 長度約 M ≈ 3.3×fs/Δf ≈ 330 抽頭，延遲約 165 個樣本即 330 ms。
  **Numbers**: The Hann window sidelobe is about −31 dB, so stopband attenuation is capped at about −31 dB and lengthening is useless; for −60 dB one must use a Kaiser window (Kaiser 1974) or an equiripple design. With transition band Δf = 5 Hz and fs = 500 Hz, a Hann-window FIR has length about M ≈ 3.3×fs/Δf ≈ 330 taps, with delay about 165 samples, i.e. 330 ms.

### 心智模型 3：類比原型加雙線性變換，翹曲必須預先修正（Analog Prototype + Bilinear Transform）

- **學者 Scholar**：Butterworth 1930 提出最大平坦幅度濾波器；Cauer 1958 嘅橢圓函數濾波器理論做到最陡過渡帶。
  **Scholar**: Butterworth (1930) proposed the maximally flat magnitude filter; the elliptic-function filter theory of Cauer (1958) achieves the steepest transition band.
- **機制 Mechanism**：IIR 設計通常先揀類比原型（Butterworth、Chebyshev、elliptic、Bessel），再用雙線性變換 s = (2/Ts)(1−z⁻¹)/(1+z⁻¹) 映射到數位域。呢個映射將整個 s 左半平面壓入單位圓，所以穩定性自動保留；但頻率軸被 tan 函數非線性壓縮，越接近 fs/2 翹曲越嚴重，必須 prewarping。
  **Mechanism**: IIR design usually first chooses an analog prototype (Butterworth, Chebyshev, elliptic, Bessel), then maps it to the digital domain with the bilinear transform s = (2/Ts)(1−z⁻¹)/(1+z⁻¹). This mapping compresses the entire left half of the s-plane into the unit circle, so stability is automatically preserved; but the frequency axis is nonlinearly compressed by the tan function, warping becomes more severe closer to fs/2, and prewarping is essential.
- **BME 應用**：EEG 前端抗混疊之後嘅數位低通、ECG 診斷模式 0.5–40 Hz 帶通，慣常用 Butterworth 原型加雙線性變換，因為通帶平坦、行為可預測。
  **BME application**: The digital lowpass after anti-aliasing at an EEG front end, and the 0.5–40 Hz bandpass in ECG diagnostic mode, conventionally use a Butterworth prototype with the bilinear transform, because the passband is flat and the behaviour is predictable.
- **具體數字 Numbers**：fs = 250 Hz、想截止 40 Hz，預翹曲類比頻率 Ωa = 2fs·tan(π×40/250) = 500×tan(0.503) ≈ 500×0.550 = 275 rad/s，相當於 43.8 Hz，唔修正就會令實際截止頻率偏低約一成。
  **Numbers**: With fs = 250 Hz and a desired cutoff of 40 Hz, the prewarped analog frequency is Ωa = 2fs·tan(π×40/250) = 500×tan(0.503) ≈ 500×0.550 = 275 rad/s, equivalent to 43.8 Hz; without correction the actual cutoff frequency would be about one tenth too low.

### 心智模型 4：階數買斜率，同時買延遲同相位扭曲（Order Trades Slope for Delay）

- **學者 Scholar**：Chebyshev 1854 嘅多項式後來成為 Chebyshev 濾波器嘅數學基礎，容許通帶波紋換取更陡斜率。
  **Scholar**: The polynomials of Chebyshev (1854) later became the mathematical basis of the Chebyshev filter, allowing passband ripple in exchange for a steeper slope.
- **機制 Mechanism**：Butterworth 階數 n 每加一，阻帶斜率加約 6 dB/octave（20 dB/decade）；但群延遲上升，而且喺截止頻率附近延遲峰值越嚟越尖，相位越唔線性。Elliptic 容許通帶同阻帶雙邊等波紋，同階數下過渡帶最窄，但相位扭曲亦最嚴重。
  **Mechanism**: Each increase of one in the Butterworth order n adds about 6 dB/octave (20 dB/decade) to the stopband slope; but group delay rises, and near the cutoff frequency the delay peak becomes ever sharper and the phase ever less linear. Elliptic filters allow equiripple in both passband and stopband, giving the narrowest transition band at the same order, but also the most severe phase distortion.
- **BME 應用**：QRS 偵測（Pan 1985 同 Tompkins 1985 嘅經典演算法）用帶通突出 5–15 Hz 能量，階數唔使高；但誘發電位 evoked potential 要保留波形，寧願用低階或者零相位處理。
  **BME application**: QRS detection (the classic algorithms of Pan 1985 and Tompkins 1985) uses a bandpass to emphasise 5–15 Hz energy, and the order need not be high; but evoked potentials must preserve the waveform, so a low order or zero-phase processing is preferred.
- **具體數字 Numbers**：2 階 Butterworth 低通 fc = 40 Hz，喺 50 Hz 衰減只有約 6.2 dB；4 階約 10.4 dB；8 階約 18.1 dB。想單靠低通壓走 50 Hz 工頻係唔現實，必須加陷波。
  **Numbers**: A 2nd-order Butterworth lowpass with fc = 40 Hz attenuates at 50 Hz by only about 6.2 dB; 4th order about 10.4 dB; 8th order about 18.1 dB. Trying to suppress 50 Hz mains interference with a lowpass alone is unrealistic; a notch must be added.

### 心智模型 5：實現形式係數值問題，唔係數學問題（Realisation Is Numerics）

- **學者 Scholar**：Hamming 1977 強調數值計算入面「目的係洞察，唔係數字本身」，濾波器實現正係好例子。
  **Scholar**: Hamming (1977) emphasised that in numerical computation “the purpose is insight, not numbers themselves”, and filter realisation is a fine example.
- **機制 Mechanism**：同一個 H(z)，直接型 Direct Form I、II 同 SOS 串聯喺數學上等價，但有限精度下表現差好遠。高階多項式係數對量化極敏感，極點一移出單位圓就由穩定變發散。拆成二階節、合理配對極零點同排序，可以大幅降低捨入誤差累積。
  **Mechanism**: For the same H(z), Direct Form I, Direct Form II and cascaded SOS are mathematically equivalent, but perform very differently under finite precision. High-order polynomial coefficients are extremely sensitive to quantisation, and once a pole moves outside the unit circle the filter goes from stable to divergent. Splitting into second-order sections, sensibly pairing poles and zeros, and ordering them can greatly reduce accumulated rounding error.
- **BME 應用**：植入式裝置同穿戴式 ECG 晶片用定點運算，8 階 IIR 若用直接型實現，係數量化到 16-bit 就可能出現極限環 limit cycle 或者不穩定；SOS 形式係業界標準做法。
  **BME application**: Implantable devices and wearable ECG chips use fixed-point arithmetic; if an 8th-order IIR is realised in direct form, quantising the coefficients to 16-bit may produce limit cycles or instability; the SOS form is standard industry practice.
- **具體數字 Numbers**：Direct Form II 延遲元件數目係 max(len(b), len(a)) − 1，Direct Form I 係 len(b) + len(a) − 1；一個 4 階 IIR 前者用 4 個延遲，後者用 8 個，記憶體差一倍。
  **Numbers**: The number of delay elements in Direct Form II is max(len(b), len(a)) − 1, and in Direct Form I is len(b) + len(a) − 1; for a 4th-order IIR the former uses 4 delays and the latter 8, a twofold difference in memory.

```mermaid
mindmap
  root((Week 9 Filters))
    FIR
      Linear phase
      Always stable
      Long delay
    IIR
      Feedback poles
      Sharp transition
      Nonlinear phase
    BME use
      ECG QRS
      EEG alpha
      Notch 50 Hz
```

## 3 個根本分歧

### 分歧 1：即時監護應該用 IIR 定短 FIR？

- **IIR 派最強論點**：同樣頻率選擇性，4–6 階 Butterworth 群延遲只有約 4–8 個樣本，喺 500 Hz 下即 8–16 ms，滿足即時警報要求；運算量同功耗都低，適合電池供電嘅穿戴裝置。
  **Strongest IIR argument**: For the same frequency selectivity, a 4th–6th order Butterworth has group delay of only about 4–8 samples, i.e. 8–16 ms at 500 Hz, meeting real-time alarm requirements; computation and power consumption are both low, suiting battery-powered wearable devices.
- **FIR 派最強論點**：線性相位保證波形唔變形、永遠穩定、無極限環問題；延遲雖然大但係恆定同可預測，離線或者可容忍延遲嘅場景入面診斷可靠性更高。
  **Strongest FIR argument**: Linear phase guarantees the waveform is not deformed, it is always stable, and there is no limit-cycle problem; although the delay is large it is constant and predictable, giving higher diagnostic reliability in offline scenarios or those that can tolerate delay.
- **含意 Implication**：揀邊邊取決於延遲預算同波形保真邊個係硬約束。病人監護警報係延遲優先，診斷級波形量度係保真優先；考試題目若無講明場景，答案要寫明假設。
  **Implication**: Which side to choose depends on whether the delay budget or waveform fidelity is the hard constraint. Patient-monitoring alarms prioritise delay, diagnostic-grade waveform measurement prioritises fidelity; if an examination question does not state the scenario, the answer must state its assumption.

### 分歧 2：工頻干擾用陷波定用低通加共模抑制？

- **陷波派最強論點**：50 Hz 陷波可以做到 40 dB 以上衰減而幾乎唔影響 40 Hz 以下嘅 ECG 內容，一個二階節就解決問題，成本最低。
  **Strongest notch argument**: A 50 Hz notch can achieve more than 40 dB of attenuation while barely affecting ECG content below 40 Hz; a single second-order section solves the problem at the lowest cost.
- **反陷波派最強論點**：陷波會喺暫態時振鈴 ringing，電極移動或者 QRS 呢啲寬頻事件會激發 50 Hz 衰減振盪，偽裝成肌電噪聲；而且工頻頻率會漂移 ±0.5 Hz，窄陷波追唔上。更好嘅做法係提高前端共模抑制比 CMRR、改善電極接觸，再用自適應消噪。
  **Strongest anti-notch argument**: A notch rings during transients; broadband events such as electrode movement or the QRS excite a decaying 50 Hz oscillation that masquerades as electromyographic noise; moreover the mains frequency drifts by ±0.5 Hz, which a narrow notch cannot track. A better approach is to raise the front-end common-mode rejection ratio CMRR, improve electrode contact, and then use adaptive noise cancellation.
- **含意 Implication**：陷波係治標唔治本。臨床設備通常兩者並用：硬件 CMRR 做到 100 dB 以上，數位陷波只作最後防線，而且要俾用家開關，診斷模式下甚至預設關閉。
  **Implication**: A notch treats the symptom, not the cause. Clinical equipment usually uses both: hardware CMRR above 100 dB, with the digital notch only as a last line of defence, switchable by the user and even off by default in diagnostic mode.

### 分歧 3：離線分析用 filtfilt 零相位，定係承認相位延遲再修正？

- **filtfilt 派最強論點**：正反向各濾一次，相位完全抵銷，群延遲為零，波形時間位置準確；幅度響應平方，衰減 dB 數加倍，設計時階數減半就夠。
  **Strongest filtfilt argument**: Filtering once forward and once backward cancels the phase completely, group delay is zero, and waveform time positions are accurate; the magnitude response is squared and the attenuation in dB doubles, so halving the design order suffices.
- **謹慎派最強論點**：filtfilt 係非因果處理，未來樣本影響過去輸出，邊界效應 edge effects 會污染訊號兩端；而且有效階數加倍、過渡帶形狀改變，唔小心就會過度平滑 QRS 峰值，低估 R 波幅度。
  **Strongest cautious argument**: filtfilt is non-causal processing, future samples affect past outputs, and edge effects contaminate both ends of the signal; moreover the effective order doubles and the transition-band shape changes, so carelessness over-smooths the QRS peak and underestimates the R-wave amplitude.
- **含意 Implication**：離線研究可以用 filtfilt，但要報告有效階數、處理邊界（例如 padding 長度），而且唔可以將離線結果直接搬去即時系統宣稱同等表現。
  **Implication**: Offline research may use filtfilt, but must report the effective order and the boundary handling (for example the padding length), and must not carry offline results directly into a real-time system while claiming equal performance.

## 10 個深度問題

1. 點解對稱 FIR 必定線性相位，但 Type II（偶數長度對稱）永遠做唔到高通？用零點位置證明。
   Why must a symmetric FIR have linear phase, yet Type II (even length, symmetric) can never make a highpass? Prove it using zero positions.
2. Hann 窗 FIR 加長一倍，阻帶衰減同過渡帶各有咩變化？點解一個變一個唔變？
   If a Hann-window FIR is doubled in length, what happens respectively to stopband attenuation and transition band? Why does one change and the other not?
3. 極點 p = −0.9 嘅系統點解穩定又因果？收斂域 ROC 點揀先有呢個結論？
   Why is a system with pole p = −0.9 stable and causal? How must the region of convergence ROC be chosen to reach this conclusion?
4. 2 階 Butterworth 低通 fc = 40 Hz，50 Hz 工頻實際衰減幾多 dB？同陷波比差幾遠？
   For a 2nd-order Butterworth lowpass with fc = 40 Hz, how many dB is 50 Hz mains actually attenuated? How far short is that compared with a notch?
5. 陷波極點半徑 r 由 0.95 加到 0.99，頻寬、暫態時間、數值敏感度各點變？
   As the notch pole radius r increases from 0.95 to 0.99, how do bandwidth, transient time and numerical sensitivity each change?
6. 雙線性變換點解保證穩定性但扭曲頻率？fs = 250 Hz、fc = 100 Hz 時翹曲有幾嚴重？
   Why does the bilinear transform guarantee stability but distort frequency? At fs = 250 Hz and fc = 100 Hz, how severe is the warping?
7. Elliptic 同階數最陡，點解生物醫學訊號處理反而少用？量化相位代價。
   Elliptic filters are steepest at the same order, so why are they used less in biomedical signal processing? Quantify the phase cost.
8. 201 抽頭 FIR 延遲 200 ms 唔合格；若延遲預算 20 ms、fs = 500 Hz，FIR 最長幾多抽頭？選擇性犧牲幾多？
   A 201-tap FIR with 200 ms delay fails; if the delay budget is 20 ms and fs = 500 Hz, what is the maximum FIR length in taps? How much selectivity is sacrificed?
9. Direct Form II 點解慳延遲元件？SOS 串聯次序唔影響頻率響應，咁點解工程上仲要講排序？
   Why does Direct Form II save delay elements? SOS cascade order does not affect the frequency response, so why does engineering still talk about ordering?
10. filtfilt 令有效階數同衰減加倍，咁設計時應該點調整原型階數同截止頻率？邊界效應點處理？
   filtfilt doubles the effective order and attenuation, so how should the prototype order and cutoff frequency be adjusted in design? How are edge effects handled?

## Deep Dive 1 捲積與移動平均：最簡單嘅 FIR 都係低通 Convolution and Moving Average

FIR 濾波器嘅輸出係輸入同脈衝響應嘅捲積 convolution。呢條式係全章地基：所有 FIR 設計最後都係揀一組 h[n]，所有 IIR 都可以睇成無限長 h[n] 嘅捲積。

The output of an FIR filter is the convolution of the input with the impulse response. This equation is the foundation of the whole chapter: every FIR design ultimately chooses a set of h[n], and every IIR can be viewed as convolution with an infinitely long h[n].

$$y[n] = \sum_{k=0}^{M-1} h[k]\,x[n-k]$$

變量定義：x[n] 係輸入樣本，h[k] 係長度 M 嘅脈衝響應（即濾波器係數），y[n] 係輸出。傳遞函數係 h[n] 嘅 z 變換：

Variable definitions: x[n] is the input sample, h[k] is the impulse response of length M (i.e. the filter coefficients), and y[n] is the output. The transfer function is the z-transform of h[n]:

$$H(z) = \sum_{k=0}^{M-1} h[k]\,z^{-k}$$

**數值例 Worked example**：3 點移動平均 h = {1/3, 1/3, 1/3}，輸入 x = {1, 2, 3, 4}。逐點計：y[0] = 1/3 ≈ 0.333；y[1] = (1+2)/3 = 1；y[2] = (1+2+3)/3 = 2；y[3] = (2+3+4)/3 = 3；y[4] = (3+4)/3 = 7/3 ≈ 2.333。頻率響應 H(e^{jω}) = (1/3)(1 + 2cos ω)·e^{−jω}，幅度喺 ω = 0 時係 1，喺 ω = 2π/3 時係零，喺 ω = π 時係 1/3。所以佢係低通，但阻帶衰減好差，高頻只壓到 −9.5 dB。

**Worked example**: A 3-point moving average h = {1/3, 1/3, 1/3}, with input x = {1, 2, 3, 4}. Computing point by point: y[0] = 1/3 ≈ 0.333; y[1] = (1+2)/3 = 1; y[2] = (1+2+3)/3 = 2; y[3] = (2+3+4)/3 = 3; y[4] = (3+4)/3 = 7/3 ≈ 2.333. The frequency response is H(e^{jω}) = (1/3)(1 + 2cos ω)·e^{−jω}, with magnitude 1 at ω = 0, zero at ω = 2π/3, and 1/3 at ω = π. So it is a lowpass, but its stopband attenuation is poor, suppressing high frequencies only to −9.5 dB.

**真實案例 Real case**：Pan 1985 嘅 QRS 偵測演算法入面，移動平均積分器 moving-window integrator 用約 150 ms 闊度（fs = 200 Hz 時約 30 個樣本）將 QRS 能量攤開成一個峰，方便閾值偵測。呢度移動平均唔係用嚟「靚化」訊號，而係用嚟做特徵提取，延遲約 75 ms 喺偵測場景可以接受。

**Real case**: In the QRS detection algorithm of Pan 1985, the moving-window integrator uses a width of about 150 ms (about 30 samples at fs = 200 Hz) to spread the QRS energy into a single peak, facilitating threshold detection. Here the moving average is not used to “beautify” the signal but for feature extraction, and a delay of about 75 ms is acceptable in the detection scenario.

```python
import numpy as np

h = np.array([1/3, 1/3, 1/3])   # 3-point moving average
x = np.array([1.0, 2.0, 3.0, 4.0])
y = np.convolve(x, h)           # full convolution, length 6
print(y)                        # [0.333 1. 2. 3. 2.333 1.333]
# frequency response magnitude at omega = pi
w = np.pi
H = np.sum(h * np.exp(-1j * w * np.arange(3)))
print(abs(H))                   # 0.3333, only -9.54 dB
```

注意 np.convolve 俾全長輸出，y[5] = 4/3 係輸入結束後嘅尾巴；原題只計到 y[4] 係因為假設之後輸入為零但未寫出，考試時要講明邊界假設。

Note that np.convolve gives the full-length output, and y[5] = 4/3 is the tail after the input ends; the original question computes only to y[4] because it assumes the input is zero afterwards without writing this out, and in an examination the boundary assumption must be stated.

```mermaid
flowchart LR
  A[Input x n] --> B[Delay line]
  B --> C[Multiply by h k]
  C --> D[Sum all taps]
  D --> E[Output y n]
```

## Deep Dive 2 窗函數法：旁瓣封頂阻帶，長度決定過渡帶 Window Method

理想低通嘅脈衝響應係無限長 sinc 函數，截斷佢就等於乘窗，頻域就係同窗嘅頻譜捲積。窗頻譜主瓣闊度決定過渡帶，旁瓣高度決定阻帶波紋同衰減上限。呢個係窗函數法最重要嘅直覺：加長濾波器只會令主瓣變窄，旁瓣相對高度幾乎不變。

The impulse response of an ideal lowpass is an infinitely long sinc function; truncating it is equivalent to multiplying by a window, which in the frequency domain is convolution with the window spectrum. The main-lobe width of the window spectrum determines the transition band, and the sidelobe height determines the stopband ripple and the upper limit of attenuation. This is the most important intuition of the window method: lengthening the filter only narrows the main lobe, while the relative sidelobe height is almost unchanged.

| 窗 Window | 主瓣闊度 | 旁瓣水平 | 阻帶衰減約 |
|---|---|---|---|
| Rectangular 矩形 | 4π/M | −13 dB | 21 dB |
| Hann 漢寧 | 8π/M | −31 dB | 44 dB |
| Hamming 漢明 | 8π/M | −43 dB | 53 dB |
| Blackman 布萊克曼 | 12π/M | −58 dB | 74 dB |
| Kaiser 凱撒 | 可調 | 可調 | 可調至 60 dB 以上 |

要留意原題 Q2 嘅簡化講法：Hann 窗第一旁瓣約 −31 dB，原題將阻帶衰減講成約 −31 dB 封頂；更精確嘅教科書數字係 Hann 窗設計出嚟嘅 FIR 阻帶衰減約 44 dB，因為捲積之後波紋會再平均。考試跟原題答案 B，但做設計時要用上表嘅衰減值，唔好混淆「窗旁瓣」同「濾波器阻帶衰減」兩個概念。Kaiser 1974 提出嘅 Kaiser 窗用參數 β 連續調節主瓣同旁瓣取捨，係窗函數法入面最實用嘅一個。

Note the simplified statement in original question Q2: the first sidelobe of the Hann window is about −31 dB, and the original question describes the stopband attenuation as capped at about −31 dB; the more precise textbook figure is that an FIR designed with a Hann window has stopband attenuation of about 44 dB, because after convolution the ripple is further averaged. In the examination follow the original answer B, but in design use the attenuation values in the table above, and do not confuse the two concepts of “window sidelobe” and “filter stopband attenuation”. The Kaiser window proposed by Kaiser 1974 uses the parameter β to adjust the main-lobe/sidelobe trade-off continuously, and is the most practical of the window methods.

**數值例**：fs = 500 Hz，要過渡帶 10 Hz、阻帶衰減 50 dB。Hann 衰減唔夠，要 Hamming 或者 Kaiser；Hamming 主瓣 8π/M 對應過渡帶約 3.3×fs/M，解 M ≈ 3.3×500/10 = 165 抽頭，延遲 82 個樣本即 164 ms。若延遲唔容許，就要轉 IIR 或者放寬規格，呢個就係設計取捨嘅量化講法。

**Numerical example**: fs = 500 Hz, requiring a 10 Hz transition band and 50 dB stopband attenuation. Hann attenuation is insufficient, so Hamming or Kaiser is needed; the Hamming main lobe 8π/M corresponds to a transition band of about 3.3×fs/M, giving M ≈ 3.3×500/10 = 165 taps, with delay 82 samples, i.e. 164 ms. If that delay is not allowed, one must switch to IIR or relax the specification; this is the quantitative way to state a design trade-off.

**真實案例**：EEG alpha 節律（8–13 Hz）功率估計常用窗函數法 FIR 帶通做離線分析，因為線性相位唔會扭曲 alpha 同 theta 之間嘅相位耦合；延遲幾百毫秒喺離線場景無所謂。

**Real case**: Power estimation of the EEG alpha rhythm (8–13 Hz) commonly uses a window-method FIR bandpass for offline analysis, because linear phase does not distort the phase coupling between alpha and theta; a delay of several hundred milliseconds does not matter offline.

```mermaid
graph TD
  A[Ideal sinc response] --> B[Multiply by window]
  B --> C[Main lobe width]
  B --> D[Sidelobe level]
  C --> E[Transition band]
  D --> F[Stopband attenuation]
```

## Deep Dive 3 IIR 原型比較：Butterworth、Chebyshev、Elliptic、Bessel Prototype Trade-offs

Butterworth 1930 嘅設計追求通帶最大平坦，幅度平方響應有閉式表達：

The design of Butterworth 1930 pursues maximal flatness in the passband, and the squared magnitude response has a closed-form expression:

$$|H(j\Omega)|^2 = \frac{1}{1 + (\Omega/\Omega_c)^{2n}}$$

變量定義：Ω 係類比角頻率，Ωc 係截止角頻率（−3 dB 點），n 係階數。**數值例**：n = 2、fc = 40 Hz，喺 f = 50 Hz 時 |H|² = 1/(1+(50/40)^4) = 1/(1+2.441) = 0.291，|H| = 0.539，即衰減 20·log10(0.539) ≈ −5.4 dB（用數位雙線性版本約 −6.2 dB，視乎預翹曲）。即係 50 Hz 工頻仲剩低過一半幅度，完全唔能夠靠 2 階低通清除，呢個就係原題 Q10 答案 B 嘅量化理由。

Variable definitions: Ω is the analog angular frequency, Ωc is the cutoff angular frequency (the −3 dB point), and n is the order. **Numerical example**: n = 2, fc = 40 Hz, at f = 50 Hz |H|² = 1/(1+(50/40)^4) = 1/(1+2.441) = 0.291, |H| = 0.539, i.e. attenuation 20·log10(0.539) ≈ −5.4 dB (about −6.2 dB for the digital bilinear version, depending on prewarping). That is, more than half the amplitude of the 50 Hz mains remains, and it absolutely cannot be removed by a 2nd-order lowpass; this is the quantitative reason for answer B to original question Q10.

Chebyshev 用通帶等波紋換更陡斜率；elliptic（Cauer 1958）通帶阻帶雙邊等波紋，同階數過渡帶最窄；Bessel 追求群延遲最平坦，幅度斜率最緩，但波形保真最好。四者同階數排序：過渡帶陡峭程度 elliptic > Chebyshev > Butterworth > Bessel；相位線性程度啱啱相反。

Chebyshev trades passband equiripple for a steeper slope; elliptic (Cauer 1958) has equiripple in both passband and stopband and the narrowest transition band at the same order; Bessel pursues the flattest group delay, with the gentlest magnitude slope but the best waveform fidelity. Ranking the four at the same order: transition-band steepness elliptic > Chebyshev > Butterworth > Bessel; phase linearity is exactly the reverse.

**真實案例**：ECG 監護模式（monitor mode）常用 0.5–40 Hz 帶通，犧牲 ST 段準確度換取噪聲抑制；診斷模式（diagnostic mode）用 0.05–150 Hz，保留低頻 ST 資訊。兩者都多數用 Butterworth 型 IIR，唔用 elliptic，就係因為通帶波紋會直接改寫 ST 段水平，誤導缺血判斷。

**Real case**: ECG monitor mode commonly uses a 0.5–40 Hz bandpass, sacrificing ST-segment accuracy for noise suppression; diagnostic mode uses 0.05–150 Hz, preserving low-frequency ST information. Both mostly use Butterworth-type IIR rather than elliptic, precisely because passband ripple would directly rewrite the ST-segment level and mislead ischaemia judgement.

```mermaid
classDiagram
  class IIRPrototype
  class Butterworth
  class Chebyshev
  class Elliptic
  class Bessel
  IIRPrototype <|-- Butterworth
  IIRPrototype <|-- Chebyshev
  IIRPrototype <|-- Elliptic
  IIRPrototype <|-- Bessel
```

## Deep Dive 4 群延遲與線性相位：波形點解會變形 Group Delay and Phase Distortion

群延遲定義為相位對角頻率微分嘅負值：

Group delay is defined as the negative derivative of phase with respect to angular frequency:

$$\tau_g(\omega) = -\frac{d\,\angle H(e^{j\omega})}{d\omega}$$

變量定義：∠H(e^{jω}) 係相位響應（弧度），ω 係數位角頻率（rad/sample），τg 單位係樣本，除以 fs 就係秒。線性相位 ∠H = −ωτ 時 τg = τ 恆定，所有頻率一齊遲到，波形只係平移唔變形。IIR 嘅 τg 隨頻率變，QRS 嘅高頻成分同 T 波嘅低頻成分遲到時間唔同，波形就被拉扯變形。

Variable definitions: ∠H(e^{jω}) is the phase response (radians), ω is the digital angular frequency (rad/sample), and τg is in samples, divided by fs to give seconds. With linear phase ∠H = −ωτ, τg = τ is constant, all frequencies arrive late together, and the waveform is merely shifted, not deformed. The τg of an IIR varies with frequency, so the high-frequency components of the QRS and the low-frequency components of the T wave arrive at different times and the waveform is pulled out of shape.

**數值例**：201 抽頭線性相位 FIR，τg = (201−1)/2 = 100 個樣本，fs = 500 Hz 時即 200 ms。預算 20 ms 即 10 個樣本，所以 FIR 長度上限 M ≤ 21。21 抽頭 Hann 窗 FIR 過渡帶約 3.3×500/21 ≈ 79 Hz，根本分唔開 QRS 能量同肌電噪聲。結論：即時監護要用 IIR（4 階 Butterworth 帶通群延遲約 4–8 個樣本即 8–16 ms），或者接受延遲做離線分析，兩者唔可以同時要晒。

**Numerical example**: A 201-tap linear-phase FIR has τg = (201−1)/2 = 100 samples, i.e. 200 ms at fs = 500 Hz. A budget of 20 ms is 10 samples, so the FIR length limit is M ≤ 21. A 21-tap Hann-window FIR has transition band about 3.3×500/21 ≈ 79 Hz, and simply cannot separate QRS energy from electromyographic noise. Conclusion: real-time monitoring must use IIR (a 4th-order Butterworth bandpass has group delay about 4–8 samples, i.e. 8–16 ms), or accept the delay and do offline analysis; the two cannot be had at once.

**真實案例**：心臟起搏器感知電路要喺幾十毫秒內判斷係咪真 R 波，延遲直接影響起搏時序，所以用低階 IIR 或者模擬濾波；相反，Holter 24 小時記錄離線分析可以用長 FIR 加 filtfilt，保真優先。

**Real case**: A cardiac pacemaker sensing circuit must decide within tens of milliseconds whether a beat is a true R wave, and delay directly affects pacing timing, so it uses low-order IIR or analog filtering; conversely, offline analysis of a 24-hour Holter recording can use a long FIR plus filtfilt, prioritising fidelity.

```mermaid
sequenceDiagram
  participant S as ECG signal
  participant F as Filter
  participant D as Detector
  S->>F: raw samples
  F->>F: apply coefficients
  F->>D: filtered samples delayed
  D->>D: threshold decision
```

## Deep Dive 5 陷波設計與雙線性變換：50/60 Hz 工頻點處理 Notch Design and Bilinear Transform

二階陷波傳遞函數，零點喺單位圓上、極點同角度半徑 r：

The second-order notch transfer function, with zeros on the unit circle and poles at the same angle with radius r:

$$H(z) = G\,\frac{1 - 2\cos\omega_0\,z^{-1} + z^{-2}}{1 - 2r\cos\omega_0\,z^{-1} + r^2 z^{-2}}$$

變量定義：ω0 = 2πf0/fs 係陷波角頻率，r ∈ (0,1) 控制頻寬，G 係歸一化增益令通帶增益約為 1。**數值例**：EEG fs = 250 Hz 去 60 Hz，ω0 = 2π×60/250 = 1.508 rad，cos ω0 ≈ 0.063。揀 Q = 30，頻寬 BW = 60/30 = 2 Hz，r ≈ 1 − π·BW/fs = 1 − π×2/250 ≈ 0.975。alpha 節律 8–13 Hz 距離陷波好遠，幅度影響低過 0.1 dB；60 Hz 處衰減理論上無限深，實際受係數量化限制約 40–60 dB。

Variable definitions: ω0 = 2πf0/fs is the notch angular frequency, r ∈ (0,1) controls the bandwidth, and G is a normalising gain making the passband gain about 1. **Numerical example**: EEG at fs = 250 Hz removing 60 Hz gives ω0 = 2π×60/250 = 1.508 rad, cos ω0 ≈ 0.063. Choosing Q = 30, the bandwidth BW = 60/30 = 2 Hz, and r ≈ 1 − π·BW/fs = 1 − π×2/250 ≈ 0.975. The alpha rhythm at 8–13 Hz is far from the notch, with magnitude effect below 0.1 dB; attenuation at 60 Hz is theoretically infinitely deep, in practice limited by coefficient quantisation to about 40–60 dB.

雙線性變換同預翹曲：

The bilinear transform and prewarping:

$$s = \frac{2}{T_s}\cdot\frac{1-z^{-1}}{1+z^{-1}}, \qquad \Omega_a = \frac{2}{T_s}\tan\frac{\omega_d T_s}{2}$$

變量定義：Ts = 1/fs 係採樣周期，ωd 係想要嘅數位截止角頻率，Ωa 係設計類比原型時要用嘅預翹曲頻率。**數值例**：fs = 250 Hz、fc = 100 Hz，ωd = 2π×100/250 = 2.513 rad，Ωa = 500×tan(1.257) = 500×3.078 = 1539 rad/s，即 245 Hz，接近 fs 本身，翹曲極嚴重；唔預翹曲嘅話實際截止會低好多。相反 fc = 40 Hz 時 Ωa 相當於 43.8 Hz，誤差約一成，仍然唔可以忽略。

Variable definitions: Ts = 1/fs is the sampling period, ωd is the desired digital cutoff angular frequency, and Ωa is the prewarped frequency to use when designing the analog prototype. **Numerical example**: fs = 250 Hz, fc = 100 Hz, ωd = 2π×100/250 = 2.513 rad, Ωa = 500×tan(1.257) = 500×3.078 = 1539 rad/s, i.e. 245 Hz, close to fs itself, so warping is extremely severe; without prewarping the actual cutoff would be much lower. Conversely at fc = 40 Hz, Ωa corresponds to 43.8 Hz, an error of about one tenth, still not negligible.

```python
import numpy as np
from scipy.signal import iirnotch, butter, sosfiltfilt

fs = 250.0
# 60 Hz notch, Q = 30 -> bandwidth 2 Hz, preserves 8-13 Hz alpha
b, a = iirnotch(60.0, Q=30.0, fs=fs)
print(b, a)
# offline zero-phase Butterworth lowpass, prototype order 4
sos = butter(4, 40.0, btype="low", fs=fs, output="sos")
# sosfiltfilt doubles effective order to 8, zero phase
# x_filt = sosfiltfilt(sos, x)
```

**真實案例**：香港電網係 50 Hz，本地 ECG/EEG 設備陷波設 50 Hz；同一部機出口去北美就要改 60 Hz，仲要處理 100/120 Hz 諧波。原題短答 Q4 用 60 Hz、fs = 250 Hz 做例子，原理同 50 Hz 完全一樣，只係 ω0 唔同。

**Real case**: Hong Kong's power grid is 50 Hz, so local ECG/EEG equipment sets the notch at 50 Hz; the same machine exported to North America must be changed to 60 Hz, and must also handle 100/120 Hz harmonics. Original short-answer question Q4 uses 60 Hz at fs = 250 Hz as its example; the principle is exactly the same as for 50 Hz, only ω0 differs.

```mermaid
stateDiagram-v2
  [*] --> Raw
  Raw --> Notched: apply notch
  Notched --> Bandpassed: apply bandpass
  Bandpassed --> Detected: threshold
  Detected --> [*]
```

## 詳解 1 Type II FIR 點解做唔到高通

Type I：M 奇數、h[n] = h[M−1−n] 對稱；Type II：M 偶數、對稱。兩者都線性相位，群延遲 (M−1)/2。分別喺 ω = π（z = −1）處：H(e^{jπ}) = Σ h[n](−1)^n。M 偶數對稱時，第 n 項同第 M−1−n 項係數相等但 (−1) 冪次相反，逐對抵銷，總和必為零。所以 Type II 喺 Nyquist 頻率必有零點，高通同帶阻要求 ω = π 處增益非零，永遠做唔到；只能做低通同帶通。Type I 無呢個限制，四種濾波器都做到，呢個係原題 Q9 答案 B 背後嘅完整理由：Type I 永遠真嘅只有線性相位。

Type I: M odd, h[n] = h[M−1−n] symmetric; Type II: M even, symmetric. Both have linear phase with group delay (M−1)/2. The difference is at ω = π (z = −1): H(e^{jπ}) = Σ h[n](−1)^n. When M is even and symmetric, term n and term M−1−n have equal coefficients but opposite powers of (−1), cancelling in pairs, so the sum must be zero. Hence Type II necessarily has a zero at the Nyquist frequency, and since highpass and bandstop filters require non-zero gain at ω = π, it can never make them; it can only make lowpass and bandpass filters. Type I has no such restriction and can make all four filter types; this is the complete reasoning behind answer B to original question Q9: the only thing always true of Type I is linear phase.

**計算驗證**：M = 4，h = {a, b, b, a}，H(e^{jπ}) = a − b + b − a = 0，同 a、b 取值無關，證明完畢。

**Computational verification**: M = 4, h = {a, b, b, a}, H(e^{jπ}) = a − b + b − a = 0, independent of the values of a and b, completing the proof.

## 詳解 2 Hann 窗加長一倍嘅效果

窗頻譜主瓣闊度約 8π/M，M 加倍主瓣減半，過渡帶跟住減半；旁瓣相對高度由窗形狀決定，Hann 約 −31 dB，M 加倍幾乎不變。所以阻帶衰減封頂（原題 Q2 答案 B），過渡帶變窄。想要同時改善兩者，要換窗（Hamming 旁瓣 −43 dB、Blackman −58 dB）或者用 Kaiser 1974 嘅可調窗、Parks 1972 等波紋設計，代價係主瓣更闊或者設計更複雜。

The window spectrum main-lobe width is about 8π/M; doubling M halves the main lobe and the transition band halves with it; the relative sidelobe height is determined by the window shape, about −31 dB for Hann, and is almost unchanged when M doubles. Hence stopband attenuation is capped (answer B to original question Q2) while the transition band narrows. To improve both at once, change the window (Hamming sidelobe −43 dB, Blackman −58 dB) or use the adjustable window of Kaiser 1974 or the equiripple design of Parks 1972, at the price of a wider main lobe or a more complex design.

**計算**：fs = 500 Hz，Hann FIR M = 101 時過渡帶約 3.3×500/101 ≈ 16.3 Hz；M = 201 時約 8.2 Hz；兩者阻帶衰減都約 44 dB（窗旁瓣 −31 dB）。延遲由 50 個樣本（100 ms）加到 100 個樣本（200 ms），呢個就係加長嘅隱藏成本。

**Calculation**: fs = 500 Hz; a Hann FIR with M = 101 has transition band about 3.3×500/101 ≈ 16.3 Hz; with M = 201 about 8.2 Hz; both have stopband attenuation about 44 dB (window sidelobe −31 dB). Delay increases from 50 samples (100 ms) to 100 samples (200 ms); this is the hidden cost of lengthening.

## 詳解 3 極點 −0.9 嘅穩定性同因果性

H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹)，零點 z = 0.5，極點 z = −0.9。|p| = 0.9 < 1，極點喺單位圓入面。若收斂域 ROC 揀 |z| > 0.9（最外極點以外），系統因果，而且 ROC 包含單位圓，所以 BIBO 穩定，答案 A。若 ROC 揀 |z| < 0.9，系統非因果而且唔穩定。同一個 H(z) 表達式可以對應唔同系統，ROC 先係完整規格，考試寫答案要講明假設因果。

H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹), with zero z = 0.5 and pole z = −0.9. |p| = 0.9 < 1, so the pole is inside the unit circle. If the region of convergence ROC is chosen as |z| > 0.9 (outside the outermost pole), the system is causal, and the ROC includes the unit circle, so it is BIBO stable: answer A. If the ROC is chosen as |z| < 0.9, the system is non-causal and unstable. The same H(z) expression can correspond to different systems; the ROC is the complete specification, and an examination answer must state the causality assumption.

**計算**：脈衝響應 h[n] 含 (−0.9)^n 項，n = 22 時 0.9^22 ≈ 0.098，衰減到約一成；n = 44 時約 0.01。時間常數 τ = 1/|ln 0.9| ≈ 9.5 個樣本，同是非題 Q3 講嘅「幾倍時間常數後近乎零」一致。

**Calculation**: The impulse response h[n] contains a (−0.9)^n term; at n = 22, 0.9^22 ≈ 0.098, decayed to about one tenth; at n = 44 about 0.01. The time constant τ = 1/|ln 0.9| ≈ 9.5 samples, consistent with “nearly zero after a few time constants” in true/false question Q3.

## 詳解 4 2 階 Butterworth 低通壓 50 Hz 有幾多

用 Deep Dive 3 公式，n = 2、fc = 40 Hz、f = 50 Hz：|H| = 1/√(1+(50/40)^4) = 1/√3.441 = 0.539，即 −5.4 dB，工頻幅度剩低 54%。就算升到 4 階：|H| = 1/√(1+1.25^8) = 1/√(1+5.96) = 0.379，即 −8.4 dB；8 階：1.25^16 ≈ 35.5，|H| ≈ 0.166，即 −15.6 dB。相比之下，一個 r = 0.98 嘅陷波喺 50 Hz 可以做到 −40 dB 以上，而對 40 Hz 以下 ECG 內容影響低過 0.5 dB。結論同原題 Q10 答案 B 一致：低通喺過渡帶入面只有有限衰減，唔會「因為 50 > 40 就完全消失」，呢個係初學者最常見嘅誤解。

Using the Deep Dive 3 formula, n = 2, fc = 40 Hz, f = 50 Hz: |H| = 1/√(1+(50/40)^4) = 1/√3.441 = 0.539, i.e. −5.4 dB, leaving 54% of the mains amplitude. Even rising to 4th order: |H| = 1/√(1+1.25^8) = 1/√(1+5.96) = 0.379, i.e. −8.4 dB; 8th order: 1.25^16 ≈ 35.5, |H| ≈ 0.166, i.e. −15.6 dB. By comparison, a notch with r = 0.98 can achieve more than −40 dB at 50 Hz, while affecting ECG content below 40 Hz by less than 0.5 dB. The conclusion matches answer B to original question Q10: a lowpass has only finite attenuation inside its transition band and does not “disappear completely because 50 > 40”; this is the most common beginner misconception.

## 詳解 5 陷波 r 由 0.95 到 0.99

頻寬約 BW ≈ (1−r)/π × fs。fs = 250 Hz：r = 0.95 時 BW ≈ 0.05/π×250 ≈ 4.0 Hz，Q = 50/4 = 12.5；r = 0.99 時 BW ≈ 0.8 Hz，Q ≈ 62.5。暫態時間常數約 1/(1−r) 個樣本：r = 0.95 時 20 個樣本即 80 ms；r = 0.99 時 100 個樣本即 400 ms，電極移動後振鈴拖好耐。數值敏感度方面，極點越近單位圓，係數量化誤差越容易將極點推出單位圓或者令陷波頻率漂移；定點實現通常 r 唔會高過 0.98。工程取捨：工頻漂移 ±0.5 Hz 嘅電網，BW 至少要 2 Hz 先追得住，r ≈ 0.975 係常見折衷。

The bandwidth is about BW ≈ (1−r)/π × fs. At fs = 250 Hz: r = 0.95 gives BW ≈ 0.05/π×250 ≈ 4.0 Hz, Q = 50/4 = 12.5; r = 0.99 gives BW ≈ 0.8 Hz, Q ≈ 62.5. The transient time constant is about 1/(1−r) samples: r = 0.95 gives 20 samples, i.e. 80 ms; r = 0.99 gives 100 samples, i.e. 400 ms, so ringing drags on for a long time after electrode movement. As for numerical sensitivity, the closer the pole is to the unit circle, the more easily coefficient quantisation error pushes the pole outside the unit circle or makes the notch frequency drift; in fixed-point realisation r is usually no higher than 0.98. Engineering trade-off: on a grid where the mains drifts by ±0.5 Hz, BW must be at least 2 Hz to track it, and r ≈ 0.975 is a common compromise.

## 詳解 6 雙線性變換嘅穩定性同翹曲

雙線性變換將 s 平面左半部一對一映射入單位圓入面、虛軸映射到單位圓，所以類比穩定（極點喺左半平面）必然數位穩定，無混疊 aliasing 問題。代價係頻率軸非線性：Ωa = 2fs·tan(πf/fs)。fs = 250 Hz、f = 100 Hz 時 tan(π×100/250) = tan(72°) = 3.078，Ωa 相當於 245 Hz，翹曲超過一倍；f = 40 Hz 時相當於 43.8 Hz，誤差約 9.5%；f = 10 Hz 時相當於 10.05 Hz，誤差 0.5%。規律：截止頻率低過 fs/10 時翹曲可忽略，接近 fs/2 時必須預翹曲。是非題 Q2 答案 False 就係呢個道理：形狀唔會原封不動保留。

The bilinear transform maps the left half of the s-plane one-to-one into the interior of the unit circle and the imaginary axis onto the unit circle, so analog stability (poles in the left half-plane) necessarily implies digital stability, with no aliasing problem. The price is a nonlinear frequency axis: Ωa = 2fs·tan(πf/fs). At fs = 250 Hz and f = 100 Hz, tan(π×100/250) = tan(72°) = 3.078, Ωa corresponds to 245 Hz, warping of more than twofold; at f = 40 Hz it corresponds to 43.8 Hz, an error of about 9.5%; at f = 10 Hz it corresponds to 10.05 Hz, an error of 0.5%. Rule: when the cutoff frequency is below fs/10 warping is negligible, and near fs/2 prewarping is essential. Answer False to true/false question Q2 is exactly this point: the shape is not preserved unchanged.

## 詳解 7 Elliptic 最陡但少用嘅量化理由

同規格（過渡帶、衰減）下所需階數：elliptic 最低，Chebyshev 次之，Butterworth 最高。例如通帶波紋 0.5 dB、阻帶衰減 40 dB、過渡比 1.5 倍，elliptic 約 4 階、Chebyshev 約 5 階、Butterworth 約 7 階。但 elliptic 通帶波紋直接改寫訊號幅度，群延遲喺通帶邊緣有尖峰，QRS 呢啲寬頻波形嘅唔同頻率成分延遲差可以達十幾個樣本，波形明顯變形。生物醫學訊號嘅診斷資訊喺波形形態入面，幅度波紋 0.5 dB 即約 6% 幅度誤差，ST 段量度容忍度通常係 0.1 mV 量級，根本接受唔到。所以 BME 寧願用高啲階數嘅 Butterworth 或者線性相位 FIR，換取平坦通帶同可預測相位，呢個係原題短答 Q2 嘅核心。

For the same specification (transition band, attenuation), the required order is lowest for elliptic, next for Chebyshev, and highest for Butterworth. For example, with 0.5 dB passband ripple, 40 dB stopband attenuation and a transition ratio of 1.5, elliptic needs about 4th order, Chebyshev about 5th, and Butterworth about 7th. But elliptic passband ripple directly rewrites signal amplitude, group delay peaks at the passband edge, and the different frequency components of a broadband waveform such as the QRS can differ in delay by more than a dozen samples, visibly deforming the waveform. The diagnostic information in biomedical signals lies in waveform morphology; 0.5 dB of amplitude ripple is about 6% amplitude error, while ST-segment measurement tolerance is usually of order 0.1 mV, which is simply unacceptable. Hence BME prefers a higher-order Butterworth or a linear-phase FIR in exchange for a flat passband and predictable phase; this is the core of original short-answer question Q2.

## 詳解 8 延遲預算下嘅 FIR 長度上限

預算 20 ms、fs = 500 Hz，即 10 個樣本。線性相位 FIR 群延遲 (M−1)/2 ≤ 10，解 M ≤ 21 抽頭。21 抽頭 Hann 窗過渡帶約 3.3×500/21 ≈ 79 Hz，阻帶衰減約 44 dB；即係話連 40 Hz 低通同 50 Hz 工頻都分唔開。201 抽頭版本延遲 100 個樣本即 200 ms，超預算十倍，唔合格（原題短答 Q3）。出路三條：一、用 4–6 階 IIR Butterworth，延遲 8–16 ms，接受非線性相位；二、放寬延遲預算做離線處理；三、用最小相位 FIR 減少延遲但犧牲線性相位。即時 QRS 偵測通常揀一，因為偵測靠幅度閾值，相位變形影響細。

The budget is 20 ms at fs = 500 Hz, i.e. 10 samples. Linear-phase FIR group delay (M−1)/2 ≤ 10 gives M ≤ 21 taps. A 21-tap Hann-window transition band is about 3.3×500/21 ≈ 79 Hz with stopband attenuation about 44 dB; that is, it cannot even separate a 40 Hz lowpass from 50 Hz mains. The 201-tap version delays by 100 samples, i.e. 200 ms, ten times over budget, and fails (original short-answer question Q3). There are three ways out: first, use a 4th–6th order IIR Butterworth with 8–16 ms delay, accepting nonlinear phase; second, relax the delay budget and process offline; third, use a minimum-phase FIR to reduce delay but sacrifice linear phase. Real-time QRS detection usually chooses the first, because detection relies on an amplitude threshold and phase deformation has little effect.

## 詳解 9 Direct Form II 同 SOS 排序

Direct Form I 分別儲存輸入延遲線同輸出延遲線，共 len(b) + len(a) − 1 個延遲；Direct Form II 將兩條延遲線合併成一條狀態鏈，只需 max(len(b), len(a)) − 1 個，係典範形式 canonical form，記憶體最少（原題 Q7 答案 B）。SOS 串聯 H(z) = H1(z)·H2(z)·…·HK(z)，乘法可交換，總頻率響應同次序無關（是非題 Q5 答案 True）。但有限精度下次序影響捨入噪聲同中間訊號動態範圍：高 Q 節（極點近單位圓）放邊度、極零點點配對，會影響溢出同噪聲增益。常見做法係將高 Q 節放後面並做增益分配 scaling，令每節輸出唔好溢出。數學等價唔等於工程等價，呢個係 Hamming 1977 式嘅教訓。

Direct Form I stores the input delay line and output delay line separately, totalling len(b) + len(a) − 1 delays; Direct Form II merges the two delay lines into one state chain, needing only max(len(b), len(a)) − 1, the canonical form with least memory (answer B to original question Q7). An SOS cascade H(z) = H1(z)·H2(z)·…·HK(z) has commutative multiplication, so the overall frequency response is independent of order (answer True to true/false question Q5). But under finite precision, order affects rounding noise and the dynamic range of intermediate signals: where a high-Q section (pole near the unit circle) is placed, and how poles and zeros are paired, affect overflow and noise gain. Common practice puts high-Q sections later and applies gain scaling so that each section's output does not overflow. Mathematical equivalence is not engineering equivalence; this is a Hamming 1977-style lesson.

## 詳解 10 filtfilt 嘅階數同截止頻率調整

filtfilt 正反向各濾一次，總幅度響應係 |H|²，dB 衰減加倍，有效階數加倍，相位抵銷為零（是非題 Q4 答案 True）。設計調整：想要最終 8 階效果，原型用 4 階就夠；想要最終 −3 dB 點喺 fc，原型截止要略為提高，因為 |H(fc)|² = 0.5 對應單程 |H| = 0.707 即 −3 dB 點正好係原型 fc，實際上最終 −3 dB 點會比原型 fc 低少少，精確設計要用修正因子。邊界效應處理：訊號兩端用反射 padding 延長（例如 padlen 取 3 倍濾波器長度），濾完再裁走，減少起始暫態污染。仲要記住 filtfilt 非因果，唔可以用喺即時系統，報告方法時要寫明。

filtfilt filters once forward and once backward, so the overall magnitude response is |H|², attenuation in dB doubles, effective order doubles, and phase cancels to zero (answer True to true/false question Q4). Design adjustment: for a final 8th-order effect a 4th-order prototype suffices; for the final −3 dB point to be at fc, the prototype cutoff must be raised slightly, because |H(fc)|² = 0.5 corresponds to a single-pass |H| = 0.707, i.e. the −3 dB point is exactly the prototype fc, and in fact the final −3 dB point will be slightly below the prototype fc, so precise design uses a correction factor. Handling edge effects: extend both ends of the signal with reflection padding (for example padlen of 3 times the filter length), filter, then trim it away, reducing contamination from the starting transient. Remember also that filtfilt is non-causal and cannot be used in a real-time system, and this must be stated when reporting methods.

```mermaid
flowchart TD
  A[Choose prototype order] --> B[Forward filter]
  B --> C[Reverse signal]
  C --> D[Filter again]
  D --> E[Reverse back]
  E --> F[Zero phase output]
```

## 原版自測題目與完整答案 Original Quiz with Full Answers

### 選擇題 Multiple Choice（10 題，每題 2 分，共 20 分）

**Q1. 關於 FIR 邊句真？** A 對稱 h[n] 必線性相位；B 永遠穩定；C 同階數乘法少過 IIR；D 無法陡峭衰減。

**Q1. Which statement about FIR is true?** A A symmetric h[n] must have linear phase; B Always stable; C Fewer multiplications than IIR at the same order; D Cannot attenuate steeply.
**答案 A（B 亦真，但題目要最核心嗰句）**：對稱或反對稱 FIR 相位嚴格線性；極點全喺原點所以永遠 BIBO 穩定；但同等選擇性下 FIR 通常要用更多乘法，C 錯；D 錯在加長就可以陡峭，只係延遲大。

**Answer A (B is also true, but the question asks for the most central statement)**: A symmetric or antisymmetric FIR has strictly linear phase; all its poles are at the origin so it is always BIBO stable; but for equal selectivity an FIR usually needs more multiplications, so C is wrong; D is wrong because lengthening does make it steep, only with large delay.

**Q2. Hann 窗旁瓣約 −31 dB，窗法 FIR 阻帶衰減約幾多？** A −13 dB；B −31 dB 受窗限制；C −41 dB；D −58 dB。

**Q2. The Hann window sidelobe is about −31 dB; what is the stopband attenuation of a window-method FIR?** A −13 dB; B −31 dB, limited by the window; C −41 dB; D −58 dB.
**答案 B**：旁瓣水平封頂阻帶表現，加長只窄主瓣唔改善旁瓣。精確設計值見 Deep Dive 2 表格，考試跟題目簡化數字。

**Answer B**: The sidelobe level caps stopband performance; lengthening only narrows the main lobe and does not improve the sidelobes. For precise design values see the Deep Dive 2 table; in the examination follow the question's simplified numbers.

**Q3. H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹)，極點 z = −0.9，系統係？** A 穩定因果；B 不穩定因果；C 穩定非因果；D 不穩定非因果。

**Q3. H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹), pole z = −0.9; the system is?** A Stable and causal; B Unstable and causal; C Stable and non-causal; D Unstable and non-causal.
**答案 A**：|p| = 0.9 < 1，ROC 揀 |z| > 0.9 即因果兼穩定，推導見詳解 3。

**Answer A**: |p| = 0.9 < 1, and choosing the ROC as |z| > 0.9 gives causality and stability together; see Detailed Solution 3 for the derivation.

**Q4. Butterworth 低通階數 n 增加時？** A 波紋增加；B 通帶保持平坦、過渡帶變窄；C 相位變線性；D 群延遲減少。

**Q4. When the Butterworth lowpass order n increases?** A Ripple increases; B The passband stays flat and the transition band narrows; C Phase becomes linear; D Group delay decreases.
**答案 B**：最大平坦性質保留，斜率約 6n dB/octave；相位仍然非線性，群延遲反而增加同更唔平坦。

**Answer B**: Maximal flatness is preserved and the slope is about 6n dB/octave; phase remains nonlinear, and group delay instead increases and becomes less flat.

**Q5. 陷波零點喺 e^{±jω0}，窄陷波極點放邊？** A 原點；B 單位圓上同位置；C 單位圓內 r·e^{±jω0}，r 接近 1；D z = 1。

**Q5. Notch zeros are at e^{±jω0}; where are the poles of a narrow notch placed?** A At the origin; B At the same position on the unit circle; C Inside the unit circle at r·e^{±jω0}, with r close to 1; D At z = 1.
**答案 C**：極點近零點令陷波窄，喺圓內保證穩定；放圓上會邊緣穩定兼振盪唔停。

**Answer C**: Poles near the zeros make the notch narrow, and being inside the circle guarantees stability; placing them on the circle would be marginally stable with oscillation that never stops.

**Q6. 同階數邊種 IIR 過渡帶最陡？** A Butterworth；B Chebyshev I；C Chebyshev II；D Elliptic。

**Q6. At the same order, which IIR has the steepest transition band?** A Butterworth; B Chebyshev I; C Chebyshev II; D Elliptic.
**答案 D**：雙邊等波紋最有效率，所需階數排序 elliptic < Chebyshev < Butterworth，代價見詳解 7。

**Answer D**: Equiripple on both sides is most efficient, with required-order ranking elliptic < Chebyshev < Butterworth; see Detailed Solution 7 for the price.

**Q7. Direct Form II 延遲元件數目？** A len(b)+len(a)−1；B max(len(b),len(a))−1；C len(a)−1；D 零。

**Q7. The number of delay elements in Direct Form II?** A len(b)+len(a)−1; B max(len(b),len(a))−1; C len(a)−1; D Zero.
**答案 B**：合併延遲線，典範形式記憶體最少，見詳解 9。

**Answer B**: The merged delay line, the canonical form, uses least memory; see Detailed Solution 9.

**Q8. 群延遲定義？** A −d|H|/dω；B −d∠H/dω；C |H|/∠H；D d∠H/dω。

**Q8. The definition of group delay?** A −d|H|/dω; B −d∠H/dω; C |H|/∠H; D d∠H/dω.
**答案 B**：τg(ω) = −d∠H(ω)/dω，線性相位時恆定，見 Deep Dive 4。

**Answer B**: τg(ω) = −d∠H(ω)/dω, constant under linear phase; see Deep Dive 4.

**Q9. Type I FIR（M 奇數對稱）永遠真嘅係？** A ω = π 無零點；B 線性相位；C 永遠高通；D 唔可以偶對稱。

**Q9. For a Type I FIR (M odd, symmetric), what is always true?** A No zero at ω = π; B Linear phase; C Always highpass; D Cannot be even-symmetric.
**答案 B**：Type I 四種濾波器都做到，永遠成立嘅只有線性相位；Type II 先至必有 z = −1 零點，見詳解 1。

**Answer B**: Type I can make all four filter types, and the only thing that always holds is linear phase; it is Type II that necessarily has a zero at z = −1; see Detailed Solution 1.

**Q10. fs = 250 Hz ECG 有 50 Hz 干擾，過 2 階 Butterworth 低通 fc = 40 Hz 後？** A 完全消失；B 仲喺度，只係衰減咗；C 被放大；D 無法分析。

**Q10. An ECG at fs = 250 Hz has 50 Hz interference; after a 2nd-order Butterworth lowpass with fc = 40 Hz?** A It disappears completely; B It is still there, only attenuated; C It is amplified; D It cannot be analysed.
**答案 B**：50 Hz 喺過渡帶，衰減只有約 5–6 dB，剩低過一半幅度，要清走必須加陷波，計算見詳解 4。

**Answer B**: 50 Hz lies in the transition band, attenuation is only about 5–6 dB, and more than half the amplitude remains; a notch must be added to remove it; see Detailed Solution 4 for the calculation.

### 短答題 Short Answer（5 題，每題 4 分，共 20 分）

**S1. h = {1/3, 1/3, 1/3} 作用於 x = {1, 2, 3, 4}，手計 y[n] 並講濾波器類型。**

**S1. h = {1/3, 1/3, 1/3} applied to x = {1, 2, 3, 4}: compute y[n] by hand and state the filter type.**
答案：y = {1/3, 1, 2, 3, 7/3, 4/3}（全長捲積；原題計到 7/3）。3 點移動平均係低通，DC 增益 1，ω = π 處增益 1/3，阻帶衰減差。逐點計算同頻率響應見 Deep Dive 1。

Answer: y = {1/3, 1, 2, 3, 7/3, 4/3} (full-length convolution; the original question computes to 7/3). The 3-point moving average is a lowpass with DC gain 1, gain 1/3 at ω = π, and poor stopband attenuation. See Deep Dive 1 for the point-by-point calculation and frequency response.

**S2. Elliptic 最陡，點解波形保真重要時少用？**

**S2. Elliptic filters are steepest, so why are they used less when waveform fidelity matters?**
答案：通帶波紋改幅度、相位高度非線性改波形，QRS 同誘發電位形態係診斷資訊，唔可以俾濾波器改寫。Butterworth 通帶平坦、行為可預測；相位最重要時用線性相位 FIR。量化比較見詳解 7。

Answer: Passband ripple changes amplitude and highly nonlinear phase changes the waveform, while QRS and evoked-potential morphology is diagnostic information that must not be rewritten by the filter. Butterworth has a flat passband and predictable behaviour; when phase matters most, use a linear-phase FIR. See Detailed Solution 7 for the quantitative comparison.

**S3. 即時 ECG 群延遲要低過 20 ms，fs = 500 Hz，201 抽頭 FIR 合格嗎？**

**S3. Real-time ECG group delay must be below 20 ms, fs = 500 Hz; does a 201-tap FIR pass?**
答案：預算 10 個樣本；201 抽頭延遲 100 個樣本即 200 ms，超十倍，唔合格。出路：FIR 縮到 21 抽頭以內、改用 IIR、或離線處理，見詳解 8。

Answer: The budget is 10 samples; a 201-tap filter delays by 100 samples, i.e. 200 ms, ten times over, and fails. Ways out: shorten the FIR to within 21 taps, switch to IIR, or process offline; see Detailed Solution 8.

**S4. fs = 250 Hz EEG 去 60 Hz 工頻、保留 alpha 8–13 Hz，點設計？**

**S4. EEG at fs = 250 Hz must remove 60 Hz mains and preserve alpha at 8–13 Hz; how should it be designed?**
答案：首選二階 IIR 陷波，f0 = 60 Hz、Q = 30–60、頻寬 1–2 Hz，r ≈ 0.975–0.99，alpha 幾乎不受影響，延遲約 2–4 個樣本。FIR 帶阻要 125–250 抽頭、延遲 250–500 ms，只適合離線。可再加 5 Hz 高通去基線漂移。設計式見 Deep Dive 5；香港應用改 50 Hz。

Answer: First choice is a second-order IIR notch with f0 = 60 Hz, Q = 30–60, bandwidth 1–2 Hz, r ≈ 0.975–0.99, alpha almost unaffected, and delay about 2–4 samples. An FIR bandstop would need 125–250 taps with 250–500 ms delay, suitable only offline. A 5 Hz highpass can be added to remove baseline drift. See Deep Dive 5 for the design equations; for Hong Kong use, change to 50 Hz.

**S5. 階數 n 同過渡帶、阻帶衰減、群延遲關係？QRS 偵測邊樣最重要？**

**S5. How do order n, transition band, stopband attenuation and group delay relate? Which matters most for QRS detection?**
答案：n 增加，過渡帶變窄（約 6n dB/octave）、阻帶衰減增加（約 20n dB/decade）、群延遲增加。QRS 偵測最關鍵係延遲同選擇性取捨：常用 4–6 階 Butterworth 帶通約 5–15 Hz 突出 QRS 能量（Pan 1985 思路），延遲 8–16 ms 可接受；相位變形對幅度閾值偵測影響細，但對波形量度就唔得。

Answer: As n increases, the transition band narrows (about 6n dB/octave), stopband attenuation increases (about 20n dB/decade), and group delay increases. For QRS detection the most critical thing is the delay/selectivity trade-off: a 4th–6th order Butterworth bandpass at about 5–15 Hz is commonly used to emphasise QRS energy (the Pan 1985 approach), with acceptable delay of 8–16 ms; phase deformation has little effect on amplitude-threshold detection, but not on waveform measurement.

| 參數 Parameter | 階數 n 增加嘅效果 |
|---|---|
| 過渡帶 Transition band | 變窄，斜率約 6n dB/octave |
| 阻帶衰減 Stopband attenuation | 增加，約 20n dB/decade |
| 群延遲 Group delay | 增加，截止附近峰值更尖 |
| 相位線性 Phase linearity | 變差，波形變形風險上升 |

### 是非題 True or False（5 題，每題 1 分，共 5 分）

**T1. Type II FIR 做唔到高通。答案：True。** M 偶數對稱令 H(e^{jπ}) 必為零，證明見詳解 1。

**T1. A Type II FIR cannot make a highpass. Answer: True.** Even M with symmetry forces H(e^{jπ}) to zero; see Detailed Solution 1 for the proof.

**T2. 雙線性變換永遠保留類比頻率響應形狀。答案：False。** tan 映射造成頻率翹曲，要預翹曲修正，數字見詳解 6。

**T2. The bilinear transform always preserves the shape of the analog frequency response. Answer: False.** The tan mapping causes frequency warping, requiring prewarping correction; see Detailed Solution 6 for the numbers.

**T3. 因果 IIR 脈衝響應理論無限長，但幾倍時間常數後近乎零。答案：True。** 穩定極點 |p| < 1，h[n] 含 p^n 衰減項，τ = 1/|ln|p|| 個樣本。

**T3. A causal IIR impulse response is theoretically infinitely long, but is nearly zero after a few time constants. Answer: True.** A stable pole has |p| < 1, h[n] contains a decaying p^n term, and τ = 1/|ln|p|| samples.

**T4. filtfilt 令有效階數同阻帶衰減（dB）加倍。答案：True。** 幅度平方、相位抵銷；設計調整同邊界處理見詳解 10。

**T4. filtfilt doubles the effective order and the stopband attenuation (in dB). Answer: True.** Magnitude is squared and phase cancels; see Detailed Solution 10 for design adjustment and boundary handling.

**T5. SOS 串聯次序唔影響總頻率響應。答案：True（數學上）。** 乘法可交換；但有限精度下次序影響噪聲同溢出，工程上仍要排序同增益分配，見詳解 9。

**T5. SOS cascade order does not affect the overall frequency response. Answer: True (mathematically).** Multiplication is commutative; but under finite precision order affects noise and overflow, so engineering still requires ordering and gain scaling; see Detailed Solution 9.

### 評分指引 Score Guide

| 分數 Score | 等級 Grade | 解讀 Interpretation |
|---|---|---|
| 40–45 | A | 優秀，可以去 Week 10 生物統計 |
| 32–39 | B | 良好，覆習做錯嘅題目對應 Deep Dive |
| 24–31 | C | 重溫 Week 9 概念先好前進 |
| 低過 24 | D | 重做 Week 9 code lab 再嚟 |

## 自我檢查清單 Self-Check Checklist

- [ ] 我識得用極零點位置判斷穩定性、陷波位置同頻寬，唔使背表
  I can use pole-zero positions to judge stability, notch position and bandwidth, without memorising a table
- [ ] 我識得計 FIR 群延遲 (M−1)/2 並換算成毫秒，同延遲預算比較
  I can compute FIR group delay (M−1)/2, convert it to milliseconds, and compare it with a delay budget
- [ ] 我識得分辨窗旁瓣水平同濾波器阻帶衰減，知道加長救唔到邊樣
  I can distinguish window sidelobe level from filter stopband attenuation, and know which one lengthening cannot rescue
- [ ] 我識得用 Butterworth 公式計指定頻率嘅衰減 dB，唔會講「過咗截止就消失」
  I can use the Butterworth formula to compute attenuation in dB at a specified frequency, and will not say “it disappears once past cutoff”
- [ ] 我識得做預翹曲計算，知道幾時翹曲可以忽略
  I can do prewarping calculations and know when warping can be ignored
- [ ] 我識得喺 FIR、IIR、filtfilt 之間用延遲、相位、選擇性三個數字做決定
  I can decide among FIR, IIR and filtfilt using the three numbers of delay, phase and selectivity
- [ ] 我識得解釋 SOS 排序點解數學無關、工程有關
  I can explain why SOS ordering is mathematically irrelevant but engineering-relevant

**Maintainer**：BME Bootcamp Agent｜**Week 9**｜**BMED2500: FIR/IIR Filters**
