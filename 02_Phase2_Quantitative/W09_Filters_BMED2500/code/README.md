# Week 9 Code Lab — FIR/IIR Filters & ECG Denoising (BMED2500)

> **Topics 主題**：FIR filter design（windowing、Parks–McClellan）、IIR filter design
> （Butterworth、Chebyshev、elliptic）、notch filter、filter structures、ECG/EEG denoising。
> **Prerequisites 前置知識**：numpy、matplotlib、scipy.signal；z-transform、frequency response。
> **Estimated time 預計時間**：2–3 小時。**Sampling rate 全 lab 統一**：$f_s=500$ Hz，除非另有說明。

**Topics**: FIR filter design (windowing, Parks–McClellan), IIR filter design (Butterworth, Chebyshev, elliptic), notch filter, filter structures, and ECG/EEG denoising. **Prerequisites**: numpy, matplotlib, scipy.signal; the z-transform and frequency response. **Estimated time**: 2–3 hours. **Sampling rate throughout the lab**: $f_s=500$ Hz, unless otherwise stated.

本 lab 的核心問題不是「怎樣把曲線變平滑」，而是：**每一個 filter 都在用延遲、相位扭曲、
通帶紋波或過渡帶寬度，交換你想要的衰減**。心電圖 ECG 的 QRS 波群寬約 80–120 ms、
ST 段是低頻且臨床上關鍵的形態；一個把 baseline wander 清得乾乾淨淨的高通濾波器，
同時可以把 ST 段抬高或壓低，製造出不存在的缺血假象。所以本週每一節都要同時回答三件事：
頻率響應 $|H(e^{j\omega})|$ 如何、相位與 group delay 如何、以及它對真實波形做了什麼。

The core question of this lab is not “how do I make the curve smooth”, but rather: **every filter trades delay, phase distortion, passband ripple, or transition-band width for the attenuation you want**. The QRS complex of an electrocardiogram (ECG) is about 80–120 ms wide, and the ST segment is a low-frequency morphology of clinical importance; a high-pass filter that cleans baseline wander away completely can at the same time raise or depress the ST segment, creating a false appearance of ischaemia that does not exist. So every section this week must answer three things at once: what the frequency response $|H(e^{j\omega})|$ is like, what the phase and group delay are like, and what the filter does to a real waveform.

## 中英對照術語表 Terminology

| English | 中文 | 本 lab 的具體含義 |
|---|---|---|
| FIR filter | 有限衝激響應濾波器 | 只有零點、無回授；對稱係數可得線性相位 |
| IIR filter | 無限衝激響應濾波器 | 有極點回授；低階即可陡峭，但相位非線性 |
| cutoff frequency | 截止頻率 | 通常指 $-3$ dB 點，不是「完全通過/完全阻擋」的邊界 |
| transition band | 過渡帶 | 通帶邊緣到阻帶邊緣之間響應爬升/下降的頻寬 |
| stopband attenuation | 阻帶衰減 | 阻帶內最差（最小）的衰減，單位 dB |
| passband ripple | 通帶紋波 | 通帶內增益起伏，如 Chebyshev I 的 0.5 dB |
| linear phase | 線性相位 | 相位 $\propto \omega$，等價於純延遲，波形不變形 |
| group delay | 群延遲 | $-d\phi/d\omega$，各頻率成分的延遲，單位 samples |
| baseline wander | 基線漂移 | 呼吸、電極移動造成的 0.05–0.5 Hz 慢漂移 |
| powerline interference | 工頻干擾 | 香港市電 50 Hz 及其諧波 100、150 Hz |
| notch filter | 陷波濾波器 | 在單一頻率放零點，專門挖走 50 Hz |
| pole / zero | 極點 / 零點 | 極點在單位圓內才穩定；零點決定響應的凹陷 |
| SOS cascade | 二階節級聯 | 把高階 IIR 拆成二階節串聯，數值上穩健 |
| coefficient quantization | 係數量化 | 有限字長把係數捨入，極點位置隨之移動 |
| zero-phase filtering | 零相位濾波 | 正反向各濾一次（filtfilt），只適用離線 |
| spectral inversion | 頻譜反轉 | 高通 = 全通 − 低通，即 $\delta[n]-h_{LP}[n]$ |

## 5 個核心心智模型

### 模型 1：濾波器是「頻率域的乘法、時間域的卷積」——Butterworth 1930

- **機制 mechanism**：線性時不變系統的輸出 $y[n]=\sum_k h[k]x[n-k]$；在頻率域只是
  $Y(e^{j\omega})=H(e^{j\omega})X(e^{j\omega})$。Butterworth 1930 的「最大平坦」
  （maximally flat）設計，就是讓 $|H(j\Omega)|^2=1/(1+(\Omega/\Omega_c)^{2N})$ 在
  $\Omega=0$ 處盡可能多階導數為零。
  **Mechanism**: the output of a linear time-invariant system is $y[n]=\sum_k h[k]x[n-k]$; in the frequency domain this is simply $Y(e^{j\omega})=H(e^{j\omega})X(e^{j\omega})$. The “maximally flat” design of Butterworth (1930) makes as many derivatives as possible of $|H(j\Omega)|^2=1/(1+(\Omega/\Omega_c)^{2N})$ vanish at $\Omega=0$.
- **BME 應用**：ECG 監護模式常用 0.5–40 Hz 帶通；診斷模式則需約 0.05–150 Hz，
  因為 ST 段與 QRS 高頻成分都要保留。同一條 ECG，兩個模式的「正確」濾波器完全不同。
  **BME application**: ECG monitor mode commonly uses a 0.5–40 Hz bandpass; diagnostic mode needs roughly 0.05–150 Hz, because both the ST segment and the high-frequency content of the QRS must be preserved. For one and the same ECG, the “correct” filter in the two modes is completely different.
- **具體數字**：4 階 Butterworth 低通、$f_c=40$ Hz，在 50 Hz 的衰減只有
  $10\log_{10}(1+(50/40)^8)=10\log_{10}(1+5.96)\approx 8.4$ dB——遠不足以清除工頻，
  這正是需要 notch 的原因，而不是把低通階數無限加大。
  **Concrete numbers**: a 4th-order Butterworth low-pass with $f_c=40$ Hz attenuates 50 Hz by only $10\log_{10}(1+(50/40)^8)=10\log_{10}(1+5.96)\approx 8.4$ dB — far from enough to remove powerline interference, which is exactly why a notch is needed rather than endlessly increasing the low-pass order.

### 模型 2：FIR 線性相位買的是「純延遲」，代價是長度——Parks 1972

- **機制**：對稱係數 $h[n]=h[M-1-n]$ 的 FIR 相位嚴格線性，group delay 恆為
  $(M-1)/2$ samples。Parks 1972 與 McClellan 1973 的 equiripple 設計（Remez exchange）
  在給定長度下最小化最大誤差，是同長度 FIR 中過渡帶最窄的。
  **Mechanism**: an FIR with symmetric coefficients $h[n]=h[M-1-n]$ has strictly linear phase, with group delay constantly $(M-1)/2$ samples. The equiripple design of Parks (1972) and McClellan (1973) (the Remez exchange) minimises the maximum error for a given length, giving the narrowest transition band among FIR filters of the same length.
