# Week 22 Notes — Omics: Genomics, Proteomics, and Bioinformatics (BIOC3605)

> **Course**: BIOC3605 — Omics and Systems Biology 組學與系統生物學
> Course: BIOC3605 — Omics and Systems Biology.
> **Week**: 22 of 24 | **Phase**: 4 (Advanced Research) 第四階段：進階研究
> Week: 22 of 24 | Phase: 4 (Advanced Research).
> **Prerequisites**: Molecular biology 分子生物學、genetics 遺傳學、statistics 統計學、linear algebra 線性代數
> Prerequisites: Molecular biology, genetics, statistics, and linear algebra.
> **CE advantage**: 生物醫學工程學生最強的武器不是背基因名，而是把測量誤差、抽樣偏差、多重檢驗與批次效應量化。Omics 的本質是高維測量科學：一次實驗同時測量成千上萬個變量，因此信號與噪聲的分辨，決定結論是否可信。
> CE advantage: The strongest weapon of a biomedical engineering student is not memorising gene names, but quantifying measurement error, sampling bias, multiple testing, and batch effects. The essence of omics is high-dimensional measurement science: a single experiment simultaneously measures tens of thousands of variables, so distinguishing signal from noise determines whether the conclusions are credible.

本週要建立一條完整的證據鏈：DNA 序列如何變成 RNA，RNA 如何變成蛋白質，變異如何與疾病關聯，以及質譜如何把蛋白質變成可計算的峰。每一層組學都不是真相本身，而是帶有特定偏差的測量。基因組學看見潛力，轉錄組學看見當下意圖，蛋白質組學看見執行者，表觀基因組學看見調控狀態。工程師的任務是把四層資料放在同一座標系，檢查它們是否互相支持，而不是挑最漂亮的一張圖。

This week we will build a complete chain of evidence: how a DNA sequence becomes RNA, how RNA becomes protein, how variation is associated with disease, and how mass spectrometry turns proteins into computable peaks. Each omics layer is not the truth itself, but a measurement with its own specific biases. Genomics sees potential, transcriptomics sees present intent, proteomics sees the executors, and epigenomics sees the regulatory state. The engineer's task is to place the four layers of data in the same coordinate system and check whether they support one another, rather than picking the prettiest figure.

學習目標有四個。第一，能計算 BLAST E-value、TPM、log2 fold change、Bonferroni 門檻與質譜 ppm 誤差。第二，能解釋為何 p 值小不等於效應大。第三，能設計有對照、有重複、有批次平衡的組學實驗。第四，能指出每個結論最脆弱的一環：比對、歸一化、混雜、連鎖不平衡或蛋白推論。

There are four learning objectives. First, to be able to calculate the BLAST E-value, TPM, log2 fold change, the Bonferroni threshold, and mass-spectrometry ppm error. Second, to be able to explain why a small p-value does not mean a large effect. Third, to be able to design an omics experiment with controls, replicates, and batch balancing. Fourth, to be able to identify the most fragile link in each conclusion: alignment, normalisation, confounding, linkage disequilibrium, or protein inference.

---

## 中英對照術語表 Terminology

| 中文 | English | 一句話定義 |
|---|---|---|
| 基因組 | Genome | 一個生物體完整的 DNA 序列集合 |
| 轉錄組 | Transcriptome | 特定時間與條件下全部 RNA 分子 |
| 蛋白質組 | Proteome | 特定時間與條件下全部蛋白質及其修飾 |
| 表觀基因組 | Epigenome | 不改變 DNA 序列的化學調控標記集合 |
| 單核苷酸多態性 | Single nucleotide polymorphism, SNP | 人群中常見的單一鹼基變異 |
| 連鎖不平衡 | Linkage disequilibrium, LD | 鄰近變異非隨機共同遺傳的程度 |
| 差異表達 | Differential expression | 兩條件間基因表達量的系統性差異 |
| 假發現率 | False discovery rate, FDR | 被宣稱顯著的結果中假陽性的期望比例 |
| 批次效應 | Batch effect | 與生物學無關、由實驗批次造成的系統差異 |
| 翻譯後修飾 | Post-translational modification, PTM | 蛋白質合成後的磷酸化、糖基化等修飾 |
| 質荷比 | Mass-to-charge ratio, m/z | 質譜儀實際測量的量 |
| 同位素標記 | Isobaric labelling | 以同質量標籤標記不同樣本、再以報告離子定量 |
| 遺傳度 | Heritability | 表型變異中可由遺傳變異解釋的比例 |
| 群體分層 | Population stratification | 祖源差異同時影響基因型與表型造成混雜 |
| 序列比對 | Sequence alignment | 把兩條序列對齊以量化相似度 |
| 歸一化 | Normalisation | 消除測序深度與文庫大小差異的校正 |

---

## 5 個核心心智模型

### 模型 1：中心法則是資訊流，不是單向管道 — Crick 1958

Francis Crick 在 Crick 1958 提出中心法則，Watson 與 Crick 的雙螺旋工作見 Watson 1953。機制是 DNA 經轉錄 transcription 產生 RNA，RNA 經翻譯 translation 產生蛋白質；但每一箭頭都有調控閥門：染色質開放程度決定轉錄因子能否接近 DNA，選擇性剪接 alternative splicing 讓一個基因產生多個異構體，microRNA 抑制翻譯，蛋白質降解決定半衰期。人類基因組約 3.2 Gbp，蛋白編碼基因約 20,000 個，編碼序列只佔約 1.5%，平均基因長約 27 kb，平均蛋白約 480 個胺基酸。BME 應用：設計基因治療載體時，啟動子強度、剪接位點與蛋白穩定性要一起優化，只提高 mRNA 不保證提高功能蛋白。具體數字：若 mRNA 增加 4 倍但翻譯效率下降一半、蛋白半衰期縮短一半，穩態蛋白只增加約 1 倍。

Francis Crick proposed the central dogma in Crick (1958), and the double-helix work of Watson and Crick is given in Watson (1953). The mechanism is that DNA produces RNA through transcription and RNA produces protein through translation; but every arrow has regulatory valves: the openness of chromatin determines whether transcription factors can access DNA, alternative splicing allows one gene to produce multiple isoforms, microRNA inhibits translation, and protein degradation determines half-life. The human genome is about 3.2 Gbp, with about 20,000 protein-coding genes; coding sequences account for only about 1.5%, the average gene is about 27 kb long, and the average protein is about 480 amino acids. BME application: when designing a gene-therapy vector, promoter strength, splice sites, and protein stability must be optimised together; increasing mRNA alone does not guarantee an increase in functional protein. Concrete numbers: if mRNA increases 4-fold but translation efficiency falls by half and protein half-life shortens by half, steady-state protein increases by only about 1-fold.

```mermaid
flowchart LR
    DNA[DNA genome] --> RNA[mRNA transcriptome]
    RNA --> Protein[Protein proteome]
    Epi[Epigenome] --> DNA
    miRNA[microRNA] --> RNA
    Protein --> Feedback[Feedback regulation]
    Feedback --> DNA
```

### 模型 2：序列相似度必須換算成機率 — Altschul 1990

