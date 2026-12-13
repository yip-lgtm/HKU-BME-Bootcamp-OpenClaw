# Week 12 Code Lab — Phase 2 Integration: Complete Diagnostic Pipeline (BMED3603)

> **週次 Week**: Week 12（Phase 2 Integration）　|　**檔案用途 File purpose**: 程式實驗 Code lab：心律不整偵測完整管線連 Python 與繪圖　|　**語言 Language**: 中英對照 Bilingual (繁體中文 + English)

## 本週定位與學習目標 Overview and Learning Objectives

本週 code lab 把 Phase 2 三條線擰成一條診斷管線：Week 7–9 的訊號處理（合成 ECG、濾波、特徵）、Week 10 的統計（組間比較、效應量、相關）、Week 11 的生理建模（β 阻斷劑 PK/PD）。原文是一支 700 餘行的單檔程式，含合成 30 對 30 段 ECG、特徵萃取、t 檢定、Cohen d、族群 PK/PD 與綜合圖；本版保留其架構與參數（fs=500 Hz、10 秒、隨機種子 42），拆成可逐段執行與檢查的模組，並修正原文參考文獻中混入的雜字。預估時間 3–4 小時，前置套件 numpy、scipy、matplotlib。

This capstone integrates signal processing, statistics and pharmacokinetic modelling into one arrhythmia-detection pipeline, with plotting at every stage so errors are seen, not assumed away.

完成本份教材後，你應該能夠：

1. 生成並預處理合成 ECG，說明濾波參數理由
2. 萃取心率、心率變異與 QRS 寬度特徵
3. 以效應量與檢定比較正常與心律不整組
4. 建立 β 阻斷劑一室 PK 加 Emax PD 模型
5. 把結果組裝成一張可判讀的綜合圖

After completing this material you should be able to state each objective in your own words,
reproduce the key calculations without looking at the solutions, and explain where the model breaks down.
建議讀法：先讀心智模型建立直覺，再做深度問題，最後才對照詳解；跳過推導直接背答案，考試換數字就會失效。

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

### 心智模型 1：管線思維 Pipeline thinking

- **學者與年份 Scholar and year**：Pan 1985 與 Tompkins 1985 的即時 QRS 偵測演算法
- **機制 Mechanism**：前處理、偵測、特徵、分類、驗證串聯，每段輸出可獨立檢查，錯誤不跨段隱藏
- **BME 應用 Application**：穿戴式心律監測、遠距醫療警報系統
- **具體數字 Key numbers**：Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
- **失效邊界 Where it fails**：合成 ECG 過於乾淨，真實偽影會使偵測率下降
- **證據鏈 Evidence chain**：支持「管線思維 Pipeline thinking」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。穿戴式心律監測、遠距醫療警報系統 這類應用之所以成立，正是因為它把機制變成了可量測的規格。

### 心智模型 2：特徵即生理假設 Features as hypotheses

- **學者與年份 Scholar and year**：Task Force 1996 制定 HRV 量測標準
- **機制 Mechanism**：選 HR、RMSSD、LF/HF、QRS 寬度等於宣稱這些量承載診斷資訊，須以統計驗證
- **BME 應用 Application**：自主神經功能評估、心衰風險分層
- **具體數字 Key numbers**：正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
- **失效邊界 Where it fails**：HRV 指標受呼吸、姿勢與藥物干擾，非純自主神經讀數
- **證據鏈 Evidence chain**：支持「特徵即生理假設 Features as hypotheses」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。自主神經功能評估、心衰風險分層 這類應用之所以成立，正是因為它把機制變成了可量測的規格。

### 心智模型 3：效應量先於 p 值 Effect size first

- **學者與年份 Scholar and year**：Cohen 1988 建立效應量詮釋框架
- **機制 Mechanism**：p 值隨樣本數縮小，效應量回答差異大不大；兩者並報才完整
- **BME 應用 Application**：臨床試驗設計、裝置效能宣稱審查
- **具體數字 Key numbers**：d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
- **失效邊界 Where it fails**：效應量門檻是慣例，臨床重要性須另以結局定義
- **證據鏈 Evidence chain**：支持「效應量先於 p 值 Effect size first」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。臨床試驗設計、裝置效能宣稱審查 這類應用之所以成立，正是因為它把機制變成了可量測的規格。

