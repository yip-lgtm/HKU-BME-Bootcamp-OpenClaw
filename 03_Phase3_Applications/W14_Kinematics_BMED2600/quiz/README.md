# Week 14 Self-Quiz — Kinematics, Gait, and Bone Fracture

> **課程 Course**: BMED2600 · Week 14 Kinematics 運動學
> **形式 Format**: Self-assessment 自我評估 | **時間 Time**: 約 45 分鐘
> **範圍 Scope**: 步態週期 gait cycle、地面反作用力 ground reaction force、
> 逆動力學 inverse dynamics、骨彎曲與骨折 bone bending and fracture、
> 骨螺釘設計 bone screw design。

Course: BMED2600, Week 14 Kinematics. Format: self-assessment. Time: about 45 minutes. Scope: the gait cycle, ground reaction force, inverse dynamics, bone bending and fracture, and bone screw design.

本測驗不只考背誦名詞，而是考你能否把量測到的位置、角度與外力，
一步步轉換成關節力矩、肌肉力估計與骨折風險。做題時請先寫單位與
自由體圖 free-body diagram，再代入數字；步態題最常見的錯誤，是把
步幅 stride length 與步長 step length 混淆、把淨關節力矩 net joint
moment 誤當成單一肌肉的力矩，或忽略地面反作用力的力臂 moment arm。

This quiz does not merely test memorisation of terms; it tests whether you can convert measured positions, angles and external forces, step by step, into joint moments, estimates of muscle force and fracture risk. When answering, first write down the units and the free-body diagram, and only then substitute numbers; the most common errors in gait questions are confusing stride length with step length, mistaking the net joint moment for the moment of a single muscle, or ignoring the moment arm of the ground reaction force.

建議流程：先用 20 分鐘完成 Part I 與 Part II，再用 25 分鐘完成
Part III；之後才看答案鍵與後面的詳解。若某題答錯，不要只記正確
選項，要找出自己在哪一步把物理模型用錯。

Suggested approach: first spend 20 minutes on Part I and Part II, then 25 minutes on Part III; only afterwards look at the answer key and the detailed explanations that follow. If you answer a question incorrectly, do not merely memorise the correct option; identify the step at which you applied the physical model incorrectly.

---

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 步態週期 | gait cycle | 同一腳兩次著地之間的完整週期 |
| 支撐期 | stance phase | 腳接觸地面的時期，約佔 60% |
| 擺動期 | swing phase | 腳離開地面向前擺的時期，約佔 40% |
| 雙支撐期 | double support | 雙腳同時著地，正常步行合計約 20% |
| 著地反應期 | loading response | 著地後約 0–12%，吸收衝擊並承重 |
| 離趾 | toe-off | 支撐期結束、擺動期開始，約 62% |
| 步頻 | cadence | 每分鐘步數 steps/min |
| 步幅 | stride length | 同一腳相鄰兩次著地的距離 |
| 步長 | step length | 左右腳相鄰著地的距離，約為步幅一半 |
| 地面反作用力 | ground reaction force, GRF | 地面作用於腳的力，垂直峰約 1.1 倍體重 |
| 質心 | centre of mass, COM | 全身或肢段質量分布的等效中心 |
| 逆動力學 | inverse dynamics | 由運動學與外力反推關節力與力矩 |
| 淨關節力矩 | net joint moment | 所有肌肉、韌帶與被動結構的合力矩 |
| 轉動慣量 | moment of inertia | 肢段抵抗角加速度的程度，單位 kg·m² |
| 截面模數 | section modulus | Z = I/c，連結彎矩與最大彎曲應力 |
| 三點彎曲 | three-point bending | 兩支點加中央載荷的骨力學試驗 |
| 螺旋骨折 | spiral fracture | 扭轉加拉伸在斜面造成螺旋裂紋 |
| 安全係數 | safety factor | 容許強度除以實際最大應力 |
| 應力集中 | stress concentration | 孔洞或螺釘頭附近局部應力升高 |
| 骨關節炎 | osteoarthritis, OA | 軟骨退化、疼痛與關節僵硬 |

---

## 5 個核心心智模型

### 模型 1：倒單擺能量交換 Inverted Pendulum — Cavagna 1976

- **機制 Mechanism**：步行時支撐腿近似剛性，身體質心像倒單擺一樣
  越過支撐腳：質心升高時動能轉為位能，下降時位能轉回動能。
  Cavagna 1976 量化了這種 kinetic–potential energy exchange，
  說明步行為何比逐段加速、減速更省力；但交換並不完全，
  步與步之間的轉換仍需肌肉做功。

Mechanism: during walking the stance leg is approximately rigid, and the body's centre of mass passes over the stance foot like an inverted pendulum: as the centre of mass rises, kinetic energy is converted into potential energy, and as it falls, potential energy is converted back into kinetic energy. Cavagna (1976) quantified this kinetic-potential energy exchange and explained why walking is more economical than repeatedly accelerating and decelerating segment by segment; but the exchange is not complete, and the transition from step to step still requires muscular work.

- **BME 應用**：義肢腳掌、步態訓練與能量回收鞋底的設計，都要判斷
  質心軌跡是否平順；若膝過度屈曲或踝推蹬不足，能量回收下降。

BME application: in designing prosthetic feet, gait training and energy-return shoe soles, one must judge whether the centre-of-mass trajectory is smooth; if the knee flexes excessively or ankle push-off is insufficient, energy recovery falls.

- **具體數字**：成人質心垂直起伏約 4–5 cm；70 kg 人升高 0.04 m
  的位能變化約 mgh = 70 × 9.81 × 0.04 ≈ 27 J，每步若完全靠肌肉
  重做，代謝成本會明顯上升。正常步速約 1.4 m/s 時回收率可達
  約六成量級，但隨速度與病理步態改變。

Concrete numbers: the vertical excursion of an adult's centre of mass is about 4-5 cm; for a 70 kg person rising 0.04 m, the change in potential energy is about mgh = 70 x 9.81 x 0.04, approximately 27 J, and if every step had to be redone entirely by muscle, the metabolic cost would rise noticeably. At a normal walking speed of about 1.4 m/s the recovery rate can reach the order of sixty percent, but it changes with speed and with pathological gait.

### 模型 2：六個步態決定因素 Six Determinants — Saunders 1953

- **機制 Mechanism**：Saunders 1953 提出骨盆旋轉、骨盆傾斜、
  支撐期膝屈曲、踝背屈、骨盆側移與足部機制共同壓低質心起伏，
  使質心軌跡接近平滑正弦波，而非每步大幅上下跳。

Mechanism: Saunders (1953) proposed that pelvic rotation, pelvic tilt, knee flexion during stance, ankle dorsiflexion, lateral pelvic displacement and the foot mechanism together reduce the excursion of the centre of mass, making its trajectory approach a smooth sine wave rather than bouncing up and down substantially with every step.

- **BME 應用**：臨床步態分析用它定位代償：例如髖外展肌無力造成
  骨盆側傾增加，質心側移與能量消耗隨之上升。

BME application: clinical gait analysis uses this to localise compensation: for example, weakness of the hip abductors increases pelvic lateral tilt, and the lateral displacement of the centre of mass and the energy consumption rise accordingly.

