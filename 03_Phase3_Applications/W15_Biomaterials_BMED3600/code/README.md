# Week 15 Code Lab — Biomaterials (Structure and Properties)
## Python Computational Biomaterials Lab — BMED3600 生物材料計算實驗

> **Dependencies 依賴**: `numpy`, `scipy`, `matplotlib`, `pandas`, `seaborn`
> **Estimated time 預計時間**: 3–4 hours 小時
> **Learning goal 學習目標**: Analyse material properties 分析材料性質、model polymer degradation kinetics 模擬聚合物降解動力學、corrosion and wear analysis 腐蝕與磨損分析、surface energy 表面能計算。
> **安全說明**: 本文件所有 Python 都是教學片段，請在自己環境逐段理解後執行；不要直接執行來源倉庫的任何腳本或建置指令。

生物材料學的核心困難不是「找最強的材料」，而是同時滿足互相衝突的約束：承重植入物要夠硬又不能太硬，否則遮蔽骨骼應力；關節面要耐磨又不能產生引發骨溶解的微粒；可降解支架要在組織長好之前保持強度，之後又要及時消失；表面要讓蛋白質正確吸附、讓目標細胞貼附，卻不要引發過度纖維包囊。程式的價值，是把這些定性口號變成可計算、可比較、可證偽的數字：模量比、半衰期、接觸角、磨損體積、腐蝕穿透深度。本實驗保留原有四個練習——材料性質比較、聚合物降解、表面能與接觸角、關節磨損——並修正原稿三處明顯錯誤：降解圖的力學失效線單位（應為 10 kDa 而非 10000）、磨損載荷（70 kg 人體三倍體重約 2.1 kN 而非 21 kN）、表面侵蝕速率量級。理解修正本身就是學習：單位檢查往往比模型本身更能救命。

## 中英對照術語表 Terminology

| 中文 | English | 本週用法 |
|---|---|---|
| 楊氏模量 | Young's modulus, E | 剛度，應力遮蔽的來源 |
| 屈服強度 | yield strength, σ_y | 永久變形的起點 |
| 應力遮蔽 | stress shielding | 植入物太硬，骨骼卸載而萎縮 |
| 本體侵蝕 | bulk erosion | 水滲入整體，分子量先跌 |
| 表面侵蝕 | surface erosion | 只在表面逐層消失 |
| 自催化 | autocatalysis | 酸性降解產物加速水解 |
| 數均分子量 | number-average molecular weight, Mn | 強度維持的指標 |
| 接觸角 | contact angle, θ | 親水／疏水的量度 |
| 表面能 | surface energy, γ | 分散與極性分量 |
| 磨損係數 | wear coefficient, k | Archard 方程的核心 |
| 骨溶解 | osteolysis | 磨損微粒引發的骨吸收 |
| 點蝕 | pitting corrosion | 局部腐蝕，比均勻腐蝕危險 |
| 鈍化膜 | passive film | TiO2 等氧化層保護金屬 |
| 生物活性玻璃 | bioactive glass | 與骨形成化學鍵結 |
| 異物反應 | foreign body reaction | 巨噬細胞與纖維包囊 |

## 5 個核心心智模型

### 模型 1：材料選擇是約束優化，不是排行榜（Ashby 2011）
- **機制 mechanism**：Ashby 2011 的材料選擇法把設計要求寫成性能指數 performance index，例如輕而硬的拉桿用 E/ρ，輕而強的拉桿用 σ_y/ρ；先以約束 constraint 篩走不合格者，再以指數排序。
- **BME 應用**：髖關節柄要在疲勞強度、模量匹配、腐蝕、磨損四個約束下選材，單看 σ_y 會選到模量 210 GPa 的 CoCrMo，卻帶來最嚴重的應力遮蔽。
- **具體數字**：皮質骨 E≈18 GPa；Ti-6Al-4V 110 GPa（約 6.1 倍）、SS316L 190 GPa（10.6 倍）、CoCrMo 210 GPa（11.7 倍）。比剛度 E/ρ：Ti 合金約 24.8、SS316L 約 23.8、Al2O3 約 95（單位 MPa·m³/kg 量級），陶瓷在指數上勝出卻脆。

