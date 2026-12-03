---
title: "Apollo 实战 —— 特性、架构、部署与多环境管理"
source: "https://juejin.cn/post/7708737627927953418#heading-24"
author:
  - "[[技术小代]]"
published: 2026-11-17
created: 2026-12-01
description: "摘要：这是「微服务实战」系列的第十篇。上一篇我们用 Consul KV 手搓了一把分布式锁，这一篇换个思路，看看\"配置中心该有的样子\"长什么样：Apollo 是携程开源的分布式配置中心，把多环境多集群"
tags:
  - "clippings"
---
**摘要** ：这是「微服务实战」系列的第十篇。上一篇我们用 Consul KV 手搓了一把分布式锁，这一篇换个思路，看看"配置中心该有的样子"长什么样：Apollo 是携程开源的分布式配置中心，把多环境多集群、实时推送、灰度发布、版本回滚、发布审批、审计日志一次性配齐。这一篇先拆开它的四大组成部分与配置流转链路，再动手用 Docker 把整套跑起来，讲清命名空间的四种类型与覆盖优先级、灰度发布的三个维度，最后给出.NET 客户端的完整接入示例和多环境部署方案。适合在.NET 微服务项目里落地配置中心、或需要搞懂 Apollo 内部机制的同学。

---

## 一、Apollo 特性与架构设计

### 1.1 Apollo 是什么

**Apollo 是携程框架团队开源的分布式配置中心** ，采用 Apache-2.0 协议，服务端基于 Spring Boot 和 Spring Cloud 开发，打包后直接运行，不需要额外安装 Tomcat 等应用容器。

它想解决的核心问题是上一篇讲到的那些痛点： **配置的集中管理、多环境隔离、实时推送、灰度发布、版本回滚、权限与审计** 。

一句话概括它的定位差异：

> Consul KV 给你一个够用的键值存储，剩下的自己搭；Apollo 把配置中心该有的能力一次性做完，你只管用。

**核心特性清单：**

| 特性 | 说明 |
| --- | --- |
| 多环境多集群 | 同一套代码在不同环境、不同集群可以有不同的配置 |
| 实时推送 | 配置发布后，客户端在 1 秒左右收到最新值并通知应用 |
| 版本发布管理 | 每次发布都有版本号，方便回滚到历史版本 |
| 灰度发布 | 支持按 IP、按集群、按标签等维度灰度，观察后再全量 |
| 权限管理与发布审批 | 编辑和发布分成两个权限，所有操作留审计日志 |
| 客户端配置监控 | 界面上能看到哪些实例正在使用哪个版本 |
| 开放 API | 应用方可以通过 Open API 修改配置，用于接入自己的校验流程 |
| 多语言 SDK | Java、.NET 原生 SDK，Golang、Python、NodeJS、PHP、C、Rust 等有第三方 SDK，其他语言走 HTTP API |

**SDK 覆盖面** ：官方提供 Java 和.NET 原生 SDK；Golang、Python、NodeJS、PHP、C、Rust 等语言有活跃的第三方 SDK；任何语言都可以通过 HTTP 接口接入。Java 客户端还支持 Spring Placeholder、注解注入和 Spring Boot 的 `ConfigurationProperties` 方式（需要 Spring 3.1.1 以上）。

### 1.2 四大组成部分

Apollo 服务端由四个部分组成，各司其职。

```yaml
代码解读复制代码                        ┌──────────────────────────────┐
                        │      Portal（管理控制台）       │
                        │         端口 8070             │
                        │                              │
                        │  创建应用 / 修改配置 / 发布     │
                        │  灰度规则 / 权限 / 审计        │
                        └───────────┬──────────────────┘
                                    │ 写配置（发布）
                                    │ HTTP 调用 AdminService
                                    ▼
                        ┌──────────────────────────────┐
                        │    AdminService（管理服务）     │
                        │         端口 8090             │
                        │                              │
                        │  写 ApolloConfigDB            │
                        │  写 ReleaseMessage 表         │
                        └───────────┬──────────────────┘
                                    │
                                    │  ConfigService 扫描
                                    │  ReleaseMessage 表
                                    ▼
     ┌────────────────────────────────────────────────────────┐
     │              ConfigService（配置服务）                  │
     │                      端口 8080                         │
     │                                                        │
     │   读 ApolloConfigDB  →  提供配置读取接口                │
     │   扫描 ReleaseMessage →  通知客户端                     │
     └────────────────────┬───────────────────────────────────┘
                          │
                          │  HTTP 长轮询通知
                          ▼
              ┌───────────────────────────────┐
              │      Apollo Client（SDK）      │
              │   拉取配置 → 本地缓存 → 通知应用 │
              └───────────────────────────────┘
​
              ┌───────────────────────────────┐
              │   MetaServer（元数据服务）       │
              │        默认端口 8080            │
              │                               │
              │  告诉客户端「ConfigService 在哪」  │
              │  告诉 Portal「AdminService 在哪」 │
              └───────────────────────────────┘
```

**ConfigService（配置服务，8080）** 是客户端直接对接的服务。它做两件事：从 `ApolloConfigDB` 读取配置内容；定时扫描 `ReleaseMessage` 表，发现有新发布就通知正在长轮询的客户端。它是多实例、无状态部署的。

**AdminService（管理服务，8090）** 是 Portal 通往配置写入的唯一入口。Portal 的一切写操作都走它——改配置、发布、写 `ReleaseMessage`。把写和读分开，是为了让读路径足够简单、扩展性足够好。

**Portal（管理控制台，8070）** 是给人和 Open API 用的操作界面。改配置、点发布、配灰度规则、管权限、看审计日志都在这里。它自身不存储任何配置数据。

**MetaServer（元数据服务，默认 8080）** 是个容易被忽略但很关键的角色。它解决的是"客户端怎么找到 ConfigService"这个问题。默认情况下，MetaServer 和 ConfigService 部署在同一个 JVM 进程里，所以 MetaServer 的地址就是 ConfigService 的地址。客户端启动时先问 MetaServer 要 ConfigService 的地址列表，拿到之后再直连 ConfigService 拉配置。

> 💡 金句：Apollo 把"读"和"写"分成了两个服务——**读路径简单到可以随便扩，写路径复杂但必须收口** ，这个划分决定了它能扛住多大的量。

### 1.3 配置变更的完整流转链路

配置从 Portal 点下"发布"按钮，到客户端内存里的值被更新，中间经过了这样一条链路：

```
代码解读复制代码① 用户在 Portal 修改配置项，点「发布」
        │
        ▼
② Portal 调用 AdminService 的发布接口
        │
        ▼
③ AdminService 写 ApolloConfigDB
   ├─ 更新 Item 表（配置项的新值）
   └─ 写 ReleaseMessage 表（消息内容 = AppId+Cluster+Namespace）
        │
        ▼
④ ConfigService 的 ReleaseMessageScanner 扫描数据库
1

   扫到新消息 → 通知所有 Notification 监听器
        │
        ▼
⑤ NotificationControllerV2 唤醒正在长轮询的客户端
   客户端的 GET /notifications/v2 请求立刻返回变更的 Namespace 列表
        │
        ▼
⑥ 客户端收到通知，主动去 ConfigService 拉取新配置
   GET /configs/{appId}/{cluster}/{namespace}
        │
        ▼
⑦ 客户端更新内存缓存 + 写本地缓存文件
        │
        ▼
⑧ 触发配置变更回调（ConfigChanged 事件），应用感知到变化
```

