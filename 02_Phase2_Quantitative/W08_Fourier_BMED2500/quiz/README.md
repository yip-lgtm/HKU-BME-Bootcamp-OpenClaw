# Week 8 Self-Quiz — Fourier Transform & Spectrum Analysis (BMED2500)

> **週次 Week**: Week 8（BMED2500）　|　**檔案用途 File purpose**: 自測題 Quiz：選擇、簡答、是非連完整詳答　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)
> **Week**: Week 8 (BMED2500) | **File purpose**: Self-quiz with multiple-choice, short-answer and true/false questions with full worked answers | **Language**: Bilingual (Traditional Chinese + English)


## 本週定位與學習目標 Overview and Learning Objectives

本週自測共 45 分：選擇題 10 題每題 2 分、簡答 5 題每題 4 分、是非 5 題每題 1 分。原文題目大體正確，但有三處必須更正：簡答第 5 題的 DFT 頻率對應寫錯（N=4、fs=1000 Hz 時 bins 為 0、250、500 奈奎斯特、−250 Hz，而非原文的對應）；是非第 3 題敘述自相矛盾（DTFT 週期 2π 為真、DFT 序列本身以 N 為週期延伸）；選擇第 6 題解析先寫錯再自我更正，本版直接給正確版。先限時作答再對詳解，分數對照原文的等級表：40–45 A、32–39 B、24–31 C、24 以下重讀 Week 8。

This week's self-quiz totals 45 marks: 10 multiple-choice questions at 2 marks each, 5 short-answer questions at 4 marks each, and 5 true/false questions at 1 mark each. The original questions are broadly correct, but three points must be corrected: the DFT frequency correspondence in Short-answer Question 5 was wrong (for N=4 and fs=1000 Hz the bins are 0, 250, 500 at Nyquist, and −250 Hz, not the original correspondence); True/False Question 3 was self-contradictory (it is true that the DTFT has period 2π, while the DFT sequence itself is extended periodically with period N); and the explanation of Multiple-choice Question 6 first wrote the wrong answer and then corrected itself, whereas this version gives the correct version directly. Answer under timed conditions first and only then check the worked solutions, comparing your score with the original grade table: 40–45 is an A, 32–39 a B, 24–31 a C, and below 24 means re-reading Week 8.

This quiz tests whether Fourier ideas survive contact with numbers: DFT bins, Nyquist limits, windowing trade-offs, STFT resolution and Laplace regions of convergence, all in biomedical settings.

完成本份教材後，你應該能夠：

After completing this material, you should be able to:

1. 正確對應 DFT bin 與類比頻率，含負頻率解釋
  Correctly match DFT bins to analogue frequencies, including the interpretation of negative frequencies.
2. 用奈奎斯特定理判斷混疊並提出取樣修正
  Use the Nyquist theorem to judge aliasing and propose a sampling correction.
3. 比較窗函數主瓣寬度與旁瓣電平的取捨
  Compare the trade-off between window main-lobe width and sidelobe level.
4. 解釋 STFT 時間–頻率解析度不可兼得
  Explain why STFT time resolution and frequency resolution cannot both be had at once.
5. 判斷拉普拉斯極點與收斂域對穩定性的含義
  Judge what Laplace poles and the region of convergence imply for stability.

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

Suggested reading method: first read the mental models to build intuition, then do the deep questions, and only at the end compare against the worked solutions; skipping the derivations and memorising answers directly will fail as soon as the examination changes the numbers.

## 術語對照表 Bilingual Glossary

| 中文術語 | English term | 一句定義 One-line definition |
|---|---|---|
| 離散傅立葉變換 | discrete Fourier transform | N 點序列的 N 個頻率樣本 |
| 快速傅立葉變換 | fast Fourier transform | O(N log N) 的 DFT 演算法 |
| 奈奎斯特頻率 | Nyquist frequency | 取樣率的一半 |
| 混疊 | aliasing | 高頻摺疊成假低頻 |
| 零填充 | zero padding | 補零加密頻率格點不增解析度 |
| 窗函數 | window function | 截斷時抑制頻譜洩漏的權重 |
| 主瓣 | main lobe | 窗頻譜中央峰，寬度定解析度 |
| 旁瓣 | sidelobe | 主瓣外振盪，電平定洩漏 |
| 短時傅立葉變換 | short-time Fourier transform | 滑動窗的時頻分析 |
| 收斂域 | region of convergence | 拉普拉斯積分收斂的 s 平面區域 |
| 極點 | pole | 傳遞函數分母為零的 s 值 |
| 頻譜洩漏 | spectral leakage | 有限長度使能量散到鄰近頻率 |

## 5 個核心心智模型 Five Core Mental Models

心智模型不是口號，而是專家用來預測與除錯的壓縮版理論：每個模型都標明提出者與年份、運作機制、
在生物醫學工程的應用，以及可核查的具體數字。數字是模型的「指紋」，記住數量級比記住小數位重要。

A mental model is not a slogan but a compressed theory that experts use to predict and debug: each model states its proposer and year, its mechanism, its application in biomedical engineering, and verifiable concrete numbers. The numbers are the model's “fingerprint”, and remembering the order of magnitude matters more than remembering decimal places.

### 心智模型 1：頻域即另一種座標 Fourier duality

- **學者與年份 Scholar and year**：Fourier 1822 以諧波分解熱方程，奠定頻域思維
  Scholar and year: Fourier in 1822 decomposed the heat equation harmonically, laying the foundation for frequency-domain thinking.
- **機制 Mechanism**：訊號在時域與頻域是同一資訊的兩種座標，摺積在頻域變乘法
  Mechanism: A signal in the time domain and in the frequency domain is the same information in two coordinate systems, and convolution becomes multiplication in the frequency domain.
- **BME 應用 Application**：濾波設計、ECG 噪聲分離、影像重建的頻率編碼
  BME application: Filter design, ECG noise separation, and frequency encoding in image reconstruction.
- **具體數字 Key numbers**：時域寬與頻域寬成反比：1 ms 棘波頻寬約 1 kHz 量級
  Key numbers: Time-domain width and frequency-domain width are inversely related: a 1 ms spike has a bandwidth of roughly the 1 kHz order.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: When you meet a new problem, first ask “what direction and what order of magnitude does this model predict?”, and only then decide what to measure or calculate; if the result departs from the prediction by more than an order of magnitude, check the assumptions before suspecting the instrument.
- **失效邊界 Where it fails**：非平穩訊號的整段傅立葉譜會抹掉事件時序
  Where it fails: The whole-record Fourier spectrum of a non-stationary signal erases the timing of events.
- **證據鏈 Evidence chain**：支持「頻域即另一種座標 Fourier duality」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（時域寬與頻域寬成反比：1 ms 棘波頻寬約 1 kHz 量級），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting “Fourier duality” is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key number (time-domain width and frequency-domain width are inversely related: a 1 ms spike has a bandwidth of roughly the 1 kHz order.), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。濾波設計、ECG 噪聲分離、影像重建的頻率編碼 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When turning the model into an engineering specification, write the target value, the allowable deviation and the method for detecting failure together. For example, do not merely write “improve performance”; state under what measurement conditions, from which number to which number, and by what sensing or assay this will be confirmed. Applications such as filter design, ECG noise separation, and frequency encoding in image reconstruction work precisely because they turn the mechanism into a measurable specification.

