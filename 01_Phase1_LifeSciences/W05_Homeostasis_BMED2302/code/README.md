# Week 5 Code Lab — Homeostasis & Excitable Tissues 恆定性與可興奮組織

> 課程身份：HKU BME Bootcamp，Phase 1 Life Sciences，W05，BMED2302。
> 本文件是 code lab：用可執行外觀的 Python 模擬兩個尺度的恆定性——
> 毫秒尺度的神經元動作電位 action potential，與分鐘至小時尺度的體溫負反饋 negative feedback。
> 讀法：先看心智模型，再跑（在自己環境）Lab 1 與 Lab 2 的片段，最後做深度問題與詳解對照。
> 原稿兩個已知 bug 已修正：離子電流圖中 `p.V_L` 應為 `p.E_L`；恆溫器干擾若每步重複累加 ambient 會漂移，
> 應改為「到達指定時刻時設定新環境溫度」，詳見 Lab 2 說明。

Course identity: HKU BME Bootcamp, Phase 1 Life Sciences, W05, BMED2302. This document is a code lab: it uses executable-looking Python to simulate homeostasis at two scales — the neuronal action potential on the millisecond scale, and negative feedback of body temperature on the scale of minutes to hours. How to read it: first look at the mental models, then run (in your own environment) the fragments in Lab 1 and Lab 2, and finally work through the deep questions against the detailed solutions. Two known bugs in the original draft have been corrected: in the ionic-current figure, `p.V_L` should be `p.E_L`; and if the thermostat disturbance repeatedly accumulates ambient at every step it will drift, so it should instead be changed to “set the new ambient temperature when the specified time is reached”; see the Lab 2 explanation for details.

## 本週學習目標 Learning Objectives

完成本 lab 後，你應能做到以下五件事，而不是只背定義：

After completing this lab, you should be able to do the following five things, rather than merely memorising definitions:

1. 用 Nernst 與 Goldman-Hodgkin-Katz 方程，由離子濃度算出靜息電位 resting potential 的量級。

1. Use the Nernst and Goldman-Hodgkin-Katz equations to calculate, from ion concentrations, the order of magnitude of the resting potential.
2. 解釋 Hodgkin-Huxley 模型中 m、h、n 三個閘門變量 gating variables 如何分工產生上升與復極。

2. Explain how the three gating variables m, h, and n in the Hodgkin-Huxley model divide the work of producing the upstroke and repolarisation.
3. 由模擬輸出讀出峰值、閾值 threshold、上升時間、不應期 refractory period，並判斷刺激是否超閾。

3. Read the peak, threshold, rise time, and refractory period from simulation output, and judge whether a stimulus is suprathreshold.
4. 把體溫調節寫成感測器 sensor、比較器 comparator、控制器 controller、效應器 effector 的閉環。

4. Write thermoregulation as a closed loop of sensor, comparator, controller, and effector.
5. 比較開關控制 on-off control 與比例控制 proportional control 的穩態誤差、振盪與控制努力。

5. Compare the steady-state error, oscillation, and control effort of on-off control and proportional control.
6. 把同一套反饋語言遷移到血糖、血壓與醫療器械，例如人工胰臟 artificial pancreas 與輸液泵。

6. Transfer the same feedback language to blood glucose, blood pressure, and medical devices, such as the artificial pancreas and infusion pumps.

## 中英對照術語表 Terminology

Chinese-English bilingual terminology table.

| 中文 | English | 本週用法 |
|---|---|---|
| 恆定性／穩態 | homeostasis | 內環境受控變量維持在狹窄範圍 |
| 設定點 | set point | 控制器瞄準的目標值，如核心體溫約 37 °C |
| 負反饋 | negative feedback | 輸出反向修正誤差，抑制偏離 |
| 正反饋 | positive feedback | 輸出放大偏離，如動作電位上升相的 Na⁺ 內流 |
| 誤差訊號 | error signal | 設定點減去實測值 |
| 靜息電位 | resting membrane potential | 神經元靜息時約 −65 至 −70 mV |
| 動作電位 | action potential | 全或無的快速去極化脈衝 |
| 去極化／復極化 | depolarization / repolarization | 膜電位變正／回到負值 |
| 閾值 | threshold | 觸發再生性 Na⁺ 內流的臨界電位，約 −55 mV |
| 不應期 | refractory period | 剛發放後難以或不能再發放的時段 |
| 電導 | conductance | 離子通道開放程度，單位 mS/cm² |
| 反轉電位 | reversal potential | 該離子淨電流為零時的膜電位 |
| 閘門變量 | gating variable | m、h、n，介乎 0 與 1 的開放概率代理 |
| 遲滯 | hysteresis | 開關控制的上下門檻差，避免頻繁切換 |
| 穩態誤差 | steady-state error | 系統安定後仍殘留的偏離 |
| 前饋 | feedforward | 在誤差出現前預先修正，如進食前胰島素分泌 |
| 效應器 | effector | 執行修正的器官或裝置，如汗腺、肌肉、加熱器 |

## 5 個核心心智模型

5 core mental models.

### 模型 1：內環境恆定——Bernard 1865 與 Cannon 1929

- 學者與年份：Claude Bernard 1865 提出 milieu intérieur（內環境）；Walter Cannon 1929 命名 homeostasis。

- Scholars and years: Claude Bernard 1865 proposed the milieu intérieur (internal environment); Walter Cannon 1929 named homeostasis.
- 機制 mechanism：細胞不直接面對多變的外界，而是浸在受調控的組織液中；體溫、pH、血糖、滲透壓
  被多個器官協同守在狹窄範圍，容許的是「受控的波動」，不是死板的常數。

- Mechanism: cells do not directly face the variable outside world, but are immersed in regulated tissue fluid; body temperature, pH, blood glucose, and osmotic pressure are jointly guarded by multiple organs within narrow ranges, and what is permitted is “controlled fluctuation”, not a rigid constant.
- BME 應用：重症監護監測、透析機 dialyser、體外膜氧合 ECMO，本質都是替失效的內環境調節做外援。

- BME application: intensive-care monitoring, the dialyser, and extracorporeal membrane oxygenation (ECMO) are all essentially external assistance for failed regulation of the internal environment.
- 具體數字：核心體溫約 36.5–37.5 °C；動脈血 pH 7.35–7.45；空腹血糖約 3.9–5.5 mmol/L；
  血漿滲透壓約 285–295 mOsm/kg。偏離這些範圍數個百分點，已足以改變酶活性與通道動力學。

- Concrete numbers: core body temperature is about 36.5–37.5 °C; arterial blood pH is 7.35–7.45; fasting blood glucose is about 3.9–5.5 mmol/L; plasma osmotic pressure is about 285–295 mOsm/kg. Deviating from these ranges by a few percentage points is already enough to change enzyme activity and channel kinetics.

### 模型 2：控制論閉環——Wiener 1948

- 學者與年份：Norbert Wiener 1948 在《Cybernetics》把反饋 feedback 形式化為跨生物與機器的共同語言。

- Scholar and year: Norbert Wiener 1948, in *Cybernetics*, formalised feedback as a common language spanning organisms and machines.
- 機制：感測器量測受控變量，比較器算誤差 e = set point − measured，控制器按增益 gain 輸出，
  效應器作用於被控對象 plant，輸出再被感測，形成閉環。增益太低修正慢，太高加延遲則振盪。

- Mechanism: the sensor measures the controlled variable, the comparator computes the error e = set point − measured, the controller outputs according to its gain, and the effector acts on the plant; the output is then sensed again, forming a closed loop. If the gain is too low, correction is slow; if it is too high and combined with delay, the system oscillates.
- BME 應用：人工胰臟以連續血糖監測 CGM 為感測器、演算法為控制器、胰島素泵為效應器；
  麻醉深度閉環、血壓自動調控輸液亦同理。

- BME application: the artificial pancreas uses continuous glucose monitoring (CGM) as the sensor, an algorithm as the controller, and an insulin pump as the effector; closed-loop anaesthetic depth control and automatic blood-pressure-regulating infusion follow the same principle.
- 具體數字：體溫比例控制若 Kp = 100 W/°C，誤差 0.5 °C 只給 50 W 加熱，
  未必抵銷約 80 W 基礎代謝與散熱之差，故必然留下穩態誤差——這是 Lab 2 要親眼看到的現象。

- Concrete numbers: if proportional control of body temperature has Kp = 100 W/°C, an error of 0.5 °C gives only 50 W of heating, which may not offset the difference of about 80 W between basal metabolism and heat loss, so it necessarily leaves a steady-state error — this is the phenomenon Lab 2 lets you see with your own eyes.

### 模型 3：離子梯度即電池——Nernst 1888 與 Goldman 1943

