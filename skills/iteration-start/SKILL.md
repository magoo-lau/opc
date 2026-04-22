---
name: iteration-start
description: 开始新迭代，从 backlog 选取需求，创建迭代目录和迭代计划
---

# 开始新迭代

## 概述
从 backlog 中选取需求，创建新的迭代目录结构，生成迭代计划。

## 使用时机
- 上一迭代已完成发布
- 用户说"开始新迭代"、"开始 v0.2"、"下一轮"时

## 执行步骤

### 1. 查看当前状态
- 读取 PROJECT-STATUS.md 确认上一迭代已发布
- 读取 backlog.md 查看待处理需求

### 2. 确认迭代信息
向用户确认：
- 新迭代版本号（自动递增，如 v0.1 → v0.2）
- 迭代目标（一句话描述）
- 本次迭代包含的需求（从 backlog 选取）

### 3. 创建迭代目录
```
docs/iterations/iter-002-v0.2/
├── requirements/
├── design/
├── implementation/
├── quality/
└── release/
```

对于迭代 2+，需求文档和设计文档使用增量格式：
- requirements/PRD-delta.md — 增量需求
- design/architecture-delta.md — 架构变更
- design/api-spec-delta.md — API 变更

### 4. 生成迭代计划
在迭代目录下创建 `iteration-plan.md`：
```markdown
# 迭代计划：iter-{NNN} ({version})

## 迭代目标
{目标描述}

## 包含需求
| ID | 用户故事 | 优先级 |
|----|---------|--------|
| {id} | {story} | {priority} |

## 阶段计划
| 阶段 | 预计产出 | 负责 Agent |
|------|---------|-----------|
| 需求 | PRD-delta.md | PO |
| 设计 | architecture-delta.md, api-spec-delta.md | Architect |
| 开发 | 实现代码 | Developer |
| 质量 | quality-report.md | QA |
| 发布 | release-notes.md | DevOps |
```

### 5. 更新项目状态
更新 PROJECT-STATUS.md：
- 当前迭代改为新迭代
- 所有阶段状态重置为 ⬜ 未开始
- 迭代历史中添加新条目

### 6. 更新 backlog
将选中的需求标记为当前迭代。

## 完成标志
- 迭代目录已创建
- iteration-plan.md 已生成
- PROJECT-STATUS.md 已更新
- 建议用户使用 `/po` 开始需求分析
