# Week 12 Phase 2 Integration — Self-Quiz as Textbook Chapter（BMED3603）

## 導論：整合不是把三科放在同一頁

第二階段的整合測驗表面上混合了心電圖、心率變異、藥代動力學、臨床試驗與麻醉閉環控制，實際上反覆追問同一個工程判斷：量測是否可信、證據是否足夠、機制是否能支持下一步行動。訊號處理決定我們看見甚麼，統計推論決定我們有權宣稱甚麼，生理建模則把觀察連接到可干預的機制；三者任何一環薄弱，最終結論都會以不同方式失真。本章保留原測驗的十道選擇題、五道簡答與五道是非判斷所涵蓋的正確事實，同時修正個別解釋中的錯誤，並把答案擴展為可遷移的分析框架。

The Phase 2 integration quiz appears to mix electrocardiography, heart-rate variability, pharmacokinetics, clinical trials, and closed-loop anaesthesia, but it repeatedly asks one engineering question: is the measurement trustworthy, is the evidence sufficient, and can a mechanism support the next action? Signal processing determines what we see, statistical inference determines what we are entitled to claim, and physiological modelling connects observations to mechanisms we can intervene upon; weakness in any link distorts the final conclusion in a different way. This chapter preserves the correct facts covered by the original ten multiple-choice questions, five short-answer questions, and five true-or-false items, corrects errors in individual explanations, and expands the answers into a transferable analytical framework.

原測驗總分為四十五分，其中選擇題每題兩分共二十分，簡答每題四分共二十分，是非題每題一分共五分；四十至四十五分為 A，三十二至三十九分為 B，二十四至三十一分為 C，低於二十四分則應在進入下一階段前重溫整個第二階段。分數本身不是學習目標，它只是定位工具：錯在濾波次序、效能分析或貝氏定理，分別指向量測、設計與診斷推理三種不同的補救路徑。把錯題按失效模式分類，比單純重做題目更能暴露整合能力的缺口。

The original quiz totals forty-five points: ten multiple-choice questions at two points each, five short answers at four points each, and five true-or-false items at one point each; forty to forty-five points is an A, thirty-two to thirty-nine a B, twenty-four to thirty-one a C, and below twenty-four indicates that all of Phase 2 should be reviewed before proceeding. The score itself is not the learning objective but a locating device: errors about filtering order, power analysis, or Bayes' theorem point respectively to remediation in measurement, study design, and diagnostic reasoning. Classifying mistakes by failure mode exposes gaps in integration more effectively than merely repeating the questions.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 操作性定義 Operational definition | 常見誤用 Common misuse |
|---|---|---|---|
| 前處理 | Preprocessing | 擷取特徵前去除或抑制已知干擾 | 以為濾波不會改變生理訊號本身 |
| 基線漂移 | Baseline wander | 低頻緩慢偏移，常源於呼吸與電極移動 | 用過高截止頻率扭曲 ST 段 |
| 工頻干擾 | Powerline interference | 電源頻率附近的窄帶干擾 | 只靠陷波而忽略接地與屏蔽 |
| R 波偵測 | R-peak detection | 定位 QRS 複合波以建立 RR 間期序列 | 固定閾值用於所有振幅與導聯 |
| 心率變異 | Heart-rate variability, HRV | RR 間期的時間、頻率或非線性變異 | 把單一指標等同自主神經活動 |
| 均方根連續差 | RMSSD | 相鄰 RR 差平方平均的平方根 | 在心房顫動中誤讀為迷走張力 |
| 功率譜密度 | Power spectral density, PSD | 功率隨頻率的分布 | 忽略窗函數、重疊與非平穩性 |
| 低高頻比 | LF/HF ratio | 0.04–0.15 Hz 與 0.15–0.4 Hz 功率之比 | 稱之為交感迷走平衡的直接量度 |
| 統計檢定力 | Statistical power | 真有效應存在時拒絕虛無假設的機率 | 事後以觀察效應反推所謂效能 |
| 效應量 | Effect size | 效應大小的標準化或臨床單位量度 | 只報告 p 值而不報告幅度 |
| 信賴區間 | Confidence interval | 與數據及模型相容的參數值範圍 | 說成真值有 95% 機率在此區間 |
| 均方根誤差 | Root mean square error, RMSE | 殘差平方平均的平方根 | 不考慮參數數目便比較複雜模型 |
| 巢狀模型 | Nested models | 簡化模型是完整模型的參數限制 | 對非巢狀模型直接套用同一 F 檢定 |
| 單室模型 | One-compartment model | 藥物在單一均勻分布空間中消除 | 忽略早期快速分布相 |
| 雙室模型 | Two-compartment model | 中央室與周邊室交換並由中央室消除 | 以為多一室必然更接近真理 |
| 分布相 | Distribution phase | 血漿濃度因組織分布而快速下降的階段 | 把它誤認為藥物已被消除 |
| 終末消除相 | Terminal elimination phase | 分布近平衡後較慢的濃度下降 | 用早期斜率估計終末半衰期 |
| 陽性預測值 | Positive predictive value, PPV | 陽性者中真正患病的比例 | 把敏感度當成 PPV |
| 敏感度與特異度 | Sensitivity and specificity | 病者陽性率與非病者陰性率 | 忽略盛行率對臨床含義的影響 |
| 多重比較 | Multiple comparisons | 同一研究進行多個檢定而膨脹錯誤率 | 只挑顯著頻率格報告 |
| 假發現率 | False discovery rate, FDR | 被宣稱發現中錯誤發現的期望比例 | 以為 FDR 消除所有假陽性 |
| 機制模型 | Mechanistic model | 參數對應已知生理或物理過程 | 以為機制標籤保證參數可識別 |
| 霍奇金—赫胥黎模型 | Hodgkin–Huxley model | 以離子電導與門控變量描述動作電位 | 把突現行為還原為單一通道 |
| 藥代／藥效模型 | PK/PD model | 連接劑量、濃度與效應的時間模型 | 忽略效應室延遲與個體差異 |
| 閉環控制 | Closed-loop control | 以即時量測回饋調整輸入 | 只調控制器而忽略感測與致動延遲 |
| 系統性偏差 | Systematic bias | 設計選擇使估計持續偏向一側 | 以增加樣本量企圖消除偏差 |
| 奈奎斯特頻率 | Nyquist frequency | 取樣率一半，決定可表示的最高頻率 | 以為更快取樣必然改善所有估計 |
| 卷積定理 | Convolution theorem | 時域卷積對應頻域乘積 | 忽略邊界與循環卷積條件 |

上表刻意把每個術語綁定到一個可檢查的操作與一個典型誤用，因為整合題的難點通常不在背誦定義，而在判斷某個工具的適用邊界。例如 LF/HF 的計算位置是頻域並不困難，困難的是承認它並非交感與副交感活動的乾淨分離；同樣，雙室模型能描述雙相曲線，也不自動證明多出的參數能被現有採樣設計識別。定義、條件與失效方式必須一起學習。

The table deliberately binds every term to a checkable operation and a characteristic misuse, because the difficulty of integration questions usually lies not in reciting definitions but in judging a tool's boundary of applicability. Computing LF/HF in the frequency domain is easy; the harder step is acknowledging that it is not a clean separation of sympathetic and parasympathetic activity. Likewise, a two-compartment model's ability to describe a biphasic curve does not automatically prove that its extra parameters are identifiable under the available sampling design. Definitions, conditions, and failure modes must be learned together.

## 五個核心心智模型 Five Core Mental Models

### 心智模型一：先保護量測，再談推論