这条链路上有几个关键点值得单独说：

**第一，消息队列是用数据库表实现的。** Apollo 没有引入 Kafka 或 RabbitMQ——它直接用 `ReleaseMessage` 表当消息队列，ConfigService 靠定时扫表来感知变更。这看起来朴素，但换来了部署上的极大简化： **需要额外部署的中间件只有 MySQL 一项** 。

**第二，扫表间隔决定了推送延迟的上限。** `apollo.message-scan.interval` 默认 1000 毫秒，再加上客户端拉配置的网络往返，端到端延迟大致在 1 秒出头。这也是官方 README 里"1 秒内生效"说法的来源。

**第三，客户端是"被通知后再去拉"，不是服务端推数据。** 服务端只告诉客户端"哪个 Namespace 变了"，具体内容由客户端自己去拉。这样服务端不用维持每个客户端的连接状态，横向扩展容易得多。

---

## 二、Apollo 快速部署与基本概念

### 2.1 部署前置条件

| 依赖 | 要求 |
| --- | --- |
| JDK | 服务端 2.5.x 需要 Java 8+；3.0.0 起要求 Java 17+。客户端 SDK 仍是 Java 1.8+ |
| MySQL | 5.6.5 以上（表结构对 `timestamp` 用了多个 default 声明） |
| 端口 | 8070、8080、8090 三个端口不能被占用 |

关于版本：Apollo 的服务端目前是 **2.x 与 3.x 并行**——2.5.x 是 2.x 线的收尾版本，3.0.0 是一次大版本升级（服务端基线从 Java 8 提到 Java 17，Config/Admin 默认的服务发现方式从 Eureka 换成数据库发现，Portal 全面改用 OpenAPI）。 **具体用哪个版本，以官方最新稳定版和你的升级计划为准。** 本文后续内容以 2.5.x 的行为为主，涉及差异时会单独标出。

**MySQL 是 Apollo 服务端仅有的一处外部依赖。** 这也是 Apollo 部署简单的原因——装好 Java 和 MySQL，剩下的就是解压启动。

**两个数据库的分工：**

| 数据库 | 内容 | 部署数量 |
| --- | --- | --- |
| `ApolloPortalDB` | Portal 的元数据：`ServerConfig`、`Users`、`UserRole`、`App`、`AppNamespace` 等 | 生产环境一套，多环境共享 |
| `ApolloConfigDB` | 配置数据：`App`、`Cluster`、`Namespace`、`Item`、`Release`、`ReleaseMessage` 等 | **每个环境一套** |

注意第二行： **每个环境一套独立的 ApolloConfigDB** ，这一点在第五节多环境部署时会详细展开。

### 2.2 五个基本概念

Apollo 的数据模型可以用五个词概括：

| 概念 | 是什么 | 举例 |
| --- | --- | --- |
| **App（应用）** | 一个微服务对应一个 App，用 AppId 唯一标识 | `order-service` |
| **Cluster（集群）** | 同一环境内的部署分组，通常对应机房或可用区 | `default`、`shanghai`、`beijing` |
| **Namespace（命名空间）** | 一组配置项的集合，相当于一个配置文件 | `application`、`shared` |
| **Item（配置项）** | 一个具体的键值对 | `timeout = 3000` |
| **Release（发布）** | 一次配置变更的版本快照 | `2026102801` |

它们的关系可以这样理解：

```
代码解读复制代码App（order-service）
└─ Cluster（default）
    └─ Namespace（application）
        ├─ Item：timeout = 3000
        ├─ Item：retry-count = 3
        └─ Item：enable-new-pricing = true
```

一个 App 在一个环境里可以有多个 Cluster；每个 Cluster 下可以有多个 Namespace；每个 Namespace 是一组 Item。

### 2.3 All-in-One 一键启动

想先本地跑起来看看效果，用 All-in-One 模式最省事——三个服务打在一个 jar 里。

**方式一：用 apollo-all-in-one.jar 启动。**

Apollo 官方提供了打包好的 Quick Start 项目（`apolloconfig/apollo-quick-start`），核心是一个 `apollo-all-in-one.jar`，用 `demo.sh` 脚本拉起。

```bash
代码解读复制代码# 克隆 Quick Start 项目
git clone https://github.com/apolloconfig/apollo-quick-start.git
cd apollo-quick-start
​
# 3.0.0 的 jar 用 Git LFS 存储，需要先装 LFS
git lfs install
git lfs pull
​
# 启动
./demo.sh start
```

也可以用环境变量直接跑 jar：

```
代码解读复制代码export SPRING_PROFILES_ACTIVE="github,database-discovery,auth"
export SPRING_H2_CONSOLE_ENABLED=false
​
# 用 H2 内存库跑：无需任何额外配置，但重启后数据丢失
java -jar apollo-all-in-one.jar
```

用 H2 内存库之外，也可以切到 MySQL：

```
代码解读复制代码export SPRING_PROFILES_ACTIVE="github,database-discovery,auth"
export SPRING_SQL_CONFIG_INIT_MODE="always"
export SPRING_CONFIG_DATASOURCE_URL="jdbc:mysql://your-mysql-server:3306/ApolloConfigDB?useUnicode=true&characterEncoding=UTF8"
export SPRING_CONFIG_DATASOURCE_USERNAME="apollo-username"
export SPRING_CONFIG_DATASOURCE_PASSWORD="apollo-password"
export SPRING_SQL_PORTAL_INIT_MODE="always"
export SPRING_PORTAL_DATASOURCE_URL="jdbc:mysql://your-mysql-server:3306/ApolloPortalDB?useUnicode=true&characterEncoding=UTF8"
export SPRING_PORTAL_DATASOURCE_USERNAME="apollo-username"
export SPRING_PORTAL_DATASOURCE_PASSWORD="apollo-password"
​
java -jar apollo-all-in-one.jar
```

`SPRING_SQL_CONFIG_INIT_MODE="always"` 只在首次启动时需要，之后要把它 unset 掉，避免重复初始化。

**方式二：用 Docker Compose。**

官方 Quick Start 仓库里带了 `docker-compose.yml`：

```yaml
代码解读复制代码version: '2.1'
​
services:
  apollo-quick-start:
    image: nobodyiam/apollo-quick-start
    container_name: apollo-quick-start
    depends_on:
      - apollo-db
    ports:
      - "8080:8080"
      - "8070:8070"
      - "8090:8090"
    links:
      - apollo-db
    volumes:
      - ./sql:/opt/sql
​
  apollo-db:
    image: mysql:8.0
    container_name: apollo-db
    environment:
      TZ: Asia/Shanghai
      MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
    ports:
      - "13306:3306"
    volumes:
      - ./sql:/docker-entrypoint-initdb.d
```

