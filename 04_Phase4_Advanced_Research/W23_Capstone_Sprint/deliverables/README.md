# Week 23 Deliverables — Capstone Sprint（畢業專題衝刺交付物）

> **Due 截止**：End of Week 23, Sunday midnight（第 23 週星期日午夜前）
> **Submission 提交位置**：`04_Phase4_Advanced_Research/W23_Capstone_Sprint/deliverables/`
> **Phase 階段**：04_Phase4_Advanced_Research（進階研究）

本週唔係再學一個新技術，而係將之前 22 週嘅文獻、方法、初步數據同論證，
收斂成一套可以被審查、可以被重現、可以被答辯嘅研究證據鏈
（evidence chain）。五份交付物表面上係五份文件，實際上係同一條論證鏈
嘅五個切面：文獻綜述回答「點解值得做」，方法回答「點樣做先可信」，
初步結果回答「做到啲乜」，討論回答「咁即係點」，簡報回答
「點樣喺 15 分鐘內講到評審信服」。任何一環斷裂，其餘四環都會被拖垮：
例如文獻綜述搵唔到真正嘅 research gap，方法再精密都只係精密地
回答一條無人問嘅問題；結果再漂亮，如果無 controls 同統計檢定，
討論就只能停留喺猜測層面。

This week is not about learning a new technique. It is about converging
22 weeks of literature, methods, pilot data and argument into one
auditable, reproducible, defensible evidence chain. The five deliverables
are five views of the same argument: the review says why the work matters,
the methodology says why it can be trusted, the results say what happened,
the discussion says what it means, and the slides say it in 15 minutes.

以下用一個貫穿全週嘅示範專題講解所有要求：**可穿戴心電圖貼片
（wearable ECG patch）用於心房顫動（atrial fibrillation, AF）篩查**。
你自己嘅專題可以係水凝膠敷料（hydrogel dressing）、義肢控制
（prosthetic control）、醫學影像分割（medical image segmentation）
或者生物感測器（biosensor），但評分邏輯完全一樣：問題要具體、
方法要可重現、數字要有不確定度、結論唔可以超出數據。

## 中英對照術語表 Terminology

| English | 中文 | 本週點用 |
|---|---|---|
| Capstone project | 畢業專題／綜合專題 | 整合四年所學嘅研究專題 |
| Literature review | 文獻綜述 | 系統整理同批判已有研究 |
| Research gap | 研究缺口 | 文獻未解決、值得做嘅問題 |
| Hypothesis | 假設 | 可被數據推翻嘅具體預測 |
| Methodology | 研究方法 | 令結果可信同可重現嘅程序 |
| Control group | 對照組 | 分開處理效應同背景噪聲 |
| Preliminary results | 初步結果 | 方向性證據，未係最終結論 |
| Effect size | 效應量 | 差異有幾大，唔只係有無 |
| Confidence interval | 置信區間 | 估計值嘅合理範圍 |
| Statistical power | 統計檢定力 | 真有效應時檢測到嘅機率 |
| Reproducibility | 可重現性 | 別人跟足方法得到相近結果 |
| Limitation | 研究限制 | 結論適用範圍嘅邊界 |
| Rubric | 評分準則 | 每個分數對應嘅表現描述 |
| Sensitivity / Specificity | 靈敏度／特異度 | 篩查工具嘅真陽性／真陰性率 |
| Bland-Altman plot | 一致性圖 | 比較新舊量測方法嘅偏差 |

## 全週地圖：五份交付物點樣扣連

```mermaid
flowchart TD
    A[文獻綜述 Literature Review] --> B[研究缺口 Gap]
    B --> C[假設 Hypothesis]
    C --> D[方法 Methodology]
    D --> E[初步結果 Results]
    E --> F[討論 Discussion]
    F --> G[簡報 Slides]
    F --> H[修正假設 Revise]
    H --> D
```

注意圖入面嘅回饋箭頭：討論唔係終點，佢應該指出下一輪實驗點改。
評審最鍾意睇到嘅唔係「一切順利」，而係你知道邊度唔順利、點解、
同下一步點驗證。

## Deliverable 1: Complete Literature Review（完整文獻綜述）

**Length 字數**：3,000–5,000 words。少過 3,000 通常代表覆蓋不足；
多過 5,000 通常代表未識取捨。兩者都扣分，原因唔同。

### Structure 結構

1. **Introduction 引言（300–500 words）**
   - Context and significance：問題背景同重要性。示範寫法：AF 影響
     全球約 2–3% 成人，漏診會增加中風風險，所以低成本連續篩查
     有臨床價值——記得俾數字，唔好只寫「非常重要」。
   - Scope of review：講明你覆蓋邊啲年份、邊啲技術路線、排除咗啲乜。
   - Organization：用兩三句預告全文結構，幫讀者建立地圖。

2. **Background 背景（1,000–1,500 words）**
   - Foundational concepts：例如 ECG 訊號點生成、P 波消失同
     RR interval 不規則點解係 AF 嘅標誌。
   - Current state：現有技術做到咩程度，俾性能數字而唔係形容詞。

