# Week 7 Readings — Biomedical Signals & Linear Systems (BMED2500)

> **週次 Week**: Week 7（BMED2500）　|　**檔案用途 File purpose**: 註釋閱讀指南 Annotated readings：訊號與線性系統　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)
> **Week**: Week 7 (BMED2500) | **File purpose**: Annotated readings: signals and linear systems | **Language**: Bilingual (Traditional Chinese + English)

## 本週定位與學習目標 Overview and Learning Objectives

本週閱讀指南把四本教材與四篇歷史論文排成一條學習路徑：先用 Oppenheim 與 Willsky 建立連續與離散訊號的語言，再用 Rangayyan 把語言用到心電、腦電與血壓，最後回讀 Nyquist、Shannon 與 Hodgkin–Huxley 的原典，看取樣定理與動作電位模型如何誕生。原文所列 Bracewell 1956 年「Radio Astronomy」與摺積的關聯較弱，閱讀時應以其傅立葉變換專著的脈絡理解，不要把該條目當作摺積定理的出處。

This week's reading guide arranges four textbooks and four historical papers into one learning path: first use Oppenheim and Willsky to build the language of continuous and discrete signals, then use Rangayyan to apply that language to the electrocardiogram, electroencephalogram and blood pressure, and finally reread the original works of Nyquist, Shannon and Hodgkin-Huxley to see how the sampling theorem and the action-potential model were born. The connection in the original list between Bracewell's 1956 "Radio Astronomy" and convolution is rather weak; when reading, understand it in the context of his Fourier-transform monograph, and do not treat that entry as the source of the convolution theorem.

This guide sequences textbooks and primary papers so that definitions come before applications: classify signals, master convolution and LTI systems, then read the sampling theorem and the Hodgkin-Huxley model in the original.

完成本份教材後，你應該能夠：

After completing this material, you should be able to:

1. 分類連續／離散、週期／非週期、能量／功率訊號
   Classify continuous/discrete, periodic/aperiodic, and energy/power signals.
2. 計算摺積積分與摺積和並解釋其物理意義
   Compute the convolution integral and convolution sum and explain their physical meaning.
3. 判斷線性、時不變、因果與 BIBO 穩定
   Determine linearity, time invariance, causality and BIBO stability.
4. 寫出傅立葉級數並說明 Dirichlet 條件與 Gibbs 現象
   Write out a Fourier series and explain the Dirichlet conditions and the Gibbs phenomenon.
5. 把 ECG、神經棘波、血壓、EEG 對應到訊號模型
   Map ECG, neural spikes, blood pressure and EEG onto signal models.

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

Suggested way to read: first read the mental models to build intuition, then do the deep questions, and only finally compare with the worked solutions; if you skip the derivations and memorise answers directly, you will fail as soon as the exam changes the numbers.

## 術語對照表 Bilingual Glossary

| 中文術語 | English term | 一句定義 One-line definition |
|---|---|---|
| 連續時間訊號 | continuous-time signal | 自變量連續的訊號 x(t) |
| 離散時間訊號 | discrete-time signal | 只在整數點定義的 x[n] |
| 線性時不變系統 | LTI system | 滿足疊加與時移不變的系統 |
| 摺積 | convolution | 輸入與衝激響應的疊加積分 |
| 衝激響應 | impulse response | 系統對單位衝激的輸出 h(t) |
| 單位階躍 | unit step | t 大於等於零為一的訊號 |
| 傅立葉級數 | Fourier series | 週期訊號的諧波分解 |
| 取樣定理 | sampling theorem | 取樣率須大於兩倍最高頻率 |
| 因果性 | causality | 輸出只依賴現在與過去輸入 |
| BIBO 穩定 | BIBO stability | 有界輸入必產生有界輸出 |
| 能量訊號 | energy signal | 總能量有限、平均功率為零 |
| 功率訊號 | power signal | 平均功率有限非零 |

## 5 個核心心智模型 Five Core Mental Models

心智模型不是口號，而是專家用來預測與除錯的壓縮版理論：每個模型都標明提出者與年份、運作機制、
在生物醫學工程的應用，以及可核查的具體數字。數字是模型的「指紋」，記住數量級比記住小數位重要。

A mental model is not a slogan but a compressed theory that experts use to predict and debug: each model states its proposer and year, its operating mechanism, its application in biomedical engineering, and verifiable concrete numbers. The numbers are the model's "fingerprint"; remembering the order of magnitude matters more than remembering decimal places.

### 心智模型 1：LTI 與摺積 LTI and convolution

- **學者與年份 Scholar and year**：Oppenheim 1997 與 Willsky 1997 系統化 LTI 理論於教科書
  **Scholar and year**: Oppenheim 1997 and Willsky 1997 systematised LTI theory in a textbook.
- **機制 Mechanism**：任何輸入可分解為衝激的疊加，輸出即衝激響應的疊加，摺積因此完整刻畫 LTI 系統
  **Mechanism**: Any input can be decomposed into a superposition of impulses, and the output is then the superposition of impulse responses, so convolution completely characterises an LTI system.
- **BME 應用 Application**：ECG 濾波器、心臟起搏器感測、超音波脈衝響應去摺積
  **BME application**: ECG filters, cardiac pacemaker sensing, and deconvolution of the ultrasound pulse response.
- **具體數字 Key numbers**：h(t) 一個函數決定全部輸入輸出關係；因果穩定要求 h 絕對可積
  **Key numbers**: The single function h(t) determines the entire input-output relationship; causal stability requires h to be absolutely integrable.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it**: When you meet a new problem, first ask "what direction and what order of magnitude does this model predict?", then decide what to measure or compute; if the result deviates from the prediction by more than an order of magnitude, check the assumptions before suspecting the instrument.
- **失效邊界 Where it fails**：生理系統多為非線性時變，LTI 只是工作點附近的近似
  **Where it fails**: Physiological systems are mostly nonlinear and time-varying; LTI is only an approximation near an operating point.
- **證據鏈 Evidence chain**：支持「LTI 與摺積 LTI and convolution」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（h(t) 一個函數決定全部輸入輸出關係；因果穩定要求 h 絕對可積），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: The evidence supporting "LTI and convolution" is not a single experiment but a closed loop of measurement, perturbation and prediction: first measure the key numbers (the single function h(t) determines the entire input-output relationship; causal stability requires h to be absolutely integrable), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally validate with new data that played no part in building the model. When reading the literature, label each paper as measurement, perturbation or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。ECG 濾波器、心臟起搏器感測、超音波脈衝響應去摺積 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: When turning the model into an engineering specification, write the target value, the allowable deviation and the failure-detection method together. For example, do not merely write "improve performance"; state under what measurement conditions, from which number to which number, and by what sensing or assay it will be confirmed. Applications such as ECG filters, cardiac pacemaker sensing and deconvolution of the ultrasound pulse response work precisely because they turn the mechanism into a measurable specification.

### 心智模型 2：取樣與混疊 Sampling and aliasing

- **學者與年份 Scholar and year**：Nyquist 1928 奠基、Shannon 1949 完整證明取樣定理
  **Scholar and year**: Nyquist 1928 laid the foundation, and Shannon 1949 gave the complete proof of the sampling theorem.
- **機制 Mechanism**：頻帶受限訊號以高於兩倍最高頻取樣可完美重建，否則高頻摺疊成假低頻
  **Mechanism**: A band-limited signal sampled above twice its highest frequency can be perfectly reconstructed; otherwise high frequencies fold into false low frequencies.
