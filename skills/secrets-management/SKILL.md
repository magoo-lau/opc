---
name: secrets-management
description: 密钥/凭证管理规范，确保密钥安全存储和使用
---

# 密钥/凭证管理规范

确保 API 密钥、数据库密码、加密密钥等敏感凭证的安全存储和使用。

## 密钥类型

| 类型 | 示例 | 泄露影响 |
|------|------|---------|
| API 密钥 | AWS Access Key、Stripe Key | 服务滥用、费用损失 |
| 数据库密码 | MySQL root、MongoDB 连接串 | 数据泄露、数据篡改 |
| JWT 密钥 | Token 签名密钥 | 身份冒充 |
| 加密密钥 | AES 密钥、RSA 私钥 | 数据解密 |
| OAuth 密钥 | Client ID + Secret | 账号冒充 |
| SSH 密钥 | 部署密钥、GitHub SSH Key | 服务器/GitHub 访问 |

## 管理原则

### 1. 不硬编码

密钥绝不能出现在源代码中。

```javascript
// 错误：硬编码密钥
const dbPassword = 'mysecretpassword123';
const apiKey = 'sk-abc123def456';
const jwtSecret = 'super-secret-key';

// 正确：使用环境变量
const dbPassword = process.env.DB_PASSWORD;
const apiKey = process.env.API_KEY;
const jwtSecret = process.env.JWT_SECRET;
```

### 2. 不提交到版本控制

密钥文件绝不能进入 Git 仓库。

确保 `.gitignore` 包含：

```gitignore
# 环境变量文件
.env
.env.*
!.env.example

# 密钥文件
*.pem
*.key
*.p12
*.pfx
id_rsa*
*.jks

# 配置文件中的敏感部分
config/local.*
secrets.yml
credentials.json
```

### 3. 最小权限

每个密钥只授予完成其功能所需的最小权限。

- 数据库账号：应用使用专用账号，不使用 root
- API 密钥：使用只读密钥完成只读操作
- 云服务 IAM：为每个服务创建独立角色
- 分环境使用不同密钥：开发、测试、生产环境隔离

### 4. 定期轮换

定期更换密钥，降低泄露影响。

| 密钥类型 | 建议轮换周期 |
|---------|-------------|
| 数据库密码 | 90 天 |
| API 密钥 | 90 天 |
| JWT 密钥 | 30-90 天 |
| 加密密钥 | 1 年（或按合规要求） |
| SSH 密钥 | 6 个月 |
| OAuth Secret | 当有泄露嫌疑时立即 |

### 5. 使用环境变量或密钥管理服务

**开发环境：** 使用 `.env` 文件（不提交到 Git）

```bash
# .env 文件
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev
DB_USER=myapp
DB_PASSWORD=dev_password_here

JWT_SECRET=dev_jwt_secret
JWT_EXPIRES_IN=1h

REDIS_URL=redis://localhost:6379
```

```bash
# .env.example（提交到 Git，供团队成员参考）
DB_HOST=
DB_PORT=
DB_NAME=
DB_USER=
DB_PASSWORD=
JWT_SECRET=
JWT_EXPIRES_IN=
REDIS_URL=
```

**生产环境：** 使用密钥管理服务

| 平台 | 密钥管理服务 |
|------|-------------|
| AWS | AWS Secrets Manager / SSM Parameter Store |
| Google Cloud | Secret Manager |
| Azure | Key Vault |
| 通用 | HashiCorp Vault |

```javascript
// AWS Secrets Manager 示例
const { SecretsManager } = require('@aws-sdk/client-secrets-manager');

async function getSecret(secretName) {
  const client = new SecretsManager();
  const response = await client.getSecretValue({ SecretId: secretName });
  return JSON.parse(response.SecretString);
}

// 应用启动时加载
const dbConfig = await getSecret('prod/myapp/database');
```

## 检查项

### 代码中的硬编码密钥

搜索模式：

```
# 通用模式
password\s*=\s*['"]
secret\s*=\s*['"]
api_key\s*=\s*['"]
apikey\s*=\s*['"]
token\s*=\s*['"]
private_key\s*=\s*['"]

# 常见格式
sk-[a-zA-Z0-9]{20,}          # OpenAI / Stripe
AKIA[0-9A-Z]{16}              # AWS Access Key
ghp_[a-zA-Z0-9]{36}           # GitHub Token
eyJ[a-zA-Z0-9._-]+            # JWT Token
-----BEGIN (RSA |EC )?PRIVATE KEY-----  # 私钥
```

