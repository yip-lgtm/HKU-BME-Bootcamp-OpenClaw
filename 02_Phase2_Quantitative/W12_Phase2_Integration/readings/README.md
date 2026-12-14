# Week 12 Readings — Phase 2 Integration + Diagnostic Tool Development
# 第十二週閱讀 — 第二階段整合與診斷工具開發

## 導論：整合不是把五週內容拼在一起 / Introduction: Integration Is Not Stapling Five Weeks Together

第二階段（Weeks 7–11）表面上是五個科目：訊號分類與線性時不變系統、傅立葉變換、濾波器設計、假設檢定、常微分方程模型。第十二週的任務不是再學一個新工具，而是證明你能把這些工具組成一條可辯護的證據鏈：從病人身上取得訊號，經過前處理與特徵萃取，作出分類或預測，最後把輸出翻譯成臨床人員可以行動、監管機構可以審查、病人可以信任的決定。整合的困難不在於每個環節的公式，而在於環節之間的介面：採樣率決定了你能看見甚麼頻率，濾波決定了你保留甚麼生理資訊，特徵定義決定了統計檢定在檢定甚麼，而模型假設決定了結論能外推到哪一群病人。任何一個介面出錯，下游再精緻的演算法也只是在精確地處理錯誤的問題。

Phase 2 (Weeks 7–11) looks like five separate subjects: signal classification and linear time-invariant systems, Fourier transforms, filter design, hypothesis testing, and ordinary differential equation models. The task of Week 12 is not to learn one more tool, but to prove that you can assemble these tools into a defensible chain of evidence: acquire a signal from a patient, preprocess it, extract features, classify or predict, and finally translate the output into a decision that clinicians can act on, regulators can audit, and patients can trust. The difficulty of integration lies not in the formula inside each stage but in the interfaces between stages: the sampling rate decides which frequencies you can see, filtering decides which physiological information survives, feature definitions decide what a statistical test is actually testing, and modelling assumptions decide to which patient population a conclusion may be extrapolated. If any interface is wrong, a sophisticated downstream algorithm merely processes the wrong problem very precisely.

本章對應香港大學生物醫學工程課程 BMED2500（Signals and Systems）與 BMED3603（Biostatistics and Modeling）的整合複習，並為專題研習（capstone）的工程設計流程作準備。指定閱讀包括 Rangayyan (2015)《Biomedical Signal Analysis》第二版第 7 至 10 章的進階應用、Oppenheim 等人的訊號與系統、Bland 的醫學統計、Keenan 與 Cobelli 的生物醫學模型，以及 Webster (2010)《Medical Instrumentation》第四版第 15 章關於診斷設備的討論。閱讀這些文本時，請不要把它們當作互不相干的書目清單，而要追問每本書在證據鏈中負責哪一環、它作了甚麼假設、以及它的結論需要甚麼條件才成立。

This chapter supports an integrated review of the University of Hong Kong biomedical engineering courses BMED2500 (Signals and Systems) and BMED3603 (Biostatistics and Modeling), and prepares students for the engineering design process of the capstone project. Assigned reading includes Chapters 7–10 on advanced applications in Rangayyan (2015), *Biomedical Signal Analysis*, second edition, signal and systems material associated with Oppenheim and colleagues, medical statistics associated with Bland, biomedical modelling associated with Keenan and Cobelli, and Chapter 15 on diagnostic equipment in Webster (2010), *Medical Instrumentation*, fourth edition. When reading these texts, do not treat them as an unrelated bibliography; ask which link of the evidence chain each book is responsible for, what assumptions it makes, and under what conditions its conclusions hold.

學完本週後，你應該能夠完成六件事。第一，把訊號處理（濾波、快速傅立葉變換）與統計分析（假設檢定）接起來，而不是先「清洗」數據再假裝清洗沒有改變分佈。第二，把數學模型（常微分方程）與實驗數據擬合結合，並報告參數的不確定性。第三，設計一條完整的診斷工具流程：訊號擷取、前處理、特徵萃取、分類、臨床輸出。第四，以金標準臨床量測驗證演算法。第五，按 IEEE／ACM 標準撰寫技術報告。第六，以適當的統計嚴謹度與臨床相關性呈現結果，並以綜合專題證明第二階段的能力。這六項目標中，前三項是工程能力，後三項是溝通與驗證能力；在真實醫療器材開發中，後三項往往決定產品能否上市。

By the end of this week you should be able to do six things. First, connect signal processing (filtering and the fast Fourier transform) with statistical analysis (hypothesis testing), rather than "cleaning" data and then pretending the cleaning did not change its distribution. Second, combine mathematical modelling (ordinary differential equations) with experimental data fitting and report parameter uncertainty. Third, design a complete diagnostic tool pipeline: signal acquisition, preprocessing, feature extraction, classification, and clinical output. Fourth, validate an algorithm against gold-standard clinical measures. Fifth, write a technical report following IEEE/ACM standards. Sixth, present results with appropriate statistical rigour and clinical relevance, demonstrating Phase 2 competency through a comprehensive capstone project. The first three objectives are engineering abilities; the last three are communication and validation abilities. In real medical device development, the last three often determine whether a product reaches the market.

## 雙語關鍵概念表 / Bilingual Key Concepts Table

| 中文概念 | English Concept | 定義要點 / Defining Idea | 整合角色 / Integration Role |
|---|---|---|---|
| 訊號擷取 | Signal acquisition | 以感測器與類比數位轉換取得生理訊號 | 決定頻寬、解析度與偽影來源 |
| 採樣定理 | Sampling theorem | 採樣率須高於最高頻率兩倍以避免混疊 | Week 8；ECG 例為 500 Hz |
| 前處理 | Preprocessing | 濾波、去趨勢、偽影抑制 | Week 9；帶通 0.5–50 Hz、陷波 50 Hz |
| 特徵萃取 | Feature extraction | 從波形提取 R 波、心率變異、ST 段等量測 | 把連續訊號變成可檢定的變量 |
| 分類器 | Classifier | 以特徵作出類別或風險判斷，如 SVM、隨機森林 | Week 10 統計驗證的對象 |
| 訊噪比 | Signal-to-noise ratio (SNR) | 訊號功率與噪聲功率之比，常用分貝表示 | 工程品質與診斷準確度的橋樑 |
| 受試者操作特徵曲線 | Receiver operating characteristic (ROC) | 不同閾值下敏感度對假陽性率的曲線 | 連結訊號處理與臨床取捨 |
| 敏感度與特異度 | Sensitivity and specificity | 真陽性率與真陰性率 | 閾值選擇的臨床後果 |
| 金標準 | Gold standard | 被接受為參照的臨床量測或診斷 | 驗證時標籤的來源 |
| 系統辨識 | System identification | 由輸入輸出數據推斷系統動態與參數 | 連結 Week 8 頻率響應與 Week 11 ODE |
| 常微分方程模型 | ODE model | 以微分方程描述生理或藥物動態 | 藥物效應、膜電位等機制模型 |
| 過擬合 | Overfitting | 模型記住訓練噪聲而非可外推規律 | 需要交叉驗證與外部驗證 |
| 資料洩漏 | Data leakage | 測試資訊以不正當方式進入訓練過程 | 使效能估計系統性偏高 |
| 臨床終點 | Clinical endpoint | 病人層面的結果，如死亡、住院、症狀 | 生物標記必須連結到終點才有價值 |
| 軟體即醫療器材 | Software as a Medical Device (SaMD) | 本身具醫療用途的軟體 | 觸發 FDA 與品質系統要求 |
| 510(k) 上市前通知 | 510(k) premarket notification | 證明與已上市器械實質等同的美國途徑 | 診斷軟體常見監管路線之一 |
| 良好臨床實踐 | Good Clinical Practice (GCP) | ICH E6(R2) 臨床試驗倫理與品質標準 | 驗證研究設計的框架 |
| 品質管理系統 | Quality management system | ISO 13485 醫療器材品質要求 | 文件、可追溯性與風險管理 |

上表不是詞彙表，而是檢查清單。設計診斷工具時，每一行都對應一個必須作出並記錄的決定：你選了甚麼採樣率、為甚麼；你用了甚麼濾波器、它扭曲了甚麼；你的特徵如何定義、誰來標註金標準；你的閾值如何選、假陽性與假陰性的代價由誰承擔。把這些決定寫下來，本身就是工程的一部分，因為監管審查與同行評審審查的正是這些決定，而不是最後那個準確率數字。一個只有準確率、沒有決定紀錄的專案，在臨床上幾乎無法被信任。

The table above is not a vocabulary list but a checklist. When designing a diagnostic tool, every row corresponds to a decision that must be made and recorded: what sampling rate you chose and why; what filter you used and what it distorted; how your features are defined and who annotated the gold standard; how your threshold was chosen and who bears the cost of false positives and false negatives. Writing these decisions down is itself part of the engineering, because regulatory review and peer review examine precisely these decisions, not the final accuracy number. A project with only an accuracy figure and no record of decisions is almost impossible to trust clinically.

## 五個核心心智模型 / Five Core Mental Models

### 心智模型 1：證據鏈模型 / Mental Model 1: The Chain-of-Evidence Model

心智模型一是證據鏈模型：診斷工具的整體可信度等於最弱一環的可信度，而不是各環節的平均值。一條流程包括擷取、前處理、特徵萃取、分類與臨床決策，每一環都引入自己的誤差與假設，而且誤差會向下游傳播並被放大或掩蓋。例如電極接觸不良造成的基線漂移，若在前處理階段被高通濾波「解決」，同時也可能削去 ST 段的低頻資訊，使缺血特徵消失；分類器在訓練集上表現優異，卻學到的是被濾波器塑造過的世界。因此評估工具時，要逐環追問誤差預算，而不是只看端到端準確率。

Mental Model 1 is the chain-of-evidence model: the overall credibility of a diagnostic tool equals the credibility of its weakest link, not the average of its stages. A pipeline includes acquisition, preprocessing, feature extraction, classification, and clinical decision; each stage introduces its own errors and assumptions, and errors propagate downstream where they may be amplified or concealed. For example, baseline wander from poor electrode contact may be "solved" by high-pass filtering during preprocessing, but the same filter can remove low-frequency ST-segment information and erase an ischaemia feature; the classifier then performs superbly on training data while having learned a world sculpted by the filter. Evaluating a tool therefore means auditing the error budget stage by stage, not merely inspecting end-to-end accuracy.

