# Week 5 Notes — Homeostasis & Excitable Tissues (BMED2302)

> 本週主線：身體如何用負反饋守住內環境（homeostasis 穩態），以及可興奮細胞
> （excitable tissues，如神經元與心肌）如何用離子通道把「偏差」變成快速電訊號。
> 讀完本筆記，你應能定量計算膜電位、傳導速度、心輸出量與血糖調節，
> 並把這些模型對應到 CGM、人工胰臟、心律調節器與神經接口等 BME 裝置。

> This week's main thread: how the body uses negative feedback to defend the internal environment (homeostasis), and how excitable tissues, such as neurons and cardiac muscle, use ion channels to turn a deviation into a rapid electrical signal. After reading these notes, you should be able to calculate membrane potential, conduction velocity, cardiac output and blood-glucose regulation quantitatively, and map these models onto BME devices such as CGM, the artificial pancreas, pacemakers and neural interfaces.

## 中英對照術語表 Bilingual Terminology

| English | 中文 | 一句定義 |
|---|---|---|
| Homeostasis | 穩態／恆定性 | 維持內環境相對穩定的動態平衡 |
| Milieu intérieur | 內環境 | 細胞浸泡其中的細胞外液環境 |
| Set point | 設定點 | 調節系統要守住的目標值或範圍 |
| Negative feedback | 負反饋 | 輸出抑制初始偏差的迴路 |
| Positive feedback | 正反饋 | 輸出放大初始偏差的迴路 |
| Sensor / receptor | 感測器／感受器 | 偵測實際值的結構 |
| Integrating centre | 整合中樞 | 比較設定點與實際值並下指令 |
| Effector | 效應器 | 執行糾正反應的器官或組織 |
| Resting membrane potential | 靜息膜電位 | 未興奮時膜內外的電位差 |
| Action potential | 動作電位 | 膜電位的快速全或無瞬變 |
| Depolarisation | 去極化 | 膜電位向正值移動 |
| Repolarisation | 復極化 | 膜電位回到靜息水平 |
| Hyperpolarisation | 超極化 | 膜電位比靜息更負 |
| Threshold | 閾值 | 觸發動作電位的臨界電位 |
| Refractory period | 不應期 | 無法或難以再產生動作電位的時期 |
| Saltatory conduction | 跳躍傳導 | 有髓鞘軸突在郎飛結間跳躍傳導 |
| Synapse | 突觸 | 神經元之間的訊號連接 |
| Neurotransmitter | 神經遞質 | 化學突觸的訊息分子 |
| Hormone | 激素／荷爾蒙 | 經血液傳遞的內分泌訊息分子 |
| Basal metabolic rate | 基礎代謝率 | 安靜狀態下的能量消耗速率 |
| Thermoregulation | 體溫調節 | 維持核心體溫的過程 |
| Cardiac output | 心輸出量 | 每分鐘心臟泵出的血量 |
| Graded potential | 等級電位 | 幅度隨刺激強度變化的電位 |
| All-or-none | 全或無 | 達閾值即產生完整反應 |

## 5 個核心心智模型

### 模型 1：負反饋迴路 Negative Feedback Loop — Cannon 1932

- 學者與年份：Walter Cannon 1932 在《The Wisdom of the Body》提出 homeostasis 一詞，
  把 Bernard 的內環境概念發展成可分析的控制系統。

  Mental model 1 — scholar and year: Walter Cannon 1932, in The Wisdom of the Body, proposed the term homeostasis and developed Bernard's concept of the internal environment into an analysable control system.

- 機制：感測器量測實際值，整合中樞與設定點比較產生誤差訊號，效應器產生反向反應，
  誤差縮小後反應自動減弱。三大組成缺一不可：sensor、integrating centre、effector。

  Mechanism: the sensor measures the actual value, the integrating centre compares it with the set point to produce an error signal, and the effector produces an opposing response; as the error shrinks, the response automatically weakens. All three components are indispensable: sensor, integrating centre and effector.

- 具體數字：核心體溫設定點約 37 °C，正常範圍 36.5–37.5 °C；超過 37.5 °C 視為發燒，
  42 °C 以上神經元蛋白開始受損。血漿 pH 守在 7.35–7.45，血鈉 135–145 mM。

  Specific numbers: the core temperature set point is about 37 °C, with a normal range of 36.5–37.5 °C; above 37.5 °C is regarded as fever, and above 42 °C neuronal proteins begin to be damaged. Plasma pH is kept at 7.35–7.45, and blood sodium at 135–145 mM.

- 體溫例子：體溫下降時皮膚與下丘腦的 thermoreceptors 偵測，下丘腦下令血管收縮、
  豎毛、顫抖產熱；體溫上升則血管舒張與出汗散熱。

  Temperature example: when temperature falls, thermoreceptors in the skin and hypothalamus detect it, and the hypothalamus orders vasoconstriction, piloerection and shivering to produce heat; when temperature rises, vasodilation and sweating dissipate heat.

- BME 應用：閉環藥物輸注、人工胰臟的控制演算法、保溫箱與義肢溫度控制，
  本質都是把 Cannon 的迴路寫成感測器加控制器加致動器。

  BME application: closed-loop drug infusion, the control algorithm of the artificial pancreas, incubators and prosthetic temperature control are in essence Cannon's loop written as sensor plus controller plus actuator.

### 模型 2：內環境與動態設定點 Milieu Intérieur — Bernard 1878

- 學者與年份：Claude Bernard 1878 提出 milieu intérieur，指出細胞活在受控制的內環境中，

  Bernard 1878, the internal environment, milieu intérieur

  自由生命以內環境的恆定為條件。

  Mental model 2 — scholar and year: Claude Bernard 1878 proposed the milieu intérieur, pointing out that cells live in a controlled internal environment and that free life is conditional on the constancy of that internal environment.

- 機制：設定點不是死板的單一數字，而是可調的動態範圍；晝夜節律、運動、懷孕與疾病
  都會移動它。發燒是設定點被前列腺素上移，而非調節失效，這一點臨床上至關重要。

  Mechanism: the set point is not a rigid single number but an adjustable dynamic range; circadian rhythm, exercise, pregnancy and disease all move it. Fever is the set point being raised by prostaglandins, not a failure of regulation, and this point is clinically crucial.

- 具體數字：空腹血糖 3.9–5.5 mM（70–100 mg/dL），餐後可升至約 7.8 mM 以下；
  血壓目標約 120/80 mmHg；血漿滲透壓約 285–295 mOsm/kg。

  Specific numbers: fasting blood glucose is 3.9–5.5 mM (70–100 mg/dL), and after a meal it may rise to below about 7.8 mM; the blood pressure target is about 120/80 mmHg; plasma osmolality is about 285–295 mOsm/kg.

- BME 應用：連續血糖監測 CGM 每 5 分鐘量測組織間液葡萄糖，植入式血壓感測器與
  血氧儀，都是在替 Bernard 的內環境做即時儀表板。

  BME application: continuous glucose monitoring, CGM, measures interstitial-fluid glucose every 5 minutes, and implantable blood-pressure sensors and pulse oximeters are all real-time dashboards for Bernard's internal environment.

### 模型 3：離子電流與動作電位 Ionic Action Potential — Hodgkin 1952、Huxley 1952

- 學者與年份：Alan Hodgkin 1952 與 Andrew Huxley 1952 用槍烏賊巨大軸突與電壓鉗
  建立定量模型，1963 年獲諾貝爾獎；Bernard Katz 1962 則補上突觸傳遞的量子假說。

  Mental model 3 — scholars and years: Alan Hodgkin 1952 and Andrew Huxley 1952 used the squid giant axon and the voltage clamp to build a quantitative model and received the Nobel Prize in 1963; Bernard Katz 1962 added the quantal hypothesis of synaptic transmission.

