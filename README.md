# cloud-demo

Spring Cloud 微服务教学演示项目，基于 **Spring Boot 2.3.9** + **Spring Cloud Hoxton.SR10** + **Java 8**。

## 技术栈

| 组件 | 技术选型 |
|------|---------|
| 服务注册 & 发现 | Alibaba Nacos |
| 配置管理 | Nacos Config（user-service） |
| 网关 | Spring Cloud Gateway |
| 远程调用 | OpenFeign |
| 负载均衡 | Ribbon + NacosRule |
| 持久层 | MyBatis + MySQL |
| 构建工具 | Maven 多模块 |

## 模块结构

```
cloud-demo
├── eureka-server    # Eureka 注册中心（遗留，已被 Nacos 替代）
├── gateway          # Spring Cloud Gateway 网关（:10010）
├── user-service     # 用户服务（:8081）— CRUD、Nacos 发现与配置
├── order-service    # 订单服务（:8088）— CRUD、Feign 调用 user-service
└── feign-api        # 共享 JAR — Feign 接口、POJO、Feign 配置
```

## 请求链路

```
Client → Gateway (:10010) → order-service (:8088) → Feign → user-service (:8081)
                                   ↓                          ↓
                              cloud_order DB              cloud_user DB
```

## 前置条件

- JDK 8+
- Maven 3.x
- Nacos Server（Docker 容器名 `nacos`，端口 8848）
- MySQL（数据库 `cloud_user` 和 `cloud_order`）

## 快速开始

```bash
# 1. 编译全部模块
mvn clean package

# 2. 依次启动（建议按顺序）
mvn -pl user-service spring-boot:run
mvn -pl order-service spring-boot:run
mvn -pl gateway spring-boot:run
```

## 网关路由

| 路径 | 目标服务 |
|------|---------|
| `/user/**` | userservice |
| `/order/**` | orderservice |

全局过滤器 `AuthorizeFilter` 要求请求携带 `authorization=admin` 参数，否则返回 401。

## 演进路线

代码中保留了从传统方案到 Spring Cloud 方案的演进痕迹：

1. **Eureka → Nacos** — Eureka 客户端依赖与配置已注释，当前使用 Nacos 注册发现
2. **RestTemplate → Feign** — OrderService 中保留了 RestTemplate 调用的注释版本
3. **@Value → @ConfigurationProperties** — UserController 中使用 `PatternProperties` 替代了 `@Value` 注入
