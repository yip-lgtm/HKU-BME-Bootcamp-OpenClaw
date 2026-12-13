# Week 6 Self-Quiz — Phase 1 Comprehensive Review（第一階段綜合測驗）

> HKU BME Bootcamp · Phase 1 Life Sciences · W06 Phase 1 Integration
> 覆蓋 Weeks 1–5：化學與緩衝、生物分子與酶、生物能量學、細胞生物學、體內平衡。
> 建議時間 2 小時，總分 100 分：Part A 20 題 MCQ 共 80 分，Part B 5 題短答共 20 分。
> 本文件同時是測驗與複習講義：先遮住答案作答，再用 Deep Dive 與詳解逐題核對推理，
> 不要只記字母。生物醫學工程（biomedical engineering, BME）的核心能力，是把化學平衡、
> 膜電位、能量轉換與回饋控制連成一條可量測、可建模、可設計醫療裝置的因果鏈。

## 如何使用本測驗 How to Use This Quiz

1. 第一遍限時作答：MCQ 每題約 3 分鐘，短答每題約 10 分鐘，先寫公式再代數字。
2. 第二遍標記信心：確定、猶豫、猜測三級；猶豫題往往比錯題更能暴露概念缺口。
3. 第三遍讀詳解：檢查自己錯在定義、單位、數量級，還是把相關性誤當因果。
4. 最後做 10 個深度問題：能口頭講清機制並算出數字，才算真正整合 Phase 1。

評分不只看分數。若你能解釋「為何血液 pKa 6.1 的碳酸氫鹽仍是好緩衝」、
「為何氰化物使細胞在氧充足時仍窒息」、「為何靜息電位接近鉀平衡電位而非鈉」，
你已跨過死記硬背，進入工程式生理建模。

## 中英對照術語表 Bilingual Terminology

| 中文 | English | 本週要點 |
|---|---|---|
| 緩衝溶液 | buffer solution | 弱酸與共軛鹼抵抗 pH 變化 |
| 酸解離常數 | acid dissociation constant, Ka | pKa 越低，酸越強 |
| 共軛鹼 | conjugate base | 弱酸失去質子後的形態 A⁻ |
| 氫鍵 | hydrogen bond | 水高表面張力與蛋白摺疊基礎 |
| 酶動力學 | enzyme kinetics | 速率隨受質濃度飽和 |
| 米氏常數 | Michaelis constant, Km | 速率達 Vmax 一半時的 [S] |
| 競爭性抑制 | competitive inhibition | 表觀 Km 上升，Vmax 不變 |
| 流體鑲嵌模型 | fluid mosaic model | 蛋白在脂雙層中側向擴散 |
| 主動運輸 | active transport | 逆梯度，需 ATP 或離子梯度 |
| 糖酵解 | glycolysis | 每葡萄糖淨產 2 ATP（細胞質） |
| 化學滲透 | chemiosmosis | 質子梯度驅動 ATP 合成 |
| 電子傳遞鏈 | electron transport chain, ETC | 電子最終傳給氧生成水 |
| 靜息膜電位 | resting membrane potential | 神經元約 −70 mV |
| 動作電位 | action potential | 鈉內流去極化，鉀外流再極化 |
| 絕對不應期 | absolute refractory period | 鈉通道失活，無法再興奮 |
| 細胞骨架 | cytoskeleton | 微管、肌動蛋白、中間絲 |
| 受體介導內吞 | receptor-mediated endocytosis | 如 LDL 與轉鐵蛋白攝取 |
| 體內平衡 | homeostasis | 負回饋維持內環境穩定 |
| 負回饋 | negative feedback | 輸出抑制上游分泌或作用 |
| 腎上腺髓質 | adrenal medulla | 分泌腎上腺素為主的兒茶酚胺 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：平衡比例決定 pH — Henderson 1908、Hasselbalch 1917

