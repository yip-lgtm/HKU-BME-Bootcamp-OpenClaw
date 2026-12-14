# Week 24 Capstone 與研究所申請準備：從完成作品到可驗證的學術證據

# Week 24 Capstone and Postgraduate Preparation: From a Finished Project to Verifiable Scholarly Evidence

第二十四週在本訓練營中定位為寫作導向的一週，原教材明確指出本週不需要新的程式實驗室作業，也不需要提交程式碼；這並不表示程式工作已經結束，而是表示工作的重心由產生新結果，轉移到整理、驗證與呈現既有成果。學生應利用這段時間完成畢業專題、研究計畫書、目的陳述、個人陳述、履歷更新，以及推薦信的後續跟進。換言之，本週的產出不是另一段功能程式，而是一組能讓導師、審查者與未來實驗室在有限時間內判斷研究能力、技術成熟度與學術潛力的證據。

Week 24 is positioned in this bootcamp as a writing-focused week. The original material states explicitly that no new coding laboratory and no code submission are required. That does not mean the computational work is finished; it means the centre of gravity shifts from generating new results to organising, verifying, and presenting existing work. Students should use the time to finalise the capstone project, the research proposal, the statement of purpose, the personal statement, the curriculum vitae, and reference-letter follow-ups. In other words, the output of this week is not another block of functional code, but a body of evidence that allows supervisors, reviewers, and prospective laboratories to judge research ability, technical maturity, and scholarly potential within limited time.

許多學生在專題最後階段犯下同一個錯誤：他們把「自己知道做過什麼」誤認為「別人能夠看見並相信什麼」。實驗室筆記中的直覺、電腦資料夾中的圖檔、曾經成功執行過的腳本，若沒有清楚的說明、版本紀錄、參數表與可重現路徑，對外部讀者而言幾乎等同不存在。畢業專題的收尾因此是一項知識轉譯工作：把私人經驗轉譯為公開可檢查的主張，把零散技能轉譯為有證據支持的能力敘述，把未來意圖轉譯為具體且可行的研究計畫。

Many students make the same mistake at the end of a project: they confuse “I know what I did” with “other people can see and trust what I did.” Intuitions in a laboratory notebook, figure files in a folder, and scripts that once ran successfully are almost non-existent to an external reader if they lack clear explanation, version records, parameter tables, and a reproducible path. Capstone finalisation is therefore an act of knowledge translation: private experience becomes publicly checkable claims, scattered skills become evidence-backed statements of competence, and future intentions become a concrete and feasible research plan.

本章保留原教材的兩項核心工具：一是技術技能清單，涵蓋 Python 與 NumPy、SciPy、Matplotlib、Pandas、PyWavelets，R 與 ggplot2、Bioconductor、DESeq2，MATLAB 的訊號與影像處理，SQL 資料庫管理，細胞培養與間質幹細胞分離及分化試驗，PCR、qPCR 與西方墨點法，共聚焦顯微鏡與流式細胞術，統計檢定與生物資訊學，機器學習分類與聚類，CAD、3D 列印、生物反應器，以及科學寫作、簡報與專案管理；二是專題完成檢查表，涵蓋文獻回顧、方法、結果、討論與程式五個部分。本章進一步說明如何把清單與檢查表從形式上的勾選，提升為品質管理與申請策略。

This chapter preserves the two core tools in the original material. The first is a technical-skills inventory covering Python with NumPy, SciPy, Matplotlib, Pandas, and PyWavelets; R with ggplot2, Bioconductor, and DESeq2; MATLAB signal and image processing; SQL database management; cell culture, mesenchymal stem-cell isolation, and differentiation assays; PCR, qPCR, and Western blotting; confocal microscopy and flow cytometry; statistical testing and bioinformatics; machine-learning classification and clustering; CAD, 3D printing, and bioreactors; and scientific writing, presentation, and project management. The second is a capstone finalisation checklist covering literature review, methodology, results, discussion, and code. This chapter further explains how to elevate both tools from formal tick-boxes into instruments of quality management and application strategy.

## 雙語關鍵概念表 Bilingual Key Concepts

| 中文概念 | English concept | 操作性定義 Operational definition |
|---|---|---|
| 畢業專題收尾 | Capstone finalisation | 把研究、程式、圖表與文字整理成可提交、可檢查的完整作品 |
| 可重現性 | Reproducibility | 他人依相同資料、程式與參數能得到相同或等價結果 |
| 可運行性 | Runnability | 程式在說明所述環境中能由起點執行至終點而不中斷 |
| README 說明文件 | README documentation | 說明目的、安裝、資料、執行方式與預期輸出的入口文件 |
| 證據鏈 | Chain of evidence | 從原始資料到結論之間每一步都有紀錄可追溯 |
| 技能證據 | Skill evidence | 以作品、數據、圖表或報告支持履歷中的技能主張 |
| 研究計畫書 | Research proposal | 說明問題、缺口、方法、可行性與預期貢獻的申請文件 |
| 目的陳述 | Statement of purpose | 說明申請動機、準備程度、契合度與未來方向的文字 |
| 個人陳述 | Personal statement | 以個人經歷呈現價值、韌性與學術身分形成的敘事 |
| 推薦信 | Reference letter | 第三方對申請者能力與品格的獨立見證 |
| 文獻回顧 | Literature review | 系統整理既有知識、爭議與研究缺口的章節 |
| 方法可重現性 | Methodological reproducibility | 方法細節足以讓合格研究者重做研究 |
| 對照與控制 | Controls | 用以排除替代解釋的比較條件 |
| 限制 | Limitations | 影響結論適用範圍的已知弱點與邊界 |
| 未來方向 | Future directions | 由現有結果自然延伸的下一步研究 |
| 圖表說明 | Figure caption | 使圖表在不依賴正文時仍可理解的說明 |
| 版本控制 | Version control | 記錄檔案變更歷史並能回復至先前狀態的制度 |
| 品質門檻 | Quality gate | 未達預定標準便不進入下一階段的檢查點 |
| 申請契合度 | Programme fit | 申請者背景與目標課程或實驗室方向的匹配程度 |
| 學術身分 | Scholarly identity | 申請者如何理解自己作為研究者的角色與責任 |

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：作品即證據鏈 Mental Model 1: The Project as a Chain of Evidence

第一個心智模型把專題視為一條證據鏈，而不是一堆彼此無關的檔案。鏈的起點是研究問題與文獻缺口，接著是材料、資料來源與方法參數，再來是原始資料、清理步驟、分析程式、統計檢定、圖表、解釋與限制；任何一環缺失，讀者對結論的信任都會下降。例如一張漂亮的細胞存活率圖，若沒有細胞株、培養條件、重複次數、對照組與統計方法，便只是一張圖，而不是證據。收尾工作的價值，正在於逐環檢查並補上斷裂處。

The first mental model treats the capstone as a chain of evidence rather than a pile of unrelated files. The chain begins with the research question and the gap in the literature, proceeds through materials, data sources, and methodological parameters, and continues to raw data, cleaning steps, analysis code, statistical tests, figures, interpretation, and limitations. If any link is missing, the reader’s trust in the conclusion falls. A beautiful cell-viability figure, for example, is only a picture rather than evidence if it lacks the cell line, culture conditions, number of replicates, control group, and statistical method. The value of finalisation lies precisely in inspecting each link and repairing the breaks.