- **BME 應用 Application**：ECG 取樣 250–1000 Hz、EEG 256 Hz 起、血壓波形取樣設計
  **BME application**: ECG sampling at 250-1000 Hz, EEG from 256 Hz upward, and blood-pressure waveform sampling design.
- **具體數字 Key numbers**：ECG 診斷頻寬 0.05–150 Hz，取樣至少 300 Hz，實務 500 Hz
  **Key numbers**: The ECG diagnostic bandwidth is 0.05-150 Hz, so sampling must be at least 300 Hz, and 500 Hz in practice.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it**: Faced with a new problem, ask first what direction and order of magnitude the model predicts, and only then decide what to measure or calculate; a result more than tenfold away from the prediction should send you to the assumptions, not first to the instrument.
- **失效邊界 Where it fails**：真實訊號非嚴格頻帶受限，抗混疊濾波器必須先行
  **Where it fails**: Real signals are not strictly band-limited, so an anti-aliasing filter must come first.
- **證據鏈 Evidence chain**：支持「取樣與混疊 Sampling and aliasing」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（ECG 診斷頻寬 0.05–150 Hz，取樣至少 300 Hz，實務 500 Hz），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: Support for "Sampling and aliasing" comes not from one experiment but from a closed loop of measuring, perturbing and predicting: measure the key numbers first (ECG diagnostic bandwidth 0.05-150 Hz, sampling at least 300 Hz, 500 Hz in practice), next vary a single variable to see if the system moves as the mechanism predicts, and lastly test it on fresh data not used in modelling. Tagging each paper you read as measurement, perturbation or prediction makes the missing evidence obvious at once.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。ECG 取樣 250–1000 Hz、EEG 256 Hz 起、血壓波形取樣設計 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: Translating the model into an engineering specification means stating target value, tolerance and failure detection together. Writing only "improve performance" is not enough; specify the measurement conditions, the starting and ending numbers, and the sensor or assay that will confirm it. Uses like ECG sampling at 250-1000 Hz, EEG from 256 Hz upward, and blood-pressure waveform sampling design succeed because the mechanism has been made into a measurable specification.

### 心智模型 3：傅立葉分解 Fourier decomposition

- **學者與年份 Scholar and year**：Fourier 1822 提出熱傳導的諧波分解
  **Scholar and year**: Fourier 1822 proposed the harmonic decomposition of heat conduction.
- **機制 Mechanism**：週期訊號分解為基頻整數倍諧波，係數大小與相位即頻譜
  **Mechanism**: A periodic signal decomposes into harmonics at integer multiples of the fundamental frequency; the coefficient magnitudes and phases are the spectrum.
- **BME 應用 Application**：心率變異頻譜、EEG 頻帶功率、呼吸率萃取
  **BME application**: Heart-rate-variability spectra, EEG band power, and respiratory-rate extraction.
- **具體數字 Key numbers**：心跳 1 Hz 的 ECG 諧波延伸至約 40 Hz 才刻畫 QRS 銳邊
  **Key numbers**: For a heartbeat of 1 Hz, the ECG harmonics extend to about 40 Hz before they capture the sharp edge of the QRS.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it**: For any new problem, begin by asking which direction and which order of magnitude this model predicts, then choose what to measure or compute; if the outcome is off by over an order of magnitude, inspect the assumptions before doubting the apparatus.
- **失效邊界 Where it fails**：有限長度截斷造成頻譜洩漏，需加窗並付出解析度代價
  **Where it fails**: Finite-length truncation causes spectral leakage, requiring windowing at a cost in resolution.
- **證據鏈 Evidence chain**：支持「傅立葉分解 Fourier decomposition」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（心跳 1 Hz 的 ECG 諧波延伸至約 40 Hz 才刻畫 QRS 銳邊），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: What backs "Fourier decomposition" is not a lone experiment but a three-part loop of measurement, perturbation and prediction: first obtain the key numbers (the harmonics of a 1 Hz heartbeat ECG extend to about 40 Hz to capture the sharp QRS edge), then alter one variable and check whether the system shifts in the predicted direction, and finally confirm with new data excluded from model building. Classify every paper as measurement, perturbation or prediction and the evidence gap becomes immediately visible.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。心率變異頻譜、EEG 頻帶功率、呼吸率萃取 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: To convert the model into an engineering specification, give the target, the permitted deviation and how failure will be detected, all at once. Instead of just "improve performance", write under what measurement conditions, from what number to what number, and confirmed by which sensing or assay. Applications including heart-rate-variability spectra, EEG band power and respiratory-rate extraction hold up exactly because they turn mechanism into measurable specification.

### 心智模型 4：生理訊號即系統輸出 Physiological signals

- **學者與年份 Scholar and year**：Hodgkin 1952 與 Huxley 1952 以電導模型重建動作電位
  **Scholar and year**: Hodgkin 1952 and Huxley 1952 reconstructed the action potential with a conductance model.
- **機制 Mechanism**：膜電流由電壓門控電導決定，棘波是確定性動力系統的輸出而非噪聲
  **Mechanism**: Membrane current is determined by voltage-gated conductances; the spike is the output of a deterministic dynamical system, not noise.
- **BME 應用 Application**：神經介面、功能性電刺激、腦機介面解碼
  **BME application**: Neural interfaces, functional electrical stimulation, and brain-computer interface decoding.
- **具體數字 Key numbers**：棘波約 1 ms、幅度約 100 mV；ECG QRS 約 80 ms、P 波約 100 ms
  **Key numbers**: A spike lasts about 1 ms with amplitude about 100 mV; the ECG QRS is about 80 ms and the P wave about 100 ms.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it**: Start a new problem by asking what direction and order of magnitude the model forecasts, and let that decide what to measure or calculate; when results differ by more than a factor of ten, examine the assumptions rather than blaming the instrument first.
- **失效邊界 Where it fails**：電極介面與運動偽影常主導量測，模型再好也救不回壞訊號
  **Where it fails**: The electrode interface and motion artefacts often dominate the measurement; however good the model, it cannot rescue a bad signal.
- **證據鏈 Evidence chain**：支持「生理訊號即系統輸出 Physiological signals」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（棘波約 1 ms、幅度約 100 mV；ECG QRS 約 80 ms、P 波約 100 ms），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: The case for "Physiological signals as system output" rests on a closed loop of measurement, perturbation and prediction rather than a single experiment: measure the key numbers (spike about 1 ms, amplitude about 100 mV; ECG QRS about 80 ms, P wave about 100 ms), change one variable to see whether the system moves the way the mechanism predicts, and validate on new data that took no part in constructing the model. Labelling papers as measurement, perturbation or prediction as you read reveals straight away where evidence is lacking.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。神經介面、功能性電刺激、腦機介面解碼 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: An engineering specification drawn from the model must carry target value, allowable deviation and failure-detection method together. Do not write merely "improve performance"; state the measurement conditions, the number it moves from and to, and what sensing or assay confirms it. That is why applications such as neural interfaces, functional electrical stimulation and brain-computer interface decoding work: the mechanism becomes a measurable specification.

### 心智模型 5：能量與功率分類 Energy versus power

- **學者與年份 Scholar and year**：Parseval 1799 的等式連結時域能量與頻域能量
  **Scholar and year**: Parseval's 1799 equality links time-domain energy with frequency-domain energy.
