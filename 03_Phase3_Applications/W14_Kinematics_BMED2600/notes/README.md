# Week 14 Notes — Kinematics, Gait, and Bone Fracture

> **Course**: BMED2600 — Biomechanics（生物力學）
> **Course**: BMED2600 — Biomechanics.
> **Week**: 14 of 24 | **Phase**: 3 (Core BME Applications，核心生物醫學工程應用)
> **Week**: 14 of 24 | **Phase**: 3 (Core BME Applications).
> **Prerequisites**: Week 13（stress–strain 應力–應變、viscoelasticity 黏彈性）、linear algebra 線性代數、trigonometry 三角學
> **Prerequisites**: Week 13 (stress–strain, viscoelasticity), linear algebra, and trigonometry.
> **CE advantage**: Kinematics 運動學與 inverse dynamics 逆動力學，本質上是 structural dynamics 結構動力學在人體上的延伸：先量度運動，再反推造成運動的力與力矩。
> **CE advantage**: Kinematics and inverse dynamics are essentially an extension of structural dynamics to the human body: first measure the motion, then work backwards to infer the forces and moments that caused the motion.

本週要回答三個連貫問題：第一，人體怎樣移動（kinematics）？第二，關節與肌肉要付出多大的力矩與功率（kinetics / inverse dynamics）？第三，當外力超過骨骼強度時，骨折形態如何由載荷模式決定（fracture mechanics）？三者共用同一套語言：位置、速度、加速度、力、力矩、能量。臨床上，步態分析 gait analysis 用於腦癱 cerebral palsy 手術規劃、假肢 prosthesis 對線、骨關節炎 osteoarthritis 載荷評估；骨折力學則決定鋼板、髓內釘 intramedullary nail 與螺絲的設計。理解本週內容，關鍵不是背誦百分比，而是能由量度數據一步步算出關節力矩，並判斷數字是否合理。

This week answers three connected questions: first, how does the human body move (kinematics)? Second, how much moment and power must the joints and muscles provide (kinetics / inverse dynamics)? Third, when external force exceeds bone strength, how is fracture morphology determined by the loading mode (fracture mechanics)? The three share the same language: position, velocity, acceleration, force, moment, and energy. Clinically, gait analysis is used for cerebral palsy surgical planning, prosthesis alignment, and osteoarthritis load assessment; fracture mechanics determines the design of plates, intramedullary nails, and screws. The key to understanding this week's material is not memorising percentages, but being able to calculate joint moments step by step from measured data and judge whether the numbers are reasonable.


## 中英對照術語表 Terminology

| 中文 | English | 定義要點 |
|---|---|---|
| 運動學 | Kinematics | 只描述運動：位置、速度、加速度，不問成因 |
| 動力學 | Kinetics | 研究造成運動的力與力矩 |
| 逆動力學 | Inverse dynamics | 由量得的運動反推關節力與力矩 |
| 步態週期 | Gait cycle | 同一隻腳兩次首次觸地之間的時間 |
| 支撐相 | Stance phase | 腳接觸地面，約佔週期 60% |
| 擺動相 | Swing phase | 腳離地向前擺，約佔週期 40% |
| 雙支撐 | Double support | 雙腳同時著地，正常步行約 20% |
| 步頻 | Cadence | 每分鐘步數 steps/min |
| 步幅 | Stride length | 同一隻腳兩次觸地距離，約 1.4 m |
| 步長 | Step length | 左右腳觸地距離，約為步幅一半 |
| 地面反作用力 | Ground reaction force, GRF | 地面作用於人體的力 |
| 壓力中心 | Centre of pressure, COP | GRF 合力的作用點 |
| 質心 | Centre of mass, COM | 全身質量等效集中點 |
| 關節力矩 | Joint moment | 淨肌肉、韌帶與被動組織力矩 |
| 關節功率 | Joint power | 力矩乘角速度，正為產生、負為吸收 |
| 迴轉半徑 | Radius of gyration | 描述質量相對轉軸的分散程度 |
| 截面模量 | Section modulus | 抗彎能力指標，越大應力越低 |
| 應力遮蔽 | Stress shielding | 植入物太硬，骨骼卸載而萎縮 |
| 骨痂 | Callus | 二期骨折癒合形成的新生組織橋 |
| 能量回收率 | Energy recovery | 動能與勢能互換而省下的機械功比例 |

## 5 個核心心智模型

### 模型 1：微分階梯 — 位置、速度、加速度與角度量度

**學者**：Winter 1990 系統化了人體運動量度與訊號處理方法。

**Scholar**: Winter (1990) systematised methods for measuring human movement and processing the signals.

**機制 mechanism**：運動學是一條微分階梯。相機以 100–200 Hz 追蹤反光標記 reflective markers 得到位置 $x(t)$，微分一次得速度，再微分得加速度；關節角 $\theta(t)$ 同理得角速度 $\omega$ 與角加速度 $\alpha$。微分會放大噪聲：位置誤差 1 mm、取樣間隔 0.01 s，未濾波的速度噪聲可達約 0.14 m/s 量級，因此必須先低通濾波 low-pass filter，步行常用截止頻率 6 Hz 左右。

**Mechanism**: Kinematics is a differentiation ladder. Cameras track reflective markers at 100–200 Hz to obtain position $x(t)$; differentiating once gives velocity, and differentiating again gives acceleration; joint angle $\theta(t)$ likewise gives angular velocity $\omega$ and angular acceleration $\alpha$. Differentiation amplifies noise: with a position error of 1 mm and a sampling interval of 0.01 s, unfiltered velocity noise can reach the order of about 0.14 m/s, so low-pass filtering must be applied first, with a cut-off frequency of around 6 Hz commonly used for walking.

**BME 應用**：動作捕捉 motion capture 用於假肢對線、運動損傷篩查、外骨骼 exoskeleton 控制；慣性感測器 IMU 則把同一階梯搬到日常環境。

**BME application**: Motion capture is used for prosthesis alignment, sports-injury screening, and exoskeleton control; inertial measurement units (IMUs) move the same ladder into everyday environments.

**具體數字**：正常步速約 1.4 m/s，步頻約 110 steps/min，步幅約 1.4 m；慢走 0.8 m/s、快走 1.8 m/s、跑步 5.0 m/s 時步頻可達約 180 steps/min。膝關節擺動期峰值屈曲約 60°，角速度可達 300–500 °/s。

**Specific numbers**: Normal walking speed is about 1.4 m/s, cadence about 110 steps/min, and stride length about 1.4 m; at a slow walk of 0.8 m/s, a brisk walk of 1.8 m/s, and running at 5.0 m/s, cadence can reach about 180 steps/min. Peak knee flexion during swing is about 60°, and angular velocity can reach 300–500 °/s.


### 模型 2：步態週期 — 把連續運動切成可比較的相位

**學者**：Perry 1992 以 Rancho Los Amigos 系統定義八個步態分期；Kadaba 1990 驗證了常用標記集的可重複性。

**Scholars**: Perry (1992) defined eight gait phases using the Rancho Los Amigos system; Kadaba (1990) validated the repeatability of commonly used marker sets.

**機制 mechanism**：以同一隻腳首次觸地 initial contact 為 0%，下一次觸地為 100%。支撐相約 0–62%，包括 loading response 載荷反應、mid-stance 中期支撐、terminal stance 末期支撐、pre-swing 擺動前期；擺動相約 62–100%，包括 initial、mid、terminal swing。雙支撐約佔 20%，速度越快越短；跑步時雙支撐消失，取而代之是雙腳離地的 flight phase 騰空相。

**Mechanism**: Initial contact of the same foot is taken as 0% and the next contact as 100%. Stance phase is about 0–62%, comprising loading response, mid-stance, terminal stance, and pre-swing; swing phase is about 62–100%, comprising initial, mid, and terminal swing. Double support accounts for about 20% and shortens as speed increases; in running, double support disappears and is replaced by a flight phase in which both feet are off the ground.

**BME 應用**：腦癱兒童的肌腱延長手術、踝足矯形器 ankle-foot orthosis 調校、術後復康進度，全部以相位百分比作共同語言。

