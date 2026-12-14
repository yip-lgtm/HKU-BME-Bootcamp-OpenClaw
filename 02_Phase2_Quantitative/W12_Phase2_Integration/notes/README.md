# Week 12 — Phase 2 Integration：信號、統計與生理建模的診斷工具開發 / Signal, Statistics and Physiological Modelling for Diagnostic Tool Development

本章是第二階段的整合章。第七至九週處理信號如何被採集、濾波與轉換成特徵，第十週處理特徵在群體中是否可信，第十一週處理生理機制如何解釋與預測變化；第十二週把三者連成一條可審核的診斷流水線，並以心電圖心律失常檢測為貫穿案例。整合的重點不是把三套公式拼在一起，而是讓每一步的輸出都成為下一步可檢驗的輸入，同時保留誤差、假設與臨床後果的追蹤。

This chapter integrates Phase 2. Weeks 7 to 9 covered how signals are acquired, filtered and converted into features, Week 10 covered whether those features are credible in a population, and Week 11 covered how physiological mechanisms explain and predict change; Week 12 joins them into an auditable diagnostic pipeline, using ECG arrhythmia detection as the running case. Integration does not mean stapling three sets of formulae together. It means making each step's output a testable input to the next, while tracking error, assumptions and clinical consequences throughout.

原教材的模擬設定必須先說清楚，否則後面的數字很容易被誤讀為臨床證據。案例以每秒五百個樣本採集十秒心電圖，正常心率設為每分鐘七十二次，異常心率設為每分鐘一百二十次，噪聲標準差分別為零點一與零點二個任意振幅單位；這些是教學用的合成波形，波形由正弦片段拼出 P 波、QRS 複合波與 T 波，並非真實病人紀錄。因此本章保留這些數字作為可重現的練習參數，但把結論限定在方法學層面，不把它們當作診斷效能的證明。

The simulation settings in the original material must be stated first, otherwise later numbers are easily misread as clinical evidence. The case samples ten seconds of ECG at five hundred samples per second, sets normal heart rate at seventy-two beats per minute and the abnormal rate at one hundred and twenty, and uses noise standard deviations of 0.1 and 0.2 arbitrary amplitude units; these are synthetic teaching waveforms assembled from sine segments for the P wave, QRS complex and T wave, not real patient records. This chapter therefore retains the numbers as reproducible exercise parameters while restricting conclusions to methodology, not treating them as proof of diagnostic performance.

一條成熟的生物醫學工程流水線至少回答四個不同問題。第一，感測器量到的是否真是目標生理量，還是運動、電極接觸與電源干擾的混合物？第二，演算法抽出的特徵是否穩定，能否在另一位病人、另一台裝置或另一天重現？第三，特徵與疾病的關係是否經得起統計檢驗與外部驗證？第四，若據此介入，例如給予降低心率的藥物，生理模型預測的收益與風險是否合理？四個問題分別屬於量測、信號、統計與建模，任何一環薄弱，整體結論都會被拖垮。

A mature biomedical engineering pipeline answers at least four distinct questions. First, does the sensor measure the intended physiological quantity, or a mixture of motion, electrode contact and mains interference? Second, is the extracted feature stable enough to reproduce in another patient, on another device, or on another day? Third, does the feature–disease relationship survive statistical testing and external validation? Fourth, if one intervenes on that basis, for example with a rate-lowering drug, are the benefits and risks predicted by a physiological model reasonable? These questions belong respectively to measurement, signal processing, statistics and modelling, and weakness in any one undermines the whole conclusion.

## 雙語關鍵概念表 / Bilingual Key Concepts Table

| 中文概念 | English concept | 操作定義 / Operational definition | 本章案例 / Case in this chapter |
|---|---|---|---|
| 採樣率 | Sampling rate | 每秒取得的樣本數，單位 Hz / Samples per second, in Hz | 500 Hz |
| 奈奎斯特頻率 | Nyquist frequency | 採樣率的一半 / Half the sampling rate | 250 Hz |
| 混疊 | Aliasing | 高頻成分折疊成假低頻 / High frequencies folding into false low frequencies | 抗混疊濾波須在 ADC 前 |
| 基線漂移 | Baseline wander | 呼吸與運動造成的慢漂移 / Slow drift from respiration and motion | 0.5 Hz 高通濾波 |
| 陷波濾波器 | Notch filter | 窄帶抑制單一干擾頻率 / Narrow-band suppression of one interference frequency | 50 Hz，Q = 30 |
| 帶通濾波 | Band-pass filtering | 只保留指定頻帶 / Retaining only a specified band | 5–15 Hz 增強 QRS |
| R 峰檢測 | R-peak detection | 定位每次心跳的 R 波頂點 / Locating each beat's R-wave apex | 峰高與最小間距門檻 |
| RR 間期 | RR interval | 相鄰 R 峰的時間差 / Time between successive R peaks | 心率 = 60 / RR |
| 心率變異性 | Heart-rate variability, HRV | RR 間期或心率的變異程度 / Variation in RR intervals or heart rate | 原案例以心率標準差近似 |
| 功率譜密度 | Power spectral density, PSD | 功率隨頻率的分布 / Distribution of power over frequency | 週期圖 periodogram |
| 低頻功率 | Low-frequency power, LF | 0.04–0.15 Hz 頻帶功率 / Power in 0.04–0.15 Hz | 須由 RR 序列估計 |
| 高頻功率 | High-frequency power, HF | 0.15–0.4 Hz 頻帶功率 / Power in 0.15–0.4 Hz | 與呼吸調變相關 |
| 靈敏度 | Sensitivity | 真陽性除以全部真病例 / True positives over all true cases | TP / (TP + FN) |
| 特異度 | Specificity | 真陰性除以全部真非病例 / True negatives over all true non-cases | TN / (TN + FP) |
| 效應量 | Effect size | 以標準差為單位的組間差異 / Group difference in standard-deviation units | Cohen's d |
| 檢定力 | Statistical power | 真有效應時正確拒絕虛無假設的機率 / Probability of correctly rejecting a false null | 與樣本數、效應量有關 |
| 藥物動力學 | Pharmacokinetics, PK | 身體如何吸收、分布、代謝與排出藥物 / How the body handles a drug | 一階衰減 C(t) |
| 藥效學 | Pharmacodynamics, PD | 藥物濃度如何產生效應 / How concentration produces effect | Emax 模型 |
| 半衰期 | Half-life | 濃度降至一半所需時間 / Time for concentration to halve | ln 2 / k |
| 臨床決策門檻 | Decision threshold | 把連續分數轉成行動的切點 / Cut point converting a score into action | 心率 100 與 60 bpm |
| 外部驗證 | External validation | 在獨立資料上評估模型 / Evaluating a model on independent data | 不同醫院、裝置與人群 |
| 可追溯性 | Traceability | 每個結論可回溯至資料與參數 / Every conclusion traceable to data and parameters | 版本、種子與參數紀錄 |

上表有一個刻意的提醒：靈敏度與特異度的分母不同，不能用同一個總數互相替代。原教材第二道模擬題在計算特異度時把真陰性寫成總峰數減假陽性，這在概念上是錯誤的，因為特異度需要知道所有真非事件的數量，而連續心電圖中「非 R 峰」如何切分本身就需要先定義。本章在詳解中修正這一點，並示範在資訊不足時應如何誠實地報告不可計算，而不是湊出一個看似精確的百分比。

The table carries a deliberate warning: sensitivity and specificity have different denominators and cannot share one total. The original second mock question computed specificity by subtracting false positives from the total peak count, which is conceptually wrong, because specificity requires the number of all true non-events, and how to segment "non-R-peaks" in a continuous ECG itself needs a prior definition. This chapter corrects that point in the solutions and shows how to report honestly that a quantity is not computable when information is insufficient, rather than manufacturing a precise-looking percentage.

## 五個核心心智模型 / Five Core Mental Models

### 心智模型 1：三角而非直線 / Mental Model 1: A Triangle, Not a Straight Line

第一個心智模型是信號、統計與建模構成三角，而非單向直線。信號處理提出候選特徵，統計學判斷特徵在群體中是否可靠，生理建模解釋特徵為何改變並預測介入後果；但建模的預測若與新資料不符，必須回頭修訂特徵定義，統計上顯著但生理上無意義的特徵也應被淘汰。原教材的流程圖把臨床決策放在末端，本章補上回饋箭頭，因為診斷工具的開發本質上是迭代的，而不是一次寫完程式就結束。