3. **Current Approaches 現有方法（1,000–1,500 words）**
   - 逐條技術路線回顧：Holter 監測、智能手錶 PPG、貼片式 ECG、
     深度學習分類器。
   - Comparative analysis 比較分析：用同一組指標比較，例如
     sensitivity、specificity、佩戴時長、單位成本、假陽性率。
     無共同指標嘅「比較」只係並排摘要，唔係分析。

4. **Gap Identification 缺口識別（300–500 words）**
   - What is missing：缺口要具體到可以變成實驗。弱寫法：
     「現有研究不足」。強寫法：「現有貼片喺靜止狀態 sensitivity
     達 95%，但運動偽影（motion artifact）下跌至 78%，而日常
     佩戴場景正正以活動狀態為主。」
   - Why this matters：缺口同臨床或工程後果之間嘅因果鏈要寫明。

5. **Research Questions / Hypotheses 研究問題與假設（200–300 words）**
   - 問題要 specific and testable：有自變量、因變量、量測方法。
   - 假設要寫出方向同量級，例如「自適應濾波將運動狀態下嘅
     sensitivity 由 78% 提升至至少 88%，specificity 跌幅唔超過
     2 個百分點」。有量級嘅假設先可以被推翻，先係科學假設。

### Quality Criteria 質量準則

| Criterion 準則 | Description 說明 | 自查方法 |
|---|---|---|
| Comprehensiveness 全面性 | Covers key literature, 20+ sources | 參考文獻 ≥20 篇，近五年佔一半以上 |
| Critical analysis 批判分析 | Not just summary, but evaluation | 每段至少一句評價方法或限制 |
| Organization 組織 | Logical flow, thematic structure | 按主題分節，唔好逐篇論文流水帳 |
| Synthesis 綜合 | Shows relationships between works | 有比較表或跨研究歸納句 |
| Originality 原創性 | Your perspective and interpretation | 結尾有你自己嘅判斷同取捨理由 |

文獻搜尋要留痕：記錄資料庫、關鍵字、篩選準則同排除理由。
Page 2021 提出嘅 PRISMA 2020 指引要求系統性綜述報告搜尋同篩選
流程；就算你嘅綜述唔係正式 systematic review，借用佢嘅透明度
標準都可以令評審相信你無 cherry-picking（揀櫻桃式引用）。

```mermaid
flowchart LR
    A[資料庫搜尋 Search] --> B[去重 Dedup]
    B --> C[標題摘要篩選 Screen]
    C --> D[全文評估 Full text]
    D --> E[納入綜述 Included]
    C --> F[排除並記錄理由 Exclude]
    D --> F
```

## Deliverable 2: Methodology Draft（研究方法草稿）

**Length 字數**：1,000–1,500 words。方法章節嘅黃金標準係：
一個同你同程度嘅同學，淨係睇你份文件，就可以重做一次實驗，
得到可以比較嘅結果。做唔到，就係未寫完。

### Sections 章節

1. **Overview 概覽（約 100 words）**：三五句講成個設計：
   研究設計類型（例如 within-subject crossover）、樣本、
   主要結局指標（primary outcome）。
2. **Materials / Setup 材料與設置（300–400 words）**：
   Equipment, reagents, software 全部列明型號同版本；
   sample preparation 寫明來源、納入排除準則、處理步驟。
   示範：ECG 貼片用 Ag/AgCl 電極、採樣率 250 Hz、受試者
   20 人、每人靜止同步行各錄 10 分鐘。
3. **Methods 方法步驟（500–700 words）**：Step-by-step procedure，
   每一步俾參數：濃度、溫度、時長、轉速、閾值。Justification
   for choices：每個關鍵選擇要有一句理由，最好引文獻或先導數據。
4. **Controls & Validation 對照與驗證（200–300 words）**：
   Positive / negative controls、validation strategy。
   示範：以臨床 12 導聯 ECG 由心臟科醫生標註作 ground truth，
   貼片分類結果同佢對照計 sensitivity 同 specificity。

### Must Include 必須包含

- Specific parameters：concentrations, temperatures, durations
  全部俾數字同單位，唔好寫「適量」「一段時間」。
- Reproducibility details：軟件版本、隨機種子、校準程序、
  數據排除規則（要喺睇結果之前定好，唔好事後揀）。
- Quality control measures：例如訊號質量指數低過某閾值嘅片段
  點處理、儀器漂移點監測、異常值點定義。

```mermaid
sequenceDiagram
    participant S as 受試者 Subject
    participant P as 貼片 Patch
    participant A as 演算法 Algorithm
    participant G as 臨床金標準 Gold standard
    S->>P: 佩戴並活動 Wear and move
    P->>A: 原始訊號 Raw signal
    A->>A: 濾波與分類 Filter and classify
    G->>A: 醫生標註 Labels
    A->>S: 性能報告 Performance
```

## Deliverable 3: Preliminary Results（初步結果）

