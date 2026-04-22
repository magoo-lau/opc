# Java 编码规范

> 遵循阿里巴巴 Java 开发手册 + Google Java Style Guide

## 1. 命名规范

| 类型 | 风格 | 示例 |
|------|------|------|
| 类名 | PascalCase | `UserService`, `OrderController` |
| 方法名 | camelCase | `findByEmail()`, `calculateTotal()` |
| 变量名 | camelCase | `userName`, `orderList` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE` |
| 包名 | 全小写 | `com.example.project.service` |
| 枚举类 | PascalCase，枚举值 UPPER_SNAKE | `OrderStatus.COMPLETED` |
| 抽象类 | 以 Abstract 开头 | `AbstractBaseService` |
| 接口 | 不加 I 前缀 | `UserRepository` |
| 测试类 | 被测类名 + Test | `UserServiceTest` |

## 2. Optional 与空值处理

- 方法返回值可能为 null 时，返回 `Optional<T>`
- 不在字段或方法参数中使用 Optional
- 使用 Optional 的链式 API 避免多层嵌套判空

```java
public Optional<User> findById(Long id) {
    return userRepository.findById(id);
}

// 调用方
User user = userService.findById(id)
    .orElseThrow(() -> new BusinessException("用户不存在"));
```

## 3. 组合优于继承

- 优先使用组合和委托，而非继承
- 继承仅用于真正的 "is-a" 关系
- 使用接口定义行为契约，默认方法提供共享实现

## 4. 异常处理

### 4.1 基本原则

- 不忽略异常（禁止空 catch 块）
- 不用异常控制业务流程
- 异常链保留原始 cause

```java
// 正确：保留 cause
catch (SQLException e) {
    throw new DataAccessException("查询用户失败", e);
}

// 错误：丢失 cause
catch (SQLException e) {
    throw new DataAccessException("查询用户失败");
}
```

### 4.2 自定义业务异常

```java
public class BusinessException extends RuntimeException {
    private final String errorCode;

    public BusinessException(String message) {
        super(message);
        this.errorCode = "BUSINESS_ERROR";
    }

    public BusinessException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public BusinessException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }
}
```

## 5. 日志规范

- 使用 SLF4J + Logback
- 结构化日志输出（JSON 格式用于生产环境）
- 日志级别：ERROR > WARN > INFO > DEBUG > TRACE

```java
private static final Logger log = LoggerFactory.getLogger(UserService.class);

// 使用参数化日志，不拼接字符串
log.info("用户登录成功, userId={}, ip={}", userId, ipAddress);
log.error("创建订单失败, orderId={}", orderId, exception);

// 结构化日志（生产环境）
log.info("用户登录成功")
    .addKeyValue("userId", userId)
    .addKeyValue("ip", ipAddress)
    .log();
```

### 5.1 日志脱敏

- 不记录密码、token、身份证号等敏感信息
- 手机号脱敏：`138****1234`
- 必要时使用日志脱敏工具或过滤器

## 6. 资源管理

- 使用 try-with-resources 管理所有实现了 AutoCloseable 的资源

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    // 处理结果
}
```

## 7. 方法规范

- 单个方法不超过 30 行（不含空行和注释）
- 超过 30 行应拆分为多个私有方法
- 方法参数不超过 5 个，超过时使用对象封装

## 8. Lombok 使用

- 使用 `@Getter` / `@Setter` 替代手写 getter/setter
- 使用 `@Builder` 实现建造者模式
- 使用 `@NoArgsConstructor` / `@AllArgsConstructor` 按需
- Entity 类可使用 `@EqualsAndHashCode(onlyExplicitlyIncluded = true)`
- 不在 Entity 上使用 `@Data`（可能触发懒加载和循环引用问题）

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserDTO {
    private Long id;
    private String name;
    private String email;
}
```

## 9. 集合与泛型

- 集合必须使用泛型，禁止原始类型
- 集合为空时返回 `Collections.emptyList()`，不返回 null
- 使用 Stream API 处理集合转换和过滤

```java
// 正确
List<String> names = userList.stream()
    .map(User::getName)
    .collect(Collectors.toList());

// 空集合
public List<User> findActiveUsers() {
    return userRepository.findByActive(true)
        .orElse(Collections.emptyList());
}
```

## 10. 其他规范

- 使用 `@Override` 注解标记重写方法
- 常量类使用 `final` 修饰，构造器私有
- 工具类构造器私有，方法 static
- 日期时间使用 `java.time` 包（LocalDate / LocalDateTime / ZonedDateTime）
- 字符串拼接使用 `StringBuilder` 或 String 模板（Java 21+）
- 比较对象使用 `Objects.equals()`，避免 NPE
