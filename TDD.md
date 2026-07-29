其实多学学商业逻辑，业务变现逻辑，架构这些，包装技术经理

harness
1. prd 先用 或者用codex oh-my-codex $deep-interview  技能把需求、边界和非目标问清楚
2. 再用 $ralplan 把方案、tradeoff 和执行计划收稳
3. AI 自动创建分支
4. 修改阶段然后在执行阶段二选一：$ralph：一个 owner 持续推进到完成、$team：多 worker 并行执行
5. CICD进行单测
6. AI review 代码
7. AI 自动部署预发补
8. AI 自动处理告警信息


https://cloud.tencent.com/developer/article/2634092

为什么以前我们不爱写测试？

　　在 AI 介入之前，前端自动化测试简直就是**“反人性”**的存在：

　　性价比极低：写业务代码 1 小时，为了测它，构造 Mock 数据、写断言得花 2 小时。ROI 感人。

　　脆弱不堪：E2E 测试脚本里满屏的 .div > span:nth-child(2)，前端改个 DOM 结构，测试全挂。维护测试的时间比修 Bug 还长。

　　为了测而测：很多时候是为了应付 KPI，覆盖率是上去了，但测的都是 expect(1+1).toBe(2) 这种废话，核心业务逻辑依然在“裸奔”。

　　但现在，规则变了。

　　AI 就像一个不知疲倦、精通 [API]的实习生。你嫌烦的 Mock 数据，它秒出；你头疼的正则断言，它手拿把掐。

　　我们需要做的，从“搬砖”变成了“监工”。

怎么做？
 
2.1 核心技术栈 (抄作业系列)

·L1 单元/组件测试：Vitest + Vue Test Utils

　　理由：Vitest 快，真的快。兼容 Jest API，零配置上手。

· L2 业务流程测试 (E2E)：Playwright

　　理由：Cypress 很好，但 Playwright 的 Codegen (录制) + Trace Viewer (调试) 实在是太香了，而且对多 Tab 支持更友好。

· L3 视觉回归：Chromatic (可选)

　　理由：专门治各种“样式微调导致布局崩坏”的疑难杂症。


从传统 React 项目向现代化工程基线的渐进式改造实践。通过 pnpm 多包管理、Vitest 测试体系、MSW 模拟后端、Storybook 组件沙箱等工具链整合，实现测试可验证、表单可复用、提交可规约、组件可回归的完整闭环，最终以业务构建无影响为成功标准

关键要点包括：
1. 多包与工程规范统一：采用 pnpm workspace 管理 monorepo，结合 ESLint 8、husky 与 commitlint 实现依赖、提交和代码质量的统一管控，确保多包协同下的工程一致性。
2. Vitest 驱动的全栈测试体系：以 Vitest 为核心运行单元测试、组件渲染与 Storybook 回归，共用 Vite 配置与 alias stub，支持 jsdom 和真实浏览器混合执行，提升测试速度与维护效率。
3. 双形态校验规则统一：通过 react-hook-form 与 zod 构建新表单体系，同时导出供旧 antd 表单使用的 Rule 对象，实现校验逻辑一处定义、新旧共用，避免规则漂移。
4. Storybook 沙箱即测试环境：利用 Storybook 的 Args/Controls、Actions、play() 脚本与 MSW 拦截，使每个 story 同时具备交互调试、行为记录与自动化回归能力，形成“文档即测试”的开发范式。
5. MSW 双宿主模拟真实接口：在 node（Vitest）与 browser（Storybook）中复用同一套 MSW handlers，按 action 分发响应，支持动态场景切换与请求头条件返回，保障前后端数据契约一致。

