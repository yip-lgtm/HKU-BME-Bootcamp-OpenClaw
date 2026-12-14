# Week 7 Code Lab — Biomedical Signals & LTI Systems (BMED2500)

> 週次與用途 Week and purpose：第 7 週 BMED2500 程式實驗 Week 7 code lab：訊號生成、卷積與 LTI、能量功率與相關，預計 2–3 小時，前置 numpy、matplotlib、scipy。
> Week and purpose: the Week 7 BMED2500 code lab covers signal generation, convolution and LTI systems, and energy, power and correlation; it is expected to take 2–3 hours, with numpy, matplotlib and scipy as prerequisites.

## 導讀 Introduction

本實驗把抽象訊號定義變成可畫、可量、可驗證的程式。Lab 1 生成單位階躍、單位脈衝、指數衰減與簡化心電圖；Lab 2 用卷積與心血管脈衝響應理解線性時不變系統；Lab 3 計算能量、功率、自相關與互相關，並以心電模板匹配和神經脈衝串作應用。重點是每段程式都要對應一個數學定義與一個生理量。

This lab turns abstract signal definitions into code that can be plotted, measured and verified. Lab 1 generates the unit step, the unit impulse, exponential decay and a simplified electrocardiogram (ECG); Lab 2 uses convolution and a cardiovascular impulse response to understand linear time-invariant systems; Lab 3 computes energy, power, autocorrelation and cross-correlation, applying them to ECG template matching and neural spike trains. The key point is that every piece of code must correspond to one mathematical definition and one physiological quantity.


This lab turns abstract signal definitions into code you can plot, measure and verify. Lab 1 generates step, impulse, exponential and simplified ECG signals; Lab 2 uses convolution and a cardiovascular impulse response for LTI systems; Lab 3 computes energy, power and correlation with ECG template matching and neural spike trains.

本文件以中英對照方式重寫，保留原文的主題、週次與檔案用途，並修正明顯的數值或概念錯誤。閱讀時先看心智模型建立全圖，再用深度問題檢查理解，最後以詳解逐題核對計算與推理。
This bilingual rewrite preserves the original topic, week and file purpose while correcting clear numerical or conceptual errors. Read the mental models first for the whole picture, test yourself with the deep questions, then check every calculation against the worked solutions.

## 檔案用途與核心內容 File Purpose and Core Content

### Lab 1 基本生物醫學訊號生成 Signal Generation

- 目標：生成並視覺化單位階躍、單位脈衝、指數衰減藥物濃度與不同心率的簡化 ECG，標註 PQRST。
  Goal: generate and visualise the unit step, the unit impulse, exponentially decaying drug concentration and simplified ECGs at different heart rates, labelling PQRST.
- 單位脈衝以窄矩形近似，面積保持為 1；階躍是脈衝的積分。
  The unit impulse is approximated by a narrow rectangle whose area is kept equal to 1; the step is the integral of the impulse.
- 藥物濃度 C(t)=C0 exp(−ke t)，半衰期 t½=ln2/ke，時間常數 τ=1/ke。
  Drug concentration is C(t)=C0 exp(−ke t), with half-life t½=ln2/ke and time constant τ=1/ke.
- 預期輸出：四格圖（連續與離散階躍/脈衝）、半衰期標註的衰減曲線、三種心率 ECG。
  Expected output: a four-panel figure (continuous and discrete step/impulse), a decay curve annotated with the half-life, and ECGs at three heart rates.

### Lab 2 卷積與 LTI 系統 Convolution and LTI Systems

- 目標：以卷積計算系統輸出，驗證卷積定理（時域卷積等於頻域相乘），判讀穩定性。
  Goal: compute system output by convolution, verify the convolution theorem (convolution in the time domain equals multiplication in the frequency domain), and interpret stability.
- 心血管例子：脈衝響應與血壓輸出；極點在單位圓內（離散）或左半平面（連續）才穩定。
  Cardiovascular example: impulse response and blood-pressure output; a system is stable only if its poles lie inside the unit circle (discrete time) or in the left half-plane (continuous time).
- 預期輸出：脈衝響應與血壓圖、卷積定理驗證、多个系統穩定性分析。
  Expected output: plots of the impulse response and blood pressure, verification of the convolution theorem, and stability analysis of several systems.

### Lab 3 能量、功率與相關 Energy, Power and Correlation

- 目標：區分能量訊號與功率訊號，以互相關做 ECG 模板匹配，以自相關求神經脈衝串週期與功率譜。
  Goal: distinguish energy signals from power signals, perform ECG template matching with cross-correlation, and use autocorrelation to find the period and power spectrum of a neural spike train.
