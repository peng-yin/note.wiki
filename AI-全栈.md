一、全栈
java:
1. 熟练掌握 Java及主流框架（Spring / Spring Boot)
2. 分布式架构设计及常用中间件的原理与实践
3. BI 系统
4. 宽表：把本来要 JOIN 好几张表才能拿到的字段，预先打平成一张几十上百列的大表。

sql: 
1. 扎实的SQL 功底与数据库调优经验，熟悉主流存储方案的选型与性能优化
2. 

运维：
1. 熟悉容器化技术（Docker)，理解镜像构建优化、网络与存储驱动机制
2. 熟悉 Kubernetes核心概念与架构，了解集群部署及周边生态工具；


二、AI
1. AI工作流设计与agent编排引擎：你需要熟练使用 LangGraph、Claude Agent SDK、MCP 协议等现代框架来设计智能体
2. 通过 Prompt 编排、Tool Calling 工具调用以及函数执行，将大语言模型深度整合进核心产品功能中
3. 多阶段流程编排：独立做过多阶段 LLM 应用，不限于简单的单轮调用包装。深刻理解如何将复杂任务拆解为具有依赖关系的子步骤。
4. Agent 实战经验：熟悉 ReAct.Plan-and-Execute、Reflect 等典型 Agent 模式。能够利用 Function Calling （工具调用） 实现模型与外部系统的闭环交互
5. 状态与记忆管理：理解短程对话上下文与长程记忆(Memory）的区别，具备处理 Agent 中间状态持久化、多轮对话状态传递的实战经验
3. agent 评测， 消耗token 特别快怎么排查
4. 资源与成本优化：对Prompt 缓存、Token 计费、模型分级有清晰认知。能根据任务复杂度（如简单分类vs 复杂推理）选择合适的模型层级，在保证效果的前提下实现成本最优
5. 稳定性保障：有处理 LLM输出不确定性的经验，能针对 Agent 路径设计 retry（重试）、fallback(降级）、限流及死循环检测机制
5. RAG 与知识增强：理解向量数据库与 Agent 的集成，能优化检索召回质量以提升 Agent 决策准确度。
4. 长文本生成方案：做过单次产出 ≥10k token 的长文本分批生成及逻辑对齐方案
6. 多模态集成：有Agent 调用文生图、TTS、音视频处理工具链的实战经验
4. 复杂提示词工程：能独立撰写并迭代复杂场景的System Prompt， 精通 Few-shot.Chain-of-Thought (CoT) 的运用
5. 自动化评估体系 (Evals)：对生成质量评估有系统方法论。能设计针对 Agent 执行路径的评估脚本、基于规则的校验方案
6. 主导 AgentLoop架构设计，构建高效的模型能力调度、Multi-Agent 协作与自我迭代机制（如自学习、自探索）
5. 构建 Agent 全生命自我迭代平台，覆盖运行时编排、可观测、评测与反馈闭环
6. 主导各类 Agent、Al Team 自主协作、模型调优等前沿方向的技术选型与落地。
5. 设计云端Agent 沙箱系统，保障 Agent 在生产环境中的安全可控运行
4. 基于 Antv ×6 构建和维护节点式工作流编排引擎,基于 D3js 实现本体关系图谱的力导向布局、交互式探索与数据可视化
9. 具有扎实的Java基础，熟悉SpringBoot、Springcloud等微服务框架；具备优秀的数据库设计和优化能力；有高并发场景开发经验，熟悉Redis、 Zookeeper、MQ (RocketMQ/Kafka等）等主流中问件



侧重于互联网基础设施和数据中心的硬件维护。

•数据中心硬件工程师/运维专员 (Data Center Hardware Engineer/Technician)：负责服务器、存储、网络设备的安装、配置、巡检、故障排除。
•网络工程师 (Network Engineer)：负责企业网络基础设施、交换机、路由器的搭建
和硬件维护。
•订技术支持/桌面运维 (T Support/Desktop Support)：为公司内部硬件提供技术支持，排查外设故障。


作为 BigoAds SDK 的技术leader， 负责架构设计、演进与技术路线规划，对 SDK 的稳定性、性能及广告收益负责；
1. 深入广告投放全链路(请求 一，竞价 一，素材加载
一渲染一，回调），识别关键瓶颈并推动系统性优化；
2.构建端侧可观测性体系 (Metrics / Logging /Tracing），建设广告请求的问题还原能力；
3.基于数据驱动优化、设计并推动端侧 A/B 实验体
系，持续提升广告转化效率 (CTR / CVR) 与用户体验；
4. 主导复杂疑难问题定位与治理（低填充率、加载失败、延迟抖动、素材异常、SDK 黑盒问题等），建立标准化分析方法；
5. 设计并落地高可扩展 SDK 架构，支持多业务形态及海外复杂环境;
6.负责 SDK 在多App、多版本、多系统环境下的兼容性与稳定性治理（崩溃率、弱网表现等）；
7.带领并提升 SDK 团队工程能力（代码质量、自动化测试、发布体系、灰度策略)



开发的时候有侧重， 内部系统可以前端owner 全栈开发， 对外的高并发的项目还是需要专业的人去做


知识分层：

需求prd -> 仓库知识 -> fe工程知识 -> 全栈工程知识 -> 业务领域知识


DTO = Data Transfer Object,数据传输对象。理解成「专门用来在网络上传输的纯数据结构」就行,等同于前端的 interface/type。

ResponseVo<OrderDetailResponseDTO> detail(OrderDetailRequestDTO orderDetailRequestDto); // Java 是「类型在前,变量名在后」,跟 TS 反着写




IntelliJ IDEA 

在 IntelliJ IDEA 中，最快打开指定文件并定位到具体行号的方法是使用 “Navigate to File”（导航到文件） 功能。

✅ 推荐方法：使用快捷键 Ctrl + Shift + N（Windows/Linux）或 Cmd + Shift + O（macOS）


分库分表中间件


什么是序列化/反序列化？

序列化（Serialization）就是把对象转换成可传输格式的过程。

反序列化（Deserialization）就是把传输格式还原成对象的过程。


CPU、内存、I/O 是什么

什么是阻塞/非阻塞


DRC = Data Replication Center(数据复制/数据同步中心),阿里集团内的术语,本质上是基于数据库 Binlog 的数据异构同步链路。在你这个项目里,DRC 模块(amap-aos-tmp-merchant-order-drc)的职责是: 监听上游交易内核库(order_kernel) 的 Binlog 变更事件 → 经过 MetaQ(RocketMQ)分发 → 本服务消费消息 → 反向调用上游 HSF 拉详情 → 按商户维度异构写入本地 merchant 库。


宽表 + JSON 大字段

它不是一个开源中间件,而是阿里的内部数据通道(类似开源的 Canal + RocketMQ 组合)。面试时如果对方不在阿里背景下,用一句话翻译成"基于 Binlog + MQ 的订单数据异构同步服务"对方就能听懂。

https://juejin.cn/post/7633648256222887976#heading-15


AI 实时对话

React DevTools Profiler：渲染次数 ↓、单次渲染耗时 < 16ms
内存：performance.memory 无持续增长
用户体验：打字机效果平滑、滚动无跳跃

流式输出前端智能化场景下遇到的挑战
UI 增量渲染性能
随着Message类型及展示形式多样化，一般会遇到UI 增量渲染性能问题。由于SSE流式频繁输出，每次输出时会根据最新的Message更新setState，这就会导致Message渲染组件被频繁重渲染。
解决方案：

* 减少重渲染频率：避免每个 token 都 setState，使用 requestAnimationFrame 或每 16~50ms 合并一次渲染。

* 减少重排重绘：Message更新会重新渲染，重新渲染尽量避免上下布局重排重绘。

* 组件重渲染优化：Message渲染组件进行深度性能优化（如Memo，减少重复计算、拆分粒度减少重渲染等）。

用户请求
  │
  ├── 前端防重：按钮点击后置灰，防止重复提交
  │
  ▼
CDN / 静态资源（商品页面 99% 的读流量在这里解决）
  │
  ▼
API 网关
  ├── 身份验证（JWT 校验）
  ├── 接口限流（令牌桶，每用户每秒 1 次）
  └── 黑名单过滤（恶意 IP / 刷接口用户）
  │
  ▼
秒杀服务
  ├── Redis 库存预检（快速失败，毫秒级响应）
  ├── 用户去重（Redis SET：已参与用户集合）
  ├── 写入 MQ（异步处理，立即返回"排队中"）
  └── 返回排队 Token
  │
  ▼
MQ（Kafka / RocketMQ）
  │
  ▼
订单处理服务（消费 MQ）
  ├── 分布式锁（Redisson，串行化扣减）
  ├── 数据库库存扣减（乐观锁兜底）
  ├── 写入订单表
  └── 发送支付消息
  │
  ▼
支付服务（继续异步处理）




