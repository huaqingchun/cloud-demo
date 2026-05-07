# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run Commands

```bash
# Build all modules (from root)
mvn clean package

# Build a single module
mvn -pl order-service clean package

# Run a specific module (Spring Boot)
mvn -pl user-service spring-boot:run
```

No tests exist in this project (`src/test` is empty across all modules).

## Architecture

This is a Spring Cloud microservices teaching demo — **Maven multi-module**, **Spring Boot 2.3.9**, **Spring Cloud Hoxton.SR10**, **Java 8**.

### Module Map

| Module | Port | Role |
|--------|------|------|
| `eureka-server` | 10086 | Eureka registry (legacy — Nacos replaced it, but server still exists) |
| `gateway` | 10010 | Spring Cloud Gateway — entry point, routes to services, global auth filter |
| `user-service` | 8081 | User CRUD, Nacos discovery + Nacos config, MySQL/MyBatis |
| `order-service` | 8088 | Order CRUD, Nacos discovery, calls user-service via Feign, MySQL/MyBatis |
| `feign-api` | — | Shared JAR: Feign client interfaces, shared POJOs, Feign config |

### Request Flow

```
Client → Gateway (:10010) → order-service (:8088) → Feign → user-service (:8081)
                                   ↓                          ↓
                              cloud_order DB              cloud_user DB
```

### Key Inter-Module Dependency

`order-service` depends on `feign-api`. The `feign-api` module defines `UserClient` (a `@FeignClient("userservice")` interface) and a shared `User` POJO. `OrderService` injects `UserClient` to fetch user data and assemble a composite `Order` response.

### Service Registry & Config

- **Discovery**: Nacos at `nacos:8848` (Docker hostname), with Alibaba Cloud Nacos Discovery. Eureka was the original registry — its config is commented out code-wide but kept for reference.
- **Config**: `user-service` uses Nacos Config (`bootstrap.yml` with `spring.cloud.nacos.config`) for externalized configuration with `dev` profile. Other services only use Nacos for discovery.
- **Load balancing**: Ribbon with `NacosRule` on the order-service side, configured to eager-load the `userservice` client.

### Gateway Details

Spring Cloud Gateway routes:
- `/user/**` → `lb://userservice`
- `/order/**` → `lb://orderservice`

A `default-filters` entry adds `Truth: Itcast is freaking awesome!` request header to all routed requests. A global `AuthorizeFilter` blocks requests unless the query parameter `authorization=admin` is present (returns 401 otherwise).

### Evolution Trail (Commented-Out Code)

This project demonstrates the migration path taught in the course:
1. **Eureka → Nacos**: Eureka client deps and config are commented out in user-service and order-service. Nacos is the active registry.
2. **RestTemplate → Feign**: `OrderService` has a commented-out `RestTemplate`-based `queryOrderById` method. The active implementation uses `UserClient` (Feign).
3. **@Value → @ConfigurationProperties**: `UserController` has a commented-out `@Value` injection; the active code uses `PatternProperties` bound to the `pattern` config prefix.