- **機制 Mechanism**：有限能量訊號用能量譜、持續週期訊號用功率譜，選錯工具會得無窮大
  **Mechanism**: Finite-energy signals use an energy spectrum and sustained periodic signals a power spectrum; choosing the wrong tool yields infinity.
- **BME 應用 Application**：植入裝置功耗預算、訊號品質指標設計
  **BME application**: Implanted-device power budgets and signal-quality metric design.
- **具體數字 Key numbers**：週期 ECG 平均功率有限但總能量無窮，必須用功率描述
  **Key numbers**: A periodic ECG has finite average power but infinite total energy, so it must be described by power.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it**: With a new problem, first ask "in what direction, and at what order of magnitude, does this model predict?" before deciding what to measure or compute; a deviation exceeding one order of magnitude means checking assumptions before questioning the instrument.
- **失效邊界 Where it fails**：非平穩訊號的平均功率隨時間變，需時頻分析
  **Where it fails**: The average power of a non-stationary signal changes with time, requiring time-frequency analysis.
- **證據鏈 Evidence chain**：支持「能量與功率分類 Energy versus power」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（週期 ECG 平均功率有限但總能量無窮，必須用功率描述），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: Evidence for "Energy versus power classification" is a loop of measurement, perturbation and prediction, not one isolated experiment: first measure the key numbers (a periodic ECG has finite average power but infinite total energy and must be described by power), then perturb a single variable and observe whether the system moves in the mechanism's predicted direction, and finally verify with new data unused in building the model. Mark each paper measurement, perturbation or prediction while reading, and you will see at once where the gap in evidence is.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。植入裝置功耗預算、訊號品質指標設計 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: When the model becomes an engineering specification, include target value, tolerance and failure detection in the same breath. "Improve performance" alone will not do; specify under which measurement conditions, from which figure to which figure, and by what sensor or assay it is verified. Applications like implanted-device power budgets and signal-quality metric design stand because they convert the mechanism into a measurable specification.

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

A disagreement is not a vote on who is right and who is wrong, but different readings of the same body of evidence under different assumptions. Each disagreement gives the strongest argument on each side, and what new evidence could genuinely advance the debate — this is the watershed between research thinking and memorisation thinking.

### 根本分歧 1：連續還是離散先行教學

- **甲方的最強論點 Position A, strongest form**：先連續後離散符合物理直覺，微分方程與拉普拉斯自然銜接
  **Position A, strongest form**: Teaching continuous time before discrete time fits physical intuition, and differential equations connect naturally with the Laplace transform.
- **乙方的最強論點 Position B, strongest form**：先離散更貼近實際數位裝置，學生立刻能寫程式驗證
  **Position B, strongest form**: Teaching discrete time first is closer to real digital devices, and students can immediately write programs to verify.
- **關鍵證據 Decisive evidence**：兩種課綱的學習成效研究無一致結論，關鍵在銜接取樣定理的時點
  **Decisive evidence**: Studies of learning outcomes under the two curricula reach no consistent conclusion; the key is when the sampling theorem is connected in.
- **對 BME 的含義 Implication**：BMED2500 兩者並行，作業應同時給 t 與 n 版本互譯
  **Implication for BME**: BMED2500 runs the two in parallel, and assignments should give both t and n versions for translation between them.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say**: Do not write "both sides have a point" and stop; state under what conditions side A prevails, under what conditions side B prevails, and give a measurable discriminating indicator.

### 根本分歧 2：Gibbs 現象是缺陷還是資訊

- **甲方的最強論點 Position A, strongest form**：9% 過衝被視為截斷誤差，應加窗抑制
  **Position A, strongest form**: The 9% overshoot is regarded as truncation error and should be suppressed by windowing.
- **乙方的最強論點 Position B, strongest form**：過衝位置標示不連續點，是邊緣偵測的訊號來源
  **Position B, strongest form**: The position of the overshoot marks the discontinuity and is a signal source for edge detection.
- **關鍵證據 Decisive evidence**：增加項數過衝幅度不減、只變窄，證明其為不連續的數學簽名
  **Decisive evidence**: Adding terms does not reduce the overshoot amplitude, it only narrows it, proving it is the mathematical signature of a discontinuity.
- **對 BME 的含義 Implication**：影像銳化利用它，ECG 形態分析則要避免它偽造棘波
  **Implication for BME**: Image sharpening exploits it, whereas ECG morphology analysis must avoid it fabricating spikes.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say**: Do not stop at "both sides have merit"; specify the conditions under which A has the advantage and those under which B does, and provide a measurable criterion for telling them apart.

### 根本分歧 3：因果濾波與零相位離線處理

- **甲方的最強論點 Position A, strongest form**：即時監測必須因果，延遲直接影響警報與閉環控制
  **Position A, strongest form**: Real-time monitoring must be causal; delay directly affects alarms and closed-loop control.
- **乙方的最強論點 Position B, strongest form**：離線研究可用零相位雙向濾波保形態，但結果不可部署到即時裝置
  **Position B, strongest form**: Offline research can use zero-phase bidirectional filtering to preserve morphology, but the results cannot be deployed on a real-time device.
- **關鍵證據 Decisive evidence**：同一 ECG 以兩法處理的 QRS 時移與 ST 段差異量測
  **Decisive evidence**: Measurements of QRS time shift and ST-segment differences when the same ECG is processed by the two methods.
- **對 BME 的含義 Implication**：論文方法節必須註明因果性，否則臨床轉譯時效能崩落
  **Implication for BME**: A paper's methods section must state causality, otherwise performance collapses in clinical translation.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say**: Writing "both sides are reasonable" and stopping is not enough; point out when A wins, when B wins, and give a measurable indicator that discriminates between them.

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

Answer independently first, writing down numbers and units, and only then look at the worked solutions that follow. Every question deliberately demands a calculation or a design judgement, because purely qualitative statements cannot expose gaps in understanding.

1. 分類 x(t)=cos(2πt)+cos(3πt) 的週期性並求基本週期。
   Classify the periodicity of x(t)=cos(2πt)+cos(3πt) and find the fundamental period.
2. 計算 u(t) 與 e 的負 t 次方 u(t) 的摺積，寫出分段結果。
   Compute the convolution of u(t) with e to the power of negative t times u(t), and write the piecewise result.
3. 判斷 y(t)=x(t-1)+x(1-t) 的線性、時不變與因果性。
   Determine the linearity, time invariance and causality of y(t)=x(t-1)+x(1-t).
4. ECG 最高頻 150 Hz，取樣率下限與實務建議各多少？說明抗混疊濾波角色。
   The ECG's highest frequency is 150 Hz; what are the lower bound on the sampling rate and the practical recommendation? Explain the role of anti-aliasing filtering.
5. 方波傅立葉級數加項時 Gibbs 過衝如何變化？給出百分比。
   As terms are added to the Fourier series of a square wave, how does the Gibbs overshoot change? Give the percentage.
6. 求 x[n] 為單位脈衝序列的能量與功率，判定訊號類別。
   Find the energy and power of x[n] as a unit impulse sequence, and determine the signal class.
7. 系統 h(t)=e 的負 2t 次方 u(t) 是否 BIBO 穩定？積分證明。
   Is the system h(t)=e to the power of negative 2t times u(t) BIBO stable? Prove it by integration.
8. EEG alpha 頻帶 8–13 Hz 以 100 Hz 取樣是否足夠？若肌電偽影達 200 Hz 呢？
   Is sampling the EEG alpha band of 8-13 Hz at 100 Hz sufficient? What if muscle artefacts reach 200 Hz?