```mermaid
flowchart LR
    A[Signal Acquisition<br/>500 Hz, 12-lead ECG] --> B[Preprocessing<br/>Bandpass 0.5-50 Hz, Notch 50 Hz]
    B --> C[Feature Extraction<br/>R-peak, HRV, ST-segment]
    C --> D[Classification<br/>SVM / Random Forest]
    D --> E[Clinical Decision<br/>Report, Alert, Referral]
    B -. error budget .-> F[Statistical Validation]
    C -. error budget .-> F
    D -. error budget .-> F
    F --> E
```

上圖把原閱讀材料中的診斷工具架構改寫為可審查的流程：每個箭頭都是一次資訊轉換，也是一次可能的資訊損失。統計驗證不是最後加上的裝飾，而是橫跨前處理、特徵與分類的檢查層；常微分方程模型則提供機制解釋，說明為甚麼某個特徵應該隨藥物或疾病進展而改變。寫報告時，請為每個箭頭寫一句話：輸入是甚麼、輸出是甚麼、丟棄了甚麼、假設了甚麼。這四句話往往比十頁演算法描述更能暴露問題。

The diagram rewrites the diagnostic tool architecture from the original readings as an auditable process: every arrow is an information transformation and a possible information loss. Statistical validation is not decoration added at the end but a checking layer spanning preprocessing, features, and classification; ODE models supply mechanistic explanation for why a feature should change with a drug or with disease progression. In your report, write one sentence for each arrow: what the input is, what the output is, what was discarded, and what was assumed. Those four sentences often expose more problems than ten pages of algorithm description.

### 心智模型 2：訊噪比與可偵測性模型 / Mental Model 2: SNR and Detectability

心智模型二是訊噪比與可偵測性模型：特徵能否被可靠萃取，先由物理層的訊噪比決定，然後才輪到演算法。訊噪比以分貝表示時是訊號功率與噪聲功率比值的對數；它把電極、放大器、環境干擾與生理變異壓縮成一個可比較的數字。原材料的反思問題問「可靠特徵萃取所需的最低訊噪比是多少」，正確答案不是一個普世常數，而取決於特徵的幅度、頻寬、容許誤差與下游決策的代價：R 波偵測容忍的噪聲，遠高於 ST 段微伏級偏移量測所能容忍的噪聲。工程師的責任是為每個特徵推導自己的可偵測性要求，而不是引用一個泛泛的門檻。

Mental Model 2 is the signal-to-noise ratio and detectability model: whether a feature can be extracted reliably is decided first by physical-layer SNR and only then by the algorithm. Expressed in decibels, SNR is the logarithm of signal power divided by noise power; it compresses electrodes, amplifiers, environmental interference, and physiological variability into one comparable number. The original reflection question asks for the minimum SNR required for reliable feature extraction; the correct answer is not a universal constant but depends on feature amplitude, bandwidth, tolerable error, and the cost of the downstream decision. R-peak detection tolerates far more noise than measurement of microvolt-level ST-segment deviation. The engineer's responsibility is to derive a detectability requirement for each feature rather than cite a generic threshold.

$$ \mathrm{SNR}_{\mathrm{dB}} = 10 \log_{10}\left(\frac{P_{\mathrm{signal}}}{P_{\mathrm{noise}}}\right) = 20 \log_{10}\left(\frac{A_{\mathrm{signal,rms}}}{A_{\mathrm{noise,rms}}}\right) $$

這個公式提醒我們兩件事。第一，分貝是對數尺度：訊噪比由 10 dB 提升到 20 dB，意味功率比改善十倍，通常需要硬體或協定層面的改變，而不是微調軟體參數。第二，功率比與幅度比的係數不同（10 與 20），混淆兩者是學生報告中常見且可避免的錯誤。當你報告訊噪比時，必須同時說明訊號與噪聲各在甚麼頻寬、甚麼時間窗內量測，否則數字不可比較，也不可重現。

This equation reminds us of two things. First, decibels are logarithmic: improving SNR from 10 dB to 20 dB means a tenfold improvement in power ratio, usually requiring hardware or protocol changes rather than software tuning. Second, power ratios and amplitude ratios carry different coefficients (10 versus 20), and confusing them is a common, avoidable error in student reports. Whenever you report SNR, state the bandwidth and time window over which signal and noise were measured; otherwise the number is neither comparable nor reproducible.

### 心智模型 3：閾值即臨床政策模型 / Mental Model 3: The Threshold-as-Policy Model

心智模型三是閾值即臨床政策模型：任何把連續分數變成「陽性／陰性」的閾值，都是一項隱含的臨床政策，規定了我們願意用多少假陽性換取多少真陽性。受試者操作特徵曲線把所有可能閾值的敏感度與假陽性率畫成一條曲線，曲線下面積（AUC）概括整體區分能力，但臨床現場只能選一個工作點。選工作點時要考慮疾病盛行率、漏診代價、誤報造成的後續檢查與焦慮、以及醫療系統的處理能力。把閾值交給預設值（例如機率 0.5）等於把政策決定外包給軟體慣例，這在診斷工具中是不可接受的。

Mental Model 3 is the threshold-as-policy model: any threshold that turns a continuous score into "positive" or "negative" is an implicit clinical policy specifying how many false positives we will trade for how many true positives. The receiver operating characteristic curve plots sensitivity against false positive rate for all possible thresholds, and the area under the curve (AUC) summarises overall discrimination, but a clinic can operate at only one point. Choosing that point requires considering disease prevalence, the cost of a missed case, downstream testing and anxiety caused by false alarms, and the capacity of the health system. Leaving the threshold at a default such as probability 0.5 outsources a policy decision to software convention, which is unacceptable in a diagnostic tool.

$$ \mathrm{Sensitivity} = \frac{TP}{TP+FN}, \qquad \mathrm{Specificity} = \frac{TN}{TN+FP}, \qquad \mathrm{AUC} = \int_{0}^{1} \mathrm{TPR}\left(\mathrm{FPR}^{-1}(u)\right) du $$

敏感度與特異度是條件機率，條件是病人真實狀態已知；但病人拿到陽性結果時問的是相反方向的機率：檢測陽性之下，我真正患病的機會是多少？這是陽性預測值，它強烈依賴盛行率。同一個檢測在高風險門診與一般人口篩查中的陽性預測值可以相差數倍，即使敏感度與特異度完全相同。報告診斷效能而不報告盛行率與預測值，是把統計數字從臨床語境中抽離。

Sensitivity and specificity are conditional probabilities given the patient's true state; but a patient holding a positive result asks the reverse question: given a positive test, what is my chance of truly having the disease? That is the positive predictive value, and it depends strongly on prevalence. The same test can have a positive predictive value several times higher in a high-risk clinic than in general population screening, even with identical sensitivity and specificity. Reporting diagnostic performance without prevalence and predictive values strips statistics of their clinical context.

$$ \mathrm{PPV} = \frac{\mathrm{Se}\cdot\pi}{\mathrm{Se}\cdot\pi + (1-\mathrm{Sp})(1-\pi)} $$

上式中 $\pi$ 是盛行率，$\mathrm{Se}$ 與 $\mathrm{Sp}$ 分別是敏感度與特異度。這個貝葉斯公式是整合週最值得內化的一條關係：它說明演算法品質（Se、Sp）與使用場景（$\pi$）共同決定臨床價值，任何一方都不能單獨保證工具有用。設計驗證研究時，招募人群的盛行率必須代表預期使用人群，否則預測值估計會系統性偏離真實部署環境。

In this equation $\pi$ is prevalence, and $\mathrm{Se}$ and $\mathrm{Sp}$ are sensitivity and specificity. This Bayesian relationship is the single most valuable equation to internalise in integration week: algorithm quality (Se, Sp) and deployment setting ($\pi$) jointly determine clinical value, and neither alone guarantees usefulness. When designing a validation study, the prevalence in the recruited population must represent the intended-use population, or predictive value estimates will deviate systematically from real deployment.

### 心智模型 4：機制模型與數據模型互補模型 / Mental Model 4: Mechanistic and Data-Driven Complementarity

心智模型四是機制模型與數據模型互補模型：常微分方程模型回答「為甚麼」，機器學習分類器回答「有多像」。以藥物效應為例，藥代動力學—藥效學模型用微分方程描述藥物濃度隨時間的吸收、分布與清除，再把濃度連結到心電圖間期變化；它能外推到未觀察過的劑量與時間點，但依賴結構假設。分類器則從大量標註數據學習模式，在分佈內插值能力強，卻可能學到醫院、儀器或人口結構的捷徑特徵。成熟的整合設計讓兩者互相約束：用機制模型生成合理特徵與先驗，用數據檢驗機制模型的預測，並在兩者不一致時把不一致本身當作發現。

Mental Model 4 is the complementarity of mechanistic and data-driven models: ODE models answer "why", while machine learning classifiers answer "how similar". For drug effects, a pharmacokinetic–pharmacodynamic model uses differential equations to describe absorption, distribution, and clearance of drug concentration over time, then links concentration to electrocardiographic interval changes; it can extrapolate to unobserved doses and time points but depends on structural assumptions. A classifier learns patterns from large labelled datasets and interpolates well within the distribution, yet may learn shortcut features of hospital, device, or population structure. A mature integrated design lets the two constrain each other: mechanistic models generate plausible features and priors, data test mechanistic predictions, and disagreement between them is treated as a finding in itself.

$$ \frac{dC}{dt} = -k_e C + \frac{k_a D}{V} e^{-k_a t}, \qquad E(t) = E_0 + \frac{E_{\max} C(t)}{EC_{50} + C(t)} $$

上式是簡化的一室藥代模型與 Emax 藥效關係：$C$ 是藥物濃度，$k_e$ 與 $k_a$ 是清除與吸收速率常數，$D$ 是劑量，$V$ 是分布容積，$E(t)$ 是效應。它們的教學價值不在於參數值，而在於展示如何把 Week 11 的微分方程、Week 10 的參數估計與信賴區間、以及 Week 7–9 的訊號量測（例如 QT 間期）接成一個可檢驗的整體。擬合時必須報告參數的可辨識性：若兩個參數高度相關，數據可能只能決定它們的組合，而不是各自的值。

These equations show a simplified one-compartment pharmacokinetic model and an Emax pharmacodynamic relationship: $C$ is drug concentration, $k_e$ and $k_a$ are elimination and absorption rate constants, $D$ is dose, $V$ is volume of distribution, and $E(t)$ is effect. Their teaching value lies not in parameter values but in showing how Week 11 differential equations, Week 10 parameter estimation with confidence intervals, and Weeks 7–9 signal measurement (for example the QT interval) join into one testable whole. Fitting must report parameter identifiability: if two parameters are highly correlated, the data may determine only their combination, not each value separately.

