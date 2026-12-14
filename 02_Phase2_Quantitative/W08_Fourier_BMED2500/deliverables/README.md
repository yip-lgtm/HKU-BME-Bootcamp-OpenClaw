# Week 8 Deliverables — Fourier Transform & Spectrum Analysis (BMED2500)

> 週次與用途 Week and purpose：第 8 週 BMED2500 交付作業 Week 8 deliverables：FFT 問題集 50 分、EEG 頻譜報告 40 分、混疊創意挑戰加分 5 分；週日 23:59 HKT 截止，PDF 加 .ipynb/.py。
> Week and purpose: the Week 8 BMED2500 deliverables consist of an FFT problem set worth 50 marks, an EEG spectrum report worth 40 marks, and an aliasing creative challenge worth 5 bonus marks; the deadline is Sunday at 23:59 HKT, submitted as a PDF plus .ipynb/.py files.

## 導讀 Introduction

本週交付把傅里葉分析由公式變成可評分的工程產出：手算八點 DFT 並以程式驗證、判讀取樣與混疊、設計 STFT 參數、分析拉普拉斯傳遞函數，再完成 EEG α 波事件的頻譜報告與混疊視覺挑戰。每題都要求數字、圖與臨床判讀三者齊全，缺一扣分。

This week's deliverables turn Fourier analysis from formulae into assessable engineering output: computing an eight-point DFT by hand and verifying it in code, interpreting sampling and aliasing, designing STFT parameters, analysing a Laplace transfer function, and then completing a spectral report on an EEG alpha-wave event together with an aliasing visual challenge. Every question requires numbers, plots and clinical interpretation together, and marks are deducted if any one of the three is missing.

This week turns Fourier analysis into assessable engineering output: hand-computed DFT verified in code, sampling and aliasing analysis, STFT design, Laplace transfer functions, an EEG alpha-event spectral report and an aliasing visualisation challenge. Numbers, plots and clinical interpretation are all required.

本文件以中英對照方式重寫，保留原文的主題、週次與檔案用途，並修正明顯的數值或概念錯誤。閱讀時先看心智模型建立全圖，再用深度問題檢查理解，最後以詳解逐題核對計算與推理。

This document has been rewritten in a bilingual Chinese-English format, preserving the original topic, week and file purpose while correcting clear numerical or conceptual errors. When reading, first use the mental models to build the whole picture, then use the deep questions to check understanding, and finally use the worked solutions to verify each calculation and line of reasoning question by question.
This bilingual rewrite preserves the original topic, week and file purpose while correcting clear numerical or conceptual errors. Read the mental models first for the whole picture, test yourself with the deep questions, then check every calculation against the worked solutions.

## 檔案用途與核心內容 File Purpose and Core Content

### Deliverable 1 FFT 分析問題集（50 分）

- P1（15 分）：x[n]=[1,2,3,4,5,6,7,8] 八點 DFT 手算、np.fft.fft 驗證、幅值相位圖、fs=1000 Hz 時 X[2] 對應 250 Hz、逆 DFT 還原。
  P1 (15 marks): hand-compute the eight-point DFT of x[n]=[1,2,3,4,5,6,7,8], verify it with np.fft.fft, plot magnitude and phase, note that at fs=1000 Hz X[2] corresponds to 250 Hz, and recover the signal with the inverse DFT.
- P2（15 分）：呼吸 0.25 Hz、心率 1.2 Hz、肌肉偽影 60 Hz；最低取樣率 120 Hz 以上；fs=100 Hz 時 60 Hz 混疊至 40 Hz；設計抗混疊低通；解釋實務取樣率取 2–5 倍奈奎斯特的原因。
  P2 (15 marks): respiration at 0.25 Hz, heart rate at 1.2 Hz and a muscle artefact at 60 Hz; the minimum sampling rate must be above 120 Hz; at fs=100 Hz the 60 Hz component aliases to 40 Hz; design an anti-aliasing low-pass filter; and explain why practical sampling rates are chosen at 2-5 times the Nyquist rate.
- P3（10 分）：EEG 癲癇事件 30–35 秒、fs=250 Hz、nperseg=256、noverlap=192，計時間與頻率解析度及幀數，判讀定位與分辨能力。
  P3 (10 marks): an EEG seizure event from 30-35 seconds, fs=250 Hz, nperseg=256 and noverlap=192; calculate the time and frequency resolutions and the number of frames, and interpret the localisation and discrimination capability.
- P4（10 分）：H(s)=1/((2s+1)(4s+1)) 極點零點、穩定性、脈衝與階躍響應、主導時間常數。
  P4 (10 marks): for H(s)=1/((2s+1)(4s+1)), find the poles and zeros, stability, impulse and step responses, and the dominant time constant.
- 評分規準：P1 計算 6、程式 4、圖 3、判讀 2；其餘按原文 rubric 逐項給分。
  Marking rubric: for P1, calculation 6, code 4, plots 3 and interpretation 2; the rest are marked item by item according to the original rubric.

