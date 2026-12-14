# Week 2 Code Lab — Biomolecules & Biochemistry（生物分子與生物化學程式實驗）

> 課程身份：BMED1207 / BMED2301，Phase 1 Life Sciences，Week 2。
> 本文件是 code lab（程式實驗手冊），不是純筆記：Lab 1 用 Python 分析
> enzyme kinetics（酶動力學）、inhibition（抑制）與 clinical enzymology
> （臨床酶學）；Lab 2 分析 amino acid（胺基酸）電荷、protein sequence
> （蛋白質序列）、分子量、等電點、疏水性與鐮狀細胞突變。
> 所有程式碼均為可閱讀、可自行在課堂環境重現的範例；閱讀時先理解
> 模型假設，再看函數，否則很容易把擬合數字誤當成生物學真相。

> Course identity: BMED1207 / BMED2301, Phase 1 Life Sciences, Week 2. This document is a code lab manual, not plain notes: Lab 1 uses Python to analyse enzyme kinetics, inhibition and clinical enzymology; Lab 2 analyses amino acid charge, protein sequence, molecular weight, isoelectric point, hydrophobicity and the sickle cell mutation. All code is readable example code that you can reproduce yourself in the classroom environment; when reading, first understand the model assumptions, then look at the functions, otherwise it is very easy to mistake fitted numbers for biological truth.


## 學習目標 Learning Objectives

完成本週後，你應該能夠：

After completing this week, you should be able to:


1. 用 Michaelis-Menten 方程由 substrate concentration（底物濃度）
   預測 initial velocity（初速率），並解釋 $V_{max}$ 與 $K_m$。

   Use the Michaelis-Menten equation to predict the initial velocity from the substrate concentration, and explain $V_{max}$ and $K_m$.

2. 用 nonlinear regression（非線性迴歸）擬合實驗數據，報告參數與
   standard error（標準誤差），而不是只報一個點估計。

   Use nonlinear regression to fit experimental data and report the parameters together with their standard errors, rather than reporting only a point estimate.

3. 區分 competitive、non-competitive、uncompetitive 三種抑制，
   並由 apparent $V_{max}$、apparent $K_m$ 的變化反推機制。

   Distinguish the three kinds of inhibition — competitive, non-competitive and uncompetitive — and infer the mechanism backwards from the changes in apparent $V_{max}$ and apparent $K_m$.

4. 計算 turnover number $k_{cat}$ 與 catalytic efficiency
   $k_{cat}/K_m$，並知道 diffusion limit（擴散極限）約
   $10^8$–$10^9\ \mathrm{M^{-1}s^{-1}}$ 的意義。

   Calculate the turnover number $k_{cat}$ and the catalytic efficiency $k_{cat}/K_m$, and know the meaning of the diffusion limit of about $10^8$–$10^9\ \mathrm{M^{-1}s^{-1}}$.

5. 把 serum enzyme activity（血清酶活性，U/L）放回 reference range
   （參考範圍）解讀，並用 pattern（組合模式）而非單一數值思考。

   Place serum enzyme activity (U/L) back into its reference range to interpret it, and think in terms of patterns rather than single values.

6. 由序列計算 molecular weight（分子量）、isoelectric point
   （等電點 pI）與 GRAVY 疏水性，理解 Glu→Val 單點突變如何
   造成 sickle cell disease（鐮狀細胞病）的聚合傾向。

   Calculate molecular weight, isoelectric point (pI) and GRAVY hydrophobicity from a sequence, and understand how the single Glu→Val point mutation causes the aggregation tendency in sickle cell disease.

7. 指出常見程式陷阱：整數電荷近似、每殘基重複計入 termini
   （末端基團）、Lineweaver-Burk 倒數轉換扭曲誤差權重。

   Point out common programming traps: the integer-charge approximation, counting the termini repeatedly for every residue, and the Lineweaver-Burk reciprocal transformation distorting the error weighting.


## 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| substrate | 底物 | 被酶轉化的分子，濃度記作 $[S]$ |
| enzyme | 酶／酵素 | 降低活化能的蛋白質催化劑 |
| initial velocity | 初速率 | 反應早期、底物幾乎未消耗時的速率 $v_0$ |
| maximum velocity | 最大速率 | 酶被底物飽和時的速率上限 $V_{max}$ |
| Michaelis constant | 米氏常數 | $v=V_{max}/2$ 時的底物濃度 $K_m$ |
| turnover number | 轉換數 | 每個酶分子每秒轉化的底物數 $k_{cat}$ |
| catalytic efficiency | 催化效率 | $k_{cat}/K_m$，比較酶與底物配對的指標 |
| inhibitor | 抑制劑 | 降低酶活性的分子，濃度記作 $[I]$ |
| inhibition constant | 抑制常數 | $K_i$ 越小，抑制劑結合越緊 |
| competitive inhibition | 競爭性抑制 | 與底物爭同一活性位 |
| non-competitive inhibition | 非競爭性抑制 | 結合別位、降低有效酶量 |
| uncompetitive inhibition | 反競爭性抑制 | 只結合 ES 複合物 |
| amino acid | 胺基酸 | 蛋白質的單體，共 20 種標準型 |
| side chain | 側鏈 | 決定胺基酸性質的 R 基 |
| peptide bond | 肽鍵 | 連接殘基、形成時失去一分子水 |
| isoelectric point | 等電點 | 淨電荷為零時的 pH，即 pI |
| hydrophobicity | 疏水性 | 避水的傾向，GRAVY 為其平均指標 |
| reference range | 參考範圍 | 健康人群血清酶活性的常見區間 |
| nonlinear regression | 非線性迴歸 | 直接擬合曲線而非倒數直線的方法 |
| steady state | 穩態 | ES 複合物濃度近似不變的假設 |

## 5 個核心心智模型

### 模型 1：飽和曲線——酶是有限的機器（Michaelis 1913；Menten 1913）

- 學者與年份：Michaelis 1913 與 Menten 1913 提出速率方程；
  Briggs 1925 與 Haldane 1930 以 steady-state 假設重新推導。

  Scholars and years: Michaelis (1913) and Menten (1913) proposed the rate equation; Briggs (1925) and Haldane (1930) re-derived it using the steady-state assumption.

- 機制：酶分子數目有限。低 $[S]$ 時多數酶閒置，速率近乎與
  $[S]$ 成正比；高 $[S]$ 時所有酶忙碌，速率趨向 $V_{max}$ 平台。
  $K_m$ 是半飽和濃度，不是「結合親和力的純量度」。

  Mechanism: the number of enzyme molecules is finite. At low $[S]$ most enzymes are idle and the rate is almost proportional to $[S]$; at high $[S]$ all enzymes are busy and the rate approaches the $V_{max}$ plateau. $K_m$ is the half-saturation concentration, not a pure measure of binding affinity.

- BME 應用：biosensor（生物感測器）設計要把工作濃度放在曲線
  陡峭段才靈敏；若感測器在 $[S]\gg K_m$ 區間，濃度變化幾乎
  不改變訊號。

  BME application: in biosensor design the working concentration must be placed on the steep part of the curve to be sensitive; if the sensor operates in the $[S]\gg K_m$ region, changes in concentration hardly change the signal.

- 具體數字：$V_{max}=100\ \mu\mathrm{mol/min}$、$K_m=5$ mM 時，
  $[S]=5$ mM 給出 $v=50$；$[S]=50$ mM 只給出 $v\approx90.9$，
  濃度增 10 倍，速率只增約 1.8 倍。

  Concrete numbers: with $V_{max}=100\ \mu\mathrm{mol/min}$ and $K_m=5$ mM, $[S]=5$ mM gives $v=50$; $[S]=50$ mM gives only $v\approx90.9$ — a 10-fold increase in concentration increases the rate only about 1.8-fold.


### 模型 2：抑制是「改參數」而非「關開關」（Lineweaver 1934；Burk 1934）

- 學者與年份：Lineweaver 1934 與 Burk 1934 的雙倒數圖讓抑制
  型態在圖上可分辨，至今仍是教學與診斷思維工具。

  Scholars and years: the double-reciprocal plot of Lineweaver (1934) and Burk (1934) made inhibition types distinguishable on a graph, and it remains a tool for teaching and diagnostic thinking to this day.

- 機制：competitive 抑制令 apparent $K_m$ 上升、$V_{max}$ 不變，
  因為加足底物可「搶回」活性位；non-competitive 令 apparent
  $V_{max}$ 下降、$K_m$ 不變；uncompetitive 兩者同降。

  Mechanism: competitive inhibition raises the apparent $K_m$ while $V_{max}$ is unchanged, because adding enough substrate can win back the active site; non-competitive inhibition lowers the apparent $V_{max}$ while $K_m$ is unchanged; uncompetitive inhibition lowers both.

- BME 應用：drug design（藥物設計）中 statin 類藥物競爭性抑制
  HMG-CoA reductase；判讀抑制型態決定能否以提高底物逆轉。

  BME application: in drug design, statin drugs competitively inhibit HMG-CoA reductase; reading the inhibition type determines whether it can be reversed by raising the substrate.