### 心智模型 5：驗證階梯模型 / Mental Model 5: The Validation Ladder Model

心智模型五是驗證階梯模型：證據有等級，爬錯順序會浪費資源甚至傷害病人。階梯由下而上是技術驗證（訊號量測是否準確）、臨床驗證（輸出是否與臨床狀態相關）、臨床效用（使用工具是否改善病人結果），再往上是部署後監測（效能在真實世界是否維持）。原材料的反思問題「如何驗證訊號處理改善臨床結果」正是要求你區分這幾層：濾波讓波形更乾淨是技術層主張，分類準確率提高是臨床驗證層主張，病人住院率下降才是效用層主張；每一層需要不同的研究設計、樣本量與倫理審查。跳過下層直接宣稱上層結論，是診斷工具文獻中最常見的誇大。

Mental Model 5 is the validation ladder model: evidence has levels, and climbing them in the wrong order wastes resources and can harm patients. From bottom to top the ladder runs technical validation (is the signal measurement accurate?), clinical validation (does the output correlate with clinical state?), clinical utility (does using the tool improve patient outcomes?), and post-deployment monitoring (does performance persist in the real world?). The original reflection question — how do you validate that signal processing improves clinical outcomes? — asks you to distinguish these levels: cleaner waveforms are a technical claim, higher classification accuracy is a clinical validation claim, and reduced hospitalisation is a utility claim; each level needs a different study design, sample size, and ethics review. Skipping lower rungs to claim upper-level conclusions is the most common exaggeration in diagnostic tool literature.

```mermaid
stateDiagram-v2
    [*] --> TechnicalValidation
    TechnicalValidation --> ClinicalValidation: measurement accurate
    ClinicalValidation --> ClinicalUtility: association with state shown
    ClinicalUtility --> Deployment: outcomes improved
    Deployment --> Monitoring: real-world use
    Monitoring --> ClinicalValidation: drift detected
    Monitoring --> [*]: retired or replaced
```

狀態圖強調驗證不是一次性事件：部署後監測發現效能漂移時，工具要回到臨床驗證層重新評估，而不是在原地微調參數了事。漂移的來源包括人口結構改變、儀器更換、臨床流程改變與疾病譜變化。把監測寫進設計之初——決定監測甚麼指標、多頻繁、觸發甚麼行動——是 ISO 13485 品質管理與 SaMD 全生命週期思維的核心，也是學生專題與真實產品之間最明顯的差距之一。

The state diagram emphasises that validation is not a one-off event: when post-deployment monitoring detects performance drift, the tool returns to clinical validation for re-evaluation rather than being quietly retuned in place. Drift sources include population change, device replacement, clinical workflow change, and shifting disease spectrum. Designing monitoring from the start — deciding which metrics, how often, and what actions they trigger — is central to ISO 13485 quality management and the SaMD total product life cycle view, and is one of the clearest gaps between student projects and real products.


## 三個根本分歧 / Three Fundamental Disagreements

### 根本分歧 1：手工特徵對端到端學習 / Fundamental Disagreement 1: Handcrafted Features versus End-to-End Learning

根本分歧一是特徵應該由生理知識手工設計，還是由深度學習從原始波形端到端學出。手工特徵陣營最強的論證是可解釋性與數據效率：R 波位置、心率變異指標、ST 段偏移都有明確生理意義，在標註數據有限、病人群體異質時，少量有意義的特徵配合 SVM 或隨機森林，往往比需要大量數據的深度網路更穩健，而且每個特徵的失敗模式可以被檢查、被臨床人員質疑、被監管文件追溯。Friesen et al. (1990) 比較九種 QRS 偵測演算法的噪聲敏感度，正是這種傳統的代表：演算法的價值在於其在不同噪聲條件下的可預測行為，而不只是平均準確率。此處需更正原閱讀材料的一個年份錯誤：該論文刊於《IEEE Transactions on Biomedical Engineering》第 37 卷第 1 期第 85–98 頁，年份為 1990 年而非材料所寫的 1994 年。

Fundamental Disagreement 1 asks whether features should be handcrafted from physiological knowledge or learned end-to-end from raw waveforms by deep learning. The strongest argument for handcrafted features is interpretability and data efficiency: R-peak location, heart rate variability indices, and ST-segment deviation have clear physiological meaning, and when labelled data are limited and patient populations heterogeneous, a small set of meaningful features with an SVM or random forest is often more robust than a data-hungry deep network; moreover, each feature's failure mode can be inspected, challenged by clinicians, and traced in regulatory documentation. Friesen et al. (1990), comparing the noise sensitivity of nine QRS detection algorithms, represents this tradition: an algorithm's value lies in predictable behaviour under varied noise, not only average accuracy. A year error in the original readings is corrected here: the paper appeared in *IEEE Transactions on Biomedical Engineering*, volume 37, issue 1, pages 85–98, in 1990, not 1994 as the material stated.

端到端陣營最強的反論證是：手工特徵把人類的先入之見固化成資訊瓶頸，波形中可能存在人類尚未命名、但與疾病相關的細微模式，而深度網路能在足夠數據下發現它們；同時，手工流程的每個環節（濾波參數、峰值偵測閾值、特徵窗長）都是隱含的超參數，整體調校的自由度未必比深度學習少，只是較不顯眼。兩邊的共識正在形成：混合架構以生理知識約束輸入與結構、以學習方法萃取殘餘模式，並以外部驗證裁決爭議，而不是以信仰裁決。對學生專題而言，關鍵是誠實報告你站在哪一邊、為甚麼、以及你的數據量是否支持這個選擇。

The strongest counter-argument from the end-to-end camp is that handcrafted features freeze human preconceptions into an information bottleneck: waveforms may contain subtle disease-related patterns humans have not named, which deep networks can discover given enough data; meanwhile every stage of a handcrafted pipeline — filter parameters, peak-detection thresholds, feature window lengths — is an implicit hyperparameter, so total tuning freedom is not necessarily smaller than in deep learning, merely less visible. A consensus is forming: hybrid architectures constrain inputs and structure with physiology, use learning to extract residual patterns, and let external validation adjudicate rather than faith. For a student project, what matters is honestly reporting which side you chose, why, and whether your data volume supports that choice.

### 根本分歧 2：統計顯著對臨床重要 / Fundamental Disagreement 2: Statistical Significance versus Clinical Importance

根本分歧二是統計顯著性是否足以支持臨床採用。顯著性陣營最強的論證是它提供了防範自欺的紀律：預先登記的假設、適當的檢定與多重比較校正，能阻止研究者在噪聲中挑選看似美麗的模式；Week 10 的 t 檢定與 ANOVA 正是這種紀律的入門形式。沒有這層紀律，診斷工具文獻會被發表偏倚與過擬合淹沒，臨床人員無從分辨真進步與幸運的隨機波動。Thakor et al. (1984) 關於救護情境即時 R 波偵測的早期工作提醒我們，可靠性主張必須在目標使用環境中檢驗，而不是在安靜的實驗室數據上檢驗。

Fundamental Disagreement 2 asks whether statistical significance suffices to justify clinical adoption. The strongest argument for significance testing is that it provides discipline against self-deception: pre-registered hypotheses, appropriate tests, and multiplicity correction stop researchers from selecting beautiful patterns out of noise; Week 10 t-tests and ANOVA are the entry-level form of this discipline. Without it, diagnostic literature would drown in publication bias and overfitting, and clinicians could not distinguish genuine progress from lucky fluctuation. Early work by Thakor et al. (1984) on reliable R-wave detection from ambulatory subjects reminds us that reliability claims must be tested in the intended-use environment, not on quiet laboratory data.

臨床重要性陣營最強的反論證是：p 值回答「效應是否可能為零」，不回答「效應是否大到值得改變流程」。在龐大數據集（例如 MIMIC-III 重症監護數據或 Kaggle 醫療數據集）中，微不足道的 AUC 提升也可以高度顯著，卻不改變任何臨床決定，反而增加警報疲勞與成本；反之，在罕見但致命的疾病中，統計上不顯著的敏感度提升可能具有重大臨床價值。成熟的做法是同時報告效應量、信賴區間、決策曲線或淨效益分析，並預先定義「最小臨床重要差異」。整合週的報告若只給 p 值而不給效應量與臨床語境，視為未完成。

The strongest counter-argument from the clinical-importance camp is that a p-value answers "could the effect be zero?", not "is the effect large enough to change practice?" In huge datasets such as the MIMIC-III critical care database or Kaggle medical datasets, a trivial AUC improvement can be highly significant yet change no clinical decision, while adding alarm fatigue and cost; conversely, for a rare but lethal disease, a statistically non-significant sensitivity gain may carry major clinical value. Mature practice reports effect sizes, confidence intervals, and decision-curve or net-benefit analysis together, with a pre-defined minimal clinically important difference. An integration-week report giving only p-values without effect sizes and clinical context is incomplete.

### 根本分歧 3：快速迭代對監管穩定 / Fundamental Disagreement 3: Rapid Iteration versus Regulatory Stability

根本分歧三是診斷軟體應該像消費軟體一樣快速迭代，還是應該在驗證後凍結。快速迭代陣營最強的論證是：數據分佈會漂移、錯誤會被發現、臨床流程會演進，凍結的模型會逐漸與現實脫節；持續學習與頻繁更新能修復偏差、適應新儀器與新人口，特別是對於 SaMD，軟體的優勢正是可更新性。若監管要求每次小更新都重走完整審批，病人將被迫使用已知次優的版本，安全反而受損。PhysioNet 的 Computing in Cardiology Challenge 等公開挑戰賽文化，正是快速迭代、公開基準的精神體現。

Fundamental Disagreement 3 asks whether diagnostic software should iterate rapidly like consumer software or be frozen after validation. The strongest argument for rapid iteration is that data distributions drift, errors are discovered, and clinical workflows evolve, so a frozen model gradually disconnects from reality; continuous learning and frequent updates can repair bias and adapt to new devices and populations, and for SaMD updatability is precisely the advantage of software. If regulation forced every small update through full re-approval, patients would be stuck with a known suboptimal version and safety would suffer. The open-benchmark culture of PhysioNet's Computing in Cardiology Challenge embodies this rapid-iteration spirit.

