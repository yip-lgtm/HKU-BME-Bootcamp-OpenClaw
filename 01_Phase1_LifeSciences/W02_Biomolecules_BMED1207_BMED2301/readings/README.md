# Week 2 Readings — Biomolecules & Biochemistry

## 本週定位：由化學鍵讀到醫療器械

Week 2 對應 HKU BMED1207 Structure and Function of Biomolecules
以及 BMED2301 Biochemistry for Engineers。
呢一週唔係要背四張清單，
而係建立一條工程師嘅因果鏈：
原子與官能團決定分子形狀，
分子形狀決定結合與催化，
結合與催化決定細胞功能，
而細胞功能最終決定生物感測器、藥物載體、
植入物表面同診斷試劑成唔成功。

四大類生物分子係 carbohydrates 碳水化合物、
proteins 蛋白質、lipids 脂質、nucleic acids 核酸。
佢哋表面上好唔同，
底層卻共用同一套物理化學：
共價鍵 covalent bond 提供骨架穩定性，
氫鍵 hydrogen bond、離子作用 ionic interaction、
van der Waals 力同疏水效應 hydrophobic effect
提供可逆、可調、對環境敏感嘅弱作用。
生物醫學工程最常出事嘅地方，
正正係只計共價結構，
忽略 pH、溫度、離子強度同水環境
點樣改寫弱作用與三維形狀。

本閱讀指南保留原有教材與經典論文，
並逐份標註「讀咩、點讀、考試點用、工程點用」。
讀法建議係先用 Campbell 建立全景，
再用 Lehninger 做定量推導，
最後用原始論文睇證據點樣支持模型。
唔好一開始就逐字讀 Lehninger，
因為未有心智模型之前，
細節只會變成孤立名詞。

## Week 2 Learning Objectives 學習目標

完成本週後，你應該能夠：

1. 描述四大類生物分子嘅單體、鍵結、聚合物與功能。
2. 解釋 amino acid sequence 胺基酸序列
   點樣決定 protein structure 蛋白質結構。
3. 應用 Michaelis-Menten kinetics 分析酶反應速率。
4. 分辨 competitive 競爭性、non-competitive 非競爭性
   同 allosteric 變構抑制。
5. 描述 DNA 與 RNA 在結構、穩定性同功能上嘅差異。
6. 分析 carbohydrate 碳水化合物結構與生物功能嘅關係。
7. 用 pH、pKa、自由能同濃度做簡單定量判斷。
8. 將分子概念連到 biosensor 生物感測器、
   drug delivery 藥物遞送同 biomaterial 生物材料。

## Assessment Alignment 評核對齊

- BMED2301 Mid-term，Week 5：
  重點係 enzyme kinetics 酶動力學與 protein structure。
- Lab Report 1：enzyme kinetics experiment 酶動力學實驗。
- 實驗報告最重要唔係貼一條靚曲線，
  而係交代 initial rate 初速率點量、
  substrate concentration 底物濃度點校準、
  重複次數、誤差來源同模型假設是否成立。
- 期中考常見陷阱係混淆 Km 與親和力嘅方向、
  混淆 Vmax 改變與 Km 改變、
  以及將 denaturation 變性等同 peptide bond 水解。

## 中英對照術語表 Terminology

| English | 中文 | 一句定義 |
|---|---|---|
| monomer | 單體 | 組成聚合物嘅重複單位 |
| polymer | 聚合物 | 由單體連接而成嘅大分子 |
| dehydration synthesis | 脫水合成 | 形成鍵時釋出一分子水 |
| hydrolysis | 水解 | 加水斷開化學鍵 |
| functional group | 官能團 | 決定反應性嘅原子組合 |
| amino acid | 胺基酸 | 蛋白質嘅單體 |
| peptide bond | 肽鍵 | 胺基酸之間嘅醯胺鍵 |
| primary structure | 一級結構 | 胺基酸線性序列 |
| secondary structure | 二級結構 | alpha helix 與 beta sheet 等局部摺疊 |
| tertiary structure | 三級結構 | 一條多肽鏈嘅整體三維形狀 |
| quaternary structure | 四級結構 | 多個亞基嘅組裝 |
| denaturation | 變性 | 非共價結構受破壞而失活 |
| active site | 活性位點 | 酶結合底物並催化嘅位置 |
| substrate | 底物 | 被酶轉化嘅反應物 |
| Km | 米氏常數 | 速率達 Vmax 一半時嘅底物濃度 |
| Vmax | 最大速率 | 酶被底物飽和時嘅極限速率 |
| competitive inhibition | 競爭性抑制 | 抑制劑爭奪活性位點 |
| allosteric regulation | 變構調節 | 結合另一位點改變形狀與活性 |
| phospholipid | 磷脂 | 具親水頭與疏水尾嘅膜脂質 |
| fluid mosaic model | 流體鑲嵌模型 | 膜係流動脂雙層加鑲嵌蛋白 |
| nucleotide | 核苷酸 | 糖、鹼基與磷酸組成嘅核酸單體 |
| complementary base pairing | 互補鹼基配對 | A 配 T 或 U，G 配 C |
| melting temperature | 熔解溫度 | 一半雙鏈分開嘅溫度 |
| hydrophobic effect | 疏水效應 | 非極性基團在水中傾向聚集 |
| buffer | 緩衝液 | 抵抗 pH 改變嘅弱酸與共軛鹼系統 |

