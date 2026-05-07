
这是一份专为面试设计的精简回答指南，采用“核心结论+通俗解释”结构，助你快速组织语言、流畅作答：

### 一、上下文管理（Context Engineering）
- **有限窗口塞最多信息**：优先使用 `XML` 而非 `JSON`，XML 信息密度更高、更省 Token<sub index="1" url="https://zhuanlan.zhihu.com/p/1944462163109483408" title="上下文工程：让模型真正&ldquo;理解&rdquo;你的上下文 - 知乎专栏" snippet=""></sub>；剔除历史冗余，只保留核心指令与最新数据。
- **长上下文性能下降优化**：LLM 对长文本“中间段”注意力易衰减。采用异步压缩与在线/离线记忆协同机制<sub index="2" url="https://modelscope.csdn.net/68f6fe60a6dc56200e95f911.html" title="大模型开发者必看：上下文工程解决Agent性能瓶颈，收藏这篇就够了" snippet=""></sub>；关键信息强制置于首尾；用专用工具做智能摘要<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。
- **System Prompt vs 动态注入**：System Prompt 放**恒定规则**（人设、安全边界、输出规范）；动态注入放**变量内容**（用户新输入、检索文档、工具返回结果），避免上下文污染<sub index="1" url="https://zhuanlan.zhihu.com/p/1944462163109483408" title="上下文工程：让模型真正&ldquo;理解&rdquo;你的上下文 - 知乎专栏" snippet=""></sub>。
- **压缩与摘要**：采用“迭代精炼”策略，多轮逐步引导完成<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>；或调用轻量模型/独立任务对长文档先做“去粗取精”，仅将高相关片段喂给主模型<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。

### 二、结构化输出控制
- **JSON/Structured Output 原理**：模型在解码生成阶段，底层通过限定 Token 采样空间（仅允许输出符合预定义 Schema 的字符）强制对齐格式。
- **Output Parser 使用**：在 LLM 输出后加一层校验层（如 Pydantic），将字符串转为强类型对象。解析失败可自动触发重试或纠错。
- **处理模型“偷懒”**：① Prompt 中提供 Few-shot 示例强约束；② 开启模型原生结构化输出开关；③ 捕获解析异常，将“错误原因+原输出”原路返回要求模型自我修正。

### 三、模型选择与成本控制
- **场景选型**：简单问答/路由用轻量模型（如 7B-30B）；复杂推理/代码用旗舰大模型（如 235B+）<sub index="2" url="https://modelscope.csdn.net/68f6fe60a6dc56200e95f911.html" title="大模型开发者必看：上下文工程解决Agent性能瓶颈，收藏这篇就够了" snippet=""></sub>；检索场景搭配专用 Embedding/Reranker 模型提升准确率<sub index="8" url="https://grow.alibaba-inc.com/course/4810000000000188" title="课程《RAG 系统中的关键技术：从 Embedding 到 Reranker》" snippet="奇点星球「AICon」出品｜在整合大型语言模型（LLM）到我们的业务流程时，企业经常会遇到一些头疼的问题，比如怎样保持数据的时效性、避免幻觉现象，以及如何保护数据安全。为了解决这些问题，检索增强生成（RAG）技术应运而生，它不仅帮助我们克服了这些挑战，还引领了信息检索的新方向。虽然 RAG 系统及其科普非常流行，但在实际使用中，我们发现它&ldquo;入门容易，精通难&rdquo;。目前，业界的讨论主要集中在如何改进内容提取、文档分块，以及 Embedding 模型等技术，但很少有人提到提升搜索准确度的关键步骤&mdash;&mdash;那就是重新排名（Reranker）。我们将结合实际的项目经验，分享 Jina AI 是如何打造更高质量，更快的速度的 Reranker 模型。 从而将 Reranker 整合到 RAG 应用中可以显著提高生成答案的精确度。。 RAG 系统中的关键技术：从 Embedding 到 Reranker RAG 系统中的关键技术：从 Embedding 到 Reranker 体系化学习，就上奇点学堂！ 面向工程师、产品经理、数据分析师的大模型会议，聚焦大模型训练与推理、AI agent、RAG、多模态大模型等热门方向，为参会人员提供宝贵的交流学习、拓展人脉的机会，另一方面也为相关企业和机构提供一个展示自身实力和成果的舞台。, author name: 王峰, modified time: 2025-11-21"></sub>。
- **成本优化**：语义缓存拦截重复请求；小模型做意图分类/路由，大模型仅处理核心难点；严格裁剪上下文，减少无效 Token 消耗<sub index="1" url="https://zhuanlan.zhihu.com/p/1944462163109483408" title="上下文工程：让模型真正&ldquo;理解&rdquo;你的上下文 - 知乎专栏" snippet=""></sub>。
- **本地 vs API**：API 适合快速迭代、流量波动大、免运维场景；本地部署适合数据强隐私、调用量稳定且需深度微调的场景。

