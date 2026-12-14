# Week 16 Code Lab — Biotransport：擴散與流體力學 / Diffusion and Fluid Mechanics

## 本章導讀 / Chapter Overview

本章把四個 Python 計算練習——一維穩態擴散、暫態擴散的顯式有限差分、微循環的 Starling 力、以及 Krogh 圓柱組織氧合模型——重寫成一個連貫的生物傳輸（biotransport）教材章節。原練習的骨架是正確的：依賴套件為 numpy、scipy、matplotlib 與 pandas，估計需時三至四小時，學習目標是模擬 Fick 定律、有限差分、Starling 力與 Krogh 氧合。然而原程式碼中有幾處必須修正的錯誤，包括通量符號與倍數敘述不一致、解析解漏掉穩態線性項、Starling 情境中「發炎」與「正常」參數完全相同、以及 Krogh 公式單位不一致且省略了對數項。本章保留正確的參數與案例，逐一指出並修正這些錯誤，讓學生學到的不只是按鍵執行，而是如何審查一個模型。

This chapter rewrites four Python computational exercises — one-dimensional steady-state diffusion, transient diffusion by explicit finite differences, Starling forces in the microcirculation, and the Krogh cylinder model of tissue oxygenation — into one coherent textbook chapter on biotransport. The skeleton of the original lab is sound: the dependencies are numpy, scipy, matplotlib and pandas, the estimated time is three to four hours, and the learning goals are to simulate Fick's law, finite differences, Starling forces and Krogh oxygenation. The original code nevertheless contains several errors that must be corrected, including an inconsistent flux sign and ratio statement, an analytical solution missing its steady linear term, a Starling "inflammation" scenario whose parameters are identical to "normal", and a Krogh formula that is dimensionally inconsistent and omits the logarithmic term. This chapter preserves the correct parameters and cases, identifies and fixes each error, and teaches students not merely to press run but to audit a model.

生物傳輸的核心問題永遠是同一句話：物質或流體以多快的速率、沿哪個方向、跨越哪個距離移動，又是什麼在推動它？氧氣從毛細血管擴散到粒線體、葡萄糖穿過組織、白蛋白被微血管壁篩選、水分在血管與組織間隙之間濾過與回流，表面上是四個不同現象，底層卻共享同一套語言：梯度乘以傳導係數等於通量，守恆定律把通量的散度連接到累積速率，邊界條件決定解的形狀。掌握這套語言，學生便能從一個簡單的線性濃度剖面一路推導到水腫與腫瘤缺氧的臨床判斷。

The core question of biotransport is always the same sentence: how fast, in which direction, and across what distance does a substance or fluid move, and what drives it? Oxygen diffusing from a capillary to mitochondria, glucose crossing tissue, albumin being sieved by a microvascular wall, and water filtering between blood and interstitium look like four different phenomena, yet underneath they share one language: a gradient multiplied by a conductance equals a flux, a conservation law links the divergence of that flux to the rate of accumulation, and boundary conditions determine the shape of the solution. Mastering that language lets a student travel from a simple linear concentration profile all the way to clinical reasoning about oedema and tumour hypoxia.

本章的閱讀方式建議如下：先看雙語關鍵概念表建立詞彙，再讀五個核心心智模型掌握直覺，然後用三個根本分歧理解領域內仍在爭論的地方，接著以五個深度探討（Deep Dive）把數值方法、修訂版 Starling 原理與 Krogh–Erlang 方程推導到底，最後用十道深度問題與十個詳解自我檢測。程式碼片段只保留修正後的核心邏輯，完整繪圖程式可由學生依原練習補上；四張預期輸出圖分別是穩態擴散圖、暫態擴散圖、Starling 力圖與 Krogh 氧合圖。

The recommended reading path is as follows: first build vocabulary from the bilingual key-concepts table, then absorb intuition from the five core mental models, then use the three fundamental disagreements to see where the field still argues, then work through five Deep Dives that derive the numerical method, the revised Starling principle and the Krogh–Erlang equation in full, and finally test yourself with ten deep questions and ten detailed solutions. Code fragments retain only the corrected core logic, and students can rebuild the full plotting scripts from the original exercises; the four expected output figures are the steady-diffusion figure, the transient-diffusion figure, the Starling-forces figure and the Krogh-oxygenation figure.

## 雙語關鍵概念表 / Bilingual Key-Concepts Table

| 中文概念 | English concept | 符號 Symbol | 單位 Units | 一句話定義 One-line definition |
|---|---|---|---|---|
| 擴散係數 | Diffusion coefficient / diffusivity | $D$ | cm²/s | 物質在介質中隨機行走擴散的快慢 / How fast a substance spreads by random walk in a medium |
| 擴散通量 | Diffusive flux | $J$ | mol/(cm²·s) | 單位面積單位時間穿過的物質量 / Amount crossing unit area per unit time |
| 濃度梯度 | Concentration gradient | $dC/dx$ | mol/cm⁴ | 濃度隨距離變化的速率 / Rate of change of concentration with distance |
| 特徵擴散時間 | Characteristic diffusion time | $\tau = L^2/D$ | s | 擴散跨越距離 $L$ 的數量級時間 / Order-of-magnitude time to diffuse across distance $L$ |
| 穿透深度 | Penetration depth | $\delta \approx \sqrt{4Dt}$ | cm | 時間 $t$ 內擴散前鋒推進的距離 / Distance the diffusion front advances in time $t$ |
| Fourier 數 | Fourier number | $r = D\Delta t/\Delta x^2$ | 無因次 dimensionless | 顯式差分穩定性的控制參數 / Parameter controlling explicit-scheme stability |
| 毛細血管靜水壓 | Capillary hydrostatic pressure | $P_c$ | mmHg | 把水分推出血管的壓力 / Pressure pushing fluid out of the capillary |
| 組織間隙靜水壓 | Interstitial hydrostatic pressure | $P_i$ | mmHg | 組織間隙對血管壁的壓力 / Pressure exerted by the interstitium on the wall |
| 膠體滲透壓 | Oncotic (colloid osmotic) pressure | $\pi_c, \pi_i$ | mmHg | 蛋白質把水分留住的滲透效應 / Osmotic effect by which proteins retain water |
| 水力傳導係數 | Hydraulic conductivity | $L_p$ | mL/(min·mmHg·cm²) | 血管壁對水流的通透程度 / How permeable the wall is to water flow |
| 反射係數 | Reflection coefficient | $\sigma$ | 無因次 dimensionless | 溶質被膜篩選的程度，1 為完全反射 / Degree of solute sieving; 1 means complete reflection |
| 體積通量 | Volume flux | $J_v$ | mL/min | 跨血管壁的淨水分流動速率 / Net rate of fluid movement across the wall |
| 氧分壓 | Partial pressure of oxygen | $P_{O_2}$ | mmHg | 氧氣的熱力學驅動力與含量指標 / Thermodynamic driving force and index of oxygen |
| 氧溶解度 | Oxygen solubility | $\alpha$ | mL O₂/(100 g·mmHg) | 每單位分壓溶解的氧量 / Oxygen dissolved per unit partial pressure |
| 代謝耗氧率 | Metabolic oxygen consumption | $\dot M$ | mL O₂/(100 g·min) | 組織消耗氧氣的速率 / Rate at which tissue consumes oxygen |
| Krogh 圓柱半徑 | Krogh cylinder radius | $R_t$ | μm | 一條毛細血管供應的組織半徑 / Radius of tissue supplied by one capillary |
| 臨界半徑 | Critical radius | $r_{crit}$ | μm | 氧分壓降至零（或閾值）的距離 / Distance at which $P_{O_2}$ falls to zero or a threshold |
| 溶劑拖曳 | Solvent drag | — | — | 水流攜帶溶質一起穿膜的效應 / Carrying of solute by bulk water flow across a membrane |
| 糖萼 | Endothelial glycocalyx | — | — | 內皮表面決定滲透梯度的多醣層 / Polysaccharide layer on endothelium setting the osmotic gradient |
| 淋巴回流 | Lymphatic return | — | mL/min | 把濾出液送回血液循環的通路 / Pathway returning filtrate to the blood circulation |

上表刻意把符號與單位放在定義旁邊，因為生物傳輸最常見的錯誤不是概念錯誤，而是單位錯誤：把 cm 與 μm 混用、把每分鐘與每秒混用、把每 100 克組織與每毫升組織混用，都會讓答案差幾個數量級卻看起來「很合理」。本章每個公式都會標明單位檢查的方法，學生應養成在寫下任何數值之前先做因次分析的習慣；原練習 Krogh 部分的錯誤正是缺少這一步的典型例子。

The table deliberately places symbols and units beside definitions, because the most common biotransport error is not conceptual but dimensional: mixing centimetres with micrometres, minutes with seconds, or per-100-gram with per-millilitre tissue changes an answer by orders of magnitude while still looking plausible. Every equation in this chapter states how to check its units, and students should build the habit of dimensional analysis before writing down any number; the error in the original Krogh exercise is a textbook example of skipping that step.

## 五個核心心智模型 / Five Core Mental Models

### 心智模型一：梯度乘以傳導等於通量 / Mental Model 1: Gradient Times Conductance Equals Flux

第一個心智模型是把所有傳輸都看成「驅動力 × 通透性」。Fick 第一定律說擴散通量等於擴散係數乘以濃度梯度的負值，Starling 方程說體積通量等於水力傳導係數乘以淨壓力差，兩者結構完全相同，只是驅動力從濃度換成壓力、傳導係數從 $D$ 換成 $L_p S$。看懂這個同構，學生便不會把四個練習當成四套要背的公式，而是一套可以遷移的思考工具：先問驅動力是什麼，再問屏障有多通透，最後問面積有多大。

The first mental model treats all transport as "driving force times permeability". Fick's first law says diffusive flux equals diffusivity times the negative concentration gradient, and the Starling equation says volume flux equals hydraulic conductivity times the net pressure difference; the two are structurally identical, with concentration replaced by pressure and $D$ replaced by $L_p S$. Seeing this isomorphism stops students from memorising four formula sets and instead gives them one transferable tool: ask what the driving force is, then how permeable the barrier is, then how large the area is.

$$J = -D\,\frac{dC}{dx}, \qquad J_v = L_p S\left[(P_c - P_i) - \sigma(\pi_c - \pi_i)\right]$$

負號不是裝飾，而是物理：通量方向永遠由高濃度指向低濃度，所以當濃度隨 $x$ 增加而下降（$dC/dx < 0$）時，通量為正、朝 $+x$ 方向。原練習把通量寫成 $-D(C_{surface}-C_{deep})/L$，在 $C_{surface}=1$、$C_{deep}=0$ 時得到負值，卻在圖中用正的 $D(C_{surface}-C_{deep})/L$ 繪圖，前後矛盾；正確寫法是先算梯度 $dC/dx = (C_{deep}-C_{surface})/L$，再取負號，得到朝深處的正通量。符號紀律看似瑣碎，卻是日後判斷濾過與再吸收、缺氧與供氧方向的根基。

