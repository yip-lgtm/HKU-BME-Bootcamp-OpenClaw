# Week 3 Self-Quiz — Bioenergetics, Enzymes & Metabolism

> 週次與用途 Week and purpose：第 3 週 BMED2301 自測題 Week 3 self-quiz：15 題選擇題、3 題短答，連完整詳答。

## 導讀 Introduction

生物能量學研究細胞如何把食物的化學能轉成 ATP 這種通用能量貨幣。核心不是背誦路徑圖，而是理解自由能差決定方向、酵素決定速率、膜電位梯度把氧化與磷酸化耦合起來。本週題目涵蓋 ATP 水解、糖酵解調控、三羧酸循環、電子傳遞鏈、β-氧化與 AMPK 能量感測，全部是日後理解缺血、代謝疾病與生物反應器供氧的基礎。

Bioenergetics asks how cells convert chemical energy in food into ATP, the universal energy currency. Direction is set by free-energy differences, rate by enzymes, and coupling by the proton gradient across the inner mitochondrial membrane. This quiz covers ATP hydrolysis, glycolytic control, the citric acid cycle, the electron transport chain, beta-oxidation and AMPK energy sensing.

本文件以中英對照方式重寫，保留原文的主題、週次與檔案用途，並修正明顯的數值或概念錯誤。閱讀時先看心智模型建立全圖，再用深度問題檢查理解，最後以詳解逐題核對計算與推理。
This bilingual rewrite preserves the original topic, week and file purpose while correcting clear numerical or conceptual errors. Read the mental models first for the whole picture, test yourself with the deep questions, then check every calculation against the worked solutions.

## 檔案用途與核心內容 File Purpose and Core Content

### 選擇題重點 Multiple-Choice Focus

1. ATP 水解標準自由能 ΔG°′ = −30.5 kJ/mol；細胞內因 [ATP] 遠高於 [ADP]，實際 ΔG 約 −50 至 −60 kJ/mol。答案 B。
2. 糖酵解限速與承諾步驟是 PFK-1，受 ATP 抑制、AMP 與果糖-2,6-二磷酸活化。答案 B。
3. 化學滲透假說由 Peter Mitchell 於 1961 年提出，1978 年獲諾貝爾獎。答案 B。
4. 現代 P/O 比下每葡萄糖約 30–32 ATP（NADH = 2.5、FADH2 = 1.5）。答案 B。
5. 三羧酸循環每乙醯輔酶 A 產生 3 NADH、1 FADH2、2 CO2，不產生 O2。答案 D。
6. 氰化物結合複合物 IV 的細胞色素 a3 三價鐵，阻斷電子傳給 O2。答案 B。
7. 複合物 II（琥珀酸脫氫酶）不泵質子。答案 B。
8. 對能量荷最敏感的調控酵素是 PFK-1。答案 B。
9. 果糖-2,6-二磷酸由雙功能酵素 PFK-2 合成，是 PFK-1 最強活化劑。答案 B。
10. β-氧化每循環產生 1 乙醯輔酶 A、1 FADH2、1 NADH。答案 B。
11. 三羧酸循環第一步由檸檬酸合酶催化。答案 B。
12. 受質層次磷酸化例子是糖酵解中磷酸甘油酸激酶或丙酮酸激酶一步。答案 C（依原文選項）。
13. 原文第 13 題答案 B：電子傳遞鏈質子泵建立電化學梯度驅動 ATP 合酶。
14. 解偶聯劑如 DNP 把質子帶回基質，氧化繼續但 ATP 合成下降、熱量上升。答案 B。
15. 棕色脂肪以 UCP1 介導質子漏產熱，屬非顫抖產熱。答案 B。

### 短答題 Short Answers

- 氰化物阻複合物 IV 致死快；魚藤酮阻複合物 I，電子仍可經複合物 II 部分流入， onset 較慢。
- 硬脂酸 C18:0 完全氧化淨產 120 ATP（計算見詳解）。
- AMPK 感測 AMP/ATP 與 ADP/ATP 上升，啟動分解代謝、抑制合成代謝。

評分：選擇題與短答合計 100 分。先閉卷作答，再逐題對照文末詳解，錯題要寫出錯在概念、數字還是單位。