- **具體數字**：骨盆水平旋轉約 ±4°，可令前進側髖向前送，
  減少所需垂直抬升約 0.5 cm 量級；骨盆側傾約 ±2°（文獻常述
  約 5° 總幅度，視定義而定），支撐期膝屈曲約 15–20° 吸收衝擊。

Concrete numbers: horizontal pelvic rotation of about plus or minus 4 degrees lets the advancing-side hip move forwards, reducing the required vertical lift by on the order of 0.5 cm; pelvic lateral tilt is about plus or minus 2 degrees (the literature often states a total excursion of about 5 degrees, depending on the definition), and knee flexion during stance of about 15-20 degrees absorbs impact.

### 模型 3：由外而內的逆動力學 Inverse Dynamics — Winter 2009

- **機制 Mechanism**：Winter 2009 系統化了臨床步態的逆動力學：
  先量測標記點位置得到關節角度、速度、加速度，同時以測力台
  量測 GRF，再由足部向近端逐段套用牛頓—歐拉方程，
  求踝、膝、髖的淨力與淨力矩。

Mechanism: Winter (2009) systematised inverse dynamics for clinical gait: marker positions are first measured to obtain joint angles, velocities and accelerations, while a force plate simultaneously measures the GRF; the Newton-Euler equations are then applied segment by segment from the foot proximally to solve for the net forces and net moments at the ankle, knee and hip.

- **BME 應用**：判斷膝骨關節炎患者的膝內收力矩、義肢對線是否
  造成異常髖力矩，或復健訓練是否真的降低關節負荷。

BME application: judging the knee adduction moment in patients with knee osteoarthritis, whether prosthetic alignment causes an abnormal hip moment, or whether rehabilitation training genuinely reduces joint load.

- **具體數字**：70 kg 人體重約 687 N，垂直 GRF 第一峰約
  1.1 × BW ≈ 756 N；若 GRF 對膝的力臂為 0.05 m，
  僅此一項力矩就約 38 N·m，遠大於小腿自身慣性項。

Concrete numbers: a 70 kg person's body weight is about 687 N, and the first peak of vertical GRF is about 1.1 x BW, approximately 756 N; if the moment arm of the GRF about the knee is 0.05 m, this single moment alone is about 38 N·m, far larger than the inertial term of the shank itself.

### 模型 4：肢段慣性參數 Segment Inertial Parameters — Zatsiorsky 2002

- **機制 Mechanism**：每個肢段以質量 m、質心位置與轉動慣量 I
  近似為剛體。Zatsiorsky 2002 的人體測量資料提醒我們，
  這些參數因年齡、性別與體型而異，用平均值會引入系統誤差。

Mechanism: each segment is approximated as a rigid body with mass m, centre-of-mass position and moment of inertia I. The anthropometric data of Zatsiorsky (2002) remind us that these parameters vary with age, sex and body build, and using average values introduces systematic error.

- **BME 應用**：外骨骼控制、假肢慣性匹配與運動傷害分析，
  都需要合理的肢段參數；參數錯，力矩估計跟著錯。

BME application: exoskeleton control, prosthetic inertia matching and sports-injury analysis all require reasonable segment parameters; if the parameters are wrong, the moment estimates are wrong too.

- **具體數字**：本測驗小腿質量取 3.0 kg、長 0.40 m，
  質心在距膝 43% 處，即 0.172 m；轉動慣量取 0.003 kg·m² 時，
  角加速度 2 rad/s² 只產生 0.006 N·m，顯示慢速步行中
  外力力矩通常主導，慣性項較小，但快速擺動時不可忽略。

Concrete numbers: in this quiz the shank mass is taken as 3.0 kg and its length as 0.40 m, with the centre of mass at 43% of the distance from the knee, that is, 0.172 m; when the moment of inertia is taken as 0.003 kg·m², an angular acceleration of 2 rad/s² produces only 0.006 N·m, showing that in slow walking external-force moments usually dominate and the inertial term is small, although it cannot be ignored during fast swinging.

### 模型 5：骨是會重塑的梁 Bone as a Living Beam — Currey 2002

- **機制 Mechanism**：Currey 2002 強調骨同時追求剛度、強度與
  韌性：皮質骨彈性模量約 15–20 GPa，拉伸強度約 100–150 MPa，
  但微裂紋、孔隙與載荷方向會改變失效模式。把骨幹近似為梁，
  可用彎曲公式估計應力，卻不能忘記它是活組織。

Mechanism: Currey (2002) emphasised that bone simultaneously pursues stiffness, strength and toughness: the elastic modulus of cortical bone is about 15-20 GPa and its tensile strength about 100-150 MPa, but microcracks, porosity and loading direction change the mode of failure. Approximating the bone shaft as a beam allows bending formulae to estimate stress, but one must not forget that it is living tissue.

- **BME 應用**：骨折固定螺釘、骨板與人工關節柄的設計，
  要同時檢查骨與植入物的應力、應力遮蔽 stress shielding
  與疲勞壽命。

BME application: in designing fracture-fixation screws, bone plates and artificial joint stems, one must check the stresses in both bone and implant, stress shielding, and fatigue life at the same time.

- **具體數字**：直徑 d 的實心圓截面 Z = πd³/32；d = 30 mm 時
  Z ≈ 2.65 × 10⁻⁶ m³，100 N·m 彎矩造成約 38 MPa 應力，
  低於皮質骨屈服量級，但若有螺釘孔應力集中，局部應力可翻倍。

Concrete numbers: for a solid circular cross-section of diameter d, Z = pi d cubed over 32; when d = 30 mm, Z is approximately 2.65 x 10 to the power of minus 6 m cubed, and a bending moment of 100 N·m causes a stress of about 38 MPa, below the yield order of cortical bone, but if there is stress concentration at a screw hole, the local stress can double.

---

## 3 個根本分歧

### 分歧 1：省力來自壓低質心，還是來自步間轉換？

- **甲方**：Saunders 1953 的六決定因素認為，減少質心垂直與側向
  位移是步態省力的核心；軌跡越平，肌肉做功越少。

Side A: the six determinants of Saunders (1953) hold that reducing the vertical and lateral displacement of the centre of mass is the core of economical gait; the flatter the trajectory, the less work the muscles do.

- **乙方**：Donelan 2002 與 Kuo 2007 的步間轉換 step-to-step
  transition 觀點指出，主要成本在雙支撐期把質心速度方向
  從向前下方改為向前上方，推蹬時機比軌跡平滑更關鍵。

Side B: the step-to-step transition viewpoint of Donelan (2002) and Kuo (2007) points out that the main cost lies in double support, redirecting the velocity of the centre of mass from forwards-and-downwards to forwards-and-upwards, so the timing of push-off matters more than trajectory smoothness.

- **含義 Implication**：復健或義肢設計若只追求「走得平」，
  可能錯過踝推蹬與著地碰撞的時機；評估時應同時看質心功
  與單步碰撞損失，而非只看起伏幅度。

Implication: rehabilitation or prosthetic design that pursues only walking flat may miss the timing of ankle push-off and heel-strike collision; assessment should examine both centre-of-mass work and single-step collision loss, not merely the amplitude of excursion.