**Length 字數**：500–1,000 words + figures 圖表。
「初步」唔等於「隨便」：初步結果嘅任務係證明方向值得繼續，
同暴露方法嘅弱點，唔係宣佈勝利。

### Sections 章節

1. **Summary 摘要（約 100 words）**：What was done, main findings，
   一句講晒最重要嘅數字。
2. **Quantitative Results 定量結果（300–500 words）**：
   Statistics with error bars、appropriate tests。
   報告格式示範：「運動狀態 sensitivity 由 78% 提升至 89%
   （n = 20，95% CI 82–94%），paired t-test p = 0.004，
   Cohen d = 0.72。」
3. **Qualitative Observations 定性觀察（100–200 words）**：
   Notable patterns、unexpected findings。例如「三位受試者嘅
   貼片喺出汗後黏附力下降，訊號質量同步惡化」——呢類觀察
   往往係下一輪設計改進嘅起點，唔好因為「唔夠量化」就刪走。
4. **Figures 圖表（3–5 figures）**：Clear labels and captions、
   statistical annotations。每幅圖要可以獨立閱讀：軸標籤有單位、
   圖例齊全、caption 講明 n 同誤差棒代表乜。

### Statistics Checklist 統計清單

- [ ] Descriptive stats（N, mean, SD）描述統計齊全
- [ ] Appropriate statistical test 檢定同數據類型匹配
- [ ] Effect sizes reported 報告效應量，唔只係 p 值
- [ ] Multiple comparison correction（如適用）多重比較校正
- [ ] Confidence intervals 置信區間同點估計一齊報告

Cohen 1988 系統化咗 effect size 同 statistical power 嘅框架：
p 值只講「差異係咪可能係噪聲」，效應量先講「差異大唔大到
值得在意」。Button 2013 警告，神經科學等領域嘅研究普遍
power 不足，低 power 唔單止容易漏檢真效應，仲會令「顯著」
嘅結果系統性高估效應量。Ioannidis 2005 更進一步指出，
當先驗機率低、power 低、分析自由度高嗰陣，大部分「陽性」
發現都可能係假嘅。呢三篇係你寫結果同討論時嘅護身符：
主動報告 power、效應量同區間，評審就無得用呢啲角度攻擊你。

## Deliverable 4: Discussion Draft（討論草稿）

**Length 字數**：500–1,000 words。討論係成份專題入面最能顯示
研究者成熟度嘅部分：識得講自己嘅限制，唔係弱，係可信。

### Sections 章節

1. **Summary of Key Findings 主要發現摘要（100–200 words）**：
   重述最重要嘅一兩個數字，唔好重複成個結果章節。
2. **Interpretation 詮釋（200–300 words）**：How do results compare
   to expectations？同文獻入面嘅數字比，係好咗定差咗？差異
   可能嚟自樣本、場景定方法？What might explain findings：
   提出機制性解釋，並講明邊啲係數據支持、邊啲係推測。
3. **Limitations 限制（100–200 words）**：Sample size、method
   constraints、alternative explanations。示範：「n = 20 且
   全部係 25 歲以下健康志願者，結果未必推廣到老年 AF 患者；
   步行測試喺室內跑步機進行，未覆蓋跑步同日常家務嘅偽影譜。」
4. **Future Directions 未來方向（100–200 words）**：Next steps、
   scaling up。每個方向要對應返一個已識別嘅限制或缺口，
   唔好寫「未來可以做更多研究」呢類空話。
5. **Conclusion 結論（50–100 words）**：Take-home message，
   一句話講清你嘅貢獻同證據強度，例如「初步證據支持自適應
   濾波可收窄運動狀態下嘅靈敏度落差，但需要更大樣本驗證」。

## Deliverable 5: Presentation Slides, Draft（簡報草稿）

**Format 形式**：15-minute presentation，10–15 slides。
15 分鐘大約講到 1,800–2,200 個英文詞，或者每張 slide 平均
約 1 分鐘。Slide 數量同時間唔匹配，係答辯最常見嘅自殺式錯誤。

### Slide Structure 簡報結構

1. **Title Slide 標題頁（1）**：題目、姓名、日期，一句話講專題。
2. **Background & Motivation 背景與動機（2–3）**：問題有幾大、
   點解而家要解決。第一張內容 slide 就要俾數字。
3. **Literature Review Highlights 文獻重點（2–3）**：只講同你
   缺口有關嘅三五篇，唔好將成個綜述搬上 slide。
4. **Research Questions / Hypotheses 問題與假設（1）**：
   假設原文照登，俾評審之後對照結果。
5. **Methodology 方法（2–3）**：流程圖一張、關鍵參數一張、
   controls 同驗證一張。
6. **Results 結果（3–4）**：一張 slide 一個訊息，圖大字少，
   標題直接寫結論，例如「運動狀態靈敏度由 78% 升至 89%」，
   唔好寫「結果一」。
7. **Discussion 討論（1–2）**：詮釋加限制，限制要主動講。
8. **Conclusions & Future Work 結論與未來工作（1）**。
9. **Thank You / Questions 致謝與答問（1）**：預備定後備 slide
   回答常見追問，例如 power 計算、替代解釋、成本估算。