## 指定閱讀地圖 Annotated Reading Map

### Primary Textbook 主要教材

- Campbell Biology, 11th ed.，Reece et al.，2017，
  Chapter 5 The Structure of Macromolecules。
  讀法：先讀圖與章末概念檢查，
  特別留意 polymer principle 聚合物原理、
  四大類分子嘅對照表同 protein folding 圖。
  工程用途：建立快速分類能力，
  面對新材料時先問單體、鍵型、極性與水溶性。
- Lehninger Principles of Biochemistry, 8th ed.，
  Nelson and Cox，2021，Chapters 2-5。
  讀法：Chapter 2 讀水、pH、緩衝與弱作用；
  Chapter 3 讀胺基酸與肽；
  Chapter 4 讀蛋白質三維結構；
  Chapter 5 讀蛋白質功能，特別係血紅蛋白與結合曲線。
  工程用途：呢四章提供所有定量語言，
  包括 pKa、結合平衡、氧結合與構象改變。
- Molecular Biology of the Cell, 7th ed.，
  Alberts et al.，2022，Part I。
  讀法：唔使逐頁精讀，
  重點係化學鍵、分子形狀、膜與蛋白質機器嘅圖像。
  工程用途：將分子放回細胞尺度，
  理解濃度、擁擠環境與分子機器嘅隨機運動。

### HKU Course Materials 課程材料

- BMED1207 — Structure and Function of Biomolecules。
  對齊重點係結構如何產生功能，
  考試答案要寫出因果鏈，唔好只列名詞。
- BMED2301 — Biochemistry for Engineers。
  對齊重點係定量模型，
  特別係酶動力學、抑制類型與實驗數據擬合。

### Key Papers 經典論文逐篇註解

1. Anfinsen 1973，
   Principles that Govern the Folding of Protein Chains，
   Science 181，223-230。
   核心主張係在適當環境下，
   胺基酸序列包含摺疊成天然結構所需資訊。
   讀時要分清「序列決定熱力學最低能結構」
   同「細胞內摺疊唔需要任何輔助」係兩回事。
2. Watson 1953 與 Crick 1953，
   Molecular Structure of Nucleic Acids，
   Nature 171，737-738。
   兩頁短文提出 DNA double helix 雙螺旋，
   並指出鹼基配對暗示複製機制。
   讀時留意模型點樣同時解釋
   Chargaff 規則、X 射線繞射距離同遺傳資訊複製。
3. Michaelis 1913 與 Menten 1913，
   Die Kinetik der Invertinwirkung，
   Biochemische Zeitschrift 49，333-369。
   呢篇建立酶飽和動力學嘅定量框架。
   今日寫成嘅 Michaelis-Menten 方程
   經後人整理與推廣，
   但飽和、初速率同常數嘅思想源頭在此。
4. Singer 1972 與 Nicolson 1972，
   The Fluid Mosaic Model of the Structure of Cell Membranes，
   Science 175，720-731。
   核心係脂雙層係流體基質，
   膜蛋白以鑲嵌方式分布並可側向移動。
   讀時要問：邊啲蛋白被細胞骨架固定，
   邊啲脂質形成局部有序區域。

### Online Resources 線上資源點用

- Khan Academy Biomolecules：
  用嚟補四大類分子嘅入門圖像，
  適合讀 Campbell 前快速預習。
- Khan Academy Enzyme Kinetics：
  用嚟練習 Km、Vmax 同抑制曲線嘅直覺，
  之後必須回到方程做計算。
- MIT OpenCourseWare Biochemistry：
  用嚟聽推導與做題，
  特別係 pH、熱力學與酶動力學。
- RCSB Protein Data Bank PDB-101：
  用嚟睇真實三維結構，
  唔好只靠課本平面示意圖想像蛋白質。

### Supplementary Reading 補充閱讀

