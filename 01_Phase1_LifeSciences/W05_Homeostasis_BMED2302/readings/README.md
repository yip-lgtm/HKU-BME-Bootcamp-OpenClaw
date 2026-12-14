# Week 5 Readings — Homeostasis & Excitable Tissues（穩態與可興奮組織）

> **課程 Course**：HKU BMED2302 Cell Biology for Engineers — Homeostasis and Physiological Integration（HKU SBME）
> **Course**: HKU BMED2302 Cell Biology for Engineers — Homeostasis and Physiological Integration (HKU SBME)
> **週次 Week**：01_Phase1_LifeSciences / W05_Homeostasis_BMED2302 / readings
> **Week**: 01_Phase1_LifeSciences / W05_Homeostasis_BMED2302 / readings
> **文件目的 Purpose**：annotated reading guide（註釋閱讀指南）。本文件保留原閱讀清單的全部正確事實，並把每一份閱讀材料連接到可計算、可設計、可臨床應用的生物醫學工程問題：負回饋控制、膜電位、動作電位、突觸與肌肉收縮、以及人工器官與閉環醫療器械的設計原則。
> **Purpose**: an annotated reading guide. This document preserves all the correct facts in the original reading list and connects each reading to computable, designable, and clinically applicable biomedical engineering problems: negative-feedback control, membrane potential, the action potential, synapses and muscle contraction, and the design principles of artificial organs and closed-loop medical devices.
> **評核對齊 Assessment**：BMED2302 Quiz 3（Week 6，穩態與動作電位生理學）；Midterm Exam（Week 7，涵蓋 Weeks 1–5）。
> **Assessment alignment**: BMED2302 Quiz 3 (Week 6, homeostasis and action-potential physiology); Midterm Exam (Week 7, covering Weeks 1–5).

## 如何使用本閱讀指南 How to Use This Guide

不要由第一頁順序讀到最後。工程師的讀法是先建立心智模型，再用方程驗證，最後用臨床案例檢查邊界條件。

Do not read sequentially from the first page to the last. The engineer's way of reading is to build a mental model first, then verify it with equations, and finally check the boundary conditions with clinical cases.

1. **先讀 Cannon 1932 與 Bernard 1878 的概念骨架**：什麼叫內環境（milieu intérieur）、什麼叫穩態（homeostasis），以及為什麼「穩定」不等於「靜止」。

   **First read the conceptual framework of Cannon 1932 and Bernard 1878**: what the internal environment (milieu intérieur) means, what homeostasis means, and why "stable" does not mean "still."
2. **再讀 Hodgkin 1952 的定量模型**：這是生物學第一次被完整寫成電路方程的經典，至今仍是神經工程、腦機介面與心臟電生理建模的起點。

   **Next read the quantitative model of Hodgkin 1952**: this is the classic in which biology was first written completely as circuit equations, and it remains the starting point for neural engineering, brain–computer interfaces, and cardiac electrophysiology modelling.
3. **用 Guyton 2020（Guyton & Hall, 14th ed.）補器官層次**：腎、心血管、呼吸如何把細胞層次的回饋放大成全身調控。

   **Use Guyton 2020 (Guyton & Hall, 14th ed.) to fill in the organ level**: how the kidney, cardiovascular system, and respiratory system amplify cell-level feedback into whole-body regulation.
4. **用 Campbell 2017（Campbell Biology, 11th ed.）與 Alberts 2014 補細胞訊號**：受體、第二信使、激素訊號如何改變離子通道的開閉機率。

   **Use Campbell 2017 (Campbell Biology, 11th ed.) and Alberts 2014 to fill in cell signalling**: how receptors, second messengers, and hormone signals change the probability that ion channels open or close.
5. **最後做本文件的 10 個深度問題**：能獨立完成詳解中的計算，才算真正理解，而不是背誦名詞。

   **Finally, work through the 10 deep questions in this document**: only when you can independently complete the calculations in the detailed solutions do you truly understand, rather than merely memorising terms.

### 學習目標 Learning Objectives（from HKU BMED2302）

By the end of Week 5, students should be able to:

1. Define homeostasis and explain its importance for life（定義穩態並解釋其對生命的重要性）

   Define homeostasis and explain why it is important for life.
2. Describe the components of negative feedback loops（描述負回饋迴路的組成）

   Describe the components that make up a negative feedback loop.
3. Explain the ionic basis of the action potential（解釋動作電位的離子基礎）

   Explain the ionic basis underlying the action potential.
4. Distinguish between absolute and relative refractory periods（區分絕對與相對不應期）

   Distinguish the absolute refractory period from the relative refractory period.
5. Understand the physiology of major excitable tissues (neurons, muscle)（理解神經元與肌肉等可興奮組織）

   Understand the physiology of the major excitable tissues, namely neurons and muscle.
6. Connect cellular mechanisms to organ-level physiology（把細胞機制連接到器官層次生理）

   Connect cellular mechanisms to physiology at the organ level.
7. Apply homeostasis principles to clinical scenarios（把穩態原則應用到臨床情境）

   Apply the principles of homeostasis to clinical scenarios.

### 預讀問題 Pre-Reading Questions（保留原題，答案見詳解）

1. What is the "set point" in a homeostatic system?（設定點是什麼？見詳解 1、詳解 2）

   What is the set point? See Detailed Solution 1 and Detailed Solution 2.
2. Why is negative feedback more common than positive feedback in biological systems?（為何負回饋較常見？見詳解 3）

   Why is negative feedback more common? See Detailed Solution 3.
3. What is the difference between graded and all-or-none responses?（分級反應與全或無反應有何分別？見詳解 5）

   How do graded responses and all-or-none responses differ? See Detailed Solution 5.

## 必讀與選讀清單 Annotated Reading List

### Primary Textbooks（主要教科書）

- **Campbell Biology, 11th ed.**（Reece et al., 2017）— Chapters 40–45（Animal Form and Function, Animal Hormones, The Endocrine System, The Nervous System, Sensory and Motor Mechanisms）。
  - 註釋：Ch.40 是穩態與回饋的入門地圖；Ch.41–42 講激素如何作慢速、長距離的控制訊號；Ch.43–44 講神經系統的快速電訊號。閱讀時把兩者對比：激素是「廣播」，神經是「專線」；前者延遲以分鐘至小時計，後者以毫秒計。這個時間尺度差異直接決定人工胰島素泵與神經刺激器完全不同的控制策略。

    Annotation: Ch. 40 is the introductory map of homeostasis and feedback; Ch. 41–42 discuss how hormones act as slow, long-distance control signals; Ch. 43–44 discuss the fast electrical signals of the nervous system. When reading, contrast the two: hormones are a "broadcast," whereas nerves are a "dedicated line"; the former have delays measured in minutes to hours, the latter in milliseconds. This difference in time scale directly determines the completely different control strategies of an artificial insulin pump and a neurostimulator.
- **Guyton & Hall, Textbook of Medical Physiology, 14th ed.**（2020）— Units IV–V（Neurophysiology, Cardiovascular Physiology）。
  - 註釋：Guyton 2020 的強項是器官整合與臨床數值，例如動脈壓約 100 mmHg 的長期調控主要靠腎臟的壓力利尿（pressure natriuresis），而非交感神經的即時反應。做 BME 設計時，這提醒我們：短期感測器再精準，也不能取代長期積分控制。

    Annotation: The strength of Guyton 2020 is organ integration and clinical values; for example, the long-term regulation of arterial pressure at about 100 mmHg depends mainly on renal pressure natriuresis, rather than on the immediate responses of the sympathetic nervous system. In BME design, this reminds us that however precise a short-term sensor may be, it cannot replace long-term integral control.
- **Alberts et al., Molecular Biology of the Cell, 6th ed.**（2014）— Chapters 15–16（Cell Communication, Integrated Genetic Networks）。
  - 註釋：Alberts 2014 把回饋寫成分子網絡：正回饋製造雙穩態（bistability），負回饋製造適應（adaptation）與振盪。讀的時候留意「延遲 + 高增益 = 振盪」這個在控制工程與細胞訊號中完全相同的結論。

    Annotation: Alberts 2014 writes feedback as molecular networks: positive feedback creates bistability, while negative feedback creates adaptation and oscillation. When reading, note the conclusion "delay + high gain = oscillation," which is exactly the same in control engineering and in cell signalling.

### HKU Course Materials（港大課程材料）

- **BMED2302** — Cell Biology for Engineers: Homeostasis and Physiological Integration (HKU SBME)
  - 註釋：本週是 Phase 1 由「細胞結構」轉向「系統整合」的轉折點。考試不只問定義，更會給數值情境：例如血鉀升高時靜息膜電位如何改變、血糖控制迴路增益不足時會出現什麼穩態誤差。

    Annotation: This week is the turning point in Phase 1 from "cell structure" to "systems integration." The examination does not only ask for definitions; it also gives numerical scenarios, such as how the resting membrane potential changes when blood potassium rises, and what steady-state error appears when the gain of the blood-glucose control loop is insufficient.

### Key Historical Papers（關鍵歷史文獻）

1. **Cannon 1932** — *The Wisdom of the Body*。穩態一詞的正式提出者。Cannon 1932 強調身體不是靠單一器官，而是靠多個協同機制把內環境維持在狹窄範圍，例如血糖約 70–110 mg/dL、核心體溫約 37 °C、血漿 pH 7.35–7.45。

   **Cannon 1932** — *The Wisdom of the Body*. The person who formally proposed the term homeostasis. Cannon 1932 emphasised that the body does not rely on a single organ, but on multiple coordinated mechanisms to keep the internal environment within a narrow range, for example blood glucose of about 70–110 mg/dL, core body temperature of about 37 °C, and plasma pH of 7.35–7.45.
2. **Hodgkin 1939** 與 Huxley — "Action potentials recorded from inside a nerve fibre", *Nature*。首次在神經纖維內部記錄到動作電位超越零電位（overshoot），推翻了當時「膜電位只是歸零」的看法。

   **Hodgkin 1939** and Huxley — "Action potentials recorded from inside a nerve fibre", *Nature*. They recorded for the first time, from inside a nerve fibre, an action potential overshooting zero potential, overturning the view at the time that the membrane potential merely returned to zero.
3. **Hodgkin 1952** 與 Huxley — "A quantitative description of membrane current and its application to conduction and excitation in nerve", *Journal of Physiology*, 117(4), 500–544。電壓鉗（voltage clamp）數據 + 非線性微分方程，預測動作電位的形狀與傳導速度，後來獲諾貝爾獎。這是計算神經科學的奠基之作。

   **Hodgkin 1952** and Huxley — "A quantitative description of membrane current and its application to conduction and excitation in nerve", *Journal of Physiology*, 117(4), 500–544. Voltage-clamp data plus nonlinear differential equations predicted the shape and conduction velocity of the action potential, and later won the Nobel Prize. This is a foundational work of computational neuroscience.
