> 来源：主仓库 `PROTOCOL.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 插件协议规格（Host ↔ Plugin）

- 版本：1.0
- 日期：2026-10-23
- 关联：[REQUIREMENTS.md](./REQUIREMENTS.md)、[SNOWLUMA.md](./SNOWLUMA.md)
- 状态：待评审

---

## 0. 设计目标

**要解决的问题**：插件可以用任何语言写，依赖自备，崩溃不影响宿主，权限在边界上判定。

**非目标**：
- 不做跨机器的分布式插件（只跑本机进程）。
- 不做细粒度沙箱（进程边界就是边界，同进程内靠权限 API 约束）。
- 不追求极致性能（本地 stdio，毫秒级完全够）。

**三条不可协商的约束**：
1. **stdout 只走协议**，日志一律 stderr。
2. **一行一个 JSON**（NDJSON），不做长度前缀协议。
3. **插件必须能忽略未知字段**，否则任何字段增加都是破坏性变更。

---

## 1. 传输层

```
宿主 ──spawn──> 插件进程（任意可执行文件）
     <──stdin──  插件读请求
     ──stdout──> 插件写响应/反向请求
     <──stderr── 插件日志（宿主原样转发到日志系统）
```

| 项 | 规定 |
|---|---|
| 编码 | UTF-8，无 BOM |
| 分帧 | 每个 JSON 对象一行，以 `\n` 结尾 |
| 行上限 | 16 MiB；超长整行丢弃并记 warn（**不断连**） |
| 空行 | 忽略 |
| 非 JSON 行 | 记 `protocol_error`，**不断开**（容忍插件误打印，但计次，3 次后杀进程） |
| 退出 | 宿主关闭 stdin 后，插件应在 10s 内退出 |

**为什么不用 Content-Length 头**：NDJSON 可以被 `cat`、`jq`、`nc` 直接调试，出错时一眼看出问题在哪一行。LSP 那种头格式对非编译器场景是纯负担。

**为什么上限是 16MiB**：base64 图片走协议是应急方案，正常都走 URL/路径。
超长行被**整体丢弃**而不是断连——插件继续跑，但那一帧没了，
所以别把超大内容塞进单行。

---

## 2. JSON-RPC 2.0 约定

用标准 JSON-RPC 2.0，但加三条本地约定：

**2.1 方法名带方向前缀**

```
plugin.*   宿主 → 插件（插件必须实现）
host.*     插件 → 宿主（宿主必须实现）
```

**2.2 id 必须带方向前缀**

```json
{ "jsonrpc": "2.0", "id": "h-17", "method": "plugin.handle_message", "params": {...} }
{ "jsonrpc": "2.0", "id": "p-3",  "method": "host.send_message",     "params": {...} }
```

`h-` = 宿主发起的请求，`p-` = 插件发起的请求。**两个方向各自维护计数器**，不加前缀会在同一连接上撞 id，响应串线。这是最容易踩的坑之一。

JSON-RPC 2.0 也允许数字 id：宿主**接受**数字 id 并按原样回显（不用官方 SDK 的插件可以这么发），
但官方 SDK 一律用带前缀的字符串，排障时可读性更好。

**共享宿主（cohost）模式**：帧可带可选 `plugin` 字段（多路复用标）。
独占进程不会出现该字段；共享宿主里宿主→子进程的请求与子进程→宿主的
响应/通知都带它，路由按 `(plugin, id)` 复合键。详见 COHOST-DESIGN.md §4。

**2.3 请求必须有超时**

不带 `id` 的是 notification，不需要响应，也不重试。本协议里只有两种 notification：

- `host.log`（插件打日志，不关心结果）
- `plugin.cancel`（宿主通知插件放弃某次执行）

---

## 3. 生命周期与时序

### 3.1 启动

```
宿主                                    插件进程
 │  spawn(exec)
 │──────────────────────────────────────>│  启动
 │  plugin.initialize {manifest, host}    │
 │──────────────────────────────────────>│
 │<──────────────────────────────────────│  {apiVersion, tools[], settings[]}
 │  （校验 apiVersion / 注册 Feature）      │
 │  plugin.ping                            │
 │──────────────────────────────────────>│
 │<──────────────────────────────────────│  {pong: true}
 │  ── 就绪 ──                              │
