# Week 14 Readings — Kinematics, Gait, and Bone Fracture

## 本週定位 Week Identity

- 課程 Course：HKU BMED2600 Biomechanics，Week 14。
- 主題 Theme：人體運動學 kinematics、步態分析 gait analysis、逆向動力學 inverse dynamics、地面反作用力 ground reaction force（GRF）、長骨骨折力學 bone fracture mechanics。
- 文件用途 Purpose：這是 annotated reading guide，不是逐字筆記。每一篇閱讀都標明「讀甚麼、為何讀、讀完要能算甚麼」，讓你把書本章節連到 Lab 2 動作捕捉與 Assignment 2 步態報告。
- 評核對齊 Assessment：BMED2600 Lab 2（Week 14）motion capture analysis of human walking；Assignment 2（Week 16）gait analysis report with joint torque calculations。
- 學習目標 Learning objectives：描述步態週期 stance 約 60%、swing 約 40% 及子期；由標記點軌跡 marker trajectories 計算關節角度；用 Newton-Euler 逆向動力學算關節力矩；分析步行與跑步 GRF；解釋不同載荷下長骨骨折型態。

本週最容易犯的錯誤，是把「角度曲線看起來正常」當成「力學正常」。運動學只描述位置、速度、加速度；動力學才問力與力矩。一個膝關節角度完全正常的病人，可以因為 GRF 向量通過膝軸前方或後方不同，承受完全相反的屈伸力矩。閱讀時請不斷追問三件事：參考系 reference frame 是甚麼？量測誤差有多大？這個量是描述 movement，還是解釋 cause？

## 閱讀地圖 Reading Map

| 優先序 | 文獻 | 本週用途 | 讀完要能做到 |
|---|---|---|---|
| 必讀 1 | Winter 2009, Ch. 1–4 | 運動學基礎、濾波、微分 | 由 marker 座標算角度、角速度 |
| 必讀 2 | Winter 2009, Ch. 5–6 | 逆向動力學 | 由足部向上逐節算踝、膝、髖力矩 |
| 必讀 3 | Perry 2010, Ch. 1–4 | 步態週期與子期 | 標出 initial contact、loading response 等事件 |
| 必讀 4 | Perry 2010, Ch. 5–8 | 步速與步態偏差 | 分辨 primary deviation 與 compensation |
| 必讀 5 | Robertson 2014 | 研究方法、誤差與重複性 | 寫出可重現的 marker 與 filter 設定 |
| 選讀 | Winter 2009, Ch. 7–8 | 肌肉力學、能量轉移 | 解釋 joint power 的正負號 |
| 選讀 | Zatsiorsky 2002 | 人體慣性參數 | 估 segment mass、COM、moment of inertia |
| 選讀 | Kirtley 2006 | 臨床步態分析 | 把曲線連到治療決策 |

建議閱讀次序：先 Perry 2010 建立步態事件的臨床語言，再 Winter 2009 學計算，最後 Robertson 2014 檢查方法是否可信。次序倒轉的人常能背公式，卻不知道 initial contact 在曲線哪一點，報告自然寫不下去。

## 中英對照術語表 Terminology