完整心電分析的合理次序是濾波、偵測波峰、擷取特徵、最後統計分析；更完整地說，應先記錄原始訊號與擷取條件，再進行前處理、品質控制、特徵擷取與推論。原始心電圖含基線漂移、工頻干擾與肌電雜訊，若在清理前擷取振幅、間期或頻譜特徵，雜訊便被寫入數據表，之後再精密的檢定也只是在精確地分析污染。次序之所以重要，是因為許多處理不可逆：過度高通濾波扭曲低頻形態後，無法由特徵表還原原始 ST 段。

The defensible order for a complete ECG analysis is filtering, peak detection, feature extraction, and finally statistical analysis; more completely, one records the raw signal and acquisition conditions before preprocessing, quality control, feature extraction, and inference. Raw ECG contains baseline wander, powerline interference, and electromyographic noise, so extracting amplitude, interval, or spectral features before cleaning writes noise into the data table, after which even a sophisticated test merely analyses contamination precisely. Order matters because much processing is irreversible: once aggressive high-pass filtering distorts low-frequency morphology, the original ST segment cannot be recovered from a feature table.

保護量測不等于任意濾波。原題把心房顫動偵測描述為低通加波峰偵測加 HRV，簡答與選項說明則提到 0.5–40 Hz 帶通；實務上截止頻率取決於任務，節律偵測可容忍較窄頻帶，形態診斷則需要保留更寬頻率與線性相位或零相位處理。正確心智模型不是背誦一組神奇數字，而是先問要保留哪個生理現象、要抑制哪個干擾、處理會對目標特徵造成甚麼可量化的扭曲。

Protecting measurement does not mean filtering arbitrarily. The original item describes atrial fibrillation detection as low-pass filtering plus peak detection plus HRV, while its explanation mentions a 0.5–40 Hz bandpass; in practice cut-offs depend on the task, because rhythm detection tolerates a narrower band whereas morphology diagnosis requires preserving broader frequencies with linear-phase or zero-phase processing. The correct mental model is not memorising magic numbers but asking which physiological phenomenon must be preserved, which interference must be suppressed, and what quantifiable distortion processing will impose on the target feature.

```mermaid
flowchart LR
    A[原始訊號與擷取條件<br/>Raw signal and acquisition] --> B[品質檢查<br/>Quality control]
    B --> C[任務導向濾波<br/>Task-directed filtering]
    C --> D[R 波偵測<br/>R-peak detection]
    D --> E[RR 與形態特徵<br/>RR and morphology features]
    E --> F[統計推論或分類<br/>Inference or classification]
    B -.不合格片段標記.-> G[排除或敏感度分析<br/>Exclude or sensitivity analysis]
    G --> F
```

### 心智模型二：設計先於數據，效能先於顯著

臨床試驗樣本量最直接使用的第二階段概念是統計檢定力分析，而非傅立葉變換、IIR 濾波器設計或霍奇金—赫胥黎模型。研究者先指定臨床上有意義的效應、變異、顯著水準與期望檢定力，通常以 α=0.05、檢定力 80% 為起點，再反推出所需樣本量；這些慣例不是自然律，嚴重副作用、稀有疾病或昂貴介入都可能要求不同取捨。設計階段的價值在於迫使團隊在看見結果前承諾甚麼差異值得偵測。

The Phase 2 concept most directly used to design a clinical trial's sample size is statistical power analysis, not the Fourier transform, IIR filter design, or the Hodgkin–Huxley model. Investigators first specify a clinically meaningful effect, variability, significance level, and desired power, commonly starting from α=0.05 and 80% power, then solve for the required sample size; these conventions are not laws of nature, and serious adverse effects, rare diseases, or expensive interventions may demand different trade-offs. The value of the design stage is that it forces the team to commit, before seeing results, to what difference is worth detecting.

檢定力分析也揭示為何 p 值不能單獨承載結論。樣本極大時，0.1 mmHg 的血壓差也可能高度顯著；樣本極小時，臨床上重要的 10 mmHg 差異也可能不顯著。前者是精確地量到微不足道的效應，後者是證據不足而非證明無效。效應量回答有多大，信賴區間回答估計有多精確、哪些值仍與數據相容，p 值只在虛無模型與檢定程序下衡量數據的極端程度。

Power analysis also reveals why a p-value cannot carry a conclusion alone. With a very large sample, a 0.1 mmHg blood-pressure difference can be highly significant; with a very small sample, a clinically important 10 mmHg difference may not be. The former precisely measures a negligible effect, whereas the latter is insufficient evidence rather than proof of no effect. Effect size answers how large, the confidence interval answers how precise the estimate is and which values remain compatible with the data, and the p-value only measures extremeness of the data under the null model and testing procedure.

$$n_{\text{per group}} \approx \frac{2\left(z_{1-\alpha/2}+z_{1-\beta}\right)^2\sigma^2}{\Delta^2}$$

上式是兩組連續結果、等變異與常態近似下的常用樣本量公式，其中 Δ 是希望偵測的平均差，σ 是組內標準差，1−β 是檢定力。它最重要的訊息是平方關係：目標效應減半，所需樣本量約變為四倍；變異加倍亦然。因此改善量測品質、利用配對設計或調整基線，有時比盲目招募更多受試者更有效，也更合乎倫理。

The equation above is the usual sample-size formula for two groups with a continuous outcome, equal variance, and a normal approximation, where Δ is the mean difference to detect, σ is the within-group standard deviation, and 1−β is power. Its most important message is the squared relationship: halving the target effect roughly quadruples the required sample size, as does doubling variability. Improving measurement quality, using a paired design, or adjusting for baseline can therefore be more effective, and more ethical, than blindly recruiting more participants.

### 心智模型三：複雜度必須付費

藥代動力學例子中，單室模型 RMSE 為 2.1 mg/L，加入第二室後降至 1.5 mg/L；正確問題不是新模型是否擬合得更好，因為增加參數幾乎總能改善樣本內擬合，而是改善是否大到足以支付額外參數與不確定性的代價。對巢狀模型且誤差假設合適時，可用比較殘差平方和的 F 檢定；亦可使用資訊準則、交叉驗證與參數可識別性分析作互補。配對 t 檢定比較兩組配對量測，卡方與一般 ANOVA 並非此處的直接工具。

In the pharmacokinetic example, a one-compartment model has RMSE 2.1 mg/L and adding a second compartment reduces it to 1.5 mg/L; the right question is not whether the new model fits better, because extra parameters almost always improve in-sample fit, but whether the improvement is large enough to pay for the added parameters and uncertainty. For nested models under suitable error assumptions, an F-test comparing residual sums of squares is appropriate, complemented by information criteria, cross-validation, and parameter-identifiability analysis. A paired t-test compares paired measurements, and chi-square or generic ANOVA is not the direct tool here.

$$F=\frac{(RSS_{\text{reduced}}-RSS_{\text{full}})/(df_{\text{reduced}}-df_{\text{full}})}{RSS_{\text{full}}/df_{\text{full}}}$$

雙室模型的主要生理優勢，是把中央室的快速平衡與周邊組織的較慢交換分開，因而能描述早期分布相與後期終末消除相，而不是數學更簡單、參數更少或保證 R² 更高。可是若採樣錯過早期分布、後期濃度低於定量下限，或個體間變異未被建模，雙室參數可能高度相關而無法穩定估計。模型選擇因此同時是生理問題、統計問題與採樣設計問題。

