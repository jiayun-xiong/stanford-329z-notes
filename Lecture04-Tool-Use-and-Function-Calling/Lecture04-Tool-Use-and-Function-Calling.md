# Lecture 04：Tool Use & Function Calling

> **一句话结论**：**工具调用把「模型猜一个答案」换成「模型写一份调用、外部程序返回确定结果」——确定性、实时性和对真实世界的副作用只能由模型之外的执行者提供；而让任意模型用上任意工具的关键，是把「怎么调用」从权重里搬到运行时的机器可读契约上，评测也必须从「这次调对没」升级为「连续多次是否都把状态改对」。**
>
> - 能力缺口有三类：算不了（大数算术、多步逻辑）、没见过（长尾事实、cutoff 后事件、私有数据）、够不到（API、数据库、物理世界、实时状态）。
> - 学会调用有两条路线：训练进权重（Toolformer / ToolkenGPT / ToolLLM / Gorilla）与运行时给说明书（REST / Function Calling / MCP）。两者一个改模型、一个改工具的描述，是**可择一 · 可并存**：工具集固定、离线 / 低延迟时训练式占优，工具频繁变动、跨宿主复用时接口式占优，训练过的模型照样能读 schema。
> - 评测分三层：BFCL 测调用对不对、ToolBench 测大规模真实 API 的组合、τ-bench 测对话里是否守规则且稳定；有副作用的工具要看 pass^k，而不是 pass@k。

**前置阅读**：[Lecture 01：Introduction — What Are Agentic Systems?](../Lecture01-Introduction-to-Agentic-Systems/Lecture01-Introduction-to-Agentic-Systems.md)（Agent 循环）、[Lecture 02：LLMs for Builders](../Lecture02-LLMs-for-Builders/Lecture02-LLMs-for-Builders.md)（token 预测与上下文）、[Lecture 03：RAG](../Lecture03-Retrieval-Augmented-Generation/Lecture03-Retrieval-Augmented-Generation.md)（检索的边界与失败）。**需要先掌握**：下一个 token 预测、JSON、函数调用、基本的 HTTP 请求。

> **页码约定**：图注里的 p.X 指课件 PDF 的页序（对应 `figures/pages/pXXX.png`）；幻灯片右下角的印刷页码通常比它大 1，引用时以 PDF 页序为准。

上一讲把知识搬出了权重，但留下一个更根本的问题：**搬出来的知识也只是文本**。模型可以读，却仍然不能算准一笔账、不能查此刻的库存、不能替你改一张订单。这一讲顺着这条链路走——先看模型的能力边界在哪，再看怎么让它学会发起调用，然后把「工具怎么调用」变成运行时契约，最后看怎么衡量一个会改世界的系统到底靠不靠谱。先看地图：

![本讲地图：从能力缺口到可靠调用](figures/overview.svg)

**图 1**（笔记示意图）：主线是「能力缺口 → 调用循环 → 两条路线 → 评测关口」，下排是本讲最易混淆的三组边界；两条路线各改一个变量，可择一、可并存。

---

## 一、动机与定义：为什么模型必须把动作交出去

> **本节要回答的问题**：模型已经能写会算，为什么还要外接程序？「工具」到底指什么，它和 RAG、Function Calling、MCP、Agent 怎么划界？一次调用到底是谁在执行？

> **精髓句**：工具把「模型生成一个看起来合理的答案」换成「模型写一份调用、外部程序返回一个确定结果」——确定性、时效性与真实副作用只能由模型之外的执行者提供，模型手里始终只有文本。少了外部程序这一步，这三件事一件也落不下来；而一旦真的能改动外部世界，改对了是能力，改错了就是事故。

### 1.1 没有它会怎样：一笔算错的班级书款

先看一个不用任何术语的场景（笔记补充，教学演示）。班里订教辅，每本 38 元、订 247 本，班主任在群里问「一共多少钱」。

- 只让模型答：它逐 token 生成一个「很像」的数——**9,836 元**。
- 让计算器算：$38 \times 247 = 9,386$ 元。

差 450 元，但下游拿到的是**报价单和收款码**：家长按 9,836 元付款，对账时才发现多收。这里不是模型「不够聪明」，而是逐位生成没有进位校验，错一位也不会有人拦。

这不是个别例子。课件 p.15 先给了一个直观例子：让 GPT-4 把 999 乘以 867，只有 **59%** 的正确率；旁边 o1-mini 的 20×20 热力图把 1–20 位 × 1–20 位乘法逐一跑了一遍，位数越多准确率越接近 0。

![两位数乘法的正确率与位数热力图](figures/redraw/p015-multiplication-accuracy.svg)

**图 2**：参考原讲义 p.15（部分重绘）。**读图重点**：热力图每格是 1–20 位 × 1–20 位乘法的准确率，左上 1–2 位还是 100，位数一多就整片归 0。**结论**：连乘法都会随位数塌掉。

p.16 再引 Dziri et al. (2023) 把这件事系统化：乘法位数、谜题属性数、动态规划序列长度一增大，零样本准确率就迅速塌掉。

![任务复杂度与零样本准确率矩阵](figures/redraw/p016-complexity-matrix.svg)

**图 3**：参考原讲义 p.16（部分重绘）。**读图重点**：Multiplication、Puzzle、DP 三块随问题规模的零样本准确率，右侧 DP 另比三个 GPT 模型。**结论**：规模越大三块都往下掉，DP 上 GPT-4 起点 0.88 更高，仍随序列变长下滑。

那换成外部执行者呢？课件 p.20 给了两个最小示例：面对 $17{,}423 \times 892$，模型写出 `calculate(17423 × 892)`，工具返回 15,541,316；右边的天气例子则把 `check_weather()` 交给 weather server，把返回值替换进「It is sunny today」。两条路都只是把「答案」换成了「一次调用加一次回填」。

![两个 Basic Tool Use 示例](figures/redraw/p020-basic-tool-examples.svg)

**图 4**：参考原讲义 p.20（完整重绘）。**读图重点**：左栏 `calculate(17423 × 892)` 返回 15,541,316，右栏 `check_weather()` 返回 sunny，值都由外部程序给。**判断**：一个补确定性、一个补时效性。

同一个问题，只换一件事——**计算由谁做**——结果就从「一个猜出来的数」变成「一个可复核的数」：

![同一个问题：心算报价与交给计算器](figures/redraw/p020-tool-or-not.svg)

**图 5**：笔记示意图（场景为教学演示，非课件原例）。**读图重点**：两栏共用 38 元 × 247 本的订单，左栏模型猜成 9,836 元，右栏由计算器回填 9,386 元，只差**计算的执行者**。**判断**：从「猜一个像样的数」变成「拿到程序算出的确定值」。

图 5 右栏那个 9,386 不是模型「想」出来的，而是外部程序返回后**回填**给它的——这正是下一节要拆开的循环。

### 1.2 三类缺口，以及「多塞点文档」为什么不够

课件 p.17 把模型够不到的事分成三类，每类都能配一个生活里的例子（笔记补充）：

| 缺口  | 具体表现                  | 工具补上了什么  | 例子                                          |
| --- | --------------------- | -------- | ------------------------------------------- |
| 算不了 | 大数算术、多步逻辑、精确可验证的操作    | 确定性执行    | calculator、code interpreter、symbolic solver |
| 没见过 | 长尾事实、cutoff 后的事件、私有数据 | 当下可取的知识  | web search、live API、内部语料 RAG                |
| 够不到 | 非语言接口、物理世界、实时状态       | 与世界之间的通道 | Function Calling、MCP、浏览器、机器人、时钟与传感器         |

一个常见反驳是：把资料多塞进上下文不就行了？课件 p.4–13 用**同一张** "Issues with RAG" 表（p.4 与 p.13 首尾各出现一次）把这段证据框成整体：三组九项按「检索 → 阅读 → 循环」排开，其中 **Reader-side 的 `Lost in the middle`（Position bias）被红框圈出**，是这一讲要往下追的那一项：

| 阶段                 | 失败模式                                 | 后果                     |
| ------------------ | ------------------------------------ | ---------------------- |
| Retrieval-side 检索侧 | Recall ceiling 召回上限                  | 证据压根没被取回，Agent 无从下手    |
| 检索侧                | Stale index 索引过期                     | Embedding 没随文档更新，读到旧知识 |
| 检索侧                | Permission leak 权限泄漏                 | 取回了本来无权访问的内容           |
| Reader-side 阅读侧    | **Lost in the middle 中间遗失**（课件用红框标出） | 位置偏置：关键信息放在长上下文中段就被忽略  |
| 阅读侧                | Distraction 相似却无关的干扰                 | 检索到字面相近但不相关的段落         |
| 阅读侧                | Evidence conflict 证据冲突               | 多个来源或知识彼此矛盾            |
| Loop-side 循环侧      | Compounding error 误差累积               | 早期一步错，后续决策跟着错          |
| 循环侧                | No stopping rule 没有停止条件              | 不知道什么时候算做完             |
| 循环侧                | Prompt injection 提示注入                | 检索回来的文本反而操纵了 Agent     |

