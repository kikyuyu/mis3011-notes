# WK10 · AI Workflow Design：把 LLM 编排成可靠的生产线

> 对应课件：`MIS3011_26WK10_AI Workflow Design.pdf`（47 页）
> 关键词：AI workflow、prompt chaining、routing、parallelization、reflection、workflow vs agent vs hybrid

## 1. 为什么需要 Workflow：一条报告的三种做法

场景：经理要一份"AI 如何帮助餐饮连锁"的报告，明早 9 点交。三种做法对比（考试可能换场景重考）：

| | #1 One Long Prompt | #2 Multi-step Workflow | #3 Agent |
|---|---|---|---|
| **谁决定步骤** | 你，写在 prompt 里 | 你，画在画布上 | 模型，运行时自己定 |
| **谁执行每步** | 模型 | 模型 + 代码 | 模型 + 工具 |
| **下次还一样吗** | 无保证（两次运行走不同路径） | 是（固定步骤） | 不一定 |
| **典型表现** | 自己加戏：多搜一轮、自造 to-do | 6 次搜索并行 → 检查 → 4 个 LLM 步骤，≈43s | 自己规划 5 轮搜索，自己决定何时停 |

**One long prompt 的两大毛病**：① **Non-deterministic**——同样 prompt 两次运行路径不同；② **Not always followed**——让它搜一次，它搜了两次；要求一条搜索，它自己加新主题。**Workflow 用代码把每步固定下来**：same steps every trial, you can check and fix each step。

<div class="mem-card">
<p>Workflow 定义：an AI system where <b>augmented LLMs are orchestrated through pre-defined paths</b>. 建之前你必须对步骤有清晰的预想（a clear view of the steps before you build）。</p>
</div>

**为什么 workflow 值得（Why AI Workflow）**：① **Better results**——a weaker model in a workflow can beat a stronger model on its own；② **More control**——每步可单独检查、修复。

**Augmented LLM**（workflow 的基本积木）：LLM + retrieval / tools / memory，WK7–WK9 学的就是给 LLM 加的这些"外挂"。

## 2. ★★★ 四种 Workflow 设计模式

四种模式对应四种控制流：**sequence（chaining）、if（routing）、parallel（parallelization）、loop（reflection）**——判断题爱考"哪个模式对应哪种控制流/哪个场景该用哪个"。

### 2.1 Prompt Chaining（顺序链）

任务拆成一串步骤，前一步的输出是后一步的输入。

<svg viewBox="0 0 640 110" style="max-width:680px;background:#0d1226;border-radius:10px">
  <rect x="20" y="35" width="100" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="70" y="61" fill="#dbe4f5" font-size="13" text-anchor="middle">SCRAPE</text>
  <polygon points="128,57 118,51 118,63" fill="#4f8cff"/>
  <rect x="136" y="35" width="110" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="191" y="61" fill="#dbe4f5" font-size="13" text-anchor="middle">SUMMARIZE</text>
  <polygon points="254,57 244,51 244,63" fill="#4f8cff"/>
  <rect x="262" y="35" width="110" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="317" y="61" fill="#dbe4f5" font-size="13" text-anchor="middle">EXTRACT</text>
  <polygon points="380,57 370,51 370,63" fill="#4f8cff"/>
  <rect x="388" y="35" width="100" height="44" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="438" y="61" fill="#dbe4f5" font-size="13" text-anchor="middle">OUTPUT</text>
  <text x="520" y="45" fill="#8b98b8" font-size="12">例：新闻 URL →</text>
  <text x="520" y="63" fill="#8b98b8" font-size="12">正文 → 摘要 → 人名日期</text>
</svg>

- **Gains**：每步可检查（check each step）；单独修某一步；中间步骤 prompt 简单
- **Costs**：多次顺序调用 → **latency 增加**；前一步出错会污染后面
- **Gates 是关键**：中间加一个 check（如"搜索结果少于 3 条可用就停止"），bad result 提前拦截

### 2.2 Routing（分类路由）

先 classify 输入，再送进**预先定义好的某一条分支**（if 控制流）。