- Berg, Tymoczko and Stryer，Biochemistry，9th ed.，2019。
  寫法較偏機制與醫學例子，
  適合補酶催化與血紅蛋白。
- Lodish et al.，Molecular Cell Biology，9th ed.，2021。
  適合將生物分子連到細胞訊號與膜運輸。

```mermaid
mindmap
  root((Week 2 Biomolecules))
    Carbohydrates
      Monosaccharide
      Glycosidic bond
      Energy and recognition
    Proteins
      Amino acid
      Folding
      Enzyme catalysis
    Lipids
      Phospholipid
      Membrane
      Energy storage
    Nucleic acids
      DNA
      RNA
      Information
```

## 5 個核心心智模型

### 模型 1：序列即資訊，環境決定摺疊結果

- 學者與年份：Anfinsen 1973。
- 機制：多肽鏈嘅胺基酸序列決定
  疏水殘基、帶電殘基、氫鍵供受體嘅排列；
  在水溶液中，疏水核心埋藏、
  表面極性殘基與水作用，
  使天然構象成為低自由能狀態。
- 關鍵數字：典型蛋白質摺疊自由能差
  只約 20 至 60 kJ 每 mol，
  相當於少數氫鍵嘅量級，
  所以 pH 或溫度小改變已可令蛋白質變性。
- BME 應用：重組胰島素、抗體藥物同酶感測器
  都要控制摺疊與聚集；
  序列正確但聚集錯誤，
  產品仍然可以完全無活性。
- 閱讀提示：讀 Anfinsen 1973 時，
  標出 ribonuclease 變性後再摺疊嘅證據，
  同時寫低實驗條件，而唔係只記結論。

### 模型 2：酶係可飽和嘅分子機器

- 學者與年份：Michaelis 1913；Menten 1913。
- 機制：酶先與底物形成 enzyme-substrate complex，
  再轉化成產物並釋放酶；
  當所有活性位點都被佔據，
  增加底物唔再線性增加速率。
- 關鍵數字：若 Km 等於 0.5 mM，
  底物等於 0.5 mM 時速率係 Vmax 一半；
  底物升到 5 mM 時約達 Vmax 嘅 91 percent。
- BME 應用：葡萄糖氧化酶感測器、
  乳酸感測器同酶聯免疫吸附試驗
  都要揀工作濃度範圍，
  避免飽和區令讀數失去分辨力。
- 閱讀提示：永遠先問量度嘅係咪 initial rate，
  因為產物累積與底物耗盡會破壞模型假設。

### 模型 3：誘導契合，而唔係硬鎖匙

- 學者與年份：Koshland 1958。
- 機制：底物結合會誘發酶活性位點構象改變，
  令催化殘基對齊；
  專一性來自結合與構象改變嘅總自由能，
  唔係單靠靜態形狀吻合。
- 關鍵數字：酶可將反應速率提高
  約 10 的 6 次方至 10 的 17 次方倍，
  視反應而定；
  咁大加速來自過渡態穩定化，
  而唔係改變反應總自由能。
- BME 應用：設計抑制劑藥物或人工酶時，
  要考慮蛋白質柔性；
  只用單一靜態結構做 docking 對接，
  可能漏掉真正結合口袋。
- 閱讀提示：將 Fischer 嘅 lock-and-key
  同 Koshland 1958 嘅 induced fit 對照，
  寫低兩者對專一性解釋嘅差別。

### 模型 4：互補配對將化學變成資訊

- 學者與年份：Watson 1953；Crick 1953。
- 機制：DNA 兩條反平行鏈以鹼基配對相連，
  A 配 T 有兩個氫鍵，G 配 C 有三個氫鍵；
  一條鏈嘅序列因此決定另一條鏈，
  使複製與修復成為可能。
- 關鍵數字：B 型 DNA 每轉約 10.5 個鹼基對，
  螺距約 3.4 nm，
  相鄰鹼基對距離約 0.34 nm，
  直徑約 2 nm。
- BME 應用：PCR、DNA 探針、基因測序
  同 CRISPR guide RNA 設計
  都依賴互補配對嘅強度與專一性平衡。
- 閱讀提示：讀 Watson 1953 時，
  留意佢哋點樣用結構直接推論複製，
  呢個係結構生物學最強嘅示範之一。

### 模型 5：膜係流動界面，唔係靜態牆

- 學者與年份：Singer 1972；Nicolson 1972。
- 機制：磷脂親水頭向水、疏水尾向內，
  形成約 4 nm 厚脂雙層；
  膜蛋白鑲嵌其中並可側向擴散，
  膜同時係屏障、反應平台與訊號界面。
