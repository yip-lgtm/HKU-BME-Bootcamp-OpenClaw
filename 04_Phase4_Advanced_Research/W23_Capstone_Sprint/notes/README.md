# 第23週：畢業專題衝刺——從證據缺口到可辯護的工程論證 Week 23: Capstone Sprint — From Evidence Gap to a Defensible Engineering Argument

> **Week**: 23 of 24 | **Phase**: 4 (Advanced Research) | **Purpose**: Complete the capstone project — literature review, methodology, preliminary results, discussion

本章是二十四週生物醫學工程訓練的第二十三週，屬於第四階段「進階研究」。它的任務不是再學一項孤立技術，而是把文獻回顧、方法設計、初步結果與討論組裝成一份完整草稿，使讀者能沿著一條可追溯的證據鏈，判斷你的問題是否重要、方法是否足以回答問題、結果是否支持結論，以及結論的邊界究竟在哪裏。衝刺一詞容易令人誤以為速度本身就是價值；真正的專題衝刺恰恰相反，它要求在有限時間內作出取捨，凍結研究問題，停止無止境地擴張範圍，並把每一個主張的證據強度寫得誠實而清楚。

This chapter is Week 23 of a twenty-four-week biomedical engineering programme and belongs to Phase 4, Advanced Research. Its task is not to learn one more isolated technique, but to assemble the literature review, methodology, preliminary results, and discussion into a complete draft through which a reader can follow a traceable chain of evidence and judge whether your question matters, whether your method can answer it, whether your results support your conclusion, and where the boundary of that conclusion lies. The word sprint can misleadingly suggest that speed itself is the value; a real capstone sprint does the opposite, requiring choices under time pressure, freezing the research question, stopping endless scope expansion, and stating the strength of evidence behind every claim honestly and clearly.

一份優秀的畢業專題並不等於一個「成功」的裝置、演算法或材料。實驗可能得到陰性結果，樣本量可能不足，原型可能只在狹窄條件下運作；這些都不必然使專題失敗。真正失敗的是論證斷裂：文獻指出甲問題，方法卻量測乙現象，結果呈現丙指標，討論又宣稱丁臨床效益。評審最先檢查的往往不是新穎性，而是這種對齊關係——問題、假設、操作化定義、對照、主要結果與結論是否指向同一個可檢驗的命題。

An excellent capstone is not synonymous with a "successful" device, algorithm, or material. An experiment may yield a negative result, the sample size may be insufficient, and a prototype may work only under narrow conditions; none of these necessarily makes the project a failure. Real failure is a broken argument: the literature identifies problem A, the method measures phenomenon B, the results present metric C, and the discussion then claims clinical benefit D. Examiners usually check alignment before novelty — whether the question, hypothesis, operational definitions, controls, primary outcome, and conclusion all point to the same testable proposition.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 操作性定義 Operational meaning | 常見誤用 Common misuse |
|---|---|---|---|
| 證據缺口 | Evidence gap | 現有文獻尚未回答、且值得回答的具體未知 | 把「很少人做」當成重要性證明 |
| 研究問題 | Research question | 可由數據回答的具體問題 | 寫成宏大願景而非可檢驗問題 |
| 假設 | Hypothesis | 對方向或關係的事先預測 | 看完結果後才改寫預測 |
| 主要結果 | Primary outcome | 事先指定、用來判斷成敗的核心指標 | 從多個指標中挑最漂亮的一個 |
| 對照 | Control | 提供反事實比較基準的條件 | 只有處理組而無比較基準 |
| 陰性對照 | Negative control | 無處理或無樣本時應無效應的條件 | 與空白樣本概念混淆 |
| 陽性對照 | Positive control | 已知標準應產生預期效應的條件 | 用它代替臨床參考標準 |
| 效度 | Validity | 量測或推論是否真的對應目標構念 | 只報精密度而忽略偏差 |
| 可重現性 | Reproducibility | 他人依方法能重做並得到相容結果 | 只寫設備名稱不寫參數 |
| 效應量 | Effect size | 差異或關聯的實際大小 | 只報 p 值不報大小與不確定性 |
| 信賴區間 | Confidence interval | 與數據相容的參數值範圍 | 把區間誤讀為真值概率陳述的簡化版 |
| 混雜因素 | Confounder | 同時影響暴露與結果的第三變量 | 把所有共變量無條件放入模型 |
| 外在效度 | External validity | 結論可推廣到目標情境的程度 | 由細胞結果直接推論病人效益 |
| 技術驗證 | Technical validation | 方法或裝置本身是否按規格運作 | 把台架成功等同臨床成功 |
| 生物驗證 | Biological validation | 效應在生物系統中是否有意義 | 忽略物種與模型差異 |
| 臨床驗證 | Clinical validation | 在目標人群與流程中是否成立 | 以健康志願者結果代替病人證據 |
| 綜合 | Synthesis | 比較、整合並評價多項研究 | 逐篇摘要而無跨研究判斷 |
| 限制 | Limitation | 削弱推論強度的具體條件 | 用套話代替針對本研究的分析 |
| 預先註冊 | Preregistration | 在看結果前公開記錄設計與分析 | 誤以為註冊能保證設計正確 |
| 可追溯性 | Traceability | 主張能回溯到數據、版本與決策紀錄 | 圖表與原始數據脫節 |

上表最重要的訊息是，每個概念都必須落到操作層面。說「我們驗證了系統」並不足夠；你必須說明驗證的是感測器準確度、細胞反應，還是病人結局。說「結果顯著」也不足夠；你必須說明差異有多大、不確定性多寬、與事先指定的最小重要差異相比如何。專題寫作的專業性，正體現在把抽象名詞轉換成可量測、可比較、可反駁的陳述。

The most important message of the table is that every concept must be brought down to an operational level. Saying "we validated the system" is insufficient; you must state whether you validated sensor accuracy, a cellular response, or a patient outcome. Saying "the result was significant" is also insufficient; you must state how large the difference is, how wide its uncertainty is, and how it compares with a prespecified minimum important difference. Professionalism in capstone writing lies precisely in converting abstract nouns into statements that can be measured, compared, and refuted.

## 工程專題生命週期 The Engineering Project Lifecycle

原課程把完整工程專題分為五個階段：文獻回顧、設計與方法、實施、分析與討論、溝通。文獻回顧負責辨識缺口、整理最新進展並形成研究問題或假設；設計與方法包括概念設計、實驗計劃、對照與驗證，以及安全與倫理；實施涵蓋數據收集、原型製作或程式開發與初步結果；分析與討論處理數據詮釋、限制與未來方向；溝通則以書面報告與口頭報告完成。這五階段表面上是線性流程，實際上卻是反覆回饋的循環：初步結果可能暴露文獻理解的錯誤，方法限制可能迫使研究問題收窄，討論中的機制解釋也可能指出下一輪實驗的關鍵對照。

The original curriculum divides a complete engineering project into five stages: literature review; design and methodology; implementation; analysis and discussion; and communication. The literature review identifies the gap, organises the state of the art, and forms research questions or hypotheses; design and methodology cover conceptual design, the experimental plan, controls and validation, and safety and ethics; implementation includes data collection, prototype fabrication or code development, and preliminary results; analysis and discussion address data interpretation, limitations, and future directions; and communication is completed through the written report and oral presentation. These five stages look linear on the surface but are in fact a feedback loop: preliminary results may expose errors in your reading of the literature, methodological constraints may force the question to narrow, and mechanistic interpretation in the discussion may identify the critical control for the next experiment.

```mermaid
flowchart LR
    A[Literature Review<br/>Gap and state of the art] --> B[Design and Methodology<br/>Controls, validation, ethics]
    B --> C[Implementation<br/>Data, prototype, code]
    C --> D[Analysis and Discussion<br/>Interpretation and limits]
    D --> E[Communication<br/>Report and presentation]
    D -.->|revise question| A
    C -.->|revise method| B
    E -.->|examiner feedback| D
```

把生命週期理解為循環，並不意味著可以在衝刺週隨意推翻一切。恰恰因為回饋是真實的，你更需要版本控制與決策紀錄：哪一天凍結了主要結果，哪一次試驗後修改了納入標準，哪個分析是探索性的、哪個是確認性的。沒有紀錄的迭代看起來像事後挑選；有紀錄的迭代則是工程學習。兩者的科學價值完全不同，即使最後的圖表一模一樣。

Understanding the lifecycle as a loop does not mean everything may be overturned during sprint week. Precisely because feedback is real, you need version control and a decision log: on what date the primary outcome was frozen, after which pilot the inclusion criteria changed, and which analysis is exploratory versus confirmatory. Iteration without a record looks like post hoc selection; iteration with a record is engineering learning. Their scientific value differs completely, even if the final figures look identical.

衝刺週的時間分配應服從風險，而非服從章節長度。最先處理的是可能推翻整份報告的風險：主要結果的數據是否完整，對照是否成立，統計方法是否與數據結構相符，圖表數字能否回溯到原始檔案。其次才是文字潤飾。許多學生花數小時調整標題字體，卻在提交前才發現樣本數在方法、結果與圖注中三處不一致；這種不一致對評審信任的損害，遠大於一句不夠優美的英文。

Time allocation in sprint week should follow risk, not chapter length. Handle first the risks that could overturn the whole report: whether primary-outcome data are complete, whether controls hold, whether the statistical method matches the data structure, and whether numbers in figures trace back to raw files. Text polishing comes second. Many students spend hours adjusting heading fonts, only to discover before submission that the sample size differs across the methods, results, and figure caption; such inconsistency damages examiner trust far more than one inelegant English sentence.

```mermaid
gantt
    title Capstone Sprint Week Risk-First Plan
    dateFormat  YYYY-MM-DD
    section Evidence
    Freeze question and primary outcome :a1, 2026-01-05, 1d
    Audit data and controls             :a2, after a1, 1d
    section Writing
    Results figures and tables          :b1, after a2, 2d
    Discussion and limitations          :b2, after b1, 1d
    section Quality
    Cross-check numbers and references  :c1, after b2, 1d
    Rehearse oral defence               :c2, after c1, 1d
```


## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：論證是一條鏈，而非一堆章節 Mental Model 1: An Argument Is a Chain, Not a Pile of Chapters

第一個心智模型把專題看成一條承重鏈：臨床或工程問題的重要性，連接到文獻缺口；缺口連接到研究問題；問題連接到假設與主要結果；主要結果連接到對照與量測方法；數據連接到統計推論；推論最後才連接到討論與應用主張。鏈條的強度由最弱一環決定。文獻回顧寫得再博學，如果量測工具測的不是假設中的構念，整條鏈仍然斷裂；統計再精密，如果樣本來自錯誤人群，結論也不能自動跳到目標病人身上。

The first mental model treats the capstone as a load-bearing chain: the importance of the clinical or engineering problem connects to the literature gap; the gap connects to the research question; the question connects to the hypothesis and primary outcome; the primary outcome connects to controls and measurement; data connect to statistical inference; and inference finally connects to discussion and application claims. The chain is only as strong as its weakest link. However erudite the literature review, if the instrument does not measure the construct in the hypothesis, the chain still breaks; however sophisticated the statistics, if the sample comes from the wrong population, the conclusion cannot automatically jump to the target patients.

這個模型提供一個實用的自檢方法：把報告每一章的最後一句與下一章的第一句並排閱讀，檢查它們是否完成交接。文獻回顧結尾若說「尚不清楚某材料在動態負荷下的降解行為」，方法章開頭就應直接交代如何施加動態負荷、如何量測降解、與何種對照比較。結果章若報告降解速率，討論就必須回應那個速率是否支持原假設，而不是轉去談市場前景。交接失敗之處，通常就是評審追問之處。

This model yields a practical self-check: place the last sentence of each chapter beside the first sentence of the next and ask whether the handover succeeds. If the literature review ends by saying that a material's degradation under dynamic loading remains unclear, the methods chapter should immediately state how dynamic loading is applied, how degradation is measured, and against which control it is compared. If the results report a degradation rate, the discussion must address whether that rate supports the original hypothesis, not wander off to market prospects. Where handovers fail is usually where examiners probe.

### 心智模型 2：對照是反事實的工程化 Mental Model 2: A Control Is an Engineered Counterfactual

第二個心智模型把對照理解為「如果沒有你的介入，會發生什麼」的工程化版本。陰性對照回答背景訊號有多大，陽性對照回答系統在已知有效時能否偵測到效應，基線量測回答同一單位處理前的狀態，參考標準則回答你的方法與現行做法相比如何。原課程列出的四類對照——陰性、陽性、基線與參考——不是禮儀清單，而是四種不同的反事實問題；缺少哪一種，你就無法排除哪一類替代解釋。

The second mental model understands a control as an engineered version of the question, "What would have happened without your intervention?" A negative control answers how large the background signal is, a positive control answers whether the system can detect an effect when one is known to exist, a baseline measurement answers the pre-treatment state of the same unit, and a reference standard answers how your method compares with current practice. The four control types listed in the original curriculum — negative, positive, baseline, and reference — are not a ceremonial checklist but four different counterfactual questions; whichever one is missing, the corresponding class of alternative explanation cannot be excluded.

在生物醫學工程中，替代解釋尤其豐富：細胞增殖可能來自培養基批次而非支架材料，演算法準確率可能來自資料洩漏而非真實訊號，裝置輸出改善可能來自操作者學習效應而非設計改良。對照設計的藝術，是在資源有限時優先排除最 plausible、最能推翻結論的替代解釋，而不是機械地堆疊所有可能的對照。討論章應明說哪些替代解釋已被排除、哪些仍然存在；這種坦白不會削弱報告，反而顯示你理解自己的證據。

In biomedical engineering, alternative explanations are especially plentiful: cell proliferation may come from a medium batch rather than the scaffold material, algorithm accuracy may come from data leakage rather than real signal, and improved device output may come from operator learning rather than a design change. The art of control design is to prioritise, under limited resources, excluding the most plausible alternatives that could overturn the conclusion, rather than mechanically stacking every possible control. The discussion should state explicitly which alternatives have been excluded and which remain; such candour does not weaken the report but shows that you understand your own evidence.

### 心智模型 3：不確定性是結果的一部分 Mental Model 3: Uncertainty Is Part of the Result

第三個心智模型要求把每個數字看成「估計值加不確定性」，而非真理的直接呈現。原課程要求初步結果報告平均值、標準差與樣本數，圖表帶誤差棒，並同時呈現統計檢定與效應量；這背後的道理是，兩個平均值之差若沒有離散程度與樣本數，讀者根本無法判斷它是否超出噪聲。p 值回答的是在虛無假設下數據有多不尋常，效應量回答差異有多大，信賴區間回答哪些參數值與數據相容；三者回答不同問題，不能互相替代。

The third mental model requires every number to be seen as "an estimate plus uncertainty," not a direct presentation of truth. The original curriculum requires preliminary results to report mean, standard deviation, and sample size, plots with error bars, and both statistical tests and effect sizes; the reasoning is that a difference between two means, without dispersion and sample size, gives the reader no way to judge whether it exceeds noise. A p-value answers how unusual the data would be under the null hypothesis, an effect size answers how large the difference is, and a confidence interval answers which parameter values are compatible with the data; the three answer different questions and cannot substitute for one another.

$$d = \frac{\bar{x}_1 - \bar{x}_2}{s_p}, \qquad s_p = \sqrt{\frac{(n_1-1)s_1^2 + (n_2-1)s_2^2}{n_1+n_2-2}}$$

上式是 Cohen 標準化平均差的常見形式，其中分子是兩組平均差，分母是合併標準差。Cohen (1988) 提出的效應量框架提醒研究者，統計顯著與實務重要是兩回事：大樣本可以把微不足道的差異推到顯著，小樣本也可能讓重要差異停留在不顯著。專題報告若只寫「p 小於 0.05」，等於只報告了證據的門檻，卻隱瞞了效應的規模；評審自然會追問，這個差異對病人、使用者或工程規格究竟意味著什麼。

The equation above is the common form of Cohen's standardised mean difference, where the numerator is the difference between two group means and the denominator is the pooled standard deviation. The effect-size framework of Cohen (1988) reminds researchers that statistical significance and practical importance are different things: a large sample can push a trivial difference to significance, while a small sample can leave an important difference non-significant. A capstone that reports only "p less than 0.05" reports a threshold of evidence while concealing the size of the effect; examiners will naturally ask what that difference means for patients, users, or engineering specifications.

$$n \approx \frac{2\left(z_{1-\alpha/2} + z_{1-\beta}\right)^2 \sigma^2}{\Delta^2}$$

上式給出兩組平均比較的近似樣本量關係：所需樣本數隨變異數增大而增加，隨希望偵測的最小差異 Δ 的平方增大而急劇減少。這條關係解釋了衝刺週最常見的困境——初步研究往往只能偵測很大的效應，因此「不顯著」多半只代表證據不足，而非效應不存在。把這一點寫進討論，比用「趨勢顯示」之類的模糊語言粉飾結果要誠實得多，也更能為下一階段的樣本量計算鋪路。

The equation above gives the approximate sample-size relationship for comparing two means: the required sample size grows with variance and falls sharply with the square of the minimum difference Δ one wishes to detect. This relationship explains the most common sprint-week dilemma — preliminary studies can usually detect only large effects, so "non-significant" mostly means insufficient evidence, not absence of an effect. Stating this in the discussion is far more honest than decorating results with vague language such as "the trend suggests," and it paves the way for sample-size calculation in the next phase.

### 心智模型 4：驗證有層級，不能跳級宣稱 Mental Model 4: Validation Has Levels; Do Not Claim Across Levels

第四個心智模型來自原課程的三層驗證：技術驗證問方法是否運作，生物驗證問效應在生物系統中是否有意義，臨床驗證問它能否轉化到真實人群與流程。三層之間是必要而非充分的關係：感測器在台架上準確，不保證它在組織中穩定；細胞實驗有效，不保證動物或人體中安全有效；健康志願者可用，也不保證病房流程中可行。每一層的證據只能支持該層的主張，跨層宣稱必須標明為推測並說明橋接假設。

The fourth mental model comes from the curriculum's three validation levels: technical validation asks whether the method works, biological validation asks whether the effect is meaningful in a biological system, and clinical validation asks whether it translates to real populations and workflows. The levels are necessary but not sufficient for one another: a sensor accurate on the bench is not guaranteed stable in tissue; a cell experiment that works does not guarantee safety or efficacy in animals or humans; usability in healthy volunteers does not guarantee feasibility in a ward workflow. Evidence at each level supports claims only at that level, and cross-level claims must be labelled as speculation with their bridging assumptions stated.

```mermaid
stateDiagram-v2
    [*] --> Technical: bench specification met
    Technical --> Biological: effect in cells or tissue
    Biological --> Clinical: patient and workflow evidence
    Technical --> [*]: fail and redesign
    Biological --> Technical: mechanism unclear
    Clinical --> Biological: subgroup harm signal
```

這個模型也解釋了為何不同專題類型的方法框架不同。原課程列舉：組織工程需要細胞培養、支架製作、表徵與動物模型；生物材料需要合成、力學測試、降解研究與體外試驗；訊號處理需要演算法開發、驗證數據集與效能指標；計算專題需要模型、模擬與實驗驗證；裝置設計需要電腦輔助設計、原型、台架測試與可用性測試。方法清單的差異，本質上是各領域「在哪一層驗證、用什麼證據」的差異。

This model also explains why method frameworks differ by project type. The original curriculum lists: tissue engineering requires cell culture, scaffold fabrication, characterisation, and an animal model; biomaterials require synthesis, mechanical testing, degradation studies, and in vitro assays; signal processing requires algorithm development, validation datasets, and performance metrics; computational projects require modelling, simulation, and experimental validation; and device design requires computer-aided design, prototyping, bench testing, and usability testing. Differences in method lists are, in essence, differences in which validation level each field addresses and with what evidence.

### 心智模型 5：寫作是最後一次實驗 Mental Model 5: Writing Is the Final Experiment