### Deliverable 2 EEG 頻譜分析報告（40 分）

- 數據：20 秒、fs=250 Hz、粉紅噪聲背景、10 Hz α 幅值 0.5、8–12 秒 α 爆發幅值 2.5、5 秒 30 Hz 肌肉偽影 0.5 秒。
  Data: 20 seconds, fs=250 Hz, a pink-noise background, 10 Hz alpha with amplitude 0.5, an alpha burst of amplitude 2.5 from 8-12 seconds, and a 30 Hz muscle artefact lasting 0.5 seconds at 5 seconds.
- 前處理濾波 5 分、FFT 與 Welch PSD 10 分、STFT 與 α 功率 ERS 量化 10 分、臨床判讀與限制 10 分、程式品質 5 分。
  Preprocessing filtering 5 marks, FFT and Welch PSD 10 marks, STFT and alpha-power ERS quantification 10 marks, clinical interpretation and limitations 10 marks, and code quality 5 marks.

### Deliverable 3 混疊藝術挑戰（加分 5 分）

- 以旋轉輻條或條紋圖案演示低取樣率下凍結或反轉，附滑桿或動畫，並連回手術頻閃、監測器閃爍等臨床情境。
  Use rotating spokes or a striped pattern to demonstrate freezing or reversal at a low sampling rate, with a slider or animation, and link it back to clinical scenarios such as surgical strobe lighting and monitor flicker.

### 提交規格 Submission

- 檔名 [StudentID]_W08_[DeliverableName].[ext]；附 requirements.txt；隨機種子固定確保可重現。
  File name [StudentID]_W08_[DeliverableName].[ext]; include requirements.txt; fix the random seed to ensure reproducibility.

## Python 實作 Python Implementation

範例程式完成 P1 驗證與 EEG Welch PSD 骨架，學生須自行補齊判讀與圖註。