4. **Bernard 1878** — *Leçons sur les Phénomènes de la Vie*。Bernard 1878 提出內環境（milieu intérieur）概念：自由生活的條件，是內環境的恆定。沒有這個概念，就沒有後來的穩態、人工腎、體外循環與重症監護監測。

   **Bernard 1878** — *Leçons sur les Phénomènes de la Vie*. Bernard 1878 proposed the concept of the internal environment (milieu intérieur): the condition of free life is the constancy of the internal environment. Without this concept, there would be no later homeostasis, artificial kidney, extracorporeal circulation, or intensive-care monitoring.

### Supplementary Texts（補充讀物）

- **Kandel 2013** et al., *Principles of Neural Science*, 5th ed. — 神經科學的權威參考。特別值得讀離子通道、突觸傳遞與突觸可塑性章節；做神經介面設計時，電極記錄到的不是「思想」，而是大量神經元膜電流的總和。

  **Kandel 2013** et al., *Principles of Neural Science*, 5th ed. — an authoritative reference in neuroscience. The chapters on ion channels, synaptic transmission, and synaptic plasticity are especially worth reading; when designing a neural interface, what an electrode records is not "thought," but the sum of the membrane currents of large numbers of neurons.
- **Sherwood 2018** et al., *Human Physiology: From Cells to Systems* — 整合寫得清晰，適合作為 Guyton 2020 的對照讀本，尤其在內分泌與腎生理的圖解上。

  **Sherwood 2018** et al., *Human Physiology: From Cells to Systems* — clearly written in its integration, suitable as a companion volume to Guyton 2020, especially for its diagrams of endocrine and renal physiology.

### Online Resources（線上資源）

- Khan Academy: Homeostasis — https://www.khanacademy.org/science/health-and-medicine/human-anatomy-and-physiology
- Khan Academy: Neuron and nervous system — https://www.khanacademy.org/science/biology/human-biology/neuron-nervous-system
- MIT OpenCourseWare: Neurophysiology — https://ocw.mit.edu/courses/brain-and-cognitive-sciences/9-01-neuroscience-spring-2005/

使用建議：線上影片適合建立直覺，不適合代替計算。看完 Khan Academy 的動作電位影片後，立刻用本文件 Deep Dive 2 的 Nernst 方程親手算一次鉀離子平衡電位，否則考試時數字感會消失。

Advice on use: online videos are suitable for building intuition, not for replacing calculation. After watching the Khan Academy video on the action potential, immediately use the Nernst equation in Deep Dive 2 of this document to calculate the potassium equilibrium potential by hand once; otherwise your sense of the numbers will disappear in the examination.

## 中英對照術語表 Bilingual Terminology Table

| English | 中文 | 一句話定義 / 典型數值 |
|---|---|---|
| Homeostasis | 穩態 | 內環境變量被主動維持在狹窄範圍，如 pH 7.35–7.45 |
| Milieu intérieur | 內環境 | 細胞外液構成的內部環境，Bernard 1878 提出 |
| Set point | 設定點 | 控制系統的目標值，可被調節，如發燒時體溫設定點上升 |
| Negative feedback | 負回饋 | 輸出抑制自身產生，趨向穩定 |
| Positive feedback | 正回饋 | 輸出放大自身產生，趨向快速完成或失控 |
| Feedforward | 前饋 | 在擾動造成誤差前先行補償，如進食後胰島素預先分泌 |
| Sensor / receptor | 感測器 / 受體 | 測量受控變量，如頸動脈竇壓力感受器 |
| Effector | 效應器 | 執行修正的器官，如汗腺、血管平滑肌 |
| Resting membrane potential | 靜息膜電位 | 神經元約 −70 mV，骨骼肌約 −90 mV |
| Action potential | 動作電位 | 全或無的快速電位變化，峰值約 +30 至 +40 mV |
| Threshold | 閾值 | 觸發動作電位的膜電位，約 −55 mV |
| Refractory period | 不應期 | 動作電位後不能或難以再次激發的時期 |
| Equilibrium potential | 平衡電位 | 單一離子淨通量為零時的膜電位，Nernst 方程計算 |
| Voltage-gated channel | 電壓門控通道 | 開閉機率隨膜電位改變的離子通道 |
| Myelin sheath | 髓鞘 | 絕緣軸突，提高傳導速度至可達 100 m/s 以上 |
| Saltatory conduction | 跳躍式傳導 | 動作電位在 Ranvier 結之間跳躍傳播 |
| Synapse | 突觸 | 神經元之間或神經與肌肉之間的訊號傳遞接點 |
| Neurotransmitter | 神經遞質 | 如乙醯膽鹼、穀氨酸、GABA |
| Excitation–contraction coupling | 興奮–收縮耦聯 | 膜去極化觸發 Ca²⁺ 釋放與肌肉收縮 |
| Allostasis | 異穩態 | 透過改變設定點來適應預期需求，如運動前心率上升 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：內環境恆定模型 — Bernard 1878

- **學者與年份**：Bernard 1878，*Leçons sur les Phénomènes de la Vie*。

  **Scholar and year**: Bernard 1878, *Leçons sur les Phénomènes de la Vie*.
- **機制 Mechanism**：多細胞生物的細胞不直接面對外界，而是浸泡在細胞外液（extracellular fluid, ECF）中。只要 ECF 的溫度、pH、滲透壓、葡萄糖與離子濃度穩定，細胞即使在外界劇變時也能正常工作。血漿約佔體重的 5%，組織間液約 15%，兩者合稱 ECF 約佔體重 20%，以 70 kg 成人計約 14 L。

  **Mechanism**: The cells of a multicellular organism do not face the outside world directly, but are bathed in extracellular fluid (ECF). As long as the temperature, pH, osmotic pressure, glucose, and ion concentrations of the ECF are stable, cells can work normally even when the external world changes drastically. Plasma accounts for about 5% of body weight and interstitial fluid for about 15%; together they are called the ECF and account for about 20% of body weight, about 14 L for a 70 kg adult.
- **BME 應用**：所有體外支持系統本質上都是在人工維持內環境：血液透析維持鉀與尿素、體外膜氧合（ECMO）維持血氧與二氧化碳、細胞培養箱維持 37 °C 與 5% CO₂。設計規格表上的每一個參數，都對應 Bernard 1878 的一個內環境變量。

  **BME application**: All extracorporeal support systems are essentially artificially maintaining the internal environment: haemodialysis maintains potassium and urea, extracorporeal membrane oxygenation (ECMO) maintains blood oxygen and carbon dioxide, and a cell-culture incubator maintains 37 °C and 5% CO₂. Every parameter on a design specification sheet corresponds to one of the internal-environment variables of Bernard 1878.
- **具體數字**：血漿滲透壓約 285–295 mOsm/kg；偏離 ±10% 已足以令紅血球明顯腫脹或皺縮。血漿 Na⁺ 約 140 mmol/L，K⁺ 僅 4.5 mmol/L——這個 30 倍的濃度梯度正是後面所有膜電位的能量來源。

  **Specific numbers**: Plasma osmotic pressure is about 285–295 mOsm/kg; a deviation of ±10% is already enough to make red blood cells swell or shrink markedly. Plasma Na⁺ is about 140 mmol/L, while K⁺ is only 4.5 mmol/L — this 30-fold concentration gradient is precisely the energy source for all the membrane potentials that follow.

### 模型 2：負回饋控制模型 — Cannon 1932

- **學者與年份**：Cannon 1932，*The Wisdom of the Body*。

  **Scholar and year**: Cannon 1932, *The Wisdom of the Body*.
- **機制 Mechanism**：感測器測量受控變量，控制中心比較測量值與設定點，效應器產生與誤差方向相反的修正。誤差越小，修正越弱，系統在設定點附近達成動態平衡，而非絕對靜止。

  **Mechanism**: A sensor measures the controlled variable, a control centre compares the measured value with the set point, and an effector produces a correction in the direction opposite to the error. The smaller the error, the weaker the correction, and the system achieves a dynamic balance near the set point rather than absolute stillness.
- **BME 應用**：閉環胰島素泵（closed-loop insulin pump / artificial pancreas）就是 Cannon 1932 模型的工程實現：連續血糖監測（CGM）是感測器，控制演算法是控制中心，胰島素泵是效應器。起搏器、心臟除顫器、麻醉深度閉環控制同屬此類。

  **BME application**: A closed-loop insulin pump (artificial pancreas) is the engineering realisation of the Cannon 1932 model: continuous glucose monitoring (CGM) is the sensor, the control algorithm is the control centre, and the insulin pump is the effector. Pacemakers, cardiac defibrillators, and closed-loop control of anaesthetic depth belong to the same category.
- **具體數字**：健康人空腹血糖約 70–110 mg/dL（3.9–6.1 mmol/L）。若迴路增益不足，穩態誤差（steady-state error）會長期存在；增益過高加上感測延遲 10–15 分鐘（CGM 的組織間液延遲），則會造成血糖振盪甚至低血糖。

  **Specific numbers**: Fasting blood glucose in a healthy person is about 70–110 mg/dL (3.9–6.1 mmol/L). If the loop gain is insufficient, a steady-state error will persist for a long time; if the gain is too high and combined with a sensing delay of 10–15 minutes (the interstitial-fluid delay of CGM), it will cause blood-glucose oscillation and even hypoglycaemia.

### 模型 3：膜電位電路模型 — Hodgkin 1952

- **學者與年份**：Hodgkin 1952 與 Huxley，烏賊巨大軸突電壓鉗實驗。

  **Scholar and year**: Hodgkin 1952 and Huxley, voltage-clamp experiments on the squid giant axon.
- **機制 Mechanism**：細胞膜是一層脂質電容（約 1 µF/cm²），並聯著多條離子通道支路，每條支路是一個電導（conductance）串聯一個電池（該離子的平衡電位）。膜電位是這些電池按電導加權平均的結果。

  **Mechanism**: The cell membrane is a lipid capacitor (about 1 µF/cm²) in parallel with multiple ion-channel branches, each branch being a conductance in series with a battery (the equilibrium potential of that ion). The membrane potential is the result of these batteries weighted and averaged by conductance.
- **BME 應用**：心電圖（ECG）、腦電圖（EEG）、肌電圖（EMG）記錄的都是大量膜電流在體積導體中的總和；神經電極與深腦刺激（DBS）的劑量設計，本質上是計算要注入多少電荷才能把目標神經元膜電位推過閾值。

  **BME application**: The electrocardiogram (ECG), electroencephalogram (EEG), and electromyogram (EMG) all record the sum of large numbers of membrane currents in a volume conductor; the dose design of neural electrodes and deep brain stimulation (DBS) is essentially calculating how much charge must be injected to push the membrane potential of the target neuron past threshold.
