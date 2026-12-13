# Week 5 Self-Quiz — Homeostasis & Excitable Tissues（恆定性與興奮性組織）

> BMED2302 Week 5 · HKU BME Bootcamp · Phase 1 Life Sciences
> 本文件保留原測驗的全部題目與答案（10 MCQ + 5 Short Answer，滿分 100 分），
> 並在其上加建心智模型、根本分歧、深度問題、Deep Dive 與逐題詳解，
> 使它同時是一份可自學、可自評、可對照工程控制思維的完整教材。

## Quiz Instructions 測驗說明

- **Time 時間**：60–90 minutes（unlimited，不限時；建議先計時做一次，再看詳解）
- **Questions 題目**：10 MCQ（Part A，60 分）+ 5 Short Answer（Part B，40 分）
- **Total 總分**：100 points
- **作答建議**：Part A 每題先寫下「為何其他選項錯」，而不只是選出正確項；
  Part B 必須寫出數字、單位與機制鏈，空泛的「負回饋維持穩定」只值一半分。
- **工程視角**：本週每一條生理迴路都可以翻譯成 sensor–controller–effector
  （感測器–控制器–效應器）語言；能完成這種翻譯，才算真正理解恆定性。

## 本週地圖：恆定性不是「不變」，而是「被主動守住」

Claude Bernard 1878 提出 milieu intérieur（內環境）的概念：細胞並不直接
面對外界的風浪，而是活在一個被身體精心維護的「內在海洋」之中——
血漿與組織液的溫度、pH、滲透壓、葡萄糖與離子濃度都被守在窄範圍內。
Walter Cannon 1932 在《The Wisdom of the Body》中把這套主動維護命名為
homeostasis（恆定性），並強調它不是靜止平衡（equilibrium），而是
動態穩態（steady state）：變量時刻在波動、時刻被糾正，能量持續被消耗。
把體溫守在約 37 °C、把空腹血糖守在約 4.4–5.5 mmol/L（80–100 mg/dL）、
把血漿 pH 守在 7.35–7.45、把細胞外液 Na⁺ 守在約 140 mmol/L，
背後都是同一套控制論架構。這正是生物醫學工程（BME）最核心的語言：
人工胰臟、呼吸機、體外循環、植入式起搏器，本質上都是在體外或體內
重建一條被疾病破壞的回饋迴路。

本週另一半主題是 excitable tissues（興奮性組織）——神經與心肌如何用
離子梯度「儲電」、用電壓門控通道「放電」。Alan Hodgkin 1952 與
Andrew Huxley 1952 以魷魚巨軸突的電壓鉗實驗，把動作電位寫成一組
可計算的微分方程，奠定了計算神經科學與心臟電生理建模的基礎；
David Goldman 1943 的恆定場方程則告訴我們，靜息膜電位如何由
多種離子的相對通透性加權決定。恆定性與興奮性看似兩件事，
其實是同一件事的兩面：離子梯度本身就是 Na⁺/K⁺-ATPase 持續耗能
守住的恆定狀態，而動作電位是這個梯度被短暫、受控地「花掉」的過程。

## 中英對照術語表 Terminology

| 中文 | English | 一句話定義 |
|------|---------|-----------|
| 恆定性 | homeostasis | 主動把內環境變量守在窄範圍內的動態穩態 |
| 內環境 | milieu intérieur / internal environment | 細胞直接面對的組織液與血漿環境 |
| 負回饋 | negative feedback | 反應對抗初始刺激，使變量回到設定點 |
| 正回饋 | positive feedback | 反應放大初始刺激，走向一個終點事件 |
| 設定點 | setpoint | 控制器要守住的目標值，如 37 °C |
| 感測器 | sensor / receptor | 偵測變量偏差的結構，如溫度感受器 |
| 效應器 | effector | 執行糾正動作的肌肉或腺體 |
| 靜息膜電位 | resting membrane potential | 靜息時膜內相對膜外的電位，約 −70 mV |
| 平衡電位 | equilibrium potential | 單一離子淨通量為零時的膜電位 |
| 動作電位 | action potential | 膜電位快速、自我再生的去極化波 |
| 去極化 | depolarization | 膜電位向正方向移動 |
| 復極化 | repolarization | 膜電位回到靜息負值 |
| 不應期 | refractory period | 動作電位後不能或難以再興奮的時段 |
| 平台期 | plateau phase | 心肌動作電位 Phase 2，約 200 ms |
| 胰島素 | insulin | 促進葡萄糖攝取、抑制肝糖輸出的激素 |
| 升糖素 | glucagon | 促進肝糖分解與糖異生的激素 |
| 胰島素阻抗 | insulin resistance | 周邊組織對胰島素反應下降 |
| 下丘腦 | hypothalamus | 體溫、口渴、內分泌的整合中樞 |
| 腎上腺髓質 | adrenal medulla | 分泌腎上腺素與去甲腎上腺素 |
| 連續血糖監測 | continuous glucose monitor, CGM | 每數分鐘量測組織液葡萄糖的感測器 |
| 模型預測控制 | model predictive control, MPC | 用模型預測未來並優化控制輸入的算法 |

## 5 個核心心智模型

### 模型 1：負回饋迴路是身體的預設架構（Cannon 1932）

- **學者與年份**：Walter Cannon 1932，承 Bernard 1878 的內環境概念。
- **機制 mechanism**：sensor 偵測偏差 → 傳入路徑 → integrating centre
  （整合中樞，多在下丘腦或腦幹）比較設定點 → 傳出路徑 → effector
  執行與偏差反方向的糾正 → 變量回到範圍，刺激消失，迴路自動關閉。
- **具體數字**：核心體溫約 37.0 °C，日常波動通常不超過 ±0.5 °C；
  血漿 pH 7.35–7.45（對應 [H⁺] 約 35–45 nmol/L）；空腹血糖
  4.4–5.5 mmol/L。這些窄範圍不是巧合，而是高增益負回饋的結果。
