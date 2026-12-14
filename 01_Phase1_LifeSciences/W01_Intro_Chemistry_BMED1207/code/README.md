# Week 1 Code Lab — BME Intro + Chemistry Foundations（生物醫學工程導論與化學基礎程式實驗）

> 課程 Course：BMED1207，Phase 1 Life Sciences，Week 1。
> 本文件是 code lab（程式實驗）：Lab 1 用 Python 計算 pH、緩衝液與動脈血氣；
> Lab 2 用 RDKit（或純 Python 後備方案）分析分子極性、官能基與藥物相似性。
> 所有程式碼均為教學片段，複製到自己的環境即可運行；閱讀時請先手算一遍，再對照程式輸出。

Course: BMED1207, Phase 1 Life Sciences, Week 1. This document is a code lab: Lab 1 uses Python to calculate pH, buffers, and arterial blood gases; Lab 2 uses RDKit (or a pure-Python fallback) to analyse molecular polarity, functional groups, and drug-likeness. All code consists of teaching snippets that can be copied into your own environment and run; when reading, first calculate by hand, then compare with the program output.

## 學習目標 Learning Objectives

完成本週實驗後，你應該能夠：

After completing this week's labs, you should be able to:

1. 在 pH 與氫離子濃度 [H⁺] 之間自由換算，並解釋對數尺度（logarithmic scale）為何適合描述跨越十幾個數量級的濃度。

   Convert freely between pH and hydrogen ion concentration [H⁺], and explain why a logarithmic scale is suitable for describing concentrations spanning more than ten orders of magnitude.
2. 用 Henderson–Hasselbalch 方程式設計緩衝液（buffer），並量化緩衝容量（buffer capacity, β）。

   Use the Henderson–Hasselbalch equation to design a buffer and quantify buffer capacity (β).
3. 用碳酸氫鹽系統（bicarbonate system）判讀動脈血氣（arterial blood gas, ABG），區分呼吸性與代謝性酸鹼失衡。

   Use the bicarbonate system to interpret an arterial blood gas (ABG) and distinguish respiratory from metabolic acid–base disorders.
4. 用電負度差（electronegativity difference, Δχ）預測鍵的極性，並連結到氫鍵、水溶性與蛋白質摺疊。

   Use the electronegativity difference (Δχ) to predict bond polarity and connect it to hydrogen bonding, water solubility, and protein folding.
5. 用 Lipinski 五規則（Rule of Five）初步篩選候選藥物分子，理解它只是經驗法則而非物理定律。

   Use Lipinski's Rule of Five for a preliminary screen of candidate drug molecules, understanding that it is only a rule of thumb rather than a law of physics.

## 中英對照術語表 Terminology

| 中文 | English | 符號 Symbol | 本週例子 Example |
|---|---|---|---|
| 酸鹼值 | pH | pH | 動脈血 7.40 |
| 氫離子濃度 | hydrogen ion concentration | [H⁺] | 40 nmol/L |
| 酸解離常數 | acid dissociation constant | Ka | 乙酸 1.8×10⁻⁵ |
| 緩衝液 | buffer | — | 磷酸鹽緩衝液 |
| 緩衝容量 | buffer capacity | β | 0.057 mol/L/pH |
| 碳酸氫鹽 | bicarbonate | HCO₃⁻ | 血漿 24 mmol/L |
| 二氧化碳分壓 | partial pressure of CO₂ | PCO₂ | 40 mmHg |
| 代償 | compensation | — | 腎臟保留 HCO₃⁻ |
| 電負度 | electronegativity | χ | 氧 3.44 |
| 極性共價鍵 | polar covalent bond | δ⁺/δ⁻ | O–H 鍵 |
| 氫鍵供體／受體 | H-bond donor/acceptor | HBD/HBA | 羥基、羰基 |
| 脂水分配係數 | octanol–water partition coefficient | logP | 布洛芬約 3.97 |
| 官能基 | functional group | — | 羧基 –COOH |
| 滴定曲線 | titration curve | — | 乙酸加 NaOH |

## 5 個核心心智模型

### 模型 1：對數尺度壓縮數量級（Sørensen 1909 的 pH 概念，英文文獻常寫 Sorensen 1909）

- 機制 Mechanism：pH 定義為氫離子活度的負常用對數。血液 [H⁺] 約 40 nmol/L，胃液約 0.03 mol/L，兩者相差近一百萬倍；用線性濃度溝通極易出錯，用 pH 只差約 6 個單位。

  Mechanism: pH is defined as the negative common logarithm of hydrogen ion activity. Blood [H⁺] is about 40 nmol/L and gastric juice about 0.03 mol/L, a difference of nearly a million-fold; communicating in linear concentrations is very error-prone, whereas in pH the difference is only about 6 units.
- BME 應用：血氣分析儀、pH 電極、培養箱 CO₂ 控制都以 pH 為控制變量；組織工程支架降解產酸時，pH 下降 0.3 已代表 [H⁺] 翻倍，足以影響細胞存活。

  BME application: blood gas analysers, pH electrodes, and incubator CO₂ control all use pH as the control variable; when a tissue-engineering scaffold degrades and produces acid, a pH drop of 0.3 already means [H⁺] has doubled, enough to affect cell survival.
- 具體數字：pH 7.40 → [H⁺]=39.8 nmol/L；pH 7.10 → 79.4 nmol/L，恰好兩倍；pH 每變 1，濃度變 10 倍。

  Concrete numbers: pH 7.40 → [H⁺] = 39.8 nmol/L; pH 7.10 → 79.4 nmol/L, exactly double; every change of 1 in pH changes the concentration 10-fold.

### 模型 2：共軛酸鹼對是「質子海綿」（Bronsted 1923）

- 機制：弱酸 HA 與其共軛鹼 A⁻ 同時存在時，加酸被 A⁻ 吸收、加鹼被 HA 中和，pH 只緩慢移動。緩衝不是「固定 pH」，而是把 pH 變化攤薄。

  Mechanism: when a weak acid HA and its conjugate base A⁻ coexist, added acid is absorbed by A⁻ and added base is neutralised by HA, so pH moves only slowly. Buffering does not 'fix' pH; it spreads the pH change out thinly.
- BME 應用：細胞培養液、透析液、靜脈輸液的配方設計；生物感測器表面的固定化酶需要局部 pH 穩定才能保持活性。

  BME application: formulation design for cell culture media, dialysate, and intravenous infusions; enzymes immobilised on a biosensor surface need a stable local pH to remain active.
- 具體數字：0.1 mol/L 磷酸鹽緩衝液在 pH=pKa=7.21 時 β 最大，約 0.0576 mol/L 每 pH 單位；偏離 pKa 一個單位，β 降至約三分之一。

  Concrete numbers: a 0.1 mol/L phosphate buffer has maximum β at pH = pKa = 7.21, about 0.0576 mol/L per pH unit; one unit away from the pKa, β falls to about one third.

### 模型 3：開放系統勝過封閉系統（Henderson 1908；Hasselbalch 1917）

- 機制：碳酸氫鹽的 pKa 只有 6.1，離血液 pH 7.4 很遠，封閉試管中本是差勁的緩衝液；但肺不斷排出 CO₂、腎調節 HCO₃⁻，使它成為人體最重要的緩衝系統。關鍵不在 pKa 距離，而在兩個組分都能被獨立調控。

  Mechanism: bicarbonate has a pKa of only 6.1, far from blood pH 7.4, so in a closed test tube it would be a poor buffer; but the lungs continuously expel CO₂ and the kidneys regulate HCO₃⁻, making it the body's most important buffer system. The key is not the distance from the pKa, but that both components can be regulated independently.
- BME 應用：人工肺（ECMO）掃氣流量控制 PCO₂、透析機控制 HCO₃⁻，正是把這兩個旋鈕外置到機器上。

  BME application: sweep-gas flow in an artificial lung (ECMO) controls PCO₂ and a dialysis machine controls HCO₃⁻, which is exactly externalising these two knobs onto machines.
- 具體數字：正常 [HCO₃⁻]/[CO₂]=24/1.2=20:1，log₁₀20=1.30，pH=6.1+1.30=7.40。

  Concrete numbers: normally [HCO₃⁻]/[CO₂] = 24/1.2 = 20:1, log₁₀20 = 1.30, and pH = 6.1 + 1.30 = 7.40.

### 模型 4：電負度決定電荷分布，電荷分布決定一切（Pauling 1932）

