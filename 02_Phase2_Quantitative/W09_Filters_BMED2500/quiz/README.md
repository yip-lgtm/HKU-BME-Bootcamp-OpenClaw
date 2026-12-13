# Week 9 Self-Quiz — FIR/IIR Filters (BMED2500)｜第九週自測：有限與無限脈衝響應濾波器

> **課程定位 Course identity**：BMED2500 第九週，Phase 2 Quantitative。本文件係一份有完整答案嘅自測 quiz，唔係淨係背定義：你要識得喺心電圖 ECG、腦電圖 EEG、肌電圖 EMG 呢啲生物醫學訊號入面，判斷用 FIR 定 IIR、用幾多階、用邊種窗函數，同埋點樣喺頻率選擇性、相位保真度、延遲同數值穩定性之間取捨。
>
> **點用 How to use**：先唔好睇答案，限時 45 分鐘做完原版 45 分題目（選擇題 20 分、短答 20 分、是非題 5 分）；再做「10 個深度問題」，對照「詳解 1–10」逐題計數；最後用 Deep Dive 1–5 補返推導。做錯邊題，就返去對應嘅心智模型，唔好只係記住正確選項字母。

濾波器 filter 嘅本質，唔係「刪走唔想要嘅頻率」咁簡單。每一支濾波器都同時改三樣嘢：幅度 magnitude、相位 phase、時間延遲 delay。喺生物醫學工程入面，QRS 波群嘅形狀、ST 段嘅水平、EEG alpha 節律嘅相位關係，全部都係診斷資訊；一個幅度響應好靚但相位扭曲嚴重嘅濾波器，可以將正常波形改到似病理波形。呢一週嘅核心技能，就係用數字講清楚呢啲取捨，而唔係靠感覺揀濾波器。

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
- **機制 Mechanism**：H(z) 嘅極點位置決定穩定性同衰減速度，零點位置決定邊啲頻率被完全壓到零。因果系統要 BIBO 穩定，全部極點必須喺單位圓入面，即 |p| < 1。極點越接近單位圓，脈衝響應衰減越慢、諧振越尖；零點正正放喺單位圓上某個角度，該頻率響應就係零。
- **BME 應用**：50 Hz 工頻陷波就係將一對共軛零點放喺 z = e^{±jω0}，再將極點放喺同角度、半徑 r ≈ 0.95–0.99 處，令陷波窄而深，又唔會影響 8–13 Hz alpha 節律。
- **具體數字 Numbers**：fs = 250 Hz 時 50 Hz 對應 ω0 = 2π×50/250 = 0.4π ≈ 1.257 rad/sample。r = 0.95 時陷波頻寬約 (1−r)/π × fs ≈ 4.0 Hz；r = 0.99 時約 0.8 Hz，但暫態衰減時間常數約 1/(1−r) = 100 個樣本，即 400 ms，開機或者電極移動之後要等好耐先穩定。

### 心智模型 2：對稱性換取線性相位，長度換取選擇性（Symmetry Buys Linear Phase）

- **學者 Scholar**：Rabiner 1975 系統比較咗 FIR 設計方法；Parks 1972 同 McClellan 1973 提出等波紋最佳化設計。
- **機制 Mechanism**：FIR 只要 h[n] 對稱或反對稱，相位就嚴格線性，群延遲恆定等於 (M−1)/2 個樣本。代價係：要窄過渡帶就要長濾波器，延遲同運算量一齊上升。窗函數法入面，窗嘅旁瓣水平決定阻帶衰減上限，長度只決定主瓣闊度即過渡帶闊度。
- **BME 應用**：離線分析 ECG 波形形態、量度 QT 間期時，線性相位 FIR 保證 QRS 形狀唔變形；但即時病人監護要延遲低過 20 ms，201 抽頭 FIR 喺 500 Hz 下延遲 100 個樣本即 200 ms，完全唔合格。
- **具體數字 Numbers**：Hann 窗旁瓣約 −31 dB，阻帶衰減就封頂約 −31 dB，加長都無用；要 −60 dB 就要用 Kaiser 窗（Kaiser 1974）或者等波紋設計。過渡帶 Δf = 5 Hz、fs = 500 Hz 時，Hann 窗 FIR 長度約 M ≈ 3.3×fs/Δf ≈ 330 抽頭，延遲約 165 個樣本即 330 ms。

### 心智模型 3：類比原型加雙線性變換，翹曲必須預先修正（Analog Prototype + Bilinear Transform）

