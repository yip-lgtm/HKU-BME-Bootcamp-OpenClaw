# Week 22 Code Lab — Omics: Genomics and Proteomics (BIOC3605)

## 生物信息學計算實驗 Bioinformatics Computational Lab

> **Dependencies**: `numpy`, `scipy`, `pandas`, `matplotlib`（Biopython 為選用）
> **Estimated time**: 4–5 hours
> **Learning goal**: Sequence alignment 序列比對、RNA-seq analysis、GWAS simulation、proteomics 蛋白質組學、GO enrichment 功能富集

Dependencies: `numpy`, `scipy`, `pandas`, `matplotlib` (Biopython is optional). Estimated time: 4–5 hours. Learning goal: sequence alignment, RNA-seq analysis, GWAS simulation, proteomics, and GO enrichment.

本實驗不是背誦軟件按鈕，而是親手重建組學分析的五個統計核心：動態規劃比對、
計數正規化、全基因組關聯、多重檢驗校正，以及超幾何富集。每一節先講生物學問題，
再給可執行外觀的 Python 程式碼，最後用手算例子核對輸出。所有模擬數據都明確標示為
教學模擬，不能當作臨床證據；真實研究還需要批次效應、樣本混雜、祖源結構與獨立驗證。

This lab is not about memorising software buttons, but about rebuilding by hand the five statistical cores of omics analysis: dynamic-programming alignment, count normalisation, genome-wide association, multiple-testing correction, and hypergeometric enrichment. Each section first presents the biological problem, then gives executable-looking Python code, and finally checks the output with a hand-worked example. All simulated data are explicitly labelled as teaching simulations and must not be treated as clinical evidence; real research also requires attention to batch effects, sample confounding, ancestry structure, and independent validation.

```bash
pip install numpy scipy pandas matplotlib biopython
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy import stats
from collections import Counter

rng = np.random.default_rng(42)  # 固定種子，令結果可重現 reproducible
plt.style.use("seaborn-v0_8-whitegrid")
```

### 中英對照術語表 Terminology

Bilingual terminology table.

| English | 中文 | 本週操作定義 |
|---|---|---|
| Global alignment | 全局比對 | 兩條序列由頭到尾對齊，適合長度相近的同源序列 |
| Local alignment | 局部比對 | 只保留得分最高的子序列，適合找保守結構域 |
| Gap penalty | 空位罰分 | 插入或缺失 indel 的代價，控制比對鬆緊 |
| E-value | 期望值 | 隨機資料庫中預期出現同等或更高分命中數 |
| Count matrix | 計數矩陣 | 行為基因、列為樣本的原始 read counts |
| TPM | 每百萬轉錄本數 | 先除基因長度再縮放至總和一百萬 |
| Differential expression | 差異表達 | 校正測序深度與離散度後比較組間表達 |
| Fold change | 倍數變化 | 處理組均值除以對照組均值，常取 log2 |
| SNP | 單核苷酸多態性 | 人群中常見的單鹼基變異位點 |
| Odds ratio | 優勢比 | 病例組等位基因優勢除以對照組優勢 |
| Manhattan plot | 曼哈頓圖 | 按基因組位置繪製負對數 p 值 |
| QQ plot | 分位數圖 | 比較觀測與零假設預期 p 值分佈 |
| Label-free quantification | 無標記定量 | 直接比較不同 run 的肽段離子強度 |
| TMT | 串聯質標籤 | 同位素標籤多重定量，同一 run 測多樣本 |
| Ratio compression | 比值壓縮 | 共分離干擾令觀測倍數變化趨向 1 |
| Gene Ontology | 基因本體論 | 標準化功能、過程與細胞組分詞彙 |
| Enrichment | 富集 | 某功能類別在入選基因中出現多於隨機期望 |
| FDR | 錯誤發現率 | 被宣佈顯著的結果中假陽性的期望比例 |

---

## 5 個核心心智模型

### 模型 1：比對是帶罰分的最佳路徑 — Needleman 1970 與 Smith 1981

Needleman 1970 的全局比對與 Smith 1981 的局部比對，本質都是在二維網格上找
累積分數最高的路徑：對角移動代表配對或錯配，垂直與水平移動代表空位。
機制上，動態規劃 dynamic programming 把指數級的可能比對壓縮成
$O(mn)$ 個子問題；兩條各 1,000 bp 的序列只需一百萬個格子。
BME 應用包括引物特異性檢查、病原體基因分型與 CRISPR guide 脫靶初篩。
具體數字：match = +2、mismatch = −1、gap = −2 時，
`ACGT` 對 `A-GT` 得 2 − 2 + 2 + 2 = 4 分；把 gap 改為 −10，
同一比對變成 −4 分，算法會寧願錯配也不開空位。

Mental model 1: The global alignment of Needleman (1970) and the local alignment of Smith (1981) are both, in essence, searches for the highest cumulative-score path on a two-dimensional grid: diagonal moves represent matches or mismatches, while vertical and horizontal moves represent gaps. Mechanistically, dynamic programming compresses an exponential number of possible alignments into $O(mn)$ subproblems; two sequences of 1,000 bp each need only one million cells. BME applications include primer specificity checking, pathogen genotyping, and preliminary CRISPR guide off-target screening. Concrete numbers: with match = +2, mismatch = −1, and gap = −2, `ACGT` against `A-GT` scores 2 − 2 + 2 + 2 = 4; changing the gap to −10 makes the same alignment −4, and the algorithm would rather accept a mismatch than open a gap.

### 模型 2：分數必須換算成驚訝程度 — Karlin 1990 與 Altschul 1990

原始 alignment score 隨序列長度與資料庫大小膨脹，不能直接跨搜尋比較。
Karlin 1990 的極值分佈理論與 Altschul 1990 的 BLAST 把分數換成 E-value：
在同樣大小的隨機資料庫中，預期有多少命中能達到這個分數。
機制是種子延伸 seed-and-extend 先找短的完全匹配詞，再向兩端延伸，
避免對整個資料庫做完整 Smith-Waterman。BME 應用是新病原序列鑑定與
抗生素抗藥基因搜尋。具體數字：查詢 100 aa、資料庫 $10^6$ aa、
$\lambda = 0.3$、$K = 0.1$ 時，50 分的 E 值約 3.06（不顯著），
80 分則約 $3.8 \times 10^{-4}$（值得追蹤）。

Mental model 2: A raw alignment score inflates with sequence length and database size and cannot be compared directly across searches. The extreme-value distribution theory of Karlin (1990) and the BLAST method of Altschul (1990) convert a score into an E-value: in a random database of the same size, how many hits are expected to reach that score. The mechanism is seed-and-extend, which first finds short exact-match words and then extends them in both directions, avoiding full Smith-Waterman alignment against the whole database. BME applications are identification of novel pathogen sequences and searching for antibiotic-resistance genes. Concrete numbers: with a 100 aa query, a database of $10^6$ aa, $\lambda = 0.3$, and $K = 0.1$, a score of 50 has an E-value of about 3.06 (not significant), whereas a score of 80 has about $3.8 \times 10^{-4}$ (worth following up).

### 模型 3：計數不是表達量，先除長度與深度 — Anders 2010 與 Love 2014

RNA-seq 的 raw counts 同時受基因長度、測序深度與樣本組成影響。
Anders 2010 的 HTSeq 計數與 Love 2014 的 DESeq2 建立了現代流程：
先數 reads，再以 size factor 校正深度，最後用負二項模型檢驗差異。
機制關鍵是離散度 dispersion：生物重複的方差遠大於 Poisson 假設，
忽略它會製造大量假陽性。BME 應用包括腫瘤轉錄組分型與藥物反應標誌物。
具體數字：均值 $\mu = 20$、離散度 $\alpha = 0.1$ 時方差為
$20 + 0.1 \times 400 = 60$，是 Poisson 方差 20 的三倍。

Mental model 3: Raw RNA-seq counts are simultaneously affected by gene length, sequencing depth, and sample composition. The HTSeq counting of Anders (2010) and DESeq2 of Love (2014) established the modern workflow: first count reads, then correct depth with a size factor, and finally test for differences with a negative binomial model. The mechanistic key is dispersion: the variance among biological replicates is far larger than the Poisson assumption, and ignoring it creates many false positives. BME applications include tumour transcriptome subtyping and drug-response biomarkers. Concrete numbers: with mean $\mu = 20$ and dispersion $\alpha = 0.1$, the variance is $20 + 0.1 \times 400 = 60$, three times the Poisson variance of 20.