### 四、LangChain/LangGraph 原理
- **关系**：LangChain 是基础组件库（模型调用、工具链）；LangGraph 是上层状态机框架，专注构建带循环、分支、需持久化的复杂工作流<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。
- **Chain vs Agent**：Chain 是**固定流水线**（A→B→C）；Agent 是**动态决策器**（模型根据工具返回自主决定下一步，带循环反馈）<sub index="3" url="https://ifuryst.github.io/blog/2025/ce101-2-context-engineering-stack/" title="大模型上下文工程实践指南-第2章：上下文工程技术栈 - ifuryst" snippet=""></sub>。
- **状态机工作**：将流程抽象为有向图。节点(Node)执行动作，边(Edge)负责条件路由，全局共享的 State 在节点间单向传递<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。
- **Reducer 作用**：定义**新旧状态如何合并**（如覆盖、追加、列表拼接）。并发分支或循环更新时，没有 Reducer 会导致状态被意外覆盖或丢失<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。

### 五、Agent 核心架构模式
1. **ReAct**：推理→行动→观察交替。*适用*：需工具探索的未知问题。*优*灵活；*缺*易死循环、步数多。
2. **Plan-and-Execute**：先全局规划，再按步执行。*适用*：目标明确的长链路任务。*优*稳定；*缺*遇突发错误缺乏动态调整。
3. **Multi-Agent**：Lead 调度+专才分工（如编码Agent与审查Agent隔离通信）<sub index="1" url="https://zhuanlan.zhihu.com/p/1944462163109483408" title="上下文工程：让模型真正&ldquo;理解&rdquo;你的上下文 - 知乎专栏" snippet=""></sub>。*适用*：超复杂模块化任务。*优*上下文隔离；*缺*Token 消耗大、通信延迟高<sub index="1" url="https://zhuanlan.zhihu.com/p/1944462163109483408" title="上下文工程：让模型真正&ldquo;理解&rdquo;你的上下文 - 知乎专栏" snippet=""></sub>。
4. **状态图编排**：用图结构固化业务流。*适用*：企业级生产系统。*优*极高可控性、易排查；*缺*前期设计成本高。

### 六、LangGraph 进阶实战
- **Human-in-the-Loop**：在关键节点配置 `interrupt_before/after`。执行到此处自动暂停，状态落盘，等待人工 API 确认后再恢复。
- **Checkpointer**：本质是状态持久化组件（存 DB/Redis）。每次节点执行完自动打快照。*价值*：支持断点续跑、人工审核、故障回溯，避免长流程重头计算<sub index="6" url="https://cloud.tencent.com/developer/article/2634030" title="效果却越来越差？&mdash;&mdash; 解密LLM 的上下文窗口与注意力机制 - 腾讯云" snippet="**核心思想** ：在将文档交给最终任务的 AI 之前，先用另一个 AI（或同一个 AI 的另一次调用）对其进行**压缩和提炼** ，只保留与当前任务最相关的信息。**操作步骤** ：**优势** ：#### 策略 3：迭代精炼（Iterative Refinement）------渐进式引导**适用场景** ：你需要 AI 完成一个复杂的、多步骤的任务。**核心思想** ：不要在一个 Prompt 里塞入所有步骤和要求。采用&ldquo;**对话式** &rdquo;或&ldquo;**多轮** &rdquo;的方式，逐步引导 AI 完成任务。**操作步骤** ：**优势** ：### 四、工具与技巧：让优化自动化手动执行上述策略可能会有些繁琐。幸运的是，我们可以借助一些工具来自动化这个过程。TextSplitter、SummarizeChain 等组件，可以轻松实现分块和摘要。SmartContextCompressor 的 Skill。当你选中一段长文本并运行此 Skill 时，它会自动为你生成一个精炼的、可用于后续任务的上下文摘要。tiktoken 库来精确计算 Token 数，并自动进行分块。### 五、结语：做 AI 的&ldquo;指挥官&rdquo;，而非&ldquo;搬运工&rdquo;理解上下文窗口和注意力机制的局限性，是成为一名高效 AI 用户的关键一步。它教会我们，与 AI 协作不是简单地&ldquo;倾倒信息&rdquo;，而是一门**精巧的引导艺术** 。我们应该像一位优秀的指挥官，懂得如何将庞大的战场（任务）分解为清晰的战术指令（分块），如何从纷繁的情报中提炼出关键战报（摘要），以及如何一步步引导士兵（AI）完成最终的战略目标（迭代精炼）。放弃&ldquo;越多越好&rdquo;的执念，拥抱&ldquo;**少即是多** &rdquo;（Less is More）的智慧。你会发现，用更少的 Token，你反而能指挥 AI 创造出更大的价值。"></sub>。
- **并行分支控制**：定义并行边后，引擎自动异步调度子节点。通过 Reducer 安全合并结果，天然隔离竞态条件。
- **Subgraph 作用**：用于**逻辑模块化**。将复杂子流程封装为子图，主图仅调用。好处是上下文隔离、降低主图复杂度、便于团队并行开发。
- **图迁移不停机**：采用“状态兼容+灰度切换”。只要新旧图共享同一 State Schema 和 Checkpointer，可先跑影子流量验证，无误后通过路由层无缝切换，利用状态机特性实现热更新。