### 模型 2：應力遮蔽是並聯彈簧的載荷分配（Huiskes 1987）
- **機制**：Huiskes 1987 等人的有限元研究把骨與植入物視為並聯承載，載荷按剛度比例分配；Wolff 1892 的骨重塑定律再把卸載翻譯成骨吸收。
- **BME 應用**：股骨柄越硬、越粗，近端股骨越卸載，長期出現骨量流失與鬆動；這推動了低模量 β-鈦合金（E≈55–80 GPa）與多孔結構（有效模量可降至 5–20 GPa）。
- **具體數字**：若植入物與骨截面積相同，Ti 柄承擔約 110/(110+18)=86% 載荷，骨只剩 14%；換成有效模量 20 GPa 的多孔鈦，骨份額回升至約 47%。

### 模型 3：降解有兩種拓撲——本體侵蝕與表面侵蝕（von Burkersroda 2002）
- **機制**：von Burkersroda 2002 指出，關鍵是水滲入速率與鍵斷裂速率的競賽：水快、反應慢 → 本體侵蝕，分子量整體先跌、質量後跌；反應快、水慢 → 表面侵蝕，尺寸逐層縮小、內部完好。PLGA 屬前者，聚酸酐 polyanhydride 屬後者。
- **BME 應用**：藥物釋放想要可預測的零級釋放，表面侵蝕較理想；承重支架怕本體侵蝕的突然崩塌，強度在質量幾乎未變時已喪失。
- **具體數字**：50:50 PLGA 的 Mn 半衰期約 0.87 個月，PLA 約 13.9 個月（見下文計算）；同一材料質量半衰期可比 Mn 半衰期遲數倍，這正是臨床上「看似完好卻突然斷裂」的來源。

### 模型 4：身體先看見的是蛋白質層，不是材料本身（Ratner 2004；Anderson 2008）
- **機制**：植入後數秒至數分鐘，血漿蛋白質吸附形成 conditioning film；Ratner 2004 強調蛋白質的種類、構象與取向決定後續細胞行為。Anderson 2008 的異物反應框架再串連巨噬細胞、異物巨細胞與纖維包囊。
- **BME 應用**：表面能與接觸角不是表面化學的裝飾，而是預測纖維蛋白原吸附、血小板黏附與成骨細胞貼附的第一道篩選。
- **具體數字**：水的表面張力 72.8 mN/m；PTFE 水接觸角約 108°（疏水），羥基磷灰石 HA 約 20–40°（親水）；中等親水（約 40–70°）常對細胞貼附最有利，極端兩端都差。

### 模型 5：磨損的傷害由微粒生物學放大，不只由體積決定（Willert 1977；Archard 1953）
- **機制**：Archard 1953 的磨損方程給出體積 V=kFL；但 Willert 1977 觀察到聚乙烯微粒與骨溶解的關聯後，學界明白 0.1–1 μm 微粒被巨噬細胞吞噬、釋放 TNF-α 等因子，驅動破骨細胞吸收骨骼。
- **BME 應用**：高交聯 UHMWPE 把磨損率降至傳統的約四分之一到十分之一；陶瓷對陶瓷體積磨損最低，卻有脆裂與吱吱聲 squeaking 的代價。
- **具體數字**：傳統金屬對 UHMWPE 線性磨損約 0.1–0.2 mm/年；高交聯後約 0.02–0.05 mm/年；陶瓷對陶瓷約 0.001–0.01 mm/年量級。體積差十倍，微粒數目可差百倍。

```mermaid
mindmap
  root((Biomaterials W15))
    Mechanics 力學
      Modulus 模量
      Yield 屈服
      Stress shielding 應力遮蔽
    Degradation 降解
      Bulk erosion 本體侵蝕
      Surface erosion 表面侵蝕
      Autocatalysis 自催化
    Surface 表面
      Contact angle 接觸角
      Protein adsorption 蛋白吸附
      Foreign body 異物反應
    Tribology 摩擦學
      Archard wear 磨損
      Particles 微粒
      Osteolysis 骨溶解
```

## 3 個根本分歧

### 分歧 1：植入物應該「惰性隔離」還是「生物活性整合」？
- **惰性派最強論證**：Charnley 1961 以來的低摩擦關節置換證明，化學惰性、力學可靠的材料（UHMWPE、鈷鉻合金）可服役數十年；活性表面反應不可控，可能引發炎症與不可預測的降解。Williams 2008 對生物相容性的定義亦強調「在特定應用中引發適當宿主反應」，而非一律追求結合。
- **活性派最強論證**：Hench 1971 的生物活性玻璃與 Kokubo 1990 的仿生磷灰石塗層能與骨形成化學鍵結，界面強度遠高於纖維包囊隔離；牙種植體與骨整合 osseointegration 的成功顯示「被身體接納」比「被身體容忍」更耐久。
- **含義 implication**：選擇取決於界面功能：關節面要惰性低磨損，骨界面要活性整合；同一植入物不同部位可用不同策略，例如鈦柄表面粗化促骨長入、關節面保持光滑惰性。

