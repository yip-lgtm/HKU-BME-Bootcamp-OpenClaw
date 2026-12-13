# Week 9 Code Lab — FIR/IIR Filters & ECG Denoising (BMED2500)

> **Topics 主題**：FIR filter design（windowing、Parks–McClellan）、IIR filter design
> （Butterworth、Chebyshev、elliptic）、notch filter、filter structures、ECG/EEG denoising。
> **Prerequisites 前置知識**：numpy、matplotlib、scipy.signal；z-transform、frequency response。
> **Estimated time 預計時間**：2–3 小時。**Sampling rate 全 lab 統一**：$f_s=500$ Hz，除非另有說明。

本 lab 的核心問題不是「怎樣把曲線變平滑」，而是：**每一個 filter 都在用延遲、相位扭曲、
通帶紋波或過渡帶寬度，交換你想要的衰減**。心電圖 ECG 的 QRS 波群寬約 80–120 ms、
ST 段是低頻且臨床上關鍵的形態；一個把 baseline wander 清得乾乾淨淨的高通濾波器，
同時可以把 ST 段抬高或壓低，製造出不存在的缺血假象。所以本週每一節都要同時回答三件事：
頻率響應 $|H(e^{j\omega})|$ 如何、相位與 group delay 如何、以及它對真實波形做了什麼。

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
- **BME 應用**：ECG 監護模式常用 0.5–40 Hz 帶通；診斷模式則需約 0.05–150 Hz，
  因為 ST 段與 QRS 高頻成分都要保留。同一條 ECG，兩個模式的「正確」濾波器完全不同。
- **具體數字**：4 階 Butterworth 低通、$f_c=40$ Hz，在 50 Hz 的衰減只有
  $10\log_{10}(1+(50/40)^8)=10\log_{10}(1+5.96)\approx 8.4$ dB——遠不足以清除工頻，
  這正是需要 notch 的原因，而不是把低通階數無限加大。

### 模型 2：FIR 線性相位買的是「純延遲」，代價是長度——Parks 1972

- **機制**：對稱係數 $h[n]=h[M-1-n]$ 的 FIR 相位嚴格線性，group delay 恆為
  $(M-1)/2$ samples。Parks 1972 與 McClellan 1973 的 equiripple 設計（Remez exchange）
  在給定長度下最小化最大誤差，是同長度 FIR 中過渡帶最窄的。
- **BME 應用**：QRS 偵測（Pan 1985 的 Pan–Tompkins 演算法）要求 R 波峰位置不被
  相位扭曲移動；線性相位保證所有頻率成分延遲相同，峰位只需減去已知常數。
- **具體數字**：$M=101$、$f_s=500$ Hz 的 FIR 延遲 $=50$ samples $=100$ ms。
  即時警報系統若要求延遲 < 50 ms，這個濾波器即使頻率響應完美也不合格。

### 模型 3：窗函數是「主瓣寬度換旁瓣高度」的交易——Kaiser 1974

- **機制**：窗法 FIR 是把理想 sinc 衝激響應截斷再乘窗；頻率域等於理想響應與窗譜卷積。
  矩形窗主瓣最窄但旁瓣只有約 $-13$ dB（Gibbs 現象）；Hamming 窗旁瓣約 $-53$ dB
  但主瓣約寬一倍；Blackman 旁瓣約 $-74$ dB、主瓣更寬。Kaiser 1974 的窗用參數
  $\beta$ 連續調節這筆交易，並給出長度估計公式。
- **BME 應用**：EEG alpha 波（8–13 Hz）與肌電雜訊（>20 Hz）分離時，旁瓣洩漏會把
  強肌電成分漏進 alpha 頻帶，假裝成腦波功率上升。
- **具體數字**：Hamming 窗過渡帶寬約 $\Delta f \approx 3.3 f_s/M$。$M=101$、
  $f_s=500$ 時 $\Delta f\approx16.3$ Hz——用它做 40 Hz 低通尚可；做 0.5 Hz 高通
  去基線漂移則需要 $M\approx 3.3\times500/0.5=3300$ 階，延遲 3.3 秒。這是原稿
  $M=201$ 設定最容易誤導人的地方：201 階的過渡帶約 8.2 Hz，根本分不開 0.3 Hz
  漂移與 1 Hz 的心跳基頻。

### 模型 4：極點靠近單位圓 = 陡峭但脆弱——Chebyshev 1854 的多項式遺產

- **機制**：IIR 的陡峭來自極點逼近單位圓；Chebyshev 1854 的多項式讓通帶或阻帶
  誤差等紋波（equiripple），同階數下過渡帶比 Butterworth 窄。代價是相位非線性、
  階躍響應振鈴（ringing），且極點對係數量化極敏感。