### 模型 4：全基因組掃描先付多重檢驗稅 — Benjamini 1995

GWAS 一次檢驗一百萬個 SNP，即使全部無效應，$p < 0.05$ 也會出現約
五萬個假陽性。Benjamini 1995 的 FDR 程序與更保守的 Bonferroni 校正，
都是在為「搜尋空間大小」付稅。機制上，Bonferroni 控制至少犯一次錯的
機率，FDR 控制宣佈清單中錯誤所佔比例。BME 應用是疾病易感位點發現與
多基因風險評分 polygenic risk score 的變異篩選。具體數字：
$10^6$ 次檢驗的 Bonferroni 門檻為 $5 \times 10^{-8}$，
即 Manhattan 圖上 $-\log_{10} p = 7.3$ 的慣例紅線。

Mental model 4: A GWAS tests one million SNPs at once; even if all have no effect, about fifty thousand false positives will appear at $p < 0.05$. The FDR procedure of Benjamini (1995) and the more conservative Bonferroni correction both pay a tax for the size of the search space. Mechanistically, Bonferroni controls the probability of making at least one error, whereas FDR controls the proportion of errors in the declared list. BME applications are discovery of disease-susceptibility loci and variant screening for polygenic risk scores. Concrete numbers: the Bonferroni threshold for $10^6$ tests is $5 \times 10^{-8}$, that is, the conventional red line at $-\log_{10} p = 7.3$ on a Manhattan plot.

### 模型 5：功能解讀是抽樣問題 — Ashburner 2000

Ashburner 2000 建立的 Gene Ontology 把基因標註到標準詞彙後，
「這批差異基因是否集中在某通路」就變成超幾何抽樣問題：
從背景基因池無放回抽出入選清單，某類別出現的次數是否多於隨機。
機制上，背景集合 background set 的選擇決定結論，必須是實際被檢測
且有機會入選的基因，而非全基因組。BME 應用是把數百個差異基因
收斂成可驗證的機制假說。具體數字：背景 500 基因、類別含 50 基因、
入選 50 基因中命中 10 個，期望只有 5 個，富集倍數 2.0，
超幾何 $p \approx 0.018$。

Mental model 5: After the Gene Ontology established by Ashburner (2000) annotates genes with standard vocabulary, the question of whether a set of differential genes is concentrated in a pathway becomes a hypergeometric sampling problem: drawing the selected list without replacement from a background gene pool, does a category appear more often than by chance? Mechanistically, the choice of background set determines the conclusion; it must be genes that were actually measured and had a chance of being selected, not the whole genome. The BME application is converging hundreds of differential genes into a testable mechanistic hypothesis. Concrete numbers: with a background of 500 genes, a category containing 50 genes, and 10 hits among 50 selected genes, the expectation is only 5, the enrichment fold is 2.0, and the hypergeometric $p \approx 0.018$.

```mermaid
mindmap
  root((W22 Omics))
    Alignment
      Needleman Wunsch
      Smith Waterman
      BLAST E value
    Transcriptomics
      TPM and FPKM
      Negative binomial
      Volcano plot
    GWAS
      SNP association
      Manhattan plot
      QQ plot
    Proteomics
      LFQ
      TMT
      Ratio compression
    Enrichment
      GO terms
      Hypergeometric test
      FDR control
```

---

## 3 個根本分歧

### 分歧 1：TPM 還是 size-factor 正規化作差異表達？

支持 TPM 的一方認為它直觀：每個樣本總和固定為一百萬，
可跨樣本粗略比較同一基因的相對豐度，適合展示與單樣本解讀。
支持 DESeq2 size factor 的一方反駁：TPM 先除長度再縮放，
在組成差異大的樣本間仍會扭曲，且丟棄了原始計數的抽樣不確定性；
中位數比值法 median-of-ratios 對少數高表達基因更穩健。
含意 implication：畫圖與報告豐度可用 TPM，
但正式差異檢驗應餵原始 counts 給負二項模型，兩者不可混用。

Fundamental disagreement 1: Supporters of TPM argue that it is intuitive: each sample sums to a fixed one million, allowing rough cross-sample comparison of the relative abundance of the same gene, which suits display and single-sample interpretation. Supporters of the DESeq2 size factor counter that TPM first divides by length and then scales, still distorts comparisons between samples with very different composition, and discards the sampling uncertainty in the raw counts; the median-of-ratios method is more robust to a small number of highly expressed genes. Implication: TPM may be used for plotting and reporting abundance, but formal differential testing should feed raw counts to a negative binomial model; the two must not be mixed.

### 分歧 2：Bonferroni 還是 FDR 作 GWAS 與組學門檻？

保守派主張 Bonferroni：GWAS 宣稱一個位點會觸發昂貴的功能驗證，
控制 family-wise error 能保證清單幾乎無假陽性，
$5 \times 10^{-8}$ 已成領域共識。探索派主張 FDR：
Bonferroni 假設檢驗獨立，但連鎖不平衡令相鄰 SNP 高度相關，
實際獨立檢驗數較少，過嚴門檻會漏掉真實小效應位點；
容忍 5% 錯誤比例換取更高檢出力更划算。
含意：確認性宣稱用 Bonferroni，假說生成與通路分析用 FDR，
並在方法中寫明選擇理由。

Fundamental disagreement 2: Conservatives advocate Bonferroni: claiming a GWAS locus triggers expensive functional validation, and controlling the family-wise error ensures the list contains almost no false positives, with $5 \times 10^{-8}$ now a field consensus. Exploratory researchers advocate FDR: Bonferroni assumes independent tests, but linkage disequilibrium makes neighbouring SNPs highly correlated, so the actual number of independent tests is smaller and an overly strict threshold misses true small-effect loci; tolerating a 5% error proportion in exchange for higher power is better value. Implication: use Bonferroni for confirmatory claims and FDR for hypothesis generation and pathway analysis, and state the reason for the choice in the methods.

### 分歧 3：無標記 LFQ 還是 TMT 多重定量作蛋白質組學？

LFQ 支持者指出無標記流程簡單、無標籤成本、動態範圍較寬，
且近年儀器與 MaxQuant 類算法（Cox 2014）令 run 間重現性大增。
TMT 支持者反駁：同一個 run 同時測 8–18 個樣本，
消除了 run 間缺失值 missing values 的主要來源，批次一致性更佳；
代價是共分離干擾造成 ratio compression，真實 4 倍變化可能只測到 3 倍。
含意：樣本多且重視完整矩陣選 TMT，重視絕對倍數與大隊列成本選 LFQ，
且兩者都不應把缺失值直接當作零。

Fundamental disagreement 3: LFQ supporters point out that the label-free workflow is simple, has no labelling cost, and has a wider dynamic range, and that recent instruments and MaxQuant-like algorithms (Cox, 2014) have greatly improved between-run reproducibility. TMT supporters counter that measuring 8–18 samples simultaneously in the same run eliminates the main source of missing values between runs and gives better batch consistency; the cost is that co-isolation interference causes ratio compression, so a true 4-fold change may be measured as only 3-fold. Implication: choose TMT when there are many samples and a complete matrix matters, choose LFQ when absolute fold change and large-cohort cost matter, and in neither case should missing values be treated directly as zero.

```mermaid
flowchart TD
  A[組學研究設計] --> B{主要目標}
  B -->|豐度展示| C[TPM 報告]
  B -->|差異檢驗| D[原始計數加負二項]
  B -->|位點宣稱| E[Bonferroni 門檻]
  B -->|假說探索| F[FDR 控制]
  B -->|多樣本完整矩陣| G[TMT 定量]
  B -->|大隊列低成本| H[LFQ 定量]
```

---

## 10 個深度問題

1. 為何 Smith-Waterman 只把負分截斷為 0，就能把全局比對變成局部比對？

1. Why does merely truncating negative scores to 0 in Smith-Waterman turn global alignment into local alignment?
2. 同一 alignment score 為何在小資料庫顯著、在大資料庫不顯著？

