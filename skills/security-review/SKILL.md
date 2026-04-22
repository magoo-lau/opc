---
name: security-review
description: 安全代码审查，检查 OWASP Top 10 安全漏洞
---

# 安全代码审查

基于 OWASP Top 10 的代码安全审查，逐项检查常见安全漏洞。

## OWASP Top 10 检查清单

### A01:2021 - 失效的访问控制

**描述：** 用户越权访问超出其权限范围的资源或执行未授权操作。

**检测方法：**
- 检查路由和 API 端点是否有权限校验中间件
- 检查是否存在直接对象引用（IDOR），未验证资源归属
- 检查管理功能是否有独立的管理员权限校验
- 检查 CORS 配置是否过于宽松

**修复建议：**
- 所有端点默认拒绝访问，显式授权
- 使用基于角色的访问控制（RBAC）
- 验证用户对请求资源的所有权

**代码示例：**

```javascript
// 错误：未校验资源归属
app.get('/api/orders/:id', (req, res) => {
  const order = db.findOrder(req.params.id);
  res.json(order);
});

// 正确：校验当前用户是否为订单所有者
app.get('/api/orders/:id', authenticate, (req, res) => {
  const order = db.findOrder(req.params.id);
  if (order.userId !== req.user.id) {
    return res.status(403).json({ error: '无权访问' });
  }
  res.json(order);
});
```

---

### A02:2021 - 加密机制失败

**描述：** 敏感数据未加密或使用了弱加密算法，导致数据泄露。

**检测方法：**
- 搜索硬编码的密钥、密码、连接字符串
- 检查是否使用明文传输敏感数据（HTTP 而非 HTTPS）
- 检查密码是否使用安全哈希算法（bcrypt/argon2，而非 MD5/SHA1）
- 检查数据库中敏感字段是否加密存储

**修复建议：**
- 使用 TLS 传输加密
- 密码使用 bcrypt/argon2 哈希存储
- 敏感数据（如手机号、身份证）加密存储
- 密钥通过环境变量或密钥管理服务注入

**代码示例：**

```javascript
// 错误：使用 MD5 哈希密码
const crypto = require('crypto');
const hash = crypto.createHash('md5').update(password).digest('hex');

// 正确：使用 bcrypt
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash(password, 12);
const match = await bcrypt.compare(inputPassword, hash);
```

---

### A03:2021 - 注入

**描述：** 未经过滤的用户输入被拼接到 SQL、命令或模板中执行。

**检测方法：**
- 搜索字符串拼接的 SQL 查询
- 搜索直接执行系统命令的代码（`exec`、`spawn`、`os.system`）
- 检查用户输入是否经过验证和转义
- 检查模板引擎是否使用了自动转义

**修复建议：**
- SQL 使用参数化查询
- 系统命令使用参数数组而非字符串拼接
- 对用户输入进行白名单验证

**代码示例：**

```javascript
// 错误：SQL 拼接
const query = `SELECT * FROM users WHERE name = '${req.body.name}'`;

// 正确：参数化查询
const query = 'SELECT * FROM users WHERE name = ?';
db.query(query, [req.body.name]);
```

```javascript
// 错误：命令拼接
const { exec } = require('child_process');
exec(`ping ${req.body.host}`);

// 正确：参数数组
const { execFile } = require('child_process');
execFile('ping', ['-c', '1', req.body.host]);
```

---

### A04:2021 - 不安全的设计

**描述：** 系统架构层面存在安全缺陷，如缺乏安全控制、信任边界不清晰。

**检测方法：**
- 检查业务流程是否有防滥用机制（速率限制、验证码）
- 检查敏感操作是否有二次确认
- 检查是否有安全威胁建模

**修复建议：**
- 建立安全开发生命周期
- 进行威胁建模
- 实施速率限制和防暴力破解机制

---

### A05:2021 - 安全配置错误

**描述：** 默认配置、不完整的配置、开放的云存储、冗余功能导致的安全问题。

**检测方法：**
- 检查是否开启了调试模式或详细错误信息
- 检查 HTTP 响应头安全配置（CSP、X-Frame-Options 等）
- 检查是否有不必要的功能或服务在运行
- 检查目录列表是否开放

**修复建议：**
- 禁用调试模式和详细错误信息
- 设置安全响应头
- 移除不使用的功能和服务
- 使用安全基线配置

**代码示例：**

```javascript
// 正确：设置安全响应头
const helmet = require('helmet');
app.use(helmet());

// 生产环境不暴露错误详情
app.use((err, req, res, next) => {
  if (process.env.NODE_ENV === 'production') {
    res.status(500).json({ error: '服务器错误' });
  } else {
    res.status(500).json({ error: err.message, stack: err.stack });
  }
});
```