### 分歧 2：可降解支架的強度喪失應該快還是慢？
- **慢派最強論證**：骨癒合需 3–6 個月、血管重塑需數月，支架太早軟化會塌陷；PLA 類材料 Mn 半衰期以年計，力學保險係數高。
- **快派最強論證**：長期存在的異物持續引發炎症與應力遮蔽，酸性降解產物遲放不如早而分散地釋放；50:50 PLGA 約 2 個月大致吸收，適合藥物載體與軟組織。
- **含義**：沒有「最佳降解速率」，只有與組織再生速率的匹配問題；設計時要畫兩條曲線——支架強度下降曲線與新生組織強度上升曲線——兩者之和在任何時刻都不能低於生理載荷。

### 分歧 3：金屬對金屬大頭關節是進步還是災難？
- **支持方最強論證**：大直徑金屬頭降低脫位風險、體積磨損遠低於傳統聚乙烯，年輕活躍患者理論上受益；早期登記數據曾顯示良好存活率。
- **反對方最強論證**：金屬離子與奈米微粒引發假瘤 pseudotumor 與淋巴細胞反應，邊緣載荷 edge loading 時磨損暴增；多款產品被召回，登記數據顯示翻修率顯著高於其他配對。
- **含義**：實驗室磨損模擬器 under ideal alignment 的低磨損，不保證臨床中手術角度偏差、微分離 microseparation 下的表現；選材證據必須包含最壞工況，而非平均工況。

## 10 個深度問題

1. 為何模量最高的材料往往不是承重骨植入物的最佳選擇？用並聯彈簧模型量化。
2. Ashby 指數 E/ρ 與 σ_y/ρ 分別對應哪種載荷模式？用錯指數會選錯什麼？
3. 本體侵蝕材料為何質量未變、強度已喪失？Mn 與質量哪個先跌，為何？
4. PLGA 中乙醇酸比例提高為何降解加快，但 50:50 又比純 PGA 快？結晶度如何介入？
5. 自催化如何令厚試樣的中心比表面降解更快？這對支架尺寸設計有何含義？
6. 接觸角 30° 與 110° 的表面，哪個更適合骨細胞貼附？為何答案不是「越親水越好」？
7. Owens–Wendt 法需要兩種測試液體，為何一種不夠？方程未知數是什麼？
8. Archard 方程預測磨損體積，為何臨床骨溶解與體積相關性不完美？微粒尺寸如何修正？
9. 不鏽鋼均勻腐蝕率低，為何點蝕與縫隙腐蝕仍令它在長期植入中落後於鈦合金？
10. 若要設計可降解冠狀動脈支架，你會如何用降解曲線與組織再生曲線證明任何時刻都不塌陷？

```mermaid
flowchart TD
  A[Define function 定義功能] --> B[Constraints 約束篩選]
  B --> C[Modulus match 模量匹配]
  B --> D[Corrosion 腐蝕]
  B --> E[Degradation 降解速率]
  C --> F[Ashby index 指數排序]
  D --> F
  E --> F
  F --> G[Surface design 表面設計]
  G --> H[Wear and particles 磨損微粒]
  H --> I[Preclinical test 臨床前測試]
```

## 核心方程總覽 Key Equations

**方程一：應力遮蔽載荷分配（並聯彈簧）**

$$ \frac{F_{bone}}{F_{total}} = \frac{E_b A_b}{E_b A_b + E_i A_i} $$

其中 E_b、A_b 為骨的模量與截面積，E_i、A_i 為植入物者。例：E_b=18 GPa、E_i=110 GPa、面積相等 → 骨份額 = 18/128 = 14.1%。

**方程二：本體侵蝕分子量衰減（一級動力學）**

$$ M_n(t) = M_{n0} e^{-k_d t}, \qquad t_{1/2} = \frac{\ln 2}{k_d} $$

M_n0 為初始數均分子量，k_d 為降解速率常數（month⁻¹）。例：50:50 PLGA，k_d=0.8 → t_1/2=0.693/0.8=0.87 個月；PLA，k_d=0.05 → 13.9 個月。

