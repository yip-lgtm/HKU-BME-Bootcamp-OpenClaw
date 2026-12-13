# Week 22 Readings — Omics (Genomics, Proteomics) (BIOC3605)

> 課程定位：HKU BIOC3605 — Omics and Systems Biology，Week 22 對應 Genomics、GWAS、Proteomics 與 Bioinformatics pipelines。本文件是 annotated reading guide（註解閱讀指南），不是把三篇論文縮成摘要，而是教你帶著工程問題去讀：量測什麼、噪聲從哪裏來、統計模型假設什麼、結果如何轉化為生物醫學工程（biomedical engineering, BME）的診斷、治療靶點與個人化醫療決策。

## 本週學習目標 Learning Objectives

完成本週後，你應該能夠：

1. 理解 central dogma（中心法則）：DNA → RNA → Protein，並指出每一層量測的資訊損失與調控。
2. 執行 sequence alignment（序列比對）與 BLAST-like searches，解釋分數、E-value 與同源性推論。
3. 解讀 RNA-seq expression data，包括 FPKM、TPM、DESeq2 的正規化與差異表達檢定。
4. 應用 Gene Ontology（GO）enrichment analysis，區分 over-representation 與 gene set enrichment。
5. 理解 GWAS methodology and limitations，包括 linkage disequilibrium、多重檢定與 population stratification。
6. 應用 proteomics data interpretation，包括 peptide identification、false discovery rate 與定量策略。

一句話主線：Omics 的本質不是「大數據」，而是高維、低樣本、強相關、批次效應嚴重的量測系統。工程師的任務是建立從分子訊號到臨床決策的可追溯管線（traceable pipeline），每一步都要能回答：單位是什麼、參考是什麼、誤差多大、假設若錯會怎樣。

## 必讀文獻註解 Required Readings — Annotated

### 1. Lander 2001 — Initial sequencing and analysis of the human genome

Lander 2001 發表於 *Nature* 409, 860–921，是 International Human Genome Sequencing Consortium 的里程碑論文。閱讀重點不在背誦 3.2 Gb 這個數字，而在理解 draft genome 如何由 hierarchical shotgun sequencing 組裝：先建 BAC contig 地圖，再逐段定序，最後拼接。論文指出人類約有 30,000–40,000 個 protein-coding genes（今日估計約 20,000 個），遠少於線蟲的兩倍，說明複雜性來自 alternative splicing 與調控網絡，而非基因數目。另一個關鍵發現是 repeat elements 佔基因組過半，SNP 密度約每 1,000 bp 一個，為後續 HapMap 與 GWAS 奠基。

帶著問題讀：為何 draft 覆蓋約 90% euchromatin 已足以改變生物學？因為基因密集區先完成，剩餘 heterochromatin 多為重複序列。BME 意義：reference genome 讓 variant calling 成為工程問題——把 reads 對齊到參考座標，差異即訊號。

### 2. Altshuler 2008 — Genetic mapping in human disease

Altshuler 2008 發表於 *Science* 322, 881–888，系統整理 GWAS fundamentals and methodology。核心轉變：由 linkage analysis（家系連鎖，解析度 Mb 級）轉向 association study（群體關聯，解析度 kb 級），前提是 common disease–common variant hypothesis 與 linkage disequilibrium（LD）使 tag SNP 能代表鄰近變異。論文強調效應量普遍很小：多數常見變異 odds ratio 僅 1.1–1.3，因此需要數千至數萬樣本與嚴格的 genome-wide significance threshold $p < 5 \times 10^{-8}$。

帶著問題讀：為何 $5 \times 10^{-8}$ 不是武斷數字？因為人類基因組約有一百萬個獨立 LD block，Bonferroni 校正 $0.05/10^6 = 5\times10^{-8}$。BME 意義：polygenic risk score 的工程可行性取決於效應量累加與跨族群可攜性。

### 3. Aebersold 2003 — Mass spectrometry-based proteomics

Aebersold 2003 與 Mann 2003 同為 *Nature* 422, 198–207 的作者，全面回顧 mass spectrometry-based proteomics。核心管線：蛋白質酶切成 peptides → liquid chromatography 分離 → MS 量測 mass-to-charge ratio（m/z）→ MS/MS 碎裂 → database search 比對理論譜圖。論文指出 proteome 比 genome 難量測：動態範圍跨越十個數量級（血漿 albumin 約 40 mg/mL，cytokine 可低至 pg/mL），且蛋白質有 phosphorylation、ubiquitination 等 post-translational modifications（PTM），同一基因可產生數十種 proteoform。