9. 用摺積解釋為何衝激響應足以刻畫 LTI 系統。
   Use convolution to explain why the impulse response suffices to characterise an LTI system.
10. 把血壓波形 120/80 mmHg、心率 1 Hz 建模為傅立葉級數，估計需幾諧波刻畫收縮峰。
   Model a blood-pressure waveform of 120/80 mmHg with heart rate 1 Hz as a Fourier series, and estimate how many harmonics are needed to capture the systolic peak.

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$y(t)=x(t)*h(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)\,d\tau$$

- **變量定義 Variables**：y 輸出；x 輸入；h 衝激響應；τ 積分變量
  **Variables**: y is the output; x is the input; h is the impulse response; τ is the integration variable.
- **數字例 Worked numbers**：x=u(t)、h=e^{-t}u(t) 時 y=(1-e^{-t})u(t)，t=1 得 0.63，呈現一階系統充電曲線
  **Worked numbers**: When x=u(t) and h=e^{-t}u(t), y=(1-e^{-t})u(t), giving 0.63 at t=1, showing the charging curve of a first-order system.

### 方程 2

$$y[n]=\sum_{k=-\infty}^{\infty}x[k]h[n-k]$$

- **變量定義 Variables**：離散摺積和；k 求和指標
  **Variables**: The discrete convolution sum; k is the summation index.
- **數字例 Worked numbers**：x=[1,2]、h=[1,1,1] 得 y=[1,3,3,2]，長度為兩序列長度和減一
  **Worked numbers**: x=[1,2] and h=[1,1,1] give y=[1,3,3,2], whose length is the sum of the two sequence lengths minus one.

### 方程 3

$$x(t)=\sum_{k=-\infty}^{\infty}a_k e^{jk\omega_0 t},\quad \omega_0=2\pi/T$$

- **變量定義 Variables**：a_k 諧波係數；ω0 基頻角頻率；T 週期
  **Variables**: a_k are the harmonic coefficients; ω0 is the fundamental angular frequency; T is the period.
- **數字例 Worked numbers**：T=1 s 心跳 ω0=6.28 rad/s，第 10 諧波為 10 Hz，刻畫 QRS 需至約第 40 諧波
  **Worked numbers**: For a heartbeat with T=1 s, ω0=6.28 rad/s and the 10th harmonic is 10 Hz; capturing the QRS requires up to about the 40th harmonic.

### 方程 4

$$f_s>2f_{max}$$

- **變量定義 Variables**：f_s 取樣率；f_max 訊號最高頻率
  **Variables**: f_s is the sampling rate; f_max is the signal's highest frequency.
- **數字例 Worked numbers**：ECG f_max=150 Hz 需 f_s 大於 300 Hz；EEG 監測至 70 Hz 需大於 140 Hz，實務取 256 Hz
  **Worked numbers**: An ECG with f_max=150 Hz needs f_s greater than 300 Hz; EEG monitored up to 70 Hz needs more than 140 Hz, and 256 Hz is taken in practice.

## Deep Dive 1–5 深度專題

### Deep Dive 1：摺積的翻轉滑動圖像

**中文講解**：把 h 翻轉、平移、相乘、積分四步畫出來，摺積就不再是公式而是重疊面積。離散版同理，輸出每點是輸入與翻轉響應的內積。

**Explanation**: Draw the four steps of flipping h, shifting it, multiplying and integrating, and convolution is no longer a formula but an overlap area. The discrete version is analogous: each output point is the inner product of the input with the flipped response.

**English**：Convolution is flip, shift, multiply and integrate: the output at each instant is the overlap between input history and the reversed impulse response.

**推導或例題 Derivation / worked example**：x 為寬 1 的矩形、h 為寬 1 的矩形，摺積為底寬 2、高 1 的三角形，峰值在重疊最大處。

**Derivation / worked example**: If x is a rectangle of width 1 and h is a rectangle of width 1, their convolution is a triangle of base width 2 and height 1, with its peak where the overlap is greatest.

**真實案例 Real case**：超音波影像是組織反射率與系統點擴散函數的摺積，去摺積可提升解析度但放大噪聲。

**Real case**: An ultrasound image is the convolution of tissue reflectivity with the system's point spread function; deconvolution can improve resolution but amplifies noise.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Close the textbook and state in one sentence this topic's input, output and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「摺積的翻轉滑動圖像」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: The commonest error when reading "The flip-and-slide picture of convolution" is to treat correlation as causation, to treat a mean as the value for every individual, or to carry numbers from a model under ideal conditions straight into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion: temperature, concentration, sampling rate, sample size or material batch; numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; the right direction but tenfold out is, in engineering, simply wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Compare this topic with the five mental models above, pointing out which model it mainly depends on and where it revises that model. Then think of a counterexample: what experimental result would make you abandon the current explanation? Being able to state the falsifying condition in advance is what counts as genuine understanding rather than after-the-fact rationalisation. Finally, change one constant in the derivation to double or half, recompute the result and judge whether the conclusion still holds — this is the smallest version of sensitivity analysis, and something every BME design report should do.

### Deep Dive 2：Dirichlet 條件與收斂

**中文講解**：傅立葉級數在滿足絕對可積、有限極值與有限不連續點時收斂，不連續點收斂到左右極限平均。生理訊號幾乎都滿足，例外是理想化衝激。

**Explanation**: A Fourier series converges when it is absolutely integrable and has finitely many extrema and finitely many discontinuities, and at a discontinuity it converges to the average of the left and right limits. Physiological signals almost all satisfy this; the exception is the idealised impulse.

**English**：Dirichlet conditions guarantee convergence except at discontinuities, where the series converges to the midpoint of the jump.

**推導或例題 Derivation / worked example**：方波在跳變點級數值為中點，兩側 9% 過衝即 Gibbs 現象，加項只使過衝變窄。

**Derivation / worked example**: At the jump point of a square wave the series takes the midpoint value, and the 9% overshoot on either side is the Gibbs phenomenon; adding terms only makes the overshoot narrower.

**真實案例 Real case**：ECG 的 QRS 銳邊以截斷級數重建會振鈴，形態量測須保留足夠諧波。

**Real case**: Reconstructing the sharp QRS edge of an ECG with a truncated series produces ringing, so morphology measurement must retain enough harmonics.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Shut the book and say in a single sentence what this topic takes as input, what it gives as output, and which assumption is most fragile; if you cannot, go back to the derivation, not to the conclusion.

**常見誤解 Common misconception**：讀「Dirichlet 條件與收斂」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: Reading "Dirichlet conditions and convergence", the most frequent mistake is mistaking correlation for causation, taking an average as each individual's value, or transplanting ideal-condition model numbers directly into clinical or laboratory settings. Fix this by always citing conditions alongside conclusions: temperature, concentration, sampling rate, sample size or material batch — numbers lacking conditions are not comparable. A further error is recalling direction without order of magnitude; correct in direction but off by ten times counts as wrong in engineering.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Set this topic against the five earlier mental models: say which model it chiefly relies on and where it modifies that model. Next, devise a counterexample — what experimental outcome would make you give up the present explanation? Stating the overturning condition beforehand is real understanding, not post hoc rationalisation. Lastly, double or halve one constant in the derivation, recalculate, and decide whether the conclusion survives; that is sensitivity analysis in its smallest form, and every BME design report ought to include it.

### Deep Dive 3：衝激與階躍的關係