The minus sign is not decoration but physics: flux always points from high to low concentration, so when concentration falls with $x$ ($dC/dx < 0$) the flux is positive, towards $+x$. The original exercise wrote the flux as $-D(C_{surface}-C_{deep})/L$, which is negative for $C_{surface}=1$ and $C_{deep}=0$, yet plotted the positive quantity $D(C_{surface}-C_{deep})/L$, an internal contradiction; the correct route is to compute the gradient $dC/dx = (C_{deep}-C_{surface})/L$ first and then apply the minus sign, giving a positive flux into the tissue. Sign discipline looks trivial, yet it is the foundation for later judging filtration versus reabsorption and oxygen supply versus demand.

### 心智模型二：擴散時間隨距離平方增長 / Mental Model 2: Diffusion Time Grows with Distance Squared

第二個心智模型是平方律：特徵擴散時間 $\tau = L^2/D$ 意味著距離加倍、時間變四倍，距離變十倍、時間變一百倍。這一條律解釋了為什麼毛細血管必須密布全身、為什麼細胞不能太大、為什麼 0.5 mm 的組織切片靠擴散供氧已經吃力。原練習取組織厚度 $L = 0.05$ cm（0.5 mm），氧氣 $D = 2.0\times10^{-5}$ cm²/s，得到 $\tau = 125$ 秒；葡萄糖 $D = 6.7\times10^{-7}$ cm²/s，$\tau \approx 3731$ 秒，約 62 分鐘；白蛋白 $D = 6.0\times10^{-8}$ cm²/s，$\tau \approx 41667$ 秒，約 11.6 小時。同一個距離，三種分子差了兩個數量級以上。

The second mental model is the square law: the characteristic diffusion time $\tau = L^2/D$ means doubling the distance quadruples the time, and a tenfold distance means a hundredfold time. This single law explains why capillaries must be dense throughout the body, why cells cannot be very large, and why a 0.5 mm tissue slice is already hard to oxygenate by diffusion alone. The original exercise takes tissue thickness $L = 0.05$ cm (0.5 mm) and oxygen $D = 2.0\times10^{-5}$ cm²/s, giving $\tau = 125$ seconds; glucose with $D = 6.7\times10^{-7}$ cm²/s gives $\tau \approx 3731$ seconds, about 62 minutes; albumin with $D = 6.0\times10^{-8}$ cm²/s gives $\tau \approx 41667$ seconds, about 11.6 hours. Over the same distance, three molecules differ by more than two orders of magnitude.

$$\tau = \frac{L^2}{D}, \qquad \delta(t) \approx \sqrt{4Dt}, \qquad \langle x^2 \rangle = 2Dt \ \text{(一維 / one dimension)}$$

平方律的反面同樣重要：在微米尺度，擴散快得驚人。氧氣跨越 10 μm 只需約 $(10^{-3}\,\text{cm})^2/(1.5\times10^{-5}\,\text{cm}^2/\text{s}) \approx 0.067$ 秒，跨越 25 μm 約 0.42 秒，跨越 50 μm 約 1.67 秒。生理學的設計正是把擴散距離壓到微米級，再用對流（血流）負責公尺級的長距離運輸；把長距離交給擴散、或把短距離交給對流，都是設計錯誤。原練習標題說「氧氣比白蛋白快十倍」是錯誤的：兩者擴散係數之比為 $2.0\times10^{-5}/6.0\times10^{-8} \approx 333$ 倍，通量之比同樣約 333 倍，而非圖題所寫的十倍，也非預期輸出所寫的一百倍。

The flip side of the square law matters just as much: at micrometre scales diffusion is astonishingly fast. Oxygen crossing 10 μm needs about $(10^{-3}\,\text{cm})^2/(1.5\times10^{-5}\,\text{cm}^2/\text{s}) \approx 0.067$ seconds, crossing 25 μm about 0.42 seconds, and crossing 50 μm about 1.67 seconds. Physiology is designed by compressing diffusion distances to micrometres and assigning metre-scale transport to convection by blood flow; giving long distances to diffusion or short distances to convection are both design errors. The original figure title claiming oxygen is "10× faster than albumin" is wrong: the ratio of diffusivities is $2.0\times10^{-5}/6.0\times10^{-8} \approx 333$, and the flux ratio is likewise about 333, not the tenfold of the title nor the hundredfold of the expected-output note.

```mermaid
flowchart TD
    A["長距離運輸 Long-distance transport<br/>對流 Convection by blood flow"] --> B["毛細血管 Capillary"]
    B --> C["微米級擴散 Micrometre diffusion<br/>tau = L squared over D"]
    C --> D["細胞與粒線體 Cell and mitochondria"]
    D --> E["代謝消耗 Metabolic consumption"]
    E -.->|"梯度維持 Gradient maintained"| B
```

### 心智模型三：守恆定律把通量變成濃度變化 / Mental Model 3: Conservation Turns Flux into Concentration Change

第三個心智模型是守恆：一個小體積內的濃度變化，等於流入減流出，再加上反應生成或消耗。把 Fick 第一定律代入守恆方程，便得到 Fick 第二定律 $\partial C/\partial t = D\,\partial^2 C/\partial x^2$（無反應、$D$ 為常數時）。穩態只是暫態的特例：當 $\partial C/\partial t = 0$，濃度剖面變成直線，梯度處處相同，通量處處相同。理解這條推導鏈，學生便明白為什麼穩態剖面是線性的、為什麼有消耗時剖面會彎曲、以及為什麼 Krogh 模型的氧分壓剖面不是直線而是帶對數項的曲線。

The third mental model is conservation: the concentration change inside a small volume equals inflow minus outflow, plus production or consumption by reaction. Substituting Fick's first law into the conservation equation yields Fick's second law, $\partial C/\partial t = D\,\partial^2 C/\partial x^2$, when there is no reaction and $D$ is constant. Steady state is merely a special case of the transient: when $\partial C/\partial t = 0$ the concentration profile becomes a straight line, the gradient is everywhere equal, and the flux is everywhere equal. Understanding this derivation chain explains why the steady profile is linear, why consumption bends the profile, and why the Krogh oxygen profile is a curve with a logarithmic term rather than a straight line.

$$\frac{\partial C}{\partial t} = -\frac{\partial J}{\partial x} + R = D\,\frac{\partial^2 C}{\partial x^2} + R$$

這裡 $R$ 是單位體積的生成速率（消耗時為負）。原練習的四個模型其實是這條方程的四種化身：練習一是 $R=0$ 的穩態，練習二是 $R=0$ 的暫態，練習四是圓柱座標下 $R = -\dot M$ 為常數的穩態，而練習三則是把同一守恆思想用在水流而非溶質上。把四個練習看成一條方程的變奏，學習負擔立刻減半，遷移能力卻加倍；這正是教材重寫希望達到的效果。

Here $R$ is the production rate per unit volume, negative for consumption. The four exercises are in fact four incarnations of this one equation: Exercise 1 is the steady state with $R=0$, Exercise 2 is the transient with $R=0$, Exercise 4 is the steady state in cylindrical coordinates with constant $R = -\dot M$, and Exercise 3 applies the same conservation idea to water rather than solute. Seeing the four exercises as variations on one equation halves the memorisation load and doubles transfer; that is exactly what this rewrite aims to achieve.

### 心智模型四：屏障是選擇性的，不是牆 / Mental Model 4: Barriers Are Selective, Not Walls

第四個心智模型是把血管壁看成選擇性篩子而非不透水牆。反射係數 $\sigma$ 量化這種選擇性：$\sigma = 1$ 表示溶質完全被反射、滲透壓完全有效；$\sigma = 0$ 表示溶質自由穿過、滲透壓毫無作用。白蛋白對連續型毛細血管的 $\sigma$ 約 0.95，幾乎被完全留住，所以血漿膠體滲透壓約 25 mmHg 能有效對抗靜水壓；小分子如葡萄糖與離子的 $\sigma$ 接近零，它們的滲透壓在跨血管壁平衡中幾乎不算數。原練習取 $\sigma_{albumin} = 0.95$ 是合理的，延伸挑戰三要求掃描 $\sigma$ 從 0 到 1，正是為了讓學生親手感受選擇性的連續譜。

The fourth mental model views the capillary wall as a selective sieve rather than an impermeable wall. The reflection coefficient $\sigma$ quantifies that selectivity: $\sigma = 1$ means the solute is completely reflected and its osmotic pressure is fully effective, while $\sigma = 0$ means the solute passes freely and its osmotic pressure does nothing. Albumin has $\sigma \approx 0.95$ across continuous capillaries and is almost completely retained, so the plasma oncotic pressure of about 25 mmHg effectively opposes hydrostatic pressure; small solutes such as glucose and ions have $\sigma$ near zero, so their osmotic pressures barely count in transcapillary balance. The original value $\sigma_{albumin} = 0.95$ is reasonable, and Extension Challenge 3, scanning $\sigma$ from 0 to 1, exists precisely so students feel this continuum of selectivity with their own hands.

選擇性的另一面是溶劑拖曳：當水流穿膜時，會拖帶一部分溶質同行，拖帶比例由 $(1-\sigma)$ 決定。Kedem–Katchalsky 方程把擴散、對流拖曳與滲透效應寫進同一組耦合方程，是理解蛋白質漏出、藥物跨血管壁傳輸與透析的基礎。發炎與敗血症時，血管壁通透性上升、$\sigma$ 下降、$L_p$ 上升，三者同向放大濾過，這正是原練習情境表想表達、卻因參數未改而沒有表達出來的生理學。

The other face of selectivity is solvent drag: when water flows across a membrane it carries a fraction of solute with it, the fraction set by $(1-\sigma)$. The Kedem–Katchalsky equations write diffusion, convective drag and osmotic effects into one coupled set, forming the basis for understanding protein leak, drug transport across vessel walls and dialysis. In inflammation and sepsis, wall permeability rises, $\sigma$ falls and $L_p$ rises, all three amplifying filtration in the same direction — exactly the physiology the original scenario table intended to show but failed to show because its parameters were never changed.

### 心智模型五：供應與需求在邊界上相遇 / Mental Model 5: Supply and Demand Meet at the Boundary

第五個心智模型是把每個模型都看成供應與需求的談判，而邊界條件就是談判桌。Krogh 圓柱中，毛細血管壁的氧分壓是供應方的出價，組織代謝率 $\dot M$ 是需求方的胃口，圓柱外緣「無通量」條件則宣告相鄰毛細血管的供應範圍在此相接、不互相偷氧。Starling 模型中，濾過是供應方、淋巴回流是清道夫，水腫就是談判破裂、累積失控的狀態。學會先寫邊界條件、再解方程，是從「會算」進步到「會建模」的分水嶺。

