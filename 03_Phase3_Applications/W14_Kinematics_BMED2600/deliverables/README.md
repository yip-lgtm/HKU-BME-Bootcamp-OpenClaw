# Week 14 Deliverables — Kinematics, Gait, and Bone Fracture

> **課程 Course**: BMED2600 · Phase 3 Applications · Week 14 Kinematics
> **Due**: End of Week 14 weekend
> **Submission**: Push to `03_Phase3_Applications/W14_Kinematics_BMED2600/deliverables/`
> **本週主線**: 用運動學 kinematics 描述「怎樣動」，用動力學 kinetics 解釋「為何這樣受力」，再用骨力學 bone mechanics 判斷「會不會斷」。三份 deliverable 不是三個孤立功課，而是同一條臨床推理鏈：量度 movement → 推算 load → 評估 tissue failure risk → 提出 intervention。

---

## 0. 本週交付總覽 Deliverables at a Glance

| # | Deliverable | Type 類型 | 字數 / 形式 | 核心問題 |
|---|---|---|---|---|
| 1 | Motion Capture Data Analysis Report | Technical Report + Python notebook | 1500–2000 words | 膝骨關節炎 knee OA 如何改變步態？ |
| 2 | Bone Fracture Risk Assessment Report | Engineering Analysis Report | 1000–1500 words | 65 歲骨質疏鬆婦女跌倒，三個部位哪個最危險？ |
| 3 | Weekly Reflection Log | Reflection Journal | 300–500 words | inverse dynamics 與 structural analysis 方向有何不同？ |

**提交前自查 Submission checklist**

- [ ] Deliverable 1 有 knee angle–time curve（0–100% gait cycle）、hip/knee/ankle moments、Saunders 六決定因素分析、兩項介入建議
- [ ] Deliverable 2 三個部位都有 stress 計算、單位、strength comparison、安全係數 safety factor 與風險排名
- [ ] Deliverable 3 三條 reflection prompts 全部回答，confidence rating 有具體練習計劃
- [ ] 所有圖表有 axis labels、units、legend；所有數字可追溯到給定 data 或明示的假設 assumption
- [ ] Python notebook 可由上而下重跑，random seed 固定，輸出圖與報告數字一致

```mermaid
flowchart TD
    A[Marker data 標記點] --> B[Joint angles 關節角度]
    B --> C[Gait cycle 步態週期]
    D[Force plate 測力台] --> E[Ground reaction force]
    C --> F[Inverse dynamics 逆動力學]
    E --> F
    F --> G[Joint moments 關節力矩]
    G --> H[Clinical decision 臨床決策]
    H --> I[Orthosis or surgery 矯形或手術]
```

上圖是本週的方法骨架：kinematics 只需要位置與時間，kinetics 還需要外力與 segment inertial properties。混淆兩者，是 Deliverable 1 最常見的失分位。

### 中英對照術語表 Terminology

| English | 中文 | 本週用法 |
|---|---|---|
| kinematics | 運動學 | 描述 displacement、velocity、acceleration，不問力 |
| kinetics | 動力學 | 研究 force、moment 與 motion 的關係 |
| gait cycle | 步態週期 | 同一隻腳兩次 heel strike 之間，定義為 0–100% |
| stance phase | 支撐期 | 腳接觸地面，約佔週期 60% |
| swing phase | 擺動期 | 腳離地向前，約佔週期 40% |
| cadence | 步頻 | steps/min，每分鐘步數 |
| stride length | 步幅長 | 同一隻腳相鄰兩次落地距離，約為兩步 |
| double support | 雙支撐期 | 兩腳同時著地，穩定性指標 |
| ground reaction force, GRF | 地面反作用力 | force plate 量度，垂直分量峰值約 1.1–1.2 BW |
| joint moment | 關節力矩 | inverse dynamics 推算，單位 N·m |
| knee adduction moment, KAM | 膝內收力矩 | 內側膝 OA 負荷的常用 surrogate |
| inverse dynamics | 逆動力學 | 由 motion + GRF 反推 net joint moment |
| osteoarthritis, OA | 骨關節炎 | 軟骨退化、骨贅、滑膜炎與疼痛的綜合症 |
| osteoporosis | 骨質疏鬆 | 骨量與微結構下降，脆性骨折風險上升 |
| BMD T-score | 骨密度 T 值 | 與年輕成人平均值相差的標準差數 |
| bending stress | 彎曲應力 | $\sigma = My/I$，外層纖維最大 |
| safety factor | 安全係數 | strength 除以 applied stress |

---

## 1. 5 個核心心智模型

### 模型 1：步態是受控的跌倒 — Inverted Pendulum（Saunders 1953）

