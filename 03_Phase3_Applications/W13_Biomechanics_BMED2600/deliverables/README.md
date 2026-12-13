# Week 13 Deliverables — Biomechanics (BMED2600) 生物力學功課

> **Due 截止**: End of Week 13 weekend (Sunday midnight) 第 13 週週日午夜
> **Submission 提交**: Push to `03_Phase3_Applications/W13_Biomechanics_BMED2600/deliverables/`
> **主題 Theme**: 髖關節假體股骨柄 hip prosthesis femoral stem、應力遮蔽 stress shielding、肌腱黏彈性 tendon viscoelasticity

本週三份 deliverables 不是三件互不相干的功課，而是一條完整的生物力學推理鏈：
先算一根金屬柄在人體載荷下會不會斷，再問它會不會因為太硬而令周圍骨頭消失，
最後用肌腱的應力鬆弛數據提醒自己：活組織不是胡克彈簧，它的反應取決於時間。
只會代公式的人會交出數字；理解機制的人會交出設計判斷。
This week connects implant mechanics, bone adaptation, and soft-tissue
viscoelasticity into one engineering argument about load, stiffness, and time.

提交前自檢 submission checklist：

- [ ] Deliverable 1：2000–2500 words 技術報告 PDF + Python code
- [ ] Deliverable 2：1000–1500 words 計算報告 + Python notebook
- [ ] Deliverable 3：300–500 words 反思日誌 reflection log
- [ ] 所有數字有單位 units、所有假設 assumptions 明確寫出
- [ ] 圖表有軸標籤 axis labels、圖例 legend 與標題 title
- [ ] 結論有工程理據 justification，而非只說「某材料最好」

```mermaid
flowchart TD
    A[單腳站立載荷] --> B[股骨柄應力分析]
    B --> C[材料比較]
    C --> D[應力遮蔽分析]
    D --> E[設計建議]
    F[肌腱鬆弛數據] --> G[黏彈性模型擬合]
    G --> H[時間依賴性詮釋]
    E --> I[反思日誌]
    H --> I
```

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 全髖關節置換 | total hip arthroplasty, THA | 以人工股骨柄與髖臼杯取代病變髖關節 |
| 無骨水泥股骨柄 | cementless femoral stem | 靠壓配與骨長入固定 |
| 應力集中係數 | stress concentration factor, Kt | 幾何突變處峰值應力與名義應力之比 |
| 等效應力 | von Mises equivalent stress | 把多軸應力狀態化成單一屈服判據 |
| 安全係數 | safety factor, SF | 屈服強度除以工作應力 |
| 應力遮蔽 | stress shielding | 硬植入物搶走載荷，令骨受力不足 |
| 機械恆定器 | mechanostat | Frost 提出骨適應的應變閾值框架 |
| 骨吸收 | bone resorption | 破骨細胞移除骨質 |
| 骨長入 | osseointegration / bone ingrowth | 骨長入多孔塗層形成生物固定 |
| Gruen 分區 | Gruen zones | 股骨柄周圍七個放射學分區 |
| 應力鬆弛 | stress relaxation | 恆定應變下應力隨時間下降 |
| 蠕變 | creep | 恆定應力下應變隨時間增加 |
| 鬆弛時間 | relaxation time, tau | 應力衰減至約 37% 所需時間尺度 |
| 平衡應力 | equilibrium stress | 長時間後不消失的應力分量 |
| 準線性黏彈性 | quasi-linear viscoelasticity, QLV | Fung 分離應變非線性與時間函數的理論 |
| 殘差 | residual | 實測值減模型預測值 |
| 剛度 | stiffness | 結構抵抗變形能力，含材料與幾何 |
| 彈性模量 | Young's modulus, E | 材料本身的應力應變斜率 |

## 5 個核心心智模型

### 模型 1：載荷路徑先於材料強度 Load path before material strength — Pauwels 1965

機制 mechanism：髖關節反作用力不沿股骨柄軸線作用。股骨頭中心偏離柄軸約
40–50 mm，於是同一股力同時產生軸向壓縮與彎矩 bending moment；頸部與柄外側
承受拉應力。Pauwels 1965 的髖部生物力學分析奠定了「偏心載荷造成彎曲」的圖像。
BME 應用：設計股骨柄時，截面形狀與頸長的影響往往大於把材料換成更強合金。
具體數字：本週 F = 2500 N、偏心距 e = 40 mm 時 M = 100 N·m；下文算出彎曲應力
約 89 MPa，是軸向應力 6.25 MPa 的十四倍。只算 σ = F/A 會嚴重低估危險截面。