### 心智模型 4：PK/PD 連結劑量與效應 PK/PD link

- **學者與年份 Scholar and year**：Sheiner 1979 提出效應室模型概念
- **機制 Mechanism**：一室 PK 給濃度曲線、Emax 給效應曲線，參數變異產生族群預測區間
- **BME 應用 Application**：個人化給藥、閉環麻醉與血壓控制
- **具體數字 Key numbers**：β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
- **失效邊界 Where it fails**：一室模型忽略分布相與活性代謝物
- **證據鏈 Evidence chain**：支持「PK/PD 連結劑量與效應 PK/PD link」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。個人化給藥、閉環麻醉與血壓控制 這類應用之所以成立，正是因為它把機制變成了可量測的規格。

### 心智模型 5：驗證分層 Validation layers

- **學者與年份 Scholar and year**：Fisher 1925 的實驗設計與顯著性框架
- **機制 Mechanism**：技術驗證（程式正確）、統計驗證（差異真實）、臨床驗證（有用）三層不可跳級
- **BME 應用 Application**：醫療軟體上市前驗證、演算法審計
- **具體數字 Key numbers**：合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗
- **如何使用 How to use it**：遇到新問題時先問「這個模型預測什麼方向、什麼數量級」，再決定要量測或計算什麼；若結果偏離預測一個數量級以上，先檢查假設而不是先懷疑儀器。
- **失效邊界 Where it fails**：統計顯著不等於臨床可用，誤報率決定警報疲勞
- **證據鏈 Evidence chain**：支持「驗證分層 Validation layers」的證據不是單一實驗，而是量測、擾動與預測三者的閉環：先量到關鍵數字（合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗），再改變一個變量看系統是否按機制預測的方向移動，最後用未參與建模的新數據驗證。讀文獻時把每篇論文標記為量測、擾動或預測三類之一，你會立刻看出證據缺口在哪裡。
- **設計含義 Design implication**：把模型翻成工程規格時，要同時寫目標值、容許偏差與失效偵測方法。例如不能只寫「提升效能」，而要寫明在哪個量測條件下、由哪個數字變到哪個數字、以及用什麼感測或化驗確認。醫療軟體上市前驗證、演算法審計 這類應用之所以成立，正是因為它把機制變成了可量測的規格。

## 3 個根本分歧 Three Fundamental Disagreements

分歧不是誰對誰錯的投票，而是同一批證據在不同假設下的不同讀法。每個分歧都給出各方最強論點，
以及什麼新證據能真正推進爭論——這是研究型思維與背誦型思維的分水嶺。

### 根本分歧 1：合成數據還是真實數據先行

- **甲方的最強論點 Position A, strongest form**：合成數據真值已知、適合除錯與教學
- **乙方的最強論點 Position B, strongest form**：合成分布與臨床差異會讓效能高估，遷移失敗常見
- **關鍵證據 Decisive evidence**：同一演算法在合成與 MIT-BIH 資料庫的偵測率落差
- **對 BME 的含義 Implication**：教學用合成、宣稱用真實，兩者標籤不可混
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。

### 根本分歧 2：閾值分類還是機器學習

- **甲方的最強論點 Position A, strongest form**：規則閾值可解釋、易驗證、監管友善
- **乙方的最強論點 Position B, strongest form**：學習模型抓非線性特徵組合，效能在大數據占優
- **關鍵證據 Decisive evidence**：小樣本時簡單模型常勝；大樣本且分布穩定時學習模型勝
- **對 BME 的含義 Implication**：先建閾值基線，學習模型須打敗基線才值得複雜度
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。

### 根本分歧 3：LF/HF 是否代表交感平衡