2. Why is the same alignment score significant in a small database but not significant in a large database?
3. TPM 總和恆為一百萬，為何仍不能直接拿來做差異表達檢驗？

3. The TPM sum is always one million, so why can TPM still not be used directly for differential expression testing?
4. 一個基因 counts 由 2 升到 8 與由 2,000 升到 8,000，log2FC 相同，
   為何證據強度完全不同？

4. A gene's counts rise from 2 to 8 and from 2,000 to 8,000, with the same log2FC; why is the strength of evidence completely different?
5. GWAS 的 QQ plot 整體抬升代表多基因信號，還是人群分層混雜？如何分辨？

5. Does an overall elevation of a GWAS QQ plot represent polygenic signal or population-stratification confounding? How can they be distinguished?
6. Bonferroni 門檻 $5 \times 10^{-8}$ 的「一百萬次檢驗」從何而來，
   連鎖不平衡如何影響它？

6. Where does the 'one million tests' behind the Bonferroni threshold $5 \times 10^{-8}$ come from, and how does linkage disequilibrium affect it?
7. TMT 的 ratio compression 為何總是把倍數變化拉向 1，而非隨機放大縮小？

7. Why does TMT ratio compression always pull fold changes toward 1, rather than randomly amplifying or shrinking them?
8. GO 富集把背景由「已檢測基因」換成「全基因組」，p 值會如何被操縱？

8. If GO enrichment changes the background from 'measured genes' to 'the whole genome', how will the p value be manipulated?
9. 蛋白質組學的缺失值多數不是隨機缺失 MNAR，直接填零會造成甚麼偏倚？

9. Most missing values in proteomics are not missing at random but MNAR; what bias does directly filling them with zero cause?
10. 模擬數據中你親手植入的 causal SNP 若未達顯著，是方法失敗、
    檢出力不足，還是效應被模型設定稀釋？如何定量判斷？

10. If a causal SNP you planted in simulated data does not reach significance, is that method failure, insufficient power, or dilution of the effect by the model settings? How can this be judged quantitatively?

---

## Deep Dive 1 — 序列比對 Sequence Alignment：Needleman-Wunsch 與 Smith-Waterman

全局比對回答「兩條完整序列有多相似」，局部比對回答「哪一段最相似」。
遞推式只差一行：局部比對多一個與 0 取最大值，令任何格子都可以
重新開始一段新比對，也可以在最高分處結束。回溯 traceback 則由
終點沿著「哪個前驅格子能解釋目前分數」倒行。

Global alignment answers 'how similar are two complete sequences', while local alignment answers 'which segment is most similar'. The recurrence differs by only one line: local alignment additionally takes the maximum with 0, allowing any cell to restart a new alignment and allowing it to end at the highest score. Traceback then proceeds backwards from the endpoint along 'which predecessor cell explains the current score'.

$$
F(i,j) = \max \begin{cases}
F(i-1,j-1) + s(a_i, b_j) \\
F(i-1,j) - d \\
F(i,j-1) - d
\end{cases}
$$

變量定義：$F(i,j)$ 是前綴 $a_1..a_i$ 與 $b_1..b_j$ 的最佳分數；
$s(a_i,b_j)$ 是配對或錯配分數；$d$ 是線性空位罰分。
Smith-Waterman 把右邊再與 0 取 max，並由全矩陣最高分回溯至 0。
手算例子：match = +2、gap = −2，`ACGT` 對 `AGT` 的最佳全局比對
是 `ACGT / A-GT`，分數 $2 - 2 + 2 + 2 = 4$；
若 gap 改為 −5，該比對只得 1 分，算法可能改選錯配路徑。

Variable definitions: $F(i,j)$ is the optimal score for the prefixes $a_1..a_i$ and $b_1..b_j$; $s(a_i,b_j)$ is the match or mismatch score; $d$ is the linear gap penalty. Smith-Waterman additionally takes the maximum of the right-hand side with 0 and traces back from the highest score in the whole matrix to 0. Hand-worked example: with match = +2 and gap = −2, the optimal global alignment of `ACGT` against `AGT` is `ACGT / A-GT`, with score $2 - 2 + 2 + 2 = 4$; if the gap is changed to −5, that alignment scores only 1, and the algorithm may instead choose a mismatch path.

```python
def needleman_wunsch(seq1, seq2, match=2, mismatch=-1, gap=-2):
    """Global alignment 全局比對，回傳分數與兩條對齊序列。"""
    m, n = len(seq1), len(seq2)
    score = np.zeros((m + 1, n + 1), dtype=int)
    score[:, 0] = gap * np.arange(m + 1)
    score[0, :] = gap * np.arange(n + 1)
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            s = match if seq1[i - 1] == seq2[j - 1] else mismatch
            score[i, j] = max(score[i - 1, j - 1] + s,
                              score[i - 1, j] + gap,
                              score[i, j - 1] + gap)
    a1, a2, i, j = [], [], m, n
    while i > 0 or j > 0:
        s = match if i and j and seq1[i - 1] == seq2[j - 1] else mismatch
        if i and j and score[i, j] == score[i - 1, j - 1] + s:
            a1.append(seq1[i - 1]); a2.append(seq2[j - 1]); i -= 1; j -= 1
        elif i and score[i, j] == score[i - 1, j] + gap:
            a1.append(seq1[i - 1]); a2.append("-"); i -= 1
        else:
            a1.append("-"); a2.append(seq2[j - 1]); j -= 1
    return score[m, n], "".join(reversed(a1)), "".join(reversed(a2))

def smith_waterman(seq1, seq2, match=2, mismatch=-1, gap=-2):
    """Local alignment 局部比對：負分截斷為 0，由最高分回溯。"""
    m, n = len(seq1), len(seq2)
    H = np.zeros((m + 1, n + 1), dtype=int)
    best, pos = 0, (0, 0)
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            s = match if seq1[i - 1] == seq2[j - 1] else mismatch
            H[i, j] = max(0, H[i - 1, j - 1] + s, H[i - 1, j] + gap, H[i, j - 1] + gap)
            if H[i, j] > best:
                best, pos = H[i, j], (i, j)
    a1, a2 = [], []
    i, j = pos
    while i > 0 and j > 0 and H[i, j] > 0:
        s = match if seq1[i - 1] == seq2[j - 1] else mismatch
        if H[i, j] == H[i - 1, j - 1] + s:
            a1.append(seq1[i - 1]); a2.append(seq2[j - 1]); i -= 1; j -= 1
        elif H[i, j] == H[i - 1, j] + gap:
            a1.append(seq1[i - 1]); a2.append("-"); i -= 1
        else:
            a1.append("-"); a2.append(seq2[j - 1]); j -= 1
    return best, "".join(reversed(a1)), "".join(reversed(a2))

print(needleman_wunsch("ACGT", "AGT"))          # 預期 (4, 'ACGT', 'A-GT')
print(smith_waterman("ATCGATCG", "GATCGATC"))   # 找共同子串 ATCGATC
```

真實案例：臨床微生物實驗室把未知分離株的 16S rRNA 序列與資料庫比對，
局部比對容忍兩端引物區差異，只用保守加可變區判定物種；
若用全局比對，末端低質鹼基會拖低整體分數。E-value 則回答
「這命中是否只是資料庫太大撞出來的」：

Real case: a clinical microbiology laboratory aligns the 16S rRNA sequence of an unknown isolate against a database; local alignment tolerates differences in the primer regions at both ends and uses only the conserved plus variable regions to determine the species, whereas global alignment would let low-quality terminal bases drag down the overall score. The E-value answers 'is this hit merely a chance collision because the database is too large':

$$
E = K \, m \, n \, e^{-\lambda S}
$$

$m$ 為查詢長度、$n$ 為資料庫總長度、$S$ 為原始分數，
$K$ 與 $\lambda$ 由打分矩陣與背景鹼基組成決定。
代入 $K = 0.1$、$m = 100$、$n = 10^6$、$\lambda = 0.3$：
$S = 50$ 時 $E \approx 3.06$，即隨機也會出現約 3 個；
$S = 80$ 時 $E \approx 3.8 \times 10^{-4}$，才值得報告。

