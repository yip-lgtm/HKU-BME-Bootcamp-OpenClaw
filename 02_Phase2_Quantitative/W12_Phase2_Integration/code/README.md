# Week 12 Code Lab — Phase 2 Integration: Complete Diagnostic Pipeline (BMED3603)

> **週次 Week**: Week 12（Phase 2 Integration）　|　**檔案用途 File purpose**: 程式實驗 Code lab：心律不整偵測完整管線連 Python 與繪圖　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)
> **Week**: Week 12 (Phase 2 Integration) | **File purpose**: Code lab: a complete arrhythmia-detection pipeline with Python and plotting | **Language**: Bilingual (Traditional Chinese + English)

## 本週定位與學習目標 Overview and Learning Objectives

本週 code lab 把 Phase 2 三條線擰成一條診斷管線：Week 7–9 的訊號處理（合成 ECG、濾波、特徵）、Week 10 的統計（組間比較、效應量、相關）、Week 11 的生理建模（β 阻斷劑 PK/PD）。原文是一支 700 餘行的單檔程式，含合成 30 對 30 段 ECG、特徵萃取、t 檢定、Cohen d、族群 PK/PD 與綜合圖；本版保留其架構與參數（fs=500 Hz、10 秒、隨機種子 42），拆成可逐段執行與檢查的模組，並修正原文參考文獻中混入的雜字。預估時間 3–4 小時，前置套件 numpy、scipy、matplotlib。

This week's code lab twists the three strands of Phase 2 into one diagnostic pipeline: signal processing from Weeks 7-9 (synthetic ECG, filtering, features), statistics from Week 10 (between-group comparisons, effect sizes, correlation), and physiological modelling from Week 11 (beta-blocker PK/PD). The original was a single-file program of more than 700 lines, containing synthesis of 30 versus 30 ECG segments, feature extraction, t-tests, Cohen's d, population PK/PD, and a composite figure; this version preserves its architecture and parameters (fs=500 Hz, 10 seconds, random seed 42), splits it into modules that can be run and checked section by section, and corrects stray characters that had crept into the original references. The estimated time is 3-4 hours, and the prerequisite packages are numpy, scipy, and matplotlib.

This capstone integrates signal processing, statistics and pharmacokinetic modelling into one arrhythmia-detection pipeline, with plotting at every stage so errors are seen, not assumed away.

完成本份教材後，你應該能夠：

After completing this material, you should be able to:

1. 生成並預處理合成 ECG，說明濾波參數理由
   Generate and preprocess synthetic ECGs and explain the reasons for the filter parameters.
2. 萃取心率、心率變異與 QRS 寬度特徵
   Extract features for heart rate, heart rate variability, and QRS width.
3. 以效應量與檢定比較正常與心律不整組
   Compare the normal and arrhythmic groups using effect sizes and tests.
4. 建立 β 阻斷劑一室 PK 加 Emax PD 模型
   Build a one-compartment PK plus Emax PD model for a beta blocker.
5. 把結果組裝成一張可判讀的綜合圖
   Assemble the results into one interpretable composite figure.

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

Suggested way to read: first read the mental models to build intuition, then do the deep questions, and only at the end compare with the worked solutions; skipping the derivations and memorising answers directly will fail as soon as the examination changes the numbers.

## 術語對照表 Bilingual Glossary

| 中文術語 | English term | 一句定義 One-line definition |
|---|---|---|
| 心電圖 | electrocardiogram | 心臟電活動的體表記錄 |
| 心率變異 | heart rate variability | RR 間期波動的統計量 |
| QRS 波群 | QRS complex | 心室去極化的銳波 |
| 帶通濾波 | bandpass filter | 保留目標頻帶的濾波器 |
| 效應量 | effect size | 以標準差為單位的組間差 |
| 藥物動力學 | pharmacokinetics | 藥物濃度隨時間的變化 |
| 藥效學 | pharmacodynamics | 濃度與效應的關係 |
| Emax 模型 | Emax model | 效應隨濃度飽和的模型 |
| 功率譜密度 | power spectral density | 功率隨頻率的分布 |
| 敏感度 | sensitivity | 真陽性被檢出的比例 |
| 特異度 | specificity | 真陰性被排除的比例 |
| 偽影 | artifact | 非生理來源的訊號污染 |

## 5 個核心心智模型 Five Core Mental Models

心智模型不是口號，而是專家用來預測與除錯的壓縮版理論：每個模型都標明提出者與年份、運作機制、
在生物醫學工程的應用，以及可核查的具體數字。數字是模型的「指紋」，記住數量級比記住小數位重要。

Mental models are not slogans but compressed theories that experts use to predict and debug: each model states its proposer and year, its operating mechanism, its application in biomedical engineering, and verifiable concrete numbers. The numbers are a model's fingerprint, and remembering the order of magnitude matters more than remembering decimal places.

### 心智模型 1：管線思維 Pipeline thinking

- **學者與年份 Scholar and year**：Pan 1985 與 Tompkins 1985 的即時 QRS 偵測演算法
  **Scholar and year**: the real-time QRS detection algorithm of Pan 1985 and Tompkins 1985.
- **機制 Mechanism**：前處理、偵測、特徵、分類、驗證串聯，每段輸出可獨立檢查，錯誤不跨段隱藏
  **Mechanism**: preprocessing, detection, features, classification, and validation are chained together, each stage's output can be checked independently, and errors do not stay hidden across stages.
- **BME 應用 Application**：穿戴式心律監測、遠距醫療警報系統
  **BME application**: wearable cardiac-rhythm monitoring and telemedicine alarm systems.
- **具體數字 Key numbers**：Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫
  **Key numbers**: Pan-Tompkins uses a 5-15 Hz bandpass plus differentiation, squaring, and integration, with a detection rate above 99% on standard databases.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it (pipeline thinking)**: when facing a new problem, first ask what direction and what order of magnitude this model predicts, then decide what to measure or calculate; if the result departs from the prediction by more than an order of magnitude, check the assumptions before suspecting the instrument.
- **失效邊界 Where it fails**：合成 ECG 過於乾淨，真實偽影會使偵測率下降
  **Where it fails**: synthetic ECGs are too clean, and real artifacts will lower the detection rate.
- **證據鏈 Evidence chain**：支持「管線思維 Pipeline thinking」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: the evidence supporting pipeline thinking is not a single experiment but a closed loop of measurement, perturbation, and prediction: first measure the key number (Pan-Tompkins uses a 5-15 Hz bandpass plus differentiation, squaring, and integration, with a detection rate above 99% on standard databases), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally validate with new data that took no part in building the model. When reading the literature, label each paper as measurement, perturbation, or prediction, and you will immediately see where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。穿戴式心律監測、遠距醫療警報系統 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: when turning a model into an engineering specification, write the target value, the permitted deviation, and the failure-detection method together. For example, do not write only 'improve performance'; state under what measurement conditions, from which number to which number, and with what sensing or assay this will be confirmed. Applications such as wearable cardiac-rhythm monitoring and telemedicine alarm systems work precisely because they turn a mechanism into measurable specifications.

