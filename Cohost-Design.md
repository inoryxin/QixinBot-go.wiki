> 来源：主仓库 `COHOST-DESIGN.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 共享运行时宿主（cohost）设计稿 v2

- 状态：**已实施并实测验证**（M0-M3 全部完成，见 experiment/m0/M0-RESULTS.md 与
  M3-RESULTS.md）。实测：28 真实插件共享进程 RSS ~390MB（独占 895MB，省 ~57%）；
  金丝雀崩溃演练 3/3 隔离成立；杀共享宿主进程亚秒恢复；分发延迟无差异
- 评审意见（P0-1~4、P1×4）已全部吸收，见各节标注
- 目的：让 20+ 插件在 2G 内存服务器上跑得动。同语言插件合并进程，降常驻内存
- 关联：[PLUGIN.md](./PLUGIN.md)、[PROTOCOL.md](./PROTOCOL.md)

---

## 0. 信任模型（诚实版，P0-1）

**cohost 不是安全边界，是内存优化手段。** 共享池只收"可信纯 JS 插件"——
和插件面板、theme.css 同级的信任级别。

为什么不能宣称"生态已保证纯 JS"（v1 的错误结论，已撤回）：

- `npm --ignore-scripts` 只是不跑 postinstall，**挡不住包直接携带预编译 `.node`**
  （prebuildify 类包就是这么发的）、挡不住 optionalDependencies 带二进制
- 纯 JS 代码可以 `process.dlopen()` 绝对路径的 dll/so、`child_process` 拉起原生程序
- qixinpack 的原生拒绝只覆盖**打包入口**，运行时安装的依赖不在覆盖范围

结论：共享宿主的隔离是**防故障（防失控、防崩溃传染），不是防恶意**。
恶意代码想作恶，走独占进程也一样能作恶——信任级别没有变化，变的只是爆炸半径。

## 1. 目标与非目标

**目标**：同语言可信插件合并进程降内存；JS 层崩溃/失控只影响单个插件（有边界，见 §3）；
插件代码零改动。

**非目标**：安全隔离；休眠/唤醒；v1 不做 Python 共享；不承诺具体内存数字
（v1 的 250-350MB 已撤回——数字由 M0 实测产生，见 §2）。

## 2. M0：实测先行（新增，v1 缺失）

**在写任何实现之前**，用现有 20+ 插件跑真实压测：

| 测什么 | 怎么测 |
|---|---|
| 每 worker 稳定内存 | multi-host 雏形加载全部插件，记录启动时 / 10 分钟后 / 1 小时后的 `process.memoryUsage()`（rss / external / arrayBuffers），按 worker 分列 |
| 组 RSS | 共享进程整体 RSS（含 V8 基线摊销） |
| 崩溃传染 | 对每个插件注入异常/OOM/死循环，记录其余插件的心跳失联窗口 |
| 对照组 | 同批插件独占进程模式的总 RSS |

M0 产出：真实内存对照表。**共享宿主值不值得做、能省多少，以 M0 数据为准**；
如果实测证明省不了多少，项目就地终止——这就是 M0 存在的意义。

## 3. 隔离能力与边界（P0-4 修正）

PoC 已验证：JS 未捕获异常、旧生代超限 → 只死该 worker，其余插件无感。

**但 worker 不是完整的崩溃域。** worker 里仍然可以：

| 操作 | 实际爆炸半径 | 对策 |
|---|---|---|
| `process.exit()` | 仅本 worker 退出（线程级），宿主按崩溃重启该插件 | 现有退避逻辑 |
| `process.kill(process.pid)` | **全组**（worker 与主进程共享 OS pid） | 熔断降级（§6），文档标注违约 |
| 原生 segfault / dlopen 的坏库 | **全组** | 信任模型（§0）：可信插件不防；熔断兜底 |
| 同步阻塞在 native/syscall | 本 worker 线程；**但 libuv 线程池（默认 4）全组共享**，打满会饿死所有人的 fs/dns | 共享宿主进程设大 `UV_THREADPOOL_SIZE`（如 32），文档声明 |
| v8 堆超限 | 仅本 worker（resourceLimits） | 已验证 |

文档和 WebUI 都要写清楚：**共享 = 防失控不防恶意，崩溃域是 worker 级但非进程级**。

## 4. 协议语义（P0-3 完整化）

### 4.1 复合路由键

worker 的 id 都从 `p-1` 起计，**响应路由键必须是 (plugin, id) 复合键**：

- 宿主 pending 表：独占模式 `map[id]`；共享模式 `map[plugin+"/"+id]`
- 共享宿主 → 宿主的每个响应/通知**必须带 `plugin` 字段**（缺失 = 协议违规，整帧丢弃并计数）

### 4.2 宿主 → 共享宿主的 id

`h-*` 由 SharedHost 单一序列生成，天然全局唯一（同一共享进程一个 seq）。
请求帧带 `plugin` 字段供子进程路由给对应 worker。

### 4.3 通知（无 id）

- 插件 → 宿主通知（host.log）：帧带 `plugin`，宿主按来源插件记日志/统计
- 宿主 → 插件通知（plugin.cancel 等）：帧带 `plugin`，子进程路由给对应 worker

### 4.4 取消与超时

- 宿主侧超时/停用 → 宿主向子进程发 `plugin.cancel {plugin, id}`；
  子进程路由给对应 worker，worker 内 SDK reject 该 pending call
- 复合键在两侧同步清理，不留悬挂

### 4.5 worker 重启时的 pending call

SharedHost terminate/丢失某 worker 时：该 plugin 名下所有 pending 调用
**立刻以"插件已重启"失败返回**（不等到调用方超时），pending 表清理。
其它插件的 pending 不受影响。

## 5. 内存治理（P0-2 完整化）

`maxOldGenerationSizeMb` 只管 V8 堆，**管不到 Buffer/external/native 分配**。
三层治理：

1. **worker 自报监控**：每 worker 定时（5s）自报 `process.memoryUsage()`
   （rss/external/arrayBuffers）；宿主维护滑动窗口，连续 N 次超插件限额
   → `terminate()` 该 worker 按崩溃重启
   - 诚实标注：自报来自插件自己的线程，恶意插件可以谎报——按 §0 信任模型，
     这是"防失控不防恶意"，谎报行为本身视为违约（记录 + 降级依据）
2. **进程级上限**：SharedHost 整体 RSS 超进程上限（如 512MB）→
   先 terminate 占用最大的 worker（按自报排序），仍增长 → 整组重启
3. **worker resourceLimits 保留**：maxOldGenerationSizeMb 仍设（V8 堆部分
   由 V8 自己兜，比 watchdog 及时的多）

## 6. 熔断降级

同一共享组 10 分钟内**进程级崩溃** ≥3 次 → 自动拆组为独占进程，
WebUI 标注"已降级：该组插件不稳定"。共存永远可回退现状。

## 7. SharedHost 生命周期接口矩阵（P1 补全）

共享宿主不只是路由 handle_message。全部 plugin.* 方法在 SharedHost 的处理：

| 方法 | 共享模式处理 |
|---|---|
| plugin.initialize | worker 启动时按该插件自己的 settings/data_dir 执行（env 隔离见 §8） |
| plugin.ping | worker 级心跳（宿主对 worker，非对进程） |
| plugin.handle_message | 按 `plugin` 路由（现有 Dispatch 逻辑不变） |
| plugin.observe_message | 路由；observe 插件默认**不进共享池**（每条消息都要起线程） |
| plugin.handle_event | 路由 |
| plugin.shutdown | 单插件重载/禁用 = 只 shutdown+terminate 该 worker；组停 = 全部 |
| plugin.set_settings | 路由（WebUI 保存后定向推送） |
| plugin.call_tool / capability 提供 | 能力/工具注册表以 manifest 为准（宿主侧构建，本来就不依赖运行时注册），调用按 `plugin` 路由到 provider 的 worker |
| plugin.http | 路由（8MiB body 照旧） |
| host.ask / job_begin / job_end | 宿主侧按帧的 `plugin` 字段归属（ask/job 注册表本就以插件为键，零改动） |
| host.* 其它 | 宿主侧处理，无路由问题 |

## 8. 每插件环境隔离（P1 补全）

- **env**：`new Worker(..., { env: {...每个插件单独注入} })`——
  QIXIN_PLUGIN_ID / QIXIN_DATA_DIR / QIXIN_PLUGIN_DIR / QIXIN_RUNTIME_DIR /
  NODE_PATH（该插件自己的 deps/node_modules + 共享 deps）按 worker 注入，
  **不共用主进程环境**
- **cwd**：worker 共享进程 cwd。插件 `chdir` 会影响全组——
  文档标注违约（框架注入的路径全是绝对路径，插件没有 chdir 的理由）；
  SDK 不依赖相对路径
- **stdin/stdout**：worker 没有 process.stdin/stdout——qixin.mjs 的 serve()
  加 `QIXIN_WORKER=1` 分支：Transport 走 parentPort；console.log 重定向改为
  parentPort（宿主落 stderr），插件无感

## 9. 分组与依赖（P1 补全）

- 能力调用（capability）由**宿主路由**，provider 在哪个组无所谓——
  所以 `[[requires]]`/`[[uses]]` 不要求同组，跨组调用走宿主中转
- load_order 只影响启动顺序：SharedHost 按现有 load_order 决定组内 worker 的
  启动次序；服务插件（kind=service）默认**独占**（被全生态依赖，别和别的绑死）
- 分组策略：同语言 + cohost=true + 组上限（默认 6）+ 组内按 load_order 排序

## 10. 配置

| 项 | 默认 | 说明 |
|---|---|---|
| manifest `cohost` | false | 插件作者自愿声明 |
| `[plugin] cohost_enabled` | false | 全局开关 |
| `[plugin] cohost_group_size` | 6 | 组上限；停止/卸载 worker 会释放名额，组满时新插件回退独占进程 |
| worker 内存限额 | 128MB（manifest 可覆盖） | 见 §5 |
| 共享进程 RSS 上限 | 512MB | 见 §5 |

## 11. 里程碑

| 阶段 | 内容 | 完成标志 |
|---|---|---|
| **M0** | **实测**：20+ 插件 multi-host 雏形压测（§2 表）+ 信任模型定稿 | 真实数据决定做不做、省多少 |
| M1 | 协议 `plugin` 字段（独占忽略）+ (plugin,id) 复合路由 + SDK 双模式 | 独占行为不变，conformance 通过 |
| M2 | SharedHost + multi-host.mjs + 分组调度 + 生命周期矩阵（§7） | demo 插件共存活，全生命周期操作可用 |
| M3 | 内存治理三层 + 熔断降级 + WebUI 共享组标记 | 崩溃演练 + 降级演练 |
| M4 | 文档 + 压测报告 | M0 同口径复测 |

## 12. 风险

| 风险 | 对策 |
|---|---|
| 内存收益不达预期 | M0 一票否决 |
| 自报内存被谎报 | 信任模型 + 违约记录 + 降级 |
| uv 线程池被打满 | UV_THREADPOOL_SIZE 调大 + 文档 |
| 双模式 SDK 回归 | M1 独占路径零改动 + conformance 补用例 |