- 預期輸出：模板匹配峰值圖、脈衝串自相關與 ISI 直方圖、由自相關得的功率譜密度。
  Expected output: a template-matching peak plot, the spike-train autocorrelation and ISI histogram, and the power spectral density obtained from the autocorrelation.

交收要求：程式可重現、圖有軸標籤與單位、每個結論附數字而非只附圖。

Submission requirements: the code must be reproducible, figures must have axis labels and units, and every conclusion must be accompanied by numbers rather than figures alone.


## Python 實作 Python Implementation

以下精簡版涵蓋三個 Lab 的核心：訊號生成、卷積、相關與繪圖，逐行對應定義。

The streamlined version below covers the core of the three labs — signal generation, convolution, correlation and plotting — with each line corresponding to a definition.


```python
import numpy as np
import matplotlib.pyplot as plt
fs = 500.0; t = np.arange(0, 2, 1/fs)
step = (t >= 0.5).astype(float)
impulse = np.zeros_like(t); impulse[np.argmin(abs(t-0.5))] = fs  # area approx 1
ke = np.log(2) / 4.0                      # half-life 4 h
conc = 10 * np.exp(-ke * np.arange(0, 24, 0.1))
h = np.exp(-3*t) * (t >= 0)               # LTI impulse response
y = np.convolve(step, h)[:len(t)] / fs    # convolution integral
ecg = np.exp(-((t-1.0)**2)/(2*0.01**2))   # simplified R peak
corr = np.correlate(ecg, ecg, mode='full') / fs
fig, ax = plt.subplots(2, 2, figsize=(9, 6))
ax[0,0].plot(t, step); ax[0,0].set_title('Unit step')
ax[0,1].plot(np.arange(0,24,0.1), conc); ax[0,1].set_title('Drug decay mg/L vs h')
ax[1,0].plot(t, y); ax[1,0].set_title('Convolution output')
ax[1,1].plot(corr); ax[1,1].set_title('Autocorrelation')
for a in ax.ravel(): a.grid(True)
plt.tight_layout(); plt.savefig('w07_lab.png', dpi=150)
print('energy step segment', np.sum(step**2)/fs)
```

程式判讀 Code reading：先看輸入的單位與取樣間隔，再看核心公式如何逐行對應數學定義，最後看繪圖的軸標籤是否連單位一起寫明。改參數時一次只改一個，並記錄輸出如何改變，這是把程式當實驗儀器而非黑盒的基本紀律。

Code reading: first look at the units of the inputs and the sampling interval, then at how the core formulae correspond line by line to the mathematical definitions, and finally at whether the plot axis labels state the units as well. When changing parameters, change only one at a time and record how the output changes; this is the basic discipline of treating code as an experimental instrument rather than a black box.

Read inputs and units first, map each line to the mathematics second, and check axis labels with units last. Change one parameter at a time and record how the output moves.

## 術語對照表 Glossary

| 中文 | English | 定義 Definition |
|---|---|---|
| 單位階躍 | unit step | t≥0 為 1、t<0 為 0 的訊號 |
| 單位脈衝 | unit impulse | 面積為 1 的極窄訊號，階躍的導數 |
| 線性時不變 | LTI | 滿足疊加且特性不隨時間變的系統 |
| 脈衝響應 | impulse response | 系統對單位脈衝的輸出，完整刻畫 LTI 系統 |
| 卷積 | convolution | 輸入與脈衝響應的翻轉滑動積分 |
| 能量訊號 | energy signal | 總能量有限、平均功率為零 |
| 功率訊號 | power signal | 平均功率有限非零、總能量無限 |
| 自相關 | autocorrelation | 訊號與自身延遲版本的相似度 |
| 互相關 | cross-correlation | 兩訊號在不同延遲下的相似度 |
| 半衰期 | half-life | 量衰減至一半所需時間 |
| 時間常數 | time constant | 指數衰減至約 37% 的時間 |
| 模板匹配 | template matching | 以已知波形相關搜尋事件位置 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：訊號即函數 Signal as function

- 學者與年份 Scholar and year：Fourier 1822 奠定週期訊號分解，Oppenheim 1997 系統化訊號與系統教材。
  Scholar and year: Fourier (1822) laid the foundation for decomposing periodic signals, and Oppenheim (1997) systematised signals-and-systems teaching material.
- 機制 Mechanism：把生理量寫成時間函數，先分類連續/離散、週期/非週期、能量/功率
  Mechanism: write a physiological quantity as a function of time, first classifying it as continuous/discrete, periodic/non-periodic and energy/power.