**方程三：Archard 磨損方程**

$$ V = k F L $$

V 為磨損體積（mm³），k 為磨損係數（mm³/(N·m)），F 為法向載荷（N），L 為滑動距離（m）。例：金屬對 UHMWPE，k=2.0×10⁻⁶、F=2100 N、每步 L=0.7 m → 每步 V=2.94×10⁻³ mm³；一千萬步共 29,400 mm³（即 29.4 cm³）。

**方程四：Owens–Wendt 表面能方程**

$$ \gamma_l (1+\cos\theta) = 2\left(\sqrt{\gamma_s^d \gamma_l^d} + \sqrt{\gamma_s^p \gamma_l^p}\right) $$

上標 d 為分散分量 dispersive，p 為極性分量 polar，θ 為接觸角。例見 Deep Dive 3 的逐步計算。

**方程五：法拉第腐蝕穿透率**

$$ CR = \frac{i_{corr} M}{n F \rho} $$

i_corr 為腐蝕電流密度，M 為摩爾質量，n 為電子數，F 為法拉第常數 96485 C/mol，ρ 為密度。它提醒我們：腐蝕率不是材料常數，而是電化學系統（材料＋環境＋應力）的輸出。


## Python 實作實驗 Python Labs

以下四個練習對應原稿四個主題：材料性質比較、聚合物降解、表面能與接觸角、關節磨損與腐蝕。每段程式都先定義參數與單位，再計算，最後印出可核對的數字；請逐段閱讀後在自己的環境執行，並把輸出與文中手算例對照。若兩者不一致，先檢查單位，不要先懷疑模型——生物材料計算最常見的錯誤是 GPa 與 MPa、kDa 與 Da、每步與每年混淆。程式只用 numpy 與 matplotlib 的基本功能，避免把學習重點淹沒在套件細節裡。

### 練習一：材料性質與應力遮蔽 Materials and stress shielding

這個練習把皮質骨與四種植入材料放在同一張表，計算模量比、比剛度與並聯彈簧載荷份額。注意 Al2O3 的比剛度最高，但它脆、抗拉強度與斷裂韌性低，Ashby 圖上「勝出」不等於臨床勝出；這正是模型一所說的約束優化：先用韌性、腐蝕、疲勞等約束篩選，再用指數排序。程式印出的骨份額假設骨與植入物截面積相等，屬教學簡化；真實股骨柄的截面積、形狀與界面結合都會改變分配，Huiskes 1987 的有限元分析正是為了處理這種幾何效應。做完後試把植入物截面積改為骨的一半，觀察骨份額如何回升，理解為何「細柄」與「低模量」是兩條獨立的減遮蔽路線。

```python
import numpy as np

# E: Young's modulus (GPa); rho: density (g/cm^3); sigma_y: yield strength (MPa)
materials = {
    "Cortical bone 皮質骨": dict(E=18, rho=1.9, sigma_y=120),
    "Ti-6Al-4V 鈦合金": dict(E=110, rho=4.43, sigma_y=880),
    "SS316L 不鏽鋼": dict(E=190, rho=8.0, sigma_y=290),
    "CoCrMo 鈷鉻鉬": dict(E=210, rho=8.3, sigma_y=900),
    "Al2O3 氧化鋁陶瓷": dict(E=380, rho=3.95, sigma_y=400),
    "Porous Ti 多孔鈦": dict(E=20, rho=2.5, sigma_y=300),
}
E_bone = materials["Cortical bone 皮質骨"]["E"]
for name, m in materials.items():
    specific_stiffness = m["E"] * 1000 / (m["rho"] * 1000)  # MPa*m^3/kg
    bone_share = E_bone / (E_bone + m["E"])  # equal cross-section areas
    print(f"{name:22s} E/rho={specific_stiffness:6.1f}  bone load share={bone_share:.1%}")
# Expected: Ti-6Al-4V bone share about 14.1%; porous Ti about 47.4%
```

### 練習二：聚合物降解動力學 Polymer degradation kinetics

