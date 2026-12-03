---
type: reference
created: 2026-11-23
area: "[[后端开发]]"
tags: [Apollo, 配置中心, 客户端, 实操, SpringBoot]
---
# Apollo 客户端实操

> [!info] 本篇定位
> 2026-11-23 从 `learn-apollo` 工程的 README 迁入，原 README 已删除。记录 Apollo Java 客户端在本地跑通的完整路径：起服务端 → 初始化配置 → 起客户端 → 在 18080 演示页上验证动态刷新、断网兜底、灰度发布。源码仍在 `/Users/chenwei/Documents/code/java/learn-apollo`（无 git）。
>
> 与 [[配置中心分享讲稿]]（Nacos 版）互补：那篇讲配置中心的整体概念与分享主线，这篇只记 Apollo 客户端实际怎么生效、哪里会踩坑。

## 工程定位

- 基于 Apollo 官方 Spring Boot 客户端样例整理，配一个实时可视化页面和一套可直接演示的经典场景
- 客户端：`apollo-client 2.3.0` + Spring Boot 4.0.0 + Spring Cloud 2025.1.0
- 服务端：`docker-compose-arm64.yml` 一键起 Apollo quick start + MySQL 8（Apple Silicon）
- 演示页：`http://localhost:18080`，SSE 推送变更，Apollo 里发布后页面自动更新

## 环境要求

| 依赖 | 版本 / 说明 |
| --- | --- |
| JDK | 17（`java.version=17`，Spring Boot 4 最低要求） |
| Maven | 3.8+ |
| Docker + Compose | 本地起 Apollo；Apple Silicon 需能跑 `linux/arm64` 镜像 |
| Python 3 | 仅用于 `scripts/seed-apollo.py` 初始化演示数据 |
| Apollo Meta Server | 默认指向远端 `http://81.68.181.139:8080`，本地演示建议切到 quick start |

## 端口分工

| 端口 | 服务 | 谁在用 |
| --- | --- | --- |
| 8070 | Apollo Portal 管理台 | 浏览器，默认 `apollo` / `admin` |
| 8080 | Config Service（也是 quick start 里的 Meta Server） | Java 客户端的 `apollo.meta` / `apollo.configService` |
| 8090 | Admin Service | Portal 服务端内部调用，映射到宿主方便调 API |
| 13306 | MySQL | 宿主端口，容器内 3306 |
| 18080 | 演示页 | 浏览器 |

MySQL 连接（DataGrip / Navicat / JDBC）：`127.0.0.1:13306`，`root` / `apollo`，库 `ApolloConfigDB`、`ApolloPortalDB`。

```text
jdbc:mysql://127.0.0.1:13306/ApolloConfigDB?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Shanghai
```

> 容器之间连库用 `apollo-db:3306`，不是 `localhost`。

## 启动步骤

### 1. 起本地 Apollo

```bash
docker compose -f docker-compose-arm64.yml up -d
docker compose -f docker-compose-arm64.yml ps   # 等 apollo-db healthy、apollo-quick-start 起来
```

两个容易踩的初始化问题：

- `sql/` 挂载到 MySQL 容器的 `/docker-entrypoint-initdb.d`，**只在数据卷首次创建时执行**。重建库要 `down -v` 再 `up`（会清空配置数据）
- 数据库密码由 `MYSQL_ROOT_PASSWORD` 与 `APOLLO_CONFIG_DB_PASSWORD` / `APOLLO_PORTAL_DB_PASSWORD` 共同决定，**三处必须一致**；MySQL 只在首次初始化数据卷时读密码，改密码后需要 `down -v` 重建

### 2. 初始化演示配置

```bash
python3 scripts/seed-apollo.py
```

脚本登录 Portal（`apollo` / `admin`），确保应用 `100004458`、三个 namespace（`application`、`TEST1.apollo`、`application.yaml`）存在，写入演示配置并逐个发布。可重复执行。

手工建的话：Portal 新建应用，App ID 填 `100004458`（与 `application.yml` 里 `app.id` 一致），创建 `TEST1.apollo`（properties）与 `application`（YAML，实际 namespace 名叫 `application.yaml`），然后发布以下内容。

`application`（properties）：