---

### A06:2021 - 易受攻击和过时的组件

**描述：** 使用了含已知安全漏洞的第三方库或框架。

**检测方法：**
- 运行 `npm audit` / `pip audit` / `go vulncheck` 检查已知漏洞
- 检查依赖版本是否过时
- 检查是否使用了不再维护的库

**修复建议：**
- 定期更新依赖
- 移除不使用的依赖
- 订阅安全公告

---

### A07:2021 - 身份识别和认证失败

**描述：** 认证机制存在缺陷，允许攻击者冒充其他用户。

**检测方法：**
- 检查密码策略（长度、复杂度）
- 检查是否有暴力破解防护（登录限制、账户锁定）
- 检查 Session 管理是否安全（HttpOnly、Secure、SameSite）
- 检查 JWT 实现是否安全（算法、密钥管理、过期时间）

**修复建议：**
- 实施强密码策略
- 添加登录失败限制和账户锁定
- 使用安全的 Session 配置
- 多因素认证（MFA）

**代码示例：**

```javascript
// 正确：安全的 Session 配置
app.use(session({
  cookie: {
    httpOnly: true,
    secure: true,      // 仅 HTTPS
    sameSite: 'strict',
    maxAge: 3600000,   // 1 小时
  },
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
}));

// 正确：登录失败限制
const rateLimit = require('express-rate-limit');
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分钟
  max: 5,                     // 最多 5 次尝试
  message: '登录尝试过多，请稍后再试',
});
app.post('/login', loginLimiter, loginHandler);
```

---

### A08:2021 - 软件和数据完整性失败

**描述：** 代码、CI/CD 管道、更新机制未经验证，可能被篡改。

**检测方法：**
- 检查 CI/CD 管道是否有未经审查的步骤
- 检查是否验证下载的依赖完整性（checksum/signature）
- 检查反序列化是否安全

**修复建议：**
- 验证所有外部资源的完整性
- 使用数字签名验证软件更新
- 避免不安全的反序列化

---

### A09:2021 - 安全日志和监控失败

**描述：** 安全事件未被记录或监控，导致攻击难以检测和响应。

**检测方法：**
- 检查是否记录了登录、访问控制失败、输入验证失败等事件
- 检查日志中是否包含敏感信息
- 检查是否有异常告警机制

**修复建议：**
- 记录所有认证和授权事件
- 确保日志不包含敏感数据
- 设置异常行为告警

**代码示例：**

```javascript
// 正确：安全日志记录（脱敏处理）
const loginLog = {
  event: 'LOGIN_FAILURE',
  userId: user.id,
  ip: req.ip,
  timestamp: new Date().toISOString(),
  // 不记录密码
};
logger.warn(loginLog);

// 错误：日志中包含敏感信息
logger.info(`Login attempt: password=${req.body.password}`);
```

---

### A10:2021 - 服务端请求伪造（SSRF）

**描述：** 应用程序未验证用户提供的 URL，导致可以向内部服务发起请求。

**检测方法：**
- 检查是否有接受 URL 输入并发起请求的功能
- 检查是否限制了可请求的目标地址
- 检查是否过滤了内网 IP 地址

**修复建议：**
- 白名单限制可请求的域名/IP
- 禁止请求内网地址（127.0.0.1、10.x.x.x、172.16-31.x.x、192.168.x.x）
- 使用独立的网络区域发起外部请求

**代码示例：**

```javascript
// 错误：未限制请求目标
const url = req.body.url;
const response = await fetch(url);

// 正确：白名单验证
const ALLOWED_DOMAINS = ['api.example.com', 'cdn.example.com'];
const parsed = new URL(req.body.url);
if (!ALLOWED_DOMAINS.includes(parsed.hostname)) {
  return res.status(400).json({ error: '不允许的域名' });
}
const response = await fetch(req.body.url);
```

---

## 输出格式：安全审查报告

按以下格式输出审查结果：

```
## 安全审查报告

### 摘要
- 审查范围：[文件/模块]
- 发现问题数：[Critical] Critical / [High] High / [Medium] Medium / [Low] Low

### 问题列表

#### [Critical] 问题标题
- **分类：** OWASP A0X:2021 - XXX
- **位置：** 文件路径:行号
- **描述：** 问题描述
- **影响：** 可能的安全影响
- **修复建议：** 具体修复方案
- **代码示例：** 修复后的代码

#### [High] ...

#### [Medium] ...

#### [Low] ...
```

严重程度定义：
- **Critical：** 可被直接利用，导致数据泄露或系统被控
- **High：** 可被利用，需要特定条件，但影响严重
- **Medium：** 存在风险，利用难度较高或影响有限
- **Low：** 最佳实践建议，短期内难以被利用
