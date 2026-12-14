# Week 19 Code Lab — Tissue Engineering (BMED4604)

## 計算組織工程實驗 Computational Tissue Engineering Lab

> 依賴 Dependencies: `numpy`, `scipy`, `matplotlib`, `pandas`
> 預計時間 Estimated time: 4–5 小時
> 學習目標 Learning goal: 用可重現的 Python 模型量化支架孔隙率與滲透率、生長因子釋放動力學、間充質幹細胞分化、灌流生物反應器剪切應力，以及氧擴散—反應限制；並學會檢查單位、量級與模型適用範圍。

Dependencies: `numpy`, `scipy`, `matplotlib`, `pandas`. Estimated time: 4–5 hours. Learning goal: use reproducible Python models to quantify scaffold porosity and permeability, growth factor release kinetics, mesenchymal stromal cell differentiation, perfusion bioreactor shear stress, and oxygen diffusion–reaction limits; and learn to check units, orders of magnitude, and the range of applicability of models.

組織工程 tissue engineering 的經典定義來自 Langer 1993 與 Vacanti 1993 合作的綜述：把細胞、支架 scaffold 與生物活性訊號結合，在體外或體內重建功能組織。本實驗不把程式當黑盒：每一條公式都要交代假設、單位、典型數值與失效條件。特別注意三個常見錯誤：第一，滲透率 permeability 的單位是 m²，不是 m⁴；第二，緻密組織的體積氧消耗率通常遠高於 $10^{-5}$ mol·m⁻³·s⁻¹，若用錯量級會把可存活厚度高估十倍以上；第三，灌流總流量必須先除以平行孔道數目，才可代入單孔剪切應力公式。

The classic definition of tissue engineering comes from the review by Langer (1993) in collaboration with Vacanti (1993): combining cells, a scaffold, and bioactive signals to rebuild functional tissue in vitro or in vivo. This lab does not treat code as a black box: every formula must state its assumptions, units, typical values, and failure conditions. Pay particular attention to three common errors: first, the unit of permeability is m², not m⁴; second, the volumetric oxygen consumption rate of dense tissue is usually far higher than $10^{-5}$ mol·m⁻³·s⁻¹, and using the wrong order of magnitude will overestimate the viable thickness by more than tenfold; third, the total perfusion flow rate must first be divided by the number of parallel pores before it can be substituted into the single-pore shear stress formula.

### 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 支架 | scaffold | 提供三維結構、力學支撐與細胞黏附表面的多孔材料 |
| 孔隙率 | porosity | 孔體積佔總體積的比例 $\varepsilon$ |
| 孔徑 | pore size | 影響細胞遷移、血管長入與滲透率 |
| 互連性 | interconnectivity | 孔道是否連通，決定營養能否到達內部 |
| 滲透率 | permeability | 多孔介質容許流體通過的難易，單位 m² |
| 生長因子 | growth factor | 如 BMP-2、TGF-β，調控增殖與分化 |
| 突釋 | burst release | 初期快速釋放，常來自表面吸附的藥物 |
| 間充質幹細胞 | mesenchymal stromal cell, MSC | 可向骨、軟骨、脂肪三系分化 |
| 成骨分化 | osteogenesis | ALP 上升後礦化，標誌包括 RUNX2 與骨鈣素 |
| 成軟骨分化 | chondrogenesis | SOX9、aggrecan 與第二型膠原上升 |
| 成脂分化 | adipogenesis | PPARγ 驅動脂滴累積 |
| 壁面剪切應力 | wall shear stress | 流體對孔壁細胞的切向力，單位 Pa |
| 擴散—反應 | diffusion–reaction | 氧一邊擴散一邊被細胞消耗的耦合過程 |
| 脫細胞基質 | decellularized matrix | 去除細胞後保留的細胞外基質 |
| 生物反應器 | bioreactor | 控制灌流、氧、pH 與機械刺激的培養系統 |
| 預血管化 | prevascularization | 植入前先形成血管網絡以突破擴散限制 |

```mermaid
mindmap
  root((Week 19 組織工程))
    支架設計
      孔隙率
      滲透率
      力學強度
    釋放動力學
      Higuchi
      Korsmeyer Peppas
      雙相釋放
    細胞命運
      成骨
      成軟骨
      成脂
    生物反應器
      灌流
      剪切應力
      氧傳輸
    轉化
      成本
      監管
      臨床試驗
```

### 實驗設定 Lab Setup

```bash
pip install numpy scipy matplotlib pandas
```

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