- 機制：去極化達閾值後電壓門控 Na 通道快速開啟，Na 內流造成上升相；
  Na 通道隨即失活、延遲整流 K 通道開啟，K 外流造成下降相；Na/K-ATPase 長期維持梯度。

  Mechanism: after depolarisation reaches threshold, voltage-gated Na channels open rapidly and Na influx causes the rising phase; Na channels then inactivate and delayed-rectifier K channels open, so K efflux causes the falling phase; the Na/K-ATPase maintains the gradients over the long term.

- 具體數字：神經元靜息約 −70 mV，閾值約 −55 mV，峰值約 +30 mV，總擺幅約 100 mV；
  時程 1–2 ms，心肌則長達 200–300 ms；傳導速度 0.5–120 m/s，取決於直徑與髓鞘。

  Specific numbers: a neuron's resting potential is about −70 mV, threshold about −55 mV and peak about +30 mV, a total swing of about 100 mV; the duration is 1–2 ms, whereas cardiac muscle lasts 200–300 ms; conduction velocity is 0.5–120 m/s, depending on diameter and myelin.

- BME 應用：心律調節器、深腦刺激 DBS、神經假肢與局部麻醉藥設計，
  都直接操作這組通道的開關機率。

  BME application: pacemakers, deep brain stimulation, DBS, neural prostheses and local-anaesthetic design all directly manipulate the opening probability of this set of channels.

### 模型 4：不應期與頻率編碼 Refractory Period — Hodgkin 1952、Eccles 1963

- 學者與年份：Hodgkin 1952 的失活門 h 解釋了絕對不應期；John Eccles 1963
  從突觸電生理說明興奮與抑制如何決定放電時機。

  Mental model 4 — scholars and years: the inactivation gate h of Hodgkin 1952 explains the absolute refractory period; John Eccles 1963 explained from synaptic electrophysiology how excitation and inhibition determine the timing of firing.

- 機制：絕對不應期內 Na 通道完全失活，再強刺激也無效；相對不應期內通道逐步恢復，
  但 K 通道仍開，需要超閾值刺激。這保證動作電位單向傳播並限制最高頻率。

  Mechanism: during the absolute refractory period Na channels are completely inactivated and even the strongest stimulus is ineffective; during the relative refractory period channels gradually recover but K channels are still open, so a suprathreshold stimulus is needed. This ensures unidirectional propagation of the action potential and limits the maximum frequency.

- 具體數字：神經元絕對不應期約 1 ms，最高頻率約 500–1000 Hz；
  心肌有效不應期約 250 ms，理論最高心率約 240 bpm，實際竇性上限約 180–200 bpm。

  Specific numbers: the neuronal absolute refractory period is about 1 ms, giving a maximum frequency of about 500–1000 Hz; the effective refractory period of cardiac muscle is about 250 ms, giving a theoretical maximum heart rate of about 240 bpm and an actual sinus upper limit of about 180–200 bpm.

- BME 應用：起搏器空白期 blanking period 與抗心律失常藥物分類，
  都以不應期為設計參數，避免在易損期誤觸發。

  BME application: the pacemaker blanking period and the classification of antiarrhythmic drugs both use the refractory period as a design parameter, avoiding false triggering during the vulnerable period.

### 模型 5：激素長程調節 Hormonal Regulation — Bayliss 1902、Starling 1902

- 學者與年份：William Bayliss 1902 與 Ernest Starling 1902 發現 secretin，
  並由 Starling 1905 提出 hormone 一詞，確立內分泌學。

  Mental model 5 — scholars and years: William Bayliss 1902 and Ernest Starling 1902 discovered secretin, and Starling 1905 proposed the term hormone, establishing endocrinology.

- 機制：激素經血液作用於遠距離靶細胞（endocrine），亦有旁分泌 paracrine 與
  自分泌 autocrine。下丘腦—腦下垂體—靶腺三級軸以負反饋守恆，
  如 HPT 甲狀腺軸與 HPA 壓力軸；少數正反饋如催產素分娩與 LH 排卵峰則推動事件完成。

  Mechanism: hormones act through the blood on distant target cells (endocrine), and there are also paracrine and autocrine signalling. The hypothalamus–pituitary–target-gland three-level axis maintains constancy by negative feedback, as in the HPT thyroid axis and the HPA stress axis; a few positive-feedback loops, such as oxytocin in childbirth and the LH surge in ovulation, drive an event to completion.

- 具體數字：TSH 正常 0.4–4.0 mIU/L；胰島素半衰期約 5 分鐘，甲狀腺素 T4 半衰期約 7 天，
  反應速度差三個數量級，正好對應急性與慢性調節。

  Specific numbers: normal TSH is 0.4–4.0 mIU/L; insulin has a half-life of about 5 minutes and thyroxine T4 a half-life of about 7 days, a difference in response speed of three orders of magnitude, corresponding exactly to acute and chronic regulation.

- BME 應用：胰島素泵 CSII、荷爾蒙替代療法、免疫分析與可穿戴皮質醇感測。

  BME application: insulin pump CSII, hormone replacement therapy, immunoassays and wearable cortisol sensing.

```mermaid
flowchart TB
    A[Stimulus 刺激] --> B[Sensor 感測器]
    B --> C[Integrating centre 整合中樞]
    C --> D[Effector 效應器]
    D --> E[Response 反應]
    E -->|Negative feedback 負反饋| A
```

## 3 個根本分歧

### 分歧 1：設定點是真實的神經表徵，還是調節的湧現結果？

- A 方最強論證：下丘腦前視區有對溫度敏感的神經元，發燒時其放電曲線整體平移，
  像是設定點被前列腺素 E2 重設；退燒藥抑制 COX 後設定點回落，行為與產熱同步改變。

  Fundamental disagreement 1 — Fundamental disagreement 2 — Fundamental disagreement 3 — Side A's strongest argument: the preoptic area of the hypothalamus contains temperature-sensitive neurons, and during fever their firing curves shift as a whole, as if the set point had been reset by prostaglandin E2; after antipyretics inhibit COX, the set point falls back and behaviour and heat production change in synchrony.

- B 方最強論證：許多變量找不到單一「設定點神經元」，平衡點可由多個效應器的
  增益與閾值交疊湧現；運動時體溫升至 38.5 °C 卻不出汗糾正，顯示所謂設定點隨情境漂移。

  Side B's strongest argument: for many variables no single set-point neuron can be found, and the balance point can emerge from the overlap of the gains and thresholds of multiple effectors; during exercise body temperature rises to 38.5 °C without sweating correction, showing that the so-called set point drifts with context.

- 意義：若 B 方較對，人工胰臟與閉環麻醉的控制器不該死守單一目標值，
  而應設計容許範圍與情境感知，否則會與身體自己的調節打架。

  Significance: if Side B is more correct, controllers for the artificial pancreas and closed-loop anaesthesia should not rigidly defend a single target value, but should be designed with a permissible range and context awareness, otherwise they will fight the body's own regulation.

### 分歧 2：動作電位是數位全或無，還是帶有類比資訊？

- A 方最強論證：軸突動作電位幅度與刺激強度無關，資訊靠頻率與時機編碼，
  這讓長距離傳輸抗噪，如同數位訊號；不應期更保證脈衝不重疊。

  Side A's strongest argument: axonal action-potential amplitude is unrelated to stimulus strength, and information is encoded by frequency and timing, making long-distance transmission noise-resistant like a digital signal; the refractory period further ensures that pulses do not overlap.

- B 方最強論證：感受器電位、EPSP 與 IPSP 都是等級電位可疊加；
  近年研究顯示軸突波形寬度與峰值在某些神經元會隨放電歷史改變，突觸釋放量隨之調制。

  Side B's strongest argument: receptor potentials, EPSPs and IPSPs are all graded potentials that can summate; recent research shows that axonal waveform width and peak change with firing history in some neurons, and synaptic release is modulated accordingly.

- 意義：神經接口若只數脈衝個數會丟失資訊；解碼器應同時利用波形與族群時序，
  刺激器設計也要考慮波形對遞質釋放的影響。

  Significance: if a neural interface only counts pulses it will lose information; the decoder should use both waveform and population timing, and stimulator design must also consider the effect of waveform on transmitter release.