監管穩定陣營最強的反論證是：每一次更新都可能引入未預見的失敗模式，而醫療決策的錯誤代價由病人身體承擔，不是用戶體驗分數。FDA 的 510(k) 途徑要求證明與已上市器械的實質等同，ISO 13485 要求品質管理系統下的文件與可追溯性，ICH E6(R2) 良好臨床實踐要求試驗過程可稽核；這些制度的共同邏輯是「可預測性即安全性」。折衷方案是預先訂定變更控制計劃：在預先批准的邊界內允許更新，超出邊界則重新驗證。學生專題雖不需正式上市申請，但應練習這種思維：記錄版本、凍結評估集、變更後重跑完整驗證。

The strongest counter-argument from the regulatory-stability camp is that every update can introduce unforeseen failure modes, and the cost of error in medical decisions is borne by patients' bodies, not user-experience scores. The FDA 510(k) pathway requires demonstrating substantial equivalence to a marketed device, ISO 13485 requires documentation and traceability under a quality management system, and ICH E6(R2) Good Clinical Practice requires auditable trial conduct; their shared logic is that predictability is safety. The compromise is a predetermined change control plan: updates allowed inside pre-approved boundaries, revalidation required beyond them. Student projects need no formal market application, but should practise this mindset: record versions, freeze the evaluation set, and rerun full validation after any change.

## 完整範例：ECG 心臟異常偵測流程 / Worked Example: ECG Cardiac Abnormality Detection Pipeline

原閱讀材料的範例把整合流程具體化為 ECG 心臟異常偵測：以 500 Hz 採樣擷取 12 導程 ECG（Week 8 採樣），以 0.5–50 Hz 帶通與 50 Hz 陷波前處理（Week 9 濾波器），萃取 R 波、心率變異與 ST 段特徵（Weeks 7–8 訊號與 FFT），以 SVM 或隨機森林分類並作統計驗證（Week 10 生物統計），再以藥代—藥效模型描述藥物效應（Week 11 常微分方程）。這個範例的教學價值在於它強迫你同時使用五週的工具；它的危險在於每個數字看似理所當然，學生容易抄襲參數而不問理由。以下逐項拆解每個選擇的理由與代價。

The worked example in the original readings concretises the integrated pipeline as ECG cardiac abnormality detection: acquire 12-lead ECG at 500 Hz sampling (Week 8 sampling), preprocess with 0.5–50 Hz bandpass and 50 Hz notch filtering (Week 9 filters), extract R-peak, heart rate variability, and ST-segment features (Weeks 7–8 signals and FFT), classify with SVM or random forest under statistical validation (Week 10 biostatistics), and describe drug effects with a pharmacokinetic–pharmacodynamic model (Week 11 ODEs). Its teaching value is forcing simultaneous use of five weeks of tools; its danger is that every number looks self-evident, tempting students to copy parameters without asking why. Each choice is dissected below with its rationale and cost.

500 Hz 採樣率的理由是：診斷 ECG 的臨床頻寬通常考慮至約 150 Hz，依採樣定理採樣率須高於最高感興趣頻率的兩倍，500 Hz 提供舒適的餘量並保留 QRS 波群的陡峭形態；但若裝置是穿戴式監測器，250 Hz 甚至更低可能已足夠，換取更低功耗與更長記錄。關鍵不是背誦 500，而是寫出推導：最高感興趣頻率是多少、抗混疊濾波器如何設定、量化解析度是否足以分辨 ST 段的微小偏移。採樣率與位元深度共同決定數據量與傳輸成本，這在遠程監測設計中是真實約束。

The rationale for 500 Hz sampling is that diagnostic ECG bandwidth is commonly considered up to about 150 Hz, and by the sampling theorem the sampling rate must exceed twice the highest frequency of interest; 500 Hz gives comfortable margin and preserves steep QRS morphology. For a wearable monitor, however, 250 Hz or lower may suffice in exchange for lower power and longer recording. The point is not memorising 500 but writing the derivation: what is the highest frequency of interest, how is the anti-aliasing filter set, and is quantisation resolution sufficient to resolve small ST-segment deviations? Sampling rate and bit depth jointly determine data volume and transmission cost, a real constraint in remote monitoring design.

0.5–50 Hz 帶通與 50 Hz 陷波的選擇同樣需要辯護。高通截止 0.5 Hz 抑制基線漂移，但會扭曲 ST 段；若任務包含缺血偵測，臨床診斷 ECG 常要求更低的高通截止（例如 0.05 Hz）以保真 ST 形態。低通 50 Hz 抑制肌電噪聲，卻也削平 QRS 高頻成分，影響某些傳導異常的判斷。50 Hz 陷波針對香港等使用 50 Hz 市電的地區（北美則為 60 Hz），但陷波會在 QRS 附近引入振鈴偽影。換言之，同一組濾波參數對「心率監測」可能是最佳，對「ST 段診斷」卻可能是錯誤的；前處理永遠相對於臨床問題定義。

The 0.5–50 Hz bandpass and 50 Hz notch choices likewise need defence. A 0.5 Hz high-pass cutoff suppresses baseline wander but distorts the ST segment; if the task includes ischaemia detection, diagnostic ECG often requires a lower high-pass cutoff such as 0.05 Hz to preserve ST fidelity. A 50 Hz low-pass suppresses muscle noise but flattens high-frequency QRS components, affecting judgement of some conduction abnormalities. The 50 Hz notch targets mains interference in regions such as Hong Kong using 50 Hz supply (North America uses 60 Hz), yet notching can introduce ringing artefacts near the QRS. In short, one filter setting may be optimal for heart-rate monitoring and wrong for ST-segment diagnosis; preprocessing is always defined relative to the clinical question.

```mermaid
sequenceDiagram
    participant Patient
    participant Device as ECG Device (500 Hz)
    participant Pipeline as Preprocess + Features
    participant Classifier as SVM / Random Forest
    participant Clinician
    Patient->>Device: 12-lead ECG acquisition
    Device->>Pipeline: Raw waveform + quality flags
    Pipeline->>Pipeline: Bandpass 0.5-50 Hz, notch 50 Hz
    Pipeline->>Pipeline: R-peak, HRV, ST features
    Pipeline->>Classifier: Feature vector
    Classifier-->>Clinician: Score + threshold policy
    Clinician->>Patient: Decision, referral, or reassurance
    Clinician-->>Pipeline: Outcome feedback for monitoring
```

時序圖把責任分配畫出來：裝置負責訊號品質旗標，流程負責特徵，分類器只輸出分數，臨床人員作出決定，結果回饋用於監測。注意分類器不直接對病人行動；這個人機分工是醫療 AI 設計的基本倫理與法律結構，也是評估「警報疲勞」與「自動化偏倚」的起點。若你的專題讓演算法直接輸出診斷結論而無臨床人員覆核環節，你必須特別論證為甚麼這樣做是安全的。

The sequence diagram allocates responsibility: the device supplies signal-quality flags, the pipeline produces features, the classifier outputs only a score, the clinician decides, and outcomes feed back for monitoring. Note that the classifier does not act directly on the patient; this human–machine division of labour is the basic ethical and legal structure of medical AI design and the starting point for assessing alarm fatigue and automation bias. If your project lets an algorithm output a diagnostic conclusion with no clinician review step, you must specifically argue why that is safe.

特徵層面，R 波偵測是整條鏈的地基：心率、心率變異與多數間期量測都依賴 R 波位置的準確性，漏檢或誤檢一個 R 波會污染其後所有 RR 間期。Friesen et al. (1990) 的九演算法比較之所以成為經典，正因為它系統性地測量噪聲如何擊潰不同偵測策略。心率變異分析還要求處理異位搏動與偽影，否則時域與頻域指標會被少數異常間期主導。ST 段量測則要求穩定的等電位參考點與一致的量測位置（例如 J 點後固定毫秒處）。報告特徵時，請同時報告每個特徵的量測誤差與缺失率。

At the feature level, R-peak detection is the foundation of the whole chain: heart rate, heart rate variability, and most interval measurements depend on accurate R locations, and one missed or false R peak contaminates all subsequent RR intervals. The nine-algorithm comparison of Friesen et al. (1990) became a classic precisely because it systematically measured how noise defeats different detection strategies. Heart rate variability analysis additionally requires handling ectopic beats and artefacts, or time- and frequency-domain indices will be dominated by a few abnormal intervals. ST-segment measurement requires a stable isoelectric reference and a consistent measurement point, such as a fixed number of milliseconds after the J point. When reporting features, also report each feature's measurement error and missingness rate.

分類層面，SVM 與隨機森林是合理的教學選擇：兩者在中小型特徵表上表現穩健、訓練成本低、且有成熟的機率校準方法。但分類器的輸出分數必須校準——預測機率 0.8 的病例群中應約有八成真正陽性——否則閾值政策無從制定。校準與區分能力（AUC）是兩個不同性質：模型可以排序完美卻機率失真，也可機率準確卻區分平庸。完整報告應同時給出 ROC 曲線、校準圖、混淆矩陣與選定工作點的理由。

At the classification level, SVM and random forest are sensible teaching choices: both are robust on small-to-medium feature tables, cheap to train, and supported by mature probability calibration methods. But classifier scores must be calibrated — among cases assigned probability 0.8, about eighty percent should truly be positive — or threshold policy cannot be set. Calibration and discrimination (AUC) are distinct properties: a model can rank perfectly with distorted probabilities, or be well calibrated with mediocre discrimination. A complete report gives the ROC curve, a calibration plot, the confusion matrix, and the rationale for the chosen operating point together.

## 能力矩陣與評估對齊 / Competency Matrix and Assessment Alignment

第二階段能力矩陣把每項能力對應到週次與評估方式：Week 7 訊號分類（Quiz 1）與 LTI 系統及卷積（Problem Set 1），Week 8 傅立葉變換（Problem Set 2），Week 9 FIR／IIR 濾波器設計（Lab 3），Week 10 假設檢定 t 檢定與 ANOVA（Problem Set 1），Week 11 Hodgkin–Huxley 等 ODE 模型（Lab 2），Week 12 整合專題（最終交付）。這張矩陣的用途是自我診斷：若你的專題在某個環節卡住，回到對應週次的評估材料找概念缺口，而不是在整合層面盲目試錯。Hodgkin–Huxley 模型在此的角色是展示機制建模的典範——離子通道動力學如何生成動作電位——它與 ECG 流程的關係是概念性的（興奮性組織的電活動），而非直接的參數共用。

