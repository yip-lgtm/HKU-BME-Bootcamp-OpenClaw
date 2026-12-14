# Week 5 Deliverables — Homeostasis & Excitable Tissues（穩態與可興奮組織）

> BMED2302 Week 5 | HKU BME Bootcamp | 2026-07
> 本文件是交付物說明（deliverables brief）：列明三項作業的題目、格式、評分準則、
> 提交清單，並附足夠的雙語教學內容，讓學生在動手前先建立正確的心智模型，
> 避免只抄公式而不知道每個數字代表甚麼生理意義。

> This document is a deliverables brief: it sets out the topics, format, and marking criteria for the three assignments and the submission checklist, and provides enough bilingual teaching content for students to build the correct mental models before starting work, so that they do not merely copy formulae without knowing what physiological meaning each number represents.


## Overview 總覽

本周交付物旨在整合穩態生理學（homeostasis physiology）的理論知識與實際應用，
包括動作電位模擬報告（action potential simulation report）和血糖調節案例研究
（blood glucose regulation case study），再加一幅負反饋迴路圖
（negative feedback loop diagram）。

This week's deliverables aim to integrate theoretical knowledge of homeostasis physiology with practical application, including an action potential simulation report and a blood glucose regulation case study, plus a negative feedback loop diagram.


三項交付物其實是同一個主題的三種尺度：

The three deliverables are in fact three scales of the same theme:


- **分子與細胞尺度**：離子通道開關如何產生動作電位——交付物一。

  **Molecular and cellular scale**: how the opening and closing of ion channels generate an action potential — Deliverable 1.

- **器官與系統尺度**：胰島素與升糖素如何把血糖拉回設定點——交付物二。

  **Organ and system scale**: how insulin and glucagon pull blood glucose back to its set point — Deliverable 2.

- **控制論尺度**：感測器、整合中心、效應器如何組成閉環——交付物三。

  **Cybernetic scale**: how a sensor, an integrating centre, and an effector form a closed loop — Deliverable 3.


生物醫學工程（biomedical engineering, BME）的核心技能，正是把這三個尺度
翻譯成可量度、可建模、可設計的系統：感測器對應受體，控制器對應整合中心，
致動器對應效應器，而病人本身就是那個被控制的受控對象（plant）。

The core skill of biomedical engineering (BME) is precisely to translate these three scales into systems that can be measured, modelled, and designed: the sensor corresponds to the receptor, the controller to the integrating centre, and the actuator to the effector, while the patient is the controlled plant itself.


### 中英對照術語表 Terminology Table

| 中文 | English | 本周用法 |
|---|---|---|
| 穩態 | homeostasis | 內環境相對恆定的動態平衡 |
| 設定點 | set point | 系統要維持的目標值，如空腹血糖約 5 mmol/L |
| 負反饋 | negative feedback | 輸出抑制自身成因的迴路 |
| 正反饋 | positive feedback | 輸出放大自身成因，如動作電位上升相 |
| 動作電位 | action potential | 膜電位快速去極化再復極化的全有全無訊號 |
| 靜息膜電位 | resting membrane potential | 約 −70 mV，由鉀離子通透性主導 |
| 門控變量 | gating variable | Hodgkin–Huxley 模型中 m、h、n 的開關概率 |
| 不應期 | refractory period | 動作電位後不能或難以再興奮的時段 |
| 胰島素抵抗 | insulin resistance | 周邊組織對胰島素反應下降 |
| 糖化血紅蛋白 | HbA1c | 反映過去 2–3 個月平均血糖 |
| 連續血糖監測 | continuous glucose monitoring, CGM | 組織間液葡萄糖感測 |
| 人工胰臟 | artificial pancreas | CGM 加胰島素泵的閉環控制系統 |
| 閉環控制 | closed-loop control | 以量測值即時調整輸出的控制方式 |
| 增益 | gain | 輸出變化與誤差之比，決定校正強度 |
| 效應器 | effector | 執行校正的肌肉、腺體或器官 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：內環境恆定——身體是受控的化學反應器

- **學者**：Bernard 1865 提出內環境（milieu intérieur）概念；
  Cannon 1929 正式命名 homeostasis 並總結其調節原則。

  **Scholars**: Bernard (1865) proposed the concept of the internal environment (milieu intérieur); Cannon (1929) formally named homeostasis and summarised its regulatory principles.

- **機制**：細胞不直接面對外界，而是浸泡在成分受控的組織液中。
  溫度約 37 °C、血漿 pH 約 7.40、空腹血糖約 5 mmol/L、
  血漿鈉約 140 mmol/L，這些數值被主動維持在窄範圍內。

  **Mechanism**: Cells do not face the outside world directly but are bathed in tissue fluid of controlled composition. Temperature of about 37 °C, plasma pH of about 7.40, fasting blood glucose of about 5 mmol/L, and plasma sodium of about 140 mmol/L are actively maintained within narrow ranges.

- **BME 應用**：設計植入式感測器時要問的第一條問題，
  就是它量度的是哪個受控變量、正常範圍多寬、偏離多少才算病理。

  **BME application**: The first question to ask when designing an implantable sensor is which controlled variable it measures, how wide its normal range is, and how large a deviation counts as pathological.

- **具體數字**：血糖由 5 mmol/L 升至 10 mmol/L（即 90 升至 180 mg/dL）
  已是明顯高血糖；但同一幅度放在血漿鈉上（140 升至 280 mmol/L）則不可能存活。
  不同變量的容許波動差異極大，感測器解析度必須配合。

  **Concrete numbers**: A rise in blood glucose from 5 mmol/L to 10 mmol/L (that is, from 90 to 180 mg/dL) is already clear hyperglycaemia; but the same proportional change applied to plasma sodium (140 rising to 280 mmol/L) would be incompatible with survival. The permissible fluctuation differs enormously between variables, and sensor resolution must match it.


### 模型 2：負反饋迴路——誤差驅動校正

- **學者**：Wiener 1948 把控制論（cybernetics）系統化；
  其反饋概念隨後被生理學家廣泛用於描述內分泌與自主神經調節。

  **Scholar**: Wiener (1948) systematised cybernetics; its feedback concepts were subsequently widely used by physiologists to describe endocrine and autonomic nervous regulation.

- **機制**：感測器量度受控變量，與設定點比較產生誤差訊號，
  整合中心把誤差翻譯成指令，效應器執行校正，校正結果再被感測，
  形成閉環。誤差越大，校正通常越強。

  **Mechanism**: A sensor measures the controlled variable and compares it with the set point to produce an error signal; the integrating centre translates the error into a command, the effector carries out the correction, and the result of the correction is sensed again, forming a closed loop. The larger the error, the stronger the correction usually is.

- **BME 應用**：人工胰臟就是把這條迴路外置化：CGM 是感測器，
  演算法是整合中心，胰島素泵是效應器，病人是受控對象。

  **BME application**: The artificial pancreas externalises this loop: the CGM is the sensor, the algorithm is the integrating centre, the insulin pump is the effector, and the patient is the controlled plant.

- **具體數字**：若迴路增益為 9，擾動造成的穩態誤差只剩原來的
  1/(1+9) = 10%。增益太低校正不足，增益太高加延遲則會震盪。

  **Concrete numbers**: If the loop gain is 9, the steady-state error caused by a disturbance is only 1/(1+9) = 10% of the original. Gain that is too low gives insufficient correction, while gain that is too high combined with delay causes oscillation.


### 模型 3：膜電位是離子梯度與選擇性通透的折衷

- **學者**：Goldman 1943 與 Hodgkin 1949 分別發展出
  描述多離子膜電位的方程式框架。

  **Scholars**: Goldman (1943) and Hodgkin (1949) each developed equation frameworks describing the membrane potential with multiple ions.

- **機制**：鈉鉀泵（Na⁺/K⁺-ATPase）以 3 個鈉出、2 個鉀入的比例
  維持梯度；靜息時膜對鉀通透性最高，所以膜電位被拉向鉀平衡電位
  約 −90 mV，但因少量鈉漏入，實際約 −70 mV。

  **Mechanism**: The sodium–potassium pump (Na⁺/K⁺-ATPase) maintains the gradients at a ratio of 3 sodium ions out to 2 potassium ions in; at rest the membrane is most permeable to potassium, so the membrane potential is pulled towards the potassium equilibrium potential of about −90 mV, but because a small amount of sodium leaks in, it is actually about −70 mV.