- 關鍵數字：脂質側向擴散係數
  數量級約 1 平方微米每秒，
  膜蛋白通常慢得多，
  約 0.01 至 0.1 平方微米每秒。
- BME 應用：liposome 脂質體藥物載體、
  人工細胞膜感測器同植入物表面
  都要處理膜流動性、蛋白吸附與免疫識別。
- 閱讀提示：讀 Singer 1972 時，
  將 fluid 同 mosaic 兩個詞分開解釋，
  前者講運動，後者講組成分布。

```mermaid
flowchart LR
  A[Sequence and composition] --> B[Three dimensional shape]
  B --> C[Binding and catalysis]
  C --> D[Cell function]
  D --> E[Device performance]
  E --> F[Clinical outcome]
```

## 3 個根本分歧

### 分歧 1：蛋白質摺疊由序列完全決定，定係需要細胞環境？

- 一方最強論點：Anfinsen 1973 嘅實驗顯示，
  變性 ribonuclease 在移除變性劑後
  可回復天然結構與活性，
  支持序列包含摺疊資訊。
- 另一方最強論點：細胞內有 chaperone 分子伴侶、
  高濃度擁擠環境、共翻譯摺疊與修飾；
  prion 朊病毒更顯示同一序列可形成不同構象。
- 折衷理解：序列決定能量地景 energy landscape，
  環境與動力學路徑決定實際落入邊個狀態。
- 工程含義：生產治療性蛋白時，
  唔可以只驗 DNA 序列；
  必須驗聚集、構象、活性同儲存穩定性。

### 分歧 2：變構調節係 concerted 定 sequential？

- 一方最強論點：Monod 1965 提出嘅
  concerted model 認為多聚體亞基
  一齊在 T 態與 R 態之間切換，
  能簡潔解釋血紅蛋白協同結合。
- 另一方最強論點：Koshland 1958 延伸出嘅
  sequential model 認為每個亞基
  結合配體後逐個改變構象，
  更能解釋中間狀態與負協同。
- 折衷理解：真實蛋白質常混合兩者，
  不同配體與條件下主導路徑可以改變。
- 工程含義：設計氧載體、變構藥物或生物開關時，
  只用單一 Hill 係數描述曲線並不足夠；
  要量度中間狀態與動力學。

### 分歧 3：細胞膜係均勻流體，定係充滿局部有序域？

- 一方最強論點：Singer 1972 與 Nicolson 1972
  嘅 fluid mosaic model 成功解釋
  膜蛋白側向移動與膜嘅自我修復。
- 另一方最強論點：cholesterol 膽固醇、
  sphingolipid 鞘脂與特定蛋白
  可形成 lipid raft 脂筏等局部有序微域，
  影響訊號傳遞與病毒進入。
- 折衷理解：膜係多尺度異質流體，
  平均流動同局部有序可以同時存在，
  分歧多數來自量度尺度與時間尺度不同。
- 工程含義：脂質體配方唔可以只計平均組成；
  膽固醇比例、粒徑、表面 PEG 化
  都會改變穩定性、蛋白冠與細胞攝取。

```mermaid
graph TD
  A[Membrane model] --> B[Uniform fluid view]
  A --> C[Local domain view]
  B --> D[Lateral diffusion]
  C --> E[Lipid raft signalling]
  D --> F[Design average composition]
  E --> G[Design local composition]
```

## 10 個深度問題

1. 點解疏水效應主要係水嘅熵效應，
   而唔係疏水基團之間有強吸引力？
2. 若兩個蛋白質有一樣胺基酸組成
   但序列次序不同，點解功能可以完全不同？
3. 點解 Km 細通常代表表觀親和力高，
   但 Km 本身唔等於解離常數 Kd？
4. 競爭性抑制劑點解提高表觀 Km
   卻唔改變 Vmax？咩實驗條件下呢個結論失效？
5. 點解酶降低活化能但唔改變反應平衡常數？
6. 點解 DNA 用 thymine 而 RNA 用 uracil，
   呢個選擇同突變修復有咩關係？
7. GC 含量高嘅 DNA 點解通常熔解溫度較高，
   但只數氫鍵數目點解唔足以預測 Tm？
8. 點解磷脂在水中自組裝成雙層，
   而甘油三酯卻形成油滴？
9. 點解加熱、強酸同有機溶劑
   都可以令蛋白質變性，
   但作用機制唔完全相同？
10. 點解生物感測器在緩衝液中表現優秀，
    到血清中卻可能靈敏度大跌？

## Deep Dive 1 四大類生物分子與聚合原理