The Phase 2 competency matrix maps each competency to its week and assessment: Week 7 signal classification (Quiz 1) and LTI systems with convolution (Problem Set 1), Week 8 Fourier transforms (Problem Set 2), Week 9 FIR/IIR filter design (Lab 3), Week 10 hypothesis testing with t-tests and ANOVA (Problem Set 1), Week 11 ODE modelling such as Hodgkin–Huxley (Lab 2), and Week 12 integration project (final deliverable). The matrix is a self-diagnostic tool: if your project stalls at some stage, return to that week's assessment material to find the conceptual gap rather than blindly trial-and-error at the integration level. The Hodgkin–Huxley model serves here as the exemplar of mechanistic modelling — how ion-channel dynamics generate the action potential — and its relation to the ECG pipeline is conceptual (electrical activity of excitable tissue) rather than shared parameters.

評估方面，第十二週包括第二階段整合專題（完整診斷工具與完整文件）與模擬考試（涵蓋 Weeks 7–11），並對齊香港大學生物醫學工程學院（SBME）專題研習的先修要求。準備模擬考試時，最有效的複習方式是跨週題目：例如給定一段含噪 ECG，要求設計濾波器、計算特徵、選擇檢定並解釋臨床含義——這正是整合能力的定義。只按週次分章複習的學生，往往在跨章題目上失分，因為他們從未練習過介面決策。

For assessment, Week 12 includes the Phase 2 integration project (a complete diagnostic tool with full documentation) and a mock exam covering Weeks 7–11, aligned with capstone prerequisites of the School of Biomedical Engineering (SBME) at HKU. The most effective mock-exam preparation is cross-week problems: given a noisy ECG, design the filter, compute features, choose a test, and explain clinical meaning — which is exactly the definition of integration competency. Students who revise chapter by chapter often lose marks on cross-chapter questions because they never practised interface decisions.

```mermaid
gantt
    title Phase 2 Integration Week Plan
    dateFormat YYYY-MM-DD
    section Review
    Weeks 7-8 Signals and Fourier :a1, 2026-01-05, 2d
    Week 9 Filters :a2, after a1, 1d
    Week 10 Biostatistics :a3, after a2, 1d
    Week 11 ODE Models :a4, after a3, 1d
    section Build
    Pipeline Implementation :b1, after a4, 3d
    Validation and Report :b2, after b1, 2d
    Mock Exam and Presentation :b3, after b2, 1d
```

甘特圖把整合週的工作排成先複習、後建造、再驗證的順序，並刻意為驗證與報告留出與實作相當的時間。學生專案最常見的時間分配錯誤是把九成時間花在調模型，最後一晚才補文件與驗證；結果是效能數字無法重現、決定無紀錄、報告無法辯護。把驗證當作與實作平行的交付物，從第一天就記錄數據版本、參數與決定，是專業工程與課堂作業之間最實際的差別。

The Gantt chart sequences integration week as review first, build second, validate third, deliberately reserving time for validation and reporting comparable to implementation. The most common student time-allocation error is spending ninety percent of the time tuning a model and adding documentation and validation on the final night; the result is irreproducible performance numbers, unrecorded decisions, and an indefensible report. Treating validation as a deliverable parallel to implementation, and recording data versions, parameters, and decisions from day one, is the most practical difference between professional engineering and coursework.


## 五個深度探討 / Five Deep Dives

### Deep Dive 1：系統辨識——用頻率響應擬合 ODE 模型 / Deep Dive 1: System Identification — Fitting ODE Models from Frequency Response

深度探討一是系統辨識：如何用 Week 8 的頻率響應工具去估計 Week 11 的 ODE 模型參數。當系統近似線性時，傳遞函數的極點與零點直接對應微分方程的特徵根，量測到的頻率響應可以反推出時間常數與增益；當系統非線性時（如 Hodgkin–Huxley 的電壓門控通道），頻率響應只在某個工作點附近有效，必須說明線性化範圍。實務流程是：設計激勵訊號、量測輸入輸出、估計頻率響應、擬合參數化模型、以殘差分析與交叉驗證檢查擬合、報告參數不確定性。Cobelli 等人的生物醫學建模傳統特別強調可辨識性分析，因為生理模型參數眾多而數據有限，擬合優良不代表參數有意義。

Deep Dive 1 is system identification: how to use Week 8 frequency-response tools to estimate Week 11 ODE model parameters. When a system is approximately linear, the poles and zeros of its transfer function correspond directly to the characteristic roots of the differential equation, and a measured frequency response can be inverted to recover time constants and gains; when the system is nonlinear, as with voltage-gated channels in Hodgkin–Huxley, frequency response is valid only near an operating point and the linearisation range must be stated. The practical workflow is: design an excitation signal, measure input and output, estimate frequency response, fit a parametric model, check the fit with residual analysis and cross-validation, and report parameter uncertainty. The biomedical modelling tradition associated with Cobelli and colleagues emphasises identifiability analysis because physiological models have many parameters and limited data, so a good fit does not guarantee meaningful parameters.

$$ H(s) = \frac{Y(s)}{U(s)} = \frac{b_m s^m + \cdots + b_0}{s^n + a_{n-1}s^{n-1} + \cdots + a_0}, \qquad \hat{\theta} = \arg\min_{\theta} \sum_{k=1}^{N} \left| y_k - \hat{y}_k(\theta) \right|^2 $$

上式左邊是傳遞函數，右邊是最小平方參數估計。兩者的連結點在於：時域擬合與頻域擬合對噪聲的敏感度不同，選擇擬合域本身就是一個統計決定。若量測噪聲主要在高頻，頻域加權可以降低其影響；若模型誤差主要表現為相位偏差，時域殘差會更敏感。報告系統辨識結果時，必須說明激勵訊號的頻譜、擬合的頻帶、以及模型在未參與擬合的數據上的表現，否則參數值只是數字遊戲。

The left side is a transfer function; the right side is least-squares parameter estimation. Their connection is that time-domain and frequency-domain fitting differ in noise sensitivity, so choosing the fitting domain is itself a statistical decision. If measurement noise concentrates at high frequencies, frequency-domain weighting reduces its influence; if model error appears mainly as phase deviation, time-domain residuals are more sensitive. Reporting system identification results requires stating the excitation spectrum, the fitted frequency band, and performance on data not used for fitting; otherwise parameter values are merely numerology.

```mermaid
flowchart TD
    A[Design excitation signal] --> B[Measure input and output]
    B --> C[Estimate frequency response]
    C --> D[Fit parametric ODE model]
    D --> E{Residuals acceptable?}
    E -- No --> F[Revise model structure]
    F --> D
    E -- Yes --> G[Cross-validate on held-out data]
    G --> H[Report parameters with uncertainty]
```

流程圖中的迴圈是重點：殘差不合格時應修訂模型結構，而不是增加參數硬湊。增加參數幾乎總能改善訓練擬合，卻可能摧毀可辨識性與外推能力。判斷結構是否足夠，要看殘差是否呈現系統性模式（例如與輸入相關、隨時間漂移），而不是只看殘差大小。這個紀律同時適用於 ODE 模型與機器學習模型，是整合週最可遷移的技能。

The loop in the flowchart is the point: when residuals are unacceptable, revise model structure rather than adding parameters to force a fit. Adding parameters almost always improves training fit while potentially destroying identifiability and extrapolation. Judging structural adequacy means checking whether residuals show systematic patterns — correlation with input, drift over time — not merely their magnitude. This discipline applies equally to ODE models and machine learning models and is the most transferable skill of integration week.

### Deep Dive 2：ROC 分析的完整解剖 / Deep Dive 2: A Complete Anatomy of ROC Analysis

深度探討二是 ROC 分析的完整解剖。ROC 曲線的每個點對應一個閾值，橫軸假陽性率、縱軸真陽性率；對角線代表隨機猜測，曲線越靠近左上角區分能力越強。AUC 有一個漂亮的機率解釋：隨機抽一個陽性與一個陰性病例，陽性分數高於陰性的機率。但 AUC 的便利也是陷阱：它對所有閾值區間等權平均，而臨床只關心其中一小段；兩條 AUC 相同的曲線可以在臨床相關區間表現迥異，甚至交叉。因此報告應標示臨床工作區間，必要時報告部分 AUC，並永遠給出選定工作點的敏感度、特異度與預測值。

Deep Dive 2 is a complete anatomy of ROC analysis. Each point on an ROC curve corresponds to a threshold, with false positive rate on the horizontal axis and true positive rate on the vertical axis; the diagonal represents random guessing, and curves nearer the top-left discriminate better. AUC has an elegant probabilistic interpretation: the probability that a randomly drawn positive case scores higher than a randomly drawn negative case. But AUC's convenience is also a trap: it averages equally over all threshold regions while the clinic cares about a small segment; two curves with equal AUC can differ greatly, even cross, in the clinically relevant region. Reports should therefore mark the clinical operating region, give partial AUC when needed, and always state sensitivity, specificity, and predictive values at the chosen operating point.

樣本量決定 ROC 估計的可信度。敏感度與特異度是二項比例，其信賴區間寬度由陽性與陰性病例數分別決定；只有三十個陽性病例時，敏感度 90% 的信賴區間寬得足以涵蓋平庸與優秀兩種結論。比較兩個演算法的 AUC 時，同一批病人上的配對比較比獨立樣本比較更有檢定力，因為病人間變異被抵消。設計驗證研究前先做樣本量計算，寫明你想偵測的最小差異與預期變異，這是 BMED3603 統計訓練在整合專題中的直接應用。

Sample size determines the credibility of ROC estimates. Sensitivity and specificity are binomial proportions whose confidence interval widths are set by the numbers of positive and negative cases respectively; with only thirty positive cases, the interval around ninety percent sensitivity is wide enough to cover both mediocre and excellent conclusions. Comparing two algorithms' AUCs on the same patients is more powerful than independent-sample comparison because between-patient variability cancels. Calculating sample size before designing a validation study, stating the smallest difference you wish to detect and expected variability, is a direct application of BMED3603 statistical training to the integration project.

$$ n \approx \frac{\left(z_{1-\alpha/2} + z_{1-\beta}\right)^2 \left[p_1(1-p_1) + p_2(1-p_2)\right]}{(p_1 - p_2)^2} $$

上式是比較兩個比例的近似樣本量公式，$p_1$ 與 $p_2$ 是預期比例，$\alpha$ 與 $\beta$ 分別是第一類與第二類錯誤率。它提醒我們樣本量對效應差異的平方反比敏感：想偵測的差異減半，所需樣本約增為四倍。學生專題受限於數據規模時，誠實的做法是報告你能偵測的最小效應，而不是事後宣稱「不顯著代表沒有效應」。檢定力不足的陰性結果是無資訊的結果，必須如此標示。