plt.style.use("seaborn-v0_8-whitegrid")
rng = np.random.default_rng(42)   # 固定種子，結果可重現
```

---

## 5 個核心心智模型

### 模型 1：三要素與訊號時序 — Langer 1993

機制：組織再生需要細胞 cells、支架 scaffold、訊號 signals 三者同時在正確位置與時間出現；缺一者，另兩者再好也無法補償。BMP-2 在骨缺損早期促進成骨，但劑量過高或釋放太快可引起異位骨化與炎症。BME 應用：設計產品時先寫「目標組織—細胞來源—支架降解時間—因子釋放曲線」四格表，再選材料。具體數字：骨支架常需維持結構 3–6 個月，BMP-2 釋放多設計為 2–4 週；軟骨支架孔徑約 100–200 μm，骨支架常取 300–500 μm 以利血管長入。

Mechanism: tissue regeneration requires cells, scaffold, and signals all to appear at the correct place and time; if one is missing, the other two, however good, cannot compensate. BMP-2 promotes osteogenesis early in a bone defect, but too high a dose or too rapid release can cause ectopic ossification and inflammation. BME application: when designing a product, first write a four-cell table of “target tissue—cell source—scaffold degradation time—factor release curve”, then choose the material. Concrete numbers: bone scaffolds often need to maintain structure for 3–6 months, and BMP-2 release is often designed for 2–4 weeks; cartilage scaffold pore size is about 100–200 μm, while bone scaffolds often take 300–500 μm to facilitate vascular ingrowth.

### 模型 2：孔隙率—強度—滲透率三角權衡 — Gibson 1982

機制：Gibson 1982 與 Ashby 1982 的泡沫固體理論指出，開孔泡沫的模量約隨相對密度的平方下降；孔隙率上升令滲透率急升，卻令強度急跌。BME 應用：不能只追求高孔隙率，必須同時核查模量、滲透率與孔徑。具體數字：相對密度由 0.3 降至 0.2，模量約降至 $(0.2/0.3)^2=0.44$ 倍；孔隙率由 0.7 升至 0.85，Kozeny–Carman 滲透率可升約一個數量級。

Mechanism: the cellular solids theory of Gibson (1982) and Ashby (1982) points out that the modulus of an open-cell foam decreases approximately with the square of relative density; rising porosity makes permeability rise sharply, yet makes strength fall sharply. BME application: one cannot pursue high porosity alone; modulus, permeability, and pore size must be checked simultaneously. Concrete numbers: when relative density falls from 0.3 to 0.2, the modulus falls to about $(0.2/0.3)^2=0.44$ times; when porosity rises from 0.7 to 0.85, Kozeny–Carman permeability can rise by about an order of magnitude.

### 模型 3：擴散距離決定存活 — Krogh 1919

機制：Krogh 1919 的毛細血管供氧模型說明，細胞離供氧面太遠便缺氧；穩態下擴散補給與體積消耗平衡，臨界厚度與消耗率平方根成反比。BME 應用：厚組織必須灌流、造孔道或預血管化，單靠提高培養液氧分壓收益有限。具體數字：緻密構建體可存活半厚度常只有 100–300 μm；1 cm 厚骨構建體若無血管，中心必然壞死。

Mechanism: the capillary oxygen supply model of Krogh (1919) shows that cells too far from the oxygen supply surface become hypoxic; at steady state diffusive supply balances volumetric consumption, and the critical thickness is inversely proportional to the square root of the consumption rate. BME application: thick tissue must be perfused, provided with channels, or prevascularized; relying solely on raising the oxygen partial pressure of the culture medium gives limited benefit. Concrete numbers: the viable half-thickness of a dense construct is often only 100–300 μm; a 1 cm thick bone construct without blood vessels will inevitably undergo central necrosis.

### 模型 4：釋放指數揭示傳輸機制 — Korsmeyer 1983

機制：Korsmeyer 1983 與 Peppas 1985 把累積釋放寫成冪律，指數 $n$ 區分 Fick 擴散、溶脹鬆弛與侵蝕主導；但門檻依幾何而變，薄片、圓柱、球體不同。BME 應用：擬合 $n$ 前先確認幾何與擬合區間只取首 60% 釋放。具體數字：球形微球 Fick 擴散 $n\approx0.43$，圓柱約 0.45，薄片約 0.5；把球的門檻套到薄片會誤判機制。

Mechanism: Korsmeyer (1983) and Peppas (1985) wrote cumulative release as a power law, with the exponent $n$ distinguishing Fickian diffusion, swelling relaxation, and erosion dominance; but the threshold changes with geometry, differing for a slab, cylinder, and sphere. BME application: before fitting $n$, first confirm the geometry and restrict the fitting interval to only the first 60% of release. Concrete numbers: for spherical microspheres Fickian diffusion has $n\approx0.43$, for a cylinder about 0.45, and for a slab about 0.5; applying the sphere threshold to a slab will misjudge the mechanism.

### 模型 5：基質力學指導細胞命運 — Engler 2006

機制：Engler 2006 證明 MSC 在約 0.1–1 kPa 基質偏向神經樣、8–17 kPa 偏向成肌、25–40 kPa 偏向成骨；細胞經整合素與細胞骨架感知剛度。Discher 2005 亦提出微環境力學是幹細胞命運的獨立訊號。BME 應用：支架模量不是愈硬愈好，要配合目標組織與降解過程。具體數字：腦組織約 0.5 kPa，肌肉約 10 kPa，皮質骨模量達 10–20 GPa，跨越七個數量級。

Mechanism: Engler (2006) proved that MSCs on substrates of about 0.1–1 kPa tend toward a neuron-like fate, on 8–17 kPa toward myogenesis, and on 25–40 kPa toward osteogenesis; cells sense stiffness through integrins and the cytoskeleton. Discher (2005) also proposed that microenvironmental mechanics is an independent signal for stem cell fate. BME application: scaffold modulus is not better the stiffer it is; it must match the target tissue and the degradation process. Concrete numbers: brain tissue is about 0.5 kPa, muscle about 10 kPa, and cortical bone modulus reaches 10–20 GPa, spanning seven orders of magnitude.

```mermaid
flowchart TD
    A[目標組織功能] --> B[選擇細胞來源]
    B --> C[設計支架孔隙與剛度]
    C --> D[設定因子釋放曲線]
    D --> E[灌流與氧傳輸核查]
    E --> F{厚度超過擴散限制}
    F -->|是| G[加入孔道或預血管化]
    F -->|否| H[體外培養與表徵]
    G --> H
    H --> I[動物模型與監管路徑]