### 心智模型 2：讀者時間是最稀缺資源 Mental Model 2: Reader Time Is the Scarcest Resource

第二個心智模型提醒學生，審查者與招生委員的時間極為有限，他們通常先看標題、摘要、圖表、履歷與推薦信，再決定是否深入閱讀。因此文件結構本身就是一種論證：最重要的主張應放在最容易被看見的位置，圖表應能獨立傳達訊息，README 的第一屏應說明專案做什麼、如何執行、輸出什麼。把關鍵資訊埋在冗長段落或命名混亂的資料夾中，並不會顯得謙遜，只會使證據在被評估之前先被錯過。

The second mental model reminds students that reviewers and admissions committees have extremely limited time. They usually read the title, abstract, figures, curriculum vitae, and reference letters first, and only then decide whether to read deeply. Document structure is therefore itself a form of argument: the most important claims belong where they are most easily seen, figures should communicate independently, and the first screen of a README should state what the project does, how to run it, and what it produces. Burying key information in long paragraphs or chaotically named folders does not look modest; it merely causes evidence to be missed before it can be evaluated.

### 心智模型 3：技能是主張，作品是證據 Mental Model 3: Skills Are Claims and Artefacts Are Evidence

第三個心智模型區分技能主張與技能證據。履歷寫上「熟悉 Python」只是主張；能展示一段有文件說明、能重現專題圖表的程式，才是證據。寫上「流式細胞術」也只是主張；能說明閘門策略、對照、補償與判讀限制，才顯示真正的理解。原教材的技能字典列出程式語言、實驗技術、資料分析、工程與軟技能五大類，正確用法不是把每一項原封不動複製到履歷，而是逐項追問：我在哪個作品中使用過它？產出了什麼？能接受什麼程度的追問？

The third mental model distinguishes skill claims from skill evidence. Writing “proficient in Python” on a curriculum vitae is only a claim; showing documented code that reproduces a capstone figure is evidence. Writing “flow cytometry” is likewise only a claim; explaining gating strategy, controls, compensation, and interpretive limits demonstrates real understanding. The original skills dictionary lists programming languages, laboratory techniques, data analysis, engineering, and soft skills. Its correct use is not to copy every item unchanged into a curriculum vitae, but to ask of each item: in which artefact did I use it, what did it produce, and how much questioning can I withstand?

### 心智模型 4：完成度是加權總和而非感覺 Mental Model 4: Readiness Is a Weighted Sum, Not a Feeling

第四個心智模型把「差不多完成了」轉化為可量化的完成度。文獻回顧、方法、結果、討論與程式各有權重，每一部分再依檢查項目評分；權重應反映提交風險，例如方法不可重現或圖表統計未完成，比文字潤飾不足更致命。量化並非為了製造虛假精確，而是迫使學生看見自己迴避的部分：許多人反覆修改引言，卻遲遲不處理缺失的對照說明或無法運行的程式，正是因為感覺容易被熟悉感欺騙，而分數不會。

The fourth mental model converts “almost finished” into measurable readiness. Literature review, methodology, results, discussion, and code each carry a weight, and each section is scored against its checklist items. Weights should reflect submission risk: an irreproducible method or incomplete figure statistics is more damaging than imperfect prose polish. Quantification is not meant to manufacture false precision; it forces students to confront what they have been avoiding. Many repeatedly revise the introduction while postponing a missing control description or code that does not run, precisely because feelings are deceived by familiarity whereas scores are not.

完成度可用加權分數表示，其中每一部分的得分介於零與一之間，權重總和為一；當總分未達預先設定的門檻，或任何關鍵部分低於最低標準時，作品便不應被視為可提交。

Readiness can be expressed as a weighted score in which each section score lies between zero and one and the weights sum to one. When the total falls below a pre-set threshold, or any critical section falls below its minimum standard, the project should not be regarded as submittable.

$$
R=\sum_{i=1}^{5} w_i s_i,\qquad \sum_{i=1}^{5} w_i=1,\qquad 0\le s_i\le 1
$$

### 心智模型 5：申請文件是同一故事的不同切面 Mental Model 5: Application Documents Are Facets of One Story

第五個心智模型把專題報告、研究計畫書、目的陳述、個人陳述、履歷與推薦信視為同一學術故事的不同切面。專題證明過去能做什麼，研究計畫書證明未來想做什麼且做得到，目的陳述解釋為何選擇這個課程或實驗室，個人陳述呈現形成這些選擇的經歷與價值，履歷提供可快速掃描的事實清單，推薦信則由第三方確認敘事可信。若各文件彼此矛盾，例如履歷強調機器學習而計畫書只談濕實驗且不作連結，讀者便難以形成一致印象。

The fifth mental model treats the capstone report, research proposal, statement of purpose, personal statement, curriculum vitae, and reference letters as facets of one scholarly story. The capstone proves what the applicant has already done, the proposal shows what they intend to do next and that it is feasible, the statement of purpose explains why this programme or laboratory, the personal statement presents the experiences and values behind those choices, the curriculum vitae provides a rapidly scannable list of facts, and reference letters confirm credibility from a third party. If the documents contradict one another—for example, a curriculum vitae emphasising machine learning beside a proposal discussing only wet-laboratory work with no connection—the reader cannot form a coherent impression.