<svg viewBox="0 0 640 190" style="max-width:680px;background:#0d1226;border-radius:10px">
  <rect x="20" y="72" width="90" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="65" y="98" fill="#dbe4f5" font-size="13" text-anchor="middle">INPUT</text>
  <line x1="110" y1="94" x2="160" y2="94" stroke="#4f8cff" stroke-width="2"/>
  <polygon points="160,94 150,88 150,100" fill="#4f8cff"/>
  <rect x="166" y="72" width="100" height="44" rx="8" fill="#141b33" stroke="#f2c56c"/>
  <text x="216" y="98" fill="#dbe4f5" font-size="13" text-anchor="middle">Classify</text>
  <line x1="266" y1="80" x2="340" y2="30" stroke="#6dd9a4" stroke-width="2"/>
  <line x1="266" y1="94" x2="340" y2="94" stroke="#6dd9a4" stroke-width="2"/>
  <line x1="266" y1="108" x2="340" y2="158" stroke="#6dd9a4" stroke-width="2"/>
  <rect x="344" y="10" width="150" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="419" y="35" fill="#dbe4f5" font-size="12" text-anchor="middle">Path 1 · 售后专链</text>
  <rect x="344" y="74" width="150" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="419" y="99" fill="#dbe4f5" font-size="12" text-anchor="middle">Path 2 · 使用教程</text>
  <rect x="344" y="138" width="150" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="419" y="163" fill="#dbe4f5" font-size="12" text-anchor="middle">Path 3 · fallback 兜底</text>
  <text x="530" y="45" fill="#8b98b8" font-size="12">每条分支一套</text>
  <text x="530" y="63" fill="#8b98b8" font-size="12">focused prompt</text>
</svg>

- **Gains**：每个输入走定制路径、专门的 prompt（a focused prompt per path）
- **Costs**：**一个 routing 判错，整个请求送进错误的分支**（a wrong routing decision sends the request to the wrong branch）——判断题高频
- **Router 的两种建法**（对比）：

| | LLM-based Router | Rule-based Router |
|---|---|---|
| 做法 | LLM 读输入输出 label | 关键词 / If-else |
| 例子 | Dify Question Classifier 节点 | Dify If-else 节点 |
| 优点 | 任意措辞都能归类（any wording） | 快、确定性高 |
| 缺点 | 慢、可能 mislabel | 不灵活 |

经典降本场景（p25）：简单问题走 1 credit 的小模型、难问题走 15 credit 的大模型——**routing 优化 performance, cost and speed**。

### 2.3 Parallelization（并行化）

多个 LLM 调用/工具**同时**跑，再合并结果。两个子模式（选择/判断必考）：

| 子模式 | 做法 | 例子 |
|---|---|---|
| **Sectioning** | 不同子任务分给不同调用，各干一段，**同时**开跑再合并 | 公司调研：新闻、股价、社交舆情三路同时搜，合并 findings |
| **Voting** | **同一个任务**给多个调用，按预定规则（多数/平均）合并判断 | 三个 judge 并行打分，code node 合并结果 |

<svg viewBox="0 0 640 150" style="max-width:680px;background:#0d1226;border-radius:10px">
  <rect x="20" y="53" width="80" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="60" y="79" fill="#dbe4f5" font-size="13" text-anchor="middle">Task</text>
  <line x1="100" y1="60" x2="170" y2="30" stroke="#6dd9a4" stroke-width="2"/>
  <line x1="100" y1="75" x2="170" y2="75" stroke="#6dd9a4" stroke-width="2"/>
  <line x1="100" y1="90" x2="170" y2="120" stroke="#6dd9a4" stroke-width="2"/>
  <rect x="174" y="10" width="120" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="234" y="34" fill="#dbe4f5" font-size="12" text-anchor="middle">LLM 调用 1</text>
  <rect x="174" y="55" width="120" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="234" y="79" fill="#dbe4f5" font-size="12" text-anchor="middle">LLM 调用 2</text>
  <rect x="174" y="100" width="120" height="40" rx="8" fill="#141b33" stroke="#6dd9a4"/>
  <text x="234" y="124" fill="#dbe4f5" font-size="12" text-anchor="middle">LLM 调用 3</text>
  <line x1="294" y1="60" x2="360" y2="75" stroke="#f2c56c" stroke-width="2"/>
  <line x1="294" y1="75" x2="360" y2="75" stroke="#f2c56c" stroke-width="2"/>
  <line x1="294" y1="120" x2="360" y2="90" stroke="#f2c56c" stroke-width="2"/>
  <polygon points="360,82 350,76 350,88" fill="#f2c56c"/>
  <rect x="366" y="55" width="90" height="44" rx="8" fill="#141b33" stroke="#f2c56c"/>
  <text x="411" y="81" fill="#dbe4f5" font-size="12" text-anchor="middle">Merge / Vote</text>
  <line x1="456" y1="77" x2="506" y2="77" stroke="#4f8cff" stroke-width="2"/>
  <polygon points="506,77 496,71 496,83" fill="#4f8cff"/>
  <rect x="512" y="55" width="100" height="44" rx="8" fill="#141b33" stroke="#4f8cff"/>
  <text x="562" y="81" fill="#dbe4f5" font-size="12" text-anchor="middle">OUTPUT</text>
</svg>

### 2.4 Reflection（反思迭代，loop 控制流）

生成 → 评估 → 按反馈修改 → 再评估，**直到通过或达到轮数上限**。

```mermaid
graph LR
A[Generate 生成草稿] --> B[Evaluate 评估器检查]
B -->|Pass 通过| C[OUTPUT]
B -->|Fail 未过 + 有剩余轮数| A
B -->|达到 round limit| C
```