- BME 應用 Application：ECG、EEG、血壓與藥物濃度統一用同一語言處理
  BME application: ECG, EEG, blood pressure and drug concentration are all handled in the same language.
- 具體數字 Concrete number：ECG 常用取樣 250–1000 Hz，診斷級 500 Hz
  Concrete number: ECG sampling is commonly 250–1000 Hz, and 500 Hz at diagnostic grade.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 2：脈衝響應刻畫系統 Impulse response characterises LTI

- 學者與年份 Scholar and year：Zadeh 1950 形式化時變與線性系統理論。
  Scholar and year: Zadeh (1950) formalised the theory of time-varying and linear systems.
- 機制 Mechanism：知道 h(t) 便知任意輸入輸出，卷積是疊加原理的積分形式
  Mechanism: once h(t) is known, the output for any input is known; convolution is the integral form of the superposition principle.
- BME 應用 Application：心血管、呼吸力學與藥物動力學都可近似 LTI
  BME application: the cardiovascular system, respiratory mechanics and pharmacokinetics can all be approximated as LTI.
- 具體數字 Concrete number：主動脈 Windkessel 時間常數約 1–2 秒
  Concrete number: the aortic Windkessel time constant is about 1–2 seconds.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 3：指數衰減是單室動力學 Exponential decay

- 學者與年份 Scholar and year：Widmark 1932 建立藥物動力學定量框架。
  Scholar and year: Widmark (1932) established the quantitative framework of pharmacokinetics.
- 機制 Mechanism：一階消除給出指數衰減，半衰期與濃度無關
  Mechanism: first-order elimination gives exponential decay, and the half-life is independent of concentration.
- BME 應用 Application：劑量間隔設計與輸注速率計算
  BME application: designing dosing intervals and calculating infusion rates.
- 具體數字 Concrete number：半衰期 4 小時藥物每 4 小時濃度減半
  Concrete number: for a drug with a 4-hour half-life, the concentration halves every 4 hours.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 4：相關量測相似與週期 Correlation measures similarity

- 學者與年份 Scholar and year：Wiener 1949 發展訊號預測與相關理論。
  Scholar and year: Wiener (1949) developed signal prediction and correlation theory.
- 機制 Mechanism：互相關峰值給延遲與匹配位置，自相關峰值給週期
  Mechanism: the cross-correlation peak gives the delay and matching position, while the autocorrelation peak gives the period.
- BME 應用 Application：R 波偵測、神經脈衝節律與延遲估計
  BME application: R-wave detection, neural spike rhythms and delay estimation.
- 具體數字 Concrete number：心率 60 bpm 自相關峰在延遲 1.0 秒
  Concrete number: at a heart rate of 60 bpm, the autocorrelation peak is at a lag of 1.0 second.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 5：穩定性由極點決定 Poles decide stability

- 學者與年份 Scholar and year：Nyquist 1932 提出頻域穩定判據。
  Scholar and year: Nyquist (1932) proposed a frequency-domain stability criterion.
- 機制 Mechanism：極點在左半平面輸出有界，右半平面指數發散
  Mechanism: with poles in the left half-plane the output is bounded, while poles in the right half-plane diverge exponentially.
- BME 應用 Application：生理回饋迴路與醫療儀器控制設計
  BME application: physiological feedback loops and medical-device control design.
- 具體數字 Concrete number：極點 −3 對應時間常數 0.33 秒
  Concrete number: a pole at −3 corresponds to a time constant of 0.33 seconds.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：連續模型對離散實作

- 甲 方最強論點 Strongest case for side A：生理過程本質連續，微分方程更貼近機制
  Strongest case for side A: physiological processes are inherently continuous, and differential equations come closer to the mechanism.
- 乙 方最強論點 Strongest case for side B：量測與計算必離散，差分方程與 FFT 才是實作語言
  Strongest case for side B: measurement and computation are necessarily discrete, so difference equations and the FFT are the language of implementation.
- 綜合判斷 Synthesis：以取樣定理橋接：頻寬受限時兩者等價
  Synthesis: bridge the two with the sampling theorem — when bandwidth is limited, the two are equivalent.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 2：LTI 近似對非線性生理

- 甲 方最強論點 Strongest case for side A：LTI 可解析、可疊加，臨床儀器設計夠用
  Strongest case for side A: LTI systems are analytically tractable and superposable, and suffice for clinical instrument design.
- 乙 方最強論點 Strongest case for side B：心血管與神經系統明顯非線性與時變，LTI 會漏掉適應
  Strongest case for side B: the cardiovascular and nervous systems are clearly nonlinear and time-varying, so LTI models miss adaptation.