启动方式：

```bash
代码解读复制代码# 把建库脚本放到 sql 目录
# apolloconfigdb.sql → ApolloConfigDB
# apolloportaldb.sql → ApolloPortalDB
ls sql/
​
docker compose up -d
docker compose ps
```

数据库端口映射到了宿主机 13306，账号是 root，密码为空（仅本地体验用）。

### 2.4 首次体验流程

服务起来之后，按这个顺序走一遍，能把 Apollo 的核心概念摸清楚。

**第一步：打开控制台。**

访问 `http://localhost:8070`，用 `apollo` / `admin` 登录。

**第二步：创建应用。**

点右上角"创建项目"，填写：

- AppId：`order-service`（这个值后面客户端要用，必须完全一致）
- 应用名称：`订单服务`
- 部门归属：按需

**第三步：添加配置项。**

进入应用的配置界面，默认是 `application` 这个 Namespace。点"新增配置"，添加：

| Key | Value | 备注 |
| --- | --- | --- |
| `timeout` | `3000` | 订单超时时间（毫秒） |
| `connection-string` | `Server=10.0.0.9;Database=OrderDb` | 数据库连接串 |
| `enable-new-pricing` | `false` | 新计价开关 |

**第四步：发布。**

这一步容易漏。 **在 Portal 里改完配置项，它只是"未发布"状态，客户端是读不到的。** 必须点"发布"按钮，填写发布标题并确认，配置才真正生效。

**第五步：验证客户端能读到。**

改一下 `timeout` 的值并发布，然后调用接口验证：

```bash
代码解读复制代码curl http://127.0.0.1:8080/configfiles/json/SampleApp/default/application
```

正常会返回类似：

```json
代码解读复制代码{ "timeout": "3000" }
```

**第六步：验证实时推送。**

在 Portal 里把 `timeout` 改成 `5000` 并发布，不重启客户端，再执行一次上面的 curl，返回值应该已经变了。

> 💡 金句：Apollo 里"改"和"发布"是两件事——**改是编辑，发布才是生效** 。这条设计是配置变更审批流的基础，也是很多人"明明改了配置却不生效"的根本原因。

---

## 三、Apollo 配置管理与工作原理

### 3.1 命名空间的四种类型

Namespace 是 Apollo 里最需要理解的概念。官方文档定义了三种类型，实际使用中还会用到第四种。

**私有类型（private）。** 每个应用默认就有一个 `application` Namespace，属于私有类型。只有所属应用能获取到，别去访问别的应用的私有 Namespace，Apollo 会直接报 404。

**公共类型（public）。** 游离于应用之外，通过 Namespace 名称标识， **名称必须全局唯一** 。任何应用都能获取。典型用途：部门级共享配置、中间件客户端配置（比如统一维护一套 `rpc-client` 的超时参数）。

**关联类型（继承类型）。** 这是最巧的一个设计：它具有 private 权限，但内容继承自某个公共 Namespace，并且 **可以覆盖公共 Namespace 里的某些配置项** 。

举个官方文档里的例子。公共 Namespace `rpc-client` 里有两个配置项：

```
代码解读复制代码k1 = v1
k2 = v2
```

应用 A 关联了它，并覆盖了 `k1`：

```
代码解读复制代码k1 = v3
```

那么应用 A 实际读到的配置是：

```
代码解读复制代码k1 = v3    ← 应用 A 的关联 Namespace 覆盖了公共的
k2 = v2    ← 公共 Namespace 原样继承
```

这个机制解决了"公司给一份默认值，各项目又能按需微调"的需求：基础架构团队维护公共 Namespace 里的默认值，业务团队在自己的项目下关联它，只改自己关心的那几个 key。

**文件类型（自定义 Namespace）。** 非 `properties` 格式的 Namespace，比如 `application.yml`、`datasources.json`。这类 Namespace 在 Portal 上以"文本编辑器"形式呈现，内容整体作为一个字符串存储，客户端取回后自己解析。

```
代码解读复制代码// Java 客户端取文件类型 Namespace
Config config = ConfigService.getConfigFile("application.yml", ConfigFileFormat.Yaml);
```

在.NET 客户端里对应的是 `ConfigFileFormat` 枚举：`Properties`、`Xml`、`Json`、`Yml`、`Yaml`、`Txt`。

### 3.2 覆盖优先级

配置项的覆盖规则可以拆成两个维度来看： **命名空间维度** 和 **集群维度** 。

**命名空间维度（从低到高）：**

| 优先级 | 来源 | 说明 |
| --- | --- | --- |
| 低 | 本地默认值 | 代码里写的默认值，配置中心没有该 key 时兜底 |
| 中 | 公共 Namespace | 公共类型 Namespace 里的原始配置项 |
| 高 | 关联（继承）Namespace | 应用自己关联的 Namespace 里的覆盖值 |
| 高 | 应用私有 Namespace | `application` 里的配置项 |

需要留意的是： **在同一个应用内，如果你同时加载了多个 Namespace（比如 `application` 和 `shared`），同名 key 的生效顺序由客户端的加载顺序决定。**.NET 客户端的 `MultiConfig` 在合并时是"先到先得"——按加入顺序遍历，已经存在的 key 不会被后面的覆盖。所以顺序要自己定好，别指望自动按"更具体"的胜出。

**集群维度：**

客户端启动时会确定自己属于哪个集群，按这个顺序找配置：

```arduino
代码解读复制代码指定集群（如 shanghai）
    ↓ 找不到
数据中心集群（idc 配置的集群名）
    ↓ 找不到
default 集群
    ↓ 找不到
代码里的默认值
```

也就是说，你在 `shanghai` 集群里配了一个 `timeout`，但没在 `default` 集群里配，那么只有 `shanghai` 集群的实例能读到它。 **做灰度时经常在这里踩坑**——灰度实例换了集群名，配置却没同步过去。

> 💡 金句：覆盖规则有两条轴——**命名空间轴决定"用谁的值"，集群轴决定"用哪份值"** 。两条轴都对了，配置才会按你预期生效；只对一条，另一条就会让你debug 到怀疑人生。

### 3.3 为什么用长轮询而不是 WebSocket

Apollo 的实时推送走的是 **HTTP 长轮询（Long Polling）** ，不是 WebSocket。这个选择看起来"落后"，但有其道理。

**长轮询的工作方式：**

0. 客户端发起 `GET /notifications/v2`，服务端把请求挂起（用 `DeferredResult`）
1. 如果这期间有配置发布，服务端立刻返回变更的 Namespace 列表
2. 如果没有变更，服务端最多挂起 60 秒（`long.polling.timeout` 默认值）后返回空响应
3. 客户端拿到响应后（不管有没有变更），立刻发起下一次长轮询

**为什么不选 WebSocket？**

