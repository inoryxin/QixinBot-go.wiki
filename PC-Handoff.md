> 来源：主仓库 `PC-HANDOFF.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# PC 绠″ / 澶ц偉楸兼ā寮忎氦鎺?

杩欎唤鏄粰涓嬩竴涓?agent 鐨勭幇鍦鸿鏄庯紝鎸?PC 绔?鈫?妗嗘灦绔?鈫?娴嬭瘯 鈫?宸茬煡闂"鍒楁竻妤氥€?

## 1. 鎷撴墤

```
QQ
 鈫?OneBot WebSocket ws://127.0.0.1:3001
QixinBot锛?8锛孋:\qqbot锛?
 鈫?鎻掍欢 pc
 鈫?HTTP  http://10.0.0.99:3097  锛圔earer pc-7f3a91c2锛?
PC 绠″ pc-agent.exe锛堣€佸叕鐢佃剳锛?0.0.0.99锛夆€斺€?鐢熶骇瀹夎浣嶇疆 C:\Users\anzu\.dsh\bin\
 鈹溾攢 DSH web        http://127.0.0.1:3080  锛坧npm dsh web锛屼細寮规祻瑙堝櫒锛?
 鈹溾攢 ACP 妗?        tcp 0.0.0.0:3099       锛坱oken 111111锛岀洃鍚墍鏈夌綉鍗★級
 鈹斺攢 DSH meta       http://127.0.0.1:3098
```

## 2. PC 绔矾寰?

| 涓滆タ | 璺緞 |
|---|---|
| Go 绠″婧愮爜 | `C:\Users\anzu\Documents\xin\onebot-framework\tools\pc-agent\main.go` |
| **鐢熶骇 exe锛堝繀椤绘斁杩欙級** | `C:\Users\anzu\.dsh\bin\pc-agent.exe` |
| 宸ヤ綔鍖烘瀯寤轰骇鐗?| `tools\pc-agent\pc-agent.exe.devbuild`锛堟敼浜嗗悕锛岄槻鏃ц鍒掍换鍔¤鍚姩锛?|
| ACP 杩為€氭€ф祴璇曞伐鍏?| `onebot-framework\tools\test-acp.mjs`锛坄node test-acp.mjs`锛屾湰鏈鸿窇锛?|
| 绠″鏃ュ織 | `C:\Users\anzu\.dsh\logs\pc-agent.log` |
| DSH 浠撳簱 | `D:\deepseek\deepseek-harness` |
| DSH web 鍚姩 | `cd /d D:\deepseek\deepseek-harness` 鈫?`pnpm dsh web` |
| DSH web 鏃ュ織 | `C:\Users\anzu\.dsh\logs\dsh-web.out.log` |
| DSH 甯?token 鍦板潃 | `C:\Users\anzu\.dsh\web-url.txt` |
| ACP 妗ユ簮鐮?| `C:\Users\anzu\.dsh\acp-bridge.js` |
| ACP 妗ュ惎鍔ㄥ櫒 | `C:\Users\anzu\.dsh\dsh-acp-bridge.cmd` |
| ACP 妗ユ棩蹇?| `C:\Users\anzu\.dsh\acp-bridge.log` |
| ACP 褰撳墠浼氳瘽 | `C:\Users\anzu\.dsh\acp-active-session.json` |
| 鏃у惎鍔ㄩ」澶囦唤 | `C:\Users\anzu\.dsh\old-startup-backup` |

### 鈿狅笍 DSH 鍐欏彞鏌勭珵浜夛紙2026-10-27 绗簩鏅氭帓鏌ョ殑鏍瑰洜锛?