$m$ is the query length, $n$ is the total database length, $S$ is the raw score, and $K$ and $\lambda$ are determined by the scoring matrix and background base composition. Substituting $K = 0.1$, $m = 100$, $n = 10^6$, and $\lambda = 0.3$: at $S = 50$, $E \approx 3.06$, meaning about 3 would occur by chance; at $S = 80$, $E \approx 3.8 \times 10^{-4}$, which is worth reporting.

```mermaid
sequenceDiagram
  participant Q as Query 查詢
  participant DB as Database 資料庫
  participant SW as Smith Waterman
  Q->>DB: 種子詞搜尋 seed hits
  DB-->>SW: 候選序列清單
  SW->>SW: 局部比對與回溯
  SW-->>Q: 分數與 E value
  Q->>Q: 以門檻篩選命中
```

## Deep Dive 2 — RNA-seq 表達定量與差異分析 Expression and Differential Expression

原始 counts 受兩個乘性因素污染：基因越長，同一豐度產生的片段越多；
測序越深，所有基因 counts 一起上升。TPM 先除長度得 RPK，
再縮放令總和為一百萬；FPKM 則同時除長度與總 reads。
兩者都是描述性正規化，不處理生物重複的離散度。

Raw counts are contaminated by two multiplicative factors: the longer a gene is, the more fragments the same abundance produces; and the deeper the sequencing, the more all gene counts rise together. TPM first divides by length to obtain RPK and then scales so the sum is one million; FPKM divides by both length and total reads. Both are descriptive normalisations and do not handle the dispersion of biological replicates.

$$
\mathrm{TPM}_i = \frac{R_i / L_i}{\sum_j R_j / L_j} \times 10^6,
\qquad
\mathrm{FPKM}_i = \frac{10^9 \, R_i}{N \, L_i}
$$

$R_i$ 為基因 $i$ 的片段數、$L_i$ 為有效長度（bp）、$N$ 為總片段數。
手算：基因甲 $R = 1000$、$L = 1000$，基因乙 $R = 500$、$L = 2000$，
RPK 分別為 1 與 0.25，TPM 為 800,000 與 200,000——
甲的轉錄本豐度是乙的四倍，儘管 counts 只差兩倍。
FPKM 手算：$R = 1000$、$L = 2000$、$N = 2 \times 10^7$，
得 $10^9 \times 1000 / (2 \times 10^7 \times 2000) = 25$。

$R_i$ is the number of fragments for gene $i$, $L_i$ is the effective length (bp), and $N$ is the total number of fragments. Hand calculation: gene A has $R = 1000$, $L = 1000$, and gene B has $R = 500$, $L = 2000$, so their RPK values are 1 and 0.25 respectively and their TPM values are 800,000 and 200,000 — the transcript abundance of A is four times that of B, even though the counts differ only twofold. FPKM hand calculation: $R = 1000$, $L = 2000$, $N = 2 \times 10^7$ gives $10^9 \times 1000 / (2 \times 10^7 \times 2000) = 25$.

差異檢驗改用負二項模型：方差 $\mathrm{Var} = \mu + \alpha \mu^2$，
$\alpha$ 為離散度。Love 2014 的 DESeq2 跨基因借用資訊估計 $\alpha$，
並以 Benjamini 1995 的 BH 程序校正 p 值。教學版程式碼保留
t-test 作對照，但正式分析應使用 DESeq2 或 edgeR（Robinson 2010）。

Differential testing instead uses a negative binomial model: variance $\mathrm{Var} = \mu + \alpha \mu^2$, where $\alpha$ is the dispersion. DESeq2 of Love (2014) borrows information across genes to estimate $\alpha$ and corrects p values with the BH procedure of Benjamini (1995). The teaching code retains a t-test for comparison, but formal analysis should use DESeq2 or edgeR (Robinson (2010)).

```python
def calculate_tpm(counts, lengths):
    """counts 與 lengths 必須是等長的一維陣列。"""
    counts = np.asarray(counts, dtype=float)
    lengths = np.asarray(lengths, dtype=float)
    rpk = counts / lengths
    return rpk / rpk.sum() * 1e6

def calculate_fpkm(counts, lengths, total_reads):
    counts = np.asarray(counts, dtype=float)
    lengths = np.asarray(lengths, dtype=float)
    return 1e9 * counts / (total_reads * lengths)

print(calculate_tpm([1000, 500], [1000, 2000]))      # [800000. 200000.]
print(calculate_fpkm([1000], [2000], 20_000_000))   # [25.]

genes = ["GAPDH", "ACTB", "BRCA1", "TP53", "EGFR", "VEGFA",
         "IL6", "TNF", "IFNG", "IL10", "CDK4", "MYC"]
base = np.array([1000, 1000, 200, 200, 200, 400, 400, 400, 300, 300, 300, 300])
fold = np.array([1, 1, 3, 3, 3, 0.25, 0.25, 0.25, 1, 1, 1, 1], dtype=float)
# 負二項模擬：以 Gamma-Poisson 混合產生過度離散 counts
def nb_counts(mu, alpha=0.1, size=3):
    lam = rng.gamma(shape=1 / alpha, scale=alpha * mu, size=size)
    return rng.poisson(lam)

rows = []
for g, mu, f in zip(genes, base, fold):
    ctrl = nb_counts(mu)
    treat = nb_counts(mu * f)
    log2fc = np.log2((treat.mean() + 0.5) / (ctrl.mean() + 0.5))
    p = stats.ttest_ind(treat, ctrl, equal_var=False).pvalue
    rows.append({"gene": g, "log2FC": log2fc, "p_value": p})
de = pd.DataFrame(rows)
de["p_adj"] = stats.false_discovery_control(de["p_value"])  # BH 校正
de["DE"] = (de["p_adj"] < 0.05) & (de["log2FC"].abs() > 1)
print(de.sort_values("p_value").to_string(index=False))

fig, ax = plt.subplots(figsize=(7, 5))
ax.scatter(de["log2FC"], -np.log10(de["p_value"]),
           c=np.where(de["DE"], "red", "gray"))
ax.axhline(-np.log10(0.05), ls="--"); ax.axvline(-1, ls="--"); ax.axvline(1, ls="--")
ax.set_xlabel("log2 fold change"); ax.set_ylabel("-log10 p value")
ax.set_title("Volcano plot 火山圖")
fig.tight_layout(); fig.savefig("W22_rnaseq_de.png", dpi=150)
```

真實案例：腫瘤與癌旁組織 RNA-seq 中，VEGFA 上調提示血管生成，
但若腫瘤樣本測序深度是癌旁的兩倍，未正規化的 counts 會令
所有基因看似上調一倍；size factor 正是為消除這種全域假象。
火山圖 volcano plot 同時呈現效應大小與證據強度，
右上角才是「又大又可信」的候選基因。

Real case: in tumour versus adjacent-tissue RNA-seq, VEGFA up-regulation suggests angiogenesis, but if the tumour samples are sequenced twice as deeply as the adjacent tissue, unnormalised counts make every gene appear twofold up-regulated; the size factor exists precisely to remove this global artefact. A volcano plot displays effect size and strength of evidence simultaneously, and only the upper-right corner contains candidate genes that are 'both large and credible'.

```mermaid
flowchart LR
  A[FASTQ 原始讀段] --> B[QC 與修剪]
  B --> C[比對至基因組]
  C --> D[基因計數矩陣]
  D --> E[Size factor 正規化]
  E --> F[負二項差異檢驗]
  F --> G[BH 校正]
  G --> H[火山圖與候選基因]
```


## Deep Dive 3 — GWAS 模擬與關聯檢驗 Genome-Wide Association Study

GWAS 逐個 SNP 比較病例與對照的等位基因頻率。
基因型編碼 0、1、2 代表風險等位基因拷貝數；
Hardy 1908 與 Weinberg 1908 的平衡定律給出隨機婚配下
基因型頻率 $p^2$、$2pq$、$q^2$，也是基因分型品質檢查的基準：
嚴重偏離平衡往往代表分型錯誤而非生物學發現。

A GWAS compares allele frequencies between cases and controls one SNP at a time. Genotype encoding 0, 1, 2 represents the number of copies of the risk allele; the equilibrium law of Hardy (1908) and Weinberg (1908) gives genotype frequencies $p^2$, $2pq$, $q^2$ under random mating and is also the baseline for genotyping quality control: severe departure from equilibrium usually indicates genotyping error rather than a biological discovery.