機制：弱酸 HA 與共軛鹼 A⁻ 的比例，而非絕對量，決定 pH。當 pH = pKa，
兩者相等；pH 高一個單位，A⁻ 是 HA 的 10 倍。BME 應用：血氣分析儀、
透析液配方、細胞培養基 CO₂／碳酸氫鹽緩衝都靠此式。具體數字：血液 pH 7.4、
碳酸 pKa 6.1，比例 10^1.3 ≈ 20，即 [HCO₃⁻] 約 24 mM 對溶解 CO₂ 約 1.2 mM。
工程啟示：感測器量到的是比例的對數，校準必須在對數尺度思考。

### 模型 2：飽和與競爭 — Michaelis 1913

機制：酶活性位有限，受質 [S] 升高時速率先近線性、後飽和至 Vmax；
Km 是半飽和濃度。競爭性抑制劑佔據活性位，提高表觀 Km，
但高 [S] 可把它「擠走」，故 Vmax 不變。BME 應用：藥物劑量設計、
酵素型葡萄糖感測器、代謝通量分析。具體數字：若 Vmax = 100 μmol/min、
Km = 2 mM，[S] = 2 mM 時 v = 50；加抑制劑使表觀 Km 變 6 mM，
同一 [S] 下 v 降至 25 μmol/min。

### 模型 3：質子梯度是可充電電池 — Mitchell 1961

機制：電子傳遞鏈把質子泵出粒線體內膜，形成電化學梯度；
ATP 合成酶讓質子回流並把 ADP 磷酸化。能量先存成梯度，再轉成化學鍵。
BME 應用：理解缺血再灌注損傷、粒線體疾病、解偶聯劑與代謝監測。
具體數字：膜電位約 −180 mV 加 ΔpH 約 0.5，質子動力約 210 mV；
每合成 1 ATP 連同運輸約需 4 個質子回流。

### 模型 4：膜電位是離子梯度的加權投票 — Hodgkin 1952、Huxley 1952

機制：靜息時膜對 K⁺ 通透性最高，電位被拉向 EK ≈ −91 mV；
少量 Na⁺ 漏入把它拉回約 −70 mV。動作電位是電壓門控 Na⁺ 通道
正回饋開啟、隨後失活，K⁺ 通道延遲開啟的時序戲。BME 應用：
心電圖、神經刺激、起搏器與腦機介面的閾值設計。具體數字：
閾值約 −55 mV，峰值約 +30 mV，全程約 1–2 ms，絕對不應期約 1 ms。

### 模型 5：負回饋把變量釘在設定點附近 — Cannon 1932、Bernard 1865

機制：感測器偵測偏差，控制中心比較設定點，效應器反向修正；
增益越高、延遲越短，穩態誤差越小但越易震盪。BME 應用：
人工胰臟閉環胰島素泵、體溫管理、呼吸器血氧控制。
具體數字：血糖空腹約 5.5 mM（100 mg/dL），胰島素與升糖素
在分鐘至小時尺度互相拮抗；HPT 軸 T3/T4 則以天為尺度回饋抑制 TRH 與 TSH。

```mermaid
mindmap
  root((Phase 1 Integration))
    Chemistry
      Buffer ratio
      Hydrogen bonds
    Enzymes
      Saturation
      Inhibition
    Energy
      Glycolysis
      Chemiosmosis
    Cell
      Membrane potential
      Transport
    Homeostasis
      Negative feedback
      Hormone axes
```

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：每葡萄糖到底產多少 ATP？30–32 還是 36–38？

舊教科書派（36–38）：假設 NADH 的 P/O 比為 3、FADH₂ 為 2，
整數相加乾淨漂亮。現代派（約 30–32）：實測 P/O 約 2.5 與 1.5，
加上質子漏、ATP/ADP 運輸成本、以及細胞質 NADH 經不同穿梭系統
（甘油磷酸穿梭較少、蘋果酸–天冬胺酸穿梭較多）而有範圍。
含義：工程計算要用範圍與條件，不要把 ATP 產量當自然常數；
組織、氧供與膜完整性都會改變實際產率。

### 分歧 2：靜息電位主要由鈉鉀泵直接造成，還是由鉀漏通道造成？