- **具體數字**：神經元靜息電位約 −70 mV；Na⁺ 平衡電位約 +60 mV，K⁺ 平衡電位約 −90 mV。動作電位上升支中 Na⁺ 電導可在 0.5 ms 內增加約 100 倍，把膜電位拉向 +30 mV 左右。

  **Specific numbers**: The resting potential of a neuron is about −70 mV; the Na⁺ equilibrium potential is about +60 mV and the K⁺ equilibrium potential about −90 mV. During the upstroke of the action potential, Na⁺ conductance can increase about 100-fold within 0.5 ms, pulling the membrane potential to around +30 mV.

### 模型 4：全或無與不應期模型 — Adrian 1926

- **學者與年份**：Adrian 1926，單一神經纖維記錄，證明神經衝動是全或無的離散事件，強度以頻率編碼。

  **Scholar and year**: Adrian 1926, single-nerve-fibre recordings, proving that nerve impulses are all-or-none discrete events whose intensity is encoded by frequency.
- **機制 Mechanism**：刺激低於閾值不產生動作電位；一旦超過閾值，動作電位幅度固定，不隨刺激增強而變大。絕對不應期（約 1 ms）內 Na⁺ 通道失活，任何刺激都無效；相對不應期內需要更強刺激。

  **Mechanism**: A stimulus below threshold produces no action potential; once threshold is exceeded, the amplitude of the action potential is fixed and does not grow as the stimulus strengthens. During the absolute refractory period (about 1 ms), Na⁺ channels are inactivated and any stimulus is ineffective; during the relative refractory period, a stronger stimulus is needed.
- **BME 應用**：頻率編碼是感測器設計的靈感來源，也是限制：神經最大放電頻率約 500–1000 Hz。心臟的不應期更長（心室肌約 250 ms），這是保護心臟不發生強直收縮、保證舒張充盈的關鍵，也是抗心律不整藥物的作用靶點。

  **BME application**: Frequency encoding is both a source of inspiration for sensor design and a limitation: the maximum firing frequency of a nerve is about 500–1000 Hz. The refractory period of the heart is longer (about 250 ms in ventricular muscle); this is the key to protecting the heart from tetanic contraction and ensuring diastolic filling, and it is also a target of antiarrhythmic drugs.
- **具體數字**：骨骼肌動作電位持續約 2–5 ms，心室肌約 250–300 ms，相差近 100 倍。這個差異不是偶然，而是功能需求的直接結果。

  **Specific numbers**: A skeletal-muscle action potential lasts about 2–5 ms, whereas a ventricular-muscle one lasts about 250–300 ms, a difference of nearly 100-fold. This difference is not accidental, but the direct result of functional requirements.

### 模型 5：設定點可調與前饋模型 — Sterling 1988

- **學者與年份**：Sterling 1988 與 Eyer 提出 allostasis（異穩態）概念。

  **Scholar and year**: Sterling 1988 and Eyer proposed the concept of allostasis.
- **機制 Mechanism**：設定點不是固定常數。大腦會預測即將到來的需求，提前調整設定點與效應器輸出：運動開始前心率已上升，進食時胰島素在血糖升高前已開始分泌，發燒時體溫設定點被前列腺素上調至 39 °C，身體主動產熱追趕新設定點。

  **Mechanism**: The set point is not a fixed constant. The brain predicts forthcoming demands and adjusts the set point and effector output in advance: heart rate has already risen before exercise begins, insulin begins to be secreted during a meal before blood glucose rises, and in fever the body-temperature set point is raised by prostaglandins to 39 °C, so the body actively produces heat to chase the new set point.
- **BME 應用**：現代閉環系統正由純回饋走向回饋加前饋：人工胰臟加入進餐宣告（meal announcement）前饋，義肢控制加入意圖預測，ICU 預警系統用趨勢預測取代閾值警報。純回饋永遠慢擾動一步，前饋才能消除延遲。

  **BME application**: Modern closed-loop systems are moving from pure feedback to feedback plus feedforward: the artificial pancreas adds meal-announcement feedforward, prosthetic-limb control adds intention prediction, and ICU early-warning systems use trend prediction instead of threshold alarms. Pure feedback is always one step behind the disturbance; only feedforward can eliminate the delay.
- **具體數字**：劇烈運動時心輸出量可由靜息約 5 L/min 上升至 25 L/min，約 5 倍；若只靠負回饋等血壓下跌才反應，運動初期會先暈厥。前饋使血壓在運動中反而輕微上升。

  **Specific numbers**: During vigorous exercise, cardiac output can rise from about 5 L/min at rest to 25 L/min, about 5-fold; if one relied only on negative feedback and waited for blood pressure to fall before reacting, one would faint at the start of exercise. Feedforward instead makes blood pressure rise slightly during exercise.

```mermaid
mindmap
  root((Week 5 穩態))
    內環境 Bernard
      細胞外液
      滲透壓與 pH
    負回饋 Cannon
      感測器
      設定點
      效應器
    膜電位 Hodgkin
      離子電導
      平衡電位
      動作電位
    全或無 Adrian
      閾值
      不應期
      頻率編碼
    異穩態 Sterling
      設定點可調
      前饋預測
```

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：穩態是固定設定點，還是預測性異穩態？

- **甲方（經典穩態派）最強論證**：Cannon 1932 的模型可測量、可建模、可證偽。血糖、體溫、pH 的確圍繞相對固定的數值波動，用設定點加負回饋已能解釋絕大部分生理與臨床現象；引入「預測」容易變成無法量化的敘事。

  **Side A (the classical homeostasis school), strongest argument**: The Cannon 1932 model is measurable, modellable, and falsifiable. Blood glucose, body temperature, and pH do indeed fluctuate around relatively fixed values, and a set point plus negative feedback can already explain the great majority of physiological and clinical phenomena; introducing "prediction" easily becomes an unquantifiable narrative.
- **乙方（異穩態派）最強論證**：Sterling 1988 指出，固定設定點無法解釋發燒、運動前心率上升、晝夜節律與慢性壓力造成的代謝改變。身體調節的不是某個固定數值，而是依情境預測需求；長期異穩態負荷（allostatic load）更能解釋高血壓與代謝綜合症的累積損傷。

  **Side B (the allostasis school), strongest argument**: Sterling 1988 pointed out that a fixed set point cannot explain fever, the rise in heart rate before exercise, circadian rhythms, and the metabolic changes caused by chronic stress. What the body regulates is not some fixed value, but demand predicted according to context; long-term allostatic load better explains the accumulated damage of hypertension and metabolic syndrome.
- **意涵 Implication**：對 BME 而言，分歧直接影響控制器設計：純設定點控制器簡單、安全、易通過監管審批；預測型控制器性能更好，但驗證與失效模式分析困難得多。人工胰臟的演進正是從前者走向後者。

  **Implication**: For BME, the disagreement directly affects controller design: a pure set-point controller is simple, safe, and easy to get through regulatory approval; a predictive controller performs better, but verification and failure-mode analysis are much harder. The evolution of the artificial pancreas is precisely a move from the former to the latter.

### 分歧 2：動作電位是純離子電導現象，還是需要考慮機械與熱力學效應？

- **甲方（Hodgkin–Huxley 派）最強論證**：Hodgkin 1952 的方程以 Na⁺、K⁺ 電導與漏電流，已能定量預測動作電位形狀、閾值與傳導速度，數十年來在神經、心臟、肌肉模型中反覆驗證成功。奧卡姆剃刀站在這一邊。

  **Side A (the Hodgkin–Huxley school), strongest argument**: With Na⁺ and K⁺ conductances and leak current, the Hodgkin 1952 equations can already quantitatively predict the shape, threshold, and conduction velocity of the action potential, and have been repeatedly verified over decades in nerve, heart, and muscle models. Occam's razor stands on this side.
- **乙方（soliton / 熱力學派）最強論證**：動作電位伴隨可測量的熱釋放與再吸收、軸突直徑的微小變化；Heimburg 等人提出脂質膜的孤子（soliton）模型，認為機械波與電訊號是同一現象的兩面，純電路模型忽略了膜的相變物理。

  **Side B (the soliton / thermodynamics school), strongest argument**: The action potential is accompanied by measurable heat release and reabsorption and by small changes in axon diameter; Heimburg and others proposed a soliton model of the lipid membrane, holding that the mechanical wave and the electrical signal are two sides of the same phenomenon and that a pure circuit model ignores the phase-transition physics of the membrane.
- **意涵 Implication**：若乙方部分成立，麻醉機制、超聲神經調控（ultrasound neuromodulation）與機械刺激介面的設計基礎都要重估。目前主流工程實務仍用 Hodgkin 1952 框架，但設計新一代神經調控裝置時應保留機械效應的測量通道。

  **Implication**: If Side B is partly correct, the design foundations of anaesthetic mechanisms, ultrasound neuromodulation, and mechanical-stimulation interfaces all need reassessment. Mainstream engineering practice still uses the Hodgkin 1952 framework, but when designing next-generation neuromodulation devices one should retain measurement channels for mechanical effects.

### 分歧 3：慢性病是回饋失效，還是回饋在新環境下「正確」運作的結果？

- **甲方（失效派）最強論證**：第二型糖尿病是胰島素抵抗導致回饋增益下降；高血壓是腎臟壓力利尿曲線右移。治療就是修復或繞過失效環節：降糖藥、降壓藥、人工器官替代。

  **Side A (the failure school), strongest argument**: Type 2 diabetes is a fall in feedback gain caused by insulin resistance; hypertension is a rightward shift of the renal pressure-natriuresis curve. Treatment is repairing or bypassing the failed link: glucose-lowering drugs, blood-pressure-lowering drugs, and artificial-organ replacement.
- **乙方（適應派）最強論證**：在食物稀缺的演化環境中，儲存脂肪、保留鈉與水分是生存優勢；同一套回饋在食物過剩、活動量低的現代環境中，忠實執行舊指令，結果是肥胖與高血壓。系統沒有壞，是環境變了。

  **Side B (the adaptation school), strongest argument**: In the evolutionary environment of food scarcity, storing fat and retaining sodium and water were survival advantages; in the modern environment of excess food and low activity, the same feedback faithfully executes the old instructions, and the result is obesity and hypertension. The system is not broken; the environment has changed.
- **意涵 Implication**：甲方導向藥物與裝置替代，乙方導向環境與行為介入。BME 的機會在兩者之間：用可穿戴感測與閉環回饋改變使用者實際面對的「環境」，而不是只在末端補償。

  **Implication**: Side A leads to drug and device replacement, Side B to environmental and behavioural intervention. The opportunity for BME lies between the two: using wearable sensing and closed-loop feedback to change the "environment" the user actually faces, rather than only compensating at the end.