- **BME 應用**：人工胰臟（CGM + 控制算法 + 胰島素泵）、新生兒保溫箱、
  呼吸機的血氧閉環控制，全部是把這條迴路搬到機器上。
- **記憶鉤子**：負回饋的關鍵詞是「對抗」與「自限」——糾正成功，
  糾正的理由就消失。

### 模型 2：膜電位是離子通透性的加權平均（Goldman 1943）

- **學者與年份**：David Goldman 1943 提出恆定場方程；
  Walther Nernst 1888 給出單一離子的平衡電位。
- **機制 mechanism**：每種離子都想把膜電位拉向自己的平衡電位
  （E_K ≈ −90 mV，E_Na ≈ +60 mV，E_Cl ≈ −65 mV），
  誰的通透性（permeability）大，誰的話語權就大。靜息時
  P_K : P_Na : P_Cl 約為 1 : 0.04 : 0.45，所以靜息電位約 −70 mV，
  靠近 E_K 但被 Na⁺ 的小量內漏拉正約 20 mV。
- **具體數字**：[K⁺] 內 150 / 外 5 mmol/L；[Na⁺] 內 15 / 外 150 mmol/L；
  [Cl⁻] 內 10 / 外 120 mmol/L。代入 Goldman 方程得約 −69 mV（見詳解 2）。
- **BME 應用**：細胞外 K⁺ 升高（高鉀血症）會把靜息電位去極化，
  心電圖出現高尖 T 波、QRS 增寬；這是急症監測與透析處方背後的電生理。
- **記憶鉤子**：膜電位不是「電池電壓」，而是一場通透性投票的結果。

### 模型 3：動作電位是通透性的受控翻轉（Hodgkin 1952；Huxley 1952）

- **學者與年份**：Alan Hodgkin 1952 與 Andrew Huxley 1952，
  電壓鉗（voltage clamp）與魷魚巨軸突。
- **機制 mechanism**：去極化至閾值（約 −55 mV）→ 電壓門控 Na⁺ 通道
  快速開啟（activation）→ Na⁺ 內流使膜電位衝向 +30 至 +40 mV →
  Na⁺ 通道失活（inactivation）＋ 延遲整流 K⁺ 通道開啟 →
  K⁺ 外流復極化 → K⁺ 通道關閉緩慢造成短暫過極化（hyperpolarization）。
- **具體數字**：神經動作電位全程約 1–2 ms，上升速率可達
  100–1000 V/s；絕對不應期約 1 ms，理論最高發放頻率約 500–1000 Hz，
  實際多在 100–300 Hz 以下。
- **BME 應用**：局部麻醉藥（如 lidocaine）阻斷 Na⁺ 通道；
  抗癲癇藥、抗心律不整藥的分類（Vaughan-Williams）本質上是
  「你打算干預哪一個通道的哪一個狀態」。
- **記憶鉤子**：Na⁺ 負責「點火」，K⁺ 負責「熄火」，
  而失活門負責「不准連發」。

### 模型 4：心肌平台期用 Ca²⁺ 買時間，換取不強直（Reuter 1967）

- **學者與年份**：Harald Reuter 1967 系統描述心肌慢內向 Ca²⁺ 電流；
  Denis Noble 1962 建立第一個心臟動作電位計算模型。
- **機制 mechanism**：心室肌動作電位 Phase 0 快速去極化後，
  L 型 Ca²⁺ 通道開啟、K⁺ 外流暫時被平衡，形成約 200 ms 的
  Phase 2 平台期；Ca²⁺ 內流同時觸發肌漿網 Ca²⁺ 釋放
  （calcium-induced calcium release），把電信號翻譯成收縮。
- **具體數字**：心室肌動作電位時程（APD）約 250–300 ms，
  絕對不應期約 200 ms；骨骼肌只有約 2–5 ms。
  心率 75 次/分時心動周期 800 ms，平台期確保舒張充盈不被打斷。
- **BME 應用**：起搏器感知與起搏時序、除顫能量設計、
  QT 間期延長藥物篩選，都建立在 APD 與不應期的量化之上。
- **記憶鉤子**：心臟寧可慢而完整，也不能快而強直——
  強直的心臟等於停跳的心臟。

### 模型 5：血糖調控是雙激素推拉系統（Banting 1922；Unger 1970）

- **學者與年份**：Frederick Banting 1922 參與發現並臨床應用胰島素；
  Roger Unger 1970 系統闡述胰島素–升糖素雙激素調控。
- **機制 mechanism**：血糖上升 → β 細胞分泌胰島素 → GLUT4 轉位至
  肌肉與脂肪細胞膜、肝糖合成增加、肝糖輸出被抑制 → 血糖下降。
  血糖下降 → α 細胞分泌升糖素 → 肝糖分解與糖異生 → 血糖回升。
  兩條方向相反的迴路共用同一變量，形成推拉（push-pull）架構。
- **具體數字**：餐後血糖峰值通常 < 7.8 mmol/L（140 mg/dL）；
  胰島素半衰期約 4–6 分鐘，升糖素約 3–6 分鐘，
  短半衰期使系統能快速轉向，也使人工胰臟的控制延遲成為核心難題。
- **BME 應用**：閉環人工胰臟、雙激素（胰島素＋升糖素）泵、
  移植胰島與幹細胞 β 細胞替代療法。
- **記憶鉤子**：胰島素是唯一顯著降血糖的激素，
  升糖的激素卻有一整隊——身體對低血糖的恐懼遠大於高血糖，
  因為腦幾乎只能燒葡萄糖。

```mermaid
flowchart LR
    A[擾動 Disturbance] --> B[感測器 Sensor]
    B --> C[整合中樞 Comparator]
    D[設定點 Setpoint] --> C
    C --> E[效應器 Effector]
    E --> F[受控變量 Variable]
    F --> B
```

上圖是所有負回饋迴路的骨架：體溫、血糖、血壓、血鈣都只是
把方框換上不同的器官名稱。考試時若能把任何一條迴路填進這張圖，
該題的結構分已經拿到大半。

## 3 個根本分歧

