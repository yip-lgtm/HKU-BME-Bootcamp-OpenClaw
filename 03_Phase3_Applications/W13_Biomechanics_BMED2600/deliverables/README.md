# Week 13 Deliverables — Biomechanics (BMED2600) 生物力學功課

> **Due 截止**: End of Week 13 weekend (Sunday midnight) 第 13 週週日午夜

> **Due**: End of Week 13 weekend (Sunday midnight).
> **Submission 提交**: Push to `03_Phase3_Applications/W13_Biomechanics_BMED2600/deliverables/`

> **Submission**: Push to `03_Phase3_Applications/W13_Biomechanics_BMED2600/deliverables/`.
> **主題 Theme**: 髖關節假體股骨柄 hip prosthesis femoral stem、應力遮蔽 stress shielding、肌腱黏彈性 tendon viscoelasticity

> **Theme**: Hip prosthesis femoral stem, stress shielding, and tendon viscoelasticity.

本週三份 deliverables 不是三件互不相干的功課，而是一條完整的生物力學推理鏈：
先算一根金屬柄在人體載荷下會不會斷，再問它會不會因為太硬而令周圍骨頭消失，
最後用肌腱的應力鬆弛數據提醒自己：活組織不是胡克彈簧，它的反應取決於時間。
只會代公式的人會交出數字；理解機制的人會交出設計判斷。
This week connects implant mechanics, bone adaptation, and soft-tissue
viscoelasticity into one engineering argument about load, stiffness, and time.

This week's three deliverables are not three unrelated assignments, but one complete chain of biomechanical reasoning: first calculate whether a metal stem will break under human loading, then ask whether it will make the surrounding bone disappear because it is too stiff, and finally use tendon stress-relaxation data to remind yourself that living tissue is not a Hookean spring and its response depends on time. Someone who can only substitute into formulas will hand in numbers; someone who understands the mechanisms will hand in design judgement. This week connects implant mechanics, bone adaptation, and soft-tissue viscoelasticity into one engineering argument about load, stiffness, and time.

提交前自檢 submission checklist：

Submission checklist before handing in:

- [ ] Deliverable 1：2000–2500 words 技術報告 PDF + Python code

- [ ] Deliverable 1: a 2000–2500-word technical report PDF + Python code.
- [ ] Deliverable 2：1000–1500 words 計算報告 + Python notebook

- [ ] Deliverable 2: a 1000–1500-word computational report + Python notebook.
- [ ] Deliverable 3：300–500 words 反思日誌 reflection log

- [ ] Deliverable 3: a 300–500-word reflection log.
- [ ] 所有數字有單位 units、所有假設 assumptions 明確寫出

- [ ] All numbers have units, and all assumptions are stated explicitly.
- [ ] 圖表有軸標籤 axis labels、圖例 legend 與標題 title

- [ ] Figures and tables have axis labels, a legend, and a title.
- [ ] 結論有工程理據 justification，而非只說「某材料最好」

- [ ] The conclusion has engineering justification, rather than merely saying "a certain material is best".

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

Bilingual terminology table.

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

Mechanism: the hip joint reaction force does not act along the axis of the femoral stem. The centre of the femoral head is offset from the stem axis by about 40–50 mm, so the same force simultaneously produces axial compression and a bending moment; the neck and the lateral side of the stem carry tensile stress. Pauwels 1965's biomechanical analysis of the hip established the picture that "eccentric loading causes bending". BME application: when designing a femoral stem, cross-sectional shape and neck length often matter more than changing the material to a stronger alloy. Specific numbers: this week, with F = 2500 N and eccentricity e = 40 mm, M = 100 N·m; the bending stress calculated below is about 89 MPa, fourteen times the axial stress of 6.25 MPa. Calculating only σ = F/A will seriously underestimate the critical section.

### 模型 2：剛度不匹配會改寫生物學 Stiffness mismatch rewrites biology — Frost 1987

機制：骨不是被動支架，而是會感測應變並重塑的活組織。Frost 1987 的 mechanostat
框架認為，習慣性應變太低時骨吸收大於骨形成，太高時形成增加，極高則造成微損傷。
BME 應用：鈦合金 E = 110 GPa、皮質骨約 18 GPa，比值約 6.1；鈷鉻合金 210 GPa，
比值約 11.7。柄越硬，近端股骨分擔載荷越少，Gruen zone 1 與 7 越易骨流失。
具體數字：平行載荷分擔模型下，鈦柄約搶走 80% 軸向載荷，鈷鉻柄約 89%。

Mechanism: bone is not a passive scaffold, but living tissue that senses strain and remodels. Frost 1987's mechanostat framework holds that when habitual strain is too low, bone resorption exceeds bone formation; when it is too high, formation increases; and when it is extremely high, microdamage occurs. BME application: titanium alloy has E = 110 GPa and cortical bone about 18 GPa, a ratio of about 6.1; cobalt-chromium alloy is 210 GPa, a ratio of about 11.7. The stiffer the stem, the less load the proximal femur shares, and the more easily Gruen zones 1 and 7 lose bone. Specific numbers: under a parallel load-sharing model, a titanium stem takes about 80% of the axial load and a cobalt-chromium stem about 89%.

### 模型 3：界面決定長期成敗 The interface decides longevity — Huiskes 1992

機制：無骨水泥柄的固定分兩期：初期靠 press-fit 摩擦與幾何楔緊，後期靠骨長入
多孔塗層。Huiskes 1992 等人的有限元與重塑研究顯示，界面傳力方式（黏結 bonded
或摩擦 frictional、塗層範圍 proximal 或 full coating）改變骨內應變分佈。
BME 應用：全塗層柄遠端固定強，但近端遮蔽更嚴重；近端塗層鼓勵近端傳力，
卻要求初期穩定性足夠，微動 micromotion 一般希望低於約 50–150 µm 才利骨長入。
具體數字：本週柄長 150 mm、截面積 400 mm²，設計取捨不能只看柄本身不斷裂。