## 10 個深度問題 Ten Deep Questions

1. 為什麼穩態不等於平衡（equilibrium）？一個處於熱力學平衡的身體為什麼是死的？

   Why is homeostasis not the same as equilibrium? Why is a body in thermodynamic equilibrium dead?
2. 設定點（set point）到底存在於身體的哪個物理位置？如果找不到「設定點器官」，這個概念還成立嗎？

   Where exactly, physically in the body, is the set point located? If no "set-point organ" can be found, does the concept still hold?
3. 為什麼負回饋在生物系統中遠比正回饋常見？正回饋在什麼條件下反而是必需的？

   Why is negative feedback far more common than positive feedback in biological systems? Under what conditions is positive feedback instead essential?
4. 靜息膜電位為什麼是 −70 mV，而不是 K⁺ 的平衡電位 −90 mV，也不是 Na⁺ 的 +60 mV？

   Why is the resting membrane potential −70 mV, rather than the K⁺ equilibrium potential of −90 mV or the Na⁺ value of +60 mV?
5. 分級電位（graded potential）與動作電位（all-or-none）在資訊編碼上有什麼根本分別？為什麼神經系統兩者都需要？

   What is the fundamental difference between graded potentials and the all-or-none action potential in information encoding? Why does the nervous system need both?
6. 血鉀由 4.5 mmol/L 升至 7.0 mmol/L 時，靜息電位、興奮性與心臟風險如何連鎖變化？為什麼「去極化」先令人興奮、後令人麻痺？

   When blood potassium rises from 4.5 mmol/L to 7.0 mmol/L, how do resting potential, excitability, and cardiac risk change in a chain? Why does "depolarisation" first excite and then paralyse?
7. 有髓鞘軸突傳導速度可達無髓鞘的 50 倍以上，但直徑並未增加 50 倍。跳躍式傳導的物理本質是什麼？

   A myelinated axon can conduct more than 50 times faster than an unmyelinated one, yet its diameter has not increased 50-fold. What is the physical essence of saltatory conduction?
8. 絕對不應期如何同時決定最大放電頻率、傳導方向與心臟不發生強直收縮？三者是同一機制的三個後果嗎？

   How does the absolute refractory period simultaneously determine maximum firing frequency, direction of conduction, and the heart's freedom from tetanic contraction? Are the three consequences of the same mechanism?
9. 突觸傳遞為什麼要經過化學步驟（神經遞質），而不是全部用電突觸直連？化學突觸付出了什麼代價，又買到了什麼？

   Why must synaptic transmission go through a chemical step (neurotransmitters) rather than being connected entirely by electrical synapses? What price does the chemical synapse pay, and what does it buy?
10. 若要設計一個閉環人工器官（如人工胰臟），感測延遲、迴路增益與安全邊界三者如何互相制約？為什麼「增益越高控制越好」是危險的直覺？

   If one is to design a closed-loop artificial organ (such as an artificial pancreas), how do sensing delay, loop gain, and safety boundaries constrain one another? Why is "the higher the gain, the better the control" a dangerous intuition?

## Deep Dive 1 內環境與負回饋的控制論本質

Bernard 1878 的洞見用控制工程語言重述就是：細胞是被控對象（plant），ECF 是它的工作環境，器官系統是控制器與執行器。Cannon 1932 補上了迴路結構：感測器、整合中心、效應器。

Restated in the language of control engineering, the insight of Bernard 1878 is this: the cell is the plant, the ECF is its working environment, and the organ systems are the controllers and actuators. Cannon 1932 added the loop structure: sensor, integration centre, and effector.

關鍵區分是**穩態（homeostasis）與平衡（equilibrium）**。平衡是沒有淨通量的狀態，如一杯水與室溫相等；穩態是持續耗能維持的動態狀態，如體溫 37 °C 在 20 °C 房間中靠代謝產熱維持。身體停止耗能的那一刻，變量才真正走向平衡——那就是死亡。所以穩態的本質是「用能量對抗熵增」。

The key distinction is between **homeostasis and equilibrium**. Equilibrium is a state with no net flux, such as a glass of water at room temperature; homeostasis is a dynamic state maintained by continuous energy expenditure, such as a body temperature of 37 °C maintained by metabolic heat production in a 20 °C room. The moment the body stops expending energy, the variables truly move towards equilibrium — that is death. So the essence of homeostasis is "using energy to oppose the increase of entropy."

負回饋的定量描述：設受控變量為 $x$，設定點為 $r$，擾動為 $d$，迴路增益為 $G$，則穩態誤差近似為：

The quantitative description of negative feedback: let the controlled variable be $x$, the set point be $r$, the disturbance be $d$, and the loop gain be $G$; then the steady-state error is approximately:

$$ e_{ss} = r - x = \frac{d}{1 + G} $$

其中 $e_{ss}$ 是穩態誤差，$d$ 是擾動造成的開環偏移，$G$ 是無因次迴路增益。增益越大，誤差越小，但延遲存在時過大增益會振盪。

Here $e_{ss}$ is the steady-state error, $d$ is the open-loop offset caused by the disturbance, and $G$ is the dimensionless loop gain. The larger the gain, the smaller the error, but when delay is present an excessive gain will oscillate.

**數值例**：進食後若無胰島素反應，血糖可由 90 mg/dL 升至約 270 mg/dL，即擾動 $d = 180$ mg/dL。健康人餐後血糖峰值約 140 mg/dL，誤差約 50 mg/dL，反推有效增益 $G \approx 180/50 - 1 = 2.6$。第二型糖尿病患者增益下降，同一餐後峰值可達 220 mg/dL 以上，誤差 130 mg/dL，$G \approx 0.38$。這就是「胰島素抵抗」在控制論上的意義：不是感測器壞了，是迴路增益塌陷。

**Numerical example**: After eating, if there were no insulin response, blood glucose could rise from 90 mg/dL to about 270 mg/dL, i.e. a disturbance $d = 180$ mg/dL. The postprandial blood-glucose peak in a healthy person is about 140 mg/dL, an error of about 50 mg/dL, from which the effective gain is inferred as $G \approx 180/50 - 1 = 2.6$. In a patient with type 2 diabetes the gain falls, the peak after the same meal can reach above 220 mg/dL, the error is 130 mg/dL, and $G \approx 0.38$. This is the control-theoretic meaning of "insulin resistance": the sensor is not broken; the loop gain has collapsed.

**真實案例**：發燒不是體溫控制失效，而是設定點被上調。細菌內毒素刺激下視丘釋放前列腺素 E2，設定點由 37 °C 升至 39 °C，身體主動寒顫產熱、收縮皮膚血管追趕新設定點，所以發燒初期病人覺得冷。退燒藥（NSAIDs）抑制前列腺素合成，把設定點調回正常，身體才開始出汗散熱。用錯模型（以為是散熱失效）就會用錯治療（只做物理降溫而病人繼續寒顫產熱）。

**Real case**: Fever is not a failure of body-temperature control, but a raising of the set point. Bacterial endotoxin stimulates the hypothalamus to release prostaglandin E2, the set point rises from 37 °C to 39 °C, and the body actively shivers to produce heat and constricts skin blood vessels to chase the new set point, so in the early stage of fever the patient feels cold. Antipyretic drugs (NSAIDs) inhibit prostaglandin synthesis and return the set point to normal, and only then does the body begin to sweat and dissipate heat. Using the wrong model (thinking it is a failure of heat dissipation) leads to the wrong treatment (physical cooling alone while the patient continues to shiver and produce heat).

```mermaid
flowchart LR
  A[擾動 Disturbance] --> B[受控變量 Controlled variable]
  B --> C[感測器 Sensor]
  C --> D[比較器 Comparator]
  R[設定點 Set point] --> D
  D --> E[控制中心 Controller]
  E --> F[效應器 Effector]
  F --> B
```

## Deep Dive 2 靜息膜電位：Nernst 與 Goldman 方程

膜電位的能量來源是離子濃度梯度，由 Na⁺/K⁺-ATPase 維持：每消耗 1 個 ATP，泵出 3 個 Na⁺、泵入 2 個 K⁺。泵本身帶電（淨泵出 1 個正電荷），對靜息電位有約 −5 至 −10 mV 的直接貢獻，但主要貢獻來自離子沿梯度的被動擴散。

The energy source of the membrane potential is the ion concentration gradient, maintained by Na⁺/K⁺-ATPase: for each ATP consumed, it pumps out 3 Na⁺ and pumps in 2 K⁺. The pump itself is electrogenic (a net export of 1 positive charge) and contributes directly about −5 to −10 mV to the resting potential, but the main contribution comes from the passive diffusion of ions down their gradients.

單一離子的平衡電位由 Nernst 方程給出：

The equilibrium potential of a single ion is given by the Nernst equation:

$$ E_{ion} = \frac{RT}{zF} \ln \frac{[ion]_{out}}{[ion]_{in}} $$

其中 $R$ 是氣體常數，$T$ 是絕對溫度，$z$ 是離子價數，$F$ 是法拉第常數。在體溫 37 °C（310 K）下，對一價陽離子可簡化為 $E = 61.5 \log_{10}([out]/[in])$ mV。

Here $R$ is the gas constant, $T$ is the absolute temperature, $z$ is the valence of the ion, and $F$ is the Faraday constant. At body temperature, 37 °C (310 K), for a monovalent cation this simplifies to $E = 61.5 \log_{10}([out]/[in])$ mV.

**數值例**：K⁺ 胞外 4.5 mmol/L、胞內 140 mmol/L，$E_K = 61.5 \times \log_{10}(4.5/140) = 61.5 \times (-1.49) \approx -92$ mV。Na⁺ 胞外 145 mmol/L、胞內 15 mmol/L，$E_{Na} = 61.5 \times \log_{10}(145/15) = 61.5 \times 0.985 \approx +61$ mV。

**Numerical example**: For K⁺, 4.5 mmol/L outside the cell and 140 mmol/L inside, $E_K = 61.5 \times \log_{10}(4.5/140) = 61.5 \times (-1.49) \approx -92$ mV. For Na⁺, 145 mmol/L outside and 15 mmol/L inside, $E_{Na} = 61.5 \times \log_{10}(145/15) = 61.5 \times 0.985 \approx +61$ mV.

實際靜息電位是多種離子按通透性加權的結果，由 Goldman–Hodgkin–Katz 方程描述（Goldman 1943）：

The actual resting potential is the result of multiple ions weighted by permeability, described by the Goldman–Hodgkin–Katz equation (Goldman 1943):

$$ V_m = \frac{RT}{F} \ln \frac{P_K [K^+]_{out} + P_{Na} [Na^+]_{out} + P_{Cl} [Cl^-]_{in}}{P_K [K^+]_{in} + P_{Na} [Na^+]_{in} + P_{Cl} [Cl^-]_{out}} $$