$$
\mathrm{OR} = \frac{a \, d}{b \, c}, \qquad
p_{\text{Bonf}} = \frac{0.05}{m}
$$

$a$、$b$ 為病例組風險與非風險等位基因數，$c$、$d$ 為對照組對應數；
$m$ 為檢驗總數。手算：病例 600 對 400、對照 500 對 500，
$\mathrm{OR} = (600 \times 500)/(400 \times 500) = 1.5$，
即每個風險等位基因令疾病優勢上升五成。
$m = 10^6$ 時門檻 $5 \times 10^{-8}$，
$-\log_{10} p = 7.3$，正是 Manhattan 圖的慣例線。

$a$ and $b$ are the numbers of risk and non-risk alleles in cases, $c$ and $d$ are the corresponding numbers in controls, and $m$ is the total number of tests. Hand calculation: cases 600 versus 400 and controls 500 versus 500 give $\mathrm{OR} = (600 \times 500)/(400 \times 500) = 1.5$, meaning each risk allele raises the odds of disease by fifty percent. At $m = 10^6$ the threshold is $5 \times 10^{-8}$ and $-\log_{10} p = 7.3$, exactly the conventional line on a Manhattan plot.

模擬設計要誠實：先按平衡定律抽基因型，再以邏輯模型
由 causal SNP 產生疾病狀態，病例比例由截距控制；
不要先指定病例再硬改基因型，否則效應大小無法解讀。
下例用向量化抽樣取代逐格迴圈，4,000 人乘 1,000 SNP 秒級完成。

Simulation design must be honest: first draw genotypes according to the equilibrium law, then generate disease status from causal SNPs through a logistic model, with case proportion controlled by the intercept; do not first designate cases and then forcibly alter genotypes, otherwise the effect size cannot be interpreted. The example below uses vectorised sampling instead of cell-by-cell loops, completing 4,000 people by 1,000 SNPs in seconds.

```python
def simulate_gwas(n_people=4000, n_snps=1000, n_causal=10, seed=42):
    r = np.random.default_rng(seed)
    maf = r.uniform(0.05, 0.5, n_snps)              # minor allele frequency
    # 基因型 = 兩次 Bernoulli 抽樣之和，自動滿足 Hardy-Weinberg
    geno = (r.random((n_people, n_snps)) < maf).astype(int) \
         + (r.random((n_people, n_snps)) < maf).astype(int)
    causal = r.choice(n_snps, n_causal, replace=False)
    beta = r.uniform(0.3, 0.8, n_causal)            # log odds ratio 每拷貝
    logit = geno[:, causal] @ beta - 2.0            # 截距控制盛行率
    prob = 1 / (1 + np.exp(-logit))
    disease = (r.random(n_people) < prob).astype(int)
    return geno, disease, causal, beta

def gwas_scan(geno, disease):
    """逐 SNP 做等位基因卡方檢驗，回傳 p 值與 OR。"""
    cases, ctrls = disease == 1, disease == 0
    pvals = np.ones(geno.shape[1]); ors = np.ones(geno.shape[1])
    for j in range(geno.shape[1]):
        a = geno[cases, j].sum(); b = 2 * cases.sum() - a
        c = geno[ctrls, j].sum(); d = 2 * ctrls.sum() - c
        table = np.array([[a, b], [c, d]])
        pvals[j] = stats.chi2_contingency(table, correction=False)[1]
        ors[j] = (a * d) / max(b * c, 1)
    return pvals, ors

geno, disease, causal, beta = simulate_gwas()
pvals, ors = gwas_scan(geno, disease)
threshold = 0.05 / len(pvals)
print(f"cases={disease.sum()} controls={(1 - disease).sum()}")
print(f"Bonferroni threshold={threshold:.2e} hits={(pvals < threshold).sum()}")
for idx in np.argsort(pvals)[:10]:
    tag = "CAUSAL" if idx in causal else ""
    print(f"SNP_{idx} p={pvals[idx]:.2e} OR={ors[idx]:.3f} {tag}")

fig, axes = plt.subplots(1, 2, figsize=(14, 5))
colors = ["red" if i in causal else "gray" for i in range(len(pvals))]
axes[0].scatter(range(len(pvals)), -np.log10(pvals), c=colors, s=14)
axes[0].axhline(-np.log10(threshold), ls="--", color="blue")
axes[0].set_xlabel("SNP index"); axes[0].set_ylabel("-log10 p")
axes[0].set_title("Manhattan-like plot")
expected = -np.log10((np.arange(1, len(pvals) + 1)) / (len(pvals) + 1))
axes[1].scatter(expected, -np.log10(np.sort(pvals)), s=14)
axes[1].plot([0, 4], [0, 4], "r--")
axes[1].set_xlabel("Expected -log10 p"); axes[1].set_ylabel("Observed -log10 p")
axes[1].set_title("QQ plot")
fig.tight_layout(); fig.savefig("W22_gwas_results.png", dpi=150)
```

真實案例：Wellcome Trust Case Control Consortium 2007 年的
GWAS 以約 14,000 病例與 3,000 共同對照掃描七種疾病，
確立了 $5 \times 10^{-8}$ 門檻與 QQ plot 檢查人群分層的實務。
注意本模擬沒有連鎖不平衡，相鄰 SNP 彼此獨立，
真實 Manhattan 圖的「塔」形正是 LD 令鄰近 SNP 一起顯著的結果。

Real case: the 2007 GWAS of the Wellcome Trust Case Control Consortium scanned seven diseases with about 14,000 cases and 3,000 shared controls, establishing the $5 \times 10^{-8}$ threshold and the practice of using QQ plots to check population stratification. Note that this simulation has no linkage disequilibrium and neighbouring SNPs are independent of each other; the 'tower' shape in a real Manhattan plot is precisely the result of LD making nearby SNPs significant together.

```mermaid
graph TD
  A[基因分型陣列] --> B[QC 過濾]
  B --> C[MAF 與缺失率檢查]
  C --> D[Hardy Weinberg 檢查]
  D --> E[逐 SNP 關聯檢驗]
  E --> F[Manhattan 圖]
  E --> G[QQ 圖檢查分層]
  F --> H[候選位點驗證]
  G --> H
```

## Deep Dive 4 — 蛋白質組學定量 Proteomics Quantification：LFQ 對 TMT

質譜 proteomics 定量的是肽段離子強度，再彙總成蛋白質豐度。
LFQ 逐個 run 比較峰強度，TMT 把多樣本標記後混合同一 run，
以報告離子 reporter ions 區分樣本。兩者的誤差結構不同：
LFQ 受 run 間漂移與缺失值困擾，TMT 受共分離干擾壓縮比值。

Mass-spectrometry proteomics quantifies peptide ion intensities and then aggregates them into protein abundances. LFQ compares peak intensities run by run, while TMT labels multiple samples and mixes them in the same run, distinguishing samples by reporter ions. Their error structures differ: LFQ suffers from between-run drift and missing values, while TMT suffers from co-isolation interference compressing ratios.

$$
R_{\text{obs}} = \frac{R_{\text{true}} + f}{1 + f}
$$

$R_{\text{true}}$ 為真實倍數變化，$f$ 為干擾離子相對強度
（假設干擾在兩組相等）。手算：真實變化 4 倍、$f = 0.5$，
觀測值 $(4 + 0.5)/(1 + 0.5) = 3.0$ 倍；
$f = 1$ 時只剩 2.5 倍。干擾永遠把比值拉向 1，
這就是 ratio compression 的方向性，而非隨機噪聲。
Cox 2014 的 MaxQuant 以 LFQ 算法校正 run 間系統漂移，
令無標記定量在大隊列中可行。

$R_{\text{true}}$ is the true fold change and $f$ is the relative intensity of interfering ions (assuming interference is equal in the two groups). Hand calculation: with a true change of 4-fold and $f = 0.5$, the observed value is $(4 + 0.5)/(1 + 0.5) = 3.0$-fold; at $f = 1$ only 2.5-fold remains. Interference always pulls the ratio toward 1; this is the directionality of ratio compression, not random noise. MaxQuant of Cox (2014) corrects systematic between-run drift with the LFQ algorithm, making label-free quantification feasible in large cohorts.