The example code completes the P1 verification and the skeleton of the EEG Welch PSD; students must supply the interpretation and figure captions themselves.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
x = np.arange(1, 9, dtype=float)
X = np.fft.fft(x); print(np.round(X, 3))
print('X[2] freq Hz at fs=1000:', 2 * 1000 / 8)
print('inverse check:', np.allclose(np.fft.ifft(X).real, x))
fs = 250.0; t = np.arange(0, 20, 1/fs); rng = np.random.default_rng(8)
eeg = 0.5*np.sin(2*np.pi*10*t) + 0.3*rng.standard_normal(len(t))
burst = (t >= 8) & (t <= 12)
eeg[burst] += 2.0*np.sin(2*np.pi*10*t[burst])
f, psd = signal.welch(eeg, fs, nperseg=512)
alpha = (f >= 8) & (f <= 13)
print('alpha band power:', np.trapezoid(psd[alpha], f[alpha]))
plt.figure(figsize=(7,4)); plt.semilogy(f, psd)
plt.xlim(0, 60); plt.xlabel('Frequency (Hz)'); plt.ylabel('PSD (uV^2/Hz)')
plt.tight_layout(); plt.savefig('eeg_psd.png', dpi=150)
```

程式判讀 Code reading：先看輸入的單位與取樣間隔，再看核心公式如何逐行對應數學定義，最後看繪圖的軸標籤是否連單位一起寫明。改參數時一次只改一個，並記錄輸出如何改變，這是把程式當實驗儀器而非黑盒的基本紀律。

Code reading: first look at the units and sampling interval of the inputs, then at how the core formulae correspond line by line to the mathematical definitions, and finally at whether the plot axis labels state the units as well. When changing parameters, change only one at a time and record how the output changes; this is the basic discipline of treating code as an experimental instrument rather than a black box.
Read inputs and units first, map each line to the mathematics second, and check axis labels with units last. Change one parameter at a time and record how the output moves.

## 術語對照表 Glossary

| 中文 | English | 定義 Definition |
|---|---|---|
| 離散傅里葉變換 | DFT | 有限長序列的頻域表示 |
| 快速傅里葉變換 | FFT | DFT 的快速演算法 |
| 取樣定理 | sampling theorem | 取樣率須高於最高頻率兩倍 |
| 混疊 | aliasing | 高頻摺疊成假低頻 |
| 奈奎斯特頻率 | Nyquist frequency | 取樣率的一半 |
| 功率譜密度 | PSD | 功率隨頻率的分佈 |
| 短時傅里葉變換 | STFT | 滑動窗的時頻分析 |
| 頻譜圖 | spectrogram | STFT 幅值的時頻圖 |
| 事件相關同步 | ERS | 事件期間某頻帶功率上升 |
| 拉普拉斯變換 | Laplace transform | 微分方程轉代數的變換 |
| 極點 | pole | 傳遞函數分母為零的 s 值 |
| 抗混疊濾波器 | anti-aliasing filter | 取樣前移除奈奎斯特以上頻率的低通 |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：頻域分解 Frequency decomposition

- 學者與年份 Scholar and year：Fourier 1822。
  Scholar and year: Fourier (1822).
- 機制 Mechanism：訊號分解為不同頻率正弦的疊加，係數即頻譜
  Mechanism: in this mental model, a signal is decomposed into a superposition of sinusoids at different frequencies, and the coefficients are the spectrum.
- BME 應用 Application：EEG 頻帶功率、ECG 諧波與影像頻域濾波
  BME application: EEG band power, ECG harmonics and frequency-domain filtering of images.
- 具體數字 Concrete number：α 帶 8–13 Hz，β 帶 13–30 Hz
  Concrete number: the alpha band is 8-13 Hz and the beta band is 13-30 Hz.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
  Reading cue: first confirm the units and boundary conditions, then compare orders of magnitude; if a result deviates from expectation by more than an order of magnitude, the model assumptions rather than the arithmetic are usually at fault.
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 2：取樣與混疊 Sampling and aliasing

- 學者與年份 Scholar and year：Nyquist 1928 與 Shannon 1949 建立取樣定理。
  Scholar and year: Nyquist (1928) and Shannon (1949) established the sampling theorem.
- 機制 Mechanism：取樣率不足時高頻摺疊為假低頻且不可逆
  Mechanism: in this mental model, when the sampling rate is insufficient, high frequencies fold into false low frequencies and the process is irreversible.
- BME 應用 Application：醫療儀器取樣率與抗混疊濾波設計
  BME application: designing sampling rates and anti-aliasing filters for medical instruments.
- 具體數字 Concrete number：60 Hz 偽影在 fs=100 Hz 混疊至 40 Hz
  Concrete number: a 60 Hz artefact aliases to 40 Hz at fs=100 Hz.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
  Reading cue: check units and boundary conditions before comparing magnitudes; a discrepancy of tenfold or more usually points to a wrong modelling assumption instead of a calculation slip.
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 3：時頻不確定性 Time-frequency tradeoff

- 學者與年份 Scholar and year：Gabor 1946 提出時頻原子與不確定原理。
  Scholar and year: Gabor (1946) proposed time-frequency atoms and the uncertainty principle.
- 機制 Mechanism：窗越長頻率解析越好、時間解析越差，乘積有下限
  Mechanism: in this mental model, a longer window gives better frequency resolution but worse time resolution, and their product has a lower bound.
- BME 應用 Application：癲癇定位與心音分析的窗長選擇
  BME application: choosing window length for seizure localisation and heart-sound analysis.
- 具體數字 Concrete number：256 點窗在 250 Hz 下 Δf 約 0.98 Hz
  Concrete number: a 256-point window at 250 Hz gives Δf of about 0.98 Hz.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
  Reading cue: verify units and boundary conditions first and only then compare orders of magnitude; being out by more than a factor of ten normally means the assumed model, not the arithmetic, is wrong.
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 4：Welch 平均降變異 Welch averaging

- 學者與年份 Scholar and year：Welch 1967。
  Scholar and year: Welch (1967).
- 機制 Mechanism：分段加窗平均週期圖，以解析度換估計穩定
  Mechanism: in this mental model, windowed segment periodograms are averaged, trading resolution for a more stable estimate.
- BME 應用 Application：EEG 與心率變異的 PSD 估計
  BME application: PSD estimation for EEG and heart-rate variability.
- 具體數字 Concrete number：分段平均令變異約按段數下降
  Concrete number: segment averaging makes the variance fall roughly in proportion to the number of segments.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
  Reading cue: confirm the units and the boundary conditions before judging magnitude; if the answer is an order of magnitude away from expectation, suspect the model assumptions before the arithmetic.
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 5：極點決定動態 Poles set dynamics

- 學者與年份 Scholar and year：Laplace 1812 變換理論，Heaviside 1893 工程化運算微積分。
  Scholar and year: Laplace (1812) for transform theory, and Heaviside (1893) for engineering operational calculus.
- 機制 Mechanism：傳遞函數極點位置給時間常數與穩定性
  Mechanism: in this mental model, the pole positions of a transfer function give the time constants and stability.
- BME 應用 Application：藥物吸收與生理系統階躍響應預測
  BME application: predicting step responses in drug absorption and physiological systems.
- 具體數字 Concrete number：極點 −0.25 與 −0.5 對應 τ=4 與 2 小時
  Concrete number: poles at -0.25 and -0.5 correspond to τ=4 and 2 hours respectively.
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
  Reading cue: start with units and boundary conditions, then compare orders of magnitude; a tenfold-or-larger miss is usually caused by model assumptions rather than arithmetic.
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：全長 FFT 對 STFT

- 甲 方最強論點 Strongest case for side A：全長 FFT 頻率解析最佳、計算簡單
  Strongest case for side A: a full-length FFT gives the best frequency resolution and is simple to compute.
- 乙 方最強論點 Strongest case for side B：非平穩 EEG 事件被全長平均稀釋，STFT 才能定位
  Strongest case for side B: a non-stationary EEG event is diluted by full-length averaging, and only the STFT can localise it.
- 綜合判斷 Synthesis：事件分析用 STFT，穩態頻譜用 Welch，報告註明選擇理由
  Synthesis: use the STFT for event analysis and Welch for steady-state spectra, and state the reason for the choice in the report.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
  Practical implication: a fundamental disagreement is not about picking a side, but about stating the scope of applicability, failure conditions and validation method so that others can reproduce and challenge the conclusion.
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 2：高取樣率對成本功耗

- 甲 方最強論點 Strongest case for side A：高 fs 遠離混疊、保留波形細節
  Strongest case for side A: a high fs stays far from aliasing and preserves waveform detail.
- 乙 方最強論點 Strongest case for side B：高 fs 增加儲存、功耗與無線傳輸負擔
  Strongest case for side B: a high fs increases the storage, power-consumption and wireless-transmission burden.
- 綜合判斷 Synthesis：按訊號頻寬加 2–5 倍裕度，而非盲目拉高
  Synthesis: add a margin of 2-5 times the signal bandwidth rather than raising the rate blindly.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
  Practical implication: for this fundamental disagreement, do not merely take sides; write down where each choice applies, when it fails and how it was validated, so the conclusion can be reproduced and challenged by others.
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 3：手算 DFT 對直接呼叫 FFT

- 甲 方最強論點 Strongest case for side A：手算建立定義與對稱性直覺
  Strongest case for side A: hand calculation builds intuition for the definition and for symmetry.
- 乙 方最強論點 Strongest case for side B：實務必用 FFT，手算八點以外不切實際
  Strongest case for side B: in practice the FFT must be used, and hand calculation beyond eight points is impractical.
- 綜合判斷 Synthesis：手算小例子驗證程式，之後信任但抽查 Parseval 等恆等式
  Synthesis: verify code with a small hand-worked example, then trust it but spot-check identities such as Parseval's.
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
  Practical implication: the point of a fundamental disagreement is not choosing a camp, but specifying applicability, failure conditions and validation so that the conclusion remains reproducible and open to challenge.
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

## 10 個深度問題 Ten Deep Questions

1. 八點 DFT 的 X[0] 為何等於樣本總和？Why does X[0] equal the sample sum?

Why does X[0] of an eight-point DFT equal the sum of the samples?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 1。
   Hint: first write down the known quantities, unknown quantities and units, then decide which model to use; the answer is in Worked Solution 1 at the end.

2. 實訊號 DFT 的共軛對稱如何省一半計算？How does conjugate symmetry halve computation?

How does the conjugate symmetry of a real signal's DFT save half the computation?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 2。
   Hint: list the knowns, unknowns and units before choosing a model; see Worked Solution 2 at the end for the answer.

3. fs=100 Hz 時 60 Hz 混疊至多少？Where does 60 Hz alias at fs=100 Hz?

At fs=100 Hz, to what frequency does 60 Hz alias?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 3。
   Hint: write out what is known, what is unknown and the units, then pick the model; the answer appears in Worked Solution 3.

4. 抗混疊濾波器為何必須在取樣前而非數位後處理？Why must anti-aliasing precede sampling?

Why must the anti-aliasing filter come before sampling rather than as digital post-processing?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 4。
   Hint: begin with the known quantities, unknowns and units, and only then select a model; Worked Solution 4 gives the answer.

5. STFT 窗長加倍，Δt 與 Δf 如何變？How do resolutions change when window doubles?

If the STFT window length doubles, how do Δt and Δf change?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 5。
   Hint: set down the knowns, unknowns and units first, then decide on the model; the answer is in Worked Solution 5.

6. α 爆發幅值五倍，功率變多少倍？Amplitude up fivefold means power up how much?

If the alpha-burst amplitude increases fivefold, by what factor does the power change?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 6。
   Hint: note the known quantities, the unknown and the units before choosing a model; see Worked Solution 6 at the end.

7. Welch 分段越多越好嗎？Is more Welch segments always better?

Are more Welch segments always better?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 7。
   Hint: first record the knowns, unknowns and units, then decide which model applies; the answer is in Worked Solution 7.

8. H(s) 極點全在左半平面為何保證穩定？Why do left-half-plane poles guarantee stability?

Why do poles of H(s) all lying in the left half-plane guarantee stability?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 8。
   Hint: write down the known quantities, unknown quantities and units, then choose the model; Worked Solution 8 contains the answer.

9. 主導極點如何決定階躍響應尾段？How does the dominant pole set the step tail?

How does the dominant pole determine the tail of the step response?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 9。
   Hint: list what is known, what is to be found and the units before selecting a model; the answer is in Worked Solution 9.

10. 混疊演示如何連回臨床安全？How does aliasing demo link to clinical safety?
   How does the aliasing demonstration connect back to clinical safety?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 10。
   Hint: start from the knowns, unknowns and units, then decide on the model; see Worked Solution 10 at the end for the answer.

## 圖解總覽 Diagrams

### 流程圖 Flowchart

```mermaid
flowchart TD
    A[讀題定參數] --> B[手算推導]
    B --> C[程式驗證]
    C --> D[繪圖判讀]
    D --> E[撰寫報告]
    E --> F[驗證與修正]
    F --> B