- **學者 Scholar**：Butterworth 1930 提出最大平坦幅度濾波器；Cauer 1958 嘅橢圓函數濾波器理論做到最陡過渡帶。
- **機制 Mechanism**：IIR 設計通常先揀類比原型（Butterworth、Chebyshev、elliptic、Bessel），再用雙線性變換 s = (2/Ts)(1−z⁻¹)/(1+z⁻¹) 映射到數位域。呢個映射將整個 s 左半平面壓入單位圓，所以穩定性自動保留；但頻率軸被 tan 函數非線性壓縮，越接近 fs/2 翹曲越嚴重，必須 prewarping。
- **BME 應用**：EEG 前端抗混疊之後嘅數位低通、ECG 診斷模式 0.5–40 Hz 帶通，慣常用 Butterworth 原型加雙線性變換，因為通帶平坦、行為可預測。
- **具體數字 Numbers**：fs = 250 Hz、想截止 40 Hz，預翹曲類比頻率 Ωa = 2fs·tan(π×40/250) = 500×tan(0.503) ≈ 500×0.550 = 275 rad/s，相當於 43.8 Hz，唔修正就會令實際截止頻率偏低約一成。

### 心智模型 4：階數買斜率，同時買延遲同相位扭曲（Order Trades Slope for Delay）

- **學者 Scholar**：Chebyshev 1854 嘅多項式後來成為 Chebyshev 濾波器嘅數學基礎，容許通帶波紋換取更陡斜率。
- **機制 Mechanism**：Butterworth 階數 n 每加一，阻帶斜率加約 6 dB/octave（20 dB/decade）；但群延遲上升，而且喺截止頻率附近延遲峰值越嚟越尖，相位越唔線性。Elliptic 容許通帶同阻帶雙邊等波紋，同階數下過渡帶最窄，但相位扭曲亦最嚴重。
- **BME 應用**：QRS 偵測（Pan 1985 同 Tompkins 1985 嘅經典演算法）用帶通突出 5–15 Hz 能量，階數唔使高；但誘發電位 evoked potential 要保留波形，寧願用低階或者零相位處理。
- **具體數字 Numbers**：2 階 Butterworth 低通 fc = 40 Hz，喺 50 Hz 衰減只有約 6.2 dB；4 階約 10.4 dB；8 階約 18.1 dB。想單靠低通壓走 50 Hz 工頻係唔現實，必須加陷波。

### 心智模型 5：實現形式係數值問題，唔係數學問題（Realisation Is Numerics）

- **學者 Scholar**：Hamming 1977 強調數值計算入面「目的係洞察，唔係數字本身」，濾波器實現正係好例子。
- **機制 Mechanism**：同一個 H(z)，直接型 Direct Form I、II 同 SOS 串聯喺數學上等價，但有限精度下表現差好遠。高階多項式係數對量化極敏感，極點一移出單位圓就由穩定變發散。拆成二階節、合理配對極零點同排序，可以大幅降低捨入誤差累積。
- **BME 應用**：植入式裝置同穿戴式 ECG 晶片用定點運算，8 階 IIR 若用直接型實現，係數量化到 16-bit 就可能出現極限環 limit cycle 或者不穩定；SOS 形式係業界標準做法。
- **具體數字 Numbers**：Direct Form II 延遲元件數目係 max(len(b), len(a)) − 1，Direct Form I 係 len(b) + len(a) − 1；一個 4 階 IIR 前者用 4 個延遲，後者用 8 個，記憶體差一倍。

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
- **FIR 派最強論點**：線性相位保證波形唔變形、永遠穩定、無極限環問題；延遲雖然大但係恆定同可預測，離線或者可容忍延遲嘅場景入面診斷可靠性更高。
- **含意 Implication**：揀邊邊取決於延遲預算同波形保真邊個係硬約束。病人監護警報係延遲優先，診斷級波形量度係保真優先；考試題目若無講明場景，答案要寫明假設。

### 分歧 2：工頻干擾用陷波定用低通加共模抑制？

- **陷波派最強論點**：50 Hz 陷波可以做到 40 dB 以上衰減而幾乎唔影響 40 Hz 以下嘅 ECG 內容，一個二階節就解決問題，成本最低。
- **反陷波派最強論點**：陷波會喺暫態時振鈴 ringing，電極移動或者 QRS 呢啲寬頻事件會激發 50 Hz 衰減振盪，偽裝成肌電噪聲；而且工頻頻率會漂移 ±0.5 Hz，窄陷波追唔上。更好嘅做法係提高前端共模抑制比 CMRR、改善電極接觸，再用自適應消噪。
- **含意 Implication**：陷波係治標唔治本。臨床設備通常兩者並用：硬件 CMRR 做到 100 dB 以上，數位陷波只作最後防線，而且要俾用家開關，診斷模式下甚至預設關閉。

### 分歧 3：離線分析用 filtfilt 零相位，定係承認相位延遲再修正？

