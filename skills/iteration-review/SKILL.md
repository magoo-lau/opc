---
name: iteration-review
description: 迭代回顾，总结迭代成果，更新 backlog 和 changelog，生成迭代总结
---

# 迭代回顾

## 概述
在迭代完成后进行回顾，总结成果，更新项目文档。

## 使用时机
- 迭代的发布阶段已完成
- 用户说"迭代回顾"、"总结迭代"、"回顾"时

## 执行步骤

### 1. 收集迭代信息
- 读取当前迭代的 iteration-plan.md
- 读取 quality-report.md
- 读取 release-notes.md
- 统计：完成的故事数、测试覆盖率、已知问题

### 2. 生成迭代总结
在迭代目录下创建 `iteration-summary.md`：
```markdown
# 迭代总结：iter-{NNN} ({version})

## 完成情况
- 计划故事数：{total}
- 完成故事数：{done}
- 完成率：{rate}%

## 质量指标
- 测试覆盖率：{coverage}%
- 验证官问题数：{issues}
- 已解决问题数：{resolved}

## 关键成果
{列出主要交付物}

## 遗留问题
{列出未解决的问题}

## 经验教训
{记录本次迭代的经验}
```

### 3. 更新 changelog
将本次迭代的变更追加到 `docs/changelog.md`：
```markdown
## {version} ({date})
### Added
- {新增功能}

### Changed
- {变更内容}

### Fixed
- {修复内容}
```

### 4. 更新 backlog
- 将已完成的需求标记为 ✅
- 将未完成的需求移回 backlog 或放入下一迭代
- 添加迭代中发现的新需求

### 5. 更新 PROJECT-STATUS.md
- 迭代状态改为 ✅ 已发布
- 记录迭代完成日期

## 完成标志
- iteration-summary.md 已生成
- changelog.md 已更新
- backlog.md 已更新
- PROJECT-STATUS.md 已更新
