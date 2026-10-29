> 来源：主仓库 `DEPLOY.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 閮ㄧ讲璇存槑

<!-- TOC-BEGIN -->
**鐩綍**

- [鏋勫缓涓庢鏌(#鏋勫缓涓庢鏌?
- [閰嶇疆鐑噸杞絔(#閰嶇疆鐑噸杞?
- [鍐呭瓨鎬庝箞鐪侊紙2G 灏忔満鍣級](#鍐呭瓨鎬庝箞鐪?g-灏忔満鍣?
- [瀹夊叏杈圭晫锛堥儴缃插墠蹇呰锛塢(#瀹夊叏杈圭晫閮ㄧ讲鍓嶅繀璇?
- [鏋勫缓](#鏋勫缓)
- [鐩爣鏈哄櫒](#鐩爣鏈哄櫒)
- [杩滅鐩綍](#杩滅鐩綍)
- [杩涚▼绠＄悊](#杩涚▼绠＄悊)
- [涓€閿儴缃诧紙鏈湴鎵ц锛塢(#涓€閿儴缃叉湰鍦版墽琛?
- [鎵嬪姩鎿嶄綔](#鎵嬪姩鎿嶄綔)
- [閰嶇疆](#閰嶇疆)
- [鎺у埗鍙癩(#鎺у埗鍙?
- [鏇存柊鎻掍欢鐨勬祦绋媇(#鏇存柊鎻掍欢鐨勬祦绋?
- [Linux 閮ㄧ讲](#linux-閮ㄧ讲)
- [鍏变韩杩愯鏃跺涓伙紙榛樿寮€锛屽皬鍐呭瓨鏈嶅姟鍣級](#鍏变韩杩愯鏃跺涓婚粯璁ゅ紑灏忓唴瀛樻湇鍔″櫒)
- [澶囦唤涓庢仮澶峕(#澶囦唤涓庢仮澶?
- [鑷剤鏈哄埗锛堟鏋朵細鑷繁鎵涚殑锛屼笉鐢ㄤ汉绠★級](#鑷剤鏈哄埗妗嗘灦浼氳嚜宸辨墰鐨勪笉鐢ㄤ汉绠?
- [鎺掗敊](#鎺掗敊)

<!-- TOC-END -->


## 鏋勫缓涓庢鏌?

- 鏋勫缓锛歚.\tools\build.ps1`锛堜骇鐗?`bin/qixinbot.exe`锛?
- 鎻愪氦鍓嶈窇 `.\tools\check.ps1`锛坴et + test锛夛紱閮ㄧ讲鐓ф棫 `.\tools\deploy.ps1`
- 浠庢棫鐗堟湰鍗囩骇锛歚data/idle.json`銆乣data/idle-switch.json`銆乣data/tasks.json`
  宸蹭笉鍐嶄娇鐢紙浼戠湢/妗嗘灦瀹氭椂宸插垹闄わ級锛屽彲浠ュ垹鎺?

## 閰嶇疆鐑噸杞?

鏀?`config.toml` **涓嶇敤閲嶅惎**锛? 绉掑唴鑷姩鐢熸晥锛夌殑鐑瓧娈碉細
`[log] level`銆乣[log] gate_debug`銆乣[send] interval_ms`銆乣[send] allow_groups`銆?
鍏朵綑瀛楁锛堣处鍙枫€佸崗璁鍦板潃绛夐渶瑕侀噸杩烇級鏀逛簡浠嶈閲嶅惎銆?
閰嶇疆瑙ｆ瀽澶辫触鏃舵部鐢ㄦ棫閰嶇疆骞惰 WARN锛屾枃浠舵敼涓€鍗婁篃涓嶄細鎶?bot 鏀规寕銆?

## 鍐呭瓨鎬庝箞鐪侊紙2G 灏忔満鍣級

瀹炴祴锛氭鏋舵湰韬害 22 MB锛屾瘡涓?Node 鎻掍欢甯搁┗ 10~40 MB锛堝彇鍐充簬鎻掍欢鍜岃繍琛屾椂闀匡級銆?

灏忓唴瀛樻満鍣ㄥ缓璁細

```toml
[plugin]
# 闄愬埗姣忎釜 Node 鎻掍欢鐨勫爢涓婇檺锛岄槻姝㈣窇涓€澶╁悗娑ㄥ埌鍑犲崄 MB
node_options = "--max-old-space-size=96"
```