本體侵蝕的分子量衰減用一級動力學近似，Mn 隨時間指數下降；但質量流失要等分子量跌至可溶寡聚體門檻（約 10 kDa 量級）後才明顯，所以質量曲線遲於 Mn 曲線。程式同時畫出 50:50 PLGA 與 PLA 的 Mn 曲線，並標出 10 kDa 力學失效線；原稿把這條線寫成 10000（單位混淆），正確寫法是 10 kDa。讀圖時要分清三個時間：Mn 半衰期、跌破失效線的時間、質量大致消失的時間，三者可相差數倍。von Burkersroda 2002 的框架提醒我們，厚試樣內部酸性產物排不出去，自催化令中心降解更快，一級模型只是起點；支架設計若只用薄膜數據外推到厚壁植入物，會系統性低估崩塌風險。

```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 24, 241)          # months
Mn0 = 100.0                           # kDa, initial number-average MW
polymers = {"PLGA 50:50": 0.8, "PLA": 0.05}   # kd in 1/month
for name, kd in polymers.items():
    Mn = Mn0 * np.exp(-kd * t)
    t_half = np.log(2) / kd
    t_fail = np.log(Mn0 / 10.0) / kd  # time to reach 10 kDa
    print(f"{name}: t_half={t_half:.2f} months, reaches 10 kDa at {t_fail:.2f} months")
    plt.plot(t, Mn, label=name)
plt.axhline(10, ls="--", label="10 kDa failure line 力學失效線")
plt.xlabel("Time (months)"); plt.ylabel("Mn (kDa)")
plt.legend(); plt.tight_layout(); plt.show()
# Expected: PLGA t_half about 0.87 months; PLA about 13.86 months
```

### 練習三：Owens–Wendt 表面能 Surface energy

一種測試液體只給一條方程，卻有分散與極性兩個未知數，所以至少需要兩種液體（常用水與二碘甲烷）。把方程改寫成線性形式後，兩條方程聯立即可解出固體的分散分量與極性分量。程式用一組教學數據示範求解，並檢查解是否為正：若解出負分量，通常代表接觸角量測有誤、表面粗糙或化學不均勻，Wenzel 與 Cassie–Baxter 效應使表觀接觸角偏離楊氏接觸角。Ratner 2004 的觀點是，表面能數字本身不是目的，它預測蛋白質吸附的傾向；把表面能、接觸角與細胞貼附實驗三者對照，才算完成一次完整的表面表徵。做完後試把水接觸角由 65 度改為 110 度，觀察極性分量如何消失。

```python
import numpy as np

# Test liquids: total, dispersive, polar surface tension (mN/m)
liquids = {
    "water 水": dict(gamma=72.8, d=21.8, p=51.0, theta_deg=65),
    "diiodomethane 二碘甲烷": dict(gamma=50.8, d=50.8, p=0.0, theta_deg=40),
}
rows, rhs = [], []
for liq in liquids.values():
    theta = np.deg2rad(liq["theta_deg"])
    rows.append([np.sqrt(liq["d"]), np.sqrt(liq["p"])])
    rhs.append(liq["gamma"] * (1 + np.cos(theta)) / 2)
x, y = np.linalg.solve(np.array(rows), np.array(rhs))
gamma_d, gamma_p = x**2, y**2
print(f"dispersive 分散分量 = {gamma_d:.1f} mN/m")
print(f"polar 極性分量      = {gamma_p:.1f} mN/m")
print(f"total 總表面能      = {gamma_d + gamma_p:.1f} mN/m")
```

### 練習四：Archard 磨損與法拉第腐蝕 Wear and corrosion

磨損與腐蝕都是「速率乘時間」的問題，但單位陷阱最多。Archard 方程中載荷用牛頓、滑動距離用米、磨損係數用 mm³/(N·m)，三者一致才得到 mm³。原稿把 70 kg 人體三倍體重的關節載荷寫成 21 kN，正確約為 70×9.81×3 ≈ 2.06 kN，即約 2.1 kN，差了十倍，磨損體積亦會差十倍。腐蝕穿透率由法拉第定律換算，i_corr 用 A/cm²、密度用 g/cm³ 時，結果是 cm/s，要再換算成年穿透量；程式把換算寫清楚，避免把每秒數字誤讀成年率。最後比較不鏽鋼與鈦合金的均勻腐蝕率，並思考：均勻率低不代表安全，點蝕的局部穿透可以快幾個數量級，這正是長期植入偏好鈦合金的原因之一。

