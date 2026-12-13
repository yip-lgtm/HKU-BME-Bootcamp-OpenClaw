# Week 8 Deliverables — Fourier Transform & Spectrum Analysis (BMED2500)

> 週次與用途 Week and purpose：第 8 週 BMED2500 交付作業 Week 8 deliverables：FFT 問題集 50 分、EEG 頻譜報告 40 分、混疊創意挑戰加分 5 分；週日 23:59 HKT 截止，PDF 加 .ipynb/.py。

## 導讀 Introduction

本週交付把傅里葉分析由公式變成可評分的工程產出：手算八點 DFT 並以程式驗證、判讀取樣與混疊、設計 STFT 參數、分析拉普拉斯傳遞函數，再完成 EEG α 波事件的頻譜報告與混疊視覺挑戰。每題都要求數字、圖與臨床判讀三者齊全，缺一扣分。

This week turns Fourier analysis into assessable engineering output: hand-computed DFT verified in code, sampling and aliasing analysis, STFT design, Laplace transfer functions, an EEG alpha-event spectral report and an aliasing visualisation challenge. Numbers, plots and clinical interpretation are all required.

本文件以中英對照方式重寫，保留原文的主題、週次與檔案用途，並修正明顯的數值或概念錯誤。閱讀時先看心智模型建立全圖，再用深度問題檢查理解，最後以詳解逐題核對計算與推理。
This bilingual rewrite preserves the original topic, week and file purpose while correcting clear numerical or conceptual errors. Read the mental models first for the whole picture, test yourself with the deep questions, then check every calculation against the worked solutions.

## 檔案用途與核心內容 File Purpose and Core Content

### Deliverable 1 FFT 分析問題集（50 分）

- P1（15 分）：x[n]=[1,2,3,4,5,6,7,8] 八點 DFT 手算、np.fft.fft 驗證、幅值相位圖、fs=1000 Hz 時 X[2] 對應 250 Hz、逆 DFT 還原。
- P2（15 分）：呼吸 0.25 Hz、心率 1.2 Hz、肌肉偽影 60 Hz；最低取樣率 120 Hz 以上；fs=100 Hz 時 60 Hz 混疊至 40 Hz；設計抗混疊低通；解釋實務取樣率取 2–5 倍奈奎斯特的原因。
- P3（10 分）：EEG 癲癇事件 30–35 秒、fs=250 Hz、nperseg=256、noverlap=192，計時間與頻率解析度及幀數，判讀定位與分辨能力。
- P4（10 分）：H(s)=1/((2s+1)(4s+1)) 極點零點、穩定性、脈衝與階躍響應、主導時間常數。
- 評分規準：P1 計算 6、程式 4、圖 3、判讀 2；其餘按原文 rubric 逐項給分。

### Deliverable 2 EEG 頻譜分析報告（40 分）

- 數據：20 秒、fs=250 Hz、粉紅噪聲背景、10 Hz α 幅值 0.5、8–12 秒 α 爆發幅值 2.5、5 秒 30 Hz 肌肉偽影 0.5 秒。
- 前處理濾波 5 分、FFT 與 Welch PSD 10 分、STFT 與 α 功率 ERS 量化 10 分、臨床判讀與限制 10 分、程式品質 5 分。

### Deliverable 3 混疊藝術挑戰（加分 5 分）

- 以旋轉輻條或條紋圖案演示低取樣率下凍結或反轉，附滑桿或動畫，並連回手術頻閃、監測器閃爍等臨床情境。

### 提交規格 Submission

- 檔名 [StudentID]_W08_[DeliverableName].[ext]；附 requirements.txt；隨機種子固定確保可重現。

## Python 實作 Python Implementation

範例程式完成 P1 驗證與 EEG Welch PSD 骨架，學生須自行補齊判讀與圖註。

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
- 機制 Mechanism：訊號分解為不同頻率正弦的疊加，係數即頻譜
- BME 應用 Application：EEG 頻帶功率、ECG 諧波與影像頻域濾波
- 具體數字 Concrete number：α 帶 8–13 Hz，β 帶 13–30 Hz
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 2：取樣與混疊 Sampling and aliasing

- 學者與年份 Scholar and year：Nyquist 1928 與 Shannon 1949 建立取樣定理。
- 機制 Mechanism：取樣率不足時高頻摺疊為假低頻且不可逆
- BME 應用 Application：醫療儀器取樣率與抗混疊濾波設計
- 具體數字 Concrete number：60 Hz 偽影在 fs=100 Hz 混疊至 40 Hz
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 3：時頻不確定性 Time-frequency tradeoff

