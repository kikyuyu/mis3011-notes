# MIS3011 从零开始学习站

> Advanced AI for Business: From Theories to Applications · CUHK-SZ · Fall 2026 · Instructor: Yutong Guo

本站把 MIS3011 全部考试范围 lecture（**WK1–4、WK6–12**，共 11 讲）的知识点重新梳理为 **主题模块**：专业术语与关键解释保留英文，详细讲解用中文；每个算法配图示与读图指南；每讲附 ⚠️ 陷阱卡片与 📝 自测题。已对照老师发布的 **Exam Review Guide（★★★ 标注）** 与 **Sample Exam（样卷）** 全面更新。目标是：**不考 coding、不考繁琐计算，专攻概念理解、读图与小计算**。

---

## 📝 期末考试情报（2026 Fall，来自 WK12 复习课）

| 项目 | 内容 |
|---|---|
| 时间 | **12 月 15 日（周二）15:30–17:00** · TA-302 |
| 形式 | closed-book、纸笔，禁电子设备 |
| 范围 | WK1–4 + WK6–12 课堂课件；**WK5 嘉宾讲座、Lab、self-study 不考** |
| 题型 | 判断 12×1.5=18 / 单选 12×3=36 / 简答 3 题 15 / 应用分析 3 题 31 |
| 注意 | 简答与应用分析**每个小问 ≤ 80 词**；复习以 Review Guide 的 ★★★ 为核心 |

<div class="exam-card">
<p>老师的原话：Scope 以 Review Guide 为准（★★★ = core points）。题型与分值与 Sample Exam 一致。考前请把「📝 样卷实战」的每一题都做一遍。</p>
</div>

---

## 📚 课程主题导航

按知识主题组织（不按讲次），点击卡片进入学习。每页左侧有小节导航，可精确定位每个知识点。

<div class="topic-grid">
<a class="topic-card" href="#/modules/wk1-overview">
<div class="tc-emoji">🏠</div>
<div class="tc-title">WK1 · AI 导论</div>
<div class="tc-sub">四种学习方式、task-specific vs foundation model、模型到系统</div>
<span class="tc-tag">概念铺垫</span>
</a>
<a class="topic-card" href="#/modules/wk2-foundations">
<div class="tc-emoji">🧱</div>
<div class="tc-title">WK2 · AI 系统基础</div>
<div class="tc-sub">生命周期六阶段、数据收集与标注、feature extraction/transformation</div>
<span class="tc-tag">框架思维</span>
</a>
<a class="topic-card" href="#/modules/wk3-decision-ai">
<div class="tc-emoji">🎯</div>
<div class="tc-title">WK3 · Decision AI</div>
<div class="tc-sub">R²、Logistic、阈值、Confusion Matrix、Precision/Recall、Data Leakage</div>
<span class="tc-tag">★★★ 密集</span>
</a>
<a class="topic-card" href="#/modules/wk4-neural-networks">
<div class="tc-emoji">🧠</div>
<div class="tc-title">WK4 · 神经网络与深度学习</div>
<div class="tc-sub">Activation、Forward/Backpropagation、Learning Rate、Overfitting</div>
<span class="tc-tag">核心模块</span>
</a>
<a class="topic-card" href="#/modules/wk6-language-ai-1">
<div class="tc-emoji">📝</div>
<div class="tc-title">WK6 · Language AI (1)</div>
<div class="tc-sub">BoW、Word2Vec、RNN、Self-attention、Encoder vs Decoder</div>
<span class="tc-tag">图示密集</span>
</a>
<a class="topic-card" href="#/modules/wk7-language-ai-2">
<div class="tc-emoji">🤖</div>
<div class="tc-title">WK7 · Language AI (2)</div>
<div class="tc-sub">Masked Attention、Sampling 四法、Pre-training→SFT→RLHF</div>
<span class="tc-tag">核心模块</span>
</a>
<a class="topic-card" href="#/modules/wk8-building-llm-systems">
<div class="tc-emoji">🛠️</div>
<div class="tc-title">WK8 · Selecting & Evaluating LLMs</div>
<div class="tc-sub">Benchmark 局限、评测三方法、Prompt 工程四板斧</div>
<span class="tc-tag">工程思维</span>
</a>
<a class="topic-card" href="#/modules/wk9-grounding-llms">
<div class="tc-emoji">🔎</div>
<div class="tc-title">WK9 · Grounding LLMs</div>
<div class="tc-sub">Tool calling、RAG 全流程、Retrieval vs Generation failure</div>
<span class="tc-tag">热点必考</span>
</a>
<a class="topic-card" href="#/modules/wk10-workflow">
<div class="tc-emoji">🔀</div>
<div class="tc-title">WK10 · AI Workflow Design</div>
<div class="tc-sub">Chaining / Routing / Parallelization / Reflection + Workflow vs Agent</div>
<span class="tc-tag">★★★ 密集</span>
</a>
<a class="topic-card" href="#/modules/wk11-agents">
<div class="tc-emoji">🕹️</div>
<div class="tc-title">WK11 · Unboxing AI Agents</div>
<div class="tc-sub">Agent loop、Harness、ReAct、Skill、MCP 三类服务</div>
<span class="tc-tag">新考点</span>
</a>
<a class="topic-card" href="#/modules/wk12-vision-multimodal">
<div class="tc-emoji">👁️</div>
<div class="tc-title">WK12 · 视觉与多模态</div>
<div class="tc-sub">卷积手算、Pooling、三任务、Multimodal 两条路线</div>
<span class="tc-tag">计算题出处</span>
</a>
<a class="topic-card" href="#/modules/sample-exam">
<div class="tc-emoji">📝</div>
<div class="tc-title">📝 样卷实战</div>
<div class="tc-sub">Sample Exam 逐题精讲：标准答案 + 踩分点 + 80 词模板</div>
<span class="tc-tag">必做一遍</span>
</a>
<a class="topic-card" href="#/modules/exam-sprint">
<div class="tc-emoji">⚡</div>
<div class="tc-title">考前冲刺</div>
<div class="tc-sub">50 条陷阱总表 + ★★★ 核心清单 44 条 + 易混概念 + 读图模板</div>
<span class="tc-tag">考前 1 天必看</span>
</a>
</div>

---

## 🧭 如何使用本站考高分

**学习路径**

- 第 1 遍：按模块顺序读讲解，重点看 **⚠️ 陷阱卡片** 和 🔍 读图指南。
- 第 2 遍：做每讲末尾的 📝 自测题（考试风格：判断 / 选择 / 简答）。
- 第 3 遍：做「📝 样卷实战」全部样题，对答案时背 80 词答题模板。
- 考前：过一遍「⚡ 考前冲刺」的 ★★★ 清单（44 条）+ 陷阱总表（50 条）+ 易混概念。

**✍️ 我的标记**

- 选中任意文字 → 弹出工具条 → 选 4 色之一高亮，点击 📝 可附备注（也可之后点高亮补备注）。
- 右下角「✏️ 我的标记」按钮查看全部标记，**按讲次/模块分组**，点击直接跳转到原文位置。
- 标记保存在本机浏览器（localStorage），支持导出 / 导入 JSON 备份。

<div class="exam-card">
<p>本课程理念：Teach Less, Learn More; Slide Less, Build More. 考试不考你写了多少代码，考你是否理解 AI 系统"为什么这样工作、什么时候会失效"。老师最后叮嘱：Cultivate an AI-Native Mindset——"How can AI help me solve this?" 应该是你的第一个问题。</p>
</div>