- 機制：原子搶電子能力不同，鍵便帶部分電荷 δ⁺/δ⁻；部分電荷的空間圖案決定氫鍵、溶解度、蛋白質摺疊與藥物–受體結合。

  Mechanism: atoms differ in their ability to attract electrons, so bonds carry partial charges δ⁺/δ⁻; the spatial pattern of these partial charges determines hydrogen bonding, solubility, protein folding, and drug–receptor binding.
- BME 應用：預測藥物能否穿過血腦屏障、設計親水性水凝膠、理解蛋白質在生物材料表面的吸附取向。

  BME application: predicting whether a drug can cross the blood–brain barrier, designing hydrophilic hydrogels, and understanding the adsorption orientation of proteins on biomaterial surfaces.
- 具體數字：O–H 的 Δχ=3.44−2.20=1.24（強極性）；C–H 的 Δχ=0.35（近乎非極性）；Na–Cl 的 Δχ=2.23（離子鍵）。

  Concrete numbers: for O–H, Δχ = 3.44 − 2.20 = 1.24 (strongly polar); for C–H, Δχ = 0.35 (nearly nonpolar); for Na–Cl, Δχ = 2.23 (ionic bond).

### 模型 5：分子描述符是統計篩子，不是自然法則（Lipinski 1997）

- 機制：Lipinski 1997 分析已上市口服藥，發現分子量、logP、氫鍵供體與受體數大多落在某範圍內；超出者口服吸收差的機率上升，但並非不可能。

  Mechanism: Lipinski (1997) analysed marketed oral drugs and found that molecular weight, logP, and the numbers of hydrogen-bond donors and acceptors mostly fell within certain ranges; molecules outside those ranges have a higher probability of poor oral absorption, but it is not impossible.
- BME 應用：藥物遞送系統選藥、微針貼片載藥量估算、植入式泵的藥物穩定性初篩。

  BME application: drug selection for drug-delivery systems, estimating microneedle-patch drug loading, and preliminary screening of drug stability for implantable pumps.
- 具體數字：布洛芬 MW 206.28 Da、logP 3.97、供體 1、受體 2，四項全過；許多抗生素與天然產物違反規則卻仍是好藥，靠的是主動轉運。

  Concrete numbers: ibuprofen has MW 206.28 Da, logP 3.97, 1 donor, and 2 acceptors, passing all four criteria; many antibiotics and natural products violate the rules yet are still good drugs, relying on active transport.

```mermaid
mindmap
  root((Week 1 Chemistry))
    pH and logs
      Sorensen scale
      nanomolar H
    Buffers
      conjugate pair
      capacity beta
    Blood gas
      lung controls CO2
      kidney controls HCO3
    Bonds
      electronegativity
      hydrogen bonds
    Molecules
      logP
      Lipinski rules
```

## 3 個根本分歧

### 分歧 1：酸鹼判讀該用傳統碳酸氫鹽模型，還是 Stewart 物理化學模型？

- 傳統派（Henderson 1908 以來的臨床傳統）：pH 由 PCO₂ 與 HCO₃⁻ 之比決定，判讀快、床邊好用，Winter 公式等經驗規則成熟。

  The traditional school (the clinical tradition since Henderson 1908): pH is determined by the ratio of PCO₂ to HCO₃⁻; interpretation is fast and convenient at the bedside, and empirical rules such as Winter's formula are mature.
- Stewart 派（Stewart 1983）：HCO₃⁻ 不是獨立變量，真正的獨立變量是強離子差（SID）、弱酸總量與 PCO₂；低白蛋白血症造成的鹼中毒，傳統模型容易漏診。

  The Stewart (1983) school: HCO₃⁻ is not an independent variable; the true independent variables are the strong ion difference (SID), total weak acid concentration, and PCO₂; alkalosis caused by hypoalbuminaemia is easily missed by the traditional model.
- 含意 Implication：寫血氣判讀程式時，輸出「代謝性」標籤前應檢查白蛋白與氯離子，否則在 ICU 病人身上會系統性誤判；本 lab 的簡化版判讀器必須標明適用範圍。

  Implication: when writing a blood-gas interpretation program, albumin and chloride should be checked before outputting a 'metabolic' label, otherwise ICU patients will be systematically misclassified; the simplified interpreter in this lab must state its scope of applicability.

### 分歧 2：Δχ 閾值（0.4 與 1.7）是真邊界還是教學方便？

- 閾值派：教科書把 Δχ<0.4 稱非極性、0.4–1.7 極性、>1.7 離子，方便初學者分類與寫程式的 if-else。

  The threshold school: textbooks call Δχ < 0.4 nonpolar, 0.4–1.7 polar, and > 1.7 ionic, which is convenient for beginners classifying bonds and for writing if-else statements in programs.
- 連續派：鍵的離子性是連續量，Pauling 1932 本人用的是指數型經驗公式；HF 的 Δχ=1.78 卻是共價分子，許多「離子」化合物在氣相也呈共價性。

  The continuum school: bond ionicity is a continuous quantity, and Pauling (1932) himself used an exponential empirical formula; HF has Δχ = 1.78 yet is a covalent molecule, and many 'ionic' compounds also show covalent character in the gas phase.
- 含意：程式輸出 bond_type 時應同時輸出 Δχ 數值與估計離子性百分比，讓使用者看到「邊界附近」的不確定性，而不是假裝二分法精確。

  Implication: when a program outputs bond_type it should also output the Δχ value and the estimated percentage ionicity, letting the user see the uncertainty 'near the boundary' rather than pretending the dichotomy is precise.

### 分歧 3：Lipinski 規則在現代藥物發現中還該不該當硬篩選？

- 支持派：早期篩選成本低、能砍掉大量口服吸收差的分子，Lipinski 1997 的統計在小分子口服藥仍大致成立。

  Supporters: early screening is cheap and can eliminate large numbers of molecules with poor oral absorption, and the statistics of Lipinski 1997 still broadly hold for small-molecule oral drugs.
- 反對派：Beyond Rule of Five 的大環、PROTAC、口服肽類藥物證明違規不等於失敗；硬篩選會系統性丟棄新化學空間。

  Opponents: beyond-Rule-of-Five macrocycles, PROTACs, and oral peptide drugs prove that violating the rules does not equal failure; hard screening systematically discards new chemical space.
- 含意：BME 做藥物遞送時更不該硬篩——遞送系統存在的意義正是拯救「不合格」分子；程式應報告違規數與原因，而非直接判死刑。

  Implication: BME drug delivery should be even less inclined to hard-screen — the very purpose of a delivery system is to rescue 'non-compliant' molecules; a program should report the number of violations and their reasons rather than passing a death sentence directly.

## 10 個深度問題

1. 為什麼 pH 用負對數而非直接報告 nmol/L？pH 7.40 與 7.10 的 [H⁺] 差幾倍？

   Why does pH use a negative logarithm rather than reporting nmol/L directly? By what factor does [H⁺] differ between pH 7.40 and 7.10?
2. 碳酸氫鹽 pKa=6.1 離 7.4 這麼遠，為什麼仍是血液主緩衝？封閉與開放系統差在哪？

   Bicarbonate's pKa = 6.1 is so far from 7.4, so why is it still the main blood buffer? What is the difference between closed and open systems?
3. 緩衝容量 β 在什麼條件最大？把總濃度加倍、把 pH 移離 pKa 各有什麼效果？

   Under what conditions is buffer capacity β maximal? What are the effects of doubling the total concentration and of moving the pH away from the pKa?
4. Winter 公式預測的 PCO₂ 與實測不符時，如何判斷是混合型失衡？

   When the PCO₂ predicted by Winter's formula does not match the measured value, how do you judge whether it is a mixed disorder?
5. 滴定曲線在半中和點與等當點各有什麼特徵？為什麼等當點 pH 不是 7？

   What features does a titration curve have at the half-neutralisation point and at the equivalence point? Why is the pH at the equivalence point not 7?
6. O–H 與 C–H 的 Δχ 差三倍多，這如何解釋水是液體而甲烷是氣體？

   The Δχ values of O–H and C–H differ by more than threefold; how does this explain why water is a liquid while methane is a gas?
7. 為什麼 logP 太高與太低都不利於口服吸收？logP 與 logD 有何不同？

   Why are both too-high and too-low logP unfavourable for oral absorption? How do logP and logD differ?