帶著問題讀：為何 peptide 是 proteomics 的量測單位而非 intact protein？因為酶切後肽段長度與電荷適合 LC-MS，代價是 protein inference problem——shared peptides 無法唯一對應蛋白質。BME 意義：biomarker 檢測最終量的是蛋白質，質譜是發現階段的引擎，臨床轉化需 targeted assay 如 MRM/PRM 或 immunoassay。

### 延伸閱讀建議（按問題選讀）

- 定序原理：Sanger 1977 的 chain-termination sequencing 是第一代定序的化學基礎；理解它才懂 NGS 的 sequencing-by-synthesis 如何平行化。
- 比對演算法：Needleman 1970 的 global alignment 與 Smith 1981 的 local alignment 是所有比對工具的動態規劃源頭；Altschul 1990 的 BLAST 以 heuristic 換速度。
- RNA-seq 統計：Love 2014 的 DESeq2 以 negative binomial GLM 處理 count data；Mortazavi 2008 定義 RPKM 並開啟轉錄組定量討論。
- 富集分析：Ashburner 2000 建立 Gene Ontology；Subramanian 2005 的 GSEA 避免任意截斷基因清單。
- 蛋白質組定量：Cox 2008 的 MaxQuant 與 label-free quantification（LFQ）是現代 proteomics 管線的代表。

## 中英對照術語表 Terminology

| English | 中文 | 一句定義 |
|---|---|---|
| Genomics | 基因組學 | 研究完整 DNA 序列與變異的學科 |
| Transcriptomics | 轉錄組學 | 研究全部 RNA 轉錄本的豐度與結構 |
| Proteomics | 蛋白質組學 | 研究全部蛋白質及其修飾與交互作用 |
| Reference genome | 參考基因組 | 座標系統，變異相對它定義 |
| Variant calling | 變異檢出 | 由 reads 推斷 SNP 與 indel 的位置與基因型 |
| Linkage disequilibrium | 連鎖不平衡 | 鄰近等位基因非隨機共現的程度 |
| Genome-wide association study | 全基因組關聯研究 | 逐 SNP 檢定基因型與表型的關聯 |
| Odds ratio | 勝算比 | 每增加一個風險等位基因的疾病勝算倍數 |
| Population stratification | 群體分層 | 祖源差異造成的偽關聯來源 |
| Sequence alignment | 序列比對 | 找兩序列最佳對應與相似度分數 |
| Homology | 同源性 | 共同祖先來源，非單純相似 |
| E-value | 期望值 | 隨機得到同等分數比對的期望次數 |
| Read count | 讀段計數 | 對齊到某基因的 reads 數目 |
| Normalisation | 正規化 | 消除測序深度與組成偏差 |
| Differential expression | 差異表達 | 條件間表達量的統計顯著改變 |
| False discovery rate | 假發現率 | 顯著結果中假陽性的期望比例 |
| Gene Ontology | 基因本體論 | 基因功能的有向無環圖分類系統 |
| Enrichment analysis | 富集分析 | 檢定某功能類別在基因清單中是否過多 |
| Mass spectrometry | 質譜 | 量測離子質荷比以鑑定與定量分子 |
| Peptide-spectrum match | 肽譜匹配 | 實驗 MS/MS 譜圖對理論肽段的指派 |
| Post-translational modification | 翻譯後修飾 | 蛋白質合成後的化學修飾 |
| Biomarker | 生物標誌物 | 可量測並指示生理或病理狀態的分子 |
| Batch effect | 批次效應 | 非生物因素造成的系統性量測差異 |
| Polygenic risk score | 多基因風險分數 | 全基因組效應量的加權總和 |

## 5 個核心心智模型

### 模型 1：參考座標模型 Reference-as-Coordinate（Lander 2001）

機制：把 3.2 Gb 人類基因組當作地圖座標，個人基因組是參考加上一組 variants（每人約 400–500 萬個，其中 SNP 約 360 萬、indel 約 60 萬）。定序不再從零組裝，而是 alignment + variant calling，計算量大幅下降。
BME 應用：臨床基因檢測報告以 HGVS 命名法標記變異，如 c.76A>T，必須註明 transcript 與 genome build（GRCh37 或 GRCh38），否則座標錯位會導致誤診。
具體數字：短讀段 150 bp、覆蓋深度 30× 時，雜合 SNP 的等位基因讀段數期望 15:15，二項分佈標準差約 $\sqrt{30 \times 0.5 \times 0.5} \approx 2.7$，故 VAF 偏離 0.5 超過 0.18 已屬異常，需考慮拷貝數變異或污染。

