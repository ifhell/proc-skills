# 技能手册

`proc-skills` 全部 42 个技能的**能力 / 使用场景 / 用法**。按工作阶段分组，先看「一页速查」定位，再看条目细节。

相关文档：技能来源与合并历史见 [vendor/README.md](vendor/README.md)；安装与目录结构见 [README.md](README.md)。

---

## 一页速查

| 你现在要做的事 | 先看这个技能 |
|---|---|
| 不知道用哪个技能 / 需要一条从想法到上线的路径 | `ask-matt` |
| 接手一个陌生仓库 | `codebase-onboarding` |
| 把模糊想法问清楚、压测方案 | `grilling`（要产出 ADR/术语表用 `grill-with-docs`） |
| 把已聊清楚的内容固化成 spec | `to-spec` |
| 把 spec 拆成可并行的票 | `to-tickets` |
| 超大工程（超过一个会话）先探路 | `wayfinder` |
| 需要别人（客户/同事）回答的决策 | `to-questionnaire` |
| 管 issue / 外部 PR 的状态流转 | `triage` |
| 按票实现（单人或并行） | `implement` / `implement-spec` |
| 查资料 / 核对官方用法 | `research` |
| 把质量门槛写成可执行契约 | `constraint-driven-development` |
| 先验证设计是否成立 | `prototype` |
| 写代码 / 修 bug 时的行为守则 | `karpathy-guidelines` |
| 测试先行 | `tdd` |
| 疑难 bug、性能回归 | `diagnosing-bugs` |
| 设计模块接口 / 深模块 / API 契约 | `codebase-design` |
| 记录领域术语与架构决策 | `domain-modeling` |
| 找代码库里该重构的地方 | `improve-codebase-architecture` |
| review 改动（标准 + 规格双轴） | `code-review` |
| 声称"做完了"之前 | `verification-before-completion` |
| 提交、分支、worktree、收尾、发版 | `git-workflow-and-versioning` |
| 上线前检查、灰度、监控、回滚 | `shipping-and-launch` |
| CI/CD 流水线 | `ci-cd-and-automation` |
| 安全审计 / 处理不可信输入 / 依赖漏洞 | `security-and-hardening` |
| 性能基线与优化 | `performance-optimization` |
| 下线旧系统 / 生产库迁移 | `deprecation-and-migration` |
| E2E 测试（Playwright） | `e2e-testing` |
| UI 无障碍 | `accessibility` |
| 前端视觉方向 / 设计系统 | `frontend-design` |
| 写文档、提案、spec、长文 | `doc-coauthoring` |
| 项目文档防漂移 / 知识库 | `living-docs-governance` |
| 给 agent 写 skill 或规则文件 | `writing-for-agents` |
| 会话太长要交接 / 上下文管理 | `handoff` |
| 写 PR 正文 | `pr` |
| 会话复盘，改进 agent 环境 | `retro` |
| 让人去点一个只有人能点的流程 | `wizard` |
| 上一句没听懂，让模型重讲 | `wait-what` |
| 学一个新概念（在工作区里） | `teach` |
| 一次性配置 issue tracker / 标签 / 文档布局 | `setup-matt-pocock-skills` |

---

## 用法总则

**三种触发方式**

1. **自动触发**：大多数技能靠 frontmatter 的 `description` 命中，直接说需求即可，不必点名。
2. **显式调用**：标了 `disable-model-invocation: true` 的技能只在你点名时执行（它们是流程入口或会改变外部状态，故意不让模型自作主张）。本文用 🔒 标注。
3. **被其它技能调用**：如 `implement-spec` 会调用 `tdd` / `code-review`，`retro` 会调用 `writing-for-agents`。

**reference 文件**：技能目录里除 `SKILL.md` 外的 `.md`（如 `simplification.md`、`worktrees.md`）是**按需读取的展开参考**，不单独触发；父技能正文有一行指针说明何时读。

**参数**：部分技能接受一句话参数，例如 `handoff`「下一个会话要做什么」、`teach`「想学什么」。

**裁剪**：每个技能互相独立，不需要的直接删目录即可（例外见 README）。

---

## 1. 基础与路由

### `karpathy-guidelines`

- **能力**：四条编码行为守则——先想再写（暴露假设与歧义）、简单优先（不做没要求的功能和抽象）、外科手术式修改（只动必须动的）、目标驱动（先定义可验证的成功标准）。
- **何时用**：任何写代码、改代码、review、重构的场合。适合作为常驻规则加载。
- **怎么用**：推荐写进 `CLAUDE.md` / `AGENTS.md` 或全局规则，让它对每次编码动作生效；作为技能时可自动触发。它是「品味层」，不管流程编排。

