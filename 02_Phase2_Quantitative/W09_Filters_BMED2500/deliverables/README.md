# BMED2500 — Week 9: FIR/IIR Filters & Signal Processing（交付說明）

## 課程概覽 Course Overview

本週是 BMED2500 量化階段的濾波器週：由窗函數 FIR 設計（Hamming、Hann、Kaiser）
走到 IIR 類比原型（Butterworth、Chebyshev、Elliptic），再落到病人監護的即時
延遲預算。核心問題只有一句：**怎樣在不扭曲診斷波形的前提下，把不要的頻率
拿走，而且快到趕得上臨床警報？** 心電圖 ECG 的 QRS 波群、ST 段、腦電圖 EEG
的 alpha 節律與睡眠紡錘波，全部是「形狀即診斷」的訊號；濾波器選錯，量到的
就不是病人的生理，而是濾波器自己的性格。

本文件是 Week 9 的 deliverables 說明：列明要交甚麼、怎樣驗收、評分規準，
並附完整學習材料——5 個核心心智模型、3 個根本分歧、10 個深度問題與詳解、
五個 Deep Dive、可執行的 Python 實驗骨架與五張圖。所有數字都可手算複核；
凡原稿有誤之處（例如四階 Butterworth 的群延遲、雙線性預扭曲係數）已修正
並在文中標明正確推導。

學習路線建議：先讀心智模型建立直覺，再做三項交付任務，之後用深度問題
自測，最後對照詳解逐題核對計算。不要先背 `scipy.signal` 的函數名；先懂
極點、零點、群延遲與過渡帶，函數只是把你已懂的數學打出來。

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

### 提交前檢查清單 Checklist

- [ ] 所有頻率同時標明 Hz 與 rad/sample，並寫出換算 $\omega=2\pi f/f_s$
- [ ] FIR 報告寫明窗函數、階數、$\beta$（如用 Kaiser）與線性相位群延遲
- [ ] IIR 報告列出全部極點模長，逐一證明小於 1
- [ ] ECG 管線報告 SNR 改善量 $\Delta\mathrm{SNR}$，而非只說「看起來乾淨」
- [ ] 延遲預算表把樣本數換算成毫秒，並與 5 ms 預算比較
- [ ] 沒有把監護級 0.5–40 Hz 濾波誤用於診斷級 ECG，並說明理由
- [ ] 程式可由乾淨環境重跑，隨機種子已固定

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

$$
y[n]=\sum_{k=0}^{M-1} h[k]\,x[n-k], \qquad
H(e^{j\omega})=\sum_{k=0}^{M-1} h[k]\,e^{-j\omega k}
$$

變量定義：$x[n]$ 輸入、$y[n]$ 輸出、$h[k]$ 第 $k$ 個係數、$M$ 抽頭數、
$\omega$ 數位角頻率（rad/sample）。BME 應用與數字：EEG alpha 帶通
8–13 Hz、$f_s=250$ Hz、阻帶 40 dB、過渡帶 3 Hz，Kaiser 公式給出約
186 個抽頭，群延遲約 92.5 個樣本即 370 ms——離線分析無妨，即時監護
絕對不可，這個數字本身就是 FIR 與 IIR 分工的理由。

### 模型 2：IIR 是遞迴差分方程，極點決定命運（Oppenheim 2010）

機制：IIR 把過去的輸出也餵回來，因此用很少係數就能造出很陡的響應；
代價是相位非線性，而且極點一旦跑出單位圓，輸出便指數爆炸。穩定性
不是「大概沒事」，而是每個極點模長嚴格小於 1 的硬條件。

$$
y[n]=\sum_{k=0}^{N} b_k x[n-k]-\sum_{k=1}^{M} a_k y[n-k], \qquad
H(z)=\frac{\sum_{k=0}^{N} b_k z^{-k}}{1+\sum_{k=1}^{M} a_k z^{-k}}
$$

變量定義：$b_k$ 前饋係數、$a_k$ 反饋係數、$z$ 複變量。BME 應用與數字：
本週 D2 的 $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ 零點在 $z=-1$、極點在
$z=0.5$；直流增益為 4（12.0 dB），奈奎斯特頻率增益為 0，本質是帶
陷波的低通型響應。極點模長 0.5 距單位圓尚遠，穩定裕度充足。

### 模型 3：加窗是頻譜洩漏的控制閥（Harris 1978）

