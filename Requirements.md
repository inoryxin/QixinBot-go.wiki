> 来源：主仓库 `REQUIREMENTS.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# OneBot 框架需求表

- 版本：0.1（需求冻结草案）
- 日期：2026-10-23
- 来源：QixinBot 重构 + 前两轮讨论结论
- 状态：待评审

---

## 1. 技术栈决定

### 1.1 主推栈

| 模块 | 选型 | 理由 |
|---|---|---|
| 宿主语言 | Go ≥ 1.22 | 单二进制、交叉编译 Windows/Linux 无痛、goroutine 天然适配"每会话串行 + 跨会话并行" |
| WebSocket | `github.com/coder/websocket` | 轻量、context 原生；对接 SnowLuma 的正向 WS |
| 协议端 | **SnowLuma**（OneBot v11） | 见 [SNOWLUMA.md](./SNOWLUMA.md)，默认 `ws://127.0.0.1:3001` / `http://127.0.0.1:3000` |
| 插件协议 | JSON-RPC 2.0 over stdio（NDJSON，一行一帧） | 语言无关、可手写、可 `cat` 调试、天然隔离 |
| 存储 | SQLite（`modernc.org/sqlite`，纯 Go 无 CGO） | 单文件、可备份、权限/审计/配置都能放一张库 |
| 配置 | TOML（`BurntSushi/toml`） | 比 JSON 可读，比 YAML 少缩进坑 |
| WebUI | `embed` + 原生 HTML/JS，SSE 推日志 | 零构建，延续你现有风格 |
| 日志 | `log/slog` | 标准库，JSON 输出，字段化 |
| 权限 | 自写策略表（SQLite + 内存缓存） | 规则简单；策略复杂化再上 Casbin |
| 插件语言 | **不限**，推荐继续用 Node.js | 现有 20 个 JS 插件加适配器即可复用，不用重写 |

### 1.2 为什么是「Go 宿主 + 子进程插件」

1. 插件是独立程序 → 依赖问题从"框架要解决"变成"不存在"：各带各的 `node_modules` / `venv` / 二进制。
2. 你 20 个现成 JS 插件**不用重写**，加 30 行 stdio 适配器就能接上。
3. 插件崩溃只死自己；进程边界就是权限边界。
4. 单二进制部署到 NAS / Windows 都干净。

### 1.3 代价（先认了再开工）

- 20 个插件 = 20 个常驻进程。自用 bot 内存完全够，但要有进程管理（L-009）。
- 调试变两条链路：宿主日志 + 插件 stderr。
- 调用延迟从微秒变毫秒（对本场景无感）。
- 协议层约 1000–1500 行 Go，这是主要成本。

> 备选：如果评估后发现"插件全部要重写"也无所谓，并且你更看重开发速度，可以退回 **Python 进程内插件**（`importlib` + 每插件独立 `deps/`）。但依赖隔离和崩溃隔离都会明显变弱。

---

## 2. 需求表

优先级：**P0** = 没有它跑不起来；**P1** = 日常使用必需；**P2** = 加分项。

### A. 基础（FND）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| F-001 | 启动与优雅关闭 | P0 | `main` 只负责装配；`context.Context` 贯穿；SIGINT/SIGTERM 时先停调度、再通知插件 `shutdown`、最后关 DB | 按 Ctrl+C 后 3 秒内退出，日志里能看到每个插件确认关闭 |
| F-002 | 配置文件加载与校验 | P0 | TOML → struct，启动时校验必填项；错误信息指出文件:行号 | 少填 `ws.url` 时报错并退出，不是空指针 |
| F-003 | 结构化日志 | P0 | `slog`，JSON 到文件 + 彩色到终端；字段含 `plugin` / `chat` / `feature` | 日志能按插件过滤 |
| F-004 | 版本信息 | P1 | 编译期 `-ldflags` 注入版本 + commit | `/api/version` 返回 |