```properties
timeout = 200
batch = 100
timeout2 = 200
timeout3 = 300
jsonBeanProperty = [{"someString":"hello","someInt":120,"someDate":"2024-01-04T10:01:02+08:00"},{"someString":"world!","someInt":101,"someDate":"2024-01-05T11:02:03+08:00"}]
ui.theme.color = #1677ff
ui.banner.text = 欢迎来到 Apollo 配置中心
feature.newHome.enabled = true
feature.gray.userIds = 1001,1002
order.timeout.seconds = 3
order.fallback.message = 服务繁忙，已返回兜底数据
logging.level.com.apolloconfig.apollo.demo = INFO
demo.pitfall.value = v1
experiment.ab.ratio = 50
ui.campaign.json = {"enabled":true,"title":"双十一预热","subtitle":"爆款直降 50%，仅限 3 天","buttonText":"立即查看","link":"https://example.com/campaign"}
```

`application.yaml`（YAML namespace 在 Apollo 里是一整块 `content`）：

```yaml
redis:
  cache:
    enabled: true
    expireSeconds: 100
    clusterNodes: 1,2
    commandTimeout: 50
    someMap:
      key1: a
      key2: b
    someList:
    - c
    - d
```

> `jsonBeanProperty` 的日期**必须带时区**（`+08:00` 或 `Z`）。`@ApolloJsonValue` 用 Gson 解析，`2024-01-04T10:01:02` 这种写法启动时抛 `No time zone indicator`。

### 3. 启动客户端

本机跑 quick start 时**必须同时给 `apollo.configService`**：

```bash
java -Dapollo.meta=http://localhost:8080 \
     -Dapollo.configService=http://localhost:8080 \
     -cp "target/classes:$(cat target/classpath.txt)" \
     com.apolloconfig.apollo.demo.springboot.SpringBootSampleApplication
```

三种方式任选：

1. **IDEA（推荐）**：Run Configuration → VM options 填 `-Dapollo.meta=http://localhost:8080 -Dapollo.configService=http://localhost:8080`
2. **Maven（已验证）**

```bash
mvn -q compile
mvn -q dependency:build-classpath -Dmdep.outputFile=target/classpath.txt
mvn -q org.codehaus.mojo:exec-maven-plugin:3.1.0:java \
  -Dexec.mainClass=com.apolloconfig.apollo.demo.springboot.SpringBootSampleApplication \
  -Dapollo.meta=http://localhost:8080 \
  -Dapollo.configService=http://localhost:8080
```

3. **java -cp**：先 `mvn -q compile` 和 `dependency:build-classpath`，再执行上面那段 `java` 命令。

启动后打开 <http://localhost:18080>。加 `-Ddemo.console.enabled=true` 可进原来的命令行交互模式；默认 Web 模式，`main` 不阻塞在控制台循环。

> `pom.xml` 没有 `spring-boot-maven-plugin`，`target/` 下的 jar 不是可执行 fat jar，不能 `java -jar`。

### 4. 正常启动的样子

```text
INFO  c.c.f.a.i.DefaultMetaServerProvider - Located meta services from apollo.meta configuration: http://localhost:8080!
INFO  o.s.boot.tomcat.TomcatWebServer - Tomcat started on port 18080 (http) with context path '/'
INFO  c.a.a.d.s.SpringBootSampleApplication - Started SpringBootSampleApplication in 1.273 seconds
```

判断是否真读到 Apollo：看页面顶部「最后刷新」和三张卡片的实际值。日志出现 `Could not load config for namespace ... Return default value now!` 就是没读到，回到下面这条坑。

## 核心坑：本地为什么必须指定 apollo.configService

只看 `apollo.meta` 会拿不到配置，原因链：

1. quick start 里 Meta Server 和 Config Service 是同一个进程，compose 把容器 8080 映射到宿主 8080
2. 客户端问 `http://localhost:8080/services/config?...`，拿到的实例地址是**容器内网 IP**（实测 `http://172.20.0.3:8080/`）——Config Service 启动时把自己容器 IP 注册进了 Eureka
3. macOS 宿主机没有到 Docker 网段 `172.20.0.0/16` 的路由，请求超时，客户端回退默认值，页面看到空配置
4. `-Dapollo.configService` 让客户端跳过「问 Meta 要实例地址」，直接请求给定 URL

线上 Meta Server 可达、返回的实例地址也可达，只配 `apollo.meta` 就够；只有本地 Docker 这种「注册地址不可达」的场景才需要 `apollo.configService`。

## 演示页与 11 个案例