- **BME 應用**：心電圖、腦電圖、肌電圖量到的都是大量細胞膜電位
  同步變化在體表形成的電場；電極設計與訊號放大都由此出發。

  **BME application**: The electrocardiogram, electroencephalogram, and electromyogram all measure the electric fields formed at the body surface by synchronous changes in the membrane potentials of large numbers of cells; electrode design and signal amplification both start from this.

- **具體數字**：細胞內鉀約 140 mmol/L、細胞外約 4 mmol/L；
  細胞外鈉約 145 mmol/L、細胞內約 12 mmol/L。
  梯度方向相反，通透性決定誰說了算。

  **Concrete numbers**: Intracellular potassium is about 140 mmol/L and extracellular potassium about 4 mmol/L; extracellular sodium is about 145 mmol/L and intracellular sodium about 12 mmol/L. The gradients point in opposite directions, and permeability decides which one has the final say.


### 模型 4：動作電位是正反饋與負反饋的接力

- **學者**：Hodgkin 1952 與 Huxley 1952 以烏賊巨大軸突的
  電壓鉗實驗建立定量模型，至今仍是計算神經科學的基石。

  **Scholars**: Hodgkin (1952) and Huxley (1952) built a quantitative model from voltage-clamp experiments on the squid giant axon, which remains a cornerstone of computational neuroscience today.

- **機制**：去極化打開電壓門控鈉通道，鈉流入造成更大去極化——
  這是正反饋，解釋上升相的爆發性與全有全無特性；
  隨後鈉通道失活、鉀通道打開，鉀流出使膜復極化——這是負反饋接力。

  **Mechanism**: Depolarisation opens voltage-gated sodium channels, and sodium influx causes further depolarisation — this is positive feedback, explaining the explosiveness and all-or-none character of the upstroke; sodium channels then inactivate and potassium channels open, and potassium efflux repolarises the membrane — this is the negative-feedback relay.

- **BME 應用**：心律調節器、深部腦刺激、神經義肢的刺激參數
  （脈寬、幅度、頻率）都受閾值與不應期約束。

  **BME application**: The stimulation parameters (pulse width, amplitude, and frequency) of pacemakers, deep brain stimulation, and neural prostheses are all constrained by threshold and the refractory period.

- **具體數字**：典型神經動作電位由 −70 mV 衝至約 +30 mV，
  全程約 1–2 ms；絕對不應期約 1 ms，限制最高發放頻率約 500–1000 Hz。

  **Concrete numbers**: A typical nerve action potential surges from −70 mV to about +30 mV over about 1–2 ms in total; the absolute refractory period is about 1 ms, limiting the maximum firing frequency to about 500–1000 Hz.


### 模型 5：血糖調節是雙激素推拉系統

- **學者**：Banting 1922 與同事成功分離胰島素並用於治療糖尿病；
  Bergman 1979 提出葡萄糖—胰島素最小模型（minimal model），
  使胰島素敏感度可以由靜脈葡萄糖耐量試驗定量估計。

  **Scholars**: Banting (1922) and colleagues successfully isolated insulin and used it to treat diabetes; Bergman (1979) proposed the glucose–insulin minimal model, allowing insulin sensitivity to be estimated quantitatively from an intravenous glucose tolerance test.

- **機制**：餐後血糖升，胰臟 β 細胞分泌胰島素，促進肌肉與脂肪
  經 GLUT4 攝取葡萄糖、促進肝醣合成、抑制肝臟葡萄糖輸出；
  空腹血糖降，α 細胞分泌升糖素，促進肝醣分解與糖質新生。
  兩種激素一推一拉，比單一激素更能雙向快速校正。

  **Mechanism**: After a meal, blood glucose rises and pancreatic β cells secrete insulin, promoting glucose uptake by muscle and fat via GLUT4, promoting glycogen synthesis, and suppressing hepatic glucose output; during fasting, blood glucose falls and α cells secrete glucagon, promoting glycogen breakdown and gluconeogenesis. The two hormones push and pull, correcting rapidly in both directions better than a single hormone could.

- **BME 應用**：CGM 演算法、胰島素劑量計算、糖尿病風險模型
  都建立在這套推拉動力學之上。

  **BME application**: CGM algorithms, insulin dose calculations, and diabetes risk models are all built on this push–pull dynamics.

- **具體數字**：正常空腹血糖 4.4–6.1 mmol/L（80–110 mg/dL）；
  餐後 2 小時應低於 7.8 mmol/L（140 mg/dL）；
  HbA1c 正常低於 5.7%，糖尿病診斷門檻為 6.5% 或以上。

  **Concrete numbers**: Normal fasting blood glucose is 4.4–6.1 mmol/L (80–110 mg/dL); two hours after a meal it should be below 7.8 mmol/L (140 mg/dL); normal HbA1c is below 5.7%, and the diagnostic threshold for diabetes is 6.5% or above.


```mermaid
mindmap
  root((Homeostasis 穩態))
    Sensing 感測
      Receptor 受體
      Sensor 感測器
    Control 控制
      Set point 設定點
      Negative feedback 負反饋
    Action 行動
      Effector 效應器
      Hormone 激素
    Excitable tissue 可興奮組織
      Action potential 動作電位
      Refractory period 不應期
```

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：設定點是真實存在的目標，還是湧現的平衡？

- **甲方（設定點論）**：下視丘等整合中心內有可辨識的神經元群
  編碼目標溫度或目標血糖，發燒時設定點被前列腺素上調，
  病人因此發抖產熱——這證明設定點可被獨立操控。

  **Side A (set-point view)**: Within integrating centres such as the hypothalamus there are identifiable neuronal populations encoding a target temperature or target blood glucose; during fever the set point is raised by prostaglandins and the patient therefore shivers to generate heat — proving that the set point can be manipulated independently.

- **乙方（平衡論）**：許多所謂設定點只是多條反饋曲線相交的平衡點，
  並無單一神經元「知道」目標值；改變任一條曲線的斜率，
  平衡點就會移動，外觀上像設定點改變。

  **Side B (balance view)**: Many so-called set points are merely the equilibrium points where several feedback curves intersect, and no single neuron knows the target value; changing the slope of any one curve moves the equilibrium point, which outwardly looks like a change in set point.

- **含意**：設計閉環醫療裝置時，若相信設定點論，會把目標值寫死；
  若相信平衡論，則要容許目標隨生理狀態（運動、感染、晝夜）漂移，
  演算法需具備自適應能力。

  **Implication**: When designing closed-loop medical devices, believing the set-point view leads to hard-coding the target value, whereas believing the balance view requires allowing the target to drift with physiological state (exercise, infection, circadian rhythm), so the algorithm needs adaptive capability.


### 分歧 2：二型糖尿病的主因是胰島素抵抗還是 β 細胞衰竭？

- **甲方（抵抗優先）**：DeFronzo 2009 總結證據指出，
  肌肉與肝臟的胰島素抵抗在血糖升高前多年已存在，
  β 細胞先代償性多分泌，最後不勝負荷才衰竭。

  **Side A (resistance first)**: DeFronzo (2009) summarised evidence showing that insulin resistance in muscle and liver exists for many years before blood glucose rises; β cells first secrete more in compensation and only fail when they can no longer bear the load.

- **乙方（β 細胞優先）**：部分族群體重不高卻患二型糖尿病，
  顯示胰島素分泌能力先天較弱；沒有 β 細胞功能不足，
  單靠抵抗只會造成高胰島素血症而非高血糖。

  **Side B (β cell first)**: Some populations develop type 2 diabetes without being overweight, showing that their insulin secretory capacity is innately weaker; without β-cell insufficiency, resistance alone would cause only hyperinsulinaemia rather than hyperglycaemia.

- **含意**：治療次序不同：抵抗優先者先用二甲雙胍與減重改善敏感度；
  β 細胞優先者可能更早需要促泌劑或胰島素。現代共識是兩者並存、
  比例因人而異，精準醫療要先分型再用藥。

  **Implication**: The treatment sequence differs: those who put resistance first use metformin and weight loss to improve sensitivity, while those who put the β cell first may need secretagogues or insulin earlier. The modern consensus is that both coexist in proportions that vary between individuals, and precision medicine should classify the type before prescribing.


### 分歧 3：Hodgkin–Huxley 模型應追求生物真實還是計算效率？

- **甲方（生物物理派）**：每個門控變量都對應真實通道動力學，
  模型才能預測藥物阻斷、突變或溫度改變的後果，
  對心臟與神經藥物開發不可或缺。

  **Side A (biophysical school)**: Each gating variable corresponds to real channel kinetics, so only then can the model predict the consequences of drug blockade, mutation, or temperature change, making it indispensable for cardiac and neural drug development.

