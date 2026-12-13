# Week 13 Self-Quiz — Biomechanics (BMED2600)

> **Format 形式**：Self-assessment 自我評估 | **Time 時間**：約 45 分鐘
> **Instructions 指引**：先獨立完成全部題目，再對照文末答案與詳解；不要先看答案，否則測不出自己是真懂還是只認得公式。
> **Scope 範圍**：骨的應力—應變、皮質骨與鬆質骨、黏彈性模型、肌腱 toe region、斷裂力學、骨重塑、應力遮蔽與骨支架設計。

本週測驗的核心不是背誦名詞，而是建立一條完整的推理鏈：外力如何變成組織內部的應力與應變，材料結構如何決定剛度與強度，時間如何改變軟組織的反應，以及植入物如何反過來改變骨的生物學命運。每一道題都要求你同時檢查單位、數量級與生理合理性。例如算出骨應變 13% 卻不覺得奇怪，通常代表單位或小數點出了錯；算出安全係數小於 1 卻寫「安全」，則是臨床判斷失效。生物力學的考試分數，一半在計算，一半在這種數量級直覺。

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 應力 | stress, σ | 單位面積受力，單位 Pa 或 MPa |
| 應變 | strain, ε | 長度變化除以原長，無單位，常用 % 或 με |
| 楊氏模量 | Young's modulus, E | 線性區應力—應變斜率，代表剛度 |
| 皮質骨 | cortical bone | 致密外層骨，E 約 15–20 GPa |
| 鬆質骨／小梁骨 | trabecular / cancellous bone | 多孔網絡，表觀 E 約 0.1–2 GPa |
| 表觀密度 | apparent density | 含孔隙的整體密度，g/cm³ |
| 孔隙率 | porosity | 孔隙體積佔總體積比例 |
| 蠕變 | creep | 恆定應力下應變隨時間增加 |
| 應力鬆弛 | stress relaxation | 恆定應變下應力隨時間下降 |
| 黏彈性 | viscoelasticity | 同時具彈性與黏性、反應依賴時間 |
| 鬆弛時間 | relaxation time, τ | η/E，單位秒 |
| 屈服 | yielding | 開始出現不可逆塑性變形 |
| 泊松比 | Poisson's ratio, ν | 橫向應變與軸向應變之比的負值 |
| 應力遮蔽 | stress shielding | 植入物分擔過多負荷令骨被卸載 |
| 骨重塑 | bone remodelling | 破骨吸收與成骨形成之間的平衡 |
| 斷裂韌性 | fracture toughness, K_IC | 抵抗裂紋擴展的能力，MPa√m |
| 安全係數 | safety factor | 失效負荷除以工作負荷 |
| 趾區 | toe region | 肌腱低剛度的初始非線性區 |
| 膠原捲曲 | collagen crimp | 膠原纖維的波浪狀捲曲結構 |
| 支架剛度 | scaffold stiffness, k | 力除以位移，N/mm |

```mermaid
mindmap
  root((Week 13 Biomechanics))
    Bone mechanics
      Stress and strain
      Cortical bone
      Trabecular bone
    Viscoelasticity
      Maxwell model
      Kelvin Voigt model
      Fung QLV
    Soft tissue
      Toe region
      Collagen crimp
    Failure
      Von Mises
      Fracture toughness
    Adaptation
      Wolff law
      Frost mechanostat
      Stress shielding
    Design
      Gibson Ashby
      Scaffold porosity
```

## 5 個核心心智模型

### 模型 1：應力—應變即材料身分證 — Hooke 1678

- **機制 Mechanism**：在小應變線性區，σ = Eε。E 不是「強度」，而是斜率；屈服應力與極限應力才描述何時壞。把剛度、強度、韌性混為一談，是本週最常見的錯誤。
- **BME 應用**：由負荷與截面積算 σ，再由 E 預測 ε 與位移，用於骨折固定、支架與假體初步設計。
- **具體數字**：皮質骨 E 約 18 GPa、拉伸屈服約 120 MPa 量級，對應屈服應變約 0.67%；日常步行骨應變多在 500–2000 με，即 0.05–0.2%，遠低於屈服。

