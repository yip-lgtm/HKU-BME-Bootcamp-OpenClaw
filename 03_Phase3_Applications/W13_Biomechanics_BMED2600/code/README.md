# Week 13 — Computational Biomechanics: Stress, Strain, Viscoelasticity

## BMED2600 Biomechanics Code Lab｜生物力學程式實驗

> 課程定位：本週把材料力學的應力、應變與構成模型，轉化為可計算、可檢查、可重現的 Python 實驗。重點不是把公式背熟，而是知道每個模型在甚麼組織、甚麼時間尺度、甚麼應變範圍內可信，以及單位或邊界條件出錯時結果會如何失真。
>
> Course identity: W13 Biomechanics, BMED2600. Prerequisites are mechanics of materials and a basic Python scientific stack. The snippets below are self-contained teaching code using only `math` and `numpy`; paste each block into a notebook or a file named `biomechanics_lab.py` and run it section by section.

### 本週學習成果 Learning outcomes

完成本實驗後，你應能：

1. 用 Hooke 定律與主應力分析估算皮質骨 cortical bone 的安全係數 safety factor。
2. 區分 Maxwell、Kelvin–Voigt 與 Standard Linear Solid 在潛變 creep 和應力鬆弛 stress relaxation 上的預測。
3. 用 Gibson–Ashby 冪律 scaling law 解釋骨密度下降為何造成不成比例的剛度下降。
4. 用應力強度因子 stress intensity factor 與 Paris 定律估算裂紋臨界長度及疲勞壽命。
5. 用 Fung 與 Gent 模型描述肌腱 tendon 的 J 型應力—應變曲線。
6. 用雙相理論 biphasic theory 估算軟骨 cartilage 受壓時流體流出的時間尺度。
7. 在每段程式中明確寫出單位、參數來源與適用範圍，避免把示範參數誤當成臨床常數。

### 中英對照術語表 Terminology

| English | 中文 | 本週含義 |
|---|---|---|
| stress | 應力 | 單位面積上的內力，常用 MPa |
| strain | 應變 | 長度變化除以原長，無因次 |
| Young's modulus | 楊氏模數 | 小應變線性區的應力／應變斜率 |
| anisotropy | 各向異性 | 性質隨方向改變 |
| creep | 潛變 | 定應力下應變隨時間增加 |
| stress relaxation | 應力鬆弛 | 定應變下應力隨時間下降 |
| viscoelasticity | 黏彈性 | 同時具有彈性與時間相依耗散 |
| trabecular bone | 骨小樑／鬆質骨 | 多孔網狀骨組織 |
| apparent density | 表觀密度 | 包含孔隙在內的平均密度 |
| fracture toughness | 斷裂韌性 | 抵抗裂紋失穩擴展的能力 |
| fatigue crack growth | 疲勞裂紋擴展 | 循環載荷下裂紋逐步變長 |
| hyperelasticity | 超彈性 | 由應變能函數導出非線性應力 |
| locking stretch | 鎖定伸長 | 網絡鏈接近完全拉直的模型極限 |
| poroelasticity | 多孔彈性 | 多孔固體與孔隙流體耦合 |
| aggregate modulus | 聚合模數 | 軟骨受限壓縮的平衡剛度 |
| permeability | 滲透率 | 流體穿過組織基質的容易程度 |
| safety factor | 安全係數 | 強度或屈服值除以工作應力 |

### 單位約定 Unit conventions

- 應力與模數：MPa 或 GPa；`1 GPa = 1000 MPa = 1 N/mm² × 1000`，而 `1 MPa = 1 N/mm²`。
- 應變：小數形式，例如 2% 寫成 `0.02`，不要寫成 `2`。
- 裂紋長度：公式中若 $K$ 用 MPa√m，裂紋長度必須用 m；程式介面可接受 mm，但函數內要轉換。
- 時間：秒 s；鬆弛時間 relaxation time $\tau$ 必須與時間同單位。
- 密度：g/cm³；相對密度 relative density 是無因次比值。

---

## 5 個核心心智模型

### 模型 1：Hookean 固體是基準線，不是組織的全部真相

- 學者與年份：Hooke 1678 提出彈性回復的早期表述，Cauchy 1827 建立連續介質應力框架，Reilly 1975 系統量測皮質骨彈性常數。
- 機制 mechanism：小應變下，應力近似與應變成正比；方向不同，模數不同，所以皮質骨常用橫向各向同性 transversely isotropic 或正交各向異性 orthotropic 模型。
- BME 應用：植入物周邊骨應力、股骨頸骨折風險、有限元素模型的第一版材料卡 material card。
- 具體數字：縱向模數 $E_L\approx18$ GPa，橫向模數 $E_T\approx10$ GPa，剪切模數 $G_{LT}\approx3.3$ GPa，Poisson 比 $\nu_{LT}\approx0.30$；拉伸屈服約 115–125 MPa，極限拉伸強度約 180–200 MPa，失效應變約 1.5%。

