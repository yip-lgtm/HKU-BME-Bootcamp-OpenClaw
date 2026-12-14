# Week 6: Phase 1 Integration (Code Lab) — 從分子到系統的計算整合

## Computational Integration from Molecules to Systems

本週是 Phase 1 生命科學的整合週：把前五週的化學鍵、酶動力學、細胞膜運輸、
代謝路徑與生理穩態，寫成一個可以改變參數、觀察後果的計算模型。
程式實驗包含兩個互相連接的模擬器：第一個追蹤單一細胞內的葡萄糖代謝，
由糖酵解 glycolysis 經丙酮酸 pyruvate 進入三羧酸循環 TCA cycle 與
氧化磷酸化 oxidative phosphorylation；第二個追蹤全身血漿葡萄糖，
以胰島素 insulin 與胰高血糖素 glucagon 的負反饋維持約 5 mM 的設定點。
學習目標不是背誦 30 ATP 這個數字，而是能指出每個數字來自哪個化學計量、
哪個速率定律、哪個隔室體積，以及模型省略了甚麼。

This week is the integration week for Phase 1 life sciences: the chemical bonds, enzyme kinetics, cell-membrane transport, metabolic pathways and physiological homeostasis of the first five weeks are written as a computational model in which parameters can be changed and the consequences observed. The programming lab contains two connected simulators: the first tracks glucose metabolism inside a single cell, from glycolysis through pyruvate into the tricarboxylic acid (TCA) cycle and oxidative phosphorylation; the second tracks whole-body plasma glucose, using negative feedback by insulin and glucagon to maintain a setpoint of about 5 mM. The learning goal is not to memorise the number 30 ATP, but to be able to point out which stoichiometry, which rate law and which compartment volume each number comes from, and what the model omits.

### 本週學習成果 Learning outcomes

- 能用 Michaelis-Menten 方程解釋己糖激酶 hexokinase 為何在生理血糖下接近飽和。
  Use the Michaelis-Menten equation to explain why hexokinase is close to saturation at physiological blood glucose.
- 能逐項核算一分子葡萄糖有氧與無氧代謝的 ATP、NADH、FADH2 產量。
  Account item by item for the ATP, NADH and FADH2 yields from aerobic and anaerobic metabolism of one glucose molecule.
- 能把血糖穩態寫成隔室質量守恆 ordinary differential equations, ODEs。
  Write blood-glucose homeostasis as compartmental mass-conservation ordinary differential equations (ODEs).
- 能改變胰島素敏感性 insulin sensitivity，預測餐後血糖峰值與回復時間。
  Change insulin sensitivity and predict the postprandial glucose peak and recovery time.
- 能分辨化學計量 yield、瞬態濃度 transient concentration 與穩態通量 steady flux。
  Distinguish stoichiometric yield, transient concentration and steady-state flux.
- 能檢查時間步長 dt、單位與參數範圍，判斷模擬結果是否可信。
  Check the time step dt, units and parameter ranges to judge whether simulation results are credible.

### 中英對照術語表 Terminology

| English | 中文 | 本週的精確含義 |
|---|---|---|
| glycolysis | 糖酵解 | 細胞質中把葡萄糖拆成兩分子丙酮酸，淨產 2 ATP |
| pyruvate dehydrogenase, PDH | 丙酮酸脫氫酶複合體 | 把丙酮酸轉成乙醯輔酶 A 並產 NADH |
| tricarboxylic acid cycle | 三羧酸循環 | 線粒體基質中氧化乙醯基，產 NADH、FADH2、GTP |
| oxidative phosphorylation | 氧化磷酸化 | 電子傳遞鏈建立質子梯度，ATP 合酶合成 ATP |
| lactate dehydrogenase, LDH | 乳酸脫氫酶 | 丙酮酸與乳酸互換，同時再生或消耗 NAD+ |
| insulin sensitivity | 胰島素敏感性 | 單位胰島素促進周邊組織攝取葡萄糖的效能 |
| glucose effectiveness | 葡萄糖效能 | 不依賴胰島素變化時，葡萄糖本身促進其消失的速率 |
| compartment | 隔室 | 假設濃度均勻、具有明確體積與交換通量的空間 |
| flux | 通量 | 單位時間通過某反應或膜的物質量 |
| setpoint | 設定點 | 負反饋系統試圖維持的目標濃度 |
| shuttle | 穿梭系統 | 把細胞質 NADH 的還原當量送入線粒體的路徑 |
| respiratory control | 呼吸控制 | ADP 可用性調節線粒體耗氧速率的現象 |

```mermaid
flowchart TD
  A[進食碳水化合物] --> B[血漿葡萄糖上升]
  B --> C[胰島素分泌增加]
  C --> D[GLUT4 移至肌細胞膜]
  D --> E[葡萄糖攝取增加]
  E --> F[糖酵解]
  F --> G[丙酮酸]
  G --> H{氧氣是否充足}
  H -->|充足| I[TCA 循環與氧化磷酸化]
  H -->|不足| J[乳酸生成]
  I --> K[約 30 至 32 ATP]
  J --> L[淨 2 ATP]
  K --> M[ATP 消耗與再生平衡]
  L --> M
  M --> B
```

上圖同時顯示兩個時間尺度：酶反應以秒至分鐘計，餐後血糖以十分鐘至數小時計。
把兩者放進同一模型時，必須決定哪些快變量可以取準穩態 quasi-steady state，
否則時間步長會被最快的反應綁死。

The figure above shows two time scales at once: enzyme reactions are measured in seconds to minutes, whereas postprandial blood glucose is measured in tens of minutes to several hours. When the two are put into the same model, one must decide which fast variables can be taken at quasi-steady state; otherwise the time step will be held hostage by the fastest reaction.

## 5 個核心心智模型

### 模型 1：階層級聯與介面 Hierarchical cascade — Berg 2019

機制：分子反應組成代謝路徑，路徑組成細胞，細胞經激素與血流組成器官系統。
每一層只透過介面與相鄰層交換物質或訊號，例如細胞膜、GLUT4、胰島素受體。
生物醫學工程應用：設計人工胰臟或連續血糖監測演算法時，先畫介面與通量，
再決定感測器放在血漿、間質液還是細胞內，因為位置決定延遲與校準方式。
具體數字：空腹血糖約 5 mM，血漿體積約 3 L，血漿中葡萄糖約 15 mmol，
即約 2.7 g；一餐 50 g 碳水遠大於血漿池，必須靠組織攝取與肝臟調節逐步處理。
若模型把 50 g 瞬間全放進 3 L，會得到不合理的濃度跳升，這正是隔室與吸收速率存在的理由。

Mental model 1 (hierarchical cascade and interfaces). Mechanism: molecular reactions make up metabolic pathways, pathways make up cells, and cells, through hormones and blood flow, make up organ systems. Each layer exchanges matter or signals with neighbouring layers only through interfaces, such as the cell membrane, GLUT4 and the insulin receptor. Biomedical engineering application: when designing an artificial pancreas or a continuous glucose monitoring algorithm, first draw the interfaces and fluxes, and only then decide whether the sensor sits in plasma, interstitial fluid or inside cells, because location determines delay and calibration method. Concrete numbers: fasting blood glucose is about 5 mM, plasma volume is about 3 L, and glucose in plasma is about 15 mmol, i.e. about 2.7 g; a meal of 50 g of carbohydrate is far larger than the plasma pool and must be handled gradually through tissue uptake and hepatic regulation. If a model put all 50 g instantly into 3 L, it would produce an unreasonable jump in concentration, which is exactly why compartments and absorption rates exist.

### 模型 2：負反饋穩態 Negative feedback — Bergman 1979