其中 $P$ 是各離子的膜通透性。靜息時 $P_K : P_{Na} : P_{Cl} \approx 1 : 0.04 : 0.45$，K⁺ 通透性佔主導，所以 $V_m \approx -70$ mV，接近但不等於 $E_K$。動作電位上升支中 $P_{Na}$ 暴增約 100 倍，$V_m$ 被拉向 $E_{Na}$，峰值約 +30 至 +40 mV（未完全到達 +61 mV，因為 Na⁺ 通道很快失活、K⁺ 通道同時開啟）。

Here $P$ is the membrane permeability of each ion. At rest $P_K : P_{Na} : P_{Cl} \approx 1 : 0.04 : 0.45$, and K⁺ permeability dominates, so $V_m \approx -70$ mV, close to but not equal to $E_K$. During the upstroke of the action potential, $P_{Na}$ surges about 100-fold and $V_m$ is pulled towards $E_{Na}$, with a peak of about +30 to +40 mV (not fully reaching +61 mV, because Na⁺ channels inactivate quickly and K⁺ channels open at the same time).

**真實案例**：高血鉀（hyperkalemia）是腎衰竭的致命併發症。血鉀由 4.5 升至 7.0 mmol/L，$E_K$ 由 −92 mV 變為 $61.5 \times \log_{10}(7/140) = -80$ mV，靜息電位隨之去極化約 10 mV，心肌細胞先變得易興奮，繼而 Na⁺ 通道大量失活、傳導變慢，心電圖出現高尖 T 波、QRS 增寬，最終心搏停止。這是 Nernst 方程直接寫在心電圖上的例子。

**Real case**: Hyperkalemia is a lethal complication of renal failure. As blood potassium rises from 4.5 to 7.0 mmol/L, $E_K$ changes from −92 mV to $61.5 \times \log_{10}(7/140) = -80$ mV, the resting potential accordingly depolarises by about 10 mV, and cardiac muscle cells first become more excitable, then Na⁺ channels inactivate in large numbers and conduction slows; the electrocardiogram shows tall peaked T waves and a widened QRS, and eventually cardiac arrest. This is an example of the Nernst equation written directly on the electrocardiogram.

```mermaid
graph TD
  A[NaK ATPase 維持梯度] --> B[胞外高 Na 胞內高 K]
  B --> C[K 漏通道開放]
  C --> D[靜息電位約 -70 mV]
  D --> E[刺激達閾值 -55 mV]
  E --> F[Na 通道大量開啟]
  F --> G[去極化至 +30 mV]
  G --> H[K 通道開啟 Na 失活]
  H --> D
```

## Deep Dive 3 動作電位：Hodgkin–Huxley 模型與傳導

Hodgkin 1952 把膜寫成電路：電容電流等於各離子電流之和。

Hodgkin 1952 wrote the membrane as a circuit: the capacitive current equals the sum of the ionic currents.

$$ C_m \frac{dV}{dt} = -g_{Na}(V - E_{Na}) - g_K(V - E_K) - g_L(V - E_L) + I_{inj} $$

其中 $C_m$ 是膜電容（約 1 µF/cm²），$g_{Na}$、$g_K$、$g_L$ 分別是鈉、鉀、漏電導，$E$ 是各自平衡電位，$I_{inj}$ 是注入電流。$g_{Na}$ 與 $g_K$ 本身是電壓與時間的函數，由門控變量 m、h、n 描述——這正是模型的天才之處：把通道蛋白的構象變化寫成一階動力學。

Here $C_m$ is the membrane capacitance (about 1 µF/cm²), $g_{Na}$, $g_K$, and $g_L$ are respectively the sodium, potassium, and leak conductances, $E$ denotes each equilibrium potential, and $I_{inj}$ is the injected current. $g_{Na}$ and $g_K$ are themselves functions of voltage and time, described by the gating variables m, h, and n — this is precisely the genius of the model: writing the conformational changes of channel proteins as first-order kinetics.

動作電位四階段：

The four phases of the action potential:

1. **去極化至閾值**（約 −55 mV）：電壓門控 Na⁺ 通道開始開啟，正回饋啟動——這是生物系統中少數必需的正回饋，保證全或無的快速上升。

   **Depolarisation to threshold** (about −55 mV): voltage-gated Na⁺ channels begin to open and positive feedback starts — this is one of the few essential positive feedbacks in biological systems, guaranteeing the rapid all-or-none upstroke.
2. **上升支**：Na⁺ 內流，膜電位在約 0.5 ms 內衝至 +30 mV，上升速率可達 500 V/s。

   **Upstroke**: Na⁺ flows in, the membrane potential shoots to +30 mV within about 0.5 ms, and the rate of rise can reach 500 V/s.
3. **復極化**：Na⁺ 通道失活（h 門關閉），延遲整流 K⁺ 通道開啟，K⁺ 外流把電位拉回。

   **Repolarisation**: Na⁺ channels inactivate (the h gate closes), delayed-rectifier K⁺ channels open, and K⁺ outflow pulls the potential back.
4. **後超極化**：K⁺ 電導暫時過高，電位短暫低於靜息值，形成相對不應期。

   **After-hyperpolarisation**: K⁺ conductance is temporarily too high, the potential briefly falls below the resting value, and the relative refractory period is formed.

**傳導速度**：無髓鞘軸突速度與直徑平方根成正比，烏賊巨大軸突直徑約 500 µm，速度約 25 m/s；人類無髓鞘 C 纖維直徑約 1 µm，速度約 1 m/s。有髓鞘軸突靠跳躍式傳導，速度與直徑近似成正比，粗大的 Aα 纖維可達 100 m/s 以上。髓鞘的作用是把膜電容降低約 100 倍、膜電阻提高約 100 倍，訊號只需在 Ranvier 結（間距約 1 mm）重新放大。

**Conduction velocity**: The velocity of an unmyelinated axon is proportional to the square root of its diameter; the squid giant axon is about 500 µm in diameter with a velocity of about 25 m/s, whereas a human unmyelinated C fibre is about 1 µm in diameter with a velocity of about 1 m/s. Myelinated axons rely on saltatory conduction, velocity is approximately proportional to diameter, and thick Aα fibres can reach above 100 m/s. The role of myelin is to lower membrane capacitance about 100-fold and raise membrane resistance about 100-fold, so the signal need only be re-amplified at the nodes of Ranvier (spaced about 1 mm apart).

**真實案例**：多發性硬化症（multiple sclerosis）是免疫系統攻擊中樞髓鞘。髓鞘脫失後，軸突電容上升、漏電流增加，動作電位在裸露段衰減甚至傳導阻滯，臨床表現為視力模糊、肢體無力、感覺異常，且症狀在體溫升高時加重（Uhthoff 現象）——因為溫度升高令 Na⁺ 通道失活更快，本已勉強傳導的訊號徹底失敗。這是電纜理論（cable theory）的臨床版。

**Real case**: Multiple sclerosis is an attack by the immune system on central myelin. After demyelination, axonal capacitance rises and leak current increases, the action potential decays or even blocks in the bare segment, and the clinical picture is blurred vision, limb weakness, and abnormal sensation, with symptoms worsening when body temperature rises (the Uhthoff phenomenon) — because a rise in temperature makes Na⁺ channels inactivate faster, and a signal that was already barely conducting fails completely. This is the clinical version of cable theory.

```mermaid
sequenceDiagram
  participant S as 刺激 Stimulus
  participant M as 膜 Membrane
  participant Na as Na 通道
  participant K as K 通道
  S->>M: 去極化至閾值
  M->>Na: 啟動門開啟
  Na->>M: Na 內流快速去極化
  Na->>Na: 失活門關閉
  M->>K: 延遲開啟
  K->>M: K 外流復極化
  M->>M: 後超極化後回復靜息
```

## Deep Dive 4 突觸傳遞與興奮–收縮耦聯

動作電位到達軸突末梢後，電訊號必須轉換為化學訊號（化學突觸）或直接傳遞（電突觸，gap junction）。化學突觸的步驟：去極化開啟電壓門控 Ca²⁺ 通道 → Ca²⁺ 內流 → 突觸囊泡與膜融合 → 神經遞質釋放至突觸間隙（約 20–40 nm）→ 結合突觸後受體 → 產生興奮性或抑制性突觸後電位（EPSP/IPSP）。

After the action potential reaches the axon terminal, the electrical signal must be converted into a chemical signal (a chemical synapse) or transmitted directly (an electrical synapse, a gap junction). The steps of a chemical synapse are: depolarisation opens voltage-gated Ca²⁺ channels → Ca²⁺ flows in → synaptic vesicles fuse with the membrane → neurotransmitter is released into the synaptic cleft (about 20–40 nm) → it binds postsynaptic receptors → an excitatory or inhibitory postsynaptic potential (EPSP/IPSP) is produced.

EPSP 是分級電位：幅度隨釋放量增減，可在時間與空間上總和（summation）。單一 EPSP 約 0.5–1 mV，神經元需要數十至數百個輸入總和才能由 −70 mV 達到 −55 mV 閾值。這正是神經計算的基礎：神經元是一個加權求和加閾值的運算單元，人工神經網絡的靈感來源。

An EPSP is a graded potential: its amplitude rises and falls with the amount released, and it can summate in time and space. A single EPSP is about 0.5–1 mV, and a neuron needs the summation of tens to hundreds of inputs to go from −70 mV to the −55 mV threshold. This is precisely the basis of neural computation: a neuron is a computational unit of weighted summation plus a threshold, the source of inspiration for artificial neural networks.

神經肌肉接點（neuromuscular junction）是化學突觸的極端版本：乙醯膽鹼釋放量巨大，終板電位（end-plate potential）約 40–50 mV，遠超閾值，保證每次神經衝動都觸發肌纖維動作電位——安全係數（safety factor）約 3–5 倍。

The neuromuscular junction is an extreme version of a chemical synapse: the amount of acetylcholine released is enormous, the end-plate potential is about 40–50 mV, far above threshold, guaranteeing that every nerve impulse triggers a muscle-fibre action potential — a safety factor of about 3–5-fold.

**興奮–收縮耦聯**：肌纖維動作電位沿 T 管傳入細胞內部，激活二氫吡啶受體（DHPR），觸發肌漿網 Ryanodine 受體釋放 Ca²⁺，胞質 Ca²⁺ 由靜息約 100 nmol/L 升至約 10 µmol/L（100 倍），Ca²⁺ 結合肌鈣蛋白，暴露肌動蛋白結合位點，肌球蛋白橫橋循環產生力量。舒張需要 SERCA 泵耗 ATP 把 Ca²⁺ 泵回肌漿網——所以肌肉舒張同樣耗能，屍僵（rigor mortis）正是 ATP 耗盡後橫橋無法脫離的結果。