### 心智模型 2：取樣定理 Sampling theorem

- **學者與年份 Scholar and year**：Shannon 1949 證明頻帶受限訊號可由樣本重建
  Scholar and year: Shannon in 1949 proved that a band-limited signal can be reconstructed from its samples.
- **機制 Mechanism**：取樣率大於兩倍最高頻時資訊無損，否則混疊不可逆
  Mechanism: When the sampling rate exceeds twice the highest frequency the information is lossless; otherwise aliasing is irreversible.
- **BME 應用 Application**：EEG、ECG、超音波與 MRI 的取樣規格制定
  BME application: Setting sampling specifications for EEG, ECG, ultrasound and MRI.
- **具體數字 Key numbers**：fs=250 Hz 時奈奎斯特 125 Hz，125 Hz 峰值高度可疑
  Key numbers: When fs=250 Hz the Nyquist frequency is 125 Hz, and a peak at 125 Hz is highly suspicious.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: Faced with an unfamiliar question, begin by asking what direction and roughly what magnitude this model forecasts, then choose what to measure or compute; a result more than tenfold away from the forecast should send you back to the assumptions, not first to doubts about the apparatus.
- **失效邊界 Where it fails**：真實抗混疊濾波非理想，須留過渡帶而非貼著奈奎斯特
  Where it fails: Real anti-aliasing filters are not ideal, so a transition band must be left rather than sampling right up against Nyquist.
- **證據鏈 Evidence chain**：支持「取樣定理 Sampling theorem」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（fs=250 Hz 時奈奎斯特 125 Hz，125 Hz 峰值高度可疑），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting “the sampling theorem” is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key number (when fs=250 Hz the Nyquist frequency is 125 Hz, and a peak at 125 Hz is highly suspicious.), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。EEG、ECG、超音波與 MRI 的取樣規格制定 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When turning the model into an engineering specification, write the target value, the allowable deviation and the method for detecting failure together. For example, do not merely write “improve performance”; state under what measurement conditions, from which number to which number, and by what sensing or assay this will be confirmed. Applications such as setting sampling specifications for EEG, ECG, ultrasound and MRI work precisely because they turn the mechanism into a measurable specification.

### 心智模型 3：FFT 讓頻譜變便宜 Fast Fourier transform

- **學者與年份 Scholar and year**：Cooley 1965 與 Tukey 1965 發表快速演算法
  Scholar and year: Cooley in 1965 and Tukey in 1965 published the fast algorithm.
- **機制 Mechanism**：分治把 O(N²) 降到 O(N log N)，即時頻譜分析成為可能
  Mechanism: Divide and conquer reduces O(N²) to O(N log N), making real-time spectral analysis possible.
- **BME 應用 Application**：即時心律監測、聽力裝置、影像重建加速
  BME application: Real-time cardiac-rhythm monitoring, hearing devices, and acceleration of image reconstruction.
- **具體數字 Key numbers**：N=1024 時約 10240 對 1048576 次運算，約百倍加速
  Key numbers: For N=1024 there are about 10240 versus 1048576 operations, roughly a hundredfold speed-up.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: For any new problem, use this model first to state the expected direction and order of magnitude, and let that decide what is worth measuring or calculating; if reality differs by over an order of magnitude, re-examine the premises before blaming the instrument.
- **失效邊界 Where it fails**：FFT 假設週期延伸，邊界不連續造成洩漏
  Where it fails: The FFT assumes periodic extension, and a discontinuity at the boundary causes leakage.
- **證據鏈 Evidence chain**：支持「FFT 讓頻譜變便宜 Fast Fourier transform」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（N=1024 時約 10240 對 1048576 次運算，約百倍加速），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting “the fast Fourier transform making spectra cheap” is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key number (for N=1024 there are about 10240 versus 1048576 operations, roughly a hundredfold speed-up.), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。即時心律監測、聽力裝置、影像重建加速 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When turning the model into an engineering specification, write the target value, the allowable deviation and the method for detecting failure together. For example, do not merely write “improve performance”; state under what measurement conditions, from which number to which number, and by what sensing or assay this will be confirmed. Applications such as real-time cardiac-rhythm monitoring, hearing devices, and acceleration of image reconstruction work precisely because they turn the mechanism into a measurable specification.

### 心智模型 4：時頻不確定性 Time-frequency uncertainty

- **學者與年份 Scholar and year**：Gabor 1946 以訊息理論形式化時頻解析度下限
  Scholar and year: Gabor in 1946 formalised the lower bound on time-frequency resolution in information-theoretic form.
- **機制 Mechanism**：時間定位與頻率解析度乘積有下限，窗長是取捨旋鈕
  Mechanism: The product of time localisation and frequency resolution has a lower bound, and window length is the trade-off knob.
- **BME 應用 Application**：癲癇棘波偵測、語音與心音分析、睡眠分期
  BME application: Epileptic spike detection, speech and heart-sound analysis, and sleep staging.
- **具體數字 Key numbers**：窗長加倍：頻率解析度加倍、時間解析度減半
  Key numbers: Doubling the window length doubles frequency resolution and halves time resolution.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: Start a new problem by asking which way, and to what order of magnitude, this model says the answer should move, then decide on measurements or calculations; a discrepancy larger than an order of magnitude points first to a wrong assumption rather than a faulty instrument.
- **失效邊界 Where it fails**：不確定性下限不可突破，只能選形狀如小波多解析度
  Where it fails: The uncertainty lower bound cannot be broken; one can only choose its shape, as in wavelet multiresolution.
- **證據鏈 Evidence chain**：支持「時頻不確定性 Time-frequency uncertainty」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（窗長加倍：頻率解析度加倍、時間解析度減半），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting “time-frequency uncertainty” is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key number (doubling the window length doubles frequency resolution and halves time resolution.), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。癲癇棘波偵測、語音與心音分析、睡眠分期 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When turning the model into an engineering specification, write the target value, the allowable deviation and the method for detecting failure together. For example, do not merely write “improve performance”; state under what measurement conditions, from which number to which number, and by what sensing or assay this will be confirmed. Applications such as epileptic spike detection, speech and heart-sound analysis, and sleep staging work precisely because they turn the mechanism into a measurable specification.

### 心智模型 5：拉普拉斯與穩定性 Laplace and stability

- **學者與年份 Scholar and year**：Laplace 1812 的變換經 Heaviside 1893 工程化
  Scholar and year: Laplace's transform of 1812 was turned into engineering practice by Heaviside in 1893.
- **機制 Mechanism**：極點位置決定衰減與振盪，收斂域區分因果與反因果同式異義
  Mechanism: Pole positions determine decay and oscillation, and the region of convergence distinguishes causal from anti-causal meanings of the same expression.
- **BME 應用 Application**：生理系統傳遞函數、藥物動力學、控制設計
  BME application: Transfer functions of physiological systems, pharmacokinetics, and control design.