泵派強調 Skou 1957 發現的 Na⁺/K⁺-ATPase 每水解 1 ATP 泵出 3 Na⁺、
泵入 2 K⁺，淨外向電流直接貢獻數 mV。漏通道派指出：若立刻阻斷泵，
電位只緩慢衰減；真正把電位釘在 −70 mV 附近的是 K⁺ 高通透性
與既存梯度，泵的角色是長期維持梯度。含義：兩者時間尺度不同——
毫秒到秒看通道電導，分鐘到小時看泵與代謝；設計神經刺激時混淆兩者會誤判閾值。

### 分歧 3：體內平衡是固定設定點，還是預測式調節（allostasis）？

經典派（Cannon 1932）：變量圍繞固定設定點被負回饋修正，如體溫 37°C。
Allostasis 派認為大腦依預期需求提前調整設定點，例如運動前心率與血壓先升、
晝夜節律改變皮質醇基線；「穩定」是透過改變來達成。
含義：閉環醫療裝置若只用固定目標，可能與生理預測衝突；
人工胰臟需考慮餐前預告與運動預測，而非只追趕已發生的血糖偏差。

## 10 個深度問題 Ten Deep Questions

1. 為何 pKa 6.1 遠離血液 pH 7.4，碳酸氫鹽仍是血液最重要的緩衝系統？
2. 競爭性抑制下提高受質濃度能恢復 Vmax，這對藥物過量與解毒有何啟示？
3. 若 Km 很小，是否必然代表酶與受質親和力很高？什麼情況下這個推論失效？
4. 氰化物阻斷 Complex IV 時，為何血氧含量正常、靜脈血甚至偏紅，細胞卻死亡？
5. 糖酵解淨產只有 2 ATP，為何快速分裂細胞與缺氧組織仍高度依賴它？
6. 靜息電位 −70 mV 介於 EK −91 mV 與 ENa +60 mV 之間，這個位置告訴我們什麼？
7. 為何絕對不應期保證動作電位單向傳播，又如何限制最高放電頻率？
8. Na⁺/K⁺-ATPase 被抑制（如地高辛）為何能增強心肌收縮力？代價是什麼？
9. HPT 軸與血糖調節同為負回饋，為何時間尺度與級聯層數差異如此大？
10. 把 Phase 1 五週串起來：一個糖尿病患者運動時，緩衝、酶、ATP、膜電位與回饋如何同時變化？

## Deep Dive 1：緩衝與血氣 Buffer Chemistry and Blood Gas

中文講解：Henderson 1908 與 Hasselbalch 1917 的方程把酸鹼平衡寫成對數關係。
血液是「開放系統」：肺排出 CO₂、腎調節 HCO₃⁻，所以比例可被兩個器官分別控制，
這正是 pKa 不在 7.4 仍有效的關鍵——緩衝容量靠的是可調節的總量與開放邊界，
而非封閉試管中的最佳 pKa 匹配。水的高表面張力來自氫鍵網絡，
同一原理也解釋毛細作用與肺泡表面活性劑的重要性。

English: A buffer resists pH change because added H⁺ converts A⁻ to HA,
shifting the ratio only slightly when both species are abundant.

$$pH = pK_a + \log_{10}\frac{[A^-]}{[HA]}$$

變量定義：pH 為氫離子活度負對數；pKa 為酸解離常數負對數；
[A⁻] 共軛鹼濃度，[HA] 未解離酸濃度。數值例：0.1 M 醋酸鈉加
0.3 M 醋酸（pKa 4.8），pH = 4.8 + log(0.1/0.3) = 4.8 − 0.48 = 4.32。
血液例：pH = 6.1 + log(24/1.2) = 6.1 + 1.30 = 7.40，與實測吻合。
真實案例：糖尿病酮酸中毒時酮酸消耗 HCO₃⁻，呼吸代償加快排出 CO₂，
血氣同時呈現低 pH、低 HCO₃⁻、低 PaCO₂，治療需補液、胰島素並監測鉀。