DSH 鐨勫瓨鍌ㄥ眰瀵规瘡涓細璇濇湁**璺ㄨ繘绋嬪啓鍙ユ焺锛坙ease锛?*锛氳皝鍏堟妸浼氳瘽鍔犺浇杩涜嚜宸辩殑杩愯鏃讹紝
璋佸氨鎸佹湁鍙ユ焺锛涘悗鏉ヨ€?resume 浼氭姤 `already owned by an active write handle`锛?32603锛?
message 鍙樉绀?"Internal error"锛岃鎯呭湪 error.data.details锛夈€?

`pnpm dsh web` 璧锋潵鍚庢祻瑙堝櫒鎭㈠鏍囩椤碉紝web 杩涚▼浼氭妸涓婃娲昏穬鐨勪細璇濆姞杞借繘 web 杩愯鏃?
骞舵姠璧板彞鏌?鈫?ACP 杩欒竟 resume 鎶?Internal error锛堟彃浠舵棫鐗堣褰撴垚鍔燂級鈫?prompt 鎶?
`unknown session`銆傝繖灏辨槸"杩涘叆澶ц偉楸煎悗绗竴娆¤璇濆嚭閿?鍒囦笉浜嗕細璇?鐨勭湡鐩搞€?

淇锛?026-10-27 05:38 鍏ㄩ儴閮ㄧ讲锛夛細

1. **acp-bridge.js 鍚姩鍗抽鍔犺浇**锛歴pawn ACP 瀛愯繘绋嬪悗绔嬪埢鐢ㄦˉ鑷繁鐨?id
   锛?00001+锛岄伩鍏嶅拰瀹㈡埛绔?id 鍐茬獊锛夊彂 initialize + session/resume锛堜細璇濆拰 cwd 璁板湪
   `acp-active-session.json`锛岀幇鍦ㄥ瓨 `{sessionId, cwd}`锛夈€?
   妗ユ棩蹇楅噷 `bridge bootstrap 900001: ok` = 棰勫姞杞芥垚鍔熴€?
2. **ensure-dsh 椤哄簭鍙嶈繃鏉?*锛氬厛璧锋ˉ锛堟姠鍙ユ焺锛夊啀璧?web銆傛棫娉ㄩ噴璇?妗ヤ緷璧?web 杩愯鏃?
   鏄敊鐨勶紝妗ュ崟鐙窇瀹屽叏姝ｅ父銆傚疄娴?ACP 鍏堟寔鏈夌殑浼氳瘽锛寃eb 閲嶅惎涔熸姠涓嶅洖鍘汇€?
3. **acp.mjs 閿欒甯﹁鎯?*锛欽SON-RPC error 鐨?data.details 鎷艰繘 message锛?
   鑳藉尯鍒?`already owned by an active write handle`锛堣 web 鍗犵敤锛夊拰鍏朵粬閿欒銆?
4. **鎻掍欢 relay 涓夌骇鑷剤锛坉shPrompt锛?*锛歱rompt 鎶?unknown session 鈫?
   鈶?resume 鍚庨噸璇?鈫?鈶?杩樹笉琛屽氨鐢ㄧ瀹?/shell 鏉€鎺?DSH web锛坮eleaseDshWeb锛夈€?
   resume銆佸啀璇曪紝鎴愬姛鍚庡悗鍙版妸缃戦〉鎷夊洖鏉?鈫?鈶?浠嶅け璐ユ墠鎶ラ敊銆?
5. **閫€鍑哄ぇ鑲ラ奔妯″紡浼氱湡姝ｉ噴鏀惧彞鏌?*锛歟xit() 缁欐ˉ鍙?`{control:"release"}`锛?
   妗ユ潃鎺?ACP 瀛愯繘绋嬪苟娓呯┖ `acp-active-session.json` 鐨?sessionId锛?
   DSH 缃戦〉灏辫兘鎵撳紑璇ヤ細璇濅簡锛堜笉鐒剁綉椤电鎶?褰撳墠浼氳瘽宸茶鍗犵敤"锛夈€?
   涓嬫杩涘叆澶ц偉楸兼ā寮忔椂 ensureAcp 浼氶噸鏂版媺璧峰瓙杩涚▼銆?

