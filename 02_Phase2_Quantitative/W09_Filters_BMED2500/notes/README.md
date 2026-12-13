# Week 9 Notes — FIR/IIR Filters & Signal Processing Tools (BMED2500)

## 本週定位 Week Overview

本週是 BMED2500 由「看懂訊號」走向「改造訊號」的分水嶺。心電圖 ECG 的基線漂移
baseline wander 約在 0.05–0.5 Hz，工頻干擾 powerline interference 在 50 Hz，
肌電噪聲 EMG noise 則寬頻地散布在 20–500 Hz；腦電圖 EEG 的 alpha 節律在
8–13 Hz，而眼動偽影 EOG artefact 集中在 0–4 Hz。濾波器 filter 的任務不是把
訊號「變漂亮」，而是在可量化、可審查的規格下，保留臨床資訊、壓抑指定干擾，
並且誠實交代自己付出的代價：延遲 latency、振鈴 ringing、相位失真 phase
distortion 與計算量。一個好的生物醫學工程師設計濾波器時，先問四件事：
要保留甚麼、要壓抑甚麼、容許多少失真、系統是即時 real-time 還是離線
offline 分析？這四個答案決定了 FIR 還是 IIR、階數 order 多高、用甚麼窗口，
以及最後用甚麼指標驗證。

This week treats the digital filter as a clinical measurement decision, not a
cosmetic smoothing trick. Every specification — passband edge, stopband
attenuation, group delay — trades against something else, and the notes below
make those trades explicit with numbers.

### 中英對照術語表 Terminology

| 中文 | English | 一句話定義 |
|---|---|---|
| 有限脈衝響應 | Finite Impulse Response, FIR | 輸出只依賴有限個過去輸入樣本 |
| 無限脈衝響應 | Infinite Impulse Response, IIR | 輸出回授到自身，響應理論上無限長 |
| 截止頻率 | Cutoff frequency | 增益下降至 −3 dB 的頻率 |
| 通帶 | Passband | 希望原樣通過的頻率範圍 |
| 阻帶 | Stopband | 希望大幅衰減的頻率範圍 |
| 過渡帶 | Transition band | 通帶與阻帶之間的灰色地帶 |
| 紋波 | Ripple | 通帶或阻帶內增益的起伏 |
| 線性相位 | Linear phase | 所有頻率延遲相同，波形不變形 |
| 群延遲 | Group delay | 相位對頻率的負導數，包絡的延遲 |
| 頻譜洩漏 | Spectral leakage | 能量由真實頻率洩漏到鄰近頻率 |
| 窗口函數 | Window function | 截斷前對序列兩端加權衰減的函數 |
| 雙線性變換 | Bilinear transform | 把模擬濾波器映射到數字域的方法 |
| 頻率預畸變 | Frequency prewarping | 預先修正雙線性變換的頻率壓縮 |
| 極點與零點 | Poles and zeros | 系統函數分母與分子的根 |
| 二階節 | Second-order section, SOS | 把高階濾波器拆成級聯的二階小節 |
| 量化誤差 | Quantisation error | 係數以有限位元儲存造成的偏差 |
| 基線漂移 | Baseline wander | 呼吸與電極移動造成的低頻漂移 |
| 振鈴 | Ringing | 陡峭濾波在尖峰附近引起的衰減振盪 |

```mermaid
flowchart LR
    A[原始生理訊號] --> B[抗混疊與採樣]
    B --> C[濾波規格制定]
    C --> D[FIR 或 IIR 選擇]
    D --> E[係數設計]
    E --> F[頻率響應驗證]
    F --> G[臨床波形檢查]
    G --> H[部署與監測]
```

## 5 個核心心智模型

### 模型 1：FIR 與 IIR 是兩種哲學 — Two Filter Philosophies

**學者與年份**：Butterworth 1930 提出最大平坦幅度 maximally flat magnitude
的模擬原型；Parks 1972 與 McClellan 1972 把等紋波逼近 equiripple
approximation 帶進 FIR 設計，令 FIR 從「截斷理想響應」升級為「最優逼近」。

**機制 mechanism**：FIR 只有前饋 feedforward，輸出是最近 M+1 個輸入的加權和，
脈衝響應在 M 之後嚴格為零；IIR 同時有回授 feedback，過去的輸出不斷回流，
等效記憶無限長。回授令 IIR 以很少的係數換取陡峭的頻率選擇性，但也帶來
穩定性風險與非線性相位。FIR 的對稱係數可以做到嚴格線性相位，代價是階數
往往要高得多。