Needleman 1970 的全域比對與 Smith 1981 的局部比對建立了動態規劃框架，Altschul 1990 的 BLAST 把它加速到資料庫規模。機制是先找短種子詞 seed，再向兩側延伸，用替代矩陣如 BLOSUM62 給匹配與錯配打分，空位罰分 gap penalty 懲罰插入缺失。關鍵洞見是分數本身沒有意義，必須問：在這麼大的資料庫裡，隨機出現這麼高分數的期望次數是多少，這就是 E-value。BME 應用：為醫療器械尋找同源蛋白、檢查引物特異性、判斷病原體序列來源，都要用 E-value 而非百分比一致性作門檻。具體數字：90% 一致但只有 20 個胺基酸的比對，可能不如 40% 一致但長 300 個胺基酸的比對可信，因為後者隨機出現的機率低得多。

The global alignment of Needleman (1970) and the local alignment of Smith (1981) established the dynamic-programming framework, and the BLAST of Altschul (1990) accelerated it to database scale. The mechanism is to first find short seed words, then extend them to both sides, using a substitution matrix such as BLOSUM62 to score matches and mismatches, while the gap penalty penalises insertions and deletions. The key insight is that the score itself has no meaning; one must ask: in a database this large, what is the expected number of times such a high score would occur by chance? That is the E-value. BME application: finding homologous proteins for medical devices, checking primer specificity, and determining the source of a pathogen sequence should all use the E-value rather than percentage identity as the threshold. Concrete numbers: an alignment with 90% identity but only 20 amino acids may be less credible than one with 40% identity but 300 amino acids long, because the probability of the latter occurring by chance is far lower.

### 模型 3：RNA-seq 是計數實驗，不是連續測量 — Love 2014

Anders 2010 與 Love 2014 的 DESeq2 把 RNA-seq 建模為負二項分佈 negative binomial：每個基因的讀數 count 有平均值與離散度 dispersion，生物重複之間的變異遠大於 Poisson 噪聲。機制上，原始 count 受三件事影響：基因真實表達、基因長度、文庫總深度。TPM 校正長度與深度，DESeq2 的 size factor 校正文庫大小，收縮估計 shrinkage 借用全基因組資訊穩定低 count 基因的估計。BME 應用：比較腫瘤與正常組織、評估支架材料引起的炎症反應，都需要至少 3 個生物重複，技術重複不能替代。具體數字：典型 bulk RNA-seq 每樣本 20–50 million reads，150 bp paired-end；log2 fold change 大於 1 代表至少 2 倍變化。

The DESeq2 of Anders (2010) and Love (2014) models RNA-seq as a negative binomial distribution: the read count of each gene has a mean and a dispersion, and the variation among biological replicates is far greater than Poisson noise. Mechanistically, the raw count is affected by three things: the gene's true expression, the gene's length, and the total library depth. TPM corrects for length and depth, the DESeq2 size factor corrects for library size, and shrinkage estimation borrows genome-wide information to stabilise estimates for low-count genes. BME application: comparing tumour with normal tissue, or assessing the inflammatory response caused by a scaffold material, requires at least 3 biological replicates; technical replicates cannot substitute for them. Concrete numbers: a typical bulk RNA-seq sample has 20–50 million reads, 150 bp paired-end; a log2 fold change greater than 1 represents at least a 2-fold change.

```mermaid
sequenceDiagram
    participant Lab as Wet lab
    participant Seq as Sequencer
    participant QC as Quality control
    participant Stats as DESeq2 analysis
    Lab->>Seq: cDNA library
    Seq->>QC: FASTQ reads
    QC->>QC: Trim and align
    QC->>Stats: Count matrix
    Stats->>Stats: Normalise and test
    Stats-->>Lab: Ranked gene list
```

### 模型 4：GWAS 是相關性地圖，不是因果證明 — Visscher 2017

Visscher 2017 系統總結了 GWAS 十年經驗。全基因組關聯研究 genome-wide association study 對數百萬個 SNP 逐一做關聯檢驗，靠連鎖不平衡讓標記 SNP 代表鄰近的因果變異。機制核心是多重檢驗：檢驗約 100 萬個獨立變異，Bonferroni 校正把門檻壓到 p 小於 5e-8。群體分層用主成分分析 PCA 校正，親緣關係用線性混合模型處理。BME 應用：藥物基因組學 pharmacogenomics 用 GWAS 找到影響藥物代謝的變異，指導劑量；風險預測模型 polygenic risk score 把成千上萬小效應加總。具體數字：多數常見病 SNP 的 odds ratio 小於 1.5，樣本量常需 10 萬到 100 萬人才能穩定檢出。

Visscher (2017) systematically summarised ten years of GWAS experience. A genome-wide association study performs an association test on each of millions of SNPs one by one, relying on linkage disequilibrium to let a marker SNP represent nearby causal variants. The core of the mechanism is multiple testing: testing about 1 million independent variants, Bonferroni correction pushes the threshold down to p less than 5e-8. Population stratification is corrected using principal component analysis (PCA), and relatedness is handled with linear mixed models. BME application: pharmacogenomics uses GWAS to find variants affecting drug metabolism and guide dosing; the polygenic risk score prediction model sums tens of thousands of small effects. Concrete numbers: most common-disease SNPs have an odds ratio below 1.5, and sample sizes often need to be 100,000 to 1,000,000 people for stable detection.

### 模型 5：質譜測的是肽段，蛋白是推論出來的 — Aebersold 2003

Aebersold 2003 與 Mann 2003 分別從定量策略與儀器靈敏度推動蛋白質組學。機制是先用胰蛋白酶 trypsin 把蛋白切成肽段，液相色譜分離，MS1 測母離子 m/z，碎裂後 MS2 測子離子，搜尋資料庫反推肽段序列，再由肽段推論蛋白。共享肽段 shared peptides 造成蛋白推論問題 protein inference problem：一個肽段可能屬於多個蛋白異構體。BME 應用：血液生物標誌物、植入物表面吸附蛋白、細胞外囊泡貨物分析都靠質譜。具體數字：Orbitrap 質量準確度小於 2 ppm，鑑定靈敏度達 femtomole 級，靶向 SRM 可達 attomole 級。

Aebersold (2003) and Mann (2003) advanced proteomics through quantification strategies and instrument sensitivity respectively. The mechanism is to first cut proteins into peptides with trypsin, separate them by liquid chromatography, measure the precursor-ion m/z in MS1, fragment them and measure the product ions in MS2, search a database to infer the peptide sequences in reverse, and then infer proteins from the peptides. Shared peptides create the protein inference problem: one peptide may belong to multiple protein isoforms. BME application: blood biomarkers, proteins adsorbed on implant surfaces, and extracellular-vesicle cargo analysis all rely on mass spectrometry. Concrete numbers: Orbitrap mass accuracy is less than 2 ppm, identification sensitivity reaches the femtomole level, and targeted SRM can reach the attomole level.

```mermaid
stateDiagram-v2
    [*] --> Extracted
    Extracted --> Digested
    Digested --> Separated
    Separated --> MS1
    MS1 --> Fragmented
    Fragmented --> MS2
    MS2 --> Identified
    Identified --> Quantified
    Quantified --> [*]
```

---

## 3 個根本分歧

### 分歧 1：無假設的 GWAS 對假設驅動的候選基因研究

支持 GWAS 的最強論證：候選基因時代大量研究因樣本小、門檻寬鬆而無法重複，GWAS 用嚴格門檻與大樣本換來可重複性，並發現許多落在已知生物學之外的位點。支持候選路徑的最強論證：GWAS 只擅長常見變異與小效應，罕見高外顯率變異、基因與環境交互作用仍需家族研究與功能假設引導；而且 GWAS 找到的是標記而非機制。含義：發現階段用無偏掃描，機制階段回到假設與實驗驗證，兩者是流水線的兩段而非對手。工程上這對應先做全域敏感度分析，再對關鍵參數做精細建模。