### 分歧 2：淨關節力矩能否代表肌肉與關節負荷？

- **甲方**：逆動力學給出的淨力矩可重複、非侵入，足以比較
  治療前後與不同鞋具，臨床上最實用。

Side A: the net moment given by inverse dynamics is repeatable and non-invasive, sufficient for comparing before and after treatment and different footwear, and is the most practical measure clinically.

- **乙方**：拮抗肌共收縮 co-contraction 會互相抵消淨力矩，
  卻同時增加關節接觸力；只看淨力矩會低估骨關節炎患者的
  真實軟骨負荷，需要肌電圖 EMG 驅動的肌肉骨骼模型補充。

Side B: antagonist co-contraction cancels out in the net moment yet simultaneously increases joint contact force; looking only at the net moment underestimates the true cartilage load in patients with osteoarthritis, and EMG-driven musculoskeletal models are needed to supplement it.

- **含義 Implication**：報告膝力矩下降時，必須問是真的卸載，
  還是患者改用共收縮穩住關節；兩者對軟骨的意義完全不同。

Implication: when reporting a fall in knee moment, one must ask whether there is genuine unloading or whether the patient has switched to stabilising the joint by co-contraction; the two have completely different meanings for cartilage.

### 分歧 3：骨折風險用安全係數，還是用機率與重塑？

- **甲方**：工程設計用確定性安全係數：最大應力乘上係數後
  仍低於屈服強度即可，簡單且可審核。

Side A: engineering design uses a deterministic safety factor: it suffices that the maximum stress, multiplied by the factor, remains below the yield strength; this is simple and auditable.

- **乙方**：Carter 2001 的力學生物學觀點認為骨會依載荷歷史
  重塑，強度是分布而非單一數值；過硬的植入物造成應力遮蔽，
  長期反而令骨變弱，靜態安全係數看不到這一點。

Side B: the mechanobiological viewpoint of Carter (2001) holds that bone remodels according to its loading history and that strength is a distribution rather than a single value; an overly stiff implant causes stress shielding and in the long term weakens the bone, something a static safety factor cannot see.

- **含義 Implication**：螺釘直徑加大雖降低螺釘應力，
  卻擴大骨孔、增加應力集中與遮蔽；最佳設計是平衡，
  不是一味加粗。

Implication: enlarging a screw diameter lowers screw stress but enlarges the bone hole and increases stress concentration and shielding; the best design is a balance, not simply making it thicker.

---

## 10 個深度問題

1. 為何正常步行有雙支撐期，而跑步沒有？這與 GRF 波形有何關係？

Why does normal walking have a double-support phase while running does not? How is this related to the GRF waveform?

2. 步頻 110 steps/min、步幅 1.4 m 時速度是多少？若誤用步長會差多少？

At a cadence of 110 steps/min and a stride length of 1.4 m, what is the speed? By how much would misusing step length change the answer?

3. 逆動力學中，為何量測順序的正確答案仍需說明角度與 GRF 是同步量測？

In inverse dynamics, why must the correct answer about measurement order still state that angles and GRF are measured synchronously?

4. 倒單擺能量回收為何不可能是 100%？碰撞與推蹬在哪裡耗能？

Why can inverted-pendulum energy recovery never be 100%? Where do collision and push-off dissipate energy?

5. 骨盆旋轉如何減少質心上升？請用幾何與數字說明，而非只背名詞。

How does pelvic rotation reduce the rise of the centre of mass? Explain with geometry and numbers, not merely by reciting terms.

6. 小腿慣性項 Iα 何時可忽略、何時不可？請比較支撐期與快速擺動期。

When can the shank inertial term I-alpha be neglected and when can it not? Compare the stance phase with fast swinging.

7. 圓截面骨幹的 Z = πd³/32 如何推導？直徑加倍時抗彎能力變幾倍？

How is Z = pi d cubed over 32 for a circular bone shaft derived? When the diameter doubles, by what factor does bending resistance change?

8. 螺旋骨折為何指向扭轉？主應力方向與裂紋走向如何對應？

Why does a spiral fracture point to torsion? How do the principal stress direction and the crack path correspond?

9. 膝骨關節炎患者擺動期膝屈曲減少，可能有哪些互相競爭的機制？

In patients with knee osteoarthritis, swing-phase knee flexion is reduced; what competing mechanisms might explain this?

10. 螺釘由 4 mm 加粗到 6 mm，螺釘應力下降多少？為何不代表整體更安全？

When a screw is thickened from 4 mm to 6 mm, by how much does screw stress fall? Why does that not mean the whole construct is safer?

---

## 核心公式 Core Equations

步速由步幅與步頻決定。注意步幅是一個完整步態週期的距離，
每分鐘週期數是步頻的一半，所以分母是 120 而非 60：

Walking speed is determined by stride length and cadence. Note that stride length is the distance of one complete gait cycle, and the number of cycles per minute is half the cadence, so the denominator is 120 rather than 60:

$$
v = \frac{\text{stride length} \times \text{cadence}}{120}
= \frac{1.4 \times 110}{120} \approx 1.28\ \text{m/s}
$$

其中 v 為步速 (m/s)，stride length 為步幅 (m)，
cadence 為步頻 (steps/min)。這正是 Q4 的計算。

Here v is walking speed (m/s), stride length is the stride length (m), and cadence is the cadence (steps/min). This is exactly the calculation in Q4.

肢段的牛頓—歐拉方程是逆動力學的心臟：

The Newton-Euler equations for a segment are the heart of inverse dynamics:

$$
\sum \mathbf{F} = m \mathbf{a}_{COM}, \qquad
\sum M_{COM} = I \alpha
$$

其中 m 為肢段質量，a_COM 為質心加速度，I 為繞質心的轉動慣量，
α 為角加速度。求關節力矩時，必須把 GRF、重力與近端、遠端
關節力的力矩全部列入，不能只寫 Iα。

Here m is the segment mass, a_COM is the acceleration of the centre of mass, I is the moment of inertia about the centre of mass, and alpha is the angular acceleration. When solving for a joint moment, the moments of the GRF, gravity, and the proximal and distal joint forces must all be included; one cannot write only I-alpha.

三點彎曲的最大彎矩與最大應力：

The maximum bending moment and maximum stress in three-point bending are:

$$
M_{max} = \frac{FL}{4}, \qquad
\sigma_{max} = \frac{M_{max} c}{I} = \frac{M_{max}}{Z}
$$

其中 F 為中央載荷，L 為支點間距，c 為中性軸到外表面的距離，
I 為截面二次矩，Z 為截面模數。例：F = 500 N、L = 0.2 m 時
M_max = 25 N·m；I = 2.5 × 10⁻⁸ m⁴、c = 0.015 m 時
σ_max = 15 MPa。

Here F is the central load, L is the span between supports, c is the distance from the neutral axis to the outer surface, I is the second moment of area of the cross-section, and Z is the section modulus. Example: when F = 500 N and L = 0.2 m, M_max = 25 N·m; when I = 2.5 x 10 to the power of minus 8 m to the fourth and c = 0.015 m, sigma_max = 15 MPa.

扭轉剪應力與主應力方向解釋螺旋骨折：

Torsional shear stress and the principal stress direction explain spiral fractures:

$$
\tau_{max} = \frac{T r}{J}, \qquad
J = \frac{\pi d^4}{32}
$$

其中 T 為扭矩，r 為半徑，J 為極慣性矩。純剪狀態的主拉應力
方向與軸成 45°，裂紋沿主拉應力垂直面擴展，形成螺旋面。

Here T is the torque, r is the radius, and J is the polar moment of inertia. In a state of pure shear, the principal tensile stress acts at 45 degrees to the axis, and the crack propagates along the plane perpendicular to the principal tensile stress, forming a helical surface.

螺釘拉伸應力：

The tensile stress in a screw is:

$$
\sigma = \frac{F}{A} = \frac{4F}{\pi d^2}
$$

其中 F 為拉拔力，A 為截面積，d 為螺釘芯徑。
F = 500 N、d = 4 mm 時 σ ≈ 39.8 MPa；d = 6 mm 時
面積增為 2.25 倍，應力降至約 17.7 MPa。

Here F is the pull-out force, A is the cross-sectional area, and d is the screw core diameter. When F = 500 N and d = 4 mm, sigma is approximately 39.8 MPa; when d = 6 mm, the area increases by a factor of 2.25 and the stress falls to about 17.7 MPa.

---

## 圖解總覽 Diagrams

```mermaid
flowchart LR
    A[Heel strike 著地] --> B[Loading response 承重]
    B --> C[Midstance 支撐中期]
    C --> D[Terminal stance 支撐末期]
    D --> E[Toe-off 離趾]
    E --> F[Swing 擺動期]
    F --> A
```

```mermaid
sequenceDiagram
    participant M as Markers 標記點
    participant P as Force plate 測力台
    participant C as Computation 計算
    M->>C: Joint angles 關節角度
    P->>C: GRF 地面反作用力
    C->>C: Newton Euler 逐段計算
    C-->>M: Net joint moments 淨力矩
```

```mermaid
stateDiagram-v2
    [*] --> DoubleSupport
    DoubleSupport --> SingleSupport
    SingleSupport --> DoubleSupport
    DoubleSupport --> Swing
    Swing --> DoubleSupport
```

```mermaid
graph TD
    A[Loading mode 載荷模式] --> B[Bending 彎曲]
    A --> C[Torsion 扭轉]
    A --> D[Compression 壓縮]
    B --> E[Transverse fracture 橫斷]
    C --> F[Spiral fracture 螺旋]
    D --> G[Comminuted fracture 粉碎]
```

```mermaid
mindmap
  root((Kinematics 運動學))
    Gait 步態
      Stance 支撐
      Swing 擺動
    Forces 力
      GRF 地面反作用力
      Joint moment 關節力矩
    Bone 骨
      Bending 彎曲
      Fracture 骨折
```

```mermaid
classDiagram
    class Segment {
        mass 質量
        length 長度
        inertia 轉動慣量
    }
    class Joint {
        angle 角度
        moment 力矩
    }
    Segment --> Joint : connects 連接
```

---

## Part I: Multiple Choice Questions (10 × 3 pts = 30 pts)

**Q1.** 步態週期由支撐期（約 60%）與擺動期（約 40%）組成。
1.4 m/s 正常步行時，雙支撐期總共約佔多少？
- (A) 5%　(B) 10%　(C) 20%　(D) 40%　(E) 0%

Q1. The gait cycle consists of the stance phase (about 60%) and the swing phase (about 40%). During normal walking at 1.4 m/s, what percentage does double support occupy in total? (A) 5% (B) 10% (C) 20% (D) 40% (E) 0%

**Q2.** 逆動力學的正確流程是：
- (A) 量測 GRF → 計算關節角度 → 計算關節力矩
- (B) 量測關節力矩 → 量測 GRF → 計算關節角度
- (C) 施加力 → 量測加速度 → 計算力矩
- (D) 量測肌電圖 → 計算關節角度 → 計算 GRF
- (E) 計算關節角度 → 量測 GRF → 計算關節力矩

Q2. The correct procedure for inverse dynamics is: (A) measure GRF, then compute joint angles, then compute joint moments; (B) measure joint moments, then measure GRF, then compute joint angles; (C) apply a force, then measure acceleration, then compute moments; (D) measure electromyography, then compute joint angles, then compute GRF; (E) compute joint angles, then measure GRF, then compute joint moments.

**Q3.** 正常步行垂直 GRF 第一峰約為：
- (A) 0.5 × BW　(B) 0.8 × BW　(C) 1.1 × BW
- (D) 1.5 × BW　(E) 2.0 × BW

Q3. The first peak of vertical GRF in normal walking is about: (A) 0.5 x BW (B) 0.8 x BW (C) 1.1 x BW (D) 1.5 x BW (E) 2.0 x BW.

**Q4.** 步頻 110 steps/min、步幅 1.4 m，步速為：
- (A) 1.0 m/s　(B) 1.3 m/s　(C) 1.5 m/s
- (D) 1.7 m/s　(E) 2.0 m/s

Q4. At a cadence of 110 steps/min and a stride length of 1.4 m, the walking speed is: (A) 1.0 m/s (B) 1.3 m/s (C) 1.5 m/s (D) 1.7 m/s (E) 2.0 m/s.

**Q5.** 步行的能量回收機制最佳描述是：
- (A) 只有肌肉向心收縮
- (B) 倒單擺式動能與位能交換
- (C) 只有肌腱彈性能儲存
- (D) 地面反作用力做功
- (E) 純重力位能轉換

Q5. The best description of the energy-recovery mechanism in walking is: (A) only concentric muscle contraction; (B) inverted-pendulum exchange between kinetic and potential energy; (C) only tendon elastic-energy storage; (D) work done by the ground reaction force; (E) pure conversion of gravitational potential energy.

**Q6.** 直徑 d 的圓形骨幹三點彎曲，截面模數 Z = I/c 等於：
- (A) πd³/16　(B) πd³/32　(C) πd⁴/32
- (D) πd³/64　(E) πd²/4

Q6. For three-point bending of a circular bone shaft of diameter d, the section modulus Z = I/c equals: (A) pi d cubed over 16 (B) pi d cubed over 32 (C) pi d to the fourth over 32 (D) pi d cubed over 64 (E) pi d squared over 4.

**Q7.** 離趾 toe-off 約在步態週期的：
- (A) 12%　(B) 31%　(C) 50%　(D) 62%　(E) 87%

Q7. Toe-off occurs at about what point in the gait cycle? (A) 12% (B) 31% (C) 50% (D) 62% (E) 87%.

**Q8.** 脛骨螺旋骨折最典型的載荷模式是：
- (A) 純軸向壓縮　(B) 三點彎曲　(C) 扭轉合併拉伸
- (D) 剪切載荷　(E) 高速衝擊

Q8. The most typical loading mode for a spiral fracture of the tibia is: (A) pure axial compression; (B) three-point bending; (C) torsion combined with tension; (D) shear loading; (E) high-speed impact.

**Q9.** 剛體轉動歐拉方程 ΣM = Iα 中，Iα 代表：
- (A) 慣性力　(B) 角加速度所需的力矩
- (C) 向心力矩　(D) 阻尼力矩　(E) 重力力矩