**BME 應用**：離線 ECG 波形分析（量測 ST 段、QRS 寬度）偏好線性相位 FIR，
因為波形形狀本身就是診斷資訊；可穿戴裝置即時移除基線漂移則常用低階 IIR
高通，因為電池與運算預算有限。

**具體數字**：在 500 Hz 採樣下，要把 50 Hz 工頻壓低 40 dB 且過渡帶寬
10 Hz，IIR 橢圓濾波器約需 4–6 階，FIR 等紋波設計約需 60–90 個抽頭 taps；
但 FIR 的群延遲是固定的 (N−1)/2 個樣本，81 抽頭即延遲 40 個樣本 = 80 ms，
對即時除顫器節律判斷可能太慢，對離線報告則毫無問題。

### 模型 2：窗口是洩漏與分辨率的交換 — Windows Trade Leakage for Resolution

**學者與年份**：Blackman 1958 與 Tukey 1958 在功率譜估計中系統化了窗口
技術；Kaiser 1974 提出可調參數窗口，讓設計者用一個參數 β 連續交換主瓣
寬度與旁瓣高度。

**機制 mechanism**：理想低通的脈衝響應是無限長 sinc，截斷等於乘上矩形窗，
頻域上等於與 sinc 卷積，於是每個頻率成分都被「抹開」，旁瓣只有 −13.3 dB，
這就是 Gibbs 振盪與頻譜洩漏的來源。平滑窗口把序列兩端壓向零，旁瓣大幅
下降，但主瓣變寬，過渡帶隨之變寬。窗口選擇本質上是在「看得清相鄰頻率」
與「壓得住遠處干擾」之間下注。

**BME 應用**：分析 EEG 時，強大的 alpha 峰（10 Hz）旁邊若有微弱的 theta
活動，矩形窗的洩漏會淹沒 theta；Hann 窗旁瓣 −31.5 dB 令兩者可分辨。
設計 FIR 時，Hamming 窗旁瓣 −41.9 dB 適合一般用途，Blackman 窗 −58.1 dB
適合要求高阻帶衰減的場合。

**具體數字**：同樣 51 抽頭、截止 100 Hz、採樣 1000 Hz，矩形窗過渡帶最窄
但阻帶衰減僅約 21 dB；Hamming 窗衰減約 53 dB；Blackman 窗約 74 dB，
但過渡帶約為矩形窗的三倍。要同時要窄過渡帶與深衰減，只能加長濾波器。

### 模型 3：IIR 是模擬原型的數字化 — Digitising Analog Prototypes

**學者與年份**：Chebyshev 1854 的多項式後來成為等紋波濾波器的數學骨架；
Cauer 1931 發展了橢圓函數濾波器；Oppenheim 1975 與 Schafer 1975 把雙線性
變換與預畸變整理成教科書標準流程。

**機制 mechanism**：先在 s 平面設計成熟的模擬原型（Butterworth 平坦、
Chebyshev 通帶等紋波、橢圓兩邊等紋波且過渡最陡），再用雙線性變換把整個
s 平面壓進 z 平面單位圓。左半平面映射到圓內，所以穩定性自動保留；但
頻率軸被非線性壓縮，必須預畸變 prewarping 才能讓截止頻率落在指定位置。

**BME 應用**：血壓波形監測需要平坦通帶以免收縮壓讀數被紋波污染，選
Butterworth；呼吸阻抗訊號要銳利切除心跳干擾，選 Chebyshev 或橢圓。

**具體數字**：採樣 1000 Hz、期望數字截止 100 Hz，預畸變後的模擬截止是
(1000/π)·tan(π·100/1000) ≈ 103.4 Hz；若忘記預畸變直接用 100 Hz 設計，
實際數字截止會偏低約 3%，在 400 Hz 附近偏差更可達兩成以上。

### 模型 4：線性相位保護波形 — Linear Phase Protects Morphology

**學者與年份**：Herrmann 1971 系統整理了線性相位 FIR 的四種類型；
Rabiner 1975 總結了數字濾波器設計的實務準則，強調相位在波形判讀中的角色。