- 鍙惎鐢ㄧ湡姝ｈ鐢ㄧ殑鎻掍欢锛坄/plugins` 椤靛彲鐩存帴绂佺敤锛?
- canvas / fortune 杩欑被甯﹀ぇ璧勬簮鐨勬彃浠舵渶鍗犲唴瀛橈紝涓嶇敤灏辩
- 瀹炲湪涓嶅灏卞彧鑳藉姞鍐呭瓨锛?3 涓?Node 鎻掍欢鍏ㄥ紑涓嶉€傚悎 2G 鏈哄櫒
- 姣忔櫄閲嶅惎涓€娆′篃鑳芥妸 Node 鍫嗛噴鏀惧洖鍩虹嚎

## 瀹夊叏杈圭晫锛堥儴缃插墠蹇呰锛?

- **瀹夎鎻掍欢 = 鎺堜簣浠ｇ爜鎵ц鏉冮檺**锛氭彃浠舵槸鐙珛杩涚▼锛屼絾浠ユ満鍣ㄤ汉杩涚▼鐨勭郴缁熸潈闄愯繍琛岋紝鑳借鐜鍙橀噺鍜?data 鐩綍锛涘彧瀹夎鍙俊鏉ユ簮鐨?`.anzu`銆?
- 绛惧悕锛氶厤缃簡 `[plugin] trusted_keys` 鍚庯紝娌℃湁鍙俊鍏挜鎴栧叕閽ユ牸寮忛敊璇細**鎷掔粷瀹夎**锛屼笉浼氶潤榛樿烦杩囨牎楠屻€?
- 鑱婂ぉ鍥剧墖浠ｇ悊锛氬彧鍏佽鍏綉 http/https锛?0/443锛夛紝鎷掔粷鏈満/鍐呯綉/鍏冩暟鎹湴鍧€锛屽彧杩斿洖鍡呮帰涓哄浘鐗囩殑鍐呭骞跺甫 `nosniff`銆?
- WebUI锛氶粯璁ゅ瘑鐮佸姟蹇呬慨鏀癸紱閰嶇疆閲屽彲鍐欐槑鏂囷紙璇诲彇鏃跺氨鍦板搱甯岋級锛屾帶鍒跺彴鏀瑰瘑鍚庤惤鐩樼殑鏄?PBKDF2 鍝堝笇锛?
  鏈厤缃瘑鐮佹椂姣忔鍚姩鐢熸垚涓存椂瀵嗙爜锛屽啓杩?data/webui-password.txt锛?600锛夛紝**涓嶈繘鏃ュ織**锛岀櫥褰曞悗璇峰敖蹇敼鎺夈€?
- 浼氳瘽锛氶€€鍑虹櫥褰曞彧鎺ュ彈 POST锛堥〉闈笂鏄〃鍗曟寜閽級锛涗細璇濅护鐗屼娇鐢ㄧ郴缁熼殢鏈烘暟锛岄殢鏈烘暟涓嶅彲鐢ㄦ椂鐧诲綍鐩存帴绂佺敤銆?
- CSRF锛氭墍鏈夊啓鎿嶄綔鏍￠獙鍚屾簮 Origin + 浼氳瘽缁戝畾鐨?CSRF Token锛堣〃鍗?`_csrf` / 璇锋眰澶?`X-CSRF-Token`锛夛紱閫€鍑虹櫥褰曚細绔嬪嵆钀界洏鍒犻櫎浼氳瘽锛屾敼瀵嗙爜浼氭挙閿€鍏朵粬浼氳瘽銆?
- 鎺у埗鍙?HTTP锛歊eadHeaderTimeout 5s銆丷eadTimeout 30s銆両dleTimeout 120s銆佽姹傚ご涓婇檺 1MB銆?
- 閰嶇疆淇濆瓨锛氬涓鐞嗛〉闈㈠悓鏃朵繚瀛樹細涓茶鍖栵紙鐙珛涓存椂鏂囦欢 + 鍘熷瓙鏇挎崲锛夛紝涓嶄細浜掔浉鎴柇銆?
- 闈炴秷鎭簨浠讹紙notice/request锛夎蛋鏈夌晫闃熷垪锛?56锛夊紓姝ュ鐞嗭細**鏋佺鎯呭喌涓嬩細涓㈠純**骞惰褰?`dropped` 璁℃暟锛涢渶瑕佷笉涓簨浠剁殑涓氬姟璇风敤鎻掍欢杞鍋氳ˉ鍋裤€?
- `config.toml` 淇濆瓨涓轰粎鎵€鏈夎€呭彲璇诲啓锛?600锛夛紝閲岄潰鍙兘鏈夎处鍙峰嚟鎹€?

## 鏋勫缓

```powershell
go build -o bin/qixinbot.exe ./cmd/bot
```

鎻掍欢甯搁┗锛屽畾鏃跺叏閮ㄧ敱鎻掍欢鑷繁绠＄悊锛坄setInterval` / `setTimeout`锛夛紱manifest 涓嶆敮鎸?`[[schedule]]`銆?

## 鐩爣鏈哄櫒

| 椤?| 鍊?|
|---|---|
| 涓绘満 | `10.0.0.58`锛圖ESKTOP-P2U69JJ锛學indows 10 19045锛孉MD64锛?|
| 鐧诲綍 | SSH锛岀敤鎴?`server` |
| 閮ㄧ讲鐩綍 | `C:\qqbot` |
| 鍗忚绔?| SnowLuma锛宍C:\Users\server\Desktop\SnowLuma`锛學S `127.0.0.1:3001` |
| 浠ょ墝 | `<浣犵殑 OneBot 浠ょ墝>`锛圵S 鍜?HTTP 閮界敤杩欎釜锛?|
| 鎺у埗鍙?| `http://<鏈嶅姟鍣?:7801`锛岃处鍙峰瘑鐮佸湪 `config.toml` 鐨?`[web]` 閲?|

### mock 鍗忚绔殑鎵嬪姩鎺ㄩ€?

`mock-onebot` 闄や簡鎸?`-text` 鑷姩鎺紝杩樻湁涓?HTTP 绔偣鍙互闅忔椂鎺細

```powershell
# 鎺ㄥ埌榛樿缇?
curl "http://127.0.0.1:3001/push?text=/help"

# 鎸囧畾缇ゅ拰鐢ㄦ埛锛堟祴澶氱兢骞跺彂鐢級
curl "http://127.0.0.1:3001/push?text=/echo+hi&group=1001&user=10001"
curl "http://127.0.0.1:3001/push?text=/echo+hi&group=2002&user=10002"

# 甯?@ 鎴栧浘鐗?
curl "http://127.0.0.1:3001/push?text=浣犲ソ&at=1"
curl "http://127.0.0.1:3001/push?text=&image=https://example.com/a.png"

# 绉佽亰
curl "http://127.0.0.1:3001/push?text=/help&private=1"
```

