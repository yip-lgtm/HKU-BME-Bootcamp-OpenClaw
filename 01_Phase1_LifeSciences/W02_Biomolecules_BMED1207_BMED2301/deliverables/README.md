# Week 2 Deliverables — Biomolecules & Biochemistry（生物分子與生物化學：交付任務總覽）

> 課程定位：BMED1207 / BMED2301，Phase 1 Life Sciences 第 2 週。
> Course positioning: BMED1207 / BMED2301, Week 2 of Phase 1 Life Sciences.
>
> 本文件是交付任務說明（deliverables），不是講義本身：它規定你要交甚麼、
> 用甚麼標準評分、以及每份作業背後必須真正理解的機制。
> This document is a deliverables brief, not the lecture notes themselves: it specifies what you must submit, the standards by which you will be marked, and the mechanisms you must genuinely understand behind each assignment.
>
> 三份交付物分別訓練三種工程師能力：定量計算（problem set）、
> 實驗證據（lab report）、結構—功能—應用論證（essay）。
> The three deliverables each train a different engineering ability: quantitative calculation (problem set), experimental evidence (lab report), and structure–function–application argumentation (essay).

## 本週交付物一覽

| 編號 | 交付物 | 類型 | 截止 | 權重概念 | 核心能力 |
|---|---|---|---|---|---|
| 1 | Enzyme Kinetics Problem Set | 問題集 | Week 2 結束 | 100 分 | Michaelis–Menten、抑制、pI、Tm 計算 |
| 2 | Enzyme Kinetics Lab Report | 實驗報告 | Week 3 結束 | 報告制 | 鹼性磷酸酶動力學實驗與數據分析 |
| 3 | BME Application Essay | 1000 字論文 | 按課程公布 | 論文制 | 結構—功能—工程應用論證 |

三份作業不是三件孤立的事。問題集算出的 $K_m$ 與 $V_{max}$，
正是實驗報告要用真實數據估計的參數；論文討論的酵素工程、
單株抗體、CRISPR-Cas9 或醣工程，則是把同一套「結構決定功能」
邏輯放大到治療與裝置層面。先做計算，再做實驗，最後寫論證，
順序本身就是本週的學習設計。

The three assignments are not three isolated tasks. The $K_m$ and $V_{max}$ calculated in the problem set are precisely the parameters the lab report must estimate from real data; the enzyme engineering, monoclonal antibodies, CRISPR-Cas9 or glycoengineering discussed in the essay scale the same “structure determines function” logic up to the level of therapies and devices. Calculate first, experiment second, and write the argument last — the order itself is this week's learning design.

## 中英對照術語表（Terminology）

| 中文 | English | 一句定義 |
|---|---|---|
| 酵素動力學 | enzyme kinetics | 研究酵素催化速率如何隨受質、抑制劑、溫度改變 |
| 受質 | substrate | 被酵素結合並轉化的分子，記作 S |
| 米氏常數 | Michaelis constant, $K_m$ | 速率達 $V_{max}$ 一半時的受質濃度 |
| 最大速率 | maximum velocity, $V_{max}$ | 受質飽和時所有酵素都被佔據的速率上限 |
| 催化常數 | turnover number, $k_{cat}$ | 每個酵素分子每秒轉化的受質數 |
| 競爭性抑制 | competitive inhibition | 抑制劑與受質爭奪同一活性位 |
| 非競爭性抑制 | non-competitive inhibition | 抑制劑結合別處，降低有效酵素量 |
| 反競爭性抑制 | uncompetitive inhibition | 抑制劑只結合酵素—受質複合物 |
| 抑制常數 | inhibition constant, $K_i$ | 抑制劑解離常數，越小結合越緊 |
| 等電點 | isoelectric point, pI | 蛋白質淨電荷為零時的 pH |
| 疏水性圖譜 | hydrophobicity profile | 沿序列滑動窗口平均疏水性的曲線 |
| 熔解溫度 | melting temperature, $T_m$ | 一半 DNA 雙股解開的溫度 |
| 限制酶 | restriction enzyme | 在特定序列切割 DNA 的核酸內切酶 |
| 鹼性磷酸酶 | alkaline phosphatase, ALP | 移除磷酸基團的酵素，臨床常用指標 |
| 活性位 | active site | 酵素上結合受質並催化反應的口袋 |
| 誘導契合 | induced fit | 結合時酵素構象調整以配合受質 |
| 別構調節 | allosteric regulation | 在活性位以外結合而改變活性 |
| 單株抗體 | monoclonal antibody, mAb | 單一 B 細胞克隆產生的特異抗體 |
| 醣工程 | glycoengineering | 改造蛋白質醣鏈以改變半衰期或靶向 |
| 臨床相關性 | clinical correlation | 把分子機制連結到病人表現 |

## Deliverable 1：Enzyme Kinetics Problem Set（酵素動力學問題集，100 分）

- **類型 Type**：Problem Set
  Type: Problem Set.
- **截止 Deadline**：End of Week 2
  Deadline: End of Week 2.
- **要求**：所有計算顯示完整步驟（working shown），單位必須寫明。
  Requirement: all calculations must show complete working (working shown), and units must be stated explicitly.

### 1. Michaelis–Menten Calculations（20 分）

- 給定 $v$ 對 $[S]$ 數據，以圖形法與解析法求 $V_{max}$ 與 $K_m$。
  Given data for $v$ versus $[S]$, find $V_{max}$ and $K_m$ by both graphical and analytical methods.
- 單位換算：在 $\mu\text{mol/min}$ 與 $\text{nM/s}$ 之間正確轉換。
  Unit conversion: convert correctly between $\mu\text{mol/min}$ and $\text{nM/s}$.
- 注意：$\mu\text{mol/min}$ 是物質量速率，$\text{nM/s}$ 是濃度速率，
  兩者換算必須知道反應體積；忽略體積是本題最常見的失分點。
  Note: $\mu\text{mol/min}$ is an amount-of-substance rate, whereas $\text{nM/s}$ is a concentration rate; converting between them requires knowing the reaction volume, and ignoring the volume is the most common way to lose marks on this question.

### 2. Inhibition Analysis（30 分）

- 區分競爭性、非競爭性、反競爭性抑制。
  Distinguish competitive, non-competitive and uncompetitive inhibition.
- 分析 Lineweaver–Burk 圖（雙倒數圖）的斜率與截距變化。
  Analyse the changes in slope and intercept in a Lineweaver–Burk plot (double-reciprocal plot).
- 由實驗數據計算 $K_i$，並說明 $K_i$ 小代表甚麼。
  Calculate $K_i$ from experimental data and explain what a small $K_i$ means.

### 3. Protein Structure Prediction（20 分）

- 給定胺基酸序列，預測二級結構傾向（$\alpha$-helix / $\beta$-sheet）。
  Given an amino-acid sequence, predict its secondary-structure tendencies ($\alpha$-helix / $\beta$-sheet).
- 計算等電點 pI：找出淨電荷為零的 pH 區間再取平均。
  Calculate the isoelectric point pI: find the pH interval in which the net charge is zero, then take the average.
- 分析疏水性圖譜，指出可能的跨膜區段或埋藏核心。
  Analyse a hydrophobicity profile and identify possible transmembrane segments or a buried core.

### 4. Nucleic Acid Calculations（15 分）

- 計算 DNA 片段分子量（每鹼基對約 660 Da 的近似要說明來源）。
  Calculate the molecular weight of a DNA fragment (the source of the approximation of about 660 Da per base pair must be explained).
- 預測熔解溫度 $T_m$，並說明公式適用長度範圍。
  Predict the melting temperature $T_m$ and explain the length range over which the formula applies.
- 分析限制酶切割圖譜：片段數、片段長度、電泳條帶位置。
  Analyse a restriction-enzyme digest pattern: number of fragments, fragment lengths, and electrophoresis band positions.

### 5. Clinical Correlation（15 分）

- 解讀血清酵素水平（例如 ALP、ALT、AST、肌酸激酶 CK）。
  Interpret serum enzyme levels (for example ALP, ALT, AST and creatine kinase, CK).
- 把分子機制連結到臨床表現：酵素為何出現在血液中、
  升高代表組織損傷、阻塞還是合成增加。
  Connect molecular mechanisms to clinical presentation: why enzymes appear in the blood, and whether an elevation indicates tissue damage, obstruction, or increased synthesis.

## Deliverable 2：Enzyme Kinetics Lab Report（酵素動力學實驗報告）

- **類型 Type**：Lab Report
  Type: Lab Report.
- **截止 Deadline**：End of Week 3
  Deadline: End of Week 3.

### 實驗規程 Protocol

- 量測鹼性磷酸酶（alkaline phosphatase, ALP）在不同
  對硝基苯磷酸酯（p-nitrophenyl phosphate, pNPP）濃度下的反應速率。
  Measure the reaction rate of alkaline phosphatase (ALP) at different concentrations of p-nitrophenyl phosphate (pNPP).
- pNPP 被水解後產生對硝基酚（p-nitrophenol），在鹼性條件下呈黃色，
  可在 405 nm 量測吸光度，用 Beer–Lambert 定律換算產物濃度。
  When pNPP is hydrolysed it produces p-nitrophenol, which is yellow under alkaline conditions; its absorbance can be measured at 405 nm and converted to product concentration using the Beer–Lambert law.
- 必須包含陽性對照（positive control）與陰性對照（negative control）：
  前者證明系統能反應，後者證明訊號不是背景自發水解。
  A positive control and a negative control must be included: the former proves the system can react, and the latter proves the signal is not background spontaneous hydrolysis.
- 以 Michaelis–Menten 圖分析數據，並報告 $K_m$、$V_{max}$ 的估計方法。
  Analyse the data with a Michaelis–Menten plot and report the method used to estimate $K_m$ and $V_{max}$.

### 報告要求 Report Requirements

- 結構：Title、Abstract、Introduction、Methods、Results、
  Discussion、Conclusion，缺一不可。
  Structure: Title, Abstract, Introduction, Methods, Results, Discussion and Conclusion — none may be omitted.