- **甲方的最強論點 Position A, strongest form**：LF/HF 曾被廣泛解讀為交感迷走平衡指標
- **乙方的最強論點 Position B, strongest form**：LF 成分混合交感迷走與壓力反射，單一比值過度簡化
- **關鍵證據 Decisive evidence**：藥理阻斷實驗顯示 LF 不隨交感阻斷單調變化
- **對 BME 的含義 Implication**：報告 LF、HF 原值與呼吸條件，不單報比值下結論
- **你的判斷要寫什麼**：不要寫「兩邊都有道理」就停筆；要指出在哪個條件下甲占優、哪個條件下乙占優，並給出可量測的判別指標。

## 10 個深度問題 Ten Deep Questions

先獨立作答、寫下數字與單位，再看後面的詳解。每題都故意要求計算或設計判斷，因為只寫定性敘述無法暴露理解漏洞。

1. 合成 ECG 的 fs=500 Hz、10 秒共多少樣本？奈奎斯特頻率多少，夠刻畫 QRS 嗎？
2. 帶通 0.5–40 Hz 各去掉什麼干擾？為何診斷 ECG 需低至 0.05 Hz？
3. 由 RR 間期計算心率與 RMSSD，給一組數字例。
4. 兩組心率均值差 15 bpm、合併標準差 12，Cohen d 多少？如何詮釋？
5. 每組 30 人、α=0.05、檢力 80% 可偵測的最小 d 約多少？
6. 一室 PK：劑量 50 mg、分布體積 100 L、清除率 10 L/h，峰濃度與半衰期？
7. Emax=25 bpm、EC50=0.2 mg/L、濃度 0.5 mg/L 時心率下降多少？
8. 族群模擬參數變異 ±30% 的預測區間如何計算與判讀？
9. 敏感度 95%、特異度 90%、盛行率 1% 時陽性預測值多少？
10. 綜合圖應含哪四類面板，才能讓讀者自行核查結論？

## 核心方程 Core Equations（連變量定義與數字例）

### 方程 1

$$HR=\frac{60}{\overline{RR}},\quad RMSSD=\sqrt{\frac{1}{N-1}\sum (RR_{i+1}-RR_i)^2}$$

- **變量定義 Variables**：HR 心率 bpm；RR 間期秒；RMSSD 相鄰差均方根
- **數字例 Worked numbers**：RR 均值 0.8 s 得 HR 75 bpm；相鄰差典型 30 ms 得 RMSSD 約 30 ms

### 方程 2

$$d=\frac{\bar{x}_1-\bar{x}_2}{s_{pooled}}$$

- **變量定義 Variables**：d Cohen 效應量；s 合併標準差
- **數字例 Worked numbers**：差 15、s=12 得 d=1.25，屬大效應

### 方程 3

$$C(t)=\frac{Dose}{V}e^{-kt},\quad k=\frac{CL}{V}$$

- **變量定義 Variables**：C 濃度；V 分布體積；CL 清除率；k 消除速率常數
- **數字例 Worked numbers**：50 mg、V=100 L 得 C0=0.5 mg/L；CL=10 得 k=0.1/h，半衰期 6.9 h

### 方程 4

$$E=\frac{E_{max}C}{EC_{50}+C}$$

- **變量定義 Variables**：E 效應；Emax 最大效應；EC50 半效濃度
- **數字例 Worked numbers**：Emax=25、EC50=0.2、C=0.5 得 E=17.9 bpm 下降

## Deep Dive 1–5 深度專題

### Deep Dive 1：合成 ECG 的生成邏輯

**中文講解**：以高斯波疊加 P、QRS、T 並加 RR 抖動與噪聲，正常組規律、心律不整組間期變異大。真值已知是合成數據的教學價值，也是其局限。

**English**：Synthetic ECGs built from Gaussian waves with known RR intervals let students verify detectors against ground truth.

**推導或例題 Derivation / worked example**：fs=500 Hz、10 s 得 5000 樣本；QRS 寬 80 ms 佔 40 樣本，偵測解析度充足。

**真實案例 Real case**：MIT-BIH 心律不整資料庫是真實數據驗證的標準，合成通過後必須在此複測。

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**常見誤解 Common misconception**：讀「合成 ECG 的生成邏輯」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

### Deep Dive 2：濾波參數的生理理由