**BME application**: Tendon-lengthening surgery for children with cerebral palsy, ankle-foot orthosis tuning, and postoperative rehabilitation progress all use phase percentages as a common language.

**具體數字**：正常成人步態週期約 1.09 s（步頻 110 steps/min）；單支撐約 40%，雙支撐兩段各約 10%；步寬 step width 約 8–12 cm，步長左右不對稱超過約 10% 提示單側病理。

**Specific numbers**: A normal adult gait cycle is about 1.09 s (cadence 110 steps/min); single support is about 40%, and the two periods of double support are each about 10%; step width is about 8–12 cm, and left–right step-length asymmetry exceeding about 10% suggests unilateral pathology.


### 模型 3：逆動力學 — 由運動反推關節力矩

**學者**：Elftman 1939 開創以節段自由體圖計算關節力的先河；Winter 2009 彙整節段慣性參數表。

**Scholars**: Elftman (1939) pioneered calculating joint forces using segment free-body diagrams; Winter (2009) compiled tables of segment inertial parameters.

**機制 mechanism**：把腳、小腿、大腿視為剛體節段 rigid segments。已知 GRF 與 COP（測力台 force plate）、節段加速度與角加速度、節段質量與轉動慣量，便可由遠端向近端逐段套用 Newton–Euler 方程：先解踝關節，再解膝關節，最後解髖關節。所得是淨關節力矩 net joint moment，不能直接分辨是哪一塊肌肉出力，拮抗肌共收縮 co-contraction 會被低估。

**Mechanism**: Treat the foot, shank, and thigh as rigid segments. Given the GRF and COP (from a force plate), segment acceleration and angular acceleration, and segment mass and moment of inertia, the Newton–Euler equations can be applied segment by segment from distal to proximal: solve the ankle joint first, then the knee joint, and finally the hip joint. The result is the net joint moment, which cannot directly distinguish which muscle is producing force, so antagonist co-contraction will be underestimated.

**BME 應用**：人工膝關節載荷設計、外骨骼輔助力矩大小、跑者髕股關節 patellofemoral joint 壓力估算。

**BME application**: Load design for artificial knee joints, sizing of exoskeleton assistive moments, and estimation of patellofemoral joint pressure in runners.

**具體數字**：以體重百分比計，足部質量約 1.4%、小腿約 4.3%、大腿約 10.0%（de Leva 1996 修正值）；正常步行踝蹠屈力矩峰值約 1.5 N·m/kg，膝伸展力矩約 0.5 N·m/kg，髖伸展力矩約 0.8 N·m/kg。

**Specific numbers**: As percentages of body weight, foot mass is about 1.4%, shank mass about 4.3%, and thigh mass about 10.0% (de Leva (1996) revised values); in normal walking, peak ankle plantarflexion moment is about 1.5 N·m/kg, knee extension moment about 0.5 N·m/kg, and hip extension moment about 0.8 N·m/kg.


### 模型 4：倒單擺與能量回收 — 步行為何省力

**學者**：Cavagna 1963 證明步行時動能與勢能反相振盪；Kuo 2005 以倒單擺模型推導步態轉換的功。

**Scholars**: Cavagna (1963) proved that kinetic and potential energy oscillate out of phase during walking; Kuo (2005) used the inverted-pendulum model to derive the work of gait transitions.

**機制 mechanism**：支撐相中身體像倒單擺 inverted pendulum 越過站立腳：中期支撐時質心最高、速度最慢，勢能最大、動能最小；雙支撐時質心最低、速度最快，兩者互換。互換越完整，肌肉要補做的正功越少。跑步則相反，動能與勢能同相，靠肌腱彈性像彈簧 spring-mass 系統儲能。

**Mechanism**: During stance, the body passes over the standing foot like an inverted pendulum: at mid-stance the centre of mass is highest and slowest, so potential energy is maximal and kinetic energy minimal; during double support the centre of mass is lowest and fastest, and the two exchange. The more complete the exchange, the less positive work the muscles must add. Running is the opposite: kinetic and potential energy are in phase, and tendon elasticity stores energy like a spring-mass system.

**BME 應用**：儲能回彈假腳 energy-storing prosthetic foot、踝部外骨骼輔助時機、鞋底剛度設計。

**BME application**: Energy-storing prosthetic feet, timing of ankle exoskeleton assistance, and shoe-sole stiffness design.

**具體數字**：正常步行能量回收率約 60–70%，質心垂直位移約 ±2–3 cm、側向約 ±2–3 cm；步行代謝成本約 3.3 J/(kg·m)（約 0.16 mL O₂/(kg·m) 量級，視速度而定），小腿截肢者使用傳統 SACH 假腳時成本可高出約 10–20%。

**Specific numbers**: Energy recovery in normal walking is about 60–70%, centre-of-mass vertical displacement is about ±2–3 cm and lateral displacement about ±2–3 cm; the metabolic cost of walking is about 3.3 J/(kg·m) (on the order of about 0.16 mL O₂/(kg·m), depending on speed), and for transtibial amputees using a traditional SACH prosthetic foot the cost can be about 10–20% higher.


### 模型 5：載荷模式決定骨折形態

**學者**：Perren 1979 提出骨折癒合的應變理論 strain theory；Ruedi 2000 總結 AO 骨折固定原則。

**Scholars**: Perren (1979) proposed the strain theory of fracture healing; Ruedi (2000) summarised the AO principles of fracture fixation.

**機制 mechanism**：骨骼在拉伸下最弱、壓縮下最強、剪切居中。彎曲 bending 在凸側產生拉應力，形成橫行骨折 transverse fracture；扭轉 torsion 在與軸成約 45° 平面產生最大拉應力，形成螺旋骨折 spiral fracture；軸向壓縮使椎體前緣楔形塌陷 wedge compression；高能量撞擊造成粉碎骨折 comminuted fracture。看懂骨折線方向，便能反推受傷機制。

**Mechanism**: Bone is weakest in tension, strongest in compression, and intermediate in shear. Bending produces tensile stress on the convex side, forming a transverse fracture; torsion produces maximum tensile stress on a plane at about 45° to the axis, forming a spiral fracture; axial compression causes wedge collapse of the anterior vertebral body (wedge compression); high-energy impact causes a comminuted fracture. Reading the direction of the fracture line allows the injury mechanism to be inferred.

**BME 應用**：鋼板與髓內釘選擇、骨質疏鬆骨折風險有限元分析、固定剛度與癒合方式匹配。

**BME application**: Choosing between plates and intramedullary nails, finite-element analysis of osteoporotic fracture risk, and matching fixation stiffness to the healing mode.

**具體數字**：皮質骨 cortical bone 拉伸強度約 100–130 MPa、壓縮強度約 150–200 MPa、剪切強度約 50–65 MPa、彈性模量約 15–20 GPa；骨折間隙應變低於約 2% 利於直接癒合，2–10% 利於骨痂二期癒合，超過約 10% 容易不癒合。

**Specific numbers**: Cortical bone has a tensile strength of about 100–130 MPa, compressive strength of about 150–200 MPa, shear strength of about 50–65 MPa, and elastic modulus of about 15–20 GPa; fracture-gap strain below about 2% favours direct healing, 2–10% favours secondary healing by callus, and above about 10% non-union is likely.


```mermaid
mindmap
  root((Week 14 Kinematics))
    Motion description
      Position velocity acceleration
      Joint angles
      Gait phases
    Forces
      Ground reaction force
      Inverse dynamics
      Joint power
    Energy
      Inverted pendulum
      Energy recovery
      Metabolic cost
    Fracture
      Bending and torsion
      Fixation stiffness
      Healing strain
```

## 3 個根本分歧

### 分歧 1：量得的運動，還是推算的力？Kinematics vs Kinetics

**正方（運動學優先）**：標記軌跡是直接量度，可重複性高；臨床決策如「膝屈曲不足 20°」可直接對應治療。Kadaba 1990 顯示同一受試者重複量度的關節角標準差多在數度以內。

