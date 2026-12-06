# WK12 · Vision and Multimodal AI Systems：视觉与多模态

> 对应课件：`MIS3011_26WK12_Vision and Multimodal AI Systems.pdf`（64 页）
> 关键词：image representation、classification / detection / segmentation、CNN、convolution、filter/kernel、feature map、pooling、multimodal、LMM

## 1. 机器如何"看"一张图

### 1.1 图像的数字表示（会考数字）

- **Grayscale（灰度图）**：每个像素一个强度值，0 = NO INK，255 = FULL INK。MNIST 手写数字：28 × 28 像素 → **784 个数值**
- **RGB（彩色图）**：每个像素三个强度（redness / greenness / blueness）→ 28 × 28 彩色 = **2,352 个数值**（784 × 3）

<div class="mem-card">
<p>数字记忆：<b>28×28 灰度 = 784 个值；28×28 RGB = 2,352 个值</b>（= 784 × 3 通道）。手机照片 4000 × 2252 彩色flatten 后近 2700 万个值——这就是为什么不能用全连接层直接吃原图。</p>
</div>

### 1.2 三类视觉任务（判断题/选择题重灾区）

| 任务 | 输出 | 零售例子（可能换行业重考） |
|---|---|---|
| **Image classification** | 给**整张图**一个标签（a label to the entire image） | 这张图是"货架"还是"仓库" |
| **Object detection** | **定位**每个物体，通常用 bounding boxes | 找出货架上的**每一件商品**位置 |
| **Segmentation** | **像素级**标注区域 | 测量商品占据货架的**面积** |

<svg viewBox="0 0 660 170" style="max-width:700px;background:#0d1226;border-radius:10px">
  <rect x="30" y="30" width="150" height="110" rx="8" fill="#141b33" stroke="#2a3454"/>
  <circle cx="75" cy="65" r="16" fill="none" stroke="#6dd9a4" stroke-width="2"/>
  <circle cx="120" cy="100" r="16" fill="none" stroke="#6dd9a4" stroke-width="2"/>
  <text x="105" y="145" fill="#62d4f5" font-size="12" text-anchor="middle">Classification：整图一个标签</text>
  <rect x="240" y="30" width="150" height="110" rx="8" fill="#141b33" stroke="#2a3454"/>
  <rect x="255" y="45" width="30" height="30" fill="none" stroke="#f2c56c" stroke-width="2"/>
  <rect x="300" y="80" width="34" height="34" fill="none" stroke="#f2c56c" stroke-width="2"/>
  <text x="315" y="145" fill="#62d4f5" font-size="12" text-anchor="middle">Detection：框出每个物体</text>
  <rect x="450" y="30" width="150" height="110" rx="8" fill="#141b33" stroke="#2a3454"/>
  <path d="M460,120 L480,60 L510,75 L540,45 L590,90 L590,130 L460,130 Z" fill="rgba(79,140,255,.4)" stroke="#4f8cff"/>
  <text x="525" y="145" fill="#62d4f5" font-size="12" text-anchor="middle">Segmentation：逐像素分区</text>
</svg>

**从感知到任务**：同样的输入图像，三种任务输出不同粒度——分类是 1 个标签，检测是 N 个框，分割是每像素 1 个类别。

## 2. 为什么用 CNN 而不是全连接网络（FC）

把图像 flatten 后喂进 fully connected neural network 的三个挑战：

1. **Parameter overload（参数爆炸）**：手机照片 4000 × 2252 彩色 ≈ 2700 万个输入，若连接 100 个神经元仅第一层就要**27 亿个权重**
2. **Spatial relationships 丢失**：flatten 把二维结构拉平，**相邻像素的关系被破坏**（样卷判断题原题："Flattening an image preserves spatial relationships" → **F**）
3. **同一个模式要学很多遍**："鸟喙"可能出现在图像任何位置，FC 需要在每个位置各学一次

**CNN 的三个对应解法**（简答题"给两个理由"的标准答案，样卷原题）：

| CNN 特性 | 解决什么 |
|---|---|
| **局部连接**（每个神经元只看一个小 patch） | 参数量大减 + 保留局部结构 |
| **共享权重**（same filter slides across the image，一个滤波器在所有位置用同一组权重） | "beak" 模式只需学一次，出现在哪都能检测 |
| **层级特征**（pixels → edges → patterns → parts → objects） | 逐层组合出越来越抽象的特征 |

<div class="exam-card">
<p>样卷简答原题："Give two reasons why a CNN is better suited to image data than a fully connected neural network." 满分答法（任两条）：① Fewer parameters——CNN 神经元只看小 patch，FC 每个像素连每个神经元权重爆炸；② Spatial relationships——flatten 破坏邻域结构，卷积保留局部结构；③ Shared weights——同一模式（如鸟喙）出现在任何位置，一个 filter 全图共享权重只学一次。</p>
</div>

## 3. ★★★ 卷积运算 Convolution（必考手算）