### 模型 2：多孔結構的冪律縮放 — Gibson 1985

- **機制 Mechanism**：Gibson 1985 與 Gibson 及 Ashby 的多孔固體理論指出，開孔泡沫的表觀模量隨相對密度的平方縮放，因為小梁主要以彎曲而非軸向壓縮變形。密度減半，剛度約變成四分之一。
- **BME 應用**：解釋骨質疏鬆時密度小幅下降卻令剛度與強度大幅跌落，也指導 3D 打印骨支架以孔隙率調節剛度。
- **具體數字**：相對密度由 0.2 升至 0.4，E 變為 4 倍；支架題中目標 E = 500 MPa 對應表觀密度約 0.73 g/cm³、孔隙率約 61.6%。

### 模型 3：彈簧—阻尼器拼出時間依賴 — Maxwell 1867

- **機制 Mechanism**：Maxwell 1867 的串聯模型能鬆弛應力，Kelvin 與 Voigt 的並聯模型能描述有界蠕變。串聯代表同一應力、應變相加；並聯代表同一應變、應力相加。先想拓撲，再寫方程，幾乎不會背反。
- **BME 應用**：肌腱、韌帶、軟骨、皮膚與血管壁都呈蠕變與鬆弛，影響矯形牽引、縫合張力與組織工程支架的長期變形。
- **具體數字**：E = 2 GPa、η = 10 GPa·s 時 τ = 5 s；經過一個 τ，Kelvin-Voigt 蠕變達平衡值的 63.2%，Maxwell 鬆弛則跌至初值的 36.8%。

### 模型 4：軟組織的非線性來自結構招募 — Fung 1972

- **機制 Mechanism**：Fung 1972 起發展的準線性黏彈性 QLV 把瞬時彈性反應與時間鬆弛分離。肌腱 toe region 則源於膠原捲曲逐步拉直與纖維逐漸被招募，剛度隨應變上升，呈 J 形曲線。
- **BME 應用**：韌帶重建移植物、血管移植物與皮膚替代物都不能用單一 E 描述，必須報告應變範圍與加載速率。
- **具體數字**：肌腱 toe region 約在 0–2% 應變、模量約 5–10 MPa 量級；進入線性區後模量可達約 500–1500 MPa，相差約百倍。

### 模型 5：骨是會讀應變的活材料 — Wolff 1892 與 Frost 1987

- **機制 Mechanism**：Wolff 1892 提出骨結構適應力學環境；Frost 1987 的 mechanostat 把應變大小映射為吸收、維持或形成。骨細胞網絡感知流體剪切與基質應變，再調節破骨與成骨細胞。
- **BME 應用**：解釋太空飛行與臥床的骨流失、運動的成骨效應，以及髖假體應力遮蔽造成的假體周圍骨吸收。
- **具體數字**：教學簡化常以約 800 με 以下偏吸收、800–1500 με 維持、1500 με 以上偏形成；文獻閾值因部位與量測方法而異，不可當作普適常數。

```mermaid
flowchart TD
  A[External load 外力] --> B[Stress 應力]
  B --> C[Strain 應變]
  C --> D{Strain level 應變水平}
  D -->|Too low 太低| E[Resorption 骨吸收]
  D -->|Physiological 生理區| F[Maintenance 維持]
  D -->|High but safe 偏高| G[Formation 骨形成]
  D -->|Excessive 過高| H[Damage 損傷]
  E --> I[Lower density 密度下降]
  G --> J[Higher density 密度上升]
  I --> C
  J --> C
```

## 3 個根本分歧

### 分歧 1：骨重塑的控制變量是應變、應變能，還是流體剪切？

- **甲方**：Frost 1987 一系以峰值應變閾值為核心，簡單、可量測、能預測應力遮蔽的方向。
- **乙方**：細胞層面研究強調骨小管內流體剪切、應變速率與加載頻率；同樣峰值應變，靜態負荷幾乎不促成骨，動態負荷才有效。
- **含義 Implication**：設計復康負荷或植入物時，只報「應變 1000 με」並不足夠，還要交代頻率、循環次數與休息間隔。