```

### 時序圖 Sequence

```mermaid
sequenceDiagram
    participant A as 學生
    participant B as FFT 程式
    participant C as 評分規準
    A->>B: 輸入與條件
    B->>C: 傳遞中間結果
    C-->>B: 回傳量測值
    B-->>A: 報告與判讀
```

### 狀態圖 State

```mermaid
stateDiagram-v2
    [*] --> 未開始
    未開始 --> 計算中
    計算中 --> 核對結果
    核對結果 --> 提交完成
    提交完成 --> [*]
    核對結果 --> 計算中: 未達標重做
```

### 甘特圖 Gantt

```mermaid
gantt
    title 學習與實作排程
    dateFormat YYYY-MM-DD
    section 基礎
    P1至P4問題集 :a1, 2026-01-05, 3d
    EEG數據生成 :a2, after a1, 3d
    section 深化
    頻譜分析 :a3, after a2, 4d
    報告撰寫 :a4, after a3, 2d
```

### 比重圖 Pie

```mermaid
pie title 投入比重
    "問題集" : 50
    "EEG報告" : 40
    "創意挑戰" : 5
    "格式規範" : 5
```

## Deep Dive 專題深挖

### Deep Dive 1：八點 DFT 手算

逐 k 代入定義，利用單位根對稱化簡；X[0] 為總和 36，X[4] 為交錯和 −4，其餘成共軛對。

Substitute each k into the definition and simplify using root-of-unity symmetry; X[0] is the sum 36, X[4] is the alternating sum -4, and the rest form conjugate pairs.

Substitute into the definition and use root-of-unity symmetry; X[0]=36 and X[4]=-4.

$$X[k]=\sum_{n=0}^{7}x[n]e^{-j2\pi kn/8}$$

變量定義與數字例 Variables and numeric example：X[1]≈−4+9.66j，幅值約 10.45；X[2]=−4+4j，幅值 5.66；fs=1000 時 X[2] 為 250 Hz。

Variables and numeric example: X[1]≈-4+9.66j with magnitude about 10.45; X[2]=-4+4j with magnitude 5.66; at fs=1000, X[2] corresponds to 250 Hz.

真實案例 Real case：振動監測以 DFT 峰值判讀機械故障頻率，原理相同。

Real case: vibration monitoring uses DFT peaks to identify mechanical fault frequencies, by exactly the same principle.

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: ignoring unit conversion and scope of applicability, and treating an empirical constant as a universal law; the correct approach is to do a dimensional check first, substitute numbers second, and finally verify with a limiting case whether the direction is reasonable.
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 2：混疊摺疊公式

超過奈奎斯特的頻率以 fs 為鏡摺回，表觀頻率等於與最近 fs 倍數的距離。

Frequencies above Nyquist fold back with fs as the mirror, and the apparent frequency equals the distance to the nearest multiple of fs.

Frequencies above Nyquist fold back about multiples of fs.

$$f_{alias}=|f-m f_s|,\quad m=\mathrm{round}(f/f_s)$$

變量定義與數字例 Variables and numeric example：f=60、fs=100，m=1，表觀 40 Hz，恰落在肌電頻帶易誤判。

Variables and numeric example: with f=60 and fs=100, m=1 and the apparent frequency is 40 Hz, which falls right in the electromyography band and is easily misjudged.

真實案例 Real case：多普勒超聲脈衝重複頻率不足時血流方向顯示反轉，即混疊。

Real case: when the pulse repetition frequency in Doppler ultrasound is insufficient, the displayed blood-flow direction reverses; that is aliasing.

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: neglecting unit conversion and the range of validity, or treating an empirical constant as universally true; instead check dimensions first, insert the numbers next, and use a limiting case last to confirm the sign and direction make sense.
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 3：STFT 解析度

窗長決定頻率解析，跳距決定時間取樣；兩者由同一窗長參數反向控制。

Window length determines frequency resolution and hop size determines time sampling; the two are controlled in opposite directions by the same window-length parameter.

Window length sets frequency resolution; hop sets time sampling.

$$\Delta f=\frac{f_s}{N},\quad \Delta t_{hop}=\frac{N-N_{overlap}}{f_s}$$

變量定義與數字例 Variables and numeric example：N=256、fs=250：Δf≈0.98 Hz，窗長約 1.02 秒，跳距 64 點即 0.256 秒；60 秒約 231 幀。

Variables and numeric example: with N=256 and fs=250, Δf≈0.98 Hz, the window length is about 1.02 seconds, the hop is 64 points or 0.256 seconds, and 60 seconds give about 231 frames.

真實案例 Real case：癲癇監測以約 1 秒窗平衡定位與頻帶分辨。

Real case: seizure monitoring uses a window of about 1 second to balance localisation against frequency-band discrimination.

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: overlooking unit conversion and applicability limits while treating empirical constants as universal laws; the remedy is a dimensional check, then numerical substitution, then a limiting-case check of whether the direction is plausible.
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 4：ERS 量化

事件期 α 功率相對基線的百分比上升即 ERS；幅值比平方才是功率比，報告須分清。

The percentage rise in alpha power during the event relative to baseline is the ERS; the square of the amplitude ratio is the power ratio, and a report must distinguish the two clearly.

ERS is percent alpha-power increase over baseline; power scales with amplitude squared.

$$ERS=\frac{P_{event}-P_{base}}{P_{base}}\times100\%$$

變量定義與數字例 Variables and numeric example：幅值由 0.5 升至 2.5 為五倍，功率二十五倍，ERS 約 2400%（未計噪聲）。

Variables and numeric example: amplitude rising from 0.5 to 2.5 is a fivefold increase, power increases twenty-five-fold, and the ERS is about 2400% (ignoring noise).

真實案例 Real case：閉眼 α 增強是臨床 EEG 基本判讀，量化後可追蹤麻醉深度。

Real case: alpha enhancement on eye closure is a basic clinical EEG reading, and once quantified it can be used to track depth of anaesthesia.

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: ignoring units and scope, and mistaking an empirical constant for a universal law; check dimensions first, substitute values second, and finally test the direction with a limiting case.
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 5：拉普拉斯與階躍響應

部分分式展開得脈衝響應為兩指數差；階躍響應趨近直流增益 1，主導極點 −0.25 決定尾段。

Partial-fraction expansion gives the impulse response as the difference of two exponentials; the step response approaches the DC gain of 1, and the dominant pole at -0.25 determines the tail.

Partial fractions give impulse response as difference of exponentials.

$$H(s)=\frac{1}{(2s+1)(4s+1)},\quad h(t)=\frac{1}{2}e^{-t/4}-\frac{1}{2}e^{-t/2}$$

變量定義與數字例 Variables and numeric example：τ 主導 4 小時，t=12 小時（3τ）階躍約達穩態 90% 以上（精算約 92%）。

Variables and numeric example: the dominant τ is 4 hours, and at t=12 hours (3τ) the step has reached over 90% of steady state (about 92% by exact calculation).

真實案例 Real case：口服藥吸收加消除的雙指數模型即此結構，峰時由兩 τ 決定。

Real case: the two-exponential model of oral drug absorption plus elimination has exactly this structure, with the peak time determined by the two τ values.

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。

Common pitfall: failing to convert units or respect applicability, and treating an empirical constant as a universal law; do the dimensional check first, the arithmetic second, and a limiting-case direction check last.
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

## 詳解 Worked Solutions

### 詳解 1：DFT 總和

- k=0 時指數全為 1，X[0]=1+2+…+8=36。
  When k=0 every exponential equals 1, so X[0]=1+2+…+8=36.
- 代表直流分量乘 N，平均值 4.5。
  It represents the DC component multiplied by N, with a mean value of 4.5.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: report a number together with its units and assumptions; a number on its own has no engineering meaning.

### 詳解 2：共軛對稱

- 實訊號 X[N−k]=conj(X[k])。
  For a real signal, X[N-k]=conj(X[k]).
- 只算 k=0..4，其餘鏡像，FFT 實作亦利用此點。
  Only k=0..4 need be computed and the rest follow by mirroring; FFT implementations exploit this too.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: a value must be reported with units and assumptions attached, because an isolated number carries no engineering meaning.

### 詳解 3：混疊計算

- 奈奎斯特 50 Hz，60 Hz 超出 10 Hz。
  The Nyquist frequency is 50 Hz, and 60 Hz exceeds it by 10 Hz.
- 摺回 50−10=40 Hz。
  It folds back to 50-10=40 Hz.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: present each figure alongside its units and assumptions; a bare number means nothing in engineering terms.

### 詳解 4：抗混疊位置

- 混疊在取樣瞬間發生，之後真假頻率不可分。
  Aliasing happens at the instant of sampling, after which true and false frequencies cannot be separated.
- 類比低通必須在 ADC 之前，數位濾波救不回。
  The analogue low-pass filter must sit before the ADC; digital filtering cannot rescue the signal afterwards.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: numbers should be reported together with units and assumptions, since a lone number has no engineering significance.

### 詳解 5：窗長加倍

- Δf 減半（解析變好），窗時間長度加倍（定位變差）。
  Δf halves (resolution improves) while the window duration doubles (localisation worsens).
- 乘積約不變，屬 Gabor 不確定性。
  Their product stays roughly constant, which is Gabor uncertainty.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: always state a number with its units and assumptions; by itself it has no engineering meaning.

### 詳解 6：功率倍數

- 功率正比幅值平方，五倍幅值為二十五倍功率。
  Power is proportional to amplitude squared, so fivefold amplitude means twenty-five-fold power.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: report figures with units and assumptions included, because a standalone number is engineering-meaningless.

### 詳解 7：Welch 段數

- 段多變異小但每段短、頻率解析差。
  More segments mean smaller variance, but each segment is shorter and frequency resolution is poorer.
- 按目標頻帶寬度選段長，α 帶需 Δf 明顯小於 5 Hz。
  Choose the segment length according to the target band width; the alpha band needs Δf clearly smaller than 5 Hz.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: a number reported without units and assumptions has no engineering meaning, so always report them together.

### 詳解 8：極點穩定

- 每極點對應指數項 exp(pt)，Re(p)<0 才衰減。
  Each pole corresponds to an exponential term exp(pt), which decays only if Re(p)<0.
- 本題極點 −0.5、−0.25，穩定。
  In this problem the poles are -0.5 and -0.25, so the system is stable.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: accompany every number with its units and assumptions; an isolated figure carries no engineering meaning.

### 詳解 9：主導極點

- 最慢衰減項（τ=4 h）在尾段佔主導。
  The slowest-decaying term (τ=4 h) dominates in the tail.
- 3τ=12 h 後該項剩約 5%。
  After 3τ=12 h, about 5% of that term remains.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: state numbers together with units and assumptions, since a number alone means nothing in engineering.

### 詳解 10：臨床連結

- 手術燈頻閃可令旋轉器械看似靜止，屬時間混疊。
  Strobing surgical lights can make rotating instruments appear stationary; this is temporal aliasing.
- 監測器取樣不足可把偽影誤報為心律，設計須留裕度。
  Insufficient sampling in a monitor can misreport an artefact as a cardiac rhythm, so the design must leave a margin.
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。
  Conclusion: report each number with its units and assumptions attached; on its own, a number has no engineering meaning.

## 總結與自我檢查 Summary and Self-Check

交付核心是可重現：手算、程式、圖與判讀互相印證，參數選擇有數字理由。

The core of the deliverable is reproducibility: hand calculation, code, plots and interpretation corroborate one another, and parameter choices have numerical justifications.
Reproducibility is the core: hand calculation, code, plots and interpretation must agree.

- [ ] 能用中文與英文各用兩句話說明本週核心機制。
  I can explain this week's core mechanism in two sentences each in Chinese and in English.
- [ ] 能獨立完成文末十題並解釋每一步的單位。
  I can complete the ten questions at the end independently and explain the units at every step.
- [ ] 能指出至少一個模型失效的條件與替代方法。
  I can point out at least one condition under which a model fails, and an alternative method.
- [ ] 能把結果連回臨床或工程決策，而不只停留在公式。
  I can connect the results back to a clinical or engineering decision rather than stopping at the formulae.

## 延伸討論 Extended Discussion

延伸一：頻率解析與零填充。補零只加密頻譜取樣點、令圖更平滑，不增加真解析度；真解析由記錄長度決定。報告若宣稱分辨 0.1 Hz 而記錄只有 2 秒，屬概念錯誤，評分會扣判讀分。Zero padding interpolates; record length resolves.

Extension 1: frequency resolution and zero padding. Padding with zeros only densifies the spectral sampling points and makes the plot smoother; it does not increase true resolution, which is determined by the record length. A report claiming to resolve 0.1 Hz from a record of only 2 seconds contains a conceptual error and will lose interpretation marks.

延伸二：窗函數洩漏。矩形窗旁瓣高，強 α 峰能量洩漏至鄰近頻帶；Hann 窗壓低洩漏但主瓣變寬。EEG 報告選窗要同時報告主瓣寬與旁瓣，否則頻帶功率比較不公平。Window choice trades leakage against main-lobe width.

Extension 2: window-function leakage. A rectangular window has high sidelobes, so energy from a strong alpha peak leaks into neighbouring bands; a Hann window suppresses leakage but widens the main lobe. An EEG report choosing a window must report both main-lobe width and sidelobes, otherwise comparisons of band power are unfair.

延伸三：粉紅噪聲背景。EEG 背景功率隨頻率約 1/f 下降，α 峰要相對背景判讀而非絕對值；對數座標 PSD 圖令 1/f 呈直線，峰值突出，這是臨床與研究圖的慣例。Plot PSD on log scale to see peaks over 1/f background.

Extension 3: the pink-noise background. EEG background power falls roughly as 1/f with frequency, so an alpha peak must be judged relative to the background rather than by its absolute value; a PSD plot on logarithmic axes makes 1/f a straight line and the peak stand out, which is the convention in clinical and research figures.

延伸四：相位資訊。幅值譜丟棄相位，但事件時序與波形形態藏在相位；只報功率不報時序的 EEG 分析不完整，STFT 正是補回時間維度。Phase carries timing that magnitude spectra discard.

Extension 4: phase information. The magnitude spectrum discards phase, yet event timing and waveform morphology are hidden in the phase; an EEG analysis that reports only power and not timing is incomplete, and the STFT exists precisely to restore the time dimension.

延伸五：可重現交付。固定種子、requirements 與檔名規格看似行政，實為科學要求：評分者重跑程式應得同一數字。醫療軟體驗證同理，版本與參數記錄是安全文件的一部分。Reproducibility is a safety requirement, not paperwork.

Extension 5: reproducible deliverables. A fixed seed, requirements file and file-name specification look administrative but are in fact scientific requirements: a marker re-running the code should obtain the same numbers. The same holds for medical-software validation, where records of versions and parameters are part of the safety documentation.

## 學習方法與錯誤訂正 Study Method and Error Correction

有效學習不是重讀，而是提取練習：合上文件，用中文寫出機制鏈，再用英文寫出關鍵術語與單位，最後默寫一條方程並代入一組數字。若三步有一步卡住，卡住的位置就是要回看的小節，而不是整章重讀。錯題訂正要分類記錄：概念錯誤指模型選錯，計算錯誤指算術或單位，判讀錯誤指數字正確但結論方向相反。三類錯誤的補救完全不同，混在一起只會令複習低效。

Effective learning is not re-reading but retrieval practice: close the document, write out the mechanism chain in Chinese, then write the key terms and units in English, and finally reproduce an equation from memory and substitute a set of numbers. If one of the three steps stalls, the place where it stalls is the subsection to revisit, rather than re-reading the whole chapter. Errors should be recorded by category: a conceptual error means the wrong model was chosen, a computational error means arithmetic or units went wrong, and an interpretive error means the number was correct but the conclusion pointed the wrong way. The remedies for the three classes are completely different, and mixing them together only makes revision inefficient.
Retrieval practice beats re-reading: close the file, write the mechanism chain in Chinese, the key terms and units in English, then reproduce one equation with numbers. Classify every error as conceptual, computational or interpretive, because each class needs a different remedy.

間隔複習安排 Spaced review：一日後重做深度問題中答錯的題，一週後只看圖解與方程回憶全章，一個月後把本週方法用到一個新情境（例如換一個器官、換一組參數）。能遷移到新情境，才算真正掌握；只能重現原題答案，多半只是記住數字。考試與臨床工作遇到的永遠是新情境，因此遷移練習的價值高於刷同類題。

Spaced review: after one day, redo the deep questions answered incorrectly; after one week, recall the whole chapter from only the diagrams and equations; after one month, apply this week's method to a new scenario (for example a different organ or a different set of parameters). Being able to transfer to a new scenario is real mastery; merely reproducing the original answers usually means only the numbers were memorised. Examinations and clinical work always present new scenarios, so transfer practice is worth more than drilling similar questions.
Review after one day, one week and one month, and at the month mark apply the method to a new scenario. Transfer to new situations, not reproduction of old answers, is the evidence of mastery.

數字敏感度練習 Numerical sensitivity：每條方程至少做一次「參數加倍」思想實驗，預測輸出方向與倍數，再用程式或手算驗證。工程師的直覺就是這種敏感度地圖：知道哪個參數主導結果、哪個參數幾乎不影響，設計時才知把測量精度與成本花在哪裡。報告中附敏感度一句話，往往比多一位小數更有價值。

Numerical sensitivity practice: for every equation, perform at least one 'double the parameter' thought experiment, predict the direction and factor of the output change, and then verify it by code or hand calculation. An engineer's intuition is exactly this sensitivity map: knowing which parameter dominates the result and which barely matters tells you where to spend measurement precision and cost in design. One sentence on sensitivity in a report is often worth more than an extra decimal place.
For each equation, double one parameter mentally, predict the output change, then verify. Knowing which parameter dominates tells you where to spend measurement precision and cost.

與同儕討論的方法 Peer discussion：向同伴用三分鐘講解本週最難的一題，對方只准問「為何」與「單位是甚麼」。講解時卡住的地方，就是自己以為懂但其實未懂的地方；能答出兩個追問，理解深度通常已達考試要求。這種費曼式講解對雙語學習尤其有效，因為換語言重述會暴露術語與概念的混淆。

Peer discussion method: explain this week's hardest question to a partner in three minutes, while the partner may ask only 'why' and 'what are the units'. Where the explanation stalls is where you thought you understood but actually did not; being able to answer two follow-up questions usually means the depth of understanding already meets examination requirements. This Feynman-style explanation is especially effective for bilingual learning, because restating in another language exposes confusion between terms and concepts.
Teach the hardest problem to a peer in three minutes while they ask only why and what units. Where you stall is where understanding is shallow; bilingual restatement exposes term-concept confusion.

## References 參考文獻

1. Fourier, J. (1822). Théorie analytique de la chaleur. Firmin Didot.
2. Nyquist, H. (1928). Certain topics in telegraph transmission theory. Transactions of the AIEE, 47(2), 617-644.
3. Shannon, C. E. (1949). Communication in the presence of noise. Proceedings of the IRE, 37(1), 10-21.
4. Gabor, D. (1946). Theory of communication. Journal of the IEE, 93(26), 429-457.
5. Welch, P. D. (1967). The use of fast Fourier transform for the estimation of power spectra. IEEE Transactions on Audio and Electroacoustics, 15(2), 70-73.
6. Oppenheim, A. V., & Schafer, R. W. (2010). Discrete-Time Signal Processing (3rd ed.). Pearson.