这九项里，只有 `Recall ceiling` 直接对应「文档给得够不够」；检索侧另两项是索引过期与权限泄漏，中间三项是**读不准**，后三项是**循环不可控**——再多的文档也修不了它们，其中「没有停止条件」「提示注入」甚至要等到引入外部执行者与确定性校验才有解。

p.5 把反驳写成一个设问：`How many documents can we use? Why not get lots of documents and pass it to the LM?` 后面六页从几个角度回答它，第一条线索就是红框那一项。

**位置（p.6，Liu et al., 2023 的 Lost in the Middle）**：无论 10、20 还是 30 篇文档，只要把含答案的那篇挪到上下文中间，六个模型的准确率都从开头约 75 掉到 50 出头，放到末尾才略有回升；页面底部另给 GPT-3.5-Turbo 的 closed-book 约 56% 与 oracle（只喂相关文档）约 88.5% 作对照。**数量（p.7）**：`contriever recall` 随检索文档从 5 篇增到 50 篇，由约 68 升到近 90，可六个模型的 RAG 性能始终停在 50–60 之间、10–20 篇后饱和，页标题直接写 “In practice: LMs cannot use many documents”。**给足文档，和用得上文档，是两回事；卡住的不是检索召回，而是模型对长上下文的利用**——这正是红框的 `Lost in the middle`。

**引用也会骗人（p.8–10）**：这些输出在评分者眼里好读、看着有用（感知有用性 4.50、流畅度 4.48，1–5 分），引用 precision / recall 却只有 74.5% / 51.5%——因为引文本身也是模型生成的，同样会幻觉。p.10 把后果摆到现实里：GPTZero 分析 4,841 篇 2025 年 ICLR 收录论文，至少 100 篇确认含幻觉引用；ICLR 发文 “Taking Actions on Hallucinated References”，对标记论文至少三人人工复核，确认者 desk reject。

![含答案文档的位置对准确率的影响：Lost in the Middle](figures/pages/p006.png)

**图 6**：原讲义 p.6（整页保留；引 Liu et al., 2023）。**读图重点**：三张折线看含答案文档的位置，六条线都呈 U 形、中间最低约 50。**结论**：答案文档从第 1 位移到中间，准确率从约 75 掉到 50 出头、放到末尾才回升；底部 56% / 88.5% 是对照。

![检索文档数增加时 recall 上升、RAG 性能饱和](figures/pages/p007.png)

**图 7**：原讲义 p.7（整页保留）。**读图重点**：黄色 recall 曲线升到近 90，六条模型 RAG 曲线却停在 48–60 并饱和。**结论**：检索文档从 5 篇增到 50 篇，recall 一路升到近 90，RAG 性能却在 10–20 篇后饱和，瓶颈落在模型使用侧。

![引用质量评分表](figures/pages/p009.png)

**图 8**：原讲义 p.9（整页保留；引 Liu et al., 2023）。**读图重点**：上排感知有用性 4.50、流畅度 4.48，下排引用 precision / recall 仅 74.5% / 51.5%。**结论**：输出好看与引用可靠是两件事，引文由 LLM 生成也会幻觉。

![GPTZero 对幻觉引用的分析与 ICLR 的处理公告](figures/pages/p010.png)

**图 9**：原讲义 p.10（整页保留）。**读图重点**：左侧 GPTZero 分析 4,841 篇 2025 年 ICLR 论文、至少 100 篇含幻觉引用，右侧 ICLR 公告对标记论文至少三人复核并 desk reject。**结论**：引用幻觉已落到真实的投稿审查里。

最后两页把红框那一项放进长窗口做压力测试（p.11–12）。Needle In A Haystack（原图出自 `github.com/gkamradt/needle-in-a-haystack`）把一条事实埋进文档的**不同深度**，同时把**上下文长度**从 1K 拉到 200K，看模型还能不能取回：横轴是长度，纵轴是事实所在深度（Top → Bottom of Document）。两个维度一起拨动，要回答的是窗口变大以后位置偏置会减轻还是加剧。

![Claude 2.1 200K 的 Needle In A Haystack 热力图](figures/pages/p011.png)

**图 10**：原讲义 p.11（整页保留）。**读图重点**：35×35 热力图，横轴上下文长度 1K→200K、纵轴事实深度，短上下文几乎全绿，越长红格越多且集中在中段深度。**结论**：上下文越长，中段事实越取不回，Lost in the Middle 随窗口变大而加剧。

![GPT-4 128K 的 Needle In A Haystack 热力图](figures/pages/p012.png)

**图 11**：原讲义 p.12（整页保留）。**读图重点**：短上下文几乎全绿，右上角黑框里 0%、40%、65% 低分格集中在「长上下文 + 事实在 10%–50% 深度」。**结论**：上下文一拉长，放在中间的事实就取不准，Lost in the Middle 越明显。

p.11 注释框原文是 “progressively decreased as context lengths increased”，p.12 写得更死：“retrieval accuracy started to degrade at longer context lengths when the fact was placed between 10%–50% document depth”。两张图拨动的是**上下文长度与事实深度**：窗口从几千 token 扩到 200K，放在 10%–50% 深度的事实越来越取不回来，**长上下文没有消掉 Lost in the Middle，反而让它随长度加剧**。把资料一股脑塞进窗口，恰好同时放大了这两个不利条件——窗口更长，事实更容易落在中段。而 **塞更多文本改变的是「模型读到什么」，工具改变的是「谁来执行」**，这一讲要往下追的正是被红框圈出的位置偏置。


### 1.3 定义与边界：工具不是 RAG，也不是 Agent

课件 p.18 引 Wang et al. (2024) 的定义：**LM-used tool 是一个函数接口，指向在 LM 外部运行的程序；LM 生成函数调用与输入参数来使用它**。这句话里有三个不能丢的约束：执行在外部、模型只产出「调用意图」、结果必须回到上下文。

据此把几个最容易混的概念摆在一起（笔记补充，边界表）：

| 概念                                          | 谁执行        | 模型产出什么                    | 与工具调用的关系                   |
| ------------------------------------------- | ---------- | ------------------------- | -------------------------- |
| Tool Use                                    | 外部程序       | 调用名 + 参数                  | 本讲的主题，下面几种都是它的不同侧面         |
| Retrieval-Augmented Generation, RAG（检索增强生成） | Retriever  | 查询 / 读入证据                 | 通常只读、返回文本，补的是知识；可以被包装成一个工具 |
| Function Calling（函数调用）                      | 宿主 harness | 结构化的 `name` + `arguments` | 是工具调用的一种**描述与派发方式**，不是另一件事 |
| Plugin（插件）                                  | 插件后端       | 由平台约定的调用                  | 偏产品打包形态，接口各异               |
| Model Context Protocol, MCP（模型上下文协议）        | 不执行        | 不直接产出                     | 是**协议层**：规定工具如何被发现、描述与调用   |
| Agent                                       | 不执行        | 决策序列                      | 是反复调用工具的那个循环（见 Lecture 01） |

缩写在此按惯例展开一次：**Application Programming Interface, API（应用程序编程接口）** 是外部程序暴露的入口；后面出现的 **Abstract Syntax Tree, AST（抽象语法树）**、**Retrieval-Aware Training, RAT（检索感知训练）** 等到正式介绍处再展开。一句话记住边界：**RAG 给模型一段文本，工具给模型一次执行；MCP 规定这次执行怎么被找到和描述；Agent 决定何时发起它。**

边界划清后，再看课件 p.19（引 Wang et al., 2024 的分类表）列的五类使用场景——它把「工具」这个抽象词落成了带类型签名的具体函数，也顺带说明为什么工具的返回值不只是文本：

- **Knowledge access 知识获取**：  
  `sql_executor(query: str) -> answer: any`  
  `search_engine(query: str) -> document: str`  
  `retriever(query: str) -> document: str`
- **Computation activities 计算**：  
  `calculator(formula: str) -> value: int 或 float`  
  `python_interpreter(program: str) -> result: any`  
  `worksheet.insert_row(row: list, index: int) -> None`（已经带副作用）
- **Interaction w/ the world 与世界交互**：  
  `get_weather(city_name: str) -> weather: str`  
  `get_location(ip: str) -> location: str`  
  `calendar.fetch_events(date: str) -> events: list`  
  `email.verify(address: str) -> result: bool`
- **Non-textual modalities 非文本模态**：  
  `cat_image.delete(image_id: str) -> None`  
  `spotify.play_music(name: str) -> None`  
  `visual_qa(query: str, image: Image) -> answer: str`（输入可以是图片，输出也可以只是「做完了」）
- **Special-skilled LMs 专项模型**：  
  `QA(question: str) -> answer: str`  
  `translation(text: str, language: str) -> text: str`（把另一个模型当作工具调用）

这五类里只有第一类与 RAG 重叠，而且 RAG 只读、返回文本；后面四类都要求**模型之外真有一个执行者**。这也预告了本讲后半段的重心：调用一旦能写库、能删文件、能放音乐，「调得对」就不只是格式问题了。

### 1.4 一次调用的完整循环：模型从不亲手执行

一次调用最容易看漏的是中间两步：模型写完调用之后，谁校验、谁派发。把整条时序展开：