- 綜合判斷 Synthesis：小訊號線性化加分段參數，註明工作點
  Synthesis: use small-signal linearisation with piecewise parameters, stating the operating point.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 3：模板匹配對機器學習偵測

- 甲 方最強論點 Strongest case for side A：相關模板可解釋、需數據少、即時性高
  Strongest case for side A: correlation templates are interpretable, need little data and run in real time.
- 乙 方最強論點 Strongest case for side B：學習模型對形態變異與噪聲更魯棒
  Strongest case for side B: learning models are more robust to morphological variation and noise.
- 綜合判斷 Synthesis：先以模板建立基線，再以學習模型超越並報告差異
  Synthesis: first establish a baseline with template matching, then surpass it with a learning model and report the difference.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

## 10 個深度問題 Ten Deep Questions

1. 單位脈衝面積為何必須是 1 而非高度為 1？Why must impulse area, not height, equal one?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 1。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 1 at the end of the chapter.

2. 卷積中翻轉一步的物理意義是甚麼？What does the flip in convolution mean physically?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 2。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 2 at the end of the chapter.

3. ECG 是能量訊號還是功率訊號？Is ECG an energy or power signal?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 3。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 3 at the end of the chapter.

4. 半衰期與時間常數如何換算？Convert half-life to time constant.
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 4。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 4 at the end of the chapter.

5. 自相關在零延遲的值代表甚麼？What does autocorrelation at zero lag represent?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 5。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 5 at the end of the chapter.

6. 極點由 −1 移到 −10，響應如何變？How does response change as pole moves from -1 to -10?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 6。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 6 at the end of the chapter.

7. 模板匹配峰值高度受振幅影響，如何正規化？How to normalise template matching?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 7。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 7 at the end of the chapter.

8. 離散卷積除以 fs 的原因？Why divide discrete convolution by fs?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 8。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 8 at the end of the chapter.

9. 心率加倍時 ECG 自相關峰位置如何移？Where does the autocorrelation peak move if heart rate doubles?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 9。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 9 at the end of the chapter.

10. 系統穩定但輸出仍可很大，為何？Why can a stable system still give huge output?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 10。
     Hint: first write down the known quantities, the unknowns and the units, then decide which model to use; the answer is in Worked Solution 10 at the end of the chapter.

## 圖解總覽 Diagrams

### 流程圖 Flowchart

```mermaid
flowchart TD
    A[生成訊號] --> B[定義系統]
    B --> C[卷積求輸出]
    C --> D[相關找事件]
    D --> E[驗證與繪圖]
    E --> F[驗證與修正]
    F --> B
```

### 時序圖 Sequence

```mermaid
sequenceDiagram
    participant A as 學生程式
    participant B as LTI 系統
    participant C as 繪圖輸出
    A->>B: 輸入與條件
    B->>C: 傳遞中間結果
    C-->>B: 回傳量測值
    B-->>A: 報告與判讀
```

### 狀態圖 State

```mermaid
stateDiagram-v2
    [*] --> 未執行
    未執行 --> 執行中
    執行中 --> 檢查圖形
    檢查圖形 --> 完成實驗
    完成實驗 --> [*]
    檢查圖形 --> 執行中: 未達標重做
```

### 甘特圖 Gantt

```mermaid
gantt
    title 學習與實作排程
    dateFormat YYYY-MM-DD
    section 基礎
    Lab1 訊號生成 :a1, 2026-01-05, 3d
    Lab2 卷積 :a2, after a1, 3d
    section 深化
    Lab3 相關 :a3, after a2, 4d
    寫結論 :a4, after a3, 2d
```

### 比重圖 Pie

```mermaid
pie title 投入比重
    "程式實作" : 40
    "數學推導" : 25
    "繪圖判讀" : 20
    "生理連結" : 15
```

## Deep Dive 專題深挖

### Deep Dive 1：階躍與脈衝的積分關係

階躍是脈衝的積分，脈衝是階躍的導數；離散實作時脈衝高度取 fs 使面積（高度乘取樣間隔）為 1。

The step is the integral of the impulse and the impulse is the derivative of the step; in a discrete implementation the impulse height is taken as fs so that its area (height multiplied by the sampling interval) equals 1.


The step is the integral of the impulse; in discrete code the impulse height is fs so its area is one.

$$u(t)=\int_{-\infty}^{t}\delta(\tau)d\tau,\quad \int_{-\infty}^{\infty}\delta(t)dt=1$$