### .gitignore 检查

```bash
# 验证 .gitignore 包含密钥相关条目
grep -E '\.env|\.pem|\.key|credentials|secrets' .gitignore
```

### Git 历史检查

```bash
# 检查 Git 历史中是否有密钥泄露
git log --all --full-history -- '*.env' '*.pem' '*.key'
git log -p -S "password = " -S "api_key = "
```

如果发现历史中存在密钥：
- 立即轮换该密钥
- 使用 `git filter-repo` 清理历史（谨慎操作）
- 或使用 BFG Repo-Cleaner

### 环境变量配置检查

- [ ] 所有密钥是否通过环境变量注入
- [ ] `.env.example` 是否与实际需要的变量一致
- [ ] 生产环境是否使用密钥管理服务
- [ ] 应用启动时是否验证必需的环境变量

```javascript
// 正确：启动时验证必需的环境变量
function validateEnv() {
  const required = ['DB_PASSWORD', 'JWT_SECRET', 'API_KEY'];
  const missing = required.filter(key => !process.env[key]);
  if (missing.length > 0) {
    throw new Error(`缺少必需的环境变量: ${missing.join(', ')}`);
  }
}
```

## 密钥轮换策略

### 轮换流程

```
1. 生成新密钥
2. 同时支持新旧密钥（过渡期）
3. 部署使用新密钥的代码
4. 验证新密钥正常工作
5. 吊销旧密钥
6. 确认无影响
```

### 数据库密码轮换示例

```bash
# 1. 创建新密码
NEW_PASSWORD=$(openssl rand -base64 32)

# 2. 在数据库中创建新用户或修改密码
mysql -e "ALTER USER 'myapp'@'%' IDENTIFIED BY '$NEW_PASSWORD';"

# 3. 更新密钥管理服务中的值
aws secretsmanager put-secret-value \
  --secret-id prod/myapp/database \
  --secret-string "{\"password\":\"$NEW_PASSWORD\"}"

# 4. 重启应用以加载新密码
# 5. 监控日志确认无连接错误
```

### JWT 密钥轮换

支持多密钥验证实现平滑过渡：

```javascript
// 支持多密钥验证（新旧共存）
function verifyToken(token) {
  const secrets = [process.env.JWT_SECRET_NEW, process.env.JWT_SECRET_OLD];
  for (const secret of secrets) {
    try {
      return jwt.verify(token, secret);
    } catch (e) {
      continue;
    }
  }
  throw new Error('Token 无效');
}

// 签发使用新密钥
function signToken(payload) {
  return jwt.sign(payload, process.env.JWT_SECRET_NEW, { expiresIn: '1h' });
}
```

---

## 输出格式：密钥管理方案

```
## 密钥管理方案

### 1. 当前状态评估

#### 密钥清单

| 密钥名称 | 类型 | 存储方式 | 权限范围 | 轮换状态 | 风险评估 |
|---------|------|---------|---------|---------|---------|

#### 问题清单

| 编号 | 问题描述 | 风险等级 | 修复建议 |
|------|---------|---------|---------|

### 2. 管理方案

#### 环境配置

| 环境 | 密钥存储方式 | 访问控制 |
|------|-------------|---------|
| 开发 | .env 文件 | 本地文件权限 |
| 测试 | CI/CD 密钥变量 | 团队成员 |
| 生产 | [密钥管理服务] | 最小权限角色 |

#### .gitignore 配置

[列出需要添加的条目]

#### 环境变量清单

| 变量名 | 用途 | 是否必需 | 示例值（脱敏） |
|--------|------|---------|---------------|

### 3. 轮换计划

| 密钥 | 当前轮换状态 | 建议轮换周期 | 下次轮换日期 |
|------|-------------|-------------|-------------|

### 4. 泄露应急响应

1. 立即轮换泄露的密钥
2. 排查泄露范围内的访问日志
3. 评估影响范围
4. 通知相关方
5. 清理 Git 历史中的密钥
6. 复盘并改进流程
```
