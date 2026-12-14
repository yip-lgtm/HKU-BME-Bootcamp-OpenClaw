# Week 2 Self-Quiz — Biomolecules & Biochemistry（生物分子與生物化學自測）

**課程 Course**：BMED1207 / BMED2301 · Phase 1 Life Sciences · Week 2
**主題 Topic**：蛋白質結構 protein structure、酶動力學 enzyme kinetics、核酸 nucleic acids、碳水化合物 carbohydrates、脂質與細胞膜 lipids and membranes
**用途 Purpose**：先閉卷做 Part A 的 15 條選擇題與 Part B 的 3 條短答題，再用後半部的核心模型、深度問題與詳解檢查自己是「背得出」還是「推得出來」。生物醫學工程學生學生物分子，不是為了背名詞，而是為了日後設計生物感測器 biosensor、藥物載體 drug carrier、組織工程支架 scaffold 與診斷檢測 diagnostic assay 時，能預測分子在真實生理環境中的行為。

**Course**: BMED1207 / BMED2301 · Phase 1 Life Sciences · Week 2. **Topic**: protein structure, enzyme kinetics, nucleic acids, carbohydrates, lipids and membranes. **Purpose**: first complete the 15 multiple-choice questions in Part A and the 3 short-answer questions in Part B under closed-book conditions, then use the core models, deep questions and detailed solutions in the second half to check whether you can merely recite the material or can actually derive it. Biomedical engineering students learn biomolecules not to memorise terminology, but so that, when they later design a biosensor, a drug carrier, a tissue-engineering scaffold or a diagnostic assay, they can predict how molecules will behave in a real physiological environment.


> 使用方法：第一遍限時 30 分鐘完成 Part A + Part B，不要查書；第二遍對答案，把錯題對應到後面的 Deep Dive；第三遍只看「10 個深度問題」的題目，口頭講出推導，再對照詳解。若你只能說出定義、說不出數字與機制，就是還未真正理解。

> How to use this quiz: on the first pass, complete Part A + Part B within 30 minutes without consulting a book; on the second pass, check the answers and map each wrong question to the Deep Dive that follows; on the third pass, look only at the questions in “10 Deep Questions”, state the derivation aloud, and then compare it with the detailed solutions. If you can give only definitions but cannot give numbers and mechanisms, you do not yet truly understand the material.


---

## 中英對照術語表 Terminology

| 中文 | English | 一句話定義 |
|---|---|---|
| 氨基酸 | amino acid | 蛋白質的基本單位，含氨基、羧基與側鏈 R group |
| 肽鍵 | peptide bond | 連接兩個氨基酸的醯胺鍵 amide bond |
| 一級結構 | primary structure | 氨基酸的線性序列 |
| 二級結構 | secondary structure | α-螺旋、β-摺疊等局部摺疊 |
| 三級結構 | tertiary structure | 單條多肽鏈的整體三維摺疊 |
| 四級結構 | quaternary structure | 多個亞基 subunit 的組裝 |
| 疏水核心 | hydrophobic core | 蛋白質內部避水的非極性殘基聚集區 |
| 活性位點 | active site | 酶結合受質並催化反應的口袋 |
| 受質 | substrate | 被酶作用的反應物 |
| 米氏常數 | Michaelis constant, Km | 反應速率達 Vmax 一半時的受質濃度 |
| 最大速率 | maximum velocity, Vmax | 酶被受質飽和時的速率上限 |
| 周轉數 | turnover number, kcat | 每個酶分子每秒轉化的受質數 |
| 競爭性抑制 | competitive inhibition | 抑制劑與受質爭奪活性位點 |
| 非競爭性抑制 | non-competitive inhibition | 抑制劑結合活性位點以外的位置 |
| 變構調節 | allosteric regulation | 遠端位點結合引起構象與活性改變 |
| 協同結合 | cooperative binding | 一個位點結合使其他位點更易結合 |
| 還原糖 | reducing sugar | 有游離異頭碳、可被氧化的糖 |
| 糖苷鍵 | glycosidic bond | 連接糖單位的共價鍵 |
| 流體鑲嵌模型 | fluid mosaic model | 膜是可側向擴散的脂質與蛋白質鑲嵌體 |
| 兩親性 | amphipathic | 同一分子兼具親水與疏水部分 |
| 變性 | denaturation | 蛋白質失去三維結構與功能，序列不變 |
| 親水性指數 | hydropathy index | 殘基疏水程度的量化指標 |

---

## Part A — Multiple Choice（15 題選擇題）

**1. Which amino acid is classified as a helix breaker in protein secondary structure? 哪種氨基酸是螺旋破壞者？**
- A. Alanine 丙氨酸
- B. Leucine 亮氨酸
- C. Proline 脯氨酸
- D. Isoleucine 異亮氨酸
- **Answer 答案：C**｜**Explanation 解析**：Proline 脯氨酸的側鏈與主鏈氮形成環，限制骨幹二面角 dihedral angle，且其肽鍵氮上沒有氫，無法向 i−4 殘基的羰基提供氫鍵，因此強烈破壞 α-螺旋。Alanine 則是典型的螺旋形成者 helix former。

  **Answer: C** | **Explanation**: The side chain of proline forms a ring with the backbone nitrogen, restricting the backbone dihedral angle, and its peptide-bond nitrogen has no hydrogen, so it cannot donate a hydrogen bond to the carbonyl of the i−4 residue; it therefore strongly disrupts an α-helix. Alanine, by contrast, is a typical helix former.


**2. In Michaelis-Menten kinetics, what does a Km value represent? Km 代表甚麼？**
- A. The substrate concentration at maximum velocity 達最大速率時的受質濃度
- B. The substrate concentration at which v = Vmax/2 速率為一半最大速率時的受質濃度
- C. The turnover number of the enzyme 酶的周轉數
- D. The catalytic efficiency 催化效率
- **Answer 答案：B**｜**Explanation 解析**：Km 是米氏常數 Michaelis constant，定義為 v = Vmax/2 時的 [S]，且 Km = (k₋₁ + k₂)/k₁。注意 Km 不是單純的結合親和力，只有當 k₂ ≪ k₋₁ 時才近似解離常數 Kd。

  **Answer: B** | **Explanation**: Km is the Michaelis constant, defined as the [S] at which v = Vmax/2, and Km = (k₋₁ + k₂)/k₁. Note that Km is not simply binding affinity; it approximates the dissociation constant Kd only when k₂ ≪ k₋₁.


**3. Which type of inhibition results in unchanged Vmax but increased Km? 哪種抑制使 Vmax 不變、Km 上升？**
- A. Non-competitive inhibition 非競爭性抑制
- B. Competitive inhibition 競爭性抑制
- C. Uncompetitive inhibition 反競爭性抑制
- D. Mixed inhibition 混合型抑制
- **Answer 答案：B**｜**Explanation 解析**：競爭性抑制劑結合活性位點與受質競爭；提高 [S] 可把抑制劑「擠走」，故 Vmax 不變，但表觀 Km 上升，需要更多受質才達半速。

  **Answer: B** | **Explanation**: A competitive inhibitor binds the active site and competes with the substrate; raising [S] can “push the inhibitor out”, so Vmax is unchanged, but the apparent Km rises and more substrate is needed to reach half-maximal rate.


**4. DNA and RNA differ in that DNA contains: DNA 與 RNA 的分別在於 DNA 含有——**
- A. Uracil instead of thymine 以尿嘧啶代替胸腺嘧啶
- B. Deoxyribose instead of ribose 以脫氧核糖代替核糖
- C. A single phosphate group 只有一個磷酸基
- D. Only purine bases 只有嘌呤鹼基
- **Answer 答案：B**｜**Explanation 解析**：DNA 用脫氧核糖 deoxyribose，2′ 位沒有羥基 −OH；RNA 的核糖 ribose 有 2′−OH，該羥基可攻擊相鄰磷酸二酯鍵使 RNA 易水解。因此 DNA 化學上更穩定，適合長期儲存遺傳資訊。

  **Answer: B** | **Explanation**: DNA uses deoxyribose, which has no hydroxyl group −OH at the 2′ position; the ribose of RNA has a 2′−OH, and that hydroxyl can attack the adjacent phosphodiester bond, making RNA prone to hydrolysis. DNA is therefore chemically more stable and suited to long-term storage of genetic information.


**5. Which statement about the fluid mosaic model is correct? 關於流體鑲嵌模型，哪句正確？**
- A. Membrane proteins do not move laterally 膜蛋白不能側向移動
- B. Lipids are the only component of the membrane 膜只有脂質
- C. Membrane is a dynamic structure with lateral protein movement 膜是動態結構，蛋白可側向移動
- D. Carbohydrates are covalently attached to lipids only 糖只共價連在脂質上
- **Answer 答案：C**｜**Explanation 解析**：Singer 1972 與 Nicolson 1972 提出流體鑲嵌模型 fluid mosaic model：脂質雙層如流體，脂質與許多膜蛋白可側向擴散 lateral diffusion，蛋白如鑲嵌磚塊嵌在其中。

  **Answer: C** | **Explanation**: Singer (1972) and Nicolson (1972) proposed the fluid mosaic model: the lipid bilayer is like a fluid, lipids and many membrane proteins can undergo lateral diffusion, and proteins are embedded in it like mosaic tiles.


**6. The peptide bond is classified as: 肽鍵屬於——**
- A. An ester bond 酯鍵
- B. A disulfide bond 二硫鍵
- C. An amide bond 醯胺鍵
- D. A hydrogen bond 氫鍵
- **Answer 答案：C**｜**Explanation 解析**：肽鍵是前一氨基酸羧基與下一氨基酸氨基縮合形成的共價醯胺鍵 amide bond，脫去一分子水；它具部分雙鍵性質，近乎平面且不易旋轉。

  **Answer: C** | **Explanation**: A peptide bond is a covalent amide bond formed by condensation between the carboxyl group of the preceding amino acid and the amino group of the next amino acid, with loss of one molecule of water; it has partial double-bond character, is nearly planar, and does not rotate easily.