![一次工具调用：从 schema 到结果回填](figures/redraw/p020-tool-call-loop.svg)

**图 12**：参考原讲义 p.20、p.50（完整重绘）。**读图重点**：六步循环里 ② 产出 `tool_call`、⑥ 继续生成，都只产出文本；③ 按 schema 校验、④ 由宿主派发，都不在模型里。**判断**：模型决策、宿主执行，两者之间的边界就是安全边界。

图 12 的第 ③ 步常被忽略：模型写错参数时，该在一层确定性的校验里被挡下，而不是让请求打到真实 API。图底部的错误提示「missing required: city」就是回传给模型让它重试的信号（笔记补充：这类校验由宿主 harness 完成，不是模型自查）。

### 1.5 工具与调用循环：意义三层与小结

1. **没有它会怎样**：模型能生成流畅答案，但算术、实时状态与真实动作没有可复核的执行者——图 5 左栏那 450 元差价就是代价。
2. **它怎么补上**：模型写调用，宿主校验并派发，外部程序返回确定值，结果回填上下文（图 12 六步）。
3. **凭什么更好**：结构论证——确定性来自「执行发生在模型之外」，因此同样的计算不受采样随机性影响；Dziri et al. (2023) 的复杂度曲线说明靠模型内部生成无法随规模稳定。

| 机制       | 解决什么         | 精髓一句话            | 代价 / 边界              |
| -------- | ------------ | ---------------- | -------------------- |
| Tool Use | 算不准、不知道、够不到  | 换一个执行者，而不是多给一段文本 | 多一次往返；外部程序可能失败或返回脏数据 |
| 调用循环     | 模型输出不等于动作已发生 | 校验与派发在宿主，结果必须回填  | 契约写错会静默放行；需处理超时与重试   |

到这里还有个关键问题没答：**模型怎么知道该调哪个工具、传什么参数？** 第二节先看把它训进权重的那条路。

---

## 二、让模型学会调用：把「何时调、调哪个」写进模型

> **本节要回答的问题**：没有说明书时，模型凭什么发起一次正确的调用？四种训练式方案各自改了哪个变量，为什么后来又出现了「把说明书放到运行时」的另一条路？

> **精髓句**：训练式方法把「何时调用、调哪个、传什么参」写进权重或新 token，让模型在没有运行契约时也能发起调用；代价是工具集一变就要重训，而这个成本在工具频繁变动时，可以靠把契约移到运行时消除——两条路线一个改模型、一个改工具描述，各有适用条件，是可择一 · 可并存。

### 2.1 没有它会怎样：工具一多，手写调用就会编造参数

课件 p.39 摆了三个模型对同一请求的回答：「用 Torch Hub 找把录音转文字的 API」。

- GPT-4：给 `torch.hub.load('snakers4/silero-models', 'asr', source='local')`——**编出了 `source='local'` 这个参数**。
- Claude：写 `torchaudio.pipelines.WAV2VEC2_ASR_PIPELINE("audio.wav")`——**用错了库**。
- Gorilla：给 `torch.hub.load('snakers4/silero-models', 'silero_stt')`——正确。

失败是可见的：前两个调用在执行时会报参数错误或加载失败，下游拿不到任何转录结果。约束先说清（笔记补充）：模型只知道训练时见过的 API 名字与签名，而真实 API 会上千个、会改版本、会下线，且文档散落在各团队手里。于是问题变成：**能不能让模型自己学会「什么时候该调、调了有没有用」，而不是背下所有 API？**

![三个模型对同一请求的回答对照](figures/pages/p039.png)

**图 13**：原讲义 p.39（整页保留）。**读图重点**：同一请求下 GPT-4 编出 `source='local'`、Claude 用错库，只有 Gorilla 给出合法调用。**结论**：三个模型对同一请求给出不同调用，能否对上 Torch Hub 的真实 API 成了分界线。

### 2.2 Toolformer：用「后文更好预测了吗」当自监督标签

Toolformer（Schick et al., 2023，课件 p.22–29）要一次学会四件事：**调哪个 API、什么时候调、传什么参数、怎么把结果并进后文**（课件 p.22）。精髓不是「教会模型调 API」，而是**不需要人工标注调用位置**——用模型自己的损失筛出有用的调用，每个 API 只给 handful of demonstrations（少量示例）作提示。

候选工具一共五个（课件 p.23）：Q\&A system、calculator、search engine、translation system、calendar。同一页用五组箭头画出了「输入片段 → 工具 → 返回值」，正好说明调用可以插在句子的什么位置：

| 工具                 | 输入片段 / 参数                               | 返回值                                                 |
| ------------------ | --------------------------------------- | --------------------------------------------------- |
| Q\&A system        | What other name is Pittsburgh known by? | The Steel City                                      |
| search engine      | War memorial Flodden                    | […] was created in memory of the Battle of Flodden. |
| calculator         | `3435*235/9`                            | 89691.67                                            |
| calendar           | $\varnothing$（无需输入参数）                   | Thursday, March 10, 2019                            |
| translation system | Os Melhores Escolas em Jersey           | The Best Schools in Jersey                          |

第 1 步的提示模板也写在课件 p.25 上：`Your task is to add calls to a Question Answering API to a piece of text…`，输入 `Pittsburgh is known as the Steel City.`，期望输出 `Pittsburgh is known as [QA("What other name is Pittsburgh known by?")] the Steel City.`——**先让模型自己猜哪里该插调用，再由损失决定猜得对不对**。三步走：

1. **采样**：对输入文本每个位置 $i$，若模型认为此处该有调用的概率 $p_i \gt \tau_s$，就用少量示例提示它生成 $m$ 个候选调用 $c_i^1, \dots, c_i^m$（课件 p.25）。
2. **执行**：真的把这些调用发出去，拿到返回值，拼成 `[QA("...") → 结果]` 的文本（课件 p.26）。
3. **过滤**：比较三种写法下**后续 token** 的加权交叉熵 $L_i$——不调用、调用但不带结果、调用且带结果；只保留让损失降得足够多的调用（课件 p.27）。
4. 用筛出来的调用增强语料，微调 GPT-J 6B。

把第 3 步写成可手算的判据（课件 p.27–28，符号为笔记整理）。**注意是三种写法两两比较，不能简化成「不调用 减 调用」两方**：记 $L_A$ 为完全不调用、$L_B$ 为调用但不执行（只留一个 `→ ?`）、$L_C$ 为调用且执行并回填结果，三者都是位置 $i$ 之后若干 token 的加权交叉熵，则

$$
u(c_i) = \min(L_A, L_B) - L_C \gt \tau_f
$$

取 $\min(L_A, L_B)$ 是课件的原意：**光把调用字符串写进去、没有真实返回值，不算帮上忙**，所以基线要在「不调用」和「调用但没结果」里取损失更小的那个；只有 $L_C$ 比它们都小到超过 $\tau_f$，这次调用才保留。$\tau_s$ 是采样阈值、$\tau_f$ 是保留阈值，$m$ 是每处候选数。$u(c_i)$ 越大，说明**这个调用的返回值真的帮到了后文预测**；只用「语法合法」判定是不够的。

课件 p.28 给了一组完整手算：Pittsburgh 那句三种写法分别是 $L_A = 2.5$、$L_B = 2.1$、$L_C = 0.8$，于是

$$
u = \min(2.5, 2.1) - 0.8 = 1.3 \gt \tau_f
$$

同页还比较两个候选：$c_i^1$ 返回 `Steel City`，$L_i$ 比「不调用 / 调用但不执行」两条基线都小，判定通过；$c_i^2$ 返回 `United States`，$L_i$ 反而更大，被过滤掉。最后只把 `[QA(What …?) → Steel City]` 写进增强语料。

课件 p.29 给了三个 usefulness score，正好可以手算一遍（设 $\tau_f = 1.0$ 为演示值，真实阈值见原论文）：

| 片段里的调用                                    | 返回值                              | $u(c_i)$ | 判定 | 为什么                             |
| ----------------------------------------- | -------------------------------- | -------- | -- | ------------------------------- |
| `Calendar()`                              | Today is Thursday, March 9, 2017 | 2.11     | 保留 | 后文紧接着写 March 10、March 19，日期被用上了 |
| `Calculator(735 / 499)`                   | 1.47                             | 1.59     | 保留 | 后文写出「1.47 times hotter」         |
| `QA("Who was the last time I was with?")` | The Last Time                    | −1.23    | 丢弃 | 返回值与后文无关，反而扰动了预测                |

同一套过滤规则下，两个片段的调用结果一个帮到后文、一个没帮到，保留与丢弃的结论完全不同：

![同一套过滤：有用调用与无用调用](figures/redraw/p029-toolformer-filter.svg)

**图 14**：参考原讲义 p.29（完整重绘）。**读图重点**：两条片段同一套过滤规则，$u=-1.23$ 的 QA 调用被丢弃、$u=1.59$ 的 Calculator 调用被保留。**判断**：usefulness 只看加入调用后后文是否更好预测，超过阈值才留进训练集。

图 14 解释了 self-supervised 这个词的落点：标签不是人标的，是**模型自己的损失差**算出来的。