| 中文 | English | 本週定義 |
|---|---|---|
| 運動學 | kinematics | 不問力，只描述位置、速度、加速度 |
| 動力學 | kinetics | 力、力矩與運動之間的關係 |
| 步態週期 | gait cycle | 同一足兩次 initial contact 之間 |
| 支撐期 | stance phase | 足與地面接觸，步行約佔 60% |
| 擺動期 | swing phase | 足離地前移，步行約佔 40% |
| 雙支撐 | double support | 雙足同時著地，步行特有、跑步沒有 |
| 地面反作用力 | ground reaction force, GRF | 地面作用於足的力向量 |
| 壓力中心 | centre of pressure, COP | GRF 作用點在足底的等效位置 |
| 質心 | centre of mass, COM | 全身或節段質量的加權平均位置 |
| 逆向動力學 | inverse dynamics | 由運動與外力反推淨關節力矩 |
| 淨關節力矩 | net joint moment | 所有肌肉、韌帶、被動組織的合力矩 |
| 關節功率 | joint power | 力矩乘角速度，正為產生、負為吸收 |
| 標記點 | marker | 貼在皮膚或骨突上的反光球 |
| 軟組織偽影 | soft tissue artefact | 皮膚相對骨骼移動造成的誤差 |
| 截斷頻率 | cut-off frequency | 低通濾波保留訊號的上限 |
| 應力 | stress | 單位面積內力，單位 Pa |
| 應變 | strain | 長度變化除以原長，無單位 |
| 彎曲 | bending | 一側拉伸、另一側壓縮 |
| 扭轉 | torsion | 繞長軸扭轉，產生剪應力 |
| 螺旋骨折 | spiral fracture | 扭轉載荷的典型骨折線 |
| 骨重塑 | bone remodelling | 骨因載荷而沉積或吸收的適應 |
| 步長 | step length | 左右足先後著地的距離 |
| 步幅 | stride length | 同一足兩次著地的距離，約兩步 |
| 步頻 | cadence | 每分鐘步數 steps per minute |
| 倒立擺 | inverted pendulum | 步行質心能量交換的簡化模型 |
| 彈簧質量模型 | spring-mass model | 跑步彈性儲能的簡化模型 |

## 5 個核心心智模型

### 模型 1：步態是受控的跌倒 — Inverted Pendulum（Cavagna 1977）

- 學者 Scholar：Cavagna 1977 系統量化步行時動能與勢能的交換。
- 機制 Mechanism：支撐期身體近似繞踝的倒立擺，質心在 midstance 最高、速度最慢，在 double support 最低、速度最快，動能與勢能反相交換，回收率約 60–70%。
- BME 應用 Application：義肢與外骨骼若破壞這個交換，代謝成本立刻上升；評估步態效率先看質心軌跡，而不是先看單一關節。
- 具體數字 Numbers：70 kg 成人步行 1.4 m/s，質心垂直起伏約 4–5 cm，勢能變化約 mgh = 70 × 9.81 × 0.045 ≈ 31 J，每步若無回收需全靠肌肉補回。
- 閱讀連結：Winter 2009 Ch. 7–8 的能量章節；Perry 2010 對 vertical displacement 的描述。

### 模型 2：由遠端向近端逐節求解 — Inverse Dynamics（Winter 2009）

- 學者 Scholar：Winter 2009 把 Newton-Euler 逐節求解整理成步態實驗室的標準流程。
- 機制 Mechanism：足部是唯一同時知道外力 GRF 與運動的節段，所以先算踝，再把踝的反作用力傳到小腿算膝，最後到大腿算髖；次序不可倒轉。
- BME 應用 Application：膝骨關節炎的 knee adduction moment、義肢踝力矩、腦癱兒童的髖力矩，全部來自這條鏈。
- 具體數字 Numbers：GRF 峰值約 1.1 倍體重，70 kg 約 755 N；若 GRF 對膝的力臂為 0.04 m，力矩約 30 N·m，力臂誤差 1 cm 就差 7.6 N·m。
- 閱讀連結：Winter 2009 Ch. 5–6；Zatsiorsky 2002 提供節段慣性參數。

### 模型 3：跑步是彈簧，不是倒立擺 — Spring-Mass（Blickhan 1989）

- 學者 Scholar：Blickhan 1989 提出跑步的彈簧質量模型；Biewener 1988 以袋鼠鼠實驗支持彈性儲能。
- 機制 Mechanism：跑步沒有 double support，反而有 flight phase；質心最低點與速度最低點同時出現，動能與勢能同相，靠肌腱彈性儲能回收。
- BME 應用 Application：碳板跑鞋、義肢跑步刀片 prosthetic blade 都是外加彈簧；設計目標是剛度匹配，而非越硬越好。
- 具體數字 Numbers：跑步 GRF 峰值約 2–3 倍體重，70 kg 可達 1,400–2,100 N，接觸時間約 0.20–0.25 s，遠短於步行的約 0.6 s。
- 閱讀連結：Kram 1990 論跑步能量學；Biewener 1988 論彈性儲能設計。