### 模型 2：剛度不匹配會改寫生物學 Stiffness mismatch rewrites biology — Frost 1987

機制：骨不是被動支架，而是會感測應變並重塑的活組織。Frost 1987 的 mechanostat
框架認為，習慣性應變太低時骨吸收大於骨形成，太高時形成增加，極高則造成微損傷。
BME 應用：鈦合金 E = 110 GPa、皮質骨約 18 GPa，比值約 6.1；鈷鉻合金 210 GPa，
比值約 11.7。柄越硬，近端股骨分擔載荷越少，Gruen zone 1 與 7 越易骨流失。
具體數字：平行載荷分擔模型下，鈦柄約搶走 80% 軸向載荷，鈷鉻柄約 89%。

### 模型 3：界面決定長期成敗 The interface decides longevity — Huiskes 1992

機制：無骨水泥柄的固定分兩期：初期靠 press-fit 摩擦與幾何楔緊，後期靠骨長入
多孔塗層。Huiskes 1992 等人的有限元與重塑研究顯示，界面傳力方式（黏結 bonded
或摩擦 frictional、塗層範圍 proximal 或 full coating）改變骨內應變分佈。
BME 應用：全塗層柄遠端固定強，但近端遮蔽更嚴重；近端塗層鼓勵近端傳力，
卻要求初期穩定性足夠，微動 micromotion 一般希望低於約 50–150 µm 才利骨長入。
具體數字：本週柄長 150 mm、截面積 400 mm²，設計取捨不能只看柄本身不斷裂。

### 模型 4：組織有記憶 Tissue has memory — Maxwell 1867 與 Fung 1993

機制：Maxwell 1867 用彈簧串聯阻尼器描述應力鬆弛；Fung 1993 的 QLV 理論
進一步指出軟組織的瞬時應力應變關係高度非線性，但鬆弛的時間形狀近似與應變量分離。
BME 應用：肌腱在 5% 應變下應力由 50.0 MPa 跌至 300 s 的 17.8 MPa，
即只剩 36%；任何把肌腱當純彈性體的植入物或縫合設計都會高估長期張力。
具體數字：若用單一 SLS 模型，平衡應力約 17 MPa、鬆弛時間約 10–20 s 量級，
但早期快速下降與晚期慢尾巴提示至少兩個時間尺度。

### 模型 5：模型是假設的清單 A model is a list of assumptions — Wolff 1892 的警示

機制：Wolff 1892 提出骨結構適應力學環境的著名主張，但後世常把它簡化成口號。
真正的工程模型必須列明：載荷多大、方向如何、界面黏結還是滑動、骨是均質還是
各向異性、時間尺度是秒還是年。BME 應用：本週 2500 N 是 80 kg 人單腳站立的
簡化值，約 3.2 倍體重；上樓梯或跌倒可達更高倍數，疲勞 fatigue 更涉及
每年約一百萬次步行循環。具體數字：靜態安全係數看似很大，不等於疲勞壽命足夠；
缺口疲勞、腐蝕與磨損顆粒都可能成為真正的失效模式。

```mermaid
mindmap
  root((Week 13 生物力學))
    載荷路徑
      偏心彎曲
      應力集中
    應力遮蔽
      剛度比
      骨重塑
    界面固定
      壓配
      骨長入
    黏彈性
      鬆弛
      蠕變
    模型假設
      載荷倍數
      疲勞循環
```

## 3 個根本分歧

### 分歧 1：柄應該多硬？How stiff should the stem be?

硬柄派 strongest argument：高剛度與高強度降低柄斷裂與界面微動風險，
對年輕活躍病人與骨質差者，初期穩定性是骨長入的前提；鈷鉻合金抗磨損亦佳。
軟柄派：剛度越接近骨，應力遮蔽越少，近端骨量保存越好，長期鬆動與
periprosthetic fracture 風險越低；鈦合金甚至低模量 β 鈦合金因此受青睞。
含意 implication：最優解不是「最強」也不是「最軟」，而是在疲勞強度、初期穩定
與骨保存之間找平衡；截面幾何（中空、開槽、較短柄）可獨立調節結構剛度。

### 分歧 2：Frost 閾值是定律還是比喻？Are mechanostat thresholds laws or metaphors?

閾值派：應變窗口給設計者可計算目標，例如避免長期低於約 100–200 µε 的 disuse
區間；原題目用 800 µε 作簡化教學閾值，方便學生判斷吸收風險。
懷疑派：真實閾值隨骨部位、年齡、荷爾蒙、載荷頻率與應變速率而變，
動物實驗的數字不能直接搬到人類股骨；骨感測的可能是應變能密度或流體剪切，
而非單一峰值應變。含意：報告中應把 800 µε 寫成「題目給定的簡化判據」，
並註明文獻窗口約為 disuse 低於 50–100 µε、adapted 約 100–1500 µε 的量級，
避免把教學數字偽裝成臨床定律。