機制：把理想無限長脈衝響應截斷，等於乘上窗函數；時域相乘即頻域卷積，
理想磚牆響應被窗的頻譜「抹開」，抹開的寬度是過渡帶，旁瓣高度決定
阻帶衰減。矩形窗主瓣最窄但旁瓣只有 −13 dB；Hann 與 Hamming 用兩倍
主瓣寬換取 −31 dB 與 −41 dB 旁瓣；Kaiser 1974 的窗以參數 $\beta$
連續調節這場交易，是工程上最實用的選擇。

$$
h_{\mathrm{FIR}}[n]=h_{\mathrm{ideal}}[n]\,w[n]\;\Longleftrightarrow\;
H_{\mathrm{FIR}}(e^{j\omega})=\frac{1}{2\pi}H_{\mathrm{ideal}}(e^{j\omega})*W(e^{j\omega})
$$

變量定義：$w[n]$ 窗函數、$W$ 其頻譜、$*$ 卷積。數字對照：阻帶衰減
矩形約 21 dB、Hann 約 44 dB、Hamming 約 53 dB、Blackman 約 75 dB。
BME 應用：EEG alpha 提取若阻帶只有 21 dB，強大的 theta 與 beta 能量
會洩漏進來，量到的「alpha 功率」有一半是鄰居的。

### 模型 4：類比原型加雙線性變換（Butterworth 1930）

機制：先在類比世界設計成熟的原型（Butterworth 通帶最平坦、Chebyshev
以漣波換陡峭、Elliptic 兩邊都漣波換最陡），再用雙線性變換把整個
類比頻率軸一一映射到單位圓，無混疊，但頻率被非線性壓縮，必須預扭曲
補償。映射把左半平面送進單位圓內，所以類比穩定保證數位穩定。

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

### 模型 5：SNR 是臨床濾波的成績單（Laguna 2005）

機制：濾波好壞不能靠眼睛，要用乾淨參考訊號 $s[n]$ 量化：輸出與參考
的誤差能量相對參考能量有多大。$\Delta\mathrm{SNR}$ 至少約 10 dB，
QRS 偵測才通常可靠；但 SNR 高不保證形態正確，過度平滑也能刷高 SNR
卻抹掉 ST 段，所以必須同時報告形態相關係數與 ST 誤差。

$$
\mathrm{SNR}_{\mathrm{out}}=10\log_{10}
\frac{\sum_n |s[n]|^2}{\sum_n |y[n]-s[n]|^2}, \qquad
\Delta\mathrm{SNR}=\mathrm{SNR}_{\mathrm{out}}-\mathrm{SNR}_{\mathrm{in}}
$$

變量定義：$s[n]$ 乾淨參考、$y[n]$ 濾波輸出。數字例：輸入 SNR 0 dB、
噪聲全在阻帶且衰減 30 dB，理想 $\Delta\mathrm{SNR}$ 上限 30 dB；
實務因頻譜重疊多落在 15–25 dB。BME 應用：D3 要求同時交出
$\Delta\mathrm{SNR}$、群延遲與 ST 段誤差，三者缺一不可。

## 3 個根本分歧

### 分歧 1：線性相位 FIR 對低延遲 IIR——即時監護用誰？

甲方（形態優先）：線性相位保證波形不變形，R 波時刻、ST 段、EEG 棘波
時序全部可信；延遲可以事後在時間軸上扣回。心律分類中幾毫秒的 QRS
時刻誤差足以混淆室性與室上性心動過速，形態錯了，診斷就錯了。

乙方（延遲優先，Tompkins 1993）：監護儀的延遲是安全問題。186 抽頭 FIR
在 $f_s=250$ Hz 遲到 370 ms；201 抽頭在 500 Hz 遲到 200 ms，是 5 ms
預算的 40 倍。低階 IIR 只用數個樣本的群延遲就能完成偵測，相位非線性
對「有沒有 QRS」這個問題幾乎無害。

意涵：這不是誰對誰錯，而是任務分工——偵測用 IIR、診斷記錄用 FIR，
現代監護儀普遍雙路並行。考試若只答一邊而無條件句，視為未理解。

### 分歧 2：Chebyshev 漣波對 Butterworth 平坦——陷波與低通選誰？

甲方（陡峭優先，Antoniou 1993）：Chebyshev I 型以通帶等漣波換取同階
更陡的過渡帶，穿戴式 Holter 的運算與功耗預算緊，少一階就是少一份
電流；陷波頻帶附近 ECG 本來能量低，漣波代價小。

