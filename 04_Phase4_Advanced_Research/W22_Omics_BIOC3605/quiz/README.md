# Week 22 Self-Quiz — Omics (BIOC3605) 組學自測與深度解析

> **Format 形式**：Self-assessment 自我評估 | **Time 時間**：~60 minutes 約六十分鐘
> **Course 課程**：BIOC3605，Week 22，Phase 4 Advanced Research
> **主題**：Genomics 基因組學、Transcriptomics 轉錄組學、Proteomics 蛋白質組學與統計推斷

Format: self-assessment | Time: approximately 60 minutes. Course: BIOC3605, Week 22, Phase 4 Advanced Research. Topic: genomics, transcriptomics, proteomics, and statistical inference.

本文件保留原測驗的全部題型：十道選擇題、五道短答、兩道綜合計算題與完整答案，
並在其後加入心智模型、根本分歧、深度問題與逐題詳解。做題時請先計時六十分鐘，
不要看答案；完成後再用後半部檢查自己是真正理解機制，還是只記住了名詞。
組學的核心困難從來不是產生數據，而是把高維、帶噪聲、受批次與群體結構污染的
測量，轉化為可重現的生物學結論。每一個正規化方法、每一個顯著性門檻，
背後都是一個關於「什麼應該保持不變」的假設；假設錯了，結論再漂亮也站不住。

This document retains all the question types of the original quiz: ten multiple-choice questions, five short-answer questions, two integrated problem-solving questions, and complete answers, and then adds mental models, fundamental disagreements, deep questions, and detailed explanations of each question. When attempting the questions, first time yourself for sixty minutes and do not look at the answers; after finishing, use the second half to check whether you truly understand the mechanisms or have merely memorised the terminology. The core difficulty of omics has never been generating data, but converting high-dimensional, noisy measurements contaminated by batch effects and population structure into reproducible biological conclusions. Behind every normalisation method and every significance threshold lies an assumption about "what should remain unchanged"; if the assumption is wrong, no matter how beautiful the conclusion looks, it cannot stand.

## 中英對照術語表 Terminology

| English | 中文 | 一句話定義 |
|---|---|---|
| Genome | 基因組 | 一個細胞內全部 DNA，人的單倍體約 3.2 Gb |
| Transcriptome | 轉錄組 | 某時刻全部 RNA 轉錄本的集合 |
| Proteome | 蛋白質組 | 某時刻全部蛋白質及其修飾的集合 |
| SNP | 單核苷酸多態性 | 群體中常見的單鹼基變異 |
| Linkage disequilibrium (LD) | 連鎖不平衡 | 鄰近變異非隨機共同遺傳的相關性 |
| GWAS | 全基因組關聯研究 | 逐 SNP 檢驗與表型的關聯 |
| RNA-seq | RNA 定序 | 以定序讀段計數推斷轉錄本豐度 |
| TPM | 每百萬轉錄本數 | 先除基因長度、再縮放到總和一百萬 |
| RPKM / FPKM | 每千鹼基每百萬讀段 | 先除總讀段、再除基因長度 |
| Differential expression | 差異表達 | 條件間表達量差異的統計檢驗 |
| Fold change | 倍數變化 | 兩條件表達量之比，常用 log2 表示 |
| FDR | 假發現率 | 被宣稱顯著者中期望的假陽性比例 |
| Bonferroni correction | Bonferroni 校正 | 以檢驗次數除顯著水準控制家族錯誤率 |
| E-value | 期望值 | BLAST 中隨機出現同等分數比對的期望次數 |
| Global alignment | 全域比對 | 兩序列全長對齊，Needleman-Wunsch |
| Local alignment | 局部比對 | 只對齊最相似子序列，Smith-Waterman |
| Mass spectrometry (MS) | 質譜 | 以質荷比 m/z 分離與鑑定離子 |
| Tandem MS (MS/MS) | 串聯質譜 | 選前體離子碎裂後再測碎片離子 |
| TMT | 串聯質量標籤 | 多重樣本蛋白定量的同量異位標籤 |
| Post-translational modification | 翻譯後修飾 | 磷酸化、乙醯化等蛋白修飾 |
| GO enrichment | 基因本體富集 | 檢驗某功能類別在基因集合中是否過度出現 |
| Population stratification | 群體分層 | 祖源差異造成的虛假關聯 |
| Heritability | 遺傳率 | 表型變異中可歸因於遺傳的比例 |
| Central dogma | 中心法則 | DNA 到 RNA 到蛋白質的資訊流 |

## Part I: Multiple Choice Questions (10 × 3 pts = 30 pts) 選擇題

**Q1.** The human genome contains approximately:
- (A) 3.2 million base pairs
- (B) 3.2 billion base pairs
- (C) 20,000 base pairs
- (D) 1 million base pairs
- (E) 3.2 trillion base pairs

**Q2.** Which normalization method is preferred for comparing gene expression across samples in RNA-seq?
- (A) RPKM only
- (B) FPKM only
- (C) TPM
- (D) Raw counts
- (E) RMA

**Q3.** In BLAST, an E-value of 10⁻⁵⁰ indicates:
- (A) Not significant
- (B) Weakly similar
- (C) Highly significant (strong match)
- (D) Identical sequences
- (E) Cannot determine

**Q4.** The genome-wide significance threshold for GWAS (after multiple testing correction) is typically:
- (A) p < 0.05
- (B) p < 0.01
- (C) p < 5 × 10⁻⁸
- (D) p < 10⁻²⁰
- (E) p < 0.001

**Q5.** Which technique is used for protein identification in proteomics?
- (A) Western blotting
- (B) ELISA
- (C) Mass spectrometry
- (D) Northern blotting
- (E) qPCR

**Q6.** In RNA-seq, a gene with log2FC = 2 and p-adj < 0.05 indicates:
- (A) 2-fold downregulation
- (B) 4-fold upregulation
- (C) No change
- (D) 50% downregulation
- (E) Cannot interpret

**Q7.** Linkage disequilibrium (LD) in GWAS means:
- (A) Genes are linked to diseases
- (B) Nearby SNPs are correlated and inherited together
- (C) All SNPs are independent
- (D) SNPs cause disease
- (E) Linkage causes recombination

**Q8.** Which post-translational modification is most commonly analyzed in proteomics?
- (A) Glycation
- (B) Phosphorylation
- (C) Acetylation
- (D) Ubiquitination
- (E) Methylation

**Q9.** The central dogma describes the flow of genetic information from:
- (A) Protein → RNA → DNA
- (B) DNA → Protein → RNA
- (C) DNA → RNA → Protein
- (D) RNA → DNA → Protein
- (E) Protein → DNA → RNA

**Q10.** TMT (Tandem Mass Tag) labeling is used for:
- (A) DNA sequencing
- (B) RNA quantification
- (C) Protein quantification (multiplex)
- (D) Metabolomics
- (E) Epigenomics

## Part II: Short Answer Questions (5 × 6 pts = 30 pts) 短答題

**SQ1.** Explain the difference between global alignment (Needleman-Wunsch) and local alignment (Smith-Waterman). When would you use each?
說明全域比對與局部比對的分別，以及各自的適用情境。

Explain the difference between global alignment and local alignment, and the situations in which each is appropriate.