- **具體數字 Key numbers**：極點 s=−2 對應 e^{-2t} 衰減，時間常數 0.5 s
  Key numbers: A pole at s=−2 corresponds to e^{-2t} decay, with a time constant of 0.5 s.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  How to use it: Apply this model by predicting the direction and order of magnitude before measuring or computing anything; should the outcome miss that prediction by more than an order of magnitude, inspect the assumptions first and question the instrument only afterwards.
- **失效邊界 Where it fails**：線性模型忽略飽和與時變參數
  Where it fails: A linear model ignores saturation and time-varying parameters.
- **證據鏈 Evidence chain**：支持「拉普拉斯與穩定性 Laplace and stability」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（極點 s=−2 對應 e^{-2t} 衰減，時間常數 0.5 s），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  Evidence chain: The evidence supporting “Laplace and stability” is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key number (a pole at s=−2 corresponds to e^{-2t} decay, with a time constant of 0.5 s.), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally verify with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。生理系統傳遞函數、藥物動力學、控制設計 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  Design implication: When turning the model into an engineering specification, write the target value, the allowable deviation and the method for detecting failure together. For example, do not merely write “improve performance”; state under what measurement conditions, from which number to which number, and by what sensing or assay this will be confirmed. Applications such as transfer functions of physiological systems, pharmacokinetics, and control design work precisely because they turn the mechanism into a measurable specification.

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

A disagreement is not a vote on who is right and who is wrong, but different readings of the same body of evidence under different assumptions. Each disagreement gives the strongest argument on each side, and what new evidence could genuinely advance the debate — this is the watershed between research-style thinking and memorisation-style thinking.

### 根本分歧 1：零填充有沒有用

- **甲方的最強論點 Position A, strongest form**：零填充不增真解析度，宣稱提升解析度是誤導
  Position A, strongest form: Zero padding does not increase true resolution, and claiming that it improves resolution is misleading.
- **乙方的最強論點 Position B, strongest form**：零填充加密格點使峰值內插與視覺判讀更準，對峰值頻率估計有用
  Position B, strongest form: Zero padding densifies the grid points, making peak interpolation and visual reading more accurate, which is useful for estimating peak frequency.
- **關鍵證據 Decisive evidence**：兩峰間距小於 1/T 時補多少零都分不開；單峰定位則受益
  Decisive evidence: When two peaks are separated by less than 1/T, no amount of zero padding can separate them; locating a single peak, by contrast, does benefit.
- **對 BME 的含義 Implication**：報告須區分格點間距與真解析度 Δf=1/T
  Implication for BME: Reports must distinguish grid spacing from the true resolution Δf=1/T.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say: Do not stop after writing “both sides have a point”; indicate under what conditions Position A prevails, under what conditions Position B prevails, and give a measurable discriminating indicator for the zero-padding question.

### 根本分歧 2：窗的選擇：解析度還是洩漏

- **甲方的最強論點 Position A, strongest form**：矩形窗主瓣最窄，適合分辨鄰近等幅峰
  Position A, strongest form: The rectangular window has the narrowest main lobe and suits resolving neighbouring peaks of equal amplitude.
- **乙方的最強論點 Position B, strongest form**：Blackman 旁瓣約 −58 dB，適合在強峰旁找弱峰如工頻旁的 EEG
  Position B, strongest form: The Blackman sidelobes are about −58 dB, suiting the search for a weak peak beside a strong one, such as EEG beside mains frequency.
- **關鍵證據 Decisive evidence**：主瓣寬：矩形約 2、Hann 約 4、Blackman 約 6 個 bin 量級
  Decisive evidence: Main-lobe widths are of the order of about 2 bins for rectangular, about 4 for Hann, and about 6 for Blackman.
- **對 BME 的含義 Implication**：先問任務是分峰還是找弱訊號，再選窗
  Implication for BME: First ask whether the task is separating peaks or finding a weak signal, and only then choose the window.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say: Writing merely that “both sides have a point” is not enough; state the conditions under which the first position wins, those under which the second wins, and provide a measurable criterion for choosing a window.

### 根本分歧 3：幅度譜夠不夠

- **甲方的最強論點 Position A, strongest form**：幅度譜直觀，多數臨床指標只用功率
  Position A, strongest form: The magnitude spectrum is intuitive, and most clinical indices use only power.
- **乙方的最強論點 Position B, strongest form**：相位含時序與形態，丟相位不可重建，Griffin-Lim 只是近似
  Position B, strongest form: Phase contains timing and morphology; discarding phase makes reconstruction impossible, and Griffin-Lim is only an approximation.
- **關鍵證據 Decisive evidence**：同幅度譜不同相位可得完全不同波形
  Decisive evidence: The same magnitude spectrum with different phase can give a completely different waveform.
- **對 BME 的含義 Implication**：存檔應存原始時域或複數譜，只存幅度等於丟資訊
  Implication for BME: Archives should store the original time domain or the complex spectrum; storing only magnitude amounts to discarding information.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  What your judgement should say: Rather than ending with “both sides have a point”, specify when the magnitude-only view is stronger, when the phase view is stronger, and name a measurable indicator that discriminates between them.

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

Answer independently first, writing down numbers and units, and only then look at the worked solutions that follow. Every question deliberately demands a calculation or a design judgement, because writing only a qualitative account cannot expose gaps in understanding.

1. N 點 DFT 產生多少頻率樣本？實訊號獨立樣本約多少？
  How many frequency samples does an N-point DFT produce? About how many independent samples are there for a real signal?
2. 最高頻 200 Hz 的訊號最低取樣率多少？實務為何更高？
  What is the minimum sampling rate for a signal whose highest frequency is 200 Hz? Why is it higher in practice?
3. radix-2 FFT 複雜度與 N=1024 時的運算量比較。
  Compare the complexity of the radix-2 FFT with the amount of computation when N=1024.
4. 零填充對真頻率解析度的影響，用 Δf 公式說明。
  Explain the effect of zero padding on true frequency resolution, using the Δf formula.
5. x[n]=cos(πn/2) 的 DTFT 性質：連續性、週期、衝激位置。
  State the properties of the DTFT of x[n]=cos(πn/2): continuity, period, and impulse positions.
6. 哪個窗主瓣最寬、旁瓣最低？給出旁瓣電平數字。
  Which window has the widest main lobe and the lowest sidelobes? Give the sidelobe-level numbers.
7. STFT 窗長加倍時時間與頻率解析度如何變？
  When the STFT window length is doubled, how do time resolution and frequency resolution change?
8. H(s)=1/(s+2) 的極點與穩定性、衝激響應。
  Give the pole, stability and impulse response of H(s)=1/(s+2).
9. e^{-3t}u(t) 的拉普拉斯變換與收斂域推導。
  Derive the Laplace transform and region of convergence of e^{-3t}u(t).
10. EEG 以 250 Hz 取樣，譜上 125 Hz 尖峰最可能是什麼？如何驗證？
  EEG is sampled at 250 Hz and a sharp peak appears at 125 Hz in the spectrum: what is it most likely to be, and how would you verify it?

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N},\quad k=0,\dots,N-1$$