### 分歧 3：肌腱該用簡單模型還是 QLV？Simple spring-dashpot or QLV?

簡單派：SLS 三參數（σ0、σ∞、τ）易擬合、易解釋，工程估算已足夠，
R² 與 RMSE 可直接比較。QLV 派：肌腱鬆弛跨多個數量級時間，單一指數必然
在早期或晚期系統性偏離；Fung 的連續鬆弛譜 reduced relaxation function
更符合膠原纖維滑移與基質流動的多尺度機制。含意：若用途是課堂比較，SLS 勝出；
若用途是預測不同應變量下的縫合張力，必須驗證模型外推能力，而非只看本組 R²。

```mermaid
graph LR
    A[設計目標] --> B[初期穩定]
    A --> C[長期骨保存]
    A --> D[疲勞壽命]
    B --> E[較硬較粗柄]
    C --> F[較軟近端傳力]
    D --> G[低缺口敏感設計]
    E --> H[取捨與驗證]
    F --> H
    G --> H
```

## Deliverable 1: Biomechanical Analysis Report — Hip Prosthesis Stem

### Type 類型

**Technical Engineering Report** 技術工程報告 (2000–2500 words, PDF + Python code)

### Requirements 要求

You are a BME engineer at a medical device company designing a cementless
femoral stem for total hip arthroplasty. 你是醫療器械公司的生物醫學工程師，
設計全髖置換用的無骨水泥股骨柄，比較三種候選材料並論證建議。

**Scenario 情境**: The stem is 150 mm long, cross-sectional area = 400 mm²,
loaded with F = 2500 N (single-leg stance, 80 kg person).
柄長 150 mm、截面積 400 mm²、載荷 2500 N（80 kg 人單腳站立）。
The proximal femur (Gruen zones 1–7) applies distributed load.
近端股骨以 Gruen 1–7 區分佈載荷作用於柄。

**Tasks 任務**:

1. **Stress Analysis 應力分析 (40%)**
   - Calculate normal stress σ = F/A 計算名義正應力
   - Apply stress concentration factor Kt = 2.5 at the stem-neck junction
     在柄頸交界套用應力集中係數 2.5
   - Compute von Mises equivalent stress at critical section 計算危險截面等效應力
   - Safety factor against yield for each material 每種材料的屈服安全係數
   - 進階要求：指出純軸向模型忽略偏心彎曲，並作彎曲校核 bending check
2. **Material Comparison 材料比較 (30%)**：比較下表三種材料，至少五個準則
3. **Stress Shielding Analysis 應力遮蔽分析 (20%)**
   - Stiffness ratio E_implant / E_cortical_bone 剛度比
   - Frost mechanostat 與骨吸收的關係
   - Propose one design modification 提出一項減遮蔽設計修改
4. **Conclusion 結論 (10%)**：推薦材料、工程理據、限制與假設

| Property 性質 | Ti-6Al-4V 鈦合金 | CoCrMo 鈷鉻鉬 | SS316L 不鏽鋼 |
|---|---|---|---|
| E (GPa) 彈性模量 | 110 | 210 | 190 |
| σ_yield (MPa) 屈服強度 | 880 | 450 | 215 |
| σ_ult (MPa) 抗拉強度 | 950 | 900 | 515 |
| ρ (g/cm³) 密度 | 4.43 | 8.3 | 8.0 |
| Relative cost 相對成本 | High 高 | High 高 | Low 低 |

注意：CoCrMo 的屈服值隨鑄造或鍛造工藝差異很大，316L 亦隨冷作程度而變；
報告應註明使用題目給定值，而非宣稱所有牌號皆然。
Note that yield values depend strongly on processing route; state that the
tabulated values are the assignment givens.

### Rubric 評分準則

| Criterion 準則 | Excellent 優秀 90–100% | Good 良好 75–89% | Satisfactory 合格 60–74% | Needs Improvement 待改進 <60% |
|---|---|---|---|---|
| Stress analysis accuracy 應力分析準確度 | 全部計算正確、單位一致、Kt 套用恰當 | 一處小誤 | 多處計算錯誤 | 重大錯誤或缺方法 |
| Material comparison depth 材料比較深度 | 三材料五準則以上、討論細膩 | 三材料三準則 | 只比兩材料 | 不完整 |
| Stress shielding analysis 應力遮蔽 | 剛度比正確、Frost 理論連結清楚、設計方案可行 | 分析良好小缺口 | 流於表面 | 缺失或錯誤 |
| Writing quality 寫作質素 | 清晰專業、單位正確、附圖 | 組織良好小瑕疵 | 可接受但散亂 | 組織差 |
| Python code 程式 | 乾淨有註解、產出所有圖 | 可運作小問題 | 部分功能 | 未交或不能運作 |