### 心智模型 2：特徵即生理假設 Features as hypotheses

- **學者與年份 Scholar and year**：Task Force 1996 制定 HRV 量測標準
  **Scholar and year**: Task Force 1996 established the HRV measurement standards.
- **機制 Mechanism**：選 HR、RMSSD、LF/HF、QRS 寬度等於宣稱這些量承載診斷資訊，須以統計驗證
  **Mechanism**: choosing HR, RMSSD, LF/HF, and QRS width amounts to claiming that these quantities carry diagnostic information, which must be verified statistically.
- **BME 應用 Application**：自主神經功能評估、心衰風險分層
  **BME application**: autonomic-function assessment and heart-failure risk stratification.
- **具體數字 Key numbers**：正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz
  **Key numbers**: normal RMSSD is about 20-50 ms; LF is 0.04-0.15 Hz and HF is 0.15-0.4 Hz.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it (features as hypotheses)**: with a new problem, begin by asking which direction and which order of magnitude the model predicts, and only then decide what to measure or compute; if an outcome differs from the prediction by over an order of magnitude, examine the assumptions first rather than blaming the instrument.
- **失效邊界 Where it fails**：HRV 指標受呼吸、姿勢與藥物干擾，非純自主神經讀數
  **Where it fails**: HRV indices are disturbed by breathing, posture, and drugs, so they are not pure readouts of the autonomic nervous system.
- **證據鏈 Evidence chain**：支持「特徵即生理假設 Features as hypotheses」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: support for features as hypotheses comes not from one experiment but from a closed loop of measurement, perturbation, and prediction: first measure the key numbers (normal RMSSD about 20-50 ms; LF 0.04-0.15 Hz, HF 0.15-0.4 Hz), then vary one variable to see whether the system moves as the mechanism predicts, and finally validate on new data not used in modelling. Labelling each paper you read as measurement, perturbation, or prediction immediately reveals where the evidential gap is.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。自主神經功能評估、心衰風險分層 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: translating a model into an engineering specification requires the target value, the allowable deviation, and the method for detecting failure all at once. Writing merely 'improve performance' is not enough; specify the measurement conditions, the starting and ending numbers, and the sensing or assay that will confirm them. Autonomic-function assessment and heart-failure risk stratification succeed as applications because they convert the mechanism into measurable specifications.

### 心智模型 3：效應量先於 p 值 Effect size first

- **學者與年份 Scholar and year**：Cohen 1988 建立效應量詮釋框架
  **Scholar and year**: Cohen 1988 established the framework for interpreting effect sizes.
- **機制 Mechanism**：p 值隨樣本數縮小，效應量回答差異大不大；兩者並報才完整
  **Mechanism**: the p-value shrinks as sample size grows, whereas the effect size answers how large the difference is; only reporting both is complete.
- **BME 應用 Application**：臨床試驗設計、裝置效能宣稱審查
  **BME application**: clinical-trial design and review of device-performance claims.
- **具體數字 Key numbers**：d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）
  **Key numbers**: d=0.2 is small, 0.5 medium, and 0.8 large; 30 people per group can detect d of about 0.74 (80% power).
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it (effect size first)**: on meeting a new problem, ask first what direction and order of magnitude this model predicts before deciding what to measure or calculate; a result more than an order of magnitude away from the prediction should prompt a check of assumptions, not immediate suspicion of the instrument.
- **失效邊界 Where it fails**：效應量門檻是慣例，臨床重要性須另以結局定義
  **Where it fails**: effect-size thresholds are conventions, and clinical importance must be defined separately by outcomes.
- **證據鏈 Evidence chain**：支持「效應量先於 p 值 Effect size first」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: the evidence for putting effect size first is not a single experiment but the closed loop of measurement, perturbation, and prediction: first measure the key numbers (d=0.2 small, 0.5 medium, 0.8 large; 30 per group can detect d of about 0.74 at 80% power), then change one variable and observe whether the system moves in the predicted direction, and finally validate with fresh data that played no part in model building. Marking every paper as measurement, perturbation, or prediction shows you at once where the evidence is missing.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。臨床試驗設計、裝置效能宣稱審查 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: an engineering specification derived from a model must state the target, the tolerance, and how failure will be detected. It is not enough to write 'improve performance'; give the measurement conditions, the number it should move from and to, and the sensor or assay for confirmation. Clinical-trial design and review of device-performance claims are viable applications precisely because they turn the mechanism into measurable specifications.

### 心智模型 4：PK/PD 連結劑量與效應 PK/PD link

- **學者與年份 Scholar and year**：Sheiner 1979 提出效應室模型概念
  **Scholar and year**: Sheiner 1979 proposed the effect-compartment model concept.
- **機制 Mechanism**：一室 PK 給濃度曲線、Emax 給效應曲線，參數變異產生族群預測區間
  **Mechanism**: one-compartment PK gives the concentration curve and Emax gives the effect curve, while parameter variability generates population prediction intervals.
- **BME 應用 Application**：個人化給藥、閉環麻醉與血壓控制
  **BME application**: personalised dosing, closed-loop anaesthesia, and blood-pressure control.
- **具體數字 Key numbers**：β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度
  **Key numbers**: beta blockers lower heart rate by about 10-20 bpm, and EC50 determines the half-effect concentration.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it (the PK/PD link)**: for any new problem, first ask in which direction and at what order of magnitude the model predicts change, then choose what to measure or calculate; if the result is over an order of magnitude from the prediction, inspect the assumptions before doubting the instrument.
- **失效邊界 Where it fails**：一室模型忽略分布相與活性代謝物
  **Where it fails**: the one-compartment model ignores the distribution phase and active metabolites.
- **證據鏈 Evidence chain**：支持「PK/PD 連結劑量與效應 PK/PD link」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: evidence for the PK/PD link between dose and effect is not one experiment but a measurement-perturbation-prediction loop: first measure the key numbers (beta blockers reduce heart rate by about 10-20 bpm, and EC50 sets the half-effect concentration), then alter one variable to see whether the system moves as the mechanism predicts, and finally validate using new data excluded from model construction. Classifying each paper as measurement, perturbation, or prediction makes the evidence gap immediately visible.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。個人化給藥、閉環麻醉與血壓控制 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: when a model becomes an engineering specification, include the target value, permissible deviation, and failure-detection method together. Rather than writing only 'improve performance', specify the measurement conditions, the numerical change required, and the sensing or assay that will verify it. Personalised dosing, closed-loop anaesthesia, and blood-pressure control work as applications because they make the mechanism into measurable specifications.

### 心智模型 5：驗證分層 Validation layers