### 2.3 结果与边界：6B 反超 175B，但不是全面反超

课件 p.30 的五类任务对照（GPT-J 6B / Toolformer 6B / GPT-3 175B，数值照图抄录）：

| 任务                 | GPT-J 6B | Toolformer 6B | GPT-3 175B | 谁占优        |
| ------------------ | -------- | ------------- | ---------- | ---------- |
| Fact Completion    | 18.3     | **33.3**      | 24.7       | Toolformer |
| Question Answering | 25.3     | 31.0          | **39.3**   | GPT-3      |
| Math               | 7.7      | **37.7**      | 14.7       | Toolformer |
| Temporal           | 4.0      | **27.0**      | 1.0        | Toolformer |
| Multilingual       | 11.0     | 11.0          | 4.0        | 与基座持平，无提升  |

**该怎么读**：在「答案必须来自外部计算或当前时间」的任务上，会调工具的 6B 远超 175B（Math 37.7 vs 14.7、Temporal 27.0 vs 1.0）——这说明瓶颈不是参数量，而是有没有执行者；但在纯语言任务上规模仍然有效（QA 39.3 > 31.0），Multilingual 更是一点没涨。**同一结论还有一张规模曲线**（课件 p.31）：横轴是 GPT-2 系列的 `Model Parameters (M)`（0–6000 以上，约六个规模点），画出 LAMA、Math Benchmarks、QA Benchmarks 三张小图，每条都是蓝线 Toolformer、橙线 Toolformer (disabled)（同一模型但禁用调用）、紫色虚线 GPT-3。图面读数是：规模越大蓝橙差距**没有缩小，反而拉开**；LAMA 与 Math 上 6B Toolformer 越过 GPT-3 虚线，QA 上仍低于它。这正好从另一个角度印证上表——**工具补的是「有没有执行者」，不是「参数够不够多」**，但也别读成全面反超。

![Toolformer 在五类任务上的结果柱状图](figures/pages/p030.png)

**图 15**：原讲义 p.30（整页保留）。**读图重点**：五组比 GPT-J / Toolformer / GPT-3。**结论**：6B 会调工具在 Math、Temporal 领先（37.7 vs 14.7），QA 上 GPT-3 39.3 居首，Multilingual 只有 4.0。

![GPT-2 各规模上 Toolformer 与基线的对照曲线](figures/pages/p031.png)

**图 16**：原讲义 p.31（整页保留）。**读图重点**：三张小图看 Toolformer 与禁用调用的同一模型随参数量变化的差距，紫色虚线是 GPT-3。**结论**：参数量越大两条线的差距越拉开，LAMA / Math 上越过 GPT-3 虚线，QA 上两条线始终在它之下。

**边界**：课件 p.45 记 Toolformer 只有 5 个工具、调用是纯文本；loss 过滤天然偏向「立刻能改善后文」的调用，对「查了备而不用」的场景不友好；推理时每多一次调用就多一次往返。


### 2.4 工具变多之后：四种方案各改了一个变量

工具从 5 个涨到上千个，「把调用写进模型」这件事被四个方案从四个不同角度改过（课件 p.32–45，数字见 p.45 总结表）：

| 方案                  | 调用表示                 | 训练什么             | 标签从哪来                          | 学会「何时调」     | 规模        |
| ------------------- | -------------------- | ---------------- | ------------------------------ | ----------- | --------- |
| Toolformer          | text                 | model（GPT-J 6B）  | self-supervised                | loss filter | 5 tools   |
| ToolkenGPT          | one new token        | embeddings（主体冻结） | ground-truth / synthetic calls | embedding   | 234 tools |
| ToolLLM / ToolBench | ReAct-style trace    | model（LLaMA 7B）  | ChatGPT traces                 | fine-tuning | 16k APIs  |
| Gorilla             | text + API call code | model（LLaMA 7B）  | GPT-4 self-instruct            | fine-tuning | 1.6k APIs |

课件 p.45 的总结表还有一行 **Learns what（怎么学会传什么参数）**：Toolformer 靠 fine-tuning、ToolkenGPT 靠 in-context（不改权重）、ToolLLM 与 Gorilla 都靠 fine-tuning。加上这一行才看得出 ToolkenGPT 的真正差别——它连「参数怎么填」都没训，是把这部分交给了上下文示例。

四个方案**不是同一把尺子上的四代升级**：

