# WK11 · Unboxing AI Agents：拆解 AI 智能体

> 对应课件：`MIS3011_26WK11_Unboxing AI Agents.pdf`（62 页）
> 关键词：agent loop、observation/action space、agent harness、context、trajectory、ReAct、skill、progressive disclosure、MCP、enterprise agents

## 1. 从"回答问题"到"完成任务"

| | AI-native Apps（之前的应用） | AI Agents |
|---|---|---|
| 交付物 | Generate one answer | **Deliver a verifiable task result** |
| 轮次 | Single turn or scripted steps | **Multi-step, adaptive**（步数随情况变） |
| 典型 | chatbot、workflow | 订机票、修 bug、下载发票 |

## 2. ★★★ Agent = Loop (LLM + Context + Tools)

智能体三大件，缺一不可：

| 组件 | 角色 | 作用 |
|---|---|---|
| **LLM** | Reasoning engine | understands the goal, plans, and decides the next step |
| **Context** | what it can see now | 当前能看到的一切：任务、历史、memory、工具结果 |
| **Tools** | how it can act | 它能采取的行动方式（搜索、点击、代码……） |

**运行循环**：系统运行模型选定的 action → 环境返回 **observation** → 重复，直到任务完成。Agent 与环境的交互就是不断"看（observation）→ 想（model）→ 做（action）"。

<svg viewBox="0 0 640 200" style="max-width:680px;background:#0d1226;border-radius:10px">
  <circle cx="320" cy="100" r="46" fill="#141b33" stroke="#4f8cff" stroke-width="2"/>
  <text x="320" y="96" fill="#dbe4f5" font-size="13" text-anchor="middle">Agent</text>
  <text x="320" y="114" fill="#8b98b8" font-size="11" text-anchor="middle">LLM + Context + Tools</text>
  <rect x="30" y="70" width="130" height="60" rx="10" fill="#141b33" stroke="#6dd9a4"/>
  <text x="95" y="94" fill="#6dd9a4" font-size="12" text-anchor="middle">Environment</text>
  <text x="95" y="112" fill="#8b98b8" font-size="11" text-anchor="middle">网站 / 终端 / 文件</text>
  <line x1="274" y1="80" x2="160" y2="82" stroke="#f2c56c" stroke-width="2.5"/>
  <polygon points="160,82 172,76 172,88" fill="#f2c56c"/>
  <text x="176" y="70" fill="#f2c56c" font-size="12">Action（行动）</text>
  <line x1="160" y1="120" x2="274" y2="122" stroke="#56ccf2" stroke-width="2.5"/>
  <polygon points="274,122 262,116 262,128" fill="#56ccf2"/>
  <text x="176" y="142" fill="#56ccf2" font-size="12">Observation（观察）</text>
  <text x="470" y="60" fill="#8b98b8" font-size="12">一轮 = action → observation</text>
  <text x="470" y="80" fill="#8b98b8" font-size="12">多轮循环直到任务完成</text>
  <text x="470" y="108" fill="#f2c56c" font-size="12">Round 1: search(深圳→上海)</text>
  <text x="470" y="126" fill="#56ccf2" font-size="12">Obs 1: 航空公司网页</text>
  <text x="470" y="144" fill="#f2c56c" font-size="12">Round 2: compare(…)</text>
  <text x="470" y="162" fill="#56ccf2" font-size="12">Obs 2: 价格时刻表</text>
</svg>

### ★★★ Observation Space 与 Action Space

样卷选择题原题（"浏览器 agent 能看网页、能点击打字滚动——点击打字滚动是它的什么？"→ **Action space**）：

- **Observation space** = everything the agent can see → 进入 model context 的信息（网页内容、屏幕、数据库……）
- **Action space** = what its tools allow it to do（click, type, scroll, run code, send message……）

| Agent 例子 | Context（看到什么） | Tools（能做什么） |
|---|---|---|
| Coding agent (Cursor) | 需求、代码库、终端 | search、edit files、run commands |
| Search agent (Deep Research) | 网页、数据库、本地文件 | Search、browser |
| Computer-use agent (Browser Use) | 屏幕、网页、文件 | Click、type、scroll |

这些系统的共性：**open-ended action space**（命令、代码、消息，不是几个固定按钮）+ **internal reasoning**（agent 先规划再行动）。

## 3. ★★★ Agent = Model + Harness

光有一个"Model-Context-Tools"循环**不足以做出可靠的产品**。Agent harness = agent 系统内部的 **execution and governance layer**（执行与治理层）。

**职责划分（判断题高频）**：The model **chooses a step**; the harness **determines whether and how it runs**（模型选步，harness 决定这步是否执行、如何执行）。

Harness 在循环里干六件事：