### 分歧 1：恆定性是「守住設定點」，還是「預測式調節（allostasis）」？

- **甲方（經典恆定論）**：Cannon 1932 的框架主張每個變量有固定設定點，
  偏差出現後才糾正（reactive）。最強論據：體溫、pH、血鈣的窄範圍
  與快速糾正反應，確實像一個比例控制器在工作。
- **乙方（allostasis 論）**：Sterling 1988 提出 allostasis（異穩態）：
  腦會預測需求、提前調整設定點——運動前心率與血壓先升、
  晝夜節律讓體溫在清晨自動上調、發燒是設定點被主動調高而非失控。
  最強論據：若只是被動糾正，身體不可能在血糖下降之前就分泌胰島素
  （頭期胰島素分泌），也不可能在起床前預先升高皮質醇。
- **含意 implication**：對 BME 而言，純反應式控制器（血糖高了才給胰島素）
  永遠慢一步；現代人工胰臟加入餐食預告與模型預測控制，
  正是把 allostasis 的「預測」寫進算法。

### 分歧 2：2 型糖尿病的主因是胰島素阻抗，還是 β 細胞衰竭？

- **甲方（阻抗優先）**：肌肉、肝臟、脂肪對胰島素反應下降在先，
  β 細胞代償性高分泌多年，最終不堪負荷。最強論據：肥胖與
  內臟脂肪增加可預測發病，減重與運動能顯著改善敏感性，
  甚至使早期 2 型糖尿病緩解。
- **乙方（β 細胞優先）**：只有 β 細胞功能不足以代償的人才會真正發病；
  許多嚴重胰島素阻抗者終身不糖尿病。最強論據：全基因組研究發現
  多數 2 型糖尿病風險基因作用於 β 細胞而非周邊組織；
  診斷時 β 細胞功能常已剩約一半。
- **含意 implication**：治療策略分岔——增敏劑與減重（治阻抗）
  對比保護 β 細胞、早期胰島素或 GLP-1 受體激動劑（治衰竭）。
  現代共識是兩者並存且互相加速，但「先治哪個」仍影響
  藥物開發與人工胰臟的適用人群定義。

### 分歧 3：心臟電活動應以離子通道模型還是以組織層級波動理解？

- **甲方（還原論建模）**：Hodgkin 1952 式方程逐通道建模，
  Noble 1962 起的心肌細胞模型已包含數十種電流。
  最強論據：單通道藥物效應、基因突變（如長 QT 綜合症的
  KCNQ1、SCN5A）都能在細胞模型中定量預測。
- **乙方（組織湧現論）**：心律不整（如心房顫動、折返性心動過速）
  是波在組織中傳播、碰撞、碎裂的湧現現象，單細胞模型無法預測
  折返環路能否維持。最強論據：除顫與消融治療的靶點是組織尺度的
  波前與基質，而非某一種通道。
- **含意 implication**：BME 需要雙尺度工具——細胞模型篩藥、
  全心三維模型（digital twin，數位孿生）規劃消融；
  只用一邊都會在臨床轉化時翻車。

## Part A: Multiple Choice Questions（60 分，每題 6 分）

### Question 1（6 points）
Which of the following best describes the concept of homeostasis?

A. The body's cells maintain exactly the same internal environment regardless of external changes
B. The body actively maintains physiological variables within a narrow, specific range
C. All physiological variables are held at constant values at all times
D. Homeostasis only applies to temperature regulation

**Answer 答案：B**。Cannon 1932 的定義強調「主動」與「範圍」：
變量在波動中被守住，而非凍結不變。A 與 C 把動態穩態誤解為靜止；
D 把適用範圍縮小到體溫，忽略血糖、pH、血壓、血鈣等同等重要的迴路。

### Question 2（6 points）
During an action potential, the rapid depolarization phase is primarily caused by:

A. K⁺ efflux
B. Na⁺ influx
C. Ca²⁺ release
D. Cl⁻ influx

**Answer 答案：B**。電壓門控 Na⁺ 通道開啟後，Na⁺ 沿電化學梯度內流，
把膜電位由約 −55 mV 閾值推向 +30 mV 以上（Hodgkin 1952）。
K⁺ 外流負責復極化；Ca²⁺ 釋放是骨骼肌收縮的下游事件；
Cl⁻ 內流通常使膜電位更負，屬抑制性。

### Question 3（6 points）
Which phase of the cardiac action potential is responsible for the long refractory period?

A. Phase 0 (rapid depolarization)
B. Phase 1 (early repolarization)
C. Phase 2 (plateau)
D. Phase 3 (repolarization)

**Answer 答案：C**。Phase 2 平台期由 L 型 Ca²⁺ 內流與 K⁺ 外流大致平衡
維持約 200 ms，期間 Na⁺ 通道處於失活狀態，心肌不能被再次興奮，
從而防止強直收縮、保證舒張充盈。

### Question 4（6 points）
Which of the following correctly describes the absolute refractory period?

A. It is possible to generate another action potential if the stimulus is strong enough
B. No action potential can be generated regardless of stimulus strength
C. The Na⁺/K⁺ pump is temporarily inactivated
D. The membrane potential is more positive than at rest

**Answer 答案：B**。絕對不應期內電壓門控 Na⁺ 通道的失活門關閉，
任何強度刺激都無法重開；這保證動作電位單向傳導並限制最高頻率。
A 描述的是相對不應期；C 錯誤，Na⁺/K⁺-ATPase 全程運作；
D 在復極化後期不成立。

### Question 5（6 points）
In the blood glucose regulation system, insulin primarily acts to:

A. Stimulate glycogenolysis in the liver
B. Promote glucose uptake into muscle and adipose tissue
C. Inhibit insulin secretion from β cells
D. Stimulate gluconeogenesis

**Answer 答案：B**。胰島素促使 GLUT4 轉位至肌肉與脂肪細胞膜，
同時抑制肝糖分解與糖異生、促進肝糖合成。A 與 D 是升糖素的作用；
C 不是胰島素的主要生理功能。

### Question 6（6 points）
Which hormone is released from the adrenal medulla during the fight-or-flight response?