**SQ2.** Why is TPM preferred over RPKM for comparing expression across samples? Include the mathematical reasoning.
為何跨樣本比較時 TPM 優於 RPKM？請寫出數學理由。

Why is TPM superior to RPKM for comparisons across samples? Please give the mathematical reasoning.

**SQ3.** What is "missing heritability" in GWAS? What are some proposed explanations?
什麼是 GWAS 的「遺失遺傳率」？有哪些解釋？

What is "missing heritability" in GWAS? What explanations are there?

**SQ4.** In mass spectrometry-based proteomics, explain what MS/MS (tandem mass spectrometry) provides that MS alone cannot.
串聯質譜提供了單級質譜無法提供的什麼資訊？

What information does tandem mass spectrometry provide that single-stage mass spectrometry cannot provide?

**SQ5.** In GO enrichment analysis, what does the hypergeometric test measure and why is multiple testing correction important?
GO 富集的超幾何檢驗量度什麼？為何必須校正多重檢驗？

What does the hypergeometric test in GO enrichment measure? Why must multiple testing be corrected?

## Part III: Problem-Solving (2 × 20 pts = 40 pts) 綜合計算題

**PQ1.** [20 pts] **RNA-seq Expression Analysis 轉錄組表達分析**

You have RNA-seq data for a cancer study with treatment vs. control.

- (a) [4 pts] A gene has 500 reads mapping to it in a sample with 10 million total mapped reads and gene length of 2000 bp. Calculate RPKM.
- (b) [4 pts] If the control sample has TPM = 100 and treatment has TPM = 300, what is the log2 fold change?
- (c) [4 pts] With p-value = 0.001, is this significant after FDR correction for 20,000 genes tested?
- (d) [4 pts] If RNA-seq depth increases from 10M to 50M reads, how does this affect detection sensitivity?
- (e) [4 pts] Design an experiment to validate the RNA-seq results at the protein level.

**PQ2.** [20 pts] **GWAS Analysis 全基因組關聯分析**

You perform a GWAS with 1 million SNPs in 5000 cases and 5000 controls.

- (a) [4 pts] What is the Bonferroni-corrected significance threshold?
- (b) [4 pts] A SNP has p = 10⁻⁶. Is this genome-wide significant?
- (c) [4 pts] Explain what population stratification is and how it affects GWAS results.
- (d) [4 pts] If LD between two SNPs is r² = 0.8, and SNP1 is genome-wide significant, what can you conclude about SNP2?
- (e) [4 pts] Design a follow-up study to identify the causal variant among LD-correlated SNPs.

## Answer Key 答案與簡解

### MCQ Answers 選擇題答案

| Q | Answer | Explanation 說明 |
|---|--------|------------------|
| 1 | **B** | 3.2 billion bp，約 32 億鹼基對，編碼基因僅約兩萬個 |
| 2 | **C** | TPM 同時校正基因長度與定序深度，跨樣本總和固定 |
| 3 | **C** | E-value 遠小於 1，隨機出現此分數的期望次數近乎零 |
| 4 | **C** | 5 × 10⁻⁸ 為標準 GWAS 全基因組顯著門檻 |
| 5 | **C** | 質譜以肽段質量與碎片譜鑑定蛋白質 |
| 6 | **B** | log2FC = 2 代表 FC = 2² = 4 倍上調 |
| 7 | **B** | 鄰近 SNP 因重組有限而相關、共同遺傳 |
| 8 | **B** | 磷酸化是最常被分析的翻譯後修飾 |
| 9 | **C** | DNA → RNA → Protein，中心法則 |
| 10 | **C** | TMT 用於多重樣本的蛋白質定量 |

### Short Answer Solutions 短答簡解

**SQ1**：全域比對把兩條序列全長對齊，適合長度相近、整體同源的序列；
局部比對只找最相似的子序列，適合找功能域、基序或嵌合蛋白中的共享片段。

**SQ1**: Global alignment aligns two sequences over their full length and is suitable for sequences of similar length that are homologous overall; local alignment looks only for the most similar subsequence and is suitable for finding functional domains, motifs, or shared fragments within chimeric proteins.

**SQ2**：TPM 先除以基因長度得 RPK，再以全部 RPK 之和縮放至一百萬，
故每樣本 TPM 總和恆為 10⁶；RPKM 先除總讀段，樣本間總和不固定，
高表達基因會擠壓其他基因的 RPKM，令跨樣本比較失真。

**SQ2**: TPM first divides by gene length to obtain RPK, then scales by the sum of all RPK values to one million, so the TPM values in every sample always sum to 10⁶; RPKM first divides by the total number of reads, so its sum is not fixed across samples, and highly expressed genes squeeze the RPKM values of other genes, distorting comparisons across samples.

**SQ3**：遺失遺傳率指 SNP 估計的遺傳率低於雙生子研究估計。
解釋包括未被晶片捕捉的罕見變異、結構變異、基因與環境交互作用、
上位性，以及雙生子估計本身可能偏高。

**SQ3**: Missing heritability means that the heritability estimated from SNPs is lower than that estimated from twin studies. Explanations include rare variants not captured by genotyping arrays, structural variants, gene–environment interactions, epistasis, and the possibility that twin estimates themselves are inflated.

**SQ4**：MS 只給前體離子的 m/z 與強度；MS/MS 選定前體、碎裂、
再測碎片離子，碎片質量差可讀出肽段序列，故能鑑定而非僅稱重。

**SQ4**: MS gives only the m/z and intensity of precursor ions; MS/MS selects a precursor, fragments it, and then measures the fragment ions, and the mass differences between fragments can be read as the peptide sequence, so it can identify peptides rather than merely weighing them.

**SQ5**：超幾何檢驗量度某 GO 類別基因在差異表達集合中是否過度出現；
同時檢驗數千個 GO 類別時，偶然陽性大量出現，必須校正。

**SQ5**: The hypergeometric test measures whether genes of a particular GO category are over-represented in the differentially expressed set; when thousands of GO categories are tested simultaneously, chance positives arise in large numbers, so correction is essential.

### Problem Solutions 綜合題簡解

**PQ1**：(a) RPKM = 500 / (2 × 10) = 25；(b) log2FC = log2(3) ≈ 1.58；
(c) 粗略校正後 p 約 0.001 × 20000 = 20，大於 1，非顯著，須看排序後的
Benjamini-Hochberg 校正值；(d) 深度五倍提高低表達基因的檢出與定量精度，
但高表達基因收益遞減；(e) 以 Western blot 或靶向質譜 SRM/PRM 在蛋白層驗證。

**PQ1**: (a) RPKM = 500 / (2 × 10) = 25; (b) log2FC = log2(3) ≈ 1.58; (c) after a rough correction the p-value is about 0.001 × 20000 = 20, which is greater than 1 and not significant, so one must look at the Benjamini-Hochberg corrected value after ranking; (d) a fivefold increase in depth improves the detection and quantification accuracy of lowly expressed genes, but the benefit diminishes for highly expressed genes; (e) validate at the protein level using Western blotting or targeted mass spectrometry such as SRM/PRM.