- 包含 Lineweaver–Burk 圖，並與非線性擬合結果互相對照。
  Include a Lineweaver–Burk plot and cross-check it against the nonlinear fitting results.
- 若有抑制劑組別，判定抑制類型並給出證據（斜率／截距如何變）。
  If there is an inhibitor group, determine the inhibition type and give evidence (how the slope and intercept change).
- 原始數據（raw data）必須附上，圖表要有軸標籤、單位與圖例。
  Raw data must be attached, and figures and tables must have axis labels, units and legends.

## Deliverable 3：BME Application Essay（BME 應用論文，1000 字）

- **類型 Type**：Essay (1000 words)
  Type: Essay (1000 words).
- **題目 Topic**："How Understanding Biomolecular Structure Enables BME Innovation"
  Topic: "How Understanding Biomolecular Structure Enables BME Innovation".

四選一（Choose one of）：

Choose one of the following four topics:

- Enzyme engineering for industrial applications（工業用酵素工程）
  Enzyme engineering for industrial applications.
- Monoclonal antibody therapy design（單株抗體治療設計）
  Monoclonal antibody therapy design.
- CRISPR-Cas9 molecular mechanism（CRISPR-Cas9 分子機制）
  The CRISPR-Cas9 molecular mechanism.
- Glycoengineering for drug delivery（藥物遞送的醣工程）
  Glycoengineering for drug delivery.

### 論文要求

- 至少 5 篇同儕審查引用（peer-reviewed citations），Vancouver 格式。
  At least 5 peer-reviewed citations, in Vancouver format.
- 包含分子圖（molecular diagrams），圖要能支撐論點而非裝飾。
  Include molecular diagrams; the figures must support the argument rather than serve as decoration.
- 論證鏈必須完整：結構（structure）→ 功能（function）→
  工程應用（engineering application），每一步都要有機制證據。
  The argument chain must be complete: structure → function → engineering application, with mechanistic evidence at every step.

## 提交清單 Submission Checklist

- [ ] Problem Set completed with all working shown
- [ ] Lab Report with raw data and analysis
- [ ] Essay with references in Vancouver style
- [ ] All files named: W02_[Type]_[StudentID].ext

檔案命名範例：`W02_ProblemSet_3035xxxxxx.pdf`、
`W02_LabReport_3035xxxxxx.pdf`、`W02_Essay_3035xxxxxx.pdf`。
命名錯誤在真實工程與臨床文件管理中會造成追溯失敗，
所以它列在清單上不是形式主義，而是文件控制（document control）訓練。

File-naming examples: `W02_ProblemSet_3035xxxxxx.pdf`, `W02_LabReport_3035xxxxxx.pdf` and `W02_Essay_3035xxxxxx.pdf`. Naming errors cause traceability failures in real engineering and clinical document management, so their place on the checklist is not formalism but document-control training.

## 5 個核心心智模型

### 模型 1：飽和模型——酵素是有限的機器（Michaelis 1913）

- **學者與年份**：Michaelis 1913 與 Menten 1913 提出酵素—受質複合物
  的穩態動力學框架；Briggs 1925 與 Haldane 1925 將其推廣為
  穩態近似（steady-state approximation）。
  **Scholars and years**: Michaelis (1913) and Menten (1913) proposed the steady-state kinetic framework for the enzyme–substrate complex; Briggs (1925) and Haldane (1925) generalised it into the steady-state approximation.
- **機制**：酵素總量有限，受質再多也只能佔滿所有活性位，
  所以速率先隨 $[S]$ 上升、後趨於平台 $V_{max}$。
  $K_m$ 是「半飽和濃度」，同時混合了結合與催化步驟，
  不等同於單純的解離常數 $K_d$（除非 $k_{cat} \ll k_{-1}$）。
  **Mechanism**: the total amount of enzyme is finite, so however much substrate there is it can only fill all the active sites; the rate therefore first rises with $[S]$ and then levels off at the plateau $V_{max}$. $K_m$ is the “half-saturation concentration” and mixes together the binding and catalytic steps; it is not equivalent to a simple dissociation constant $K_d$ (unless $k_{cat} \ll k_{-1}$).
- **BME 應用**：生物感測器（biosensor）設計時，感測酵素的 $K_m$
  必須與待測物生理濃度同數量級；葡萄糖氧化酶感測器若 $K_m$
  遠低於血漿葡萄糖約 5 mM，訊號會飽和而失去解析度。
  **BME application**: in biosensor design, the sensing enzyme's $K_m$ must be of the same order of magnitude as the physiological concentration of the analyte; if a glucose-oxidase sensor's $K_m$ were far below the plasma glucose level of about 5 mM, the signal would saturate and lose resolution.
- **具體數字**：若 $V_{max}=120\ \mu\text{M/min}$、$K_m=0.40\ \text{mM}$，
  則 $[S]=0.40\ \text{mM}$ 時 $v=60$，$[S]=4.0\ \text{mM}$ 時
  $v=120\times4.0/4.4\approx109\ \mu\text{M/min}$，即 10 倍受質只換來
  不到 2 倍速率——飽和的本質。
  **Concrete numbers**: if $V_{max}=120\ \mu\text{M/min}$ and $K_m=0.40\ \text{mM}$, then at $[S]=0.40\ \text{mM}$, $v=60$, and at $[S]=4.0\ \text{mM}$, $v=120\times4.0/4.4\approx109\ \mu\text{M/min}$; that is, a 10-fold increase in substrate buys less than a 2-fold increase in rate — the essence of saturation.

### 模型 2：誘導契合與構象選擇（Koshland 1958）

- **學者與年份**：Koshland 1958 提出 induced fit，
  修正 Fischer 1894 的 lock-and-key 靜態圖像。
  **Scholars and years**: Koshland (1958) proposed induced fit, revising Fischer's (1894) static lock-and-key picture.
- **機制**：活性位不是剛性模具；受質結合後酵素構象重排，
  把催化殘基帶到正確位置。這解釋了為何酵素能區分
  形狀相近的分子：錯誤受質無法觸發正確的構象變化。
  **Mechanism**: the active site is not a rigid mould; after the substrate binds, the enzyme's conformation rearranges and brings the catalytic residues into the correct positions. This explains how enzymes distinguish molecules of similar shape: a wrong substrate cannot trigger the correct conformational change.
- **BME 應用**：藥物設計與抗體工程都利用構象變化；
  單株抗體的互補決定區（CDR）結合抗原時也會微調，
  親和力成熟（affinity maturation）就是篩選結合更緊的變體。
  **BME application**: drug design and antibody engineering both exploit conformational change; the complementarity-determining regions (CDRs) of a monoclonal antibody also adjust slightly when binding antigen, and affinity maturation is precisely the selection of variants that bind more tightly.
- **具體數字**：典型酵素加速反應 $10^{6}$ 至 $10^{17}$ 倍；
  orotidine 5'-phosphate decarboxylase 的加速約 $10^{17}$ 倍，
  相當於把半衰期數千萬年的反應壓縮到毫秒級。
  **Concrete numbers**: typical enzymes accelerate reactions by $10^{6}$- to $10^{17}$-fold; orotidine 5'-phosphate decarboxylase accelerates its reaction by about $10^{17}$-fold, equivalent to compressing a reaction with a half-life of tens of millions of years down to the millisecond scale.

### 模型 3：序列決定結構、結構決定功能（Anfinsen 1973）

- **學者與年份**：Anfinsen 1973 因核糖核酸酶摺疊實驗獲諾貝爾獎，
  證明胺基酸序列本身含有摺疊所需的全部資訊；
  Pauling 1951 則預測了 $\alpha$-helix 與 $\beta$-sheet 的幾何。
  **Scholars and years**: Anfinsen (1973) won the Nobel Prize for ribonuclease folding experiments proving that the amino-acid sequence itself contains all the information needed for folding; Pauling (1951) predicted the geometry of the $\alpha$-helix and $\beta$-sheet.
- **機制**：疏水殘基埋入核心、親水殘基朝向溶劑，
  氫鍵穩定二級結構，鹽橋與二硫鍵鎖定三級結構。
  疏水性圖譜的長疏水峰（約 20 個殘基）提示跨膜螺旋。
  **Mechanism**: hydrophobic residues are buried in the core and hydrophilic residues face the solvent; hydrogen bonds stabilise secondary structure, while salt bridges and disulfide bonds lock in tertiary structure. A long hydrophobic peak (about 20 residues) in a hydrophobicity profile suggests a transmembrane helix.
- **BME 應用**：蛋白質工程、生物材料表面改性、以及
  Jumper 2021 的 AlphaFold2 結構預測，都建立在
  「序列→結構→功能」這條鏈上；pI 則決定蛋白質在
  電泳、層析與配方 pH 下的電荷與溶解度。
  **BME application**: protein engineering, biomaterial surface modification, and the AlphaFold2 structure prediction of Jumper (2021) are all built on the “sequence → structure → function” chain; pI in turn determines a protein's charge and solubility under electrophoresis, chromatography and formulation pH conditions.
- **具體數字**：$\alpha$-helix 每圈 3.6 個殘基、螺距 0.54 nm；
  跨越約 3 nm 厚的脂質雙層需要約 20 個疏水殘基的螺旋，
  這正是疏水性圖譜判讀的量化基準。
  **Concrete numbers**: an $\alpha$-helix has 3.6 residues per turn and a pitch of 0.54 nm; crossing a lipid bilayer about 3 nm thick requires a helix of about 20 hydrophobic residues, which is the quantitative benchmark for reading hydrophobicity profiles.

### 模型 4：互補配對與資訊分子（Watson 1953）

- **學者與年份**：Watson 1953 與 Crick 1953 提出 DNA 雙螺旋模型，
  Franklin 1952 的 X 光繞射數據是關鍵證據。
  **Scholars and years**: Watson (1953) and Crick (1953) proposed the DNA double-helix model, and the X-ray diffraction data of Franklin (1952) were key evidence.
