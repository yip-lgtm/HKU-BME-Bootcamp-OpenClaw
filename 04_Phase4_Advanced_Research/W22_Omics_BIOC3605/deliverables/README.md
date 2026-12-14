# Week 22 Deliverables — Omics (BIOC3605)

> **Due 截止**：End of Week 22 weekend, Sunday midnight（第 22 週週末星期日午夜）

> **Due**: End of Week 22 weekend, Sunday midnight
> **Submission 提交**：Push to `04_Phase4_Advanced_Research/W22_Omics_BIOC3605/deliverables/`

> **Submission**: Push to `04_Phase4_Advanced_Research/W22_Omics_BIOC3605/deliverables/`
> **Course identity 課程定位**：Phase 4 Advanced Research，BIOC3605 組學週。本文件是 deliverables 任務書，不是純筆記：每份交付物都要有可檢查的產出、計算、圖表與評分標準。

> **Course identity**: Phase 4 Advanced Research, the BIOC3605 omics week. This document is a deliverables brief, not pure notes: every deliverable must have checkable outputs, calculations, figures, tables, and marking criteria.

本週的核心問題只有一句：當測量單位從「一個基因」擴大到「全基因組、全轉錄組」，我們如何分清真訊號與多重檢驗、批次效應、連鎖不平衡製造出來的假訊號？RNA-seq 差異表達與 GWAS 表面上是兩條 pipeline，骨子裡是同一套統計紀律：先控制技術變異，再做推論，最後才談生物學故事。順序倒過來，故事寫得再漂亮也是在噪音上繡花。

This week has only one core question: when the unit of measurement expands from “one gene” to “the whole genome, the whole transcriptome”, how do we distinguish true signals from false signals manufactured by multiple testing, batch effects, and linkage disequilibrium? RNA-seq differential expression and GWAS look like two pipelines on the surface, but underneath they are the same statistical discipline: first control technical variation, then make inferences, and only at the end talk about the biological story. Reverse the order, and however beautifully the story is written, it is embroidery on noise.

## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| Omics | 組學 | genomics / transcriptomics / proteomics 的總稱 |
| RNA sequencing, RNA-seq | RNA 測序 | 量測轉錄本豐度 |
| Differentially expressed gene, DEG | 差異表達基因 | 處理組與對照組表達量顯著不同 |
| Organoid | 類器官 | 患者來源的三維培養模型 |
| Read | 讀段 | 一次測序讀出的短序列 |
| Paired-end | 雙端測序 | 同一片段兩端各讀一次 |
| Mapping rate | 比對率 | 成功比對到參考基因組的讀段比例 |
| Count matrix | 計數矩陣 | 基因 × 樣本的原始計數表 |
| Normalisation | 歸一化 | 校正測序深度與組成差異 |
| TPM | 每百萬轉錄本數 | 校正基因長度與深度的表達單位 |
| Fold change | 倍數變化 | 處理組除以對照組 |
| False discovery rate, FDR | 假發現率 | 顯著結果中假陽性的期望比例 |
| Enrichment analysis | 富集分析 | 檢驗基因集是否過度代表某通路 |
| Gene Ontology, GO | 基因本體論 | 生物過程、分子功能、細胞組分的受控詞彙 |
| Pathway | 通路 | KEGG 等資料庫定義的分子網絡 |
| Genome-wide association study, GWAS | 全基因組關聯研究 | 逐 SNP 檢驗與表型的關聯 |
| Single-nucleotide polymorphism, SNP | 單核苷酸多態性 | 人群中常見的單鹼基變異 |
| Linkage disequilibrium, LD | 連鎖不平衡 | 鄰近變異非隨機共遺傳 |
| Manhattan plot | 曼哈頓圖 | 按染色體位置畫 -log10 p 值 |
| QQ plot | 分位數-分位數圖 | 比較觀測與期望 p 值分佈 |
| Population stratification | 人群分層 | 祖源差異造成的混雜 |
| Batch effect | 批次效應 | 非生物學的系統性技術差異 |
| Volcano plot | 火山圖 | x 軸倍數變化、y 軸顯著性的散點圖 |
| Heatmap | 熱圖 | 以顏色顯示表達量矩陣 |

## 總覽：三份交付物如何互相咬合

```mermaid
flowchart TD
    A[Deliverable 1 RNA-seq] --> B[DEG list]
    B --> C[GO and KEGG enrichment]
    C --> D[Drug target hypothesis]
    E[Deliverable 2 GWAS] --> F[Significant SNPs]
    F --> G[LD blocks and annotation]
    G --> D
    D --> H[Deliverable 3 Reflection]
    H --> I[Capstone relevance]
```

Deliverable 1 從藥物擾動出發找下游基因，Deliverable 2 從人群變異出發找上游遺傳線索；兩者在「候選靶點」匯合。Deliverable 3 要求你判斷哪一條證據鏈對自己的 capstone 更可信，並說清楚計算資源的代價。

Deliverable 1 starts from drug perturbation to find downstream genes, while Deliverable 2 starts from population variation to find upstream genetic clues; the two converge on “candidate targets”. Deliverable 3 requires you to judge which chain of evidence is more credible for your own capstone, and to make clear the cost in computational resources.

---

## Deliverable 1: Bioinformatics Analysis Pipeline Report

### Type 類型

**Technical Report**（2000–2500 words + Python code）。情境：你是生技公司的 bioinformatics analyst，團隊對患者來源類器官（patient-derived organoids）做新抗癌藥處理後的 RNA-seq，要找出 (1) differentially expressed genes、(2) enriched pathways、(3) potential drug targets。

**Technical Report** (2000–2500 words + Python code). Scenario: you are a bioinformatics analyst at a biotechnology company, and the team has performed RNA-seq on patient-derived organoids after treatment with a new anticancer drug, in order to find (1) differentially expressed genes, (2) enriched pathways, and (3) potential drug targets.

### Required Sections 必備章節

**1. Introduction（約 300 words）**

**1. Introduction (about 300 words)**

- Cancer drug target rationale：藥物假設靶向哪個通路？為何需要轉錄組證據而非只看細胞存活率？

  Cancer drug target rationale: which pathway is the drug hypothesised to target? Why is transcriptome evidence needed rather than looking only at cell viability?
- Organoid model advantages：保留患者腫瘤的遺傳與組織結構異質性，比 2D cell line 更接近體內反應；同時承認其局限：無免疫微環境、無血管、培養批次差異大。

  Organoid model advantages: they preserve the genetic and tissue-structural heterogeneity of the patient's tumour and are closer to in vivo responses than 2D cell lines; at the same time, acknowledge their limitations: no immune microenvironment, no vasculature, and large culture-batch differences.
- RNA-seq experimental design：處理組與對照組各至少 3 個 biological replicates；隨機化培養與測序批次，避免「處理組全在週一測、對照組全在週五測」這種完全混雜設計。

  RNA-seq experimental design: at least 3 biological replicates each in the treatment and control groups; randomise culture and sequencing batches, avoiding a completely confounded design such as “the treatment group all sequenced on Monday and the control group all sequenced on Friday”.

**2. Methods（約 500 words）**

**2. Methods (about 500 words)**

- Sequencing parameters：Illumina NovaSeq，150 bp paired-end，30M reads/sample。寫明為何 30M 足夠：對人類蛋白編碼基因的差異表達，20–30M 雙端讀段通常已使中高表達基因的計數噪音低於生物學變異；低表達轉錄因子仍可能 underpowered。

  Sequencing parameters: Illumina NovaSeq, 150 bp paired-end, 30M reads/sample. State why 30M is sufficient: for differential expression of human protein-coding genes, 20–30M paired-end reads usually already bring counting noise for moderately and highly expressed genes below biological variation; lowly expressed transcription factors may still be underpowered.
- Analysis pipeline：FastQC（質控）→ Trimmomatic（去接頭與低質量鹼基）→ STAR（splice-aware alignment）→ featureCounts（基因層級計數）→ DESeq2（差異表達）。

  Analysis pipeline: FastQC (quality control) → Trimmomatic (removing adapters and low-quality bases) → STAR (splice-aware alignment) → featureCounts (gene-level counting) → DESeq2 (differential expression).
- Normalization：TPM 用於表達量展示與跨樣本比較；DESeq2 的 median-of-ratios size factor 用於差異檢驗。兩者不可互換，理由見 Deep Dive 2。

  Normalization: TPM is used for displaying expression levels and cross-sample comparison; DESeq2's median-of-ratios size factor is used for differential testing. The two are not interchangeable; see Deep Dive 2 for the reason.