- **學者與年份 Scholar and year**：Fisher 1925 的實驗設計與顯著性框架
  **Scholar and year**: Fisher 1925, the experimental-design and significance framework.
- **機制 Mechanism**：技術驗證（程式正確）、統計驗證（差異真實）、臨床驗證（有用）三層不可跳級
  **Mechanism**: technical validation (the program is correct), statistical validation (the difference is real), and clinical validation (it is useful) are three layers that cannot be skipped.
- **BME 應用 Application**：醫療軟體上市前驗證、演算法審計
  **BME application**: pre-market validation of medical software and algorithm auditing.
- **具體數字 Key numbers**：合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗
  **Key numbers**: synthetic data complete only the first layer; clinical claims require real data and prospective trials.
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
  **How to use it (validation layers)**: when a new problem arises, first ask what direction and what order of magnitude the model predicts, then decide what to measure or compute; if the result deviates by more than an order of magnitude, check the assumptions before suspecting the instrument.
- **失效邊界 Where it fails**：統計顯著不等於臨床可用，誤報率決定警報疲勞
  **Where it fails**: statistical significance does not equal clinical usability, and the false-alarm rate determines alarm fatigue.
- **證據鏈 Evidence chain**：支持「驗證分層 Validation layers」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
  **Evidence chain**: support for validation layers is not a single experiment but the closed loop of measurement, perturbation, and prediction: first measure the key point (synthetic data complete only the first layer, and clinical claims need real data and prospective trials), then change one variable and see whether the system moves in the direction the mechanism predicts, and finally validate with new data that took no part in building the model. Labelling each paper as measurement, perturbation, or prediction immediately shows where the evidence gap lies.
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。醫療軟體上市前驗證、演算法審計 這類應用之所以成立，正是因為它把機制變成了可量測的規格。
  **Design implication**: turning a model into an engineering specification means writing the target value, allowed deviation, and failure-detection method at the same time. Do not write only 'improve performance'; state the measurement conditions, from which number to which number, and what sensing or assay will confirm it. Pre-market validation of medical software and algorithm auditing are applications that stand up because they convert the mechanism into measurable specifications.

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

A disagreement is not a vote on who is right and who is wrong, but different readings of the same body of evidence under different assumptions. Each disagreement gives the strongest argument on each side and what new evidence could genuinely advance the debate - this is the watershed between research thinking and memorisation thinking.

### 根本分歧 1：合成數據還是真實數據先行

- **甲方的最強論點 Position A, strongest form**：合成數據真值已知、適合除錯與教學
  **Position A, strongest form**: with synthetic data the ground truth is known, making it suitable for debugging and teaching.
- **乙方的最強論點 Position B, strongest form**：合成分布與臨床差異會讓效能高估，遷移失敗常見
  **Position B, strongest form**: differences between synthetic and clinical distributions will cause performance to be overestimated, and transfer failure is common.
- **關鍵證據 Decisive evidence**：同一演算法在合成與 MIT-BIH 資料庫的偵測率落差
  **Decisive evidence**: the gap in detection rate for the same algorithm on synthetic data versus the MIT-BIH database.
- **對 BME 的含義 Implication**：教學用合成、宣稱用真實，兩者標籤不可混
  **Implication for BME**: use synthetic data for teaching and real data for claims; the two labels must not be mixed.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say (synthetic versus real data first)**: do not stop after writing that both sides have a point; state under what conditions side A prevails, under what conditions side B prevails, and give a measurable discriminating indicator.

### 根本分歧 2：閾值分類還是機器學習

- **甲方的最強論點 Position A, strongest form**：規則閾值可解釋、易驗證、監管友善
  **Position A, strongest form**: rule-based thresholds are interpretable, easy to validate, and regulator-friendly.
- **乙方的最強論點 Position B, strongest form**：學習模型抓非線性特徵組合，效能在大數據占優
  **Position B, strongest form**: learning models capture nonlinear combinations of features, and their performance prevails with big data.
- **關鍵證據 Decisive evidence**：小樣本時簡單模型常勝；大樣本且分布穩定時學習模型勝
  **Decisive evidence**: with small samples simple models often win; with large samples and a stable distribution, learning models win.
- **對 BME 的含義 Implication**：先建閾值基線，學習模型須打敗基線才值得複雜度
  **Implication for BME**: build a threshold baseline first; a learning model must beat the baseline to be worth its complexity.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say (threshold classification versus machine learning)**: rather than stopping at 'both sides have merit', identify the conditions favouring A, those favouring B, and a measurable criterion that discriminates between them.

### 根本分歧 3：LF/HF 是否代表交感平衡

- **甲方的最強論點 Position A, strongest form**：LF/HF 曾被廣泛解讀為交感迷走平衡指標
  **Position A, strongest form**: LF/HF was widely interpreted as an index of sympathovagal balance.
- **乙方的最強論點 Position B, strongest form**：LF 成分混合交感迷走與壓力反射，單一比值過度簡化
  **Position B, strongest form**: the LF component mixes sympathetic, vagal, and baroreflex influences, so a single ratio oversimplifies.
- **關鍵證據 Decisive evidence**：藥理阻斷實驗顯示 LF 不隨交感阻斷單調變化
  **Decisive evidence**: pharmacological blockade experiments show that LF does not change monotonically with sympathetic blockade.
- **對 BME 的含義 Implication**：報告 LF、HF 原值與呼吸條件，不單報比值下結論
  **Implication for BME**: report the raw LF and HF values and the breathing conditions; do not draw conclusions from the ratio alone.
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。
  **What your judgement should say (whether LF/HF represents sympathetic balance)**: do not merely write that both sides have a point and stop; specify when A has the advantage, when B does, and provide a measurable discriminating indicator.

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

Answer independently first, writing down numbers and units, and only then look at the worked solutions that follow. Every question deliberately demands a calculation or a design judgement, because purely qualitative statements cannot expose gaps in understanding.

1. 合成 ECG 的 fs=500 Hz、10 秒共多少樣本？奈奎斯特頻率多少，夠刻畫 QRS 嗎？
   With fs=500 Hz for a synthetic ECG, how many samples are there in 10 seconds? What is the Nyquist frequency, and is it enough to characterise the QRS?
2. 帶通 0.5–40 Hz 各去掉什麼干擾？為何診斷 ECG 需低至 0.05 Hz？
   What interference does each end of a 0.5-40 Hz bandpass remove? Why does diagnostic ECG need to go as low as 0.05 Hz?
3. 由 RR 間期計算心率與 RMSSD，給一組數字例。
   Calculate heart rate and RMSSD from RR intervals, giving a numerical example.
4. 兩組心率均值差 15 bpm、合併標準差 12，Cohen d 多少？如何詮釋？
   The two groups' mean heart rates differ by 15 bpm with a pooled standard deviation of 12; what is Cohen's d, and how should it be interpreted?