- **乙方（簡化派）**：大規模網絡模擬中，逐個通道計算成本太高；
  FitzHugh 1961 等簡化模型以兩個變量重現興奮性，
  在研究同步與波傳播時已足夠。

  **Side B (simplification school)**: In large-scale network simulations, computing channel by channel is too costly; simplified models such as that of FitzHugh (1961) reproduce excitability with two variables and are sufficient for studying synchronisation and wave propagation.

- **含意**：BME 選模型要先問用途：設計刺激電極或評估通道藥物，
  用生物物理模型；模擬全腦網絡或即時控制，用簡化模型換速度。

  **Implication**: In BME, model choice starts with purpose: use a biophysical model to design stimulation electrodes or evaluate channel drugs, and use a simplified model for speed when simulating whole-brain networks or real-time control.


## 10 個深度問題 Ten Deep Questions

1. 為甚麼靜息膜電位是 −70 mV 而不是鉀平衡電位的 −90 mV？
   哪個離子的少量通透造成這 20 mV 差距？

   Why is the resting membrane potential −70 mV rather than the potassium equilibrium potential of −90 mV? The small permeability of which ion causes this 20 mV difference?

2. 動作電位的上升相是正反饋，為甚麼它不會無限放大下去？
   哪兩個機制先後煞停？

   The upstroke of the action potential is positive feedback, so why does it not amplify indefinitely? Which two mechanisms brake it in succession?

3. 絕對不應期如何同時保證動作電位單向傳播與限制最高發放頻率？
   用數字估算上限。

   How does the absolute refractory period simultaneously guarantee unidirectional propagation of the action potential and limit the maximum firing frequency? Estimate the upper limit with numbers.

4. 若細胞外鉀由 4 mmol/L 升至 8 mmol/L，靜息電位與興奮性
   各會如何變化？為甚麼高鉀血症危險？

   If extracellular potassium rises from 4 mmol/L to 8 mmol/L, how do the resting potential and excitability each change? Why is hyperkalaemia dangerous?

5. 負反饋迴路增益提高為甚麼不一定更好？延遲與增益如何聯手造成震盪？

   Why is raising the gain of a negative feedback loop not necessarily better? How do delay and gain team up to cause oscillation?

6. 二型糖尿病病人胰島素水平可以高於常人，血糖卻仍然高，
   用反饋迴路語言解釋這並不矛盾。

   A patient with type 2 diabetes can have insulin levels higher than normal yet still have high blood glucose; explain in feedback-loop language why this is not contradictory.

7. HbA1c 8.5% 對應的平均血糖約是多少？為甚麼它比單次空腹血糖
   更能反映長期控制？

   What average blood glucose does an HbA1c of 8.5% correspond to? Why does it reflect long-term control better than a single fasting glucose measurement?

8. 二甲雙胍主要作用在肝臟而非肌肉，為甚麼仍能降低空腹血糖？
   空腹血糖的來源是甚麼？

   Metformin acts mainly on the liver rather than muscle, so why can it still lower fasting blood glucose? What is the source of fasting blood glucose?

9. CGM 量度的是組織間液而非血液葡萄糖，這帶來甚麼延遲與誤差？
   閉環演算法如何補償？

   A CGM measures interstitial fluid rather than blood glucose; what delay and error does this introduce? How does a closed-loop algorithm compensate?

10. 心律調節器與人工胰臟都是閉環裝置，但控制週期相差幾個數量級，
    為甚麼？各自的感測與致動延遲是多少？

    Pacemakers and artificial pancreases are both closed-loop devices, yet their control cycles differ by several orders of magnitude; why? What are their respective sensing and actuation delays?


## Deliverable 1: Action Potential Simulation Report 動作電位模擬報告

### Description 說明

撰寫一份完整的 Hodgkin–Huxley 動作電位模擬實驗報告。
報告必須展示你理解模型每一項的生理意義，而不只是貼上模擬截圖。

Write a complete Hodgkin–Huxley action potential simulation laboratory report. The report must show that you understand the physiological meaning of every term in the model, not merely paste in simulation screenshots.


### Report Structure 報告結構

1. **Abstract（摘要）**：關鍵發現與意義，200 字內。

   **Abstract**: Key findings and significance, within 200 words.

2. **Introduction（引言）**：歷史背景（Hodgkin 與 Huxley 1939–1952 年的工作）、
   模擬目標、研究問題。

   **Introduction**: Historical background (the work of Hodgkin and Huxley from 1939–1952), simulation objectives, and research questions.

3. **Methods（方法）**：HH 模型方程式、參數表、數值方法
   （如歐拉法或 Runge–Kutta，步長須交代，建議 0.01 ms 或更小）。

   **Methods**: The HH model equations, a parameter table, and the numerical method (such as the Euler method or Runge–Kutta; the step size must be stated, with 0.01 ms or smaller recommended).

4. **Results（結果）**：動作電位波形、門控變量 m/h/n 動態、
   鈉鉀離子電流、不應期量測。

   **Results**: The action potential waveform, the dynamics of the gating variables m/h/n, sodium and potassium ion currents, and refractory period measurement.

5. **Discussion（討論）**：與實驗數據比較、模型限制、臨床應用。

   **Discussion**: Comparison with experimental data, model limitations, and clinical applications.

6. **Conclusion（結論）**：回應引言的研究問題。

   **Conclusion**: Answers to the research questions posed in the introduction.

7. **References（參考文獻）**：APA 格式，至少 5 篇同行評審來源。

   **References**: APA format, at least 5 peer-reviewed sources.


### Technical Requirements 技術要求

- Length 篇幅：2000–3000 words。

  Length: 2000–3000 words.

- Figures 圖表：至少 4 幅，全部來自自己的模擬輸出，並附圖注說明參數。

  Figures: at least 4, all from your own simulation output, with captions explaining the parameters.

- References 參考文獻：最少 5 篇同行評審來源。

  References: at least 5 peer-reviewed sources.

- 每幅圖必須標明軸單位：電位 mV、時間 ms、電流密度 µA/cm²。

  Every figure must label axis units: potential in mV, time in ms, and current density in µA/cm².

- 必須報告閾值刺激強度與不應期量測方法，不能只給波形圖。

  The threshold stimulus intensity and the method for measuring the refractory period must be reported; a waveform plot alone is not enough.


### Submission Format 提交格式

- PDF：`W05_AP_simulation_report.pdf`

```mermaid
flowchart TD
    A[Stimulus current 刺激電流] --> B[Membrane depolarises 去極化]
    B --> C[Threshold reached 達閾值]
    C --> D[Sodium channels open 鈉通道打開]
    D --> E[Rapid upstroke 快速上升]
    E --> F[Sodium inactivation 鈉通道失活]
    F --> G[Potassium efflux 鉀外流]
    G --> H[Repolarisation 復極化]
    H --> I[Refractory period 不應期]
    I --> A
```

## Deliverable 2: Homeostasis Case Study — Blood Glucose Regulation 血糖調節案例

### Case Study: Type 2 Diabetes Mellitus 二型糖尿病病例

**Patient Presentation 病人陳述**：Mr. Chen，58 歲男性。

**Patient Presentation**: Mr. Chen, a 58-year-old man.


- 主訴：疲倦、口渴加劇、頻尿，持續 2 個月。

  Chief complaint: fatigue, increased thirst, and frequent urination, lasting 2 months.

- 既往史：高血壓（受控）、肥胖（BMI 32）。

  Past history: hypertension (controlled) and obesity (BMI 32).

- 家族史：父親患二型糖尿病。

  Family history: his father has type 2 diabetes.

- 空腹血糖：180 mg/dL（正常低於 100 mg/dL），即 10.0 mmol/L。

  Fasting blood glucose: 180 mg/dL (normally below 100 mg/dL), that is, 10.0 mmol/L.

- HbA1c：8.5%（正常低於 5.7%）。

  HbA1c: 8.5% (normally below 5.7%).


### Questions 題目

#### Question 1: Normal Glucose Homeostasis（15 分）

解釋正常血糖穩態如何維持，包括胰島素與升糖素的角色、
目標組織（肝、肌肉、脂肪）、受調控的關鍵酶、反饋機制。

Explain how normal blood glucose homeostasis is maintained, including the roles of insulin and glucagon, the target tissues (liver, muscle, and fat), the key enzymes regulated, and the feedback mechanisms.


#### Question 2: Pathophysiology of Type 2 DM（20 分）