```mermaid
flowchart LR
  A[Acid load] --> B[Bicarbonate consumed]
  B --> C[Carbon dioxide rises]
  C --> D[Lung ventilation up]
  D --> E[Ratio restored]
  E --> F[pH near 7.4]
```

## Deep Dive 2：酶動力學與抑制 Enzyme Kinetics and Inhibition

中文講解：Michaelis 1913 的模型假設酶–受質複合物達穩態。
速率曲線是雙曲線而非直線，提醒我們生物系統普遍飽和：
受體、運輸蛋白、感測器都有上限。競爭性抑制提高表觀 Km；
非競爭性抑制降低 Vmax；反競爭性抑制兩者都降。Lineweaver 1934
與 Burk 1934 的雙倒數圖曾用於判讀型態，現代則以非線性迴歸擬合較準。

English: Km is an operational half-saturation constant, not automatically
a pure binding dissociation constant when catalysis is fast.

$$v = \frac{V_{max}[S]}{K_m + [S]}$$

變量定義：v 初始速率；Vmax 酶全飽和時最大速率，等於 kcat 乘總酶量；
[S] 受質濃度；Km 半飽和濃度。數值例：Vmax = 120、Km = 3 mM、
[S] = 1 mM 時 v = 120 × 1 / 4 = 30（同單位）。
若競爭性抑制使表觀 Km 升至 9 mM，v = 120 × 1 / 10 = 12；
把 [S] 提高到 9 mM，v 回升至 60，證明可被受質克服。
真實案例：甲醇中毒時乙醇競爭乙醇脫氫酶，延緩甲醇轉成毒性甲酸，
是競爭性抑制用於解毒的經典臨床應用。

```mermaid
graph TD
  A[Low substrate] --> B[Rate near linear]
  B --> C[Half saturation at Km]
  C --> D[Approach Vmax]
  D --> E[Extra substrate little effect]
```

## Deep Dive 3：生物能量學與化學滲透 Bioenergetics and Chemiosmosis

中文講解：糖酵解在細胞質淨產 2 ATP、2 NADH 與 2 丙酮酸；
PFK-1 是主要限速點，受 ATP 抑制、AMP 與果糖-2,6-二磷酸活化，
如同能量電量表。粒線體電子傳遞鏈把電子最終交給氧（Complex IV），
Mitchell 1961 的化學滲透理論指出中間貨幣是質子梯度而非高能中間物。
氰化物結合 Complex IV 的 Fe³⁺，電子流停、梯度崩、ATP 枯竭。

English: Oxygen is the terminal electron acceptor; without it NADH
cannot be reoxidised and the whole chain backs up.

$$\Delta p = \Delta\psi - \frac{2.303RT}{F}\Delta pH$$

變量定義：Δp 質子動力（mV）；Δψ 膜電位（內負）；R 氣體常數；
T 絕對溫度；F 法拉第常數；ΔpH 膜兩側 pH 差。
數值例：37°C 時 2.303RT/F ≈ 61.5 mV；Δψ = −180 mV、ΔpH = 0.5
（內較鹼），Δp ≈ −180 − 61.5 × 0.5 ≈ −211 mV，量級約 210 mV。
真實案例：敗血症時粒線體功能障礙使組織在氧輸送尚可時仍乳酸上升，
提醒 BME 監測不能只看 SpO₂，還要看乳酸與灌注。

```mermaid
sequenceDiagram
  participant G as Glucose
  participant C as Cytosol
  participant M as Mitochondrion
  participant O as Oxygen
  G->>C: Glycolysis net 2 ATP
  C->>M: Pyruvate and NADH
  M->>O: Electrons to water
  M->>C: ATP export
```

## Deep Dive 4：膜、運輸與興奮性 Membrane Transport and Excitability

