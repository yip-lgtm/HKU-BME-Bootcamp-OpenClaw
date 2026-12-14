# Week 21 Code Lab — Advanced Biomedical Signals (BMED4504) 進階生物醫學訊號程式實驗

> 小波、獨立成分分析、自適應濾波、壓縮感知與 EEG 管線：由合成訊號走向可驗證的處理鏈
>
> Wavelets, independent component analysis, adaptive filtering, compressive sensing and the EEG pipeline: from synthetic signals to a verifiable processing chain

本章以中英對照方式重寫：先保留原文的正確事實與作業結構，再補上心智模型、根本分歧、深度問題、專題深挖與編號詳解。閱讀時請把英文術語視為考試與文獻中的正式名稱，把中文解說視為理解其機制、邊界與取捨的橋樑；兩者對照使用，才能在答題、做實驗與寫報告時同時做到準確與可解釋。凡原文有明顯錯誤或過度簡化之處，本章會直接指出修正理由，而不是悄悄改掉，因為知道錯誤為何誘人，本身就是進階學習的一部分。

This chapter is rewritten bilingually: it first preserves the correct facts and assignment structure of the original, then adds mental models, fundamental disagreements, deep questions, focused deep dives and numbered solutions. Treat the English terms as the formal names used in examinations and the literature, and the Chinese exposition as a bridge to understanding mechanisms, boundaries and trade-offs; using the two together lets you be both accurate and able to explain yourself in answers, experiments and reports. Where the original contains a clear error or oversimplification, this chapter states the reason for the correction directly rather than silently changing it, because knowing why an error is tempting is itself part of advanced learning.

## 一、原文要點保留與修正（Original Points, Retained and Corrected）

- 原文五個練習保留：練習一小波變換分析 EEG 並以閾值去噪；練習二 ICA 去除 EEG 偽影；練習三 LMS 自適應濾波；練習四壓縮感知模擬；練習五 EEG 進階分析管線，含 STFT 譜圖、CWT 尺度圖與功率譜密度。
  - The five original exercises are retained: Exercise 1 wavelet analysis of EEG with threshold denoising; Exercise 2 ICA removal of EEG artifacts; Exercise 3 LMS adaptive filtering; Exercise 4 compressive sensing simulation; Exercise 5 an advanced EEG pipeline with STFT spectrogram, CWT scalogram and power spectral density.
- 原文環境使用 NumPy、Matplotlib、SciPy 與 PyWavelets；本章程式以 NumPy 與 SciPy 為主，PyWavelets 為可選，確保無該套件時仍可理解演算法骨架。
  - The original environment uses NumPy, Matplotlib, SciPy and PyWavelets; the code in this chapter relies mainly on NumPy and SciPy with PyWavelets optional, so the algorithmic skeleton remains understandable without that package.
- 修正：香港市電頻率為 50 Hz，陷波濾波應針對 50 Hz 及其諧波；原文後續作業寫 60 Hz 只適用北美數據，處理本地數據時必須改為 50 Hz。
  - Correction: Hong Kong mains frequency is 50 Hz, so notch filtering should target 50 Hz and its harmonics; the 60 Hz in the original assignment suits North American data only and must be changed to 50 Hz for local data.
- 原文實驗報告清單與延伸挑戰保留精神：報告須含方法、參數、SNR 前後對比、圖表與局限；延伸挑戰可比較不同小波母函數、ICA 成分判定準則與即時處理延遲。
  - The spirit of the original lab-report checklist and extension challenge is retained: the report must include methods, parameters, before-and-after SNR comparison, figures and limitations; extensions may compare mother wavelets, ICA component criteria and real-time processing latency.

使用本章的方法是：先用本節核對自己是否掌握原文事實，再用雙語表建立詞彙，繼而用五個心智模型組織推理；遇到分歧時不要急於選邊，而要寫明各方在甚麼條件下成立；最後用深度問題與詳解檢驗自己能否把知識遷移到新情境。若只能背誦名詞而不能預測改變一個參數後的結果，理解仍停留在表面。

Use this chapter as follows: first check against this section whether you have mastered the original facts, then build vocabulary with the bilingual table, then organise your reasoning with the five mental models; when you meet a disagreement, do not rush to take sides but write down the conditions under which each side holds; finally, use the deep questions and solutions to test whether you can transfer the knowledge to a new situation. If you can only recite terms and cannot predict the result of changing one parameter, your understanding is still superficial.

