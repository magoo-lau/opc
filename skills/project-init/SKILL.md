---
name: project-init
description: 初始化新项目，创建标准目录结构、复制技术栈模板、生成配置文件和 PROJECT-STATUS.md
---

# 项目初始化

## 概述
初始化一个新项目的完整流程，建立标准化的项目结构和文档体系。

## 使用时机
当用户说"初始化项目"、"开始新项目"、"创建项目"时使用。

## 前置条件
- 确定了项目名称
- 确定了技术栈（可多选）

## 可选技术栈

**后端**（选一个）：
- `node-js` — Node.js + TypeScript
- `python` — Python + FastAPI
- `go` — Go
- `java` — Java + Spring Boot

**前端**（选一个或不要）：
- `vue2` — Vue 2
- `vue3` — Vue 3 + TypeScript
- `react` — React + TypeScript

示例组合：
- `["node-js"]` — 纯后端项目
- `["java", "vue3"]` — 后端 Java + 前端 Vue3
- `["python", "react"]` — 后端 Python + 前端 React

## 执行步骤

### 1. 确认项目信息
向用户确认：
- 项目名称
- 项目简述（一句话）
- 技术栈选择（后端 + 前端，可多选）
- 版本号（默认 v0.1.0）

### 2. 创建项目配置
创建 `.solo-dev/config.json`：
```json
{
  "automation": "full",
  "strictness": "normal",
  "maxVerifierLoops": 3,
  "skipRoles": [],
  "techStack": ["<用户选择的技术栈列表>"]
}
```
techStack 为数组，支持多选。

### 3. 复制技术栈模板
对用户选择的每个技术栈，从插件的 `templates/<techStack>/` 目录复制规范文件到项目 `docs/standards/`：

**后端模板复制**：
- coding-standards.md → docs/standards/coding-standards.md
- database-standards.md → docs/standards/database-standards.md
- design-standards.md → docs/standards/design-standards.md

**前端模板复制**（如果选了前端）：
- coding-standards.md → docs/standards/frontend-coding-standards.md
- database-standards.md → docs/standards/frontend-data-standards.md
- design-standards.md → docs/standards/frontend-design-standards.md

如果选了多个技术栈，所有模板都复制，用目录区分：
```
docs/standards/
├── backend/
│   ├── coding-standards.md
│   ├── database-standards.md
│   └── design-standards.md
└── frontend/
    ├── coding-standards.md
    ├── data-standards.md
    └── design-standards.md
```

### 4. 创建文档目录结构
```
docs/
├── PROJECT-STATUS.md
├── backlog.md
├── changelog.md
├── standards/
│   ├── coding-standards.md
│   ├── database-standards.md
│   └── design-standards.md
└── iterations/
    └── iter-001-v0.1/
        ├── requirements/
        ├── design/
        ├── implementation/
        ├── quality/
        └── release/
```

### 5. 初始化 PROJECT-STATUS.md
写入初始状态：
```markdown
# 项目状态

## 基本信息
- 项目名称：{name}
- 技术栈：{techStack}
- 创建日期：{date}
- 当前迭代：iter-001 (v0.1.0)

## 当前阶段：未开始
## 迭代进度：░░░░░░░░░░ 0%

### 当前迭代各阶段
| 阶段 | 状态 | 验证 | 阻塞项 |
|------|------|------|--------|
| 需求 | ⬜ 未开始 | — | — |
| 设计 | ⬜ 未开始 | — | — |
| 开发 | ⬜ 未开始 | — | — |
| 质量 | ⬜ 未开始 | — | — |
| 发布 | ⬜ 未开始 | — | — |

### 验证官活跃问题
（无）

### 文档索引
- [编码规范](standards/coding-standards.md)
- [数据库规范](standards/database-standards.md)
- [设计规范](standards/design-standards.md)
```

### 6. 初始化 backlog.md
```markdown
# 需求池

## Priority: High
（待填充）

## Priority: Medium
（待填充）

## Priority: Low
（待填充）
```

### 7. 初始化 changelog.md
```markdown
# 变更日志

## v0.1.0 ({date})
### Added
- 项目初始化
```

### 8. 生成基础设施文件
从每个选中的技术栈模板复制 CI 配置、Docker 配置等到项目根目录。
如果选了后端 + 前端，后端配置放项目根目录，前端配置放 `frontend/` 目录。

## 完成标志
- `.solo-dev/config.json` 存在
- `docs/PROJECT-STATUS.md` 存在且格式正确
- `docs/standards/` 包含 3 个规范文件
- `docs/iterations/iter-001-v0.1/` 目录结构完整
- 建议用户使用 `/po` 开始需求分析