The fifth mental model treats every model as a negotiation between supply and demand, with boundary conditions as the negotiating table. In the Krogh cylinder, capillary-wall oxygen pressure is the supply side's offer, tissue metabolic rate $\dot M$ is the demand side's appetite, and the no-flux condition at the cylinder rim declares that neighbouring capillaries' supply territories meet there without stealing each other's oxygen. In the Starling model, filtration is the supplier and lymphatic return the cleaner, and oedema is the state where the negotiation breaks down and accumulation runs away. Learning to write boundary conditions before solving equations is the watershed between being able to calculate and being able to model.

```mermaid
sequenceDiagram
    participant Blood as 血液 Blood
    participant Wall as 血管壁 Wall
    participant Tissue as 組織 Tissue
    participant Lymph as 淋巴 Lymph
    Blood->>Wall: 靜水壓推動濾過 Hydrostatic filtration
    Wall->>Tissue: 水分與小溶質 Water and small solutes
    Tissue->>Tissue: 氧氣擴散與消耗 O2 diffusion and consumption
    Tissue->>Lymph: 多餘濾出液 Excess filtrate
    Lymph->>Blood: 回流 Return to circulation
```

## 三個根本分歧 / Three Fundamental Disagreements

### 根本分歧一：經典 Starling 還是修訂版 Starling？ / Fundamental Disagreement 1: Classical versus Revised Starling?

經典教科書圖景認為毛細血管動脈端濾過、靜脈端再吸收，兩者大致相抵，淋巴只處理少量剩餘。原練習正是這個圖景：動脈端 $P_c = 35$ mmHg、靜脈端 $P_c = 15$ mmHg、$P_i = -2$ mmHg、$\pi_c = 25$ mmHg、$\pi_i = 2$ mmHg、$\sigma = 0.95$，算得動脈端淨驅動力 $(35+2) - 0.95\times23 = 15.15$ mmHg 向外濾過，靜脈端 $(15+2) - 21.85 = -4.85$ mmHg 向內再吸收，平均淨濾過約 $5.15$ mmHg。支持經典圖景的最強論據是它簡單、參數可測、且在某些特殊血管床（如腎小管周毛細血管與腸黏膜吸收狀態）確實觀察到持續再吸收，說明再吸收在物理上並非不可能。

The classical textbook picture holds that capillaries filter at the arteriolar end and reabsorb at the venular end, the two roughly cancelling, with lymph handling only a small remainder. The original exercise embodies this picture: arteriolar $P_c = 35$ mmHg, venular $P_c = 15$ mmHg, $P_i = -2$ mmHg, $\pi_c = 25$ mmHg, $\pi_i = 2$ mmHg and $\sigma = 0.95$ give an arteriolar net driving pressure of $(35+2) - 0.95\times23 = 15.15$ mmHg filtering outward, a venular value of $(15+2) - 21.85 = -4.85$ mmHg reabsorbing inward, and a mean net filtration of about $5.15$ mmHg. The strongest argument for the classical picture is that it is simple, its parameters are measurable, and sustained reabsorption genuinely is observed in some specialised beds, such as peritubular capillaries and absorbing intestinal mucosa, proving reabsorption is not physically impossible.

修訂版 Starling 原理的最強論據來自內皮糖萼的發現：真正決定滲透梯度的不是組織間隙蛋白濃度 $\pi_i$，而是糖萼下方幾乎無蛋白的微小空間的滲透壓 $\pi_g$，它遠低於 $\pi_i$。因此即使靜脈端靜水壓下降，有效滲透梯度仍不足以造成持續再吸收；多數組織的毛細血管沿全長低速率濾過，濾出液幾乎全靠淋巴回流，Levick 與 Michel (2010) 系統整理了這批證據。兩派的實務差別在於：經典圖景預測靜脈輸注白蛋白能把組織液「吸回」血管，修訂版則預測效果短暫且有限，臨床上對輸液與白蛋白使用的謹慎態度正源於此。本章的立場是把原練習的數字當作經典模型的教學算例，同時明確標示它不是現代生理學的完整圖景。

The strongest argument for the revised Starling principle comes from the endothelial glycocalyx: what sets the osmotic gradient is not the interstitial protein concentration $\pi_i$ but the oncotic pressure $\pi_g$ in the nearly protein-free space beneath the glycocalyx, which is far lower than $\pi_i$. Hence even when venular hydrostatic pressure falls, the effective osmotic gradient cannot sustain reabsorption; in most tissues capillaries filter at a low rate along their whole length and lymph returns nearly all the filtrate, evidence systematically reviewed by Levick and Michel (2010). The practical difference is that the classical picture predicts intravenous albumin can "suck" tissue fluid back into vessels, while the revised principle predicts a brief and limited effect, which underlies modern caution about fluids and albumin. This chapter treats the original numbers as a teaching calculation for the classical model while explicitly flagging that it is not the complete modern picture.

```mermaid
stateDiagram-v2
    [*] --> Filtration: 淨壓力向外 Net pressure outward
    Filtration --> LymphReturn: 淋巴代償 Lymph compensation
    LymphReturn --> Balance: 累積為零 Zero accumulation
    Filtration --> Oedema: 超過淋巴上限 Exceeds lymph capacity
    Oedema --> Balance: 治療降低 Pc 或修復屏障 Treatment lowers Pc or repairs barrier
    Balance --> Filtration: 壓力再升 Pressure rises again
```

### 根本分歧二：均勻 Krogh 圓柱還是異質微循環？ / Fundamental Disagreement 2: Uniform Krogh Cylinder versus Heterogeneous Microcirculation?

Krogh (1919) 的圓柱模型假設每條毛細血管供應一塊半徑相同、代謝均勻的圓柱組織，血流與氧分壓沿毛細血管不變或線性下降。支持這個理想化的最強論據是它可解析求解、參數少、且預測的「致命角落」（靜脈端外緣）確實是組織最易缺氧之處，至今仍是估計毛細血管密度是否足夠的第一道篩選工具。原練習取毛細血管半徑 $3$ μm、組織半徑 $R_t = 25$ μm、毛細血管長 $500$ μm，靜息代謝 $\dot M = 3.5$ mL O₂/(100 g·min)、最大運動 $70$、腫瘤 $2.0$，正是這套理想化的典型參數。

The Krogh (1919) cylinder model assumes each capillary supplies a cylinder of tissue with identical radius and uniform metabolism, with flow and oxygen pressure constant or falling linearly along the capillary. The strongest argument for this idealisation is that it is analytically solvable, needs few parameters, and correctly identifies the "lethal corner" at the venular rim as the most hypoxia-prone site; it remains the first screening tool for whether capillary density suffices. The original parameters — capillary radius $3$ μm, tissue radius $R_t = 25$ μm, capillary length $500$ μm, resting metabolism $\dot M = 3.5$ mL O₂/(100 g·min), maximal exercise $70$, and tumour $2.0$ — are typical of this idealisation.

反對方的最強論據是真實微循環高度異質：毛細血管間距不均、血流時開時閉、紅血球間距造成血漿間隙、氧氣還會在小動脈階段就提前擴散出去（precapillary loss），使單一圓柱的預測系統性偏樂觀。腫瘤尤其極端，血管扭曲、間距可達 $200$ μm 量級，原練習延伸挑戰二要求建雙毛細血管模型找中點最差氧分壓，正是承認均勻假設在腫瘤中失效。本章的立場是：先用 Krogh 模型算數量級與趨勢，再用異質性思維修正結論，兩者是工具箱裡的不同扳手，而非你死我活的教義之爭。

The strongest opposing argument is that the real microcirculation is highly heterogeneous: capillary spacing is irregular, flow opens and closes, red-cell spacing creates plasma gaps, and oxygen diffuses out early at the arteriolar stage as precapillary loss, so a single cylinder is systematically optimistic. Tumours are extreme, with tortuous vessels and spacings of order $200$ μm, and Extension Challenge 2, building a two-capillary model to find the worst midpoint oxygen pressure, concedes that the uniformity assumption fails there. This chapter's position is to use the Krogh model first for orders of magnitude and trends, then correct conclusions with heterogeneity thinking; they are different wrenches in one toolbox, not rival dogmas.

### 根本分歧三：顯式差分的簡單還是隱式差分的穩健？ / Fundamental Disagreement 3: Explicit Simplicity versus Implicit Robustness?

顯式有限差分把新時刻濃度直接寫成舊時刻鄰居的加權平均，程式碼只有一行迴圈，學生一眼看懂物理意義：每個格點向鄰居「借」濃度。它的最強論據是教學透明度與實作簡單，且在格點不多、模擬時間短的課堂練習中，穩定性限制 $\Delta t \le \Delta x^2/(2D)$ 完全可接受。原練習取 $N = 50$、$L = 0.05$ cm、$\Delta x = 0.001$ cm、$D = 2.0\times10^{-5}$ cm²/s，穩定上限 $\Delta t \le 0.025$ 秒，取 $\Delta t = 0.4\Delta x^2/D = 0.02$ 秒、Fourier 數 $r = 0.4$，模擬 $10$ 秒需 $500$ 步，瞬間完成。

The explicit finite-difference scheme writes each new concentration directly as a weighted average of old neighbours, so the code is a single loop and students see the physics at a glance: each grid point "borrows" concentration from its neighbours. Its strongest argument is pedagogical transparency and implementation simplicity, and for classroom grids with short simulated times the stability limit $\Delta t \le \Delta x^2/(2D)$ is perfectly acceptable. The original exercise uses $N = 50$, $L = 0.05$ cm, $\Delta x = 0.001$ cm and $D = 2.0\times10^{-5}$ cm²/s, giving a stability ceiling $\Delta t \le 0.025$ seconds; choosing $\Delta t = 0.4\Delta x^2/D = 0.02$ seconds with Fourier number $r = 0.4$ simulates $10$ seconds in $500$ steps, instantly.

隱式與 Crank–Nicolson 方案的最強論據是無條件穩定與大步長精度：當格點加密到 $\Delta x$ 縮小十倍，顯式步長必須縮小一百倍，計算量爆炸，而隱式方案每步解一個三對角線性系統即可用大步長推進。原練習延伸挑戰一要求實作 Crank–Nicolson 並比較大步長下的穩定與精度，正是讓學生親手撞上顯式方案的牆。反方提醒：無條件穩定不等於無條件準確，步長過大時 Crank–Nicolson 會出現非物理振盪，需要配合小步長起步或後向 Euler 平滑。本章立場是教學先顯式、實務再隱式，且永遠用解析解或網格加密研究驗證數值解。