```

---

## 3 個根本分歧

### 分歧 1：自體細胞還是異體現貨細胞？

自體 autologous 一方最強論據：免疫排斥低、監管敘事簡單，Atala 2006 的自體膀胱構建顯示可行性。異體 allogeneic 一方最強論據：可批量製造、質量一致、即時可用，MSC 免疫調節性令排斥風險較低；自體擴增需數週且病人細胞質量參差。含義：急症與規模化產品偏向異體，個體化解剖重建偏向自體；成本模型必須計入等待時間與批次失敗率。

The strongest argument for the autologous side: low immune rejection and a simple regulatory narrative, with the autologous bladder construct of Atala (2006) showing feasibility. The strongest argument for the allogeneic side: it can be manufactured in batches, with consistent quality and immediate availability, and the immunomodulatory nature of MSCs makes rejection risk lower; autologous expansion takes weeks and patient cell quality varies. Implication: emergency and scaled products lean toward allogeneic, while individualized anatomical reconstruction leans toward autologous; the cost model must include waiting time and batch failure rate.

### 分歧 2：支架應模仿天然基質，還是用可控合成材料？

天然材料一方：膠原、脫細胞基質含黏附位點與生長因子結合位，生物相容性佳。合成材料一方：PLGA、PCL 分子量與降解可調、批次一致、易滅菌與 3D 列印；天然材料有病原與批次變異風險。含義：混合策略最常見，例如合成骨架加膠原塗層；選材要同時報告降解半衰期、酸性降解產物與滅菌後模量變化。

The natural materials side: collagen and decellularized matrix contain adhesion sites and growth factor binding sites, with good biocompatibility. The synthetic materials side: PLGA and PCL have tunable molecular weight and degradation, consistent batches, and are easy to sterilize and 3D print; natural materials carry pathogen and batch variation risks. Implication: a hybrid strategy is most common, for example a synthetic skeleton plus a collagen coating; material selection must simultaneously report degradation half-life, acidic degradation products, and modulus change after sterilization.

### 分歧 3：先在體外成熟，還是植入後靠體內重塑？

體外成熟一方：植入前可量度強度、礦化與功能，質量可控，Vunjak-Novakovic 1999 的灌流培養顯示力學與傳輸可改善構建體。體內重塑一方：體外難以複製血管、免疫與荷載環境，過度成熟反而降低整合與血管長入。含義：心臟與肝等高代謝組織傾向預血管化與部分成熟，骨與皮膚可較多依賴體內重塑；終點指標應是植入後功能，不是培養皿中的標誌物峰值。

The in vitro maturation side: strength, mineralization, and function can be measured before implantation, quality is controllable, and the perfusion culture of Vunjak-Novakovic (1999) showed that mechanics and transport can improve constructs. The in vivo remodeling side: it is hard in vitro to replicate the vascular, immune, and loading environment, and over-maturation instead reduces integration and vascular ingrowth. Implication: high-metabolism tissues such as heart and liver tend toward prevascularization and partial maturation, while bone and skin can rely more on in vivo remodeling; the endpoint indicator should be post-implantation function, not the marker peak in the culture dish.

---

## 10 個深度問題

1. 為何孔隙率同為 80% 的兩個支架，滲透率可差 100 倍？

1. Why can two scaffolds both with 80% porosity differ 100-fold in permeability?
2. 氧消耗率增加 4 倍時，臨界厚度變為多少？為何不是四分之一？

2. When the oxygen consumption rate increases 4-fold, what does the critical thickness become? Why is it not one quarter?
3. Korsmeyer–Peppas 指數 $n=0.47$ 在球、圓柱、薄片中分別代表甚麼？

3. What does the Korsmeyer–Peppas exponent $n=0.47$ represent respectively in a sphere, a cylinder, and a slab?
4. BMP-2 突釋 35% 為何可能有害，即使總劑量不變？

4. Why might a 35% burst release of BMP-2 be harmful, even if the total dose is unchanged?
5. MSC 擴增用指數模型會在哪一點開始嚴重高估細胞數？

5. At what point will using an exponential model for MSC expansion begin to seriously overestimate cell number?
6. 灌流流量加倍，剪切應力與氧輸送各如何變化？何時得不償失？

6. If perfusion flow rate doubles, how do shear stress and oxygen delivery each change? When is it not worth it?
7. 支架剛度由 1 kPa 升至 30 kPa，為何可能改變分化而不只是增殖？

7. Why might raising scaffold stiffness from 1 kPa to 30 kPa change differentiation and not merely proliferation?
8. PLGA 降解變快對釋放、pH 與力學支撐三者有何連鎖影響？

8. What chain effects does faster PLGA degradation have on release, pH, and mechanical support?
9. 為何 ALP 峰值高不保證最終骨量高？

9. Why does a high ALP peak not guarantee high final bone mass?
10. 一個 5 mm 厚構建體在靜態培養中心壞死，提出三種改法並量化各自收益。

10. A 5 mm thick construct undergoes central necrosis in static culture; propose three modifications and quantify the benefit of each.

---

## Deep Dive 1 — 支架孔隙率、滲透率與力學權衡 Scaffold Design

孔隙率由表觀密度與固體密度求得。Kozeny 1927 與 Carman 1937 的模型把多孔介質看成彎曲毛細管束，滲透率隨孔隙率三次方與孔徑平方上升。注意此式用的是特徵孔徑的近似，孔徑分佈寬或互連性差時誤差可達數量級，必須用 Darcy 實驗驗證：量度流量與壓降反算 $K$。

Porosity is obtained from apparent density and solid density. The model of Kozeny (1927) and Carman (1937) treats a porous medium as a bundle of tortuous capillaries, with permeability rising with the cube of porosity and the square of pore size. Note that this equation uses an approximation for a characteristic pore size; when the pore size distribution is wide or interconnectivity is poor, the error can reach an order of magnitude, and it must be validated with a Darcy experiment: measuring flow rate and pressure drop to back-calculate $K$.

$$ \varepsilon = 1 - \frac{\rho_{\text{scaffold}}}{\rho_{\text{solid}}}, \qquad K \approx \frac{\varepsilon^3 d_{\text{pore}}^2}{180(1-\varepsilon)^2} $$

變量：$\varepsilon$ 無單位，$d_{\text{pore}}$ 以 m 計，$K$ 單位 m²。算例：PLGA 支架 $\rho=0.30$、$\rho_{\text{solid}}=1.30$ g·cm⁻³，得 $\varepsilon=0.769$；孔徑 200 μm 時 $K\approx1.9\times10^{-9}$ m²。Gibson–Ashby 關係 $E/E_s\approx(\rho/\rho_s)^2$ 提醒我們：相對密度 0.231 時模量只有固體的約 5.3%。

Variables: $\varepsilon$ is dimensionless, $d_{\text{pore}}$ is in m, and the unit of $K$ is m². Worked example: a PLGA scaffold with $\rho=0.30$ and $\rho_{\text{solid}}=1.30$ g·cm⁻³ gives $\varepsilon=0.769$; at a pore size of 200 μm, $K\approx1.9\times10^{-9}$ m². The Gibson–Ashby relation $E/E_s\approx(\rho/\rho_s)^2$ reminds us: at a relative density of 0.231 the modulus is only about 5.3% of the solid.

$$ \frac{E}{E_s} \approx C\left(\frac{\rho}{\rho_s}\right)^2, \qquad \Delta P = \frac{\mu L v}{K} $$

第二式是 Darcy 定律：$\mu$ 黏度、$L$ 厚度、$v$ 表觀流速。流量 1 mL·min⁻¹ 通過 1 cm²、厚 1 cm 的上述支架，$v=1.67\times10^{-4}$ m·s⁻¹，壓降約 0.9 Pa，說明此支架水力阻力很低，設計瓶頸通常是剪切與氧消耗而非泵壓。

The second equation is Darcy's law: $\mu$ is viscosity, $L$ is thickness, and $v$ is superficial velocity. A flow of 1 mL·min⁻¹ through the above scaffold of 1 cm² area and 1 cm thickness gives $v=1.67\times10^{-4}$ m·s⁻¹ and a pressure drop of about 0.9 Pa, showing that this scaffold's hydraulic resistance is very low and the design bottleneck is usually shear and oxygen consumption rather than pump pressure.

真實案例：HA/TCP 陶瓷孔徑 400 μm、孔隙率約 81% 時滲透率高且骨傳導佳，但脆性大；PCL 孔隙率 57%、孔徑 300 μm 較韌卻降解需 2–3 年。兩者沒有絕對勝負，取決於缺損是否承重。

Real case: HA/TCP ceramic with 400 μm pore size and about 81% porosity has high permeability and good osteoconduction, but is highly brittle; PCL with 57% porosity and 300 μm pore size is tougher yet takes 2–3 years to degrade. Neither has an absolute advantage; it depends on whether the defect is load-bearing.

```python
def porosity(rho_scaffold, rho_solid):
    """孔隙率 epsilon，無單位。密度單位須一致。"""
    return 1.0 - rho_scaffold / rho_solid