**鐢ㄩ€?*锛歚qixinpack verify` 灏辨槸闈犺繖涓鐐规帹娑堟伅鐨勩€?

## 杩滅鐩綍

```
C:\qqbot\
鈹溾攢鈹€ bin\qixinbot.exe      涓荤▼搴?
鈹溾攢鈹€ bin\qixinpack.exe     鎵撳寘宸ュ叿
鈹溾攢鈹€ plugins\              鎶曟斁鍖猴細鍙斁 .anzu
鈹?  鈹溾攢鈹€ echo.anzu
鈹?  鈹斺攢鈹€ weather.anzu
鈹溾攢鈹€ sdk\node\qixin.mjs    Node 閫傞厤鍣紙妗嗘灦浼氬鍒惰繘姣忎釜鎻掍欢鐨?_sdk/锛?
鈹溾攢鈹€ data\
鈹?  鈹溾攢鈹€ plugins\<id>\     杩愯鍖猴紙瑙ｅ帇鍚庣殑鎻掍欢锛?
鈹?  鈹?  鈹溾攢鈹€ app\          鏈綋
鈹?  鈹?  鈹溾攢鈹€ deps\         渚濊禆
鈹?  鈹?  鈹溾攢鈹€ data\         杩愯鏃舵暟鎹紙鍗囩骇淇濈暀锛?
鈹?  鈹?  鈹溾攢鈹€ web\          璁剧疆椤?
鈹?  鈹?  鈹斺攢鈹€ install.json  瀹夎鍏冧俊鎭?
鈹?  鈹溾攢鈹€ plugins-state.json 鍚敤/绂佺敤鐘舵€?
鈹?  鈹溾攢鈹€ overrides.json     鏉冮檺涓?/help 瑕嗙洊
鈹?  鈹溾攢鈹€ audit\             瀹¤鏃ュ織锛堟寜澶?JSONL锛?
鈹?  鈹溾攢鈹€ chat.json          鑱婂ぉ闈㈡澘鐨勬渶杩戞秷鎭紙閲嶅惎淇濈暀锛?
鈹?  鈹溾攢鈹€ bot.log / bot-*.log   # 鎸?8MB 杞浆锛岀暀 4 浠藉巻鍙?
鈹?  鈹斺攢鈹€ stderr.log
鈹溾攢鈹€ config.toml
鈹斺攢鈹€ start.bat
```

鏂拌鐨勬彃浠?*榛樿鏈惎鐢?*锛岄渶瑕佸湪 WebUI 閲岀偣銆屽惎鐢ㄣ€嶃€?

## 杩涚▼绠＄悊

鐢?Windows 璁″垝浠诲姟 **QixinBot**锛坄ONSTART`锛屼互 `server` 韬唤杩愯锛屾渶楂樻潈闄愶級銆?

```powershell
# 杩滅鎵ц锛坰sh 涓婂幓鎴?RDP 鎵撳紑 PowerShell锛?
schtasks /Run   /TN "QixinBot"     # 鍚姩锛堝凡鍦ㄨ窇浼氱洿鎺ラ€€鍑猴級
schtasks /End   /TN "QixinBot"     # 鍋滄
Stop-Process -Name qixinbot -Force # 寮烘潃
Get-Process qixinbot               # 鐪嬬姸鎬?
Get-Content C:\qqbot\data\stderr.log -Encoding UTF8 -Tail 30   # 鐪嬫棩蹇?
```

> 娉ㄦ剰锛歚Get-Content` 蹇呴』鍔?`-Encoding UTF8`锛屽惁鍒欎腑鏂囦贡鐮併€?

**涓轰粈涔堢敤璁″垝浠诲姟**锛氶€氳繃 SSH 鐢?`Start-Process` 璧风殑杩涚▼锛屽湪 SSH 浼氳瘽缁撴潫鏃朵細琚竴璧锋潃鎺夛紙Windows OpenSSH 鐨勪綔涓氬璞¤涓猴級銆傝鍒掍换鍔′笉渚濊禆浼氳瘽銆?

## 涓€閿儴缃诧紙鏈湴鎵ц锛?

```powershell
$env:QQBOT_PASS = '1230'
cd C:\Users\anzu\Documents\xin\onebot-framework
.\tools\deploy.ps1                 # 缂栬瘧 + 涓婁紶 + 閲嶅惎
.\tools\deploy.ps1 -SkipBuild      # 鍙笂浼?+ 閲嶅惎
.\tools\deploy.ps1 -PluginsOnly    # 鍙洿鏂版彃浠?
.\tools\deploy.ps1 -WithConfig     # 杩?config.toml 涓€璧疯鐩栵紙榛樿涓嶅姩杩滅閰嶇疆锛?
```

> 榛樿**涓嶈鐩栬繙绔?`config.toml`**銆傚洜涓?WebUI 鐨勩€岃繛鎺ヨ缃€嶄篃浼氬啓杩欎釜鏂囦欢锛?
> 姣忔閮ㄧ讲閮藉啿鎺変細鎶婄嚎涓婃敼鐨?ws_url/token 寮勪涪銆傝寮哄埗鍚屾鏈湴閰嶇疆鏃跺姞 `-WithConfig`銆?

鑴氭湰鍋氬洓浠朵簨锛氭湰鍦扮紪璇?鈫?SFTP 涓婁紶 鈫?杩滅▼鏉€鏃ц繘绋?鈫?璺戣鍒掍换鍔°€?

## 鎵嬪姩鎿嶄綔

```powershell
# 鎵ц杩滅鍛戒护
$env:QQBOT_PASS = '1230'
C:\Python314\python.exe tools\ssh_exec.py "Get-Process qixinbot"

# 浼犲崟涓枃浠?
C:\Python314\python.exe tools\ssh_put.py plugins\echo\index.js C:/qqbot/plugins/echo/index.js
```

瀵嗙爜浠?`QQBOT_PASS` 鐜鍙橀噺璇伙紝涓嶈惤鐩樸€?

## 閰嶇疆

`deploy/config.toml` 鏄敓浜ч厤缃簮锛屾敼瀹岄噸鏂颁笂浼狅細

```powershell
C:\Python314\python.exe tools\ssh_put.py deploy\config.toml C:/qqbot/config.toml
```

鍏抽敭椤癸細

```toml
[[accounts]]
id = "main"
ws_url = "ws://127.0.0.1:3001"
access_token = "<浣犵殑 OneBot 浠ょ墝>"