**中文講解**：階躍微分是衝激、衝激積分是階躍；系統階躍響應微分得衝激響應，實驗上階躍較易施加，量測後微分但會放大高頻噪聲。

**Explanation**: The derivative of the step is the impulse and the integral of the impulse is the step; differentiating a system's step response gives its impulse response. Experimentally a step is easier to apply, but differentiating after measurement amplifies high-frequency noise.

**English**：The step response differentiates to the impulse response, trading measurement ease against noise amplification.

**推導或例題 Derivation / worked example**：一階系統階躍響應 1-e^{-t/τ}，τ 為時間常數，t=τ 時達 63%，是儀器規格的標準讀法。

**Derivation / worked example**: A first-order system's step response is 1-e^{-t/τ}, where τ is the time constant; at t=τ it reaches 63%, which is the standard way to read an instrument specification.

**真實案例 Real case**：血壓感測器以階躍壓力測試響應時間，規格直接影響波形保真。

**Real case**: A blood-pressure sensor's response time is tested with a step of pressure, and that specification directly affects waveform fidelity.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: With the textbook closed, give this topic's input, output and weakest assumption in one sentence; failing that, reread the derivation passage instead of the closing line.

**常見誤解 Common misconception**：讀「衝激與階躍的關係」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: The usual error with "The relationship between impulse and step" is to read correlation as cause, to treat the mean as every individual's value, or to move numbers obtained under ideal model conditions directly to clinical or experimental ones. The remedy is to quote the conditions with every conclusion: temperature, concentration, sampling rate, sample size or material batch, since numbers without conditions cannot be compared. Another misconception is remembering direction but not magnitude; being right in direction yet tenfold off is, in engineering, an error.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Contrast this topic with the preceding five mental models, identifying the model it mainly depends on and the point at which it corrects that model. Then imagine a counterexample: which experimental result, if it appeared, would make you abandon the current explanation? Writing the falsification condition in advance marks true understanding rather than rationalisation after the fact. Finally, alter one constant in the derivation to twice or half its value, recompute, and judge whether the conclusion still stands — the minimal version of sensitivity analysis, which all BME design reports should perform.

### Deep Dive 4：EEG 頻帶與臨床意義

**中文講解**：delta 0.5–4、theta 4–8、alpha 8–13、beta 13–30 Hz 對應睡眠、嗜睡、放鬆清醒與專注。頻帶功率比是麻醉深度與癲癇監測的量化指標。

**Explanation**: Delta 0.5-4, theta 4-8, alpha 8-13 and beta 13-30 Hz correspond to sleep, drowsiness, relaxed wakefulness and concentration. Band-power ratios are quantitative indicators for depth of anaesthesia and seizure monitoring.

**English**：EEG bands map loosely to brain states and their power ratios support anaesthesia and seizure monitoring.

**推導或例題 Derivation / worked example**：alpha 峰 10 Hz 週期 100 ms；取樣 256 Hz 時每週期約 26 點，足以估計功率。

**Derivation / worked example**: An alpha peak at 10 Hz has period 100 ms; sampling at 256 Hz gives about 26 points per cycle, enough to estimate power.

**真實案例 Real case**：雙頻指數監測儀把 EEG 頻譜壓成 0–100 數字指導麻醉給藥。

**Real case**: A bispectral index monitor compresses the EEG spectrum into a 0-100 number to guide anaesthetic dosing.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Close the material and state, in one sentence, the input, the output and the most fragile assumption of this topic; if that defeats you, reread the derivation rather than the conclusion sentence.

**常見誤解 Common misconception**：讀「EEG 頻帶與臨床意義」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: With "EEG bands and clinical meaning", people most often confuse correlation with causation, treat an average as the value of each individual, or apply model numbers from ideal conditions unchanged to clinical or experimental conditions. Correct this by citing conditions whenever a conclusion is cited — temperature, concentration, sampling rate, sample size or material batch; unconditioned numbers are incomparable. Remembering only direction and not order of magnitude is another misconception: right direction, tenfold error, is engineering wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Put this topic alongside the five mental models before it, noting which model it principally depends on and where it revises that model. Then find a counterexample: what experimental result would cause you to drop the current explanation? To specify the refuting condition in advance is genuine understanding, not after-the-fact rationalising. Last, change a single constant in the derivation to double or half, redo the calculation and assess whether the conclusion remains — this is the smallest form of sensitivity analysis, and something every BME design report should do.

### Deep Dive 5：Hodgkin-Huxley 作為訊號模型

**中文講解**：1952 年論文以電壓鉗數據擬合鈉鉀電導的門控變量，方程重建動作電位形狀與傳導速度，是計算神經科學的起點，也是本週「生理即系統」的最佳原典。

**Explanation**: The 1952 paper fitted the gating variables of sodium and potassium conductances to voltage-clamp data, and its equations reconstruct the shape and conduction velocity of the action potential; it is the starting point of computational neuroscience and this week's best original text for "physiology as system".

**English**：Voltage-clamp data yielded gating equations that reproduce the action potential, founding computational neuroscience.

**推導或例題 Derivation / worked example**：模型預測傳導速度與軸突直徑平方根成正比，與實驗相符；髓鞘使速度再升一個數量級。

**Derivation / worked example**: The model predicts that conduction velocity is proportional to the square root of axon diameter, in agreement with experiment; myelin raises the velocity by a further order of magnitude.

**真實案例 Real case**：現代神經介面以此模型設計刺激波形與安全電荷上限。

**Real case**: Modern neural interfaces use this model to design stimulation waveforms and safe charge limits.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check**: Put the textbook aside and say in one sentence this topic's input, output and most vulnerable assumption; if you cannot, reread the derivation section, not the concluding sentence.

**常見誤解 Common misconception**：讀「Hodgkin-Huxley 作為訊號模型」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: The most common mistake in reading "Hodgkin-Huxley as a signal model" is treating correlation as causation, a mean as every individual's value, or ideal-condition model figures as if they held in clinic or experiment. The fix is to state conditions with every conclusion you quote: temperature, concentration, sampling rate, sample size or material batch, because numbers without conditions cannot be compared. A second misconception is keeping the direction but losing the order of magnitude; direction correct but a factor of ten out is, in engineering, wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension**: Compare this topic with the five mental models above, stating which one it mainly rests on and where it amends that model. Then think up a counterexample: what experimental finding would make you abandon the present explanation? Being able to write down the overturning condition beforehand is what counts as really understanding, rather than rationalising afterwards. Finally, make one constant in the derivation twice or half as large, recompute the result and judge if the conclusion still holds — the minimum version of sensitivity analysis, and a step every BME design report should take.

## 註釋閱讀路徑 Annotated Reading Path

### 必讀順序

1. Oppenheim 與 Willsky 1997 第 1–3 章：訊號分類、LTI、摺積。先讀定義與例題，習題做摺積與系統性質兩類。
   Chapters 1-3 of Oppenheim and Willsky 1997: signal classification, LTI, convolution. Read the definitions and worked examples first; for exercises, do the two types on convolution and system properties.
2. Rangayyan 2015 第 1–3 章：把定義對照 ECG、EEG、血壓的真實波形與噪聲來源。
   Chapters 1-3 of Rangayyan 2015: set the definitions against the real waveforms and noise sources of ECG, EEG and blood pressure.
3. Proakis 與 Manolakis 2006 第 1–2 章：離散訊號與取樣，為下週傅立葉與濾波鋪路。
   Chapters 1-2 of Proakis and Manolakis 2006: discrete signals and sampling, paving the way for next week's Fourier analysis and filtering.