**7. Which pair are both reducing sugars? 哪一對兩者都是還原糖？**
- A. Sucrose and trehalose 蔗糖與海藻糖
- B. Maltose and lactose 麥芽糖與乳糖
- C. Sucrose and maltose 蔗糖與麥芽糖
- D. Trehalose and lactose 海藻糖與乳糖
- **Answer 答案：B**｜**Explanation 解析**：麥芽糖 maltose（α1→4）與乳糖 lactose（β1→4）各保留一個游離異頭碳 anomeric carbon，可開環成醛並被氧化，故為還原糖。蔗糖 sucrose 的 α1↔β2 連接同時鎖住兩個異頭碳，海藻糖 trehalose 的 α1↔α1 連接亦然，兩者均為非還原糖。（原題把乳糖列作干擾項有誤：乳糖本身也是還原糖，故本版改為「配對」問法。）

  **Answer: B** | **Explanation**: Maltose (α1→4) and lactose (β1→4) each retain one free anomeric carbon, which can open into an aldehyde and be oxidised, so they are reducing sugars. The α1↔β2 linkage of sucrose locks up both anomeric carbons at once, and the α1↔α1 linkage of trehalose does the same, so both are non-reducing sugars. (The original question was wrong to list lactose as a distractor: lactose itself is also a reducing sugar, so this version changes the question to a “pair” format.)


**8. In competitive inhibition, what happens to the Lineweaver-Burk plot? 競爭性抑制下雙倒數圖如何變？**
- A. Same y-intercept, different x-intercept y 截距相同，x 截距不同
- B. Same x-intercept, different y-intercept x 截距相同，y 截距不同
- C. Both intercepts change 兩截距都變
- D. Lines become parallel 直線變成平行
- **Answer 答案：A**｜**Explanation 解析**：競爭性抑制下 Vmax 不變，故 y 截距 1/Vmax 不變；表觀 Km 上升，x 截距 −1/Km 向右移、靠近原點。

  **Answer: A** | **Explanation**: Under competitive inhibition Vmax is unchanged, so the y-intercept 1/Vmax is unchanged; the apparent Km rises, and the x-intercept −1/Km shifts to the right, closer to the origin.


**9. The quaternary structure of a protein refers to: 蛋白質四級結構指——**
- A. The linear sequence of amino acids 氨基酸線性序列
- B. The 3D arrangement of a single polypeptide 單條多肽鏈的三維排列
- C. The assembly of multiple polypeptide subunits 多條多肽亞基的組裝
- D. The local folding patterns 局部摺疊模式
- **Answer 答案：C**｜**Explanation 解析**：四級結構 quaternary structure 描述多個亞基如何組裝成功能複合物，例如血紅蛋白 hemoglobin 的 2α2β 四聚體。

  **Answer: C** | **Explanation**: Quaternary structure describes how multiple subunits assemble into a functional complex, for example the 2α2β tetramer of hemoglobin.


**10. Cholesterol in animal cell membranes: 動物細胞膜中的膽固醇——**
- A. Increases membrane fluidity at low temperatures 低溫時增加流動性
- B. Decreases membrane fluidity at high temperatures 高溫時降低流動性
- C. Both A and B 以上皆是
- D. Makes membranes completely rigid 使膜完全僵硬
- **Answer 答案：C**｜**Explanation 解析**：膽固醇 cholesterol 是流動性緩衝劑 fluidity buffer：低溫時阻止脂肪酸鏈緊密堆積、維持流動；高溫時限制鏈的擺動、降低流動。動物膜膽固醇可達脂質摩爾數約 30–50%。

  **Answer: C** | **Explanation**: Cholesterol is a fluidity buffer: at low temperature it prevents fatty-acid chains from packing tightly and maintains fluidity; at high temperature it restricts chain movement and reduces fluidity. Cholesterol in animal membranes can reach about 30–50% of lipid moles.


**11. Which amino acid is positively charged at physiological pH 7.4? 生理 pH 下帶正電的是——**
- A. Aspartate 天冬氨酸
- B. Glutamate 谷氨酸
- C. Lysine 賴氨酸
- D. Serine 絲氨酸
- **Answer 答案：C**｜**Explanation 解析**：Lysine 賴氨酸側鏈 pKa 約 10.5，在 pH 7.4 幾乎完全質子化、帶 +1 電荷；Aspartate 與 Glutamate 側鏈 pKa 約 3.9–4.3，去質子化帶 −1；Serine 極性但不帶電。

  **Answer: C** | **Explanation**: The side chain of lysine has a pKa of about 10.5, so at pH 7.4 it is almost completely protonated and carries a +1 charge; the side chains of aspartate and glutamate have pKa values of about 3.9–4.3 and are deprotonated with a −1 charge; serine is polar but uncharged.


**12. The active site of an enzyme typically: 酶的活性位點通常——**
- A. Is composed of only one amino acid 只由一個氨基酸組成
- B. Is a rigid, unchanging structure 是僵硬不變的結構
- C. Occupies 10–20% of the protein volume 佔蛋白體積一至兩成
- D. Comprises residues distant in sequence but close in 3D 由序列上相距遠、三維上靠近的殘基組成
- **Answer 答案：D**｜**Explanation 解析**：活性位點 active site 的催化殘基常來自序列不同位置，靠摺疊在三維空間聚攏；它只佔蛋白一小部分，且常會因受質結合而改變構象（誘導契合 induced fit）。

  **Answer: D** | **Explanation**: The catalytic residues of an active site often come from different positions in the sequence and are brought together in three-dimensional space by folding; the active site occupies only a small part of the protein, and it often changes conformation when substrate binds (induced fit).


**13. Which of the following is NOT a function of carbohydrates? 以下哪項不是碳水化合物的功能？**
- A. Energy storage 儲存能量
- B. Structural support 結構支撐
- C. Genetic information storage 儲存遺傳資訊
- D. Cell recognition 細胞識別
- **Answer 答案：C**｜**Explanation 解析**：碳水化合物負責能量（糖原 glycogen、澱粉 starch）、結構（纖維素 cellulose、幾丁質 chitin）與識別（糖蛋白 glycoprotein 上的糖鏈）；遺傳資訊由核酸儲存。

  **Answer: C** | **Explanation**: Carbohydrates are responsible for energy (glycogen, starch), structure (cellulose, chitin) and recognition (the sugar chains on glycoproteins); genetic information is stored by nucleic acids.


**14. Hemoglobin vs. myoglobin: 血紅蛋白與肌紅蛋白的分別——**
- A. Hemoglobin has higher affinity for oxygen 血紅蛋白親和力更高
- B. Myoglobin has 4 subunits 肌紅蛋白有四個亞基
- C. Hemoglobin shows cooperative oxygen binding 血紅蛋白呈協同結合
- D. Both are monomers 兩者都是單體
- **Answer 答案：C**｜**Explanation 解析**：血紅蛋白是 2α2β 四聚體，氧結合曲線呈 S 形 sigmoid、具協同性；肌紅蛋白 myoglobin 是單亞基，曲線呈雙曲線 hyperbola，親和力更高，適合在肌肉儲氧。

  **Answer: C** | **Explanation**: Hemoglobin is a 2α2β tetramer whose oxygen-binding curve is sigmoid and cooperative; myoglobin is a single subunit whose curve is a hyperbola, with higher affinity, suited to storing oxygen in muscle.


**15. A protein with high GRAVY score is likely: GRAVY 分數高的蛋白很可能是——**
- A. A secreted protein 分泌蛋白
- B. An integral membrane protein 整合膜蛋白
- C. A cytoplasmic enzyme 細胞質酶
- D. A nuclear protein 核蛋白
- **Answer 答案：B**｜**Explanation 解析**：GRAVY（grand average of hydropathicity，總平均親水性）高代表整體疏水，典型於跨越脂質雙層的整合膜蛋白 integral membrane protein；Kyte 1982 與 Doolittle 1982 的親水性圖 hydropathy plot 正是用來預測跨膜片段。

  **Answer: B** | **Explanation**: A high GRAVY (grand average of hydropathicity) means the protein is hydrophobic overall, typical of an integral membrane protein that spans the lipid bilayer; the hydropathy plot of Kyte (1982) and Doolittle (1982) is used precisely to predict transmembrane segments.


---

## Part B — Short Answer（短答題，每題 10 分）

### Question 1（10 marks）
**Explain the difference between competitive and non-competitive inhibition. Include effects on Vmax, Km, and Lineweaver-Burk plots. 解釋競爭性與非競爭性抑制的分別，包括對 Vmax、Km 與雙倒數圖的影響。**

**Model Answer 模範答案**：

| Property 性質 | Competitive 競爭性 | Non-competitive 非競爭性 |
|---|---|---|
| Binding site 結合位點 | Active site 活性位點 | Allosteric site 變構位點（活性位點以外） |
| Vmax | Unchanged 不變 | Decreased 下降 |
| Km | Increased（表觀）上升 | Unchanged（純非競爭型）不變 |
| LB plot y-intercept | Unchanged 不變 | Increased 上升 |
| LB plot x-intercept | Changes 改變（右移） | Unchanged 不變 |
| Overcome by excess substrate 加受質可否克服 | Yes 可以 | No 不可以 |

**Mechanism 機制**：
- 競爭性：抑制劑結構似受質，爭奪活性位點；提高 [S] 可克服抑制。臨床例子：methotrexate 競爭二氫葉酸還原酶 dihydrofolate reductase。

  Competitive: the inhibitor resembles the substrate in structure and competes for the active site; raising [S] can overcome the inhibition. A clinical example is methotrexate competing for dihydrofolate reductase.

