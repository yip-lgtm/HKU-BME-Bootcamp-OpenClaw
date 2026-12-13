# Week 14 Code Lab — Kinematics, Gait, and Bone Fracture

> **課程 Course**: BMED2600 · W14 Kinematics 運動學
> **Dependencies 依賴套件**: `numpy`, `scipy`, `matplotlib`, `pandas`
> **Estimated time 預計時間**: 3–4 hours
> **Learning goal 學習目標**: 處理 motion capture 動作捕捉數據、計算 joint angles 關節角度、
> 做 inverse dynamics 逆動力學分析、解讀 ground reaction force 地面反作用力，
> 並把步態負荷連繫到 bone fracture 骨骼骨折力學。

本實驗不是「畫幾條曲線交功課」。步態分析的每一步都在回答同一個工程問題：
**身體如何把肌肉力量，經骨骼與關節，轉換成向前移動，同時不跌倒、不骨折？**
程式只是工具；真正要學的是量度鏈 measurement chain 如何一步步把
marker 座標變成角度、把角度與力台數據變成力矩、再把力矩變成臨床判斷。
任何一步的定義、符號約定 sign convention 或濾波選擇出錯，結論就會反轉。

先修正原稿三個常見錯誤，之後所有練習都用修正版：

1. 正常步行 stance phase 站立期約佔步態週期 **62%**、swing phase 擺動期約 **38%**
   （Perry 1992 的分期：loading response 0–12%、midstance 12–31%、
   terminal stance 31–50%、pre-swing 50–62%、initial swing 62–75%、
   mid-swing 75–87%、terminal swing 87–100%）。原稿同時寫 60/40 又寫 62% toe-off，
   兩者不一致；本版統一用 62/38，60/40 只作粗略記憶。
2. 70 kg 人體重 BW = 70 × 9.81 = **687 N**，不是 700 N（用 g = 10 是估算，要註明）。
3. 扭轉練習中 `tau_ult` 必須先定義後使用；原稿次序會直接拋出 `NameError`。
   另外 COM 能量回收率 recovery 不能用「總能量峰谷差除以 KE、PE 時間積分」，
   正確定義見 Deep Dive 5。

## 中英對照術語表 Terminology

| English | 中文 | 定義要點 |
|---|---|---|
| kinematics | 運動學 | 只描述位置、速度、加速度，不問力 |
| kinetics | 動力學（力學） | 描述力、力矩與運動的因果關係 |
| gait cycle | 步態週期 | 同一隻腳兩次 initial contact 之間 |
| stride / step | 步幅（跨步）/ 步長 | stride = 兩步；step = 左右腳各一步 |
| stance phase | 站立期 | 腳接觸地面，約 0–62% |
| swing phase | 擺動期 | 腳離地前擺，約 62–100% |
| ground reaction force, GRF | 地面反作用力 | 力台量得，垂直分量呈雙峰 M 形 |
| centre of pressure, COP | 壓力中心 | GRF 作用點在足底的位置 |
| joint angle | 關節角度 | 相鄰兩節段 segment 的相對角度 |
| inverse dynamics | 逆動力學 | 由運動 + 外力反推淨關節力矩 |
| net joint moment | 淨關節力矩 | 所有肌肉、韌帶作用的總和，非單一肌肉 |
| segment inertial parameters | 節段慣性參數 | 質量、質心位置、轉動慣量 |
| moment arm | 力臂 | 力線到關節中心的垂直距離 |
| centre of mass, COM | 質心 | 全身質量加權平均位置 |
| section modulus | 截面模量 | 抗彎能力 Z = I/c，單位 m³ |
| fracture toughness | 斷裂韌性 | K_IC，抵抗裂紋擴展的能力 |

```mermaid
flowchart TD
    A[Marker 座標] --> B[濾波與重建]
    B --> C[節段座標系]
    C --> D[關節角度]
    E[力台 GRF 與 COP] --> F[逆動力學]
    D --> F
    G[節段慣性參數] --> F
    F --> H[淨關節力矩與功率]
    H --> I[臨床與設計判斷]
```

## Lab Setup 實驗設定

```bash
pip install numpy scipy matplotlib pandas
```

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, filtfilt
from scipy.interpolate import interp1d