**機制 mechanism**：若相位與頻率成正比，所有頻率成分延遲相同，合成波形
只是整體平移，形狀不變。FIR 係數對稱 h[n] = h[M−n] 是充分條件。IIR 的
極點令相位必然非線性，尤其在截止頻率附近群延遲隆起，尖峰會被抹平、
不對稱化，甚至出現假性的 ST 段偏移。

**BME 應用**：診斷級 ECG 標準要求頻寬 0.05–150 Hz 且相位失真受控，
因為 0.1 mV 的 ST 段偏移就可能改變心肌缺血的判斷；監護級 ECG 只需
0.5–40 Hz 看節律，相位要求寬鬆得多。

**具體數字**：一個 4 階 Butterworth 高通（0.5 Hz）在 1 Hz 處群延遲可比
10 Hz 處多出數百毫秒，T 波與 ST 段因此被扭曲；對稱 FIR 則把所有成分
一律延遲 (N−1)/2 樣本，事後平移即可完全補償。

### 模型 5：結構決定數值命運 — Structure Determines Numerical Fate

**學者與年份**：Jackson 1970 分析了數字濾波器的量化與溢出效應；
Oppenheim 1975 指出同一系統函數的不同實現結構有截然不同的數值敏感度。

**機制 mechanism**：直接形式 direct form 把所有極點塞進一個高階多項式，
係數的微小量化誤差會令極點大幅移動，階數越高越嚴重；串聯二階節 SOS
把極點成對隔離，每節只管一對共軛極點，誤差不互相放大。並聯形式則令
各節獨立，適合需要控制直流增益的場合。

**BME 應用**：植入式裝置與低成本監護儀常用 16 位元定點運算，高階 IIR
若用直接形式，係數量化後極點可能跑出單位圓而自激振盪；SOS 是業界
預設，SciPy 的 sosfilt 亦為官方推薦。

**具體數字**：8 階 Butterworth 低通（截止僅為採樣率的 1%）用直接形式
雙精度尚可，量化到 16 位元後頻率響應可偏離數 dB；拆成 4 個 SOS 後
同樣量化誤差造成的偏差通常小一個數量級以上。

```mermaid
mindmap
  root((濾波器設計))
    FIR
      線性相位
      永遠穩定
      階數較高
    IIR
      效率高
      相位非線性
      需查穩定性
    窗口
      主瓣寬度
      旁瓣高度
    結構
      直接形式
      二階節級聯
```

## 3 個根本分歧

### 分歧 1：波形保真對即時效率 — Fidelity versus Latency

**FIR 派最強論證**：臨床判讀讀的是波形形狀，線性相位加可補償的固定延遲
是唯一能保證「量到的 ST 段等於真實 ST 段」的方案；穩定性無條件成立，
驗證與醫療器材認證都簡單得多。

**IIR 派最強論證**：即時系統的延遲就是安全問題，80 ms 的 FIR 延遲在
閉環刺激或除顫判斷中不可接受；而且 6 階 IIR 只需約 13 次乘法，功耗是
81 抽頭 FIR 的零頭，對植入與穿戴裝置是決定性的。

**含意 implication**：分歧不在數學對錯，而在應用場景的損失函數。離線
診斷選 FIR，即時閉環選 IIR 並接受相位校正的複雜度；把同一濾波器同時
用於兩者，往往兩邊都不討好。

### 分歧 2：窗口法對等紋波最優設計 — Window Method versus Equiripple

**窗口法派最強論證**：設計透明、可手算、行為可預測，窗口的旁瓣與主瓣
有查表數值；教學與快速原型階段無可取代，而且不會出現等紋波設計在
規格邊界收斂失敗的尷尬。

**等紋波派最強論證**：Parks 1972 的 Remez 交換演算法在給定階數下把最大
誤差最小化，紋波均勻分佈；同樣規格下階數可比窗口法低兩到三成，
這在即時系統直接換算成延遲與功耗。

**含意 implication**：窗口法適合理解與快速驗證，等紋波適合量產定版；
但等紋波的均勻紋波意味通帶內每處都有最大誤差，對精密量測未必比
窗口法的漸減紋波更友善，選型要看誤差分佈而非只看峰值。

### 分歧 3：平坦通帶對陡峭過渡 — Flatness versus Sharpness

**Butterworth 派最強論證**：通帶最大平坦、階躍響應振鈴最輕，量測型
應用（血壓、血氧波形幅度）讀數可信；相位也相對溫和。