### 模型 2：LD 標籤模型 Tagging by Linkage Disequilibrium（Altshuler 2008）

機制：鄰近 SNP 因重組率低而相關，$r^2$ 衡量兩 SNP 等位基因的相關平方。$r^2 > 0.8$ 時，測一個 tag SNP 近似測另一個。HapMap 計劃證明約 50 萬個 tag SNP 可捕獲歐洲人群大部分常見變異。
BME 應用：genotyping array 設計在固定晶片上放 60–90 萬個探針，靠 imputation 補齊至數千萬變異，成本由全基因組定序的數百美元降至數十美元。
具體數字：若因果變異與 tag SNP 的 $r^2 = 0.64$，檢定統計量約縮小為 $\sqrt{0.64}=0.8$ 倍，等效樣本量損失 36%，需增加約 56% 樣本補償。

### 模型 3：計數噪聲模型 Counts Are Not Continuous（Love 2014）

機制：RNA-seq 的 read count 是離散計數，變異數大於平均數（overdispersion）。DESeq2 以 negative binomial 分佈建模，dispersion 由生物重複估計並以 empirical Bayes 收縮，低計數基因借用高計數基因的資訊。
BME 應用：腫瘤轉錄組分型、藥物反應預測都依賴差異表達清單；用 t-test 處理原始 counts 會低估低表達基因的變異，產生假陽性靶點。
具體數字：基因平均 count = 10、dispersion $\alpha = 0.1$ 時，變異數 $= \mu + \alpha\mu^2 = 10 + 10 = 20$，是 Poisson 假設（變異數 10）的兩倍，標準誤放大 $\sqrt{2}\approx1.41$ 倍。

### 模型 4：肽段推論模型 Peptide-to-Protein Inference（Aebersold 2003）

機制：質譜量到的是 peptides，蛋白質存在與否是推論。Shared peptides 屬於多個蛋白質（同源家族、isoform），需以 razor peptide 原則與 protein grouping 處理，鑑定信心以 target-decoy FDR 控制在 1%。
BME 應用：血漿 biomarker 發現中，若候選蛋白僅由一條 shared peptide 支持，轉化為臨床檢測前必須以 unique peptide 的 targeted MS 驗證。
具體數字：搜尋 20,000 個蛋白質的理論肽段庫，1% peptide FDR 在 100,000 個 PSM 中容許約 1,000 個假匹配；protein-level FDR 若不另行控制，假蛋白比例可高出數倍。

### 模型 5：網絡富集模型 Function Is a Network Property（Ashburner 2000）

機制：單一基因的 p-value 意義有限，功能以 GO 的 directed acyclic graph（DAG）組織，基因標註會向祖先節點傳播。Enrichment 檢定問的是：差異基因清單中，某功能類別是否比隨機抽樣更多。
BME 應用：組織工程支架誘導分化後，富集分析可驗證 osteogenesis 路徑是否整體上調，而非只看單一 marker 如 RUNX2。
具體數字：背景 20,000 基因、某 GO term 含 200 基因、差異清單 500 基因中命中 20 個，期望命中 $500 \times 200/20000 = 5$ 個，實際 20 個為四倍富集，超幾何 p-value 遠小於 $10^{-6}$。

## 3 個根本分歧

### 分歧 1：常見變異 vs 稀有變異——遺傳力缺失往哪找？

一方（Altshuler 2008 的 common disease–common variant 框架）：常見變異效應雖小但可由大樣本 GWAS 累積，polygenic score 已能解釋身高約 40% 變異，擴大樣本是正道。
另一方（稀有變異陣營）：GWAS 命中的多為調控區 tag SNP，真正因果可能是鄰近稀有、高效應變異；missing heritability 顯示常見變異只解釋家族遺傳力的一部分，需 exome/genome sequencing 做 burden test。
含義：BME 檢測策略分岔——array + PRS 便宜可規模化，定序貴但能找到可行動的稀有致病變異；臨床上兩者互補而非替代。

### 分歧 2：RNA 豐度能否代表蛋白質活性？

一方：轉錄組便宜、成熟、單細胞解析度高，mRNA 與蛋白質相關係數中位數約 0.4–0.6，足夠做路徑層級推論。
另一方（Aebersold 2003 的 proteomics 立場）：蛋白質半衰期、翻譯效率、PTM 與降解使 mRNA 無法預測活性蛋白；藥物靶點是蛋白質，phosphoproteomics 才能量訊號通路的即時狀態。
含義：biomarker 管線設計要決定量測層級；只量 RNA 的診斷可能在蛋白質層失效，驗證階段必須跨層確認。