The principal physiological advantage of a two-compartment model is separating rapid equilibration in the central compartment from slower exchange with peripheral tissues, thereby describing an early distribution phase and a later terminal elimination phase, rather than simpler mathematics, fewer parameters, or a guaranteed higher R². Yet if sampling misses early distribution, late concentrations fall below the quantification limit, or between-subject variability is unmodelled, two-compartment parameters may be highly correlated and unstably estimated. Model selection is therefore simultaneously a physiological, statistical, and sampling-design problem.

```mermaid
flowchart TD
    A[觀察濃度—時間曲線<br/>Observed concentration-time curve] --> B{單相還是雙相下降?<br/>Mono- or biphasic decline?}
    B -->|單相且殘差無結構| C[單室模型<br/>One-compartment model]
    B -->|早期陡降後期緩降| D[雙室候選模型<br/>Two-compartment candidate]
    D --> E{參數可識別且改善顯著?<br/>Identifiable and significant?}
    E -->|是| F[採用並報告不確定性<br/>Adopt and report uncertainty]
    E -->|否| G[保留簡化模型或改善採樣<br/>Simplify or improve sampling]
    C --> H[以殘差與預測檢查驗證<br/>Residual and predictive checks]
    F --> H
    G --> H
```

### 心智模型四：盛行率改變證據的含義

敏感度 95%、特異度 90%、盛行率 5% 時，陽性預測值約為 33%，不是 95% 也不是 90%。直觀算法是想像一千人：五十名病者中約四十七點五人真陽性，九百五十名非病者中九十五人假陽性，陽性總數約一百四十二點五，真陽性只佔三分之一。原題選項寫約 32%，解析計算約 33.3%，差異只是近似；關鍵結論是低盛行率下即使好檢測也會產生大量假陽性。

With sensitivity 95%, specificity 90%, and prevalence 5%, the positive predictive value is about 33%, neither 95% nor 90%. Intuitively, among one thousand people, about 47.5 of fifty diseased people are true positives while ninety-five of nine hundred fifty non-diseased people are false positives, so true positives are only one third of roughly 142.5 positives. The original option says about 32% while its worked calculation gives about 33.3%, a mere rounding difference; the key conclusion is that even a good test generates many false positives at low prevalence.

$$PPV=\frac{Se\cdot Prev}{Se\cdot Prev+(1-Sp)(1-Prev)}=\frac{0.95\times0.05}{0.95\times0.05+0.10\times0.95}\approx0.333$$

貝氏心智模型也糾正 p 值誤讀。心率下降 15±3 bpm（平均±SEM）、p=0.001，正確解讀是若真無效應且模型假設成立，觀察到至少同樣極端數據的機率為 0.1%；它不是治療無效的機率為 0.1%，也不保證每名患者都下降 15 bpm。SEM 描述平均估計的精確度而非個體反應的散布，效應量則須另行以臨床單位或標準化指標報告。

The Bayesian mental model also corrects misreadings of p-values. For a heart-rate decrease of 15±3 bpm (mean±SEM) with p=0.001, the correct reading is that if there were truly no effect and the model assumptions held, data at least this extreme would occur with probability 0.1%; it is not a 0.1% probability that treatment is ineffective, nor a guarantee that every patient falls by 15 bpm. The SEM describes precision of the mean estimate rather than spread of individual responses, and effect size must be reported separately in clinical or standardised units.

```mermaid
flowchart LR
    A[1000 人<br/>1000 people] --> B[50 名病者<br/>50 diseased]
    A --> C[950 名非病者<br/>950 non-diseased]
    B --> D[47.5 真陽性<br/>47.5 true positives]
    B --> E[2.5 假陰性<br/>2.5 false negatives]
    C --> F[95 假陽性<br/>95 false positives]
    C --> G[855 真陰性<br/>855 true negatives]
    D --> H[陽性共 142.5<br/>142.5 positives]
    F --> H
    H --> I[PPV 約 33.3%<br/>PPV about 33.3%]
```

### 心智模型五：機制使外推有紀律，數據使機制誠實

訊號處理與生理建模的匯合，典型例子是先濾除基線漂移，再把清理後訊號送入常微分方程模型；單獨用 FFT 描述心電頻率，或單獨用 ODE 預測血壓，都只展示單一領域。整合的本質是介面：感測與前處理的誤差會成為模型輸入誤差，模型殘差又能反過來暴露感測偽影或遺漏機制。設計系統時必須同時規格化介面的單位、取樣、延遲、不確定性與失效行為。

A canonical convergence of signal processing and physiological modelling is removing baseline wander before feeding the cleaned signal into an ordinary-differential-equation model; using FFT alone to describe ECG frequencies, or an ODE alone to predict blood pressure, displays only one domain. Integration lives at the interface: sensing and preprocessing errors become model-input errors, while model residuals can in turn expose sensing artefacts or missing mechanisms. System design must therefore specify the interface's units, sampling, latency, uncertainty, and failure behaviour together.

霍奇金—赫胥黎模型說明機制模型的價值：動作電位不是任一離子通道的直接輸出，而是鈉、鉀電導、漏電流、膜電容與門控動力學交互作用的突現結果。參數如最大電導與反轉電位有生物物理含義，因此模型可預測通道阻斷、突變或新干預下的行為；純統計模型可能準確分類已觀察狀態，卻未必能回答改變機制後會發生甚麼。反之，機制模型若未用數據校準與驗證，也只是披著生理詞彙的猜測。

The Hodgkin–Huxley model illustrates the value of mechanistic modelling: the action potential is not the direct output of any single ion channel but an emergent result of interacting sodium and potassium conductances, leak current, membrane capacitance, and gating dynamics. Parameters such as maximal conductance and reversal potential carry biophysical meaning, so the model can predict behaviour under channel blockade, mutation, or a novel intervention; a purely statistical model may classify observed states accurately yet fail to answer what happens when the mechanism is changed. Conversely, a mechanistic model not calibrated and validated against data is merely a guess dressed in physiological vocabulary.

$$C_m\frac{dV}{dt}=I_{\text{ext}}-\bar{g}_{Na}m^3h(V-E_{Na})-\bar{g}_{K}n^4(V-E_K)-g_L(V-E_L)$$

上式把膜電壓變化寫成電容電流與離子電流的平衡，m、h、n 是隨電壓與時間演化的門控變量。它與線性迴歸同為模型，卻服務不同目的：迴歸擅長估計關聯與在相似分布內預測，霍奇金—赫胥黎模型擅長解釋機制與在干預下外推。成熟的生物醫學工程不是在兩者之間選邊，而是讓統計證據約束機制參數，再讓機制結構指出下一個最有資訊的實驗。

The equation writes membrane-voltage change as a balance of capacitive and ionic currents, with m, h, and n as gating variables evolving with voltage and time. It and linear regression are both models but serve different purposes: regression excels at estimating associations and predicting within a similar distribution, whereas the Hodgkin–Huxley model excels at explaining mechanism and extrapolating under intervention. Mature biomedical engineering does not choose sides between them; it lets statistical evidence constrain mechanistic parameters and lets mechanistic structure identify the next most informative experiment.