- 學者與年份：Walther Nernst 1888 給出單離子平衡電位；David Goldman 1943 擴展為多離子通透加權式。

- Scholars and years: Walther Nernst 1888 gave the equilibrium potential for a single ion; David Goldman 1943 extended it to a permeability-weighted expression for multiple ions.
- 機制：Na⁺/K⁺-ATPase 以 3 Na⁺ 出、2 K⁺ 入維持濃度梯度；膜對 K⁺ 通透最高，
  故靜息電位接近 K⁺ 平衡電位 E_K 而非 E_Na。梯度是儲能，通道開放是放電。

- Mechanism: the Na⁺/K⁺-ATPase maintains the concentration gradients by moving 3 Na⁺ out and 2 K⁺ in; the membrane is most permeable to K⁺, so the resting potential lies close to the K⁺ equilibrium potential E_K rather than E_Na. The gradient is stored energy, and channel opening is discharge.
- BME 應用：心電圖 ECG、腦電圖 EEG 記錄的是大量細胞膜電流的體表投影；
  高鉀血症 hyperkalaemia 改變 E_K，是臨床上要即時處理的電生理急症。

- BME application: the electrocardiogram (ECG) and electroencephalogram (EEG) record the body-surface projection of membrane currents from large numbers of cells; hyperkalaemia changes E_K and is an electrophysiological emergency requiring immediate clinical treatment.
- 具體數字：37 °C 時 RT/F ≈ 26.7 mV；[K⁺] 內 140、外 5 mmol/L 得 E_K ≈ −89 mV；
  [Na⁺] 內 15、外 145 mmol/L 得 E_Na ≈ +61 mV；靜息約 −65 至 −70 mV，介乎兩者但靠 K⁺ 一側。

- Concrete numbers: at 37 °C, RT/F ≈ 26.7 mV; with [K⁺] 140 inside and 5 mmol/L outside, E_K ≈ −89 mV; with [Na⁺] 15 inside and 145 mmol/L outside, E_Na ≈ +61 mV; the resting potential is about −65 to −70 mV, between the two but on the K⁺ side.

### 模型 4：電壓門控的再生開關——Hodgkin 1952 與 Huxley 1952

- 學者與年份：Alan Hodgkin 1952 與 Andrew Huxley 1952 以槍烏賊巨大軸突電壓鉗 voltage clamp
  量出 Na⁺、K⁺ 電流，寫成四維常微分方程，1963 年獲諾貝爾獎。

- Scholars and years: Alan Hodgkin 1952 and Andrew Huxley 1952 used voltage clamp on the squid giant axon to measure Na⁺ and K⁺ currents, wrote them as a four-dimensional system of ordinary differential equations, and received the Nobel Prize in 1963.
- 機制：去極化令 m 閘快速開，Na⁺ 內流再去極化，形成正反饋上升相；h 閘較慢關閉使 Na⁺ 失活，
  n 閘慢開令 K⁺ 外流復極。快慢分工決定了脈衝寬度與不應期。

- Mechanism: depolarisation makes the m gate open rapidly, and Na⁺ influx depolarises further, forming the positive-feedback upstroke; the h gate closes more slowly, inactivating Na⁺, while the n gate opens slowly and lets K⁺ flow out to repolarise the membrane. This division between fast and slow processes determines pulse width and the refractory period.
- BME 應用：心臟起搏器 pacing、深腦刺激 DBS、神經假體 neural prosthesis 的刺激參數，
  都要尊重閾值、不應期與強度—時程關係 strength-duration。

- BME application: the stimulation parameters for cardiac pacing, deep brain stimulation (DBS), and neural prostheses must all respect threshold, the refractory period, and the strength-duration relationship.
- 具體數字：原稿參數 C_m = 1 µF/cm²，ḡ_Na = 120、ḡ_K = 36、ḡ_L = 0.3 mS/cm²，
  E_Na = +50、E_K = −77、E_L = −54.4 mV，靜息 −65 mV；峰值約 +30 mV，最大 dV/dt 可達數百 mV/ms。

- Concrete numbers: the original parameters are C_m = 1 µF/cm², ḡ_Na = 120, ḡ_K = 36, and ḡ_L = 0.3 mS/cm², with E_Na = +50, E_K = −77, and E_L = −54.4 mV and a resting potential of −65 mV; the peak is about +30 mV, and the maximum dV/dt can reach several hundred mV/ms.

### 模型 5：多效應器分層防禦——Benzinger 1969 與調定點重設

- 學者與年份：Theodor Benzinger 1969 以人體量熱研究顯示下丘腦整合核心與皮膚溫度訊號；
  後續研究把發燒理解為 set point 上調，而非調節失效。

- Scholar and year: Theodor Benzinger 1969, through human calorimetry studies, showed that the hypothalamus integrates core and skin temperature signals; later research understands fever as an upward resetting of the set point, rather than a failure of regulation.
- 機制：血管舒縮 vasomotor 是低成本第一線，顫抖 shivering 與出汗 sweating 是高成本後備；
  行為調節（加衣、找陰涼）往往先於生理效應器。分層使系統在小擾動時省能、大擾動時有力。

- Mechanism: vasomotor responses are the low-cost first line, while shivering and sweating are high-cost backups; behavioural regulation (adding clothing, seeking shade) often precedes physiological effectors. This layering makes the system energy-saving under small disturbances and powerful under large ones.
- BME 應用：手術室病人加溫、早產兒保溫箱 incubator 的伺服控制 servo-control，
  都要避免只盯單一感測點而忽略皮膚—核心梯度。

- BME application: warming of surgical patients and servo-control of preterm infant incubators must both avoid staring only at a single sensing point while ignoring the skin–core gradient.
- 具體數字：基礎代謝約 80 W，顫抖可額外產熱數百瓦；汗液蒸發約 2.4 MJ/kg，
  即蒸發 0.5 L 汗約帶走 1.2 MJ，足以抵銷約 333 W 持續一小時的熱負荷。

- Concrete numbers: basal metabolism is about 80 W, and shivering can produce several hundred additional watts of heat; evaporation of sweat removes about 2.4 MJ/kg, so evaporating 0.5 L of sweat carries away about 1.2 MJ, enough to offset a heat load of about 333 W sustained for one hour.

```mermaid
flowchart LR
  A[擾動 Disturbance] --> B[被控對象 Plant]
  B --> C[受控變量 Output]
  C --> D[感測器 Sensor]
  D --> E[比較器 Comparator]
  F[設定點 Set point] --> E
  E --> G[控制器 Controller]
  G --> H[效應器 Effector]
  H --> B
```

上圖是全週的骨架：Lab 1 的神經元是「正反饋觸發 + 負反饋復原」的快速子系統，
Lab 2 的體溫是慢速負反饋。兩者共用誤差、增益、延遲、飽和 saturation 四個概念。

The figure above is the skeleton of the whole week: the neuron in Lab 1 is a fast subsystem of “positive-feedback triggering plus negative-feedback recovery”, while body temperature in Lab 2 is slow negative feedback. The two share four concepts: error, gain, delay, and saturation.

## 3 個根本分歧

3 fundamental disagreements.

### 分歧 1：恆定性是單一設定點，還是多重穩態範圍？

- 正方最強論證：下丘腦溫度敏感神經元、發燒時顫抖與血管收縮協同指向 set point 上調，
  單一目標值最能解釋效應器「同向配合」而非各自為政。

- Strongest argument for: temperature-sensitive neurons in the hypothalamus, and the coordination of shivering and vasoconstriction during fever, point to an upward resetting of the set point; a single target value best explains why effectors “cooperate in the same direction” rather than each acting on its own.
- 反方最強論證：許多變量沒有可定位的比較器；血糖由胰島素與胰高血糖素的平衡「湧現」，
  晝夜節律又令體溫目標隨時間漂移，更像一組可接受範圍與優先次序。

- Strongest argument against: many variables have no locatable comparator; blood glucose “emerges” from the balance between insulin and glucagon, and circadian rhythms make the temperature target drift over time, so it looks more like a set of acceptable ranges and priorities.
- 含意 implication：設計醫療控制器時，硬編碼單一目標可能與生理節律衝突；
  人工胰臟的目標區間與夜間降目標，正是向「範圍觀」妥協的工程答案。

- Implication: when designing medical controllers, hard-coding a single target may conflict with physiological rhythms; the target range of the artificial pancreas and its lowering of the target at night are precisely engineering answers that compromise with the “range view”.

### 分歧 2：Hodgkin-Huxley 是機制真相，還是等效電路擬合？

- 正方：m³h 與 n⁴ 的冪次後來與通道亞基結構呼應，模型預測了溫度、離子濃度改變下的波形，
  是定量生理學的典範。