第五個心智模型把寫作視為一次檢驗，而非事後的包裝。當你被迫把方法寫到他人可以重做時，你會發現自己其實沒有記錄關鍵參數；當你被迫為圖表寫一句結論式標題時，你會發現數據支持的主張比你原先想像的弱；當你被迫在討論中逐一回應假設時，你會發現某個假設從未被真正檢驗。寫作暴露的這些裂縫，正是衝刺週最有價值的發現，因為它們在提交前仍可修補，或至少可以誠實標示。

The fifth mental model treats writing as a test, not as after-the-fact packaging. When forced to write methods so that others can replicate them, you discover that key parameters were never recorded; when forced to give a figure a one-sentence conclusory title, you discover that the data support a weaker claim than you imagined; when forced to address each hypothesis in the discussion, you discover that one hypothesis was never truly tested. The cracks that writing exposes are the most valuable discoveries of sprint week, because before submission they can still be repaired, or at least honestly labelled.

因此，原課程的寫作清單——標題清楚、摘要涵蓋各節、每段一個主旨、術語首次出現時定義、偏好主動語態、圖表皆在正文引用、引文完整、方法可重現、限制被承認、統計恰當、單位一致、參考文獻準確、無抄襲——不應被當成格式儀式。它其實是一張診斷表：每一項不合格，都對應一種論證缺陷。摘要涵蓋不了的章節，通常是尚未想清楚的章節；正文從未引用的圖，通常是與問題無關的圖。

The curriculum's writing checklist — a clear title, an abstract covering all sections, one main idea per paragraph, terms defined at first use, preference for active voice, all figures referenced in text, complete citations, replicable methods, acknowledged limitations, appropriate statistics, consistent units, accurate references, and no plagiarism — should therefore not be treated as a formatting ritual. It is a diagnostic sheet: each failed item corresponds to a defect in the argument. A section the abstract cannot cover is usually a section not yet thought through; a figure never referenced in the text is usually a figure irrelevant to the question.


## 文獻回顧：從摘要堆疊到綜合判斷 Literature Review: From Stacked Summaries to Synthesis

原課程建議文獻回顧包含引言、主體、缺口辨識與研究問題四部分。引言交代問題背景與重要性、回顧範圍及章節組織；主體可按主題或時間組織，其中主題式組織被推薦給大多數專題；缺口辨識回答什麼尚不知道、哪些方法曾失敗、為何值得解決；研究問題則必須具體、可檢驗，並附帶有預測的清楚假設。這個結構的內在邏輯是逐步收窄：從廣闊領域出發，經過對現有方法的比較評價，最後收束到一個你的專題能夠回答的問題。

The original curriculum recommends that the literature review contain four parts: introduction, body, gap identification, and research questions. The introduction sets out the context and importance of the problem, the scope of the review, and the organisation of the section; the body may be organised thematically or chronologically, with thematic organisation recommended for most projects; gap identification answers what is not known, which approaches have failed, and why the problem is worth solving; and research questions must be specific and testable, with clear hypotheses carrying predictions. The internal logic is progressive narrowing: starting from a broad field, passing through comparative evaluation of existing approaches, and converging finally on a question your project can answer.

主題式組織之所以通常優於時間式，是因為它強迫作者作比較。原課程給出的主題骨架是：先談問題背景，再談現行方法，接著談現行方法的限制，最後提出你的解決框架。按年份逐篇介紹論文，讀者得到的是編年史；按主題組織，讀者得到的是一張地圖——哪些方法在準確度上領先、哪些在成本或侵入性上占優、哪些結論彼此矛盾、矛盾可能源於人群、量測或設計的何種差異。Hart (1998) 對文獻回顧的要求正是如此：回顧是對知識狀態的論證，而非閱讀清單的展示。

Thematic organisation is usually superior to chronological organisation because it forces comparison. The thematic skeleton given in the curriculum is: background on the problem first, then current approaches, then limitations of current approaches, and finally your proposed solution framework. Introducing papers year by year gives the reader a chronicle; organising by theme gives the reader a map — which approaches lead on accuracy, which win on cost or invasiveness, which findings contradict each other, and whether contradictions may stem from differences in population, measurement, or design. This is exactly the demand Hart (1998) places on the literature review: a review is an argument about the state of knowledge, not a display of a reading list.

綜合與摘要的差別，可以用一句話檢驗：刪去某段引文後，你的論點是否仍然成立。若段落只是「甲研究發現 X，乙研究發現 Y」，那是摘要；若段落指出「甲與乙的差異可由量測時機解釋，因此本專題把時機固定並作為共變量」，那才是綜合。Webster (2002) 與 Watson (2002) 在資訊系統領域提出的「概念為中心」回顧方法同樣強調，應圍繞概念而非作者組織文獻；這個原則移植到生物醫學工程完全成立，因為評審關心的是概念之間的關係，而非你讀過多少篇論文。

The difference between synthesis and summary can be tested with one question: if a cited passage were deleted, would your argument still stand? A paragraph that merely says "Study A found X and Study B found Y" is summary; a paragraph that points out "the difference between A and B is explained by measurement timing, so this project fixes timing and treats it as a covariate" is synthesis. The concept-centric review method proposed by Webster (2002) and Watson (2002) in information systems likewise insists that literature be organised around concepts rather than authors; the principle transfers fully to biomedical engineering, because examiners care about relationships among concepts, not about how many papers you have read.

缺口辨識是最容易被寫弱的一節。弱缺口只說「相關研究很少」；強缺口則指出一個具體的未知，並說明它為何阻礙決策。例如，「尚無研究在動態負荷下量測此支架的降解」是事實陳述；「因此設計者無法預測植入後六週的力學支撐，臨床試驗的納入標準無從制定」才把未知連接到後果。缺口還應包括失敗的方法：哪些路徑已被嘗試並被證據排除，你的方法如何避開同樣的失敗模式。只報喜不報憂的文獻回顧，會讓評審懷疑你是否選擇性閱讀。

Gap identification is the section most easily written weakly. A weak gap merely says "few studies exist"; a strong gap names a specific unknown and explains why it blocks a decision. For example, "no study has measured this scaffold's degradation under dynamic loading" is a factual statement; "designers therefore cannot predict mechanical support six weeks after implantation, and trial inclusion criteria cannot be set" connects the unknown to its consequence. The gap should also include failed approaches: which paths have been tried and excluded by evidence, and how your method avoids the same failure mode. A literature review that reports only good news makes examiners suspect selective reading.

```mermaid
mindmap
  root((Literature Review))
    Introduction
      Context and importance
      Scope
      Organisation
    Thematic Body
      Problem background
      Current approaches
      Limitations
      Proposed framework
    Gap
      Unknowns
      Failed approaches
      Why it matters
    Questions
      Testable questions
      Hypotheses with predictions
```

研究問題的品質決定整個專題的上限。好的問題包含人群或系統、介入或暴露、比較基準、結果指標與時間範圍五個要素；缺任何一個，方法章就被迫臨場發明。假設則要在問題之上再加方向預測與機制理由：「我們預期處理組的細胞活性高於對照，因為材料表面粗糙度提高了蛋白吸附」遠勝於「我們研究材料對細胞的影響」。前者可以被數據推翻，後者無論結果如何都能宣稱成功——而一個不可能失敗的假設，也不可能真正成功。

The quality of the research question sets the ceiling for the whole project. A good question contains five elements: population or system, intervention or exposure, comparison, outcome measure, and time frame; if any is missing, the methods chapter is forced to improvise. A hypothesis adds a directional prediction and a mechanistic rationale on top of the question: "we expect higher cell viability in the treatment group because surface roughness increases protein adsorption" is far stronger than "we study the effect of the material on cells." The former can be refuted by data, while the latter can claim success whatever happens — and a hypothesis that cannot fail cannot truly succeed either.

## 方法設計：讓他人能重做，讓結論能站立 Methodology Design: Replicable Methods, Standing Conclusions

方法章的雙重任務是可重現性與可辯護性。可重現性要求材料、設備參數、樣本處理、納入與排除標準、隨機化與盲法、數據處理流程都寫到他人能重做的程度；可辯護性要求每個關鍵選擇都有理由——為何選這個對照、這個時間點、這個統計模型。原課程警告方法描述含糊、細節缺失是常見錯誤；其代價不只是扣分，而是讀者無法判斷結果究竟來自你的介入，還是來自未記錄的程序差異。

The methods chapter has a dual task: reproducibility and defensibility. Reproducibility requires materials, equipment parameters, sample handling, inclusion and exclusion criteria, randomisation and blinding, and data-processing steps to be written so that others can repeat the work; defensibility requires every key choice to carry a reason — why this control, this time point, this statistical model. The curriculum warns that vague method descriptions with missing details are a common mistake; the cost is not merely lost marks, but that readers cannot judge whether results came from your intervention or from unrecorded procedural differences.

不同專題類型的方法框架已在前文列出；衝刺週要檢查的是框架與問題的匹配。訊號處理專題若只報訓練集準確率，等於沒有驗證；計算專題若只有模擬而無實驗對照，結論只能停留在模型內部；裝置專題若只有台架數據而無可用性評估，人因風險便完全未被觸及；生物材料專題若只有合成表徵而無降解與體外試驗，生物學主張便無從談起。匹配檢查的問法很簡單：我的主要主張屬於哪一層驗證，我的方法是否在那一層產生了證據。

Method frameworks for different project types were listed earlier; sprint week checks the match between framework and question. A signal-processing project reporting only training-set accuracy has effectively no validation; a computational project with simulation but no experimental comparison can conclude only within the model; a device project with bench data but no usability evaluation leaves human-factors risk untouched; a biomaterials project with only synthesis characterisation and no degradation or in vitro work cannot support biological claims. The matching check is simple to ask: at which validation level does my main claim sit, and did my method generate evidence at that level?