This is the approximate sample-size formula for comparing two proportions, where $p_1$ and $p_2$ are expected proportions and $\alpha$ and $\beta$ are type I and type II error rates. It reminds us that sample size scales with the inverse square of the effect difference: halving the difference you wish to detect roughly quadruples the required sample. When a student project is data-limited, the honest approach is to report the smallest effect you could detect rather than claim afterwards that non-significance means no effect. An underpowered negative result is an uninformative result and must be labelled as such.

### Deep Dive 3：資料洩漏與驗證設計 / Deep Dive 3: Data Leakage and Validation Design

深度探討三是資料洩漏，它是學生專題與已發表論文中最常見的效能灌水來源。洩漏的形式多樣：用全體數據計算標準化參數再分割訓練測試集、同一病人的多段記錄分散在訓練與測試兩邊、用測試集反覆調參、特徵工程時偷看標籤分佈。每一種都使測試集不再代表未見病人，效能估計系統性偏高，而且偏差大小無法事後修正，只能重新設計。正確做法是病人層級分割、所有前處理參數只在訓練摺內估計、巢狀交叉驗證分離調參與評估、最後在完全未觸碰的外部數據上驗證一次。

Deep Dive 3 is data leakage, the most common source of inflated performance in student projects and published papers alike. Leakage takes many forms: computing standardisation parameters on all data before splitting, scattering one patient's multiple records across training and test sets, repeatedly tuning on the test set, or peeking at label distributions during feature engineering. Each makes the test set unrepresentative of unseen patients and biases performance estimates upward, and the bias cannot be corrected afterwards — only redesigned away. Correct practice is patient-level splitting, estimating all preprocessing parameters inside training folds only, nested cross-validation separating tuning from evaluation, and a single final validation on completely untouched external data.

```mermaid
classDiagram
    class Dataset {
        +patients
        +records
        +split_by_patient()
    }
    class TrainingFold {
        +fit_preprocessing()
        +fit_classifier()
        +tune_hyperparameters()
    }
    class TestFold {
        +apply_frozen_pipeline()
        +evaluate_once()
    }
    class ExternalValidation {
        +new_site_or_time_period()
        +report_drift()
    }
    Dataset --> TrainingFold
    Dataset --> TestFold
    TestFold --> ExternalValidation
```

類別圖強調測試摺只能「套用凍結流程並評估一次」，外部驗證則來自新地點或新時間段。公開數據資源如 PhysioNet、MIMIC-III 與 Kaggle 醫療數據集使外部驗證成為可能，但也帶來新問題：不同數據集的標註定義、儀器與人口結構差異，本身就是分佈偏移的來源，效能下降時要分辨是模型問題還是定義問題。報告外部驗證時，必須描述兩個數據集的差異，而不是只給一個下降後的數字。

The class diagram emphasises that the test fold may only apply the frozen pipeline and evaluate once, while external validation comes from a new site or time period. Public resources such as PhysioNet, MIMIC-III, and Kaggle medical datasets make external validation feasible but introduce new problems: differing annotation definitions, devices, and population structures across datasets are themselves sources of distribution shift, and a performance drop must be attributed to model failure versus definition change. Reporting external validation requires describing differences between datasets, not just giving a lowered number.

### Deep Dive 4：從生物標記到臨床終點的試驗設計 / Deep Dive 4: Trial Design from Biomarker to Clinical Endpoint

深度探討四是如何設計臨床研究，把訊號生物標記連結到臨床終點。研究問題決定設計：若問「標記是否與疾病相關」，橫斷面診斷準確度研究足夠；若問「使用工具是否改善結果」，需要隨機對照試驗，把「提供工具輸出」作為介入，比較病人結果。兩者之間還有前瞻性隊列與影響研究等中間設計。ICH E6(R2) 良好臨床實踐規定了知情同意、數據完整性與監測要求；倫理審查不是行政障礙，而是保護病人與研究可信度的機制。設計時要預先定義主要終點、分析人群、缺失數據處理與停止規則，並登記研究計劃以防事後挑選結果。

Deep Dive 4 is how to design a clinical study linking a signal biomarker to a clinical endpoint. The research question determines the design: "is the marker associated with disease?" needs only a cross-sectional diagnostic accuracy study, while "does using the tool improve outcomes?" requires a randomised controlled trial treating provision of tool output as the intervention and comparing patient outcomes. Prospective cohorts and impact studies sit between these poles. ICH E6(R2) Good Clinical Practice specifies informed consent, data integrity, and monitoring requirements; ethics review is not an administrative obstacle but a mechanism protecting patients and study credibility. Design must pre-define the primary endpoint, analysis population, missing-data handling, and stopping rules, and register the protocol to prevent post hoc result selection.

替代終點的誘惑必須抵抗。生物標記改善（例如心率變異指標變好）不自動等於病人受益，歷史上多種藥物改善了替代指標卻增加死亡率。驗證替代終點需要證據顯示介入對標記的效應能預測介入對臨床終點的效應，這是比相關性強得多的要求。整合專題的報告應明確標示你的主張屬於哪一層：量測、相關、還是效用，並避免用下層證據的語言宣稱上層結論。審稿人與監管人員對這種層級混淆極為敏感，學生應及早養成精確表述的習慣。

The temptation of surrogate endpoints must be resisted. Biomarker improvement, such as better heart rate variability indices, does not automatically mean patient benefit; historically several drugs improved surrogate measures while increasing mortality. Validating a surrogate requires evidence that an intervention's effect on the marker predicts its effect on the clinical endpoint, a far stronger requirement than correlation. Your integration project report should state explicitly which level your claim occupies — measurement, association, or utility — and avoid claiming upper-level conclusions in lower-level evidence language. Reviewers and regulators are highly sensitive to this level confusion, and students should build precise expression habits early.

### Deep Dive 5：監管、品質與倫理的整合 / Deep Dive 5: Integrating Regulation, Quality, and Ethics

深度探討五是監管、品質與倫理如何與工程設計整合，而非事後補件。美國 FDA 的 510(k) 途徑適用於能證明與已上市器械實質等同的中低風險器械；軟體即醫療器材（SaMD）的監管思維進一步考慮軟體的臨床重要性與醫療情境風險。原閱讀材料列出的 SaMD 指引文獻應以 FDA 官方指引原文為準，引用時查證版本與年份，不要轉引二手摘要。ISO 13485 品質管理系統要求文件控制、設計歷史、風險管理與糾正預防措施；這些看似官僚的要求，實質是把「證據鏈」制度化：每個決定可追溯、每次變更可稽核、每個風險有對策。

Deep Dive 5 is how regulation, quality, and ethics integrate with engineering design rather than being paperwork added afterwards. The United States FDA 510(k) pathway applies to low-to-moderate risk devices that can demonstrate substantial equivalence to a marketed device; Software as a Medical Device (SaMD) thinking further weighs the software's clinical significance and healthcare-situation risk. SaMD guidance cited in the original readings should be checked against the official FDA guidance text, verifying version and year rather than quoting second-hand summaries. ISO 13485 quality management requires document control, design history, risk management, and corrective and preventive action; these apparently bureaucratic requirements institutionalise the chain of evidence: every decision traceable, every change auditable, every risk mitigated.

倫理層面，AI 診斷的特有問題包括：訓練數據的人口代表性（模型在未被代表的群體上效能較差）、責任歸屬（演算法、臨床人員、醫院、開發者誰負責）、知情同意（病人是否知道 AI 參與決策）、透明度（病人與臨床人員能否理解輸出依據）、以及自動化偏倚（人類過度信任機器輸出）。這些問題沒有純技術解法，但技術設計可以減輕或加劇它們：報告分群效能、提供不確定性估計、保留人類覆核、記錄決策日誌，都是把倫理寫進工程的具體做法。整合專題的倫理段落若只寫「我們重視隱私」，視為未思考；必須針對你的工具、你的數據、你的人群寫出具體風險與對策。

Ethically, AI diagnosis raises distinctive issues: representativeness of training data, with worse performance on under-represented groups; accountability among algorithm, clinician, hospital, and developer; informed consent about AI involvement in decisions; transparency of output rationale for patients and clinicians; and automation bias, where humans over-trust machine output. These have no purely technical solutions, but design choices mitigate or worsen them: reporting subgroup performance, providing uncertainty estimates, preserving human review, and logging decisions all write ethics into engineering concretely. An ethics paragraph in your integration project that merely says "we value privacy" counts as unconsidered; write specific risks and mitigations for your tool, your data, and your population.

```mermaid
erDiagram
    PATIENT ||--o{ RECORDING : provides
    RECORDING ||--o{ FEATURE : yields
    FEATURE }o--|| MODEL_VERSION : "input to"
    MODEL_VERSION ||--o{ PREDICTION : produces
    PREDICTION ||--o{ CLINICAL_DECISION : informs
    CLINICAL_DECISION ||--o{ OUTCOME : leads_to
    MODEL_VERSION ||--o{ VALIDATION_REPORT : "documented in"
```

實體關係圖展示可追溯性的數據結構：每個預測連結到模型版本，每個模型版本連結到驗證報告，每個臨床決定連結到結果。沒有這條追溯鏈，部署後發現問題時無法回答「哪些病人受影響、哪個版本造成、驗證時為何沒發現」。把追溯設計進數據模型，是品質系統思維對軟體架構的直接要求，也是專題報告中容易得分卻常被忽略的一節。

The entity-relationship diagram shows the data structure of traceability: every prediction links to a model version, every model version to a validation report, and every clinical decision to an outcome. Without this chain, a post-deployment problem cannot answer which patients were affected, which version caused it, or why validation missed it. Designing traceability into the data model is a direct requirement of quality-system thinking on software architecture, and an easily scored yet often neglected section of project reports.


## 十個深度問題 / Ten Deep Questions

以下十個深度問題對應原閱讀材料的五個反思問題並加以擴展，每題都要求跨週整合而非單章回憶。建議先獨立作答，再對照其後的詳解；詳解給出論證骨架與關鍵數字，但考試與專題答辯中，你必須能用自己的數據與設計填入骨架。注意每題的正確答案都包含條件與取捨，單一數字或單一結論通常是錯誤的信號。

The following ten deep questions extend the five reflection questions in the original readings, each requiring cross-week integration rather than single-chapter recall. Attempt each independently before consulting the detailed solutions that follow; the solutions provide argument skeletons and key numbers, but in examinations and project defences you must fill the skeleton with your own data and design. Note that every correct answer contains conditions and trade-offs; a single number or single conclusion is usually a sign of error.