- For: the powers in m³h and n⁴ later resonated with the subunit structure of channels, and the model predicted waveforms under changes in temperature and ion concentration; it is a paradigm of quantitative physiology.
- 反方：閘門變量是唯象 phenomenological 擬合，單通道隨機開關、通道亞型多樣性、
  樹突主動電導都不在原模型內；參數換到哺乳類中樞神經元必須重估。

- Against: the gating variables are a phenomenological fit; stochastic opening and closing of single channels, the diversity of channel subtypes, and active dendritic conductances are all outside the original model; when the parameters are transferred to mammalian central neurons, they must be re-estimated.
- 含意：把 HH 用於器械設計時應視為「可校準的等效模型」，報告參數來源與適用溫度，
  不能把烏賊軸突的 120 mS/cm² 直接當人體神經的真值。

- Implication: when using HH for device design, it should be treated as a “calibratable equivalent model”, with the source of the parameters and the applicable temperature reported; the squid axon value of 120 mS/cm² cannot be taken directly as the true value for human nerves.

### 分歧 3：負反饋為主，還是前饋與預測同樣根本？

- 正方：沒有誤差就沒有修正，體溫、血壓的經典實驗都可用負反饋定量解釋，
  前饋只是輔助。

- For: without error there is no correction; the classic experiments on body temperature and blood pressure can all be explained quantitatively by negative feedback, and feedforward is only auxiliary.
- 反方：進食的頭期胰島素分泌、運動開始時心率即升、晝夜節律預先調整，
  都在誤差出現前行動；只靠反饋必然遲到，延遲越大振盪風險越高。

- Against: cephalic-phase insulin secretion during eating, the immediate rise in heart rate at the start of exercise, and anticipatory adjustment by circadian rhythms all act before error appears; relying only on feedback inevitably arrives late, and the greater the delay, the higher the risk of oscillation.
- 含意：先進醫療控制（如模型預測控制 MPC 人工胰臟）把餐食宣告與運動偵測作前饋，
  是承認純反饋不足的直接證據；寫程式時應預留擾動輸入介面。

- Implication: advanced medical control (such as model predictive control, MPC, in the artificial pancreas) uses meal announcement and exercise detection as feedforward, which is direct evidence of an acknowledgement that pure feedback is insufficient; when writing code, an interface for disturbance inputs should be reserved.

```mermaid
mindmap
  root((Homeostasis 恆定性))
    感測 Sensing
      溫度受體
      壓力受體
      化學受體
    整合 Integration
      下丘腦
      腦幹
      內分泌
    效應 Effectors
      血管舒縮
      汗腺與顫抖
      胰島素分泌
    失效 Failure
      發燒重設
      高鉀血症
      自主神經病變
```

## Lab 1：動作電位模擬 Hodgkin-Huxley Model

### 目標與背景

用 Hodgkin 1952 與 Huxley 1952 的方程重現單一動作電位、閾下響應與脈衝串，
並量度峰值、上升時間與不應期。Bernard Katz 1962 等人的工作其後把突觸傳遞的量子釋放
接上這套電生理語言，但本 lab 只處理軸突膜本身。

Use the equations of Hodgkin 1952 and Huxley 1952 to reproduce a single action potential, subthreshold responses, and a pulse train, and to measure the peak, rise time, and refractory period. The work of Bernard Katz 1962 and others later connected quantal release in synaptic transmission to this electrophysiological language, but this lab deals only with the axonal membrane itself.

核心方程有三層：膜電容充放電、離子電流歐姆定律、閘門動力學。

The core equations have three layers: charging and discharging of the membrane capacitance, Ohm's law for ionic currents, and gating kinetics.

$$
C_m \frac{dV}{dt} = I_{stim} - \bar{g}_{Na} m^3 h (V - E_{Na}) - \bar{g}_K n^4 (V - E_K) - \bar{g}_L (V - E_L)
$$

變量定義：V 為膜電位（mV），C_m 為膜電容（µF/cm²），I_stim 為外加刺激電流密度（µA/cm²），
ḡ 為最大電導（mS/cm²），E 為反轉電位（mV），m、h、n 無單位、介乎 0 與 1。

Definitions of the variables: V is the membrane potential (mV), C_m is the membrane capacitance (µF/cm²), I_stim is the applied stimulus current density (µA/cm²), ḡ is the maximum conductance (mS/cm²), E is the reversal potential (mV), and m, h, and n are dimensionless, lying between 0 and 1.
單位檢查：mS × mV = µA，µA 除以 µF 得 V/s 量級，換算後與 mV/ms 一致，這是寫程式前必做的量綱核對。

Unit check: mS × mV = µA, and µA divided by µF gives the order of V/s, which after conversion agrees with mV/ms; this dimensional check must be done before writing code.

$$
\frac{dx}{dt} = \alpha_x(V)(1-x) - \beta_x(V)x, \quad x \in \{m, h, n\}, \quad x_\infty = \frac{\alpha_x}{\alpha_x + \beta_x}
$$

α、β 是電壓依賴的速率常數（1/ms）。穩態值 x∞ 決定「最終開多少」，
時間常數 τ_x = 1/(α_x + β_x) 決定「多快到達」；m 的 τ 最小，所以上升相最快。

α and β are voltage-dependent rate constants (1/ms). The steady-state value x∞ determines “how much eventually opens”, and the time constant τ_x = 1/(α_x + β_x) determines “how quickly it gets there”; τ for m is the smallest, so the upstroke is the fastest.

數值例子 worked example：在 V = −65 mV，α_m = 0.1×(−25)/(1−e^{2.5}) ≈ 0.224 /ms，
β_m = 4e^{0} = 4 /ms，故 m∞ ≈ 0.224/4.224 ≈ 0.053，τ_m ≈ 0.24 ms。
此時 Na⁺ 電導 = 120 × 0.053³ × h（h∞ 約 0.6）≈ 0.011 mS/cm²，幾乎關閉，與靜息相符。
去極化到 −40 mV 時 α_m 趨近極限 1.0 /ms，m∞ 大幅上升，正反饋點火。

Worked example: at V = −65 mV, α_m = 0.1×(−25)/(1−e^{2.5}) ≈ 0.224 /ms and β_m = 4e^{0} = 4 /ms, so m∞ ≈ 0.224/4.224 ≈ 0.053 and τ_m ≈ 0.24 ms. At this point the Na⁺ conductance = 120 × 0.053³ × h (h∞ is about 0.6) ≈ 0.011 mS/cm², almost closed, consistent with rest. On depolarisation to −40 mV, α_m approaches its limit of 1.0 /ms, m∞ rises sharply, and positive feedback ignites.

```mermaid
sequenceDiagram
  participant S as Stimulus 刺激
  participant M as Membrane 膜
  participant Na as Na channel 鈉通道
  participant K as K channel 鉀通道
  S->>M: 注入電流去極化
  M->>Na: m 閘快速開啟
  Na->>M: Na 內流再去極化
  M->>Na: h 閘緩慢關閉
  M->>K: n 閘緩慢開啟
  K->>M: K 外流復極化
  M->>M: 回到靜息與不應期
```

### 程式碼 Code（精簡但完整可讀版）

以下保留原稿的參數、速率函數與 Euler 積分骨架，刪去冗長繪圖細節；
在自己環境執行時需 numpy 與 matplotlib。注意 dt = 0.01 ms 對 m 閘已屬粗糙，
做收斂檢查時應把 dt 減半比較峰值變化，這是數值方法的紀律而非形式主義。

The following retains the parameters, rate functions, and Euler-integration skeleton of the original draft, while deleting lengthy plotting details; running it in your own environment requires numpy and matplotlib. Note that dt = 0.01 ms is already coarse for the m gate; when performing a convergence check, dt should be halved and the change in peak compared — this is discipline in numerical methods, not formalism.