8. 布洛芬 pKa 約 4.9，在胃（pH 1.5）與小腸（pH 6.5）中離子化比例各多少？吸收主要發生在哪？

   Ibuprofen has a pKa of about 4.9; what are its ionised fractions in the stomach (pH 1.5) and the small intestine (pH 6.5)? Where does absorption mainly occur?
9. 血氣程式若只看 pH、PCO₂、HCO₃⁻，在低白蛋白病人身上會漏掉什麼？

   If a blood-gas program looks only at pH, PCO₂, and HCO₃⁻, what will it miss in a patient with hypoalbuminaemia?
10. RDKit 算出的 logP 是測量值還是模型預測？它的誤差來源是什麼？

    Is the logP calculated by RDKit a measured value or a model prediction? What are its sources of error?

```mermaid
flowchart TD
  A[Read ABG values] --> B{pH below 7.35}
  B -->|yes| C[Acidemia]
  B -->|no| D{pH above 7.45}
  D -->|yes| E[Alkalemia]
  D -->|no| F[Normal pH range]
  C --> G{PCO2 above 45}
  G -->|yes| H[Respiratory acidosis]
  G -->|no| I{HCO3 below 22}
  I -->|yes| J[Metabolic acidosis]
  I -->|no| K[Mixed disorder]
```

## 核心方程 Core Equations

pH 定義（a_H+ 為氫離子活度，教學上近似濃度，單位 mol/L）：

Definition of pH (a_H+ is the hydrogen ion activity, approximated in teaching by concentration, in units of mol/L):

$$ \mathrm{pH} = -\log_{10} a_{\mathrm{H}^+} \approx -\log_{10}[\mathrm{H}^+] $$

例：[H⁺]=3.98×10⁻⁸ mol/L，pH=−log₁₀(3.98×10⁻⁸)=7.40。

Example: [H⁺] = 3.98×10⁻⁸ mol/L, so pH = −log₁₀(3.98×10⁻⁸) = 7.40.

Henderson–Hasselbalch 方程式（Ka 為酸解離常數，[A⁻] 共軛鹼、[HA] 弱酸濃度）：

The Henderson–Hasselbalch equation (Ka is the acid dissociation constant, [A⁻] the conjugate base concentration, and [HA] the weak acid concentration):

$$ \mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[\mathrm{A}^-]}{[\mathrm{HA}]} $$

例：磷酸鹽 pKa=7.21，[HPO₄²⁻]=[H₂PO₄⁻]=0.05 mol/L，比值 1，log=0，pH=7.21。

Example: phosphate has pKa = 7.21 and [HPO₄²⁻] = [H₂PO₄⁻] = 0.05 mol/L, so the ratio is 1, log = 0, and pH = 7.21.

血液版（0.0301 為 CO₂ 在血漿的溶解係數，單位 mmol/L/mmHg；PCO₂ 單位 mmHg）：

The blood version (0.0301 is the solubility coefficient of CO₂ in plasma, in mmol/L/mmHg; PCO₂ is in mmHg):

$$ \mathrm{pH} = 6.1 + \log_{10}\frac{[\mathrm{HCO}_3^-]}{0.0301 \times P_{\mathrm{CO}_2}} $$

例：HCO₃⁻=24 mmol/L、PCO₂=40 mmHg，分母=1.204，比值=19.9，pH=6.1+1.30=7.40。

Example: HCO₃⁻ = 24 mmol/L and PCO₂ = 40 mmHg, so the denominator is 1.204, the ratio is 19.9, and pH = 6.1 + 1.30 = 7.40.

緩衝容量（C 為緩衝對總濃度 mol/L，β 單位 mol/L 每 pH 單位）：

Buffer capacity (C is the total buffer-pair concentration in mol/L, and β is in mol/L per pH unit):

$$ \beta = 2.303 \, C \, \frac{K_a [\mathrm{H}^+]}{(K_a + [\mathrm{H}^+])^2} $$

例：C=0.1 mol/L 且 pH=pKa 時 [H⁺]=Ka，β=2.303×0.1/4=0.0576。

Example: when C = 0.1 mol/L and pH = pKa, [H⁺] = Ka and β = 2.303×0.1/4 = 0.0576.

Pauling 離子性估計（Δχ 為電負度差，結果為分數）：

Pauling's estimate of ionicity (Δχ is the electronegativity difference and the result is a fraction):

$$ f_{\mathrm{ionic}} = 1 - e^{-\Delta\chi^2/4} $$

例：O–H 的 Δχ=1.24，f=1−e^(−0.384)=0.32，即約 32% 離子性。

Example: for O–H, Δχ = 1.24 and f = 1 − e^(−0.384) = 0.32, that is, about 32% ionic character.

弱酸離子化分率（用於藥物吸收估算）：

The ionised fraction of a weak acid (used for estimating drug absorption):

$$ \alpha_{\mathrm{A}^-} = \frac{1}{1 + 10^{\mathrm{p}K_a - \mathrm{pH}}} $$

例：布洛芬 pKa=4.9、腸道 pH=6.5，α=1/(1+10^(−1.6))=0.976，即 97.6% 離子化。

Example: ibuprofen has pKa = 4.9 and intestinal pH = 6.5, so α = 1/(1 + 10^(−1.6)) = 0.976, that is, 97.6% ionised.


## Deep Dive 1 — 對數尺度與 pH 電極 Logarithmic Scale and the pH Electrode

中文講解：pH 電極量到的不是濃度本身，而是玻璃膜兩側電位差，遵循 Nernst 方程式：25°C 時 pH 每變 1，電位變約 59.16 mV；37°C 時約 61.5 mV。這解釋了為什麼血氣分析儀必須恆溫在 37°C，也為什麼校正要用兩點（pH 7 與 pH 4 或 10）定斜率與截距。BME 工程師設計穿戴式汗液 pH 感測器時，溫度補償做不好，0.1 pH 的誤差就相當於 [H⁺] 誤差 26%。

Explanation: a pH electrode does not measure concentration itself, but the potential difference across the glass membrane, following the Nernst equation: at 25 °C the potential changes by about 59.16 mV per pH unit, and at 37 °C by about 61.5 mV. This explains why blood gas analysers must be thermostated at 37 °C, and why calibration uses two points (pH 7 and pH 4 or 10) to determine slope and intercept. When a BME engineer designs a wearable sweat pH sensor, poor temperature compensation means an error of 0.1 pH units corresponds to a 26% error in [H⁺].

English: A pH electrode measures a potential, not a concentration. The Nernst slope is 59.16 mV per pH unit at 25 °C and about 61.5 mV at 37 °C, so temperature compensation is not optional in wearable sensors.

推導 Worked example：汗液感測器在 32°C 讀到相對 pH 7 標準液的電位差 +118 mV。斜率在 32°C 約 60.5 mV/pH，故 ΔpH=−118/60.5=−1.95，汗液 pH≈5.05。若誤用 25°C 斜率，得到 pH 5.01，誤差 0.04——看似小，換算 [H⁺] 已差 10%。

Worked example: a sweat sensor at 32 °C reads a potential difference of +118 mV relative to a pH 7 standard solution. The slope at 32 °C is about 60.5 mV/pH, so ΔpH = −118/60.5 = −1.95 and the sweat pH ≈ 5.05. If the 25 °C slope were used by mistake, the result would be pH 5.01, an error of 0.04 — seemingly small, but already a 10% difference when converted to [H⁺].

真實案例 Real case：新生兒加護病房的經皮 CO₂/pH 監測貼片必須加熱皮膚到 42°C 促進擴散，溫度同時改變局部 pH 讀數，儀器內建校正正是本節的工程化身。

Real case: transcutaneous CO₂/pH monitoring patches in the neonatal intensive care unit must heat the skin to 42 °C to promote diffusion, and the temperature simultaneously changes the local pH reading; the instrument's built-in correction is precisely the engineering embodiment of this section.

```mermaid
sequenceDiagram
  participant S as Sensor
  participant A as Amplifier
  participant M as MCU
  S->>A: millivolt signal
  A->>M: amplified voltage
  M->>M: temperature compensation
  M->>M: convert to pH
  M-->>S: calibration request
```

## Deep Dive 2 — 緩衝設計與容量 Buffer Design and Capacity

中文講解：設計緩衝液三步驟——先選 pKa 距目標 pH 在 ±1 內的弱酸，再用 Henderson–Hasselbalch 定比例，最後用 β 檢查容量是否足夠吸收預期酸負荷。常見錯誤是只對 pH 不對容量：0.001 mol/L 與 0.1 mol/L 緩衝液初始 pH 相同，抗酸能力差一百倍。