- **變量定義 Variables**：X[k] 第 k 個頻率樣本；x[n] 時域序列；N 長度
  Variables: X[k] is the k-th frequency sample; x[n] is the time-domain sequence; N is the length.
- **數字例 Worked numbers**：N=4、fs=1000 Hz 時 bin 間距 250 Hz，對應 0、250、500、−250 Hz
  Worked numbers: When N=4 and fs=1000 Hz the bin spacing is 250 Hz, corresponding to 0, 250, 500 and −250 Hz.

### 方程 2

$$\Delta f=\frac{f_s}{N}=\frac{1}{T}$$

- **變量定義 Variables**：Δf 真頻率解析度；T 記錄長度
  Variables: Δf is the true frequency resolution; T is the record length.
- **數字例 Worked numbers**：T=2 s 時 Δf=0.5 Hz；補零至 4 倍格點間距 0.125 Hz 但真解析度仍 0.5 Hz
  Worked numbers: When T=2 s, Δf=0.5 Hz; padding with zeros to four times the length makes the grid spacing 0.125 Hz, but the true resolution remains 0.5 Hz.

### 方程 3

$$\omega=\frac{2\pi f}{f_s}$$

- **變量定義 Variables**：ω 數位角頻率（rad/sample）；f 類比頻率；fs 取樣率
  Variables: ω is the digital angular frequency (rad/sample); f is the analogue frequency; fs is the sampling rate.
- **數字例 Worked numbers**：f=50 Hz、fs=200 Hz 得 ω=π/2，每週期 4 個樣本
  Worked numbers: f=50 Hz with fs=200 Hz gives ω=π/2, with 4 samples per cycle.

### 方程 4

$$H(s)=\frac{1}{s+2}\ \Longleftrightarrow\ h(t)=e^{-2t}u(t)$$

- **變量定義 Variables**：H 傳遞函數；h 衝激響應；極點 s=−2
  Variables: H is the transfer function; h is the impulse response; the pole is at s=−2.
- **數字例 Worked numbers**：t=0.5 s 時 h=0.37，t=2 s 時 0.018，衰減至約 2%
  Worked numbers: At t=0.5 s, h=0.37; at t=2 s it is 0.018, having decayed to about 2%.

## Deep Dive 1–5 深度專題

### Deep Dive 1：DFT bin 的正確對應

**中文講解**：k 超過 N/2 的 bin 代表負頻率：f=(k−N)fs/N。這是原文簡答 5 的錯誤核心——把 k=2 說成 500 Hz 又說 k=1 是奈奎斯特，兩者顛倒。

Chinese explanation: A bin with k exceeding N/2 represents a negative frequency: f=(k−N)fs/N. This is the core of the error in the original Short-answer Question 5 — calling k=2 500 Hz while also calling k=1 the Nyquist bin, with the two reversed.

**English**：Bins above N over two represent negative frequencies. For N equals four and fs equals one kilohertz the bins are zero, 250, 500 Nyquist and minus 250 hertz.

**推導或例題 Derivation / worked example**：N=4、fs=1000：k=0→0、k=1→250、k=2→500（奈奎斯特，實數）、k=3→−250 Hz。實訊號 X[3] 為 X[1] 共軛。

Derivation / worked example: N=4, fs=1000: k=0→0, k=1→250, k=2→500 (Nyquist, real), k=3→−250 Hz. For a real signal X[3] is the conjugate of X[1].

**真實案例 Real case**：把負頻 bin 當正頻會把心率變異的 LF/HF 功率算錯，臨床指標全盤偏移。

Real case: Treating a negative-frequency bin as a positive frequency makes the LF/HF power of heart-rate variability come out wrong, shifting the clinical indices across the board.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check: Close the textbook and state in one sentence this topic's input, output and most fragile assumption; if you cannot, re-read the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「DFT bin 的正確對應」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: When reading about the correct correspondence of DFT bins, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under a model's ideal conditions straight into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion — temperature, concentration, sampling rate, sample size or material batch — because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold off is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension: Set this topic, the correct correspondence of DFT bins, against the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counter-example: what experimental result, if it appeared, would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recompute the result, and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 2：窗函數取捨表

**中文講解**：矩形旁瓣 −13 dB、Hann −31 dB、Hamming −43 dB、Blackman −58 dB；主瓣寬度反序。選窗是選你要付的代價。

Chinese explanation: The rectangular sidelobes are −13 dB, Hann −31 dB, Hamming −43 dB and Blackman −58 dB; the main-lobe widths run in the reverse order. Choosing a window is choosing the price you will pay.

**English**：Wider main lobes buy lower sidelobes. Rectangular leaks most, Blackman least, Hann is the usual compromise.

**推導或例題 Derivation / worked example**：50 Hz 工頻比 EEG alpha 強 40 dB 時，矩形窗洩漏會淹沒 alpha，Blackman 則可分離。

Derivation / worked example: When 50 Hz mains is 40 dB stronger than EEG alpha, leakage from a rectangular window will swamp the alpha, whereas Blackman can separate them.

**真實案例 Real case**：睡眠監測裝置以 Hann 窗加功率譜估計做分期，是業界常規。

Real case: Sleep-monitoring devices using a Hann window with power-spectrum estimation for staging are industry routine.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check: Without looking, summarise in a single sentence what goes into this window comparison, what comes out, and which assumption is weakest; if that fails, revisit the worked example instead of the conclusion.

**常見誤解 Common misconception**：讀「窗函數取捨表」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: When reading about the window-function trade-off table, the usual errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under a model's ideal conditions straight into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion — temperature, concentration, sampling rate, sample size or material batch — because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold off is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension: Compare this topic, the window-function trade-off table, against the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counter-example: what experimental result, if it appeared, would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recompute the result, and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 3：STFT 與癲癇棘波

**中文講解**：棘波寬約 70 ms、慢波約 200 ms。窗太長抹掉棘波時序，太短分不清頻帶。多解析度小波因此在癲癇偵測占優。

Chinese explanation: A spike is about 70 ms wide and a slow wave about 200 ms. Too long a window erases the timing of the spike, while too short a window cannot distinguish frequency bands. Multiresolution wavelets therefore have the advantage in epilepsy detection.

**English**：Short windows localise spikes, long windows resolve bands; wavelet methods adapt scale to event duration.

**推導或例題 Derivation / worked example**：fs=256 Hz、窗 256 點即 1 s，Δf=1 Hz 但時間定位 ±0.5 s；窗 64 點 Δf=4 Hz、定位 ±0.125 s。

Derivation / worked example: With fs=256 Hz, a 256-point window is 1 s, giving Δf=1 Hz but time localisation of ±0.5 s; a 64-point window gives Δf=4 Hz and localisation of ±0.125 s.

**真實案例 Real case**：自動癲癇警報以時頻特徵加分類器，延遲與誤報率是臨床門檻。

Real case: Automatic epilepsy alarms use time-frequency features with a classifier, and latency and false-alarm rate are the clinical thresholds.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check: Shut the material and say in one sentence what the STFT analysis takes in, what it produces, and where its assumption is most fragile; if you cannot, return to the derivation, not the final line.