- **機制**：A–T 兩條氫鍵、G–C 三條氫鍵，鹼基堆疊（base stacking）
  提供主要穩定力；互補性使複製、轉錄與引子結合都成為
  「序列匹配」問題，$T_m$ 隨 GC 含量與長度上升。
  **Mechanism**: A–T pairs have two hydrogen bonds and G–C pairs have three, while base stacking provides the main stabilising force; complementarity turns replication, transcription and primer binding into “sequence matching” problems, and $T_m$ rises with GC content and length.
- **BME 應用**：PCR 引子設計、CRISPR-Cas9 的 guide RNA 靶向
  （Jinek 2012 證明 Cas9 可被單一 guide RNA 程式化）、
  DNA 生物感測器，全部依賴可預測的配對熱力學。
  **BME application**: PCR primer design, guide-RNA targeting by CRISPR-Cas9 (Jinek (2012) proved that Cas9 can be programmed by a single guide RNA), and DNA biosensors all depend on predictable pairing thermodynamics.
- **具體數字**：20-mer 引子若含 10 個 G/C 與 10 個 A/T，
  Wallace 法則給 $T_m = 4\times10 + 2\times10 = 60^{\circ}\text{C}$；
  GC 含量每提高，$T_m$ 上升，PCR 退火溫度通常設在 $T_m$ 以下約 $5^{\circ}\text{C}$。
  **Concrete numbers**: for a 20-mer primer containing 10 G/C and 10 A/T bases, the Wallace rule gives $T_m = 4\times10 + 2\times10 = 60^{\circ}\text{C}$; as GC content rises, $T_m$ rises, and the PCR annealing temperature is usually set about $5^{\circ}\text{C}$ below $T_m$.

### 模型 5：別構調節與系統層級控制（Monod 1965）

- **學者與年份**：Monod 1965 與 Jacob 1961 建立操縱子與
  別構調節的框架；Changeux 1965 參與 MWC 模型。
  **Scholars and years**: Monod (1965) and Jacob (1961) established the framework of the operon and allosteric regulation; Changeux (1965) participated in the MWC model.
- **機制**：效應分子結合在活性位以外的位置，推動蛋白質
  在 T（tense，低活性）與 R（relaxed，高活性）狀態間切換，
  產生 S 形（sigmoidal）而非雙曲線的動力學曲線。
  **Mechanism**: an effector molecule binds at a position other than the active site and drives the protein to switch between the T (tense, low-activity) and R (relaxed, high-activity) states, producing a sigmoidal rather than hyperbolic kinetic curve.
- **BME 應用**：血紅素的協同結合（cooperative binding）是
  人工血液與氧載體設計的核心；別構藥物結合口袋
  也成為酵素抑制劑設計的新靶點，避開活性位的保守性問題。
  **BME application**: the cooperative binding of haemoglobin is central to the design of artificial blood and oxygen carriers; allosteric drug-binding pockets have also become new targets for enzyme-inhibitor design, avoiding the conservation problem of the active site.
- **具體數字**：血紅素 Hill 係數約 2.8（完全協同上限為 4），
  $P_{50}$ 約 26 mmHg；肌紅素 Hill 係數為 1、$P_{50}$ 約 2.8 mmHg，
  前者適合運輸與卸載，後者適合儲存。
  **Concrete numbers**: haemoglobin has a Hill coefficient of about 2.8 (the fully cooperative upper limit is 4) and a $P_{50}$ of about 26 mmHg; myoglobin has a Hill coefficient of 1 and a $P_{50}$ of about 2.8 mmHg — the former is suited to transport and unloading, the latter to storage.

```mermaid
mindmap
  root((Biomolecules W02))
    Enzyme kinetics
      Km and Vmax
      Inhibition types
      Lineweaver Burk
    Protein structure
      Secondary structure
      Isoelectric point
      Hydrophobicity
    Nucleic acids
      Tm prediction
      Restriction digest
      Molecular weight
    Clinical link
      Serum enzymes
      ALP assay
    BME essay
      Antibody design
      CRISPR Cas9
      Glycoengineering
```

## 3 個根本分歧

### 分歧 1：$K_m$ 到底量度「親和力」還是「系統行為」？

- **甲方（親和力派）最強論證**：在快速平衡條件下
  $K_m \approx K_d$，許多教科書因此把低 $K_m$ 解讀為高親和力，
  教學與初步篩選都方便。
  **Side A (the affinity camp), strongest argument**: under rapid-equilibrium conditions $K_m \approx K_d$, so many textbooks interpret a low $K_m$ as high affinity, which is convenient for teaching and preliminary screening.
- **乙方（系統派）最強論證**：$K_m = (k_{-1}+k_{cat})/k_1$，
  當 $k_{cat}$ 大時 $K_m$ 主要反映催化步驟而非結合；
  把 $K_m$ 當親和力會誤判突變體與抑制劑的效果。
  **Side B (the systems camp), strongest argument**: $K_m = (k_{-1}+k_{cat})/k_1$, so when $k_{cat}$ is large $K_m$ mainly reflects the catalytic step rather than binding; treating $K_m$ as affinity leads to misjudging the effects of mutants and inhibitors.
- **意涵**：問題集與實驗報告中，寫「$K_m$ 較小表示半飽和所需
  受質較少」是安全的；寫「結合較緊」必須附加快速平衡假設。
  評分標準會區分這兩種寫法。
  **Implication**: in the problem set and lab report, writing “a smaller $K_m$ means less substrate is needed for half-saturation” is safe; writing “binding is tighter” requires the added rapid-equilibrium assumption. The marking standard will distinguish these two formulations.

### 分歧 2：Lineweaver–Burk 線性化還應不應該用？

- **甲方（保留派）最強論證**：雙倒數圖把抑制類型變成
  肉眼可辨的斜率／截距圖案，教學診斷價值無可取代，
  本週報告也明確要求它。
  **Side A (the retention camp), strongest argument**: the double-reciprocal plot turns inhibition types into slope/intercept patterns recognisable by eye, its teaching and diagnostic value is irreplaceable, and this week's report explicitly requires it.
- **乙方（淘汰派）最強論證**：取倒數會放大低 $[S]$ 數據的誤差權重，
  線性迴歸給出的 $K_m$、$V_{max}$ 有系統性偏差；
  現代非線性最小二乘擬合在統計上嚴格更優。
  **Side B (the elimination camp), strongest argument**: taking reciprocals amplifies the error weighting of low-$[S]$ data, so linear regression gives systematically biased $K_m$ and $V_{max}$ values; modern nonlinear least-squares fitting is strictly superior statistically.
- **意涵**：正確做法是兩者並用——用 Lineweaver–Burk 圖
  判讀抑制類型，用非線性擬合報告參數數值，
  並在 Discussion 說明兩者差異來源。
  **Implication**: the correct approach is to use both — use the Lineweaver–Burk plot to identify the inhibition type, use nonlinear fitting to report the parameter values, and explain the source of any difference between them in the Discussion.

### 分歧 3：結構預測是「已解決」還是「只解決了靜態骨架」？

- **甲方（已解決派）最強論證**：Jumper 2021 的 AlphaFold2
  對多數單一蛋白質給出接近實驗精度的主鏈結構，
  問題集的二級結構預測題在工程實務上已被工具取代。
  **Side A (the solved camp), strongest argument**: the AlphaFold2 of Jumper (2021) gives backbone structures close to experimental accuracy for most single proteins, and the secondary-structure prediction questions in the problem set have already been superseded by tools in engineering practice.
- **乙方（未解決派）最強論證**：構象動態、無序區（IDR）、
  蛋白質—配體複合物、膜環境與翻譯後修飾仍難預測；
  功能往往取決於動態而非單一靜態結構。
  **Side B (the unsolved camp), strongest argument**: conformational dynamics, intrinsically disordered regions (IDRs), protein–ligand complexes, membrane environments and post-translational modifications remain hard to predict; function often depends on dynamics rather than a single static structure.
- **意涵**：論文若選酵素工程或抗體設計，應把預測結構
  當作假設產生器，仍需實驗驗證活性與穩定性；
  只貼一張預測圖而無功能數據，論證是不完整的。
  **Implication**: if the essay chooses enzyme engineering or antibody design, the predicted structure should be treated as a hypothesis generator, and activity and stability still require experimental verification; pasting in a single prediction figure with no functional data makes an incomplete argument.

```mermaid
flowchart TD
  A[Measure rate v at varied S] --> B{Curve shape}
  B -->|Hyperbolic| C[Michaelis Menten fit]
  B -->|Sigmoidal| D[Allosteric Hill fit]
  C --> E[Estimate Km and Vmax]
  E --> F{Add inhibitor}
  F -->|Km up Vmax same| G[Competitive]
  F -->|Vmax down Km same| H[Noncompetitive]
  F -->|Both down| I[Uncompetitive]
  G --> J[Report Ki with mechanism]
  H --> J
  I --> J
```

## 10 個深度問題

以下問題用來區分「背出公式」與「真正理解」；答案在文末
「詳解 1」至「詳解 10」，先自己作答再對照。

The following deep questions distinguish “reciting a formula” from “genuinely understanding”; the answers are in “Solution 1” to “Solution 10” at the end of this document, so answer them yourself first and then compare.

1. 為何 $v$ 對 $[S]$ 曲線必然飽和？若酵素濃度加倍，
   $V_{max}$ 與 $K_m$ 各如何變，為甚麼？
   1. Why must the curve of $v$ against $[S]$ inevitably saturate? If the enzyme concentration doubles, how do $V_{max}$ and $K_m$ each change, and why?
2. 競爭性抑制劑存在時，加大受質濃度能完全恢復速率嗎？
   非競爭性為何不能？用活性位佔據的語言解釋。
   2. In the presence of a competitive inhibitor, can increasing the substrate concentration fully restore the rate? Why can it not do so for non-competitive inhibition? Explain in the language of active-site occupancy.