### 分歧 3：節律由中樞起搏主導，還是外周網絡自組織？

- A 方最強論證：竇房結約 70 bpm 主導心臟，AV 結 40–60 bpm、Purkinje 纖維 20–40 bpm
  只是備援，層級分明；呼吸節律亦由腦幹中樞產生，切斷外周回饋仍存在。

  Side A's strongest argument: the sinoatrial node at about 70 bpm dominates the heart, while the AV node at 40–60 bpm and Purkinje fibres at 20–40 bpm are only backups, in a clear hierarchy; respiratory rhythm is likewise generated by a brainstem centre and persists when peripheral feedback is cut.

- B 方最強論證：病理時異位起搏點可奪權造成心律失常，腸道與子宮平滑肌的節律
  高度依賴局部網絡與牽張回饋；消融術成功正因節律可由局部組織維持。

  Side B's strongest argument: in pathology ectopic pacemaker sites can seize control and cause arrhythmia, and rhythms of gut and uterine smooth muscle depend heavily on local networks and stretch feedback; the success of ablation is precisely because rhythm can be maintained by local tissue.

- 意義：治療不能只換一個「總起搏器」；起搏器演算法要偵測競爭節律，
  消融與藥物則要針對維持節律的組織基質 substrate。

  Significance: treatment cannot simply replace one master pacemaker; pacemaker algorithms must detect competing rhythms, and ablation and drugs must target the tissue substrate that maintains the rhythm.

## 10 個深度問題

1. 為什麼發燒時設定點會升高而非調節失效？這對身體有什麼保護作用？

   Why does the set point rise during fever rather than regulation failing? What protective effect does this have for the body?

2. 為什麼在心臟相對不應期給電刺激可能引發 R-on-T 與心室顫動？

   Why can electrical stimulation during the cardiac relative refractory period provoke R-on-T and ventricular fibrillation?

3. 神經元、骨骼肌與心肌的動作電位在時程、離子與功能上有何根本差異？

   What are the fundamental differences among neuronal, skeletal-muscle and cardiac-muscle action potentials in duration, ions and function?

4. 若 Na/K-ATPase 被完全抑制，膜電位、細胞體積與離子梯度會如何隨時間崩潰？

   If the Na/K-ATPase were completely inhibited, how would membrane potential, cell volume and ion gradients collapse over time?

5. 胰島素與胰高血糖素如何協同守住血糖？為何需要雙激素而非單一激素？

   How do insulin and glucagon cooperate to defend blood glucose? Why are two hormones needed rather than a single hormone?

6. 為什麼甲狀腺激素對基礎代謝率影響如此大，TSH 又為何是敏感的早期指標？

   Why does thyroid hormone have such a large effect on basal metabolic rate, and why is TSH a sensitive early indicator?

7. 交感神經、腎上腺素與皮質醇在壓力反應中如何分工，時間尺度各是多少？

   How do the sympathetic nerves, adrenaline and cortisol divide the work in the stress response, and what are their respective time scales?

8. 如何設計實驗量測動作電位傳導速度，並區分髓鞘與直徑的貢獻？

   How would you design an experiment to measure action-potential conduction velocity and distinguish the contributions of myelin and diameter?

9. 為什麼 lidocaine 能阻斷痛覺卻相對保留本體感覺？

   Why can lidocaine block pain while relatively preserving proprioception?

10. 正反饋為何在生理上少見？它需要什麼終止條件才不致失控？

   Why is positive feedback rare in physiology? What termination conditions does it need in order not to run out of control?

## Deep Dive 1 甲狀腺軸 HPT Axis 與負反饋增益

下丘腦分泌 TRH 刺激腦下垂體前葉釋放 TSH，TSH 刺激甲狀腺分泌 T4 與少量 T3，
周邊組織把 T4 脫碘成活性更強的 T3；T3/T4 再負反饋抑制下丘腦與腦下垂體。
這是教科書級三級負反饋：每一級都放大訊號，末端激素又回頭壓低上游。

The hypothalamus secretes TRH to stimulate the anterior pituitary to release TSH, TSH stimulates the thyroid to secrete T4 and a small amount of T3, and peripheral tissues deiodinate T4 into the more active T3; T3/T4 then negatively feed back to inhibit the hypothalamus and pituitary. This is textbook three-level negative feedback: each level amplifies the signal, and the end hormone in turn suppresses the upstream levels.

關鍵定量觀念是增益 gain：TSH 對 T4 的反應近似對數線性，T4 只跌一半，
TSH 可升十倍以上，所以 TSH 是甲狀腺功能最早異常的指標。
正常 TSH 0.4–4.0 mIU/L、free T4 約 0.8–1.8 ng/dL。
原發性甲狀腺功能低下時 TSH 高而 T4 低；中樞性低下則兩者皆低，定位診斷靠的就是迴路邏輯。

The key quantitative concept is gain: the response of TSH to T4 is approximately log-linear, so if T4 falls by only half, TSH can rise more than tenfold, which is why TSH is the earliest abnormal indicator of thyroid function. Normal TSH is 0.4–4.0 mIU/L and free T4 about 0.8–1.8 ng/dL. In primary hypothyroidism TSH is high and T4 low; in central hypothyroidism both are low, and localising diagnosis relies on this loop logic.

真實案例：橋本氏甲狀腺炎 Hashimoto thyroiditis 自體免疫破壞甲狀腺，
患者疲勞、怕冷、體重增加，TSH 可升至 15 mIU/L 以上而 free T4 降至 0.5 ng/dL。
治療以 levothyroxine 替代，起始 25–50 微克每日，6 週後複查 TSH 再調整，
因為 T4 半衰期約 7 天，太早量測會誤判。BME 面向包括化學發光免疫分析、
甲狀腺超聲評估結節，以及放射性碘利用碘攝取機制治療甲狀腺癌。

Real case: in Hashimoto thyroiditis, autoimmunity destroys the thyroid; the patient is fatigued, intolerant of cold and gaining weight, TSH can rise above 15 mIU/L and free T4 fall to 0.5 ng/dL. Treatment is levothyroxine replacement, starting at 25–50 micrograms daily, with TSH rechecked after 6 weeks before adjustment, because the half-life of T4 is about 7 days and measuring too early leads to misjudgement. BME aspects include chemiluminescent immunoassays, thyroid ultrasound to assess nodules, and radioactive iodine exploiting the iodine-uptake mechanism to treat thyroid cancer.

```mermaid
graph TD
    H[Hypothalamus 下丘腦] -->|TRH| P[Pituitary 腦下垂體]
    P -->|TSH| T[Thyroid 甲狀腺]
    T -->|T3 and T4| B[Body tissues 靶組織]
    B -->|Negative feedback 負反饋| H
    B -->|Negative feedback 負反饋| P
```

## Deep Dive 2 血糖雙激素調節與人工胰臟

胰島 β 細胞分泌胰島素降低血糖：促進 GLUT4 轉位增加肌肉與脂肪攝取、
促進肝糖原合成、抑制糖異生與糖原分解。α 細胞分泌胰高血糖素升高血糖：
促進肝糖原分解與糖異生。兩者像油門與煞車同時存在，身體調的是兩者比例，
因此反應既快又能雙向修正，這是單一激素做不到的。

Pancreatic β cells secrete insulin to lower blood glucose: it promotes GLUT4 translocation to increase uptake by muscle and fat, promotes hepatic glycogen synthesis, and inhibits gluconeogenesis and glycogen breakdown. α cells secrete glucagon to raise blood glucose: it promotes hepatic glycogen breakdown and gluconeogenesis. The two are like accelerator and brake present at the same time, and the body regulates their ratio, so the response is both fast and bidirectionally correctable, which a single hormone cannot achieve.