## Python 實作 Python Implementation

用 Python 畫 ATP/ADP 比值如何改變實際 ΔG，並計算硬脂酸 ATP 產量，驗證手算。

```python
import numpy as np
import matplotlib.pyplot as plt
R, T, dG0 = 8.314e-3, 310.0, -30.5  # kJ/mol/K, K, kJ/mol
ratio = np.logspace(-2, 3, 200)      # [ADP][Pi]/[ATP] in mol/L, Pi folded in
dG = dG0 + R * T * np.log(ratio)
plt.figure(figsize=(7, 4))
plt.semilogx(ratio, dG); plt.axhline(-50, ls='--')
plt.xlabel('[ADP][Pi]/[ATP] (mol/L)'); plt.ylabel('dG (kJ/mol)')
plt.title('ATP hydrolysis free energy vs mass-action ratio')
plt.tight_layout(); plt.savefig('atp_dg.png', dpi=150)
cycles, acetyl = 18 // 2 - 1, 18 // 2
atp = acetyl * 10 + cycles * 2.5 + cycles * 1.5 - 2
print('stearate net ATP =', atp)  # 120
```

程式判讀 Code reading：先看輸入的單位與取樣間隔，再看核心公式如何逐行對應數學定義，最後看繪圖的軸標籤是否連單位一起寫明。改參數時一次只改一個，並記錄輸出如何改變，這是把程式當實驗儀器而非黑盒的基本紀律。
Read inputs and units first, map each line to the mathematics second, and check axis labels with units last. Change one parameter at a time and record how the output moves.

## 術語對照表 Glossary

| 中文 | English | 定義 Definition |
|---|---|---|
| 自由能 | free energy | 恆溫恆壓下可做有用功的能量，ΔG<0 為自發 |
| 三磷酸腺苷 | ATP | 細胞通用能量貨幣 |
| 糖酵解 | glycolysis | 葡萄糖分解為丙酮酸的胞質路徑 |
| 磷酸果糖激酶-1 | PFK-1 | 糖酵解承諾步驟調控酵素 |
| 化學滲透 | chemiosmosis | 質子梯度驅動 ATP 合成 |
| 電子傳遞鏈 | electron transport chain | 內膜上傳遞電子並泵質子的複合物 |
| 氧化磷酸化 | oxidative phosphorylation | 氧化與 ATP 合成耦合 |
| 三羧酸循環 | citric acid cycle | 乙醯輔酶 A 氧化產 NADH 的循環 |
| β-氧化 | beta-oxidation | 脂肪酸逐輪切下二碳單位 |
| 解偶聯 | uncoupling | 質子梯度耗散為熱而不產 ATP |
| 能量荷 | energy charge | ATP 佔腺苷酸池的比例指標 |
| 受質層次磷酸化 | substrate-level phosphorylation | 直接由高能中間物轉磷酸基給 ADP |

## 5 個核心心智模型 Five Core Mental Models

### 模型 1：自由能決定方向 Free energy sets direction

- 學者與年份 Scholar and year：Lipmann 1941 提出高能磷酸鍵概念，Atkinson 1968 提出能量荷。
- 機制 Mechanism：ΔG 由標準值加質量作用比決定，細胞維持高 ATP/ADP 比使水解遠離平衡
- BME 應用 Application：判讀缺血時 ATP 下降與離子泵失效、設計人工細胞能量供應
- 具體數字 Concrete number：ΔG°′=−30.5 kJ/mol，細胞內約 −52 kJ/mol
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 2：化學滲透耦合 Chemiosmotic coupling

- 學者與年份 Scholar and year：Mitchell 1961。
- 機制 Mechanism：電子傳遞泵出質子形成質子動力勢，ATP 合酶讓質子回流並合成 ATP
- BME 應用 Application：線粒體疾病、解偶聯藥物與生物感測器能量模組
- 具體數字 Concrete number：每 NADH 約泵 10 個質子，約產 2.5 ATP
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 3：承諾步驟調控 Committed-step control