**常見誤解 Common misconception**：讀「STFT 與癲癇棘波」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: When reading about STFT and epileptic spikes, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under a model's ideal conditions straight into clinical or experimental conditions. The remedy is to cite the conditions whenever you cite a conclusion — temperature, concentration, sampling rate, sample size or material batch — because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold off is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension: Set this topic, STFT and epileptic spikes, against the five mental models above, identifying which model it mainly depends on and where it revises that model. Next, devise a counter-example: what experimental result, if it appeared, would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recompute the result, and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 4：收斂域決定訊號

**中文講解**：同一代數式 1/(s−2) 配不同收斂域是不同訊號：右半收斂域對應因果增長指數，左半對應反因果衰減。只寫變換式不寫收斂域等於沒寫完。

Chinese explanation: The same algebraic expression 1/(s−2) with different regions of convergence is a different signal: a right-half-plane region of convergence corresponds to a causal growing exponential, and a left-half-plane region to an anti-causal decaying one. Writing the transform without the region of convergence is leaving it unfinished.

**English**：The region of convergence distinguishes causal from anti-causal signals sharing one algebraic expression.

**推導或例題 Derivation / worked example**：x(t)=e^{2t}u(−t) 的收斂域 Re(s) 小於 2；x(t)=−e^{2t}u(t) 的收斂域 Re(s) 大於 2。

Derivation / worked example: The region of convergence of x(t)=e^{2t}u(−t) is Re(s) less than 2; the region of convergence of x(t)=−e^{2t}u(t) is Re(s) greater than 2.

**真實案例 Real case**：控制系統以極點與收斂域判斷穩定，藥物動力學同理。

Real case: Control systems judge stability from poles and the region of convergence, and pharmacokinetics does the same.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check: From memory, give this topic's input, output and most vulnerable assumption in one sentence; inability to do so means re-reading the derivation on regions of convergence rather than its conclusion.

**常見誤解 Common misconception**：讀「收斂域決定訊號」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: When reading about the region of convergence determining the signal, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under a model's ideal conditions straight into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion — temperature, concentration, sampling rate, sample size or material batch — because numbers without conditions cannot be compared. A further misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold off is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension: Set this topic, the region of convergence determining the signal, against the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counter-example: what experimental result, if it appeared, would make you abandon the current explanation? Being able to state the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Lastly, double or halve one constant in the derivation and recompute the result, and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 5：混疊的臨床偵查

**中文講解**：譜峰恰在奈奎斯特或隨取樣率移動，就是混疊的指紋。驗證法：改取樣率重錄，真峰不動、假峰移動；或加類比低通看峰是否消失。

Chinese explanation: A spectral peak exactly at Nyquist, or one that moves with the sampling rate, is the fingerprint of aliasing. Verification: re-record with a changed sampling rate — a true peak does not move while a false peak does — or add an analogue low-pass filter and see whether the peak disappears.

**English**：A peak exactly at Nyquist or moving with sampling rate is an aliasing fingerprint; changing fs separates true from false peaks.

**推導或例題 Derivation / worked example**：fs=250 Hz 時 200 Hz 肌電混疊為 |200−250|=50 Hz，偽裝成工頻干擾。

Derivation / worked example: When fs=250 Hz, 200 Hz electromyographic activity aliases to |200−250|=50 Hz, masquerading as mains interference.

**真實案例 Real case**：早期數位 EEG 因抗混疊不足把肌電誤判為腦電活動，教訓寫入儀器標準。

Real case: Early digital EEG, through insufficient anti-aliasing, mistook electromyographic activity for brain electrical activity, a lesson written into instrument standards.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

Self-check: Close the book and state, in one sentence, the input, output and most fragile assumption of this aliasing check; if you cannot, re-read the derivation section instead of the concluding sentence.

**常見誤解 Common misconception**：讀「混疊的臨床偵查」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

Common misconception: When reading about the clinical investigation of aliasing, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under a model's ideal conditions straight into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion — temperature, concentration, sampling rate, sample size or material batch — because numbers without conditions are not comparable. Another misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold off is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

Extension: Set this topic, the clinical investigation of aliasing, against the five mental models above, identifying which model it mainly depends on and where it revises that model. Then think of a counter-example: what experimental result, if it appeared, would make you abandon the current explanation? Stating the overturning condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to twice or half its value, recompute the result, and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

## 原題全卷與計分 Original Quiz and Scoring

### 選擇題（10 題，每題 2 分）

1. DFT 樣本數：A N/2、B N、C N−1、D 2N。答案 B。
  Number of DFT samples: A N/2, B N, C N−1, D 2N. Answer B.
2. 200 Hz 訊號最低取樣：A 100、B 200、C 400、D 500 Hz。答案 C，實務取 D 留過渡帶。
  Minimum sampling for a 200 Hz signal: A 100, B 200, C 400, D 500 Hz. Answer C; in practice choose D to leave a transition band.
3. FFT 複雜度：A O(N)、B O(N log N)、C O(N²)、D O(log N)。答案 B。
  FFT complexity: A O(N), B O(N log N), C O(N²), D O(log N). Answer B.
4. 零填充：A 增真解析度、B 減真解析度、C 只加密格點、D 無影響。答案 C。
  Zero padding: A increases true resolution, B decreases true resolution, C only densifies the grid points, D has no effect. Answer C.
5. cos(πn/2) 的 DTFT：A 連續且週期 2π、B 離散週期 π、C 離散週期 2π、D 連續非週期。答案 A。
  DTFT of cos(πn/2): A continuous with period 2π, B discrete with period π, C discrete with period 2π, D continuous and non-periodic. Answer A.
6. 主瓣最寬旁瓣最低：A 矩形、B Hann、C Hamming、D Blackman。答案 D。
  Widest main lobe and lowest sidelobes: A rectangular, B Hann, C Hamming, D Blackman. Answer D.
7. STFT 窗長增加：A 時間佳頻率差、B 頻率佳時間差、C 皆佳、D 皆差。答案 B。
  Increasing the STFT window length: A good time resolution and poor frequency resolution, B good frequency resolution and poor time resolution, C both good, D both poor. Answer B.
8. H(s)=1/(s+2) 極點：A +2、B −2、C 0、D 2j。答案 B。
  Pole of H(s)=1/(s+2): A +2, B −2, C 0, D 2j. Answer B.
9. e^{-3t}u(t) 收斂域：A Re 大於 3、B Re 小於 −3、C Re 大於 −3、D 介於 −3 與 3。答案 C。
  Region of convergence of e^{-3t}u(t): A Re greater than 3, B Re less than −3, C Re greater than −3, D between −3 and 3. Answer C.
10. 250 Hz 取樣見 125 Hz 峰：A 真振盪、B 混疊、C 直流偏移、D 量化噪聲。答案 B。
  A 125 Hz peak seen when sampling at 250 Hz: A a true oscillation, B aliasing, C a DC offset, D quantisation noise. Answer B.

### 簡答題（5 題，每題 4 分）