各向同性簡化式為：

$$
\sigma_{ij}=\lambda\varepsilon_{kk}\delta_{ij}+2\mu\varepsilon_{ij}
$$

其中 $\sigma_{ij}$ 是應力張量，$\varepsilon_{ij}$ 是小應變張量，$\delta_{ij}$ 是 Kronecker delta，$\lambda$ 與 $\mu$ 是 Lamé 常數。由 $E=18$ GPa、$\nu=0.30$ 得 $\mu=E/[2(1+\nu)]=6.92$ GPa；但皮質骨實測剪切模數約 3.3 GPa，差異正好提醒我們：各向同性假設不能同時擬合所有方向。

### 模型 2：黏彈性三模型分辨「流走、延遲、部分鬆弛」

- 學者與年份：Maxwell 1867、Voigt 1892、Fung 1972 分別奠定串聯、並聯與生物軟組織準線性黏彈性的重要表述。
- 機制 mechanism：彈簧代表可回復變形，黏壺 dashpot 代表速率相依耗散；串聯與並聯的拓撲不同，長時間行為完全不同。
- BME 應用：肌腱與韌帶鬆弛、軟骨短時載荷、手術縫線或支架的定應變應力衰減。
- 具體數字：若 Standard Linear Solid 的 $E_1=400$ MPa、$E_2=200$ MPa、$\tau=10$ s，在 3% 定應變下應力由 18 MPa 鬆弛至 12 MPa；10 s 時約 14.2 MPa。

Maxwell 模型為：

$$
\sigma+\frac{\eta}{E}\dot{\sigma}=\eta\dot{\varepsilon}
$$

其中 $\eta$ 是黏度，$\dot{\sigma}$ 與 $\dot{\varepsilon}$ 是時間導數。Kelvin–Voigt 模型為 $\sigma=E\varepsilon+\eta\dot{\varepsilon}$。前者定應變時應力可鬆弛至零，後者定應力時潛變有上限但定應變不鬆弛；Standard Linear Solid 兩者兼有部分表現。

### 模型 3：Gibson–Ashby 定律把骨小樑看成可縮放的泡沫

- 學者與年份：Gibson 1997 與 Ashby 1997 系統整理細胞固體 cellular solids 的密度—剛度冪律。
- 機制 mechanism：孔隙率上升時，承載骨小樑變細、彎曲更明顯，有效模數以相對密度的冪次下降。
- BME 應用：骨質疏鬆 osteoporosis 風險、椎體強度估算、3D 列印骨支架孔隙設計。
- 具體數字：用本實驗校準式 $E^*=0.5E_s(\rho^*)^2$，$E_s=18$ GPa；表觀密度 0.30 g/cm³、固相密度 1.9 g/cm³ 時 $E^*\approx224$ MPa，密度減半至 0.15 g/cm³ 時只剩約 56 MPa。

$$
E^*=CE_s\left(\frac{\rho_{app}}{\rho_s}\right)^n
$$

其中 $E^*$ 是多孔骨有效模數，$C$ 是與結構有關的校準係數，$n$ 常接近 2，$\rho_{app}$ 是表觀密度，$\rho_s$ 是骨基質固相密度。係數 $C$ 不是宇宙常數，換部位、方向或量測方法就要重新校準。

### 模型 4：裂紋尖端場決定骨折，Paris 定律決定疲勞累積

- 學者與年份：Irwin 1958 發展應力強度因子框架，Paris 1963 提出疲勞裂紋擴展冪律，Ritchie 2009 總結骨的多尺度韌化機制。
- 機制 mechanism：平均應力相同時，裂紋越長，尖端應力集中越強；循環載荷使裂紋每週期前進一小段。
- BME 應用：應力性骨折 stress fracture、植入物疲勞、骨水泥裂紋與人工關節鬆動風險。
- 具體數字：皮質骨斷裂韌性 $K_{IC}\approx4$ MPa√m；遠場拉應力 80 MPa、幾何因子 $Y=0.65$ 時，臨界裂紋長度約 1.88 mm。

$$
K_I=Y\sigma\sqrt{\pi a},\qquad \frac{da}{dN}=C(\Delta K)^m
$$

其中 $a$ 是裂紋長度，$N$ 是循環數，$\Delta K$ 是應力強度因子幅值，$C$ 與 $m$ 是材料及環境相依的疲勞參數。當 $K_I\ge K_{IC}$，線彈性斷裂力學預測裂紋失穩。

### 模型 5：Fung–Gent 超彈性描述膠原組織的 J 型曲線

- 學者與年份：Fung 1967 提出指數型軟組織模型，Gent 1996 提出具鎖定伸長的網絡模型，Mow 1980 建立軟骨雙相理論。
- 機制 mechanism：低應變時膠原捲曲 crimp 被拉直，剛度低；纖維對齊後剛度急升；接近鎖定伸長時，模型應力快速增加。
- BME 應用：肌腱修復、韌帶移植物、血管壁與皮膚的非線性有限元素模型。
- 具體數字：示範 Gent 參數 $E_0=800$ MPa、$\varepsilon_L=0.15$；應變 4% 時應力約 43.6 MPa，切線模數已明顯高於初始值。