### 分歧 2：von Mises 準則能否用於皮質骨？

- **甲方**：von Mises 1913 的畸變能準則對延性金屬極成功，計算方便，骨在某些加載下亦有屈服後變形，故有限元分析常用它作等效應力指標。
- **乙方**：皮質骨是各向異性、拉壓不對稱且偏脆的材料，拉伸強度低於壓縮強度；單一 von Mises 值會掩蓋方向與拉壓差異，Tsai-Wu 或最大主應變等準則可能更合適。
- **含義 Implication**：考試選「延性材料」是對的；做研究設計時則必須說明準則的適用邊界，不能把金屬準則無條件搬到骨。

### 分歧 3：骨支架應追求剛度匹配，還是生物學優先？

- **甲方**：剛度匹配派認為支架 E 應接近鬆質骨約 500 MPa，避免應力遮蔽與界面微動，力學環境對了骨才長得好。
- **乙方**：生物學派指出孔徑、連通性、滲透率與降解速率同樣決定血管長入與細胞遷移；一塊剛度完美但孔隙不連通的支架，臨床上仍會失敗。
- **含義 Implication**：PQ2 的正確答案不是單一密度數字，而是密度、孔隙率、強度、疲勞、滲透與降解的多目標折衷。

```mermaid
graph LR
  A[Scaffold design 支架設計] --> B[Stiffness 剛度]
  A --> C[Strength 強度]
  A --> D[Porosity 孔隙率]
  A --> E[Permeability 滲透率]
  A --> F[Degradation 降解]
  B --> G[Load sharing 負荷分擔]
  D --> H[Cell migration 細胞遷移]
  E --> I[Nutrient transport 營養輸送]
  F --> J[New bone growth 新骨生長]
  G --> K[Clinical success 臨床成功]
  H --> K
  I --> K
  J --> K
```

## 10 個深度問題

1. 為什麼 E 高不代表強度高？請用皮質骨與肌腱的數字說明剛度、強度、韌性三者的分別。
2. 鬆質骨密度只跌 20%，剛度卻跌約 36%，為什麼？這對骨質疏鬆篩查有何含義？
3. Maxwell 與 Kelvin-Voigt 各自「做不到」什麼？為何真實組織通常需要 Standard Linear Solid 或更複雜模型？
4. 同一塊肌腱在 toe region 與線性區的模量相差百倍，報告「肌腱 E」時必須附上甚麼條件才有意義？
5. QLV 的可分離假設 σ(t) = G(t)σ^e(ε) 在甚麼情況下會失效？如何用實驗檢驗？
6. 為何裂紋長度以平方根進入斷裂公式？裂紋由 3 mm 增至 12 mm，斷裂應力變成多少？
7. 髖假體用更硬的鈷鉻合金而非鈦合金，力學與生物學後果各是甚麼？
8. 安全係數 0.82 代表甚麼？臨床上你會如何向醫生報告，而非只報一個數字？
9. 支架孔隙率由 62% 提高到 80%，剛度、滲透率與強度分別如何變？何時值得這樣做？
10. 步行時骨應變只有約 1000 με，為何 Frost 閾值與日常活動不矛盾？靜態站立與跳躍的差別在哪？

## 核心方程 Core Equations

應力與應變的基本定義，F 為軸向力，A 為截面積，ΔL 為伸長，L₀ 為原長：

$$
\sigma = \frac{F}{A}, \qquad \varepsilon = \frac{\Delta L}{L_0}, \qquad \sigma = E\varepsilon
$$

**數值例**：d = 6 mm 時 A = π(3 mm)² = 28.27 mm²；F = 8482 N，σ = 8482 / 28.27 = 300 N/mm² = 300 MPa。記住 1 N/mm² = 1 MPa，這是本週最省時的單位換算。

Kelvin-Voigt 蠕變方程，σ₀ 為階躍應力，τ = η/E 為遲滯時間：

