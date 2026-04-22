---
name: release-management
description: 版本发布管理，版本号管理、changelog 生成、发布说明
---

# 版本发布管理

规范版本号管理、发布流程和发布文档，确保每次发布可控可追溯。

## 版本号规范

遵循语义化版本（Semantic Versioning）：`Major.Minor.Patch`

- **Major**：不兼容的 API 变更（破坏性变更）
- **Minor**：向后兼容的功能新增
- **Patch**：向后兼容的问题修复

版本号示例：`1.2.3`

预发布版本标记：`1.2.3-alpha.1`、`1.2.3-beta.1`、`1.2.3-rc.1`

## 发布检查清单

发布前确认以下事项：

- [ ] 所有测试通过（单元、集成、E2E）
- [ ] 代码审查完成并合并
- [ ] 文档已更新（API 文档、使用说明）
- [ ] 配置已更新（环境变量、依赖版本）
- [ ] 数据库迁移脚本已准备（如需要）
- [ ] 回滚方案已确认

## 发布流程

```
创建发布分支 → 更新版本号 → 更新 changelog → 打 tag → 部署
```

### 1. 创建发布分支

从主分支创建 `release/vX.Y.Z` 分支

### 2. 更新版本号

在 `package.json` / `pyproject.toml` / 项目配置文件中更新版本号

### 3. 更新 changelog

根据自上次发布以来的变更，按类型整理 changelog

### 4. 打 tag

```bash
git tag -a vX.Y.Z -m "Release vX.Y.Z"
```

### 5. 部署

按照 CD 流水线部署到 staging 验证，再部署到 production

## 发布说明模板

```markdown
# vX.Y.Z 发布说明

发布日期：YYYY-MM-DD

## 新增
- [功能描述] (#PR号)

## 变更
- [变更描述] (#PR号)

## 修复
- [修复描述] (#PR号)

## 已知问题
- [已知问题及临时解决方案]

## 升级指南
- [需要执行的迁移步骤]
- [需要更新的配置项]
```

## 输出文件

每次发布产出以下文档，存放在 `docs/iterations/iter-xxx/release/` 目录下：

| 文件 | 内容 |
|------|------|
| `release-plan.md` | 发布计划：包含版本号、发布范围、时间安排、检查清单 |
| `release-notes.md` | 发布说明：新增/变更/修复/已知问题 |
| `deployment-guide.md` | 部署指南：部署步骤、配置变更、数据库迁移、回滚步骤 |