- **BME 應用**：QRS 偵測（Pan 1985 的 Pan–Tompkins 演算法）要求 R 波峰位置不被
  相位扭曲移動；線性相位保證所有頻率成分延遲相同，峰位只需減去已知常數。
  **BME application**: QRS detection (the Pan–Tompkins algorithm of Pan (1985)) requires that the position of the R-wave peak not be shifted by phase distortion; linear phase guarantees that all frequency components are delayed equally, so the peak position needs only a known constant subtracted.
- **具體數字**：$M=101$、$f_s=500$ Hz 的 FIR 延遲 $=50$ samples $=100$ ms。
  即時警報系統若要求延遲 < 50 ms，這個濾波器即使頻率響應完美也不合格。
  **Concrete numbers**: an FIR with $M=101$ and $f_s=500$ Hz has a delay of $50$ samples $=100$ ms. If a real-time alarm system requires a delay below 50 ms, this filter fails the requirement even if its frequency response is perfect.

### 模型 3：窗函數是「主瓣寬度換旁瓣高度」的交易——Kaiser 1974

- **機制**：窗法 FIR 是把理想 sinc 衝激響應截斷再乘窗；頻率域等於理想響應與窗譜卷積。
  矩形窗主瓣最窄但旁瓣只有約 $-13$ dB（Gibbs 現象）；Hamming 窗旁瓣約 $-53$ dB
  但主瓣約寬一倍；Blackman 旁瓣約 $-74$ dB、主瓣更寬。Kaiser 1974 的窗用參數
  $\beta$ 連續調節這筆交易，並給出長度估計公式。
  **Mechanism**: window-method FIR design truncates the ideal sinc impulse response and multiplies it by a window; in the frequency domain this convolves the ideal response with the window spectrum. The rectangular window has the narrowest main lobe but sidelobes of only about $-13$ dB (the Gibbs phenomenon); the Hamming window has sidelobes of about $-53$ dB but a main lobe about twice as wide; the Blackman window has sidelobes of about $-74$ dB and an even wider main lobe. The window of Kaiser (1974) uses the parameter $\beta$ to adjust this trade continuously and provides a formula for estimating the length.
- **BME 應用**：EEG alpha 波（8–13 Hz）與肌電雜訊（>20 Hz）分離時，旁瓣洩漏會把
  強肌電成分漏進 alpha 頻帶，假裝成腦波功率上升。
  **BME application**: when separating EEG alpha waves (8–13 Hz) from muscle noise (>20 Hz), sidelobe leakage lets strong muscle components leak into the alpha band, masquerading as a rise in brain-wave power.
- **具體數字**：Hamming 窗過渡帶寬約 $\Delta f \approx 3.3 f_s/M$。$M=101$、
  $f_s=500$ 時 $\Delta f\approx16.3$ Hz——用它做 40 Hz 低通尚可；做 0.5 Hz 高通
  去基線漂移則需要 $M\approx 3.3\times500/0.5=3300$ 階，延遲 3.3 秒。這是原稿
  $M=201$ 設定最容易誤導人的地方：201 階的過渡帶約 8.2 Hz，根本分不開 0.3 Hz
  漂移與 1 Hz 的心跳基頻。
  **Concrete numbers**: the Hamming-window transition bandwidth is about $\Delta f \approx 3.3 f_s/M$. With $M=101$ and $f_s=500$, $\Delta f\approx16.3$ Hz — acceptable for a 40 Hz low-pass; but a 0.5 Hz high-pass to remove baseline wander would need $M\approx 3.3\times500/0.5=3300$ taps and a delay of 3.3 seconds. This is where the original $M=201$ setting is most misleading: a 201-tap transition band is about 8.2 Hz wide and simply cannot separate 0.3 Hz drift from the 1 Hz fundamental of the heartbeat.

### 模型 4：極點靠近單位圓 = 陡峭但脆弱——Chebyshev 1854 的多項式遺產

- **機制**：IIR 的陡峭來自極點逼近單位圓；Chebyshev 1854 的多項式讓通帶或阻帶
  誤差等紋波（equiripple），同階數下過渡帶比 Butterworth 窄。代價是相位非線性、
  階躍響應振鈴（ringing），且極點對係數量化極敏感。
  **Mechanism**: the steepness of an IIR filter comes from poles approaching the unit circle; the polynomials of Chebyshev (1854) make the passband or stopband error equiripple, giving a narrower transition band than Butterworth at the same order. The price is nonlinear phase, ringing in the step response, and poles that are extremely sensitive to coefficient quantization.
- **BME 應用**：植入式裝置（pacemaker 感測前端）算力與功耗受限，2–4 階 IIR 就能
  完成 FIR 需要上百階的工作；但振鈴可能被誤判為額外心跳。
  **BME application**: implantable devices (a pacemaker sensing front end) are limited in computing power and energy, and a 2nd- to 4th-order IIR can do work that would need hundreds of FIR taps; but the ringing may be misjudged as an extra heartbeat.
- **具體數字**：5 階、$f_c=40$ Hz 時 elliptic（0.5 dB 通帶紋波、40 dB 阻帶）
  在 60 Hz 已達 40 dB 衰減；同規格 Butterworth 需要約 12 階（見詳解 4 的計算）。
  **Concrete numbers**: at 5th order with $f_c=40$ Hz, an elliptic filter (0.5 dB passband ripple, 40 dB stopband) already reaches 40 dB of attenuation at 60 Hz; a Butterworth meeting the same specification needs about 12th order (see the calculation in Solution 4).

### 模型 5：零相位是離線的特權，不是即時的免費午餐——Rabiner 1975

- **機制**：filtfilt 正向濾一次、反向再濾一次，相位互相抵消，但幅度變成
  $|H|^2$：階數等效加倍、$-3$ dB 點變成 $-6$ dB、實際截止頻率下移。
  Rabiner 1975 系統整理了 FIR 設計與實現的取捨，這個「平方效應」是其中最常被忽略的。
  **Mechanism**: filtfilt filters once forwards and once backwards, so the phases cancel, but the magnitude becomes $|H|^2$: the effective order doubles, the $-3$ dB point becomes $-6$ dB, and the actual cutoff frequency shifts down. Rabiner (1975) systematically organised the trade-offs in FIR design and implementation, and this “squaring effect” is the one most often overlooked.
- **BME 應用**：離線研究分析 ECG 可用 filtfilt 保護 ST 段形態；即時監護與
  閉環刺激（closed-loop stimulation）不能用，因為它需要未來樣本。
  **BME application**: offline research analysis of ECG can use filtfilt to protect ST-segment morphology; real-time monitoring and closed-loop stimulation cannot use it, because it needs future samples.
- **具體數字**：2 階 Butterworth 高通 $f_c=0.5$ Hz 經 filtfilt 後，在 0.5 Hz 的
  衰減是 6 dB 而非 3 dB；若規格要求 0.5 Hz 處恰為 $-3$ dB，設計截止要先上調補償。
  **Concrete numbers**: a 2nd-order Butterworth high-pass with $f_c=0.5$ Hz, after filtfilt, attenuates 0.5 Hz by 6 dB rather than 3 dB; if the specification requires exactly $-3$ dB at 0.5 Hz, the design cutoff must first be raised to compensate.