用穩態概念解釋二型糖尿病出了甚麼問題：胰島素抵抗與 β 細胞功能障礙
各佔甚麼位置？負反饋迴路哪一環受損？
為甚麼胰島素水平高，血糖仍然高？

Use homeostasis concepts to explain what has gone wrong in type 2 diabetes: what roles do insulin resistance and β-cell dysfunction each play? Which link of the negative feedback loop is damaged? Why is blood glucose still high when insulin levels are high?


#### Question 3: Treatment Rationale（25 分）

醫生處方二甲雙胍（metformin）500 mg，每日兩次。解釋其作用機制、
如何針對病理生理、為甚麼生活方式改變（飲食加運動）同樣必要、
預期 HbA1c 下降幅度。

The doctor prescribes metformin 500 mg twice daily. Explain its mechanism of action, how it targets the pathophysiology, why lifestyle changes (diet plus exercise) are equally necessary, and the expected magnitude of the HbA1c reduction.


#### Question 4: Complication Risk Assessment（20 分）

Mr. Chen 同時面臨微血管與大血管併發症風險。
列出並解釋主要併發症、受影響的穩態系統、建議監測項目。

Mr. Chen faces both microvascular and macrovascular complication risks. List and explain the major complications, the homeostatic systems affected, and the recommended monitoring items.


#### Question 5: Integration Essay（20 分）

連繫 Week 4（細胞生物學）與 Week 5（穩態）概念：
高血糖如何影響細胞功能？糖尿病中膜運輸有何變化？
這與臨床表現有何關係？

Connect the concepts of Week 4 (cell biology) and Week 5 (homeostasis): how does hyperglycaemia affect cell function? What changes occur in membrane transport in diabetes? How does this relate to the clinical presentation?


### Answer Key 參考答案要點

**Q1 正常血糖穩態**：

**Q1 Normal blood glucose homeostasis**:


- 胰島素（β 細胞分泌，合成代謝激素）：促進 GLUT4 轉位至細胞膜、
  增加葡萄糖攝取、促進肝與肌肉肝醣合成、抑制肝糖質新生、
  促進脂肪組織脂質合成。

  Insulin (secreted by β cells, an anabolic hormone): promotes GLUT4 translocation to the cell membrane, increases glucose uptake, promotes glycogen synthesis in liver and muscle, suppresses hepatic gluconeogenesis, and promotes lipid synthesis in adipose tissue.

- 升糖素（α 細胞分泌，分解代謝激素）：促進肝醣分解、
  促進糖質新生、抑制肝醣合成。

  Glucagon (secreted by α cells, a catabolic hormone): promotes glycogen breakdown, promotes gluconeogenesis, and suppresses glycogen synthesis.

- 設定點：空腹約 5 mmol/L（90 mg/dL）；正常範圍 4.4–6.1 mmol/L。

  Set point: fasting about 5 mmol/L (90 mg/dL); normal range 4.4–6.1 mmol/L.


**Q2 二型糖尿病病理生理**：

**Q2 Pathophysiology of type 2 diabetes**:


- 正常迴路：血糖升 → β 細胞感測 → 胰島素升 → 血糖降 → 負反饋關閉分泌。

  Normal loop: blood glucose rises, β cells sense it, insulin rises, blood glucose falls, and negative feedback switches off secretion.

- 胰島素抵抗（主要缺陷）：胰島素受體訊號減弱、GLUT4 轉位減少、
  即使胰島素正常，葡萄糖攝取仍不足。

  Insulin resistance (the main defect): insulin receptor signalling weakens and GLUT4 translocation decreases, so glucose uptake remains insufficient even when insulin is normal.

- 代償性高胰島素血症：β 細胞加倍分泌試圖克服抵抗。

  Compensatory hyperinsulinaemia: β cells double their secretion in an attempt to overcome the resistance.

- β 細胞衰竭（次要缺陷）：長期過勞加糖毒性，分泌下降、細胞凋亡。

  β-cell failure (the secondary defect): prolonged overwork plus glucotoxicity cause secretion to fall and apoptosis to occur.

- 結果：高胰島素與高血糖並存——迴路不是斷了，而是效應器不聽話。

  Result: high insulin and high blood glucose coexist — the loop is not broken; the effector simply does not obey.


**Q3 治療理據**：

**Q3 Treatment rationale**:


- 二甲雙胍激活 AMPK，主要抑制肝臟糖質新生（減少肝葡萄糖輸出），
  次要改善周邊胰島素敏感度、輕微減少腸道葡萄糖吸收；
  體重中性或輕微下降，不引起低血糖。

  Metformin activates AMPK and mainly suppresses hepatic gluconeogenesis (reducing hepatic glucose output), secondarily improves peripheral insulin sensitivity and slightly reduces intestinal glucose absorption; it is weight-neutral or causes slight weight loss and does not cause hypoglycaemia.

- 預期 HbA1c 下降 1.0–1.5 個百分點，即由 8.5% 降至約 7.0–7.5%。

  The expected HbA1c reduction is 1.0–1.5 percentage points, that is, from 8.5% down to about 7.0–7.5%.

- 生活方式：減重 5–7% 可再降 HbA1c 約 0.5–1.0 個百分點；
  運動增加 GLUT4 表達與胰島素敏感度，效果與藥物互補。

  Lifestyle: losing 5–7% of body weight can lower HbA1c by a further 0.5–1.0 percentage points; exercise increases GLUT4 expression and insulin sensitivity, complementing the drug effect.


**Q4 併發症風險**：

**Q4 Complication risks**:


- 微血管：視網膜病變（致盲主因之一）、腎病變（蛋白尿至腎衰竭）、
  周邊神經病變（麻痺、足部潰瘍）。

  Microvascular: retinopathy (one of the leading causes of blindness), nephropathy (proteinuria progressing to renal failure), and peripheral neuropathy (numbness and foot ulcers).

- 大血管：冠心病、中風、周邊動脈疾病——心血管事件是主要死因。

  Macrovascular: coronary heart disease, stroke, and peripheral arterial disease — cardiovascular events are the leading cause of death.

- 受影響系統：血管內皮穩態、腎臟濾過、神經傳導、傷口癒合。

  Systems affected: vascular endothelial homeostasis, renal filtration, nerve conduction, and wound healing.

- 監測：HbA1c 每 3–6 個月、血壓、血脂、尿白蛋白肌酐比、
  眼底檢查、足部檢查。

  Monitoring: HbA1c every 3–6 months, blood pressure, blood lipids, urine albumin-to-creatinine ratio, fundus examination, and foot examination.


**Q5 整合論述要點**：

**Q5 Key points for the integration essay**:


- 高血糖使細胞經多元醇途徑產生山梨醇，滲透壓改變傷及晶狀體與神經；
  晚期糖化終產物（AGE）交聯蛋白，令血管壁僵硬。

  Hyperglycaemia makes cells produce sorbitol via the polyol pathway, and the resulting osmotic change injures the lens and nerves; advanced glycation end products (AGE) cross-link proteins, stiffening vessel walls.

- GLUT4 轉位受損是膜運輸層面的核心病變；與此同時，
  不依賴胰島素的組織（如神經、腎小球）被迫攝取過多葡萄糖而受損。

  Impaired GLUT4 translocation is the core lesion at the membrane-transport level; at the same time, insulin-independent tissues (such as nerves and glomeruli) are forced to take up excess glucose and are damaged.

- 口渴與頻尿來自滲透性利尿：血糖超過腎糖閾（約 10 mmol/L），
  葡萄糖漏入尿液帶走水分——這正是 Mr. Chen 空腹 10.0 mmol/L 的臨床後果。

  Thirst and frequent urination come from osmotic diuresis: when blood glucose exceeds the renal glucose threshold (about 10 mmol/L), glucose leaks into the urine and carries water away — precisely the clinical consequence of Mr. Chen's fasting level of 10.0 mmol/L.


```mermaid
sequenceDiagram
    participant Meal as Meal 進食
    participant Blood as Blood glucose 血糖
    participant Beta as Beta cell 胰島貝他細胞
    participant Tissue as Muscle and liver 肌肉與肝
    Meal->>Blood: Glucose rises 血糖上升
    Blood->>Beta: Sensed by GLUT2 感測
    Beta->>Tissue: Insulin released 分泌胰島素
    Tissue->>Blood: Uptake increases 攝取增加
    Blood->>Beta: Glucose falls 血糖下降
    Beta->>Beta: Secretion stops 停止分泌
```

## Deliverable 3: Negative Feedback Loop Diagram 負反饋迴路圖