- 學者與年份 Scholar and year：Krebs 1957 總結代謝調控原則。
- 機制 Mechanism：PFK-1 等承諾步驟受別構效應物調控，避免無效循環
- BME 應用 Application：癌細胞 Warburg 效應與糖尿病代謝藥物靶點
- 具體數字 Concrete number：果糖-2,6-二磷酸可把 PFK-1 活性提高逾百倍
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 4：氧化還原階梯 Redox ladder

- 學者與年份 Scholar and year：Chance 1955 以光譜追蹤呼吸鏈載體。
- 機制 Mechanism：電子由低電位 NADH 流向高電位 O2，每步釋放自由能
- BME 應用 Application：組織氧合監測與 NADH 螢光成像
- 具體數字 Concrete number：NADH 到 O2 電位差約 1.14 V，ΔG 約 −220 kJ/mol
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

### 模型 5：能量感測開關 Energy-sensing switch

- 學者與年份 Scholar and year：Hardie 2007 系統闡述 AMPK。
- 機制 Mechanism：AMP 上升活化 AMPK，開啟分解、關閉合成，恢復能量平衡
- BME 應用 Application：運動代謝、二甲雙胍作用與缺血預適應研究
- 具體數字 Concrete number：AMP 可把 AMPK 活性提高約 100 倍以上
- 判讀要點 Reading cue：先確認單位與邊界條件，再比較量級；若結果偏離預期一個數量級以上，通常是模型假設而非算術出錯。
- Check units and boundary conditions first, then compare orders of magnitude; a tenfold miss usually signals a wrong assumption, not wrong arithmetic.

## 3 個根本分歧 Three Fundamental Disagreements

### 分歧 1：ATP 產量是 38 還是 30–32

- 甲 方最強論點 Strongest case for side A：舊教科書用整數 P/O 比（NADH=3、FADH2=2）得 36–38，計算簡單
- 乙 方最強論點 Strongest case for side B：現代量測質子計量非整數且有運輸成本，得 30–32，更貼近實測
- 綜合判斷 Synthesis：考試與工程估算用 30–32，並註明穿梭系統差異
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 2：化學滲透對化學中間物假說

- 甲 方最強論點 Strongest case for side A：早期主流認為存在高能化學中間物直接傳能，符合酵素學直覺
- 乙 方最強論點 Strongest case for side B：Mitchell 1961 主張能量先存於膜梯度，後被梯度重建實驗證實
- 綜合判斷 Synthesis：梯度模型勝出，但局部質子微域仍在討論
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

### 分歧 3：Warburg 效應是缺陷還是策略

- 甲 方最強論點 Strongest case for side A：癌細胞即使有氧也發酵，看似浪費葡萄糖
- 乙 方最強論點 Strongest case for side B：快速增殖需要碳骨架與 NADPH，發酵是生長策略而非線粒體壞掉
- 綜合判斷 Synthesis：兩者並存：代謝重編程服務增殖，靶向治療須分亞型
- 實務含義 Practical implication：分歧不是要選邊站，而是要寫明適用範圍、失效條件與驗證方法，讓結論可被他人重現與挑戰。
- State the scope, failure conditions and validation method so others can reproduce and challenge the conclusion.

## 10 個深度問題 Ten Deep Questions

1. 為何細胞內 ATP 水解 ΔG 比標準值更負？代入數字驗證。Why is cellular ΔG more negative than the standard value?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 1。

2. PFK-1 為何同時受 ATP 抑制又以 ATP 為受質？How can ATP be both substrate and inhibitor of PFK-1?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 2。

3. 複合物 II 不泵質子對 FADH2 的 P/O 比有何影響？Why does FADH2 yield less ATP than NADH?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 3。

4. 氰化物與解偶聯劑都令 ATP 下降，耗氧量變化有何不同？Compare oxygen consumption under cyanide vs uncoupler.
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 4。

5. 硬脂酸每碳 ATP 為何高於葡萄糖？Why is ATP per carbon higher for stearate?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 5。

6. AMPK 如何區分短暫運動與致命缺血？How does AMPK distinguish exercise from ischemia?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 6。

7. 若 ATP 合酶被寡黴素阻斷，電子傳遞為何也停？Why does oligomycin stop electron transport too?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 7。

8. 棕色脂肪 UCP1 產熱對嬰兒與成人有何不同意義？What does UCP1 thermogenesis mean in infants vs adults?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 8。