```mermaid
flowchart TD
    A[原始 ECG] --> B[高通去基線漂移]
    B --> C[陷波去 50 Hz 工頻]
    C --> D[低通去肌電雜訊]
    D --> E[QRS 偵測與形態分析]
    E --> F{延遲可接受}
    F -->|離線| G[filtfilt 零相位]
    F -->|即時| H[因果 IIR 或短 FIR]
```

## 3 個根本分歧

### 分歧 1：去基線漂移該用 0.5 Hz 高通，還是模型化基線再相減？

- **甲派（高通）最強論證**：簡單、因果、可即時；監護模式 0.5 Hz 高通是業界慣例，
  QRS 偵測幾乎不受影響，心率量測可靠。
  **Camp A (high-pass), strongest argument**: simple, causal, and usable in real time; a 0.5 Hz high-pass in monitor mode is industry practice, QRS detection is almost unaffected, and heart-rate measurement is reliable.
- **乙派（基線估計，如中值濾波或樣條擬合）最強論證**：0.5 Hz 高通會扭曲 ST 段，
  臨床指引對診斷 ECG 要求高通截止低至 0.05 Hz；先估計基線再相減可保留低頻形態。
  **Camp B (baseline estimation, e.g. median filtering or spline fitting), strongest argument**: a 0.5 Hz high-pass distorts the ST segment, and clinical guidelines require the high-pass cutoff for diagnostic ECG to be as low as 0.05 Hz; estimating the baseline first and then subtracting it preserves the low-frequency morphology.
- **含意 implication**：答案取決於下游任務——數心率用高通，判讀缺血用基線相減。
  把監護模式的濾波鏈拿去做 ST 分析，是真實的臨床錯誤來源。
  **Implication**: the answer depends on the downstream task — use a high-pass to count heart rate, and baseline subtraction to interpret ischaemia. Taking the filter chain of monitor mode and using it for ST analysis is a real source of clinical error.

### 分歧 2：50 Hz 干擾該用 notch 挖掉，還是用自適應消噪？

- **甲派（notch）**：零點精確放在 50 Hz，$Q=30$ 時頻寬僅約 1.67 Hz，對 QRS
  能量損失極小，實現只要一個二階節。
  **Camp A (notch)**: the zeros sit exactly at 50 Hz, and with $Q=30$ the bandwidth is only about 1.67 Hz, so the loss of QRS energy is tiny and the implementation needs just one second-order section.
- **乙派（adaptive noise cancelling）**：市電頻率會漂移（49.8–50.2 Hz），固定
  notch 在漂移時衰減驟降；自適應濾波器追蹤干擾的相位與幅度，Hamilton 1986
  之後的 QRS 偵測文獻亦指出 notch 的振鈴會污染波形。
  **Camp B (adaptive noise cancelling)**: the mains frequency drifts (49.8–50.2 Hz), and a fixed notch loses attenuation sharply when it drifts; an adaptive filter tracks the phase and amplitude of the interference, and the QRS-detection literature after Hamilton (1986) also points out that notch ringing contaminates the waveform.
- **含意**：固定 notch 適合頻率穩定的實驗室數據；可穿戴裝置在電網邊緣地區
  應考慮自適應或至少量測實際工頻再調 notch 中心。
  **Implication**: a fixed notch suits laboratory data with a stable frequency; wearable devices in regions at the edge of the power grid should consider adaptive cancellation, or at least measure the actual mains frequency and then tune the notch centre.

### 分歧 3：高階 IIR 直接型係數 vs SOS 級聯，差別只是「數值潔癖」嗎？

- **甲派（直接型夠用）**：雙精度浮點下 4–5 階直接型誤差在 $10^{-12}$ 量級，
  教學與離線分析無需 SOS。
  **Camp A (direct form is enough)**: in double-precision floating point, the error of a 4th- to 5th-order direct form is on the order of $10^{-12}$, so teaching and offline analysis do not need SOS.
- **乙派（必須 SOS）**：極點對係數的敏感度隨階數急升；8-bit 或 16-bit 定點
  實現時直接型極點可被推出單位圓而失穩，SOS 把每對共軛極點隔離，敏感度大幅下降。
  **Camp B (SOS is mandatory)**: the sensitivity of poles to coefficients rises steeply with order; in an 8-bit or 16-bit fixed-point implementation, direct-form poles can be pushed outside the unit circle and become unstable, whereas SOS isolates each conjugate pole pair and greatly reduces the sensitivity.
- **含意**：在筆記本上跑 scipy 兩者無異；在 MCU 上跑定點運算，SOS 是正確性問題，
  不是風格問題。本 lab Lab 3 會量化這一點。
  **Implication**: running scipy on a laptop, the two are indistinguishable; running fixed-point arithmetic on an MCU, SOS is a question of correctness, not of style. Lab 3 of this lab will quantify this point.

## 10 個深度問題

1. 為什麼對稱 FIR 的 group delay 恰好是 $(M-1)/2$，而 $M$ 為偶數時不能做高通？
   Why is the group delay of a symmetric FIR exactly $(M-1)/2$, and why can it not be a high-pass when $M$ is even?
2. Hamming 窗旁瓣 $-53$ dB 是窗的性質還是長度的性質？加長 $M$ 改善什麼、不改善什麼？
   Is the $-53$ dB sidelobe level of the Hamming window a property of the window or of the length? What does lengthening $M$ improve, and what does it not improve?
3. 用 $M=201$、$f_s=500$ Hz 的 FIR 高通去 0.3 Hz 基線漂移，實際過渡帶多寬？
   為什麼它「看起來有效」卻在原理上不合格？
   Using an FIR high-pass with $M=201$ and $f_s=500$ Hz to remove 0.3 Hz baseline wander, how wide is the actual transition band? Why does it “look effective” yet fail in principle?
4. 規格：通帶至 40 Hz、阻帶自 60 Hz 起衰減 40 dB。Butterworth 需要幾階？
   為什麼 elliptic 5 階就夠？
   Specification: passband up to 40 Hz, stopband from 60 Hz with 40 dB attenuation. How many orders does a Butterworth need? Why is a 5th-order elliptic enough?
5. notch 的 $Q$ 從 30 提高到 100，頻寬、振鈴時間、對工頻漂移的容忍度各如何變化？
   If the notch $Q$ is raised from 30 to 100, how do the bandwidth, the ringing time, and the tolerance to mains-frequency drift each change?
6. filtfilt 之後截止頻率為什麼移動？要讓等效 $-3$ dB 點落在 40 Hz，設計值應改多少？
   Why does the cutoff frequency move after filtfilt? To make the effective $-3$ dB point fall at 40 Hz, by how much should the design value be changed?
7. 為什麼 IIR 極點必須在單位圓內，而 FIR 永遠穩定？量化如何把極點推出圓外？
   Why must IIR poles lie inside the unit circle, while an FIR is always stable? How can quantization push a pole outside the circle?
8. 直接型 II 比直接型 I 省一半狀態變量，為什麼定點實現反而更危險？
   Direct form II saves half the state variables compared with direct form I, so why is it more dangerous in a fixed-point implementation?
9. ECG 的 ST 段分析為什麼怕 0.5 Hz 高通，卻不怕 40 Hz 低通？用頻譜能量回答。
   Why does ST-segment analysis of ECG fear a 0.5 Hz high-pass but not a 40 Hz low-pass? Answer using spectral energy.