### `ask-matt` 🔒

- **能力**：技能路由。描述主流程（idea → ship）、各阶段入口、代码库健康检查路径，以及各技能的边界与前置条件。
- **何时用**：不确定当前情况该用哪个技能；或想按「从想法到上线」的完整路径推进。
- **怎么用**：显式调用，说明你现在的处境（新项目/接手旧库/有 bug/要发版…），它给出下一两个该用的技能。配套 `PHASE-BOUNDARIES.md` 解释阶段交界处该做什么。

---

## 2. 需求、计划与拆解

### `grilling`

- **能力**：一次一问、穷追不舍地拷问你的计划/决策/想法，直到隐含假设、失败模式、边界条件都暴露出来。
- **何时用**：方案还没定型就想动手；或想让模型挑战你的思路（"grill me"）。
- **怎么用**：说清楚要拷问的对象，它会连续提问；你只需回答。不产出文件。

### `grill-me` 🔒

- **能力**：`grilling` 的纯访谈入口，一次性把计划问透。
- **何时用**：只想被问，不想同时产出文档。
- **怎么用**：显式调用，附上计划或链接。

### `grill-with-docs` 🔒

- **能力**：边拷问边落文档——把稳定下来的术语写进 `GLOSSARY.md`、把难以逆转的决策写成 ADR。
- **何时用**：方案讨论会反复引用某些概念，或决策需要长期留痕。
- **怎么用**：显式调用。产出术语表与 ADR，格式由 `domain-modeling` 的模板决定。

### `to-spec` 🔒

- **能力**：把**当前会话已有内容**综合成 spec 并发到 issue tracker（问题陈述、方案、用户故事、实现决策、测试决策、范围外）。
- **何时用**：需求已经聊清楚，要一个可执行、可引用的规格。
- **怎么用**：显式调用，不再访谈。依赖 `setup-matt-pocock-skills` 配好的 tracker。

### `to-tickets` 🔒

- **能力**：把 spec/计划拆成 tracer-bullet 票，每张票声明阻塞边（blocked by），发布到 tracker。
- **何时用**：spec 已定，要拆成可并行、可验收的工作单元。
- **怎么用**：显式调用，指定 spec 或直接基于当前对话。产出每票含「要建什么 / 验收标准 / 阻塞边」。

### `wayfinder` 🔒

- **能力**：超出单个会话容量的大工程，先画一张「决策票地图」——目的地、已定决策、未定区域（fog of war）、范围外，然后逐张解决直到路径清晰。
- **何时用**：目标明确但路线不清、需要多个会话推进的大改造。
- **怎么用**：显式调用，给出目的地与已知约束；之后每次回来解决地图上的一张票。

### `to-questionnaire` 🔒

- **能力**：把「你答不了、必须别人答」的决策整理成结构化问卷（背景、回答方式、分主题问题、补充栏）。
- **何时用**：需要客户/运维/法务等外部信息才能继续。
- **怎么用**：显式调用，说明卡点和需要谁来答；产出可直接发出去的 Markdown。

### `triage` 🔒

- **能力**：issue / 外部 PR 的状态机：分类、验证、必要时转入拷问、写 agent 可执行的 brief，并把「不在范围内」显式记录。
- **何时用**：issue 堆积、状态混乱、需要把模糊 issue 变成可开工的任务。
- **怎么用**：显式调用；不带参数时列出需要关注的项目，带 issue/PR 编号时处理单个。配套 `AGENT-BRIEF.md`、`OUT-OF-SCOPE.md`。

---

## 3. 实现

### `implement` 🔒

- **能力**：按一份 spec 或一组票实施改动，边做边对齐验收标准。
- **何时用**：只有一两张票、串行实现即可。
- **怎么用**：显式调用，附 spec/票。多票、要并行时改用 `implement-spec`。

### `implement-spec` 🔒

- **能力**：在一张集成分支上把整张 spec 实现完：读票的任务图 → 找可开工前沿 → 每个票开独立 worktree + 独立实现子代理（内部走 `tdd`）→ 合并子代理并推进前沿 → 最后跑 `code-review` 修完问题 → 收尾 PR/关票 → 清理 worktree。
- **何时用**：spec 已拆票、票之间有依赖、想最大化并发。
- **怎么用**：显式调用，提供 spec 与 tracker。参考文件：`parallel-agents.md`（如何分派并行子代理、合并失败）、`change-impact.md`（跨模块/接口/数据/鉴权改动前的影响面分析）。