機制：血糖高於設定點時胰島素上升，促進肌肉與脂肪攝取並抑制肝葡萄糖輸出；
血糖偏低時胰高血糖素上升，促進肝糖分解 glycogenolysis 與糖異生 gluconeogenesis。
Bergman 1979 的 minimal model 用遠端胰島素作用 compartment 描述胰島素效應的延遲，
而不是假設胰島素一出現便立即清除血糖。生物醫學工程應用包括胰島素泵控制、
模型預測控制 model predictive control 與糖尿病模擬器驗證。
具體數字：健康成人胰島素敏感性指數常在約 5 至 12 乘 10 的負四次方
每分鐘每微單位每毫升的量級，第二型糖尿病可低至約 0.5 至 3 的同一量級，
相差數倍，因此相同餐食可產生明顯不同的峰值與回復時間。

Mental model 2 (negative-feedback homeostasis). Mechanism: when blood glucose is above the setpoint, insulin rises, promoting uptake by muscle and fat and suppressing hepatic glucose output; when blood glucose is low, glucagon rises, promoting glycogenolysis and gluconeogenesis. Bergman's 1979 minimal model uses a remote insulin-action compartment to describe the delay in insulin's effect, rather than assuming that insulin clears blood glucose immediately as soon as it appears. Biomedical engineering applications include insulin-pump control, model predictive control and validation of diabetes simulators. Concrete numbers: the insulin sensitivity index in healthy adults is often of the order of about 5 to 12 times ten to the minus fourth power per minute per microunit per millilitre, whereas in type 2 diabetes it can be as low as about 0.5 to 3 in the same order of magnitude, a difference of several-fold, so the same meal can produce markedly different peaks and recovery times.

### 模型 3：能量貨幣與化學計量 Energy currency — Hinkle 2005

機制：ATP 不是長期儲能庫，而是高周轉的能量貨幣；NADH 與 FADH2 把還原當量
送到電子傳遞鏈，質子泵送建立電化學梯度，再由 ATP 合酶回收。
Hinkle 2005 系統整理質子化學計量，支持每 NADH 約 2.5 ATP、每 FADH2 約 1.5 ATP
的現代 P/O 比，取代舊教科書整數 3 與 2。生物醫學工程應用包括估算組織工程支架的
氧需求、心肌缺血時的 ATP 缺口，以及生物反應器供氧設計。
具體數字：一分子葡萄糖完全氧化約產 30 至 32 ATP，視細胞質 NADH 使用哪種穿梭；
無氧糖酵解只淨產 2 ATP，產率比約 15 至 16 倍，但速率可以快得多。

Mental model 3 (energy currency and stoichiometry). Mechanism: ATP is not a long-term energy store but a high-turnover energy currency; NADH and FADH2 deliver reducing equivalents to the electron transport chain, proton pumping builds an electrochemical gradient, and ATP synthase then recovers it. Hinkle 2005 systematically organised proton stoichiometry, supporting the modern P/O ratios of about 2.5 ATP per NADH and about 1.5 ATP per FADH2, replacing the old textbook integers 3 and 2. Biomedical engineering applications include estimating the oxygen demand of tissue-engineering scaffolds, the ATP shortfall during myocardial ischaemia, and oxygen-supply design for bioreactors. Concrete numbers: complete oxidation of one glucose molecule yields about 30 to 32 ATP, depending on which shuttle cytosolic NADH uses; anaerobic glycolysis nets only 2 ATP, a yield ratio of about 15- to 16-fold, but its rate can be much faster.

### 模型 4：氧氣開關與氧化還原平衡 Oxygen switch — Pasteur 1861

機制：丙酮酸可經 PDH 進入線粒體，也可經 LDH 還原成乳酸並再生 NAD+，
使糖酵解在缺氧時繼續。Pasteur 1861 觀察到氧氣抑制發酵的 Pasteur effect；
現代理解還包括 NADH/NAD+ 比、線粒體容量與細胞增殖需求共同決定分流。
生物醫學工程應用包括腫瘤代謝成像、運動生理監測與缺血組織的乳酸感測。
具體數字：靜息血乳酸通常約 0.5 至 1.0 mM，劇烈運動可升至 15 至 25 mM；
乳酸與丙酮酸比值可反映細胞質氧化還原狀態，但不能單獨證明組織缺氧。

Mental model 4 (oxygen switch and redox balance). Mechanism: pyruvate can enter mitochondria via PDH, or be reduced to lactate via LDH while regenerating NAD+, allowing glycolysis to continue during oxygen shortage. Pasteur 1861 observed the Pasteur effect, in which oxygen suppresses fermentation; the modern understanding also includes the NADH/NAD+ ratio, mitochondrial capacity and the demands of cell proliferation jointly determining the split. Biomedical engineering applications include tumour metabolic imaging, exercise-physiology monitoring and lactate sensing in ischaemic tissue. Concrete numbers: resting blood lactate is usually about 0.5 to 1.0 mM and can rise to 15 to 25 mM during vigorous exercise; the lactate-to-pyruvate ratio can reflect the cytosolic redox state but cannot by itself prove tissue hypoxia.

### 模型 5：多隔室質量守恆 Multi-compartment mass balance — Guyton 2016

機制：每個隔室的濃度變化等於流入減流出再除以體積；血漿、間質液、細胞內液與
肝糖儲存不是同一個池。Guyton 2016 的生理學框架強調血流、膜運輸與激素共同決定
物質分布。生物醫學工程應用包括藥物動力學、透析清除模型與連續血糖感測器的
血漿至間質液延遲校正。具體數字：連續血糖感測器量測間質液，餐後常落後血漿
約 5 至 15 分鐘；若控制器忽略延遲而過度給胰島素，會增加低血糖風險。

Mental model 5 (multi-compartment mass balance). Mechanism: the change in concentration in each compartment equals inflow minus outflow, divided by volume; plasma, interstitial fluid, intracellular fluid and glycogen stores are not the same pool. Guyton 2016's physiological framework emphasises that blood flow, membrane transport and hormones jointly determine the distribution of substances. Biomedical engineering applications include pharmacokinetics, dialysis-clearance models and correction of the plasma-to-interstitial-fluid delay for continuous glucose sensors. Concrete numbers: a continuous glucose sensor measures interstitial fluid and after a meal often lags plasma by about 5 to 15 minutes; if a controller ignores the delay and over-delivers insulin, it increases the risk of hypoglycaemia.

```mermaid
mindmap
  root((W06 整合模型))
    分子層
      酶動力學
      ATP 化學計量
      氧化還原
    細胞層
      糖酵解
      線粒體
      GLUT4
    系統層
      胰島素
      胰高血糖素
      肝臟輸出
    工程層
      ODE 模擬
      參數敏感性
      控制器安全
```

## 3 個根本分歧

### 分歧 1：Km 是生理親和力，還是試管條件的表觀參數？

一方以 Michaelis 1913 與 Briggs 1925 的經典動力學為據，認為 Km 與 Vmax
是酶的可比較指紋，Km 越低通常表示在較低基質濃度已達半速。
另一方指出細胞內擁擠、pH、離子強度、產物抑制與多基質反應使表觀 Km 偏離
試管值；當基質遠低於 Km 時，真正決定速率的是催化效率 kcat/Km。
含義：程式可用教科書 Km 做教學與敏感性分析，但若要預測病人或細胞株的通量，
必須用該系統量測的參數，並報告不確定範圍，不能把單一 Km 當自然常數。

Fundamental disagreement 1 (whether Km is a physiological affinity or an apparent parameter under test-tube conditions). One side, drawing on the classic kinetics of Michaelis 1913 and Briggs 1925, holds that Km and Vmax are comparable fingerprints of an enzyme, with a lower Km generally indicating that half-maximal rate is already reached at a lower substrate concentration. The other side points out that intracellular crowding, pH, ionic strength, product inhibition and multi-substrate reactions make the apparent Km deviate from the test-tube value; when substrate is far below Km, what truly determines the rate is the catalytic efficiency kcat/Km. Implication: a program may use textbook Km values for teaching and sensitivity analysis, but to predict flux in a patient or a cell line one must use parameters measured in that system and report the uncertainty range; a single Km cannot be treated as a constant of nature.