**Filter（kernel）** = a set of **learnable weights** used to detect a local pattern。同一个 filter 在图像上滑动，每个位置输出**一个值**，所有位置的输出组成一张 **feature map**。

### 3.1 手算步骤（考场流程）

1. filter 对准图像的一个局部 patch
2. **对应位置元素相乘，再全部求和**（element-wise multiply, then sum）
3. filter 向右/向下滑动一格，重复

### 3.2 课件例题：5×5 图像 + 3×3 filter

```
图像 5×5（X 形）   Filter 3×3（十字形）     输出第一行 = [3, 0, 3]，中心 = 5
1 0 0 0 1           1 0 1
0 1 0 1 0           0 1 0            左上 patch: 1·1+0·0+0·1 + 0·0+1·1+0·0 + 0·1+0·0+1·1 = 3
0 0 1 0 0     ⊛     1 0 1            正中 patch: 1·1+0·0+1·1 + 0·0+1·1+0·0 + 1·1+0·0+1·1 = 5
0 1 0 1 0
1 0 0 0 1
```

**输出值大 = 该位置与 filter 检测的模式匹配更强**（higher values indicate stronger pattern match）；不同位置输出相同值 = 相似视觉模式出现在不同位置。

<svg viewBox="0 0 660 200" style="max-width:700px;background:#0d1226;border-radius:10px">
  <text x="30" y="24" fill="#8b98b8" font-size="12">3×3 filter 在 5×5 图像上滑动（只画前两步）</text>
  <g font-size="14" fill="#dbe4f5" text-anchor="middle">
    <rect x="30" y="40" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="45" y="60">1</text>
    <rect x="60" y="40" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="75" y="60">0</text>
    <rect x="90" y="40" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="105" y="60">0</text>
    <rect x="120" y="40" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="135" y="60">0</text>
    <rect x="150" y="40" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="165" y="60">1</text>
    <rect x="30" y="70" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="45" y="90">0</text>
    <rect x="60" y="70" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="75" y="90">1</text>
    <rect x="90" y="70" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="105" y="90">0</text>
    <rect x="120" y="70" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="135" y="90">1</text>
    <rect x="150" y="70" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="165" y="90">0</text>
    <rect x="30" y="100" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="45" y="120">0</text>
    <rect x="60" y="100" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="75" y="120">0</text>
    <rect x="90" y="100" width="30" height="30" fill="#1a2340" stroke="#4f8cff"/><text x="105" y="120">1</text>
    <rect x="120" y="100" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="135" y="120">0</text>
    <rect x="150" y="100" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="165" y="120">0</text>
    <rect x="120" y="130" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="135" y="150">1</text>
    <rect x="150" y="130" width="30" height="30" fill="#141b33" stroke="#2a3454"/><text x="165" y="150">0</text>
  </g>
  <text x="100" y="185" fill="#62d4f5" font-size="11" text-anchor="middle">5×5 image（蓝框 = 当前 patch）</text>
  <text x="230" y="95" fill="#8b98b8" font-size="24">⊛</text>
  <g font-size="14" fill="#dbe4f5" text-anchor="middle">
    <rect x="265" y="55" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="280" y="75">1</text>
    <rect x="295" y="55" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="310" y="75">0</text>
    <rect x="325" y="55" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="340" y="75">1</text>
    <rect x="265" y="85" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="280" y="105">0</text>
    <rect x="295" y="85" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="310" y="105">1</text>
    <rect x="325" y="85" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="340" y="105">0</text>
    <rect x="265" y="115" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="280" y="135">1</text>
    <rect x="295" y="115" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="310" y="135">0</text>
    <rect x="325" y="115" width="30" height="30" fill="#1a2340" stroke="#f2c56c"/><text x="340" y="135">1</text>
  </g>
  <text x="310" y="168" fill="#f2c56c" font-size="11" text-anchor="middle">3×3 filter（可学习权重）</text>
  <text x="395" y="95" fill="#8b98b8" font-size="24">=</text>
  <g font-size="14" fill="#dbe4f5" text-anchor="middle">
    <rect x="430" y="55" width="34" height="34" fill="#141b33" stroke="#6dd9a4"/><text x="447" y="78">·</text>
    <rect x="468" y="55" width="34" height="34" fill="#141b33" stroke="#6dd9a4"/><text x="485" y="78">·</text>
    <rect x="506" y="55" width="34" height="34" fill="#141b33" stroke="#6dd9a4"/><text x="523" y="78">·</text>
  </g>
  <text x="500" y="112" fill="#8b98b8" font-size="11" text-anchor="middle">output feature map</text>
  <text x="500" y="135" fill="#6dd9a4" font-size="12" text-anchor="middle">每格 = 一个 patch 的响应值</text>
  <text x="590" y="80" fill="#8b98b8" font-size="11">值大 = 模式匹配强</text>
</svg>

### 3.3 样卷原题（2026 Fall Sample Exam）

3×3 filter 作用于 3×3 patch：