- **學者 Scholar**: Saunders 1953 提出六個 determinants of gait；其後 Perry 1992 把步態週期系統化為臨床分析框架。
- **機制 Mechanism**: 支撐腿近似倒立擺 inverted pendulum，身體質心 centre of mass (COM) 在支撐腳上方畫弧；pelvic rotation、pelvic obliquity、stance knee flexion、foot/ankle mechanisms、lateral pelvic displacement 共同壓平 COM 軌跡，減少垂直升降與能量浪費。正常 COM 垂直位移只有約 5 cm，而非剛性圓規步態的十多厘米。
- **BME 應用**: 膝 OA 患者 stance knee flexion 由 5° 變 8°（見 Deliverable 1 data）看似「更彎」，其實是僵硬與避痛下的代償模式改變；要問的是 COM 軌跡與能量成本有否上升，而非只看單一角度。
- **具體數字**: 步速 1.40 m/s、cadence 110 steps/min 時 step length $=1.40\times60/110=0.76$ m；OA 患者 1.05 m/s、95 steps/min，step length 只有 0.66 m，短了約 13%。

### 模型 2：由外而內的逆推 — Inverse Dynamics（Winter 1991）

- **學者 Scholar**: Winter 1991 系統整理 human gait 的 biomechanics 與 motor control 量度方法；Cappozzo 2005 則討論 marker-based motion capture 的誤差來源。
- **機制 Mechanism**: 已知 segment 的 position、velocity、acceleration 與 GRF，用 Newton–Euler 方程由足部逐節向上推 ankle → knee → hip 的 net joint force 與 moment。Net moment 是所有肌肉、韌帶、接觸力的合效應，不能直接拆成單一肌肉力。
- **BME 應用**: Deliverable 1 的 peak knee extension moment 由健康 45 N·m 降至 OA 38 N·m（−16%），反映 quadriceps 避痛減載 pain avoidance 與肌力下降，而非「膝關節變輕鬆了」。
- **具體數字**: 若 GRF 為 800 N、力線距膝中心 0.04 m，moment 已達 $800\times0.04=32$ N·m；力臂誤差 1 cm 就帶來 8 N·m 誤差，接近兩組差異 7 N·m 本身——所以 marker placement 精度直接決定結論可信度。

### 模型 3：負荷決定退化方向 — Mechanostat 與 Wolff 定律（Wolff 1892；Frost 1987）

- **學者 Scholar**: Wolff 1892 提出骨骼沿主應力方向重塑；Frost 1987 的 mechanostat 理論把 strain 分為 disuse、adapted、overload 區間。
- **機制 Mechanism**: 骨與軟骨都對機械環境敏感：太少負荷導致骨流失與肌肉萎縮，適中負荷維持組織，過高或集中負荷導致微損傷累積。OA 的內側間室 medial compartment 若長期承受過高 KAM，軟骨磨損與骨硬化互相 reinforcing。
- **BME 應用**: 介入設計不是「完全卸載」，而是把 load 重新分佈：lateral wedge insole、knee brace、減重、quadriceps strengthening 都是在調 mechanostat 的輸入。
- **具體數字**: 體重減 5 kg，步行時膝接觸力約減 20 kg 等效負荷（約 4 倍體重減量），這是減重對膝 OA 症狀有效的力學基礎。

### 模型 4：強度不是一個數字 — 組織層級與失效模式（Currey 2002）

- **學者 Scholar**: Currey 2002 總結骨的力學性質隨結構層級、方向與年齡的變化。
- **機制 Mechanism**: Cortical bone 壓縮強度可達約 170 MPa、拉伸約 120 MPa（年輕成人量級）；trabecular bone 強度低一個數量級，約 2–10 MPa，視乎 apparent density。把 vertebral body（以 trabecular 為主）拿去與 100 MPa 比較，會嚴重低估風險——這是 Deliverable 2 必須修正的直覺錯誤。
- **BME 應用**: 三個部位失效模式不同：L1 是 trabecular compression / wedge fracture，femoral neck 是 bending 下 superior 側 tension，tibial shaft 是 cortical bending。比較時必須用對應組織與對應 loading mode 的 strength。
- **具體數字**: 本週 tibia 計算得 bending stress 約 108 MPa（見 Deep Dive 4），已接近 osteoporotic cortical bone 的彎曲強度量級，safety factor 只有約 1.1–1.4。

### 模型 5：風險 = 負荷 × 脆弱度 × 跌倒概率（Kanis 2008）

- **學者 Scholar**: Kanis 2008 發表 FRAX 模型，把 BMD 與臨床風險因子合成 10 年骨折概率；Melton 1992 的流行病學工作量化了年齡與骨折率的關係。
- **機制 Mechanism**: Fracture 發生當 applied load 超過 bone strength 的那一刻；但 population risk 還取決於跌倒頻率、跌倒方向、軟組織緩衝與保護反應。T-score −3.2 表示 BMD 比年輕平均低 3.2 個標準差，屬 osteoporosis 且遠低於 −2.5 診斷門檻。
- **BME 應用**: Deliverable 2 的排名不能只看 stress/strength 比值，還要問：邊個部位在 sideways fall 最易受力？Femoral neck 正是側跌時直接受撞擊與彎曲的位置，故臨床後果最嚴重。
- **具體數字**: 髖部骨折後一年死亡率在高齡族群約 15–25% 量級，遠高於椎體或脛骨骨折；risk ranking 要同時交代 probability 與 consequence。

```mermaid
mindmap
  root((W14 Gait and Bone))
    Kinematics
      Joint angles
      Cadence
      Step length
    Kinetics
      GRF
      Joint moments
      KAM
    Bone
      Cortical
      Trabecular
      BMD
    Clinical
      OA gait
      Fracture risk
      Intervention
```