### 分歧 3：統計顯著 vs 生物重要——p-value 文化之爭

一方：嚴格閾值（GWAS $5\times10^{-8}$、FDR 5%）是高維檢定的必要紀律，否則文獻被假陽性淹沒，2000 年代 candidate gene 研究的複製失敗即前車之鑑。
另一方：閾值二分法丟棄效應量與先驗資訊；odds ratio 1.05 的「顯著」變異臨床無用，而 p = 0.06 的大效應基因可能被錯殺，主張報告 effect size + confidence interval + Bayesian posterior。
含義：工程決策應以效應量與成本效益為準，p-value 只作證據強度的一維投影；診斷產品的驗證終點是臨床效用，不是顯著性。

## 10 個深度問題

1. 為何 TPM 之和恆為 $10^6$ 而 FPKM 之和不固定？這對跨樣本比較意味什麼？
2. DESeq2 為何用 median-of-ratios 而非 total count 正規化？一個高表達基因佔據 50% reads 時會發生什麼？
3. GWAS 閾值 $5\times10^{-8}$ 如何推導？若改用全基因組定序檢定 3,000 萬變異，閾值應如何變？
4. LD 的 $r^2$ 與 $D'$ 有何不同？為何 tagging 用 $r^2$ 而演化分析常用 $D'$？
5. BLAST 的 E-value 為何依賴資料庫大小？同樣分數在小資料庫與大資料庫的意義差異？
6. Needleman 1970 global alignment 與 Smith 1981 local alignment 的遞迴式差在哪一項？生物意義是什麼？
7. GO enrichment 為何必須指定 background gene set？用全基因組當背景會如何扭曲結果？
8. Target-decoy FDR 如何估計？為何 decoy 命中數能代表假陽性數？
9. Population stratification 如何製造假關聯？PCA 校正的原理與極限是什麼？
10. 蛋白質組動態範圍為何使血漿 biomarker 發現如此困難？depletion 與 fractionation 各付出什麼代價？

## Deep Dive 1 — 序列比對與 BLAST 序列比對的動態規劃

中文講解：Alignment 是 omics 的地基——reads 對齊基因組、蛋白質找同源、引物設計查專一性，全是比對。Needleman 1970 提出 global alignment，要求兩序列全長對應，適合長度相近的同源序列；Smith 1981 提出 local alignment，只找最佳局部片段，適合在長蛋白質中找保守 domain。兩者都是 dynamic programming：填表時每格取左、上、左上三方向最大值。

English: The scoring matrix (e.g., BLOSUM62 for proteins) encodes evolutionary substitution log-odds; gap penalties model insertions and deletions. Affine gap penalty charges gap opening more than extension, because one long indel is more plausible than many single gaps.

遞迴式（local alignment，Smith 1981）：

$$
H_{i,j} = \max \begin{cases} 0 \\ H_{i-1,j-1} + s(a_i, b_j) \\ H_{i-1,j} - d \\ H_{i,j-1} - d \end{cases}
$$

變量定義：$H_{i,j}$ 為序列 A 前 $i$ 個殘基與序列 B 前 $j$ 個殘基的最佳局部比對分數；$s(a_i,b_j)$ 為 substitution score；$d$ 為 gap penalty；取 0 的選項允許比對在任意位置重新開始，這正是 local 與 global 的唯一形式差異。

 worked example：A = ACGT，B = AGT，match = +2，mismatch = −1，gap = −2。最佳局部比對為 A-GT 對 AGT：A 對 A 得 +2，C 對 gap 得 −2，G 對 G 得 +2，T 對 T 得 +2，總分 4。若強迫 global 且不許末端 gap 免費，分數相同；但若 B 前加 100 個無關殘基，global 分數被拖垮，local 仍為 4——這就是 domain 搜尋要用 local 的原因。

真實案例：Altschul 1990 的 BLAST 以 word seeding 加 ungapped extension 近似 local alignment，速度比完整 DP 快約 50 倍，使全資料庫搜尋可行。E-value 模型 $E = Kmn\,e^{-\lambda S}$ 中，$m$、$n$ 為查詢與資料庫長度，$S$ 為 raw score；資料庫放大十倍，同一分數的 E-value 放大十倍，顯著性下降——這回答深度問題 5 的核心。

```mermaid
flowchart TD
    A[Query sequence] --> B[Seed words]
    B --> C[Find database hits]
    C --> D[Ungapped extension]
    D --> E[Score above threshold]
    E --> F[Gapped alignment]
    F --> G[E-value report]
```

