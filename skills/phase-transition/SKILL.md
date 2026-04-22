---
name: phase-transition
description: 阶段切换，触发 Verifier 验证当前阶段，通过后推进到下一阶段，未通过则回退并自动修复
---

# 阶段切换

## 概述
管理开发流程中的阶段切换。每次切换前触发 Verifier 验证当前阶段产出，确保质量。

## 使用时机
- 当前阶段的文档/代码已完成，准备进入下一阶段时
- 用户说"进入下一阶段"、"阶段切换"、"完成需求分析"等

## 阶段流转顺序
```
未开始 → 需求 → 设计 → 开发 → 质量 → 发布
```

## 执行步骤

### 1. 确认当前阶段
读取 PROJECT-STATUS.md，确认当前阶段。

### 2. 触发 Verifier 验证
调用对应阶段的验证 Skill：
- 需求阶段 → `verify-requirements`
- 设计阶段 → `verify-architecture`
- 开发阶段 → `verify-code-standards` + `verify-database-standards` + `verify-design-standards`
- 质量阶段 → `verify-test-coverage`
- 发布阶段 → `verify-release-readiness`

### 3. 处理验证结果

**全自动模式（默认）**：
```
验证通过 → 更新 PROJECT-STATUS → 推进到下一阶段
验证未通过 → 自动调度对应 Agent 修复 → 重新验证 → 循环（最多 maxVerifierLoops 轮）
  → 超过上限 → 升级给用户
```

**半自动模式**：
```
验证通过 → 更新 PROJECT-STATUS → 推进到下一阶段
验证未通过 → 展示问题 → 等待用户确认 → 执行修复 → 重新验证
```

### 4. 更新项目状态
- 更新 PROJECT-STATUS.md 中的阶段状态
- 更新进度百分比
- 记录验证官问题

### 5. 建议下一步
根据新阶段建议对应的 Agent 和操作。

## 完成标志
- PROJECT-STATUS.md 已更新到新阶段
- 验证通过或有明确的升级记录
- 用户知道下一步该做什么
