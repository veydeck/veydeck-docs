# Veydeck 协议仿真套件设计规范

本文档定义 `veydeck.protocol-simulation` Compose 套件的当前实现。协议仿真的 UI、业务 API、规则、实例状态、审计事件和 PCAP 文件均由套件维护；Veydeck 平台只提供套件生命周期、入口代理、Agent Runtime 能力和统一操作日志。

## 1. 运行边界

| 边界 | 职责 |
| --- | --- |
| `veydeck` | 导入、安装、启停和卸载套件；代理 Web 入口；向套件后端注入实例级 Agent Runtime。 |
| `veydeck-suites` | 保存 `suite.yaml`、Compose 交付文件、固定镜像引用和套件变更记录。 |
| `protocol-simulation` API/UI | 管理规则、实例、审计日志与 PCAP；调用 Agent suite-runtime API。 |
| `protocol-simulation-engine` | 在独立 workload 容器内运行具体协议仿真，并向套件 API 上报结构化事件。 |
| `veydeck-agent` | 创建和清理受控 workload、发布命名端点、执行整工作负载 PCAP 取证。 |
| `veydeck-sim-rules` | 维护 YAML 规则、审计规则内容并生成签名 `.vprp` 规则包。 |

主控不解析规则包，不保存仿真规则、交互审计或 PCAP，也不保留 `/api/v1/simulation/*`、`sim_*` 表或 Agent 内置协议运行器。

## 2. 镜像与交付

| 镜像 | 源码 | 用途 |
| --- | --- | --- |
| `veydeck/protocol-simulation:<version>` | `crates/protocol-simulation` | 套件 API 与前端静态资源。 |
| `veydeck/protocol-simulation-engine:<version>` | `crates/protocol-simulation-engine` | Agent 按规则创建的 workload。 |

engine 镜像不是 Compose 常驻服务，必须列入 `suite.yaml.runtime.images`。Agent 只允许套件启动清单声明的额外镜像。套件版本、两个镜像版本和规则包版本相互独立。

协议仿真套件清单通过 `compatibility.platformContractVersion: 1` 声明所需平台运行契约。主控在导入时校验该值，并在安装时将其固化到套件实例，供 Veydeck 升级兼容性检查使用。

## 3. v1 协议能力目录

API 与 engine 通过 common crate 共享 `ProtocolId`、行为配置、端点描述、启动配置和运行时事件。`GET /api/capabilities` 返回 `schemaVersion: 1`、协议描述及以下特性：

- `multiEndpoint`
- `wholeWorkloadCapture`
- `guidedRuleEditor`
- `advancedJsonEditor`

当前能力目录包含 19 种协议：

| 协议 | 必需容器端点 | 已实现的基础服务与认证 |
| --- | --- | --- |
| HTTP | `main` · 80/TCP | 页面、Server Header、自定义路径响应；Basic 与表单认证、内存会话及合成管理页。 |
| Redis | `main` · 6379/TCP | RESP、PING、INFO、AUTH、合成键值与命令响应；按 `require_auth` 控制匿名访问。 |
| SMTP | `main` · 25/TCP | 欢迎语、EHLO、AUTH、STARTTLS 与有限邮件交互。 |
| POP3 | `main` · 110/TCP | 欢迎语、CAPA、USER/PASS、STLS 与合成邮件。 |
| IMAP | `main` · 143/TCP | 欢迎语、CAPABILITY、LOGIN、STARTTLS 与合成邮箱。 |
| SSH | `main` · 22/TCP | 使用 `russh` 完成加密密码及交互式认证，提供有限虚拟命令会话。 |
| FTP | `main` · 21/TCP | 欢迎语、FEAT、匿名或具名登录、显式 TLS 升级与合成交互。 |
| RDP | `main` · 3389/TCP | 内部实现 X.224 协商；仅支持 Standard RDP Security 协商，不提供完整登录。 |
| Telnet | `main` · 23/TCP | IAC 协商、登录提示、凭据校验与虚拟命令响应。 |
| MySQL | `main` · 3306/TCP | 版本握手、`mysql_native_password` / `caching_sha2_password`、主端口 TLS 升级与合成查询。 |
| PostgreSQL | `main` · 5432/TCP | 启动握手、密码 / SCRAM-SHA-256 认证、主端口 TLS 升级与合成查询。 |
| SMB | `main` · 445/TCP | SMB 2.0.2/2.1、NTLMv2、MIC 与会话签名，认证后访问固定只读合成共享。 |
| LDAP | `main` · 389/TCP | 匿名 RootDSE、具名 Simple Bind、StartTLS 与基准 DN 合成查询。 |
| DNS | `dns-tcp` · 53/TCP；`dns-udp` · 53/UDP | A 记录、TTL、`version.bind` / `id.server` CHAOS TXT 服务身份查询。 |
| MongoDB | `main` · 27017/TCP | BSON 命令、SCRAM-SHA-256、匿名发现、受认证保护的合成查询。 |
| Memcached | `main` · 11211/TCP | VERSION、STATS 与有限命令响应，不提供通用缓存存储。 |
| SNMP | `main` · 161/UDP | Community、系统信息、OID、v1/v2c GET / GETNEXT / GETBULK；不支持 SNMPv3。 |
| MQTT | `main` · 1883/TCP | CONNECT/CONNACK、匿名策略、具名凭据校验与心跳；不提供消息代理路由。 |
| VNC | `main` · 5900/TCP | RFB 3.7/3.8、VNC 挑战响应认证与静态虚拟画面；不连接真实桌面。 |

