# 测试策略文档：{项目名}

> 版本：1.0
> 作者：
> 日期：

## 1. 测试目标

<!-- 明确测试要达到的目标 -->
- 确保核心业务逻辑正确
- 防止回归
- 建立持续交付的信心

## 2. 测试分层

### 2.1 测试金字塔

```
        /  E2E 测试  \          少量，验证核心流程
       /  集成测试    \         适量，验证模块交互
      /   单元测试      \       大量，验证业务逻辑
```

### 2.2 各层定义

| 层级 | 范围 | 占比目标 | 运行频率 | 工具 |
|------|------|----------|----------|------|
| 单元测试 | Service 方法 / 工具类 | 70% | 每次 commit | JUnit 5 + Mockito |
| 集成测试 | Service + Repository 联动 | 20% | 每次 commit | Spring Boot Test + Testcontainers |
| E2E 测试 | 完整 API 调用链路 | 10% | 合并到 main 时 | MockMvc / RestAssured |

## 3. 单元测试

### 3.1 范围

- Service 层业务逻辑（重点）
- 工具类方法
- 数据校验逻辑
- 错误处理分支

### 3.2 不测试

- 第三方库的功能
- Spring 框架本身的路由机制
- 简单的 getter/setter（Lombok 生成）

### 3.3 Mock 策略

- Repository 层使用 `@MockBean` 或 Mockito mock，隔离数据库
- 外部服务使用 mock
- 不 mock 被测类本身

### 3.4 示例

```java
// src/test/java/com/example/project/service/UserServiceTest.java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserServiceImpl userService;

    @Test
    @DisplayName("根据ID查询用户 - 用户存在时返回用户信息")
    void findById_userExists_returnsUser() {
        // given
        User user = User.builder()
            .id(1L)
            .name("张三")
            .email("test@test.com")
            .build();
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        // when
        UserDTO result = userService.findById(1L);

        // then
        assertThat(result.getName()).isEqualTo("张三");
        assertThat(result.getEmail()).isEqualTo("test@test.com");
        verify(userRepository).findById(1L);
    }

    @Test
    @DisplayName("根据ID查询用户 - 用户不存在时抛出异常")
    void findById_userNotExists_throwsException() {
        // given
        when(userRepository.findById(999L)).thenReturn(Optional.empty());

        // when & then
        assertThatThrownBy(() -> userService.findById(999L))
            .isInstanceOf(BusinessException.class)
            .hasMessage("用户不存在");
    }
}
```

### 3.5 命名约定

```
src/test/java/com/{package}/
├── service/
│   ├── UserServiceTest.java
│   └── OrderServiceTest.java
├── controller/
│   ├── UserControllerTest.java
│   └── OrderControllerTest.java
└── repository/
    ├── UserRepositoryTest.java
    └── OrderRepositoryTest.java
```

## 4. 集成测试

### 4.1 范围

- Service + Repository 联动
- 数据库读写正确性
- 事务处理
- Spring 组件集成

### 4.2 测试数据库

- 使用 Testcontainers 启动独立的数据库容器
- 每个测试类共享容器，每个测试方法后回滚事务

```java
// src/test/java/com/example/project/integration/AbstractIntegrationTest.java
@SpringBootTest
@Transactional
@ActiveProfiles("test")
abstract class AbstractIntegrationTest {

    // 使用 Testcontainers
    // @Container
    // static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0");
}
```

## 5. E2E 测试

### 5.1 范围

- 核心业务流程（用户注册 -> 登录 -> 操作 -> 登出）
- API 完整调用链路

### 5.2 示例

```java
// 使用 MockMvc
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class UserFlowTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @DisplayName("用户注册登录完整流程")
    void registerLoginFlow() throws Exception {
        // 注册
        mockMvc.perform(post("/api/auth/register")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(
                    Map.of("email", "test@test.com",
                           "password", "password123",
                           "name", "张三"))))
            .andExpect(status().isCreated());

        // 登录
        String loginResponse = mockMvc.perform(post("/api/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(
                    Map.of("username", "test@test.com",
                           "password", "password123"))))
            .andExpect(status().isOk())
            .andReturn().getResponse().getContentAsString();

        String token = JsonPath.parse(loginResponse).read("$.data.accessToken");

        // 获取用户信息
        mockMvc.perform(get("/api/users/me")
                .header("Authorization", "Bearer " + token))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.email").value("test@test.com"));
    }
}
```

## 6. 覆盖率要求

| 层级 | 行覆盖率目标 | 分支覆盖率目标 |
|------|-------------|---------------|
| Service 层 | >= 80% | >= 70% |
| Controller 层 | >= 70% | >= 60% |
| Repository 层 | >= 60% | >= 50% |
| 整体 | >= 70% | >= 60% |

### 覆盖率配置

```xml
<!-- pom.xml - JaCoCo 插件配置 -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.11</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## 7. CI 中的测试

- **每次 commit：** 运行单元测试 + 集成测试
- **合并到 main：** 运行全量测试 + E2E 测试
- **覆盖率不达标时构建失败**

## 8. 测试执行命令

```bash
# 单元测试
./mvnw test

# 集成测试（通过 profile 分离）
./mvnw test -P integration

# 全量测试
./mvnw verify

# 跳过测试
./mvnw package -DskipTests

# 覆盖率报告
./mvnw jacoco:report
# 报告位置：target/site/jacoco/index.html
```