### Description 說明

為以下其中一個系統繪製負反饋迴路圖：

Draw a negative feedback loop diagram for one of the following systems:


1. 血糖調節（blood glucose regulation）

   Blood glucose regulation.

2. 體溫調節（body temperature regulation）

   Body temperature regulation.

3. 血壓調節（blood pressure regulation）

   Blood pressure regulation.

4. 甲狀腺激素調節（thyroid hormone regulation）

   Thyroid hormone regulation.


### Requirements 要求

- 格式：數碼（Miro、PowerPoint 或手繪掃描均可）。

  Format: digital (Miro, PowerPoint, or a scanned hand drawing are all acceptable).

- 必須包含全部組件：刺激（stimulus）、受體或感測器（receptor/sensor）、
  整合中心（integrating center）、效應器（effector）、
  反應（response）、負反饋箭頭（negative feedback arrow）。

  It must include all components: stimulus, receptor/sensor, integrating center, effector, response, and a negative feedback arrow.

- 標明具體數值：設定點與正常範圍。

  State concrete values: the set point and the normal range.

- 不同組件以顏色區分。

  Distinguish the different components by colour.

- 加入一項 BME 臨床應用（如人工胰臟、植入式血壓感測器）。

  Add one BME clinical application (such as an artificial pancreas or an implantable blood pressure sensor).


### Evaluation Criteria 評分準則

| 組件 Component | 分數 Points | 說明 Description |
|---|---|---|
| 完整性 Completeness | 20 | 六個組件齊全 |
| 準確性 Accuracy | 30 | 科學正確，數值無誤 |
| 清晰度 Clarity | 20 | 視覺層次清楚 |
| 臨床相關性 Clinical relevance | 15 | 包含 BME 應用 |
| 創意 Creativity | 15 | 視覺吸引力與組織 |

```mermaid
graph LR
    S[Stimulus 刺激] --> R[Receptor 感測器]
    R --> C[Integrating center 整合中心]
    C --> E[Effector 效應器]
    E --> P[Response 反應]
    P --> S
    P -.->|Negative feedback 負反饋| C
```

## Deep Dive 1 靜息膜電位與 Nernst 方程

單一離子的平衡電位由 Nernst 方程給出：化學梯度推離子向一邊，
電場把它拉回，兩者平衡時的電位就是該離子的平衡電位。

The equilibrium potential of a single ion is given by the Nernst equation: the chemical gradient pushes the ion to one side and the electric field pulls it back, and the potential at which the two balance is that ion's equilibrium potential.


$$E_{ion} = \frac{RT}{zF} \ln \frac{[ion]_{out}}{[ion]_{in}}$$

其中 R 是氣體常數，T 是絕對溫度（310 K），z 是離子價數，
F 是法拉第常數。37 °C 時換成以 10 為底，係數約為 61.5 mV。

Here R is the gas constant, T is the absolute temperature (310 K), z is the ion valence, and F is the Faraday constant. At 37 °C, converting to base 10 gives a coefficient of about 61.5 mV.


**數值例**：鉀離子細胞外 4 mmol/L、細胞內 140 mmol/L，
E_K = 61.5 × log10(4/140) = 61.5 × (−1.544) ≈ −95 mV
（教科書常引約 −90 mV，差異來自濃度取值）。
鈉離子細胞外 145、細胞內 12，
E_Na = 61.5 × log10(145/12) ≈ +66 mV。
靜息電位 −70 mV 靠近 E_K 而遠離 E_Na，
因為靜息時鉀通透性約為鈉的 20–40 倍。

**Numerical example**: For potassium, with 4 mmol/L outside the cell and 140 mmol/L inside, E_K = 61.5 × log10(4/140) = 61.5 × (−1.544) ≈ −95 mV (textbooks often quote about −90 mV; the difference comes from the concentration values chosen). For sodium, with 145 outside and 12 inside, E_Na = 61.5 × log10(145/12) ≈ +66 mV. The resting potential of −70 mV lies close to E_K and far from E_Na because at rest potassium permeability is about 20–40 times that of sodium.


**真實案例**：腎衰竭病人高鉀血症，細胞外鉀升至 7–8 mmol/L，
E_K 升至約 −80 至 −76 mV，靜息電位去極化，
心肌細胞先變得易興奮、繼而因鈉通道失活而傳導阻滯，
心電圖出現高尖 T 波，嚴重時心搏停止——這是急症室必須即時處理
高鉀血症的原因，也是血液透析機要精確控制透析液鉀濃度的原因。

**Real case**: In a renal failure patient with hyperkalaemia, extracellular potassium rises to 7–8 mmol/L and E_K rises to about −80 to −76 mV; the resting potential depolarises, cardiac muscle cells first become more excitable and then suffer conduction block through sodium channel inactivation, the electrocardiogram shows tall peaked T waves, and in severe cases cardiac arrest occurs — which is why hyperkalaemia must be treated immediately in the emergency department and why haemodialysis machines must control the potassium concentration of the dialysate precisely.


## Deep Dive 2 Hodgkin–Huxley 方程與門控變量

Hodgkin 1952 與 Huxley 1952 把膜看成電容與三條離子電流支路並聯：

Hodgkin (1952) and Huxley (1952) viewed the membrane as a capacitor in parallel with three ion-current branches:


$$C_m \frac{dV}{dt} = I_{stim} - \bar{g}_{Na} m^3 h (V - E_{Na}) - \bar{g}_{K} n^4 (V - E_K) - g_L (V - E_L)$$

其中 C_m 是膜電容（約 1 µF/cm²），m 是鈉激活門控（快開），
h 是鈉失活門控（慢關），n 是鉀激活門控（慢開），
g 上橫線代表最大電導。m 的三次方與 n 的四次方來自實驗擬合，
後來被理解為通道有多個亞基須同時開啟。

Here C_m is the membrane capacitance (about 1 µF/cm²), m is the sodium activation gate (opens fast), h is the sodium inactivation gate (closes slowly), n is the potassium activation gate (opens slowly), and the bar over g denotes maximum conductance. The cube of m and the fourth power of n came from experimental fitting and were later understood as reflecting multiple channel subunits that must open simultaneously.


**數值例**：若刺激電流把膜由 −70 mV 推至閾值約 −55 mV，
m 在 0.1 ms 內由約 0.05 升至接近 1，鈉電導暴增，
dV/dt 可達數百 mV/ms，膜電位衝向 E_Na 方向至約 +30 mV
（未達 +66 mV，因為 h 已開始關閉、n 已開始打開）。
模擬時步長取 0.01 ms，1 ms 上升相約有 100 步，足夠解析。

**Numerical example**: If the stimulus current pushes the membrane from −70 mV to a threshold of about −55 mV, m rises within 0.1 ms from about 0.05 to close to 1, sodium conductance surges, dV/dt can reach several hundred mV/ms, and the membrane potential rushes towards E_Na to about +30 mV (not reaching +66 mV, because h has already begun to close and n has already begun to open). Taking a simulation step of 0.01 ms gives about 100 steps in a 1 ms upstroke, which is enough to resolve it.


**真實案例**：局部麻醉藥（如利多卡因）阻斷電壓門控鈉通道，
等於把模型中的最大鈉電導調低；河豚毒素（tetrodotoxin）同理，
奈摩爾濃度已可阻斷。藥物開發中用 HH 類模型預測阻斷劑
對心肌動作電位時程的影響，可篩走致心律失常的化合物。

**Real case**: Local anaesthetics (such as lidocaine) block voltage-gated sodium channels, equivalent to turning down the maximum sodium conductance in the model; tetrodotoxin does the same and can block at nanomolar concentrations. In drug development, HH-type models are used to predict the effect of blockers on cardiac action potential duration, screening out compounds that would cause arrhythmia.


```mermaid
stateDiagram-v2
    [*] --> Resting 靜息
    Resting --> Depolarising 去極化中: stimulus 刺激
    Depolarising --> Peak 峰值: sodium influx 鈉流入
    Peak --> Repolarising 復極化中: potassium efflux 鉀流出
    Repolarising --> Refractory 不應期
    Refractory --> Resting: recovery 恢復
```

## Deep Dive 3 反饋增益、延遲與震盪

線性化負反饋迴路的穩態誤差由增益決定：

The steady-state error of a linearised negative feedback loop is determined by the gain:


$$e_{ss} = \frac{d}{1 + L}$$