The strongest argument for implicit and Crank–Nicolson schemes is unconditional stability with accuracy at large steps: refining $\Delta x$ tenfold forces the explicit step a hundredfold smaller and the cost explodes, whereas an implicit scheme solves one tridiagonal system per step and strides ahead. Extension Challenge 1, implementing Crank–Nicolson and comparing stability and accuracy at large steps, exists so students collide with the explicit wall themselves. The counter-warning is that unconditional stability is not unconditional accuracy: overly large Crank–Nicolson steps produce non-physical oscillations needing small starting steps or backward-Euler smoothing. This chapter's position is explicit first for teaching, implicit for practice, and always verify numerics against an analytical solution or a grid-refinement study.

## 深度探討 / Deep Dives

### Deep Dive 1：穩態擴散的完整推導與通量審查 / Deep Dive 1: Full Derivation and Flux Audit of Steady Diffusion

練習一的設定是厚度 $0.5$ mm 的組織薄片，表面濃度歸一化為 $1$、深處為 $0$，三種分子的擴散係數分別為氧氣 $2.0\times10^{-5}$、葡萄糖 $6.7\times10^{-7}$、白蛋白 $6.0\times10^{-8}$ cm²/s。穩態且無反應時，Fick 第二定律退化為 $d^2C/dx^2 = 0$，積分兩次得線性剖面 $C(x) = C_{surface} + (C_{deep}-C_{surface})x/L$，梯度恆為 $-1/0.05 = -20$ cm⁻¹（以歸一化濃度計）。代入 Fick 第一定律，氧氣通量 $J = 2.0\times10^{-5}\times20 = 4.0\times10^{-4}$（歸一化濃度單位下），葡萄糖 $1.34\times10^{-5}$，白蛋白 $1.2\times10^{-6}$，三者之比恰等於擴散係數之比，氧氣約為白蛋白的 $333$ 倍。

Exercise 1 sets a tissue slab $0.5$ mm thick with surface concentration normalised to $1$ and deep concentration $0$, and diffusivities of $2.0\times10^{-5}$ for oxygen, $6.7\times10^{-7}$ for glucose and $6.0\times10^{-8}$ cm²/s for albumin. At steady state without reaction, Fick's second law degenerates to $d^2C/dx^2 = 0$, and integrating twice gives the linear profile $C(x) = C_{surface} + (C_{deep}-C_{surface})x/L$ with constant gradient $-1/0.05 = -20$ cm⁻¹ in normalised units. Substituting into Fick's first law gives oxygen flux $J = 2.0\times10^{-5}\times20 = 4.0\times10^{-4}$ in normalised-concentration units, glucose $1.34\times10^{-5}$ and albumin $1.2\times10^{-6}$; their ratios equal the diffusivity ratios exactly, oxygen being about $333$ times albumin.

這裡必須糾正原練習的兩個標示錯誤：圖題「氧氣比白蛋白快十倍」與預期輸出「白蛋白通量約小一百倍」都與自家參數矛盾，正確倍數約 $333$。另一個隱藏問題是單位：濃度既已歸一化，通量單位就不是 mol/(cm²·s)，除非把歸一化濃度乘回真實濃度（例如表面氧濃度約 $1.3\times10^{-7}$ mol/cm³ 量級，視分壓而定）。教學上歸一化完全正當，但標籤必須誠實，否則學生會把無因次數字當成生理通量引用。通量與厚度成反比的結論則正確：厚度從 $10$ μm 增至 $1$ mm，通量下降一百倍，這正是雙對數圖上三條平行直線斜率為 $-1$ 的原因。

Two labelling errors in the original must be corrected here: the figure title "oxygen 10× faster than albumin" and the expected-output note "albumin flux ~100× smaller" both contradict the exercise's own parameters; the correct ratio is about $333$. A hidden issue is units: once concentration is normalised, flux units are not mol/(cm²·s) unless the normalised value is multiplied back by a real concentration, for example a surface oxygen concentration of order $1.3\times10^{-7}$ mol/cm³ depending on partial pressure. Normalisation is pedagogically legitimate, but labels must be honest, otherwise students will cite dimensionless numbers as physiological fluxes. The inverse proportionality of flux to thickness is correct: thickening from $10$ μm to $1$ mm cuts flux a hundredfold, which is why the three parallel lines on the log–log plot have slope $-1$.

```python
# 修正後核心邏輯 Corrected core logic (Exercise 1)
import numpy as np
D = {"O2": 2.0e-5, "Glucose": 6.7e-7, "Albumin": 6.0e-8}  # cm^2/s
L = 0.05            # cm, 0.5 mm
C_s, C_d = 1.0, 0.0 # normalised concentration
grad = (C_d - C_s) / L                 # dC/dx, negative
for name, d in D.items():
    J = -d * grad                      # positive into tissue
    tau = L**2 / d
    print(name, f"J={J:.3e} (normalised units)", f"tau={tau:.3g} s")
print("O2/albumin ratio =", D["O2"] / D["Albumin"])  # about 333
```

### Deep Dive 2：暫態擴散、穩定性與正確的解析解 / Deep Dive 2: Transient Diffusion, Stability and the Correct Analytical Solution

練習二求解 $\partial C/\partial t = D\,\partial^2 C/\partial x^2$，邊界條件 $C(0,t)=1$、$C(L,t)=0$、初始條件 $C(x,0)=0$，參數 $D = 2.0\times10^{-5}$ cm²/s、$L = 0.05$ cm、$N = 50$。顯式格式把二階導數離散為 $(C_{i+1}-2C_i+C_{i-1})/\Delta x^2$，得到更新式 $C_i^{n+1} = C_i^n + r(C_{i+1}^n - 2C_i^n + C_{i-1}^n)$，其中 $r = D\Delta t/\Delta x^2$。Von Neumann 穩定性分析要求 $r \le 0.5$，否則最高頻誤差模式每步放大、解會振盪爆炸；原練習取 $r = 0.4$ 是安全而明智的選擇，輸出時刻 $0$、$0.5$、$1$、$2$、$5$、$10$ 秒的剖面應逐漸由陡峭前鋒趨向穩態直線。

Exercise 2 solves $\partial C/\partial t = D\,\partial^2 C/\partial x^2$ with boundary conditions $C(0,t)=1$ and $C(L,t)=0$, initial condition $C(x,0)=0$, and parameters $D = 2.0\times10^{-5}$ cm²/s, $L = 0.05$ cm, $N = 50$. The explicit scheme discretises the second derivative as $(C_{i+1}-2C_i+C_{i-1})/\Delta x^2$, giving the update $C_i^{n+1} = C_i^n + r(C_{i+1}^n - 2C_i^n + C_{i-1}^n)$ with $r = D\Delta t/\Delta x^2$. Von Neumann stability analysis requires $r \le 0.5$, otherwise the highest-frequency error mode amplifies each step and the solution oscillates and explodes; the original choice $r = 0.4$ is safe and wise, and profiles at output times $0$, $0.5$, $1$, $2$, $5$ and $10$ seconds should evolve from a steep front towards the steady straight line.

原練習的解析解函數是錯誤的：它只寫了正弦級數、漏掉穩態線性項，且係數公式不正確，導致長時間極限趨向零而非正確的線性剖面，與數值解的比較圖必然誤導。正確作法是先減去穩態解 $C_s(x) = 1 - x/L$，令 $u = C - C_s$，則 $u$ 滿足齊次邊界條件與初始條件 $u(x,0) = x/L - 1$，展開為正弦級數後得到下式。學生應驗證三件事：$t \to \infty$ 時級數消失、只剩線性項；$x=0$ 與 $x=L$ 處恆滿足邊界值；數值解與解析解在 $t=2$ 秒的差異隨網格加密而縮小。

The original analytical-solution function is wrong: it writes only a sine series, omits the steady linear term, and uses an incorrect coefficient formula, so its long-time limit tends to zero instead of the correct linear profile and the comparison plot necessarily misleads. The correct route subtracts the steady solution $C_s(x) = 1 - x/L$ and sets $u = C - C_s$, so $u$ satisfies homogeneous boundary conditions with initial condition $u(x,0) = x/L - 1$; expanding in a sine series gives the expression below. Students should verify three things: as $t \to \infty$ the series vanishes leaving only the linear term; boundary values hold at $x=0$ and $x=L$ for all $t$; and the gap between numerical and analytical solutions at $t=2$ seconds shrinks under grid refinement.

$$C(x,t) = 1 - \frac{x}{L} - \sum_{n=1}^{\infty} \frac{2}{n\pi} \sin\!\left(\frac{n\pi x}{L}\right) \exp\!\left(-D\left(\frac{n\pi}{L}\right)^2 t\right)$$

穿透深度 $\delta \approx \sqrt{4Dt}$ 給出前鋒位置的數量級：$D = 2.0\times10^{-5}$ cm²/s 時，$t = 0.1$ 秒 $\delta \approx 0.028$ mm，$t = 1$ 秒 $\delta \approx 0.089$ mm，$t = 10$ 秒 $\delta \approx 0.283$ mm，仍未完全跨越 $0.5$ mm 薄片，這與 $\tau = L^2/D = 125$ 秒的特徵時間一致——$10$ 秒只是 $\tau$ 的百分之八，剖面離穩態還遠。原練習模擬到 $10$ 秒便停，若學生誤以為已達穩態，正是把「圖看起來平滑」誤當「物理已平衡」；本章建議延長模擬至 $200$ 秒以上或明確標示未達穩態。Crank (1975) 的經典專著系統處理了這類級數解與其收斂性，值得進階學生查閱。

The penetration depth $\delta \approx \sqrt{4Dt}$ gives the front position to order of magnitude: with $D = 2.0\times10^{-5}$ cm²/s, $\delta \approx 0.028$ mm at $t = 0.1$ seconds, $0.089$ mm at $1$ second and $0.283$ mm at $10$ seconds, still short of crossing the $0.5$ mm slab, consistent with the characteristic time $\tau = L^2/D = 125$ seconds — $10$ seconds is only eight percent of $\tau$ and the profile is far from steady. The original stops at $10$ seconds, and students who think steady state is reached mistake "the plot looks smooth" for "the physics has equilibrated"; this chapter recommends extending the run beyond $200$ seconds or explicitly labelling it non-steady. The classic monograph by Crank (1975) treats such series solutions and their convergence systematically and rewards advanced students.

```mermaid
flowchart LR
    A["初始條件 Initial condition<br/>C equals 0 inside"] --> B["顯式更新 Explicit update<br/>r at most 0.5"]
    B --> C{"r 是否穩定 Is r stable?"}
    C -->|"否 No"| D["振盪爆炸 Oscillation blow-up"]
    C -->|"是 Yes"| E["前鋒推進 Front advances<br/>delta about sqrt of 4Dt"]
    E --> F["趨向線性穩態 Approaches linear steady state"]
```