The strongest argument for GWAS: in the candidate-gene era, many studies could not be replicated because of small samples and lax thresholds; GWAS uses strict thresholds and large samples in exchange for replicability, and has discovered many loci lying outside known biology. The strongest argument for the candidate pathway: GWAS is good only at common variants and small effects, while rare high-penetrance variants and gene–environment interactions still need family studies and functional hypotheses to guide them; moreover, what GWAS finds is a marker, not a mechanism. Implication: use unbiased scanning at the discovery stage and return to hypotheses and experimental validation at the mechanism stage; the two are two segments of a pipeline rather than rivals. In engineering terms, this corresponds to first performing a global sensitivity analysis and then modelling the key parameters in fine detail.

### 分歧 2：RNA-seq 對微陣列，以及 bulk 對單細胞

支持 RNA-seq 的最強論證：不需預設探針，動態範圍超過 1e5，能發現新轉錄本與剪接異構體。支持微陣列的最強論證：在超大隊列中成本與標準化仍有優勢，歷史資料可比性強。更深的分歧在 bulk 與 single-cell 之間：bulk 把數百萬細胞平均，掩蓋稀有細胞群；單細胞解析異質性，但每個細胞的捕獲效率低、dropout 嚴重、成本高。含義：問題決定工具。問組織整體反應可用 bulk 加足夠重複；問哪一類細胞在反應，必須用單細胞或空間轉錄組，並接受更高的噪聲模型複雜度。

The strongest argument for RNA-seq: it needs no preset probes, its dynamic range exceeds 1e5, and it can discover new transcripts and splice isoforms. The strongest argument for microarrays: in very large cohorts they still have advantages in cost and standardisation, and historical data are highly comparable. The deeper disagreement is between bulk and single-cell: bulk averages millions of cells and masks rare cell populations; single-cell resolves heterogeneity, but each cell's capture efficiency is low, dropout is severe, and the cost is high. Implication: the question determines the tool. To ask about the overall tissue response, bulk with sufficient replicates can be used; to ask which cell type is responding, single-cell or spatial transcriptomics must be used, accepting a more complex noise model.

### 分歧 3：mRNA 還是蛋白質更接近功能真相

支持 mRNA 的最強論證：測量便宜、動態範圍大、技術成熟，轉錄變化常是調控的第一步。支持蛋白質的最強論證：執行功能的是蛋白，翻譯效率、蛋白降解與 PTM 使 mRNA 與蛋白相關性在許多系統只有約 0.4–0.6；磷酸化可以在 mRNA 完全不變時改變訊號通路。含義：若結論是關於通路活性或藥物靶點，必須測蛋白或其修飾；若結論是關於調控程序與細胞身份，mRNA 往往足夠。最穩健的設計是同一樣本配對測量兩層，用不一致之處定位調控發生在哪一層。

The strongest argument for mRNA: measurement is cheap, the dynamic range is large, the technology is mature, and transcriptional change is often the first step of regulation. The strongest argument for protein: proteins are what execute function, and translation efficiency, protein degradation, and PTMs make the mRNA–protein correlation only about 0.4–0.6 in many systems; phosphorylation can change a signalling pathway when mRNA does not change at all. Implication: if the conclusion is about pathway activity or a drug target, protein or its modifications must be measured; if the conclusion is about a regulatory programme and cell identity, mRNA is often sufficient. The most robust design is to measure both layers in paired fashion in the same sample and use the points of disagreement to locate the layer at which regulation occurs.

```mermaid
mindmap
  root((Omics evidence))
    Genome
      SNP
      GWAS
      Rare variants
    Transcriptome
      RNA-seq
      Splicing
      Single cell
    Proteome
      Mass spec
      PTM
      Biomarkers
    Epigenome
      Methylation
      Chromatin
```

---

## 核心公式與數值例題

### 公式 1：BLAST E-value

$$E = K m n e^{-\lambda S}$$

其中 $m$ 是查詢序列有效長度，$n$ 是資料庫有效大小，$S$ 是原始比對分數，$K$ 與 $\lambda$ 是依替代矩陣與空位罰分而定的統計參數。數值例：取 $K=0.1$、$m=1000$、$n=10^9$、$\lambda=0.3$、$S=50$，則指數項為 $e^{-15}\approx3.06\times10^{-7}$，$E=0.1\times1000\times10^9\times3.06\times10^{-7}\approx30600$。這表示隨機期望出現約三萬次，完全不顯著。要讓 $E$ 降到 $10^{-5}$，需要 $S$ 約增至 117，因為每增加約 7.7 分，E 值下降約十倍。這說明短比對即使一致率高，也可能毫無統計意義。

Here $m$ is the effective length of the query sequence, $n$ is the effective size of the database, $S$ is the raw alignment score, and $K$ and $\lambda$ are statistical parameters determined by the substitution matrix and gap penalties. Numerical example: taking $K=0.1$, $m=1000$, $n=10^9$, $\lambda=0.3$, and $S=50$, the exponential term is $e^{-15}\approx3.06\times10^{-7}$, and $E=0.1\times1000\times10^9\times3.06\times10^{-7}\approx30600$. This means it is expected to occur about thirty thousand times by chance and is completely non-significant. To bring $E$ down to $10^{-5}$, $S$ needs to increase to about 117, because for every increase of about 7.7 points, the E-value falls by about tenfold. This shows that a short alignment, even with high identity, may have no statistical meaning at all.

### 公式 2：TPM 歸一化

$$TPM_i = \frac{R_i / L_i}{\sum_j (R_j / L_j)} \times 10^6$$

其中 $R_i$ 是基因 $i$ 的讀數，$L_i$ 是以 kb 計的有效長度。數值例：基因 A 長 1 kb 得 1000 reads，基因 B 長 4 kb 得 1000 reads，其餘基因的 $R/L$ 總和為 1,000,000。A 的 $R/L=1000$，B 的 $R/L=250$，所以 A 的 TPM 約 999，B 約 250。原始 count 相同，TPM 卻相差 4 倍，因為同樣讀數攤在更長的基因上代表每分子產生的片段更少、分子數更低。所有基因 TPM 總和恆為 $10^6$，這是它跨樣本可比的原因。

Here $R_i$ is the read count of gene $i$, and $L_i$ is its effective length in kb. Numerical example: gene A is 1 kb long and gets 1000 reads, gene B is 4 kb long and gets 1000 reads, and the sum of $R/L$ over the remaining genes is 1,000,000. A's $R/L=1000$ and B's $R/L=250$, so A's TPM is about 999 and B's is about 250. The raw counts are the same, yet the TPMs differ 4-fold, because the same number of reads spread over a longer gene means fewer fragments produced per molecule and a lower number of molecules. The TPMs of all genes always sum to $10^6$, which is why TPM is comparable across samples.

### 公式 3：負二項變異與 fold change

$$Var = \mu + \alpha \mu^2, \qquad \log_2 FC = \log_2 \frac{\bar{x}_T}{\bar{x}_C}$$