**PQ2**：(a) α = 0.05 / 1,000,000 = 5 × 10⁻⁸；(b) 否，10⁻⁶ 大於門檻；
(c) 群體分層是病例與對照祖源比例不同造成的虛假關聯，以主成分校正；
(d) SNP2 很可能亦顯著，但不能斷定何者為因果；(e) 精細定位、
跨祖源比較、功能實驗如 CRISPR 編輯與等位基因特異表達。

**PQ2**: (a) α = 0.05 / 1,000,000 = 5 × 10⁻⁸; (b) no, 10⁻⁶ is greater than the threshold; (c) population stratification is a spurious association caused by different ancestry proportions in cases and controls, corrected using principal components; (d) SNP2 is very likely also significant, but one cannot determine which is causal; (e) fine-mapping, cross-ancestry comparison, and functional experiments such as CRISPR editing and allele-specific expression.

## Self-Scoring Guide 自我評分

| Score 分數 | Grade 等級 | Interpretation 解讀 |
|-------|-------|---------------------|
| 85-100 | A | Excellent 優秀，可進入深度問題 |
| 70-84 | B | Good 良好，複習錯題機制 |
| 55-69 | C | Satisfactory 尚可，重做計算題 |
| < 55 | D | Needs review 需重溫本週筆記 |

```mermaid
flowchart TD
    A[DNA genome] --> B[RNA transcriptome]
    B --> C[Protein proteome]
    C --> D[Metabolites and phenotype]
    A --> E[SNP and GWAS]
    B --> F[RNA seq counts]
    C --> G[Mass spectrometry]
```

## 5 個核心心智模型

### 模型 1：資訊流與放大噪聲 — Crick 1958

機制：中心法則指出資訊由 DNA 經 RNA 流向蛋白質，每一步都有調控與損耗：
轉錄速率、剪接、RNA 降解、翻譯效率、蛋白降解各有其半衰期。
因此 mRNA 與蛋白的相關係數在多數哺乳動物研究只有約 0.4 至 0.6，
不是測量失敗，而是生物學本身的多層緩衝。
BME 應用：設計基因治療或 mRNA 疫苗時，劑量不能只看轉錄本拷貝數，
必須量蛋白產出與持續時間；生物標誌物開發亦須決定量哪一層最接近表型。
具體數字：人單倍體基因組約 3.2 Gb，編碼基因約 20,000 個，
編碼序列僅佔約 1.5%，其餘多為調控與非編碼區域。

Mechanism: the central dogma states that information flows from DNA through RNA to protein, and at every step there is regulation and loss: transcription rate, splicing, RNA degradation, translation efficiency, and protein degradation each have their own half-life. Therefore the correlation coefficient between mRNA and protein in most mammalian studies is only about 0.4 to 0.6; this is not a measurement failure but the multilayer buffering of biology itself. BME application: when designing gene therapy or an mRNA vaccine, the dose cannot be judged from transcript copy number alone; protein output and its duration must be measured, and in biomarker development one must likewise decide which layer is closest to the phenotype. Concrete numbers: the human haploid genome is about 3.2 Gb, with about 20,000 protein-coding genes, and coding sequence makes up only about 1.5%, the rest being mostly regulatory and non-coding regions.

### 模型 2：計數即抽樣 — Mortazavi 2008

機制：RNA-seq 讀段是從轉錄本池中隨機抽樣的計數，期望計數正比於
轉錄本豐度乘以有效長度乘以定序深度。長基因在同一豐度下得到更多讀段，
深定序令所有基因計數上升；正規化就是把這兩個乘性因子除掉。
BME 應用：腫瘤轉錄組分型、藥物反應預測都依賴正確正規化；
組成偏差下 RPKM 會系統性誤判，TPM 或 DESeq2 的中位數比值法較穩健。
具體數字：10M 讀段中某 2 kb 基因得 500 讀段，RPKM 為 25；
深度升至 50M 時同基因期望約 2,500 讀段，相對泊松噪聲由約 4.5% 降至 2%。

Mechanism: RNA-seq reads are counts randomly sampled from the transcript pool, and the expected count is proportional to transcript abundance multiplied by effective length multiplied by sequencing depth. A long gene receives more reads at the same abundance, and deeper sequencing raises the counts of all genes; normalisation is precisely the removal of these two multiplicative factors. BME application: tumour transcriptome subtyping and drug-response prediction both depend on correct normalisation; under compositional bias RPKM is systematically misleading, whereas TPM or the median-of-ratios method of DESeq2 is more robust. Concrete numbers: in 10M reads, a 2 kb gene receiving 500 reads has an RPKM of 25; when depth rises to 50M the same gene is expected to receive about 2,500 reads, and the relative Poisson noise falls from about 4.5% to 2%.

### 模型 3：多重檢驗的代價 — Benjamini 1995

機制：同時檢驗 m 個假設時，即使全部為虛無，期望假陽性數為 mα。
Benjamini 與 Hochberg 提出控制假發現率 FDR，而非嚴格控制任一假陽性的
家族錯誤率，換取在高維組學中可用的檢出力。
BME 應用：兩萬個基因、百萬個 SNP、數千個 GO 類別，全部需要校正；
不校正的「顯著基因名單」在轉譯醫學中幾乎必然無法重現。
具體數字：20,000 個基因以 p 小於 0.001 為準，虛無下期望仍有 20 個假陽性；
GWAS 以 5 × 10⁻⁸ 為門檻，約對應一百萬個獨立檢驗的 Bonferroni 校正。

Mechanism: when m hypotheses are tested simultaneously, even if all of them are null, the expected number of false positives is mα. Benjamini and Hochberg proposed controlling the false discovery rate, FDR, rather than strictly controlling the family-wise error rate for any false positive, in exchange for usable statistical power in high-dimensional omics. BME application: twenty thousand genes, a million SNPs, and thousands of GO categories all require correction; an uncorrected "list of significant genes" is almost certain to be irreproducible in translational medicine. Concrete numbers: with 20,000 genes and p less than 0.001 as the criterion, 20 false positives are still expected under the null; GWAS uses 5 × 10⁻⁸ as its threshold, corresponding roughly to the Bonferroni correction for one million independent tests.

### 模型 4：相關不等於因果 — Manolio 2009

機制：GWAS 找到的是與因果變異處於連鎖不平衡的標籤 SNP。
LD 區塊內數十個 SNP 同時顯著，統計上難以分辨何者驅動表型；
Manolio 等人整理的遺失遺傳率問題，正源於效應分散於大量小效應變異。
BME 應用：多基因風險評分可用標籤 SNP 預測，但藥物靶點選擇必須找到
因果基因，否則臨床試驗會打錯靶；精細定位與功能驗證不可省略。
具體數字：典型 GWAS 單一 SNP 的勝算比僅 1.05 至 1.3，
身高遺傳率約 0.8，而早期 GWAS 命中位點只解釋約 5% 的表型變異。

Mechanism: what GWAS finds is a tag SNP in linkage disequilibrium with the causal variant. Within an LD block, dozens of SNPs are simultaneously significant, and statistics alone can hardly distinguish which one drives the phenotype; the missing-heritability problem compiled by Manolio and colleagues arises precisely because effects are dispersed among large numbers of small-effect variants. BME application: polygenic risk scores can use tag SNPs for prediction, but drug-target selection must identify the causal gene, otherwise a clinical trial will hit the wrong target; fine-mapping and functional validation cannot be omitted. Concrete numbers: the odds ratio of a typical single GWAS SNP is only 1.05 to 1.3, the heritability of height is about 0.8, yet the loci hit by early GWAS explained only about 5% of phenotypic variation.