5. 每組 30 人、α=0.05、檢力 80% 可偵測的最小 d 約多少？
   With 30 people per group, alpha=0.05, and 80% power, approximately what is the smallest detectable d?
6. 一室 PK：劑量 50 mg、分布體積 100 L、清除率 10 L/h，峰濃度與半衰期？
   One-compartment PK: dose 50 mg, volume of distribution 100 L, clearance 10 L/h - what are the peak concentration and half-life?
7. Emax=25 bpm、EC50=0.2 mg/L、濃度 0.5 mg/L 時心率下降多少？
   With Emax=25 bpm, EC50=0.2 mg/L, and a concentration of 0.5 mg/L, by how much does heart rate fall?
8. 族群模擬參數變異 ±30% 的預測區間如何計算與判讀？
   How is the prediction interval calculated and interpreted when population-simulation parameters vary by plus or minus 30%?
9. 敏感度 95%、特異度 90%、盛行率 1% 時陽性預測值多少？
   With sensitivity 95%, specificity 90%, and prevalence 1%, what is the positive predictive value?
10. 綜合圖應含哪四類面板，才能讓讀者自行核查結論？
   Which four types of panel should the composite figure contain so that readers can check the conclusions themselves?

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$HR=\frac{60}{\overline{RR}},\quad RMSSD=\sqrt{\frac{1}{N-1}\sum (RR_{i+1}-RR_i)^2}$$

- **變量定義 Variables**：HR 心率 bpm；RR 間期秒；RMSSD 相鄰差均方根
  **Variables**: HR is heart rate in bpm; RR is the interval in seconds; RMSSD is the root mean square of successive differences.
- **數字例 Worked numbers**：RR 均值 0.8 s 得 HR 75 bpm；相鄰差典型 30 ms 得 RMSSD 約 30 ms
  **Worked numbers**: a mean RR of 0.8 s gives HR 75 bpm; typical successive differences of 30 ms give RMSSD of about 30 ms.

### 方程 2

$$d=\frac{\bar{x}_1-\bar{x}_2}{s_{pooled}}$$

- **變量定義 Variables**：d Cohen 效應量；s 合併標準差
  **Variables**: d is Cohen's effect size; s is the pooled standard deviation.
- **數字例 Worked numbers**：差 15、s=12 得 d=1.25，屬大效應
  **Worked numbers**: a difference of 15 with s=12 gives d=1.25, which is a large effect.

### 方程 3

$$C(t)=\frac{Dose}{V}e^{-kt},\quad k=\frac{CL}{V}$$

- **變量定義 Variables**：C 濃度；V 分布體積；CL 清除率；k 消除速率常數
  **Variables**: C is concentration; V is volume of distribution; CL is clearance; k is the elimination rate constant.
- **數字例 Worked numbers**：50 mg、V=100 L 得 C0=0.5 mg/L；CL=10 得 k=0.1/h，半衰期 6.9 h
  **Worked numbers**: 50 mg with V=100 L gives C0=0.5 mg/L; CL=10 gives k=0.1/h and a half-life of 6.9 h.

### 方程 4

$$E=\frac{E_{max}C}{EC_{50}+C}$$

- **變量定義 Variables**：E 效應；Emax 最大效應；EC50 半效濃度
  **Variables**: E is effect; Emax is the maximum effect; EC50 is the half-effect concentration.
- **數字例 Worked numbers**：Emax=25、EC50=0.2、C=0.5 得 E=17.9 bpm 下降
  **Worked numbers**: Emax=25, EC50=0.2, and C=0.5 give E, a fall of 17.9 bpm.

## Deep Dive 1–5 深度專題

### Deep Dive 1：合成 ECG 的生成邏輯

**中文講解**：以高斯波疊加 P、QRS、T 並加 RR 抖動與噪聲，正常組規律、心律不整組間期變異大。真值已知是合成數據的教學價值，也是其局限。

**Explanation**: Gaussian waves are superimposed for P, QRS, and T, with RR jitter and noise added; the normal group is regular while the arrhythmic group has large interval variability. Known ground truth is the teaching value of synthetic data and also its limitation.

**English**：Synthetic ECGs built from Gaussian waves with known RR intervals let students verify detectors against ground truth.

**推導或例題 Derivation / worked example**：fs=500 Hz、10 s 得 5000 樣本；QRS 寬 80 ms 佔 40 樣本，偵測解析度充足。

**Derivation / worked example**: fs=500 Hz for 10 s gives 5000 samples; a QRS width of 80 ms occupies 40 samples, so detection resolution is ample.

**真實案例 Real case**：MIT-BIH 心律不整資料庫是真實數據驗證的標準，合成通過後必須在此複測。

**Real case**: the MIT-BIH arrhythmia database is the standard for validation on real data; after passing on synthetic data, the method must be retested there.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check (the logic of synthetic ECG generation)**: close the material and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「合成 ECG 的生成邏輯」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: when reading about the logic of synthetic ECG generation, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under ideal model conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion - temperature, concentration, sampling rate, sample size, or material batch - because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold out is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension (the logic of synthetic ECG generation)**: compare this topic with the five mental models above, pointing out which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result, if it appeared, would make you abandon the current explanation? Being able to write the falsifying condition in advance is what counts as genuine understanding rather than post hoc rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate, and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 2：濾波參數的生理理由

**中文講解**：高通 0.5 Hz 去基線漂移、低通 40 Hz 去肌電、陷波去工頻。診斷 ST 段需高通低至 0.05 Hz，監測模式可放寬，規格隨用途變。

**Explanation**: a 0.5 Hz high-pass removes baseline drift, a 40 Hz low-pass removes electromyographic activity, and a notch removes mains interference. Diagnostic ST-segment work needs the high-pass as low as 0.05 Hz, whereas monitoring mode can relax it; the specification changes with the purpose.

**English**：Filter corners encode clinical purpose: monitoring tolerates 0.5 hertz high-pass, diagnostic ST analysis needs 0.05 hertz.

**推導或例題 Derivation / worked example**：基線漂移約 0.1–0.3 Hz、肌電 20–200 Hz、工頻 50 Hz，三者頻帶分離使濾波可行。

**Derivation / worked example**: baseline drift is about 0.1-0.3 Hz, electromyographic activity 20-200 Hz, and mains interference 50 Hz; the separation of these three bands makes filtering feasible.

**真實案例 Real case**：起搏器感測以帶通區分 QRS 與 T 波，參數錯誤造成過感測或漏感測。

**Real case**: pacemaker sensing uses bandpass filtering to distinguish QRS complexes from T waves, and wrong parameters cause oversensing or undersensing.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check (the physiological reasons for filter parameters)**: close the material and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「濾波參數的生理理由」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: when reading about the physiological reasons for filter parameters, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under ideal model conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion - temperature, concentration, sampling rate, sample size, or material batch - because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold out is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension (the physiological reasons for filter parameters)**: compare this topic with the five mental models above, pointing out which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result, if it appeared, would make you abandon the current explanation? Being able to write the falsifying condition in advance is what counts as genuine understanding rather than post hoc rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate, and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 3：統計驗證的完整報告