```python
# Archard wear: V = k * F * L
k = 2.0e-6          # mm^3/(N*m), metal-on-UHMWPE teaching value
F = 70 * 9.81 * 3   # N, about 2.1 kN (not 21 kN)
L_step = 0.7        # m sliding per step
steps = 10_000_000  # ten million steps
V = k * F * L_step * steps
print(f"Joint load 載荷 = {F:.0f} N; wear volume 磨損體積 = {V:.1f} mm^3 per 10M steps")

# Faraday corrosion penetration rate
F_const = 96485     # C/mol
def penetration_mm_per_year(i_corr_uA_cm2, M, n, rho):
    i = i_corr_uA_cm2 * 1e-6                 # A/cm^2
    cm_per_s = i * M / (n * F_const * rho)   # cm/s
    return cm_per_s * 10 * 365.25 * 24 * 3600  # mm/year

print("SS316L  :", round(penetration_mm_per_year(0.05, 56, 2, 8.0), 4), "mm/year")
print("Ti alloy:", round(penetration_mm_per_year(0.01, 48, 4, 4.43), 4), "mm/year")
```

```mermaid
sequenceDiagram
  participant Body as Body 身體
  participant Surface as Implant surface 植入物表面
  participant Protein as Proteins 蛋白質
  participant Cell as Cells 細胞
  Body->>Surface: implantation 植入
  Protein->>Surface: adsorption within minutes 數分鐘吸附
  Cell->>Protein: reads protein layer 辨讀蛋白層
  Cell-->>Body: integration or fibrous capsule 整合或纖維包囊
```

```mermaid
stateDiagram-v2
  [*] --> Intact 完好
  Intact --> BulkErosion 本體侵蝕: water ingress 水滲入
  BulkErosion --> MnDrop 分子量下跌
  MnDrop --> StrengthLoss 強度喪失
  StrengthLoss --> MassLoss 質量流失
  MassLoss --> Absorbed 吸收完成
  Intact --> SurfaceErosion 表面侵蝕: fast surface reaction
  SurfaceErosion --> Shrinking 逐層縮小
  Shrinking --> Absorbed
```

```mermaid
gantt
  title Scaffold degradation vs tissue healing 支架降解與組織癒合
  dateFormat YYYY-MM-DD
  section Scaffold 支架
  Strength maintained 強度維持 :a1, 2026-01-01, 90d
  Gradual softening 逐漸軟化 :a2, after a1, 90d
  section Tissue 組織
  Early healing 早期癒合 :b1, 2026-01-01, 60d
  Load-bearing tissue 承重組織 :b2, after b1, 120d
```

## Deep Dive 專題深挖

### Deep Dive 1：應力遮蔽的量化與對策

應力遮蔽不是「鈦太硬」一句話可以概括的。並聯彈簧模型顯示，載荷份額由剛度乘截面積決定，所以減遮蔽有三條路線：降低材料模量（β-鈦合金約 55–80 GPa）、減小截面積（細柄、短柄）、降低有效模量（多孔結構可達 5–20 GPa）。三條路線的代價不同：低模量合金的疲勞與耐磨要重新驗證，細柄提高界面應力與鬆動風險，多孔結構的孔隙率與強度互相牽制。Huiskes 1987 的有限元工作顯示，近端骨卸載最嚴重，骨吸收亦由近端開始；Wolff 1892 的重塑定律則提供生物學翻譯：骨按應變歷史增減。設計練習是把三條路線各算一次骨份額，再列出各自的失效模式，體會 Ashby 2011 所說的「約束先於指數」。臨床登記數據亦提醒，影像上看見骨量流失不等於必然翻修，功能與症狀要一併判讀。

### Deep Dive 2：本體侵蝕的自催化與尺寸效應

PLGA 水解產生乳酸與乙醇酸，酸性產物若排不出去，會催化更多酯鍵斷裂，形成正回饋。薄膜中酸容易擴散走，降解均勻；厚試樣中心酸積聚，中心比表面更快，於是出現外殼完整、內部已成黏液的異質降解。von Burkersroda 2002 把這歸納為擴散與反應的競賽，並指出臨界尺寸概念：小於臨界厚度均勻降解，大於則異質。對藥物載體，這意味粒徑改變釋放曲線；對承重支架，這意味實驗室薄片的半衰期不能直接外推到毫米級支柱。對策包括加入鹼性填料緩衝、設計多孔通道幫助產物排出、或選用表面侵蝕的聚酸酐。計算上，一級動力學只描述平均 Mn，無法描述空間梯度；若要建模，需要反應擴散方程，這是把本週程式推向研究級的自然下一步。

### Deep Dive 3：Owens–Wendt 逐步計算