plt.rcParams["axes.grid"] = True
G = 9.81          # m/s^2，重力加速度
M_BODY = 70.0     # kg
BW = M_BODY * G   # 686.7 N，體重
T_STRIDE = 1.09   # s，約 110 steps/min 時的 stride time
```

注意採樣率 sampling rate 的分工：marker 系統常用 100–250 Hz，
力台常用 1000 Hz。兩者做逆動力學前必須同步 synchronise 並重採樣 resample，
否則 heel strike 瞬間的力與角度錯位幾毫秒，力矩峰值就會失真。

## 5 個核心心智模型

### 模型 1：倒立擺 Inverted Pendulum — 步行是受控跌倒（Cavagna 1977）

- **機制 Mechanism**：站立期身體近似一支剛性倒立擺，繞支撐腳踝向前滾動；
  質心在 midstance 最高、速度最慢，在 double support 雙支撐期最低、速度最快，
  動能與勢能反相交換，如鐘擺。
- **BME 應用**：解釋為何步行比跑步省力、為何義肢 prosthesis 要模仿踝的推蹬 push-off。
- **具體數字**：質心垂直起伏約 4–5 cm（峰谷差），70 kg 人勢能變化
  mgΔh = 70 × 9.81 × 0.045 ≈ 31 J；Cavagna 1977 量得能量回收率約 60–65%。

### 模型 2：節段鏈 Segment Chain — 身體是鉸接剛體鏈（Winter 2009）

- **機制**：把足、小腿、大腿看成以關節鉸接的剛體 rigid bodies，
  每段有質量分數 mass fraction、質心位置與迴轉半徑 radius of gyration。
- **BME 應用**：逆動力學由足開始逐段向上遞推，得到踝、膝、髖淨力矩。
- **具體數字**：Winter 2009 參數——足 1.37% BW 質量、小腿 4.33%、大腿 10.3%；
  70 kg 人即足約 0.96 kg、小腿 3.03 kg、大腿 7.21 kg。

### 模型 3：力臂決定力矩 Moment Arm Rules（Perry 1992）

- **機制**：關節力矩 = GRF × 力臂。GRF 向量相對關節中心的位置，
  決定肌肉群要伸展還是屈曲來抵抗；COP 由足跟移向足尖，力臂符號隨之改變。
- **BME 應用**：膝關節炎患者用外側楔形鞋墊 lateral wedge 把 COP 外移，
  減小膝內收力矩 knee adduction moment。
- **具體數字**：terminal stance 時 GRF 約 1.1 BW ≈ 755 N，COP 在踝前方約 0.12 m，
  踝蹠屈力矩約 755 × 0.12 ≈ 91 N·m，即約 1.3 N·m/kg，與文獻峰值一致。

### 模型 4：雙支撐轉移 Double Support Transition — 最貴的一步（Donelan 2002）

- **機制**：步與步之間質心速度方向要由向下向前，改為向上向前，
  前腳制動、後腳推蹬同時做功，這是步行代謝成本的主要來源。
- **BME 應用**：解釋為何短步高頻或長步低頻都更耗能，存在最優步頻。
- **具體數字**：Donelan 2002 顯示推蹬做功約佔步行機械功大半；
  速度 1.4 m/s、步長 0.75 m 時每步轉移功約 15–25 J。

### 模型 5：空心管骨 Hollow Tube — 骨是輕量化抗彎結構（Currey 2002）

- **機制**：長骨骨幹是中空管，材料遠離中性軸 neutral axis，
  以最少質量換取最大截面二次矩 I；同時骨是活組織，會依負荷重塑 remodelling。
- **BME 應用**：骨折固定鋼板、髓內釘 intramedullary nail 的設計都源於此。
- **具體數字**：股骨幹外徑 30 mm、內徑 15 mm，I ≈ 3.73 × 10⁻⁸ m⁴，
  截面模量 Z ≈ 2.49 × 10⁻⁶ m³；皮質骨抗壓強度約 170–200 MPa，
  抗拉約 120–150 MPa，剪切約 65 MPa——骨怕扭轉多於怕壓縮。

```mermaid
mindmap
  root((步態力學))
    倒立擺
      能量交換
      質心軌跡
    節段鏈
      慣性參數
      逆動力學
    力臂
      COP 移動
      淨力矩
    雙支撐
      推蹬做功
      代謝成本
    空心管骨
      抗彎截面
      骨折模式