3. Lineweaver–Burk 圖中三種抑制的交點位置各在哪裡？
   交點位置如何由方程式直接讀出？
   3. Where are the intersection points for the three inhibition types in a Lineweaver–Burk plot? How can the intersection positions be read directly from the equations?
4. $K_i$ 與 $IC_{50}$ 有何不同？為何同一抑制劑在不同
   $[S]$ 下量到的 $IC_{50}$ 不同？
   4. How do $K_i$ and $IC_{50}$ differ? Why does the same inhibitor give different measured $IC_{50}$ values at different $[S]$?
5. 計算 pI 時為何要找「淨電荷為零的 pH 區間兩側的 pKa」？
   若蛋白質含大量 Asp/Glu，pI 偏酸還是偏鹼？
   5. When calculating pI, why must one find “the pKa values on either side of the pH interval where the net charge is zero”? If a protein contains large amounts of Asp/Glu, is its pI acidic or alkaline?
6. 疏水性圖譜出現 22 個殘基的長疏水峰，最可能的結構是甚麼？
   若峰只有 6 個殘基長，結論為何不同？
   6. If a hydrophobicity profile shows a long hydrophobic peak of 22 residues, what is the most likely structure? If the peak is only 6 residues long, why is the conclusion different?
7. 兩條同長 DNA，一條 GC 含量 30%、一條 70%，
   $T_m$ 誰高？PCR 引子設計如何利用這一點？
   7. Of two DNA molecules of the same length, one with 30% GC content and one with 70%, which has the higher $T_m$? How does PCR primer design exploit this?
8. 限制酶在環狀質體上切 3 個位點，產生幾個片段？
   線性 DNA 切 3 個位點呢？電泳條帶數為何可能少於片段數？
   8. If a restriction enzyme cuts a circular plasmid at 3 sites, how many fragments are produced? What about linear DNA cut at 3 sites? Why can the number of electrophoresis bands be fewer than the number of fragments?
9. ALP 實驗中陰性對照若出現明顯黃色，代表甚麼？
   此時算出的 $K_m$ 還可信嗎？
   9. If the negative control in an ALP experiment turns clearly yellow, what does that indicate? Can the $K_m$ calculated in that situation still be trusted?
10. 血清 ALP 升高可能來自肝膽阻塞或骨骼生長，
    單靠一個酵素值為何不足以診斷？需要甚麼額外資訊？
   10. Elevated serum ALP can come from hepatobiliary obstruction or from bone growth; why is a single enzyme value insufficient for diagnosis? What additional information is needed?

## 核心方程式（Equations）

### 方程式一：Michaelis–Menten 方程式

$$
v = \frac{V_{max}\,[S]}{K_m + [S]}
$$

變量定義：$v$ 為初始速率（initial rate），$[S]$ 為受質濃度，
$V_{max}$ 為受質飽和時的最大速率，$K_m$ 為速率達一半時的 $[S]$。
數值例子：$V_{max}=120\ \mu\text{M/min}$、$K_m=0.40\ \text{mM}$、
$[S]=1.20\ \text{mM}$，則 $v = 120\times1.20/(0.40+1.20)=90\ \mu\text{M/min}$，
即達到上限的 75%。

Variable definitions: $v$ is the initial rate, $[S]$ is the substrate concentration, $V_{max}$ is the maximum rate when the substrate is saturating, and $K_m$ is the $[S]$ at which the rate reaches half its maximum. Numerical example: with $V_{max}=120\ \mu\text{M/min}$, $K_m=0.40\ \text{mM}$ and $[S]=1.20\ \text{mM}$, $v = 120\times1.20/(0.40+1.20)=90\ \mu\text{M/min}$, i.e. 75% of the upper limit is reached.

### 方程式二：Lineweaver–Burk 雙倒數式

$$
\frac{1}{v} = \frac{K_m}{V_{max}}\cdot\frac{1}{[S]} + \frac{1}{V_{max}}
$$

變量定義：斜率 $=K_m/V_{max}$，y 截距 $=1/V_{max}$，
x 截距 $=-1/K_m$。數值例子：上例 $1/V_{max}=1/120\approx0.00833\ \text{min}/\mu\text{M}$，
斜率 $=0.40/120\approx0.00333\ \text{mM}\cdot\text{min}/\mu\text{M}$，
x 截距 $=-2.5\ \text{mM}^{-1}$，與 $K_m=0.40\ \text{mM}$ 一致。

Variable definitions: the slope is $K_m/V_{max}$, the y-intercept is $1/V_{max}$, and the x-intercept is $-1/K_m$. Numerical example: in the example above, $1/V_{max}=1/120\approx0.00833\ \text{min}/\mu\text{M}$, the slope is $0.40/120\approx0.00333\ \text{mM}\cdot\text{min}/\mu\text{M}$, and the x-intercept is $-2.5\ \text{mM}^{-1}$, consistent with $K_m=0.40\ \text{mM}$.

### 方程式三：競爭性抑制的表觀 $K_m$

$$
v = \frac{V_{max}\,[S]}{K_m\left(1+\dfrac{[I]}{K_i}\right)+[S]}
$$

變量定義：$[I]$ 為抑制劑濃度，$K_i$ 為抑制劑解離常數。
數值例子：$K_m=0.40\ \text{mM}$、$[I]=0.20\ \text{mM}$、$K_i=0.10\ \text{mM}$，
表觀 $K_m = 0.40\times(1+2)=1.20\ \text{mM}$，$V_{max}$ 不變；
在 $[S]=1.20\ \text{mM}$ 時 $v=120\times1.20/(1.20+1.20)=60\ \mu\text{M/min}$，
比無抑制時的 90 明顯下降，但把 $[S]$ 拉高仍可逼近 120。

Variable definitions: $[I]$ is the inhibitor concentration and $K_i$ is the inhibitor dissociation constant. Numerical example: with $K_m=0.40\ \text{mM}$, $[I]=0.20\ \text{mM}$ and $K_i=0.10\ \text{mM}$, the apparent $K_m = 0.40\times(1+2)=1.20\ \text{mM}$ while $V_{max}$ is unchanged; at $[S]=1.20\ \text{mM}$, $v=120\times1.20/(1.20+1.20)=60\ \mu\text{M/min}$, clearly lower than the 90 without inhibition, but raising $[S]$ can still approach 120.

### 方程式四：Henderson–Hasselbalch 與電荷判斷

$$
\text{pH} = \text{p}K_a + \log_{10}\frac{[\text{A}^-]}{[\text{HA}]}
$$

變量定義：$\text{p}K_a$ 為酸性基團的解離常數負對數。
數值例子：Asp 側鏈 $\text{p}K_a\approx3.9$，在 pH 7.4 時
比值 $=10^{7.4-3.9}\approx3162$，即幾乎完全去質子化、帶 $-1$ 電荷；
這正是 pI 計算與生理 pH 下蛋白質淨電荷判斷的基礎，
Henderson 1908 與 Hasselbalch 1916 分別奠定了此關係。

Variable definition: $\text{p}K_a$ is the negative logarithm of the dissociation constant of an acidic group. Numerical example: the Asp side chain has $\text{p}K_a\approx3.9$, so at pH 7.4 the ratio is $10^{7.4-3.9}\approx3162$, meaning it is almost completely deprotonated and carries a $-1$ charge; this is exactly the basis for pI calculations and for judging a protein's net charge at physiological pH, a relationship established by Henderson (1908) and Hasselbalch (1916) respectively.

### 方程式五：DNA 熔解溫度近似（長片段）

$$
T_m = 64.9 + 41\times\frac{(n_G+n_C)-16.4}{N}
$$

變量定義：$N$ 為總鹼基數，$n_G+n_C$ 為 G 與 C 的個數，
適用於約 14–70 個鹼基的引子。數值例子：20-mer 含 10 個 GC，
$T_m = 64.9 + 41\times(10-16.4)/20 = 64.9 - 13.1 = 51.8^{\circ}\text{C}$；
與 Wallace 法則的 $60^{\circ}\text{C}$ 不同，說明公式選擇必須註明，
兩種估計不可混用而不交代。

Variable definitions: $N$ is the total number of bases and $n_G+n_C$ is the number of G and C bases; the formula applies to primers of about 14–70 bases. Numerical example: a 20-mer containing 10 GC bases gives $T_m = 64.9 + 41\times(10-16.4)/20 = 64.9 - 13.1 = 51.8^{\circ}\text{C}$; this differs from the $60^{\circ}\text{C}$ given by the Wallace rule, showing that the choice of formula must be stated and that the two estimates must not be mixed without explanation.

### 方程式六：Beer–Lambert 定律（ALP 實驗定量）

$$
A = \varepsilon\, l\, c
$$

變量定義：$A$ 為吸光度，$\varepsilon$ 為莫耳吸光係數，
$l$ 為光程（通常 1 cm），$c$ 為產物濃度。
數值例子：對硝基酚在 405 nm 的 $\varepsilon\approx18.5\ \text{mM}^{-1}\text{cm}^{-1}$，
量得 $A=0.37$、$l=1\ \text{cm}$，則 $c=0.37/18.5=0.020\ \text{mM}=20\ \mu\text{M}$；
若此變化在 2 分鐘內發生，速率即 $10\ \mu\text{M/min}$。

Variable definitions: $A$ is absorbance, $\varepsilon$ is the molar absorptivity, $l$ is the path length (usually 1 cm), and $c$ is the product concentration. Numerical example: p-nitrophenol at 405 nm has $\varepsilon\approx18.5\ \text{mM}^{-1}\text{cm}^{-1}$; if $A=0.37$ is measured with $l=1\ \text{cm}$, then $c=0.37/18.5=0.020\ \text{mM}=20\ \mu\text{M}$; if this change occurs over 2 minutes, the rate is $10\ \mu\text{M/min}$.

## Deep Dive 1 酵素動力學與單位換算的陷阱

Michaelis–Menten 分析的第一步不是套公式，而是確認量到的是
「初始速率」：受質消耗不超過約 10%、產物抑制可忽略、
曲線在量測窗口內近似直線。問題集的單位換算題刻意混合
$\mu\text{mol/min}$（物質量速率）與 $\text{nM/s}$（濃度速率），
兩者之間隔著反應體積與時間單位兩道換算。

