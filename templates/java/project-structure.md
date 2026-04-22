# 推荐目录结构（Spring Boot）

```
src/main/java/com/{company}/{project}/
├── config/                       # 配置类
│   ├── SecurityConfig.java       # 安全配置
│   ├── WebConfig.java            # Web 配置（CORS、拦截器等）
│   ├── RedisConfig.java          # Redis 配置
│   └── SwaggerConfig.java        # API 文档配置
├── controller/                   # REST 控制器
│   ├── UserController.java
│   └── OrderController.java
├── service/                      # 业务逻辑
│   ├── UserService.java          # 接口
│   ├── OrderService.java         # 接口
│   └── impl/                     # 实现类
│       ├── UserServiceImpl.java
│       └── OrderServiceImpl.java
├── repository/                   # 数据访问
│   ├── UserRepository.java
│   └── OrderRepository.java
├── model/
│   ├── entity/                   # 数据库实体
│   │   ├── User.java
│   │   └── Order.java
│   ├── dto/                      # 数据传输对象
│   │   ├── UserCreateDTO.java
│   │   ├── UserUpdateDTO.java
│   │   └── OrderCreateDTO.java
│   └── vo/                       # 视图对象
│       ├── UserVO.java
│       └── OrderVO.java
├── common/                       # 共享代码
│   ├── exception/                # 异常定义
│   │   ├── BusinessException.java
│   │   ├── ErrorCode.java
│   │   └── GlobalExceptionHandler.java
│   ├── util/                     # 工具类
│   │   └── JsonUtils.java
│   └── constant/                 # 常量
│       └── CommonConstants.java
├── converter/                    # 对象转换器（MapStruct）
│   ├── UserConverter.java
│   └── OrderConverter.java
└── Application.java              # 启动类
```

## 资源文件

```
src/main/resources/
├── application.yml               # 主配置
├── application-dev.yml           # 开发环境
├── application-test.yml          # 测试环境
├── application-prod.yml          # 生产环境
├── db/migration/                 # Flyway 迁移脚本
│   ├── V001__create_users_table.sql
│   └── V002__create_orders_table.sql
└── mapper/                       # MyBatis XML（如使用 MyBatis）
    ├── UserMapper.xml
    └── OrderMapper.xml
```

## 测试目录

```
src/test/java/com/{company}/{project}/
├── controller/
│   └── UserControllerTest.java
├── service/
│   └── UserServiceTest.java
├── repository/
│   └── UserRepositoryTest.java
└── ApplicationTest.java          # 集成测试基类
```