```

## 3 個根本分歧

### 分歧 1：淨力矩足夠嗎，還是必須估計單一肌肉力？

- **甲方（Winter 2009 傳統）**：淨關節力矩由量測直接推導，假設最少、可重現，
  足以做臨床分類與術前術後比較；肌肉力分配是冗餘問題 redundant problem，
  無唯一解，估計只會引入模型假設。
- **乙方（Delp 2007 的 OpenSim 路線）**：淨力矩掩蓋共同收縮 co-contraction；
  兩組肌肉同時用力時淨力矩可以是零，但關節接觸力 joint contact force 很大，
  對軟骨退化至關重要，必須用肌肉骨骼模型估計。
- **含義 Implication**：問「邊組肌肉出問題」要用模型；問「治療前後有否改善」，
  淨力矩更可靠。報告必須寫明自己答的是哪一條問題。

### 分歧 2：皮膚 marker 能代表骨骼運動嗎？

- **甲方**：貼在皮膚的 marker 加上剛體簇 cluster 與最佳化，
  軟組織偽影 soft tissue artefact 可壓到數毫米，足以做常規臨床步態分析。
- **乙方（骨針與透視研究）**：大腿軟組織移動可達 10–20 mm，
  膝內外翻角度誤差可達數度；涉及手術決策的橫斷面角度應以影像為準。
- **含義**：矢狀面角度（屈伸）較可信，橫斷面旋轉最不可信；
  解讀報告時先看平面，再看數字。

### 分歧 3：步行省力是因為鐘擺交換，還是因為推蹬時機？

- **甲方（Cavagna 1977）**：倒立擺動能—勢能交換回收約六成能量，
  這是步行經濟性的核心。
- **乙方（Kuo 2007）**：交換只是表象；真正成本在雙支撐期速度方向轉移，
  推蹬若在前腳制動之前完成可省力，時機錯了再多交換也補不回。
- **含義**：設計步行輔助裝置時，推蹬的**時機**與**方向**往往比推力大小更重要；
  這直接影響外骨骼 exoskeleton 的控制策略。

## 10 個深度問題

1. 為何垂直 GRF 是雙峰 M 形，中間的谷值約 0.7–0.8 BW，而不是平坦的 1 BW？
2. 同一條 GRF 曲線，為何踝力矩在 loading response 是背屈方向、
   terminal stance 卻變成強大蹠屈方向？用 COP 與力臂解釋。
3. 膝角度在站立期有約 15–20° 屈曲「loading response knee flexion」，
   若膝完全鎖直伸展，GRF 衝擊與能量成本會如何改變？
4. 逆動力學由足向上遞推時，節段質量誤差 20% 對踝、膝、髖力矩的影響為何遞減或遞增？
5. Marker 座標噪聲只有 1 mm，為何二次微分求加速度後噪聲可以淹沒訊號？
   濾波截止頻率 cutoff 選 6 Hz 與 15 Hz 各犧牲甚麼？
6. 為何跑步沒有 double support、垂直 GRF 變成單峰且達 2–3 BW，
   而步行在速度超過約 2.5 m/s 後自然轉為跑步？
7. 股骨同樣受力，為何扭轉骨折是螺旋形 spiral、彎曲骨折是橫形 transverse？
   用主應力 principal stress 方向解釋。
8. 骨質疏鬆使皮質骨變薄 30%，抗彎強度下降是否也是 30%？用 Z 的幾何關係計算。
9. 左右對稱指數 symmetry index 小於 10% 就算正常——這個門檻有何統計與臨床盲點？
10. 若力台與 marker 系統時間錯位 20 ms，heel strike 附近的膝力矩會出現甚麼假象？
    如何在數據中偵測？

```mermaid
sequenceDiagram
    participant M as Marker 系統
    participant F as 力台
    participant P as 處理程式
    participant C as 臨床人員
    M->>P: 座標 200 Hz
    F->>P: GRF 與 COP 1000 Hz
    P->>P: 同步與重採樣
    P->>P: 濾波與逆動力學
    P->>C: 角度與力矩曲線
    C->>C: 對照常模判斷
```


## Deep Dive 1 步態週期與地面反作用力 Gait Cycle and GRF（Exercise 1）

步態週期以同一隻腳 initial contact 為 0% 與 100%。
垂直 GRF 的雙峰來自質心加速度：loading response 時身體「跌」向支撐腳，
需要額外向上加速，第一峰約 1.1–1.2 BW；midstance 質心越過支撐腳如倒立擺頂點，
向心加速度向下，GRF 跌至約 0.7–0.8 BW 的谷值；terminal stance 推蹬加速，
第二峰再升至約 1.1–1.2 BW。牛頓第二定律把這件事寫死：

$$
F_{z}(t) - m g = m a_{z}(t)
$$

其中 $F_z$ 是垂直 GRF（N），$m$ 是體質量（kg），$g = 9.81$ m/s²，
$a_z$ 是質心垂直加速度（m/s²）。數值例：第一峰 1.2 BW = 824 N，
則 $a_z = (824 - 687)/70 = 1.96$ m/s²，約 0.2 g——峰值不是「體重變重」，
而是質心被向上加速。整步平均 $F_z$ 必須等於 BW，否則人會逐漸沉入或飛起，
這是檢查力台校準的第一道關卡。

前後方向 AP GRF 先負（制動 braking，約 −0.15 BW）後正（推進 propulsion，
約 +0.18 BW），全步積分（衝量 impulse）近似為零（勻速步行）。

```python
def synthetic_grf(t_frac):
    """以關鍵點三次插值生成垂直 GRF（單位 BW），t_frac 為 0-1 步態分數。"""
    pct = [0.00, 0.05, 0.12, 0.20, 0.31, 0.40, 0.50, 0.62, 0.80, 1.00]
    val = [0.00, 0.80, 1.15, 0.95, 0.75, 0.90, 1.12, 0.00, 0.00, 0.00]
    f = interp1d(pct, val, kind="cubic", bounds_error=False, fill_value=0.0)
    return np.clip(f(t_frac), 0, None)