### 模型 4：骨是活的應變感測器 — Mechanostat（Frost 1987）

- 學者 Scholar：Frost 1987 提出 mechanostat 理論，骨依應變大小決定沉積或吸收。
- 機制 Mechanism：日常應變約 200–2,000 microstrain 維持平衡；長期低於約 200 microstrain 骨量流失，高於約 2,500 microstrain 刺激沉積，接近 10,000 microstrain 則骨折。
- BME 應用 Application：太空人骨流失、臥床病人、植入物 stress shielding、骨折固定後何時負重，全部用同一框架判斷。
- 具體數字 Numbers：皮質骨彈性模量約 17 GPa，抗拉強度約 120–150 MPa，抗壓強度約 170–200 MPa；拉伸永遠比壓縮先失敗。
- 閱讀連結：本週骨折部分；Gardner 1988 的骨重塑數學模型（注意：該文獻細節請以圖書館目錄核實，不要直接抄二手引用）。

### 模型 5：量測鏈決定結論上限 — Measurement Chain（Robertson 2014）

- 學者 Scholar：Robertson 2014 系統整理生物力學研究方法與誤差來源。
- 機制 Mechanism：marker 貼位、皮膚移動、取樣率、濾波截斷頻率、微分放大噪聲，每一環都加誤差；二次微分求加速度時，高頻噪聲被放大到不可用。
- BME 應用 Application：臨床步態報告若不寫 filter 與 marker set，別人無法重現；跨實驗室比較前必須先對齊方法。
- 具體數字 Numbers：步行 marker 訊號主要低於 6 Hz，常用低通 6 Hz；取樣率至少 100 Hz，跑步衝擊需力板 1,000 Hz 以上。
- 閱讀連結：Robertson 2014 全書；Vicon Plug-in Gait 文件（39 markers）。

```mermaid
mindmap
  root((Week 14))
    Kinematics
      Marker trajectories
      Joint angles
      Filtering
    Gait
      Stance 60 percent
      Swing 40 percent
      GRF peaks
    Inverse dynamics
      Ankle first
      Knee second
      Hip last
    Bone
      Bending
      Torsion
      Remodelling
```

## 3 個根本分歧

### 分歧 1：淨關節力矩能否代表單一肌肉力量？

- 正方 Strongest yes：逆向動力學給出可重現的 net joint moment，臨床上足以判斷哪個關節在產生或吸收能量，Winter 2009 的整套流程建立在此。
- 反方 Strongest no：拮抗肌共收縮 co-contraction 互相抵消，淨力矩為零時肌肉可以非常用力；淨力矩低估關節接觸力，對骨關節炎尤其危險。
- 含義 Implication：報告必須寫 net，不要寫 quadriceps force；要估單一肌肉需肌電 EMG 加肌肉骨骼模型，並交代模型假設。

### 分歧 2：步行效率來自倒立擺回收，還是主動蹬地？

- 正方 Pendulum：Cavagna 1977 顯示動能勢能回收約 65%，被動機制解釋大部分節能。
- 反方 Push-off：後續研究指出 double support 期間的蹬地與承重轉換才是代謝成本關鍵，擺模型忽略了步與步之間的轉換損失。
- 含義 Implication：義肢設計只模仿擺動外形不夠，踝蹬地功率 push-off power 才是步速與成本的決定因素。

### 分歧 3：骨適應由峰值應變還是應變率主導？

- 正方 Peak strain：Frost 1987 的 mechanostat 以應變大小分區，簡單且臨床好用。
- 反方 Strain rate and cycles：動物實驗顯示高頻低幅載荷也能促骨形成，靜態載荷幾乎無效，說明骨感測的是動態訊號。
- 含義 Implication：復康處方不能只寫負重多少公斤，還要寫次數、速度與休息間隔；振動平台的證據強弱亦由此判斷。