定量例子：血漿容積約 3 L，血糖 5 mM 時血漿中游離葡萄糖只有
5 mmol/L 乘 3 L 等於 15 mmol，約 2.7 g；但腦每日耗約 120 g 葡萄糖。
禁食 12 小時需約 60 g，主要由肝糖原儲備 75–100 g 供應，
所以隔夜禁食後肝糖原已消耗大半，之後靠糖異生接力。
這解釋了為何血糖守恆需要持續的肝輸出，而非靠血中存量。

Quantitative example: plasma volume is about 3 L, so at a blood glucose of 5 mM the free glucose in plasma is only 5 mmol/L times 3 L, equal to 15 mmol, about 2.7 g; yet the brain consumes about 120 g of glucose per day. A 12-hour fast requires about 60 g, supplied mainly by hepatic glycogen stores of 75–100 g, so after an overnight fast hepatic glycogen is already largely consumed and gluconeogenesis then takes over. This explains why glucose homeostasis requires continuous hepatic output rather than relying on the amount stored in blood.

真實案例：第一型糖尿病自體免疫破壞 β 細胞，胰島素絕對缺乏；
第二型則是胰島素抵抗加 β 細胞衰竭。CGM 加胰島素泵加控制演算法組成的人工胰臟
closed-loop system 已能自動調節基礎率與校正劑量，
但感測的是組織間液而非血液，有 5–15 分鐘延遲，控制器必須預測而非只反應，
這正是負反饋延遲造成振盪的工程教訓。

Real case: in type 1 diabetes autoimmunity destroys β cells and insulin is absolutely deficient; type 2 is insulin resistance plus β-cell failure. The artificial pancreas, a closed-loop system composed of CGM plus an insulin pump plus a control algorithm, can already adjust basal rate and correction doses automatically, but it senses interstitial fluid rather than blood, with a 5–15 minute delay, so the controller must predict rather than merely react; this is exactly the engineering lesson that negative-feedback delay causes oscillation.

## Deep Dive 3 心臟電生理與平台期

心肌動作電位與神經元最大的差別是平台期 plateau：Phase 0 由 Na 內流快速去極化，
Phase 1 為 Ito 造成的早期復極，Phase 2 由 L 型 Ca 通道內流與 K 外流平衡，
維持約 200 ms 平台，同時觸發鈣誘導鈣釋放造成收縮；
Phase 3 延遲整流 K 電流主導復極，Phase 4 回到靜息約 −90 mV。

The biggest difference between the cardiac action potential and the neuronal one is the plateau: Phase 0 is rapid depolarisation by Na influx, Phase 1 is early repolarisation caused by Ito, Phase 2 is a balance between L-type Ca channel influx and K efflux maintaining a plateau of about 200 ms while triggering calcium-induced calcium release to cause contraction; in Phase 3 delayed-rectifier K current dominates repolarisation, and Phase 4 returns to a resting potential of about −90 mV.

平台期帶來長不應期約 250 ms，令心肌不能像骨骼肌那樣強直收縮 tetanus，
保證每次收縮後有舒張充盈時間，這是泵血功能的必要條件。
傳導層級為竇房結約 70 bpm，經心房到房室結延遲約 0.1 s 讓心室充盈，
再經 His 束與 Purkinje 纖維以 2–4 m/s 快速同步心室。

The plateau brings a long refractory period of about 250 ms, so cardiac muscle cannot undergo tetanus like skeletal muscle, guaranteeing diastolic filling time after each contraction, a necessary condition for pumping. The conduction hierarchy is the sinoatrial node at about 70 bpm, through the atria to an atrioventricular nodal delay of about 0.1 s to allow ventricular filling, then through the His bundle and Purkinje fibres at 2–4 m/s to synchronise the ventricles rapidly.

真實案例：心電圖 ECG 的 P 波是心房去極化、QRS 是心室去極化、T 波是心室復極化；
QT 間期延長代表復極變慢，藥物阻斷 hERG 鉀通道可致命性 torsades de pointes，
所以新藥必須做 hERG 篩選。除顫器以大電流同時去極化大部分心肌，
讓竇房結重新奪回主導；起搏器則在心率過低時以小脈衝補位。

Real case: on the ECG, the P wave is atrial depolarisation, QRS is ventricular depolarisation and the T wave is ventricular repolarisation; prolongation of the QT interval means repolarisation is slowed, and drugs blocking the hERG potassium channel can cause fatal torsades de pointes, so new drugs must undergo hERG screening. A defibrillator uses a large current to depolarise most of the myocardium simultaneously, letting the sinoatrial node regain dominance; a pacemaker fills in with small pulses when heart rate is too low.

```mermaid
stateDiagram-v2
    [*] --> Resting
    Resting --> Depolarised: Na influx
    Depolarised --> Plateau: Ca influx
    Plateau --> Repolarising: K efflux
    Repolarising --> Resting: Pump restores
```

## Deep Dive 4 突觸傳遞與量子釋放

化學突觸由突觸前末梢、20–40 nm 突觸間隙與突觸後膜組成。
動作電位到達末梢開啟電壓門控 Ca 通道，Ca 內流觸發囊泡與膜融合，
每個囊泡釋放約數千個遞質分子；Katz 1962 的量子假說指出釋放以整包為單位。
遞質結合受體產生 EPSP 或 IPSP，幅度可疊加，在軸突丘決定是否達閾值。

A chemical synapse consists of a presynaptic terminal, a 20–40 nm synaptic cleft and a postsynaptic membrane. When an action potential reaches the terminal it opens voltage-gated Ca channels, Ca influx triggers vesicles to fuse with the membrane, and each vesicle releases about several thousand transmitter molecules; the quantal hypothesis of Katz 1962 states that release occurs in whole packets. Transmitter binding to receptors produces an EPSP or IPSP whose amplitudes can summate, deciding at the axon hillock whether threshold is reached.

主要遞質分工：glutamate 興奮、GABA 抑制、dopamine 與運動及獎勵有關、
serotonin 與情緒睡眠有關、acetylcholine 負責神經肌肉接頭、
norepinephrine 參與應激。神經肌肉接頭的安全係數很高，終板電位約 70 mV，
遠超閾值所需，所以正常時每次神經衝動必引發肌收縮；
重症肌無力 myasthenia gravis 因抗體破壞乙醯膽鹼受體而安全係數崩潰，出現易疲勞無力。

Division of labour among the main transmitters: glutamate is excitatory, GABA inhibitory, dopamine is related to movement and reward, serotonin to mood and sleep, acetylcholine is responsible for the neuromuscular junction, and norepinephrine participates in stress. The safety factor of the neuromuscular junction is very high, with an end-plate potential of about 70 mV, far above what threshold requires, so normally every nerve impulse necessarily triggers muscle contraction; in myasthenia gravis, antibodies destroy acetylcholine receptors and the safety factor collapses, producing fatigable weakness.

BME 應用包括深腦刺激治療帕金森病、脊髓刺激止痛、腦機介面 BCI 解碼族群活動，
以及肉毒桿菌毒素阻斷 SNARE 融合的治療性應用。
理解量子釋放也解釋了為何低血鈣會使神經肌肉興奮性上升而抽搐。

BME applications include deep brain stimulation for Parkinson disease, spinal cord stimulation for pain, brain–computer interfaces, BCI, decoding population activity, and the therapeutic use of botulinum toxin blocking SNARE fusion. Understanding quantal release also explains why low blood calcium raises neuromuscular excitability and causes tetany.

```mermaid
sequenceDiagram
    participant N as Neuron
    participant C as Ca channel
    participant V as Vesicle
    participant R as Receptor
    N->>C: Action potential arrives
    C->>V: Ca influx
    V->>R: Transmitter release
    R->>N: EPSP or IPSP
```

## Deep Dive 5 壓力反應 HPA 軸與時間尺度

壓力反應有兩條速度完全不同的通路。快速通路：交感神經在秒級釋放 norepinephrine，
腎上腺髓質分泌 epinephrine 約佔 80% 與 norepinephrine 約 20%，
心率與收縮力上升、支氣管擴張、肝糖分解、瞳孔放大，即 fight-or-flight。
慢速通路：下丘腦 CRH 刺激腦下垂體 ACTH，ACTH 刺激腎上腺皮質分泌 cortisol，
在分鐘到小時尺度促進糖異生、蛋白分解、脂肪動員並抑制發炎。