Explanation: designing a buffer takes three steps — first choose a weak acid whose pKa lies within ±1 of the target pH, then use Henderson–Hasselbalch to set the ratio, and finally use β to check whether the capacity is enough to absorb the expected acid load. A common error is matching only the pH and not the capacity: 0.001 mol/L and 0.1 mol/L buffers have the same initial pH but differ a hundredfold in acid resistance.

English: Choosing a buffer means choosing pKa near the target pH, setting the ratio for the exact pH, and then checking capacity against the expected acid load.

推導 Worked example：要配 pH 7.40、總濃度 0.05 mol/L 的磷酸鹽緩衝液（pKa 7.21）。比值=10^(7.40−7.21)=1.55，故 [HPO₄²⁻]=0.05×1.55/2.55=0.0304 mol/L，[H₂PO₄⁻]=0.0196 mol/L。β=2.303×0.05×(Ka[H⁺]/(Ka+[H⁺])²)；[H⁺]/Ka=10^(−0.19)=0.65，括號項=0.65/1.65²=0.239，β≈0.0275 mol/L/pH。加入 0.005 mol/L 強酸，ΔpH≈−0.005/0.0275=−0.18。

Worked example: prepare a phosphate buffer at pH 7.40 with total concentration 0.05 mol/L (pKa 7.21). The ratio = 10^(7.40 − 7.21) = 1.55, so [HPO₄²⁻] = 0.05×1.55/2.55 = 0.0304 mol/L and [H₂PO₄⁻] = 0.0196 mol/L. β = 2.303×0.05×(Ka[H⁺]/(Ka + [H⁺])²); [H⁺]/Ka = 10^(−0.19) = 0.65, the bracketed term = 0.65/1.65² = 0.239, and β ≈ 0.0275 mol/L/pH. Adding 0.005 mol/L of strong acid gives ΔpH ≈ −0.005/0.0275 = −0.18.

真實案例：細胞培養基常用 HEPES（pKa 7.5）而非磷酸鹽，因為磷酸鹽會與鈣形成沉澱；選緩衝液還要考慮與其他成分的化學相容性，這是配方工程而非純計算。

Real case: cell culture media commonly use HEPES (pKa 7.5) rather than phosphate, because phosphate forms precipitates with calcium; choosing a buffer also requires considering chemical compatibility with other components — this is formulation engineering, not pure calculation.

```mermaid
stateDiagram-v2
  [*] --> ChoosePKa
  ChoosePKa --> SetRatio
  SetRatio --> CheckCapacity
  CheckCapacity --> AdjustConcentration
  AdjustConcentration --> CheckCapacity
  CheckCapacity --> [*]
```

## Deep Dive 3 — 血氣判讀與代償 Blood Gas Interpretation

中文講解：判讀順序是先看 pH 定酸血症或鹼血症，再看 PCO₂ 與 HCO₃⁻ 哪個與 pH 變化方向一致定原發失衡，最後用預期代償公式檢查是否混合型。Winter 1967 的公式預測代謝性酸中毒時呼吸代償應把 PCO₂ 降到 1.5×[HCO₃⁻]+8±2；實測高於預測代表合併呼吸性酸中毒。

Explanation: the interpretation order is to look at pH first to determine acidaemia or alkalaemia, then see whether PCO₂ or HCO₃⁻ changes in the direction consistent with the pH to identify the primary disorder, and finally use expected-compensation formulas to check for a mixed disorder. Winter (1967)'s formula predicts that respiratory compensation in metabolic acidosis should lower PCO₂ to 1.5×[HCO₃⁻] + 8 ± 2; a measured value higher than predicted indicates concurrent respiratory acidosis.

English: Read pH first, then decide which variable explains it, then check whether compensation matches the expected range; a mismatch means a mixed disorder.

推導 Worked example：糖尿病酮酸中毒（DKA）病人 pH 7.20、PCO₂ 25 mmHg、HCO₃⁻ 12 mmol/L。Winter 預測 PCO₂=1.5×12+8=26±2，實測 25 在範圍內，屬單純代謝性酸中毒合併適當呼吸代償（Kussmaul 深快呼吸）。若實測 PCO₂=40，則合併呼吸衰竭，危險得多。

Worked example: a patient with diabetic ketoacidosis (DKA) has pH 7.20, PCO₂ 25 mmHg, and HCO₃⁻ 12 mmol/L. Winter's formula predicts PCO₂ = 1.5×12 + 8 = 26 ± 2, and the measured 25 is within range, indicating simple metabolic acidosis with appropriate respiratory compensation (Kussmaul deep, rapid breathing). If the measured PCO₂ were 40, it would indicate concurrent respiratory failure, which is far more dangerous.

真實案例：慢性阻塞性肺病（COPD）病人 PCO₂ 55、HCO₃⁻ 30、pH 7.32。慢性代償預測 HCO₃⁻=24+3.5×1.5=29.3，實測 30 接近，顯示腎臟已用數天時間代償；若用呼吸器把 PCO₂ 快速降到 40，HCO₃⁻ 來不及下降，pH 會衝到約 7.50 造成鹼中毒——這是呼吸器設定不能「糾正到正常值」的經典教訓。

Real case: a patient with chronic obstructive pulmonary disease (COPD) has PCO₂ 55, HCO₃⁻ 30, and pH 7.32. Chronic compensation predicts HCO₃⁻ = 24 + 3.5×1.5 = 29.3, and the measured 30 is close, showing the kidneys have spent days compensating; if a ventilator rapidly lowered PCO₂ to 40, HCO₃⁻ could not fall in time and pH would surge to about 7.50, causing alkalosis — the classic lesson that ventilator settings must not 'correct to normal values'.

```mermaid
graph TD
  Lung[Lung sets PCO2] --> Ratio[HCO3 to CO2 ratio]
  Kidney[Kidney sets HCO3] --> Ratio
  Ratio --> PH[Blood pH]
  PH --> Sensor[Chemoreceptors]
  Sensor --> Lung
  Sensor --> Kidney
```

## Deep Dive 4 — 鍵極性、氫鍵與水 Bond Polarity and Hydrogen Bonding

中文講解：水的異常（高沸點、高比熱、冰浮於水）全源於 O–H 鍵的強極性與氫鍵網絡。每個水分子最多形成 4 個氫鍵，鍵能約 20 kJ/mol，遠弱於共價鍵（O–H 約 463 kJ/mol）卻足以主導蛋白質摺疊與 DNA 鹼基配對。疏水效應本質上是水為了維持氫鍵網絡而排斥非極性基團，這是細胞膜自組裝的驅動力。

Explanation: water's anomalies (high boiling point, high specific heat, ice floating on water) all stem from the strong polarity of the O–H bond and the hydrogen-bond network. Each water molecule can form up to 4 hydrogen bonds, with a bond energy of about 20 kJ/mol — far weaker than a covalent bond (O–H about 463 kJ/mol) yet enough to dominate protein folding and DNA base pairing. The hydrophobic effect is essentially water excluding nonpolar groups in order to maintain its hydrogen-bond network, and this is the driving force for cell-membrane self-assembly.

English: Hydrogen bonds are weak individually, about 20 kJ/mol, but their network explains water anomalies, protein folding, and membrane self-assembly.

推導 Worked example：比較甲烷（CH₄，MW 16）與水（H₂O，MW 18）：分子量相近，沸點卻是 −161°C 對 100°C。C–H 的 Δχ=0.35 幾乎不形成氫鍵供體，分子間只有微弱色散力；O–H 的 Δχ=1.24 形成氫鍵網絡，汽化需額外約 44 kJ/mol。

Worked example: compare methane (CH₄, MW 16) with water (H₂O, MW 18): their molecular weights are similar, yet their boiling points are −161 °C versus 100 °C. The C–H Δχ = 0.35 forms almost no hydrogen-bond donors, so only weak dispersion forces act between molecules; the O–H Δχ = 1.24 forms a hydrogen-bond network, and vaporisation requires an extra about 44 kJ/mol.

真實案例：水凝膠傷口敷料靠親水高分子（如聚乙二醇 PEG 的醚氧氫鍵受體）吸水保濕；相反，人工血管的 ePTFE 材料靠 C–F 鍵低極化率達到疏水抗沾黏——同一個電負度概念，兩個相反的工程選擇。