```mermaid
flowchart TD
    Q[Research question] --> T{Project type}
    T -->|Tissue engineering| A[Cell culture, scaffold, characterisation, animal model]
    T -->|Biomaterials| B[Synthesis, mechanics, degradation, in vitro assays]
    T -->|Signal processing| C[Algorithm, validation dataset, metrics]
    T -->|Computational| D[Model, simulation, experimental validation]
    T -->|Device design| E[CAD, prototype, bench test, usability]
    A --> V[Controls and validation level]
    B --> V
    C --> V
    D --> V
    E --> V
```

安全與倫理不是方法章末尾的裝飾段落。涉及人體數據、動物實驗、病原或輻射的工作，必須交代審批狀態、知情同意、數據去識別化與風險控制；即使是純計算專題，也應討論數據來源的授權與偏差風險。評審對倫理段落的閱讀方式是檢查你是否理解自己工作的風險結構；一句「本研究無倫理問題」在涉及病人數據時反而是最危險的回答，因為它顯示作者沒有想過問題。

Safety and ethics are not a decorative paragraph at the end of the methods chapter. Work involving human data, animal experiments, pathogens, or radiation must state approval status, informed consent, data de-identification, and risk controls; even a purely computational project should discuss data-source licensing and bias risk. Examiners read the ethics paragraph to check whether you understand the risk structure of your own work; the sentence "this study has no ethical issues" is the most dangerous answer when patient data are involved, because it shows the author never thought about the question.

統計方法的選擇應由數據結構決定，而非由軟件預設決定。重複量測需要處理同一單位內的相關性，巢狀數據（例如多個細胞來自同一培養皿）需要承認有效樣本數小於量測數，二元結果與連續結果需要不同的模型，多重比較需要說明錯誤率控制策略。把每個細胞當成獨立樣本，是生物醫學工程學生最常見的偽重複錯誤之一；它會人為縮小標準誤，製造出不存在的顯著性。方法章寫明分析單位，是防止這類錯誤的第一道防線。

The choice of statistical method should be determined by data structure, not software defaults. Repeated measures require handling correlation within the same unit, nested data (for example, many cells from one culture dish) require acknowledging that the effective sample size is smaller than the number of measurements, binary and continuous outcomes require different models, and multiple comparisons require a stated error-rate strategy. Treating every cell as an independent sample is one of the most common pseudoreplication errors among biomedical engineering students; it artificially shrinks standard errors and manufactures significance that does not exist. Stating the unit of analysis in the methods chapter is the first line of defence against such errors.

$$\mathrm{DEFF} = 1 + (m-1)\rho, \qquad n_{\mathrm{eff}} = \frac{n}{\mathrm{DEFF}}$$

上式是群聚設計效應的常見表達：當每個群聚有 m 個量測、群內相關係數為 ρ 時，有效樣本數會被設計效應除小。即使 ρ 只有 0.1，m 為 50 時設計效應也接近 6，意味著五百個細胞量測的資訊量只相當於約八十多個獨立觀測。理解這條公式，就能理解為何「我們量了上千個細胞」不能替代「我們有足夠的獨立重複」；專題的說服力來自獨立重複的數目與品質，而非量測總數的堆疊。

The equation above is the common expression for the cluster design effect: when each cluster contains m measurements with intracluster correlation ρ, the effective sample size is divided by the design effect. Even with ρ of only 0.1, m of 50 gives a design effect near 6, meaning five hundred cell measurements carry information equivalent to only about eighty-odd independent observations. Understanding this formula explains why "we measured thousands of cells" cannot substitute for "we have enough independent replicates"; a capstone's persuasiveness comes from the number and quality of independent replicates, not from stacking total measurements.


## 初步結果：先描述，後推論 Preliminary Results: Describe First, Infer Second

原課程把定量結果的呈現分為四步：描述統計（平均值、標準差、樣本數）、帶誤差棒的視覺化、恰當的統計檢定、以及代表實務意義的效應量。這個順序本身就是一種紀律：先讓讀者看見數據的形狀與離散程度，再談推論。直接跳到 p 值的結果章，剝奪了讀者判斷異常值、偏態與天花板效應的機會；一張帶原始數據點的圖，往往比三個檢定更能揭示真相。

The curriculum divides quantitative results presentation into four steps: descriptive statistics (mean, standard deviation, sample size), visualisation with error bars, appropriate statistical tests, and effect sizes representing practical significance. The order itself is a discipline: let readers see the shape and dispersion of the data before discussing inference. A results chapter that jumps straight to p-values deprives readers of the chance to judge outliers, skewness, and ceiling effects; one plot showing raw data points often reveals more truth than three tests.

誤差棒的含義必須在圖注中明說，因為標準差、標準誤與信賴區間傳遞完全不同的訊息：標準差描述個體間的變異，標準誤描述平均值估計的精密度，信賴區間描述與數據相容的參數範圍。混用三者而不標示，是結果章最常見的誠信疑雲來源之一；當誤差棒小得不合常理時，評審第一個懷疑的不是你的技術，而是你是否用標準誤冒充了標準差，或把技術重複當成了生物重複。

The meaning of error bars must be stated in the figure caption, because standard deviation, standard error, and confidence interval convey entirely different messages: standard deviation describes variation among individuals, standard error describes precision of the mean estimate, and a confidence interval describes the range of parameter values compatible with the data. Mixing the three without labels is one of the most common sources of integrity suspicion in a results chapter; when error bars look implausibly small, examiners first suspect not your technique but whether standard error has been passed off as standard deviation, or technical replicates as biological replicates.

定性結果同樣需要結構。原課程列出主題辨識、代表性例子、頻率或計數、整合分析四個要素。可用性測試中「使用者覺得介面直觀」是印象；「八名使用者中六名在無提示下完成校準，兩名在同一選單層級迷失」才是證據。定性與定量並非高下之分，而是回答不同問題：定量回答多少與多大，定性回答為何與如何；裝置與人因專題往往需要兩者互相解釋。

Qualitative results need structure too. The curriculum lists four elements: themes identified, representative examples, frequency or counts, and integrative analysis. In usability testing, "users found the interface intuitive" is an impression; "six of eight users completed calibration without prompts, and two became lost at the same menu level" is evidence. Qualitative and quantitative work are not ranked higher or lower but answer different questions: quantitative answers how many and how much, qualitative answers why and how; device and human-factors projects usually need the two to explain each other.

原課程的預期發現模板要求交代樣本或量測數、主要結果、帶統計的主發現、次要觀察，以及每張圖的描述。衝刺週應把這個模板當成完整性檢查：每一張圖是否在正文被引用並被解讀，每個數字是否能回溯到分析輸出，每個次要發現是否被標明為探索性。探索性發現本身沒有問題，問題在於把探索包裝成確認；前者是科學的起點，後者是可信度的終點。

The curriculum's expected-findings template requires stating the number of samples or measurements, the primary outcome, the main finding with statistics, secondary observations, and a description of each figure. In sprint week this template should serve as a completeness check: is every figure referenced and interpreted in the text, can every number be traced to analysis output, and is every secondary finding labelled exploratory? Exploratory findings are not a problem in themselves; the problem is packaging exploration as confirmation. The former is the starting point of science, the latter the end of credibility.

$$\mathrm{PPV} = \frac{\mathrm{Se}\cdot\pi}{\mathrm{Se}\cdot\pi + (1-\mathrm{Sp})(1-\pi)}$$

上式是診斷或篩檢情境下的陽性預測值，其中 Se 是敏感度、Sp 是特異度、π 是目標人群中的盛行率。它提醒訊號處理與診斷裝置專題一個殘酷事實：在平衡數據集上表現優異的分類器，放到低盛行率的真實人群中，陽性警報可能大多是誤報。只報準確率而不報盛行率情境下的預測值，等於只報了一半的效能；討論章若不處理這一點，臨床轉化主張便站不住腳。

The equation above is the positive predictive value in diagnostic or screening settings, where Se is sensitivity, Sp is specificity, and π is prevalence in the target population. It reminds signal-processing and diagnostic-device projects of a harsh fact: a classifier that performs excellently on a balanced dataset may produce mostly false alarms when placed in a low-prevalence real population. Reporting accuracy without predictive values under realistic prevalence reports only half the performance; if the discussion does not address this, clinical translation claims cannot stand.

```mermaid
sequenceDiagram
    participant D as Raw Data
    participant A as Analysis Script
    participant F as Figure
    participant R as Report Text
    D->>A: frozen dataset version
    A->>F: estimates with uncertainty
    F->>R: caption states n and error bars
    R->>D: every number traceable back
    Note over A,R: exploratory analyses labelled as such
```

## 討論：把結果放回世界 Discussion: Putting Results Back into the World

原課程給出討論的五段結構：先用一段總結關鍵發現、不重複數據並逐一回應假設；再用兩至三段詮釋，與文獻比較、提出機制解釋、說明實務意義；接著用一段談限制，包括樣本量、方法約束、推廣性與混雜因素；然後用一段談未來方向，包括下一步實驗、擴大規模與臨床轉化路徑；最後用一段作結論，給出核心訊息與更廣泛的影響。這個結構的精髓是分工：結果章說「發生了什麼」，討論章說「這意味著什麼、不能意味著什麼、下一步如何知道更多」。

The curriculum gives a five-part discussion structure: one paragraph summarising key findings without repeating data and addressing each hypothesis; two to three paragraphs of interpretation comparing with the literature, proposing mechanisms, and stating practical significance; one paragraph on limitations including sample size, method constraints, generalisability, and confounding; one paragraph on future directions including next experiments, scaling up, and the clinical translation pathway; and a concluding paragraph with the take-home message and broader impact. The essence is division of labour: the results chapter says "what happened," the discussion says "what it means, what it cannot mean, and how we will know more next."

與文獻比較時，最有價值的不是「我們的結果與某研究一致」，而是解釋一致或不一致的原因。若你的效應比文獻小，可能是人群較異質、量測時機不同、介入劑量較低，或文獻本身受發表偏差膨脹。Ioannidis (2005) 對研究發現可信度的經典分析指出，在低先驗概率、小樣本與靈活分析的組合下，宣稱的發現有相當比例並不成立；引用這類文獻不是自我否定，而是顯示你理解自己所處的證據生態。