**For (kinematics first)**: Marker trajectories are direct measurements with high repeatability; clinical decisions such as "knee flexion insufficient by 20°" can map directly onto treatment. Kadaba (1990) showed that the standard deviation of joint angles in repeated measurements of the same subject is mostly within a few degrees.

**反方（動力學優先）**：角度相同不代表載荷相同。兩名患者膝屈曲同為 20°，一人靠股四頭肌離心收縮控制，另一人靠韌帶被動拉緊，關節接觸力可相差一倍；只看角度會誤判軟骨負荷與植入物磨損風險。

**Against (kinetics first)**: The same angle does not mean the same load. Two patients may both have 20° of knee flexion, one controlling it by eccentric quadriceps contraction and the other by passive ligament tension, and their joint contact forces can differ by a factor of two; looking only at angles misjudges cartilage load and implant wear risk.

**含意 implication**：完整步態報告必須同時呈現運動學、動力學與肌電圖 EMG；設計植入物時以力為準，評估功能時以運動為準，兩者不可互相替代。

**Implication**: A complete gait report must present kinematics, kinetics, and electromyography (EMG) together; force is the standard when designing implants, motion is the standard when assessing function, and the two cannot substitute for each other.


### 分歧 2：六個決定因素，還是倒單擺能量模型？

**正方（決定因素學說）**：Saunders 1953 提出骨盆旋轉、骨盆傾斜、支撐期膝屈曲、踝足機制、膝機制、側向骨盆移位六個因素，認為它們平滑質心軌跡、減少垂直位移，從而省能。Inman 1981 將此系統化為臨床教學框架。

**For (the determinants theory)**: Saunders (1953) proposed six factors — pelvic rotation, pelvic tilt, knee flexion during stance, the ankle-foot mechanism, the knee mechanism, and lateral pelvic displacement — holding that they smooth the centre-of-mass trajectory and reduce vertical displacement, thereby saving energy. Inman (1981) systematised this into a clinical teaching framework.

**反方（能量模型）**：Cavagna 1963 的數據顯示省能主因是動能–勢能互換，而非質心軌跡越平越好；後續研究更指出刻意壓平質心軌跡反而增加代謝成本，因為要靠肌肉做額外功去「壓平」。

**Against (the energy model)**: Cavagna (1963) data show that the main reason for energy saving is kinetic–potential energy exchange, not that a flatter centre-of-mass trajectory is better; later research further indicates that deliberately flattening the centre-of-mass trajectory actually increases metabolic cost, because muscles must do extra work to "flatten" it.

**含意 implication**：假肢與外骨骼設計不應盲目追求平滑質心，而應促進擺動互換與雙支撐期的推蹬–碰撞平衡；臨床觀察六因素仍有描述價值，但因果解釋要讓位於能量分析。

**Implication**: Prosthesis and exoskeleton design should not blindly pursue a smooth centre of mass, but should promote pendulum exchange and the push-off–collision balance during double support; clinical observation of the six factors still has descriptive value, but causal explanation must give way to energy analysis.


### 分歧 3：固定要絕對穩定，還是容許微動？Rigid vs Flexible Fixation

**正方（絕對穩定）**：加壓鋼板令骨折端緊密接觸、間隙應變近乎零，骨骼可直接哈弗氏重塑 direct healing，適合關節內骨折要求解剖復位者。Perren 1979 的應變理論為此提供量化依據。

**For (absolute stability)**: A compression plate brings the fracture ends into close contact with gap strain near zero, so bone can undergo direct Haversian remodelling (direct healing), suitable for intra-articular fractures requiring anatomical reduction. Perren (1979) strain theory provides the quantitative basis for this.

**反方（相對穩定）**：髓內釘與橋接鋼板容許軸向微動，刺激骨痂形成 secondary healing，對骨幹骨折癒合更快、手術創傷更小；過硬的鋼板還會造成應力遮蔽，鋼板下骨皮質變薄，拆板後再骨折風險上升。

**Against (relative stability)**: Intramedullary nails and bridging plates allow axial micromotion, stimulating callus formation (secondary healing), so diaphyseal fractures heal faster with less surgical trauma; an overly stiff plate also causes stress shielding, thinning the cortex beneath the plate and raising the risk of refracture after plate removal.

**含意 implication**：選擇不在「硬或軟」本身，而在骨折部位、粉碎程度與軟組織狀況：關節內骨折求絕對穩定，骨幹粉碎骨折求相對穩定，設計指標是間隙應變而非植入物剛度本身。

**Implication**: The choice is not about "hard or soft" itself, but about fracture site, degree of comminution, and soft-tissue condition: intra-articular fractures call for absolute stability, comminuted diaphyseal fractures call for relative stability, and the design criterion is gap strain rather than implant stiffness itself.


## 10 個深度問題

1. 質心垂直位移只有 ±3 cm，為何對代謝成本影響如此大？請以能量數字說明倒單擺互換的作用。
   The centre of mass moves vertically by only ±3 cm, so why is its effect on metabolic cost so large? Use energy numbers to explain the role of inverted-pendulum exchange.
2. 逆動力學為何需要節段質量、質心位置與迴轉半徑？若參數錯了 20%，哪個關節的力矩誤差最大，為甚麼？
   Why does inverse dynamics require segment mass, centre-of-mass position, and radius of gyration? If the parameters are wrong by 20%, which joint's moment error is largest, and why?
3. 老年骨質疏鬆患者跌倒時股骨頸常在頭下 subcapital 位置骨折。哪一側承受拉應力？為何該處最脆弱？
   When elderly patients with osteoporosis fall, the femoral neck often fractures at the subcapital position. Which side bears tensile stress? Why is that location the most vulnerable?
4. 推導步速、步幅與步頻的關係。步頻 110 steps/min、步速 1.4 m/s 時步幅是多少？
   Derive the relationship between walking speed, stride length, and cadence. With a cadence of 110 steps/min and a walking speed of 1.4 m/s, what is the stride length?
5. 能量回收率約 65%，餘下 35% 由甚麼補上？哪些適應或裝置可提高回收率，代價是甚麼？
   Energy recovery is about 65%; what makes up the remaining 35%? What adaptations or devices can raise the recovery rate, and at what cost?
6. 三點彎曲試驗中跨中最大彎矩是多少？骨幹直徑增加 50% 時截面模量增加多少倍？
   In a three-point bending test, what is the maximum bending moment at mid-span? When the shaft diameter increases by 50%, by what factor does the section modulus increase?
7. 步行垂直 GRF 有兩個峰、跑步只有一個峰，為何？峰值量級與受傷風險有何關係？
   The vertical GRF in walking has two peaks while running has only one; why? How are peak magnitudes related to injury risk?
8. 體重 80 kg 者步行時脛股關節壓縮力約 2–3 倍體重，實際是多少牛頓？對軟骨與骨關節炎有何含意？
   For an 80 kg person walking, tibiofemoral joint compressive force is about 2–3 times body weight; how many newtons is that in practice? What are the implications for cartilage and osteoarthritis?
9. 「決定論」與「湧現 emergent」兩種步態觀有何不同？中樞模式產生器 central pattern generator 證據支持哪一邊？
   How do the "deterministic" and "emergent" views of gait differ? Which side does central pattern generator evidence support?
10. 股骨幹橫行骨折用髓內釘與鋼板固定，生物力學上有何取捨？請談載荷分享、應力遮蔽與癒合生物學。
    What are the biomechanical trade-offs of fixing a transverse femoral shaft fracture with an intramedullary nail versus a plate? Discuss load sharing, stress shielding, and healing biology.

## Deep Dive 1：運動學量度與微分噪聲 Kinematics Measurement

中英對照要點：marker 標記、sampling rate 取樣率、low-pass filter 低通濾波、differentiation 微分、joint coordinate system 關節坐標系。臨床步態實驗室通常以 8–12 部紅外線相機、100–200 Hz 取樣，標記貼於骨性標誌；測力台以 1000 Hz 同步記錄 GRF。髖關節中心不能直接貼標記，要由骨盆標記以迴歸方程估計，Bell 1989 的方法誤差可達約 2 cm，這是髖力矩誤差的主要來源之一。