其中 d 是擾動大小，L 是迴路增益（loop gain）。
**數值例**：進食相當於把血糖擾動 +6 mmol/L；
若迴路增益 L = 5，穩態誤差只剩 6/6 = 1 mmol/L；
若胰島素抵抗使有效增益跌至 L = 1，誤差變成 3 mmol/L，
餐後血糖長期偏高——這正是二型糖尿病的控制論表述。

Here d is the size of the disturbance and L is the loop gain. **Numerical example**: Eating is equivalent to disturbing blood glucose by +6 mmol/L; if the loop gain L = 5, the steady-state error is only 6/6 = 1 mmol/L; if insulin resistance drops the effective gain to L = 1, the error becomes 3 mmol/L and postprandial blood glucose stays high — which is exactly the cybernetic statement of type 2 diabetes.


但增益不是越高越好。感測與致動都有延遲：CGM 延遲約 5–15 分鐘，
皮下胰島素起效約 15–30 分鐘。若控制器增益過高，
它會在看到效果之前再加碼，血糖衝過頭變低血糖，
然後反向修正，形成震盪。人工胰臟演算法因此普遍採用
模型預測控制（model predictive control），預先模擬未來數小時
再決定劑量，而不是簡單的比例控制。

But higher gain is not always better. Sensing and actuation both involve delay: CGM delay is about 5–15 minutes, and subcutaneous insulin takes about 15–30 minutes to start working. If the controller gain is too high, it adds more before seeing the effect, blood glucose overshoots into hypoglycaemia, then corrects in the opposite direction, forming oscillation. Artificial pancreas algorithms therefore generally use model predictive control, simulating the next few hours in advance before deciding the dose, rather than simple proportional control.


**真實案例**：早期閉環試驗中，激進的 PID 參數曾造成餐後
先高後低的血糖擺盪；現代系統加入胰島素作用曲線模型與
安全約束（預測低血糖即暫停輸注）後，夜間低血糖大幅減少。

**Real case**: In early closed-loop trials, aggressive PID parameters once caused postprandial blood glucose to swing first high and then low; after modern systems added insulin action curve models and safety constraints (suspending infusion when hypoglycaemia is predicted), nocturnal hypoglycaemia decreased greatly.


## Deep Dive 4 HbA1c 與平均血糖的換算

HbA1c 是血紅蛋白被葡萄糖非酶糖化的比例，
紅血球壽命約 120 天，所以它積分了過去 2–3 個月的血糖暴露。
估計平均血糖（estimated average glucose, eAG）的經驗關係為：

HbA1c is the proportion of haemoglobin glycated non-enzymatically by glucose; red blood cells live about 120 days, so it integrates blood glucose exposure over the past 2–3 months. The empirical relation for estimated average glucose (eAG) is:


$$eAG\ (mg/dL) = 28.7 \times HbA1c\ (\%) - 46.7$$

**數值例**：Mr. Chen 的 HbA1c 為 8.5%，
eAG = 28.7 × 8.5 − 46.7 = 243.95 − 46.7 ≈ 197 mg/dL，
即約 10.9 mmol/L。這比他的空腹血糖 180 mg/dL 還高，
說明餐後血糖峰值把平均拉高，單看空腹會低估病情。
若治療把 HbA1c 降至 7.0%，eAG 約為 154 mg/dL（8.6 mmol/L）；
降至 6.5% 則約 140 mg/dL（7.8 mmol/L）。

**Numerical example**: Mr. Chen's HbA1c is 8.5%, so eAG = 28.7 × 8.5 − 46.7 = 243.95 − 46.7 ≈ 197 mg/dL, that is, about 10.9 mmol/L. This is higher than his fasting glucose of 180 mg/dL, showing that postprandial glucose peaks pull the average up and that looking at fasting glucose alone underestimates the condition. If treatment lowers HbA1c to 7.0%, eAG is about 154 mg/dL (8.6 mmol/L); lowering it to 6.5% gives about 140 mg/dL (7.8 mmol/L).


**真實案例**：貧血、血紅蛋白變異、近期輸血都會扭曲 HbA1c，
因為紅血球壽命改變了積分時間窗。BME 角度看，
HbA1c 是一個低通濾波器：它抹去日內波動，
所以 CGM 的「目標範圍內時間」（time in range）
正逐漸成為補充指標，兩者一起看才完整。

**Real case**: Anaemia, haemoglobin variants, and recent transfusion all distort HbA1c because red blood cell lifespan changes the integration time window. From a BME perspective, HbA1c is a low-pass filter: it smooths away within-day fluctuations, so the CGM measure of time in range is gradually becoming a complementary index, and only looking at both together gives a complete picture.


## Deep Dive 5 葡萄糖—胰島素最小模型與胰島素敏感度

Bergman 1979 的最小模型用兩條微分方程描述靜脈葡萄糖耐量試驗：

The minimal model of Bergman (1979) uses two differential equations to describe the intravenous glucose tolerance test:


$$\frac{dG}{dt} = -(p_1 + X)G + p_1 G_b, \qquad \frac{dX}{dt} = -p_2 X + p_3 (I - I_b)$$

其中 G 是血糖，X 是遠端胰島素作用，I 是血漿胰島素，
下標 b 代表基礎值；胰島素敏感度指數 S_I = p_3/p_2。
**數值例**：健康人 S_I 約為 5 × 10⁻⁴ min⁻¹/(µU/mL) 量級，
二型糖尿病病人可跌至其三分之一或更低；
S_I 跌一半，同一劑量胰島素清除葡萄糖的速率約減半，
β 細胞須分泌雙倍胰島素才能維持同一血糖——
這把「代償性高胰島素血症」量化了。

Here G is blood glucose, X is remote insulin action, I is plasma insulin, and the subscript b denotes basal values; the insulin sensitivity index is S_I = p_3/p_2. **Numerical example**: In a healthy person S_I is of the order of 5 × 10⁻⁴ min⁻¹/(µU/mL), while in a patient with type 2 diabetes it can fall to one third of that or lower; if S_I halves, the rate at which the same insulin dose clears glucose roughly halves, and β cells must secrete twice as much insulin to maintain the same blood glucose — quantifying compensatory hyperinsulinaemia.


**真實案例**：人工胰臟的模型預測控制內部就跑著這類
葡萄糖—胰島素動力學模型，參數依病人體重、基礎率與
碳水化合物比例個人化；模型參數估錯，劑量就會系統性偏差，
所以臨床試驗要報告參數辨識方法，而不只是控制結果。

**Real case**: The model predictive control inside an artificial pancreas runs just such a glucose–insulin dynamics model, with parameters personalised to the patient's weight, basal rate, and carbohydrate ratio; if the model parameters are estimated wrongly, the dose is systematically biased, so clinical trials must report the parameter identification method and not only the control results.


```mermaid
classDiagram
    class Sensor 感測器 {
        +measure()
    }
    class Controller 控制器 {
        +computeError()
        +dose()
    }
    class Pump 胰島素泵 {
        +infuse()
    }
    class Patient 病人 {
        +glucose
    }
    Sensor --> Controller
    Controller --> Pump
    Pump --> Patient
    Patient --> Sensor
```

## 詳解 1 為甚麼靜息電位不是 −90 mV

因為靜息膜不是只通透鉀。Goldman 方程把各離子通透性加權：
鉀通透性最高，膜電位被拉向 E_K 約 −90 至 −95 mV；
但鈉有少量漏電導，E_Na 約 +66 mV，把電位往正方向拉；
氯離子平衡電位約 −65 mV 也參與。加權結果約 −70 mV。
**計算直覺**：若鈉鉀通透比由 1:25 變成 1:5，
膜電位會明顯去極化；這正是興奮性組織在通道表達改變時
靜息電位漂移的原因。鈉鉀泵本身 3 出 2 入的淨電流
只貢獻數 mV，它的主要作用是維持梯度而非直接造電位。

Because the resting membrane is not permeable to potassium alone. The Goldman equation weights each ion's permeability: potassium permeability is highest, so the membrane potential is pulled towards E_K at about −90 to −95 mV; but sodium has a small leak conductance and E_Na is about +66 mV, pulling the potential in the positive direction; the chloride equilibrium potential of about −65 mV also plays a part. The weighted result is about −70 mV. **Computational intuition**: If the sodium-to-potassium permeability ratio changes from 1:25 to 1:5, the membrane potential depolarises markedly; this is why the resting potential of excitable tissue drifts when channel expression changes. The net current of the sodium–potassium pump itself, 3 out and 2 in, contributes only a few mV; its main role is to maintain the gradients rather than to generate the potential directly.