### 分歧 2：胰島素阻抗主要源於受體訊號，還是線粒體與脂質中間物？

受體訊號觀點強調胰島素受體、IRS 蛋白與 PI3K-Akt 路徑的磷酸化缺陷，
使 GLUT4 囊泡不能有效移至細胞膜。線粒體與脂質觀點認為二醯甘油、神經醯胺等
脂質中間物及氧化能力不足會干擾訊號，運動改善敏感性也支持代謝容量參與其中。
含義：把阻抗壓縮成單一 insulin_sensitivity 參數適合入門模擬，卻不能區分
藥物作用點；設計治療或數位分身時，需要知道缺陷位於受體、訊號、GLUT4 還是氧化端。

Fundamental disagreement 2 (whether insulin resistance arises mainly from receptor signalling or from mitochondria and lipid intermediates). The receptor-signalling view emphasises phosphorylation defects in the insulin receptor, IRS proteins and the PI3K-Akt pathway, so that GLUT4 vesicles cannot move effectively to the cell membrane. The mitochondrial and lipid view holds that lipid intermediates such as diacylglycerol and ceramides, together with insufficient oxidative capacity, interfere with signalling, and the improvement in sensitivity with exercise also supports a role for metabolic capacity. Implication: compressing resistance into a single insulin_sensitivity parameter suits an introductory simulation but cannot distinguish sites of drug action; when designing a therapy or a digital twin, one needs to know whether the defect lies at the receptor, in signalling, in GLUT4 or at the oxidative end.

### 分歧 3：代謝模型應重化學計量，還是重動力學？

通量平衡分析 flux balance analysis 一方主張穩態下化學計量矩陣與約束已能預測
可行通量，參數需求低，適合全基因組尺度模型。動力學一方反駁它不能預測瞬態濃度、
振盪、飽和與速率限制步驟，餐後血糖與缺氧切換正需要時間導數。
含義：本週模型採混合策略，先用化學計量固定 ATP 產率，再用 ODE 描述濃度隨時間變化；
評估模型時要問它回答的是產率、峰值、回復時間還是穩定性，四者不能互相替代。

Fundamental disagreement 3 (whether metabolic models should emphasise stoichiometry or kinetics). One side, flux balance analysis, argues that at steady state the stoichiometric matrix and constraints already suffice to predict feasible fluxes, with low parameter requirements, suiting genome-scale models. The kinetic side counters that it cannot predict transient concentrations, oscillations, saturation or rate-limiting steps, whereas postprandial glucose and hypoxic switching precisely need time derivatives. Implication: this week's model adopts a hybrid strategy, first using stoichiometry to fix ATP yield and then using ODEs to describe how concentrations change over time; when evaluating a model, ask whether it answers yield, peak, recovery time or stability, as the four cannot substitute for one another.

## 10 個深度問題

1. 為何模擬 60 分鐘後 ATP 濃度不等於每分子葡萄糖的理論 ATP 產率？
   Why is the ATP concentration after simulating for 60 minutes not equal to the theoretical ATP yield per glucose molecule?
2. 氧化磷酸化程式中的 min 函數同時代表哪兩個生理上限，何時會誤導？
   Which two physiological upper limits does the min function in the oxidative-phosphorylation program represent at the same time, and when can it mislead?
3. 每分子乙醯輔酶 A 經 TCA 循環應得多少 ATP，舊值 12 錯在哪裡？
   How much ATP should each acetyl-CoA molecule yield through the TCA cycle, and where does the old value of 12 go wrong?
4. 為何健康模型吃 50 g 碳水後峰值約 8.7 mM，而胰島素阻抗者可高得多？
   Why does the healthy model peak at about 8.7 mM after eating 50 g of carbohydrate, whereas someone with insulin resistance can go much higher?
5. Bergman minimal model 為何需要遠端胰島素作用隔室，而不直接用血漿胰島素？
   Why does the Bergman minimal model need a remote insulin-action compartment rather than using plasma insulin directly?
6. 己糖激酶與葡萄糖激酶的 Km 差異如何分工，一個負責攝取、一個負責感測？
   How does the Km difference between hexokinase and glucokinase divide the labour, one responsible for uptake and one for sensing?
7. 明確歐拉法 explicit Euler 的 dt 太大時，為何快反應先失穩？
   When the dt of the explicit Euler method is too large, why do fast reactions become unstable first?
8. Warburg effect 為何放棄高 ATP 產率，改追求速率與生物合成前驅物？
   Why does the Warburg effect give up high ATP yield in favour of rate and biosynthetic precursors?
9. 加入 Na/K ATPase 消耗後，為何 ATP 應看成流量平衡而非只會累積的桶？
   After adding Na/K ATPase consumption, why should ATP be viewed as a flow balance rather than a bucket that only accumulates?
10. 如何把單一胰島素敏感性參數擴展成可分辨受體、訊號與 GLUT4 缺陷的模型？
   How can a single insulin-sensitivity parameter be extended into a model that can distinguish receptor, signalling and GLUT4 defects?

## 程式實驗總覽 Code lab map

原實驗的核心類別可整理成三層：參數 dataclass、細胞代謝 simulator、
全身血糖 homeostasis。以下片段是教學重構，保留原意但修正 TCA 產率，
並把單位寫進欄位名稱。閱讀時先追蹤資料流，再看每個方法改變哪個狀態變量。

The core classes of the original lab can be organised into three layers: a parameter dataclass, a cellular-metabolism simulator, and whole-body glucose homeostasis. The fragments below are a teaching reconstruction that preserves the original intent but corrects the TCA yield and writes units into the field names. When reading, first trace the data flow, then look at which state variable each method changes.

```mermaid
classDiagram
  class Params {
    hexokinase_km_mM
    nadh_atp
    fadh2_atp
    tca_atp_per_acetyl_coa
    oxygen_available
  }
  class CellSimulator {
    glucose_mM
    pyruvate_mM
    lactate_mM
    atp_mM
    nadh_mM
    step
  }
  class GlucoseHomeostasis {
    glucose_mM
    insulin
    glucagon
    insulin_sensitivity
    add_meal
    step
  }
  Params --> CellSimulator
  GlucoseHomeostasis --> CellSimulator
```

### 片段 A：參數與化學計量 Parameters

```python
from dataclasses import dataclass

@dataclass
class GlucoseMetabolismParams:
    hexokinase_km_mM: float = 0.1
    hexokinase_vmax_mM_per_min: float = 2.0
    nadh_atp: float = 2.5          # P/O ratio for NADH
    fadh2_atp: float = 1.5         # P/O ratio for FADH2
    tca_atp_per_acetyl_coa: float = 10.0
    oxygen_available: bool = True
    o2_consumption_mM_per_min: float = 1.0

def atp_yield_per_glucose(p, malate_aspartate=True):
    cytosolic_nadh = 2 * (p.nadh_atp if malate_aspartate else p.fadh2_atp)
    return 2 + cytosolic_nadh + 2 * p.nadh_atp + 2 * p.tca_atp_per_acetyl_coa
```

解釋：2 是糖酵解淨 ATP；兩個細胞質 NADH 經蘋果酸天冬氨酸穿梭得 5 ATP，
經甘油磷酸穿梭得 3 ATP；PDH 的兩個 NADH 得 5 ATP；兩個乙醯輔酶 A
各經 TCA 得 10 ATP。總數因此是 32 或 30，而不是把所有 NADH 無條件相加。
把穿梭選擇寫成參數，能避免把組織差異藏在常數裡。

Explanation: 2 is the net ATP from glycolysis; the two cytosolic NADH yield 5 ATP via the malate-aspartate shuttle and 3 ATP via the glycerol-phosphate shuttle; the two NADH from PDH yield 5 ATP; and each of the two acetyl-CoA yields 10 ATP through the TCA cycle. The total is therefore 32 or 30, rather than adding all NADH unconditionally. Writing the shuttle choice as a parameter avoids hiding tissue differences inside a constant.