The first mental model is that signal processing, statistics and modelling form a triangle rather than a one-way line. Signal processing proposes candidate features, statistics judges whether a feature is reliable across a population, and physiological modelling explains why the feature changes and predicts intervention effects; but if model predictions disagree with new data, the feature definition must be revised, and a statistically significant yet physiologically meaningless feature should be discarded. The original flowchart placed clinical decision at the end; this chapter adds feedback arrows, because diagnostic tool development is inherently iterative rather than finished once code is written.

```mermaid
flowchart TB
    A[ECG / EEG / BP sensors] --> B[ADC 500 Hz]
    B --> C[Signal processing: filter and features]
    C --> D[Statistics: validation and ROC]
    C --> E[Physiological model: ODE and PK/PD]
    D --> F[Clinical decision]
    E --> F
    F --> G[Outcome and audit data]
    G --> C
    G --> E
```

三角模型的實用含義是，每個特徵都應同時通過三道檢查。信號檢查問它是否抗噪、抗運動偽影；統計檢查問它在獨立樣本中是否仍有鑑別力；機制檢查問它的方向與大小是否符合已知生理學，例如高頻心率變異性受呼吸與迷走神經調變，而不是任意的頻譜數字。三道檢查有一道失敗，處理方式也不同：抗噪失敗要改前端，鑑別力失敗要改特徵或人群定義，機制失敗則要懷疑混雜因子或資料洩漏。

The practical implication of the triangle model is that every feature should pass three checks at once. The signal check asks whether it resists noise and motion artefact; the statistical check asks whether it retains discriminative power in independent samples; the mechanism check asks whether its direction and magnitude fit known physiology, for example that high-frequency heart-rate variability is modulated by respiration and vagal activity rather than being an arbitrary spectral number. Failure modes differ: poor noise resistance calls for a better front end, poor discrimination calls for a new feature or population definition, and mechanism failure should raise suspicion of confounding or data leakage.

### 心智模型 2：先保真，後抽取 / Mental Model 2: Fidelity Before Extraction

第二個心智模型是先保真、後抽取。採樣率五百赫茲給出二百五十赫茲的奈奎斯特頻率，遠高於心電圖主要能量所在的頻帶，但這不代表前端可以隨意設計：類比抗混疊濾波必須在類比數位轉換之前移除奈奎斯特頻率以上的成分，否則高頻噪聲會折疊進訊號頻帶，事後任何數位濾波都無法分辨真假。換言之，數位處理的上限由類比前端決定，軟體無法挽回採樣時已丟失或已污染的資訊。

The second mental model is fidelity before extraction. A sampling rate of 500 Hz gives a Nyquist frequency of 250 Hz, well above the band containing most ECG energy, but this does not licence careless front-end design: analogue anti-alias filtering must remove components above the Nyquist frequency before analogue-to-digital conversion, otherwise high-frequency noise folds into the signal band and no later digital filter can tell true from false. In other words, the ceiling on digital processing is set by the analogue front end, and software cannot recover information lost or contaminated at sampling.

$$
f_{\mathrm{Nyquist}} = \frac{f_s}{2} = \frac{500\ \mathrm{Hz}}{2} = 250\ \mathrm{Hz}, \qquad f_s > 2 f_{\max}
$$

保真還包括動態範圍與時間對齊。增益太小，QRS 波只佔少數量化階梯，峰值偵測變得粗糙；增益太大，運動偽影使放大器飽和，波形削頂後形態特徵全失。多通道裝置還要保證各通道時鐘同步，否則心電與血壓之間的延遲估計會被取樣偏差污染。這些問題在合成資料練習中不會出現，卻是真實裝置驗證時最常見的失敗來源，因此整合章必須把它們列入檢查清單。

Fidelity also includes dynamic range and time alignment. If gain is too small, the QRS complex occupies few quantisation steps and peak detection becomes coarse; if gain is too large, motion artefact saturates the amplifier and clipping destroys morphology features. Multi-channel devices must also keep channel clocks synchronised, otherwise delay estimates between ECG and blood pressure are contaminated by sampling skew. These problems never appear in synthetic exercises yet are the commonest failure sources in real device validation, so an integration chapter must put them on the checklist.

### 心智模型 3：濾波即假設 / Mental Model 3: Filtering Is an Assumption

第三個心智模型是濾波即假設。原案例依序使用零點五赫茲高通去除基線漂移、五十赫茲陷波去除電源干擾、五至十五赫茲帶通增強 QRS；每一步都在宣稱某個頻帶是噪聲、某個頻帶是訊號。宣稱若錯，代價立刻出現：高通截止太高會扭曲 ST 段，影響缺血判讀；帶通太窄會抹平 P 波與 T 波，使形態分類失去依據；陷波太寬會在 QRS 頻譜上挖洞。濾波器參數因此不是調參小事，而是寫進方法學的科學主張。

The third mental model is that filtering is an assumption. The original case applies in sequence a 0.5 Hz high-pass to remove baseline wander, a 50 Hz notch to remove mains interference, and a 5–15 Hz band-pass to enhance the QRS; each step asserts that one band is noise and another is signal. If the assertion is wrong the cost appears immediately: too high a high-pass cutoff distorts the ST segment and corrupts ischaemia reading; too narrow a band-pass flattens P and T waves and removes the basis for morphology classification; too wide a notch digs a hole in the QRS spectrum. Filter parameters are therefore not tuning trivia but scientific claims written into the methodology.

$$
H_{\mathrm{notch}}(s) = \frac{s^2 + \omega_0^2}{s^2 + (\omega_0/Q)s + \omega_0^2}, \qquad \mathrm{BW}_{3\mathrm{dB}} = \frac{f_0}{Q} = \frac{50}{30} \approx 1.67\ \mathrm{Hz}
$$

零相位濾波在離線分析中很有用，因為正向加反向濾波抵消相位延遲，R 峰位置不被推移；但它是非因果的，需要未來樣本，不能直接搬到即時監測裝置上。即時系統只能使用因果濾波，必須接受群延遲並在警報延遲預算中計入。這是整合時最容易被忽略的落差：離線論文中的精度，往往建立在即時裝置無法使用的處理方式之上，報告時必須明說。

Zero-phase filtering is valuable offline because forward-plus-backward filtering cancels phase delay so R-peak positions are not shifted; but it is non-causal, needing future samples, and cannot be transplanted directly into a real-time monitor. A real-time system can only use causal filters, must accept group delay, and must budget it into alarm latency. This is the gap most easily overlooked during integration: accuracy in offline papers often rests on processing that real-time devices cannot use, and reports must say so explicitly.

```mermaid
sequenceDiagram
    participant S as Sensor
    participant A as ADC
    participant F as Causal filter
    participant D as Detector
    participant C as Clinician
    S->>A: analogue ECG
    A->>F: samples at 500 Hz
    F->>D: filtered stream with group delay
    D->>C: alarm after latency budget
    C-->>D: confirm or reject
```

### 心智模型 4：特徵是壓縮，壓縮即取捨 / Mental Model 4: Features Are Compression, Compression Is Trade-off

第四個心智模型是特徵即壓縮。十秒、五百赫茲的紀錄有五千個樣本，壓縮成平均心率、心率變異性與低高頻功率比之後，臨床人員能快速判讀，但形態、節律規律性與異常搏動位置等資訊被丟棄。好的特徵集不是越多越好，而是每個特徵都對應一個可命名的生理或臨床問題，並且彼此不高度重複；否則統計模型會在小樣本中過擬合，表面精度上升、外部表現崩落。

The fourth mental model is that features are compression. A ten-second record at 500 Hz holds five thousand samples; compressed into mean heart rate, heart-rate variability and the LF/HF ratio it becomes quickly readable, but morphology, rhythm regularity and ectopic-beat positions are discarded. A good feature set is not the largest one, but one where each feature answers a nameable physiological or clinical question and features do not heavily duplicate each other; otherwise statistical models overfit small samples, with apparent accuracy rising while external performance collapses.