### `research`

- **能力**：把一个问题交给后台子代理，只查一手资料（官方文档、源码、规范、一方 API），逐条回溯到责任来源，产出一份带引用的 Markdown 笔记并放进仓库既有笔记位置。
- **何时用**：需要调研某个主题/库/API；想并行推进、把阅读活外包；或实现前必须确认官方用法。
- **怎么用**：自动触发，给出问题与允许的来源范围。产出单一笔记文件。实现前核对用法的流程在 `source-driven.md`（先验证官方用法再写代码，并引用来源）。

### `prototype` 🔒

- **能力**：一次性原型回答设计问题。两条分支：`LOGIC.md`（状态模型/纯逻辑是否成立，配测试或最小脚本）与 `UI.md`（界面方向，多方案对比）。
- **何时用**：不确定状态机是否自洽、或想先看几种 UI 方向再定。
- **怎么用**：自动/显式触发均可，说明要验证的假设。原型是丢弃物，不进入主线代码。

### `tdd`

- **能力**：红-绿-重构循环；讲清什么算好测试、测试该放在哪个 seam、常见反模式（过度 mock、测实现细节）。
- **何时用**：新功能、修 bug 想要回归保护，或用户提到 "red-green-refactor"。
- **怎么用**：自动触发。先写失败测试再实现；参考 `tests.md`（测试形态）与 `mocking.md`（mock 边界）。

---

## 4. 设计与架构

### `codebase-design`

- **能力**：深模块设计词汇——module / interface / implementation / depth / seam / adapter / leverage / locality；判断深 vs 浅、如何为可测试性设计、常见错误框架。
- **何时用**：设计或改造模块接口、决定 seam 位置、讨论"这个抽象值不值"、设计 API 或前后端契约。
- **怎么用**：自动触发。展开参考：`DEEPENING.md`（深化手法）、`DESIGN-IT-TWICE.md`（两种设计对比）、`api-design.md`（REST/GraphQL 资源、状态码、分页、版本化、错误响应）。

### `domain-modeling`

- **能力**：维护项目领域模型：术语表（`GLOSSARY.md`）与架构决策记录（ADR），含文件结构与写作模板。
- **何时用**：术语在不同人嘴里含义不一；某个决策以后会被反复追问"为什么"。
- **怎么用**：自动触发，或由 `grill-with-docs` 调用。模板：`GLOSSARY-FORMAT.md`、`ADR-FORMAT.md`。

### `improve-codebase-architecture` 🔒

- **能力**：扫描代码库找「可深化」的机会，生成可视化 HTML 报告（含 YAGNI 限定，避免为重构而重构），选定一个后进入拷问。
- **何时用**：维护期感觉代码越改越难；想系统性找重构点而不是凭感觉。
- **怎么用**：显式调用。产出报告后挑一项，继续用 `grilling` / `codebase-design` 推进。

### `codebase-onboarding`

- **能力**：分析陌生仓库并产出上手指南：技术栈、架构图、关键入口、目录地图、请求生命周期、约定、常见任务、以及一份起步 `CLAUDE.md`。
- **何时用**：加入新项目；第一次在某个仓库里用 agent。
- **怎么用**：自动触发，给出仓库路径。产出的 `CLAUDE.md` 可直接落到仓库根目录。

---

## 5. 评审、验证与诊断

### `code-review`

- **能力**：以某个固定点（commit/branch/tag/merge-base）为基准做**双轴评审**——标准轴（是否符合仓库文档化的编码规范 + Fowler 坏味道基线）与规格轴（是否忠实实现原 issue/spec），两轴各跑一个并行子代理，分开汇报、不互相掩盖。
- **何时用**：合并前 review 自己/他人/agent 的改动；"review since X"；或要求简化一段能跑但难读的代码。
- **怎么用**：自动触发，给出固定点（未给会追问）。简化场景读 `simplification.md`（保行为不变的五原则与增量流程）。

### `verification-before-completion`

- **能力**：完成声明的硬门禁——「没有本轮新鲜验证证据，不许说完成/修好/通过」。含 Gate 函数（识别命令 → 执行 → 读输出与退出码 → 对照声明）、常见失败对照表、合理化防御。
- **何时用**：提交前、开 PR 前、任何要说"done"的时刻；或需要对一次改动跑完整验证。
- **怎么用**：自动触发。要一份具体清单时读 `verification-loop.md`（build → typecheck → lint → test+覆盖率 → 安全 grep → diff 复核）。

