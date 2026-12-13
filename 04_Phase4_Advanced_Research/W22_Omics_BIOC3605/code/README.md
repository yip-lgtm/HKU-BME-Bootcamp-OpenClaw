# Week 22 Code Lab — Omics: Genomics and Proteomics (BIOC3605)

## 生物信息學計算實驗 Bioinformatics Computational Lab

> **Dependencies**: `numpy`, `scipy`, `pandas`, `matplotlib`（Biopython 為選用）
> **Estimated time**: 4–5 hours
> **Learning goal**: Sequence alignment 序列比對、RNA-seq analysis、GWAS simulation、proteomics 蛋白質組學、GO enrichment 功能富集

本實驗不是背誦軟件按鈕，而是親手重建組學分析的五個統計核心：動態規劃比對、
計數正規化、全基因組關聯、多重檢驗校正，以及超幾何富集。每一節先講生物學問題，
再給可執行外觀的 Python 程式碼，最後用手算例子核對輸出。所有模擬數據都明確標示為
教學模擬，不能當作臨床證據；真實研究還需要批次效應、樣本混雜、祖源結構與獨立驗證。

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

### 模型 2：分數必須換算成驚訝程度 — Karlin 1990 與 Altschul 1990

原始 alignment score 隨序列長度與資料庫大小膨脹，不能直接跨搜尋比較。
Karlin 1990 的極值分佈理論與 Altschul 1990 的 BLAST 把分數換成 E-value：
在同樣大小的隨機資料庫中，預期有多少命中能達到這個分數。
機制是種子延伸 seed-and-extend 先找短的完全匹配詞，再向兩端延伸，
避免對整個資料庫做完整 Smith-Waterman。BME 應用是新病原序列鑑定與
抗生素抗藥基因搜尋。具體數字：查詢 100 aa、資料庫 $10^6$ aa、
$\lambda = 0.3$、$K = 0.1$ 時，50 分的 E 值約 3.06（不顯著），
80 分則約 $3.8 \times 10^{-4}$（值得追蹤）。

### 模型 3：計數不是表達量，先除長度與深度 — Anders 2010 與 Love 2014

RNA-seq 的 raw counts 同時受基因長度、測序深度與樣本組成影響。
Anders 2010 的 HTSeq 計數與 Love 2014 的 DESeq2 建立了現代流程：
先數 reads，再以 size factor 校正深度，最後用負二項模型檢驗差異。
機制關鍵是離散度 dispersion：生物重複的方差遠大於 Poisson 假設，
忽略它會製造大量假陽性。BME 應用包括腫瘤轉錄組分型與藥物反應標誌物。
具體數字：均值 $\mu = 20$、離散度 $\alpha = 0.1$ 時方差為
$20 + 0.1 \times 400 = 60$，是 Poisson 方差 20 的三倍。

### 模型 4：全基因組掃描先付多重檢驗稅 — Benjamini 1995

GWAS 一次檢驗一百萬個 SNP，即使全部無效應，$p < 0.05$ 也會出現約
五萬個假陽性。Benjamini 1995 的 FDR 程序與更保守的 Bonferroni 校正，
都是在為「搜尋空間大小」付稅。機制上，Bonferroni 控制至少犯一次錯的
機率，FDR 控制宣佈清單中錯誤所佔比例。BME 應用是疾病易感位點發現與
多基因風險評分 polygenic risk score 的變異篩選。具體數字：
$10^6$ 次檢驗的 Bonferroni 門檻為 $5 \times 10^{-8}$，
即 Manhattan 圖上 $-\log_{10} p = 7.3$ 的慣例紅線。

### 模型 5：功能解讀是抽樣問題 — Ashburner 2000

Ashburner 2000 建立的 Gene Ontology 把基因標註到標準詞彙後，
「這批差異基因是否集中在某通路」就變成超幾何抽樣問題：
從背景基因池無放回抽出入選清單，某類別出現的次數是否多於隨機。
機制上，背景集合 background set 的選擇決定結論，必須是實際被檢測
且有機會入選的基因，而非全基因組。BME 應用是把數百個差異基因
收斂成可驗證的機制假說。具體數字：背景 500 基因、類別含 50 基因、
入選 50 基因中命中 10 個，期望只有 5 個，富集倍數 2.0，
超幾何 $p \approx 0.018$。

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

### 分歧 2：Bonferroni 還是 FDR 作 GWAS 與組學門檻？

保守派主張 Bonferroni：GWAS 宣稱一個位點會觸發昂貴的功能驗證，
控制 family-wise error 能保證清單幾乎無假陽性，
$5 \times 10^{-8}$ 已成領域共識。探索派主張 FDR：
Bonferroni 假設檢驗獨立，但連鎖不平衡令相鄰 SNP 高度相關，
實際獨立檢驗數較少，過嚴門檻會漏掉真實小效應位點；
容忍 5% 錯誤比例換取更高檢出力更划算。
含意：確認性宣稱用 Bonferroni，假說生成與通路分析用 FDR，
並在方法中寫明選擇理由。