- **filtfilt 派最強論點**：正反向各濾一次，相位完全抵銷，群延遲為零，波形時間位置準確；幅度響應平方，衰減 dB 數加倍，設計時階數減半就夠。
- **謹慎派最強論點**：filtfilt 係非因果處理，未來樣本影響過去輸出，邊界效應 edge effects 會污染訊號兩端；而且有效階數加倍、過渡帶形狀改變，唔小心就會過度平滑 QRS 峰值，低估 R 波幅度。
- **含意 Implication**：離線研究可以用 filtfilt，但要報告有效階數、處理邊界（例如 padding 長度），而且唔可以將離線結果直接搬去即時系統宣稱同等表現。

## 10 個深度問題

1. 點解對稱 FIR 必定線性相位，但 Type II（偶數長度對稱）永遠做唔到高通？用零點位置證明。
2. Hann 窗 FIR 加長一倍，阻帶衰減同過渡帶各有咩變化？點解一個變一個唔變？
3. 極點 p = −0.9 嘅系統點解穩定又因果？收斂域 ROC 點揀先有呢個結論？
4. 2 階 Butterworth 低通 fc = 40 Hz，50 Hz 工頻實際衰減幾多 dB？同陷波比差幾遠？
5. 陷波極點半徑 r 由 0.95 加到 0.99，頻寬、暫態時間、數值敏感度各點變？
6. 雙線性變換點解保證穩定性但扭曲頻率？fs = 250 Hz、fc = 100 Hz 時翹曲有幾嚴重？
7. Elliptic 同階數最陡，點解生物醫學訊號處理反而少用？量化相位代價。
8. 201 抽頭 FIR 延遲 200 ms 唔合格；若延遲預算 20 ms、fs = 500 Hz，FIR 最長幾多抽頭？選擇性犧牲幾多？
9. Direct Form II 點解慳延遲元件？SOS 串聯次序唔影響頻率響應，咁點解工程上仲要講排序？
10. filtfilt 令有效階數同衰減加倍，咁設計時應該點調整原型階數同截止頻率？邊界效應點處理？

## Deep Dive 1 捲積與移動平均：最簡單嘅 FIR 都係低通 Convolution and Moving Average

FIR 濾波器嘅輸出係輸入同脈衝響應嘅捲積 convolution。呢條式係全章地基：所有 FIR 設計最後都係揀一組 h[n]，所有 IIR 都可以睇成無限長 h[n] 嘅捲積。

$$y[n] = \sum_{k=0}^{M-1} h[k]\,x[n-k]$$

變量定義：x[n] 係輸入樣本，h[k] 係長度 M 嘅脈衝響應（即濾波器係數），y[n] 係輸出。傳遞函數係 h[n] 嘅 z 變換：

$$H(z) = \sum_{k=0}^{M-1} h[k]\,z^{-k}$$

**數值例 Worked example**：3 點移動平均 h = {1/3, 1/3, 1/3}，輸入 x = {1, 2, 3, 4}。逐點計：y[0] = 1/3 ≈ 0.333；y[1] = (1+2)/3 = 1；y[2] = (1+2+3)/3 = 2；y[3] = (2+3+4)/3 = 3；y[4] = (3+4)/3 = 7/3 ≈ 2.333。頻率響應 H(e^{jω}) = (1/3)(1 + 2cos ω)·e^{−jω}，幅度喺 ω = 0 時係 1，喺 ω = 2π/3 時係零，喺 ω = π 時係 1/3。所以佢係低通，但阻帶衰減好差，高頻只壓到 −9.5 dB。

**真實案例 Real case**：Pan 1985 嘅 QRS 偵測演算法入面，移動平均積分器 moving-window integrator 用約 150 ms 闊度（fs = 200 Hz 時約 30 個樣本）將 QRS 能量攤開成一個峰，方便閾值偵測。呢度移動平均唔係用嚟「靚化」訊號，而係用嚟做特徵提取，延遲約 75 ms 喺偵測場景可以接受。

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

```mermaid
flowchart LR
  A[Input x n] --> B[Delay line]
  B --> C[Multiply by h k]
  C --> D[Sum all taps]
  D --> E[Output y n]
```

## Deep Dive 2 窗函數法：旁瓣封頂阻帶，長度決定過渡帶 Window Method

理想低通嘅脈衝響應係無限長 sinc 函數，截斷佢就等於乘窗，頻域就係同窗嘅頻譜捲積。窗頻譜主瓣闊度決定過渡帶，旁瓣高度決定阻帶波紋同衰減上限。呢個係窗函數法最重要嘅直覺：加長濾波器只會令主瓣變窄，旁瓣相對高度幾乎不變。