- 具體數字：$[I]=10$、$K_i=5$ 時因子 $(1+[I]/K_i)=3$：
  competitive 使 $K_m$ 由 5 變 15 mM；non-competitive 使
  $V_{max}$ 由 100 變 33.3 $\mu\mathrm{mol/min}$（不是 55，
  這是原稿預期輸出的錯誤，見 Lab 1 更正說明）。

  Concrete numbers: with $[I]=10$ and $K_i=5$, the factor $(1+[I]/K_i)=3$: competitive inhibition changes $K_m$ from 5 to 15 mM; non-competitive inhibition changes $V_{max}$ from 100 to 33.3 $\mu\mathrm{mol/min}$ (not 55; that was an error in the original draft's expected output — see the Lab 1 correction note).


### 模型 3：效率有物理天花板（Fischer 1894；Koshland 1958）

- 學者與年份：Fischer 1894 提出 lock-and-key（鎖鑰模型）；
  Koshland 1958 提出 induced fit（誘導契合），強調酶會變形。

  Scholars and years: Fischer (1894) proposed the lock-and-key model; Koshland (1958) proposed induced fit, emphasising that the enzyme changes shape.

- 機制：$k_{cat}/K_m$ 衡量低底物濃度下酶「找到並轉化」底物的
  效率；上限由分子擴散相遇速率決定，約 $10^8$–$10^9$
  $\mathrm{M^{-1}s^{-1}}$，稱為 catalytic perfection。

  Mechanism: $k_{cat}/K_m$ measures how efficiently the enzyme finds and converts substrate at low substrate concentration; its upper limit is set by the rate of molecular diffusion encounters, about $10^8$–$10^9$ $\mathrm{M^{-1}s^{-1}}$, called catalytic perfection.

- BME 應用：enzyme replacement therapy（酶替代療法）與
  體外診斷試劑選酶時，$k_{cat}/K_m$ 比單看 $k_{cat}$ 更能預測
  低濃度檢體的反應速度。

  BME application: when choosing enzymes for enzyme replacement therapy and in-vitro diagnostic reagents, $k_{cat}/K_m$ predicts the reaction speed for low-concentration specimens better than $k_{cat}$ alone.

- 具體數字：carbonic anhydrase 的 $k_{cat}\approx6\times10^5$
  $\mathrm{s^{-1}}$、$K_m\approx26$ mM，比值約
  $2.3\times10^7\ \mathrm{M^{-1}s^{-1}}$；acetylcholinesterase
  約 $1.4\times10^4/9\times10^{-6}\approx1.6\times10^9$，
  已貼近擴散極限，數字若再高出一個數量級應先懷疑量測條件。

  Concrete numbers: carbonic anhydrase has $k_{cat}\approx6\times10^5$ $\mathrm{s^{-1}}$ and $K_m\approx26$ mM, giving a ratio of about $2.3\times10^7\ \mathrm{M^{-1}s^{-1}}$; acetylcholinesterase is about $1.4\times10^4/9\times10^{-6}\approx1.6\times10^9$, already close to the diffusion limit, and if a number were another order of magnitude higher one should first suspect the measurement conditions.


### 模型 4：序列決定電荷與溶解行為（Pauling 1951；Anfinsen 1973）

- 學者與年份：Pauling 1951 描述 $\alpha$-helix 與 $\beta$-sheet
  的氫鍵幾何；Anfinsen 1973 證明序列本身含摺疊資訊。

  Scholars and years: Pauling (1951) described the hydrogen-bond geometry of the $\alpha$-helix and $\beta$-sheet; Anfinsen (1973) proved that the sequence itself contains the folding information.

- 機制：每個可電離基團的電荷隨 pH 與其 $pK_a$ 的相對位置
  連續變化（Henderson-Hasselbalch），不是整數跳變；淨電荷為
  零的 pH 是 pI，pI 附近蛋白質溶解度最低、最易沉澱。

  Mechanism: the charge of each ionisable group changes continuously with pH relative to its $pK_a$ (Henderson-Hasselbalch), not in integer jumps; the pH at which the net charge is zero is the pI, and near the pI a protein's solubility is lowest and it precipitates most easily.

- BME 應用：isoelectric focusing（等電聚焦）、蛋白質純化緩衝液
  選擇、藥物蛋白 formulation（劑型）都要避開或利用 pI。

  BME application: isoelectric focusing, choice of protein-purification buffers, and formulation of protein drugs all need either to avoid or to exploit the pI.

- 具體數字：Asp 側鏈 $pK_a\approx3.86$，在 pH 7.4 幾乎完全
  去質子化帶 $-1$；His 側鏈 $pK_a\approx6.0$，在 pH 7.4 只有
  約 4% 質子化，這正是 His 常作生理 pH 感測殘基的原因。

  Concrete numbers: the Asp side chain has $pK_a\approx3.86$ and at pH 7.4 is almost completely deprotonated, carrying $-1$; the His side chain has $pK_a\approx6.0$ and at pH 7.4 is only about 4% protonated, which is exactly why His often serves as a physiological-pH-sensing residue.


### 模型 5：單點突變、表面化學與聚合（Ingram 1956）

- 學者與年份：Ingram 1956 證明鐮狀細胞血紅蛋白與正常型只差
  一個胺基酸，是 molecular disease（分子病）概念的起點。

  Scholars and years: Ingram (1956) proved that sickle cell haemoglobin differs from the normal form by only one amino acid, the starting point of the molecular disease concept.

- 機制：$\beta$-globin 第 6 位 Glu（親水、帶負電）換成 Val
  （疏水）後，去氧血紅蛋白表面出現疏水斑塊，分子間黏附成
  纖維，紅細胞變形為鐮狀。

  Mechanism: when residue 6 of $\beta$-globin, Glu (hydrophilic, negatively charged), is replaced by Val (hydrophobic), a hydrophobic patch appears on the surface of deoxygenated haemoglobin, molecules adhere to one another into fibres, and red cells deform into a sickle shape.

- BME 應用：point-of-care 基因檢測、CRISPR 基因治療（如
  exagamglogene autotemcel 的臨床路徑）都源於這單一殘基差異；
  亦提醒我們 GRAVY 這類全序列平均會稀釋局部斑塊訊號。

  BME application: point-of-care genetic testing and CRISPR gene therapy (such as the clinical pathway of exagamglogene autotemcel) both stem from this single-residue difference; it also reminds us that whole-sequence averages such as GRAVY dilute the signal of a local patch.

- 具體數字：Glu 殘基質量比 Val 重約 30 Da；N 端 20 殘基的
  平均疏水性由約 $-0.34$ 升至約 $-0.02$，全長平均變化卻很小，
  說明「位置」比「平均」重要。

  Concrete numbers: a Glu residue is about 30 Da heavier than Val; the mean hydrophobicity of the N-terminal 20 residues rises from about $-0.34$ to about $-0.02$, yet the full-length average changes very little, showing that position matters more than the average.


## 3 個根本分歧

### 分歧 1：$K_m$ 是否等於結合親和力？

- 正方最強論證：在 rapid equilibrium 假設下 $K_m\approx K_d$，
  課堂與藥廠篩選常把低 $K_m$ 解讀為「結合緊」，操作簡單。

  Strongest argument for: under the rapid-equilibrium assumption $K_m\approx K_d$, and in teaching and pharmaceutical screening a low $K_m$ is often interpreted as tight binding, which is operationally simple.

- 反方最強論證：Briggs 1925 與 Haldane 1930 的穩態推導顯示
  $K_m=(k_{-1}+k_{cat})/k_1$，含催化步驟；$k_{cat}$ 大時
  $K_m$ 可遠大於 $K_d$，兩者不可混為一談。

  Strongest argument against: the steady-state derivation of Briggs (1925) and Haldane (1930) shows $K_m=(k_{-1}+k_{cat})/k_1$, which contains the catalytic step; when $k_{cat}$ is large, $K_m$ can be far larger than $K_d$, and the two must not be conflated.

- 意義：寫報告時應說「表觀半飽和濃度」，若要談親和力需另測
  $K_d$；感測器與藥物劑量推算用錯定義會差一個數量級。

  Significance: in reports one should say apparent half-saturation concentration; to talk about affinity one must measure $K_d$ separately; using the wrong definition in sensor and drug-dose calculations can be off by an order of magnitude.


### 分歧 2：Lineweaver-Burk 圖應否繼續用於求參數？

- 正方最強論證：Lineweaver 1934 與 Burk 1934 的直線圖一眼
  分辨抑制型態（交點在軸上或軸外），教學與快速診斷無可替代。

  Strongest argument for: the straight-line plot of Lineweaver (1934) and Burk (1934) distinguishes inhibition types at a glance (intercepts on or off the axes), and is irreplaceable for teaching and rapid diagnosis.

- 反方最強論證：倒數轉換把低速率點的誤差放大並賦予過大權重，
  由直線斜率求 $K_m$ 有系統偏差；現代統計主張直接非線性擬合。

  Strongest argument against: the reciprocal transformation amplifies the errors of low-rate points and gives them excessive weight, so obtaining $K_m$ from the line's slope is systematically biased; modern statistics advocates fitting nonlinearly and directly.

- 意義：本 lab 兩者都算，但以 nonlinear fit 為正式結果、
  雙倒數圖只作型態判讀；這正是「圖像思維」與「估計精度」
  分工的範例。

  Significance: this lab computes both, but takes the nonlinear fit as the formal result and the double-reciprocal plot only for reading the pattern; this is exactly an example of the division of labour between pictorial thinking and estimation precision.


### 分歧 3：由序列預測結構，簡單傾向分數夠不夠？

- 正方最強論證：Chou 1974 與 Fasman 1974 的 propensity
  （傾向）統計只需序列、計算即時，對教學與粗篩選足夠。

  Strongest argument for: the propensity statistics of Chou (1974) and Fasman (1974) need only the sequence, compute instantly, and are sufficient for teaching and coarse screening.

- 反方最強論證：二級結構取決於三維環境與長程作用；同一殘基
  在不同蛋白中可屬螺旋或片層，傾向分數準確率遠不及現代
  深度學習預測（如 AlphaFold 系列）與實驗結構。

  Strongest argument against: secondary structure depends on the three-dimensional environment and long-range interactions; the same residue can belong to a helix or a sheet in different proteins, and propensity-score accuracy falls far short of modern deep-learning prediction (such as the AlphaFold family) and experimental structures.

- 意義：Lab 2 的 helix/sheet 分數只能作假設生成器；做 BME
  設計決策（例如突變是否破壞螺旋）必須再查實驗結構或高精度
  預測，不可把百分比當量測值。

  Significance: the helix/sheet scores in Lab 2 can only serve as a hypothesis generator; BME design decisions (for example whether a mutation breaks a helix) must further check experimental structures or high-accuracy predictions, and percentages must not be treated as measured values.


## 10 個深度問題

1. 為什麼 $[S]=K_m$ 時 $v=V_{max}/2$ 是定義而非巧合？若把
   $[S]$ 提高到 $10K_m$，速率只到 $V_{max}$ 的幾分之幾？

   Why is $v=V_{max}/2$ when $[S]=K_m$ a definition rather than a coincidence? If $[S]$ is raised to $10K_m$, to what fraction of $V_{max}$ does the rate reach?

2. $V_{max}$ 隨酶總量改變、$K_m$（理想情況下）不隨酶量改變，
   為什麼？這對比較兩份不同稀釋倍數的檢體有何啟示？

   $V_{max}$ changes with the total amount of enzyme while $K_m$ (under ideal conditions) does not change with enzyme amount — why? What does this imply for comparing two specimens with different dilution factors?

3. Competitive 抑制下加足底物可恢復速率，non-competitive
   為何不能？用 apparent 參數與分子圖像各解釋一次。

   Under competitive inhibition adding enough substrate can restore the rate; why can it not under non-competitive inhibition? Explain once using apparent parameters and once using the molecular picture.

4. $[I]=10$、$K_i=5$ 時三種抑制的 apparent 參數各是多少？
   原稿把 non-competitive 的 $V_{max}$ 寫成 55.21，錯在哪？

   With $[I]=10$ and $K_i=5$, what are the apparent parameters for each of the three kinds of inhibition? The original draft wrote the non-competitive $V_{max}$ as 55.21 — where is the error?

5. $k_{cat}/K_m$ 超過 $10^9\ \mathrm{M^{-1}s^{-1}}$ 時應先
   懷疑什麼？「催化完美」是否意味酶不能再被工程改良？

   When $k_{cat}/K_m$ exceeds $10^9\ \mathrm{M^{-1}s^{-1}}$, what should one suspect first? Does catalytic perfection mean the enzyme can no longer be improved by engineering?

6. 為什麼倒數轉換會扭曲誤差權重？哪個數據點在 Lineweaver-
   Burk 圖上槓桿最大，實驗設計上如何減輕？

   Why does the reciprocal transformation distort the error weighting? Which data point has the greatest leverage on a Lineweaver-Burk plot, and how can experimental design reduce this?

7. Asp 在 pH 1、7、13 的淨電荷各是多少？為什麼原稿表格把
   Asp 在 pH 1 寫成 0、Tyr 在 pH 7 寫成 +1 都是錯的？

   What is the net charge of Asp at pH 1, 7 and 13 respectively? Why are both of the original draft table's entries — Asp as 0 at pH 1 and Tyr as +1 at pH 7 — wrong?

8. 計算 pI 時為什麼 termini 只能各計一次？把每個殘基都當
   自由胺基酸求和會把 pI 推向哪個方向？

   When calculating pI, why can the termini each be counted only once? In which direction would summing every residue as if it were a free amino acid push the pI?

9. Glu6→Val 只令全長 GRAVY 微升，為何仍致病？局部疏水斑塊
   與全序列平均的差別說明了什麼設計原則？

   Glu6→Val raises the full-length GRAVY only slightly, so why does it still cause disease? What design principle does the difference between a local hydrophobic patch and a whole-sequence average illustrate?

10. AST 250 U/L、ALT 45 U/L、CK 500 U/L 的組合指向什麼？
    為什麼單一酶升高不能確診，pattern 思維如何避免誤判？

   What does the combination AST 250 U/L, ALT 45 U/L and CK 500 U/L point to? Why can a single raised enzyme not make a diagnosis, and how does pattern thinking avoid misjudgement?


## 全局圖像：本週兩個 Lab 的關係

```mermaid
mindmap
  root((Week 2 Biomolecules))
    Lab 1 Kinetics
      Michaelis Menten
      Inhibition types
      Catalytic efficiency
      Clinical enzymes
    Lab 2 Sequence
      Amino acid charge
      Molecular weight
      Isoelectric point
      Hydrophobicity
    BME links
      Biosensors
      Drug design
      Diagnostics
      Gene therapy
```

```mermaid
flowchart TD
  A[測量初速率 v] --> B[改變底物濃度 S]
  B --> C[非線性擬合]
  C --> D[得到 Vmax 與 Km]
  D --> E{加入抑制劑}
  E --> F[Km 上升 競爭性]
  E --> G[Vmax 下降 非競爭性]
  E --> H[兩者下降 反競爭性]
```

上圖是 Lab 1 的判讀流程：先擬合、後比較 apparent 參數，
不要只看單一速率點就下抑制型態的結論。

The figure above is the reading workflow for Lab 1: fit first, then compare the apparent parameters; do not conclude the inhibition type from a single rate point alone.


## Deep Dive 1 酶動力學方程與非線性擬合 Enzyme Kinetics Fitting

### 雙語講解 Bilingual Explanation

Enzyme kinetics（酶動力學）研究反應速率如何隨底物、抑制劑與
酶量改變。核心方程由 Michaelis 1913 與 Menten 1913 提出，
Briggs 1925 與 Haldane 1930 以 steady-state（穩態）假設
——ES 複合物濃度近似不變——重新推導，適用於初速率量測：
反應早期底物消耗少、產物抑制可忽略。記住三個量：$v$ 是
速率、$V_{max}$ 是飽和上限、$K_m$ 是半飽和濃度。

Enzyme kinetics studies how reaction rate changes with substrate, inhibitor and enzyme amount. The core equation was proposed by Michaelis (1913) and Menten (1913), and Briggs (1925) and Haldane (1930) re-derived it under the steady-state assumption — the ES complex concentration is approximately constant — applicable to initial-velocity measurement: early in the reaction little substrate is consumed and product inhibition is negligible. Remember three quantities: $v$ is the rate, $V_{max}$ is the saturation ceiling, and $K_m$ is the half-saturation concentration.


### 方程與變量定義 Equation

$$v=\frac{V_{max}[S]}{K_m+[S]}$$

- $v$：initial velocity（初速率），單位如 $\mu\mathrm{mol/min}$。

  $v$: the initial velocity, in units such as $\mu\mathrm{mol/min}$.

- $V_{max}$：maximum velocity，酶全被底物佔據時的速率上限，
  等於 $k_{cat}[E]_T$，故隨酶總量 $[E]_T$ 正比改變。

  $V_{max}$: the maximum velocity, the rate ceiling when the enzyme is fully occupied by substrate, equal to $k_{cat}[E]_T$, so it changes in proportion to the total enzyme amount $[E]_T$.

- $[S]$：substrate concentration（底物濃度），如 mM。

  $[S]$: the substrate concentration, for example in mM.

- $K_m$：Michaelis constant，$v=V_{max}/2$ 時的 $[S]$。

  $K_m$: the Michaelis constant, the $[S]$ at which $v=V_{max}/2$.


數值例：$V_{max}=100$、$K_m=5$ mM、$[S]=2$ mM 時
$v=100\times2/(5+2)\approx28.6\ \mu\mathrm{mol/min}$；
$[S]=5$ mM 時 $v=50$；$[S]=50$ mM 時 $v\approx90.9$。
曲線在 $K_m$ 附近最陡，實驗設計應在 $0.2K_m$–$5K_m$ 布點，
只測高濃度區間將無法分辨 $K_m$。

Numerical example: with $V_{max}=100$, $K_m=5$ mM and $[S]=2$ mM, $v=100\times2/(5+2)\approx28.6\ \mu\mathrm{mol/min}$; at $[S]=5$ mM, $v=50$; at $[S]=50$ mM, $v\approx90.9$. The curve is steepest near $K_m$, so experimental design should place points over $0.2K_m$–$5K_m$; measuring only the high-concentration region cannot resolve $K_m$.


雙倒數形式（Lineweaver 1934；Burk 1934）：

The double-reciprocal form (Lineweaver (1934); Burk (1934)):


$$\frac{1}{v}=\frac{K_m}{V_{max}}\cdot\frac{1}{[S]}+\frac{1}{V_{max}}$$

斜率 $=K_m/V_{max}$、y 截距 $=1/V_{max}$、x 截距 $=-1/K_m$。
它適合看抑制型態，不適合作最終參數估計（見分歧 2）。

The slope is $K_m/V_{max}$, the y-intercept is $1/V_{max}$, and the x-intercept is $-1/K_m$. It is suitable for looking at the inhibition pattern, not for final parameter estimation (see Disagreement 2).


### 程式碼 Code

```python
import numpy as np
from scipy.optimize import curve_fit

def michaelis_menten(S, Vmax, Km):
    """v = Vmax * [S] / (Km + [S]); S in mM, v in umol/min."""
    return Vmax * S / (Km + S)

def fit_kinetics(S, v):
    """Nonlinear fit; returns Vmax, Km and their standard errors."""
    p0 = [v.max() * 1.2, np.median(S)]
    popt, pcov = curve_fit(michaelis_menten, S, v, p0=p0,
                           bounds=([0, 0], [np.inf, np.inf]))
    perr = np.sqrt(np.diag(pcov))
    return popt[0], popt[1], perr[0], perr[1]

def lineweaver_burk(S, v):
    """For pattern diagnosis only; error weighting is distorted."""
    slope, intercept = np.polyfit(1.0 / S, 1.0 / v, 1)
    Vmax = 1.0 / intercept
    return Vmax, slope * Vmax

S_data = np.array([0.5, 1.0, 2.0, 5.0, 10.0, 20.0, 50.0])
rng = np.random.default_rng(42)
v_data = michaelis_menten(S_data, 100, 5) + rng.normal(0, 5, 7)
v_data = np.maximum(v_data, 0.1)
print(fit_kinetics(S_data, v_data))      # near (100, 5, small, small)
print(lineweaver_burk(S_data, v_data))   # similar but less reliable
```

逐行理解：`p0` 給合理初值可避免擬合落入局部最小；
`bounds` 禁止負的 $V_{max}$、$K_m$；`pcov` 對角線平方根是
參數 standard error，報告時寫成 $V_{max}=100\pm1$ 這類形式。
真實案例：glucose oxidase 血糖試紙即利用此曲線，試紙酶量
決定 $V_{max}$（訊號上限），$K_m$ 決定可測血糖範圍；
家用血糖儀在約 2–30 mM 區間需保持可分辨的斜率。

Line-by-line understanding: `p0` giving sensible initial values avoids the fit falling into a local minimum; `bounds` forbids negative $V_{max}$ and $K_m$; the square roots of the diagonal of `pcov` are the parameter standard errors, reported in forms such as $V_{max}=100\pm1$. A real case: glucose-oxidase blood-glucose test strips use exactly this curve — the amount of enzyme on the strip determines $V_{max}$ (the signal ceiling) and $K_m$ determines the measurable glucose range; a home glucose meter must keep a resolvable slope over roughly the 2–30 mM range.


```mermaid
sequenceDiagram
  participant Student
  participant Data
  participant Fit
  Student->>Data: 量測多個 S 的初速率
  Data->>Fit: 傳入 S 與 v 陣列
  Fit->>Fit: 非線性最小二乘
  Fit-->>Student: Vmax Km 與標準誤差
  Student->>Student: 以雙倒數圖檢查型態
```

## Deep Dive 2 三種抑制與 apparent 參數 Enzyme Inhibition

### 雙語講解 Bilingual Explanation

Inhibition（抑制）不是把酶「關掉」，而是系統地改寫 apparent
（表觀）參數。Competitive inhibitor 與底物爭 active site
（活性位）；non-competitive 結合 allosteric site（別位）令
部分酶失效；uncompetitive 只結合 ES 複合物，把它困住。
$K_i$ 是抑制劑解離常數，越小結合越緊。

Inhibition is not switching the enzyme off, but systematically rewriting the apparent parameters. A competitive inhibitor competes with the substrate for the active site; a non-competitive inhibitor binds an allosteric site and inactivates part of the enzyme; an uncompetitive inhibitor binds only the ES complex and traps it. $K_i$ is the inhibitor dissociation constant; the smaller it is, the tighter the binding.


### 方程與變量定義 Equations

Competitive（競爭性）：

Competitive:


$$v=\frac{V_{max}[S]}{K_m\left(1+\frac{[I]}{K_i}\right)+[S]}$$

Non-competitive（非競爭性，純型）：

Non-competitive (pure type):


$$v=\frac{V_{max}/\left(1+\frac{[I]}{K_i}\right)\,[S]}{K_m+[S]}$$

Uncompetitive（反競爭性）：

Uncompetitive:


$$v=\frac{\left(V_{max}/\alpha\right)[S]}{K_m/\alpha+[S]},\quad \alpha=1+\frac{[I]}{K_i}$$

變量：$[I]$ 抑制劑濃度、$K_i$ 抑制常數、$\alpha$ 無因次
放大因子。數值例：$[I]=10$、$K_i=5$ 得 $\alpha=3$。
Competitive：$K_m^{app}=15$ mM、$V_{max}$ 仍 100。
Non-competitive：$V_{max}^{app}=100/3\approx33.3$、$K_m$ 仍 5。
Uncompetitive：$V_{max}^{app}\approx33.3$、$K_m^{app}\approx1.67$。
原稿預期輸出把 non-competitive 的 $V_{max}$ 寫成 55.21，
與其自身公式矛盾，屬應更正的錯誤；用公式手算即可查出。

Variables: $[I]$ is the inhibitor concentration, $K_i$ the inhibition constant, and $\alpha$ a dimensionless amplification factor. Numerical example: $[I]=10$ and $K_i=5$ give $\alpha=3$. Competitive: $K_m^{app}=15$ mM, $V_{max}$ still 100. Non-competitive: $V_{max}^{app}=100/3\approx33.3$, $K_m$ still 5. Uncompetitive: $V_{max}^{app}\approx33.3$, $K_m^{app}\approx1.67$. The original draft's expected output wrote the non-competitive $V_{max}$ as 55.21, contradicting its own formula; this is an error that should be corrected, and hand-calculating with the formula exposes it.


### 程式碼 Code

```python
def apparent_params(kind, Vmax, Km, I, Ki):
    alpha = 1 + I / Ki
    if kind == "competitive":
        return Vmax, Km * alpha
    if kind == "noncompetitive":
        return Vmax / alpha, Km
    if kind == "uncompetitive":
        return Vmax / alpha, Km / alpha
    raise ValueError(kind)

def predict_type(Vmax_c, Km_c, Vmax_i, Km_i, tol=0.1):
    vr, kr = Vmax_i / Vmax_c, Km_i / Km_c
    if abs(vr - 1) < tol and kr > 1 + tol:
        return "Competitive inhibition"
    if abs(kr - 1) < tol and vr < 1 - tol:
        return "Non-competitive inhibition"
    if vr < 1 - tol and kr < 1 - tol:
        return "Uncompetitive inhibition"
    return "Mixed or unclassified inhibition"

for kind in ["competitive", "noncompetitive", "uncompetitive"]:
    print(kind, apparent_params(kind, 100, 5, I=10, Ki=5))
print(predict_type(100, 5, 100, 15))    # Competitive
print(predict_type(100, 5, 33.3, 5))    # Non-competitive
```

真實案例：methotrexate 競爭性抑制 dihydrofolate reductase，
臨床上可用 leucovorin「救援」正常細胞；理解競爭關係才能
理解為何劑量與時序如此關鍵。反之，penicillin 不可逆抑制
細菌 transpeptidase，不屬上述可逆三型，提醒我們模型有邊界。

A real case: methotrexate competitively inhibits dihydrofolate reductase, and clinically leucovorin can be used to rescue normal cells; understanding the competitive relationship is needed to understand why dose and timing are so critical. Conversely, penicillin irreversibly inhibits bacterial transpeptidase and does not belong to the three reversible types above, reminding us that models have boundaries.


```mermaid
stateDiagram-v2
  [*] --> FreeEnzyme
  FreeEnzyme --> ESComplex: binds substrate
  ESComplex --> FreeEnzyme: releases product
  FreeEnzyme --> EIComplex: competitive inhibitor
  ESComplex --> ESIComplex: uncompetitive inhibitor
  EIComplex --> FreeEnzyme: inhibitor leaves
  ESIComplex --> ESComplex: inhibitor leaves
```

## Deep Dive 3 $k_{cat}$、催化效率與擴散極限 Catalytic Efficiency

### 雙語講解 Bilingual Explanation

Turnover number $k_{cat}$ 回答「一個酶分子每秒能做幾次」；
$k_{cat}/K_m$ 回答「底物稀少時酶多有效」。生理底物濃度常在
$K_m$ 附近或以下，故後者更能比較酶的實際表現。Fischer 1894
的鎖鑰圖像與 Koshland 1958 的誘導契合都指向同一事實：
結合與變形共同決定效率。

The turnover number $k_{cat}$ answers how many times one enzyme molecule can act per second; $k_{cat}/K_m$ answers how effective the enzyme is when substrate is scarce. Physiological substrate concentrations are often near or below $K_m$, so the latter better compares enzymes' actual performance. Both the lock-and-key picture of Fischer (1894) and the induced fit of Koshland (1958) point to the same fact: binding and shape change together determine efficiency.


### 方程與變量定義 Equation

$$\frac{k_{cat}}{K_m}\quad\text{with}\quad V_{max}=k_{cat}[E]_T$$

- $k_{cat}$：單位 $\mathrm{s^{-1}}$，如 carbonic anhydrase
  約 $6\times10^5\ \mathrm{s^{-1}}$。

  $k_{cat}$: in units of $\mathrm{s^{-1}}$, for example carbonic anhydrase at about $6\times10^5\ \mathrm{s^{-1}}$.

- $K_m$：須用 M（莫耳濃度）才能與文獻比值對齊；26 mM
  即 $2.6\times10^{-2}$ M。

  $K_m$: must be in M (molar concentration) to align with literature ratios; 26 mM is $2.6\times10^{-2}$ M.

- 比值單位 $\mathrm{M^{-1}s^{-1}}$，擴散極限約
  $10^8$–$10^9$。

  The ratio has units $\mathrm{M^{-1}s^{-1}}$, and the diffusion limit is about $10^8$–$10^9$.


數值例：carbonic anhydrase 比值 $=6\times10^5/0.026\approx
2.3\times10^7$；fumarase $=800/(5\times10^{-6})=1.6\times10^8$；
acetylcholinesterase $=14000/(9\times10^{-6})\approx1.6\times10^9$，
貼近天花板。若學生算出 $10^{12}$，先查單位（mM 誤作 M 會差
1000 倍）而非宣布發現超級酶。

Numerical examples: the carbonic anhydrase ratio is $6\times10^5/0.026\approx2.3\times10^7$; fumarase is $800/(5\times10^{-6})=1.6\times10^8$; acetylcholinesterase is $14000/(9\times10^{-6})\approx1.6\times10^9$, close to the ceiling. If a student calculates $10^{12}$, first check the units (mistaking mM for M is a 1000-fold error) rather than announcing the discovery of a super-enzyme.


### 程式碼 Code

```python
from dataclasses import dataclass

@dataclass
class Enzyme:
    name: str
    kcat: float      # s^-1
    Km_M: float      # M (not mM!)
    MW_Da: float

    def efficiency(self):
        return self.kcat / self.Km_M

enzymes = [
    Enzyme("Carbonic Anhydrase", 600000, 26e-3, 30000),
    Enzyme("Acetylcholinesterase", 14000, 9e-6, 67000),
    Enzyme("Fumarase", 800, 5e-6, 200000),
    Enzyme("Superoxide Dismutase", 1000000, 0.1, 32000),
]
for e in enzymes:
    print(e.name, f"kcat/Km = {e.efficiency():.2e} M-1 s-1")
```

注意 superoxide dismutase 的 $K_m$ 文獻值隨量測法差異大，
原稿取 0.1 M 只作教學示例；引用時須註明條件。真實案例：
organophosphate 農藥抑制 acetylcholinesterase，正因其效率
極高、負責快速清除突觸 acetylcholine，抑制後果才如此嚴重；
解毒劑 pralidoxime 的設計亦圍繞此酶的活性位化學。

Note that literature values of the $K_m$ of superoxide dismutase vary greatly with the measurement method, and the original draft's 0.1 M is only a teaching example; conditions must be stated when citing it. A real case: organophosphate pesticides inhibit acetylcholinesterase, and precisely because its efficiency is extremely high and it is responsible for rapidly clearing synaptic acetylcholine, the consequences of inhibition are so severe; the design of the antidote pralidoxime also revolves around this enzyme's active-site chemistry.


```mermaid
graph LR
  A[低 kcat 高 Km] --> B[效率低]
  C[高 kcat 低 Km] --> D[接近擴散極限]
  B --> E[需提高酶量或底物]
  D --> F[改良空間在專一性與穩定性]
```

## Deep Dive 4 臨床酶學與組合判讀 Clinical Enzymology

### 雙語講解 Bilingual Explanation

Clinical enzymology（臨床酶學）量測血清中逸出的細胞內酶：
組織受損、細胞膜通透性上升，酶進入血液。活性單位 U/L
定義為每公升每分鐘轉化 1 $\mu$mol 底物。判讀三原則：
看 fold increase（相對上限倍數）、看 pattern（組合）、
看時間過程（上升與下降速率）。單一數值幾乎從不確診。

Clinical enzymology measures intracellular enzymes that have escaped into the serum: when tissue is damaged and cell-membrane permeability rises, enzymes enter the blood. The activity unit U/L is defined as converting 1 $\mu$mol of substrate per minute per litre. Three principles of interpretation: look at the fold increase relative to the upper limit, look at the pattern, and look at the time course (rates of rise and fall). A single value almost never makes a diagnosis.


常見 reference range（37°C，教學用近似值）：ALT 7–56、
AST 10–40、ALP 44–147、GGT 0–30、LDH 140–280、
CK 22–198、amylase 28–100、lipase 0–160 U/L。
實際範圍隨實驗室方法與族群而異，報告須註明來源。

Common reference ranges (37°C, approximate values for teaching): ALT 7–56, AST 10–40, ALP 44–147, GGT 0–30, LDH 140–280, CK 22–198, amylase 28–100 and lipase 0–160 U/L. Actual ranges vary with laboratory method and population, and reports must state their source.


### 方程與數值例 Worked Example

$$\text{fold increase}=\frac{\text{measured activity}}{\text{upper reference limit}}$$

案例：胸痛病人 AST 250、ALT 45、CK 500、LDH 350 U/L。
AST 倍數 $=250/40=6.25$ 倍（marked elevation）；
CK 倍數 $=500/198\approx2.53$ 倍；ALT 在範圍內。
AST 與 CK 同升、ALT 正常，較指向肌肉／心肌來源而非肝臟；
但現代 myocardial infarction 診斷以 troponin 為主，AST/CK
只作輔助與歷史對照。原稿程式有兩個 bug：判讀邏輯把
「低於 2 倍上限」全歸為 mild elevation，連正常值也誤判；
pattern 函數用了未定義的 AST、ALT 變量名。下方為更正版。

Case: a patient with chest pain has AST 250, ALT 45, CK 500 and LDH 350 U/L. The AST fold increase is $250/40=6.25$-fold (marked elevation); the CK fold increase is $500/198\approx2.53$-fold; ALT is within range. AST and CK rising together with normal ALT points more towards a muscle or cardiac source than the liver; but modern diagnosis of myocardial infarction rests mainly on troponin, with AST/CK only as adjuncts and historical comparison. The original draft's code had two bugs: the interpretation logic classed everything below twice the upper limit as mild elevation, misjudging even normal values; and the pattern function used undefined AST and ALT variable names. The corrected version is below.


### 程式碼 Code（更正版）

```python
REFERENCE = {"ALT": (7, 56), "AST": (10, 40), "ALP": (44, 147),
             "GGT": (0, 30), "LDH": (140, 280), "CK": (22, 198),
             "Amylase": (28, 100), "Lipase": (0, 160)}

def interpret(enzyme, activity):
    if enzyme not in REFERENCE:
        return {"enzyme": enzyme, "note": "no reference range here"}
    low, high = REFERENCE[enzyme]
    fold = activity / high
    if activity < low:
        label = "Low"
    elif activity <= high:
        label = "Normal"
    elif fold < 2:
        label = "Mild elevation"
    elif fold < 5:
        label = "Moderate elevation"
    else:
        label = "Marked elevation"
    return {"enzyme": enzyme, "activity": activity,
            "fold": round(fold, 2), "label": label}

def patterns(r):
    out = []
    if r.get("AST", 0) > 40 and r.get("ALT", 0) > 56:
        ratio = r["AST"] / r["ALT"]
        out.append("AST ALT ratio above 2" if ratio > 2
                   else "ALT predominant pattern")
    if r.get("ALP", 0) > 147 and r.get("GGT", 0) > 30:
        out.append("Cholestatic pattern")
    if r.get("CK", 0) > 198:
        out.append("Muscle injury pattern")
    if r.get("Amylase", 0) > 100 and r.get("Lipase", 0) > 160:
        out.append("Acute pancreatitis pattern")
    return out

patient = {"AST": 250, "ALT": 45, "CK": 500, "LDH": 350}
for name, value in patient.items():
    print(interpret(name, value))
print(patterns(patient))
```

真實案例：acute pancreatitis 的 lipase 升高幅度與持續時間
優於 amylase，臨床指引以 lipase 超過上限 3 倍為重要判準；
這說明選哪個酶、看幾倍，本身就是證據醫學問題。

A real case: in acute pancreatitis, the magnitude and duration of the lipase rise are superior to amylase, and clinical guidelines take lipase exceeding three times the upper limit as an important criterion; this shows that which enzyme to choose and how many-fold to look for are themselves questions of evidence-based medicine.


```mermaid
flowchart TD
  A[血清酶結果] --> B[與參考上限比較]
  B --> C[計算倍數]
  C --> D{組合模式}
  D --> E[肝細胞型 ALT AST]
  D --> F[膽汁淤積型 ALP GGT]
  D --> G[肌肉型 CK]
  D --> H[胰臟型 Lipase]
  E --> I[結合病史與影像]
  F --> I
  G --> I
  H --> I
```

## Deep Dive 5 胺基酸電荷、pI、分子量與疏水性 Sequence Analysis

### 雙語講解 Bilingual Explanation

Lab 2 從 kinetics 轉到 sequence：20 種標準胺基酸以 side chain
分 hydrophobic（疏水）、polar（極性）、charged positive／
negative（帶正／負電）。Kyte 1982 與 Doolittle 1982 的
hydropathy scale 量化疏水性；Chou 1974 與 Fasman 1974 的
傾向統計估計二級結構；Pauling 1951 的螺旋幾何解釋為何
proline 常打斷 $\alpha$-helix（缺醯胺氫、環狀骨架受限）。

Lab 2 moves from kinetics to sequence: the 20 standard amino acids are divided by side chain into hydrophobic, polar, and charged positive or negative. The hydropathy scale of Kyte (1982) and Doolittle (1982) quantifies hydrophobicity; the propensity statistics of Chou (1974) and Fasman (1974) estimate secondary structure; and the helix geometry of Pauling (1951) explains why proline often breaks an $\alpha$-helix (it lacks an amide hydrogen and its ring constrains the backbone).


### 方程與變量定義 Equations

Henderson-Hasselbalch 與分數電荷：

Henderson-Hasselbalch and fractional charge:


$$\mathrm{pH}=pK_a+\log_{10}\frac{[A^-]}{[HA]},\qquad
f_{deprot}=\frac{1}{1+10^{pK_a-\mathrm{pH}}}$$

酸性基團電荷 $=-f_{deprot}$；鹼性基團電荷
$=+(1-f_{deprot})$。變量：$pK_a$ 為基團解離常數負對數，
pH 為溶液酸鹼度。數值例：His 側鏈 $pK_a=6.0$、pH 7.4 時
$f_{deprot}=1/(1+10^{-1.4})\approx0.962$，正電荷只剩
約 $+0.038$，而非整數模型的 0 或 1。

The charge of an acidic group is $-f_{deprot}$; the charge of a basic group is $+(1-f_{deprot})$. Variables: $pK_a$ is the negative logarithm of the group's dissociation constant, and pH is the acidity of the solution. Numerical example: for the His side chain with $pK_a=6.0$ at pH 7.4, $f_{deprot}=1/(1+10^{-1.4})\approx0.962$, so only about $+0.038$ of positive charge remains, rather than the integer model's 0 or 1.


分子量（每形成一個 peptide bond 失去一分子水，18.015 Da）：

Molecular weight (one water molecule, 18.015 Da, is lost for each peptide bond formed):


$$MW=\sum MW_{aa}-(n-1)\times18.015$$

GRAVY（grand average of hydropathicity）：

GRAVY (grand average of hydropathicity):


$$\mathrm{GRAVY}=\frac{1}{n}\sum_{i=1}^{n} h_i$$

$h_i$ 為 Kyte-Doolittle 值：Ile 4.5、Val 4.2、Leu 3.8 最疏水；
Arg $-4.5$、Lys $-3.9$ 最親水。正值偏疏水、負值偏親水。

$h_i$ is the Kyte-Doolittle value: Ile 4.5, Val 4.2 and Leu 3.8 are the most hydrophobic; Arg $-4.5$ and Lys $-3.9$ are the most hydrophilic. Positive values lean hydrophobic and negative values lean hydrophilic.


### 程式碼 Code（更正版：分數電荷、termini 只計一次）

```python
from collections import Counter

# side-chain pKa for ionisable residues; None otherwise
PKA_SIDE = {"D": 3.86, "E": 4.25, "H": 6.0, "C": 8.14,
            "Y": 10.1, "K": 10.5, "R": 13.2}
ACIDIC = {"D", "E", "C", "Y"}          # lose H+ -> negative
MW_AA = {"A": 89.09, "R": 174.20, "N": 132.12, "D": 133.10,
         "C": 121.16, "E": 147.13, "Q": 146.15, "G": 75.07,
         "H": 155.16, "I": 131.17, "L": 131.17, "K": 146.19,
         "M": 149.21, "F": 165.19, "P": 115.13, "S": 105.09,
         "T": 119.12, "W": 204.23, "Y": 181.19, "V": 117.15}
HYDRO = {"A": 1.8, "R": -4.5, "N": -3.5, "D": -3.5, "C": 2.5,
         "Q": -3.5, "E": -3.5, "G": -0.4, "H": -3.2, "I": 4.5,
         "L": 3.8, "K": -3.9, "M": 1.9, "F": 2.8, "P": -1.6,
         "S": -0.8, "T": -0.7, "W": -0.9, "Y": -1.3, "V": 4.2}

def frac_deprot(pKa, pH):
    return 1.0 / (1.0 + 10 ** (pKa - pH))

def net_charge(seq, pH, pKa_nterm=9.7, pKa_cterm=2.3):
    # termini counted ONCE, not once per residue
    charge = (1 - frac_deprot(pKa_nterm, pH)) \
             - frac_deprot(pKa_cterm, pH)
    for aa in seq.upper():
        if aa in PKA_SIDE:
            f = frac_deprot(PKA_SIDE[aa], pH)
            charge += -f if aa in ACIDIC else (1 - f)
    return charge

def isoelectric_point(seq):
    lo, hi = 0.0, 14.0
    for _ in range(60):
        mid = (lo + hi) / 2
        if net_charge(seq, mid) > 0:
            lo = mid
        else:
            hi = mid
    return (lo + hi) / 2

def molecular_weight(seq):
    return sum(MW_AA[a] for a in seq.upper()) \
           - (len(seq) - 1) * 18.015

def gravy(seq):
    return sum(HYDRO[a] for a in seq.upper()) / len(seq)

insulin_b = "FVNQHLCGSHLVEALYLVCGERGFFYTPKT"
print(len(insulin_b), round(molecular_weight(insulin_b), 2))
print(round(isoelectric_point(insulin_b), 2),
      round(gravy(insulin_b), 2))
print(Counter(insulin_b).most_common(3))

normal = ("MVHLTPEEKSAVTALWGKVNVDEVGGEALGRLLVVYPWTQRFFESFGDL"
          "STPDAVMGNPKVKAHGKKVLGAFSDGLAHLDNLKGTFATLSELHCDKLHV"
          "DPENFRLLGNVLVCVLAHHFGKEFTPPVQAAYQKVVAGVANALAHKYH")
# mature beta-globin Glu6 = position 7 here (initiator Met first)
sickle = normal[:6] + "V" + normal[7:]
print(round(molecular_weight(sickle)
            - molecular_weight(normal), 2))     # about -29.98 Da
print(round(gravy(normal[:20]), 2), round(gravy(sickle[:20]), 2))
```

更正說明：原稿把每個殘基都當自由胺基酸，termini 電荷被重複
計 $n$ 次，pI 系統性錯誤；其電荷表亦有誤（Asp 在 pH 1 應為
約 $+1$ 而非 0，Tyr 在 pH 7 淨電荷約 0 而非 $+1$，因
$\alpha$-羧基 $-1$ 與 $\alpha$-胺基 $+1$ 相消）。Insulin B chain
長 30 殘基、分子量約 3430 Da 量級（依是否計二硫鍵與精確
殘基質量而異，報告須註明算法），GRAVY 約 $+0.21$ 顯示整體
略偏疏水，與其需與 A chain 以 disulfide bond 結合的生物學
一致。真實案例：Ingram 1956 的 Glu6→Val 使去氧 HbS 聚合；
現代新生兒篩查與基因治療都圍繞這 30 Da 的差異展開。

Correction note: the original draft treated every residue as a free amino acid, so the termini charges were counted $n$ times over and the pI was systematically wrong; its charge table was also wrong (Asp at pH 1 should be about $+1$, not 0, and Tyr at pH 7 has net charge about 0, not $+1$, because the $\alpha$-carboxyl $-1$ and $\alpha$-amino $+1$ cancel). The insulin B chain is 30 residues long with a molecular weight of about 3430 Da (depending on whether disulfide bonds and exact residue masses are counted; reports must state the method), and its GRAVY of about $+0.21$ shows it is overall slightly hydrophobic, consistent with the biology of its needing to join the A chain through disulfide bonds. A real case: the Glu6→Val of Ingram (1956) makes deoxygenated HbS polymerise; modern newborn screening and gene therapy both revolve around this 30 Da difference.


```mermaid
classDiagram
  class AminoAcid {
    +name
    +oneLetter
    +category
    +sideChainPka
    +molecularWeight
  }
  class Protein {
    +sequence
    +netChargeAtPh
    +isoelectricPoint
    +gravy
  }
  Protein --> AminoAcid : composed of
```

```mermaid
graph TD
  A[輸入序列] --> B[統計組成]
  A --> C[計算分子量]
  A --> D[分數電荷曲線]
  D --> E[二分法求 pI]
  A --> F[GRAVY 疏水性]
  B --> G[判讀突變影響]
  C --> G
  E --> G
  F --> G
```

## 詳解 1 半飽和定義與十倍濃度的收益

把 $[S]=K_m$ 代入 $v=V_{max}[S]/(K_m+[S])$ 得
$v=V_{max}K_m/(2K_m)=V_{max}/2$，這是 $K_m$ 的操作型定義。
$[S]=10K_m$ 時 $v=V_{max}\times10/11\approx0.909V_{max}$；
再升到 $100K_m$ 也只到 $0.990V_{max}$。工程含義：感測器或
反應器在 $10K_m$ 以上投入十倍底物只換約 9% 速率，成本效益
極差；靈敏區在 $0.2K_m$–$5K_m$，$v$ 由 $0.167V_{max}$ 升至
$0.833V_{max}$。背誦者只記公式，理解者會據此布點與定價。

Substituting $[S]=K_m$ into $v=V_{max}[S]/(K_m+[S])$ gives $v=V_{max}K_m/(2K_m)=V_{max}/2$; this is the operational definition of $K_m$. At $[S]=10K_m$, $v=V_{max}\times10/11\approx0.909V_{max}$; even rising to $100K_m$ reaches only $0.990V_{max}$. The engineering implication: above $10K_m$, a sensor or reactor investing ten times the substrate buys only about 9% more rate, extremely poor cost-effectiveness; the sensitive region is $0.2K_m$–$5K_m$, where $v$ rises from $0.167V_{max}$ to $0.833V_{max}$. Those who memorise only remember the formula; those who understand will place measurement points and set prices accordingly.


## 詳解 2 $V_{max}$ 隨酶量、$K_m$ 不隨酶量

$V_{max}=k_{cat}[E]_T$：酶總量加倍，飽和時同時工作的分子
加倍，$V_{max}$ 加倍。$K_m=(k_{-1}+k_{cat})/k_1$ 只含速率
常數，與酶量無關（理想稀溶液假設下）。啟示：兩份檢體若
稀釋倍數不同，$V_{max}$ 不可直接比較，須先以總蛋白或酶量
正規化；$K_m$ 則可跨樣本比較，差異指向酶本身或環境改變
（pH、溫度、抑制劑存在）。臨床酶活性以 U/L 報告，本質上
正是把 $[E]_T$ 的效應量化。

$V_{max}=k_{cat}[E]_T$: when the total enzyme amount doubles, the number of molecules working simultaneously at saturation doubles, so $V_{max}$ doubles. $K_m=(k_{-1}+k_{cat})/k_1$ contains only rate constants and is independent of enzyme amount (under the ideal dilute-solution assumption). The implication: if two specimens have different dilution factors, their $V_{max}$ values cannot be compared directly and must first be normalised by total protein or enzyme amount; $K_m$ can be compared across samples, and differences point to changes in the enzyme itself or its environment (pH, temperature, presence of inhibitors). Reporting clinical enzyme activity in U/L is in essence quantifying the effect of $[E]_T$.


## 詳解 3 為何競爭性可被底物逆轉、非競爭性不能

Competitive：抑制劑與底物爭同一活性位，$[S]\to\infty$ 時
底物在統計上必勝，$v\to V_{max}$，只是需要更高 $[S]$，
表現為 $K_m^{app}$ 上升。Non-competitive：抑制劑結合別位
令一部分酶失活，有效 $[E]_T$ 下降，$V_{max}^{app}$ 下降；
加底物只能飽和「還活著」的酶，救不回失活部分。分子圖像與
參數圖像必須一致：若數據顯示 $V_{max}$ 不變卻宣稱非競爭性，
必有一方出錯。這也是 methotrexate 救援療法的邏輯基礎。

Competitive: the inhibitor and substrate compete for the same active site, so as $[S]\to\infty$ the substrate necessarily wins statistically and $v\to V_{max}$, only requiring a higher $[S]$, appearing as a rise in $K_m^{app}$. Non-competitive: the inhibitor binds an allosteric site and inactivates part of the enzyme, the effective $[E]_T$ falls, and $V_{max}^{app}$ falls; adding substrate can only saturate the enzymes that are still alive and cannot rescue the inactivated part. The molecular picture and the parameter picture must agree: if the data show $V_{max}$ unchanged yet non-competitive inhibition is claimed, one of them must be wrong. This is also the logical basis of methotrexate rescue therapy.


## 詳解 4 三種抑制的數值與原稿錯誤定位

$\alpha=1+[I]/K_i=1+10/5=3$。Competitive：
$V_{max}^{app}=100$、$K_m^{app}=5\times3=15$ mM。
Non-competitive：$V_{max}^{app}=100/3\approx33.3$、
$K_m^{app}=5$ mM。Uncompetitive：$V_{max}^{app}\approx33.3$、
$K_m^{app}=5/3\approx1.67$ mM。原稿寫 55.21，相當於誤用
$\alpha\approx1.81$，與其公式與參數都不符；更正方法不是
「相信輸出」，而是手算 $\alpha$ 再核對。養成習慣：任何
程式輸出先用極端值（$[I]=0$、$[S]$ 很大）做 sanity check。

$\alpha=1+[I]/K_i=1+10/5=3$. Competitive: $V_{max}^{app}=100$, $K_m^{app}=5\times3=15$ mM. Non-competitive: $V_{max}^{app}=100/3\approx33.3$, $K_m^{app}=5$ mM. Uncompetitive: $V_{max}^{app}\approx33.3$, $K_m^{app}=5/3\approx1.67$ mM. The original draft wrote 55.21, equivalent to misusing $\alpha\approx1.81$, matching neither its formula nor its parameters; the way to correct it is not to believe the output but to hand-calculate $\alpha$ and check. Form the habit: sanity-check any program output first with extreme values ($[I]=0$, very large $[S]$).


## 詳解 5 超過擴散極限先懷疑單位與條件

$k_{cat}/K_m>10^9\ \mathrm{M^{-1}s^{-1}}$ 意味酶比分子擴散
相遇還快，物理上不可能（除非底物被預先濃縮、通道效應或
量測定義不同）。排查順序：$K_m$ 是否誤用 mM 而非 M（差
1000 倍）、$k_{cat}$ 是否以每寡聚體而非每活性位計、溫度與
pH 是否偏離生理條件。「催化完美」不意味無改良空間：工程
目標可轉向專一性、熱穩定性、抗抑制劑或在非水溶劑的表現，
acetylcholinesterase 的例子顯示速度到頂後，選擇性才是戰場。

$k_{cat}/K_m>10^9\ \mathrm{M^{-1}s^{-1}}$ would mean the enzyme is faster than molecular diffusion encounters, which is physically impossible (unless the substrate is pre-concentrated, there is a channelling effect, or the measurement is defined differently). Order of checking: whether $K_m$ mistakenly uses mM rather than M (a 1000-fold difference), whether $k_{cat}$ is counted per oligomer rather than per active site, and whether temperature and pH depart from physiological conditions. Catalytic perfection does not mean there is no room for improvement: engineering goals can turn to specificity, thermal stability, resistance to inhibitors, or performance in non-aqueous solvents; the acetylcholinesterase example shows that once speed has topped out, selectivity is the battlefield.


## 詳解 6 倒數轉換的誤差扭曲與槓桿點

量測誤差在 $v$ 上近似等幅（如 $\pm5$），取倒數後
$\Delta(1/v)\approx\Delta v/v^2$：$v$ 小的點倒數誤差被
平方放大，卻在直線迴歸中獲得與其他點相同的權重，且其
$1/[S]$ 最大、離重心最遠，槓桿（leverage）最大，一點即可
拉歪斜率。減輕方法：正式估計用非線性擬合；雙倒數圖只看
型態；實驗上在低 $[S]$ 區增加重複次數並報告誤差棒。
Lineweaver 1934 與 Burk 1934 的時代沒有便宜的非線性擬合，
今日沿用其圖像思維、放棄其估計方法，正是科學工具的演化。

Measurement error in $v$ is roughly uniform in size (for example $\pm5$), but after taking reciprocals $\Delta(1/v)\approx\Delta v/v^2$: points with small $v$ have their reciprocal errors amplified by the square, yet receive the same weight as other points in the straight-line regression, and their $1/[S]$ is largest and farthest from the centroid, so their leverage is greatest and a single point can skew the slope. Ways to reduce this: use nonlinear fitting for the formal estimate; use the double-reciprocal plot only to see the pattern; and experimentally increase replicates in the low-$[S]$ region and report error bars. In the era of Lineweaver (1934) and Burk (1934) there was no cheap nonlinear fitting; today keeping their pictorial thinking while abandoning their estimation method is exactly the evolution of scientific tools.


## 詳解 7 Asp 與 Tyr 的正確淨電荷

自由胺基酸有三個可電離基團：$\alpha$-羧基（$pK_a\approx2$）、
$\alpha$-胺基（$pK_a\approx9$–10）、側鏈。Asp 側鏈
$pK_a=3.86$：pH 1 時三者中只有胺基質子化，淨電荷約 $+1$
（原稿寫 0，錯）；pH 7 時羧基與側鏈各 $-1$、胺基 $+1$，
淨 $-1$；pH 13 時胺基去質子化，淨 $-2$（原稿寫 $-1$，錯）。
Tyr 側鏈 $pK_a=10.1$：pH 7 時羧基 $-1$、胺基 $+1$、側鏈 0，
淨約 0（原稿寫 $+1$，錯）；pH 13 時淨 $-2$。教訓：先列
每個基團的電荷再相加，並用分數電荷公式處理接近 $pK_a$ 的
pH，不要背整數表。

A free amino acid has three ionisable groups: the $\alpha$-carboxyl ($pK_a\approx2$), the $\alpha$-amino group ($pK_a\approx9$–10), and the side chain. The Asp side chain has $pK_a=3.86$: at pH 1 only the amino group of the three is protonated, so the net charge is about $+1$ (the original draft wrote 0 — wrong); at pH 7 the carboxyl and side chain are each $-1$ and the amino group $+1$, net $-1$; at pH 13 the amino group is deprotonated, net $-2$ (the original draft wrote $-1$ — wrong). The Tyr side chain has $pK_a=10.1$: at pH 7 the carboxyl is $-1$, the amino group $+1$ and the side chain 0, net about 0 (the original draft wrote $+1$ — wrong); at pH 13 the net is $-2$. The lesson: list each group's charge first and then add them, use the fractional-charge formula for pH values near a $pK_a$, and do not memorise integer tables.


## 詳解 8 pI 計算中 termini 只能計一次

蛋白質只有一個 N 端胺基與一個 C 端羧基，內部殘基的
$\alpha$ 基團已形成 peptide bond、不再電離。原稿對每個
殘基呼叫自由胺基酸電荷，等於虛構 $n$ 個 N 端與 $n$ 個 C 端，
淨電荷曲線被兩端基團主導，pI 被推向約
$(pK_{a,C}+pK_{a,N})/2\approx6$ 附近，掩蓋側鏈組成效應。
更正版程式把 termini 各計一次、側鏈逐殘基計入，再以二分法
找淨電荷為零的 pH。驗證法：全是 Asp 的短肽 pI 應明顯偏酸，
若算出接近 6 即知 termini 重複計入。

A protein has only one N-terminal amino group and one C-terminal carboxyl group; the $\alpha$ groups of internal residues have already formed peptide bonds and no longer ionise. The original draft called the free-amino-acid charge for every residue, equivalent to inventing $n$ N-termini and $n$ C-termini, so the net-charge curve was dominated by the terminal groups and the pI was pushed towards about $(pK_{a,C}+pK_{a,N})/2\approx6$, masking the effect of side-chain composition. The corrected program counts each terminus once and the side chains residue by residue, then finds the pH of zero net charge by bisection. A check: the pI of a short peptide made entirely of Asp should be clearly acidic; if it comes out near 6, the termini have been counted repeatedly.


## 詳解 9 局部斑塊勝過全域平均

HbS 聚合需要去氧構象下暴露的疏水斑塊與另一分子互補口袋
精確對接，是局部、方向性、濃度依賴的現象；GRAVY 把 146 個
殘基平均，單點 Glu（$-3.5$）→Val（$4.2$）只令全長平均升
約 $7.7/146\approx0.053$，看似微不足道。N 端 20 殘基平均
由 $-0.34$ 升至 $-0.02$，訊號較明顯，但仍非機制本身。
設計原則：平均指標適合粗篩（膜蛋白傾向、溶解度），涉及
結合界面、聚合、聚集的決策必須看局部表面化學與三維結構。
這與分歧 3 的結論一致：簡單分數生成假設，結構證據作裁決。

HbS polymerisation requires the hydrophobic patch exposed in the deoxygenated conformation to dock precisely with a complementary pocket on another molecule; it is a local, directional, concentration-dependent phenomenon. GRAVY averages 146 residues, so the single Glu ($-3.5$)→Val ($4.2$) change raises the full-length average by only about $7.7/146\approx0.053$, seemingly negligible. The N-terminal 20-residue average rises from $-0.34$ to $-0.02$, a clearer signal, but still not the mechanism itself. The design principle: average indices suit coarse screening (membrane-protein tendency, solubility), while decisions involving binding interfaces, polymerisation or aggregation must look at local surface chemistry and three-dimensional structure. This agrees with the conclusion of Disagreement 3: simple scores generate hypotheses, and structural evidence adjudicates.


## 詳解 10 胸痛案例的 pattern 判讀

AST 250（6.25 倍上限）、CK 500（2.53 倍）、LDH 350
（1.25 倍）、ALT 45（正常）。若為肝損傷，ALT 通常領先；
此處 ALT 正常而 CK、AST 同升，指向骨骼肌或心肌來源。
但 CK 亦見於劇烈運動、肌肉注射、rhabdomyolysis（橫紋肌
溶解），AST 分布更廣，故不能單憑此組合確診心肌梗塞；
現代流程以高敏感 troponin 的動態變化為核心，配合 ECG 與
病史。Pattern 思維的價值在縮小鑑別診斷、決定下一步檢查，
而非跳過檢查直接下結論——這正是 BME 診斷裝置設計的邏輯：
感測器給概率與分流，臨床決策仍需多證據匯合。

AST 250 (6.25 times the upper limit), CK 500 (2.53 times), LDH 350 (1.25 times) and ALT 45 (normal). In liver injury ALT usually leads; here ALT is normal while CK and AST rise together, pointing to a skeletal-muscle or cardiac source. But CK also appears with vigorous exercise, intramuscular injection and rhabdomyolysis, and AST is distributed even more widely, so this combination alone cannot diagnose myocardial infarction; the modern workflow centres on the dynamic change in high-sensitivity troponin, together with ECG and history. The value of pattern thinking lies in narrowing the differential diagnosis and deciding the next test, not in skipping tests and jumping to a conclusion — which is exactly the logic of BME diagnostic-device design: the sensor provides probabilities and triage, while clinical decisions still need converging lines of evidence.


## Lab 交付清單 Deliverables Checklist

- [ ] Lab 1：提交擬合圖（數據點加擬合曲線）與
  $V_{max}$、$K_m$ 及標準誤差，註明單位。

  Lab 1: submit the fitting plot (data points plus fitted curve) and $V_{max}$, $K_m$ and their standard errors, stating the units.

- [ ] Lab 1：三種抑制在 $[I]=10$、$K_i=5$ 的 apparent
  參數手算表，與程式輸出逐項核對。

  Lab 1: a hand-calculated table of the apparent parameters for the three kinds of inhibition at $[I]=10$ and $K_i=5$, checked item by item against the program output.

- [ ] Lab 1：臨床案例判讀一段，須用 fold increase 與
  pattern，不得只寫「升高」。

  Lab 1: one paragraph interpreting the clinical case, which must use fold increase and pattern and must not merely write that values are raised.

- [ ] Lab 2：Asp、His、Lys 在 pH 1、7、13 的分數電荷表，
  列出每個基團的貢獻。

  Lab 2: a fractional-charge table for Asp, His and Lys at pH 1, 7 and 13, listing each group's contribution.

- [ ] Lab 2：insulin B chain 的分子量、pI、GRAVY，註明
  termini 處理與殘基質量來源。

  Lab 2: the molecular weight, pI and GRAVY of the insulin B chain, stating the termini handling and the source of the residue masses.

- [ ] Lab 2：Glu6→Val 的質量差與 N 端疏水性變化，
  並以兩句話解釋局部斑塊機制。

  Lab 2: the mass difference and N-terminal hydrophobicity change for Glu6→Val, with the local-patch mechanism explained in two sentences.

- [ ] 全份報告：每個數字附單位；每個模型註明假設；
  程式輸出與手算不一致時，寫明排查過程。

  The whole report: every number with units; every model with its assumptions stated; and where program output and hand calculation disagree, the troubleshooting process written out.


## 更正後預期輸出摘要 Corrected Expected Output

```text
Lab 1  Nonlinear fit: Vmax near 100, Km near 5 (noise dependent)
       Competitive:     Vmax 100.0, Km 15.0
       Non-competitive: Vmax 33.3,  Km 5.0
       Uncompetitive:   Vmax 33.3,  Km 1.67
       Carbonic anhydrase kcat/Km about 2.31e7 M-1 s-1
       Patient AST 250 U/L = 6.25x upper limit, marked elevation
Lab 2  Insulin B chain length 30 residues, GRAVY about +0.21
       Sickle minus normal mass about -29.98 Da
       N-terminal 20 GRAVY: normal -0.34, sickle -0.02
```

## 本週小結 Summary

本週的兩條主線其實是同一課：參數必須回到機制。$K_m$、
$V_{max}$、$K_i$、$k_{cat}/K_m$ 描述酶如何工作；pKa、pI、
GRAVY 描述序列如何表現；兩者都在提醒 BME 學生，程式跑出
數字只是起點，能否以手算極端值、單位檢查與分子圖像驗證
數字，才是工程判斷的開始。Michaelis 1913 到 Ingram 1956
的半世紀，正是這門學科由速率方程走到分子病的歷程。

The two threads of this week are really the same lesson: parameters must be brought back to mechanism. $K_m$, $V_{max}$, $K_i$ and $k_{cat}/K_m$ describe how an enzyme works; pKa, pI and GRAVY describe how a sequence behaves; both remind BME students that a program producing numbers is only the starting point, and that being able to verify those numbers with hand-calculated extreme values, unit checks and molecular pictures is where engineering judgement begins. The half-century from Michaelis (1913) to Ingram (1956) is exactly this discipline's journey from rate equations to molecular disease.

