# Agent 与依赖套件的生命周期

## 运行规则

声明 `runtime.agent` 的套件由节点上的 Agent 协调整个 Compose 项目的启动与恢复。独立套件及用户自行部署的容器保留原有策略。

- 安装完成后的运行意图为 `disabled`。启用、停用先保存节点执行意图，操作失败不会丢失意图。
- 依赖项目的所有服务统一使用 `restart: "no"`，避免 Docker 在 Agent 就绪前自动恢复容器。Agent 在本机健康接口可用后开始检查，每 5 秒检查一次，项目失败按 5、10、20、40、60 秒退避。
- Agent 或 Master 临时离线不会停止已运行套件。Master 离线时，项目可按节点持久化意图恢复；不需要重新签发有效令牌。
- Agent 停止期间，套件的独立功能继续运行，依赖 Agent 的请求返回连接错误。Agent 恢复后，后续请求重新建立连接；不得自动重放无幂等保证的操作。
- 用户停用的项目保持停止。套件生命周期只能通过套件管理入口修改，通用 Compose、容器生命周期接口拒绝修改托管套件。

## 通信目录

默认宿主机 socket 是 `${VEYDECK_HOME}/run/agent/agent.sock`。套件只读挂载专用通信目录到 `/run/veydeck-agent-socket`，实际连接地址以 `runtime.json` 中的 `endpoint.socketPath` 为准。自定义 `VEYDECK_AGENT_SOCKET` 时，其父目录必须为专用通信目录，不得放入其他敏感文件。

绑定挂载使用长格式并设置 `bind.create_host_path: false`，目录由 Agent 创建。Agent 退出仅删除 socket，保留目录；容器因此可以看到重建后的 socket，不会挂住旧 socket 的 inode。

Agent 启动使用不跟随符号链接的类型检查，只清理确认失效的 socket。普通文件、目录、符号链接均明确报错并保留现场，禁止递归删除。

## 持久状态

alpha.4 使用全新生命周期模型，不提供历史版本的数据库、socket 路径或套件容器配置迁移。安装和验收使用全新初始化的环境。

Agent 的 `suite_lifecycle` 表仅保存项目运行意图、最近错误与更新时间。安装依赖套件时创建默认 `disabled` 的记录，套件项目删除后级联清理。运行时不会根据现有容器推断意图，也不会补建缺失的生命周期记录；登记不完整时报告错误。

启用、停用和后台恢复使用同一份节点持久化意图，不查询 Master 来恢复历史状态。`POST /api/v1/runtime/suites/state/report` 按活动会话校验节点归属，回报执行结果并同步 Master 展示和应用入口；状态变化立即回报，相同状态每 30 秒校准一次。Master 不另行执行恢复循环。

## 卸载保护

`veydeckctl uninstall`（包括完整卸载与 `--purge`）在停止服务前持有跨进程排他锁，联合检查 Agent 数据库登记、套件元数据及 Docker 容器挂载和标签。安装、启停、恢复等操作持有共享锁，卸载期间拒绝新变更。

有依赖时列出套件、实例、项目和容器并拒绝卸载。停用仍代表已安装依赖，必须先走套件卸载流程。元数据损坏或 Docker 不可查询时中断检查，不视为没有依赖。正常 stop/restart 不受卸载检查限制。可以先运行 `veydeckctl uninstall --check` 仅验证卸载条件，不停止服务或删除文件。

## 验证

```bash
cargo fmt
cargo clippy --all-targets --all-features -- -D warnings
cargo test -p veydeck-contracts agent_lifecycle
cargo test -p veydeck-ctl
cargo test -p veydeck-agent lifecycle
cargo test -p veydeck-agent socket_cleanup
```

真实 Docker 测试要求本机已有 `veydeck/packet:0.1.0-alpha.1` 镜像，临时目录使用独立绝对路径，不设置指向真实安装的 `VEYDECK_HOME`、`VEYDECK_DB_DIR` 或 `VEYDECK_AGENT_SOCKET`：

```bash
VEYDECK_DEV_HOME=/tmp/veydeck-lifecycle-e2e cargo test -p veydeck-agent real_packet_sdk_reconnects_after_socket_replacement -- --ignored --nocapture
```

测试创建独立 Compose 项目，验证真实 packet SDK 在同一客户端上完成“认证请求成功→Agent 不可用→socket 重建后认证请求成功”，并验证容器 ID、令牌不变、容器重启策略和持久停用行为。测试退出时清理自己的 Compose 项目，不删除其他套件及数据卷。

整机开机、Docker 守护进程重启和主控离线的完整验收，需要在明确授权的测试机维护窗口进行；不能用单纯服务 active 或 socket 存在替代端到端验证。