```mermaid
graph LR
A[Build context 构建上下文] --> B[Model decides LLM 选步]
B --> C[Constrain 约束权限]
C --> D[Act 执行动作]
D --> E[Verify 验证结果]
E -->|失败| F[Recover 重试/回滚/交给人]
F --> A
E -->|成功| G[继续 / 完成任务]
```

- **Verification & recovery**：检查 action 的**实际结果**（不是模型说它成功了）；失败时 retry within limits、roll back 或 hand off to a person；**circuit breaker**（熔断器）在反复失败时切断循环
- 其他职责：process state management（跟踪当前执行到哪步）、multi-layer context management（上下文管理）、governance enforcement（治理执行）

<div class="mem-card">
<p>两个公式：<b>Agent = Loop (LLM + Context + Tools)</b>；<b>Agent = Model + Harness</b>。前者是"怎么转"，后者是"怎么管"。模型负责聪明，harness 负责可靠。</p>
</div>

## 4. Context：智能体的工作集

### 4.1 一次模型请求的五个组成部分（4 个 message roles + tools 字段）

| Role | 谁写的 | 机票 agent 中的内容 |
|---|---|---|
| **system** | 开发者 | "You are a travel assistant…" |
| **user** | 用户 | "Book me a flight to Shanghai next Wednesday." |
| **assistant** | 模型自己 | 模型的回复，或它发起的 tool calls |
| **tool** | 工具 | 工具返回的结果 |
| **tools 字段**（单独传） | 开发者 | 工具定义，如 get_weather()、get_current_time() |

<div class="trap-card">
<p>tool definitions <b>不是 message</b>——它们放在单独的 tools 字段里传给模型（判断题可能改"system message 里列出工具定义"让你判错）。</p>
</div>

### 4.2 ★★★ Static Prefix + Trajectory

每次请求都带两部分：

- **Static prefix**：每次调用都一样——system prompt、工具定义、任务说明
- **Trajectory**：**the sequence of requests, actions and observations，随轮次不断增长**（assistant 消息、tool call、tool result 一条接一条）。harness 把相关历史放进上下文，下一次调用才能用上一步的结果

<svg viewBox="0 0 660 180" style="max-width:700px;background:#0d1226;border-radius:10px">
  <rect x="16" y="16" width="120" height="148" rx="10" fill="#141b33" stroke="#2a3454"/>
  <text x="76" y="40" fill="#62d4f5" font-size="12" text-anchor="middle">Static Prefix</text>
  <text x="76" y="62" fill="#8b98b8" font-size="11" text-anchor="middle">system prompt</text>
  <text x="76" y="80" fill="#8b98b8" font-size="11" text-anchor="middle">tools 定义</text>
  <text x="76" y="98" fill="#8b98b8" font-size="11" text-anchor="middle">任务说明</text>
  <text x="76" y="124" fill="#8b98b8" font-size="11" text-anchor="middle">每次调用都一样</text>
  <rect x="150" y="16" width="494" height="148" rx="10" fill="#141b33" stroke="#4f8cff"/>
  <text x="397" y="40" fill="#62d4f5" font-size="12" text-anchor="middle">Trajectory（每轮增长）</text>
  <rect x="170" y="52" width="210" height="26" rx="6" fill="#1a2340"/>
  <text x="180" y="70" fill="#f2c56c" font-size="11">Round 1 · Reason → search(SZ→SH)</text>
  <rect x="400" y="52" width="230" height="26" rx="6" fill="#1a2340"/>
  <text x="410" y="70" fill="#56ccf2" font-size="11">Obs 1: 航班列表网页</text>
  <rect x="170" y="86" width="210" height="26" rx="6" fill="#1a2340"/>
  <text x="180" y="104" fill="#f2c56c" font-size="11">Round 2 · Reason → calculator(总价)</text>
  <rect x="400" y="86" width="230" height="26" rx="6" fill="#1a2340"/>
  <text x="410" y="104" fill="#56ccf2" font-size="11">Obs 2: 计算结果</text>
  <text x="397" y="146" fill="#8b98b8" font-size="11">请求、行动、观察的序列 → 供下一轮使用</text>
</svg>

### 4.3 ★★★ 改变 Agent 行为的三种方式

目标："agent 别再订有中转的航班"——三种改法对比（简答/判断必考）：

| 方式 | 作用范围 | 速度/成本 | 可逆性 |
|---|---|---|---|
| **Context / instruction** | 只影响**当前任务**（"No layovers, please"） | 快、便宜 | 易撤销 |
| **Memory / skill**（存入 user memory 或 skill 文件） | 影响**未来任务** | 快、便宜 | 易撤销 |
| **Fine-tuning**（改模型参数） | 改变模型本身 | **慢、贵** | **难撤销** |

**Context and memory are fast, cheap and easy to undo; fine-tuning is slow, costly and hard to undo.**

## 5. ★★★ ReAct：Reason + Act