$$
\sigma=\frac{E_0\varepsilon}{1-\varepsilon/\varepsilon_L}
$$

其中 $E_0$ 是初始切線模數尺度，$\varepsilon_L$ 是鎖定應變。分母趨近零時應力發散，所以程式必須檢查 $\varepsilon<\varepsilon_L$，而且真實組織通常在到達鎖定點前已損傷或斷裂。

---

## 3 個根本分歧

### 分歧 1：骨小樑是隨機泡沫，還是定向設計的晶格？

- 泡沫派最強論點：Gibson 1997 的相對密度冪律只需密度便能估算平均模數，適合快速篩查與工程設計；密度減半、剛度約變成四分之一的預測具有清楚臨床直覺。
- 晶格派最強論點：同密度骨組織若骨小樑方向、板狀／棒狀比例與連通性不同，強度可相差很大；fabric tensor 結構張量與各向異性程度能解釋密度解釋不了的變異。
- 含義 implication：臨床風險模型只用 DXA 骨密度會漏掉結構退化；研究模型應同時報告密度、方向與微結構，程式輸出也要標明是均質化平均值而非單根骨小樑應力。

### 分歧 2：骨與軟骨的時間相依性來自固體黏彈性，還是孔隙流體流動？

- 固體黏彈性派最強論點：乾燥或去脂骨仍可出現應力鬆弛，膠原分子滑動與基質黏性本身就能耗散能量；Prony 級數可直接用於有限元素計算。
- 多孔彈性派最強論點：Mow 1980 的雙相理論能解釋軟骨受壓時載荷先由流體壓力承擔、其後流體流出而固體基質變形的全過程，並預測尺寸越大、平衡越慢。
- 含義 implication：若主因是流體，改變滲透率或試樣厚度會改變鬆弛時間；若主因是固體，改變膠原交聯更關鍵。實驗設計必須控制厚度、排水邊界與水合狀態，否則擬合出的 $\tau$ 沒有可比性。

### 分歧 3：骨失效應使用連續損傷變量，還是顯式微裂紋？

- 連續損傷派最強論點：把微損傷均質化為損傷變量 $D$，可放入全股骨有限元素模型，計算成本低，適合比較植入物設計與載荷情境。
- 顯式裂紋派最強論點：Ritchie 2009 所描述的裂紋橋接、偏轉與未斷韌帶橋接是離散機制，均質化會抹掉韌化來源，也難以預測裂紋路徑。
- 含義 implication：全骨尺度用連續損傷、局部尺度用顯式裂紋的多尺度耦合最合理；報告結果時要分清「平均剛度下降」與「單一裂紋失穩」不是同一失效判準。

---

## 10 個深度問題

1. 為甚麼皮質骨橫向模數約為縱向的 55%，而不能只用孔隙率差異解釋？
2. Maxwell 模型在 $t=\tau$ 時潛變應變是多少，為甚麼它不適合描述長時間承載的肌腱？
3. 骨小樑密度下降 25% 時，為甚麼剛度下降約 44%，這對骨質疏鬆篩查有何含義？
4. 初始裂紋 0.5 mm、臨界裂紋 1.6 mm、最大應力 60 MPa 時，如何用 Paris 定律估算疲勞壽命？
5. Gent 模型的鎖定應變 $\varepsilon_L$ 與實驗失效應變 $\varepsilon_f$ 有何本質分別？
6. 為甚麼 Kelvin–Voigt 模型預測不到應力鬆弛，卻仍可用於某些軟骨短時問題？
7. 給定三維應力張量，如何求主應力、von Mises 應力與安全係數？
8. Fung 準線性黏彈性為甚麼叫 quasi-linear，它調和了哪兩個實驗觀察？
9. 受限壓縮 confined compression 中，多孔彈性解釋如何改變對軟骨模數的解讀？
10. 膠原組織拉伸有 toe region，為甚麼壓縮曲線通常沒有同樣明顯的趾部？

---

## Deep Dive 1 皮質骨各向異性與主應力計算

皮質骨由骨單位 osteon、哈弗氏管 Haversian canal 與層狀膠原—礦物複合結構組成。縱向載荷沿骨單位長軸傳遞，橫向載荷則要跨越更多管腔與界面，因此 $E_L\approx18$ GPa 而 $E_T\approx10$ GPa。Reilly 1975 的量測至今仍是教學基準，但年齡、部位、含水量與應變率都會改變數值。

主應力是應力張量的特徵值 eigenvalues。對對稱張量，可用 `numpy.linalg.eigvalsh` 求解；von Mises 等效應力為：