### Deep Dive 3：Starling 力、水腫情境與參數審查 / Deep Dive 3: Starling Forces, Oedema Scenarios and Parameter Audit

練習三的基線參數為動脈端 $P_c = 35$ mmHg、靜脈端 $15$ mmHg、$P_i = -2$ mmHg、$\pi_c = 25$ mmHg、$\pi_i = 2$ mmHg、$L_p = 0.01$ mL/(min·mmHg·cm²)、$\sigma = 0.95$、單位面積 $S = 1$ cm²。逐項計算：動脈端淨驅動力 $15.15$ mmHg、$J_v = 0.1515$ mL/min（每 cm²）；靜脈端淨驅動力 $-4.85$ mmHg、$J_v = -0.0485$ mL/min；平均淨濾過 $0.0515$ mL/min，即 $51.5$ μL/min/cm²。原程式碼另把結果乘以每 100 克組織 $10^6$ 條毛細血管與一個 $0.5$ 因子，得到每 100 克每分鐘數萬毫升的荒謬數字，顯示 $L_p$、面積與毛細血管數的單位從未互相校準；本章建議只報告每單位面積通量，或先把 $L_p$ 換成文獻中以每 100 克組織表示的毛細血管濾過係數再外推。

Exercise 3 uses baseline arteriolar $P_c = 35$ mmHg, venular $15$ mmHg, $P_i = -2$ mmHg, $\pi_c = 25$ mmHg, $\pi_i = 2$ mmHg, $L_p = 0.01$ mL/(min·mmHg·cm²), $\sigma = 0.95$ and unit area $S = 1$ cm². Computing term by term: the arteriolar net driving pressure is $15.15$ mmHg with $J_v = 0.1515$ mL/min per cm²; the venular net is $-4.85$ mmHg with $J_v = -0.0485$ mL/min; the mean net filtration is $0.0515$ mL/min, or $51.5$ μL/min/cm². The original code further multiplies by $10^6$ capillaries per 100 g and a factor of $0.5$, producing tens of thousands of millilitres per minute per 100 g, an absurdity showing that $L_p$, area and capillary number were never mutually calibrated; this chapter recommends reporting flux per unit area only, or first converting $L_p$ to a literature capillary filtration coefficient expressed per 100 g of tissue before extrapolating.

五個水腫情境的審查結果如下。心衰竭把 $P_c$ 兩端各升 $20$ mmHg（$55$ 與 $35$），平均淨驅動力升至 $25.15$ mmHg，濾過約增至基線的五倍，方向正確。低白蛋白血症把 $\pi_c$ 由 $25$ 降至 $12$ mmHg，淨驅動力增加 $0.95\times13 = 12.35$ mmHg，平均約 $17.5$ mmHg，方向亦正確。「發炎（$L_p$ 上升）」情境在原程式碼中參數與正常完全相同、$L_p$ 從未被調高，柱狀圖必然與正常等高，這是明確的程式錯誤；修正版應把 $L_p$ 提高數倍並同時降低 $\sigma$（例如 $L_p$ 乘三、$\sigma$ 降至 $0.7$），才能呈現通透性水腫。「敗血症」情境只組合了高 $P_c$ 與低 $\pi_c$，卻未包含敗血症最關鍵的屏障破壞（$L_p$ 上升、$\sigma$ 下降、糖萼脫落），標籤與機制不符，應重新命名為「心衰竭合併低白蛋白」或補上屏障參數。

Auditing the five oedema scenarios gives the following. Heart failure raises both ends of $P_c$ by $20$ mmHg, to $55$ and $35$, lifting mean net driving pressure to $25.15$ mmHg and filtration to roughly five times baseline, which is directionally correct. Hypoalbuminaemia lowers $\pi_c$ from $25$ to $12$ mmHg, adding $0.95\times13 = 12.35$ mmHg for a mean near $17.5$ mmHg, also directionally correct. The "inflammation (raised $L_p$)" scenario has parameters identical to normal in the original code and $L_p$ is never actually raised, so its bar must equal the normal bar — a clear programming error; a corrected version should multiply $L_p$ severalfold and simultaneously lower $\sigma$, for example tripling $L_p$ with $\sigma$ falling to $0.7$, to represent permeability oedema. The "sepsis" scenario merely combines high $P_c$ with low $\pi_c$ while omitting sepsis's defining barrier failure — raised $L_p$, fallen $\sigma$ and glycocalyx shedding — so label and mechanism mismatch; it should be renamed "heart failure with hypoalbuminaemia" or given barrier parameters.

淋巴代償的處理同樣需要審查：原程式碼取淋巴回流 $0.05$ mL/min/cm² 直接從各情境淨濾過中扣除，得到正常情境累積約 $1.5$ μL/min/cm²、接近平衡，這在數量級上是刻意調校的結果而非預測；真實淋巴流量可隨組織液壓上升而增加十倍以上，直到飽和後水腫才加速累積。因此正確的教學圖景是「安全因子」概念：組織液壓上升、組織蛋白被沖淡、淋巴流量增加三道防線先吸收擾動，防線耗盡後才出現臨床水腫。把淋巴當成固定常數扣除，會讓學生誤以為任何超過固定值的濾過都立刻變成水腫。圖中「水腫閾值約 $40$ mmHg」的水平線亦無來源，應刪除或標示為示意值。

The lymphatic compensation also needs auditing: the original subtracts a fixed lymph return of $0.05$ mL/min/cm² from each scenario's net filtration, leaving normal accumulation near $1.5$ μL/min/cm², close to balance — a tuned outcome rather than a prediction, since real lymph flow can rise more than tenfold as interstitial pressure climbs, and only after it saturates does oedema accumulate rapidly. The correct teaching picture is the safety-factor concept: rising interstitial pressure, washdown of interstitial protein and increased lymph flow absorb disturbances first, and clinical oedema appears only when these defences are exhausted. Treating lymph as a fixed constant teaches students that any filtration above a fixed value instantly becomes oedema. The horizontal "oedema threshold ~40 mmHg" line in the figure likewise has no source and should be deleted or labelled as illustrative.

```mermaid
graph TD
    HF["心衰竭 Heart failure<br/>Pc 上升 Pc rises"] --> F["濾過增加 Filtration rises"]
    HA["低白蛋白 Hypoalbuminaemia<br/>pi_c 下降 pi_c falls"] --> F
    INF["發炎 Inflammation<br/>Lp 上升 sigma 下降"] --> F
    F --> S{"安全因子 Safety factors<br/>淋巴與組織壓 Lymph and tissue pressure"}
    S -->|"未耗盡 Intact"| N["無臨床水腫 No clinical oedema"]
    S -->|"耗盡 Exhausted"| E["水腫 Oedema"]
```

### Deep Dive 4：Krogh–Erlang 方程的正確推導 / Deep Dive 4: Correct Derivation of the Krogh–Erlang Equation

練習四的參數為氧擴散係數 $D = 1.5\times10^{-5}$ cm²/s、溶解度 $\alpha = 3.0\times10^{-2}$ mL O₂/(100 g·mmHg)、組織密度約 $1$ g/mL、毛細血管半徑 $R_c = 3$ μm、組織圓柱半徑 $R_t = 25$ μm、毛細血管長 $500$ μm。原程式碼寫 $P(r) = P_{cap} - \dot M r^2/(4D\alpha)$，並以此定義臨界半徑 $2\sqrt{D\alpha P_{cap}/\dot M}$。這個公式有三重錯誤：第一，$\dot M$ 以每分鐘計而 $D$ 以每秒計，時間單位未統一；第二，$\alpha$ 以每 100 克計而公式需要每單位體積，質量單位未統一；第三，正確解含對數項且必須滿足外緣無通量條件，拋物線式 $r^2$ 剖面在外緣斜率不為零，違反相鄰圓柱對稱性。

Exercise 4 uses oxygen diffusivity $D = 1.5\times10^{-5}$ cm²/s, solubility $\alpha = 3.0\times10^{-2}$ mL O₂/(100 g·mmHg), tissue density about $1$ g/mL, capillary radius $R_c = 3$ μm, tissue cylinder radius $R_t = 25$ μm and capillary length $500$ μm. The original code writes $P(r) = P_{cap} - \dot M r^2/(4D\alpha)$ and defines critical radius as $2\sqrt{D\alpha P_{cap}/\dot M}$. This formula errs three ways: first, $\dot M$ is per minute while $D$ is per second, so time units are unreconciled; second, $\alpha$ is per 100 g while the formula needs per unit volume, so mass units are unreconciled; third, the correct solution contains a logarithmic term and must satisfy the no-flux condition at the rim, whereas a parabolic $r^2$ profile has non-zero slope at the rim, violating symmetry between neighbouring cylinders.

正確推導從圓柱座標的穩態守恆方程出發：$D\alpha\,(1/r)\,d/dr\,(r\,dP/dr) = \dot M_v$，其中 $\dot M_v$ 是換算成每單位體積每秒的耗氧率，$D\alpha$ 是 Krogh 擴散係數（有時記為 $K$）。邊界條件為毛細血管壁 $P(R_c) = P_{cap}$ 與外緣 $dP/dr|_{R_t} = 0$。積分兩次得到 Krogh–Erlang 方程（下式），其中第一項是拋物線下降、第二項是對數修正，兩者在外緣共同使斜率歸零。先做單位換算：靜息 $\dot M = 3.5$ mL/(100 g·min) $= 3.5/(100\times60) \approx 5.83\times10^{-4}$ mL/(g·s)，密度約 $1$ g/mL 故約 $5.83\times10^{-4}$ mL/(mL·s)；$\alpha = 3.0\times10^{-4}$ mL/(g·mmHg)；$D\alpha = 4.5\times10^{-9}$ mL/(cm·s·mmHg) 量級。把 $R_t = 25$ μm $= 2.5\times10^{-3}$ cm 代入，靜息時從毛細血管壁到外緣的氧分壓下降只有數 mmHg 量級，組織安全；最大運動 $\dot M = 70$，即二十倍，下降放大二十倍至數十 mmHg，除非毛細血管氧分壓與血流同時大幅上升、且更多毛細血管被徵召（等效 $R_t$ 縮小），否則外緣必然缺氧——這正是運動生理學的核心定量故事。