A. Cortisol
B. Aldosterone
C. Epinephrine (adrenaline)
D. Testosterone

**Answer 答案：C**。腎上腺髓質在交感神經興奮時釋放兒茶酚胺，
約 80% 為腎上腺素、20% 為去甲腎上腺素，提升心率、血壓與血糖。
皮質醇與醛固酮來自腎上腺皮質，時間尺度慢得多（分鐘至小時）。

### Question 7（6 points）
The hypothalamic-pituitary-thyroid (HPT) axis is an example of:

A. Positive feedback regulation
B. Negative feedback with hormone cascades
C. Direct neural control
D. Autocrine signaling

**Answer 答案：B**。TRH → TSH → T3/T4 的三級級聯放大信號，
而 T3/T4 反過來抑制下丘腦與垂體，形成長環負回饋；
級聯提供放大，負回饋提供精度，兩者缺一不可。

### Question 8（6 points）
In the Goldman equation, if the membrane becomes equally permeable to Na⁺ and K⁺, the membrane potential would be approximately:

A. −90 mV (K⁺ equilibrium potential)
B. 0 mV
C. +60 mV (Na⁺ equilibrium potential)
D. −70 mV (typical resting potential)

**Answer 答案：B**。當 P_Na = P_K 時，Goldman 方程分子約為
5 + 150 = 155，分母約為 150 + 15 = 165，比值接近 1，
膜電位約為 26.7 × ln(155/165) ≈ −1.7 mV，即約 0 mV。
這正是動作電位峰值不超過 E_Na、且在通透性翻轉瞬間穿越零點的原因。

### Question 9（6 points）
Which of the following is the correct sequence of events in an action potential?

A. Repolarization → Hyperpolarization → Resting potential → Depolarization
B. Depolarization → Repolarization → Hyperpolarization → Resting potential
C. Resting potential → Hyperpolarization → Depolarization → Repolarization
D. Depolarization → Hyperpolarization → Repolarization → Resting potential

**Answer 答案：B**。完整順序：靜息 → 去極化（Na⁺ 內流）→
復極化（K⁺ 外流）→ 過極化（K⁺ 通道關閉遲緩）→ 回到靜息。
D 把過極化放在復極化之前，物理上不可能。

### Question 10（6 points）
In Type 2 diabetes mellitus, the primary defect is:

A. Complete loss of β cells
B. Autoimmune destruction of insulin-producing cells
C. Insulin resistance combined with progressive β-cell dysfunction
D. Defective insulin receptors

**Answer 答案：C**。2 型糖尿病是胰島素阻抗與 β 細胞功能進行性衰退的
組合；A 與 B 描述 1 型糖尿病（自體免疫破壞 β 細胞）；
D 只是極罕見的單基因病因，不是主要機制。

```mermaid
sequenceDiagram
    participant S as 感測器
    participant C as 整合中樞
    participant E as 效應器
    S->>C: 報告偏差 error
    C->>E: 發出糾正指令
    E->>S: 變量回到範圍
    Note over S,E: 刺激消失 迴路關閉
```

## Part B: Short Answer Questions（40 分，每題 8 分）

### Short Answer 1（8 points）
Compare and contrast negative feedback and positive feedback mechanisms
in physiology. Provide one specific example of each and explain why
negative feedback is more common in biological systems.
（比較負回饋與正回饋，各舉一例，並解釋為何負回饋佔絕大多數。）

**Sample Answer 參考答案**：負回饋的反應對抗初始刺激——體溫低於
37 °C 時顫抖產熱、皮膚血管收縮，體溫回升後反應自動停止，
系統自限而穩定。正回饋的反應放大初始刺激——分娩時胎頭壓迫子宮頸，
催產素釋放加強宮縮，宮縮又加大壓迫，直到胎兒娩出這個終點事件
終止迴路。負回饋佔絕大多數（生理系統九成以上），因為生命需要的是
在擾動中保持變量可用；不受控的正回饋（如失血 → 血壓下降 →
心肌缺血 → 心輸出再下降的死亡螺旋）是致命的。
正回饋只被用在需要「一鼓作氣完成」的事件：分娩、凝血、動作電位上升支。

### Short Answer 2（8 points）
Using the Goldman-Hodgkin-Katz voltage equation, calculate the resting
membrane potential given: [K⁺]in = 150, [K⁺]out = 5, P_K = 1;
[Na⁺]in = 15, [Na⁺]out = 150, P_Na = 0.04;
[Cl⁻]in = 10, [Cl⁻]out = 120, P_Cl = 0.45（單位 mmol/L）;
temperature = 37 °C. Show your work.
（用 Goldman 方程計算靜息膜電位，寫出步驟。）

**Sample Answer 參考答案**：37 °C 時 RT/F = 26.7 mV。
分子 = 1×5 + 0.04×150 + 0.45×10 = 5 + 6 + 4.5 = 15.5；
分母 = 1×150 + 0.04×15 + 0.45×120 = 150 + 0.6 + 54 = 204.6；
V_m = 26.7 × ln(15.5/204.6) = 26.7 × (−2.58) ≈ −68.8 mV ≈ −69 mV。
注意 Cl⁻ 濃度在方程中內外互換，因為它是陰離子。
結果接近典型靜息電位 −70 mV，因為 P_K 佔主導（P_K/P_Na = 25）。

### Short Answer 3（8 points）
Explain the pathophysiology of Type 1 versus Type 2 diabetes mellitus,
including the role of β cells, insulin resistance, and metabolic effects.
（解釋 1 型與 2 型糖尿病的病理生理。）

**Sample Answer 參考答案**：1 型糖尿病是 T 細胞介導的自體免疫破壞
β 細胞，診斷時常已損失九成以上功能，屬胰島素絕對缺乏：
葡萄糖進不了細胞，身體轉而分解脂肪，產生酮體，
有糖尿病酮酸中毒（DKA）風險，患者體重下降。2 型糖尿病起於
胰島素阻抗，β 細胞先以高胰島素血症代償，數年後功能衰退，
屬相對缺乏：高血糖與高胰島素並存，酮症少見，
但高滲透壓高血糖狀態（HHS）與心血管併發症風險高。
一句話區分：1 型是「沒有鑰匙」，2 型是「鎖孔生鏽、鑰匙也逐漸不夠」。