Carbohydrates、proteins 同 nucleic acids
都係由單體聚合而成，
lipids 則主要靠疏水作用組裝，
唔係嚴格意義嘅聚合物。
脫水合成形成 glycosidic bond 糖苷鍵、
peptide bond 肽鍵或 phosphodiester bond 磷酸二酯鍵，
水解則將聚合物切回單體。
消化、DNA 修復、藥物釋放同可降解支架
本質上都係控制水解速率。

碳水化合物由 monosaccharide 單糖組成，
glucose 葡萄糖係 C6H12O6。
澱粉與糖原用 alpha 連結儲存能量，
纖維素用 beta 連結形成直鏈與氫鍵網絡，
人類缺乏有效分解纖維素嘅酶。
同一個葡萄糖單體，
只因連結方向不同，
就分別成為食物與結構材料，
呢個係結構決定功能最清楚嘅例子。

蛋白質單體係 20 種標準胺基酸，
側鏈 R group 決定極性、電荷與反應性。
核酸單體係 nucleotide，
由五碳糖、含氮鹼基與磷酸組成。
脂質包括 triglyceride 甘油三酯、
phospholipid 磷脂與 steroid 類固醇，
共同點係疏水性強。

真實案例係可降解手術縫線與藥物載體：
polylactic acid 聚乳酸靠酯鍵水解逐步降解，
降解速率受分子量、結晶度、水滲透與 pH 影響。
工程師若只寫「可生物降解」，
而唔量度質量損失、分子量下降與局部酸化，
就無法預測組織反應。

```mermaid
flowchart TD
  A[Monomers] --> B[Dehydration synthesis]
  B --> C[Polymer]
  C --> D[Hydrolysis]
  D --> A
  C --> E[Storage]
  C --> F[Structure]
  C --> G[Information]
```

## Deep Dive 2 蛋白質結構、摺疊與變性

Pauling 1951 提出 alpha helix 與 beta sheet
嘅氫鍵幾何模型，
顯示局部結構受骨架氫鍵規律支配。
一級結構係序列，
二級結構係局部摺疊，
三級結構係整體形狀，
四級結構係亞基組裝。
血紅蛋白有四個亞基，
肌紅蛋白只有一條鏈，
所以前者有協同氧結合，後者主要儲存氧。

蛋白質穩定性可用自由能差描述。
摺疊態與未摺疊態之間嘅平衡
決定天然蛋白比例。
以下方程中，Delta G 係摺疊自由能差，
Delta H 係焓變，T 係絕對溫度，
Delta S 係熵變，R 係氣體常數，
K 係摺疊平衡常數。

$$
\Delta G = \Delta H - T\Delta S
$$

$$
\Delta G^{\circ} = -RT \ln K
$$

數值例子：若摺疊 Delta G 等於負 30 kJ 每 mol，
溫度 298 K，R 等於 8.314 J 每 mol 每 K，
則 K 等於 exp 括號 30000 除以 8.314 乘 298，
約等於 1.8 乘 10 的 5 次方。
即摺疊態對未摺疊態比例約十八萬比一。
但若加熱令 Delta G 變成正 5 kJ 每 mol，
K 跌到約 0.13，
大部分蛋白質變成未摺疊態。
呢個計算解釋點解穩定性裕度其實好窄。

真實案例係鐮狀細胞病：
血紅蛋白 beta 鏈第 6 位 glutamate
被 valine 取代，
表面多咗疏水斑塊，
低氧時血紅蛋白聚合令紅血球變形。
一個胺基酸改變，
經疏水作用放大成血管阻塞，
係分子工程必須尊重序列細節嘅證據。

pH 同樣改寫電荷與結構。
Henderson-Hasselbalch 方程中，
pKa 係酸解離常數負對數，
A 負係共軛鹼濃度，HA 係弱酸濃度。

$$
\mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[A^-]}{[HA]}
$$

數值例子：醋酸 pKa 約 4.76，
若 A 負與 HA 比例係 10 比 1，
pH 等於 4.76 加 1，即 5.76。
若比例係 1 比 10，pH 等於 3.76。
緩衝液設計就係揀 pKa 接近目標 pH 嘅系統。

## Deep Dive 3 酶動力學、抑制與生物感測

Michaelis-Menten 模型假設
酶與底物快速形成複合物，
產物生成係速率決定步驟，
量度期間底物濃度近似不變，
並使用 initial rate 初速率。
方程中 v 係反應速率，
Vmax 係最大速率，
Km 係米氏常數，
方括號 S 係底物濃度。

$$
v = \frac{V_{\max}[S]}{K_m + [S]}
$$