When comparing with the literature, the most valuable move is not "our results agree with a previous study" but explaining why they agree or disagree. If your effect is smaller than the literature's, the population may be more heterogeneous, measurement timing may differ, the intervention dose may be lower, or the literature itself may be inflated by publication bias. The classic analysis by Ioannidis (2005) of the credibility of research findings shows that under combinations of low prior probability, small samples, and flexible analysis, a substantial proportion of claimed findings do not hold; citing such work is not self-negation but shows you understand the evidence ecosystem you inhabit.

限制段落的寫法決定評審對你成熟度的判斷。弱限制是套話：「樣本量小，未來需要更大樣本。」強限制則量化並定向：「本研究僅能偵測標準化效應約 0.9 以上，因此中等效應不能被排除；樣本來自單一中心的健康志願者，年齡與共病分布與目標病人不同，效應方向可能不變但大小不可直接外推。」前者承認了一個缺點，後者展示了你對推論邊界的精確理解。原課程把「忽略限制」列為討論的常見錯誤，正是因為限制不是認錯儀式，而是結論的一部分。

How the limitations paragraph is written determines examiners' judgement of your maturity. A weak limitation is boilerplate: "the sample was small and larger samples are needed." A strong limitation quantifies and directs: "this study could detect only standardised effects around 0.9 or larger, so moderate effects cannot be excluded; participants were healthy volunteers from a single centre whose age and comorbidity profile differs from target patients, so the direction of effect may hold while its size cannot be directly extrapolated." The former admits a flaw; the latter demonstrates precise understanding of inferential boundaries. The curriculum lists ignoring limitations as a common discussion mistake precisely because limitations are not a confession ritual but part of the conclusion.

未來方向應寫成可執行的下一步，而非願望清單。每個未來方向最好包含三個要素：要回答的問題、需要的設計改變、以及成功或失敗的判準。例如，「下一步應在病人樣本中以預先註冊的主要結果重複本實驗，樣本量按本次觀察到的變異計算，若效應方向反轉則放棄當前機制假設」遠勝於「未來可進行臨床試驗」。前者顯示你的專題產生了可檢驗的後續，後者只是把困難推給未來。

Future directions should be written as executable next steps, not a wish list. Each direction ideally contains three elements: the question to answer, the design change required, and the criterion for success or failure. For example, "the next step should repeat this experiment in patient samples with a preregistered primary outcome, sample size calculated from the variance observed here, abandoning the current mechanistic hypothesis if the effect reverses" far exceeds "clinical trials could be conducted in future." The former shows your project generated testable follow-up; the latter merely postpones difficulty.

```mermaid
quadrantChart
    title Claim Strength versus Evidence Strength
    x-axis Weak Evidence --> Strong Evidence
    y-axis Modest Claim --> Bold Claim
    quadrant-1 Bold and supported
    quadrant-2 Overclaiming risk
    quadrant-3 Underclaiming
    quadrant-4 Safe but dull
    Bench accuracy claim: [0.8, 0.35]
    Cell effect claim: [0.55, 0.55]
    Patient benefit claim: [0.25, 0.9]
    Feasibility claim: [0.65, 0.45]
```

上圖把討論的核心紀律視覺化：主張的強度不應超過證據的強度。台架準確度主張有強證據支撐時是安全的，病人效益主張在只有初步數據時則落入過度宣稱區。衝刺週的修訂工作，很大一部分就是把每個主張拖回它證據所在的象限——不是把報告寫弱，而是把報告寫準。準確的主張經得起追問，過度的主張在第一個問題下就會崩塌，並連帶損害其他本來成立的結論。

The chart above visualises the core discipline of discussion: claim strength should not exceed evidence strength. A bench-accuracy claim backed by strong evidence is safe, while a patient-benefit claim with only preliminary data falls into the overclaiming zone. Much of sprint-week revision consists of dragging each claim back into the quadrant where its evidence sits — not writing the report weaker, but writing it accurately. Accurate claims withstand questioning; excessive claims collapse at the first question and drag down other conclusions that were actually sound.


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：專題應追求新穎性，還是追求嚴謹性？ Fundamental Disagreement 1: Should a Capstone Pursue Novelty or Rigour?

主張新穎性優先的一方認為，畢業專題是學生首次獨立研究的舞台，評分應獎勵敢於嘗試未被探索的方向；若只獎勵嚴謹，學生會理性地選擇安全、平庸的題目，訓練便失去探索精神。這一方最強的論據是，工程進步本來就來自對未知的大膽下注，而且初步專題的資源本就不足以完成臨床級嚴謹，用期刊標準苛求學生既不公平也會扼殺創意。許多後來重要的技術，起初都以粗糙但新穎的原型形式出現。

Those who prioritise novelty argue that the capstone is a student's first stage for independent research and that assessment should reward venturing into unexplored directions; if only rigour is rewarded, students will rationally choose safe, mediocre topics and training will lose its exploratory spirit. Their strongest argument is that engineering progress comes from bold bets on the unknown, and that a preliminary project's resources cannot achieve clinical-grade rigour anyway, so judging students by journal standards is both unfair and creativity-killing. Many later-important technologies first appeared as crude but novel prototypes.

主張嚴謹性優先的一方則反駁，新穎性若無嚴謹支撐，只是未被檢驗的宣稱；一個設計粗糙的「新」裝置，教給學生的不是創新，而是如何用含糊方法製造看似成功的結果。這一方最強的論據來自可重現性危機的教訓：大量看似新穎的發現無法重現，根源正是對照缺失、分析靈活與選擇性報告。對生物醫學工程而言，嚴謹更涉及安全——不嚴謹的證據若被當真，可能把病人置於風險之中。兩方真正的共識其實是：新穎性決定題目的價值上限，嚴謹性決定證據的可信下限；衝刺週的任務是守住下限，同時誠實標示上限尚未被證明。

Those who prioritise rigour reply that novelty without rigour is merely an untested claim; a crudely designed "new" device teaches students not innovation but how to manufacture apparently successful results with vague methods. Their strongest argument comes from the reproducibility crisis: many apparently novel findings cannot be reproduced, precisely because of missing controls, flexible analysis, and selective reporting. In biomedical engineering rigour also concerns safety — unrigorous evidence, if believed, can put patients at risk. The genuine consensus between the sides is that novelty sets the ceiling of a topic's value while rigour sets the floor of evidence credibility; sprint week's task is to defend the floor while honestly marking that the ceiling is not yet proven.

### 根本分歧 2：陰性結果是失敗，還是知識？ Fundamental Disagreement 2: Is a Negative Result Failure or Knowledge?

把陰性結果視為失敗的一方，理由並非全無道理：專題時間有限，陰性結果可能源於執行不力而非假設錯誤，評審難以區分「設計良好但假設不成立」與「設計粗糙所以什麼都沒測到」。在競爭性的評分環境中，學生自然傾向呈現陽性結果，導師也可能無意間獎勵「有東西可展示」的專題。這一方最強的論據是，陰性結果的資訊價值高度依賴設計品質，而初步專題的設計品質往往不足以讓陰性結果具有決定性。

Those who view negative results as failure are not without reason: project time is limited, a negative result may stem from poor execution rather than a false hypothesis, and examiners struggle to distinguish "well designed but hypothesis false" from "crudely designed so nothing was measured." In a competitive grading environment students naturally favour presenting positive results, and supervisors may inadvertently reward projects with "something to show." Their strongest argument is that the information value of a negative result depends heavily on design quality, and preliminary projects often lack the design quality to make a negative result decisive.

把陰性結果視為知識的一方則指出，Popper (1959) 的可證偽性傳統早已說明，能夠推翻假設的實驗正是科學進步的引擎；若只發表陽性結果，文獻將系統性膨脹，後來者會重複走進已被證明無效的死路。這一方最強的論據是條件式的：當對照成立、量測靈敏、樣本足以偵測重要效應時，陰性結果確實排除了一个有意義的可能性，其知識價值不亞於陽性結果。衝刺週的寫作策略因此是把陰性結果的「決定性條件」寫清楚——陽性對照是否證明系統能偵測效應，信賴區間是否排除了最小重要差異——讓評審能判斷這是知識還是噪聲。

Those who view negative results as knowledge point out that the falsifiability tradition of Popper (1959) long ago established that experiments capable of refuting hypotheses are the engine of scientific progress; publishing only positive results systematically inflates the literature and sends successors down dead ends already shown to be futile. Their strongest argument is conditional: when controls hold, measurement is sensitive, and the sample can detect important effects, a negative result genuinely excludes a meaningful possibility and its knowledge value rivals a positive result. Sprint-week writing strategy is therefore to state the decisiveness conditions clearly — whether the positive control proves the system can detect effects, whether the confidence interval excludes the minimum important difference — so examiners can judge whether this is knowledge or noise.

### 根本分歧 3：應先寫方法與結果，還是先寫文獻與討論？ Fundamental Disagreement 3: Write Methods and Results First, or Literature and Discussion First?

主張先寫方法與結果的一方認為，這兩章最接近事實，先凍結它們可以防止討論的敘事反過來污染數據呈現；圖表與數字一旦確定，文獻回顧便知道要鋪墊什麼，討論也知道要解釋什麼。這一方最強的論據是認知紀律：人類極擅長事後編故事，若先寫討論，作者很容易在不知不覺中挑選支持故事的結果、淡化不支持的結果。先寫事實、後寫詮釋，是對抗確認偏差的結構性防線。

Those who advocate writing methods and results first argue that these chapters are closest to fact, and freezing them first prevents the discussion narrative from contaminating data presentation; once figures and numbers are fixed, the literature review knows what to set up and the discussion knows what to explain. Their strongest argument is cognitive discipline: humans excel at post hoc storytelling, and writing discussion first makes it easy to unconsciously select results supporting the story and downplay those that do not. Writing facts before interpretation is a structural defence against confirmation bias.