9. 肌肉收縮時磷酸肌酸如何緩衝 ATP？How does phosphocreatine buffer ATP during contraction?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 9。

10. 設計生物反應器時供氧不足先影響哪個指標？Which indicator falls first when a bioreactor is oxygen-limited?
   - 思考提示 Hint：先寫下已知量、未知量與單位，再決定用哪個模型；答案在文末詳解 10。

## 圖解總覽 Diagrams

### 流程圖 Flowchart

```mermaid
flowchart TD
    A[攝取燃料] --> B[氧化產電子]
    B --> C[建立質子梯度]
    C --> D[合成 ATP]
    D --> E[驅動細胞功]
    E --> F[驗證與修正]
    F --> B
```

### 時序圖 Sequence

```mermaid
sequenceDiagram
    participant A as 學生
    participant B as 線粒體模型
    participant C as 評分準則
    A->>B: 輸入與條件
    B->>C: 傳遞中間結果
    C-->>B: 回傳量測值
    B-->>A: 報告與判讀
```

### 狀態圖 State

```mermaid
stateDiagram-v2
    [*] --> 未作答
    未作答 --> 作答中
    作答中 --> 核對詳解
    核對詳解 --> 訂正完成
    訂正完成 --> [*]
    核對詳解 --> 作答中: 未達標重做
```

### 甘特圖 Gantt

```mermaid
gantt
    title 學習與實作排程
    dateFormat YYYY-MM-DD
    section 基礎
    讀題與術語 :a1, 2026-01-05, 3d
    手算自由能 :a2, after a1, 3d
    section 深化
    核對路徑圖 :a3, after a2, 4d
    訂正錯題 :a4, after a3, 2d
```

### 比重圖 Pie

```mermaid
pie title 投入比重
    "概念理解" : 35
    "計算" : 30
    "路徑調控" : 20
    "臨床連結" : 15
```

## Deep Dive 專題深挖

### Deep Dive 1：ATP 自由能的質量作用修正

標準值假設各物種 1 mol/L，細胞實際濃度令反應商 Q 遠小於 1，對數項把 ΔG 拉得更負，這就是細胞「充電」的方式。

The standard value assumes 1 mol/L each; cellular concentrations make Q far below 1, pulling ΔG more negative.

$$\Delta G=\Delta G^{\circ\prime}+RT\ln\frac{[ADP][P_i]}{[ATP]}$$

變量定義與數字例 Variables and numeric example：R=8.314 J/mol/K，T=310 K，[ATP]=5 mmol/L、[ADP]=0.05 mmol/L、[Pi]=5 mmol/L，Q=5×10^-5，RT lnQ≈−25.5 kJ/mol，ΔG≈−56 kJ/mol。

真實案例 Real case：缺血心肌 ATP/ADP 比崩塌，ΔG 回升至約 −40 kJ/mol，鈉鉀泵先失效導致細胞腫脹。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 2：質子計量與 P/O 比

NADH 經複合物 I、III、IV 共泵約 10 個質子；合成並輸出 1 ATP 約需 4 個質子，故約 2.5 ATP，非整數來自旋轉催化計量。

About ten protons are pumped per NADH and roughly four are needed per ATP delivered, giving a non-integer P/O ratio.

$$P/O=\frac{H^+_{pumped}}{H^+_{per\ ATP}}=\frac{10}{4}=2.5$$

變量定義與數字例 Variables and numeric example：FADH2 只經 III、IV 泵約 6 個質子，6/4=1.5 ATP，與題目數字一致。

真實案例 Real case：線粒體病患者 P/O 下降，靜息乳酸上升，運動耐量以瓦特計明顯低於同齡人。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 3：PFK-1 別構調控

ATP 結合別構位點降低酵素對果糖-6-磷酸親和力；AMP 與果糖-2,6-二磷酸則提高親和力，形成能量狀態的比例感測。

ATP binding at the allosteric site lowers affinity for fructose-6-phosphate; AMP and fructose-2,6-bisphosphate raise it.

$$v=\frac{V_{max}[S]^n}{K_{0.5}^n+[S]^n}$$

變量定義與數字例 Variables and numeric example：Hill 係數 n 約 2–4；ATP 使 K0.5 由約 0.1 升至 1 mmol/L 量級，同一受質濃度下速率大跌。