原案例有一個必須修正的特徵錯誤：低頻與高頻功率應由 RR 間期序列，也就是心動週期圖，經重採樣與去趨勢後估計，而不是直接對心電圖波形做週期圖。對原始波形做頻譜，得到的主要是 QRS 形態與心率諧波的能量，零點零四至零點四赫茲頻帶幾乎不含自主神經調變的資訊。把錯誤特徵餵給正確的統計檢定，只會得到精確但無意義的結論，這正是三角模型要求機制檢查的原因。

The original case contains a feature error that must be corrected: low- and high-frequency power should be estimated from the RR-interval series, the tachogram, after resampling and detrending, not from a periodogram of the raw ECG waveform. A spectrum of the raw waveform mainly reflects QRS morphology and heart-rate harmonics, and its 0.04–0.4 Hz band carries almost no information about autonomic modulation. Feeding a wrong feature into a correct statistical test yields precise but meaningless conclusions, which is exactly why the triangle model demands a mechanism check.

$$
\mathrm{HR} = \frac{60}{\overline{RR}}, \qquad \mathrm{LF/HF} = \frac{\int_{0.04}^{0.15} S_{RR}(f)\,df}{\int_{0.15}^{0.4} S_{RR}(f)\,df}
$$

### 心智模型 5：門檻是價值判斷 / Mental Model 5: Thresholds Are Value Judgements

第五個心智模型是門檻即價值判斷。原案例的規則把心率大於一百判為心搏過速、小於六十判為心搏過緩、心率變異性大於十五標記為升高、低高頻比大於二標記為交感優勢；這些切點看似客觀，實際上編碼了漏診與誤報之間的取捨。加護病房寧可多誤報也不願漏掉致命心律，居家穿戴裝置則必須壓低誤報，否則使用者很快就會關閉警報。同一條受試者工作特徵曲線，在不同場景下應選不同工作點。

The fifth mental model is that thresholds are value judgements. The original rules label heart rate above 100 as tachycardia, below 60 as bradycardia, heart-rate variability above 15 as elevated, and LF/HF above 2 as sympathetic dominance; these cut points look objective but actually encode a trade-off between missed cases and false alarms. An intensive care unit prefers false alarms over missing a lethal rhythm, while a home wearable must suppress false alarms or users quickly disable alerts. The same receiver operating characteristic curve should be operated at different points in different settings.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Tachycardia: HR above 100
    Normal --> Bradycardia: HR below 60
    Tachycardia --> Review: sustained or symptomatic
    Bradycardia --> Review: sustained or symptomatic
    Review --> Normal: resolved and documented
    Review --> Intervention: clinician confirms
    Intervention --> Normal: response verified
