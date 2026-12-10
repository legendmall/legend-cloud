# Nacos 配置说明

本文说明 legend-cloud 如何使用 Nacos、需要准备哪些命名空间与配置、以及启动前必须修改的环境变量。内容依据仓库中的各服务 `bootstrap.yml`、`db/legend_cloud_nacos.sql`、`common/legendshop-common-core/.../NacosHostUtil.java` 和根 `README.md` 整理；具体类名与配置键以实际代码为准。

## 1. Nacos 承担的两个角色

本系统用同一个 Nacos 同时做两件事：

- **服务注册与发现**（`spring.cloud.nacos.discovery`）：各微服务启动后注册到 Nacos，服务间通过服务名互相调用。
- **配置中心**（`spring.cloud.nacos.config`）：共享配置与各服务专属配置都放在 Nacos，本地 `bootstrap.yml` 只保留连接信息和少量本地覆盖。

根 `README.md` 声明的版本口径：Nacos **2.2.1**、Spring Cloud Alibaba **2022.0.0.0**、Spring Boot **3.1.5**、Spring Cloud **2022.0.4**。版本以根 `pom.xml` 与主 README 为准（注意 Seata 版本两处口径不一致，见第 8 节）。

## 2. 命名空间（namespace）

按现有配置，至少要准备两个命名空间：

| 命名空间 | 用途 | 证据 |
| --- | --- | --- |
| `legend-cloud` | 业务共享配置、各服务专属配置，以及业务服务的注册发现 | 各 `bootstrap.yml` 中 `discovery.namespace` / `config.namespace` 默认 `${NACOS_NAMESPACE:legend-cloud}`；SQL 种子中 `application-dev.yml` 等业务配置在此命名空间 |
| `seata` | Seata 的配置与注册中心 | `application-dev.yml` 的 `seata.config.nacos.namespace` 与 `seata.registry.nacos.namespace` 均为 `seata`；SQL 种子含 `SEATA_GROUP` 组的大量 `transport.*` / `service.*` / `client.*` / `store.*` 配置项 |

> SQL 文件 `db/legend_cloud_nacos.sql` 建的是 Nacos 自身的库 `legend_cloud_nacos`，其中 `config_info.tenant_id` 是 Nacos 配置中心的租户字段，**与业务库的商户隔离（shop_id）无关**，不要与《多租户说明》混为一谈。

## 3. 各服务 bootstrap.yml 的统一模式

除 `legendshop-basic-service` 外，其余 7 个服务的 `bootstrap.yml` 连接配置结构相同。以网关为例（省略 security/swagger 等无关段）：

```yaml
server:
  port: 9999
spring:
  application:
    name: @artifactId@
  cloud:
    nacos:
      discovery:
        server-addr: ${NACOS_HOST:http://localhost}:${NACOS_PORT:8848}
        namespace: ${NACOS_NAMESPACE:legend-cloud}
        username: ${NACOS_USERNAME:nacos}
        password: ${NACOS_PASSWORD:nacos}
      config:
        namespace: ${NACOS_NAMESPACE:legend-cloud}
        username: ${NACOS_USERNAME:nacos}
        password: ${NACOS_PASSWORD:nacos}
        server-addr: ${spring.cloud.nacos.discovery.server-addr}
        file-extension: yml
        shared-configs:
          - data-id: application-${spring.profiles.active}.${spring.cloud.nacos.config.file-extension}
            refresh: true
  config:
    import:
      - optional:nacos:${spring.application.name}.${spring.cloud.nacos.config.file-extension}
  profiles:
    active: @profiles.active@
```

要点：

1. **配置中心地址复用注册中心地址**：`config.server-addr` 直接引用 `${spring.cloud.nacos.discovery.server-addr}`，只需配一次 `NACOS_HOST` / `NACOS_PORT`。
2. **账号密码走环境变量**：默认 `nacos/nacos` 只适合本地；上线前必须改。
3. **`file-extension: yml`**，配置中心里的 data-id 以 `.yml` 结尾。
4. **`@artifactId@` 与 `@profiles.active@` 是 Maven 资源过滤占位符**，构建时替换。因此服务的 `artifactId` 必须等于服务名，`spring.application.name` 才能正确生成——新建服务时尤其注意（参见《二次开发指南》）。

