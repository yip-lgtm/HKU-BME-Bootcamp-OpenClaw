# Week 2 Notes — Biomolecules & Biochemistry 生物分子與生物化學

> 課程身份：HKU BME Bootcamp Phase 1 Life Sciences，Week 2，BMED1207 / BMED2301。
> 本週主線：四大類生物分子——蛋白質 proteins、核酸 nucleic acids、碳水化合物 carbohydrates、脂質 lipids——如何由化學鍵與非共價作用力組裝成可運作的細胞機器，並如何成為生物醫學工程 biomedical engineering 的設計對象：藥物靶點、診斷標誌、生物材料與藥物傳遞載體。
> 學習方法：先掌握心智模型，再用方程量化，最後用臨床與工程案例驗證。考試不只問定義，更問「數字改變時系統如何回應」。

## 本週學習目標 Learning Objectives

- 能解釋胺基酸 amino acids 的分類、肽鍵 peptide bond 與蛋白質四級結構層次。
- 能推導 Michaelis-Menten 方程，區分 Km、Kd、kcat 與催化效率 catalytic efficiency。
- 能比較 DNA 與 RNA 的化學差異，並計算鹼基配對、分子量與長度。
- 能說明單糖、雙糖、多糖的醣苷鍵 glycosidic bond 如何決定儲存或結構功能。
- 能用兩親性 amphipathicity 解釋磷脂雙層自組裝、膜流動性與脂質體 liposome 設計。
- 能把 ATP 水解自由能、葡萄糖氧化與脂肪能量密度做定量比較。
- 能判斷突變、抑制劑與環境變化對結構和功能的連鎖影響。

## 中英對照術語表 Terminology

| English | 中文 | 定義重點 | BME 應用 |
|---|---|---|---|
| Amino acid | 胺基酸 | 含氨基、羧基與側鏈 R group | 蛋白質工程 |
| Peptide bond | 肽鍵 | 脫水縮合形成的醯胺鍵 | 測序與合成 |
| Primary structure | 一級結構 | 胺基酸線性序列 | 突變判讀 |
| Secondary structure | 二級結構 | α 螺旋與 β 摺疊等局部規則構象 | 穩定性預測 |
| Tertiary structure | 三級結構 | 整條鏈的三維摺疊 | 藥物靶點口袋 |
| Quaternary structure | 四級結構 | 多亞基組裝 | 血紅蛋白、抗體 |
| Denaturation | 變性 | 非共價結構破壞、功能喪失 | 蛋白質純化 |
| Chaperone | 分子伴侶 | 輔助摺疊並防止聚集 | 摺疊病治療 |
| Enzyme | 酶 | 降低活化能的生物催化劑 | 診斷與藥物靶點 |
| Substrate | 底物 | 酶作用的分子 | 代謝分析 |
| Active site | 活性位點 | 結合與催化底物的區域 | 抑制劑設計 |
| Michaelis constant Km | 米氏常數 | 速率達 Vmax 一半時的底物濃度 | 酶活性測定 |
| Turnover number kcat | 轉化數 | 每個酶每秒轉化的底物數 | 催化效率 |
| Competitive inhibition | 競爭性抑制 | 抑制劑與底物爭同一位點 | ACE 抑制劑 |
| Nucleotide | 核苷酸 | 鹼基加五碳糖加磷酸 | DNA 與 RNA 單元 |
| Phosphodiester bond | 磷酸二酯鍵 | 核酸骨架連接鍵 | 定序與 PCR |
| Monosaccharide | 單糖 | 單一糖單元 | 血糖監測 |
| Glycosidic bond | 醣苷鍵 | 連接糖單元的鍵 | 多糖功能判定 |
| Phospholipid | 磷脂 | 親水頭加兩條疏水尾 | 細胞膜與脂質體 |
| Amphipathic | 兩親性 | 同時親水與疏水 | 自組裝載體 |
| Fluid mosaic model | 流動鑲嵌模型 | 膜蛋白在脂質雙層中側向移動 | 受體與通道 |
| Allosteric regulation | 別構調節 | 遠端位點結合改變構象與活性 | 代謝控制 |
| Glycoprotein | 醣蛋白 | 連有寡糖鏈的蛋白質 | 細胞識別與疫苗 |