Mechanism: fixation of a cementless stem has two phases: initially it relies on press-fit friction and geometric wedging, and later on bone ingrowth into the porous coating. Finite-element and remodelling studies by Huiskes 1992 and others show that the mode of interfacial load transfer (bonded or frictional, proximal or full coating) changes the strain distribution within bone. BME application: a fully coated stem has strong distal fixation but more severe proximal shielding; a proximally coated stem encourages proximal load transfer, but requires sufficient initial stability, with micromotion generally hoped to be below about 50–150 µm to favour bone ingrowth. Specific numbers: this week's stem is 150 mm long with a cross-sectional area of 400 mm², and design trade-offs cannot look only at whether the stem itself fractures.

### 模型 4：組織有記憶 Tissue has memory — Maxwell 1867 與 Fung 1993

機制：Maxwell 1867 用彈簧串聯阻尼器描述應力鬆弛；Fung 1993 的 QLV 理論
進一步指出軟組織的瞬時應力應變關係高度非線性，但鬆弛的時間形狀近似與應變量分離。
BME 應用：肌腱在 5% 應變下應力由 50.0 MPa 跌至 300 s 的 17.8 MPa，
即只剩 36%；任何把肌腱當純彈性體的植入物或縫合設計都會高估長期張力。
具體數字：若用單一 SLS 模型，平衡應力約 17 MPa、鬆弛時間約 10–20 s 量級，
但早期快速下降與晚期慢尾巴提示至少兩個時間尺度。

Mechanism: Maxwell 1867 used a spring in series with a dashpot to describe stress relaxation; Fung 1993's QLV theory further pointed out that the instantaneous stress–strain relationship of soft tissue is highly nonlinear, but the time shape of relaxation is approximately separable from the amount of strain. BME application: at 5% strain, tendon stress falls from 50.0 MPa to 17.8 MPa at 300 s, that is, only 36% remains; any implant or suture design that treats tendon as a purely elastic body will overestimate long-term tension. Specific numbers: with a single SLS model, the equilibrium stress is about 17 MPa and the relaxation time is of the order of about 10–20 s, but the early rapid fall and the late slow tail suggest at least two time scales.

### 模型 5：模型是假設的清單 A model is a list of assumptions — Wolff 1892 的警示

機制：Wolff 1892 提出骨結構適應力學環境的著名主張，但後世常把它簡化成口號。
真正的工程模型必須列明：載荷多大、方向如何、界面黏結還是滑動、骨是均質還是
各向異性、時間尺度是秒還是年。BME 應用：本週 2500 N 是 80 kg 人單腳站立的
簡化值，約 3.2 倍體重；上樓梯或跌倒可達更高倍數，疲勞 fatigue 更涉及
每年約一百萬次步行循環。具體數字：靜態安全係數看似很大，不等於疲勞壽命足夠；
缺口疲勞、腐蝕與磨損顆粒都可能成為真正的失效模式。

Mechanism: Wolff 1892 proposed the famous claim that bone structure adapts to its mechanical environment, but later generations often simplified it into a slogan. A real engineering model must state clearly: how large the load is, in what direction, whether the interface is bonded or sliding, whether bone is homogeneous or anisotropic, and whether the time scale is seconds or years. BME application: this week's 2500 N is a simplified value for an 80 kg person in single-leg stance, about 3.2 times body weight; stair climbing or a fall can reach higher multiples, and fatigue involves about one million walking cycles per year. Specific numbers: a seemingly large static safety factor does not mean fatigue life is sufficient; notch fatigue, corrosion, and wear particles may all become the real failure modes.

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

Fundamental disagreement 1: How stiff should the stem be?

硬柄派 strongest argument：高剛度與高強度降低柄斷裂與界面微動風險，
對年輕活躍病人與骨質差者，初期穩定性是骨長入的前提；鈷鉻合金抗磨損亦佳。
軟柄派：剛度越接近骨，應力遮蔽越少，近端骨量保存越好，長期鬆動與
periprosthetic fracture 風險越低；鈦合金甚至低模量 β 鈦合金因此受青睞。
含意 implication：最優解不是「最強」也不是「最軟」，而是在疲勞強度、初期穩定
與骨保存之間找平衡；截面幾何（中空、開槽、較短柄）可獨立調節結構剛度。

The stiff-stem side's strongest argument: high stiffness and high strength reduce the risk of stem fracture and interfacial micromotion; for young, active patients and those with poor bone quality, initial stability is the precondition for bone ingrowth; cobalt-chromium alloy also has good wear resistance. The flexible-stem side: the closer the stiffness is to bone, the less stress shielding, the better proximal bone stock is preserved, and the lower the long-term risk of loosening and periprosthetic fracture; titanium alloy and even low-modulus β titanium alloys are therefore favoured. Implication: the optimum is neither "the strongest" nor "the softest", but a balance among fatigue strength, initial stability, and bone preservation; cross-sectional geometry (hollow, slotted, a shorter stem) can independently adjust structural stiffness.

### 分歧 2：Frost 閾值是定律還是比喻？Are mechanostat thresholds laws or metaphors?

Fundamental disagreement 2: Are mechanostat thresholds laws or metaphors?

閾值派：應變窗口給設計者可計算目標，例如避免長期低於約 100–200 µε 的 disuse
區間；原題目用 800 µε 作簡化教學閾值，方便學生判斷吸收風險。
懷疑派：真實閾值隨骨部位、年齡、荷爾蒙、載荷頻率與應變速率而變，
動物實驗的數字不能直接搬到人類股骨；骨感測的可能是應變能密度或流體剪切，
而非單一峰值應變。含意：報告中應把 800 µε 寫成「題目給定的簡化判據」，
並註明文獻窗口約為 disuse 低於 50–100 µε、adapted 約 100–1500 µε 的量級，
避免把教學數字偽裝成臨床定律。