```python
import numpy as np
from dataclasses import dataclass

@dataclass
class HHParameters:
    C_m: float = 1.0      # uF/cm^2
    g_Na: float = 120.0   # mS/cm^2
    g_K: float = 36.0
    g_L: float = 0.3
    E_Na: float = 50.0    # mV
    E_K: float = -77.0
    E_L: float = -54.4
    V_rest: float = -65.0

def alpha_m(V):
    return 1.0 if abs(V + 40.0) < 1e-7 else 0.1*(V+40.0)/(1.0-np.exp(-(V+40.0)/10.0))
def beta_m(V):  return 4.0*np.exp(-(V+65.0)/18.0)
def alpha_h(V): return 0.07*np.exp(-(V+65.0)/20.0)
def beta_h(V):  return 1.0/(1.0+np.exp(-(V+35.0)/10.0))
def alpha_n(V):
    return 0.1 if abs(V + 55.0) < 1e-7 else 0.01*(V+55.0)/(1.0-np.exp(-(V+55.0)/10.0))
def beta_n(V):  return 0.125*np.exp(-(V+65.0)/80.0)

def simulate(I_stim, t_end=50.0, dt=0.01, p=HHParameters()):
    n_steps = int(t_end/dt) + 1
    t = np.linspace(0.0, t_end, n_steps)
    V = np.full(n_steps, p.V_rest)
    def steady(a, b): return a/(a+b)
    m = np.full(n_steps, steady(alpha_m(V[0]), beta_m(V[0])))
    h = np.full(n_steps, steady(alpha_h(V[0]), beta_h(V[0])))
    n = np.full(n_steps, steady(alpha_n(V[0]), beta_n(V[0])))
    for i in range(1, n_steps):
        I_Na = p.g_Na * m[i-1]**3 * h[i-1] * (V[i-1]-p.E_Na)
        I_K  = p.g_K  * n[i-1]**4 * (V[i-1]-p.E_K)
        I_L  = p.g_L  * (V[i-1]-p.E_L)          # 原稿誤寫 V_L，已修正
        dV = (-I_Na - I_K - I_L + I_stim(t[i-1])) / p.C_m
        V[i] = V[i-1] + dV*dt
        m[i] = np.clip(m[i-1] + (alpha_m(V[i-1])*(1-m[i-1]) - beta_m(V[i-1])*m[i-1])*dt, 0, 1)
        h[i] = np.clip(h[i-1] + (alpha_h(V[i-1])*(1-h[i-1]) - beta_h(V[i-1])*h[i-1])*dt, 0, 1)
        n[i] = np.clip(n[i-1] + (alpha_n(V[i-1])*(1-n[i-1]) - beta_n(V[i-1])*n[i-1])*dt, 0, 1)
    return t, V, m, h, n

pulse = lambda t: 150.0 if 10.0 <= t <= 10.5 else 0.0   # uA/cm^2, 0.5 ms
t, V, m, h, n = simulate(pulse)
print(f"peak = {V.max():.1f} mV at {t[V.argmax()]:.2f} ms")
print(f"max dV/dt = {np.gradient(V, t).max():.0f} mV/ms")
```

### 如何解讀輸出 How to read the output

- 超閾脈衝（150 µA/cm² × 0.5 ms）：V 由 −65 mV 衝至約 +30 mV， overshoot 越過 0 mV，
  全程約 2 ms 量級；m 先衝高，h 隨後跌落，n 最慢升起——三條曲線的先後就是機制本身。

- Suprathreshold pulse (150 µA/cm² × 0.5 ms): V rushes from −65 mV to about +30 mV, with an overshoot beyond 0 mV, and the whole event is on the order of about 2 ms; m surges first, h then falls, and n rises most slowly — the ordering of the three curves is the mechanism itself.
- 閾下刺激（原稿 50 µA/cm² × 1 ms 視參數而定）：V 只作被動電緊張電位 electrotonic response 後衰減，
  證明全或無 all-or-none 不是刺激「不夠努力」，而是正反饋未被點火。

- Subthreshold stimulus (the original 50 µA/cm² × 1 ms, depending on parameters): V shows only a passive electrotonic response and then decays, proving that all-or-none behaviour is not a matter of the stimulus “not trying hard enough”, but of positive feedback not being ignited.
- 脈衝串（每 15 ms 一脈衝）：若間隔縮短至不應期內，後續脈衝會失敗或幅度下降，
  這直接對應起搏器與神經刺激的最高有效頻率。

- Pulse train (one pulse every 15 ms): if the interval is shortened into the refractory period, subsequent pulses fail or decrease in amplitude, which corresponds directly to the maximum effective frequency for pacemakers and nerve stimulation.
- 相平面 phase plane（dV/dt 對 V）：上升支與下降支形成迴圈，迴圈面積與形狀對通道阻斷劑敏感，
  是藥物篩選與模型辨識常用的指紋。

- Phase plane (dV/dt against V): the rising and falling branches form a loop, and the area and shape of the loop are sensitive to channel blockers, making it a commonly used fingerprint in drug screening and model identification.

```mermaid
stateDiagram-v2
  [*] --> Resting 靜息
  Resting --> Depolarising 去極化: 超閾刺激
  Resting --> Resting: 閾下刺激衰減
  Depolarising --> Overshoot 峰值
  Overshoot --> Repolarising 復極化: h 關閉 n 開啟
  Repolarising --> Hyperpolarised 超極化
  Hyperpolarised --> Resting: 泵與漏電流恢復
```

## Lab 2：負反饋模擬 Negative Feedback — Thermostat Model

### 目標與背景

以體溫為例比較開關控制與比例控制，並把模型升級為含代謝產熱、顫抖、出汗與衣物隔熱的生理版。
五個角色缺一不可：設定點 37 °C、感測器（核心與皮膚溫度受體）、比較器（下丘腦整合）、
控制器（自主神經輸出）、效應器（血管、汗腺、骨骼肌）。

Using body temperature as the example, compare on-off control with proportional control, and upgrade the model to a physiological version containing metabolic heat production, shivering, sweating, and clothing insulation. Five roles are all indispensable: the set point of 37 °C, the sensors (core and skin thermoreceptors), the comparator (hypothalamic integration), the controller (autonomic nervous output), and the effectors (blood vessels, sweat glands, and skeletal muscle).

熱平衡方程是 Lab 2 的核心，符號約定必須先講清，否則程式正負號必錯：

The heat-balance equation is the core of Lab 2, and the sign convention must be made clear first, otherwise the signs in the code will inevitably be wrong:

$$
C_{th} \frac{dT_{core}}{dt} = Q_{met} - Q_{conv} - Q_{rad} - Q_{evap}, \quad e = T_{set} - T_{core}
$$

C_th 為身體熱容量（J/°C，70 kg × 約 3500 J/(kg·°C) ≈ 245 kJ/°C），
Q_met 代謝產熱、Q_conv 對流傳導散熱、Q_rad 輻射散熱、Q_evap 蒸發散熱（皆 W），
e 為誤差。數值例子：淨熱流 +100 W 持續 600 s，ΔT = 100×600/245000 ≈ 0.24 °C——
身體熱慣性大，所以體溫是慢變量，控制器延遲的後果與神經元完全不同。

C_th is the heat capacity of the body (J/°C; 70 kg × about 3500 J/(kg·°C) ≈ 245 kJ/°C), Q_met is metabolic heat production, Q_conv is heat loss by convection and conduction, Q_rad is radiative heat loss, Q_evap is evaporative heat loss (all in W), and e is the error. Numerical example: a net heat flow of +100 W sustained for 600 s gives ΔT = 100×600/245000 ≈ 0.24 °C — the body has large thermal inertia, so body temperature is a slow variable, and the consequences of controller delay are completely different from those in a neuron.

比例控制律與穩態誤差：

The proportional control law and steady-state error:

$$
Q_{heat} = K_p \, e, \quad e_{ss} = \frac{Q_{loss}}{K_p}
$$

若散熱需 80 W 補償、Kp = 100 W/°C，則 e_ss = 0.8 °C，即系統必須「凍住 0.8 °C」
才產生足夠加熱——這不是程式 bug，而是純比例控制的結構性代價，
加積分項 integral action 才能消除，正如胰島素分泌的持續成分。

If heat loss requires 80 W of compensation and Kp = 100 W/°C, then e_ss = 0.8 °C; that is, the system must “stay frozen by 0.8 °C” in order to generate enough heating — this is not a code bug, but the structural cost of pure proportional control, which only integral action can eliminate, just like the sustained component of insulin secretion.

```mermaid
graph TD
  A[核心溫度上升] --> B[下丘腦整合]
  B --> C[血管舒張]
  B --> D[汗腺分泌]
  C --> E[皮膚散熱增加]
  D --> F[蒸發散熱增加]
  E --> G[核心溫度回落]
  F --> G
  G --> B
```

### 程式碼 Code（修正版骨架）

原稿干擾處理在每一步把 ambient 重複累加，跑久了環境溫度會無限漂移；
修正原則是「事件只觸發一次」：用旗標或直接指定該時刻起的新 ambient 值。
同理生理版的挑戰清單應寫絕對溫度而非增量混用。

In the original draft, the disturbance handling repeatedly accumulated ambient at every step, so if run for a long time the ambient temperature would drift without bound; the correction principle is that “an event triggers only once”: use a flag, or directly specify the new ambient value from that moment onward. Likewise, the challenge list in the physiological version should state absolute temperatures rather than mixing in increments.

