# vendor：外部整合技能

这里是从其它开源技能仓库挑选并镜像的技能（`processor` 之外的来源）。`skills/` 下的对应目录由本目录拍平而来，除「引用重映射」与「合并历史」两节记录的改写外与上游一致。

## 来源与许可

| 目录 | 上游仓库 | 本快照 commit | 许可 |
|---|---|---|---|
| `agent-skills/` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8`（2026-12-03） | MIT |
| `superpowers/` | [obra/superpowers](https://github.com/obra/superpowers) | `22f0b46`（2026-11-03） | MIT |
| `ecc/` | [affaan-m/ECC](https://github.com/affaan-m/ECC) | `4adeee67`（2026-12-03） | MIT |
| `anthropics-skills/` | [anthropics/skills](https://github.com/anthropics/skills) | `c82f95b`（2026-12-08，收录的 2 个技能自 `ca45fc4` 起无变化） | **专有**（见各技能 `LICENSE.txt`，仅本机使用，勿分发） |

## 收录清单（14 个）

### agent-skills（7）

| 技能 | 用途 |
|---|---|
| `constraint-driven-development` | 把项目质量门槛写成 `CONSTRAINTS.md`，并检查 diff 是否偷降标准（跳过测试、加 ignore、删断言） |
| `security-and-hardening` | OWASP、输入/会话/依赖安全、供应链与隐私合规 |
| `git-workflow-and-versioning` | 分支策略、原子提交、PR 拆分、语义化版本与 changelog；含 worktree 与分支收尾（吸收自 superpowers） |
| `performance-optimization` | 前后端/查询/数据库性能，N+1、Core Web Vitals、profiling；含基准方法（吸收自 ECC） |
| `deprecation-and-migration` | 旧系统/API 弃用与迁移、expand–contract、生产 schema 变更；含迁移工具手册（吸收自 ECC） |
| `shipping-and-launch` | 发布前清单、灰度、监控、回滚策略；含生产就绪审计与可观测性指南（分别吸收自 ECC、agent-skills） |
| `ci-cd-and-automation` | CI/CD 流水线、质量门禁、测试与部署策略 |

### superpowers（1）

| 技能 | 用途 |
|---|---|
| `verification-before-completion` | 「没有新鲜验证证据不许宣称完成」的硬门禁；含六阶段验证循环（吸收自 ECC） |

### ecc（4）

| 技能 | 用途 |
|---|---|
| `codebase-onboarding` | 陌生仓库上手：架构图、入口、约定、初始 `CLAUDE.md` |
| `e2e-testing` | Playwright E2E、Page Object、CI 集成、防 flaky；含本地 Web 应用测试 runbook（吸收自 anthropics-skills，专有许可） |
| `living-docs-governance` | 维护期文档防漂移：宪法/地图/状态/历史四类角色；含知识库操作（吸收自 ECC `knowledge-ops`） |
| `accessibility` | WCAG 2.2 AA：语义、焦点、对比度、屏幕阅读器（Web/iOS/Android） |

### anthropics-skills（2，专有许可）

| 技能 | 用途 |
|---|---|
| `doc-coauthoring` | 结构化文档协同写作（提案、技术规格、决策文档）；含长文写作规则（吸收自 ECC `article-writing`） |
| `frontend-design` | 有辨识度的前端视觉方向、字体与排版；含设计系统提取与审计（吸收自 ECC `design-system`） |

> `docx` / `pdf` / `pptx` / `xlsx` 未收录：它们已安装在 `~/.claude/skills/`，且为 Anthropic 专有许可，复制进本仓库只会产生重复副本。

## 合并历史（2026-11-04）

首批整合了 31 个外部技能；随后为减少触发竞争、增强原有技能，把 17 个被吸收技能合并进了吸收方的 reference 文件。**内容未丢失**：每个被吸收技能的正文完整保留在吸收方目录下的 reference 文件里（只去掉 YAML frontmatter，文件头注明来源与许可），吸收方的 `SKILL.md` 加了一行指针并扩展了 description 以保留原触发词。

| 吸收方（保留） | 被吸收技能 | reference 文件 | 来源 |
|---|---|---|---|
| `code-review`（workflow） | agent-skills `code-simplification` | `simplification.md` | MIT |
| `codebase-design`（workflow） | agent-skills `api-and-interface-design` | `api-design.md` | MIT |
| `research`（workflow） | agent-skills `source-driven-development` | `source-driven.md` | MIT |
| `implement-spec`（workflow） | superpowers `dispatching-parallel-agents` | `parallel-agents.md` | MIT |
| `implement-spec`（workflow） | ecc `change-impact` | `change-impact.md` | MIT |
| `handoff`（workflow） | agent-skills `context-engineering`（拆分·主体） | `context-engineering.md` | MIT |
| `writing-for-agents`（workflow） | agent-skills `context-engineering`（拆分·Level 1 规则文件） | `rules-files.md` | MIT |
| `git-workflow-and-versioning` | superpowers `using-git-worktrees` | `worktrees.md` | MIT |
| `git-workflow-and-versioning` | superpowers `finishing-a-development-branch` | `finishing.md` | MIT |
| `shipping-and-launch` | ecc `production-audit` | `production-audit.md` | MIT |
| `shipping-and-launch` | agent-skills `observability-and-instrumentation` | `observability.md` | MIT |
| `performance-optimization` | ecc `benchmark` | `benchmark.md` | MIT |
| `deprecation-and-migration` | ecc `database-migrations` | `database-migrations.md` | MIT |
| `e2e-testing` | anthropics-skills `webapp-testing` | `playwright-runbook.md` + `scripts/with_server.py` + `examples/*.py` | **专有**（`LICENSE-webapp-testing.txt`） |
| `frontend-design` | ecc `design-system` | `design-system.md` | MIT |
| `verification-before-completion` | ecc `verification-loop` | `verification-loop.md` | MIT |
| `living-docs-governance` | ecc `knowledge-ops` | `knowledge-ops.md` | MIT |
| `doc-coauthoring` | ecc `article-writing` | `article-writing.md` | MIT |

因此，vendor 内的吸收方技能目录相对上游**多出 reference 文件、SKILL.md 有改动**；被吸收技能的目录已从 vendor 删除。

## 引用重映射

上游技能互相引用时用的是各自仓库的技能名。为了让它们在 proc-skills 内可解析，镜像中做了如下**只替换反引号内技能名**的改写：

| 上游引用 | 替换为（proc-skills 内） | 涉及技能 |
|---|---|---|
| `code-review-and-quality` | `code-review` | constraint-driven-development、git-workflow-and-versioning |
| `test-driven-development` | `tdd` | constraint-driven-development |
| `tdd-workflow` | `tdd` | production-audit（现为 shipping-and-launch 的 reference） |
| `interview-me` | `grilling` | constraint-driven-development |
| `debugging-and-error-recovery` | `diagnosing-bugs` | security-and-hardening、observability-and-instrumentation（现为 shipping-and-launch 的 reference） |
| `architecture-decision-records` | `domain-modeling` | change-impact（现为 implement-spec 的 reference） |
| `contract-first` | `codebase-design`（先改为 `api-and-interface-design`，合并后再改指 codebase-design） | change-impact |
| `security-review` | `security-and-hardening` | production-audit |
| `deployment-patterns` | `shipping-and-launch` | production-audit |
| `incremental-implementation` | `karpathy-guidelines` | deprecation-and-migration |

合并引入的追加改写（被吸收技能中的跨引用随合并更新）：

| 原引用 | 改为 | 位置 |
|---|---|---|
| `verification-loop` | `verification-before-completion` | production-audit.md（See Also） |
| `api-and-interface-design` | `codebase-design` | change-impact.md、git-workflow-and-versioning/SKILL.md |
| `design-system` | `frontend-design` | accessibility/SKILL.md |
| `observability-and-instrumentation` | `shipping-and-launch`（observability.md） | security-and-hardening/SKILL.md |

另有两处手工改写：`constraint-driven-development` 中「`code-review` gives you five axes.」改为「gives you a review process.」；`production-audit.md` 的 See Also 中 `shipping-and-launch` 标注为「this skill is its pre-launch audit reference」。

### 保留未改的上游引用

以下引用在 proc-skills 中没有等价技能，保持原文（均为「可选/参见」性质，不影响主流程）：

| 技能（现位置） | 未解析引用 |
|---|---|
| `accessibility` | `frontend-patterns`、`liquid-glass-design`、`swiftui-patterns`（平台专属） |
| `doc-coauthoring`/article-writing.md | `brand-voice` |
| `implement-spec`/change-impact.md | `module-regression`、`test-collaboration` |
| `living-docs-governance` | `module-governance`（原文即「when installed」） |

## 更新方式

1. 从上游仓库重新复制所选技能到对应目录（保持目录名 = frontmatter `name`）。**注意**：吸收方目录里的 reference 文件与 SKILL.md 改动是本地维护的，重新复制上游时不要覆盖它们；被吸收技能已不在 vendor 中，无需同步。若上游改动落在这些本地改动的重叠处，按 hunk 合并而不是整文件覆盖（2026-12-03 同步即如此处理）。
2. 按上表重新应用引用重映射（或先复制后跑一次替换）。
3. 上游 `references/shared/*.md`（agent-first-clis、definition-of-done、security/performance/accessibility/observability-checklist）已复制到**每个引用它的技能目录**下，原先指向仓库根的 `../../references/*.md` 已改为 `references/shared/*.md`。新增/更新时一并同步，不要只在仓库根放一份。
4. 被吸收技能的示例文件也要随 reference 一起复制：`deprecation-and-migration/examples/postgres-{add-column,column-rename}.sql` 来自 ECC 的 `database-migrations/examples/`。
5. 重新拍平到 `proc-skills/skills/`（core + workflow + vendor），并更新本文件的 commit 记录。