The threshold side: a strain window gives designers a calculable target, for example avoiding long-term residence in the disuse range below about 100–200 µε; the original problem uses 800 µε as a simplified teaching threshold, convenient for students to judge resorption risk. The sceptical side: real thresholds vary with bone site, age, hormones, loading frequency, and strain rate, and numbers from animal experiments cannot be transferred directly to the human femur; what bone senses may be strain energy density or fluid shear, not a single peak strain. Implication: in the report, 800 µε should be written as "the simplified criterion given in the problem", noting that the literature window is of the order of disuse below 50–100 µε and adapted about 100–1500 µε, avoiding disguising a teaching number as a clinical law.

### 分歧 3：肌腱該用簡單模型還是 QLV？Simple spring-dashpot or QLV?

Fundamental disagreement 3: Simple spring-dashpot or QLV?

簡單派：SLS 三參數（σ0、σ∞、τ）易擬合、易解釋，工程估算已足夠，
R² 與 RMSE 可直接比較。QLV 派：肌腱鬆弛跨多個數量級時間，單一指數必然
在早期或晚期系統性偏離；Fung 的連續鬆弛譜 reduced relaxation function
更符合膠原纖維滑移與基質流動的多尺度機制。含意：若用途是課堂比較，SLS 勝出；
若用途是預測不同應變量下的縫合張力，必須驗證模型外推能力，而非只看本組 R²。

The simple side: the three SLS parameters (σ0, σ∞, τ) are easy to fit and easy to interpret, sufficient for engineering estimates, and R² and RMSE can be compared directly. The QLV side: tendon relaxation spans many orders of magnitude in time, and a single exponential must systematically deviate early or late; Fung's continuous relaxation spectrum, the reduced relaxation function, better matches the multiscale mechanisms of collagen fibre sliding and matrix flow. Implication: if the use is classroom comparison, SLS wins; if the use is predicting suture tension at different strain levels, the model's extrapolative ability must be validated, rather than looking only at this dataset's R².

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

**Technical Engineering Report** (2000–2500 words, PDF + Python code).

### Requirements 要求

You are a BME engineer at a medical device company designing a cementless
femoral stem for total hip arthroplasty. 你是醫療器械公司的生物醫學工程師，
設計全髖置換用的無骨水泥股骨柄，比較三種候選材料並論證建議。

You are a BME engineer at a medical device company designing a cementless femoral stem for total hip arthroplasty, comparing three candidate materials and justifying a recommendation.

**Scenario 情境**: The stem is 150 mm long, cross-sectional area = 400 mm²,
loaded with F = 2500 N (single-leg stance, 80 kg person).
柄長 150 mm、截面積 400 mm²、載荷 2500 N（80 kg 人單腳站立）。
The proximal femur (Gruen zones 1–7) applies distributed load.
近端股骨以 Gruen 1–7 區分佈載荷作用於柄。

**Scenario**: The stem is 150 mm long, cross-sectional area = 400 mm², loaded with F = 2500 N (single-leg stance, 80 kg person). The proximal femur (Gruen zones 1–7) applies distributed load to the stem.

**Tasks 任務**:

**Tasks**:

1. **Stress Analysis 應力分析 (40%)**

1. **Stress Analysis (40%)**
   - Calculate normal stress σ = F/A 計算名義正應力

   - Calculate normal stress σ = F/A, the nominal normal stress.
   - Apply stress concentration factor Kt = 2.5 at the stem-neck junction
     在柄頸交界套用應力集中係數 2.5

   - Apply stress concentration factor Kt = 2.5 at the stem-neck junction.
   - Compute von Mises equivalent stress at critical section 計算危險截面等效應力

   - Compute von Mises equivalent stress at the critical section.
   - Safety factor against yield for each material 每種材料的屈服安全係數

   - Safety factor against yield for each material.
   - 進階要求：指出純軸向模型忽略偏心彎曲，並作彎曲校核 bending check

   - Advanced requirement: point out that the purely axial model ignores eccentric bending, and perform a bending check.
2. **Material Comparison 材料比較 (30%)**：比較下表三種材料，至少五個準則

2. **Material Comparison (30%)**: compare the three materials in the table below using at least five criteria.
3. **Stress Shielding Analysis 應力遮蔽分析 (20%)**

3. **Stress Shielding Analysis (20%)**
   - Stiffness ratio E_implant / E_cortical_bone 剛度比

   - Stiffness ratio E_implant / E_cortical_bone.
   - Frost mechanostat 與骨吸收的關係

   - The relationship between the Frost mechanostat and bone resorption.
   - Propose one design modification 提出一項減遮蔽設計修改

   - Propose one design modification to reduce shielding.
4. **Conclusion 結論 (10%)**：推薦材料、工程理據、限制與假設

4. **Conclusion (10%)**: recommended material, engineering justification, limitations, and assumptions.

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

Note: the yield value of CoCrMo varies greatly with casting or forging process, and 316L also varies with the degree of cold work; the report should state that it uses the values given in the problem, rather than claiming all grades are the same. Note that yield values depend strongly on processing route; state that the tabulated values are the assignment givens.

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

**Computational Analysis Report** (1000–1500 words + Python notebook).

牛肌腱 bovine tendon 單軸拉伸試驗：5% 應變保持 300 秒的應力鬆弛數據
（由文獻模擬 simulated from literature）如下。

A bovine tendon uniaxial tensile test: stress-relaxation data at 5% strain held for 300 seconds (simulated from literature) are as follows.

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

**Tasks**:

1. Fit THREE models 擬合三個模型：

1. Fit THREE models:
   - Maxwell model 麥克斯韋模型：σ(t) = σ0 · exp(−t/τ)，τ = η/E

   - Maxwell model: σ(t) = σ0 · exp(−t/τ), τ = η/E.
   - Kelvin-Voigt model 開爾文–沃伊特模型：本質是蠕變模型 creep model，
     恆定應變下不能描述鬆弛（見 Deep Dive 4 的糾正），須在報告中說明

   - Kelvin-Voigt model: in essence it is a creep model and cannot describe relaxation under constant strain (see the correction in Deep Dive 4); this must be explained in the report.
   - Standard Linear Solid 標準線性固體 SLS：
     σ(t) = σ∞ + (σ0 − σ∞) · exp(−t/τ)

   - Standard Linear Solid, SLS: σ(t) = σ∞ + (σ0 − σ∞) · exp(−t/τ).