• ## 总结

  该项目采用“四层自动化测试体系”：

  1. 单元/组件测试
      - Vitest 4 + Testing Library + jsdom。
      - 按 shared、app-pc、app-h5 三个 project 隔离运行。
      - 覆盖工具函数、Schema、Service、Store、Hooks、PC/H5 页面及组件。
      - 当前约 340 个测试文件、3,963 条静态测试声明。
      - 配置见 vitest.config.ts:68。

  2. Storybook 交互测试
      - Storybook 10 的 play() 在真实 Chromium 中通过 Vitest Browser 执行。
      - 113 个 Story 文件、302 个场景，其中 297 个已有交互测试。
      - 使用 MSW 模拟接口，支持正常、空态、失败、敏感信息等场景。
      - 仍有 5 个 Story 未配置 play()。

  3. Playwright E2E
      - 先构建 Storybook 静态站点，再运行浏览器测试。
      - 自动遍历所有 Story，检查挂载和渲染错误；另有 42 条 PC、H5、发票等重点业务断言。
      - 输出 HTML、JSON 和完整 Trace。
      - 配置见 playwright.config.ts:16。

  4. 变异测试
      - 使用 Stryker 验证测试是否真正能发现代码逻辑变化。
      - 当前主要覆盖账户主体变更、进件、保证金退款、佣金结算和发票校验器。
      - 配置见 stryker.config.json:1。

  ## 执行链路

  pnpm test             # 三包单测 + Storybook play()
  pnpm test:coverage    # Istanbul 覆盖率
  pnpm ci:test          # CI 三包单测及覆盖率
  pnpm ci:e2e-test      # 构建 Storybook + Playwright
  pnpm test:mutation    # Stryker 变异测试
  pnpm test:slow        # 慢测试分析

  脚本入口见 package.json:10，详细规范见 TESTING.md:1。

  ## 方案特点

  - 依靠 MSW、Service mock 和 SDK stub，实现无真实后端测试。
  - PC/H5 分别补齐 DOM API、弹层清理和控制台错误拦截，降低串扰和静默异常。
  - 覆盖率按当前分支相对 master 的变更文件统计，适合增量质量报告。
  - ESLint 强制 Testing Library 和 jest-dom 推荐写法。

  ## 当前主要缺口

  - 覆盖率 100% 阈值仍被注释，CI 暂不会因覆盖率不足失败。
  - Stryker 的失败阈值是 0，目前更偏分析工具，而非质量门禁。
  - ci:test 没有运行 Storybook project；需确认平台是否单独执行 E2E。
  - E2E 主要基于 Storybook，并非真实部署环境下包含登录、路由和网关的完整端到端测试。
  - vitest-axe 已安装但尚未实际使用，也未看到视觉回归门禁。
  - 仓库未包含可见的 CI YAML，因此无法仅从代码确认这些脚本是否都是合并阻断项。

  整体来看，测试基础设施已经比较完整，下一阶段重点应是把覆盖率、Story play()、变异分数和 E2E 真正设为 CI 强制门禁。


为什么要花时间搞这个？

   以前我们不敢重构代码，因为一动就怕崩。

　　现在有了这套 AI 测试体系，[单元测试](https://cloud.tencent.com/developer/techpedia/1925?from_column=20065&from=20065)生成效率提升了 90%。

　　以前核心流程回归要测半天，现在 CI 流水线 5 分钟跑完。

　　这不是在浪费时间，这是给我们的系统穿了一层‘防弹衣’，保证上线那天大家都能睡个好觉。”

2. QA 流程

  建议形成以下闭环：

  需求评审
    → 产品/QA/开发共同编写 Gherkin 验收场景
    → 开发补单元测试和 Story play()
    → PR 自动质量门禁
    → 测试环境 Gherkin 回归
    → 发布前风险验收
    → 上线后只读 Smoke
  ### PR 强制门禁

   指标                             建议值
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━
   单测/组件测试通过率                100%
  ───────────────────────────────  ────────
   Gherkin Smoke 通过率               100%
  ───────────────────────────────  ────────
   变更行覆盖率                      ≥ 90%
  ───────────────────────────────  ────────
   变更分支覆盖率                    ≥ 85%
  ───────────────────────────────  ────────
   资金计算、权限、Schema 覆盖率      100%
  ───────────────────────────────  ────────
   新增 Story 的 play() 覆盖率        100%
  ───────────────────────────────  ────────
   ESLint/TypeScript error               0
  ───────────────────────────────  ────────
   严重/致命 a11y 问题                   0

我不会采用完全不看代码的极端做法，而是进行风险分级。低风险代码主要依靠规格、静态检查、单测、Story交互测试和E2E验证；核心链路则重点审查架构、接口、数据模型、权限及异常处理。目标不是取消Review，而是让人工注意力集中在机器难以判断的系统风险上。

Redis 的创作者 antirez 撂下了一句很激进的话。他说很多工程师没有真正发挥 AI Coding 的威力，原因就是还在逐行阅读 AI 生成的代码。AI 一分钟能吐出几百上千行代码，你还一行一行盯着看，最后只会把自己变成整个开发流程的瓶颈。人类读代码太慢了，如果还逐行审查，就丧失了用 AI 的意义


不过不看归不看，该管还是得管。鲍勃大叔的做法是给 AI Agent 设层层关卡：单元测试、Gherkin 测试（用接近自然语言描述软件行为的测试格式）、QA 流程、代码质量指标、变异测试（故意往代码里塞小错误，看测试能不能抓住）、测试覆盖率，一圈一圈地围起来。


思考：到了 AI 时代，高质量的测试覆盖反而比代码本身更有价值。当 AI 生成代码的速度远超人类阅读代码的速度，工程师的核心能力也在迁移。以前最看重的是读代码、写代码，现在可能正在变成写测试、定约束、设指标。AI 写代码写得越快，工程师就越不能只会写代码。未来最值钱的能力，是能定义系统长什么样，能设计出靠谱的验收标准，以及真出事的时候知道从哪里开始查。


测试：

主导传统 React 项目的渐进式工程现代化，在不影响业务构建的前提下，引入 pnpm workspace、Vitest、Testing Library、MSW、Storybook、Playwright 与 Stryker，形成单元、组件、交互、E2E 和变异测试闭环。

1. 基于 Vitest 4、Testing Library 和 jsdom 构建单元测试体系，覆盖工具函数、Hooks、Store、React 组件、页面逻辑。
2. Storybook 组件和页面沙箱