---

## 2. 3 個根本分歧

### 分歧 1：Saunders 六決定因素還成立嗎？

- **支持方**: Saunders 1953 的框架教學價值高，把 COM 平滑化拆成六個可觀察機制，臨床人員可用肉眼檢查 pelvic drop、knee stiffness 等徵象，Deliverable 1 亦以此為評分骨架。
- **反對方**: 後續研究指出六因素並非各自獨立、亦非全部以「節能」為目的；例如 stance knee flexion 的節能貢獻被高估，COM 軌跡平滑化部分是 inverted pendulum 力學的自然結果而非神經控制目標。把每個偏差都歸因於某個 determinant，容易變成事後貼標籤。
- **含義 Implication**: 報告中應把六因素當作 hypothesis generator：指出哪個因素受影響、預測哪個可量度量會變（例如 double support time 上升），再用 data 驗證，而不是背誦清單。

### 分歧 2：KAM 是不是內側膝 OA 進展的可靠 surrogate？

- **支持方**: Andriacchi 2004 等工作顯示 knee adduction moment 與內側間室負荷及 OA 進展相關，且可由 gait lab 非侵入量度；brace 與 wedge 的試驗亦以 KAM 下降為主要力學終點。
- **反對方**: KAM 是 external net moment，不等於 cartilage contact force；muscle co-contraction 可在 KAM 不變時大幅提高接觸力。部分降低 KAM 的介入（如 lateral wedge）臨床止痛效果不一致，提示 surrogate 與 patient outcome 之間有落差。
- **含義 Implication**: Deliverable 1 建議介入時要同時講 mechanical rationale 與 evidence limit：預期 KAM 降多少、疼痛與功能要用甚麼量表跟進，不能只報 moment 數字。

### 分歧 3：骨折預防應以 BMD 還是以跌倒為中心？

- **支持方 BMD 中心**: Kanis 2008 的 FRAX 與藥物試驗顯示，提高 BMD 的抗骨吸收藥可降低椎體骨折約 40–70%、髖部骨折約 30–40% 量級；BMD 可量度、可追蹤，適合篩查 T-score −3.2 這類高危者。
- **反對方跌倒中心**: 大部分髖部骨折由跌倒觸發，BMD 只解釋部分風險；肌力、平衡、視力、家居環境與藥物副作用決定跌倒概率與方向，單靠藥物不能消除 sideways fall 的衝擊力（可達數倍體重）。
- **含義 Implication**: Deliverable 2 的建議必須三線並行：pharmacological（抗骨吸收 / 促骨形成，轉介醫生評估）、surgical / protective（hip protector、必要時評估）、lifestyle（阻力與平衡訓練、維他命 D 與鈣攝取、家居防跌），並說明每項針對 risk 方程哪一項。

```mermaid
graph LR
    A[Saunders determinants] --> B[Teaching value]
    A --> C[Energy claim disputed]
    D[KAM surrogate] --> E[Noninvasive load proxy]
    D --> F[Contact force gap]
    G[Fracture prevention] --> H[BMD and drugs]
    G --> I[Falls and environment]
```

---

## 3. 10 個深度問題

1. 步速下降 25% 但 cadence 只下降 14%，step length 與 gait cycle time 各變多少？哪個參數最能反映 OA 的功能限制？
2. 為何 OA 患者 stance knee flexion 上升（5°→8°）而 swing flexion 下降（65°→52°），兩者機制有何不同？
3. Peak knee extension moment 下降 16%，是好事還是壞事？如何分辨 pain avoidance、quadriceps weakness 與步速下降的貢獻？
4. Double support time 由 0.12 s 升至 0.18 s，換算成 gait cycle 百分比後，穩定性解讀有何改變？
5. Inverse dynamics 的 net joint moment 為何不能直接告訴我們 quadriceps force？Co-contraction 會如何扭曲解讀？
6. Marker placement 誤差 1 cm 如何傳播到 knee moment？這對「38 vs 45 N·m」的組間差異意味甚麼？
7. L1 站立壓應力只有約 0.3–0.9 MPa，為何椎體仍會骨折？Trabecular strength 與 flexion loading 如何改變結論？
8. Femoral neck superior 側為何是 tensile 而非 compressive？Neck-shaft angle 125° 在計算中扮演甚麼角色？
9. Tibial shaft 三點彎曲 M = 100 N·m 得 stress 約 108 MPa，safety factor 如何隨 wall thickness 與 strength 假設變化？
10. 若只能選一項介入給 Deliverable 1 的 OA 患者、以及一項給 Deliverable 2 的骨質疏鬆婦女，你的選擇與量化預期效果是甚麼？

---

## 4. Deliverable 1 — Motion Capture Data Analysis Report

### 4.1 Scenario 與給定數據 Given Data

你是 BME clinical researcher，比較 unilateral knee OA 患者與 age-matched healthy control 的 gait data（synthetic, based on literature）。