t = np.arange(0, T_STRIDE, 0.001)          # 1000 Hz 力台採樣
frac = t / T_STRIDE
grf_z = synthetic_grf(frac) * BW           # N
grf_ap = np.where(frac < 0.31,
                  -0.15 * BW * np.sin(np.pi * frac / 0.31),
                  0.18 * BW * np.sin(np.pi * (frac - 0.31) / 0.31))
grf_ap[frac >= 0.62] = 0.0                 # 擺動期無接觸力

print(f"第一/二峰約 {grf_z.max():.0f} N = {grf_z.max()/BW:.2f} BW")
print(f"站立期 {0.62*T_STRIDE:.3f} s，擺動期 {0.38*T_STRIDE:.3f} s")
print(f"AP 衝量 {np.trapezoid(grf_ap, t):.2f} N·s（勻速應接近 0）")
```

**真實案例**：膝關節置換術後患者常見第一峰降低、谷值升高——曲線「變平」，
代表不敢把體重壓上患肢、質心起伏減小。只看峰值會漏診，
要同時看雙峰形態與左右對稱性（Sutherland 2002 的常模資料庫正是這樣用）。

```mermaid
graph LR
    IC[Initial contact] --> LR[Loading response]
    LR --> MS[Midstance]
    MS --> TS[Terminal stance]
    TS --> PS[Pre-swing]
    PS --> SW[Swing]
    SW --> IC
```

## Deep Dive 2 關節角度計算 Joint Angles from Markers（Exercise 2）

三個 marker 定義一個關節角：近端 proximal、關節中心、遠端 distal。
兩節段向量 $\mathbf{v}_1$、$\mathbf{v}_2$ 的夾角由點積求得，
符號由叉積（2D 時的 z 分量）決定屈伸方向：

$$
\theta = \operatorname{atan2}\left( (\mathbf{v}_1 \times \mathbf{v}_2)_z,\ \mathbf{v}_1 \cdot \mathbf{v}_2 \right)
$$

用 `atan2` 而非 `arccos` 是關鍵：`arccos` 只給 0–180° 的絕對值，
分不清屈曲與伸展，也分不清內翻與外翻。$\theta$ 的正負完全取決於
座標系與向量次序的約定，報告必須寫明「正值 = 屈曲」還是「正值 = 伸展」，
這是步態文獻最常見的互相比錯來源。

數值例：大腿向量指向下前方、小腿向量指向下後方，膝屈曲 20° 時
兩向量夾角的補角即屈曲角；程式要輸出的是解剖角 anatomical angle，
不是幾何夾角本身，兩者相差 180° 的定義轉換必須寫在函數文件裡。

```python
def joint_angle_deg(p_prox, p_joint, p_dist):
    """矢狀面關節角（度）。正值定義為屈曲 flexion，需與報告約定一致。"""
    v1 = np.asarray(p_joint) - np.asarray(p_prox)   # 近端節段
    v2 = np.asarray(p_dist) - np.asarray(p_joint)   # 遠端節段
    cross_z = v1[0] * v2[1] - v1[1] * v2[0]
    dot = float(np.dot(v1, v2))
    return np.degrees(np.arctan2(cross_z, dot))

# 合成一週期角度曲線（教學用，形狀依 Perry 1992 常模）
pct = np.linspace(0, 100, 200)
hip = 25 * np.cos(np.radians(3.6 * pct)) - 5        # 約 +20 屈曲至 -10 伸展
knee = (18 * np.exp(-((pct - 15) / 8) ** 2)         # 站立期屈曲峰
        + 62 * np.exp(-((pct - 72) / 10) ** 2))     # 擺動期屈曲峰約 60 度
ankle = (12 * np.exp(-((pct - 45) / 12) ** 2)       # 背屈峰
         - 18 * np.exp(-((pct - 62) / 6) ** 2))     # 推蹬蹠屈
for name, ang in [("Hip 髖", hip), ("Knee 膝", knee), ("Ankle 踝", ankle)]:
    print(f"{name}: {ang.min():.1f} 至 {ang.max():.1f} 度，活動範圍 {np.ptp(ang):.1f} 度")