乙方（平坦優先）：通帶漣波直接改寫 QRS 振幅分佈，依振幅分類的心律
失常演算法會被系統性誤導；Butterworth 1930 的最大平坦通帶保護振幅
保真度，多付一至兩階的代價在多數場景可接受。

意涵：階數愈高，兩者差距愈小；四階以上 Butterworth 陷波已可達 50 dB
以上且振幅失真可忽略。選擇應由下游演算法對振幅誤差的敏感度決定，
而非背誦「Chebyshev 比較陡」。

### 分歧 3：積極濾波對保留診斷資訊——ST 段的命運

甲方（積極去噪，Tompkins 1993）：可穿戴 ECG 的運動偽影可達 ±2 mV，
是 QRS 振幅的十倍；不做 0.5 Hz 高通加 40 Hz 低通，R 波偵測直接
失效，監護功能歸零。先活下來，再談精緻。

乙方（保守保留，Kligfield 2007）：ST 段是心肌缺血的診斷標誌，40 Hz
低通會削掉 ST 段內的高頻切跡，混淆 STEMI 與 NSTEMI。診斷級 ECG
應保留 0.05–150 Hz 頻寬，這是 AHA 標準化建議的底線。

意涵：監護級（0.5–40 Hz）與診斷級（0.05–150 Hz）是兩種產品、兩套
濾波；把監護濾波套到診斷記錄上是已知的 ST 誤判來源。D3 必須聲明
你的管線屬於哪一級。

## 10 個深度問題

1. 為甚麼 Type I 線性相位 FIR 要奇數長度加對稱係數？偶數長度會被迫在
   哪個頻率出現零點，對 alpha 帶通有何影響？
2. $H(z)=(1+z^{-1})/(1-0.5z^{-1})$ 的零點在單位圓上、極點在圓內：
   它是低通還是高通？為甚麼零點在圓上不威脅穩定、卻使逆濾波器不穩定？
3. Kaiser 窗憑甚麼勝過 Hann 與 Hamming？當規格恰好是 40 dB 時，
   「可調」如何換算成更少的抽頭？
4. 四階 Butterworth 低通 $f_c=40$ Hz、$f_s=500$ Hz 的群延遲到底是
   多少樣本？它真的符合 5 ms 預算嗎？若不符合，改哪個參數最划算？
5. 雙線性變換與衝激不變法各犧牲甚麼？為甚麼生物醫學 IIR 幾乎都選前者，
   而甚麼情況下後者反而合理？
6. 如何客觀比較 100 抽頭 Hann FIR 與四階 Butterworth IIR 在 ECG 去噪
   上的優劣？至少提出四個互不重疊的量化軸。
7. 為甚麼 201 抽頭 FIR 在 500 Hz 即時監護中不可能符合 5 ms 預算？
   最小相位分解能救多少？運算量又是多少？
8. 50/60 Hz 工頻干擾的物理來源是甚麼？為甚麼要用陷波而非低通處理？
   陷波的 $r$ 值如何控制頻寬與振鈴？
9. Kaiser 階數公式為甚麼會低估所需階數？Parks–McClellan 等漣波設計
   在甚麼條件下能省下約三成抽頭？
10. 設計一條可證明保留 ST 段、同時去除 50 Hz 干擾的管線：每一級的
    截止頻率、階數與驗證方法各是甚麼？

## Deep Dive 1 — 線性相位的幾何意義 Linear Phase Geometry

中文講解：對稱係數把頻率響應拆成「純延遲乘上實數振幅」。把第 $k$ 項
與第 $M-1-k$ 項配對，兩項的相位平均恰好是 $-\omega(M-1)/2$，剩下
餘弦因子是實數，只可能翻轉正負號（相位跳 $\pi$），不產生隨頻率
彎曲的相位。因此群延遲對所有頻率恆等，波形只整體平移。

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

## Deep Dive 2 — IIR 穩定性與 Jury 判據 Stability and the Jury Test

中文講解：IIR 穩定若且唯若全部極點嚴格在單位圓內。低階可直接因式
分解；高階多項式求根在數值上敏感，Jury 1964 的表格判據不求根也能
判定：先查 $A(1)>0$ 與 $(-1)^N A(-1)>0$，再逐列構造 Jury 表，
首欄全正才穩定。實務上更常見的做法是把高階 IIR 拆成二階節 SOS
級聯，每節極點一目了然，也避免係數敏感度爆炸。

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

## Deep Dive 3 — 陷波濾波器的幾何構造 Notch Filter Geometry