真實案例 Real case：胰島素經 PFK-2 提高果糖-2,6-二磷酸，餐後肝臟糖酵解加速。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 4：脂肪酸氧化計量

每輪 β-氧化切下乙醯輔酶 A 並各產一 NADH 與 FADH2；乙醯輔酶 A 經三羧酸循環約產 10 ATP，活化先扣 2 ATP 當量。

Each beta-oxidation cycle yields acetyl-CoA plus one NADH and one FADH2; activation costs two ATP equivalents.

$$ATP_{net}=10\frac{n}{2}+2.5\left(\frac{n}{2}-1\right)+1.5\left(\frac{n}{2}-1\right)-2$$

變量定義與數字例 Variables and numeric example：n=18：90+20+12−2=120 ATP，每碳 6.7，高於葡萄糖約 5.0–5.3。

真實案例 Real case：長鏈脂肪酸氧化障礙患者空腹低血糖，靠葡萄糖輸注繞過缺陷。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

### Deep Dive 5：AMPK 能量感測

AMP 與 ADP 結合 γ 亞基，促進 LKB1 磷酸化並抑制去磷酸化；下游磷酸化 ACC 等靶點，關閉脂肪合成、開啟脂肪酸氧化與葡萄糖攝取。

AMP and ADP binding to the gamma subunit promotes phosphorylation by LKB1 and blocks dephosphorylation.

$$EC=\frac{[ATP]+0.5[ADP]}{[ATP]+[ADP]+[AMP]}$$

變量定義與數字例 Variables and numeric example：靜息能量荷約 0.85–0.95；跌至 0.7 以下時分解路徑全面啟動。

真實案例 Real case：二甲雙胍部分經 AMPK 相關路徑降低肝糖輸出，用於二型糖尿病。

常見錯誤 Common pitfall：忽略單位換算與適用範圍，把經驗常數當成普適定律；正確做法是先做量綱檢查，再代入數字，最後用極限情況驗證方向是否合理。
Check dimensions first, substitute numbers second, and verify the direction with a limiting case last.

## 詳解 Worked Solutions

### 詳解 1：細胞 ΔG 計算

- 代入 [ATP]=5、[ADP]=0.05、[Pi]=5 mmol/L，Q=5×10^-5 mol/L。
- RT lnQ = 2.577×(−9.90) ≈ −25.5 kJ/mol。
- ΔG ≈ −30.5−25.5 = −56 kJ/mol，與原文 −50 至 −60 一致。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 2：ATP 雙重角色

- 催化位點結合 ATP 作磷酸供體，親和力高。
- 別構位點結合 ATP 降低對果糖-6-磷酸親和力。
- 能量充足時煞車、不足時 AMP 解煞，屬回饋調控。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 3：FADH2 產量較低

- FADH2 電子經複合物 II 入鏈，跳過複合物 I 的 4 個質子。
- 泵質子約 6 對 10，P/O 約 1.5 對 2.5。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 4：氰化物對解偶聯劑

- 氰化物阻複合物 IV，耗氧量跌至近零，梯度崩塌。
- 解偶聯劑令質子漏回，耗氧量上升、產熱上升、ATP 下降。
- 臨床上前者乳酸急升，後者高熱與多汗。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 5：硬脂酸每碳產量

- 硬脂酸碳氧化態較還原，氧化釋放更多電子。
- 120/18=6.7 ATP/碳；葡萄糖 30–32/6≈5.0–5.3。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 6：AMPK 判讀

- 運動時 AMP 短暫上升，AMPK 開啟供能路徑。
- 缺血時 ATP 持續崩塌，AMPK 無法恢復平衡，走向細胞死亡。
- 區別在持續時間與氧供應，而非單一濃度。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 7：寡黴素效應

- ATP 合酶被阻，質子無法回流，梯度升至上限。
- 泵質子所需功超過氧化釋放自由能，電子傳遞停滯。
- 此即呼吸控制，證明耦合是雙向的。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 8：UCP1 意義

- 嬰兒體表面積大、不能顫抖，棕色脂肪是主要產熱來源。
- 成人棕色脂肪量少，與能量消耗及肥胖研究相關。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 9：磷酸肌酸緩衝