Real case: hydrogel wound dressings rely on hydrophilic polymers (such as the ether-oxygen hydrogen-bond acceptors of polyethylene glycol, PEG) to absorb water and retain moisture; conversely, ePTFE material for artificial blood vessels relies on the low polarisability of C–F bonds for hydrophobic anti-adhesion — the same electronegativity concept, two opposite engineering choices.

## Deep Dive 5 — 從 SMILES 到藥物相似性 From SMILES to Drug-likeness

中文講解：SMILES 是分子的文字編碼，RDKit 把它解析成分子圖，再計算描述符：分子量、logP（Wildman–Crippen 原子貢獻法估計）、拓撲極性表面積 TPSA、氫鍵供受體數。這些都是模型預測而非測量，logP 預測誤差常達 ±0.5。Veber 2002 指出 TPSA≤140 Å² 且可旋轉鍵≤10 與口服吸收相關性甚至優於部分 Lipinski 項目。

Explanation: SMILES is a text encoding of a molecule; RDKit parses it into a molecular graph and then calculates descriptors: molecular weight, logP (estimated by the Wildman–Crippen atom-contribution method), topological polar surface area (TPSA), and the numbers of hydrogen-bond donors and acceptors. These are all model predictions rather than measurements, and logP prediction error often reaches ±0.5. Veber (2002) pointed out that TPSA ≤ 140 Å² together with ≤ 10 rotatable bonds correlates with oral absorption even better than some Lipinski items.

English: Descriptors computed from SMILES are model estimates. Crippen logP typically carries an error near half a log unit, so treat the second decimal as decoration.

推導 Worked example：布洛芬 SMILES 為 CC(C)Cc1ccc(cc1)C(C)C(O)=O，MW 206.28、logP 3.97、供體 1（羧基）、受體 2（兩個氧）。但它 pKa 約 4.9，在血漿 pH 7.4 下 99.7% 離子化，有效 logD 遠低於 logP；只看 logP 會高估其穿膜能力，這正是 logD 存在的理由。

Worked example: ibuprofen's SMILES is CC(C)Cc1ccc(cc1)C(C)C(O)=O, with MW 206.28, logP 3.97, 1 donor (the carboxyl group), and 2 acceptors (the two oxygens). But its pKa is about 4.9, so at plasma pH 7.4 it is 99.7% ionised and its effective logD is far lower than its logP; looking only at logP would overestimate its membrane-crossing ability, which is exactly why logD exists.

真實案例：苯（benzene）MW 78.11、logP 2.13，四項 Lipinski 全過，程式會說「Good」，但苯是已知致癌物。描述符篩選不看毒性——這提醒我們任何自動化判讀都要標明它沒檢查什麼。

Real case: benzene has MW 78.11 and logP 2.13, passing all four Lipinski criteria, and the program would say 'Good', but benzene is a known carcinogen. Descriptor screening does not look at toxicity — a reminder that any automated interpretation should state what it has not checked.

```mermaid
classDiagram
  class MoleculeAnalyzer
  MoleculeAnalyzer : smiles
  MoleculeAnalyzer : name
  MoleculeAnalyzer : getProperties
  MoleculeAnalyzer : predictBioavailability
  MoleculeAnalyzer : analyzeBondTypes
  class ElectronegativityCalculator
  ElectronegativityCalculator : bondPolarity
  ElectronegativityCalculator : analyzeBiologicalBonds
  MoleculeAnalyzer --> ElectronegativityCalculator
```

## Lab 1：pH 計算器與緩衝設計 pH Calculator and Buffer Design

目標 Objective：用 Python 實作 pH 換算、Henderson–Hasselbalch、緩衝容量、碳酸氫鹽血 pH 與 ABG 判讀。

Objective: use Python to implement pH conversion, Henderson–Hasselbalch, buffer capacity, bicarbonate blood pH, and ABG interpretation.

設計要點：函數先驗證輸入（濃度必須為正）；pH 不應被硬性限制在 0–14——濃酸 pH 可為負，程式只對明顯不合理值警告。以下為改良版片段，修正了原稿滴定等當點後過量鹼濃度的算法。

Design points: functions validate their inputs first (concentrations must be positive); pH should not be rigidly restricted to 0–14 — concentrated acids can have negative pH, so the program only warns about clearly unreasonable values. The improved snippet below corrects the original draft's calculation of excess base concentration after the titration equivalence point.

```python
"""BMED1207 Lab 1: pH, buffers, blood gas."""
import numpy as np
from dataclasses import dataclass

def calculate_ph(h_conc: float) -> float:
    """pH from [H+] in mol/L. Example: 1e-7 -> 7.0"""
    if h_conc <= 0:
        raise ValueError("[H+] must be positive")
    return round(-np.log10(h_conc), 2)

def h_concentration(ph: float) -> float:
    """[H+] in mol/L from pH. Example: 7.4 -> 3.98e-08"""
    return 10 ** (-ph)

@dataclass
class Buffer:
    name: str
    pka: float
    acid_conc: float   # [HA], mol/L
    base_conc: float   # [A-], mol/L

    def ph(self) -> float:
        return round(self.pka + np.log10(self.base_conc / self.acid_conc), 2)

    def capacity(self) -> float:
        """Buffer capacity beta, mol/L per pH unit."""
        ka = 10 ** (-self.pka)
        h = 10 ** (-self.ph())
        c_total = self.acid_conc + self.base_conc
        return round(2.303 * c_total * ka * h / (ka + h) ** 2, 4)

def blood_ph(pco2: float, hco3: float) -> float:
    """PCO2 in mmHg, HCO3- in mmol/L. Normal: 40, 24 -> 7.40"""
    dissolved_co2 = 0.0301 * pco2          # mmol/L, Henry law
    return round(6.1 + np.log10(hco3 / dissolved_co2), 2)

@dataclass
class BloodGas:
    ph: float
    pco2: float   # mmHg
    hco3: float   # mmol/L

    def interpret(self) -> dict:
        out = {"notes": []}
        if self.ph < 7.35:
            out["status"] = "Acidemia"
            if self.pco2 > 45:
                out["primary"] = "Respiratory acidosis"
                out["expected_hco3_acute"] = round(24 + (self.pco2 - 40) / 10, 1)
                out["expected_hco3_chronic"] = round(24 + 3.5 * (self.pco2 - 40) / 10, 1)
            elif self.hco3 < 22:
                out["primary"] = "Metabolic acidosis"
                # Winter formula: expected respiratory compensation
                out["expected_pco2"] = round(1.5 * self.hco3 + 8, 1)
            else:
                out["primary"] = "Mixed acidosis"
        elif self.ph > 7.45:
            out["status"] = "Alkalemia"
            out["primary"] = ("Respiratory alkalosis" if self.pco2 < 35
                              else "Metabolic alkalosis")
        else:
            out["status"] = "Normal pH"
            out["primary"] = None
        out["notes"].append(f"pH {self.ph}, PCO2 {self.pco2}, HCO3 {self.hco3}")
        return out

def titration_curve(pka: float, ka: float, c_acid=0.1,
                    v_acid_ml=50.0, c_base=0.1):
    """Weak acid titrated with strong base; returns volumes, pH."""
    volumes = np.linspace(0, 100, 401)
    ph_values = []
    n_acid0 = c_acid * v_acid_ml / 1000.0
    for v_base in volumes:
        n_base = c_base * v_base / 1000.0
        v_total_l = (v_acid_ml + v_base) / 1000.0
        n_ha, n_a = n_acid0 - n_base, n_base
        if n_a <= 0:
            h = np.sqrt(ka * n_ha / v_total_l)
            ph = -np.log10(h)
        elif n_ha <= 0:
            excess_oh = (n_base - n_acid0) / v_total_l
            if excess_oh <= 0:      # equivalence point: A- hydrolysis
                kb = 1e-14 / ka
                oh = np.sqrt(kb * n_acid0 / v_total_l)
            else:
                oh = excess_oh
            ph = 14 + np.log10(oh)
        else:
            ph = pka + np.log10(n_a / n_ha)
        ph_values.append(ph)
    return volumes, np.array(ph_values)

if __name__ == "__main__":
    for ph in (7.4, 7.0, 4.5, 9.2):
        print(f"pH {ph}: [H+] = {h_concentration(ph):.2e} M")
    print("Normal blood pH:", blood_ph(40, 24))       # 7.40
    print("COPD blood pH:", blood_ph(60, 28))         # 7.27 (see note)
    print("DKA blood pH:", blood_ph(30, 15))          # 7.32
    phosphate = Buffer("Phosphate", pka=7.21, acid_conc=0.05, base_conc=0.05)
    print(phosphate.name, "pH", phosphate.ph(), "beta", phosphate.capacity())
    print(BloodGas(7.20, 25, 12).interpret())         # DKA
    print(BloodGas(7.32, 55, 30).interpret())         # COPD chronic
```