其中 $\mu$ 是平均 count，$\alpha$ 是離散度，$\bar{x}_T$ 與 $\bar{x}_C$ 是處理組與對照組歸一化表達。數值例：$\mu=100$、$\alpha=0.1$ 時變異為 $100+1000=1100$，標準差約 33，遠大於 Poisson 的 10。若處理組均值 400、對照組 100，$\log_2 FC=2$，即 4 倍上調。但若每組只有 2 個重複且離散度大，這 4 倍仍可能不顯著，這正是 DESeq2 借用資訊估計離散度的原因。

Here $\mu$ is the mean count, $\alpha$ is the dispersion, and $\bar{x}_T$ and $\bar{x}_C$ are the normalised expression levels of the treatment and control groups. Numerical example: when $\mu=100$ and $\alpha=0.1$, the variance is $100+1000=1100$ and the standard deviation is about 33, far larger than the Poisson value of 10. If the treatment-group mean is 400 and the control-group mean is 100, $\log_2 FC=2$, that is, a 4-fold upregulation. But if each group has only 2 replicates and the dispersion is large, this 4-fold change may still not be significant, which is exactly why DESeq2 borrows information to estimate dispersion.

### 公式 4：Bonferroni 與 FDR

$$p_{threshold} = \frac{0.05}{N}, \qquad q_{(i)} = p_{(i)} \frac{N}{i}$$

其中 $N$ 是檢驗總數，$p_{(i)}$ 是排序後第 $i$ 小的 p 值，Benjamini 1995 的程序控制 FDR。數值例：GWAS 檢驗 $10^6$ 個獨立變異，門檻為 $5\times10^{-8}$。RNA-seq 檢驗 20,000 個基因，若第 100 小的 p 值為 0.0002，則 q 值為 $0.0002\times20000/100=0.04$，在 FDR 5% 下顯著。Bonferroni 控制的是犯任何一次錯的機率，FDR 控制的是錯誤在發現中所佔比例，後者更適合探索性組學。

Here $N$ is the total number of tests, $p_{(i)}$ is the $i$-th smallest p-value after sorting, and the procedure of Benjamini (1995) controls the FDR. Numerical example: a GWAS tests $10^6$ independent variants, so the threshold is $5\times10^{-8}$. RNA-seq tests 20,000 genes; if the 100th smallest p-value is 0.0002, the q-value is $0.0002\times20000/100=0.04$, significant at an FDR of 5%. Bonferroni controls the probability of making any one error, whereas FDR controls the proportion of errors among the discoveries; the latter is better suited to exploratory omics.

### 公式 5：質譜質量誤差

$$ppm = \frac{m_{measured} - m_{theoretical}}{m_{theoretical}} \times 10^6$$

數值例：理論 m/z 為 1000.0000，測量值 1000.0015，誤差為 1.5 ppm，符合 Orbitrap 小於 2 ppm 的規格。若誤差達 50 ppm，候選肽段數量暴增，假鑑定率上升。質量準確度因此直接決定資料庫搜尋的特異性，儀器校準不是例行公事，而是統計推論的一部分。

Numerical example: the theoretical m/z is 1000.0000 and the measured value is 1000.0015, an error of 1.5 ppm, which meets the Orbitrap specification of less than 2 ppm. If the error reached 50 ppm, the number of candidate peptides would surge and the false identification rate would rise. Mass accuracy therefore directly determines the specificity of a database search; instrument calibration is not a routine chore but part of statistical inference.

### 公式 6：遺傳度分解

$$h^2_{SNP} = \frac{Var(G_{common})}{Var(P)}$$

其中分子是常見 SNP 解釋的遺傳變異，分母是總表型變異。數值例：雙胞胎研究估計身高遺傳度約 0.8，常見 SNP 只解釋約 0.4–0.5，差距來自罕見變異、未被標記的變異與基因交互作用，這就是缺失遺傳度 missing heritability。注意遺傳度是群體統計量，不是個人命運的百分比。

Here the numerator is the genetic variation explained by common SNPs and the denominator is the total phenotypic variation. Numerical example: twin studies estimate the heritability of height at about 0.8, while common SNPs explain only about 0.4–0.5; the gap comes from rare variants, untagged variants, and gene interactions, and this is missing heritability. Note that heritability is a population statistic, not a percentage of an individual's fate.

```mermaid
classDiagram
    class Sample {
        +tissue
        +batch
        +condition
    }
    class Genome {
        +variants
        +callRate
    }
    class Transcriptome {
        +counts
        +TPM
    }
    class Proteome {
        +peptides
        +intensity
    }
    Sample --> Genome
    Sample --> Transcriptome
    Sample --> Proteome
```

---

## Deep Dive 1 — 非編碼基因組：垃圾 DNA 還是調控系統

人類基因組約 98.5% 不編碼蛋白。早期稱為垃圾 DNA junk DNA，現在理解為多層調控系統：啟動子與增強子 enhancer 決定基因何時開啟，絕緣子劃分染色質域，長非編碼 RNA 與 microRNA 調節 RNA 穩定性與翻譯，重複序列影響基因組結構。ENCODE 計劃曾宣稱大部分基因組有生化活性，引發爭論，因為生化活性不等於演化上被選擇的功能。嚴謹的判準是保守性與擾動實驗：刪掉一段序列，表型是否改變。GWAS 位點大多落在非編碼區，正說明調控變異是常見病的主要來源。案例：FTO 基因座的肥胖關聯 SNP 實際調控鄰近的 IRX3 基因，提醒我們最近的基因未必是因果基因。BME 含義：基因編輯的安全評估不能只看編碼區，增強子擾動同樣可能致病。

About 98.5% of the human genome does not encode protein. Once called junk DNA, it is now understood as a multi-layered regulatory system: promoters and enhancers determine when a gene is switched on, insulators partition chromatin domains, long non-coding RNAs and microRNAs regulate RNA stability and translation, and repetitive sequences affect genome structure. The ENCODE project once claimed that most of the genome has biochemical activity, provoking controversy, because biochemical activity is not the same as function under evolutionary selection. The rigorous criteria are conservation and perturbation experiments: if a stretch of sequence is deleted, does the phenotype change? Most GWAS loci fall in non-coding regions, which shows precisely that regulatory variation is the main source of common disease. Case: the obesity-associated SNP at the FTO locus actually regulates the neighbouring IRX3 gene, reminding us that the nearest gene is not necessarily the causal gene. BME implication: safety assessment of gene editing cannot look only at coding regions; enhancer perturbation can likewise cause disease.

## Deep Dive 2 — 比對統計：從分數到可信度

局部比對的統計理論由 Karlin 與 Altschul 建立：隨機序列的最高局部比對分數服從極值分佈，因此 E-value 可以解析計算。替代矩陣的選擇要配合演化距離：BLOSUM62 適合中距離，BLOSUM45 適合遠源同源，PAM 矩陣由 Dayhoff 的工作發展而來。空位罰分分為開啟與延伸兩部分，因為一個長缺失在演化上通常是一次事件而非多次。工作例：查詢 500 胺基酸蛋白，資料庫 $n=10^{10}$，要達到 $E<10^{-10}$ 需要原始分數約 150 以上。案例：用 BLAST 檢查 CRISPR 嚮導 RNA 的脫靶位點時，短序列使 E-value 統計失效，必須改用專門的脫靶預測工具，這是工具適用範圍的典型教訓。