### B. 协议（PROTO）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| P-001 | OneBot 11 正向 WS（对接 SnowLuma） | P0 | 连 `ws://127.0.0.1:3001`（SnowLuma 默认），`Authorization: Bearer <accessToken>` | 能收到群消息事件 |
| P-002 | 断线重连 | P0 | 指数退避 1s→60s，加 ±20% 抖动；重连后重新 `get_login_info` | 拔网线 10 分钟再插回，自动恢复 |
| P-003 | 心跳与超时 | P1 | 读 `meta_event.heartbeat`；15s 无帧则 `get_status` 探活，两次无响应断开重连 | 上游假死能被发现并自愈 |
| P-004 | 事件归一化 | P0 | 原始 JSON → `Event{Account, Kind, ChatType, ChatID, UserID, Segments, Raw}` | 插件只看到归一化结构，不碰原始字段 |
| P-005 | 消息段解析 | P0 | 同时支持数组格式和 CQ 码字符串；`text/at/reply/image/face/record/forward` | 两种格式的消息都能正确取到文本 |
| P-006 | Action 透传 + 分级 | P0 | `Call(action, params, timeout)` **纯透传不枚举**；`retcode≠0` 转 error；权限层按 read/write/admin/dangerous 四级放行 | 调 `get_cookies` 默认被拒；`send_group_msg` 失败返回明确错误 |
| P-007 | 事件去重与自身过滤 | P0 | LRU 缓存 `account+message_id+self_id` 5 分钟；丢弃 `post_type=message_sent` | 重连后不重复回复同一条消息 |
| P-008 | 多账号 | P1 | 每个 `[[accounts]]` 一条连接；发送队列与去重 key 都带 account | 两个号同时在线互不干扰 |
| P-009 | 消息格式转换 | P1 | Markdown → QQ 纯文本（粗体/代码块/链接降级） | AI 回复的 `**粗体**` 不会原样出现在群里 |
| P-010 | Mock 协议端 | P0 | `tools/mock-onebot`：按脚本推事件、记录所有 Call、可注入卡死/错误码/断线 | 不开 QQ 也能跑完整链路测试 |

> 协议端固定为 SnowLuma（OneBot v11）。连接模式、鉴权、扩展接口、流式、坑清单见 [SNOWLUMA.md](./SNOWLUMA.md)。

### C. 注册表（REG）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| R-001 | 统一 Feature 注册表 | P0 | `Feature{ID, Plugin, Kind, Handler, Params, Policy}`；Kind ∈ command/tool/event/page/service | help、权限、AI 工具列表全部从这张表投影 |
| R-002 | ID 规范 | P0 | 强制 `<plugin>.<verb>`，`^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+$` | 不合规的插件加载失败并说明原因 |
| R-003 | 冲突检测 | P0 | 同一 ID 二次注册直接报错，不覆盖 | 两个插件抢 `weather.query` 时第二个拒绝加载 |
| R-004 | 生命周期与释放 | P0 | 每个 Feature 归属插件；插件卸载时按 owner 批量回收 | 卸载插件后 help 和工具列表里立即消失 |