```mermaid
flowchart LR
    A[Capstone evidence] --> B[Research proposal]
    A --> C[CV skills]
    B --> D[Statement of purpose]
    C --> D
    E[Personal experience] --> F[Personal statement]
    A --> G[Reference letter]
    D --> H[Coherent application]
    F --> H
    G --> H
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：透明開放與競爭保護 Fundamental Disagreement 1: Transparency versus Competitive Protection

支持最大透明的一方主張，專題程式、資料處理步驟與參數應盡可能公開，因為科學主張的可信度來自可檢查性；Peng (2011) 與 Sandve et al. (2013) 都強調，可重現性不是附加裝飾，而是研究品質的一部分。對申請者而言，公開且整理良好的程式庫還能直接證明技術能力，讓未來導師在面試前便看見工作習慣。尤其在生物醫學工程中，分析流程常決定結論，隱藏流程等於要求讀者盲目信任作者。

The side favouring maximum transparency argues that capstone code, data-processing steps, and parameters should be as open as possible, because the credibility of a scientific claim comes from checkability. Peng (2011) and Sandve et al. (2013) both emphasise that reproducibility is not decorative addition but part of research quality itself. For an applicant, a public and well-organised repository also directly demonstrates technical competence, allowing a prospective supervisor to see working habits before an interview. In biomedical engineering especially, the analysis pipeline often determines the conclusion, so hiding the pipeline amounts to asking readers to trust the author blindly.

主張保護的一方則指出，透明並非沒有成本：未發表的方法可能被他人搶先使用，涉及病人或合作機構的資料可能受倫理與合約限制，品質未成熟的程式公開後也可能被誤用。這一方的最強論證不是「保密比較方便」，而是研究者對參與者、合作者與未來發表負有責任，必須先確認資料權利、去識別化與授權條件。成熟的折衷不是全有或全無，而是分層公開：公開方法與範例資料，限制敏感原始資料，並清楚說明存取條件。

The side favouring protection points out that transparency is not costless: unpublished methods may be used by others first, data involving patients or partner institutions may be constrained by ethics and contracts, and immature code may be misused once public. The strongest form of this argument is not that secrecy is convenient, but that researchers owe duties to participants, collaborators, and future publication, and must first confirm data rights, de-identification, and licensing conditions. The mature compromise is neither all nor nothing but layered openness: publish methods and example data, restrict sensitive raw data, and state access conditions clearly.

### 根本分歧 2：廣度展示與深度聚焦 Fundamental Disagreement 2: Breadth of Display versus Depth of Focus

支持廣度的一方認為，生物醫學工程本身是跨領域學科，履歷應呈現程式、實驗、影像、統計、工程設計與溝通的完整光譜，因為研究所訓練需要學生在團隊中補位，也需要在問題改變時快速學習。原教材技能清單同時包含 Python、R、MATLAB、SQL、細胞培養、分子生物學、影像、生物資訊、機器學習、CAD 與生物反應器，正反映這種跨域期待。對尚未確定細分方向的申請者而言，廣度能保留選擇彈性。

The side favouring breadth argues that biomedical engineering is intrinsically interdisciplinary, so a curriculum vitae should display the full spectrum of programming, laboratory work, imaging, statistics, engineering design, and communication, because postgraduate training requires students to fill gaps in a team and learn quickly when problems change. The original skills list simultaneously includes Python, R, MATLAB, SQL, cell culture, molecular biology, imaging, bioinformatics, machine learning, CAD, and bioreactors, reflecting exactly this interdisciplinary expectation. For applicants who have not yet settled on a subfield, breadth preserves flexibility of choice.

支持深度的一方反駁，列出二十項技能卻無一項能深入回答，反而暴露學習停留在接觸層次；招生者真正尋找的是能在某個方向上獨立推進問題的人。最強的深度論證指出，專題的價值在於證明申請者經歷過完整的困難循環：定義問題、設計方法、遭遇失敗、診斷原因、修正並解釋結果。若履歷把所有技能等量齊觀，最重要的深度證據會被稀釋，讀者反而記不住申請者是誰。

The side favouring depth replies that listing twenty skills without being able to answer deeply about any of them exposes learning that stopped at the level of exposure; admissions readers are really looking for someone who can advance a problem independently in a particular direction. The strongest depth argument notes that a capstone’s value lies in proving the applicant has lived through a complete cycle of difficulty: defining a problem, designing a method, encountering failure, diagnosing causes, revising, and interpreting results. If a curriculum vitae gives every skill equal weight, the most important evidence of depth is diluted and the reader remembers less about who the applicant is.

### 根本分歧 3：誠實呈現限制與策略性自我推銷 Fundamental Disagreement 3: Honest Limitations versus Strategic Self-Presentation

支持誠實呈現限制的一方主張，討論章節與申請文件都應主動說明樣本數不足、對照不完整、模型假設與外推邊界，因為能辨識自身研究弱點正是研究成熟度的標誌。Ioannidis (2005) 對研究偏誤與低檢定力的警告提醒我們，過度自信的主張往往最不可靠。對未來導師而言，一名知道結論何時不成立的學生，比一名只會宣稱成功的人更值得信任，也更容易被指導。

The side favouring honest presentation of limitations argues that both the discussion chapter and the application documents should proactively state insufficient sample size, incomplete controls, model assumptions, and boundaries of extrapolation, because recognising the weaknesses of one’s own research is precisely a mark of maturity. The warning by Ioannidis (2005) about bias and low statistical power reminds us that overconfident claims are often the least reliable. To a prospective supervisor, a student who knows when a conclusion does not hold is more trustworthy and more supervisable than one who only proclaims success.

支持策略性呈現的一方則提醒，申請本質上是競爭性溝通，文件篇幅有限，若把限制寫得比貢獻更醒目，讀者可能在理解價值之前先形成負面印象。這一方的最強論證不是鼓勵誇大或隱瞞，而是強調順序與比例：先清楚說明問題重要性與實際成果，再把限制框定為已理解、可處理的下一步，並提出具體改進方案。誠實與策略並非對立，真正的技巧在於讓限制成為研究判斷力的證據，而不是自我否定的清單。

The side favouring strategic presentation reminds us that application is inherently competitive communication with limited space; if limitations are written more prominently than contributions, readers may form a negative impression before understanding the value. The strongest form of this argument does not encourage exaggeration or concealment, but emphasises order and proportion: first state the importance of the problem and the actual results clearly, then frame limitations as understood and tractable next steps with concrete remedies. Honesty and strategy are not opposites; the real skill is to make limitations evidence of research judgement rather than a list of self-negation.

```mermaid
mindmap
  root((Week 24))
    Capstone
      Literature
      Methods
      Results
      Discussion
      Code
    Applications
      Proposal
      Purpose statement
      Personal statement
      CV
      References
    Quality
      Reproducibility
      Evidence
      Limitations