**中文講解**：報均值差、95% 信賴區間、效應量與 p 值四者。只報 p 小於 0.05 無法判斷差異大小與精確度，是原文管線最該補強處。

**Explanation**: report all four of the mean difference, the 95% confidence interval, the effect size, and the p-value. Reporting only that p is below 0.05 cannot show the size or precision of a difference, and this is where the original pipeline most needs strengthening.

**English**：Report difference, confidence interval, effect size and p-value together; significance alone says nothing about magnitude.

**推導或例題 Derivation / worked example**：d=1.25、每組 30 人時 t 約 4.8、p 小於 0.001，信賴區間寬度顯示估計精確度。

**Derivation / worked example**: with d=1.25 and 30 people per group, t is about 4.8 and p is below 0.001, while the confidence-interval width shows the precision of the estimate.

**真實案例 Real case**：期刊與監管單位現要求效應量與區間，單 p 值報告逐漸不被接受。

**Real case**: journals and regulators now require effect sizes and intervals, and reporting a lone p-value is gradually ceasing to be accepted.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check (complete reporting of statistical validation)**: close the material and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「統計驗證的完整報告」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: when reading about complete reporting of statistical validation, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under ideal model conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion - temperature, concentration, sampling rate, sample size, or material batch - because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold out is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension (complete reporting of statistical validation)**: compare this topic with the five mental models above, pointing out which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result, if it appeared, would make you abandon the current explanation? Being able to write the falsifying condition in advance is what counts as genuine understanding rather than post hoc rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate, and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 4：PK/PD 族群模擬

**中文講解**：個體參數以對數常態分布抽樣 ±30% 變異，模擬 200 人得中位數與 95% 預測區間，顯示同劑量下效應的個體散布。

**Explanation**: individual parameters are sampled from lognormal distributions with plus-or-minus 30% variability, and simulating 200 people gives the median and the 95% prediction interval, showing the spread of individual effects at the same dose.

**English**：Population simulation with parameter variability shows the spread of responses to one dose, guiding dosing margins.

**推導或例題 Derivation / worked example**：EC50 變異使心率下降分布寬約 ±8 bpm，解釋臨床劑量滴定的必要。

**Derivation / worked example**: EC50 variability makes the distribution of heart-rate falls about plus or minus 8 bpm wide, explaining why clinical dose titration is necessary.

**真實案例 Real case**：華法林與多數抗癲癇藥以治療藥物監測處理此變異。

**Real case**: warfarin and most antiepileptic drugs use therapeutic drug monitoring to handle this variability.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check (PK/PD population simulation)**: close the material and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「PK/PD 族群模擬」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: when reading about PK/PD population simulation, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under ideal model conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion - temperature, concentration, sampling rate, sample size, or material batch - because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold out is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension (PK/PD population simulation)**: compare this topic with the five mental models above, pointing out which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result, if it appeared, would make you abandon the current explanation? Being able to write the falsifying condition in advance is what counts as genuine understanding rather than post hoc rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate, and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis and something every BME design report should do.

### Deep Dive 5：陽性預測值與盛行率

**中文講解**：敏感度特異度是檢驗性質，陽性預測值還取決於盛行率。低盛行率篩檢即使檢驗優秀，陽性多為假陽性。

**Explanation**: sensitivity and specificity are properties of the test, whereas positive predictive value also depends on prevalence. In low-prevalence screening, even with an excellent test, most positives are false positives.

**English**：Positive predictive value collapses at low prevalence even for accurate tests, shaping screening policy.

**推導或例題 Derivation / worked example**：敏感 95%、特異 90%、盛行 1%：PPV=0.0095/(0.0095+0.099)≈8.8%。

**Derivation / worked example**: sensitivity 95%, specificity 90%, prevalence 1%: PPV=0.0095/(0.0095+0.099), which is about 8.8%.

**真實案例 Real case**：穿戴裝置心房顫動警報的假陽性負擔正是此算術的現實版。

**Real case**: the false-positive burden of atrial-fibrillation alerts from wearable devices is exactly the real-world version of this arithmetic.

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**Self-check (positive predictive value and prevalence)**: close the material and state in one sentence this topic's input, output, and most fragile assumption; if you cannot, reread the derivation section rather than the concluding sentence.

**常見誤解 Common misconception**：讀「陽性預測值與盛行率」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**Common misconception**: when reading about positive predictive value and prevalence, the most common errors are treating correlation as causation, treating a mean as the value for every individual, or carrying numbers obtained under ideal model conditions directly into clinical or experimental conditions. The correction is to cite the conditions whenever you cite a conclusion - temperature, concentration, sampling rate, sample size, or material batch - because numbers without conditions cannot be compared. Another misconception is remembering only the direction and not the order of magnitude; being right in direction but tenfold out is, in engineering, equivalent to being wrong.

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

**Extension (positive predictive value and prevalence)**: compare this topic with the five mental models above, pointing out which model it mainly relies on and where it revises that model. Then think of a counterexample: what experimental result, if it appeared, would make you abandon the current explanation? Being able to write the falsifying condition in advance is what counts as genuine understanding rather than post hoc rationalisation. Finally, change one constant in the derivation to twice or half its value, recalculate, and judge whether the conclusion still holds - this is the smallest version of sensitivity analysis and something every BME design report should do.

## Code Lab：完整管線 Python（可執行、含繪圖）

### 執行順序與檢查點

1. 先跑合成與濾波，畫圖確認 QRS 清晰、基線平穩。
   First run synthesis and filtering, and plot to confirm that the QRS complexes are clear and the baseline is steady.
2. 再跑特徵與統計，核對 d 與 p 的數量級。
   Then run features and statistics, checking the orders of magnitude of d and p.
3. 最後跑 PK/PD 與綜合圖，四面板齊全才算完成。
   Finally run PK/PD and the composite figure; it counts as complete only when all four panels are present.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
from scipy.stats import ttest_ind
rng = np.random.default_rng(42)
FS, DUR = 500, 10
t = np.arange(0, DUR, 1 / FS)

def synth_ecg(hr, rr_cv, noise=0.03):
    rr = 60.0 / hr
    beats, cur = [], 0.5
    while cur < DUR - 0.5:
        beats.append(cur)
        cur += rr * rng.normal(1.0, rr_cv)
    x = np.zeros_like(t)
    for b in beats:
        x += 0.15 * np.exp(-((t - b + 0.16) ** 2) / (2 * 0.02 ** 2))  # P
        x += -0.12 * np.exp(-((t - b + 0.02) ** 2) / (2 * 0.008 ** 2))  # Q
        x += 1.0 * np.exp(-((t - b) ** 2) / (2 * 0.01 ** 2))  # R
        x += -0.25 * np.exp(-((t - b - 0.03) ** 2) / (2 * 0.01 ** 2))  # S
        x += 0.3 * np.exp(-((t - b - 0.32) ** 2) / (2 * 0.04 ** 2))  # T
    return x + rng.normal(0, noise, len(t)), np.array(beats)