## 5 個核心心智模型

### 模型 1：序列決定結構、結構決定功能 Sequence–Structure–Function

- 學者與年份：Anfinsen 1973 提出熱力學假說 thermodynamic hypothesis，源自核糖核酸酶 RNase A 變性後可復性的實驗。
- 機制：20 種天然胺基酸的側鏈在極性、電荷、大小與疏水性上不同；一級序列在給定溶劑、pH 與溫度下傾向摺疊到自由能較低的天然構象 native conformation。疏水殘基多埋入核心，極性與帶電殘基多暴露表面。
- 具體數字：一個 100 個殘基的蛋白質，理論序列空間為 20 的 100 次方，遠超可枚舉範圍；胰島素 insulin 只有 51 個胺基酸，IgG 抗體約 150 kDa，兩者都靠精確摺疊形成結合面。
- BME 應用：重組蛋白藥物、單株抗體 monoclonal antibody、酶替代療法 enzyme replacement therapy 都必須控制摺疊與聚集；一個活性位點突變即可使催化效率下降千倍以上。
- 工程判讀：不要只看突變位置，要同時看殘基性質變化、是否位於核心或介面、以及是否破壞氫鍵或二硫鍵 disulfide bond。

### 模型 2：酶是可飽和的催化機器 Saturable Catalysis

- 學者與年份：Michaelis 1913 與 Menten 1913 建立恆態動力學框架；Briggs 1925 與 Haldane 1925 進一步給出恆態推導。
- 機制：酶先與底物形成 ES 複合物，再生成產物。底物低時速率近似一級反應，底物高時酶被佔滿，速率趨向 Vmax。
- 具體數字：典型 Km 約 10^-4 至 10^-2 M，kcat 可由約 1 每秒到 10^4 每秒甚至更高；碳酸酐酶 carbonic anhydrase 的 kcat 約 10^6 每秒量級，接近擴散限制。
- BME 應用：臨床酶學以 ALT、AST、LDH、ALP 活性輔助診斷肝、心肌與骨骼疾病；血糖試紙利用葡萄糖氧化酶 glucose oxidase 的反應電流定量葡萄糖。
- 工程判讀：設計生物感測器 biosensor 時，工作濃度應與 Km 同量級，否則低濃度靈敏度差或高濃度早飽和。

### 模型 3：中央法則是信息流模型 Central Dogma as Information Flow

- 學者與年份：Watson 1953 與 Crick 1953 提出 DNA 雙螺旋；Crick 1958 提出中央法則，Meselson 1958 與 Stahl 1958 證明半保留複製 semi-conservative replication。
- 機制：DNA 儲存信息，轉錄 transcription 產生 RNA，翻譯 translation 在核糖體上按密碼子 codon 合成蛋白質。鹼基配對 A-T、G-C 使複製可模板化。
- 具體數字：人類單倍體基因組約 3.2×10^9 bp，編碼約 20,000 種蛋白質；64 個密碼子對應 20 種胺基酸與終止訊號，具簡併性 degeneracy。
- BME 應用：PCR、基因測序、基因治療、mRNA 疫苗與 CRISPR 編輯都建立在模板配對與信息流之上。
- 工程判讀：診斷探針 probe 的特異性來自配對自由能差異，GC 含量與熔解溫度 melting temperature 必須量化設計。

### 模型 4：兩親性驅動自組裝 Amphipathic Self-Assembly

- 學者與年份：Singer 1972 與 Nicolson 1972 提出流動鑲嵌模型 fluid mosaic model。
- 機制：磷脂的親水頭朝向水、疏水尾避開水，自發形成雙層，減少疏水表面暴露，整體自由能下降。膜蛋白以疏水跨膜段嵌入，膽固醇 cholesterol 調節流動性。
- 具體數字：生物膜厚約 5 至 10 nm，单个脂質分子面積約 0.5 nm²，脂質側向擴散係數約 1 μm²/s 量級，跨層 flip-flop 則慢得多。
- BME 應用：脂質體 liposome、微胞 micelle 與脂質奈米粒 lipid nanoparticle 是 mRNA 與抗癌藥的傳遞載體；人工膜用於生物感測器與藥物滲透測試。
- 工程判讀：粒徑、表面電荷與 PEG 修飾共同決定循環時間與免疫清除，不能只優化包封率。

