# Control API

[English](control-api.md) | **简体中文**

[概览](../README.zh-CN.md) · [安装与设置](usage.zh-CN.md)

Control API 每次管理一个奖励运行或一个会话生成任务。仪表盘通过 HTTP 连接；前端是一个独立的项目。

<a name="contents"></a>

## 目录

- [启动 API](#start-the-api)：本地服务器或 [Docker](#docker)。
- [认证与服务器选项](#authentication-and-server-options)。
- [请求示例](#request-examples) 与[全部端点](#endpoints)。
- [运行控制](#run-control) 与[登录会话生成](#regenerate-sessions)。
- [配置](#configuration) 与[调度](#scheduling)。
- [仪表盘数据](#dashboard-data)、[实时事件](#live-events) 与[错误](#errors-and-limits)。

> [!NOTE]
> `rewardsMode=api` 选择奖励任务的执行方式。Control API 是独立的服务器，可与任一种奖励模式配合使用。

<a name="start-the-api"></a>

## 启动 API

完成[本地设置](usage.zh-CN.md#local-setup)，然后生成一个 token：

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

将 token 添加到 `.env`：

```dotenv
API_TOKEN=replace-with-generated-token
API_HOST=127.0.0.1
API_PORT=3010
```

启动服务器：

```bash
npm run api
```

- 本地 API 启动后等待请求；它不会启动奖励运行或调度器。
- `rewardsMode` 仍然选择 `browser` 或 `api` 任务。
- Nix：`bash scripts/nix/run.sh api`。
- 重新构建并启动：`npm run dev:api`。
- CLI 选项：`--host`、`--port`、`--token`；参见 `npm run api -- --help`。

<a name="docker"></a>

### Docker

编辑 `compose.yaml` 中现有的服务；保留其卷和 `env_file`。

```yaml
environment:
    API_MODE: 'true'
    API_TOKEN: '${API_TOKEN}'
    RUN_ON_START: 'false'
    CRON_SCHEDULE: ''
    # 仅启用你需要的写入能力：
    # API_ALLOW_CONFIG_WRITE: 'true'
    # API_ALLOW_SCHEDULE_WRITE: 'true'
ports:
    - '127.0.0.1:3010:3010'
```

```bash
docker compose up -d --build
```

- 宿主机仪表盘 URL：`http://127.0.0.1:3010`。
- 同一 Compose 网络中的仪表盘后端：`http://microsoft-rewards-script:3010`。
- 在仪表盘中配置相同的 token。
- Docker 在容器内监听 `0.0.0.0`；上面的端口映射只暴露宿主机的回环地址。
- 让 Compose 的 `stop_grace_period` 长于配置的 API 停止超时时间。
- `API_MODE` 不会禁用调度。仅手动运行时，请禁用任何已保存的调度计划。

<a name="authentication-and-server-options"></a>

## 认证与服务器选项

发送以下任一请求头：

```text
Authorization: Bearer YOUR_TOKEN
X-API-Key: YOUR_TOKEN
```

- 配置 token 后，它会保护所有应用端点。
- 远程/非回环绑定必须设置 token。
- 未设置 token 时，仅接受可信的回环主机和配置的本地来源。
- CORS 预检 `OPTIONS` 不需要 token。
- 浏览器 EventSource 仅可在 `/events` 上使用 `?token=`。
- 跨机器访问时请使用可信的 HTTPS 反向代理。

在 `.env` 或 Compose 中设置服务器选项，并重启/重新创建服务器。

| 变量                       | 默认值                                        | 用途                                         |
| -------------------------- | --------------------------------------------- | -------------------------------------------- |
| `API_HOST`                 | 本地 `127.0.0.1`；Docker `0.0.0.0`            | 监听地址。                                   |
| `API_PORT`                 | `3010`                                        | 监听端口，`1–65535`。                        |
| `API_TOKEN`                | 未设置                                        | 共享 token。                                 |
| `API_CORS_ORIGIN`          | 有 token 时 `*`；否则 `http://localhost:3000` | 允许的浏览器来源。                           |
| `API_LOG_BUFFER`           | `2000`                                        | 保留的日志条目数。                           |
| `API_RUN_HISTORY`          | `20`                                          | 保留的已完成运行摘要数。                     |
| `API_STOP_TIMEOUT_MS`      | `15000`                                       | 强制退出前的优雅停止时间预算。               |
| `API_DIAGNOSTICS_DIR`      | 项目 `diagnostics/`                           | 诊断目录。                                   |
| `API_ALLOW_CONFIG_WRITE`   | `false`                                       | 配置写入和默认值同步。                       |
| `API_ALLOW_SCHEDULE_WRITE` | `false`                                       | 调度写入；需要 Docker cron。                 |
| `API_ALLOW_CONFIG_REVEAL`  | `false`                                       | 返回未脱敏配置的读取；同时需要 token。       |
| `API_ALLOW_ENV_OVERRIDES`  | `false`                                       | 受支持的按任务环境变量覆盖。                 |
| `API_RUN_COMMAND`          | 未设置                                        | 高级：自定义 rewards 可执行文件。            |
| `API_RUN_ARGS`             | 未设置                                        | 高级：JSON 数组或用空白分隔的 rewards 参数。 |

- 正常启动使用编译后的 bot；自定义启动设置仅影响 rewards 运行。
- 环境中的 host/token 值优先于对应的 CLI 选项。
- 显式 CLI `--port` 优先于 `API_PORT`。

<a name="request-examples"></a>

## 请求示例

Bash、Git Bash 或 WSL：

```bash
API_URL='http://127.0.0.1:3010'
API_TOKEN='replace-with-your-api-token'

curl "$API_URL/health" -H "Authorization: Bearer $API_TOKEN"
curl "$API_URL/accounts" -H "Authorization: Bearer $API_TOKEN"
curl "$API_URL/status" -H "Authorization: Bearer $API_TOKEN"
```

PowerShell：

```powershell
$api = 'http://127.0.0.1:3010'
$headers = @{ Authorization = 'Bearer replace-with-your-api-token' }
Invoke-RestMethod "$api/health" -Headers $headers
Invoke-RestMethod "$api/start" -Method Post -Headers $headers -ContentType 'application/json' -Body '{}'
```

运行控制和重新生成请求会返回 **202 Accepted**。

- 检查 status/events 以确认完成。
- 如果响应丢失，请先检查 `/status`，再决定是否重复 start、restart 或 regenerate。
- 将未知或省略的响应字段视为未知；应容忍新增字段。

<a name="endpoints"></a>

## 端点

`GET /` 列出全部 **28 个方法/路径组合**。除非另有说明，JSON 读取返回 200；`/events` 以 SSE 流式返回，诊断下载返回文件。

<a name="monitoring"></a>

### 监控

| 方法 | 路径          | 返回内容                                                      |
| ---- | ------------- | ------------------------------------------------------------- |
| GET  | `/`           | 版本、认证要求和端点列表。                                    |
| GET  | `/health`     | 健康状态、进程状态和运行时间。                                |
| GET  | `/status`     | 进程状态、活动/已结束的运行以及 `lastExit`。                  |
| GET  | `/plan`       | 生效的执行计划和配置警告。                                    |
| GET  | `/points`     | 余额、已验证/未知的增量以及账号详情。                         |
| GET  | `/logs`       | 保留的日志和游标元数据。                                      |
| GET  | `/errors`     | 错误；默认也包括警告。                                        |
| GET  | `/history`    | 持久化的已完成运行摘要。                                      |
| GET  | `/accounts`   | 账号槽位、元数据和保留的统计信息。                            |
| GET  | `/events`     | 实时 SSE 状态、日志和退出事件。                               |
| POST | `/docker-log` | 内部 Docker 包装器日志摄入；返回 202 `{ "accepted": true }`。 |

| 读取选项                           | 默认值 / 行为                                      |
| ---------------------------------- | -------------------------------------------------- |
| `/logs?limit=200`                  | 最新的日志条目。                                   |
| `/logs?afterId=123&limit=200`      | 该日志 ID 之后的首批匹配条目。                     |
| `/logs?level=info`                 | 最低严重级别：`debug`、`info`、`warn` 或 `error`。 |
| `/errors?limit=100&warnings=false` | 排除警告。                                         |
| `/history?limit=10`                | 最多返回保留的历史上限条数。                       |
| `/events?replay=100`               | 在实时更新前重放最近的日志。                       |

日志分页时，从**最后一个返回的日志 ID**继续。`latestLogId` 表示整个缓冲区中的最新条目。

<a name="run-endpoints"></a>

### 运行端点

| 方法 | 路径        | 操作                       |
| ---- | ----------- | -------------------------- |
| POST | `/start`    | 启动一次奖励运行。         |
| POST | `/stop`     | 停止当前活动的任务。       |
| POST | `/restart`  | 停止并替换当前活动的运行。 |
| POST | `/shutdown` | 停止任务并关闭 API。       |

<a name="settings"></a>

### 设置

| 方法  | 路径           | 操作                                          |
| ----- | -------------- | --------------------------------------------- |
| GET   | `/config`      | 脱敏后的配置、修订版本和 ETag。               |
| GET   | `/config/diff` | 缺失的内置默认项。                            |
| POST  | `/config/sync` | 补充缺失的默认项；需要配置写入标志。          |
| PUT   | `/config`      | 替换配置，然后验证/填充默认项；需要写入标志。 |
| PATCH | `/config`      | 合并配置字段；需要写入标志。                  |
| GET   | `/schedule`    | 调度、后端和写入能力。                        |
| PUT   | `/schedule`    | 更新提供的调度字段；需要调度写入标志。        |
| PATCH | `/schedule`    | 更新提供的调度字段；需要调度写入标志。        |

<a name="sessions-and-diagnostics"></a>

### 会话与诊断

| 方法   | 路径                       | 操作                                            |
| ------ | -------------------------- | ----------------------------------------------- |
| GET    | `/sessions`                | 会话元数据，不包含 Cookie/token。               |
| POST   | `/sessions/regenerate`     | 仅登录任务；不执行奖励任务。                    |
| DELETE | `/sessions/:email`         | 删除该账号的桌面端/移动端会话；仅空闲时可调用。 |
| GET    | `/diagnostics`             | 可用的诊断捕获。                                |
| GET    | `/diagnostics/:name/:file` | 下载可用的诊断文件。                            |

诊断文件名：`screenshot.png`、`error.txt`、`metadata.json`、`dump.html`。

<a name="response-fields"></a>

### 响应字段

| 读取接口       | 顶层字段                                                                                                                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`            | `name`、`version`、`message`、`authRequired`、`stateless`、`endpoints`。                                                                                                                                                           |
| `/health`      | `ok`、`name`、`version`、`state`、`uptimeSec`、`authRequired`。                                                                                                                                                                    |
| `/status`      | `name`、`version`、`state`、`shuttingDown`、`runId`、`pid`、`startedAt`、`operation`、`command`、`lastExit`、`logCount`、`logBufferSize`、`latestLogId`、`run`。                                                                   |
| `/points`      | `state`、`operation`、`runId`、`running`、`live`、`startedAt`、`currentAccount`、`balance`、`collected`、`pointsKnown`、`completion`、`updatedAt`、`finished`、`totals`、`accountsTotal`、`accountsSeen`、`accounts`、`lastExit`。 |
| `/history`     | `runs`、`count`、`inMemoryOnly: false`。最近的运行排在最前。                                                                                                                                                                       |
| `/accounts`    | `accounts`、`count`。每个已配置的账号槽位对应一行。                                                                                                                                                                                |
| `/logs`        | `logs`、`latestLogId`、`count`。                                                                                                                                                                                                   |
| `/errors`      | `errors`、`accountErrors`、`count`；`accountErrors` 行包含 `email` 和 `error`。                                                                                                                                                    |
| `/sessions`    | `databaseExists`、`sessions`、`count`（平台行数）、`accounts`（不同账号）。                                                                                                                                                        |
| `/diagnostics` | `dir`、`count`、`entries`。                                                                                                                                                                                                        |

- 日志行包含 `id`、`ts`、`receivedAt`、`level`、`color`、`user`、`platform`、`title`、`message`、`source`、`parsed` 和 `raw`。结构化行还可能包含 `version`、`runId`、`consoleAllowed` 和 `data`。未解析的字段可以为 null；日志 ID 会随 API 重启而重新开始。
- 会话行包含 `email`、`platform`、`updatedAt`、`hasStorageState`、`hasFingerprint` 和 `cookieCount`。平台为 `desktop` 或 `mobile`；无法读取的 Cookie 数量为 null。
- 诊断行包含 `name`、`createdAt`、`hasScreenshot`、`hasHtml`、`hasError` 和 `error`（最多 2,000 个字符）。下载会返回文件字节。
- `/plan` 返回 `version`、`mode`、`enabledWorkers`、`appApiWorkers`、`unsupportedWorkers`、`browserRequirements`、`desktopProfile`、`pointClaims`、`edgeBrowsing`、`browserSearchApiReport`、`browserTaskOrder`、`globalTimeout`、`ignoredSettings`、`desktopSession`、`mobileSession`、`searchQuota`、`queryLocale`、`queryEngines`、`changesApply` 和 `configWarnings`。`browserRequirements` 包含 `desktop` 和 `mobile` 的原因数组。计划读取的是生效配置；已认证配额会在运行期间到达。
- `/docker-log` 仅接受受支持的、单行 Docker 包装器日志的 `{ "line": "..." }`。正常认证仍然适用。它只记录日志，不会启动运行。

<a name="run-control"></a>

## 运行控制

发送一个 JSON 对象。空请求体等同于 `{}`；未知的运行控制字段会返回 400。

| 字段                     | 可用于                     | 含义                                                         |
| ------------------------ | -------------------------- | ------------------------------------------------------------ |
| `accountIndex`           | Start、restart、regenerate | 一个已配置槽位；JSON 正整数。                                |
| `excludedAccountIndexes` | Start、restart、regenerate | 跳过已配置槽位；必须至少保留一个账号。                       |
| `args`                   | Start、restart             | `[]` 或 `["-dev"]`；其他标志会被拒绝。                       |
| `env`                    | Start、restart、regenerate | 受支持的 `CONFIG_*` / `ACCOUNT_N_*` 覆盖；需要允许覆盖标志。 |
| `force`                  | Stop、restart、shutdown    | 布尔值；默认 `false`。                                       |
| `runId`                  | Stop                       | 仅停止该任务；如果活动运行已变化则拒绝。                     |

- 槽位编号是 `ACCOUNT_N_*` 中的数字，包括不连续的编号。
- 在同一请求中使用 `accountIndex` 或 `excludedAccountIndexes` 之一。
- 覆盖值接受字符串、数字或布尔值；null 会被忽略。
- 任意进程环境键都会被拒绝。
- Restart 会在停止当前运行前验证替换选项。

| 成功的请求      | 响应字段                                                                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Start / restart | `started: true` / `restarted: true`、`selectedAccount`、`excludedAccounts`、`runId`、`pid`、`startedAt`、`operation`、`command`、`args`。 |
| Stop            | `stopping: true`、`force`；完成是异步的。                                                                                                 |
| Shutdown        | `shuttingDown: true`、`stoppingBot`；停止任务后 API 关闭。                                                                                |
| Regenerate      | `regenerating: true`、`platform`、`fresh`、`accounts`、`selectedAccount`、`excludedAccounts`，以及 start 返回的任务字段。                 |

选中的/被排除的账号行使用 `{ "index": 2, "email": "user@example.com" }`。没有选中单个槽位时，`selectedAccount` 为 null。

**启动所有账号：**

```bash
curl "$API_URL/start" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' -d '{}'
```

其他启动请求体：

```json
{ "accountIndex": 2 }
```

```json
{ "excludedAccountIndexes": [2, 4], "args": ["-dev"] }
```

**停止由启动响应标识的任务：**

```bash
curl "$API_URL/stop" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"runId":"RUN_ID_FROM_START","force":false}'
```

- 空闲时停止：409 `NOT_RUNNING`。
- 当前活动任务不同：409 `RUN_CHANGED`。
- 已有活动任务时启动：409 `ALREADY_RUNNING`。
- Restart 没有 `runId` 保护；它会替换当前的活动运行。

<a name="regenerate-sessions"></a>

## 重新生成会话

提前登录，不运行搜索、不领取积分，也不启动奖励 worker。

```bash
curl "$API_URL/sessions/regenerate" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' -d '{}'
```

| 字段                     | 默认值   | 选项                                            |
| ------------------------ | -------- | ----------------------------------------------- |
| `accountIndex`           | 所有账号 | 一个已配置槽位。                                |
| `excludedAccountIndexes` | `[]`     | 跳过已配置槽位；与 `accountIndex` 互斥。        |
| `platform`               | `"both"` | `"desktop"`、`"mobile"`、`"both"`。             |
| `fresh`                  | `true`   | 忽略已保存的 Cookie；`false` 允许复用兼容会话。 |
| `env`                    | 省略     | 受支持的覆盖项；需要允许覆盖标志。              |

一个账号的移动端会话：

```json
{ "accountIndex": 2, "platform": "mobile", "fresh": true }
```

1. 账号按顺序运行，先桌面端后移动端。
2. 关注 `/logs` 或 `/events`，以完成 Authenticator 批准/号码匹配。
3. 已验证的会话会被保存；每个浏览器随后关闭。
4. 任务退出；检查 `/status` 或 `exit` 获取结果。

- 全新登录不需要单独删除旧会话。
- 失败或取消的登录会保留现有的已保存会话。
- 浏览器的可见性由 `headless` 和宿主机环境决定。
- 无头/后台任务无法接受 stdin 邮箱验证码；需要时请使用[手动登录](usage.zh-CN.md#sign-in-without-reward-tasks)。
- 失败的会话会逐项报告；其余会话继续执行。
- 正常的分组以及账号/任务延迟不适用于此仅登录任务。
- 奖励任务和会话重新生成任务不能重叠。

**进度：** `/status.run.sessionGeneration.steps` 列出每个账号/平台的状态、时间戳和错误。状态包括：`pending`、`running`、`completed`、`failed`、`cancelled`。

`sessionGeneration` 还包含 `fresh`、`platforms` 和选中的 `accounts`。每个步骤包含 `email`、`platform`、`status`、`startedAt`、`endedAt` 和 `error`。历史记录保留相同的进度。

**取消：** 使用重新生成任务的 `runId` 调用 `POST /stop`；已保存的会话会保留。

**删除：** 空闲时调用 `DELETE /sessions/user%40example.com`。没有“全部删除”端点；不存在时返回 404 `SESSION_NOT_FOUND`。

删除成功时返回 `deleted: true`、`found: true`、`removed`（会话行）、`email` 和 `platforms`。

<a name="configuration"></a>

## 配置

启用 `API_ALLOW_CONFIG_WRITE=true` 才能写入设置。

1. 读取 `GET /config`。
2. 复制返回的 ETag，包括其中的引号。
3. 使用 `If-Match` 对配置对象执行 PATCH。
4. 检查返回的 `warnings`；更改会在下一次运行生效。

```bash
curl -i "$API_URL/config" -H "Authorization: Bearer $API_TOKEN"

curl "$API_URL/config" -X PATCH \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'If-Match: "REVISION_HASH_FROM_GET"' \
  -d '{"taskDelay":{"min":"30sec","max":"1min"}}'
```

| 行为                         | 详情                                                      |
| ---------------------------- | --------------------------------------------------------- |
| PATCH                        | 将提供的字段合并到已保存设置。                            |
| PUT                          | 在验证/填充默认值之前替换设置。                           |
| Secrets                      | `***REDACTED***` 会保留现有值；空字符串会清空字符串设置。 |
| Reveal                       | `?reveal=1` 仅在允许 reveal 且提供 token 时可用。         |
| Stale ETag                   | 412；重新加载后再保存。                                   |
| Concurrent validation change | 409；重新加载并重试。                                     |
| Validation warnings          | 无效字段可能回退；未知字段可能被移除。                    |
| Environment overrides        | 生效的 `CONFIG_*` 值仍然优先。                            |

**补充缺失的默认项：** 使用 `{}` 和可选的 `If-Match` 调用 `POST /config/sync`。已有值会保留；不会读取示例配置。

| 请求                  | 响应字段                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| GET `/config`         | `path`、`redacted`、`config`、`revision`；ETag 响应头与 `revision` 一致。                             |
| GET `/config/diff`    | `addedKeys`、`upToDate`。                                                                             |
| PUT / PATCH `/config` | `ok`、`path`、`via`、`appliesOnNextRun: true`、`warnings`、脱敏后的 `config`、`revision`；新的 ETag。 |
| POST `/config/sync`   | `addedKeys`、`patched`、`revision`、`appliesOnNextRun: true`；新的 ETag。                             |

`If-Match` 是可选的；提供返回的 ETag 可以防止过期写入。Sync 返回变化的键列表，不返回配置对象。配置负载字段记录在[设置参考](usage.zh-CN.md#settings-reference)中。

<a name="scheduling"></a>

## 调度

调度写入需要 **Docker cron** 和 `API_ALLOW_SCHEDULE_WRITE=true`。

```bash
curl "$API_URL/schedule" -X PATCH \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"enabled":true,"cron":"0 7 * * *","skipIfRunning":true,"excludedAccountIndexes":[]}'
```

| 字段                     | 含义                                                    |
| ------------------------ | ------------------------------------------------------- |
| `enabled`                | 布尔值；设为 `false` 可禁用。                           |
| `cron`                   | 五字段表达式；启用时必填。                              |
| `skipIfRunning`          | `true` 跳过重叠运行；`false` 在卡死进程超时时间内等待。 |
| `excludedAccountIndexes` | 要跳过的账号槽位。                                      |
| `timezone`               | 只读；请配置调度器的 `TZ`。                             |

- PUT 和 PATCH 都会更新提供的字段。
- 更改保存在 `config/schedule.json`；`SCHEDULE_FILE` 可以覆盖路径。
- 已保存的值优先于初始 `CRON_SCHEDULE`。
- `GET /schedule` 报告 `supported`、`backend` 和 `writable`。
- 不支持的后端：503 `SCHEDULER_UNAVAILABLE`；不会保存任何内容。
- 损坏的调度计划和 cron 安装失败会报告错误，同时保留现有的已保存设置。

调度读取返回 `enabled`、`cron`、`skipIfRunning`、`excludedAccountIndexes`、`updatedAt`、`timezone`、`source`（`env` 或 `override`）、`supported`、`backend` 和 `writable`。写入返回已保存的调度字段，其中 `source: "override"` 且 `writable: true`；`supported` 和 `backend` 属于读取响应的字段。

<a name="dashboard-data"></a>

## 仪表盘数据

<a name="process-and-finish-signals"></a>

### 进程与完成信号

| 字段           | 用途                                                          |
| -------------- | ------------------------------------------------------------- |
| `state`        | `idle`、`starting`、`running`、`stopping`；用于控制运行按钮。 |
| `runId`        | 活动任务 ID；退出后为 null。                                  |
| `run.runId`    | 当前显示的运行的 ID；退出后保留到下一次运行或 API 重启。      |
| `pid`          | 活动进程；退出后为 null。                                     |
| `operation`    | `rewards` 或 `session-regeneration`。                         |
| `lastExit`     | 已完成任务的 ID、结果和退出详情。                             |
| `run.finished` | 最终运行数据已可用。                                          |
| `shuttingDown` | 拒绝/禁用新的启动和重启。                                     |

1. 加载 `/status` 或 SSE 的 `hello` 快照。
2. 当 `state === "idle"` 且关闭状态为 false 时启用 Start。
3. 收到最终 `status` 且 `reason: "exit"` 时，匹配 `lastExit.runId`。
4. 下一个 `exit` 事件携带相同的已完成任务记录。
5. 重新连接时，使用当前快照恢复错过的完成事件。

账号结果：`completed`、`partial`、`skipped`、`failed`、`cancelled`。会话生成结果不包括 `skipped`。

| 运行结果      | 含义                               |
| ------------- | ---------------------------------- |
| `completed`   | 执行已结束，并报告活动已完成。     |
| `partial`     | 执行已结束；部分活动失败或未确认。 |
| `interrupted` | 执行未完成，即使进程退出码为 0。   |
| `cancelled`   | 运行被停止。                       |
| `failed`      | 运行器启动或会话重新生成失败。     |

- `run.executionComplete` 和 `lastExit.executionComplete` 将执行是否完成与活动结果区分开。
- 奖励运行需要出现 `RUN-END` 且所有预期账号都有最终结果，才算完成。
- 未完成的账号会变为 `failed` 或 `cancelled`；已完成的账号结果会保留。
- 已完成的奖励运行以 0 退出，包括 `partial`；被中断的执行仍然算失败。
- 会话重新生成在所有会话尝试都结束但部分失败时使用 `partial`；仍有未完成的尝试会使任务成为 `interrupted`。
- 历史记录包含 `executionComplete`；较旧的记录可能为 null 或缺少该字段。

<a name="run-and-account-fields"></a>

### 运行与账号字段

`/status.run` 包含：

| 字段                                                    | 含义                                                        |
| ------------------------------------------------------- | ----------------------------------------------------------- |
| `runId`、`operation`、`version`、`clusters`             | 当前显示的任务身份和观测到的运行器详情。                    |
| `accountsTotal`、`accountsSeen`、`accounts`             | 预期数量、观测到的数量以及按启动顺序排列的账号行。          |
| `status`、`finished`、`executionComplete`、`completion` | 当前/最终结果和任务细分。                                   |
| `collected`、`pointsKnown`、`totals`                    | 总体增量；`totals` 在运行器报告结果之前为 null。            |
| `live`                                                  | `currentAccount`、`currentBalance`、`gained`、`updatedAt`。 |
| `pendingDelay`                                          | null，或 `seconds`、`nextEmail`、`sinceTs`。                |
| `sessionGeneration`                                     | 奖励运行为 null；仅登录任务时为进度。                       |

`totals` 包含 `accountsProcessed`、`collected`、`pointsKnown`、`oldTotal`、`newTotal` 和 `runtimeMinutes`。`lastExit` / 历史记录中的 `exit` 包含 `runId`、`operation`、`code`、`signal`、`at`、`status`、`executionComplete` 和可选的 `error`。

| `/status.run.accounts[]` 中的账号字段                                            | 含义                                                                               |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `email`、`geoLocale`、`locale`、`cachedRegion`                                   | 账号身份和观测到的 locale。                                                        |
| `level`、`pointsProgress`、`pointsRemaining`、`lifetimeEarn`、`accountUpdatedAt` | 会员信息观测；不可用的值为 null。                                                  |
| `resetAt`、`resetAtSource`                                                       | 下一次重置时间，以及它来自服务还是估算。                                           |
| `endedAt`、`durationSeconds`、`status`、`success`、`error`                       | 账号执行情况；部分字段只会在达到相应里程碑后出现。                                 |
| `initialPoints`、`finalPoints`、`collectedPoints`、`pointsKnown`                 | 起始/最终余额和本次运行增量。                                                      |
| `live`                                                                           | 最新 `balance`、`gained`、`bySource`、`lastUpdateTs` 以及观测到的 `unattributed`。 |
| `earnable`、`appQuotaState`、`searchSummary`                                     | 搜索/App 配额池和本次搜索的运行结果。                                              |
| `activities`、`completion`                                                       | 最近的活动结果和分组任务结果。                                                     |
| `streaks`、`streakProtection`、`punchCards`、`edgeBrowsing`                      | 最新观测到的功能进度。                                                             |
| `attribution`                                                                    | 可选的内部积分归因映射；展示请使用 `live.bySource`。                               |

`/points.accounts[]` 提供 `email`、会员/重置字段、`collected`、`pointsKnown`、`balance`、`initialPoints`、`bySource`、`earnable`、`searchSummary`、`appQuotaState`、`streaks`、`streakProtection`、`punchCards`、`edgeBrowsing`、`status`、`done`、`success`、`error` 和 `completion`。在这里，顶层的 `live` 是布尔值，表示 `starting`/`running`；顶层的 `running` 也包括 `stopping`。

每条 `/history.runs[]` 记录包含 `runId`、`operation`、`sessionGeneration`、`startedAt`、`endedAt`、`exit`、`version`、`status`、`executionComplete`、`collected`、`pointsKnown`、`completion` 和 `accounts`。历史账号行保留 `email`、上述会员/重置和功能字段，以及 `status`、`durationSeconds`、`initialPoints`、`currentBalance`、`collected`、`pointsKnown`、`success`、`error`、`completion`、`bySource`、`unattributed`、`earnable`、`appQuotaState`、`searchSummary` 和 `activities`。

`/accounts.accounts[]` 包含 `index`、`email`、`geoLocale`、`langCode`、`hasRecoveryEmail`、`hasTotp`、`proxy`、会员/重置和功能观测，以及 `runs`、`totalCollected`、`pointsKnown`、`verifiedCollected`、`successStreak`、`lastRunAt`、`lastCollected`、`lastSuccess`、`lastError`、`lastCompletion` 和 `lastPointsBySource`。`proxy` 为 null，或包含脱敏的 `url`、`port` 和 `hasCredentials`。不会返回凭据。

<a name="task-breakdown"></a>

### 任务细分

| 活动 `category`  | 显示含义                             |
| ---------------- | ------------------------------------ |
| `completed`      | 已确认，或已完成/已激活的工作。      |
| `incomplete`     | 预期工作失败或仍未确认。             |
| `unavailable`    | 服务证据表明未提供、已锁定或不可用。 |
| `not-applicable` | 因配置、任务类型或平台而跳过。       |

活动 `status` 另外取值为 `confirmed`、`unconfirmed`、`skipped` 或 `failed`。

| 详情位置                                | 可用数据                     |
| --------------------------------------- | ---------------------------- |
| `/status.run.accounts[].completion`     | 当前/最终的账号细分。        |
| `/points.accounts[].completion`         | 与积分总额并列的同一份细分。 |
| `/history.runs[].accounts[].completion` | 已保存的细分。               |
| `/accounts.accounts[].lastCompletion`   | 最近一次奖励运行的细分。     |

Completion 列表：`completed`、`incomplete`、`unavailable`、`notApplicable`。在可用时，行会携带原因、标题/消息和积分证据。

每个 completion 包含 `counts`、四个详情列表、`accountReason`，以及每个列表的 `omitted` 数量。详情行包含 `activity`、`label`、`platform`（`desktop`、`mobile` 或 null）、`status`、`category`、`reason`、`message`、`pointsGained`、`pointsKnown`、`balanceBefore`、`balanceAfter`，以及可选的 `title`、`offerId`、`operationId`、`errorCode`、`activation`。最近的 `activities` 列表携带原始结果，包含 `kind`、`activity`、`category`、`ts`、`platform`、`summary` 和 `message`；其平台使用 `MAIN`、`DESKTOP` 或 `MOBILE`。

- 使用账号/运行的 `status` 作为完成徽章。
- 突出显示 `incomplete` 和 `accountReason`。
- 不可用/不适用导致的跳过不会让账号变成 partial。
- 后续确认会解决之前未完成的任务/优惠。
- 读取缺失/失败会保持 incomplete 或 unknown；它们不能证明不可用。
- 不会仅凭优惠缺失或 HTTP 403 推断地理位置原因。
- 列表有长度限制；请显示 `omitted` 数量。
- 计数只覆盖已观测到的工作，不代表 Microsoft 可能提供的全部优惠。
- 较旧的历史可能缺少详情；请处理 null/缺失的 completion 数据。

partial 账号的部分选中字段示例：

```json
{
    "status": "partial",
    "completion": {
        "counts": {
            "completed": 1,
            "incomplete": 1,
            "unavailable": 1,
            "notApplicable": 0
        },
        "incomplete": [
            {
                "activity": "search",
                "status": "unconfirmed",
                "category": "incomplete",
                "reason": "quota-incomplete",
                "pointsGained": null,
                "pointsKnown": false
            }
        ]
    }
}
```

**激活详情：** Visual Search、Edge 和 API Search Perk 可以包含 `activation.status`、`reason`、`attempted`、`offerId`、`message`、`acknowledged`、`verified`、`httpStatus` 和 `errorCode`。

激活状态：`activated`、`already-active`、`unavailable`、`unconfirmed`、`failed`。接受激活请求并不代表积分已经入账。

<a name="streaks"></a>

### 连续记录

`/status`、`/points`、`/accounts` 和 `/history` 中的账号对象都包含 `streaks`。每条观测包含 `partner`、`label`、`completedToday`、`completedDays`、`currentDay`、`totalDays`、`isEnabled`、`dailyPoints`、`activitiesCompleted`、`activitiesTotal`、`resetAt` 和 `updatedAt`。日期索引和奖励数组沿用服务的值。

显示历史完成情况前，请检查观测/重置时间戳。连续记录观测本身不会计入积分。较旧的记录可能缺少较新的字段。

`streakProtection` 为 null，或包含 `enabled`、`remainingDays`、`streakCounter` 和 `updatedAt`。剩余天数为零是有效的观测值，与保护是否启用无关。

<a name="punchcards"></a>

### 打卡任务

`/status.run.accounts[]`、`/points.accounts[]`、`/accounts.accounts[]` 和 `/history.runs[].accounts[]` 中的账号会暴露 `punchCards`。每个观测到的每周/活动卡片对应一行，并跨桌面端/移动端观测按 `offerId` 去重：

```json
{
    "punchCards": [
        {
            "offerId": "weekly_pcparent_example_punchcard",
            "title": "Weekly quest",
            "completedSteps": 6,
            "totalSteps": 8,
            "lockedSteps": 2,
            "pointsGained": null,
            "pointsAvailable": 100,
            "pointsKnown": false,
            "complete": false
        }
    ]
}
```

| 字段                           | 含义                                                                     |
| ------------------------------ | ------------------------------------------------------------------------ |
| `offerId`、`title`             | 服务卡片 ID 和标题；当标题缺失时使用 ID。                                |
| `completedSteps`、`totalSteps` | 已观测到的任务计数；不可用时为 null。                                    |
| `lockedSteps`                  | 观测到的未完成、锁定/禁用的步骤；没有完整步骤列表时为 null，完成时为 0。 |
| `pointsGained`                 | 最近一次明确的卡片积分进度，包括本次运行之前的进度；未暴露时为 null。    |
| `pointsAvailable`              | 广告的卡片奖励总额；未暴露时为 null。这不是剩余积分计算。                |
| `pointsKnown`                  | 服务是否暴露过 `pointsGained`；与广告奖励无关。                          |
| `complete`                     | 从服务观测到卡片完成，或所有已知步骤均已完成。                           |

- API 和浏览器模式都会报告发现、刷新后的步骤进度和最终完成情况，包括 `8/8`。
- 已完成的卡片会保留在运行快照/历史中。后续桌面端/移动端发现不会用较早的未完成快照替换已完成的卡片。
- 较晚缺失的字段会保留同一张卡片的较早观测值。进度观测不会向账号/运行总额增加积分；仅凭完成并不能证明积分已获得。
- 空数组表示没有观测到任何卡片。它不能区分“没有提供卡片”和“数据不可用”。较旧的历史返回 `[]`，除非它已经保存了卡片数据。
- `/accounts` 在存在时使用当前运行观测到的卡片，否则使用最近保存的卡片观测。`/history` 保留每次运行自己的快照，不会刷新 Microsoft 页面。

<a name="edge-browsing"></a>

### Edge 浏览

`edgeBrowsing` 在观测到之前为 null。它包含 `status`（`pending`、`running`、`complete`、`partial`、`skipped`、`failed`、`cancelled`）、`targetMinutes`、`serverIntervalMinutes`、`reportsCompleted`、`reportsTotal`、`reportsRemaining`、`scheduledMinutesCovered`、`nextReportInSeconds`、`estimatedRemainingMinutes`、`elapsedMinutes`、`accepted`、`duplicates`、`failed`、`waitingForBackground` 和 `updatedAt`。未知的时间/计数可以为 null。报告和 ETA 描述的是后台工作；已获得的积分请使用已验证的活动/账号字段。

<a name="points-and-history"></a>

### 积分与历史

| 字段            | 含义                                                        |
| --------------- | ----------------------------------------------------------- |
| `pointsKnown`   | 金额是否已经过验证。                                        |
| `pointsGained`  | 活动积分；请同时参考 `pointsKnown`。                        |
| `balanceBefore` | 活动前最后一次观测到的账号余额；不可用时为 null。           |
| `balanceAfter`  | 活动执行/验证期间观测到的余额；不可用时为 null。            |
| `bySource`      | 已验证并归因到活动的积分。                                  |
| `unattributed`  | 未验证来源的已观测增量。                                    |
| `earnable`      | 每个账号的 `mobile`、`browser`（桌面端）和 `app` 配额池。   |
| `appQuotaState` | `pending`、`available`、`unavailable`、`disabled` 或 null。 |
| `searchSummary` | 本次运行的搜索结果，包括可选的 `apiReport`。                |
| `resetAt`       | 账号级别的下一次重置时间（UTC），与是否存在连续记录无关。   |
| `resetAtSource` | `service`、`estimated` 或 null。                            |

`/history.runs[].accounts[]` 保留 `searchSummary`、`earnable`、`appQuotaState` 和最近 200 条 `activities`。活动和 completion 行包含可为 null 的 `balanceBefore` 和 `balanceAfter`，复用现有读取接口。余额差异可能包含并发或延迟到达的奖励，不能证明已归因的活动积分。缺失的历史观测无法重建。

当已知有效的浏览器时区时，即使没有连续记录，也会暴露账号的 `resetAt`。`resetAtSource: "service"` 使用未来的连续记录截止时间；`"estimated"` 使用下一个本地午夜作为显示回退值。两个来源都不可用时，这两个字段都为 null。

`/status`、`/points`、`/history` 和 `/accounts` 中的账号对象还会暴露数值字段 `level`、`pointsProgress`、`pointsRemaining`、`lifetimeEarn` 和 `accountUpdatedAt`。缺失的会员信息为 `null`；不完整的更新会保留此前观测到的值。等级读取自 Rewards 的 `levelInfo.activeLevel` 或页面会员数据，包括 `Level2`、`newLevel3` 和数值。`/accounts` 在运行期间使用实时会员、连续保护和 Edge 浏览观测；它的运行统计只统计历史中的奖励任务。会员进度描述当前等级周期，与今天的搜索配额和可消费积分余额相互独立。

- 未知的账号/运行总额为 **null**；被停止/崩溃的任务会单独保留最后一次观测到的余额。
- 活动事件可能带有兼容性字段 `pointsGained: 0` 和 `pointsKnown: false`；应显示为未知。
- 完成状态和已入账积分相互独立。
- 总体增量请使用账号总额；来源总额可能更早到达。
- 按操作 ID 对操作去重；进度日志不会再次增加积分。
- 广告积分、HTTP 成功和 `sessionBalanceDelta` 都不能证明新增入账。
- Read to Earn 的每次阅读日志描述的是聚合活动；不要重复计数。
- API Search Report 摘要可以包含 `apiReport`；传输成功也可能获得零积分。
- `/accounts` 暴露 `lastPointsBySource` 和 `lastCompletion`；较旧的记录可能返回 null。
- 如果任何保留的结果未知，历史 `totalCollected` 为 null；`verifiedCollected` 是已知的小计。
- 已完成的摘要保存在 `config/run-history.json`；实时状态/日志缓冲区在 API 重启时重置。
- 会话生成任务会在历史中保留进度，但不计入奖励统计。

运行级的 `completion` 聚合账号状态和活动类别；`detailsKnown` 表示完整的账号详情是否存在。

<a name="live-events"></a>

## 实时事件

```bash
curl -N "$API_URL/events?replay=100" \
  -H "Authorization: Bearer $API_TOKEN"
```

| 事件     | 客户端操作                                                          |
| -------- | ------------------------------------------------------------------- |
| `hello`  | 使用当前状态快照初始化。                                            |
| `log`    | 按数字日志 ID 追加/去重。                                           |
| `status` | 刷新进程/运行状态。                                                 |
| `exit`   | 匹配 `runId` 并完成该任务。                                         |
| `reset`  | 重新加载 `/status` 和 `/points`；日志游标已过期或属于较早的服务器。 |

- 使用 `Last-Event-ID: <last received ID>` 重新连接。
- 过期的游标会收到最近的重新播放，以及 `reset`。
- 浏览器 EventSource 可以使用 `/events?token=<encoded-token>`；fetch 客户端使用 Authorization 请求头。
- Version-2 领域类型：`activity`、`quota`、`balance`、`account-info`、`account`、`run`、`session`、`punchcard`。
- `account-info` 携带会员、重置和连续记录观测，但不会增加已入账积分。
- `punchcard` 携带上面的卡片字段；对应的 `status` 事件带有 `reason: "punchcard"`。
- 状态/积分请使用结构化字段；可读文本用于展示。
- 纯 `color` 值（例如 `green`、`yellow`、`red`）与控制台结果颜色一致。
- 常规跟踪事件可以在 `consoleAllowed: false` 时更新状态/积分。
- 普通用户输出请使用 `/logs?level=info`。
- 心跳每 15 秒到达一次；较慢的客户端可能会被断开。限制：50 条流。

<a name="errors-and-limits"></a>

## 错误与限制

| HTTP 状态 | 含义 / 操作                                       |
| --------- | ------------------------------------------------- |
| 400       | JSON、字段、游标、email 或路径无效；请修正请求。  |
| 401       | token 缺失或错误。                                |
| 403       | 缺少写入/覆盖能力，或本地来源不受信任。           |
| 404       | 路由、配置、会话或诊断不存在。                    |
| 405       | 设置路由不支持该方法。                            |
| 408       | 请求体读取超时。                                  |
| 409       | 运行冲突、删除活动会话或并发配置变更。            |
| 412       | 配置 ETag 过期；写入前请重新加载。                |
| 413       | 请求体超过 1,000,000 字节。                       |
| 422       | 配置验证失败。                                    |
| 500       | 内部失败或存储状态损坏；请检查代码/日志。         |
| 503       | 正在关闭、调度器/会话运行器不可用，或流容量已满。 |