```

## 十個深度問題 Ten Deep Questions

1. 深度問題：若外部讀者只能閱讀專題的摘要、圖表與 README，他能否正確重述研究問題、主要方法、核心結果與最重要限制？Deep question: If an external reader reads only the abstract, figures, and README, can they correctly restate the research question, main method, core result, and most important limitation?
2. 深度問題：程式庫中的每張最終圖表，是否都能追溯到明確的原始資料、清理步驟、分析腳本與參數設定？Deep question: Can every final figure in the repository be traced to explicit raw data, cleaning steps, analysis scripts, and parameter settings?
3. 深度問題：履歷中的每一項技能主張，背後是否有作品、數據或可被追問的具體經驗支持？Deep question: Is every skill claim on the curriculum vitae supported by an artefact, data, or concrete experience that can withstand questioning?
4. 深度問題：方法章節是否詳細到讓另一名合格學生在不詢問作者的情況下重做研究？Deep question: Is the methodology detailed enough for another competent student to repeat the study without asking the author?
5. 深度問題：討論中的每個結論，是否都與結果中的證據強度相稱，而沒有把相關性誤述為因果性？Deep question: Is every conclusion in the discussion proportionate to the strength of evidence in the results, without misstating correlation as causation?
6. 深度問題：研究計畫書提出的問題，是否同時具備重要性、原創性與在申請課程時限內完成的可行性？Deep question: Does the question in the research proposal combine importance, originality, and feasibility within the timeframe of the target programme?
7. 深度問題：目的陳述是否具體說明為何選擇該實驗室或課程，而不是把校名替換後仍能套用於任何學校？Deep question: Does the statement of purpose explain specifically why this laboratory or programme was chosen, rather than remaining usable for any institution after swapping the name?
8. 深度問題：個人陳述中的經歷，是否真正解釋了申請者的價值與韌性，而不是只重述履歷的時間線？Deep question: Do the experiences in the personal statement genuinely explain the applicant’s values and resilience, rather than merely restating the curriculum vitae timeline?
9. 深度問題：推薦人是否擁有足夠的具體事例，能獨立見證申請者的研究能力、可靠度與成長？Deep question: Do referees have enough concrete examples to independently attest to the applicant’s research ability, reliability, and growth?
10. 深度問題：若專題結果不如預期，文件是否把失敗轉化為可學習的診斷與下一步假設，而不是掩蓋或過度辯解？Deep question: If the capstone results fell short of expectations, do the documents convert failure into learnable diagnosis and a next hypothesis, rather than concealment or excessive excuse-making?


## 五個深度探討 Five Deep Dives

### Deep Dive 1：把程式整理成可重現的研究儀器

原教材要求學生清理並記錄程式、撰寫包含安裝說明的 README、確保所有程式可運行，並產生報告所需的最終圖表。這四項要求看似行政瑣事，實際上共同定義了計算研究的可信標準：程式若只能在作者的電腦上以未記錄的步驟運行，其結果便依賴私人環境而非公開方法。Wilson et al. (2017) 提出良好計算實務，包括記錄程式如何運行、使用版本控制、把資料與程式分開、以及讓重複步驟自動化；這些原則在專題尺度上完全適用，而且正是未來實驗室評估學生是否能協作的依據。

The original material asks students to clean up and document code, create a README with setup instructions, ensure all code is runnable, and generate final figures for the report. These four requirements look like administrative chores, but together they define the credibility standard for computational research: if code runs only on the author’s computer through unrecorded steps, its results depend on a private environment rather than a public method. Wilson et al. (2017) propose good computational practices including recording how programs are run, using version control, separating data from code, and automating repeated steps. These principles apply fully at capstone scale and are exactly how a future laboratory judges whether a student can collaborate.

實作上，README 至少應包含專案目的、資料來源與存取條件、軟體版本與安裝方式、執行順序、主要參數、預期輸出與已知限制；檔案命名應反映內容而非日期堆疊，例如以分析對象與步驟命名，勝過使用含糊的最終版字樣。學生還應在乾淨環境中由頭執行一次完整流程，記錄運行時間與警告訊息，並確認圖表檔案確實由目前程式版本產生。這個「冷啟動測試」常揭露缺失的套件、絕對路徑與手動修改過的中間檔案，是收尾階段最值得投入的一小時。

In practice, a README should contain at least the project purpose, data sources and access conditions, software versions and installation method, execution order, main parameters, expected outputs, and known limitations. File names should reflect content rather than accumulated dates; naming by analysis target and step beats vague labels such as “final version.” Students should also run the complete pipeline once from the beginning in a clean environment, record runtime and warnings, and confirm that figure files are genuinely produced by the current code version. This “cold-start test” routinely exposes missing packages, absolute paths, and manually edited intermediate files, and is the most worthwhile hour of the finalisation stage.

可重現程度可用圖表追溯率量化：能由已記錄程式與資料重新產生的最終圖表數，除以最終圖表總數；目標應為一，若低於一，缺口必須在提交前逐項解釋或修復。

The degree of reproducibility can be quantified as a figure-traceability ratio: the number of final figures regenerable from documented code and data, divided by the total number of final figures. The target should be one; if it falls below one, each gap must be explained or repaired before submission.

$$
T=\frac{N_{\text{regenerable figures}}}{N_{\text{final figures}}},\qquad T_{\text{target}}=1
$$

```mermaid
sequenceDiagram
    participant Reader
    participant README
    participant Code
    participant Data
    participant Figures
    Reader->>README: Read purpose and setup
    Reader->>Code: Run documented pipeline
    Code->>Data: Load versioned inputs
    Code->>Figures: Generate outputs
    Figures-->>Reader: Compare with report
```

### Deep Dive 2：用檢查表管理五個章節的品質門檻

原教材的完成檢查表把專題分為文獻回顧、方法、結果、討論與程式五部分。文獻回顧需有完整初稿、經過同儕審閱、納入導師意見、參考文獻格式正確並核對字數；方法需詳細可重現、參數明確、對照定義清楚並包含時間線；結果需圖表齊全、統計完整、圖像高解析度且說明完整；討論需解釋發現、承認限制並提出未來方向；程式需有文件、可運行、附 README 且圖表可重現。這份清單的深層意義，是把「寫完了」拆解為二十一個可分別驗證的狀態。

The original finalisation checklist divides the capstone into literature review, methodology, results, discussion, and code. The literature review needs a complete draft, peer review, incorporated advisor feedback, correctly formatted references, and verified word count. The methodology must be detailed and reproducible, with specified parameters, defined controls, and an included timeline. Results require all figures generated, complete statistics, high-resolution images, and written captions. Discussion must interpret findings, acknowledge limitations, and outline future directions. Code must be documented, runnable, accompanied by a README, and able to reproduce figures. The deeper meaning of this list is to decompose “finished writing” into twenty-one separately verifiable states.

檢查表最容易被誤用為事後勾選儀式；正確用法是把它當作品質門檻與時間分配工具。學生應先獨立評分每一項，找出最低分章節，再把下一段工作時間投入該處，而不是繼續潤飾已達標的部分。同儕審閱與導師意見尤其不能留到最後一天，因為回饋可能要求重做分析或重寫論證，預留修訂時間本身就是專案管理能力的一部分。若某項無法完成，文件應誠實說明原因與影響，而不是讓讀者自行發現缺口。

A checklist is most easily misused as a retrospective ticking ritual; its correct use is as a quality gate and time-allocation tool. Students should first score each item independently, identify the lowest-scoring section, and invest the next block of work there rather than continuing to polish sections already meeting the standard. Peer review and advisor feedback especially must not be left to the final day, because feedback may require reanalysis or rewriting the argument, and reserving revision time is itself part of project-management competence. If an item cannot be completed, the document should honestly state the reason and its impact rather than leaving readers to discover the gap themselves.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> SelfCheck
    SelfCheck --> PeerReview
    PeerReview --> AdvisorFeedback
    AdvisorFeedback --> Revision
    Revision --> QualityGate
    QualityGate --> Submit: all gates pass
    QualityGate --> Revision: gaps remain
    Submit --> [*]
```

### Deep Dive 3：從技能字典到有層次的履歷敘事

原教材以 Python 字典形式呈現技術技能，類別包括程式語言、實驗技術、資料分析、工程與軟技能。程式方面列出 Python 的 NumPy、SciPy、Matplotlib、Pandas 與 PyWavelets，R 的 ggplot2、Bioconductor 與 DESeq2，MATLAB 的訊號與影像處理，以及 SQL 資料庫管理；實驗方面列出間質幹細胞分離與分化試驗、PCR、qPCR、西方墨點法、共聚焦顯微鏡與流式細胞術；分析方面列出 t 檢定、變異數分析、迴歸、DESeq2、BLAST、RNA 定序分析、基因本體富集、分類與聚類；工程方面列出 SolidWorks、Fusion 360、SLA 與 FDM 3D 列印、灌流培養與機械刺激生物反應器；軟技能則包括科學寫作、學術簡報、海報、時間線建立與文件管理。