- **三要素**：generator（写）、evaluator（按 criteria 检查并给 feedback）、**stop rule（pass 或轮数上限，二者先到为准）**
- 例子：代码生成器——LLM 写代码 → 另一个 LLM review，说 "PERFECT" 就退出 → 否则 refine 再来
- 常见 feedback 维度：writing 看 flow/tone/clarity；summarization 看 key points 是否缺失

<div class="trap-card">
<p>① Reflection <b>不是无限循环</b>——stop when the result passes <b>or the round limit is reached</b>（样卷判断题原题）。② "Three judges 并行打分" 是 parallelization 的 <b>voting</b>，不是 reflection。③ Routing 的风险是<b>分类错误送错分支</b>，不是步骤串行变慢（那是 chaining 的 cost）。</p>
</div>

## 3. ★★★ Workflow vs Agent vs Hybrid

**Workflow 缺什么**：当"下一步只能由上一步的结果在运行时决定"（each next step can only be decided at runtime, from the last result），你就画不出固定流程图——这是 agent 的地盘。

| | Workflow | Agent |
|---|---|---|
| **Control flow** | **Your code decides**（你写死在画布上） | **The model decides**（运行时看 observation 定） |
| **Steps** | Fixed, bounded | Varies at runtime：5、10、50 步都有可能 |
| **Predictability** | High（→ flexibility 低） | Low（→ flexibility 高） |
| **适用** | 路径清晰、稳定 | 模糊、例外多的任务 |
| **成本可控性** | 步骤、花费、失败模式可预测可测 | 每步成本和时间不可预知 |

**选择口诀**（Anthropic）："Find the simplest solution possible, and only increase complexity when needed."——**Start with a workflow**：路径清晰稳定就用 workflow；步骤取决于上一个结果、无法预先画出时才上 agent。

**Hybrid 两种形态**（判断题/选择题素材）：

- **Workflow outside, agent inside**：固定流程里某一步不确定性高 → 交给 agent 干。例：字段检查 → (Clear?) → 固定链 / 交给 agent（带 LLM + tools 自主搜）
- **Agent outside, workflow inside**：agent 把一个**固定 workflow 当工具调用**。例：用户问"晚上 10:30 还开着、卖西餐的店有哪些" → orchestrator agent 调一个写好的店铺查询 workflow 作为 tool

<div class="mem-card">
<p>谁决定下一步？<b>You, on the canvas → workflow；the model, in the loop → agent。</b>四种模式 = 四种控制流：chaining=sequence、routing=if、parallelization=parallel、reflection=loop。</p>
</div>

## 4. 三种"报告做法"的回扣（应用题模板）

考试若给场景问"该用 one long prompt / workflow / agent 哪种"：

1. 步骤固定、要求每次一致、要可测可控 → **workflow**（甚至先拆步骤再选四种模式之一：顺序用 chaining、分类分流用 routing、独立子任务同时跑用 parallelization、要质量迭代用 reflection）
2. 目标明确但路径无法预先知道、每步取决于上一步结果 → **agent**
3. 只想快速 demo、步骤少且允许不稳定 → one long prompt 也行（但要接受 non-deterministic）

<div class="exam-card">
<p>2026 Fall 复习指南标注：四种 workflow patterns（★★★）、control flow 归属（★★★）、hybrid designs（★★★）均为核心考点；样卷判断题已考"Reflection 是否无限循环""同一个任务多调用并行是 sectioning 还是 voting"。</p>
</div>

## 5. 自测题

**判断题**
1. Reflection 模式中 generator 和 evaluator 必须无限循环直到答案完美。( )
2. 在 parallelization 的 voting 模式中，各个 LLM 调用处理的是同一个任务。( )
3. Routing 模式的优点是每一步的延迟比 chaining 更低。( )
4. 在 hybrid 设计中，agent 可以把一个固定 workflow 当作工具来调用。( )

**选择题**
5. "把客服问题分为售后/教程/其他三类，分别走不同处理流程"属于哪种 pattern？A. Chaining B. Routing C. Voting D. Reflection
6. Workflow 与 Agent 的根本区别在于？A. 用的模型不同 B. 谁决定控制流（代码 or 模型） C. agent 不能用工具 D. workflow 不能调 LLM

**简答（≤80 词）**
7. 你的经理说"上周销量跌了 20%，查清原因"。为什么这个任务不适合固定 workflow？你该选 workflow、agent 还是 hybrid？说明理由。

<details><summary>参考答案</summary>

1. F（有 round limit，pass 或达到上限即停） 2. T 3. F（routing 的 cost 是可能 misroute；延迟不是它的卖点） 4. T
5. B 6. B
7. 参考：不适合 workflow，因为调查路径无法预先确定——每一步取决于上一步的发现（each next step depends on the last result），属于 agent 的控制流（the model decides at runtime）。选 agent（或 hybrid：固定环节如取数用 workflow，自由调查部分交给 agent）。

</details>