中文講解：陷波就是在干擾頻率 $\omega_0$ 處把零點放在單位圓上，響應
在該點嚴格為零；再把極點放在同一角度、半徑 $r<1$ 處，把零點挖出的
坑「填窄」。$r$ 愈接近 1，坑愈窄愈深，但衝激響應振鈴愈久，QRS 的
寬頻能量會激起 50 Hz 衰減振盪，冒充肌電噪聲。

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

## Deep Dive 4 — 即時延遲預算 Real-Time Latency Budgets

中文講解：延遲預算要逐級加總：ADC 約 1 ms、濾波群延遲、Pan–Tompkins
偵測約 1 ms、警報決策與傳輸數毫秒。Week 9 給濾波級 5 ms，在
$f_s=500$ Hz 即 2.5 個樣本——這是非常苛刻的數字，必須誠實計算，
不能用「IIR 大概兩三個樣本」含糊帶過。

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

## Deep Dive 5 — 睡眠 EEG 濾波 Sleep EEG and Transient Preservation

中文講解：睡眠分期靠三種暫態波形：紡錘波 12–15 Hz、K-複合波
（0.5–1.5 Hz 主導，內嵌紡錘）、慢振盪 0.5–1 Hz。天真的 0.5 Hz 高通
會削掉慢振盪，30 Hz 低通會壓低紡錘峰值，兩者都直接改寫分期依據。
AASM 建議的管線是 0.3 Hz 二階高通、35 Hz 四階低通、50 Hz 陷波，
再以眼電 EOG 回歸去除眼動偽影，而非用更狠的濾波硬壓。

English: sleep staging is transient morphology recognition. Filter corners
must sit outside the physiology: 0.3 Hz high-pass protects slow
oscillations, 35 Hz low-pass protects spindle harmonics, and regression
handles ocular artifact without touching EEG bands.

數字例：紡錘波上限 15 Hz，35 Hz 低通在其二次諧波 30 Hz 處仍接近
通帶；若改用 20 Hz 低通，紡錘峰值可被壓低兩成以上，自動偵測的
靈敏度隨之下降。真實案例：整夜多導睡眠圖 PSG 以 256 Hz 採樣，
離線分析可用零相位 `filtfilt` 消除相位扭曲，但要注意它把有效階數
加倍、截止頻率的 −3 dB 點下移，設計時須預先補償。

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

### 詳解 3 — Kaiser 窗的可調性如何省抽頭

Kaiser 1974 以 $\beta$ 連續交換主瓣寬與旁瓣高：阻帶衰減 $A$ 決定
$\beta$，過渡帶 $\Delta\omega$ 與 $A$ 共同決定階數。$A=40$ dB 時
$\beta=0.5842(40-21)^{0.4}+0.07886(40-21)\approx3.40$，階數約
$(40-8)/(2.285\times0.0754)\approx186$。Hann 窗衰減約 44 dB 雖達標，
但主瓣寬固定，為滿足 3 Hz 過渡帶需要的抽頭更多；Hamming 衰減
53 dB 是過度設計，同樣浪費抽頭。Kaiser 恰好買到規格所需的衰減，
不多不少。代價是係數需算修正 Bessel 函數 $I_0$，但這只在設計時
付一次，運行時與其他 FIR 無異。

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

### 詳解 5 — 雙線性變換對衝激不變法

衝激不變法把類比衝激響應直接採樣，極點映射 $z=e^{sT}$，時域波形
保真；但類比頻譜無限延伸，採樣造成混疊，阻帶在高頻處被混疊能量
墊高，50 Hz 陷波這類「要在某頻率壓到極深」的規格無法保證。雙線性
變換把整個類比頻率軸壓進單位圓，無混疊，代價是頻率扭曲，須以
$\Omega_c=(2/T)\tan(\omega_c/2)$ 預扭曲補償。生物醫學規格多以
頻率定義（0.5 Hz 高通、50 Hz 陷波、40 Hz 低通），故雙線性勝出；
衝激不變只在類比頻譜本來就遠低於奈奎斯特、且時域波形保真優先時
合理，例如極低頻基線估計。

### 詳解 6 — 客觀比較 FIR 與 IIR 的六個軸