10. 即時系統延遲預算 40 ms、$f_s=500$ Hz：FIR 長度上限是多少？
    這迫使你在哪個規格上讓步？
   A real-time system has a delay budget of 40 ms and $f_s=500$ Hz: what is the upper limit on FIR length? On which specification does this force you to compromise?

```mermaid
mindmap
  root((Week 9 Filters))
    FIR
      Window method
      Parks McClellan
      Linear phase
    IIR
      Butterworth
      Chebyshev
      Elliptic
    ECG noise
      Baseline wander
      Powerline 50 Hz
      Muscle noise
    Implementation
      SOS cascade
      Quantization
      Real time delay
```

## Deep Dive 1：FIR 窗法與窗函數交易 Window Method

理想低通的衝激響應是無限長 sinc，截斷等於乘上矩形窗，頻率域卷積出 Gibbs 紋波：
通帶邊緣過衝約 9%，加長 $M$ 只讓紋波變窄、不變小。換窗是用主瓣寬度換旁瓣高度。

The impulse response of an ideal low-pass is an infinitely long sinc; truncating it is equivalent to multiplying by a rectangular window, and convolution in the frequency domain produces Gibbs ripple: about 9% overshoot at the passband edge, and lengthening $M$ only makes the ripple narrower, not smaller. Changing the window trades main-lobe width for sidelobe height.

$$h_d[n]=\frac{\sin(\omega_c (n-\alpha))}{\pi (n-\alpha)},\qquad \alpha=\frac{M-1}{2}$$

其中 $\omega_c=2\pi f_c/f_s$ 是數字截止角頻率，$\alpha$ 是對稱中心。
數值例：$f_c=40$、$f_s=500$，$\omega_c=0.16\pi$；中心值
$h_d[\alpha]=\omega_c/\pi=0.16$。乘 Hamming 窗後正規化使 DC 增益為 1。

Here $\omega_c=2\pi f_c/f_s$ is the digital cutoff angular frequency and $\alpha$ is the centre of symmetry. Numerical example: with $f_c=40$ and $f_s=500$, $\omega_c=0.16\pi$; the centre value is $h_d[\alpha]=\omega_c/\pi=0.16$. After multiplying by the Hamming window, normalise so that the DC gain is 1.

真實案例：Pan 1985 的 QRS 偵測前端用 5–15 Hz 帶通強調 QRS 能量；若用矩形窗
FIR，$-13$ dB 旁瓣讓 50 Hz 工頻漏入通帶，微分後被放大成假峰。

Real case: the QRS-detection front end of Pan (1985) uses a 5–15 Hz bandpass to emphasise QRS energy; with a rectangular-window FIR, the $-13$ dB sidelobes let 50 Hz powerline interference leak into the passband, where differentiation amplifies it into false peaks.

```python
import numpy as np
from scipy import signal

fs, fc, M = 500, 40, 101
for win in ["boxcar", "hann", "hamming", "blackman"]:
    b = signal.firwin(M, fc, fs=fs, window=win)   # firwin 已含正規化
    w, H = signal.freqz(b, worN=8192, fs=fs)
    att60 = 20 * np.log10(abs(H[np.argmin(abs(w - 60))]) + 1e-12)
    print(f"{win:9s} attenuation at 60 Hz = {att60:6.1f} dB")
# 預期：boxcar 最差、blackman 最好，但 blackman 過渡帶最寬
# group delay 恆為 (M-1)/2 = 50 samples = 100 ms
```

判讀要點：比較窗不能只看 60 Hz 單點衰減，要同時看過渡帶寬與阻帶最差衰減；
矩形窗在某些頻率恰好有深凹陷，單點量測會騙人。

Reading the results: windows must not be compared by attenuation at the single point of 60 Hz alone; the transition bandwidth and the worst stopband attenuation must be examined at the same time. The rectangular window happens to have deep nulls at certain frequencies, so a single-point measurement will deceive you.

```mermaid
graph LR
    A[理想 sinc] --> B[截斷加窗]
    B --> C[矩形窗 窄主瓣 高旁瓣]
    B --> D[Hamming 中等]
    B --> E[Blackman 寬主瓣 低旁瓣]
    C --> F[Gibbs 紋波]
    E --> G[過渡帶變寬]
```

## Deep Dive 2：基線漂移與高通的兩難 Baseline Wander

基線漂移來自呼吸（0.15–0.3 Hz）與電極移動，頻譜與心跳基頻（60 bpm = 1 Hz）
及 ST 段低頻成分重疊，所以「分開」在原理上就不乾淨。高通截止越高，漂移去得越
乾淨，ST 段扭曲越嚴重。

Baseline wander comes from respiration (0.15–0.3 Hz) and electrode movement, and its spectrum overlaps the heartbeat fundamental (60 bpm = 1 Hz) and the low-frequency content of the ST segment, so “separating” them is not clean even in principle. The higher the high-pass cutoff, the more cleanly the drift is removed and the more severely the ST segment is distorted.

$$H_{HP}(z)=1-H_{LP}(z)\quad\Longleftrightarrow\quad h_{HP}[n]=\delta[n]-h_{LP}[n]$$

頻譜反轉（spectral inversion）要求 $M$ 為奇數，否則中心不在樣本上。
數值例：原稿 $M=201$ Hamming 高通、$f_c=0.5$ Hz，過渡帶
$\Delta f\approx3.3\times500/201\approx8.2$ Hz，意味 0.5 Hz 以下與約 8 Hz
之間是灰色地帶——P 波與 T 波的低頻能量被部分衰減，圖上卻因為漂移消失而
「看起來很好」。正確做法：離線用 2 階 Butterworth 高通 $f_c=0.5$ Hz 加
filtfilt（監護）或 $f_c=0.05$ Hz（診斷），或用中值濾波估計基線相減。

Spectral inversion requires $M$ to be odd, otherwise the centre does not fall on a sample. Numerical example: the original $M=201$ Hamming high-pass with $f_c=0.5$ Hz has transition band $\Delta f\approx3.3\times500/201\approx8.2$ Hz, meaning that everything between below 0.5 Hz and about 8 Hz is a grey zone — the low-frequency energy of the P wave and T wave is partly attenuated, yet the plot “looks very good” because the drift has disappeared. The correct approach: offline, use a 2nd-order Butterworth high-pass with $f_c=0.5$ Hz plus filtfilt (monitoring) or $f_c=0.05$ Hz (diagnosis), or estimate the baseline with a median filter and subtract it.

真實案例：運動壓力測試中基線漂移可達數 mV，與 ST 段變化（0.1 mV 即有意義）
差一個數量級；濾波選擇直接決定判讀是否可信。

Real case: in an exercise stress test, baseline wander can reach several mV, an order of magnitude larger than ST-segment changes (where 0.1 mV is already meaningful); the choice of filter directly determines whether the interpretation is trustworthy.