### 3.1 基础蜜罐规则

每种协议必须且仅提供一条官方基础规则，统一命名为 `<协议> 蜜罐服务`，分类为 `honeypot`。基础规则提供服务发现、协议交互和诱捕审计。CVE、弱配置等专项规则独立维护。

当前源码库存为 51 条官方规则，其中 19 条为基础蜜罐规则。规则库存与名称以实际导入的签名规则包为准，不使用库存数量作为格式版本。

基础服务按协议实际能力提供匿名发现或认证入口，不承诺所有协议均实现完整登录。SSH 不执行宿主机命令、不开放转发；SMB 只提供固定 `Public/README.txt` 合成只读共享，不接受 `shares` 宿主机共享配置；LDAP 不接受任意 `entries` 目录配置。RDP 不使用外部 RDP 库，不引入 IronRDP，行为为 `{}`，不接受旧 `flags` 或 `credentials`；TLS/NLA 请求返回协商失败。

### 3.2 TLS 与端口映射

以下协议另外提供可选 `tls` TCP 端点，`required: false`：

| 协议 | TLS 容器端口 |
| --- | --- |
| HTTP | 443 |
| SMTP | 465 |
| POP3 | 995 |
| IMAP | 993 |
| FTP | 990 |
| LDAP | 636 |
| MQTT | 8883 |
| Redis | 6380 |
| MongoDB | 27018 |

SMTP、POP3、IMAP、FTP、LDAP 还支持主端口的 TLS 升级；MySQL 与 PostgreSQL 在主端口进行协议内 TLS 协商，不额外声明 `tls` 端点。TLS 证书及 SSH 主机密钥由套件部署端生成并注入实例，不写入规则包。

DNS 继续保留。部署 UI 的主端口输入默认值为 `1053`，套件 API 内部生成相同主机端口的 `dns-tcp` 和 `dns-udp` 绑定。测试机的本地解析服务占用 53 端口不影响使用其他主机端口映射到容器 53；TCP 与 UDP 可以共用同一数值端口。其他协议也允许映射到非标准主机端口，容器端口保持能力目录定义。

## 4. 数据模型

套件私有 SQLite 位于套件数据卷，主要表如下：

| 表 | 说明 |
| --- | --- |
| `rules` | 导入规则和界面创建的自定义规则。 |
| `rule_packages` | 当前规则包的 manifest 摘要。 |
| `instances` | 实例、workload、状态和 PCAP 状态。 |
| `instance_endpoints` | 实例的命名端点、transport、主机端口和容器端口。 |
| `audit_logs` | engine 上报的结构化交互事件。 |

端口占用以 `(transport, host_port)` 判断；活动状态为 `deploying` 或 `running` 的实例保留端口。TCP 与 UDP 的同数值端口不冲突。

审计事件按实例保存，`event_id` 幂等。默认每个实例保留最新 10,000 条，可通过 `VEYDECK_SIM_AUDIT_MAX_PER_INSTANCE` 提高但不能降低基线。实例删除时级联删除端点与审计事件。