def bandpass(x, lo=0.5, hi=40.0):
    sos = signal.butter(4, [lo, hi], btype='bandpass', fs=FS, output='sos')
    return signal.sosfiltfilt(sos, x)

def features(beats):
    rr = np.diff(beats)
    return 60.0 / rr.mean(), np.sqrt(np.mean(np.diff(rr) ** 2)) * 1000  # bpm, ms

normal, arr = [], []
for _ in range(30):
    _, b = synth_ecg(rng.normal(72, 6), 0.03)
    normal.append(features(b))
    _, b = synth_ecg(rng.normal(95, 14), 0.18)
    arr.append(features(b))
normal, arr = np.array(normal), np.array(arr)

def cohens_d(a, b):
    sp = np.sqrt(((len(a) - 1) * a.var(ddof=1) + (len(b) - 1) * b.var(ddof=1)) / (len(a) + len(b) - 2))
    return (a.mean() - b.mean()) / sp

for i, name in enumerate(['HR bpm', 'RMSSD ms']):
    tt = ttest_ind(normal[:, i], arr[:, i])
    print(name, 'd =', round(cohens_d(normal[:, i], arr[:, i]), 2), 'p =', tt.pvalue)

# PK/PD: one-compartment plus Emax, population variability
hours = np.linspace(0, 24, 241)
def pkpd(cl, v, ec50, emax=25.0, dose=50.0):
    conc = dose / v * np.exp(-cl / v * hours)
    return emax * conc / (ec50 + conc)

curves = np.array([pkpd(10 * rng.lognormal(0, 0.3), 100 * rng.lognormal(0, 0.3),
                        0.2 * rng.lognormal(0, 0.3)) for _ in range(200)])
med = np.median(curves, axis=0)
lo, hi = np.percentile(curves, [2.5, 97.5], axis=0)

x_n, _ = synth_ecg(72, 0.03)
x_a, _ = synth_ecg(105, 0.18)
fig, axes = plt.subplots(2, 2, figsize=(11, 7))
axes[0, 0].plot(t, bandpass(x_n)); axes[0, 0].set_title('Normal ECG filtered')
axes[0, 1].plot(t, bandpass(x_a)); axes[0, 1].set_title('Arrhythmic ECG filtered')
axes[1, 0].boxplot([normal[:, 0], arr[:, 0]], labels=['Normal', 'Arrhythmic'])
axes[1, 0].set_ylabel('Heart rate bpm')
axes[1, 1].plot(hours, med); axes[1, 1].fill_between(hours, lo, hi, alpha=0.3)
axes[1, 1].set_xlabel('Hours'); axes[1, 1].set_ylabel('HR reduction bpm')
plt.tight_layout(); plt.savefig('W12_pipeline.png', dpi=150); plt.show()
```

### 程式判讀

- `sosfiltfilt` 為零相位離線濾波，適合本 lab 分析，不可直接部署即時監測。
  `sosfiltfilt` is zero-phase offline filtering, suitable for analysis in this lab but not directly deployable for real-time monitoring.
- 特徵由真值 beat 位置算出；進階版改以 Pan-Tompkins 偵測並與真值比對敏感度。
  Features are calculated from the ground-truth beat positions; an advanced version instead uses Pan-Tompkins detection and compares sensitivity against the ground truth.
- 族群曲線的陰影是 95% 預測區間，不是均值信賴區間，兩者不可混寫。
  The shading on the population curve is a 95% prediction interval, not a confidence interval for the mean; the two must not be written as if they were the same.
- 隨機種子固定使結果可重現；換種子重跑，結論方向應不變。
  Fixing the random seed makes the results reproducible; rerun with a different seed and the direction of the conclusions should not change.

### 預期輸出

- 正常與心律不整組 HR、RMSSD 的 d 與 p，心率組應見大效應。
  The d and p values for HR and RMSSD in the normal and arrhythmic groups, with a large effect expected for the heart-rate group.
- 綜合圖四面板：兩段 ECG、心率箱形圖、PK/PD 中位數與預測區間。
  The four-panel composite figure: two ECG segments, a heart-rate box plot, and the PK/PD median with its prediction interval.
- 一段結論：哪個特徵區分力最強、PK/PD 變異對給藥的含義。
  A concluding passage: which feature has the strongest discriminating power, and what PK/PD variability implies for dosing.

## 圖解總覽 Diagrams（五種不同類型）

### 圖 1：管線流程 flowchart

```mermaid
flowchart LR
 A[合成ECG] --> B[帶通濾波]
 B --> C[特徵萃取]
 C --> D[統計比較]
 D --> E[PKPD模型]
 E --> F[綜合圖]
```

### 圖 2：驗證時序 sequence

```mermaid
sequenceDiagram
 participant D as 數據
 participant P as 管線
 participant S as 統計
 participant R as 報告
 D->>P: 原始訊號
 P->>S: 特徵表
 S->>R: 效應量與區間
 R-->>D: 結論與限制
```

### 圖 3：模型狀態 state

```mermaid
stateDiagram-v2
 [*] --> 未驗證
 未驗證 --> 技術驗證: 合成真值通過
 技術驗證 --> 統計驗證: 效應量確認
 統計驗證 --> 臨床驗證: 真實數據
 臨床驗證 --> [*]
```

### 圖 4：Lab 排程 gantt

```mermaid
gantt
 title Week12 Lab
 dateFormat YYYY-MM-DD
 section 訊號
 合成與濾波 :a1, 2026-03-23, 1d
 特徵 :a2, after a1, 1d
 section 模型
 統計與PKPD :a3, after a2, 1d
 綜合圖 :a4, after a3, 1d
```

### 圖 5：Phase2 整合 mindmap

```mermaid
mindmap
 root((診斷管線))
  訊號
   濾波
   特徵
  統計
   效應量
   檢定
  建模
   PK
   Emax
  驗證
   合成
   臨床