### Presentation Rubric 簡報評分準則

| Criterion 準則 | Points 分數 | 高分表現 |
|---|---|---|
| Content organization 內容組織 | 20 | 論證鏈完整，每張 slide 承接上一張 |
| Visual clarity 視覺清晰 | 20 | 圖表可讀、字體夠大、無牆字 |
| Technical accuracy 技術準確 | 25 | 數字正確、單位齊全、唔誇大 |
| Communication quality 溝通質量 | 20 | 15 分鐘內講完、節奏穩定 |
| Q&A handling 答問處理 | 15 | 聽清問題、承認未知、俾驗證方案 |
| **Total 總分** | **100** | |

```mermaid
stateDiagram-v2
    [*] --> 準備 Prepare
    準備 --> 彩排 Rehearse
    彩排 --> 計時 Timing
    計時 --> 刪減 Trim
    刪減 --> 彩排
    計時 --> 答辯 Defence
    答辯 --> 答問 QnA
    QnA --> [*]
```

## 5 個核心心智模型

### 模型 1：證據鏈模型 Evidence Chain（Popper 1959）

- **學者與年份**：Popper 1959，科學哲學，證偽主義（falsification）。
- **機制**：科學主張嘅價值唔在於有幾多支持證據，而在於佢有無
  暴露自己俾推翻嘅機會。假設寫得越具體、量級越明確，
  通過檢驗之後嘅可信度就越高。
- **BME 應用**：將「貼片表現良好」改寫成「運動狀態 sensitivity
  ≥88% 且 specificity 跌幅 ≤2 個百分點」，成個專題就由宣傳
  變成科學。
- **具體數字**：五份交付物對應證據鏈五環；任何一環嘅主張如果
  無數字、無閾值，嗰環就係斷嘅，答辯時評審一定會敲嗰度。

### 模型 2：效應量與檢定力模型 Effect Size and Power（Cohen 1988）

- **學者與年份**：Cohen 1988，《Statistical Power Analysis》。
- **機制**：顯著性只回答「係咪噪聲」，效應量回答「有幾大」，
  power 回答「你嘅設計有幾大機會睇到真效應」。三者缺一，
  結果詮釋就唔完整。
- **BME 應用**：設計貼片驗證實驗之前，先用預期效應量計所需
  樣本數，唔好做完先發現 n 太細、區間闊到無結論。
- **具體數字**：Cohen 將 d = 0.2 / 0.5 / 0.8 定為小／中／大效應；
  雙組比較、α = 0.05、power = 0.80、d = 0.5 時每組約需 64 人。

### 模型 3：低檢定力陷阱 Low Power Trap（Button 2013）

- **學者與年份**：Button 2013，神經科學研究檢定力綜述。
- **機制**：Power 低嘅研究，陽性結果嘅效應量會被系統性高估
  （winner's curse 贏家詛咒），陰性結果又無資訊量，
  兩頭唔到岸。
- **BME 應用**：初步結果 n = 20 嘅時候，89% 嘅 sensitivity
  要連 95% CI 82–94% 一齊報告，承認估計粗糙，先唔會誤導
  下一階段嘅樣本數計算。
- **具體數字**：Button 2013 估計該領域中位數 power 約只有 21%，
  遠低於慣例嘅 80%；你嘅專題應該喺方法章節主動交代 power。

### 模型 4：先驗機率與假發現 Prior Odds（Ioannidis 2005）

- **學者與年份**：Ioannidis 2005，〈Why Most Published Research
  Findings Are False〉。
- **機制**：陽性預測值取決於先驗機率、power 同顯著水準。
  假設本身越唔可信、分析自由度越大，「顯著」結果係真嘅
  機率就越低。
- **BME 應用**：如果你試咗 20 個濾波參數組合、只報告最好嗰個
  嘅 p 值，咁就係多重比較問題；要么預先登記主要分析，
  要么做校正，要么老實標明係探索性分析。
- **具體數字**：試 20 個獨立檢定、每個 α = 0.05，至少一個
  假陽性嘅機率係 1 − 0.95^20 ≈ 64%，唔校正就係賭博。

### 模型 5：系統性綜述與透明度 Transparency（Page 2021）

- **學者與年份**：Page 2021，PRISMA 2020 指引第一作者。
- **機制**：綜述嘅可信度嚟自可審計嘅流程：搜尋策略、篩選準則、
  排除理由全部留痕，讀者先可以判斷結論有無被揀選偏差扭曲。
- **BME 應用**：文獻綜述附上搜尋流程圖同納入排除數字，
  即使唔係正式 meta-analysis，都即刻同「隨手引 20 篇」拉開距離。
- **具體數字**：PRISMA 2020 有 27 項報告清單；你嘅綜述至少
  做到其中搜尋、篩選、納入數字三項，已經贏過大多數同學。