**深度問題 1：** 如何驗證你的訊號處理改善了臨床結果，而不只是讓波形看起來更乾淨？請區分技術驗證、臨床驗證與臨床效用三層證據，並為每層給出研究設計。

**Deep Question 1:** How do you validate that your signal processing improves clinical outcomes rather than merely making waveforms look cleaner? Distinguish technical validation, clinical validation, and clinical utility, giving a study design for each level.

**深度問題 2：** 可靠特徵萃取所需的最低訊噪比是多少？請分別為 R 波偵測與 ST 段量測推導，並說明為甚麼答案不同。

**Deep Question 2:** What is the minimum SNR required for reliable feature extraction? Derive it separately for R-peak detection and ST-segment measurement, and explain why the answers differ.

**深度問題 3：** 如何設計臨床研究驗證你的診斷演算法？請寫明人群、參照標準、主要終點、樣本量邏輯與偏倚控制。

**Deep Question 3:** How would you design a clinical study to validate your diagnostic algorithm? Specify population, reference standard, primary endpoint, sample-size logic, and bias control.

**深度問題 4：** AI 醫療診斷的倫理考量有哪些？請針對數據代表性、責任歸屬、透明度與自動化偏倚各給一個具體設計對策。

**Deep Question 4:** What are the ethical considerations for AI-based medical diagnosis? Give one concrete design mitigation each for data representativeness, accountability, transparency, and automation bias.

**深度問題 5：** 訊號、統計與建模的整合如何創造臨床價值？請用一個完整例子說明三者缺一不可的理由。

**Deep Question 5:** How does integrating signals, statistics, and modelling create clinical value? Use one complete example to show why all three are indispensable.

**深度問題 6：** 你的分類器 AUC 為 0.92，但部署到盛行率低十倍的篩查場景後陽性預測值崩塌。請計算並解釋，並提出對策。

**Deep Question 6:** Your classifier has AUC 0.92, but positive predictive value collapses when deployed in screening with tenfold lower prevalence. Calculate, explain, and propose mitigations.

**深度問題 7：** 前處理濾波參數是在全體數據上調校的，測試準確率因此可能灌水多少？你如何重新設計驗證以獲得誠實估計？

**Deep Question 7:** Preprocessing filter parameters were tuned on all data, so how inflated might test accuracy be? How do you redesign validation for an honest estimate?

**深度問題 8：** ODE 藥效模型擬合優良但兩個參數高度相關。你能宣稱甚麼、不能宣稱甚麼？如何改善可辨識性？

**Deep Question 8:** An ODE pharmacodynamic model fits well but two parameters are highly correlated. What may you claim and not claim? How can identifiability be improved?

**深度問題 9：** 部署六個月後效能下降。你如何分辨人口漂移、儀器改變、標註定義改變與模型本身缺陷？監測計劃應如何預先設計？

**Deep Question 9:** Performance drops six months after deployment. How do you distinguish population drift, device change, annotation-definition change, and model defects? How should monitoring be designed in advance?

**深度問題 10：** 你的診斷軟體要走 FDA 510(k) 途徑。請說明實質等同的主張結構、需要的文件證據，以及更新模型時變更控制如何運作。

**Deep Question 10:** Your diagnostic software will pursue the FDA 510(k) pathway. Explain the structure of a substantial-equivalence claim, the documentary evidence required, and how change control works when updating the model.

## 詳解 / Detailed Solutions

### 詳解 1 / Solution 1

詳解一的骨架是驗證階梯。技術層：以已知輸入的模擬訊號與參考儀器量測，證明濾波與特徵萃取的誤差在預設容忍範圍內，例如 R 波位置誤差中位數與第 95 百分位數。臨床驗證層：以金標準標註的前瞻或回顧隊列，證明輸出與臨床狀態的關聯達到預設敏感度與特異度，並報告信賴區間與分群效能。效用層：隨機或階梯楔形設計比較「有工具」與「無工具」流程的病人結果、決策時間與成本。三層主張不可互相替代：波形乾淨不證明診斷準確，診斷準確不證明病人受益，因為受益還取決於後續治療是否存在與可及。

The skeleton of Solution 1 is the validation ladder. Technical level: using simulated signals with known inputs and reference-instrument measurements, show filtering and feature-extraction errors lie within pre-set tolerances, such as median and 95th-percentile R-peak timing error. Clinical validation level: using a prospective or retrospective cohort with gold-standard labels, show the output's association with clinical state meets pre-set sensitivity and specificity, reporting confidence intervals and subgroup performance. Utility level: a randomised or stepped-wedge design compares patient outcomes, decision time, and cost between workflows with and without the tool. The three claim levels cannot substitute for each other: clean waveforms do not prove accurate diagnosis, and accurate diagnosis does not prove patient benefit, because benefit also depends on whether effective downstream treatment exists and is accessible.

### 詳解 2 / Solution 2

詳解二要求逐特徵推導。R 波幅度約毫伏級、形態陡峭，偵測演算法利用斜率與頻帶能量，即使訊噪比低至約 0–10 dB，配合自適應閾值仍可維持高偵測率，這正是 Friesen et al. (1990) 噪聲敏感度比較所測量的。ST 段偏移的臨床閾值約 0.1 mV 量級，量測誤差須遠小於此，例如小於 0.025 mV，換算後對基線噪聲與濾波失真的要求嚴苛得多，所需有效訊噪比高出一個數量級以上。結論：最低訊噪比是特徵、容忍誤差與決策代價的函數，報告時必須寫出推導而非引用常數。

Solution 2 requires per-feature derivation. R waves are roughly millivolt-scale with steep morphology, and detection algorithms exploit slope and band energy, maintaining high detection rates even at SNR around 0–10 dB with adaptive thresholds — exactly what the noise-sensitivity comparison of Friesen et al. (1990) measured. ST-segment deviation has a clinical threshold around 0.1 mV, and measurement error must be far smaller, for example below 0.025 mV, which translates into far stricter requirements on baseline noise and filter distortion, with required effective SNR more than an order of magnitude higher. Conclusion: minimum SNR is a function of feature, tolerable error, and decision cost; report the derivation, not a cited constant.

### 詳解 3 / Solution 3

詳解三的設計要點：人群須代表預期使用人群並連續招募以避免譜偏倚；參照標準須獨立於被測工具、由盲法專家依預設準則判定；主要終點預先定義為敏感度與特異度（或 AUC）並給出目標值與信賴區間寬度；樣本量由陽性病例數決定敏感度精度、陰性病例數決定特異度精度，兩者都要計算；偏倚控制包括盲法、完整驗證（所有受試者都接受參照標準）、預先登記分析計劃與報告流程圖。遵循 ICH E6(R2) 的知情同意與數據管理要求，並預先定義亞組分析以檢查公平性。

Key design points for Solution 3: the population must represent intended users with consecutive recruitment to avoid spectrum bias; the reference standard must be independent of the index tool, judged by blinded experts under pre-set criteria; the primary endpoint is pre-defined as sensitivity and specificity, or AUC, with target values and confidence-interval widths; sample size is set by positive cases for sensitivity precision and negative cases for specificity precision, both calculated; bias control includes blinding, complete verification where every participant receives the reference standard, a pre-registered analysis plan, and a participant flow diagram. Follow ICH E6(R2) informed-consent and data-management requirements, and pre-define subgroup analyses to examine equity.

### 詳解 4 / Solution 4

詳解四要求倫理與設計一一對應。代表性：報告訓練與驗證數據的人口組成與分群效能，對效能較差群體補充數據或限制適用宣稱。責任歸屬：明確人機分工，演算法輸出分數與不確定性，臨床人員作最終決定並記錄覆核理由。透明度：提供特徵層級解釋與已知失敗模式，讓臨床人員能質疑輸出。自動化偏倚：介面設計避免預設接受，要求主動確認，監測覆核率異常下降。隱私與同意貫穿全程：數據最小化、去識別化、告知病人 AI 參與程度。每一項對策都要能在專題文件中指出對應的設計決定與驗證方法。

Solution 4 maps ethics to design one-to-one. Representativeness: report demographic composition and subgroup performance of training and validation data, supplementing data or restricting claims for groups with poorer performance. Accountability: define human–machine division of labour, with the algorithm outputting scores and uncertainty and clinicians making final decisions with recorded override reasons. Transparency: provide feature-level explanations and known failure modes so clinicians can challenge outputs. Automation bias: design interfaces against default acceptance, require active confirmation, and monitor for abnormal drops in override rates. Privacy and consent run throughout: data minimisation, de-identification, and informing patients about AI involvement. Each mitigation must point to a corresponding design decision and verification method in project documentation.

### 詳解 5 / Solution 5

詳解五以 ECG 藥物安全監測為例。訊號處理從含噪波形量測 QT 間期，決定量測誤差；統計分析判斷間期變化是否超出個體內變異、需要多少受試者、結論的不確定性多大；ODE 藥代—藥效模型把濃度—效應關係結構化，預測未觀察劑量與時間點的風險，並指出哪些病人因清除率低而風險更高。缺訊號層，模型擬合的是噪聲；缺統計層，無法分辨效應與隨機波動；缺模型層，結論無法外推到新劑量與新病人。臨床價值誕生於三者的介面：量測可信、推論誠實、外推有據。

Solution 5 uses ECG drug-safety monitoring as the example. Signal processing measures the QT interval from noisy waveforms and determines measurement error; statistical analysis judges whether interval changes exceed within-person variability, how many participants are needed, and how uncertain conclusions are; the ODE pharmacokinetic–pharmacodynamic model structures the concentration–effect relationship, predicts risk at unobserved doses and times, and identifies patients at higher risk due to low clearance. Without the signal layer the model fits noise; without statistics, effect cannot be separated from random fluctuation; without modelling, conclusions cannot extrapolate to new doses and patients. Clinical value is born at the interfaces: trustworthy measurement, honest inference, and grounded extrapolation.


### 詳解 6 / Solution 6

詳解六用陽性預測值公式計算。設敏感度與特異度同為 0.90，盛行率 10% 時陽性預測值約為 0.09 除以（0.09 加 0.09），即約 50%；盛行率降至 1% 時，陽性預測值約為 0.009 除以（0.009 加 0.099），即約 8.3%。也就是說篩查場景中九成以上的警報是假陽性，即使 AUC 不變。對策包括提高特異度工作點、以兩階段檢測確認陽性、把工具定位為排除而非確診（利用高陰性預測值）、以及在報告與介面中明示預測值隨盛行率變化。閾值政策必須隨部署場景重新制定，不能沿用開發場景的設定。