The correct derivation starts from steady conservation in cylindrical coordinates, $D\alpha\,(1/r)\,d/dr\,(r\,dP/dr) = \dot M_v$, where $\dot M_v$ is oxygen consumption converted to per unit volume per second and $D\alpha$ is the Krogh diffusion coefficient, sometimes written $K$. Boundary conditions are $P(R_c) = P_{cap}$ at the capillary wall and $dP/dr|_{R_t} = 0$ at the rim. Integrating twice yields the Krogh–Erlang equation below, whose parabolic drop and logarithmic correction together bring the slope to zero at the rim. Convert units first: resting $\dot M = 3.5$ mL/(100 g·min) $= 3.5/(100\times60) \approx 5.83\times10^{-4}$ mL/(g·s), and with density near $1$ g/mL about $5.83\times10^{-4}$ mL/(mL·s); $\alpha = 3.0\times10^{-4}$ mL/(g·mmHg); $D\alpha$ is of order $4.5\times10^{-9}$ mL/(cm·s·mmHg). With $R_t = 25$ μm $= 2.5\times10^{-3}$ cm, the resting fall from wall to rim is only a few mmHg and tissue is safe; maximal exercise at $\dot M = 70$, twentyfold higher, multiplies the fall twentyfold to tens of mmHg, so unless capillary oxygen pressure and flow rise sharply and more capillaries are recruited, shrinking effective $R_t$, the rim must become hypoxic — the central quantitative story of exercise physiology.

$$P(r) = P_{cap} + \frac{\dot M_v}{4D\alpha}\left(r^2 - R_c^2\right) - \frac{\dot M_v R_t^2}{2D\alpha}\ln\!\left(\frac{r}{R_c}\right), \qquad R_c \le r \le R_t$$

四個情境的定性結論在修正後依然成立，但數字必須重算：靜息肌（$P_{cap} = 40$ mmHg、$\dot M = 3.5$）外緣氧分壓仍遠高於 $10$ mmHg 缺氧閾值；輕度運動（$60$ mmHg、三倍代謝）仍安全；最大運動（$80$ mmHg、$\dot M = 70$）若 $R_t$ 不縮小則外緣跌破閾值，說明毛細血管徵召不可或缺；缺氧腫瘤（$P_{cap} = 20$ mmHg、$\dot M = 2.0$）代謝雖低，但真實腫瘤間距遠大於 $25$ μm，用 $R_t = 25$ μm 計算會系統性低估缺氧，必須把 $R_t$ 放大到 $100$ μm 量級（間距 $200$ μm 的一半）才看得到壞死核心的形成。原程式碼因單位未換算，算出的臨界半徑與剖面數值不可引用；本章只保留其情境設計與定性排序。

The qualitative conclusions of the four scenarios survive correction, but the numbers must be recomputed: resting muscle ($P_{cap} = 40$ mmHg, $\dot M = 3.5$) keeps rim oxygen pressure well above the $10$ mmHg hypoxia threshold; light exercise ($60$ mmHg, triple metabolism) remains safe; maximal exercise ($80$ mmHg, $\dot M = 70$) drops the rim below threshold unless $R_t$ shrinks, proving capillary recruitment indispensable; and the hypoxic tumour ($P_{cap} = 20$ mmHg, $\dot M = 2.0$) has low metabolism, but real tumour spacing far exceeds $25$ μm, so computing with $R_t = 25$ μm systematically underestimates hypoxia — $R_t$ must grow to order $100$ μm, half of a $200$ μm spacing, before a necrotic core appears. Because the original code never converted units, its critical radii and profile values cannot be cited; this chapter retains only its scenario design and qualitative ranking.

```mermaid
classDiagram
    class Capillary {
        +radius Rc 3 um
        +length 500 um
        +Pcap mmHg
        +flow()
    }
    class TissueCylinder {
        +radius Rt 25 um
        +metabolism Mdot
        +PO2 profile P of r
        +noFluxAtRim()
    }
    class Lymphatic {
        +returnRate
        +saturates()
    }
    Capillary --> TissueCylinder : supplies oxygen
    TissueCylinder --> Lymphatic : excess filtrate
```

### Deep Dive 5：Kedem–Katchalsky 耦合傳輸與溶劑拖曳 / Deep Dive 5: Kedem–Katchalsky Coupled Transport and Solvent Drag

延伸挑戰三要求數值實作 Kedem–Katchalsky 方程，掃描 $\sigma$ 從 $0$ 到 $1$ 並繪製溶質通量 $J_s$ 對體積通量 $J_v$ 的溶劑拖曳曲線。這組由 Kedem 與 Katchalsky (1958) 建立的方程把水流與溶質流寫成耦合的線性關係：體積通量由靜水壓差與有效滲透壓差驅動，溶質通量則由擴散項 $P_s \Delta C$ 加上對流拖曳項 $(1-\sigma)\bar C J_v$ 組成，其中 $P_s$ 是溶質通透係數、$\bar C$ 是膜內平均濃度。當 $\sigma = 1$，拖曳項消失，溶質只能靠擴散穿膜；當 $\sigma = 0$，溶質被水流全額攜帶，膜對溶質形同不存在。曲線的斜率正是 $(1-\sigma)\bar C$，學生從斜率讀出選擇性，是把抽象係數變成可測量量的典範。

Extension Challenge 3 asks for a numerical implementation of the Kedem–Katchalsky equations, scanning $\sigma$ from $0$ to $1$ and plotting solute flux $J_s$ against volume flux $J_v$ as the solvent-drag curve. This equation set, established by Kedem and Katchalsky (1958), writes water and solute flows as coupled linear relations: volume flux is driven by hydrostatic and effective osmotic pressure differences, while solute flux combines a diffusive term $P_s \Delta C$ with a convective drag term $(1-\sigma)\bar C J_v$, where $P_s$ is solute permeability and $\bar C$ the mean intramembrane concentration. At $\sigma = 1$ the drag term vanishes and solute crosses only by diffusion; at $\sigma = 0$ solute is carried in full by the water stream and the membrane effectively does not exist for that solute. The curve's slope is exactly $(1-\sigma)\bar C$, and reading selectivity off a slope exemplifies turning an abstract coefficient into a measurable quantity.

$$J_v = L_p S\left[\Delta P - \sigma \Delta \pi\right], \qquad J_s = P_s S\,\Delta C + (1-\sigma)\bar C\, J_v$$

這組方程的臨床意義在於解釋「蛋白質漏出為何自我放大」：發炎使 $\sigma$ 下降，水流拖帶更多白蛋白進入組織間隙，間隙膠體滲透壓上升，有效滲透梯度進一步縮小，濾過再增加，形成正回饋，直到淋巴回流與組織壓上升把它煞住。Deen (2013) 的生物傳輸教材把這類耦合分析推廣到腎小球濾過、藥物傳輸與組織工程支架的營養供應，顯示同一組方程跨越器官與尺度。學生完成挑戰三後，應能回答：為什麼單獨降低 $P_c$ 有時不足以治療通透性水腫，而必須同時修復屏障？

The clinical meaning of these equations is explaining why protein leak self-amplifies: inflammation lowers $\sigma$, water drags more albumin into the interstitium, interstitial oncotic pressure rises, the effective osmotic gradient shrinks further, filtration increases again, and positive feedback runs until lymph return and rising tissue pressure brake it. The biotransport textbook by Deen (2013) extends this coupled analysis to glomerular filtration, drug delivery and nutrient supply in tissue-engineering scaffolds, showing one equation set crossing organs and scales. After completing Challenge 3, students should be able to answer why lowering $P_c$ alone sometimes cannot treat permeability oedema and the barrier itself must be repaired.

```mermaid
pie title 水腫成因貢獻示意 Illustrative oedema contributors
    "靜水壓上升 Raised hydrostatic pressure" : 35
    "膠體滲透壓下降 Fallen oncotic pressure" : 25
    "通透性上升 Raised permeability" : 30
    "淋巴阻塞 Lymphatic obstruction" : 10
```

上圖僅為教學示意比例，並非流行病學統計，標籤已註明示意性質；任何市場或臨床占比若要引用，必須附年份與來源，否則應標示未驗證——這是本章處理所有數字的共同紀律。回到方法論：四個練習與三個延伸挑戰構成一條完整的學習階梯，從單一梯度、到守恆與暫態、到壓力平衡、到供應—需求幾何、最後到耦合傳輸；每一級都重用上一級的語言。學生若能在不看筆記的情況下，從守恆方程出發重建四個模型，便真正掌握了本章。

The chart above is an illustrative teaching proportion, not epidemiological statistics, and is labelled as such; any market or clinical share that is cited must carry a year and source or be marked unverified — the common discipline this chapter applies to every number. Returning to method: the four exercises and three extension challenges form a complete learning ladder, from a single gradient, to conservation and transients, to pressure balance, to supply–demand geometry, and finally to coupled transport, each rung reusing the previous rung's language. A student who can rebuild all four models from the conservation equation without notes has genuinely mastered this chapter.

## 十道深度問題 / Ten Deep Questions

深度問題一：為什麼穩態擴散剖面是直線，而有均勻消耗時剖面彎曲？兩者的通量隨位置如何變化？

Deep Question 1: Why is the steady diffusion profile a straight line while uniform consumption bends it, and how does flux vary with position in each case?

深度問題二：組織厚度由 0.5 mm 增至 1.0 mm，氧氣、葡萄糖、白蛋白的特徵擴散時間各變為多少？哪一種分子先成為瓶頸？

Deep Question 2: If tissue thickness grows from 0.5 mm to 1.0 mm, what do the characteristic diffusion times of oxygen, glucose and albumin become, and which molecule bottlenecks first?

深度問題三：顯式差分中把 $N$ 由 50 加密至 500 而 $\Delta t$ 不變，會發生什麼？穩定上限如何變化，總計算量如何變化？

Deep Question 3: In the explicit scheme, what happens if $N$ is refined from 50 to 500 at unchanged $\Delta t$, how does the stability ceiling move, and how does total cost scale?

深度問題四：原解析解漏掉穩態線性項時，長時間極限與邊界值各錯在哪裡？如何用三個檢查抓出這個錯誤？

Deep Question 4: When the original analytical solution omits the steady linear term, where exactly do its long-time limit and boundary values fail, and which three checks expose the error?

深度問題五：用基線參數計算動脈端、靜脈端與平均淨驅動力，並解釋為什麼經典模型仍預測淨濾過而非完全平衡。

Deep Question 5: Using the baseline parameters, compute arteriolar, venular and mean net driving pressures, and explain why the classical model still predicts net filtration rather than perfect balance.

深度問題六：發炎情境在原程式碼中為何與正常等高？修正時應同時改哪兩個參數，生理理由各是什麼？

Deep Question 6: Why does the inflammation scenario equal normal in the original code, and which two parameters should a correction change together, with what physiological reasons?

深度問題七：修訂版 Starling 原理如何改變對靜脈輸注白蛋白效果的預測？糖萼在其中扮演什麼角色？

Deep Question 7: How does the revised Starling principle change predictions about intravenous albumin, and what role does the glycocalyx play?

深度問題八：Krogh 公式原版的三重錯誤各是什麼？正確方程的對數項在物理上代表什麼，外緣斜率為何必須為零？

Deep Question 8: What are the three errors in the original Krogh formula, what does the logarithmic term represent physically, and why must the rim slope be zero?