- 肌酸激酶把磷酸基轉給 ADP，毫秒級補充 ATP。
- 儲量約 ATP 的 3–5 倍，支撐首數秒高強度收縮。
- 31P 磁共振可無創量測其恢復速率評估線粒體功能。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

### 詳解 10：反應器供氧

- 溶氧先跌，繼而 NADH/NAD+ 上升、乳酸上升。
- 設計上以 kLa 匹配耗氧率，溶氧控制在臨界值以上。
- 結論 Conclusion：把數字連同單位與假設一起報告，單獨一個數字沒有工程意義。

## 總結與自我檢查 Summary and Self-Check

本週把能量貨幣、耦合機制與調控開關連成一條鏈：自由能給方向，梯度給耦合，PFK-1 與 AMPK 給控制。
The week links currency, coupling and control: free energy gives direction, the gradient gives coupling, PFK-1 and AMPK give control.

- [ ] 能用中文與英文各用兩句話說明本週核心機制。
- [ ] 能獨立完成文末十題並解釋每一步的單位。
- [ ] 能指出至少一個模型失效的條件與替代方法。
- [ ] 能把結果連回臨床或工程決策，而不只停留在公式。

## 延伸討論 Extended Discussion

延伸一：為何不用整數 P/O 比。舊數值把每個耦合位點當成恰好一個 ATP，忽略 ATP 合酶旋轉一圈合成三個 ATP 而質子數由 c 環亞基數決定，人類 c 環為八個亞基，每圈八個質子產三個 ATP，再加磷酸與 ADP/ATP 交換成本，計量自然非整數。理解這點後，30–32 的範圍不再是背誦，而是穿梭系統與漏質子程度的函數。The non-integer P/O ratio follows from rotary catalysis stoichiometry plus transport costs.

延伸二：缺血再灌注傷害。缺血時琥珀酸累積，再灌注首分鐘電子逆流至複合物 I 產生大量活性氧，傷害心肌。這個機制把三羧酸循環中間物、電子傳遞方向與臨床心肌梗塞治療連起來，也解釋為何再灌注本身需要藥物保護。Succinate-driven reverse electron transport links metabolism to reperfusion injury.

延伸三：代謝通量而非濃度。單看 ATP 濃度會誤判，因為細胞拚命維持濃度而通量已崩塌；同位素標記與呼吸測定量的是流速。生物醫學工程設計人工器官時，供氧與供糖要按通量匹配，濃度正常不代表供應充足。Flux, not concentration, reveals metabolic failure.

延伸四：酵素動力學的工程類比。PFK-1 的別構調控相當於帶前饋與回饋的控制器，果糖-2,6-二磷酸是激素前饋訊號，ATP 是輸出回饋。把代謝路徑看成控制系統，日後學藥物動力學與生理建模時會反覆用到同一語言。Allosteric control is feedback plus feedforward control.

延伸五：產熱與體溫調節。UCP1 把梯度能量轉成熱，是刻意的「浪費」；發燒、甲狀腺亢進與解偶聯毒物都改變產熱與 ATP 的分配比例。設計穿戴式體溫與代謝監測時，能量分配比例比單一溫度更有資訊。Thermogenesis is deliberate uncoupling under physiological control.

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

1. Mitchell, P. (1961). Coupling of phosphorylation to electron and hydrogen transfer by a chemi-osmotic type of mechanism. Nature, 191, 144-148.
2. Krebs, H. A., & Johnson, W. A. (1937). The role of citric acid in intermediate metabolism in animal tissues. Enzymologia, 4, 148-156.
3. Lipmann, F. (1941). Metabolic generation and utilization of phosphate bond energy. Advances in Enzymology, 1, 99-162.
4. Atkinson, D. E. (1968). The energy charge of the adenylate pool as a regulatory parameter. Biochemistry, 7(11), 4030-4034.
5. Hardie, D. G. (2007). AMP-activated protein kinase as a drug target. Annual Review of Pharmacology and Toxicology, 47, 185-210.
6. Nelson, D. L., & Cox, M. M. (2017). Lehninger Principles of Biochemistry (7th ed.). W. H. Freeman.