變量定義與數字例 Variables and numeric example：fs=500 Hz，dt=0.002 s，高度 500 乘 dt 等於 1，單位正確。

Variables and numeric example: fs=500 Hz and dt=0.002 s, so a height of 500 multiplied by dt equals 1 and the units are correct.


真實案例 Real case：起搏器脈衝以電荷（面積）而非峰值電壓決定捕獲閾值。

Real case: for a pacemaker pulse, capture threshold is determined by charge (area) rather than peak voltage.


常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: ignoring unit conversion and scope of applicability, and treating an empirical constant as a universal law; the correct approach is to check dimensions first, substitute numbers next, and finally verify with a limiting case whether the direction is reasonable.

Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 2：卷積積分與疊加

任意輸入可分解為脈衝串，每個脈衝激起縮放延遲的 h(t)，疊加得卷積積分；離散版以求和近似並乘 dt。

Any input can be decomposed into a train of impulses, each impulse exciting a scaled, delayed h(t); superposition then gives the convolution integral, while the discrete version approximates it by a sum multiplied by dt.


Decompose input into impulses; each excites a scaled delayed h(t); superposition gives convolution.

$$y(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)d\tau$$

變量定義與數字例 Variables and numeric example：x 為階躍、h=exp(−3t)，y(t)=(1−exp(−3t))/3，t=1 s 時約 0.317。

Variables and numeric example: with x a step and h=exp(−3t), y(t)=(1−exp(−3t))/3, which at t=1 s is about 0.317.


真實案例 Real case：血壓波形可看成心輸出量脈衝串經動脈順應性平滑的結果。

Real case: the blood-pressure waveform can be viewed as a train of cardiac-output impulses smoothed by arterial compliance.


常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: neglecting unit conversions and the range over which a result applies, mistaking an empirical constant for a universal law; instead, check dimensions first, then insert the numbers, and lastly test the direction against a limiting case.

Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 3：能量與功率

能量對全時積分平方；功率取時間平均。有限長記錄兩者都可算，但分類看無限時間極限。

Energy integrates the squared signal over all time, while power takes its time average. For a finite-length record both can be computed, but classification depends on the infinite-time limit.


Energy integrates squared signal; power averages it over time.

$$E=\int x^2(t)dt,\quad P=\lim_{T\to\infty}\frac{1}{2T}\int_{-T}^{T}x^2(t)dt$$

變量定義與數字例 Variables and numeric example：幅值 1 mV 正弦 ECG 近似功率 0.5 mV²，RMS 約 0.71 mV。

Variables and numeric example: a sinusoidal ECG approximation of amplitude 1 mV has power 0.5 mV² and an RMS value of about 0.71 mV.


真實案例 Real case：肌電圖 RMS 幅值用於疲勞評估，屬功率量測。

Real case: the RMS amplitude of the electromyogram is used to assess fatigue and is a power measurement.


常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: overlooking unit conversion and applicability limits and taking an empirical constant to be a universal law; the right procedure is a dimensional check first, numerical substitution second, and a limiting-case check of the direction last.

Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 4：相關與模板匹配

互相關逐延遲比較模板與訊號，峰值位置即事件位置；正規化相關把結果限於 −1 至 1，消除振幅影響。

Cross-correlation compares the template with the signal lag by lag, and the peak position is the event position; normalised correlation confines the result to −1 to 1, eliminating the effect of amplitude.


Cross-correlation compares template and signal at each lag; normalised correlation removes amplitude effects.

$$R_{xy}[k]=\sum_n x[n]y[n-k]$$

變量定義與數字例 Variables and numeric example：模板長 0.1 秒、fs=500 共 50 點，峰值延遲 250 點即 0.5 秒。

Variables and numeric example: a template 0.1 seconds long at fs=500 contains 50 points, and a peak lag of 250 points corresponds to 0.5 seconds.


真實案例 Real case：Holter 分析以模板匹配分類正常與室性早搏波形。

Real case: Holter analysis uses template matching to classify normal beats and premature ventricular contractions.


常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: disregarding unit conversion and scope, and treating an empirical constant as universally valid; properly, one checks dimensions first, substitutes numbers afterwards, and finally confirms the direction with a limiting case.

Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 5：一階藥物動力學

單室一階消除的微分方程解是指數衰減；重複給藥疊加各劑量衰減曲線，穩態峰谷比由間隔與半衰期決定。

The solution of the differential equation for one-compartment first-order elimination is exponential decay; with repeated dosing the decay curves of the individual doses superpose, and the steady-state peak-to-trough ratio is determined by the dosing interval and the half-life.