深度問題九：最大運動時代謝增至二十倍，為什麼單靠毛細血管氧分壓由 40 升至 80 mmHg 不足以保護組織外緣？毛細血管徵召如何補救？

Deep Question 9: At maximal exercise metabolism rises twentyfold; why is raising capillary oxygen pressure from 40 to 80 mmHg alone insufficient to protect the tissue rim, and how does capillary recruitment rescue it?

深度問題十：溶劑拖曳曲線的斜率如何讀出反射係數？為什麼蛋白質漏出會自我放大，煞車機制又是什麼？

Deep Question 10: How is the reflection coefficient read from the solvent-drag curve's slope, why does protein leak self-amplify, and what brakes it?

## 詳解 / Detailed Solutions

### 詳解 1 / Solution 1

無反應穩態時守恆方程給出 $dJ/dx = 0$，通量處處相同；由 $J = -D\,dC/dx$ 且 $D$ 為常數，梯度處處相同，剖面必為直線。加入均勻消耗 $R = -\dot M_v$ 後，$dJ/dx = -\dot M_v$，通量沿 $x$ 線性遞減——沿途不斷有分子被吃掉，剩下的越來越少——梯度隨之變淺，剖面彎曲成拋物線型。Krogh 圓柱是圓柱座標版本：通量還受面積隨半徑增大的幾何效應影響，於是多出對數項。判斷剖面形狀的通用方法是先問「通量守恆嗎」，再問「幾何面積變嗎」，兩問答完，形狀自現。

At steady state without reaction, conservation gives $dJ/dx = 0$, so flux is everywhere equal; with $J = -D\,dC/dx$ and constant $D$, the gradient is everywhere equal and the profile must be straight. Adding uniform consumption $R = -\dot M_v$ gives $dJ/dx = -\dot M_v$, so flux falls linearly with $x$ — molecules are eaten along the way and fewer remain — the gradient shallows, and the profile bends into a parabola. The Krogh cylinder is the cylindrical version, where area growing with radius adds the logarithmic term. The general method for predicting profile shape is to ask first whether flux is conserved and second whether geometric area changes; answer both and the shape follows.

### 詳解 2 / Solution 2

厚度加倍使 $\tau = L^2/D$ 變為四倍：氧氣由 $125$ 秒增至 $500$ 秒，葡萄糖由約 $3731$ 秒增至約 $14925$ 秒（約 $4.1$ 小時），白蛋白由約 $41667$ 秒增至約 $166667$ 秒（約 $46$ 小時）。瓶頸判斷要看生理需求時限：氧氣雖最快，但組織耗氧以秒計，$500$ 秒的補給時間遠慢於消耗，所以氧氣先成為生存瓶頸；白蛋白的 $46$ 小時則解釋了為什麼大分子藥物靠擴散穿透厚組織幾乎不可能，必須靠對流、載體或直接注射。平方律的懲罰對所有分子一視同仁，但後果由需求節奏決定。

Doubling thickness quadruples $\tau = L^2/D$: oxygen rises from $125$ to $500$ seconds, glucose from about $3731$ to about $14925$ seconds (about $4.1$ hours), and albumin from about $41667$ to about $166667$ seconds (about $46$ hours). Bottleneck judgement depends on physiological deadlines: oxygen is fastest, but tissue consumes it in seconds, so a $500$-second supply time is far slower than demand and oxygen bottlenecks survival first; albumin's $46$ hours explain why large-molecule drugs essentially cannot penetrate thick tissue by diffusion and need convection, carriers or direct injection. The square law punishes all molecules equally, but consequences are set by the tempo of demand.

### 詳解 3 / Solution 3

$N$ 由 $50$ 增至 $500$ 使 $\Delta x$ 縮小十倍，穩定上限 $\Delta t \le \Delta x^2/(2D)$ 縮小一百倍，由 $0.025$ 秒降至 $0.00025$ 秒；若 $\Delta t$ 維持 $0.02$ 秒，$r = D\Delta t/\Delta x^2 = 40$，遠超 $0.5$，最高頻模式每步放大數十倍，解在數步內振盪爆炸、出現負濃度與天文數字。改用合規步長後，步數增一百倍、每步格點增十倍，總運算量增約一千倍。這正是隱式與 Crank–Nicolson 方案存在的理由：它們把穩定性與步長解耦，讓精度而非穩定性決定步長。延伸挑戰一的大步長比較應同時報告誤差，證明「不爆炸」不等於「準確」。

Refining $N$ from $50$ to $500$ shrinks $\Delta x$ tenfold and the stability ceiling $\Delta t \le \Delta x^2/(2D)$ a hundredfold, from $0.025$ to $0.00025$ seconds; keeping $\Delta t = 0.02$ seconds gives $r = D\Delta t/\Delta x^2 = 40$, far above $0.5$, so the highest-frequency mode amplifies dozens of times per step and the solution oscillates, explodes, and produces negative concentrations and astronomical numbers within a few steps. With a compliant step, step count rises a hundredfold and points per step tenfold, so total work rises roughly a thousandfold. This is exactly why implicit and Crank–Nicolson schemes exist: they decouple stability from step size and let accuracy, not stability, choose the step. Challenge 1's large-step comparison should also report error, proving that "does not explode" is not "is accurate".

### 詳解 4 / Solution 4

漏掉穩態項的級數在 $t \to \infty$ 時每項指數衰減至零，整體趨向零，預測整片組織濃度歸零，與邊界條件 $C(0,t)=1$ 矛盾；且在 $x=0$ 處正弦項恆為零，無法表示表面濃度 $1$。三個檢查是：長時間極限應回到已知穩態直線；邊界點代入應恆等於給定值；初始時刻級數應重建初始條件。正確解 $C = 1 - x/L - \sum (2/n\pi)\sin(n\pi x/L)\exp(-D(n\pi/L)^2 t)$ 三項全過。這個錯誤的教學價值在於示範「程式能跑、圖很平滑」與「物理正確」之間毫無必然關係，驗證必須針對極限與邊界，而非圖形美觀。

A series missing the steady term decays term by term to zero as $t \to \infty$, predicting the whole slab empties, contradicting the boundary condition $C(0,t)=1$; and at $x=0$ every sine term vanishes, so it can never represent the surface value $1$. The three checks are: the long-time limit must return the known steady straight line; boundary points substituted in must identically equal the prescribed values; and at the initial instant the series must rebuild the initial condition. The correct solution $C = 1 - x/L - \sum (2/n\pi)\sin(n\pi x/L)\exp(-D(n\pi/L)^2 t)$ passes all three. The error's teaching value is demonstrating that "the code runs and the plot is smooth" has no necessary connection to "the physics is right"; verification must target limits and boundaries, not graphical beauty.

### 詳解 5 / Solution 5

動脈端：$(35-(-2)) - 0.95(25-2) = 37 - 21.85 = 15.15$ mmHg 向外；靜脈端：$(15-(-2)) - 21.85 = -4.85$ mmHg 向內；沿毛細血管線性平均約 $(15.15-4.85)/2 = 5.15$ mmHg 淨向外。經典模型不預測完全平衡，因為靜水壓沿程下降的幅度（$20$ mmHg）與滲透梯度並不恰好對稱，平均驅動力仍為正，剩餘濾出液由淋巴帶走；事實上全身每日濾出量以公升計、幾乎全靠淋巴回流，這是正常生理而非故障。修訂版原理更進一步：有效滲透梯度由糖萼下空間決定、比經典值更小，連靜脈端再吸收都大多不存在，淋巴的角色從配角升為主角。

Arteriolar end: $(35-(-2)) - 0.95(25-2) = 37 - 21.85 = 15.15$ mmHg outward; venular end: $(15-(-2)) - 21.85 = -4.85$ mmHg inward; the linear average along the capillary is about $(15.15-4.85)/2 = 5.15$ mmHg net outward. The classical model does not predict perfect balance because the $20$ mmHg hydrostatic fall along the vessel is not exactly symmetric against the osmotic gradient, the mean driving pressure stays positive, and lymph carries away the remainder; indeed whole-body filtration is measured in litres per day, almost all returned by lymph, which is normal physiology rather than failure. The revised principle goes further: the effective osmotic gradient is set beneath the glycocalyx and is smaller than the classical value, so even venular reabsorption mostly vanishes and lymph moves from supporting actor to lead.

### 詳解 6 / Solution 6

原情境字典中「發炎」的 $P_c$ 兩端與 $\pi_c$ 與「正常」逐字相同，而迴圈呼叫 Starling 函數時傳入的永遠是全域 $L_p$ 與 $\sigma$，情境字典根本沒有 $L_p$ 欄位，所以計算結果必然相同、柱高必然相等。修正應同時提高 $L_p$（水力通透性上升，內皮間隙擴大）並降低 $\sigma$（篩選失效，白蛋白漏出），例如 $L_p$ 乘三、$\sigma$ 由 $0.95$ 降至 $0.7$；兩者同向放大濾過且互相強化，因為 $\sigma$ 下降同時削弱滲透防線。只改其一會低估通透性水腫，這也是原「敗血症」情境標籤與機制不符的原因：敗血症的核心正是屏障破壞，而非單純壓力與白蛋白的組合。

In the original scenario dictionary, "inflammation" has $P_c$ at both ends and $\pi_c$ identical to "normal", and the loop always passes the global $L_p$ and $\sigma$ into the Starling function because the dictionary has no $L_p$ field at all, so results and bar heights must be identical. A correction should simultaneously raise $L_p$, as hydraulic permeability increases and endothelial gaps widen, and lower $\sigma$, as sieving fails and albumin leaks, for example tripling $L_p$ with $\sigma$ falling from $0.95$ to $0.7$; the two amplify filtration in the same direction and reinforce each other because falling $\sigma$ also weakens the osmotic defence. Changing only one underestimates permeability oedema, which is also why the original "sepsis" label mismatches its mechanism: sepsis is defined by barrier failure, not merely a combination of pressure and albumin.

### 詳解 7 / Solution 7

經典圖景預測輸注白蛋白提高 $\pi_c$ 後，能把組織液持續吸回血管，效果與劑量成正比。修訂版原理指出，決定梯度的是糖萼下方近乎無蛋白空間的 $\pi_g$；輸注白蛋白雖短暫提高血漿滲透壓，但只要濾過減慢，糖萼下蛋白濃度隨即回升、梯度重新縮小，再吸收自動熄火，所以效果短暫且自我設限。糖萼的角色是分子篩與梯度發生器：它把蛋白擋在管腔側、在其下方維持低蛋白微環境；敗血症與高血糖等因素使糖萼脫落時，這套機制整體失效，輸注的白蛋白更容易漏出。臨床啟示是輸液與白蛋白應以灌流目標滴定，而非期待它們「抽乾」組織。