def permeability_kozeny_carman(eps, d_pore_m):
    """回傳滲透率 K，單位 m^2。d_pore_m 以米計。"""
    if not 0.0 < eps < 1.0:
        raise ValueError("eps must lie between 0 and 1")
    return eps**3 * d_pore_m**2 / (180.0 * (1.0 - eps)**2)

materials = {
    "Collagen": (0.35, 1.30, 50e-6),
    "Chitosan": (0.15, 1.75, 100e-6),
    "PLGA 50:50": (0.30, 1.30, 200e-6),
    "PCL": (0.50, 1.15, 300e-6),
    "HA/TCP": (0.60, 3.10, 400e-6),
    "Trabecular bone": (0.50, 1.90, 500e-6),
}
for name, (rho, rho_s, d) in materials.items():
    eps = porosity(rho, rho_s)
    print(f"{name:18s} eps={eps*100:5.1f}%  K={permeability_kozeny_carman(eps, d):.2e} m^2")
```

練習：把 PLGA 孔徑改為 100 與 400 μm，確認 $K$ 變為四分之一與四倍；再解釋為何孔徑加倍不等於細胞遷移加倍。

Exercise: change the PLGA pore size to 100 and 400 μm and confirm that $K$ becomes one quarter and four times respectively; then explain why doubling pore size does not equal doubling cell migration.

```mermaid
graph LR
    A[孔隙率上升] --> B[滲透率急升]
    A --> C[模量下降]
    A --> D[黏附面積下降]
    B --> E[營養輸送改善]
    C --> F[承重能力下降]
    D --> G[細胞貼附減少]
    E --> H[設計最優區]
    F --> H
    G --> H
```

## Deep Dive 2 — 生長因子釋放動力學 Growth Factor Release Kinetics

Higuchi 1963 推導平面基質在沉降條件 sink conditions 下的釋放與 $\sqrt{t}$ 成正比，前提是藥物初始均勻分散、濃度遠高於溶解度、擴散係數不變。真實 PLGA 微球同時有表面突釋、孔道擴散與聚合物侵蝕，單一模型往往不足，雙相模型 biphasic model 更能描述 BMP-2：快相來自表面吸附，慢相來自基質內部。

Higuchi (1963) derived that release from a planar matrix under sink conditions is proportional to $\sqrt{t}$, on the premises that the drug is initially uniformly dispersed, its concentration is far higher than its solubility, and the diffusion coefficient is constant. Real PLGA microspheres simultaneously have surface burst release, pore diffusion, and polymer erosion, so a single model is often insufficient; a biphasic model better describes BMP-2: the fast phase comes from surface adsorption and the slow phase from inside the matrix.

$$ \frac{M_t}{M_\infty} = k_{KP}\, t^{\,n}, \qquad \frac{M_t}{M_\infty} = A\left(1-e^{-k_f t}\right) + B\left(1-e^{-k_s t}\right) $$

變量：$M_t/M_\infty$ 累積釋放分數，$k_{KP}$ 含時間單位，$n$ 無單位，$A$ 與 $B$ 為兩相分數且 $A+B\le1$。算例：$A=0.35$、$k_f=0.5$ d⁻¹、$B=0.60$、$k_s=0.05$ d⁻¹ 時，第 1 天釋放約 16.7%，第 7 天約 51.6%，第 28 天約 80.2%；即首週已釋放過半，設計者若想要零級釋放 3.5%/天，必須抑制突釋而非只調總載量。

Variables: $M_t/M_\infty$ is the cumulative released fraction, $k_{KP}$ contains time units, $n$ is dimensionless, and $A$ and $B$ are the fractions of the two phases with $A+B\le1$. Worked example: with $A=0.35$, $k_f=0.5$ d⁻¹, $B=0.60$, and $k_s=0.05$ d⁻¹, release on day 1 is about 16.7%, on day 7 about 51.6%, and on day 28 about 80.2%; that is, more than half is already released in the first week, and if the designer wants zero-order release of 3.5%/day, burst release must be suppressed rather than merely adjusting total loading.

擬合陷阱：Korsmeyer–Peppas 只應用於首 60% 釋放；把全曲線擬合會令 $n$ 被平台期拉低。另一個陷阱是 $R^2$ 高不等於機制正確，雙相與冪律都可擬合同一曲線，要靠改變粒徑或載量做判別實驗：擴散主導時釋放時間隨半徑平方縮放，侵蝕主導時較接近半徑一次方。

Fitting traps: Korsmeyer–Peppas should be applied only to the first 60% of release; fitting the full curve will let the plateau pull $n$ down. Another trap is that a high $R^2$ does not mean the mechanism is correct; both biphasic and power-law models can fit the same curve, and discriminating experiments must change particle size or loading: when diffusion dominates, release time scales with radius squared, and when erosion dominates it is closer to the first power of radius.

真實案例：臨床 BMP-2 膠原海綿突釋明顯，劑量高時出現頸部腫脹與異位骨化報告，推動了低劑量持續釋放載體研究；這說明釋放曲線形狀本身是安全參數。

Real case: the clinical BMP-2 collagen sponge has obvious burst release, and at high doses reports of neck swelling and ectopic ossification appeared, driving research into low-dose sustained-release carriers; this shows that the shape of the release curve itself is a safety parameter.

```python
def biphasic(t, A=0.35, B=0.60, kf=0.5, ks=0.05):
    return A * (1 - np.exp(-kf * t)) + B * (1 - np.exp(-ks * t))

def korsmeyer_peppas(t, k, n):
    return np.minimum(k * np.power(np.maximum(t, 0.0), n), 1.0)

t = np.linspace(0, 28, 200)
y_clean = biphasic(t)
y_obs = y_clean + rng.normal(0, 0.02, t.size)
mask = (t > 0) & (y_obs < 0.60)          # 只擬合首 60%
popt, _ = curve_fit(korsmeyer_peppas, t[mask], y_obs[mask],
                    p0=[0.1, 0.5], bounds=([0.01, 0.1], [1.0, 1.5]))