### 片段 B：細胞代謝步進 Cell step

```python
class GlucoseMetabolismSimulator:
    def __init__(self, params):
        self.p = params
        self.glucose = 5.0
        self.pyruvate = 0.0
        self.lactate = 0.0
        self.atp = 5.0
        self.nadh = 0.0

    def hexokinase_rate(self):
        return self.p.hexokinase_vmax_mM_per_min * self.glucose / (
            self.p.hexokinase_km_mM + self.glucose)

    def step(self, dt_min, glucose_influx_mM_per_min=0.2):
        flux = min(self.glucose, self.hexokinase_rate() * dt_min)
        self.glucose += glucose_influx_mM_per_min * dt_min - flux
        self.pyruvate += 2 * flux
        self.atp += 2 * flux
        if self.p.oxygen_available:
            oxidised = min(self.pyruvate,
                           self.p.o2_consumption_mM_per_min * dt_min)
            self.pyruvate -= oxidised
            self.atp += 12.5 * oxidised
        else:
            self.lactate += self.pyruvate
            self.pyruvate = 0.0
        return self.atp, self.pyruvate, self.lactate
```

解釋：每單位葡萄糖通量產生兩單位丙酮酸與淨 2 ATP；有氧時每丙酮酸
經 PDH 與 TCA 約再得 12.5 ATP，另加細胞質 NADH 穿梭的貢獻才達總產率。
min 同時防止丙酮酸變成負數，也代表氧供應或電子傳遞鏈容量的上限。
這是簡化模型：它沒有 ADP 回饋、產物抑制、ATP 消耗與線粒體膜電位，
所以 ATP 只升不降的曲線不能解讀為真實細胞濃度。

Explanation: each unit of glucose flux produces two units of pyruvate and a net 2 ATP; under aerobic conditions each pyruvate yields about a further 12.5 ATP via PDH and the TCA cycle, and only after adding the contribution of the cytosolic NADH shuttle is the total yield reached. The min function both prevents pyruvate from becoming negative and represents an upper limit set by oxygen supply or electron-transport-chain capacity. This is a simplified model: it has no ADP feedback, product inhibition, ATP consumption or mitochondrial membrane potential, so a curve in which ATP only rises and never falls cannot be interpreted as a real cellular concentration.

### 片段 C：血糖穩態與餐食反應 Homeostasis

```python
@dataclass
class BloodGlucoseHomeostasis:
    glucose_mM: float = 5.0
    setpoint_mM: float = 5.0
    insulin: float = 60.0
    glucagon: float = 50.0
    insulin_sensitivity: float = 1.0
    meal_remaining_g: float = 0.0

    def add_meal(self, carbs_g):
        self.meal_remaining_g += carbs_g

    def step(self, dt_min):
        absorption_g = min(self.meal_remaining_g, 0.5 * dt_min)
        self.meal_remaining_g -= absorption_g
        appearance = absorption_g / 0.18 / 3.0  # g to mmol, then 3 L plasma
        error = self.glucose_mM - self.setpoint_mM
        self.insulin = max(20.0, 60.0 + 45.0 * error)
        self.glucagon = max(10.0, 50.0 - 12.0 * error)
        basal_uptake = 0.020 * self.glucose_mM
        insulin_uptake = 0.0012 * self.insulin * self.insulin_sensitivity
        hepatic_output = 0.012 * self.glucagon / 50.0
        d_glucose = appearance + hepatic_output - basal_uptake - insulin_uptake
        self.glucose_mM = max(2.0, self.glucose_mM + d_glucose * dt_min)
        return self.glucose_mM
```

解釋：appearance 把克換成毫摩爾再除以血漿體積，單位檢查是本片段最重要的部分。
胰島素隨誤差上升、胰高血糖素隨誤差下降，形成推拉式 push-pull 控制。
insulin_sensitivity 只乘在胰島素依賴攝取項，不應同時乘到腦部等基礎攝取，
否則會把全身組織錯誤地視為同等胰島素依賴。

Explanation: appearance converts grams to millimoles and then divides by plasma volume, and the unit check is the most important part of this fragment. Insulin rises with the error and glucagon falls with the error, forming push-pull control. insulin_sensitivity multiplies only the insulin-dependent uptake term and should not also multiply basal uptake by tissues such as the brain; otherwise all tissues in the body would wrongly be treated as equally insulin-dependent.

### 片段 D：敏感性掃描 Sensitivity sweep

```python
def peak_glucose(sensitivity, carbs_g=50, minutes=240, dt=0.5):
    model = BloodGlucoseHomeostasis(insulin_sensitivity=sensitivity)
    model.add_meal(carbs_g)
    values = [model.step(dt) for _ in range(int(minutes / dt))]
    return max(values), values[-1]

for s in [1.0, 0.7, 0.4, 0.25]:
    peak, final = peak_glucose(s)
    print(s, round(peak, 2), round(final, 2))
```

解釋：敏感性掃描比單次模擬更有科學價值，因為它顯示結論對參數的依賴。
報告結果時應同時給峰值、達峰時間、240 分鐘值與曲線下面積 area under curve，
只報峰值會掩蓋回復緩慢這種臨床上重要的差異。

Explanation: a sensitivity sweep has more scientific value than a single simulation because it shows how the conclusion depends on parameters. When reporting results, give the peak, the time to peak, the 240-minute value and the area under the curve together; reporting only the peak would mask clinically important differences such as slow recovery.

```mermaid
sequenceDiagram
  participant Meal as 餐食
  participant Plasma as 血漿葡萄糖
  participant Beta as 胰島貝塔細胞
  participant Muscle as 肌肉 GLUT4
  participant Liver as 肝臟
  Meal->>Plasma: 碳水吸收使血糖上升
  Plasma->>Beta: 葡萄糖感測
  Beta->>Muscle: 胰島素促進攝取
  Beta->>Liver: 胰島素抑制葡萄糖輸出
  Muscle->>Plasma: 血糖下降
  Plasma->>Beta: 誤差縮小
  Beta->>Liver: 胰島素回落且胰高血糖素恢復
```

## Deep Dive 1：Michaelis-Menten 動力學與飽和

Michaelis 1913 與 Menten 的方程把酶速率寫成基質濃度的雙曲線。
中文理解是：基質很少時，加基質幾乎線性加速；基質很多時，酶幾乎全被佔據，
再加基質也快不了多少。English terms are saturation, half-maximal rate and
catalytic efficiency。己糖激酶 Km 約 0.1 mM，而細胞外葡萄糖約 5 mM，
所以它在多數組織接近 Vmax；葡萄糖激酶 Km 約 8 mM，位於生理血糖範圍，
因此肝臟與胰島貝塔細胞能把血糖變化轉成通量變化。

The equation of Michaelis 1913 and Menten writes the enzyme rate as a hyperbola in substrate concentration. In Chinese terms: when substrate is scarce, adding substrate accelerates the reaction almost linearly; when substrate is abundant, the enzyme is almost fully occupied and adding more substrate cannot make it much faster. The English terms are saturation, half-maximal rate and catalytic efficiency. Hexokinase has a Km of about 0.1 mM, while extracellular glucose is about 5 mM, so in most tissues it is close to Vmax; glucokinase has a Km of about 8 mM, lying within the physiological blood-glucose range, so the liver and pancreatic beta cells can convert changes in blood glucose into changes in flux.

$$v = \frac{V_{max}[S]}{K_m + [S]}$$

變量定義：v 是反應速率，Vmax 是酶全飽和時的最大速率，[S] 是基質濃度，
Km 是速率達 Vmax 一半時的基質濃度。數值例：Vmax 為每分鐘 2 mM、
Km 為 0.1 mM、[S] 為 5 mM 時，v 等於 2 乘 5 除 5.1，約每分鐘 1.96 mM，
即 98% Vmax。若換成葡萄糖激酶 Km 8 mM，同一血糖只達約 38% Vmax，
血糖升至 10 mM 時升至約 56%，感測功能由此而來。真實案例是葡萄糖激酶
基因變異可造成 MODY2，空腹血糖設定點上移，顯示感測酶參數能改變全身表型。