| Parameter 參數 | Healthy control | Knee OA patient | 差異 |
|---|---|---|---|
| Walking speed 步速 | 1.40 m/s | 1.05 m/s | −25% |
| Cadence 步頻 | 110 steps/min | 95 steps/min | −14% |
| Knee flexion, stance max | 5° | 8° | +3°，更僵硬 |
| Knee flexion, swing max | 65° | 52° | −13°，擺動不足 |
| Peak knee extension moment | 45 N·m | 38 N·m | −16% |
| Double support time | 0.12 s | 0.18 s | +50% |

衍生量（報告應自行計算並列明公式）：

- Step length：healthy $1.40 \times 60 / 110 = 0.76$ m；OA $1.05 \times 60 / 95 = 0.66$ m。
- Gait cycle time：healthy $120/110 = 1.09$ s；OA $120/95 = 1.26$ s。
- Double support 佔週期：healthy 約 $0.12/1.09 \approx 11\%$（每段）；OA 約 $0.18/1.26 \approx 14\%$。絕對時間升 50%，但因週期同時拉長，百分比升幅較溫和——兩個數字都要報。

### 4.2 Tasks 與評分要點

1. **[40 pts] Kinematic comparison**：Plot knee angle–time curves（0–100% gait cycle），比較兩組。優秀答案要指出 loading response 的小屈曲峰、mid-stance 伸直、pre-swing 至 mid-swing 的大屈曲峰（約 60–65°），以及 OA 的 swing peak 下降與 stance 僵硬。
2. **[30 pts] Kinetic analysis**：Compute hip、knee、ankle peak moments，解釋 OA knee extension moment 下降：quadriceps weakness + pain avoidance + 步速下降三者疊加。
3. **[20 pts] Clinical interpretation**：用 Saunders 六 determinants 解釋哪些受影響、如何造成觀察到的偏差。
4. **[10 pts] Treatment recommendations**：兩項 orthotic / surgical interventions，附 biomechanical justification。

### 4.3 參考 Python：合成曲線與繪圖（notebook 起點）

以下程式用給定峰值合成示範曲線，**只作教學示範**；正式報告應以真實 marker data 計算 joint angle，並在 notebook 註明合成假設。Joint angle 由 thigh 與 shank 向量夾角定義：

$$ \theta_{knee} = \arccos\left(\frac{\mathbf{v}_{thigh}\cdot\mathbf{v}_{shank}}{\lVert\mathbf{v}_{thigh}\rVert\,\lVert\mathbf{v}_{shank}\rVert}\right) $$

其中 $\mathbf{v}_{thigh}$ 為 hip→knee 向量、$\mathbf{v}_{shank}$ 為 knee→ankle 向量；完全伸直時兩向量同向，$\theta$ 接近 0°（依 sign convention 報告 flexion 為正）。數值例：$\mathbf{v}_{thigh}=(0,-0.42)$ m、$\mathbf{v}_{shank}=(0.10,-0.41)$ m，內積 $=0.172$，模長乘積 $=0.42\times0.422=0.177$，$\cos\theta=0.972$，$\theta\approx13.6°$。

```python
import numpy as np
import matplotlib.pyplot as plt

# Synthetic teaching curves anchored to the given peak values
pct = np.linspace(0, 100, 401)  # gait cycle %

def knee_curve(stance_peak, swing_peak):
    # loading-response bump near 15%, swing peak near 73%
    stance = stance_peak * np.exp(-0.5 * ((pct - 15) / 9) ** 2)
    swing = swing_peak * np.exp(-0.5 * ((pct - 73) / 11) ** 2)
    base = 2.0  # near-extension offset in mid-stance
    return base + stance + swing

healthy = knee_curve(stance_peak=5, swing_peak=63)   # max ~65 deg in swing
oa = knee_curve(stance_peak=8, swing_peak=50)        # max ~52 deg in swing

plt.figure(figsize=(8, 4.5))
plt.plot(pct, healthy, label="Healthy control")
plt.plot(pct, oa, label="Knee OA patient")
plt.axvspan(0, 60, alpha=0.08)  # stance phase shading
plt.xlabel("Gait cycle (%)")
plt.ylabel("Knee flexion (deg)")
plt.title("Knee flexion across the gait cycle")
plt.legend()
plt.tight_layout()
plt.savefig("knee_angle_curves.png", dpi=200)

# Derived spatiotemporal parameters
for name, speed, cadence in [("Healthy", 1.40, 110), ("OA", 1.05, 95)]:
    step_length = speed * 60 / cadence
    cycle_time = 120 / cadence
    print(name, f"step={step_length:.2f} m", f"cycle={cycle_time:.2f} s")
```

程式解讀：Gaussian bump 是教學近似，真實曲線在 heel strike 附近有更尖的 loading response、toe-off 後快速屈曲；報告圖必須標示 stance/swing 分界（約 60%）、峰值位置與兩組差異的百分比，而非只貼圖不解讀。

### 4.4 Rubric 評分表

| Criterion | Excellent | Good | Satisfactory |
|---|---|---|---|
| Kinematic comparison | Clear plots, proper axis labels, quantitative comparison | Good plots, minor analysis gaps | Basic plots, limited interpretation |
| Kinetic analysis | All moments computed correctly, proper units | Correct with minor errors | Partial analysis |
| Clinical interpretation | All 6 determinants discussed, linked to OA | 4–5 determinants discussed | Limited connection |
| Recommendations | Two interventions with biomechanical rationale | One well-justified intervention | Generic recommendations |