print(f"K-P fit on first 60%: k={popt[0]:.3f}, n={popt[1]:.3f}")
for day in (1, 7, 28):
    print(f"day {day:2d}: {biphasic(day)*100:.1f}% released")
```

```mermaid
sequenceDiagram
    participant D as 設計者
    participant M as 微球載體
    participant C as 目標細胞
    D->>M: 載入 BMP-2 並量度包封率
    M->>C: 首日突釋表面因子
    M->>C: 其後擴散與侵蝕慢釋
    C->>C: RUNX2 與 ALP 上升
    D->>D: 擬合首 60% 判斷機制
```

## Deep Dive 3 — MSC 三系分化動力學 Trilineage Differentiation

Pittenger 1999 證明骨髓 MSC 可向骨、軟骨、脂肪三系分化；Dominici 2006 的 ISCT 標準要求塑膠黏附、CD73/CD90/CD105 陽性、造血標誌陰性並具三系潛能。分化標誌有先後：轉錄因子先升，基質蛋白後升，功能終點最後。把所有標誌畫成同一時間峰值是初學者常見錯誤。

Pittenger (1999) proved that bone marrow MSCs can differentiate toward bone, cartilage, and fat lineages; the ISCT criteria of Dominici (2006) require plastic adherence, CD73/CD90/CD105 positivity, hematopoietic marker negativity, and trilineage potential. Differentiation markers have an order: transcription factors rise first, matrix proteins later, and functional endpoints last. Drawing all markers as peaking at the same time is a common beginner's error.

成骨：RUNX2 早期，ALP 約第 7–14 天達峰，礦化第 14–21 天累積。成軟骨：SOX9 第 3–7 天，aggrecan 第 7–14 天，第二型膠原更晚；高細胞密度 pellet 約 $2\text{–}5\times10^5$ 細胞/粒是關鍵。成脂：PPARγ 第 4–6 天達峰，脂滴第 10–14 天明顯，Oil Red O 是終點染色而非早期訊號。

Osteogenesis: RUNX2 early, ALP peaks around days 7–14, and mineralization accumulates on days 14–21. Chondrogenesis: SOX9 on days 3–7, aggrecan on days 7–14, and type II collagen later; a high cell density pellet of about $2\text{–}5\times10^5$ cells per pellet is key. Adipogenesis: PPARγ peaks on days 4–6, lipid droplets are obvious on days 10–14, and Oil Red O is an endpoint stain rather than an early signal.

擴增用 logistic 模型而非無限指數：

Use a logistic model rather than unlimited exponential growth for expansion:

$$ N(t) = \frac{K}{1 + \frac{K-N_0}{N_0} e^{-\mu t}}, \qquad \mu = \frac{\ln 2}{t_d} $$

變量：$N_0$ 起始細胞數，$K$ 承載量，$t_d$ 倍增時間。算例：$N_0=10^6$、$K=10^8$、$t_d=1.5$ 天，第 7 天約 $2.0\times10^7$，第 14 天約 $8.7\times10^7$，已接近平台；繼續用指數模型會預測 $6.4\times10^8$，高估約 7 倍。臨床劑量若需 $10^8$ 細胞，瓶頸是培養面積與質量檢測，不是再等兩天。

Variables: $N_0$ is the starting cell number, $K$ is carrying capacity, and $t_d$ is doubling time. Worked example: with $N_0=10^6$, $K=10^8$, and $t_d=1.5$ days, day 7 gives about $2.0\times10^7$ and day 14 about $8.7\times10^7$, already near the plateau; continuing with the exponential model would predict $6.4\times10^8$, an overestimate of about 7-fold. If a clinical dose requires $10^8$ cells, the bottleneck is culture area and quality testing, not waiting another two days.

```python
def logistic_growth(t, N0=1e6, K=1e8, doubling_days=1.5):
    mu = np.log(2) / doubling_days
    return K / (1 + (K - N0) / N0 * np.exp(-mu * t))

def gaussian_peak(t, centre, width):
    return np.exp(-((t - centre) ** 2) / (2 * width ** 2))

def sigmoid(t, onset, slope):
    return 1 / (1 + np.exp(-slope * (t - onset)))

t = np.linspace(0, 21, 200)
markers = {
    "ALP osteogenesis": gaussian_peak(t, 10, 3),
    "Mineralization": sigmoid(t, 14, 0.5),
    "SOX9 chondrogenesis": gaussian_peak(t, 5, 2),
    "Collagen II": sigmoid(t, 14, 0.4),
    "PPAR gamma adipogenesis": gaussian_peak(t, 5, 2),
    "Lipid droplets": sigmoid(t, 12, 0.4),
}
for name, curve in markers.items():
    print(f"{name:26s} peak day {t[np.argmax(curve)]:.0f}")
print("cells day 7 and 14:", logistic_growth(7), logistic_growth(14))
```

真實案例：地塞米松 dexamethasone 在 10–100 nM 促進成骨，微摩爾級可抑制增殖甚至毒性；劑量—反應必須報告濃度與暴露時間，不能只寫「加入誘導液」。

Real case: dexamethasone at 10–100 nM promotes osteogenesis, while micromolar levels can suppress proliferation and even be toxic; dose–response must report concentration and exposure time, and cannot merely state “induction medium was added”.

```mermaid
stateDiagram-v2
    [*] --> MSC擴增
    MSC擴增 --> 成骨誘導
    MSC擴增 --> 成軟骨誘導
    MSC擴增 --> 成脂誘導
    成骨誘導 --> ALP達峰
    ALP達峰 --> 礦化
    成軟骨誘導 --> SOX9上升
    SOX9上升 --> 第二型膠原
    成脂誘導 --> PPAR上升
    PPAR上升 --> 脂滴累積
