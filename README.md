# Solo Dev — 一人公司全流程软件开发 Plugin

> 通过 Agent 角色体系 + 细粒度 Skill + 自动验证闭环，规范化软件开发的完整生命周期。

## 概述

Solo Dev 是一个 Claude Code Plugin，模拟一个完整的软件研发团队。9 个 Agent 角色各司其职，56 个 Skill 覆盖从需求分析到部署运维的全流程，验证官自动闭环确保每个阶段的产出质量。

**核心理念：**
- **角色驱动** — 通过 Agent 模拟产品经理、架构师、开发、测试、运维、安全等角色
- **规范内置** — 预定义完整的编码/数据库/设计规范，开箱即用
- **自动闭环** — 验证官自动验证 + 自动修复，确保质量
- **文档驱动** — 每个阶段输出标准化 Markdown 文档
- **迭代管理** — 支持多次迭代，增量更新文档

## 快速开始

### 1. 安装插件

将 `solo-dev` 目录放置到 Claude Code 的插件路径下。

### 2. 初始化项目

```
> /pm
```

与项目经理 Agent 对话，使用 `project-init` 技能初始化项目。选择技术栈组合（如 Java + Vue3），插件会自动创建：

```
你的项目/
├── .solo-dev/
│   └── config.json              # 项目配置
├── docs/
│   ├── PROJECT-STATUS.md        # 全局状态看板
│   ├── backlog.md               # 需求池
│   ├── changelog.md             # 变更日志
│   ├── standards/               # 编码/数据库/设计规范
│   └── iterations/
│       └── iter-001-v0.1/       # 迭代文档
│           ├── requirements/    # PRD、用户故事、验收标准
│           ├── design/          # 架构、API、数据模型
│           ├── implementation/  # 实现笔记
│           ├── quality/         # 测试策略、质量报告
│           └── release/         # 发布计划、部署指南
```

### 3. 开始开发

按阶段推进，每个阶段完成后验证官自动验证并推进到下一阶段：

```
需求分析 → 设计 → 开发 → 质量保证 → 发布
```

## Agent 角色

| 命令 | 角色 | 职责 |
|------|------|------|
| `/pm` | 项目经理 | 统筹调度、迭代管理、进度追踪 |
| `/po` | 产品经理 | 需求分析、用户故事、优先级排序 |
| `/ux` | UX 设计师 | 用户流程、交互设计、可用性审查 |
| `/architect` | 架构师 | 架构设计、技术选型、API 设计 |
| `/dev` | 开发工程师 | 编码实现、TDD、代码审查 |
| `/qa` | QA 工程师 | 测试策略、质量门控 |
| `/devops` | DevOps 工程师 | CI/CD、部署、监控、运维 |
| `/sec` | 安全工程师 | 安全审查、漏洞评估、合规 |
| `/verify` | 验证官 | 独立验证每个阶段产出 |

你可以直接与任何 Agent 交互，也可以让 PM 统筹调度。

## 技术栈支持

支持后端 + 前端自由组合：

| 类型 | 可选项 |
|------|--------|
| 后端 | `node-js`、`python`、`go`、`java` |
| 前端 | `vue2`、`vue3`、`react` |

常用组合示例：
- `["node-js"]` — 纯后端 API 项目
- `["java", "vue3"]` — 后端 Spring Boot + 前端 Vue3
- `["python", "react"]` — 后端 FastAPI + 前端 React
- `["go"]` — Go 微服务

每个技术栈模板包含 14 个文件：编码规范、数据库规范、设计规范、项目结构、CI 模板、Docker 配置、7 个文档模板。

## 技能清单

### 项目管理（项目经理）

| 技能 | 说明 |
|------|------|
| `project-init` | 初始化项目，创建目录结构、复制模板、生成配置 |
| `iteration-start` | 开始新迭代，从 backlog 选取需求 |
| `iteration-review` | 迭代回顾，总结成果、更新文档 |
| `project-status` | 查看和更新全局项目状态 |
| `phase-transition` | 阶段切换，触发验证官验证 |
| `workflow-config` | 配置自动化级别和验证严格程度 |

### 需求分析（产品经理）

| 技能 | 说明 |
|------|------|
| `requirements-gathering` | 需求收集与整理 |
| `user-story-writing` | 编写用户故事和验收标准 |
| `backlog-management` | 需求池管理和优先级排序 |
| `prd-writing` | 编写产品需求文档 |
| `acceptance-criteria` | 可测试的验收标准定义 |

### UX 设计

| 技能 | 说明 |
|------|------|
| `user-flow-design` | 用户流程/旅程设计 |
| `wireframe-design` | 线框图与交互设计 |
| `usability-review` | 可用性审查（尼尔森 10 项启发式） |
| `accessibility-check` | 无障碍访问检查（WCAG 2.1 AA） |

### 架构设计（架构师）

| 技能 | 说明 |
|------|------|
| `system-design` | 系统架构设计（模块划分、服务边界） |
| `api-design` | RESTful/GraphQL API 接口设计 |
| `data-modeling` | 数据库建模与 ER 图 |
| `tech-selection` | 技术选型评估与对比 |
| `security-architecture` | 安全架构设计 |
| `scalability-design` | 可扩展性设计 |
| `design-patterns` | 设计模式选择与应用 |

### 开发实施（开发工程师）