```python
import numpy as np
from scipy import signal

fs = 500
t = np.arange(0, 5, 1 / fs)
ecg = np.exp(-((t % 0.8) - 0.2) ** 2 / 0.001)          # 簡化 R 波脈衝串
wander = 0.3 * np.sin(2 * np.pi * 0.25 * t)
x = ecg + wander

sos_hp = signal.butter(2, 0.5, btype="highpass", fs=fs, output="sos")
y_monitor = signal.sosfiltfilt(sos_hp, x)              # 離線零相位
# 基線估計法：長窗中值近似基線，再相減（保留 ST 低頻形態）
from scipy.ndimage import median_filter
baseline = median_filter(x, size=int(0.6 * fs), mode="nearest")
y_sub = x - baseline
print("residual wander monitor :", np.std(y_monitor - ecg))
print("residual wander subtract:", np.std(y_sub - ecg))
```

## Deep Dive 3：IIR 家族與極點幾何 IIR Families

四種經典 IIR 是同一筆交易的不同定價：Butterworth 通帶最平、過渡最緩；
Chebyshev I 用通帶紋波換陡峭；Chebyshev II 用阻帶紋波換平坦通帶；
elliptic 兩邊都紋波、過渡最窄、相位最差。

The four classic IIR families are different pricings of the same trade: Butterworth has the flattest passband and the gentlest transition; Chebyshev I trades passband ripple for steepness; Chebyshev II trades stopband ripple for a flat passband; elliptic ripples on both sides, has the narrowest transition, and the worst phase.

$$|H(j\Omega)|^2=\frac{1}{1+\varepsilon^2 T_N^2(\Omega/\Omega_c)}$$

$T_N$ 是 $N$ 階 Chebyshev 多項式，$\varepsilon$ 由通帶紋波決定：
0.5 dB 紋波對應 $\varepsilon=\sqrt{10^{0.05}-1}\approx0.349$。
數值例見模型 1：4 階 Butterworth 在 $1.25f_c$ 處僅衰減 8.4 dB。

$T_N$ is the $N$th-order Chebyshev polynomial, and $\varepsilon$ is determined by the passband ripple: 0.5 dB ripple corresponds to $\varepsilon=\sqrt{10^{0.05}-1}\approx0.349$. For a numerical example see Model 1: a 4th-order Butterworth attenuates by only 8.4 dB at $1.25f_c$.

真實案例：EEG 前端抗混疊（anti-aliasing）濾波器多選 Butterworth 或 Bessel，
因為相位線性度影響誘發電位（evoked potential）的潛伏期量測；
elliptic 的振鈴會偽造出波形成分。

Real case: anti-aliasing filters in EEG front ends mostly choose Butterworth or Bessel, because phase linearity affects latency measurement of evoked potentials; elliptic ringing would fabricate waveform components.

```python
import numpy as np
from scipy import signal

fs, fc, order = 500, 40, 5
designs = {
    "butter": signal.butter(order, fc, fs=fs, output="sos"),
    "cheby1": signal.cheby1(order, 0.5, fc, fs=fs, output="sos"),
    "cheby2": signal.cheby2(order, 40, fc, fs=fs, output="sos"),
    "ellip":  signal.ellip(order, 0.5, 40, fc, fs=fs, output="sos"),
}
for name, sos in designs.items():
    w, H = signal.sosfreqz(sos, worN=8192, fs=fs)
    att = lambda f: 20 * np.log10(abs(H[np.argmin(abs(w - f))]) + 1e-12)
    print(f"{name:7s} 40 Hz: {att(40):6.1f} dB   60 Hz: {att(60):6.1f} dB")
# 注意 cheby2/ellip 的 fc 是阻帶邊緣定義，與 butter 的 -3 dB 定義不同
```

```mermaid
stateDiagram-v2
    [*] --> RawECG
    RawECG --> HighPassed: remove wander
    HighPassed --> Notched: remove 50 Hz
    Notched --> LowPassed: remove muscle noise
    LowPassed --> Analysed: QRS and ST
    Analysed --> [*]
```

## Deep Dive 4：Notch 濾波器與零極點放置 Notch Filter

Notch 的本質是在單位圓上 $e^{\pm j\omega_0}$ 放一對零點，讓該頻率增益嚴格為零；
再在同角度、半徑 $r<1$ 處放極點，把凹陷收窄，避免挖掉鄰近有用頻率。

The essence of a notch is to place a pair of zeros on the unit circle at $e^{\pm j\omega_0}$, making the gain at that frequency strictly zero; then poles are placed at the same angle with radius $r<1$ to narrow the notch and avoid cutting away neighbouring useful frequencies.

$$H(z)=\frac{1-2\cos\omega_0\, z^{-1}+z^{-2}}{1-2r\cos\omega_0\, z^{-1}+r^2 z^{-2}},\qquad \omega_0=\frac{2\pi f_0}{f_s}$$

數值例：$f_0=50$、$f_s=500$，$\omega_0=0.2\pi$，$\cos\omega_0\approx0.809$；
$Q=30$ 時 3 dB 頻寬 $\Delta f=f_0/Q\approx1.67$ Hz，
$r\approx e^{-\pi\Delta f/f_s}\approx0.9896$。極點離單位圓僅 0.0104，
這正是振鈴時間長（約 $1/(1-r)\approx96$ samples $\approx0.19$ s）的原因：
每個 QRS 之後 notch 都會「敲鐘」約 0.2 秒。

Numerical example: with $f_0=50$ and $f_s=500$, $\omega_0=0.2\pi$ and $\cos\omega_0\approx0.809$; with $Q=30$ the 3 dB bandwidth is $\Delta f=f_0/Q\approx1.67$ Hz and $r\approx e^{-\pi\Delta f/f_s}\approx0.9896$. The poles are only 0.0104 from the unit circle, which is exactly why the ringing lasts so long (about $1/(1-r)\approx96$ samples $\approx0.19$ s): after every QRS, the notch “rings like a bell” for about 0.2 seconds.

真實案例：香港市電 50 Hz；同一裝置銷往北美需改 60 Hz。寫死 50 Hz 的韌體
跨區使用是真實產品事故的經典來源，應自動偵測工頻。

Real case: Hong Kong mains electricity is 50 Hz; the same device sold in North America must be changed to 60 Hz. Firmware with 50 Hz hard-coded and used across regions is a classic source of real product incidents, so the mains frequency should be detected automatically.

```python
import numpy as np
from scipy import signal

fs, f0, Q = 500, 50.0, 30
b, a = signal.iirnotch(f0, Q, fs)
w, H = signal.freqz(b, a, worN=16384, fs=fs)
mag = 20 * np.log10(abs(H) + 1e-12)
print("notch depth at 50 Hz:", mag[np.argmin(abs(w - 50))], "dB")
print("3 dB bandwidth approx:", f0 / Q, "Hz")
# 手工零極點版（教學用）：r 越接近 1 凹陷越窄、振鈴越久
w0 = 2 * np.pi * f0 / fs
r = np.exp(-np.pi * (f0 / Q) / fs)
b2 = np.poly([np.exp(1j * w0), np.exp(-1j * w0)]).real
a2 = np.poly([r * np.exp(1j * w0), r * np.exp(-1j * w0)]).real
b2 *= np.sum(a2) / np.sum(b2)          # 正規化 DC 增益為 1
print("manual b:", b2, " a:", a2)
```

```mermaid
sequenceDiagram
    participant Sensor
    participant HP as Highpass
    participant Notch
    participant LP as Lowpass
    participant Detector
    Sensor->>HP: raw sample stream
    HP->>Notch: wander removed
    Notch->>LP: 50 Hz removed
    LP->>Detector: clean ECG
    Detector-->>Sensor: heart rate feedback
```