**中文講解**：高通 0.5 Hz 去基線漂移、低通 40 Hz 去肌電、陷波去工頻。診斷 ST 段需高通低至 0.05 Hz，監測模式可放寬，規格隨用途變。

**English**：Filter corners encode clinical purpose: monitoring tolerates 0.5 hertz high-pass, diagnostic ST analysis needs 0.05 hertz.

**推導或例題 Derivation / worked example**：基線漂移約 0.1–0.3 Hz、肌電 20–200 Hz、工頻 50 Hz，三者頻帶分離使濾波可行。

**真實案例 Real case**：起搏器感測以帶通區分 QRS 與 T 波，參數錯誤造成過感測或漏感測。

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**常見誤解 Common misconception**：讀「濾波參數的生理理由」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

### Deep Dive 3：統計驗證的完整報告

**中文講解**：報均值差、95% 信賴區間、效應量與 p 值四者。只報 p 小於 0.05 無法判斷差異大小與精確度，是原文管線最該補強處。

**English**：Report difference, confidence interval, effect size and p-value together; significance alone says nothing about magnitude.

**推導或例題 Derivation / worked example**：d=1.25、每組 30 人時 t 約 4.8、p 小於 0.001，信賴區間寬度顯示估計精確度。

**真實案例 Real case**：期刊與監管單位現要求效應量與區間，單 p 值報告逐漸不被接受。

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**常見誤解 Common misconception**：讀「統計驗證的完整報告」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

### Deep Dive 4：PK/PD 族群模擬

**中文講解**：個體參數以對數常態分布抽樣 ±30% 變異，模擬 200 人得中位數與 95% 預測區間，顯示同劑量下效應的個體散布。

**English**：Population simulation with parameter variability shows the spread of responses to one dose, guiding dosing margins.

**推導或例題 Derivation / worked example**：EC50 變異使心率下降分布寬約 ±8 bpm，解釋臨床劑量滴定的必要。

**真實案例 Real case**：華法林與多數抗癲癇藥以治療藥物監測處理此變異。

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**常見誤解 Common misconception**：讀「PK/PD 族群模擬」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

### Deep Dive 5：陽性預測值與盛行率

**中文講解**：敏感度特異度是檢驗性質，陽性預測值還取決於盛行率。低盛行率篩檢即使檢驗優秀，陽性多為假陽性。

**English**：Positive predictive value collapses at low prevalence even for accurate tests, shaping screening policy.

**推導或例題 Derivation / worked example**：敏感 95%、特異 90%、盛行 1%：PPV=0.0095/(0.0095+0.099)≈8.8%。

**真實案例 Real case**：穿戴裝置心房顫動警報的假陽性負擔正是此算術的現實版。

**自檢 Self-check**：合上教材，用一句話說出本專題的輸入、輸出與最脆弱的假設；說不出來就重讀推導段，而不是重讀結論句。

**常見誤解 Common misconception**：讀「陽性預測值與盛行率」時最常見的錯誤是把相關當因果、把平均值當每個個體的值、或把模型在理想條件下的數字直接搬到臨床／實驗條件。修正方法是每次引用結論都同時引用條件：溫度、濃度、取樣率、樣本數或材料批次，缺了條件的數字不可比較。另一個誤解是只記方向不記數量級；方向對但差十倍，在工程上等於錯誤。

**延伸研討 Extension**：把本專題與前面五個心智模型對照，指出它主要依賴哪一個模型、又在哪裡修正了該模型。再想一個反例：什麼實驗結果出現時，你會放棄目前解釋？能事先寫出推翻條件，才算真正理解而不是事後合理化。最後把推導中的一個常數改成兩倍或一半，重算結果並判斷結論是否仍然成立——這是敏感度分析的最小版本，也是所有 BME 設計報告都應該做的事。

## Code Lab：完整管線 Python（可執行、含繪圖）

### 執行順序與檢查點

1. 先跑合成與濾波，畫圖確認 QRS 清晰、基線平穩。
2. 再跑特徵與統計，核對 d 與 p 的數量級。
3. 最後跑 PK/PD 與綜合圖，四面板齊全才算完成。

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
- 特徵由真值 beat 位置算出；進階版改以 Pan-Tompkins 偵測並與真值比對敏感度。
- 族群曲線的陰影是 95% 預測區間，不是均值信賴區間，兩者不可混寫。
- 隨機種子固定使結果可重現；換種子重跑，結論方向應不變。