**橢圓派最強論證**：同樣階數下過渡帶最窄，Cauer 1931 的設計在頻率
資源緊張時（例如工頻陷波要避開 QRS 能量）無可替代；紋波大小是
可控參數，不是缺陷。

**含意 implication**：規格書若只寫截止頻率而不寫紋波容忍度，設計必然
吵架。先決定「幅度誤差容忍多少 dB」再選原型，比先選原型再爭論
過渡帶寬度健康得多。

```mermaid
graph TD
    A[應用場景] --> B{離線診斷}
    B -->|是| C[線性相位 FIR]
    B -->|否| D{延遲敏感}
    D -->|是| E[低階 IIR 加 SOS]
    D -->|否| F[等紋波 FIR]
    C --> G[驗證波形失真]
    E --> G
    F --> G
```

## 10 個深度問題

1. 為甚麼 FIR 永遠穩定，而 IIR 的穩定性要逐案檢查？「有限」在數學上
   保證了甚麼，又沒有保證甚麼？
2. Gibbs 現象的過衝幅度為何加長濾波器也消不掉？窗口法緩解的到底是
   過衝幅度、振盪範圍，還是兩者？
3. 雙線性變換為何必然壓縮高頻？預畸變修正了一個頻率點，為何其他
   頻率仍然對不齊？
4. 選窗口時主瓣與旁瓣的交換有沒有免費午餐？Kaiser 窗的 β 改變時，
   過渡帶與衰減如何定量此消彼長？
5. 線性相位 FIR 的真正代價是甚麼？為何 IIR 無法嚴格線性相位，
   全通均衡器 allpass equaliser 能補到甚麼程度？
6. 群延遲與相位延遲有何不同？ECG 的 QRS 尖峰被哪一種延遲扭曲，
   臨床上如何量測？
7. 為甚麼 SOS 比直接形式抗量化？極點靈敏度與階數、極點聚集程度
   有甚麼定量關係？
8. 零相位濾波 filtfilt 前後各濾一次，幅度響應與階數實際變成甚麼？
   它為何不能用於即時系統，又在離線分析有何陷阱？
9. 陷波濾波器 notch 去除 50 Hz 工頻時，Q 值如何同時決定衰減深度、
   振鈴時間與 QRS 能量損失？
10. 給定一份 ECG 濾波規格，你如何從採樣率、通帶、阻帶衰減反推
    FIR 階數與 IIR 階數，並決定用哪個驗證指標結案？

## Deep Dive 1 傳遞函數與差分方程 Transfer Functions

數字濾波器的完整描述是差分方程 difference equation：輸出是輸入與過去
輸出的線性組合。取 z 變換後得到系統函數 H(z)，分子根是零點、分母根是
極點。FIR 的極點全部在原點，所以永遠在單位圓內；IIR 的極點位置決定
穩定與共振。The transfer function is the filter's DNA: zeros shape the
notches, poles shape the resonances and decide stability.

$$
H(z) = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{k=1}^{N} a_k z^{-k}}
$$

其中 b_k 是前饋係數，a_k 是回授係數，M 與 N 分別是分子與分母階數。
數值例子：y[n] = 0.5x[n] + 0.5x[n−1] 是兩點移動平均，H(z) = 0.5 + 0.5z⁻¹，
零點在 z = −1，即奈奎斯特頻率處增益為零；在採樣 500 Hz 時，它對 250 Hz
完全抑制，對 50 Hz 增益為 cos(π·50/500) ≈ 0.951，即只衰減 0.44 dB，
說明簡單平均遠不足以去除工頻。真實案例：早期床邊監護儀用移動平均平滑
呼吸波形，簡單可靠，但把同一招用在 ECG 上會抹平 QRS 尖峰，正是因為
它的頻率響應在 10–25 Hz（QRS 主能量）已有明顯衰減。

```python
import numpy as np
from scipy import signal

# 兩點移動平均的頻率響應 two-point moving average response
b = [0.5, 0.5]
w, h = signal.freqz(b, worN=1024, fs=500)
gain_50 = 20 * np.log10(abs(h[np.argmin(abs(w - 50))]))
print(f"50 Hz gain = {gain_50:.2f} dB")  # 約 -0.44 dB
```

## Deep Dive 2 窗口設計法 Window Design Method