娉ㄦ剰锛氫細璇?id 鏈変袱绉嶅舰鎬侊紙ACP 寤虹殑鏄８ uuid锛岀綉椤靛缓鐨勫甫 `session-` 鍓嶇紑锛夛紝
resume/prompt 鐩存帴鐢ㄥ垪琛ㄨ繑鍥炵殑鍘熸牱 id 鍗冲彲銆備細璇濇爣棰樹互 DSH 鐨勪负鍑?
锛堟湰鍦版爣棰樺彧琛ョ己锛涢粯璁や細璇濆浐瀹氭樉绀恒€屽ぇ鑲ラ奔銆嶏級銆?

### 鈿狅笍 娌欑闄嶆潈闄烽槺锛?026-10-27 鎺掓煡涓€鏁存櫄鐨勬牴鍥狅級

杩欏彴鏈哄櫒瑁呬簡 OpenAI Codex锛坄CodexSandboxService`锛夛紝鍏舵矙绠变細鎶?*AI 宸ヤ綔鍖虹洰褰?
锛堝 `C:\Users\anzu\Documents\xin\...`锛夐噷缂栬瘧/鍑虹幇鐨?exe 杩涚▼鍘嬫垚浣庡畬鏁存€?
锛圠ow IL锛孲-1-16-4096锛?*锛屼笌鐖惰繘绋嬫棤鍏炽€佷笌鏂囦欢鍚嶆棤鍏炽€佸仠鎺夋湇鍔′篃鐓ф牱鐢熸晥銆?
浣庡畬鏁存€ц繘绋嬪啓涓嶄簡鐢ㄦ埛鐩綍 鈫?绠″鏃ュ織/涓婁紶/DSH web 杈撳嚭**鍏ㄩ儴闈欓粯澶辫触**
锛坄logf` 鍚炴帀 Access Denied锛夛紝鐪嬭捣鏉ュ氨鏄?鏃ュ織澶辫釜銆丏SH web 璧蜂笉鏉ャ€佹彃浠惰秴鏃?銆?