Variable definitions: v is the reaction rate, Vmax is the maximum rate when the enzyme is fully saturated, [S] is the substrate concentration, and Km is the substrate concentration at which the rate reaches half of Vmax. Numerical example: with Vmax of 2 mM per minute, Km of 0.1 mM and [S] of 5 mM, v equals 2 times 5 divided by 5.1, about 1.96 mM per minute, i.e. 98% of Vmax. If instead glucokinase with Km 8 mM is used, the same blood glucose reaches only about 38% of Vmax, rising to about 56% when blood glucose rises to 10 mM, which is where the sensing function comes from. A real case is that glucokinase gene variants can cause MODY2, shifting the fasting-glucose setpoint upward and showing that a sensing-enzyme parameter can change the whole-body phenotype.

```mermaid
graph LR
  A[低基質] --> B[速率近似線性]
  B --> C[基質接近 Km]
  C --> D[速率達半最大值]
  D --> E[高基質]
  E --> F[酶飽和且速率接近 Vmax]
```

## Deep Dive 2：ATP 核算由 38 到 30 至 32

舊算法把 NADH 當 3 ATP、FADH2 當 2 ATP，得到每葡萄糖 38 ATP；
現代質子化學計量顯示電子傳遞鏈每 NADH 泵出約 10 個質子，
合成並運送一 ATP 約需 4 個質子當量，因此 P/O 約 2.5。
Hinkle 2005 的整理與 Nicholls 2011 對線粒體生物能量學的討論，
都提醒產率會受質子漏 proton leak、膜電位與 ATP 需求影響。
中文重點是產率不是整數魔術，而是質子收支的結果。

The old calculation treated NADH as 3 ATP and FADH2 as 2 ATP, giving 38 ATP per glucose; modern proton stoichiometry shows that the electron transport chain pumps out about 10 protons per NADH, and synthesising and transporting one ATP requires about 4 proton equivalents, so the P/O ratio is about 2.5. Hinkle 2005's synthesis and Nicholls 2011's discussion of mitochondrial bioenergetics both caution that yield is affected by proton leak, membrane potential and ATP demand. The key point in Chinese is that yield is not integer magic but the result of a proton budget.

$$Y_{ATP} = 2 + 2(P/O)_{cyt} + 2(2.5) + 2[3(2.5)+1(1.5)+1]$$

變量定義：第一項 2 是糖酵解淨 ATP，(P/O)cyt 是細胞質 NADH 經穿梭後的
有效產率，PDH 產生兩個 NADH，方括號是每乙醯輔酶 A 的 TCA 產率 10。
數值例：蘋果酸天冬氨酸穿梭使 (P/O)cyt 為 2.5，總產率 32；
甘油磷酸穿梭使它為 1.5，總產率 30。真實案例是心肌與肝臟偏好高效穿梭，
某些快速收縮肌更重視再生 NAD+ 的速度，產率與速率再次取捨。

Variable definitions: the first term, 2, is the net ATP from glycolysis, (P/O)cyt is the effective yield of cytosolic NADH after the shuttle, PDH produces two NADH, and the bracketed term is the TCA yield of 10 per acetyl-CoA. Numerical example: the malate-aspartate shuttle makes (P/O)cyt 2.5 and the total yield 32; the glycerol-phosphate shuttle makes it 1.5 and the total yield 30. A real case is that myocardium and liver prefer the efficient shuttle, whereas some fast-contracting muscles value the speed of NAD+ regeneration more, so yield and rate are traded off once again.

## Deep Dive 3：胰島素訊號由受體到 GLUT4

胰島素結合受體後，受體酪氨酸激酶自磷酸化，招募 IRS 蛋白，活化 PI3K，
產生 PIP3，再活化 Akt；Akt 磷酸化 AS160，解除其對 Rab GTPase 的抑制，
使含 GLUT4 的囊泡移至肌細胞與脂肪細胞膜。Saltiel 2001 總結這條路徑如何
把激素訊號轉成葡萄糖運輸。中文理解是胰島素不直接搬運葡萄糖，
它改變細胞膜上運輸蛋白的數量，即改變表觀 Vmax。

After insulin binds its receptor, the receptor tyrosine kinase autophosphorylates, recruits IRS proteins, activates PI3K, produces PIP3 and then activates Akt; Akt phosphorylates AS160, relieving its inhibition of Rab GTPases, so that GLUT4-containing vesicles move to the membrane of muscle and fat cells. Saltiel 2001 summarised how this pathway converts a hormonal signal into glucose transport. The Chinese understanding is that insulin does not itself carry glucose; it changes the number of transport proteins on the cell membrane, i.e. it changes the apparent Vmax.

$$J_{uptake} = N_{GLUT4}(I) \cdot k_{transport} \cdot \frac{G}{K_m+G}$$

變量定義：J 是攝取通量，N 是膜上 GLUT4 數量且隨胰島素 I 增加，
k 是單一運輸蛋白周轉常數，G 是細胞外葡萄糖。數值例：若胰島素使膜上
GLUT4 增加 8 倍，即使 G 與 Km 不變，攝取能力也近似增加 8 倍，
這解釋為何模型把胰島素效應寫成乘法而非只加一個小常數。
真實案例是運動可經 AMPK 等路徑促進 GLUT4 移位，部分繞過胰島素訊號缺陷，
因此運動後胰島素敏感性常暫時改善。

Variable definitions: J is the uptake flux, N is the number of GLUT4 on the membrane and increases with insulin I, k is the turnover constant of a single transport protein, and G is extracellular glucose. Numerical example: if insulin increases membrane GLUT4 eightfold, then even if G and Km are unchanged, uptake capacity increases approximately eightfold, which explains why the model writes the insulin effect as a multiplication rather than merely adding a small constant. A real case is that exercise can promote GLUT4 translocation via pathways such as AMPK, partly bypassing insulin-signalling defects, so insulin sensitivity often improves temporarily after exercise.

```mermaid
stateDiagram-v2
  [*] --> Fasting
  Fasting --> Prandial: 進食
  Prandial --> Compensating: 胰島素上升
  Compensating --> Returning: 攝取超過吸收
  Returning --> Fasting: 回到設定點附近
  Fasting --> CounterRegulation: 血糖偏低
  CounterRegulation --> Fasting: 肝葡萄糖輸出增加
```

## Deep Dive 4：乳酸穿梭而非單純廢物

Brooks 2009 提出的乳酸穿梭 lactate shuttle 認為乳酸可在細胞間與細胞內
作為燃料與訊號分子：快速糖酵解纖維產乳酸，心肌與氧化型纖維經單羧酸運輸蛋白
MCT 攝取，再轉回丙酮酸氧化。Gladden 2004 也強調乳酸生成本身不必然等於缺氧，
只要糖酵解速率超過丙酮酸氧化或 NADH 處理能力便可發生。
中文重點是乳酸濃度是產生與清除的差額，不是產生速率本身。

The lactate shuttle proposed by Brooks 2009 holds that lactate can serve as a fuel and signalling molecule between and within cells: fast glycolytic fibres produce lactate, while myocardium and oxidative fibres take it up via monocarboxylate transporters (MCT) and convert it back to pyruvate for oxidation. Gladden 2004 also emphasised that lactate production does not necessarily equal hypoxia; it can occur whenever the glycolytic rate exceeds pyruvate oxidation or NADH-handling capacity. The key point in Chinese is that lactate concentration is the difference between production and clearance, not the production rate itself.

$$\frac{dL}{dt} = J_{LDH,production} - J_{MCT,export} - J_{oxidation} - J_{liver}$$