| 区域 | 内容 |
| --- | --- |
| 顶部状态条 | app.id、Meta Server 地址、SSE 连接状态、最后刷新时间 |
| 案例 1 功能开关 | `feature.newHome.enabled` 控制横幅显隐 |
| 案例 2 主题与文案 | `ui.theme.color` 驱动整页强调色，`ui.banner.text` 驱动文案 |
| 案例 3 超时与降级 | `order.timeout.seconds` 作为阈值，点击模拟下单看命中/降级 |
| 案例 4 灰度名单 | `feature.gray.userIds` 逗号分隔，输入用户 ID 试算是否命中 |
| 案例 5 动态日志级别 | `logging.level.*` 发布后运行时生效，不重启 |
| 案例 6 结构化配置 | `jsonBeanProperty`（JSON 列表）与 `application.yaml` 里的 Redis 参数 |
| 案例 7 配置不生效的坑 | 同一个 key 五种读法，标出发布后谁刷新、谁保持旧值 |
| 案例 8 断网兜底 | Apollo 不可用时从本地 `config-cache` 启动 |
| 案例 9 灰度发布与回滚 | Portal 灰度版本按 IP 命中、全量发布、放弃灰度、回滚 |
| 案例 10 AB 分流 | `experiment.ab.ratio` 按用户 ID 稳定哈希分流 |
| 案例 11 运营位 JSON | `ui.campaign.json` 整块运营位热更新，`enabled` 控制显隐 |
| 实时变更流 | SSE 展示每次发布的 namespace、key、旧值 → 新值、时间 |
| 多 namespace 对照 | 三个 namespace 的全部配置项，以及每个 key 的来源 |

### 3 分钟验证动态刷新

Portal 里改完必须点「发布」，观察页面：

| 操作 | 页面变化 |
| --- | --- |
| `ui.theme.color` → `#e11d48` | 整页强调色变红，变更流多一条记录 |
| `feature.newHome.enabled` → `false` | 顶部横幅变灰显示 OFF |
| `feature.gray.userIds` → `1001,1002,1003` | 灰度卡片多一个 1003，试算 `1003` 命中 |
| `order.timeout.seconds` → `10` | 阈值变 10 秒，模拟调用不容易触发降级 |
| `logging.level.com.apolloconfig.apollo.demo` → `DEBUG` | 日志级别卡片变 DEBUG，后端立刻打印调试日志 |
| `redis.cache.expireSeconds` → `300` | Redis 卡片数值变化（YAML namespace + `@RefreshScope`） |
| `demo.pitfall.value` → `v2` | 普通 `@Value` 变 v2，另外 3 种读法仍是启动值 |
| `experiment.ab.ratio` → `100` | AB 比例变 100%，任何用户都进 B 组 |
| `ui.campaign.json` 改标题/文案 | 运营位卡片即时替换；`enabled=false` 时整块变灰关闭 |

页面通过 `GET /api/events`（SSE）接收变更，不需要刷新浏览器。

## 案例 7：配置不生效，先看自己用的是哪种读法

同一个 key `demo.pitfall.value` 用五种方式读。实测：启动时值是 `v3`，Portal 发布成 `v4` 后：

| 读法 | 发布后的值 | 会刷新 | 原因 |
| --- | --- | --- | --- |
| 普通 `@Value` 字段 | `v4` | ✅ | Apollo 的 `SpringValueProcessor` 监听并回写 |
| `static` `@Value` 字段 | `v4` | ⚠️ 启动时不注入 | Spring 跳过静态字段；Apollo 变更时会反射补写，启动窗口拿到的仍是默认值 |
| `final` 字段 + 构造器注入 | `v3` | ❌ | 只在 Bean 创建时取一次值 |
| 自己 `new` 出来的对象 | 未注入 | ❌ | 不是 Spring Bean，注解不生效 |
| 无 `@RefreshScope` 的 `@ConfigurationProperties` | `v3` | ❌ | 属性绑定只在创建时发生 |

结论：需要动态刷新的配置，用普通 `@Value` 字段、`@ApolloJsonValue`、`@ApolloConfig`，或者 `@ConfigurationProperties` + `@RefreshScope` + 变更事件里手动 `refresh()`。`static`、`final`、自己 `new` 的对象都别指望自动更新。

## 案例 8：断网兜底（已实测）

客户端每次成功拉取配置后，把内容写到 classpath 下的 `config-cache/`：

```bash
target/classes/config-cache/
├── 100004458+default+application.properties
├── 100004458+default+TEST1.apollo.properties
└── 100004458+default+application.yaml.properties
```

文件名格式 `${appId}+${cluster}+${namespace}.properties`。验证步骤：