$$
\sigma_{vM}=\sqrt{\frac{1}{2}\left[(\sigma_x-\sigma_y)^2+(\sigma_y-\sigma_z)^2+(\sigma_z-\sigma_x)^2+6(\tau_{xy}^2+\tau_{yz}^2+\tau_{zx}^2)\right]}
$$

變量 $\sigma_x,\sigma_y,\sigma_z$ 是正應力，$\tau_{xy},\tau_{yz},\tau_{zx}$ 是剪應力。真實案例：股骨頸在步行時承受壓縮與剪切混合載荷；只看最大壓應力會忽略剪切對屈服判準的貢獻，von Mises 值提供單一可比較指標，但骨是各向異性且拉壓強度不同，所以它只是篩查工具，不是完整骨折判準。

```python
import numpy as np

def principal_and_von_mises(sigma_mpa):
    """Return sorted principal stresses and von Mises stress in MPa."""
    s = np.asarray(sigma_mpa, dtype=float)
    if s.shape != (3, 3):
        raise ValueError("stress tensor must be 3x3")
    if not np.allclose(s, s.T):
        raise ValueError("stress tensor must be symmetric")
    principal = np.linalg.eigvalsh(s)  # ascending order
    vm = np.sqrt(0.5 * ((s[0,0]-s[1,1])**2 + (s[1,1]-s[2,2])**2 +
                        (s[2,2]-s[0,0])**2 +
                        6*(s[0,1]**2 + s[1,2]**2 + s[2,0]**2)))
    return principal, vm

sigma = [[-50, 10, 8], [10, -30, 5], [8, 5, -20]]
principal, vm = principal_and_von_mises(sigma)
print(principal)        # about [-55.05 -30.76 -14.19] MPa
print(round(vm, 2))     # 35.59 MPa
print(round(120 / vm, 2))  # safety factor about 3.37
```

程式檢查點：矩陣必須對稱；若輸入單位是 GPa，輸出也是 GPa，不能直接與 120 MPa 比較。安全係數 3.37 表示在此靜態示範載荷下離屈服尚遠，但跌倒衝擊、疲勞與骨質疏鬆都不在此計算內。

```mermaid
flowchart TD
    A[輸入應力張量] --> B[檢查對稱與單位]
    B --> C[求特徵值]
    C --> D[主應力]
    B --> E[計算 von Mises]
    E --> F[與屈服強度比較]
    F --> G[安全係數]
```

## Deep Dive 2 黏彈性模型與時間尺度

黏彈性的核心問題是：載荷維持多久？步行支撐期約零點幾秒，站立姿勢維持數分鐘，植入物周邊組織重塑則是數週。同一組織在不同時間尺度可表現得像硬固體、黏彈固體或近乎流體。Fung 1972 的貢獻，是把軟組織非線性彈性反應與時間相依鬆弛函數分開處理。

Standard Linear Solid 在定應變 $\varepsilon_0$ 下的鬆弛式為：

$$
\sigma(t)=E_1\varepsilon_0+E_2\varepsilon_0 e^{-t/\tau},\qquad \tau=\frac{\eta}{E_1+E_2}
$$

其中 $E_1$ 是長時間平衡彈簧，$E_2$ 是會鬆弛的彈簧臂，$\eta$ 是黏壺黏度。當 $E_1=400$ MPa、$E_2=200$ MPa、$\varepsilon_0=0.03$、$\tau=10$ s，初始應力 18 MPa，長時間 12 MPa，$t=\tau$ 時 14.21 MPa。真實案例：肌腱移植物固定後若維持長度不變，張力會鬆弛；外科固定張力不能只看手術當下讀數。

```python
import numpy as np

def sls_relaxation(t_s, eps0=0.03, e1_mpa=400, e2_mpa=200, tau_s=10):
    """Standard linear solid stress under step strain."""
    t = np.asarray(t_s, dtype=float)
    if np.any(t < 0) or tau_s <= 0:
        raise ValueError("time must be non-negative and tau positive")
    return eps0 * (e1_mpa + e2_mpa * np.exp(-t / tau_s))

def maxwell_creep(t_s, sigma0_mpa=10, e_mpa=500, eta_mpa_s=5000):
    """Maxwell creep strain under step stress; tau = eta/E = 10 s."""
    return sigma0_mpa / e_mpa + sigma0_mpa * np.asarray(t_s) / eta_mpa_s

for t in [0, 10, 30, 100]:
    print(t, round(float(sls_relaxation(t)), 2),
          round(float(maxwell_creep(t)), 4))
# Expected SLS MPa: 18.00, 14.21, 12.30, 12.00
# Expected Maxwell strain: 0.0200, 0.0400, 0.0800, 0.2200
```

最後一個 Maxwell 應變 22% 已超出肌腱生理範圍，正好示範模型外推的危險：方程式仍能算出數字，不代表組織真的能承受。