變量定義：L 是所選隔室的乳酸濃度，四個 J 分別是 LDH 產生、膜輸出、
氧化清除與肝臟攝取通量。數值例：若產生為每分鐘 1.2 mM、總清除為 1.0 mM，
乳酸仍以每分鐘 0.2 mM 上升；即使產生很高，只要清除同步提高，濃度可穩定。
真實案例是耐力訓練提高 MCT 與線粒體容量，使同一功率下血乳酸較低，
這不代表乳酸產生消失，而是清除能力改善。

Variable definitions: L is the lactate concentration in the chosen compartment, and the four J terms are respectively the fluxes of LDH production, membrane export, oxidative clearance and hepatic uptake. Numerical example: if production is 1.2 mM per minute and total clearance is 1.0 mM per minute, lactate still rises at 0.2 mM per minute; even if production is high, as long as clearance rises in step, the concentration can be stable. A real case is that endurance training increases MCT and mitochondrial capacity, so blood lactate is lower at the same power output; this does not mean lactate production has disappeared, but that clearance capacity has improved.

## Deep Dive 5：隔室、延遲與感測器位置

血漿、間質液與細胞內液之間有膜運輸與血流延遲。連續血糖監測器量測間質液，
人工胰臟控制器卻要避免血漿低血糖，因此必須估計未直接量測的狀態。
Bergman 1979 的遠端胰島素隔室與現代感測器模型都說明：延遲不是量測噪聲，
而是系統結構的一部分。中文理解是同一時刻不同隔室可以有不同濃度，
把感測值當血漿真值會在快速變化時系統性誤判。

Between plasma, interstitial fluid and intracellular fluid there are delays due to membrane transport and blood flow. A continuous glucose monitor measures interstitial fluid, yet an artificial-pancreas controller must avoid plasma hypoglycaemia, so it must estimate a state that is not directly measured. Bergman 1979's remote insulin compartment and modern sensor models both show that delay is not measurement noise but part of the system structure. The Chinese understanding is that different compartments can have different concentrations at the same moment, and treating the sensed value as the true plasma value leads to systematic misjudgement during rapid changes.

$$V_i\frac{dC_i}{dt}=\sum_j J_{ji}-\sum_j J_{ij}+R_i$$

變量定義：Vi 與 Ci 是隔室 i 的體積與濃度，Jji 是由 j 流入 i 的通量，
Jij 是流出通量，Ri 是隔室內產生減消耗。數值例：血漿體積 3 L，
若淨輸入為每分鐘 0.3 mmol，濃度上升率為每分鐘 0.1 mM；
同樣通量放進 15 L 細胞外液只升每分鐘 0.02 mM，體積假設直接改變峰值。
真實案例是餐後感測器落後血漿時，控制器若只看感測值可能延遲停泵，
所以安全設計要加入變化率、胰島素在體內殘量與低血糖預測。

Variable definitions: Vi and Ci are the volume and concentration of compartment i, Jji is the flux flowing into i from j, Jij is the outflow flux, and Ri is production minus consumption within the compartment. Numerical example: with a plasma volume of 3 L, if net input is 0.3 mmol per minute, the concentration rises at 0.1 mM per minute; the same flux into 15 L of extracellular fluid raises it by only 0.02 mM per minute, so the volume assumption directly changes the peak. A real case is that when the sensor lags plasma after a meal, a controller that looks only at the sensed value may delay suspending the pump, so safe design must incorporate rate of change, insulin on board and hypoglycaemia prediction.

## 詳解 1：ATP 濃度與產率的區別

產率是每消耗一分子葡萄糖生成多少 ATP，單位是 mol ATP per mol glucose；
濃度是某時刻池中有多少 ATP，單位是 mM。模擬 60 分鐘後的 ATP 濃度取決於
累積生成、累積消耗、起始值與未處理中間物。若輸入通量低或 TCA 尚未達穩態，
濃度增量自然低於理論產率。原實驗約 15.23 mM 的輸出應解讀為特定參數與
時間窗下的累積結果，不能與 30 ATP 每葡萄糖直接比較。
正確檢查方法是同時記錄累積葡萄糖消耗與累積 ATP 生成，再算兩者比值；
若比值接近 30 至 32 而濃度較低，差異來自消耗或時間窗，不是化學計量錯誤。

Yield is how much ATP is generated per glucose molecule consumed, in units of mol ATP per mol glucose; concentration is how much ATP is in the pool at a given moment, in units of mM. The ATP concentration after simulating for 60 minutes depends on cumulative production, cumulative consumption, the starting value and unprocessed intermediates. If the input flux is low or the TCA cycle has not yet reached steady state, the concentration increment is naturally lower than the theoretical yield. The original lab's output of about 15.23 mM should be interpreted as a cumulative result under specific parameters and a specific time window, and cannot be compared directly with 30 ATP per glucose. The correct check is to record cumulative glucose consumption and cumulative ATP production at the same time and then compute their ratio; if the ratio is close to 30 to 32 while the concentration is lower, the difference comes from consumption or the time window, not from a stoichiometric error.

## 詳解 2：min 函數的生理含義

min 同時施加兩個上限：不能消耗超過現有 NADH 或丙酮酸，也不能超過氧供應與
電子傳遞鏈容量所允許的速率。前者是質量守恆，後者是呼吸容量。
Chance 1955 對線粒體呼吸狀態的經典工作顯示 ADP 可用性也會限制耗氧：
ATP 需求低時，即使氧與 NADH 充足，呼吸仍較慢。原模型的 min 忽略 ADP 回饋，
會在 ATP 已很高時仍全速氧化，誇大 ATP 累積。改進方法是把氧化速率寫成
氧、NADH 與 ADP 三者的飽和函數乘積，並加入 ATP 消耗項。

The min function imposes two upper limits at once: consumption cannot exceed the available NADH or pyruvate, and it cannot exceed the rate allowed by oxygen supply and electron-transport-chain capacity. The former is mass conservation; the latter is respiratory capacity. Chance 1955's classic work on mitochondrial respiratory states showed that ADP availability also limits oxygen consumption: when ATP demand is low, respiration remains slower even if oxygen and NADH are plentiful. The original model's min ignores ADP feedback and would keep oxidising at full speed even when ATP is already high, exaggerating ATP accumulation. The improvement is to write the oxidation rate as a product of saturation functions of oxygen, NADH and ADP, and to add an ATP consumption term.

## 詳解 3：TCA 每圈 10 ATP 的核算

每分子乙醯輔酶 A 經 TCA 產生 3 NADH、1 FADH2 與 1 GTP。
以現代 P/O 計算，3 乘 2.5 等於 7.5，1 乘 1.5 等於 1.5，再加 GTP 的 1，
總計 10 ATP。舊值 12 來自舊 P/O：3 乘 3 加 1 乘 2 加 1 等於 12。
因此原程式若寫 TCA_ATP 等於 12，卻同時用 NADH 等於 2.5，會混用兩套年代的
化學計量並高估產率。修正後每葡萄糖兩個乙醯輔酶 A 得 20 ATP，
加上糖酵解、穿梭與 PDH，總產率為 30 或 32。

Each acetyl-CoA molecule produces 3 NADH, 1 FADH2 and 1 GTP through the TCA cycle. With modern P/O ratios, 3 times 2.5 equals 7.5, 1 times 1.5 equals 1.5, and adding 1 for GTP gives a total of 10 ATP. The old value of 12 came from the old P/O ratios: 3 times 3 plus 1 times 2 plus 1 equals 12. Therefore, if the original program writes TCA_ATP equal to 12 while simultaneously using NADH equal to 2.5, it mixes stoichiometry from two eras and overestimates yield. After correction, the two acetyl-CoA per glucose give 20 ATP, and adding glycolysis, the shuttle and PDH gives a total yield of 30 or 32.

## 詳解 4：50 g 碳水與血糖峰值