2. For each model 每個模型計算：least-squares parameters 最小二乘參數、
   R²、RMSE 均方根誤差、residual analysis 殘差分析

2. For each model calculate: least-squares parameters, R², RMSE (root-mean-square error), and residual analysis.
3. 用最佳 SLS 參數預測 τ、σ∞、σ0，討論肌腱較像 Maxwell 還是 SLS

3. Use the best SLS parameters to predict τ, σ∞, and σ0, and discuss whether tendon is more like Maxwell or SLS.
4. **BONUS 加分**：擬合 Fung QLV 鬆弛函數並比較

4. **BONUS**: fit the Fung QLV relaxation function and compare.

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

**Reflection Journal** (300–500 words).

### Prompts 提示問題

1. Which concept from Week 13 was most surprising or counterintuitive? Why?
   本週哪個概念最出乎意料或反直覺？為甚麼？

1. Which concept from Week 13 was most surprising or counterintuitive? Why?
2. How does your civil engineering background connect to this week?
   土木工程背景（靜力學、結構分析）如何連結本週內容？給一個具體例子。

2. How does your civil engineering background (statics, structural analysis) connect to this week? Give a concrete example.
3. What is the most significant clinical/engineering challenge where
   Week 13 knowledge would be essential? 本週知識最關鍵的臨床或工程挑戰是甚麼？

3. What is the most significant clinical/engineering challenge where Week 13 knowledge would be essential?
4. Rate confidence 1–10 for each of the 5 core mental models.
   為五個核心心智模型各評信心 1–10 分；低於 7 分者寫明需補甚麼。

4. Rate confidence 1–10 for each of the 5 core mental models; for any below 7, state what needs to be supplemented.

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

> The most counterintuitive concept was stress shielding: stronger does not mean better, and an implant that is too stiff instead makes bone disappear; this is exactly like a stiff steel beam taking the load away from a flexible concrete frame. The spirit of the Frost threshold is to keep stress within a usable window, rather than the lower the safer.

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

1. Why does calculating only σ = F/A misjudge the safety of the femoral stem? What does eccentric bending change?
2. Kt = 2.5 應該乘在哪個應力上？它與疲勞缺口係數 Kf 有何不同？

2. On which stress should Kt = 2.5 be multiplied? How does it differ from the fatigue notch factor Kf?
3. von Mises 準則在單軸拉伸時給出甚麼？何時它才真正發揮作用？

3. What does the von Mises criterion give under uniaxial tension? When does it truly come into play?
4. 三種材料中誰的安全係數最高？為甚麼最高者未必是最佳植入物？

4. Which of the three materials has the highest safety factor? Why is the highest not necessarily the best implant?
5. 用平行彈簧模型量化載荷分擔：鈦柄與鈷鉻柄各搶走多少載荷？

5. Use the parallel-spring model to quantify load sharing: how much load do the titanium stem and the cobalt-chromium stem each take?
6. Frost 閾值 800 µε 與文獻窗口有何出入？報告中應如何誠實表述？

6. How does the Frost threshold of 800 µε differ from the literature window? How should it be stated honestly in the report?
7. 哪些設計修改能減應力遮蔽而不犧牲初期穩定性？各有何代價？

7. Which design modifications can reduce stress shielding without sacrificing initial stability? What does each cost?
8. 為甚麼 Kelvin-Voigt 模型原則上不能擬合應力鬆弛數據？

8. Why can the Kelvin-Voigt model in principle not fit stress-relaxation data?
9. SLS 擬合的殘差若呈系統性圖案，說明甚麼？兩項 Prony 級數如何改善？

9. If the residuals of the SLS fit show a systematic pattern, what does that indicate? How does a two-term Prony series improve it?
10. 肌腱鬆弛數據如何影響縫合張力與人工韌帶設計的時間尺度判斷？

10. How do tendon relaxation data affect judgements of the time scale for suture tension and artificial ligament design?

## Deep Dive 1 偏心載荷與彎曲應力 Eccentric loading and bending

髖關節力作用於股骨頭中心，柄軸在外側，力臂 offset 令柄如懸臂樑 cantilever。
軸向應力與彎曲應力疊加 superposition 是土木力學的舊朋友，但人體載荷方向
隨步態改變，危險截面亦隨之移動，這是與建築結構的關鍵分別。

The hip joint force acts at the centre of the femoral head, the stem axis lies laterally, and the lever arm, the offset, makes the stem act like a cantilever beam. Superposition of axial stress and bending stress is an old friend from civil mechanics, but the direction of human loading changes with gait and the critical section moves with it; this is the key difference from building structures.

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

Variables: F is load (N), A is cross-sectional area (mm²), e is eccentricity (mm), M is bending moment (N·mm), c is the distance from the neutral axis to the outer edge (mm), and I is the second moment of area (mm⁴). Worked example: F = 2500 N and A = 400 mm² give σ_axial = 6.25 MPa. Assuming the cross-section is approximately circular, radius r = √(400/π) = 11.3 mm, and section modulus Z = πr³/4 ≈ 1130 mm³. With e = 40 mm, M = 100,000 N·mm and σ_bend = 100000/1130 ≈ 88 MPa. The total tensile stress on the lateral side is about 88 + 6 = 94 MPa (the sign depends on the side), about fifteen times the purely axial value. Real case: the stem-neck junction and the proximal lateral stem are exactly the common sites of clinical stem fracture and fatigue cracking, consistent with the bending picture; designers enlarge the proximal cross-section and use a fillet to reduce Kt, rather than blindly changing to a stronger material.