## 5. 套件 API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/health` | 健康检查。 |
| `GET` | `/api/capabilities` | 查询 v1 协议与端点能力目录。 |
| `GET/POST` | `/api/rules` | 查询或创建规则。 |
| `DELETE` | `/api/rules/{id}` | 删除自定义规则。 |
| `GET` | `/api/rule-package/current` | 查询当前规则包。 |
| `POST` | `/api/rule-package/import` | 导入并验签 `.vprp`。 |
| `GET` | `/api/instances` | 查询实例并与 Agent workload 状态校准。 |
| `POST` | `/api/instances/deploy` | 按规则与命名端点绑定部署实例。 |
| `POST` | `/api/instances/{id}/undeploy` | 下线并删除 workload。 |
| `POST` | `/api/instances/{id}/pcap/start` | 开启整实例 PCAP。 |
| `POST` | `/api/instances/{id}/pcap/stop` | 停止并保存 PCAP。 |
| `DELETE` | `/api/instances/{id}/pcap` | 删除 PCAP 或停止活动取证。 |
| `POST` | `/api/instances/{id}/pcap/download` | 下载当前实例 PCAP。 |
| `GET` | `/api/instances/{id}/audit-logs` | 分页查询实例审计。 |
| `POST` | `/internal/events` | engine 上报结构化事件。 |

部署请求使用内部端点绑定：

```json
{
  "ruleId": "sim-rule-507001",
  "endpointBindings": [
    { "endpointId": "dns-tcp", "hostPort": 1053 },
    { "endpointId": "dns-udp", "hostPort": 1053 }
  ]
}
```

API 必须拒绝未知、重复、缺失的必需端点以及无效端口。前端可以把同一业务服务的多个 transport 合并为一个输入，但不能删减提交给 API 的端点集合。

## 6. Workload 编排

套件后端不挂载 Docker Socket。它读取 `/run/veydeck-agent/runtime.json`，通过 Runtime SDK 使用 `workloads.manage` 和 `captures.manage`：

```text
POST   /api/v1/agent/suite-runtime/workloads
GET    /api/v1/agent/suite-runtime/workloads
GET    /api/v1/agent/suite-runtime/workloads/{workload_id}
DELETE /api/v1/agent/suite-runtime/workloads/{workload_id}
POST   /api/v1/agent/suite-runtime/workloads/{workload_id}/captures
POST   /api/v1/agent/suite-runtime/workloads/{workload_id}/captures/{capture_id}/finish
```

每个 `WorkloadPort` 包含 `endpointId`、`hostPort`、`containerPort` 和 `protocol`。Agent 校验端点 ID、transport/port 唯一性、宿主机端口占用和镜像白名单，然后创建带所有端点发布规则的容器。

Agent 为 workload 保存实例所有权和端点 labels。停用或卸载套件前，Agent 按 `suite_instance_id` 停止取证并删除孤立 workload。

## 7. Engine 启动与事件

Agent 将 `configJson` 注入 workload 的 `VEYDECK_WORKLOAD_CONFIG_JSON`。当前启动配置的 `schemaVersion` 为 `1`：

```json
{
  "schemaVersion": 1,
  "protocol": "dns",
  "ruleId": "sim-rule-507001",
  "ruleName": "DNS 蜜罐服务",
  "instanceId": "sim-...",
  "callbackUrl": "http://veydeck-protocol-simulation:8080/internal/events",
  "callbackToken": "...",
  "endpoints": [
    { "endpointId": "dns-tcp", "transport": "tcp", "hostPort": 1053, "containerPort": 53 },
    { "endpointId": "dns-udp", "transport": "udp", "hostPort": 1053, "containerPort": 53 }
  ],
  "behavior": {}
}
```

engine 按协议描述校验端点 ID、transport 和容器端口，再分别绑定 TCP listener 或 UDP socket。同一容器端口可同时绑定 TCP 与 UDP。DNS 使用 53/TCP 与 53/UDP 双端点，其中 TCP 报文带两字节长度前缀；SNMP 使用单个 161/UDP 端点。

运行时事件的 `schemaVersion` 为 `1`，包含 UUIDv7 `eventId`、`instanceId`、`endpointId`、事件类型、摘要、客户端地址、metadata、可选 payloadHex 和时间戳。套件 API 校验事件所属实例和端点后通过有界队列批量写入 SQLite。

### 7.1 结构化认证审计

`auth_attempt` 事件通过 `metadata.authentication` 保存认证关联与实际捕获的材料：