程式解說 Code walkthrough：

Code walkthrough for Lab 1:

- `calculate_ph` 與 `h_concentration` 互為反函數，測試時應驗證 round-trip：h_concentration(calculate_ph(x))≈x。

  `calculate_ph` and `h_concentration` are inverse functions of each other; when testing, verify the round-trip: h_concentration(calculate_ph(x)) ≈ x.
- `Buffer.capacity` 用的是簡化式，忽略水本身的貢獻（2.303×([H⁺]+[OH⁻])），在極端 pH 或極稀緩衝液時誤差明顯，進階版應補上。

  `Buffer.capacity` uses the simplified formula and ignores water's own contribution (2.303×([H⁺] + [OH⁻])); the error becomes obvious at extreme pH or for very dilute buffers, and an advanced version should add it back.
- `blood_ph(60, 28)` 手算：溶解 CO₂=1.806，比值=15.5，log=1.19，pH=7.29 左右（視常數取捨 7.27–7.29）；原稿寫 7.20 是筆誤，寫程式時務必用手算核對至少一個案例。

  Hand calculation for `blood_ph(60, 28)`: dissolved CO₂ = 1.806, ratio = 15.5, log = 1.19, pH ≈ 7.29 (7.27–7.29 depending on rounding of constants); the original draft's 7.20 was a typo, and when writing programs you must check at least one case by hand.
- `titration_curve` 三段式處理：過量酸用弱酸解離近似、緩衝區用 Henderson–Hasselbalch、等當點後用過量 OH⁻，等當點本身用 A⁻ 水解（Kb=Kw/Ka）——這正是等當點 pH>7 的原因。

  `titration_curve` uses a three-regime treatment: excess acid uses the weak-acid dissociation approximation, the buffer region uses Henderson–Hasselbalch, after the equivalence point it uses excess OH⁻, and at the equivalence point itself it uses A⁻ hydrolysis (Kb = Kw/Ka) — which is exactly why the equivalence-point pH > 7.

預期輸出 Expected output（節錄）：

Expected output (excerpt):

```text
pH 7.4: [H+] = 3.98e-08 M
pH 7.0: [H+] = 1.00e-07 M
pH 4.5: [H+] = 3.16e-05 M
pH 9.2: [H+] = 6.31e-10 M
Normal blood pH: 7.4
Phosphate pH 7.21 beta 0.0576
```

## Lab 2：分子視覺化與鍵分析 Molecule Visualization and Bond Analysis

目標 Objective：用 RDKit 從 SMILES 計算描述符與官能基，並用電負度表分析鍵極性；無 RDKit 時程式仍能跑電負度部分。

Objective: use RDKit to calculate descriptors and functional groups from SMILES, and use an electronegativity table to analyse bond polarity; without RDKit the program can still run the electronegativity part.

注意原稿兩處錯誤已修正：`NCC(=O)O` 是甘氨酸（glycine）不是乙醯胺；Lipinski 規則出自 Lipinski 1997 而非 2000 年。

Note that two errors in the original draft have been corrected: `NCC(=O)O` is glycine, not acetamide; and the Lipinski rules come from Lipinski 1997, not from the year 2000.

```python
"""BMED1207 Lab 2: molecules, bond polarity, drug-likeness."""
try:
    from rdkit import Chem
    from rdkit.Chem import Descriptors, rdMolDescriptors
    HAS_RDKIT = True
except ImportError:
    HAS_RDKIT = False
    print("RDKit not installed; electronegativity part still runs.")

class MoleculeAnalyzer:
    def __init__(self, smiles: str, name: str):
        self.smiles, self.name = smiles, name
        self.mol = Chem.MolFromSmiles(smiles) if HAS_RDKIT else None
        if HAS_RDKIT and self.mol is None:
            raise ValueError(f"Invalid SMILES: {smiles}")

    def properties(self) -> dict:
        if not HAS_RDKIT:
            return {"name": self.name, "note": "install rdkit for descriptors"}
        return {
            "name": self.name,
            "formula": rdMolDescriptors.CalcMolFormula(self.mol),
            "mw": round(Descriptors.MolWt(self.mol), 2),
            "h_donors": rdMolDescriptors.CalcNumHDonors(self.mol),
            "h_acceptors": rdMolDescriptors.CalcNumHAcceptors(self.mol),
            "logp": round(Descriptors.MolLogP(self.mol), 2),
            "tpsa": round(Descriptors.TPSA(self.mol), 2),
            "rotatable": rdMolDescriptors.CalcNumRotatableBonds(self.mol),
        }

    def lipinski(self) -> dict:
        """Lipinski 1997 Rule of Five: report, do not hard-reject."""
        p = self.properties()
        if "mw" not in p:
            return {"error": "RDKit required"}
        rules = {"MW<500": p["mw"] < 500, "logP<5": p["logp"] < 5,
                 "HBD<5": p["h_donors"] < 5, "HBA<10": p["h_acceptors"] < 10}
        violations = sum(not ok for ok in rules.values())
        return {"rules": rules, "violations": violations,
                "verdict": "Good" if violations == 0 else
                           "Borderline" if violations == 1 else "Poor"}

FUNCTIONAL_GROUPS = {
    "hydroxyl": "[OX2H]", "carboxyl": "C(=O)[OX2H]",
    "primary_amine": "[NX3H2]", "sulfhydryl": "[SX2H]",
    "ester": "C(=O)O", "amide": "C(=O)N",
}

def functional_groups(smiles: str) -> dict:
    if not HAS_RDKIT:
        return {"error": "RDKit required"}
    mol = Chem.MolFromSmiles(smiles)
    return {name: len(mol.GetSubstructMatches(Chem.MolFromSmarts(pat)))
            for name, pat in FUNCTIONAL_GROUPS.items()}

class Electronegativity:
    CHI = {"H": 2.20, "C": 2.55, "N": 3.04, "O": 3.44, "F": 3.98,
           "P": 2.19, "S": 2.58, "Cl": 3.16, "Na": 0.93, "K": 0.82}

    @classmethod
    def bond(cls, a: str, b: str) -> dict:
        import math
        d = abs(cls.CHI[a] - cls.CHI[b])
        kind = ("Nonpolar covalent" if d < 0.4 else
                "Polar covalent" if d < 1.7 else "Ionic-leaning")
        return {"bond": f"{a}-{b}", "delta_chi": round(d, 2), "type": kind,
                "ionic_fraction": round(1 - math.exp(-d * d / 4), 3),
                "delta_minus_on": a if cls.CHI[a] > cls.CHI[b] else b}

if __name__ == "__main__":
    for smiles, name in [("CCO", "Ethanol"), ("CC(=O)O", "Acetic acid"),
                         ("NCC(=O)O", "Glycine"),
                         ("CC(C)Cc1ccc(cc1)C(C)C(O)=O", "Ibuprofen"),
                         ("c1ccccc1", "Benzene")]:
        m = MoleculeAnalyzer(smiles, name)
        print(m.properties())
        print("  Lipinski:", m.lipinski())
        print("  Groups:", functional_groups(smiles))
    for a, b in [("C", "C"), ("C", "H"), ("C", "O"), ("O", "H"),
                 ("N", "H"), ("Na", "Cl")]:
        print(Electronegativity.bond(a, b))
```

程式解說：`bond` 同時回傳分類與 Pauling 離子性分數，落實分歧 2 的結論——閾值只是標籤，連續數值才是資訊。C–C 的 δ⁻ 方向無意義（Δχ=0），解讀時應忽略。安裝：`pip install numpy matplotlib rdkit`（RDKit 在部分平台需 conda，請查官方文件）。

Code walkthrough: `bond` returns both the classification and the Pauling ionic fraction, implementing the conclusion of Divergence 2 — thresholds are only labels, while the continuous value is the information. The δ⁻ direction for C–C is meaningless (Δχ = 0) and should be ignored when interpreting. Installation: `pip install numpy matplotlib rdkit` (RDKit requires conda on some platforms; check the official documentation).

預期輸出節錄：Ibuprofen MW 206.28、logP 3.97、供體 1、受體 2、violations 0；Benzene MW 78.11、logP 2.13、violations 0（但具毒性，見 Deep Dive 5）；O–H Δχ 1.24、離子性約 0.32；Na–Cl Δχ 2.23、離子性約 0.71。