```mermaid
flowchart TD
  A[Marker data] --> B[Filter 6 Hz]
  B --> C[Joint angles]
  C --> D[Angular velocity]
  E[Force plate GRF] --> F[Inverse dynamics]
  D --> F
  F --> G[Net joint moment]
  G --> H[Joint power]
  H --> I[Clinical decision]
```

## 必讀文獻註解 Annotated Core Readings

### Winter 2009 — Biomechanics and Motor Control of Human Movement

- 書目：Winter, D.A. (2009) *Biomechanics and Motor Control of Human Movement*, 4th ed., John Wiley & Sons. ISBN 978-0470398180。
- Ch. 1–4 運動學：座標系、角度定義、微分與濾波。重點不是公式，而是「為何微分前必須濾波」。
- Ch. 5–6 動力學：free body diagram 與逐節求解。本週計算題幾乎全部出自這裡。
- Ch. 7–8 肌肉與能量：joint power 正負、能量轉移。寫報告討論部分時引用。
- 讀法：每章先看圖，再追公式的每一項對應哪個物理量；看不懂的符號立刻查表，不要跳過。

### Perry 2010 — Gait Analysis

- 書目：Perry, J. & Burnfield, J.M. (2010) *Gait Analysis: Normal and Pathological Function*, 2nd ed., Slack Incorporated. ISBN 978-1556427664。
- Ch. 1–4：gait cycle、stance 與 swing 子期：initial contact、loading response、midstance、terminal stance、pre-swing、initial swing、mid-swing、terminal swing。
- Ch. 5–8：步速變化與 gait deviations。學會分 primary deviation（病因）與 compensation（代償），這是臨床報告最值錢的判斷。
- 數字錨點：正常成人步速約 1.2–1.4 m/s，cadence 約 110–120 steps/min，stride length 約 1.4 m。

### Robertson 2014 — Research Methods in Biomechanics

- 書目：Robertson, D.G.E. et al. (2014) *Research Methods in Biomechanics*, 2nd ed., Human Kinetics. ISBN 978-0736093390。
- 用途：實驗設計、訊號處理、統計與重複性。Lab 2 方法部分直接按此書的檢查清單寫。
- 特別注意：marker placement error 與 soft tissue artefact 是下肢角度誤差的主因，髖旋轉角度尤其不可靠。

### 補充書目 Supplementary Books

- Zatsiorsky, V.M. (2002) *Kinetics of Human Motion*, Human Kinetics. ISBN 978-0736054551。節段質量、質心位置、轉動慣量的來源表。
- Kirtley, C. (2006) *Clinical Gait Analysis: Theory and Practice*, Churchill Livingstone。臨床判讀與報告格式。
- Hay, J.G. (1993) *The Biomechanics of Sports Techniques*, Prentice Hall。運動技術分析的經典，跑步章節與本週 GRF 對照。
- Chao, E.Y. (2003) Objective evaluation of foot and gait disorders, *Clinical Biomechanics*, 18(7), 591–602。足部與步態障礙的客觀評估。

## 關鍵論文註解 Key Papers

1. Pierrynowski 1985 與 Winter 合作，論步行與跑步 GRF 的正規化 normalization。核心教訓：GRF 要除以體重、時間要除以 stance time，否則不同體重與步速的人無法比較。
2. Kram 1990 與 Taylor 在 *Nature* 提出跑步能量學新觀點：成本與支撐期施力時間有關，而非單純距離。DOI 10.1038/346265a0。
3. Biewener 1988 與 Blickhan 研究袋鼠鼠 locomotion 是彈性儲能還是彈簧設計，是 spring-mass 模型的動物證據。
4. 骨重塑數學模型一文原稿標為 Gardner 1988；引用前請在圖書館核實作者與頁碼，這正是 Robertson 2014 強調的引用衛生 citation hygiene，不要把二手書目直接抄進報告。
5. 讀論文的方法：先讀圖表與結論，再回頭看方法；每篇寫三行：問題、方法、一個可引用的數字。

## 線上與實驗室資源 Online and Lab Resources