[owner]
users = []        # 濉嚜宸?QQ 鍙峰悗鍙敤 /plugins锛堝垪鎻掍欢鐘舵€侊級锛屼笖涓嶅彈鏉冮檺闄愬埗
```

鍙湁涓€涓?QQ锛屾墍浠ュ彧鍐欎竴缁?`[[accounts]]`銆?

## 鎺у埗鍙?

宸ュ叿闈㈡澘宸茬Щ鍒版彃浠惰鎯呴〉锛堝０鏄?`use_tools = true` 鐨勬彃浠舵墠鏄剧ず锛夛紝妗嗘灦瀵艰埅閲屼笉鍐嶆湁鍗曠嫭鐨勩€屽伐鍏枫€嶉〉銆?

娴忚鍣ㄦ墦寮€ `http://10.0.0.58:7801`锛岀敤璐﹀彿瀵嗙爜鐧诲綍锛堥厤缃湪 `deploy/config.toml` 鐨?`[web]`锛夛細

```toml
[web]
addr = "0.0.0.0:7801"
username = "admin"
password = "<鎺у埗鍙板瘑鐮?"
```

鐧诲綍鍚庢槸 7 澶╂湁鏁堢殑 cookie 浼氳瘽锛屽彸涓婅鍙€€鍑恒€傚瘑鐮佺暀绌烘椂姣忔鍚姩浼氱敓鎴愪复鏃跺瘑鐮佸苟鎵撳嵃鍒版棩蹇椼€?

鍏釜鏉垮潡锛?

| 鏉垮潡 | 鍐呭 |
|---|---|
| 姒傝 | 杩愯鏃堕暱銆?*杩愯鏃剁幆澧?*锛圢ode/Python 瑁呮病瑁咃級銆佽繛鎺ョ姸鎬併€?*鏈嶅姟鎻掍欢**銆佹櫘閫氭彃浠躲€佹渶杩戦敊璇?|
| 杩炴帴 | 鏀?OneBot 鍦板潃/浠ょ墝锛屼繚瀛樺悗閲嶅惎鐢熸晥 |
| 鏉冮檺 | **涓讳汉 QQ**锛堟鏋剁骇锛夈€佹瘡涓彃浠剁殑 QQ/缇ょ櫧鍚嶅崟銆佸墠缂€鍜?@ 涓嬮檺銆佽鑹茶姹?|
| 鎻掍欢 | 閲嶈浇/鍚敤/绂佺敤/鍒犻櫎銆?*浼樺厛绾?*銆佷笂浼?.anzu |
| 瀹¤ | 璋佸湪浠€涔堟椂鍊欍€佸鍝釜浼氳瘽鍋氫簡浠€涔?|
| 鎸囦护 | 鎺у埗 /help 閲屾樉绀哄摢浜涙彃浠跺拰鍛戒护 |
| 鏃ュ織 | 鏈€杩?1000 鏉★紝鎸夌骇鍒繃婊わ紝2 绉掑埛鏂?|
| 鑱婂ぉ | 鐪嬫秷鎭祦銆佸彂娑堟伅銆佸浘鐗囦唬鐞?|

### 杩愯鏃剁幆澧?

姒傝椤甸《閮ㄦ樉绀?Node.js / Python 鐗堟湰鍜?*鏉ユ簮**锛堟鏋惰嚜甯?/ 绯荤粺 PATH锛夈€?
妗嗘灦鑷甫鐨勮繍琛屾椂浠庛€屼緷璧栥€嶉〉涓婁紶 `runtime-*.anzu` 瀹夎锛岃嚜甯﹀叡浜緷璧栧拰瀛椾綋銆?

```
Node.js 24.20.0      Python 3.12.10
鏉ユ簮锛氭鏋惰嚜甯?       鏉ユ簮锛氭鏋惰嚜甯?
```

鏈満鐢ㄤ笉浜嗙殑骞冲彴鍖呬細琚嫆缁濆畨瑁咃紝鍚姩鏃朵篃浼氭竻鎺?`data/runtimes` 閲岀殑娈嬬暀銆?

**Windows 搴旂敤鍟嗗簵鐨?python 鏄崰浣嶇**鈥斺€旀枃浠跺瓨鍦ㄣ€乣where` 鑳芥煡鍒帮紝
浣嗙湡鐨勬墽琛屼細杩斿洖 9009銆傛鏋朵細璇曡窇 `python --version` 鏉ヨ瘑鍒繖绉嶆儏鍐点€?

Python 鎻掍欢鍔犺浇鏃跺鏋滅幆澧冧笉婊¤冻锛岀姸鎬佷細鏄?`missing_runtime`锛岄敊璇俊鎭噷鍐欐槑鍘熷洜鍜屼慨娉曘€?

鏉冮檺鍜屾寚浠ゆ樉绀虹殑淇敼瀛樺湪 `data/overrides.json`锛屼紭鍏堢骇楂樹簬 `plugin.toml` 閲岀殑澹版槑銆?

鏀瑰瘑鐮侊細杩涖€岃繛鎺ャ€嶉〉涓嬫柟鐨勩€岀櫥褰曞瘑鐮併€嶈〃鍗曪紝鏀瑰畬绔嬪嵆鐢熸晥锛堜細鍐欏洖 config.toml锛夈€?
蹇樹簡瀵嗙爜灏辩湅杩滅 `C:\qqbot\config.toml` 鐨?`[web] password`銆?

### 鏂數/閲嶅惎鑷惎

58 杩欏彴鏈哄櫒鐜板湪鐨勮嚜鍚摼锛?

1. Windows 寮€鏈?鈫?鑷姩鐧诲綍 `server`锛坄AutoAdminLogon=1`锛屽瘑鐮佸瓨鍦?Winlogon 娉ㄥ唽琛級
2. `QixinBot` 璁″垝浠诲姟锛堝紑鏈哄惎鍔級鎷夎捣 `C:\qqbot\bin\qixinbot.exe`
3. 鐢ㄦ埛鍚姩鐩綍 `Startup\qixin-autostart.cmd`锛氬惎鍔?QQ 鈫?绛?45 绉?鈫?鍚姩 SnowLuma
4. SnowLuma 鐧诲綍 QQ 鍚庣洃鍚?`3001`锛孮ixinBot 鑷姩閲嶈繛