### 模型 5：熱力學決定方向、動力學決定速度 Thermodynamics vs Kinetics

- 學者與年份：Krebs 1937 闡明三羧酸循環 citric acid cycle；Lipmann 1941 提出 ATP 作為能量貨幣的概念框架。
- 機制：反應能否自發看自由能變化 ΔG，實際多快看活化能與酶濃度。細胞把放能反應與吸能合成耦合 coupling，並用別構調節控制通量 flux。
- 具體數字：ATP 水解標準轉化自由能約 -30.5 kJ/mol，細胞條件下可達約 -50 kJ/mol；葡萄糖完全氧化約產生 30 至 32 ATP。
- BME 應用：代謝工程、癌細胞 Warburg 效應靶向、組織工程的氧與營養供應設計，都需同時算能量與速率。
- 工程判讀：ΔG 為負不代表速率足夠；生物反應器若氧傳遞受限，熱力學可行仍會失敗。

```mermaid
mindmap
  root((Biomolecules))
    Proteins
      Amino acids
      Folding
      Enzymes
    Nucleic acids
      DNA
      RNA
      Replication
    Carbohydrates
      Glucose
      Glycogen
      Cellulose
    Lipids
      Phospholipids
      Membranes
      Liposomes
```

## 3 個根本分歧

### 分歧 1：蛋白質摺疊是熱力學終點還是動力學路徑問題

- A 方最強論證：Anfinsen 1973 的 RNase A 實驗顯示去除變性劑後序列可回到活性構象，支持天然態是自由能低點，序列包含摺疊信息。
- B 方最強論證：Bryngelson 1987 與 Wolynes 1987 的漏斗模型 funnel model 強調路徑與中間態，細胞內擁擠環境、共翻譯摺疊與分子伴侶會改變可達狀態，錯誤摺疊可被動力學陷阱 kinetic trap 困住。
- 含意 implication：治療澱粉樣蛋白 amyloid 疾病時，只穩定天然態未必足夠，還要阻止聚集核 nucleation 與清除錯誤摺疊體；蛋白質生產也要控制摺疊路徑而非只看最終序列。

### 分歧 2：酶催化主要靠過渡態穩定還是量子隧穿等動力學效應

- A 方最強論證：Pauling 1948 提出酶與過渡態 transition state 的互補結合最強，降低活化能；過渡態類似物常是強抑制劑，支持此觀點。
- B 方最強論證：Klinman 2013 與 Kohen 2013 等研究顯示部分氫轉移反應有顯著氫隧穿 hydrogen tunnelling 與同位素效應，經典越壘圖像不足以解釋速率與溫度依賴。
- 含意 implication：抑制劑設計仍以過渡態類似為主軸，但在氫轉移酶與同位素藥物設計中，必須考慮隧穿對速率與選擇性的修正，不能把所有催化都簡化為靜態口袋結合。

### 分歧 3：膜是均勻流體還是功能性微區組織

- A 方最強論證：Singer 1972 的流動鑲嵌模型強調脂質與蛋白側向流動，FRAP 實驗確實測到快速側向擴散，支持流體圖像。
- B 方最強論證：脂筏 lipid raft 與細胞骨架柵欄模型指出膽固醇、鞘脂 sphingolipid 與蛋白相互作用形成奈米級微區，膜並非均勻混合，受體聚集可放大訊號。
- 含意 implication：藥物傳遞與受體靶向設計要考慮微區定位與膜組成異質性；人工膜若只用單一磷脂，可能高估或低估藥物滲透與受體活性。

## 10 個深度問題