```

**真實案例**：腦癱兒童的 stiff-knee gait 僵直膝步態，擺動期膝屈曲峰
由正常約 60° 跌至 30° 以下，腳尖拖地；治療決策（肉毒桿菌注射、
股直肌轉移手術）直接建基於這條曲線的峰值與時機。

## Deep Dive 3 逆動力學 Inverse Dynamics（Exercise 3）

逆動力學由最遠端的足開始，逐段用牛頓—歐拉方程向上遞推。
對每個節段：合力 = 質量 × 質心加速度；合力矩 = 轉動慣量 × 角加速度。
踝力矩的簡化式（矢狀面、忽略足重與慣性時）是：

$$
M_{\text{ankle}} = F_z \cdot d_x - F_x \cdot d_z
$$

其中 $F_z$、$F_x$ 是 GRF 垂直與前後分量（N），
$d_x$、$d_z$ 是 COP 相對踝關節中心的前後與垂直距離（m），
$M$ 單位 N·m。數值例：terminal stance $F_z = 755$ N、COP 在踝前 0.12 m，
$M = 755 \times 0.12 \approx 91$ N·m，方向使足背屈，
故蹠屈肌（腓腸肌、比目魚肌）必須產生等量反向力矩——
這就是「淨力矩」告訴我們的肌肉群需求，但不是單一肌肉的力。

完整遞推要加上節段重量與慣性項；Winter 2009 的參數表是入門標準，
de Leva 1996 依性別與年齡修正，精度要求高時應選用合適人群的參數。

```python
SEGMENTS = {  # Winter 2009：質量分數、質心位置分數、迴轉半徑分數
    "foot":  dict(mass_frac=0.0137, com_frac=0.50,  gyr_frac=0.475, length=0.25),
    "shank": dict(mass_frac=0.0433, com_frac=0.433, gyr_frac=0.526, length=0.42),
    "thigh": dict(mass_frac=0.103,  com_frac=0.433, gyr_frac=0.540, length=0.43),
}
for seg in SEGMENTS.values():
    seg["mass"] = M_BODY * seg["mass_frac"]
    seg["inertia"] = seg["mass"] * (seg["gyr_frac"] * seg["length"]) ** 2

cop_x = -0.05 + 0.20 * np.clip(frac / 0.62, 0, 1)   # COP 由踝後 5cm 移至踝前 15cm
ankle_moment = grf_z * cop_x - grf_ap * 0.08        # 踝高約 8 cm
ankle_moment[frac >= 0.62] = 0.0
print(f"踝蹠屈力矩峰值約 {ankle_moment.max():.0f} N·m "
      f"= {ankle_moment.max()/M_BODY:.2f} N·m/kg（常模約 1.3-1.5）")
```

**真實案例**：跟腱斷裂修復後，踝蹠屈力矩峰值與推蹬功率長期低於健側，
患者以髖屈肌代償「拉」腿前擺；復康進度用力矩對稱性量化，
比單看「行得快唔快」敏感得多（Neptune 2009 的代償分析）。

```mermaid
stateDiagram-v2
    [*] --> Stance
    Stance --> DoubleSupport: 對側腳著地
    DoubleSupport --> Swing: 本側腳離地
    Swing --> Stance: 本側腳著地
    Stance --> Swing: 無雙支撐即跑步
```

## Deep Dive 4 骨骼骨折力學 Bone Fracture Mechanics（Exercise 4）

長骨骨幹近似中空圓管。彎曲時最大應力在外表面，
三點彎曲 three-point bending 的最大彎矩在跨中：

$$
\sigma_{\max} = \frac{M c}{I} = \frac{M}{Z}, \qquad
I = \frac{\pi}{64}\left(D^4 - d^4\right), \qquad Z = \frac{I}{D/2}
$$

其中 $M$ 是彎矩（N·m），$I$ 是截面二次矩（m⁴），$Z$ 是截面模量（m³），
$D$、$d$ 是外、內徑（m）。數值例：股骨幹 $D = 30$ mm、$d = 15$ mm，
$I = \frac{\pi}{64}(0.03^4 - 0.015^4) \approx 3.73 \times 10^{-8}$ m⁴，
$Z \approx 2.49 \times 10^{-6}$ m³。跨距 0.40 m、皮質骨屈服應力 120 MPa 時，
三點彎曲屈服力 $F = 4\sigma Z / L = 4 \times 120\times10^6 \times 2.49\times10^{-6} / 0.40
\approx 3.0$ kN，約 4.4 BW——跌倒側向撞擊髖部很容易超過。

扭轉時剪應力 $\tau = T R / J$，$J = 2I$（圓管）；
皮質骨剪切強度約 65 MPa，遠低於抗壓強度，
故滑雪時腳被固定、身體扭轉造成螺旋骨折，是經典機制。
軸向壓縮屈服力 $F = \sigma A$，$A = \frac{\pi}{4}(D^2-d^2) \approx 5.3\times10^{-4}$ m²，
$F \approx 120\times10^6 \times 5.3\times10^{-4} \approx 64$ kN——
骨幾乎不會純壓碎，骨折幾乎總是彎曲或扭轉主導（Currey 2002）。

```python
D, d_in, L = 0.030, 0.015, 0.40          # m，股骨幹幾何
sigma_y, tau_ult = 120e6, 65e6           # Pa，先定義後使用
A = np.pi / 4 * (D**2 - d_in**2)
I = np.pi / 64 * (D**4 - d_in**4)
Z = I / (D / 2)
J = np.pi / 32 * (D**4 - d_in**4)
F_bend_yield = 4 * sigma_y * Z / L      # 三點彎曲屈服力
T_ult = tau_ult * J / (D / 2)            # 扭轉極限扭矩
F_axial_yield = sigma_y * A              # 軸向壓縮屈服力
print(f"A={A*1e6:.0f} mm2, I={I*1e12:.0f} mm4, Z={Z*1e9:.2f}e-9 m3")
print(f"彎曲屈服 {F_bend_yield/1000:.2f} kN，扭轉極限 {T_ult:.0f} N·m，"
      f"軸壓屈服 {F_axial_yield/1000:.0f} kN")