The stress response has two pathways of completely different speeds. The fast pathway: sympathetic nerves release norepinephrine within seconds, and the adrenal medulla secretes epinephrine, about 80%, and norepinephrine, about 20%; heart rate and contractility rise, bronchi dilate, hepatic glycogen breaks down and pupils dilate, namely fight-or-flight. The slow pathway: hypothalamic CRH stimulates pituitary ACTH, and ACTH stimulates the adrenal cortex to secrete cortisol, which on a scale of minutes to hours promotes gluconeogenesis, protein breakdown and fat mobilisation and suppresses inflammation.

Cortisol 同時負反饋抑制下丘腦與腦下垂體，避免反應無限放大；
但慢性壓力下回饋敏感度下降，皮質醇長期偏高與胰島素抵抗、免疫抑制、
海馬功能受損相關。晝夜節律上皮質醇清晨最高、午夜最低，
量測時不記錄時間便無法判讀，這是生物標誌設計的基本功。

Cortisol simultaneously negatively feeds back to inhibit the hypothalamus and pituitary, preventing unlimited amplification of the response; but under chronic stress feedback sensitivity falls, and persistently high cortisol is associated with insulin resistance, immunosuppression and impaired hippocampal function. In circadian rhythm cortisol is highest in the early morning and lowest at midnight, and a measurement without recording the time cannot be interpreted; this is basic competence in biomarker design.

真實案例：庫欣症候群 cortisol 過多造成中心性肥胖、高血壓與高血糖；
艾迪生病腎上腺功能不足則低血壓、低血糖，壓力下可致腎上腺危象。
BME 面向包括唾液與頭髮皮質醇檢測、心率變異 HRV 作為自主神經指標，
以及穿戴裝置的壓力推估，但 HRV 受呼吸與姿勢影響，不能單獨診斷。

Real case: excess cortisol in Cushing syndrome causes central obesity, hypertension and hyperglycaemia; adrenal insufficiency in Addison disease causes hypotension and hypoglycaemia, and under stress can lead to adrenal crisis. BME aspects include salivary and hair cortisol testing, heart-rate variability, HRV, as an autonomic indicator, and stress estimation by wearable devices, but HRV is affected by breathing and posture and cannot diagnose alone.

```mermaid
mindmap
  root((Stress response))
    Fast pathway
      Sympathetic nerve
      Adrenaline
      Seconds
    Slow pathway
      CRH and ACTH
      Cortisol
      Minutes to hours
    Feedback
      Negative feedback
      Circadian rhythm
```

## 核心方程與定量範例 Equations

### 方程 1：Nernst 電位 — Nernst 1888

單一離子的平衡電位由化學梯度與電梯度平衡決定。Walther Nernst 1888 的方程中，
E 為平衡電位，R 為氣體常數，T 為絕對溫度，z 為離子價數，F 為法拉第常數，
括號為細胞外與細胞內濃度。

The equilibrium potential of a single ion is determined by the balance between the chemical gradient and the electrical gradient. In the equation of Walther Nernst 1888, E is the equilibrium potential, R the gas constant, T absolute temperature, z the ion valence, F the Faraday constant, and the brackets are extracellular and intracellular concentrations.

$$E_X = \frac{RT}{zF} \ln \frac{[X]_{out}}{[X]_{in}}$$

數值範例：37 °C 時 RT/F 約 26.7 mV，換成常用對數係數約 61.5 mV。
K 離子內 140 mM、外 4 mM，E_K = 61.5 × log10(4/140) ≈ −95 mV。
Na 離子外 145 mM、內 15 mM，E_Na = 61.5 × log10(145/15) ≈ +61 mV。
靜息電位 −70 mV 靠近 E_K，說明靜息膜對 K 通透性最高。

Numerical example: at 37 °C, RT/F is about 26.7 mV, converted to a common-logarithm coefficient of about 61.5 mV. For K ions, 140 mM inside and 4 mM outside, E_K = 61.5 × log10(4/140) ≈ −95 mV. For Na ions, 145 mM outside and 15 mM inside, E_Na = 61.5 × log10(145/15) ≈ +61 mV. The resting potential of −70 mV is close to E_K, showing that the resting membrane is most permeable to K.

### 方程 2：Goldman 方程 — Goldman 1943

David Goldman 1943 把多種離子的通透性加權，得到靜息膜電位。
P 為通透性，Cl 為陰離子故內外濃度位置與陽離子相反。

David Goldman 1943 weighted the permeabilities of several ions to obtain the resting membrane potential. P is permeability, and because Cl is an anion its intracellular and extracellular concentration positions are opposite to those of cations.

$$V_m = \frac{RT}{F} \ln \frac{P_K[K]_{out} + P_{Na}[Na]_{out} + P_{Cl}[Cl]_{in}}{P_K[K]_{in} + P_{Na}[Na]_{in} + P_{Cl}[Cl]_{out}}$$

數值範例：取 P_K : P_Na : P_Cl = 1 : 0.04 : 0.45，
濃度 K 內外 140/4、Na 15/145、Cl 10/110 mM。
分子 = 4 + 5.8 + 4.5 = 14.3；分母 = 140 + 0.6 + 49.5 = 190.1。
V_m = 61.5 × log10(14.3/190.1) = 61.5 × (−1.124) ≈ −69 mV，
與實測靜息電位吻合。高血鉀使分子變大、膜去極化，先興奮後因 Na 通道失活而麻痺，
這是腎衰竭高血鉀致命的心電圖機制。

Numerical example: take P_K : P_Na : P_Cl = 1 : 0.04 : 0.45, with concentrations K inside/outside 140/4, Na 15/145 and Cl 10/110 mM. Numerator = 4 + 5.8 + 4.5 = 14.3; denominator = 140 + 0.6 + 49.5 = 190.1. V_m = 61.5 × log10(14.3/190.1) = 61.5 × (−1.124) ≈ −69 mV, matching the measured resting potential. Hyperkalaemia enlarges the numerator and depolarises the membrane, first exciting and then paralysing through Na channel inactivation; this is the fatal ECG mechanism of hyperkalaemia in renal failure.

### 方程 3：Hodgkin-Huxley 膜電流 — Hodgkin 1952

膜電容電流等於各離子電流之和的負值。C_m 為膜電容約 1 微法每平方厘米，
g 為電導，m 與 h 為 Na 通道活化與失活門，n 為 K 通道活化門。

Membrane capacitive current equals the negative of the sum of the ionic currents. C_m is membrane capacitance, about 1 microfarad per square centimetre, g is conductance, m and h are the activation and inactivation gates of the Na channel, and n is the activation gate of the K channel.

$$C_m \frac{dV}{dt} = -g_{Na} m^3 h (V - E_{Na}) - g_K n^4 (V - E_K) - g_L (V - E_L) + I_{ext}$$

數值範例：上升相最大 dV/dt 約 500 V/s，所需電容電流密度
I = C_m × dV/dt = 1e-6 × 500 = 5e-4 A/cm²，即 0.5 mA/cm²，
這正是 Na 電流峰值的量級。理解此式便能模擬藥物阻斷通道後波形如何改變。

Numerical example: the maximum dV/dt of the rising phase is about 500 V/s, and the required capacitive current density is I = C_m × dV/dt = 1e-6 × 500 = 5e-4 A/cm², that is 0.5 mA/cm², exactly the order of magnitude of the peak Na current. Understanding this equation lets one simulate how the waveform changes after a drug blocks a channel.

### 方程 4：心輸出量與 Fick 原理 — Fick 1870

Adolf Fick 1870 的原理把流量與攝取量連結。CO 為心輸出量，
HR 為心率，SV 為每搏輸出量，VO2 為耗氧量，CaO2 與 CvO2 為動靜脈氧含量。