1. 一個胺基酸突變如何由殘基性質、位置與結構層次預測功能影響，而非只背疾病名稱？
2. 為什麼 Km 不等於酶與底物的解離常數 Kd，兩者在什麼條件下近似相等？
3. 競爭性、非競爭性與反競爭性抑制在藥物設計與毒理上有何不同後果？
4. 為什麼許多藥物靶向 GPCR，這與膜蛋白結構、訊號放大與可藥性有何關係？
5. DNA 突變若取代酶活性中心的關鍵殘基，從密碼子到表型的連鎖如何量化？
6. 碳水化合物的鍵型與分支如何使同一葡萄糖單元分別成為儲能物與結構材料？
7. 為什麼脂肪能量密度約為碳水化合物的兩倍多，計算依據是什麼？
8. 細胞如何把 DNA 複製錯誤率壓到極低，各層校對各貢獻多少數量級？
9. 為什麼有些蛋白質需要分子伴侶，伴侶是在改變化學平衡還是動力學路徑？
10. 若所有酶的 Km 同時增加 10 倍，代謝通量、底物濃度與穩態會如何重排？

## 核心方程與定量工具 Quantitative Toolkit

Michaelis-Menten 方程描述初始速率 v0 與底物濃度 [S] 的關係，其中 Vmax 為最大速率，Km 為半飽和濃度。

$$v_0=\frac{V_{max}[S]}{K_m+[S]}$$

變量定義：v0 單位可為 μmol/min，[S] 與 Km 單位同為濃度如 mM。當 [S] 等於 Km，v0 等於 Vmax 的一半；當 [S] 遠大於 Km，v0 趨近 Vmax；當 [S] 遠小於 Km，v0 近似與 [S] 成正比。

最大速率與酶總量及轉化數的關係如下，其中 [E]T 為酶總濃度，kcat 為每酶每秒產物數。

$$V_{max}=k_{cat}[E]_T$$

數值例子：若 kcat 為 100 每秒，[E]T 為 0.01 μM，則 Vmax 為 1 μM 每秒，即 60 μM 每分鐘。提高酶量可提高 Vmax，但不改變 Km，這是區分酶量不足與親和力改變的關鍵。

自由能與平衡常數的關係如下，其中 R 為氣體常數 8.314 J/mol·K，T 為絕對溫度，Keq 為平衡常數。

$$\Delta G^{\circ\prime}=-RT\ln K_{eq}$$

數值例子：37°C 即 310 K 時 RT 約 2.58 kJ/mol；若 Keq 為 1000，ln Keq 約 6.91，ΔG°′ 約 -17.8 kJ/mol，表示產物在平衡時占優勢。

ATP 水解的實際自由能受 ATP、ADP 與無機磷酸 Pi 濃度比影響，公式中的 Q 為反應商。

$$\Delta G=\Delta G^{\circ\prime}+RT\ln\frac{[ADP][P_i]}{[ATP]}$$

數值例子：取 ΔG°′ 為 -30.5 kJ/mol，細胞內 [ATP] 約 5 mM、[ADP] 約 0.5 mM、[Pi] 約 5 mM，濃度項約 5×10^-4，ln 約 -7.6，RT ln Q 約 -19.6 kJ/mol，故 ΔG 約 -50 kJ/mol，遠比標準值更負。

競爭性抑制的表觀 Km 如下，其中 [I] 為抑制劑濃度，Ki 為抑制常數，Vmax 不變。

$$K_m^{app}=K_m\left(1+\frac{[I]}{K_i}\right)$$

數值例子：Km 為 0.2 mM，[I] 為 0.1 mM，Ki 為 0.05 mM，則倍率為 1 加 2 等於 3，表觀 Km 為 0.6 mM；提高底物可部分克服抑制。

```mermaid
flowchart TD
  A[Substrate rises] --> B{Enzyme saturated}
  B -->|No| C[Rate rises steeply]
  B -->|Yes| D[Rate near Vmax]
  C --> E[First order region]
  D --> F[Zero order region]
```

## Deep Dive 1 蛋白質結構層次與突變判讀

蛋白質一級結構是胺基酸序列，肽鍵由前一殘基羧基與後一殘基氨基脫水縮合形成，具有部分雙鍵性質而近平面。二級結構主要由骨架氫鍵穩定：α 螺旋每圈 3.6 個殘基，氫鍵連接第 i 與 i+4 殘基；β 摺疊由相鄰鏈段間氫鍵形成，側鏈交替指向兩側。三級結構由疏水效應、氫鍵、離子鍵、van der Waals 作用與二硫鍵共同維持。四級結構是多亞基組裝，例如血紅蛋白 hemoglobin 由兩個 α 與兩個 β 亞基組成，氧結合具協同性 cooperativity。