- 學者與年份 Scholar and year：Gabor 1946 提出時頻原子與不確定原理。
- 機制 Mechanism：窗越長頻率解析越好、時間解析越差，乘積有下限
- BME 應用 Application：癲癇定位與心音分析的窗長選擇
- 具體數字 Concrete number：256 點窗在 250 Hz 下 Δf 約 0.98 Hz
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 4：Welch 平均降變異 Welch averaging

- 學者與年份 Scholar and year：Welch 1967。
- 機制 Mechanism：分段加窗平均週期圖，以解析度換估計穩定
- BME 應用 Application：EEG 與心率變異的 PSD 估計
- 具體數字 Concrete number：分段平均令變異約按段數下降
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 5：極點決定動態 Poles set dynamics

- 學者與年份 Scholar and year：Laplace 1812 變換理論，Heaviside 1893 工程化運算微積分。
- 機制 Mechanism：傳遞函數極點位置給時間常數與穩定性
- BME 應用 Application：藥物吸收與生理系統階躍響應預測
- 具體數字 Concrete number：極點 −0.25 與 −0.5 對應 τ=4 與 2 小時
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：全長 FFT 對 STFT

- 甲 方最強論點 Strongest case for side A：全長 FFT 頻率解析最佳、計算簡單
- 乙 方最強論點 Strongest case for side B：非平穩 EEG 事件被全長平均稀釋，STFT 才能定位
- 綜合判斷 Synthesis：事件分析用 STFT，穩態頻譜用 Welch，報告註明選擇理由
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 2：高取樣率對成本功耗

- 甲 方最強論點 Strongest case for side A：高 fs 遠離混疊、保留波形細節
- 乙 方最強論點 Strongest case for side B：高 fs 增加儲存、功耗與無線傳輸負擔
- 綜合判斷 Synthesis：按訊號頻寬加 2–5 倍裕度，而非盲目拉高
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 3：手算 DFT 對直接呼叫 FFT

- 甲 方最強論點 Strongest case for side A：手算建立定義與對稱性直覺
- 乙 方最強論點 Strongest case for side B：實務必用 FFT，手算八點以外不切實際
- 綜合判斷 Synthesis：手算小例子驗證程式，之後信任但抽查 Parseval 等恆等式
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

## 10 個深度問題 Ten Deep Questions

1. 八點 DFT 的 X[0] 為何等於樣本總和？Why does X[0] equal the sample sum?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 1。

2. 實訊號 DFT 的共軛對稱如何省一半計算？How does conjugate symmetry halve computation?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 2。

3. fs=100 Hz 時 60 Hz 混疊至多少？Where does 60 Hz alias at fs=100 Hz?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 3。

4. 抗混疊濾波器為何必須在取樣前而非數位後處理？Why must anti-aliasing precede sampling?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 4。

5. STFT 窗長加倍，Δt 與 Δf 如何變？How do resolutions change when window doubles?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 5。

6. α 爆發幅值五倍，功率變多少倍？Amplitude up fivefold means power up how much?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 6。

7. Welch 分段越多越好嗎？Is more Welch segments always better?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 7。

8. H(s) 極點全在左半平面為何保證穩定？Why do left-half-plane poles guarantee stability?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 8。

9. 主導極點如何決定階躍響應尾段？How does the dominant pole set the step tail?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 9。

10. 混疊演示如何連回臨床安全？How does aliasing demo link to clinical safety?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 10。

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

Substitute into the definition and use root-of-unity symmetry; X[0]=36 and X[4]=-4.

$$X[k]=\sum_{n=0}^{7}x[n]e^{-j2\pi kn/8}$$

變量定義與數字例 Variables and numeric example：X[1]≈−4+9.66j，幅值約 10.45；X[2]=−4+4j，幅值 5.66；fs=1000 時 X[2] 為 250 Hz。

真實案例 Real case：振動監測以 DFT 峰值判讀機械故障頻率，原理相同。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 2：混疊摺疊公式

超過奈奎斯特的頻率以 fs 為鏡摺回，表觀頻率等於與最近 fs 倍數的距離。

Frequencies above Nyquist fold back about multiples of fs.

$$f_{alias}=|f-m f_s|,\quad m=\mathrm{round}(f/f_s)$$