## 二、雙語概念表（Bilingual Concept Table）
| English | 中文 | 定義與使用邊界 |
|---|---|---|
| wavelet transform | 小波變換 | 以可縮放母小波同時定位時間與頻率 |
| DWT | 離散小波變換 | 逐級分解近似與細節係數，適合去噪與壓縮 |
| CWT | 連續小波變換 | 尺度連續取樣，尺度圖解析高但計算量大 |
| ICA | 獨立成分分析 | 假設源訊號統計獨立，線性混合後分離 |
| FastICA | 快速 ICA | 以負熵近似最大化非高斯性求分離矩陣 |
| LMS filter | 最小均方自適應濾波 | 以瞬時梯度更新權重，步長決定收斂與失調 |
| RLS filter | 遞迴最小二乘濾波 | 收斂快但計算量與數值風險較高 |
| compressive sensing | 壓縮感知 | 訊號在某基底稀疏時以少於 Nyquist 的量測重建 |
| OMP | 正交匹配追蹤 | 貪婪選取與殘差最相關的字典原子 |
| ERD/ERS | 事件相關去同步／同步 | 運動想像時 alpha/beta 功率下降或上升 |
| SNR | 信噪比 | 訊號功率與噪聲功率之比，常以分貝表示 |
| spectrogram | 譜圖 | STFT 的時頻能量圖，受不確定性原理限制 |
| scalogram | 尺度圖 | CWT 係數幅值的時尺度圖 |
| PSD | 功率譜密度 | 單位頻率功率分布，Welch 法常用 |
| artifact | 偽影 | 眼動、肌電與工頻等非腦源成分 |

這張表不是詞彙背誦清單，而是一組可操作的區分。每個術語都應能回答三個問題：它量度或描述甚麼、它與相鄰概念有何不同、它在甚麼條件下失效。考試中失分往往不是因為不懂大方向，而是把相近概念混用，例如把相關性當因果、把體外結果當臨床效能、把可重現當有效。把邊界寫進定義，正是為了避免這類錯誤。

This table is not a vocabulary memorisation list but a set of operable distinctions. Every term should answer three questions: what it measures or describes, how it differs from neighbouring concepts, and under what conditions it fails. Marks are often lost in examinations not because the broad direction is unknown, but because similar concepts are conflated, for example treating correlation as causation, in-vitro results as clinical efficacy, or reproducibility as validity. Writing the boundary into the definition is precisely how such errors are avoided.

## 三、五個核心心智模型（Five Core Mental Models）

### 模型 1：時頻局部化模型

**核心直覺。** EEG 事件短暫且非平穩，傅立葉的全局頻率不足；小波以短窗看高頻、長窗看低頻，匹配事件尺度。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** EEG events are brief and non-stationary, so the global frequencies of Fourier analysis are insufficient; wavelets use short windows for high frequencies and long windows for low frequencies, matching event scale. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「時頻局部化模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「時頻局部化模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 2：盲源分離模型

**核心直覺。** 多通道 EEG 是腦源與偽影的線性混合，ICA 以統計獨立性反解混合，前提是通道數不少於源數且混合近似瞬時。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Multi-channel EEG is a linear mixture of brain sources and artifacts, and ICA inverts the mixing through statistical independence, provided channels are at least as numerous as sources and mixing is approximately instantaneous. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「盲源分離模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「盲源分離模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 3：自適應抵消模型

**核心直覺。** 有參考噪聲時，自適應濾波即時估計噪聲路徑並相減；步長在收斂速度與穩態失調之間取捨。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** With a noise reference, an adaptive filter estimates the noise path in real time and subtracts it; step size trades convergence speed against steady-state misadjustment. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「自適應抵消模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「自適應抵消模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 4：稀疏重建模型

**核心直覺。** 訊號在適當基底稀疏且量測矩陣滿足受限等距性質時，少量隨機量測足以重建。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** When a signal is sparse in a suitable basis and the measurement matrix satisfies the restricted isometry property, a few random measurements suffice for reconstruction. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「稀疏重建模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「稀疏重建模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

### 模型 5：管線即假設鏈模型

**核心直覺。** 每一步處理都嵌入假設：濾波假設頻帶、ICA 假設獨立、閾值假設噪聲分布；管線評價須逐段驗證而非只看最終準確率。 把它想成一副眼鏡：戴上之後，雜亂現象會被整理成少數可追蹤的變量、路徑與回饋；摘下之後，則要檢查這副眼鏡遮蔽了甚麼。好的心智模型不只是比喻，它必須能產生可檢驗的預測，例如某參數上升時結果應朝哪個方向移動、哪個中介變量應先改變、哪個對照組應保持不變。