```mermaid
stateDiagram-v2
    [*] --> 未載荷
    未載荷 --> 瞬時彈性反應: 施加階躍載荷
    瞬時彈性反應 --> 鬆弛或潛變: 黏壺開始流動
    鬆弛或潛變 --> 平衡狀態: 時間遠大於 tau
    平衡狀態 --> 未載荷: 卸載並回復
    鬆弛或潛變 --> 損傷: 應變超過生理範圍
```

## Deep Dive 3 骨小樑密度、結構與骨質疏鬆

椎體主要由骨小樑承受壓縮。健康椎體表觀密度約 0.30 g/cm³，骨質疏鬆時可降至約 0.15 g/cm³。Gibson 1997 的冪律指出，密度減半不是剛度減半，而是接近變成四分之一；這解釋了為甚麼搬起日常物件也可能造成椎體壓迫性骨折。

使用 $E^*=CE_s(\rho_{app}/\rho_s)^n$，取 $C=0.5$、$E_s=18000$ MPa、$\rho_s=1.9$ g/cm³、$n=2$：

$$
E^*_{healthy}=0.5(18000)(0.30/1.9)^2\approx224\ \text{MPa}
$$

$$
E^*_{osteoporotic}=0.5(18000)(0.15/1.9)^2\approx56\ \text{MPa}
$$

真實案例：DXA 顯示骨密度只下降一成時，若結構同時由板狀變棒狀，實際強度下降可更大；QCT 有限元素分析把密度分布轉成逐元素模數，能捕捉局部弱區。程式中應把 $C$ 與 $n$ 寫成參數並做敏感度分析，而不是藏在公式裡。

```python
def trabecular_modulus_mpa(rho_app, rho_s=1.9, e_s_mpa=18000,
                           c=0.5, n=2.0):
    """Gibson-Ashby style estimate; c and n require site calibration."""
    if not 0 < rho_app <= rho_s:
        raise ValueError("apparent density must be in (0, rho_s]")
    return c * e_s_mpa * (rho_app / rho_s) ** n

for rho in [0.30, 0.225, 0.15]:
    print(rho, round(trabecular_modulus_mpa(rho), 1))
# Expected MPa: 224.4, 126.2, 56.1

ratio = trabecular_modulus_mpa(0.225) / trabecular_modulus_mpa(0.30)
print(round(ratio, 4))  # 0.5625 after 25 percent density loss
```

敏感度練習：把 $n$ 改為 1.5 與 2.5，比較密度減半的結果；若結論對 $n$ 極敏感，報告必須呈現範圍而非單點數字。

```mermaid
mindmap
  root((骨小樑強度))
    密度
      表觀密度
      礦化程度
    結構
      骨小樑方向
      板狀與棒狀
      連通性
    載荷
      壓縮方向
      跌倒衝擊
      疲勞循環
    評估
      DXA
      QCT
      有限元素
```

## Deep Dive 4 斷裂韌性、疲勞裂紋與應力性骨折

骨不是均勻脆性陶瓷：膠原塑性、裂紋橋接、裂紋偏轉與未斷韌帶會耗散能量，所以 $K_{IC}$ 約 2–6 MPa√m，教學常用 4 MPa√m。Paris 1963 的定律描述亞臨界裂紋在循環載荷下逐步擴展；跑者脛骨應力性骨折常經歷數週微損傷累積，而非一次載荷突然斷裂。

臨界裂紋長度由 $K_{IC}=Y\sigma\sqrt{\pi a_c}$ 反解：

$$
a_c=\frac{1}{\pi}\left(\frac{K_{IC}}{Y\sigma}\right)^2
=\frac{1}{\pi}\left(\frac{4}{0.65\times80}\right)^2
\approx1.88\ \text{mm}
$$

疲勞壽命要積分 $dN=da/[C(\Delta K)^m]$。以下用示範校準 $C=10^{-7}$ mm/cycle/(MPa√m)$^{3.5}$、$m=3.5$、$\sigma_{max}=60$ MPa、$R=0$，由 0.5 mm 積分至 1.6 mm，得到約 $8.5\times10^5$ 循環。這個 $C$ 只配合本例單位與條件，不能搬到其他材料或環境。

```python
import math

def critical_crack_mm(k_ic=4.0, sigma_mpa=80, y=0.65):
    a_m = (k_ic / (y * sigma_mpa)) ** 2 / math.pi
    return a_m * 1000

def paris_cycles(a0_mm=0.5, ac_mm=1.6, sigma_mpa=60, y=0.65,
                 c=1e-7, m=3.5, steps=20000):
    """Numerical midpoint integration; a in mm, K in MPa sqrt(m)."""
    da = (ac_mm - a0_mm) / steps
    total = 0.0
    for i in range(steps):
        a_mm = a0_mm + (i + 0.5) * da
        dk = y * sigma_mpa * math.sqrt(math.pi * a_mm / 1000)
        total += da / (c * dk ** m)
    return total

print(round(critical_crack_mm(), 2))       # 1.88 mm
print(f"{paris_cycles():.3e}")             # about 8.45e5 cycles
```