Expected output excerpt: ibuprofen MW 206.28, logP 3.97, 1 donor, 2 acceptors, 0 violations; benzene MW 78.11, logP 2.13, 0 violations (but toxic — see Deep Dive 5); O–H Δχ 1.24 with ionic fraction about 0.32; Na–Cl Δχ 2.23 with ionic fraction about 0.71.


## 詳解 1 — 為什麼用負對數

[H⁺] 在生理與環境中跨越約 10⁻¹⁴ 到 10⁰ mol/L，線性尺度無法同時顯示血液（4×10⁻⁸）與胃液（3×10⁻²）。負對數把乘法變加法：pH 7.40→[H⁺]=10^(−7.40)=3.98×10⁻⁸ mol/L=39.8 nmol/L；pH 7.10→7.94×10⁻⁸=79.4 nmol/L，恰好兩倍，因為 log₁₀2=0.301。臨床上「pH 只降 0.3」其實是酸負荷翻倍，這是血氣判讀最容易被低估的一點。用 nmol/L 報告（Stewart 派偏好）也有道理，但 pH 已是全球共識與儀器輸出格式。

[H⁺] spans about 10⁻¹⁴ to 10⁰ mol/L in physiology and the environment, and a linear scale cannot display blood (4×10⁻⁸) and gastric juice (3×10⁻²) at the same time. The negative logarithm turns multiplication into addition: pH 7.40 → [H⁺] = 10^(−7.40) = 3.98×10⁻⁸ mol/L = 39.8 nmol/L; pH 7.10 → 7.94×10⁻⁸ = 79.4 nmol/L, exactly double, because log₁₀2 = 0.301. Clinically, 'pH has only fallen by 0.3' actually means the acid load has doubled — the point most easily underestimated in blood-gas interpretation. Reporting in nmol/L (preferred by the Stewart school) also makes sense, but pH is already the global consensus and the instrument output format.

## 詳解 2 — 碳酸氫鹽為何勝出

封閉試管中 pH 7.4、pKa 6.1 的緩衝液 β 很低：比值 20:1，幾乎全是 HCO₃⁻，加鹼幾乎無 HA 可中和。但人體是開放系統：肺把 CO₂ 分壓鎖在 40 mmHg（換氣量可變十倍以上），腎臟每天回收約 4,300 mmol HCO₃⁻ 並排酸。加酸時 HCO₃⁻ 變 CO₂ 被呼出，比例迅速恢復。有效緩衝能力比封閉系統高一個數量級以上。ECMO 與透析機正是把這兩個調控迴路外置，理解這點就理解了兩種機器的控制邏輯。

In a closed test tube, a buffer at pH 7.4 with pKa 6.1 has very low β: the ratio is 20:1, almost all of it is HCO₃⁻, and added base has almost no HA to neutralise it. But the human body is an open system: the lungs lock the CO₂ partial pressure at 40 mmHg (ventilation can vary more than tenfold), and the kidneys reclaim about 4,300 mmol of HCO₃⁻ per day while excreting acid. When acid is added, HCO₃⁻ becomes CO₂ and is exhaled, so the ratio recovers rapidly. The effective buffering capacity is more than an order of magnitude higher than in a closed system. ECMO and dialysis machines externalise exactly these two regulatory loops; understanding this means understanding the control logic of both machines.

## 詳解 3 — 緩衝容量最大值

β=2.303·C·Ka[H⁺]/(Ka+[H⁺])²，對 [H⁺] 求極值可得 [H⁺]=Ka 即 pH=pKa 時最大，β_max=2.303C/4=0.576C。C=0.1 mol/L 時 β_max=0.0576 mol/L/pH。總濃度加倍 β 加倍（線性）；pH 偏離 pKa 一個單位，[H⁺]/Ka=0.1 或 10，括號項=0.1/1.1²=0.0826 對最大值 0.25，β 降至約 33%。所以設計順序是先選對 pKa，再用濃度買容量，但濃度受滲透壓與溶解度限制。

β = 2.303·C·Ka[H⁺]/(Ka + [H⁺])²; taking the extremum with respect to [H⁺] gives the maximum at [H⁺] = Ka, that is, pH = pKa, with β_max = 2.303C/4 = 0.576C. When C = 0.1 mol/L, β_max = 0.0576 mol/L/pH. Doubling the total concentration doubles β (linear); when pH deviates from pKa by one unit, [H⁺]/Ka = 0.1 or 10, the bracketed term = 0.1/1.1² = 0.0826 versus the maximum 0.25, and β falls to about 33%. So the design order is to choose the right pKa first and then buy capacity with concentration, but concentration is limited by osmotic pressure and solubility.

## 詳解 4 — Winter 公式與混合型失衡

代謝性酸中毒時，化學感受器驅動換氣降低 PCO₂，經驗關係為預期 PCO₂=1.5×[HCO₃⁻]+8±2（Winter 1967）。例：HCO₃⁻=12，預期 26±2；實測 25 屬適當代償；實測 40 代表合併呼吸性酸中毒（可能呼吸肌疲勞）；實測 18 代表合併呼吸性鹼中毒（如敗血症過度換氣）。代償永遠不會把 pH 拉回正常，更不會過度代償——pH 若偏向鹼側，必有第二個原發失衡。這條原則可直接寫成程式的健全性檢查。

In metabolic acidosis, chemoreceptors drive ventilation to lower PCO₂, with the empirical relation expected PCO₂ = 1.5×[HCO₃⁻] + 8 ± 2 (Winter 1967). Example: with HCO₃⁻ = 12, the expected value is 26 ± 2; a measured 25 indicates appropriate compensation; a measured 40 indicates concurrent respiratory acidosis (possibly respiratory muscle fatigue); a measured 18 indicates concurrent respiratory alkalosis (such as hyperventilation in sepsis). Compensation never brings pH back to normal, let alone overcompensates — if pH deviates to the alkaline side, there must be a second primary disorder. This principle can be written directly as a sanity check in a program.

## 詳解 5 — 滴定曲線的兩個特徵點

半中和點（加鹼量為等當點一半）：[HA]=[A⁻]，pH=pKa，這是實驗測 pKa 的方法，曲線在此最平坦（β 最大）。等當點：HA 全變 A⁻，A⁻ 水解產生 OH⁻（Kb=Kw/Ka），pH>7。例：0.1 mol/L 乙酸 50 mL 加 0.1 mol/L NaOH 50 mL，等當點 [A⁻]=0.05 mol/L，Kb=1×10⁻¹⁴/1.8×10⁻⁵=5.6×10⁻¹⁰，[OH⁻]=√(5.6×10⁻¹⁰×0.05)=5.3×10⁻⁶，pOH=5.28，pH=8.72。選指示劑要看等當點 pH 而非 7，酚酞（變色 8.2–10）適合、甲基橙不適合。

At the half-neutralisation point (the amount of base added is half that at the equivalence point): [HA] = [A⁻] and pH = pKa; this is the experimental method for measuring pKa, and the curve is flattest here (β is maximal). At the equivalence point: all HA has become A⁻, and A⁻ hydrolyses to produce OH⁻ (Kb = Kw/Ka), so pH > 7. Example: 50 mL of 0.1 mol/L acetic acid plus 50 mL of 0.1 mol/L NaOH gives [A⁻] = 0.05 mol/L at the equivalence point, Kb = 1×10⁻¹⁴/1.8×10⁻⁵ = 5.6×10⁻¹⁰, [OH⁻] = √(5.6×10⁻¹⁰×0.05) = 5.3×10⁻⁶, pOH = 5.28, and pH = 8.72. Indicator choice should be based on the equivalence-point pH rather than 7: phenolphthalein (colour change 8.2–10) is suitable, methyl orange is not.

## 詳解 6 — Δχ 與物態

O–H Δχ=1.24，氫帶顯著 δ⁺，可與鄰近氧的孤對電子形成氫鍵（約 20 kJ/mol）；C–H Δχ=0.35，甲烷分子間只有色散力（約 1–2 kJ/mol）。汽化水需打斷氫鍵網絡，ΔH_vap=44 kJ/mol；甲烷僅 8.2 kJ/mol。於是分子量相近的水沸點 100°C、甲烷 −161°C。同一邏輯解釋蛋白質：主鏈 C=O 與 N–H 的氫鍵穩定 α 螺旋與 β 摺疊，非極性側鏈被水排斥而埋入核心。