```

門檻還必須帶有不確定性表達。原案例用距離門檻的比例湊出信心值，例如心率越高信心越大；這種線性映射沒有經過校準，不能解釋為機率。嚴謹做法是在驗證集上校準輸出，使宣稱百分之八十信心的病例中約有八成確實為陽性，並報告校準曲線。未校準的信心數字比沒有數字更危險，因為它給臨床人員虛假的精確感。

Thresholds must also carry uncertainty expression. The original case assembled confidence from distance beyond the threshold, so higher heart rate meant higher confidence; this linear mapping is uncalibrated and cannot be read as a probability. Rigorous practice calibrates outputs on a validation set so that among cases labelled eighty percent confident, about eighty percent are truly positive, and reports a calibration curve. An uncalibrated confidence number is more dangerous than none, because it gives clinicians a false sense of precision.

## 三個根本分歧 / Three Fundamental Disagreements

### 根本分歧 1：規則式系統對學習式系統 / Fundamental Disagreement 1: Rule-Based Versus Learned Systems

規則式陣營的最強論證是可審核性：每條規則都能寫進臨床指引、被逐條挑戰、被監管單位檢查，失敗時能定位是哪條規則出錯。原案例的心率門檻規則就是典型，工程師與醫師能在同一張表上討論一百這個切點是否合適。對於資料量小、風險高、需要解釋的場景，透明規則的價值往往超過黑箱模型多出的幾個百分點精度，因為無法解釋的警報在臨床流程中通常會被忽略。

The strongest argument for rule-based systems is auditability: every rule can be written into a clinical guideline, challenged one by one, and inspected by regulators, and failures can be traced to a specific rule. The heart-rate threshold rules in the original case are typical; engineers and physicians can debate on one page whether the cut point of 100 is appropriate. Where data are scarce, risk is high and explanation is required, transparent rules often outweigh a few extra points of black-box accuracy, because unexplained alarms are usually ignored in clinical workflow.

學習式陣營的最強反駁是，生理訊號的變異遠超出人手規則能覆蓋的範圍：電極位置、體型、藥物與共病都會改變波形，手工門檻在新人群中迅速失效，而在大量標註資料上訓練的模型能學到人眼難以命名的形態組合。心律分類的深度學習研究顯示，模型在專家標註資料上可達到接近專科醫師的表現，顯示學習式方法的上限更高。分歧的實務解法通常是混合架構：學習模型負責偵測，規則層負責安全邊界與可解釋的否決權。

The strongest reply from the learned-systems camp is that physiological signal variation far exceeds what hand-written rules can cover: electrode position, body habitus, medication and comorbidity all change waveforms, manual thresholds fail quickly in new populations, and models trained on large labelled datasets learn morphology combinations humans cannot easily name. Deep-learning studies of rhythm classification have shown performance approaching that of specialists on expert-labelled data, indicating a higher ceiling for learned methods. The practical resolution is usually hybrid: a learned model detects, while a rule layer provides safety bounds and an interpretable veto.

### 根本分歧 2：顯著性對臨床重要性 / Fundamental Disagreement 2: Significance Versus Clinical Importance

顯著性陣營的最強論證是，它提供了一道防止自欺的門檻。原案例以三十名受試者比較正常組心率七十二加減五與異常組一百一十加減十五，獨立樣本 t 檢定得到極小的 p 值與很大的 Cohen's d，說明差異不可能是抽樣噪聲。沒有這道門檻，任何看似有趣的特徵差異都可能只是隨機波動，文獻將充斥不可重現的宣稱；顯著性檢定至少迫使研究者量化不確定性。

The strongest argument for significance testing is that it provides a barrier against self-deception. The original case compares thirty subjects with normal heart rate 72 ± 5 against an abnormal group at 110 ± 15; an independent-samples t-test yields a very small p-value and a large Cohen's d, showing the difference cannot be sampling noise. Without this barrier, any apparently interesting feature difference might be random fluctuation and the literature would fill with irreproducible claims; significance testing at least forces researchers to quantify uncertainty.

臨床重要性陣營的最強反駁是，p 值回答的是「差異是否存在」，不是「差異是否值得行動」。樣本夠大時，心率差兩次也能顯著，卻不改變任何治療決策；反之，小樣本中危險但未達顯著的訊號可能被錯誤放棄。因此報告必須同時給出效應量、信賴區間與最小臨床重要差異，並把統計結論翻譯成每千名病人多檢出或多誤報多少人。原案例的效應量確實巨大，但那是因為合成資料把兩組拉得極開，真實臨床資料的組間重疊通常大得多。

The strongest reply from the clinical-importance camp is that a p-value answers "does a difference exist", not "is the difference worth acting on". With a large enough sample, a two-beat heart-rate difference can be significant yet change no treatment decision; conversely, a dangerous but non-significant signal in a small sample may be wrongly abandoned. Reports must therefore give effect size, confidence interval and the minimal clinically important difference, and translate statistical conclusions into extra detections or false alarms per thousand patients. The effect size in the original case is indeed huge, but only because synthetic data pulled the groups far apart; real clinical data usually overlap much more.

### 根本分歧 3：機制模型對純數據模型 / Fundamental Disagreement 3: Mechanistic Versus Purely Data-Driven Models

機制模型陣營的最強論證是外推能力。一階藥物動力學模型用一個消除速率常數描述濃度衰減，配合 Emax 藥效模型，就能預測未曾測試的劑量與給藥間隔，並指出何時濃度跌破有效範圍；純數據模型在訓練劑量之外沒有依據，遇到新劑量只能猜測。原案例用指數衰減預測乙型阻斷劑對心率的影響，方向正確，但把劑量直接當濃度、把效應寫成線性，量綱與飽和效應都不正確，必須修正為濃度與 Emax 形式。

The strongest argument for mechanistic models is extrapolation. A first-order pharmacokinetic model describes concentration decay with one elimination rate constant and, combined with an Emax pharmacodynamic model, predicts untested doses and dosing intervals and identifies when concentration falls below the effective range; a purely data-driven model has no basis beyond its training doses and can only guess at a new dose. The original case used exponential decay to predict a beta-blocker's effect on heart rate, which is directionally right, but treated dose directly as concentration and wrote the effect as linear, which is dimensionally wrong and ignores saturation; it must be corrected to concentration with an Emax form.

$$
C(t) = C_0 e^{-kt}, \qquad E(C) = \frac{E_{\max} C}{EC_{50} + C}, \qquad t_{1/2} = \frac{\ln 2}{k}
$$

純數據陣營的最強反駁是，機制模型的好看來自它省略了真實世界的複雜性：吸收速率因人而異、受體密度隨疾病改變、共病藥物互相干擾，單一速率常數描述的病人並不存在。在資料充足時，數據模型能吸收這些未建模的變異，短期預測往往更準。務實的整合是把機制模型當先驗與約束，把數據模型當修正項，並用新資料持續更新參數，也就是貝氏更新與數位孿生的思路。

The strongest reply from the data-driven camp is that mechanistic elegance comes from omitting real-world complexity: absorption varies between people, receptor density changes with disease, and co-medications interact, so the patient described by a single rate constant does not exist. With sufficient data, data models absorb this unmodelled variation and often predict better in the short term. Pragmatic integration uses the mechanistic model as prior and constraint, the data model as a correction term, and continuously updates parameters with new data, which is the logic of Bayesian updating and digital twins.

## 十個深度問題 / Ten Deep Questions

以下十個深度問題不是背誦題，每題都要求把信號、統計與建模三層同時用上，並在詳解中給出可計算或可設計的答案。建議先獨立作答，再對照詳解檢查自己在哪一層漏了假設。

The following ten deep questions are not recall items; each requires using signal, statistical and modelling layers together, and the solutions give computable or designable answers. Attempt them independently first, then check against the solutions to see at which layer you dropped an assumption.

1. 深度問題一：採樣率五百赫茲、五十赫茲陷波 Q 值三十時，奈奎斯特頻率與陷波三 dB 帶寬各是多少？若電源頻率漂移，帶寬太窄會發生什麼事？
   Deep Question 1: At a sampling rate of 500 Hz with a 50 Hz notch of Q = 30, what are the Nyquist frequency and the notch 3 dB bandwidth? What happens if mains frequency drifts and the bandwidth is too narrow?
2. 深度問題二：演算法偵測到五十個 R 峰、真實有五十二個、其中五個是假陽性時，靈敏度是多少？為什麼特異度在現有資訊下不可計算？
   Deep Question 2: If an algorithm detects fifty R peaks, fifty-two truly exist, and five detections are false positives, what is the sensitivity? Why is specificity not computable from the given information?
3. 深度問題三：一階藥物動力學濃度 C(t) = 2e^(−0.2t) mg/L 時，初始濃度、半衰期與四小時後濃度各是多少？
   Deep Question 3: For first-order pharmacokinetics C(t) = 2e^(−0.2t) mg/L, what are the initial concentration, half-life and concentration after four hours?
4. 深度問題四：為什麼低頻與高頻功率必須由 RR 間期序列估計，而不能直接對心電圖波形做週期圖？
   Deep Question 4: Why must LF and HF power be estimated from the RR-interval series rather than from a periodogram of the raw ECG waveform?
5. 深度問題五：正常組心率七十二加減五、異常組一百一十加減十五、各三十人時，效應量約多大？為什麼這個數字不能直接當作臨床鑑別力的證據？
   Deep Question 5: With normal heart rate 72 ± 5, abnormal 110 ± 15 and thirty subjects per group, roughly how large is the effect size? Why can this number not be taken directly as evidence of clinical discrimination?
6. 深度問題六：零相位濾波在離線分析中精度較好，為什麼不能直接用於即時監測？應如何報告兩者的落差？
   Deep Question 6: Zero-phase filtering is more accurate offline, so why can it not be used directly for real-time monitoring? How should the gap be reported?
7. 深度問題七：心率門檻一百在加護病房與居家穿戴裝置應否相同？請用漏診與誤報成本說明。
   Deep Question 7: Should a heart-rate threshold of 100 be the same in intensive care and in a home wearable? Explain using the costs of missed cases and false alarms.
8. 深度問題八：原案例把藥物劑量直接當濃度、效應寫成線性，錯在哪裡？正確的 Emax 形式如何改變預測？
   Deep Question 8: The original case treated dose directly as concentration and wrote the effect as linear; where is the error? How does the correct Emax form change predictions?
9. 深度問題九：若要把合成資料練習升級為可投稿的驗證研究，資料、標註與統計設計各需要補什麼？
   Deep Question 9: To upgrade this synthetic exercise into a publishable validation study, what must be added in data, labelling and statistical design?
10. 深度問題十：診斷系統上線後如何監測效能漂移？哪些指標惡化時應觸發重新驗證或下線？
    Deep Question 10: After deployment, how should performance drift be monitored? Which deteriorating indicators should trigger revalidation or withdrawal?

## Deep Dive 深度探討 / Deep Dives

### Deep Dive 1：從電極到特徵的誤差預算 / Deep Dive 1: The Error Budget from Electrode to Feature

深度探討一追蹤誤差如何沿流水線放大。電極接觸不良使阻抗上升，放大器輸入噪聲與運動偽影同時增加；高通濾波移除漂移的同時也削弱 ST 段；R 峰偵測漏掉一拍，RR 間期立刻出現一個約兩倍長的假間期，平均心率被拉低、心率變異性被灌水、低高頻功率被污染。單一環節的小誤差，經非線性特徵運算後可能變成結論層級的錯誤，因此每個特徵都應附帶品質指標，例如訊號品質指數與被拒絕搏動比例。

Deep Dive 1 traces how error amplifies along the pipeline. Poor electrode contact raises impedance, increasing amplifier input noise and motion artefact together; high-pass filtering removes drift while also weakening the ST segment; if R-peak detection misses one beat, the RR series immediately gains a falsely doubled interval, mean heart rate is pulled down, variability is inflated, and LF/HF power is contaminated. Small errors in one stage can become conclusion-level errors after nonlinear feature computation, so every feature should carry quality indicators such as a signal-quality index and the proportion of rejected beats.

```mermaid
flowchart LR
    A[Electrode contact] --> B[Amplifier noise]
    B --> C[Filtering distortion]
    C --> D[Peak detection errors]
    D --> E[Feature bias]
    E --> F[Wrong threshold decision]
    F --> G[Clinical action]
    D -. quality index .-> H[Reject or flag segment]
    H -.-> E