Q9. In the Euler equation for rigid-body rotation, sum of M = I-alpha, I-alpha represents: (A) inertial force; (B) the moment required for angular acceleration; (C) centripetal moment; (D) damping moment; (E) gravitational moment.

**Q10.** 步速由 1.4 增至 2.8 m/s（接近慢跑），垂直 GRF 峰值：
- (A) 略為下降　(B) 大致不變　(C) 增至約 2–3 × BW
- (D) 變成雙峰　(E) 變為零

Q10. When walking speed increases from 1.4 to 2.8 m/s (approaching jogging), the peak vertical GRF: (A) falls slightly; (B) is roughly unchanged; (C) rises to about 2-3 x BW; (D) becomes double-peaked; (E) becomes zero.

---

## Part II: Short Answer Questions (5 × 6 pts = 30 pts)

**SQ1.** 定義著地反應期 loading response，說明約佔步態週期
多少百分比，以及此期的關鍵生物力學事件。

SQ1. Define the loading response, state approximately what percentage of the gait cycle it occupies, and describe the key biomechanical events of this phase.

**SQ2.** 一肢段在 0.2 秒內轉動 60°。假設由靜止開始、
角加速度恆定，計算：(a) 平均角速度；(b) 最終角速度；
(c) 角加速度。

SQ2. A segment rotates through 60 degrees in 0.2 seconds. Assuming it starts from rest with constant angular acceleration, calculate: (a) the average angular velocity; (b) the final angular velocity; (c) the angular acceleration.

**SQ3.** 列出 Saunders 六個步態決定因素，並說明第一項
骨盆旋轉如何減少質心垂直位移。

SQ3. List Saunders' six determinants of gait, and explain how the first of them, pelvic rotation, reduces the vertical displacement of the centre of mass.

**SQ4.** 股骨試樣三點彎曲：支點距 L = 0.2 m，中央載荷
F = 500 N，I = 2.5 × 10⁻⁸ m⁴，c = 0.015 m。
計算最大彎矩與最大彎曲應力。

SQ4. A femur specimen in three-point bending: support span L = 0.2 m, central load F = 500 N, I = 2.5 x 10 to the power of minus 8 m to the fourth, c = 0.015 m. Calculate the maximum bending moment and the maximum bending stress.

**SQ5.** 為何膝骨關節炎患者擺動期膝屈曲通常減少？
至少提出一個生物力學機制。

SQ5. Why is swing-phase knee flexion usually reduced in patients with knee osteoarthritis? Propose at least one biomechanical mechanism.

---

## Part III: Problem-Solving (2 × 20 pts = 40 pts)

### PQ1. Inverse Dynamics Calculation 逆動力學計算 [20 pts]

步行時足部垂直 GRF 峰值為 1.2 × BW = 820 N（70 kg 人）。
小腿質量 m = 3.0 kg，長 L = 0.40 m，質心在距膝 43% 處。

During walking, the peak vertical GRF at the foot is 1.2 x BW = 820 N (for a 70 kg person). The shank mass is m = 3.0 kg, its length L = 0.40 m, and its centre of mass lies at 43% of the distance from the knee.

- (a) [4 pts] 畫出著地反應期小腿自由體圖，標示所有力與力矩。

(a) [4 pts] Draw the free-body diagram of the shank during loading response, labelling all forces and moments.

- (b) [6 pts] 踝力矩 M_ankle = 30 N·m（蹠屈肌力矩），
  小腿角加速度 α = 2 rad/s²，I ≈ 0.003 kg·m²，
  在簡化模型下估計膝力矩，並說明簡化忽略了什麼。

(b) [6 pts] The ankle moment M_ankle = 30 N·m (the plantarflexor moment), the shank angular acceleration alpha = 2 rad/s squared, and I is approximately 0.003 kg·m squared; under a simplified model, estimate the knee moment and state what the simplification ignores.

- (c) [5 pts] GRF 與垂直成 15°，求前後分量並說明其意義。

(c) [5 pts] The GRF makes 15 degrees with the vertical; find its anteroposterior component and explain its significance.

- (d) [5 pts] 膝力矩 40 N·m，股四頭肌肌腱在膝中心前方
  5 cm 插入，估計脛股關節反作用力。

(d) [5 pts] The knee moment is 40 N·m and the quadriceps tendon inserts 5 cm in front of the knee centre; estimate the tibiofemoral joint reaction force.

### PQ2. Fracture Risk and Screw Design 骨折風險與螺釘設計 [20 pts]

設計股骨幹骨折固定骨螺釘：

Design a bone screw for fixing a femoral shaft fracture:

- (a) [5 pts] 螺釘芯徑 d = 4 mm，拉拔力 F = 500 N，
  求螺釘軸拉伸應力。

(a) [5 pts] The screw core diameter d = 4 mm and the pull-out force F = 500 N; find the axial tensile stress in the screw.

- (b) [5 pts] 骨螺紋剪切強度 τ = 30 MPa，螺紋外徑
  D = 5 mm，假設螺紋深度 0.5 mm、有效螺紋 5 圈，
  估計螺紋剝脫的拉拔力。

(b) [5 pts] The shear strength of the bone thread is tau = 30 MPa and the thread outer diameter D = 5 mm; assuming a thread depth of 0.5 mm and 5 effective threads, estimate the pull-out force at which the thread strips.

- (c) [5 pts] 皮質骨 E = 18 GPa、屈服強度 120 MPa，
  螺釘頭應力集中係數 K_t ≈ 2.0，求最大應力與安全係數，
  並指出此比較的假設。

(c) [5 pts] Cortical bone has E = 18 GPa and a yield strength of 120 MPa, and the stress concentration factor at the screw head K_t is approximately 2.0; find the maximum stress and the safety factor, and state the assumptions behind this comparison.

- (d) [5 pts] 改用 6 mm 螺釘，拉拔力不變，
  截面積與應力如何改變？

(d) [5 pts] If a 6 mm screw is used instead with the same pull-out force, how do the cross-sectional area and the stress change?

---

## Deep Dive 1：步態週期與 GRF 雙峰 Gait Cycle and GRF

正常步行支撐期約 60%、擺動期約 40%，兩段雙支撐各約 10%，
合計約 20%。雙支撐是步行與跑步的分界：跑步有騰空期 flight
phase，雙支撐為零。垂直 GRF 呈雙峰 M 形：第一峰在著地反應期
約 1.0–1.2 × BW，是身體承重與減速；中間谷值約 0.7–0.8 × BW，
質心越過支撐腳；第二峰在推蹬期約 1.1 × BW。
跑步則多為單峰，可達 2–3 × BW，因為騰空後必須在短接觸時間
內提供足夠衝量 impulse 托起身體。

In normal walking the stance phase is about 60% and the swing phase about 40%, with two periods of double support of about 10% each, totalling about 20%. Double support is the boundary between walking and running: running has a flight phase and zero double support. The vertical GRF shows an M-shaped double peak: the first peak, during loading response, is about 1.0-1.2 x BW and reflects weight acceptance and deceleration of the body; the intervening trough is about 0.7-0.8 x BW as the centre of mass passes over the stance foot; and the second peak, during push-off, is about 1.1 x BW. Running usually shows a single peak that can reach 2-3 x BW, because after flight enough impulse must be provided within a short contact time to lift the body.