主張先寫文獻與討論骨架的一方則認為，沒有論證骨架就寫結果，會產出一堆不知為何存在的圖表；先想清楚缺口與主張，才能決定哪些結果是主要的、哪些是次要的、哪些根本不該進報告。這一方最強的論據是效率與對齊：衝刺週時間稀缺，骨架先行能避免在無關分析上耗費數日。務實的折衷是分兩遍寫：第一遍先寫一頁論證骨架（問題、假設、主要結果、預期圖表清單），隨即凍結方法與結果的事實層，最後才展開文獻與討論的詮釋層；骨架提供方向，凍結防止污染。

Those who advocate drafting the literature and discussion skeleton first argue that writing results without an argument skeleton produces piles of figures that exist for no reason; only by clarifying the gap and claims first can one decide which results are primary, which secondary, and which should not enter the report at all. Their strongest argument is efficiency and alignment: sprint-week time is scarce, and a skeleton first prevents days wasted on irrelevant analyses. The pragmatic compromise is two passes: first write a one-page argument skeleton (question, hypothesis, primary outcome, expected figure list), then immediately freeze the factual layer of methods and results, and only finally expand the interpretive layer of literature and discussion; the skeleton provides direction, the freeze prevents contamination.

## 深度問題 Deep Questions

以下十個深度問題用來在提交前自我盤問；每個問題都對應一種常見的論證斷裂，答不出來之處就是修訂的優先順序。

The following ten deep questions are for self-interrogation before submission; each corresponds to a common break in argument, and wherever you cannot answer is your revision priority.

1. **深度問題 1**：你的研究問題若被刪去，方法章的每個步驟是否仍有存在理由？ If your research question were deleted, would every step in the methods chapter still have a reason to exist?
2. **深度問題 2**：哪一個對照若缺失，你的主要結論會立刻變得無法辯護？ Which control, if missing, would immediately make your main conclusion indefensible?
3. **深度問題 3**：你的主要結果是事先指定的，還是看完數據後挑選的？證據在哪裏？ Was your primary outcome prespecified or chosen after seeing the data, and where is the evidence?
4. **深度問題 4**：信賴區間是否排除了最小重要差異，還是同時包含「無效應」與「重要效應」？ Does the confidence interval exclude the minimum important difference, or does it contain both no effect and an important effect?
5. **深度問題 5**：你的分析單位是什麼？量測數與獨立重複數的差別是否被承認？ What is your unit of analysis, and is the difference between measurements and independent replicates acknowledged?
6. **深度問題 6**：哪個替代解釋最能推翻你的結論？你用什麼證據排除或保留它？ Which alternative explanation could most overturn your conclusion, and with what evidence do you exclude or retain it?
7. **深度問題 7**：你的主張屬於技術、生物還是臨床驗證層級？證據是否在同一層？ Does your claim sit at the technical, biological, or clinical validation level, and is the evidence at the same level?
8. **深度問題 8**：文獻中與你結果矛盾的研究，你如何解釋？是人群、量測還是設計差異？ How do you explain literature contradicting your results: population, measurement, or design differences?
9. **深度問題 9**：若評審要求你用一句話說出專題的貢獻與邊界，你能否同時說出兩者？ If examiners ask for your contribution and its boundary in one sentence, can you state both at once?
10. **深度問題 10**：下一步實驗若得到相反結果，你會放棄哪個假設？這個判準是否事先寫明？ If the next experiment gives the opposite result, which hypothesis will you abandon, and is that criterion stated in advance?


## 五個深度探討 Five Deep Dives

### 深度探討 1：系統性回顧的紀律如何縮小到專題規模 Deep Dive 1: Scaling Systematic-Review Discipline Down to Capstone Size

專題的文獻回顧不可能達到完整系統性回顧的規模，但可以借用其紀律。Tranfield (2003) 等人把系統性回顧的方法論移植到管理研究時強調，搜尋策略、納入標準與品質評估應事先規劃並透明報告。縮小到專題規模，這意味著在方法或附錄中用幾句話交代：搜尋了哪些資料庫、用了哪些關鍵詞、時間範圍為何、排除了哪類文獻。這幾句話的價值不在於形式，而在於讓評審判斷你的缺口宣稱是否建立在系統搜尋之上，還是只建立在隨手讀到的幾篇論文之上。「尚無研究做過 X」是一個強宣稱，它需要搜尋證據支撐；沒有搜尋紀錄的缺口宣稱，本質上是未經檢驗的印象。

A capstone literature review cannot reach the scale of a full systematic review, but it can borrow its discipline. When Tranfield (2003) and colleagues transplanted systematic-review methodology into management research, they stressed that search strategy, inclusion criteria, and quality appraisal should be planned in advance and reported transparently. Scaled down to capstone size, this means stating in a few sentences in the methods or appendix: which databases were searched, with which keywords, over what time range, and what kinds of literature were excluded. The value of these sentences is not formal but evidential: they let examiners judge whether your gap claim rests on systematic searching or on a few papers read casually. "No study has done X" is a strong claim requiring search evidence; a gap claim without a search record is essentially an untested impression.

品質評估同樣可以縮小。與其對每篇引文作完整風險偏差評估，不如對支撐你關鍵主張的三至五篇核心文獻，各寫一句設計層級的評價：樣本多大、對照是否恰當、結果是否被獨立重複。這種選擇性深讀比對二十篇文獻各寫一句摘要更有說服力，因為它顯示你知道證據有等級之分。Kuhn (1962) 提醒我們，科學社群的共識建立在範式與證據的互動之上；專題學生雖不需挑戰範式，卻應顯示自己能分辨共識的強弱。

Quality appraisal can be scaled down likewise. Rather than full risk-of-bias assessment of every citation, write one design-level appraisal sentence for each of the three to five core papers supporting your key claims: how large the sample was, whether controls were appropriate, whether findings were independently replicated. Such selective deep reading persuades more than one summary sentence on twenty papers, because it shows you know evidence comes in grades. Kuhn (1962) reminds us that scientific consensus rests on interaction between paradigms and evidence; capstone students need not challenge a paradigm, but should show they can distinguish strong consensus from weak.

### 深度探討 2：報告規範是免費的嚴謹 Deep Dive 2: Reporting Guidelines Are Free Rigour

許多研究領域已有成熟的報告規範：隨機試驗有 Schulz (2010) 等人修訂的 CONSORT 聲明，觀察性研究有 von Elm (2007) 等人的 STROBE 聲明，預測模型有 Collins (2015) 等人的 TRIPOD 聲明。這些清單的共同精神是把容易被遺漏、卻影響可信度的項目逐一列出：隨機化方法、盲法、樣本流失、缺失數據處理、模型校準等等。專題學生借用最接近的規範作自檢，幾乎零成本，卻能系統性地堵住評審最常追問的漏洞。

Many fields have mature reporting guidelines: randomised trials have the CONSORT statement revised by Schulz (2010) and colleagues, observational studies have the STROBE statement of von Elm (2007) and colleagues, and prediction models have the TRIPOD statement of Collins (2015) and colleagues. Their shared spirit is to list, one by one, items easily omitted yet credibility-critical: randomisation method, blinding, participant flow, missing-data handling, model calibration, and so on. Borrowing the nearest guideline as a self-check costs capstone students almost nothing, yet systematically plugs the holes examiners most often probe.

使用規範時要注意，它們是下限而非上限。勾完清單不保證設計正確，正如通過拼字檢查不保證論證成立。規範的真正價值是強迫作者面對不舒服的問題：我的樣本流失去了哪裏？我的模型在外部數據上校準如何？我的主要結果是否在過程中被更換過？把這些問題的答案寫進報告，即使答案不完美，也比讓評審自己發現要好得多；主動披露與被動暴露，在可信度上是兩個世界。

When using guidelines, remember they are a floor, not a ceiling. Completing a checklist does not guarantee correct design, just as passing spell-check does not guarantee a sound argument. Their real value is forcing authors to face uncomfortable questions: where did my samples go? How does my model calibrate on external data? Was my primary outcome switched mid-course? Writing the answers into the report, even when imperfect, is far better than letting examiners discover them; proactive disclosure and passive exposure are two different worlds for credibility.

### 深度探討 3：數據完整性與版本紀錄 Deep Dive 3: Data Integrity and Version Records

衝刺週最常見的災難不是統計錯誤，而是版本混亂：圖表來自舊數據、表格數字與正文不一致、分析腳本在最後一晚被改動而無人記得改了什麼。防禦方法簡單而枯燥：原始數據唯讀保存，處理後數據帶日期與版本號，每張圖表能追溯到生成它的腳本與數據版本，正文每個關鍵數字在提交前與分析輸出逐一核對。這種紀律看似行政工作，實則是科學誠信的基礎設施；無法追溯的數字，即使正確，也無法被信任。

The most common sprint-week disaster is not statistical error but version chaos: figures from old data, table numbers inconsistent with text, analysis scripts changed on the final night with nobody remembering what changed. Defences are simple and dull: raw data stored read-only, processed data carrying dates and version numbers, every figure traceable to the script and data version that generated it, and every key number in the text checked against analysis output before submission. Such discipline looks like administration but is in fact the infrastructure of scientific integrity; untraceable numbers, even when correct, cannot be trusted.

圖像完整性值得特別提醒。顯微圖、凝膠圖與醫學影像的裁切、對比調整與拼接必須披露，且不得移除或添加特徵。專題層級的圖像處理錯誤多半出於無知而非惡意，但評審無法從成品區分兩者，因此透明披露是唯一的自保。把原始圖檔與處理步驟保存下來，並在圖注中說明調整範圍，這個習慣將伴隨你進入任何研究環境。

Image integrity deserves special mention. Cropping, contrast adjustment, and splicing of micrographs, gels, and medical images must be disclosed, and features must not be removed or added. Capstone-level image errors usually stem from ignorance rather than malice, but examiners cannot distinguish the two from the finished product, so transparent disclosure is the only self-protection. Saving raw image files and processing steps, and stating adjustment ranges in captions, is a habit that will serve you in any research environment.

### 深度探討 4：口頭報告是論證的壓力測試 Deep Dive 4: The Oral Presentation as a Stress Test of the Argument