```bash
# 1. 先正常启动一次，确认缓存文件已生成
ls target/classes/config-cache/

# 2. 停掉 Apollo（MySQL 可以留着）
docker compose -f docker-compose-arm64.yml stop apollo-quick-start

# 3. 用同样的命令重启应用：日志先报 Connection refused，再从 LocalFileConfigRepository 读缓存

# 4. 恢复
docker compose -f docker-compose-arm64.yml start apollo-quick-start
```

实测结果：启动耗时从约 1.3 秒变成 4.1 秒（先重试远程），日志出现

```text
WARN c.c.f.a.i.LocalFileConfigRepository - Sync config from upstream repository ...
  failed, reason: ... ConnectException(Connection refused)
```

但应用照常启动，`/api/config` 返回**停服前最后一次发布的配置**。两点注意：

- 缓存只在成功拉取后写入；从没连上过 Apollo 则 `config-cache/` 不存在，启动后全部走代码默认值
- 恢复后长轮询自动重连（间隔逐步退避），不需要重启应用

## 案例 9：灰度发布与回滚

Apollo 灰度发布按**实例**生效，规则支持 IP、Label（公共 Namespace 还支持 AppId）。本机客户端的 IP 就是宿主局域网 IP：

```bash
ipconfig getifaddr en0   # 例如 10.2.218.83，与 Config Service 日志里的 ip= 一致
```

流程（Portal → 应用 `100004458` → `LOCAL` → `application`）：

1. 右上角「创建灰度」，进入灰度版本
2. 灰度版本里改 `ui.banner.text`（如 `灰度文案`），保存
3. 点「灰度发布」，此时只有命中灰度规则的实例拿到新值
4. 「灰度规则」页签加规则，IP 填上面的宿主 IP；需要该 Namespace 的修改权或发布权
5. 页面看到灰度文案，主版本仍是旧文案，用 `/api/config` 可对比
6. 收尾二选一：「全量发布」合并到主版本并发布；或「放弃灰度」删除灰度版本
7. 回滚：Namespace 页点「回滚」（回到上一个发布版本），或在「发布历史」对任一版本点「回滚到此版本」

两个易踩点：

- 灰度版本已经灰度发布过之后再改灰度规则，规则立即生效，不需要重新灰度发布
- 回滚会产生一条新的发布记录，被回滚的当前版本标记为作废；不影响「正在编辑但未发布」的配置

## 接口

| 接口 | 用途 |
| --- | --- |
| `GET /api/config` | 当前配置快照（页面数据源） |
| `GET /api/events` | SSE 变更流，事件：`history` / `config-change` / `ping` |
| `GET /api/gray?userId=1001` | 灰度试算 |
| `GET /api/experiment?userId=1001` | AB 分流试算（返回桶号与变体） |
| `GET /api/order/call` | 按当前超时阈值模拟一次调用 |

## application.yml 关键配置

```yaml
server:
  port: 18080

# Apollo 应用标识：EnvironmentPostProcessor 会把它复制成系统属性 app.id
app:
  id: 100004458

apollo:
  meta: http://81.68.181.139:8080
  bootstrap:
    enabled: true
    eagerLoad:
      enabled: true
    namespaces: application,TEST1.apollo,application.yaml

listeners: "application,TEST1.apollo,application.yaml"
```

| 配置项 | 作用 |
| --- | --- |
| `server.port` | 演示页端口，避开 Apollo 的 8080 |
| `app.id` | 应用标识。启动时由 `ApolloApplicationContextInitializer` 复制成系统属性，优先级 `-Dapp.id` > `APP_ID` 环境变量 > yml > `META-INF/app.properties` |
| `apollo.meta` | Meta Server 地址；本地用 `-Dapollo.meta` 覆盖 |
| `apollo.bootstrap.enabled` | bootstrap 阶段加载配置，早于 Spring 容器初始化，`@ConditionalOnProperty` 才能生效 |
| `apollo.bootstrap.eagerLoad.enabled` | 提前初始化 Apollo，尽早打印加载日志 |
| `apollo.bootstrap.namespaces` | 注入的 namespace 列表 |
| `listeners` | 给 `@ApolloConfigChangeListener(value = "${listeners}")` 复用 |
| `demo.console.enabled` | `true` 时进入命令行交互模式，默认 Web 模式 |

## 常见问题