### 預期輸出

- 正常與心律不整組 HR、RMSSD 的 d 與 p，心率組應見大效應。
- 綜合圖四面板：兩段 ECG、心率箱形圖、PK/PD 中位數與預測區間。
- 一段結論：哪個特徵區分力最強、PK/PD 變異對給藥的含義。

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

### 詳解 1

**題目重述 Restatement**：樣本數與奈奎斯特

**步驟 Steps**：

- 500×10=5000 樣本
- 奈奎斯特 250 Hz
- QRS 能量主要在 40 Hz 以下，足夠

**結論 Answer**：5000 樣本，奈奎斯特 250 Hz 足夠。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 2

**題目重述 Restatement**：帶通理由

**步驟 Steps**：

- 高通去基線漂移與呼吸
- 低通去肌電與高頻噪聲
- ST 診斷需 0.05 Hz 高通保低頻形態

**結論 Answer**：0.5–40 監測、0.05–150 診斷。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 3

**題目重述 Restatement**：HR 與 RMSSD

**步驟 Steps**：

- RR 0.8 s 得 75 bpm
- 相鄰差均方根即 RMSSD
- 差典型 30 ms 得約 30 ms

**結論 Answer**：75 bpm、RMSSD 約 30 ms。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 4

**題目重述 Restatement**：Cohen d

**步驟 Steps**：

- 15/12=1.25
- 遠大於 0.8 大效應門檻
- 組間重疊小

**結論 Answer**：d=1.25，大效應。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 5

**題目重述 Restatement**：可偵測效應

**步驟 Steps**：

- 每組 30、雙尾 α 0.05、檢力 0.8
- 最小 d 約 0.74
- 小效應需更大樣本

**結論 Answer**：約 d=0.74。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 6

**題目重述 Restatement**：PK 計算

**步驟 Steps**：

- C0=50/100=0.5 mg/L
- k=10/100=0.1 每小時
- 半衰期 ln2/0.1=6.9 h

**結論 Answer**：峰 0.5 mg/L、半衰期 6.9 小時。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 7

**題目重述 Restatement**：Emax 效應

**步驟 Steps**：

- 25×0.5/(0.2+0.5)
- =12.5/0.7≈17.9
- 達最大效應約 71%

**結論 Answer**：心率下降約 17.9 bpm。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 8

**題目重述 Restatement**：預測區間

**步驟 Steps**：

- 逐時取模擬曲線 2.5 與 97.5 百分位
- 區間含個體變異，非均值不確定性
- 寬度指導劑量安全邊際

**結論 Answer**：以百分位帶呈現個體散布。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 9

**題目重述 Restatement**：陽性預測值

**步驟 Steps**：

- 真陽性 0.95×0.01=0.0095
- 假陽性 0.10×0.99=0.099
- PPV=0.0095/0.1085≈8.8%

**結論 Answer**：約 8.8%，低盛行率主導。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

### 詳解 10

**題目重述 Restatement**：綜合圖面板

**步驟 Steps**：

- 原始與濾波訊號各一
- 特徵分布與效應量
- PK/PD 曲線與區間、結論文字

**結論 Answer**：四面板讓讀者核查全鏈。

**單位與數量級檢查 Unit and magnitude check**：把答案的單位寫全並與題目要求的量對照；再用另一條路徑估算數量級（例如每單位、每分鐘或百分比）交叉核對。兩條路徑差超過兩倍時，先找漏掉的換算或活化／背景扣除，不要急著改結論。考試與實驗報告的扣分多半不是概念錯誤，而是單位、指數或分母定義錯誤，這一步能攔下大部分。

## 綜合複習：把模型、分歧與計算串起來 Synthesis