The statistical theory of local alignment was established by Karlin and Altschul: the highest local alignment score of random sequences follows an extreme-value distribution, so the E-value can be calculated analytically. The choice of substitution matrix must match the evolutionary distance: BLOSUM62 suits medium distances, BLOSUM45 suits distant homologues, and the PAM matrices developed from Dayhoff's work. Gap penalties are split into opening and extension parts, because one long deletion is usually a single event in evolution rather than many. Worked example: querying a 500-amino-acid protein against a database of $n=10^{10}$, reaching $E<10^{-10}$ requires a raw score of about 150 or above. Case: when using BLAST to check the off-target sites of a CRISPR guide RNA, the short sequence makes E-value statistics fail, and dedicated off-target prediction tools must be used instead; this is a classic lesson in the scope of applicability of a tool.

## Deep Dive 3 — 差異表達的陷阱：組成偏差與批次效應

RNA-seq 的 count 是組成數據 compositional data：文庫總讀數固定，一個高表達基因暴增會擠壓所有其他基因的比例，造成假性下調。DESeq2 用中位數比值法估計 size factor，假設大多數基因不變；若處理使全轉錄組放大，這個假設崩潰，需要 spike-in 對照。批次效應更隱蔽：若處理組全部在週一測序、對照組全部在週五，批次與條件完全混雜，任何統計校正都救不回來。正確做法是實驗設計階段就隨機化與平衡批次。案例：許多早期癌症生物標誌物研究因病例與對照來自不同中心而失敗，模型學到的是中心而非癌症。工程類比：這等於傳感器校準漂移與被測量同時變化，事後無法分離。

RNA-seq counts are compositional data: the total number of library reads is fixed, so a surge in one highly expressed gene squeezes the proportions of all other genes, creating false downregulation. DESeq2 uses the median-of-ratios method to estimate size factors, assuming most genes do not change; if the treatment amplifies the whole transcriptome, this assumption collapses and spike-in controls are needed. Batch effects are more insidious: if the treatment group is all sequenced on Monday and the control group all on Friday, batch and condition are completely confounded, and no statistical correction can rescue it. The correct approach is to randomise and balance batches at the experimental-design stage. Case: many early cancer biomarker studies failed because cases and controls came from different centres; the model learned the centre, not the cancer. Engineering analogy: this is equivalent to sensor calibration drift changing at the same time as the quantity being measured, which cannot be separated afterwards.

```mermaid
graph TD
    Design[Balanced design] --> Randomise[Randomise batches]
    Randomise --> Sequence[Sequence samples]
    Sequence --> PCA[PCA check]
    PCA --> BatchFound{Batch dominates}
    BatchFound --> Correct[Correct or redesign]
    BatchFound --> Test[Differential test]
    Correct --> Test
```

## Deep Dive 4 — GWAS 設計：功效、混雜與可攜性

GWAS 功效由樣本量、等位基因頻率與效應大小共同決定。頻率 5%、odds ratio 1.2 的 SNP 需要數萬病例才能在 $5\times10^{-8}$ 門檻下檢出。群體分層是最重要的混雜：若病例中某祖源比例更高，該祖源常見的 SNP 會假性關聯。PCA 校正與混合模型是標準防線，QQ plot 的整體膨脹是警訊。另一個問題是可攜性 portability：以歐洲祖源為主訓練的多基因風險分數，在其他祖源人群中準確度明顯下降，因為 LD 結構與等位基因頻率不同。案例：身高與教育程度的 GWAS 樣本超過百萬，找到數千位點，顯示多基因性狀由極多微小效應組成。BME 含義：把風險分數用於臨床篩檢前，必須在目標人群驗證校準度，否則會系統性誤判。

GWAS power is jointly determined by sample size, allele frequency, and effect size. A SNP with a frequency of 5% and an odds ratio of 1.2 needs tens of thousands of cases to be detected at the $5\times10^{-8}$ threshold. Population stratification is the most important confounder: if the proportion of a certain ancestry is higher among cases, SNPs common in that ancestry will show false associations. PCA correction and mixed models are the standard line of defence, and overall inflation of the QQ plot is a warning sign. Another issue is portability: a polygenic risk score trained mainly on European ancestry drops markedly in accuracy in populations of other ancestries, because LD structure and allele frequencies differ. Case: GWAS of height and educational attainment have samples exceeding one million and have found thousands of loci, showing that polygenic traits are composed of very many tiny effects. BME implication: before using a risk score for clinical screening, its calibration must be validated in the target population, otherwise it will misjudge systematically.

## Deep Dive 5 — 定量蛋白質組學：標記、無標記與缺失值

無標記定量 label-free quantification 比較不同運行之間的肽段峰強度，樣本數不受限，但運行間變異與缺失值多。同位素標記如 TMT 把最多 16–18 個樣本混合後一次測量，減少缺失，卻有比值壓縮 ratio compression：共分離的干擾離子把真實倍數變化壓向 1。SILAC 在細胞培養階段標記，適合細胞系但不適合臨床組織。數據獨立採集 DIA 系統性碎裂所有母離子，減少隨機缺失，成為大隊列趨勢。案例：血漿蛋白質組動態範圍超過 $10^{10}$，白蛋白佔一半以上，低豐度生物標誌物需要耗竭或富集。含義：定量方法的選擇是缺失值、壓縮與通量之間的三角取捨，沒有免費午餐。

Label-free quantification compares peptide peak intensities between different runs; the number of samples is unlimited, but between-run variation and missing values are plentiful. Isobaric labelling such as TMT mixes up to 16–18 samples and measures them in one run, reducing missing values, but suffers ratio compression: co-isolated interfering ions compress the true fold change towards 1. SILAC labels during the cell-culture stage and suits cell lines but not clinical tissue. Data-independent acquisition (DIA) systematically fragments all precursor ions, reducing random missingness, and has become the trend for large cohorts. Case: the dynamic range of the plasma proteome exceeds $10^{10}$, albumin accounts for more than half, and low-abundance biomarkers need depletion or enrichment. Implication: the choice of quantification method is a three-way trade-off among missing values, compression, and throughput; there is no free lunch.

---

## 10 個深度問題

1. 人類基因組 3.2 Gbp 只有約 20,000 個蛋白編碼基因，其餘約 98.5% 在做什麼？如何區分生化活性與真正功能？
  The human genome is 3.2 Gbp with only about 20,000 protein-coding genes; what is the remaining about 98.5% doing? How does one distinguish biochemical activity from true function?
2. 計算 BLAST E-value：$S=50$、$\lambda=0.3$、$K=0.1$、$m=1000$、$n=10^9$。顯著嗎？要多高分才顯著？
  Calculate the BLAST E-value: $S=50$, $\lambda=0.3$, $K=0.1$, $m=1000$, $n=10^9$. Is it significant? How high a score is needed for significance?
3. 為何 TPM 比 RPKM 更適合跨樣本比較？用組成數據的觀點解釋。
  Why is TPM better suited than RPKM to cross-sample comparison? Explain from the viewpoint of compositional data.
4. GWAS 找到 $p=10^{-6}$ 的 SNP，算全基因組顯著嗎？應如何校正與跟進？
  A GWAS finds a SNP with $p=10^{-6}$; does it count as genome-wide significant? How should it be corrected and followed up?
5. 為何 SNP 遺傳度通常低於雙胞胎研究的遺傳度？缺失的部分去哪了？
  Why is SNP heritability usually lower than the heritability from twin studies? Where has the missing part gone?