| 维度 | 长轮询 | WebSocket |
| --- | --- | --- |
| 穿透代理/防火墙 | 好，标准 HTTP，几乎所有网关都能透传 | 需要网关和防火墙都支持 WS 升级，容易被拦 |
| 服务端连接管理 | 短连接，连接用完即弃，服务端无状态 | 长连接，服务端要维护大量连接状态 |
| 客户端实现 | 任何 HTTP 库都能写，SDK 跨语言成本低 | 各语言都要实现 WS 客户端，重连逻辑各不相同 |
| 故障恢复 | 断了就断了，下次请求自动重来 | 要额外实现心跳、重连退避、断线补偿 |
| 多语言 SDK 一致性 | 高 | 难以保证各家实现行为一致 |

Apollo 的客户端要覆盖 Java、.NET、Go、Python、NodeJS、PHP、C、Rust 等多种语言，还要让用户能用任意语言通过 HTTP 接口接入。长轮询在这个场景下的实现成本优势很明显。

**不过要注意，长轮询不是"没有代价"的。** 每个客户端实例都至少维持一个挂起的 HTTP 请求，ConfigService 要能扛住这些连接。官方文档给过一组参考数据：单个 ConfigService 实例在 4C8G 的机器上，能支撑一万条并发长轮询连接。

**服务端挂起 60 秒，客户端超时设 90 秒**——客户端的超时必须大于服务端，否则客户端会在服务端还没返回时就先断开重连，白白制造请求。这个细节在自研客户端时很容易踩。

### 3.4 客户端本地缓存与服务端不可用时的启动

Apollo 客户端会做两件事保证"配置中心挂了，服务也能起来"。

**第一，内存缓存。** 客户端把拉到的配置保存在内存里，业务代码每次读都是从内存读，不走网络。

**第二，本地文件缓存。** 客户端把配置写一份到本地磁盘。默认路径：

| 系统 | 路径 |
| --- | --- |
| Mac / Linux | `/opt/data/{appId}/config-cache/` |
| Windows | `C:\opt\data{appId}\config-cache` |

缓存文件名格式是 `{appId}+{cluster}+{namespace}.json`（.NET 客户端用的是 JSON 格式，Java 客户端是 `.properties`）。

**这就带来了一个很实用的能力：服务端完全不可用时，只要本地有缓存，应用依然能正常启动并读到上次的配置。**

在.NET 客户端里，这个目录由 `ApolloOptions.LocalCacheDir` 控制：

```ruby
代码解读复制代码// 默认根据 AppId 推导：Linux 下是 /opt/data/{appId}，Windows 下是 C:\opt\data{appId}
// 之后由客户端追加 "config-cache" 子目录，最终落在：
//   /opt/data/{appId}/config-cache/{appId}+{cluster}+{namespace}.json
```

也有一个"本地开发模式"：把 `Env` 设为 `Local`，客户端就只读本地文件、不连服务端。适合在飞机上、高铁上开发。

```
代码解读复制代码var options = new ApolloOptions
{
    AppId = "order-service",
    Env = Env.Local          // 只读本地缓存文件，不请求服务端
};
```

### 3.5 灰度发布的三个维度

灰度发布是 Apollo 相比 Consul KV 这类方案的核心优势。它支持三个维度：

**维度一：按 IP。** 最基本的粒度，直接指定哪些机器实例生效。Portal 上会列出当前正在使用该配置的实例供你勾选，也可以手动输入 IP。

**维度二：按标签（Label）。** 从 2.0.0 开始支持。在 K8s 这类实例 IP 不固定的场景下很有用——客户端启动时带上自己的标签，灰度规则按标签匹配即可。

**维度三：按配置项。** 灰度版本可以只改动某几个配置项，其他配置项沿用主版本的值。

灰度的完整流程：

```markdown
代码解读复制代码1. 创建灰度        →  在 Namespace 上点「创建灰度」，生成灰度版本
2. 配置灰度项      →  对指定的配置项填入灰度值，其余保持主版本的值
3. 配置灰度规则    →  在「灰度规则」页添加 IP 或 Label 规则
4. 灰度发布        →  点「灰度发布」，只有命中规则的实例生效
5. 观察            →  在「实例列表」页看各实例实际生效的版本
6. 全量发布 / 放弃灰度
```

有一点要记住： **规则改完立即生效，但配置项的改动需要再点一次"灰度发布"才生效。** 这两者的时机不同，容易搞混。

> 💡 金句：灰度发布把"改配置"这件事的风险从 **全局** 降到了 **局部**——但它也把流程变长了：多一步规则配置，多一步灰度发布，多一份要盯的实例列表。

### 3.6 配置项删除与回滚

**删除配置项：** 在 Portal 上把配置项删掉并发布，客户端下次拉取时就拿不到这个 key 了，业务代码会回落到默认值或自己处理 null。

有个细节：如果删的是某个 Namespace 里唯一的配置项，且这个 Namespace 是文件类型的，可能会连带影响 Namespace 本身。删之前先确认清楚。

**版本回滚：** 每次发布都产生一个 Release 版本，Portal 的「历史发布」页面能看到所有历史版本。回滚就是选一个历史版本重新发布——注意这是"再发布一次"，会生成一个新的 Release，而不是回滚数据库记录。

**审计日志：** 所有配置修改和发布操作都有记录，包含操作人、时间、变更内容。排查"这个配置谁改的"时，这是第一站。

---

## 四、Apollo 配置实例（.NET 客户端）

### 4.1 选哪个 NuGet 包

.NET 生态里跟 Apollo 相关的包有好几个，容易选错。先做个对照：

| 包名 | 版本 | 说明 |
| --- | --- | --- |
| `Com.Ctrip.Framework.Apollo` | 2.x | **官方核心包** ，核心类型在 `Com.Ctrip.Framework.Apollo` 命名空间下 |
| `Com.Ctrip.Framework.Apollo.Configuration` | 2.x | 与 `Microsoft.Extensions.Configuration` 集成，把 Apollo 接入 `IConfiguration` |
| `Com.Ctrip.Framework.Apollo.AspNetCoreHosting` | 2.x | ASP.NET Core 场景的 Host 扩展 |
| `Com.Ctrip.Framework.Apollo.ConfigAdapter.Yaml` | 2.x | YAML 格式的 Namespace 支持 |
| `apollo.net` | 1.0.1 | 早期.NET Framework 版本（`Framework.Apollo.Client.dll`），面向 net45 及以下 |

**新项目直接用 `Com.Ctrip.Framework.Apollo` + `Com.Ctrip.Framework.Apollo.Configuration` 这两个包就够了。**

```csharp
代码解读复制代码dotnet add package Com.Ctrip.Framework.Apollo
dotnet add package Com.Ctrip.Framework.Apollo.Configuration
```

### 4.2 读取配置：IConfig 与强类型读取

官方.NET 客户端的核心抽象是 `IConfig`，代表"一个 Namespace 的配置视图"。它的接口长这样：

```csharp
代码解读复制代码public interface IConfig
{
    bool TryGetProperty(string key, out string? value);
    IEnumerable<string> GetPropertyNames();
​
    // 委托签名：(IConfig sender, ConfigChangeEventArgs args)
    event ConfigChangeEvent ConfigChanged;
}
```

读取配置项靠的是一组扩展方法 `ConfigExtensions.GetProperty`，它为常见类型都准备了重载：