```mermaid
mindmap
  root((證據鏈 Evidence))
    證偽 Falsification
      具體假設
      量級閾值
    效應量 Effect size
      Cohen d
      檢定力 Power
    低檢定力陷阱
      贏家詛咒
      區間報告
    先驗機率 Prior
      多重比較
      假發現
    透明度 Transparency
      PRISMA
      搜尋留痕
```

## 3 個根本分歧

### 分歧 1：初步結果應該幾時公開主張？

- **甲方（積極派）最強論證**：Capstone 時間有限，初步結果
  方向正確就應該明確主張，咁先顯得有貢獻、有信心；過度
  保守會令評審覺得專題無成果。學術會議嘅 poster 本來就係
  報告進行中工作。
- **乙方（保守派）最強論證**：Button 2013 同 Ioannidis 2005
  顯示低 power 陽性結果多數高估甚至係假；喺 n = 20 就宣佈
  「突破」，係將噪聲包裝成發現，答辯一被追問區間就崩潰。
- **啟示**：主張嘅強度要同證據強度綁定。用「初步證據支持、
  區間幾闊、下一步點驗證」嘅句式，同時保住貢獻感同可信度。

### 分歧 2：文獻綜述應該全面定聚焦？

- **甲方（全面派）最強論證**：20+ 篇、覆蓋所有技術路線，
  先證明你掌握領域全貌；Glass 1976 開創 meta-analysis 時
  正係主張系統性整合全部證據，唔好憑印象揀論文。
- **乙方（聚焦派）最強論證**：3,000–5,000 字寫唔晒全領域，
  平均用力只會每篇講兩句、變成流水帳；圍繞缺口深挖 8–10 篇
  關鍵論文、其餘輕輕帶過，批判深度先出得嚟。
- **啟示**：用「廣覆蓋、深核心」嘅分層寫法：背景同現有方法
  廣泛覆蓋，缺口附近嘅文獻逐篇批判，兩邊嘅分都攞。

### 分歧 3：方法章節應該寫到幾細？

- **甲方（極細派）最強論證**：可重現性危機（reproducibility
  crisis）嘅教訓係細節缺失；Munafo 2017 主張預先登記、
  完整報告分析流程，方法寫得越細，結果越可信。
- **乙方（精簡派）最強論證**：1,000–1,500 字嘅限額下，
  逐粒螺絲都寫會擠走設計理由；讀者真正需要嘅係關鍵參數
  同選擇理由，標準操作可以引用文獻或附錄。
- **啟示**：正文寫關鍵參數加理由，完整參數表放附錄或補充檔案，
  並喺正文指明位置——細節唔缺席，又唔霸佔論證空間。

## 10 個深度問題

1. 你嘅 research gap 如果寫成一句可以被實驗推翻嘅說話，會係點？
2. 點解 p < 0.05 唔等於效應重要？俾一個 BME 例子說明。
3. 你嘅初步結果 power 有幾多？如果唔知，點估算？
4. 多重比較點解會製造假陽性？你嘅分析試咗幾多個組合？
5. Sensitivity 高但 specificity 低嘅篩查工具，臨床上會造成咩問題？
6. 你嘅 controls 分別排除咗邊啲替代解釋？仲剩邊啲未排除？
7. 文獻綜述入面，你點證明自己無 cherry-picking？
8. 如果初步結果同假設相反，你嘅討論應該點寫先唔係狡辯？
9. 15 分鐘簡報要刪走一半內容，你刪乜、留乜，準則係咩？
10. 你嘅結論邊一句最容易被評審攻擊？你預備點回應？

## Deep Dive 1：樣本數與檢定力 Sample Size and Power

雙組比較嘅每組樣本數近似公式，係 Cohen 1988 框架嘅核心工具。
中文講法：樣本數由四樣嘢決定——你容忍幾大假陽性率（α）、
你想幾大機會檢測到真效應（power = 1 − β）、效應有幾大（d）、
同數據有幾散（已包含喺 d 入面）。

$$
n = \frac{2\left(z_{1-\alpha/2} + z_{1-\beta}\right)^2}{d^2}
$$

變量定義：n 為每組樣本數；α 為顯著水準，慣例 0.05，
對應 z = 1.96；β 為假陰性率，power 0.80 對應 z = 0.84；
d 為標準化效應量 Cohen d。

**Worked example 實例**：預期自適應濾波令 sensitivity 提升
11 個百分點，受試者間標準差約 15 個百分點，d ≈ 11/15 ≈ 0.73。
代入：n = 2 × (1.96 + 0.84)^2 / 0.73^2 = 2 × 7.84 / 0.533 ≈ 29.4，
即每組約 30 人。現有初步研究 n = 20（配對設計，效率較高），
所以結論只能叫 preliminary，下一階段要擴到約 30 人以上。

**Real case 真實案例**：Button 2013 發現大量研究嘅 power
中位數只有約 21%，意味住真效應有近八成機會被漏檢；
你喺方法章節主動寫 power 計算，已經避開咗呢個陷阱嘅指控。

## Deep Dive 2：效應量與置信區間 Effect Size and Confidence Interval