- 非競爭性：抑制劑結合酶或 ES 複合物上另一位點，引起構象改變、降低催化效率；加受質不能克服，因為問題不在「搶位」而在「酶被改壞」。

  Non-competitive: the inhibitor binds another site on the enzyme or the ES complex, causing a conformational change and lowering catalytic efficiency; adding substrate cannot overcome it, because the problem is not “competing for the site” but that “the enzyme has been altered and damaged”.


### Question 2（10 marks）
**Describe the four levels of protein structure and explain how mutations can affect each level. 描述蛋白質四級結構層次及突變如何影響每一層。**

**Model Answer 模範答案**：

1. **Primary 一級結構**：氨基酸線性序列。突變可為同義 silent（氨基酸不變）、錯義 missense（換一個氨基酸）或無義 nonsense（提早出現終止密碼子）。經典例子：鐮刀型紅血球貧血 sickle cell disease 只換一個殘基——β 鏈第 6 位 Glu→Val。

  1. **Primary structure**: the linear sequence of amino acids. A mutation may be silent (the amino acid is unchanged), missense (one amino acid is replaced) or nonsense (a stop codon appears early). A classic example is sickle cell disease, in which only one residue is changed — Glu→Val at position 6 of the β chain.

2. **Secondary 二級結構**：α-螺旋與 β-摺疊，由主鏈氫鍵穩定。把 Pro 插入螺旋中段或把 Gly 換成大側鏈殘基，都可破壞局部摺疊。

  2. **Secondary structure**: α-helices and β-sheets, stabilised by backbone hydrogen bonds. Inserting Pro into the middle of a helix, or replacing Gly with a residue with a large side chain, can disrupt local folding.

3. **Tertiary 三級結構**：單鏈整體三維摺疊。突變可破壞疏水核心、移除 Cys 使二硫鍵 disulfide bond 無法形成、或扭曲活性位點幾何。

  3. **Tertiary structure**: the overall three-dimensional folding of a single chain. A mutation can disrupt the hydrophobic core, remove a Cys so that a disulfide bond cannot form, or distort the geometry of the active site.

4. **Quaternary 四級結構**：多亞基組裝。突變可阻止亞基結合、造成錯誤配對，或如鐮刀型血紅蛋白般在去氧狀態異常聚合 polymerisation。

  4. **Quaternary structure**: the assembly of multiple subunits. A mutation can prevent subunits from binding, cause incorrect pairing, or, as with sickle hemoglobin, cause abnormal polymerisation in the deoxygenated state.


### Question 3（10 marks）
**A patient has elevated serum CK and LDH after chest pain. What does this suggest clinically? 病人胸痛後血清 CK 與 LDH 升高，臨床上提示甚麼？**

**Model Answer 模範答案**：
- CK（creatine kinase，肌酸激酶）與 LDH（lactate dehydrogenase，乳酸脫氫酶）都是細胞內酶 intracellular enzyme，細胞受損時漏入血液；「血中出現本應留在細胞內的酶」本身就是組織損傷的訊號。

  CK (creatine kinase) and LDH (lactate dehydrogenase) are both intracellular enzymes that leak into the blood when cells are damaged; “an enzyme that should stay inside the cell appearing in the blood” is itself a signal of tissue damage.

- CK-MB 同工酶 isoform 較具心肌特異性，升高提示心肌梗塞 myocardial infarction；CK-MB 約在發作後 12–24 小時達峰。

  The CK-MB isoform is relatively specific to cardiac muscle, and its elevation suggests myocardial infarction; CK-MB peaks about 12–24 hours after onset.

- LDH1 > LDH2 的「翻轉」模式亦支持心肌損傷，但 LDH 特異性低（溶血、肝病亦可升高）。

  A “flipped” pattern in which LDH1 > LDH2 also supports myocardial damage, but LDH has low specificity (haemolysis and liver disease can also raise it).

- 現代臨床最特異的是心肌肌鈣蛋白 cardiac troponin I/T，可在發作後數小時檢出並持續升高多日。

  The most specific marker in modern clinical practice is cardiac troponin I/T, which can be detected within a few hours after onset and remains elevated for many days.

- 必須結合心電圖 ECG 與臨床表現判斷，單一酶數值不能確診——這正是生物感測器設計要面對的特異性 specificity 與時間窗問題。

  Judgement must combine the ECG with the clinical presentation; a single enzyme value cannot establish the diagnosis — this is exactly the specificity and time-window problem that biosensor design must face.


---

## 5 個核心心智模型

### 模型 1：序列決定摺疊，摺疊決定功能（Anfinsen 1973）
- **學者與年份**：Anfinsen 1973（因核糖核酸酶 ribonuclease 的變性—復性實驗獲諾貝爾化學獎）。

  **Scholar and year**: Anfinsen (1973) (awarded the Nobel Prize in Chemistry for the denaturation–renaturation experiments on ribonuclease).

- **機制 mechanism**：在給定環境下，氨基酸序列蘊含摺疊所需的全部資訊；疏水殘基避水聚集形成核心，親水殘基朝外，氫鍵與二硫鍵鎖定構象。Anfinsen 把已變性的核糖核酸酶移除變性劑後，酶自發回復約 90% 以上活性，證明摺疊是熱力學自發過程。

  **Mechanism**: In a given environment, the amino-acid sequence contains all the information needed for folding; hydrophobic residues avoid water and aggregate to form the core, hydrophilic residues face outward, and hydrogen bonds and disulfide bonds lock the conformation in place. After Anfinsen removed the denaturant from denatured ribonuclease, the enzyme spontaneously recovered more than about 90% of its activity, proving that folding is a thermodynamically spontaneous process.

- **BME 應用**：設計重組蛋白藥物與生物感測器的固定化酶時，序列微調（換一個表面殘基）可改變穩定性數度熔點；反之，突變摺疊錯誤會導致澱粉樣蛋白聚集 amyloid aggregation，是阿茲海默症等疾病的分子基礎。

  **BME application**: When designing recombinant protein drugs and immobilised enzymes for biosensors, a small sequence adjustment (changing one surface residue) can change the melting point, a measure of stability, by several degrees; conversely, misfolding caused by mutation leads to amyloid aggregation, the molecular basis of diseases such as Alzheimer's disease.

- **具體數字**：典型球狀蛋白疏水核心約佔殘基 30–40%；一個埋藏的疏水殘基被換成帶電殘基，穩定性可下降 10–20 kJ/mol，足以使蛋白在 37 °C 變性。

  **Concrete numbers**: The hydrophobic core of a typical globular protein accounts for about 30–40% of its residues; replacing one buried hydrophobic residue with a charged residue can reduce stability by 10–20 kJ/mol, enough to denature the protein at 37 °C.


### 模型 2：酶是「降低活化能的口袋」，動力學用 Km 與 kcat 描述（Michaelis 1913；Menten 1913）
- **學者與年份**：Michaelis 1913 與 Menten 1913 建立米氏動力學；Lineweaver 1934 與 Burk 1934 提出雙倒數線性化。

  **Scholars and years**: Michaelis (1913) and Menten (1913) established Michaelis-Menten kinetics; Lineweaver (1934) and Burk (1934) proposed the double-reciprocal linearisation.

- **機制 mechanism**：酶結合受質形成 ES 複合物，穩定過渡態 transition state，降低活化能 activation energy，但不改變反應的 ΔG 與平衡位置。速率隨 [S] 上升而飽和，因為酶分子數目有限。

  **Mechanism**: The enzyme binds substrate to form an ES complex, stabilises the transition state and lowers the activation energy, but does not change the ΔG of the reaction or the position of equilibrium. The rate saturates as [S] rises because the number of enzyme molecules is limited.

- **BME 應用**：葡萄糖氧化酶 glucose oxidase 生物感測器、酶聯免疫吸附 ELISA 與人工器官的酶反應器，都要用 Km 判斷工作濃度區間：感測器應在 [S] ≈ Km 附近工作，訊號對濃度最敏感且未飽和。

  **BME application**: Glucose oxidase biosensors, enzyme-linked immunosorbent assay (ELISA) and enzyme reactors in artificial organs all use Km to judge the working concentration range: a sensor should work near [S] ≈ Km, where the signal is most sensitive to concentration and not yet saturated.

- **具體數字**：碳酸酐酶 carbonic anhydrase 的 kcat 約 10⁶ s⁻¹，kcat/Km 約 10⁸ M⁻¹s⁻¹，已接近擴散極限 diffusion limit（10⁸–10⁹ M⁻¹s⁻¹），被稱為「催化完美」catalytic perfection。

  **Concrete numbers**: Carbonic anhydrase has a kcat of about 10⁶ s⁻¹ and a kcat/Km of about 10⁸ M⁻¹s⁻¹, already close to the diffusion limit (10⁸–10⁹ M⁻¹s⁻¹), and is called “catalytic perfection”.


### 模型 3：構象會變，結合會互相影響——變構與協同（Monod 1965；Koshland 1958）
- **學者與年份**：Koshland 1958 提出誘導契合 induced fit；Monod 1965 等人提出變構模型 allosteric model（MWC 模型）。

  **Scholars and years**: Koshland (1958) proposed induced fit; Monod (1965) and co-workers proposed the allosteric model (the MWC model).

- **機制 mechanism**：蛋白不是剛體；遠端位點結合可切換整體構象（如血紅蛋白的 T 緊張態 ↔ R 鬆弛態），使其他位點親和力改變數百倍，產生 S 形結合曲線。

  **Mechanism**: A protein is not a rigid body; binding at a distant site can switch the overall conformation (for example, the T tense state ↔ R relaxed state of hemoglobin), changing the affinity of other sites by several hundred-fold and producing a sigmoid binding curve.