數值檢查：把 `steps` 加倍，結果應幾乎不變；若把 mm 誤當 m，$\Delta K$ 會大 $\sqrt{1000}\approx31.6$ 倍，壽命錯得離譜。這是本週最常見、也最危險的單位錯誤。

```mermaid
sequenceDiagram
    participant L as 循環載荷
    participant B as 骨基質
    participant C as 微裂紋
    participant R as 修復機制
    L->>B: 每步施加應力
    B->>C: 尖端應力集中
    C->>C: Paris 擴展
    R-->>C: 骨重塑修復
    C->>B: 到達臨界長度
    B-->>L: 失穩骨折
```

## Deep Dive 5 軟組織超彈性與軟骨雙相理論

肌腱拉伸曲線呈 J 型：toe region 約 0–2% 應變，膠原捲曲拉直；線性區約 2–4%，纖維承載；更高應變出現纖維滑動與微損傷，約 8–12% 可斷裂。Fung 1967 的指數模型與 Gent 1996 的鎖定模型都能產生剛度遞增，但參數意義不同。

Fung 型示範式 $\sigma=A(e^{B\varepsilon}-1)$ 中，$A$ 是應力尺度，$B$ 控制曲線陡峭程度；取 $A=25$ MPa、$B=20$、$\varepsilon=0.04$，得 $\sigma=25(e^{0.8}-1)\approx30.6$ MPa。Gent 示範式在同一應變得約 43.6 MPa。兩者都不是「真理」，必須用同一批實驗數據擬合並比較殘差。

軟骨則要加入流體。Mow 1980 雙相理論中，受限壓縮的平衡由聚合模數 $H_A\approx0.8$ MPa 描述，滲透率 $k\approx10^{-15}$ m⁴/(N·s)。擴散型時間尺度約為：

$$
\tau\sim\frac{h^2}{H_Ak}
=\frac{(2\times10^{-3})^2}{(0.8\times10^6)(10^{-15})}
\approx5000\ \text{s}\approx1.4\ \text{h}
$$

其中 $h$ 是軟骨厚度。真實案例：跑步每步接觸時間短，流體壓力承擔大部分載荷；久站時流體慢慢流出，固體基質變形增加。這解釋了為甚麼「軟骨模數」若不註明載荷時間與排水條件，幾乎沒有意義。

```python
import math

def fung_stress_mpa(eps, a_mpa=25, b=20):
    return a_mpa * (math.exp(b * eps) - 1)

def gent_stress_mpa(eps, e0_mpa=800, eps_lock=0.15):
    if eps >= eps_lock:
        raise ValueError("strain must stay below locking strain")
    return e0_mpa * eps / (1 - eps / eps_lock)

def cartilage_time_s(h_m=2e-3, ha_pa=0.8e6, k=1e-15):
    return h_m**2 / (ha_pa * k)

for eps in [0.01, 0.02, 0.04, 0.08]:
    print(eps, round(fung_stress_mpa(eps), 1),
          round(gent_stress_mpa(eps), 1))
print(round(cartilage_time_s()))  # 5000 s
```

模型選擇練習：用同一組肌腱數據分別擬合 Fung 與 Gent，畫殘差對應變的圖；若殘差在 toe region 系統性偏高，代表模型沒有捕捉捲曲拉直，而不是數據「不好」。

```mermaid
classDiagram
    class ConstitutiveModel
    class ElasticBone
    class ViscoelasticTendon
    class HyperelasticTendon
    class PoroelasticCartilage
    ConstitutiveModel <|-- ElasticBone
    ConstitutiveModel <|-- ViscoelasticTendon
    ConstitutiveModel <|-- HyperelasticTendon
    ConstitutiveModel <|-- PoroelasticCartilage
    ElasticBone : modulus GPa
    ViscoelasticTendon : relaxation time
    HyperelasticTendon : locking strain
    PoroelasticCartilage : permeability
```

---

## 詳解 1 橫向模數為何約為縱向的 55%

Reilly 1975 量得 $E_L\approx18$ GPa、$E_T\approx10$ GPa，比值 $10/18=0.56$。骨單位沿縱向排列，哈弗氏管也以縱向為主；橫向載荷跨越更多管腔、黏合線 cement line 與層間界面。膠原纖維在骨板 lamellae 中的方向分布亦偏向承受縱向拉伸。

若只用孔隙率估算，設橫向有效孔隙率 10%、縱向 4%，簡單面積折減比為 $(1-0.10)/(1-0.04)=0.94$，遠不足以解釋 0.56。還要乘上纖維方向效率比約 0.59，才得 $0.94\times0.59\approx0.55$。結論：各向異性是孔隙幾何與纖維方向共同造成，單一孔隙率不是完整解釋。

## 詳解 2 Maxwell 潛變與肌腱的矛盾

Maxwell 串聯模型定應力 $\sigma_0$ 下，應變是彈簧與黏壺兩部分之和：