原課程把溝通分為書面報告與口頭報告兩部分；口頭報告的獨特價值在於即時追問。書面報告可以靠修辭掩蓋裂縫，口頭問答不能。因此準備口頭報告的最佳方法，是預先列出評審最可能問的十個問題——正是本章的深度問題——並為每個問題準備一個包含證據與邊界的兩分鐘回答。答不出來的問題，應該回頭修訂書面報告，而不是寄望評審不問。

The curriculum divides communication into the written report and the oral presentation; the oral's unique value lies in live questioning. A written report can paper over cracks with rhetoric; oral questions cannot. The best preparation is therefore to list in advance the ten questions examiners are most likely to ask — precisely this chapter's deep questions — and prepare a two-minute answer for each, containing both evidence and boundaries. Questions you cannot answer should send you back to revise the written report, not to hope examiners will not ask.

口頭報告的結構應與書面論證同構：問題與缺口、方法與對照、主要結果與不確定性、限制與下一步。每張投影片只承擔一個主張，標題寫成結論句而非主題詞；「結果」是主題詞，「處理組活性高於對照但區間仍包含小效應」才是結論句。聽眾記住的是結論句，評審追問的也是結論句；把主張寫在標題上，等於主動把辯護的戰場選在自己最有準備的地方。

The oral structure should mirror the written argument: question and gap, method and controls, primary result with uncertainty, limitations and next steps. Each slide carries one claim, with the title written as a conclusion sentence rather than a topic word; "Results" is a topic word, while "viability was higher in the treatment group but the interval still includes small effects" is a conclusion sentence. Audiences remember conclusion sentences and examiners probe them; putting claims in titles means choosing to defend on ground where you are best prepared.

### 深度探討 5：從專題到轉化——路徑而非跳躍 Deep Dive 5: From Capstone to Translation — A Pathway, Not a Leap

討論章的未來方向常被寫成「未來可應用於臨床」，這句話跳過了所有中間步驟。真正的轉化路徑包含一系列關卡：分析效度、臨床效度、臨床實用性、監管審批、製造與品質系統、成本效益與支付、臨床流程整合與上市後監測。專題通常只觸及第一或第二關；誠實地標示自己在路徑上的位置，並指出下一關的證據需求，比宣稱「具臨床潛力」更能顯示工程判斷力。Hill (1965) 提出的因果推論考量——強度、一致性、特異性、時序性、劑量反應、合理性等——至今仍是把關聯主張推向因果主張時的有用檢查表，專題討論可借用其中適用的項目自檢。

Future directions in discussions are often written as "could be applied clinically in future," a sentence that skips every intermediate step. A real translation pathway contains a series of gates: analytical validity, clinical validity, clinical utility, regulatory approval, manufacturing and quality systems, cost-effectiveness and reimbursement, workflow integration, and post-market surveillance. A capstone usually touches only the first or second gate; honestly marking your position on the pathway and naming the next gate's evidence requirements shows more engineering judgement than claiming "clinical potential." The causal-inference considerations proposed by Hill (1965) — strength, consistency, specificity, temporality, dose response, plausibility, and others — remain a useful checklist when pushing associational claims toward causal ones, and capstone discussions can borrow the applicable items for self-checking.

```mermaid
flowchart LR
    A[Analytical validity] --> B[Clinical validity]
    B --> C[Clinical utility]
    C --> D[Regulatory approval]
    D --> E[Manufacturing and quality]
    E --> F[Cost and reimbursement]
    F --> G[Workflow integration]
    G --> H[Post-market surveillance]
    A -.->|most capstones stop here| B
```

轉化路徑的思維也反過來指導專題設計。若終點是床邊裝置，早期就應量測操作時間與錯誤率；若終點是篩檢工具，早期就應在真實盛行率下評估預測值；若終點是植入材料，早期就應考慮滅菌與降解產物的毒性。衝刺週無法重做設計，但可以在討論中指出：哪些轉化關卡的要求已在本專題被部分觸及，哪些完全未被觸及，以及這如何限制當前主張。這種前瞻性的限制分析，正是區分工程師與技術員的思維標誌。

Pathway thinking also guides project design in reverse. If the endpoint is a bedside device, operating time and error rates should be measured early; if the endpoint is a screening tool, predictive values under realistic prevalence should be assessed early; if the endpoint is an implant material, sterilisation and degradation-product toxicity should be considered early. Sprint week cannot redo the design, but the discussion can state which translation gates this project partially touched, which it did not touch at all, and how that limits current claims. Such forward-looking limitation analysis is precisely the thinking mark that distinguishes an engineer from a technician.


## 十個深度問題的詳解 Detailed Solutions to the Ten Deep Questions

### 詳解 1 Solution 1

檢驗研究問題是否承載整個方法，最有效的方法是逐一步驟追問「這一步為回答問題的哪個部分而存在」。若某個量測無法對應到問題中的人群、介入、比較、結果或時間要素，它要麼是冗餘，要麼暴露問題寫得不完整。衝刺週的修訂動作是二選一：刪去冗餘步驟的呈現，或改寫問題以納入它真正量測的東西；最忌諱的是保留兩者卻不建立聯繫，讓評審自行猜測。Booth (2016) 等人在《研究工藝》中強調，研究問題是整份報告的契約；方法章的每一步都應能向這份契約交代。

The most effective test of whether the research question carries the whole method is to ask of each step, "Which part of the question does this step exist to answer?" If a measurement maps to none of the question's population, intervention, comparison, outcome, or time elements, it is either redundant or exposes an incompletely written question. Sprint-week revision offers two moves: remove the redundant step's presentation, or rewrite the question to include what is actually measured; the worst option is keeping both without connecting them and leaving examiners to guess. Booth (2016) and colleagues stress in The Craft of Research that the research question is the contract for the whole report; every step in the methods chapter should be accountable to that contract.

### 詳解 2 Solution 2

找出不可或缺的對照，方法是列出最能推翻結論的替代解釋，再看哪個對照負責排除它。若結論是「材料促進細胞增殖」，最強的替代解釋可能是培養條件差異或量測偏差，相應的對照是同批次培養的無材料組與盲法量測。若結論是「演算法能偵測異常」，最強的替代解釋是資料洩漏，相應的「對照」是嚴格的病人層級數據分割與外部驗證集。對照的價值不在數量而在針對性；一個精準排除最強替代解釋的對照，勝過三個儀式性的對照。

To find the indispensable control, list the alternative explanation most capable of overturning the conclusion, then see which control excludes it. If the conclusion is "the material promotes cell proliferation," the strongest alternatives may be culture-condition differences or measurement bias, and the corresponding controls are a same-batch no-material group and blinded measurement. If the conclusion is "the algorithm detects abnormality," the strongest alternative is data leakage, and the corresponding "controls" are strict patient-level data splitting and an external validation set. A control's value lies not in quantity but in targeting; one control that precisely excludes the strongest alternative beats three ceremonial ones.

### 詳解 3 Solution 3

主要結果是否事先指定，證據可以來自專題計劃書、實驗紀錄的時間戳、預先註冊紀錄，或導師會議紀要。若這些都不存在，誠實的做法是在報告中把分析標示為探索性，並說明主要結果的選擇理由與多重比較的處理。探索性標示不會自動扣分；被評審發現事後挑選卻宣稱事先指定，才會嚴重損害可信度。衝刺週還應檢查次要結果的呈現是否完整——只報告顯著的次要結果而隱藏不顯著的，同樣是選擇性報告。

Evidence that the primary outcome was prespecified can come from the project proposal, timestamped laboratory records, a preregistration record, or supervisor meeting notes. If none exist, the honest approach is to label the analysis exploratory in the report and explain the rationale for outcome selection and handling of multiple comparisons. An exploratory label does not automatically lose marks; being discovered to have selected post hoc while claiming prespecification seriously damages credibility. Sprint week should also check completeness of secondary-outcome reporting — reporting only significant secondary outcomes while hiding non-significant ones is likewise selective reporting.

### 詳解 4 Solution 4

解讀信賴區間的關鍵，是把它與兩個參照點同時比較：零效應與最小重要差異。若區間完全位於最小重要差異之上，證據支持實務重要性；若區間完全位於兩者之間，效應存在但可能不重要；若區間同時跨越零與最小重要差異，結論只能是證據不足，需要更大樣本或更精密量測。把這三種情形寫進討論，比報告 p 值是否跨過 0.05 傳遞了豐富得多的資訊，也自然導向樣本量計算的下一步。

The key to interpreting a confidence interval is comparing it with two reference points simultaneously: zero effect and the minimum important difference. If the interval lies entirely above the minimum important difference, evidence supports practical importance; if it lies entirely between the two, an effect exists but may not matter; if it crosses both zero and the minimum important difference, the only conclusion is insufficient evidence, requiring a larger sample or more precise measurement. Writing these three cases into the discussion conveys far richer information than reporting whether p crossed 0.05, and leads naturally to sample-size calculation as the next step.

### 詳解 5 Solution 5

分析單位的判定原則是：獨立重複的單位才是樣本數。同一培養皿的五十個細胞共享培養環境，它們是量測而非獨立重複；同一病人的多次心跳共享生理狀態，分析時必須處理相關性；同一數據集切出的多個視窗若來自同一病人，訓練與測試分割必須以病人為單位。報告中應同時交代量測數與獨立單位數，並說明統計模型如何處理巢狀結構。前文的設計效應公式量化了忽略這一點的代價：標準誤被低估，顯著性被製造。

The principle for determining the unit of analysis is that independent replicates define the sample size. Fifty cells in one dish share a culture environment and are measurements, not independent replicates; many heartbeats from one patient share a physiological state and their correlation must be handled in analysis; windows cut from one dataset but belonging to the same patient require patient-level train-test splitting. Reports should state both the number of measurements and the number of independent units, and explain how the statistical model handles nesting. The design-effect formula earlier quantifies the cost of ignoring this: standard errors are underestimated and significance is manufactured.

### 詳解 6 Solution 6