```

## 詳解 1–10 Worked Solutions

每題先重述要找的量，再列步驟與單位檢查，最後給結論。單位對不上時，答案幾乎必然錯誤——先修單位，再修數字。

For each question, first restate the quantity to be found, then set out the steps and unit check, and finally give the conclusion. When the units do not match, the answer is almost certainly wrong - fix the units first, then the numbers.

### 詳解 1

**題目重述 Restatement**：樣本數與奈奎斯特

**Restatement**: sample count and Nyquist frequency.

**步驟 Steps**：

**Steps**: the calculation proceeds as follows.

- 500×10=5000 樣本
  500 x 10 = 5000 samples.
- 奈奎斯特 250 Hz
  The Nyquist frequency is 250 Hz.
- QRS 能量主要在 40 Hz 以下，足夠
  QRS energy lies mainly below 40 Hz, so this is sufficient.

**結論 Answer**：5000 樣本，奈奎斯特 250 Hz 足夠。

**Answer**: 5000 samples, and a Nyquist frequency of 250 Hz is sufficient.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (sample count and Nyquist frequency)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 2

**題目重述 Restatement**：帶通理由

**Restatement**: the reasons for the bandpass.

**步驟 Steps**：

**Steps**: each filter edge has its own role.

- 高通去基線漂移與呼吸
  The high-pass removes baseline drift and breathing.
- 低通去肌電與高頻噪聲
  The low-pass removes electromyographic activity and high-frequency noise.
- ST 診斷需 0.05 Hz 高通保低頻形態
  ST diagnosis needs a 0.05 Hz high-pass to preserve low-frequency morphology.

**結論 Answer**：0.5–40 監測、0.05–150 診斷。

**Answer**: 0.5-40 for monitoring and 0.05-150 for diagnosis.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the bandpass rationale)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 3

**題目重述 Restatement**：HR 與 RMSSD

**Restatement**: HR and RMSSD.

**步驟 Steps**：

**Steps**: work from the RR intervals.

- RR 0.8 s 得 75 bpm
  An RR of 0.8 s gives 75 bpm.
- 相鄰差均方根即 RMSSD
  The root mean square of successive differences is RMSSD.
- 差典型 30 ms 得約 30 ms
  Typical differences of 30 ms give about 30 ms.

**結論 Answer**：75 bpm、RMSSD 約 30 ms。

**Answer**: 75 bpm, with RMSSD of about 30 ms.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (HR and RMSSD)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 4

**題目重述 Restatement**：Cohen d

**Restatement**: Cohen's d.

**步驟 Steps**：

**Steps**: divide the difference by the pooled standard deviation.

- 15/12=1.25
- 遠大於 0.8 大效應門檻
  This is far above the 0.8 threshold for a large effect.
- 組間重疊小
  The overlap between groups is small.

**結論 Answer**：d=1.25，大效應。

**Answer**: d=1.25, a large effect.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (Cohen's d)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 5

**題目重述 Restatement**：可偵測效應

**Restatement**: the detectable effect.

**步驟 Steps**：

**Steps**: use the sample size, significance level, and power.

- 每組 30、雙尾 α 0.05、檢力 0.8
  30 per group, two-tailed alpha 0.05, power 0.8.
- 最小 d 約 0.74
  The minimum d is about 0.74.
- 小效應需更大樣本
  Small effects require a larger sample.

**結論 Answer**：約 d=0.74。

**Answer**: about d=0.74.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the detectable effect)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 6

**題目重述 Restatement**：PK 計算

**Restatement**: the PK calculation.

**步驟 Steps**：

**Steps**: compute the initial concentration and rate constant.

- C0=50/100=0.5 mg/L
- k=10/100=0.1 每小時
  k=10/100=0.1 per hour.
- 半衰期 ln2/0.1=6.9 h
  The half-life is ln2/0.1=6.9 h.

**結論 Answer**：峰 0.5 mg/L、半衰期 6.9 小時。

**Answer**: a peak of 0.5 mg/L and a half-life of 6.9 hours.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the PK calculation)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 7

**題目重述 Restatement**：Emax 效應

**Restatement**: the Emax effect.

**步驟 Steps**：

**Steps**: substitute into the Emax equation.

- 25×0.5/(0.2+0.5)
- =12.5/0.7≈17.9
- 達最大效應約 71%
  This reaches about 71% of the maximum effect.

**結論 Answer**：心率下降約 17.9 bpm。

**Answer**: heart rate falls by about 17.9 bpm.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the Emax effect)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 8

**題目重述 Restatement**：預測區間

**Restatement**: the prediction interval.

**步驟 Steps**：

**Steps**: take percentiles of the simulated curves.

- 逐時取模擬曲線 2.5 與 97.5 百分位
  At each time point, take the 2.5th and 97.5th percentiles of the simulated curves.
- 區間含個體變異，非均值不確定性
  The interval contains individual variability, not uncertainty about the mean.
- 寬度指導劑量安全邊際
  Its width guides the dose safety margin.

**結論 Answer**：以百分位帶呈現個體散布。

**Answer**: present the individual spread as a percentile band.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the prediction interval)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 9

**題目重述 Restatement**：陽性預測值

**Restatement**: positive predictive value.

**步驟 Steps**：

**Steps**: combine true and false positives at 1% prevalence.

- 真陽性 0.95×0.01=0.0095
  True positives: 0.95 x 0.01 = 0.0095.
- 假陽性 0.10×0.99=0.099
  False positives: 0.10 x 0.99 = 0.099.
- PPV=0.0095/0.1085≈8.8%

**結論 Answer**：約 8.8%，低盛行率主導。

**Answer**: about 8.8%, dominated by the low prevalence.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (positive predictive value)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

### 詳解 10

**題目重述 Restatement**：綜合圖面板

**Restatement**: the composite-figure panels.

**步驟 Steps**：

**Steps**: include one panel for each link in the chain.

- 原始與濾波訊號各一
  One each for the raw and filtered signals.
- 特徵分布與效應量
  Feature distributions and effect sizes.
- PK/PD 曲線與區間、結論文字
  The PK/PD curve and interval, plus the concluding text.

**結論 Answer**：四面板讓讀者核查全鏈。

**Answer**: four panels let the reader check the whole chain.

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

**Unit and magnitude check (the composite-figure panels)**: write the answer's units in full and compare them with the quantity the question asks for; then estimate the order of magnitude by another route (for example per unit, per minute, or as a percentage) as a cross-check. If the two routes differ by more than a factor of two, look first for a missed conversion or an activation/background subtraction rather than hurrying to change the conclusion. Marks lost in examinations and laboratory reports are usually not conceptual errors but errors of units, exponents, or denominator definition, and this step intercepts most of them.

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，

When revising, do not reread section by section; instead walk along one causal chain: first use the five mental models to predict the system's behaviour, then use the three fundamental disagreements to check which contested assumptions the predictions depend on, then use the calculations from the ten deep questions to turn the predictions into numbers, and finally return to the real cases in the Deep Dives to see how those numbers are rewritten in reality by noise, individual differences, and measurement limits. Being able to walk this whole chain, and at each step say 'if the assumption is wrong, in which direction and by how much will the conclusion be biased', is the evidence that you have reached this week's standard.
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

**串連 1（管線思維 Pipeline thinking）**：機制的核心是「前處理、偵測、特徵、分類、驗證串聯，每段輸出可獨立檢查，錯誤不跨段隱藏」。它給出的可核查數字是「Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫」。
在應用上它支撐「穿戴式心律監測、遠距醫療警報系統」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：合成 ECG 過於乾淨，真實偽影會使偵測率下降。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 1 (pipeline thinking)**: the core of the mechanism is that preprocessing, detection, features, classification, and validation are chained, each stage's output can be checked independently, and errors do not hide across stages. The verifiable number it gives is that Pan-Tompkins, with a 5-15 Hz bandpass plus differentiation, squaring, and integration, achieves a detection rate above 99% on standard databases. In application it supports wearable cardiac-rhythm monitoring and telemedicine alarm systems. When revising, recalculate that number by hand and write down its most fragile assumption: synthetic ECGs are too clean, and real artifacts will lower the detection rate. If an examination or report changes the conditions, first judge whether the assumption still holds and only then decide whether the formula can be applied directly; this matters more than memorising conclusions and is exactly where understanding is distinguished from memory.

**串連 2（特徵即生理假設 Features as hypotheses）**：機制的核心是「選 HR、RMSSD、LF/HF、QRS 寬度等於宣稱這些量承載診斷資訊，須以統計驗證」。它給出的可核查數字是「正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz」。
在應用上它支撐「自主神經功能評估、心衰風險分層」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：HRV 指標受呼吸、姿勢與藥物干擾，非純自主神經讀數。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 2 (features as hypotheses)**: the core of the mechanism is that choosing HR, RMSSD, LF/HF, and QRS width amounts to claiming these quantities carry diagnostic information, which must be verified statistically. Its verifiable numbers are that normal RMSSD is about 20-50 ms, LF is 0.04-0.15 Hz, and HF is 0.15-0.4 Hz. In application it supports autonomic-function assessment and heart-failure risk stratification. In revision, recalculate those numbers yourself and note the most fragile assumption: HRV indices are disturbed by breathing, posture, and drugs and are not pure autonomic readouts. If the conditions change in an examination or report, judge first whether the assumption still holds before deciding whether the formula applies directly; that is more important than reciting conclusions and is precisely the line between understanding and memory.

**串連 3（效應量先於 p 值 Effect size first）**：機制的核心是「p 值隨樣本數縮小，效應量回答差異大不大；兩者並報才完整」。它給出的可核查數字是「d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）」。
在應用上它支撐「臨床試驗設計、裝置效能宣稱審查」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：效應量門檻是慣例，臨床重要性須另以結局定義。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 3 (effect size first)**: the mechanism's core is that the p-value shrinks with sample size while the effect size answers how large the difference is, and only reporting both is complete. The checkable numbers are d=0.2 small, 0.5 medium, 0.8 large, and 30 per group detecting d of about 0.74 at 80% power. In application it supports clinical-trial design and review of device-performance claims. While revising, redo the calculation by hand and write the most fragile assumption: effect-size thresholds are conventions, and clinical importance must be defined separately by outcomes. When conditions change, first assess whether the assumption survives, then whether the formula can be used as-is; this outweighs memorising the conclusion and marks the difference between understanding and memory.

**串連 4（PK/PD 連結劑量與效應 PK/PD link）**：機制的核心是「一室 PK 給濃度曲線、Emax 給效應曲線，參數變異產生族群預測區間」。它給出的可核查數字是「β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度」。
在應用上它支撐「個人化給藥、閉環麻醉與血壓控制」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：一室模型忽略分布相與活性代謝物。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 4 (the PK/PD link between dose and effect)**: the core mechanism is that one-compartment PK gives the concentration curve, Emax gives the effect curve, and parameter variability produces population prediction intervals. Its verifiable numbers are that beta blockers lower heart rate by about 10-20 bpm and EC50 determines the half-effect concentration. In application it supports personalised dosing, closed-loop anaesthesia, and blood-pressure control. During revision, recalculate the number personally and record its most fragile assumption: the one-compartment model ignores the distribution phase and active metabolites. If an examination or report alters the conditions, first decide whether the assumption still holds and only then whether the formula applies directly; this is more important than memorising conclusions and is exactly what separates understanding from memory.

**串連 5（驗證分層 Validation layers）**：機制的核心是「技術驗證（程式正確）、統計驗證（差異真實）、臨床驗證（有用）三層不可跳級」。它給出的可核查數字是「合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗」。
在應用上它支撐「醫療軟體上市前驗證、演算法審計」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：統計顯著不等於臨床可用，誤報率決定警報疲勞。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**Link 5 (validation layers)**: the mechanism's core is that technical validation (the program is correct), statistical validation (the difference is real), and clinical validation (it is useful) are three layers that cannot be skipped. The verifiable point it gives is that synthetic data complete only the first layer, while clinical claims need real data and prospective trials. In application it supports pre-market validation of medical software and algorithm auditing. When revising, work through that claim by hand and write down its most fragile assumption: statistical significance is not clinical usability, and the false-alarm rate determines alarm fatigue. If conditions change in an examination or report, judge whether the assumption still holds before deciding on direct use of a formula; this matters more than reciting conclusions and is precisely where understanding parts from memory.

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

Classifying errors matters more than counting them: conceptual errors mean returning to the mental models, unit errors mean building a checklist, and arithmetic errors mean slowing down and writing line by line. Tally the three kinds separately and you will find your weakness usually concentrated in one kind; a week of targeted correction yields more than a month of blindly drilling questions.

## 本週收尾 Checklist

- [ ] 程式可執行且產出 W12_pipeline.png
  The program runs and produces W12_pipeline.png.
- [ ] d、p、信賴區間並報
  d, p, and the confidence interval are reported together.
- [ ] 零相位濾波的離線限制已註明
  The offline limitation of zero-phase filtering is noted.
- [ ] 預測區間與信賴區間不混寫
  The prediction interval and confidence interval are not conflated.
- [ ] 結論含合成數據局限
  The conclusion includes the limitations of synthetic data.

## References 參考文獻

- Pan 1985 and Tompkins 1985, A real-time QRS detection algorithm, IEEE Transactions on Biomedical Engineering 32, 230-236
- Cohen 1988, Statistical Power Analysis for the Behavioral Sciences, 2nd edition, Lawrence Erlbaum Associates
- Fisher 1925, Statistical Methods for Research Workers, Oliver and Boyd, Edinburgh
- Hodgkin 1952 and Huxley 1952, A quantitative description of membrane current, Journal of Physiology 117, 500-544
- Rangayyan 2015, Biomedical Signal Analysis: A Case-Study Approach, 2nd edition, Wiley-IEEE Press
- Oppenheim 1997 and Schafer 2010, Discrete-Time Signal Processing, 3rd edition, Prentice Hall
- Sheiner 1979, Simultaneous modeling of pharmacokinetics and pharmacodynamics, Clinical Pharmacology and Therapeutics 25, 358-371