### 分歧 3：無標記 LFQ 還是 TMT 多重定量作蛋白質組學？

LFQ 支持者指出無標記流程簡單、無標籤成本、動態範圍較寬，
且近年儀器與 MaxQuant 類算法（Cox 2014）令 run 間重現性大增。
TMT 支持者反駁：同一個 run 同時測 8–18 個樣本，
消除了 run 間缺失值 missing values 的主要來源，批次一致性更佳；
代價是共分離干擾造成 ratio compression，真實 4 倍變化可能只測到 3 倍。
含意：樣本多且重視完整矩陣選 TMT，重視絕對倍數與大隊列成本選 LFQ，
且兩者都不應把缺失值直接當作零。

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
2. 同一 alignment score 為何在小資料庫顯著、在大資料庫不顯著？
3. TPM 總和恆為一百萬，為何仍不能直接拿來做差異表達檢驗？
4. 一個基因 counts 由 2 升到 8 與由 2,000 升到 8,000，log2FC 相同，
   為何證據強度完全不同？
5. GWAS 的 QQ plot 整體抬升代表多基因信號，還是人群分層混雜？如何分辨？
6. Bonferroni 門檻 $5 \times 10^{-8}$ 的「一百萬次檢驗」從何而來，
   連鎖不平衡如何影響它？
7. TMT 的 ratio compression 為何總是把倍數變化拉向 1，而非隨機放大縮小？
8. GO 富集把背景由「已檢測基因」換成「全基因組」，p 值會如何被操縱？
9. 蛋白質組學的缺失值多數不是隨機缺失 MNAR，直接填零會造成甚麼偏倚？
10. 模擬數據中你親手植入的 causal SNP 若未達顯著，是方法失敗、
    檢出力不足，還是效應被模型設定稀釋？如何定量判斷？

---

## Deep Dive 1 — 序列比對 Sequence Alignment：Needleman-Wunsch 與 Smith-Waterman

全局比對回答「兩條完整序列有多相似」，局部比對回答「哪一段最相似」。
遞推式只差一行：局部比對多一個與 0 取最大值，令任何格子都可以
重新開始一段新比對，也可以在最高分處結束。回溯 traceback 則由
終點沿著「哪個前驅格子能解釋目前分數」倒行。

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

$$
E = K \, m \, n \, e^{-\lambda S}
$$

$m$ 為查詢長度、$n$ 為資料庫總長度、$S$ 為原始分數，
$K$ 與 $\lambda$ 由打分矩陣與背景鹼基組成決定。
代入 $K = 0.1$、$m = 100$、$n = 10^6$、$\lambda = 0.3$：
$S = 50$ 時 $E \approx 3.06$，即隨機也會出現約 3 個；
$S = 80$ 時 $E \approx 3.8 \times 10^{-4}$，才值得報告。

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

差異檢驗改用負二項模型：方差 $\mathrm{Var} = \mu + \alpha \mu^2$，
$\alpha$ 為離散度。Love 2014 的 DESeq2 跨基因借用資訊估計 $\alpha$，
並以 Benjamini 1995 的 BH 程序校正 p 值。教學版程式碼保留
t-test 作對照，但正式分析應使用 DESeq2 或 edgeR（Robinson 2010）。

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

模擬設計要誠實：先按平衡定律抽基因型，再以邏輯模型
由 causal SNP 產生疾病狀態，病例比例由截距控制；
不要先指定病例再硬改基因型，否則效應大小無法解讀。
下例用向量化抽樣取代逐格迴圈，4,000 人乘 1,000 SNP 秒級完成。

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
兩端不相似的尾巴永遠不進入比對。例子：`XXXATCG` 對 `ATCGYYY`
（X、Y 為不匹配符號），全局比對被迫處理六個錯配或空位，
局部比對直接截取 `ATCG`，match = +2 時得 8 分。
這正是 Smith 1981 只改一行遞推式的全部巧思：
負分代表「這段對齊不值得延續」，截斷即放棄並重來。

### 詳解 2：E-value 隨資料庫大小線性膨脹

$E = K m n e^{-\lambda S}$ 中 $n$ 是資料庫總長度，
搜尋空間越大，隨機撞出高分的機會越多。
同一命中 $S = 50$、$m = 100$、$\lambda = 0.3$、$K = 0.1$：
資料庫 $n = 10^5$ 時 $E \approx 0.31$，勉強可信；
$n = 10^7$ 時 $E \approx 30.6$，完全可能是噪聲。
所以報告 BLAST 結果必須同時寫資料庫版本與大小，
只寫 bit score 而不寫 E-value 無法判斷顯著性。
Altschul 1990 的貢獻正是把這條極值分佈公式工程化。

### 詳解 3：TPM 的組成性陷阱