### 模型 5：碎裂讀序 — Aebersold 2003

機制：蛋白質組學不直接測完整蛋白，而是把蛋白酶切成肽段，
以液相色譜分離、質譜測 m/z、再碎裂前體離子讀碎片譜，
由碎片質量差推斷序列，再拼回蛋白。
BME 應用：血漿生物標誌物、磷酸化訊號通路、TMT 多重定量皆建基於此；
動態範圍是瓶頸，血漿蛋白濃度跨越約十個數量級。
具體數字：胰蛋白酶在賴氨酸與精氨酸後切割，典型肽段長 7 至 25 個胺基酸，
質譜質量精度可達百萬分之幾，足以區分多數胺基酸組成。

Mechanism: proteomics does not measure intact proteins directly; instead it digests proteins into peptides, separates them by liquid chromatography, measures m/z by mass spectrometry, then fragments precursor ions and reads the fragment spectra, inferring the sequence from fragment mass differences and reassembling the protein. BME application: plasma biomarkers, phosphorylation signalling pathways, and TMT multiplex quantification are all built on this foundation; dynamic range is the bottleneck, as plasma protein concentrations span about ten orders of magnitude. Concrete numbers: trypsin cleaves after lysine and arginine, typical peptides are 7 to 25 amino acids long, and mass-spectrometric mass accuracy can reach a few parts per million, enough to distinguish most amino-acid compositions.

```mermaid
mindmap
  root((Omics))
    Genomics
      GWAS
      LD
      Heritability
    Transcriptomics
      RNA seq
      TPM
      DE genes
    Proteomics
      MS MS
      TMT
      Phosphorylation
    Statistics
      FDR
      Bonferroni
      Enrichment
```

## 3 個根本分歧

### 分歧 1：正規化應否假設大多數基因不變

一方主張 DESeq2 式中位數比值或 TMM 法，假設大多數基因表達不變，
以此估計樣本縮放因子，對組成偏差最穩健，Love 2014 是代表。
另一方指出在癌症、病毒感染或分化過程中，全域轉錄可整體上升或下降，
此時「大多數不變」假設會把真實的全域變化正規化掉，必須用外源
spike-in 標準品做絕對定量。含義：選正規化方法前先問生物學問題——
你要的是相對組成，還是每細胞的絕對拷貝數；兩者答案可以相反。

One side advocates DESeq2-style median-of-ratios or the TMM method, assuming that most genes do not change in expression and estimating sample scaling factors on that basis, which is most robust to compositional bias, with Love (2014) as a representative. The other side points out that in cancer, viral infection, or differentiation, global transcription can rise or fall as a whole, in which case the "most genes unchanged" assumption normalises away a real global change, and exogenous spike-in standards must be used for absolute quantification. Implication: before choosing a normalisation method, first ask the biological question — do you want relative composition, or the absolute copy number per cell? The two answers can be opposite.

### 分歧 2：遺失遺傳率是未找到的變異，還是估計方法的假象

一方認為遺傳率真實存在，只是分散在罕見變異、結構變異與
基因交互作用中，隨著全基因組定序與更大樣本會逐步找回，
Visscher 2012 的 GREML 分析支持 SNP 遺傳率隨標記密度上升。
另一方認為雙生子估計受共享環境與非加性效應膨脹，
「遺失」有一部分從未存在。含義：這決定投資方向——
是把錢花在更大 GWAS，還是花在環境與表觀遺傳測量。

One side holds that heritability is real but dispersed among rare variants, structural variants, and gene interactions, and will gradually be recovered as whole-genome sequencing and larger samples become available; the GREML analysis of Visscher (2012) supports SNP heritability rising with marker density. The other side holds that twin estimates are inflated by shared environment and non-additive effects, so part of what is "missing" never existed. Implication: this determines the direction of investment — whether to spend money on larger GWAS or on measuring environment and epigenetics.

### 分歧 3：蛋白定量應走標記法還是無標記法

一方主張 TMT 等同量異位標記：多樣本同批測量、缺失值少、
批次效應小，適合臨床隊列；但共分離干擾會壓縮比值，
真實四倍變化可能只測到兩倍。另一方主張無標記 DIA：
通量高、無標記成本、動態範圍較好，但跨批次對齊與缺失值處理更難。
含義：BME 轉譯研究選方法時，要在比值準確度、樣本數與重現性之間取捨，
沒有免費的午餐，必須在論文中明說取捨。

One side advocates isobaric labelling such as TMT: many samples measured in the same batch, few missing values, and small batch effects, suiting clinical cohorts; but co-isolation interference compresses ratios, so a true fourfold change may be measured as only twofold. The other side advocates label-free DIA: high throughput, no labelling cost, and better dynamic range, but cross-batch alignment and missing-value handling are harder. Implication: when BME translational research chooses a method, it must trade off ratio accuracy, sample number, and reproducibility; there is no free lunch, and the trade-off must be stated explicitly in the paper.

```mermaid
graph LR
    A[Many tests] --> B[False positives]
    B --> C[Bonferroni strict]
    B --> D[FDR balanced]
    C --> E[High confidence few hits]
    D --> F[More hits controlled error]
```

## 10 個深度問題

1. 若某樣本中一個基因佔全部讀段的 50%，其他基因的 RPKM 與 TPM 分別如何被扭曲？哪個扭曲更嚴重，為什麼？
   If one gene in a sample accounts for 50% of all reads, how are the RPKM and TPM values of the other genes each distorted? Which distortion is more serious, and why?
2. log2FC 等於 2 但校正後 p 值為 0.4，與 log2FC 等於 0.3 但 p-adj 為 10⁻¹⁰，哪個更值得追蹤？取決於什麼？
   Between log2FC equal to 2 but an adjusted p-value of 0.4, and log2FC equal to 0.3 but a p-adj of 10⁻¹⁰, which is more worth following up? What does it depend on?
3. 為何 GWAS 門檻是 5 × 10⁻⁸ 而非 0.05 除以實際檢驗的 SNP 數？LD 在其中扮演什麼角色？
   Why is the GWAS threshold 5 × 10⁻⁸ rather than 0.05 divided by the actual number of SNPs tested? What role does LD play in this?
4. E-value 為 10⁻⁵⁰ 與身分百分比 100% 有何不同？短肽段完全匹配時 E-value 為何可能不顯著？
   How does an E-value of 10⁻⁵⁰ differ from 100% identity? When a short peptide matches perfectly, why may its E-value still not be significant?
5. 全域比對與局部比對在分數矩陣的初始化與回溯上有何本質差別？這如何改變生物學結論？
   What are the essential differences between global and local alignment in matrix initialisation and traceback? How does this change the biological conclusion?
6. MS 測到一個精確質量，為何仍不足以鑑定肽段？同量異位與近同量異位如何造成歧義？
   MS measures an exact mass; why is that still insufficient to identify a peptide? How do isobaric and near-isobaric species create ambiguity?
7. GO 富集的背景集合應選全基因組還是已檢測基因？選錯會如何製造假富集？
   Should the background set for GO enrichment be the whole genome or the detected genes? How does choosing wrongly manufacture false enrichment?