```
Patch          Filter
2 0 1          1 0 1
0 3 0    ⊛     0 1 0
1 0 2          1 0 1
```

计算：2×1 + 0×0 + 1×1 + 0×0 + 3×1 + 0×0 + 1×1 + 0×0 + 2×1 = **2 + 1 + 3 + 1 + 2 = 9**。

**答题模板**："Multiply corresponding entries and sum: … = 9. A higher output value means the patch matches the pattern the filter detects **more strongly**（该位置与 filter 检测的局部模式匹配更强）。"

**RGB 卷积**：彩色图每个 patch 有 3 个通道，filter 也有 3 层权重，**各通道分别相乘求和后加总**为一个输出值。

<div class="trap-card">
<p>① flatten 图像<b>不会</b>保留像素空间关系（F）。② 卷积输出值的大小含义是"模式匹配强度"，不是"图像亮度"。③ 同一个 filter 在图像所有位置<b>共享同一组权重</b>——这是 CNN 省参数的关键，别写成"每个位置学不同的 filter"。</p>
</div>

## 4. Pooling 与 CNN 整体架构

**Pooling**：summarizing local regions 来缩小 feature map 的尺寸 → **fewer parameters + robustness to noise and small variations**（对噪声和小变化更鲁棒）。

| Pooling 类型 | 做法 |
|---|---|
| **Max pooling** | 每个局部区域取最大值 |
| **Average pooling** | 每个局部区域取平均 |

**典型 CNN 结构**（可以 repeat 多组）：

```mermaid
graph LR
A[Input 图像] --> B[Convolution + ReLU]
B --> C[Max Pooling]
C --> D[Convolution + ReLU]
D --> E[Max Pooling]
E --> F[Flatten]
F --> G[Fully Connected Layers]
G --> H[Softmax → 各类别概率]
```

- **Feature extraction**（前面的卷积块）：series of convolutional blocks to learn features，逐层组合：pixels → edges → patterns → parts
- **Classification**（后面的 FC + softmax）：softmax 输出图像属于每个类别的概率（如 bird 0.8、dog 0.1、cat 0.02）

## 5. Multimodal AI（多模态）

**Modality（模态）** = the way in which something happens or is experienced（written, spoken, seen, touched…）。

**Large Multimodal Model (LMM)** = foundation model with the ability to **receive, reason, and output multimodal information**（GPT-4o 等）。

**通往多模态的两条路**（对比题素材）：

| 路径 | 做法 | 优缺点 |
|---|---|---|
| **Pipeline（多模型拼接）** | 各模态用独立模型：object detection model → image captioning model → LLM | 简单、各组件可单独换；但**信息在转换中丢失**（语音模式里 LLM 听不到语调、多人、背景音） |
| **End-to-end（原生多模态，GPT-4o 路线）** | 在 **pre-training 阶段**就混合多种模态训练，modality-specific encoder + shared backbone | 信息损失小、跨模态推理强；但训练昂贵 |

**多模态系统的失效模式**（判断/简答素材）：**visual hallucination**（描述图中不存在的物体或文字）、**OCR brittleness**（小字体、旋转、艺术字识别崩）。

<div class="mem-card">
<p>CNN 关键词串：<b>local patch（局部连接）+ shared weights（共享权重）+ pooling（降维鲁棒）→ 参数量小、保留空间结构、模式只学一次</b>。卷积手算就一句话：对应相乘再求和。</p>
</div>

## 6. 自测题

**判断题**
1. Flattening an image before feeding it into a fully connected network preserves the spatial relationships between pixels. ( )
2. 在 CNN 中，同一个 filter 在图像的不同位置使用不同的权重。 ( )
3. Max pooling 在缩小 feature map 的同时，提高了对噪声和小变化的鲁棒性。 ( )

**手算题**
4. 用 filter `1 0 1 / 0 1 0 / 1 0 1` 作用 patch `2 0 1 / 0 3 0 / 1 0 2`，输出值是多少？该值更大说明什么？

**选择题**
5. 零售商想"测量某商品在货架上占据的面积"，应该用：A. Classification B. Object detection C. Segmentation D. OCR
6. GPT-4o 相比"多模型拼接 pipeline"的核心优势是：A. 训练更便宜 B. 端到端训练、跨模态信息损失更小 C. 不需要 GPU D. 只能处理文字

**简答（≤80 词）**
7. 列举 CNN 比 fully connected network 更适合图像数据的两个理由。

<details><summary>参考答案</summary>

1. F（flatten 破坏空间关系） 2. F（共享同一组权重） 3. T
4. 2×1+0×0+1×1+0×0+3×1+0×0+1×1+0×0+2×1 = 9。值更大 = 该 patch 与 filter 检测的模式匹配更强。
5. C 6. B
7. 参考（任两条）：① Fewer parameters——FC 需每个像素-神经元一个权重，CNN 神经元只看小 patch；② Spatial relationships——flatten 丢失邻域结构，卷积保留；③ Shared weights——同一模式出现在任何位置，一个 filter 只学一次。

</details>