- **BME 應用**：植入式裝置（pacemaker 感測前端）算力與功耗受限，2–4 階 IIR 就能
  完成 FIR 需要上百階的工作；但振鈴可能被誤判為額外心跳。
- **具體數字**：5 階、$f_c=40$ Hz 時 elliptic（0.5 dB 通帶紋波、40 dB 阻帶）
  在 60 Hz 已達 40 dB 衰減；同規格 Butterworth 需要約 12 階（見詳解 4 的計算）。

### 模型 5：零相位是離線的特權，不是即時的免費午餐——Rabiner 1975

- **機制**：filtfilt 正向濾一次、反向再濾一次，相位互相抵消，但幅度變成
  $|H|^2$：階數等效加倍、$-3$ dB 點變成 $-6$ dB、實際截止頻率下移。
  Rabiner 1975 系統整理了 FIR 設計與實現的取捨，這個「平方效應」是其中最常被忽略的。
- **BME 應用**：離線研究分析 ECG 可用 filtfilt 保護 ST 段形態；即時監護與
  閉環刺激（closed-loop stimulation）不能用，因為它需要未來樣本。
- **具體數字**：2 階 Butterworth 高通 $f_c=0.5$ Hz 經 filtfilt 後，在 0.5 Hz 的
  衰減是 6 dB 而非 3 dB；若規格要求 0.5 Hz 處恰為 $-3$ dB，設計截止要先上調補償。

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
- **乙派（基線估計，如中值濾波或樣條擬合）最強論證**：0.5 Hz 高通會扭曲 ST 段，
  臨床指引對診斷 ECG 要求高通截止低至 0.05 Hz；先估計基線再相減可保留低頻形態。
- **含意 implication**：答案取決於下游任務——數心率用高通，判讀缺血用基線相減。
  把監護模式的濾波鏈拿去做 ST 分析，是真實的臨床錯誤來源。

### 分歧 2：50 Hz 干擾該用 notch 挖掉，還是用自適應消噪？

- **甲派（notch）**：零點精確放在 50 Hz，$Q=30$ 時頻寬僅約 1.67 Hz，對 QRS
  能量損失極小，實現只要一個二階節。
- **乙派（adaptive noise cancelling）**：市電頻率會漂移（49.8–50.2 Hz），固定
  notch 在漂移時衰減驟降；自適應濾波器追蹤干擾的相位與幅度，Hamilton 1986
  之後的 QRS 偵測文獻亦指出 notch 的振鈴會污染波形。
- **含意**：固定 notch 適合頻率穩定的實驗室數據；可穿戴裝置在電網邊緣地區
  應考慮自適應或至少量測實際工頻再調 notch 中心。

### 分歧 3：高階 IIR 直接型係數 vs SOS 級聯，差別只是「數值潔癖」嗎？

- **甲派（直接型夠用）**：雙精度浮點下 4–5 階直接型誤差在 $10^{-12}$ 量級，
  教學與離線分析無需 SOS。
- **乙派（必須 SOS）**：極點對係數的敏感度隨階數急升；8-bit 或 16-bit 定點
  實現時直接型極點可被推出單位圓而失穩，SOS 把每對共軛極點隔離，敏感度大幅下降。
- **含意**：在筆記本上跑 scipy 兩者無異；在 MCU 上跑定點運算，SOS 是正確性問題，
  不是風格問題。本 lab Lab 3 會量化這一點。

## 10 個深度問題

1. 為什麼對稱 FIR 的 group delay 恰好是 $(M-1)/2$，而 $M$ 為偶數時不能做高通？
2. Hamming 窗旁瓣 $-53$ dB 是窗的性質還是長度的性質？加長 $M$ 改善什麼、不改善什麼？
3. 用 $M=201$、$f_s=500$ Hz 的 FIR 高通去 0.3 Hz 基線漂移，實際過渡帶多寬？
   為什麼它「看起來有效」卻在原理上不合格？
4. 規格：通帶至 40 Hz、阻帶自 60 Hz 起衰減 40 dB。Butterworth 需要幾階？
   為什麼 elliptic 5 階就夠？
5. notch 的 $Q$ 從 30 提高到 100，頻寬、振鈴時間、對工頻漂移的容忍度各如何變化？
6. filtfilt 之後截止頻率為什麼移動？要讓等效 $-3$ dB 點落在 40 Hz，設計值應改多少？
7. 為什麼 IIR 極點必須在單位圓內，而 FIR 永遠穩定？量化如何把極點推出圓外？
8. 直接型 II 比直接型 I 省一半狀態變量，為什麼定點實現反而更危險？
9. ECG 的 ST 段分析為什麼怕 0.5 Hz 高通，卻不怕 40 Hz 低通？用頻譜能量回答。
10. 即時系統延遲預算 40 ms、$f_s=500$ Hz：FIR 長度上限是多少？
    這迫使你在哪個規格上讓步？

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