```python
import numpy as np

class BasicThermostat:
    def __init__(self, setpoint=37.0, ambient=20.0, C=100.0,
                 Q_heat_max=500.0, hysteresis=0.5, Kp=100.0):
        self.setpoint, self.ambient, self.C = setpoint, ambient, C
        self.Q_max, self.hyst, self.Kp = Q_heat_max, hysteresis, Kp
        self.T, self.heating_on = setpoint, True

    def heat_loss(self):
        k = 0.1 * self.Q_max / (self.setpoint - 20.0)  # W/degC, 示範值
        return k * (self.T - self.ambient)

    def step(self, dt, mode="on_off"):
        if mode == "on_off":
            if self.T < self.setpoint - self.hyst: self.heating_on = True
            elif self.T > self.setpoint + self.hyst: self.heating_on = False
            Q = (self.Q_max if self.heating_on else 0.0) - self.heat_loss()
        else:  # proportional
            Q = np.clip(self.Kp*(self.setpoint - self.T), -500.0, self.Q_max) - self.heat_loss()
        self.T += (Q / self.C) * dt
        return self.T

    def simulate(self, duration=600.0, dt=1.0, mode="on_off", events=None):
        # events: list of (time, new_ambient) 絕對值, 只在跨越時刻套用一次
        events = sorted(events or [])
        t = np.arange(0.0, duration + dt, dt)
        T = np.zeros_like(t)
        for i, ti in enumerate(t):
            while events and ti >= events[0][0]:
                self.ambient = events.pop(0)[1]
            T[i] = self.step(dt, mode)
        return t, T

for mode in ("on_off", "proportional"):
    th = BasicThermostat()
    t, T = th.simulate(mode=mode, events=[(200.0, 10.0)])  # 200 s 冷鋒: 環境降至 10 C
    print(mode, f"final T = {T[-1]:.2f} C, range = {T.min():.2f}..{T.max():.2f} C")
```

生理版在同一骨架上加三個效應器：T_core 低於顫抖門檻（原稿 35.5 °C 示範值）時
Q_met 額外增加；高於出汗門檻（37.2 °C）時汗率隨誤差上升，
Q_evap = ṁ × 2.4×10⁶ J/kg；衣物以 clo 值換算熱阻 R = clo × 0.155 m²·°C/W。
寫報告時必須標明這些門檻是教學示範參數，個體差異與適應 acclimatisation 會令真值漂移。

The physiological version adds three effectors on the same skeleton: when T_core falls below the shivering threshold (the original demonstrative value of 35.5 °C), Q_met increases additionally; when it rises above the sweating threshold (37.2 °C), sweat rate rises with error, with Q_evap = ṁ × 2.4×10⁶ J/kg; clothing is converted through its clo value to a thermal resistance R = clo × 0.155 m²·°C/W. When writing a report, these thresholds must be identified as teaching demonstration parameters; individual differences and acclimatisation will make the true values drift.

### 如何解讀輸出

- 開關控制：溫度在 36.5–37.5 °C 遲滯帶內鋸齒振盪，平均誤差小但效應器頻繁全開全關，
  對應顫抖陣發與保溫箱加熱器繼電器壽命問題。

- On-off control: temperature oscillates in a sawtooth pattern within the hysteresis band of 36.5–37.5 °C; the mean error is small, but the effector frequently switches fully on and fully off, corresponding to bursts of shivering and to the relay-life problem of incubator heaters.
- 比例控制：曲線平滑但停在設定點之下，殘差大小由上式 e_ss 預測；加大 Kp 縮小誤差，
  卻在有感測延遲時引發振盪——增益與延遲的取捨是控制工程的永恆主題。

- Proportional control: the curve is smooth but settles below the set point, with the size of the residual predicted by the e_ss expression above; increasing Kp reduces the error, yet induces oscillation when sensing delay is present — the trade-off between gain and delay is the eternal theme of control engineering.
- 冷挑戰（環境 22 → 10 °C）：皮膚溫度先跌、核心後跌，顫抖產熱上升；
  熱挑戰（→ 40 °C）：出汗與蒸發散熱接管，汗率飽和後核心溫度失控上升，即中暑 heat stroke 的模型語言。

- Cold challenge (ambient 22 → 10 °C): skin temperature falls first and core temperature later, while shivering heat production rises; heat challenge (→ 40 °C): sweating and evaporative heat loss take over, and after sweat rate saturates, core temperature rises out of control — this is the model language for heat stroke.

```mermaid
classDiagram
  class Sensor 感測器 {
    +measure()
  }
  class Controller 控制器 {
    +setpoint
    +gain Kp
    +compute_error()
  }
  class Effector 效應器 {
    +actuate()
  }
  class Plant 被控對象 {
    +state
    +disturbance()
  }
  Sensor --> Controller
  Controller --> Effector
  Effector --> Plant
  Plant --> Sensor
```

## Deep Dive 1 靜息電位：Nernst 與 GHK 的推導

中文說明：單一離子達電化學平衡時，濃度梯度的化學驅動力與電場力抵銷，
得 Nernst 方程；多離子同時通透時，靜息電位是各反轉電位以電導為權重的加權平均，
Goldman 1943 的 GHK 式以通透性 permeability 表述同一思想。

Chinese explanation: when a single ion reaches electrochemical equilibrium, the chemical driving force of the concentration gradient cancels the force of the electric field, giving the Nernst equation; when multiple ions are simultaneously permeant, the resting potential is a conductance-weighted average of the individual reversal potentials, and the GHK equation of Goldman 1943 expresses the same idea in terms of permeability.

$$
E_X = \frac{RT}{zF}\ln\frac{[X]_{out}}{[X]_{in}}, \quad
V_m \approx \frac{g_K E_K + g_{Na} E_{Na} + g_{Cl} E_{Cl}}{g_K + g_{Na} + g_{Cl}}
$$

R = 8.314 J/(mol·K)，T = 310 K，F = 96485 C/mol，z 為價數。

R = 8.314 J/(mol·K), T = 310 K, F = 96485 C/mol, and z is the valence.
worked example：E_K = 26.7 × ln(5/140) = 26.7 × (−3.33) ≈ −89 mV；
若靜息電導比 g_K : g_Na = 1 : 0.04（忽略 Cl⁻），V_m ≈ (−89 + 0.04×61)/1.04 ≈ −83 mV，
比實測 −65 至 −70 mV 更負，提示 Cl⁻ 電導與泵的電生性 electrogenic 貢獻不可忽略。
真實案例：血鉀由 5 升至 8 mmol/L，E_K 變為 26.7×ln(8/140) ≈ −76 mV，
膜去極化令 Na⁺ 通道失活、心肌傳導變慢，心電圖出現高尖 T 波——化學數字直接變成波形。

Worked example: E_K = 26.7 × ln(5/140) = 26.7 × (−3.33) ≈ −89 mV; if the resting conductance ratio is g_K : g_Na = 1 : 0.04 (ignoring Cl⁻), then V_m ≈ (−89 + 0.04×61)/1.04 ≈ −83 mV, more negative than the measured −65 to −70 mV, indicating that Cl⁻ conductance and the electrogenic contribution of the pump cannot be ignored. Real case: when blood potassium rises from 5 to 8 mmol/L, E_K becomes 26.7×ln(8/140) ≈ −76 mV; membrane depolarisation inactivates Na⁺ channels and slows cardiac conduction, and tall peaked T waves appear on the electrocardiogram — a chemical number turns directly into a waveform.

## Deep Dive 2 閾值與全或無：正反饋的點火條件

中文說明：閾值不是膜上刻的一條線，而是「Na⁺ 內流增益恰好壓過 K⁺ 與漏電流」的分岔點。
刺激太弱，電緊張電位衰減；越過分岔，m 閘再生性開啟，波形由通道動力學決定而非刺激大小。
這解釋了為何把刺激由 150 降至 100 µA/cm²（練習題 1）可能峰值幾乎不變，
再降一點卻完全失敗——中間沒有「半個動作電位」。

Chinese explanation: threshold is not a line carved into the membrane, but the bifurcation point at which “the gain of Na⁺ influx just overcomes K⁺ and leak currents”. If the stimulus is too weak, the electrotonic potential decays; once the bifurcation is crossed, the m gate opens regeneratively and the waveform is determined by channel kinetics rather than stimulus size. This explains why reducing the stimulus from 150 to 100 µA/cm² (Exercise 1) may leave the peak almost unchanged, while reducing it a little further causes complete failure — there is no “half an action potential” in between.

worked example：以 C_m = 1 µF/cm² 估計，把膜由 −65 充至 −55 mV 需電荷
Q = CΔV = 1×10⁻⁶ × 0.01 = 1×10⁻⁸ C/cm² = 10 nC/cm²；
150 µA/cm² × 0.5 ms 注入 75 nC/cm²，遠超此數，餘量用於抵銷同時流出的漏與 K⁺ 電流。
真實案例：局部麻醉藥 lidocaine 阻斷 Na⁺ 通道、抬高有效閾值；
其使用依賴性 use-dependence 使高頻放電的痛覺纖維先被阻斷，是藥理與模型相遇之處。

