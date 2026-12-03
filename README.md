# proc-skills

整合 [mattpocock/skills](../mattpocock-skills) 与 [andrej-karpathy/skills](../andrej-karpathy-skills) 的流程型 skill 集合，并从 [agent-skills](../agent-skills)、[superpowers](../superpowers)、[ECC](../ECC)、[anthropics-skills](../anthropics-skills) 精选了补齐工程与文档短板的技能。

- mattpocock 提供工程工作流编排（访谈 → spec → 拆票 → 实现 → review）
- karpathy 提供单条编码行为守则，补上工作流技能的共同盲区：防止 agent 过度设计、顺带重构、写出没人要的抽象
- 外部精选技能补上：维护/发布、质量门槛、安全、性能、Git、E2E 验证、文档治理与文档协同

**每个技能的能力、使用场景与用法见 [SKILLS.md](SKILLS.md)（技能手册）。**

## 目录结构

为兼容 OpenCode / ZCode 的 skill 加载约定（单层目录 `<skills-dir>/<skill-name>/SKILL.md`，目录名必须与 frontmatter `name` 一致），全部 42 个技能拍平在 `skills/` 下：

```
proc-skills/
├── core/karpathy-guidelines/    # 来源：andrej-karpathy/skills（原样镜像）
├── workflow/
│   ├── engineering/             # 来源：mattpocock-skills/skills/engineering（原样镜像 + 局部增强）
│   └── productivity/            # 来源：mattpocock-skills/skills/productivity（原样镜像 + 局部增强）
├── vendor/                      # 外部精选技能（原样镜像 + 引用重映射 + 合并，详见 vendor/README.md）
│   ├── agent-skills/            #  7 个：质量门槛、安全、Git、性能、迁移、发布、CI
│   ├── superpowers/             #  1 个：完成前验证
│   ├── ecc/                     #  4 个：上手、E2E、文档治理、无障碍
│   └── anthropics-skills/       #  2 个：文档协同、前端设计（专有许可，仅本机用）
├── SKILLS.md                    # 技能手册：每个技能的能力 / 使用场景 / 用法
├── skills/                      # 42 个技能，单层平铺（= core + workflow + vendor 拍平）
│   ├── karpathy-guidelines/     # 常驻编码守则：克制、外科手术式修改、可验证成功标准
│   ├── ask-matt/                # 路由：哪个技能适合当前情况
│   ├── grill-with-docs / grilling / grill-me  # 访谈打磨计划/决策，可顺带产出 ADR/术语表
│   ├── domain-modeling/         # 领域模型与术语表（GLOSSARY.md）
│   ├── to-spec / to-tickets     # 会话 → spec → tracer-bullet 票
│   ├── implement / implement-spec  # 按票实现 / 整张 spec 并行实现（含影响面分析、并行分派参考）
│   ├── pr / retro               # PR body 模板 / 会话复盘（改进 agent 环境）
│   ├── prototype/               # 一次性原型验证设计
│   ├── tdd/                     # 测试驱动开发
│   ├── code-review/             # 双轴 review：标准 + 规格（含简化审查参考）
│   ├── codebase-design/         # 深模块设计词汇（含 API/契约设计参考）
│   ├── diagnosing-bugs/         # 疑难 bug 诊断循环
│   ├── research/                # 按一手资料调研（含按官方文档实现参考）
│   ├── handoff/                 # 会话交接（含上下文工程参考）
│   ├── writing-for-agents/      # 给 agent 写文档/skill（含规则文件模板）
│   ├── triage / wayfinder       # issue 状态机 / 超大会话任务地图
│   ├── codebase-onboarding/     # 陌生仓库上手
│   ├── teach / to-questionnaire / wait-what  # 教学 / 出问卷 / 没听懂时重新讲懂
│   ├── setup-matt-pocock-skills/  # issue tracker / triage 标签一次性配置
│   ├── wizard/                  # 交互式向导：只有人能点的步骤
│   └── …                        # 其余为 vendor/ 拍平的外部技能
```

## 技能总览（42 个）

> 每个技能的能力、使用场景与具体用法见 **[SKILLS.md](SKILLS.md)**；本节目录只做归类。

### 原有（28 个，来自 mattpocock + karpathy）