The first step in Michaelis–Menten analysis is not plugging into a formula but confirming that what was measured is the “initial rate”: substrate consumption no more than about 10%, negligible product inhibition, and a curve that is approximately linear within the measurement window. The unit-conversion question in the problem set deliberately mixes $\mu\text{mol/min}$ (an amount-of-substance rate) with $\text{nM/s}$ (a concentration rate), between which lie two conversions, reaction volume and time units.

工作例子：反應體積 3.0 mL 中量得速率 $0.60\ \mu\text{mol/min}$。
先換濃度速率：$0.60\ \mu\text{mol/min} \div 0.0030\ \text{L}
= 200\ \mu\text{M/min}$。再換時間：$200/60 \approx 3.33\ \mu\text{M/s}
= 3333\ \text{nM/s}$。若漏掉體積直接換算，答案差 333 倍，
這正是評分時檢查「working shown」的原因。

Worked example: a rate of $0.60\ \mu\text{mol/min}$ is measured in a reaction volume of 3.0 mL. First convert to a concentration rate: $0.60\ \mu\text{mol/min} \div 0.0030\ \text{L} = 200\ \mu\text{M/min}$. Then convert the time unit: $200/60 \approx 3.33\ \mu\text{M/s} = 3333\ \text{nM/s}$. If the volume is omitted and the conversion done directly, the answer is off by a factor of 333, which is exactly why marking checks that working is shown.

真實案例：臨床檢驗的酵素活性單位 U/L 定義為
每分鐘轉化 $1\ \mu\text{mol}$ 受質的酵素量每公升血清；
ALP 參考範圍約 40–130 U/L（成人，依檢驗法而異）。
同一病人的數值若檢驗法溫度不同（25°C 與 37°C），
結果可差近一倍，報告必須註明方法條件。

Real case: the clinical enzyme-activity unit U/L is defined as the amount of enzyme per litre of serum that converts $1\ \mu\text{mol}$ of substrate per minute; the ALP reference range is about 40–130 U/L (adults, depending on the assay method). For the same patient, values measured at different assay temperatures (25°C versus 37°C) can differ by nearly twofold, so reports must state the method conditions.

```mermaid
sequenceDiagram
  participant S as Student
  participant E as Enzyme ALP
  participant P as pNPP substrate
  participant D as Spectrophotometer
  S->>E: Add enzyme to buffer
  S->>P: Add varied pNPP levels
  E->>P: Hydrolyse phosphate bond
  P-->>D: Yellow p nitrophenol forms
  D-->>S: Absorbance at 405 nm
  S->>S: Convert slope to rate
  S->>S: Fit Km and Vmax
```

## Deep Dive 2 三種抑制的機制與圖形判讀

抑制判讀的邏輯只有一條：看抑制劑結合在哪裡。
競爭性抑制劑佔據活性位，受質夠多時可把它擠走，
所以 $V_{max}$ 不變、表觀 $K_m$ 上升；
非競爭性抑制劑結合別處使酵素失效，受質再多也救不回
已失效的酵素，所以 $V_{max}$ 下降、$K_m$ 不變（純非競爭性）；
反競爭性抑制劑只結合 ES 複合物，把複合物「鎖死」，
$V_{max}$ 與 $K_m$ 同時下降，Lineweaver–Burk 線互相平行。

The logic of identifying inhibition is a single question: where does the inhibitor bind? A competitive inhibitor occupies the active site, and with enough substrate it can be displaced, so $V_{max}$ is unchanged and the apparent $K_m$ rises; a non-competitive inhibitor binds elsewhere and inactivates the enzyme, and no amount of substrate can rescue an already inactivated enzyme, so $V_{max}$ falls and $K_m$ is unchanged (pure non-competitive inhibition); an uncompetitive inhibitor binds only the ES complex and “locks it dead”, so $V_{max}$ and $K_m$ fall together and the Lineweaver–Burk lines are parallel to one another.

工作例子：一組數據無抑制劑時 $V_{max}=100$、$K_m=0.5\ \text{mM}$；
加抑制劑後 $V_{max}=100$、表觀 $K_m=1.5\ \text{mM}$，
判定競爭性；若 $[I]=0.4\ \text{mM}$，由
$1.5=0.5(1+0.4/K_i)$ 得 $1+0.4/K_i=3$，$K_i=0.2\ \text{mM}$。
$K_i$ 越小，抑制劑與酵素結合越緊、效力越強。

Worked example: one dataset without inhibitor has $V_{max}=100$ and $K_m=0.5\ \text{mM}$; after adding inhibitor, $V_{max}=100$ and the apparent $K_m=1.5\ \text{mM}$, so the inhibition is judged competitive; if $[I]=0.4\ \text{mM}$, then from $1.5=0.5(1+0.4/K_i)$ we get $1+0.4/K_i=3$ and $K_i=0.2\ \text{mM}$. The smaller $K_i$ is, the more tightly the inhibitor binds the enzyme and the stronger its potency.

真實案例：甲氨蝶呤（methotrexate）競爭性抑制二氫葉酸還原酶，
阻斷葉酸代謝而抑制快速分裂細胞；他汀類（statins）
競爭性抑制 HMG-CoA 還原酶，降低膽固醇合成。
兩者都是「佔據活性位」的藥物設計典範，
也說明 $K_i$ 是藥物篩選的核心參數。

Real cases: methotrexate competitively inhibits dihydrofolate reductase, blocking folate metabolism and thereby inhibiting rapidly dividing cells; statins competitively inhibit HMG-CoA reductase, reducing cholesterol synthesis. Both are exemplars of “occupying the active site” drug design, and they also show why $K_i$ is a core parameter in drug screening.

```mermaid
stateDiagram-v2
  [*] --> FreeEnzyme
  FreeEnzyme --> ESComplex: substrate binds
  ESComplex --> FreeEnzyme: product released
  FreeEnzyme --> EIComplex: competitive inhibitor binds
  EIComplex --> FreeEnzyme: inhibitor leaves
  ESComplex --> ESIComplex: uncompetitive inhibitor binds
  ESIComplex --> ESComplex: inhibitor leaves
  FreeEnzyme --> InactiveEnzyme: noncompetitive inhibitor binds
  InactiveEnzyme --> FreeEnzyme: inhibitor leaves
```

## Deep Dive 3 蛋白質二級結構、pI 與疏水性圖譜

二級結構預測的入門方法是傾向性（propensity）判讀：
Ala、Leu、Met、Glu 偏好 $\alpha$-helix；Val、Ile、Tyr 偏好
$\beta$-sheet；Pro 是 helix 破壞者（缺少醯胺氫且環狀剛性），
Gly 因柔性高常出現在轉角。Pauling 1951 的氫鍵幾何
解釋了為何這些傾向存在：helix 中第 $i$ 個殘基的羰基
與第 $i+4$ 個殘基的醯胺氫形成氫鍵。

The introductory method for secondary-structure prediction is propensity reading: Ala, Leu, Met and Glu favour the $\alpha$-helix; Val, Ile and Tyr favour the $\beta$-sheet; Pro is a helix breaker (it lacks an amide hydrogen and is rigidly cyclic), and Gly, being highly flexible, often appears in turns. The hydrogen-bond geometry of Pauling (1951) explains why these propensities exist: in a helix, the carbonyl of residue $i$ forms a hydrogen bond with the amide hydrogen of residue $i+4$.

pI 工作例子：某肽含 N 端（pKa 8.0）、C 端（pKa 3.1）、
一個 Asp（3.9）、一個 Lys（10.5）。逐段算淨電荷：
pH 極低時 Lys 與 N 端各 $+1$，淨 $+2$；pH 過 3.1 後 C 端 $-1$，
淨 $+1$；過 3.9 後 Asp $-1$，淨 $0$；過 8.0 後 N 端失 $+1$，
淨 $-1$。淨零區間在 3.9 與 8.0 之間，pI $=(3.9+8.0)/2\approx5.95$。
方法要點：先排 pKa、再找淨零區間、最後取兩側 pKa 平均。

pI worked example: a peptide contains an N-terminus (pKa 8.0), a C-terminus (pKa 3.1), one Asp (3.9) and one Lys (10.5). Calculating the net charge segment by segment: at very low pH, Lys and the N-terminus each carry $+1$, for a net $+2$; past pH 3.1 the C-terminus is $-1$, net $+1$; past 3.9 Asp is $-1$, net $0$; past 8.0 the N-terminus loses its $+1$, net $-1$. The zero-net-charge interval lies between 3.9 and 8.0, so pI $=(3.9+8.0)/2\approx5.95$. The key to the method: first order the pKa values, then find the zero-net-charge interval, and finally average the pKa values on its two sides.

疏水性圖譜以滑動窗口（常用 7–21 個殘基）平均
Kyte–Doolittle 疏水指數；窗口 19–21 的長峰高於約 1.6
提示跨膜螺旋。真實案例：等電聚焦（isoelectric focusing）
利用 pI 分離蛋白質，蛋白質遷移到 pH 等於其 pI 處淨電荷為零而停下；
二維電泳第一維即此原理，配方開發也用 pI 避開
溶解度最低的 pH 區間以防抗體聚集。

A hydrophobicity profile averages the Kyte–Doolittle hydrophobicity index over a sliding window (commonly 7–21 residues); a long peak above about 1.6 with a window of 19–21 suggests a transmembrane helix. Real case: isoelectric focusing separates proteins using pI — a protein migrates until it reaches the pH equal to its pI, where its net charge is zero and it stops; the first dimension of two-dimensional electrophoresis uses exactly this principle, and formulation development also uses pI to avoid the pH interval of lowest solubility so as to prevent antibody aggregation.