數值例子：Vmax 等於 100 微 mol 每分鐘，
Km 等於 0.5 mM，底物等於 2.0 mM，
v 等於 100 乘 2.0 除以 2.5，
等於 80 微 mol 每分鐘。
若底物只有 0.05 mM，
v 約等於 9.1 微 mol 每分鐘，
接近一級反應區，
速率對底物濃度好敏感，
適合感測器低濃度量度。

Lineweaver-Burk 雙倒數圖
將方程線性化，
但會放大低速率數據嘅誤差，
現代分析應優先用非線性擬合。

$$
\frac{1}{v} = \frac{K_m}{V_{\max}}\frac{1}{[S]} + \frac{1}{V_{\max}}
$$

競爭性抑制提高表觀 Km，
Vmax 不變；
非競爭性抑制降低表觀 Vmax，
Km 可近似不變；
uncompetitive 反競爭性抑制
同時降低表觀 Vmax 與 Km。
變構抑制劑結合活性位點以外位置，
透過構象改變調節活性，
唔可以簡單塞入競爭或非競爭二分法。

真實案例係葡萄糖生物感測器：
glucose oxidase 葡萄糖氧化酶催化葡萄糖氧化，
產生可量度電流或過氧化氫。
若血樣葡萄糖約 5 mM，
而酶層 Km 太低，
感測器會飽和；
工程上可用擴散限制膜
將到達酶層嘅葡萄糖通量降低，
擴大線性範圍，代價係反應變慢。

```mermaid
sequenceDiagram
  participant S as Substrate
  participant E as Enzyme
  participant C as Complex
  participant P as Product
  S->>E: Binding
  E->>C: Form complex
  C->>P: Catalysis
  C->>E: Release enzyme
```

## Deep Dive 4 核酸、互補配對與診斷設計

DNA 係雙鏈、含 deoxyribose 脫氧核糖與 thymine，
RNA 多為單鏈、含 ribose 核糖與 uracil，
可摺疊成複雜三維結構。
DNA 化學穩定，適合長期儲存遺傳資訊；
RNA 較易水解，卻可同時傳訊與催化，
ribozyme 核酶就係 RNA 催化劑。

Watson 1953 與 Crick 1953 嘅模型
將資訊、複製與化學結構連成一體。
Franklin 1953 嘅 X 射線繞射工作
為螺旋參數提供關鍵證據，
今日讀呢段歷史時，
應同時理解模型建構同實驗證據嘅分工。

短 DNA 引物嘅熔解溫度
可用 Wallace 近似式估算，
其中 A、T、G、C 分別代表各鹼基數目，
Tm 單位係攝氏度。

$$
T_m \approx 2(A+T) + 4(G+C)
$$

數值例子：引物有 A 加 T 共 10 個，
G 加 C 共 10 個，
Tm 約等於 20 加 40，即 60 攝氏度。
PCR 退火溫度常設在 Tm 以下約 3 至 5 度，
即約 55 至 57 度作起點，
再以梯度 PCR 優化。
太高會結合不足，太低會非專一結合。

吸光度亦係核酸定量基礎。
Beer-Lambert 定律中 A 係吸光度，
epsilon 係莫耳吸光係數，
c 係濃度，l 係光程。

$$
A = \varepsilon c l
$$

數值例子：雙鏈 DNA 在 260 nm
常用換算係 A260 等於 1 約等於 50 微克每 mL。
若量得 A260 等於 0.40，光程 1 cm，
濃度約 20 微克每 mL。
但蛋白質污染會影響 A280，
所以 A260 除以 A280 比值
要一齊報告，唔可以只報濃度。

真實案例係 PCR 診斷：
引物設計同時平衡 Tm、GC 含量、
二聚體、髮夾結構與專一性。
分子生物學嘅成功往往唔係試劑越強越好，
而係結合強度啱啱好。

```mermaid
stateDiagram-v2
  [*] --> DoubleStrand
  DoubleStrand --> Separated: Heating
  Separated --> PrimerBound: Cooling
  PrimerBound --> Extended: Polymerase
  Extended --> DoubleStrand: New strand
```

## Deep Dive 5 脂質、膜與生物材料界面

磷脂係 amphipathic 兩親分子，
一端親水，一端疏水。
在水中，疏水尾避水，
親水頭向水，
自組裝成 micelle 膠束或 bilayer 雙層，
取決於分子形狀與濃度。
甘油三酯無明顯親水頭，
所以形成油滴儲存能量，
每克脂肪氧化約提供 37 kJ，
高於碳水化合物約 17 kJ 每克。

Singer 1972 與 Nicolson 1972 嘅流體鑲嵌模型
提醒工程師：細胞膜唔係惰性包裝，
而係會流動、會修復、會識別嘅界面。
植入物放入血液後，
幾秒至幾分鐘內蛋白質就會吸附，
形成 protein corona 蛋白冠，
細胞實際見到嘅往往係蛋白冠，
唔係材料原始表面。