| 窗 Window | 主瓣闊度 | 旁瓣水平 | 阻帶衰減約 |
|---|---|---|---|
| Rectangular 矩形 | 4π/M | −13 dB | 21 dB |
| Hann 漢寧 | 8π/M | −31 dB | 44 dB |
| Hamming 漢明 | 8π/M | −43 dB | 53 dB |
| Blackman 布萊克曼 | 12π/M | −58 dB | 74 dB |
| Kaiser 凱撒 | 可調 | 可調 | 可調至 60 dB 以上 |

要留意原題 Q2 嘅簡化講法：Hann 窗第一旁瓣約 −31 dB，原題將阻帶衰減講成約 −31 dB 封頂；更精確嘅教科書數字係 Hann 窗設計出嚟嘅 FIR 阻帶衰減約 44 dB，因為捲積之後波紋會再平均。考試跟原題答案 B，但做設計時要用上表嘅衰減值，唔好混淆「窗旁瓣」同「濾波器阻帶衰減」兩個概念。Kaiser 1974 提出嘅 Kaiser 窗用參數 β 連續調節主瓣同旁瓣取捨，係窗函數法入面最實用嘅一個。

**數值例**：fs = 500 Hz，要過渡帶 10 Hz、阻帶衰減 50 dB。Hann 衰減唔夠，要 Hamming 或者 Kaiser；Hamming 主瓣 8π/M 對應過渡帶約 3.3×fs/M，解 M ≈ 3.3×500/10 = 165 抽頭，延遲 82 個樣本即 164 ms。若延遲唔容許，就要轉 IIR 或者放寬規格，呢個就係設計取捨嘅量化講法。

**真實案例**：EEG alpha 節律（8–13 Hz）功率估計常用窗函數法 FIR 帶通做離線分析，因為線性相位唔會扭曲 alpha 同 theta 之間嘅相位耦合；延遲幾百毫秒喺離線場景無所謂。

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

$$|H(j\Omega)|^2 = \frac{1}{1 + (\Omega/\Omega_c)^{2n}}$$

變量定義：Ω 係類比角頻率，Ωc 係截止角頻率（−3 dB 點），n 係階數。**數值例**：n = 2、fc = 40 Hz，喺 f = 50 Hz 時 |H|² = 1/(1+(50/40)^4) = 1/(1+2.441) = 0.291，|H| = 0.539，即衰減 20·log10(0.539) ≈ −5.4 dB（用數位雙線性版本約 −6.2 dB，視乎預翹曲）。即係 50 Hz 工頻仲剩低過一半幅度，完全唔能夠靠 2 階低通清除，呢個就係原題 Q10 答案 B 嘅量化理由。

Chebyshev 用通帶等波紋換更陡斜率；elliptic（Cauer 1958）通帶阻帶雙邊等波紋，同階數過渡帶最窄；Bessel 追求群延遲最平坦，幅度斜率最緩，但波形保真最好。四者同階數排序：過渡帶陡峭程度 elliptic > Chebyshev > Butterworth > Bessel；相位線性程度啱啱相反。

**真實案例**：ECG 監護模式（monitor mode）常用 0.5–40 Hz 帶通，犧牲 ST 段準確度換取噪聲抑制；診斷模式（diagnostic mode）用 0.05–150 Hz，保留低頻 ST 資訊。兩者都多數用 Butterworth 型 IIR，唔用 elliptic，就係因為通帶波紋會直接改寫 ST 段水平，誤導缺血判斷。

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

$$\tau_g(\omega) = -\frac{d\,\angle H(e^{j\omega})}{d\omega}$$

變量定義：∠H(e^{jω}) 係相位響應（弧度），ω 係數位角頻率（rad/sample），τg 單位係樣本，除以 fs 就係秒。線性相位 ∠H = −ωτ 時 τg = τ 恆定，所有頻率一齊遲到，波形只係平移唔變形。IIR 嘅 τg 隨頻率變，QRS 嘅高頻成分同 T 波嘅低頻成分遲到時間唔同，波形就被拉扯變形。

**數值例**：201 抽頭線性相位 FIR，τg = (201−1)/2 = 100 個樣本，fs = 500 Hz 時即 200 ms。預算 20 ms 即 10 個樣本，所以 FIR 長度上限 M ≤ 21。21 抽頭 Hann 窗 FIR 過渡帶約 3.3×500/21 ≈ 79 Hz，根本分唔開 QRS 能量同肌電噪聲。結論：即時監護要用 IIR（4 階 Butterworth 帶通群延遲約 4–8 個樣本即 8–16 ms），或者接受延遲做離線分析，兩者唔可以同時要晒。