Key bilingual terms: marker, sampling rate, low-pass filter, differentiation, and joint coordinate system. Clinical gait laboratories typically use 8–12 infrared cameras sampling at 100–200 Hz, with markers placed on bony landmarks; force plates record the GRF synchronously at 1000 Hz. The hip joint centre cannot have a marker placed directly on it and must be estimated from pelvic markers using regression equations; the Bell (1989) method can have errors of about 2 cm, which is one of the main sources of hip moment error.


等加速度公式只適用於短時間近似，真正處理數據時用數值微分：

Constant-acceleration formulae apply only as short-time approximations; real data processing uses numerical differentiation:


$$v_i \approx \frac{x_{i+1} - x_{i-1}}{2\Delta t}, \qquad a_i \approx \frac{x_{i+1} - 2x_i + x_{i-1}}{\Delta t^2}$$

變量定義：$x_i$ 為第 $i$ 幀位置（m），$\Delta t$ 為取樣間隔（s）。分母含 $\Delta t^2$，所以加速度對噪聲最敏感。數值例子：取樣 100 Hz 即 $\Delta t = 0.01$ s，位置噪聲 1 mm = 0.001 m 造成加速度噪聲約 $0.001 / 0.01^2 = 10$ m/s²，與重力加速度同量級，完全淹沒真實訊號；因此先以 6 Hz 低通濾波再微分，是 Winter 1990 以來的標準流程。角度同理：

Variable definitions: $x_i$ is the position at frame $i$ (m), and $\Delta t$ is the sampling interval (s). The denominator contains $\Delta t^2$, so acceleration is the most noise-sensitive. Numerical example: sampling at 100 Hz means $\Delta t = 0.01$ s, and position noise of 1 mm = 0.001 m causes acceleration noise of about $0.001 / 0.01^2 = 10$ m/s², the same order of magnitude as gravitational acceleration, completely drowning the real signal; therefore low-pass filtering at 6 Hz before differentiating has been the standard procedure since Winter (1990). Angles are analogous:


$$\omega = \frac{d\theta}{dt}, \qquad \alpha = \frac{d\omega}{dt} = \frac{d^2\theta}{dt^2}$$

$\theta$ 以弧度 rad 計。例子：膝關節由 30° 屈曲至 60° 用時 0.1 s，平均角速度 $= 0.524\ \text{rad} / 0.1\ \text{s} = 5.24$ rad/s（即 300 °/s），與正常擺動期量級吻合。

$\theta$ is measured in radians (rad). Example: if the knee flexes from 30° to 60° in 0.1 s, the mean angular velocity is $= 0.524\ \text{rad} / 0.1\ \text{s} = 5.24$ rad/s (that is, 300 °/s), matching the normal swing-phase order of magnitude.


三維旋轉要用旋轉矩陣或四元數描述，歐拉角 Euler angles 的次序會影響結果，臨床慣用屈伸–內外翻–旋轉的次序解讀。真實案例：假肢對線若在矢狀面偏差超過約 5°，患者步速下降、健側膝載荷上升，電腦化對線正是靠三維運動分析把偏差量化到 1° 以內。

Three-dimensional rotation must be described with rotation matrices or quaternions, and the order of Euler angles affects the result; clinical practice conventionally interprets them in the order flexion–extension, varus–valgus, rotation. Real case: if prosthesis alignment deviates by more than about 5° in the sagittal plane, the patient's walking speed falls and contralateral knee load rises; computerised alignment uses three-dimensional motion analysis precisely to quantify the deviation to within 1°.


```mermaid
flowchart LR
  A[Reflective markers] --> B[Cameras 100 to 200 Hz]
  B --> C[3D marker positions]
  C --> D[Low pass filter 6 Hz]
  D --> E[Differentiate once]
  E --> F[Velocity and angular velocity]
  F --> G[Differentiate again]
  G --> H[Acceleration]
  C --> I[Joint angles]
  I --> J[Clinical gait report]
```

## Deep Dive 2：步態週期與時空參數 Gait Cycle and Spatiotemporal Parameters

中英對照要點：initial contact 首次觸地、loading response 載荷反應、mid-stance 中期支撐、terminal stance 末期支撐、pre-swing 擺動前期、toe-off 離地、cadence 步頻、stride length 步幅。Perry 1992 的八分期把支撐相再細分，方便指出病理出現在哪一期：例如足下垂 foot drop 表現為擺動期踝背屈不足與首次觸地時足尖先著地。

Key bilingual terms: initial contact, loading response, mid-stance, terminal stance, pre-swing, toe-off, cadence, and stride length. Perry (1992) eight phases subdivide stance further, making it easy to identify in which phase pathology appears: for example, foot drop presents as insufficient ankle dorsiflexion during swing and toe-first contact at initial contact.


步速關係推導：一步 step 是步幅的一半，每分鐘步數為步頻，故每秒距離為

Derivation of the speed relationship: one step is half a stride, and the number of steps per minute is the cadence, so the distance per second is


$$v = \frac{\text{stride length} \times \text{cadence}}{120}$$

變量定義：$v$ 步速（m/s），stride length 步幅（m），cadence 步頻（steps/min）；分母 120 = 2 步/步幅 × 60 s/min。例子：步幅 1.53 m、步頻 110 steps/min，得 $v = 1.53 \times 110 / 120 = 1.40$ m/s。步態週期時間 $T = 120 / \text{cadence}$，即 1.09 s。注意原稿若寫 $T = 60/\text{cadence}$ 會少一半，那是每步時間而非每週期時間。

Variable definitions: $v$ is walking speed (m/s), stride length is in m, and cadence is in steps/min; the denominator 120 = 2 steps/stride × 60 s/min. Example: with a stride length of 1.53 m and cadence of 110 steps/min, $v = 1.53 \times 110 / 120 = 1.40$ m/s. Gait-cycle time is $T = 120 / \text{cadence}$, that is, 1.09 s. Note that if the original draft wrote $T = 60/\text{cadence}$ it would be half as large; that is the time per step, not per cycle.


臨床判讀數字：步速低於 0.8 m/s 與社區步行能力受限相關，低於 0.4 m/s 多為家居步行；步頻低於 90 steps/min 提示神經或衰弱問題；步寬超過 15 cm 提示平衡障礙。真實案例：柏金遜症 Parkinson disease 患者步幅縮短至 0.8 m 以下、步頻代償性上升，稱為 festinating gait 慌張步態，跌倒風險顯著增加，復康以視覺提示線 visual cues 拉長步幅而非提高步頻。

Clinical interpretation figures: walking speed below 0.8 m/s is associated with limited community ambulation, and below 0.4 m/s mostly household ambulation; cadence below 90 steps/min suggests neurological or frailty problems; step width exceeding 15 cm suggests balance impairment. Real case: in Parkinson disease, patients' stride length shortens to below 0.8 m while cadence rises compensatorily, known as festinating gait, with markedly increased fall risk; rehabilitation uses visual cues to lengthen stride rather than raise cadence.


```mermaid
stateDiagram-v2
  [*] --> InitialContact
  InitialContact --> LoadingResponse
  LoadingResponse --> MidStance
  MidStance --> TerminalStance
  TerminalStance --> PreSwing
  PreSwing --> InitialSwing
  InitialSwing --> MidSwing
  MidSwing --> TerminalSwing
  TerminalSwing --> InitialContact
```

## Deep Dive 3：逆動力學與關節功率 Inverse Dynamics and Joint Power

中英對照要點：free body diagram 自由體圖、net joint moment 淨關節力矩、joint power 關節功率、concentric 向心收縮、eccentric 離心收縮、moment arm 力臂。每個節段套用兩條方程：

Key bilingual terms: free body diagram, net joint moment, joint power, concentric contraction, eccentric contraction, and moment arm. Each segment obeys two equations:


$$\sum \mathbf{F} = m\mathbf{a}_{COM}, \qquad \sum \mathbf{M} = I\boldsymbol{\alpha} + \boldsymbol{\omega} \times (I\boldsymbol{\omega})$$