**Excitation–contraction coupling**: The muscle-fibre action potential travels along the T-tubules into the interior of the cell, activates dihydropyridine receptors (DHPR), and triggers ryanodine receptors of the sarcoplasmic reticulum to release Ca²⁺; cytosolic Ca²⁺ rises from about 100 nmol/L at rest to about 10 µmol/L (100-fold), Ca²⁺ binds troponin, actin binding sites are exposed, and the myosin cross-bridge cycle generates force. Relaxation requires the SERCA pump to spend ATP pumping Ca²⁺ back into the sarcoplasmic reticulum — so muscle relaxation also consumes energy, and rigor mortis is precisely the result of cross-bridges being unable to detach after ATP is exhausted.

**真實案例**：重症肌無力（myasthenia gravis）是自體抗體攻擊乙醯膽鹼受體，終板電位幅度下降，安全係數消失，表現為活動後加重的肌無力（眼瞼下垂、複視）。治療用膽鹼酯酶抑制劑延長乙醯膽鹼在間隙的存活時間，補償受體數目不足——這是藥物動力學修復突觸安全係數的經典例子。

**Real case**: Myasthenia gravis is an attack by autoantibodies on acetylcholine receptors; the amplitude of the end-plate potential falls, the safety factor disappears, and the presentation is muscle weakness that worsens after activity (ptosis, diplopia). Treatment uses cholinesterase inhibitors to prolong the survival time of acetylcholine in the cleft, compensating for the insufficient number of receptors — a classic example of pharmacokinetics repairing the synaptic safety factor.

```mermaid
stateDiagram-v2
  [*] --> 靜息
  靜息 --> 去極化: 刺激達閾值
  去極化 --> 絕對不應期: Na 通道失活
  絕對不應期 --> 相對不應期: Na 通道回復
  相對不應期 --> 靜息: K 電導回復正常
  相對不應期 --> 去極化: 強刺激
```

## Deep Dive 5 由細胞到器官：心血管與內分泌整合

單一細胞的回饋放大到器官層次，需要三種整合方式：神經快速整合（毫秒至秒）、激素慢速整合（分鐘至天）、以及局部自調節（autoregulation）。

Amplifying the feedback of a single cell to the organ level requires three modes of integration: fast neural integration (milliseconds to seconds), slow hormonal integration (minutes to days), and local autoregulation.

**血壓調控**是多時間尺度控制的範例。短期：頸動脈竇與主動脈弓壓力感受器偵測血壓變化，經延髓調整心率與血管阻力，反應在數秒內完成。長期：腎臟壓力利尿決定血容量，時間尺度以天計。Guyton 2020 的核心論點是，長期血壓的「設定點」實際上由腎臟決定，神經反射只能短期緩衝——這解釋了為什麼幾乎所有有效降壓藥最終都影響腎臟的鈉水處理或血管阻力。

**Blood-pressure regulation** is an example of multi-timescale control. Short term: baroreceptors in the carotid sinus and aortic arch detect changes in blood pressure and, via the medulla, adjust heart rate and vascular resistance, with the response completed within seconds. Long term: renal pressure natriuresis determines blood volume, on a timescale of days. The core argument of Guyton 2020 is that the long-term "set point" of blood pressure is in fact determined by the kidney, and neural reflexes can only buffer in the short term — this explains why almost all effective antihypertensive drugs ultimately affect renal sodium and water handling or vascular resistance.

平均動脈壓的決定方程：

The determining equation for mean arterial pressure:

$$ MAP = CO \times TPR = HR \times SV \times TPR $$

其中 $MAP$ 是平均動脈壓，$CO$ 是心輸出量，$TPR$ 是總周邊阻力，$HR$ 是心率，$SV$ 是每搏輸出量。靜息時 $HR \approx 70$ /min，$SV \approx 70$ mL，$CO \approx 4.9$ L/min，$MAP \approx 93$ mmHg。

Here $MAP$ is mean arterial pressure, $CO$ is cardiac output, $TPR$ is total peripheral resistance, $HR$ is heart rate, and $SV$ is stroke volume. At rest $HR \approx 70$ /min, $SV \approx 70$ mL, $CO \approx 4.9$ L/min, and $MAP \approx 93$ mmHg.

**數值例**：失血 500 mL 後靜脈回流下降，$SV$ 降至 50 mL，若心率不變 $CO$ 降至 3.5 L/min，$MAP$ 跌至約 66 mmHg。壓力感受器反射在數秒內把心率升至 100 /min、血管收縮使 $TPR$ 上升 20%，$CO$ 回復至 5.0 L/min，$MAP$ 回復至約 95 mmHg 附近。這就是臨床上「代償性休克」期血壓看似正常、但心率與血管阻力已在全力補償的原因；一旦代償耗竭，血壓會崩潰式下跌。

**Numerical example**: After a blood loss of 500 mL, venous return falls and $SV$ drops to 50 mL; if heart rate were unchanged, $CO$ would fall to 3.5 L/min and $MAP$ to about 66 mmHg. The baroreceptor reflex raises heart rate to 100 /min within seconds, and vasoconstriction raises $TPR$ by 20%, so $CO$ recovers to 5.0 L/min and $MAP$ recovers to around 95 mmHg. This is why, clinically, blood pressure looks normal during the "compensated shock" phase while heart rate and vascular resistance are already compensating at full effort; once compensation is exhausted, blood pressure falls precipitously.

**內分泌整合**：下視丘–垂體軸是級聯放大器：下視丘釋放微量釋放激素，垂體放大，靶腺再放大，總放大可達百萬倍，同時靶腺激素以負回饋抑制上游。甲狀腺軸、腎上腺軸、生殖軸都用同一架構。級聯的好處是靈敏度與多點調控，代價是任何一級的腫瘤或抗體攻擊都會造成全軸紊亂。

**Endocrine integration**: The hypothalamic–pituitary axis is a cascade amplifier: the hypothalamus releases a trace amount of releasing hormone, the pituitary amplifies it, the target gland amplifies it again, for a total amplification that can reach a million-fold, while the target-gland hormone inhibits upstream levels by negative feedback. The thyroid axis, adrenal axis, and reproductive axis all use the same architecture. The advantage of a cascade is sensitivity and multi-point regulation; the price is that a tumour or antibody attack at any level deranges the whole axis.

**真實案例**：敗血症（sepsis）是穩態整合全面失控的例子：感染觸發全身炎症，血管擴張令 $TPR$ 崩跌，毛細血管滲漏令血容量下降，體溫設定點紊亂，血糖控制失效。ICU 的治療本質上是人工接管多個回饋迴路：升壓藥維持 $MAP \geq 65$ mmHg、呼吸機維持氧合、胰島素維持血糖、透析維持電解質。理解穩態，就是理解重症醫學的全部邏輯。

**Real case**: Sepsis is an example of homeostatic integration going comprehensively out of control: infection triggers systemic inflammation, vasodilation makes $TPR$ collapse, capillary leak reduces blood volume, the body-temperature set point is deranged, and blood-glucose control fails. ICU treatment is essentially artificially taking over multiple feedback loops: vasopressors maintain $MAP \geq 65$ mmHg, a ventilator maintains oxygenation, insulin maintains blood glucose, and dialysis maintains electrolytes. To understand homeostasis is to understand the entire logic of critical-care medicine.

```mermaid
classDiagram
  class 感測器 Sensor
  class 控制中心 Controller
  class 效應器 Effector
  class 受控變量 Variable
  Sensor --> Controller: 測量訊號
  Controller --> Effector: 控制指令
  Effector --> Variable: 修正作用
  Variable --> Sensor: 回饋
```

```mermaid
flowchart TD
  A[失血 500 mL] --> B[靜脈回流下降]
  B --> C[每搏輸出量下降]
  C --> D[平均動脈壓下降]
  D --> E[壓力感受器放電減少]
  E --> F[交感興奮]
  F --> G[心率上升]
  F --> H[血管收縮]
  G --> I[血壓回復]
  H --> I
```

## 詳解 1 穩態不等於平衡

平衡是無淨通量、無需耗能的狀態；穩態是持續耗能、維持梯度的動態狀態。體溫 37 °C 對抗室溫 20 °C 需要代謝產熱約 80–100 W；膜電位 −70 mV 對抗離子梯度消散需要 Na⁺/K⁺-ATPase 持續工作，大腦約 20% 的能量消耗用於維持離子梯度。一旦 ATP 供應停止，梯度消散、電位歸零、體溫趨向室溫，系統到達真正的平衡——死亡。定量地說，穩態是低熵狀態，靠能量輸入維持；平衡是最大熵狀態。所以「穩定」在生理學中恰恰意味著「持續做功」，這與日常語言的直覺相反，也是設計人工器官時必須付出的能量代價：透析機、ECMO、心室輔助裝置都需要外部能源輸入來代替身體的代謝做功。

Equilibrium is a state with no net flux and no need to expend energy; homeostasis is a dynamic state of continuous energy expenditure maintaining gradients. A body temperature of 37 °C against a room temperature of 20 °C requires metabolic heat production of about 80–100 W; a membrane potential of −70 mV against the dissipation of ion gradients requires Na⁺/K⁺-ATPase to work continuously, and about 20% of the brain's energy consumption is used to maintain ion gradients. Once the ATP supply stops, gradients dissipate, potential returns to zero, body temperature tends towards room temperature, and the system reaches true equilibrium — death. Quantitatively, homeostasis is a low-entropy state maintained by energy input; equilibrium is the state of maximum entropy. So "stable" in physiology means precisely "continuously doing work," contrary to the intuition of everyday language, and it is also the energy price that must be paid when designing artificial organs: a dialysis machine, ECMO, and a ventricular assist device all need an external energy input to replace the metabolic work of the body.

## 詳解 2 設定點的物理位置

多數系統找不到單一「設定點器官」。體溫調控的整合在下視丘，但設定點由前列腺素濃度、神經元放電閾值與多個感測器權重共同決定；血糖的「設定點」是胰島 β 細胞葡萄糖感測曲線、肝臟葡萄糖輸出與周邊攝取曲線的交點，沒有任何一處寫著「90 mg/dL」。控制論上，設定點可以是**湧現性質（emergent property）**：多個元件的劑量–反應曲線相交，交點就是穩態值。這個理解對 BME 至關重要：修復系統不一定要找到「設定點旋鈕」，改變任何一條曲線（例如用藥物提高胰島素敏感度）都能移動交點。反過來說，人工控制器強行 imposed 一個設定點時，必須與身體原有的湧現設定點協調，否則兩個控制器會互相對抗，例如起搏器與自主心律的競爭。