Worked example: estimating with C_m = 1 µF/cm², charging the membrane from −65 to −55 mV requires charge Q = CΔV = 1×10⁻⁶ × 0.01 = 1×10⁻⁸ C/cm² = 10 nC/cm²; 150 µA/cm² × 0.5 ms injects 75 nC/cm², far more than this, with the surplus used to offset leak and K⁺ currents flowing out at the same time. Real case: the local anaesthetic lidocaine blocks Na⁺ channels and raises the effective threshold; its use-dependence makes high-frequency-firing pain fibres block first, which is where pharmacology meets the model.

## Deep Dive 3 不應期與最高放電頻率

中文說明：絕對不應期 absolute refractory period 內 h 閘未復原，再強刺激也無效；
相對不應期 relative refractory period 內 n 閘仍開、膜超極化，需要更強刺激。
兩者共同給出編碼上限：頻率編碼 frequency coding 再高也越不過通道復原速度。

Chinese explanation: during the absolute refractory period the h gate has not recovered, so even a stronger stimulus is ineffective; during the relative refractory period the n gate is still open and the membrane is hyperpolarised, so a stronger stimulus is required. Together they set the coding ceiling: however high frequency coding goes, it cannot exceed the speed of channel recovery.

worked example：若絕對不應期約 1.5 ms、相對不應期再約 2 ms，
可持續放電上限約 1/(0.0035) ≈ 286 Hz 量級；原稿預期輸出絕對約 1.85 ms、相對約 2.20 ms，
合計約 4 ms，對應約 250 Hz。真實案例：心肌動作電位平台期 plateau 長達約 200–300 ms，
不應期隨之拉長，保護心臟不被強直收縮 tetanus 鎖死——同一機制在神經是限速，在心臟是保命。

Worked example: if the absolute refractory period is about 1.5 ms and the relative refractory period about another 2 ms, the upper limit for sustained firing is on the order of 1/(0.0035) ≈ 286 Hz; the expected output in the original draft gives an absolute period of about 1.85 ms and a relative period of about 2.20 ms, totalling about 4 ms, corresponding to about 250 Hz. Real case: the plateau of the cardiac action potential lasts about 200–300 ms, and the refractory period lengthens accordingly, protecting the heart from being locked in tetanus — the same mechanism is a speed limit in nerves and life-saving in the heart.

## Deep Dive 4 比例、積分與延遲：為何生理控制器會振盪

中文說明：純比例留穩態誤差，加積分消除誤差但引入相位滯後；
感測與效應延遲（血液循環、激素半衰期）再加滯後，總相位達 180° 時負反饋變正反饋而振盪。
Cheyne-Stokes 呼吸、血糖控制中的低血糖反彈，都是延遲加高增益的臨床面孔。

Chinese explanation: pure proportional control leaves a steady-state error, while adding integral action eliminates the error but introduces phase lag; sensing and effector delays (blood circulation, hormone half-life) add further lag, and when the total phase reaches 180°, negative feedback becomes positive feedback and oscillates. Cheyne-Stokes respiration and hypoglycaemic rebound in blood-glucose control are both clinical faces of delay plus high gain.

$$
u(t) = K_p e(t) + K_i \int_0^t e(\tau)\,d\tau + K_d \frac{de}{dt}
$$

u 為控制輸出，K_p、K_i、K_d 為比例、積分、微分增益。

u is the control output, and K_p, K_i, and K_d are the proportional, integral, and derivative gains.
worked example：Lab 2 中 Kp = 100 W/°C、需補償 80 W，e_ss = 0.8 °C；
若加 K_i 使積分項在 10 分鐘內累積 80 W，則平均誤差只需約 80/(K_i×600)，
取 K_i = 0.5 W/(°C·s) 得平均誤差約 0.27 °C 且最終趨零，代價是冷挑戰後可能過衝 overshoot。
真實案例：人工胰臟的胰島素作用延遲約 30–60 分鐘，演算法必須預測而非追趕，
這是分歧 3 中前饋論證的工程落點。

Worked example: in Lab 2, Kp = 100 W/°C and 80 W must be compensated, so e_ss = 0.8 °C; if K_i is added so that the integral term accumulates 80 W within 10 minutes, the mean error need only be about 80/(K_i×600); taking K_i = 0.5 W/(°C·s) gives a mean error of about 0.27 °C, ultimately tending to zero, at the cost of possible overshoot after a cold challenge. Real case: insulin action in the artificial pancreas is delayed by about 30–60 minutes, so the algorithm must predict rather than chase; this is the engineering landing point of the feedforward argument in Disagreement 3.

## Deep Dive 5 從體溫到血糖：同一閉環、不同時間常數

中文說明：把 Lab 2 的骨架換上血糖：設定點約 5 mmol/L，感測器是胰島 β 細胞的葡萄糖感測，
效應器是胰島素（降糖）與胰高血糖素（升糖）這對拮抗激素 antagonistic pair，
恰如顫抖與出汗。差別在時間常數與飽和：胰島素分泌與作用以分鐘至小時計，
且效應器只有「注入」沒有「抽走」，低血糖時只能停泵加進食。

Chinese explanation: replace the Lab 2 skeleton with blood glucose: the set point is about 5 mmol/L, the sensor is glucose sensing by pancreatic β cells, and the effectors are insulin (lowering glucose) and glucagon (raising glucose), an antagonistic pair just like shivering and sweating. The difference lies in time constants and saturation: insulin secretion and action are measured in minutes to hours, and the effector can only “inject” and cannot “withdraw”, so during hypoglycaemia one can only stop the pump and eat.

worked example：餐後血糖由 5 升至 9 mmol/L，誤差 e = −4 mmol/L；
若控制器增益等效為每 mmol/L 誤差追加 1 U 胰島素，追加量約 4 U，
而 1 U 約降血糖 2–3 mmol/L（個體差異大，僅示範量級），理論降幅 8–12 mmol/L 明顯過衝，
說明增益必須按胰島素敏感度校準且要計入已注入未作用的 insulin on board。
真實案例：1 型糖尿病患者 β 細胞失效，感測與效應同時外包給 CGM 與泵，
閉環演算法的每一次過衝都可能變成夜間低血糖——模型誤差在此是安全問題，不只是分數問題。

Worked example: after a meal, blood glucose rises from 5 to 9 mmol/L, so the error is e = −4 mmol/L; if the controller gain is equivalent to adding 1 U of insulin per mmol/L of error, the added amount is about 4 U, while 1 U lowers blood glucose by about 2–3 mmol/L (with large individual differences; this only demonstrates the order of magnitude), giving a theoretical fall of 8–12 mmol/L, a clear overshoot, which shows that gain must be calibrated to insulin sensitivity and must account for insulin on board that has been injected but has not yet acted. Real case: in people with type 1 diabetes, β cells have failed, and sensing and effecting are both outsourced to CGM and a pump; every overshoot of the closed-loop algorithm can become nocturnal hypoglycaemia — model error here is a safety problem, not merely a marks problem.

## 10 個深度問題

1. 為何靜息電位接近 E_K 而非 E_Na？若細胞外 K⁺ 加倍，靜息電位與興奮性各如何變？

1. Why is the resting potential close to E_K rather than E_Na? If extracellular K⁺ doubles, how do the resting potential and excitability each change?
2. m³h 與 n⁴ 的冪次在機制上暗示什麼？把 m³ 改成 m¹，波形會如何變？

2. What do the powers in m³h and n⁴ imply mechanistically? If m³ is changed to m¹, how will the waveform change?
3. 閾值既然不是固定電位，為何教科書仍寫約 −55 mV？哪些條件會移動它？

3. Since threshold is not a fixed potential, why do textbooks still write about −55 mV? Which conditions move it?
4. 刺激電流減半而峰值不變、再減卻完全失敗，如何用正反饋分岔解釋？

4. If the stimulus current is halved and the peak is unchanged, but a further reduction causes complete failure, how can this be explained using positive-feedback bifurcation?
5. 絕對與相對不應期的離子機制有何不同？它們如何限制頻率編碼？

5. How do the ionic mechanisms of the absolute and relative refractory periods differ? How do they limit frequency coding?
6. 純比例體溫控制為何必然留穩態誤差？加大 Kp 的代價是什麼？

6. Why does pure proportional control of body temperature necessarily leave a steady-state error? What is the cost of increasing Kp?
7. 開關控制的遲滯帶寬如何取捨振盪幅度與切換頻率？對器械壽命有何含意？

7. How does the hysteresis bandwidth of on-off control trade off oscillation amplitude against switching frequency? What are the implications for device life?
8. 發燒與中暑在模型語言上有何根本不同？退燒藥作用在哪一個方塊？