變量定義：$\mathbf{F}$ 合外力（N），$m$ 節段質量（kg），$\mathbf{a}_{COM}$ 節段質心加速度（m/s²），$\mathbf{M}$ 合力矩（N·m），$I$ 轉動慣量（kg·m²），$\boldsymbol{\alpha}$ 角加速度（rad/s²）。平面步行分析中叉積項常可忽略，簡化為 $\sum M = I\alpha$。轉動慣量由迴轉半徑求得 $I = m(kL)^2$，$k$ 為迴轉半徑比例、$L$ 為節段長度。

Variable definitions: $\mathbf{F}$ is the resultant external force (N), $m$ is segment mass (kg), $\mathbf{a}_{COM}$ is segment centre-of-mass acceleration (m/s²), $\mathbf{M}$ is the resultant moment (N·m), $I$ is moment of inertia (kg·m²), and $\boldsymbol{\alpha}$ is angular acceleration (rad/s²). In planar gait analysis the cross-product term can often be neglected, simplifying to $\sum M = I\alpha$. Moment of inertia is obtained from the radius of gyration as $I = m(kL)^2$, where $k$ is the radius-of-gyration proportion and $L$ is segment length.


數值例子（踝關節，末期支撐）：體重 80 kg，GRF 約 1.2 倍體重即 942 N，COP 位於踝關節前方 0.12 m，足部重量與慣性相對細小可近似忽略，踝蹠屈淨力矩約 $942 \times 0.12 = 113$ N·m，即 1.41 N·m/kg，與文獻峰值約 1.5 N·m/kg 吻合。關節功率

Numerical example (ankle joint, terminal stance): body weight is 80 kg, the GRF is about 1.2 times body weight, that is, 942 N, the COP lies 0.12 m in front of the ankle joint, and foot weight and inertia are relatively small and can be approximately neglected, so the net ankle plantarflexion moment is about $942 \times 0.12 = 113$ N·m, that is, 1.41 N·m/kg, matching the literature peak of about 1.5 N·m/kg. Joint power is


$$P = M\omega$$

$M$ 力矩（N·m）、$\omega$ 角速度（rad/s）、$P$ 功率（W）。蹠屈力矩 113 N·m、蹠屈角速度約 2.5 rad/s 時，踝功率峰值約 280 W（3.5 W/kg），是步行推進的主要動力來源，稱為 push-off 推蹬。真實案例：Collins 2015 的踝部外骨骼在推蹬期提供輔助力矩，令步行代謝成本下降約 7–14%，證明踝功率是節能干預的最佳切入點。

$M$ is moment (N·m), $\omega$ is angular velocity (rad/s), and $P$ is power (W). With a plantarflexion moment of 113 N·m and plantarflexion angular velocity of about 2.5 rad/s, peak ankle power is about 280 W (3.5 W/kg), the main power source for walking propulsion, known as push-off. Real case: Collins (2015) ankle exoskeleton provided assistive moment during push-off, reducing the metabolic cost of walking by about 7–14%, proving that ankle power is the best entry point for energy-saving intervention.


```mermaid
sequenceDiagram
  participant FP as Force plate
  participant Foot as Foot segment
  participant Shank as Shank segment
  participant Thigh as Thigh segment
  FP->>Foot: GRF and COP
  Foot->>Shank: Ankle force and moment
  Shank->>Thigh: Knee force and moment
  Thigh->>Thigh: Solve hip moment
  Note over Foot,Thigh: Distal to proximal recursion
```

## Deep Dive 4：地面反作用力與能量分析 GRF and Energy Analysis

中英對照要點：braking force 制動力、propulsive force 推進力、centre of pressure 壓力中心、inverted pendulum 倒單擺、energy recovery 能量回收、metabolic cost 代謝成本。垂直 GRF 步行呈雙峰 M 形：載荷反應第一峰約 1.1 倍體重，中期支撐谷值約 0.8 倍，推蹬第二峰約 1.2 倍；前後向 GRF 先制動約 −0.15 倍體重，後推進約 +0.20 倍；內外向僅約 ±0.05 倍。COP 由足跟沿外側足弓前移至前掌與足趾。

Key bilingual terms: braking force, propulsive force, centre of pressure, inverted pendulum, energy recovery, and metabolic cost. The vertical GRF in walking has a double-peaked M shape: the first loading-response peak is about 1.1 times body weight, the mid-stance trough about 0.8 times, and the second push-off peak about 1.2 times; the anteroposterior GRF first brakes at about −0.15 times body weight, then propels at about +0.20 times; the mediolateral component is only about ±0.05 times. The COP moves from the heel along the lateral arch to the forefoot and toes.


質心加速度由牛頓第二定律直接連結 GRF：

Centre-of-mass acceleration is linked directly to the GRF by Newton's second law:


$$\mathbf{a}_{COM} = \frac{\mathbf{F}_{GRF}}{m} + \mathbf{g}$$

變量定義：$\mathbf{F}_{GRF}$ 地面反作用力向量（N），$m$ 全身質量（kg），$\mathbf{g}$ 重力加速度向量（向下 9.81 m/s²）。垂直分量即 $a_z = F_z/m - g$；站立靜止時 $F_z = mg$，加速度為零，公式自洽。積分 $a_z$ 可得質心垂直速度與位移，這是「由測力台反推質心軌跡」的基礎。

Variable definitions: $\mathbf{F}_{GRF}$ is the ground reaction force vector (N), $m$ is whole-body mass (kg), and $\mathbf{g}$ is the gravitational acceleration vector (downward 9.81 m/s²). The vertical component is $a_z = F_z/m - g$; standing still, $F_z = mg$ and acceleration is zero, so the formula is self-consistent. Integrating $a_z$ gives centre-of-mass vertical velocity and displacement, which is the basis for "inferring the centre-of-mass trajectory from a force plate".


機械能與回收率：

Mechanical energy and recovery rate:


$$E = \frac{1}{2}mv_{COM}^2 + mgh_{COM}, \qquad R = \frac{W_f + W_v - W_{ext}}{W_f + W_v} \times 100\%$$

$W_f$ 為前向動能變化所做的功，$W_v$ 為垂直勢能變化所做的功，$W_{ext}$ 為總機械能變化所做的外功。例子：80 kg 者質心升降 0.05 m，勢能變化 $80 \times 9.81 \times 0.05 = 39$ J；若動能反相變化約 35 J 且總能量只變化約 12 J，回收率約 $(39+35-12)/(39+35) \approx 84\%$ 為理想上限，實際量度約 60–70%，差額由肌肉正負功補上。Donelan 2002 指出雙支撐期的推蹬與碰撞 step-to-step transition 是步行耗能關鍵，推蹬不足時碰撞損失急升。真實案例：碳纖維儲能假腳可回彈所儲能量的約 80–90%（裝置層面），令跑步截肢運動員的代謝成本接近健全跑者，引發競技公平爭議。

$W_f$ is the work done by changes in forward kinetic energy, $W_v$ is the work done by changes in vertical potential energy, and $W_{ext}$ is the external work done by changes in total mechanical energy. Example: for an 80 kg person whose centre of mass rises and falls by 0.05 m, the potential-energy change is $80 \times 9.81 \times 0.05 = 39$ J; if kinetic energy changes out of phase by about 35 J and total energy changes by only about 12 J, the recovery rate is about $(39+35-12)/(39+35) \approx 84\%$, an ideal upper limit, while actual measurements are about 60–70%, with the difference made up by positive and negative muscle work. Donelan (2002) pointed out that push-off and collision during double support (the step-to-step transition) are key to walking energy cost, and collision losses rise sharply when push-off is insufficient. Real case: carbon-fibre energy-storing prosthetic feet can return about 80–90% of stored energy (at the device level), bringing amputee runners' metabolic cost close to that of non-amputee runners and sparking debate about competitive fairness.


```mermaid
graph LR
  A[Heel strike KE high] --> B[Mid stance PE high]
  B --> C[Push off KE high]
  C --> D[Next heel strike]
  D --> A
  B --> E[Energy recovery about 65 percent]
  C --> F[Ankle push off work]
```

## Deep Dive 5：長骨骨折力學與固定 Long Bone Fracture Mechanics