中文講解：Singer 1972 與 Nicolson 1972 的流體鑲嵌模型把膜看成
二維流體：磷脂雙層中蛋白側向擴散，膽固醇調節流動性。
簡單擴散、促進擴散與滲透不耗 ATP；原發主動運輸直接水解 ATP，
如 Skou 1957 的 Na⁺/K⁺-ATPase 以 3 Na⁺ 出、2 K⁺ 入維持梯度。
細胞骨架由微管、肌動蛋白絲、中間絲組成；膠原是細胞外基質，不是骨架。
受體介導內吞以網格蛋白小窩選擇性攝取 LDL 與轉鐵蛋白。

English: Excitability is timed ion selectivity: fast Na influx,
delayed K efflux, then channel recovery during refractory periods.

$$E_K = \frac{RT}{zF}\ln\frac{[K^+]_{out}}{[K^+]_{in}}$$

變量定義：EK 鉀平衡電位；z 離子價數（K⁺ 為 +1）；
[K⁺]out 胞外濃度，[K⁺]in 胞內濃度；37°C 時 RT/F ≈ 26.7 mV。
數值例：[K⁺]in = 150 mM、[K⁺]out = 5 mM，
EK = 26.7 × ln(5/150) = 26.7 × (−3.40) ≈ −91 mV。
真實案例：高血鉀使 EK 變不那麼負，靜息電位去極化，
心肌傳導變慢、ECG 出現高尖 T 波，嚴重時心搏停止——
這是電解質與電生理直接相連的急症。

```mermaid
stateDiagram-v2
  [*] --> Resting
  Resting --> Threshold: stimulus
  Threshold --> Depolarised: sodium influx
  Depolarised --> Repolarising: potassium efflux
  Repolarising --> Refractory: channels recover
  Refractory --> Resting
```

## Deep Dive 5：體內平衡與內分泌回饋 Homeostasis and Endocrine Feedback

中文講解：Cannon 1932 把 Bernard 1865 的內環境概念系統化為 homeostasis。
交感神經興奮時腎上腺髓質分泌約 80% 腎上腺素、20% 去甲腎上腺素，
心率、血壓、血糖齊升，是快速神經–內分泌反應。
HPT 軸則是慢速級聯：下視丘 TRH 促垂體 TSH，TSH 促甲狀腺 T3/T4，
T3/T4 再負回饋抑制上兩層，精細調節代謝率。
糖尿病對比：第 1 型自體免疫破壞 β 細胞、胰島素絕對缺乏；
第 2 型胰島素阻抗加 β 細胞功能衰退、相對缺乏。

English: Feedback gain and delay determine stability; hormone cascades
amplify signal while feedback at each level limits overshoot.

$$e_{ss} = \frac{d}{1 + L}$$

變量定義：e_ss 穩態誤差；d 外來擾動大小；L 迴路增益（loop gain）。
數值例：擾動使血糖傾向上升 4 mM，迴路增益 L = 3，
穩態誤差 = 4 / 4 = 1 mM；增益提高到 9，誤差降至 0.4 mM，
但延遲存在時過高增益會震盪，如胰島素劑量過猛造成低血糖反彈。
真實案例：閉環人工胰臟以連續血糖監測每 5 分鐘調整基礎胰島素，
正是把本週回饋模型做成醫療裝置。

```mermaid
flowchart TD
  A[Hypothalamus TRH] --> B[Pituitary TSH]
  B --> C[Thyroid T3 and T4]
  C --> D[Metabolic rate up]
  C --> E[Negative feedback]
  E --> A
  E --> B
```

## Part A：Multiple Choice（20 題，每題 4 分，共 80 分）

### Chemistry 化學（Q1–Q4）

**Q1.** Henderson-Hasselbalch 方程用於計算：A 酶速率 B 緩衝液 pH C 平衡常數 D 擴散速率
**答案 B**：pH = pKa + log([A⁻]/[HA])，描述 pH 與酸／共軛鹼比例。

**Q2.** 下列何者不是生物系統常見弱酸？A 碳酸 pKa 6.1 B 乳酸 pKa 3.9 C 鹽酸 pKa −7 D 醋酸 pKa 4.8
**答案 C**：HCl 是強酸，幾乎完全解離，不能形成有效緩衝對。

