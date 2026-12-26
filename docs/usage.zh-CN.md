# 安装与使用

[English](usage.md) | **简体中文**

[概览](../README.zh-CN.md) · [Control API](control-api.zh-CN.md)

<a name="contents"></a>

## 目录

- [快速设置](#local-setup)：本地 Node.js、[Nix](#nix) 或 [Docker](#docker)。
- [账号设置与登录会话](#accounts-and-sessions)。
- [配置示例](#configuration-examples) 与[设置参考](#settings-reference)。
- [命令](#commands) 与[更新和故障排查](#updating-and-troubleshooting)。

<a name="local-setup"></a>

## 快速设置

1. 安装 **Node.js 24+**。
2. 解压源码 ZIP，或克隆项目：

```bash
git clone https://github.com/Young-ZJ66/Microsoft-Rewards-Script.git
cd Microsoft-Rewards-Script
```

3. 将 `env.example` 复制为 `.env` 并填写账号。
4. 安装依赖、Chromium 和编译后的运行时：

```bash
npm ci
npm run install:browser
npm run build
node dist/config/ConfigSync.js sync --patch
```

5. 编辑 `config.json`；如有需要，可参考[配置示例](#configuration-examples)。
6. 启动脚本：

```bash
npm start
```

- 配置同步会在缺少配置时创建配置，或补上缺失的默认项；已有值保持不变。
- 也可以手动把 `config.example.json` 重命名为 `config.json`。它只是一个模板，可以不存在。
- Linux 依赖安装：`npx patchright install --with-deps chromium`。
- 可见浏览器需要图形桌面。没有显示环境的 Linux 会以无头模式运行。

<a name="nix"></a>

### Nix

启用 Nix flakes，并在项目目录中运行命令。

1. 将 `env.example` 复制为 `.env` 并填写账号。
2. 保留现有的 `config.json`，或使用下方的[配置示例](#configuration-examples)。
3. 运行启动器；无需单独安装 Node.js。

| 命令                                                                    | 启动内容                       |
| ----------------------------------------------------------------------- | ------------------------------ |
| `bash scripts/nix/run.sh`                                               | Rewards 脚本，使用配置的模式。 |
| `bash scripts/nix/run.sh api`                                           | Control API。                  |
| `bash scripts/nix/run.sh manual-login user@example.com --platform both` | 交互式登录。                   |

启动器会安装锁定版本的依赖和 Chromium，然后执行构建。它在 Linux 上提供 Chromium 所需的系统库；macOS 使用本机运行时。

<a name="docker"></a>

## Docker

1. 将 `env.example` 复制为 `.env` 并填写账号。
2. 编辑 `compose.yaml` 中现有的服务。
3. 启动：

```bash
docker compose up -d --build
docker compose logs -f
```

| Compose `environment` 中的选项 | 示例               | 含义                                   |
| ------------------------------ | ------------------ | -------------------------------------- |
| `TZ`                           | `Europe/Amsterdam` | 调度器时区。                           |
| `CRON_SCHEDULE`                | `0 7 * * *`        | 每天 07:00 运行。                      |
| `RUN_ON_START`                 | `false`            | 容器启动时立即运行一次。               |
| `SKIP_RANDOM_SLEEP`            | `false`            | 为 `true` 时跳过计划运行前的随机延迟。 |
| `MIN_SLEEP_MINUTES`            | `5`（默认）        | 计划运行的最短延迟，单位为分钟。       |
| `MAX_SLEEP_MINUTES`            | `50`（默认）       | 计划运行的最长延迟，单位为分钟。       |
| `STUCK_PROCESS_TIMEOUT_HOURS`  | `8`（默认）        | 已存在进程的超时时间，单位为小时。     |
| `CONFIG_REWARDS_MODE`          | `browser`          | 奖励任务传输方式：`browser` 或 `api`。 |
| `API_MODE`                     | `true`             | 随调度器一起启用 Control API。         |
| `CONFIG_AUTO_SYNC`             | `true`             | 启动时补充缺失的配置默认项。           |

- Docker 在两种奖励模式下都以无头模式运行。
- 设置保存在**宿主机上的 `config/config.json`**。
- 首次启动时会根据内置默认值创建该文件。
- 如需复用本地配置，请在启动前将其放到 `config/config.json`。
- 请保留提供的 `config`、`sessions` 和 `diagnostics` 卷挂载。
- 已保存的调度计划会覆盖 `CRON_SCHEDULE`；参见 [API 调度](control-api.zh-CN.md#scheduling)。
- 如需仅通过 API 手动运行，请禁用已保存的调度计划，将 `RUN_ON_START=false`，并清空 `CRON_SCHEDULE`。

使用 [Docker API 配置](control-api.zh-CN.md#docker) 连接仪表盘。

<a name="accounts-and-sessions"></a>

## 账号与会话

在 `.env` 中为每个账号添加一个带编号的配置块：

```dotenv
ACCOUNT_1_EMAIL=user@example.com
# 无密码/Authenticator 登录时可省略密码。
#ACCOUNT_1_PASSWORD=your-password
ACCOUNT_1_LANG_CODE=en
ACCOUNT_1_GEO_LOCALE=NL

ACCOUNT_2_EMAIL=another@example.com
#ACCOUNT_2_PASSWORD=another-password
```

- 使用 `ACCOUNT_3_*`、`ACCOUNT_4_*` 等继续添加。
- 允许槽位编号不连续。
- 账号按槽位顺序选择；`clusters` 控制并发数。
- 请妥善保管 `.env` 和已保存的会话，不要公开。

<a name="account-options"></a>

### 账号选项

将 `N` 替换为账号槽位编号。

| 环境变量                             | 默认值  | 用途                                    |
| ------------------------------------ | ------- | --------------------------------------- |
| `ACCOUNT_N_EMAIL`                    | 必填    | Microsoft 账号邮箱。                    |
| `ACCOUNT_N_PASSWORD`                 | 空      | 密码；无密码登录时可省略。              |
| `ACCOUNT_N_TOTP_SECRET`              | 未设置  | 使用 Authenticator 时所需的 TOTP 密钥。 |
| `ACCOUNT_N_RECOVERY_EMAIL`           | 空      | 受支持的验证流程使用的恢复邮箱。        |
| `ACCOUNT_N_LANG_CODE`                | `en`    | 浏览器语言；例如 `nl`、`en`、`pt-BR`。  |
| `ACCOUNT_N_GEO_LOCALE`               | `auto`  | 账号国家/地区；例如 `NL`、`US`。        |
| `ACCOUNT_N_SAVE_FINGERPRINT_DESKTOP` | `true`  | 复用已保存的桌面浏览器身份。            |
| `ACCOUNT_N_SAVE_FINGERPRINT_MOBILE`  | `true`  | 复用已保存的移动浏览器身份。            |
| `ACCOUNT_N_PROXY_URL`                | 空      | 浏览器代理 URL。                        |
| `ACCOUNT_N_PROXY_PORT`               | `0`     | 需要时单独指定的代理端口。              |
| `ACCOUNT_N_PROXY_USERNAME`           | 空      | HTTP/HTTPS 代理用户名。                 |
| `ACCOUNT_N_PROXY_PASSWORD`           | 空      | HTTP/HTTPS 代理密码。                   |
| `ACCOUNT_N_PROXY_HTTP`               | `false` | 同时为受支持的 HTTP 请求使用代理。      |

- `auto` 会在 Microsoft 个人资料国家/地区可用后缓存它。
- 浏览器语言适用于新标签页、弹窗和手动会话；站点自身的语言设置可能优先。
- 查询语言单独处理：`useAccountLocale=true` 时，根据账号所在国家/地区推导。
- 浏览器提供奖励运行时的时区；Docker 调度使用 `TZ`。
- 支持 HTTP、HTTPS 以及无需认证的 SOCKS 代理。

<a name="sign-in-without-reward-tasks"></a>

### 仅登录，不执行奖励任务

**通过 API：** 为所有账号或单个账号槽位[重新生成会话](control-api.zh-CN.md#regenerate-sessions)。

**在图形桌面环境中：**

```bash
npm run manual-login -- user@example.com --platform both --fresh
```

1. 在每个浏览器中完成登录。
2. 等待已保存会话的提示。
3. 验证完成后浏览器会自动关闭。

| 选项                 | 行为                                    |
| -------------------- | --------------------------------------- |
| `--platform desktop` | 仅桌面端会话。                          |
| `--platform mobile`  | 仅移动端会话；`manual-login` 的默认值。 |
| `--platform both`    | 依次创建两种会话。                      |
| `--fresh`            | 登录时忽略已保存的 Cookie。             |

- 验证失败或取消操作会保留现有的已保存会话。
- 自动运行会复用兼容的会话，并在需要时重新登录。
- API 模式会在奖励任务开始前关闭浏览器。
- 后台 API/Docker 任务无法通过 stdin 提示输入邮箱验证码；遇到这种情况请使用手动登录。
- 删除会话前，请先停止正在运行的任务。

<a name="configuration-examples"></a>

## 配置示例

将下面列出的值复制到 `config.json` 中对应字段。保留其他设置以及嵌套对象中的同级字段。

对于新建的 `config.json`，下面的代码片段可以作为完整的起始文件。缺失的设置会使用内置默认值。

<a name="browser-sequential-sessions"></a>

### 浏览器模式，顺序会话

```json
{
    "rewardsMode": "browser",
    "headless": false,
    "clusters": 1,
    "searchSettings": {
        "parallelSearching": false,
        "maxSearchOnBingAttempts": 3
    }
}
```

<a name="api-sequential-sessions"></a>

### API 模式，顺序会话

```json
{
    "rewardsMode": "api",
    "headless": true,
    "clusters": 1,
    "searchSettings": {
        "parallelSearching": false,
        "maxSearchOnBingAttempts": 3
    }
}
```

<a name="activities-only"></a>

### 仅活动

禁用常规搜索、奖励搜索和 Explore 搜索 worker，同时禁用视觉搜索和可选的搜索实验。

```json
{
    "workers": {
        "doDailySet": true,
        "doClaimBonusPoints": true,
        "doMorePromotions": true,
        "doPunchCards": true,
        "doAppPromotions": true,
        "doDailyCheckIn": true,
        "doReadToEarn": true,
        "doDesktopSearch": false,
        "doMobileSearch": false,
        "doBonusSearches": false,
        "doActivateSearchPerk": false,
        "doVisualSearch": false
    },
    "activities": {
        "searchOnBing": false
    },
    "experimental": {
        "edgeBrowsing": false,
        "browserSearchApiReport": false
    }
}
```

<a name="longer-pauses"></a>

### 更长间隔

可与任一种奖励模式组合使用。

```json
{
    "accountDelay": { "min": "2min", "max": "5min" },
    "taskDelay": { "min": "30sec", "max": "1min" },
    "searchSettings": {
        "searchDelay": { "min": "45sec", "max": "90sec" },
        "readDelay": { "min": "30sec", "max": "1min" }
    }
}
```

<a name="settings-reference"></a>

## 设置参考

以下默认值来自内置配置。“环境变量”列中的变量可在 `.env` 或 Compose 的 `environment:` 中使用。

- 编辑 `config.json`；更改会在**下一次运行**生效。
- 时长可使用 `"30sec"` 这样的字符串，也可使用毫秒数值。
- 延迟的 `max` 必须不小于 `min`。
- 缺失或无效的设置会回退并记录警告；格式错误的 JSON 必须修复。

<a name="general"></a>

### 通用设置

| 设置                        | 默认值        | 用途                                      | 环境变量覆盖                                            |
| --------------------------- | ------------- | ----------------------------------------- | ------------------------------------------------------- |
| `rewardsMode`               | `"browser"`   | 使用渲染控件，或使用 `"api"` HTTP 任务。  | `CONFIG_REWARDS_MODE`                                   |
| `sessionPath`               | `"sessions"`  | 已保存会话的目录。                        | -                                                       |
| `headless`                  | `false`       | 隐藏浏览器窗口。                          | `CONFIG_HEADLESS`                                       |
| `clusters`                  | `1`           | 并发账号数；正整数。                      | `CONFIG_CLUSTERS`                                       |
| `accountDelay`              | `1min–3min`   | 顺序账号之间的间隔。                      | `CONFIG_ACCOUNT_DELAY_MIN` / `CONFIG_ACCOUNT_DELAY_MAX` |
| `taskDelay`                 | `15sec–30sec` | 单个奖励任务之间的间隔。                  | `CONFIG_TASK_DELAY_MIN` / `CONFIG_TASK_DELAY_MAX`       |
| `globalTimeout`             | `"30sec"`     | 浏览器操作和账号数据请求的时间预算。      | `CONFIG_GLOBAL_TIMEOUT`                                 |
| `ensureStreakProtection`    | `true`        | 启用可用的连续保护。                      | `CONFIG_ENSURE_STREAK_PROTECTION`                       |
| `autoClaimPunchcardRewards` | `false`       | 自动领取已完成打卡任务的奖励。            | `CONFIG_AUTO_CLAIM_PUNCHCARD_REWARDS`                   |
| `continueOnBotWarning`      | `false`       | 在 Microsoft 明确发出机器人警告后仍继续。 | `CONFIG_CONTINUE_ON_BOT_WARNING`                        |
| `skipNonPointTasks`         | `true`        | 跳过未显示积分的活动。                    | `CONFIG_SKIP_NON_POINT_TASKS`                           |
| `searchOnBingLocalQueries`  | `false`       | 使用内置的 Explore on Bing 查询。         | `CONFIG_SEARCH_ON_BING_LOCAL`                           |
| `debugLogs`                 | `false`       | 输出额外诊断信息。                        | `CONFIG_DEBUG_LOGS`                                     |
| `errorDiagnostics`          | `false`       | 保存可用的脱敏诊断信息。                  | `CONFIG_ERROR_DIAGNOSTICS`                              |

连续保护会在两种模式下对每个账号通过 API 检查一次。如果无法启用或验证连续保护（包括没有剩余保护天数的情况），脚本会记录警告并继续执行其他任务。

**任务节奏**

- 每个 Daily Set 项目都会单独等待一个 `taskDelay`。
- 该间隔同样适用于促销、打卡步骤和 App 任务。
- 失败的任务也会保留间隔；跳过的任务不会额外增加等待。
- 并行的桌面端/移动端任务各自保持独立的节奏。
- 将延迟上下限都设为 `0` 可禁用任务间隔。
- 搜索和文章阅读使用下方各自的延迟设置。

<a name="workers"></a>

### Workers

将以下字段设置在 `workers` 内。启用的 worker 会在账号支持该活动时运行。

| Worker                 | 默认值  | 活动                 | 环境变量覆盖                         |
| ---------------------- | ------- | -------------------- | ------------------------------------ |
| `doDailySet`           | `true`  | Daily Set 项目。     | `CONFIG_WORKER_DAILY_SET`            |
| `doMorePromotions`     | `true`  | 额外促销活动。       | `CONFIG_WORKER_MORE_PROMOTIONS`      |
| `doPunchCards`         | `true`  | 打卡任务步骤。       | `CONFIG_WORKER_PUNCH_CARDS`          |
| `doClaimBonusPoints`   | `true`  | 领取可用的奖励积分。 | `CONFIG_WORKER_CLAIM_BONUS_POINTS`   |
| `doAppPromotions`      | `true`  | App 平台促销。       | `CONFIG_WORKER_APP_PROMOTIONS`       |
| `doDailyCheckIn`       | `true`  | 每日签到。           | `CONFIG_WORKER_DAILY_CHECKIN`        |
| `doReadToEarn`         | `true`  | Read to Earn 文章。  | `CONFIG_WORKER_READ_TO_EARN`         |
| `doDesktopSearch`      | `true`  | 桌面搜索配额。       | `CONFIG_WORKER_DESKTOP_SEARCH`       |
| `doMobileSearch`       | `true`  | 移动搜索配额。       | `CONFIG_WORKER_MOBILE_SEARCH`        |
| `doBonusSearches`      | `false` | 奖励搜索优惠。       | `CONFIG_WORKER_BONUS_SEARCHES`       |
| `doActivateSearchPerk` | `true`  | 搜索特权激活。       | `CONFIG_WORKER_ACTIVATE_SEARCH_PERK` |
| `doVisualSearch`       | `false` | 视觉搜索连续活动。   | `CONFIG_WORKER_VISUAL_SEARCH`        |

每日签到在每个账号上会在 Read to Earn 之前运行一次。最新获取的连续记录/促销检查会跳过已完成的签到，包括重启后；完成状态会通过刷新后的状态或余额来验证。只有在已知正数的可领取总额时才会提交奖励积分领取。浏览器卡片会依次尝试浮出层（flyout）、`/earn` 和 `/dashboard` 回退路径；仍然存在歧义匹配的控件会保持不动。

在 `activities` 内：

| 设置           | 默认值 | 控制的内容             | 环境变量覆盖                     |
| -------------- | ------ | ---------------------- | -------------------------------- |
| `urlReward`    | `true` | URL 奖励活动。         | `CONFIG_ACTIVITY_URL_REWARD`     |
| `searchOnBing` | `true` | Explore on Bing 活动。 | `CONFIG_ACTIVITY_SEARCH_ON_BING` |

<a name="search-settings"></a>

### 搜索设置

将以下字段设置在 `searchSettings` 内。

| 设置                      | 默认值                                               | 用途                                                 | 环境变量覆盖                                                    |
| ------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| `parallelSearching`       | `true`                                               | 并行执行桌面端和移动端工作。                         | `CONFIG_SEARCH_PARALLEL`                                        |
| `searchDelay`             | `30sec–1min`                                         | 搜索之间的间隔。                                     | `CONFIG_SEARCH_DELAY_MIN` / `CONFIG_SEARCH_DELAY_MAX`           |
| `readDelay`               | `30sec–1min`                                         | 阅读文章时的暂停。                                   | `CONFIG_SEARCH_READ_DELAY_MIN` / `CONFIG_SEARCH_READ_DELAY_MAX` |
| `maxSearchOnBingAttempts` | `3`                                                  | 每个优惠的 Explore 搜索次数；正整数。                | `CONFIG_SEARCH_ON_BING_MAX_ATTEMPTS`                            |
| `maxBonusSearches`        | `110`                                                | 奖励搜索上限；`0` 表示禁用，最大为 `1000`。          | `CONFIG_SEARCH_MAX_BONUS_SEARCHES`                              |
| `runOnZeroPoints`         | `false`                                              | 没有剩余搜索积分时仍允许有限次数的搜索。             | `CONFIG_SEARCH_RUN_ON_ZERO_POINTS`                              |
| `clusterSearch`           | `true`                                               | 为每个主题添加相关的 Bing 建议。                     | `CONFIG_SEARCH_CLUSTER`                                         |
| `useAccountLocale`        | `true`                                               | 优先使用根据账号国家/地区推导的查询语言和国家/地区。 | `CONFIG_SEARCH_USE_ACCOUNT_LOCALE`                              |
| `queryEngines`            | `["google", "local", "wikipedia", "rss.googleNews"]` | 主题来源；至少一个。                                 | `CONFIG_SEARCH_QUERY_ENGINES`                                   |
| `scrollRandomResults`     | `false`                                              | 浏览器模式下可选地随机滚动结果页面。                 | `CONFIG_SEARCH_SCROLL_RANDOM`                                   |
| `clickRandomResults`      | `false`                                              | 浏览器模式下可选地访问搜索结果。                     | `CONFIG_SEARCH_CLICK_RANDOM`                                    |
| `searchResultVisitTime`   | `"10sec"`                                            | 可选的结果访问停留时间。                             | `CONFIG_SEARCH_VISIT_TIME`                                      |

**搜索行为**

- Explore 的预算会在浮出层、earn 和移动端流程之间共享；失败也会计入。
- 预算会在账号下一次运行时重置。
- 常规/奖励浏览器搜索每个查询最多允许提交五次。
- 浏览器积分检查每**四次搜索**执行一次，并在最后再检查一次。
- 崩溃的 Bing 标签页会在同一会话中替换。
- 可选的结果访问发生崩溃时，会关闭对应弹窗并记录警告。
- 浏览器点击使用 Ghostclick；滚动使用共享的鼠标滚轮流程。
- 同意提示会在操作控件之前处理；如果同意提示被阻止，该任务会保持未完成状态。

<a name="query-sources"></a>

### 查询来源

| 值                                    | 主题                                                |
| ------------------------------------- | --------------------------------------------------- |
| `google`                              | Google 趋势主题。                                   |
| `local`                               | 内置的[本地查询](../src/data/search-queries.json)。 |
| `wikipedia`                           | Wikipedia 主题来源。                                |
| `wikirandom`                          | 随机 Wikipedia 主题。                               |
| `hackernews`                          | Hacker News 主题。                                  |
| `reddit`                              | Reddit 主题。                                       |
| `rss`                                 | 区域 Google feed 和已配置的 RSS feed。              |
| `rss.googleTrends` / `rss.googleNews` | 区域 Google 趋势/新闻。                             |
| `rss.bbc`                             | 所有已配置的 BBC feed。                             |
| `rss.bbc.technology`                  | 一个指定名称的 feed。                               |

RSS 选择器遵循 `rss`、`rss.<site>` 或 `rss.<site>.<feed>`；见 [feed 列表](../src/constants/rssFeeds.ts)。

- `useAccountLocale=false` 时使用英文/美国的查询偏好。
- 某个来源可能返回其他语言的内容，或语言元数据未知。
- 普通搜索日志会显示所选查询的语言和来源。
- 调试日志还会显示父主题和来源 URL。
- 设置 `proxy.queryEngineUrl` 后，外部主题来源会使用该代理；内置的 `local` 来源读取本地文件，不需要代理。

```text
[SEARCH-BING] Searching | search=1 | query="alexander zverev" | language=nl | source=rss.googleTrends | progressCheckEvery=4
```

<a name="experiments-and-proxies"></a>

### 实验功能与代理

将实验字段设置在 `experimental` 内；默认均为 `false`。

| 设置                     | 行为                                                                              | 环境变量覆盖                                    |
| ------------------------ | --------------------------------------------------------------------------------- | ----------------------------------------------- |
| `blockMedia`             | 在浏览器中阻止图片/视频/音频请求。                                                | `CONFIG_EXPERIMENTAL_BLOCK_MEDIA`               |
| `edgeBrowsing`           | 在任一奖励模式下运行后台 Edge API worker。                                        | `CONFIG_EXPERIMENTAL_EDGE_BROWSING`             |
| `browserSearchApiReport` | 检查今天的 Bing Search Streak；如果无法确认完成，则发送一次桌面端 API 搜索/上报。 | `CONFIG_EXPERIMENTAL_BROWSER_SEARCH_API_REPORT` |

- 该上报会在桌面搜索阶段之后运行，包括配额已满或桌面搜索 worker 被禁用的情况。
- 最新获取的 Bing Search Streak 检查会跳过今天已完成的连续记录，包括重启后。否则最多发送一次请求。验证过程不会重新提交。
- 已取消或延后的账号会直接停止，不再执行后续工作。
- API 奖励模式会忽略此实验功能。

在 `proxy` 内：

| 设置                      | 默认值  | 用途                                                                                               | 环境变量覆盖                             |
| ------------------------- | ------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `queryEngine`             | `true`  | 未设置专用 URL 时，为受支持的主题来源请求启用账号代理。                                            | `CONFIG_PROXY_QUERY_ENGINE`              |
| `queryEngineUrl`          | 空      | 主题来源请求的专用代理 URL，例如 `http://127.0.0.1:7890`；浏览器仍保留自己的代理设置或不使用代理。 | `CONFIG_PROXY_QUERY_ENGINE_URL`          |
| `ignoreCertificateErrors` | `false` | 对于明确配置的拦截代理，禁用 TLS 证书验证。                                                        | `CONFIG_PROXY_IGNORE_CERTIFICATE_ERRORS` |

<a name="logs-and-notifications"></a>

### 日志与通知

已完成的 Bing Search、Daily Set、Edge Browsing、Bing App 和 Visual Search 连续记录会输出绿色完成日志。当 Rewards 提供周期计数时，消息会包含 `streak=4/7`（已完成天数 / 总天数）。每次快照轮询不会重复记录相同的完成状态；每个账号的运行都会重置日志状态。浏览器模式会在关闭活动浏览器前刷新连续记录。不可用或未完成的连续记录不会记为已完成。

| 结果          | 含义                               |
| ------------- | ---------------------------------- |
| `confirmed`   | 已验证完成；入账积分可能仍然未知。 |
| `unconfirmed` | 无法确认预期工作已完成。           |
| `failed`      | 操作失败。                         |
| `skipped`     | 已完成、不可用、已禁用或不适用。   |

- 绿色日志表示已确认完成或已验证入账。
- Read to Earn 会显示每次已验证的入账；等待中的检查仅作提示。
- 缺少积分证据时显示 `unknown`，而不是猜测奖励数量。
- API 会将未完成的工作与不可用/不适用的活动分开。
- 由奖励、结果访问和 MSN 阅读打开的弹窗会在每次点击后清理。
- 诊断信息保存在 `diagnostics/` 下；分享前请先检查。

**日志过滤器**

使用 `consoleLogFilter` 控制控制台输出，使用 `webhook.webhookLogFilter` 控制通知。

| 字段            | 取值或示例                                           |
| --------------- | ---------------------------------------------------- |
| `enabled`       | 默认 `false`；设为 `true` 启用过滤器。               |
| `mode`          | `"whitelist"` 保留匹配项；`"blacklist"` 移除匹配项。 |
| `levels`        | `["info", "warn", "error"]`；也支持 `"debug"`。      |
| `keywords`      | `["Finished account"]`                               |
| `regexPatterns` | `["SEARCH-.*"]`                                      |

任一 level、keyword 或 regex 规则匹配都算命中。调试控制台输出仍需 `debugLogs=true` 或 `-dev`。

- 控制台过滤器覆盖变量：`CONFIG_LOG_FILTER_ENABLED`、`CONFIG_LOG_FILTER_MODE`、`CONFIG_LOG_FILTER_LEVELS`、`CONFIG_LOG_FILTER_KEYWORDS`。
- Webhook 过滤器覆盖变量：`CONFIG_WEBHOOK_LOG_FILTER_ENABLED`、`CONFIG_WEBHOOK_LOG_FILTER_MODE`、`CONFIG_WEBHOOK_LOG_FILTER_LEVELS`、`CONFIG_WEBHOOK_LOG_FILTER_KEYWORDS`。
- `regexPatterns` 请保留在 JSON 中。

**通知服务**

在 `webhook` 下设置各个服务。

环境变量名使用 `CONFIG_DISCORD_*`、`CONFIG_TELEGRAM_*` 或 `CONFIG_NTFY_*`；参见下方示例。

| 服务       | 启用和配置                      | 可选字段                                      |
| ---------- | ------------------------------- | --------------------------------------------- |
| `discord`  | `enabled`、`url`                | -                                             |
| `telegram` | `enabled`、`botToken`、`chatId` | -                                             |
| `ntfy`     | `enabled`、`url`                | `topic`、`token`、`title`、`tags`、`priority` |

- 所有服务默认禁用。
- ntfy 默认值：标题 `Microsoft-Rewards-Script`，标签 `["bot", "notify"]`，优先级 `3`（范围 `1–5`）。
- 技术调试输出不会发送到通知 webhook。

Discord 设置示例：

```json
{
    "webhook": {
        "discord": {
            "enabled": true,
            "url": "https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN"
        }
    }
}
```

等效的 Discord 环境变量设置：

```dotenv
CONFIG_DISCORD_ENABLED=true
CONFIG_DISCORD_URL=https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
```

其他通知示例：

```dotenv
CONFIG_TELEGRAM_ENABLED=true
CONFIG_TELEGRAM_BOTTOKEN=your-bot-token
CONFIG_TELEGRAM_CHATID=your-chat-id

CONFIG_NTFY_ENABLED=true
CONFIG_NTFY_URL=https://ntfy.sh
CONFIG_NTFY_TOPIC=your-topic
```

<a name="environment-overrides"></a>

### 环境变量覆盖

`.env` 或进程环境中的 `CONFIG_*` 值会覆盖 JSON 设置。

```dotenv
CONFIG_REWARDS_MODE=browser
CONFIG_GLOBAL_TIMEOUT=60sec
CONFIG_TASK_DELAY_MIN=15sec
CONFIG_TASK_DELAY_MAX=30sec
CONFIG_SEARCH_ON_BING_MAX_ATTEMPTS=3
CONFIG_SEARCH_PARALLEL=false
CONFIG_SEARCH_QUERY_ENGINES=google,local,wikipedia,rss.googleNews
```

- 数组使用逗号分隔的值。
- 自动运行时，`FORCE_HEADLESS=true` 会强制使用隐藏浏览器。
- 正则表达式过滤器请放在 JSON 中。
- Compose 的 `environment:` 值优先于 `env_file` 值。
- 更改账号/环境变量后请重启 API；环境变化后请重新创建 Docker 容器。
- 通过 API 写入配置无法覆盖当前生效的 `CONFIG_*` 值。

列出所有支持的覆盖变量：

```bash
node dist/config/ConfigEnvOverrides.js list
node dist/config/ConfigEnvOverrides.js list --format env
```

<a name="commands"></a>

## 命令

| 命令                                                          | 用途                                              |
| ------------------------------------------------------------- | ------------------------------------------------- |
| `npm start`                                                   | 运行一次编译后的脚本。                            |
| `npm run ts-start`                                            | 直接从 TypeScript 运行。                          |
| `npm run dev`                                                 | 带调试日志的 TypeScript 运行。                    |
| `npm run api`                                                 | 启动 Control API。                                |
| `npm run dev:api`                                             | 构建并启动 API。                                  |
| `npm run manual-login -- user@example.com --platform both`    | 仅创建会话，不执行任务。                          |
| `npm run open-session -- user@example.com --platform desktop` | 检查已保存的会话。                                |
| `npm run clear-sessions -- list`                              | 列出已保存的会话。                                |
| `npm run clear-sessions -- email user@example.com`            | 删除单个账号的会话。                              |
| `npm run clear-sessions -- all`                               | 删除所有已保存的会话。                            |
| `npm run clear-diagnostics`                                   | 删除已捕获的诊断信息。                            |
| `npm run kill-chrome-win`                                     | Windows：关闭内置 Chromium 可执行文件的所有实例。 |
| `npm run install:browser`                                     | 安装匹配的 Chromium。                             |
| `npm run build`                                               | 编译并复制运行时资源。                            |
| `npm run pre-build`                                           | 安装锁定文件中的依赖和匹配的 Chromium。           |
| `npm run create-docker`                                       | 构建 Docker 镜像。                                |
| `npm run check`                                               | 构建、API 类型检查、lint 和格式检查。             |
| `npm run check:api`                                           | 对 API JavaScript 进行类型检查。                  |
| `npm run lint` / `npm run lint:fix`                           | 检查/修复代码风格。                               |
| `npm run format:check` / `npm run format`                     | 检查/应用格式。                                   |

<a name="updating-and-troubleshooting"></a>

## 更新和故障排查

1. 保留 `.env`、`config.json`、`config/` 和 `sessions/`。
2. 替换源文件。
3. 重新安装并构建：

```bash
npm ci
npm run install:browser
npm run build
node dist/config/ConfigSync.js sync --patch
```

4. 重启脚本/API。Docker 用户运行 `docker compose up -d --build`。

配置同步会使用内置默认值，并在修补现有配置前先备份。

| 问题                     | 下一步                                                         |
| ------------------------ | -------------------------------------------------------------- |
| 缺少 Chromium 可执行文件 | 运行 `npm run install:browser`。                               |
| 登录需要交互             | 使用 `manual-login` 创建会话。                                 |
| 已保存的登录状态失效     | 删除该账号的会话，然后重新登录。                               |
| 任务不可用               | 检查其类别/原因；不可用跳过仅作提示。                          |
| 任务仍未完成             | 检查原因和日志；请求成功本身并不确认完成。                     |
| 页面/请求超时            | 增大 `globalTimeout`；必要时启用调试日志。                     |
| 渲染器反复崩溃           | 检查宿主机内存和容器限制；搜索标签页会自动恢复。               |
| API/仪表盘无法连接       | 检查 [API 指南](control-api.zh-CN.md) 中的主机、端口和 token。 |