$$h_d[n]=\frac{\sin(\omega_c (n-\alpha))}{\pi (n-\alpha)},\qquad \alpha=\frac{M-1}{2}$$

其中 $\omega_c=2\pi f_c/f_s$ 是數字截止角頻率，$\alpha$ 是對稱中心。
數值例：$f_c=40$、$f_s=500$，$\omega_c=0.16\pi$；中心值
$h_d[\alpha]=\omega_c/\pi=0.16$。乘 Hamming 窗後正規化使 DC 增益為 1。

真實案例：Pan 1985 的 QRS 偵測前端用 5–15 Hz 帶通強調 QRS 能量；若用矩形窗
FIR，$-13$ dB 旁瓣讓 50 Hz 工頻漏入通帶，微分後被放大成假峰。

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

$$H_{HP}(z)=1-H_{LP}(z)\quad\Longleftrightarrow\quad h_{HP}[n]=\delta[n]-h_{LP}[n]$$

頻譜反轉（spectral inversion）要求 $M$ 為奇數，否則中心不在樣本上。
數值例：原稿 $M=201$ Hamming 高通、$f_c=0.5$ Hz，過渡帶
$\Delta f\approx3.3\times500/201\approx8.2$ Hz，意味 0.5 Hz 以下與約 8 Hz
之間是灰色地帶——P 波與 T 波的低頻能量被部分衰減，圖上卻因為漂移消失而
「看起來很好」。正確做法：離線用 2 階 Butterworth 高通 $f_c=0.5$ Hz 加
filtfilt（監護）或 $f_c=0.05$ Hz（診斷），或用中值濾波估計基線相減。

真實案例：運動壓力測試中基線漂移可達數 mV，與 ST 段變化（0.1 mV 即有意義）
差一個數量級；濾波選擇直接決定判讀是否可信。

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

$$|H(j\Omega)|^2=\frac{1}{1+\varepsilon^2 T_N^2(\Omega/\Omega_c)}$$

$T_N$ 是 $N$ 階 Chebyshev 多項式，$\varepsilon$ 由通帶紋波決定：
0.5 dB 紋波對應 $\varepsilon=\sqrt{10^{0.05}-1}\approx0.349$。
數值例見模型 1：4 階 Butterworth 在 $1.25f_c$ 處僅衰減 8.4 dB。

真實案例：EEG 前端抗混疊（anti-aliasing）濾波器多選 Butterworth 或 Bessel，
因為相位線性度影響誘發電位（evoked potential）的潛伏期量測；
elliptic 的振鈴會偽造出波形成分。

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

$$H(z)=\frac{1-2\cos\omega_0\, z^{-1}+z^{-2}}{1-2r\cos\omega_0\, z^{-1}+r^2 z^{-2}},\qquad \omega_0=\frac{2\pi f_0}{f_s}$$

數值例：$f_0=50$、$f_s=500$，$\omega_0=0.2\pi$，$\cos\omega_0\approx0.809$；
$Q=30$ 時 3 dB 頻寬 $\Delta f=f_0/Q\approx1.67$ Hz，
$r\approx e^{-\pi\Delta f/f_s}\approx0.9896$。極點離單位圓僅 0.0104，
這正是振鈴時間長（約 $1/(1-r)\approx96$ samples $\approx0.19$ s）的原因：
每個 QRS 之後 notch 都會「敲鐘」約 0.2 秒。

真實案例：香港市電 50 Hz；同一裝置銷往北美需改 60 Hz。寫死 50 Hz 的韌體
跨區使用是真實產品事故的經典來源，應自動偵測工頻。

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

$$y[n]=\sum_{k=0}^{N} b_k x[n-k]-\sum_{k=1}^{M} a_k y[n-k]$$

數值例：係數量化到 8-bit 小數，步階 $2^{-8}=0.0039$；4 階 Butterworth
$f_c=40$、$f_s=500$ 的極點半徑約 0.85–0.95，量化擾動把極點移動的量級
與階數敏感度成正比，8-bit 直接型響應可偏離數 dB，SOS 則幾乎不動。
16-bit（步階 $1.5\times10^{-5}$）兩者都安全。