6. MS 與 MS/MS 各提供什麼資訊？為何只靠 MS1 不能鑑定蛋白？
  What information do MS and MS/MS each provide? Why can MS1 alone not identify a protein?
7. 設計一個用質譜找蛋白交互作用的實驗，需要哪些對照？
  Design an experiment to find protein interactions using mass spectrometry; what controls are needed?
8. 什麼是連鎖不平衡？它如何同時使 GWAS 可能又使因果定位困難？
  What is linkage disequilibrium? How does it simultaneously make GWAS possible and make causal localisation difficult?
9. 比較 TMT 標記與無標記定量：通量、缺失值、比值壓縮各如何取捨？
  Compare TMT labelling with label-free quantification: how do throughput, missing values, and ratio compression trade off in each?
10. 中心法則每一箭頭有哪些調控層？舉例說明 mRNA 不變但功能大變的情況。
  What regulatory layers are there at each arrow of the central dogma? Give examples where mRNA is unchanged but function changes greatly.

---

## 詳解 1 — 非編碼區的功能判準

非編碼區包含調控元件、非編碼 RNA 基因、內含子、重複序列與結構性 DNA。判準分三層：生化活性如轉錄或蛋白結合只是最弱證據；演化保守性顯示選擇壓力；擾動實驗如 CRISPR 刪除或鹼基編輯改變表型是最強證據。計算上，編碼區約 1.5%，但保守序列約 5%，GWAS 顯著位點約九成落在非編碼區且富集於增強子。結論不是 98.5% 全有用或全是垃圾，而是功能密度不均勻，必須逐段驗證。FTO 與 IRX3 的例子說明調控元件可以越過最近基因作用於遠處靶基因，三維染色質接觸圖因此成為註釋 GWAS 位點的必需工具。

Non-coding regions contain regulatory elements, non-coding RNA genes, introns, repetitive sequences, and structural DNA. The criteria have three layers: biochemical activity such as transcription or protein binding is only the weakest evidence; evolutionary conservation shows selective pressure; and perturbation experiments such as CRISPR deletion or base editing changing the phenotype are the strongest evidence. Quantitatively, coding regions are about 1.5%, but conserved sequences are about 5%, and about ninety percent of significant GWAS loci fall in non-coding regions and are enriched in enhancers. The conclusion is not that 98.5% is all useful or all junk, but that functional density is uneven and must be verified segment by segment. The example of FTO and IRX3 shows that a regulatory element can bypass the nearest gene and act on a distant target gene, so three-dimensional chromatin contact maps have therefore become an essential tool for annotating GWAS loci.

## 詳解 2 — E-value 計算

代入 $E=Kmn e^{-\lambda S}=0.1\times1000\times10^9\times e^{-15}$。$e^{-15}\approx3.06\times10^{-7}$，前因子為 $10^{11}$，故 $E\approx3.06\times10^4$，隨機期望三萬次，完全不顯著。求 $E=10^{-5}$ 的分數：$e^{-0.3S}=10^{-16}$，取對數得 $0.3S=16\ln10\approx36.8$，$S\approx123$。直覺是資料庫每大十倍，需要多約 7.7 分補償。實務門檻常用 $E<10^{-5}$ 提示可能同源，$E<10^{-50}$ 近乎確定同源，但還要看比對覆蓋率與功能域完整性。

Substituting $E=Kmn e^{-\lambda S}=0.1\times1000\times10^9\times e^{-15}$: $e^{-15}\approx3.06\times10^{-7}$ and the prefactor is $10^{11}$, so $E\approx3.06\times10^4$, an expectation of thirty thousand occurrences by chance, completely non-significant. Solving for the score giving $E=10^{-5}$: $e^{-0.3S}=10^{-16}$; taking logarithms gives $0.3S=16\ln10\approx36.8$, so $S\approx123$. The intuition is that every tenfold increase in database size needs about 7.7 extra points to compensate. In practice, $E<10^{-5}$ is commonly used to suggest possible homology and $E<10^{-50}$ near-certain homology, but alignment coverage and functional-domain completeness must also be considered.

## 詳解 3 — TPM 的組成邏輯

RPKM 先除以文庫大小再除以長度，問題是每個樣本 RPKM 總和不固定：若樣本 A 有一個基因佔據半數讀數，其餘基因的 RPKM 被整體壓低，與樣本 B 比較時會假性下調。TPM 先把每個基因換算成每分子產量 $R_i/L_i$，再歸一化到總和 $10^6$，因此 TPM 可解讀為每百萬轉錄本中該基因的分子數，跨樣本同尺度。數值上，前面例題中 A 與 B 原始 count 相同，TPM 分別約 999 與 250，正確反映分子數差 4 倍。注意 TPM 適合表達量展示與跨樣本比較，差異檢驗仍應把原始 count 交給 DESeq2，因為檢驗需要計數噪聲模型。

RPKM first divides by library size and then by length; the problem is that the sum of RPKM in each sample is not fixed: if sample A has one gene occupying half the reads, the RPKM of the remaining genes is depressed overall, and they will appear falsely downregulated when compared with sample B. TPM first converts each gene to a per-molecule yield $R_i/L_i$ and then normalises to a total of $10^6$, so TPM can be interpreted as the number of molecules of that gene per million transcripts, on the same scale across samples. Numerically, in the earlier example A and B have the same raw count, with TPMs of about 999 and 250 respectively, correctly reflecting a 4-fold difference in molecule number. Note that TPM suits expression display and cross-sample comparison, while differential testing should still hand the raw counts to DESeq2, because testing needs a count-noise model.

## 詳解 4 — GWAS 顯著性判斷

$p=10^{-6}$ 未達 $5\times10^{-8}$ 的全基因組門檻，該門檻來自約 $10^6$ 個獨立檢驗的 Bonferroni 校正 $0.05/10^6$。在 $10^{-6}$ 水平，全基因組掃描期望約有 1 個假陽性，所以單獨看不可信。跟進路徑：先看 QQ plot 是否整體膨脹排除分層，再在獨立隊列複製 replication，方向與效應一致才升級證據；同時做精細定位 fine-mapping 與功能註釋。若研究是候選位點的預設假設，門檻可放寬，但必須事先聲明，不能事後挑門檻。

$p=10^{-6}$ does not reach the genome-wide threshold of $5\times10^{-8}$; that threshold comes from the Bonferroni correction $0.05/10^6$ for about $10^6$ independent tests. At the $10^{-6}$ level, a genome-wide scan is expected to yield about 1 false positive, so on its own it is not credible. The follow-up path: first check whether the QQ plot is inflated overall to exclude stratification, then replicate in an independent cohort; only if the direction and effect agree is the evidence upgraded, while fine-mapping and functional annotation are done at the same time. If the study is a prespecified hypothesis about a candidate locus, the threshold may be relaxed, but this must be declared in advance; the threshold cannot be chosen after the fact.

## 詳解 5 — 缺失遺傳度

雙胞胎遺傳度包含全部遺傳變異的貢獻，SNP 遺傳度只包含被常見 SNP 標記到的部分。差距來源：罕見變異未被晶片捕獲、結構變異標記不良、基因與基因交互作用、基因與環境交互作用，以及雙胞胎模型假設同卵與異卵共享環境相同所造成的可能高估。隨著全基因組測序與更大樣本，SNP 遺傳度估計逐步上升，身高等性狀已能解釋大部分雙胞胎遺傳度。含義是缺失遺傳度多半是測量與功效問題，而非神秘生物學；但它提醒我們多基因預測的上限由遺傳架構決定。