## Deep Dive 2 — RNA-seq 定量與 DESeq2 轉錄組定量統計

中文講解：RNA-seq 的原始輸出是 read counts，但 count 受三個因素污染：sequencing depth（總 reads）、gene length（長基因攔截更多 fragments）、composition（少數高表達基因擠壓其他基因的份額）。FPKM 同時除以深度與長度，TPM 先除長度再縮放到總和 $10^6$，使 TPM 可解讀為「每百萬轉錄本中該基因佔幾份」。

English: Mortazavi 2008 introduced RPKM; TPM later became preferred for within-sample composition. For differential expression, however, neither should be fed into a t-test: Love 2014 DESeq2 models raw counts with a negative binomial GLM and median-of-ratios size factors.

$$
\mathrm{TPM}_i = \frac{c_i / \ell_i}{\sum_j c_j / \ell_j} \times 10^6
$$

變量定義：$c_i$ 為基因 $i$ 的 read count，$\ell_i$ 為有效長度（kb）。worked example：基因 A count = 1,000、長度 2 kb，rate = 500；基因 B count = 1,000、長度 0.5 kb，rate = 2,000。若全轉錄組 rate 總和 = 250,000，則 TPM_A = 2,000，TPM_B = 8,000。兩者 count 相同，但 B 的轉錄本分子數是 A 的四倍，因為短基因要用更多分子才能產生同樣 reads。

DESeq2 的模型：

$$
K_{ij} \sim \mathrm{NB}(\mu_{ij} = s_j q_{ij},\ \alpha_i), \quad \mathrm{Var}(K_{ij}) = \mu_{ij} + \alpha_i \mu_{ij}^2
$$

變量定義：$K_{ij}$ 為基因 $i$ 在樣本 $j$ 的 count；$s_j$ 為 size factor（median-of-ratios 估計）；$q_{ij}$ 正比於真實表達；$\alpha_i$ 為 dispersion。worked example：$\mu = 100$、$\alpha = 0.05$ 時變異數 $= 100 + 500 = 600$，標準差約 24.5，遠大於 Poisson 的 10；忽略 overdispersion 會把 p-value 低估數個數量級。

真實案例：癌症轉錄組研究中，mitochondrial genes 或 immunoglobulin genes 在某些樣本暴增，total-count 正規化會使所有其他基因看似下調；median-of-ratios 取多數基因的中位比值，對少數暴增基因免疫，這是 DESeq2 設計的關鍵洞察。

```mermaid
sequenceDiagram
    participant Lab
    participant Seq as Sequencer
    participant Pipe as Pipeline
    participant Stats as DESeq2
    Lab->>Seq: RNA library
    Seq->>Pipe: FASTQ reads
    Pipe->>Pipe: Align and count
    Pipe->>Stats: Count matrix
    Stats->>Lab: Fold change and padj
```

## Deep Dive 3 — GWAS 統計與多重檢定 全基因組關聯研究

中文講解：GWAS 對每個 SNP 做一次關聯檢定，本質是百萬次假設檢定。Altshuler 2008 強調三個紀律：genome-wide significance、replication cohort、以及校正 population stratification。效應量以 odds ratio 報告，模型通常是 logistic regression 並加入年齡、性別與 ancestry principal components 作共變量。

English: Hirschhorn 2005 and McCarthy 2008 codified GWAS practice: stringent QC (call rate, Hardy-Weinberg, relatedness), genomic control lambda to diagnose inflation, and independent replication before claiming a locus.

$$
\mathrm{logit}\,P(Y=1) = \beta_0 + \beta_1 G + \sum_{k=1}^{10} \gamma_k \mathrm{PC}_k + \delta^\top X
$$

變量定義：$Y$ 為疾病狀態，$G \in \{0,1,2\}$ 為風險等位基因劑量，$\mathrm{PC}_k$ 為祖源主成分，$X$ 為年齡性別等共變量。$\exp(\beta_1)$ 即每等位基因 odds ratio。worked example：$\beta_1 = 0.182$ 時 OR $= e^{0.182} \approx 1.20$；基線風險 10% 的人帶兩個風險等位基因，勝算由 $0.1/0.9=0.111$ 乘 $1.2^2=1.44$ 得 0.16，風險升至 $0.16/1.16 \approx 13.8\%$——單一 SNP 的預測力很弱，必須累積成 polygenic score。

多重檢定校正：