```python
def simulate_proteomics(n_proteins=500, n_per_group=4, seed=42):
    r = np.random.default_rng(seed)
    base = r.lognormal(mean=15, sigma=2, size=n_proteins)
    true_fc = r.choice([0.5, 1.0, 1.0, 1.0, 2.0, 4.0], size=n_proteins)
    ctrl = base * r.lognormal(0, 0.1, size=(n_per_group, n_proteins))
    treat = base * true_fc * r.lognormal(0, 0.1, size=(n_per_group, n_proteins))
    return true_fc, ctrl, treat

def lfq_ratios(ctrl, treat):
    """中位數正規化後取組均值比。"""
    def norm(x):
        return x / np.median(x, axis=1, keepdims=True)
    return norm(treat).mean(axis=0) / norm(ctrl).mean(axis=0)

def tmt_ratios(ctrl, treat, interference=0.5):
    """加入等量干擾離子，示範比值壓縮。"""
    background = interference * ctrl.mean(axis=0)
    return (treat.mean(axis=0) + background) / (ctrl.mean(axis=0) + background)

true_fc, ctrl, treat = simulate_proteomics()
lfq = lfq_ratios(ctrl, treat)
tmt = tmt_ratios(ctrl, treat)
for name, est in [("LFQ", lfq), ("TMT", tmt)]:
    err = np.median(np.abs(np.log2(est) - np.log2(true_fc)))
    print(f"{name}: median |log2 error| = {err:.3f}")
up = true_fc == 4.0
print(f"true 4x proteins: LFQ median={np.median(lfq[up]):.2f} "
      f"TMT median={np.median(tmt[up]):.2f}")

fig, axes = plt.subplots(1, 2, figsize=(14, 5))
axes[0].scatter(np.log2(lfq), np.log2(tmt), s=14, alpha=0.6)
axes[0].plot([-3, 3], [-3, 3], "r--")
axes[0].set_xlabel("log2 ratio LFQ"); axes[0].set_ylabel("log2 ratio TMT")
axes[0].set_title("LFQ vs TMT")
axes[1].hist(np.log2(lfq), bins=40, alpha=0.5, label="LFQ")
axes[1].hist(np.log2(tmt), bins=40, alpha=0.5, label="TMT")
axes[1].axvline(0, ls="--"); axes[1].legend()
axes[1].set_xlabel("log2 ratio"); axes[1].set_title("Ratio distribution")
fig.tight_layout(); fig.savefig("W22_proteomics.png", dpi=150)
```

真實案例：血漿蛋白質組學中高豐度白蛋白佔總蛋白約一半，
低豐度細胞因子常低於偵測限而成為缺失值；
這類缺失與真實豐度相關（MNAR），填零會把「測不到」
誤讀成「不存在」，製造虛假的組間差異。正確做法是報告
每組檢出率，並以左刪失模型或檢出率檢驗輔助。

Real case: in plasma proteomics, high-abundance albumin accounts for about half of total protein, and low-abundance cytokines often fall below the detection limit and become missing values; such missingness is related to true abundance (MNAR), and filling with zero misreads 'not measurable' as 'not present', creating false between-group differences. The correct approach is to report the detection rate in each group and supplement with a left-censored model or a detection-rate test.

```mermaid
stateDiagram-v2
  [*] --> SamplePrep 樣本製備
  SamplePrep --> Digestion 胰酶消化
  Digestion --> LCMS 液相層析質譜
  LCMS --> Identification 肽段鑑定
  Identification --> Quantification 定量
  Quantification --> Normalisation 正規化
  Normalisation --> Statistics 統計檢驗
  Statistics --> [*]
```

## Deep Dive 5 — GO 富集分析 Gene Ontology Enrichment 與超幾何檢驗

差異基因清單本身難以解讀，富集分析把它對照到功能類別：
若入選清單中某通路基因比例遠高於背景，提示該通路被擾動。
Ashburner 2000 的 GO 分三個本體：生物過程、分子功能、細胞組分，
詞彙呈有向無環圖，子詞彙自動繼承父詞彙標註。

A differential gene list is itself hard to interpret; enrichment analysis compares it against functional categories: if genes from a pathway form a much higher proportion of the selected list than of the background, that pathway is suggested to be perturbed. The GO of Ashburner (2000) has three ontologies: biological process, molecular function, and cellular component; the vocabulary forms a directed acyclic graph, and child terms automatically inherit parent-term annotations.

$$
P(X \ge k) = \sum_{i=k}^{\min(n,M)}
\frac{\binom{M}{i}\binom{N-M}{\,n-i\,}}{\binom{N}{n}}
$$

$N$ 為背景基因總數、$M$ 為類別內基因數、$n$ 為入選清單大小、
$k$ 為命中數。手算例子：$N = 500$、$M = 50$、$n = 50$、$k = 10$，
隨機期望命中 $50 \times 50 / 500 = 5$，富集倍數
$(10/50)/(50/500) = 2.0$，超幾何尾部機率 $p \approx 0.018$。
注意 scipy 的參數順序是 `hypergeom.sf(k-1, N, M, n)`，
寫反 $M$ 與 $n$ 是最常見的程式錯誤，雖然兩者在公式中對稱，
但解讀 fold enrichment 時不可混淆。

$N$ is the total number of background genes, $M$ is the number of genes in the category, $n$ is the size of the selected list, and $k$ is the number of hits. Hand-worked example: $N = 500$, $M = 50$, $n = 50$, $k = 10$, the random expected hits are $50 \times 50 / 500 = 5$, the enrichment fold is $(10/50)/(50/500) = 2.0$, and the hypergeometric tail probability is $p \approx 0.018$. Note that scipy's parameter order is `hypergeom.sf(k-1, N, M, n)`; reversing $M$ and $n$ is the most common programming error, and although the two are symmetric in the formula, they must not be confused when interpreting fold enrichment.

```python
def go_enrichment(de_genes, background, go_terms):
    """超幾何富集檢驗，背景必須是實際被檢測的基因。"""
    bg = set(background); de = set(de_genes) & bg
    N, n = len(bg), len(de)
    rows = []
    for term, members in go_terms.items():
        members = set(members) & bg
        M = len(members); k = len(de & members)
        if M == 0 or n == 0:
            continue
        p = stats.hypergeom.sf(k - 1, N, M, n)
        fold = (k / n) / (M / N)
        rows.append({"GO_term": term, "M": M, "k": k,
                     "fold_enrichment": fold, "p_value": p})
    out = pd.DataFrame(rows).sort_values("p_value")
    out["p_adj"] = stats.false_discovery_control(out["p_value"])
    return out

background = [f"Gene_{i}" for i in range(500)]
# 植入信號：免疫類別前 30 個基因中 12 個進入差異清單
immune = [f"Gene_{i}" for i in range(30)]
de_genes = immune[:12] + [f"Gene_{i}" for i in range(100, 138)]
go_terms = {
    "GO:0006955 immune response": immune,
    "GO:0006915 apoptotic process": [f"Gene_{i}" for i in range(50, 90)],
    "GO:0010628 positive regulation of expression":
        [f"Gene_{i}" for i in range(200, 260)],
    "GO:0043066 negative regulation of apoptosis":
        [f"Gene_{i}" for i in range(300, 340)],
}
result = go_enrichment(de_genes, background, go_terms)
print(result.to_string(index=False))

fig, ax = plt.subplots(figsize=(9, 5))
top = result.sort_values("fold_enrichment")
ax.barh(top["GO_term"], top["fold_enrichment"],
        color=["red" if p < 0.05 else "gray" for p in top["p_adj"]])
ax.axvline(1, ls="--", color="black")
ax.set_xlabel("Fold enrichment 富集倍數")
ax.set_title("GO enrichment analysis")
fig.tight_layout(); fig.savefig("W22_go_enrichment.png", dpi=150)
```

真實案例：病毒感染的轉錄組常在干擾素信號通路出現強富集，
但若背景誤用全基因組約兩萬個基因，而實驗只檢測到一萬個
有表達基因，未表達基因永遠不可能入選，會令所有類別
看似被「稀釋」或「富集」，結論完全由背景選擇操縱。
進階方法如 GSEA（Subramanian 2005）改用全基因排序，
避免任意的差異門檻切點。