設固體分散分量與極性分量為未知數 x² 與 y²（x、y 為其平方根）。二碘甲烷極性分量近乎零，接觸角 40 度時方程簡化為 50.8×(1+cos40°)=2×x×√50.8，解得 x 約 6.30，分散分量約 39.7 mN/m。再代入水接觸角 65 度：72.8×(1+cos65°)=2×(x√21.8 + y√51.0)，解得 y 約 3.14，極性分量約 9.8 mN/m，總表面能約 49.4 mN/m。這個表面以分散作用為主、極性弱，屬中等親水，與蛋白質吸附的判讀要結合纖維蛋白原與白蛋白的競爭吸附。注意接觸角量測的遲滯（前進角與後退角之差）可達十度以上，粗糙表面更令表觀角度偏離楊氏角度；報告表面能時必須同時報告量測方法與遲滯，否則數字不可比較。練習三的程式正是把這兩步聯立求解，讀者應手算一次再對照輸出。

### Deep Dive 4：磨損微粒的生物學放大

Archard 方程預測體積，但骨溶解由微粒數目、尺寸與形狀驅動。0.1–1 μm 的聚乙烯微粒最易被巨噬細胞吞噬並觸發 TNF-α、IL-1、IL-6 等因子，進而活化破骨細胞；太大吞不下形成異物巨細胞，太小則反應較弱。Willert 1977 的組織學觀察把微粒與骨溶解連起來，改變了關節置換的設計方向：高交聯 UHMWPE 降低磨損率，維生素 E 穩定化對抗氧化，陶瓷與金屬配對追求更低體積卻帶來脆裂、吱吱聲與金屬離子等新問題。金屬對金屬大頭關節的召回史說明，磨損模擬器的理想對位條件不能代表臨床邊緣載荷。判讀磨損數據時要問四件事：體積、微粒尺寸分布、離子釋放、最壞工況表現；只報體積是把生物學問題誤當力學問題。

### Deep Dive 5：腐蝕、鈍化與點蝕

鈦合金的耐腐蝕來自自發形成的 TiO2 鈍化膜，膜破損後在含氧環境中可再鈍化；不鏽鋼靠鉻氧化膜，但在氯離子環境與縫隙缺氧條件下，局部膜破裂後難以修復，形成點蝕與縫隙腐蝕，局部穿透遠快於均勻率。法拉第換算給出的是均勻腐蝕的平均穿透，適合比較材料量級，不適合預測點蝕壽命。臨床上還要考慮微動腐蝕：模組化錐形接頭在微動下反覆刮走鈍化膜，金屬離子與微粒釋放增加。Anderson 2008 的異物反應框架與腐蝕產物相連：離子與微粒既是化學刺激，也是免疫刺激。材料選擇因此要在力學、腐蝕、磨損、生物反應四個約束下同時求解，回到模型一的約束優化；任何單一指標的冠軍，都可能在另一個約束下出局。

## 詳解 Worked Solutions

### 詳解 1：骨載荷份額
骨與鈦柄截面積相等時，骨份額 = 18/(18+110) = 14.1%，植入物承擔 85.9%。換成有效模量 20 GPa 的多孔鈦，骨份額 = 18/(18+20) = 47.4%。結論：降低有效模量比換合金更能減遮蔽，但要同時檢查多孔結構強度。

### 詳解 2：Ashby 指數選擇
輕而硬的拉桿用 E/ρ，輕而強的拉桿用 σ_y/ρ，受彎構件指數含平方根項。用錯指數等於用錯載荷模式：髖柄主要受彎與扭轉，只用 E/ρ 會高估陶瓷、低估韌性要求。先寫載荷模式，再選指數。

### 詳解 3：Mn 與質量先後
本體侵蝕中水先滲入整體，酯鍵隨機斷裂，Mn 立即下跌；質量要等鏈短至可溶寡聚體才流失，所以 Mn 先跌、質量後跌。強度跟 Mn 走，故出現質量未變、強度已喪失的危險窗口。

### 詳解 4：PLGA 比例與結晶度
乙醇酸較親水，提高其比例通常加快吸水與水解；但純 PGA 結晶度高，水難以滲入晶區，反而慢於非晶的 50:50 PLGA。速率由親水性與結晶度共同決定，非單調，這是常見考點。

### 詳解 5：自催化與尺寸
厚試樣中心酸性產物擴散路徑長，積聚催化水解，中心降解快於表面。設計含義：支架支柱厚度有臨界值，超過會異質崩塌；多孔通道與鹼性填料可緩解。薄膜數據不可直接外推。