| 技能 | 说明 |
|------|------|
| `tdd-workflow` | 测试驱动开发（Red/Green/Refactor） |
| `coding-standards` | 代码风格与编码规范检查 |
| `database-standards` | 数据库命名/索引/迁移规范 |
| `design-standards` | 设计规范检查（SOLID/DRY/KISS） |
| `code-review` | 代码审查（正确性/可读性/安全性/性能） |
| `refactoring` | 重构指导 |
| `bug-fixing` | 系统化 Bug 修复（复现→定位→修复→验证） |
| `performance-optimization` | 性能优化 |

### 质量保证（QA 工程师）

| 技能 | 说明 |
|------|------|
| `test-strategy` | 测试策略制定（测试金字塔） |
| `unit-testing` | 单元测试编写 |
| `integration-testing` | 集成测试编写 |
| `e2e-testing` | 端到端测试 |
| `performance-testing` | 性能/压力测试 |
| `quality-gate` | 质量门控检查 |

### 部署运维（DevOps 工程师）

| 技能 | 说明 |
|------|------|
| `ci-setup` | CI 流水线配置 |
| `cd-setup` | CD 部署流水线配置 |
| `containerization` | 容器化（Docker） |
| `infrastructure-as-code` | 基础设施即代码 |
| `monitoring-setup` | 监控与告警配置 |
| `incident-response` | 故障响应与处理 |
| `release-management` | 版本发布管理 |

### 安全（安全工程师）

| 技能 | 说明 |
|------|------|
| `security-review` | 安全代码审查（OWASP Top 10） |
| `vulnerability-assessment` | 漏洞扫描与评估 |
| `dependency-audit` | 依赖安全审计 |
| `compliance-check` | 合规性检查 |
| `secrets-management` | 密钥/凭证管理规范 |

### 验证（验证官）

| 技能 | 说明 |
|------|------|
| `verify-requirements` | PRD 完整性、一致性验证 |
| `verify-architecture` | 架构设计满足需求验证 |
| `verify-code-standards` | 代码规范合规验证 |
| `verify-database-standards` | 数据库规范合规验证 |
| `verify-design-standards` | 设计规范合规验证 |
| `verify-test-coverage` | 测试覆盖率验证 |
| `verify-release-readiness` | 发布就绪度验证 |
| `verify-security` | 安全合规验证 |

每个验证技能支持三个严格程度：`relaxed`（宽松）、`normal`（标准）、`strict`（严格）。

## 自动验证闭环

默认全自动模式：

```
Agent 产出 → 验证官验证
  ├── 通过 → 推进下一阶段
  └── 未通过 → 自动调度 Agent 修复 → 重新验证 → 循环
      └── 超过上限（默认 3 轮）→ 升级给用户
```

可配置为半自动模式：每轮验证后暂停等待用户确认。

## 项目配置

`.solo-dev/config.json`：

```json
{
  "automation": "full",
  "strictness": "normal",
  "maxVerifierLoops": 3,
  "skipRoles": [],
  "techStack": ["java", "vue3"]
}
```

| 配置项 | 说明 | 可选值 |
|--------|------|--------|
| `automation` | 自动化级别 | `full`（全自动）、`semi`（半自动） |
| `strictness` | 验证严格程度 | `relaxed`、`normal`、`strict` |
| `maxVerifierLoops` | 最大自动修复轮次 | 数字，默认 3 |
| `skipRoles` | 跳过的角色 | 如 `["security"]` 跳过安全审查 |
| `techStack` | 技术栈（可多选） | 见上方技术栈支持 |

## 典型工作流

```
1. /pm → project-init       初始化项目，选择 Java + Vue3
2. /po → requirements       分析需求，编写 PRD 和用户故事
3. /verify                  验证 PRD 完整性 → 自动通过
4. /architect → design      架构设计、API 设计、数据建模
5. /verify                  验证架构合理性 → 自动通过
6. /dev → tdd-workflow      TDD 编码实现
7. /verify                  验证代码规范 → 发现问题 → 自动修复 → 重新验证 → 通过
8. /qa → test-strategy      制定测试策略，编写测试
9. /verify                  验证测试覆盖率 → 通过
10. /devops → release       配置 CI/CD、部署、发布
11. /verify                 验证发布就绪度 → 通过
12. /pm → iteration-review  迭代回顾，更新 backlog
13. /pm → iteration-start   开始下一迭代
```

## 目录结构

```
solo-dev/
├── .claude-plugin/
│   └── plugin.json            # 插件清单
├── CLAUDE.md                  # 插件指令
├── agents/                    # 9 个 Agent 角色定义
│   ├── project-manager.md
│   ├── product-owner.md
│   ├── ux-designer.md
│   ├── architect.md
│   ├── developer.md
│   ├── qa-engineer.md
│   ├── devops-engineer.md
│   ├── security-engineer.md
│   └── verifier.md
├── skills/                    # 56 个 Skill
│   ├── project-init/
│   ├── requirements-gathering/
│   ├── system-design/
│   ├── tdd-workflow/
│   ├── ...（共 56 个目录）
│   └── verify-security/
├── templates/                 # 7 套技术栈模板
│   ├── node-js/               # 14 文件
│   ├── python/                # 14 文件
│   ├── go/                    # 14 文件
│   ├── java/                  # 14 文件
│   ├── vue2/                  # 14 文件
│   ├── vue3/                  # 14 文件
│   └── react/                 # 14 文件
├── hooks/
│   ├── hooks.json             # SessionStart 钩子配置
│   └── session-start          # 启动脚本
└── references/                # 参考文档
```

## 许可证

MIT