The original material presents technical skills as a Python dictionary with categories for programming languages, laboratory techniques, data analysis, engineering, and soft skills. Programming includes Python with NumPy, SciPy, Matplotlib, Pandas, and PyWavelets; R with ggplot2, Bioconductor, and DESeq2; MATLAB signal and image processing; and SQL database management. Laboratory work includes mesenchymal stem-cell isolation and differentiation assays, PCR, qPCR, Western blotting, confocal microscopy, and flow cytometry. Analysis includes t-tests, analysis of variance, regression, DESeq2, BLAST, RNA-sequencing analysis, Gene Ontology enrichment, classification, and clustering. Engineering includes SolidWorks, Fusion 360, SLA and FDM 3D printing, and perfusion-culture and mechanical-stimulation bioreactors. Soft skills include scientific writing, academic talks, posters, timeline development, and documentation.

把字典轉化為履歷時，關鍵是分層與連結。第一層是與目標方向直接相關且有專題證據的核心技能，應寫明應用情境與產出，例如以 Python 與 PyWavelets 分析生理訊號並產生可重現圖表，或以 DESeq2 完成 RNA 定序差異表現分析。第二層是能獨立操作但深度較淺的支援技能，可簡列工具名稱。第三層是僅接觸過的技能，若無法回答基本追問便不應列出。如此分層既保留跨領域廣度，也讓讀者一眼看見申請者的專業重心。

When converting the dictionary into a curriculum vitae, the keys are layering and linkage. The first layer comprises core skills directly relevant to the target direction and supported by capstone evidence; these should state the application context and output, such as analysing physiological signals with Python and PyWavelets to produce reproducible figures, or completing RNA-sequencing differential-expression analysis with DESeq2. The second layer comprises supporting skills the applicant can operate independently but less deeply, which can be listed briefly by tool name. The third layer comprises skills merely encountered; if basic follow-up questions cannot be answered, they should not be listed. Such layering preserves interdisciplinary breadth while letting readers see the applicant’s professional centre of gravity at a glance.

技能主張的可信度可用證據強度概念表示：主張越具體、證據越可檢查、與目標方向越相關，讀者給予的信任越高；空泛的熟練程度形容詞幾乎不增加信任。

The credibility of a skill claim can be expressed through evidence strength: the more specific the claim, the more checkable the evidence, and the more relevant it is to the target direction, the more trust readers grant. Vague adjectives of proficiency add almost no trust.

$$
C = \text{specificity}\times\text{checkability}\times\text{relevance}
$$

```mermaid
flowchart TD
    A[Skills dictionary] --> B{Evidence available}
    B -->|Strong artefact| C[Core skill with output]
    B -->|Independent use| D[Supporting skill]
    B -->|Exposure only| E[Omit or learn first]
    C --> F[Layered CV]
    D --> F
```

### Deep Dive 4：研究計畫書、目的陳述與個人陳述的分工

原教材指出本週應投入研究計畫書最終稿、目的陳述、個人陳述、履歷更新與推薦信跟進。這三份文字最常見的失敗，是內容高度重疊：計畫書寫成自傳，目的陳述重述履歷，個人陳述又把計畫再講一次。正確分工是：研究計畫書回答「要研究什麼、為何重要、如何做、是否可行」；目的陳述回答「為何申請這個課程或實驗室、我已準備到什麼程度、畢業後往哪裡去」；個人陳述回答「哪些經歷塑造了我的價值、韌性與研究身分」。三者共享同一核心故事，但各自承擔不同論證功能。

The original material states that this week should be spent on the final research proposal, statement of purpose, personal statement, curriculum vitae updates, and reference-letter follow-ups. The most common failure of these three texts is heavy overlap: the proposal becomes an autobiography, the statement of purpose restates the curriculum vitae, and the personal statement retells the proposal. The correct division of labour is this: the research proposal answers what will be studied, why it matters, how it will be done, and whether it is feasible; the statement of purpose answers why this programme or laboratory, how prepared the applicant is, and where they are heading afterwards; the personal statement answers which experiences shaped their values, resilience, and research identity. All three share one core story but carry different argumentative functions.

研究計畫書的說服力來自問題與方法之間的緊密對應。每個研究目標都應有對應方法、預期產出、風險與替代方案；時間線應反映真實限制，包括倫理審批、樣本取得、儀器排程與分析時間。目的陳述的說服力來自具體契合：指出目標實驗室的具體研究方向、課程結構或設施，並說明它們如何補足申請者目前的缺口。個人陳述的說服力來自具體場景與反思，而非抽象形容詞；寫一次失敗實驗中如何診斷問題，勝過宣稱自己具備抗壓性。

A proposal’s persuasiveness comes from tight correspondence between questions and methods. Every research objective should have a matching method, expected output, risks, and alternatives; the timeline should reflect real constraints including ethics approval, sample access, instrument scheduling, and analysis time. A statement of purpose persuades through specific fit: naming the target laboratory’s concrete research directions, programme structure, or facilities, and explaining how they fill the applicant’s current gaps. A personal statement persuades through concrete scenes and reflection rather than abstract adjectives; describing how a failed experiment was diagnosed beats claiming to be resilient under pressure.

```mermaid
gantt
    title Week 24 finalisation plan
    dateFormat YYYY-MM-DD
    section Capstone
    Code cold-start test :a1, 2026-01-05, 2d
    Figures and captions :a2, after a1, 2d
    Discussion and limits :a3, after a2, 2d
    section Applications
    Proposal final draft :b1, 2026-01-05, 3d
    Purpose statement :b2, after b1, 2d
    Personal statement :b3, after b2, 2d
    CV and references :b4, after b3, 1d
```

### Deep Dive 5：推薦信與時間管理是隱形的品質訊號

推薦信常被學生視為自己無法控制的文件，於是只在截止前寄出一封請求便聽天由命。事實上，申請者能控制的環節很多：選擇真正了解自己工作的推薦人、提前數週提出請求、提供履歷與專題摘要、列出希望對方能見證的具體事例、清楚告知截止日期與提交方式，並在提交後致謝。這些行為本身就是專案管理與專業溝通的證據；反之，臨時催促與資料不全，會讓最支持你的老師也難以寫出有說服力的信。

Reference letters are often treated by students as documents beyond their control, so they send one request before the deadline and leave the rest to fate. In fact, applicants control many links in the chain: choosing referees who genuinely know their work, asking several weeks ahead, providing a curriculum vitae and capstone summary, listing concrete examples the referee can attest to, stating deadlines and submission methods clearly, and thanking referees afterwards. These behaviours are themselves evidence of project management and professional communication. Conversely, last-minute urgency and incomplete materials make it hard for even the most supportive teacher to write a persuasive letter.

時間管理同樣是隱形訊號。本週沒有新程式作業，正是為了讓學生把時間投入收尾與申請；若仍把所有文件壓到最後兩天，等於向自己證明尚未學會研究工作的節奏。合理安排應先處理不可逆或依賴他人的事項，例如推薦信請求與導師回饋，再處理可獨立完成的潤飾；同時預留緩衝給程式冷啟動失敗、圖表重做與格式問題。能提前完成並留出檢查時間的人，在研究所通常也更能管理長期實驗與論文時程。