**瑙勫垯锛氱敓浜?exe 蹇呴』鏀惧湪宸ヤ綔鍖轰箣澶栵紙鐜板湪鏀?`C:\Users\anzu\.dsh\bin\`锛夈€?*
閲嶆柊缂栬瘧鍚庤鎷疯礉杩囧幓鍐嶅惎鍔紝缁濅笉瑕佺洿鎺ヤ粠宸ヤ綔鍖鸿窇銆?

绠″鍚姩鏃朵細鎶婂畬鏁存€х骇鍒啓杩涙棩蹇楋紙`process integrity: Medium锛堟甯革級(S-1-16-8192)`锛夛紝
鍑虹幇 LOW 灏辨槸鍙堣俯浜嗘矙绠便€傚彟澶栨敞鎰忥細浠?Git Bash 鐜閲岃窇 `whoami /groups` 浼氬懡涓?
Git 鑷甫鐨?whoami锛堜笉鏀寔 /groups锛夛紝鎵€浠ヤ唬鐮侀噷鐢?x/sys/windows 鐩存帴璇讳护鐗屻€?

## 3. PC 绔惎鍔ㄩ」

| 鍚姩椤?| 浣嶇疆 | 浣滅敤 |
|---|---|---|
| `PCAgent.lnk` | `Startup` 鏂囦欢澶?| 鐧诲綍鍚姩 pc-agent锛坱oken 鍦?`tools/pc-agent/token.txt`锛宨nstall.ps1 棣栨杩愯鏃堕殢鏈虹敓鎴愬苟鍐欏叆鍚姩椤癸級 |
| `dsh-acp-bridge.vbs` | `Startup` 鏂囦欢澶?| 闅愯棌绐楀彛鍚姩 ACP 妗ワ紙璋?`.dsh\dsh-acp-bridge.cmd`锛?|

鍚姩鐩綍锛歚C:\Users\anzu\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

**鏃ц鍒掍换鍔?`PCAgent` 宸插簾寮?*锛氫换鍔℃湰韬寚鍚戝伐浣滃尯 exe銆佷笖鏅€氭潈闄愭敼/鍒犱笉鍔?
锛圫et-ScheduledTask / Register-ScheduledTask / schtasks /change 鍏ㄩ儴鎷掔粷璁块棶锛夈€?
宸叉妸宸ヤ綔鍖?exe 鏀瑰悕涓?`.devbuild` 璁╁畠绌鸿浆銆?*寤鸿鏈夌┖鐢ㄧ鐞嗗憳鏉冮檺鍒犳帀瀹?*锛?
`schtasks /Delete /TN PCAgent /F`銆?

### ACP 妗ュ惎鍔ㄥ櫒鍐呭

```bat
@echo off
set DSH_HOME=C:\Users\anzu\.dsh
set DSH_PROFILE=web
set DSH_PROFILE_DIR=C:\Users\anzu\.dsh\profiles\web
"C:\Program Files\nodejs\node.exe" "C:\Users\anzu\.dsh\acp-bridge.js"
```

**蹇呴』甯?`DSH_PROFILE` / `DSH_PROFILE_DIR`**锛屽惁鍒?ACP 瀛愯繘绋嬩細閫€鍑猴紝鎻掍欢鐪嬪埌 `ACP 杩炴帴宸叉柇寮€`銆?

## 4. 妗嗘灦绔紙58锛?

| 涓滆タ | 璺緞 |
|---|---|
| QixinBot 瀹夎 | `C:\qqbot` |
| 閰嶇疆 | `C:\qqbot\config.toml` |
| 鎻掍欢杩愯鍖?| `C:\qqbot\data\plugins\pc` |
| 鎻掍欢浠ｇ爜 | `C:\qqbot\data\plugins\pc\app\index.js` + `acp.mjs` |
| 鎻掍欢璁剧疆 | `C:\qqbot\data\plugins\pc\data\settings.json`锛堝彧瀛橀潪榛樿鍊硷紝瀹屾暣鍊肩湅 WebUI API锛?|
| 鎻掍欢鐘舵€?| `C:\qqbot\data\plugins\pc\data\storage.json` |
| 妗嗘灦鏃ュ織 | `C:\qqbot\data\bot.log` |
| WebUI | `http://10.0.0.58:7801`锛坅dmin / qixin2026锛?|

鐢熸晥璁剧疆锛圵ebUI `GET /api/plugin/pc/settings` 閲岀殑 values锛屽潎姝ｇ‘鏃犻渶鏀癸級锛?
agentHost=10.0.0.99:3097锛宎cpHost=10.0.0.99锛宎cpPort=3099锛宎cpToken=111111锛?
metaPort=3098锛寃orkspace=C:\Users\anzu\Documents\xin锛宐ootTimeoutMs=180000锛?
promptTimeoutMs=7200000锛孒A 鐩稿叧涓夐」宸查厤銆?

### 鎻掍欢鐨勫叧閿満鍒讹紙2026-10-27 鏀硅繃锛?

- **瀹夸富瀵?`handle_message` 鏈?30 绉掔‖瓒呮椂**锛坒ramework `internal/plugin/manager.go`
  `msgTimeout := 30 * time.Second`锛夈€傝秴鏃朵細鎵?`鎻掍欢澶勭悊澶辫触 err=context deadline exceeded`锛?
  浣嗘彃浠惰繘绋嬪唴鐨?async 鍑芥暟浼氱户缁窇瀹屻€乺eply 浠嶈兘鍙戝嚭鍘汇€?