## 詳解 2 正反饋為甚麼會煞停

兩個煞車先後作用。第一，鈉通道失活門 h 隨去極化緩慢關閉，
約 1 ms 內把鈉電導壓下去，即使膜仍去極化，鈉也流不進來。
第二，鉀通道 n 門緩慢打開，鉀外流把膜拉回 E_K 方向。
再加上膜電位接近 E_Na 時鈉的驅動力（V − E_Na）變小，
上升自動減速。所以動作電位是正反饋點火、
負反饋與失活共同收尾的自限事件，峰值約 +30 mV 而非 +66 mV。

Two brakes act in succession. First, the sodium channel inactivation gate h closes slowly with depolarisation and suppresses sodium conductance within about 1 ms, so even if the membrane remains depolarised, sodium cannot flow in. Second, the potassium channel n gate opens slowly, and potassium efflux pulls the membrane back towards E_K. In addition, as the membrane potential approaches E_Na, the sodium driving force (V − E_Na) shrinks and the upstroke automatically decelerates. The action potential is therefore a self-limiting event ignited by positive feedback and brought to a close jointly by negative feedback and inactivation, with a peak of about +30 mV rather than +66 mV.


## 詳解 3 不應期與單向傳播、最高頻率

絕對不應期內鈉通道處於失活狀態，任何強度刺激都不能再引發
動作電位。剛傳導過的膜段正處於不應期，訊號只能向未興奮的
前方傳播，保證單向。若絕對不應期約 1 ms，
理論最高頻率約 1/0.001 = 1000 Hz；計入相對不應期與
傳導安全係數，實際持續發放通常低於 500 Hz。
心肌不應期長達約 250 ms，所以心率上限約 240 次/分鐘量級，
同時防止心肌強直收縮，保證舒張充盈——這是生理設計而非缺陷。

During the absolute refractory period, sodium channels are in the inactivated state and no stimulus of any strength can trigger another action potential. The membrane segment that has just conducted is refractory, so the signal can only propagate forwards into unexcited territory, guaranteeing one-way conduction. If the absolute refractory period is about 1 ms, the theoretical maximum frequency is about 1/0.001 = 1000 Hz; allowing for the relative refractory period and the conduction safety factor, sustained firing in practice is usually below 500 Hz. The cardiac refractory period lasts about 250 ms, so the upper limit of heart rate is of the order of 240 beats per minute, while also preventing tetanic contraction of cardiac muscle and ensuring diastolic filling — a physiological design rather than a defect.


## 詳解 4 細胞外鉀升高至 8 mmol/L 的後果

E_K = 61.5 × log10(8/140) ≈ 61.5 × (−1.243) ≈ −76 mV，
比正常約 −95 mV（以 4 mmol/L 計）去極化了約 19 mV。
靜息電位隨之由 −70 mV 移向約 −55 mV，初期更接近閾值、
更易興奮；但持續去極化令鈉通道大量失活，
可用通道減少，傳導變慢甚至阻滯。
心臟表現為 T 波高尖、QRS 增寬，最終心室顫動或停搏。
這解釋了為甚麼高鉀血症要用鈣劑穩定膜、胰島素加葡萄糖
把鉀推入細胞、再以透析或利尿真正移除鉀。

E_K = 61.5 × log10(8/140) ≈ 61.5 × (−1.243) ≈ −76 mV, depolarised by about 19 mV compared with the normal value of about −95 mV (calculated at 4 mmol/L). The resting potential accordingly shifts from −70 mV towards about −55 mV, initially closer to threshold and more excitable; but sustained depolarisation inactivates large numbers of sodium channels, reducing the available channels and slowing or even blocking conduction. In the heart this appears as tall peaked T waves and a widened QRS, ultimately ventricular fibrillation or asystole. This explains why hyperkalaemia is treated with calcium to stabilise the membrane, insulin plus glucose to push potassium into cells, and then dialysis or diuresis to actually remove potassium.


## 詳解 5 增益與延遲如何造成震盪

負反饋靠「看到誤差才修正」運作。若修正效果要延遲才出現，
控制器在等待期間會誤以為修正不足而加碼；
等效果到來時總修正過量，誤差反號，控制器再反向加碼，
形成來回擺盪。增益越高、延遲越長，越容易震盪，
這是控制論的相位裕度問題。生理例子包括
某些心衰病人的 Cheyne–Stokes 呼吸（化學感受器迴路延遲加高增益）
與人工胰臟參數過激時的血糖擺盪。解法是降低增益、
加入預測模型，或引入微分作用提前煞車。

Negative feedback works by correcting only after seeing the error. If the effect of a correction appears only after a delay, the controller mistakenly thinks the correction is insufficient while waiting and adds more; when the effect arrives, the total correction is excessive, the error changes sign, and the controller adds more in the opposite direction, forming a back-and-forth swing. The higher the gain and the longer the delay, the more easily oscillation occurs; this is the phase-margin problem of control theory. Physiological examples include Cheyne–Stokes breathing in some heart failure patients (chemoreceptor loop delay plus high gain) and blood glucose swings when artificial pancreas parameters are too aggressive. The solutions are to lower the gain, add a predictive model, or introduce derivative action to brake in advance.


## 詳解 6 高胰島素與高血糖並存不矛盾

迴路語言：感測器（β 細胞）正常甚至超常工作，
控制器輸出（胰島素）很高，但效應器（肌肉、肝、脂肪）
對指令的反應增益下降。誤差（高血糖）持續存在，
正是因為校正作用不足，β 細胞才被迫維持高輸出。
這與暖氣開到最大房間仍冷一樣：不是恆溫器壞了，
而是牆壁漏風或暖氣功率不足。量度胰島素水平只能告訴你
控制器多努力，不能告訴你迴路是否成功；成功與否看血糖。

In loop language: the sensor (β cells) works normally or even excessively, the controller output (insulin) is very high, but the response gain of the effectors (muscle, liver, and fat) to the command has fallen. The error (high blood glucose) persists precisely because the corrective action is insufficient, forcing β cells to maintain a high output. This is like turning the heating to maximum while the room stays cold: the thermostat is not broken; the walls leak air or the heating power is insufficient. Measuring the insulin level only tells you how hard the controller is working, not whether the loop is succeeding; success is judged by blood glucose.


## 詳解 7 HbA1c 8.5% 的平均血糖

用 eAG = 28.7 × 8.5 − 46.7 ≈ 197 mg/dL，約 10.9 mmol/L。
單次空腹血糖 180 mg/dL 只是一個時間點，受前一晚飲食、
黎明現象與壓力影響；HbA1c 積分 2–3 個月，
與微血管併發症風險的關係經大型試驗驗證，
所以治療目標以 HbA1c 為主（如多數成人低於 7%）。
但它看不見波動：兩名病人 HbA1c 同為 7%，
一人平穩、一人高低擺盪，低血糖風險完全不同，
這是 CGM 指標興起的原因。

Using eAG = 28.7 × 8.5 − 46.7 ≈ 197 mg/dL, about 10.9 mmol/L. A single fasting glucose of 180 mg/dL is only one time point, affected by the previous evening's diet, the dawn phenomenon, and stress; HbA1c integrates 2–3 months and its relation to microvascular complication risk has been validated in large trials, so treatment targets are based mainly on HbA1c (for example, below 7% for most adults). But it cannot see fluctuations: two patients both with an HbA1c of 7%, one stable and one swinging high and low, have completely different hypoglycaemia risks, which is why CGM indices have risen to prominence.


## 詳解 8 二甲雙胍作用在肝臟為何降空腹血糖

空腹時沒有食物葡萄糖入血，血糖完全靠肝臟輸出維持：
肝醣分解加糖質新生，速率約每分鐘每公斤體重 2 mg 葡萄糖。
二型糖尿病病人即使空腹，肝臟仍過量輸出葡萄糖，
因為胰島素抑制不住糖質新生。二甲雙胍激活 AMPK、
抑制肝糖質新生，直接減少這條來源，
所以空腹血糖下降最明顯。它不刺激胰島素分泌，
故單用極少引起低血糖，體重中性，是多數指引的一線藥物。

During fasting no food glucose enters the blood, and blood glucose is maintained entirely by hepatic output: glycogen breakdown plus gluconeogenesis, at a rate of about 2 mg of glucose per minute per kilogram of body weight. Even when fasting, a patient with type 2 diabetes has excessive hepatic glucose output because insulin cannot suppress gluconeogenesis. Metformin activates AMPK and suppresses hepatic gluconeogenesis, directly reducing this source, so fasting blood glucose falls most markedly. It does not stimulate insulin secretion, so used alone it very rarely causes hypoglycaemia; it is weight-neutral and is the first-line drug in most guidelines.


