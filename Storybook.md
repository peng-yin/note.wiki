Storybook = UI 开发台 + 场景库 + 组件文档 + 组件测试入口

比较适合 Storybook 的内容是：组件与页面的可枚举 UI 状态、纯前端 Mock 场景、组件文档、视觉和交互测试。
它不能完全替代真实环境的端到端测试：登录链路、真实后端、跨页面流程、支付等仍适合使用 Playwright/Cypress。通常可以理解为：

Storybook 是一个“前端组件开发、展示、测试和文档平台”。它的核心能力包括：

* 隔离开发组件：不启动完整业务应用，就能单独开发 React、Vue、Angular、Svelte 等组件。
* 管理组件场景：用 Story 表达默认、加载中、空数据、异常、不同权限、不同尺寸等 UI 状态。
* 动态调试：通过 Controls 实时修改 Props；通过 Actions 查看点击、输入、回调等事件。
* Mock 数据与接口：支持模拟模块、REST/GraphQL 请求，常配合 MSW 构造成功、失败、超时等场景。[Mock 官方文档](https://storybook.js.org/docs/writing-stories/mocking-data-and-modules/mocking-network-requests)
* 自动生成组件文档：展示 Props、类型、示例代码和使用说明，可作为团队组件库或设计系统站点。
* 渲染测试：每个 Story 都能作为组件是否成功渲染的冒烟测试。
* 交互测试：在 Story 的 play 函数中模拟点击、输入、提交并断言结果，可在界面中逐步调试。[交互测试文档](https://storybook.js.org/docs/writing-tests/interaction-testing)
* 视觉回归测试：对 Story 截图并与基线比较，发现布局、颜色、间距等视觉变化；官方方案通常结合 Chromatic。[视觉测试文档](https://storybook.js.org/docs/writing-tests)
* 无障碍检查：结合 axe-core 检查对比度、ARIA、键盘操作等常见问题。[无障碍测试文档](https://storybook.js.org/docs/writing-tests/accessibility-testing)
* Vitest 与 CI 集成：可以把 Stories 转为浏览器中的组件测试，在本地、终端或 CI 中运行。
* 插件扩展：支持视口切换、主题、响应式、设计稿关联、覆盖率等插件，也能开发自定义插件。[插件文档](https://storybook.js.org/docs/addons)
* 发布与协作：构建为静态站点，供产品、设计、测试和研发在线审阅与复用组件。