真實案例：膝骨關節炎患者常出現第一峰降低、谷值升高，
即「不敢承重、走得僵硬」，雙峰變平。這不代表關節負荷低，
而可能是步速下降與共收縮增加的結果，須與步速一起解讀。

Real case: patients with knee osteoarthritis often show a lowered first peak and a raised trough, that is, reluctance to bear weight and stiff walking, so the double peak flattens. This does not mean the joint load is low; it may instead result from reduced walking speed and increased co-contraction, and must be interpreted together with walking speed.

## Deep Dive 2：逆動力學的逐段計算 Inverse Dynamics Chain

逆動力學由遠端向近端：先以足部 GRF 與足段參數求踝力矩，
再把踝的反作用力傳到小腿，求膝力矩，最後求髖力矩。
每一步都要列 ΣF = m·a 與 ΣM = Iα，並注意作用—反作用
方向相反。量測上，標記點與測力台是同步採樣，
所以 Q2 的選項 A 只是流程排序的最佳答案，
不代表先量完 GRF 才開始量角度；臨床系統通常以
100–200 Hz 攝影機與 1000 Hz 測力台同步記錄。

Inverse dynamics proceeds from distal to proximal: the ankle moment is first found from the foot GRF and foot-segment parameters, the ankle reaction force is then transferred to the shank to find the knee moment, and finally the hip moment is found. At each step, sum of F = m-a and sum of M = I-alpha must be written, with attention to action and reaction acting in opposite directions. In measurement, markers and the force plate are sampled synchronously, so option A in Q2 is merely the best answer for ordering the procedure and does not mean GRF is fully measured before angle measurement begins; clinical systems usually record synchronously with cameras at 100-200 Hz and a force plate at 1000 Hz.

 worked example：GRF 820 N 與垂直成 15°，前後分量
820 × sin15° ≈ 212 N。著地反應期此分量向後，
是煞車力 braking force，令質心減速；推蹬期則向前，
成為推進力 propulsive force。符號與時期必須一起報告。

Worked example: a GRF of 820 N at 15 degrees to the vertical has an anteroposterior component of 820 x sin 15 degrees, approximately 212 N. During loading response this component points backwards and is a braking force that decelerates the centre of mass; during push-off it points forwards and becomes a propulsive force. Sign and phase must be reported together.

## Deep Dive 3：六決定因素與質心軌跡 Determinants and COM Path

Saunders 1953 的六項是：骨盆水平旋轉、骨盆側傾、
支撐期膝屈曲、踝背屈與蹠屈的足踝機制、骨盆側移、
以及足部滾動。骨盆旋轉 ±4° 令前進側下肢的有效長度
在著地時較長、支撐中期相對較短，削平質心上升；
膝屈曲約 15° 在承重時壓低質心，抵消直腿越過支撐腳的上升。

The six items of Saunders (1953) are: horizontal pelvic rotation, pelvic lateral tilt, knee flexion during stance, the foot-ankle mechanism of ankle dorsiflexion and plantarflexion, lateral pelvic displacement, and foot roll-over. Pelvic rotation of plus or minus 4 degrees makes the effective length of the advancing lower limb longer at heel strike and relatively shorter in midstance, flattening the rise of the centre of mass; knee flexion of about 15 degrees lowers the centre of mass during weight acceptance, offsetting the rise as a straight leg passes over the stance foot.

但現代觀點提醒：質心起伏小不等於省力。Kuo 2007 指出
步間轉換的碰撞損失與推蹬功才是主要成本。考試答六決定因素
時要列全，討論時則應指出其解釋力的限度，這正是深度理解
與背誦的分界。

But the modern viewpoint cautions that small centre-of-mass excursion does not equal economy. Kuo (2007) pointed out that collision loss and push-off work in the step-to-step transition are the main costs. In an examination, all six determinants must be listed, while in discussion the limits of their explanatory power should be noted; this is exactly the dividing line between deep understanding and memorisation.

## Deep Dive 4：骨彎曲、扭轉與骨折形態 Bending, Torsion, Fracture

三點彎曲中央彎矩最大，M = FL/4，應力在外表面最大、
中性軸為零。圓截面 I = πd⁴/64，c = d/2，所以
Z = πd³/32。直徑加倍，Z 增為 8 倍，同一彎矩下應力降為
八分之一；這解釋了骨膜下沉積 periosteal apposition
為何如此有效：材料放得越遠離中性軸，抗彎越強。

In three-point bending the bending moment is greatest at the centre, M = FL/4, and stress is greatest at the outer surface and zero at the neutral axis. For a circular cross-section I = pi d to the fourth over 64 and c = d/2, so Z = pi d cubed over 32. When the diameter doubles, Z increases eightfold and the stress under the same bending moment falls to one eighth; this explains why periosteal apposition is so effective: the farther material is placed from the neutral axis, the stronger the bending resistance.

扭轉時剪應力在表面最大，主拉應力與軸成 45°，
脆性材料沿主拉應力垂直面開裂，形成螺旋骨折；
滑雪時固定靴令脛骨扭轉，是經典臨床案例。
彎曲則造成橫斷或蝶形骨折，壓縮造成粉碎，
骨折形態本身就是載荷模式的證據。

In torsion, shear stress is greatest at the surface and the principal tensile stress acts at 45 degrees to the axis, so a brittle material cracks along the plane perpendicular to the principal tensile stress, forming a spiral fracture; a fixed ski boot twisting the tibia is the classic clinical case. Bending, by contrast, causes transverse or butterfly fractures, and compression causes comminution; the fracture pattern itself is evidence of the loading mode.

## Deep Dive 5：螺釘設計與安全係數 Screw Design Trade-offs

螺釘拉伸應力 σ = 4F/(πd²)，直徑影響是平方關係。
但固定失效更常發生在骨—螺紋界面：骨質疏鬆時螺紋剝脫
pull-out 強度下降，加粗螺釘雖增加接觸面積，
卻移除更多骨質並擴大應力集中孔。設計要同時檢查
螺釘本體、骨界面與整體構造剛度。

Screw tensile stress is sigma = 4F/(pi d squared), so diameter has a squared effect. But fixation failure more often occurs at the bone-thread interface: in osteoporosis, pull-out strength falls, and although a thicker screw increases contact area, it also removes more bone and enlarges the stress-concentration hole. Design must check the screw body, the bone interface and the stiffness of the whole construct at the same time.

真實案例：老年髖部骨折的拉力螺釘 lag screw 設計，
重點不是螺釘本身斷裂，而是切出 cut-out 穿出股骨頭。
這說明「安全係數大於 1.5」若只算螺釘材料，
會漏掉真正的失效模式。好的 BME 答案必須先問：
失效發生在哪裡？

Real case: in lag screw design for hip fractures in older adults, the key issue is not fracture of the screw itself but cut-out through the femoral head. This shows that a safety factor greater than 1.5, if calculated only for the screw material, misses the true failure mode. A good BME answer must first ask: where does failure occur?

---

## Answer Key 答案鍵

### MCQ Answers 選擇題答案