**Core intuition.** Every processing step embeds an assumption: filtering assumes a frequency band, ICA assumes independence, thresholding assumes a noise distribution; a pipeline must be validated stage by stage, not only by final accuracy. Think of it as a pair of glasses: wearing them, messy phenomena are organised into a few trackable variables, pathways and feedbacks; taking them off, you must check what the glasses hid. A good mental model is not merely a metaphor; it must generate testable predictions, for example which direction a result should move when a parameter rises, which mediating variable should change first, and which control group should stay unchanged.

**機制拆解。** 應用「管線即假設鏈模型」時，先列出輸入、轉換與輸出，再標明時間尺度與空間尺度。許多爭議源於尺度錯配：分子層面的機制未必直接決定器官層面的結局，短期指標改善亦未必代表長期效益。把因果鏈逐段寫出，並為每一段指定證據類型（量測、對照、擾動、複製），可以避免用一句口號跨越三個層級的推理。

**Mechanism breakdown.** When applying this model, first list the inputs, transformations and outputs, then mark the time scale and spatial scale. Many disputes arise from scale mismatch: a molecular mechanism does not necessarily determine an organ-level outcome, and improvement in a short-term indicator does not necessarily mean long-term benefit. Writing the causal chain segment by segment and assigning an evidence type to each segment (measurement, control, perturbation, replication) prevents a single slogan from leaping across three levels of reasoning.

**實際應用。** 在本章的任務中，這個模型應用來做三件事：第一，選擇要量度的變量，而不是量度所有容易量度的東西；第二，設計能區分競爭解釋的對照；第三，預先寫明甚麼結果會令你改變結論。若一個模型不能影響實驗、分析或寫作決策，它只是裝飾；若它能迫使你放棄一個看似方便但無效的指標，它才真正發揮作用。

**Practical application.** In this chapter's tasks, the model should do three things: first, select the variables to measure rather than measuring everything that is easy to measure; second, design controls that can distinguish competing explanations; third, state in advance what result would change your conclusion. If a model cannot influence an experimental, analytical or writing decision, it is decoration; if it can force you to abandon a convenient but invalid indicator, it is truly working.

**失效條件。** 當系統出現強非線性、個體差異主導、量測本身改變被測對象，或背景條件與原研究差異過大時，「管線即假設鏈模型」的預測會變差。此時不應硬套模型，而應記錄偏離的方向與大小，因為偏離本身常是新機制的線索。成熟的研究者既會用模型簡化世界，也會在數據面前承認簡化的代價。

**Failure conditions.** When the system shows strong nonlinearity, when individual differences dominate, when measurement itself changes the object measured, or when background conditions differ too much from the original study, this model's predictions deteriorate. Do not force the model then; record the direction and size of the deviation, because the deviation itself is often a clue to a new mechanism. A mature researcher both uses models to simplify the world and admits the cost of simplification before the data.

## 四、三個根本分歧（Three Fundamental Disagreements）

### 分歧 1：小波去噪對 ICA 去偽影

**甲方最強論點。** 小波擅長去除與訊號時頻不重疊的瞬態噪聲，單通道可用。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Wavelets excel at transient noise that does not overlap the signal in time-frequency and work on a single channel. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** ICA 利用多通道空間資訊，能分離眼動等與腦訊號頻帶重疊的偽影。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** ICA uses multi-channel spatial information and can separate artifacts such as eye movements that overlap brain frequency bands. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 單通道或瞬態噪聲用小波；多通道且偽影有固定地形圖用 ICA，兩者可串聯但須防過度去除腦訊號。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Use wavelets for single-channel or transient noise; use ICA for multi-channel data whose artifacts have fixed topographies; the two can be chained, guarding against removing brain signal. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 2：LMS 對 RLS

**甲方最強論點。** LMS 簡單、穩健、計算量低，適合即時與嵌入式。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** LMS is simple, robust and cheap to compute, suiting real-time and embedded use. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** RLS 收斂快、追蹤強，適合非平穩與短數據。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** RLS converges fast and tracks strongly, suiting non-stationary and short data. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 資源受限選 LMS 並調步長；收斂速度關鍵且可承受 O(M²) 計算選 RLS 並加正則化。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Choose LMS with a tuned step size under resource limits; choose regularised RLS when convergence speed is critical and O(M squared) computation is affordable. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

### 分歧 3：壓縮感知對傳統 Nyquist 採樣