In most systems no single "set-point organ" can be found. Integration of body-temperature regulation lies in the hypothalamus, but the set point is determined jointly by prostaglandin concentration, neuronal firing thresholds, and the weights of multiple sensors; the "set point" of blood glucose is the intersection of the glucose-sensing curve of pancreatic β cells, hepatic glucose output, and peripheral uptake curves, and nowhere is "90 mg/dL" written. In control-theoretic terms, the set point can be an **emergent property**: the dose–response curves of multiple components intersect, and the intersection is the steady-state value. This understanding is crucial for BME: repairing a system does not necessarily require finding a "set-point knob"; changing any one curve (for example, using a drug to increase insulin sensitivity) can move the intersection. Conversely, when an artificial controller forcibly imposes a set point, it must coordinate with the body's original emergent set point, otherwise the two controllers will fight each other, as with a pacemaker competing with the intrinsic cardiac rhythm.

## 詳解 3 負回饋為何常見、正回饋何時必需

負回饋趨向穩定，適合維持變量；正回饋趨向放大，適合快速完成一個不可逆過程。身體大部分時間需要的是維持，所以負回饋佔絕大多數。正回饋的必需場景有三類：第一，快速開關，如動作電位上升支的 Na⁺ 通道正回饋，保證全或無與傳導可靠性；第二，放大至完成，如血液凝固級聯、分娩時催產素與子宮收縮互相放大；第三，製造雙穩態與記憶，如細胞分化的轉錄因子正回饋。所有生理正回饋都有終止機制：動作電位靠 Na⁺ 通道失活終止，分娩靠胎兒娩出終止，凝血靠抗凝系統限制範圍。沒有終止機制的正回饋就是病理：惡性高熱、瀰漫性血管內凝血、敗血症的炎症風暴。設計準則：用負回饋維持，用正回饋觸發，並永遠為正回饋設計獨立的終止通道。

Negative feedback tends towards stability and suits maintaining a variable; positive feedback tends towards amplification and suits rapidly completing an irreversible process. Most of the time the body needs maintenance, so negative feedback accounts for the overwhelming majority. There are three classes of essential scenarios for positive feedback: first, rapid switching, such as the Na⁺-channel positive feedback of the action-potential upstroke, guaranteeing all-or-none behaviour and conduction reliability; second, amplification to completion, such as the blood-clotting cascade and the mutual amplification of oxytocin and uterine contraction in childbirth; third, creating bistability and memory, such as transcription-factor positive feedback in cell differentiation. All physiological positive feedbacks have a termination mechanism: the action potential is terminated by Na⁺-channel inactivation, childbirth by delivery of the fetus, and clotting by the anticoagulant system limiting its extent. Positive feedback without a termination mechanism is pathology: malignant hyperthermia, disseminated intravascular coagulation, and the inflammatory storm of sepsis. Design principle: use negative feedback to maintain, use positive feedback to trigger, and always design an independent termination channel for positive feedback.

## 詳解 4 靜息電位為何是 −70 mV

用 Goldman 方程計算。取 $P_K : P_{Na} : P_{Cl} = 1 : 0.04 : 0.45$，濃度（mmol/L）：K⁺ 外 4.5、內 140；Na⁺ 外 145、內 15；Cl⁻ 外 110、內 10。分子 $= 1 \times 4.5 + 0.04 \times 145 + 0.45 \times 10 = 4.5 + 5.8 + 4.5 = 14.8$。分母 $= 1 \times 140 + 0.04 \times 15 + 0.45 \times 110 = 140 + 0.6 + 49.5 = 190.1$。$V_m = 61.5 \times \log_{10}(14.8/190.1) = 61.5 \times (-1.109) \approx -68$ mV，與實測 −70 mV 吻合。它接近 $E_K$（−92 mV）因為 K⁺ 通透性最高；它偏離 $E_K$ 達 24 mV，因為 Na⁺ 漏入與 Cl⁻ 分布持續把電位往正方向拉。Na⁺/K⁺ 泵的直接電流再貢獻數 mV。結論：靜息電位是「加權平均」而非任何單一離子的平衡，這正是它可以被調節的原因——改變任何一種通透性（例如開啟 K⁺ 通道造成抑制性超極化）都能移動電位。

Calculate with the Goldman equation. Take $P_K : P_{Na} : P_{Cl} = 1 : 0.04 : 0.45$, with concentrations (mmol/L): K⁺ 4.5 outside, 140 inside; Na⁺ 145 outside, 15 inside; Cl⁻ 110 outside, 10 inside. The numerator $= 1 \times 4.5 + 0.04 \times 145 + 0.45 \times 10 = 4.5 + 5.8 + 4.5 = 14.8$. The denominator $= 1 \times 140 + 0.04 \times 15 + 0.45 \times 110 = 140 + 0.6 + 49.5 = 190.1$. $V_m = 61.5 \times \log_{10}(14.8/190.1) = 61.5 \times (-1.109) \approx -68$ mV, in agreement with the measured −70 mV. It is close to $E_K$ (−92 mV) because K⁺ permeability is highest; it deviates from $E_K$ by 24 mV because Na⁺ leak inward and the Cl⁻ distribution continually pull the potential in the positive direction. The direct current of the Na⁺/K⁺ pump contributes a further few mV. Conclusion: the resting potential is a "weighted average" rather than the equilibrium of any single ion, and this is precisely why it can be regulated — changing any one permeability (for example, opening K⁺ channels to cause inhibitory hyperpolarisation) can move the potential.

## 詳解 5 分級電位與全或無的編碼分工

分級電位幅度連續、可總和、可正可負，適合在單一細胞內做類比運算：樹突整合數千個突觸輸入，EPSP 與 IPSP 相加減，決定是否放電。它的弱點是衰減：被動電位沿軸突以長度常數 λ（約 0.1–1 mm）指數衰減，傳不了長距離。動作電位幅度固定、主動再生、不衰減，適合長距離數位傳輸，強度改以頻率編碼（Adrian 1926）。代價是資訊損失：幅度資訊被丟棄，只剩時間資訊。神經系統的架構因此是「類比整合 + 數位傳輸 + 化學轉換」：樹突是類比加法器，軸突是數位傳輸線，突觸是可調權重的轉換器。神經介面設計面對同一權衡：記錄分級電位（局部場電位 LFP）資訊豐富但空間分辨率低；記錄動作電位（spike）分辨率高但只能取樣少數神經元。

A graded potential has continuous amplitude, can summate, and can be positive or negative, suiting analogue computation within a single cell: dendrites integrate thousands of synaptic inputs, EPSPs and IPSPs add and subtract, and decide whether to fire. Its weakness is attenuation: a passive potential decays exponentially along the axon with length constant λ (about 0.1–1 mm) and cannot travel long distances. The action potential has fixed amplitude, is actively regenerated, and does not attenuate, suiting long-distance digital transmission, with intensity instead encoded by frequency (Adrian 1926). The price is information loss: amplitude information is discarded and only timing information remains. The architecture of the nervous system is therefore "analogue integration + digital transmission + chemical conversion": dendrites are analogue adders, axons are digital transmission lines, and synapses are converters with adjustable weights. Neural-interface design faces the same trade-off: recording graded potentials (local field potentials, LFP) is information-rich but has low spatial resolution; recording action potentials (spikes) has high resolution but can sample only a few neurons.

## 詳解 6 高血鉀的連鎖效應

血鉀 4.5 → 7.0 mmol/L：$E_K$ 由 −92 mV 變為 −80 mV，靜息電位由約 −70 mV 去極化至約 −60 mV，距離閾值 −55 mV 只剩 5 mV，細胞起初更易興奮。但電壓門控 Na⁺ 通道的失活門（h 門）同樣受電壓控制：持續去極化令越來越多 Na⁺ 通道進入失活狀態，可用通道數目下降，動作電位上升速率與幅度減小，傳導速度變慢。心肌傳導變慢表現為 PR 間期延長、QRS 增寬；復極化改變表現為高尖 T 波。血鉀升至 8–9 mmol/L 時，可用 Na⁺ 通道不足以支撐傳導，心室停搏或心室顫動。這解釋了「先興奮後麻痺」的悖論：興奮性取決於距閾值的距離與可用通道數目的乘積，兩者隨去極化反向變化。臨床處理也對應三個層次：鈣劑穩定膜電位（提高閾值）、胰島素加葡萄糖把 K⁺ 移入細胞、透析真正移除 K⁺。

Blood potassium 4.5 → 7.0 mmol/L: $E_K$ changes from −92 mV to −80 mV, the resting potential depolarises from about −70 mV to about −60 mV, only 5 mV remains to the −55 mV threshold, and cells are at first more excitable. But the inactivation gate (h gate) of voltage-gated Na⁺ channels is likewise voltage-controlled: sustained depolarisation puts more and more Na⁺ channels into the inactivated state, the number of available channels falls, the rate of rise and amplitude of the action potential decrease, and conduction velocity slows. Slowed cardiac conduction appears as a prolonged PR interval and a widened QRS; altered repolarisation appears as tall peaked T waves. When blood potassium rises to 8–9 mmol/L, the available Na⁺ channels are insufficient to support conduction, and ventricular standstill or ventricular fibrillation follows. This explains the paradox of "first excitation, then paralysis": excitability depends on the product of the distance to threshold and the number of available channels, and the two change in opposite directions with depolarisation. Clinical management likewise corresponds to three levels: calcium stabilises the membrane potential (raising threshold), insulin with glucose moves K⁺ into cells, and dialysis truly removes K⁺.

## 詳解 7 跳躍式傳導的物理本質

傳導速度的瓶頸是膜電容充電時間：動作電位要傳播，必須先把前方一段膜充至閾值，所需電荷 $Q = C \Delta V$。髓鞘把有效膜厚度增加約 100 倍，電容降至約 1/100，同一股軸向電流能把前方膜充電快約 100 倍；同時膜電阻提高，電流不漏失，長度常數 λ 增大。Ranvier 結是裸露的再生站，間距約 1 mm，動作電位在結上重新放大，結間靠快速被動擴散「跳躍」。結果：直徑 10 µm 的有髓鞘纖維速度約 50–60 m/s，勝過直徑 500 µm 的烏賊無髓鞘軸突（約 25 m/s），體積效率相差數千倍。這是演化用絕緣代替增粗的工程解，與電纜工程用絕緣層提高訊號完整性完全同理。設計神經電極時，刺激有髓鞘粗纖維所需電荷遠少於細纖維，這是選擇性刺激的物理基礎，也是感覺異常（paresthesia）常先於運動反應出現的原因。