```

**握手超时 10 秒**。超时 → 杀进程 → 记 `handshake_timeout` → 插件标 `failed`。

**initialize 之后宿主才注册这个插件的 Feature**，避免半初始化状态暴露给 help 和权限。

### 3.2 消息

```
宿主:
  WS 帧 → 归一化 → 去重 → 路由 → 权限判定
       → plugin.handle_message {session}
       ← {handled}
       → (插件可能已经在途中调了 host.reply)
```

**回复统一走 `host.reply`，不走返回值。** 理由：
- 一个插件可以发多条（进度、分段、先文字后图片），返回值表达不了顺序。
- 所有发送都进宿主的发送队列，限频/去重/审计只有一处。
- 返回值只回答一个问题：**这条消息你接不接**。

`handled: false` = 不接管，继续分发给下一个插件。

### 3.3 工具调用

```
启动时:  plugin.list_tools        → [{name, description, parameters}]
运行中:  plugin.call_tool {name, args}
         ← {ok, data, error}
```

工具列表在**启动时从 manifest 读取**，宿主缓存；插件变更工具需重启。
（`host.register_tools` / `host.tools_changed` 是预留设计，**目前未实现**。）

### 3.4 配置

```
宿主:  plugin.get_settings            → {values}
       plugin.set_settings {values}   → {ok}     （宿主推配置变更）
```

配置的**权威存储是宿主侧的 `data/plugins/<id>/data/settings.json`**（每个插件一个 JSON 文件），插件只读。插件自己写 `config.json` 属于违约——会导致 WebUI 和插件显示不一致。

### 3.5 关闭

```
宿主                         插件
 │  plugin.shutdown           │
 │───────────────────────────>│  清理定时器/连接
 │<───────────────────────────│  {}
 │  （shutdown 调用最多等 10s）
 │  （关 stdin，再等 3s）
 │  （仍未退出 → 强杀进程树；整体 15s 兜底）