## Deep Dive 5：實現結構、量化與即時性 Structures and Quantization

同一個傳遞函數有無限多種實現，數學等價、數值不等價。直接型 I 存輸入與輸出
歷史；直接型 II（canonical）只存中間狀態、省一半記憶體，但中間節點動態範圍大，
定點運算易溢出；SOS 級聯把高階拆成二階節，是工程預設。

One and the same transfer function has infinitely many realisations, mathematically equivalent but numerically not equivalent. Direct form I stores the input and output history; direct form II (canonical) stores only the intermediate state and halves the memory, but the dynamic range at the intermediate node is large and fixed-point arithmetic overflows easily; an SOS cascade splits a high order into second-order sections and is the engineering default.

$$y[n]=\sum_{k=0}^{N} b_k x[n-k]-\sum_{k=1}^{M} a_k y[n-k]$$

數值例：係數量化到 8-bit 小數，步階 $2^{-8}=0.0039$；4 階 Butterworth
$f_c=40$、$f_s=500$ 的極點半徑約 0.85–0.95，量化擾動把極點移動的量級
與階數敏感度成正比，8-bit 直接型響應可偏離數 dB，SOS 則幾乎不動。
16-bit（步階 $1.5\times10^{-5}$）兩者都安全。

Numerical example: quantizing coefficients to 8-bit fractions gives a step of $2^{-8}=0.0039$; for a 4th-order Butterworth with $f_c=40$ and $f_s=500$, the pole radii are about 0.85–0.95, and the amount by which the quantization perturbation moves the poles is proportional to the order sensitivity, so the 8-bit direct-form response can deviate by several dB while SOS barely moves. At 16 bits (step $1.5\times10^{-5}$), both are safe.

真實案例：低成本血氧儀 MCU 用 16-bit 定點跑 IIR，SOS 加適當縮放（scaling）
是能否通過驗證的關鍵；離線 Python 雙精度永遠看不到這個問題。

Real case: the MCU of a low-cost pulse oximeter runs an IIR filter in 16-bit fixed point, and SOS with appropriate scaling is the key to passing validation; offline Python in double precision never reveals this problem.

```python
import numpy as np
from scipy import signal

fs, fc = 500, 40
sos = signal.butter(4, fc, fs=fs, output="sos")

# 即時逐樣本處理：用 zi 保存狀態，等價於整段 sosfilt
rng = np.random.default_rng(0)
x = rng.standard_normal(1000)
zi = signal.sosfilt_zi(sos) * x[0]
y_rt = np.empty_like(x)
for n in range(len(x)):
    y_rt[n:n+1], zi = signal.sosfilt(sos, x[n:n+1], zi=zi)
y_batch = signal.sosfilt(sos, x)
print("max realtime vs batch diff:", np.max(np.abs(y_rt - y_batch)))

# 量化實驗：直接型係數捨入到 8-bit 小數
b, a = signal.butter(4, fc, fs=fs)
q = lambda v, bits: np.round(v / 2**-bits) * 2**-bits
for bits in (8, 16):
    p = np.roots(q(a, bits))
    print(bits, "bit max pole radius:", np.max(np.abs(p)))
```

原稿 Lab 3 的直接型 II 手寫迴圈與 real-time 狀態索引有誤（狀態更新順序與
$y$ 歷史索引錯位），上例用 `sosfilt` 加 `zi` 是正確且可即時化的寫法；
手寫差分方程時應以此為對照基準驗證。

The hand-written direct-form II loop and real-time state indexing in the original Lab 3 were wrong (the state-update order and the $y$-history indexing were misaligned); the example above using `sosfilt` with `zi` is the correct formulation that can be made real-time, and hand-written difference equations should be verified against it as the reference standard.

```mermaid
classDiagram
    class FilterSpec {
        +fs 500 Hz
        +passband edge
        +stopband edge
        +ripple dB
    }
    class FIRDesign {
        +window method
        +linear phase
        +delay samples
    }
    class IIRDesign {
        +butter cheby ellip
        +SOS cascade
        +pole radius
    }
    FilterSpec --> FIRDesign
    FilterSpec --> IIRDesign
```

## Lab 任務清單與驗收標準 Checklist

- [ ] Lab 1：四種窗的衝激響應、幅度（dB）、相位圖；報告 60 Hz 衰減與過渡帶寬，
      並解釋為何單點衰減不足以排名。
  Lab 1: impulse response, magnitude (dB), and phase plots for the four windows; report the attenuation at 60 Hz and the transition bandwidth, and explain why single-point attenuation is not enough to rank them.
- [ ] Lab 1 修正題：計算去 0.3 Hz 漂移所需 FIR 長度，說明 $M=201$ 的不足，
      改用 IIR 高通或基線相減重做並比較 ST 段形態。
  Lab 1 correction exercise: calculate the FIR length needed to remove 0.3 Hz drift, explain the inadequacy of $M=201$, redo it with an IIR high-pass or baseline subtraction, and compare the ST-segment morphology.
- [ ] Lab 2：四種 IIR 的幅度、相位、group delay、極零圖；標明各設計 $f_c$ 定義差異。
  Lab 2: magnitude, phase, group delay, and pole-zero plots for the four IIR designs; mark the differences in how $f_c$ is defined for each design.
- [ ] Lab 2：notch 頻寬與振鈴時間量測；把 $Q$ 改為 10 與 100 各重跑一次並解釋。
  Lab 2: measure the notch bandwidth and ringing time; rerun with $Q$ changed to 10 and to 100, and explain each result.
- [ ] Lab 2：完整去噪鏈（HP → notch → LP），報告 SNR 改善，並檢查 R 波峰值誤差
      與 ST 段偏移，不只看 SNR。
  Lab 2: the complete denoising chain (HP → notch → LP); report the SNR improvement, and check the R-wave peak error and ST-segment shift, not just the SNR.
- [ ] Lab 3：直接型 I、SOS、逐樣本即時三者輸出差異 $<10^{-10}$（雙精度）。
  Lab 3: the outputs of direct form I, SOS, and sample-by-sample real-time processing differ by $<10^{-10}$ (double precision).
- [ ] Lab 3：8-bit 與 16-bit 量化後的極點半徑與幅度響應，指出失穩門檻。
  Lab 3: pole radii and magnitude responses after 8-bit and 16-bit quantization, indicating the instability threshold.
- [ ] 報告要求：每個結論附數字與單位；凡用 filtfilt 處註明「離線、幅度已平方」。
  Report requirements: every conclusion must come with numbers and units; wherever filtfilt is used, note “offline, magnitude already squared”.

SNR 定義與常見陷阱：

SNR definition and a common trap:

$$\mathrm{SNR}=10\log_{10}\frac{\sum_n s[n]^2}{\sum_n ( \hat{s}[n]-s[n])^2}\ \mathrm{dB}$$

其中 $s$ 是乾淨訊號、$\hat{s}$ 是去噪結果。陷阱：把訊號本身濾掉（例如過度
低通削平 R 波）也能提高這個 SNR，所以必須同時報告峰值與形態誤差。

Here $s$ is the clean signal and $\hat{s}$ is the denoising result. Trap: filtering away the signal itself (for example, excessive low-pass filtering flattening the R wave) can also raise this SNR, so peak and morphology errors must be reported at the same time.