- **BME 應用**：設計氧載體人工血液、血氧儀 pulse oximeter 的校準、以及變構藥物 allosteric drug，都建基於「構象開關」；感測器亦可借變構蛋白做分子開關 molecular switch。

  **BME application**: Designing oxygen-carrier artificial blood, calibrating a pulse oximeter, and developing allosteric drugs are all based on the “conformational switch”; sensors can also use allosteric proteins as molecular switches.

- **具體數字**：血紅蛋白 Hill 係數 n ≈ 2.8（完全協同上限為 4），P50 約 26 torr；肌紅蛋白 n = 1，P50 約 2.8 torr——相差近十倍，正好配合「肺部裝氧、組織卸氧」。

  **Concrete numbers**: Hemoglobin has a Hill coefficient n ≈ 2.8 (the upper limit for complete cooperativity is 4) and a P50 of about 26 torr; myoglobin has n = 1 and a P50 of about 2.8 torr — a difference of nearly tenfold, exactly matching “loading oxygen in the lungs and unloading it in the tissues”.


### 模型 4：膜是二維流體，兩親性自組裝（Singer 1972；Nicolson 1972）
- **學者與年份**：Singer 1972 與 Nicolson 1972 提出流體鑲嵌模型。

  **Scholars and years**: Singer (1972) and Nicolson (1972) proposed the fluid mosaic model.

- **機制 mechanism**：磷脂 phospholipid 兩親性使之在水中自發形成雙層：親水頭朝外、疏水尾朝內，疏水效應 hydrophobic effect 驅動自組裝；蛋白鑲嵌其中並可側向擴散，膽固醇調節流動性。

  **Mechanism**: The amphipathic nature of phospholipids makes them spontaneously form a bilayer in water: hydrophilic heads face outward and hydrophobic tails face inward, with the hydrophobic effect driving self-assembly; proteins are embedded in the bilayer and can diffuse laterally, and cholesterol regulates fluidity.

- **BME 應用**：脂質體 liposome 藥物載體、脂質奈米粒 lipid nanoparticle（mRNA 疫苗載體）、人工細胞膜感測器，全是「借用自組裝」；載體粒徑常控制在 80–120 nm 以利循環與攝取。

  **BME application**: Liposome drug carriers, lipid nanoparticles (mRNA vaccine carriers) and artificial cell-membrane sensors all “borrow self-assembly”; carrier particle size is often controlled at 80–120 nm to favour circulation and uptake.

- **具體數字**：脂質側向擴散係數約 1 µm²/s，膜蛋白約 0.01–0.1 µm²/s；雙層厚度約 4 nm，疏水核心約 3 nm——跨膜螺旋需約 20 個疏水殘基（0.15 nm/殘基 × 20 = 3 nm）才夠長。

  **Concrete numbers**: The lateral diffusion coefficient of lipids is about 1 µm²/s and that of membrane proteins about 0.01–0.1 µm²/s; the bilayer is about 4 nm thick and its hydrophobic core about 3 nm — a transmembrane helix needs about 20 hydrophobic residues (0.15 nm/residue × 20 = 3 nm) to be long enough.


### 模型 5：資訊分子靠互補配對，化學穩定性決定分工（Watson 1953；Crick 1953；Chargaff 1950）
- **學者與年份**：Chargaff 1950 發現鹼基組成規律；Watson 1953 與 Crick 1953 提出 DNA 雙螺旋模型。

  **Scholars and years**: Chargaff (1950) discovered the regularities of base composition; Watson (1953) and Crick (1953) proposed the DNA double-helix model.

- **機制 mechanism**：A–T 之間 2 條氫鍵、G–C 之間 3 條氫鍵的互補配對 complementary base pairing 使複製與轉錄可「讀模板」；DNA 用脫氧核糖換取化學穩定作長期儲存，RNA 用核糖、單鏈可摺疊作短期訊息與催化。

  **Mechanism**: Complementary base pairing, with 2 hydrogen bonds between A–T and 3 hydrogen bonds between G–C, allows replication and transcription to “read a template”; DNA uses deoxyribose in exchange for chemical stability for long-term storage, while RNA uses ribose and a single strand that can fold, for short-term messages and catalysis.

- **BME 應用**：PCR、DNA 測序、CRISPR 引導 RNA、核酸感測器與 DNA 摺紙 DNA origami，全部依賴可預測的配對熱力學；引物 primer 設計要用 GC 含量估算熔解溫度 Tm。

  **BME application**: PCR, DNA sequencing, CRISPR guide RNA, nucleic-acid sensors and DNA origami all depend on predictable pairing thermodynamics; primer design uses GC content to estimate the melting temperature Tm.

- **具體數字**：人類基因組約 3.2 × 10⁹ 鹼基對；GC 含量每升 1%，DNA 熔解溫度約升 0.4 °C；一條 20-mer 引物 GC 佔一半，粗估 Tm 約 60 °C（Wallace 法則：2 °C × AT 數 + 4 °C × GC 數）。

  **Concrete numbers**: The human genome has about 3.2 × 10⁹ base pairs; for every 1% rise in GC content, the DNA melting temperature rises by about 0.4 °C; a 20-mer primer that is half GC has a rough estimated Tm of about 60 °C (the Wallace rule: 2 °C × number of AT + 4 °C × number of GC).


```mermaid
mindmap
  root((Biomolecules))
    Proteins
      Structure levels
      Enzyme kinetics
      Allostery
    Nucleic acids
      DNA storage
      RNA message
      Base pairing
    Carbohydrates
      Energy
      Recognition
    Lipids
      Membranes
      Self assembly
```

---

## 3 個根本分歧

### 分歧 1：酶結合受質是「鎖與鑰匙」還是「誘導契合／構象選擇」？
- **甲方最強論點（剛性互補）**：許多酶的活性位點在無受質時已近乎成形，結晶結構顯示結合前後變化小；特異性 specificity 主要來自形狀與電荷的預先互補，設計抑制劑時按靜態結構做分子對接 docking 往往已足夠。

  **Strongest argument for Side A (rigid complementarity)**: The active sites of many enzymes are already nearly formed in the absence of substrate, and crystal structures show little change before and after binding; specificity comes mainly from pre-existing complementarity of shape and charge, and designing inhibitors by molecular docking against a static structure is often sufficient.

- **乙方最強論點（動態構象）**：Koshland 1958 的誘導契合與後來的構象選擇 conformational selection 認為蛋白本來就在多種構象間波動，受質「選中」或「誘導」合適構象；己糖激酶 hexokinase 結合葡萄糖後兩個結構域明顯合攏，靜態模型解釋不了。

  **Strongest argument for Side B (dynamic conformation)**: The induced fit of Koshland (1958) and the later idea of conformational selection hold that a protein already fluctuates among multiple conformations, and the substrate “selects” or “induces” the suitable conformation; after hexokinase binds glucose its two domains clearly close together, which a static model cannot explain.

- **含意 implication**：藥物與感測器設計若只看一張靜態結構，會錯過隱藏口袋 cryptic pocket；現代做法是分子動力學模擬 molecular dynamics 採樣構象系綜 ensemble 再設計。

  **Implication**: If drug and sensor design look at only one static structure, they will miss cryptic pockets; the modern approach is to sample a conformational ensemble by molecular dynamics simulation and then design against it.


### 分歧 2：序列是否「完全」決定摺疊——Anfinsen 原則的邊界
- **甲方最強論點（序列決定論）**：Anfinsen 1973 的復性實驗與大量蛋白質工程經驗顯示，小型球狀蛋白在體外可自發摺疊到天然態；AlphaFold 能由序列高準確預測結構，亦支持「資訊在序列中」。

  **Strongest argument for Side A (sequence determinism)**: The renaturation experiments of Anfinsen (1973) and extensive protein-engineering experience show that small globular proteins can spontaneously fold to the native state in vitro; AlphaFold can predict structure from sequence with high accuracy, which also supports the idea that “the information is in the sequence”.

- **乙方最強論點（環境與輔助不可或缺）**：細胞內許多蛋白需要分子伴侶 chaperone、摺疊酶與共翻譯摺疊 co-translational folding；朊病毒 prion 同一序列可摺成兩種構象且具傳染性；內在無序蛋白 intrinsically disordered protein 根本沒有單一摺疊，功能恰來自無序。

  **Strongest argument for Side B (environment and assistance are indispensable)**: Many proteins in the cell need chaperones, folding enzymes and co-translational folding; a prion with the same sequence can fold into two conformations and be infectious; intrinsically disordered proteins have no single fold at all, and their function comes precisely from disorder.

- **含意 implication**：BME 做重組蛋白生產時，不能假設「表達出來就會自己摺好」；包涵體 inclusion body、聚集與錯誤摺疊是生物製藥的真實成本，製程要控制溫度、伴侶共表達與復性條件。

  **Implication**: In BME recombinant protein production, one cannot assume that “once expressed it will fold properly by itself”; inclusion bodies, aggregation and misfolding are real costs in biopharmaceuticals, and the process must control temperature, chaperone co-expression and renaturation conditions.


### 分歧 3：膜內分子是自由擴散，還是被「脂筏與圍欄」組織？
- **甲方最強論點（自由流體）**：Singer 1972 與 Nicolson 1972 的流體鑲嵌模型強調側向擴散；光漂白後螢光恢復 FRAP 實驗確實量到脂質與蛋白的快速移動，簡單模型預測力強。

  **Strongest argument for Side A (free fluid)**: The fluid mosaic model of Singer (1972) and Nicolson (1972) emphasises lateral diffusion; fluorescence recovery after photobleaching (FRAP) experiments do measure rapid movement of lipids and proteins, and the simple model has strong predictive power.