- 鍥犳 `杩涘叆澶ц偉楸兼ā寮廯锛堝彲鑳借窇鍑犲垎閽燂細HA 閫氱數銆佺瓑寮€鏈恒€佸垏绯荤粺銆佸喎鍚姩 DSH锛夊拰
  `relay()`锛圖SH 鍥炲鏈€闀?2 灏忔椂锛夐兘鐢?**`host.background(session, name, fn)`** 涓㈠悗鍙帮紝
  handle_message 绔嬪嵆杩斿洖銆?
- `dshServices(true)` 鐨?fetch 瓒呮椂 120s锛堢瀹舵渶鍧?60s 绛?web + 20s 绛夋ˉ锛夈€?

### 浼氳瘽鐘舵€?

瑙勫垯涓嶅彉锛氶粯璁や細璇?= `dsh.defaultSessionId`锛堢幇涓?cfdda243鈥︼紝鏍囬銆屽ぇ鑲ラ奔銆嶏級锛?
寮傚父閫€鍑?active=true 鎭㈠锛涙甯搁€€鍑?active=false銆侫CP 鎭㈠浼氳瘽鎶?
`session is already active` 灞炴甯革紝鎻掍欢褰撲綔鎴愬姛澶勭悊銆?

## 5. Agent API

澶达細`Authorization: Bearer pc-7f3a91c2`

```text
GET  /healthz
GET  /status
GET  /screen
GET  /dsh-url
POST /ensure-dsh?web=1
POST /open?url=...
POST /action?action=shutdown|restart|sleep|hibernate|lock|logoff
POST /upload?name=...
GET  /file?path=...
POST /shell      {"command":"powershell 璇彞"}
```

`/ensure-dsh?web=1`锛?099 娌¤捣鍒欏厛娓呮畫鐣欏啀璺?`.dsh\dsh-acp-bridge.cmd`锛堟ˉ璧锋潵鍚庤嚜宸遍鍔犺浇
涓婃娲昏穬浼氳瘽锛岀瓑 20s锛夆啋 3080 娌¤捣鍒?`cmd /c pnpm dsh web`锛堝伐浣滅洰褰?D:\deepseek\deepseek-harness锛?
绛?60s锛夆啋 杩斿洖 `{bridge:{ready,started}, web:{ready,started,url}}`銆?

## 6. 閮ㄧ讲

### 閲嶆柊鏋勫缓/閮ㄧ讲 PC 绠″

```powershell
. C:\Users\anzu\Documents\xin\tools\go-env.ps1
go build -ldflags="-H=windowsgui" -o tools\pc-agent\pc-agent.exe .\tools\pc-agent
Get-Process pc-agent -ErrorAction SilentlyContinue | Stop-Process -Force
Copy-Item tools\pc-agent\pc-agent.exe C:\Users\anzu\.dsh\bin\pc-agent.exe -Force
$token = (Get-Content C:\Users\anzu\Documents\xin\onebot-framework\tools\pc-agent\token.txt -Raw).Trim()
Start-Process C:\Users\anzu\.dsh\bin\pc-agent.exe -ArgumentList '-port 3097',"-token $token" -WorkingDirectory C:\Users\anzu\.dsh\bin -WindowStyle Hidden
# 鐪嬫棩蹇楃涓€琛岋細process integrity 蹇呴』鏄?Medium锛?
Get-Content C:\Users\anzu\.dsh\logs\pc-agent.log -Tail 3
```

### 閲嶆柊鎵撳寘/閮ㄧ讲鎻掍欢

```powershell
# 娉ㄦ剰瑕佺敤 pwsh 7 璺戯紙powershell 5.1 鎸?GBK 璇?deploy.ps1 浼氱偢锛?
.\bin\qixinpack.exe pack dist\pc -out plugins\pc.anzu -key plugin-signing.priv
$env:QQBOT_PASS='1230'
pwsh -NoProfile -ExecutionPolicy Bypass -File tools\deploy.ps1 -PluginsOnly   # 鐑噸杞?
# 鎴栧叏閲忥細pwsh -File tools\deploy.ps1 -SkipBuild
```

## 7. 褰撳墠鐘舵€佷笌鎺掓煡椤哄簭

2026-10-27 05:25 宸插叏閮ㄤ慨澶嶅苟楠岃瘉锛?

- 绠″ 3097 / DSH web 3080 / 妗?3099+meta 3098 鍏ㄩ儴鍦ㄧ嚎锛屽畬鏁存€?Medium
- 妗ュ惎鍔ㄥ嵆棰勫姞杞藉ぇ鑲ラ奔浼氳瘽锛坄bridge bootstrap 900001/900002: ok`锛夛紝web 鎶笉鍒板彞鏌?
- `ensure-dsh` 蹇矾寰?0.02s 杩斿洖鍏?ready锛涘喎鍚姩 ~4s
- `node tools\test-acp.mjs`锛歩nitialize OK銆乺esume cfdda243锛坅lready active=姝ｅ父锛夈€乸rompt OK
- 浠?58 娴嬶細3097/3099 鍙揪銆?status 鍏?true
- 鎻掍欢宸查儴缃诧細enter/relay 鍏ㄩ儴鍚庡彴鍖?+ unknown-session 鑷姩閲嶈瘯锛坒eatures=13锛?
- 寮圭獥宸叉秷闄わ紙CREATE_NO_WINDOW + 寮€鏈烘ˉ璧?.vbs锛?