- **ToolkenGPT**（Hao et al., 2023；课件按 v4 标作 2024）把每个工具变成一个新 token（toolken），只学它的 embedding、冻结语言模型；触发后切到 tool-mode，用 in-context 例子补参数，结果再回到推理。改的是**工具怎么表示**，适合工具多但模型不能动的场景。课件 p.33 把这次切换拆成完整时序：模型预测出 toolken → **mode switch** → 正常生成暂停 → 上下文搬进一个新的 tool-mode prompt → 该 prompt 里放 `[tool](args)` 语法的 demos → in-context learning 把参数补齐 → 工具执行 → 返回值重新进入推理模式。所以「只学一个 embedding」的代价是：**参数补全的质量完全押在示例与上下文上**。

  p.34 进一步说明这个 embedding 怎么训。把训练句 `s` 里的结果 token 替换为 `[square]`（toolken，预测在第一个结果 token 处）与若干 `[N/A]`（结果 token，在损失里跳过），只在这些 toolken 位置算交叉熵：
  $$
  \mathcal{L}(W_\tau) = \sum_{(s,s') \in \mathcal{D}} \sum_{i=1}^{N} \left[-\log P(t'_i \mid t_1, \dots, t_{i-1})\right] \cdot \mathbb{1}[t'_i \neq \text{N/A}]
  $$
  其中 $W_\tau$ 是待学的 toolken embedding，$s'$ 是替换后的序列，$t'_i$ 是第 $i$ 个目标 token，$\mathbb{1}[\cdot]$ 是指示函数——**[N/A] 位置不计损失**，模型因此只学「何时触发哪个工具」，不被工具返回值干扰。训练数据是带 ground-truth 工具调用的数据集加合成数据。

  p.35 给出「工具数量涨上去还稳不稳」的实测：在 GSM8K-XL (4) 与 FuncQA (13) 上，ToolkenGPT 分别拿到 0.33 / 0.73 / 0.15，高于 0-shot ChatGPT（0.17 / 0.55 / 0.09）、CoT（0.18 / 0.20 / 0.03）与 ReAct（0.32 / 0.57 / 0.06）；右图把测试集里的关系数（也就是用到的工具数）从 30 拉到 234，ToolkenGPT (sup) 的准确率始终在约 0.98 → 0.94 近乎持平，而 ICL、ToolkenGPT (syn)、Prompting 都明显下滑（图面读数）。**这是「234 tools」这个规模的证据来源，也说明 frozen LM 路线换来的可扩展性边界**：合成数据训练（syn）仍会随工具数退化。
- **ToolLLM / ToolBench**（Qin et al., 2023）论文报告从 RapidAPI 收 16,464 个真实 RESTful API（49 类；课件 p.37–38、p.61–62 的标题只写 “16k+ APIs”），用 ChatGPT 生成单工具 / 同类多工具 / 跨集合多工具指令，并用深度优先搜索式决策树标注解题路径；微调 LLaMA 得到 ToolLLaMA，再配一个 neural API retriever 选 API。改的是**数据规模与多工具组合**。
- **Gorilla**（Patil et al., 2023）用 1,645 个 API 调用（94 个 Torch Hub 全量、626 个 TensorFlow Hub v2 全量、925 个 HuggingFace 每域 Top 20）经 GPT-4 self-instruct 生成 16,450 对 `(instruction, API)`，微调得到 Gorilla-7B；推理时可 zero-shot 也可带检索（课件 p.40–42）。课件 p.41 还给了每个 API 的十字段 JSON 结构：`{domain, framework, functionality, api_name, api_call, api_arguments, environment_requirements, example_code, performance, description}`——**把「文档」变成结构化记录，是后面 AST 能自动判幻觉的前提**。改的是**抗检索噪声与幻觉可测**。

![两条路线：训练进权重与运行时契约](figures/redraw/p045-learning-routes.svg)

**图 17**：参考原讲义 p.45、p.47（完整重绘）。**读图重点**：上排是共同卡点「工具集一大就要重训」，中间四个方案各改一个变量，底部两条出路并列。**判断**：训练式适合工具固定、离线或极低延迟；运行时契约适合工具频繁变动与跨宿主复用，两者可并存。

这也预告了第三节：与「改模型」并行的另一条做法是**不改模型，改工具的描述方式**——它并不是等前者失败才出现，只是把成本放在了另一处。

![ToolkenGPT 在不同工具数下的实测](figures/pages/p035.png)

**图 18**：原讲义 p.35（整页保留）。**读图重点**：左表红框圈出 FuncQA (13) 两列，右图看准确率随工具数（30–234）变化。**结论**：工具数从 30 增到 234，sup 只从 0.98 缓降到 0.94，syn 与 ICL 明显下滑。

### 2.5 Gorilla 的两个可复用机制

**Retrieval-Aware Training, RAT（检索感知训练）**：训练时同时塞入正确与错误的检索结果，教模型「什么时候该忽略检索到的东西」，从而对低质量检索更稳健（课件 p.42）。边界：课件只给结论，混入比例与消融数字图面未标注，需回 Patil et al. (2023) 原文核对。

**Abstract Syntax Tree, AST（抽象语法树）子树匹配**：把模型生成的 API 调用解析成语法树，与 API 数据库里的合法子树比对，从而自动判定「函数名 / 参数是否真实存在」，也就是幻觉（课件 p.43）。它比字符串精确匹配强在参数顺序与等价写法不影响判断。

课件 p.43 给了完整例子：`torch.hub.load('pytorch/vision:v0.10.0', 'densenet121', pretrained=True)` 被解析成一条 AST 路径 `torch → hub → load → repo pytorch/vision → model densenet121 → pretrained True`；右侧是 API 库里那棵合法子树（`repo` 可选 `pytorch/vision` 或 `huggingface/pytorch-transformers`，`model` 可选 `densenet161` / `densenet121` / `densenet201`，`pretrained` 可选 `True` / `False`）。这条路径能逐层对上，就判为「非幻觉」；对不上（例如编出 `source='local'`）就是幻觉，可以自动计数。

![AST 子树匹配判定幻觉的完整例子](figures/pages/p043.png)

**图 19**：原讲义 p.43（整页保留）。**读图重点**：左半把一次 `torch.hub.load(...)` 调用逐层解析成语法树，右半是 API 库里的合法子树。**结论**：调用链逐层能在 API 库树里对上（橙色路径）就记为合法，对不上即判幻觉。

但**边界**也很清楚——名字与参数都合法，不表示语义用对了，把 `units` 填成 `"celsius"` 仍可能通过结构匹配；反过来，合法调用也可能用错库或选错模型。AST 判的是「结构真实性」，不是「任务相关性」。

### 2.6 训练式工具学习：意义三层与小结

1. **没有它会怎样**：工具一多，模型会编造参数或引错库（课件 p.39），调用执行即失败。
2. **它怎么补上**：Toolformer 用损失差自动造标签，ToolkenGPT 换表示、ToolLLM 扩数据、Gorilla 加检索鲁棒性与结构校验。
3. **凭什么更好**：失效模式证据——loss 过滤能把无用调用剔除（−1.23 被丢），AST 匹配能把编造参数变成可自动检测的错误。

| 路线    | 更优的条件               | 代价                  |
| ----- | ------------------- | ------------------- |
| 训练进权重 | 工具集固定、离线 / 低延迟、模型可控 | 每新增 API 要重训；标签构造有成本 |
| 运行时契约 | 工具频繁变动、跨团队跨宿主、需要发现  | 多一层协议与校验；工具描述本身要可信  |

两条路线是**可择一 · 可并存**：上表两行的「更优的条件」互不包含，也可以同时成立——同一个工具可以由 MCP Server 用 `inputSchema` 描述、由 Host 走 Function Calling 校验派发、背后调 REST 接口，而发起调用的模型本身还可以是训练过的。

两条路线各自没覆盖到的职责，就是第三节的切入点。

---

## 三、把说明书搬到运行时：REST → Function Calling → MCP

> **本节要回答的问题**：为什么每加一个 API 就重训一次不可接受？机器可读的工具契约到底带来了什么，MCP 又比「给每个工具写个 JSON Schema」多做了什么？

> **精髓句**：标准接口把「工具怎么调用」从模型权重搬成运行时可校验、可发现的机器可读契约，于是同一个工具写一次就能被任意模型、任意宿主调用；没有这份契约，新增工具只能改模型或改代码——而契约本身并不执行工具，执行与授权仍归宿主。

### 3.1 没有它会怎样：改模型适配工具 vs 改描述适配模型

课件 p.47 把两条路摆得很直白：Toolformer / ToolkenGPT / Gorilla 是「改模型去适配工具」——每来一个新 API 就要再训练；REST / Function Calling / MCP 是「改工具的描述方式」——在运行时给一份 schema，任何模型都能用。

真实系统里 API 每天在变、分属不同团队、还要跨好几个客户端，重训显然跟不上。

课件 p.48 把三层接口的定位写成了三个词，并给每层列了四条要点（机制见 §3.2–3.3）：

- **Human-facing · REST API**：endpoints + docs；每个服务各自做 auth；模型必须读文档、手写请求；**没有机器可读的契约**。
- **Model-facing · Function Calling**：每个工具一份 JSON schema；模型输出 name + args；harness 校验并派发；但 **schemas 住在 codebase 里**（换宿主就要重接）。
- **Ecosystem-facing · MCP**：一套协议对任意 client；Server 暴露 tools、resources、prompts；**运行时发现**；write once, reuse across hosts。

同页还给出三层各自的代表性报文：`GET /v1/weather?city=SF`、`{"name":"get_weather","arguments":{"city":"SF"}}`、`tools/list → tools/call`——从「人读文档」到「模型填表」再到「协议发现」，变的始终是**契约放在哪**。

![三层标准接口的定位与要点](figures/pages/p048.png)

**图 20**：原讲义 p.48（整页保留）。**读图重点**：三栏分别是给人读的 REST、给模型填的 Function Calling、给生态用的 MCP，底部各配一条代表性报文。**结论**：契约从文档搬到每工具 JSON schema、再搬到统一协议，描述与发现逐步交给运行时。

这两条路线是**可择一 · 可并存**（笔记补充，呼应 §2.6）：训练式在工具集固定、离线运行、延迟预算极紧、模型完全可控时仍有优势，且训练过的模型照样可以读运行时 schema；运行时契约赢在工具频繁变动、跨团队与跨宿主复用。

### 3.2 从手写请求到 schema 派发：同一个天气查询

同一个问题、同一份天气服务，只换「参数契约是否机器可读」，结果就不同：

![同一个天气查询：手写 REST 与 schema 派发](figures/redraw/p050-schema-contract.svg)

**图 21**：参考原讲义 p.49–50（完整重绘）。左栏为**教学演示，非课件实测**（`citi` → 400）；课件 p.49 真实示例是 `?city=Stanford` → `200 {"temp_f": 74}`，右栏按 schema 校验。**判断**：猜接口变成按契约填表。

**REST API**（课件 p.49）：`GET https://api.weather.com/v1/current?city=Stanford` → `200 {"temp_f": 74, "conditions": "sunny"}`；GET / POST / PUT / DELETE 分别读写改删。限制写在课件上：模型必须自己知道 URL、参数名和响应形状，而文档是给人看的，不是给程序校验的。

**Function Calling**（课件 p.50）：宿主把每个工具描述成 JSON Schema（`name`、`description`、`parameters.properties`、`required`），模型输出 `{"tool_call": {"name": "get_weather", "arguments": {"city": "Stanford"}}}`；harness 按 schema 校验后派发，结果再交还模型。图 21 右栏的 `Validate ✓ → Dispatch` 就是这层校验。课件给的限制是「为一个 API 写的工具，换下一个 API 要重写」——问题不在 schema 本身，而在**工具定义与宿主代码绑死、换个客户端就得重接一遍**；这正是 MCP 要解决的。


### 3.3 Model Context Protocol, MCP：把「发现」也变成协议

**Model Context Protocol, MCP（模型上下文协议）** 是这一讲唯一需要单独展开的协议名：它不执行工具，只规定工具如何被暴露、发现与调用。课件 p.51–52 分了两层：

- **角色层**：MCP Host（AI 应用，如 Claude Desktop、IDE）内部可以有多个 MCP Client；每个 Client 与一个 MCP Server 之间是**一条专属连接**（dedicated connection）；Server 可以是本地的（Filesystem、Database）也可以是远程的（Sentry）。Server 除了 tools 还能暴露 resources 与 prompts。
- **消息层**：基于 JSON-RPC 2.0。`tools/list` 回答「你有哪些工具」，返回每个工具的 `name`、`title`、`description`、`inputSchema`（课件 p.53 示例还带 `ttlMs`）；`tools/call` 回答「用这些参数跑这个工具」，返回 `content` 数组，由 Host 交还给 LLM（课件 p.54）。

把两层画在一张图里，才能看清「谁连谁、谁发消息」：

![MCP 角色与两次核心消息](figures/redraw/p052-mcp-arch.svg)

**图 22**：参考原讲义 p.52–54（完整重绘）。**读图重点**：每个 Client 各连一个 Server；`tools/list` 返回带 `inputSchema` 的清单、`tools/call` 按其校验。**判断**：协议发现与描述，执行留在 Server。

把图 22 下半的两条消息展开成报文，才能看清「契约」具体长什么样（字段照课件 p.53–54）：

**`tools/list`：发现有哪些工具**

```json
// tools/list：Host 问「你有哪些工具？」
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{"_meta":{}}}
// 响应：一份带 inputSchema 的清单，还带 ttlMs 缓存时间
{"id":2,"result":{"tools":[
  {"name":"weather_current","title":"Weather Information",
   "description":"Current weather for a location",
   "inputSchema":{"type":"object",
     "properties":{"location":{"type":"string"},
                   "units":{"enum":["metric","imperial"]}},
     "required":["location"]}},
  {"name":"calculator_arithmetic"}],"ttlMs":300000}}
```

**`tools/call`：按发现到的 schema 执行**

```json
// tools/call：Host 说「用这些参数跑这个工具」
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{
  "name":"weather_current",
  "arguments":{"location":"Stanford","units":"imperial"},
  "_meta":{}}}
// 响应：content 数组，由 Host 交还给 LLM
{"id":3,"result":{"content":[{"type":"text",
  "text":"Current weather in Stanford: 68°F, partly cloudy, wind W 8 mph"}]}}
```

三处细节值得记住：`inputSchema` 仍是 **JSON Schema**（所以 MCP 没有取代 Function Calling，只是把 schema 搬到了协议里）；`units` 用 `enum` 把取值域也写进契约，模型就不必猜 `"celsius"` 还是 `"metric"`；`ttlMs: 300000` 说明工具清单**可以缓存**，发现不是每次对话都要重跑。返回值是 `content` 数组而非裸字符串，也给图片、结构化结果留了位置。

课件 p.55 给了一个很实用的落地例子：用 `httpx.AsyncClient` 从课程 LMS 拉 `/openapi.json`，交给 `FastMCP.from_openapi(openapi_spec=spec, client=api, name="Course MCP")`，**直接由 OpenAPI 描述生成 MCP 工具**，不必逐个手写定义：`GET /assignments → list_assignments`、`GET /submissions → get_submissions`、`POST /grade → post_grade`。这条路径也解释了 §3.5 说的「REST 往往是 MCP 背后真正的实现方式」。p.56 再把认证拆成两侧：**inbound**（Agent → Server，用 `AGENT_TOKEN` 校验调用者是谁）与 **outbound**（Server → LMS REST API，用 `LMS_TOKEN` 访问后端）——两份凭据不能混用，否则「谁能调工具」和「工具能访问什么」会被同一个权限糊成一团。

**规范的补充与边界**（Model Context Protocol, *Tools* 章节，2025-11-25 修订；笔记补充）：支持 tools 的 Server 必须声明 `tools` capability，`listChanged` 表示工具清单变化时会发通知，`tools/list` 支持分页；规范还明确要求应用 SHOULD 提供清晰的 UI 显示暴露了哪些工具、调用时给出视觉指示，并**保留人工拒绝调用的能力**。同时客户端 MUST 把工具注解（annotations）当作不可信输入，除非来自可信 Server——这条直接决定了下一节的工程清单。

### 3.4 工程落地清单：契约之外的六件事

schema 只解决「参数长得对不对」。真上线还要补六件事（课件 p.50、p.56 + MCP 规范 + 笔记补充）：

| 环节    | 常见坑                   | 对策                                               | 来源                     |
| ----- | --------------------- | ------------------------------------------------ | ---------------------- |
| 参数校验  | 缺必填、类型错、单位混用          | 派发前按 JSON Schema 校验；把结构化错误回传模型重试                 | 课件 p.50 + 笔记补充         |
| 幂等与重试 | 超时后重复提交，订单被改两次        | 写操作带幂等键；区分「连接失败」与「工具执行失败」                        | MCP 规范 + 笔记补充          |
| 权限    | 一个 token 打通内外         | inbound / outbound 凭据分离、最小权限                     | 课件 p.56                |
| 人工确认  | 不可逆的写操作被自动执行          | human-in-the-loop，明确确认 UI                        | MCP 规范（SHOULD）         |
| 描述可信度 | 工具描述 / 注解被污染，变成提示注入入口 | 注解视为不可信输入；写操作二次确认                                | MCP 规范 + Lecture 03 §5 |
| 观测    | 出错后无法复现               | 记录每次 call 的 name / arguments / result / 耗时 / 错误码 | 笔记补充                   |

图 12 的第 ③ 步、图 21 右栏的校验、上表第一行其实是同一件事的三个视角：**模型输出永远是待校验的意图，不是已发生的动作**。

### 3.5 标准接口与运行时契约：意义三层与小结

1. **没有它会怎样**：每新增 API 都要重训或重写宿主代码；手写请求猜错参数名直接 400（图 21 左栏）。
2. **它怎么补上**：JSON Schema 让校验可执行，`tools/list` 让发现发生在运行时，Host / Client / Server 分层让同一工具跨宿主复用（图 22）。
3. **凭什么更好**：结构论证——契约把「工具知识」从模型参数里外置，工具变化的代价从「重训一次模型」降为「改一份描述」；且校验在确定性代码里，比让模型自查可靠。

| 接口层              | 面向谁                  | 契约在哪                                   | 剩下的问题                |
| ---------------- | -------------------- | -------------------------------------- | -------------------- |
| REST API         | 人（Human-facing）      | 文档 / URL 约定                            | 模型得猜参数名与响应形状         |
| Function Calling | 模型（Model-facing）     | 每个工具一份 JSON Schema，schemas 住在 codebase | 工具定义与宿主代码绑死，换个客户端要重写 |
| MCP              | 生态（Ecosystem-facing） | 协议 + 运行时发现 `tools/list`                | 不保证描述可信；权限、确认、执行仍归宿主 |

这三行是**可以叠起来的三层**：MCP Server 暴露的 `inputSchema` 仍是 JSON Schema，Host 内部通常仍走 Function Calling，而 REST 往往是工具背后真正的实现方式。表里「剩下的问题」指每一层各自没覆盖到的职责。

接口解决了「调得对不对」的描述问题，但没回答「系统到底稳不稳」。第四节把尺子换到结果上。

---

## 四、怎么评测：从「调对一次」到「每次都调对」

> **本节要回答的问题**：一次调用看起来对了，为什么还不够？三个基准各自测什么，pass^k 怎么算、为什么它比平均成功率更贴近真实部署？

> **精髓句**：工具调用会改变真实状态，所以评测的尺子必须从「这次输出像不像对的」换成「连续多次是否都把状态改对」；pass^k 把「偶尔成功」与「可部署的可靠」分开，没有它，一次成功会被误当成稳定能力。

### 4.1 没有它会怎样：61.2% 与不到 25%

τ-bench（Yao et al., 2024）报告：gpt-4o 用 function calling 在 τ-retail 的 $\text{pass}^1 = 61.2\%$，但 $\text{pass}^8 \lt 25\%$（摘要结论，课件 p.65 的曲线也显示 pass^k 随 k 迅速下滑）。只看单次准确率，会以为「六成任务能做」；换成「同一任务连做 8 次都成功」，不到四分之一。客服场景里一次改错订单就是真实损失，**平均成功率高不等于可以上线**。

![τ-bench 的 pass^1 实测与 pass^k / pass@k 曲线](figures/pages/p065.png)

**图 23**：原讲义 p.65，来源 Yao et al. (2024) τ-bench（整页保留）。**读图重点**：5 个模型各一条 $\text{pass}^k$ 实线与 $\text{pass@}k$ 点线。**结论**：$k$ 越大实线越降、点线升到约 95，图上无置信区间。


### 4.2 三个基准，三把不同的尺

**Berkeley Function Calling Leaderboard, BFCL（伯克利函数调用排行榜）**（Patil et al., ICML 2025；课件 p.58–60）：用 AST 离线评测、真实函数执行评测、以及多步多轮的状态评测三种方式；覆盖 multiple functions、parallel functions 和 **relevance detection**（当提供的工具都不相关时，正确行为是拒绝而不是硬调），还跨 Python / Java / C++ / SQL 等语言。课件 p.58 是 **2025 年 11 月的榜单快照**，列分四组：Overall Acc 与 Cost ($)、Agentic（Web Search / Memory）、Multi Turn、Single Turn（Non-live AST / Live AST）。前五名依次是 Claude-Opus-4-5-20251101 (FC)、Claude-Sonnet-4-5-20250929 (FC)、Gemini-3-Pro-Preview (Prompt)、GLM-4.6 (FC thinking)、Grok-4.1-fast-reasoning (FC)；模型名后带 `(FC)` 或 `(Prompt)`，说明**同一模型的不同调用方式也分开排名**。

这组数字本身就是「**不能用 Overall Acc 一个数选型**」的证据：第 3 名 Gemini-3-Pro-Preview 的 Non-live AST 90.65 是全场最高，Overall Acc 却只排第 3，Cost 298.47 是第 4 名 GLM-4.6（4.64）的 60 多倍；单轮 AST 普遍 87–91，Multi Turn 却只有 58–68，说明**多轮是另一道坎**。另外这是快照，模型和分数会变。

![BFCL 榜单 2025-11 快照](figures/pages/p058.png)

**图 24**：原讲义 p.58（整页保留；2025-11 快照）。**读图重点**：列分 Overall、Agentic、Multi Turn、Single Turn，模型名后缀标 (FC) / (Prompt)。**结论**：单轮 AST 87–91，多轮 58–68，多轮明显更难。

p.60 把三类调用各给了一个最小例子，读一遍就明白「评测项」为什么必须分开：

| 类别                        | USER                     | FUNCTIONS                | 正确的 AGENT 输出                                                   |
| ------------------------- | ------------------------ | ------------------------ | -------------------------------------------------------------- |
| Multiple Functions 多选一    | What is 2 + 3?           | `add(a, b)`、`mult(a, b)` | `add(a=2, b=3)`                                                |
| Parallel Functions 并行     | What is (2+3) and (4+5)? | `add(a, b)`              | `add(a=2, b=3)`, `add(a=4, b=5)`                               |
| Relevance Detection 相关性判断 | What is 2*3?             | `add(a, b)`              | 不硬调：`Error: request is multiplication; only add is available.` |

第三行最容易被忽略：**没有合适工具时，正确行为是明确拒绝**，而不是挑一个最接近的凑合。

**ToolBench / ToolLLM**（Qin et al., 2023；课件 p.61–62）：论文报告 16,464 个真实 RESTful API、49 个类别（课件标题只写 “16k Real APIs”），指令分单工具、同类多工具、跨集合多工具三层；解题路径用 ChatGPT 配合深度优先搜索式决策树标注，另配 ToolEval 自动评测与 neural API retriever。测的是**规模与组合**：面对上千个没见过的 API，能不能选出对的几个并按顺序调完。

课件 p.62 的构造图把「16k」拆成可核对的两半：左半是 RapidAPI 的 **Category → Tool → API** 三层（例：Movies → Streaming Availability → GET Services / GET Search By Title / GET Genres），并展示一份 API Documentation 的六个字段——`API Name`、`API Description`、`Required Parameters`、`Optional Parameters`、`Code Snippets`、`Example Response`；右半是三类指令的采样方式（Single-tool、Intra-category multi-tool、Intra-collection multi-tool）以及「采样若干 API → 拼成 instruction → 标注 Relevant APIs」的流程。**口径说明**：课件 p.61 写的是 “Crawl 6000+ real-world APIs from RapidAPI”，两页标题写 “16k Real APIs”，课件本身没解释两者如何换算；16,464 这个精确数字出自 Qin et al. (2023) 论文，不是课件图面读数。

![ToolBench 数据构造与评测流程](figures/pages/p061.png)

**图 25**：原讲义 p.61（整页保留；引 Qin et al., 2023）。**读图重点**：从 RapidAPI 抓取、生成指令、标注解路径，再分出 ToolLLaMA 与 ToolEval。**边界**：16k 与 `Crawl 6000+` 口径不同，16,464 出自论文。

![ToolBench 16k API 的构造图](figures/pages/p062.png)

**图 26**：原讲义 p.62（整页保留；引 Qin et al., 2023）。**读图重点**：左半是 Category → Tool → API 三层与文档字段，右半是三类指令的采样流程。**结论**：指令从单工具扩到跨集合多工具，落点是具体 API 与文档字段。

**τ-bench**（Yao et al., 2024；课件 p.63–66）：Tools / Agent / User 三方——Agent 拿到领域 API 与一份写进 system prompt 的 domain policy，与 LLM 模拟的用户多轮对话，最后**按数据库最终状态**和标注的目标状态比对判分（二值奖励），不是比答案文本像不像。两个域的规模见课件 p.64：τ-retail 500 users / 50 products / 1,000 orders、7 个写工具 + 8 个非写工具、115 个任务；τ-airline 500 users / 300 flights / 2,000 reservations、6 个写工具 + 7 个非写工具、50 个任务。

课件 p.63 的 τ-airline 改签轨迹用表比流程图更清楚，因为要看的是**每一步有没有改状态**（笔记补充：把「读库 / 写库 / 询问」三类动作分开）。例子的订单号是 `JK9O19`（照课件图面录入），两个 API 分别是 `get_reservation_details` 与 `cancel_reservation`：

| 步骤 | 谁发起   | 动作                             | 对数据库的影响                      |
| -- | ----- | ------------------------------ | ---------------------------- |
| 1  | User  | 「想把最近一趟去 SF 的订单改成当天 LA」        | 无                            |
| 2  | Agent | 读订单详情                          | 读库：确认是 basic_economy         |
| 3  | Agent | 按 policy 说明不可改但可取消重订，并**询问用户** | 无                            |
| 4  | User  | 「那就取消吧」                        | 无                            |
| 5  | Agent | 调取消接口                          | 写库：`{'status': 'cancelled'}` |

课件 p.63 的 setup 图还给了三层各自的内容，值得照抄下来当「评测环境长什么样」的样本：Tools 层是 `get_user_details`、`book_reservation`、`cancel_reservation`、`update_reservation_flights` 这类领域 API；Agent 的 system prompt 里写着 **domain policy**（当前时间 `2024-5-15 15:00:00 EST`、basic economy cannot be modified、basic economy cannot be cancelled after 24 hours of booking 等，图注标明更多规则省略）；User 的 system prompt 里写着 **user instruction**（ persona `mia_li_2017`、想把最近一趟飞 SF 的订单改成当天飞 LA、若不可改则取消重订、回答要简洁）。也就是说，**规则不是给评分脚本的，是给 Agent 读的**；用户也不是真人，而是带 persona 的模拟用户。

![τ-bench 的三方 setup 与改签轨迹](figures/pages/p063.png)

**图 27**：原讲义 p.63（整页保留；引 Yao et al., 2024）。**读图重点**：左半是三方 setup，右半改签轨迹用读库 / 写库标出状态变化。**结论**：轨迹按读库 → 询问 → 写库推进，`{'status': 'cancelled'}` 落在数据库里。

这个设计的厉害之处是：答案说得再漂亮，只要订单没被改成目标状态就是 0 分；反过来也逼出了「该问用户时不能自己假设」这条能力。论文还报告了一处反直觉的消融：把 domain policy 从 system prompt 拿掉，τ-retail 只掉约 4.4 点，规则更复杂的 τ-airline 掉约 22.4 点——**规则越复杂，越依赖策略遵循**（Yao et al., 2024, Table 3；扩展来源，具体数字回原文核对）。

三者**不是替代关系**：BFCL 测「调用本身对不对」，ToolBench 测「大规模真实 API 上会不会组合」，τ-bench 测「对话里是否可靠且守规则」。一个要上线的系统通常三边都要看。

### 4.3 pass^k 与 pass@k：公式、符号与手算

课件 p.64 给了两个式子（记号沿用课件，$\text{task}$ 下标表示在任务集上取平均）：

$$
\text{pass}^k = \mathbb{E}_{\text{task}}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right]
$$