推導與判讀示例：脯氨酸 proline 的側鏈與骨架氮成環，缺乏可供氫鍵的骨架 NH，且 φ 角受限，因此常破壞 α 螺旋，被稱為 helix breaker。甘氨酸 glycine 側鏈只有氫，柔性最高，常出現在轉角 turn。把核心疏水亮氨酸 leucine 換成帶電精氨酸 arginine，會把電荷埋入低介電核心，摺疊自由能顯著上升，可能導致變性或聚集；相反表面保守替換影響通常較小。

真實案例：鐮狀細胞病 sickle cell disease 源於 β 球蛋白第 6 位谷氨酸被纈氨酸取代，表面出現疏水斑塊，脫氧血紅蛋白聚合形成纖維，紅細胞變形。這證明單一殘基性質改變可在四級組裝層面放大為細胞與器官病變。工程上，胰島素與抗體生產需監測二硫鍵配對與聚集體含量，否則活性與免疫原性都會受影響。

```mermaid
graph TD
  A[Primary sequence] --> B[Secondary motifs]
  B --> C[Tertiary fold]
  C --> D[Quaternary assembly]
  D --> E[Biological function]
  C --> F[Misfolding risk]
  F --> G[Aggregation]
```

## Deep Dive 2 酶動力學推導與抑制劑設計

反應寫作 E 加 S 可逆形成 ES，再生成 E 加 P。恆態假設 steady-state assumption 認為 ES 濃度在初始速率階段近似不變，由此得到 Km 等於 k-1 加 k2 再除以 k1，其中 k1 為結合速率常數，k-1 為解離速率常數，k2 在簡單模型中等於 kcat。這個推導說明 Km 混合了結合與催化兩步，不是純結合常數。

 worked example 工作例：某酶在底物 1 mM 時速率 80 μmol/min，在 0.1 mM 時速率 40 μmol/min。設未知 Vmax 與 Km，兩式相除可解得 Km 為 0.125 mM，Vmax 為 90 μmol/min。驗證：90 乘 1 除以 1.125 等於 80；90 乘 0.1 除以 0.225 等於 40，完全吻合。若誤設 Vmax 為 100，兩組數據給出不一致 Km，提示假設錯誤，這是實驗數據一致性檢查的典型方法。

抑制類型判讀：競爭性抑制提高表觀 Km、Vmax 不變；純非競爭性抑制降低 Vmax、Km 不變；反競爭性抑制兩者都降低。真實案例：甲氨蝶呤 methotrexate 競爭二氫葉酸還原酶，卡托普利 captopril 抑制血管緊張素轉換酶 ACE，阿司匹林 aspirin 不可逆乙醯化 COX 酶。設計藥物時要問抑制可否被底物累積克服、半衰期由結合解離還是酶再合成決定。

```mermaid
sequenceDiagram
  participant S as Substrate
  participant E as Enzyme
  participant P as Product
  S->>E: Bind active site
  E->>E: Form ES complex
  E->>P: Catalyse and release
  P-->>E: Enzyme free again
```

## Deep Dive 3 核酸化學、複製保真與分子診斷

核苷酸由鹼基、五碳糖與磷酸組成。DNA 用脫氧核糖 deoxyribose，2 prime 位置為氫；RNA 用核糖 ribose，2 prime 羥基使其更易水解。B 型 DNA 右手螺旋，每圈約 10.5 bp，每 bp 上升 0.34 nm，直徑約 2 nm。A-T 有兩條氫鍵，G-C 有三條，但雙螺旋穩定性也來自鹼基堆疊 base stacking 與疏水效應，不能只數氫鍵。

定量例：1000 bp 雙鏈 DNA 長度為 1000 乘 0.34 nm 等於 340 nm；平均每 bp 分子量約 660 Da，總分子量約 660 kDa。若 GC 含量 60%，則 G 與 C 各 300 個，A 與 T 各 200 個，氫鍵總數為 600 乘 3 加 400 乘 2 等於 2600 條，但熔解溫度還受鹽濃度、長度與錯配位置影響。