8. 群體分層與真實關聯在 Manhattan 圖與 QQ 圖上各呈現什麼圖案？主成分校正的代價是什麼？
   What patterns do population stratification and true association each show on a Manhattan plot and a QQ plot? What is the cost of principal-component correction?
9. 深度由 10M 升至 50M 讀段，為何對低表達轉錄本幫助大、對高表達基因幾乎無幫助？請量化。
   When depth rises from 10M to 50M reads, why does it help lowly expressed transcripts greatly but highly expressed genes hardly at all? Please quantify.
10. mRNA 上調四倍而蛋白不變，可能有哪些機制？設計實驗分辨轉錄、翻譯與降解三層解釋。
   If mRNA is upregulated fourfold but protein is unchanged, what mechanisms are possible? Design experiments to distinguish the three layers of explanation: transcription, translation, and degradation.

```mermaid
sequenceDiagram
    participant S as Sample
    participant L as Library
    participant Q as Sequencer
    participant A as Analysis
    S->>L: Extract RNA
    L->>Q: Sequence fragments
    Q->>A: Read counts
    A->>A: Normalize and test
    A-->>S: DE gene list
```

## Deep Dive 1 正規化數學：RPKM 與 TPM

中文講解：兩者都校正長度與深度，差別只在運算順序，但順序決定了
跨樣本可比性。RPKM 先把計數除以總讀段（百萬計），再除以長度（千鹼基計）；
TPM 先除以長度得 RPK，再把全部 RPK 縮放到總和一百萬。
English: TPM sums to one million in every sample by construction,
so a TPM of 100 means the same share of transcripts in any sample.

Chinese explanation: both correct for length and depth, and the only difference is the order of operations, but the order determines comparability across samples. RPKM first divides the count by the total number of reads (in millions), then divides by length (in kilobases); TPM first divides by length to obtain RPK, then scales all RPK values so that they sum to one million.

$$
\mathrm{RPKM}_i = \frac{C_i}{L_i \times N / 10^9}, \qquad
\mathrm{TPM}_i = \frac{C_i / L_i}{\sum_j C_j / L_j} \times 10^6
$$

變量定義：C_i 為基因 i 的讀段計數，L_i 為基因長度（鹼基），
N 為總對齊讀段數，求和遍歷全部基因 j。
數值例子：C 等於 500、L 等於 2000、N 等於 10⁷，
RPKM 等於 500 除以 (2 × 10) 等於 25。
若同樣本全部 RPK 之和為 250,000，該基因 RPK 為 0.25，
TPM 等於 0.25 / 250,000 × 10⁶ 等於 1.0。
真實案例：Wagner 2012 系統比較後指出，RPKM 的樣本總和隨
高表達基因組成漂移，TPM 消除了此漂移，故現今表達量報告以 TPM 為主，
而差異檢驗則應直接用原始計數加縮放因子，如 DESeq2。

Variable definitions: C_i is the read count of gene i, L_i is the gene length (in bases), N is the total number of aligned reads, and the sum runs over all genes j. Numerical example: with C equal to 500, L equal to 2000, and N equal to 10⁷, RPKM equals 500 divided by (2 × 10), which equals 25. If the sum of all RPK values in the same sample is 250,000 and this gene's RPK is 0.25, then TPM equals 0.25 / 250,000 × 10⁶, which equals 1.0. Real case: after a systematic comparison, Wagner (2012) pointed out that the sample sum of RPKM drifts with the composition of highly expressed genes, whereas TPM eliminates this drift, so expression levels are nowadays reported mainly in TPM, while differential testing should use raw counts directly with scaling factors, as in DESeq2.

## Deep Dive 2 倍數變化與差異表達檢驗

中文講解：倍數變化描述效應大小，p 值描述證據強度，兩者不可互換。
log2 變換把乘性變化變成加性且對稱：上調四倍為 +2，下調四倍為 −2。
English: effect size and statistical evidence answer different questions;
report both, ideally with shrinkage of noisy fold changes.

Chinese explanation: fold change describes effect size and the p-value describes strength of evidence; the two are not interchangeable. The log2 transformation turns multiplicative changes into additive and symmetric ones: a fourfold upregulation is +2 and a fourfold downregulation is −2.

$$
\log_2\mathrm{FC} = \log_2\left(\frac{\mathrm{TPM}_{treat}}{\mathrm{TPM}_{control}}\right)
$$

變量定義：TPM_treat 與 TPM_control 為處理與對照組的正規化表達量。
數值例子：300 除以 100 等於 3，log2(3) 約 1.58；
log2FC 等於 2 對應四倍上調，正是 Q6 的答案。
真實案例：Love 2014 的 DESeq2 以負二項模型處理計數的過度離散，
並對低計數基因的 log2FC 做收縮，避免「計數 2 對 8」被誤報為四倍上調。
在癌症藥物研究中，火山圖同時呈現 log2FC 與 −log10(p-adj)，
右上角的基因才是效應大且證據強的候選靶點。

Variable definitions: TPM_treat and TPM_control are the normalised expression levels of the treatment and control groups. Numerical example: 300 divided by 100 equals 3, and log2(3) is about 1.58; a log2FC equal to 2 corresponds to a fourfold upregulation, which is exactly the answer to Q6. Real case: DESeq2 by Love (2014) uses a negative binomial model to handle the overdispersion of counts and shrinks the log2FC of low-count genes, avoiding a "count of 2 versus 8" being misreported as a fourfold upregulation. In cancer drug research, a volcano plot displays log2FC and −log10(p-adj) simultaneously, and the genes in the upper-right corner are the candidate targets with both large effects and strong evidence.

## Deep Dive 3 多重檢驗：Bonferroni 與 FDR

中文講解：檢驗一萬個虛無假設、用 α 等於 0.05，期望有五百個假陽性。
Bonferroni 把 α 除以檢驗數，保證任一假陽性的機率不超過 α，
保守但簡單；Benjamini-Hochberg 程序控制假發現率，
允許一定比例假陽性，換取檢出力。
English: Bonferroni controls family-wise error; BH controls the
expected proportion of false discoveries among rejections.

Chinese explanation: testing ten thousand null hypotheses with α equal to 0.05 yields an expectation of five hundred false positives. Bonferroni divides α by the number of tests, guaranteeing that the probability of any false positive does not exceed α; it is conservative but simple. The Benjamini-Hochberg procedure controls the false discovery rate, allowing a certain proportion of false positives in exchange for statistical power.

$$
\alpha_{Bonf} = \frac{\alpha}{m}, \qquad
p^{BH}_{(k)} = \min_{j \ge k} \frac{m}{j} p_{(j)}
$$

變量定義：m 為檢驗總數，p_(j) 為由小到大排序的第 j 個 p 值，
k 為目標基因的排名。數值例子：m 等於 10⁶、α 等於 0.05，
門檻為 5 × 10⁻⁸，故 p 等於 10⁻⁶ 不達全基因組顯著。
RNA-seq 中 m 等於 20,000、某基因 p 等於 0.001 且排名第 10，
BH 校正約為 20,000 / 10 × 0.001 等於 2，截斷為 1，非顯著；
若排名第 1 則同樣非顯著，說明單看 p 等於 0.001 遠不足夠。
真實案例：GWAS 門檻 5 × 10⁻⁸ 源於歐洲人群約一百萬個
獨立 LD 區塊的估計，沿用至今成為領域慣例。