### D. 调度（DISP）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| D-001 | 命令匹配 | P0 | 前缀 + 子命令树（`/admin reload`）；正则仅用于自然语言触发 | `/admin reload` 能精确路由 |
| D-002 | 别名 | P1 | manifest 里 `aliases: ["天气","weather"]`，注册时展开 | `/天气` 和 `/weather` 等价 |
| D-003 | 参数解析 | P1 | 按空格切分 + 引号包裹；参数 schema 在 manifest 声明 | `天气 "北京 朝阳"` 取到完整地名 |
| D-004 | handler 超时 | P0 | 每 Feature 默认 10s（可配），`context.WithTimeout`；超时返回友好提示 | 插件里 `await fetch(永不返回)` 不会挂住会话 |
| D-005 | 并发模型 | P0 | 每个 chat 一个串行队列；不同 chat 并行 | 同群连发 3 条，回复顺序与请求一致 |
| D-006 | 异常隔离 | P0 | panic/error 被捕获，记日志 + 上报，**不等于已处理**；可配"出错后是否继续下一个插件" | 插件 panic 后其它插件仍工作 |
| D-007 | 发送队列 | P0 | 每 chat 一个 goroutine + channel；令牌桶限频（默认 20 条/分/群）；发送后写审计 | 并发 10 条按序到达，不会触发风控 |
| D-008 | 冷却时间 | P2 | Feature 级 `cooldown` 秒数，key = 用户+命令 | 连点 5 次只有第 1 次生效 |
| D-009 | 定时任务 | P1 | **插件自己调度**（进程常驻），宿主只提供持久化 storage + 发消息权限 | 插件重启后能恢复自己的定时任务 |

### E. 权限（PERM）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| M-001 | 主体模型 | P0 | `user` / `group` / `group_role` / `plugin` / `owner` 五类主体 | 能表达"只允许群管理+owner" |
| M-002 | 默认拒绝 | P0 | 策略表无匹配即 deny；新插件出厂不可用 | 装完新插件，任何群发命令都无反应，除非授权 |
| M-003 | 命令级策略 | P0 | 策略挂在 Feature ID 上，`allow/deny` + `require_role` | 能单独关掉某个群的某条命令 |
| M-004 | 工具级策略 | P0 | 同上，作用于 `kind=tool` | 群里不能调 `shell_exec`，私聊可以 |
| M-005 | 设置级策略 | P1 | 改设置需要 `owner` 或 WebUI 登录 | 群成员无法改插件 token |
| M-006 | 插件间调用授权 | P0 | A 调 B 的能力时，校验 A 的 manifest 是否声明 `uses` | 未声明依赖的插件调用被拒 |
| M-007 | 权限存储与缓存 | P0 | SQLite 表 `policies`；内存缓存 + 版本号失效 | 改权限后下一次调用立即生效 |
| M-008 | 自锁恢复 | P0 | 配置文件里 `owner.users` 永远最高优先级，不受策略表影响；另留 `--grant` CLI | 把自己 deny 掉后能用 CLI 恢复 |
| M-009 | 审计日志 | P1 | 每次判定结果写 `audit` 表：谁、何时、对谁、哪个 Feature、通过/拒绝 | 能回答"昨天谁用了 reload" |
| M-010 | 主动推送授权 | P1 | 插件发消息到群，校验 `send` 权限（群白名单） | 插件不能往未授权的群发消息 |

### F. 帮助（HELP）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| H-001 | 指令索引 | P0 | 启动时从注册表建 `command → Feature` 索引，不每次遍历 | 100 个命令时 `/help` 响应 < 10ms |
| H-002 | 权限过滤 | P0 | 按当前 session 的主体过滤；过滤逻辑在框架层，插件无权干预 | 普通成员看不到 owner 命令 |
| H-003 | 分页与按插件查看 | P1 | `/help` 概览（插件列表）+ `/help <plugin>` 详情；超过 10 条自动分页 | 20 个插件不刷屏 |
| H-004 | 反查与纠错 | P2 | `/help <命令>` 显示用法；未知命令给编辑距离最近的建议 | `/wether` 提示"你是不是想用 /weather" |
| H-005 | 隐藏命令 | P1 | `hidden: true` 不进 help，但权限照常判定 | 管理命令不出现在菜单 |