$$
\varepsilon(t)=\frac{\sigma_0}{E}+\frac{\sigma_0}{\eta}t
$$

$\tau=\eta/E$。當 $t=\tau$，$\varepsilon=2\sigma_0/E$。取 $\sigma_0=10$ MPa、$E=500$ MPa，初始應變 2%，一個時間常數後變成 4%。問題在長時間：應變隨時間線性無界增長，肌腱會像黏性流體一樣不斷伸長；真實肌腱有平衡長度與部分回復，所以至少要用 Standard Linear Solid 或 Fung 1972 的準線性模型。

## 詳解 3 密度下降 25% 的非線性後果

Gibson–Ashby 冪律 $E^*\propto\rho^2$。密度變成原來的 0.75 倍時：

$$
\frac{E^*_{new}}{E^*_{old}}=(0.75)^2=0.5625
$$

即剛度下降 43.75%。用 Deep Dive 3 數字，表觀密度由 0.30 降至 0.225 g/cm³，模數由約 224 MPa 降至 126 MPa。臨床含義是：骨密度報告上的「小幅下降」可對應大幅力學弱化，而且 DXA 不直接量測骨小樑連通性，所以骨折風險評估要結合年齡、跌倒史與結構資訊。

## 詳解 4 Paris 定律疲勞壽命積分

先算 $\Delta K(a)=Y\Delta\sigma\sqrt{\pi a}$。本例 $Y=0.65$、$\Delta\sigma=60$ MPa，$a$ 由 0.5 mm 增至 1.6 mm。壽命為：

$$
N_f=\int_{0.5}^{1.6}\frac{da}{C[\Delta K(a)]^{3.5}}
$$

注意積分變量用 mm 時，$\Delta K$ 內的 $a$ 要換成 m。用示範 $C=10^{-7}$ mm/cycle/(MPa√m)$^{3.5}$ 數值積分得約 $8.45\times10^5$ 循環。若每腿每天約 5000 次主要載荷循環，約等於 169 天；但真實骨同時有修復，載荷幅值也變動，所以這是數量級估算，不是個人骨折預測。

## 詳解 5 鎖定應變不等於失效應變

Gent 1996 的 $\varepsilon_L$ 是模型參數：應變趨近它時，分母趨近零，應力與切線模數急升，象徵網絡鏈接近完全拉直。失效應變 $\varepsilon_f$ 是實驗觀察到的斷裂點，肌腱常約 8–12%。若擬合得 $\varepsilon_L=0.15$、$\varepsilon_f=0.11$，組織在到達數學鎖定點前已因纖維滑動、局部撕裂而失效。程式若允許 $\varepsilon\ge\varepsilon_L$，會輸出負應力或無限大，必須主動攔截。

## 詳解 6 Kelvin–Voigt 為何不鬆弛

Kelvin–Voigt 式 $\sigma=E\varepsilon+\eta\dot{\varepsilon}$ 中，彈簧與黏壺並聯。施加階躍應變後，$\dot{\varepsilon}$ 只在施加瞬間出現尖峰，其後為零，應力維持 $E\varepsilon_0$，沒有衰減項。它適合描述有界潛變：定應力下 $\varepsilon(t)=(\sigma_0/E)(1-e^{-t/\tau})$，$t=\tau$ 時達平衡值的 63.2%。軟骨短時受限壓縮可用它近似延遲變形，但若實驗顯示明顯鬆弛，就要改用 Standard Linear Solid 或雙相模型。

## 詳解 7 主應力與安全係數 worked example

應力張量為 $[[-50,10,8],[10,-30,5],[8,5,-20]]$ MPa。特徵值由小至大約 $-55.05$、$-30.76$、$-14.19$ MPa，全部為壓應力，但三者不相等，所以仍有剪切型等效應力。代入 von Mises 公式得約 35.59 MPa。以屈服強度 120 MPa 估算，安全係數 $120/35.59\approx3.37$。

要避免的錯誤：把主應力直接相加、忽略剪應力、或把壓縮屈服與拉伸屈服混用。骨的拉壓不對稱與各向異性意味著 3.37 只是教學篩查值；臨床或植入物設計需用方向相依強度與疲勞判準。

## 詳解 8 準線性黏彈性的「準」在哪裏

Fung 1972 把應力寫成瞬時非線性彈性反應與時間鬆弛函數的卷積 convolution。對應變歷史而言，積分形式是線性的；但瞬時應力—應變曲線本身是指數型非線性的，所以稱為 quasi-linear。它調和兩個觀察：不同應變率下曲線形狀呈 J 型且整體上移；把曲線除以瞬時反應後，不同應變水平的鬆弛比例近似重合。程式實作時要保存歷史，不能只用當前應變算應力。

## 詳解 9 受限壓縮與多孔彈性解讀