Time management is likewise an invisible signal. This week has no new coding assignment precisely so students can invest time in finalisation and applications; compressing every document into the final two days proves to oneself that the rhythm of research work has not yet been learned. Sensible scheduling handles irreversible or other-dependent items first, such as reference requests and advisor feedback, then independent polishing, while reserving buffer for cold-start code failures, figure regeneration, and formatting problems. People who finish early and leave time for checking usually also manage long experiments and thesis schedules better in postgraduate study.

時間配置可用風險加權原則表示：任務的優先級隨截止壓力、失敗影響與他人依賴程度上升，隨可延後程度下降；先做高風險且依賴他人的工作，是本週排程的核心。

Time allocation can be expressed by a risk-weighting principle: a task’s priority rises with deadline pressure, impact of failure, and dependence on others, and falls with deferrability. Doing high-risk, other-dependent work first is the core of this week’s scheduling.

$$
P_j=\frac{D_j\times I_j\times (1+O_j)}{F_j}
$$

其中 $D_j$ 為截止壓力、$I_j$ 為失敗影響、$O_j$ 為他人依賴程度、$F_j$ 為可延後程度；此式是決策輔助而非精確測量，目的在迫使排序理由公開化。

Here $D_j$ is deadline pressure, $I_j$ is impact of failure, $O_j$ is dependence on others, and $F_j$ is deferrability. The expression is a decision aid rather than a precise measurement; its purpose is to force the reasons for ordering to become explicit.

## 原教材工具的保留版 Preserved Tools from the Original Material

以下程式碼保留原教材的技能字典與完成檢查表結構，作為學生自我盤點的起點；使用時應依前述分層原則刪減無證據項目，並把檢查表轉化為評分與排程工具，而非僅僅印出清單。

The following code preserves the structure of the original skills dictionary and finalisation checklist as a starting point for self-inventory. When using it, students should remove items without evidence according to the layering principle above and convert the checklist into a scoring and scheduling tool rather than merely printing a list.

```python
technical_skills = {
    "Python": ["NumPy", "SciPy", "Matplotlib", "Pandas", "PyWavelets"],
    "R": ["ggplot2", "Bioconductor", "DESeq2"],
    "MATLAB": ["Signal Processing", "Image Processing"],
    "SQL": ["Database management"],
    "Cell Culture": ["MSC isolation", "Differentiation assays"],
    "Molecular Biology": ["PCR", "qPCR", "Western blot"],
    "Imaging": ["Confocal", "Flow cytometry"],
    "Statistics": ["t-test", "ANOVA", "Regression", "DESeq2"],
    "Bioinformatics": ["BLAST", "RNA-seq analysis", "GO enrichment"],
    "Machine Learning": ["Classification", "Clustering"],
    "CAD": ["SolidWorks", "Fusion 360"],
    "3D Printing": ["SLA", "FDM"],
    "Bioreactor": ["Perfusion culture", "Mechanical stimulation"],
    "Scientific Writing": ["Papers", "Proposals", "Reports"],
    "Presentation": ["Academic talks", "Posters"],
    "Project Management": ["Timeline development", "Documentation"],
}

finalization_checklist = {
    "Literature Review": ["Complete draft", "Peer reviewed",
        "Advisor feedback incorporated", "References formatted",
        "Word count verified"],
    "Methodology": ["Detailed and reproducible", "Parameters specified",
        "Controls defined", "Timeline included"],
    "Results": ["All figures generated", "Statistics complete",
        "Figures high resolution", "Captions written"],
    "Discussion": ["Findings interpreted", "Limitations acknowledged",
        "Future directions outlined"],
    "Code": ["Documented", "Runnable", "README written",
        "Figures reproducible"],
}
```

## 十個深度問題詳解 Detailed Solutions to the Ten Deep Questions

### 詳解 1 Solution 1：摘要、圖表與 README 的一致性測試

檢驗方法是請一位未參與專題的同學只讀摘要、圖表與 README，然後口頭重述研究問題、方法、結果與限制，並把重述內容與作者原意逐項比對。落差通常出現在三處：摘要宣稱的結論比圖表證據更強，圖表說明缺少樣本數與統計方法，README 只寫安裝步驟卻不說明專案目的。修復順序應先對齊主張強度，再補圖表說明，最後重寫 README 開頭，使三者在第一分鐘內傳達同一個故事。

The test is to ask a classmate who did not participate in the project to read only the abstract, figures, and README, then restate the research question, method, results, and limitations aloud, comparing the restatement item by item with the author’s intent. Gaps usually appear in three places: the abstract claims more than the figure evidence supports, captions omit sample size and statistical methods, and the README gives installation steps without stating the project purpose. Repairs should first align claim strength, then complete captions, and finally rewrite the README opening so all three tell the same story within the first minute.

這一測試的價值在於模擬真實審查條件。審查者不會先花一小時理解你的資料夾結構，才決定是否認真閱讀；他們在最初幾分鐘形成的印象，決定後續閱讀的耐心與信任。能通過一致性測試的文件，等於替讀者鋪好進入研究的路徑，也證明作者理解自己的工作到足以簡潔表達的程度。

The value of this test is that it simulates real review conditions. Reviewers will not spend an hour understanding your folder structure before deciding whether to read seriously; the impression formed in the first minutes determines subsequent patience and trust. A document that passes the consistency test has paved the reader’s path into the research and proves the author understands the work well enough to express it concisely.

### 詳解 2 Solution 2：圖表追溯與冷啟動重現

每張最終圖表都應有一條可追溯路徑：原始資料檔案、清理腳本、分析腳本、參數與輸出檔案名稱應能一一對應。實作時可建立簡單對照表，逐圖記錄資料來源與產生腳本，並在乾淨環境中重新執行完整流程，確認輸出與報告版本一致。若某張圖曾在影像軟體中手動調整，必須記錄調整內容，或改回以程式產生；未記錄的手動步驟是可重現性的最大破口。

Every final figure should have a traceable path: raw data file, cleaning script, analysis script, parameters, and output file name should correspond one to one. In practice, students can build a simple mapping table recording the data source and generating script for each figure, then rerun the complete pipeline in a clean environment and confirm outputs match the report versions. If a figure was manually adjusted in image software, the adjustment must be recorded or the figure regenerated by code; unrecorded manual steps are the largest breach in reproducibility.

冷啟動測試還應檢查軟體版本與隨機種子。涉及隨機抽樣、聚類或機器學習分類的分析，若未固定種子，每次執行結果都可能不同，報告中的數字便無法核對。把版本、種子與參數寫入 README 或設定檔，不是形式主義，而是讓未來自己與合作者能在數月後重建同一個分析現場。

The cold-start test should also check software versions and random seeds. Analyses involving random sampling, clustering, or machine-learning classification may produce different results on each run if seeds are not fixed, making reported numbers unverifiable. Recording versions, seeds, and parameters in the README or a configuration file is not formalism; it allows one’s future self and collaborators to reconstruct the same analytical scene months later.

### 詳解 3 Solution 3：履歷技能的證據審計

逐項審計履歷技能時，每一項都應回答三個問題：我用它做過什麼具體作品？產出是什麼？我能回答哪一層次的追問？例如「Python」應連結到專題分析與可重現圖表，「qPCR」應能說明引子、內參基因與相對定量方法，「SolidWorks」應能展示設計圖與列印成品。無法回答者應降級為支援技能或刪除，並把騰出的版面留給核心技能的情境說明。