**甲方最強論點。** 稀疏訊號可大幅降低採樣與傳輸，適合植入式與穿戴裝置。 這一立場的力量在於它通常有清楚的操作定義與可累積的證據，能把討論從品味之爭拉回可量測的後果；若忽略它，決策容易被敘事魅力或單一成功案例牽著走。支持者還會指出，資源有限時必須有可排序的標準，否則每個方案都自稱重要，最後無一能被認真檢驗。

**Strongest case for side A.** Sparse signals can greatly reduce sampling and transmission, suiting implantable and wearable devices. The strength of this position is that it usually has a clear operational definition and accumulable evidence, pulling discussion back from taste to measurable consequences; ignoring it lets decisions be led by narrative charm or a single success case. Supporters also note that with limited resources there must be rankable criteria, otherwise every proposal claims importance and none is seriously tested.

**乙方最強論點。** 重建計算、字典失配與噪聲敏感性可能抵消採樣收益，臨床驗證亦不足。 這一立場提醒我們，量測工具與制度誘因會塑造我們看見的世界；被忽略的變量不會因為未被量度而消失。許多表面上的失敗其實是評價框架的失敗：用錯時間尺度、用錯人群、用錯終點，都會把有價值的方案判為無效。乙方因此要求保留質性證據、長期追蹤與情境敏感度。

**Strongest case for side B.** Reconstruction computation, dictionary mismatch and noise sensitivity may cancel the sampling gain, and clinical validation is limited. This position reminds us that measurement tools and institutional incentives shape the world we see; an ignored variable does not disappear because it was not measured. Many apparent failures are really failures of the evaluation frame: the wrong time scale, population or endpoint can judge a valuable proposal ineffective. Side B therefore demands qualitative evidence, long-term follow-up and context sensitivity.

**條件式裁決。** 功耗受限且稀疏性可驗證時採用；診斷級波形保真要求高時保留傳統採樣。 換言之，不要問哪一方永遠正確，而要問：在何種目標、風險與證據門檻下，哪一方的錯誤代價較低。把裁決寫成條件句，並預先指定觸發改判的數據，是把分歧轉化為研究設計的關鍵一步。答題時若能同時呈現雙方最強版本，再給出有邊界的結論，通常比單邊宣示更能顯示深度。

**Conditional verdict.** Adopt it when power is limited and sparsity is verifiable; keep conventional sampling when diagnostic waveform fidelity is paramount. In other words, do not ask which side is forever correct; ask under what goals, risks and evidence thresholds each side's cost of error is lower. Writing the verdict as a conditional sentence and specifying in advance the data that would trigger a change of judgement is the key step in turning disagreement into research design. Presenting both sides in their strongest form and then giving a bounded conclusion usually shows more depth than a one-sided declaration.

## 五、十個深度理解問題（Ten Deep Understanding Questions）

### 問題 1：為何 EEG 不適合只用 FFT？

事件非平穩，FFT 丟失時間定位；短時傅立葉與小波保留時頻結構。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Events are non-stationary and the FFT loses time localisation; short-time Fourier and wavelet methods preserve time-frequency structure. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 2：db4 小波為何常用於 EEG 去噪？

支撐長度適中、消失矩足夠，形狀與瞬態波形相容；但最佳母小波應以數據驗證。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

The db4 wavelet has moderate support and enough vanishing moments, and its shape is compatible with transient waveforms; the best mother wavelet should still be validated on data. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 3：ICA 為何不能分離高斯源？

高斯分布旋轉不變，獨立方向不可辨識；至多一個高斯源可被容忍。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

A Gaussian distribution is rotation-invariant, so independent directions are unidentifiable; at most one Gaussian source can be tolerated. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 4：ICA 成分如何判定為眼動偽影？

看額部地形圖、時間序列的眨眼形態與頻譜，三者一致才移除。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Judge by frontal topography, blink-shaped time course and spectrum together; remove a component only when all three agree. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 5：LMS 步長過大會怎樣？

權重振盪甚至發散；穩定條件與輸入自相關最大特徵值有關。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

The weights oscillate or even diverge; the stability condition involves the largest eigenvalue of the input autocorrelation. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 6：LMS 步長過小會怎樣？

收斂慢、追蹤非平穩變化差，穩態失調雖小但來不及抵消。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Convergence is slow and tracking of non-stationary change is poor; steady-state misadjustment is small but cancellation arrives too late. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 7：壓縮感知量測數由甚麼決定？

稀疏度 K、訊號長度 N 與所需精度，約需 K log(N/K) 量級。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