**真實案例**：心臟起搏器感知電路要喺幾十毫秒內判斷係咪真 R 波，延遲直接影響起搏時序，所以用低階 IIR 或者模擬濾波；相反，Holter 24 小時記錄離線分析可以用長 FIR 加 filtfilt，保真優先。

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

$$H(z) = G\,\frac{1 - 2\cos\omega_0\,z^{-1} + z^{-2}}{1 - 2r\cos\omega_0\,z^{-1} + r^2 z^{-2}}$$

變量定義：ω0 = 2πf0/fs 係陷波角頻率，r ∈ (0,1) 控制頻寬，G 係歸一化增益令通帶增益約為 1。**數值例**：EEG fs = 250 Hz 去 60 Hz，ω0 = 2π×60/250 = 1.508 rad，cos ω0 ≈ 0.063。揀 Q = 30，頻寬 BW = 60/30 = 2 Hz，r ≈ 1 − π·BW/fs = 1 − π×2/250 ≈ 0.975。alpha 節律 8–13 Hz 距離陷波好遠，幅度影響低過 0.1 dB；60 Hz 處衰減理論上無限深，實際受係數量化限制約 40–60 dB。

雙線性變換同預翹曲：

$$s = \frac{2}{T_s}\cdot\frac{1-z^{-1}}{1+z^{-1}}, \qquad \Omega_a = \frac{2}{T_s}\tan\frac{\omega_d T_s}{2}$$

變量定義：Ts = 1/fs 係採樣周期，ωd 係想要嘅數位截止角頻率，Ωa 係設計類比原型時要用嘅預翹曲頻率。**數值例**：fs = 250 Hz、fc = 100 Hz，ωd = 2π×100/250 = 2.513 rad，Ωa = 500×tan(1.257) = 500×3.078 = 1539 rad/s，即 245 Hz，接近 fs 本身，翹曲極嚴重；唔預翹曲嘅話實際截止會低好多。相反 fc = 40 Hz 時 Ωa 相當於 43.8 Hz，誤差約一成，仍然唔可以忽略。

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

**計算驗證**：M = 4，h = {a, b, b, a}，H(e^{jπ}) = a − b + b − a = 0，同 a、b 取值無關，證明完畢。

## 詳解 2 Hann 窗加長一倍嘅效果

窗頻譜主瓣闊度約 8π/M，M 加倍主瓣減半，過渡帶跟住減半；旁瓣相對高度由窗形狀決定，Hann 約 −31 dB，M 加倍幾乎不變。所以阻帶衰減封頂（原題 Q2 答案 B），過渡帶變窄。想要同時改善兩者，要換窗（Hamming 旁瓣 −43 dB、Blackman −58 dB）或者用 Kaiser 1974 嘅可調窗、Parks 1972 等波紋設計，代價係主瓣更闊或者設計更複雜。

**計算**：fs = 500 Hz，Hann FIR M = 101 時過渡帶約 3.3×500/101 ≈ 16.3 Hz；M = 201 時約 8.2 Hz；兩者阻帶衰減都約 44 dB（窗旁瓣 −31 dB）。延遲由 50 個樣本（100 ms）加到 100 個樣本（200 ms），呢個就係加長嘅隱藏成本。

## 詳解 3 極點 −0.9 嘅穩定性同因果性

H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹)，零點 z = 0.5，極點 z = −0.9。|p| = 0.9 < 1，極點喺單位圓入面。若收斂域 ROC 揀 |z| > 0.9（最外極點以外），系統因果，而且 ROC 包含單位圓，所以 BIBO 穩定，答案 A。若 ROC 揀 |z| < 0.9，系統非因果而且唔穩定。同一個 H(z) 表達式可以對應唔同系統，ROC 先係完整規格，考試寫答案要講明假設因果。

**計算**：脈衝響應 h[n] 含 (−0.9)^n 項，n = 22 時 0.9^22 ≈ 0.098，衰減到約一成；n = 44 時約 0.01。時間常數 τ = 1/|ln 0.9| ≈ 9.5 個樣本，同是非題 Q3 講嘅「幾倍時間常數後近乎零」一致。

## 詳解 4 2 階 Butterworth 低通壓 50 Hz 有幾多

用 Deep Dive 3 公式，n = 2、fc = 40 Hz、f = 50 Hz：|H| = 1/√(1+(50/40)^4) = 1/√3.441 = 0.539，即 −5.4 dB，工頻幅度剩低 54%。就算升到 4 階：|H| = 1/√(1+1.25^8) = 1/√(1+5.96) = 0.379，即 −8.4 dB；8 階：1.25^16 ≈ 35.5，|H| ≈ 0.166，即 −15.6 dB。相比之下，一個 r = 0.98 嘅陷波喺 50 Hz 可以做到 −40 dB 以上，而對 40 Hz 以下 ECG 內容影響低過 0.5 dB。結論同原題 Q10 答案 B 一致：低通喺過渡帶入面只有有限衰減，唔會「因為 50 > 40 就完全消失」，呢個係初學者最常見嘅誤解。