### Short Answer 4（8 points）
Describe the sequence of events during the absolute and relative
refractory periods of an action potential, and explain their
physiological significance.
（描述絕對與相對不應期的事件順序與生理意義。）

**Sample Answer 參考答案**：絕對不應期（神經約 1 ms、心肌約 200 ms）
內 Na⁺ 通道處於失活態，任何刺激都不能再引發動作電位；
相對不應期（神經約 2–4 ms）內部分 Na⁺ 通道已復活，
但 K⁺ 通道仍開放、膜處於過極化，需要超閾值刺激才能再次興奮。
意義有四：保證單向傳導、限制最高發放頻率
（f_max ≈ 1/(絕對＋相對不應期)）、提供安全邊際、
以及在心臟防止強直收縮與折返性心律不整。

### Short Answer 5（8 points）
Design a negative feedback control system, using engineering principles,
to maintain blood glucose in an artificial pancreas. Include setpoint,
sensor, controller and effector.
（以工程原則設計人工胰臟的負回饋系統。）

**Sample Answer 參考答案**：設定點約 5.0–6.1 mmol/L（90–110 mg/dL）；
感測器為連續血糖監測（CGM），每 5 分鐘量測組織液葡萄糖
（注意組織液比血液滯後約 5–15 分鐘）；
控制器以 PID 或模型預測控制計算誤差與趨勢，輸出胰島素劑量；
效應器為胰島素泵，皮下輸注速效胰島素（起效約 10–20 分鐘，
峰值約 60–90 分鐘）。附加安全層：預測低血糖時自動暫停輸注
（low-glucose suspend）、餐食碳水預告、基礎率與餐前大劑量分開計算。
核心工程難題是總延遲（感測滯後＋胰島素起效）可達 30–60 分鐘，
控制器必須預測而不能只反應。

```mermaid
stateDiagram-v2
    [*] --> 靜息狀態
    靜息狀態 --> 去極化: 達閾值
    去極化 --> 復極化: Na通道失活
    復極化 --> 過極化: K通道遲關
    過極化 --> 靜息狀態: 泵恢復梯度
```

## 10 個深度問題

1. 若 Na⁺/K⁺-ATPase 被完全阻斷（如 ouabain 中毒），靜息電位會在
   什麼時間尺度上崩潰？為何不是立即歸零？
2. 為何動作電位峰值（約 +30 mV）永遠到不了 E_Na（約 +60 mV）？
   用通透性語言定量說明。
3. 細胞外 K⁺ 由 5 升至 8 mmol/L 時，靜息電位改變多少？
   為何高鉀血症既使細胞「更易興奮」又最終使它「不能興奮」？
4. 心肌平台期若被藥物縮短一半，心輸出與心律不整風險各如何變化？
5. 為何負回饋系統會振盪？以血糖或體溫迴路的延遲與增益說明，
   並指出人工胰臟如何避免振盪。
6. 發燒時體溫 39 °C 是恆定性「失敗」還是「設定點被改寫」？
   退燒藥與物理降溫的差別在哪？
7. 1 型糖尿病患者為何容易酮酸中毒，而 2 型患者多為高滲透壓狀態？
   用胰島素的「抗脂解」門檻解釋。
8. HPT 軸的三級級聯帶來放大，也帶來什麼代價？
   為何甲狀腺素的半衰期長達約 7 天反而是設計優點？
9. 交感神經與腎上腺髓質同時釋放去甲腎上腺素與腎上腺素，
   兩條通路在速度、持續時間與空間範圍上有何分工？
10. 若要設計一個不依賴 CGM 的「全植入」人工胰臟，
    感測、供能、生物相容性三方面各最大的工程障礙是什麼？

```mermaid
mindmap
  root((恆定性 Homeostasis))
    負回饋
      體溫
      血糖
      血壓
    正回饋
      分娩
      凝血
    興奮性
      靜息電位
      動作電位
      不應期
    內分泌軸
      HPT軸
      胰島素
      腎上腺素
```

## Deep Dive 1：Goldman 方程與 Nernst 方程的關係

Nernst 1888 的方程描述單一離子的平衡電位：當電場力恰好抵消
濃度梯度的擴散力，該離子淨通量為零。Goldman 1943 把多種離子
放在同一張膜上，假設電場在膜內均勻、離子獨立移動，
得到恆定場方程。當只有一種離子通透時，Goldman 方程退化為
Nernst 方程——這是檢查自己有沒有寫錯方程的好方法。
37 °C 時，十倍濃度差對應單價離子約 61.5 mV（2.303 × 26.7）。

$$E_{ion} = \frac{RT}{zF} \ln \frac{[ion]_{out}}{[ion]_{in}}$$

變量定義：E 為平衡電位（V）；R = 8.314 J/(mol·K)；
T 為絕對溫度（K）；z 為離子價數（Na⁺、K⁺ 為 +1，Cl⁻ 為 −1）；
F = 96485 C/mol。數值例：E_K = 61.5 × log10(5/150)
= 61.5 × (−1.477) ≈ −90.8 mV；E_Na = 61.5 × log10(150/15)
= +61.5 mV。真實案例：臨床上血鉀由 4.0 升至 6.5 mmol/L 的患者，
E_K 由約 −96 mV 移至約 −83 mV，靜息電位隨之去極化，
心電圖先見高尖 T 波，嚴重時 QRS 增寬甚至正弦波，
這是急診醫師看到心電圖就先補鈣、降鉀的電生理理由。

## Deep Dive 2：Hodgkin–Huxley 模型把細胞寫成電路