峰值由吸收速率、分布體積、基礎攝取、胰島素分泌、胰島素敏感性與肝輸出共同決定。
健康模型峰值約 8.7 mM 並不奇怪；若敏感性降至 0.3，胰島素依賴攝取大幅下降，
同樣吸收通量會累積更久，峰值可升至約 12 至 14 mM 的模型範圍，回復也延遲。
還要注意腸促胰素 incretin 效應、胃排空、餐食脂肪與纖維、肝臟首過攝取都會改變曲線。
因此比較模型與臨床口服葡萄糖耐量試驗時，必須先對齊劑量、吸收函數與受試者狀態，
不能只挑峰值一個數字判定模型對錯。

The peak is jointly determined by absorption rate, distribution volume, basal uptake, insulin secretion, insulin sensitivity and hepatic output. A healthy-model peak of about 8.7 mM is not surprising; if sensitivity falls to 0.3, insulin-dependent uptake drops sharply, the same absorption flux accumulates for longer, the peak can rise into a model range of about 12 to 14 mM, and recovery is also delayed. Note also that the incretin effect, gastric emptying, meal fat and fibre, and hepatic first-pass uptake all change the curve. Therefore, when comparing a model with a clinical oral glucose tolerance test, one must first align dose, absorption function and subject state, and cannot pick the single number of the peak to judge whether the model is right or wrong.

## 詳解 5：遠端胰島素作用隔室

血漿胰島素上升後，需穿過內皮、進入間質液、結合受體並完成訊號級聯，
GLUT4 移位需數分鐘，所以葡萄糖消失率落後血漿胰島素。
Bergman 1979 用不可直接量測的遠端作用變量 X 吸收這段延遲，
使模型能以較少參數擬合靜脈葡萄糖耐量試驗。方程概念是 X 的變化率
等於胰島素驅動項減衰減項，血糖消失率再乘上 X 與血糖。
若直接用血漿胰島素，模型會預測過早、過強的降糖，並在參數擬合時扭曲敏感性估計。

After plasma insulin rises, it must cross the endothelium, enter the interstitial fluid, bind receptors and complete the signalling cascade, and GLUT4 translocation takes several minutes, so the glucose disappearance rate lags plasma insulin. Bergman 1979 used a remote action variable X, which cannot be measured directly, to absorb this delay, allowing the model to fit an intravenous glucose tolerance test with fewer parameters. Conceptually, the rate of change of X equals an insulin-driven term minus a decay term, and the glucose disappearance rate is then multiplied by X and glucose. If plasma insulin were used directly, the model would predict glucose lowering that is too early and too strong, and would distort the sensitivity estimate during parameter fitting.

$$ \frac{dX}{dt} = -p_2 X + p_3 (I-I_b), \qquad \frac{dG}{dt} = -p_1(G-G_b)-XG $$

變量定義：X 是遠端胰島素作用，I 與 Ib 是胰島素及其基礎值，G 與 Gb 是血糖及其基礎值，
p1 對應葡萄糖效能，p3 與 p2 的比值參與決定胰島素敏感性。
數值例：若 p2 為每分鐘 0.05，X 的時間常數約 20 分鐘，說明胰島素作用不是瞬時完成。

Variable definitions: X is remote insulin action, I and Ib are insulin and its basal value, G and Gb are blood glucose and its basal value, p1 corresponds to glucose effectiveness, and the ratio of p3 to p2 participates in determining insulin sensitivity. Numerical example: if p2 is 0.05 per minute, the time constant of X is about 20 minutes, showing that insulin action is not completed instantaneously.

## 詳解 6：己糖激酶與葡萄糖激酶分工

己糖激酶 Km 約 0.1 mM，在 5 mM 葡萄糖時達約 98% Vmax，適合保證多數組織
穩定攝取，但對血糖變化不敏感。葡萄糖激酶 Km 約 8 mM 且具協同性，
在 5 mM 時約達三分之一至四成速率，血糖上升時通量明顯增加，
適合肝臟與胰島貝塔細胞感測。Matschinsky 1990 的葡萄糖感測框架正建立在此差異上。
工程含義是感測元件的工作範圍應覆蓋待測訊號範圍；若感測器在正常值已飽和，
它只能報告有無，不能報告多少。

Hexokinase has a Km of about 0.1 mM and reaches about 98% of Vmax at 5 mM glucose, suiting it to guarantee stable uptake in most tissues, but it is insensitive to changes in blood glucose. Glucokinase has a Km of about 8 mM and is cooperative, reaching about one-third to four-tenths of its rate at 5 mM, with flux increasing markedly as blood glucose rises, suiting the liver and pancreatic beta cells for sensing. Matschinsky 1990's glucose-sensing framework is built precisely on this difference. The engineering implication is that a sensing element's working range should cover the range of the signal to be measured; if a sensor is already saturated at the normal value, it can only report presence or absence, not how much.

## 詳解 7：dt、剛性與歐拉法穩定性

明確歐拉法用目前斜率外推下一步，誤差約與 dt 成正比，穩定性受最快時間常數限制。
若某反應時間常數為 0.01 分鐘，而 dt 為 1 分鐘，單步外推可衝過平衡甚至使濃度變負。
本模型中酶反應快、胰島素作用慢、餐食吸收更慢，屬於多時間尺度或剛性 stiff 系統。
實作檢查是把 dt 減半再跑一次，比較峰值與終值；若變化超過預設容忍度，
應繼續減小 dt 或改用 Runge-Kutta、隱式求解器。還要用 max 或通量上限防止負濃度，
但截斷只能作安全網，不能掩蓋不穩定積分。

The explicit Euler method extrapolates the next step using the current slope; its error is roughly proportional to dt, and its stability is limited by the fastest time constant. If a reaction has a time constant of 0.01 minutes while dt is 1 minute, a single-step extrapolation can overshoot equilibrium or even make a concentration negative. In this model enzyme reactions are fast, insulin action is slow and meal absorption is slower still, making it a multi-time-scale, or stiff, system. The implementation check is to halve dt and run again, comparing the peak and final values; if the change exceeds a preset tolerance, keep reducing dt or switch to Runge-Kutta or an implicit solver. A max or flux cap should also be used to prevent negative concentrations, but truncation can only serve as a safety net and cannot mask unstable integration.

## 詳解 8：Warburg effect 的速率與前驅物邏輯

Warburg 1956 描述腫瘤細胞即使有氧也偏向糖酵解產乳酸。
若目標只是每分子葡萄糖的 ATP，30 比 2 顯然較佳；但增殖細胞還需要核苷酸、
胺基酸與脂質前驅物，糖酵解中間物可分流至磷酸戊糖路徑與絲胺酸合成。
高速糖酵解也能在單位時間提供大量 ATP 與 NAD+ 再生。Vander Heiden 2009
把此現象解釋為增殖代謝的取捨，而非線粒體單純損壞。模型含義是目標函數不同，
最優路徑不同；只用 ATP 產率評價癌細胞會得出錯誤結論。

Warburg 1956 described tumour cells favouring glycolysis to lactate even in the presence of oxygen. If the goal were only ATP per glucose molecule, 30 would clearly be better than 2; but proliferating cells also need nucleotide, amino-acid and lipid precursors, and glycolytic intermediates can be diverted into the pentose phosphate pathway and serine synthesis. Fast glycolysis can also supply large amounts of ATP per unit time together with NAD+ regeneration. Vander Heiden 2009 interpreted this phenomenon as a trade-off of proliferative metabolism rather than simply damaged mitochondria. The modelling implication is that with a different objective function the optimal pathway differs; evaluating cancer cells by ATP yield alone leads to the wrong conclusion.

## 詳解 9：Na/K ATPase 與 ATP 流量平衡

Na/K ATPase 維持膜電位與離子梯度，靜息時可消耗相當比例的 ATP，
在腦與腎等組織尤其明顯。加入消耗項後，ATP 方程變成生成減消耗，
穩態出現在兩者相等處，而非無限累積。若生成速率固定而消耗與 ATP 濃度成正比，
穩態濃度等於生成速率除以消耗常數。數值例：生成為每分鐘 1.0 mM、
消耗常數為每分鐘 0.2，則穩態為 5.0 mM；消耗常數升至 0.25 時穩態降至 4.0 mM，
細胞需提高糖酵解或氧化通量補償。這也解釋 ATP 濃度看似穩定時，背後仍有巨大周轉。