Variable definitions: m is the total number of tests, p_(j) is the j-th p-value when sorted from smallest to largest, and k is the rank of the target gene. Numerical example: with m equal to 10⁶ and α equal to 0.05, the threshold is 5 × 10⁻⁸, so a p-value equal to 10⁻⁶ does not reach genome-wide significance. In RNA-seq, with m equal to 20,000, a gene with p equal to 0.001 ranked 10th has a BH correction of about 20,000 / 10 × 0.001, which equals 2 and is truncated to 1, so it is not significant; even if it ranked 1st it would likewise not be significant, showing that a p-value of 0.001 alone is far from enough. Real case: the GWAS threshold of 5 × 10⁻⁸ derives from the estimate of about one million independent LD blocks in European populations, and it has been retained ever since as the field's convention.

## Deep Dive 4 序列比對與 BLAST 統計

中文講解：Needleman 1970 的全域比對以動態規劃對齊全長，
分數可為負；Smith 1981 的局部比對把負分重置為零，
只保留最佳子片段。Altschul 1990 的 BLAST 以啟發式種子加速搜尋，
並用 E-value 給出統計顯著性。
English: the E-value is the expected number of alignments with
score at least S arising by chance in a database of that size.

Chinese explanation: the global alignment of Needleman (1970) aligns the full length by dynamic programming, and scores can be negative; the local alignment of Smith (1981) resets negative scores to zero and retains only the best sub-fragment. BLAST by Altschul (1990) accelerates the search with heuristic seeds and gives statistical significance through the E-value.

$$
E = K \, m \, n \, e^{-\lambda S}
$$

變量定義：m 為查詢序列長度，n 為資料庫總長度，S 為比對分數，
K 與 λ 為依分數矩陣與空位罰分決定的常數。
數值例子：E 等於 10⁻⁵⁰ 表示隨機期望次數近乎零，高度顯著；
但一條 8 個胺基酸的短肽即使完全匹配，S 小、E 可能大於 1，
因為短序列隨機完全匹配並不罕見。
真實案例：BLAST 搜尋蛋白功能域時，局部比對能在一條長蛋白中
找到共享的激酶域，全域比對則會被兩端不相關序列稀釋分數而漏檢。

Variable definitions: m is the length of the query sequence, n is the total length of the database, S is the alignment score, and K and λ are constants determined by the scoring matrix and gap penalties. Numerical example: an E-value equal to 10⁻⁵⁰ means the expected number of chance occurrences is essentially zero, so it is highly significant; but even if a short peptide of 8 amino acids matches perfectly, S is small and E may be greater than 1, because a perfect random match of a short sequence is not rare. Real case: when searching for a protein functional domain with BLAST, local alignment can find a shared kinase domain within a long protein, whereas global alignment would have its score diluted by unrelated sequences at both ends and would miss the hit.

```mermaid
stateDiagram-v2
    [*] --> RawCounts
    RawCounts --> Normalized
    Normalized --> Tested
    Tested --> Significant
    Tested --> NotSignificant
    Significant --> Validated
    Validated --> [*]
```

## Deep Dive 5 質譜蛋白質組學與 TMT 定量

中文講解：胰蛋白酶切、液相色譜分離、MS1 測前體 m/z、
挑選高強度前體碎裂、MS2 測碎片離子、資料庫搜尋匹配理論譜，
是 bottom-up 蛋白質組學的標準流水線。TMT 標籤在 MS1 階段
質量相同，碎裂後釋放不同質量的報告離子，故多樣本可同批定量。
English: MS1 measures precursor mass; MS2 fragment spectra
identify the peptide sequence and, with TMT, reporter ions quantify it.

Chinese explanation: tryptic digestion, liquid-chromatography separation, MS1 measurement of precursor m/z, selection of high-intensity precursors for fragmentation, MS2 measurement of fragment ions, and database searching to match theoretical spectra form the standard pipeline of bottom-up proteomics. TMT tags have identical mass at the MS1 stage and release reporter ions of different masses upon fragmentation, so many samples can be quantified in the same batch.

$$
\mathrm{ppm\ error} = \frac{m_{observed} - m_{theoretical}}{m_{theoretical}} \times 10^6
$$

變量定義：m_observed 為實測質量，m_theoretical 為理論質量。
數值例子：理論 m/z 500.2500、實測 500.2510，誤差為
0.0010 / 500.25 × 10⁶ 約 2 ppm，屬高精度儀器的正常範圍。
磷酸化令肽段質量增加約 79.966 Da，搜尋時把此修飾設為可變修飾，
即可定位磷酸化位點，這是 Q8 中磷酸化最常被分析的原因之一：
訊號通路的開關多由磷酸化控制。
真實案例：TMT 十六重標籤可一次比較十六個臨床樣本，
但共分離干擾壓縮比值，嚴謹研究會以 SPS-MS3 或靶向 PRM 複核關鍵蛋白。

Variable definitions: m_observed is the measured mass and m_theoretical is the theoretical mass. Numerical example: with a theoretical m/z of 500.2500 and a measured value of 500.2510, the error is 0.0010 / 500.25 × 10⁶, about 2 ppm, which is within the normal range for a high-accuracy instrument. Phosphorylation increases a peptide's mass by about 79.966 Da; setting this modification as a variable modification in the search allows phosphorylation sites to be localised, which is one reason phosphorylation is the most commonly analysed modification in Q8: the switches of signalling pathways are mostly controlled by phosphorylation. Real case: sixteen-plex TMT labelling can compare sixteen clinical samples at once, but co-isolation interference compresses ratios, so rigorous studies re-check key proteins with SPS-MS3 or targeted PRM.

```mermaid
classDiagram
    class Gene
    class Transcript
    class Protein
    class Peptide
    Gene --> Transcript
    Transcript --> Protein
    Protein --> Peptide
```

## 詳解 1 高表達基因的組成扭曲

設樣本甲無高表達基因，樣本乙有一基因佔 50% 讀段。
其餘基因在乙的原始計數被擠壓一半，RPKM 因此全體減半，
看似全域下調，實為組成效應。TPM 的總和固定同樣受組成影響：
高表達基因佔去 500,000 TPM，其餘基因分享剩下的一半，
相對比例仍被壓縮。差別在於 TPM 至少保證總和可比、
扭曲可預測；RPKM 的總和還隨長度分布漂移，扭曲不可比。
真正穩健的做法是 DESeq2 中位數比值或 TMM，假設多數基因不變，
以中位數估計縮放因子，避開少數高表達基因的槓桿效應。
若全域轉錄真的改變，則須 spike-in 絕對定量，見分歧 1。

Suppose sample A has no highly expressed gene and sample B has one gene accounting for 50% of the reads. The raw counts of the remaining genes in B are squeezed by half, so their RPKM values all halve, appearing as global downregulation when it is in fact a compositional effect. The fixed sum of TPM is likewise affected by composition: the highly expressed gene takes up 500,000 TPM and the remaining genes share the other half, so their relative proportions are still compressed. The difference is that TPM at least guarantees a comparable sum and a predictable distortion; the sum of RPKM also drifts with the length distribution, making its distortion incomparable. The truly robust approach is the DESeq2 median-of-ratios or TMM, which assumes most genes are unchanged and estimates the scaling factor from the median, avoiding the leverage of a few highly expressed genes. If global transcription genuinely changes, spike-in absolute quantification is required; see Disagreement 1.