1. CT 到 DT 頻率映射，50 Hz 以 200 Hz 取樣的 ω。
  The CT-to-DT frequency mapping, and ω for 50 Hz sampled at 200 Hz.
2. 實訊號共軛對稱的物理意義與證明。
  The physical meaning and proof of conjugate symmetry for a real signal.
3. 神經放電 50 次/秒、頻率解析度 5 Hz 所需記錄長度。
  Neural firing at 50 times per second, and the record length required for a frequency resolution of 5 Hz.
4. e^{2t}u(−t) 收斂域為何在極點左側。
  Why the region of convergence of e^{2t}u(−t) lies to the left of the pole.
5. 4 點 DFT、fs=1000 Hz 的 bin 頻率（注意原文此題答案有誤，以本版詳解為準）。
  The bin frequencies of a 4-point DFT with fs=1000 Hz (note that the original answer to this question was wrong; the worked solution in this version governs).

### 是非題（5 題，每題 1 分）

1. 週期訊號的 CTFT 是連續譜。（非：線譜衝激）
  The CTFT of a periodic signal is a continuous spectrum. (False: a line spectrum of impulses.)
2. 零填充 N 到 2N 使解析度減半。（非：真解析度不變）
  Zero padding from N to 2N halves the resolution. (False: the true resolution is unchanged.)
3. DTFT 週期 2π 且 DFT 非週期。（前真後需修正：DFT 以 N 週期延伸）
  The DTFT has period 2π and the DFT is non-periodic. (The first part is true; the second needs correction: the DFT is extended periodically with period N.)
4. 幅度譜圖可逆重建原訊號。（非：丟相位）
  The original signal can be reversibly reconstructed from a magnitude-spectrum plot. (False: phase is discarded.)
5. s=0 極點對應直流無窮增益。（是：積分器）
  A pole at s=0 corresponds to infinite DC gain. (True: an integrator.)

### 等級表

| 分數 | 等級 | 意義 |
|---|---|---|
| 40–45 | A | 可進 Week 9 濾波 |
| 32–39 | B | 複習錯題 |
| 24–31 | C | 重讀筆記與 code lab |
| 24 以下 | D | 先補 Week 8 再前進 |

## 圖解總覽 Diagrams（五種不同類型）

### 圖 1：作答流程 flowchart

```mermaid
flowchart LR
 A[限時作答] --> B[對照詳解]
 B --> C[錯誤分類]
 C --> D[重做錯題]
 D --> E[進Week9]
```

### 圖 2：取樣與混疊 sequence

```mermaid
sequenceDiagram
 participant S as 類比訊號
 participant F as 抗混疊濾波
 participant A as 取樣器
 participant X as DFT
 S->>F: 含高頻成分
 F->>A: 限制頻寬
 A->>X: 離散序列
 X-->>S: 頻譜判讀
```

### 圖 3：極點穩定 state

```mermaid
stateDiagram-v2
 [*] --> 左半平面
 左半平面 --> 穩定衰減
 [*] --> 右半平面
 右半平面 --> 不穩定增長
 [*] --> 虛軸
 虛軸 --> 持續振盪
```

### 圖 4：自測排程 gantt

```mermaid
gantt
 title Week8 自測
 dateFormat YYYY-MM-DD
 section 作答
 選擇與是非 :a1, 2026-02-23, 1d
 簡答 :a2, after a1, 1d
 section 訂正
 詳解與重做 :a3, after a2, 2d
```

### 圖 5：傅立葉概念 mindmap

```mermaid
mindmap
 root((傅立葉分析))
  變換
   CTFT
   DTFT
   DFT與FFT
  取樣
   奈奎斯特
   混疊
  時頻
   STFT
   窗函數
  拉普拉斯
   極點
   收斂域
```

## 詳解 1–10 Worked Solutions

每題先重述要找的量，再列步驟與單位檢查，最後給結論。單位對不上時，答案幾乎必然錯誤——先修單位，再修數字。

For each question, first restate the quantity to be found, then set out the steps and a unit check, and finally give the conclusion. When the units do not match, the answer is almost certainly wrong — fix the units first, then the numbers.

### 詳解 1

**題目重述 Restatement**：DFT 樣本數

Restatement: Number of DFT samples

**步驟 Steps**：

- N 點 DFT 得 N 個複數樣本 k=0 至 N−1
  An N-point DFT gives N complex samples, k=0 to N−1.
- 實訊號共軛對稱，獨立約 N/2+1 個
  For a real signal there is conjugate symmetry, with about N/2+1 independent samples.
- 完整輸出仍是 N 點
  The complete output is still N points.

**結論 Answer**：B：N 個樣本。

Answer: B: N samples.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: Write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute or as a percentage) as a cross-check. When the two routes differ by more than a factor of two, first look for a missed conversion or an activation/background subtraction, and do not rush to change the conclusion. Marks lost in examinations and laboratory reports are mostly not conceptual errors but errors of units, exponents or denominator definition, and this step intercepts most of them.

### 詳解 2

**題目重述 Restatement**：最低取樣率

Restatement: Minimum sampling rate

**步驟 Steps**：

- 奈奎斯特要求 fs 大於 2×200=400 Hz
  Nyquist requires fs greater than 2×200=400 Hz.
- 等於 400 是理論下限
  Equality at 400 is the theoretical lower bound.
- 實務 500 Hz 給抗混疊濾波過渡帶
  In practice 500 Hz gives the anti-aliasing filter a transition band.

**結論 Answer**：C：400 Hz 下限，實務更高。

Answer: C: a 400 Hz lower bound, and higher in practice.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: for minimum sampling rate, state the answer's units completely and compare them with what was asked, then estimate the size again by a second path — per unit, per minute or in percent — to cross-check it. A discrepancy over a factor of two usually means a missed conversion or background subtraction, so look there before revising the conclusion. Most examination and report deductions arise from units, powers or denominator definitions rather than concepts, which is why this step intercepts most errors.

### 詳解 3

**題目重述 Restatement**：FFT 複雜度

Restatement: FFT complexity

**步驟 Steps**：

- 樸素 DFT 為 N²
  The naive DFT is N².
- 分治遞迴得 N log2 N
  Divide-and-conquer recursion gives N log2 N.
- N=1024：10240 對 1048576，約百倍
  For N=1024: 10240 versus 1048576, about a hundredfold difference.

**結論 Answer**：B：O(N log N)。

Answer: B: O(N log N).

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check for this fft complexity question: write the units out in full and match them against the quantity requested, then cross-check the order of magnitude by an independent route, such as per unit, per minute or as a percentage. If the two routes differ by more than twofold, hunt first for a missed conversion or an activation/background subtraction rather than hurrying to alter the conclusion. In examinations and laboratory reports most lost marks come not from concepts but from units, exponents or denominator definitions, and this check catches the majority of them.

### 詳解 4

**題目重述 Restatement**：零填充

Restatement: Zero padding

**步驟 Steps**：

- 真解析度 Δf=1/T 由原長度決定
  The true resolution Δf=1/T is determined by the original length.
- 補零只加密格點、內插譜形
  Padding with zeros only densifies the grid points and interpolates the spectral shape.
- 兩近峰補零仍分不開
  Two close peaks still cannot be separated by zero padding.