## Deliverable 2: Viscoelastic Model Fitting to Experimental Data

### Type 類型

**Computational Analysis Report** 計算分析報告 (1000–1500 words + Python notebook)

牛肌腱 bovine tendon 單軸拉伸試驗：5% 應變保持 300 秒的應力鬆弛數據
（由文獻模擬 simulated from literature）如下。

| t (s) 時間 | σ (MPa) 應力 |
|---|---|
| 0 | 50.0 |
| 1 | 42.0 |
| 5 | 35.0 |
| 10 | 30.5 |
| 30 | 24.0 |
| 60 | 21.0 |
| 100 | 19.5 |
| 200 | 18.2 |
| 300 | 17.8 |

**Tasks 任務**:

1. Fit THREE models 擬合三個模型：
   - Maxwell model 麥克斯韋模型：σ(t) = σ0 · exp(−t/τ)，τ = η/E
   - Kelvin-Voigt model 開爾文–沃伊特模型：本質是蠕變模型 creep model，
     恆定應變下不能描述鬆弛（見 Deep Dive 4 的糾正），須在報告中說明
   - Standard Linear Solid 標準線性固體 SLS：
     σ(t) = σ∞ + (σ0 − σ∞) · exp(−t/τ)
2. For each model 每個模型計算：least-squares parameters 最小二乘參數、
   R²、RMSE 均方根誤差、residual analysis 殘差分析
3. 用最佳 SLS 參數預測 τ、σ∞、σ0，討論肌腱較像 Maxwell 還是 SLS
4. **BONUS 加分**：擬合 Fung QLV 鬆弛函數並比較

### Rubric 評分準則

| Criterion 準則 | Points 分數 |
|---|---|
| Correct model implementations 三模型正確實作 | 30 pts |
| Least-squares fitting 最小二乘擬合與最佳化 | 20 pts |
| R² and RMSE computed correctly 正確計算 | 15 pts |
| Residual analysis performed 殘差分析 | 10 pts |
| Interpretation of results 結果詮釋 | 15 pts |
| Code quality 程式質素（註解、結構、圖表） | 10 pts |
| **Total 總分** | **100 pts** |

```mermaid
sequenceDiagram
    participant S as 肌腱試樣
    participant M as 拉伸機
    participant D as 數據
    participant F as 擬合程式
    M->>S: 拉至 5 percent 應變
    M->>S: 保持應變 300 s
    S-->>D: 應力由 50 跌至 17.8 MPa
    D->>F: 輸入時間與應力
    F-->>D: 參數 R2 與 RMSE
```

## Deliverable 3: Weekly Reflection Log 每週反思日誌

### Type 類型

**Reflection Journal** 反思日誌 (300–500 words)

### Prompts 提示問題

1. Which concept from Week 13 was most surprising or counterintuitive? Why?
   本週哪個概念最出乎意料或反直覺？為甚麼？
2. How does your civil engineering background connect to this week?
   土木工程背景（靜力學、結構分析）如何連結本週內容？給一個具體例子。
3. What is the most significant clinical/engineering challenge where
   Week 13 knowledge would be essential? 本週知識最關鍵的臨床或工程挑戰是甚麼？
4. Rate confidence 1–10 for each of the 5 core mental models.
   為五個核心心智模型各評信心 1–10 分；低於 7 分者寫明需補甚麼。

### Sample Entry 範例

> "The most counterintuitive concept was **stress shielding in hip
> prostheses**. I always thought 'stronger is better' for implants, but the
> mismatch between Ti alloy (E = 110 GPa) and cortical bone (E = 18 GPa)
> actually causes bone resorption — exactly the opposite of the intended
> outcome. This directly parallels structural engineering: a very stiff steel
> beam in a flexible concrete frame would similarly take all the load and leave
> the concrete understressed. The Frost mechanostat threshold maps to the
> serviceability idea of keeping stresses within a working window."
> 最反直覺的是應力遮蔽：更強不等於更好，太硬的植入物反而令骨消失；
> 這正如硬鋼樑搶走柔性混凝土框架的載荷。Frost 閾值的精神，是把應力
> 維持在可用窗口之內，而非越低越安全。