中英對照要點：bending 彎曲、torsion 扭轉、section modulus 截面模量、polar moment of inertia 極慣性矩、intramedullary nail 髓內釘、locking plate 鎖定鋼板、stress shielding 應力遮蔽、secondary healing 二期癒合。AO 分類以骨骼編號加形態編碼，如股骨幹 32-A3 為簡單橫行骨折、32-B 為楔形、32-C 為複雜粉碎。

Key bilingual terms: bending, torsion, section modulus, polar moment of inertia, intramedullary nail, locking plate, stress shielding, and secondary healing. The AO classification encodes bone number plus morphology, for example femoral shaft 32-A3 is a simple transverse fracture, 32-B is wedge, and 32-C is complex comminuted.


彎曲應力公式：

The bending-stress formula is:


$$\sigma_{max} = \frac{M_{max}c}{I} = \frac{M_{max}}{Z}, \qquad Z = \frac{\pi d^3}{32}$$

變量定義：$\sigma_{max}$ 最大彎曲應力（Pa），$M_{max}$ 最大彎矩（N·m），$c$ 中性軸至外表面距離（m），$I$ 截面二次矩（m⁴），$Z$ 截面模量（m³），$d$ 實心圓截面直徑（m）。例子：股骨幹近似外徑 28 mm、內徑 16 mm 的空心圓，$Z = \pi(D^4-d^4)/(32D) \approx 1.85 \times 10^{-6}$ m³；跌倒彎矩 150 N·m 產生應力約 81 MPa，接近皮質骨拉伸強度下限，骨質疏鬆令皮質變薄後應力輕易越界。

Variable definitions: $\sigma_{max}$ is maximum bending stress (Pa), $M_{max}$ is maximum bending moment (N·m), $c$ is the distance from the neutral axis to the outer surface (m), $I$ is the second moment of area of the cross-section (m⁴), $Z$ is section modulus (m³), and $d$ is the diameter of a solid circular cross-section (m). Example: approximating the femoral shaft as a hollow circle with outer diameter 28 mm and inner diameter 16 mm, $Z = \pi(D^4-d^4)/(32D) \approx 1.85 \times 10^{-6}$ m³; a fall bending moment of 150 N·m produces stress of about 81 MPa, close to the lower limit of cortical-bone tensile strength, and once osteoporosis thins the cortex the stress easily crosses the boundary.


扭轉剪應力：

Torsional shear stress:


$$\tau_{max} = \frac{Tr}{J}, \qquad J = \frac{\pi(d_o^4 - d_i^4)}{32}$$

$T$ 扭矩（N·m）、$r$ 外半徑（m）、$J$ 極慣性矩（m⁴）。滑雪時固定靴令脛骨受扭，螺旋骨折即由此而來，現代滑雪鞋扣 release binding 的釋放扭矩設定正是按此公式與脛骨強度校準。真實案例：老年髖部骨折一年死亡率約 20–30%，早期手術（24–48 小時內）與載荷分享型髓內釘固定能讓患者盡早負重，是力學與臨床結局直接相連的例子。

$T$ is torque (N·m), $r$ is outer radius (m), and $J$ is polar moment of inertia (m⁴). In skiing, a fixed boot twists the tibia and spiral fractures arise this way; the release-torque settings of modern ski release bindings are calibrated precisely from this formula and tibial strength. Real case: one-year mortality after elderly hip fracture is about 20–30%, and early surgery (within 24–48 hours) with load-sharing intramedullary nail fixation lets patients bear weight as soon as possible — an example of mechanics directly linked to clinical outcome.


```mermaid
classDiagram
  class Fracture {
    LoadingMode
    Pattern
    Fixation
  }
  class Transverse {
    Bending
    PlateOrNail
  }
  class Spiral {
    Torsion
    IntramedullaryNail
  }
  class Wedge {
    Compression
    Augmentation
  }
  Fracture <|-- Transverse
  Fracture <|-- Spiral
  Fracture <|-- Wedge
```

## 詳解 1：質心位移與代謝成本

80 kg 者質心垂直升降總幅度約 0.05 m，每步勢能變化約 $80 \times 9.81 \times 0.05 = 39$ J；步頻 110 steps/min 即每秒 1.83 步，若勢能全靠肌肉正功補上，功率約 72 W 機械功，以肌肉效率約 25% 計代謝功率約 290 W，遠高於實際步行淨代謝功率約 250–300 W 的總量（包括基礎代謝以外全部成本）。倒單擺互換回收約 65%，肌肉只需補約 35%，即機械功約 25 W 量級，再加擺腿、雙支撐碰撞與姿勢維持成本，才與實測吻合。結論：位移雖小，乘以體重與步頻後能量可觀；省能靠互換而非靠壓平軌跡，刻意蹲低壓平反而更耗能。

For an 80 kg person, total centre-of-mass vertical rise and fall is about 0.05 m, so potential-energy change per step is about $80 \times 9.81 \times 0.05 = 39$ J; a cadence of 110 steps/min is 1.83 steps per second, and if the potential energy were made up entirely by positive muscle work, the power would be about 72 W of mechanical work, or at a muscle efficiency of about 25% a metabolic power of about 290 W, far above the actual total net metabolic power of walking of about 250–300 W (including all costs beyond basal metabolism). Inverted-pendulum exchange recovers about 65%, so muscles need to supply only about 35%, that is, mechanical work on the order of 25 W; adding leg swing, double-support collision, and posture-maintenance costs then matches measurements. Conclusion: although the displacement is small, multiplied by body weight and cadence the energy is considerable; energy saving comes from exchange rather than flattening the trajectory, and deliberately crouching to flatten it costs more energy instead.


## 詳解 2：節段慣性參數的重要性

逆動力學方程中 $m\mathbf{a}_{COM}$ 與 $I\alpha$ 兩項都需要節段質量、質心位置與迴轉半徑，數據源自屍體量度與影像重建，de Leva 1996 按性別修正了 Zatsiorsky 1990 的參數。若小腿質量高估 20%（約 0.7 kg），支撐期加速度細小，膝力矩誤差僅數 N·m；但擺動期角加速度可達 30 rad/s² 以上，髖力矩誤差放大。規律是：越近端、越快速的動作，慣性參數誤差影響越大；支撐期踝力矩由 GRF 主導（約 113 N·m），慣性項不足 5%，故最穩健。這也解釋為何跑步與踢球的逆動力學比步行更依賴參數準確度。

Both the $m\mathbf{a}_{COM}$ and $I\alpha$ terms in the inverse-dynamics equations require segment mass, centre-of-mass position, and radius of gyration; the data come from cadaver measurements and imaging reconstruction, and de Leva (1996) revised the Zatsiorsky (1990) parameters by sex. If shank mass is overestimated by 20% (about 0.7 kg), acceleration during stance is small and knee-moment error is only a few N·m; but during swing, angular acceleration can reach 30 rad/s² or more and hip-moment error is amplified. The pattern is: the more proximal the joint and the faster the movement, the greater the effect of inertial-parameter error; stance-phase ankle moment is dominated by the GRF (about 113 N·m), with the inertial term under 5%, so it is the most robust. This also explains why inverse dynamics for running and kicking depends more on parameter accuracy than walking does.


## 詳解 3：股骨頸頭下骨折

站立時髖關節合力約 2.5–3 倍體重，作用線偏離股骨幹軸線，股骨頸承受彎曲加壓縮：上側（superior aspect）受拉應力，下側受壓應力。皮質骨拉伸強度（100–130 MPa）低於壓縮強度（150–200 MPa），且股骨頸上側皮質隨年齡與骨質疏鬆變薄、小梁骨 trabecular bone 稀疏，頭下位置截面又細，拉應力首先在此越界，裂紋由上側張開。跌倒側向撞擊大轉子時彎矩方向逆轉但量級更大，80 kg 者撞擊力可達數千牛頓。治療上移位型頭下骨折因股骨頭血供受損常需人工關節置換，未移位者可用空心螺絲固定，決策正源於此力學與血供分析。