```

## Deep Dive 4 — 灌流生物反應器與剪切應力 Perfusion Bioreactor

Martin 2004 與 Bancroft 2002 的灌流研究顯示，直接灌流可改善骨構建體的細胞分佈與礦化，但流量太高會沖走細胞與自體分泌因子。圓柱孔道層流的壁面剪切應力為：

The perfusion studies of Martin (2004) and Bancroft (2002) showed that direct perfusion can improve cell distribution and mineralization in bone constructs, but too high a flow rate will wash away cells and autocrine factors. The wall shear stress for laminar flow in a cylindrical pore is:

$$ \tau_w = \frac{4\mu Q_{\text{pore}}}{\pi r^3}, \qquad Q_{\text{pore}} = \frac{Q_{\text{total}}}{N_{\text{pores}}} $$

變量：$\mu\approx10^{-3}$ Pa·s，$r$ 孔半徑，$Q_{\text{pore}}$ 單孔流量。算例：總流量 1 mL·min⁻¹、平行孔道 $10^4$ 條、$r=100$ μm，單孔流量 $1.67\times10^{-12}$ m³·s⁻¹，$\tau_w\approx0.0021$ Pa，低於常引用的成骨刺激窗 0.01–0.1 Pa；要達 0.1 Pa 需總流量約 47 mL·min⁻¹，或減少孔道數、縮小孔徑。原稿若把總流量直接代入單孔公式，會高估剪切四個數量級。

Variables: $\mu\approx10^{-3}$ Pa·s, $r$ is pore radius, and $Q_{\text{pore}}$ is the flow per pore. Worked example: with total flow 1 mL·min⁻¹, $10^4$ parallel pores, and $r=100$ μm, the flow per pore is $1.67\times10^{-12}$ m³·s⁻¹ and $\tau_w\approx0.0021$ Pa, below the commonly cited osteogenic stimulation window of 0.01–0.1 Pa; to reach 0.1 Pa requires total flow of about 47 mL·min⁻¹, or fewer pores or smaller pore size. If the original draft substituted total flow directly into the single-pore formula, it would overestimate shear by four orders of magnitude.

剪切窗不是普適常數：它依細胞類型、暴露時間、波形與基質剛度而變。設計報告應同時給出 Reynolds 數確認層流、停留時間、氧進出口差與壓降。矩形微通道近似 $\tau_w=6\mu Q/(wh^2)$，只適用寬高比大的通道。

The shear window is not a universal constant: it varies with cell type, exposure time, waveform, and matrix stiffness. A design report should simultaneously give the Reynolds number to confirm laminar flow, residence time, inlet–outlet oxygen difference, and pressure drop. The rectangular microchannel approximation $\tau_w=6\mu Q/(wh^2)$ applies only to channels with a large width-to-height ratio.

```python
def wall_shear_pa(Q_total_ml_min, n_pores, r_m, mu=1e-3):
    Q_total = Q_total_ml_min * 1e-6 / 60.0      # mL/min to m^3/s
    Q_pore = Q_total / n_pores
    return 4 * mu * Q_pore / (np.pi * r_m**3)

for Q in (0.5, 1, 5, 10, 50):
    tau = wall_shear_pa(Q, n_pores=10_000, r_m=100e-6)
    print(f"Q={Q:5.1f} mL/min  tau={tau:.4f} Pa")
# 孔半徑減半，同一單孔流量下剪切升 8 倍
print("r halved:", wall_shear_pa(1, 10_000, 50e-6))
```

真實案例：旋轉壁生物反應器適合軟骨低剪切懸浮，灌流式適合骨；選反應器先看目標組織的力學訊號，而不是設備是否先進。

Real case: a rotating-wall bioreactor suits low-shear suspension for cartilage, while a perfusion type suits bone; choose a bioreactor first by the target tissue's mechanical signals, not by whether the equipment is advanced.

```mermaid
flowchart LR
    A[培養液儲槽] --> B[蠕動泵]
    B --> C[支架腔室]
    C --> D[出口氧與 pH 感測]
    D --> E{氧差過大}
    E -->|是| F[提高流量或氧分壓]
    E -->|否| G[維持流量]
    F --> B
    G --> A
```

## Deep Dive 5 — 氧擴散—反應、成本與轉化 Diffusion Limit and Translation

穩態一維擴散—反應方程 $D\,d^2C/dx^2=Q$，表面濃度 $C_s$、深處無通量，解得臨界半厚度：

The steady-state one-dimensional diffusion–reaction equation $D\,d^2C/dx^2=Q$, with surface concentration $C_s$ and no flux at depth, solves to the critical half-thickness:

$$ L_{\text{crit}} = \sqrt{\frac{2D\left(C_s-C_{\text{crit}}\right)}{Q}} $$

變量：$D\approx1.5\times10^{-9}$ m²·s⁻¹，$C_s\approx0.20$ mol·m⁻³（約 0.2 mM），$C_{\text{crit}}\approx0.02$ mol·m⁻³。關鍵是 $Q$：細胞密度 $10^{14}$ cells·m⁻³（即 $10^8$ cells·mL⁻¹）乘每細胞耗氧約 $5\times10^{-17}$ mol·s⁻¹，得 $Q\approx5\times10^{-3}$ mol·m⁻³·s⁻¹，於是 $L_{\text{crit}}\approx330$ μm。若誤用 $Q=10^{-5}$，會算出 7.4 mm，錯誤地以為厚構建體可靜態培養。Griffith 2002 亦強調血管化是組織工程的核心瓶頸。

Variables: $D\approx1.5\times10^{-9}$ m²·s⁻¹, $C_s\approx0.20$ mol·m⁻³ (about 0.2 mM), and $C_{\text{crit}}\approx0.02$ mol·m⁻³. The key is $Q$: a cell density of $10^{14}$ cells·m⁻³ (i.e. $10^8$ cells·mL⁻¹) multiplied by oxygen consumption per cell of about $5\times10^{-17}$ mol·s⁻¹ gives $Q\approx5\times10^{-3}$ mol·m⁻³·s⁻¹, so $L_{\text{crit}}\approx330$ μm. If $Q=10^{-5}$ is mistakenly used, one calculates 7.4 mm and wrongly thinks a thick construct can be statically cultured. Griffith (2002) also emphasized that vascularization is the core bottleneck of tissue engineering.

```python
def critical_thickness_um(D=1.5e-9, Cs=0.20, Ccrit=0.02, Q=5e-3):
    return np.sqrt(2 * D * (Cs - Ccrit) / Q) * 1e6

for Q in (1e-4, 1e-3, 5e-3, 1e-2, 5e-2):
    print(f"Q={Q:.0e} mol/m3/s  Lcrit={critical_thickness_um(Q=Q):.0f} um")