```

### 3.6 重载

```
停旧：plugin.shutdown → 等退出 → 回收 Feature/工具/权限
起新：spawn → initialize → 注册
```

**顺序不能反**：先回收再注册，否则同名 Feature 冲突。

---

## 4. 宿主 → 插件：方法表

| 方法 | 参数 | 返回 | 超时 | 说明 |
|---|---|---|---|---|
| `plugin.initialize` | `{host_version, api_version, plugin_id, data_dir}` | `{api_version, tools[], settings[]}` | 10s | 握手 |
| `plugin.handle_message` | `{session}` | `{handled: bool}` | 30s | 消息事件；业务超时另有 10s 调度器 |
| `plugin.handle_event` | `{event}` | `{}` | 10s | 通知/请求/元事件 |
| `plugin.list_tools` | `{}` | `{tools[]}` | 10s | 工具定义 |
| `plugin.call_tool` | `{name, args, session}` | `{ok, data, error}` | 8s | 执行工具 |
| `plugin.get_settings` | `{}` | `{values}` | 5s | 读配置 |
| `plugin.set_settings` | `{values}` | `{ok}` | 5s | 推配置变更 |
| `plugin.ping` | `{}` | `{pong: true}` | 3s | 心跳，30s 一次 |
| `plugin.shutdown` | `{reason}` | `{}` | 10s | 关闭 |
| `plugin.cancel` | `{id}` | — | — | notification，放弃某请求 |

### 4.1 `plugin.initialize`

```json
{
  "host_version": "0.1.0",
  "api_version": "1.0",
  "plugin_id": "weather",
  "data_dir": "C:\\bot\\data\\plugins\\weather"
}
```

返回：

```json
{
  "api_version": "1.0",
  "tools": [
    {
      "name": "weather_query",
      "description": "查询城市天气",
      "parameters": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "settings": [
    { "key": "apiKey", "type": "password", "label": "API Key" }
  ]
}
```

`settings` 与 manifest 里的声明**以 initialize 返回为准**（允许插件动态决定），但两处不一致时宿主记 warning。

### 4.2 `plugin.handle_message`

请求：

```json
{
  "session": {
    "account": "main",
    "chat_type": "group",
    "chat_id": 123456789,
    "user_id": 987654321,
    "message_id": 10086,
    "nickname": "群友A",
    "role": "member",
    "text": "/天气 北京",
    "raw_text": "/天气 北京",
    "has_prefix": true,
    "prefix": "/",
    "mentioned": false,
    "segments": [{ "type": "text", "data": { "text": "/天气 北京" } }],
    "ts": 1761200000
  }
}
```

返回：

```json
{ "handled": true }
```

- `handled: true` → 停止分发，后续插件不再收到。
- `handled: false` → 继续分发。
- 抛错 → 宿主记 `plugin_error`，按配置决定是否继续分发（默认继续）。
- 超时 → 宿主放弃等待，记 `timeout`，**不杀进程**（可能还在跑，结果丢弃）。

### 4.3 `plugin.call_tool`

```json
{
  "name": "weather_query",
  "args": { "city": "北京" },
  "session": { "account": "main", "chat_type": "group", "chat_id": 123456789, "user_id": 987654321 }
}
```

返回三选一：

```json
{ "ok": true,  "data": { "temp": 22, "text": "北京 22°C 晴" } }
{ "ok": false, "error": "城市不存在", "retryable": false }
{ "ok": false, "error": "上游超时", "retryable": true }
```

`data` 里如果带 `segments`，宿主会把它当媒体发给用户（可选）。超大结果宿主截断到 32KB 再交给模型。

---

## 5. 插件 → 宿主：方法表

| 方法 | 参数 | 返回 | 说明 | 权限 |
|---|---|---|---|---|
| `host.reply` | `{chat, segments, reply_to?}` | `{message_id}` | 回复当前会话 | `send` |
| `host.send_message` | `{chat, segments}` | `{message_id}` | 发到指定会话 | `send` + 群白名单 |
| `host.call_capability` | `{name, args}` | `{result:{ok, data, error}}` | 调别的插件的能力 | 无调用者校验（uses 仅加载时检查） |
| `host.call_tool` | `{name, args, session?}` | `{result:{ok, data, error}}` | 调别的插件的工具 | 带 session 时按对方插件权限过滤 |
| `host.call_onebot` | `{action, params}` | `{data}` | 直通协议端 | action 分级 |
| `host.storage_get` | `{key}` | `{value}` | 读私有存储 | 仅本插件目录 |
| `host.storage_set` | `{key, value}` | `{}` | 写私有存储 | 仅本插件目录 |
| `host.storage_delete` | `{key}` | `{}` | 删 | 仅本插件目录 |
| `host.storage_list` | `{prefix}` | `{keys[]}` | 列举 | 仅本插件目录 |
| `host.log` | `{level, message, fields?}` | — | notification | — |
| `host.ask` | `{chat, text?, user_id?, timeout_sec?}` | `{text, answered}` | 等用户下一条消息 | — |
| `host.job_begin` | `{id, name, chat?}` | `{ok}` | 登记后台任务（工具页展示） | — |
| `host.job_end` | `{id, error?}` | `{ok}` | 标记任务完成/失败 | — |
| `host.list_tools` | `{session?}` | `{tools[]}` | 列出可用工具 | 带 session 时过滤 |
| `host.check_permission` | `{plugin, session}` | `{allowed}` | 查询权限 | — |
| `host.list_access` | `{}` | `{access}` | 拿所有插件的权限配置 | — |
| `host.shared_get` | `{key}` | `{found, value}` | 读共享数据（全名 `<plugin>.<key>`） | — |
| `host.shared_set` | `{key, value}` | `{ok}` | 写自己声明的共享 key | 须在 `[[shared]]` 里声明 |
| `host.shared_list` | `{}` | `{items[]}` | 列出全部共享数据 | — |

### 5.1 `host.reply`

```json
{
  "chat": { "account": "main", "chat_type": "group", "chat_id": 123456789 },
  "segments": [
    { "type": "text", "data": { "text": "北京 22°C 晴" } }
  ],
  "reply_to": 10086
}
```

- `segments` 用 **OneBot 11 原生消息段**，不重新发明。
- 也接受字符串简写：`"segments": "纯文本"`。
- 发送失败返回 error（限频、被禁言、群不存在），插件应处理。
- **不保证立即发出**：进队列，按 (account, chat) 串行。

### 5.2 `host.call_onebot`

```json
{ "action": "set_group_ban", "params": { "group_id": 123, "user_id": 456, "duration": 600 } }
```

宿主检查 action 分级：

| 级别 | 默认 | 需要的声明 |
|---|---|---|
| read | 允许 | 无 |
| write | 允许 | `permissions = ["onebot.write"]` |
| admin | 拒绝 | `permissions = ["onebot.admin"]` + owner 授权 |
| dangerous | 拒绝 | 显式开启，且记审计 |

未声明 → `-32000 permission_denied`，错误信息里带 action 名。

### 5.3 `host.call_capability`

```json
{ "name": "translation.translate", "args": { "text": "hello", "to": "zh" } }
```

- 插件 manifest 的 `uses` 里必须有匹配的能力名（含主版本号）。
- 找不到提供者 → `-32002 unavailable`。
- 循环调用 → 宿主检测（深度 > 4 拒绝）。

### 5.4 `host.log`

```json
{ "jsonrpc": "2.0", "method": "host.log",
  "params": { "level": "info", "message": "查询北京成功", "fields": { "ms": 120 } } }
```

notification，无 id。宿主转成 `slog`，自动加 `plugin=weather`。

---

## 6. 数据结构

### 6.1 Session

（`reply_id` / `reply`：消息带 reply 段时填充；`reply` 为宿主用 get_msg
尽力解析的 `{user_id, nickname, text, segments}`，可空——见 API.md §4.1。）

| 字段 | 类型 | 说明 |
|---|---|---|
| `account` | string | 框架内部账号 id |
| `chat_type` | `group` \| `private` | |
| `chat_id` | int64 | 群号或 QQ 号 |
| `user_id` | int64 | 发送者 |
| `message_id` | int64 | 用于 `reply_to` |
| `nickname` | string | 群名片优先 |
| `role` | `owner` \| `admin` \| `member` \| `""` | 私聊为空 |
| `text` | string | 已去掉命令前缀 |
| `raw_text` | string | 原始文本 |
| `has_prefix` | bool | |
| `prefix` | string | |
| `mentioned` | bool | |
| `segments` | Segment[] | |
| `ts` | int64 | Unix 秒 |

### 6.2 Event（非消息）

```json
{
  "account": "main",
  "post_type": "notice",
  "notice_type": "notify",
  "sub_type": "poke",
  "self_id": 10000,
  "user_id": 987654321,
  "target_id": 111222333,
  "group_id": 123456789,
  "operator_id": 987654321,
  "time": 1761200000,
  "raw": { }
}
```

`raw` 保留原始事件，插件需要扩展字段时用。

### 6.3 Tool

```json
{
  "name": "weather_query",
  "description": "查询城市天气",
  "parameters": { "type": "object", "properties": {}, "required": [] }
}
```

`name` 必须匹配 `^[a-z][a-z0-9_]{2,40}$`，全局唯一，**建议 `<plugin>_<verb>`**。

### 6.4 Settings Schema

```json
{
  "key": "apiKey",
  "type": "password",
  "label": "API Key",
  "default": ""
}
```

（`required` 是预留字段，**当前宿主不解析**。）
```

`type` ∈ `string | number | boolean | select | password | path`。`select` 需要 `options[]`。

---

## 7. 错误码

| code | 名称 | 含义 | 插件该做什么 |
|---|---|---|---|
| -32700 | parse_error | 帧不是合法 JSON | 修 bug |
| -32600 | invalid_request | 缺 method/id | 修 bug |
| -32601 | method_not_found | 未知方法 | 升级插件 |
| -32602 | invalid_params | 参数校验失败 | 修 bug |
| -32603 | internal_error | 插件内部异常 | 看日志 |
| -32000 | permission_denied | 权限不足 | 提示用户，别重试 |
| -32001 | timeout | 执行超时 | 可以重试 |
| -32002 | unavailable | 依赖缺失/插件 degraded | 降级 |
| -32003 | conflict | 名称冲突 | 改名 |
| -32004 | version_mismatch | apiVersion 不兼容 | 升级 |
| -32005 | rate_limited | 触发限流 | 退避重试 |

**规则**：
- `-32xxx` 是本协议自定义段，不与 JSON-RPC 标准冲突。
- error 对象统一带 `message`（给人看）和 `data`（给程序看）。
- **不要用 error 表达业务失败**。工具查不到天气不是错误，是 `{ok:false, error:"..."}`。

---

## 8. 超时、并发、限流

### 8.1 超时分层

| 层 | 默认 | 谁控制 |
|---|---|---|
| 协议请求 | 见方法表 | 宿主 |
| 调度器 handler | 10s | 宿主，可配 |
| 工具调用 | 8s | 宿主 |
| 发送队列 | 无（排队） | — |

**协议层超时 > 调度层超时**：否则调度器放弃后，协议层还在等，插件白干。

### 8.2 并发

- **同一插件：业务请求串行**（一次只有一个 `handle_message` / `call_tool` 在途）。
- **不同插件：并行**。
- **控制请求可插队**：`plugin.ping` / `plugin.shutdown` 不受业务队列阻塞。

理由：插件作者大多不会处理并发（尤其 Node 里共享状态），串行是最省心的默认。真需要并发的插件可以在内部起 worker。

### 8.3 心跳

```
每 30s: plugin.ping
连续 3 次超时（3s）→ 杀进程 → 重启（退避 1s/2s/4s/8s/16s，连续第 6 次失败后 disabled；
稳定运行满 10 分钟会重置崩溃计数）
```

---

## 9. 权限检查点

宿主只在**四个地方**做权限判定，插件内部不判定：

| 检查点 | 判定内容 |
|---|---|
| 消息分发 | 当前用户/群能否触发这个 Feature |
| `host.send_message` | 插件能否发到这个群 |
| `host.call_capability` | 插件是否声明了 `uses` |
| `host.call_onebot` | action 是否在该插件的允许级别内 |

**所有拒绝都写审计**：`{ts, plugin, action, subject, result, reason}`。

---

## 10. 版本协商

- 宿主支持 `api_version` 的 `1.0` ~ `1.9`。
- 插件声明 `1.x` = 接受任意 1.次版本。
- **主版本不同 → 拒绝加载**（`-32004`），不允许"尽力兼容"。
- 次版本高于宿主 → 加载但记 warning，并禁用该版本新增的方法。

演进规则：

| 变更 | 版本 |
|---|---|
| 加方法 | minor |
| 加可选字段 | minor（插件必须忽略未知字段） |
| 改字段语义 / 删方法 / 改顺序 | major |

---

## 11. 参考实现

### 11.1 宿主侧（Go，核心骨架）

```go
type Conn struct {
    cmd    *exec.Cmd
    stdin  io.WriteCloser
    stdout *bufio.Reader
    pending map[string]chan *Response
    mu     sync.Mutex
    seq    atomic.Int64
}

func (c *Conn) Call(ctx context.Context, method string, params any) (json.RawMessage, error) {
    id := fmt.Sprintf("h-%d", c.seq.Add(1))
    ch := make(chan *Response, 1)
    c.mu.Lock(); c.pending[id] = ch; c.mu.Unlock()
    defer func() { c.mu.Lock(); delete(c.pending, id); c.mu.Unlock() }()

    if err := c.write(Frame{JSONRPC: "2.0", ID: id, Method: method, Params: params}); err != nil {
        return nil, err
    }
    select {
    case resp := <-ch:
        if resp.Error != nil { return nil, resp.Error }
        return resp.Result, nil
    case <-ctx.Done():
        return nil, ErrTimeout
    }
}
```

读循环要点：

```go
scanner := bufio.NewReaderSize(stdout, 64<<10) // 读取缓冲；单行上限 16MiB（readLimitedLine）
for {
    line, err := scanner.ReadBytes('\n')
    ...
}
```

> 别用 `bufio.Scanner` 默认 buffer（64KB），一张图的 base64 就超了。

### 11.2 插件侧适配器（Node.js，约 50 行）

```js
// qixin-adapter.mjs
import readline from 'node:readline'

// 关键：console.log 会污染 stdout，必须重定向到 stderr
console.log = (...a) => console.error(...a)
console.info = (...a) => console.error(...a)

const rl = readline.createInterface({ input: process.stdin })
const handlers = new Map()
let seq = 0
const pending = new Map()

function send(obj) {
  process.stdout.write(JSON.stringify(obj) + '\n')
}

function call(method, params) {
  const id = `p-${++seq}`
  return new Promise((resolve, reject) => {
    pending.set(id, { resolve, reject })
    send({ jsonrpc: '2.0', id, method, params })
  })
}

export const host = {
  reply: (chat, segments, replyTo) => call('host.reply', { chat, segments, reply_to: replyTo }),
  sendMessage: (chat, segments) => call('host.send_message', { chat, segments }),
  capability: (name, args) => call('host.call_capability', { name, args }),
  onebot: (action, params) => call('host.call_onebot', { action, params }),
  storage: {
    get: (key) => call('host.storage_get', { key }),
    set: (key, value) => call('host.storage_set', { key, value }),
  },
  log: (level, message, fields) => send({ jsonrpc: '2.0', method: 'host.log', params: { level, message, fields } }),
}

export function serve(impl) {
  rl.on('line', async (line) => {
    if (!line.trim()) return
    let msg
    try { msg = JSON.parse(line) } catch { return }
    if (msg.id && pending.has(msg.id)) {
      const { resolve, reject } = pending.get(msg.id)
      pending.delete(msg.id)
      msg.error ? reject(Object.assign(new Error(msg.error.message), msg.error)) : resolve(msg.result)
      return
    }
    const fn = impl[msg.method.replace('plugin.', '')]
    if (!fn) {
      send({ jsonrpc: '2.0', id: msg.id, error: { code: -32601, message: 'method not found' } })
      return
    }
    try {
      const result = await fn(msg.params ?? {})
      send({ jsonrpc: '2.0', id: msg.id, result: result ?? {} })
    } catch (e) {
      send({ jsonrpc: '2.0', id: msg.id, error: { code: -32603, message: e.message } })
    }
  })
}
```

插件入口：

```js
import { serve, host } from './qixin-adapter.mjs'

serve({
  async initialize({ data_dir }) {
    return { api_version: '1.0', tools: [], settings: [] }
  },
  async handle_message({ session }) {
    if (!session.text.startsWith('天气')) return { handled: false }
    await host.reply(
      { account: session.account, chat_type: session.chat_type, chat_id: session.chat_id },
      '北京 22°C 晴'
    )
    return { handled: true }
  },
  async handle_event() { return {} },
  async list_tools() { return { tools: [] } },
  async call_tool() { return { ok: false, error: 'not implemented' } },
  async get_settings() { return { values: {} } },
  async set_settings() { return { ok: true } },
  async ping() { return { pong: true } },
  async shutdown() { return {} },
})
```

**只有 40 行就能把一个现有 JS 插件接上。** 这是选择子进程模型的核心理由。

---

## 12. 测试用例（mock 必须覆盖）

| 用例 | 期望 |
|---|---|
| 正常握手 | 10s 内完成，Feature 注册成功 |
| 握手超时 | 杀进程，标 `failed`，WebUI 显示原因 |
| 握手返回 apiVersion 2.0 | 拒绝加载，`-32004` |
| 插件启动即崩 | 退避重试，连续 6 次失败后 disabled |
| 插件 stdout 打印非 JSON | 记 warn 并跳过该行（不断连、不杀进程） |
| 单行 >16MiB | 整行丢弃，记 warn（不断连） |
| 插件调 `host.call_onebot` 未声明 | `-32000` |
| 插件调不存在的能力 | `-32002` |
| 工具执行超时 | 8s 返回超时，对话不中断 |
| 心跳 3 次失败 | 重启进程 |
| 热重载 | 先回收 Feature 再注册，无冲突报错 |
| 两个方向 id 交错 | 响应不串线（`h-` / `p-` 前缀生效） |

---

## 13. 附录：为什么不用 MCP / 不直接用 HTTP

| 方案 | 为什么不用 |
|---|---|
| MCP | 为 LLM 工具设计，没有消息路由、权限、生命周期语义；多一层概念 |
| HTTP + 回调 | 插件要监听端口，端口冲突、防火墙、崩溃后残留 socket |
| 共享内存 | 语言无关性没了 |
| 直接 require/dylib | 等于同进程，隔离全丢 |

stdio 是唯一同时满足"语言无关 + 零网络配置 + 进程隔离 + 易调试"的方案。这也是 LSP / BSP 用了十年的原因。