鏃х殑 `onebot-bot` 璁″垝浠诲姟宸茬鐢紝閬垮厤鎶?`7801`銆?

SnowLuma 蹇呴』寮€鑷姩娉ㄥ叆锛歚config/runtime.json` 閲?`hookAutoLoad: true`锛屽惎鍔ㄨ剼鏈噷涔熻 `SNOWLUMA_HOOK_AUTOLOAD=1`锛涘惁鍒欏紑鏈哄悗瑕佹墜鍔ㄣ€岃繘绋嬫敞鍏ャ€嶏紝3001 涓嶄細鑷繁璧锋潵銆?

鏂數鍚庝富鏉?RTC 鍙兘婕傜Щ锛宍w32time` 宸茶涓鸿嚜鍔ㄥ苟鍚屾 `ntp.aliyun.com` / `time.windows.com`锛涘畾鏃剁被鎻掍欢锛堝偓鐫＄瓑锛変緷璧栨湰鍦版椂闂达紝鏃堕棿涓嶅浼氭彁鍓?閿欐椂瑙﹀彂銆?

**QQ 蹇呴』鍕鹃€夈€岃嚜鍔ㄧ櫥褰曘€?*銆俉indows 鑷姩鐧诲綍鍙礋璐ｈ繘鍏ユ闈紝涓嶄細鏇?QQ 鐧诲綍璐﹀彿锛?
娌″嬀閫夌殑璇濓紝鏂數鍚?QQ 浼氬仠鍦ㄧ櫥褰曠獥鍙ｏ紝SnowLuma 灏变笉浼氱洃鍚?3001銆?

## 鏇存柊鎻掍欢鐨勬祦绋?

1. 鏈湴鏀?`plugins/<name>/`
2. `.\tools\deploy.ps1 -PluginsOnly`
3. 鑴氭湰浼氳嚜鍔ㄩ噸鍚?

### 鍙戠増鐢ㄨ剼鏈紝鍒墜宸ユ帹

```powershell
.\tools\push-release.ps1 -Message "璇存槑"
```

- 浜岃繘鍒?**SHA256 娌″彉** 鈫?鐩存帴璺宠繃锛屼笉浼氫骇鐢熺┖鎻愪氦
- 鍙樹簡 鈫?澶嶅埗銆佸啓 `release/SOURCE.md`锛堟爣鏄庡搴旀簮鐮佹彁浜わ級銆佹彁浜ゃ€佹帹閫?
- 浠讳綍鏃跺€欓兘鑳戒粠 `SOURCE.md` 鏌ュ埌"杩欎釜 exe 鏄摢浠戒唬鐮佺紪鐨?

### 璁?Gitea 鍏紑浠撳簱鍏嶇櫥褰曞彲鐪嬶紙鍍?GitHub锛?

TrueNAS 涓婄殑 Gitea 搴旂敤榛樿娉ㄥ叆 `GITEA__service__REQUIRE_SIGNIN_VIEW=true`锛?
鍗充娇鏄叕寮€浠撳簱锛岀綉椤典篃瑕佺櫥褰曪紙git clone / raw 涓嶅彈褰卞搷锛夈€?

鍦?NAS 涓婃墽琛岋紙鎴栬窇 `tools/gitea_public.py`锛屽瘑鐮佽蛋 `NAS_PASS` 鐜鍙橀噺锛夛細

```bash
k3s kubectl set env deployment/gitea-ix-chart -n ix-gitea \
  GITEA__service__REQUIRE_SIGNIN_VIEW=false
```

**搴旂敤鏇存柊/閲嶆柊閮ㄧ讲鍚庡彲鑳借杩樺師**锛屽啀鎵ц涓€娆″嵆鍙€?
鎯虫案涔呯敓鏁堬細鍦?TrueNAS銆屽簲鐢?鈫?gitea 鈫?缂栬緫銆嶉噷鎶婅繖涓幆澧冨彉閲忔敼鎴?`false`銆?

### release 浠撳簱鍙鏈綋

```
QixinBot-go          妗嗘灦婧愮爜
QixinBot-go-plugins  鎻掍欢锛堟簮鐮?+ 绛惧悕鍖咃級
QixinBot-release     鍙戣鍖咃細bin/ + sdk/ + config.toml + 鍚姩鑴氭湰
```

**鎻掍欢涓嶅湪 release 閲?*銆傜敤鎴疯鎻掍欢浠庢彃浠朵粨搴撴嬁锛屾垨鍦ㄦ帶鍒跺彴涓婁紶銆?
`package.ps1` 榛樿涓嶆墦鍖呮彃浠讹紱纭疄瑕佸仛"鍏ㄥ妗?鍘嬬缉鍖呮椂鎵嶅姞 `-WithPlugins`銆?

### 瑙ｉ噴鍣ㄦ潵婧?

棣栭〉鍙樉绀烘潵婧愶紝涓嶅啀璁╃敤鎴锋墜濉矾寰勶細

- 妗嗘灦鑷甫锛氫粠銆屼緷璧栥€嶉〉涓婁紶 `runtime-node-*.anzu` / `runtime-python-*.anzu`
- 绯荤粺 PATH锛氭病鏈夋鏋惰繍琛屾椂鏃剁殑鍏滃簳
- 鎻掍欢浼氭嬁鍒?`QIXIN_NODE` / `QIXIN_PYTHON` 鐜鍙橀噺锛岀敤鍚屼竴涓В閲婂櫒