複習時不要逐節重讀，而要沿著一條因果鏈走：先用五個心智模型預測系統行為，再用三個根本分歧檢查預測依賴哪些有爭議的假設，
然後用十道深度問題的計算把預測變成數字，最後回到 Deep Dive 的真實案例看數字在現實中如何被噪聲、個體差異與量測限制改寫。
能完整走完這條鏈，並且在每一步說出「如果假設錯了，結論會往哪邊偏多少」，就是達到本週標準的證據。

**串連 1（管線思維 Pipeline thinking）**：機制的核心是「前處理、偵測、特徵、分類、驗證串聯，每段輸出可獨立檢查，錯誤不跨段隱藏」。它給出的可核查數字是「Pan-Tompkins 以 5–15 Hz 帶通加微分平方積分，偵測率逾 99% 於標準資料庫」。
在應用上它支撐「穿戴式心律監測、遠距醫療警報系統」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：合成 ECG 過於乾淨，真實偽影會使偵測率下降。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**串連 2（特徵即生理假設 Features as hypotheses）**：機制的核心是「選 HR、RMSSD、LF/HF、QRS 寬度等於宣稱這些量承載診斷資訊，須以統計驗證」。它給出的可核查數字是「正常 RMSSD 約 20–50 ms；LF 0.04–0.15 Hz、HF 0.15–0.4 Hz」。
在應用上它支撐「自主神經功能評估、心衰風險分層」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：HRV 指標受呼吸、姿勢與藥物干擾，非純自主神經讀數。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**串連 3（效應量先於 p 值 Effect size first）**：機制的核心是「p 值隨樣本數縮小，效應量回答差異大不大；兩者並報才完整」。它給出的可核查數字是「d=0.2 小、0.5 中、0.8 大；每組 30 人可偵測 d 約 0.74（80% 檢力）」。
在應用上它支撐「臨床試驗設計、裝置效能宣稱審查」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：效應量門檻是慣例，臨床重要性須另以結局定義。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**串連 4（PK/PD 連結劑量與效應 PK/PD link）**：機制的核心是「一室 PK 給濃度曲線、Emax 給效應曲線，參數變異產生族群預測區間」。它給出的可核查數字是「β 阻斷劑使心率下降約 10–20 bpm，EC50 決定半效濃度」。
在應用上它支撐「個人化給藥、閉環麻醉與血壓控制」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：一室模型忽略分布相與活性代謝物。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

**串連 5（驗證分層 Validation layers）**：機制的核心是「技術驗證（程式正確）、統計驗證（差異真實）、臨床驗證（有用）三層不可跳級」。它給出的可核查數字是「合成數據只完成第一層，臨床宣稱需真實資料與前瞻試驗」。
在應用上它支撐「醫療軟體上市前驗證、演算法審計」。複習時請親手重算一次該數字，並寫下它最脆弱的假設：統計顯著不等於臨床可用，誤報率決定警報疲勞。
若考試或報告換了條件，先判斷假設是否仍成立，再決定公式能不能直接套用；這比背誦結論更重要，也正是區分理解與記憶的地方。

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

## 本週收尾 Checklist

- [ ] 程式可執行且產出 W12_pipeline.png
- [ ] d、p、信賴區間並報
- [ ] 零相位濾波的離線限制已註明
- [ ] 預測區間與信賴區間不混寫
- [ ] 結論含合成數據局限

## References 參考文獻

- Pan 1985 and Tompkins 1985, A real-time QRS detection algorithm, IEEE Transactions on Biomedical Engineering 32, 230-236
- Cohen 1988, Statistical Power Analysis for the Behavioral Sciences, 2nd edition, Lawrence Erlbaum Associates
- Fisher 1925, Statistical Methods for Research Workers, Oliver and Boyd, Edinburgh
- Hodgkin 1952 and Huxley 1952, A quantitative description of membrane current, Journal of Physiology 117, 500-544
- Rangayyan 2015, Biomedical Signal Analysis: A Case-Study Approach, 2nd edition, Wiley-IEEE Press
- Oppenheim 1997 and Schafer 2010, Discrete-Time Signal Processing, 3rd edition, Prentice Hall
- Sheiner 1979, Simultaneous modeling of pharmacokinetics and pharmacodynamics, Clinical Pharmacology and Therapeutics 25, 358-371

