> 来源：主仓库 `COHOST-SOAK.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# cohost 一天稳定性浸泡（2026-10-29）

## 测试范围

服务器 `10.0.0.58`，框架 `27a468d`，`cohost_enabled = true`，
`cohost_group_size = 6`。

首批只选 6 个纯 JS、无平台绑定依赖的插件进共享组：

```
echo
keyword-reply
trigger
what2eat
home-assistant
sleep-guard
```

排除：

- `ai-voice`：依赖 Python edge-tts
- `jm-download`：Python/外部运行时
- `pc`：spawn 本机 exe
- `cngal` / `fortune`：canvas 渲染链路
- 其余插件保持独占，作为对照

## 日志

采集任务 `QixinCohostSoak` 每 5 分钟跑一次，SYSTEM 身份，不受 RDP 断连影响。

**2026-10-29 19:23 因修复 metrics/共享内存重启过 QixinBot**：
`soak-20261029.jsonl` 是重启前基线；`soak-20261029-759ffda.jsonl` 是当前基线，
两段不能当成连续 24 小时。

```
C:\qqbot\data\cohost-soak\soak-20261029-759ffda.jsonl
C:\qqbot\data\cohost-soak\soak-20261030-759ffda.jsonl
C:\qqbot\data\cohost-soak\soak-20261029.jsonl   # 修复 metrics 之前的旧基线
C:\qqbot\data\cohost-soak\latest.json
C:\qqbot\data\cohost-soak\collect.ps1
```

每行包含：

```
时间、connected、插件总数/非 ready 数、每个插件状态
qixinbot/node 进程数、RSS/私有内存
metrics 窗口数
最近 8 条 WARN/ERROR
```

## 第二天复查

在本地跑：

```powershell
$env:QQBOT_PASS='1230'
python tools/ssh_exec.py "Get-Content C:\qqbot\data\cohost-soak\soak-20261029.jsonl -Tail 20"
python tools/ssh_exec.py "Get-Content C:\qqbot\data\cohost-soak\latest.json -Raw"
python tools/ssh_exec.py "Select-String -Path C:\qqbot\data\bot.log -Pattern 'level=ERROR|共享宿主|cohost' | Select-Object -Last 30"
```

看：

- `plugins_nonready` 是否一直为 0
- `process_count` 是否稳定（6 个 cohost 插件共用一个进程）
- `process_rss_mb` 是否走平，不持续上涨
- `recent_errors` 是否出现 `共享宿主` / 重启 / 超时
- bot.log 里 cohost 组是否反复死亡/重建

注意：共享组插件的 `rss` / 插件页 `memory_mb` 是**整个共享进程**的 RSS，6 个插件会显示同一个值，不能相加。

## 结束

第二天确认后停采集：

```powershell
schtasks /Delete /TN QixinCohostSoak /F
```

如需回退：

```toml
[plugin]
cohost_enabled = false
```

然后重启 QixinBot。