QQ 鍙戙€岃繘鍏ュぇ鑲ラ奔妯″紡銆嶉鏈熷洖澶嶉摼锛?
`澶ц偉楸兼ā寮忓惎鍔ㄤ腑鈥 鈫?`姝ｅ湪杩炴帴 DSH鈥 鈫?`澶ц偉楸兼ā寮忓凡鎺ョ锛屽綋鍓嶄細璇濓細澶ц偉楸硷紙cfdda243锛塦

澶辫触鏃剁湅锛?

```powershell
Get-Content C:\Users\anzu\.dsh\logs\pc-agent.log -Tail 50   # 棣栫湅 process integrity 琛?
Get-Content C:\Users\anzu\.dsh\logs\dsh-web.out.log -Tail 50
Get-Content C:\Users\anzu\.dsh\acp-bridge.log -Tail 50
```

杩滅锛?

```powershell
# 58 涓?
Select-String -Path C:\qqbot\data\bot.log -Pattern 'plugin=pc' | Select-Object -Last 30
```

甯歌鏁呴殰瀵瑰簲锛?

| 鐥囩姸 | 鍘熷洜 |
|---|---|
| pc-agent.log 娌℃柊琛?/ integrity=LOW | 娌欑闄嶆潈锛氱‘璁?exe 鏄粠 `.dsh\bin` 鍚姩鐨?|
| dsh web started 浣?3080 涓嶈捣 | 鐪?dsh-web.out.log锛沺npm/node 涓嶅湪 PATH 鎴栧伐浣滃尯涓嶅 |
| ACP 杩炴帴宸叉柇寮€ / Internal error | 鍏堢湅妗ユ棩蹇?`bridge bootstrap` 琛岋紱澶氬崐鏄?web 鎶簡鍙ユ焺鎴栦細璇濊嚜韬崯鍧?|
| prompt 鎶?unknown session | 浼氳瘽娌″姞杞借繘 ACP 杩愯鏃讹紱妗ラ鍔犺浇澶辫触鎴栧垏鍒颁簡鎹熷潖浼氳瘽锛岄噸璇曟満鍒朵細鍏滀竴娆?|
| 寮归粦妗?| 涓嶈鍐嶅嚭鐜帮細startDetached 宸茬敤 CREATE_NO_WINDOW锛屽紑鏈烘ˉ璧?.vbs 闅愯棌 |
| 鎻掍欢 err=context deadline exceeded | 鍚屾璺戜簡闀夸换鍔★細蹇呴』 host.background |