The principle of Adolf Fick 1870 links flow with uptake. CO is cardiac output, HR heart rate, SV stroke volume, VO2 oxygen consumption, and CaO2 and CvO2 arterial and venous oxygen contents.

$$CO = HR \times SV = \frac{VO_2}{C_{aO_2} - C_{vO_2}}$$

數值範例：安靜 HR 70 bpm、SV 70 mL，CO = 4.9 L/min。
以 Fick 驗證：VO2 約 250 mL/min，動靜脈氧差約 50 mL/L，
CO = 250/50 = 5.0 L/min，兩法吻合。運動時 CO 可升至 20–25 L/min，
訓練有素者可達 35 L/min，主要靠 SV 增加而非只靠心率。

Numerical example: at rest HR is 70 bpm and SV 70 mL, so CO = 4.9 L/min. Verified by Fick: VO2 is about 250 mL/min and the arteriovenous oxygen difference about 50 mL/L, so CO = 250/50 = 5.0 L/min, and the two methods agree. During exercise CO can rise to 20–25 L/min, and in trained people to 35 L/min, mainly through increased SV rather than heart rate alone.

### 方程 5：Henderson-Hasselbalch 與酸鹼 — Henderson 1908、Hasselbalch 1917

Lawrence Henderson 1908 與 Karl Hasselbalch 1917 的方程描述碳酸氫鹽緩衝。
pKa 約 6.1，HCO3 正常約 24 mM，溶解 CO2 約 1.2 mM。

The equation of Lawrence Henderson 1908 and Karl Hasselbalch 1917 describes bicarbonate buffering. The pKa is about 6.1, normal HCO3 is about 24 mM, and dissolved CO2 is about 1.2 mM.

$$pH = pK_a + \log_{10} \frac{[HCO_3^-]}{[CO_2]} = 6.1 + \log_{10} \frac{24}{1.2} = 7.40$$

數值範例：比值 20 比 1 給出 pH 7.40。呼吸在分鐘級調 CO2，
腎臟在小時到天級調 HCO3，兩層負反饋速度互補；
代謝性酸中毒時呼吸加深加快吹走 CO2 代償，Kussmaul 呼吸即是臨床徵象。

Numerical example: a ratio of 20 to 1 gives pH 7.40. Breathing regulates CO2 on a scale of minutes and the kidneys regulate HCO3 on a scale of hours to days, so the two layers of negative feedback complement each other in speed; in metabolic acidosis breathing deepens and quickens to blow off CO2 in compensation, and Kussmaul breathing is the clinical sign.

```mermaid
classDiagram
    class FeedbackLoop
    class Sensor
    class Controller
    class Effector
    FeedbackLoop --> Sensor
    FeedbackLoop --> Controller
    FeedbackLoop --> Effector
```

## 詳解 1 發燒是設定點上移

病原體刺激巨噬細胞釋放 IL-1、IL-6、TNF 等致熱原，作用於下丘腦血管內皮
產生前列腺素 E2，把體溫設定點由 37 °C 上移至例如 39 °C。
此時實際體溫 37 °C 低於新設定點，身體覺得「冷」，於是血管收縮、顫抖、找被子，
直到體溫升至新設定點才停。退燒時設定點回落，身體出汗散熱。

Pathogens stimulate macrophages to release pyrogens such as IL-1, IL-6 and TNF, which act on hypothalamic vascular endothelium to produce prostaglandin E2, raising the temperature set point from 37 °C to, for example, 39 °C. At this point the actual temperature of 37 °C is below the new set point and the body feels cold, so it vasoconstricts, shivers and seeks a blanket, until temperature rises to the new set point and stops. When fever breaks, the set point falls back and the body sweats to dissipate heat.

保護作用：多數病原體在 39 °C 生長變慢，免疫細胞活性與抗體產生加快，
且鐵等營養被扣留。代價是代謝率每升 1 °C 約增 10–13%，心肺負擔上升。
定量判斷：若只是過熱 hyperthermia 而設定點未變，如中暑，
退燒藥無效必須物理降溫；區分兩者靠的是設定點模型，這正是深度理解與背誦的差別。

Protective effect: most pathogens grow more slowly at 39 °C, immune-cell activity and antibody production accelerate, and nutrients such as iron are sequestered. The cost is that metabolic rate rises by about 10–13% for each 1 °C rise, increasing cardiopulmonary burden. Quantitative judgement: if it is merely hyperthermia with an unchanged set point, as in heatstroke, antipyretics are ineffective and physical cooling is required; distinguishing the two relies on the set-point model, which is exactly the difference between deep understanding and rote memorisation.

## 詳解 2 R-on-T 現象

心室相對不應期內，部分心肌已恢復興奮、部分仍在不應期，興奮性空間分布不均。
此時落在 T 波上的早搏 R 波若觸發波前，波前會沿已恢復區域傳播、
被未恢復區域阻擋，形成單向阻滯與折返 re-entry，
波前繞圈自我維持，退化成心室顫動，泵血立即停止。

Within the ventricular relative refractory period, some myocardium has recovered excitability and some is still refractory, so excitability is unevenly distributed in space. If an R wave of a premature beat falling on the T wave then triggers a wavefront, the wavefront propagates along recovered regions and is blocked by unrecovered regions, forming unidirectional block and re-entry; the wavefront circles and self-sustains, degenerating into ventricular fibrillation, and pumping stops immediately.

定量尺度：心室有效不應期約 250 ms，QT 間期約 350–440 ms，
易損期約在 T 波頂峰附近數十毫秒。長 QT、缺血與低血鉀都會拉長或打散復極，
增加易損性。臨床對策包括同步電復律避開 T 波、植入式去顫器 ICD 偵測室顫後放電，
以及糾正電解質。起搏器設計的空白期與不應期參數正是為避免在易損期刺激。

Quantitative scale: the ventricular effective refractory period is about 250 ms, the QT interval about 350–440 ms, and the vulnerable period is the tens of milliseconds around the peak of the T wave. Long QT, ischaemia and hypokalaemia all prolong or disperse repolarisation, increasing vulnerability. Clinical countermeasures include synchronised cardioversion avoiding the T wave, an implantable cardioverter-defibrillator, ICD, discharging after detecting ventricular fibrillation, and correcting electrolytes. The blanking-period and refractory-period parameters in pacemaker design exist precisely to avoid stimulation during the vulnerable period.

## 詳解 3 三種動作電位比較

神經元：靜息 −70 mV，時程 1–2 ms，無平台期，Na 上升 K 下降，
功能是快速傳訊，最高頻率可達數百赫茲。
骨骼肌：靜息約 −90 mV，時程 2–5 ms，同樣無平台，
但靠 Ca 從肌漿網釋放收縮，可強直收縮以產生持續力量。
心肌工作細胞：靜息 −90 mV，時程 200–300 ms，有 Ca 平台期，
不應期長而不能強直，保證舒張充盈；竇房結細胞更無穩定靜息，
Phase 4 自發去極化靠 funny current 與 Ca 電流，成為天然起搏。

Neuron: resting potential −70 mV, duration 1–2 ms, no plateau, Na for the rise and K for the fall, its function is rapid signalling, with a maximum frequency of several hundred hertz. Skeletal muscle: resting potential about −90 mV, duration 2–5 ms, likewise no plateau, but it contracts through Ca release from the sarcoplasmic reticulum and can undergo tetanus to produce sustained force. Working cardiac muscle cells: resting potential −90 mV, duration 200–300 ms, with a Ca plateau, a long refractory period and no tetanus, guaranteeing diastolic filling; sinoatrial node cells have no stable resting potential at all, and Phase 4 spontaneous depolarisation relies on the funny current and Ca current, making them the natural pacemaker.

計算對照：神經元不應期 1 ms 對應最高約 1000 Hz；
心肌不應期 250 ms 對應最高約 4 Hz 即 240 bpm。
同一套通道零件因參數不同，造出傳訊、產力與泵血三種完全不同的機器。