It is determined by sparsity K, signal length N and required accuracy, on the order of K log(N/K) measurements. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 8：OMP 與 L1 重建有何差別？

OMP 貪婪快速但需知稀疏度；L1 凸優化較穩健但計算較重。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

OMP is greedy and fast but needs the sparsity; L1 convex optimisation is more robust but computationally heavier. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 9：ERD 如何量度？

比較任務期與基線期 alpha/beta 帶功率，負值表示去同步。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Compare alpha/beta band power in task and baseline periods; a negative value indicates desynchronisation. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

### 問題 10：SNR 改善為何不足以證明管線好？

過度平滑也能提高 SNR 卻抹除事件；須同時看分類、波形保真與偽影殘留。 進一步追問時，應把答案拆成機制、證據與邊界三層：機制說明為何會發生，證據說明我們如何知道，邊界說明何時不再成立。若三層中有一層缺失，答案就容易變成口號。尤其要警惕把平均效應套用到個體、把相關指標當替代終點、把短期方便當長期最優；這些都是本章反覆出現的陷阱。能夠主動提出反例，並說明反例會如何改變結論，是深度理解最可靠的標誌。

Over-smoothing can also raise SNR while erasing events; classification, waveform fidelity and artifact residue must be examined together. When probing further, split the answer into mechanism, evidence and boundary: the mechanism explains why it happens, the evidence explains how we know, and the boundary explains when it stops holding. If any layer is missing, the answer easily becomes a slogan. Beware especially of applying average effects to individuals, treating correlated indicators as surrogate endpoints, and mistaking short-term convenience for long-term optimality; these are recurring traps in this chapter. Being able to raise a counterexample unprompted and explain how it would change the conclusion is the most reliable sign of deep understanding.

## 六、五個 Deep Dive 專題（Five Deep Dives）

### Deep Dive 1：小波閾值理論

Donoho 與 Johnstone（1994）的通用閾值以噪聲標準差與樣本數決定門檻，軟閾值連續但引入偏差，硬閾值保留幅值但可能振鈴。

The universal threshold of Donoho and Johnstone (1994) is set by noise standard deviation and sample size; soft thresholding is continuous but biased, hard thresholding preserves amplitude but may ring.

深入「小波閾值理論」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 2：FastICA 的非高斯性

Hyvärinen 與 Oja（2000）以負熵近似度量非高斯性，固定點迭代收斂快；預白化是必要前處理。

Hyvarinen and Oja (2000) measure non-Gaussianity by a negentropy approximation with fast fixed-point iteration; pre-whitening is necessary preprocessing.

深入「FastICA 的非高斯性」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 3：自適應噪聲抵消的經典

Widrow 等人（1975）把自適應濾波用於噪聲抵消，參考通道品質決定上限，參考若含訊號會把訊號一併抵消。

Widrow et al. (1975) applied adaptive filtering to noise cancelling; reference-channel quality sets the ceiling, and a reference containing signal cancels the signal too.

深入「自適應噪聲抵消的經典」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 4：壓縮感知的理論基礎

Candès、Romberg 與 Tao（2006）及 Donoho（2006）證明稀疏訊號可由少量非相干量測精確重建。

Candes, Romberg and Tao (2006) and Donoho (2006) proved that sparse signals can be recovered exactly from few incoherent measurements.

深入「壓縮感知的理論基礎」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

### Deep Dive 5：BCI 的即時約束

即時管線受延遲、因果濾波與在線 ICA 更新限制，離線最佳方法未必能在線部署。

A real-time pipeline is constrained by latency, causal filtering and online ICA updates, so the offline optimum may not deploy online.

深入「BCI 的即時約束」時，建議用同一套紀律處理材料：先重述作者或方案的主張，再找出其關鍵假設，接著檢查證據是否真的支撐該假設，最後提出一個能區分替代解釋的測試。這種讀法比逐句摘抄慢，卻能把閱讀轉化為可遷移的判斷力。做筆記時請分開記錄事實、推論與自己的意見；三者混寫，日後複習時便無法知道哪一句是證據、哪一句只是當時的感覺。把不確定性量化或至少分級，也比用含糊的「可能」掩蓋一切更有用。

When going deep on this topic, handle the material with one discipline: first restate the claim of the author or proposal, then find its key assumption, then check whether the evidence truly supports that assumption, and finally propose a test that can distinguish alternative explanations. This reading is slower than copying sentence by sentence, but it turns reading into transferable judgement. In notes, record facts, inferences and your own opinions separately; mixed together, you cannot later tell which sentence was evidence and which was merely a feeling at the time. Quantifying uncertainty, or at least grading it, is also more useful than covering everything with a vague 'possibly'.