| 现象 | 排查方向 |
| --- | --- |
| 页面全是默认值、日志 `Could not load config ... Return default value now!` | 没加 `-Dapollo.configService=http://localhost:8080`，客户端拿到了容器内网 IP |
| 启动报 `No time zone indicator` | `jsonBeanProperty` 日期没带时区 |
| 改了配置页面不动 | Portal 是否点了发布；key 是否在 `application` namespace；SSE 是否「实时连接中」；再对照案例 7 |
| 某个字段发布后一直是旧值 | 多半是 `static` / `final` / 非 Spring Bean / 没加 `@RefreshScope` |
| Apollo 挂了应用还能启动吗 | 能，用 `config-cache/` 最后一次缓存；从没连上过则全部走代码默认值 |
| 断网启动很慢 | 正常，客户端先重试远程（实测约 4 秒）再读缓存 |
| 数据库连不上 | 端口 `13306`，账号 `root` / `apollo` |
| `SampleRedisConfig is null` | `redis.cache.enabled` 未配置或未发布 |
| 8080 / 18080 端口占用 | 改端口映射或 `server.port`，同步 `apollo.meta` / `apollo.configService` |
| 本地 MySQL 起不来 / 表不存在 | `down -v` 删卷重建，确认 `sql/` 两个脚本完整挂载 |
| `app.label is not available` 警告 | 非必填项，可忽略 |

## 代码位置速查

工程结构（`learn-apollo/`）：

```text
├── pom.xml                          # Spring Boot 4 + apollo-client 2.3.0
├── docker-compose-arm64.yml         # Apollo quick start + MySQL（arm64）
├── scripts/seed-apollo.py           # 一键初始化应用、namespace 和配置
├── sql/                             # Apollo 服务端初始化脚本
└── src/main/
    ├── java/com/apolloconfig/apollo/demo/springboot/
    │   ├── SpringBootSampleApplication.java   # 启动类（默认 Web，控制台模式可选）
    │   ├── bean/、config/、refresh/、web/     # 见下表
    └── resources/
        ├── static/index.html        # 演示页面
        ├── application.yml          # 端口、app.id、apollo.meta、bootstrap、listeners
        └── logback.xml
```

| 能力 | 位置 | 说明 |
| --- | --- | --- |
| `@Value` 注入与自动更新 | `bean/AnnotatedBean.java`（字段与 setter 各一处） | 带默认值；变更后 setter 重新调用 |
| `@ApolloJsonValue` | `bean/AnnotatedBean.java`（字段 + setter） | JSON 列表 → `List<JsonBean>` |
| `@ApolloConfig` | `bean/AnnotatedBean.java` | 直接读 `Config` |
| `@ApolloConfigChangeListener` | `bean/AnnotatedBean.java`、`web/ConfigChangeBroadcaster.java` | 后者把变更推给 SSE |
| `@ConfigurationProperties` | `config/SampleRedisConfig.java` | Map / List 绑定 |
| `@ConditionalOnProperty` | `config/SampleRedisConfig.java` | `redis.cache.enabled` 控制 bean |
| `@RefreshScope` + 手动刷新 | `config/SampleRedisConfig.java`、`refresh/SpringBootApolloRefreshConfig.java` | 变更事件里 refresh bean |
| 动态日志级别 | `config/DynamicLogLevelConfig.java` | `LoggingSystem.setLogLevel` |
| 配置不生效对照 | `bean/StaleConfigDemo.java`、`bean/PitfallProperties.java` | 五种读法 + 无 `@RefreshScope` 的绑定 |
| 稳定哈希分流 | `web/AbExperimentService.java` | `hash(userId) % 100 < ratio` |
| 运营位 JSON 注入 | `bean/CampaignConfig.java` | `@ApolloJsonValue` 整块热更新 |
| 本地缓存位置 | 运行期生成 `target/classes/config-cache/*.properties` | 每次成功拉取后落盘 |
| `@EnableApolloConfig` | `config/AppConfig.java` | 开启 Apollo 注解支持 |

## 关联

- [[配置中心分享讲稿]]：配置中心的整体概念与分享主线（Nacos 版）
- [[Apollo与前端配置类比]]：用前端远程配置 / feature flag 理解 Apollo
- [[配置中心扩展实验与实践]]：断网、重启、灰度等实验设计
- [[配置中心验证记录]]：Nacos 版案例的验证结果
- [[43-SpringBoot-动态配置刷新]]：自己实现的动态配置刷新最小样例

## 参考

- Apollo 官方文档：<https://www.apolloconfig.com/>
- Docker 快速部署：<https://www.apolloconfig.com/#/zh/deployment/quick-start-docker>
- Java 客户端使用指南：<https://www.apolloconfig.com/#/zh/client/java-sdk-user-guide>
- Apollo GitHub：<https://github.com/apolloconfig/apollo>