變量定義與數字例 Variables and numeric example：f=60、fs=100，m=1，表觀 40 Hz，恰落在肌電頻帶易誤判。

真實案例 Real case：多普勒超聲脈衝重複頻率不足時血流方向顯示反轉，即混疊。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 3：STFT 解析度

窗長決定頻率解析，跳距決定時間取樣；兩者由同一窗長參數反向控制。

Window length sets frequency resolution; hop sets time sampling.

$$\Delta f=\frac{f_s}{N},\quad \Delta t_{hop}=\frac{N-N_{overlap}}{f_s}$$

變量定義與數字例 Variables and numeric example：N=256、fs=250：Δf≈0.98 Hz，窗長約 1.02 秒，跳距 64 點即 0.256 秒；60 秒約 231 幀。

真實案例 Real case：癲癇監測以約 1 秒窗平衡定位與頻帶分辨。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 4：ERS 量化

事件期 α 功率相對基線的百分比上升即 ERS；幅值比平方才是功率比，報告須分清。

ERS is percent alpha-power increase over baseline; power scales with amplitude squared.

$$ERS=\frac{P_{event}-P_{base}}{P_{base}}\times100\%$$

變量定義與數字例 Variables and numeric example：幅值由 0.5 升至 2.5 為五倍，功率二十五倍，ERS 約 2400%（未計噪聲）。

真實案例 Real case：閉眼 α 增強是臨床 EEG 基本判讀，量化後可追蹤麻醉深度。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 5：拉普拉斯與階躍響應

部分分式展開得脈衝響應為兩指數差；階躍響應趨近直流增益 1，主導極點 −0.25 決定尾段。

Partial fractions give impulse response as difference of exponentials.

$$H(s)=\frac{1}{(2s+1)(4s+1)},\quad h(t)=\frac{1}{2}e^{-t/4}-\frac{1}{2}e^{-t/2}$$

變量定義與數字例 Variables and numeric example：τ 主導 4 小時，t=12 小時（3τ）階躍約達穩態 90% 以上（精算約 92%）。

真實案例 Real case：口服藥吸收加消除的雙指數模型即此結構，峰時由兩 τ 決定。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

## 詳解 Worked Solutions

### 詳解 1：DFT 總和

- k=0 時指數全為 1，X[0]=1+2+…+8=36。
- 代表直流分量乘 N，平均值 4.5。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 2：共軛對稱

- 實訊號 X[N−k]=conj(X[k])。
- 只算 k=0..4，其餘鏡像，FFT 實作亦利用此點。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 3：混疊計算

- 奈奎斯特 50 Hz，60 Hz 超出 10 Hz。
- 摺回 50−10=40 Hz。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 4：抗混疊位置

- 混疊在取樣瞬間發生，之後真假頻率不可分。
- 類比低通必須在 ADC 之前，數位濾波救不回。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 5：窗長加倍

- Δf 減半（解析變好），窗時間長度加倍（定位變差）。
- 乘積約不變，屬 Gabor 不確定性。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 6：功率倍數

- 功率正比幅值平方，五倍幅值為二十五倍功率。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 7：Welch 段數

- 段多變異小但每段短、頻率解析差。
- 按目標頻帶寬度選段長，α 帶需 Δf 明顯小於 5 Hz。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 8：極點穩定

- 每極點對應指數項 exp(pt)，Re(p)<0 才衰減。
- 本題極點 −0.5、−0.25，穩定。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 9：主導極點

- 最慢衰減項（τ=4 h）在尾段佔主導。
- 3τ=12 h 後該項剩約 5%。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 10：臨床連結

- 手術燈頻閃可令旋轉器械看似靜止，屬時間混疊。
- 監測器取樣不足可把偽影誤報為心律，設計須留裕度。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

## 總結與自我檢查 Summary and Self-Check

交付核心是可重現：手算、程式、圖與判讀互相印證，參數選擇有數字理由。
Reproducibility is the core: hand calculation, code, plots and interpretation must agree.

- [ ] 能用中文與英文各用兩句話說明本週核心機制。
- [ ] 能獨立完成文末十題並解釋每一步的單位。
- [ ] 能指出至少一個模型失效的條件與替代方法。
- [ ] 能把結果連回臨床或工程決策，而不只停留在公式。

## 延伸討論 Extended Discussion