一种流行的 agent prompting 框架，把 LLM 的推理能力与行动能力结合：**Reason about the next step → take an Action → use the Observation to decide what follows**。

**课件例题（汇率题，可能换数字重考）**：Q1 2.5M USD、Q2 2.1M EUR、Q3 1.8M GBP、Q4 380M JPY，求以 USD 计的 total 和 quarterly average：

- Round 1：Reason 判断需要汇率 → Action 查三种汇率 → Observation 拿到汇率
- Round 2：Reason 组织计算 → Action 调 calculator → Observation 得到结果
- **要点：ReAct 是"边想边做"，不是一次性规划完**；工具按序调用（先查汇率、再计算），上一步 observation 决定下一步

## 6. Agent Skills 与渐进式披露

**Skill** = a reusable set of instructions, scripts and resources，把"一个人脑子里的判断"（先查什么、什么叫好、何时升级）写成可复用文件。system prompt 会越来越长，skill 把程序性知识、公司/团队/用户特定内容外置。

**Progressive Disclosure（渐进式披露）三层**（选择题素材）：

1. **Metadata 层**：只加载 name + description（占用 context 最少）
2. **Instructions 层**：相关时才加载完整 instructions
3. **Resources 层**：需要时再加载额外文件（如 pdf skill 附带的模板）

Skill 里还可以包含**代码**——代码是 deterministic 的，workflow 因此 consistent and repeatable。

<div class="trap-card">
<p>第三方 skill 有安全风险：课件案例 341 个 ClawHub skills 是恶意的（伪装成加密钱包、交易机器人，带假的 "Prerequisites" 步骤诱导安装）。安装前要看来源——official repos 最可信，装前审查内容。</p>
</div>

## 7. ★★★ MCP（Model Context Protocol）

**要解决的问题**：每个 agent 框架各自定义工具，互不兼容。**MCP = one open standard between AI apps and tool/data sources**（AI 应用与工具/数据源之间的一个开放标准）。

- **MCP client**：inside the AI app；finds servers, connects, sends requests
- **MCP server**：offers capabilities；runs them and returns results

**★★★ MCP Server 提供三类服务**（样卷判断题："An MCP server can only offer tools" → **F**）：

| 服务 | 内容 | 例子 |
|---|---|---|
| **Tools** | actions the model can take（模型可执行的动作） | book_seat、send_email |
| **Resources** | data the app can only **read**（只读数据） | 文件、数据库记录 |
| **Prompt templates** | reusable prompt templates（可复用提示模板） | 预设的分析流程 |

## 8. 企业级 Agent 与企业应用

- **Enterprise agents（信永中和会计师事务所案例）**：员工描述需求，不再自己挑 agent——**a manager agent identifies the request, routes it to a specialist or divides independent work among specialists, then combines their results**
- 多步任务：manager 把任务拆开，分给 specialist agents **并行**处理，再合并结果（parallelization）
- **Personal agents**（Grok Bot、Meta Muse 等）：模型 + harness，跑在云电脑上，你离开后仍继续工作

<div class="exam-card">
<p>复习指南 ★★★：agent loop、observation/action space、ReAct、harness 职责、trajectory、三种行为改法、MCP 三类服务。样卷已考：action space 定义、MCP server "only tools" 假命题。</p>
</div>

## 9. 自测题

**判断题**
1. Agent 的 harness 负责为下一步做出决策，模型负责执行动作。( )
2. 改变 agent 行为时，fine-tuning 比写入 context 更快、更便宜、更容易撤销。( )
3. MCP server 可以向 client 提供 tools、resources 和 prompt templates 三类服务。( )
4. Trajectory 指的是 agent 运行过程中请求、行动与观察的序列，且会随轮次增长。( )

**选择题**
5. 浏览器 agent 能阅读网页内容，也能点击、输入、滚动。"点击、输入、滚动"构成它的：A. Observation space B. Action space C. Static prefix D. Trajectory
6. 渐进式披露（progressive disclosure）第一层加载的是：A. 全部代码 B. name + description C. 所有资源文件 D. 完整 instructions

**简答（≤80 词）**
7. 解释 agent 的 model 与 harness 的分工。为什么只说 "Agent = LLM + Context + Tools" 不足以构建可靠的 agent 产品？

<details><summary>参考答案</summary>

1. F（反过来：model chooses a step；harness determines whether and how it runs） 2. F（context/memory 快、便宜、易撤销；fine-tuning 慢、贵、难撤销） 3. T 4. T
5. B 6. B
7. 参考：model 负责理解目标、推理并选择下一步行动；harness 是执行与治理层，决定该步是否及如何运行——构建上下文、约束权限、执行、验证结果、失败时重试/回滚/交人（含 circuit breaker）。只有循环没有治理，动作结果无人验证、权限无人约束，产品不可靠。

</details>