```arduino
代码解读复制代码using Com.Ctrip.Framework.Apollo;
​
// config 是一个 IConfig 实例
// 读字符串
string timeout = config.GetProperty("timeout", "3000");
​
// 读数值类型：客户端为常见类型提供了重载
int? retryCount = config.GetProperty("retry-count", 3);
bool? enableNewPricing = config.GetProperty("enable-new-pricing", false);
​
// 也可以用 TryGetProperty 区分"没有这个 key"和"值为空"
if (config.TryGetProperty("timeout", out var value))
{
    Console.WriteLine($"timeout = {value}");
}
```

`GetProperty` 的第二个参数是默认值。 **Apollo 客户端的设计是：配置项缺失时返回你给的默认值，而不是抛异常。** 这和 Spring 的 `@Value` 行为不一样，需要注意。

**强类型读取。** `IConfig` 本身是字符串字典，拿到一个配置对象有两种方式：

**方式一：用 `IConfiguration` 的绑定能力。** 这也是最推荐的方式——把 Apollo 接到 `IConfiguration` 之后，直接用 `Microsoft.Extensions.Configuration.Binder` 绑定：

```csharp
代码解读复制代码using Microsoft.Extensions.Configuration;
​
// 假设 Apollo 里配了 order.timeout = 3000
// 且用 AddNamespace("order") 把这个 Namespace 挂到了 order: 前缀下
var options = configuration.GetSection("order").Get<OrderOptions>()
                ?? new OrderOptions();
​
public sealed class OrderOptions
{
    public int Timeout { get; set; } = 3000;
    public int RetryCount { get; set; } = 3;
    public bool EnableNewPricing { get; set; }
}
```

**方式二：JSON 格式的 Namespace 整体反序列化。** 如果一个 Namespace 用 JSON 格式存储，取回来直接反序列化：

```
代码解读复制代码using System.Text.Json;
​
var json = config.GetProperty("content", "{}");
var options = JsonSerializer.Deserialize<OrderOptions>(json) ?? new OrderOptions();
```

**方式三：直接拿 `IConfig` 对象。** 如果你需要绕过 `IConfiguration` 直接操作（比如在非 ASP.NET Core 的应用里），可以通过 `ConfigRepositoryFactory` 拿到 `IConfig`：

```
代码解读复制代码using Com.Ctrip.Framework.Apollo;
using Com.Ctrip.Framework.Apollo.Internals;
using Com.Ctrip.Framework.Apollo.Util.Http;
​
// ① 客户端选项：AppId、MetaServer 是必填项
var options = new ApolloOptions
{
    AppId = "order-service",
    MetaServer = "http://localhost:8080"
};
​
// ② 构造工厂，取出目标 Namespace 的配置仓储
using var httpUtil = new HttpUtil(options);
using var factory = new ConfigRepositoryFactory(options, httpUtil);
var repository = factory.GetConfigRepository("application");
​
// ③ 包成 IConfig
var config = new DefaultConfig("application", repository);
await config.Initialize();
​
// ④ 读配置
string timeout = config.GetProperty("timeout", "3000");
int? retryCount = config.GetProperty("retry-count", 3);
bool? enableNewPricing = config.GetProperty("enable-new-pricing", false);
```

这里要说清楚一个容易踩的坑： **官方新版 SDK（`Com.Ctrip.Framework.Apollo` 2.x）把 `ApolloConfigurationManager` 标记成了 `[Obsolete]`，并且是 error 级别的**——直接写 `ApolloConfigurationManager.GetConfig("application")` 编译会报错（CS0619），提示"后续版本可能删除，推荐使用 Microsoft.Extensions.Configuration.IConfiguration"。

社区里流传的很多 `ConfigService.GetConfig(appId, namespace)` 写法来自 Java 客户端或早期的.NET 版本（`apollo.net` 包里的 `Framework.Apollo.Client.dll`），抄到新版.NET SDK 上同样编译不过。

所以结论很明确： **2.10.0 及之后的版本，`IConfiguration` 是官方推荐的主路径；需要直接用 `IConfig` 时，走 `ConfigRepositoryFactory` 这条路。**

### 4.3 监听配置变更

`IConfig` 上有 `ConfigChanged` 事件，配置变更时触发。参数是 `ConfigChangeEventArgs`，它带着本次变更的 key 集合和每个 key 的新旧值：

```csharp
代码解读复制代码config.ConfigChanged += (sender, args) =>
{
    // args.ChangedKeys 是本次变更的 key 集合
    foreach (var key in args.ChangedKeys)
    {
        var change = args.GetChange(key);
        Console.WriteLine(
            $"key={change.PropertyName}, " +
            $"old={change.OldValue}, new={change.NewValue}, " +
            $"type={change.ChangeType}");   // Added / Modified / Deleted
    }
};
```

`PropertyChangeType` 枚举有三个值：`Added`、`Modified`、`Deleted`。删除配置项时触发的是 `Deleted`，这时候 `NewValue` 是 null。

**更底层还有一层监听点：仓储层。** `IConfigRepository` 上有 `AddChangeListener(IRepositoryChangeListener listener)`，回调签名是：

```csharp
代码解读复制代码using Com.Ctrip.Framework.Apollo.Core.Utils;
using Com.Ctrip.Framework.Apollo.Internals;
​
public sealed class OrderConfigListener : IRepositoryChangeListener
{
    public void OnRepositoryChange(string namespaceName, Properties newProperties)
    {
        // namespaceName 是发生变更的 Namespace
        // newProperties 是变更后的全量配置
        Console.WriteLine($"{namespaceName} 有配置变更，共 {newProperties.GetPropertyNames().Count} 项");
    }
}
​
// 注册
repository.AddChangeListener(new OrderConfigListener());
```

这一层拿到的是"某个 Namespace 的全量配置"，适合需要在仓储层做统一处理的场景（比如缓存刷新、埋点上报）。日常业务代码用 `IConfig.ConfigChanged` 就够了。

**在 ASP.NET Core 里更推荐用 `IOptionsMonitor`。** 它内置了对 `IConfiguration` 变更的感知（`IOptionsMonitor<T>` 本身就会在配置变更时重新绑定），比手动订阅事件省事：

```csharp
代码解读复制代码public sealed class OrderOptions
{
    public const string SectionName = "Order";
​
    public int Timeout { get; set; } = 3000;
    public string ConnectionString { get; set; } = "";
}
```
```csharp
代码解读复制代码public sealed class PricingService
{
    // IOptionsMonitor 会在配置变更时自动提供新的实例
    private readonly IOptionsMonitor<OrderOptions> _options;

    public PricingService(IOptionsMonitor<OrderOptions> options) => _options = options;

    public int CurrentTimeout => _options.CurrentValue.Timeout;
}
```

### 4.4 接入 ASP.NET Core 的 IConfiguration

这是把 Apollo 接进.NET 应用的标准做法。三步。

**第一步：加配置节。**

```json
代码解读复制代码{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "Apollo": {
    "AppId": "order-service",
    "MetaServer": "http://localhost:8080",
    "Env": "DEV",
    "Cluster": "default"
  }
}
```

各字段对应 `ApolloOptions` 的属性：