其一幅頻響應：過渡帶寬與阻帶衰減，Hann FIR 約 44 dB，IIR 可調。
其二相位與群延遲：FIR 恆定，IIR 隨頻率變化數樣本。其三
$\Delta\mathrm{SNR}$：同一合成 ECG 加噪聲，量輸出 SNR 改善。
其四形態保真：QRS 窗內與乾淨參考的相關係數 $\rho$，FIR 應大於
0.95，IIR 常在 0.85–0.95。其五延遲：FIR 100 抽頭在 500 Hz 遲到
99 ms 量級，IIR 數毫秒。其六運算量：FIR 每秒乘法 $M f_s=50{,}000$，
IIR 約 $(N+M)f_s\approx4{,}000$。結論寫成 Pareto 前沿：IIR 勝成本
與延遲，FIR 勝相位與形態；再依場景加權，而非宣稱單一贏家。

### 詳解 7 — 201 抽頭 FIR 的延遲與運算量

群延遲 $(201-1)/2=100$ 樣本，$f_s=500$ Hz 即 200 ms，是 5 ms 預算
的 40 倍。最小相位分解把零點反射進單位圓，可把有效延遲降至約
三成，仍約 60 ms，且犧牲線性相位——FIR 的主要賣點也沒了。
運算量每級 $201\times500=100{,}500$ 次乘法每秒，三級級聯逾
300k 次，桌面處理器輕鬆，低功耗穿戴 MCU 則要認真算功耗。
結論：即時路徑用低階 IIR，FIR 留給儲存後的診斷重處理；這正是
分歧 1 的雙路架構。

### 詳解 8 — 工頻干擾來源與陷波選擇

病人身體與導聯線在市電電場中充當天線，容性耦合把 50 Hz（香港、
歐洲）或 60 Hz（北美）正弦疊進微伏級 ECG，並伴隨整流產生的
100/150 Hz 諧波。用 40 Hz 低通固然能除工頻，卻同時削掉 QRS 的
高頻切跡，傷及束支傳導阻滯等診斷。陷波只挖 50 Hz 附近數 Hz：
零點在 $e^{\pm j\omega_0}$、極點在 $r e^{\pm j\omega_0}$，
$r=0.95$、$f_s=500$ Hz 時頻寬約 $(1-r)f_s/\pi\approx8$ Hz；
$r$ 愈大坑愈窄，但 QRS 激起的振鈴愈久。實務常以自適應陷波追蹤
電網漂移，再輔以溫和低通處理諧波。

### 詳解 9 — Kaiser 公式為何低估，Parks–McClellan 何時勝出

Kaiser 階數式是經驗迴歸的下限估計，且窗函數設計的阻帶衰減隨頻率
起伏 1–3 dB，並非等漣波；過渡帶極窄時誤差更明顯。實務對策：
階數加約兩成裕度、設計後實測衰減再迭代、或改用 Parks 1972 與
McClellan 1973 的等漣波最優設計——它在通帶與阻帶同時等漣波，
以同樣規格通常少用約三成抽頭，衰減要求愈高（50 dB 以上）優勢
愈明顯。數字例：60 dB 競賽規格下，Kaiser 估計抽頭逾 300，
等漣波常可省下數十個抽頭；但等漣波的通帶漣波須確認不傷振幅
量測，這又回到分歧 2 的取捨。

### 詳解 10 — 保護 ST 段的去噪管線

管線四級：一、0.05 Hz 二階 Butterworth 高通除基線漂移，截止低於
AHA 診斷下限，不動 ST 段的低頻成分。二、50 Hz 自適應陷波，
$Q$ 約 30、頻寬約 1.7 Hz，只挖工頻不碰 ST 諧波。三、150 Hz
低通除肌電，離線可用零相位 `filtfilt` 並補償有效階數加倍。
四、明確禁用 40 Hz 低通於診斷記錄。驗證：注入已知 0.1 mV ST
抬高的合成 ECG，量測處理前後 ST 振幅誤差須小於 0.02 mV；
QRS 形態相關 $\rho>0.98$；再以公開診斷資料庫的標註波形做
臨床對照。三項驗證缺一，管線只是「看起來乾淨」。

## 程式實驗 Code Lab（Python）

以下骨架對應 D1–D4，可直接改參數重跑；重點是每一步都印出可核對的
數字，而不是只畫圖。先設計 alpha 帶通並核對群延遲：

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
- [ ] 能手算 Kaiser 階數與 $\beta$，並解釋偶數抽頭為何要加一
- [ ] 能判讀任意二階 $H(z)$ 的極零點、穩定性與低通/高通性質
- [ ] 能說出四階 Butterworth 40 Hz 在 500 Hz 的真實群延遲與改法
- [ ] 能區分監護級與診斷級 ECG 頻寬，並引用 ST 段保護管線
- [ ] 能用 $\Delta\mathrm{SNR}$ 加形態相關證明去噪成效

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