**Q3.** pH 7.4、pKa 6.1 時 [A⁻]/[HA] 約：A 0.2 B 2 C 10 D 20
**答案 D**：log 比例 = 1.3，比例 = 10^1.3 ≈ 20。

**Q4.** 水高表面張力主因：A 分子間共價鍵 B 分子間氫鍵 C 離子鍵 D 凡得瓦力
**答案 B**：氫鍵網絡造成強內聚力，也支持毛細作用。

### Biomolecules 生物分子（Q5–Q8）

**Q5.** Michaelis-Menten 方程描述：A 擴散速率 B 酶促反應速率對 [S] C 平衡常數 D 蛋白合成速率
**答案 B**：v = Vmax[S]/(Km + [S])，Km 處 v = Vmax/2。

**Q6.** 競爭性抑制何者為真？A Vmax 降 B Km 升 C 共價結合 D Km 升且 Vmax 降
**答案 B**：表觀 Km 上升，Vmax 不變，高 [S] 可克服。

**Q7.** 流體鑲嵌模型描述：A 剛性固定 B 蛋白漂浮於磷脂雙層 C 以膽固醇為主 D 單層磷脂
**答案 B**：Singer 1972 與 Nicolson 1972 提出二維流體膜。

**Q8.** 何種運輸需 ATP 水解？A 簡單擴散 B 促進擴散 C 滲透 D 原發主動運輸
**答案 D**：如 Na⁺/K⁺-ATPase 逆梯度運輸。

### Bioenergetics 生物能量學（Q9–Q12）

**Q9.** 糖酵解每葡萄糖淨產 ATP：A 2 B 4 C 30–32 D 36–38
**答案 A**：產 4 耗 2，淨 2；其餘來自粒線體氧化磷酸化。

**Q10.** Mitchell 化學滲透假說主張：A 高能中間物直接產 ATP B 質子梯度驅動 ATP 合成 C 電子直達氧 D 檸檬酸循環產最多 ATP
**答案 B**：Mitchell 1961 提出，1978 年獲諾貝爾獎。

**Q11.** 糖酵解限速酶：A 己糖激酶 B PFK-1 C 丙酮酸激酶 D 醛縮酶
**答案 B**：PFK-1 受 ATP 抑制、AMP 與 F2,6BP 活化。

**Q12.** 電子傳遞鏈最終電子受體：A NAD⁺ B FAD C 氧 D 輔酶 Q
**答案 C**：氧在 Complex IV 被還原成水。

### Cell Biology 細胞生物學（Q13–Q16）

**Q13.** 典型神經元靜息電位約：A 0 mV B −70 mV C +30 mV D −90 mV
**答案 B**：K⁺ 漏通道拉向 EK，Na⁺ 漏入使其約 −70 mV。

**Q14.** 何者不是細胞骨架？A 微管 B 肌動蛋白絲 C 中間絲 D 膠原纖維
**答案 D**：膠原是細胞外基質蛋白。

**Q15.** 受體介導內吞重要於：A 水運輸 B 神經傳導 C 選擇性攝取 LDL D 蛋白合成
**答案 C**：網格蛋白小窩攝取 LDL、轉鐵蛋白等配體。

**Q16.** Na⁺/K⁺-ATPase 每 ATP 運輸：A 2 Na 入 2 K 出 B 3 Na 出 2 K 入 C 各 1 D 3 K 出 2 Na 入
**答案 B**：Skou 1957 發現，淨外向電流助靜息電位為負。

### Homeostasis 體內平衡（Q17–Q20）

**Q17.** Homeostasis 指：A 對外環境反應 B 維持穩定內環境 C 產激素 D 分解食物
**答案 B**：Cannon 1932 系統化此概念。

**Q18.** 絕對不應期時：A 小刺激可興奮 B 任何刺激都不能產生動作電位 C 更易興奮 D K 通道快速開啟
**答案 B**：電壓門控 Na⁺ 通道失活，保證單向傳播。

**Q19.** 戰或逃反應腎上腺髓質分泌：A 皮質醇 B 醛固酮 C 腎上腺素 D 胰島素
**答案 C**：兒茶酚胺約 80% 腎上腺素、20% 去甲腎上腺素。