真實案例：低成本血氧儀 MCU 用 16-bit 定點跑 IIR，SOS 加適當縮放（scaling）
是能否通過驗證的關鍵；離線 Python 雙精度永遠看不到這個問題。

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
- [ ] Lab 1 修正題：計算去 0.3 Hz 漂移所需 FIR 長度，說明 $M=201$ 的不足，
      改用 IIR 高通或基線相減重做並比較 ST 段形態。
- [ ] Lab 2：四種 IIR 的幅度、相位、group delay、極零圖；標明各設計 $f_c$ 定義差異。
- [ ] Lab 2：notch 頻寬與振鈴時間量測；把 $Q$ 改為 10 與 100 各重跑一次並解釋。
- [ ] Lab 2：完整去噪鏈（HP → notch → LP），報告 SNR 改善，並檢查 R 波峰值誤差
      與 ST 段偏移，不只看 SNR。
- [ ] Lab 3：直接型 I、SOS、逐樣本即時三者輸出差異 $<10^{-10}$（雙精度）。
- [ ] Lab 3：8-bit 與 16-bit 量化後的極點半徑與幅度響應，指出失穩門檻。
- [ ] 報告要求：每個結論附數字與單位；凡用 filtfilt 處註明「離線、幅度已平方」。

SNR 定義與常見陷阱：

$$\mathrm{SNR}=10\log_{10}\frac{\sum_n s[n]^2}{\sum_n ( \hat{s}[n]-s[n])^2}\ \mathrm{dB}$$

其中 $s$ 是乾淨訊號、$\hat{s}$ 是去噪結果。陷阱：把訊號本身濾掉（例如過度
低通削平 R 波）也能提高這個 SNR，所以必須同時報告峰值與形態誤差。

## 詳解 1：對稱 FIR 的延遲與偶數長度高通禁忌

對稱 $h[n]=h[M-1-n]$ 使 $H(e^{j\omega})=e^{-j\omega(M-1)/2}A(\omega)$，
$A$ 為實數，故相位 $=-\omega(M-1)/2$（外加 $A$ 變號處的 $\pi$ 跳變），
group delay 恆為 $(M-1)/2$。$M$ 為偶數（Type II）時
$H(e^{j\pi})=\sum h[n](-1)^n=0$ 被對稱性強制為零，Nyquist 處增益必為零，
所以不能做高通或帶阻——這不是設計技巧問題，是代數必然。

## 詳解 2：旁瓣高度是窗的性質，過渡帶寬才是長度的性質

Hamming 窗旁瓣約 $-53$ dB 與 $M$ 幾乎無關；加長 $M$ 只把主瓣與紋波壓窄
（$\Delta f\propto f_s/M$），不降低旁瓣高度。想要更深阻帶必須換窗
（Blackman $-74$ dB）或用 Parks 1972 的 equiripple 設計讓紋波在通帶與
阻帶間最優分配。數值例：$M$ 從 101 加到 401，Hamming 過渡帶從 16.3 Hz
縮到 4.1 Hz，但阻帶最差衰減仍約 53 dB。

## 詳解 3：$M=201$ 高通的過渡帶與「看起來有效」的假象

$\Delta f\approx3.3\times500/201\approx8.2$ Hz。截止設 0.5 Hz 時，
響應要到約 8 Hz 才完全進入通帶，0.5–8 Hz 之間部分衰減：漂移（0.3 Hz）
確實被壓掉，圖變平了，但 P 波、T 波與 ST 段的低頻能量也被削，形態失真
在時域圖上不易察覺。要把過渡帶壓到 0.5 Hz 需 $M\approx3300$、延遲 3.3 s，
不切實際；正確工具是低階 IIR 高通或基線估計相減。

## 詳解 4：Butterworth 階數計算 vs elliptic

Butterworth 階數公式（通帶邊緣 $\Omega_p$、阻帶邊緣 $\Omega_s$）：

$$N\ge \frac{\log_{10}\left(\frac{10^{A_s/10}-1}{10^{A_p/10}-1}\right)}{2\log_{10}(\Omega_s/\Omega_p)}$$

取 $A_s=40$ dB、$A_p=3$ dB、$\Omega_s/\Omega_p=60/40=1.5$：
分子 $\log_{10}(9999/0.995)\approx4.0$，分母 $2\log_{10}1.5\approx0.352$，
$N\ge11.4$，即 12 階。Elliptic 允許通帶 0.5 dB 與阻帶等紋波，用橢圓函數
把過渡帶壓到最窄，5 階即可——代價是非線性相位與振鈴，QRS 形態分析時
未必划算。

## 詳解 5：Notch 的 $Q$ 交易