```

**真實案例**：老年跌倒髖部骨折多為股骨頸彎曲型骨折；
預防除了補鈣，更有效的是髖部護墊 hip protector 分散撞擊力、
與肌力訓練減少跌倒——力學分析直接指向介入點。

```mermaid
classDiagram
    class Segment {
        +mass_frac
        +com_frac
        +gyr_frac
        +inertia()
    }
    class Foot
    class Shank
    class Thigh
    Segment <|-- Foot
    Segment <|-- Shank
    Segment <|-- Thigh
    class Joint {
        +angle_deg
        +moment_Nm
        +power_W
    }
    Foot --> Joint : ankle
    Shank --> Joint : knee
    Thigh --> Joint : hip
```

## Deep Dive 5 質心軌跡與能量 COM Trajectory and Energy（Exercise 5）

質心垂直起伏約 4–5 cm、左右擺動約 4 cm（峰谷差）。
動能與勢能反相：質心最高時前進速度最慢。能量回收率 recovery 的正確定義
（Cavagna 1977）比較「若無交換所需的總正功」與「實際總能量正功」：

$$
R = \frac{W_k + W_p - W_{\text{ext}}}{W_k + W_p} \times 100\%
$$

其中 $W_k$、$W_p$ 分別是動能與勢能曲線所有上升段的總和（J），
$W_{\text{ext}}$ 是總機械能曲線上升段總和（J）。
數值例：$W_k = 28$ J、$W_p = 31$ J、$W_{\text{ext}} = 24$ J，
$R = (59-24)/59 \approx 59\%$，與文獻約 60–65% 相符。
原稿用時間積分做分母是錯的：積分單位是 J·s，不是功。

代謝成本 metabolic cost 約 3–3.5 J/(kg·m)（淨值），
70 kg 人以 1.4 m/s 步行約 70 × 1.4 × 3.3 ≈ 323 W 代謝功率，
遠高於機械功率——肌肉效率與等長收縮成本都在其中，
不能用機械能直接換算「卡路里」。

```python
def positive_work(energy):
    """曲線所有上升段總和（J），能量回收率定義所需。"""
    return np.sum(np.clip(np.diff(energy), 0, None))

tt = np.linspace(0, T_STRIDE, 400)
h_com = 1.00 + 0.022 * np.sin(4 * np.pi * tt / T_STRIDE)   # 每步起伏一次
v_fwd = 1.40 - 0.08 * np.sin(4 * np.pi * tt / T_STRIDE)   # 高點最慢，反相
KE = 0.5 * M_BODY * v_fwd**2
PE = M_BODY * G * h_com
Wk, Wp, Wext = positive_work(KE), positive_work(PE), positive_work(KE + PE)
R = (Wk + Wp - Wext) / (Wk + Wp) * 100
print(f"Wk={Wk:.1f} J, Wp={Wp:.1f} J, Wext={Wext:.1f} J, 回收率 R={R:.0f}%")
```

**真實案例**：帕金森病患者步態質心起伏減小、步長縮短，
能量回收率下降，行走更耗力；節律聽覺提示 rhythmic auditory cueing
恢復步長後，回收率與步速同步改善，是可量度的治療終點。

```mermaid
flowchart LR
    A[質心最低] --> B[動能最大]
    B --> C[越過支撐腳]
    C --> D[質心最高]
    D --> E[勢能最大]
    E --> F[向前跌落]
    F --> A
