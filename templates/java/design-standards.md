# 设计规范

## 1. SOLID 原则（Spring 场景实践）

### 1.1 单一职责原则（SRP）

- 每个 Service 只负责一个业务领域
- Controller 只负责请求/响应转换，不含业务逻辑
- 一个类只有一个引起变化的原因

```java
// 正确：职责分离
UserController    → 请求参数校验、响应封装
UserService       → 用户业务逻辑
UserRepository    → 用户数据访问

// 错误：Controller 包含业务逻辑
UserController.getUser() {
    // 不应该在这里写业务逻辑
}
```

### 1.2 开闭原则（OCP）

- 通过接口和 Spring IoC 实现扩展，而非修改已有代码
- 使用策略模式处理多分支业务逻辑
- 使用 `@Conditional` 或 Spring Profile 切换实现

```java
public interface PaymentStrategy {
    PaymentResult pay(PaymentRequest request);
}

@Service
@ConditionalOnProperty(name = "payment.provider", havingValue = "alipay")
public class AlipayStrategy implements PaymentStrategy { /* ... */ }

@Service
@ConditionalOnProperty(name = "payment.provider", havingValue = "wechat")
public class WechatPayStrategy implements PaymentStrategy { /* ... */ }
```

### 1.3 里氏替换原则（LSP）

- 子类可以替换父类而不影响程序正确性
- 不在子类中抛出父类没有的受检异常
- 不在子类中改变父类方法的前置/后置条件

### 1.4 接口隔离原则（ISP）

- 接口细粒度，按客户端需要拆分
- 不强迫实现类实现不需要的方法

```java
// 正确：细粒度接口
public interface Readable<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
}

public interface Writable<T> {
    T save(T entity);
    void deleteById(Long id);
}

// 错误：胖接口
public interface CrudEverything<T, ID> {
    // 20 个方法...
}
```

### 1.5 依赖倒置原则（DIP）

- 高层模块不依赖低层模块，都依赖抽象
- 使用 Spring IoC 管理依赖注入
- 通过构造器注入（推荐），而非字段注入

```java
@Service
@RequiredArgsConstructor  // Lombok 生成构造器
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;
    // ...
}
```

## 2. DRY 原则

- 重复代码超过两次，提取为公共方法
- 公共逻辑放入 `common` 包或工具类
- 使用 Spring AOP 处理横切关注点（日志、权限、事务）

## 3. KISS 原则

- 用最简单的方式解决问题
- 避免过度设计：不需要的模式就不用
- 代码让其他开发者能快速理解

## 4. 分层架构

```
Controller → Service → Repository/DAO
```

### 4.1 各层职责

| 层 | 职责 | 不做的事 |
|------|------|----------|
| Controller | 参数校验、调用 Service、响应封装 | 不包含业务逻辑 |
| Service | 业务逻辑、事务管理 | 不直接操作 HttpServletRequest |
| Repository | 数据访问 | 不包含业务逻辑 |

### 4.2 调用规则

- Controller 可调用 Service
- Service 可调用 Repository 和其他 Service
- Repository 不调用 Service
- 禁止跨层调用（Controller 直接操作 Repository）

## 5. Spring IoC 依赖管理

- 使用构造器注入（推荐），避免字段注入 `@Autowired`
- Lombok `@RequiredArgsConstructor` 简化构造器注入
- Bean 生命周期管理交给 Spring 容器
- 配置类使用 `@Configuration` + `@Bean`

```java
@Configuration
@RequiredArgsConstructor
public class AppConfig {
    private final Environment env;

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplateBuilder()
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(10))
            .build();
    }
}
```

## 6. DTO / VO / Entity 分离

| 类型 | 用途 | 流转方向 |
|------|------|----------|
| Entity | 数据库映射 | Repository ↔ 数据库 |
| DTO | 层间数据传输 | Controller ↔ Service |
| VO | 视图展示 | Controller → 客户端 |

### 6.1 转换规则

- 使用 MapStruct 或手动映射，不使用 BeanUtils.copyProperties（类型不安全）
- Entity 不暴露给 Controller
- VO 不传递给 Service

```java
// Controller
@PostMapping("/users")
public UserVO createUser(@RequestBody @Valid UserCreateDTO dto) {
    UserDTO userDto = userService.createUser(dto);
    return UserConverter.toVO(userDto);
}
```

## 7. 不做过早优化

- 先保证正确性和可读性
- 出现性能问题时，先度量再优化
- 常见优化手段（按需）：
  - 数据库索引优化
  - 缓存（Redis）
  - 异步处理（`@Async` / 消息队列）
  - 批量操作
  - 连接池调优