```mermaid
sequenceDiagram
    participant Lab as Gait Lab
    participant Data as Marker and Force Data
    participant Model as Inverse Dynamics
    participant Clinic as Clinical Team
    Lab->>Data: Capture walking trials
    Data->>Model: Angles and GRF
    Model->>Clinic: Joint moments
    Clinic->>Clinic: Compare with control
    Clinic-->>Lab: Intervention plan
```

---

## 5. Deliverable 2 — Bone Fracture Risk Assessment Report

### 5.1 Scenario 與給定數據

65 歲婦女，體重 60 kg（weight $=60\times9.81=589$ N），由站立高度跌倒，osteoporosis，femoral neck BMD T-score $=-3.2$。評估三個部位：

| Site 部位 | Geometry 幾何 | 主要失效模式 |
|---|---|---|
| L1 vertebral body | Area $=11$ cm²，height $=2.4$ cm | Trabecular compression |
| Femoral neck | Area $=3.0$ cm²，neck-shaft angle $=125°$ | Bending，superior tension |
| Tibial shaft | Diameter $=2.4$ cm，wall thickness $=0.3$ cm | Cortical bending |

### 5.2 Tasks

1. **[30 pts] L1 compression**：Estimate compressive stress during standing，與 vertebral ultimate strength 比較。注意：原題提示的約 100 MPa 是 cortical 量級，vertebral trabecular strength 應以約 2–5 MPa（osteoporotic 更低）作對照，並在報告中明言此修正。
2. **[30 pts] Femoral neck**：Calculate tensile stress at superior femoral neck during single-leg stance，與 tensile strength（$\sigma_{ult,tension}\approx100$ MPa，osteoporotic cortical 量級）比較。
3. **[20 pts] Tibial bending**：3-point bending moment $M=100$ N·m，calculate bending stress 並與 tibial bending strength 比較。
4. **[20 pts] Clinical recommendations**：Rank 三部位風險，提出 pharmacological、surgical、lifestyle 預防措施。

### 5.3 核心公式與數值預覽

壓應力 compressive stress：

$$ \sigma_c = \frac{F}{A} $$

$F$ 為軸向力（N），$A$ 為 cross-sectional area（m²）。L1 站立時上半身重量約為體重 60%，$F\approx0.6\times589=353$ N，$A=11\text{ cm}^2=1.1\times10^{-3}$ m²，$\sigma_c\approx0.32$ MPa；計入肌肉共同收縮約 1000 N 時約 0.91 MPa。與 trabecular strength 2–5 MPa 比，safety factor 約 2–6，日常站立安全，但前屈提重或跌倒衝擊可把 load 推高數倍。

彎曲應力 bending stress：

$$ \sigma_b = \frac{M c}{I} $$

$M$ 為 bending moment，$c$ 為中性軸至外層距離，$I$ 為 second moment of area。Tibia 為空心圓管，$D=2.4$ cm、$d=2.4-2\times0.3=1.8$ cm，$I=\frac{\pi}{64}(D^4-d^4)=1.11$ cm⁴，$c=1.2$ cm，$M=100$ N·m 得 $\sigma_b\approx108$ MPa。

關節力矩（Deliverable 1 與 2 共用）：

$$ \mathbf{M}_{joint} = \mathbf{r} \times \mathbf{F}_{GRF} + I_{segment}\,\boldsymbol{\alpha} $$

$\mathbf{r}$ 為 joint centre 至 GRF 作用點向量，$\boldsymbol{\alpha}$ 為 segment angular acceleration。步行時 inertial term 通常較 GRF term 小，但快速擺動或跌倒時不可忽略。數值例見模型 2：800 N × 0.04 m = 32 N·m。

### 5.4 參考 Python：三部位應力計算

```python
import math

g = 9.81
mass = 60.0
weight = mass * g  # 589 N

# L1 vertebral body: standing compression
F_l1 = 0.6 * weight            # upper-body fraction, stated assumption
A_l1 = 11e-4                   # 11 cm^2 in m^2
sigma_l1 = F_l1 / A_l1 / 1e6   # MPa
print(f"L1 standing stress = {sigma_l1:.2f} MPa")

# Femoral neck: single-leg stance, hip joint reaction ~2.5 BW
F_hip = 2.5 * weight
moment_arm = 0.05              # m, stated assumption
M_neck = F_hip * moment_arm    # N m
A_neck = 3.0e-4                # m^2
r_neck = math.sqrt(A_neck / math.pi)
I_neck = math.pi * r_neck**4 / 4
sigma_neck = M_neck * r_neck / I_neck / 1e6
print(f"Femoral neck bending stress = {sigma_neck:.0f} MPa")

# Tibial shaft: hollow tube, M = 100 N m
D, d = 0.024, 0.018            # m
I_tibia = math.pi / 64 * (D**4 - d**4)
sigma_tibia = 100 * (D / 2) / I_tibia / 1e6
print(f"Tibial bending stress = {sigma_tibia:.0f} MPa")
```