- **乙方最強論點（微區組織）**：脂筏 lipid raft 假說認為膽固醇與鞘脂形成有序微區，聚集受體與訊號蛋白；細胞骨架「圍欄與樁」picket-fence 模型認為肌動蛋白網絡把膜劃成約 40–300 nm 的隔間，擴散是跳躍式的。

  **Strongest argument for Side B (microdomain organisation)**: The lipid raft hypothesis holds that cholesterol and sphingolipids form ordered microdomains that cluster receptors and signalling proteins; the cytoskeletal “picket-fence” model holds that the actin network divides the membrane into compartments of about 40–300 nm, so diffusion is hop-like.

- **含意 implication**：設計靶向奈米粒或膜感測器時，受體是否聚集在微區會影響結合親和力 avidity 與內吞速率；只用「平均濃度」估算會低估局部效應。

  **Implication**: When designing targeted nanoparticles or membrane sensors, whether receptors are clustered in microdomains affects binding avidity and the rate of endocytosis; estimating from “average concentration” alone will underestimate local effects.


```mermaid
flowchart TD
  A[Protein sequence] --> B[Folding]
  B --> C{Stable fold}
  C -->|Yes| D[Function]
  C -->|No| E[Aggregation]
  E --> F[Disease or process loss]
  D --> G[Sensor or drug design]
```

---

## 10 個深度問題

1. 為甚麼 Km 小不等於「酶與受質親和力高」？寫出 Km 的微觀速率常數表達式並指出近似成立的條件。

  1. Why does a small Km not mean that “the enzyme has high affinity for the substrate”? Write the expression for Km in terms of microscopic rate constants and state the condition under which the approximation holds.

2. 一個競爭性抑制劑 Ki = 0.5 mM、濃度 1 mM，原 Km = 2 mM、Vmax = 100 µmol/min。當 [S] = 2 mM 時速率由多少跌到多少？加多少受質才能回復原速率？

  2. A competitive inhibitor has Ki = 0.5 mM and a concentration of 1 mM; the original Km = 2 mM and Vmax = 100 µmol/min. When [S] = 2 mM, from what value to what value does the rate fall? How much substrate must be added to restore the original rate?

3. 脯氨酸為甚麼破壞 α-螺旋，卻常見於 β-轉角與膠原蛋白？從氫鍵與二面角兩方面解釋。

  3. Why does proline disrupt an α-helix yet occur commonly in β-turns and collagen? Explain from the two aspects of hydrogen bonding and dihedral angles.

4. 血紅蛋白 P50 = 26 torr、Hill 係數 2.8；肌紅蛋白 P50 = 2.8 torr、n = 1。計算兩者在肺泡（100 torr）與組織（40 torr）的氧飽和度，並解釋分工。

  4. Hemoglobin has P50 = 26 torr and a Hill coefficient of 2.8; myoglobin has P50 = 2.8 torr and n = 1. Calculate the oxygen saturation of each in the alveoli (100 torr) and in the tissues (40 torr), and explain the division of labour.

5. 賴氨酸側鏈 pKa = 10.5，在 pH 7.4 有百分之幾帶正電？若微環境把 pKa 壓到 7.4，結果如何改變？對酶活性位點有何意義？

  5. The lysine side chain has pKa = 10.5; at pH 7.4, what percentage carries a positive charge? If the microenvironment pushes the pKa down to 7.4, how does the result change? What does this mean for an enzyme active site?

6. 為甚麼 RNA 比 DNA 易水解，卻更適合做短期訊息與催化分子？把 2′−OH 的化學與功能連起來。

  6. Why is RNA more prone to hydrolysis than DNA, yet better suited as a short-term message and catalytic molecule? Connect the chemistry of the 2′−OH with function.

7. 麥芽糖與乳糖是還原糖、蔗糖與海藻糖不是——用異頭碳是否游離解釋，並預測 Benedict 試驗結果。

  7. Maltose and lactose are reducing sugars, while sucrose and trehalose are not — explain using whether the anomeric carbon is free, and predict the Benedict's test results.

8. 一段 20 個殘基的疏水序列為甚麼剛好可跨膜？用螺旋上升高度與雙層厚度計算；若中間插入一個精氨酸會怎樣？

  8. Why is a hydrophobic sequence of 20 residues exactly able to span a membrane? Calculate using the helical rise and the bilayer thickness; what happens if an arginine is inserted in the middle?

9. CK-MB 與肌鈣蛋白同為心肌損傷標誌，為甚麼後者更特異、時間窗更長？從組織分布與分子大小／清除解釋，並談感測器設計取捨。

  9. CK-MB and troponin are both markers of myocardial damage; why is the latter more specific and why does it have a longer time window? Explain from tissue distribution and molecular size/clearance, and discuss the trade-offs in sensor design.

10. GRAVY 分數高是否必然是膜蛋白？舉出反例並說明親水性圖 hydropathy plot 要看「窗口平均」而非總平均的原因。

  10. Does a high GRAVY score necessarily mean a membrane protein? Give counterexamples and explain why a hydropathy plot must look at a “window average” rather than the overall average.


---

## Deep Dive 1 — 蛋白質結構層次與突變 Protein Structure and Mutation

蛋白質結構分四層：一級序列、二級局部摺疊、三級整體摺疊、四級亞基組裝。Pauling 1951 提出 α-螺旋與 β-摺疊的幾何：α-螺旋每圈 3.6 個殘基、螺距 pitch 0.54 nm，即每殘基上升 0.15 nm，氫鍵連接第 i 與 i+4 殘基；β-摺疊每殘基約 0.35 nm，鏈間氫鍵。理解這兩個數字，日後看結構圖、估算跨膜片段長度、設計肽段藥物都有依據。

Protein structure has four levels: primary sequence, secondary local folding, tertiary overall folding, and quaternary subunit assembly. Pauling (1951) proposed the geometry of the α-helix and the β-sheet: an α-helix has 3.6 residues per turn and a pitch of 0.54 nm, that is, a rise of 0.15 nm per residue, with hydrogen bonds connecting residue i to residue i+4; a β-sheet has about 0.35 nm per residue, with hydrogen bonds between strands. Understanding these two numbers gives a basis, later on, for reading structure diagrams, estimating the length of transmembrane segments, and designing peptide drugs.


突變的影響取決於位置多於「換了甚麼」：表面 Glu→Ala 可能無事，核心 Leu→帶電 Arg 卻可使蛋白整體去穩定。鐮刀型貧血是教科書級案例：β-珠蛋白第 6 位 Glu（親水、帶負電）→ Val（疏水），去氧血紅蛋白表面出現疏水斑塊，分子互相黏連聚合成纖維，紅血球變鐮刀形。單一原子級改變，經四級組裝放大成細胞與器官層面的病變——這是 BME 做基因診斷與基因治療時必須尊重的「放大鏈」。

The effect of a mutation depends more on position than on “what it was changed to”: a surface Glu→Ala may be harmless, whereas a core Leu→charged Arg can destabilise the whole protein. Sickle cell anaemia is the textbook case: Glu (hydrophilic, negatively charged) at position 6 of β-globin → Val (hydrophobic), so a hydrophobic patch appears on the surface of deoxygenated hemoglobin, the molecules stick to one another and polymerise into fibres, and red blood cells become sickle-shaped. A single atomic-level change is amplified through quaternary assembly into disease at the cellular and organ levels — this is the “amplification chain” that BME must respect in genetic diagnosis and gene therapy.


```mermaid
flowchart LR
  A[Primary sequence] --> B[Secondary helix sheet]
  B --> C[Tertiary fold]
  C --> D[Quaternary assembly]
  D --> E[Biological function]
  A --> F[Single mutation]
  F --> G[Altered assembly]
  G --> H[Disease phenotype]
```

**真實案例 real case**：囊性纖維化 cystic fibrosis 的 ΔF508 突變刪去 CFTR 通道一個苯丙氨酸，蛋白摺疊錯誤被細胞降解，氯離子通道到不了膜上；校正劑 corrector 藥物（如 lumacaftor）正是幫它摺疊「過關」，是摺疊藥理學 folding pharmacology 的成功例子。

**Real case**: The ΔF508 mutation in cystic fibrosis deletes one phenylalanine from the CFTR channel; the protein misfolds and is degraded by the cell, so the chloride channel never reaches the membrane; corrector drugs (such as lumacaftor) help it fold well enough to “pass the checkpoint”, a successful example of folding pharmacology.


## Deep Dive 2 — 米氏動力學與抑制 Michaelis-Menten Kinetics and Inhibition

米氏方程描述飽和動力學 saturation kinetics：

The Michaelis-Menten equation describes saturation kinetics:


$$v = \frac{V_{max}[S]}{K_m + [S]}$$

其中 v 是初始速率 initial rate，Vmax 是酶飽和時的最大速率，[S] 是受質濃度，Km 是 v = Vmax/2 時的 [S]。Michaelis 1913 與 Menten 1913 的推導假設 ES 複合物處於穩態 steady state。**數值例**：Vmax = 100 µmol/min、Km = 2 mM；[S] = 2 mM 時 v = 50 µmol/min；[S] = 10 mM 時 v = 100 × 10/12 ≈ 83.3 µmol/min；[S] 增至 20 mM，v ≈ 90.9——邊際收益遞減，這就是飽和。

Here v is the initial rate, Vmax is the maximum rate when the enzyme is saturated, [S] is the substrate concentration, and Km is the [S] at which v = Vmax/2. The derivation by Michaelis (1913) and Menten (1913) assumes that the ES complex is in a steady state. **Numerical example**: Vmax = 100 µmol/min and Km = 2 mM; at [S] = 2 mM, v = 50 µmol/min; at [S] = 10 mM, v = 100 × 10/12 ≈ 83.3 µmol/min; when [S] rises to 20 mM, v ≈ 90.9 — diminishing marginal returns, which is saturation.


競爭性抑制使表觀 Km 放大：