## Deep Dive 2 應力集中、von Mises 與安全係數 Stress concentration and yield

幾何突變令應力流線擠迫，峰值應力 = Kt × 名義應力。von Mises 等效應力
把三個主應力化成與單軸屈服可比的純量，是延性金屬的標準判據。

A geometric discontinuity squeezes the stress flow lines, and peak stress = Kt × nominal stress. The von Mises equivalent stress converts the three principal stresses into a scalar comparable with uniaxial yield, and is the standard criterion for ductile metals.

$$ \sigma_{vm} = \sqrt{\frac{1}{2}\left[(\sigma_1-\sigma_2)^2+(\sigma_2-\sigma_3)^2+(\sigma_3-\sigma_1)^2\right]}, \qquad SF = \frac{\sigma_{yield}}{\sigma_{vm,peak}} $$

變量：σ1、σ2、σ3 主應力 principal stresses (MPa)。
Worked example：若危險點近似單軸拉伸 94 MPa，Kt = 2.5 作用於頸部局部名義應力，
峰值約 2.5 × 94 = 235 MPa，σ_vm ≈ 235 MPa。安全係數：Ti-6Al-4V 為
880/235 ≈ 3.7；CoCrMo 為 450/235 ≈ 1.9；SS316L 為 215/235 ≈ 0.91，
即按題目給定屈服值，316L 在此簡化模型下已屈服。若只用軸向 6.25 MPa，
峰值僅 15.6 MPa，三者 SF 分別高達 56、29、14——數字漂亮卻誤導。
真實案例：早期不鏽鋼柄的疲勞斷裂促使業界轉向鈦合金與鈷鉻合金，
並以鍛造、噴丸 shot peening 與表面處理提升疲勞壽命。

Variables: σ1, σ2, and σ3 are the principal stresses (MPa). Worked example: if the critical point is approximately in uniaxial tension at 94 MPa and Kt = 2.5 acts on the local nominal stress at the neck, the peak is about 2.5 × 94 = 235 MPa, and σ_vm ≈ 235 MPa. Safety factors: Ti-6Al-4V is 880/235 ≈ 3.7; CoCrMo is 450/235 ≈ 1.9; SS316L is 215/235 ≈ 0.91, that is, on the yield value given in the problem, 316L has already yielded in this simplified model. If only the axial 6.25 MPa were used, the peak would be only 15.6 MPa and the three safety factors would be as high as 56, 29, and 14 — beautiful numbers, but misleading. Real case: fatigue fractures of early stainless-steel stems prompted the industry to move to titanium and cobalt-chromium alloys, and to improve fatigue life by forging, shot peening, and surface treatment.

## Deep Dive 3 應力遮蔽與載荷分擔 Stress shielding and load sharing

把柄與骨看成並聯彈簧 parallel springs：兩者應變相同，載荷按 EA 比例分配。
這是理解遮蔽最簡單而有力的模型，亦是有限元重塑模型的起點（Huiskes 1992）。

Treat the stem and bone as parallel springs: the two have the same strain, and load is distributed in proportion to EA. This is the simplest and most powerful model for understanding shielding, and also the starting point for finite-element remodelling models (Huiskes 1992).

$$ \frac{F_{implant}}{F_{total}} = \frac{E_i A_i}{E_i A_i + E_b A_b}, \qquad \varepsilon = \frac{F_{total}}{E_i A_i + E_b A_b} $$

變量：Ei、Eb 植入物與骨模量 (MPa)、Ai、Ab 截面積 (mm²)、ε 共同應變。
Worked example：取 Ab = 600 mm²、Eb = 18,000 MPa，骨 EA = 10.8 × 10⁶ N。
鈦柄 EA = 110,000 × 400 = 44 × 10⁶ N，載荷份額 = 44/(44+10.8) ≈ 80%；
鈷鉻柄 84/(84+10.8) ≈ 89%；316L 為 76/(76+10.8) ≈ 88%。
完整骨單獨受力時應變 = 2500/(10.8×10⁶) ≈ 231 µε；加鈦柄後降至約 46 µε，
跌幅約 80%。真實案例：全塗層鈷鉻柄術後近端骨密度下降可達兩三成，
Gruen zone 7（calcar 區）最明顯；近端塗層短柄的設計正是回應此現象。

Variables: Ei and Eb are the implant and bone moduli (MPa), Ai and Ab are cross-sectional areas (mm²), and ε is the common strain. Worked example: take Ab = 600 mm² and Eb = 18,000 MPa, so bone EA = 10.8 × 10⁶ N. A titanium stem has EA = 110,000 × 400 = 44 × 10⁶ N, a load share of 44/(44+10.8) ≈ 80%; a cobalt-chromium stem is 84/(84+10.8) ≈ 89%; 316L is 76/(76+10.8) ≈ 88%. When intact bone carries load alone, strain = 2500/(10.8×10⁶) ≈ 231 µε; after adding a titanium stem it falls to about 46 µε, a drop of about 80%. Real case: after a fully coated cobalt-chromium stem, proximal bone density can fall by two to three tenths, most obviously in Gruen zone 7 (the calcar region); the design of proximally coated short stems is precisely a response to this phenomenon.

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

The Maxwell model (spring in series with dashpot) relaxes to zero and suits fluids; the Kelvin-Voigt model (spring in parallel with dashpot) describes creep to a finite strain, and under constant strain the stress is constant, so in principle it cannot relax — the Kelvin-Voigt relaxation formula given in the original problem actually borrows an exponential form, and the report should point this out, which is exactly the depth of understanding the marker wants to see. SLS (a spring in parallel with a Maxwell arm) combines instantaneous elasticity, relaxation, and equilibrium stress, and is the minimum model for solid tissue.

$$ \sigma(t) = \sigma_\infty + (\sigma_0 - \sigma_\infty) e^{-t/\tau}, \qquad \tau = \frac{\eta}{E_1} $$