闇€瑕佹墜宸ユ寚瀹氭椂浠嶅彲缂栬緫 `data/runtime.json`锛屼絾姝ｅ父浣跨敤涓嶉渶瑕佺瀹冦€?

### 鍗囩骇鏃剁殑鐩綍鍗犵敤

鍗囩骇瑕佸厛鎶婃棫杩愯鐩綍鏀瑰悕鍐嶈В鍘嬫柊鐨勩€俉indows 涓婃彃浠惰繘绋嬪垰鍋溿€佸彞鏌勬病閲婃斁鏃?
rename 浼氬け璐ワ紝鎵€浠ヨ鍣ㄤ細**閲嶈瘯锛?2 娆￠€掑绛夊緟锛?*锛涙棫鐩綍缁熶竴鐢?
`.old-<id>-<鏃堕棿鎴?`锛?*鐐瑰紑澶?*锛夛紝绠＄悊鍣ㄦ壂鎻忔椂浼氳烦杩囷紝涓嶄細琚綋鎴愭柊鎻掍欢鍔犺浇銆?

### 骞跺彂鍥炲綊娴嬭瘯锛?race锛?

Go 鐨勭珵鎬佹娴嬮渶瑕?cgo + gcc銆傛湰鏈哄凡瑁呬究鎼虹増锛?

```
C:\Users\anzu\Documents\xin\tools\w64devkit\w64devkit\bin\gcc.exe
```