Competitive inhibition enlarges the apparent Km:


$$K_m^{app} = K_m\left(1 + \frac{[I]}{K_i}\right), \qquad v = \frac{V_{max}[S]}{K_m^{app} + [S]}$$

其中 [I] 是抑制劑濃度、Ki 是抑制常數（越小結合越緊）。雙倒數形式 Lineweaver-Burk equation 由 Lineweaver 1934 與 Burk 1934 提出：

Here [I] is the inhibitor concentration and Ki is the inhibition constant (the smaller it is, the tighter the binding). The double-reciprocal form, the Lineweaver-Burk equation, was proposed by Lineweaver (1934) and Burk (1934):


$$\frac{1}{v} = \frac{K_m}{V_{max}}\cdot\frac{1}{[S]} + \frac{1}{V_{max}}$$

斜率 Km/Vmax、y 截距 1/Vmax、x 截距 −1/Km。現代分析多用非線性回歸直接擬合米氏方程，因為雙倒數會放大低 [S] 數據的誤差；但考試與快速判讀抑制類型時，雙倒數圖仍最直觀。

The slope is Km/Vmax, the y-intercept is 1/Vmax, and the x-intercept is −1/Km. Modern analysis mostly uses non-linear regression to fit the Michaelis-Menten equation directly, because the double reciprocal amplifies the error in low-[S] data; but for examinations and for quickly judging the type of inhibition, the double-reciprocal plot is still the most intuitive.


```mermaid
sequenceDiagram
  participant S as Substrate
  participant E as Enzyme
  participant I as Inhibitor
  S->>E: binds active site
  E->>E: forms ES complex
  E-->>S: releases product
  I->>E: competes for active site
  Note over E,I: excess substrate overcomes
```

**真實案例 real case**：HIV 蛋白酶抑制劑、他汀類 statin（競爭 HMG-CoA 還原酶）都是按競爭性抑制設計；劑量設計要考慮體內受質濃度，否則體外 Ki 再低也可能被高 [S] 沖淡。

**Real case**: HIV protease inhibitors and statins (which compete for HMG-CoA reductase) are both designed as competitive inhibitors; dose design must consider the substrate concentration in the body, otherwise even a very low in-vitro Ki may be diluted out by a high [S].


## Deep Dive 3 — 氧結合、協同性與 Hill 方程 Oxygen Binding and Cooperativity

Hill 1910 用經驗方程描述協同結合：

Hill (1910) used an empirical equation to describe cooperative binding:


$$Y = \frac{pO_2^{\,n}}{P_{50}^{\,n} + pO_2^{\,n}}$$

其中 Y 是氧飽和分率 fractional saturation，pO₂ 是氧分壓，P50 是半飽和氧分壓，n 是 Hill 係數（n = 1 無協同，n > 1 正協同）。血紅蛋白 n ≈ 2.8、P50 ≈ 26 torr；肌紅蛋白 n = 1、P50 ≈ 2.8 torr。

Here Y is the fractional saturation with oxygen, pO₂ is the partial pressure of oxygen, P50 is the oxygen partial pressure at half saturation, and n is the Hill coefficient (n = 1 means no cooperativity, n > 1 means positive cooperativity). Hemoglobin has n ≈ 2.8 and P50 ≈ 26 torr; myoglobin has n = 1 and P50 ≈ 2.8 torr.


**數值例**：血紅蛋白在肺泡 pO₂ = 100 torr：(100/26)^2.8 ≈ 43.4，Y ≈ 43.4/44.4 ≈ 97.7%。在組織 pO₂ = 40 torr：(40/26)^2.8 ≈ 3.34，Y ≈ 3.34/4.34 ≈ 77.0%。即每通過組織釋放約 21 個百分點的氧。肌紅蛋白在 40 torr：Y = 40/(2.8+40) ≈ 93.5%，幾乎不放氧；要到 pO₂ 跌至約 5 torr（劇烈運動肌肉）才明顯釋放——正好做儲氧與緩衝。

**Numerical example**: For hemoglobin in the alveoli at pO₂ = 100 torr: (100/26)^2.8 ≈ 43.4, so Y ≈ 43.4/44.4 ≈ 97.7%. In the tissues at pO₂ = 40 torr: (40/26)^2.8 ≈ 3.34, so Y ≈ 3.34/4.34 ≈ 77.0%. That is, about 21 percentage points of oxygen are released on each pass through the tissues. For myoglobin at 40 torr: Y = 40/(2.8+40) ≈ 93.5%, so it releases almost no oxygen; only when pO₂ falls to about 5 torr (muscle during vigorous exercise) does it release oxygen appreciably — exactly right for oxygen storage and buffering.


```mermaid
stateDiagram-v2
  [*] --> T_state
  T_state --> R_state: oxygen binds
  R_state --> T_state: oxygen released
  T_state --> T_state: low affinity
  R_state --> R_state: high affinity
```

**真實案例 real case**：高原適應與胎兒血紅蛋白 HbF（對 2,3-BPG 結合較弱、親和力較高）都靠微調 P50 改變卸氧；人工氧載體若 P50 設計不當，不是裝不滿就是卸不出。

**Real case**: Altitude adaptation and fetal hemoglobin HbF (which binds 2,3-BPG more weakly and has higher affinity) both change oxygen unloading by fine-tuning P50; if the P50 of an artificial oxygen carrier is badly designed, it either cannot load fully or cannot unload.


## Deep Dive 4 — 酸鹼、pKa 與電荷 Acid-Base, pKa and Charge

Henderson-Hasselbalch 方程連接 pH、pKa 與質子化比例：

The Henderson-Hasselbalch equation connects pH, pKa and the proportion protonated:


$$pH = pK_a + \log_{10}\frac{[A^-]}{[HA]}$$

其中 HA 是質子化形式、A⁻ 是去質子化形式。**數值例**：賴氨酸側鏈 pKa = 10.5，pH 7.4 時 [A⁻]/[HA] = 10^(7.4−10.5) = 10^−3.1 ≈ 0.00079，即約 99.92% 質子化帶正電。天冬氨酸側鏈 pKa ≈ 3.9，pH 7.4 時比值約 10^3.5 ≈ 3162，幾乎全帶負電。蛋白的淨電荷與等電點 isoelectric point 就這樣由各殘基 pKa 疊加決定，影響電泳、層析與藥物配方。

Here HA is the protonated form and A⁻ is the deprotonated form. **Numerical example**: The lysine side chain has pKa = 10.5, so at pH 7.4, [A⁻]/[HA] = 10^(7.4−10.5) = 10^−3.1 ≈ 0.00079, that is, about 99.92% is protonated and positively charged. The aspartate side chain has pKa ≈ 3.9, so at pH 7.4 the ratio is about 10^3.5 ≈ 3162, and almost all of it is negatively charged. The net charge and isoelectric point of a protein are determined in this way by adding up the pKa values of its residues, affecting electrophoresis, chromatography and drug formulation.


微環境可大幅移動 pKa：埋在疏水核心或鄰近同電荷殘基的 Lys，pKa 可由 10.5 降至接近 7，使它在生理 pH 失去電荷——酶活性位點常利用這種「pKa 調諧」讓殘基在 pH 7.4 既能捐又能受質子，做酸鹼催化 acid-base catalysis。

The microenvironment can shift a pKa greatly: for a Lys buried in a hydrophobic core or next to a residue of the same charge, the pKa can fall from 10.5 to close to 7, making it lose its charge at physiological pH — enzyme active sites often use this “pKa tuning” to let a residue both donate and accept a proton at pH 7.4, performing acid-base catalysis.


```mermaid
classDiagram
  class Biomolecule
  class Protein
  class NucleicAcid
  class Carbohydrate
  class Lipid
  Biomolecule <|-- Protein
  Biomolecule <|-- NucleicAcid
  Biomolecule <|-- Carbohydrate
  Biomolecule <|-- Lipid
  Protein : amino acid chain
  NucleicAcid : nucleotide chain
  Carbohydrate : sugar units
  Lipid : amphipathic
```

**真實案例 real case**：胰島素 insulin 配方利用等電點沉澱與鋅結晶控制釋放速率；pH 差 0.5 單位，溶解度與起效時間可差數倍，是製藥工程的日常功課。

**Real case**: Insulin formulations use isoelectric precipitation and zinc crystallisation to control the release rate; a pH difference of 0.5 units can change solubility and onset time several-fold, which is everyday work in pharmaceutical engineering.


## Deep Dive 5 — 膜、脂質與自組裝 Membranes, Lipids and Self-Assembly

磷脂兩親性驅動雙層自組裝；膽固醇以剛性環插入脂肪酸鏈之間，低溫防緊密堆積、高溫限擺動，是流動性緩衝劑。膜蛋白跨膜段多為疏水 α-螺旋：每殘基上升 0.15 nm，跨越約 3 nm 疏水核心需約 20 個殘基。Kyte 1982 與 Doolittle 1982 的親水性圖以滑動窗口（常用 19 個殘基）平均親水性指數，正峰提示跨膜段。

The amphipathic nature of phospholipids drives bilayer self-assembly; cholesterol inserts its rigid ring between fatty-acid chains, preventing tight packing at low temperature and restricting movement at high temperature, acting as a fluidity buffer. The transmembrane segments of membrane proteins are mostly hydrophobic α-helices: with a rise of 0.15 nm per residue, spanning a hydrophobic core of about 3 nm requires about 20 residues. The hydropathy plot of Kyte (1982) and Doolittle (1982) averages the hydropathy index over a sliding window (commonly 19 residues), and a positive peak suggests a transmembrane segment.


疏水效應的能量尺度可用下式感受：

The energy scale of the hydrophobic effect can be felt from the following equation:


$$\Delta G = -RT\ln K$$