### `diagnosing-bugs`

- **能力**：疑难 bug / 性能回归的诊断循环：先建立可重复的反馈回路 → 复现并最小化 → 提出假设 → 加观测 → 修复并补回归测试 → 清理临时观测。
- **何时用**：用户说"诊断/调试这个"；东西坏了、抛错、失败、变慢且原因不明。
- **怎么用**：自动触发。需要人机来回时可用 `scripts/hitl-loop.template.sh` 起一个循环。

---

## 6. 交付、运维与质量

### `git-workflow-and-versioning`

- **能力**：Git 全流程纪律：trunk-based、原子提交、提交信息、分支命名、worktree 并行、分支收尾（merge/rebase/PR/丢弃）、save point、提交前卫生、生成文件、用 Git 调试（bisect/blame/log）、语义化版本与 changelog。
- **何时用**：任何代码改动；要拆提交、写提交信息/changelog、开 PR、并行开多个工作流、收尾一个分支。
- **怎么用**：自动触发。展开参考：`worktrees.md`（worktree 完整操作与陷阱）、`finishing.md`（收尾决策菜单与步骤）、`references/shared/agent-first-clis.md`（机器可读的 status/diff/log 输出与安全边界）。

### `shipping-and-launch`

- **能力**：发布工程：上线前检查清单（质量/安全/性能/无障碍/基础设施/文档）、feature flag 策略、灰度序列与决策阈值、监控与可观测性、错误预算发布门、回滚方案。
- **何时用**：首次上生产、重大变更、带风险的部署；要检查"上线前还差什么"；要设计灰度/回滚。
- **怎么用**：自动触发。参考：`production-audit.md`（基于本地证据的生产就绪审计与评分）、`observability.md`（日志/指标/追踪/告警与仪表盘）；上线前清单在 `references/shared/`（`definition-of-done`、`security-checklist`、`performance-checklist`、`accessibility-checklist`、`observability-checklist`）。

### `ci-cd-and-automation`

- **能力**：CI/CD 流水线：质量门禁管线、GitHub Actions 配置、把 CI 失败反馈给 agent、部署策略（蓝绿/金丝雀/滚动）、环境管理、CI 之外的自动化、流水线提速。
- **何时用**：新建或修改流水线；要把测试/lint/类型检查设成门禁；定部署策略。
- **怎么用**：自动触发，说明平台与现状。

### `constraint-driven-development`

- **能力**：把项目质量门槛写成 `CONSTRAINTS.md` 契约：先探测已有约束，再问四个有默认值的维度问题（覆盖/性能/无障碍/复杂度等），给出合理默认阈值；之后每次看 diff 是否**悄悄降低门槛**（新增 `@ts-ignore`/`eslint-disable`、跳过或删除测试、删断言、留空实现、下调阈值）。
- **何时用**：没有书面质量门槛；用户说"设约束/定标准"；想把无障碍、Web 性能、覆盖率变成强制项；agent 反复用"关检查、跳测试"来凑绿；需要覆盖率或性能阈值但不知道定多少。
- **怎么用**：自动触发，问答式生成 `CONSTRAINTS.md` 并接到生命周期（CI、提交前、review）。参考：`references/floor-guard.md`（底线规则）、`scripts/quality-gate.mjs`（门槛检查脚本）。

### `security-and-hardening`

- **能力**：安全加固：先做威胁建模，再按三层边界（不可信输入 / 信任边界 / 特权操作）落实控制；覆盖 OWASP Top Ten、会话与 Cookie、依赖审计与供应链、隐私合规（GDPR/CCPA）。
- **何时用**：处理用户输入、认证、数据存储、第三方集成；审计登录流程；排查依赖漏洞；涉及个人数据。
- **怎么用**：自动触发。展开参考：`references/hardening-patterns.md`、`references/shared/security-checklist.md`（含 OWASP 2025 速查表与依赖审计矩阵）。

### `performance-optimization`

- **能力**：性能优化工作流：Measure → Identify → Fix → Verify → Guard；外部指标（CWV：LCP/INP/CLS）与合成指标双轨；前后端、查询、数据库（N+1）、包体；性能预算与 CI 门禁。
- **何时用**：有性能要求、怀疑回归、CWV 或加载时间要改善、发现 N+1、profiling 指出瓶颈、要立性能基线。
- **怎么用**：自动触发。参考：`benchmark.md`（基线采集与 before/after 格式）、`references/optimization-patterns.md`、`references/shared/performance-checklist.md`（基线命令、TTFB 诊断、缓存读写策略）。