TPM 總和固定一百萬，屬組成數據 compositional data：
一個基因暴漲必然壓低其他所有基因的 TPM，即使它們絕對豐度不變。
例子：三基因 RPK 為 1、1、1，TPM 各約 333,333；
甲基因表達升十倍至 RPK 10，總和變 12，
乙、丙 TPM 跌至約 83,333，看似下調四倍，實為假象。
DESeq2 的 median-of-ratios size factor 假設大多數基因不變，
對這種單一基因主導的組成偏移穩健得多。
結論：TPM 適合描述相對豐度，差異檢驗要用原始 counts 加 size factor。

### 詳解 4：相同 log2FC，不同證據強度

2 升到 8 與 2,000 升到 8,000 的 log2FC 都是 2，
但 Poisson 抽樣噪聲的相對大小為 $1/\sqrt{\mu}$：
$\mu = 2$ 時變異係數約 71%，$\mu = 2000$ 時只有約 2.2%。
再加上生物離散度 $\alpha = 0.1$，
低表達基因的組間差異很容易被重複間波動淹沒。
DESeq2 因此對低 counts 基因做 log2FC 收縮 shrinkage，
火山圖上低表達基因即使 log2FC 很大，p 值也通常不顯著。
判讀原則：效應大小與證據強度是兩個軸，缺一不可。

### 詳解 5：QQ plot 抬升的兩種解釋

QQ plot 早期（左下）就整體偏離對角線，代表大量 SNP 的 p 值
系統性偏小，常見原因是人群分層 population stratification：
病例與對照的祖源比例不同，祖源標記 SNP 全部假陽性。
只有尾部（右上）少數點衝出對角線，才是真實關聯信號的典型形狀。
定量工具是 genomic inflation factor $\lambda_{GC}$：
中位數卡方統計量除以零假設期望 0.455，
$\lambda_{GC}$ 明顯大於 1.05 提示混雜未校正，
應加入主成分 principal components 作協變量或用混合模型。

### 詳解 6：一百萬次檢驗的由來

歐洲人群常見變異的連鎖不平衡區塊使有效獨立檢驗數約為一百萬，
故 $0.05 / 10^6 = 5 \times 10^{-8}$ 成為 GWAS 共識門檻。
若直接對分型陣列的一百萬 SNP 做 Bonferroni，
因 LD 相關而略為保守；若用全基因組測序檢驗一千萬變異，
門檻應再嚴十倍至 $5 \times 10^{-9}$。
不同祖源的 LD 結構不同：非洲人群 LD 區塊較短，
有效檢驗數較多，沿用歐洲門檻會偏寬鬆。
門檻不是自然常數，而是搜尋空間與相關結構的函數。

### 詳解 7：比值壓縮的方向性

TMT 報告離子來自目標肽段加共分離的干擾肽段，
干擾在各通道大致相等，相當於分子分母各加同一常數 $f$：
$R_{\text{obs}} = (R + f)/(1 + f)$。
$R = 4$、$f = 0.5$ 得 3.0；$R = 0.25$、$f = 0.5$ 得 0.5，
兩邊都被拉向 1，log2 尺度上由 ±2 壓縮至約 ±1.58 與 −1。
隨機噪聲會令比值雙向散佈，干擾卻系統性收縮，
所以 TMT 數據的效應量應視為下限，驗證時常用
靶向質譜或免疫印跡重新定量關鍵蛋白。

### 詳解 8：背景集合操縱富集結論

超幾何檢驗的 $N$ 必須是「有機會入選」的基因集合。
例子：類別含 50 基因、入選 50 個命中 10 個。
背景 $N = 500$（已檢測基因）時期望命中 5，$p \approx 0.018$；
若把背景灌水至 $N = 20000$ 而類別與命中不變，
期望命中跌至 0.125，10 個命中看似天文數字般顯著，
但那兩萬基因中多數根本未在實驗中檢測到。
反之，背景只取差異分析前的過濾清單才公平。
報告富集結果時必須寫明背景定義，否則 p 值不可比。

### 詳解 9：MNAR 缺失與填零偏倚

蛋白質組學缺失多因豐度低於偵測限，屬 missing not at random。
若處理組某蛋白真實下調至偵測限以下而全缺失，
填零會誇大下調幅度並製造零方差，t-test 給出虛假的極小 p 值；
若兩組都大量缺失，填零又會假裝兩組相等。
合理做法：先報告每組檢出率，缺失率差異本身即是信息；
定量檢驗只用檢出值，或以左刪失模型把缺失視為「低於門檻」
而非「等於零」。RNA-seq 的零 counts 則是真實抽樣零，
與質譜缺失的機制不同，處理不可照搬。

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

## 延伸挑戰 Extension Challenge

設計一條完整的真實 RNA-seq 分析流程：從 GEO 下載公開數據集，
依序完成 QC、接頭修剪、基因組比對、基因計數、DESeq2 差異分析
與 GO 富集，並在每一步記錄輸入輸出檔案大小與過濾掉的比例。
進階要求：故意把背景集合換成全基因組重跑富集，
量化 p 值被操縱的程度，並在報告中解釋哪個版本可信及原因。
另一進階選項是把 GWAS 模擬加入人群分層，
觀察 $\lambda_{GC}$ 抬升，再以主成分校正將其拉回 1 附近。