- Vicon motion capture 文件：Plug-in Gait model，39 markers。Lab 前先背 marker 位置圖，現場貼錯一個點整組數據作廢。
- Bertec FP4090-15 force plate 規格：查取樣率、量程與校準日期，寫進 Lab 2 方法部分。
- GRF 分析背景閱讀：PMC 上的 force plates and GRF analysis 綜述（PMC4373799），適合補圖解。
- 正常步態週期動畫影片：用來對照 Perry 2010 的八個子期，邊看邊喊事件名稱。
- 原稿的 MIT 連結實際指向振動課程、Visual3D 連結已損壞，本版移除錯誤連結；找線上資源時先核對標題與網址是否相符，這也是研究方法的一部分。

```mermaid
sequenceDiagram
  participant S as Subject
  participant C as Cameras
  participant F as Force plate
  participant P as Processing
  S->>C: Walk across lab
  S->>F: Foot strike
  C->>P: Marker trajectories
  F->>P: GRF and COP
  P->>P: Filter and differentiate
  P->>P: Inverse dynamics
```

## 核心公式 Core Equations

關節角度由兩節段向量夾角求得。設大腿向量為 a、小腿向量為 b，膝角 θ 滿足：

$$
\cos\theta = \frac{\mathbf{a}\cdot\mathbf{b}}{|\mathbf{a}|\,|\mathbf{b}|}
$$

變量 Variables：a 與 b 為相鄰節段的單位方向向量，θ 為節段間夾角。例：a 與 b 夾角餘弦為 0.94，則 θ = arccos 0.94 ≈ 20°，接近 loading response 的膝屈曲峰值約 15–20°。注意此法只給大小不給方向，屈伸正負號需靠座標系約定。

逆向動力學的核心是 Newton 第二定律與力矩平衡，對每個節段：

$$
\sum \mathbf{F} = m\,\mathbf{a}_{COM}, \qquad \sum M_{COM} = I\,\alpha
$$

變量 Variables：m 為節段質量，a_COM 為節段質心加速度，I 為轉動慣量，α 為角加速度。例：小腿質量約體重 4.65%，70 kg 人約 3.3 kg；若質心加速度 2 m/s²，慣性力僅 6.6 N，遠小於 GRF 的 755 N，所以步行逆向動力學由 GRF 力臂主導，慣性項是修正項。

關節功率 joint power 為力矩乘角速度：

$$
P = M \cdot \omega
$$

變量 Variables：M 為淨關節力矩（N·m），ω 為關節角速度（rad/s），P 單位 W。例：terminal stance 踝蹬地力矩約 1.5 N·m/kg，70 kg 約 105 N·m，角速度約 3 rad/s，功率約 315 W，是全身最大的功率爆發，解釋為何踝功能喪失時步速大跌。

彎曲應力 bending stress 決定長骨骨折位置：

$$
\sigma = \frac{M\,y}{I}
$$

變量 Variables：M 為彎矩，y 為距中性軸距離，I 為截面二次矩。例：脛骨中段受 100 N·m 彎矩，外徑約 25 mm、皮質厚約 5 mm，估算最大應力約 60–80 MPa，已達抗拉強度一半；應力在外表面最大、中心為零，所以骨折由拉伸側開始。

GRF 正規化 normalization：

$$
F_{norm} = \frac{F_{GRF}}{m\,g}
$$

變量 Variables：F_GRF 為量測力，m 為體質量，g = 9.81 m/s²，結果以倍體重 BW 表示。例：量得垂直 GRF 峰值 800 N，體重 70 kg 即 687 N，正規化為 1.16 BW，符合步行第一峰約 1.1–1.2 BW。

```mermaid
stateDiagram-v2
  [*] --> InitialContact
  InitialContact --> LoadingResponse
  LoadingResponse --> Midstance
  Midstance --> TerminalStance
  TerminalStance --> PreSwing
  PreSwing --> InitialSwing
  InitialSwing --> MidSwing
  MidSwing --> TerminalSwing
  TerminalSwing --> InitialContact
```

## 10 個深度問題