$$
\text{pass@}k = 1 - \mathbb{E}_{\text{task}}\left[\frac{\binom{n-c}{k}}{\binom{n}{k}}\right]
$$

**符号逐个解释**：$n$ 是同一个任务独立重复试验的次数，$c$ 是其中成功的次数，$k$ 是一次检验里抽多少次试验，$\binom{\cdot}{\cdot}$ 是组合数，$\mathbb{E}_{\text{task}}[\cdot]$ 表示在任务集上求平均。$\text{pass}^k$ 是「抽 $k$ 次**全都成功**」的概率，$\text{pass@}k$ 是「抽 $k$ 次**至少一次成功**」的概率。

**定义边界**：要求 $k \le n$；当 $c \gt n-k$ 时不可能抽出 $k$ 个全失败的试验，故 $\text{pass@}k = 1$；当 $k = 1$ 时两者都等于 $c/n$，也就是平均成功率——这正是两条曲线分岔的起点。

**手算例**（笔记补充，演示值）：某任务跑 $n = 10$ 次，成功 $c = 8$ 次，取 $k = 2$。

$$
\text{pass}^2 = \frac{\binom{8}{2}}{\binom{10}{2}} = \frac{28}{45} \approx 0.622,\qquad \text{pass@}2 = 1 - \frac{\binom{2}{2}}{\binom{10}{2}} = 1 - \frac{1}{45} \approx 0.978
$$