預期輸出量級：L1 約 0.32 MPa、femoral neck 約 100 MPa、tibia 約 108 MPa。報告必須做 sensitivity check：moment arm 改 0.04–0.06 m，femoral neck stress 約 80–120 MPa，結論由「邊緣」變「超標」，所以假設要寫明。

### 5.5 Rubric 評分表

| Criterion | Pts | Notes |
|---|---|---|
| Accurate stress calculations | 30 | All three sites, proper units |
| Correct fracture criterion application | 20 | Compare to appropriate strength values |
| Risk ranking with justification | 20 | Clear ranking + clinical reasoning |
| Treatment recommendations | 20 | Match analysis findings |
| Report quality | 10 | Organization, clarity, figures |

```mermaid
stateDiagram-v2
    [*] --> Standing
    Standing --> SingleLegStance
    SingleLegStance --> Walking
    Walking --> Standing
    Standing --> Fall
    Fall --> ImpactLoad
    ImpactLoad --> FractureCheck
    FractureCheck --> [*]
```

---

## 6. Deliverable 3 — Weekly Reflection Log

**Type**: Reflection Journal（300–500 words）。逐題回答，避免流水帳；每題至少引用一個本週數字或模型。

1. What surprised you most about the complexity of normal walking gait? How does this inform your understanding of gait pathology?
   - 提示：可由 COM 只升降約 5 cm、double support 只佔約 11%、swing 需要 65° knee flexion 切入；正常步態是多系統協調，病理是代償鏈而非單點故障。
2. How does inverse dynamics (computing forces from motion) differ from structural engineering analysis (computing motion from forces)? Which direction is more commonly used in BME and why?
   - 提示：BME 臨床多用 inverse，因為 motion 與 GRF 可量度、肌肉力不可直接量度；forward dynamics 用於模擬介入與 prosthesis 控制，但需要 muscle model 與 optimisation 假設。
3. Rate your confidence (1–10) on: (a) computing joint angles from marker data, (b) performing inverse dynamics, (c) analyzing GRF patterns. For any <7, what needs more practice?
   - 提示：練習計劃要具體，例如「用 5 組已知角度的 marker 座標驗證 arccos 公式」「手算一組 ankle moment 再與程式對照」。

```mermaid
classDiagram
    class GaitReport {
        +plotKneeCurves()
        +computeMoments()
        +interpretDeterminants()
    }
    class FractureReport {
        +stressL1()
        +stressFemoralNeck()
        +stressTibia()
        +rankRisk()
    }
    class ReflectionLog {
        +answerPrompts()
        +rateConfidence()
    }
    GaitReport --> FractureReport : shared load concepts
    FractureReport --> ReflectionLog : lessons learned
```

---

## Deep Dive 1：步態週期與時空參數 Gait Cycle and Spatiotemporal Parameters

步態分析的第一步是把時間正規化：同側 heel strike 為 0%，下一次同側 heel strike 為 100%。Stance 約 0–60%，swing 約 60–100%；double support 出現在週期起訖兩段。Perry 1992 的分期（loading response、mid-stance、terminal stance、pre-swing、initial/mid/terminal swing）讓「邊個時段出問題」可被精確定位。

**Worked example**: OA 患者 cadence 95 steps/min，gait cycle time $=120/95=1.26$ s，stance 約 $0.60\times1.26=0.76$ s。若 double support 每段 0.18 s，兩段共 0.36 s，佔週期約 29%，遠高於健康的約 22%（$2\times0.12/1.09$）。這表示患者把更多時間花在「兩腳著地求穩」，single support 時間縮短，患側負重信心不足。

**Real case**: 臨床上步速是強力預後指標：1.05 m/s 仍屬社區步行量級，但已接近 1.0 m/s 的功能門檻；若跌至 0.8 m/s 以下，社區活動與跌倒風險明顯惡化。報告應把 1.40→1.05 m/s 解讀為功能儲備下降，而非只寫「變慢了」。

## Deep Dive 2：膝角度曲線的形狀閱讀 Reading the Knee Angle Curve

健康膝曲線有兩個峰：loading response 約 15–20° 的小峰（本週 synthetic data 以 stance max 5° 簡化，報告應註明與文獻典型值的差異），以及 swing 約 60–65° 的大峰，確保 toe clearance。OA 曲線 stance 更僵（8° 且變化幅度小）、swing 峰降至 52°，代表擺動時屈曲不足，需要 hip hiking 或 circumduction 代償，增加能量成本與絆倒風險。

**Worked example**: Swing flexion 少 13°，以 shank length 0.42 m 估算，足部離地高度損失約 $0.42\times(\sin65°-\sin52°)\approx0.42\times0.118\approx0.05$ m，即約 5 cm clearance 損失——對門檻與地毯邊已是實際絆倒風險。這個換算把「角度差」變成「功能後果」，是優秀報告的寫法。

**Real case**: Kellgren 1957 的 OA 分級以 X 光骨贅與關節間隙為主，但 gait lab 的角度曲線可早於影像變化反映功能代償；兩者互補，不能互相取代。

## Deep Dive 3：逆動力學與關節力矩 Inverse Dynamics and Joint Moments