```mermaid
stateDiagram-v2
    [*] --> Resting: 靜息 Resting
    Resting --> Depolarising: 鈉電導上升 Na conductance rises
    Depolarising --> Repolarising: 鈉失活與鉀外流 Na inactivation, K efflux
    Repolarising --> Refractory: 門控恢復中 Gating recovery
    Refractory --> Resting: 回到靜息 Return to rest
    Resting --> Resting: 次閾值刺激 Subthreshold stimulus
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：標準化管線還是個體化處理？

支持標準化的一方最強論證是可重現性與公平比較：所有記錄使用同一濾波截止、同一 R 波偵測規則與同一特徵定義，組間差異才不會被分析者自由度製造，監管審查與多中心研究也更容易驗證。原題指出不加校準地對所有記錄套用同一濾波截止最可能引入系統性偏差，這並不否定標準化，而是警告標準參數若與不同受試者的基線漂移、振幅或導聯特性不匹配，偏差會以相同方向重複出現，增加樣本量也無法消除。

The strongest argument for standardisation is reproducibility and fair comparison: applying the same filter cut-offs, R-peak rules, and feature definitions to every recording prevents analyst degrees of freedom from manufacturing group differences and eases regulatory review and multicentre validation. The original item identifies applying the same filter cut-off to all recordings without calibration as the step most likely to introduce systematic bias; this does not refute standardisation but warns that standard parameters mismatched to subjects' baseline wander, amplitude, or lead characteristics produce bias in the same direction repeatedly, which larger samples cannot remove.

支持個體化的一方最強論證是生理與量測條件本來就異質：固定閾值可能漏檢低振幅 QRS，自適應閾值、逐記錄品質指標與受試者特異校準能減少漏檢與偽陽性。可是個體化若沒有預先規格與盲法，便會把研究者的期望寫入處理，產生另一種偏差。務實折衷是標準化決策規則而非僵化數值：預先定義品質門檻、自適應算法、排除準則與敏感度分析，並完整保存原始數據與處理日誌。

The strongest argument for individualisation is that physiology and measurement conditions are genuinely heterogeneous: a fixed threshold may miss low-amplitude QRS complexes, whereas adaptive thresholds, per-recording quality indices, and subject-specific calibration can reduce missed beats and false positives. Yet individualisation without pre-specification and blinding writes investigator expectations into processing and creates another bias. The pragmatic compromise is standardising decision rules rather than rigid numbers: predefine quality thresholds, adaptive algorithms, exclusion criteria, and sensitivity analyses, and preserve raw data with a complete processing log.

### 根本分歧二：顯著性門檻還是估計與決策？

門檻派最強論證是臨床與監管決策最終需要行動邊界，預先指定的 α、主要終點與多重性控制能限制事後挑選，並使錯誤率可被審計。沒有門檻，研究者容易把任何方向的趨勢都講成發現，文獻也會被選擇性報告污染。p 小於 0.05 作為篩選約定並非毫無價值，問題在於把它當成真理開關。

The strongest argument for thresholds is that clinical and regulatory decisions ultimately require action boundaries, and pre-specified α, primary endpoints, and multiplicity control limit post hoc selection while making error rates auditable. Without thresholds, investigators can narrate trends in any direction as discoveries and selective reporting contaminates the literature. The p less than 0.05 convention is not worthless as a screening rule; the problem is treating it as a truth switch.

估計派最強論證是患者關心效應有多大、利害如何權衡與不確定性多寬，而不是檢定統計量是否跨過任意線。兩項研究同為 p=0.001，一項血壓下降 15±3 mmHg，另一項下降 5±1 mmHg，臨床含義可能完全不同；原簡答以約 9–21 與 3–7 mmHg 的信賴區間說明前者整體具臨床意義、後者僅屬邊緣。最佳實務是同時報告效應量、信賴區間、絕對風險與預設門檻下的決策後果。

The strongest argument for estimation is that patients care how large an effect is, how benefits and harms trade off, and how wide uncertainty remains, not whether a test statistic crosses an arbitrary line. Two studies can both yield p=0.001, one lowering blood pressure by 15±3 mmHg and another by 5±1 mmHg, with entirely different clinical meanings; the original short answer uses confidence intervals of roughly 9–21 and 3–7 mmHg to show the former is wholly clinically meaningful while the latter is borderline. Best practice reports effect size, confidence interval, absolute risk, and decision consequences under pre-set thresholds together.

### 根本分歧三：黑箱預測還是白箱機制？

黑箱派最強論證是臨床任務常以預測準確度為目標，豐富數據下統計或機器學習模型能捕捉研究者尚未形式化的非線性交互作用，且部署與更新較快。例如以 RR 不規則性分類心房顫動，不必先完整解出心房電生理。只要驗證設計嚴謹、校準良好並監測分布漂移，黑箱可以是安全而有用的工具。

The strongest black-box argument is that many clinical tasks target predictive accuracy, and with rich data statistical or machine-learning models can capture nonlinear interactions investigators have not yet formalised, while deploying and updating faster. Classifying atrial fibrillation from RR irregularity, for instance, does not require first solving atrial electrophysiology completely. With rigorous validation, good calibration, and monitoring for distribution shift, a black box can be a safe and useful tool.

白箱派最強論證是干預與外推需要因果結構：新藥、新劑量、新族群或感測器改變時，僅靠歷史相關性的模型可能在最需要可靠性的時刻失效。機制模型能指出哪個參數應被量測、哪種副作用在生理上合理、哪個實驗最能區分競爭假說。折衷是混合建模：以機制方程提供結構與約束，以統計層處理個體差異與量測誤差，再以外部數據驗證兩者。

The strongest white-box argument is that intervention and extrapolation require causal structure: under a new drug, dose, population, or sensor, a model relying only on historical correlations may fail exactly when reliability matters most. Mechanistic models identify which parameter should be measured, which adverse effect is physiologically plausible, and which experiment best discriminates competing hypotheses. The compromise is hybrid modelling: mechanistic equations supply structure and constraints, a statistical layer handles individual differences and measurement error, and external data validate both.

## 十道深度問題 Ten Deep Questions

1. **深度問題一**：若濾波截止頻率由 0.5 Hz 提高至 5 Hz，R 波偵測、心率變異與 ST 段形態分別會受到甚麼影響，應如何以實驗量化扭曲？
   **Deep Question 1**: If a high-pass cut-off rises from 0.5 Hz to 5 Hz, how are R-peak detection, heart-rate variability, and ST-segment morphology each affected, and how should distortion be quantified experimentally?
2. **深度問題二**：為何心房顫動的 RR 間期高度不規則通常使 RMSSD 升高，而非如原解析所寫的降低，這對把 RMSSD 解讀為迷走指標有何含義？
   **Deep Question 2**: Why does the highly irregular RR sequence in atrial fibrillation usually raise RMSSD rather than lower it as the original explanation stated, and what does this imply for interpreting RMSSD as a vagal index?
3. **深度問題三**：LF/HF 由功率譜密度積分而得，但為何計算正確仍不足以證明它量度交感迷走平衡？
   **Deep Question 3**: LF/HF is obtained by integrating power spectral density, so why does correct computation still not prove that it measures sympathovagal balance?
4. **深度問題四**：雙室模型把 RMSE 由 2.1 降至 1.5 mg/L 時，還需要哪些資訊才能完成 F 檢定並判斷參數可識別性？
   **Deep Question 4**: When a two-compartment model reduces RMSE from 2.1 to 1.5 mg/L, what further information is needed to complete an F-test and judge parameter identifiability?
5. **深度問題五**：一項研究 p=0.001 但效應微小，另一項 p=0.08 但信賴區間包含重要效益，臨床團隊應如何分別決策？
   **Deep Question 5**: How should a clinical team decide differently for a study with p=0.001 but a tiny effect versus one with p=0.08 whose confidence interval includes important benefit?
6. **深度問題六**：敏感度與特異度不變時，盛行率由 5% 升至 40% 會如何改變 PPV 與篩檢策略？
   **Deep Question 6**: With sensitivity and specificity fixed, how does raising prevalence from 5% to 40% change PPV and screening strategy?
7. **深度問題七**：五十名受試者的腦電圖在一百個頻率格逐一做 t 檢定時，為何觀察到六個顯著格並不令人驚訝，Bonferroni、FDR 與群集校正各控制甚麼？
   **Deep Question 7**: When EEG from fifty participants is t-tested at one hundred frequency bins, why are six significant bins unsurprising, and what do Bonferroni, FDR, and cluster correction each control?
8. **深度問題八**：霍奇金—赫胥黎模型能預測鈉通道阻斷的後果，線性迴歸卻未必，兩者的外推邊界應如何向臨床使用者說明？
   **Deep Question 8**: The Hodgkin–Huxley model can predict consequences of sodium-channel blockade while linear regression may not; how should their extrapolation boundaries be explained to clinical users?
9. **深度問題九**：閉環麻醉中感測延遲一百至五百毫秒、效應室平衡約一至兩分鐘，控制器增益過高會造成甚麼振盪與安全問題？
   **Deep Question 9**: In closed-loop anaesthesia with sensing delays of one hundred to five hundred milliseconds and effect-site equilibration of roughly one to two minutes, what oscillation and safety problems follow from excessive controller gain?
10. **深度問題十**：為何提高 ADC 取樣率超越奈奎斯特需求後，未必改善藥代／藥效參數估計，真正決定資訊量的是甚麼？
    **Deep Question 10**: Why does raising ADC sampling rate beyond Nyquist requirements not necessarily improve PK/PD parameter estimates, and what truly determines information content?

## 五個 Deep Dives 深度探討

### Deep Dive 1：心房顫動偵測與 HRV 的正確讀法

心房顫動偵測的合理組合是帶通濾波、R 波偵測、RR 間期變異分析與節律分類；FFT 加迴歸未必捕捉逐搏時序不規則，ODE 加藥代模型亦非此任務的直接工具。原解析說心房顫動呈現「非常低的 HRV」，這是需要修正的錯誤：心房顫動的特徵是 RR 間期不規則地不等，連續差往往較大，因此 RMSSD 等變異指標通常升高而非降低。真正的診斷訊號是不規則性本身及其模式，不是變異量單調下降。

A defensible atrial fibrillation pipeline combines bandpass filtering, R-peak detection, RR-interval variability analysis, and rhythm classification; FFT plus regression may miss beat-to-beat timing irregularity, and an ODE plus PK model is not the direct tool for this task. The original explanation's claim that atrial fibrillation shows very low HRV is an error requiring correction: its hallmark is irregularly irregular RR intervals with often large successive differences, so variability indices such as RMSSD usually rise rather than fall. The diagnostic signal is irregularity itself and its pattern, not a monotonic decrease in variability.

這項修正具有臨床後果。若演算法把低 RMSSD 當作心房顫動證據，它會系統性漏檢典型病例；若把高 RMSSD 無條件解讀為迷走張力強，又會把病理不規則誤認為健康自主調節。特徵必須在節律脈絡中解讀，並以異位搏動、漏檢、偽影與起搏節律作排除或分層。分類器驗證亦應報告敏感度、特異度、盛行率下的預測值與不同亞群表現，而非只報整體準確率。

This correction has clinical consequences. An algorithm treating low RMSSD as evidence of atrial fibrillation would systematically miss typical cases, while reading high RMSSD unconditionally as strong vagal tone would mistake pathological irregularity for healthy autonomic regulation. Features must be interpreted in rhythm context, with ectopic beats, missed detections, artefacts, and paced rhythms excluded or stratified. Classifier validation should also report sensitivity, specificity, predictive values at relevant prevalence, and subgroup performance rather than overall accuracy alone.

$$RMSSD=\sqrt{\frac{1}{N-1}\sum_{i=1}^{N-1}(RR_{i+1}-RR_i)^2}$$

LF/HF 則屬頻域 HRV：先以 Welch 法或 FFT 估計 RR 序列的功率譜密度，再積分 LF 0.04–0.15 Hz 與 HF 0.15–0.4 Hz 功率並取比值。原題把 LF 聯繫交感、HF 聯繫副交感或迷走，並稱比值為交感迷走平衡指標；教學上可保留頻帶定義，但必須加上限定，LF 同時受迷走、交感、呼吸與血壓反射影響，HF 亦受呼吸速率與潮氣量影響。頻帶是量測約定，不是神經活動的純化分離。

LF/HF, by contrast, is frequency-domain HRV: the RR sequence's power spectral density is estimated by Welch's method or FFT, LF power at 0.04–0.15 Hz and HF power at 0.15–0.4 Hz are integrated, and their ratio is taken. The original item links LF to sympathetic activity, HF to parasympathetic or vagal activity, and calls the ratio an index of sympathovagal balance; the band definitions may be retained for teaching, but with the qualification that LF is influenced by vagal, sympathetic, respiratory, and baroreflex factors, while HF also depends on respiratory rate and tidal volume. Bands are measurement conventions, not purified separations of neural activity.

```mermaid
flowchart TD
    A[帶通濾波心電圖<br/>Bandpass-filtered ECG] --> B[R 波偵測<br/>R-peak detection]
    B --> C{逐搏品質合格?<br/>Beat quality acceptable?}
    C -->|否| D[標記異位搏動與偽影<br/>Flag ectopy and artefact]
    C -->|是| E[RR 間期序列<br/>RR interval series]
    D --> E
    E --> F[RMSSD 與不規則性特徵<br/>RMSSD and irregularity features]
    E --> G[PSD 與 LF/HF<br/>PSD and LF/HF]
    F --> H[節律分類與不確定性<br/>Rhythm classification with uncertainty]
    G --> H