When auditing curriculum vitae skills item by item, each should answer three questions: what concrete artefact did I make with it, what was the output, and what level of follow-up questioning can I answer? “Python,” for example, should link to capstone analysis and reproducible figures; “qPCR” should support explanation of primers, reference genes, and relative quantification; “SolidWorks” should be backed by design drawings and printed objects. Items that cannot be answered should be demoted to supporting skills or removed, freeing space for contextual explanation of core skills.

審計的另一面是誠實標示熟練程度。把僅在課堂跟做過一次的技術寫成精通，面試時只需兩個追問便會暴露，並連帶損害其他真實主張的可信度。相反地，清楚區分核心、支援與接觸層次，反而顯示自我評估能力，而這正是研究所導師重視的特質，因為它預示學生知道何時需要求助。

The other side of the audit is honest labelling of proficiency. Describing a technique followed once in class as expert-level will be exposed by two interview questions and will damage the credibility of other, genuine claims. Clearly distinguishing core, supporting, and exposure levels instead demonstrates self-assessment ability, a trait postgraduate supervisors value because it predicts that the student knows when to seek help.

### 詳解 4 Solution 4：方法章節的可重做標準

方法章節的標準不是「我寫了很多」，而是「合格的他人能重做」。因此必須包含材料與來源、關鍵參數、對照定義、重複次數、排除標準、統計方法與時間線；凡是會影響結果的選擇，都不能只留在作者記憶中。以細胞培養為例，細胞株、代數、培養基、接種密度與處理時間都應記錄；以訊號分析為例，取樣率、濾波參數與特徵定義缺一不可。

The standard for a methodology chapter is not “I wrote a lot” but “a competent other person can repeat it.” It must therefore include materials and sources, key parameters, control definitions, numbers of replicates, exclusion criteria, statistical methods, and timeline; any choice affecting results must not live only in the author’s memory. For cell culture, the cell line, passage number, medium, seeding density, and treatment duration should all be recorded; for signal analysis, sampling rate, filtering parameters, and feature definitions are indispensable.

檢驗方法完整性的實用技巧，是標記正文中每一個「適當」「標準」「常規」等含糊詞，逐一換成數字或明確程序。這些詞彙往往掩蓋作者尚未做出的決定，或自以為眾所周知其實因實驗室而異的慣例。把含糊詞清零的過程，同時也是在提交前發現設計漏洞的最後機會。

A practical technique for testing methodological completeness is to mark every vague word such as “appropriate,” “standard,” or “routine” in the text and replace each with numbers or explicit procedures. Such words often conceal decisions the author has not yet made, or conventions assumed universal that actually vary by laboratory. Driving vague words to zero is also the last chance to discover design holes before submission.

### 詳解 5 Solution 5：讓結論強度與證據強度相稱

討論章節應逐條核對結論與證據：觀察到差異不等於證明機制，相關不等於因果，單一細胞株的結果不能直接外推至臨床，樣本數小的研究應承認估計不精確。寫法上，每個主要結論後應緊跟支持證據與邊界條件，例如說明效應在何種條件下出現、統計不確定性多大、有哪些替代解釋尚未排除。這種寫法不會削弱作品，反而顯示作者能駕馭證據。

The discussion chapter should check conclusions against evidence one by one: observing a difference is not proving a mechanism, correlation is not causation, results from a single cell line cannot be extrapolated directly to the clinic, and small-sample studies should acknowledge imprecise estimates. In writing, each major conclusion should be followed immediately by supporting evidence and boundary conditions—for example, under what conditions the effect appeared, how large the statistical uncertainty is, and which alternative explanations remain unexcluded. This style does not weaken the work; it shows the author can handle evidence responsibly.

限制段落應與未來方向連動：每個限制都對應一個具體改進，例如增加生物重複、加入機制性對照、擴大樣本來源或以獨立資料集驗證模型。當限制被寫成下一步研究的設計藍圖，讀者看到的不是缺陷清單，而是一名研究者如何把弱點轉化為問題的能力。

The limitations passage should connect to future directions: each limitation corresponds to a concrete improvement, such as adding biological replicates, including mechanistic controls, broadening sample sources, or validating a model on an independent dataset. When limitations are written as a design blueprint for the next study, readers see not a list of defects but a researcher’s ability to convert weaknesses into questions.

### 詳解 6 Solution 6：研究問題的重要性、原創性與可行性三角

好的研究計畫書同時通過三個測試：問題重要到值得投入數年，原創到不是重複既有工作，可行到能在課程時限與資源內完成。三者互相制衡：只談重要性容易寫成宏大願景，只談原創性容易脫離文獻脈絡，只談可行性則可能選了 trivial 的問題。寫作時應以文獻缺口證明重要與原創，以方法、時間線與替代方案證明可行，並明確指出專題經驗如何降低執行風險。

A good research proposal passes three tests simultaneously: the question is important enough to merit years of investment, original enough not to duplicate existing work, and feasible enough to complete within programme time and resources. The three constrain one another: importance alone becomes a grand vision, originality alone detaches from the literature, and feasibility alone may select a trivial problem. Writing should prove importance and originality through the literature gap, prove feasibility through methods, timeline, and alternatives, and state explicitly how capstone experience reduces execution risk.

可行性論證最忌空泛保證。與其寫「本研究將順利完成」，不如列出關鍵里程碑、每階段的產出、可能的失敗點與備案；例如樣本取得延誤時先完成分析流程驗證，儀器排程受限時調整實驗順序。能預見風險並提出應對的人，比宣稱毫無風險的人更可信。

Feasibility arguments must avoid empty assurance. Rather than writing that the study will proceed smoothly, list key milestones, outputs at each stage, likely failure points, and contingencies—for example, validating the analysis pipeline first if sample access is delayed, or reordering experiments if instrument scheduling is constrained. Someone who foresees risks and proposes responses is more credible than someone claiming there are none.

### 詳解 7 Solution 7：目的陳述的具體契合寫法

檢驗目的陳述的方法，是把校名與實驗室名稱遮住，看文字是否仍能原封不動投給另一所學校；若可以，便表示契合度寫得太空泛。具體寫法應指出目標實驗室的特定研究方向、方法或設施，說明它們與申請者專題經驗的銜接，以及申請者希望補足的訓練缺口。例如專題做過生理訊號分析的人，可以具體說明希望在某實驗室把訊號處理延伸至穿戴式裝置驗證，而不是只說對生物醫學工程充滿熱情。

The test for a statement of purpose is to cover the institution and laboratory names and see whether the text could be sent unchanged to another school; if it could, fit has been written too vaguely. Specific writing names the target laboratory’s particular research directions, methods, or facilities, explains their connection to the applicant’s capstone experience, and identifies the training gaps the applicant hopes to fill. Someone whose capstone analysed physiological signals, for instance, can explain concretely how they hope to extend signal processing to wearable-device validation in a particular laboratory, rather than merely declaring passion for biomedical engineering.

目的陳述還應呈現時間方向：過去的準備如何導向現在的申請，未來的目標如何使這個課程成為合理的一步。讀者評估的不只是能力，還有申請者是否理解自己要去哪裡，以及這個課程是否真的能把他送到那裡。方向清楚的人，即使背景不完美，也比方向模糊的高分申請者更容易被想像成未來的研究者。