Computational comparison: a neuronal refractory period of 1 ms corresponds to a maximum of about 1000 Hz; a cardiac refractory period of 250 ms corresponds to a maximum of about 4 Hz, that is 240 bpm. The same set of channel components, with different parameters, makes three completely different machines for signalling, force production and pumping.

## 詳解 4 Na/K-ATPase 被抑制的後果

Na/K-ATPase 每消耗 1 分子 ATP 泵出 3 個 Na、泵入 2 個 K，
既維持梯度又直接貢獻約 −3 至 −5 mV 的生電電位。
完全抑制後分三個時間尺度崩潰：即時失去生電貢獻，膜輕微去極化數毫伏；
分鐘到小時內 Na 梯度消散、K 流失，靜息電位由 −70 mV 緩慢趨向 0，
先因接近閾值而過度興奮，後因 Na 通道失活而完全不能興奮；
同時細胞內 Na 與陰離子累積造成滲透吸水，細胞腫脹甚至破裂。

The Na/K-ATPase pumps out 3 Na and pumps in 2 K for each molecule of ATP consumed, both maintaining the gradients and directly contributing an electrogenic potential of about −3 to −5 mV. After complete inhibition it collapses on three time scales: immediately the electrogenic contribution is lost and the membrane depolarises slightly by a few millivolts; over minutes to hours the Na gradient dissipates and K is lost, the resting potential slowly approaches 0 from −70 mV, first becoming hyperexcitable as it nears threshold and then completely inexcitable through Na channel inactivation; at the same time intracellular Na and anions accumulate, causing osmotic water uptake, cell swelling and even rupture.

臨床對照：digoxin 部分抑制心肌 Na/K-ATPase，使細胞內 Na 上升、
Na/Ca 交換減弱、Ca 上升而增強收縮，這是治療心衰的舊藥機制，
但治療窗窄，過量即心律失常。缺血時 ATP 不足同理，
是腦中風細胞毒性水腫的起點。

Clinical comparison: digoxin partially inhibits the cardiac Na/K-ATPase, raising intracellular Na, weakening Na/Ca exchange and raising Ca to strengthen contraction; this is the mechanism of an old heart-failure drug, but its therapeutic window is narrow and overdose causes arrhythmia. ATP insufficiency in ischaemia works the same way and is the starting point of cytotoxic oedema in stroke.

## 詳解 5 雙激素守血糖

餐後血糖上升刺激 β 細胞分泌胰島素，同時抑制 α 細胞；
胰島素促進攝取與儲存，血糖回落。禁食時胰島素下降、胰高血糖素上升，
肝輸出葡萄糖維持腦供應。兩激素比例 insulin-to-glucagon ratio
才是肝臟讀取的訊號：比值高時肝儲存，比值低時肝釋放。

After a meal, rising blood glucose stimulates β cells to secrete insulin while inhibiting α cells; insulin promotes uptake and storage and glucose falls back. During fasting insulin falls and glucagon rises, and the liver outputs glucose to maintain brain supply. The insulin-to-glucagon ratio is the signal the liver reads: when the ratio is high the liver stores, and when it is low the liver releases.

為何需要雙激素：單靠胰島素只能「降」，血糖過低時無主動升糖手段；
雙向執行器讓系統在兩個方向都有增益，反應快且不振盪。
定量上腦每日需約 120 g 葡萄糖，血漿存量僅約 2.7 g，
等於每半小時就要補充一次血漿存量，肝輸出必須連續精準。
人工胰臟只給胰島素是單激素系統，低血糖風險正是其設計難題，
雙激素泵加入胰高血糖素即為模仿此生理架構。

Why two hormones are needed: insulin alone can only lower glucose, with no active means of raising it when glucose is too low; bidirectional actuators give the system gain in both directions, so the response is fast and does not oscillate. Quantitatively the brain needs about 120 g of glucose per day while the plasma store is only about 2.7 g, equivalent to replenishing the plasma store every half hour, so hepatic output must be continuous and precise. An artificial pancreas giving only insulin is a single-hormone system, and hypoglycaemia risk is exactly its design difficulty; a dual-hormone pump adding glucagon imitates this physiological architecture.

## 詳解 6 甲狀腺激素與基礎代謝率

T3 結合核受體改變基因轉錄，增加 Na/K-ATPase、線粒體與解偶聯蛋白數量，
全身細胞耗氧與產熱上升；甲亢時基礎代謝率可升 50–100%，
甲減則下降並怕冷、遲緩。因為作用經轉錄，起效慢但持久，
T4 半衰期約 7 天，與胰島素 5 分鐘形成鮮明對比。

T3 binds nuclear receptors and changes gene transcription, increasing the numbers of Na/K-ATPase pumps, mitochondria and uncoupling proteins, so oxygen consumption and heat production rise throughout the body; in hyperthyroidism basal metabolic rate can rise by 50–100%, while in hypothyroidism it falls, with cold intolerance and slowness. Because the action is through transcription, onset is slow but persistent, and the half-life of T4 is about 7 days, in sharp contrast to insulin's 5 minutes.

TSH 敏感的原因是對數增益：腦下垂體對 T4 變化反應放大，
free T4 在正常範圍內輕微下降，TSH 已可翻倍。
故篩檢先看 TSH：TSH 15 mIU/L 而 free T4 0.5 ng/dL 診斷原發性甲減，
最常見病因是橋本氏甲狀腺炎。治療劑量以體重估算約每日每公斤 1.6 微克，
再以 TSH 微調，過量替代會造成骨質疏鬆與心房顫動。

TSH is sensitive because of logarithmic gain: the pituitary response to changes in T4 is amplified, so a slight fall in free T4 within the normal range can already double TSH. Screening therefore looks at TSH first: TSH 15 mIU/L with free T4 0.5 ng/dL diagnoses primary hypothyroidism, whose commonest cause is Hashimoto thyroiditis. Treatment dose is estimated by body weight at about 1.6 micrograms per kilogram per day and then fine-tuned by TSH; excessive replacement causes osteoporosis and atrial fibrillation.

## 詳解 7 壓力反應分工

交感神經與腎上腺髓質是秒級快速通路：norepinephrine 與 epinephrine
作用於 β1 受體增心率與收縮力、β2 擴張支氣管與骨骼肌血管、
α1 收縮皮膚內臟血管、促進肝糖分解與脂肪分解。
定量例子：腎上腺素使心率 70 升至 120 bpm、每搏輸出量 70 升至 100 mL，
心輸出量由 4.9 升至 12 L/min，增幅約 145%。

The sympathetic nerves and adrenal medulla are the fast pathway on a scale of seconds: norepinephrine and epinephrine act on β1 receptors to increase heart rate and contractility, on β2 receptors to dilate bronchi and skeletal-muscle vessels, and on α1 receptors to constrict skin and visceral vessels, promoting hepatic glycogen breakdown and lipolysis. Quantitative example: adrenaline raises heart rate from 70 to 120 bpm and stroke volume from 70 to 100 mL, so cardiac output rises from 4.9 to 12 L/min, an increase of about 145%.

HPA 軸皮質醇是分鐘到小時的慢速通路：維持血糖供應、增強血管對兒茶酚胺的敏感度、
抑制過度發炎。兩者協同而非重複：快速通路應付眼前威脅，
慢速通路為持續應激調動燃料並踩煞車防免疫失控。
慢性壓力下皮質醇長期偏高，代價是胰島素抵抗、免疫抑制與認知受損。

Cortisol of the HPA axis is the slow pathway over minutes to hours: it maintains glucose supply, enhances vascular sensitivity to catecholamines and suppresses excessive inflammation. The two cooperate rather than duplicate: the fast pathway deals with the immediate threat, and the slow pathway mobilises fuel for sustained stress and applies a brake against immune runaway. Under chronic stress cortisol stays high over the long term, at the cost of insulin resistance, immunosuppression and cognitive impairment.

## 詳解 8 量測傳導速度的實驗設計