### `deprecation-and-migration`

- **能力**：弃用与迁移：弃用决策（维护 vs 日落）、强制 vs 建议式弃用、迁移流程（建替代 → 公告文档 → 增量迁移 → 移除）、strangler/adapter/feature flag 模式、expand–contract 数据库迁移、僵尸代码治理。
- **何时用**：下线旧系统/API/功能；把用户迁到新实现；生产库改 schema（改名列、删列）不能停机。
- **怎么用**：自动触发。库迁移的工具级手册在 `database-migrations.md`（Prisma/Drizzle/Kysely/Django/golang-migrate、并发索引、分批回填、可回滚 down 路径）；`examples/` 下有可自校验的 PostgreSQL 加列与改名回放脚本。

---

## 7. 测试

### `e2e-testing`

- **能力**：Playwright E2E 工程化：测试文件组织、Page Object Model、测试结构、配置、flaky 治理（隔离/定位/常见成因）、工件（截图/轨迹/视频）、CI 集成、报告模板；另有 Web3 与资金关键路径测试。
- **何时用**：写 Playwright 测试、搭 POM、修 CI 里的 flaky、验证真实浏览器里的关键流程。
- **怎么用**：自动触发。本地跑 Web 应用的手册在 `playwright-runbook.md`（起服务 → 驱动页面 → 抓 console/network → 出报告），配 `scripts/with_server.py` 与 `examples/`。**该 runbook 为专有许可**（`LICENSE-webapp-testing.txt`），仅本机使用。

### `accessibility`

- **能力**：WCAG 2.2 AA 的设计、实现与审计：语义角色与标签、焦点管理、对比度、点击目标尺寸、屏幕阅读器；覆盖 Web / iOS / Android 的跨平台映射。
- **何时用**：构建或审计 UI 的无障碍合规、键盘导航、屏幕阅读器支持。
- **怎么用**：自动触发，说明平台与页面。产出可落到检查清单与具体修复项。

---

## 8. 前端与视觉

### `frontend-design`

- **能力**：有主张的视觉方向：从主题出发定调、字体与排版、结构即信息、动效克制、文案与界面语气；识别并避开"AI 生成感"的默认套路；两遍法（先出 token 计划 → 对照 brief 复核 → 再写代码）。
- **何时用**：做新界面、重塑旧界面、要求"别看起来像模板"。
- **怎么用**：自动触发。已有设计体系时读 `design-system.md`（从代码提取 token、写 `DESIGN.md`、一致性评分）。

---

## 9. 文档与知识

### `doc-coauthoring`

- **能力**：结构化协同写作三阶段：上下文收集（一轮轮问清背景）→ 迭代精修（逐节打磨结构）→ 读者测试（用无上下文的读者验证是否讲清楚）。
- **何时用**：写文档、提案、技术规格、决策文档、RFC；长文（文章/指南/教程/newsletter）。
- **怎么用**：自动触发后会先问你是否走这个流程，可拒绝并自由写作。长文的语气、结构、禁用模式与质量门在 `article-writing.md`。

### `living-docs-governance`

- **能力**：防文档漂移：给现有文档分配四种不重叠角色（宪法/地图/状态/历史），从 agent harness 链接到这些权威源，并定义最小更新规则；含轻量落地模板。
- **何时用**：维护期文档与代码脱节；每个新会话都在重新发现同一批结构；已删除的东西被反复重建。
- **怎么用**：自动触发。优先沿用仓库既有文档结构，不新建根文件。知识库场景（分类/去重/存储/索引/跨源同步/检索）读 `knowledge-ops.md`。

### `writing-for-agents`

- **能力**：写任何给 agent 读的文档：上下文指针的措辞、两种负载（context load / cognitive load）、信息层级与渐进披露、步骤与完成标准、何时拆分、leading word、剪枝（单一事实源、缓存、无关行、no-op）。
- **何时用**：写/改 skill；改 `AGENTS.md` / `CLAUDE.md`；从零立项目规则文件。
- **怎么用**：自动触发。参考：`SKILL-MECHANICS.md`（frontmatter、是否允许自动调用、路由型技能）、`rules-files.md`（规则文件模板与取舍）。

### `handoff` 🔒