## 七、十個編號詳解（Ten Numbered Solutions）

### 詳解 1：生成 EEG 樣訊號

**解法。** 以 alpha 節律加瞬態事件加噪聲合成，固定隨機種子保證可重現。

**Solution.** Synthesise alpha rhythm plus transient events plus noise, fixing the random seed for reproducibility.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 2：DWT 分解層數

**解法。** 取樣率 256 Hz、五層分解最低頻帶約 0–4 Hz，對應 delta 以下。

**Solution.** At 256 Hz sampling, five decomposition levels put the lowest band at about 0-4 Hz, corresponding to delta and below.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 3：通用閾值計算

**解法。** 以最細層細節係數中位絕對偏差估噪聲，再乘 sqrt(2 ln N)。

**Solution.** Estimate noise from the median absolute deviation of the finest detail coefficients, then multiply by the square root of 2 ln N.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 4：ICA 預白化

**解法。** 先中心化再以 PCA 白化，使協方差為單位陣，簡化求解。

**Solution.** Centre first, then whiten with PCA so the covariance is the identity, simplifying the solution.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 5：判定偽影成分

**解法。** 結合地形圖、波形與頻譜，禁止只憑單一指標刪成分。

**Solution.** Combine topography, waveform and spectrum, and never delete a component on a single indicator.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 6：LMS 權重更新

**解法。** w(n+1)=w(n)+2μe(n)x(n)，監測誤差曲線判斷收斂。

**Solution.** Update weights by w(n+1)=w(n)+2 mu e(n) x(n) and monitor the error curve for convergence.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 7：步長選擇

**解法。** 先以輸入功率歸一化估計，再以學習曲線微調。

**Solution.** Estimate from input power normalisation first, then fine-tune with the learning curve.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 8：壓縮量測設計

**解法。** 以高斯隨機矩陣量測，量測數由稀疏度掃描決定。

**Solution.** Measure with a Gaussian random matrix and decide the number of measurements by a sparsity sweep.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 9：OMP 重建

**解法。** 迭代選原子、最小二乘求係數、更新殘差至稀疏度或殘差門檻。

**Solution.** Iteratively select atoms, solve coefficients by least squares and update the residual until the sparsity or residual threshold is met.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

### 詳解 10：管線評價

**解法。** 同時報告 SNR、ERD 可分性、處理延遲與失敗案例。

**Solution.** Report SNR, ERD separability, processing latency and failure cases together.

**檢查。** 完成後做三項核對：單位與量級是否合理、結論是否回應原問題、若關鍵假設改變結論是否仍成立。把檢查寫出來而不是在腦中略過，因為多數錯誤不是不會算，而是算完沒有回頭看。對文字題而言，檢查等於重讀題目中的限定詞；對計算題而言，檢查等於用極端值或另一條路徑重算一次；對設計題而言，檢查等於問失敗模式與對照組是否齊全。

**Check.** Afterwards make three checks: whether units and orders of magnitude are reasonable, whether the conclusion answers the original question, and whether the conclusion still holds if a key assumption changes. Write the check down rather than skipping it mentally, because most errors are not inability to calculate but failure to look back after calculating. For a verbal question the check means rereading the qualifiers; for a calculation it means recomputing with extreme values or another route; for a design question it means asking whether failure modes and controls are complete.

## 八、關鍵方程（Key Equations）

$$W(a,b)=\frac{1}{\sqrt{|a|}}\int x(t)\psi^*\left(\frac{t-b}{a}\right)dt$$

連續小波變換，a 為尺度、b 為平移。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The continuous wavelet transform, with a the scale and b the translation. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$\mathbf{x}=\mathbf{A}\mathbf{s},\quad \hat{\mathbf{s}}=\mathbf{W}\mathbf{x}$$

ICA 混合與分離模型。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The ICA mixing and separation model. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$\mathbf{w}(n+1)=\mathbf{w}(n)+2\mu e(n)\mathbf{x}(n)$$

LMS 權重更新，μ 為步長。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

The LMS weight update, with mu the step size. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x},\quad M\gtrsim K\log(N/K)$$

壓縮感知量測與量測數尺度。 使用方程時必須同時寫明每個符號的單位、適用範圍與假設；只寫公式而不寫假設，等於把結論的邊界藏起來。代入數字前先做量級估計，代入後再檢查結果是否落在生理、物理或制度上合理的範圍。