4. 原典三篇：Nyquist 1928 看問題如何提出、Shannon 1949 看證明結構、Hodgkin 與 Huxley 1952 看模型如何由數據長出。
   The three original papers: Nyquist 1928 to see how the problem was posed, Shannon 1949 to see the structure of the proof, and Hodgkin and Huxley 1952 to see how a model grows out of data.

### 每篇的閱讀任務

| 文獻 | 要帶走的一句話 | 要重算的一個數字 |
|---|---|---|
| Nyquist 1928 | 取樣率與頻寬的關係源於電報傳輸 | 頻寬與符號率的兩倍關係 |
| Shannon 1949 | 頻帶受限加足夠取樣等於可重建 | ECG 150 Hz 對 300 Hz 下限 |
| Hodgkin 與 Huxley 1952 | 電導門控重建棘波 | 棘波 1 ms 與 100 mV 的尺度 |
| Rangayyan 2015 | 生理訊號的噪聲有生理來源 | QRS 80 ms 與 P 波 100 ms |

### 線上資源用法

- MIT 6.003 講義對照 Oppenheim 章節，卡住時看講義例題而非跳章。
  Use the MIT 6.003 lecture notes alongside the Oppenheim chapters; when stuck, look at the notes' worked examples rather than skipping chapters.
- PhysioNet 下載一段真實 ECG，量 P、QRS、T 的寬度與原文數字對照。
  Download a segment of real ECG from PhysioNet, measure the widths of P, QRS and T, and compare them with the numbers in the text.
- Khan Academy 只作直覺補強，考試定義以教科書為準。
  Khan Academy is only for reinforcing intuition; for exam definitions, the textbook is authoritative.

### 評量對齊

- Problem Set 1（Week 8）：摺積與 LTI，先完成本指南問題 2、3、7。
  Problem Set 1 (Week 8): convolution and LTI; first complete Questions 2, 3 and 7 of this guide.
- Quiz 1（Week 9）：訊號分類與傅立葉級數，對應問題 1、5、6。
  Quiz 1 (Week 9): signal classification and Fourier series, corresponding to Questions 1, 5 and 6.
- Lab 1：MATLAB 訊號生成與摺積，先手算小序列再驗證程式輸出。
  Lab 1: MATLAB signal generation and convolution; first compute a small sequence by hand, then verify the program output.

## 圖解總覽 Diagrams（五種不同類型）

### 圖 1：閱讀路徑 flowchart

```mermaid
flowchart LR
 A[訊號分類] --> B[LTI與摺積]
 B --> C[傅立葉級數]
 C --> D[取樣定理]
 D --> E[生理訊號應用]
```

### 圖 2：取樣流程 sequence

```mermaid
sequenceDiagram
 participant S as 生理訊號
 participant F as 抗混疊濾波
 participant A as 類比數位轉換
 participant D as 數位處理
 S->>F: 連續波形
 F->>A: 頻帶受限
 A->>D: 離散序列
```

### 圖 3：系統性質判定 state

```mermaid
stateDiagram-v2
 [*] --> 檢查線性
 檢查線性 --> 檢查時不變
 檢查時不變 --> 檢查因果
 檢查因果 --> 檢查穩定
 檢查穩定 --> [*]
```

### 圖 4：本週閱讀排程 gantt

```mermaid
gantt
 title Week7 閱讀
 dateFormat YYYY-MM-DD
 section 教材
 Oppenheim三章 :a1, 2026-02-16, 3d
 Rangayyan三章 :a2, after a1, 2d
 section 原典
 Shannon與HH :a3, after a2, 2d
```

### 圖 5：訊號概念 mindmap

```mermaid
mindmap
 root((生物醫學訊號))
  分類
   連續離散
   能量功率
  系統
   LTI
   摺積
  頻域
   傅立葉級數
   取樣
  應用
   ECG
   EEG
```

## 詳解 1–10 Worked Solutions

每題先重述要找的量，再列步驟與單位檢查，最後給結論。單位對不上時，答案幾乎必然錯誤——先修單位，再修數字。

For each question, first restate the quantity to be found, then set out the steps and a unit check, and finally give the conclusion. When the units do not match, the answer is almost certainly wrong — fix the units first, then the numbers.

### 詳解 1

**題目重述 Restatement**：週期判定

**Restatement**: Determining periodicity.

**步驟 Steps**：

**Steps**:

- cos(2πt) 週期 1、cos(3πt) 週期 2/3
  cos(2πt) has period 1, and cos(3πt) has period 2/3.
- 最小公倍週期為 2
  The least common multiple period is 2.
- 基頻 0.5 Hz
  The fundamental frequency is 0.5 Hz.

**結論 Answer**：週期 2 秒，基頻 0.5 Hz。

**Answer**: Period 2 seconds, fundamental frequency 0.5 Hz.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, first look for a missed conversion or a missed activation/background subtraction, and do not rush to change the conclusion. Marks lost in exams and lab reports are mostly not conceptual errors but errors of units, exponents or denominator definitions, and this step intercepts most of them.

### 詳解 2

**題目重述 Restatement**：摺積計算

**Restatement**: Computing a convolution.

**步驟 Steps**：

**Steps**:

- y(t) 為 0 到 t 的 e^{-(t-τ)} 積分
  y(t) is the integral of e^{-(t-τ)} from 0 to t.
- 得 1-e^{-t}，t 小於零為零
  This gives 1-e^{-t}, and zero for t less than zero.
- 乘 u(t) 表示因果
  Multiplying by u(t) expresses causality.

**結論 Answer**：y(t)=(1-e^{-t})u(t)。

**Answer**: y(t)=(1-e^{-t})u(t).

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: State the units of the answer completely and set them against the quantity required; next, cross-check the order of magnitude by a second route, such as per unit, per minute or percentage. When the two routes differ by over twofold, search first for a forgotten conversion or activation/background subtraction rather than hurrying to revise the conclusion. Most marks lost in examinations and experimental reports come not from concepts but from units, exponents or denominator definitions, and this check catches the majority.

### 詳解 3

**題目重述 Restatement**：系統性質

**Restatement**: System properties.

**步驟 Steps**：

**Steps**:

- 兩項皆線性運算，系統線性
  Both terms are linear operations, so the system is linear.
- x(1-t) 含時間反轉，時變且非因果
  x(1-t) involves time reversal, so it is time-varying and non-causal.
- x(t-1) 單獨看因果時不變
  x(t-1) on its own is causal and time-invariant.

**結論 Answer**：線性、時變、非因果。

**Answer**: Linear, time-varying, non-causal.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write out the answer's units fully and match them to the quantity the question demands; then estimate the magnitude another way — per unit, per minute or as a percentage — to cross-check. If the two estimates differ by more than a factor of two, look first for an omitted conversion or activation/background subtraction instead of hastily altering the conclusion. Deductions in exams and lab reports are usually for units, exponents or denominator definitions rather than concepts, and this step blocks most of them.

### 詳解 4

**題目重述 Restatement**：ECG 取樣

**Restatement**: ECG sampling.

**步驟 Steps**：

**Steps**:

- 下限大於 300 Hz
  The lower bound is greater than 300 Hz.
- 實務 500 Hz 留濾波過渡帶
  In practice 500 Hz leaves a filter transition band.
- 抗混疊濾波須在取樣前以類比電路完成
  Anti-aliasing filtering must be done by an analogue circuit before sampling.

**結論 Answer**：至少 300 Hz，建議 500 Hz 並先類比低通。