變量：σ0 初始應力、σ∞ 平衡應力 (MPa)、τ 鬆弛時間 (s)、η 黏度、E1 鬆弛臂模量。
Worked example：取 σ0 = 50、σ∞ = 17 MPa。t = 10 s 實測 30.5 MPa，
由 30.5 = 17 + 33e^(−10/τ) 得 τ ≈ 11 s；t = 30 s 實測 24 MPa，
得 τ ≈ 19 s。τ 隨時間窗變大，證明單一時間尺度不足，組織有鬆弛譜。
真實案例：韌帶重建術後移植物張力在數分鐘至數小時內鬆弛，
外科醫生預張拉 preconditioning 正是利用此現象穩定張力。

Variables: σ0 is initial stress, σ∞ is equilibrium stress (MPa), τ is relaxation time (s), η is viscosity, and E1 is the modulus of the relaxing arm. Worked example: take σ0 = 50 and σ∞ = 17 MPa. At t = 10 s the measured value is 30.5 MPa, and from 30.5 = 17 + 33e^(−10/τ) we get τ ≈ 11 s; at t = 30 s the measured value is 24 MPa, giving τ ≈ 19 s. That τ grows with the time window proves a single time scale is insufficient and the tissue has a relaxation spectrum. Real case: after ligament reconstruction, graft tension relaxes within minutes to hours, and surgeons' preconditioning uses exactly this phenomenon to stabilise tension.

## Deep Dive 5 擬合、殘差與 QLV Fitting, residuals, and QLV

最小二乘 least squares 找令殘差平方和最小的參數；R² 量度解釋變異比例，
RMSE 以 MPa 為單位量度典型誤差。殘差圖 residual plot 比單一數字更誠實：
隨機散佈代表模型形狀正確，系統性彎曲代表缺了物理機制。

Least squares finds the parameters that minimise the sum of squared residuals; R² measures the proportion of variance explained, and RMSE measures typical error in MPa. A residual plot is more honest than a single number: random scatter means the model shape is correct, and systematic curvature means a physical mechanism is missing.

$$ R^2 = 1 - \frac{\sum (\sigma_i - \hat{\sigma}_i)^2}{\sum (\sigma_i - \bar{\sigma})^2}, \qquad RMSE = \sqrt{\frac{1}{n}\sum (\sigma_i - \hat{\sigma}_i)^2} $$

變量：σi 實測應力、σ̂i 模型預測、σ̄ 實測平均、n 數據點數（本週 n = 9）。
Worked example：數據平均約 28.6 MPa。SLS 取 σ0 = 50、σ∞ = 17、τ = 15 s，
預測 t = 1 s 為 47.9（實測 42）、t = 5 s 為 40.7（實測 35）、
t = 300 s 為 17.0（實測 17.8）：早期系統性高估、晚期接近，
殘差呈圖案而非噪聲。兩項 Prony 級數（快 τ 約 2 s、慢 τ 約 60 s）
或 Fung 1993 的 QLV 連續譜能同時捕捉快跌與慢尾。
真實案例：人工肌腱與組織工程支架的規格書若只報單一模量而不報鬆弛，
植入後張力衰減會令關節鬆弛，屬設計規格缺失而非材料「失效」。

Variables: σi is measured stress, σ̂i is model prediction, σ̄ is the measured mean, and n is the number of data points (this week n = 9). Worked example: the data mean is about 28.6 MPa. With SLS taking σ0 = 50, σ∞ = 17, and τ = 15 s, the prediction at t = 1 s is 47.9 (measured 42), at t = 5 s is 40.7 (measured 35), and at t = 300 s is 17.0 (measured 17.8): systematic overestimation early and closeness late, so the residuals form a pattern rather than noise. A two-term Prony series (fast τ about 2 s, slow τ about 60 s) or Fung 1993's QLV continuous spectrum can capture both the fast fall and the slow tail. Real case: if the specification sheet for an artificial tendon or tissue-engineering scaffold reports only a single modulus and not relaxation, tension decay after implantation will loosen the joint; that is a missing design specification, not material "failure".

以下 Python 骨架示範三份功課的計算核心（只作閱讀與自行改寫，不執行來源程式）。

The following Python skeleton demonstrates the computational core of the three assignments (for reading and rewriting yourself only; do not execute source code).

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

Code reading: the first part calculates axial stress, bending, and Kt separately, avoiding multiplying the peak onto the wrong base; the second part uses `curve_fit` for nonlinear least squares, with the initial value p0 taken from the data endpoints and the hand-calculated τ of Deep Dive 4, so optimisation is less likely to fall into a local minimum. When submitting, you must additionally add the Maxwell fit, a residual plot, and a plot of data against fitted curves.

## 詳解 1 純軸向模型的誤判

σ = F/A = 2500/400 = 6.25 MPa 只描述壓縮分量。髖力偏心 40 mm 產生
M = 100 N·m，彎曲應力約 88 MPa，主導危險截面。誤判後果：安全係數
被高估約十五倍，316L 看似綽綽有餘，計入彎曲與 Kt 後卻跌破屈服。
深層理解的標誌，是先畫自由體圖 free-body diagram 問力往哪裡走，
再決定用哪條公式。

σ = F/A = 2500/400 = 6.25 MPa describes only the compressive component. The hip force eccentric by 40 mm produces M = 100 N·m, and bending stress of about 88 MPa dominates the critical section. Consequence of the misjudgement: the safety factor is overestimated by about fifteen times; 316L looks more than adequate, but after including bending and Kt it falls below yield. The mark of deep understanding is first drawing a free-body diagram to ask where the force goes, and only then deciding which formula to use.

## 詳解 2 Kt 的正確用法

Kt 乘的是該幾何突變處的名義應力 nominal stress，定義須與 Kt 圖表一致
（毛截面或淨截面）。本週頸部名義應力約 94 MPa，峰值約 235 MPa。
疲勞缺口係數 Kf = 1 + q(Kt − 1)，q 為缺口敏感度 notch sensitivity，
通常 Kf < Kt；靜態屈服校核用 Kt，疲勞校核用 Kf 並配合 S-N 曲線。
把 Kt 乘到全柄平均應力或重複乘兩次，都是常見失分點。