## 詳解 5 陷波 r 由 0.95 到 0.99

頻寬約 BW ≈ (1−r)/π × fs。fs = 250 Hz：r = 0.95 時 BW ≈ 0.05/π×250 ≈ 4.0 Hz，Q = 50/4 = 12.5；r = 0.99 時 BW ≈ 0.8 Hz，Q ≈ 62.5。暫態時間常數約 1/(1−r) 個樣本：r = 0.95 時 20 個樣本即 80 ms；r = 0.99 時 100 個樣本即 400 ms，電極移動後振鈴拖好耐。數值敏感度方面，極點越近單位圓，係數量化誤差越容易將極點推出單位圓或者令陷波頻率漂移；定點實現通常 r 唔會高過 0.98。工程取捨：工頻漂移 ±0.5 Hz 嘅電網，BW 至少要 2 Hz 先追得住，r ≈ 0.975 係常見折衷。

## 詳解 6 雙線性變換嘅穩定性同翹曲

雙線性變換將 s 平面左半部一對一映射入單位圓入面、虛軸映射到單位圓，所以類比穩定（極點喺左半平面）必然數位穩定，無混疊 aliasing 問題。代價係頻率軸非線性：Ωa = 2fs·tan(πf/fs)。fs = 250 Hz、f = 100 Hz 時 tan(π×100/250) = tan(72°) = 3.078，Ωa 相當於 245 Hz，翹曲超過一倍；f = 40 Hz 時相當於 43.8 Hz，誤差約 9.5%；f = 10 Hz 時相當於 10.05 Hz，誤差 0.5%。規律：截止頻率低過 fs/10 時翹曲可忽略，接近 fs/2 時必須預翹曲。是非題 Q2 答案 False 就係呢個道理：形狀唔會原封不動保留。

## 詳解 7 Elliptic 最陡但少用嘅量化理由

同規格（過渡帶、衰減）下所需階數：elliptic 最低，Chebyshev 次之，Butterworth 最高。例如通帶波紋 0.5 dB、阻帶衰減 40 dB、過渡比 1.5 倍，elliptic 約 4 階、Chebyshev 約 5 階、Butterworth 約 7 階。但 elliptic 通帶波紋直接改寫訊號幅度，群延遲喺通帶邊緣有尖峰，QRS 呢啲寬頻波形嘅唔同頻率成分延遲差可以達十幾個樣本，波形明顯變形。生物醫學訊號嘅診斷資訊喺波形形態入面，幅度波紋 0.5 dB 即約 6% 幅度誤差，ST 段量度容忍度通常係 0.1 mV 量級，根本接受唔到。所以 BME 寧願用高啲階數嘅 Butterworth 或者線性相位 FIR，換取平坦通帶同可預測相位，呢個係原題短答 Q2 嘅核心。

## 詳解 8 延遲預算下嘅 FIR 長度上限

預算 20 ms、fs = 500 Hz，即 10 個樣本。線性相位 FIR 群延遲 (M−1)/2 ≤ 10，解 M ≤ 21 抽頭。21 抽頭 Hann 窗過渡帶約 3.3×500/21 ≈ 79 Hz，阻帶衰減約 44 dB；即係話連 40 Hz 低通同 50 Hz 工頻都分唔開。201 抽頭版本延遲 100 個樣本即 200 ms，超預算十倍，唔合格（原題短答 Q3）。出路三條：一、用 4–6 階 IIR Butterworth，延遲 8–16 ms，接受非線性相位；二、放寬延遲預算做離線處理；三、用最小相位 FIR 減少延遲但犧牲線性相位。即時 QRS 偵測通常揀一，因為偵測靠幅度閾值，相位變形影響細。

## 詳解 9 Direct Form II 同 SOS 排序

Direct Form I 分別儲存輸入延遲線同輸出延遲線，共 len(b) + len(a) − 1 個延遲；Direct Form II 將兩條延遲線合併成一條狀態鏈，只需 max(len(b), len(a)) − 1 個，係典範形式 canonical form，記憶體最少（原題 Q7 答案 B）。SOS 串聯 H(z) = H1(z)·H2(z)·…·HK(z)，乘法可交換，總頻率響應同次序無關（是非題 Q5 答案 True）。但有限精度下次序影響捨入噪聲同中間訊號動態範圍：高 Q 節（極點近單位圓）放邊度、極零點點配對，會影響溢出同噪聲增益。常見做法係將高 Q 節放後面並做增益分配 scaling，令每節輸出唔好溢出。數學等價唔等於工程等價，呢個係 Hamming 1977 式嘅教訓。