Real case: transcriptomes from viral infection often show strong enrichment in interferon signalling pathways, but if the background mistakenly uses the whole genome of about twenty thousand genes while the experiment measured only ten thousand expressed genes, unexpressed genes can never be selected, making every category appear 'diluted' or 'enriched' and letting the background choice completely manipulate the conclusion. Advanced methods such as GSEA (Subramanian (2005)) instead use the ranking of all genes, avoiding an arbitrary differential-expression threshold cut-point.

```mermaid
classDiagram
  class GeneList {
    background N
    selected n
  }
  class GOTerm {
    term id
    members M
    hits k
  }
  class EnrichmentResult {
    fold enrichment
    p value
    adjusted p
  }
  GeneList --> GOTerm : overlap
  GOTerm --> EnrichmentResult : hypergeometric test
```

---


## 深度問題詳解 Worked Solutions

### 詳解 1：截斷為 0 為何造就局部比對

全局比對的初始行列被空位罰分拖成負數，強迫比對覆蓋兩條全長。
局部比對把每個格子與 0 取 max，等於允許在任何位置以零成本
重新開始；回溯由全域最高分出發，走到 0 即停止，
兩端不相似的尾巴永遠不進入比對。例子：`X-X-X-ATCG` 對 `ATCGYYY`
（X、Y 為不匹配符號），全局比對被迫處理六個錯配或空位，
局部比對直接截取 `ATCG`，match = +2 時得 8 分。
這正是 Smith 1981 只改一行遞推式的全部巧思：
負分代表「這段對齊不值得延續」，截斷即放棄並重來。

The initial row and column of global alignment are dragged negative by gap penalties, forcing the alignment to cover the full length of both sequences. Local alignment takes the maximum of each cell with 0, equivalent to allowing a restart at any position at zero cost; traceback starts from the global maximum score and stops when it reaches 0, so dissimilar tails at both ends never enter the alignment. Example: `X-X-X-ATCG` against `ATCGYYY` (X and Y are non-matching symbols); global alignment is forced to handle six mismatches or gaps, whereas local alignment directly extracts `ATCG`, scoring 8 with match = +2. This is the whole ingenuity of Smith (1981) changing only one line of the recurrence: a negative score means 'this alignment segment is not worth continuing', and truncation means abandoning it and starting again.

### 詳解 2：E-value 隨資料庫大小線性膨脹

$E = K m n e^{-\lambda S}$ 中 $n$ 是資料庫總長度，
搜尋空間越大，隨機撞出高分的機會越多。
同一命中 $S = 50$、$m = 100$、$\lambda = 0.3$、$K = 0.1$：
資料庫 $n = 10^5$ 時 $E \approx 0.31$，勉強可信；
$n = 10^7$ 時 $E \approx 30.6$，完全可能是噪聲。
所以報告 BLAST 結果必須同時寫資料庫版本與大小，
只寫 bit score 而不寫 E-value 無法判斷顯著性。
Altschul 1990 的貢獻正是把這條極值分佈公式工程化。

In $E = K m n e^{-\lambda S}$, $n$ is the total database length; the larger the search space, the more chances there are to collide randomly with a high score. For the same hit with $S = 50$, $m = 100$, $\lambda = 0.3$, $K = 0.1$: at database $n = 10^5$, $E \approx 0.31$, barely credible; at $n = 10^7$, $E \approx 30.6$, entirely possibly noise. Reporting BLAST results must therefore state the database version and size at the same time; writing only the bit score without the E-value makes significance impossible to judge. The contribution of Altschul (1990) was precisely to engineer this extreme-value distribution formula.

### 詳解 3：TPM 的組成性陷阱

TPM 總和固定一百萬，屬組成數據 compositional data：
一個基因暴漲必然壓低其他所有基因的 TPM，即使它們絕對豐度不變。
例子：三基因 RPK 為 1、1、1，TPM 各約 333,333；
甲基因表達升十倍至 RPK 10，總和變 12，
乙、丙 TPM 跌至約 83,333，看似下調四倍，實為假象。
DESeq2 的 median-of-ratios size factor 假設大多數基因不變，
對這種單一基因主導的組成偏移穩健得多。
結論：TPM 適合描述相對豐度，差異檢驗要用原始 counts 加 size factor。

TPM sums to a fixed one million and is compositional data: a surge in one gene necessarily depresses the TPM of every other gene, even if their absolute abundances are unchanged. Example: three genes with RPK 1, 1, 1 have TPM of about 333,333 each; if gene A rises tenfold to RPK 10, the total becomes 12 and the TPM of B and C falls to about 83,333, apparently down-regulated fourfold but in fact an artefact. The median-of-ratios size factor of DESeq2 assumes most genes are unchanged and is far more robust to this single-gene-dominated compositional shift. Conclusion: TPM suits describing relative abundance, while differential testing should use raw counts plus a size factor.

### 詳解 4：相同 log2FC，不同證據強度

2 升到 8 與 2,000 升到 8,000 的 log2FC 都是 2，
但 Poisson 抽樣噪聲的相對大小為 $1/\sqrt{\mu}$：
$\mu = 2$ 時變異係數約 71%，$\mu = 2000$ 時只有約 2.2%。
再加上生物離散度 $\alpha = 0.1$，
低表達基因的組間差異很容易被重複間波動淹沒。
DESeq2 因此對低 counts 基因做 log2FC 收縮 shrinkage，
火山圖上低表達基因即使 log2FC 很大，p 值也通常不顯著。
判讀原則：效應大小與證據強度是兩個軸，缺一不可。

Rising from 2 to 8 and from 2,000 to 8,000 both have log2FC of 2, but the relative size of Poisson sampling noise is $1/\sqrt{\mu}$: at $\mu = 2$ the coefficient of variation is about 71%, while at $\mu = 2000$ it is only about 2.2%. Adding biological dispersion $\alpha = 0.1$, between-group differences for low-expression genes are easily drowned by replicate-to-replicate fluctuation. DESeq2 therefore applies log2FC shrinkage to low-count genes, and on a volcano plot low-expression genes usually have non-significant p values even when log2FC is large. Interpretation principle: effect size and strength of evidence are two axes, and neither can be omitted.

### 詳解 5：QQ plot 抬升的兩種解釋

QQ plot 早期（左下）就整體偏離對角線，代表大量 SNP 的 p 值
系統性偏小，常見原因是人群分層 population stratification：
病例與對照的祖源比例不同，祖源標記 SNP 全部假陽性。
只有尾部（右上）少數點衝出對角線，才是真實關聯信號的典型形狀。
定量工具是 genomic inflation factor $\lambda_{GC}$：
中位數卡方統計量除以零假設期望 0.455，
$\lambda_{GC}$ 明顯大於 1.05 提示混雜未校正，
應加入主成分 principal components 作協變量或用混合模型。

If a QQ plot departs from the diagonal overall early on (lower left), the p values of many SNPs are systematically too small, commonly because of population stratification: cases and controls have different ancestry proportions, so ancestry-marker SNPs are all false positives. Only a few points in the tail (upper right) breaking away from the diagonal is the typical shape of a true association signal. The quantitative tool is the genomic inflation factor $\lambda_{GC}$: the median chi-square statistic divided by its null expectation 0.455; $\lambda_{GC}$ clearly greater than 1.05 suggests uncorrected confounding, and principal components should be added as covariates or a mixed model used.

### 詳解 6：一百萬次檢驗的由來

歐洲人群常見變異的連鎖不平衡區塊使有效獨立檢驗數約為一百萬，
故 $0.05 / 10^6 = 5 \times 10^{-8}$ 成為 GWAS 共識門檻。
若直接對分型陣列的一百萬 SNP 做 Bonferroni，
因 LD 相關而略為保守；若用全基因組測序檢驗一千萬變異，
門檻應再嚴十倍至 $5 \times 10^{-9}$。
不同祖源的 LD 結構不同：非洲人群 LD 區塊較短，
有效檢驗數較多，沿用歐洲門檻會偏寬鬆。
門檻不是自然常數，而是搜尋空間與相關結構的函數。