窗口法三步：寫出理想響應、反變換得 sinc 脈衝響應、乘上窗口截斷。
Ideal brick-wall response, inverse transform to a sinc, then window it —
the window choice sets the sidelobe floor and transition width together.

$$
h_d[n] = \frac{\sin(\omega_c (n - M/2))}{\pi (n - M/2)}, \quad
h[n] = h_d[n] \cdot w[n]
$$

其中 ω_c 是截止角頻率（弧度/樣本），M 是階數，w[n] 是窗口。數值例子：
採樣 1000 Hz、截止 100 Hz、Hamming 窗，過渡帶寬約 3.3·fs/N；若要求
過渡帶 20 Hz，N ≈ 3.3×1000/20 = 165 抽頭，群延遲 82 樣本 = 82 ms。
若改用 Blackman 窗，過渡帶約 5.5·fs/N，同規格需 275 抽頭，換來阻帶
衰減由約 53 dB 提升至約 74 dB。真實案例：EEG 睡眠分期要分離 0.5–4 Hz
delta 與 4–8 Hz theta，過渡帶只有 1 Hz 量級，在 256 Hz 採樣下 Hamming
FIR 需約 845 抽頭、延遲 1.65 秒，離線分期毫無問題，即時神經回饋則
必須改用 IIR 或接受更寬過渡帶。

```python
from scipy import signal

# Hamming 窗 FIR 低通 window-method FIR lowpass
taps = signal.firwin(165, 100, window="hamming", fs=1000)
w, h = signal.freqz(taps, worN=2048, fs=1000)
print("taps:", len(taps), "group delay ms:", (len(taps) - 1) / 2)
```

## Deep Dive 3 雙線性變換與預畸變 Bilinear Transform and Prewarping

雙線性變換源自梯形積分 trapezoidal integration 的離散化，把 s 平面
整體映射進單位圓，穩定性不丟失，但頻率軸被 tan 函數壓縮。
The bilinear transform preserves stability exactly and warps frequency
predictably — prewarping moves the design target so the landing point is
where you wanted it.

$$
s = \frac{2}{T_s} \cdot \frac{1 - z^{-1}}{1 + z^{-1}}, \quad
\omega_a = \frac{2}{T_s} \tan\left(\frac{\omega_d T_s}{2}\right)
$$

其中 T_s 是採樣週期，ω_a 是模擬角頻率，ω_d 是期望的數字角頻率。
數值例子：fs = 1000 Hz、期望截止 100 Hz，預畸變模擬截止
f_a = (1000/π)·tan(π×100/1000) ≈ 103.4 Hz；期望截止升到 400 Hz 時，
f_a = (1000/π)·tan(0.4π) ≈ 979 Hz，壓縮效應急劇放大，說明接近奈奎斯特
頻率的 IIR 設計對係數誤差極敏感。真實案例：肌電圖 EMG 放大器數字後端
要在 450 Hz（採樣 1000 Hz）設低通，工程師若忘記預畸變，實際截止會
落在約 352 Hz，把有用的高頻 EMG 能量切掉，疲勞分析的譜形因此失真。

```mermaid
sequenceDiagram
    participant D as 設計者
    participant A as 模擬原型
    participant Z as 數字濾波器
    D->>A: 指定預畸變截止頻率
    A->>Z: 雙線性變換映射極零點
    Z-->>D: 截止落在目標頻率
    D->>Z: 檢查極點在單位圓內
```

## Deep Dive 4 線性相位與群延遲 Linear Phase and Group Delay

相位響應的斜率就是群延遲；斜率恆定則波形只平移不變形。對稱 FIR 的
相位嚴格線性，IIR 的群延遲在截止頻率附近隆起。Group delay is the
envelope's waiting time at each frequency; constant group delay means
every part of the waveform waits equally.

$$
\tau_g(\omega) = -\frac{d\,\angle H(e^{j\omega})}{d\omega}, \quad
\angle H(e^{j\omega}) = -\omega \frac{M}{2}
$$

其中 τ_g 以樣本為單位，M 是 FIR 階數。數值例子：101 抽頭對稱 FIR 在
500 Hz 採樣下群延遲恆為 50 樣本 = 100 ms，離線處理把輸出左移 50 樣本
即完全對齊；相對地，4 階 Butterworth 高通 0.5 Hz 對 1 Hz 成分的延遲
比對 10 Hz 成分多出約 0.3 秒量級，ST 段與 T 波的相對位置被拉開，
可能偽造或掩蓋缺血徵象。真實案例：診斷 ECG 儀器認證時會注入已知波形
檢查 ST 段量測誤差，低頻高通的相位失真是歷史上 ST 段誤判的著名來源，
因此標準把高通截止壓到 0.05 Hz 並要求相位受控。