**Answer**: At least 300 Hz; 500 Hz is recommended, with analogue low-pass filtering first.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Give the answer's units in full and compare them with what the question asks for; then check the order of magnitude along a different path, for instance per unit, per minute or percentage. A discrepancy beyond a factor of two should send you first to missed conversions or activation/background subtractions, not straight to changing the conclusion. Most lost marks in exams and reports are units, exponents or denominator definitions, not conceptual errors, and this step intercepts most of those.

### 詳解 5

**題目重述 Restatement**：Gibbs 過衝

**Restatement**: Gibbs overshoot.

**步驟 Steps**：

**Steps**:

- 過衝約跳變幅度的 9%
  The overshoot is about 9% of the jump amplitude.
- 加項不減幅度、只變窄並靠近不連續點
  Adding terms does not reduce the amplitude; it only narrows the overshoot and moves it closer to the discontinuity.
- 加窗可抑制但犧牲解析度
  Windowing can suppress it but sacrifices resolution.

**結論 Answer**：約 9%，不隨項數消失。

**Answer**: About 9%, and it does not disappear as terms are added.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the units of the answer out in full and align them with the requested quantity; then cross-check the order of magnitude by another route, e.g. per unit, per minute or as a percentage. If the routes disagree by more than twofold, hunt first for a missed conversion or a missed activation/background subtraction and do not rush to change the conclusion. Exam and lab-report marks are lost mainly over units, exponents or denominator definitions rather than concepts, and this step stops most of them.

### 詳解 6

**題目重述 Restatement**：脈衝序列能量功率

**Restatement**: Energy and power of an impulse sequence.

**步驟 Steps**：

**Steps**:

- 每週期一個脈衝，能量隨時間線性累積至無窮
  There is one impulse per period, and the energy accumulates linearly with time to infinity.
- 平均功率有限
  The average power is finite.
- 屬功率訊號
  It is a power signal.

**結論 Answer**：功率訊號，平均功率為脈衝能量除週期。

**Answer**: A power signal, whose average power is the impulse energy divided by the period.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Set down the answer's units completely and compare them with the quantity sought; next estimate the order of magnitude independently, per unit, per minute or as a percentage. Where the two differ by more than a factor of two, look for a conversion or activation/background subtraction you have left out before altering the conclusion in haste. Marks in exams and experimental reports are mostly lost to units, exponents or denominator definitions, not to conceptual mistakes, and this check catches most of them.

### 詳解 7

**題目重述 Restatement**：BIBO 穩定

**Restatement**: BIBO stability.

**步驟 Steps**：

**Steps**:

- 積分 0 到無窮 e^{-2t} dt 等於 0.5
  The integral of e^{-2t} dt from 0 to infinity equals 0.5.
- 絕對可積故 BIBO 穩定
  It is absolutely integrable, hence BIBO stable.
- 極點在左半平面一致
  This is consistent with the pole being in the left half-plane.

**結論 Answer**：穩定，衝激響應絕對值積分 0.5。

**Answer**: Stable; the integral of the absolute value of the impulse response is 0.5.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write the answer's units in full against the quantity the question requires; then verify the magnitude by a second path such as per unit, per minute or percentage. If the two paths differ by over two times, first find the missed conversion or activation/background subtraction; do not hurry to revise the conclusion. The bulk of marks lost in examinations and lab reports are units, exponent or denominator-definition errors rather than conceptual ones, and this step intercepts the bulk of them.

### 詳解 8

**題目重述 Restatement**：EEG 取樣

**Restatement**: EEG sampling.

**步驟 Steps**：

**Steps**:

- alpha 上限 13 Hz，100 Hz 取樣足夠
  The alpha upper limit is 13 Hz, so 100 Hz sampling is sufficient.
- 肌電 200 Hz 會混疊進 0–50 Hz 帶
  Muscle activity at 200 Hz will alias into the 0-50 Hz band.
- 須先低通至 50 Hz 以下或提高取樣
  It must first be low-pass filtered below 50 Hz, or the sampling rate raised.

**結論 Answer**：對 alpha 足夠，但須先濾除肌電偽影。

**Answer**: Sufficient for alpha, but muscle artefacts must be filtered out first.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: State the units of your answer fully and check them against the quantity asked for; then estimate the order of magnitude another way — per unit, per minute, or percentage — as a cross-check. A gap of more than a factor of two means first searching for a missed conversion or activation/background subtraction, not rushing to change the conclusion. Most deductions in exams and reports stem from units, exponents or denominator definitions rather than concepts, and this step blocks most of them.

### 詳解 9

**題目重述 Restatement**：衝激響應刻畫 LTI

**Restatement**: The impulse response characterising an LTI system.

**步驟 Steps**：

**Steps**:

- 輸入分解為加權延遲衝激疊加
  The input decomposes into a superposition of weighted delayed impulses.
- 線性與時不變使輸出為加權延遲 h 疊加
  Linearity and time invariance make the output a superposition of weighted delayed copies of h.
- 極限即摺積
  The limit is convolution.

**結論 Answer**：h(t) 含全部系統資訊，摺積是其證明。

**Answer**: h(t) contains all the system information, and convolution is the proof of that.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Write out the answer's units and compare them with the quantity demanded; then cross-check the magnitude via another route, for example per unit, per minute or percentage. When the two routes differ by more than twofold, look first for an omitted conversion or activation/background subtraction and do not hasten to change the conclusion. Marks lost in exams and experimental reports are largely units, exponents or denominator definitions, not conceptual errors, and this step intercepts most of them.

### 詳解 10

**題目重述 Restatement**：血壓諧波數

**Restatement**: Number of blood-pressure harmonics.

**步驟 Steps**：

**Steps**:

- 基頻 1 Hz，收縮峰寬約 0.1 s
  The fundamental frequency is 1 Hz and the systolic peak is about 0.1 s wide.
- 需諧波至約 10–15 Hz 刻畫峰形
  Harmonics up to about 10-15 Hz are needed to capture the peak shape.
- 即約 10–15 個諧波
  That is, about 10-15 harmonics.

**結論 Answer**：約十餘諧波可重建主要形態。

**Answer**: About a dozen or so harmonics can reconstruct the main morphology.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check**: Give the answer's units in full and set them beside the quantity the question asks for; then estimate the order of magnitude by a different route, such as per unit, per minute or as a percentage. If the two differ by more than a factor of two, first look for a missed conversion or a missed activation/background subtraction rather than rushing to alter the conclusion. Most marks lost in examinations and lab reports are not conceptual errors but errors of units, exponents or denominator definitions, and this step catches most of them.

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

When revising, do not reread section by section; walk along a single causal chain: first use the five mental models to predict system behaviour, then use the three fundamental disagreements to check which contested assumptions the prediction depends on, then use the calculations of the ten deep questions to turn the prediction into numbers, and finally return to the real cases of the Deep Dives to see how those numbers are rewritten in reality by noise, individual differences and measurement limits. Being able to walk this whole chain, and at each step to say "if the assumption is wrong, which way and by how much will the conclusion be biased", is the evidence of meeting this week's standard.