```

### Deep Dive 2：血壓研究的三域整合管線

新降壓藥研究若要同時使用三個領域，訊號處理先擷取連續或袖帶血壓波形，去除偽影，偵測收縮峰，擷取收縮壓、舒張壓、平均動脈壓與心率，並可計算血壓變異頻譜。原簡答建議 0.5–30 Hz 帶通作為例子，但實際頻帶須配合感測器與波形形態驗證，不能把教學數字當成普遍處方。量測協議還應規格化姿勢、休息時間、袖帶尺寸、重複量測與盲法。

For a new antihypertensive study using all three domains, signal processing first acquires continuous or cuff-based blood-pressure waveforms, removes artefacts, detects systolic peaks, extracts systolic, diastolic, and mean arterial pressure with heart rate, and may compute blood-pressure-variability spectra. The original short answer suggests a 0.5–30 Hz bandpass as an example, but the actual band must be validated for the sensor and waveform morphology rather than treating a teaching number as a universal prescription. The measurement protocol should also specify posture, rest period, cuff size, repeated measurements, and blinding.

統計層報告治療前後平均與標準差，以配對 t 檢定或在分布不合適時以 Wilcoxon 等方法檢驗變化，同時給出 Cohen's d、平均變化的信賴區間與事前檢定力。生理建模層則以一室口服吸收模型描述吸收速率、消除速率與分布容積，再把濃度連接到心率或血管阻力效應，預測給藥間隔、達穩態時間與最低有效劑量。敏感度分析例如消除速率變化正負百分之二十，能顯示結論對參數不確定性的脆弱程度。

The statistical layer reports pre- and post-treatment means with standard deviations, tests change by paired t-test or Wilcoxon-type methods when distributional assumptions fail, and gives Cohen's d, a confidence interval for mean change, and a priori power. The physiological layer describes absorption rate, elimination rate, and distribution volume with a one-compartment oral model, links concentration to heart-rate or vascular-resistance effects, and predicts dosing interval, time to steady state, and minimum effective dose. Sensitivity analysis, such as varying elimination rate by plus or minus twenty percent, shows how fragile conclusions are to parameter uncertainty.

三域整合提供的不是三份互不相干的報告，而是一條證據鏈：訊號品質支持特徵可信，統計推論量化群體效應與不確定性，藥代／藥效模型解釋時間過程並支持劑量決策。若血壓下降只在某個濾波設定下出現，或模型預測的濃度峰與效應峰嚴重錯位，整合管線應觸發調查而非掩蓋矛盾。矛盾往往是最有價值的發現，因為它指出偽影、依從性、代謝差異或遺漏機制。

Three-domain integration yields not three disconnected reports but an evidence chain: signal quality supports feature credibility, statistical inference quantifies group effect and uncertainty, and the PK/PD model explains the time course and supports dosing decisions. If blood pressure falls only under one filter setting, or predicted concentration and effect peaks are badly misaligned, the integrated pipeline should trigger investigation rather than conceal the contradiction. Contradictions are often the most valuable finding because they point to artefact, adherence, metabolic differences, or a missing mechanism.

```mermaid
sequenceDiagram
    participant S as 感測 Sensor
    participant P as 處理 Processing
    participant T as 統計 Statistics
    participant M as 模型 Model
    participant C as 臨床決策 Clinical decision
    S->>P: 血壓波形 BP waveform
    P->>T: 收縮壓與品質指標 SBP and quality
    P->>M: 時間序列特徵 Time-series features
    T->>C: 效應量與信賴區間 Effect and CI
    M->>C: 劑量與時間預測 Dose-time prediction
    C-->>S: 調整量測或給藥 Adjust measurement or dosing