其中 ΔG 是自由能變化、R = 8.314 J/(mol·K)、T 是絕對溫度、K 是平衡常數。37 °C（310 K）時 RT ≈ 2.58 kJ/mol；K 每差 10 倍，ΔG 差約 5.9 kJ/mol。把一個疏水側鏈由水埋入膜核心約釋放數 kJ/mol，20 個殘基累積成強大的錨定——這也是去垢劑 detergent 能溶膜的原因：它提供替代的疏水環境。

Here ΔG is the free-energy change, R = 8.314 J/(mol·K), T is the absolute temperature, and K is the equilibrium constant. At 37 °C (310 K), RT ≈ 2.58 kJ/mol; for every tenfold difference in K, ΔG differs by about 5.9 kJ/mol. Burying one hydrophobic side chain from water into the membrane core releases several kJ/mol, and 20 residues accumulate into powerful anchoring — this is also why a detergent can dissolve a membrane: it provides an alternative hydrophobic environment.


```mermaid
graph TD
  A[Phospholipid] --> B[Hydrophilic head]
  A --> C[Hydrophobic tails]
  B --> D[Faces water]
  C --> E[Forms bilayer core]
  E --> F[Membrane protein spans]
  F --> G[Channel or receptor]
```

**真實案例 real case**：mRNA 疫苗的脂質奈米粒用可電離脂質 ionizable lipid：生理 pH 近中性減少毒性，進入內體 endosome 後酸性環境使其帶正電、破膜釋放 mRNA——把 Deep Dive 4 的 pKa 原理與本節的自組裝合而為一。

**Real case**: The lipid nanoparticles of mRNA vaccines use an ionizable lipid: it is nearly neutral at physiological pH, reducing toxicity, and after entering the endosome the acidic environment makes it positively charged, disrupting the membrane and releasing the mRNA — combining the pKa principle of Deep Dive 4 with the self-assembly of this section into one.


---

## 詳解 1 — Km 不是親和力
Km = (k₋₁ + k₂)/k₁，其中 k₁ 是 ES 形成速率常數、k₋₁ 是 ES 解離回 E + S、k₂ 是 ES 轉成產物的速率。解離常數 Kd = k₋₁/k₁。只有當 k₂ ≪ k₋₁（ES 多半解離、少數變產物）時 Km ≈ Kd，Km 小才代表結合緊。若 k₂ 很大，Km 可遠大於 Kd：酶其實抓得很緊，只是抓到就迅速催化。判斷催化能力要用 kcat/Km（kcat = k₂，簡單模型下），它量度酶在低 [S] 時把游離 E + S 變成產物的整體效率，上限受擴散限制約 10⁸–10⁹ M⁻¹s⁻¹。背「Km 小 = 親和力高」而不寫條件，是考試與設計都會中伏的簡化。

Km = (k₋₁ + k₂)/k₁, where k₁ is the rate constant for ES formation, k₋₁ is for ES dissociating back to E + S, and k₂ is for ES converting to product. The dissociation constant is Kd = k₋₁/k₁. Only when k₂ ≪ k₋₁ (ES mostly dissociates and only a minority becomes product) is Km ≈ Kd, so that a small Km means tight binding. If k₂ is large, Km can be far larger than Kd: the enzyme actually grips very tightly, it is just that once it grips, it catalyses rapidly. Catalytic ability should be judged by kcat/Km (kcat = k₂ in the simple model), which measures the overall efficiency with which the enzyme converts free E + S into product at low [S], with an upper limit set by diffusion of about 10⁸–10⁹ M⁻¹s⁻¹. Memorising “small Km = high affinity” without writing down the condition is a simplification that traps people in both examinations and design.


## 詳解 2 — 競爭性抑制的數字
Km^app = Km(1 + [I]/Ki) = 2 × (1 + 1/0.5) = 2 × 3 = 6 mM。無抑制、[S] = 2 mM：v = 100 × 2/(2+2) = 50 µmol/min。有抑制：v = 100 × 2/(6+2) = 25 µmol/min，跌一半。要回復 50 µmol/min，需 v = Vmax/2，即 [S] = Km^app = 6 mM——受質要加到原來的 3 倍。這量化了「競爭性抑制可被受質克服」：不是口號，而是 [S] 要按 (1 + [I]/Ki) 倍放大。藥物設計上，若體內受質濃度本來就高，競爭性抑制劑需要更高劑量或更低 Ki。

Km^app = Km(1 + [I]/Ki) = 2 × (1 + 1/0.5) = 2 × 3 = 6 mM. Without inhibition, at [S] = 2 mM: v = 100 × 2/(2+2) = 50 µmol/min. With inhibition: v = 100 × 2/(6+2) = 25 µmol/min, a fall of half. To restore 50 µmol/min requires v = Vmax/2, that is, [S] = Km^app = 6 mM — the substrate must be raised to 3 times the original amount. This quantifies “competitive inhibition can be overcome by substrate”: it is not a slogan, but a requirement that [S] be scaled up by a factor of (1 + [I]/Ki). In drug design, if the substrate concentration in the body is already high, a competitive inhibitor needs a higher dose or a lower Ki.


## 詳解 3 — 脯氨酸的雙面性
α-螺旋靠 i → i+4 主鏈氫鍵穩定，每個肽鍵氮要有氫做捐贈者。Proline 脯氨酸的氮被側鏈環佔據、沒有氫，氫鍵斷一格；且環把 φ 角鎖在約 −65°，骨幹被迫彎折，故是螺旋破壞者。但 β-轉角 β-turn 本來就要急彎，Pro 的預設彎角正合用；膠原蛋白 collagen 是三股螺旋，每三個殘基一個 Gly、富含 Pro 與羥脯氨酸 hydroxyproline，Pro 的剛性反而穩定其獨特構象。結論：沒有絕對的「壞殘基」，只有「放錯位置的殘基」——蛋白質工程的選位思維。

An α-helix is stabilised by i → i+4 backbone hydrogen bonds, and every peptide-bond nitrogen must have a hydrogen to act as donor. The nitrogen of proline is occupied by the side-chain ring and has no hydrogen, so one hydrogen bond is missing; the ring also locks the φ angle at about −65°, forcing the backbone to bend, which is why proline is a helix breaker. But a β-turn needs a sharp bend anyway, and proline's preset bend angle suits it exactly; collagen is a triple helix with one Gly every three residues and is rich in Pro and hydroxyproline, so proline's rigidity instead stabilises its unique conformation. Conclusion: there is no absolutely “bad residue”, only a “residue in the wrong position” — the site-selection thinking of protein engineering.


## 詳解 4 — 血紅蛋白與肌紅蛋白分工計算
用 Hill 方程 Y = pO₂ⁿ/(P50ⁿ + pO₂ⁿ)。血紅蛋白（n = 2.8、P50 = 26 torr）：100 torr 時 Y ≈ 97.7%，40 torr 時 Y ≈ 77.0%，卸氧約 20.7 個百分點；若組織 pO₂ 跌到 20 torr，(20/26)^2.8 ≈ 0.48，Y ≈ 32.4%，卸氧更徹底——S 形曲線的陡段正落在生理組織氧壓區。肌紅蛋白（n = 1、P50 = 2.8 torr）：40 torr 時 Y ≈ 93.5%，10 torr 時 Y = 10/12.8 ≈ 78.1%，5 torr 時約 64.1%。它在血液供氧充足時幾乎不放，缺氧時才釋放，是儲氧緩衝而非運輸者。兩者 P50 差近十倍、n 差 2.8 倍，合力完成「裝滿、卸夠、留底」。

Use the Hill equation Y = pO₂ⁿ/(P50ⁿ + pO₂ⁿ). For hemoglobin (n = 2.8, P50 = 26 torr): at 100 torr Y ≈ 97.7%, at 40 torr Y ≈ 77.0%, so oxygen unloading is about 20.7 percentage points; if tissue pO₂ falls to 20 torr, (20/26)^2.8 ≈ 0.48 and Y ≈ 32.4%, so unloading is more complete — the steep part of the sigmoid curve falls exactly in the physiological tissue oxygen-pressure range. For myoglobin (n = 1, P50 = 2.8 torr): at 40 torr Y ≈ 93.5%, at 10 torr Y = 10/12.8 ≈ 78.1%, and at 5 torr about 64.1%. It releases almost nothing when blood oxygen supply is ample and releases only during oxygen shortage, making it an oxygen-storage buffer rather than a transporter. The two differ in P50 by nearly tenfold and in n by 2.8-fold, and together they achieve “load fully, unload enough, and keep a reserve”.


## 詳解 5 — 賴氨酸電荷與 pKa 調諧
pH = pKa + log([A⁻]/[HA])。Lys pKa 10.5、pH 7.4：[A⁻]/[HA] = 10^−3.1 ≈ 0.00079，質子化分率 = 1/(1+0.00079) ≈ 99.92%，帶 +1。若微環境把 pKa 壓到 7.4，則 [A⁻] = [HA]，一半帶電、一半中性，該殘基在生理 pH 既可捐質子亦可受質子。酶活性位點常把催化殘基 pKa 調到接近工作 pH（如溶菌酶 lysozyme 的 Glu35 與 Asp52），使酸鹼催化效率最高；pH—活性曲線呈鐘形，正是兩個 pKa 一左一右夾出最適 pH 的結果。

pH = pKa + log([A⁻]/[HA]). For Lys with pKa 10.5 at pH 7.4: [A⁻]/[HA] = 10^−3.1 ≈ 0.00079, and the protonated fraction = 1/(1+0.00079) ≈ 99.92%, carrying +1. If the microenvironment pushes the pKa down to 7.4, then [A⁻] = [HA], half is charged and half is neutral, and at physiological pH the residue can both donate and accept a proton. Enzyme active sites often tune the pKa of catalytic residues close to the working pH (such as Glu35 and Asp52 of lysozyme), making acid-base catalysis most efficient; the bell-shaped pH–activity curve is exactly the result of two pKa values, one on the left and one on the right, bracketing the optimum pH.