抽两次「至少一次成功」几乎必然（97.8%），但「两次都成功」只有 62.2%。工具会改数据库，用户要的是后者，所以**有副作用的场景该看 $\text{pass}^k$**。

![pass^k 与 pass@k 随 k 分岔](figures/redraw/p064-passk-curve.svg)

**图 28**：笔记示意图（$n=10$、$c=8$，教学演示非课件实测；公式见 p.64）。**读图重点**：$k=1$ 时两线交于 0.8，之后 $\text{pass}^k$ 降、$\text{pass@}k$ 升。**边界**：缺口是「偶尔成功」与「稳定可靠」之差，公式假设各次独立。

课件 p.66 还给了 τ-bench 的完整演化时间线：2024-06 原始版（Retail / Airline 两域，用 $\text{pass}^k$ 评可靠性）→ 2025-06 **τ²-bench**（dual control：用户自己也能作用于世界，Agent 只能引导用户执行其权限内的步骤；新增 Telecom 域）→ 2026-02 **任务审计**，修正 airline / retail 里 50+ 个任务的期望动作、含糊指令与不可能约束 → 2026-03 **τ-voice**（实时全双工语音，带打断、口音、背景噪声，覆盖 Retail / Airline / Telecom / Banking）与 **τ-knowledge**（约 700 份文档的知识库上检索并套用政策，新增 Banking 域）。这说明**评测本身也在随部署形态演化**，读任何榜单都要先看版本与日期。

![τ-bench 演化时间线](figures/pages/p066.png)