Twin heritability includes the contributions of all genetic variation, whereas SNP heritability includes only the part tagged by common SNPs. The sources of the gap are: rare variants not captured by arrays, structural variants poorly tagged, gene–gene interactions, gene–environment interactions, and possible overestimation caused by the twin model's assumption that monozygotic and dizygotic twins share the same environment. As whole-genome sequencing and larger samples arrive, SNP heritability estimates rise step by step, and traits such as height can already explain most of the twin heritability. The implication is that missing heritability is mostly a problem of measurement and power rather than mysterious biology; but it reminds us that the ceiling of polygenic prediction is set by genetic architecture.

## 詳解 6 — MS 與 MS/MS

MS1 測量完整肽段母離子的 m/z 與強度，給出質量與定量資訊，但同一質量可對應許多序列，無法唯一鑑定。MS/MS 選一個母離子碎裂，子離子質量階梯對應胺基酸序列的斷裂位置，相鄰峰差即胺基酸質量，因此能讀出序列。鑑定靠把實驗譜圖與資料庫理論譜圖匹配打分，並用 decoy 資料庫估計 FDR，通常控制在 1%。定量可用 MS1 峰強度、TMT 報告離子或 DIA 碎片強度。質量準確度例：1000 m/z 處 1.5 ppm 誤差只有 0.0015 Da，候選空間因此大幅縮小。

MS1 measures the m/z and intensity of intact peptide precursor ions, giving mass and quantification information, but the same mass can correspond to many sequences and cannot identify uniquely. MS/MS selects one precursor ion and fragments it; the ladder of product-ion masses corresponds to the cleavage positions of the amino-acid sequence, and the difference between adjacent peaks is the amino-acid mass, so the sequence can be read out. Identification relies on matching and scoring the experimental spectrum against theoretical spectra from a database, and estimating FDR with a decoy database, usually controlled at 1%. Quantification can use MS1 peak intensity, TMT reporter ions, or DIA fragment intensity. Mass-accuracy example: a 1.5 ppm error at 1000 m/z is only 0.0015 Da, so the candidate space shrinks greatly.

## 詳解 7 — 交互作用組實驗設計

用親和純化加質譜 AP-MS：把誘餌蛋白加標籤在接近生理水平表達，裂解細胞，樹脂捕獲，洗滌，酶切，LC-MS/MS。對照至少四類：空標籤對照排除樹脂背景、無關誘餌對照排除黏性蛋白、生物重複至少三次、以及互惠驗證用獵物作誘餌反向捕獲。定量比較用無標記強度或 TMT，統計上用 SAINT 等工具依對照分佈給交互作用打分。假陽性主要來自高豐度污染物與裂解後才形成的人工結合，可用交聯質譜或鄰近標記如 BioID 在活細胞內捕捉短暫交互作用補強。結論要區分直接結合與同複合體共存，質譜本身只證明後者。

Use affinity purification plus mass spectrometry (AP-MS): tag the bait protein and express it at close to physiological levels, lyse the cells, capture on resin, wash, digest, and run LC-MS/MS. At least four kinds of control are needed: an empty-tag control to exclude resin background, an unrelated-bait control to exclude sticky proteins, at least three biological replicates, and reciprocal validation using the prey as bait for reverse capture. Quantitative comparison uses label-free intensity or TMT, and statistically tools such as SAINT score interactions against the control distribution. False positives mainly come from high-abundance contaminants and artificial binding formed only after lysis; crosslinking mass spectrometry or proximity labelling such as BioID can capture transient interactions inside living cells as reinforcement. Conclusions must distinguish direct binding from coexistence in the same complex; mass spectrometry itself proves only the latter.

## 詳解 8 — 連鎖不平衡的雙面性

LD 是鄰近等位基因非隨機共同出現，用 $r^2$ 量化，源於重組率有限：距離越近，歷史上越少被重組打散。GWAS 因此只需基因分型標記 SNP，就能代理未測的因果變異，晶片用約 50 萬標記覆蓋全基因組。但同一機制使顯著位點是一整段相關變異，無法直接指出哪一個因果，需要精細定位結合功能註釋與跨祖源 LD 差異縮小候選集。計算直覺：$r^2=0.8$ 的標記能捕獲因果變異大部分訊號，但效應估計被稀釋，所需樣本量約放大 $1/r^2=1.25$ 倍。

LD is the non-random co-occurrence of neighbouring alleles, quantified by $r^2$, arising from limited recombination rates: the closer the distance, the less often they have historically been broken apart by recombination. GWAS therefore needs only to genotype marker SNPs to proxy unmeasured causal variants, and an array covers the whole genome with about 500,000 markers. But the same mechanism makes a significant locus a whole stretch of correlated variants, so it cannot directly indicate which one is causal; fine-mapping combined with functional annotation and cross-ancestry LD differences is needed to shrink the candidate set. Quantitative intuition: a marker with $r^2=0.8$ can capture most of the causal variant's signal, but the effect estimate is diluted and the required sample size is enlarged by about $1/r^2=1.25$-fold.

## 詳解 9 — TMT 對無標記

TMT 優勢是多樣本同運行測量，缺失值少、通量高、適合時間序列；劣勢是比值壓縮使真實 4 倍變化可能只測到 2 倍，且標記試劑成本高、樣本數上限約 16–18。無標記優勢是樣本數不限、無壓縮、流程簡單；劣勢是運行間變異大、隨機採樣造成缺失值、需要嚴格的保留時間對齊與歸一化。選擇原則：小隊列精確比較可用 TMT 並用 MS3 減輕壓縮；大隊列生物標誌物研究傾向 DIA 無標記。無論哪種，都要報告缺失值處理方式，因為缺失常與低豐度相關，隨意填補會製造假差異。

The advantages of TMT are measuring many samples in the same run, few missing values, high throughput, and suitability for time series; its disadvantages are that ratio compression may make a true 4-fold change measure as only 2-fold, labelling reagents are costly, and the sample-number ceiling is about 16–18. The advantages of label-free are unlimited sample numbers, no compression, and a simple workflow; its disadvantages are large between-run variation, missing values caused by stochastic sampling, and the need for strict retention-time alignment and normalisation. Selection principle: for precise comparison of a small cohort, TMT can be used with MS3 to alleviate compression; for large-cohort biomarker studies, DIA label-free is favoured. Whichever is used, the handling of missing values must be reported, because missingness is often related to low abundance and careless imputation will manufacture false differences.

## 詳解 10 — 每層調控與不一致案例

DNA 層：甲基化與染色質狀態決定可接近性。RNA 層：轉錄因子、增強子、剪接、RNA 修飾與降解決定 mRNA 量與異構體。翻譯層：microRNA、起始因子磷酸化如 eIF2α 在壓力下整體抑制翻譯。蛋白層：磷酸化、泛素化、定位與降解決定活性。經典不一致案例：胰島素訊號在數分鐘內經磷酸化級聯改變蛋白活性，mRNA 完全來不及變化；鐵調節蛋白 IRP 在缺鐵時結合 ferritin mRNA 抑制其翻譯，mRNA 量不變而蛋白下降。結論是測量層次必須對準問題的時間尺度與機制層次。