Inverse dynamics 由 distal 向 proximal 逐節計算：先用 GRF 與 foot segment 參數求 ankle moment，再把結果傳到 shank 求 knee moment，最後到 thigh 求 hip moment。每一步都用 $\sum\mathbf{F}=m\mathbf{a}$ 與 $\sum\mathbf{M}=I\boldsymbol{\alpha}$。Winter 1991 強調 segment mass、COM 位置與 moment of inertia 多來自 cadaver 或迴歸方程，對 OA 患者（肌肉萎縮、水腫）可能系統性偏差。

**Worked example**: Ankle 在 push-off 時 GRF 約 1.1 BW（以 70 kg 計約 755 N），力線在 ankle 前方約 0.12 m，plantarflexor moment 約 $755\times0.12\approx91$ N·m，與文獻約 1.3 N·m/kg 量級一致。Knee extension moment 45 N·m 若以 70 kg 正規化為 0.64 N·m/kg；報告應同時給 absolute 與 mass-normalised 數值，方便跨研究比較。

**Real case**: Total knee replacement 術前 gait analysis 可量化 stiff-knee gait 與 quadriceps avoidance，術後同一 protocol 追蹤 moment 是否回復；但疼痛消失後 moment 上升未必代表軟骨負荷下降，需配合 KAM 與影像。

## Deep Dive 4：骨應力計算的假設管理 Bone Stress and Assumption Management

三個部位的計算難度不在公式，而在假設：L1 的 load fraction、femoral neck 的 moment arm 與截面形狀、tibia 的 wall thickness 均直接縮放答案。Currey 2002 指出 cortical bone 強度隨年齡與孔隙率下降，osteoporotic 假設下用年輕成人 strength 會高估 safety factor。

**Worked example**: Tibia 若 wall thickness 由 0.3 cm 減至 0.24 cm（內徑 1.92 cm），$I=\frac{\pi}{64}(2.4^4-1.92^4)$ cm⁴ $=\frac{\pi}{64}(33.18-13.59)=0.962$ cm⁴，$\sigma=100\times0.012/0.962\times10^{-8}$… 換算得約 125 MPa，比原來 108 MPa 高 16%。骨內膜吸收 endosteal resorption 正是老化骨變脆的幾何機制：材料未變，截面先輸。

**Real case**: Hayes 1996 的跌倒力學研究顯示 sideways fall 撞擊髖部的力量可達數千牛頓，軟組織厚度與地面硬度決定峰值；這解釋為何 femoral neck 在「站立計算已邊緣」之下，跌倒時幾乎必然超標。

## Deep Dive 5：由數字到介入 From Numbers to Interventions

介入設計要對應機制：OA 患者 swing flexion 不足與 quadriceps 弱，首選 progressive quadriceps / hip abductor strengthening 加 gait training；內側負荷高可考慮 valgus knee brace 或 lateral wedge，但證據強度要如實交代；若疼痛與畸形嚴重且保守治療失敗，轉介評估 high tibial osteotomy 或 total knee replacement。骨質疏鬆婦女則以抗骨吸收藥物評估、阻力與平衡訓練、家居防跌、hip protector 為組合。

**Worked example**: 若 brace 把 KAM 力臂縮短 0.01 m、GRF 700 N，moment 下降 $700\times0.01=7$ N·m，恰與兩組 knee moment 差同量級；報告用這種「力臂語言」量化介入，比寫「brace 有助卸載」有力得多。

**Real case**: Cummings 1993 的前瞻研究把低 BMD、跌倒與骨折風險因子量化，支持多因子介入而非單一藥物或單一矯形器。

---

## 7. 詳解區：10 個深度問題的完整解答

### 詳解 1：步速、步頻與步長的分解

Step length healthy 0.76 m、OA 0.66 m（−13%）；gait cycle time 1.09 s → 1.26 s（+16%）。步速 $=$ step length $\times$ cadence $/60$，兩因子同時下降乘出 −25%。最能反映功能限制的是步速本身（整合指標、預後證據最強），但機制解讀要看 step length：患側 single support 不敢負重，健側步長被迫縮短，是 OA 典型的 antalgic pattern。

### 詳解 2：Stance 僵硬與 Swing 不足的不同機制

Stance 8° 是負重下避痛與 quadriceps 控制不足：膝不敢完全伸直鎖定、亦不敢大幅屈曲吸震，活動幅度被壓縮。Swing 52° 是非負重問題：疼痛、關節囊僵硬、hamstring / quadriceps 協調與 toe clearance 策略共同限制屈曲。一個是 load tolerance 問題，一個是 range of motion 與 motor control 問題，介入不同：前者練肌力與負重信心，後者練活動度與步態再訓練。

### 詳解 3：Knee extension moment 下降是警號

45→38 N·m（−16%）主要反映 quadriceps avoidance：患者減少伸膝肌輸出以降低髕股與脛股接觸力、避開疼痛，同時步速下降本身亦降低 moment 需求。分辨方法：以相同步速重測或做 speed-matched comparison，並量度 quadriceps 最大肌力；若肌力正常而 moment 低，偏向 pain avoidance；若肌力同步下降，則 weakness 是主因。長期卸載會加速肌肉萎縮與骨流失，形成惡性循環。