| 配置键 | 对应属性 | 说明 |
| --- | --- | --- |
| `AppId` | `AppId` | 必须与 Portal 上的 AppId 一致 |
| `MetaServer` | `MetaServer` | MetaServer 地址，多个用逗号分隔 |
| `Env` | `Env` | 环境，默认 `DEV` |
| `Cluster` | `Cluster` | 集群名，默认 `default` |
| `LocalCacheDir` | `LocalCacheDir` | 本地缓存目录，不设则按 AppId 推导 |

**第二步：在 `Program.cs` 里加 Apollo 配置源。**

```
代码解读复制代码using Com.Ctrip.Framework.Apollo;
using Com.Ctrip.Framework.Apollo.Enums;
​
var builder = WebApplication.CreateBuilder(args);
​
// 把 Apollo 作为 IConfiguration 的一个数据源接进来
builder.Configuration
    .AddApollo(builder.Configuration.GetSection("Apollo"))
    .AddDefault()                                     // 加载 application Namespace（properties 格式）
    .AddNamespace("order", ConfigFileFormat.Json);    // 加载自定义 Namespace
​
var app = builder.Build();
​
app.Run();
```

这几个扩展方法的分工：

- `AddApollo(IConfiguration)`：从配置节读取 Apollo 连接信息（AppId、MetaServer 等）
- `AddDefault()`：加载默认的 `application` Namespace，格式默认 `Properties`
- `AddNamespace(name, format)`：加载指定的 Namespace
- `AddNamespace(name, sectionKey, format)`：加载指定 Namespace，并把它挂到 `IConfiguration` 的某个前缀下

**如果只想用默认的 application Namespace，`AddDefault()` 就够了。**

**第三步：像用普通配置一样读。**

```
代码解读复制代码app.MapGet("/config/timeout", (IConfiguration configuration) =>
{
    // Apollo 里的配置，现在就是 IConfiguration 的一部分
    return Results.Ok(new
    {
        timeout = configuration["timeout"],
        retryCount = configuration["retry-count"]
    });
});
```

因为 Apollo 是挂在 `IConfiguration` 上的，`IConfiguration` 的所有能力——`GetSection`、`Get<T>`、`GetReloadToken()`——都能用。

> 💡 金句：把 Apollo 接到 `IConfiguration` 上，最大的好处不是"少写几行代码"，而是 **你现有的 DI、Options、AOP、健康检查全都不用改**——配置中心成了基础设施，而不是又一个需要特殊对待的东西。

### 4.5 完整示例：订单服务读数据库连接串和超时时间

把上面的东西串起来，做一个完整的小例子。

**appsettings.json：**

```json
代码解读复制代码{
  "Apollo": {
    "AppId": "order-service",
    "MetaServer": "http://localhost:8080",
    "Env": "DEV"
  },
  "AllowedHosts": "*"
}
```

**Program.cs：**

```csharp
代码解读复制代码using Com.Ctrip.Framework.Apollo;
using Com.Ctrip.Framework.Apollo.Enums;
using Microsoft.Extensions.Options;
using OrderService.Options;
​
var builder = WebApplication.CreateBuilder(args);
​
// ① 接入 Apollo
builder.Configuration
    .AddApollo(builder.Configuration.GetSection("Apollo"))
    .AddDefault();
​
// ② 强类型绑定：用 Options 模式接收
builder.Services
    .AddOptions<OrderOptions>()
    .Bind(builder.Configuration.GetSection(OrderOptions.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();
​
var app = builder.Build();
​
// ③ 暴露一个查看当前配置的接口，方便验证推送是否生效
app.MapGet("/config", (IOptionsMonitor<OrderOptions> options) =>
{
    var value = options.CurrentValue;
    return Results.Ok(new
    {
        value.TimeoutSeconds,
        value.MaxRetryCount,
        value.EnableNewPricing,
        // 连接串脱敏后返回，别把密码打到日志和接口上
        ConnectionString = MaskConnectionString(value.ConnectionString)
    });
});
​
app.Run();
​
static string MaskConnectionString(string connectionString)
{
    // 生产环境建议：连接串根本不要从 Apollo 明文取，或者用专门的密钥管理方案
    return connectionString.Contains("Password=")
        ? connectionString[..(connectionString.IndexOf("Password=", StringComparison.Ordinal))]
          + "Password=***"
        : connectionString;
}
```

**Options 类：**

```csharp
代码解读复制代码using System.ComponentModel.DataAnnotations;
​
namespace OrderService.Options;
​
public sealed class OrderOptions
{
    public const string SectionName = "Order";
​
    /// <summary>订单调用超时时间（秒）</summary>
    [Range(1, 300)]
    public int TimeoutSeconds { get; set; } = 30;
​
    /// <summary>最大重试次数</summary>
    [Range(0, 10)]
    public int MaxRetryCount { get; set; } = 3;
​
    /// <summary>是否启用新计价逻辑</summary>
    public bool EnableNewPricing { get; set; }
​
    /// <summary>数据库连接串</summary>
    [Required]
    public string ConnectionString { get; set; } = "";
}
```

**在 Portal 里配的内容** （`application` Namespace）：

| Key | Value |
| --- | --- |
| `Order:TimeoutSeconds` | `30` |
| `Order:MaxRetryCount` | `3` |
| `Order:EnableNewPricing` | `false` |
| `Order:ConnectionString` | `Server=10.0.0.9;Database=OrderDb;Password=xxx` |

注意 `Order:` 这个前缀——`AddDefault()` 加载的 `application` Namespace 是平铺在 `IConfiguration` 根节点上的，所以配置项本身就要带 `Order:` 前缀才能被 `GetSection("Order")` 找到。

**消费配置的业务代码：**

```csharp
代码解读复制代码using Microsoft.Extensions.Options;
using OrderService.Options;
​
public sealed class OrderClient
{
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly IOptionsMonitor<OrderOptions> _options;
​
    public OrderClient(HttpClientFactory factory, IOptionsMonitor<OrderOptions> options)
    {
        _httpClientFactory = factory;
        _options = options;
    }
​
    public async Task<string> GetOrderAsync(string orderId, CancellationToken ct)
    {
        // 每次都从 CurrentValue 读，配置变了自动用新值
        var timeout = TimeSpan.FromSeconds(_options.CurrentValue.TimeoutSeconds);
​
        var client = _httpClientFactory.CreateClient("order");
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(timeout);
​
        var response = await client.GetAsync($"/orders/{orderId}", cts.Token);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync(cts.Token);
    }
}
```

### 4.6 配置加密与敏感信息处理

**先说清楚一件事：Apollo 默认不加密。** 配置项的值在数据库里、在 Portal 界面上、在客户端内存里，都是明文。加密需要自己处理。

常见的几种做法，按推荐程度排：

**做法一：加密存储，客户端解密。** 在 Apollo 里存密文，业务代码启动时解密。