```

誤差預算的實作方法是逐段注入已知擾動並量測輸出變化：加入已知振幅的五十赫茲干擾、模擬基線漂移、隨機刪去百分之二的 R 峰，觀察心率與低高頻比偏離多少。若某特徵在合理擾動下劇烈擺動，它就不適合單獨觸發警報，只能作為輔助資訊。這種敏感度分析比單一精度數字更能預測真實部署表現，因為真實世界的主要變異正是這些擾動。

The practical way to build an error budget is to inject known disturbances stage by stage and measure output change: add 50 Hz interference of known amplitude, simulate baseline wander, randomly delete two percent of R peaks, and observe how far heart rate and LF/HF move. If a feature swings wildly under plausible disturbance, it is unfit to trigger alarms alone and can serve only as supporting information. Such sensitivity analysis predicts real deployment performance better than a single accuracy number, because real-world variation consists largely of exactly these disturbances.

### Deep Dive 2：受試者工作特徵與工作點選擇 / Deep Dive 2: ROC Curves and Operating-Point Choice

深度探討二把門檻問題形式化。把心率門檻從六十掃到一百四十，每個門檻給出一對靈敏度與假陽性率，連成的曲線就是受試者工作特徵曲線，曲線下面積概括整體鑑別力。但面積不決定工作點：工作點由盛行率與成本決定，盛行率低時即使特異度很高，陽性預測值仍可能很低，警報大多是誤報。報告診斷工具時必須同時給出目標人群盛行率下的陽性與陰性預測值，否則靈敏度與特異度會誤導使用者。

Deep Dive 2 formalises the threshold problem. Sweeping the heart-rate threshold from 60 to 140 gives, at each threshold, a pair of sensitivity and false-positive rate; the curve they trace is the receiver operating characteristic curve, and its area summarises overall discrimination. But area does not choose the operating point: that is set by prevalence and costs, and when prevalence is low, positive predictive value can remain poor even with high specificity, so most alarms are false. Diagnostic tool reports must therefore include positive and negative predictive values at the target population's prevalence, otherwise sensitivity and specificity mislead users.

$$
\mathrm{PPV} = \frac{\mathrm{Se}\,\pi}{\mathrm{Se}\,\pi + (1-\mathrm{Sp})(1-\pi)}, \qquad \mathrm{Se} = \frac{TP}{TP+FN}, \quad \mathrm{Sp} = \frac{TN}{TN+FP}
$$

以靈敏度與特異度各百分之九十、盛行率百分之一為例，陽性預測值只有約百分之八點三，也就是十二次警報中約十一次是誤報；同一工具用在盛行率百分之三十的加護病房，陽性預測值升至約百分之七十九。這組算術說明為什麼「精度百分之九十」的行銷語言沒有意義，也說明部署前必須先定義使用場景，再談門檻。詳解七會把成本權重寫進最佳門檻的選擇公式。

With sensitivity and specificity both at ninety percent and prevalence at one percent, positive predictive value is only about 8.3 percent, meaning roughly eleven of twelve alarms are false; the same tool in an intensive care unit with thirty percent prevalence reaches a positive predictive value near seventy-nine percent. This arithmetic shows why marketing language about "ninety percent accuracy" is meaningless and why the use setting must be defined before thresholds are discussed. Solution 7 writes cost weights into the optimal-threshold formula.

### Deep Dive 3：心率變異性的正確估計 / Deep Dive 3: Estimating Heart-Rate Variability Correctly

深度探討三修正原案例最關鍵的方法錯誤。正確流程是先偵測 R 峰、建立 RR 間期序列、剔除異位搏動與偽影造成的異常間期、把不均勻採樣的間期序列插值重採樣至固定頻率（常用四赫茲）、去趨勢後再以 Welch 法或自回歸模型估計頻譜，最後在零點零四至零點一五與零點一五至零點四赫茲頻帶積分。紀錄長度也重要：低頻頻帶下限零點零四赫茲的週期是二十五秒，十秒紀錄連一個完整週期都沒有，低頻功率估計在原理上就不可靠，標準短期紀錄通常要求五分鐘。

Deep Dive 3 corrects the original case's most important methodological error. The correct pipeline detects R peaks, builds the RR-interval series, removes abnormal intervals from ectopic beats and artefact, interpolates the unevenly sampled series to a fixed rate (commonly 4 Hz), detrends it, estimates the spectrum by Welch's method or an autoregressive model, and finally integrates over 0.04–0.15 and 0.15–0.4 Hz. Record length also matters: the lower edge of the LF band, 0.04 Hz, has a period of twenty-five seconds, so a ten-second record does not contain even one full cycle and LF estimation is unreliable in principle; standard short-term recordings usually require five minutes.

```mermaid
flowchart TD
    A[R peaks] --> B[RR interval series]
    B --> C[Remove ectopic and artefact intervals]
    C --> D[Interpolate and resample at 4 Hz]
    D --> E[Detrend]
    E --> F[Welch or autoregressive spectrum]
    F --> G[Integrate LF 0.04-0.15 Hz]
    F --> H[Integrate HF 0.15-0.4 Hz]
    G --> I[LF/HF with quality flags]
    H --> I
```

低高頻比的生理詮釋也需要克制。早期文獻把低頻視為交感、高頻視為副交感、比值視為交感副交感平衡，但後續研究顯示低頻同時受交感與副交感影響，比值不能簡單等同於交感優勢。原案例規則「比值大於二即交感優勢」只能當教學示意，臨床報告應同時呈現呼吸速率、姿勢、時段與藥物等混雜因素，並避免單一比值的過度詮釋。特徵命名越生理化，越需要證據支撐。

Physiological interpretation of LF/HF also needs restraint. Early literature treated LF as sympathetic, HF as parasympathetic and the ratio as sympathovagal balance, but later work showed LF is influenced by both branches, so the ratio cannot simply equal sympathetic dominance. The original rule "ratio above two means sympathetic dominance" is a teaching illustration only; clinical reports should present confounders such as respiratory rate, posture, time of day and medication, and avoid over-interpreting a single ratio. The more physiological a feature's name, the more evidence it requires.

### Deep Dive 4：從群體統計到個人預測 / Deep Dive 4: From Population Statistics to Individual Prediction

深度探討四區分兩個常被混淆的推論方向。t 檢定與效應量描述群體平均差異，回答「這兩組是否不同」；診斷工具面對的卻是個人，回答「這位病人屬於哪一組」。群體差異顯著不保證個人分類準確，因為組內變異決定重疊程度；反之，個人預測模型也必須在群體層面校準，否則對每個人的機率宣稱都不可信。整合流水線必須同時報告群體推論與個人預測兩套指標，缺一不可。

Deep Dive 4 distinguishes two often-confused directions of inference. A t-test and effect size describe group mean differences and answer "are these groups different"; a diagnostic tool faces an individual and answers "which group does this patient belong to". A significant group difference does not guarantee accurate individual classification, because within-group variation sets the overlap; conversely, an individual prediction model must be calibrated at population level or its per-person probability claims are untrustworthy. An integrated pipeline must report both group-inference and individual-prediction metrics; neither alone suffices.

$$
t = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{s_p^2\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}}, \qquad d = \frac{\bar{x}_1 - \bar{x}_2}{s_p}
$$

個人化還涉及基線。同一位病人心率從平時五十五升到九十五，雖然未跨過一百的門檻，卻可能是重要變化；另一位病人平時心率九十八，跨過一百毫無意義。固定門檻忽略個人基線，是規則式系統的結構性弱點；加入個人歷史的自適應門檻能改善偵測，卻帶來冷啟動與基線污染問題，異常期若被納入基線學習，系統會把病態學成正常。設計時必須規定基線更新的凍結條件。

Personalisation also involves baselines. A patient whose heart rate rises from a usual 55 to 95 has not crossed the threshold of 100, yet the change may be important; another patient habitually at 98 crosses 100 meaninglessly. Fixed thresholds ignoring personal baselines are a structural weakness of rule-based systems; adaptive thresholds using personal history improve detection but bring cold-start and baseline-contamination problems, since if an abnormal period is learned into the baseline the system learns pathology as normal. Design must specify conditions that freeze baseline updating.

### Deep Dive 5：藥物動力學與藥效學的耦合 / Deep Dive 5: Coupling Pharmacokinetics and Pharmacodynamics

深度探討五把第十一週的建模接回診斷決策。偵測到心搏過速只是起點，臨床問題是是否介入、用什麼劑量、多久見效、何時過量。一階藥物動力學給出濃度隨時間的衰減，Emax 模型把濃度轉成心率下降幅度，兩者耦合後能畫出預測心率曲線與不確定性帶。原案例的線性寫法在高劑量時預測心率可降至負值，暴露了線性外推的荒謬；Emax 形式保證效應飽和於最大效應，符合受體佔據的生理學。

Deep Dive 5 connects Week 11 modelling back to diagnostic decisions. Detecting tachycardia is only the start; the clinical questions are whether to intervene, at what dose, how soon effect appears, and when it becomes excessive. First-order pharmacokinetics gives concentration decay over time, the Emax model converts concentration into heart-rate reduction, and coupling them yields a predicted heart-rate curve with an uncertainty band. The original linear form predicts heart rate falling below zero at high doses, exposing the absurdity of linear extrapolation; the Emax form saturates at maximum effect, matching receptor-occupancy physiology.

```mermaid
classDiagram
    class Patient {
        +baselineHR
        +weight
        +renalFunction
    }
    class PKModel {
        +eliminationRate k
        +concentration(t)
        +halfLife()
    }
    class PDModel {
        +Emax
        +EC50
        +effect(concentration)
    }
    class Monitor {
        +measuredHR
        +alarmState
        +updatePrediction()
    }
    Patient --> PKModel
    PKModel --> PDModel
    PDModel --> Monitor
    Monitor --> Patient : feedback