```json
{
  "authentication": {
    "sessionId": "<连接关联 ID>",
    "attemptId": "<认证尝试 ID>",
    "identity": "sensor",
    "mechanism": "password",
    "outcome": "rejected",
    "material": {
      "kind": "password",
      "password_hex": "77726f6e67"
    }
  }
}
```

`outcome` 为 `accepted` 或 `rejected`。`material` 可为空；未提交完整材料的扫描请求不能伪造密码。材料种类包括原始密码字节（Hex）、挑战与响应（Hex）、SCRAM 交换文本、公钥指纹与签名验证结果。密码属于二进制材料，只有严格 UTF-8 解码成功时才补充显示明文。

凭据和认证材料只写入该实例的结构化取证审计，不进入事件概要、普通运行日志或平台操作日志。具名凭据必须实际校验；允许匿名访问不代表接受已提交的错误凭据。认证成功只获得对应协议的有限合成服务能力。

## 8. 规则包与版本

规则包的归档、Protobuf、签名和版本策略见 [Veydeck 协议仿真规则包设计规范](./Veydeck协议仿真规则包设计规范.md) 与 [协议仿真套件与规则库兼容性契约](./Veydeck协议仿真套件与规则库兼容性契约.md)。

## 9. PCAP 与操作日志

PCAP 是工作负载级能力，一次抓包覆盖实例的全部公开端点。详细流程见 [Veydeck 协议仿真 PCAP 取证设计规范](./Veydeck交互式PCAP流量取证设计规范.md)。

规则创建/删除/导入、实例部署/下线、抓包生命周期和 PCAP 下载属于语义操作，套件后端通过 `operation-logs.write` 写入平台操作日志。查询、进度、内部 engine 事件和高频交互审计不进入平台操作日志。

## 10. 前端约束

- 前端通过 capability descriptors 渲染协议字段和规则详情，不得为非 HTTP 协议回退显示 HTTP Server Header 或 HTML。
- DNS、Memcached 统计项和 SNMP OID 使用结构化编辑或详情；认证方式、服务身份与材料类型按目标协议展示。
- 主端口保持单一输入，DNS 内部展开为 TCP/UDP 同端口绑定；支持可选 TLS 端点的协议可配置额外 TLS 主机端口。
- 实例列表按主机端口聚合 transport，例如 `1053/TCP/UDP`，不展示内部端点 ID。
- 审计从实例操作入口打开，只查询当前实例；实例下线后关联审计销毁。
- `auth_attempt` 且包含结构化认证数据时，语义概要作为可点击、可换行、可键盘操作的详情入口，不额外并排放置“认证详情”按钮。
- 认证详情在同一弹窗内切换为独立视图，不挤压审计表格。按身份、方式、结果、会话 ID、尝试 ID 和认证材料展示；材料默认可见，原始 JSON 按需展开。返回列表保留分页与滚动位置并恢复入口焦点；详情期间暂停新的自动刷新请求。
- 弹窗外壳可使用液态玻璃；审计正文、认证字段与材料区使用不透明的主题内容底色。浅色、深色与窄窗口下均须避免底层表格文字透入，长材料可换行并在内容区滚动。
- HTML 预览使用套件内受限 iframe，不依赖主控内置浏览器应用。

## 11. 验收基线

平台验收须覆盖签名规则包导入、基础蜜罐部署、协议客户端、认证审计、规则更新与篡改拒绝、平台操作日志、PCAP 下载和卸载清理。规则库存以当前规则包为准，基础规则覆盖全部 19 种协议。

服务识别使用 Nmap 7.94SVN，分别验证 19 种协议的 20 项端点（DNS 分 TCP/UDP）。仅接受主动探测或官方 NSE 结果；SMB 与 LDAP 使用官方 NSE 补充验证。

具名认证验收覆盖 HTTP、FTP、SMTP、POP3、IMAP、SSH、Telnet、PostgreSQL、MySQL、MongoDB、SMB、LDAP、MQTT、VNC。每种协议校验正确及错误凭据、认证状态和实际捕获的材料。Redis 的配置认证策略及其他协议的基础交互分别验证。

验收工具位于协议仿真仓库 `scripts/`。报告应记录引擎哈希、客户端版本、Nmap 版本及探针哈希、结构化事件和原始扫描输出。测试签名、报告、日志及 PCAP 不纳入版本控制。