`tools/go-env.ps1` 浼氳嚜鍔ㄦ妸瀹冨姞杩?PATH锛屽苟璁剧疆 `CGO_ENABLED=1`銆乣GOTMPDIR`銆?

```powershell
. ..\tools\go-env.ps1
go test -race ./internal/... -count=1
```

**鎵€鏈?internal 鍖呴€氳繃**銆?
娌℃湁 gcc 鏃?`-race` 浼氱洿鎺ユ姤 "requires cgo"銆?

### 涓婁紶涓庡畨瑁呯殑绔炴€?

閮ㄧ讲鑴氭湰浼氳竟浼犺竟琚畨瑁呭櫒鎵埌锛學indows 涓婂彲鑳芥挒"鏂囦欢琚崰鐢?銆?
瀹夎鍣ㄧ幇鍦ㄤ細**閲嶈瘯 6 娆★紙閫掑绛夊緟锛?*锛屾墍浠ュ伓鍙戝崰鐢ㄤ笉鍐嶇畻澶辫触锛?
鐪熷け璐ユ墠鍐?ERROR銆?

### 鍙敼鎻掍欢鏃讹紝鍒敤鍏ㄩ噺閮ㄧ讲

| 鏀逛簡浠€涔?| 鍛戒护 | 浼氫笉浼氶噸鍚満鍣ㄤ汉 |
|---|---|---|
| **鍙敼鎻掍欢**锛坅pp/ panel.html manifest锛?| `tools\deploy.ps1 -PluginsOnly` | **涓嶄細**锛堢儹閲嶈浇 2 绉掑唴鐢熸晥锛?|
| 鏀逛簡 Go 妗嗘灦 | `tools\deploy.ps1` | 浼氾紙瑕佹崲浜岃繘鍒讹級 |
| 鏀逛簡 SDK | `tools\deploy.ps1 -PluginsOnly`锛圫DK 璧板悓涓€鎵圭儹閲嶈浇锛?| 涓嶄細 |

**涓轰粈涔?*锛氬叏閲忛儴缃蹭細鍏堝仠杩涚▼鍐嶄笂浼犫€斺€旀彃浠舵敼鍔ㄦ牴鏈笉闇€瑕佸仠锛?
鑰屼笖 Windows 涓婅繕瀹规槗鎾炰笂"鏂囦欢琚崰鐢?瀵艰嚧涓婁紶澶辫触銆?

**release 浠撳簱浠€涔堟椂鍊欐帹**锛?*妗嗘灦浠ｇ爜锛圙o锛夋敼浜嗐€佷簩杩涘埗鍙樹簡锛屽氨鎺?*锛涘彧鏀规彃浠朵笉鎺ㄣ€?
鎻掍欢灏忔敼鍙帹 `QixinBot-go-plugins`銆?

鐑彃鎷旈粯璁ゅ紑鍚細鏇存柊鎻掍欢鍖呭悗 2 绉掑唴鑷姩鐢熸晥锛屼笉鐢ㄩ噸鍚紱鍏虫帀 `hot_reload` 鏃舵墠闇€瑕侀噸鍚€?

## Linux 閮ㄧ讲

妗嗘灦鏈韩璺ㄥ钩鍙帮紝**浠ｇ爜閲屾病鏈?Windows 涓撶敤閫昏緫**锛圵SL 瀹炴祴鍙繍琛岋級銆?

### 鏋勫缓

```powershell
# Windows 涓婁氦鍙夌紪璇?
.\tools\build.ps1                       # 鍚屾椂鍑?windows + linux
.\tools\build.ps1 -OS linux             # 鍙嚭 linux
.\tools\build.ps1 -OS linux -Arch arm64 # 鏍戣帗娲?/ ARM 鏈嶅姟鍣?
```

浜х墿锛?

```
bin/qixinbot.exe          Windows
bin/linux/qixinbot        Linux
bin/linux/qixinpack       Linux
bin/linux/mock-onebot     Linux
```

Linux 涓婁篃鍙互鐩存帴 `go build`锛屼笉闇€瑕?PowerShell銆?

### 閮ㄧ讲鐩綍

```
/opt/qqbot/
鈹溾攢鈹€ config.toml
鈹溾攢鈹€ plugins/*.anzu
鈹溾攢鈹€ sdk/node/qixin.mjs
鈹溾攢鈹€ bin/qixinbot
鈹溾攢鈹€ start.sh
鈹斺攢鈹€ data/
```

### 鍚姩

```bash
cd /opt/qqbot
chmod +x bin/qixinbot start.sh
./start.sh
```

### systemd

```bash
sudo cp deploy/qixinbot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now qixinbot
sudo journalctl -u qixinbot -f
```

`qixinbot.service` 閲屾寜瀹為檯鐢ㄦ埛鏀?`User` / `Group` / 璺緞銆?

### Linux 涓婄殑涓や釜娉ㄦ剰鐐?

1. **`node` 蹇呴』鍦?PATH 閲?*銆傜己浜嗘彃浠剁姸鎬佷細鏄剧ず `missing_runtime` 骞剁粰鍑哄畨瑁呮彁绀猴紝涓嶄細闈欓粯澶辫触銆傛彃浠剁殑 `exec = ["node", "app/index.js"]` 闈?PATH 鎵俱€傜敤 `nvm` 瑁呯殑瑕佹敞鎰?systemd 涓嶈 shell 鐨?profile锛屾渶濂界敤缁濆璺緞鎴栬鍒扮郴缁熺骇銆?
2. **鎻掍欢 `exec` 涓嶈鍐?`.exe`**銆傝法骞冲彴鐨勫啓娉曟槸 `exec = ["node", "app/index.js"]`锛岃瀹夸富鎸夊钩鍙版壘銆?

澶栭儴鍛戒护鍚岀悊锛岃 `PLUGIN.md` 搂6.8 鐨勬煡鎵鹃『搴忥紙璁剧疆椤?鈫?鐜鍙橀噺 鈫?PATH锛夈€?

## 鍏变韩杩愯鏃跺涓伙紙榛樿寮€锛屽皬鍐呭瓨鏈嶅姟鍣級

瀹夸富寮€鍏抽粯璁ゅ紑鍚紙`cohost_enabled = false` 鏄惧紡鍏抽棴锛夈€傛彃浠惰杩涘叡浜睜闇€瑕?
涓ゆ锛歮anifest.toml 鍔?`cohost = true`锛屽啀鍦ㄦ帶鍒跺彴銆屽叡浜睜銆嶉〉鎶婂畠鍒嗗埌鏌愪釜姹?
锛堟柊鍒嗗叆鐨勬彃浠跺厛杩?quarantine 瑙傚療鏈燂紝纭绋冲畾鍚庤浆 shared锛夈€?
28 鎻掍欢瀹炴祴锛氬唴瀛?1.0GB 鈫?~430MB锛屽垎鍙戝欢杩熸棤宸紓锛泈orker 宕╂簝鑷姩閲嶅惎銆?
鍗曟彃浠?24h 宕?3 娆¤嚜鍔ㄩ€愬嚭鍥炵嫭鍗犮€佹睜杩涚▼姝讳骸鑷姩閲嶅缓銆佸悓涓€姹?10 鍒嗛挓姝?3 娆?
鐔旀柇璇ユ睜銆傞€愬嚭鐘舵€佽法閲嶅惎淇濈暀锛屼汉宸ユ仮澶嶅湪銆屽叡浜睜銆嶉〉銆傝瑙?COHOST-DESIGN.md
涓?COHOST-NEXT.md銆?

## 澶囦唤涓庢仮澶?

澶囦唤鑷姩鍋氫袱浠朵簨锛歐AL 鍏?checkpoint 杩涗富搴擄紙妗嗘灦鍦ㄨ窇涔熶笉浼氭嫹鍑烘挄瑁傜殑搴擄級銆?
澶囦唤浜х墿鑷韩涓嶄細琚墦杩涘寘閲屻€?

```powershell
# 鎵撳寘鏁翠釜杩愯鐩綍锛坈onfig + plugins/*.anzu + data/锛?
cd C:\qqbot
.\bin\qixinbot.exe -backup C:\backup\qqbot-2026-10-24.zip

# 鎭㈠鍒板綋鍓嶇洰褰曪紙蹇呴』 -force 鎵嶈鐩栧凡鏈?data/锛?
.\bin\qixinbot.exe -restore C:\backup\qqbot-2026-10-24.zip -force
```

鎵撳寘鍐呭锛歚config.toml`銆乣plugins/*.anzu`銆乣data/` 鍏ㄩ儴锛堝惈鎻掍欢杩愯鍖恒€乣overrides.json`銆乣plugins-state.json`銆乣audit/`锛夈€備笉鍚?`bin/`銆?

鎭㈠鍚庢鏌?`config.toml` 鐨?`[web] password`鈥斺€斿彲鑳借繕鏄浠芥椂鐨勬棫瀵嗙爜銆?

## 鑷剤鏈哄埗锛堟鏋朵細鑷繁鎵涚殑锛屼笉鐢ㄤ汉绠★級

| 鏁呴殰 | 妗嗘灦琛屼负 |
|---|---|
| OneBot 杩炴帴闈欓粯鏂帀锛堝绔亣娲伙級 | 30s 蹇冭烦妫€娴嬶紝澶辫触绔嬪嵆鏂紑閲嶈繛锛堟寚鏁伴€€閬匡級锛涘绔?30 鍒嗛挓鏃犱笟鍔′簨浠朵細鍦ㄨ繛鎺ラ〉鏍囥€屽绔彲鑳藉凡鎸傝捣銆?|
| 鎻掍欢杩涚▼宕╂簝 | supervise 鑷姩閲嶅惎锛涜繛缁?6 娆℃墠鐔旀柇绂佺敤锛涚ǔ瀹氳繍琛?鈮?0 鍒嗛挓璁℃暟娓呴浂 |
| 鎻掍欢鎸傛锛堜笉宕╀篃涓嶅洖锛?| 杩炵画 5 娆℃秷鎭秴鏃惰嚜鍔ㄧ鐢紝涓嶆嫋鎱㈠叾瀹冩彃浠?|
| cohost worker 宕╂簝 | multi-host 鑷姩閲嶅惎璇?worker 骞堕噸鍒濆鍖栵紱鍚屼竴鎻掍欢 24h 鍐呭穿 3 娆¤嚜鍔ㄩ€愬嚭鍏变韩姹狅紙鍥炵嫭鍗狅紝涓嶈嚜鍔ㄥ洖姹狅級 |
| 鍏变韩姹犺繘绋嬫浜?| 鑷姩閲嶅缓锛涘悓涓€姹?10 鍒嗛挓鍐呮 3 娆＄啍鏂姹狅紙鎴愬憳鍥炵嫭鍗狅紝閲嶅惎妗嗘灦鍚庨噸璇曞叡浜級 |
| 鍏变韩姹犲啓绠￠亾鎸傛 | 鍐欒秴鏃?5s 鍒ゆ锛岃嚜鍔ㄩ噸寤鸿姹?|
| 浜嬩欢椋庢毚 | 鏈夌晫闃熷垪锛?56锛夊紓姝ュ鐞嗭紝鏋佺鏃朵涪寮冨苟璁℃暟锛屼笉鍫垫秷鎭垎鍙?|

## 鎺掗敊

### 鎸備簡鍏堢湅杩?5 鍒嗛挓

1. **杩涚▼鍦ㄥ悧**锛歚Get-Process qixinbot`銆備笉鍦?鈫?`schtasks /Run /TN "QixinBot"`锛?
   杩樿捣涓嶆潵灏辩湅 `data\stderr.log` 鏈€鍚?30 琛?
2. **杩炰笂鍗忚绔簡鍚?*锛氭棩蹇楁悳 `宸茶繛鎺ヤ笂娓竊 / `鐧诲綍璐﹀彿`锛?
   鐪嬪埌 `蹇冭烦澶辫触锛屽叧闂繛鎺ュ噯澶囬噸杩瀈 鈫?鏄崗璁閭ｅご鐨勯棶棰橈紙杩涚▼姝讳簡/绔彛涓嶉€氾級
3. **鍗忚绔椿鐫€鍚?*锛歚Get-Process node`銆佺鍙?3001 鏄惁鐩戝惉鈥斺€?
   **"妗嗘灦姝ｅ父浣嗗叏鍝?鏈€甯歌鐨勫師鍥犲氨鏄崗璁杩涚▼姝讳簡**
4. **鎻掍欢琚嚜鍔ㄧ鐢ㄤ簡**锛歐ebUI銆屾彃浠躲€嶉〉鐪嬬姸鎬侊紙绾㈣壊 = failed锛夛紱
   鏃ュ織鎼?`杩炵画 5 娆℃秷鎭秴鏃禶 / `杩炵画宕╂簝`锛涗慨濂芥彃浠跺悗鍦ㄧ晫闈㈢偣銆屽惎鐢ㄣ€?
5. **娑堟伅鍒颁簡浣嗘病浜哄洖**锛氬紑 `[log] gate_debug = true` 鐪嬮棬绂佹嫤鎴師鍥狅紙瑙佷笅锛?

### 鏈哄櫒浜轰笉鐞嗘垜

鎸夐『搴忔煡锛?

1. 鏃ュ織閲屾湁娌℃湁 `鏀跺埌娑堟伅`锛熸病鏈?鈫?鍗忚绔病鎶婃秷鎭帹杩囨潵
2. 鏈?`鏀跺埌娑堟伅` 浣嗘病 `宸插鐞哷 鈫?琚棬绂佹垨鏉冮檺鎷︿簡
3. 鎵撳紑 `[log] gate_debug = true` 鍐嶇湅锛屼細鏈夛細

```
level=DEBUG msg=闂ㄧ鎷︽埅 plugin=weather reason=闇€瑕佸懡浠ゅ墠缂€ text="probe order"
level=DEBUG msg=闂ㄧ鎷︽埅 plugin=weather reason=鏉冮檺涓嶈冻 text="/weather 鍖椾含"
```

鎺掓煡瀹岃寰楀叧鎺夛紝鍚﹀垯姣忔潯娑堟伅閮戒細鍒?5 鏉℃棩蹇椼€?



| 鐜拌薄 | 鐪嬪摢閲?|
|---|---|
| 杩涚▼娌¤捣鏉?| `data\stderr.log` 鏈€鍚?20 琛?|
| 璧锋潵浜嗕絾娌″弽搴?| 鏃ュ織閲屾湁娌℃湁 `宸茶繛鎺ヤ笂娓竊 / `鐧诲綍璐﹀彿` |
| 杩炰笉涓?SnowLuma | SnowLuma 鏄惁鍦ㄨ窇锛坄Get-Process node`锛夈€佺鍙?3001 鏄惁鐩戝惉 |
| 鍛戒护涓嶅搷搴?| 鏃ュ織閲?`鏀跺埌娑堟伅` 涔嬪悗鏈夋病鏈?`宸插鐞哷 |
| 鎻掍欢鍔犺浇澶辫触 | 鏃ュ織閲?`鎻掍欢娓呭崟鏃犳晥` / `鎻掍欢鍚姩澶辫触` |

璋冭瘯鏃跺彲浠ョ洿鎺ョ敤 mock 鏇夸唬 SnowLuma锛?

```powershell
# 杩滅
C:\qqbot\bin\mock-onebot.exe -addr 127.0.0.1:3001
```

浣嗚娉ㄦ剰 SnowLuma 涔熷崰鐫€ 3001锛屽繀椤诲厛鍋滃畠銆?


> **鍒犻櫎鎻掍欢瑕佸垹涓ゅ**锛氭帶鍒跺彴鍒犻櫎鍙垹鏈嶅姟鍣ㄤ笂鐨勫寘鍜岃繍琛屽尯锛?
> 鏈湴 `plugins/<id>.anzu` 杩樺湪鐨勮瘽锛屼笅娆?`deploy.ps1` 浼氭妸瀹冮噸鏂颁笂浼犲畨瑁呫€?
> 姘镐箙鍒犻櫎瑕佸悓鏃跺垹鏈湴鍖呭拰鎻掍欢浠撳簱閲岀殑鍖呫€?