### G. 插件管理（PLUG）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| L-001 | 插件发现 | P0 | 扫描 `plugins/*/plugin.toml`；目录名 = 插件 ID | 放进目录即被发现 |
| L-002 | 启用/禁用 | P0 | 状态存 SQLite；禁用 = 停子进程 + 回收 Feature | 禁用后命令立即失效，数据保留 |
| L-003 | 删除 | P0 | 二次确认；默认保留 `data/`，`--purge` 才清 | 误删可恢复 |
| L-004 | 热重载 | P1 | 停进程 → 重扫 manifest → 起进程；开发模式监听目录 | 改插件代码后 2 秒内生效 |
| L-005 | 加载失败可见 | P0 | 失败原因落库：manifest 错误 / 依赖缺失 / 握手超时 / apiVersion 不匹配 | WebUI 上直接看到红字原因 |
| L-006 | 升级与回滚 | P2 | 保留上一版目录，失败自动回滚 | 升级崩了能一键回到上一版 |
| L-007 | 依赖声明 | P0 | 三类分开：`apiVersion` / `uses`（能力）/ `vendor`（二进制探测） | 缺依赖时是 degraded，不是 crash |
| L-008 | degraded 状态 | P0 | 缺依赖的插件加载但不上命令，UI 显示"缺少 weather.query@1" | 补上依赖后重启即恢复 |
| L-009 | 子进程管理 | P0 | 启动握手（10s 超时）、stderr 转发到日志、异常退出按退避重启、连续 5 次失败则停用 | 插件进程被 kill 后自动拉起 |
| L-010 | 静态审计 | P1 | `framework check`：声明 vs 实现一致性、孤儿能力、禁止直连 OneBot | CI 里能跑，退出码非 0 |

### H. 设置（SET）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| S-001 | schema 声明 | P0 | manifest 里 `[[settings]]`，`key/type/label/default/min/max` | 不写 HTML 也有设置页 |
| S-002 | 统一渲染 | P0 | 框架根据 schema 渲染表单（string/number/bool/select/password） | 20 个插件共用一套页面 |
| S-003 | 自定义页面 | P1 | 插件提供 `web/`，宿主 `embed` 后用 **iframe sandbox** 渲染；通过 `postMessage` 拿受限 API | 自定义页拿不到 WebUI token |
| S-004 | 密钥处理 | P0 | `type=password` 的值加密存库；API 返回时脱敏为 `***` | 日志和接口里看不到明文 |
| S-005 | 配置迁移 | P2 | `settingsVersion` + 迁移函数 | 升级后老配置自动转换 |
| S-006 | 热更新 | P1 | 保存后推送 `settings.changed` 给插件进程 | 改配置不用重启 |

### I. 工具与 AI（TOOL）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| T-001 | 工具注册 | P0 | 插件通过 RPC `tool.list` 声明工具；宿主并入总表 | AI 能看到工具 |
| T-002 | 参数 schema | P0 | JSON Schema；调用前校验，失败把错误回给模型 | 模型传错参数时能自我修正 |
| T-003 | 会话级过滤 | P0 | 工具列表按当前 session 的权限过滤，不全局缓存 | A 群有天气工具，B 群没有 |
| T-004 | 工具超时 | P0 | 独立 deadline（默认 8s），超时返回"查询超时"给模型 | 天气 API 卡死不影响对话 |
| T-005 | 结构化返回 | P0 | 统一 `{ok, data, error}`；大结果截断 | 模型能区分成功和失败 |
| T-006 | 工具权限 | P0 | 同 M-004 | 敏感工具默认不暴露 |
| T-007 | 工具审计 | P1 | 记录每次调用：谁、哪个会话、耗时、结果大小 | 能查"谁在滥用" |

### J. 数据（DATA）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| A-001 | 插件私有存储 | P0 | 宿主分配 `data/plugins/<id>/`；崩溃不丢 | 插件重启后数据在 |
| A-002 | 原子写 | P0 | 写临时文件 + rename；或直接用 SQLite | 断电不产生半截 JSON |
| A-003 | 备份与迁移 | P1 | `framework backup` 打包 DB + data 目录；`restore` 还原 | 换机器一条命令搬走 |
| A-004 | 数据保留策略 | P2 | 消息存档按天数清理，可配 | 磁盘不会无限涨 |