$$
\alpha_{\mathrm{GWAS}} = \frac{0.05}{10^6} = 5 \times 10^{-8}
$$

變量定義：分母為人類基因組獨立檢定數的近似（LD block 數）。worked example：若定序檢定 3,000 萬個變異且假設獨立，Bonferroni 閾值 $= 0.05/(3\times10^7) \approx 1.7\times10^{-9}$；但稀有變異間 LD 弱、常見變異間 LD 強，實務上以 permutation 或有效檢定數校準。

真實案例：TCF7L2 與第二型糖尿病是 GWAS 早期最強訊號，OR 約 1.4，遠高於典型 1.1–1.2；FTO 基因座與肥胖的關聯後來被證明經 IRX3/IRX5 調控脂肪細胞產熱，說明 GWAS 命中位置不等於因果基因，functional follow-up 不可省。

```mermaid
stateDiagram-v2
    [*] --> QC
    QC --> Association
    Association --> InflationCheck
    InflationCheck --> Replication
    Replication --> FineMapping
    FineMapping --> FunctionalValidation
    FunctionalValidation --> [*]
```

## Deep Dive 4 — 質譜蛋白質組學 蛋白質鑑定與定量

中文講解：Aebersold 2003 的管線把蛋白質問題轉成肽段問題：trypsin 在 K/R 後切割，產生長度適中的 peptides；LC 按疏水性分離；MS1 量 m/z 與強度；儀器挑強離子做 MS/MS 碎裂，b/y ions 的質量差讀出序列。Database search 把實驗譜與理論譜比對，target-decoy 策略估計 FDR。

English: Mann 2003 emphasised that mass accuracy is identification power: high-resolution instruments measure m/z to parts-per-million, shrinking the candidate peptide space. Cox 2008 MaxQuant added LFQ normalisation and match-between-runs for label-free quantification across many samples.

$$
\mathrm{ppm\ error} = \frac{m_{\mathrm{observed}} - m_{\mathrm{theoretical}}}{m_{\mathrm{theoretical}}} \times 10^6
$$

變量定義：$m$ 為單同位素質量。worked example：理論質量 1,000.5000 Da、量測 1,000.5050 Da，誤差 $= 0.005/1000.5 \times 10^6 \approx 5$ ppm。搜尋容忍度設 10 ppm 時候選肽段數遠少於 0.5 Da 的低解析設定，假匹配同步下降。

真實案例：血漿 proteomics 中 albumin、IgG 等 top 14 蛋白佔總質量約 95%，不 depletion 則低豐度 cytokine（pg/mL 級）被離子抑制淹沒；depletion 柱的代價是共去除與 albumin 結合的低豐度蛋白，且成本與變異上升。工程取捨要在靈敏度、通量、重現性之間量化，而非追求單一指標。

```mermaid
flowchart LR
    A[Protein sample] --> B[Trypsin digest]
    B --> C[LC separation]
    C --> D[MS1 survey]
    D --> E[MS2 fragmentation]
    E --> F[Database search]
    F --> G[FDR control]
    G --> H[Protein quantification]
```

## Deep Dive 5 — GO 富集與多組學整合 功能富集與系統生物學

中文講解：Ashburner 2000 的 Gene Ontology 分三個面向：biological process、molecular function、cellular component，以 DAG 組織，子節點標註自動傳播到父節點。Enrichment 的兩大流派：over-representation analysis（ORA，先截斷差異清單再做超幾何檢定）與 Subramanian 2005 的 GSEA（用全基因排序的 running-sum 統計，不需截斷）。

English: The background set must be genes that could have been detected — expressed genes in RNA-seq, quantified proteins in proteomics. Using the whole genome inflates enrichment for tissue-specific terms because undetectable genes can never enter the hit list.

$$
P(X \ge k) = \sum_{x=k}^{\min(K,n)} \frac{\binom{K}{x}\binom{N-K}{n-x}}{\binom{N}{n}}
$$

變量定義：$N$ 為背景基因總數，$K$ 為 GO term 內基因數，$n$ 為差異清單大小，$k$ 為命中數。worked example：$N=20000$、$K=200$、$n=500$、$k=20$，期望命中 5，超幾何尾概率約 $10^{-7}$ 量級；但同時檢定上萬個 GO term，必須做 Benjamini-Hochberg FDR 校正，且 GO term 彼此重疊使檢定非獨立，結果應以代表性 term 摘要而非逐條宣稱。

真實案例：多組學整合中，genomics 給因果錨點（Mendelian randomisation）、transcriptomics 給組織特異表達、proteomics 給可成藥靶點豐度；三層一致的基因（如 PCSK9：功能缺失變異降膽固醇、肝臟高表達、蛋白為抗體靶點）是藥物開發成功率最高的模式。