```mermaid
stateDiagram-v2
    [*] --> 術後初期
    術後初期 --> 骨長入期: 微動夠低
    術後初期 --> 纖維包膜: 微動過大
    骨長入期 --> 長期穩定: 近端傳力良好
    骨長入期 --> 應力遮蔽: 柄過硬
    應力遮蔽 --> 骨量流失
    骨量流失 --> 鬆動風險
    長期穩定 --> [*]
```

## 10 個深度問題

1. 為甚麼只算 σ = F/A 會誤判股骨柄的安全性？偏心彎曲改變了甚麼？
2. Kt = 2.5 應該乘在哪個應力上？它與疲勞缺口係數 Kf 有何不同？
3. von Mises 準則在單軸拉伸時給出甚麼？何時它才真正發揮作用？
4. 三種材料中誰的安全係數最高？為甚麼最高者未必是最佳植入物？
5. 用平行彈簧模型量化載荷分擔：鈦柄與鈷鉻柄各搶走多少載荷？
6. Frost 閾值 800 µε 與文獻窗口有何出入？報告中應如何誠實表述？
7. 哪些設計修改能減應力遮蔽而不犧牲初期穩定性？各有何代價？
8. 為甚麼 Kelvin-Voigt 模型原則上不能擬合應力鬆弛數據？
9. SLS 擬合的殘差若呈系統性圖案，說明甚麼？兩項 Prony 級數如何改善？
10. 肌腱鬆弛數據如何影響縫合張力與人工韌帶設計的時間尺度判斷？

## Deep Dive 1 偏心載荷與彎曲應力 Eccentric loading and bending

髖關節力作用於股骨頭中心，柄軸在外側，力臂 offset 令柄如懸臂樑 cantilever。
軸向應力與彎曲應力疊加 superposition 是土木力學的舊朋友，但人體載荷方向
隨步態改變，危險截面亦隨之移動，這是與建築結構的關鍵分別。

$$ \sigma_{axial} = \frac{F}{A}, \qquad M = F e, \qquad \sigma_{bend} = \frac{M c}{I} $$

變量 variables：F 載荷 (N)、A 截面積 (mm²)、e 偏心距 (mm)、M 彎矩 (N·mm)、
c 中性軸至外緣距離 (mm)、I 截面二次矩 (mm⁴)。
Worked example 演算：F = 2500 N、A = 400 mm² 得 σ_axial = 6.25 MPa。
假設截面近似圓形，半徑 r = √(400/π) = 11.3 mm，截面模量
Z = πr³/4 ≈ 1130 mm³。e = 40 mm 時 M = 100,000 N·mm，
σ_bend = 100000/1130 ≈ 88 MPa。外側總拉應力約 88 + 6 = 94 MPa（符號視側而定），
是純軸向值的約十五倍。真實案例 real case：柄頸交界與柄外側近端正是
臨床斷柄與疲勞裂紋的好發位置，與彎曲圖像一致；設計者以增大近端截面、
圓角 fillet 降低 Kt，而非盲目換更強材料。

## Deep Dive 2 應力集中、von Mises 與安全係數 Stress concentration and yield

幾何突變令應力流線擠迫，峰值應力 = Kt × 名義應力。von Mises 等效應力
把三個主應力化成與單軸屈服可比的純量，是延性金屬的標準判據。

$$ \sigma_{vm} = \sqrt{\frac{1}{2}\left[(\sigma_1-\sigma_2)^2+(\sigma_2-\sigma_3)^2+(\sigma_3-\sigma_1)^2\right]}, \qquad SF = \frac{\sigma_{yield}}{\sigma_{vm,peak}} $$

變量：σ1、σ2、σ3 主應力 principal stresses (MPa)。
Worked example：若危險點近似單軸拉伸 94 MPa，Kt = 2.5 作用於頸部局部名義應力，
峰值約 2.5 × 94 = 235 MPa，σ_vm ≈ 235 MPa。安全係數：Ti-6Al-4V 為
880/235 ≈ 3.7；CoCrMo 為 450/235 ≈ 1.9；SS316L 為 215/235 ≈ 0.91，
即按題目給定屈服值，316L 在此簡化模型下已屈服。若只用軸向 6.25 MPa，
峰值僅 15.6 MPa，三者 SF 分別高達 56、29、14——數字漂亮卻誤導。
真實案例：早期不鏽鋼柄的疲勞斷裂促使業界轉向鈦合金與鈷鉻合金，
並以鍛造、噴丸 shot peening 與表面處理提升疲勞壽命。

## Deep Dive 3 應力遮蔽與載荷分擔 Stress shielding and load sharing