| Q | Answer | Key Point 重點 |
|---|--------|----------------|
| 1 | **C** (20%) | 兩段雙支撐各約 10%，合計約 20% |
| 2 | **A** | GRF 與角度同步量測，再逆動力學求力矩 |
| 3 | **C** (1.1 × BW) | 第一峰約 1.0–1.2 × BW |
| 4 | **B** (1.3 m/s) | v = 1.4 × 110 / 120 ≈ 1.28 m/s |
| 5 | **B** | 倒單擺動能—位能交換 |
| 6 | **B** (πd³/32) | I = πd⁴/64，c = d/2 |
| 7 | **D** (62%) | 離趾即支撐期結束 |
| 8 | **C** | 螺旋骨折來自扭轉主拉應力 |
| 9 | **B** | Iα 是角加速度所需力矩 |
| 10 | **C** (2–3 × BW) | 跑步單峰、接觸時間短 |

### Short Answer Solutions 簡答題解答

**SQ1**：著地反應期約 0–12%，由著地到對側腳離地，
即第一段雙支撐。關鍵事件：GRF 迅速升至第一峰，
膝屈曲約 15° 吸收衝擊，身體重量由一腳轉移到另一腳。

SQ1: loading response occupies about 0-12%, from heel strike until the opposite foot leaves the ground, that is, the first period of double support. Key events: the GRF rises rapidly to its first peak, the knee flexes about 15 degrees to absorb impact, and body weight is transferred from one foot to the other.

**SQ2**：60° = 1.047 rad。(a) ω_avg = 1.047 / 0.2
= 5.24 rad/s。(b) 由靜止等加速，ω_f = 2ω_avg
= 10.47 rad/s。(c) α = 10.47 / 0.2 = 52.4 rad/s²。
注意：若初角速度不為零，(b)(c) 必須改用一般公式。

SQ2: 60 degrees = 1.047 rad. (a) omega_avg = 1.047 / 0.2 = 5.24 rad/s. (b) With uniform acceleration from rest, omega_f = 2 omega_avg = 10.47 rad/s. (c) alpha = 10.47 / 0.2 = 52.4 rad/s squared. Note: if the initial angular velocity is not zero, (b) and (c) must use the general formulae instead.

**SQ3**：六決定因素見 Deep Dive 3。骨盆旋轉令前進側髖
向前送出，等效延長步幅而不必把質心抬得更高，
減少約 0.5 cm 量級的垂直上升。

SQ3: for the six determinants, see Deep Dive 3. Pelvic rotation sends the advancing-side hip forwards, effectively lengthening the stride without raising the centre of mass higher, reducing the vertical rise by on the order of 0.5 cm.

**SQ4**：M_max = 500 × 0.2 / 4 = 25 N·m；
σ_max = 25 × 0.015 / (2.5 × 10⁻⁸) = 15 MPa。

**SQ5**：機制包括疼痛迴避、股四頭肌無力、骨贅與僵硬
限制活動度、以及減少屈曲以維持穩定。詳見詳解 9。

SQ5: mechanisms include pain avoidance, quadriceps weakness, osteophytes and stiffness limiting range of motion, and reduced flexion to maintain stability. See Detailed Explanation 9 for details.

### Problem Solutions 計算題解答

**PQ1**：(b) 簡化模型 M_knee ≈ M_ankle + Iα
= 30 + 0.006 ≈ 30 N·m；但完整計算必須加入 GRF 與
重力對膝的力矩，簡化值只示範慣性項很小。
(c) F_ap = 820 sin15° ≈ 212 N，著地期為煞車力。
(d) 股四頭肌力 F_q = 40 / 0.05 = 800 N；
關節反作用約 800 + 700 ≈ 1500 N，約 2.2 × BW，
顯示肌肉力令關節接觸力遠大於體重分量。

PQ1: (b) In the simplified model, M_knee is approximately M_ankle + I-alpha = 30 + 0.006, approximately 30 N·m; but a complete calculation must add the moments of the GRF and gravity about the knee, and the simplified value only demonstrates that the inertial term is small. (c) F_ap = 820 sin 15 degrees, approximately 212 N, which is a braking force during loading. (d) The quadriceps force F_q = 40 / 0.05 = 800 N; the joint reaction is about 800 + 700, approximately 1500 N, about 2.2 x BW, showing that muscle force makes the joint contact force far larger than the body-weight component.

**PQ2**：(a) A = π(2 mm)² = 12.57 mm²，
σ = 500 / 12.57 ≈ 39.8 MPa。
(b) 螺紋剪切面積約 π × 5 × 0.5 × 5 = 39.3 mm²，
剝脫力約 30 × 39.3 ≈ 1179 N。
(c) σ_max = 2.0 × 39.8 = 79.6 MPa，
對 120 MPa 的安全係數約 1.51；但此比較把螺釘應力
與骨屈服強度相比，只屬教學估計，實務須分開檢查
螺釘材料與骨界面。(d) 面積比 (6/4)² = 2.25，
應力降至約 17.7 MPa。

PQ2: (a) A = pi (2 mm) squared = 12.57 mm squared, and sigma = 500 / 12.57, approximately 39.8 MPa. (b) The thread shear area is about pi x 5 x 0.5 x 5 = 39.3 mm squared, and the stripping force is about 30 x 39.3, approximately 1179 N. (c) sigma_max = 2.0 x 39.8 = 79.6 MPa, giving a safety factor against 120 MPa of about 1.51; but this comparison sets screw stress against bone yield strength and is only a teaching estimate, whereas in practice the screw material and the bone interface must be checked separately. (d) The area ratio is (6/4) squared = 2.25, and the stress falls to about 17.7 MPa.

---

## 詳解 1：雙支撐與跑步的界線

步行定義上永遠至少一腳著地，雙支撐合計約 20%；
速度增加，雙支撐縮短，至跑步出現騰空期而為零。
GRF 因此由雙峰變單峰：騰空期 GRF 為零，
著地後必須在約 0.2 秒接觸時間內提供支撐體重的衝量，
峰值自然升至 2–3 × BW。Q1、Q10 考的是同一件事。

By definition, walking always has at least one foot on the ground, and double support totals about 20%; as speed increases, double support shortens, until in running a flight phase appears and it becomes zero. The GRF therefore changes from double-peaked to single-peaked: during flight the GRF is zero, and after landing the impulse supporting body weight must be provided within a contact time of about 0.2 seconds, so the peak naturally rises to 2-3 x BW. Q1 and Q10 test the same point.

## 詳解 2：步速計算與步幅陷阱

v = 步幅 × 步頻 / 120 = 1.4 × 110 / 120 ≈ 1.28 m/s。
若誤把 1.4 m 當步長，會算出 2.57 m/s，整整一倍。
臨床報告必須註明 stride 還是 step，否則復健進步
可能只是定義錯誤造成的假象。

v = stride length x cadence / 120 = 1.4 x 110 / 120, approximately 1.28 m/s. If 1.4 m were mistakenly treated as step length, the result would be 2.57 m/s, exactly double. Clinical reports must state whether stride or step is meant, otherwise rehabilitation progress may be merely an artefact of a definitional error.

## 詳解 3：逆動力學量測順序

正確流程是同步量測標記點與 GRF，計算關節角度、
速度、加速度，再逐段求淨力矩。Q2 選項 A 最接近，
但嚴格說角度與 GRF 不是先後關係。肌電圖可補充
肌肉活化資訊，卻不能取代測力台直接量 GRF。