```mermaid
mindmap
  root((Omics Integration))
    Genomics
      GWAS
      Variant calling
    Transcriptomics
      RNA-seq
      Single cell
    Proteomics
      Mass spectrometry
      PTM
    Systems
      GO enrichment
      Pathways
```

## 閱讀管線總覽 Pipeline Overview

```mermaid
graph TD
    A[Sample and phenotype] --> B[DNA RNA Protein extraction]
    B --> C[Sequencing or MS]
    C --> D[QC and alignment]
    D --> E[Quantification]
    E --> F[Statistical model]
    F --> G[Enrichment and interpretation]
    G --> H[Validation assay]
    H --> I[Clinical or engineering decision]
```

```mermaid
classDiagram
    class Genome
    class Transcriptome
    class Proteome
    class Phenotype
    Genome --> Transcriptome : transcription
    Transcriptome --> Proteome : translation
    Proteome --> Phenotype : function
    Genome --> Phenotype : GWAS
```

讀三篇必讀文獻的建議次序：先 Lander 2001 建立座標與變異概念，再 Altshuler 2008 理解群體統計紀律，最後 Aebersold 2003 看量測物理如何限制蛋白質推論。每篇讀完用一句話寫下：量測單位、主要噪聲、統計假設、工程產出。寫不出來的地方就是要重讀的地方。

## 詳解 1 — TPM 與 FPKM 的正規化差異

TPM 先把每個基因的 count 除以長度得 rate，再縮放使總和為 $10^6$，因此 TPM 是組成比例，跨樣本可比「份額」。FPKM $= c_i / (\ell_i \times N/10^6)$，其中 $N$ 為總 reads；FPKM 之和隨樣本的長度分佈而變，同一基因在兩樣本 FPKM 相同不代表分子份額相同。worked example：樣本一 rate 總和 250,000，基因 rate 500，TPM = 2,000；樣本二因長基因表達上升 rate 總和變 500,000，該基因 rate 仍 500，TPM 降為 1,000，正確反映份額減半。結論：描述組成用 TPM，差異檢定用原始 counts 加 size factor，兩者不可混用。

## 詳解 2 — Median-of-ratios 與組成偏差

DESeq2 對每個基因計算跨樣本幾何平均，樣本 size factor 取「count/幾何平均」的中位數，假設多數基因不變。若一個基因佔 50% reads 且在處理組翻倍，total-count 正規化會把其他基因全部壓低一半，製造假下調；median-of-ratios 只受中位基因影響，該暴增基因不移動中位數。worked example：10,000 基因中 9,999 個不變、1 個由 50% 升至 67% 份額，total count 法使不變基因表觀 fold change 約 0.67，median 法約 1.0。極限：若真實生物效應使過半基因同向改變（如全局轉錄放大），假設失效，需 spike-in 正規化。

## 詳解 3 — GWAS 閾值的推導

人類常見變異因 LD 而相關，獨立檢定數約一百萬，Bonferroni 控制 family-wise error 0.05 得 $5\times10^{-8}$，Altshuler 2008 時代已成慣例。定序檢定 3,000 萬變異時，稀有變異近乎獨立，閾值趨向 $1.7\times10^{-9}$；但許多稀有變異次數太低、檢定力近零，實務以 burden test 聚合基因內稀有變異，檢定數降回約 20,000 個基因，閾值約 $2.5\times10^{-6}$。要點：閾值隨檢定單位與相關結構變，不是自然常數。

## 詳解 4 — $r^2$ 與 $D'$ 的區別

$D = p_{AB} - p_A p_B$ 量測等位基因共現偏離；$D'$ 是 $D$ 除以給定頻率下的最大值，$D'=1$ 表示無重組證據；$r^2 = D^2/(p_A(1-p_A)p_B(1-p_B))$ 是相關平方，決定 tagging 的檢定力損失。worked example：稀有變異頻率 0.01、常見 SNP 頻率 0.5，即使 $D'=1$（稀有等位基因全在同一單倍型上），$r^2$ 上限約 0.01，常見 SNP 完全 tag 不了稀有變異——這正是 GWAS 盲區與定序必要的數學原因。演化分析關心重組歷史故用 $D'$，關聯檢定關心預測力故用 $r^2$。

## 詳解 5 — E-value 與資料庫大小