把柄與骨看成並聯彈簧 parallel springs：兩者應變相同，載荷按 EA 比例分配。
這是理解遮蔽最簡單而有力的模型，亦是有限元重塑模型的起點（Huiskes 1992）。

$$ \frac{F_{implant}}{F_{total}} = \frac{E_i A_i}{E_i A_i + E_b A_b}, \qquad \varepsilon = \frac{F_{total}}{E_i A_i + E_b A_b} $$

變量：Ei、Eb 植入物與骨模量 (MPa)、Ai、Ab 截面積 (mm²)、ε 共同應變。
Worked example：取 Ab = 600 mm²、Eb = 18,000 MPa，骨 EA = 10.8 × 10⁶ N。
鈦柄 EA = 110,000 × 400 = 44 × 10⁶ N，載荷份額 = 44/(44+10.8) ≈ 80%；
鈷鉻柄 84/(84+10.8) ≈ 89%；316L 為 76/(76+10.8) ≈ 88%。
完整骨單獨受力時應變 = 2500/(10.8×10⁶) ≈ 231 µε；加鈦柄後降至約 46 µε，
跌幅約 80%。真實案例：全塗層鈷鉻柄術後近端骨密度下降可達兩三成，
Gruen zone 7（calcar 區）最明顯；近端塗層短柄的設計正是回應此現象。

```mermaid
classDiagram
    class FemoralStem {
        material
        length_mm
        area_mm2
        coating
        stress_analysis()
        shielding_ratio()
    }
    class CorticalBone {
        modulus_GPa
        area_mm2
        remodel()
    }
    class Tendon {
        strain_percent
        relax()
        fit_SLS()
    }
    FemoralStem --> CorticalBone : shares load
    Tendon --> FemoralStem : design lesson
```

## Deep Dive 4 黏彈性模型家族 The viscoelastic model family

Maxwell 模型（彈簧串聯阻尼器）鬆弛至零，適合流體；Kelvin-Voigt 模型
（彈簧並聯阻尼器）描述蠕變至有限應變，恆定應變下應力恆定，
原則上不能鬆弛——原題目給的 Kelvin-Voigt 鬆弛公式其實借用了指數形式，
報告中應指出此點，這正是評分者想看的理解深度。SLS（彈簧並聯 Maxwell 臂）
兼具瞬時彈性、鬆弛與平衡應力，是固體組織的最低限度模型。

$$ \sigma(t) = \sigma_\infty + (\sigma_0 - \sigma_\infty) e^{-t/\tau}, \qquad \tau = \frac{\eta}{E_1} $$

變量：σ0 初始應力、σ∞ 平衡應力 (MPa)、τ 鬆弛時間 (s)、η 黏度、E1 鬆弛臂模量。
Worked example：取 σ0 = 50、σ∞ = 17 MPa。t = 10 s 實測 30.5 MPa，
由 30.5 = 17 + 33e^(−10/τ) 得 τ ≈ 11 s；t = 30 s 實測 24 MPa，
得 τ ≈ 19 s。τ 隨時間窗變大，證明單一時間尺度不足，組織有鬆弛譜。
真實案例：韌帶重建術後移植物張力在數分鐘至數小時內鬆弛，
外科醫生預張拉 preconditioning 正是利用此現象穩定張力。

## Deep Dive 5 擬合、殘差與 QLV Fitting, residuals, and QLV

最小二乘 least squares 找令殘差平方和最小的參數；R² 量度解釋變異比例，
RMSE 以 MPa 為單位量度典型誤差。殘差圖 residual plot 比單一數字更誠實：
隨機散佈代表模型形狀正確，系統性彎曲代表缺了物理機制。

$$ R^2 = 1 - \frac{\sum (\sigma_i - \hat{\sigma}_i)^2}{\sum (\sigma_i - \bar{\sigma})^2}, \qquad RMSE = \sqrt{\frac{1}{n}\sum (\sigma_i - \hat{\sigma}_i)^2} $$

變量：σi 實測應力、σ̂i 模型預測、σ̄ 實測平均、n 數據點數（本週 n = 9）。
Worked example：數據平均約 28.6 MPa。SLS 取 σ0 = 50、σ∞ = 17、τ = 15 s，
預測 t = 1 s 為 47.9（實測 42）、t = 5 s 為 40.7（實測 35）、
t = 300 s 為 17.0（實測 17.8）：早期系統性高估、晚期接近，
殘差呈圖案而非噪聲。兩項 Prony 級數（快 τ 約 2 s、慢 τ 約 60 s）
或 Fung 1993 的 QLV 連續譜能同時捕捉快跌與慢尾。
真實案例：人工肌腱與組織工程支架的規格書若只報單一模量而不報鬆弛，
植入後張力衰減會令關節鬆弛，屬設計規格缺失而非材料「失效」。