**串連 1（LTI 與摺積 LTI and convolution）**：機制的核心是「任何輸入可分解為衝激的疊加，輸出即衝激響應的疊加，摺積因此完整刻畫 LTI 系統」。它給出的可核查數字是「h(t) 一個函數決定全部輸入輸出關係；因果穩定要求 h 絕對可積」。
在應用上它支撐「ECG 濾波器、心臟起搏器感測、超音波脈衝響應去摺積」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：生理系統多為非線性時變，LTI 只是工作點附近的近似。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 1 (LTI and convolution)**: The core of the mechanism is "any input can be decomposed into a superposition of impulses, the output is then the superposition of impulse responses, and convolution therefore completely characterises an LTI system". The verifiable number it gives is "the single function h(t) determines the entire input-output relationship; causal stability requires h to be absolutely integrable". In application it supports "ECG filters, cardiac pacemaker sensing, deconvolution of the ultrasound pulse response". When revising, recompute that number by hand once, and write down its most fragile assumption: physiological systems are mostly nonlinear and time-varying, and LTI is only an approximation near an operating point. If an exam or report changes the conditions, first judge whether the assumption still holds, then decide whether the formula can be applied directly; this matters more than memorising the conclusion, and is exactly where understanding and memory part company.

**串連 2（取樣與混疊 Sampling and aliasing）**：機制的核心是「頻帶受限訊號以高於兩倍最高頻取樣可完美重建，否則高頻摺疊成假低頻」。它給出的可核查數字是「ECG 診斷頻寬 0.05–150 Hz，取樣至少 300 Hz，實務 500 Hz」。
在應用上它支撐「ECG 取樣 250–1000 Hz、EEG 256 Hz 起、血壓波形取樣設計」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：真實訊號非嚴格頻帶受限，抗混疊濾波器必須先行。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 2 (Sampling and aliasing)**: At the mechanism's core is "a band-limited signal sampled above twice its highest frequency can be perfectly reconstructed, otherwise high frequencies fold into false low frequencies". Its checkable figure is "ECG diagnostic bandwidth 0.05-150 Hz, sampling at least 300 Hz, 500 Hz in practice", and in application it underpins "ECG sampling at 250-1000 Hz, EEG from 256 Hz upward, blood-pressure waveform sampling design". In revision, work that number out by hand once and note its weakest assumption: real signals are not strictly band-limited, and an anti-aliasing filter must come first. Should an exam or report alter the conditions, judge first whether the assumption still stands and only then whether the formula applies directly; that matters more than reciting the conclusion, and is precisely the line between understanding and memory.

**串連 3（傅立葉分解 Fourier decomposition）**：機制的核心是「週期訊號分解為基頻整數倍諧波，係數大小與相位即頻譜」。它給出的可核查數字是「心跳 1 Hz 的 ECG 諧波延伸至約 40 Hz 才刻畫 QRS 銳邊」。
在應用上它支撐「心率變異頻譜、EEG 頻帶功率、呼吸率萃取」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：有限長度截斷造成頻譜洩漏，需加窗並付出解析度代價。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 3 (Fourier decomposition)**: The mechanism's core is "a periodic signal decomposes into harmonics at integer multiples of the fundamental frequency, and the coefficient magnitudes and phases are the spectrum", giving the verifiable number "the harmonics of a 1 Hz heartbeat ECG extend to about 40 Hz before they capture the sharp QRS edge" and supporting, in application, "heart-rate-variability spectra, EEG band power, respiratory-rate extraction". While revising, recompute that number by hand and write down the most fragile assumption behind it: finite-length truncation causes spectral leakage, requiring windowing at a cost in resolution. When exam or report conditions change, first assess whether the assumption remains valid, then decide if the formula can be used as it stands; this is more important than memorising conclusions, and is just where understanding separates from memory.

**串連 4（生理訊號即系統輸出 Physiological signals）**：機制的核心是「膜電流由電壓門控電導決定，棘波是確定性動力系統的輸出而非噪聲」。它給出的可核查數字是「棘波約 1 ms、幅度約 100 mV；ECG QRS 約 80 ms、P 波約 100 ms」。
在應用上它支撐「神經介面、功能性電刺激、腦機介面解碼」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：電極介面與運動偽影常主導量測，模型再好也救不回壞訊號。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 4 (Physiological signals as system output)**: The core mechanism is "membrane current is determined by voltage-gated conductances, and the spike is the output of a deterministic dynamical system rather than noise". The number it offers for checking is "spike about 1 ms, amplitude about 100 mV; ECG QRS about 80 ms, P wave about 100 ms"; in application it supports "neural interfaces, functional electrical stimulation, brain-computer interface decoding". When you revise, recalculate that number by hand once and record its most vulnerable assumption: the electrode interface and motion artefacts often dominate the measurement, and however good the model, it cannot rescue a bad signal. If the conditions change in an exam or a report, first decide whether the assumption still holds before deciding whether the formula can be applied directly; that outweighs memorising the conclusion, and is exactly what distinguishes understanding from memory.

**串連 5（能量與功率分類 Energy versus power）**：機制的核心是「有限能量訊號用能量譜、持續週期訊號用功率譜，選錯工具會得無窮大」。它給出的可核查數字是「週期 ECG 平均功率有限但總能量無窮，必須用功率描述」。
在應用上它支撐「植入裝置功耗預算、訊號品質指標設計」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：非平穩訊號的平均功率隨時間變，需時頻分析。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 5 (Energy versus power classification)**: The heart of the mechanism is "finite-energy signals use an energy spectrum and sustained periodic signals a power spectrum; choosing the wrong tool yields infinity", its verifiable number is "a periodic ECG has finite average power but infinite total energy and must be described by power", and in application it backs "implanted-device power budgets, signal-quality metric design". During revision, recompute that number by hand once, and write down its most fragile assumption: the average power of a non-stationary signal changes with time, requiring time-frequency analysis. Were an exam or report to change the conditions, judge first whether the assumption still holds, then whether the formula may be applied directly; this matters more than memorised conclusions, and is precisely where understanding and memory diverge.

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

Error classification matters more than error count: conceptual errors send you back to the mental models, unit errors call for a checking list, and arithmetic errors call for slowing down and writing line by line. Tally the three kinds of error separately and you will find your weakness usually concentrated in one kind; a week of targeted correction yields more than a month of blind question-drilling.

## 本週收尾 Checklist

- [ ] 四本教材與三篇原典各寫一句帶走的話
  Write one takeaway sentence for each of the four textbooks and the three original papers.
- [ ] 摺積手算與 MATLAB 結果一致
  Hand-computed convolution agrees with the MATLAB result.
- [ ] 取樣率計算含抗混疊說明
  The sampling-rate calculation includes an explanation of anti-aliasing.
- [ ] Gibbs 9% 與 Dirichlet 條件能默寫
  The Gibbs 9% and the Dirichlet conditions can be written from memory.
- [ ] PhysioNet ECG 實測寬度已記錄
  Measured PhysioNet ECG widths have been recorded.

## References 參考文獻

- Nyquist 1928, Certain topics in telegraph transmission theory, Transactions of the American Institute of Electrical Engineers 47, 617-644
- Shannon 1949, Communication in the presence of noise, Proceedings of the IRE 37, 10-21
- Hodgkin 1952 and Huxley 1952, A quantitative description of membrane current, Journal of Physiology 117, 500-544
- Oppenheim 1997 and Willsky 1997, Signals and Systems, 2nd edition, Prentice Hall
- Proakis 2006 and Manolakis 2006, Digital Signal Processing, 4th edition, Prentice Hall
- Rangayyan 2015, Biomedical Signal Analysis: A Case-Study Approach, 2nd edition, Wiley-IEEE Press
- Fourier 1822, Theorie analytique de la chaleur, Firmin Didot, Paris