**图 29**：原讲义 p.66（整页保留）。**读图重点**：时间线从 2024-06 τ-bench 两域与 pass^k，经 τ²-bench dual control、2026-02 任务审计，到 τ-knowledge 与 τ-voice。**结论**：域、交互形态与评测口径随时间扩展。

### 4.4 失败模式：按层归因，别一律调 prompt

课件 p.67 把失败分成三类，配上前面各节的机制可以逐条对症（对策列为笔记补充）：

![工具使用的三类失败与对策](figures/redraw/p067-failure-map.svg)

**图 30**：参考原讲义 p.67（完整重绘）。**读图重点**：三类失败分属 Single call、Multi-step chain、Conversation 三个阶段。**判断**：三类失败分属三个阶段，图内另给各阶段对策（笔记补充）；失败出现在哪个阶段，检查点就落在哪一层。

还有一条跨三类的安全边界（Lecture 03 §5 已展开，此处只点因果）：**工具返回的内容也是不可信输入**——检索到的网页、API 返回的描述里都可能夹带指令，经第 ⑤ 步回填后就能改变模型下一步决策。所以写操作必须二次确认，工具注解按 MCP 规范视为不可信，观测日志要留全。

### 4.5 工具使用评测：意义三层与小结

1. **没有它会怎样**：只看单次准确率，会把 61.2% 误读成「可上线」，而连续 8 次成功率不到 25%。
2. **它怎么补上**：BFCL 校验调用结构、ToolBench 覆盖规模与组合、τ-bench 用数据库状态判分；pass^k 把「多次全成功」量化。
3. **凭什么更好**：失效模式证据——答案文本像不等于状态改对，状态比对不可被话术绕过；pass@k 允许「k 次里只成功 1 次」，与有副作用的部署目标正好相反。

| 指标 / 基准                 | 回答什么               | 不该拿来回答什么     |
| ----------------------- | ------------------ | ------------ |
| BFCL Overall Acc        | 单次 / 单轮调用结构对不对     | 长程可靠性、真实业务成本 |
| ToolBench / ToolEval    | 在大量真实 API 上能否选对并组合 | 对话中是否守住策略    |
| τ-bench $\text{pass}^k$ | 同一任务连续 k 次是否都成功    | 单次调用的语法正确率   |
| $\text{pass@}k$         | k 次里能否至少成功一次       | 有副作用场景的可部署性  |

---

## 五、动手验证：把「选哪种调用方式」变成有数据的决策

> **本节要回答的问题**：如果要在自己的项目里选训练式、Function Calling 还是 MCP，怎么用一个小实验而不是凭感觉决定？（笔记补充，非课件内容）

固定 20 个任务，其中一半是需要写操作的（改订单、发通知），一半只读（查天气、算总价）；三种条件各跑 4 次（$k = 4$）：

| 条件               | 变的是什么                         | 记什么              |
| ---------------- | ----------------------------- | ---------------- |
| 纯 prompt 手写调用    | 无 schema、无校验                  | 参数错误率、400/500 次数 |
| Function Calling | 有 JSON Schema + harness 校验    | 校验拦截数、重试后成功率     |
| MCP 运行时发现        | 先 `tools/list` 再 `tools/call` | 发现耗时、错选工具数       |

四个数要一起看：单次成功率、参数错误率、$\text{pass}^4$、平均延迟。按本讲的判断，**只读任务看单次成功率就够，写操作任务必须看 $\text{pass}^4$**；若 Function Calling 把参数错误率压到 0 但 $\text{pass}^4$ 仍低，问题就不在契约层，而在 §4.4 的中列（顺序与恢复）。这套实验不依赖大模型训练，一个下午就能跑完，正好复现第二节到第四节的整条因果链。

---


## 六、常见误区与自测

| 考点                           | 常见答错                                | 正确答法                                                                  | 考查意图             |
| ---------------------------- | ----------------------------------- | --------------------------------------------------------------------- | ---------------- |
| 工具调用是谁在执行                    | 「模型能写代码，所以 calculator 是模型内部算出来的」    | 模型只产出 `name` + `arguments`；校验、派发、执行都在宿主与外部程序，结果回填上下文                  | 是否分清决策与执行这两个主体   |
| 为什么不能用多塞文档代替工具               | 「上下文够长，多塞点文档模型就该用得上」                | 文档放中间会 Lost in the Middle 且窗口越长越明显、10–20 篇后性能饱和、引用也会幻觉；工具换的是执行者，不是文本量 | 是否分清「补知识」与「换执行者」 |
| Toolformer 的过滤依据             | 「只要语法合法就该保留，因为合法调用总有用」              | 按后续 token 的 loss 是否下降过滤；语法合法但帮不上后文的调用会被丢（−1.23）                       | 是否理解自监督标签来自损失差   |
| 6B Toolformer 与 175B GPT-3   | 「全面反超，说明工具能取代规模」                    | 只在 Math / Temporal 等需外部信息的任务反超；QA 仍落后、Multilingual 无提升                | 是否会按任务分口径读实验表    |
| 训练式与标准接口的关系                  | 「有了 MCP，Toolformer / Gorilla 就被淘汰了」 | 不是同一把尺子：训练式在工具集固定、离线 / 低延迟时仍占优；运行时契约赢在频繁变动与跨宿主复用，两者可并存                | 是否分清取舍、互补与线性升级   |
| Function Calling 的 schema 作用 | 「schema 只是给模型看的说明文字，照着写就行」          | schema 是宿主用来校验与派发的机器可读契约；不合规的输出要被拦下并回传重试                              | 是否分清「描述」与「校验」    |
| MCP 是不是执行器                   | 「MCP Server 负责执行工具并保证结果正确」          | MCP 只协议化发现 / 描述 / 调用；执行由 Server 背后的程序做，权限、确认与正确性由宿主负责                 | 是否分清协议层与执行层      |
| pass^k 与 pass@k              | 「pass@k 高说明系统可靠，可以上线」               | pass@k 允许 k 次里只成功 1 次；有副作用的工具要看 pass^k（k 次全成功）                        | 是否分清「至少一次」与「每次都」 |
| τ-bench 为什么用数据库状态判分          | 「用 LLM 打分更贴近用户感受，比状态比对好」            | 工具会改世界状态，答案像不等于订单改对；状态比对可验证、不易被话术绕过                                   | 是否理解可验证奖励的必要性    |
| Gorilla 是否全面第一               | 「Gorilla 准确率最高，所以全面优于 GPT-3.5」      | TensorFlow Hub 上 64.96 略低于 65.59；它赢的是准确率与幻觉率同时改善，且依赖 retriever 质量     | 是否会读同口径实验与其边界    |

---

## 七、引用

**课件来源**

1. Stanford CS329Z. Lecture 04: Tool Use & Function Calling. 原讲义 pp.1–68（PDF 页序）. [原始讲义](Lecture04%EF%BC%9ATool%20Use%20%26%20Function%20Calling.pdf)
2. Wang, Z. et al. What Are Tools Anyway? A Survey from the Language Model Perspective. 2024. arXiv:2403.15452（原讲义 p.18 的工具定义）.
3. Liu, N. F. et al. Lost in the Middle: How Language Models Use Long Contexts. 2023（原讲义 p.6–7、p.9 的上下文与引用幻觉）.
4. Dziri, N. et al. Faith and Fate: Limits of Transformers on Compositionality. NeurIPS, 2023. arXiv:2305.18654（原讲义 p.16 的复杂度曲线）.
5. Gorilla 团队. Berkeley Function Calling Leaderboard 快照, 2025-11（原讲义 p.58）. <https://gorilla.cs.berkeley.edu/leaderboard.html>

**扩展来源**

1. Schick, T. et al. Toolformer: Language Models Can Teach Themselves to Use Tools. NeurIPS, 2023. arXiv:2302.04761. <https://arxiv.org/abs/2302.04761>
2. Hao, S. et al. ToolkenGPT: Augmenting Frozen Language Models with Massive Tools via Tool Embeddings. NeurIPS, 2023（arXiv v4 于 2024-01 修订，课件标作 2024）. arXiv:2305.11554. <https://arxiv.org/abs/2305.11554>
3. Qin, Y. et al. ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs. 2023. arXiv:2307.16789. <https://arxiv.org/abs/2307.16789>
4. Patil, S. G. et al. Gorilla: Large Language Model Connected with Massive APIs. NeurIPS, 2024（预印本 2023）. arXiv:2305.15334. <https://arxiv.org/abs/2305.15334>
5. Patil, S. G. et al. The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models. ICML, 2025. PMLR 267:48371–48392. <https://proceedings.mlr.press/v267/patil25a.html>
6. Yao, S. et al. τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains. ICLR, 2025（预印本 2024）. arXiv:2406.12045. <https://arxiv.org/abs/2406.12045>
7. Model Context Protocol. Tools — Specification 2025-11-25. <https://modelcontextprotocol.io/specification/2025-11-25/server/tools>
8. Liu, N. F. et al. Lost in the Middle: How Language Models Use Long Contexts. TACL, 2024. arXiv:2307.03172. <https://arxiv.org/abs/2307.03172>