`ask-matt`、`code-review`、`codebase-design`、`diagnosing-bugs`、`domain-modeling`、`grill-me`、`grill-with-docs`、`grilling`、`handoff`、`improve-codebase-architecture`、`implement`、`implement-spec`、`karpathy-guidelines`、`pr`、`prototype`、`research`、`retro`、`setup-matt-pocock-skills`、`tdd`、`teach`、`to-questionnaire`、`to-spec`、`to-tickets`、`triage`、`wait-what`、`wayfinder`、`wizard`、`writing-for-agents`

### 外部精选（14 个）

| 工作域 | 技能 |
|---|---|
| 维护 / 发布 | `shipping-and-launch`、`ci-cd-and-automation`、`deprecation-and-migration` |
| 开发质量 | `verification-before-completion`、`constraint-driven-development`、`security-and-hardening`、`git-workflow-and-versioning`、`performance-optimization` |
| 上手 / 测试 | `codebase-onboarding`、`e2e-testing` |
| UI / 文档 | `accessibility`、`frontend-design`、`doc-coauthoring`、`living-docs-governance` |

### 合并记录（17 个外部技能已并入吸收方）

为减少触发竞争、增强原有技能，以下被吸收技能的内容以 reference 文件形式保留在吸收方目录中，正文只加一行指针，吸收方 description 已扩展以保留原触发词（详见 [vendor/README.md](vendor/README.md) 的合并历史）：

| 吸收方 | ← 被吸收 | 增强 |
|---|---|---|
| `code-review`（原有） | `code-simplification` | 行为不变的简化审查流程 |
| `codebase-design`（原有） | `api-and-interface-design` | API / 模块边界 / 前后端契约设计 |
| `research`（原有） | `source-driven-development` | 实现前按官方文档核对并引用来源 |
| `implement-spec`（原有） | `dispatching-parallel-agents`、`change-impact` | 并行子代理分派；改动前影响面分析 |
| `handoff`（原有） | `context-engineering`（拆分） | 上下文层级、预算管理、可重启会话边界 |
| `writing-for-agents`（原有） | `context-engineering`（拆分） | 规则文件模板（rules-files.md） |
| `git-workflow-and-versioning` | `using-git-worktrees`、`finishing-a-development-branch` | worktree 完整工作流；分支收尾决策 |
| `shipping-and-launch` | `production-audit`、`observability-and-instrumentation` | 生产就绪审计；日志/指标/追踪/告警 |
| `performance-optimization` | `benchmark` | 基线方法（CWV、API 分位、构建反馈时间） |
| `deprecation-and-migration` | `database-migrations` | 迁移工具手册（并发索引、分批回填、down 路径） |
| `e2e-testing` | `webapp-testing` | 本地 Web 应用测试 runbook + 脚本 |
| `frontend-design` | `design-system` | 设计 token 提取与一致性审计 |
| `verification-before-completion` | `verification-loop` | 六阶段验证循环（build→typecheck→lint→test→security→diff） |
| `living-docs-governance` | `knowledge-ops` | 知识库分类/去重/同步/检索 |
| `doc-coauthoring` | `article-writing` | 长文语气、结构模式、禁用模式、质量门 |

## 同步来源

| 目录 | 上游 | 快照 |
|---|---|---|
| `workflow/` | mattpocock-skills | `fe3b143`（2026-12-03 同步） |
| `core/` | andrej-karpathy-skills | `2c60614` |
| `vendor/agent-skills/` | addyosmani/agent-skills | `57d90c8`（2026-12-03） |
| `vendor/superpowers/` | obra/superpowers | `22f0b46`（2026-11-03） |
| `vendor/ecc/` | affaan-m/ECC | `4adeee67`（2026-12-03） |
| `vendor/anthropics-skills/` | anthropics/skills | `ca45fc4`（2026-10-28） |

相对 2026-09-18 的上一版：

- mattpocock 新增 `implement-spec`、`pr`、`retro`，移除 `resolving-merge-conflicts`，`domain-modeling/CONTEXT-FORMAT.md` 更名为 `GLOSSARY-FORMAT.md`
- 外部精选从 31 个合并为 14 个（17 个并入吸收方，见上表）；`skills/` 中的外部技能包含 `vendor/README.md` 记录的引用重映射与合并产物

相对 2026-11-04 的上一版（2026-12-03 同步，未新增或删除技能）：