```

成本與時間模型只能作數量級估算：自體 MSC 臨床開發常為數百萬至千萬美元級，iPSC 產品因重編程、致瘤性與基因組穩定性檢測更貴更慢。把成本寫成單一數字而不給假設（批次大小、失敗率、GMP 廠房、臨床期別）是假精確。時間上研究、臨床前、I–III 期與審批合計常達 10–15 年；3D 列印提高個體化卻增加驗證負擔，脫細胞材料增加供體篩查成本。

Cost and time models can only be order-of-magnitude estimates: autologous MSC clinical development is often at the level of millions to tens of millions of US dollars, and iPSC products are more expensive and slower because of reprogramming, tumorigenicity, and genomic stability testing. Writing cost as a single number without giving assumptions (batch size, failure rate, GMP facility, clinical phase) is false precision. In time, research, preclinical work, Phases I–III, and approval together often reach 10–15 years; 3D printing increases individualization yet increases validation burden, and decellularized materials increase donor screening cost.

```python
base_cost_usd = {
    "autologous_msc": {"research": 5e4, "preclinical": 5e5, "clinical": 5e6},
    "allogeneic_msc": {"research": 1e5, "preclinical": 1e6, "clinical": 1e7},
    "ipsc": {"research": 5e5, "preclinical": 5e6, "clinical": 5e7},
}
scaffold_factor = {"synthetic": 1.0, "decellularized": 1.5, "3d_printed": 2.0}

def estimate_cost(cell, scaffold, scale):
    return base_cost_usd[cell][scale] * scaffold_factor[scaffold]

for cell in base_cost_usd:
    print(cell, f"${estimate_cost(cell, 'synthetic', 'clinical')/1e6:.0f}M clinical order")
```

真實案例：皮膚替代物較早商業化，因其薄、擴散距離短且終點明確；全器官構建仍受血管、神經與免疫整合限制。轉化難度與厚度、代謝率大致同向，這正是擴散模型給產品策略的啟示。

Real case: skin substitutes were commercialized earlier because they are thin, have short diffusion distances, and have clear endpoints; whole-organ construction is still limited by vascular, neural, and immune integration. Translation difficulty roughly increases with thickness and metabolic rate, which is exactly the insight the diffusion model gives to product strategy.

```mermaid
classDiagram
    class Scaffold {
        +porosity
        +poreSize
        +modulus
        +degradationRate
    }
    class CellPopulation {
        +density
        +oxygenConsumption
        +lineage
    }
    class Bioreactor {
        +flowRate
        +shearStress
        +oxygenInlet
    }
    class Product {
        +costOrder
        +regulatoryPath
        +clinicalEndpoint
    }
    Scaffold --> CellPopulation : supports
    Bioreactor --> Scaffold : perfuses
    CellPopulation --> Product : defines potency
    Scaffold --> Product : defines device part