```

### Deep Dive 3：多重比較與腦電頻譜

五十名患者認知任務腦電圖若在一百個頻率格逐一比較組間頻譜功率，每格 α=0.05，虛無假設全真時期望假陽性數為一百乘以 0.05，即五個；觀察到六至七個顯著格，完全可能主要由機會造成。更精確地說，至少一個假陽性的家族錯誤率在獨立假設下約為一減 0.95 的一百次方，接近百分之九十九點四。相鄰頻率格通常相關，獨立計算只是近似，但結論方向不變：逐格宣稱發現會嚴重膨脹錯誤。

If EEG spectral power from fifty patients during a cognitive task is compared between groups at one hundred frequency bins with α=0.05 per bin, the expected number of false positives when all null hypotheses are true is one hundred times 0.05, namely five; observing six or seven significant bins could readily be mostly chance. More precisely, under independence the family-wise error rate of at least one false positive is about one minus 0.95 to the hundredth power, near 99.4%. Adjacent bins are usually correlated so independence is approximate, but the direction is unchanged: declaring discoveries bin by bin severely inflates error.

Bonferroni 校正把每格門檻降至 0.05 除以一百，即 0.0005，控制家族錯誤率但可能過於保守；Benjamini–Hochberg 假發現率程序控制被宣稱發現中錯誤比例的期望，通常檢定力較高。腦電研究亦可用時間—頻率群集校正、預先指定 alpha、beta、gamma 等感興趣頻帶，或以置換檢定建立符合數據相關結構的虛無分布。最佳實務是在看結果前預先註冊主要頻帶、時間窗、電極與校正方法。

Bonferroni correction lowers each bin's threshold to 0.05 divided by one hundred, or 0.0005, controlling family-wise error but potentially conservatively; the Benjamini–Hochberg false-discovery-rate procedure controls the expected proportion of false claims among declared discoveries and usually retains more power. EEG studies can also use time-frequency cluster correction, pre-specify bands of interest such as alpha, beta, and gamma, or use permutation testing to build a null distribution respecting data correlation. Best practice pre-registers primary bands, time windows, electrodes, and correction methods before seeing results.

```mermaid
flowchart LR
    A[100 個頻率格檢定<br/>100 bin tests] --> B{校正目標?<br/>Correction target?}
    B -->|家族錯誤率| C[Bonferroni 0.0005]
    B -->|假發現比例| D[Benjamini-Hochberg FDR]
    B -->|時頻結構| E[群集或置換檢定<br/>Cluster or permutation]
    B -->|事前假說| F[預設頻帶與電極<br/>Pre-set bands and electrodes]
    C --> G[報告效應地圖與不確定性<br/>Effect map with uncertainty]
    D --> G
    E --> G
    F --> G
```

### Deep Dive 4：閉環麻醉的整合挑戰

閉環全身麻醉把腦電訊號處理、族群藥代／藥效模型與控制器連成迴路：即時濾除肌電偽影，擷取頻譜邊緣頻率、爆發抑制比或處理後腦電指數，估計麻醉深度，再由 PID 或模型預測控制調整 propofol 等藥物輸注率，目標例如維持 BIS 四十至六十。統計層以族群模型提供初始參數，再以貝氏更新依個體反應個人化；生理層以一室或雙室加效應室模型預測濃度與效應延遲。

Closed-loop general anaesthesia links EEG signal processing, population PK/PD modelling, and a controller: electromyographic artefact is filtered in real time, spectral edge frequency, burst-suppression ratio, or a processed EEG index is extracted to estimate depth, and PID or model-predictive control adjusts infusion of drugs such as propofol toward a target such as BIS forty to sixty. The statistical layer supplies initial parameters from a population model and personalises them by Bayesian updating from individual response; the physiological layer predicts concentration and effect delay with one- or two-compartment models plus an effect site.

挑戰來自延遲與異質性疊加：訊號處理延遲約一百至五百毫秒，效應室平衡約一至兩分鐘，患者間模型參數可相差三至五倍。若控制器只看當前指數而忽略已輸注但尚未生效的藥量，便會過度修正、振盪甚至過量。安全設計需要劑量與速率上限、訊號脫落偵測、感測器失效時的保守回退、警報與人工接管，以及在不同年齡、共病與手術刺激下驗證；監管批准亦要求完整風險分析。

Challenges arise from stacked delay and heterogeneity: signal-processing delay is roughly one hundred to five hundred milliseconds, effect-site equilibration about one to two minutes, and model parameters can vary three- to five-fold between patients. A controller watching only the current index while ignoring drug already infused but not yet effective will overcorrect, oscillate, or overdose. Safe design requires dose and rate limits, signal-dropout detection, conservative fallback on sensor failure, alarms and manual takeover, and validation across ages, comorbidities, and surgical stimulation; regulatory approval also demands complete risk analysis.

$$\frac{dC_e}{dt}=k_{e0}(C_p-C_e),\qquad E=E_0-\frac{E_{\max}C_e^{\gamma}}{EC_{50}^{\gamma}+C_e^{\gamma}}$$

上式中血漿濃度經速率常數傳入效應室濃度，再以 Emax 型關係連接到腦電效應；參數不確定性會直接轉化為控制不確定性。模型預測控制的優勢是能在優化時顯式考慮延遲與約束，代價是模型錯配時可能自信地做錯。閉環系統的驗證因此不能只看平均 BIS 是否達標，還要看過深時間、過淺時間、藥量、血流動力學事件、失效模式與臨床人員工作負荷。

In the equations, plasma concentration drives effect-site concentration through a rate constant and an Emax-type relation links it to EEG effect; parameter uncertainty translates directly into control uncertainty. Model-predictive control can explicitly handle delay and constraints during optimisation, at the cost of confidently erring when the model is mismatched. Validation must therefore look beyond mean BIS attainment to time too deep, time too light, drug consumption, haemodynamic events, failure modes, and clinician workload.

```mermaid
flowchart LR
    A[腦電擷取 EEG] --> B[偽影抑制與指數<br/>Artefact rejection and index]
    B --> C[狀態估計<br/>State estimation]
    C --> D[模型預測控制<br/>Model-predictive control]
    D --> E[輸注泵 Infusion pump]
    E --> F[患者 PK/PD<br/>Patient PK/PD]
    F --> A
    C -.訊號失效.-> G[保守回退與警報<br/>Fallback and alarm]
    G --> D