```mermaid
classDiagram
  class Protein {
    +sequence
    +isoelectricPoint
    +hydrophobicityProfile
    +predictSecondaryStructure()
  }
  class AlphaHelix {
    +residuesPerTurn 3.6
    +pitchNm 0.54
  }
  class BetaSheet {
    +parallel
    +antiparallel
  }
  class TransmembraneSegment {
    +lengthAbout20
    +hydrophobicPeak
  }
  Protein --> AlphaHelix
  Protein --> BetaSheet
  Protein --> TransmembraneSegment
```

## Deep Dive 4 核酸計算：分子量、$T_m$ 與限制酶圖譜

DNA 分子量近似：雙股 DNA 每鹼基對約 660 Da，
單股每鹼基約 330 Da。工作例子：500 bp 雙股片段
分子量約 $500\times660=330{,}000\ \text{Da}=330\ \text{kDa}$；
若濃度為 $10\ \text{ng}/\mu\text{L}$，莫耳濃度
$=10^{-2}\ \text{g/L} \div 330{,}000\ \text{g/mol}
\approx 3.0\times10^{-8}\ \text{M}=30\ \text{nM}$。
這類換算在質體轉染與 qPCR 標準品製備中天天用到。

DNA molecular-weight approximation: double-stranded DNA is about 660 Da per base pair, and single-stranded DNA about 330 Da per base. Worked example: a 500 bp double-stranded fragment has a molecular weight of about $500\times660=330{,}000\ \text{Da}=330\ \text{kDa}$; at a concentration of $10\ \text{ng}/\mu\text{L}$, the molar concentration is $10^{-2}\ \text{g/L} \div 330{,}000\ \text{g/mol} \approx 3.0\times10^{-8}\ \text{M}=30\ \text{nM}$. Conversions of this kind are used every day in plasmid transfection and qPCR standard preparation.

$T_m$ 判讀要分公式適用範圍：Wallace 法則
（$2\times(A+T)+4\times(G+C)$）適合短於約 14 個鹼基的探針；
較長引子用含鹽濃度校正的公式。GC 含量高、長度長、鹽濃度高，
$T_m$ 都上升；PCR 退火溫度通常設在引子 $T_m$ 以下約 $5^{\circ}\text{C}$，
太高引子結合不上、太低非特異結合增加。

Reading $T_m$ requires distinguishing the applicable ranges of the formulas: the Wallace rule ($2\times(A+T)+4\times(G+C)$) suits probes shorter than about 14 bases, while longer primers use formulas with salt-concentration corrections. Higher GC content, greater length and higher salt concentration all raise $T_m$; the PCR annealing temperature is usually set about $5^{\circ}\text{C}$ below the primer $T_m$ — too high and the primer cannot bind, too low and non-specific binding increases.

限制酶圖譜工作例子：6000 bp 環狀質體被某酶切 3 個位點，
產生 3 個片段，長度例如 2500、2000、1500 bp，總和必須等於 6000；
電泳上條帶由小到大跑得由快到慢，1500 bp 條帶最靠近陽極。
真實案例：Smith 1978 因限制酶發現獲諾貝爾獎，
Arber 1978 與 Nathans 1978 同屆；限制酶圖譜至今仍是
質體構築驗證的第一道快速檢查，定序之前先看條帶對不對。

Restriction-pattern worked example: a 6000 bp circular plasmid cut by an enzyme at 3 sites produces 3 fragments, with lengths such as 2500, 2000 and 1500 bp, whose sum must equal 6000; on electrophoresis, bands run from fastest to slowest in order from smallest to largest, so the 1500 bp band lies closest to the anode. Real case: Smith (1978) won the Nobel Prize for the discovery of restriction enzymes, sharing that year with Arber (1978) and Nathans (1978); restriction patterns remain the first quick check in verifying plasmid construction — before sequencing, first check whether the bands are right.

```mermaid
graph LR
  A[Plasmid 6000 bp] --> B[Cut site 1]
  B --> C[Fragment 2500 bp]
  A --> D[Cut site 2]
  D --> E[Fragment 2000 bp]
  A --> F[Cut site 3]
  F --> G[Fragment 1500 bp]
  C --> H[Gel bands check sum]
  E --> H
  G --> H
```

## Deep Dive 5 從分子到臨床與 BME 論文論證鏈

臨床酵素學的邏輯是「酵素本來在細胞內，出現在血液中代表
細胞膜受損或分泌／阻塞改變」。ALT 主要在肝細胞，
升高指向肝細胞損傷；AST 分布較廣（肝、心、肌肉）；
ALP 來自肝膽管上皮與成骨細胞，升高可能是膽道阻塞
或骨骼生長／修復；CK 升高指向肌肉（包括心肌）損傷。
單一酵素從不單獨診斷，必須配合症狀、其他檢驗與影像。

The logic of clinical enzymology is that “enzymes normally live inside cells, so their appearance in the blood indicates cell-membrane damage or altered secretion/obstruction”. ALT is mainly in hepatocytes, so its elevation points to hepatocellular damage; AST is more widely distributed (liver, heart, muscle); ALP comes from hepatobiliary duct epithelium and osteoblasts, so its elevation may reflect biliary obstruction or bone growth/repair; elevated CK points to muscle (including cardiac muscle) damage. A single enzyme never makes a diagnosis on its own and must be combined with symptoms, other tests and imaging.

工作例子：病人 ALP 320 U/L（參考上限約 130）、
GGT 同時升高、膽紅素升高，三者共同指向膽汁淤積；
若 ALP 升高但 GGT 正常、病人是青少年或骨折癒合期，
骨源性 ALP 更可能。判讀關鍵是「酵素組合」而非單一數字，
這正是問題集臨床題的評分重點。

Worked example: a patient has ALP 320 U/L (reference upper limit about 130), simultaneously elevated GGT and elevated bilirubin; together the three point to cholestasis. If ALP is elevated but GGT is normal and the patient is an adolescent or in a fracture-healing period, bone-derived ALP is more likely. The key to interpretation is the “enzyme combination” rather than a single number, and this is precisely the marking focus of the clinical question in the problem set.

論文論證鏈示範（抗體方向）：結構上，抗體 Fab 區的 CDR
決定特異性、Fc 區決定效應功能；功能上，中和、ADCC、CDC
各自由不同結構域介導；工程上，Fc 醣鏈改造可調節
Fc$\gamma$ 受體親和力、半衰期延長突變（如 YTE）可減少給藥頻率。
Doudna 2012 與 Jinek 2012 的 CRISPR 論文同理：
guide RNA 序列決定靶向、Cas9 核酸酶域決定切割，
工程化就是改這兩個結構模組。論文每段都應能指出
「哪個結構特徵造成哪個功能改變」。

Essay argument-chain demonstration (antibody direction): structurally, the CDRs of an antibody's Fab region determine specificity and the Fc region determines effector function; functionally, neutralisation, ADCC and CDC are each mediated by different structural domains; in engineering terms, modifying the Fc glycan can tune Fc$\gamma$ receptor affinity, and half-life-extending mutations (such as YTE) can reduce dosing frequency. The CRISPR papers of Doudna (2012) and Jinek (2012) work the same way: the guide RNA sequence determines targeting and the Cas9 nuclease domains determine cutting, so engineering means modifying these two structural modules. Every paragraph of the essay should be able to point out “which structural feature causes which functional change”.

```mermaid
flowchart LR
  A[Molecular structure] --> B[Binding and catalysis]
  B --> C[Cellular function]
  C --> D[Tissue level effect]
  D --> E[Clinical sign or device output]
  E --> F[Engineering redesign]
  F --> A
```

## 詳解 1 飽和的必然性與酵素濃度效應

酵素總量 $[E]_T$ 有限，每個活性位同一時間只能處理一個受質，
所以速率上限 $V_{max}=k_{cat}[E]_T$。$[S]$ 很低時多數酵素閒置，
$v$ 近似正比於 $[S]$；$[S]$ 很高時幾乎所有酵素都被佔據，
再加受質也無空位可用，曲線必然趨平。
酵素濃度加倍：$[E]_T$ 加倍使 $V_{max}$ 加倍；
$K_m=(k_{-1}+k_{cat})/k_1$ 只含速率常數、不含 $[E]_T$，
所以 $K_m$ 不變。數值驗證：$k_{cat}=50\ \text{s}^{-1}$、
$[E]_T=0.10\ \mu\text{M}$ 時 $V_{max}=5.0\ \mu\text{M/s}$；
$[E]_T$ 加倍為 $0.20\ \mu\text{M}$，$V_{max}=10\ \mu\text{M/s}$，
半飽和濃度仍是同一個 $K_m$。常見錯誤是把 $K_m$ 當成
「酵素量」的函數，或把 $V_{max}$ 當成酵素的固有常數——
固有的是 $k_{cat}$，$V_{max}$ 依賴你放了多少酵素。

The total enzyme amount $[E]_T$ is finite and each active site can handle only one substrate at a time, so the rate ceiling is $V_{max}=k_{cat}[E]_T$. When $[S]$ is very low most enzymes are idle and $v$ is approximately proportional to $[S]$; when $[S]$ is very high almost all enzymes are occupied and adding more substrate finds no vacant sites, so the curve inevitably flattens. Doubling the enzyme concentration: doubling $[E]_T$ doubles $V_{max}$; $K_m=(k_{-1}+k_{cat})/k_1$ contains only rate constants and not $[E]_T$, so $K_m$ is unchanged. Numerical verification: with $k_{cat}=50\ \text{s}^{-1}$ and $[E]_T=0.10\ \mu\text{M}$, $V_{max}=5.0\ \mu\text{M/s}$; doubling $[E]_T$ to $0.20\ \mu\text{M}$ gives $V_{max}=10\ \mu\text{M/s}$, while the half-saturation concentration remains the same $K_m$. A common error is treating $K_m$ as a function of “enzyme amount”, or $V_{max}$ as an intrinsic constant of the enzyme — what is intrinsic is $k_{cat}$, whereas $V_{max}$ depends on how much enzyme you added.

## 詳解 2 競爭性可被受質克服、非競爭性不能