以下 Python 骨架示範三份功課的計算核心（只作閱讀與自行改寫，不執行來源程式）。

```python
import numpy as np
from scipy.optimize import curve_fit

# Deliverable 1: stem stress and shielding
F, A, e, Kt = 2500.0, 400.0, 40.0, 2.5      # N, mm2, mm, -
sigma_axial = F / A                          # 6.25 MPa
r = np.sqrt(A / np.pi)
Z = np.pi * r**3 / 4                         # section modulus mm3
sigma_bend = F * e / Z                       # about 88 MPa
sigma_peak = Kt * (sigma_axial + sigma_bend) # about 235 MPa
materials = {"Ti-6Al-4V": (110, 880), "CoCrMo": (210, 450), "SS316L": (190, 215)}
for name, (E, sy) in materials.items():
    print(name, "SF =", round(sy / sigma_peak, 2),
          "stiffness ratio =", round(E / 18, 1))

# Deliverable 2: SLS fit to tendon relaxation
t = np.array([0, 1, 5, 10, 30, 60, 100, 200, 300], float)
s = np.array([50.0, 42.0, 35.0, 30.5, 24.0, 21.0, 19.5, 18.2, 17.8])
def sls(t, s0, sinf, tau):
    return sinf + (s0 - sinf) * np.exp(-t / tau)
popt, _ = curve_fit(sls, t, s, p0=[50, 17, 15])
pred = sls(t, *popt)
r2 = 1 - np.sum((s - pred)**2) / np.sum((s - s.mean())**2)
rmse = np.sqrt(np.mean((s - pred)**2))
print("SLS params", popt, "R2", round(r2, 4), "RMSE", round(rmse, 2))
```

程式解讀 code reading：第一部分把軸向、彎曲與 Kt 分開計算，避免把峰值
誤乘到錯誤基底；第二部分用 `curve_fit` 做非線性最小二乘，初值 p0 取自
數據端點與 Deep Dive 4 的手算 τ，令最佳化不易陷入局部極小。
交功課時須另加 Maxwell 擬合、殘差圖與數據對擬合曲線圖。

## 詳解 1 純軸向模型的誤判

σ = F/A = 2500/400 = 6.25 MPa 只描述壓縮分量。髖力偏心 40 mm 產生
M = 100 N·m，彎曲應力約 88 MPa，主導危險截面。誤判後果：安全係數
被高估約十五倍，316L 看似綽綽有餘，計入彎曲與 Kt 後卻跌破屈服。
深層理解的標誌，是先畫自由體圖 free-body diagram 問力往哪裡走，
再決定用哪條公式。

## 詳解 2 Kt 的正確用法

Kt 乘的是該幾何突變處的名義應力 nominal stress，定義須與 Kt 圖表一致
（毛截面或淨截面）。本週頸部名義應力約 94 MPa，峰值約 235 MPa。
疲勞缺口係數 Kf = 1 + q(Kt − 1)，q 為缺口敏感度 notch sensitivity，
通常 Kf < Kt；靜態屈服校核用 Kt，疲勞校核用 Kf 並配合 S-N 曲線。
把 Kt 乘到全柄平均應力或重複乘兩次，都是常見失分點。

## 詳解 3 von Mises 的角色

單軸時 σ_vm = |σ1|，公式退化為絕對值，看似多餘。柄頸同時有彎曲拉應力、
扭轉剪應力與接觸壓應力時，主應力不再單一，von Mises 把三維狀態
映射到單軸屈服強度作比較。延性金屬用 von Mises，脆性材料或骨水泥
則可能用最大主應力或 Mohr-Coulomb 準則——選準則本身是工程判斷。

## 詳解 4 安全係數最高不等於最佳

按峰值 235 MPa：Ti SF ≈ 3.7、CoCrMo ≈ 1.9、316L ≈ 0.91。
鈦合金同時勝在模量最低（110 GPa）、密度最低（4.43 g/cm³）、
耐腐蝕與骨長入相容性佳，代價是成本高、抗磨損不如鈷鉻（故股骨頭
常另選陶瓷或鈷鉻）。316L 便宜易加工，但模量高、屈服低、含鎳，
不適合本情境的無骨水泥長柄。推薦 Ti-6Al-4V 的理據是多準則平衡，
而非單一 SF 排名。

## 詳解 5 載荷分擔量化