Cohen d 將平均差除以合併標準差，令唔同量尺嘅研究可以比較；
置信區間就講明估計有幾唔確定。兩者一齊報告，先係完整嘅結果。

$$
d = \frac{\bar{x}_1 - \bar{x}_2}{s_p}, \qquad
\bar{x} \pm z_{1-\alpha/2}\frac{s}{\sqrt{n}}
$$

變量定義：x̄₁、x̄₂ 為兩組平均；s_p 為合併標準差；
第二式為平均值嘅 95% 置信區間，s 為標準差，n 為樣本數。

**Worked example 實例**：運動狀態 sensitivity 平均 89%，
s = 11%，n = 20，標準誤 = 11/√20 ≈ 2.46%，95% CI 約為
89 ± 1.96 × 2.46 ≈ 89 ± 4.8，即 84–94%。寫「89%」同寫
「89%（95% CI 84–94%）」嘅可信度完全唔同：後者承認咗
真值可能低至 84%，評審反而更信你。

**Real case 真實案例**：Altman 1986 同 Bland 提出一致性分析
（Bland-Altman）之後，醫學量測研究由「相關係數好高」進化到
報告偏差同一致性界限，正係同一道理：點估計唔夠，要俾範圍。

## Deep Dive 3：篩查性能指標 Sensitivity, Specificity and Predictive Value

篩查工具嘅價值唔只睇 sensitivity 同 specificity，仲要睇
喺真實盛行率（prevalence）下，陽性結果有幾可信，即
positive predictive value（PPV，陽性預測值）。

$$
\text{Se} = \frac{TP}{TP+FN}, \quad
\text{Sp} = \frac{TN}{TN+FP}, \quad
\text{PPV} = \frac{\text{Se}\cdot\pi}{\text{Se}\cdot\pi + (1-\text{Sp})(1-\pi)}
$$

變量定義：TP、TN、FP、FN 分別為真陽性、真陰性、假陽性、
假陰性；π 為目標人群嘅盛行率。

**Worked example 實例**：貼片 Se = 89%、Sp = 96%，喺一般
成人 AF 盛行率 π = 2% 嘅人群篩查：PPV = 0.89 × 0.02 /
(0.89 × 0.02 + 0.04 × 0.98) = 0.0178 / 0.057 ≈ 31%。
即係話每 10 個陽性警報只有約 3 個係真 AF。如果將工具用喺
65 歲以上、π = 9% 嘅高風險人群，PPV 升至約 69%。
同一個工具，換個人群，臨床價值完全唔同——討論章節必須講明
你嘅工具打算用喺邊個人群。

**Real case 真實案例**：智能手錶 AF 通知功能嘅大型研究顯示，
喺低盛行率嘅年輕用戶群，陽性通知嘅確認率明顯較低，
正係 PPV 公式嘅現實版；廠商因此將功能定位為提示就醫，
而非診斷。

## Deep Dive 4：多重比較與假陽性 Multiple Comparisons

試嘅分析越多，撞中假陽性嘅機會越大。Bonferroni 校正係
最簡單嘅對策：將每個檢定嘅 α 除以檢定總數。

$$
P(\text{at least one false positive}) = 1 - (1-\alpha)^m,
\qquad \alpha_{\text{adj}} = \frac{\alpha}{m}
$$

變量定義：m 為檢定（或參數組合）總數；α 為單次顯著水準；
α_adj 為校正後嘅門檻。

**Worked example 實例**：你試咗 20 個濾波參數組合揀最好嗰個，
未校正時至少一個假陽性嘅機率約 64%（見模型 4）。
Bonferroni 校正後門檻變成 0.05/20 = 0.0025；你報告嘅
p = 0.004 喺校正後就唔再顯著。呢個唔係話結果係假，
而係話證據強度要打折，或者要用獨立驗證集確認揀出嚟嘅參數。

**Real case 真實案例**：Ioannidis 2005 指出分析自由度
（flexibility）係假發現嘅主要來源之一；Munafo 2017 提出嘅
預先登記（preregistration）正係為咗喺睇數據之前鎖定分析計劃，
令多重比較問題無得匿藏。

```mermaid
graph TD
    A[試多個分析 Many analyses] --> B[假陽性機會升 False positives]
    B --> C[校正 Correction]
    B --> D[預先登記 Preregistration]
    B --> E[獨立驗證集 Validation set]
    C --> F[可信結論 Credible claim]
    D --> F
    E --> F
```

## Deep Dive 5：一致性分析與方法比較 Agreement Analysis

新貼片要取代或補充臨床 ECG，唔係證明兩者「相關」，而係證明
兩者量到嘅數值夠接近。Bland-Altman 分析報告平均偏差
（bias）同 95% 一致性界限（limits of agreement）。

$$
\text{LoA} = \bar{d} \pm 1.96\, s_d
$$

變量定義：d 為每位受試者新舊方法量測值之差；d̄ 為平均偏差；
s_d 為差值嘅標準差；LoA 為一致性界限。