處理最強替代解釋的寫法，是先把它寫到最強，再逐一回應。弱寫法是挑一個容易反駁的稻草人；強寫法是承認「效應可能來自批次差異」，然後出示同批次對照的數據，或承認「目前設計無法排除學習效應」，並說明下一輪如何以隨機順序排除。評審對這種寫法的反應通常是信任上升，因為它證明作者站在評審的位置思考過。討論章的說服力，很大程度來自作者願意多認真地攻擊自己的結論。

The way to handle the strongest alternative explanation is to state it at full strength, then respond point by point. Weak writing picks an easily refuted straw man; strong writing concedes "the effect may come from batch differences" and then presents same-batch control data, or concedes "the current design cannot exclude learning effects" and explains how randomised order will exclude them next round. Examiners usually respond to such writing with increased trust, because it proves the author has thought from the examiner's seat. Much of a discussion's persuasiveness comes from how seriously the author is willing to attack their own conclusion.

### 詳解 7 Solution 7

判定主張層級的方法，是看主張的動詞與對象。「感測器在台架上誤差小於百分之二」是技術主張，「材料提高細胞活性」是生物主張，「裝置改善病人結局」是臨床主張。證據層級必須與主張層級對齊；若證據在台架而主張在病人，修訂方法不是刪去臨床願景，而是把它降格為動機與未來方向，並在結論中只宣稱台架層級的成就。原課程的三層驗證框架在此提供了現成的語言：明說本專題完成的是哪一層、未完成的是哪一層。

To determine a claim's level, look at its verb and object. "The sensor's bench error is under two percent" is a technical claim, "the material increases cell viability" is a biological claim, and "the device improves patient outcomes" is a clinical claim. Evidence level must align with claim level; if evidence is on the bench while the claim is about patients, revision does not mean deleting the clinical vision but demoting it to motivation and future direction, claiming in the conclusion only bench-level achievement. The curriculum's three-level validation framework provides ready language: state explicitly which level this project completed and which it did not.

### 詳解 8 Solution 8

解釋與文獻的矛盾，應按四個候選原因逐一檢查：人群或系統差異、介入或暴露差異、量測方法或時機差異、設計與分析差異。每個候選原因都應附帶可檢驗的推論——若矛盾源於量測時機，則在你的數據中改變時機窗口應使結果向文獻靠攏。無法檢驗的解釋只能標示為推測。還要考慮第五個原因：文獻本身可能受發表偏差或小樣本效應膨脹，你的較小效應可能更接近真相；這種可能性應以證據等級的語言表達，而非指控前人。

Explaining contradictions with the literature should check four candidate causes in turn: differences in population or system, in intervention or exposure, in measurement method or timing, and in design and analysis. Each candidate should carry a testable implication — if the contradiction stems from measurement timing, shifting the timing window in your data should move results toward the literature. Untestable explanations must be labelled speculation. A fifth cause also deserves consideration: the literature itself may be inflated by publication bias or small-sample effects, and your smaller effect may be closer to truth; this possibility should be expressed in evidence-grading language, not as accusation of predecessors.

### 詳解 9 Solution 9

一句話同時說出貢獻與邊界，模板是「在何種條件下，我們證明了什麼；但尚未證明什麼」。例如：「在體外動態負荷條件下，我們證明此支架六週內保持力學完整；但其體內降解與組織反應尚未被檢驗。」這句話同時完成了定位、宣稱與限制三件事，評審聽完便知道你的證據地圖。寫不出這句話，通常意味著主張尚未收斂；衝刺週應把這句話寫在草稿最上方，讓所有章節向它對齊。

A sentence stating both contribution and boundary follows the template "under what conditions we showed what; but have not yet shown what." For example: "Under in vitro dynamic loading, we showed this scaffold remains mechanically intact for six weeks; but its in vivo degradation and tissue response remain untested." This sentence simultaneously positions, claims, and limits; examiners hearing it know your evidence map. Inability to write this sentence usually means claims have not converged; sprint week should pin it at the top of the draft and align every chapter to it.

### 詳解 10 Solution 10

事先寫明放棄判準，是把專題從敘事變成檢驗的最後一步。判準應具體到可判定：「若病人樣本中效應方向反轉且區間排除原效應大小，則放棄當前機制假設，轉向檢查量測偽影。」這種事先承諾保護作者不被沉沒成本綁架，也向評審顯示科學態度。即使專題已經結束，把判準寫進未來方向，仍能證明你的下一步是檢驗而非延續宣傳；這正是 Popper (1959) 所說的可證偽性在專題尺度上的實踐。

Stating abandonment criteria in advance is the final step in turning a project from narrative into test. Criteria should be decidable: "if the effect reverses direction in patient samples and the interval excludes the original effect size, abandon the current mechanistic hypothesis and investigate measurement artefact." Such prior commitment protects authors from sunk-cost capture and signals scientific attitude to examiners. Even though the project has ended, writing criteria into future directions proves your next step is a test rather than continued promotion; this is falsifiability as described by Popper (1959), practised at capstone scale.

## 完整草稿交付與品質檢查 Complete Draft Deliverable and Quality Check

原課程規定第二十三週交付完整草稿：文獻回顧三千至五千字，方法一千至一千五百字，初步結果五百至一千字，討論五百至一千字，另加標示與圖注完整的圖表、格式一致的參考文獻，以及需要的附錄，並以 PDF 提交至交付資料夾。字數分配本身傳遞了價值判斷：文獻回顧最長，因為定位與綜合是專題的智力核心；方法次之，因為可重現性需要細節；結果與討論較短，因為它們應精煉而非堆砌。超出字數的章節通常不是內容豐富，而是尚未作出取捨。

The curriculum requires a complete draft in Week 23: a literature review of 3,000 to 5,000 words, methodology of 1,000 to 1,500 words, preliminary results of 500 to 1,000 words, and discussion of 500 to 1,000 words, plus fully labelled and captioned figures, consistently formatted references, and appendices if needed, submitted as a PDF to the deliverables folder. The word allocation itself conveys a value judgement: the literature review is longest because positioning and synthesis are the project's intellectual core; methodology is next because reproducibility needs detail; results and discussion are shorter because they should be refined rather than padded. Chapters exceeding their allocation usually signal not richness but choices not yet made.

原課程列出的五個常見錯誤值得在提交前逐一核對：文獻回顧只摘要不綜合，方法含糊缺細節，結果無統計、無誤差棒、無對照，討論重複結果並忽略限制，參考文獻格式不一致或風格錯誤。這五個錯誤的共同點是，它們都是「看起來完成了、實際上論證斷裂」的情形。品質檢查清單則從清晰、完整、正確三方面把關：標題與摘要、段落主旨與術語定義、圖表引用與引文完整、方法可重現與限制承認、統計恰當與單位一致。把清單印出來逐項勾選，是衝刺週最後一晚最值得的時間投資。

The five common mistakes listed in the curriculum deserve item-by-item checking before submission: literature reviews that summarise without synthesising, vague methods missing details, results without statistics, error bars, or controls, discussions that repeat results and ignore limitations, and references with inconsistent formatting or wrong style. Their common feature is appearing complete while the argument is actually broken. The quality checklist guards clarity, completeness, and correctness: title and abstract, paragraph focus and term definitions, figure referencing and complete citations, replicable methods and acknowledged limitations, appropriate statistics and consistent units. Printing the checklist and ticking items one by one is the best time investment on the final night of sprint week.

最後要提醒的是學術誠信的底線：所有引文必須真實存在並被準確轉述，所有數據必須來自實際量測或明確標示的模擬，所有圖像處理必須披露，他人貢獻必須致謝。衝刺壓力下最容易出現的誠信滑坡是「補」一個記不清的數字、「借」一段未標示的文字、把探索性分析寫成確認性分析。這些滑坡的短期收益是版面完整，長期代價是整個專題的可信度歸零。寧可提交一份誠實標示缺口的草稿，也不要提交一份看似完美卻經不起追問的草稿；前者是工程師的作品，後者只是文書。

Finally, the floor of academic integrity: all citations must genuinely exist and be accurately represented, all data must come from actual measurement or clearly labelled simulation, all image processing must be disclosed, and others' contributions must be acknowledged. The integrity slips most likely under sprint pressure are "filling in" a half-remembered number, "borrowing" an unattributed passage, and writing exploratory analysis as confirmatory. Their short-term gain is a complete-looking document; their long-term cost is the credibility of the entire project falling to zero. Better to submit a draft honestly marking its gaps than one that looks perfect but cannot withstand questioning; the former is an engineer's work, the latter merely paperwork.

## 參考文獻 References

- Booth, W. C., Colomb, G. G., Williams, J. M., Bizup, J., & FitzGerald, W. T. (2016). *The Craft of Research* (4th ed.). University of Chicago Press.
- Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Lawrence Erlbaum Associates.
- Collins, G. S., Reitsma, J. B., Altman, D. G., & Moons, K. G. M. (2015). Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD). *Annals of Internal Medicine*, 162(1), 55–63.
- Hart, C. (1998). *Doing a Literature Review: Releasing the Social Science Research Imagination*. Sage.
- Hill, A. B. (1965). The environment and disease: Association or causation? *Proceedings of the Royal Society of Medicine*, 58(5), 295–300.
- Ioannidis, J. P. A. (2005). Why most published research findings are false. *PLoS Medicine*, 2(8), e124.
- Kuhn, T. S. (1962). *The Structure of Scientific Revolutions*. University of Chicago Press.
- Popper, K. R. (1959). *The Logic of Scientific Discovery*. Hutchinson.
- Schulz, K. F., Altman, D. G., & Moher, D. (2010). CONSORT 2010 statement: Updated guidelines for reporting parallel group randomised trials. *BMJ*, 340, c332.
- Tranfield, D., Denyer, D., & Smart, P. (2003). Towards a methodology for developing evidence-informed management knowledge by means of systematic review. *British Journal of Management*, 14(3), 207–222.
- von Elm, E., Altman, D. G., Egger, M., et al. (2007). The Strengthening the Reporting of Observational Studies in Epidemiology (STROBE) statement. *The Lancet*, 370(9596), 1453–1457.
- Webster, J., & Watson, R. T. (2002). Analysing the past to prepare for the future: Writing a literature review. *MIS Quarterly*, 26(2), xiii–xxiii.