One-compartment first-order elimination gives exponential decay; repeated doses superpose.

$$C(t)=C_0 e^{-k_e t},\quad t_{1/2}=\frac{\ln 2}{k_e}$$

變量定義與數字例 Variables and numeric example：ke=0.173 /h，t½=4 h；8 小時後濃度為初值 25%。

Variables and numeric example: ke=0.173 /h and t½=4 h; after 8 hours the concentration is 25% of its initial value.


真實案例 Real case：抗生素劑量間隔按半衰期與腎功能調整，避免毒性累積。

Real case: antibiotic dosing intervals are adjusted according to half-life and renal function to avoid toxic accumulation.


常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: failing to convert units or respect the applicable range, thereby elevating an empirical constant into a universal law; the sound method is to verify dimensions first, plug in numbers next, and use a limiting case last to check that the direction makes sense.

Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

## 詳解 Worked Solutions

### 詳解 1：脈衝面積

- 脈衝定義在積分性質：與任何函數乘積積分取該點值。
  The impulse is defined by its integral property: the integral of its product with any function picks out that function's value at the point.
- 高度無限、寬度趨零、面積 1，三者缺一不可。
  Infinite height, width tending to zero and area 1 — none of the three can be missing.
- 離散碼高度取 fs 正是保持面積。
  Taking the height as fs in discrete code is precisely what preserves the area.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: report each number together with its units and assumptions; a number on its own has no engineering meaning.

### 詳解 2：翻轉意義

- h(t−τ) 表示 τ 時刻輸入的影響在 t 時刻的年齡是 t−τ。
  h(t−τ) means that the effect of the input at time τ has age t−τ at time t.
- 翻轉加平移編碼因果與記憶，而非數學技巧。
  Flip plus shift encodes causality and memory, rather than being a mere mathematical trick.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: numbers must be reported along with their units and assumptions, since an isolated number carries no engineering significance.

### 詳解 3：ECG 分類

- 理想無限 ECG 平均功率有限非零，屬功率訊號。
  An ideal infinite ECG has finite, non-zero average power and is therefore a power signal.
- 有限記錄能量有限，報告時註明記錄長度。
  A finite record has finite energy; state the record length when reporting it.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: present figures together with units and assumptions — a bare number means nothing in engineering terms.

### 詳解 4：半衰期換算

- τ=1/ke，t½=ln2/ke=0.693τ。
- t½=4 h 則 τ≈5.77 h。
  If t½=4 h, then τ≈5.77 h.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: always state the units and assumptions alongside a number; by itself, a number has no engineering meaning.

### 詳解 5：零延遲自相關

- R(0) 等於平均功率（功率訊號）或能量（能量訊號）。
  R(0) equals the average power (for a power signal) or the energy (for an energy signal).
- 是自相關最大值，作正規化分母。
  It is the maximum of the autocorrelation and serves as the normalising denominator.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: a number reported without its units and assumptions is engineering-wise meaningless, so report all three together.

### 詳解 6：極點移動

- 時間常數由 1 s 縮至 0.1 s，響應快十倍。
  The time constant shrinks from 1 s to 0.1 s, so the response is ten times faster.
- 直流增益若分子不變則跌至十分之一。
  If the numerator is unchanged, the DC gain falls to one tenth.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: accompany every number with its units and assumptions, because a lone number has no engineering meaning.

### 詳解 7：正規化

- 除以模板與訊號片段能量的幾何平均。
  Divide by the geometric mean of the energies of the template and the signal segment.
- 得相關係數，閾值如 0.9 可跨病人比較。
  This yields a correlation coefficient, and a threshold such as 0.9 can be compared across patients.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: report numbers with units and assumptions attached; standing alone, a number conveys no engineering meaning.

### 詳解 8：除以 fs

- 求和近似積分須乘 dt=1/fs。
  A sum approximating an integral must be multiplied by dt=1/fs.
- 漏乘會令輸出隨取樣率放大，屬常見錯誤。
  Omitting that factor makes the output grow with the sampling rate, a common error.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: numbers gain engineering meaning only when reported with their units and assumptions, never on their own.

### 詳解 9：心率加倍

- 週期由 1.0 s 縮至 0.5 s，自相關首峰左移至 0.5 s。
  The period shrinks from 1.0 s to 0.5 s, and the first autocorrelation peak shifts left to 0.5 s.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: state each result as a number plus units and assumptions, since a solitary number is meaningless for engineering.

### 詳解 10：穩定但增益大

- 穩定只保證有界，不保證小。
  Stability guarantees only boundedness, not smallness.