真實案例：PCR 引物 primer 設計需平衡 GC 含量約 40% 至 60% 與熔解溫度，太短特異性差，太長退火慢。複製保真由鹼基選擇、聚合酶 3 prime 至 5 prime 外切校對 proofreading 與錯配修復 mismatch repair 三層疊加，錯誤率由約 10^-5 降至約 10^-9 至 10^-10 每 bp 每代量級。

```mermaid
stateDiagram-v2
  [*] --> ClosedDNA
  ClosedDNA --> OpenFork: Helicase unwinds
  OpenFork --> LeadingStrand: Continuous synthesis
  OpenFork --> LaggingStrand: Okazaki fragments
  LeadingStrand --> Proofreading
  LaggingStrand --> Proofreading
  Proofreading --> ClosedDNA: Ligation complete
```

## Deep Dive 4 碳水化合物鍵型、儲能與血糖工程

葡萄糖 glucose 是六碳醛糖 aldose，果糖 fructose 是酮糖 ketose，核糖 ribose 是五碳糖。麥芽糖 maltose 為 α1-4 連接，乳糖 lactose 為 β1-4 連接，蔗糖 sucrose 為 α1-β2 連接。澱粉 starch 與糖原 glycogen 以 α1-4 主鏈加 α1-6 分支儲存能量，分支多意味非還原端多，可快速釋放葡萄糖。纖維素 cellulose 以 β1-4 連接形成直鏈與氫鍵網絡，人體缺乏纖維素酶而不能消化，卻提供膳食纖維與材料強度。

能量計算：葡萄糖氧化自由能約 -2870 kJ/mol，摩爾質量 180 g/mol，每克約 15.9 kJ，營養學約 4 kcal/g。棕櫚酸等脂肪酸碳更還原、含氧比例低，每克約 37 kJ，約 9 kcal/g。差異來自氧化態 oxidation state：脂肪碳平均氧化態更低，完全氧化到二氧化碳釋放更多電子與能量。

真實案例：連續血糖監測 continuous glucose monitor 多用葡萄糖氧化酶或脫氫酶反應電流推算間質液葡萄糖，必須校正延遲、氧干擾與酶 Km。透明質酸 hyaluronic acid 是重複二糖聚合物，用於關節潤滑與組織工程水凝膠；殼聚醣 chitosan 則用於傷口敷料與藥物載體。

```mermaid
classDiagram
  class Carbohydrate
  class Monosaccharide
  class Disaccharide
  class Polysaccharide
  Carbohydrate <|-- Monosaccharide
  Carbohydrate <|-- Disaccharide
  Carbohydrate <|-- Polysaccharide
  Polysaccharide : alpha bonds storage
  Polysaccharide : beta bonds structure
```

## Deep Dive 5 脂質、膜流動性與藥物傳遞

脂肪酸 fatty acid 由羧基與烴鏈組成，飽和鏈可緊密堆積，不飽和順式雙鍵造成 kink 而降低熔點並提高流動性。三酸甘油脂 triglyceride 是甘油連三條脂肪酸，適合無水儲能。磷脂有兩條尾與極性頭，適合成膜。膽固醇在高溫限制鏈運動、在低溫阻止緊密結晶，雙向緩衝流動性。

定量例：直徑 100 nm 的球形脂質體，表面積為 4πr²，r 為 50 nm，面積約 31,400 nm²；若每個脂質佔 0.5 nm²，雙層約需 2 乘 31,400 除以 0.5，約 125,600 個脂質分子。內部水體體積約 4/3πr³，扣除膜厚後可估算水溶性藥物包封量；疏水藥則分配進雙層，分配係數 partition coefficient 決定載藥與釋放。

真實案例：mRNA 疫苗的脂質奈米粒含可電離脂質 ionizable lipid，酸性製備時帶正電包封 RNA，生理 pH 近中性以降低毒性，進入內體酸化後再帶電促進逃逸。工程設計同時優化粒徑約 80 至 100 nm、包封率、血清穩定性與肝外靶向，不能只看體外轉染。

```mermaid
flowchart LR
  A[Phospholipid] --> B[Hydrophilic head]
  A --> C[Hydrophobic tails]
  B --> D[Water interface]
  C --> E[Bilayer core]
  D --> F[Liposome vesicle]
  E --> F
  F --> G[Drug delivery]
```