## 詳解 2 效應大小對證據強度

log2FC 等於 2、p-adj 等於 0.4：效應看似大，但可能來自低計數噪聲，
例如計數 3 對 12，泊松噪聲足以解釋。log2FC 等於 0.3、p-adj 等於 10⁻¹⁰：
效應小但證據極強，可能是高表達管家通路的真實微調。
追蹤哪個取決於目的：找藥物靶點要效應大且可成藥，
前者在增加重複後值得複核；建預測模型則小而穩定的效應更有用。
正確報告方式是同時給收縮後的 log2FC、信賴區間與 p-adj，
而非只用 p 值排序，這正是 Love 2014 強調的實踐。

log2FC equal to 2 with p-adj equal to 0.4: the effect looks large but may come from low-count noise, for example counts of 3 versus 12, which Poisson noise alone can explain. log2FC equal to 0.3 with p-adj equal to 10⁻¹⁰: the effect is small but the evidence is extremely strong, possibly a genuine fine adjustment of a highly expressed housekeeping pathway. Which one to follow up depends on the purpose: finding a drug target requires a large, druggable effect, so the former is worth re-checking after adding replicates; building a predictive model makes small but stable effects more useful. The correct way to report is to give the shrunken log2FC, the confidence interval, and p-adj together, rather than ranking by p-value alone; this is precisely the practice emphasised by Love (2014).

## 詳解 3 GWAS 門檻的由來

若逐 SNP 用 Bonferroni，檢驗一百萬 SNP 得 5 × 10⁻⁸；
但 SNP 間有 LD，獨立檢驗數少於 SNP 數。歐洲人群的
有效獨立區塊約一百萬，故 5 × 10⁻⁸ 被定為慣例門檻，
即使晶片或插補 SNP 增至一千萬，門檻也不按比例收緊，
因為新增 SNP 多與既有 SNP 高度相關。反之，非洲人群 LD 區塊較短，
獨立檢驗更多，同一門檻相對寬鬆。理解這點就明白：
門檻是關於有效獨立假設數的陳述，不是魔法數字。

If Bonferroni is applied SNP by SNP, testing one million SNPs gives 5 × 10⁻⁸; but SNPs are in LD with one another, so the number of independent tests is smaller than the number of SNPs. The effective number of independent blocks in European populations is about one million, so 5 × 10⁻⁸ was set as the conventional threshold, and even when array or imputed SNPs increase to ten million, the threshold is not tightened proportionally, because the newly added SNPs are mostly highly correlated with existing SNPs. Conversely, LD blocks are shorter in African populations and there are more independent tests, so the same threshold is relatively lenient. Understanding this makes clear that the threshold is a statement about the effective number of independent hypotheses, not a magic number.

## 詳解 4 E-value 與身分百分比

身分百分比只描述比對本身，不考慮長度與資料庫大小；
E-value 把三者一起納入。長蛋白 40% 身分、E 等於 10⁻⁵⁰，
幾乎必為同源；短肽 100% 身分但長度僅 8，隨機在
數億殘基的資料庫中出現多次，E 可能大於 1，不顯著。
計算上 E 正比於查詢長度與資料庫大小、隨分數指數下降，
見 Deep Dive 4 公式。實務判讀：先看 E-value 定顯著性，
再看覆蓋度與身分百分比定生物學意義，兩者缺一不可。

Percent identity describes only the alignment itself, without considering length or database size; the E-value takes all three into account together. A long protein with 40% identity and E equal to 10⁻⁵⁰ is almost certainly homologous; a short peptide with 100% identity but a length of only 8 occurs randomly many times in a database of hundreds of millions of residues, so E may be greater than 1 and not significant. Computationally, E is proportional to query length and database size and falls exponentially with score; see the formula in Deep Dive 4. In practical interpretation: first look at the E-value to judge significance, then look at coverage and percent identity to judge biological meaning; neither alone is sufficient.

## 詳解 5 全域與局部比對的矩陣差別

兩者都填動態規劃矩陣，差別在三處：局部比對把負分重置為零，
令比對可從任意位置開始；回溯起點是全域比對的右下角，
局部比對則是矩陣最大值處；局部比對在分數降至零時停止，
全域比對必須走到開頭。生物學後果：兩條只共享一個功能域的蛋白，
局部比對給高分、全域比對給低分；兩條整體同源但末端長度不同，
全域比對需選合適空位罰分，否則末端不對齊拖垮總分。
選方法即選問題：問「是否整體同源」用全域，問「有無共享片段」用局部。

Both fill in a dynamic-programming matrix, and they differ in three places: local alignment resets negative scores to zero, allowing an alignment to start anywhere; the traceback starting point is the bottom-right corner for global alignment but the position of the matrix maximum for local alignment; and local alignment stops when the score falls to zero, whereas global alignment must proceed to the beginning. Biological consequence: for two proteins sharing only one functional domain, local alignment gives a high score and global alignment a low one; for two proteins that are homologous overall but differ in length at the ends, global alignment requires a suitable gap penalty, otherwise the unaligned ends drag down the total score. Choosing the method is choosing the question: use global alignment to ask "are they homologous overall?" and local alignment to ask "is there a shared fragment?"

## 詳解 6 精確質量為何不足以鑑定肽段

許多肽段質量相同或極接近：亮氨酸與異亮氨酸完全同量，
不同胺基酸組合可湊出近同總質量，修飾更增加組合爆炸。
MS1 只給總質量，相當於只知一串數字的和，不知順序。
MS/MS 碎裂後，b 離子與 y 離子系列的質量差逐個讀出胺基酸，
順序資訊由此而來。即使如此，亮氨酸與異亮氨酸在常規碎裂下
仍不可區分，須靠保留時間、基因組序列或特殊碎裂方式輔助。
這解釋了 SQ4：串聯質譜提供的是序列資訊，而非更精確的稱重。

Many peptides have identical or extremely close masses: leucine and isoleucine are completely isobaric, different amino-acid combinations can add up to nearly the same total mass, and modifications further increase the combinatorial explosion. MS1 gives only the total mass, equivalent to knowing the sum of a string of numbers but not their order. After MS/MS fragmentation, the mass differences in the b-ion and y-ion series read out the amino acids one by one, and this is where the sequence information comes from. Even so, leucine and isoleucine remain indistinguishable under routine fragmentation and require assistance from retention time, genomic sequence, or special fragmentation methods. This explains SQ4: tandem mass spectrometry provides sequence information, not merely more accurate weighing.

## 詳解 7 GO 富集的背景集合

超幾何檢驗比較：差異基因集合中某 GO 類別的比例，
對比背景集合中該類別的比例。背景應選「本次實驗能檢測到的基因」，
即在樣本中表達且通過過濾的基因，而非全基因組。
若用全基因組，不表達的組織特異基因類別會被系統性稀釋，
令表達組織相關類別假性富集。數值例子：背景 10,000 個已檢測基因中
某類別有 200 個，差異集合 500 個中有 40 個屬於該類別，
期望僅 10 個，富集四倍，超幾何 p 值極小；
換成全基因組 20,000 背景，期望變 5 個，p 值更小但結論被誇大。
再對數千個 GO 類別做 FDR 校正，才是完整流程。