广告 JS SDK 的监控与排查是广告技术（AdTech）中的核心工程能力。由于 SDK 运行在不可控的 Publisher 环境中，需兼顾**性能、稳定性、合规性与可观测性**。以下提供一套工业级实践方案：

---
## 一、监控体系设计

### 1. 核心监控指标
| 类别 | 关键指标 | 说明 |
|------|----------|------|
| **性能** | SDK 初始化耗时、广告请求延迟（TTFB）、创意渲染时间、主线程阻塞时长、内存/CPU 峰值 | 避免拖慢首屏与交互 |
| **错误** | JS 异常率、网络失败率（超时/4xx/5xx/CORS）、曝光/点击上报失败率、iframe 加载失败率 | 区分 SDK 自身错误 vs 环境错误 |
| **业务** | 填充率（Fill Rate）、曝光率、点击率、可见率（Viewability ≥50% 且 ≥1s）、收入转化率 | 直接关联营收 |
| **环境** | 浏览器/设备分布、广告拦截插件命中率、隐私授权状态（TCF/USP/CCPA）、Publisher 域名分布 | 定位区域性/环境性故障 |

### 2. 数据采集方式
```js
// ✅ 推荐：非阻塞上报，页面关闭不丢失
function reportEvent(payload) {
  if (navigator.sendBeacon) {
    navigator.sendBeacon('/sdk/log', JSON.stringify(payload));
  } else {
    // 降级：1x1 图片 beacon 或 keepalive fetch
    new Image().src = `/sdk/log?d=${encodeURIComponent(JSON.stringify(payload))}&t=${Date.now()}`;
  }
}

// ✅ 错误捕获全覆盖
window.addEventListener('error', (e) => reportEvent({ type: 'js_error', msg: e.message, stack: e.error?.stack }));
window.addEventListener('unhandledrejection', (e) => reportEvent({ type: 'promise_reject', reason: e.reason }));

// ✅ 性能观测
const perfObserver = new PerformanceObserver((list) => {
  list.getEntries().forEach(entry => reportEvent({ type: 'perf', name: entry.name, duration: entry.duration }));
});
perfObserver.observe({ entryTypes: ['resource', 'navigation', 'longtask', 'layout-shift'] });
```

### 3. 监控工具选型
- **错误追踪**：Sentry / Bugsnag（支持 SourceMap、自定义 Breadcrumb）
- **RUM/性能**：Datadog RUM / New Relic Browser / 自研日志平台
- **广告验证**：IAS / DoubleVerify / Moat（可见性、品牌安全、无效流量）
- **会话回放**：LogRocket / FullStory（还原 Publisher 页面冲突）

### 4. 监控最佳实践
- **采样上报**：线上按 1%~5% 采样，异常请求 100% 上报
- **维度打标**：SDK 版本、Slot ID、Publisher ID、国家、UA、Consent 状态、广告格式（Banner/Video/Native）
- **隐私合规**：未获授权前不采集敏感数据，上报链路脱敏（移除 URL 参数中的 PII）
- **告警策略**：同比/环比突增、阈值告警（如曝光失败率 >5%）、多指标关联告警（延迟↑ + 失败率↑）

---
## 二、问题排查流程

### 1. 标准化排查步骤
```mermaid
graph LR
A[明确现象] --> B{影响范围?}
B -->|全局| C[检查 SDK 版本/CDN/广告源]
B -->|单站点| D[抓包+DevTools+Publisher 环境]
C --> E[灰度回滚/热修复]
D --> F[复现最小环境]
F --> G[逐层验证: 初始化→请求→渲染→事件→上报]
G --> H[定位根因并输出修复方案]
```