The classical picture predicts that infused albumin, by raising $\pi_c$, can continuously suck tissue fluid back into vessels in proportion to dose. The revised principle notes that the gradient is set by $\pi_g$ in the nearly protein-free space beneath the glycocalyx; infused albumin briefly raises plasma oncotic pressure, but as soon as filtration slows, protein concentration beneath the glycocalyx climbs back, the gradient shrinks again, and reabsorption switches itself off, so the effect is transient and self-limiting. The glycocalyx acts as molecular sieve and gradient generator, holding protein on the luminal side and maintaining a low-protein microenvironment beneath it; when sepsis, hyperglycaemia and other insults shed the glycocalyx, the whole mechanism fails and infused albumin leaks more readily. The clinical implication is to titrate fluids and albumin to perfusion goals rather than expecting them to "drain" tissue.

### 詳解 8 / Solution 8

三重錯誤是：時間單位未統一（$\dot M$ 每分鐘對 $D$ 每秒，差六十倍）、質量與體積單位未統一（$\alpha$ 每 100 克對公式所需的每單位體積，差一百倍量級）、幾何與邊界錯誤（拋物線剖面漏掉對數項，外緣斜率不為零）。對數項的物理意義是圓柱幾何中通量面積隨半徑增大：同樣的總氧流穿過越大的圓柱面，單位面積通量越小，所需梯度越淺，積分後自然出現 $\ln r$。外緣斜率必須為零，因為相鄰毛細血管的供應領地在此相接，對稱性禁止氧氣跨界偷流；斜率非零等於宣稱氧氣能從鄰居領地淨流入，違反均勻假設本身。修正後必須先把 $\dot M$ 換算為每單位體積每秒、$\alpha$ 換算為每單位體積每 mmHg，再代入 Krogh–Erlang 方程。

The three errors are unreconciled time units, with $\dot M$ per minute against $D$ per second, a sixtyfold discrepancy; unreconciled mass and volume units, with $\alpha$ per 100 g against the per-unit-volume the formula needs, roughly a hundredfold discrepancy; and geometry and boundary error, with a parabolic profile omitting the logarithmic term and leaving non-zero rim slope. The logarithm's physical meaning is that flux area grows with radius in cylindrical geometry: the same total oxygen flow crossing a larger cylindrical surface means smaller flux per area and a shallower required gradient, and integrating produces $\ln r$ naturally. Rim slope must be zero because neighbouring capillaries' supply territories meet there and symmetry forbids net oxygen stealing across the border; non-zero slope claims oxygen flows in from the neighbour's territory, violating the uniformity assumption itself. After correction, $\dot M$ must be converted to per unit volume per second and $\alpha$ to per unit volume per mmHg before entering the Krogh–Erlang equation.

### 詳解 9 / Solution 9

Krogh–Erlang 方程中氧分壓下降量正比於 $\dot M R_t^2/(D\alpha)$：代謝增二十倍，下降量增二十倍，由靜息數 mmHg 變成數十至上百 mmHg；而 $P_{cap}$ 由 $40$ 升至 $80$ mmHg 只多給 $40$ mmHg 的起點，算術上追不上二十倍的下降，外緣必然跌破 $10$ mmHg 閾值甚至歸零。毛細血管徵召把原本關閉的毛細血管打開，等效 $R_t$ 縮小；因下降量正比於 $R_t^2$，$R_t$ 減半使下降量變四分之一，效果遠勝提高起點壓力。這解釋了運動時肌肉血流增加與毛細血管徵召缺一不可，也解釋了毛細血管稀疏（rarefaction）為何是糖尿病與高血壓組織缺氧的結構性原因：平方律同時懲罰距離與獎勵密度。

In the Krogh–Erlang equation the oxygen-pressure fall is proportional to $\dot M R_t^2/(D\alpha)$: twentyfold metabolism means a twentyfold fall, from a few mmHg at rest to tens or over a hundred mmHg, while raising $P_{cap}$ from $40$ to $80$ mmHg adds only $40$ mmHg of starting point, arithmetically unable to chase a twentyfold fall, so the rim must breach the $10$ mmHg threshold or reach zero. Capillary recruitment opens previously closed capillaries and shrinks effective $R_t$; because the fall scales with $R_t^2$, halving $R_t$ quarters the fall, far more powerful than raising starting pressure. This explains why exercising muscle needs both increased flow and recruitment, and why capillary rarefaction is a structural cause of tissue hypoxia in diabetes and hypertension: the square law simultaneously punishes distance and rewards density.

### 詳解 10 / Solution 10

Kedem–Katchalsky 方程 $J_s = P_s S\Delta C + (1-\sigma)\bar C J_v$ 在固定 $\Delta C$ 下對 $J_v$ 作圖是直線，截距為純擴散項、斜率為 $(1-\sigma)\bar C$；量出斜率、除以 $\bar C$、再以一減之，即得 $\sigma$。$\sigma$ 接近一時曲線平坦，水流再大也拖不動溶質；$\sigma$ 接近零時斜率最大，溶質與水流鎖步。蛋白質漏出自我放大是因為 $\sigma$ 下降使白蛋白被拖入間隙、間隙滲透壓上升、有效梯度縮小、濾過增加、拖曳再增加。煞車機制有三：組織液壓隨累積上升而反推、淋巴流量隨壓力增加而加速帶走蛋白與水分、以及間隙蛋白被沖淡的洗出效應；三者即水腫安全因子，耗盡後才出現臨床水腫。

The Kedem–Katchalsky equation $J_s = P_s S\Delta C + (1-\sigma)\bar C J_v$, plotted against $J_v$ at fixed $\Delta C$, is a straight line whose intercept is the pure diffusion term and whose slope is $(1-\sigma)\bar C$; measuring the slope, dividing by $\bar C$ and subtracting from one yields $\sigma$. Near $\sigma = 1$ the curve is flat and no water flow drags the solute; near $\sigma = 0$ the slope is maximal and solute marches in lockstep with water. Protein leak self-amplifies because falling $\sigma$ lets albumin be dragged into the interstitium, interstitial oncotic pressure rises, the effective gradient shrinks, filtration grows, and drag grows again. Three brakes oppose it: interstitial pressure rises with accumulation and pushes back, lymph flow accelerates with pressure and carries away protein and water, and washdown dilutes interstitial protein; together these are the oedema safety factors, and clinical oedema appears only when they are exhausted.

## 實驗報告清單與延伸挑戰 / Lab Report Checklist and Extension Challenges

實驗報告應包含四張圖與書面答題：穩態擴散圖須標示正確的約 333 倍通量比與歸一化單位；暫態擴散圖須註明模擬至 10 秒尚未達穩態、並以正確解析解驗證；Starling 圖須修正發炎情境參數、刪除無來源的 40 mmHg 閾值線、且不把每單位面積通量外推成荒謬的全身數字；Krogh 圖須先統一單位再以 Krogh–Erlang 方程重算，腫瘤情境須放大組織半徑至間距一半的量級。書面部分回答顯式差分穩定性與 $\tau = L^2/D$ 兩題，並附單位檢查表。

The lab report should contain four figures and written answers: the steady-diffusion figure must label the correct roughly 333-fold flux ratio and normalised units; the transient figure must note that 10 seconds is not yet steady and verify against the correct analytical solution; the Starling figure must fix the inflammation parameters, delete the unsourced 40 mmHg threshold line, and avoid extrapolating per-area flux into absurd whole-body numbers; and the Krogh figure must unify units before recomputing with the Krogh–Erlang equation, enlarging tumour tissue radius to half the intercapillary spacing. The written part answers the explicit-stability and $\tau = L^2/D$ questions with a unit-check table attached.

三個延伸挑戰依序加深：挑戰一實作 Crank–Nicolson 並在大步長下比較穩定與精度，須同時報告誤差而非只看是否爆炸；挑戰二建雙毛細血管模型、找間距 200 μm 腫瘤中點的最差氧分壓，體會均勻假設失效之處；挑戰三實作 Kedem–Katchalsky 方程、掃描 $\sigma$ 由 0 至 1 繪製溶劑拖曳曲線，並由斜率反讀反射係數。完成三者，學生便從執行給定程式進步到設計與審查自己的模型，這正是 BMED4603 生物傳輸單元的真正學習成果。

The three extension challenges deepen in sequence: Challenge 1 implements Crank–Nicolson and compares stability and accuracy at large steps, reporting error rather than merely checking for explosion; Challenge 2 builds a two-capillary model and finds the worst midpoint oxygen pressure in a tumour with 200 μm spacing, feeling where uniformity fails; Challenge 3 implements the Kedem–Katchalsky equations, scans $\sigma$ from 0 to 1 to draw the solvent-drag curve, and reads the reflection coefficient back from its slope. Completing all three moves students from running given code to designing and auditing their own models, which is the real learning outcome of the BMED4603 biotransport unit.

| 任務 Task | 說明 Description | 檔案 File |
|---|---|---|
| Ex 1 | 氧氣、葡萄糖、白蛋白穩態剖面 Steady profiles for O₂, glucose, albumin | `W16_steady_diffusion.png` |
| Ex 2 | 暫態擴散濃度演化 Transient concentration evolution | `W16_transient_diffusion.png` |
| Ex 3 | Starling 力水腫情境 Starling oedema scenarios | `W16_starling_forces.png` |
| Ex 4 | Krogh 氧分壓剖面與臨界半徑 Krogh profiles and critical radius | `W16_krogh_oxygen.png` |
| Written | 顯式穩定性與特徵時間 Explicit stability and characteristic time | 書面報告 Written report |

## 參考文獻 / References

- Fick (1855). On liquid diffusion. *Philosophical Magazine*, 10(63), 30–39.
- Starling (1896). On the absorption of fluids from the connective tissue spaces. *Journal of Physiology*, 19(4), 312–326.
- Einstein (1905). On the motion of small particles suspended in liquids at rest required by the molecular-kinetic theory of heat. *Annalen der Physik*, 17, 549–560.
- Krogh (1919). The number and distribution of capillaries in muscles with calculations of the oxygen pressure head necessary for supplying the tissue. *Journal of Physiology*, 52(6), 409–415.
- Kedem and Katchalsky (1958). Thermodynamic analysis of the permeability of biological membranes to non-electrolytes. *Biochimica et Biophysica Acta*, 27, 229–246.
- Crank (1975). *The Mathematics of Diffusion* (2nd ed.). Oxford University Press.
- Michel (1997). Starling: the formulation of his hypothesis of microvascular fluid exchange and its significance after 100 years. *Experimental Physiology*, 82(1), 1–30.
- Levick and Michel (2010). Microvascular fluid exchange and the revised Starling principle. *Cardiovascular Research*, 87(2), 198–210.
- Deen (2013). *Analysis of Transport Phenomena* (2nd ed.). Oxford University Press.