Hodgkin 1952 與 Huxley 1952 的革命性在於：他們把膜寫成電容
與離子電導並聯的電路，每種電流等於電導乘以驅動力。
Na⁺ 電導由三個激活門 m 與一個失活門 h 控制，
K⁺ 電導由四個激活門 n 控制，門的開閉服從一階動力學。
這套方程至今仍是神經與心臟計算模型的母本，
Noble 1962 的心肌模型正是它的直接後代。

$$C_m \frac{dV}{dt} = I_{stim} - g_{Na} m^3 h (V - E_{Na}) - g_K n^4 (V - E_K) - g_L (V - E_L)$$

變量定義：C_m 為膜電容（約 1 µF/cm²）；V 為膜電位；
I_stim 為外加刺激電流；g 為各離子最大電導；
m、h、n 為 0–1 之間的門變量；E 為各離子平衡電位。
數值例：魷魚巨軸突 g_Na 最大約 120 mS/cm²、g_K 約 36 mS/cm²，
比值約 3.3，解釋了上升支何以壓倒性地由 Na⁺ 主導。
真實案例：現代抗心律不整藥開發先在矽晶片模型（in silico）
中掃描數百種通道阻斷組合，再進入動物實驗，
FDA 支持的 CiPA 倡議正是建立在這類模型之上。

## Deep Dive 3：回饋增益、延遲與振盪——控制論看生理

負回饋不是自動穩定的：增益太高或延遲太長，糾正就會過頭，
系統在設定點兩側振盪。工程上用開環增益與相位裕度描述；
生理上，Cheyne–Stokes 呼吸（呼吸深度周期性 waxing-waning）
正是化學感受器迴路延遲過長（心衰時循環時間延長）的振盪實例。
人工胰臟面對同樣的數學：CGM 滯後加胰島素起效延遲，
若控制器增益過高，血糖會在高低之間來回擺盪，
低血糖比高血糖更危險，所以算法刻意保守。

$$e(t) = r(t) - y(t), \quad u(t) = K_p e(t) + K_i \int_0^t e(\tau) d\tau + K_d \frac{de}{dt}$$

變量定義：e 為誤差；r 為設定點；y 為量測值；u 為控制輸出
（胰島素輸注率）；K_p、K_i、K_d 為比例、積分、微分增益。
數值例：血糖 10 mmol/L、設定點 6 mmol/L，誤差 −4（需降糖），
若 K_p = 0.5 U/(mmol/L)，比例項輸出 2 U 的額外胰島素；
微分項看趨勢，血糖快速上升時提前加量、快速下降時提前收手。
真實案例：商用混合閉環系統（如 Tandem Control-IQ）每 5 分鐘
重算一次輸注率，臨床試驗顯示目標範圍內時間（3.9–10 mmol/L）
可由約 60% 提升至約 70% 以上。

## Deep Dive 4：心肌動作電位的五個相位與藥物靶點

心室肌動作電位分五相：Phase 0 Na⁺ 內流快速去極化至約 +30 mV；
Phase 1 早期復極化（I_to K⁺ 外流）形成切跡；
Phase 2 平台期 L 型 Ca²⁺ 內流對抗 K⁺ 外流，約 200 ms；
Phase 3 復極化（I_Kr、I_Ks K⁺ 外流佔上風）；
Phase 4 靜息期由 I_K1 維持約 −90 mV（心肌比神經更負）。
Vaughan-Williams 分類把抗心律不整藥按靶點分四類：
I 類阻 Na⁺ 通道、II 類 β 阻斷、III 類阻 K⁺ 通道延長 APD、
IV 類阻 Ca²⁺ 通道。理解相位，就能預測藥效與副作用。

$$APD_{90} \approx ERP + \text{safety margin}, \quad \lambda = CV \times ERP$$

變量定義：APD90 為復極化至 90% 的動作電位時程；
ERP 為有效不應期；λ 為波長（wavelength）；
CV 為傳導速度（心室肌約 0.5 m/s）。
數值例：ERP 約 250 ms 時 λ = 0.5 × 0.25 = 0.125 m = 12.5 cm，
折返環路周長必須大於 λ 才能維持；III 類藥延長 ERP 至 320 ms，
λ 增至 16 cm，小環路容不下波長，折返自行熄滅。
真實案例：胺碘酮（amiodarone）同時具備 I–IV 類作用，
是心房顫動與心室心律不整的常用藥，但半衰期長達數十天、
甲狀腺與肺毒性需監測——平台期藥理學的收益與代價寫在同一張處方上。

## Deep Dive 5：從胰島生理到人工胰臟的工程規格

β 細胞的葡萄糖感測鏈本身就是一台精密儀器：葡萄糖經 GLUT2 進入，
被葡萄糖激酶（glucokinase，K_m 約 8 mmol/L，恰在生理範圍）
磷酸化，ATP/ADP 比值上升關閉 K_ATP 通道，膜去極化開啟
電壓門控 Ca²⁺ 通道，Ca²⁺ 觸發胰島素顆粒胞吐。
磺脲類藥物直接關閉 K_ATP 通道，所以能在不看血糖的情況下
逼出胰島素——也因此會造成低血糖。人工胰臟要在體外複製
這條鏈的輸入輸出關係，卻面對感測滯後與皮下吸收延遲的雙重打擊。

$$\frac{dG}{dt} = -p_1 (G - G_b) - X G + \frac{R_a}{V}, \quad \frac{dX}{dt} = -p_2 X + p_3 (I - I_b)$$

變量定義：G 為血糖濃度；G_b 為基礎血糖；X 為胰島素作用
（remote insulin action）；R_a 為餐後葡萄糖出現率；
V 為分佈容積；I 為血漿胰島素；p_1、p_2、p_3 為個體化參數。
這是 Bergman 1979 最小模型（minimal model）的核心，
至今仍是人工胰臟算法的模型骨架。數值例：胰島素敏感性指數
S_I = p_3/p_2，健康人約 5 × 10⁻⁴ min⁻¹/(µU/mL) 量級，
胰島素阻抗者可低至其三分之一以下。
真實案例：1 型糖尿病患者使用混合閉環系統後，
夜間低血糖事件顯著減少——夜間無餐食擾動，
是控制器最能發揮的時段，也是全自動化最先攻克的場景。