- **能力**：把当前会话压缩成交接文档（目标、已完成、进行中、阻塞、下一步、涉及文件、建议下一会话调用的技能），写到系统临时目录；不重复已有工件，敏感信息脱敏。
- **何时用**：会话要结束/超长/换人接手；上下文开始退化需要重开。
- **怎么用**：显式调用，可给一句「下一个会话要做什么」。上下文纪律的完整参考在 `context-engineering.md`（五层上下文、预算管理：先砍什么/保护什么/压缩而非删除/近期性排序、可重启会话边界、困惑处理）。

---

## 10. 协作与元技能

### `pr`

- **能力**：写 PR 正文：Summary / Evidence / Merge Danger / 分节模板，让 reviewer 能快速判断风险与验证方式。
- **何时用**：准备开 PR 或补 PR 描述。
- **怎么用**：自动触发，给出分支与改动范围。与 `git-workflow-and-versioning/finishing.md` 配合（一个写正文，一个决定怎么合并）。

### `retro` 🔒

- **能力**：对一个编码会话做复盘：哪些环节 agent 做得好/差、环境（规则、技能、工具、反馈回路）该改什么，产出可执行的改进项。
- **何时用**：一个任务收尾后，想系统性提升下次协作质量。
- **怎么用**：显式调用。会调用 `writing-for-agents` 把改进落到 skill/规则文件。

### `wizard`

- **能力**：生成一个交互式 bash 向导，带人走完**只有人能做**的步骤（登录第三方面板、配密钥、点按钮、一次性切换）。
- **何时用**：需要凭据、外部控制台、线下操作，agent 无法代劳。
- **怎么用**：自动触发，描述目标与已知信息。模板：`template.sh`。不要用它做 agent 自己能做的事。

### `wait-what` 🔒

- **能力**：打断并重讲——上一条回答没讲清楚时，要求换一种说法/补上下文重新表达。
- **何时用**：没听懂、信息过载、答非所问。
- **怎么用**：显式调用（或直接说"没懂，重讲"）。

### `teach` 🔒

- **能力**：在工作区里教学：确定学习使命 → 评估当前水平 → 按最近发展区给课 → 记录学习档案与术语表 → 逐步放手。
- **何时用**：想系统学一个概念/技术，而不是查一次答案。
- **怎么用**：显式调用，给一句「想学什么」。产出 `MISSION.md`、`LEARNING-RECORD.md`、`GLOSSARY.md`、`RESOURCES.md`、`NOTES.md`。

### `setup-matt-pocock-skills` 🔒

- **能力**：一次性把仓库配置成这套工程技能可用的状态：issue tracker 选型（GitHub/GitLab/本地文件）、triage 标签词汇、领域文档布局。
- **何时用**：第一次在某个仓库使用 `to-spec` / `to-tickets` / `triage` / `wayfinder` / `implement-spec` 之前。
- **怎么用**：显式调用，按问答选择 tracker 与标签方案；产出配置供其它技能读取。

---

## 推荐工作流

**新功能（默认主线）**

```
grilling / grill-with-docs → to-spec → to-tickets → implement-spec（每票 tdd）
   → verification-before-completion → code-review → pr → git-workflow（finishing）
```

**修 bug**

```
diagnosing-bugs → tdd（补回归测试）→ verification-before-completion → code-review
```

**接手陌生仓库**

```
codebase-onboarding → improve-codebase-architecture（可选）→ ask-matt（决定下一步）
```

**发布**

```
verification-before-completion → shipping-and-launch（production-audit / observability）
   → ci-cd-and-automation → git-workflow（版本与 tag）→ handoff/retro（收尾）
```

**维护期**

```
living-docs-governance（文档防漂移）· performance-optimization（性能基线）
   · security-and-hardening（安全审计）· deprecation-and-migration（下线与迁移）
```

**文档任务**

```
doc-coauthoring（流程）→ article-writing.md（长文语气与结构）
   写 skill / 规则文件 → writing-for-agents
```

---

## 维护提示

- 技能目录名必须等于 frontmatter `name`，且每个目录必须有 `SKILL.md` 与 `description`。
- 新增/修改技能后，`skills/` 需与 `core/` + `workflow/` + `vendor/` 重新拍平（逐文件一致）。
- `references/shared/*.md` 是按引用它的技能各放一份（不是仓库根一份）；同步上游时按 hunk 合并，别覆盖吸收方目录里本地维护的 reference 与 description。
- 修改被合并技能时，改吸收方目录下的 reference 文件，不要试图恢复已删除的被吸收技能目录。
- 本手册的「能力 / 何时用」以各技能 description 与正文为准；两者冲突时以技能正文为准，并顺手修 description。