## 詳解 1：對稱 FIR 的延遲與偶數長度高通禁忌

對稱 $h[n]=h[M-1-n]$ 使 $H(e^{j\omega})=e^{-j\omega(M-1)/2}A(\omega)$，
$A$ 為實數，故相位 $=-\omega(M-1)/2$（外加 $A$ 變號處的 $\pi$ 跳變），
group delay 恆為 $(M-1)/2$。$M$ 為偶數（Type II）時
$H(e^{j\pi})=\sum h[n](-1)^n=0$ 被對稱性強制為零，Nyquist 處增益必為零，
所以不能做高通或帶阻——這不是設計技巧問題，是代數必然。

Symmetry $h[n]=h[M-1-n]$ makes $H(e^{j\omega})=e^{-j\omega(M-1)/2}A(\omega)$ with $A$ real, so the phase is $-\omega(M-1)/2$ (plus $\pi$ jumps where $A$ changes sign) and the group delay is constantly $(M-1)/2$. When $M$ is even (Type II), $H(e^{j\pi})=\sum h[n](-1)^n=0$ is forced to zero by the symmetry, so the gain at Nyquist must be zero and the filter cannot be a high-pass or band-stop — this is not a matter of design technique but an algebraic necessity.

## 詳解 2：旁瓣高度是窗的性質，過渡帶寬才是長度的性質

Hamming 窗旁瓣約 $-53$ dB 與 $M$ 幾乎無關；加長 $M$ 只把主瓣與紋波壓窄
（$\Delta f\propto f_s/M$），不降低旁瓣高度。想要更深阻帶必須換窗
（Blackman $-74$ dB）或用 Parks 1972 的 equiripple 設計讓紋波在通帶與
阻帶間最優分配。數值例：$M$ 從 101 加到 401，Hamming 過渡帶從 16.3 Hz
縮到 4.1 Hz，但阻帶最差衰減仍約 53 dB。

The roughly $-53$ dB sidelobes of the Hamming window are almost independent of $M$; lengthening $M$ only narrows the main lobe and the ripple ($\Delta f\propto f_s/M$) and does not lower the sidelobe height. For a deeper stopband one must change the window (Blackman, $-74$ dB) or use the equiripple design of Parks (1972) to distribute the ripple optimally between passband and stopband. Numerical example: increasing $M$ from 101 to 401 shrinks the Hamming transition band from 16.3 Hz to 4.1 Hz, but the worst stopband attenuation remains about 53 dB.

## 詳解 3：$M=201$ 高通的過渡帶與「看起來有效」的假象

$\Delta f\approx3.3\times500/201\approx8.2$ Hz。截止設 0.5 Hz 時，
響應要到約 8 Hz 才完全進入通帶，0.5–8 Hz 之間部分衰減：漂移（0.3 Hz）
確實被壓掉，圖變平了，但 P 波、T 波與 ST 段的低頻能量也被削，形態失真
在時域圖上不易察覺。要把過渡帶壓到 0.5 Hz 需 $M\approx3300$、延遲 3.3 s，
不切實際；正確工具是低階 IIR 高通或基線估計相減。

$\Delta f\approx3.3\times500/201\approx8.2$ Hz. With the cutoff set at 0.5 Hz, the response does not fully enter the passband until about 8 Hz, and 0.5–8 Hz is partly attenuated: the drift (0.3 Hz) is indeed suppressed and the plot flattens, but the low-frequency energy of the P wave, T wave, and ST segment is also cut away, a morphological distortion that is hard to notice in a time-domain plot. Compressing the transition band to 0.5 Hz would need $M\approx3300$ and a delay of 3.3 s, which is impractical; the correct tools are a low-order IIR high-pass or baseline-estimation subtraction.

## 詳解 4：Butterworth 階數計算 vs elliptic

Butterworth 階數公式（通帶邊緣 $\Omega_p$、阻帶邊緣 $\Omega_s$）：

The Butterworth order formula (passband edge $\Omega_p$, stopband edge $\Omega_s$):

$$N\ge \frac{\log_{10}\left(\frac{10^{A_s/10}-1}{10^{A_p/10}-1}\right)}{2\log_{10}(\Omega_s/\Omega_p)}$$

取 $A_s=40$ dB、$A_p=3$ dB、$\Omega_s/\Omega_p=60/40=1.5$：
分子 $\log_{10}(9999/0.995)\approx4.0$，分母 $2\log_{10}1.5\approx0.352$，
$N\ge11.4$，即 12 階。Elliptic 允許通帶 0.5 dB 與阻帶等紋波，用橢圓函數
把過渡帶壓到最窄，5 階即可——代價是非線性相位與振鈴，QRS 形態分析時
未必划算。

Taking $A_s=40$ dB, $A_p=3$ dB, and $\Omega_s/\Omega_p=60/40=1.5$: the numerator is $\log_{10}(9999/0.995)\approx4.0$ and the denominator is $2\log_{10}1.5\approx0.352$, so $N\ge11.4$, i.e. 12th order. An elliptic filter allows 0.5 dB passband ripple and equiripple stopband, using elliptic functions to compress the transition band to its narrowest, so 5th order suffices — at the price of nonlinear phase and ringing, which may not be worthwhile for QRS morphology analysis.

## 詳解 5：Notch 的 $Q$ 交易

$\Delta f=f_0/Q$：$Q=30\to1.67$ Hz，$Q=100\to0.5$ Hz。$r=e^{-\pi\Delta f/f_s}$：
$Q=100$ 時 $r\approx0.9969$，振鈴時間約 $1/(1-r)\approx320$ samples
$=0.64$ s，幾乎每個心跳都疊著上一個 QRS 的振鈴；且工頻漂移 0.2 Hz 就
移出凹陷中心，衰減從理論無限深跌到約 10 dB 量級。$Q=10$（頻寬 5 Hz）
振鈴短、容忍漂移，但挖掉更多 QRS 高頻能量。工程上 $Q$ 在 20–35 是常見折衷。

$\Delta f=f_0/Q$: $Q=30\to1.67$ Hz and $Q=100\to0.5$ Hz. With $r=e^{-\pi\Delta f/f_s}$, at $Q=100$, $r\approx0.9969$ and the ringing time is about $1/(1-r)\approx320$ samples $=0.64$ s, so almost every heartbeat overlaps the ringing of the previous QRS; moreover, a mains drift of 0.2 Hz moves the interference out of the centre of the notch, and the attenuation falls from theoretically infinite depth to roughly the 10 dB order of magnitude. $Q=10$ (5 Hz bandwidth) rings briefly and tolerates drift, but cuts away more high-frequency QRS energy. In engineering practice, $Q$ between 20 and 35 is a common compromise.

## 詳解 6：filtfilt 的截止移動與補償

正反向各濾一次，幅度變 $|H|^2$，原本 $-3$ dB 點變 $-6$ dB，等效截止下移。
4 階 Butterworth 低通設計 $f_c=40$ Hz，filtfilt 後 $-3$ dB 點約在
$40\times( \sqrt{2}-1)^{1/8}\approx40\times0.896\approx35.8$ Hz。
要等效截止恰為 40 Hz，設計值應提高到約 $40/0.896\approx44.6$ Hz。
同理高通 filtfilt 的等效截止上移。報告中寫「40 Hz 低通（filtfilt）」
而不註明平方效應，規格就差了約 10%。