### 詳解 4：Double support 的百分比換算

Healthy 每段約 11%、OA 約 14%（見 4.1 節）；兩段合計約 22% vs 29%。絕對時間 +50% 看似戲劇化，部分只是週期拉長的結果；百分比才可跨步速比較。結論不變：OA 患者更依賴雙支撐求穩，single-limb support 信心與平衡控制下降，跌倒風險評估應跟進。

### 詳解 5：Net moment 與肌肉力的鴻溝

Net joint moment 是 agonist、antagonist、韌帶與接觸力的代數和。Quadriceps 與 hamstring 同時收縮（co-contraction）時，net moment 可不變，但 joint contact force 大幅上升，軟骨負荷被低估。要估計個別肌肉力需 EMG-informed model 或 optimisation（例如最小化肌肉應力平方和），每個假設都要交代。這是 Andriacchi 2004 以來 gait kinetics 解讀的核心限制。

### 詳解 6：Marker 誤差傳播

Moment $=F\times d$，$\Delta M = F\times\Delta d = 800\times0.01=8$ N·m。組間差異只有 7 N·m，單一 marker 誤差已可淹沒效應。對策：同一操作者貼 marker、static calibration trial、重複試驗取平均、報告 trial-to-trial variability，並避免過度解讀小差異。Cappozzo 2005 的 soft tissue artefact 警告正是此意：皮膚標記不等於骨骼運動。

### 詳解 7：L1 為何低應力仍骨折

站立 0.32 MPa、計肌肉約 0.91 MPa，對 trabecular strength 2–5 MPa 的 safety factor 約 2–6，日常安全。但前屈提 10 kg 物件時，椎體 load 可達 2000–3000 N，應力約 1.8–2.7 MPa，加上 flexion 使應力集中於椎體前緣（wedge），osteoporotic trabecular 已變薄斷裂，局部應力遠高於平均值。骨折是局部失效，不是平均應力遊戲；原題 100 MPa 的 cortical 比較會得出「絕對安全」的錯誤結論，必須修正。

### 詳解 8：Femoral neck 的拉伸側與角度角色

Single-leg stance 時 hip joint reaction 約 2.5 BW 作用於股骨頭，femoral neck 如懸臂樑 cantilever 受彎：superior（lateral）側受拉、inferior（medial）側受壓。骨的 tensile strength 低於 compressive，故裂紋多由 superior 側起始。Neck-shaft angle 125° 決定力線與頸軸的夾角及 moment arm 大小：角度越小（coxa vara）力臂越長、bending 越大；計算中以 moment arm 0.05 m 概括此幾何，報告應做 0.04–0.06 m sensitivity（stress 約 80–120 MPa）。

### 詳解 9：Tibia safety factor 的敏感度

基準 $\sigma\approx108$ MPa；若 bending strength 取 150 MPa（較健康 cortical），safety factor $=150/108\approx1.39$；若 osteoporotic 取 120 MPa，safety factor 只有 1.11。Wall thickness 減 20% 使 stress 升至約 125 MPa（Deep Dive 4），safety factor 跌穿 1.0。結論：tibia 在給定 100 N·m 下屬邊緣，排名中段，但跌倒姿勢若扭轉成分增加，spiral fracture 風險另計。

### 詳解 10：單一介入的選擇與量化預期

OA 患者首選 progressive quadriceps strengthening + gait training：目標 12 週內 quadriceps 力矩提升 20–30%、步速由 1.05 回升至約 1.15 m/s、swing flexion 改善 5–10°，以同一 gait protocol 驗證。骨質疏鬆婦女首選轉介醫生評估抗骨吸收藥物（T-score −3.2 已屬高危）並同步平衡與阻力訓練：藥物目標降低椎體與髖部骨折風險約三至四成量級，訓練目標降低跌倒率；兩者針對 risk 方程不同因子，缺一不可，報告要寫明監測指標（BMD、跌倒日誌、肌力）。

---

## 8. 參考學者與延伸閱讀 References

- Saunders 1953 — determinants of gait 的原始框架。
- Kellgren 1957 — OA 放射學分級。
- Winter 1991 — human gait biomechanics 與量度方法。
- Perry 1992 — 臨床步態分析分期。
- Melton 1992 — 骨折流行病學。
- Cummings 1993 — 骨折風險因子前瞻研究。
- Hayes 1996 — 跌倒衝擊力學。
- Currey 2002 — 骨力學性質總覽。
- Andriacchi 2004 — 膝 OA 負荷與 KAM。
- Cappozzo 2005 — motion capture 誤差與 soft tissue artefact。
- Kanis 2008 — FRAX 骨折風險模型。
- Frost 1987 — mechanostat 理論；Wolff 1892 — 骨重塑定律。

## 9. 最後檢查 Final Check

交卷前逐項確認：圖有單位與 legend、moment 有正規化版本、Saunders 六因素逐一對應 data、三部位 stress 有 strength 對照與 safety factor、排名同時考慮 probability 與 consequence、reflection 每題有數字支撐。做到這些，報告才由「完成功課」變成「臨床推理」。