一处例外：`legendshop-basic-service` 的 `spring.application.name` 是硬编码的 `legendshop-basic-service`（不是 `@artifactId@`），且其 `config.import` 为 `optional:nacos:${spring.application.name}-${spring.profiles.active}.${file-extension}`，比其他服务多了 `-${spring.profiles.active}` 后缀。以实际代码为准，改动前先核对该服务的 `bootstrap.yml`。

## 4. 启动前必须修改的环境变量

下面这些变量来自各 `bootstrap.yml` 与共享配置 `application-dev.yml` 中的 `${VAR:默认值}` 表达式。生产环境不要用默认值，按实际部署填写。**密码、密钥类只列变量名，不在此文写值。**

### 4.1 Nacos 连接（来自所有服务的 bootstrap.yml）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `NACOS_HOST` | `http://localhost` | Nacos 地址（含协议） |
| `NACOS_PORT` | `8848` | Nacos 端口 |
| `NACOS_NAMESPACE` | `legend-cloud` | 业务配置与注册命名空间 |
| `NACOS_USERNAME` | `nacos` | 账号，生产必改 |
| `NACOS_PASSWORD` | `nacos` | 密码，生产必改 |

### 4.2 共享配置 application-dev.yml 中的外部化变量（节选）

共享配置里有大量 `${VAR:默认}` 占位，需按部署环境覆盖：