Solution 6 calculates with the positive predictive value formula. With sensitivity and specificity both 0.90 and prevalence 10%, PPV is about 0.09 divided by (0.09 plus 0.09), roughly 50%; at prevalence 1%, PPV is about 0.009 divided by (0.009 plus 0.099), roughly 8.3%. Over ninety percent of alerts in screening are therefore false positives even though AUC is unchanged. Mitigations include choosing a higher-specificity operating point, confirming positives with a second-stage test, positioning the tool for rule-out rather than rule-in by exploiting high negative predictive value, and stating explicitly in reports and interfaces that predictive values vary with prevalence. Threshold policy must be remade for each deployment setting, not inherited from development.

### 詳解 7 / Solution 7

詳解七指出灌水幅度無法事後精確知道，因為洩漏的偏差取決於調參自由度與數據量；自由度越大、數據越小，灌水越嚴重，極端情況下測試準確率可高估十個百分點以上。正確做法是把整條流程（包括濾波參數、標準化、特徵選擇、分類器超參數）封裝成單一管線，在巢狀交叉驗證的內層調參、外層評估，病人層級分割貫穿始終；最終模型在完全未觸碰的保留集或外部數據上只評估一次。報告時寫明分割單位、調參範圍與評估次數，讓讀者能判斷誠實程度。

Solution 7 notes that inflation magnitude cannot be known precisely after the fact, because leakage bias depends on tuning freedom and data size; greater freedom and smaller data mean worse inflation, exceeding ten percentage points in extreme cases. Correct practice encapsulates the entire pipeline — filter parameters, standardisation, feature selection, classifier hyperparameters — as a single unit, tuning in the inner loop of nested cross-validation and evaluating in the outer loop, with patient-level splitting throughout; the final model is evaluated exactly once on a completely untouched hold-out or external dataset. Reports must state the splitting unit, tuning ranges, and number of evaluations so readers can judge honesty.

### 詳解 8 / Solution 8

詳解八區分可宣稱與不可宣稱。你可以宣稱模型在觀察範圍內預測準確、參數組合（例如效應與濃度的比值）被數據良好決定；你不能宣稱每個參數的生理真值，也不能把高度相關參數的個別信賴區間當作獨立證據。改善可辨識性的方法包括：設計更豐富的激勵（多劑量、多時間點）、固定或以先驗約束部分參數、簡化模型結構、量測額外變量、以及做結構與實務可辨識性分析。報告參數時附相關矩陣與剖面似然，讓讀者看見不確定性的形狀，而不只是點估計。

Solution 8 distinguishes claimable from unclaimable. You may claim accurate prediction within the observed range and that a parameter combination, such as an effect-to-concentration ratio, is well determined by data; you may not claim physiological truth for each parameter, nor treat individual confidence intervals of highly correlated parameters as independent evidence. Improving identifiability includes richer excitation design with multiple doses and time points, fixing or prior-constraining some parameters, simplifying model structure, measuring additional variables, and performing structural and practical identifiability analysis. Report parameter correlation matrices and profile likelihoods so readers see the shape of uncertainty, not only point estimates.

### 詳解 9 / Solution 9

詳解九的診斷方法是分層比較。先檢查輸入分佈：訊號品質指標、儀器型號、採樣設定是否改變，分辨儀器與流程因素。再檢查人口組成與盛行率，分辨人口漂移。再以盲法重新標註一小批近期病例，分辨標註定義漂移。最後在原始驗證集上重跑凍結模型，確認模型本身未被意外更改。監測計劃須在部署前設計：監測哪些輸入、輸出與結果指標，頻率多高，觸發閾值是甚麼，觸發後誰負責、採取甚麼行動（調查、回滾、重新驗證）。沒有預先計劃的監測只是事後解釋。

Solution 9 diagnoses by layered comparison. First inspect input distributions — signal-quality indices, device models, sampling settings — to identify device and workflow factors. Next examine population composition and prevalence for population drift. Then blindly re-annotate a small batch of recent cases to detect annotation-definition drift. Finally rerun the frozen model on the original validation set to confirm the model itself was not inadvertently changed. Monitoring must be designed before deployment: which input, output, and outcome metrics, at what frequency, with what trigger thresholds, and who acts with what response — investigation, rollback, or revalidation — when triggered. Monitoring without a prior plan is merely post hoc explanation.

### 詳解 10 / Solution 10

詳解十說明 510(k) 的主張結構：識別謂詞器械（predicate device），逐項比較預期用途、技術特徵與效能數據，論證差異不引發新的安全或效能問題，必要時以台架、軟體驗證與臨床數據支持。文件證據包括設計歷史、風險分析、軟體生命週期文件、驗證報告與標籤，置於 ISO 13485 品質系統之下管理。模型更新時，變更控制評估更新是否改變預期用途或技術特徵、是否需要新的驗證或新的上市申請；預先訂定的變更計劃可把可預見更新的驗證方法事先與監管機構溝通。學生專題的對應練習是版本紀錄、變更日誌與每次變更後重跑驗證。

Solution 10 explains the 510(k) claim structure: identify a predicate device, compare intended use, technological characteristics, and performance data item by item, argue that differences raise no new safety or effectiveness questions, and support the argument with bench, software verification, and clinical data where needed. Documentary evidence includes design history, risk analysis, software life-cycle documentation, validation reports, and labelling, managed under an ISO 13485 quality system. When updating the model, change control assesses whether the update alters intended use or technological characteristics and whether new validation or a new submission is required; a predetermined change plan can agree foreseeable update validation methods with regulators in advance. The student-project analogue is version records, change logs, and rerunning validation after every change.

## 整合檢查清單與結語 / Integration Checklist and Conclusion

提交整合專題前，請逐項核對以下檢查清單。擷取：採樣率與解析度有推導、訊號品質旗標有定義。前處理：濾波參數相對於臨床問題辯護、失真有量化。特徵：定義精確、量測誤差與缺失率有報告。分類：分割在病人層級、調參與評估分離、校準與區分同時報告。閾值：工作點有臨床政策理由、預測值按部署盛行率計算。模型：ODE 假設寫明、參數可辨識性與不確定性有報告。驗證：主張層級標示正確、金標準獨立且盲法。文件：版本、決定與變更可追溯，報告符合 IEEE／ACM 格式。倫理：分群效能、責任分工與人類覆核有具體設計。

Before submitting the integration project, check each item on this list. Acquisition: sampling rate and resolution derived, signal-quality flags defined. Preprocessing: filter parameters defended relative to the clinical question, distortion quantified. Features: definitions precise, measurement error and missingness reported. Classification: patient-level splitting, tuning separated from evaluation, calibration and discrimination both reported. Threshold: operating point justified as clinical policy, predictive values computed at deployment prevalence. Modelling: ODE assumptions stated, parameter identifiability and uncertainty reported. Validation: claim level labelled correctly, gold standard independent and blinded. Documentation: versions, decisions, and changes traceable, report in IEEE/ACM format. Ethics: subgroup performance, accountability division, and human review concretely designed.

第十二週的真正畢業標準不是完成一個準確率好看的模型，而是能向臨床人員、統計學家、監管人員與病人四種聽眾，分別用他們的語言辯護同一條證據鏈：對臨床人員講工作點與流程影響，對統計學家講設計與不確定性，對監管人員講可追溯性與風險控制，對病人講這個工具對他個人意味著甚麼、錯誤時會發生甚麼。能做到這一點，你就完成了從「會用工具」到「能建造可信醫療工具」的跨越，這正是第二階段整合與專題研習之間的橋樑。帶著這條證據鏈思維進入專題，你的設計決定將經得起質疑，你的結論將值得信任。

The true graduation standard of Week 12 is not finishing a model with attractive accuracy, but defending the same chain of evidence to four audiences in their own languages: operating points and workflow impact for clinicians, design and uncertainty for statisticians, traceability and risk control for regulators, and what the tool means for an individual patient, including what happens when it errs, for patients. Achieving this completes the crossing from "can use tools" to "can build trustworthy medical tools", which is exactly the bridge between Phase 2 integration and the capstone. Carry this chain-of-evidence thinking into the capstone, and your design decisions will withstand questioning and your conclusions will deserve trust.

## 參考文獻 / References

- Bland, J.M. and Altman, D.G. (1986). Statistical methods for assessing agreement between two methods of clinical measurement. *The Lancet*, 327(8476), 307–310.
- Cobelli, C., Foster, D., and Toffolo, G. (2000). *Tracer Kinetics in Biomedical Research: From Data to Model*. Kluwer Academic / Plenum Publishers.
- Friesen, G.M., Jannett, T.C., Jadallah, M.A., Yates, S.L., Quint, S.R., and Nagle, H.T. (1990). A comparison of the noise sensitivity of nine QRS detection algorithms. *IEEE Transactions on Biomedical Engineering*, 37(1), 85–98.
- Hodgkin, A.L. and Huxley, A.F. (1952). A quantitative description of membrane current and its application to conduction and excitation in nerve. *Journal of Physiology*, 117(4), 500–544.
- Oppenheim, A.V., Schafer, R.W., and Buck, J.R. (1999). *Discrete-Time Signal Processing*, 2nd edition. Prentice Hall.
- Rangayyan, R.M. (2015). *Biomedical Signal Analysis: A Case-Study Approach*, 2nd edition. Wiley-IEEE Press. Chapters 7–10 assigned.
- Thakor, N.V., Webster, J.G., and Tompkins, W.J. (1984). Estimation of QRS complex power spectra for design of a QRS filter. *IEEE Transactions on Biomedical Engineering*, 31(11), 702–706. Note: the original readings list a related 1984 ambulatory R-wave detection item in *Biomedical Sciences Instrumentation*; verify the exact citation before quoting it in assessed work.
- Webster, J.G. (ed.) (2010). *Medical Instrumentation: Application and Design*, 4th edition. Wiley. Chapter 15 assigned.
- International Council for Harmonisation (2016). ICH E6(R2) Guideline for Good Clinical Practice.
- International Organization for Standardization (2016). ISO 13485:2016 Medical devices — Quality management systems — Requirements for regulatory purposes.
- U.S. Food and Drug Administration. Software as a Medical Device (SaMD) guidance and 510(k) premarket notification resources. Consult the current official FDA guidance text and version before citation; do not rely on second-hand summaries.
- PhysioNet. Computing in Cardiology Challenge and MIMIC-III Database. Consult current data-use agreements and documentation before use.