- Enrichment：GO 與 KEGG，註明背景基因集（background set）必須是「本實驗檢測到的基因」，不是全基因組。

  Enrichment: GO and KEGG, noting that the background gene set must be “the genes detected in this experiment”, not the whole genome.

**3. Results（約 800 words）**

**3. Results (about 800 words)**

- (a) QC summary：每樣本 reads、Q30 比例、mapping rate、duplication rate；標出任何 outlier 樣本及處置。

  (a) QC summary: reads, Q30 proportion, mapping rate, and duplication rate for each sample; flag any outlier samples and how they were handled.
- (b) DE genes：top 10 upregulated、top 10 downregulated，附 log2 fold change 與 adjusted p-value。

  (b) DE genes: top 10 upregulated and top 10 downregulated, with log2 fold change and adjusted p-value.
- (c) Volcano plot：標註閾值線與代表性基因。

  (c) Volcano plot: annotate the threshold lines and representative genes.
- (d) GO enrichment：top 5 biological processes，附 gene ratio 與 FDR。

  (d) GO enrichment: top 5 biological processes, with gene ratio and FDR.
- (e) KEGG pathway enrichment：同上，並指出與藥物機制一致或矛盾的通路。

  (e) KEGG pathway enrichment: as above, and point out pathways consistent with or contradicting the drug mechanism.

**4. Discussion（約 300 words）**

**4. Discussion (about 300 words)**

- Drug mechanism interpretation：表達簽名是否支持預期靶點？

  Drug mechanism interpretation: does the expression signature support the expected target?
- Potential resistance mechanisms：例如 ABC transporter 上調、替代通路活化。

  Potential resistance mechanisms: for example, ABC transporter upregulation and activation of alternative pathways.
- Limitations：樣本數、類器官異質性、單一時間點、無蛋白層驗證。

  Limitations: sample size, organoid heterogeneity, a single time point, and no protein-level validation.

### Calculations Required 計算任務（Python）

1. 由模擬 count data 計算 TPM。

   Calculate TPM from simulated count data.