1. 為何步行必有 double support、跑步必有 flight phase？這與 GRF 峰值 1.1 BW 對 2.5 BW 有何因果關係？
2. Marker 座標二次微分求加速度前為何必須低通濾波？截斷頻率太高與太低各造成甚麼臨床誤判？
3. 逆向動力學為何必須由足部開始？若由髖開始，會缺甚麼已知量？
4. 淨關節力矩為零，是否代表肌肉不用力？共收縮如何改變關節接觸力？
5. GRF 向量通過膝軸前方與後方，力矩方向如何反轉？這如何解釋膝過伸 hyperextension 的代償？
6. 倒立擺能量回收率約 65%，剩餘 35% 由誰補回？為何 double support 是代謝成本關鍵？
7. 為何扭轉造成螺旋骨折、彎曲造成橫斷或蝶形骨折？用主應力方向解釋。
8. 皮質骨抗拉弱於抗壓，這如何決定骨折起始側與固定鋼板應放哪一側？
9. 步速加快時 stance 百分比如何變化？為何用百分比正規化時間會掩蓋絕對時間差異？
10. 軟組織偽影對髖旋轉的影響為何遠大於膝屈伸？報告應如何誠實交代？

## Deep Dive 1 步態週期與 GRF 雙峰 Gait Cycle and the Double Bump

正常步行垂直 GRF 是雙峰 double bump：loading response 第一峰約 1.1–1.2 BW，midstance 谷值約 0.7–0.8 BW，terminal stance 第二峰約 1.1–1.2 BW。谷值低於體重，因為質心在 midstance 向上減速、加速度向下，GRF = m(g + a) 小於 mg。跑步只有單峰約 2–3 BW，因為接觸時間短、衝量必須在短時間內支撐全身體重。

Worked example 計算例：70 kg 人步行，谷值 0.75 BW = 515 N，則質心垂直加速度 a = 515/70 − 9.81 = −2.45 m/s²，負號代表向下加速，與倒立擺越過最高點一致。真實案例 Real case：膝骨關節炎病人常削平雙峰、谷值升高，代表不敢承重、質心起伏減少，曲線形狀本身就是診斷線索。

```mermaid
graph LR
  A[Initial contact] --> B[First peak 1.15 BW]
  B --> C[Valley 0.75 BW]
  C --> D[Second peak 1.15 BW]
  D --> E[Toe off]
  E --> F[Swing 40 percent]
```

## Deep Dive 2 濾波與微分 Filtering and Differentiation

Marker 原始座標含高頻噪聲，微分一次放大噪聲、二次放大更甚。步行訊號能量主要低於 6 Hz，故常用四階 Butterworth 低通 6 Hz；力板訊號含衝擊瞬態，截斷約 50 Hz。兩者截斷不一致會在逆向動力學產生假力矩尖峰，這是初學者報告最常見的 artefacts。

Worked example：取樣 100 Hz，座標噪聲振幅 1 mm、頻率 40 Hz，二次微分後加速度噪聲振幅約 (2π×40)² × 0.001 ≈ 63 m/s²，遠大於真實節段加速度數 m/s²；濾波不是美化，是救命。真實案例：Lab 2 若踝力矩曲線在 heel strike 出現巨大尖峰，先查 filter 設定，不要先寫生理討論。

## Deep Dive 3 逆向動力學逐節求解 Segment by Segment

足部 free body diagram：已知 GRF、COP、足重、足質心加速度，未知踝力與踝力矩，兩條方程解兩個未知量。再把踝反作用力反向作用於小腿，加上小腿重量與慣性，解膝；同理到髖。節段參數查 Zatsiorsky 2002：足約 1.45% 體重、小腿 4.65%、大腿 10.0%。

Worked example：terminal stance，GRF 800 N 作用於踝前方 0.12 m，踝力矩約 800 × 0.12 = 96 N·m，即 1.37 N·m/kg，與文獻蹬地力矩約 1.5 N·m/kg 相符。真實案例：腦癱 equinus 步態兒童 COP 過早前移，踝力矩提早升高，治療目標是延遲 COP 前移而非單純拉筋。

