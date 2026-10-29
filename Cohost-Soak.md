> 来源：主仓库 `COHOST-SOAK.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# cohost 涓€澶╃ǔ瀹氭€ф蹈娉★紙2026-10-29锛?

## 娴嬭瘯鑼冨洿

鏈嶅姟鍣?`10.0.0.58`锛屾鏋?`27a468d`锛宍cohost_enabled = true`锛?
`cohost_group_size = 6`銆?

棣栨壒鍙€?6 涓函 JS銆佹棤骞冲彴缁戝畾渚濊禆鐨勬彃浠惰繘鍏变韩缁勶細

```
echo
keyword-reply
trigger
what2eat
home-assistant
sleep-guard
```

鎺掗櫎锛?

- `ai-voice`锛氫緷璧?Python edge-tts
- `jm-download`锛歅ython/澶栭儴杩愯鏃?
- `pc`锛歴pawn 鏈満 exe
- `cngal` / `fortune`锛歝anvas 娓叉煋閾捐矾
- 鍏朵綑鎻掍欢淇濇寔鐙崰锛屼綔涓哄鐓?

## 鏃ュ織

閲囬泦浠诲姟 `QixinCohostSoak` 姣?5 鍒嗛挓璺戜竴娆★紝SYSTEM 韬唤锛屼笉鍙?RDP 鏂繛褰卞搷銆?

**2026-10-29 19:23 鍥犱慨澶?metrics/鍏变韩鍐呭瓨閲嶅惎杩?QixinBot**锛?
`soak-20261029.jsonl` 鏄噸鍚墠鍩虹嚎锛沗soak-20261029-759ffda.jsonl` 鏄綋鍓嶅熀绾匡紝
涓ゆ涓嶈兘褰撴垚杩炵画 24 灏忔椂銆?

```
C:\qqbot\data\cohost-soak\soak-20261029-759ffda.jsonl
C:\qqbot\data\cohost-soak\soak-20261030-759ffda.jsonl
C:\qqbot\data\cohost-soak\soak-20261029.jsonl   # 淇 metrics 涔嬪墠鐨勬棫鍩虹嚎
C:\qqbot\data\cohost-soak\latest.json
C:\qqbot\data\cohost-soak\collect.ps1
```

姣忚鍖呭惈锛?

```
鏃堕棿銆乧onnected銆佹彃浠舵€绘暟/闈?ready 鏁般€佹瘡涓彃浠剁姸鎬?
qixinbot/node 杩涚▼鏁般€丷SS/绉佹湁鍐呭瓨
metrics 绐楀彛鏁?
鏈€杩?8 鏉?WARN/ERROR
```

## 绗簩澶╁鏌?

鍦ㄦ湰鍦拌窇锛?

```powershell
$env:QQBOT_PASS='1230'
python tools/ssh_exec.py "Get-Content C:\qqbot\data\cohost-soak\soak-20261029.jsonl -Tail 20"
python tools/ssh_exec.py "Get-Content C:\qqbot\data\cohost-soak\latest.json -Raw"
python tools/ssh_exec.py "Select-String -Path C:\qqbot\data\bot.log -Pattern 'level=ERROR|鍏变韩瀹夸富|cohost' | Select-Object -Last 30"
```

鐪嬶細

- `plugins_nonready` 鏄惁涓€鐩翠负 0
- `process_count` 鏄惁绋冲畾锛? 涓?cohost 鎻掍欢鍏辩敤涓€涓繘绋嬶級
- `process_rss_mb` 鏄惁璧板钩锛屼笉鎸佺画涓婃定
- `recent_errors` 鏄惁鍑虹幇 `鍏变韩瀹夸富` / 閲嶅惎 / 瓒呮椂
- bot.log 閲?cohost 缁勬槸鍚﹀弽澶嶆浜?閲嶅缓

娉ㄦ剰锛氬叡浜粍鎻掍欢鐨?`rss` / 鎻掍欢椤?`memory_mb` 鏄?*鏁翠釜鍏变韩杩涚▼**鐨?RSS锛? 涓彃浠朵細鏄剧ず鍚屼竴涓€硷紝涓嶈兘鐩稿姞銆?

## 缁撴潫

绗簩澶╃‘璁ゅ悗鍋滈噰闆嗭細

```powershell
schtasks /Delete /TN QixinCohostSoak /F
```

濡傞渶鍥為€€锛?

```toml
[plugin]
cohost_enabled = false
```

鐒跺悗閲嶅惎 QixinBot銆?