2. 以 fold change 與 p-value 做 DE 分析（教學版；正式報告須說明 DESeq2 的負二項模型）。

   Perform DE analysis using fold change and p-values (teaching version; the formal report must explain DESeq2's negative binomial model).
3. 套用 FDR 校正（Benjamini-Hochberg）。

   Apply FDR correction (Benjamini-Hochberg).
4. 產生 volcano plot 與 heatmap 的資料表與圖。

   Generate the data tables and figures for a volcano plot and a heatmap.
5. 做 GO enrichment（超幾何檢驗教學版）。

   Perform GO enrichment (teaching version using the hypergeometric test).

### Rubric 評分表

| Criterion | Points | 滿分長什麼樣 |
|---|---:|---|
| Pipeline completeness | 25 | QC 到 enrichment 每步有參數、有理由、有版本意識 |
| DE analysis accuracy | 25 | 歸一化正確、FDR 控制、閾值明示 |
| Visualization quality | 20 | 軸標籤、閾值線、圖注齊全，顏色可辨 |
| Biological interpretation | 15 | 機制、抗藥性、局限三者俱全且不誇大 |
| Code quality | 15 | 可重跑、有註解、隨機種子固定 |
| **Total** | **100** | |

```mermaid
sequenceDiagram
    participant Lab as Wet Lab
    participant Seq as NovaSeq
    participant Pipe as Pipeline
    participant Stats as DESeq2
    Lab->>Seq: organoid RNA libraries
    Seq->>Pipe: FASTQ 150 bp paired-end
    Pipe->>Pipe: FastQC and trimming
    Pipe->>Pipe: STAR alignment
    Pipe->>Stats: featureCounts matrix
    Stats-->>Pipe: DEG table with FDR
    Pipe-->>Lab: volcano heatmap enrichment
```

---

## Deliverable 2: GWAS Analysis Report

### Type 類型

**Technical Report**（1500 words + Python code）。任務：分析模擬的 type 2 diabetes GWAS 資料集，找出 (1) genome-wide significant SNPs、(2) LD blocks 與 candidate causal variants、(3) top hits 的 functional annotation。

**Technical Report** (1500 words + Python code). Task: analyse a simulated type 2 diabetes GWAS dataset to find (1) genome-wide significant SNPs, (2) LD blocks and candidate causal variants, and (3) functional annotation of the top hits.

### Calculations Required 計算任務

1. 每個 SNP 做 χ² test（病例/對照 × 等位基因計數）。

   Run a χ² test for each SNP (case/control × allele counts).
2. Bonferroni correction：全基因組顯著閾值約 5×10⁻⁸，推導見 Deep Dive 4。

   Bonferroni correction: the genome-wide significance threshold is about 5×10⁻⁸; see Deep Dive 4 for the derivation.
3. Manhattan plot：x 軸基因組位置、y 軸 -log₁₀(p)，畫出 5×10⁻⁸ 與 1×10⁻⁵ 兩條線。

   Manhattan plot: genomic position on the x-axis, -log₁₀(p) on the y-axis, with lines drawn at 5×10⁻⁸ and 1×10⁻⁵.
4. QQ plot：檢查 p 值分佈是否整體膨脹，計算 genomic inflation factor λ_GC。

   QQ plot: check whether the p-value distribution is inflated overall, and calculate the genomic inflation factor λ_GC.

### 報告必須回答的三件事

- **顯著性**：哪些 SNP 過了 5×10⁻⁸？效應量（odds ratio）多大？T2D 已知位點如 TCF7L2 的 OR 約 1.4，屬於「大效應」；多數位點 OR 只有 1.05–1.15。

  **Significance**: which SNPs pass 5×10⁻⁸? How large is the effect size (odds ratio)? Known T2D loci such as TCF7L2 have an OR of about 1.4, counting as a “large effect”; most loci have ORs of only 1.05–1.15.
- **定位**：顯著 SNP 所在的 LD block 有多寬？block 內有多少個 r² > 0.8 的代理變異？因果變異未必是 p 值最小的那個。

  **Localisation**: how wide is the LD block containing the significant SNP? How many proxy variants with r² > 0.8 are in the block? The causal variant is not necessarily the one with the smallest p-value.
- **註釋**：top hit 落在基因內、啟動子、增強子還是基因間區？最近的基因未必是效應基因，eQTL 證據更可靠。

  **Annotation**: does the top hit fall inside a gene, in a promoter, in an enhancer, or in an intergenic region? The nearest gene is not necessarily the effector gene; eQTL evidence is more reliable.

```mermaid
stateDiagram-v2
    [*] --> Genotyping
    Genotyping --> QC
    QC --> Association
    Association --> Significant
    Association --> Null
    Significant --> LDMapping
    LDMapping --> Annotation
    Annotation --> [*]
    Null --> [*]
```

---

## Deliverable 3: Weekly Reflection

### Type 類型

**Research Journal**（400–600 words）。逐題回答，不要寫成流水帳：

**Research Journal** (400–600 words). Answer question by question; do not write it as a running log:

1. Which omics approach (genomics, transcriptomics, proteomics) is most relevant to your capstone project? 給出理由：你的 capstone 問題是「變異在哪」「表達如何變」還是「蛋白實際做了什麼」？

   Which omics approach (genomics, transcriptomics, proteomics) is most relevant to your capstone project? Give your reasons: is your capstone question “where is the variant”, “how does expression change”, or “what does the protein actually do”?
2. What computational resources would you need for large-scale omics analysis? 估算：一個 30M reads 樣本的 FASTQ 約 2–3 GB 壓縮檔，STAR 索引約 30 GB 記憶體；100 個樣本就是 TB 級儲存與 HPC 排程問題。

   What computational resources would you need for large-scale omics analysis? Estimate: the FASTQ for one 30M-read sample is about a 2–3 GB compressed file, and the STAR index needs about 30 GB of memory; 100 samples becomes a problem of TB-scale storage and HPC scheduling.
3. Rate your confidence on the 5 mental models. 逐個給 1–5 分並寫一句「還不懂什麼」，對照下方心智模型自評。

   Rate your confidence on the 5 mental models. Give each a score of 1–5 and write one sentence on “what you still do not understand”, self-assessing against the mental models below.

---

## 5 個核心心智模型

### 模型 1：計數噪音服從負二項分佈，不是常態分佈（Anders 2010；Love 2014）

機制：RNA-seq 計數的變異有兩層：抽樣噪音（Poisson，變異數等於平均數）加上生物學重複之間的真實波動（dispersion）。DESeq2 以 negative binomial 模型同時估計兩者，並用 empirical Bayes 把低計數基因的 dispersion 向全體趨勢收縮。BME 應用：類器官藥物反應的 DEG 判定。具體數字：平均計數 10 的基因，Poisson 標準差約 3.2（32% 相對噪音）；平均計數 1000 時相對噪音只剩約 3%。所以「fold change = 2」在低計數基因可能只是噪音，在高計數基因卻是鐵證——只看 fold change 不看計數大小，必然誤判。

Mechanism: variation in RNA-seq counts has two layers: sampling noise (Poisson, where the variance equals the mean) plus genuine fluctuation among biological replicates (dispersion). DESeq2 uses a negative binomial model to estimate both simultaneously, and uses empirical Bayes to shrink the dispersion of low-count genes towards the overall trend. BME application: calling DEGs for organoid drug responses. Concrete numbers: for a gene with mean count 10, the Poisson standard deviation is about 3.2 (32% relative noise); at mean count 1000, the relative noise is only about 3%. So “fold change = 2” may be mere noise for a low-count gene yet conclusive evidence for a high-count gene — looking only at fold change and not at count size inevitably leads to misjudgement.

### 模型 2：歸一化校正的是「組成」而非只是深度（Robinson 2010；Love 2014）

機制：若藥物使少數高表達基因暴增，它們會吃掉測序讀段的份額，令所有其他基因看似下調（compositional bias）。DESeq2 的 median-of-ratios 與 edgeR 的 TMM 都假設「多數基因不變」，以穩健統計量估計 size factor。BME 應用：抗癌藥常引發大規模轉錄重編程，假設可能被打破，此時需 spike-in 對照。具體數字：若 5% 的基因佔據 50% 讀段且上調 4 倍，總讀段固定下，其餘基因的原始計數會被壓低約 33%，足以製造整批假性下調 DEG。

Mechanism: if a drug causes a few highly expressed genes to surge, they will consume a share of the sequencing reads, making all other genes appear downregulated (compositional bias). Both DESeq2's median-of-ratios and edgeR's TMM assume that “most genes do not change”, estimating the size factor with a robust statistic. BME application: anticancer drugs often trigger large-scale transcriptional reprogramming, so the assumption may break down, in which case spike-in controls are needed. Concrete numbers: if 5% of genes occupy 50% of reads and are upregulated 4-fold, then with total reads fixed, the raw counts of the remaining genes will be squeezed down by about 33%, enough to manufacture a whole batch of false downregulated DEGs.

### 模型 3：多重檢驗決定閾值，不是由習慣決定（Benjamini 1995；Storey 2003）

機制：檢驗 20,000 個基因時，即使藥物毫無作用，p < 0.05 也期望出現 1,000 個假陽性。Benjamini-Hochberg 程序控制 FDR：容忍顯著清單中有一定比例假貨，換取檢驗力。BME 應用：DEG 清單、GO 富集、GWAS 三處都要用，只是 GWAS 用更嚴的 family-wise 標準。具體數字：BH 在 q = 0.05 下報告 400 個 DEG，期望其中約 20 個是假的；這是設計上接受的代價，不是錯誤。

Mechanism: when testing 20,000 genes, even if the drug has no effect at all, p < 0.05 is expected to produce 1,000 false positives. The Benjamini-Hochberg procedure controls the FDR: it tolerates a certain proportion of false entries in the significant list in exchange for power. BME application: DEG lists, GO enrichment, and GWAS all need it, except that GWAS uses the stricter family-wise standard. Concrete numbers: if BH reports 400 DEGs at q = 0.05, about 20 of them are expected to be false; this is a cost accepted by design, not an error.

### 模型 4：LD 使 GWAS 訊號成「區塊」而非「點」（Visscher 2017；Purcell 2007）

機制：鄰近 SNP 因重組率低而相關（r² 高），一個因果變異會讓整段 LD block 的 SNP 都顯著。Manhattan plot 上的「塔」寬度反映 LD 結構，不反映因果變異數目。BME 應用：T2D 位點的 fine-mapping 與靶點提名。具體數字：歐洲人群中 LD block 常跨 10–100 kb，內含數十個 r² > 0.8 的 SNP；非洲人群 LD 較短，同一位點的候選區間可縮小數倍，這是跨祖源研究縮小因果區間的原理。

Mechanism: neighbouring SNPs are correlated because the recombination rate is low (high r²), so one causal variant makes SNPs across the whole LD block significant. The width of a “tower” on a Manhattan plot reflects LD structure, not the number of causal variants. BME application: fine-mapping and target nomination at T2D loci. Concrete numbers: in European populations, LD blocks commonly span 10–100 kb and contain dozens of SNPs with r² > 0.8; in African populations LD is shorter, and the candidate interval at the same locus can shrink several-fold, which is the principle behind using cross-ancestry studies to narrow causal intervals.

### 模型 5：富集分析是「相對背景的過度代表」（Ashburner 2000；Kanehisa 2000）

機制：GO/KEGG 富集用超幾何檢驗問：DEG 清單中屬於某通路的基因比例，是否高於背景基因集中的比例。背景選錯，結論全錯：用全基因組作背景，任何在類器官中高表達的組織特異通路都會「顯著」。BME 應用：由 DEG 推藥物機制與抗藥通路。具體數字：背景 15,000 個檢測基因、通路含 200 個、DEG 500 個中命中 30 個，期望命中只有 6.7 個，富集約 4.5 倍；若背景誤用 25,000 個全基因組基因，期望值與 p 值都會被系統性扭曲。

Mechanism: GO/KEGG enrichment uses the hypergeometric test to ask whether the proportion of genes in the DEG list belonging to a pathway is higher than the proportion in the background gene set. Choose the wrong background and every conclusion is wrong: with the whole genome as background, any tissue-specific pathway highly expressed in organoids will appear “significant”. BME application: inferring drug mechanism and resistance pathways from DEGs. Concrete numbers: with a background of 15,000 detected genes, a pathway containing 200 genes, and 30 hits among 500 DEGs, the expected number of hits is only 6.7, an enrichment of about 4.5-fold; if the background mistakenly uses 25,000 whole-genome genes, both the expected value and the p-value are systematically distorted.

```mermaid
mindmap
  root((Omics Week 22))
    RNA-seq
      QC and alignment
      Negative binomial DE
      FDR control
    GWAS
      Chi-square test
      Bonferroni threshold
      LD blocks
    Interpretation
      GO enrichment
      KEGG pathways
      Drug targets
```

---

## 3 個根本分歧

### 分歧 1：DE 分析該用 FDR 還是 family-wise error rate？

主張 FDR 的一方（Benjamini 1995 的傳統）：探索性轉錄組學的目的是產生候選清單供後續驗證，容忍 5% 假貨換取大幅檢驗力，否則弱但真實的藥物效應全被埋沒。主張嚴格控制的一方：當 DEG 清單直接用於提名藥物靶點、投入數年開發成本時，一個假靶點的代價遠高於漏掉一個真靶點，應接近 Bonferroni 標準。含義：閾值不是統計品味，而是下游決策成本的函數；報告必須寫明清單用途，再選閾值。本週 Deliverable 1 用 FDR，Deliverable 2 用 Bonferroni，正是兩種成本結構的對照。

The side advocating FDR (the tradition of Benjamini 1995): the purpose of exploratory transcriptomics is to generate a candidate list for follow-up validation, tolerating 5% false entries in exchange for greatly increased power; otherwise weak but real drug effects would all be buried. The side advocating strict control: when a DEG list is used directly to nominate drug targets and commit years of development cost, the cost of one false target far exceeds that of missing one true target, so the standard should approach Bonferroni. Implication: the threshold is not a matter of statistical taste but a function of downstream decision costs; the report must state what the list will be used for, then choose the threshold. This week Deliverable 1 uses FDR and Deliverable 2 uses Bonferroni, precisely a contrast between two cost structures.

### 分歧 2：GWAS 的效應基因該由「最近基因」還是「功能證據」決定？

最近基因派：多數位點的效應基因確實在附近，命名方便、假設可檢驗，TCF7L2 等經典 T2D 位點即屬此類。功能證據派：大量位點落在基因間增強子，效應基因可以遠在數百 kb 外（如 FTO 位點實際調控 IRX3 而非 FTO 本身），只看距離會系統性提名錯誤靶點，藥物開發因此白費。含義：報告 top hits 時必須區分「位點名稱」與「效應基因證據等級」，並優先引用 eQTL colocalisation 而非距離。

The nearest-gene camp: for most loci the effector gene really is nearby, naming is convenient, hypotheses are testable, and classic T2D loci such as TCF7L2 fall into this category. The functional-evidence camp: many loci fall in intergenic enhancers, and the effector gene can be hundreds of kb away (for example, the FTO locus actually regulates IRX3 rather than FTO itself); looking only at distance systematically nominates the wrong target, and drug development is wasted as a result. Implication: when reporting top hits, you must distinguish “locus name” from “evidence level for the effector gene”, and cite eQTL colocalisation in preference to distance.

### 分歧 3：類器官 RNA-seq 能否外推到患者藥物反應？

樂觀派：患者來源類器官保留腫瘤遺傳背景，藥物敏感性與臨床反應已有相關性報導，轉錄簽名可作生物標誌物。懷疑派：類器官缺免疫細胞、血管與藥物代謝環境，培養選擇壓力會改變克隆組成，單一時間點的表達變化未必預測長期抗藥。含義：Discussion 必須把「機制證據」與「臨床預測證據」分開寫，前者本週資料可以支持，後者不能；把兩者混為一談是本週最常見的扣分點。

The optimistic camp: patient-derived organoids retain the tumour's genetic background, drug sensitivity has been reported to correlate with clinical response, and transcriptional signatures can serve as biomarkers. The sceptical camp: organoids lack immune cells, vasculature, and the drug-metabolism environment, culture selection pressure changes clonal composition, and expression changes at a single time point may not predict long-term resistance. Implication: the Discussion must write “mechanistic evidence” and “clinical prediction evidence” separately — this week's data can support the former but not the latter; conflating the two is the most common source of lost marks this week.

---

## 10 個深度問題

1. 為何 TPM 適合展示表達量、卻不適合直接拿去做差異檢驗？

   Why is TPM suitable for displaying expression levels, yet not suitable for feeding directly into differential testing?
2. 一個基因 log2 fold change = 3 但 adjusted p = 0.4，另一個 log2FC = 0.6 但 padj = 10⁻⁸，哪個更可信？為什麼？

   One gene has log2 fold change = 3 but adjusted p = 0.4, and another has log2FC = 0.6 but padj = 10⁻⁸; which is more credible? Why?
3. 處理組與對照組若在不同日期測序，DESeq2 能否靠統計方法救回來？為什麼？

   If the treatment and control groups are sequenced on different dates, can DESeq2 rescue the experiment by statistical methods? Why?
4. BH 程序在 q = 0.05 下報告 400 個 DEG，「5%」精確指什麼、不指什麼？

   When the BH procedure reports 400 DEGs at q = 0.05, what exactly does “5%” mean, and what does it not mean?
5. GO 富集的背景基因集選錯會如何製造假通路？給出數字例子。

   How can choosing the wrong background gene set for GO enrichment manufacture false pathways? Give a numerical example.
6. GWAS 閾值 5×10⁻⁸ 從哪裡來？它假設了多少個獨立檢驗？

   Where does the GWAS threshold of 5×10⁻⁸ come from? How many independent tests does it assume?
7. QQ plot 整體膨脹（λ_GC = 1.25）可能有哪些成因？如何區分人群分層與真實多基因訊號？

   What might cause overall inflation of a QQ plot (λ_GC = 1.25)? How do you distinguish population stratification from genuine polygenic signal?
8. Manhattan plot 上一座寬塔代表一個還是多個因果變異？如何判斷？

   Does a wide tower on a Manhattan plot represent one or multiple causal variants? How do you judge?
9. SNP 的 odds ratio = 1.08、p = 10⁻¹²，對個人 T2D 風險預測與對藥物靶點提名分別意味什麼？

   What does a SNP with odds ratio = 1.08 and p = 10⁻¹² mean, respectively, for individual T2D risk prediction and for drug-target nomination?
10. 若藥物使全轉錄組整體上調（global amplification），median-of-ratios 歸一化會得出什麼結論？如何設計實驗偵測這種情況？

   If a drug upregulates the whole transcriptome (global amplification), what conclusion will median-of-ratios normalisation reach? How would you design an experiment to detect this situation?

```mermaid
graph LR
    A[Raw counts] --> B[Size factors]
    B --> C[Dispersion estimate]
    C --> D[Wald test]
    D --> E[BH adjustment]
    E --> F[DEG list]
    F --> G[Enrichment]
    G --> H[Target nomination]
```


---

## Deep Dive 1：TPM 與歸一化 — 表達量不是計數

原始計數受兩個技術因素支配：測序深度（讀段總數）與基因長度（長基因天然收集更多片段）。TPM 先把計數除以有效長度（kb），再縮放到每百萬總和，令每個樣本的 TPM 總和恆為 10⁶，跨樣本可比。

Raw counts are governed by two technical factors: sequencing depth (the total number of reads) and gene length (long genes naturally collect more fragments). TPM first divides the count by the effective length (kb), then scales to a per-million total, so that each sample's TPM values always sum to 10⁶ and are comparable across samples.

$$TPM_i = \frac{c_i / l_i}{\sum_j c_j / l_j} \times 10^6$$

其中 $c_i$ 是基因 $i$ 的原始計數，$l_i$ 是其有效長度（kb），分母是全體基因的長度校正率總和。數值例子：某樣本中基因 A 計數 2000、長 2 kb，率為 1000；基因 B 計數 500、長 0.5 kb，率同樣是 1000。若全體率總和為 250,000，則兩者 TPM 都是 $1000/250000 \times 10^6 = 4000$。原始計數差 4 倍，表達量其實相同——這正是長度校正的意義。

Here $c_i$ is the raw count of gene $i$, $l_i$ is its effective length (kb), and the denominator is the sum of length-corrected rates over all genes. Numerical example: in one sample, gene A has a count of 2000 and length 2 kb, giving a rate of 1000; gene B has a count of 500 and length 0.5 kb, giving the same rate of 1000. If the total rate over all genes is 250,000, then both have TPM of $1000/250000 \times 10^6 = 4000$. The raw counts differ 4-fold, yet the expression levels are actually the same — that is exactly the point of length correction.

但 TPM 是比例量：所有基因 TPM 總和固定，一個基因上升必然擠壓其他基因。DE 檢驗需要的是計數的抽樣分佈資訊（計數 10 與計數 10,000 的可信度天差地遠），TPM 把這層資訊抹掉了。所以 DESeq2 直接用原始計數加 size factor 建模，TPM 只用於圖表展示與跨基因比較。真實案例：類器官藥物實驗中，若只報 TPM 倍數變化而不報計數與 padj，審稿人無法判斷低表達轉錄因子的「8 倍上調」是訊號還是 2 個讀段變 16 個讀段的噪音。

But TPM is a proportional quantity: the TPM values of all genes sum to a fixed total, so a rise in one gene necessarily squeezes the others. DE testing needs the sampling-distribution information in the counts (a count of 10 and a count of 10,000 differ enormously in credibility), and TPM wipes that layer of information away. That is why DESeq2 models raw counts directly with size factors, while TPM is used only for figure display and cross-gene comparison. Real case: in an organoid drug experiment, if you report only TPM fold changes without counts and padj, a reviewer cannot judge whether an “8-fold upregulation” of a lowly expressed transcription factor is signal or noise from 2 reads becoming 16 reads.

```python
import numpy as np
import pandas as pd

def compute_tpm(counts: pd.DataFrame, lengths_kb: pd.Series) -> pd.DataFrame:
    """counts: genes x samples raw counts; lengths_kb: effective length per gene."""
    rates = counts.div(lengths_kb, axis=0)          # length correction
    scale = rates.sum(axis=0) / 1e6                  # per-sample scaling
    return rates.div(scale, axis=1)                  # TPM, columns sum to 1e6

# sanity check: each column must sum to 1,000,000
# assert np.allclose(tpm.sum(axis=0), 1e6)
```

解讀要點：函數刻意不做任何統計檢驗。TPM 表回答「表達量大概多少」，不回答「差異是否顯著」；把兩件事分開，是本週第一個紀律。

Interpretation point: the function deliberately performs no statistical test. A TPM table answers “roughly how much is expressed”, not “is the difference significant”; keeping those two things separate is the first discipline of this week.

## Deep Dive 2：負二項模型與 DESeq2 — 為何不用 t-test

對計數做 t-test 有兩個問題：變異數隨平均數增大（heteroscedasticity），且低計數分佈嚴重右偏。DESeq2（Love 2014）用負二項分佈建模：

Running a t-test on counts has two problems: the variance grows with the mean (heteroscedasticity), and the distribution at low counts is severely right-skewed. DESeq2 (Love 2014) models the data with a negative binomial distribution:

$$K_{ij} \sim NB(\mu_{ij} = s_j q_{ij},\ \alpha_i), \qquad Var(K_{ij}) = \mu_{ij} + \alpha_i \mu_{ij}^2$$

其中 $K_{ij}$ 是基因 $i$ 在樣本 $j$ 的計數，$s_j$ 是樣本 size factor，$q_{ij}$ 是真實相對表達量，$\alpha_i$ 是基因專屬 dispersion。變異數公式第一項是 Poisson 抽樣噪音，第二項是生物學波動；當 $\mu$ 大時第二項主導，這解釋了為何加深測序對高表達基因的檢驗力幫助有限——瓶頸是生物學重複數，不是讀段數。

Here $K_{ij}$ is the count of gene $i$ in sample $j$, $s_j$ is the sample size factor, $q_{ij}$ is the true relative expression level, and $\alpha_i$ is the gene-specific dispersion. The first term of the variance formula is Poisson sampling noise and the second is biological fluctuation; when $\mu$ is large the second term dominates, which explains why deeper sequencing helps power only limitedly for highly expressed genes — the bottleneck is the number of biological replicates, not the number of reads.

數值例子：$\mu = 100$、$\alpha = 0.1$ 時，變異數 $= 100 + 0.1 \times 10000 = 1100$，標準差約 33。忽略 dispersion 的 Poisson 模型只會給標準差 10，p 值被低估約三個數量級量級，假 DEG 遍地。Anders 2010 奠定此框架，Robinson 2010 的 edgeR 用類似思路；兩者結論大體一致，分歧多在低計數基因的收縮強度。

Numerical example: when $\mu = 100$ and $\alpha = 0.1$, the variance is $= 100 + 0.1 \times 10000 = 1100$, giving a standard deviation of about 33. A Poisson model that ignores dispersion would give a standard deviation of only 10, underestimating p-values by roughly three orders of magnitude, with false DEGs everywhere. Anders 2010 laid the foundations of this framework, and edgeR from Robinson 2010 uses a similar approach; the two broadly agree in their conclusions, differing mostly in the strength of shrinkage for low-count genes.

真實案例：3 對 3 的類器官實驗中，dispersion 估計極不穩定，DESeq2 的 empirical Bayes 收縮是救命稻草；若改用每基因獨立 t-test，top DEG 清單會被低計數噪音基因佔據，GO 富集隨之全盤失真。

Real case: in a 3-versus-3 organoid experiment, dispersion estimates are extremely unstable, and DESeq2's empirical Bayes shrinkage is a lifeline; if you instead use a separate t-test for each gene, the top DEG list will be occupied by low-count noise genes, and the GO enrichment will be distorted across the board as a result.

## Deep Dive 3：FDR 與 Benjamini-Hochberg — 假貨比例的合約

BH 程序（Benjamini 1995）：把 $m$ 個 p 值由小到大排序 $p_{(1)} \le \dots \le p_{(m)}$，找最大的 $k$ 使下式成立，則前 $k$ 個全部宣佈顯著。

The BH procedure (Benjamini 1995): sort the $m$ p-values from smallest to largest, $p_{(1)} \le \dots \le p_{(m)}$, find the largest $k$ such that the following holds, and declare the first $k$ all significant.

$$p_{(k)} \le \frac{k}{m} q$$

其中 $q$ 是目標 FDR（如 0.05）。直觀理解：排名越靠後，允許的 p 值門檻越寬，因為此時顯著清單夠長，容忍的假貨絕對數也多。數值例子：$m = 20000$、$q = 0.05$，排名第 100 的基因門檻是 $100/20000 \times 0.05 = 0.00025$；排名第 1000 的門檻是 0.0025。兩者都遠嚴於 0.05，這正是校正的份量。

Here $q$ is the target FDR (for example 0.05). Intuitively: the further back a gene ranks, the more lenient the allowed p-value threshold, because by then the significant list is long enough that the tolerated absolute number of false entries is also larger. Numerical example: with $m = 20000$ and $q = 0.05$, the threshold for the gene ranked 100th is $100/20000 \times 0.05 = 0.00025$; the threshold for the gene ranked 1000th is 0.0025. Both are far stricter than 0.05, which is exactly the weight of the correction.

Storey 2003 的 q-value 進一步估計真零假設比例 $\pi_0$，當大量基因真的有差異時可放寬門檻。真實案例：強效藥物處理的類器官可能有 30% 基因真差異，$\pi_0 \approx 0.7$，Storey 方法比 BH 多找回一批真 DEG；但若實驗其實無效應，估計 $\pi_0$ 的不穩定性反而引入風險。報告時寫明用哪種校正與理由，比只寫「padj < 0.05」專業得多。

The q-value of Storey 2003 further estimates the proportion of true null hypotheses, $\pi_0$; when many genes genuinely differ, the threshold can be relaxed. Real case: organoids treated with a potent drug may have 30% of genes truly differing, with $\pi_0 \approx 0.7$, and Storey's method recovers an extra batch of true DEGs compared with BH; but if the experiment actually has no effect, instability in estimating $\pi_0$ introduces risk instead. Stating which correction you used and why is far more professional than writing only “padj < 0.05”.

```python
import numpy as np

def bh_adjust(pvals: np.ndarray) -> np.ndarray:
    """Benjamini-Hochberg adjusted p-values, same order as input."""
    p = np.asarray(pvals, dtype=float)
    m = p.size
    order = np.argsort(p)
    ranked = p[order] * m / (np.arange(m) + 1)      # p(k) * m / k
    ranked = np.minimum.accumulate(ranked[::-1])[::-1]  # enforce monotonicity
    out = np.empty(m)
    out[order] = np.clip(ranked, 0, 1)
    return out
```

注意單調性步驟：adjusted p-value 必須隨原始排名單調不減，漏掉這步是學生實作最常見的 bug。

Note the monotonicity step: adjusted p-values must be non-decreasing with the original ranking; omitting this step is the most common bug in student implementations.

## Deep Dive 4：GWAS 檢驗與 5×10⁻⁸ 閾值 — 獨立檢驗的計數

每個 SNP 的基本檢驗是 2×2 列聯表（病例/對照 × 參考/變異等位基因）的 χ² 檢驗：

The basic test for each SNP is a χ² test on a 2×2 contingency table (case/control × reference/variant allele):

$$\chi^2 = \sum \frac{(O - E)^2}{E}, \qquad df = 1$$

其中 $O$ 是觀測計數、$E$ 是「等位基因頻率與疾病無關」假設下的期望計數。數值例子：1000 病例與 1000 對照，變異等位基因頻率病例 30%、對照 25%，即計數 600/1400 對 500/1500。合併頻率 27.5%，期望病例變異數 550。χ² 約為 $(50^2/550 + 50^2/1450) \times 2 \approx 12.5$，p 約 0.0004——看似顯著，但離全基因組標準差四個數量級。Odds ratio 約 $(600/1400)/(500/1500) \approx 1.29$。

Here $O$ is the observed count and $E$ is the expected count under the assumption that “allele frequency is unrelated to disease”. Numerical example: 1000 cases and 1000 controls, with variant allele frequencies of 30% in cases and 25% in controls, that is, counts of 600/1400 versus 500/1500. The pooled frequency is 27.5%, and the expected number of variant alleles in cases is 550. χ² is about $(50^2/550 + 50^2/1450) \times 2 \approx 12.5$, with p about 0.0004 — seemingly significant, but four orders of magnitude away from the genome-wide standard. The odds ratio is about $(600/1400)/(500/1500) \approx 1.29$.

閾值推導：人類基因組約有 10⁶ 個「獨立」的常見變異區塊（LD 使相鄰 SNP 不獨立），Bonferroni 校正 $0.05 / 10^6 = 5 \times 10^{-8}$。Price 2006 的主成分方法處理人群分層：把祖源主成分放入迴歸作共變量，否則祖源相關的等位基因頻率差異會冒充疾病關聯。Purcell 2007 的 PLINK 把這套流程工具化，Visscher 2017 總結了 GWAS 十年的方法學教訓。

Threshold derivation: the human genome has about 10⁶ “independent” blocks of common variation (LD makes adjacent SNPs non-independent), so Bonferroni correction gives $0.05 / 10^6 = 5 \times 10^{-8}$. The principal-component method of Price 2006 handles population stratification: ancestry principal components are put into the regression as covariates, otherwise ancestry-related allele-frequency differences will masquerade as disease associations. PLINK from Purcell 2007 turned this workflow into a tool, and Visscher 2017 summarised the methodological lessons of a decade of GWAS.

真實案例：T2D 的 TCF7L2 位點 OR 約 1.4，是少數「大效應」常見變異；其後數百個位點 OR 多在 1.05–1.15，需要十萬級樣本才有檢驗力。這解釋了為何 GWAS 樣本量從千級膨脹到百萬級：不是貪心，是效應量決定的。

Real case: the TCF7L2 locus in T2D has an OR of about 1.4 and is one of the few “large-effect” common variants; the hundreds of loci found afterwards mostly have ORs of 1.05–1.15 and require samples in the hundreds of thousands to have power. This explains why GWAS sample sizes have ballooned from thousands to millions: it is not greed, it is dictated by effect size.

```python
import numpy as np
from scipy.stats import chi2

def snp_chisq(case_alt, case_ref, ctrl_alt, ctrl_ref):
    obs = np.array([[case_alt, case_ref], [ctrl_alt, ctrl_ref]], dtype=float)
    exp = obs.sum(1, keepdims=True) @ obs.sum(0, keepdims=True) / obs.sum()
    stat = ((obs - exp) ** 2 / exp).sum()
    odds_ratio = (case_alt * ctrl_ref) / (case_ref * ctrl_alt)
    return stat, chi2.sf(stat, df=1), odds_ratio

# snp_chisq(600, 1400, 500, 1500) -> chi2 about 12.5, p about 4e-4, OR about 1.29
```

## Deep Dive 5：富集分析與超幾何檢驗 — 背景決定結論

GO 富集（Ashburner 2000 提供詞彙體系，Kanehisa 2000 提供 KEGG 通路）本質是抽樣問題：從 $N$ 個背景基因中抽出 $n$ 個 DEG，其中 $K$ 個基因屬於某通路，抽中 $x$ 個的機率由超幾何分佈給出。

GO enrichment (Ashburner 2000 provides the vocabulary system, Kanehisa 2000 provides the KEGG pathways) is essentially a sampling problem: draw $n$ DEGs from $N$ background genes, of which $K$ genes belong to a given pathway; the probability of drawing $x$ of them is given by the hypergeometric distribution.

$$P(X \ge x) = \sum_{i=x}^{\min(K,n)} \frac{\binom{K}{i}\binom{N-K}{n-i}}{\binom{N}{n}}$$

數值例子：$N = 15000$（檢測到的基因）、$K = 200$（通路大小）、$n = 500$（DEG 數）、$x = 30$（命中）。期望命中 $500 \times 200 / 15000 \approx 6.7$，觀測 30 是 4.5 倍富集，p 值約 10⁻¹¹ 量級。若背景誤用全基因組 $N = 25000$，期望命中降為 4.0，p 值被誇大；更糟的是，未在類器官表達的基因（如嗅覺受體家族）永遠不可能成為 DEG，用它們充背景會讓「嗅覺通路不富集」之類的假結論混入。

Numerical example: $N = 15000$ (detected genes), $K = 200$ (pathway size), $n = 500$ (number of DEGs), $x = 30$ (hits). The expected number of hits is $500 \times 200 / 15000 \approx 6.7$; the observed 30 is a 4.5-fold enrichment, with a p-value on the order of 10⁻¹¹. If the background mistakenly uses the whole genome, $N = 25000$, the expected hits fall to 4.0 and the p-value is exaggerated; worse still, genes not expressed in organoids (such as the olfactory receptor family) can never become DEGs, and using them as background lets false conclusions such as “the olfactory pathway is not enriched” slip in.

真實案例：抗癌藥處理後若 top GO 是「DNA repair」與「apoptosis」，與藥物機制吻合；若 top GO 是「ribosome biogenesis」且全體基因普遍下調，則可能只是細胞增殖停滯的非特異簽名。富集結果必須對照 fold change 方向與藥物假設解讀，不能只抄 top 5 名稱。進階做法如 gene set enrichment analysis 使用全基因排序而非任意 DEG 閾值，避免「閾值兩側基因待遇天差地遠」的問題，報告加分項可提及。

Real case: if, after anticancer drug treatment, the top GO terms are “DNA repair” and “apoptosis”, that matches the drug mechanism; if the top GO term is “ribosome biogenesis” and genes are generally downregulated overall, it may merely be a non-specific signature of arrested cell proliferation. Enrichment results must be interpreted against the direction of fold change and the drug hypothesis; do not just copy the top 5 names. Advanced approaches such as gene set enrichment analysis use the ranking of all genes rather than an arbitrary DEG threshold, avoiding the problem that “genes on opposite sides of the threshold are treated completely differently”; mentioning this can earn bonus marks in the report.

```mermaid
classDiagram
    class CountMatrix
    class DEGResult
    class EnrichmentResult
    class GWASResult
    CountMatrix --> DEGResult : DESeq2
    DEGResult --> EnrichmentResult : hypergeometric
    GWASResult --> EnrichmentResult : gene mapping
    DEGResult : log2FC
    DEGResult : padj
    GWASResult : oddsRatio
    GWASResult : pValue
```

---

## 深度問題詳解總覽

以下逐題回答「10 個深度問題」。每題先給結論，再給數字或反例；寫報告時可直接化用這些論證，但必須換成本週資料的實際數值。

Below, the “10 deep questions” are answered one by one. Each answer gives the conclusion first, then numbers or a counterexample; when writing the report you may adapt these arguments directly, but you must replace them with the actual values from this week's data.

### 詳解 1：TPM 為何不適合差異檢驗

結論：TPM 丟失了計數的證據強度資訊，且是組成性比例量。基因 A 在兩組 TPM 為 4 與 8，背後可能是計數 2 對 4（噪音）或 2000 對 4000（鐵證），TPM 表上看不出區別。負二項模型的變異數 $\mu + \alpha\mu^2$ 需要原始計數 $\mu$ 才能運作。此外 TPM 總和固定為 10⁶，一個高表達基因上調會壓低所有其他基因的 TPM，製造假性下調。正確分工：原始計數 + size factor 做檢驗，TPM 做展示與跨基因比較。DESeq2（Love 2014）文件明確警告不要把 TPM 餵給檢驗流程，正是此理。

Conclusion: TPM discards information about the strength of evidence in the counts, and it is a compositional proportional quantity. If gene A has TPM values of 4 and 8 in the two groups, behind that could be counts of 2 versus 4 (noise) or 2000 versus 4000 (conclusive evidence), and the TPM table cannot show the difference. The variance of the negative binomial model, $\mu + \alpha\mu^2$, needs the raw count $\mu$ to work. In addition, TPM values sum to a fixed 10⁶, so upregulation of one highly expressed gene suppresses the TPM of all other genes, manufacturing false downregulation. The correct division of labour: raw counts plus size factors for testing, TPM for display and cross-gene comparison. The DESeq2 documentation (Love 2014) explicitly warns against feeding TPM into the testing pipeline, for exactly this reason.

### 詳解 2：大 fold change 對小 p 值，誰可信

結論：log2FC = 0.6、padj = 10⁻⁸ 的基因更可信「有差異」；log2FC = 3、padj = 0.4 的基因可能只是低計數噪音。舉例：前者計數約 5000 對 7600（1.5 倍），Poisson 相對噪音約 1.4%，差異遠超噪音；後者計數 1 對 8，Poisson 下平均 2 的基因抽到 8 並不罕見，dispersion 再放大不確定性。但「可信有差異」不等於「生物學重要」：1.5 倍的轉錄因子變化可能撬動整個通路，8 倍的低表達基因可能毫無功能。報告應同時用 padj 與 |log2FC| 雙閾值篩選（如 padj < 0.05 且 |log2FC| > 1），並在 volcano plot 上畫出兩條閾值線，讓讀者自己判斷。

Conclusion: the gene with log2FC = 0.6 and padj = 10⁻⁸ is more credible as genuinely “differentially expressed”; the gene with log2FC = 3 and padj = 0.4 may just be low-count noise. Example: the former has counts of about 5000 versus 7600 (1.5-fold), with Poisson relative noise of about 1.4%, so the difference far exceeds the noise; the latter has counts of 1 versus 8, and under Poisson sampling a gene with mean 2 producing a count of 8 is not rare, with dispersion further amplifying the uncertainty. But “credibly different” does not equal “biologically important”: a 1.5-fold change in a transcription factor may move an entire pathway, while an 8-fold change in a lowly expressed gene may have no function at all. The report should screen with dual thresholds on padj and |log2FC| (for example padj < 0.05 and |log2FC| > 1), and draw both threshold lines on the volcano plot so readers can judge for themselves.

### 詳解 3：批次與處理完全混雜，統計救不回來

結論：救不回來。若處理組全部週一測序、對照組全部週五測序，處理效應與日期效應在設計矩陣中完全共線，任何模型都無法分辨 DEG 是藥物造成還是週五試劑批號造成。批次校正方法（如 ComBat）需要批次內同時有兩組樣本才能估計批次效應。數字直覺：設計矩陣兩欄完全相同，矩陣不可逆，參數無唯一解——這是線性代數問題，不是軟體問題。正確做法在實驗設計階段：隨機化培養、萃取、建庫與測序順序，使批次與處理正交。報告 Methods 寫明隨機化方式，是 Pipeline completeness 25 分中隱含的得分點。

Conclusion: it cannot be rescued. If the treatment group is sequenced entirely on Monday and the control group entirely on Friday, the treatment effect and the date effect are completely collinear in the design matrix, and no model can distinguish whether the DEGs were caused by the drug or by Friday's reagent batch. Batch-correction methods (such as ComBat) need both groups present within each batch to estimate the batch effect. Numerical intuition: two columns of the design matrix are identical, the matrix is not invertible, and the parameters have no unique solution — this is a linear algebra problem, not a software problem. The correct approach is at the experimental-design stage: randomise culture, extraction, library preparation, and sequencing order so that batch and treatment are orthogonal. Stating the randomisation method in the report Methods is a hidden scoring point within the 25 points for Pipeline completeness.

### 詳解 4：FDR 5% 精確指什麼

結論：BH 在 q = 0.05 下報告 400 個 DEG，含義是「這 400 個中假陽性的期望比例不超過 5%」，即期望約 20 個是假的。它不指「每個基因有 5% 機率是假的」（那是後驗機率，需另行計算），也不指「重做實驗有 5% 機率全錯」。Benjamini 1995 的保證是對比例期望值的控制，且在檢驗間正相關等條件下成立。實務含義：DEG 清單適合做富集分析與候選提名（20 個假基因稀釋在 400 個中不致扭曲通路結論），但單一基因要寫進 Discussion 當靶點時，必須看它自己的 padj 與計數，不能靠清單的整體 FDR 背書。

Conclusion: when BH reports 400 DEGs at q = 0.05, it means “the expected proportion of false positives among these 400 does not exceed 5%”, that is, about 20 of them are expected to be false. It does not mean “each gene has a 5% probability of being false” (that is a posterior probability, which must be calculated separately), nor does it mean “repeating the experiment has a 5% chance of being entirely wrong”. The guarantee of Benjamini 1995 is control of the expected value of the proportion, and it holds under conditions such as positive correlation among tests. Practical implication: a DEG list is suitable for enrichment analysis and candidate nomination (20 false genes diluted among 400 will not distort pathway conclusions), but when a single gene is written into the Discussion as a target, you must look at its own padj and counts, not rely on the list's overall FDR as endorsement.

### 詳解 5：背景基因集選錯如何製造假通路

結論：背景必須是「有可能被選為 DEG 的基因」，即本實驗檢測到的基因。數字例子：類器官中「細胞外基質」通路 200 個基因全部高表達、全被檢測；全基因組背景中該通路只佔 200/25000 = 0.8%，檢測背景中佔 200/15000 = 1.33%。DEG 500 個命中 15 個（3%）：對全基因組背景富集 3.75 倍、p 極小；對正確背景富集 2.25 倍、p 大得多。更極端的假象：組織特異基因在類器官中普遍高表達，任何「在該組織活躍」的通路都會對全基因組背景顯著富集，與藥物毫無關係。Ashburner 2000 的 GO 體系本身不含背景概念，背景是分析者的責任，報告必須明寫背景定義與基因數。

Conclusion: the background must be “genes that could possibly have been selected as DEGs”, that is, the genes detected in this experiment. Numerical example: in organoids, all 200 genes of the “extracellular matrix” pathway are highly expressed and all detected; in a whole-genome background this pathway makes up only 200/25000 = 0.8%, whereas in the detected background it makes up 200/15000 = 1.33%. If 15 of 500 DEGs hit the pathway (3%): against the whole-genome background the enrichment is 3.75-fold with a tiny p-value; against the correct background the enrichment is 2.25-fold with a much larger p-value. An even more extreme illusion: tissue-specific genes are generally highly expressed in organoids, so any pathway “active in that tissue” will be significantly enriched against a whole-genome background, with nothing to do with the drug. The GO system of Ashburner 2000 itself contains no concept of background; the background is the analyst's responsibility, and the report must state the background definition and gene count explicitly.

### 詳解 6：5×10⁻⁸ 的來歷

結論：$0.05 / 10^6 = 5 \times 10^{-8}$，其中 10⁶ 是歐洲人群常見變異的近似獨立檢驗數。基因組有約 10⁷ 個常見 SNP，但 LD 使鄰近 SNP 高度相關，有效獨立檢驗約百萬量級。Bonferroni 控制 family-wise error rate：全基因組掃描中出現任何一個假陽性的機率不超過 5%。對照 RNA-seq 的 FDR：GWAS 的「發現」會被寫入文獻、啟動後續功能研究多年，假陽性成本極高，故用更嚴標準。注意此閾值依祖源而異：非洲人群 LD 較短、獨立檢驗更多，適當閾值更嚴（約 10⁻⁸ 量級），報告若用模擬資料應註明假設的人群背景。

Conclusion: $0.05 / 10^6 = 5 \times 10^{-8}$, where 10⁶ is the approximate number of independent tests among common variants in European populations. The genome has about 10⁷ common SNPs, but LD makes neighbouring SNPs highly correlated, so the effective number of independent tests is on the order of one million. Bonferroni controls the family-wise error rate: the probability of any false positive appearing anywhere in the genome-wide scan does not exceed 5%. Contrast this with FDR in RNA-seq: a GWAS “discovery” gets written into the literature and launches years of follow-up functional research, so the cost of a false positive is extremely high and a stricter standard is used. Note that this threshold varies by ancestry: African populations have shorter LD and more independent tests, so the appropriate threshold is stricter (on the order of 10⁻⁸); if the report uses simulated data, it should state the assumed population background.

### 詳解 7：QQ plot 膨脹與 λ_GC 的判讀

結論：$\lambda_{GC}$ 是觀測 χ² 中位數除以零假設期望中位數（0.455）。λ = 1.25 表示全基因組檢驗統計量整體膨脹 25%。成因有二：(a) 人群分層或親緣關係未控制——祖源差異同時影響等位基因頻率與疾病盛行率，製造遍地假訊號；(b) 真實多基因架構——T2D 這類性狀有數千個微效應位點，QQ 曲線尾部上揚是真訊號。區分方法：看曲線形狀，分層造成全段（包括中段）偏離對角線，多基因訊號主要在尾部上揚；再看加入 Price 2006 主成分共變量後 λ 是否回落到接近 1.0–1.05。LD score regression 可進一步分離兩者，屬加分討論。只報 λ 數字不判讀形狀，是本題最常見的失分方式。

Conclusion: $\lambda_{GC}$ is the median observed χ² divided by the expected median under the null hypothesis (0.455). λ = 1.25 means test statistics across the whole genome are inflated overall by 25%. There are two possible causes: (a) uncontrolled population stratification or relatedness — ancestry differences simultaneously affect allele frequencies and disease prevalence, manufacturing false signals everywhere; (b) a genuine polygenic architecture — traits such as T2D have thousands of small-effect loci, and an upturn in the tail of the QQ curve is a real signal. How to distinguish them: look at the shape of the curve — stratification causes departure from the diagonal along the whole curve (including the middle), whereas polygenic signal mainly lifts the tail; then check whether λ falls back close to 1.0–1.05 after adding the Price 2006 principal-component covariates. LD score regression can separate the two further and counts as bonus discussion. Reporting only the λ number without interpreting the shape is the most common way to lose marks on this question.

### 詳解 8：寬塔是一個還是多個因果變異

結論：預設假設是一個因果變異加 LD 拖尾。判斷方法：(a) 條件分析——把塔頂 SNP 放入迴歸作共變量重掃該區，若其餘訊號消失，支持單一因果變異；若仍有殘餘顯著峰，提示第二個獨立訊號。(b) 看 LD 結構：訊號強度應隨與塔頂 SNP 的 r² 衰減而衰減；若某 SNP 的 -log₁₀(p) 遠高於其 r² 預測值，可能存在第二效應。數字例子：塔頂 p = 10⁻¹²，與其 r² = 0.5 的鄰居期望 χ² 約減半，p 約 10⁻⁶ 量級；若該鄰居實際 p = 10⁻¹⁰，單一因果模型解釋不了。Purcell 2007 的 PLINK 提供 clumping 工具做初步分群，但 clumping 參數（r² 閾值、窗口）會影響「位點數」結論，報告必須寫明參數。

Conclusion: the default assumption is one causal variant plus an LD tail. How to judge: (a) conditional analysis — put the peak SNP into the regression as a covariate and rescan the region; if the remaining signal disappears, that supports a single causal variant, whereas a residual significant peak suggests a second independent signal. (b) Examine the LD structure: signal strength should decay as r² with the peak SNP decays; if some SNP's -log₁₀(p) is far higher than its r² predicts, a second effect may exist. Numerical example: the peak has p = 10⁻¹², and a neighbour with r² = 0.5 is expected to have roughly half the χ², giving p of about 10⁻⁶; if that neighbour actually has p = 10⁻¹⁰, a single-causal-variant model cannot explain it. PLINK from Purcell 2007 provides clumping tools for preliminary grouping, but the clumping parameters (r² threshold, window) affect conclusions about the “number of loci”, so the report must state the parameters.

### 詳解 9：OR = 1.08、p = 10⁻¹² 的雙重含義

結論：對個人預測幾乎無用，對靶點提名可能極有價值。預測面：基線 T2D 終生風險約 40%，帶一個 OR 1.08 的等位基因只把風險推高約 2 個百分點，遠小於 BMI、家族史的資訊量；需要數百個位點合成 polygenic score 才有臨床區分度。靶點面：p = 10⁻¹² 表示關聯幾乎確定為真，該位點指向的基因/通路是人類遺傳學驗證過的因果線索；藥物對靶點的擾動強度可以遠大於常見變異的微小效應——他汀類藥物的靶點 HMGCR 正是 GWAS 脂質位點，變異效應小，藥物效應大。Visscher 2017 的核心教訓即此：GWAS 的價值在生物學發現，不在單一位點預測。報告 Discussion 寫反這一點會被視為概念錯誤。

Conclusion: it is almost useless for individual prediction, but may be extremely valuable for drug-target nomination. On the prediction side: baseline lifetime T2D risk is about 40%, and carrying one allele with OR 1.08 raises risk by only about 2 percentage points, far less information than BMI or family history; hundreds of loci must be combined into a polygenic score to achieve clinical discrimination. On the target side: p = 10⁻¹² means the association is almost certainly real, and the gene/pathway that this locus points to is a causal clue validated by human genetics; a drug's perturbation of the target can be far stronger than the tiny effect of a common variant — the target of statins, HMGCR, is precisely a GWAS lipid locus where the variant effect is small but the drug effect is large. This is the core lesson of Visscher 2017: the value of GWAS lies in biological discovery, not in single-locus prediction. Getting this backwards in the report Discussion will be treated as a conceptual error.

### 詳解 10：全轉錄組整體上調與歸一化的盲點

結論：median-of-ratios 假設多數基因不變；若藥物使全轉錄組整體放大 2 倍（global amplification，見於某些轉錄因子或 MYC 驅動的腫瘤），size factor 會把這 2 倍吸收掉，結論變成「幾乎沒有 DEG」，真實的整體上調被歸一化抹除。偵測設計：加入已知量的 spike-in 外源 RNA（如 ERCC）按細胞數定量添加，以 spike-in 而非內源基因估計 size factor；或量測每細胞總 RNA 量作正交證據。數字例子：若每細胞總 RNA 由 10 pg 升至 20 pg 而各基因比例不變，TPM 與 DESeq2 都報告零差異，唯 spike-in 比例減半能揭露真相。本週類器官實驗若藥物靶向轉錄機器本身，Discussion 必須提及此局限；這也是模型 2「多數基因不變」假設的邊界條件。

Conclusion: median-of-ratios assumes that most genes do not change; if a drug amplifies the whole transcriptome 2-fold (global amplification, seen with certain transcription factors or MYC-driven tumours), the size factor will absorb that 2-fold change, the conclusion becomes “almost no DEGs”, and the real global upregulation is erased by normalisation. Detection design: add a known amount of spike-in exogenous RNA (such as ERCC) dosed per cell number, and estimate the size factor from the spike-ins rather than from endogenous genes; or measure total RNA per cell as orthogonal evidence. Numerical example: if total RNA per cell rises from 10 pg to 20 pg while each gene's proportion stays unchanged, both TPM and DESeq2 report zero difference, and only a halving of the spike-in proportion can reveal the truth. If the drug in this week's organoid experiment targets the transcription machinery itself, the Discussion must mention this limitation; this is also the boundary condition of Model 2's “most genes do not change” assumption.

---

## 提交前檢查清單 Submission Checklist

```mermaid
flowchart TD
    A[Draft complete] --> B{QC reported}
    B -->|no| A
    B -->|yes| C{Thresholds stated}
    C -->|no| A
    C -->|yes| D{Figures labelled}
    D -->|no| A
    D -->|yes| E[Push deliverables]
```

- [ ] Deliverable 1：2000–2500 words，Introduction / Methods / Results / Discussion 齊全

  Deliverable 1: 2000–2500 words, with Introduction / Methods / Results / Discussion all complete.
- [ ] Methods 寫明 NovaSeq 150 bp paired-end、30M reads/sample 與完整 pipeline 順序

  The Methods state NovaSeq 150 bp paired-end, 30M reads/sample, and the complete pipeline order.
- [ ] QC 表含 reads、mapping rate 與 outlier 處置

  The QC table includes reads, mapping rate, and outlier handling.
- [ ] Top 10 up / top 10 down DEG 附 log2FC 與 padj

  The top 10 up and top 10 down DEGs are accompanied by log2FC and padj.
- [ ] Volcano plot 與 heatmap 有軸標籤、閾值線、圖注

  The volcano plot and heatmap have axis labels, threshold lines, and figure captions.
- [ ] GO top 5 biological processes 與 KEGG 結果附 FDR 與背景定義

  GO top 5 biological processes and KEGG results are accompanied by FDR values and the background definition.
- [ ] Python code 可重跑：TPM、DE、BH 校正、富集四段齊全

  The Python code is re-runnable, with all four parts complete: TPM, DE, BH correction, and enrichment.
- [ ] Deliverable 2：1500 words，χ²、Bonferroni、Manhattan、QQ 四項計算齊全

  Deliverable 2: 1500 words, with all four calculations complete: χ², Bonferroni, Manhattan, and QQ.
- [ ] GWAS 報告區分位點名稱與效應基因證據，寫明 LD block 寬度

  The GWAS report distinguishes locus names from evidence for the effector gene and states the LD block width.
- [ ] Deliverable 3：400–600 words，三題逐答，5 個心智模型逐個自評

  Deliverable 3: 400–600 words, all three questions answered one by one, and each of the 5 mental models self-rated.
- [ ] 所有閾值（padj、log2FC、5×10⁻⁸）明寫數值與理由

  State all thresholds (padj, log2FC, 5×10⁻⁸) explicitly, with values and reasons.
- [ ] 檔案推至 `04_Phase4_Advanced_Research/W22_Omics_BIOC3605/deliverables/`

  Push the files to `04_Phase4_Advanced_Research/W22_Omics_BIOC3605/deliverables/`.

## 參考學者與文獻方向 References

- Anders 2010 — RNA-seq 差異表達的負二項框架（DESeq 前身）
- Robinson 2010 — edgeR 與 TMM 歸一化
- Love 2014 — DESeq2：dispersion 收縮與 Wald 檢驗
- Benjamini 1995 — FDR 與 BH 程序
- Storey 2003 — q-value 與 π₀ 估計
- Ashburner 2000 — Gene Ontology 詞彙體系
- Kanehisa 2000 — KEGG 通路資料庫
- Dobin 2013 — STAR splice-aware aligner
- Price 2006 — 主成分校正人群分層
- Purcell 2007 — PLINK GWAS 工具集
- Visscher 2017 — GWAS 十年回顧與方法學教訓

寫作提醒：引用學者時必須對應正確貢獻——把 DESeq2 歸給 Love 2014、把 BH 歸給 Benjamini 1995、把 GO 歸給 Ashburner 2000。張冠李戴的引用比不引用更扣分，因為它顯示你沒有讀過方法本身。

Writing reminder: when citing scholars, you must match them to the correct contribution — attribute DESeq2 to Love 2014, BH to Benjamini 1995, and GO to Ashburner 2000. A misattributed citation loses more marks than no citation at all, because it shows that you have not read the method itself.