## 詳解 9 CGM 的組織間液延遲與補償

CGM 感測器植入皮下，量度組織間液葡萄糖；
血液葡萄糖要經毛細血管擴散到組織間液，
生理延遲約 5–15 分鐘，血糖快速升降時誤差最大，
可達每分鐘變化率乘以延遲時間。例如血糖以
2 mg/dL/min 下降、延遲 10 分鐘，CGM 讀數會比真實血糖高約 20 mg/dL。
演算法補償方法包括趨勢箭頭、變化率預測、
卡爾曼濾波去噪，以及在預測將低血糖時提前暫停胰島素。
報告 CGM 準確度時要用平均絕對相對差（MARD），
現代感測器約 8–10%。

A CGM sensor is implanted subcutaneously and measures interstitial fluid glucose; blood glucose must diffuse through capillaries into the interstitial fluid, giving a physiological delay of about 5–15 minutes, with the largest error when blood glucose rises or falls rapidly, up to the rate of change per minute multiplied by the delay time. For example, if blood glucose falls at 2 mg/dL/min with a 10-minute delay, the CGM reading will be about 20 mg/dL higher than the true blood glucose. Algorithmic compensation methods include trend arrows, rate-of-change prediction, Kalman filtering for denoising, and suspending insulin in advance when hypoglycaemia is predicted. CGM accuracy should be reported using the mean absolute relative difference (MARD), about 8–10% for modern sensors.


## 詳解 10 心律調節器與人工胰臟的週期差異

心臟電活動週期約 1 秒，感測到心室電訊號後
毫秒級決定是否起搏，致動（電刺激）即時生效，
所以控制迴路以毫秒至秒計。血糖動力學慢得多：
進食升糖以十分鐘計，皮下胰島素起效 15–30 分鐘、
峰值約 60–90 分鐘，CGM 每 1–5 分鐘一個讀數已足夠，
控制週期以分鐘計。兩者都是閉環，但受控對象的時間常數
相差約三個數量級；把心律調節器的快速邏輯搬到血糖控制
只會因延遲而震盪，把人工胰臟的慢邏輯搬到心臟則會錯過
每一次心搏。BME 設計的第一課：先量度對象的時間常數。

The cardiac electrical cycle is about 1 second; after sensing a ventricular electrical signal, the decision whether to pace is made within milliseconds and actuation (electrical stimulation) takes effect immediately, so the control loop is measured in milliseconds to seconds. Blood glucose dynamics are much slower: the rise in glucose after eating is measured in tens of minutes, subcutaneous insulin starts working in 15–30 minutes and peaks at about 60–90 minutes, and one CGM reading every 1–5 minutes is sufficient, so the control cycle is measured in minutes. Both are closed loops, but the time constants of the controlled plants differ by about three orders of magnitude; applying pacemaker fast logic to glucose control would only oscillate because of delay, while applying artificial pancreas slow logic to the heart would miss every heartbeat. The first lesson of BME design: first measure the time constant of the plant.


## Submission Checklist 提交清單

- [ ] Action Potential Simulation Report（PDF，2000–3000 字，至少 4 圖）

  Action Potential Simulation Report (PDF, 2000–3000 words, at least 4 figures).

- [ ] Case Study Answers（全部 5 題，總分 100 分配見題目）

  Case Study Answers (all 5 questions; see the questions for the allocation of the total 100 marks).

- [ ] Negative Feedback Loop Diagram（PDF 或圖片，六組件齊全）

  Negative Feedback Loop Diagram (PDF or image, with all six components present).

- [ ] References in APA format（APA 格式參考文獻，至少 5 篇）

  References in APA format (at least 5).

- [ ] All files named correctly（檔案命名正確）

  All files named correctly.

- [ ] 圖表軸單位齊全（mV、ms、mg/dL 或 mmol/L 註明換算）

  Figure axis units complete (mV, ms, and mg/dL or mmol/L with the conversion stated).

- [ ] 血糖數值同時給 mg/dL 與 mmol/L（換算：mg/dL 除以 18）

  Blood glucose values given in both mg/dL and mmol/L (conversion: mg/dL divided by 18).


## Grading Rubric 評分總表（Total: 100 points）

| Deliverable 交付物 | Points 分數 |
|---|---|
| AP Simulation Report 動作電位模擬報告 | 35 |
| Case Study 案例研究 | 40 |
| Feedback Loop Diagram 反饋迴路圖 | 25 |

報告 35 分內部建議分配：方法與參數交代 10 分、結果圖表質素 10 分、
討論深度（與實驗比較、限制、臨床意義）10 分、寫作與引用 5 分。
案例 40 分按五題比例縮放；迴路圖 25 分按前述準則表比例縮放。

The suggested internal allocation of the 35 marks for the report is: methods and parameter description 10 marks, quality of results figures 10 marks, depth of discussion (comparison with experiments, limitations, and clinical significance) 10 marks, and writing and citation 5 marks. The 40 marks for the case study are scaled in proportion to the five questions, and the 25 marks for the loop diagram are scaled in proportion to the criteria table above.


## BME Real-World Connections 與真實 BME 的連繫

### Medical Devices 醫療裝置

- **胰島素泵（insulin pump）**：連續皮下胰島素輸注（CSII），
  基礎率加餐前大劑量，是人工胰臟的致動器。

  **Insulin pump**: continuous subcutaneous insulin infusion (CSII), with a basal rate plus pre-meal boluses, is the actuator of the artificial pancreas.

- **連續血糖監測（CGM）**：組織間液葡萄糖感測器，
  每 1–5 分鐘一讀數，MARD 約 8–10%。

  **Continuous glucose monitoring (CGM)**: an interstitial fluid glucose sensor giving one reading every 1–5 minutes, with a MARD of about 8–10%.

- **心律調節器（pacemaker）**：感測心內電訊號，
  在不應期與閾值約束下按需起搏，電子心臟節律管理。

  **Pacemaker**: senses intracardiac electrical signals and paces on demand under the constraints of refractory period and threshold, providing electronic cardiac rhythm management.


### Computational Biology 計算生物學

- **生理系統建模**：常微分方程模型，如 HH 方程與最小模型。

  **Physiological system modelling**: ordinary differential equation models, such as the HH equations and the minimal model.

- **藥物動力學模擬（PK/PD modeling）**：劑量、血藥濃度與效應的定量關係。

  **Pharmacokinetic/pharmacodynamic simulation (PK/PD modeling)**: the quantitative relations among dose, blood drug concentration, and effect.

- **系統生物學（systems biology）**：生理系統的網絡分析。

  **Systems biology**: network analysis of physiological systems.


### Clinical Engineering 臨床工程

- **遠程監測**：家庭血壓、血糖監測與數據上傳。

  **Remote monitoring**: home blood pressure and blood glucose monitoring with data upload.

- **人工胰臟**：CGM 加演算法加胰島素泵的閉環控制系統。

  **Artificial pancreas**: a closed-loop control system combining CGM, an algorithm, and an insulin pump.

- **康復工程**：生物反饋訓練，把生理訊號變成病人可見的學習訊號。

  **Rehabilitation engineering**: biofeedback training, turning physiological signals into learning signals visible to the patient.


## 常見失分位 Common Pitfalls

- 把靜息電位寫成鉀平衡電位，忘記鈉漏電導的貢獻。

  Writing the resting potential as the potassium equilibrium potential, forgetting the contribution of the sodium leak conductance.

- 模擬圖沒有單位、沒有參數，讀者無法重現。

  Simulation figures without units or parameters, so readers cannot reproduce them.

- 案例題只背藥物名稱，不解釋它修復迴路的哪一環。

  Case questions that only recite drug names without explaining which link of the loop the drug repairs.

- 迴路圖漏畫負反饋箭頭，或箭頭方向畫反變成正反饋。

  A loop diagram missing the negative feedback arrow, or with the arrow direction reversed so it becomes positive feedback.

- 血糖單位混淆：180 mg/dL 是 10.0 mmol/L，不是 18 mmol/L。

  Confusing blood glucose units: 180 mg/dL is 10.0 mmol/L, not 18 mmol/L.

- 引用不存在的文獻或錯誤年份；寧可少引，不可捏造。

  Citing non-existent literature or wrong years; better to cite less than to fabricate.


---

*BMED2302 Week 5 Deliverables | HKU BME Bootcamp | 2026-07*