Altschul 1990 的模型 $E = Kmn\,e^{-\lambda S}$ 顯示 E-value 正比於搜尋空間 $mn$。同一比對分數在 10,000 條序列的資料庫 E = 0.001，在 10,000,000 條的資料庫 E = 1，後者表示隨機期望出現一次，不再顯著。Bit score $S' = (\lambda S - \ln K)/\ln 2$ 與資料庫無關，適合跨搜尋比較；報告同源性時應同時給 E-value、覆蓋率與 identity，單一數字不足以宣稱功能相同。

## 詳解 6 — Global 與 local 遞迴的差異

Needleman 1970 的遞迴取三方向最大值且邊界以 gap penalty 初始化，強迫全長對應；Smith 1981 只多一項 $\max$ 與 0 比較，並以最大值位置回溯。生物意義：global 假設兩序列全長同源，適合近緣物種同基因；local 假設只有片段同源，適合 domain shuffling 的蛋白質。選錯的代價：用 global 比對含不同 domain 的蛋白，分數被無關區域稀釋；用 local 比對全長同源序列，可能只報最保守片段而漏掉功能位點變異。

## 詳解 7 — Enrichment 的背景集合

ORA 的超幾何模型假設差異清單由背景隨機抽出，背景必須是「有可能被選入清單」的基因。RNA-seq 中未表達基因永遠進不了清單，若以全基因組 20,000 為背景、實際可測僅 12,000，組織特異 GO term 會因分母膨脹而假富集。worked example：term 含 200 基因但其中 100 個在該組織不表達，真實 $K=100$、$N=12000$，期望命中與 p-value 與用 $K=200$、$N=20000$ 顯著不同。Ashburner 2000 的 GO 標註本身也有研究偏倚，熱門基因標註多，富集結果需謹慎解讀。

## 詳解 8 — Target-decoy FDR 估計

把蛋白質序列反轉或打亂建 decoy 資料庫，與 target 等大混合搜尋。Decoy 命中必然是假的，且假 target 命中與 decoy 命中在統計上對稱，故 FDR $\approx$ decoy 命中數 / target 命中數（或 $2D/(T+D)$，視搜尋策略）。worked example：閾值以上 target 命中 50,000、decoy 500，FDR 約 1%。此法由 proteomics 推廣到其他高維鑑定問題，前提是 decoy 與 target 的分數分佈在假命中區間一致；PTM 搜尋空間膨脹時 FDR 控制更關鍵。

## 詳解 9 — Population stratification 與 PCA 校正

若病例組祖源比例與對照組不同，任何祖源間頻率差異大的 SNP 都會假關聯，即使與疾病無關。PCA 把基因型矩陣的主成分抽出，前幾個 PC 對應祖源梯度，放入 logistic regression 作共變量即吸收分層效應；genomic control $\lambda$（檢定統計量中位數/期望中位數）診斷殘餘膨脹，$\lambda$ 明顯大於 1 表示校正不足。極限：PCA 校正不了近親相關與細微結構，混合模型（如 BOLT-LMM）以遺傳關係矩陣處理；跨族群 PRS 可攜性差亦源於 LD 與頻率差異。

## 詳解 10 — 動態範圍與血漿蛋白質組

血漿蛋白濃度跨約 10–12 個數量級：albumin 約 40 mg/mL，interleukin-6 約 pg/mL，相差 $10^{10}$ 倍，遠超質譜單次掃描約 $10^4$–$10^5$ 的動態範圍。Depletion 去除 top 14 高豐度蛋白可提升深度，但共去除結合蛋白且引入變異；fractionation（分餾）以時間換深度，通量下降；targeted MS（PRM）放棄發現、專量候選肽段，靈敏度與重現性最佳。工程決策：發現階段用 depletion + fractionation，驗證與臨床階段轉 targeted assay，並以 CV 與 LLOQ 量化性能。

## 本週自測清單 Self-Check

- 能否不看筆記寫出 TPM、negative binomial 變異數、GWAS 閾值三條公式並定義變量？
- 能否解釋為何 GWAS 命中不等於因果基因，並舉 TCF7L2 或 FTO 為例？
- 能否說明 peptide FDR 1% 不等於 protein FDR 1%？
- 能否為一個 RNA-seq 差異清單選對 enrichment 背景並說明理由？
- 能否畫出由樣本到臨床決策的 omics 管線，並標出每步的 QC 指標？

五項全能口頭講清，才算讀完本週三篇文獻；講不清的對應回 Deep Dive 與詳解重讀。Omics 的工程價值不在產生更多數據，而在把高維噪聲轉成可驗證、可行動、低誤報的決策證據。