## 詳解 1 單一突變的結構功能預測

先定位：殘基在核心、表面、活性位點、結合介面還是轉角。再比較性質：大小、電荷、極性、疏水性與特殊限制如脯氨酸與甘氨酸。例：500 殘基蛋白第 200 位甘氨酸換脯氨酸，若原位在 α 螺旋中段，脯氨酸缺骨架 NH 且環限制角度，螺旋可能中斷或彎折；若原位本來在轉角，影響可能小甚至穩定轉角。保守替換如亮氨酸換異亮氨酸通常影響小，非保守如谷氨酸換纈氨酸在表面可造成疏水聚集，鐮狀血紅蛋白即為例。定量工具包括 ΔΔG 預測、保守性分數與結構模型，但最終需活性與穩定性實驗驗證。

## 詳解 2 Km 與 Kd 的差別

Kd 是 ES 解離平衡常數，等於 k-1 除以 k1，只描述結合。Km 等於 k-1 加 k2 再除以 k1，包含催化步。當 k2 遠小於 k-1，ES 多半先解離而非生成產物，Km 近似 Kd；當 k2 與 k-1 同量級或更大，Km 明顯大於 Kd。數值例：k1 為 10^7 每 M 每秒，k-1 為 1000 每秒，則 Kd 為 0.1 mM；若 k2 為 9000 每秒，Km 為 10000 除以 10^7 等於 1 mM，是 Kd 的 10 倍。故低 Km 不必然代表結合最緊，也可能只是催化慢。

## 詳解 3 三類抑制的藥物後果

競爭性抑制可被高底物克服，適合需要可逆調節的靶點，劑量需考慮內源底物濃度。非競爭性抑制降低有效酶量，提高底物不能完全挽救，毒素與重金屬常屬此類或不可逆抑制。反競爭性抑制只結合 ES，底物越高越能形成可被抑制的複合物，在多底物反應與病原酶中可能具選擇性。判讀實驗時看 Vmax 與表觀 Km 同時如何變，並用不同底物濃度驗證；只測單一濃度無法區分機制。臨床上還要看 Ki、選擇性、組織分布與脫靶效應。

## 詳解 4 GPCR 為何成為主要藥物靶點

GPCR 是七次跨膜受體，細胞外感知激素、神經傳遞物與光，細胞內活化 G 蛋白與第二信使 second messenger，一個受體可放大產生許多 cAMP 或鈣訊號。它們種類多、組織分布特異、口袋可結合小分子，且位於細胞表面不需藥物穿膜，因此可藥性 druggability 高。代價是同源受體交叉反應與脫敏 desensitization。工程上可用結構生物學與偏向性激動 biased agonism 選擇下游路徑，減少副作用。

## 詳解 5 活性中心突變的連鎖效應

DNA 單核苷酸改變先改變密碼子，可能為同義、錯義或無義突變。若活性中心組氨酸 histidine 作為酸鹼催化殘基被丙氨酸取代，質子轉移能力喪失，kcat 可下降 10^3 至 10^6 倍，即使 Km 變化不大，kcat/Km 仍崩塌。底物可能累積、上游通路受阻、下游產物缺乏，表型取決於是否有旁路 pathway 與組織需求。酶替代療法與藥理伴侶 pharmacological chaperone 分別補充活性或穩定殘存酶，選擇取決於突變是催化死亡還是摺疊不穩。

## 詳解 6 醣苷鍵如何決定碳水化合物功能

同一葡萄糖單元，α1-4 連接形成螺旋狀澱粉與糖原，易被澱粉酶水解，適合儲能；α1-6 分支增加末端數，糖原可在運動時快速分解。β1-4 連接使纖維素鏈筆直並形成片層氫鍵，機械強度高但人體不能水解。糖蛋白與糖脂的寡糖鏈則以分支與末端糖如唾液酸 sialic acid 編碼識別信息，影響免疫、血型與病原結合。功能不只由單體決定，更由鍵型、分支、鏈長與修飾共同決定。

## 詳解 7 脂肪與碳水化合物能量密度計算