The bottleneck of conduction velocity is the charging time of the membrane capacitance: for an action potential to propagate, it must first charge the membrane ahead to threshold, requiring charge $Q = C \Delta V$. Myelin increases the effective membrane thickness about 100-fold, capacitance falls to about 1/100, and the same axial current can charge the membrane ahead about 100 times faster; at the same time membrane resistance rises, current does not leak away, and the length constant λ increases. The nodes of Ranvier are bare regeneration stations, spaced about 1 mm apart; the action potential is re-amplified at the node, and between nodes it "jumps" by fast passive spread. The result: a myelinated fibre 10 µm in diameter has a velocity of about 50–60 m/s, beating the 500 µm squid unmyelinated axon (about 25 m/s), a difference in volume efficiency of several thousand-fold. This is evolution's engineering solution of using insulation instead of thickening, exactly analogous to using an insulating layer in cable engineering to improve signal integrity. When designing neural electrodes, the charge needed to stimulate thick myelinated fibres is far less than for thin fibres; this is the physical basis of selective stimulation, and also the reason paresthesia often appears before a motor response.

## 詳解 8 不應期的三重後果

絕對不應期約 1 ms（神經元），源於 Na⁺ 通道失活後需要時間回復。後果一，最大頻率：$f_{max} \approx 1 / 0.001 = 1000$ Hz，實際受相對不應期限制，持續放電約 200–500 Hz。後果二，傳導方向：剛放電過的膜段處於不應期，動作電位只能向未興奮方向傳播，保證單向傳導（除非人工在軸突中段刺激，才會雙向傳播）。後果三，心臟保護：心室肌不應期約 250 ms，與收縮期幾乎等長，新的刺激無法在收縮未完時疊加，杜絕強直收縮，保證舒張期充盈——心臟若像骨骼肌一樣強直收縮，泵功能立即歸零。三者確是同一機制（Na⁺ 通道失活與回復動力學）在不同時間尺度與器官的後果；心肌平台期 Ca²⁺ 內流把不應期由毫秒級延長至百毫秒級，是同一原理的參數調整。抗心律不整藥物多數正是調節這組參數。

The absolute refractory period is about 1 ms (in neurons), arising because Na⁺ channels need time to recover after inactivation. Consequence one, maximum frequency: $f_{max} \approx 1 / 0.001 = 1000$ Hz; in practice it is limited by the relative refractory period, and sustained firing is about 200–500 Hz. Consequence two, direction of conduction: a membrane segment that has just fired is refractory, so the action potential can propagate only towards unexcited territory, guaranteeing one-way conduction (unless one artificially stimulates the middle of an axon, in which case it propagates both ways). Consequence three, cardiac protection: the refractory period of ventricular muscle is about 250 ms, almost as long as systole, so a new stimulus cannot summate before contraction is finished, tetanic contraction is prevented, and diastolic filling is guaranteed — if the heart contracted tetanically like skeletal muscle, its pump function would immediately fall to zero. The three are indeed consequences of the same mechanism (the kinetics of Na⁺-channel inactivation and recovery) at different timescales and in different organs; Ca²⁺ inflow during the cardiac plateau extends the refractory period from the millisecond scale to hundreds of milliseconds, a parameter adjustment of the same principle. Most antiarrhythmic drugs act precisely by adjusting this set of parameters.

## 詳解 9 化學突觸的代價與收益

代價：延遲（突觸延遲約 0.3–0.5 ms）、耗能、易疲勞、是毒素與藥物的攻擊點。收益有四：第一，單向傳遞，保證訊息流向；第二，放大，一個囊泡約 5,000 個遞質分子可開啟數千個受體通道，神經肌肉接點的放大更達安全係數 3–5 倍；第三，可調權重，受體數目與釋放機率可被學習改變，這是突觸可塑性與記憶的物理基礎，電突觸做不到；第四，符號反轉，同一動作電位經抑制性遞質可產生 IPSP，電突觸只能傳遞同號訊號。電突觸保留在需要同步與速度的場景：心肌細胞間的 gap junction 保證心房心室協同收縮，某些視網膜與腦幹迴路需要零延遲同步。結論：化學突觸買到的是「可塑性與計算能力」，付出的是「速度與可靠性」，這個權衡在神經形態晶片（neuromorphic chip）設計中原樣重現。

The price: delay (a synaptic delay of about 0.3–0.5 ms), energy consumption, susceptibility to fatigue, and being a point of attack for toxins and drugs. There are four benefits: first, one-way transmission, guaranteeing the direction of information flow; second, amplification — one vesicle of about 5,000 transmitter molecules can open thousands of receptor channels, and amplification at the neuromuscular junction reaches a safety factor of 3–5-fold; third, adjustable weights — receptor number and release probability can be changed by learning, which is the physical basis of synaptic plasticity and memory, something electrical synapses cannot do; fourth, sign inversion — the same action potential can produce an IPSP through an inhibitory transmitter, whereas an electrical synapse can transmit only signals of the same sign. Electrical synapses are retained in scenarios needing synchrony and speed: gap junctions between cardiac muscle cells guarantee coordinated atrial and ventricular contraction, and some retinal and brainstem circuits need zero-delay synchrony. Conclusion: what the chemical synapse buys is "plasticity and computational ability," and what it pays is "speed and reliability"; this trade-off reappears unchanged in neuromorphic chip design.

## 詳解 10 閉環人工器官的三方制約

以人工胰臟為例。感測延遲：CGM 測組織間液葡萄糖，滯後血液約 10–15 分鐘；胰島素皮下吸收再延遲 30–60 分鐘才達峰。總迴路延遲接近 1 小時，而餐後血糖 30 分鐘已明顯上升。迴路增益：增益太低，餐後高血糖長時間不回落；增益太高，控制器在看到效果前已注入過量胰島素，延遲過後血糖崩跌至低血糖——低血糖可在數十分鐘內致命，比高血糖危險得多。安全邊界：因此實際系統採用模型預測控制（model predictive control）加硬性安全約束（胰島素上限、低血糖預測自動停泵、進餐前饋宣告），寧可接受餐後峰值 180 mg/dL，也要把低血糖風險壓至最低。普遍原則：延遲決定可達到的最大安全增益；增益超過延遲允許的上限，負回饋會因相位滯後變成正回饋，系統振盪。這個結論在麻醉閉環、血壓閉環、呼吸機閉環中完全相同，也是監管機構審批閉環器械時最關注的失效模式。

Take the artificial pancreas as an example. Sensing delay: CGM measures interstitial-fluid glucose, lagging blood by about 10–15 minutes; subcutaneous insulin absorption delays a further 30–60 minutes before reaching its peak. The total loop delay approaches 1 hour, while postprandial blood glucose has already risen markedly by 30 minutes. Loop gain: if the gain is too low, postprandial hyperglycaemia does not come down for a long time; if the gain is too high, the controller has already injected excess insulin before seeing the effect, and after the delay blood glucose crashes into hypoglycaemia — hypoglycaemia can be lethal within tens of minutes and is far more dangerous than hyperglycaemia. Safety boundaries: actual systems therefore use model predictive control plus hard safety constraints (an insulin ceiling, automatic pump suspension on predicted hypoglycaemia, and meal-announcement feedforward), preferring to accept a postprandial peak of 180 mg/dL while pressing the risk of hypoglycaemia to the minimum. General principle: delay determines the maximum safe gain attainable; if gain exceeds the upper limit allowed by delay, negative feedback becomes positive feedback through phase lag and the system oscillates. This conclusion is exactly the same in closed-loop anaesthesia, closed-loop blood pressure, and closed-loop ventilators, and it is the failure mode regulators care about most when approving closed-loop devices.

## 閱讀進度檢查表 Reading Checklist

- [ ] 讀完 Cannon 1932 的穩態定義，能用自己的話區分穩態與平衡

  Finished reading the definition of homeostasis in Cannon 1932, and able to distinguish homeostasis from equilibrium in your own words.
- [ ] 讀完 Bernard 1878 內環境概念，能列出 ECF 的組成與約 14 L 的估算

  Finished reading the internal-environment concept of Bernard 1878, and able to list the composition of the ECF and the estimate of about 14 L.
- [ ] 讀完 Hodgkin 1952 摘要與結論，能寫出膜電流方程並解釋每一項

  Finished reading the abstract and conclusions of Hodgkin 1952, and able to write the membrane-current equation and explain each term.
- [ ] 完成 Campbell 2017 Ch.40 與 Ch.43，整理負回饋與正回饋各兩個例子

  Completed Campbell 2017 Ch. 40 and Ch. 43, and organised two examples each of negative feedback and positive feedback.
- [ ] 完成 Guyton 2020 神經生理與心血管單位，整理血壓短期與長期調控

  Completed the neurophysiology and cardiovascular units of Guyton 2020, and organised short-term and long-term blood-pressure regulation.
- [ ] 親手計算 $E_K$、$E_{Na}$ 與 Goldman 方程各一次（見 Deep Dive 2）

  Calculated $E_K$, $E_{Na}$, and the Goldman equation once each by hand (see Deep Dive 2).
- [ ] 完成 10 個深度問題，先獨立作答再對照詳解 1–10

  Completed the 10 deep questions, answering independently first and then comparing with Detailed Solutions 1–10.
- [ ] 準備 Quiz 3：動作電位階段、不應期、高血鉀心電圖變化

  Prepared for Quiz 3: phases of the action potential, refractory periods, and electrocardiogram changes in hyperkalemia.

## 本週小結 Summary

Week 5 的核心不是背誦名詞，而是建立三個可遷移的工程直覺：第一，生命靠耗能維持梯度與設定點，人工系統接管時必須付出同樣的能量與控制代價；第二，膜電位是離子電導加權平均的結果，任何改變濃度或通透性的因素——疾病、藥物、電極刺激——都可由 Nernst 與 Goldman 方程定量預測；第三，回饋迴路的性能由增益、延遲與安全邊界共同決定，這條規律從胰島 β 細胞到人工胰臟、從壓力感受器反射到 ICU 閉環控制，完全一致。帶著這三個直覺進入 Week 6 的 Quiz 3 與後續器官系統，閱讀 Guyton 2020 與 Kandel 2013 時就不再是被動吸收，而是主動驗證模型。

The core of Week 5 is not memorising terms, but building three transferable engineering intuitions: first, life maintains gradients and set points by expending energy, and when an artificial system takes over it must pay the same energy and control costs; second, the membrane potential is the result of ion conductances weighted and averaged, and any factor that changes concentrations or permeabilities — disease, drugs, electrode stimulation — can be quantitatively predicted by the Nernst and Goldman equations; third, the performance of a feedback loop is determined jointly by gain, delay, and safety boundaries, a rule that is completely consistent from the pancreatic β cell to the artificial pancreas and from the baroreceptor reflex to ICU closed-loop control. Carrying these three intuitions into the Quiz 3 of Week 6 and the organ systems that follow, reading Guyton 2020 and Kandel 2013 is no longer passive absorption, but active verification of models.