```python
import numpy as np
from scipy import signal

# 比較 FIR 與 IIR 的群延遲 compare group delay
fir = signal.firwin(101, 40, fs=500)
b, a = signal.butter(4, 0.5, btype="highpass", fs=500)
w1, gd_fir = signal.group_delay((fir, 1.0), fs=500)
w2, gd_iir = signal.group_delay((b, a), fs=500)
print("FIR delay samples:", gd_fir[len(gd_fir) // 2])
```

## Deep Dive 5 零相位濾波與 SOS 實現 Zero-Phase Filtering and SOS

離線分析常用 filtfilt：正向濾一次、反轉、再濾一次、再反轉，相位互相
抵消，幅度響應平方。實現上則用 SOS 級聯保數值穩定。Forward-backward
filtering cancels phase and squares magnitude; SOS sections keep the
arithmetic honest in fixed point.

$$
|H_{\text{eff}}(e^{j\omega})| = |H(e^{j\omega})|^2, \quad
H(z) = \prod_{k=1}^{K} \frac{b_{0k} + b_{1k}z^{-1} + b_{2k}z^{-2}}
{1 + a_{1k}z^{-1} + a_{2k}z^{-2}}
$$

其中 K 是二階節數目。數值例子：4 階 Butterworth 低通截止 40 Hz 經
filtfilt 後等效階數變 8 階，40 Hz 處增益由 −3 dB 變 −6 dB，所以設計時
要把截止頻率略為上調補償；若目標 −3 dB 點在 40 Hz，原型截止約設
43–44 Hz（視階數而定）。真實案例：心率變異 HRV 研究對 RR 間期序列做
零相位低通去除異位搏動影響，相位零失真保證頻域指標 LF/HF 的時間定位
不被扭曲；但 filtfilt 在序列兩端有邊界效應，短記錄的頭尾數秒應捨棄。

```mermaid
stateDiagram-v2
    [*] --> 原始訊號
    原始訊號 --> 正向濾波
    正向濾波 --> 時間反轉
    時間反轉 --> 再次濾波
    再次濾波 --> 再次反轉
    再次反轉 --> 零相位輸出
    零相位輸出 --> [*]
```

```python
from scipy import signal

# SOS 實現與零相位濾波 SOS filtering and zero-phase option
sos = signal.butter(4, 40, btype="lowpass", fs=500, output="sos")
y_rt = signal.sosfilt(sos, ecg)          # 即時可用 causal
y_off = signal.sosfiltfilt(sos, ecg)     # 離線零相位 zero phase
```

## 詳解 1 FIR 為何永遠穩定

BIBO 穩定的充要條件是脈衝響應絕對可和：Σ|h[n]| < ∞。FIR 只有 M+1 個
非零項，每項有限，總和必然有限。數值例子：81 抽頭、最大係數 0.2，
Σ|h[n]| ≤ 81×0.2 = 16.2，有界輸入 |x| ≤ 1 mV 的輸出至多 16.2 mV，
不可能自激。IIR 的 h[n] 無限延伸，若極點在單位圓外，h[n] 指數增長，
總和發散；極點在圓上則持續振盪。注意「穩定」不等於「好用」：FIR 係數
設計錯誤仍可令通帶增益全錯，只是錯得穩定。這也是醫療器材偏愛 FIR 的
認證理由——穩定性證明是一行不等式，不需逐案數值檢查。

## 詳解 2 Gibbs 現象的本質

Gibbs 1898 指出的過衝約為跳變幅度的 8.95%，加長濾波器只令振盪區域
變窄，過衝峰值不降，因為矩形窗旁瓣相對高度與長度無關。窗口法用平滑
衰減換取旁瓣下降：Hamming 窗把阻帶紋波壓到約 −53 dB，過衝基本消失，
代價是過渡帶約變寬一倍。數值例子：理想低通截止 100 Hz、fs = 1000 Hz，
51 抽頭矩形窗在截止附近過衝約 9%，即通帶邊緣增益衝到約 +0.75 dB；
同長度 Hamming 窗過衝小於 0.1 dB，但 90% 到 10% 的過渡寬度由約
35 Hz 增至約 65 Hz。緩解的是幅度與範圍兩者，付款方式是分辨率。