膽固醇插入磷脂之間，
在高溫時限制流動，
在低溫時阻止緊密堆積，
起到流動性緩衝作用。
脂質體藥物載體加入膽固醇
可減少藥物洩漏；
表面 PEG 化可減少蛋白吸附與免疫清除，
延長血液循環時間，
但亦可能降低目標細胞攝取，
係典型工程取捨。

真實案例係 liposomal doxorubicin 脂質體阿黴素：
將藥物包入約 100 nm 脂質體，
改變分布與毒性，
減少游離藥物對心臟嘅暴露，
同時利用腫瘤血管通透性增加累積。
成功關鍵唔只係藥物本身，
而係粒徑、脂質組成、表面化學與釋放速率。

```mermaid
classDiagram
  class Phospholipid
  class Membrane
  class MembraneProtein
  class Liposome
  Phospholipid -- Membrane
  MembraneProtein -- Membrane
  Phospholipid -- Liposome
```

## 詳解 1 疏水效應與水熵

疏水基團本身之間只有弱 van der Waals 作用。
真正驅動力係水分子：
非極性表面迫使周圍水形成較有序嘅籠狀結構，
熵降低；
當疏水基團聚集，
暴露於水嘅非極性面積減少，
被束縛嘅水分子釋放，
整體熵增加，自由能降低。
所以蛋白質疏水核心形成、
膜雙層自組裝同油水分離
都可由水熵解釋。
計算上，若聚集令 Delta S 為正，
在 Delta G 等於 Delta H 減 T Delta S 中，
負 T Delta S 項令 Delta G 更負。

## 詳解 2 組成相同但序列不同

蛋白質功能取決於殘基空間排列，
唔只係成分比例。
序列決定邊啲疏水殘基埋入核心、
邊啲帶電殘基留在表面、
邊啲催化殘基在活性位點相遇。
打亂序列相當於打亂摺疊指令，
即使胺基酸數目完全一樣，
三維結構與功能都可以消失。
鐮狀細胞病更顯示，
只改一個殘基已足以改變聚合行為。
因此質譜驗組成唔等於驗序列，
測序與功能測定不可互相取代。

## 詳解 3 Km 與 Kd 嘅分別

Kd 係酶底物複合物解離平衡常數，
描述結合本身。
Km 係動力學常數，
在簡單模型中 Km 等於
k 負 1 加 k2 再除以 k1，
其中 k1 係結合速率常數，
k 負 1 係解離速率常數，
k2 係催化速率常數。
只有當 k2 遠小於 k 負 1 時，
Km 才近似 Kd。
數值例子：k1 等於 10 的 6 次方每 M 每秒，
k 負 1 等於 100 每秒，k2 等於 900 每秒，
Km 等於 1000 除以 10 的 6 次方，
等於 1 mM；
Kd 等於 100 除以 10 的 6 次方，
等於 0.1 mM，兩者差十倍。

## 詳解 4 競爭性抑制點解改變表觀 Km

競爭性抑制劑結合游離酶活性位點，
底物必須以更高濃度先能贏回結合，
所以達半速所需底物濃度上升，
表觀 Km 增加。
但底物濃度趨向無限時，
抑制劑最終被底物 outcompete，
所有酶仍可進入催化循環，
所以 Vmax 不變。
結論失效情況包括抑制劑不可逆結合、
量度未達初速率、底物耗盡、
或抑制劑同時結合其他位點。
實驗上要做多個抑制劑濃度，
用全域非線性擬合分辨模型。

## 詳解 5 酶點解唔改變平衡

酶同時降低正向與逆向反應活化能，
加快到達平衡，
但反應物與產物自由能差不變，
所以平衡常數不變。
若 Delta G 標準值等於負 11.4 kJ 每 mol，
298 K 時 K 約等於 exp 括號 11400 除以 2478，
約等於 100。
加酶前後 K 都係約 100，
差別只係到達平衡所需時間。
若有人聲稱酶令不利反應自動變有利，
通常係忽略 ATP 水解等耦合反應嘅能量輸入。

## 詳解 6 DNA 用 T 而 RNA 用 U

Cytosine 胞嘧啶可自發脫氨變成 uracil。
若 DNA 本來就用 uracil，
修復系統分唔清邊個 U 係正常鹼基、
邊個係損傷。
DNA 改用 thymine，
即甲基化 uracil，
令任何出現喺 DNA 嘅 U 都可被識別為錯誤並修復。
RNA 壽命較短、拷貝多，
用較便宜嘅 uracil 已足夠。
呢個係化學成本、資訊保存與修復辨識之間嘅演化取捨。