Compressive-sensing measurement and the scale of the number of measurements. When using an equation you must also state each symbol's units, range of application and assumptions; writing only the formula without its assumptions hides the boundary of the conclusion. Estimate the order of magnitude before substituting numbers, and afterwards check whether the result falls within a physiologically, physically or institutionally reasonable range.

## 九、圖解總覽（Mermaid Diagrams）

以下五圖分別以流程、時序、狀態、類別與甘特圖呈現同一主題的不同切面。讀圖時注意箭頭方向代表的是因果、時間還是依賴關係；混淆這三者，是把相關誤讀為因果的常見來源。

The five diagrams below present different facets of the same topic as a flowchart, sequence diagram, state diagram, class diagram and Gantt chart. When reading them, note whether an arrow represents causation, time or dependency; confusing these three is a common source of misreading correlation as causation.

### 圖 1 流程圖 Flowchart
```mermaid
flowchart TD
 A[原始 EEG] --> B[帶通與 50Hz 陷波]
 B --> C[ICA 去偽影]
 C --> D[小波去噪]
 D --> E[分段與 ERD 特徵]
```

### 圖 2 時序圖 Sequence Diagram
```mermaid
sequenceDiagram
 participant D as 數據
 participant P as 管線
 participant E as 評價
 D->>P: 輸入多通道 EEG
 P-->>E: 清潔訊號與特徵
 E-->>P: SNR 與分類回饋
```

### 圖 3 狀態圖 State Diagram
```mermaid
stateDiagram-v2
 [*] --> 原始
 原始 --> 已濾波
 已濾波 --> 已去偽影
 已去偽影 --> 已分段
 已分段 --> [*]
```

### 圖 4 類別圖 Class Diagram
```mermaid
classDiagram
 class EEGPipeline
 class WaveletDenoiser
 class ICASeparator
 class LMSFilter
 EEGPipeline --> WaveletDenoiser
 EEGPipeline --> ICASeparator
 EEGPipeline --> LMSFilter
```

### 圖 5 甘特圖 Gantt Chart
```mermaid
gantt
 title 實驗週進度
 dateFormat YYYY-MM-DD
 section 練習
 小波與 ICA :a1, 2026-12-15, 2d
 LMS 與壓縮感知 :a2, after a1, 2d
 管線報告 :a3, after a2, 2d
```

## 十、程式實作（Python Implementation）

以下程式語法完整，可直接複製為模組使用；每個函數都註明輸入形狀與假設。合成數據只用於驗證演算法，不可當作真實 EEG 證據。

The code below is syntactically complete and can be copied directly as a module; every function states its input shapes and assumptions. Synthetic data serve only to verify algorithms and must not be treated as real EEG evidence.

```python
import numpy as np
from scipy import signal

def snr_db(clean, noisy):
    """Signal-to-noise ratio in decibels."""
    noise = noisy - clean
    return 10.0 * np.log10(np.sum(clean**2) / np.sum(noise**2))

def bandpass(x, fs, low=0.5, high=100.0, order=4):
    sos = signal.butter(order, [low, high], btype="bandpass", fs=fs, output="sos")
    return signal.sosfiltfilt(sos, x, axis=-1)

def notch(x, fs, freq=50.0, q=30.0):
    """Hong Kong mains frequency is 50 Hz."""
    b, a = signal.iirnotch(freq, q, fs=fs)
    return signal.filtfilt(b, a, x, axis=-1)

def soft_threshold(coeffs, lam):
    return np.sign(coeffs) * np.maximum(np.abs(coeffs) - lam, 0.0)

def wavelet_denoise(x, wavelet="db4", level=5):
    import pywt
    coeffs = pywt.wavedec(x, wavelet, level=level)
    sigma = np.median(np.abs(coeffs[-1])) / 0.6745
    lam = sigma * np.sqrt(2.0 * np.log(len(x)))
    coeffs[1:] = [soft_threshold(c, lam) for c in coeffs[1:]]
    return pywt.waverec(coeffs, wavelet)[:len(x)]
```