The correct procedure is to measure markers and GRF synchronously, compute joint angles, velocities and accelerations, and then solve segment by segment for the net moments. Option A in Q2 comes closest, but strictly speaking angles and GRF are not in a before-and-after relationship. Electromyography can supplement information about muscle activation, but it cannot replace direct GRF measurement by a force plate.

## 詳解 4：能量回收為何不完全

倒單擺交換只能回收一部分：著地碰撞令質心速度方向
突變，損失動能；軟組織與鞋底吸收能量；擺動腿需要
加速與減速。Donelan 2002 顯示推蹬做功可減少碰撞損失，
所以時機與方向比單純軌跡平滑更重要。

Inverted-pendulum exchange recovers only part of the energy: heel-strike collision abruptly changes the direction of centre-of-mass velocity and loses kinetic energy; soft tissues and shoe soles absorb energy; and the swing leg must be accelerated and decelerated. Donelan (2002) showed that push-off work can reduce collision loss, so timing and direction matter more than trajectory smoothness alone.

## 詳解 5：骨盆旋轉的幾何

骨盆寬約 0.28 m，旋轉 4° 令前進側髖向前約
0.14 × sin4° ≈ 0.01 m。著地時腿較傾斜、支撐中期
較直，質心上升被削平約 0.5 cm 量級。
數字不大，但每步累積，代謝意義不可忽略。

The pelvis is about 0.28 m wide, and rotation through 4 degrees moves the advancing-side hip forwards by about 0.14 x sin 4 degrees, approximately 0.01 m. The leg is more inclined at heel strike and straighter in midstance, so the rise of the centre of mass is flattened by on the order of 0.5 cm. The number is small, but accumulated over every step, its metabolic significance cannot be ignored.

## 詳解 6：慣性項何時可忽略

支撐期 α = 2 rad/s²、I = 0.003，Iα = 0.006 N·m，
相對踝力矩 30 N·m 可忽略。但擺動末期小腿快速減速，
α 可達數十 rad/s²，慣性項升至 0.1 N·m 量級以上，
且重力力矩同時重要。判斷標準是與外力力矩比較，
不是背「慣性永遠可忽略」。

During stance, alpha = 2 rad/s squared and I = 0.003, so I-alpha = 0.006 N·m, negligible compared with an ankle moment of 30 N·m. But in late swing the shank decelerates rapidly and alpha can reach tens of rad/s squared, raising the inertial term to the order of 0.1 N·m or more, while the gravitational moment is important at the same time. The criterion is comparison with the external-force moment, not memorising that inertia can always be neglected.

## 詳解 7：截面模數推導

I = πd⁴/64，c = d/2，Z = I/c = πd³/32。
直徑加倍，Z 增為 2³ = 8 倍。骨幹稍增粗，
抗彎能力大幅上升；反之，骨膜下吸收令直徑縮小，
骨折風險上升得比質量流失更快。

I = pi d to the fourth over 64 and c = d/2, so Z = I/c = pi d cubed over 32. When the diameter doubles, Z increases by a factor of 2 cubed = 8. Slight thickening of the bone shaft greatly increases bending resistance; conversely, endosteal resorption reduces the diameter, and fracture risk rises faster than mass is lost.

## 詳解 8：螺旋骨折與主應力

扭轉產生純剪，主拉應力方向與骨軸成 45°，
裂紋面垂直於主拉應力，繞骨幹形成螺旋。
見到螺旋骨折，應追問扭轉機制與固定端，
例如滑雪靴固定足部、身體旋轉跌倒。

Torsion produces pure shear, the principal tensile stress acts at 45 degrees to the bone axis, and the crack plane is perpendicular to the principal tensile stress, wrapping around the shaft to form a helix. On seeing a spiral fracture, one should ask about the twisting mechanism and the fixed end, for example a ski boot fixing the foot while the body rotates in a fall.

## 詳解 9：骨關節炎與擺動期屈曲

競爭機制有四：疼痛令患者迴避屈曲；骨贅與囊膜僵硬
機械性限制；股四頭肌無力令控制不足；減少屈曲可降低
不穩定感。鑑別方法包括被動活動度、肌力測試與疼痛
位置。只答「因為痛」而不提接觸應力 σ = F/A 與
活動度限制，屬背誦層次。

There are four competing mechanisms: pain makes the patient avoid flexion; osteophytes and capsular stiffness impose a mechanical limit; quadriceps weakness impairs control; and reduced flexion lessens the sense of instability. Ways to distinguish them include passive range of motion, muscle-strength testing and pain location. Answering only that it hurts, without mentioning contact stress sigma = F/A and limitation of range of motion, is at the level of memorisation.

## 詳解 10：加粗螺釘的代價

4 mm 應力 39.8 MPa，6 mm 面積 2.25 倍，
應力約 17.7 MPa。但骨孔同時加大，應力集中、
骨量移除與應力遮蔽增加，剝脫與切出風險未必下降。
最佳直徑要同時滿足螺釘強度、骨界面與骨保存，
這正是分歧 3 的設計含義。

The stress at 4 mm is 39.8 MPa; at 6 mm the area is 2.25 times larger and the stress is about 17.7 MPa. But the bone hole also enlarges, and stress concentration, bone removal and stress shielding increase, so the risks of pull-out and cut-out do not necessarily fall. The optimal diameter must simultaneously satisfy screw strength, the bone interface and bone preservation, which is exactly the design implication of Disagreement 3.

---

## Self-Scoring Guide 自我評分指引

| Score 分數 | Grade 等級 | Interpretation 解讀 |
|-------|-------|----------------|
| 85–100 | A | Excellent — 準備進入 Week 15 |
| 70–84 | B | Good — 複習答錯主題 |
| 55–69 | C | Satisfactory — 重讀筆記與 Deep Dive |
| < 55 | D | Needs significant review — 先重做公式推導 |

## 延伸閱讀 Further Reading

- Saunders 1953：六個步態決定因素的原始論述。

Saunders (1953): the original account of the six determinants of gait.

- Cavagna 1976：步行與跑步的能量交換量測。

Cavagna (1976): measurements of energy exchange in walking and running.

- Perry 1992：臨床步態分析與各期肌肉活動。

Perry (1992): clinical gait analysis and muscle activity in each phase.

- Winter 2009：逆動力學與肢段參數的標準教材。

Winter (2009): the standard textbook on inverse dynamics and segment parameters.

- Currey 2002：骨的結構、強度與韌性。

Currey (2002): the structure, strength and toughness of bone.

- Kuo 2007：步間轉換與步行力學的現代觀點。

Kuo (2007): the modern viewpoint on step-to-step transition and walking mechanics.

複習時請把每道錯題對應回一個心智模型：是模型選錯、
力臂漏列、單位錯誤，還是把淨力矩誤解為單一肌肉力？
能說出錯誤類型，才算真正完成 Week 14。

When revising, map every wrong question back to one mental model: was the model chosen wrongly, was a moment arm omitted, was there a unit error, or was the net moment misunderstood as the force of a single muscle? Only when you can name the type of error have you truly completed Week 14.