When standing, the hip joint resultant force is about 2.5–3 times body weight, and its line of action is offset from the femoral shaft axis, so the femoral neck bears bending plus compression: the superior aspect bears tensile stress and the inferior side compressive stress. Cortical-bone tensile strength (100–130 MPa) is lower than compressive strength (150–200 MPa), and with age and osteoporosis the superior femoral-neck cortex thins, trabecular bone becomes sparse, and the subcapital cross-section is narrow, so tensile stress first crosses the boundary there and the crack opens from the superior side. In a sideways fall striking the greater trochanter, the bending-moment direction reverses but its magnitude is larger, and impact force for an 80 kg person can reach several thousand newtons. In treatment, displaced subcapital fractures often require joint replacement because the femoral head blood supply is damaged, while undisplaced ones can be fixed with cannulated screws; the decision comes precisely from this mechanical and blood-supply analysis.


## 詳解 4：步速、步幅與步頻

一步 step 為左右腳相繼觸地，步幅 stride 為同腳兩次觸地，等於兩步。每分鐘走過距離 = 步頻 × 步長 = 步頻 × 步幅/2，除以 60 得每秒步速：

A step is successive contact of the left and right feet, and a stride is two contacts of the same foot, equal to two steps. Distance walked per minute = cadence × step length = cadence × stride/2, and dividing by 60 gives walking speed per second:


$$v = \frac{\text{cadence} \times \text{stride length}}{120}$$

代入 $v = 1.4$ m/s、cadence = 110 steps/min，步幅 $= 1.4 \times 120 / 110 = 1.53$ m。檢驗：步長約 0.76 m、每秒 1.83 步，乘積 1.40 m/s，自洽。臨床上步速下降可來自步幅縮短（肌力弱、疼痛）或步頻下降（平衡差、神經病），分辨兩者決定復康處方：前者練肌力與關節活動度，後者練平衡與節奏提示。

Substituting $v = 1.4$ m/s and cadence = 110 steps/min, stride length $= 1.4 \times 120 / 110 = 1.53$ m. Check: step length is about 0.76 m and there are 1.83 steps per second, giving a product of 1.40 m/s, which is self-consistent. Clinically, a fall in walking speed can come from shortened stride (weak muscles, pain) or reduced cadence (poor balance, neurological disease), and distinguishing the two determines the rehabilitation prescription: the former trains muscle strength and joint range of motion, the latter trains balance and rhythmic cueing.


## 詳解 5：回收率的缺口與提升方法

未回收的約 35% 由肌肉正功補上，主要在雙支撐期：前腳推蹬做正功，後腳碰撞吸收能量，Donelan 2002 證明推蹬時機越早、碰撞損失越小。提升回收的方法包括：保持自然步幅與手臂擺動（減少角動量代償）、穿著適中剛度的鞋、踝部外骨骼在推蹬期輔助（Collins 2015 令代謝成本降約 7–14%）、儲能假腳回彈。代價方面，過硬的碳板鞋在慢速步行反而增加踝負荷；外骨骼增加質量約 1 kg 已可抵消部分收益；刻意加大步幅提高互換卻增加碰撞損失。最優回收率存在上限，因為雙支撐轉換必然有碰撞，Kuo 2005 的模型顯示這是步行不可避免的功。

The unrecovered about 35% is made up by positive muscle work, mainly during double support: the leading foot does positive work in push-off while the trailing foot absorbs energy in collision, and Donelan (2002) proved that the earlier the push-off timing, the smaller the collision loss. Ways to raise recovery include maintaining natural stride length and arm swing (reducing angular-momentum compensation), wearing shoes of moderate stiffness, ankle exoskeleton assistance during push-off (Collins (2015) reduced metabolic cost by about 7–14%), and energy-storing prosthetic-foot rebound. As for costs, overly stiff carbon-plate shoes instead increase ankle load during slow walking; adding about 1 kg of exoskeleton mass can already offset part of the benefit; and deliberately lengthening stride to increase exchange increases collision loss. There is an upper limit to the optimal recovery rate because the double-support transition inevitably involves collision; the Kuo (2005) model shows this is unavoidable work in walking.


## 詳解 6：三點彎曲與直徑效應

簡支梁跨距 $L$、跨中集中力 $F$，支座反力各 $F/2$，跨中彎矩

For a simply supported beam of span $L$ with a concentrated force $F$ at mid-span, each support reaction is $F/2$, and the mid-span bending moment is


$$M_{max} = \frac{F}{2} \cdot \frac{L}{2} = \frac{FL}{4}$$

實心圓截面模量 $Z = \pi d^3/32$，與直徑三次方成正比。直徑增加 50% 即 $d \to 1.5d$，$Z \to 1.5^3 Z = 3.375Z$，同一彎矩下最大應力降至約 30%。這解釋了骨骼重塑的經濟性：骨膜表面少量新骨令直徑微增，抗彎能力大幅上升；反之骨質疏鬆皮質變薄、內徑擴大，強度跌幅遠超質量跌幅。數值例子：$F = 1000$ N、$L = 0.2$ m，$M_{max} = 50$ N·m；$d = 20$ mm 時 $Z = 7.85 \times 10^{-7}$ m³，應力約 64 MPa；$d = 30$ mm 時應力約 19 MPa。

The section modulus of a solid circular cross-section, $Z = \pi d^3/32$, is proportional to the cube of the diameter. Increasing diameter by 50%, that is, $d \to 1.5d$, gives $Z \to 1.5^3 Z = 3.375Z$, so maximum stress under the same bending moment falls to about 30%. This explains the economy of bone remodelling: a small amount of new bone on the periosteal surface slightly increases diameter and greatly raises bending resistance; conversely, in osteoporosis the cortex thins and the inner diameter expands, so strength falls far more than mass. Numerical example: with $F = 1000$ N and $L = 0.2$ m, $M_{max} = 50$ N·m; at $d = 20$ mm, $Z = 7.85 \times 10^{-7}$ m³ and stress is about 64 MPa; at $d = 30$ mm, stress is about 19 MPa.


## 詳解 7：步行雙峰與跑步單峰 GRF

步行時質心越過站立腳如倒單擺：載荷反應期身體向下加速被制動，GRF 升至約 1.1 倍體重；中期支撐質心上升減速，GRF 跌至約 0.8 倍；推蹬期加速上升，第二峰約 1.2 倍。跑步無雙支撐、質心在觸地後先降後升如彈簧壓縮，動能與勢能同相，垂直 GRF 呈單一寬峰，峰值約 2–3 倍體重，短跑可達 4 倍。另有觸地瞬間的衝擊峰 impact peak（約 1.5–2 倍體重、持續約 20 ms），與脛骨應力性骨折、髕股疼痛的載荷率 loading rate 相關；前足著地跑法可消除衝擊峰，但把負荷轉移至跟腱與小腿，屬負荷轉移而非消失。

In walking, the centre of mass passes over the standing foot like an inverted pendulum: during loading response the body's downward acceleration is braked and the GRF rises to about 1.1 times body weight; at mid-stance the centre of mass rises and decelerates and the GRF falls to about 0.8 times; during push-off it accelerates upward and the second peak is about 1.2 times. Running has no double support, and after contact the centre of mass first falls then rises like a compressing spring, with kinetic and potential energy in phase, so the vertical GRF forms a single broad peak of about 2–3 times body weight, reaching 4 times in sprinting. There is also an impact peak at the instant of contact (about 1.5–2 times body weight, lasting about 20 ms), related through loading rate to tibial stress fractures and patellofemoral pain; forefoot-strike running can eliminate the impact peak but transfers load to the Achilles tendon and calf — a load transfer rather than a disappearance.


## 詳解 8：膝關節接觸力與軟骨

80 kg 者體重 $80 \times 9.81 = 785$ N，2–3 倍即約 1570–2350 N 壓縮力作用於脛股關節。力大於 GRF 的原因是肌肉：股四頭肌與膕繩肌為穩定膝關節而收縮，肌力經力臂放大後壓向關節面；上落樓梯時可達 3–4 倍體重，深蹲更高。軟骨接觸面積僅約 2–4 cm²，應力可達數 MPa，接近軟骨耐受上限；半月板 meniscus 分散載荷，半月板切除後接觸應力上升約 2–3 倍，骨關節炎風險大增。減重 5 kg 可令每步膝載荷減少約 15–20 kg 等效，累積全日數千步，是力學上最划算的干預，配合股四頭肌訓練改善載荷分布。