### 詳解 6：接觸角與細胞貼附
30 度親水表面通常較利蛋白質以有利構象吸附與細胞貼附；110 度疏水表面蛋白質易變性。但過度親水亦可能令蛋白層不穩定，中等親水約 40–70 度常最佳。答案不是越親水越好，而是存在窗口。

### 詳解 7：Owens–Wendt 未知數
未知數是固體分散分量與極性分量共兩個，一種液體只給一條方程，無法聯立。兩種液體（其一極性近零）給兩條方程，解出兩分量。量測須報告遲滯與粗糙度，否則不可比較。

### 詳解 8：Archard 與骨溶解
以 k=2.0×10⁻⁶ mm³/(N·m)、F=2100 N、每步 0.7 m 計，每步磨損 2.94×10⁻³ mm³，一千萬步約 29,400 mm³。但骨溶解還取決於微粒尺寸：0.1–1 μm 最具生物活性，體積相同、尺寸不同，臨床後果可差很遠。

### 詳解 9：不鏽鋼點蝕
不鏽鋼均勻腐蝕率低，但氯離子與縫隙缺氧令鈍化膜局部破裂後難以修復，點蝕局部穿透快。鈦合金 TiO2 膜再鈍化能力強，故長期植入佔優。判讀腐蝕要看局部失效，不只看平均率。

### 詳解 10：可降解支架證明
畫兩條曲線：支架強度隨 Mn 下降，組織強度隨癒合上升；要求任何時刻兩者之和大於生理載荷乘安全係數。用練習二的 kd 估算支架跌破失效線時間，再與組織承重時間對照，調整材料比例或支柱尺寸直至曲線不交叉出危險區。

## 總結與自我檢查 Summary and Self-Check

本週把生物材料選擇寫成約束優化：模量匹配對抗應力遮蔽，降解拓撲決定強度與質量的先後，蛋白質層翻譯表面化學，微粒生物學放大磨損後果，鈍化與點蝕決定長期腐蝕命運。四個程式練習分別量化這四組關係，輸出數字應與手算例一致：骨份額約 14.1%、PLGA 半衰期約 0.87 個月、表面能約 49.4 mN/m、千萬步磨損約 29,400 mm³。若任何一項對不上，先查單位。自我檢查時，試不用看文稿回答十條深度問題，並指出每條問題對應哪個心智模型；答不出來的，正是下週複習的起點。

## References 參考文獻

- Anderson, J. M. (2008). Biological responses to materials. Annual Review of Materials Research, 38, 363–391.
- Archard, J. F. (1953). Contact and rubbing of flat surfaces. Journal of Applied Physics, 24, 981–988.
- Ashby, M. F. (2011). Materials Selection in Mechanical Design (4th ed.). Butterworth-Heinemann.
- Charnley, J. (1961). Arthroplasty of the hip: a new operation. The Lancet, 277, 1129–1132.
- Hench, L. L. (1971). Bioceramics and the origin of life. （生物活性玻璃經典工作，見 Hench & Wilson 1993 專著。）
- Huiskes, R., Weinans, H., & van Rietbergen, B. (1992). The relationship between stress shielding and bone resorption around total hip stems. Clinical Orthopaedics and Related Research, 274, 124–134.
- Kokubo, T., Kushitani, H., et al. (1990). Solutions able to reproduce in vivo surface-structure changes in bioactive glass-ceramic A-W. Journal of Biomedical Materials Research, 24, 721–734.
- Owens, D. K., & Wendt, R. C. (1969). Estimation of the surface free energy of polymers. Journal of Applied Polymer Science, 13, 1741–1747.
- Ratner, B. D. (2004). Biomaterials science: an interdisciplinary endeavor. （見 Ratner et al., Biomaterials Science, Academic Press。）
- von Burkersroda, F., Schedl, L., & Göpferich, A. (2002). Why degradable polymers undergo surface erosion or bulk erosion. Biomaterials, 23, 4221–4231.
- Willert, H. G., & Semlitsch, M. (1977). Reactions of the articular capsule to wear products of artificial joint prostheses. Journal of Biomedical Materials Research, 11, 157–164.
- Williams, D. F. (2008). On the mechanisms of biocompatibility. Biomaterials, 29, 2941–2953.
- Wolff, J. (1892). Das Gesetz der Transformation der Knochen. Berlin: Hirschwald.