$$
\varepsilon(t) = \frac{\sigma_0}{E}\left(1 - e^{-t/\tau}\right), \qquad \tau = \frac{\eta}{E}
$$

**數值例**：σ₀ = 20 MPa、E = 2 GPa、η = 10 GPa·s，τ = 5 s，平衡應變為 1%；t = 5 s 時 ε = 0.632%。

Gibson-Ashby 多孔縮放，ρ 為表觀密度，ρ_s 為固體密度，C 為結構常數：

$$
\frac{E}{E_s} = C\left(\frac{\rho}{\rho_s}\right)^2
$$

**數值例**：本卷支架式 E = 3390(ρ/1.9)² MPa；ρ = 0.73 g/cm³ 時 E ≈ 500 MPa，正是 PQ2 的目標。

斷裂力學的應力強度因子，Y 為幾何因子，a 為裂紋長度：

$$
K = Y\sigma\sqrt{\pi a}, \qquad \sigma_f = \frac{K_{IC}}{Y\sqrt{\pi a}}
$$

**數值例**：K_IC = 4 MPa√m、a = 3 mm、Y = 1，σ_f ≈ 41.2 MPa；若工作應力 50 MPa，安全係數只有 0.82。

```mermaid
sequenceDiagram
  participant L as Load 負荷
  participant B as Bone 骨
  participant C as Cells 細胞
  participant R as Remodelling 重塑
  L->>B: Apply force 施力
  B->>B: Stress and strain 應力應變
  B->>C: Fluid shear 流體剪切
  C->>R: Signals 訊號
  R->>B: Formation or resorption 形成或吸收
  B-->>L: New stiffness 新剛度
```

## Part I: Multiple Choice Questions (10 × 3 pts = 30 pts)

**Q1.** 骨試樣直徑 d = 6 mm，拉伸力 F = 8482 N，拉伸應力 σ 是多少？
- (A) 50 MPa
- (B) 150 MPa
- (C) 200 MPa
- (D) 300 MPa
- (E) 450 MPa

**Q2.** 皮質骨楊氏模量與鬆質骨表觀模量的關係最接近哪一項？
- (A) 兩者相近
- (B) 皮質骨約 10 倍
- (C) 皮質骨約 20 倍
- (D) 皮質骨約 100 倍
- (E) 鬆質骨較高

**Q3.** Kelvin-Voigt 模型在恆定應力 σ₀ 下，應變會如何？
- (A) 無界線性增加
- (B) 漸近 σ₀/E
- (C) 瞬間跳到 σ₀/E
- (D) 指數下降
- (E) 保持不變

**Q4.** 哪個模型預測恆定應變下的應力鬆弛？
- (A) 只有 Kelvin-Voigt
- (B) 只有 Maxwell
- (C) 兩者皆可
- (D) 兩者皆不可
- (E) 只有 Standard Linear Solid

**Q5.** Fung 準線性黏彈性 QLV 中，t 時刻應力的核心形式是？
- (A) σ = Eε
- (B) σ(t) = G(t)σ^e(ε)，彈性與鬆弛可分離
- (C) σ(t) = σ₀e^(−t/τ)
- (D) σ(t) = σ₀t/η
- (E) 一般卷積積分形式

**Q6.** von Mises 應力準則最適合預測哪類材料屈服？
- (A) 脆性陶瓷
- (B) 延性材料如金屬
- (C) 只有黏彈性材料
- (D) 只有複合材料
- (E) 所有材料同等適用

**Q7.** 皮質骨泊松比約為多少？
- (A) 0.05
- (B) 0.15
- (C) 0.30
- (D) 0.60
- (E) 0.90

**Q8.** Gibson-Ashby 模型 E ∝ ρ²，表觀密度由 0.2 增至 0.4 g/cm³，表觀模量變為？
- (A) 2 倍
- (B) 3 倍
- (C) 4 倍
- (D) √2 倍
- (E) 8 倍