```

耦合模型還必須處理個體差異與安全邊界。消除速率受肝腎功能影響，EC50 受受體密度與共病藥物影響，同一劑量在不同病人身上的心率曲線可以相差數倍。實務上以群體藥物動力學估計參數分布，再用個人量測做貝氏更新，並設定心率下限警報防止過度抑制。模型預測永遠要與即時量測對照，偏離過大時應相信量測並檢查模型假設，而不是反過來。

Coupled models must also handle individual differences and safety bounds. Elimination rate depends on hepatic and renal function, EC50 on receptor density and co-medication, so the same dose can produce heart-rate curves differing severalfold between patients. In practice, population pharmacokinetics estimates parameter distributions, individual measurements update them by Bayesian methods, and a lower heart-rate alarm guards against over-suppression. Model predictions must always be checked against live measurement; when they diverge greatly, trust the measurement and inspect model assumptions, not the reverse.

## 能力檢查清單的整合讀法 / Reading the Competency Checklist as Integration

原教材的檢查清單按週列出技能：第七週信號分類、卷積與線性非時變系統，第八週傅立葉變換、採樣定理與快速傅立葉變換，第九週有限與無限脈衝響應濾波器設計，第十週 t 檢定、變異數分析、錯誤類型與檢定力，第十一週常微分方程、Hodgkin–Huxley 模型與藥物動力學，第十二週整合流水線。整合讀法是把每一項技能對應到流水線的一個失效模式：不懂採樣定理就會混疊，不懂濾波相位就會錯位峰值，不懂檢定力就會設計出注定無結論的驗證研究，不懂藥物動力學就會把劑量當濃度。

The original checklist lists skills by week: Week 7 signal classification, convolution and linear time-invariant systems; Week 8 Fourier transforms, the sampling theorem and the fast Fourier transform; Week 9 finite and infinite impulse response filter design; Week 10 t-tests, analysis of variance, error types and power; Week 11 ordinary differential equations, the Hodgkin–Huxley model and pharmacokinetics; Week 12 the integrated pipeline. The integrated reading maps each skill to a pipeline failure mode: without the sampling theorem comes aliasing, without filter phase comes misplaced peaks, without power comes a validation study doomed to be inconclusive, and without pharmacokinetics comes treating dose as concentration.

```mermaid
gantt
    title Phase 2 Integration Timeline
    dateFormat YYYY-MM-DD
    section Signals
    Weeks 7-9 signals Fourier filters :a1, 2026-01-05, 21d
    section Statistics
    Week 10 biostatistics :a2, after a1, 7d
    section Modelling
    Week 11 physiological modelling :a3, after a2, 7d
    section Integration
    Week 12 diagnostic pipeline :a4, after a3, 7d