```mermaid
graph TD
    A[血糖上升] --> B[beta細胞感測]
    B --> C[胰島素分泌]
    C --> D[GLUT4轉位]
    D --> E[肌肉攝取葡萄糖]
    E --> F[血糖下降]
    F --> B
    G[血糖下降] --> H[alpha細胞]
    H --> I[升糖素分泌]
    I --> J[肝糖分解]
    J --> A
```

```mermaid
classDiagram
    class Sensor {
        +measure()
    }
    class Controller {
        +computeError()
        +dose()
    }
    class Effector {
        +deliver()
    }
    Sensor --> Controller
    Controller --> Effector
```

## 詳解 1：Na⁺/K⁺-ATPase 被阻斷後，靜息電位如何崩潰

泵的工作是維持梯度，而非直接產生大部分靜息電位：
3 Na⁺ 出、2 K⁺ 入的淨外向電流只貢獻約 −5 至 −10 mV。
阻斷泵的即時效應只是這幾毫伏的去極化；真正的崩潰來自
離子沿漏通道緩慢重新分佈——細胞內 K⁺ 儲量大
（150 mmol/L × 細胞容積），漏失需要數分鐘至數小時，
視細胞表面積與容積比而定。神經軸突容積小、表面積大，
崩潰快；大肌肉細胞慢。計算直覺：膜電容約 1 µF/cm²，
把電位改變 70 mV 只需約 4.4 × 10⁻¹³ mol/cm² 的淨電荷移動，
相對細胞內離子總量微不足道——所以動作電位可以發放成千上萬次
而不耗盡梯度，泵只需在背景慢慢「充電」。
這也解釋了缺血時細胞先失去興奮性、後腫脹壞死的順序：
ATP 耗竭 → 泵停 → Na⁺ 與水內流 → 細胞毒性水腫。

## 詳解 2：為何峰值到不了 E_Na

峰值是通透性投票的瞬時結果：去極化途中 Na⁺ 通道已開始失活，
K⁺ 通道同時開啟，所以在峰值瞬間 P_Na : P_K 約為 20 : 1 而非無限大。
用 Goldman 方程估算（忽略 Cl⁻）：分子 = 1×5 + 20×150 = 3005；
分母 = 1×150 + 20×15 = 450；V = 26.7 × ln(3005/450)
= 26.7 × 1.90 ≈ +50.7 mV，這是上限估計；實際峰值約 +30 mV，
因為失活與 K⁺ 開啟比理想化假設更快。
若 P_Na 趨近無限，V 趨近 E_Na = +61.5 mV，
但生理上這個極限永遠達不到——這正是題目 8「等通透性約 0 mV」
的同一枚硬幣的另一面：膜電位永遠是加權平均，永遠被其他離子拖住。

## 詳解 3：高鉀血症的雙相效應

[K⁺]out 由 5 升至 8 mmol/L：E_K = 61.5 × log10(8/150)
= 61.5 × (−1.273) ≈ −78.3 mV，較原來 −90.8 mV 去極化約 12.5 mV；
靜息電位大致跟隨，約由 −70 mV 移至 −58 mV 附近，
更接近閾值 −55 mV，細胞起初更易興奮（感覺異常、肌肉抽搐）。
但持續去極化使 Na⁺ 通道的失活門長期關閉（steady-state inactivation），
可用通道數目銳減，上升支變慢、傳導變慢，最終完全不能興奮——
心臟表現為 QRS 增寬、心搏過緩乃至停搏。
這解釋了臨床悖論：輕度高鉀「興奮」，重度高鉀「麻痺」，
而治療先給鈣（提高閾值、穩定膜）爭取時間，再用胰島素加葡萄糖
把 K⁺ 驅回細胞內，最後靠透析或腸道結合劑真正排出。

## 詳解 4：平台期縮短一半的後果

平台期由約 200 ms 縮至 100 ms：APD 與不應期同步縮短，
波長 λ = CV × ERP 由約 12.5 cm 降至約 6–7 cm，
更小的折返環路也能維持，心房顫動與心室折返風險上升。
同時 Ca²⁺ 內流總量減少，肌漿網 Ca²⁺ 負荷下降，
收縮力減弱，每搏輸出量下降；但心率上限提高，
舒張充盈時間相對充裕。淨效應通常不利：
這正是短 QT 綜合症（K⁺ 通道功能增強突變）患者
猝死風險升高的機制，也是為何 III 類藥走的是「延長」而非「縮短」路線。
反過來說，平台期過度延長（長 QT）會誘發早期後去極化與
尖端扭轉型室速——APD 存在一個安全窗口，兩邊都是懸崖。

## 詳解 5：負回饋為何振盪，人工胰臟如何避免

振盪的配方是高增益加延遲：控制器看到大誤差便大力糾正，
但糾正效果要等延遲後才顯現；等效果出現時，誤差早已反號，
於是反向大力糾正，來回擺盪且幅度不減。
血糖迴路的延遲來自 CGM 組織液滯後（5–15 分鐘）加
皮下胰島素起效（10–20 分鐘）加作用峰值（60–90 分鐘），
總有效延遲可達一小時量級。人工胰臟的對策有三：
一是降低增益、接受較慢的糾正；二是用微分項與模型預測
提前收手（看到血糖快速下降就暫停輸注，不等它真的低）；
三是設定不對稱代價——低血糖的懲罰權重遠高於高血糖，
寧可血糖停在 8 mmol/L，也不要衝進 3 mmol/L。
生理系統同理：胰島素半衰期只有約 5 分鐘，
正是為了讓糾正能快速撤銷，減少振盪。

## 詳解 6：發燒是設定點改寫，不是恆定失敗