**Q9.** 股骨髖假體的「應力遮蔽」指甚麼？
- (A) 骨吸收過多應力
- (B) 植入物承擔本應由骨承擔的負荷，令骨吸收
- (C) 骨折處應力集中
- (D) 彈性失配令假體疲勞
- (E) 骨水泥界面剪應力

**Q10.** Maxwell 模型鬆弛時間 τ = η/E 的單位是？
- (A) Pa·s
- (B) Pa/s
- (C) s
- (D) 1/s
- (E) 無單位

## Part II: Short Answer Questions (5 × 6 pts = 30 pts)

**SQ1.** 皮質骨試樣 L₀ = 40 mm、直徑 10 mm，負荷 F = 18850 N。
(a) 工程應力 σ；(b) E = 18 GPa 時工程應變 ε；(c) σ_yield = 120 MPa，是否已屈服？

**SQ2.** 比較 Maxwell 與 Kelvin-Voigt：(a) 微分方程；(b) 階躍應力下的瞬時應變；(c) 各自較適合描述體內哪種行為。

**SQ3.** 定義肌腱／韌帶的 toe region，說明微結構機制、近似應變範圍與該區模量。

**SQ4.** 股骨頸裂紋 a = 3 mm，K = Yσ√(πa)，Y = 1.0，K_IC = 4 MPa√m。求斷裂應力；若體重造成 σ = 50 MPa，安全係數多少？

**SQ5.** 解釋 Frost mechanostat 骨重塑理論，包括應變閾值區與形成、吸收、靜止反應。

## Part III: Problem-Solving Questions (2 × 20 pts = 40 pts)

**PQ1. [20 pts] Viscoelastic Model Fitting 黏彈性模型擬合**

Kelvin-Voigt 元件 E = 2 GPa、η = 10 GPa·s，t = 0 施加階躍應力 σ₀ = 20 MPa。
(a) 鬆弛／遲滯時間 τ；(b) ε(t) 方程及 t = 1、5、10 s 的 ε；(c) t = 0 與 10 s 的應變率；
(d) 標距 L₀ = 25 mm，t = 10 s 的 ΔL；(e) 應變達平衡值 63.2% 的時間；(f) 此材料較像骨、肌腱還是軟骨？以 E 大小論證。

**PQ2. [20 pts] Trabecular Bone Scaffold Design 鬆質骨支架設計**

設計 3D 打印支架填補脛骨缺損，尺寸 10 × 10 × 15 mm。
(a) 用 E = 3390(ρ/1.9)² MPa，求匹配鬆質骨 E_target = 500 MPa 的表觀密度；
(b) 孔隙率 P = 1 − ρ/ρ_solid，ρ_solid = 1.9 g/cm³；
(c) 支架剛度 k = EA/L，L = 15 mm、A = 100 mm²；
(d) 早期活動負荷 F = 500 N，求 σ 與 ε，是否在彈性限內；
(e) 除剛度外，舉兩項關鍵力學性質並說明臨床重要性。

```mermaid
stateDiagram-v2
  [*] --> Unloaded 未負荷
  Unloaded --> Elastic 彈性變形: small load 小負荷
  Elastic --> Toe 拉直捲曲: tendon stretch 肌腱拉伸
  Toe --> Linear 線性區: fibres recruited 纖維招募
  Linear --> Yield 屈服: high stress 高應力
  Yield --> Failure 失效: overload 過載
  Elastic --> Unloaded: unload 卸載
  Failure --> [*]
```

## Deep Dive 1：骨的應力、應變與數量級直覺

皮質骨 E 約 18 GPa，鬆質骨表觀 E 約 0.1–2 GPa，兩者相差約一個數量級以上，本卷以約 20 倍為典型答案。注意「表觀」二字：鬆質骨小梁本身的組織模量並不低，低的是含孔隙整體結構的等效模量。這正是 Gibson 1985 多孔模型的用武之地——結構決定等效性質。

**Worked example 例題**：SQ1 中 A = π(5 mm)² = 78.54 mm²，σ = 18850 / 78.54 = 240 MPa，ε = 240 / 18000 = 1.33%。屈服應力只有 120 MPa，故線性外推的 1.33% 其實不會以彈性形式出現，骨早已屈服甚至斷裂。考試陷阱正在於此：算得出數字不等於物理上成立，必須回頭檢查屈服。