```

檢查清單的正確用法不是逐項打勾後宣稱完成，而是用它做設計審查：每個勾選項都要能指出它在流水線中的位置、它的假設、以及它失敗時的可觀測症狀。例如「理解線性相位重要性」要能翻譯成「有限脈衝響應濾波器延遲固定、峰值間距不被扭曲，適合量測 RR 間期」。把抽象技能翻譯成可觀測後果，整合才算真正發生。

The checklist's correct use is not ticking items and declaring completion, but design review: each item should identify its place in the pipeline, its assumptions, and the observable symptom when it fails. For example, "understanding linear phase" should translate into "a finite impulse response filter has constant delay and does not distort peak spacing, suiting RR-interval measurement". Translating abstract skills into observable consequences is when integration has actually happened.

## 十個深度問題詳解 / Detailed Solutions to the Ten Deep Questions

### 詳解 1 / Solution 1

採樣率五百赫茲的奈奎斯特頻率是二百五十赫茲，代表數位系統原則上能表示二百五十赫茲以下的成分，前提是類比前端已移除更高頻成分。五十赫茲陷波、品質因子三十的三 dB 帶寬是五十除以三十，約一點六七赫茲；原教材模擬題用六十赫茲計算得二赫茲，方法相同，只是電源頻率因地區而異，香港與多數歐洲地區為五十赫茲，北美為六十赫茲，部署前必須確認當地規格。

The Nyquist frequency at a 500 Hz sampling rate is 250 Hz, meaning the digital system can in principle represent components below 250 Hz, provided the analogue front end has removed higher frequencies. A 50 Hz notch with quality factor 30 has a 3 dB bandwidth of 50 divided by 30, about 1.67 Hz; the original mock question used 60 Hz to get 2 Hz, the same method with a different mains frequency, since Hong Kong and most of Europe use 50 Hz while North America uses 60 Hz, and local specification must be confirmed before deployment.

帶寬太窄的風險是電源頻率漂移或裝置時鐘誤差使干擾落在陷波之外，抑制效果驟降；帶寬太寬則挖掉更多 QRS 能量並引入振鈴。工程折衷是量測實際干擾頻譜後選 Q 值，或使用自適應陷波追蹤干擾頻率。還要注意陷波只處理基頻，電源諧波在一百、一百五十赫茲處仍可能存在，需要一併評估。

The risk of too narrow a bandwidth is that mains drift or device clock error moves interference outside the notch and suppression collapses; too wide a bandwidth removes more QRS energy and introduces ringing. The engineering compromise is to measure the actual interference spectrum before choosing Q, or to use an adaptive notch that tracks the interference frequency. Note also that a notch handles only the fundamental; mains harmonics at 100 and 150 Hz may remain and must be assessed too.

### 詳解 2 / Solution 2

先把偵測數拆開：演算法共報告五十個峰，其中五個是假陽性，所以真陽性是四十五個；真實峰共五十二個，所以假陰性是七個。靈敏度等於真陽性除以真陽性加假陰性，即四十五除以五十二，約百分之八十六點五。原教材把真陽性誤寫為五十，得到約百分之九十六的過高靈敏度，這是典型的分母混淆，修正後演算法表現明顯較差，也更接近真實開發中會遇到的數字。

First decompose the detections: the algorithm reports fifty peaks in total, five of which are false positives, so true positives number forty-five; fifty-two true peaks exist, so false negatives number seven. Sensitivity equals true positives over true positives plus false negatives, that is forty-five over fifty-two, about 86.5 percent. The original material mistakenly wrote true positives as fifty, obtaining an inflated sensitivity near ninety-six percent; this is a classic denominator confusion, and after correction the algorithm looks clearly weaker and closer to numbers met in real development.

特異度需要真陰性數量，也就是所有真非事件中被正確判為非事件的數量。連續心電圖沒有天然的「非峰總數」，必須先定義評估單位，例如把紀錄切成零點五秒窗口、或以逐樣本分類計算，否則分母不存在。正確報告方式是給出靈敏度與每小時假陽性次數，後者是連續監測的標準指標；若題目堅持要特異度，必須先補上真陰性的定義與數量。

Specificity needs the number of true negatives, that is, true non-events correctly judged as non-events. A continuous ECG has no natural "total number of non-peaks"; the evaluation unit must be defined first, for example by cutting the record into half-second windows or scoring sample by sample, otherwise the denominator does not exist. Correct reporting gives sensitivity together with false positives per hour, the standard metric for continuous monitoring; if specificity is insisted upon, the definition and count of true negatives must be supplied first.

### 詳解 3 / Solution 3

濃度函數 C(t) = 2e^(−0.2t) mg/L 在 t 等於零時指數項為一，初始濃度是二 mg/L。半衰期由濃度降至一半求得：令 e^(−0.2t) 等於零點五，取對數得 t 等於 ln 2 除以零點二，約三點四七小時。四小時後濃度是二乘以 e 的負零點八次方，約零點九零 mg/L；注意四小時略長於一個半衰期，所以濃度略低於一 mg/L，量級自洽，可作快速檢查。

The concentration function C(t) = 2e^(−0.2t) mg/L has exponential term equal to one at t = 0, so initial concentration is 2 mg/L. Half-life comes from setting concentration to half: e^(−0.2t) = 0.5 gives, on taking logarithms, t = ln 2 divided by 0.2, about 3.47 hours. After four hours concentration is two times e to the power −0.8, about 0.90 mg/L; note four hours is slightly more than one half-life, so concentration slightly below 1 mg/L is self-consistent and serves as a quick check.

這個模型隱含三個假設：藥物瞬間分布完成、消除速率與濃度成正比、參數不隨時間與個體改變。真實口服給藥還有吸收相，濃度先升後降，需要吸收速率常數的雙指數模型；重複給藥則要疊加每一劑的貢獻並考慮累積。把假設寫出來，模型才知道自己的邊界在哪裡。

The model hides three assumptions: distribution is instantaneous, elimination rate is proportional to concentration, and parameters do not change with time or individual. Real oral dosing has an absorption phase where concentration rises then falls, needing a two-exponential model with an absorption rate constant; repeated dosing requires superposing each dose and accounting for accumulation. Writing assumptions down is how a model knows its own boundaries.

### 詳解 4 / Solution 4

低頻與高頻功率描述的是心跳間距如何被自主神經系統調變，調變訊號存在於 RR 間期隨時間的變化中，而不是單次波形的形狀中。對原始心電圖做週期圖，頻譜由 QRS 形態、心率基頻與其諧波主導，零點零四至零點四赫茲頻帶的能量主要來自基線與窗口效應，與交感副交感調變無關。原案例在這一步得到的是無生理意義的數字，後續以比值大於二判交感優勢的規則因此失去基礎。

LF and HF power describe how beat spacing is modulated by the autonomic nervous system, and that modulation signal lives in how RR intervals vary over time, not in single-waveform shape. A periodogram of the raw ECG is dominated by QRS morphology, the heart-rate fundamental and its harmonics, while energy in the 0.04–0.4 Hz band comes mainly from baseline and windowing effects, unrelated to autonomic modulation. The original case therefore produced numbers without physiological meaning at this step, and the downstream rule labelling a ratio above two as sympathetic dominance loses its foundation.

正確做法如深度探討三所述：由 RR 序列建心動週期圖、清理異常間期、插值重採樣、去趨勢、估計頻譜再積分頻帶，並確保紀錄長度足以支撐低頻估計，短期標準為五分鐘。十秒合成紀錄只適合示範程式介面，不能產出可詮釋的低高頻比；教學上應明說這一點，避免學生把示範輸出當成生理結論。

The correct approach, as in Deep Dive 3, builds the tachogram from the RR series, cleans abnormal intervals, interpolates and resamples, detrends, estimates the spectrum and integrates the bands, ensuring record length supports LF estimation, with five minutes as the short-term standard. A ten-second synthetic record can only demonstrate code interfaces and cannot yield an interpretable LF/HF ratio; teaching should say this explicitly so students do not take demonstration output as physiological conclusions.

### 詳解 5 / Solution 5

兩組平均差是三十八 bpm，合併標準差約為根號下二十五加二百二十五再除以二，約十一點二 bpm，Cohen's d 約三點四，屬於極大效應。t 統計量約為三十八除以十一點二乘以根號下十五分之一，約十三，p 值遠小於零點零零一。在合成資料的世界裡，這個特徵幾乎完美分開兩組；但這正是合成資料的陷阱，參數是作者親手拉開的，分開程度只反映作者的設定，不反映臨床現實。

The mean difference is 38 bpm and the pooled standard deviation is about the square root of (25 + 225)/2, roughly 11.2 bpm, giving Cohen's d of about 3.4, an extremely large effect. The t statistic is about 38 divided by 11.2 times the square root of one fifteenth, roughly 13, with p far below 0.001. In the synthetic world this feature almost perfectly separates the groups; but that is precisely the synthetic-data trap, since the author pulled the parameters apart by hand and the separation reflects the author's settings, not clinical reality.

臨床鑑別力需要在真實病人光譜上評估：包含邊界病例、共病、用藥與不同裝置的資料，並報告受試者工作特徵曲線下面積、校準與決策曲線。心率本身對心律失常的鑑別力有限，因為運動、發燒、焦慮與甲狀腺功能亢進都能造成心搏過速，節律規律性與波形形態才是關鍵。效應量大只說明合成設定分得開，不說明工具能用。

Clinical discrimination must be assessed on a real patient spectrum including borderline cases, comorbidity, medication and different devices, reporting area under the ROC curve, calibration and decision curves. Heart rate alone discriminates arrhythmia weakly, because exercise, fever, anxiety and hyperthyroidism all cause tachycardia, while rhythm regularity and waveform morphology are decisive. A large effect size only shows the synthetic settings separate well, not that the tool is usable.

### 詳解 6 / Solution 6

零相位濾波把訊號正向濾一次、反向再濾一次，相位延遲互相抵消，但反向濾波需要整段訊號的未來樣本，屬於非因果處理。即時監測在任一時刻只能使用過去與現在的樣本，無法等待未來，因此只能用因果濾波並接受群延遲；若硬把離線程式搬上裝置，警報會延遲整段緩衝時間，失去即時意義。原案例使用 filtfilt 屬於離線示範，報告時必須標明。

Zero-phase filtering filters the signal forward then backward so phase delays cancel, but backward filtering needs future samples of the whole record and is therefore non-causal. Real-time monitoring can use only past and present samples at any moment and cannot wait for the future, so it must use causal filters and accept group delay; transplanting offline code onto a device would delay alarms by the whole buffer length and destroy real-time meaning. The original case's use of filtfilt is an offline demonstration and must be labelled as such.

正確報告方式是並列兩組結果：離線零相位處理的精度作為方法上限，即時因果處理的精度與延遲作為部署預期，並說明延遲預算如何分配給濾波、偵測確認與警報傳輸。監管與臨床評估看的是部署預期，不是方法上限；把上限當預期宣傳，是醫療軟體常見的誤導來源。

Correct reporting places both results side by side: offline zero-phase accuracy as the method's ceiling, and real-time causal accuracy with latency as the deployment expectation, explaining how the latency budget is divided among filtering, detection confirmation and alarm transmission. Regulators and clinicians judge the deployment expectation, not the ceiling; advertising the ceiling as the expectation is a common source of misleading claims in medical software.

### 詳解 7 / Solution 7

門檻選擇可寫成成本最小化：總成本等於漏診成本乘以假陰性數，加上誤報成本乘以假陽性數，最佳門檻使邊際上多檢出一例的收益等於多誤報的代價。加護病房漏掉致命心律的成本極高、人力可即時確認警報，所以門檻應偏低、靈敏度優先；居家裝置誤報成本以使用者棄用與警報疲勞的形式出現，盛行率又低，所以門檻應偏高、特異度優先。同一個一百的切點不可能同時適合兩者。

Threshold choice can be written as cost minimisation: total cost equals missed-case cost times false negatives plus false-alarm cost times false positives, and the optimal threshold equates the marginal benefit of one more detection with the marginal cost of more false alarms. In intensive care, missing a lethal rhythm is extremely costly and staff can confirm alarms immediately, so thresholds should be low and sensitivity prioritised; at home, false-alarm cost appears as user abandonment and alarm fatigue and prevalence is low, so thresholds should be high and specificity prioritised. A single cut point of 100 cannot suit both.

$$
\theta^* = \arg\min_\theta \; \big[ C_{\mathrm{FN}} \cdot FN(\theta) + C_{\mathrm{FP}} \cdot FP(\theta) \big]
$$

還要考慮確認機制如何改變成本。若警報先經第二階段演算法或人工複核才通知使用者，誤報成本下降，門檻可以放寬；若警報直接觸發用藥，誤報成本陡升，門檻必須收緊並加入多重確認。門檻因此是系統設計的一部分，不能在演算法完成後才隨手選定。

Confirmation mechanisms also change costs. If alarms pass a second-stage algorithm or human review before reaching the user, false-alarm cost falls and thresholds can loosen; if an alarm directly triggers medication, false-alarm cost rises steeply and thresholds must tighten with multiple confirmations. Thresholds are thus part of system design, not something chosen casually after the algorithm is finished.

### 詳解 8 / Solution 8

原案例的預測函數把劑量五十毫克直接乘上指數衰減當作濃度，再以線性係數換算心率下降，量綱上毫克不等於濃度，缺少分布容積；效應上線性外推使大劑量預測心率為負，違反受體飽和。正確寫法先由劑量與分布容積得到初始濃度，經一階消除得到濃度曲線，再以 Emax 模型把濃度轉成效應，效應上限為最大心率下降幅度，EC50 是達到半數最大效應的濃度。

The original prediction function multiplied a 50 mg dose directly by exponential decay as if it were concentration, then converted linearly to heart-rate reduction; dimensionally milligrams are not concentration, lacking a volume of distribution, and linear extrapolation predicts negative heart rate at large doses, violating receptor saturation. The correct form derives initial concentration from dose and volume of distribution, obtains the concentration curve by first-order elimination, then converts concentration to effect with an Emax model whose ceiling is the maximum heart-rate reduction and whose EC50 is the concentration at half-maximal effect.

$$
C_0 = \frac{\mathrm{Dose}}{V_d}, \qquad \Delta \mathrm{HR}(t) = \frac{E_{\max} C(t)}{EC_{50} + C(t)}
$$

Emax 形式改變了劑量決策的直覺：濃度遠低於 EC50 時效應近似線性，加倍劑量約加倍效應；濃度遠高於 EC50 時效應飽和，加倍劑量只延長作用時間、幾乎不加深效應，卻增加副作用風險。原案例在兩小時與五小時讀取預測心率的練習，換成正確模型後應同時報告參數來源與不確定性，否則小數點後一位的數字只是假精確。

The Emax form changes dose-decision intuition: when concentration is far below EC50 the effect is nearly linear and doubling dose roughly doubles effect; when far above EC50 the effect saturates and doubling dose mainly prolongs duration with little extra depth, while increasing adverse-effect risk. The original exercise reading predicted heart rate at two and five hours should, under the correct model, also report parameter sources and uncertainty, otherwise a number quoted to one decimal place is false precision.

### 詳解 9 / Solution 9

資料方面，需要真實病人光譜的紀錄而非合成波形，涵蓋不同年齡、共病、用藥、裝置與電極位置，並預先定義納入排除標準。標註方面，需要至少兩位獨立專家盲法標註、仲裁不一致、報告標註者間一致性，因為標註噪聲會給效能設下天花板。資料分割必須以病人為單位而非以片段為單位，否則同一病人的片段同時出現在訓練與測試集會造成洩漏，精度虛高。

For data, records must come from a real patient spectrum rather than synthetic waveforms, covering varied age, comorbidity, medication, devices and electrode positions, with pre-defined inclusion and exclusion criteria. For labelling, at least two independent experts should label blindly, disagreements should be arbitrated, and inter-rater agreement reported, because label noise caps achievable performance. Data splitting must be by patient, not by segment, otherwise segments from one patient appearing in both training and test sets cause leakage and inflated accuracy.

統計設計方面，需要事前註冊主要指標與門檻、以檢定力分析決定樣本數、報告信賴區間而非只有點估計、做校準與決策曲線分析，並在外部機構資料上驗證。還要預先規定亞組分析，檢查效能在年齡、性別與裝置上的公平性。做到這些，合成練習才升級為能支持臨床宣稱的證據；缺任何一項，結論都應降級為探索性。

For statistical design, the primary metric and threshold should be pre-registered, sample size set by power analysis, confidence intervals reported rather than point estimates alone, calibration and decision-curve analysis performed, and validation done on external institutions' data. Subgroup analyses should be pre-specified to check fairness across age, sex and device. Only with all of these does a synthetic exercise become evidence supporting clinical claims; missing any one, conclusions should be downgraded to exploratory.

### 詳解 10 / Solution 10

上線後監測分三層：輸入層看訊號品質、缺失率與裝置分布是否改變；輸出層看警報率、陽性比例與信心分布是否漂移；結果層看經人工確認的真陽性率、漏診事件與臨床結局。輸入漂移常是效能漂移的先兆，例如新裝置上市或電極供應商更換後，波形統計悄悄改變，模型在不知不覺中失效。監測指標應設控制界限並定期審查，而不是出事後才回頭查。

Post-deployment monitoring has three layers: the input layer watches signal quality, missingness and device mix; the output layer watches alarm rate, positive proportion and confidence distribution for drift; the outcome layer watches human-confirmed true-positive rate, missed events and clinical outcomes. Input drift often precedes performance drift, for example when a new device launches or electrode supplier changes and waveform statistics quietly shift, silently invalidating the model. Monitoring metrics need control limits and scheduled review, not investigation only after an incident.

觸發重新驗證的條件應事前寫明：警報率偏離基線超過約定幅度、確認陽性率跌破下限、特定亞組效能顯著惡化、或出現與工具相關的嚴重不良事件。觸發後先凍結自動更新、回溯受影響病例、判斷是資料問題、模型問題還是臨床流程問題，修正後重新走驗證流程才可恢復。無法修復或風險超過收益時應下線，並通知所有使用單位，這是診斷工具生命週期管理的基本責任。

Triggers for revalidation should be written in advance: alarm rate deviating from baseline beyond an agreed margin, confirmed positive rate falling below a floor, significant deterioration in a specific subgroup, or a serious adverse event linked to the tool. On triggering, freeze automatic updates, trace affected cases, determine whether the problem is data, model or clinical workflow, and re-run validation after correction before restoring service. If repair is impossible or risk exceeds benefit, withdraw the tool and notify all user sites; this is basic lifecycle responsibility for diagnostic tools.

## 本章小結 / Chapter Summary

本章把第七至十一週的技能組裝成一條診斷流水線，並示範整合的真正工作：追蹤誤差、修正錯誤特徵、區分群體推論與個人預測、把門檻當價值判斷、把藥物模型寫回正確量綱。原案例的合成數字保留為練習參數，但每一個結論都被限定在其證據等級之內。能說清楚自己的工具在哪裡失效，比宣稱它有多準更接近工程專業。

This chapter assembled the skills of Weeks 7 to 11 into a diagnostic pipeline and demonstrated what integration really involves: tracking error, correcting wrong features, distinguishing group inference from individual prediction, treating thresholds as value judgements, and restoring drug models to correct dimensions. The original case's synthetic numbers remain as exercise parameters, but every conclusion is confined to its evidence level. Being able to state where your tool fails is closer to engineering professionalism than claiming how accurate it is.

下一步練習建議把本章流水線改寫成因果即時版本：以因果濾波取代零相位濾波、以 RR 序列正確估計心率變異性、以成本函數選擇門檻、以 Emax 模型預測藥效，並為每一步寫下假設與失效症狀。完成後用檢查清單逐項審查，確認每個技能都能對應到一個可觀測後果。這份審查紀錄，就是進入第三階段臨床應用的入場券。

As a next exercise, rewrite this chapter's pipeline as a causal real-time version: replace zero-phase with causal filtering, estimate heart-rate variability correctly from the RR series, choose thresholds by a cost function, predict drug effect with an Emax model, and write down assumptions and failure symptoms for each step. Then audit it item by item against the checklist, confirming each skill maps to an observable consequence. That audit record is the entry ticket to Phase 3 clinical applications.

## 參考文獻 / References

- Pan and Tompkins (1985). A real-time QRS detection algorithm. IEEE Transactions on Biomedical Engineering.
- Task Force (1996), European Society of Cardiology. Heart rate variability: standards of measurement, physiological interpretation and clinical use. Circulation.
- Malik (1996). Heart rate variability: standards of measurement, physiological interpretation, and clinical use. European Heart Journal.
- Cohen (1988). Statistical Power Analysis for the Behavioral Sciences. Lawrence Erlbaum Associates.
- Hanley and McNeil (1982). The meaning and use of the area under a receiver operating characteristic curve. Radiology.
- Rangayyan (2015). Biomedical Signal Analysis: A Case-Study Approach. Wiley-IEEE Press.
- Rowland and Tozer (2011). Clinical Pharmacokinetics and Pharmacodynamics: Concepts and Applications. Lippincott Williams and Wilkins.
- Billman (2013). The LF/HF ratio does not accurately measure cardiac sympatho-vagal balance. Frontiers in Physiology.
- Rajpurkar et al. (2017). Cardiologist-level arrhythmia detection with convolutional neural networks. arXiv preprint.
- Steyerberg et al. (2010). Assessing the performance of prediction models: a framework for traditional and novel measures. Epidemiology.