## Deep Dive 4 骨折型態與載荷 Fracture Patterns

載荷決定骨折線，因為裂紋沿主拉應力垂直方向擴展。純拉伸：橫斷 fracture；彎曲：拉伸側橫斷、壓縮側蝶形 butterfly fragment；扭轉：最大剪應力沿 45° 螺旋，產生螺旋骨折；軸向壓縮：椎體楔形或脛骨平台塌陷；高速衝擊：粉碎性 comminuted。

Worked example：滑雪扭傷，脛骨受扭矩，螺旋骨折線繞骨幹一圈，提示低能量扭轉而非直接撞擊，病史與影像互相驗證。真實案例：長者跌倒髖部骨折多為股骨頸或轉子間骨折，彎曲加壓縮複合載荷，固定方式依骨折線方向選擇螺釘或髓內釘。

```mermaid
classDiagram
  class Loading {
    +Compression
    +Bending
    +Torsion
    +Tension
  }
  class Fracture {
    +Transverse
    +Butterfly
    +Spiral
    +Comminuted
  }
  Loading --> Fracture
```

## Deep Dive 5 骨重塑與植入物 Bone Remodelling and Implants

Frost 1987 mechanostat 把應變分區：廢用區骨吸收、適應區維持、過載區沉積、病理過載區微損傷累積。植入物若太硬，分擔過多載荷，鄰近骨應變跌入廢用區，產生 stress shielding 與鬆動；太軟則固定不穩、纖維組織長入。

Worked example：鈦合金彈性模量約 110 GPa，皮質骨約 17 GPa，相差約 6.5 倍；同截面下植入物承擔大部分彎矩，骨應變大幅下降，這就是髖柄設計要控制剛度與形狀的原因。真實案例：太空站長期失重，承重骨每月流失約 1–2%，回地球後需數月至數年恢復，是廢用區最極端的自然實驗。

## 詳解 1

步行質心必須全程被支撐，任一時刻至少一足著地，故 double support 必然存在；跑步允許雙足離地，flight phase 換取更長步幅。衝量觀點：一個週期內垂直衝量必須等於體重乘週期時間。步行接觸時間長，平均力接近體重，峰值僅 1.1 BW；跑步接觸約佔週期 40%，平均接觸力須達約 2.5 BW 才能補回 flight 期間的零力，峰值自然 2–3 BW。

## 詳解 2

微分在頻域等於乘以頻率，二次微分乘以頻率平方，高頻噪聲被平方放大。截斷太高：加速度噪聲主導，力矩曲線毛刺，誤判為肌肉痙攣。截斷太低：真實峰值被削平、事件時間延遲，loading response 膝屈曲峰值低估，可能漏診僵膝 stiff knee。正確做法是報告 filter 類型、階數、截斷頻率，並做殘差分析 residual analysis 選頻率。

## 詳解 3

髖部同時連接軀幹與對側下肢，未知量多於方程，無法起步。足部只有 GRF 一個外力且可量測，未知量恰好等於方程數，是整條鏈唯一可解的起點。逐節向上，每節的近端反作用力成為下一節的已知遠端力。誤差亦逐節累積，所以髖力矩永遠比踝力矩不可靠，報告討論要承認這一點。

## 詳解 4

不代表。淨力矩是屈肌與伸肌力矩的代數和；兩者各產生 50 N·m 相反力矩時淨值為零，但關節壓縮力是兩者肌肉力之和，可達數倍體重。共收縮增加關節剛度與穩定性，代價是接觸力與代謝成本上升。膝骨關節炎病人共收縮增加，淨力矩看似正常，軟骨負荷卻更高，這是分歧 1 的臨床後果。

## 詳解 5

力矩等於力乘垂直力臂，方向由 GRF 相對膝軸的位置決定。GRF 通過膝前方，產生伸膝力矩，膝被推向過伸；通過後方，產生屈膝力矩，需股四頭肌抵抗。膝過伸代償常是股四頭肌無力者把 GRF 線移到膝前，借被動結構鎖膝，省力但傷後關節囊。判讀時先畫 GRF 向量，再談肌肉。