The hypergeometric test compares the proportion of a given GO category in the differentially expressed gene set with the proportion of that category in the background set. The background should be "the genes detectable in this experiment", that is, genes expressed in the sample and passing filters, not the whole genome. If the whole genome is used, categories of tissue-specific genes that are not expressed are systematically diluted, making categories related to the expressed tissue falsely enriched. Numerical example: among 10,000 detected background genes, a category has 200 genes, and among 500 differentially expressed genes, 40 belong to that category, whereas only 10 are expected — a fourfold enrichment with an extremely small hypergeometric p-value; switching to a whole-genome background of 20,000 changes the expectation to 5, making the p-value even smaller but exaggerating the conclusion. Applying FDR correction across thousands of GO categories then completes the full workflow.

## 詳解 8 群體分層的圖形診斷

群體分層令大量 SNP 的 p 值整體膨脹：QQ 圖上觀測值系統性
高於期望對角線，基因組膨脹因子 lambda 明顯大於 1，
Manhattan 圖呈現遍地小峰而非少數尖峰。真實關聯則是
QQ 圖前段貼合對角線、尾端少數點陡然上揚。
以基因型主成分作協變量可校正祖源差異，代價是：
若表型本身與祖源真實相關，校正會同時削弱真訊號，
且主成分數目需取捨，太少校正不足、太多損失檢出力。
混合模型以親緣矩陣同時處理分層與親緣關係，是現代 GWAS 的標準。

Population stratification inflates the p-values of large numbers of SNPs overall: on a QQ plot the observed values lie systematically above the expected diagonal, the genomic inflation factor lambda is clearly greater than 1, and the Manhattan plot shows small peaks everywhere rather than a few sharp peaks. A true association, by contrast, has a QQ plot that hugs the diagonal in its first part with a few points rising steeply at the tail. Using genotype principal components as covariates can correct for ancestry differences, at a cost: if the phenotype itself is genuinely related to ancestry, the correction also weakens the true signal, and the number of principal components must be chosen carefully, since too few under-correct and too many lose statistical power. Mixed models, which handle stratification and relatedness simultaneously through a kinship matrix, are the standard in modern GWAS.

## 詳解 9 定序深度的邊際收益

計數服從近似泊松分布，相對標準差約為計數平方根的倒數。
低表達基因在 10M 深度得計數 4，相對噪聲約 50%，
常跌破檢出門檻；50M 深度計數約 20，噪聲降至約 22%，
且檢出機率大幅上升。高表達基因計數由 10,000 升至 50,000，
相對噪聲由 1% 降至 0.45%，對倍數變化估計幾乎無影響，
瓶頸轉為生物學重複間的變異而非定序噪聲。
結論：加深度買的是低表達與稀有轉錄本的靈敏度；
要提高差異檢驗檢出力，增加生物學重複通常比加深度更划算。

Counts follow an approximately Poisson distribution, and the relative standard deviation is about the reciprocal of the square root of the count. A lowly expressed gene receiving a count of 4 at 10M depth has relative noise of about 50% and often falls below the detection threshold; at 50M depth its count is about 20, the noise falls to about 22%, and the detection probability rises greatly. A highly expressed gene whose count rises from 10,000 to 50,000 sees its relative noise fall from 1% to 0.45%, which has almost no effect on fold-change estimation, and the bottleneck becomes variation between biological replicates rather than sequencing noise. Conclusion: added depth buys sensitivity for lowly expressed and rare transcripts; to increase the power of differential testing, adding biological replicates is usually better value than adding depth.

## 詳解 10 mRNA 上調而蛋白不變

可能機制至少四層：翻譯受微 RNA 或上游開放閱讀框抑制；
蛋白降解加速，泛素蛋白酶體把多餘蛋白清除；
蛋白分泌出細胞，胞內量不變；時間差，mRNA 先升、蛋白尚未累積。
分辨實驗：多聚核糖體分析或 Ribo-seq 量翻譯中 mRNA，
分辨翻譯抑制；以蛋白酶體抑制劑處理後量蛋白，
若蛋白回升則為降解解釋；量培養液中分泌蛋白查分泌；
時間序列同時量 mRNA 與蛋白查時間差。
蛋白層驗證首選靶向質譜 PRM 或 Western blot，
並以管家蛋白正規化，這正是 PQ1(e) 的設計要點。

There are at least four layers of possible mechanism: translation is suppressed by microRNAs or upstream open reading frames; protein degradation accelerates and the ubiquitin–proteasome system clears the excess protein; the protein is secreted out of the cell, so the intracellular amount is unchanged; or there is a time lag, with mRNA rising first and protein not yet accumulated. Experiments to distinguish them: polysome profiling or Ribo-seq measures mRNA undergoing translation to identify translational suppression; treat with a proteasome inhibitor and then measure protein, and if the protein rebounds the explanation is degradation; measure secreted protein in the culture medium to check secretion; and measure mRNA and protein simultaneously in a time series to check the time lag. For protein-level validation, targeted mass spectrometry PRM or Western blotting is preferred, normalised to a housekeeping protein, which is exactly the design point of PQ1(e).

## 延伸練習與複習清單 Extended Practice

- 手算一組三個基因的 TPM 與 RPKM，驗證 TPM 總和為一百萬。
  Calculate TPM and RPKM by hand for a set of three genes and verify that the TPM values sum to one million.
- 用自己的話解釋為何 p 等於 0.001 在兩萬個檢驗中不算顯著。
  Explain in your own words why p equal to 0.001 is not significant among twenty thousand tests.
- 畫出 LD 區塊示意圖，標出標籤 SNP 與可能的因果 SNP。
  Draw a schematic diagram of an LD block, marking the tag SNP and the possible causal SNP.
- 比較 Needleman 1970 與 Smith 1981 的矩陣初始化差別。
  Compare the matrix initialisation differences between Needleman (1970) and Smith (1981).
- 說明 TMT 報告離子在哪個階段產生、為何 MS1 看不見樣本差異。
  Explain at which stage TMT reporter ions are produced and why sample differences are invisible in MS1.
- 列出遺失遺傳率的四種解釋，並各給一個可檢驗的預測。
  List four explanations for missing heritability and give one testable prediction for each.
- 設計一個含生物學重複、批次隨機化與 spike-in 的 RNA-seq 實驗。
  Design an RNA-seq experiment incorporating biological replicates, batch randomisation, and spike-ins.
- 解釋 QQ 圖膨脹與真實關聯尾端上揚的圖形差別。
  Explain the graphical difference between QQ-plot inflation and the tail upturn of a true association.

完成以上清單並能口頭講清每個機制，才算真正通過 Week 22；
分數只是診斷工具，理解正規化假設、多重檢驗代價與相關非因果，
才是 BIOC3605 組學部分帶得走的能力。

Only after completing the above checklist and being able to explain each mechanism aloud have you truly passed Week 22; the score is merely a diagnostic tool, whereas understanding normalisation assumptions, the cost of multiple testing, and that correlation is not causation is the ability from the omics part of BIOC3605 that you can take with you.