用 Deep Dive 3 的並聯模型：骨 EA = 10.8 MN，鈦柄 44 MN 佔 80%，
鈷鉻柄 84 MN 佔 89%，316L 76 MN 佔 88%。骨應變由完整狀態約 231 µε
跌至鈦柄約 46 µε、鈷鉻柄約 26 µε。注意此為軸向簡化，彎曲下近端
外側應變較高，但相對跌幅的方向與量級正確，足以支持遮蔽論證。

## 詳解 6 Frost 閾值的誠實表述

題目給 800 µε 作教學判據；文獻 mechanostat 窗口約為 disuse 低於
50–100 µε、adapted 約 100–1500 µε、formation 高於約 1500 µε，
且隨部位與物種而異（Frost 1987）。誠實寫法：「按題目判據 800 µε，
三種柄下骨應變均低於閾值，預期吸收；按文獻窗口，鈦柄的相對保存
仍最佳，但絕對預測需有限元與臨床數據。」把簡化標明為簡化，是學術誠信。

## 詳解 7 減遮蔽設計修改

選項一：近端多孔塗層 + 錐形短柄，迫使近端傳力，代價是初期穩定要求高。
選項二：降低結構剛度——較細截面、中空或開槽 slotted stem，代價是
疲勞強度下降須重新校核。選項三：低模量 β 鈦合金（E 約 55–80 GPa），
代價是成本與長期數據較少。選項四：可控孔隙率 3D 列印晶格 lattice，
模量可調至接近骨，代價是製造與疲勞驗證複雜。答題須寫代價，否則只是廣告。

## 詳解 8 Kelvin-Voigt 不能鬆弛

Kelvin-Voigt 是彈簧並聯阻尼器：σ = Eε + η dε/dt。恆定應變時
dε/dt = 0，故 σ = Eε0 恆定（初始瞬間除外），數學上不可能由 50 MPa
跌至 17.8 MPa。它擅長描述蠕變：恆定應力下應變指數趨近 σ/E。
報告若硬擬合出「參數」，殘差會巨大且參數無物理意義；正確做法是
指出模型與試驗模式不匹配，並以 SLS 或 Maxwell 作鬆弛比較。

## 詳解 9 殘差圖案與 Prony 級數

SLS 單指數早期高估、晚期貼近，殘差呈系統性彎曲，代表缺快時間尺度。
兩項 Prony：σ(t) = σ∞ + A1 e^(−t/τ1) + A2 e^(−t/τ2)，
快項 τ1 約 1–3 s 捕捉首秒跌 8 MPa，慢項 τ2 約 50–100 s 捕捉慢尾。
代價是參數由 3 增至 5，須警惕過擬合 overfitting，並以殘差隨機化
而非僅 R² 提升作判準。Maxwell 模型預測 σ → 0，與 300 s 仍有
17.8 MPa 矛盾，長期殘差必然系統性偏低，故肌腱是 SLS 型固體而非 Maxwell 流體。

## 詳解 10 鬆弛數據的臨床含意

5% 應變下張力 300 s 內剩 36%，意味縫合或移植物的初始張力大部分
在手術後數分鐘已衰減。設計含意：預張拉 preconditioning、術中
多次循環載荷、或選用鬆弛較慢的材料；規格應報 σ∞/σ0 比值與 τ，
而非只報瞬時模量。時間尺度亦分層：秒至分鐘是黏彈鬆弛，
週至月是組織重塑，年是植入物疲勞與骨適應——混淆尺度是本週最大陷阱。

## 提交前最後檢查 Final check

- [ ] Deliverable 1 有自由體圖、彎曲校核、Kt、von Mises、三材料 SF
- [ ] 剛度比：Ti 約 6.1、CoCrMo 約 11.7、SS316L 約 10.6（對 18 GPa 皮質骨）
- [ ] 設計修改寫明機制與代價，Frost 閾值標明為簡化判據
- [ ] Deliverable 2 三模型參數、R²、RMSE、殘差圖齊全，Kelvin-Voigt 已糾正
- [ ] SLS 結論：σ0 約 50 MPa、σ∞ 約 17 MPa、τ 約 10–20 s，肌腱屬 SLS 型
- [ ] Deliverable 3 回應四條提示，五模型信心評分完整
- [ ] 全部圖表有標題、軸標籤、單位；程式有註解且可重現所有數字

參考學者 key scholars：Wolff 1892、Maxwell 1867、Pauwels 1965、
Frost 1987、Huiskes 1992、Fung 1993。引用時寫明主張與年份，
不杜撰頁碼與期刊細節；題目給定數值與文獻數值分開標示。