```python
def lms_filter(reference, primary, order=32, mu=0.01):
    """Adaptive noise cancellation: estimate noise from reference."""
    n = len(primary)
    w = np.zeros(order)
    out = np.zeros(n)
    buf = np.zeros(order)
    for i in range(n):
        buf = np.roll(buf, 1)
        buf[0] = reference[i]
        estimate = float(w @ buf)
        error = primary[i] - estimate
        out[i] = error
        w = w + 2.0 * mu * error * buf
    return out, w

def omp_reconstruct(y, phi, sparsity):
    """Orthogonal matching pursuit for y = phi @ x."""
    residual = y.copy()
    support = []
    x_hat = np.zeros(phi.shape[1])
    for _ in range(sparsity):
        correlations = np.abs(phi.T @ residual)
        idx = int(np.argmax(correlations))
        if idx in support:
            break
        support.append(idx)
        coef, *_ = np.linalg.lstsq(phi[:, support], y, rcond=None)
        residual = y - phi[:, support] @ coef
    if support:
        coef, *_ = np.linalg.lstsq(phi[:, support], y, rcond=None)
        x_hat[support] = coef
    return x_hat
```

```python
def erd_percent(task_power, baseline_power):
    """Event-related desynchronization as percentage change."""
    return 100.0 * (task_power - baseline_power) / baseline_power

def band_power(x, fs, low, high):
    freqs, psd = signal.welch(x, fs=fs, nperseg=min(1024, len(x)))
    mask = (freqs >= low) & (freqs <= high)
    return float(np.trapezoid(psd[mask], freqs[mask]))

if __name__ == "__main__":
    rng = np.random.default_rng(42)
    fs = 256
    t = np.arange(0, 10, 1 / fs)
    clean = np.sin(2 * np.pi * 10 * t)
    noisy = clean + 0.5 * rng.standard_normal(len(t))
    filtered = notch(bandpass(noisy, fs), fs)
    print("SNR before:", round(snr_db(clean, noisy), 2), "dB")
    print("SNR after:", round(snr_db(clean, filtered), 2), "dB")
    print("Alpha power:", round(band_power(filtered, fs, 8, 12), 4))
```

實驗報告須逐練習記錄：參數選擇理由、圖表、量化指標與失敗情形。只貼圖不寫判讀、只報最佳結果不報參數掃描，都不算完成。

The lab report must record, for each exercise, the reasons for parameter choices, figures, quantitative indicators and failure cases. Pasting figures without interpretation, or reporting only the best result without a parameter sweep, does not count as complete.

## 十一、自我檢核清單（Self-Check）

- [ ] 能不用看筆記說出五個心智模型各自的預測與失效條件
  - [ ] I can state, without looking at my notes, the predictions and failure conditions of each of the five mental models
- [ ] 能為三個分歧各寫出雙方最強論點與條件式裁決
  - [ ] I can write out, for each of the three disagreements, the strongest argument on each side and a conditional verdict
- [ ] 能回答十個深度問題並指出證據與邊界
  - [ ] I can answer the ten deep questions and point out the evidence and the boundaries
- [ ] 能獨立重做十個編號詳解並完成單位與量級檢查
  - [ ] I can independently redo the ten numbered solutions and complete the unit and order-of-magnitude checks
- [ ] 能解釋每條方程的符號、單位與假設
  - [ ] I can explain the symbols, units and assumptions of every equation
- [ ] 能把本章方法遷移到一個未見過的臨床或研究情境
  - [ ] I can transfer the methods of this chapter to an unseen clinical or research situation

勾選時要誠實：能認出答案不等於能生成答案。建議隔日閉卷重做一次，把卡住的位置標記為下一次複習的起點。學習的進步往往不是多讀一遍，而是把「看懂」轉化為「能預測、能設計、能反駁」。

Be honest when ticking: recognising an answer is not the same as generating it. Redo the work closed-book the next day and mark where you got stuck as the starting point of the next review. Progress in learning is often not reading once more, but turning 'I understand when I see it' into 'I can predict, design and refute'.

## References

- Donoho, D.L. & Johnstone, I.M. (1994). Ideal spatial adaptation by wavelet shrinkage. Biometrika, 81, 425–455.
- Hyvärinen, A. & Oja, E. (2000). Independent component analysis: algorithms and applications. Neural Networks, 13, 411–430.
- Widrow, B. et al. (1975). Adaptive noise cancelling: principles and applications. Proceedings of the IEEE, 63, 1692–1716.
- Candès, E.J., Romberg, J. & Tao, T. (2006). Robust uncertainty principles. IEEE Transactions on Information Theory, 52, 489–509.
- Donoho, D.L. (2006). Compressed sensing. IEEE Transactions on Information Theory, 52, 1289–1306.
- Makeig, S. et al. (1996). Independent component analysis of electroencephalographic data. Advances in Neural Information Processing Systems, 8.