```

### Deep Dive 5：取樣、卷積與資訊量

卷積定理指出時域卷積對應頻域乘積，因此大型訊號可用 FFT、乘積、反 FFT 完成快速濾波，複雜度約 O(N log N)，優於直接卷積的 O(N²)。這項是非判斷為真，但實作須處理線性與循環卷積的差異、零填充、邊界效應與濾波器相位；演算法更快不代表結果自動更正確。頻域乘積的便利亦使研究者容易忘記窗函數洩漏與非平穩性。

The convolution theorem states that time-domain convolution corresponds to multiplication in the frequency domain, so large signals can be filtered rapidly by FFT, multiplication, and inverse FFT at about O(N log N) complexity rather than direct convolution's O(N²). That true-or-false statement is true, but implementation must handle linear versus circular convolution, zero-padding, boundary effects, and filter phase; a faster algorithm does not automatically mean a more correct result. Frequency-domain convenience also makes it easy to forget window leakage and non-stationarity.

更快 ADC 不必然改善藥代／藥效參數估計，這項是非判斷為假。超越奈奎斯特需求後，額外樣本多為冗餘，參數精度更取決於採血或效應量測時點是否覆蓋吸收、分布與消除的時間常數、量測誤差大小、劑量資訊與個體間變異模型。把資源投入關鍵時點的準確量測與完整記錄，通常比無止境提高取樣率更能增加 Fisher 資訊。

A faster ADC does not necessarily improve PK/PD parameter estimates, so that statement is false. Beyond Nyquist requirements, extra samples are largely redundant; parameter precision depends more on whether blood or effect measurements cover the time constants of absorption, distribution, and elimination, on measurement-error magnitude, dose information, and the between-subject variability model. Investing resources in accurate measurements at critical times with complete records usually adds more Fisher information than endlessly raising sampling rate.

同理，整合方法優於單一方法這項判斷為真，但前提是整合被正確執行。訊號處理保證數據品質，統計量化不確定性並驗證發現，生理建模提供機制與預測；若三者只是依序堆疊而介面未驗證，錯誤反而會被包裝得更權威。整合的價值來自交叉檢查：模型殘差質疑量測，統計區間限制模型宣稱，量測品質決定哪些機制問題根本可回答。

Likewise, the claim that an integrated approach beats any single method is true only when integration is executed correctly. Signal processing safeguards data quality, statistics quantifies uncertainty and validates findings, and physiological modelling supplies mechanism and prediction; if the three are merely stacked in sequence without validated interfaces, errors are packaged more authoritatively instead. Integration's value comes from cross-checking: model residuals interrogate measurement, statistical intervals bound model claims, and measurement quality determines which mechanistic questions are answerable at all.

## 十道題目詳解 Ten Detailed Solutions

### 詳解 1 Solution 1：心電管線次序

答案是 A：濾波、偵測波峰、擷取特徵、統計分析。基線漂移會移動振幅基準，工頻與肌電雜訊會製造假波峰或掩蓋 QRS，若先擷取特徵，污染便成為數據；統計分析應在特徵定義與品質控制完成後進行。實務管線還要在濾波前保存原始訊號並標記不可用片段，因為前處理本身也可能扭曲形態。

The answer is A: filter, detect peaks, extract features, then perform statistical analysis. Baseline wander shifts amplitude references while powerline and muscle noise create false peaks or obscure the QRS, so extracting features first turns contamination into data; statistical analysis belongs after feature definitions and quality control. A practical pipeline also preserves the raw signal and marks unusable segments before filtering, because preprocessing itself can distort morphology.

### 詳解 2 Solution 2：樣本量與檢定力

答案是 C：統計檢定力分析。研究者在設計時指定臨床重要效應、變異、α 與期望檢定力，通常以 α=0.05、檢定力百分之八十為起點，反推樣本量。傅立葉變換與 IIR 設計屬訊號處理，霍奇金—赫胥黎模型屬生理機制，兩者都不直接回答需要多少受試者；事後用觀察效應計算檢定力亦不能補救設計不足。

The answer is C: statistical power analysis. At design time investigators specify a clinically important effect, variability, α, and desired power, commonly starting from α=0.05 and eighty percent power, and solve for sample size. The Fourier transform and IIR design belong to signal processing and the Hodgkin–Huxley model to physiological mechanism; neither directly answers how many participants are needed, and post hoc power from the observed effect cannot rescue an inadequate design.

### 詳解 3 Solution 3：RMSE 改善是否顯著

答案是 B：比較殘差變異的 F 檢定。單室與雙室為巢狀模型，RMSE 由 2.1 降至 1.5 mg/L 顯示樣本內擬合改善，但須以殘差平方和、自由度與新增參數數目判斷改善是否超越機會。僅有兩個 RMSE 數字不足以算出 F 值，還需要樣本數或殘差平方和；資訊準則與外部驗證可作補充。

The answer is B: an F-test comparing residual variances. One- and two-compartment models are nested, and RMSE falling from 2.1 to 1.5 mg/L shows better in-sample fit, but residual sums of squares, degrees of freedom, and the number of added parameters are needed to judge whether improvement exceeds chance. Two RMSE numbers alone cannot yield an F statistic without sample size or residual sums of squares; information criteria and external validation provide complementary evidence.

### 詳解 4 Solution 4：心房顫動偵測組合

答案是 A：濾波、波峰偵測、HRV 分析與心律分類。心房顫動的 RR 間期不規則地不等，連續差與不規則性特徵通常升高；原解析稱 HRV 非常低應予修正。FFT 加迴歸可能忽略逐搏時序，ODE 加藥代模型與此診斷任務不直接相關，移動平均加 t 檢定亦不足以建立可靠分類器。

The answer is A: filtering, peak detection, HRV analysis, and rhythm classification. RR intervals in atrial fibrillation are irregularly irregular, so successive differences and irregularity features usually increase; the original explanation's claim of very low HRV should be corrected. FFT plus regression can miss beat-to-beat timing, ODE plus PK modelling is not directly relevant to this diagnostic task, and moving average plus t-test is insufficient for a reliable classifier.

### 詳解 5 Solution 5：雙室模型的優勢

答案是 C：分開描述分布相與終末消除相。中央室代表血液或血漿等快速平衡空間，周邊室代表較慢的組織交換，兩者共同產生雙相濃度曲線。雙室模型數學較複雜、參數較多，也不保證 R² 或預測表現必然較高；其價值在生理可解釋性與採樣支持下的參數識別。

The answer is C: modelling distribution and terminal elimination phases separately. The central compartment represents rapidly equilibrating spaces such as blood or plasma and the peripheral compartment slower tissue exchange, together producing a biphasic concentration curve. A two-compartment model has more complex mathematics and more parameters and does not guarantee higher R² or predictive performance; its value lies in physiological interpretability and parameter identification supported by sampling.

### 詳解 6 Solution 6：p 值的正確解讀

答案是 C：若真無效應，觀察到至少同樣極端數據的機率為百分之零點一。p=0.001 不是虛無假設為真的機率，也不是每名患者心率必然下降 15 bpm；15 bpm 是平均估計，±3 bpm 的 SEM 描述平均精確度而非個體散布。臨床解讀還須加入效應量、信賴區間、不良事件與研究偏差風險。

The answer is C: if there were truly no effect, data at least this extreme would occur with probability one tenth of one percent. A p-value of 0.001 is not the probability that the null hypothesis is true, nor a guarantee that every patient's heart rate falls by 15 bpm; 15 bpm is the mean estimate and the ±3 bpm SEM describes mean precision rather than individual spread. Clinical interpretation must add effect size, confidence interval, adverse events, and risk of bias.

### 詳解 7 Solution 7：領域匯合的例子

答案是 C：先以濾波去除基線漂移，再套用 ODE 模型。訊號處理清理輸入，生理模型利用清理後數據推論機制或預測，兩者在介面處真正匯合。單獨 FFT 是訊號分析，單獨 ODE 預測血壓是建模，t 檢定是統計；整合的判準是前一領域的輸出成為後一領域受驗證的輸入。

The answer is C: filtering out baseline wander before applying an ODE model. Signal processing cleans the input and the physiological model uses cleaned data to infer mechanism or predict, so the domains genuinely converge at their interface. FFT alone is signal analysis, ODE prediction of blood pressure alone is modelling, and a t-test is statistics; the criterion for integration is that one domain's output becomes another's validated input.

### 詳解 8 Solution 8：LF/HF 的來源

答案是 B：頻域功率譜密度。LF 為 0.04–0.15 Hz，HF 為 0.15–0.4 Hz，以 Welch 法或 FFT 估計 PSD 後積分各頻帶功率再取比值。它不是 RR 時間域特徵、樣本熵等非線性特徵或 QRS 形態特徵；同時應記得 LF/HF 只是受多重因素影響的指標，不宜宣稱為交感迷走平衡的直接量度。

The answer is B: frequency-domain power spectral density. LF spans 0.04–0.15 Hz and HF 0.15–0.4 Hz; PSD is estimated by Welch's method or FFT, band powers are integrated, and their ratio is taken. It is not a time-domain RR feature, a nonlinear feature such as sample entropy, or a QRS morphology feature; LF/HF should also be remembered as an index influenced by multiple factors rather than a direct measure of sympathovagal balance.

### 詳解 9 Solution 9：陽性預測值計算

答案是 C，約百分之三十二至三十三。代入貝氏公式，分子為 0.95 乘 0.05 等於 0.0475，分母再加 0.10 乘 0.95 等於 0.095，總和 0.1425，比值約 0.333。敏感度回答病者多常陽性，PPV 回答陽性者多常患病，盛行率低時假陽性人數可超過真陽性，因此篩檢陽性通常需要確認檢測。

The answer is C, about thirty-two to thirty-three percent. In Bayes' formula the numerator is 0.95 times 0.05, or 0.0475, and the denominator adds 0.10 times 0.95, or 0.095, giving 0.1425 and a ratio near 0.333. Sensitivity asks how often diseased people test positive whereas PPV asks how often positive people are diseased; at low prevalence false positives can outnumber true positives, so screening positives usually need confirmatory testing.

### 詳解 10 Solution 10：系統性偏差來源

答案是 B：不加校準地對所有記錄套用同一濾波截止。受試者基線漂移與訊號特性不同，同一 0.5 Hz 高通可能對某些人不足、對另一些人過強，形成同方向重複的系統性偏差。FFT 與 RMSSD 本身是計算步驟，固定閾值偵測亦可能有問題，但原題認為未校準的統一濾波參數最能跨整個族群引入系統性扭曲；解法是標準化決策規則並做敏感度分析。

The answer is B: applying the same filter cut-off to all recordings without calibration. Subjects differ in baseline wander and signal characteristics, so one 0.5 Hz high-pass may be insufficient for some and excessive for others, creating repeated bias in a consistent direction. FFT and RMSSD are computational steps and fixed-threshold detection can also cause problems, but the original item judges uncalibrated uniform filtering most able to distort systematically across the population; the remedy is standardised decision rules with sensitivity analysis.

## 是非判斷與反思 True-or-False and Reflection

五道是非題的答案依序為真、假、真、假、真：卷積定理使 FFT 快速濾波成立；統計顯著不等於臨床重要；霍奇金—赫胥黎與迴歸同為模型但目的不同；更快 ADC 超越奈奎斯特需求不必然改善藥代／藥效估計；正確執行的三域整合比單一方法更 robust。原題第四題混入中文「闭环」一詞，本章統一寫作閉環，內容判斷不變。

The five true-or-false answers are true, false, true, false, and true: the convolution theorem enables fast FFT filtering; statistical significance does not equal clinical importance; Hodgkin–Huxley and regression are both models with different purposes; a faster ADC beyond Nyquist requirements does not necessarily improve PK/PD estimation; and correctly executed three-domain integration is more robust than any single method. The original fourth item mixed in a Chinese term for closed loop, normalised here without changing the judgement.

期末反思應具體而非口號式：指出第二階段最困難的概念及現在如何理解，選出未來研究或臨床工作最有用的技能，說明訊號、統計與建模如何連接第一階段知識，列出仍未解決的問題，並規劃第三階段臨床與生物醫學工程中的應用。好的反思會附上證據，例如一條曾被雜訊污染的管線、一次被信賴區間改變的結論，或一個因參數不可識別而被簡化的模型。

Final reflection should be concrete rather than sloganeering: name the hardest Phase 2 concept and how it is now understood, choose the skill most useful for future research or clinical work, explain how signals, statistics, and modelling connect to Phase 1 knowledge, list unresolved questions, and plan applications in Phase 3 clinical and biomedical engineering. A good reflection attaches evidence, such as a pipeline once contaminated by noise, a conclusion changed by a confidence interval, or a model simplified because its parameters were unidentifiable.

進入第三階段前，學習者應能獨立完成一條最小整合鏈：規格化量測與品質門檻，預先指定主要特徵與統計估計量，以機制模型提出可檢驗預測，並在結果矛盾時回到原始數據而非挑選有利輸出。這項能力比記住四十五分測驗的每個選項更重要，因為臨床工程現場不會提供選項，只會提供不完整數據、時間壓力與必須承擔後果的決策。

Before Phase 3, learners should independently complete a minimal integration chain: specify measurement and quality thresholds, predefine the primary feature and statistical estimand, use a mechanistic model to make a testable prediction, and return to raw data rather than selecting favourable outputs when results conflict. This ability matters more than remembering every option in a forty-five-point quiz, because clinical engineering offers no options, only incomplete data, time pressure, and decisions whose consequences must be borne.

## References 參考文獻

- Hodgkin (1952) and Huxley (1952). A quantitative description of membrane current and its application to conduction and excitation in nerve. *Journal of Physiology*, 117(4), 500–544.
- Cohen (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Lawrence Erlbaum Associates.
- Benjamini (1995) and Hochberg (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society: Series B*, 57(1), 289–300.
- Task Force of the European Society of Cardiology and the North American Society of Pacing and Electrophysiology (1996). Heart rate variability: Standards of measurement, physiological interpretation and clinical use. *Circulation*, 93(5), 1043–1065.
- Gabrielsson, J., & Weiner, D. (2016). *Pharmacokinetic and Pharmacodynamic Data Analysis: Concepts and Applications* (5th ed.). Swedish Pharmaceutical Press.
- Wasserstein (2016) and Lazar (2016). The ASA statement on p-values: Context, process, and purpose. *American Statistician*, 70(2), 129–133.