Kt multiplies the nominal stress at that geometric discontinuity, and the definition must agree with the Kt chart (gross section or net section). This week the nominal neck stress is about 94 MPa and the peak about 235 MPa. The fatigue notch factor is Kf = 1 + q(Kt − 1), where q is notch sensitivity, and usually Kf < Kt; static yield checking uses Kt, while fatigue checking uses Kf together with an S-N curve. Multiplying Kt onto the average stress of the whole stem, or multiplying it twice, are both common ways to lose marks.

## 詳解 3 von Mises 的角色

單軸時 σ_vm = |σ1|，公式退化為絕對值，看似多餘。柄頸同時有彎曲拉應力、
扭轉剪應力與接觸壓應力時，主應力不再單一，von Mises 把三維狀態
映射到單軸屈服強度作比較。延性金屬用 von Mises，脆性材料或骨水泥
則可能用最大主應力或 Mohr-Coulomb 準則——選準則本身是工程判斷。

In uniaxial loading σ_vm = |σ1|, and the formula degenerates to an absolute value, seemingly redundant. When the stem neck simultaneously has bending tensile stress, torsional shear stress, and contact compressive stress, the principal stresses are no longer single, and von Mises maps the three-dimensional state onto uniaxial yield strength for comparison. Ductile metals use von Mises, while brittle materials or bone cement may use maximum principal stress or the Mohr-Coulomb criterion — choosing the criterion is itself engineering judgement.

## 詳解 4 安全係數最高不等於最佳

按峰值 235 MPa：Ti SF ≈ 3.7、CoCrMo ≈ 1.9、316L ≈ 0.91。
鈦合金同時勝在模量最低（110 GPa）、密度最低（4.43 g/cm³）、
耐腐蝕與骨長入相容性佳，代價是成本高、抗磨損不如鈷鉻（故股骨頭
常另選陶瓷或鈷鉻）。316L 便宜易加工，但模量高、屈服低、含鎳，
不適合本情境的無骨水泥長柄。推薦 Ti-6Al-4V 的理據是多準則平衡，
而非單一 SF 排名。

At a peak of 235 MPa: Ti SF ≈ 3.7, CoCrMo ≈ 1.9, and 316L ≈ 0.91. Titanium alloy also wins on lowest modulus (110 GPa), lowest density (4.43 g/cm³), corrosion resistance, and good compatibility with bone ingrowth; the cost is high price and wear resistance inferior to cobalt-chromium (so the femoral head often instead uses ceramic or cobalt-chromium). 316L is cheap and easy to machine, but has high modulus, low yield, and contains nickel, making it unsuitable for this scenario's cementless long stem. The justification for recommending Ti-6Al-4V is multi-criteria balance, not a single SF ranking.

## 詳解 5 載荷分擔量化

用 Deep Dive 3 的並聯模型：骨 EA = 10.8 MN，鈦柄 44 MN 佔 80%，
鈷鉻柄 84 MN 佔 89%，316L 76 MN 佔 88%。骨應變由完整狀態約 231 µε
跌至鈦柄約 46 µε、鈷鉻柄約 26 µε。注意此為軸向簡化，彎曲下近端
外側應變較高，但相對跌幅的方向與量級正確，足以支持遮蔽論證。

Using the parallel model of Deep Dive 3: bone EA = 10.8 MN, a titanium stem at 44 MN takes 80%, a cobalt-chromium stem at 84 MN takes 89%, and 316L at 76 MN takes 88%. Bone strain falls from about 231 µε in the intact state to about 46 µε with a titanium stem and about 26 µε with a cobalt-chromium stem. Note that this is an axial simplification; under bending, proximal lateral strain is higher, but the direction and order of magnitude of the relative fall are correct, sufficient to support the shielding argument.

## 詳解 6 Frost 閾值的誠實表述

題目給 800 µε 作教學判據；文獻 mechanostat 窗口約為 disuse 低於
50–100 µε、adapted 約 100–1500 µε、formation 高於約 1500 µε，
且隨部位與物種而異（Frost 1987）。誠實寫法：「按題目判據 800 µε，
三種柄下骨應變均低於閾值，預期吸收；按文獻窗口，鈦柄的相對保存
仍最佳，但絕對預測需有限元與臨床數據。」把簡化標明為簡化，是學術誠信。

The problem gives 800 µε as a teaching criterion; the literature mechanostat window is approximately disuse below 50–100 µε, adapted about 100–1500 µε, and formation above about 1500 µε, varying with site and species (Frost 1987). Honest wording: "By the problem's criterion of 800 µε, bone strain under all three stems is below the threshold and resorption is expected; by the literature window, the titanium stem still preserves bone best in relative terms, but absolute prediction requires finite-element and clinical data." Labelling a simplification as a simplification is academic integrity.

## 詳解 7 減遮蔽設計修改

選項一：近端多孔塗層 + 錐形短柄，迫使近端傳力，代價是初期穩定要求高。
選項二：降低結構剛度——較細截面、中空或開槽 slotted stem，代價是
疲勞強度下降須重新校核。選項三：低模量 β 鈦合金（E 約 55–80 GPa），
代價是成本與長期數據較少。選項四：可控孔隙率 3D 列印晶格 lattice，
模量可調至接近骨，代價是製造與疲勞驗證複雜。答題須寫代價，否則只是廣告。

Option one: proximal porous coating + a tapered short stem, forcing proximal load transfer, at the cost of high demands on initial stability. Option two: reduce structural stiffness — a thinner cross-section, hollow, or a slotted stem — at the cost of reduced fatigue strength that must be rechecked. Option three: low-modulus β titanium alloy (E about 55–80 GPa), at the cost of price and less long-term data. Option four: a 3D-printed lattice with controlled porosity, whose modulus can be tuned close to bone, at the cost of complex manufacturing and fatigue validation. An answer must state the cost, otherwise it is just advertising.