感染時巨噬細胞釋放 IL-1、IL-6、TNF 等致熱原，
促使下丘腦合成前列腺素 E2，把體溫設定點由 37 °C 調高至 39 °C。
此時身體「覺得冷」，主動顫抖、血管收縮把體溫推向新設定點——
恆定機制運作完美，只是目標被改寫。退燒藥（如 paracetamol）
抑制前列腺素合成，把設定點調回，身體隨即出汗散熱；
物理降溫（冰敷）不改設定點，身體會以顫抖對抗，
反而增加代謝負擔，所以只在設定點已回落或體溫危險過高時才有意義。
工程類比：發燒是控制器收到新的參考輸入（reference input），
不是感測器壞掉；修法是改參考，不是硬拽輸出。

## 詳解 7：酮酸中毒與高滲透壓狀態的分水嶺

胰島素的不同作用有不同劑量門檻：抑制脂肪分解所需的胰島素
濃度，低於促進葡萄糖攝取所需的濃度。1 型糖尿病胰島素近乎零，
連抗脂解門檻都守不住，脂肪酸大量湧入肝臟轉化為酮體，
血液 pH 跌破 7.3，形成 DKA。2 型糖尿病仍有基礎胰島素，
足以抑制酮體生成，卻不足以控制血糖，血糖可衝至
33 mmol/L（600 mg/dL）以上，滲透性利尿導致嚴重脫水，
形成 HHS，死亡率反而高於 DKA。治療邏輯隨之分岔：
DKA 的核心是補胰島素關閉酮體工廠，HHS 的核心是大量補液
恢復循環容積。記住門檻概念，就能預測各種「部分缺乏」狀態的表現。

## 詳解 8：HPT 級聯的放大與代價

三級級聯（TRH → TSH → T4/T3）每一級都放大：
微量的 TRH 驅動垂體釋放 TSH，再驅動甲狀腺釋放大量 T4。
代價是延遲與脆弱性——任何一級損壞都使全軸失效，
且診斷需要分辨病變在哪一級（原發性甲低 TSH 高、
中樞性甲低 TSH 低或正常）。T4 半衰期約 7 天看似遲鈍，
實為低通濾波器：它把每日分泌波動與短期壓力平滑掉，
使基礎代謝率保持穩定；周邊組織再按需把 T4 轉化為活性 T3，
等於在終端再加一層局部控制。工程上這叫「慢外環、快內環」，
與人工胰臟的基礎率（慢）加餐前大劑量（快）是同一種架構思想。

## 詳解 9：神經與激素兩條腎上腺素通路的分工

交感神經末梢釋放去甲腎上腺素，作用於突觸後受體，
起效在秒級、範圍精確（只影響被支配的器官）、
被再攝取迅速清除。腎上腺髓質把腎上腺素與去甲腎上腺素
倒入血液，起效稍慢（約 10–30 秒達全身），
但持續數分鐘、作用於所有帶受體的組織，包括沒有交感支配的
代謝組織（如肝臟糖原分解、脂肪分解）。
Cannon 1932 把這套雙通路稱為交感–腎上腺系統，
是 fight-or-flight 的物質基礎。分工原則與工程系統相同：
硬接線信號快而準，廣播信號慢而全；
身體兩者都要，因為逃跑既需要心臟立刻加速，
也需要肝臟持續供糖數分鐘。

## 詳解 10：全植入人工胰臟的三大障礙

感測方面：植入式葡萄糖感測器面臨異物反應與纖維包膜，
數週內靈敏度漂移，校準又需要參比血液量測；
酶電極的葡萄糖氧化酶會被消耗，光學感測則受組織散射干擾。
供能方面：泵與感測器需要長期電力，無線充電穿過皮膚
效率低且發熱，電池更換意味著再次手術。
生物相容性方面：胰島素在體溫下長期儲存會聚集失效，
導管出口易被纖維組織堵塞，任何植入物都有感染與
血栓風險。現行商用系統因此採取「體外泵＋皮下感測」的折衷，
把可更換性放在首位。全植入的突破口可能在
幹細胞 β 細胞封裝裝置——讓細胞自己做感測與分泌，
工程師只負責免疫隔離膜的材料科學。

## Answer Key Summary 答案總表

### Part A: Multiple Choice

1. B | 2. B | 3. C | 4. B | 5. B | 6. C | 7. B | 8. B | 9. B | 10. C

### Part B: Short Answer Rubric 評分準則

| Question | Key Points 關鍵得分點 | Max Points |
|----------|----------------------|------------|
| Q1 | 負/正回饋對比＋各一例＋為何負回饋佔多數 | 8 |
| Q2 | Goldman 方程代入、Cl⁻ 內外互換、結果約 −69 mV | 8 |
| Q3 | 1 型自體免疫絕對缺乏 vs 2 型阻抗加 β 細胞衰退 | 8 |
| Q4 | 絕對/相對不應期機制＋四項生理意義 | 8 |
| Q5 | 設定點、CGM、PID/MPC、胰島素泵＋延遲討論 | 8 |

## Self-Assessment 自我評估

| Score 分數 | Grade | Action 建議行動 |
|-------|-------|----------------|
| 90–100 | A | Excellent! 進入期中考複習，挑戰詳解 1–10 的推導 |
| 80–89 | B | Good! 找出失分題對應的心智模型重讀 |
| 70–79 | C | Satisfactory. 重讀 Deep Dive 1–3 後重做 Part B |
| 60–69 | D | Review needed. 先掌握術語表與五個心智模型 |
| <60 | F | Significant gaps. 回到講義重建負回饋與膜電位概念 |

## Additional Resources 延伸閱讀

- Khan Academy: Homeostasis 與膜電位單元（免費互動練習）
- Guyton & Hall, *Textbook of Medical Physiology*, 14th ed. —
  Chapters 1, 4, 19, 20, 47, 48, 78
- Cannon 1932, *The Wisdom of the Body* — 恆定性概念的源頭
- Hodgkin 1952 與 Huxley 1952 的原始論文 —
  值得親眼看一次電壓鉗數據如何變成方程
- Goldman 1943 — 恆定場方程的推導原文

---

*BMED2302 Week 5 Self-Quiz | HKU BME Bootcamp | 2026-07*
*恆定性教給工程師的第一課：穩定從來不是預設值，而是被持續製造出來的。*
