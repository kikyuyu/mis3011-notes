# 📝 样卷实战：Sample Exam 逐题精讲

> 对应资料：`MIS3011_26Fall_Sample Exam(1).pdf` + `MIS3011_26Fall_Exam Review Guide(1).pdf`
> 用法：**先盖住答案自己做，再对答案**。注意看每题"踩分点"和"80 词答题模板"。

## 考试格式速记

| Section | 题型 | 数量 × 分值 | 合计 |
|---|---|---|---|
| I | True/False 判断 | 12 × 1.5 | 18 |
| II | Multiple Choice 单选 | 12 × 3 | 36 |
| III | Short Answer 简答 | 3 题 | 15 |
| IV | Application Analysis 应用分析 | 3 题 | 31 |

**Section III / IV 每个小问 ≤ 80 词**——背模板比背全文重要。

---

## Section I · 判断题（样卷原题）

| # | 题目 | 答案 | 考点 & 陷阱 |
|---|---|---|---|
| 1 | Flattening an image before feeding it into a fully connected NN **preserves** the spatial relationships between pixels. | **F** | WK12：flatten 把二维结构拉平，**破坏**相邻像素关系（CNN 局部连接才保留） |
| 2 | Lowering the decision threshold of a logistic classifier usually **increases recall but lowers precision**. | **T** | WK3：阈值降低 →  flagged 的人变多 → 抓到的 churner 变多（recall↑）、误报变多（precision↓） |
| 3 | In a RAG system, the user query **must be embedded with the same embedding model** that embeds the document chunks. | **T** | WK9：query 和 chunk 必须用同一个 embedding model，否则向量不可比 |
| 4 | Reflection workflow requires the generator and evaluator to keep looping **without a limit** on the number of rounds. | **F** | WK10：stop when passes **or the round limit is reached**——绝对化词 "without a limit" 必假 |
| 5 | An MCP server **can only offer tools** to MCP clients. | **F** | WK11：server 提供三类——**tools、resources、prompt templates**，"only" 必假 |

<div class="mem-card">
<p>判断题规律：出现 <b>always / never / only / without a limit / preserves / must</b> 这类绝对化词时，大概率是 F。样卷 5 题中 3 题靠这个规律。</p>
</div>

## Section II · 单选题（样卷原题）

**1. Learning rate 太大会怎样？** → **B**：The updates **overshoot** the minimum, so the loss may fail to decrease.
- 排除法：A 说"更慢但更准"——lr 大是更快、不稳；C 错在还能算梯度；D 是 early stopping 的描述。
- 考点：WK4 learning rate controls the **step size**；too large → overshoot。

**2. Bag-of-words 为什么给 "The dog bit the man" 和 "The man bit the dog" 相同表示？** → **A**：It **ignores word order**（只数词频，不管顺序）。
- 排除：B 去停用词不是 BoW 定义；C dense embedding 是 Word2Vec；D 只数共有词更不是。

**3. Top-p = 0.6，概率 visualize 0.40 / see 0.25 / quickly 0.20 / create 0.15，能采哪些？** → **D**：visualize, see and quickly（0.40 + 0.25 = 0.65 ≥ 0.6，**恰好超线即停**）。
- 算法：按概率从大到小累积，**取到累积 ≥ p 为止**（含使累计跨线的那个 token）。

**4. LLM-as-a-judge 的已知局限？** → **D**：It may **prefer longer answers**, even when they contain factual errors.
- 局限全家桶：偏爱长答案、偏爱自家模型输出、偏爱排第一的答案、同一输入打分可能不同、与人工判断相关性弱。

**5. 浏览器 agent 能看网页、能点击打字滚动——点击打字滚动是它的？** → **B**：**Action space**（能做什么）；能看到网页内容才是 observation space。

<div class="exam-card">
<p>样卷单选的考点分布：WK4 学习率 ×1、WK6 BoW ×1、WK7 top-p 计算 ×1、WK8 LLM judge 局限 ×1、WK11 action space ×1——全是各讲 ★★★ 点，没有偏题。</p>
</div>

## Section III · 简答题

### 样题 1（5 分）：SFT of LLMs

**1) Explain SFT: training data, training method, and the resulting model.**
**2) Why does an LLM still need RLHF after SFT?**

<details><summary>标准答案（注意三段式结构）</summary>

**1)** **Data**: a smaller (several thousands), hand-made dataset of **prompt–completion pairs**. **Method**: supervised learning; the pre-trained model is further trained to produce the given response for each prompt. **Resulting model**: an **instruction-tuned model** that can follow instructions and answer questions.

**2)** After SFT, the model may still behave badly — for example by giving **harmful, untruthful or unhelpful** answers. RLHF further fine-tunes the LLM to align it with **human preferences, values and safety guidelines**.