```

---

## 詳解 1

孔隙率只說孔體積比例，不說孔徑與互連性。Kozeny–Carman 中 $K\propto\varepsilon^3 d^2/(1-\varepsilon)^2$，同為 $\varepsilon=0.8$，孔徑 50 μm 與 500 μm 的 $K$ 相差 $(500/50)^2=100$ 倍。若大孔彼此不連通，有效滲透率還會更低。報告支架必須同時給孔隙率、孔徑分佈、互連性與實測 $K$。

Porosity only states the pore volume fraction, not pore size and interconnectivity. In Kozeny–Carman, $K\propto\varepsilon^3 d^2/(1-\varepsilon)^2$; at the same $\varepsilon=0.8$, pore sizes of 50 μm and 500 μm differ in $K$ by $(500/50)^2=100$-fold. If large pores are not interconnected with each other, effective permeability will be even lower. Reporting a scaffold must simultaneously give porosity, pore size distribution, interconnectivity, and measured $K$.

## 詳解 2

$L_{\text{crit}}\propto Q^{-1/2}$，消耗率升 4 倍，厚度變為 $1/\sqrt{4}=1/2$。原因是濃度降落與距離平方成正比：距離加倍，擴散梯度與總消耗同時累積。算例：$Q$ 由 $5\times10^{-3}$ 升至 $2\times10^{-2}$，$L_{\text{crit}}$ 由約 330 μm 降至約 165 μm。

$L_{\text{crit}}\propto Q^{-1/2}$; when the consumption rate rises 4-fold, thickness becomes $1/\sqrt{4}=1/2$. The reason is that concentration drop is proportional to distance squared: when distance doubles, the diffusion gradient and total consumption accumulate simultaneously. Worked example: when $Q$ rises from $5\times10^{-3}$ to $2\times10^{-2}$, $L_{\text{crit}}$ falls from about 330 μm to about 165 μm.

## 詳解 3

$n=0.47$ 對球體（Fick 門檻 0.43）屬異常傳輸，對圓柱（0.45）略高於 Fick，對薄片（0.5）仍屬 Fick 擴散。先報幾何再報機制；微球還要考慮粒徑分佈，否則 $n$ 會混入多分散效應。

$n=0.47$ for a sphere (Fickian threshold 0.43) is anomalous transport, for a cylinder (0.45) it is slightly above Fickian, and for a slab (0.5) it is still Fickian diffusion. Report geometry before mechanism; microspheres also require consideration of particle size distribution, otherwise $n$ will incorporate polydispersity effects.

## 詳解 4

總劑量相同時，突釋把高濃度集中在首日，局部濃度可超過治療窗，引起炎症、異位骨化與受體下調；其後慢相又可能低於有效濃度。雙相算例首日 16.7%、首週 51.6%，若目標是 28 天均勻釋放，應降低表面吸附、加塗層或改用親和結合，而非增加總載量。

At the same total dose, burst release concentrates high concentration on the first day, and local concentration can exceed the therapeutic window, causing inflammation, ectopic ossification, and receptor downregulation; thereafter the slow phase may fall below effective concentration. In the biphasic worked example, day 1 is 16.7% and the first week 51.6%; if the goal is uniform release over 28 days, surface adsorption should be reduced, a coating added, or affinity binding used, rather than increasing total loading.

## 詳解 5

指數模型假設營養與空間無限。當細胞接近承載量 $K$、接觸抑制與營養限制出現，logistic 曲線轉入平台。算例第 14 天指數預測 $6.4\times10^8$，logistic 約 $8.7\times10^7$。擴增計劃還要計入傳代損失、衰老與分化潛能下降，細胞數達標不等於效能達標。

The exponential model assumes unlimited nutrients and space. When cells approach carrying capacity $K$ and contact inhibition and nutrient limitation appear, the logistic curve enters a plateau. In the worked example, on day 14 the exponential prediction is $6.4\times10^8$ and the logistic is about $8.7\times10^7$. An expansion plan must also include passaging losses, senescence, and declining differentiation potential; meeting the cell number target does not equal meeting the potency target.

## 詳解 6

層流下 $\tau_w\propto Q$，流量加倍剪切加倍；氧輸送率亦約隨流量加倍，但出口氧濃度上升令單位流量收益遞減。當剪切超過黏附強度或沖走自體分泌因子，提高流量反而降低礦化。最優流量是氧差、剪切窗與壓降三者交集，要用出口氧感測閉環調節。

Under laminar flow $\tau_w\propto Q$, so doubling flow doubles shear; the oxygen delivery rate also roughly doubles with flow, but rising outlet oxygen concentration makes the benefit per unit flow diminish. When shear exceeds adhesion strength or washes away autocrine factors, raising flow instead reduces mineralization. The optimal flow is the intersection of oxygen difference, shear window, and pressure drop, and should be regulated in closed loop using outlet oxygen sensing.

## 詳解 7

Engler 2006 顯示 MSC 經整合素—細胞骨架—核轉錄感知剛度，約 1 kPa、10 kPa、30 kPa 分別偏向不同譜系。剛度改變細胞鋪展、牽引力與 YAP/TAZ 定位，故是分化訊號。注意二維基質結果不能直接套到三維支架，孔徑與降解會改變有效力學環境。

Engler (2006) showed that MSCs sense stiffness through integrin—cytoskeleton—nuclear transcription, with about 1 kPa, 10 kPa, and 30 kPa tending toward different lineages. Stiffness changes cell spreading, traction force, and YAP/TAZ localization, so it is a differentiation signal. Note that two-dimensional substrate results cannot be applied directly to three-dimensional scaffolds; pore size and degradation will change the effective mechanical environment.

## 詳解 8

PLGA 降解加快：釋放由擴散轉向侵蝕主導、突釋後出現二次加速；乳酸與乙醇酸累積令局部 pH 下降，抑制細胞並加速自催化降解；模量提早喪失，缺損未癒合前支架已塌陷。三者耦合，故降解時間要與組織生成時間匹配，並量度 pH 與模量而非只量質量損失。

Faster PLGA degradation: release shifts from diffusion-dominated to erosion-dominated, with a secondary acceleration after burst release; accumulation of lactic acid and glycolic acid lowers local pH, suppressing cells and accelerating autocatalytic degradation; modulus is lost early, and the scaffold collapses before the defect heals. The three are coupled, so degradation time must match tissue formation time, and pH and modulus must be measured rather than only mass loss.

## 詳解 9

ALP 是早期成骨標誌，峰值高只表示成骨程序啟動；最終骨量取決於礦化持續時間、血管供應、力學荷載與破骨重塑。ALP 過早達峰後細胞死亡，骨量仍低。應同時報告 DNA 歸一化 ALP、鈣沉積、骨鈣素與組織學骨面積。

ALP is an early osteogenic marker, and a high peak only indicates that the osteogenic program has started; final bone mass depends on duration of mineralization, vascular supply, mechanical loading, and osteoclastic remodeling. If cells die after ALP peaks too early, bone mass remains low. DNA-normalized ALP, calcium deposition, osteocalcin, and histological bone area should be reported simultaneously.

## 詳解 10

5 mm 厚、半厚度 2.5 mm，遠超約 330 μm 臨界值。三種改法：一、灌流孔道間距縮至約 600 μm，使每點距孔道小於 300 μm；二、降低細胞密度 4 倍，$L_{\text{crit}}$ 只升 2 倍至約 660 μm，仍不足且功能下降；三、預血管化或提高氧分壓，$C_s$ 加倍只令 $L_{\text{crit}}$ 升約 $\sqrt{2}$ 倍。結論：幾何改造收益最大，單靠加氧或減細胞不足。

5 mm thick, with half-thickness 2.5 mm, far exceeds the critical value of about 330 μm. Three modifications: first, reduce perfusion channel spacing to about 600 μm so every point is less than 300 μm from a channel; second, reduce cell density 4-fold, so $L_{\text{crit}}$ rises only 2-fold to about 660 μm, still insufficient and with reduced function; third, prevascularize or raise oxygen partial pressure, where doubling $C_s$ raises $L_{\text{crit}}$ only by about $\sqrt{2}$-fold. Conclusion: geometric modification gives the largest benefit; relying solely on adding oxygen or reducing cells is insufficient.

---

## 實驗報告清單 Lab Report Checklist

| 任務 Task | 內容 Description | 輸出 Output |
|---|---|---|
| Ex 1 | 支架孔隙率、滲透率與模量權衡，附單位檢查 | 表格與 $K$–$\varepsilon$ 圖 |
| Ex 2 | 釋放模型比較，K-P 只擬合首 60% 並報幾何門檻 | 曲線、$n$ 值與機制判斷 |
| Ex 3 | MSC 三系標誌時序與 logistic 擴增 | 三系曲線與細胞數估算 |
| Ex 4 | 灌流剪切，總流量先除孔道數 | 剪切—流量表與最優流量 |
| Ex 5 | 成本與時間數量級模型，列明假設 | 成本表與敏感度討論 |
| Bonus | 氧擴散—反應，用緻密組織 $Q$ 量級 | $L_{\text{crit}}$–$Q$ 圖 |

## 延伸挑戰 Extension Challenge

設計一個梯度孔徑 3D 列印支架：外層孔徑 500 μm 利血管長入，內層 200 μm 利細胞黏附。用一維分段 $K(x)$ 與擴散—反應模型估算壓降與中心氧濃度，再討論梯度方向若反轉會發生甚麼。報告須含敏感度分析：孔徑、細胞密度與流量各變動 ±50% 時，結論是否仍成立。

Design a gradient-pore-size 3D-printed scaffold: outer layer pore size 500 μm to facilitate vascular ingrowth, inner layer 200 μm to facilitate cell adhesion. Use a one-dimensional piecewise $K(x)$ and diffusion–reaction model to estimate pressure drop and central oxygen concentration, then discuss what happens if the gradient direction is reversed. The report must include sensitivity analysis: when pore size, cell density, and flow rate each vary by ±50%, does the conclusion still hold?

## 參考學者與年份 Key References

Langer 1993；Vacanti 1993；Gibson 1982；Ashby 1982；Krogh 1919；Kozeny 1927；Carman 1937；Higuchi 1963；Korsmeyer 1983；Peppas 1985；Pittenger 1999；Dominici 2006；Engler 2006；Discher 2005；Atala 2006；Vunjak-Novakovic 1999；Martin 2004；Bancroft 2002；Griffith 2002。