**Worked example 實例**：貼片量到嘅心率同臨床 ECG 比較，
20 位受試者差值平均 d̄ = +1.2 bpm，s_d = 3.5 bpm，
LoA = 1.2 ± 6.9，即 −5.7 至 +8.1 bpm。如果臨床可接受範圍
係 ±5 bpm，咁貼片仲未達標，雖然相關係數可能高達 0.98。
呢個例子說明點解結果章節唔可以只報 correlation。

**Real case 真實案例**：Altman 1986 嘅經典論文指出，
兩種量測方法即使完全相關（r = 1），都可以有系統性偏差；
自此 Bland-Altman 圖成為 BME 器械驗證嘅標準配備，
你嘅初步結果有呢幅圖，專業度即刻唔同。

```mermaid
classDiagram
    class Deliverable {
        +title
        +wordCount
        +check()
    }
    class LiteratureReview {
        +sources
        +gap
    }
    class Methodology {
        +parameters
        +controls
    }
    class Results {
        +effectSize
        +confidenceInterval
    }
    Deliverable <|-- LiteratureReview
    Deliverable <|-- Methodology
    Deliverable <|-- Results
```

## 詳解 1：將缺口寫成可證偽說話

弱缺口：「現有貼片喺運動時表現唔好。」無場景、無數字、
無得推翻。強缺口：「現有貼片喺步行狀態（4 km/h）sensitivity
跌至 78%，低於臨床篩查可接受嘅 85% 門檻；自適應濾波可以
將佢拉返上 88% 以上。」後者有場景、現況數字、門檻、
介入同預期量級，實驗做完即刻知中唔中。Popper 1959 嘅
證偽原則就係咁用喺專題寫作：主張越冒險，通過檢驗越有價值。

## 詳解 2：p 值唔等於重要性

p 值受樣本數影響：n 夠大，1 個百分點嘅 sensitivity 差異
都可以 p < 0.001，但臨床上毫無意義；n 太細，11 個百分點
嘅真提升都可以 p = 0.08。Cohen 1988 嘅框架要求同時報告
效應量：d = 0.72 屬於中至大效應，配合 CI 先判斷到
「差異大唔大、估計準唔準」。記住一句：顯著性講存在，
效應量講份量，區間講把握。

## 詳解 3：估算你嘅檢定力

用 Deep Dive 1 嘅公式反推：n = 20 配對設計、d = 0.72，
近似 power 約 85% 以上（配對設計效率高）；但如果真實
效應只有 d = 0.4，power 跌至約 40%，陰性結果就無結論可言。
寫法：喺方法章節報告「本初步研究對 d ≥ 0.7 嘅效應有
約 80% power；較小效應需要下一階段 n ≈ 50 確認」。
Button 2013 嘅教訓係，唔報告 power 嘅研究，讀者只能假設
你 power 不足。

## 詳解 4：多重比較嘅實際影響

假設你試咗 20 個參數組合、揀最好嗰個報告 p = 0.004。
未校正門檻 0.05 下「顯著」，Bonferroni 校正門檻
0.0025 下唔顯著。誠實做法有三個：一係報告校正後結果，
二係用留出嘅驗證集（held-out set）確認參數，三係標明
係探索性分析、需要確認性研究。Ioannidis 2005 同
Munafo 2017 都指出，隱瞞分析次數係假發現嘅溫床；
主動交代反而係加分位。

## 詳解 5：靈敏度與特異度嘅臨床代價

Sensitivity 高、specificity 低，意味住漏診少但假警報多。
用 Deep Dive 3 嘅數字：Se 89%、Sp 96%、盛行率 2% 時
PPV 只有約 31%，即約七成陽性警報係假嘅，後果係不必要
嘅跟進檢查、焦慮同醫療成本。篩查工具嘅設計取捨要按
場景定：高風險人群可以接受較多假陽性換取少漏診；
一般人群篩查就必須優先保 specificity。討論章節要寫明
你揀咗邊個取捨、點解。

## 詳解 6：對照組排除咗啲乜

以貼片研究為例：臨床 12 導聯 ECG 作 ground truth，
排除咗「標註本身錯誤」嘅替代解釋；同一受試者靜止同
步行兩種狀態對照，排除咗「個人差異」嘅解釋；開關
自適應濾波嘅配對比較，排除咗「訊號本身變好」嘅解釋。
未排除嘅包括：出汗同黏附力下降嘅影響、老年皮膚阻抗
差異、跑步等更劇烈偽影。將「已排除」同「未排除」
分開列，係討論章節最有說服力嘅寫法。

## 詳解 7：證明無揀櫻桃式引用

三招：一、報告搜尋策略（資料庫、關鍵字、日期範圍）；
二、報告篩選數字（搜到幾多、排除幾多、理由係乜），
即 Page 2021 PRISMA 流程圖嘅簡化版；三、主動引用同你
結論唔同方向嘅研究，並解釋點解你嘅場景唔同。
評審唔怕你引用反方證據，怕你扮睇唔到。Glass 1976
開創 meta-analysis 嘅精神正係：全部證據一齊睇，
唔好憑印象揀。

