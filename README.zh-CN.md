# Microsoft Rewards Script

[English](README.md) | **简体中文**

[![Validate](https://github.com/Young-ZJ66/Microsoft-Rewards-Script/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/Young-ZJ66/Microsoft-Rewards-Script/actions/workflows/validate.yml)
![Version](https://img.shields.io/github/package-json/v/Young-ZJ66/Microsoft-Rewards-Script/main)
![Node.js](https://img.shields.io/badge/node-%3E%3D24-green)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

Microsoft Rewards 自动化工具，支持 API 与浏览器模式、会话保存、多账号、本地化搜索以及可选的 Control API。

## 功能

- 每日套装（Daily Set）、促销活动、打卡任务（Punchcards）和奖励积分领取。
- 桌面端和移动端搜索、Explore on Bing、每日签到以及 Read to Earn。
- 可选的视觉搜索（Visual Search）与后台 Edge 浏览。
- 连续记录进度、基于 API 的连续保护，以及可验证的积分上报。
- 定时运行、账号选择、会话保存，以及 Discord、Telegram、ntfy 通知。
- Control API：实时事件、持久化历史、打卡进度和活动余额观测。

活动内容取决于账号和地区。当前源码位于 `main` 分支。

## 文档

- [安装与使用](docs/usage.zh-CN.md) — 本地、Nix 和 Docker 安装，账号、设置、命令与故障排查。
- [Control API](docs/control-api.zh-CN.md) — 认证、接口、运行控制、调度与仪表盘数据。

## 安装

需要 Node.js 24 或更高版本。

```sh
npm ci
npm run install:browser
npm run build
cp env.example .env
cp config.example.json config.json
```

在 Linux 上，使用以下命令安装 Chromium 所需的系统库：

```sh
npx patchright install --with-deps chromium
```

在 Windows 上，可以使用文件资源管理器或 PowerShell 的 `Copy-Item` 复制示例文件。

在 `.env` 中设置 `ACCOUNT_1_EMAIL` 和相应的登录配置，然后运行：

```sh
npm start
```

每个账号都需要添加一个独立的编号配置块。无密码登录的账号可以省略密码。账号相关变量见 [env.example](env.example)，登录方式见[安装与使用](docs/usage.zh-CN.md#accounts-and-sessions)。

## 模式与设置

运行前请准备好 `config.json` 并按需编辑；可参考 [config.example.json](config.example.json)。

| 设置                               | 作用                                        |
| ---------------------------------- | ------------------------------------------- |
| `rewardsMode: "browser"`           | 通过渲染后的卡片和 GhostCursor 完成网页活动 |
| `rewardsMode: "api"`               | 保存登录会话，关闭浏览器并使用 HTTP 请求    |
| `searchSettings.parallelSearching` | 启用后并行执行桌面端和移动端搜索任务        |
| `workers`                          | 启用或禁用各项任务                          |
| `taskDelay`                        | 活动之间的等待时间                          |
| `searchSettings.searchDelay`       | 搜索之间的等待时间                          |
| `searchSettings.useAccountLocale`  | 根据账号所在国家或地区选择搜索词            |
| `ensureStreakProtection`           | 在两种模式下通过 HTTP 启用并验证连续保护    |
| `experimental`                     | 可选实验性功能，默认关闭                    |

完整选项见[设置参考](docs/usage.zh-CN.md#settings-reference)。

## 会话

如需在桌面端通过可见浏览器手动登录：

```sh
npm run manual-login -- user@example.com --platform both
npm run open-session -- --help
```

会话保存在 `sessionPath` 下。请妥善保管 `.env`、本地配置、会话数据库和诊断信息，不要公开。

## Docker

从 `env.example` 创建 `.env`，然后检查 [compose.yaml](compose.yaml) 中的时区和调度计划配置。

```sh
docker compose up -d --build
docker compose logs -f
```

本仓库不发布预构建的容器镜像，请使用上面的本地构建命令。

Docker 会将配置持久化到 `./config`，会话保存到 `./sessions`，可选的错误捕获保存到 `./diagnostics`。需要时会根据默认值创建 `config/config.json`。`RUN_ON_START` 控制启动时是否立即运行；`CRON_SCHEDULE` 设置初始调度计划。通过 Control API 修改后的调度计划保存在 `config/schedule.json`。参见 [Control API 的 Docker 配置](docs/control-api.zh-CN.md#docker) 以启用服务。

## 来源与致谢

本仓库是 TheNetsky 的 [Microsoft-Rewards-Script](https://github.com/TheNetsky/Microsoft-Rewards-Script) 的修改版本，采用 GPL-3.0-or-later 许可。原上游仓库已无法访问；本副本保留原始许可证和署名。

本副本的修改包括：

- 当账号所在市场与语言地区不同时，保留显式配置的中文语言地区（`zh-CN`）；
- 支持 `cn.bing.com` 等 Bing 区域搜索域名；
- 通过 `proxy.queryEngineUrl` 为查询源提供可选的独立代理。

## 许可证

[GPL-3.0-or-later](LICENSE)。