### K. 运维（OPS）

| ID | 需求 | P | 做法 | 验收 |
|---|---|---|---|---|
| O-001 | WebUI | P0 | 插件列表 / 权限编辑 / 日志 / 设置 / 工具调用记录 | 浏览器能完成所有管理 |
| O-002 | 实时日志 | P1 | SSE 推送到页面，按插件过滤 | 不用 ssh 看日志 |
| O-003 | 健康检查 | P1 | `/healthz` 返回连接状态 + 各插件进程状态 | 监控能探活 |
| O-004 | 插件安装 | P1 | 上传 zip 或指定本地目录；校验 manifest | 网页装插件 |
| O-005 | 指标 | P2 | 每插件：调用次数、平均耗时、错误率、最后调用时间 | 一眼看出哪个插件慢 |

---

## 3. 里程碑

| 阶段 | 内容 | 能做什么 |
|---|---|---|
| M1 | FND + PROTO + REG + DISP 基础 + mock 协议端 | 能连 SnowLuma、收消息、路由到插件、回复；不开 QQ 也能测 |
| M2 | PERM + HELP + PLUG | 能日常用（权限、帮助、插件启停） |
| M3 | SET + DATA | 能配插件、能备份 |
| M4 | TOOL + AI | AI 调天气那个场景跑通 |
| M5 | OPS + 审计 + 回滚 | 能长期维护 |

M2 结束就可以替掉现有 QixinBot。

---

## 4. 明确不做

- 内置业务功能（点歌、表情包、B 站订阅）——全部做成插件。
- 捆绑 ffmpeg / 浏览器内核 / 便携 QQ。
- 插件市场与远程分发（manifest 留 `signature` 字段，暂不实现）。
- 多语言 SDK 的完整实现（先给 JS/Python 两个最简适配器）。
- 可视化流程编排。
- 移动端。

---

## 5. 待定

| 问题 | 影响 | 建议 |
|---|---|---|
| 插件用 JS 还是重写 | 决定迁移成本 | 先 JS，新插件随意 |
| 是否要反向 WS | 影响部署形态（公网/内网） | 先只做正向 |
| WebUI 要不要登录体系 | 影响 M-005 | 单管理员 token 够用，别做多用户 |
| 是否需要多账号 | P2 | 接口留好，实现推后 |

---

## 附录 A：插件协议（速查）

完整规格见 [PROTOCOL.md](./PROTOCOL.md)：传输层、时序、方法表、数据结构、错误码、参考实现。

| 方向 | 方法 |
|---|---|
| 宿主 → 插件 | `plugin.initialize` · `handle_message` · `handle_event` · `list_tools` · `call_tool` · `get_settings` · `set_settings` · `ping` · `shutdown` |
| 插件 → 宿主 | `host.reply` · `send_message` · `call_capability` · `call_onebot` · `storage_get/set/delete/list` · `log` |

三条铁律：

- **stdout 只走协议，日志一律 stderr**。
- **一行一个 JSON**（NDJSON），单帧 ≤ 8MB。
- **id 带方向前缀**（`h-` / `p-`），两个方向各自计数，否则响应会串线。

---

## 附录 B：插件清单示例

```toml
# plugins/weather/plugin.toml
id = "weather"
name = "天气"
version = "1.0.0"
apiVersion = "1.x"
exec = ["node", "index.js"]
description = "查询天气预报"

[provides]
"weather.query" = "1.0.0"

[[commands]]
id = "weather.query"
usage = "/天气 <城市>"
description = "查询指定城市天气"
aliases = ["weather"]

[[tools]]
name = "weather_query"
description = "查询城市天气"
parameters = { city = { type = "string", description = "城市名" } }

[[settings]]
key = "apiKey"
label = "天气 API Key"
type = "password"

[[settings]]
key = "unit"
label = "温度单位"
type = "select"
options = ["celsius", "fahrenheit"]
default = "celsius"
```