```


## 詳解 1 垂直 GRF 為何雙峰

由 $F_z - mg = m a_z$：loading response 質心向下速度要被煞停並向上加速，
$a_z > 0$，$F_z$ 衝至約 1.15 BW（70 kg 即約 790 N）；
midstance 質心如倒立擺越頂，向心加速度 $v^2/L$ 向下，
$v = 1.4$ m/s、腿長 $L \approx 0.9$ m，$a_z \approx -2.2$ m/s²，
$F_z = 70 \times (9.81 - 2.2) \approx 533$ N ≈ 0.78 BW，正是谷值；
terminal stance 推蹬再向上加速，第二峰約 1.12 BW。
全步平均必須等於 687 N，這是守恆檢查：若平均偏離 BW 超過 2%，
先查力台歸零與體重輸入，不要急著解釋生理。

## 詳解 2 COP 移動與踝力矩方向反轉

Initial contact 時 COP 在踝後方約 5 cm，GRF 線在踝後，
產生蹠屈方向外力矩，脛骨前肌 tibialis anterior 離心收縮控制足掌放下，
避免 foot slap 足掌拍地。Midstance 後 COP 移至踝前方，
力臂變號，外力矩改為背屈方向，腓腸肌—比目魚肌群接手。
Terminal stance COP 在踝前約 12–15 cm、$F_z \approx 755$ N，
力矩約 91–113 N·m（1.3–1.6 N·m/kg），是全步最大淨力矩。
同一條 GRF、方向反轉，純粹是力臂符號改變——這是模型 3 的核心演示。

## 詳解 3 站立期膝屈曲的避震作用

Loading response 膝屈曲約 15–20°，股四頭肌離心收縮吸收衝擊，
把 GRF 上升率 loading rate 攤長在約 100 ms 內。
若膝鎖直，衝擊瞬態 impact transient 可在 20–30 ms 內衝至高峰，
衝擊波直達髖與脊柱。能量上，膝屈曲吸收的功約每步 5–10 J，
部分在 midstance 伸展時回彈。臨床上「膝過伸 hyperextension」步態
（常見於中風後股四頭肌痙攣）正是失去這道避震，長期加速膝關節退化。

## 詳解 4 節段參數誤差的傳播

踝力矩主要由 GRF × 力臂決定，足質量只有 0.96 kg、重量約 9 N，
相對 755 N 的 GRF 微不足道，參數誤差 20% 只影響踝力矩約 1–2%。
向上遞推時，每段都要加上該段重量與慣性項，誤差逐段累積；
髖力矩還受大腿質量（7.21 kg）與角加速度影響，誤差可達 5–10%。
結論：踝力矩最可信、髖力矩最敏感；擺動期無 GRF，
力矩全靠慣性項，相對誤差最大，解讀擺動期力矩要保守。
這正是 Winter 2009 強調參數表適用人群的原因。

## 詳解 5 微分噪聲與濾波截止頻率

位置噪聲 $\epsilon \sin(2\pi f t)$ 二次微分後振幅放大 $(2\pi f)^2$ 倍：
1 mm、50 Hz 噪聲變成加速度噪聲 $0.001 \times (314)^2 \approx 99$ m/s²，
完全淹沒真實訊號。步態運動本身頻寬約低於 6 Hz（Winter 2009 的殘差分析），
故 marker 常用 6 Hz 低通；但 heel strike 衝擊含高頻成分，
力台數據要用 15–50 Hz，否則第一峰被削平。
兩者截止頻率不一致會在逆動力學產生假力矩尖峰，
原則是：力與運動學的濾波要協調，並在報告寫明截止頻率與階數。

```python
def lowpass(x, fs, cutoff=6.0, order=4):
    """零相位 Butterworth 低通；filtfilt 無相位延遲，適合步態數據。"""
    b, a = butter(order, cutoff / (fs / 2), btype="low")
    return filtfilt(b, a, x)
```

## 詳解 6 步行轉跑步的力學門檻

跑步定義上無雙支撐、有騰空期 flight phase，質心如彈簧—質量系統
spring-mass（Blickhan 1989），垂直 GRF 單峰達 2–3 BW，
動能與勢能同相（最低點速度最慢），靠肌腱彈性回彈省力。
步行倒立擺要求向心加速度 $v^2/L \le g$，否則支撐腳要「拉」住地面；
$v_{\max} = \sqrt{gL} = \sqrt{9.81 \times 0.9} \approx 3.0$ m/s，
實際人在 Froude 數約 0.5、即約 2.0–2.5 m/s 已主動轉跑，
因為步行推蹬成本隨速度陡升，跑步反而更省代謝能（Kuo 2007）。

## 詳解 7 骨折形態與主應力方向

彎曲時外表面受拉應力 $\sigma = Mc/I$，裂紋垂直於拉應力擴展，
形成橫形 transverse 骨折。扭轉時表面處於純剪切，
主拉應力方向與骨長軸成 45°，裂紋沿主拉應力垂直面螺旋推進，
形成螺旋形 spiral 骨折。軸向壓縮加彎曲則常見斜形 oblique 或粉碎性 comminuted。
所以 X 光骨折形態本身就是受傷機制的記錄：
法醫與臨床醫生由形態反推受力方向，工程師由受力預測形態，兩邊用同一套力學。

## 詳解 8 皮質骨變薄的非線性後果

$Z$ 對幾何極敏感。外徑固定 30 mm、內徑由 15 mm 擴至 21 mm
（皮質厚度由 7.5 mm 減至 4.5 mm，薄了 40%）：
$I$ 由 $3.73\times10^{-8}$ 跌至 $\frac{\pi}{64}(0.03^4-0.021^4)
\approx 3.02\times10^{-8}$ m⁴，$Z$ 下降約 19%；
若同時骨材料強度因骨質疏鬆下降 20%，總抗彎能力下降約 35%。
反過來說，骨膜外表面沉積少量新骨（外徑 30 → 32 mm）
$I$ 增幅遠大於質量增幅——這是負重運動抗骨質疏鬆的幾何基礎，
也是 Wolff 1892 骨重塑定律的工程詮釋。

## 詳解 9 對稱指數的盲點

$SI = 2|X_L - X_R|/(|X_L| + |X_R|) \times 100\%$。
盲點一：雙側同時變差時 SI 仍可小於 10%，「對稱地差」被誤判正常。
盲點二：分母接近零的量（如 AP 衝量）SI 會爆炸，必須改用絕對差。
盲點三：10% 門檻源於健康人變異，不分年齡與速度；
步速本身改變所有力矩峰值，比較前必須先控制速度。
正確做法：SI 加上與常模的絕對比較，兩者缺一不可。

```python
def symmetry_index(left, right):
    """對稱指數 %；分母過小時回傳 nan，避免假性爆炸。"""
    denom = abs(left) + abs(right)
    return 200 * abs(left - right) / denom if denom > 1e-9 else float("nan")