- 共振附近增益可放大數十倍，儀器設計須查頻率響應峰值。
  Near resonance the gain can be amplified by tens of times, so instrument design must check the peak of the frequency response.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: engineering meaning requires a number to be reported together with its units and assumptions, not in isolation.

## 總結與自我檢查 Summary and Self-Check

三個 Lab 共用一條主線：定義訊號、刻畫系統、以相關找事件，全部以程式驗證數學。
One thread runs through the labs: define signals, characterise systems, find events by correlation, verify maths with code.

- [ ] 能用中文與英文各用兩句話說明本週核心機制。
  I can explain this week's core mechanism in two sentences each in Chinese and in English.
- [ ] 能獨立完成文末十題並解釋每一步的單位。
  I can complete the ten questions at the end of the chapter independently and explain the units at every step.
- [ ] 能指出至少一個模型失效的條件與替代方法。
  I can point to at least one condition under which a model fails, and an alternative method.
- [ ] 能把結果連回臨床或工程決策，而不只停留在公式。
  I can connect the results back to a clinical or engineering decision rather than stopping at the formulae.

## 延伸討論 Extended Discussion

延伸一：取樣間隔的隱藏角色。離散卷積、能量與相關全部含 dt 因子，漏掉它結果會隨 fs 線性放大而圖形形狀不變，最難察覺。養成習慣：每個求和旁邊寫明它近似哪個積分，單位檢查立刻暴露錯誤。The dt factor hides in every discrete sum that approximates an integral.

Extension 1: the hidden role of the sampling interval. Discrete convolution, energy and correlation all contain a dt factor; omitting it makes the result grow linearly with fs while the shape of the plot stays unchanged, which is the hardest error to notice. Make it a habit to write beside every sum which integral it approximates, and a unit check will immediately expose the error.


延伸二：ECG 合成模型的限制。簡化高斯峰疊加能教形態與心率，但真實 ECG 的 ST 段、T 波不對稱與基線漂移都缺席；用合成訊號驗證演算法時，結論只能及於合成條件，臨床宣稱須用真實資料庫如 PhysioNet 驗證。Synthetic ECG validates code, not clinical performance.

Extension 2: limitations of synthetic ECG models. A superposition of simplified Gaussian peaks can teach morphology and heart rate, but the ST segment, T-wave asymmetry and baseline drift of a real ECG are all absent; when synthetic signals are used to validate an algorithm, the conclusions extend only to the synthetic conditions, and clinical claims must be validated on real databases such as PhysioNet.


延伸三：卷積與濾波的統一。任何 LTI 濾波器都是卷積，FIR 濾波器的係數就是脈衝響應取樣；下週學濾波器設計時，本週的 h(t) 會以係數形式回來，頻域乘法則解釋為何卷積定理令快速卷積成為可能。Filtering is convolution with designed coefficients.

Extension 3: the unity of convolution and filtering. Every LTI filter is a convolution, and the coefficients of an FIR filter are samples of its impulse response; when filter design is studied next week, this week's h(t) will return in the form of coefficients, while multiplication in the frequency domain explains why the convolution theorem makes fast convolution possible.


延伸四：神經脈衝串的統計。ISI 直方圖形狀揭示放電機制：規則放電峰窄、泊松放電指數衰減、爆發放電雙峰。自相關與 ISI 互補，前者看節律、後者看間隔分佈，腦機介面解碼同時用兩者。ISI histograms reveal firing mechanisms.

Extension 4: statistics of neural spike trains. The shape of the ISI histogram reveals the firing mechanism: regular firing gives a narrow peak, Poisson firing an exponential decay, and bursting a bimodal distribution. Autocorrelation and the ISI complement each other — the former looks at rhythm, the latter at the distribution of intervals — and brain–computer interface decoding uses both.


延伸五：即時處理的因果約束。離線卷積可用未來樣本，即時監測器只能用過去，延遲與準確率要交換。設計床邊警報時，演算法延遲本身是安全參數，須在報告中明示。Real-time monitors trade delay against accuracy.

Extension 5: the causality constraint in real-time processing. Offline convolution can use future samples, whereas a real-time monitor can use only the past, so delay and accuracy must be traded off. When designing a bedside alarm, the algorithm's delay is itself a safety parameter and must be stated explicitly in the report.


## 學習方法與錯誤訂正 Study Method and Error Correction