## 詳解 3 預畸變只修一個點

tan 映射是非線性的，預畸變令設計頻率點精確落位，但其他頻率仍按 tan
曲線壓縮，通帶形狀被輕微拉伸。數值例子：fs = 1000 Hz，數字頻率
100、200、300、400 Hz 對應的模擬頻率約為 103、231、441、979 Hz，
間距越來越誇張。實務上只需在關鍵頻率（截止、陷波中心）預畸變，
其餘頻率的偏差若在規格容忍內即可接受；若規格同時卡住兩個頻率點，
要用頻率變換或直接數字設計（如等紋波）而非模擬原型路線。

## 詳解 4 窗口交換的定量關係

主瓣寬度與旁瓣高度由窗口形狀決定，長度只縮放主瓣寬度、不改旁瓣相對
高度，這是沒有免費午餐的根源。Kaiser 窗用 β 連續調節：β = 0 等於矩形
窗（旁瓣 −13 dB），β ≈ 5.65 對應約 50 dB 衰減，β ≈ 8.96 對應約 80 dB；
經驗公式 N ≈ (A − 8)/(2.285·Δω)，A 是衰減 dB、Δω 是過渡帶弧度寬。
數值例子：要求衰減 60 dB、過渡帶 20 Hz、fs = 1000 Hz，
Δω = 2π×20/1000 ≈ 0.126，N ≈ 52/(2.285×0.126) ≈ 181 抽頭，
延遲 90 ms。規格每加深 20 dB 或過渡帶減半，抽頭數近乎翻倍。

## 詳解 5 線性相位的代價與 IIR 的極限

對稱約束令 FIR 的自由參數減半，達到同樣幅度規格需更高階數，延遲隨之
增加；這是代價清單的第一項，第二項是即時系統必須吞下 (N−1)/2 樣本
延遲。IIR 嚴格線性相位在數學上要求極零點鏡像對稱，穩定極點的鏡像在
單位圓外，與因果穩定矛盾，故不可能。全通均衡器可在通帶內把群延遲
拉平到誤差數個樣本，代價是額外階數與延遲，且只在設計頻帶內有效。
數值例子：6 階橢圓低通加 4 階全通均衡，通帶群延遲起伏可由 ±20 樣本
壓到 ±2 樣本，總延遲約增加 15 樣本——逼近 FIR 的波形保真，但複雜度
已接近直接用 FIR。

## 詳解 6 群延遲對相位延遲

相位延遲 τ_p = −∠H(ω)/ω 描述單一正弦波的峰值移動；群延遲描述包絡
（調幅訊號的整體形狀）移動。QRS 是寬頻瞬態，其形狀由各頻率包絡的
相對延遲決定，所以扭曲它的是群延遲的頻率變化，而非平均延遲。
量測方法：注入已知 ECG 測試波形，比較濾波前後 QRS 寬度、R 峰幅度與
ST 段電平；或直接由係數計算群延遲曲線，看通帶內起伏。數值例子：
群延遲在 5 Hz 為 30 樣本、20 Hz 為 12 樣本（fs = 500 Hz），差 18 樣本
= 36 ms，QRS 寬度約 80–100 ms，36 ms 的內部錯位足以令波形明顯不對稱。

## 詳解 7 SOS 抗量化的原理

高階多項式根對係數擾動的靈敏度隨階數與根的聚集程度急升：極點越靠近
單位圓、彼此越擠，微小係數誤差造成的極點位移越大。SOS 把極點成對
隔離，每節係數只決定一對極點，擾動不跨節放大。數值例子：10 階
Butterworth 低通截止 fs 的 2%，直接形式係數量化到 16 位元後極點半徑
可由 0.98 漂移到 1.01 而不穩定；SOS 形式同樣量化下極點半徑變化通常
在 0.001 量級。實務守則：階數超過 4 一律用 SOS，並在定點實現前做
量化後頻率響應複查。

```mermaid
classDiagram
    class FilterSpec {
        +sampleRate
        +passbandEdge
        +stopbandAttenuation
        +delayLimit
    }
    class FirDesign {
        +windowMethod
        +equirippleMethod
    }
    class IirDesign {
        +analogPrototype
        +bilinearTransform
    }
    FilterSpec --> FirDesign
    FilterSpec --> IirDesign
```