Linkage-disequilibrium blocks among common variants in European populations make the effective number of independent tests about one million, so $0.05 / 10^6 = 5 \times 10^{-8}$ became the GWAS consensus threshold. Applying Bonferroni directly to the one million SNPs on a genotyping array is slightly conservative because of LD correlation; testing ten million variants with whole-genome sequencing should make the threshold ten times stricter, to $5 \times 10^{-9}$. LD structure differs by ancestry: African populations have shorter LD blocks and more effective tests, so reusing the European threshold would be too lenient. The threshold is not a natural constant but a function of search space and correlation structure.

### 詳解 7：比值壓縮的方向性

TMT 報告離子來自目標肽段加共分離的干擾肽段，
干擾在各通道大致相等，相當於分子分母各加同一常數 $f$：
$R_{\text{obs}} = (R + f)/(1 + f)$。
$R = 4$、$f = 0.5$ 得 3.0；$R = 0.25$、$f = 0.5$ 得 0.5，
兩邊都被拉向 1，log2 尺度上由 ±2 壓縮至約 ±1.58 與 −1。
隨機噪聲會令比值雙向散佈，干擾卻系統性收縮，
所以 TMT 數據的效應量應視為下限，驗證時常用
靶向質譜或免疫印跡重新定量關鍵蛋白。

TMT reporter ions come from the target peptide plus co-isolated interfering peptides, and interference is roughly equal across channels, equivalent to adding the same constant $f$ to numerator and denominator: $R_{\text{obs}} = (R + f)/(1 + f)$. $R = 4$, $f = 0.5$ gives 3.0; $R = 0.25$, $f = 0.5$ gives 0.5; both sides are pulled toward 1, compressed on the log2 scale from ±2 to about ±1.58 and −1. Random noise scatters ratios in both directions, whereas interference systematically shrinks them, so effect sizes in TMT data should be treated as lower bounds, and key proteins are often requantified during validation by targeted mass spectrometry or immunoblotting.

### 詳解 8：背景集合操縱富集結論

超幾何檢驗的 $N$ 必須是「有機會入選」的基因集合。
例子：類別含 50 基因、入選 50 個命中 10 個。
背景 $N = 500$（已檢測基因）時期望命中 5，$p \approx 0.018$；
若把背景灌水至 $N = 20000$ 而類別與命中不變，
期望命中跌至 0.125，10 個命中看似天文數字般顯著，
但那兩萬基因中多數根本未在實驗中檢測到。
反之，背景只取差異分析前的過濾清單才公平。
報告富集結果時必須寫明背景定義，否則 p 值不可比。

The $N$ in the hypergeometric test must be the set of genes that 'had a chance of being selected'. Example: a category contains 50 genes, 50 are selected, and 10 hit. With background $N = 500$ (measured genes), expected hits are 5 and $p \approx 0.018$; if the background is inflated to $N = 20000$ while the category and hits are unchanged, expected hits fall to 0.125 and 10 hits look astronomically significant, but most of those twenty thousand genes were never measured in the experiment. Conversely, only taking the filtered list from before differential analysis as the background is fair. When reporting enrichment results, the background definition must be stated, otherwise p values are not comparable.

### 詳解 9：MNAR 缺失與填零偏倚

蛋白質組學缺失多因豐度低於偵測限，屬 missing not at random。
若處理組某蛋白真實下調至偵測限以下而全缺失，
填零會誇大下調幅度並製造零方差，t-test 給出虛假的極小 p 值；
若兩組都大量缺失，填零又會假裝兩組相等。
合理做法：先報告每組檢出率，缺失率差異本身即是信息；
定量檢驗只用檢出值，或以左刪失模型把缺失視為「低於門檻」
而非「等於零」。RNA-seq 的零 counts 則是真實抽樣零，
與質譜缺失的機制不同，處理不可照搬。

Missingness in proteomics mostly occurs because abundance is below the detection limit and is missing not at random. If a protein in the treatment group truly down-regulates below the detection limit and is entirely missing, filling with zero exaggerates the down-regulation and creates zero variance, so a t-test gives a falsely tiny p value; if both groups have extensive missingness, filling with zero instead pretends the two groups are equal. A reasonable approach: first report the detection rate in each group, since differences in missingness rate are themselves information; quantitative testing should use only detected values, or use a left-censored model treating missingness as 'below threshold' rather than 'equal to zero'. Zero counts in RNA-seq, by contrast, are true sampling zeros, mechanistically different from mass-spectrometry missingness, and their handling must not be copied across.

### 詳解 10：植入信號未達顯著的定量診斷

先算檢出力而非責怪方法。設 causal SNP 的 $\beta = 0.3$
（OR 約 1.35）、MAF = 0.3、病例對照各 2,000：
等位基因頻率差約可由邏輯模型近似，
卡方統計量的非中心參數隨樣本量線性增長，
在 Bonferroni 門檻 $5 \times 10^{-5}$（1,000 次檢驗）下
檢出力可能只有約三成。診斷步驟：檢查植入 $\beta$ 與 MAF、
確認疾病盛行率未被截距壓至極端、比較觀測 OR 與植入值、
再以更大樣本重跑看 p 值是否按預期縮小。
模擬的價值正在於真值已知，能把「方法錯誤」與
「設計檢出力不足」分開，這是真實數據做不到的。

Calculate power first rather than blaming the method. Suppose a causal SNP has $\beta = 0.3$ (OR about 1.35), MAF = 0.3, and 2,000 cases and 2,000 controls: the allele-frequency difference can be approximated from the logistic model, the non-centrality parameter of the chi-square statistic grows linearly with sample size, and at the Bonferroni threshold $5 \times 10^{-5}$ (1,000 tests) power may be only about thirty percent. Diagnostic steps: check the planted $\beta$ and MAF, confirm disease prevalence has not been pushed to an extreme by the intercept, compare the observed OR with the planted value, then rerun with a larger sample to see whether the p value shrinks as expected. The value of simulation is precisely that the truth is known, allowing 'method error' to be separated from 'insufficient design power', which real data cannot do.

---

## 實驗報告清單 Lab Report Checklist

| Task | Description | Deliverable |
|---|---|---|
| ☐ Ex 1 | Needleman-Wunsch、Smith-Waterman、E-value 手算核對 | Console output 與比對圖 |
| ☐ Ex 2 | TPM、FPKM、差異表達與 BH 校正 | `W22_rnaseq_de.png` 火山圖 |
| ☐ Ex 3 | GWAS 模擬、OR、Bonferroni、Manhattan 與 QQ 圖 | `W22_gwas_results.png` |
| ☐ Ex 4 | LFQ 對 TMT、ratio compression 定量 | `W22_proteomics.png` |
| ☐ Ex 5 | GO 超幾何富集與背景集合說明 | `W22_go_enrichment.png` |

報告要求：每節寫明隨機種子、參數選擇理由與一個手算核對值；
圖表標題須含樣本量與校正方法；結論區分「模擬植入的真值」
與「方法推斷的結果」，不得把教學模擬寫成生物學發現。

Report requirements: each section must state the random seed, the rationale for parameter choices, and one hand-calculated check value; figure titles must include sample size and correction method; conclusions must distinguish 'truth planted in the simulation' from 'results inferred by the method', and teaching simulations must not be written up as biological discoveries.

## 延伸挑戰 Extension Challenge

設計一條完整的真實 RNA-seq 分析流程：從 GEO 下載公開數據集，
依序完成 QC、接頭修剪、基因組比對、基因計數、DESeq2 差異分析
與 GO 富集，並在每一步記錄輸入輸出檔案大小與過濾掉的比例。
進階要求：故意把背景集合換成全基因組重跑富集，
量化 p 值被操縱的程度，並在報告中解釋哪個版本可信及原因。
另一進階選項是把 GWAS 模擬加入人群分層，
觀察 $\lambda_{GC}$ 抬升，再以主成分校正將其拉回 1 附近。

Design a complete real RNA-seq analysis workflow: download a public dataset from GEO, then sequentially complete QC, adapter trimming, genome alignment, gene counting, DESeq2 differential analysis, and GO enrichment, recording at each step the input and output file sizes and the proportion filtered out. Advanced requirement: deliberately replace the background set with the whole genome and rerun enrichment, quantify the extent to which p values are manipulated, and explain in the report which version is credible and why. Another advanced option is to add population stratification to the GWAS simulation, observe the elevation of $\lambda_{GC}$, and then use principal-component correction to pull it back near 1.