```

## 詳解 10 時間錯位的假象與偵測

力與角度錯位 20 ms，相當於步態週期約 2%。
Heel strike 後 GRF 在約 50 ms 內由 0 衝至 0.8 BW，
錯位使程式把大 GRF 配上尚未屈曲的膝角度與錯誤力臂，
膝力矩出現尖銳假峰，方向甚至反轉。偵測方法：
檢查 GRF 上升起點與足跟 marker 垂直速度歸零時刻是否一致；
檢查踝力矩在 initial contact 前是否非零（擺動期應近乎零）；
檢查全步平均 $F_z$ 是否等於 BW。三道檢查有一道不過，
先修同步，不要解釋數據。

## Lab Report Checklist 實驗報告清單

| Task | 內容 | 產出檔案 |
|---|---|---|
| ☐ Ex 1 | 步態週期 GRF 雙峰與 AP 制動/推進 | `W14_gait_cycle_analysis.png` |
| ☐ Ex 2 | 髖/膝/踝角度曲線與活動範圍 | `W14_joint_angles.png` |
| ☐ Ex 3 | 逆動力學淨關節力矩（註明符號約定） | `W14_joint_moments.png` |
| ☐ Ex 4 | 股骨彎曲/扭轉/軸壓失效比較 | `W14_bone_fracture_modes.png` |
| ☐ Ex 5 | 質心軌跡與能量回收率 | `W14_COM_energy.png` |
| ☐ 檢查 | 全步平均 GRF = BW、擺動期力矩 ≈ 0 | 報告方法段 |
| ☐ 檢查 | 濾波截止頻率、採樣率、同步方法已寫明 | 報告方法段 |

報告寫作要求：每幅圖要有單位、符號約定與一句臨床解讀；
數字要與常模比較（Perry 1992、Winter 2009），
不要只寫「曲線如圖所示」。誤差討論必須提及軟組織偽影、
節段參數適用性與濾波選擇——這三項是本週評分重點。

## Extension Challenge 延伸挑戰

載入公開步態數據集（如 SimTK 或 PhysioNet 的步態數據），
重做 Ex 2–3 的角度與力矩分析，計算峰值力矩的對稱指數，
並回答：你的數據中哪一個關節最不對稱？是力臂、GRF 還是角度造成？
再把步速提高 20% 重算，檢查踝力矩峰值與能量回收率如何改變，
用 Donelan 2002 的雙支撐轉移觀點解釋結果。
最後把股骨幾何換成骨質疏鬆情境（內徑 21 mm），
重算三點彎曲屈服力，評估跌倒骨折風險增加了多少倍。

## 參考學者 References

- Wolff 1892 — 骨重塑定律，骨依負荷方向重組。
- Cavagna 1977 — 步行能量回收率的鐘擺交換量測。
- Blickhan 1989 — 跑步彈簧—質量模型。
- Perry 1992 — 步態分期與臨床常模。
- de Leva 1996 — 修正版節段慣性參數。
- Currey 2002 — 骨的力學性質與骨折。
- Donelan 2002 — 雙支撐推蹬做功與步行成本。
- Sutherland 2002 — 臨床步態分析常模資料庫。
- Delp 2007 — OpenSim 肌肉骨骼建模平台。
- Kuo 2007 — 步行成本的力學解釋。
- Neptune 2009 — 步態代償與肌肉功能分析。
- Winter 2009 — 步態生物力學與節段參數標準教材。