```
代码解读复制代码{
  "Order:ConnectionString": "ENC(base64:AES-256-GCM:3f8a...==)"
}
```
```
代码解读复制代码using System.Security.Cryptography;
using System.Text;
using Microsoft.Extensions.Configuration;
​
public sealed class ConfigDecryptor
{
    private const string Prefix = "ENC(";
​
    private readonly IConfiguration _configuration;
    private readonly byte[] _key;
​
    // 密钥从环境变量或 K8s Secret 注入，不要放在 Apollo 里
    public ConfigDecryptor(IConfiguration configuration, byte[] key)
    {
        _configuration = configuration;
        _key = key;
    }
​
    public string GetDecrypted(string key)
    {
        var raw = _configuration[key];
        if (raw is null || !raw.StartsWith(Prefix, StringComparison.Ordinal))
        {
            return raw ?? "";
        }
​
        // 密文格式：base64(nonce ‖ ciphertext ‖ tag)
        var payload = Convert.FromBase64String(raw[Prefix.Length..^1]);
        var nonce = payload[..12];
        var tag = payload[^16..];
        var cipher = payload[12..^16];
​
        var plain = new byte[cipher.Length];
        using var aes = new AesGcm(_key, tag.Length);
        aes.Decrypt(nonce, cipher, tag, plain);
​
        return Encoding.UTF8.GetString(plain);
    }
}
```

密钥本身不要放在 Apollo 里（那等于把保险箱钥匙放在保险箱里），放在环境变量、K8s Secret 或者专门的 KMS 里。

**做法二：密码不进配置中心。** 数据库密码这类信息，改用连接字符串托管服务（Azure Key Vault、AWS Secrets Manager、HashiCorp Vault），Apollo 里只放一个 Secret 的引用地址。

**做法三：接入 Open API 做自定义校验。** Apollo 提供完整的开放 API，应用方可以把自己的校验逻辑接进来——比如 DAL 类系统要求"保存前必须校验数据库连通性"，就可以通过 Open API 实现，而不是让用户手填。

**几条实操建议：**

- 数据库密码这类信息，优先考虑"根本不入配置中心"，用密钥管理服务
- 一定要存的话，用"加密存储 + 环境变量放密钥"的组合
- Apollo 的 ACL 只能控制"谁能读写这个 key"，控制不了"谁能看到这个 key 的值"——**有读权限的人就能看到明文**
- 审计日志能追溯"谁改的"，但不能追溯"谁看过的"

> 💡 金句： **配置中心的 ACL 管的是"能不能改"，不是"能不能看"——把密码放进去的那一刻，你就把密码的读权限一起发出去了。**

---

## 五、Apollo 多环境分布式部署

### 5.1 三种部署模式

多环境部署主要有三种思路，适用场景不同。

**模式一：独立集群模式。**

每个环境一套完整的 Apollo：独立的 Portal、AdminService、ConfigService、ConfigDB。

```
代码解读复制代码┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ DEV 环境      │  │ FAT 环境      │  │ PRO 环境      │
│ Portal:8070  │  │ Portal:8070  │  │ Portal:8070  │
│ Admin:8090   │  │ Admin:8090   │  │ Admin:8090   │
│ Config:8080  │  │ Config:8080  │  │ Config:8080  │
│ ConfigDB-Dev │  │ ConfigDB-Fat │  │ ConfigDB-Pro │
└──────────────┘  └──────────────┘  └──────────────┘
```

隔离得很干净，环境之间连 Portal 都是分开的。代价是： **没有跨环境对比**——你没法在一个界面上看 DEV 和 PRO 的配置差异，改一个值要改三遍。

**模式二：共享 Portal 模式（最常用）。**

一套 Portal 管理多个环境，每个环境有独立的 ConfigService、AdminService 和 ConfigDB。

```
代码解读复制代码                ┌─────────────────────────┐
               │  Portal（共享，一套）      │
               │  apollo.portal.envs      │
               │  = dev,fat,uat,pro      │
               └────┬────┬────┬──────────┘
                    │    │    │
       ┌────────────┘    │    └────────────┐
       ▼                 ▼                 ▼
  ┌─────────┐      ┌─────────┐       ┌─────────┐
  │ DEV     │      │ FAT     │       │ PRO     │
  │Config   │      │Config   │       │Config   │
  │Admin    │      │Admin    │       │Admin    │
  │ConfigDB │      │ConfigDB │       │ConfigDB │
  └─────────┘      └─────────┘       └─────────┘
```

Portal 里能看到所有环境，可以横向对比；每个环境的配置数据还是隔离的。这是绝大多数团队的选择。

**模式三：跨机房同步。**

有些场景需要跨机房同步配置——比如北京机房和上海机房各有一套完整的 Apollo，两边都要能改配置且保持一致。

**需要说清楚的是：Apollo 官方没有提供跨机房同步组件。** 社区有一些第三方的 Replicator 实现，但成熟度和适用性需要自行评估。

实践中的常见做法有两条：

| 做法 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 数据库层同步 | 主从复制 `ApolloConfigDB`，从库给从机房用 | 配置项内容一致 | `ReleaseMessage` 表的同步有延迟，从机房的推送会滞后；且两边的发布动作不互相感知 |
| 自建同步服务 | 订阅主库的 `ReleaseMessage` 表变更，把 Release 数据推送到从库 | 延迟可控，可做到秒级 | 需要自己开发和运维 |

如果你的场景只是"两边配置内容一致就够了"，数据库主从复制是最省事的。如果要求"发布动作也要一致"，那基本要自建同步服务了。

### 5.2 环境列表与地址配置

**第一步：配置 Portal 管理哪些环境。**

在 `ApolloPortalDB` 的 `ServerConfig` 表里配置 `apollo.portal.envs`：

```
代码解读复制代码apollo.portal.envs=dev,fat,uat,pro
```

几个要点：

- 默认值只有 `dev` 一个
- 多个环境用英文逗号分隔，大小写不敏感
- **改完必须重启 Portal 才生效**

**第二步：配置各环境的 MetaServer 地址。**

有四种方式，优先级从低到高：

| 方式 | 配置位置 | 优先级 |
| --- | --- | --- |
| 打包时写入 | `scripts/build.sh` 里的 `${env}_meta` 参数 | 最低 |
| 配置文件 | 安装包 `config/apollo-env.properties` | 低 |
| 运行时环境变量 | 系统环境变量 `DEV_META`、`FAT_META` 等 | 中 |
| 数据库 | `ApolloPortalDB.ServerConfig` 的 `apollo.portal.meta.servers` | **最高** |

推荐用数据库方式（1.6.0+ 支持），它可以通过 Portal 的"管理员工具 → 系统参数"在线修改：

```json
代码解读复制代码{
  "DEV": "http://1.1.1.1:8080",
  "FAT": "http://apollo.fat.xxx.com",
  "UAT": "http://apollo.uat.xxx.com",
  "PRO": "http://apollo.xxx.com"
}
```

`apollo-env.properties` 的写法是：

```
代码解读复制代码dev.meta=http://1.1.1.1:8080
fat.meta=http://apollo.fat.xxx.com
uat.meta=http://apollo.uat.xxx.com
pro.meta=http://apollo.xxx.com
```

**生产环境建议用域名而不是 IP。** 机器扩缩容会让 IP 列表变化，写死 IP 意味着每次扩缩容都要改配置。