## 詳解 8 Kelvin-Voigt 不能鬆弛

Kelvin-Voigt 是彈簧並聯阻尼器：σ = Eε + η dε/dt。恆定應變時
dε/dt = 0，故 σ = Eε0 恆定（初始瞬間除外），數學上不可能由 50 MPa
跌至 17.8 MPa。它擅長描述蠕變：恆定應力下應變指數趨近 σ/E。
報告若硬擬合出「參數」，殘差會巨大且參數無物理意義；正確做法是
指出模型與試驗模式不匹配，並以 SLS 或 Maxwell 作鬆弛比較。

Kelvin-Voigt is a spring in parallel with a dashpot: σ = Eε + η dε/dt. Under constant strain dε/dt = 0, so σ = Eε0 is constant (except for the initial instant), and mathematically it cannot fall from 50 MPa to 17.8 MPa. It excels at describing creep: under constant stress, strain approaches σ/E exponentially. If a report forcibly fits "parameters", the residuals will be huge and the parameters physically meaningless; the correct approach is to point out that the model does not match the test mode, and to use SLS or Maxwell for the relaxation comparison.

## 詳解 9 殘差圖案與 Prony 級數

SLS 單指數早期高估、晚期貼近，殘差呈系統性彎曲，代表缺快時間尺度。
兩項 Prony：σ(t) = σ∞ + A1 e^(−t/τ1) + A2 e^(−t/τ2)，
快項 τ1 約 1–3 s 捕捉首秒跌 8 MPa，慢項 τ2 約 50–100 s 捕捉慢尾。
代價是參數由 3 增至 5，須警惕過擬合 overfitting，並以殘差隨機化
而非僅 R² 提升作判準。Maxwell 模型預測 σ → 0，與 300 s 仍有
17.8 MPa 矛盾，長期殘差必然系統性偏低，故肌腱是 SLS 型固體而非 Maxwell 流體。

The single-exponential SLS overestimates early and fits closely late, and the residuals curve systematically, indicating a missing fast time scale. Two-term Prony: σ(t) = σ∞ + A1 e^(−t/τ1) + A2 e^(−t/τ2), where the fast term τ1 of about 1–3 s captures the 8 MPa fall in the first second and the slow term τ2 of about 50–100 s captures the slow tail. The cost is parameters increasing from 3 to 5, so beware of overfitting, and use randomisation of residuals rather than merely an R² increase as the criterion. The Maxwell model predicts σ → 0, contradicting the 17.8 MPa still present at 300 s, so long-term residuals must be systematically low; hence tendon is an SLS-type solid, not a Maxwell fluid.

## 詳解 10 鬆弛數據的臨床含意

5% 應變下張力 300 s 內剩 36%，意味縫合或移植物的初始張力大部分
在手術後數分鐘已衰減。設計含意：預張拉 preconditioning、術中
多次循環載荷、或選用鬆弛較慢的材料；規格應報 σ∞/σ0 比值與 τ，
而非只報瞬時模量。時間尺度亦分層：秒至分鐘是黏彈鬆弛，
週至月是組織重塑，年是植入物疲勞與骨適應——混淆尺度是本週最大陷阱。

At 5% strain, only 36% of tension remains within 300 s, meaning most of the initial tension of a suture or graft has already decayed within minutes after surgery. Design implications: preconditioning, multiple intraoperative loading cycles, or choosing a material that relaxes more slowly; specifications should report the σ∞/σ0 ratio and τ, not only the instantaneous modulus. Time scales are also layered: seconds to minutes are viscoelastic relaxation, weeks to months are tissue remodelling, and years are implant fatigue and bone adaptation — confusing the scales is this week's biggest trap.

## 提交前最後檢查 Final check

- [ ] Deliverable 1 有自由體圖、彎曲校核、Kt、von Mises、三材料 SF

- [ ] Deliverable 1 has a free-body diagram, bending check, Kt, von Mises, and SF for the three materials.
- [ ] 剛度比：Ti 約 6.1、CoCrMo 約 11.7、SS316L 約 10.6（對 18 GPa 皮質骨）

- [ ] Stiffness ratios: Ti about 6.1, CoCrMo about 11.7, SS316L about 10.6 (against 18 GPa cortical bone).
- [ ] 設計修改寫明機制與代價，Frost 閾值標明為簡化判據

- [ ] The design modification states its mechanism and cost, and the Frost threshold is labelled as a simplified criterion.
- [ ] Deliverable 2 三模型參數、R²、RMSE、殘差圖齊全，Kelvin-Voigt 已糾正

- [ ] Deliverable 2 has parameters, R², RMSE, and residual plots for the three models, and Kelvin-Voigt has been corrected.
- [ ] SLS 結論：σ0 約 50 MPa、σ∞ 約 17 MPa、τ 約 10–20 s，肌腱屬 SLS 型

- [ ] SLS conclusion: σ0 about 50 MPa, σ∞ about 17 MPa, τ about 10–20 s; tendon is SLS-type.
- [ ] Deliverable 3 回應四條提示，五模型信心評分完整

- [ ] Deliverable 3 answers the four prompts, with complete confidence ratings for the five mental models.
- [ ] 全部圖表有標題、軸標籤、單位；程式有註解且可重現所有數字

- [ ] All figures and tables have titles, axis labels, and units; the code is commented and can reproduce all numbers.

參考學者 key scholars：Wolff 1892、Maxwell 1867、Pauwels 1965、
Frost 1987、Huiskes 1992、Fung 1993。引用時寫明主張與年份，
不杜撰頁碼與期刊細節；題目給定數值與文獻數值分開標示。

Key scholars: Wolff 1892, Maxwell 1867, Pauwels 1965, Frost 1987, Huiskes 1992, and Fung 1993. When citing, state the claim and year, do not fabricate page numbers or journal details, and label values given in the problem separately from literature values.