For O–H, Δχ = 1.24 and hydrogen carries a significant δ⁺, so it can form hydrogen bonds (about 20 kJ/mol) with lone pairs on neighbouring oxygens; for C–H, Δχ = 0.35 and only dispersion forces (about 1–2 kJ/mol) act between methane molecules. Vaporising water requires breaking the hydrogen-bond network, ΔH_vap = 44 kJ/mol; for methane it is only 8.2 kJ/mol. Hence water, with a similar molecular weight, boils at 100 °C while methane boils at −161 °C. The same logic explains proteins: hydrogen bonds between backbone C=O and N–H stabilise α-helices and β-sheets, while nonpolar side chains are excluded by water and buried in the core.

## 詳解 7 — logP 的甜蜜區與 logD

logP 太低（親水）：穿不過脂質雙層；太高（親脂）：溶不進水相、被脂肪組織滯留、代謝清除快。口服藥常見甜蜜區約 logP 1–3。logP 只算中性型；可離子化藥物在生理 pH 的實際分配用 logD（pH 7.4 下中性+離子型總和）。布洛芬 logP 3.97 看似親脂，但 pKa 4.9 使其在血漿 99.7% 離子化，logD7.4 約 1.2 附近。程式若只報告 logP 不報告 pKa 與 logD，會系統性誤判酸性藥物。

If logP is too low (hydrophilic), the molecule cannot cross the lipid bilayer; if too high (lipophilic), it cannot dissolve in the aqueous phase, is retained by adipose tissue, and is cleared quickly by metabolism. The common sweet spot for oral drugs is about logP 1–3. logP counts only the neutral form; for ionisable drugs, the actual distribution at physiological pH uses logD (the sum of neutral and ionised forms at pH 7.4). Ibuprofen's logP of 3.97 looks lipophilic, but its pKa of 4.9 makes it 99.7% ionised in plasma, with logD7.4 around 1.2. A program that reports only logP without pKa and logD will systematically misjudge acidic drugs.

## 詳解 8 — 布洛芬的離子化與吸收

α=1/(1+10^(pKa−pH))。胃 pH 1.5：α=1/(1+10^3.4)=0.0004，99.96% 中性，理論上易穿膜；小腸 pH 6.5：α=1/(1+10^(−1.6))=0.976，97.6% 離子化。矛盾的是吸收主要在小腸——因為小腸表面積大約 200 m²、停留時間長，且中性型被吸收後平衡不斷補充（pH 分配假說的簡化版忽略了表面積與轉運蛋白）。這是「公式正確但結論要加生理脈絡」的典型例子。

α = 1/(1 + 10^(pKa − pH)). In the stomach at pH 1.5: α = 1/(1 + 10^3.4) = 0.0004, so 99.96% is neutral and theoretically crosses membranes easily; in the small intestine at pH 6.5: α = 1/(1 + 10^(−1.6)) = 0.976, so 97.6% is ionised. Paradoxically, absorption occurs mainly in the small intestine — because its surface area is about 200 m², residence time is long, and as the neutral form is absorbed the equilibrium continuously replenishes it (the simplified pH-partition hypothesis ignores surface area and transporters). This is a typical example of 'the formula is correct but the conclusion needs physiological context'.

## 詳解 9 — 簡化判讀器漏掉什麼

只看 pH/PCO₂/HCO₃⁻ 會漏掉：低白蛋白血症（白蛋白是弱酸，下降造成鹼中毒傾向，Stewart 1983 的弱酸總量項）、高氯性酸中毒（大量生理鹽水輸注）、乳酸與酮體需陰離子間隙（anion gap=Na⁺−Cl⁻−HCO₃⁻，正常約 8–16 mmol/L）區分。DKA 例子中若 Na 140、Cl 100、HCO₃⁻ 12，間隙=28，提示酮酸累積。工程含意：判讀程式的輸入欄位設計本身就是臨床假設，應在介面標明未檢查項目。

Looking only at pH/PCO₂/HCO₃⁻ misses: hypoalbuminaemia (albumin is a weak acid, and its fall creates an alkalosis tendency — the total weak acid term of Stewart 1983), hyperchloraemic acidosis (large-volume normal saline infusion), and lactate and ketone bodies, which require the anion gap (anion gap = Na⁺ − Cl⁻ − HCO₃⁻, normally about 8–16 mmol/L) to distinguish. In the DKA example, if Na is 140, Cl is 100, and HCO₃⁻ is 12, the gap = 28, suggesting ketoacid accumulation. Engineering implication: the input-field design of an interpretation program is itself a clinical assumption, and unchecked items should be labelled in the interface.

## 詳解 10 — RDKit logP 的本質與誤差

RDKit 的 MolLogP 是 Wildman–Crippen 原子貢獻法：把分子拆成原子類型，查表加總貢獻，屬經驗模型而非量子計算或測量。誤差來源：訓練集涵蓋範圍、互變異構體、離子化狀態未處理、分子內氫鍵。典型誤差 ±0.5 log 單位，代表分配係數差約 3 倍。因此輸出 logP 3.97 時，正確讀法是「約 4，誤差半個單位」；做篩選決策應留邊際，不要在 logP=4.9 與 5.1 之間假裝有本質差別。

RDKit's MolLogP is the Wildman–Crippen atom-contribution method: it decomposes a molecule into atom types and sums tabulated contributions, so it is an empirical model rather than a quantum calculation or a measurement. Error sources include the coverage of the training set, tautomers, unhandled ionisation states, and intramolecular hydrogen bonds. A typical error of ±0.5 log units means the partition coefficient differs by about 3-fold. Therefore, when the output is logP 3.97, the correct reading is 'about 4, with an error of half a unit'; screening decisions should leave a margin and not pretend there is an essential difference between logP = 4.9 and 5.1.

## 本週交付清單 Deliverables Checklist

- [ ] 運行 Lab 1，核對正常血 pH 7.40、磷酸鹽 β 0.0576 兩個手算案例

      Run Lab 1 and check the two hand-calculated cases: normal blood pH 7.40 and phosphate β 0.0576.
- [ ] 修改 `blood_ph` 輸入，模擬呼吸性酸中毒（PCO₂ 60、HCO₃⁻ 24）並解釋 pH

      Modify the `blood_ph` inputs to simulate respiratory acidosis (PCO₂ 60, HCO₃⁻ 24) and explain the pH.
- [ ] 畫出乙酸滴定曲線，標出半中和點 pH=pKa 與等當點 pH 約 8.72

      Plot the acetic acid titration curve and mark the half-neutralisation point pH = pKa and the equivalence-point pH of about 8.72.
- [ ] 運行 Lab 2，記錄布洛芬與苯的 Lipinski 結果，並寫一句為何苯「合格」卻危險

      Run Lab 2, record the Lipinski results for ibuprofen and benzene, and write one sentence on why benzene 'passes' yet is dangerous.
- [ ] 用電負度程式比較 O–H、C–H、Na–Cl 的 Δχ 與離子性分數

      Use the electronegativity program to compare the Δχ and ionic fractions of O–H, C–H, and Na–Cl.
- [ ] 回答 10 個深度問題中的任意 3 題，先寫自己的版本再對照詳解

      Answer any 3 of the 10 depth questions, writing your own version first before comparing with the detailed solutions.

## 延伸閱讀 Further Reading

- Henderson 1908 與 Hasselbalch 1917：緩衝方程的原始推導，理解近似假設從何而來。

  Henderson (1908) and Hasselbalch (1917): the original derivation of the buffer equation, to understand where the approximation assumptions come from.
- Stewart 1983：物理化學酸鹼模型，ICU 文獻中與傳統模型的對照討論。

  Stewart (1983): the physicochemical acid–base model, and its contrasting discussion with the traditional model in the ICU literature.
- Lipinski 1997：Rule of Five 原始論文，注意其樣本是已上市口服藥，存在倖存者偏差。

  Lipinski (1997): the original Rule of Five paper; note that its sample consists of marketed oral drugs, so survivorship bias exists.
- Veber 2002：TPSA 與可旋轉鍵對口服吸收的預測，補充 Lipinski 的不足。

  Veber (2002): prediction of oral absorption from TPSA and rotatable bonds, supplementing Lipinski's shortcomings.
- Pauling 1932：電負度概念的提出與離子性經驗公式。

  Pauling (1932): the proposal of the electronegativity concept and the empirical formula for ionic character.