| 变量 | 用途 |
| --- | --- |
| `SENTINEL_HOST` / `SENTINEL_PORT` | Sentinel 控制台地址（默认端口 5020） |
| `DATABASE` | 业务库名（默认 `legend_cloud`） |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` / `REDIS_DATABASE` | Redis 连接（database 默认 9） |
| `VIRTUAL_HOST` | RabbitMQ 虚拟主机（默认 `/legend-cloud`） |
| `SERVICE_DOMAIN_NAME` / `USER_PC_DOMAIN_NAME` / `SHOP_PC_DOMAIN_NAME` / `ADMIN_PC_DOMAIN_NAME` / `USER_MOBILE_DOMAIN_NAME` | 各端对外域名，用于拼接回调/跳转地址 |
| `SEATA_ENABLED` | 是否开启 Seata 分布式事务（默认 `false`） |

共享配置还包含数据源、Redis、RabbitMQ、对象存储、短信等连接信息，其中不少为明文。**上线前应把这些敏感值迁到环境变量或配置加密（项目已引入 jasypt，`jasypt.encryptor.password` 也在配置中），并轮换已暴露的凭据。** 具体键名以 `application-dev.yml` 实际内容为准。

### 4.3 其他服务专属变量

| 变量 | 所在服务 | 说明 |
| --- | --- | --- |
| `XXL_JOB_APPNAME` / `XXL_JOB_PORT` | task | xxl-job 执行器，默认 `task-job-executor` / `9998` |
| `ADMIN-NAME` / `ADMIN-PASSWORD` | id | 内置管理员账号（注意变量名含中划线） |

## 5. 配置 data-id 命名规则与种子清单

服务启动时会加载两类配置：

- **共享配置**：`application-${spring.profiles.active}.yml`，例如 `application-dev.yml`，通过 `shared-configs` 加载且 `refresh: true`（支持动态刷新）。
- **服务专属配置**：通过 `spring.config.import` 的 `optional:nacos:...` 加载。`optional:` 前缀表示配置缺失时服务仍可启动，不会因找不到配置而失败——排查「配置没生效」时要留意这点。

`db/legend_cloud_nacos.sql` 的 `config_info` 表中，`DEFAULT_GROUP` 下预置了这些 data-id（namespace 为 `legend-cloud`）：

| data-id | 用途 |
| --- | --- |
| `application-dev.yml` | 全局共享配置（数据源、Redis、RabbitMQ、Sentinel、域名、Seata 等） |
| `legendshop-basic-service-dev.yml` | basic 服务专属配置 |
| `legendshop-id-service-dev.yml` | id 服务专属配置 |
| `legendshop-product-service-dev.yml` | product 服务专属配置 |
| `basic-degraderule-rule` | Sentinel 降级规则 |

> 种子 SQL 中的服务专属 data-id 都带 `-dev` 后缀，而多数服务 `bootstrap.yml` 的 `config.import` 写的是不含 profile 后缀的 `${spring.application.name}.yml`。两者是否一致取决于实际部署时导入的配置，以实际代码与实际 Nacos 中存在的 data-id 为准；若专属配置未生效，先核对 Nacos 里 data-id 的真实名称。

## 6. Seata 配置（独立命名空间）

`application-dev.yml` 中的 Seata 段要点：

- `seata.enabled`：默认 `${SEATA_ENABLED:false}`。
- `seata.tx-service-group`：`my_test_tx_group`，并在 `seata.service.vgroup-mapping` 中映射到同名组。
- `seata.config.type` 与 `seata.registry.type` 均为 `nacos`，且都指向 `namespace: seata`。
- `seata.service.grouplist.default`：`${NACOS_HOST:192.168.0.16}:${NACOS_PORT:8868}`（注意这里 Nacos 端口默认写的是 8868，与其他服务的 8848 不同；实际以部署为准）。

SQL 种子在 `SEATA_GROUP` 组下预置了完整的 Seata 服务端参数（`transport.*`、`service.*`、`client.*`、`store.*`、`server.*`、`metrics.*`），store 同时提供了 `db` 与 `redis` 两类配置键，实际启用哪套以 `store.mode` 为准。

## 7. NacosHostUtil：启动时辨识环境

`common/legendshop-common-core` 中的 `NacosHostUtil.printNacos()` 会在启动时打印当前使用的 Nacos 地址、端口、命名空间以及系统版本号（`PROD_VERSION`，源码中当前为 `V7.0`），便于在多套环境间辨识。

注意它读取的是 **JVM 系统属性**（`System.getProperty("NACOS_HOST")` 等），而 `bootstrap.yml` 读取的是环境变量 `${NACOS_HOST:...}`。两者来源不同：若要让日志里打印出对应值，需要通过 `-D` 传入相应系统属性。这是日志辨识用途，不影响配置加载本身。

## 8. 已知口径冲突与注意事项

1. **Seata 版本**：主 `README.md` 写 `1.7.0`，根 `pom.xml` 的 `seata.version` 为 `1.4.0`，两处不一致，接入前先确认实际使用的版本。
2. **环境搭建文档已过时**：`doc/环境搭建/README.md` 仍描述 rocketmq（当前用 RabbitMQ）、MinIO 桶名写成 `mall4cloud`、并引用了不存在的 `../es/order.md` 等文件；搭建环境请以主 README 与本文为准。
3. **明文凭据**：种子 SQL 与共享配置含多处明文账号密码/密钥。公开仓库中应当按照安全规范迁移到环境变量或配置中心加密并轮换，本文不复述任何具体值。
4. **服务端口**（来自各 `bootstrap.yml` 的 `server.port`）：gateway 9999、auth 8082、id 8079、basic 8083、user 8090、product 8087、order 8085、task 8099。排查注册是否成功时按此核对。

## 9. 接入检查清单

1. 启动 Nacos（默认 `http://<host>:8848/nacos`，默认账号 `nacos/nacos`，上线必改），创建 `legend-cloud` 与 `seata` 两个命名空间。
2. 导入 `db/legend_cloud_nacos.sql`，确认 `legend-cloud` 命名空间下有 `application-dev.yml` 及各服务配置，`seata` 命名空间下有 `SEATA_GROUP` 配置。
3. 按第 4 节设置环境变量，覆盖所有连接类默认值与敏感信息。
4. 按需修改共享配置里的域名、数据库、Redis、RabbitMQ、Sentinel 等地址（或改用环境变量）。
5. 依次启动服务，观察 Nacos 注册列表是否出现各服务；若某服务配置未生效，检查 `config.import` 的 data-id 与 Nacos 中实际 data-id 是否一致。
6. 需要分布式事务时，将 `SEATA_ENABLED` 置为 `true`，并确认 Seata 服务端已注册到 `seata` 命名空间。

> 本文件由项目维护团队维护，如有错漏欢迎提 Issue 指正。