取 1 g 葡萄糖，約 1/180 mol，完全氧化釋放約 2870 kJ/mol，得到約 15.9 kJ。取 1 g 棕櫚酸，摩爾質量約 256 g/mol，完全氧化約 9977 kJ/mol，每克約 39 kJ，實際混合脂肪約 37 kJ/g。比例約 37 除以 16，約 2.3 倍。原因有二：脂肪碳氧化態低、氫碳比高，氧化釋放更多能量；脂肪以無水油滴儲存，碳水化合物糖原結合大量水，實際組織層面差距更大。營養標籤約脂肪 9 kcal/g、碳水化合物 4 kcal/g，與計算一致。

## 詳解 8 DNA 複製高保真度的三層機制

第一層鹼基選擇：正確配對形狀與氫鍵使聚合酶插入錯誤鹼基機率約 10^-4 至 10^-5。第二層校對：3 prime 至 5 prime 外切酶切除錯配末端，再降約 100 倍。第三層錯配修復：識別新鏈並切除重合成，再降約 100 至 1000 倍。相乘得到約 10^-9 至 10^-10 每 bp 錯誤率。人類基因組 3.2×10^9 bp，若錯誤率 10^-9，每次複製仍期望數個錯誤，故細胞還需 DNA 損傷檢查點與凋亡清除嚴重異常細胞。

## 詳解 9 分子伴侶改變的是路徑而非最終平衡

分子伴侶如 Hsp70 與 GroEL/GroES 結合暴露疏水段，防止新生鏈在摺疊完成前聚集，並用 ATP 水解驅動結合釋放循環。它們通常不改寫天然態的熱力學最低點，而是降低錯誤路徑與聚集的動力學競爭，給正確摺疊更多機會。需要伴侶的蛋白常體積大、多結構域、疏水段多或在擁擠細胞質中共翻譯摺疊。伴侶功能下降與神經退行性疾病相關，治療可增強蛋白質穩態 proteostasis，但過度抑制伴侶也會傷正常細胞。

## 詳解 10 所有 Km 增加 10 倍的系統後果

在底物遠低於 Km 的區域，速率近似 Vmax/Km 乘 [S]，Km 增加 10 倍使速率約降為十分之一，除非底物累積約 10 倍補償。在底物遠高於 Km 的飽和區，速率近 Vmax，影響小。代謝網絡會重新分配通量：上游底物上升、下游產物下降、別構反饋改變、旁路被啟用，穩態濃度而非單一速率成為主要調整量。若關鍵酶本來就在 Km 附近運作，敏感度最高；若多步同時受影響，通量控制係數 flux control coefficient 決定哪一步真正限速，不能假設每步等比例崩潰。

## 本週總結與考試清單 Exam Checklist

- 能默寫並推導 Michaelis-Menten 方程，解釋 Km、Vmax、kcat 與 kcat/Km。
- 能由兩組速率數據同時解 Km 與 Vmax，並檢查數據一致性。
- 能判讀三類抑制對 Vmax、表觀 Km 與 Lineweaver-Burk 圖的影響。
- 能用殘基性質與位置預測突變後果，並舉鐮狀血紅蛋白為例。
- 能計算 DNA 長度、分子量、GC 含量與氫鍵數，並說明堆疊作用。
- 能比較澱粉、糖原與纖維素的鍵型和功能，計算脂肪與糖的能量密度。
- 能解釋兩親性自組裝、膜流動性因素與脂質體粒徑和載藥估算。
- 能用 ΔG 與 ATP 濃度比計算實際水解自由能，區分熱力學與動力學。
- 下週銜接：生物能量學 bioenergetics、電子傳遞鏈 electron transport chain 與氧化磷酸化 oxidative phosphorylation，將把本週的 ATP 與膜概念連成完整能量系統。

## 參考學者索引 Scholar Index

- Anfinsen 1973：蛋白質摺疊熱力學假說。
- Michaelis 1913 與 Menten 1913：酶動力學恆態框架。
- Watson 1953 與 Crick 1953：DNA 雙螺旋模型。
- Crick 1958：中央法則。
- Singer 1972 與 Nicolson 1972：流動鑲嵌模型。
- Krebs 1937：三羧酸循環。
- Pauling 1948：過渡態穩定與酶催化。
- Bryngelson 1987 與 Wolynes 1987：摺疊漏斗模型。