## 詳解 10 filtfilt 嘅階數同截止頻率調整

filtfilt 正反向各濾一次，總幅度響應係 |H|²，dB 衰減加倍，有效階數加倍，相位抵銷為零（是非題 Q4 答案 True）。設計調整：想要最終 8 階效果，原型用 4 階就夠；想要最終 −3 dB 點喺 fc，原型截止要略為提高，因為 |H(fc)|² = 0.5 對應單程 |H| = 0.707 即 −3 dB 點正好係原型 fc，實際上最終 −3 dB 點會比原型 fc 低少少，精確設計要用修正因子。邊界效應處理：訊號兩端用反射 padding 延長（例如 padlen 取 3 倍濾波器長度），濾完再裁走，減少起始暫態污染。仲要記住 filtfilt 非因果，唔可以用喺即時系統，報告方法時要寫明。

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
**答案 A（B 亦真，但題目要最核心嗰句）**：對稱或反對稱 FIR 相位嚴格線性；極點全喺原點所以永遠 BIBO 穩定；但同等選擇性下 FIR 通常要用更多乘法，C 錯；D 錯在加長就可以陡峭，只係延遲大。

**Q2. Hann 窗旁瓣約 −31 dB，窗法 FIR 阻帶衰減約幾多？** A −13 dB；B −31 dB 受窗限制；C −41 dB；D −58 dB。
**答案 B**：旁瓣水平封頂阻帶表現，加長只窄主瓣唔改善旁瓣。精確設計值見 Deep Dive 2 表格，考試跟題目簡化數字。

**Q3. H(z) = (1 − 0.5z⁻¹)/(1 + 0.9z⁻¹)，極點 z = −0.9，系統係？** A 穩定因果；B 不穩定因果；C 穩定非因果；D 不穩定非因果。
**答案 A**：|p| = 0.9 < 1，ROC 揀 |z| > 0.9 即因果兼穩定，推導見詳解 3。

**Q4. Butterworth 低通階數 n 增加時？** A 波紋增加；B 通帶保持平坦、過渡帶變窄；C 相位變線性；D 群延遲減少。
**答案 B**：最大平坦性質保留，斜率約 6n dB/octave；相位仍然非線性，群延遲反而增加同更唔平坦。

**Q5. 陷波零點喺 e^{±jω0}，窄陷波極點放邊？** A 原點；B 單位圓上同位置；C 單位圓內 r·e^{±jω0}，r 接近 1；D z = 1。
**答案 C**：極點近零點令陷波窄，喺圓內保證穩定；放圓上會邊緣穩定兼振盪唔停。

**Q6. 同階數邊種 IIR 過渡帶最陡？** A Butterworth；B Chebyshev I；C Chebyshev II；D Elliptic。
**答案 D**：雙邊等波紋最有效率，所需階數排序 elliptic < Chebyshev < Butterworth，代價見詳解 7。

**Q7. Direct Form II 延遲元件數目？** A len(b)+len(a)−1；B max(len(b),len(a))−1；C len(a)−1；D 零。
**答案 B**：合併延遲線，典範形式記憶體最少，見詳解 9。

**Q8. 群延遲定義？** A −d|H|/dω；B −d∠H/dω；C |H|/∠H；D d∠H/dω。
**答案 B**：τg(ω) = −d∠H(ω)/dω，線性相位時恆定，見 Deep Dive 4。

**Q9. Type I FIR（M 奇數對稱）永遠真嘅係？** A ω = π 無零點；B 線性相位；C 永遠高通；D 唔可以偶對稱。
**答案 B**：Type I 四種濾波器都做到，永遠成立嘅只有線性相位；Type II 先至必有 z = −1 零點，見詳解 1。

**Q10. fs = 250 Hz ECG 有 50 Hz 干擾，過 2 階 Butterworth 低通 fc = 40 Hz 後？** A 完全消失；B 仲喺度，只係衰減咗；C 被放大；D 無法分析。
**答案 B**：50 Hz 喺過渡帶，衰減只有約 5–6 dB，剩低過一半幅度，要清走必須加陷波，計算見詳解 4。

### 短答題 Short Answer（5 題，每題 4 分，共 20 分）

**S1. h = {1/3, 1/3, 1/3} 作用於 x = {1, 2, 3, 4}，手計 y[n] 並講濾波器類型。**
答案：y = {1/3, 1, 2, 3, 7/3, 4/3}（全長捲積；原題計到 7/3）。3 點移動平均係低通，DC 增益 1，ω = π 處增益 1/3，阻帶衰減差。逐點計算同頻率響應見 Deep Dive 1。