The Na/K ATPase maintains membrane potential and ion gradients and at rest can consume a substantial fraction of ATP, especially noticeably in tissues such as brain and kidney. After adding a consumption term, the ATP equation becomes production minus consumption, and steady state occurs where the two are equal rather than accumulating without limit. If the production rate is fixed and consumption is proportional to ATP concentration, the steady-state concentration equals the production rate divided by the consumption constant. Numerical example: with production of 1.0 mM per minute and a consumption constant of 0.2 per minute, the steady state is 5.0 mM; when the consumption constant rises to 0.25, the steady state falls to 4.0 mM, and the cell must increase glycolytic or oxidative flux to compensate. This also explains why, when ATP concentration looks stable, there is still enormous turnover behind it.

$$ \frac{d[ATP]}{dt}=J_{production}-k_{use}[ATP], \qquad [ATP]_{ss}=\frac{J_{production}}{k_{use}} $$

變量定義：Jproduction 是 ATP 生成通量，kuse 是彙總消耗常數，
方括號表示濃度，下標 ss 表示穩態。真實細胞的 kuse 會隨離子泵、合成與收縮需求改變，
所以穩態是動態平衡，不是靜止不動。

Variable definitions: Jproduction is the ATP production flux, kuse is the aggregate consumption constant, brackets denote concentration, and the subscript ss denotes steady state. In a real cell, kuse changes with the demands of ion pumping, synthesis and contraction, so steady state is a dynamic balance, not motionless stillness.

## 詳解 10：擴展胰島素阻抗模型

可把單一敏感性拆成受體可用性、IRS-PI3K 訊號增益、GLUT4 移位能力與
線粒體氧化容量四個乘法因子，每個因子在健康狀態為 1，缺陷時小於 1。
再用 Hill 函數描述胰島素劑量反應，避免線性模型在高胰島素時無限增加攝取。
預期輸出要同時報告峰值、達峰時間、兩小時血糖與曲線下面積；
只降低受體因子與只降低 GLUT4 因子可產生相似血糖曲線，卻對藥物反應不同，
這正是可辨識性 identifiability 問題。沒有額外量測時，模型參數不能被過度解讀。

The single sensitivity can be split into four multiplicative factors: receptor availability, IRS-PI3K signalling gain, GLUT4 translocation capacity and mitochondrial oxidative capacity, each equal to 1 in the healthy state and less than 1 when defective. A Hill function can then describe the insulin dose-response, avoiding a linear model in which uptake increases without limit at high insulin. Expected outputs should report the peak, time to peak, two-hour glucose and area under the curve together; reducing only the receptor factor and reducing only the GLUT4 factor can produce similar glucose curves yet respond differently to drugs, which is exactly the identifiability problem. Without additional measurements, model parameters cannot be over-interpreted.

```python
def insulin_action(insulin, receptor=1.0, signalling=1.0,
                   glut4=1.0, hill=1.5, k_half=120.0):
    dose = insulin ** hill / (k_half ** hill + insulin ** hill)
    return receptor * signalling * glut4 * dose
```

解釋：三個因子相乘表示串聯路徑中任一環節受損都會降低總作用；
Hill 項使作用隨胰島素飽和。校準時應固定可量測參數，只擬合少數未知量，
並用未參與擬合的餐食或劑量驗證。

Explanation: multiplying the three factors means that damage to any link in the serial pathway reduces total action; the Hill term makes action saturate with insulin. During calibration, fix measurable parameters, fit only a small number of unknowns, and validate with a meal or dose that was not used in fitting.

## 實驗任務與評量 Lab tasks and rubric

### 必做任務

1. 分別以有氧與無氧模式記錄 60 分鐘的 ATP、丙酮酸與乳酸，解釋曲線形狀。
   Record ATP, pyruvate and lactate for 60 minutes in aerobic and anaerobic modes respectively, and explain the shapes of the curves.
2. 把 TCA 產率由 12 改為 10，量化總產率與有氧無氧比的變化。
   Change the TCA yield from 12 to 10 and quantify the changes in total yield and in the aerobic-to-anaerobic ratio.
3. 以胰島素敏感性 1.0、0.7、0.4、0.25 重跑 50 g 餐食，列表峰值與回復時間。
   Re-run the 50 g meal with insulin sensitivities of 1.0, 0.7, 0.4 and 0.25, tabulating peak and recovery time.
4. 把 dt 減半兩次，證明主要結論不依賴數值步長。
   Halve dt twice and show that the main conclusions do not depend on the numerical step size.
5. 加入 ATP 消耗項，找出生成與消耗平衡的穩態濃度。
   Add an ATP consumption term and find the steady-state concentration at which production and consumption balance.
6. 寫一段限制分析，指出模型省略的腸促胰素、肝臟、腎臟、運動與感測器延遲。
   Write a limitations analysis pointing out the incretin, liver, kidney, exercise and sensor-delay effects omitted by the model.

### 評量標準

| 項目 | 優秀 | 合格 | 不合格 |
|---|---|---|---|
| 化學計量 | 逐項核算並說明穿梭差異 | 總數正確但步驟不全 | 混用新舊 P/O |
| 單位與隔室 | 每項通量都有單位與體積 | 大部分單位正確 | 克、毫摩爾與 mM 混用 |
| 參數分析 | 掃描敏感性並報告多個指標 | 只比較兩個參數值 | 只展示單一曲線 |
| 數值方法 | 做 dt 收斂檢查 | 提及 dt 影響 | 出現負濃度而不處理 |
| 生理詮釋 | 區分產率、濃度與通量 | 能解釋主要趨勢 | 把模型輸出當臨床診斷 |

## 本週整合結論

Phase 1 的核心不是把化學、細胞與生理名詞排在一起，而是建立一條可計算的因果鏈：
餐食改變血漿葡萄糖，激素改變膜上運輸蛋白，運輸改變細胞通量，
酶動力學與氧供應決定丙酮酸分流，化學計量決定 ATP 產率，
ATP 消耗再反過來調節呼吸與攝取。好的生物醫學工程模型會明說隔室、單位、
參數來源、時間尺度與省略項；差的模型只給一條看似平滑的曲線。
下週進入量測與訊號時，這套質量守恆與負反饋語言會直接轉化為感測器、
濾波器與控制器設計。

The core of Phase 1 is not lining up terms from chemistry, cells and physiology side by side, but building a computable causal chain: a meal changes plasma glucose, hormones change the transport proteins on the membrane, transport changes cellular flux, enzyme kinetics and oxygen supply determine how pyruvate is split, stoichiometry determines ATP yield, and ATP consumption in turn regulates respiration and uptake. A good biomedical engineering model states its compartments, units, parameter sources, time scales and omitted terms; a poor model gives only a seemingly smooth curve. Next week, on entering measurement and signals, this language of mass conservation and negative feedback will translate directly into sensor, filter and controller design.

### 參考學者與年份 Selected references

- Michaelis 1913, enzyme kinetics and the saturation equation.
- Chance 1955, mitochondrial respiratory states and ADP control.
- Warburg 1956, aerobic glycolysis in tumour metabolism.
- Pasteur 1861, oxygen suppression of fermentation.
- Bergman 1979, minimal model of glucose and insulin dynamics.
- Matschinsky 1990, glucokinase as a glucose sensor.
- Saltiel 2001, insulin signalling from receptor to glucose transport.
- Gladden 2004, lactate metabolism beyond waste product.
- Hinkle 2005, proton stoichiometry and P/O ratios.
- Vander Heiden 2009, proliferative metabolism and biosynthetic demand.
- Brooks 2009, lactate shuttle concept.
- Nicholls 2011, mitochondrial bioenergetics and proton leak.
- Guyton 2016, integrative physiology and homeostasis.
- Berg 2019, biochemistry of metabolism and ATP accounting.