DNA layer: methylation and chromatin state determine accessibility. RNA layer: transcription factors, enhancers, splicing, RNA modification, and degradation determine mRNA amount and isoforms. Translation layer: microRNA and initiation-factor phosphorylation such as eIF2α under stress globally inhibit translation. Protein layer: phosphorylation, ubiquitination, localisation, and degradation determine activity. Classic discordance cases: insulin signalling changes protein activity within minutes through a phosphorylation cascade, far too fast for mRNA to change; the iron regulatory protein IRP binds ferritin mRNA under iron deficiency and inhibits its translation, so mRNA amount is unchanged while protein falls. The conclusion is that the measurement layer must be aligned with the timescale and mechanistic layer of the question.

---

## 實驗設計檢查清單與常見錯誤

- 重複：生物重複至少 3 個，條件與批次交叉平衡，隨機化處理順序。
  Replicates: at least 3 biological replicates, with condition and batch cross-balanced and the processing order randomised.
- 對照：陰性對照、spike-in、空標籤、獨立複製隊列，缺一不可時要說明理由。
  Controls: negative controls, spike-ins, empty tags, and an independent replication cohort; when any of these is indispensable yet absent, the reason must be explained.
- 歸一化：展示用 TPM，檢驗用 count 模型；蛋白定量報告歸一化與缺失值策略。
  Normalisation: use TPM for display and a count model for testing; for protein quantification, report the normalisation and missing-value strategy.
- 多重檢驗：事先聲明門檻，GWAS 用 $5\times10^{-8}$，組學探索用 FDR 並報告 q 值。
  Multiple testing: declare the threshold in advance; GWAS uses $5\times10^{-8}$, exploratory omics uses FDR and reports q-values.
- 混雜：PCA 檢查批次與祖源，QQ plot 檢查膨脹，效應量與信賴區間和 p 值一起報告。
  Confounding: check batch and ancestry with PCA, check inflation with the QQ plot, and report effect sizes and confidence intervals together with p-values.
- 可重複性：記錄參考基因組版本、軟體版本、參數與隨機種子，原始數據上傳公共資料庫。
  Reproducibility: record the reference-genome version, software versions, parameters, and random seed, and upload the raw data to a public database.

常見錯誤包括用技術重複冒充生物重複、只報 p 值不報效應量、用百分比一致性代替 E-value、把 GWAS 標記當因果變異、把 mRNA 變化直接寫成蛋白功能變化。每一項錯誤的共同點是把測量當真相，忘記中間的統計與生物學轉換。

Common errors include passing off technical replicates as biological replicates, reporting only p-values without effect sizes, substituting percentage identity for the E-value, treating a GWAS marker as a causal variant, and writing an mRNA change directly as a change in protein function. The common thread of every one of these errors is treating measurement as truth and forgetting the statistical and biological transformations in between.

## 總結 Summary

| 項目 | 關鍵數字 |
|---|---|
| Human genome 人類基因組 | 3.2 Gbp，約 20,000 蛋白編碼基因 |
| RNA-seq depth 測序深度 | 每樣本 20–50 million reads |
| GWAS threshold 顯著門檻 | p 小於 5e-8 |
| BLAST significance 比對顯著 | E 小於 1e-5 提示同源 |
| Mass spec sensitivity 質譜靈敏度 | femtomole 鑑定，attomole 靶向 |
| mRNA-protein correlation 相關性 | 常約 0.4–0.6 |

五句話帶走本週：中心法則是帶閥門的資訊流；相似度要換算成機率才可信；計數數據要用計數模型；相關性地圖需要功能實驗才能變成因果；蛋白是從肽段推論的，推論步驟就是誤差來源。把這五句用在任何組學論文上，先問測量、再問模型、最後才問結論，BME 的量化訓練就真正轉移到了生物學問題上。

Take away this week in five sentences: the central dogma is an information flow with valves; similarity must be converted into probability before it is credible; count data need count models; a correlation map needs functional experiments before it can become causation; and proteins are inferred from peptides, so the inference step is the source of error. Apply these five sentences to any omics paper — first ask about the measurement, then about the model, and only finally about the conclusion — and the quantitative training of BME will truly have transferred to biological problems.

---

## 附錄：本週自學安排與判讀練習

### 七天安排

- 第一天：重讀中心法則與非編碼區，畫出資訊流與每層調控閥門。
  Day one: reread the central dogma and non-coding regions, and draw the information flow and the regulatory valves at each layer.
- 第二天：手算三個 E-value，改變資料庫大小觀察門檻如何移動。
  Day two: calculate three E-values by hand, changing the database size to observe how the threshold moves.
- 第三天：用試算表手算 TPM，驗證總和恆為一百萬。
  Day three: calculate TPM by hand in a spreadsheet and verify that the total is always one million.
- 第四天：比較 Poisson 與負二項變異，理解生物重複的價值。
  Day four: compare Poisson and negative-binomial variation and understand the value of biological replicates.
- 第五天：推導 Bonferroni 門檻，並用 Benjamini 程序算 q 值。
  Day five: derive the Bonferroni threshold and use the Benjamini procedure to calculate q-values.
- 第六天：追蹤一個肽段從酶切到 MS2 鑑定的完整路徑。
  Day six: trace the complete path of one peptide from digestion to MS2 identification.
- 第七天：挑一篇組學論文，用檢查清單逐項審查設計與結論。
  Day seven: pick an omics paper and audit its design and conclusions item by item with the checklist.

### 判讀任何組學圖表的五個問題

1. 測量的是哪一層：DNA、RNA、蛋白還是修飾？
  Which layer is being measured: DNA, RNA, protein, or modification?
2. 重複是生物重複還是技術重複，批次是否與條件混雜？
  Are the replicates biological or technical, and is batch confounded with condition?
3. 歸一化假設是什麼，該假設在這個系統成立嗎？
  What is the normalisation assumption, and does that assumption hold in this system?
4. 門檻是事先聲明的還是事後挑選的，效應量有多大？
  Was the threshold declared in advance or chosen after the fact, and how large is the effect size?
5. 結論需要因果證據嗎，作者提供了擾動或複製驗證嗎？
  Does the conclusion require causal evidence, and have the authors provided perturbation or replication validation?

### 與 BME 其他週次的連結

- 生物材料週：植入物表面吸附蛋白質組決定免疫反應。
  Biomaterials week: the proteome adsorbed on an implant surface determines the immune response.
- 訊號處理週：質譜峰檢測與 RNA-seq 歸一化共享噪聲模型思維。
  Signal-processing week: mass-spectrometry peak detection and RNA-seq normalisation share noise-model thinking.
- 影像週：空間轉錄組把基因表達放回組織座標。
  Imaging week: spatial transcriptomics puts gene expression back into tissue coordinates.
- 機器學習週：高維小樣本正是組學的典型困境，正則化與交叉驗證不可或缺。
  Machine-learning week: high dimensions with small samples is exactly the typical predicament of omics; regularisation and cross-validation are indispensable.
- 臨床轉譯週：生物標誌物從發現到檢測的驗證鏈條最長，失敗多在複製階段。
  Clinical-translation week: the validation chain for a biomarker from discovery to assay is the longest, and failures mostly occur at the replication stage.

記住工程師的判讀順序：先問測量如何產生，再問模型假設了什麼，最後才接受結論。順序顛倒，是組學文獻中最常見也最昂貴的錯誤。

Remember the engineer's order of interpretation: first ask how the measurement was produced, then ask what the model assumed, and only finally accept the conclusion. Reversing this order is the most common and most expensive error in the omics literature.
