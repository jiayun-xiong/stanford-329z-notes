# 斯坦福 CS329Z 学习笔记

把自己学过的东西讲清楚，是我检验「是否真懂」的方式。这个仓库收录斯坦福 CS329Z 课程的学习笔记：课件只当线索和锚点，笔记按「理解的逻辑」重排，把每一讲的主题讲到位。

和另一个仓库的分工：[`deep-learning-notes`](https://github.com/jiayun-xiong/deep-learning-notes) 是深度学习基础（`Transformer` 从零到一那些），这里是 Agent 工程——模型、检索、工具、记忆、多智能体与优化。

## 关于我

- 本科：华中科技大学 · 生物信息学（2021-2025）
- 后来：2024年秋大四直博，2025年秋博一退学，同年跨考「科软」（中国科学技术大学软件学院）
- 现在：26届科软研一在读，深度学习小白一枚，边学边写，笔记持续更新
- 之后：会陆续补上实习经历、实习经验和工作经验

感谢你的关注。如果这些笔记恰好帮到了你，那是最好的事——大家一起努力学习挣大钱。

## 这个仓库里有什么

每一讲一个文件夹，结构统一：

```
Lecture01-Introduction-to-Agentic-Systems/
├── Lecture01-Introduction-to-Agentic-Systems.md    正文，图片走相对路径 figures/
├── Lecture01-Introduction-to-Agentic-Systems.pdf   排版版，适合手机、平板阅读
├── Lecture01：Introduction — What Are Agentic Systems?.pdf   本讲原始课件 PDF，与笔记同级
└── figures/                                        正文引用的图（自绘 SVG / 原讲义裁图）
```

## 课程笔记

| 讲次 | 主题 | 正文 | PDF | 课件 | 一句话说明 |
| --- | --- | --- | --- | --- | --- |
| 01 | Introduction — What Are Agentic Systems? | [md](Lecture01-Introduction-to-Agentic-Systems/Lecture01-Introduction-to-Agentic-Systems.md) | [pdf](Lecture01-Introduction-to-Agentic-Systems/Lecture01-Introduction-to-Agentic-Systems.pdf) | [slides](Lecture01-Introduction-to-Agentic-Systems/Lecture01%EF%BC%9AIntroduction%20%E2%80%94%20What%20Are%20Agentic%20Systems%3F.pdf) | Agent 与 Workflow 的分界在控制流归谁；一条 Observe → Reason → Act 的循环，加上推理、记忆、工具、环境四块支撑，以及随之而来的可靠性、成本与安全账 |
| 02 | LLMs for Builders | [md](Lecture02-LLMs-for-Builders/Lecture02-LLMs-for-Builders.md) | [pdf](Lecture02-LLMs-for-Builders/Lecture02-LLMs-for-Builders.pdf) | [slides](Lecture02-LLMs-for-Builders/Lecture02%EF%BC%9ALLMs%20for%20Builders.pdf) | 从「预测下一个 token」一路推出架构、训练、推理与上下文工程对 Agent 的限制 |
| 03 | Retrieval-Augmented Generation (RAG) | [md](Lecture03-Retrieval-Augmented-Generation/Lecture03-Retrieval-Augmented-Generation.md) | [pdf](Lecture03-Retrieval-Augmented-Generation/Lecture03-Retrieval-Augmented-Generation.pdf) | [slides](Lecture03-Retrieval-Augmented-Generation/Lecture03%EF%BC%9ARetrieval-Augmented%20Generation%20%28RAG%29.pdf) | 把知识搬到外部索引，检索定上限、生成定下限，Agentic RAG 把检索决策也交给模型 |
| 04 | Tool Use & Function Calling | [md](Lecture04-Tool-Use-and-Function-Calling/Lecture04-Tool-Use-and-Function-Calling.md) | [pdf](Lecture04-Tool-Use-and-Function-Calling/Lecture04-Tool-Use-and-Function-Calling.pdf) | [slides](Lecture04-Tool-Use-and-Function-Calling/Lecture04%EF%BC%9ATool%20Use%20%26%20Function%20Calling.pdf) | 工具调用把「猜答案」换成「写调用、外部程序返回确定结果」；训练进权重与运行时读 schema 两条路线可择一可并存，评测要看连续多次是否把状态改对 |
| 05–09 | Frameworks / Agent Design / Memory / Multi-Agent / Optimization | 待整理 | —— | —— | 后续按讲次陆续上传 |

## 写作约定

- **按理解的逻辑组织**：课件不是边界、大纲或叙述顺序。缺的知识从论文与官方文档补齐，并标明来源层级：课件锚点（标原讲义页码）、扩展来源（标作者年份）、笔记补充。
- **先讲意义，再讲机制**：每节先说清「没有它会怎样」，再给机制与证据；标题本身要透露这一节的价值。
- **图是论证的一环**：图前设疑、图注点明读图重点、图后回指承接；专有名词保留英文，解释性文字翻中文。
- 公式一律 LaTeX；自绘图尽量重绘，难画的部分保留原图裁切并注明。

## 一点说明

所有内容都是个人理解，可能有偏差甚至错误，请以原始论文和官方文档为准。笔记会不定时回头修订：想清楚的地方会重写，写错的地方会改掉，不追求一次到位。