有效學習不是重讀，而是提取練習：合上文件，用中文寫出機制鏈，再用英文寫出關鍵術語與單位，最後默寫一條方程並代入一組數字。若三步有一步卡住，卡住的位置就是要回看的小節，而不是整章重讀。錯題訂正要分類記錄：概念錯誤指模型選錯，計算錯誤指算術或單位，判讀錯誤指數字正確但結論方向相反。三類錯誤的補救完全不同，混在一起只會令複習低效。

Effective learning is not re-reading but retrieval practice: close the document, write out the chain of mechanisms in Chinese, then write the key terms and units in English, and finally reproduce an equation from memory and substitute a set of numbers. If you get stuck at any of the three steps, the place where you are stuck is the section to revisit, rather than re-reading the whole chapter. Errors should be recorded by category: a conceptual error means the wrong model was chosen, a computational error means arithmetic or units went wrong, and an interpretive error means the number is correct but the direction of the conclusion is reversed. The remedies for the three categories are completely different, and mixing them together only makes revision inefficient.

Retrieval practice beats re-reading: close the file, write the mechanism chain in Chinese, the key terms and units in English, then reproduce one equation with numbers. Classify every error as conceptual, computational or interpretive, because each class needs a different remedy.

間隔複習安排 Spaced review：一日後重做深度問題中答錯的題，一週後只看圖解與方程回憶全章，一個月後把本週方法用到一個新情境（例如換一個器官、換一組參數）。能遷移到新情境，才算真正掌握；只能重現原題答案，多半只是記住數字。考試與臨床工作遇到的永遠是新情境，因此遷移練習的價值高於刷同類題。

Spaced review: one day later, redo the deep questions you answered incorrectly; one week later, recall the whole chapter looking only at the diagrams and equations; one month later, apply this week's method to a new situation (for example, a different organ or a different set of parameters). Only when you can transfer the method to a new situation have you truly mastered it; if you can merely reproduce the answers to the original questions, you have mostly just memorised numbers. Examinations and clinical work always present new situations, so transfer practice is worth more than drilling similar questions.

Review after one day, one week and one month, and at the month mark apply the method to a new scenario. Transfer to new situations, not reproduction of old answers, is the evidence of mastery.

數字敏感度練習 Numerical sensitivity：每條方程至少做一次「參數加倍」思想實驗，預測輸出方向與倍數，再用程式或手算驗證。工程師的直覺就是這種敏感度地圖：知道哪個參數主導結果、哪個參數幾乎不影響，設計時才知把測量精度與成本花在哪裡。報告中附敏感度一句話，往往比多一位小數更有價值。

Numerical sensitivity practice: for every equation, perform at least one 'double the parameter' thought experiment, predicting the direction and factor of the change in output, then verify it by code or by hand. An engineer's intuition is exactly this map of sensitivities: knowing which parameter dominates the result and which barely matters tells you where to spend measurement precision and cost when designing. Including one sentence on sensitivity in a report is often worth more than an extra decimal place.

For each equation, double one parameter mentally, predict the output change, then verify. Knowing which parameter dominates tells you where to spend measurement precision and cost.

與同儕討論的方法 Peer discussion：向同伴用三分鐘講解本週最難的一題，對方只准問「為何」與「單位是甚麼」。講解時卡住的地方，就是自己以為懂但其實未懂的地方；能答出兩個追問，理解深度通常已達考試要求。這種費曼式講解對雙語學習尤其有效，因為換語言重述會暴露術語與概念的混淆。

Peer discussion: explain this week's hardest question to a partner in three minutes, while the partner is allowed to ask only 'why' and 'what are the units'. The places where you stall while explaining are the places you thought you understood but actually do not; if you can answer two such follow-up questions, your depth of understanding usually already meets examination requirements. This Feynman-style explanation is especially effective for bilingual learning, because restating in another language exposes confusion between terms and concepts.

Teach the hardest problem to a peer in three minutes while they ask only why and what units. Where you stall is where understanding is shallow; bilingual restatement exposes term-concept confusion.

## References 參考文獻

1. Oppenheim, A. V., & Willsky, A. S. (1997). Signals and Systems (2nd ed.). Prentice Hall.
2. Rangayyan, R. M. (2015). Biomedical Signal Analysis: A Case-Study Approach (2nd ed.). Wiley-IEEE Press.
3. Fourier, J. (1822). Théorie analytique de la chaleur. Firmin Didot.
4. Nyquist, H. (1932). Regeneration theory. Bell System Technical Journal, 11(1), 126-147.
5. Wiener, N. (1949). Extrapolation, Interpolation, and Smoothing of Stationary Time Series. MIT Press.
6. Zadeh, L. A. (1950). Frequency analysis of variable networks. Proceedings of the IRE, 38(3), 291-299.