受限壓縮時軟骨側向不能膨脹，軸向載荷先令孔隙流體加壓，流體經多孔基質流出後，固體基質才逐漸壓縮。Mow 1980 的雙相理論預測平衡模數是聚合模數 $H_A$，瞬時表觀剛度則高得多；鬆弛速度由 $H_A$、滲透率與厚度平方共同決定。厚度加倍，平衡時間約變四倍。若把這種尺寸相依性誤認為固體黏彈性，換試樣尺寸後參數便失效。報告軟骨模數時必須同時寫厚度、排水面、載荷時間與是否已達平衡。

## 詳解 10 Toe region 與拉壓不對稱

膠原纖維未載荷時呈波浪狀捲曲。拉伸初期主要把捲曲拉直，少量應力便產生較大應變，形成 toe region；纖維對齊後剛度上升。壓縮時纖維不是被拉直，而是基質受壓、纖維屈曲或側向膨脹，機制不同，所以曲線通常一開始就較陡。皮質骨的 toe 較肌腱不明顯，拉伸失效應變約 1.5%，壓縮強度則較高；把肌腱的 J 型參數直接套到骨，會同時錯估剛度與失效模式。

---

## Code Lab 任務與繳交清單

### 任務 A：材料卡與安全係數

- 修改 Deep Dive 1 應力張量，模擬跌倒時應力放大 3 倍。
- 報告主應力、von Mises 應力與安全係數，並說明為何線性放大只是近似。

### 任務 B：黏彈性模型比較

- 在同一張圖或表格比較 Maxwell、Kelvin–Voigt、Standard Linear Solid 的潛變與鬆弛。
- 標出 $t=\tau$、$t=5\tau$ 的數值，檢查長時間極限是否合理。

### 任務 C：密度敏感度

- 計算表觀密度 0.30、0.25、0.20、0.15 g/cm³ 的骨小樑模數。
- 分別用 $n=1.5,2.0,2.5$ 重算，寫一句結論說明參數不確定性。

### 任務 D：裂紋與單位檢查

- 計算 $\sigma=40,60,80,100$ MPa 的臨界裂紋長度。
- 故意檢查 mm 與 m 混用時結果差多少倍，並在程式中用 assert 或型別命名防止錯誤。

### 任務 E：軟組織模型擬合思維

- 比較 Fung 與 Gent 在 1%、2%、4%、8% 應變的應力。
- 說明哪個模型在接近失效時更危險，以及程式應如何攔截不合理輸入。

### 評分準則 Rubric

| 項目 | 優秀標準 |
|---|---|
| 單位與數量級 | 每個輸入輸出標明單位，結果做合理性檢查 |
| 模型選擇 | 能按組織、應變與時間尺度選模型 |
| 數值方法 | 積分步數加倍後結果穩定，邊界輸入有檢查 |
| 生物醫學解讀 | 數字連回骨折、鬆弛、骨質疏鬆或軟骨載荷 |
| 可重現性 | 參數集中定義，輸出可由他人重跑得到 |

## 常見錯誤清單

1. 把 2% 應變寫成 `2`，令應力放大 100 倍。
2. 把裂紋 mm 直接代入 MPa√m 公式。
3. 用各向同性 $G=E/[2(1+\nu)]$ 取代皮質骨實測剪切模數而不說明。
4. 把 Maxwell 模型外推到數小時，得到不可能的肌腱伸長。
5. 只報告骨密度，不報告方向、結構與載荷模式。
6. 擬合 Fung 或 Gent 時不看殘差，只看相關係數。
7. 把軟骨瞬時剛度當平衡聚合模數。
8. 安全係數大於 1 便宣稱「不會骨折」，忽略疲勞、衝擊與修復。

## 本週總結

計算生物力學的價值，不在於把組織壓縮成一個模數，而在於把結構、時間、流體與損傷放進同一個可檢查的模型。Hooke 定律給基準，黏彈性給時間，Gibson–Ashby 給多孔結構，斷裂力學給失效門檻，Fung–Gent 與 Mow 雙相理論給軟組織與軟骨的非線性及流體耦合。寫程式時先問四件事：組織是甚麼、應變多大、載荷多久、單位對不對；這四問答清楚，數字才有生物醫學意義。

## 參考文獻 References

- Cauchy 1827, 連續介質應力理論的早期系統表述。
- Fung 1967, 軟組織指數型構成關係研究。
- Fung 1972, 準線性黏彈性理論。
- Gent 1996, 具有限鎖定伸長的彈性網絡模型。
- Gibson 1997 與 Ashby 1997, *Cellular Solids*，細胞固體縮放定律。
- Hooke 1678, 彈性回復關係的早期表述。
- Irwin 1958, 應力強度因子與能量釋放率框架。
- Maxwell 1867, 黏彈性串聯模型相關工作。
- Mow 1980, 軟骨雙相理論。
- Paris 1963, 疲勞裂紋擴展冪律。
- Reilly 1975, 皮質骨彈性常數與方向相依性量測。
- Ritchie 2009, 骨多尺度韌化與失效機制綜述。
- Voigt 1892, 並聯黏彈性模型相關工作。