競爭性抑制是同一活性位的佔據競賽：抑制劑與受質
不能同時結合，提高 $[S]$ 使受質在競賽中勝出機率上升，
極限下所有酵素都形成 ES 複合物，速率回到原 $V_{max}$。
非競爭性抑制劑結合在別處並使酵素失活，該酵素分子
無論受質多高都不工作，有效 $[E]_T$ 被永久（在抑制劑
存在期間）削減，所以 $V_{max}$ 下降且無法靠加受質恢復。
數值對照：$V_{max}=100$、$K_m=0.5\ \text{mM}$；
競爭性使表觀 $K_m$ 升至 $1.5\ \text{mM}$，在 $[S]=15\ \text{mM}$ 時
$v=100\times15/16.5\approx90.9$，接近上限；
非競爭性使 $V_{max}$ 降至 50，同樣 $[S]$ 下
$v=50\times15/15.5\approx48.4$，天花板已被壓低。
藥理意涵：競爭性抑制劑的效力會被體內受質濃度波動影響，
設計時要考慮生理 $[S]$ 相對 $K_m$ 的位置。

Competitive inhibition is an occupancy contest for the same active site: inhibitor and substrate cannot bind simultaneously, so raising $[S]$ increases the probability that the substrate wins the contest, and in the limit all enzymes form ES complexes and the rate returns to the original $V_{max}$. A non-competitive inhibitor binds elsewhere and inactivates the enzyme; that enzyme molecule does not work however high the substrate is, the effective $[E]_T$ is permanently (for as long as the inhibitor is present) reduced, and so $V_{max}$ falls and cannot be restored by adding substrate. Numerical comparison: $V_{max}=100$ and $K_m=0.5\ \text{mM}$; competitive inhibition raises the apparent $K_m$ to $1.5\ \text{mM}$, and at $[S]=15\ \text{mM}$, $v=100\times15/16.5\approx90.9$, close to the ceiling; non-competitive inhibition lowers $V_{max}$ to 50, and at the same $[S]$, $v=50\times15/15.5\approx48.4$ — the ceiling itself has been pressed down. Pharmacological implication: the potency of a competitive inhibitor is affected by fluctuations in the body's substrate concentration, so design must consider where the physiological $[S]$ sits relative to $K_m$.

## 詳解 3 Lineweaver–Burk 交點的讀法

無抑制劑直線：斜率 $K_m/V_{max}$、y 截距 $1/V_{max}$、
x 截距 $-1/K_m$，這是 Lineweaver 1934 與 Burk 1934
提出的線性化。競爭性：$V_{max}$ 不變故 y 截距不變，
斜率變大，線族交於 y 軸。純非競爭性：$K_m$ 不變故
x 截距不變，$V_{max}$ 下降使 y 截距與斜率同比例變大，
線族交於 x 軸。反競爭性：$V_{max}$ 與 $K_m$ 同比例下降，
斜率 $K_m/V_{max}$ 不變，線族互相平行、無交點。
判讀口訣：交 y 軸是競爭、交 x 軸是非競爭、平行是反競爭。
但要記得統計警告：雙倒數放大低 $[S]$ 點的誤差，
交點判讀適合定性，參數數值應以非線性擬合為準。

The line without inhibitor has slope $K_m/V_{max}$, y-intercept $1/V_{max}$ and x-intercept $-1/K_m$; this is the linearisation proposed by Lineweaver (1934) and Burk (1934). Competitive inhibition: $V_{max}$ is unchanged so the y-intercept is unchanged, the slope increases, and the family of lines intersects on the y-axis. Pure non-competitive inhibition: $K_m$ is unchanged so the x-intercept is unchanged, while the fall in $V_{max}$ increases the y-intercept and slope in the same proportion, and the family of lines intersects on the x-axis. Uncompetitive inhibition: $V_{max}$ and $K_m$ fall in the same proportion, the slope $K_m/V_{max}$ is unchanged, and the family of lines is mutually parallel with no intersection. Reading mnemonic: intersecting on the y-axis means competitive, on the x-axis means non-competitive, and parallel means uncompetitive. But remember the statistical warning: double reciprocals amplify the errors of low-$[S]$ points, so intersection reading suits qualitative judgement while parameter values should follow nonlinear fitting.

## 詳解 4 $K_i$ 與 $IC_{50}$ 的區別

$K_i$ 是抑制劑—酵素複合物的解離常數，是分子層級的
固有參數（在給定條件下），不隨 $[S]$ 改變。
$IC_{50}$ 是「使速率降一半所需的抑制劑濃度」，
是實驗條件的函數：競爭性抑制下
$IC_{50}=K_i(1+[S]/K_m)$（Cheng–Prusoff 關係）。
數值例子：$K_i=0.10\ \mu\text{M}$、$K_m=0.5\ \text{mM}$；
實驗在 $[S]=0.5\ \text{mM}$ 時 $IC_{50}=0.10\times2=0.20\ \mu\text{M}$；
改在 $[S]=2.0\ \text{mM}$ 時 $IC_{50}=0.10\times5=0.50\ \mu\text{M}$。
同一抑制劑、同一個 $K_i$，$IC_{50}$ 差 2.5 倍。
因此跨論文比較抑制劑效力時，必須核對各自的 $[S]/K_m$，
或直接比較 $K_i$；只比 $IC_{50}$ 而不看條件是常見的文獻誤讀。

$K_i$ is the dissociation constant of the inhibitor–enzyme complex, an intrinsic molecular-level parameter (under given conditions) that does not change with $[S]$. $IC_{50}$ is “the inhibitor concentration needed to halve the rate” and is a function of the experimental conditions: under competitive inhibition, $IC_{50}=K_i(1+[S]/K_m)$ (the Cheng–Prusoff relationship). Numerical example: $K_i=0.10\ \mu\text{M}$ and $K_m=0.5\ \text{mM}$; in an experiment at $[S]=0.5\ \text{mM}$, $IC_{50}=0.10\times2=0.20\ \mu\text{M}$; changed to $[S]=2.0\ \text{mM}$, $IC_{50}=0.10\times5=0.50\ \mu\text{M}$. The same inhibitor with the same $K_i$ gives $IC_{50}$ values differing by 2.5-fold. Therefore, when comparing inhibitor potency across papers, one must check each study's $[S]/K_m$ or compare $K_i$ directly; comparing only $IC_{50}$ without looking at conditions is a common misreading of the literature.

## 詳解 5 pI 計算邏輯與酸鹼性判斷

pI 定義是淨電荷為零的 pH。隨著 pH 上升，可離子化基團
依 pKa 由低到高逐個去質子化，淨電荷階梯式下降；
淨零的那一段平台，兩端就是相鄰兩個 pKa，
pI 取其平均，因為在中點正負電荷恰好平衡。
含大量 Asp/Glu（酸性側鏈）的蛋白質，在中性 pH 已帶
許多負電，必須降到較酸的 pH 才能把電荷中和，
所以 pI 偏酸（例如胃蛋白酶 pI 約 1–2）；
含大量 Lys/Arg 的蛋白質 pI 偏鹼（例如溶菌酶 pI 約 11）。
實務連結：配方 pH 接近 pI 時溶解度最低、最易聚集，
抗體製劑通常把 pH 設在遠離 pI 的位置；
離子交換層析則利用 pH 相對 pI 決定蛋白質帶正或負電。

pI is defined as the pH at which the net charge is zero. As pH rises, ionisable groups deprotonate one by one in order of pKa from low to high and the net charge falls in steps; the plateau where the net charge is zero is bounded at its two ends by two adjacent pKa values, and pI is their average, because at the midpoint the positive and negative charges exactly balance. A protein rich in Asp/Glu (acidic side chains) already carries much negative charge at neutral pH and must be taken to a more acidic pH to neutralise that charge, so its pI is acidic (for example, pepsin has a pI of about 1–2); a protein rich in Lys/Arg has an alkaline pI (for example, lysozyme has a pI of about 11). Practical connection: when the formulation pH approaches the pI, solubility is lowest and aggregation is most likely, so antibody preparations usually set the pH far from the pI; ion-exchange chromatography, meanwhile, uses the pH relative to the pI to determine whether a protein carries positive or negative charge.

## 詳解 6 疏水峰長度與跨膜判斷

脂質雙層疏水核心厚約 3 nm，$\alpha$-helix 每殘基上升
0.15 nm，跨膜需要約 $3/0.15=20$ 個連續疏水殘基。
所以 22 個殘基的長疏水峰是跨膜螺旋的強證據；
6 個殘基的短峰只夠埋入蛋白質核心或形成表面疏水斑，
不足以跨膜，更可能只是核心摺疊的一部分。
判讀時還要看峰的兩側：跨膜螺旋常被帶正電的 Lys/Arg
「夾住」（positive-inside rule），且窗口大小會影響峰形——
窗口太小雜訊多，太大會把短峰抹平，報告應註明窗口與量表。
真實例子：G 蛋白偶聯受體（GPCR）有 7 段跨膜螺旋，
疏水性圖譜上應出現 7 個長峰，這是序列分析的經典驗證。

The hydrophobic core of the lipid bilayer is about 3 nm thick and an $\alpha$-helix rises 0.15 nm per residue, so crossing the membrane requires about $3/0.15=20$ consecutive hydrophobic residues. A long hydrophobic peak of 22 residues is therefore strong evidence for a transmembrane helix; a short peak of 6 residues is only enough to be buried in the protein core or to form a surface hydrophobic patch, is insufficient to cross the membrane, and is more likely just part of the core fold. Reading must also examine the two sides of the peak: transmembrane helices are often “clamped” by positively charged Lys/Arg residues (the positive-inside rule), and window size affects the peak shape — too small a window gives much noise, too large a window flattens short peaks away, so reports should state the window and the scale. Real example: G protein-coupled receptors (GPCRs) have 7 transmembrane helices, so their hydrophobicity profiles should show 7 long peaks, a classic validation in sequence analysis.

## 詳解 7 GC 含量與 $T_m$、引子設計