8. In model language, what is the fundamental difference between fever and heat stroke? On which block do antipyretic drugs act?
9. 延遲如何令負反饋振盪？舉一個生理與一個器械例子並指出延遲來源。

9. How does delay make negative feedback oscillate? Give one physiological and one device example, and identify the source of delay in each.
10. 把體溫閉環遷移到血糖時，哪些方塊一一對應、哪些假設失效？

10. When the body-temperature closed loop is transferred to blood glucose, which blocks correspond one-to-one, and which assumptions fail?

## 詳解 1 靜息電位與高鉀

靜息時 K⁺ 漏通道開放最多，g_K 遠大於 g_Na，加權平均自然靠向 E_K ≈ −89 mV，
實測 −65 至 −70 mV 是 Na⁺、Cl⁻ 電導與電生性泵共同拉回的結果。
細胞外 K⁺ 由 5 升至 10 mmol/L：E_K = 26.7×ln(10/140) ≈ −70 mV，
靜息去極化約十餘毫伏，起初更接近閾值而易興奮，持續則令 h 閘失活、反而傳導阻滯，
這正是高鉀血症先興奮後抑制的心電圖進程。計算要點：用 ln 而非 log₁₀ 時係數是 26.7，
用 log₁₀ 則係數約 61.5 mV，混用是考試與程式共同的經典錯誤。

At rest, K⁺ leak channels are open the most and g_K is far greater than g_Na, so the weighted average naturally leans towards E_K ≈ −89 mV; the measured −65 to −70 mV is the result of Na⁺ and Cl⁻ conductances and the electrogenic pump pulling it back together. If extracellular K⁺ rises from 5 to 10 mmol/L, E_K = 26.7×ln(10/140) ≈ −70 mV, and the resting potential depolarises by more than ten millivolts; initially it is closer to threshold and more excitable, but if sustained it inactivates the h gate and instead causes conduction block, which is exactly the electrocardiographic progression of hyperkalaemia, first excitatory and then inhibitory. Calculation point: when using ln rather than log₁₀ the coefficient is 26.7, whereas with log₁₀ the coefficient is about 61.5 mV; mixing them up is a classic error in both examinations and code.

## 詳解 2 冪次與閘門亞基

冪次可理解為需要多個獨立門控粒子同時處於允許態，通道才導通：
Na⁺ 通道約需三個 m 型活化門加一個 h 型失活門，K⁺ 通道約四個 n 型門。
把 m³ 改 m¹ 後，電導隨 m 線性而非陡峭上升，上升相變慢、閾值變模糊，
小去極化也會漏出可觀 Na⁺ 電流，全或無特性削弱。
這說明冪次不是擬合裝飾，而是製造陡峭開關特性的數學手段；
現代結構生物學顯示通道確有多個電壓感測域，與此圖像定性一致。

The powers can be understood as requiring several independent gating particles to be simultaneously in the permissive state before the channel conducts: the Na⁺ channel requires about three m-type activation gates plus one h-type inactivation gate, and the K⁺ channel about four n-type gates. After changing m³ to m¹, conductance rises linearly with m rather than steeply, the upstroke slows, threshold becomes blurred, and even small depolarisations leak appreciable Na⁺ current, weakening the all-or-none character. This shows that the powers are not fitting decoration, but a mathematical means of creating steep switching behaviour; modern structural biology shows that channels indeed have multiple voltage-sensing domains, qualitatively consistent with this picture.

## 詳解 3 閾值的條件依賴

−55 mV 是在典型離子濃度、溫度與刺激時程下的經驗值。
細胞外 Ca²⁺ 升高會屏蔽膜表面電荷、令通道感測到的電場變弱，閾值上升；
溫度下降令 α、β 速率變慢（Q₁₀ 約 2–3），同樣刺激更難點火；
前一個脈衝留下的 h 失活與 n 開啟，也令下一個脈衝的有效閾值暫時升高，即相對不應期。
所以閾值應表述為「在給定狀態與刺激波形下，正反饋增益等於一的邊界」，
寫程式掃描刺激強度找臨界值，比背一個數字更接近真相。

−55 mV is an empirical value under typical ion concentrations, temperature, and stimulus duration. Raised extracellular Ca²⁺ shields membrane surface charge and weakens the electric field sensed by channels, raising threshold; lowered temperature slows the α and β rates (Q₁₀ about 2–3), making the same stimulus harder to ignite; h inactivation and n opening left over from the previous pulse also temporarily raise the effective threshold for the next pulse, which is the relative refractory period. Threshold should therefore be expressed as “the boundary at which positive-feedback gain equals one, given the state and stimulus waveform”; scanning stimulus strength in code to find the critical value is closer to the truth than memorising a number.

## 詳解 4 全或無與分岔

膜方程的右側對 V 是非線性的：去極化開 m、m 開增 Na⁺ 內流、內流再去極化。
刺激 150 與 100 µA/cm² 都把 V 推過分岔點，之後軌跡由通道動力學主導，
峰值由 E_Na 與 h、n 的競賽決定，故幾乎相同；刺激再降至分岔以下，
漏與 K⁺ 電流把 V 拉回靜息，只剩電緊張電位。
以電荷估計：充至閾值需約 10 nC/cm²，100 µA/cm² × 0.5 ms = 50 nC/cm² 仍有餘量，
降至 20 µA/cm² × 0.5 ms = 10 nC/cm² 便在臨界附近，結果對參數極敏感。

The right-hand side of the membrane equation is nonlinear in V: depolarisation opens m, opening m increases Na⁺ influx, and the influx depolarises further. Stimuli of 150 and 100 µA/cm² both push V past the bifurcation point, after which the trajectory is dominated by channel kinetics and the peak is determined by the contest between E_Na and h and n, so the peaks are almost identical; if the stimulus is reduced below the bifurcation, leak and K⁺ currents pull V back to rest, leaving only an electrotonic potential. Estimated by charge: charging to threshold requires about 10 nC/cm², and 100 µA/cm² × 0.5 ms = 50 nC/cm² still leaves a margin, whereas reducing to 20 µA/cm² × 0.5 ms = 10 nC/cm² puts the system near the critical point, where the result is extremely sensitive to parameters.

## 詳解 5 不應期的機制分工

絕對不應期：h 閘關閉，Na⁺ 通道處於失活態 inactive 而非僅僅關閉 closed，
無論刺激多大都無法再開，必須等復極化令 h 復原。
相對不應期：h 已部分復原，但 n 閘仍開、K⁺ 外流強、膜超極化，
更強刺激仍可點火，只是峰值較小、傳導較慢。
頻率上限估計見 Deep Dive 3：總不應期約 4 ms 對應約 250 Hz；
軸突以頻率編碼刺激強度時，強刺激的資訊在到達上限後被壓縮，
這是感覺系統需要多條纖維並行分工的原因之一。

Absolute refractory period: the h gate is closed and Na⁺ channels are in the inactive state rather than merely closed, so however large the stimulus, they cannot reopen until repolarisation restores h. Relative refractory period: h has partly recovered, but the n gate is still open, K⁺ efflux is strong, and the membrane is hyperpolarised, so a stronger stimulus can still ignite it, only with a smaller peak and slower conduction. For the frequency-ceiling estimate, see Deep Dive 3: a total refractory period of about 4 ms corresponds to about 250 Hz; when an axon encodes stimulus intensity by frequency, the information carried by strong stimuli is compressed once the ceiling is reached, which is one reason sensory systems need multiple fibres working in parallel.

## 詳解 6 穩態誤差與增益代價

比例控制輸出正比於誤差，要持續輸出補償散熱的 80 W，就必須持續保留誤差：
e_ss = 80/Kp，Kp = 100 時為 0.8 °C，Kp = 400 時縮至 0.2 °C。
代價有三：感測噪聲被放大四倍、效應器更易飽和、延遲下相位裕度 phase margin 變小而振盪。
生理系統的解法是多效應器加積分樣機制，如激素的持續分泌；
器械的解法是 PI/PID 加抗積分飽和 anti-windup。只調大 Kp 而不看延遲，
是把 Lab 2 的平滑曲線親手調成鋸齒的捷徑。

Proportional-control output is proportional to error, so to output continuously the 80 W that compensates for heat loss, error must be retained continuously: e_ss = 80/Kp, which is 0.8 °C when Kp = 100 and shrinks to 0.2 °C when Kp = 400. The costs are threefold: sensor noise is amplified fourfold, the effector saturates more easily, and phase margin under delay becomes smaller, causing oscillation. The physiological solution is multiple effectors plus integral-like mechanisms, such as sustained hormone secretion; the device solution is PI/PID control with anti-windup. Merely turning Kp up without looking at delay is the shortcut to tuning the smooth curve of Lab 2 into a sawtooth with your own hands.