</details>

<div class="mem-card">
<p>80 词模板：Data（什么数据：几千条人工 prompt–completion 对）→ Method（什么方法：supervised learning 继续训练）→ Result（得到什么：instruction-tuned model）。第二问答"还差什么"：SFT 只教了<b>会回答</b>，没教<b>答得好/安全</b>，RLHF 用人类排序 + reward model 对齐偏好与安全。</p>
</div>

### 样题 2（5 分）：CNNs

**1) Give two reasons why a CNN is better suited to image data than a fully connected neural network.**
**2) A 3×3 filter is applied to the 3×3 patch below. Calculate the output value at this position, and explain what a higher output value means.**

```
Patch          Filter
2 0 1          1 0 1
0 3 0          0 1 0
1 0 2          1 0 1
```

<details><summary>标准答案</summary>

**1)** 任两条：
- **Fewer parameters** — flattening a large image and connecting every pixel to every neuron needs a huge number of weights, while a CNN neuron only sees a small patch.
- **Spatial relationships** — flattening loses the relationships between neighboring pixels; convolution keeps the local structure.
- **Shared weights** — the same pattern (e.g., a beak) can appear anywhere in the image; one filter uses the same weights at every position, so the pattern is learned once.

**2)** Multiply corresponding entries and sum: 2×1 + 0×0 + 1×1 + 0×0 + 3×1 + 0×0 + 1×1 + 0×0 + 2×1 = **9**. A higher value means the patch matches **the pattern the filter detects more strongly**.

</details>

## Section IV · 应用分析题

### 样题 1（10 分）：Predicting House Prices

> 8000 条历史成交建两个线性回归模型。
> Model A：2 个特征，Train R²=0.65，Test R²=0.62。
> Model B：5 个特征，Train R²=0.85，Test R²=0.55。

**1) 推荐哪个部署？（4 分）**
**2) Test R² = −0.20 意味着什么？（2 分）**
**3) 先用 8000 户的平均年龄填充缺失值、再划分 train/test，出了什么问题？怎么修？（4 分）**

<details><summary>标准答案</summary>

**1) Model A.** Its Test R² (0.62) is higher than Model B's (0.55), so it predicts unseen houses better. Model B **overfits**: its Train R² is far above its Test R².

**2)** On the test houses, the model's squared errors are **larger than those from simply predicting the average price for every house**（SSE > SST——还不如直接猜均值）。

**3) Data leakage**：the average was computed **with the test houses**, so test information leaks into training and the Test R² looks better than it really is. **Fix**: split first, compute the average age from the **training set only**, and use it to fill the missing values in **both** sets.

</details>

<div class="trap-card">
<p>本题三大采分词：<b>Test R² 选模型</b>（永远看 test 不看 train）、<b>negative R² = 不如猜均值</b>（SSE &gt; SST）、<b>先 split 再 fit 预处理</b>（imputation 的均值只能来自训练集）。填充值用了测试集信息 = 数据泄漏，Test R² 虚高。</p>
</div>

### 样题 2（10 分）：Summarizing Research Papers with an LLM

> 大学要用预训练 LLM 给论文写摘要，已有 2000 篇"论文 + 人工摘要"对。

**1) 两条不同的用法来改进摘要。（4 分）**
**2) 上线前选哪种评测：computation / human / LLM-as-a-judge？说明理由。（3 分）+ 该法的一个局限及缓解办法。（3 分）**

<details><summary>标准答案</summary>

**1)** ① **Few-shot prompting** — put a few paper–abstract pairs in the prompt as examples. ② **Supervised fine-tuning** — further train the LLM on the 2,000 pairs.

**2) i.** 例：**LLM-as-a-judge** — summaries are open-ended with no single correct answer, and an LLM judge can score many summaries **quickly and cheaply** on criteria such as faithfulness and coverage.（也接受：human evaluation — more reliable but expensive and slow。）

**ii.** The judge may **prefer longer answers or answers from its own model**, and the same judge can give **different scores on the same input**. To reduce this: use a judge model **from a different company**, **combine several judges** by average or majority vote, and **check the judge against a small set of human ratings**.

</details>

## 从样卷反推的备考优先级

1. **计算题锁分**：卷积手算（WK12）、top-p 截取（WK7）、Precision/Recall 按数字算（WK3）——送分题不能丢
2. **概念辨析题**：BoW vs embedding、action vs observation space、retrieval vs generation failure、SFT vs RLHF——背"区别一句话"
3. **场景应用题**：选模型看 Test R²、data leakage 修复、评测方法三选一给理由——套模板：结论 → 理由（两条）→ 局限+缓解
4. **判断题**：警惕绝对化词；考过的"F 题"都带 always/only/without a limit/preserves