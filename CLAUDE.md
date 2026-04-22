# Solo Dev — 一人公司全流程软件开发 Plugin

## 概述

Solo Dev 是一个 Claude Code Plugin，通过 Agent 角色体系 + 细粒度 Skill + 自动验证闭环，规范化软件开发的完整生命周期。适用于独立开发者以系统化的方式完成从需求分析到部署运维的全部工作。

## Agent 角色

本插件定义了 9 个 Agent 角色，模拟一个完整的软件研发团队：

| Agent | 命令 | 职责 |
|-------|------|------|
| 项目经理 | `/pm` | 统筹调度、迭代管理、进度追踪 |
| 产品经理 | `/po` | 需求分析、用户故事、优先级排序 |
| UX 设计师 | `/ux` | 用户流程、交互设计、可用性审查 |
| 架构师 | `/architect` | 架构设计、技术选型、API 设计 |
| 开发工程师 | `/dev` | 编码实现、TDD、代码审查 |
| QA 工程师 | `/qa` | 测试策略、质量门控 |
| DevOps 工程师 | `/devops` | CI/CD、部署、监控、运维 |
| 安全工程师 | `/sec` | 安全审查、漏洞评估、合规 |
| 验证官 | `/verify` | 独立验证每个阶段产出 |

## 项目状态管理

### 配置文件 `.solo-dev/config.json`

```json
{
  "automation": "full",
  "strictness": "normal",
  "maxVerifierLoops": 3,
  "skipRoles": [],
  "techStack": ["node-js"]
}
```

- `automation`: `"full"`（全自动闭环）| `"semi"`（半自动，需用户确认）
- `strictness`: `"relaxed"` | `"normal"` | `"strict"`
- `maxVerifierLoops`: 验证失败后最大自动修复轮次
- `skipRoles`: 跳过的角色（如小项目跳过 `["security"]`）
- `techStack`: 技术栈数组，可选择多个。可选值：
  - 后端：`"node-js"`、`"python"`、`"go"`、`"java"`
  - 前端：`"vue2"`、`"vue3"`、`"react"`
  - 示例：`["java", "vue3"]` 表示后端 Java + 前端 Vue3

### 全局状态 `docs/PROJECT-STATUS.md`

维护项目当前阶段、迭代进度、验证状态等全局信息。

## 阶段流转

开发流程按以下阶段顺序进行：

```
需求分析 → 设计 → 开发 → 质量保证 → 发布
```

每个阶段切换时（`phase-transition` skill）：
1. Verifier 自动验证当前阶段产出
2. 通过 → 推进到下一阶段
3. 未通过 → 自动调度对应 Agent 修复 → 重新验证（循环，最多 maxVerifierLoops 轮）

## 自动验证闭环

**全自动模式（默认）**：
```
Agent 产出 → Verifier 验证
  ├── 通过 → 推进下一阶段
  └── 未通过 → 自动调度 Agent 修复 → 重新验证 → 循环
      └── 超过 maxVerifierLoops → 升级给用户
```

**半自动模式**：
每轮 Verifier 验证后暂停，等待用户确认再执行修复。

## 文档产出

每个阶段产出标准化的 Markdown 文档：

```
docs/
├── PROJECT-STATUS.md          # 全局状态看板
├── backlog.md                 # 需求池
├── changelog.md               # 变更日志
├── standards/                 # 编码/数据库/设计规范
└── iterations/
    └── iter-001-v0.1/
        ├── requirements/      # PRD、用户故事、验收标准
        ├── design/            # 架构、API、数据模型
        ├── implementation/    # 实现笔记
        ├── quality/           # 测试策略、质量报告
        └── release/           # 发布计划、部署指南
```

迭代 2+ 产出增量文档（PRD-delta.md、architecture-delta.md 等）。

## 规范内置

插件预定义完整的编码规范、数据库规范、设计规范，项目初始化时自动复制到 `docs/standards/`，无需用户手动配置。支持多技术栈选择：

- **后端**：Node.js、Python、Go、Java
- **前端**：Vue2、Vue3、React

项目初始化时可同时选择后端 + 前端技术栈（如 Java + Vue3），对应模板会合并到项目规范中。

## 使用方式

1. 调用 `solo-dev:project-init` 初始化项目
2. 通过 `/pm` 让项目经理统筹调度，或直接使用 `/po`、`/architect` 等命令与特定角色交互
3. 每个阶段完成后 Verifier 自动验证，通过后自动推进
4. 调用 `solo-dev:iteration-review` 完成迭代回顾
5. 调用 `solo-dev:iteration-start` 开始新迭代