A statement of purpose should also present temporal direction: how past preparation leads to the present application, and how future goals make this programme a rational step. Readers assess not only ability but also whether applicants understand where they are going and whether this programme can genuinely take them there. A person with clear direction, even with an imperfect background, is easier to imagine as a future researcher than a high-scoring applicant whose direction is blurred.

### 詳解 8 Solution 8：個人陳述以場景與反思取代時間線

個人陳述若只是把履歷事件依年份重述，便浪費了它唯一的功能：讓讀者看見申請者的內在判斷。有效寫法是選取少數關鍵場景，例如一次實驗連續失敗、一次跨領域合作的溝通困難、或一次在臨床觀察中意識到工程問題的時刻，寫清當時面對的選擇、採取的行動與事後理解。場景提供證據，反思提供意義，兩者合起來才構成可信的學術身分敘事。

If a personal statement merely restates curriculum vitae events by year, it wastes its unique function: letting readers see the applicant’s inner judgement. Effective writing selects a few key scenes—an experiment failing repeatedly, a communication difficulty in interdisciplinary collaboration, or a moment during clinical observation when an engineering problem became visible—and states clearly the choices faced, actions taken, and understanding reached afterwards. Scenes provide evidence and reflection provides meaning; together they constitute a credible narrative of scholarly identity.

反思必須具體到能改變行為。寫「我學會了堅持」太空泛；寫「我開始為每個實驗建立失敗紀錄，逐項排除培養條件、試劑與操作變因，兩週後定位問題」則顯示可遷移的工作方法。招生者從這種敘事推斷的，是申請者在研究所遇到困難時的實際反應模式。

Reflection must be concrete enough to change behaviour. Writing “I learned persistence” is too vague; writing “I began keeping a failure log for every experiment, eliminating culture conditions, reagents, and procedural variables one by one until the problem was located two weeks later” shows a transferable working method. From such narrative, admissions readers infer how the applicant will actually respond to difficulty in postgraduate study.

### 詳解 9 Solution 9：讓推薦人有材料可寫

推薦信的品質取決於推薦人手邊的材料。申請者應提前提供履歷、專題摘要、申請目標與截止日期，並列出對方親眼見證過的具體事例，例如在專題中如何處理數據異常、如何回應回饋、如何協助團隊。這些提示不是要求對方照抄，而是喚起記憶，使信件包含只有真正了解申請者的人才寫得出的細節；泛泛的讚美在招生閱讀中幾乎沒有鑑別力。

The quality of a reference letter depends on the materials in the referee’s hands. Applicants should provide in advance a curriculum vitae, capstone summary, application goals, and deadlines, and list concrete examples the referee personally witnessed—such as how data anomalies were handled in the capstone, how feedback was responded to, or how the team was supported. These prompts do not ask referees to copy; they awaken memory so the letter contains details only someone who truly knows the applicant could write. Generic praise has almost no discriminating power in admissions reading.

跟進的禮儀同樣重要：請求應提前數週，提醒應簡短有禮並附上提交連結與期限，提交後應致謝並告知結果。把推薦人當作需要被專案管理支援的合作者，而不是最後一刻的救火隊，本身就證明了申請者的專業成熟度。

Follow-up etiquette matters equally: requests should come several weeks ahead, reminders should be brief and polite with submission links and deadlines attached, and thanks plus outcome notification should follow submission. Treating referees as collaborators who deserve project-management support, rather than a last-minute fire brigade, itself demonstrates professional maturity.

### 詳解 10 Solution 10：把不如預期的結果寫成研究判斷力

專題結果不如預期是常態而非恥辱，關鍵在文件如何處理。第一步是誠實報告實際觀察，不挑選性呈現有利子集；第二步是系統診斷，區分技術失敗、設計缺陷、統計檢定力不足與假設本身不成立；第三步是提出可驗證的下一步假設與改進設計。能完成這三步的學生，證明了自己理解科學的運作方式，因為真實研究的大部分時間正是花在與不如預期的結果打交道。

Capstone results falling short of expectations are normal rather than shameful; what matters is how documents handle them. The first step is honest reporting of actual observations without selectively presenting favourable subsets. The second is systematic diagnosis, distinguishing technical failure, design flaws, insufficient statistical power, and a false hypothesis itself. The third is proposing a testable next hypothesis and improved design. A student who completes these three steps proves understanding of how science operates, because most real research time is spent dealing with results that disappoint.

申請文件中的失敗敘事應控制比例：用足夠篇幅顯示診斷能力，再把重心移回學到的技能與下一步計畫。掩蓋失敗會在面試追問時崩塌，過度沉溺失敗則讓讀者懷疑申請者的信心；最佳位置是把失敗寫成專題證據鏈中的一環，清楚標示它排除了什麼、揭示了什麼、以及如何改變了後續設計。

Failure narratives in application documents should control proportion: use enough space to show diagnostic ability, then shift the centre back to skills learned and next plans. Concealing failure collapses under interview questioning, while dwelling on it excessively makes readers doubt confidence. The best position is to write failure as one link in the capstone chain of evidence, marking clearly what it excluded, what it revealed, and how it changed subsequent design.

```mermaid
pie title Week 24 time allocation example
    "Capstone finalisation" : 40
    "Proposal and statements" : 35
    "CV update" : 10
    "References and buffer" : 15
```

## 結語 Conclusion

第二十四週沒有新程式作業、沒有程式提交，這正是它的教學設計：當工具與技術的學習告一段落，學生必須證明自己能把成果整理成他人可檢查、可信任、可延伸的學術作品。完成檢查表的二十一項、技能字典的分層審計、五份申請文件的分工協作，共同指向同一個能力——把私人努力轉化為公開證據。帶著這項能力進入研究所的人，不只是會做實驗或寫程式的人，而是能讓研究被看見、被驗證、被接續的人。祝申請順利。

Week 24 has no new coding assignment and no code submission, and that is precisely its pedagogical design: when learning tools and techniques pauses, students must prove they can organise results into scholarly work that others can check, trust, and extend. The twenty-one checklist items, the layered audit of the skills dictionary, and the division of labour among five application documents all point to one capability—converting private effort into public evidence. Someone entering postgraduate study with this capability is not merely a person who can run experiments or write code, but a person who can make research visible, verifiable, and continuable. Good luck with the applications.

## 參考文獻 References

- Ioannidis, J. P. A. (2005). Why most published research findings are false. *PLoS Medicine*, 2(8), e124.
- Nosek, B. A., et al. (2015). Promoting an open research culture. *Science*, 348(6242), 1422–1425.
- Peng, R. D. (2011). Reproducible research in computational science. *Science*, 334(6060), 1226–1227.
- Sandve, G. K., Nekrutenko, A., Taylor, J., & Hovig, E. (2013). Ten simple rules for reproducible computational research. *PLoS Computational Biology*, 9(10), e1003285.
- Wilkinson, M. D., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018.
- Wilson, G., et al. (2017). Good enough practices in scientific computing. *PLoS Computational Biology*, 13(6), e1005510.