Filtering once forwards and once backwards turns the magnitude into $|H|^2$, so the original $-3$ dB point becomes $-6$ dB and the effective cutoff shifts down. For a 4th-order Butterworth low-pass designed with $f_c=40$ Hz, the $-3$ dB point after filtfilt is at about $40\times( \sqrt{2}-1)^{1/8}\approx40\times0.896\approx35.8$ Hz. For the effective cutoff to be exactly 40 Hz, the design value should be raised to about $40/0.896\approx44.6$ Hz. Likewise, the effective cutoff of a high-pass under filtfilt shifts up. Writing “40 Hz low-pass (filtfilt)” in a report without noting the squaring effect leaves the specification off by about 10%.

## 詳解 7：穩定性、極點與量化失穩

IIR 輸出回授使衝激響應含 $p^n$ 項；$|p|<1$ 才衰減，$|p|\ge1$ 則不衰減
甚至爆炸。FIR 極點全在原點，永遠穩定。量化把分母係數捨入，等於擾動
多項式根；高階直接型根對係數擾動的敏感度可比 SOS 高幾個數量級，
8-bit 量化足以把接近單位圓的極點推出圓外。判準永遠是量化後重算
$\max|p|$ 是否仍 $<1$，且要留裕度而非貼邊。

IIR output feedback makes the impulse response contain $p^n$ terms; only $|p|<1$ decays, while $|p|\ge1$ does not decay and may even explode. All FIR poles are at the origin, so an FIR is always stable. Quantization rounds the denominator coefficients, which is equivalent to perturbing the polynomial roots; the sensitivity of high-order direct-form roots to coefficient perturbation can be several orders of magnitude higher than that of SOS, and 8-bit quantization is enough to push a pole near the unit circle outside it. The criterion is always to recompute after quantization whether $\max|p|$ is still $<1$, leaving margin rather than sitting on the edge.

## 詳解 8：直接型 II 的記憶體節省與動態範圍風險

直接型 II 只存一組中間狀態 $w[n]$，狀態數減半；但 $w$ 是全極點系統的
輸出，諧振峰值可比輸入大數十倍，定點運算下極易溢出，需額外縮放且縮放
又引入量化雜訊。直接型 I 的中間量就是輸入輸出本身，動態範圍可預測。
SOS 級聯再進一步：每節獨立縮放、每對極點隔離，是定點實現的標準答案。

Direct form II stores only one set of intermediate states $w[n]$, halving the number of states; but $w$ is the output of the all-pole system, whose resonance peak can be tens of times larger than the input, so fixed-point arithmetic overflows very easily and needs extra scaling, which in turn introduces quantization noise. The intermediate quantities in direct form I are the input and output themselves, so the dynamic range is predictable. An SOS cascade goes one step further: each section is scaled independently and each pole pair is isolated, which is the standard answer for fixed-point implementation.

## 詳解 9：ST 段怕高通、不怕（適度）低通的原因

ST 段是持續約 100–300 ms 的近直流電平偏移，能量集中在 0.05–2 Hz，
與基線漂移同頻段；0.5 Hz 高通把它當漂移削掉，製造假性 ST 壓低或抬高。
QRS 能量集中在 5–25 Hz，40 Hz 低通主要削肌電與工頻諧波，對 ST 電平
影響小；但低通降到 15 Hz 以下就會削 R 波峰值與 QRS 寬度量測。
結論：診斷模式高通 $\le0.05$ Hz、低通 $\ge150$ Hz；監護模式
0.5–40 Hz 只保證心率，不保證形態。

The ST segment is a near-DC level shift lasting about 100–300 ms, with energy concentrated at 0.05–2 Hz, in the same band as baseline wander; a 0.5 Hz high-pass cuts it away as if it were drift, creating false ST depression or elevation. QRS energy is concentrated at 5–25 Hz, and a 40 Hz low-pass mainly cuts muscle noise and powerline harmonics, with little effect on the ST level; but lowering the low-pass below 15 Hz cuts into R-wave peak and QRS-width measurements. Conclusion: in diagnostic mode the high-pass is $\le0.05$ Hz and the low-pass $\ge150$ Hz; monitor mode at 0.5–40 Hz guarantees heart rate only, not morphology.

## 詳解 10：延遲預算如何反推設計

延遲 40 ms、$f_s=500$ Hz 即 20 samples；FIR 延遲 $(M-1)/2\le20$
得 $M\le41$。Hamming 窗 $M=41$ 過渡帶 $\approx3.3\times500/41\approx40$ Hz，
做 40 Hz 低通時阻帶要到約 80 Hz 才達標，50 Hz 工頻幾乎不衰減。
讓步選項：改用低階 IIR（延遲隨頻率變、約數 ms）加 notch，或接受
監護級規格。這個計算說明即時系統先被延遲預算定義，再談頻率規格，
順序不可顛倒。

A delay of 40 ms at $f_s=500$ Hz is 20 samples; the FIR delay $(M-1)/2\le20$ gives $M\le41$. A Hamming window with $M=41$ has a transition band of about $3.3\times500/41\approx40$ Hz, so for a 40 Hz low-pass the stopband does not meet specification until about 80 Hz, and 50 Hz powerline interference is barely attenuated. Compromise options: use a low-order IIR (delay varying with frequency, on the order of a few ms) plus a notch, or accept monitor-grade specifications. This calculation shows that a real-time system is defined first by its delay budget and only then by its frequency specifications; the order cannot be reversed.

## 總結與延伸閱讀

本週的判準只有一句：**先寫規格（通帶、阻帶、紋波、延遲、實現字長），
再選結構，最後才寫 code**。FIR 買線性相位付延遲，IIR 買陡峭付相位與
量化敏感度，notch 買單頻深度付振鈴，filtfilt 買零相位付離線限制。

This week's criterion is a single sentence: **write the specification first (passband, stopband, ripple, delay, implementation word length), then choose the structure, and only finally write code**. An FIR buys linear phase and pays in delay, an IIR buys steepness and pays in phase and quantization sensitivity, a notch buys single-frequency depth and pays in ringing, and filtfilt buys zero phase and pays with the offline restriction.

- Butterworth 1930，最大平坦濾波器的原始論文。
  Butterworth (1930), the original paper on maximally flat filters.
- Parks 1972 與 McClellan 1973，equiripple FIR 與 Remez 交換演算法。
  Parks (1972) and McClellan (1973), equiripple FIR design and the Remez exchange algorithm.
- Kaiser 1974，窗函數與長度估計；Rabiner 1975，FIR 設計綜述。
  Kaiser (1974), window functions and length estimation; Rabiner (1975), a review of FIR design.
- Pan 1985，QRS 偵測的經典即時演算法；Hamilton 1986，其後續改進。
  Pan (1985), the classic real-time algorithm for QRS detection; Hamilton (1986), its subsequent improvement.
- Oppenheim 2010，《Discrete-Time Signal Processing》第 3 版，濾波器設計章節。
  Oppenheim (2010), *Discrete-Time Signal Processing*, 3rd edition, the chapters on filter design.

**Maintainer**：BME Bootcamp | **Week 9** | **BMED2500：FIR/IIR Filters & ECG Denoising**