**Real case 真實案例**：老年人跌倒時股骨頸承受彎曲加扭轉，局部拉應力遠高於平均壓應力；只用 F/A 估算會嚴重低估風險。這也是為何髖部骨折多發生在股骨頸而非骨幹。

## Deep Dive 2：Maxwell、Kelvin-Voigt 與 Standard Linear Solid

Maxwell 串聯：σ + τσ̇ = ηε̇。階躍應力下有瞬時彈性應變 σ₀/E，之後以 σ₀/η 線性蠕變，無界；恆定應變下應力指數鬆弛。Kelvin-Voigt 並聯：σ = Eε + ηε̇。階躍應力下應變由零漸近 σ₀/E，有界蠕變；但它不能描述真正的應力鬆弛，因為恆定應變下 ε̇ = 0，σ = Eε 恆定。

真實組織兩者兼有：既有瞬時反應，又有有界蠕變與鬆弛，故 Standard Linear Solid 把一個 Maxwell 支路與彈簧並聯，三參數即可同時捕捉三種現象。Fung 1972 的 QLV 更進一步，容許大應變非線性彈性與時間鬆弛分離，適合血管、皮膚等軟組織。

**Worked example 例題**：PQ1 中 τ = 5 s，ε(1) = 0.18%、ε(5) = 0.63%、ε(10) = 0.86%，應變率由 0.002 /s 跌至 0.00027 /s。E = 2 GPa 遠高於軟骨約 0.5–1 MPa 的平衡模量，接近鬆質骨上限或肌腱線性區量級，絕非軟骨；原答案稱「接近骨」應修正為「接近鬆質骨／肌腱量級，遠低於皮質骨 18 GPa」。

## Deep Dive 3：肌腱 toe region 與膠原招募

肌腱應力—應變呈 J 形：toe region 約 0–2% 應變，膠原捲曲逐步拉直，模量僅約 5–10 MPa；線性區纖維全被招募，模量升至約 500–1500 MPa；再往上是屈服與漸進撕裂，失效应變約 8–12%。低剛度 toe 區的功能是容許關節小幅活動而不產生過大張力，線性區則有效傳力。

**Real case 真實案例**：前十字韌帶重建若移植物預張力過大，會消除 toe region 的緩衝，令膝關節過緊、軟骨接觸壓上升；預張力不足則關節鬆弛。手術張力調節本質上是在 J 形曲線上選工作點。

```mermaid
classDiagram
  class ViscoelasticModel {
    +modulus E
    +viscosity eta
    +timeConstant tau
    +creep()
    +relaxation()
  }
  class Maxwell {
    +series spring dashpot
    +stress relaxation
  }
  class KelvinVoigt {
    +parallel spring dashpot
    +bounded creep
  }
  class StandardLinearSolid {
    +three parameters
    +creep and relaxation
  }
  ViscoelasticModel <|-- Maxwell
  ViscoelasticModel <|-- KelvinVoigt
  ViscoelasticModel <|-- StandardLinearSolid
```

## Deep Dive 4：斷裂力學與安全係數的臨床語言

Griffith 1921 的能量觀點與 Irwin 1957 的應力強度因子指出，裂紋尖端應力集中令整體斷裂應力遠低於材料理論強度。K_IC = 4 MPa√m 的皮質骨，3 mm 裂紋已令 σ_f 跌至約 41 MPa。安全係數 41.2 / 50 = 0.82，小於 1，代表預測在日常負荷下即斷裂，屬高風險，臨床上應考慮保護性負重、影像追蹤或預防性固定，而非只寫「不安全」三字。

**Worked example 例題**：裂紋增至 12 mm，σ_f = 4 / √(π × 0.012) ≈ 20.6 MPa，恰為原來一半，因為 σ_f ∝ 1/√a。裂紋長度四倍、強度減半，這條平方根律是深度問題 6 的答案核心。