**Q20.** HPT 軸是：A 直接神經控制 B 正回饋 C 負回饋激素級聯 D 自分泌
**答案 C**：TRH → TSH → T3/T4 → 負回饋抑制下視丘與垂體。

## Part B：Short Answer（5 題，每題 4 分，共 20 分）

**B1.** 0.3 M 醋酸（pKa 4.8）加 0.1 M 醋酸鈉，pH 為何？
解：pH = 4.8 + log(0.1/0.3) = 4.8 − 0.48 = 4.32 ≈ 4.3。

**B2.** [K⁺]in = 150 mM、[K⁺]out = 5 mM、37°C，求 EK。
解：RT/F = 26.7 mV；EK = 26.7 × ln(5/150) ≈ −91 mV。

**B3.** 描述動作電位時序與 Na⁺、K⁺ 通道角色。
解：靜息 −70 mV → 閾值 −55 mV → Na⁺ 內流去極化至 +30 mV →
Na⁺ 通道失活、延遲 K⁺ 外流再極化 → 短暫超極化 → 恢復靜息。

**B4.** 比較第 1 型與第 2 型糖尿病。
解：第 1 型自體免疫破壞 β 細胞逾 90%、胰島素絕對缺乏、抗體陽性、需胰島素；
第 2 型胰島素阻抗加 β 細胞衰退、相對缺乏、抗體陰性、先生活方式與口服藥。

**B5.** 為何氰化物致命？
解：CN⁻ 結合 Complex IV Fe³⁺，電子傳遞停、質子梯度崩、ATP 合成停、
NADH 無法氧化、糖酵解受阻，細胞能量枯竭。
治療包括羥鈷胺結合 CN⁻、硫代硫酸鈉轉成硫氰酸鹽排出。

## 答案總表 Answer Key

Part A：1 B、2 C、3 D、4 B、5 B、6 B、7 B、8 D、9 A、10 B、
11 B、12 C、13 B、14 D、15 C、16 B、17 B、18 B、19 C、20 C。
Part B：B1 pH 4.32；B2 EK −91 mV；B3 見時序；B4 見對比；B5 見機制。

## 詳解 1：碳酸氫鹽為何是好緩衝

封閉系統中最佳 pKa 應接近目標 pH，但血液是開放系統：
肺控制分母 CO₂、腎控制分子 HCO₃⁻，比例 20:1 被主動維持。
酸負荷消耗 HCO₃⁻ 時，呼吸加快排出 CO₂，比例迅速回升。
加上 HCO₃⁻ 濃度高達約 24 mM，總緩衝容量大。
所以「pKa 不匹配」被器官級調節補償——這是分子化學加系統生理的範例。

## 詳解 2：競爭性抑制與解毒啟示

競爭性抑制只提高表觀 Km，Vmax 不變，意味提高受質或用替代受質
可把抑制劑擠出活性位。甲醇中毒給乙醇或 fomepizole 阻斷
乙醇脫氫酶，正是利用此原理延緩毒性代謝物生成。
反之，若藥物是競爭性抑制劑，劑量需考慮內源受質濃度波動，
如餐後受質升高會削弱藥效。

## 詳解 3：Km 不等於親和力

Km = (k−1 + kcat)/k1，只有當 kcat 遠小於 k−1 時才近似解離常數 Kd。
若催化步驟很快，Km 可大於 Kd，即使結合很緊。
工程上 Km 是操作參數：它告訴你在什麼濃度區間系統靈敏，
而非純粹的結合強弱。報告 Km 時應同時給溫度、pH 與緩衝條件。

## 詳解 4：氰化物與「細胞窒息」

氰化物阻斷 Complex IV 後，電子無法交給氧，氧消耗驟降，
靜脈血氧飽和度反而偏高、皮膚呈櫻桃紅，但 ATP 合成停止。
腦與心肌耗能最高，最先受害。乳酸上升反映無氧糖酵解代償。
這說明 SpO₂ 正常不保證細胞有能量——量測要分清氧輸送與氧利用。