An 80 kg person's body weight is $80 \times 9.81 = 785$ N, so 2–3 times that is about 1570–2350 N of compressive force acting on the tibiofemoral joint. The force exceeds the GRF because of muscle: the quadriceps and hamstrings contract to stabilise the knee, and muscle force, amplified through its moment arm, presses into the joint surface; going up and down stairs it can reach 3–4 times body weight, and more in a deep squat. Cartilage contact area is only about 2–4 cm², so stress can reach several MPa, close to the cartilage tolerance limit; the meniscus distributes load, and after meniscectomy contact stress rises about 2–3 fold and osteoarthritis risk increases greatly. Losing 5 kg can reduce knee load per step by the equivalent of about 15–20 kg, accumulated over thousands of steps a day, making it the most mechanically worthwhile intervention, combined with quadriceps training to improve load distribution.


## 詳解 9：決定論與湧現步態觀

決定論觀（Saunders 1953、Inman 1981）認為步態形態由解剖結構與省能原則預先決定，六個因素逐一平滑質心。湧現觀認為步態節律由脊髓中樞模式產生器與感覺回饋自組織產生：貓脊髓切斷後仍能在跑步機上產生步態節律，人類脊髓損傷者經跑步機訓練亦可誘發交替屈伸，證明節律不需大腦逐肌肉下令。現代共識是兩層並存：脊髓產生基本節律，大腦皮層與小腦按地形、障礙與目標調制；「自組織」解釋適應性與變異，決定因素描述形態特徵。對 BME 的含意是：功能性電刺激 FES 與外骨骼控制應配合內在節律相位，而非強行套用固定軌跡。

The deterministic view (Saunders (1953), Inman (1981)) holds that gait form is predetermined by anatomical structure and energy-saving principles, with the six factors each smoothing the centre of mass. The emergent view holds that gait rhythm self-organises from spinal central pattern generators and sensory feedback: after spinal cord transection, cats can still produce gait rhythm on a treadmill, and people with spinal cord injury can be induced through treadmill training to alternate flexion and extension, proving that rhythm does not require the brain to command each muscle. The modern consensus is that two levels coexist: the spinal cord generates the basic rhythm, while the cerebral cortex and cerebellum modulate it according to terrain, obstacles, and goals; "self-organisation" explains adaptability and variability, while the determinants describe morphological features. The implication for BME is that functional electrical stimulation (FES) and exoskeleton control should cooperate with the intrinsic rhythm phase rather than forcibly imposing a fixed trajectory.


## 詳解 10：髓內釘與鋼板的取捨

髓內釘位於骨幹中央軸線，屬載荷分享 load-sharing：骨折端與釘共同承重，彎矩力臂短，整體剛度適中，容許軸向微動刺激骨痂二期癒合；閉合復位不剝離骨膜，血供保存好，適合股骨、脛骨幹骨折。鋼板偏心固定屬載荷承擔 load-bearing，應力遮蔽明顯，板下皮質易變薄；但鋼板可做到解剖復位與加壓，適合關節周圍與關節內骨折。Perren 1979 應變理論量化選擇：間隙 2 mm、微動 0.2 mm 即應變 10%，處於骨痂形成上限；微動過大則不癒合。現代鎖定鋼板以橋接方式兼取相對穩定，模糊了傳統二分，決策回歸骨折形態、軟組織與患者負重需求。

An intramedullary nail lies on the central axis of the shaft and is load-sharing: the fracture ends and the nail bear load together, the bending-moment arm is short, overall stiffness is moderate, and axial micromotion is allowed to stimulate secondary healing by callus; closed reduction does not strip the periosteum, so blood supply is well preserved, suiting femoral and tibial shaft fractures. Eccentric plate fixation is load-bearing, with obvious stress shielding and a tendency for the cortex beneath the plate to thin; but a plate can achieve anatomical reduction and compression, suiting peri-articular and intra-articular fractures. Perren (1979) strain theory quantifies the choice: a 2 mm gap with 0.2 mm micromotion is 10% strain, at the upper limit for callus formation; excessive micromotion causes non-union. Modern locking plates used in bridging mode also achieve relative stability, blurring the traditional dichotomy, and the decision returns to fracture morphology, soft tissues, and the patient's weight-bearing needs.


```mermaid
flowchart TD
  A[Fracture pattern] --> B{Articular involvement}
  B -->|Yes| C[Anatomic reduction and plate]
  B -->|No diaphyseal| D{Comminution}
  D -->|Simple| E[Nail or compression plate]
  D -->|Complex| F[Bridge plate or nail]
  C --> G[Absolute stability]
  E --> H[Load sharing]
  F --> I[Relative stability and callus]
```

## 總結 Summary

| 主題 Topic | 核心方程 Key equation | 記住的數字 Number to remember |
|---|---|---|
| 步速 Gait speed | $v = \text{cadence} \times \text{stride}/120$ | 1.4 m/s、110 steps/min、1.53 m |
| 步態分期 Gait phases | 支撐 62% + 擺動 38% | 雙支撐約 20%，跑步為零 |
| 逆動力學 Inverse dynamics | $\sum F = ma$，$\sum M = I\alpha$ | 踝力矩約 1.5 N·m/kg |
| 關節功率 Joint power | $P = M\omega$ | 踝推蹬約 3.5 W/kg |
| 能量回收 Recovery | $R \approx 60$–$70\%$ | 質心升降約 5 cm |
| GRF | 雙峰 M 形 | 步行 1.2 倍、跑步 2–3 倍體重 |
| 彎曲應力 Bending | $\sigma = M/Z$，$Z = \pi d^3/32$ | 直徑 +50% 令 Z 變 3.375 倍 |
| 扭轉剪應力 Torsion | $\tau = Tr/J$ | 螺旋骨折約 45° |
| 骨折癒合應變 Strain | 微動/間隙 | 2–10% 利於骨痂 |

本週五個 takeaways：第一，運動學是量度、動力學是推論，微分噪聲決定數據處理流程；第二，步態分期與時空參數是臨床共同語言，步速是最有預後價值的單一指標；第三，逆動力學由遠端向近端遞推，踝推蹬是步行主要動力；第四，倒單擺互換回收約三分之二機械能，雙支撐轉換是耗能關鍵；第五，骨折形態由載荷模式決定，固定選擇由間隙應變與部位決定。把這五點連起來，便能由一條 GRF 曲線讀出患者的力學問題，並提出可量度的介入方案。

This week's five takeaways: first, kinematics is measurement and kinetics is inference, and differentiation noise determines the data-processing workflow; second, gait phases and spatiotemporal parameters are the clinical common language, and walking speed is the single indicator with the greatest prognostic value; third, inverse dynamics recurses from distal to proximal, and ankle push-off is the main power source in walking; fourth, inverted-pendulum exchange recovers about two-thirds of mechanical energy, and the double-support transition is the key to energy cost; fifth, fracture morphology is determined by loading mode, and fixation choice is determined by gap strain and site. Connecting these five points lets one read a patient's mechanical problem from a single GRF curve and propose a measurable intervention plan.


### 延伸練習 Extension exercises

1. 用手機慢動作影片量度自己十步的步頻與步幅，代入步速公式並與實測距離核對。
   Use a phone slow-motion video to measure your own cadence and stride length over ten steps, substitute them into the walking-speed formula, and check against the measured distance.
2. 估算上樓梯時膝關節力矩，比較平地步行與上樓梯的股四頭肌需求。
   Estimate the knee joint moment when climbing stairs, and compare quadriceps demand between level walking and stair climbing.
3. 查閱一宗脛骨螺旋骨折個案，說明受傷機制與髓內釘選擇的力學理由。
   Look up a case of tibial spiral fracture and explain the injury mechanism and the mechanical rationale for choosing an intramedullary nail.