**結論 Answer**：C：只改善格點密度。

Answer: C: it only improves grid density.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: for zero padding, state the answer's units completely and compare them with what was asked, then estimate the size again by a second path — per unit, per minute or in percent — to cross-check it. A discrepancy over a factor of two usually means a missed conversion or background subtraction, so look there before revising the conclusion. Most examination and report deductions arise from units, powers or denominator definitions rather than concepts, which is why this step intercepts most errors.

### 詳解 5

**題目重述 Restatement**：DTFT 性質

Restatement: DTFT properties

**步驟 Steps**：

- DTFT 對 ω 連續且週期 2π
  The DTFT is continuous in ω and periodic with period 2π.
- cos(πn/2) 在 ω=±π/2 有衝激
  cos(πn/2) has impulses at ω=±π/2.
- 衝激存在不改變函數的連續週期性質
  The presence of impulses does not change the function's continuous, periodic character.

**結論 Answer**：A：連續、週期 2π。

Answer: A: continuous, with period 2π.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check for this dtft properties question: write the units out in full and match them against the quantity requested, then cross-check the order of magnitude by an independent route, such as per unit, per minute or as a percentage. If the two routes differ by more than twofold, hunt first for a missed conversion or an activation/background subtraction rather than hurrying to alter the conclusion. In examinations and laboratory reports most lost marks come not from concepts but from units, exponents or denominator definitions, and this check catches the majority of them.

### 詳解 6

**題目重述 Restatement**：窗函數

Restatement: Window functions

**步驟 Steps**：

- 矩形主瓣最窄旁瓣 −13 dB 最高
  The rectangular window has the narrowest main lobe and the highest sidelobes, −13 dB.
- Blackman 主瓣最寬旁瓣約 −58 dB 最低
  Blackman has the widest main lobe and the lowest sidelobes, about −58 dB.
- 取捨不可兼得
  The trade-off cannot be had both ways.

**結論 Answer**：D：Blackman。

Answer: D: Blackman.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: for window functions, state the answer's units completely and compare them with what was asked, then estimate the size again by a second path — per unit, per minute or in percent — to cross-check it. A discrepancy over a factor of two usually means a missed conversion or background subtraction, so look there before revising the conclusion. Most examination and report deductions arise from units, powers or denominator definitions rather than concepts, which is why this step intercepts most errors.

### 詳解 7

**題目重述 Restatement**：STFT 窗長

Restatement: STFT window length

**步驟 Steps**：

- Δf=fs/nperseg，窗長增則 Δf 減
  Δf=fs/nperseg, so as window length increases Δf decreases.
- Δt=nperseg/fs，窗長增則時間定位差
  Δt=nperseg/fs, so as window length increases time localisation worsens.
- 不確定性原理的直接結果
  This is a direct result of the uncertainty principle.

**結論 Answer**：B：頻率佳、時間差。

Answer: B: good frequency resolution, poor time resolution.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check for this stft window length question: write the units out in full and match them against the quantity requested, then cross-check the order of magnitude by an independent route, such as per unit, per minute or as a percentage. If the two routes differ by more than twofold, hunt first for a missed conversion or an activation/background subtraction rather than hurrying to alter the conclusion. In examinations and laboratory reports most lost marks come not from concepts but from units, exponents or denominator definitions, and this check catches the majority of them.

### 詳解 8

**題目重述 Restatement**：極點位置

Restatement: Pole position

**步驟 Steps**：

- 分母 s+2=0 得 s=−2
  Setting the denominator s+2=0 gives s=−2.
- 左半平面，h(t)=e^{-2t}u(t) 衰減
  It is in the left half-plane, and h(t)=e^{-2t}u(t) decays.
- BIBO 穩定
  It is BIBO stable.

**結論 Answer**：B：s=−2，穩定。

Answer: B: s=−2, stable.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: for pole position, state the answer's units completely and compare them with what was asked, then estimate the size again by a second path — per unit, per minute or in percent — to cross-check it. A discrepancy over a factor of two usually means a missed conversion or background subtraction, so look there before revising the conclusion. Most examination and report deductions arise from units, powers or denominator definitions rather than concepts, which is why this step intercepts most errors.

### 詳解 9

**題目重述 Restatement**：收斂域

Restatement: Region of convergence

**步驟 Steps**：

- 積分 0 到無窮 e^{-(s+3)t} dt
  The integral from 0 to infinity of e^{-(s+3)t} dt.
- 收斂需 Re(s+3) 大於 0
  Convergence requires Re(s+3) greater than 0.
- 即 Re(s) 大於 −3，極點右側
  That is, Re(s) greater than −3, to the right of the pole.

**結論 Answer**：C：Re(s) 大於 −3。

Answer: C: Re(s) greater than −3.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check for this region of convergence question: write the units out in full and match them against the quantity requested, then cross-check the order of magnitude by an independent route, such as per unit, per minute or as a percentage. If the two routes differ by more than twofold, hunt first for a missed conversion or an activation/background subtraction rather than hurrying to alter the conclusion. In examinations and laboratory reports most lost marks come not from concepts but from units, exponents or denominator definitions, and this check catches the majority of them.

### 詳解 10

**題目重述 Restatement**：125 Hz 尖峰

Restatement: The 125 Hz sharp peak

**步驟 Steps**：

- 奈奎斯特為 125 Hz，峰恰在此處可疑
  Nyquist is 125 Hz, and a peak exactly there is suspicious.
- 高頻偽影混疊至此或工頻諧波
  A high-frequency artefact has aliased to this point, or it is a mains harmonic.
- 改取樣率或加低通驗證
  Verify by changing the sampling rate or adding a low-pass filter.

**結論 Answer**：B：最可能混疊，須驗證。

Answer: B: most likely aliasing, and it must be verified.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

Unit and magnitude check: for the 125 hz sharp peak, state the answer's units completely and compare them with what was asked, then estimate the size again by a second path — per unit, per minute or in percent — to cross-check it. A discrepancy over a factor of two usually means a missed conversion or background subtraction, so look there before revising the conclusion. Most examination and report deductions arise from units, powers or denominator definitions rather than concepts, which is why this step intercepts most errors.

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

When revising, do not re-read section by section; instead walk along a single causal chain: first use the five mental models to predict the system's behaviour, then use the three fundamental disagreements to check which contested assumptions the prediction depends on, then use the calculations of the ten deep questions to turn the prediction into numbers, and finally return to the real cases in the Deep Dives to see how the numbers are rewritten in reality by noise, individual differences and measurement limits. Being able to walk this whole chain, and at each step to say “if the assumption is wrong, in which direction and by how much will the conclusion be biased”, is the evidence of having reached this week's standard.