- mattpocock：`implement` 改为先提交再 review；`to-tickets` 的 Parent 段改为可选；ADR/术语表模板补充「决策演进」与术语互引规则；`wayfinder` 的 GitHub frontier query 改用 `sub_issues` API
- agent-skills：CI action 升到 v6；`git worktree add -b` 修正；OWASP 编号更新到 2025；SSRF 示例降级为「不完整示例」；floor-guard 报告改为 `file:line` 且不再回显敏感行；吸收方的 `source-driven` / `context-engineering` / `observability` 同步更新
- ECC：`accessibility` 补 iOS 17 公告示例；`database-migrations` 大段更正（锁与 rewrite 区分、分批回填、双写排空）并新增 2 个自校验 SQL 示例
- 新增共享 reference：上游把检查清单收进各技能的 `references/shared/`，已同步到 `git-workflow-and-versioning`、`handoff`、`performance-optimization`、`security-and-hardening`、`shipping-and-launch`；原先指向仓库根的 `../../references/*.md` 断链已一并修好

## 在 OpenCode / ZCode 中使用

两边都只认 `<skills-dir>/<skill-name>/SKILL.md` 这种单层结构，`name` 必须与目录名一致（已校验全部匹配）。

### OpenCode（推荐：全局显式技能源）

在 `~/.config/opencode/opencode.json` 的顶层加一条 `skills`，直接指向本仓库的 `skills/`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "E:/Development/projects/skills/proc-skills/skills"
  ]
}
```

- 对所有项目、所有会话生效；修改本仓库后立即生效，**不需要复制副本**。
- 相对路径按当前工作目录解析；跨盘或跨项目请用绝对路径（正斜杠或转义反斜杠）。
- 显式 `skills` 条目优先级最高，同名技能会覆盖项目 `.opencode/skills` 里的旧副本。
- 备选：复制到全局 `~/.config/opencode/skills/`，或项目级 `.opencode/skills/`；两者都会产生副本，需要自行保持同步。
- 也兼容全局 `~/.claude/skills/`、`~/.agents/skills/` 与项目级 `.claude/skills/`、`.agents/skills/`。
- 注意：`~/.zcode/skills` **不是** OpenCode 的扫描路径，放那里 OpenCode 看不到。

### ZCode（用户级）

`mkdir -p ~/.zcode/skills && cp -r /path/to/proc-skills/skills/* ~/.zcode/skills/`，然后在 设置 → 技能 中刷新确认。

### 通用

- 只同步 proc-skills 时，记得清理目标目录里已不存在的旧技能（例如 `resolving-merge-conflicts`，以及本轮合并掉的 17 个：见合并记录）。
- 带 `disable-model-invocation: true` 的 16 个流程入口（`ask-matt`、`to-spec`、`implement-spec` 等）不会出现在模型的自动技能列表里，但仍已注册，可用 `@<skill-id>` 显式加载；要恢复自动触发，删掉该字段或设为 `metadata.opencode/autoinvoke: true`。
- 按需删减：不需要的技能直接删掉对应目录即可，互不依赖（例外：`ask-matt` 是路由；`implement-spec` 调用 `tdd`/`code-review`；`retro` 调用 `writing-for-agents`；vendor 技能的引用重映射见 `vendor/README.md`）。

## 使用方式

- **karpathy-guidelines** 建议作为常驻规则加载（写入 CLAUDE.md / AGENTS.md 或全局规则），对所有编码行为生效；作为 skill 放在 skills 目录中也可按需触发。
- 其余技能按 description 触发即可，无需手动挑选；不确定用哪个时用 `ask-matt` 路由。
- reference 文件（合并产物）不单独触发：它们由吸收方技能在需要时读取，正文各有一行指针标明读取时机。
- 两者关系：karpathy 管每一次编码动作的品味，其余技能管任务之间的流程编排，互不重叠。

## 未收录内容

- `mattpocock-skills/skills/in-progress/`（未完成实验性技能）与 `misc/`（一次性脚手架）未纳入。
- 已毕业并纳入的工程技能：`implement-spec`、`pr`、`retro`（原在 in-progress，现已并入 engineering）。
- ECC 的行业/语言框架专属技能与 ECC 自身工具链技能未纳入；只挑选了语言无关、单文件自包含的工程技能。
- anthropics-skills 的 `docx` / `pdf` / `pptx` / `xlsx` 已安装在 `~/.claude/skills/`（专有许可），不重复收录。
- 原仓库的 issue-tracker 集成需先运行 `setup-matt-pocock-skills` 配置（triage / to-tickets / wayfinder / implement-spec 依赖）。