## 詳解 5：糖酵解產率低但速率高

糖酵解每葡萄糖淨 2 ATP，遠少於氧化磷酸化約 30，
但它快、不需氧、且提供生物合成前驅物。
快速分裂細胞即使有氧也偏好糖酵解（Warburg 效應），
以碳流換取核苷酸、胺基酸原料。缺氧組織則別無選擇，
但乳酸累積與 NAD⁺ 再生限制其持續時間。

## 詳解 6：靜息電位位置的訊息

−70 mV 距 EK −91 mV 只有 21 mV，距 ENa +60 mV 卻有 130 mV，
表示靜息通透性以 K⁺ 為主、Na⁺ 為輔，約 20–40 倍差距。
用 Goldman-Hodgkin-Katz 方程加權各離子通透性即可重現 −70 mV。
任何改變通透性比例的藥物或病變，都會移動靜息電位與興奮性。

## 詳解 7：不應期、方向與頻率上限

動作電位後方膜處絕對不應期，Na⁺ 通道失活未恢復，
訊號只能向前方未興奮區傳播，保證單向。
絕對不應期約 1 ms，理論最高頻率約 1000 Hz，
實際神經多在數百 Hz 以下。心肌不應期長達約 250 ms，
防止強直收縮，保證舒張充盈——同一機制、不同工程需求。

## 詳解 8：地高辛與鈉鉀泵抑制

抑制 Na⁺/K⁺-ATPase 使胞內 Na⁺ 上升，Na⁺/Ca²⁺ 交換器
排 Ca²⁺ 能力下降，胞內 Ca²⁺ 增加，心肌收縮力增強。
代價是治療窗窄：過量引起心律不整、噁心、視覺異常，
低血鉀更增加地高辛結合與毒性。這是「抑制維持梯度的泵」
換取「鈣訊號放大」的典型權衡。

## 詳解 9：HPT 軸慢、血糖快的原因

血糖擾動以分鐘計（進食、運動），需胰島素與升糖素快速拮抗，
且直接作用於肝、肌肉、脂肪。甲狀腺激素調節基礎代謝與基因轉錄，
效應以小時到天計，三層級聯提供放大與多點回饋，
避免代謝率劇烈震盪。時間尺度匹配擾動速度，是控制系統設計通則。

## 詳解 10：糖尿病患者運動的整合情境

運動時肌肉耗 ATP 上升，AMP 活化 PFK-1 加速糖酵解，
CO₂ 與乳酸產量增，碳酸氫鹽緩衝加呼吸代償維持 pH。
肌膜動作電位頻率上升，Na⁺/K⁺-ATPase 加速恢復梯度、耗能增加。
交感興奮與腎上腺素促肝醣分解升血糖，胰島素分泌受抑制；
若外源胰島素過多，負回饋被藥物繞過，可能低血糖。
五週概念在此同時運作：化學、酶、能量、膜、回饋缺一不可。

## 自我評估 Self-Assessment

| 分數 | 等級 | 解讀與下一步 |
|---|---|---|
| 90–100 | A | Phase 1 整合優秀，可進 Phase 2 並挑戰深度問題口述 |
| 80–89 | B | 理解良好，針對猶豫題重讀對應 Deep Dive |
| 70–79 | C | 尚可，先補弱週次再進 Phase 2 |
| 60–69 | D | 需大幅複習，重做錯題並寫出每題機制 |
| <60 | F | 基礎缺口大，建議重修 Phase 1 五週筆記 |

複習資源：Campbell Biology Ch 2–5、9、40–45；Lehninger Biochemistry Ch 1；
Alberts Molecular Biology of the Cell Ch 3、10–12；Guyton and Hall Ch 1、4。

下一步：≥80 分可進入 Phase 2；70–79 分先聚焦弱點；
<70 分回顧對應週次筆記與閱讀後重測。記住，測驗的價值不在分數，
而在定位「哪一條因果鏈斷了」。恭喜完成第一階段！