## 詳解 8 filtfilt 的等效響應與陷阱

正反各濾一次，總傳遞函數是 H(z)·H(z⁻¹)，相位抵消、幅度平方、等效
階數翻倍、−3 dB 點內移。數值例子：2 階 Butterworth 低通 40 Hz 經
filtfilt 後等效 4 階，40 Hz 處 −6 dB，60 Hz 處衰減由約 −9.5 dB 變
−19 dB；設計時應把原型截止上調至約 46 Hz 令等效 −3 dB 回到 40 Hz。
它需要整段訊號才能反轉，故不能即時；陷阱包括邊界瞬態（頭尾要 padding
並捨棄）、把非因果的「預振鈴」帶到尖峰之前（QRS 前出現假小波），
以及誤以為零相位等於零失真——幅度失真其實加倍了。

## 詳解 9 陷波 Q 值的三方交換

二階陷波的 Q = f0/頻寬。Q 高則陷波窄、只挖走 50 Hz 附近、QRS 能量
損失小，但振鈴時間約 Q/(πf0)，且對工頻漂移（49.5–50.5 Hz）敏感；
Q 低則挖得寬、振鈴短，但連 40–60 Hz 的有用能量一併切除。數值例子：
f0 = 50 Hz、Q = 30，頻寬約 1.7 Hz，振鈴衰減時間常數約
30/(π×50) ≈ 0.19 秒，QRS 後可見約 0.2 秒的 50 Hz 尾巴；Q = 5 時頻寬
10 Hz，振鈴約 0.03 秒，但 45–55 Hz 衰減顯著。臨床監護常用 Q ≈ 10–20
折衷，或改用自適應工頻消除避免固定陷波的副作用。

## 詳解 10 由規格反推階數與結案指標

範例規格：fs = 500 Hz，ECG 通帶 0.5–40 Hz，50 Hz 處衰減至少 40 dB，
即時顯示延遲上限 100 ms。FIR 路線：過渡帶取 40–50 Hz 即 10 Hz，
Kaiser 公式 A = 40 dB、Δω = 2π×10/500 ≈ 0.126，
N ≈ (40−8)/(2.285×0.126) ≈ 111 抽頭，延遲 55 樣本 = 110 ms，
略超上限；放寬衰減至 35 dB 或過渡帶至 12 Hz 可壓回約 90 抽頭。
IIR 路線：橢圓低通約 5–6 階即達標，延遲約 20–40 ms，但相位非線性，
節律監護可接受、ST 量測不可。結案指標應同時包括：頻率響應對規格的
逐點檢查、測試波形（已知 QRS/ST）的量測誤差、延遲實測、量化後複查。
只看頻率響應圖就結案，是本週最常見的工程錯誤。

```mermaid
flowchart TD
    A[寫下規格] --> B[估算 FIR 階數]
    A --> C[估算 IIR 階數]
    B --> D{延遲達標}
    C --> E{相位可接受}
    D -->|是| F[選 FIR]
    D -->|否| E
    E -->|是| G[選 IIR 加 SOS]
    E -->|否| H[放寬規格重談]
    F --> I[波形與頻率雙驗證]
    G --> I
```

## 本週檢查清單 Weekly Checklist

- 能由差分方程寫出 H(z)，並指出極零點與穩定條件。
- 能查表選窗口，說出主瓣寬度與旁瓣高度的交換。
- 能完成預畸變計算，並解釋高頻壓縮的來源。
- 能區分群延遲與相位延遲，說明線性相位的臨床價值。
- 能用 SOS 實現高階 IIR，並複查量化後響應。
- 能為一份 ECG 規格同時估算 FIR 與 IIR 階數並辯護選擇。

## 延伸閱讀 Further Reading

Oppenheim 1975 與 Schafer 1975 的數字訊號處理教材是本週結構與設計法
的源頭；Rabiner 1975 整理了 FIR 設計實務；Kaiser 1974 的窗口論文
篇幅短而影響深遠，值得精讀其 β 參數的經驗公式如何由實驗數據歸納。
閱讀時請把每條公式對回一個生理訊號例子：公式記不住可以查表，
但「這個規格為何這樣定」的判斷力只能靠案例累積。