## Deep Dive 5：應力遮蔽、Wolff 定律與支架設計

Huiskes 1987 等人的有限元研究量化了髖假體應力遮蔽：鈦合金 E 約 110 GPa、鈷鉻合金約 210 GPa，均遠高於皮質骨約 18 GPa，假體分擔負荷令近端股骨應變跌入吸收區，出現假體周圍骨流失。對策包括低模量鈦合金、多孔表面促骨長入、以及更貼近生理的負荷傳遞設計。

支架設計是同一原理的反面：PQ2 目標 E = 500 MPa 對應 ρ ≈ 0.73 g/cm³、孔隙率約 61.6%、k ≈ 3333 N/mm；F = 500 N 時 σ = 5 MPa、ε = 1%，在鬆質骨彈性範圍附近但已不算寬裕。除剛度外，抗壓強度決定會否塌陷，疲勞抗力決定步行循環下能否存活，滲透率決定細胞與血管能否長入，降解速率須與新骨形成匹配。

**Real case 真實案例**：脛骨平台缺損支架若孔隙率太低，剛度達標但中央缺血壞死；孔隙率太高則早期塌陷。61.6% 是力學與生物學之間的折衷點，而非唯一正確數字。

## 詳解 1：剛度、強度、韌性不可混談

E 是斜率，強度是峰值應力，韌性是曲線下面積。皮質骨 E 約 18 GPa、拉伸強度約 120–150 MPa；肌腱線性區 E 約 1 GPa、強度約 50–100 MPa。骨剛而脆，肌腱較柔但失效应變大。選材料時三者要分開報告。

## 詳解 2：密度跌 20%，剛度跌 36%

E ∝ ρ²，0.8² = 0.64，故剛度跌 36%。含義是骨密度量測的小誤差會放大為力學風險的大誤差，篩查閾值附近的病人需要結合跌倒風險與微結構資訊，不能只看單一 T 值。

## 詳解 3：兩模型各自的盲點

Maxwell 蠕變無界，像流體；Kelvin-Voigt 無瞬時應變且不鬆弛。真實組織有瞬時反應、有界蠕變與鬆弛，故需 Standard Linear Solid 或 QLV。判斷模型先看拓撲：串聯鬆弛、並聯蠕變。

## 詳解 4：報告肌腱模量必須附條件

必須附應變範圍、加載速率、預處理循環與量測方向。toe 區約 5–10 MPa、線性區約 500–1500 MPa，只寫「E = 1 GPa」而不寫區間，等於沒有報告。

## 詳解 5：QLV 可分離假設的檢驗

若不同應變水平下歸一化鬆弛曲線 G(t) 重合，可分離成立；若高應變鬆弛明顯較快或較慢，假設失效，需非線性黏彈性模型。實驗上做多階躍鬆弛並疊加比較即可檢驗。

## 詳解 6：平方根律的由來與計算

裂紋尖端應力場強度 K ∝ σ√a，K 達 K_IC 即擴展，故 σ_f ∝ 1/√a。a 由 3 mm 增至 12 mm，σ_f 由 41.2 MPa 跌至約 20.6 MPa。

## 詳解 7：更硬假體的代價

鈷鉻合金 E 約 210 GPa 約為鈦合金 110 GPa 的兩倍，假體本身更不易變形，但應力遮蔽更嚴重，近端骨吸收與鬆動風險上升。力學「更強」不等於生物學「更好」。

## 詳解 8：安全係數 0.82 的報告方式

應報告：預測斷裂應力約 41 MPa，低於估計工作應力 50 MPa，安全係數 0.82，日常負荷下有斷裂風險，建議保護性負重並轉介骨科評估。數字加行動，才是臨床語言。

## 詳解 9：孔隙率升至 80% 的取捨

相對密度由 0.384 跌至 0.2，E 按平方跌至約 500 × (0.2/0.384)² ≈ 136 MPa，強度同步大跌，但滲透率與血管長入改善。非負重部位或已有固定分擔負荷時，這種取捨可能值得。

## 詳解 10：Frost 閾值與日常活動