## 詳解 7 GC 含量與 Tm

G-C 配對有三個氫鍵，A-T 有兩個，
所以 GC 高通常 Tm 高。
但雙鏈穩定性亦受鹼基堆積 stacking、
序列鄰居、鹽濃度、引物長度
與錯配位置影響。
同樣 GC 百分比，
鹼基排列不同，
堆積自由能可以不同。
Wallace 式只適合短引物粗估，
正式設計應使用 nearest-neighbor 熱力學模型，
並在實際鹽與引物濃度下計算。

## 詳解 8 磷脂雙層與油滴

磷脂有親水頭與兩條疏水尾，
形狀近似圓柱，
適合形成平面雙層，
親水頭向水，疏水尾向內。
甘油三酯三條脂肪酸鏈接甘油，
整體高度疏水，
無足夠親水表面穩定雙層，
所以聚集為油滴，
將疏水體積藏在內部，
減少與水接觸面積。
分子形狀參數同親疏水平衡
共同決定自組裝結構，
呢個原則直接用於脂質體與乳劑設計。

## 詳解 9 變性機制唔同

加熱增加分子運動，
破壞氫鍵與疏水核心穩定性；
強酸或強鹼改變胺基酸電荷，
破壞離子作用並引起靜電排斥；
有機溶劑降低水嘅疏水效應，
令疏水殘基暴露更有利；
尿素干擾氫鍵與水結構。
佢哋共同結果係非共價結構瓦解，
但肽鍵通常仍然完整，
所以變性唔等於水解。
移除變性條件後，
部分蛋白質可再摺疊，
Anfinsen 1973 實驗正係利用呢一點。

## 詳解 10 感測器到血清中失效

緩衝液成分簡單，
血清卻含高濃度白蛋白、脂質、鹽與代謝物。
蛋白質會吸附到感測表面，
阻塞底物擴散與電子傳遞；
內源物質可產生干擾電流；
黏度改變擴散係數；
pH 與離子強度改變酶 Km 與活性。
結果係靈敏度下降、基線漂移與反應變慢。
工程對策包括抗污染塗層、
選擇性膜、內標校正、
稀釋樣本與在真實基質中做校準，
而唔係只報緩衝液檢測限。

## 一週閱讀排程與自測清單

- Day 1：Campbell Chapter 5 全景，
  畫四大類分子對照表。
- Day 2：Lehninger Chapters 2-3，
  練 pH、pKa、胺基酸電荷。
- Day 3：Lehninger Chapter 4 與 Anfinsen 1973，
  畫蛋白質四級結構圖。
- Day 4：酶動力學方程與抑制，
  手算至少五題 Km 與 Vmax。
- Day 5：Watson 1953、Crick 1953、
  Singer 1972、Nicolson 1972，
  對照 DNA 與膜模型。
- Day 6：用 PDB-101 睇一個真實蛋白質，
  標出活性位點與疏水核心。
- Day 7：閉卷答 10 個深度問題，
  再對照詳解修正因果鏈。

自測時每題都要做到三件事：
講出機制、寫出數字或方程、
舉一個 BME 應用或失效案例。
只背定義唔算完成，
能夠預測改變 pH、溫度、濃度或序列後
系統點反應，先算真正理解。

## 常見考試陷阱

- Km 細代表表觀親和力高，方向唔好掉轉。
- Vmax 取決於總酶濃度，
  加倍酶量通常加倍 Vmax，但 Km 不變。
- 競爭性抑制改表觀 Km，
  非競爭性抑制主要改表觀 Vmax。
- 變性破壞非共價結構，
  唔等於肽鍵斷裂。
- DNA 雙鏈反平行，
  寫序列時要標 5 prime 與 3 prime 方向。
- 脂質唔係聚合物，
  唔好寫脂質由單體脫水聚合而成。
- 膜流動唔代表所有膜蛋白自由漂移，
  細胞骨架與脂筏可限制運動。
- 酶加快到達平衡，
  唔改變平衡常數。

## 結語：讀分子即係讀工程規格

Week 2 嘅閱讀表面上係生物化學，
實際上係一份分子規格書。
序列係規格，形狀係介面，
Km 與 Vmax 係性能參數，
Tm 係熱穩定規格，
膜組成係界面規格。
將來設計感測器、藥物載體或植入物時，
每一個規格都要有量度方法、
工作範圍與失效模式。
讀完本週，唔好只問「呢個分子叫咩名」，
要問「改變邊個變量，
功能會點變，點樣量度，
同埋喺真實人體環境入面會唔會失效」。
