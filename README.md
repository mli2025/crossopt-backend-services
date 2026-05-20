# crossopt-backend-services

> CrossOpt Java 业务微服务（Spring Boot 3 + Spring Cloud 2023）
> 对标 PDF 章节：2.1 #3、4.1 #3、4.2.1 #2、第五章
> 上游文档：[CrossOpt/docs/09-微服务详细设计.md](https://github.com/mli2025/CrossOpt/blob/main/docs/09-%E5%BE%AE%E6%9C%8D%E5%8A%A1%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1.md)

---

## 一、本仓库定位

Java Spring Cloud 微服务集，含 9 个业务微服务 + API 网关 + 共享 starters。

| 子模块 | 端口 | 职责 |
|---|---|---|
| gateway | 8080 | Spring Cloud Gateway + Sentinel |
| service-auth | 9001 | 用户、KYC、RBAC、风险测评 |
| service-trade | 9002 | 委托对外、订单状态、推送 |
| service-margin | 9003 | 配资授信、保证金、计息 |
| service-risk | 9004 | 风控、强平 |
| service-account | 9005 | 资金、虚拟隔离、入出金 |
| service-clearing | 9006 | 日终清算、行权、账单 |
| service-admin | 9007 | 后台、参数配置、报表 |
| service-notify | 9008 | 短信、邮件、推送 |
| service-audit | 9009 | 操作日志、审计 |
| service-market | 9010 | 行情查询 + WebSocket 推送 |

---

## 二、目录结构

```
crossopt-backend-services/
├── pom.xml                        # 父 POM（锁定 Spring Boot 3.2 / Spring Cloud 2023.0）
├── starters/
│   ├── crossopt-common/           # 公共工具：响应封装、异常、分页、ID 生成
│   ├── crossopt-security/         # 安全：JWT、签名、加密、脱敏
│   ├── crossopt-mq/               # MQ 封装
│   ├── crossopt-audit/            # 审计埋点 AOP
│   └── crossopt-tracing/          # SkyWalking + 日志 MDC
├── gateway/
├── service-auth/
├── service-trade/
├── service-margin/
├── service-risk/
├── service-account/
├── service-clearing/
├── service-admin/
├── service-notify/
├── service-audit/
├── service-market/
├── deployments/
│   ├── docker/Dockerfile          # 通用 Dockerfile（多 stage）
│   ├── helm/                      # 每个服务一个 Chart
│   └── db/                        # 数据库初始化脚本 + Flyway 迁移
├── docs/
│   └── 对标说明.md
├── .github/workflows/
└── README.md
```

---

## 三、技术栈

锁定版本详见上游 [04-技术栈锁定清单](https://github.com/mli2025/CrossOpt/blob/main/docs/04-%E6%8A%80%E6%9C%AF%E6%A0%88%E9%94%81%E5%AE%9A%E6%B8%85%E5%8D%95.md)。

- JDK 17 LTS
- Spring Boot 3.2.x
- Spring Cloud 2023.0.x
- Spring Cloud Alibaba 2023.0.1.x（Nacos、Sentinel）
- Spring Cloud Gateway 4.1.x
- MyBatis-Plus 3.5.x
- ShardingSphere 5.5.x（替代 MyCat，详见 ADR-001 附录）
- Redisson 3.27.x
- RocketMQ Spring Starter 2.3.x
- Maven 3.9+

---

## 四、构建与运行

```
# 构建全部
mvn -T 1C clean package -DskipTests

# 单个服务
mvn -pl service-trade -am clean package

# 运行（开发）
java -jar service-trade/target/service-trade.jar --spring.profiles.active=dev
```

Docker：

```
docker build -f deployments/docker/Dockerfile --build-arg SERVICE=service-trade -t crossopt-service-trade:dev .
```

---

## 五、Profile

- `dev`：本机 Docker Compose
- `sit`：SIT 集群
- `uat`：UAT 集群
- `prod`：生产

配置由 Nacos 统一管理；profile 决定从哪个 namespace 拉取。

---

## 六、依赖 contracts

```xml
<dependency>
  <groupId>com.crossopt</groupId>
  <artifactId>contracts</artifactId>
  <version>${crossopt.contracts.version}</version>
</dependency>
```

版本号在父 POM 中统一管理，升级 contracts 时只改父 POM。

---

## 七、CI / CD

- `.github/workflows/ci.yml`：lint + 单元测试 + 构建
- `.github/workflows/release.yml`：tag 后镜像推 Harbor
- `.github/workflows/security.yml`：Trivy + dependency-check

---

## 八、上游文档

- [09-微服务详细设计](https://github.com/mli2025/CrossOpt/blob/main/docs/09-%E5%BE%AE%E6%9C%8D%E5%8A%A1%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1.md)
- [07-数据库设计](https://github.com/mli2025/CrossOpt/blob/main/docs/07-%E6%95%B0%E6%8D%AE%E5%BA%93%E8%AE%BE%E8%AE%A1.md)
- [08-API与协议规范](https://github.com/mli2025/CrossOpt/blob/main/docs/08-API%E4%B8%8E%E5%8D%8F%E8%AE%AE%E8%A7%84%E8%8C%83.md)
- [10-核心子系统技术方案](https://github.com/mli2025/CrossOpt/blob/main/docs/10-%E6%A0%B8%E5%BF%83%E5%AD%90%E7%B3%BB%E7%BB%9F%E6%8A%80%E6%9C%AF%E6%96%B9%E6%A1%88.md)
- [11-安全与合规方案](https://github.com/mli2025/CrossOpt/blob/main/docs/11-%E5%AE%89%E5%85%A8%E4%B8%8E%E5%90%88%E8%A7%84%E6%96%B9%E6%A1%88.md)