## 詳解 7 遲滯帶寬的取捨

遲滯帶越寬，溫度振盪幅度越大但切換越疏；帶越窄，溫度越貼近設定點，
但加熱器頻繁啟停，繼電器與壓縮機壽命縮短，且每次啟動的暫態浪費能量。
以原稿 ±0.5 °C 為例，振盪峰峰值至少 1 °C 加上熱慣性過衝；
保溫箱若把帶寬收至 ±0.1 °C，必須改用比例或 PWM 調功而非機械開關。
生理對應是顫抖的陣發性：身體寧可容忍小幅波動，也不願肌肉持續全功率顫抖。

The wider the hysteresis band, the larger the temperature-oscillation amplitude but the sparser the switching; the narrower the band, the closer temperature stays to the set point, but the heater starts and stops frequently, shortening the life of relays and compressors, and the transient at each start wastes energy. Taking the original ±0.5 °C as an example, the peak-to-peak oscillation is at least 1 °C plus thermal-inertia overshoot; if an incubator narrows the band to ±0.1 °C, it must switch to proportional or PWM power control rather than mechanical switching. The physiological counterpart is the paroxysmal nature of shivering: the body would rather tolerate small fluctuations than have muscles shiver continuously at full power.

## 詳解 8 發燒對中暑

發燒 fever 是 set point 被前列腺素上調至例如 38.5 °C，控制器正常工作：
患者覺得冷、血管收縮、顫抖產熱，體溫被「主動推高」。
中暑 hyperthermia 是 set point 不變但散熱效應器飽和或失效，
熱負荷超過出汗與血管舒張上限，體溫被動失控。
退燒藥 antipyretic 抑制前列腺素合成、把 set point 拉回，故對發燒有效、對中暑無效，
中暑需要物理降溫——在方塊圖上，一個改目標、一個補效應器，治療完全不同。

Fever is the set point being raised by prostaglandins to, for example, 38.5 °C, with the controller working normally: the patient feels cold, blood vessels constrict, shivering produces heat, and body temperature is “actively pushed up”. Hyperthermia is the set point remaining unchanged while heat-loss effectors saturate or fail, so the heat load exceeds the limits of sweating and vasodilation and body temperature runs away passively. Antipyretic drugs inhibit prostaglandin synthesis and pull the set point back down, so they are effective for fever and ineffective for heat stroke, which requires physical cooling — on the block diagram, one changes the target and the other supplements the effector, and the treatments are completely different.

## 詳解 9 延遲引發振盪

負反饋靠「看到誤差才修正」；若量測或作用延遲達振盪週期的四分之一量級，
修正到達時誤差已反號，修正反而推波助瀾。
生理例：Cheyne-Stokes 呼吸中，血液循環延遲令腦幹對 CO₂ 的感知落後，
通氣量週期性 waxing-waning。器械例：人工胰臟中 CGM 量測間質液而非血液、
胰島素皮下吸收緩慢，雙重延遲令激進增益造成餐後低血糖振盪。
對策是降低增益、加微分或預測項、或引入前饋，三者都在用資訊換穩定。

Negative feedback relies on “correcting only after seeing the error”; if measurement or actuation delay reaches the order of one quarter of the oscillation period, the error has already changed sign by the time the correction arrives, and the correction instead adds fuel to the fire. Physiological example: in Cheyne-Stokes respiration, blood-circulation delay makes the brainstem perception of CO₂ lag behind, and ventilation waxes and wanes periodically. Device example: in the artificial pancreas, CGM measures interstitial fluid rather than blood, and subcutaneous insulin absorption is slow; this double delay makes aggressive gain cause postprandial hypoglycaemic oscillation. The countermeasures are to lower the gain, add derivative or predictive terms, or introduce feedforward — all three trade information for stability.

## 詳解 10 體溫到血糖的遷移與失效點

對應關係：設定點 37 °C 對約 5 mmol/L；溫度受體對 β 細胞葡萄糖感測；
下丘腦對胰島 α/β 細胞的拮抗分泌；顫抖/出汗對胰高血糖素/胰島素；
冷熱挑戰對禁食/進餐。失效點有四：其一，血糖效應器不對稱，胰島素只能降、不能被回收；
其二，餐食擾動是快速大脈衝而非緩慢環境變化，前饋不可或缺；
其三，運動同時改變胰島素敏感度，即被控對象參數本身在變；
其四，低血糖的代價遠高於高血糖的短期代價，控制器目標必須非對稱。
能說清這四點，才算把閉環概念學活，而非只會換標籤。

Correspondences: the set point of 37 °C corresponds to about 5 mmol/L; thermoreceptors correspond to glucose sensing by β cells; the hypothalamus corresponds to antagonistic secretion by pancreatic α/β cells; shivering/sweating correspond to glucagon/insulin; and cold/heat challenges correspond to fasting/eating. There are four failure points: first, the blood-glucose effectors are asymmetric, since insulin can only lower glucose and cannot be recovered; second, the meal disturbance is a fast, large pulse rather than a slow environmental change, so feedforward is indispensable; third, exercise simultaneously changes insulin sensitivity, meaning the parameters of the plant itself are changing; fourth, the cost of hypoglycaemia is far higher than the short-term cost of hyperglycaemia, so the controller objective must be asymmetric. Only if you can state these four points clearly have you learned the closed-loop concept as something alive, rather than merely swapping labels.

## 實驗室練習題 Exercises

### Exercise 1：Hodgkin-Huxley 模型分析

1. 把刺激由 150 降至 100 µA/cm²，記錄峰值、上升時間、時程的變化，並以詳解 4 解釋。

1. Reduce the stimulus from 150 to 100 µA/cm², record the changes in peak, rise time, and duration, and explain them using Detailed Solution 4.
2. 繼續二分搜尋臨界刺激強度，報告閾值電流與對應的 V 峰值是否呈全或無跳變。

2. Continue with a bisection search for the critical stimulus strength, and report the threshold current and whether the corresponding V peak shows an all-or-none jump.
3. 計算最大 dV/dt，說明它為何是 Na⁺ 通道可用性的指標，並預測 lidocaine 加入後的變化。

3. Calculate the maximum dV/dt, explain why it is an indicator of Na⁺ channel availability, and predict the change after lidocaine is added.
4. 把 dt 由 0.01 改為 0.005 ms 重跑，峰值變化多少？這是你的數值誤差估計。

4. Change dt from 0.01 to 0.005 ms and rerun; by how much does the peak change? This is your numerical-error estimate.

### Exercise 2：負反饋系統設計（血糖）

設計血糖調節模型：設定點 5 mM，胰島素與胰高血糖素為拮抗效應器，
模擬餐後升高與禁食降低；寫明每個增益的單位、延遲假設與飽和上限，
並指出你的模型在哪一點會低估低血糖風險（對照詳解 10）。

Design a blood-glucose regulation model: set point 5 mM, with insulin and glucagon as antagonistic effectors, simulating postprandial rise and fasting fall; state the units of each gain, the delay assumptions, and the saturation limits, and point out at which point your model will underestimate hypoglycaemia risk (compare Detailed Solution 10).

### 預期輸出 Expected output（量級參考）

```text
BMED2302 Lab 5 - Hodgkin-Huxley Model
peak amplitude approx +30 mV, rise time approx 0.85 ms
duration approx 2.15 ms, max dV/dt several hundred mV/ms
absolute refractory approx 1.85 ms, relative approx 2.20 ms
Thermostat: on-off oscillates inside hysteresis band
proportional settles below setpoint with steady-state error
```

實際數字隨參數、dt 與刺激波形而變；報告時應同時給參數表，
只貼一張圖而無參數的結果不可重現，也不符合 BME 的工程紀律。

Actual numbers vary with parameters, dt, and stimulus waveform; when reporting, a parameter table should be given at the same time, because a result that pastes only a figure without parameters is not reproducible and does not conform to the engineering discipline of BME.

## 本週小結與銜接

本週用同一套控制語言打通兩個尺度：毫秒的通道正反饋與分鐘的體溫負反饋。
記住四個可遷移的量——誤差、增益、延遲、飽和——往後心血管調節、呼吸控制、
內分泌與醫療器械控制都會重複出現。下一週進入心血管系統時，
壓力受體反射 baroreflex 正是本週閉環加上搏動性被控對象的版本。

This week uses the same control language to connect two scales: millisecond channel positive feedback and minute-scale body-temperature negative feedback. Remember four transferable quantities — error, gain, delay, and saturation — which will recur in cardiovascular regulation, respiratory control, endocrinology, and medical-device control. When we enter the cardiovascular system next week, the baroreflex will be exactly this week's closed loop plus a pulsatile plant.