設計：取離體神經或在人體做神經傳導檢查，在兩點放置刺激電極與記錄電極，
量測兩刺激點距離 Δx 與反應潛伏期差 Δt，速度 v = Δx / Δt。
用兩點差分可扣除神經肌肉接頭與肌肉本身的延遲。
控制溫度，因為傳導速度隨溫度每降 1 °C 約慢 1.5–2 m/s。

Design: take an isolated nerve or perform a nerve conduction study in a person, placing stimulating and recording electrodes at two points, measuring the distance Δx between the two stimulation points and the difference in response latency Δt, with velocity v = Δx / Δt. Using the difference between two points subtracts the delays of the neuromuscular junction and muscle itself. Control temperature, because conduction velocity slows by about 1.5–2 m/s for each 1 °C fall in temperature.

數值例子：兩點相距 20 cm，潛伏期差 4 ms，v = 0.20 / 0.004 = 50 m/s，
屬正常有髓鞘運動神經範圍 40–60 m/s。
區分髓鞘與直徑：有髓鞘速度約為直徑微米數的 6 倍，20 微米軸突約 120 m/s；
無髓鞘僅 0.5–2 m/s 且與直徑平方根成正比。
多發性硬化症脫髓鞘使速度驟降甚至傳導阻滯，神經傳導檢查即以此診斷周邊神經病變。

Numerical example: two points 20 cm apart with a latency difference of 4 ms give v = 0.20 / 0.004 = 50 m/s, within the normal myelinated motor nerve range of 40–60 m/s. Distinguishing myelin from diameter: myelinated velocity is about 6 times the diameter in micrometres, so a 20 micrometre axon conducts at about 120 m/s; unmyelinated fibres conduct at only 0.5–2 m/s, in proportion to the square root of diameter. Demyelination in multiple sclerosis makes velocity fall sharply or even causes conduction block, and nerve conduction studies diagnose peripheral neuropathy on this basis.

## 詳解 9 Lidocaine 的選擇性阻斷

Lidocaine 阻斷電壓門控 Na 通道，且對已開啟或失活狀態的通道親和力更高，
即 use-dependent block：放電越頻繁、通道開關越密，阻斷越強。
痛覺由細小的 Aδ 與 C 纖維傳導，節點間距短、單位長度通道多、
且受傷組織持續高頻放電，故先被阻斷；本體感覺由粗大 Aα 纖維傳導，
髓鞘厚、節點稀疏，需要阻斷更長一段神經才失效。

Lidocaine blocks voltage-gated Na channels, with higher affinity for channels in the open or inactivated state, that is, use-dependent block: the more frequently a fibre fires and the more densely its channels open and close, the stronger the block. Pain is conducted by small Aδ and C fibres with short internodal distances, many channels per unit length and sustained high-frequency firing in injured tissue, so they are blocked first; proprioception is conducted by large Aα fibres with thick myelin and sparse nodes, requiring a longer segment of nerve to be blocked before it fails.

此外細纖維在神經束外層、藥物先接觸，也是臨床上痛溫覺先消失、
觸覺與運動後消失的順序來源。定量上只需阻斷連續約 3 個郎飛結即可停傳導，
細纖維結間距短，所需浸潤長度更小。這解釋了牙科麻醉後嘴唇麻木
但仍能感覺位置的經驗，也指導神經阻滯的藥量與濃度選擇。

In addition, small fibres lie in the outer layer of the nerve bundle and the drug contacts them first, which is also the source of the clinical order in which pain and temperature sensation disappear first and touch and movement later. Quantitatively, blocking only about 3 consecutive nodes of Ranvier stops conduction, and because small fibres have short internodal distances, the required infiltration length is smaller. This explains the experience of a numb lip after dental anaesthesia while still being able to sense position, and guides the choice of dose and concentration for nerve block.

## 詳解 10 正反饋的稀少與終止條件

負反饋守恆，正反饋推動事件一口氣完成，因此只在需要不可逆轉折時出現：
分娩催產素迴路、排卵 LH 峰、凝血瀑布、動作電位上升相本身。
正反饋本質不穩定，增益大於 1 便指數放大，若無終止條件必然失控，
如惡性高熱或瀰漫性血管內凝血。

Negative feedback maintains constancy, whereas positive feedback drives an event to completion in one go, so it appears only when an irreversible transition is needed: the oxytocin loop of childbirth, the LH surge of ovulation, the coagulation cascade, and the rising phase of the action potential itself. Positive feedback is inherently unstable; with gain greater than 1 it amplifies exponentially, and without a termination condition it inevitably runs out of control, as in malignant hyperthermia or disseminated intravascular coagulation.

終止方式有三類：事件完成移除刺激，如胎兒娩出後子宮牽張消失；
底物耗盡或抑制因子介入，如凝血的抗凝血酶與蛋白 C 系統；
以及切換到另一狀態，如 LH 峰後黃體素轉為負反饋。
工程對照：人工胰臟與起搏器都刻意用負反饋，
正反饋只用於觸發器 latch 設計。能說出每個正反饋的終止條件，
才算真正理解它而非只背例子。

There are three kinds of termination: completion of the event removes the stimulus, as uterine stretch disappears after the foetus is delivered; substrate exhaustion or intervention by inhibitors, as with antithrombin and the protein C system in coagulation; and switching to another state, as progesterone turns to negative feedback after the LH surge. Engineering comparison: the artificial pancreas and pacemakers deliberately use negative feedback, and positive feedback is used only in latch trigger design. Being able to state the termination condition of each positive feedback is what counts as truly understanding it rather than merely memorising examples.

## 本週自測清單 Weekly Checklist

- 能默寫 Nernst 與 Goldman 方程並代入數字算出靜息電位

  Be able to write out the Nernst and Goldman equations from memory and substitute numbers to calculate the resting potential

- 能畫出負反饋迴路並標出感測器、整合中樞、效應器與設定點

  Be able to draw a negative-feedback loop and label the sensor, integrating centre, effector and set point

- 能解釋發燒與中暑的差別，以及退燒藥的作用位置

  Be able to explain the difference between fever and heatstroke, and where antipyretics act

- 能比較三種動作電位的時程、不應期與生理功能

  Be able to compare the durations, refractory periods and physiological functions of the three kinds of action potential

- 能用心率乘每搏輸出量算心輸出量，並以 Fick 原理驗證

  Be able to calculate cardiac output from heart rate times stroke volume and verify it with the Fick principle

- 能說明雙激素比例如何決定肝臟儲存或釋放葡萄糖

  Be able to explain how the dual-hormone ratio determines whether the liver stores or releases glucose

- 能指出 R-on-T 的易損期位置與折返機制

  Be able to point out the location of the vulnerable period for R-on-T and the re-entry mechanism

- 能把每個模型對應到至少一個 BME 裝置並說出其感測與控制方式

  Be able to map each model onto at least one BME device and state its sensing and control method

## 參考學者 Scholars Cited

- Bernard 1878 內環境 milieu intérieur
- Nernst 1888 平衡電位方程

  Nernst 1888, the equilibrium potential equation

- Bayliss 1902 與 Starling 1902 激素 secretin 的發現

  Bayliss 1902 and Starling 1902, discovery of the hormone secretin

- Cannon 1932 homeostasis 穩態概念

  Cannon 1932, the concept of homeostasis

- Goldman 1943 多離子膜電位方程

  Goldman 1943, the multi-ion membrane potential equation

- Hodgkin 1952 與 Huxley 1952 動作電位定量模型

  Hodgkin 1952 and Huxley 1952, the quantitative model of the action potential

- Katz 1962 突觸量子釋放假說

  Katz 1962, the quantal hypothesis of synaptic release

- Eccles 1963 興奮與抑制性突觸電位

  Eccles 1963, excitatory and inhibitory synaptic potentials

- Fick 1870 心輸出量原理

  Fick 1870, the cardiac output principle

- Henderson 1908 與 Hasselbalch 1917 酸鹼緩衝方程

  Henderson 1908 and Hasselbalch 1917, the acid–base buffering equation
