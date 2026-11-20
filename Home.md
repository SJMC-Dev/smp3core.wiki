# Welcome to the smp3core wiki!

本 wiki 将介绍 SMP3 Core 的配置和命令行相关信息，面向维护者和 SMP3 运维人员。

**_Maintainer: SSRVodka_**

***

## 内容导航

- [Home (Current)](#)：按键绑定、配置文件、CLI 总览；

- [Server Common](Server-Common)：SMP3 通用配置；

- [DailyQuests](#)：每日任务；

- [Sign](#)：每日签到；

- [Milestones Rewards](#)：进度与余额奖励；

- [Stores](#)：商店；

- [Server Notices](#)：服务器公告；

- [Gacha](#)：抽奖；

- [Perf Probes](#)：性能探针与资源清理；

- [Client HUD](#)：客户端 HUD；

- [Custom Items](#)：自定义物品与数据包；

## 按键绑定

本 mod 的快捷键默认未绑定状态。需要用户手动去 Key Bindings 里搜索 SMP3 绑定相关键位。

## 文件位置与约定

服务端配置位于 `config/smp3/`，缺失文件在启动时生成默认内容。

| 模块 | 配置文件（相对于 `config/smp3/`） | 生效方式 |
| --- | --- | --- |
| 日期与重置时间 | `server.json` | 重启服务端。 |
| 每日任务 | `dailyquests.json` | 重启服务端；注意：已分配任务会保留具体目标与奖励快照。 |
| 每日签到 | `sign.json` | `/smp3 sign reload`。 |
| 进度、余额里程碑 | `milestone-rewards.json` | `/smp3 rewards reload`。 |
| 商店 | `shops.json` | `/smp3 shop reload`。 |
| 手册与公告 | `notices.json`、`notices/` 正文文件 | `/smp3 info reload`；编辑器发布后自动生效。 |
| 抽奖 | `gacha.json` | `/smp3 gacha reload`；管理命令修改会保存配置。 |
| 性能诊断与清理 | `watchdog.json` | `/smp3 perf reload`；清理开关同时写回文件。 |
| 客户端 HUD | 玩家本机的 `client.json` | `/smp3 hud` 中调整并保存。 |

- JSON 使用 UTF-8、双引号，不写注释、尾逗号或省略号。字段名和枚举值区分大小写；下面的“可选”字段可省略，其他字段应按表填写。
- 物品、实体、进度等使用注册 ID，例如 `minecraft:diamond`；支持标签的字段以 `#` 开头，例如 `#minecraft:planks`。模组和数据包内容须在服务端实际注册。
- 两种货币为 `smp3:tongbao`（铁镐通宝）与 `smp3:coffee_stamp`（咖啡印章）。配置中的金额按玩家看到的整数单位填写。
- 称号 ID 对应 Fuji `title` 模块的定义；授予的是 LuckPerms 中的称号使用资格，不会自动装备。
- 支持热重载的模块会先校验配置，失败时保留当前有效配置。没有统一的 `/smp3 reload`。
- 配置与玩家数据分开管理。任务进度、已领奖记录、商店额度、公告已读状态、抽奖保底等由模组保存。

## 命令与权限概览

下表以 `/smp3` 为统一前缀。`<...>` 是必填参数，`[...]` 是可选参数；玩家目标通常要求在线，具体命令见各模块。

| 命令 | 用途与权限 |
| --- | --- |
| `/smp3 dailyquest`（或 `dailyquests`） | 打开自己的任务界面。 |
| `/smp3 dailyquest <player> reset [slot]` | 重置原任务状态，包括已完成/已领奖状态；`smp.dailyquest.reset`。 |
| `/smp3 dailyquest <player> reroll [slot]` | 抽取新任务；同上。 |
| `/smp3 sign` / `sign reload` | 打开签到 / 重载奖励；重载需 `smp.sign.admin`。 |
| `/smp3 rewards reload` | 重载进度与余额奖励；`smp.rewards.admin`。 |
| `/smp3 shop <player>` / `shop reload` | 为在线玩家打开商店 / 重载；前者需 OP 2，后者支持 `smp.shop.admin`。 |
| `/smp3 info` / `info edit [id]` / `info reload` | 阅读 / 新建或编辑/删除 / 重载公告；编辑、重载需 `smp.notice.admin`。 |
| `/smp3 gacha ...` | 抽奖记录及管理，见 [Gacha](#)。 |
| `/smp3 perf ...` | 性能热点、自动清理与重载；`smp.watchdog.admin`。 |
| `/smp3 hud` | 调整自己的 HUD，无管理权限要求。 |

管理节点均允许控制台及 OP 2；抽奖外部命令配置与核对另需 OP 4 或 `smp.gacha.command`，见 [Gacha](#)。

`smp.shop.advanced` 是高级交易额度资格，独立于管理权限。