## 詳解 6

剩餘能量由肌肉正功補回，主要在 double support 的蹬地與承重轉換：後腳踝蹬地做正功，前腳碰撞做負功，兩者不完全抵消，淨損失決定代謝成本。步幅越長、轉換角度越大，碰撞損失越大；這解釋為何步頻提高、步幅縮短在某些情況下更省力，亦是義肢踝功率設計的理論基礎。

## 詳解 7

扭轉時骨表面處於純剪應力狀態，主拉應力方向與長軸成 45°，裂紋垂直於主拉應力擴展，於是繞骨幹成螺旋。彎曲時拉應力沿長軸，裂紋橫向擴展成橫斷；壓縮側再碎成蝶形塊。骨折線因此是載荷的指紋，法醫與創傷外科都用它反推受傷機制。

## 詳解 8

彎曲時一側拉伸、一側壓縮；皮質骨抗拉約 120–150 MPa、抗壓約 170–200 MPa，拉伸側先裂。鋼板應放在拉伸側 tension side，把拉力轉為壓縮，稱為 tension band principle；放錯側鋼板受彎易斷。股骨外側、尺骨後側的鋼板位置都由此決定。

## 詳解 9

步速加快，stance 百分比下降、swing 百分比上升，double support 縮短直至跑步消失。百分比正規化方便比較曲線形狀，卻掩蓋絕對時間：同為 stance 60%，慢走者是 0.9 s、快走者是 0.55 s，肌肉施力時間與功率完全不同。報告應同時給步速、cadence 與絕對時間，不要只給百分比。

## 詳解 10

髖旋轉由大腿 marker 的相對位置推算，marker 間距短、皮膚移動量相對大，角度誤差可達 5–10°；膝屈伸是矢狀面大角度運動，訊號大、誤差相對小。誠實交代的方法：寫明 marker set、貼位者、filter 設定、重複試次變異，並避免對髖旋轉小差異作強結論。Robertson 2014 的核心精神就是把不確定性寫進報告，而不是藏起來。

## 實驗室與報告清單 Lab and Report Checklist

- [ ] Lab 前背熟 Plug-in Gait 39 markers 位置，兩人互相檢查貼位。
- [ ] 記錄 force plate 型號 Bertec FP4090-15、取樣率、校準狀態。
- [ ] 每名受試者至少 5 次乾淨 foot strike，GRF 與 marker 同步檢查。
- [ ] 處理流程寫明：filter 類型與截斷頻率、事件定義、時間與力正規化。
- [ ] 圖表齊全：關節角度、GRF、淨力矩、關節功率，全部標單位與正負號約定。
- [ ] 討論分開 primary deviation 與 compensation，引用 Perry 2010 與 Winter 2009。
- [ ] 交代限制：soft tissue artefact、節段參數假設、net moment 不等於單一肌肉力。
- [ ] 引用逐條核實作者、年份、頁碼，不抄二手書目。

## 一週閱讀計劃 Seven-Day Plan

| 天 | 閱讀 | 產出 |
|---|---|---|
| Day 1 | Perry 2010 Ch. 1–2 | 八個子期的事件表 |
| Day 2 | Perry 2010 Ch. 3–4 | stance 與 swing 角度速寫 |
| Day 3 | Winter 2009 Ch. 1–2 | 座標系與角度定義筆記 |
| Day 4 | Winter 2009 Ch. 3–4 | 濾波與微分計算練習 |
| Day 5 | Winter 2009 Ch. 5–6 | 踝膝髖逐節 free body diagram |
| Day 6 | Kram 1990 與 Biewener 1988 | 步行對跑步一頁對照 |
| Day 7 | Robertson 2014 精選 | Lab 2 方法與限制清單 |

## 本週一句話總結 Summary

步態分析的藝術，是把 marker 噪聲、GRF 向量與骨的活適應，放進同一條可檢查的計算鏈；讀 Winter 2009 學計算、讀 Perry 2010 學判讀、讀 Robertson 2014 學誠實，三者缺一，報告都站不住。