G–C 三條氫鍵、A–T 兩條，且 GC 堆疊作用較強，
所以同長 DNA 中 GC 70% 的 $T_m$ 明顯高於 GC 30% 的。
以 Wallace 法則估算 20-mer：GC 30% 即 6 個 GC、14 個 AT，
$T_m=4\times6+2\times14=52^{\circ}\text{C}$；
GC 70% 即 14 個 GC、6 個 AT，
$T_m=4\times14+2\times6=68^{\circ}\text{C}$，相差 $16^{\circ}\text{C}$。
引子設計利用這一點：目標 $T_m$ 通常 58–62°C、GC 含量
40–60%、3' 端避免過強 GC 夾（GC clamp 過強易非特異結合）、
一對引子的 $T_m$ 差不超過約 $2^{\circ}\text{C}$，
退火溫度設在較低 $T_m$ 以下約 $5^{\circ}\text{C}$。
$T_m$ 不是 DNA 的固有常數：鹽濃度、甲醯胺、錯配都會改變它，
報告數值必須附條件。

G–C pairs have three hydrogen bonds and A–T pairs two, and GC stacking interactions are stronger, so among DNA molecules of the same length the one with 70% GC has a markedly higher $T_m$ than the one with 30% GC. Estimating a 20-mer with the Wallace rule: 30% GC means 6 GC and 14 AT bases, giving $T_m=4\times6+2\times14=52^{\circ}\text{C}$; 70% GC means 14 GC and 6 AT bases, giving $T_m=4\times14+2\times6=68^{\circ}\text{C}$, a difference of $16^{\circ}\text{C}$. Primer design exploits this: the target $T_m$ is usually 58–62°C, GC content 40–60%, an excessively strong GC clamp at the 3' end is avoided (too strong a GC clamp readily causes non-specific binding), the $T_m$ difference within a primer pair should not exceed about $2^{\circ}\text{C}$, and the annealing temperature is set about $5^{\circ}\text{C}$ below the lower $T_m$. $T_m$ is not an intrinsic constant of DNA: salt concentration, formamide and mismatches all change it, so reported values must be accompanied by their conditions.

## 詳解 8 限制酶片段數與電泳條帶

環狀 DNA 切 $n$ 個位點產生 $n$ 個片段：切第一刀只是把環
打開成線性，切第二刀才分出第一個片段，依此類推，
3 個位點得 3 個片段。線性 DNA 切 $n$ 個位點產生
$n+1$ 個片段，3 個位點得 4 個片段。
電泳條帶數可能少於片段數，原因有三：一是兩個片段
長度相近而共遷移（co-migration）成一條帶；
二是小片段跑出膠外或染色太弱看不見；
三是部分消化（partial digest）產生額外的大片段條帶。
驗證原則：所有片段長度總和必須等於原 DNA 長度，
條帶亮度大致正比於片段質量（長度乘以莫耳數）；
總和對不上就代表判讀或消化有問題。

Cutting circular DNA at $n$ sites produces $n$ fragments: the first cut merely opens the circle into a linear molecule, the second cut separates out the first fragment, and so on, so 3 sites give 3 fragments. Cutting linear DNA at $n$ sites produces $n+1$ fragments, so 3 sites give 4 fragments. The number of electrophoresis bands can be fewer than the number of fragments for three reasons: first, two fragments of similar length co-migrate into a single band; second, a small fragment runs off the gel or stains too weakly to be seen; third, a partial digest produces additional large-fragment bands. Verification principle: the sum of all fragment lengths must equal the length of the original DNA, and band brightness is roughly proportional to fragment mass (length multiplied by molar amount); if the sum does not add up, the reading or the digest has a problem.

## 詳解 9 陰性對照異常與數據可信度

陰性對照（無酵素或熱失活酵素）出現明顯黃色，
代表 pNPP 在鹼性緩衝液中自發水解、或試劑被污染、
或比色皿／孔盤有背景吸收。速率量測必須扣除背景：
淨速率等於樣本斜率減對照斜率。
若背景速率與酵素催化速率同數量級，尤其在低 $[S]$ 組別，
信噪比太差，算出的 $K_m$ 會被系統性扭曲，不可直接採信；
應先排查原因（緩衝液 pH 過高、溫度過高、受質存放過久），
重做實驗而非硬算。陽性對照的作用互補：已知活性的
標準酵素若無反應，代表系統本身失效，整批數據作廢。
對照不是裝飾，它們決定數據能不能用——這是實驗報告
Methods 與 Discussion 必須交代的邏輯。

A clearly yellow negative control (no enzyme, or heat-inactivated enzyme) indicates that pNPP is hydrolysing spontaneously in the alkaline buffer, that a reagent is contaminated, or that the cuvette or well plate has background absorbance. Rate measurements must subtract the background: the net rate equals the sample slope minus the control slope. If the background rate is of the same order of magnitude as the enzyme-catalysed rate, especially in the low-$[S]$ groups, the signal-to-noise ratio is too poor and the calculated $K_m$ will be systematically distorted and cannot be trusted directly; the cause should be investigated first (buffer pH too high, temperature too high, substrate stored too long) and the experiment repeated rather than calculated through regardless. The positive control plays the complementary role: if a standard enzyme of known activity shows no reaction, the system itself has failed and the whole batch of data is void. Controls are not decoration — they decide whether data can be used at all, and this is the logic the lab report's Methods and Discussion must spell out.

## 詳解 10 單一酵素值不足以診斷的原因

同一酵素可來自多個組織、升高可有多種機制：
ALP 來自肝膽管、成骨細胞、腸道與胎盤；
升高可能是膽道阻塞（合成增加並釋入血）、
骨骼生長或修復、懷孕、或藥物誘導。
單一數值無法區分來源，需要酵素組合（ALP 配 GGT
區分肝源與骨源）、同工酶分析、臨床脈絡
（年齡、症狀、藥物史）與影像證據。
同理，AST 升高可來自肝、心肌或骨骼肌，
要靠 ALT、CK 與病史縮小範圍。
工程類比：單一感測器讀數不能定位故障，
需要多感測器融合與系統模型；臨床判讀的
「酵素組合加脈絡」正是同一原則。
問題集臨床題的滿分答案，必然寫出至少兩個鑑別方向
與下一步檢查，而不是只寫一個診斷名詞。

The same enzyme can come from several tissues and its elevation can have several mechanisms: ALP comes from the hepatobiliary ducts, osteoblasts, the intestine and the placenta; its elevation may reflect biliary obstruction (increased synthesis and release into the blood), bone growth or repair, pregnancy, or drug induction. A single value cannot distinguish the source; what is needed is an enzyme combination (ALP paired with GGT to distinguish hepatic from bone origin), isoenzyme analysis, clinical context (age, symptoms, medication history) and imaging evidence. Likewise, elevated AST can come from the liver, cardiac muscle or skeletal muscle, and ALT, CK and the medical history are needed to narrow the range. Engineering analogy: a single sensor reading cannot localise a fault — multi-sensor fusion and a system model are required; the clinical reading of “enzyme combination plus context” is exactly the same principle. A full-mark answer to the clinical question in the problem set will necessarily set out at least two differential directions and the next investigations, rather than writing only a single diagnostic label.

## 評分標準 Rubric（自查用）

| 項目 | 滿分表現 | 常見扣分 |
|---|---|---|
| 計算步驟 | 公式、代入、單位、結果四者齊全 | 只給答案、單位缺失或錯誤 |
| 圖形判讀 | 斜率與截距變化都指出並解釋 | 只寫抑制類型名稱無證據 |
| 機制解釋 | 用結合位置與佔據邏輯說明 | 背誦結論、因果倒置 |
| 實驗報告 | 對照齊全、原始數據附上、誤差討論 | 無對照、只貼圖無數字 |
| 論文論證 | 結構→功能→應用每步有引用 | 只有應用宣稱、無分子機制 |
| 文件管理 | 命名正確、格式一致、清單全勾 | 檔名錯誤、引用格式混雜 |

## 交件前最後檢查

- [ ] 問題集五部分齊全，分數分配 20/30/20/15/15 對應作答
  The problem set's five parts are complete, answered in correspondence with the mark allocation 20/30/20/15/15.
- [ ] 每道計算題有公式、代入、單位與合理性檢查
  Every calculation question has its formula, substitution, units and a plausibility check.
- [ ] 實驗報告七個章節齊全，Lineweaver–Burk 圖有軸標籤
  The lab report's seven sections are complete, and the Lineweaver–Burk plot has axis labels.
- [ ] 抑制類型判定附斜率／截距證據，$K_i$ 有計算過程
  The inhibition-type judgement is accompanied by slope/intercept evidence, and $K_i$ has a shown calculation process.
- [ ] 論文 1000 字、四選一題目明確、至少 5 篇 Vancouver 引用
  The essay is 1000 words, the chosen one-of-four topic is clear, and there are at least 5 Vancouver-style citations.
- [ ] 論文分子圖有圖說，且在正文中被引用討論
  The essay's molecular diagrams have captions and are cited and discussed in the main text.
- [ ] 檔名符合 W02_[Type]_[StudentID].ext
  The file name conforms to W02_[Type]_[StudentID].ext.
- [ ] 提交清單四項全部勾選後才上傳
  Upload only after all four items on the submission checklist have been ticked.

本週三份交付物的共同主線只有一句話：
生物分子的結構決定它能結合甚麼、以多快速度催化、
在甚麼條件下失效，而工程師的工作是把這些定量關係
變成感測器、藥物與治療設計。計算題驗證你會不會算，
實驗報告驗證你能不能量，論文驗證你能不能論證——
三者合起來，才是 BMED1207 / BMED2301 本週要建立的能力。

The three deliverables this week share a single common thread: a biomolecule's structure determines what it can bind, how fast it catalyses, and under what conditions it fails, and the engineer's job is to turn these quantitative relationships into sensors, drugs and therapeutic designs. The calculation questions verify whether you can calculate, the lab report verifies whether you can measure, and the essay verifies whether you can argue — together, the three are the capability that BMED1207 / BMED2301 sets out to build this week.