延伸一：頻率解析與零填充。補零只加密頻譜取樣點、令圖更平滑，不增加真解析度；真解析由記錄長度決定。報告若宣稱分辨 0.1 Hz 而記錄只有 2 秒，屬概念錯誤，評分會扣判讀分。Zero padding interpolates; record length resolves.

延伸二：窗函數洩漏。矩形窗旁瓣高，強 α 峰能量洩漏至鄰近頻帶；Hann 窗壓低洩漏但主瓣變寬。EEG 報告選窗要同時報告主瓣寬與旁瓣，否則頻帶功率比較不公平。Window choice trades leakage against main-lobe width.

延伸三：粉紅噪聲背景。EEG 背景功率隨頻率約 1/f 下降，α 峰要相對背景判讀而非絕對值；對數座標 PSD 圖令 1/f 呈直線，峰值突出，這是臨床與研究圖的慣例。Plot PSD on log scale to see peaks over 1/f background.

延伸四：相位資訊。幅值譜丟棄相位，但事件時序與波形形態藏在相位；只報功率不報時序的 EEG 分析不完整，STFT 正是補回時間維度。Phase carries timing that magnitude spectra discard.

延伸五：可重現交付。固定種子、requirements 與檔名規格看似行政，實為科學要求：評分者重跑程式應得同一數字。醫療軟體驗證同理，版本與參數記錄是安全文件的一部分。Reproducibility is a safety requirement, not paperwork.

## 學習方法與錯誤訂正 Study Method and Error Correction

有效學習不是重讀，而是提取練習：合上文件，用中文寫出機制鏈，再用英文寫出關鍵術語與單位，最後默寫一條方程並代入一組數字。若三步有一步卡住，卡住的位置就是要回看的小節，而不是整章重讀。錯題訂正要分類記錄：概念錯誤指模型選錯，計算錯誤指算術或單位，判讀錯誤指數字正確但結論方向相反。三類錯誤的補救完全不同，混在一起只會令複習低效。
Retrieval practice beats re-reading: close the file, write the mechanism chain in Chinese, the key terms and units in English, then reproduce one equation with numbers. Classify every error as conceptual, computational or interpretive, because each class needs a different remedy.

間隔複習安排 Spaced review：一日後重做深度問題中答錯的題，一週後只看圖解與方程回憶全章，一個月後把本週方法用到一個新情境（例如換一個器官、換一組參數）。能遷移到新情境，才算真正掌握；只能重現原題答案，多半只是記住數字。考試與臨床工作遇到的永遠是新情境，因此遷移練習的價值高於刷同類題。
Review after one day, one week and one month, and at the month mark apply the method to a new scenario. Transfer to new situations, not reproduction of old answers, is the evidence of mastery.

數字敏感度練習 Numerical sensitivity：每條方程至少做一次「參數加倍」思想實驗，預測輸出方向與倍數，再用程式或手算驗證。工程師的直覺就是這種敏感度地圖：知道哪個參數主導結果、哪個參數幾乎不影響，設計時才知把測量精度與成本花在哪裡。報告中附敏感度一句話，往往比多一位小數更有價值。
For each equation, double one parameter mentally, predict the output change, then verify. Knowing which parameter dominates tells you where to spend measurement precision and cost.

與同儕討論的方法 Peer discussion：向同伴用三分鐘講解本週最難的一題，對方只准問「為何」與「單位是甚麼」。講解時卡住的地方，就是自己以為懂但其實未懂的地方；能答出兩個追問，理解深度通常已達考試要求。這種費曼式講解對雙語學習尤其有效，因為換語言重述會暴露術語與概念的混淆。
Teach the hardest problem to a peer in three minutes while they ask only why and what units. Where you stall is where understanding is shallow; bilingual restatement exposes term-concept confusion.

## References 參考文獻

1. Fourier, J. (1822). Théorie analytique de la chaleur. Firmin Didot.
2. Nyquist, H. (1928). Certain topics in telegraph transmission theory. Transactions of the AIEE, 47(2), 617-644.
3. Shannon, C. E. (1949). Communication in the presence of noise. Proceedings of the IRE, 37(1), 10-21.
4. Gabor, D. (1946). Theory of communication. Journal of the IEE, 93(26), 429-457.
5. Welch, P. D. (1967). The use of fast Fourier transform for the estimation of power spectra. IEEE Transactions on Audio and Electroacoustics, 15(2), 70-73.
6. Oppenheim, A. V., & Schafer, R. W. (2010). Discrete-Time Signal Processing (3rd ed.). Pearson.