## 詳解 6 — 2′−OH 的化學與分工
RNA 核糖 2′−OH 可在鹼性或酶催化下親核攻擊相鄰磷酸二酯鍵，形成 2′,3′-環狀磷酸並切斷鏈；DNA 缺此羥基，同類水解慢約十萬倍以上量級，故 DNA 適合做跨世代的長期檔案。代價是 DNA 雙鏈、構象受限；RNA 單鏈可摺疊成髮夾 hairpin、假結 pseudoknot 等結構，2′−OH 又提供額外氫鍵與催化基團，於是 RNA 能做訊息（mRNA）、轉接（tRNA）、催化（核酶 ribozyme、核糖體本身的肽基轉移酶活性）。化學穩定性與功能多樣性的取捨，決定了「DNA 存、RNA 做」的分工；mRNA 疫苗用修飾核苷（如假尿苷 pseudouridine）正是人工補回穩定性。

The 2′−OH of RNA ribose can, under alkaline or enzyme-catalysed conditions, nucleophilically attack the adjacent phosphodiester bond, forming a 2′,3′-cyclic phosphate and cutting the chain; DNA lacks this hydroxyl, so the same kind of hydrolysis is slower by a factor of more than about a hundred thousand, which is why DNA is suited to be a long-term archive across generations. The cost is that DNA is double-stranded with a constrained conformation; RNA is single-stranded and can fold into structures such as hairpins and pseudoknots, and its 2′−OH provides extra hydrogen bonds and catalytic groups, so RNA can serve as message (mRNA), adaptor (tRNA) and catalyst (ribozymes, and the peptidyl transferase activity of the ribosome itself). The trade-off between chemical stability and functional diversity determines the division of labour in which “DNA stores, RNA does”; mRNA vaccines use modified nucleosides (such as pseudouridine) precisely to artificially restore stability.


## 詳解 7 — 還原糖與異頭碳
糖的異頭碳 anomeric carbon（醛糖的 C1）若游離，環狀半縮醛 hemiacetal 可開環成醛，醛被氧化、同時還原 Cu²⁺，Benedict 試驗呈磚紅色沉澱。麥芽糖 α1→4 連接只用了一個葡萄糖的異頭碳，另一個游離；乳糖 β1→4 同理，故兩者皆還原糖。蔗糖 α1↔β2 把葡萄糖 C1 與果糖 C2 兩個異頭碳互相鎖住；海藻糖 α1↔α1 亦然，無游離異頭碳，非還原糖，Benedict 陰性（除非先水解）。臨床上尿糖試紙與血糖檢測的酶法，本質都是在量這種「可被氧化的糖」。

If the anomeric carbon of a sugar (C1 of an aldose) is free, the cyclic hemiacetal can open into an aldehyde; the aldehyde is oxidised and at the same time reduces Cu²⁺, so Benedict's test gives a brick-red precipitate. The α1→4 linkage of maltose uses the anomeric carbon of only one glucose, leaving the other free; the β1→4 linkage of lactose is the same, so both are reducing sugars. The α1↔β2 linkage of sucrose locks glucose C1 and fructose C2, the two anomeric carbons, to each other; the α1↔α1 linkage of trehalose does the same, so there is no free anomeric carbon, they are non-reducing sugars, and Benedict's test is negative (unless they are first hydrolysed). In clinical practice, urine glucose test strips and enzymatic blood-glucose tests are essentially measuring this kind of “oxidisable sugar”.


## 詳解 8 — 跨膜螺旋長度計算
α-螺旋每殘基上升 0.54/3.6 = 0.15 nm。雙層疏水核心厚約 3 nm，需 3/0.15 = 20 個殘基的疏水螺旋剛好跨越——與親水性圖窗口常用 19 個殘基吻合。若中段插入精氨酸 Arg（帶正電、極親水），把它埋入疏水核心的能量代價可達數十 kJ/mol，蛋白可能無法插入、改變拓撲 topology，或靠「浮沉」使 Arg 側鏈 snorkeling 伸向界面磷酸頭部。膜蛋白工程與訊號肽 signal peptide 設計，算的就是這筆疏水帳。

An α-helix rises by 0.54/3.6 = 0.15 nm per residue. The hydrophobic core of the bilayer is about 3 nm thick, requiring a hydrophobic helix of 3/0.15 = 20 residues to span it exactly — consistent with the window of about 19 residues commonly used in hydropathy plots. If an arginine Arg (positively charged, very hydrophilic) is inserted in the middle, the energy cost of burying it in the hydrophobic core can reach tens of kJ/mol; the protein may fail to insert, change its topology, or rely on “floating and sinking” so that the Arg side chain snorkels toward the interfacial phosphate head groups. Membrane-protein engineering and signal peptide design are calculations of exactly this hydrophobic account.


## 詳解 9 — CK-MB 與肌鈣蛋白的取捨
CK-MB 富集於心肌，但骨骼肌亦含少量 CK-MB，劇烈運動、肌肉損傷可致假陽性；其分子較小、清除較快，約 12–24 小時達峰、2–3 日回落，適合判斷「再梗塞」但窗口短。心肌肌鈣蛋白 cTnI/cTnT 的氨基酸序列與骨骼肌型明顯不同，抗體可高度特異識別；它多以複合物形式綁在肌原纖維上，壞死後持續釋放，升高可維持 7–14 日，敏感度與特異性俱佳。感測器設計取捨：標誌物選得越特異，抗體開發越難；窗口越長，越難分辨新舊事件——高敏感肌鈣蛋白 hs-cTn 把檢測限壓到 ng/L 量級，用 0/1 小時變化量 delta 兼顧兩者。

CK-MB is enriched in cardiac muscle, but skeletal muscle also contains a small amount of CK-MB, so vigorous exercise and muscle damage can cause false positives; its molecule is smaller and is cleared faster, peaking at about 12–24 hours and falling back in 2–3 days, which suits judging “re-infarction” but gives a short window. The amino-acid sequences of cardiac troponin cTnI/cTnT differ markedly from the skeletal-muscle forms, so antibodies can recognise them with high specificity; troponin is mostly bound in complexes on the myofibrils and is released continuously after necrosis, so its elevation can last 7–14 days, with both sensitivity and specificity excellent. The trade-off in sensor design is this: the more specific the marker chosen, the harder antibody development becomes; the longer the window, the harder it is to distinguish new from old events — high-sensitivity cardiac troponin hs-cTn pushes the detection limit down to the ng/L range and uses the 0/1-hour change, the delta, to achieve both.


## 詳解 10 — GRAVY 的反例與窗口平均
GRAVY 是全序列親水性的總平均；一個大型可溶蛋白只要含一段疏水核心，總平均可被稀釋；反之，某些分泌蛋白的訊號肽疏水、或脂質結合蛋白表面有疏水口袋，GRAVY 偏高卻不是膜蛋白。跨膜預測要看局部：以約 19 個殘基滑動窗口平均（Kyte 1982 與 Doolittle 1982），尋找持續正值的片段，因為跨膜段是「連續約 20 個疏水殘基」，不是全蛋白平均。單一峰提示單次跨膜，七個峰提示 G 蛋白偶聯受體 GPCR 式的七次跨膜。總平均答「整體性格」，窗口圖答「哪裡跨膜」——問題不同，統計量就不同，這是數據分析的普遍教訓。

GRAVY is the overall average of hydropathy over the whole sequence; in a large soluble protein that contains one hydrophobic core segment, the overall average can be diluted; conversely, some secreted proteins have a hydrophobic signal peptide, or lipid-binding proteins have a hydrophobic pocket on the surface, so their GRAVY is high yet they are not membrane proteins. Transmembrane prediction must look locally: average over a sliding window of about 19 residues (Kyte (1982) and Doolittle (1982)) and look for a sustained positive segment, because a transmembrane segment is “about 20 consecutive hydrophobic residues”, not a whole-protein average. A single peak suggests a single transmembrane pass, and seven peaks suggest a seven-transmembrane protein of the G protein-coupled receptor GPCR type. The overall average answers “what is its overall character”, while the window plot answers “where does it cross the membrane” — different questions need different statistics, a universal lesson in data analysis.


---

## 自我評分與複習路線 Self-Scoring

| 部分 | 滿分 | 你的分數 | 對應複習 |
|---|---|---|---|
| Part A 選擇題（每題 4 分） | 60 | | 錯題回看 Deep Dive 1–5 |
| Part B 短答題（每題 10 分） | 30 | | 對照模範答案表格 |
| 深度問題口頭推導（每題 1 分） | 10 | | 對照詳解 1–10 |
| **Total 總分** | **100** | | 85 以上：可進入 Week 3；70–84：重做錯題對應 Deep Dive；70 以下：先重讀 5 個核心心智模型再重測 |

**Answer Key 答案總表（Part A）**：1 C、2 B、3 B、4 B、5 C、6 C、7 B、8 A、9 C、10 C、11 C、12 D、13 C、14 C、15 B。

複習提醒：本週所有內容可收束成一句話——**序列與化學性質決定摺疊與組裝，摺疊與組裝決定結合與催化，結合與催化決定生理功能與疾病**。日後每個 BME 設計（感測器、載體、支架、診斷）都是在這條鏈上選一個環節介入；能算出數字、講出機制，才算真正介入得了。

Revision reminder: everything this week can be gathered into one sentence — **sequence and chemical properties determine folding and assembly, folding and assembly determine binding and catalysis, and binding and catalysis determine physiological function and disease**. Every future BME design (sensor, carrier, scaffold, diagnostic) intervenes at one link in this chain; only if you can calculate the numbers and state the mechanism can you truly intervene.