## 詳解 8：結果同假設相反點寫

三步：一、照直報告數字，唔好改假設遷就結果
（事後改假設叫 HARKing，係學術不端嘅邊緣行為）；
二、提出可檢驗嘅解釋，例如「濾波喺步行頻率同心率
接近時誤刪 QRS 波群」，並俾支持證據；三、設計
跟進實驗驗證解釋。陰性結果寫得好，顯示嘅研究成熟度
唔輸陽性結果；評審見慣咗「一切如預期」嘅專題，
反而對誠實嘅失敗分析印象深刻。

## 詳解 9：簡報刪減準則

準則係「刪走之後論證鏈會唔會斷」。必須留：問題數字、
缺口一句、假設原文、方法流程圖、主要結果圖、限制、
結論。優先刪：文獻逐篇介紹、次要結果、方法細節
（放後備 slide）、重複嘅背景。15 分鐘、10–15 張 slide
嘅硬約束下，每張 slide 只承載一個訊息，標題寫結論
唔寫類別。彩排計時至少兩次，超時就刪內容，唔好加速講。

## 詳解 10：預備最脆弱嘅一句

先自己搵出結論入面證據最薄弱嘅主張——通常係由初步結果
推廣到臨床場景嗰句。預備三層回應：一、承認證據邊界
（n、人群、場景）；二、俾數字（CI 有幾闊、power 有幾多）；
三、俾驗證計劃（下一階段樣本數同設計）。答問 rubric 佔
15 分，評審問尖銳問題唔係要你即場贏，係要睇你知唔知
自己證據嘅邊界喺邊。承認未知加俾方案，永遠高分過
死撐一個超出數據嘅結論。

## Final Submission Checklist 最終提交清單

### Before You Submit 提交前

- [ ] All files named correctly 檔案命名正確
- [ ] Word count within range 字數喺範圍內
  （綜述 3,000–5,000；方法 1,000–1,500；結果 500–1,000；
  討論 500–1,000）
- [ ] References in consistent format 參考文獻格式統一，
  綜述至少 20 篇
- [ ] Figures high resolution (300 dpi) 圖表高解像度
- [ ] Tables properly formatted 表格格式正確，有標題同單位
- [ ] Spell-checked 已校對拼寫同數字
- [ ] Peer review completed 已完成同儕互評
- [ ] Advisor feedback incorporated 已回應導師意見
- [ ] 統計清單五項全部做到（描述統計、檢定、效應量、
  多重比較、置信區間）
- [ ] 簡報彩排計時兩次，15 分鐘內完成，後備 slide 就緒

### File Naming 檔案命名

```text
W23_Capstone_Sprint/
├── deliverables/
│   ├── W23_Literature_Review_Draft.pdf
│   ├── W23_Methodology_Draft.pdf
│   ├── W23_Preliminary_Results_Draft.pdf
│   ├── W23_Discussion_Draft.pdf
│   ├── W23_Presentation_Draft.pdf
│   └── W23_Figures/
│       ├── fig1_*.png
│       └── fig2_*.png
└── code/
    └── [your code files]
```

## 本週時間分配建議 Time Budget

| 任務 Task | 建議時數 Hours | 產出 Output |
|---|---|---|
| 文獻綜述定稿 Literature review | 6–8 | 3,000–5,000 words |
| 方法草稿 Methodology | 3–4 | 1,000–1,500 words |
| 結果整理同製圖 Results and figures | 4–5 | 500–1,000 words + 3–5 圖 |
| 討論草稿 Discussion | 2–3 | 500–1,000 words |
| 簡報同彩排 Slides and rehearsal | 3–4 | 10–15 slides，計時兩次 |
| 互評同修訂 Peer review | 2 | 回應全部意見 |

順序建議：先結果同圖，後討論，再綜述同方法對齊，最後簡報。
原因係結果數字係成條證據鏈嘅錨：數字定咗，討論嘅詮釋、
綜述嘅缺口措辭、簡報嘅標題先有得對齊；倒轉做就會出現
五份文件數字唔一致嘅低級錯誤，答辯時最傷。

## 參考學者與文獻 Scholars Cited

- Popper 1959 — 證偽主義，假設必須可被推翻。
- Glass 1976 — meta-analysis 嘅開創，系統整合全部證據。
- Altman 1986 — 同 Bland 提出一致性分析，取代單靠相關係數。
- Cohen 1988 — 效應量與檢定力分析嘅標準框架。
- Ioannidis 2005 — 假發現點解常見：先驗、power、自由度。
- Button 2013 — 低檢定力研究嘅系統性高估問題。
- Munafo 2017 — 可重現性改革：預先登記與完整報告。
- Page 2021 — PRISMA 2020 系統性綜述報告指引。

交齊五份交付物，唔代表專題完成，代表專題第一次以完整形態
接受審查。將評審嘅問題當成下一輪實驗嘅設計輸入，
就係 Week 23 之後真正嘅研究者工作。