**S2. Elliptic 最陡，點解波形保真重要時少用？**
答案：通帶波紋改幅度、相位高度非線性改波形，QRS 同誘發電位形態係診斷資訊，唔可以俾濾波器改寫。Butterworth 通帶平坦、行為可預測；相位最重要時用線性相位 FIR。量化比較見詳解 7。

**S3. 即時 ECG 群延遲要低過 20 ms，fs = 500 Hz，201 抽頭 FIR 合格嗎？**
答案：預算 10 個樣本；201 抽頭延遲 100 個樣本即 200 ms，超十倍，唔合格。出路：FIR 縮到 21 抽頭以內、改用 IIR、或離線處理，見詳解 8。

**S4. fs = 250 Hz EEG 去 60 Hz 工頻、保留 alpha 8–13 Hz，點設計？**
答案：首選二階 IIR 陷波，f0 = 60 Hz、Q = 30–60、頻寬 1–2 Hz，r ≈ 0.975–0.99，alpha 幾乎不受影響，延遲約 2–4 個樣本。FIR 帶阻要 125–250 抽頭、延遲 250–500 ms，只適合離線。可再加 5 Hz 高通去基線漂移。設計式見 Deep Dive 5；香港應用改 50 Hz。

**S5. 階數 n 同過渡帶、阻帶衰減、群延遲關係？QRS 偵測邊樣最重要？**
答案：n 增加，過渡帶變窄（約 6n dB/octave）、阻帶衰減增加（約 20n dB/decade）、群延遲增加。QRS 偵測最關鍵係延遲同選擇性取捨：常用 4–6 階 Butterworth 帶通約 5–15 Hz 突出 QRS 能量（Pan 1985 思路），延遲 8–16 ms 可接受；相位變形對幅度閾值偵測影響細，但對波形量度就唔得。

| 參數 Parameter | 階數 n 增加嘅效果 |
|---|---|
| 過渡帶 Transition band | 變窄，斜率約 6n dB/octave |
| 阻帶衰減 Stopband attenuation | 增加，約 20n dB/decade |
| 群延遲 Group delay | 增加，截止附近峰值更尖 |
| 相位線性 Phase linearity | 變差，波形變形風險上升 |

### 是非題 True or False（5 題，每題 1 分，共 5 分）

**T1. Type II FIR 做唔到高通。答案：True。** M 偶數對稱令 H(e^{jπ}) 必為零，證明見詳解 1。

**T2. 雙線性變換永遠保留類比頻率響應形狀。答案：False。** tan 映射造成頻率翹曲，要預翹曲修正，數字見詳解 6。

**T3. 因果 IIR 脈衝響應理論無限長，但幾倍時間常數後近乎零。答案：True。** 穩定極點 |p| < 1，h[n] 含 p^n 衰減項，τ = 1/|ln|p|| 個樣本。

**T4. filtfilt 令有效階數同阻帶衰減（dB）加倍。答案：True。** 幅度平方、相位抵銷；設計調整同邊界處理見詳解 10。

**T5. SOS 串聯次序唔影響總頻率響應。答案：True（數學上）。** 乘法可交換；但有限精度下次序影響噪聲同溢出，工程上仍要排序同增益分配，見詳解 9。

### 評分指引 Score Guide

| 分數 Score | 等級 Grade | 解讀 Interpretation |
|---|---|---|
| 40–45 | A | 優秀，可以去 Week 10 生物統計 |
| 32–39 | B | 良好，覆習做錯嘅題目對應 Deep Dive |
| 24–31 | C | 重溫 Week 9 概念先好前進 |
| 低過 24 | D | 重做 Week 9 code lab 再嚟 |

## 自我檢查清單 Self-Check Checklist

- [ ] 我識得用極零點位置判斷穩定性、陷波位置同頻寬，唔使背表
- [ ] 我識得計 FIR 群延遲 (M−1)/2 並換算成毫秒，同延遲預算比較
- [ ] 我識得分辨窗旁瓣水平同濾波器阻帶衰減，知道加長救唔到邊樣
- [ ] 我識得用 Butterworth 公式計指定頻率嘅衰減 dB，唔會講「過咗截止就消失」
- [ ] 我識得做預翹曲計算，知道幾時翹曲可以忽略
- [ ] 我識得喺 FIR、IIR、filtfilt 之間用延遲、相位、選擇性三個數字做決定
- [ ] 我識得解釋 SOS 排序點解數學無關、工程有關

**Maintainer**：BME Bootcamp Agent｜**Week 9**｜**BMED2500: FIR/IIR Filters**