### 2. 常见故障场景与排查点
| 现象 | 高频根因 | 排查命令/方法 |
|------|----------|---------------|
| **广告不展示** | 填充率低、尺寸不匹配、广告拦截、CSP 限制、`iframe sandbox` 严格、元素 `visibility:hidden` 或高度为 0 | `console.table(performance.getEntriesByType('resource'))` 查加载状态；检查 `X-Frame-Options` / `Content-Security-Policy`；`getBoundingClientRect()` 验可见性 |
| **点击无上报** | 事件被 Publisher CSS `pointer-events:none` 覆盖、`z-index` 遮挡、Consent 未授权、URL 重定向丢失参数 | DevTools → Elements → Event Listeners；检查 `__tcfapi` / `uspapi` 状态；抓包看请求是否发出 |
| **页面卡顿/掉帧** | 同步 XHR、大体积创意未懒加载、频繁 `offsetHeight` 触发 reflow、内存泄漏（未清定时器/DOM 引用） | Performance 面板录制；Memory → Heap Snapshot 对比；搜索 `sync: true` / `document.write` |
| **曝光/点击数据丢失** | 页面关闭过快、CORS 拦截、Adblock 拦截上报域名、网络波动 | 改用 `sendBeacon`；上报域名加入 Publisher 白名单；重试机制（指数退避 + 最多 3 次） |

### 3. 排查工具与技巧
- **SDK Debug 模式**：提供 `?ad_debug=1` 参数，打印完整生命周期、网络请求、DOM 挂载状态、Consent 决策树
- **代理抓包**：Charles / Fiddler / Wireshark，篡改响应模拟 `403`/`timeout`/空创意，验证降级逻辑
- **远程调试**：Chrome `chrome://inspect`（移动端）、Safari Web Inspector、Weinre（老旧设备）
- **灰度对比**：通过 Feature Flag 切换新旧版本，对比同一 Slot 的曝光延迟、错误率、渲染成功率
- **Publisher 协作**：要求提供完整请求日志、网络 HAR 文件、控制台截图、页面 HTML/CSS 片段

### 4. 兜底与自愈机制
```js
// 示例：请求超时降级 + fallback 广告
async function loadAd(slotConfig) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), 3000);
  try {
    const res = await fetch(slotConfig.endpoint, { signal: controller.signal });
    clearTimeout(timeoutId);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    clearTimeout(timeoutId);
    // 降级：展示占位图 / 历史缓存创意 / 内部 fallback 广告源
    renderFallback(slotConfig);
    reportEvent({ type: 'ad_fallback', reason: err.message });
  }
}
```

---
## 三、关键注意事项

| 维度 | 要求 | 说明 |
|------|------|------|
| **隐私合规** | TCF 2.0 / USP / GDPR / CCPA | 未授权不调用广告接口，不上报设备指纹，提供 `destroy()` 清理接口 |
| **性能底线** | 初始化 ≤100ms，不阻塞 `DOMContentLoaded`，主线程单次任务 ≤50ms | 异步加载、按需懒加载创意、使用 `requestIdleCallback` / `setTimeout` 拆解任务 |
| **对抗拦截** | 随机子域名、内联关键逻辑、提供无 JS 降级方案 | 不依赖 `document.write`，避免硬编码广告域名 |
| **版本管理** | 语义化版本、向后兼容 ≥2 个大版本、废弃 API 预警 6 个月 | 提供版本健康度面板，强制升级仅用于安全漏洞 |
| **Publisher 接入** | 明确 DOM 容器要求、CSS 冲突规避指南、Consent 集成示例 | 提供沙箱测试环境、SLA 响应承诺（P0 2 小时内） |

---
## 📎 附：快速排查 Checklist
1. [ ] 确认 SDK 版本与 Publisher 集成文档是否匹配
2. [ ] 打开 Debug 模式，查看控制台是否有 `ad_sdk:` 前缀日志
3. [ ] Network 面板过滤 `ad`/`tracking`，检查请求状态码、响应体、CORS 头
4. [ ] 检查 `window.__tcfapi?.getTCData` 或 `__uspapi` 授权状态
5. [ ] Elements 面板确认广告容器尺寸、`display`/`visibility`、`pointer-events`
6. [ ] 临时关闭广告拦截插件/切换无痕模式，排除环境干扰
7. [ ] 对比同一 Slot 在不同浏览器/网络下的表现，定位兼容性边界
8. [ ] 拉取 Sentry/Datadog 对应时间段的 Trace，还原调用栈

> 💡 **核心原则**：广告 SDK 必须在 **不可控环境中保持可控性**。通过“轻量化采集 + 结构化日志 + 快速降级 + 严格合规”，才能在 Publisher 生态中稳定交付价值。

如需针对具体广告格式（Banner/Video/Native/Interstitial）或特定框架（React/Vue/Iframe 嵌入）提供排查模板，可补充说明。