$\Delta f=f_0/Q$：$Q=30\to1.67$ Hz，$Q=100\to0.5$ Hz。$r=e^{-\pi\Delta f/f_s}$：
$Q=100$ 時 $r\approx0.9969$，振鈴時間約 $1/(1-r)\approx320$ samples
$=0.64$ s，幾乎每個心跳都疊著上一個 QRS 的振鈴；且工頻漂移 0.2 Hz 就
移出凹陷中心，衰減從理論無限深跌到約 10 dB 量級。$Q=10$（頻寬 5 Hz）
振鈴短、容忍漂移，但挖掉更多 QRS 高頻能量。工程上 $Q$ 在 20–35 是常見折衷。

## 詳解 6：filtfilt 的截止移動與補償

正反向各濾一次，幅度變 $|H|^2$，原本 $-3$ dB 點變 $-6$ dB，等效截止下移。
4 階 Butterworth 低通設計 $f_c=40$ Hz，filtfilt 後 $-3$ dB 點約在
$40\times( \sqrt{2}-1)^{1/8}\approx40\times0.896\approx35.8$ Hz。
要等效截止恰為 40 Hz，設計值應提高到約 $40/0.896\approx44.6$ Hz。
同理高通 filtfilt 的等效截止上移。報告中寫「40 Hz 低通（filtfilt）」
而不註明平方效應，規格就差了約 10%。

## 詳解 7：穩定性、極點與量化失穩

IIR 輸出回授使衝激響應含 $p^n$ 項；$|p|<1$ 才衰減，$|p|\ge1$ 則不衰減
甚至爆炸。FIR 極點全在原點，永遠穩定。量化把分母係數捨入，等於擾動
多項式根；高階直接型根對係數擾動的敏感度可比 SOS 高幾個數量級，
8-bit 量化足以把接近單位圓的極點推出圓外。判準永遠是量化後重算
$\max|p|$ 是否仍 $<1$，且要留裕度而非貼邊。

## 詳解 8：直接型 II 的記憶體節省與動態範圍風險

直接型 II 只存一組中間狀態 $w[n]$，狀態數減半；但 $w$ 是全極點系統的
輸出，諧振峰值可比輸入大數十倍，定點運算下極易溢出，需額外縮放且縮放
又引入量化雜訊。直接型 I 的中間量就是輸入輸出本身，動態範圍可預測。
SOS 級聯再進一步：每節獨立縮放、每對極點隔離，是定點實現的標準答案。

## 詳解 9：ST 段怕高通、不怕（適度）低通的原因

ST 段是持續約 100–300 ms 的近直流電平偏移，能量集中在 0.05–2 Hz，
與基線漂移同頻段；0.5 Hz 高通把它當漂移削掉，製造假性 ST 壓低或抬高。
QRS 能量集中在 5–25 Hz，40 Hz 低通主要削肌電與工頻諧波，對 ST 電平
影響小；但低通降到 15 Hz 以下就會削 R 波峰值與 QRS 寬度量測。
結論：診斷模式高通 $\le0.05$ Hz、低通 $\ge150$ Hz；監護模式
0.5–40 Hz 只保證心率，不保證形態。

## 詳解 10：延遲預算如何反推設計

延遲 40 ms、$f_s=500$ Hz 即 20 samples；FIR 延遲 $(M-1)/2\le20$
得 $M\le41$。Hamming 窗 $M=41$ 過渡帶 $\approx3.3\times500/41\approx40$ Hz，
做 40 Hz 低通時阻帶要到約 80 Hz 才達標，50 Hz 工頻幾乎不衰減。
讓步選項：改用低階 IIR（延遲隨頻率變、約數 ms）加 notch，或接受
監護級規格。這個計算說明即時系統先被延遲預算定義，再談頻率規格，
順序不可顛倒。

## 總結與延伸閱讀

本週的判準只有一句：**先寫規格（通帶、阻帶、紋波、延遲、實現字長），
再選結構，最後才寫 code**。FIR 買線性相位付延遲，IIR 買陡峭付相位與
量化敏感度，notch 買單頻深度付振鈴，filtfilt 買零相位付離線限制。

- Butterworth 1930，最大平坦濾波器的原始論文。
- Parks 1972 與 McClellan 1973，equiripple FIR 與 Remez 交換演算法。
- Kaiser 1974，窗函數與長度估計；Rabiner 1975，FIR 設計綜述。
- Pan 1985，QRS 偵測的經典即時演算法；Hamilton 1986，其後續改進。
- Oppenheim 2010，《Discrete-Time Signal Processing》第 3 版，濾波器設計章節。

**Maintainer**：BME Bootcamp | **Week 9** | **BMED2500：FIR/IIR Filters & ECG Denoising**