**第三步：配置客户端的 MetaServer 地址。**

客户端通过 `apollo.meta` 指定，或者在.NET 客户端的 `appsettings.json` 里：

```json
代码解读复制代码{
  "Apollo": {
    "AppId": "order-service",
    "MetaServer": "http://apollo.pro.xxx.com",
    "Env": "PRO"
  }
}
```

### 5.3 数据库隔离

**这一节是本篇最需要强调的内容：环境隔离不只是逻辑上的区分，更应该落到物理上的数据库隔离。**

具体来说：

```sql
代码解读复制代码ApolloPortalDB          ← 生产环境一套即可，多环境共享
  ├─ ServerConfig（apollo.portal.envs、各环境 MetaServer 地址）
  ├─ Users / UserRole（用户和角色）
  ├─ App / AppNamespace（应用元数据）
  └─ ...

ApolloConfigDB-DEV      ← 每个环境一套
ApolloConfigDB-FAT
ApolloConfigDB-UAT
ApolloConfigDB-PRO
  ├─ App / Cluster / Namespace
  ├─ Item（配置项）
  ├─ Release（发布记录）
  └─ ReleaseMessage（变更消息）
```

**为什么 PortalDB 可以共享，ConfigDB 必须隔离？**

PortalDB 里存的是"应用有哪些、谁有权限、环境列表是什么"这类元数据，多环境共享反而方便——你在一个 Portal 里就能看到所有环境的应用。

而 ConfigDB 里存的是 **真正的配置内容** 。如果 PRO 和 FAT 共用一个 ConfigDB，会有两个后果：

- **配置串了** ：FAT 环境的操作可能改到 PRO 的配置。Apollo 的发布流程没有跨环境的隔离保护，这个风险是实打实的
- **权限边界失效** ：能改 FAT 的人，技术上就能改到 PRO 的同名配置项

> 💡 金句： **环境隔离不是靠"约定这是 FAT 的"来保证的，是靠"FAT 的配置物理上就存在 FAT 的库里"来保证的。** 逻辑隔离靠自觉，物理隔离才靠得住。

**实现上要注意的细节：**

`apollo-configservice` 和 `apollo-adminservice` 都要连 **对应环境** 的 ConfigDB：

```
代码解读复制代码# FAT 环境的 configservice / adminservice
spring.datasource.url=jdbc:mysql://mysql-fat:3306/ApolloConfigDB?useSSL=false&characterEncoding=utf8
spring.datasource.username=someuser
spring.datasource.password=somepwd
```

而 `apollo-portal` 连共享的 PortalDB：

```
代码解读复制代码spring.datasource.url=jdbc:mysql://mysql-common:3306/ApolloPortalDB?useSSL=false&characterEncoding=utf8
spring.datasource.username=someuser
spring.datasource.password=somepwd
```

**数据库用户名和密码后面不要有空格**——这个空格会导致连接失败，报错信息还很难懂。

### 5.4 高可用与生产部署建议

**ConfigService 多实例部署。** ConfigService 是无状态的，多起几个实例挂在负载均衡后面就行：

```
代码解读复制代码                    ┌──────────────┐
  客户端 ────────▶ │   SLB / LB    │
                   └───┬──────┬───┘
                       │      │
                  ┌────▼──┐ ┌─▼──────┐
                  │Config │ │Config  │
                  │  ①   │ │  ②    │
                  └────┬──┘ └─┬─────┘
                       │        │
                  ┌────▼────────▼────┐
                  │   ApolloConfigDB  │
                  └──────────────────┘
```

客户端拿到的是 MetaServer 返回的实例列表，自己做负载均衡。所以 ConfigService 扩缩容对客户端无感。

**AdminService 同样多实例部署。** 它也是无状态的。

**几个生产环境的建议：**

| 项目 | 建议 | 原因 |
| --- | --- | --- |
| ConfigService / AdminService 端口 | 不暴露到公网 | 客户端只需要访问 ConfigService，AdminService 只该被 Portal 调用。暴露出去等于把配置写权限开到公网 |
| 数据库密码 | 加密存储 | 至少做到不落明文在配置文件里 |
| Portal 认证 | 接入公司统一登录 | Quick Start 默认的 `apollo`/`admin` 账号只能用于本地体验 |
| ApolloConfigDB 备份 | 定期备份 | 这是配置的唯一存储，丢了配置就丢了 |
| 环境隔离 | 数据库层面物理隔离 | 见上一节 |
| Portal 访问控制 | 走内网或 VPN | Portal 是所有配置的入口 |

**关于访问控制的一点提醒：** ConfigService 的配置读取接口（`/configs/{appId}/{cluster}/{namespace}`）默认不带鉴权，任何能访问到这个端口的人都能拉取全部配置。生产环境要么通过网络策略限制访问来源，要么启用 Apollo 的访问控制能力。

---

## 六、小结 & 下期预告

这一篇把 Apollo 从架构到落地走了一遍，核心要点：

0. **Apollo 是"配置中心该有的样子"** ：多环境多集群、1 秒实时推送、灰度发布、版本回滚、发布审批、审计日志，全部内置。代价是要多运维 Portal、AdminService、ConfigService 三个组件和一个 MySQL。
1. **四大组成部分各司其职** ：ConfigService 读、AdminService 写、Portal 管人管配置、MetaServer 解决"客户端找谁"。读写分离是它能横向扩展的关键。
2. **推送链路是"数据库表当消息队列"** ：AdminService 写 `ReleaseMessage` 表，ConfigService 每秒扫表，唤醒长轮询的客户端，客户端再去拉配置。整条链路的延迟上限由 `apollo.message-scan.interval` 决定。
3. **选长轮询而非 WebSocket 是为多语言 SDK 服务的** ：标准 HTTP 好穿透、易实现、服务端无状态，代价是每个实例维持一条挂起连接。
4. **命名空间有四种类型** ，覆盖优先级分命名空间维度和集群维度两个方向看；关联（继承）类型是"公共默认值 + 应用按需覆盖"这个需求的答案。
5. **.NET 接入的主推路径是 `IConfig` + `IConfiguration` 绑定** ，配合 `IOptionsMonitor` 拿热更新；网上流传的 `ConfigService.GetConfig(appId, namespace)` 是 Java 或旧版.NET 的写法。
6. **多环境部署的关键是数据库物理隔离** ：PortalDB 可以共享，ConfigDB 必须每个环境一套。

**下一站：流量网关与高可用。**

配置这条线讲完了，接下来我们把视角从「应用内部」移到「流量入口」。第 11 篇讲 Nginx 作为流量网关的完整用法：为什么微服务架构下需要在最外层放一层 Nginx、它的核心特性与目录结构、配置语法逐条拆解、怎么反向代理到第 7-8 篇搭的 Ocelot 网关，以及怎么做负载均衡加网关集群。

第 12 篇则解决「机器挂了怎么办」：Nginx 的 master-worker 进程模型、Keepalived 双机热备的完整配置与故障切换演练，以及在更高并发场景下接一层 LVS 的判断标准。