**串連 1（頻域即另一種座標 Fourier duality）**：機制的核心是「訊號在時域與頻域是同一資訊的兩種座標，摺積在頻域變乘法」。它給出的可核查數字是「時域寬與頻域寬成反比：1 ms 棘波頻寬約 1 kHz 量級」。
在應用上它支撐「濾波設計、ECG 噪聲分離、影像重建的頻率編碼」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：非平穩訊號的整段傅立葉譜會抹掉事件時序。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 1 (Fourier duality)**: In this link, the core of the mechanism is “a signal in the time domain and in the frequency domain is the same information in two coordinate systems, and convolution becomes multiplication in the frequency domain”. The verifiable number it gives is “time-domain width and frequency-domain width are inversely related: a 1 ms spike has a bandwidth of roughly the 1 kHz order”. In application it supports “filter design, ECG noise separation, and frequency encoding in image reconstruction”. When revising, recompute that number by hand once, and write down its most fragile assumption: the whole-record Fourier spectrum of a non-stationary signal erases the timing of events. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

**串連 2（取樣定理 Sampling theorem）**：機制的核心是「取樣率大於兩倍最高頻時資訊無損，否則混疊不可逆」。它給出的可核查數字是「fs=250 Hz 時奈奎斯特 125 Hz，125 Hz 峰值高度可疑」。
在應用上它支撐「EEG、ECG、超音波與 MRI 的取樣規格制定」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：真實抗混疊濾波非理想，須留過渡帶而非貼著奈奎斯特。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 2 (the sampling theorem)**: In this link, the core of the mechanism is “when the sampling rate exceeds twice the highest frequency the information is lossless; otherwise aliasing is irreversible”. The verifiable number it gives is “when fs=250 Hz the Nyquist frequency is 125 Hz, and a peak at 125 Hz is highly suspicious”. In application it supports “setting sampling specifications for EEG, ECG, ultrasound and MRI”. When revising, recompute that number by hand once, and write down its most fragile assumption: real anti-aliasing filters are not ideal, so a transition band must be left rather than sampling right up against Nyquist. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

**串連 3（FFT 讓頻譜變便宜 Fast Fourier transform）**：機制的核心是「分治把 O(N²) 降到 O(N log N)，即時頻譜分析成為可能」。它給出的可核查數字是「N=1024 時約 10240 對 1048576 次運算，約百倍加速」。
在應用上它支撐「即時心律監測、聽力裝置、影像重建加速」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：FFT 假設週期延伸，邊界不連續造成洩漏。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 3 (the fast Fourier transform making spectra cheap)**: In this link, the core of the mechanism is “divide and conquer reduces O(N²) to O(N log N), making real-time spectral analysis possible”. The verifiable number it gives is “for N=1024 there are about 10240 versus 1048576 operations, roughly a hundredfold speed-up”. In application it supports “real-time cardiac-rhythm monitoring, hearing devices, and acceleration of image reconstruction”. When revising, recompute that number by hand once, and write down its most fragile assumption: the FFT assumes periodic extension, and a discontinuity at the boundary causes leakage. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

**串連 4（時頻不確定性 Time-frequency uncertainty）**：機制的核心是「時間定位與頻率解析度乘積有下限，窗長是取捨旋鈕」。它給出的可核查數字是「窗長加倍：頻率解析度加倍、時間解析度減半」。
在應用上它支撐「癲癇棘波偵測、語音與心音分析、睡眠分期」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：不確定性下限不可突破，只能選形狀如小波多解析度。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 4 (time-frequency uncertainty)**: In this link, the core of the mechanism is “the product of time localisation and frequency resolution has a lower bound, and window length is the trade-off knob”. The verifiable number it gives is “doubling the window length doubles frequency resolution and halves time resolution”. In application it supports “epileptic spike detection, speech and heart-sound analysis, and sleep staging”. When revising, recompute that number by hand once, and write down its most fragile assumption: the uncertainty lower bound cannot be broken; one can only choose its shape, as in wavelet multiresolution. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

**串連 5（拉普拉斯與穩定性 Laplace and stability）**：機制的核心是「極點位置決定衰減與振盪，收斂域區分因果與反因果同式異義」。它給出的可核查數字是「極點 s=−2 對應 e^{-2t} 衰減，時間常數 0.5 s」。
在應用上它支撐「生理系統傳遞函數、藥物動力學、控制設計」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：線性模型忽略飽和與時變參數。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 5 (Laplace and stability)**: In this link, the core of the mechanism is “pole positions determine decay and oscillation, and the region of convergence distinguishes causal from anti-causal meanings of the same expression”. The verifiable number it gives is “a pole at s=−2 corresponds to e^{-2t} decay, with a time constant of 0.5 s”. In application it supports “transfer functions of physiological systems, pharmacokinetics, and control design”. When revising, recompute that number by hand once, and write down its most fragile assumption: a linear model ignores saturation and time-varying parameters. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

### 七日複習排程 Seven-day review plan

| 日 | 任務 | 產出 |
|---|---|---|
| 1 | 重讀五個心智模型 | 每個模型一句話加一個數字 |
| 2 | 三個根本分歧各寫正反論點 | 每方最強論點各三行 |
| 3 | 限時做深度問題 1–5 | 完整計算連單位 |
| 4 | 限時做深度問題 6–10 | 完整計算連單位 |
| 5 | 對照詳解訂正 | 錯誤分類表：概念／單位／算術 |
| 6 | 重做 Deep Dive 例題並改一個常數 | 敏感度分析短段 |
| 7 | 模擬口頭講解十分鐘 | 不看教材講完整條因果鏈 |

錯誤分類比錯誤數量更重要：概念錯誤要回心智模型，單位錯誤要建立檢查清單，算術錯誤要放慢並分行書寫。
把三類錯誤分別統計，你會發現自己的弱點通常集中在一類，針對性修正一週的收益高於盲目刷題一個月。

Classifying errors matters more than counting them: conceptual errors mean going back to the mental models, unit errors mean building a checklist, and arithmetic errors mean slowing down and writing line by line. Tally the three kinds of error separately and you will find your weakness usually concentrated in one kind; a week of targeted correction yields more than a month of blindly grinding through questions.

## 本週收尾 Checklist

- [ ] 限時完成並計分對照等級表
  Complete the quiz under timed conditions and score it against the grade table.
- [ ] 簡答 5 以更正版 bin 對應為準
  For Short-answer Question 5, follow the corrected bin correspondence.
- [ ] 錯題按概念單位算術分類
  Classify wrong answers by concept, units and arithmetic.
- [ ] 窗函數旁瓣數字能默寫
  Be able to write the window sidelobe numbers from memory.
- [ ] 收斂域題目附推導
  Attach the derivation to region-of-convergence questions.

## References 參考文獻

- Fourier 1822, Theorie analytique de la chaleur, Firmin Didot, Paris
- Shannon 1949, Communication in the presence of noise, Proceedings of the IRE 37, 10-21
- Cooley 1965 and Tukey 1965, An algorithm for the machine calculation of complex Fourier series, Mathematics of Computation 19, 297-301
- Gabor 1946, Theory of communication, Journal of the Institution of Electrical Engineers 93, 429-457
- Oppenheim 1997 and Willsky 1997, Signals and Systems, 2nd edition, Prentice Hall
- Proakis 2006 and Manolakis 2006, Digital Signal Processing, 4th edition, Prentice Hall
- Harris 1978, On the use of windows for harmonic analysis with the discrete Fourier transform, Proceedings of the IEEE 66, 51-83