步行應變約 500–1500 με 正落在維持區，故日常活動足以維持骨量；靜態站立應變雖有但無動態流體流動，成骨刺激弱；跳躍應變更高且速率快，刺激形成。這解釋了為何運動處方強調動態與多樣負荷。

## Answer Key 答案表

### MCQ Answers

| Q | Answer | Explanation 說明 |
|---|---|---|
| 1 | **D** 300 MPa | A = 28.27 mm²，σ = 8482 / 28.27 = 300 MPa |
| 2 | **C** 約 20 倍 | 皮質骨約 18 GPa，鬆質骨表觀約 0.1–2 GPa |
| 3 | **B** | Kelvin-Voigt 蠕變漸近 σ₀/E |
| 4 | **B** | Maxwell 恆應變下指數鬆弛 |
| 5 | **B** | QLV 可分離形式；E 為一般卷積表述，非 QLV 特徵 |
| 6 | **B** | von Mises 為延性材料畸變能準則 |
| 7 | **C** | 皮質骨 ν 約 0.28–0.35 |
| 8 | **C** 4 倍 | E ∝ ρ²，密度加倍剛度四倍 |
| 9 | **B** | 假體卸載骨，依 Wolff 定律骨吸收 |
| 10 | **C** s | (Pa·s) / Pa = s |

### Short Answer Solutions

**SQ1**：(a) σ = 240 MPa；(b) ε = 1.33%（線性外推）；(c) 240 > 120 MPa，已屈服並可能斷裂，線性應變不再成立。

**SQ2**：Maxwell 串聯，σ + τσ̇ = ηε̇，有瞬時應變，擅長鬆弛；Kelvin-Voigt 並聯，σ = Eε + ηε̇，無瞬時應變，擅長有界蠕變，常見於聚合物與軟組織蠕變描述。

**SQ3**：toe region 約 0–2% 應變，膠原捲曲拉直與纖維招募造成低剛度，模量約 5–10 MPa，遠低於線性區。

**SQ4**：σ_f = 4 / √(π × 0.003) ≈ 41.2 MPa；安全係數 = 41.2 / 50 = 0.82，小於 1，高斷裂風險。

**SQ5**：教學簡化：約 800 με 以下偏吸收、800–1500 με 維持、1500 με 以上偏形成、過高則損傷。文獻閾值因部位與方法而異，Frost 1987 原意是應變控制的重塑開關，而非普適常數表。

### Problem Solutions

**PQ1**：(a) τ = 10 / 2 = 5 s。(b) ε(t) = 0.01(1 − e^(−t/5))；ε(1) = 0.0018、ε(5) = 0.0063、ε(10) = 0.0086。(c) 應變率 t = 0 時 0.002 /s，t = 10 s 時約 0.00027 /s。(d) ΔL = 0.0086 × 25 = 0.215 mm。(e) t = τ = 5 s。(f) E = 2 GPa 接近鬆質骨上限／肌腱線性區量級，遠高於軟骨、遠低於皮質骨。

**PQ2**：(a) ρ = 1.9√(500/3390) ≈ 0.73 g/cm³。(b) P = 1 − 0.73/1.9 ≈ 61.6%。(c) k = 500 × 100 / 15 ≈ 3333 N/mm。(d) σ = 5 MPa、ε = 1%，在彈性範圍附近但餘裕不大。(e) 抗壓強度防塌陷、疲勞抗力耐步行循環、滲透率利細胞遷移、降解速率配新骨形成，任選兩項並說明臨床理由。

## Self-Scoring Guide 自我評分

| Score 分數 | Grade 等級 | Interpretation 解讀 |
|---|---|---|
| 85–100 | A | 優秀，可進入 Week 14 |
| 70–84 | B | 良好，重溫低分題型 |
| 55–69 | C | 合格，重讀筆記再做題 |
| < 55 | D | 需大幅重溫 Week 13 全部材料 |

最後提醒：交卷前逐題檢查三件事——單位是否一致、數量級是否合理、結論是否回答了臨床問題。生物力學的專業判斷，正是這三件事的總和。
