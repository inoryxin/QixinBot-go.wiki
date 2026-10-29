> 来源：主仓库 `PLUGIN.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 鎻掍欢璁捐瑙勮寖

<!-- TOC-BEGIN -->
**鐩綍**

- [0. 蹇€熷紑濮嬶紙浠庨浂鍒扮兢閲岃兘鐢級](#0-蹇€熷紑濮嬩粠闆跺埌缇ら噷鑳界敤)
- [0.1 寮€鍙戞祦绋嬶細涓€鏉″懡浠よ窇璧锋潵](#01-寮€鍙戞祦绋嬩竴鏉″懡浠よ窇璧锋潵)
- [0.2 鍏变韩杩愯鏃跺涓籡(#02-鍏变韩杩愯鏃跺涓?
- [0.3 绗竴娆″啓鎻掍欢锛氳俯鍧戞竻鍗昡(#03-绗竴娆″啓鎻掍欢韪╁潙娓呭崟)
- [1. 涓€涓彃浠舵槸浠€涔圿(#1-涓€涓彃浠舵槸浠€涔?
- [2. manifest.toml](#2-manifesttoml)
- [3. 璁剧疆椤礭(#3-璁剧疆椤?
- [3.3 鎺т欢绫诲瀷](#33-鎺т欢绫诲瀷)
- [4. 鍛戒护](#4-鍛戒护)
- [5. 宸ュ叿锛堢粰 AI 鐢級](#5-宸ュ叿缁?ai-鐢?
- [6. 鏉冮檺澹版槑](#6-鏉冮檺澹版槑)
- [6.1 鑳藉姏锛堟彃浠朵箣闂翠簰鐩歌皟鐢級](#61-鑳藉姏鎻掍欢涔嬮棿浜掔浉璋冪敤)
- [6.1a 瑙傚療娑堟伅锛歰bserve = true](#61a-瑙傚療娑堟伅observe--true)
- [6.1b 瀹氭椂浠诲姟锛氭彃浠惰嚜宸辩鐞哴(#61b-瀹氭椂浠诲姟鎻掍欢鑷繁绠＄悊)
- [6.1c 闈炴秷鎭簨浠惰澹版槑璁㈤槄锛歟vents](#61c-闈炴秷鎭簨浠惰澹版槑璁㈤槄events)
- [AI 鎻掍欢璁剧疆褰掑睘绾﹀畾](#ai-鎻掍欢璁剧疆褰掑睘绾﹀畾)
- [6.1d 瀹樻柟渚濊禆锛氳兘璋冨氨鍒嚜宸辨墦鍖匽(#61d-瀹樻柟渚濊禆鑳借皟灏卞埆鑷繁鎵撳寘)
- [6.1e 渚濊禆锛氬厛鐪嬭繍琛屾椂锛屽埆閲嶅鎵撳寘](#61e-渚濊禆鍏堢湅杩愯鏃跺埆閲嶅鎵撳寘)
- [6.1f 娣峰悎渚濊禆锛氬悓鏃剁敤 Node.js 鍜?Python](#61f-娣峰悎渚濊禆鍚屾椂鐢?nodejs-鍜?python)
- [6.1g 鏁版嵁鏀惧摢銆佷粈涔堟椂鍊欎細涓(#61g-鏁版嵁鏀惧摢浠€涔堟椂鍊欎細涓?
- [6.2 鍏变韩鏁版嵁](#62-鍏变韩鏁版嵁)
- [6.3 鍛ㄦ湡浠诲姟](#63-鍛ㄦ湡浠诲姟)
- [6.4 杩愯鐜](#64-杩愯鐜)
- [6.5 澶栭儴渚濊禆锛坒fmpeg 涔嬬被锛塢(#65-澶栭儴渚濊禆ffmpeg-涔嬬被)
- [6.6 宸ュ叿闈㈡澘锛圓I 绫绘彃浠讹級](#66-宸ュ叿闈㈡澘ai-绫绘彃浠?
- [6.7 鏈嶅姟鎻掍欢锛堝熀纭€璁炬柦锛塢(#67-鏈嶅姟鎻掍欢鍩虹璁炬柦)
- [6.8 鐢诲浘锛氱敤 _sdk/canvas-kit.mjs锛屽埆鑷繁甯﹀師鐢熸ā鍧梋(#68-鐢诲浘鐢?_sdkcanvas-kitmjs鍒嚜宸卞甫鍘熺敓妯″潡)
- [6.9 骞跺彂锛堥€熸煡锛塢(#69-骞跺彂閫熸煡)
- [6.10 绱犳潗鐩綍锛氱粺涓€鏀?assets/](#610-绱犳潗鐩綍缁熶竴鏀?assets)
- [6.11 鐢?Python 鍐欐彃浠禲(#611-鐢?python-鍐欐彃浠?
- [6.12 瀛樺偍锛歋QLite 鏄粯璁わ紝鎻掍欢涓嶈兘鏇挎崲瀹僝(#612-瀛樺偍sqlite-鏄粯璁ゆ彃浠朵笉鑳芥浛鎹㈠畠)
- [6.13 鍦ㄨ櫄鎷熺兢閲岃皟鎻掍欢](#613-鍦ㄨ櫄鎷熺兢閲岃皟鎻掍欢)
- [6.14 闈炴枃鏈秷鎭殑鏄剧ず](#614-闈炴枃鏈秷鎭殑鏄剧ず)
- [6.15 鍗曟娑堟伅杩借釜](#615-鍗曟娑堟伅杩借釜)
- [6.16 涓ゆ浜や簰锛氱瓑鐢ㄦ埛涓嬩竴鏉℃秷鎭痌(#616-涓ゆ浜や簰绛夌敤鎴蜂笅涓€鏉℃秷鎭?
- [6.17 闀夸换鍔★細鍒牭浣忔秷鎭鐞哴(#617-闀夸换鍔″埆鍫典綇娑堟伅澶勭悊)
- [6.18 瀹氭椂浠诲姟锛堝彂琛岀増锛塢(#618-瀹氭椂浠诲姟鍙戣鐗?
- [6.19 缁撴瀯鍖栧懡浠わ細璁╁涓诲府浣犺В鏋愬弬鏁癩(#619-缁撴瀯鍖栧懡浠よ瀹夸富甯綘瑙ｆ瀽鍙傛暟)
- [6.19a 瓒呮椂鍙厤缃細閲嶄緷璧栫殑鏈嶅姟鎻掍欢](#619a-瓒呮椂鍙厤缃噸渚濊禆鐨勬湇鍔℃彃浠?
- [6.19b 鍔犺浇椤哄簭锛歭oad_order](#619b-鍔犺浇椤哄簭load_order)
- [6.19c 鏈嶅姟骞跺彂闄愭祦](#619c-鏈嶅姟骞跺彂闄愭祦)
- [6.20 骞跺彂锛氳皝鍜岃皝浼氭帓闃焆(#620-骞跺彂璋佸拰璋佷細鎺掗槦)
- [6.21 鍐峰嵈銆佸彇娑堝拰澶辫触鍙嶉](#621-鍐峰嵈鍙栨秷鍜屽け璐ュ弽棣?
- [6.21a 鍙戦€佽秴鏃讹細鍒洸鐩噸璇昡(#621a-鍙戦€佽秴鏃跺埆鐩茬洰閲嶈瘯)
- [6.22 鎻掍欢杩涚▼鐨勮祫婧愭竻鐞哴(#622-鎻掍欢杩涚▼鐨勮祫婧愭竻鐞?
- [7. 浠ｇ爜瑙勮寖](#7-浠ｇ爜瑙勮寖)
- [7.9 渚濊禆鎬庝箞鎵撳寘](#79-渚濊禆鎬庝箞鎵撳寘)
- [8. 鏁版嵁涓庝緷璧朷(#8-鏁版嵁涓庝緷璧?
- [9. 鍛藉悕瑙勮寖](#9-鍛藉悕瑙勮寖)
- [10. 瀹夎銆佸惎鐢ㄣ€佸嵏杞絔(#10-瀹夎鍚敤鍗歌浇)
- [11. 绛惧悕涓庢墦鍖匽(#11-绛惧悕涓庢墦鍖?
- [11.5 绗笁鏂规€庝箞绛惧悕](#115-绗笁鏂规€庝箞绛惧悕)
- [12. 闂簮](#12-闂簮)
- [13. 鍙嶆ā寮廬(#13-鍙嶆ā寮?
- [14. 鑷祴娓呭崟](#14-鑷祴娓呭崟)
- [15. 瀹屾暣绀轰緥](#15-瀹屾暣绀轰緥)

<!-- TOC-END -->


- 鐗堟湰锛?.0锛堝搴?`.anzu` 鍖呮牸寮忥級
- 鏃ユ湡锛?026-10-24
- 鍏宠仈锛歔ANZU.md](./ANZU.md)锛堝寘鏍煎紡涓庣鍚嶏級銆乕PROTOCOL.md](./PROTOCOL.md)

---

## 0. 蹇€熷紑濮嬶紙浠庨浂鍒扮兢閲岃兘鐢級

> 鐜鍑嗗锛堣瑁呬粈涔堛€?*涓嶇敤瑁呬粈涔?*锛夎 [0.1.0](#010-寮€鍙戠幆澧冨噯澶囧墠缃潯浠?锛?
> 绗竴娆″啓鎻掍欢锛屽啓瀹屽鐫€ [0.3 韪╁潙娓呭崟](#03-绗竴娆″啓鎻掍欢韪╁潙娓呭崟) 鎵竴閬嶈兘鐪佸ぇ鍗婅繑宸ャ€?

```powershell
# 1. 鐢熸垚楠ㄦ灦锛堢洰褰曢殢渚挎斁锛涢鏋舵湰韬氨鑳借窇锛?
.\bin\qixinpack.exe new my-plugin -name 鎴戠殑鎻掍欢
cd my-plugin

# 2. 璧锋湰鍦?鍋?QQ"鐜锛堜笉鐢ㄨ繛鐪?QQ锛?
..\bin\qixinpack.exe dev . -watch
#    娴忚鍣ㄦ墦寮€ http://127.0.0.1:7801锛坅dmin / dev锛?
#    鎺у埗鍙?鈫?鑱婂ぉ 鈫?馃И 铏氭嫙缇?鈫?鍙?/my-plugin hello 鏈夊洖闊?= 鐜灏辩华

# 3. 鏀?manifest.toml 鍜?app/index.js锛堜繚瀛?1 绉掑唴鑷姩閲嶈浇锛岃櫄鎷熺兢鐩存帴娴嬶級

# 4. 娴嬪ソ浜嗗氨鎵撳寘锛圕trl+C 閫€鍑?dev锛?
..\bin\qixinpack.exe pack . -out my-plugin.anzu

# 5. 涓婃湇鍔″櫒锛氭妸 my-plugin.anzu 鏀捐繘鏈嶅姟鍣ㄧ殑 plugins\ 鐩綍
#    锛堟垨 WebUI銆屾彃浠躲€嶉〉涓婁紶锛夆啋 鐑噸杞借嚜鍔ㄥ畨瑁?鈫?绠＄悊鍛樼偣銆屽惎鐢ㄣ€嶁啋 瀹屼簨
```

鐢熸垚鐨勯鏋讹細

```
my-plugin/
鈹溾攢鈹€ manifest.toml     # 甯哥敤瀛楁閮藉啓浜嗘敞閲婏紝鐢ㄤ笉鍒扮殑娉ㄩ噴鎺夊氨琛?
鈹溾攢鈹€ app/index.js      # 鏈€灏忓彲杩愯锛歩nitialize / set_settings / handle_message
鈹溾攢鈹€ web/panel.html    # 鍙€夋墿灞曠墖娈碉紝涓嶇敤鍙互鍒?
鈹斺攢鈹€ README.md         # 鎻掍欢鑷繁鐨勮鏄?
```

**鏀瑰畬鐩存帴鎵撳寘锛岀儹閲嶈浇浼氳嚜鍔ㄩ噸瑁呭苟閲嶅惎鎻掍欢**鈥斺€斾笉鐢ㄦ墜鍔ㄥ仠鍚€?

**鍐?`data/` 涓嶄細瑙﹀彂閲嶈浇**锛氭鏋剁殑鐩綍鎸囩汗鍙畻浠ｇ爜鍜屾竻鍗曟枃浠?
锛坄.js/.mjs/.ts/.py/.json/.toml` 绛夛級锛屽苟璺宠繃 `data/`銆?
鎵€浠ュ畾鏃朵换鍔″線 `data/` 瀛樿繘搴︺€佸啓缂撳瓨锛屼笉浼氭妸鎻掍欢鑷繁閲嶅惎鎺夈€?

**鍙嶈繃鏉?*锛氬埆鎶婇渶瑕佹寔涔呯殑涓滆タ濉炶繘 `app/`鈥斺€旈偅閲屼竴鏀瑰氨浼氶噸杞姐€?

**鏈湴 dev 鐨勫畬鏁寸帺娉?*锛堢敓浜ц繍琛屾椂銆佸懡浠よ嚜鍔ㄦ祴璇曘€佺鍒扮楠岃瘉锛夊湪涓嬩竴鑺傘€?

---

## 0.1 寮€鍙戞祦绋嬶細涓€鏉″懡浠よ窇璧锋潵

### 0.1.0 寮€鍙戠幆澧冨噯澶囷紙鍓嶇疆鏉′欢锛?

| 闇€瑕?| 璇存槑 |
|---|---|
| **QixinBot 鍙戣鍖?* | 浠?[QixinBot-release](http://10.0.0.140:30008/anzu/QixinBot-release) 涓嬭浇瑙ｅ帇鈥斺€擿bin/qixinpack.exe` 鍜?`bin/mock-onebot.exe` 鏄紑鍙戝伐鍏凤紝`dev` 浼氳嚜鍔ㄦ壘鍒板畠浠?|
| **Node.js 鈮?18**锛堝啓 Node 鎻掍欢锛?| 瑁呯郴缁?Node锛?*鎴?*涓嬭浇瀹樻柟杩愯鏃跺寘鐢?`-runtime` 鎸傝浇锛堟帹鑽愶紝瑙佷笅鏂囷紝鍜岀嚎涓婂畬鍏ㄤ竴鑷达級 |
| **Python 3.12**锛堝啓 Python 鎻掍欢锛?| 鍚屼笂 |
| **涓嶇敤瑁?Go** | 鎻掍欢寮€鍙戝畬鍏ㄤ笉纰?Go鈥斺€攓ixinpack 鏄紪璇戝ソ鐨勬垚鍝併€傚彧鏈夋敼妗嗘灦鏈綋鎵嶉渶瑕?|
| **涓嶇敤杩炵湡 QQ** | mock-onebot 鍋囧崗璁鐢?`dev` 鑷姩鎷夎捣锛岃櫄鎷熺兢閲屾祴锛岄殢鏃舵敞鍏ユ秷鎭?|

鐩綍闅忎究鏀撅細鎻掍欢婧愮爜鍙互寤哄湪浠讳綍鍦版柟锛坄qixinpack new` 鐢熸垚鍦ㄥ摢灏卞湪鍝紑鍙戯級锛?
鍙戣鍖呰В鍘嬪湪鍝兘琛屸€斺€斿彧瑕?`qixinpack` 鍜?`mock-onebot` 鍦ㄥ悓涓€涓?`bin/` 閲屻€?
鍞竴寤鸿锛?*鎻掍欢婧愮爜鍒斁杩涘彂琛屽寘鐩綍**锛屾墦鍖呯敤 `pack -out` 鎸囧埌鍙戣鍖呯殑 `plugins/`銆?

鑷涓€琛岋細

```powershell
.\bin\qixinpack.exe new demo -name 鑷; cd demo; ..\bin\qixinpack.exe dev .
# 娴忚鍣ㄦ墦寮€ http://127.0.0.1:7801锛坅dmin/dev锛夛紝铏氭嫙缇ゅ彂 /hello 鏈夊洖闊?= 鐜灏辩华
```

### 涓夋

```powershell
# 1. 寤洪鏋?
.\bin\qixinpack.exe new my-plugin -name 鎴戠殑鎻掍欢

# 2. 鍐欎唬鐮侊紙app/index.js锛?

# 3. 璧锋湰鍦扮幆澧?
cd my-plugin
..\bin\qixinpack.exe dev .
```

**`dev` 鐢熸垚鐨勪复鏃堕厤缃噷鏈変袱涓紑鍙戜笓鐢ㄥ紑鍏?*锛?

```toml
[plugin]
auto_enable = true    # 鏂拌鎻掍欢鑷姩鍚敤锛堢敓浜ч粯璁?false锛?
sdk_dir = "<妗嗘灦鏍?/sdk/node"   # 鍚﹀垯涓存椂鐩綍閲屾壘涓嶅埌 _sdk
```

**`dev` 浼氳嚜鍔ㄥ仛瀹岃繖浜?*锛?

| 姝ラ | 鍋氫簡浠€涔?|
|---|---|
| 1 | 鎶婁綘鐨勬彃浠舵墦鎴?`.anzu` 鏀捐繘涓存椂宸ヤ綔鍖?|
| 2 | 璧蜂竴涓亣鐨?OneBot 鍗忚绔紙`mock-onebot`锛?|
| 3 | 鐢熸垚涓存椂 `config.toml`锛堟寚鍚戝亣鍗忚绔紝绠＄悊鍛?`admin` / `dev`锛?|
| 4 | 璧锋鏋?|
| 5 | 绛夋帶鍒跺彴灏辩华锛屾墦鍗板湴鍧€ |

**杈撳嚭**锛?

```
==> 鎵撳寘 echo
杈撳嚭: .dev-xxx/plugins/echo.anzu (1.2 KB)

==> 鍚姩鍋囧崗璁 :3001
mock OneBot 鐩戝惉 127.0.0.1:3001锛坰elf=10000 group=123456锛?

==> 鍚姩妗嗘灦锛屾帶鍒跺彴 http://127.0.0.1:7801 锛坅dmin / dev锛?

鉁?灏辩华
   鎺у埗鍙?  http://127.0.0.1:7801  (admin / dev)
   铏氭嫙缇?  鎺у埗鍙?鈫?鑱婂ぉ 鈫?馃И 铏氭嫙缇?鈫?鍙戞秷鎭祴鎻掍欢
   鎻掍欢鍖?  .dev-xxx/plugins/echo.anzu

   Ctrl+C 閫€鍑?
```

### 鏀瑰畬浠ｇ爜鎬庝箞鍔?

**寮€ `-watch`锛屼繚瀛樺嵆鐢熸晥**锛?

```powershell
qixinpack dev . -watch
```

```
[watch] 鐩戝惉婧愮爜鍙樺姩锛歞ist\echo锛堜繚瀛樺嵆閲嶈浇锛?

# 浣犳敼浜?app/index.js 骞朵繚瀛?
[watch] 妫€娴嬪埌鏀瑰姩锛岄噸鏂版墦鍖呪€?
杈撳嚭: .dev-xxx/plugins/echo.anzu (1.2 KB, 2 涓潯鐩?
  [watch] 宸查噸杞斤紝鍘昏櫄鎷熺兢璇曡瘯
```

**瀹冪洃鍚粈涔?*锛歚.js` `.mjs` `.cjs` `.ts` `.py` `.toml` `.json` `.html` 鍜?`manifest.toml`銆?

**璺宠繃浠€涔?*锛歚data/` `deps/` `_sdk/` `node_modules/` `.git/`锛堣繖浜涘彉浜嗕笉鐢ㄩ噸鎵撳寘锛夈€?

**鍙嶉鏃堕棿**锛氫繚瀛?鈫?1 绉掑唴閲嶆墦鍖?鈫?鑷姩閲嶈浇 鈫?铏氭嫙缇ょ洿鎺ユ祴銆?

涓嶅紑 `-watch` 鐨勮瘽锛?*Ctrl+C 閲嶈窇 `qixinpack dev .`** 涔熻锛屽氨鏄绛夊崄鍑犵銆?

### 閫夐」

```powershell
qixinpack dev . -web 7801 -ws 3001 -keep
```

| 閫夐」 | 璇存槑 |
|---|---|
| `-web <绔彛>` | 鎺у埗鍙扮鍙ｏ紝榛樿 7801锛堣鍗犵敤鏃舵敼杩欎釜锛?|
| `-ws <绔彛>` | 鍋囧崗璁绔彛锛岄粯璁?3001 |
| `-watch` | 鐩戝惉婧愮爜鍙樺姩锛屼繚瀛樺悗鑷姩閲嶆墦鍖呭苟閲嶈浇 |
| `-runtime <鍖?` | 鐢ㄦ寚瀹氳繍琛屾椂鍖呭惎鍔紙鍙噸澶嶏紝Node/Python 鍚勪竴涓級 |
| `-keep` | 閫€鍑哄悗淇濈暀涓存椂鐩綍锛堟帓鏌ョ敤锛?|

### 鐢ㄧ敓浜ц繍琛屾椂寮€鍙戯紙鎺ㄨ崘锛?

涓嶈鐢ㄦ湰鏈虹殑 Node/Python 瑁哥幆澧冨紑鍙戯紝鍚﹀垯渚濊禆鐗堟湰鍜岀敓浜т笉涓€鑷淬€?
涓嬭浇 `runtime-node-windows-x64.anzu` / `runtime-python-*.anzu` 鍚庯細

```powershell
qixinpack dev . -runtime ..\runtimes\runtime-node-windows-x64.anzu
```

娣峰悎渚濊禆灏变紶涓や釜锛?

```powershell
qixinpack dev . `
  -runtime ..\runtimes\runtime-node-windows-x64.anzu `
  -runtime ..\runtimes\runtime-python-windows-x64.anzu
```

鏁堟灉锛?

- dev 鐜鍜岀嚎涓婄敤鍚屼竴涓?Node/Python锛屽悓涓€涓?`node_modules` / `Lib/site-packages`
- 鎻掍欢閲?`@napi-rs/canvas`銆丳illow銆乶umpy 绛夌洿鎺?import锛岀増鏈拰鐢熶骇涓€鑷?
- 杩愯鏃跺寘绗竴娆¤В鍘嬪埌缂撳瓨锛屼箣鍚庣洿鎺ュ鐢紝涓嶄細姣忔閲嶈
- 涓嶅姞 `-runtime` 鎵嶉€€鍥炵郴缁?PATH

杩愯鏃跺寘浠?Gitea Release 涓嬭浇锛?

```
http://10.0.0.140:30008/anzu/QixinBot-release/releases/tag/runtimes-v1
```

### 瀹屾暣鐨勫伐鍏峰懡浠?

```powershell
qixinpack new my-plugin -name 鎴戠殑鎻掍欢      # 鐢熸垚楠ㄦ灦锛坅pp/ + manifest.toml锛?
qixinpack dev .                            # 璧峰紑鍙戠幆澧?
qixinpack dev . -watch                     # 璧风幆澧?+ 鏀逛唬鐮佽嚜鍔ㄩ噸杞?
qixinpack dev . -runtime ..\runtimes\runtime-node-windows-x64.anzu  # 鐢ㄧ敓浜ц繍琛屾椂
qixinpack test .                           # 鎸?manifest 璺戜竴閬嶅懡浠?
qixinpack verify -ask                      # 绔埌绔獙璇侊紙鐪熷疄 WebSocket锛?
qixinpack pack . -out plugins/my.anzu      # 鎵撳寘
qixinpack pack . -out plugins/my.anzu -key my.priv   # 鎵撳寘骞剁鍚?
qixinpack check plugins/my.anzu -pub my.pub          # 鏍￠獙绛惧悕
qixinpack keygen -out my                   # 鐢熸垚瀵嗛挜瀵癸紙my.priv / my.pub锛?
```

**`new` 鐢熸垚鐨勯鏋?*锛?

```
my-plugin/
鈹溾攢鈹€ manifest.toml      # 甯︿竴鏉＄ず渚嬪懡浠ゅ拰涓€涓ず渚嬭缃?
鈹溾攢鈹€ app/
鈹?  鈹斺攢鈹€ index.js       # 鏈€灏?echo 瀹炵幇锛岀洿鎺ヨ兘璺?
鈹溾攢鈹€ web/
鈹?  鈹斺攢鈹€ panel.html     # 璁剧疆椤甸檮鍔犻潰鏉匡紙绌洪鏋讹級
鈹斺攢鈹€ README.md
```

**鏀瑰畬鐩存帴 `qixinpack dev .` 灏辫兘鐪嬪埌鏁堟灉**鈥斺€斾笉鐢ㄥ厛鐞嗚В鎵€鏈夊瓧娈点€?

### `qixinpack test`锛氳嚜鍔ㄨ窇涓€閬?

```powershell
qixinpack test .
```

璧蜂复鏃剁幆澧冿紝鎸?manifest 閲屽０鏄庣殑 `usage` 閫愭潯鍙戞秷鎭紝妫€鏌ユ彃浠舵湁娌℃湁姝ｇ‘璁ら銆?

**杈撳嚭**锛?

```
==> 娴嬭瘯鎻掍欢 echo
杈撳嚭: echo.anzu (1.2 KB, 2 涓潯鐩?

===== 娴嬭瘯缁撴灉 =====
鉁?鍛戒护 echo <鏂囨湰>
   鍙戦€? "/echo 绀轰緥"锛堣韩浠?owner锛?
   璁ら: echo
   鍥炲1: 绀轰緥 / 锛堜綘宸?echo 1 娆★級

鉁?鍛戒护 ping
   鍙戦€? "/ping"
   璁ら: echo
   鍥炲1: pong

鉁?鏃犳剰涔夋枃鏈?        璁ら: 鏃?
鉁?绌烘秷鎭?            璁ら: 鏃?

===== 4 閫氳繃 / 0 澶辫触 =====
```

**瀹冩祴浠€涔?*锛?

| 鍦烘櫙 | 鏈熸湜 |
|---|---|
| 姣忔潯 `usage` 鐢熸垚鐨勬秷鎭?| 鎻掍欢璁ら |
| 鏃犳剰涔夋枃鏈?| 鎻掍欢涓嶈棰嗭紙涓嶆姠娑堟伅锛?|
| 绌烘秷鎭?| 鎻掍欢涓嶈棰?|

**瀹冧笉娴嬩粈涔?*锛氫笟鍔￠€昏緫瀵逛笉瀵广€佸洖澶嶅唴瀹瑰ソ涓嶅ソ銆?
閭ｄ簺寰楅潬铏氭嫙缇ゆ墜鍔ㄩ獙锛屾垨鑰呯粰鎻掍欢鑷繁鍐欏崟鍏冩祴璇曘€?

**鏀捐繘 CI**锛?

```yaml
- name: 鎻掍欢鑷祴
  run: qixinpack test dist/my-plugin
```

澶辫触鏃堕€€鍑虹爜闈?0锛岃兘鐩存帴鍗′綇娴佹按绾裤€?

**閫夐」**锛歚-web` / `-ws` 鎹㈢鍙ｏ紙榛樿 7811 / 3011锛夛紝`-keep` 淇濈暀涓存椂鐩綍銆?

---

### `qixinpack verify`锛氳蛋鐪熷疄 WebSocket 鐨勭鍒扮楠岃瘉

`dev` 鍜?`test` 鐢ㄦ帶鍒跺彴娉ㄥ叆锛?*娴嬩笉鍑?鏃跺簭"闂**銆?
`verify` 璧风湡瀹炲崗璁锛岃兘楠岃瘉閭ｄ簺鍙湁鐪熼摼璺墠鏆撮湶鐨?bug銆?

```powershell
qixinpack verify -ask          # ask 绛夊緟鏃朵細涓嶄細鍫典綇鍒殑缇?
qixinpack verify -concurrency  # 涓や釜缇ゅ悓鏃惰皟鍚屼竴涓彃浠?
qixinpack verify               # 鍏ㄨ窇
```

**杈撳嚭**锛?

```
==> 绔埌绔獙璇侊紙璧扮湡瀹?WebSocket锛?

[ask 绛夊緟鏃朵笉鍫靛叾瀹冪兢]
  鉁?缇?B 鍦?51ms 鍐呭搷搴旓紝娌℃湁琚?ask 鍫典綇

===== 1 閫氳繃 / 0 澶辫触 =====
```

**`-ask` 楠岀殑鏄粈涔?*锛?

1. 缇?A 鍙?`/bind`锛屾彃浠惰繘鍏?`host.ask` 绛夊緟
2. **缇?B** 绔嬪埢鍙?`/vping`
3. 鏂█锛氱兢 B 鍦?3 绉掑唴琚鐞?

**澶辫触璇存槑浠€涔?*锛氭彃浠惰鍙栧惊鐜 `handleHostRequest` 鍗′綇浜嗏€斺€?
`host.ask` 绛夊緟鏈熼棿锛屽悓涓€涓彃浠剁殑鍏跺畠璋冪敤鍏ㄩ兘瓒呮椂銆?

**瀹冪殑灞€闄?*锛氱幇鍦ㄥ彧瑕嗙洊涓や釜鍦烘櫙锛坅sk 闈為樆濉炪€佸缇ゅ搷搴旓級銆?
鐪熸鐨勫帇鍔涙祴璇曪紙QPS銆侀槦鍒楃Н鍘嬶級杩樺緱闈犵嚎涓婄洃鎺с€?

### `dev` 鐜閲岀殑鏉冮檺

`config.toml` 鏄嚜鍔ㄧ敓鎴愮殑锛屼富浜烘槸 `10001`锛?

```toml
[owner]
users = [10001]
```

鎵€浠?*铏氭嫙缇ら噷閫夈€屼富浜恒€嶈韩浠借兘瑙﹀彂鎵€鏈夋彃浠?*锛岄€夈€岀函璺汉銆嶄細琚櫧鍚嶅崟鎷︺€?

### 鍜岀湡瀹炵幆澧冪殑鍖哄埆

| | `qixinpack dev` | 鐢熶骇 |
|---|---|---|
| 鍗忚绔?| `mock-onebot`锛堝亣鐨勶級 | SnowLuma 绛?|
| QQ | 娌℃湁鐪熷疄杩炴帴 | 鐪熷疄 |
| 鏁版嵁 | 涓存椂鐩綍锛岄€€鍑哄嵆鍒?| `data/` |
| 鎺у埗鍙板瘑鐮?| `admin` / `dev` | 鑷繁閰?|

**娴嬪畬鐨勪笢瑗夸笉鑳界洿鎺ュ綋鐢熶骇鐢?*鈥斺€斾复鏃剁洰褰曚細鍒狅紝閰嶇疆涔熸槸鍋囩殑銆?

### 鍙兂璺戜竴娆″懡浠ょ湅鏁堟灉

涓嶇敤杩?WebUI锛岀洿鎺ヨ鍋囧崗璁鎺ㄤ竴鏉★細

```powershell
# 缁堢 1
.\bin\mock-onebot.exe -addr 127.0.0.1:3001 -text "/echo 浣犲ソ"

# 缁堢 2
.\bin\qixinbot.exe -config dev.toml
```

`mock-onebot` 鐨勫弬鏁帮細

```powershell
-addr     鐩戝惉鍦板潃锛堥粯璁?127.0.0.1:3001锛?
-self     鏈哄櫒浜?QQ锛堥粯璁?10000锛?
-group    缇ゅ彿锛堥粯璁?123456锛?
-user     鍙戦€佽€?QQ锛堥粯璁?20000锛?
-text     鎺ㄩ€佺殑娑堟伅鏂囨湰
-interval 閲嶅鎺ㄩ€侀棿闅旓紙0 = 鍙帹涓€娆★級
```

---

## 0.2 鍏变韩杩愯鏃跺涓?

榛樿姣忎釜鎻掍欢涓€涓嫭绔嬭繘绋嬶紙宕╂簝闅旂鏈€濂斤紝浣嗘瘡涓繘绋嬩竴浠借繍琛屾椂锛?
20+ 鎻掍欢鍦?2G 鍐呭瓨鏈嶅姟鍣ㄤ笂寰堝悆鍔涳級銆俶anifest 閲屽姞涓€琛岋細

```toml
cohost = true
```

杩欎釜鎻掍欢杩樺繀椤荤敱绠＄悊鍛樺湪 `/cohost` 椤甸潰**鎵嬪姩鍒嗛厤鍒颁竴涓睜**锛屾墠浼氬拰鍏跺畠鎴愬憳鍏辩敤
涓€涓?Node 杩涚▼锛堟瘡鎻掍欢涓€涓?worker 绾跨▼锛夈€傛湭鍒嗛厤銆佸凡閫愬嚭銆佹睜鐔旀柇鏃堕兘璧扮嫭绔嬭繘绋嬨€?
瀹夸富寮€鍏抽粯璁ゅ紑鍚紱涓嶆兂鐢ㄥ氨鍦?config.toml 鍐?`[plugin] cohost_enabled = false`銆?
缁勬弧鎴栧叡浜涓绘晠闅滄椂鑷姩鍥為€€鐙崰杩涚▼锛屾彃浠朵笉浼氬洜姝よ捣涓嶆潵銆?

**蹇呴』鐭ラ亾鐨勮竟鐣?*锛?

| 浜嬮」 | 璇存槑 |
|---|---|
| 鍙繘绾?JS 鎻掍欢 | 渚濊禆杩愯鏃跺師鐢熷簱锛坈anvas 绛夛級鐨勬彃浠朵笉瑕佸０鏄?cohost |
| 宕╂簝鍩熸槸 worker 绾?| 鏈崟鑾峰紓甯?鍐呭瓨瓒呴檺/姝诲惊鐜彧姝昏嚜宸憋紙妗嗘灦鑷姩閲嶅惎璇ユ彃浠讹級锛涗絾 `process.kill(process.pid)`銆佸師鐢?segfault 浼氬甫鍏ㄧ粍鈥斺€旂敓鎬佸凡绂佹鍘熺敓渚濊禆锛岀函 JS 涓栫晫鍙拷鐣?|
| 鍗曟彃浠堕€愬嚭 | 鍚屼竴鎻掍欢 24h 鍐?worker 宕?3 娆?鈫?韪㈠嚭姹狅紝鍥炵嫭绔嬶紱涓嶈嚜鍔ㄥ洖姹狅紝浜哄伐鎭㈠锛涚嫭绔嬭繘绋?24h 鍐嶅穿 3 娆?鈫?绂佺敤 |
| 宕╂簝鍩熶笉鏄畨鍏ㄨ竟鐣?| 鍏变韩姹犲彧鏀?*鍙俊鎻掍欢**锛氬悓缁勬彃浠堕棿娌℃湁瀹夊叏闅旂 |
| 鐜绾﹀畾 | 绂佹 `process.chdir()`锛堝叏缁勫叡浜?cwd锛夛紱`console.log` 宸茶嚜鍔ㄨ浆 host.log锛?*鍒洿鍐?`process.stdout`**锛堜細姹℃煋鍗忚閫氶亾锛屽凡鐢卞涓绘敹缂栦负鏃ュ織锛屼絾鍒緷璧栵級 |
| 璁剧疆鐑洿鏂?| set_settings 鐓у父鏀讹紱worker 宕╂簝閲嶅惎鍚庢鏋惰嚜鍔ㄧ敤**鏈€鏂拌缃?*閲嶅垵濮嬪寲 |
| 鐔旀柇闄嶇骇 | 鏌愪釜姹犵殑鍏变韩杩涚▼ 10 鍒嗛挓鍐呮 3 娆?鈫?鍙啍鏂姹狅紝鎴愬憳鍥為€€鐙崰锛涘叾瀹冩睜涓嶅彈褰卞搷 |

姹犱笂闄愬湪 `/cohost` 椤甸潰鎸夋睜閰嶇疆锛堥粯璁?12锛涗笂闄愭渶澶?64锛夈€傛湭閰嶇疆鐨勬棫姹犱笂闄愬洖閫€
鍒?`[plugin] cohost_group_size`锛堥粯璁?6锛夈€傜粍婊℃垨鍏变韩瀹夸富涓嶅彲鐢ㄦ椂鑷姩鍥為€€鐙崰杩涚▼銆?

## 0.3 绗竴娆″啓鎻掍欢锛氳俯鍧戞竻鍗?

杩欎簺鍧戦兘鐪熷疄韪╄繃銆?*鍙戠増鍓嶉€愭潯瀵逛竴閬?*锛?

鍙戠増鍓嶉€愭潯瀵逛竴閬嶏紝鑳界渷鎺夊ぇ鍗婅繑宸ワ細

- [ ] **鑳藉姏鍙傛暟 schema 鍐欏叏**锛歚args` 閲岀敤鍒扮殑姣忎釜瀛楁閮借鍦?
      `[capability.parameters.properties.*]` 閲屽０鏄庯紝鍚﹀垯璋冪敤浼氳鎷掞細
      `鏈煡鍙傛暟 "scope"锛堝厑璁? [action content name]锛塦
- [ ] **鍏变韩鏁版嵁鍏堝０鏄?*锛歂ode 鐢?`host.sharedSet`銆丳ython 鐢?`host.shared_set`锛宬ey 蹇呴』鍑虹幇鍦?`[[shared]]`锛?
      涓斿啓瀹屾暣鍚?`<鎻掍欢id>.<key>`
- [ ] **璁剧疆椤?type 鍒啓閿?*锛歚bool`/`boolean` 閮借锛屽叾瀹冨彧璁?
      `string|text|textarea|bool|boolean|number|select|password|path`锛涘啓閿欎細閫€鍖栨垚鏂囨湰妗嗗苟鎵?warn
- [ ] **涓嬫媺妗嗙粰涓枃**锛歚options` + `option_labels`
- [ ] **娑堟伅瑕佸叏閲忕湅鍒板氨寮€ `observe`**锛歚last = true` 鐨勫厹搴曟彃浠舵敹涓嶅埌
      琚埆鐨勬彃浠惰棰嗙殑娑堟伅
- [ ] **瀹氭椂鑷繁绠?*锛氱敤 `setInterval` / `setTimeout`
- [ ] **鏀规彃浠?id 鍓嶅厛澶囦唤 `data/`**锛氳缃拰瀛樺偍閮藉湪
      `data/plugins/<id>/data/`锛涘垹鎻掍欢鏃舵鏋朵細鎶婂畠绉诲埌
      `data/removed-plugins/<id>-<鏃堕棿鎴?/data/`锛屼絾**閲嶈涓嶄細鑷姩鎭㈠**
- [ ] **鏀瑰悕鍚庢鏌?`[[requires]]`**锛氬埆鐨勬彃浠堕噷鍐欑殑 value 涔熻璺熺潃鏀癸紝
      鍚﹀垯鍚姩鏃舵姤"缂哄皯渚濊禆"
- [ ] **鍛戒护 id 鍏ㄥ眬鍞竴**锛氫笉鍚屾彃浠剁殑鍛戒护 id 鎾炰簡浼氭姤
      銆宖eature 鍐茬獊銆嶏紝琛ㄧ幇鏄叾涓竴涓彃浠惰捣涓嶆潵
- [ ] **鍛戒护鍜屽唴缃懡浠ゅ埆閲嶅悕**锛坄/help`銆乣/plugins`锛?
- [ ] **楂橀璺緞鍒埛鏃ュ織**锛歚host.log('debug', ...)` 浼氳繘缂撳啿鍖?
- [ ] **鍒濆鍖栧埆瑕嗙洊宸蹭繚瀛樼姸鎬?*锛氬厛 `host.storage.get`锛屽彧鏈変笉瀛樺湪鏃舵墠鍐欓粯璁?
- [ ] **鍏变韩鏁版嵁閲嶅惎/閲嶈浇涓嶄細涓?*锛歚[[shared]]` 鍊煎彧鏈夊垹闄ゆ彃浠舵墠娓咃紱涓嶈鎶?per-chat 鏁版嵁瑕嗙洊鎴愬叏灞€瀵硅薄
- [ ] **瀹氭椂鍣?瀛愯繘绋嬪湪 shutdown 閲屾竻鐞?*锛氬惁鍒欓噸杞戒細鐣欏鍎?

## 1. 涓€涓彃浠舵槸浠€涔?

涓€涓?`.anzu` 鍖?+ 涓€浠?`manifest.toml` + 涓€缁勭害瀹氥€?

### 鍖呴噷鐨勭洰褰曪紙灏辫繖浜斾釜锛屽埆鍔犲埆鐨勶級

```
weather.anzu
鈹溾攢鈹€ manifest.toml      澹版槑锛歩d銆佺増鏈€佸懡浠ゃ€佸伐鍏枫€佽缃€佹潈闄?
鈹溾攢鈹€ app/               浠ｇ爜锛坕ndex.js / 浜岃繘鍒讹級
鈹溾攢鈹€ assets/            绱犳潗锛堝浘鐗囥€侀煶棰戙€佽棰戙€佸瓧浣撱€佹ā鏉库€︼級
鈹溾攢鈹€ deps/              渚濊禆锛堢粺涓€鐩綍锛岃涓嬶級
鈹溾攢鈹€ web/               璁剧疆椤碉紙鍙€夛紝鐙珛鐨?panel.html锛?
鈹斺攢鈹€ META-INF/          绛惧悕锛堝彲閫夛紝鎵撳寘宸ュ叿鐢熸垚锛?
```

**`assets/` 鍐呴儴鍐嶅垎瀛愮洰褰?*锛?

```
assets/
鈹溾攢鈹€ img/               鍥剧墖锛堟爣鍑嗭紝涓嶇敤澹版槑锛?
鈹溾攢鈹€ audio/             闊抽锛堟爣鍑嗭級
鈹溾攢鈹€ video/             瑙嗛锛堟爣鍑嗭級
鈹溾攢鈹€ fonts/             瀛椾綋锛堟爣鍑嗭紝canvas 浼氳嚜鍔ㄦ敞鍐岋級
鈹斺攢鈹€ 鑷畾涔?            鍒殑瀛愮洰褰曡鍦?manifest 閲屽０鏄庯紙瑙?搂6.10锛?
```

### 瑙ｅ帇鍚庣殑杩愯鍖?

```
data/plugins/weather/
鈹溾攢鈹€ app/               浠ｇ爜
鈹溾攢鈹€ assets/            绱犳潗
鈹溾攢鈹€ deps/              渚濊禆
鈹溾攢鈹€ web/               璁剧疆椤?
鈹溾攢鈹€ data/              杩愯鏃舵暟鎹紙鍗囩骇涓嶅姩锛?
鈹溾攢鈹€ _sdk/              妗嗘灦娉ㄥ叆鐨勯€傞厤鍣?
鈹溾攢鈹€ install.json       瀹夎鍏冧俊鎭?
鈹斺攢鈹€ manifest.toml
```

### 鍚勭洰褰曠殑鑱岃矗锛堜笉鑳芥贩锛?

| 鐩綍 | 璋佸啓 | 鍗囩骇鏃?| 澶囦唤 |
|---|---|---|---|
| `app/` | 鎵撳寘鑰?| 鏁翠綋鏇挎崲 | 涓嶅繀 |
| `assets/` | 鎵撳寘鑰?| 鏁翠綋鏇挎崲 | 涓嶅繀 |
| `deps/` | 鎵撳寘鑰?| 鏁翠綋鏇挎崲 | 涓嶅繀 |
| `web/` | 鎵撳寘鑰?| 鏁翠綋鏇挎崲 | 涓嶅繀 |
| `data/` | 鎻掍欢鑷繁 | **淇濈暀** | 蹇呴』 |

**璁颁綇涓€鏉?*锛氬彧瑕佷綘鍐欑殑涓滆タ鏄€岀敤鎴蜂骇鐢熺殑銆嶏紝灏辨斁 `data/`锛涙槸銆屼綘甯﹁繘鍘荤殑銆嶏紝鏀惧墠鍥涗釜銆?

### `deps/` 鎬庝箞缁勭粐锛圢ode / Python 閫氱敤锛?

```
deps/
鈹溾攢鈹€ node_modules/      Node 鍖咃紙npm install 鍒拌繖閲岋級
鈹溾攢鈹€ python/            Python 鍖咃紙pip install -t 鍒拌繖閲岋級
鈹溾攢鈹€ bin/               鍙墽琛屾枃浠讹紙鑷姩鍔犺繘 PATH 鏈熬锛?
鈹斺攢鈹€ vendor/            鍐呰仈鐨勭涓夋柟婧愮爜锛堣嚜宸?import锛?
```

妗嗘灦鍚姩鎻掍欢鏃惰嚜鍔ㄦ敞鍏ワ細

| 鐩綍 | 鐜鍙橀噺 |
|---|---|
| `deps/node_modules` | `NODE_PATH` |
| `deps/python` | `PYTHONPATH` |
| `deps/bin` | `PATH` 鏈熬 |

**鎵€浠?Node 鍜?Python 鐢ㄥ悓涓€濂楃洰褰曠害瀹?*锛屽彧鏄瓙鐩綍涓嶅悓銆傚钩鍙板師鐢熶緷璧栦笉瑕佹斁杩欓噷锛岃 6.1e銆?

```bash
# Node锛堝彧瑁呯函 JS锛?-prefix deps 浼氱敓鎴?deps/node_modules锛?
npm install --omit=dev --prefix deps <鍖呭悕>

# Python锛堝彧瑁?py3-none-any 绾?Python 鍖咃級
pip install --target deps/python --only-binary=:all: <鍖呭悕>
```

---

## 2. manifest.toml

### 2.1 椤跺眰瀛楁

| 瀛楁 | 绫诲瀷 | 蹇呭～ | 璇存槑 |
|---|---|---|---|
| `id` | string | 鉁?| 涓庡寘鍚嶄竴鑷达紝`^[a-z][a-z0-9_-]{1,40}$` |
| `name` | string | 寤鸿 | 鏄剧ず鍚?|
| `version` | string | 寤鸿 | 璇箟鍖栫増鏈?|
| `apiVersion` | string | 寤鸿 | 鍥哄畾 `"1.x"` |
| `exec` | string[] | 鉁?| 鍚姩鍛戒护锛岃矾寰勭浉瀵硅繍琛屽尯鏍?|
| `closed_source` | bool | 鍚?| 鏍囪鍖呴噷涓嶅惈婧愮爜 |
| `description` | string | 寤鸿 | 涓€鍙ヨ瘽璇存槑 |
| `enabled` | bool | 鍚?| `false` 鏃舵案涓嶅惎鍔?|
| `permissions` | string[] | 鍚?| `onebot.write` / `onebot.admin` / `onebot.dangerous` |
| `provides` | string[] | 鍚?| 鎻愪緵鐨勮兘鍔涳紝鏍煎紡 `鍚嶅瓧@鐗堟湰` |
| `uses` | string[] | 鍚?| 渚濊禆鐨勮兘鍔涳紝缂轰簡鏍?degraded |
| `priority` | int | 鍚?| 鍒嗗彂浼樺厛绾э紝澶х殑鍏堟敹鍒版秷鎭紙榛樿 0锛?|
| `capability_priority` | int | 鍚?| 浣滀负鑳藉姏鎻愪緵鑰呯殑浼樺厛绾э紝涓嶅啓鏃舵部鐢?`priority` |
| `last` | bool | 鍚?| 鍏滃簳鎻掍欢锛屾案杩滄帓鍦ㄦ櫘閫氭彃浠朵箣鍚?|
| `observe` | bool | 鍚?| 鎶勯€佹瘡鏉℃秷鎭粰 `observe_message`锛堝彧璇伙級 |
| `events` | string[] | 鍚?| 璁㈤槄鐨勯潪娑堟伅浜嬩欢锛屽 `notice` / `request:*` |
| `kind` | string | 鍚?| `plugin`锛堥粯璁わ級/ `service`锛堝彧鎻愪緵鑳藉姏锛?|
| `[[commands]]` | table | 鍚?| 鎸囦护锛歚id` / `usage` / `aliases` / `description` |
| `[[settings]]` | table | 鍚?| 璁剧疆椤癸細`key` / `label` / `type` / `default` / `hint` 绛?|
| `[[capability]]` | table | 鍚?| 鑳藉姏鍙傛暟 schema锛堟彁渚涜兘鍔涙椂蹇呭～锛?|
| `[[tools]]` | table | 鍚?| 缁?AI 鐢ㄧ殑宸ュ叿瀹氫箟 |
| `[[shared]]` | table | 鍚?| 澹版槑鍙鍐欑殑鍏变韩鏁版嵁 key |
| `[[requires]]` | table | 鍚?| 渚濊禆鐨勬彃浠?鍛戒护/鐜 |
| `[runtime]` | table | 鍚?| 瑙ｉ噴鍣ㄨ姹傦細`kind` / `version` / `platform` |
| `use_tools` | bool | 鍚?| 璇ユ彃浠剁粰 AI 鎻愪緵宸ュ叿锛堣鎯呴〉鏄剧ず宸ュ叿闈㈡澘锛?|
| `concurrency` | string | 鍚?| `plugin`锛堥粯璁わ紝涓茶锛? `session`锛堝悓浼氳瘽涓茶銆佽法浼氳瘽骞跺彂锛?|
| `load_order` | int | 鍚?| 鍚姩椤哄簭锛屽皬鐨勫厛鍔犺浇锛堟湇鍔℃彃浠剁敤锛?|
| `[cooldown]` | table | 鍚?| 鍐峰嵈锛歚per_user` / `per_group` / `per_plugin` |
| `[timeouts]` | table | 鍚?| 瓒呮椂锛歚init` / `capability` / `message` / `call`锛坕nit 鐩墠鏄崰浣嶏紝鎻℃墜鍥哄畾 10s锛?|

> 瀹屾暣鐨勫彲瑙ｆ瀽瀛楁浠?`internal/plugin/manifest.go` 涓哄噯锛涗笂琛ㄦ槸鍐欐彃浠舵渶甯哥敤鐨勪竴缁勩€?

### 2.2 瀹屾暣绀轰緥

```toml
id = "weather"
name = "澶╂皵"
version = "1.0.0"
apiVersion = "1.x"
exec = ["node", "app/index.js"]
description = "鏌ヨ鍩庡競澶╂皵"
permissions = ["onebot.write"]

[[commands]]
id = "weather.query"
usage = "澶╂皵 <鍩庡競>"
description = "鏌ヨ鎸囧畾鍩庡競鐨勫ぉ姘?
aliases = ["weather"]

[[tools]]
name = "weather_query"
description = "鏌ヨ鍩庡競褰撳墠澶╂皵銆傜敤鎴烽棶澶╂皵銆佹皵娓┿€佷笅涓嶄笅闆ㄦ椂璋冪敤銆?
parameters = { type = "object", properties = { city = { type = "string" } }, required = ["city"] }

[[settings]]
key = "unit"
label = "娓╁害鍗曚綅"
type = "select"
options = ["celsius", "fahrenheit"]
option_labels = ["鎽勬皬", "鍗庢皬"]
default = "celsius"
```

### 璁剧疆椤圭被鍨嬶紙鍐欓敊浼氶€€鍖栨垚鏂囨湰妗嗭級

| type | 鎺т欢 |
|---|---|
| `string` | 鍗曡鏂囨湰 |
| `text` / `textarea` | 澶氳鏂囨湰 |
| `number` | 鏁板瓧妗嗭紙鍙厤 min/max锛?|
| `bool` 鎴?`boolean` | **澶嶉€夋**锛堜袱绉嶅啓娉曢兘璁わ級 |
| `select` | 涓嬫媺妗嗭紙閰嶅悎 `options` / `option_labels`锛?|
| `password` | 瀵嗙爜妗?|
| `path` | 鍗曡鏂囨湰妗嗭紙璺緞锛?|

鍐欓敊鐨勭被鍨嬩笉浼氭姤閿欙紝鍙細鍙樻垚鏂囨湰妗嗏€斺€旀鏋剁幇鍦ㄤ細鍦ㄥ姞杞芥椂鎵?warn锛?
`璁剧疆椤圭被鍨嬫湭鐭ワ紝浼氭樉绀烘垚鏂囨湰妗?plugin=xxx key=yyy`銆?

**淇濆瓨璁剧疆**锛氶〉闈㈣〃鍗曚細甯?`_keys`锛堣繖娆℃彁浜ゅ寘鍚摢浜?key锛夈€?

姣忔淇濆瓨浼氬厛鎶婂綋鍓?`data/settings.json` 杞浆杩涘浠斤紝鏈€澶氫繚鐣?4 浠斤細
`settings.json.bak`锛堟渶杩戯級銆乣.bak.1`銆乣.bak.2`銆乣.bak.3`銆?
涓绘枃浠朵涪澶?鎹熷潖鏃跺惎鍔ㄤ細鎸夐『搴忓洖閫€璇诲彇銆?
鎻掍欢璇︽儏椤典篃浼氬垪鍑鸿繖鍑犱唤澶囦唤锛屽彲鐩存帴鈥滄仮澶嶁€濓紙鎭㈠鍓嶅綋鍓嶈缃粛浼氬厛杩涘叆澶囦唤锛夈€?
鏈嶅姟绔彧鏇存柊杩欎簺 key锛?*娌″甫鐨勫紑鍏充繚鎸佸師鍊?*鈥斺€旈伩鍏嶈剼鏈?閮ㄥ垎鎻愪氦鎶婂叾瀹?bool 鍏ㄥ叧鎺夈€?

### 璁剧疆椤癸細涓嬫媺妗嗘樉绀轰腑鏂?

`options` 鏄?*瀛樼殑鍊?*锛宍option_labels` 鏄?*缁欎汉鐪嬬殑**锛堜竴涓€瀵瑰簲锛夛細

```toml
[[settings]]
key = "trigger_mode"
label = "瑙﹀彂鏂瑰紡"
type = "select"
options = ["mention", "always", "prob"]
option_labels = ["鍙湪@鎴戞椂", "姣忔潯閮藉洖", "鎸夋鐜囨彃璇?]
default = "mention"
```

涓嶅啓 `option_labels` 灏辩洿鎺ユ樉绀?`options`锛堣嫳鏂囷級銆?*瀛樼殑杩樻槸鑻辨枃鍊?*锛?
鎵€浠ヤ唬鐮侀噷鐨勫垽鏂笉鐢ㄦ敼銆?

---

## 3. 璁剧疆椤?

**缁熶竴鐢辨鏋舵覆鏌擄紝鎻掍欢涓嶅啓 HTML銆?*

妗嗘灦鏍规嵁 `[[settings]]` 鐢熸垚琛ㄥ崟锛屽苟鑷姩闄勪笂鎻掍欢鎵€鏈夋寚浠ょ殑鐢ㄦ硶銆傛墍鏈夋彃浠剁殑璁剧疆椤甸暱寰椾竴鏍凤細

```
鎻掍欢鍚?路 璇存槑 路 鐗堟湰 路 id
鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€
璁剧疆
  鎺т欢 1
  鎺т欢 2
  [淇濆瓨]
鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€
鎸囦护
  鐢ㄦ硶                璇存槑            鍙鎬?
  /weather <鍩庡競>     鏌ヨ鍩庡競澶╂皵     鎵€鏈変汉
  /admin reload       閲嶈浇鎻掍欢         绠＄悊鍛樹笓灞?
鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€
鎵╁睍锛堝彲閫夛紝鏉ヨ嚜 web/panel.html锛?
鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€
宸ュ叿锛堝鏋滄湁锛?
  weather_query       鏌ヨ鍩庡競澶╂皵
```

### 3.1 椤甸潰鍥哄畾缁撴瀯

| 鍖哄潡 | 鍐呭 | 鏉ユ簮 |
|---|---|---|
| 澶撮儴 | 鍚嶇О銆佽鏄庛€佺増鏈€乮d | manifest |
| 璁剧疆 | 6 绉嶆帶浠?| `[[settings]]` |
| 鎸囦护 | 鐢ㄦ硶銆佽鏄庛€佸彲瑙佹€?| `[[commands]]` |
| 鎵╁睍 | 鑷畾涔?HTML 鐗囨 | `web/panel.html`锛堝彲閫夛級 |
| 宸ュ叿 | 鍚嶇О銆佽鏄?| `[[tools]]` |

涓ょ鏂瑰紡浜岄€変竴锛?

- `web/panel.html`锛?*鐗囨**锛屾鏋舵彃鍒拌缃〉鐨勩€屾墿灞曘€嶅尯鍧楋紙閫傚悎鍑犱釜鎸夐挳/棰勮锛?
- `web/index.html`锛?*瀹屾暣椤甸潰**锛屾寕鍒?`/plugin/<id>/panel/`锛堥€傚悎涓婁紶銆佸垪琛ㄣ€佸鏉傜鐞嗭級

璇︽儏椤典細鑷姩鍑虹幇銆屾墦寮€绠＄悊闈㈡澘銆嶆寜閽€?

### 3.2 鎸囦护鍒楄〃鏄嚜鍔ㄧ殑

妗嗘灦浠?`[[commands]]` 鐢熸垚鎸囦护琛紝**鐢ㄦ硶浼氳嚜鍔ㄥ姞涓婂懡浠ゅ墠缂€**锛坄/`锛夛紝鎵€浠ワ細

- manifest 閲屽啓 `usage = "weather <鍩庡競>"`锛岄〉闈笂鏄剧ず `/weather <鍩庡競>`
- 鏈?`allow_users` / `require_role` 鐨勬爣銆岀鐞嗗憳涓撳睘銆?
- `hidden = true` 鐨勬爣銆屼笉鍦?help 鏄剧ず銆?

鎻掍欢涓嶉渶瑕佺淮鎶ゅ彟涓€浠芥枃妗ｃ€?

#### 3.2b 鎻掍欢鑷繁鐨勭鐞嗛潰鏉匡紙鍙€夛級

濡傛灉鎻掍欢鐩綍閲屾湁 `web/index.html`锛屾鏋朵細鎶婂畠鎸傚埌锛?

```
/plugin/<鎻掍欢 id>/panel/
```

鎻掍欢璇︽儏椤典細鑷姩鍑虹幇銆屾墦寮€绠＄悊闈㈡澘銆嶆寜閽€傞潰鏉块噷鐨勮姹傝蛋锛?

```
/api/plugin/<鎻掍欢 id>/http/*
```

妗嗘灦杞粰鎻掍欢鐨?`http({method,path,query,body})` 澶勭悊锛屾彃浠惰繑鍥?
`{status, content_type, body(base64)}`銆侾OST 鍙?CSRF 淇濇姢锛涙鏋朵細鍦ㄩ〉闈?`<head>`
閲岃嚜鍔ㄥ寘瑁?`fetch` 鍔?`X-CSRF-Token`锛岄潰鏉胯剼鏈笉鐢ㄨ嚜宸卞鐞嗐€?

**璇锋眰浣撲笂闄?8MiB**锛氳秴杩囦細鐩存帴杩斿洖 413銆備唬鐞嗕細鎶?body base64 鍚庡杩?JSON-RPC锛?
鑰?RPC 鍗曡涓婇檺鏄?16MiB锛涘ぇ鏂囦欢璇峰垎鐗囷紝鎴栬闈㈡澘璋冩彃浠惰嚜宸辩殑涓婁紶鎺ュ彛銆?

## 3.3 鎺т欢绫诲瀷

| type | 娓叉煋 | 瀛樼殑鍊?|
|---|---|---|
| `string` | 鏂囨湰妗?| string |
| `text` / `textarea` | 澶氳鏂囨湰鍩?| string |
| `password` | 瀵嗙爜妗?|
| `path` | 鍗曡鏂囨湰妗嗭紙璺緞锛?| string锛堟棩蹇楄劚鏁忥級 |
| `number` | 鏁板瓧妗嗭紙鏀寔 `min`/`max`锛?| float64 |
| `boolean` | 澶嶉€夋 | bool |
| `select` | 涓嬫媺锛堝繀椤绘湁 `options`锛?| string |
| `path` | 鍗曡鏂囨湰妗嗭紙璺緞锛?| string |

```toml
[[settings]]
key = "count"
label = "鏁伴噺"
type = "number"
min = 0
max = 100
default = 5
```

### 3.4 鎻掍欢鎬庝箞鎷块厤缃?

淇濆瓨鍚庢鏋朵細鎺ㄧ粰杩愯涓殑鎻掍欢锛屼笉鐢ㄩ噸鍚細

```js
async initialize({ data_dir, settings }) {
  this.config = settings || {}       // 棣栨
  return { api_version: '1.0' }
}

async set_settings({ values }) {
  this.config = { ...this.config, ...values }   // 鐑洿鏂?
  return { ok: true }
}
```

### 3.5 鎵╁睍鐗囨绀轰緥

`web/panel.html`锛堢墖娈碉紝涓嶆槸瀹屾暣 HTML锛夛細

```html
<p class="muted">涓嬮潰鐨勬寜閽皟妗嗘灦鐨勫伐鍏锋帴鍙ｃ€?/p>
<button type="button" onclick="call()">娴嬭瘯宸ュ叿</button>
<pre id="out"></pre>
<script>
async function call() {
  const r = await fetch('/api/tools/call', {
    method: 'POST',
    body: new URLSearchParams({ name: 'weather_query', args: '{"city":"鍖椾含"}' }),
  })
  document.getElementById('out').textContent = JSON.stringify(await r.json(), null, 2)
}
</script>
```

---

## 4. 鍛戒护

### 4.00 涓夌瑙﹀彂鏂瑰紡锛屽厛閫夊

鍐欐彃浠剁涓€浠朵簨涓嶆槸鍐?`[[commands]]`锛屾槸鍐冲畾**娑堟伅鎬庝箞杩涙潵**锛?

| 鏂瑰紡 | 閫傚悎浠€涔?| 闀夸粈涔堟牱 | 浠ｄ环 |
|---|---|---|---|
| **鍛戒护** | 鐢ㄦ埛涓诲姩鍙戞寚浠?| `/weather 鍖椾含`銆乣/home 寮€鐏痐 | 鐢ㄦ埛瑕佽鍛戒护鍚?|
| **鍏抽敭璇?姝ｅ垯** | 鍙ュ紡鍥哄畾銆佽Е鍙戦绻?| `鍚冧粈涔坄銆乣鍠濆暐`銆乣缁熻` | 浣滆€呰缁存姢姝ｅ垯鎴栬鍒?|
| **AI 宸ュ叿** | 鍙傛暟浠绘剰銆佽鐞嗚В璇箟 | 銆屾妸瀹㈠巺鐏叧涓€涓嬨€嶃€岃繖鍛ㄤ笁鏈夌┖鍚椼€?| 渚濊禆 LLM锛屾參 1-2 绉?|

**鍒ゆ柇鏍囧噯**锛?

```
鍙ュ紡鑳界┓涓惧悧锛?
鈹溾攢鈹€ 鑳斤紝涓旂浜屼釜璇嶆槸鍥哄畾闆嗗悎锛坰tatus/check/preview锛?
鈹?  鈫?鍛戒护锛堝鎷嗗嚑鏉?[[commands]]锛?
鈹溾攢鈹€ 鑳斤紝浣嗙浜屼釜璇嶆槸鑷敱鏂囨湰锛堣澶囧悕銆佽彍鍚嶏級
鈹?  鈫?鍛戒护 + 鎻掍欢鑷繁瑙ｆ瀽鍙傛暟銆€鎴栥€€AI 宸ュ叿
鈹斺攢鈹€ 涓嶈兘锛堣嚜鐒惰瑷€銆佹ā绯婅〃杈撅級
    鈫?AI 宸ュ叿锛圼[tools]]锛?
```

**鍒仛鐨勪簨**锛?

- 鉂?鐢?`require_prefix = false` + 鑷繁鍐欎竴濂楄嚜鐒惰瑷€瑙ｆ瀽锛屽幓鎺ャ€屾妸鐏叧浜嗐€?
  鈫?姝ｅ垯姘歌繙瑕嗙洊涓嶅叏锛屼氦缁?AI
- 鉂?缁欐瘡涓彲鑳界殑璇存硶閮藉啓涓€鏉″懡浠?
  鈫?鍛戒护琛ㄧ垎鐐革紝help 鍒峰睆

### 4.000 闂ㄧ鐪熷€艰〃锛坄require_prefix` / `require_mention`锛?

杩欎袱涓紑鍏崇殑璇箟鏄€?*涓嬮檺**銆嶄笉鏄€屼笂闄愩€嶏細

- `require_prefix = true` 鈫?**鑷冲皯**寰楀甫鍓嶇紑
- `require_prefix = false` 鈫?涓嶈涓嬮檺锛?*甯︿笉甯﹂兘琛?*

| `require_prefix` | 杈撳叆 | `has_prefix` | 鑳借Е鍙?|
|---|---|---|---|
| `true` | `/home 寮€鐏痐 | true | 鉁?|
| `true` | `home 寮€鐏痐 | false | 鉂?|
| `false` | `/home 寮€鐏痐 | true | 鉁?|
| `false` | `home 寮€鐏痐 | false | 鉁?|

`require_mention` 鍚岀悊锛?

| `require_mention` | 缇ら噷 @ 浜?| 鑳借Е鍙?|
|---|---|---|
| `true` | 鉁?| 鉁?|
| `true` | 鉂?| 鉂?|
| `false` | 鉁?| 鉁?|
| `false` | 鉂?| 鉁?|

**涓や釜閮?`false` 鏃跺洓绉嶇粍鍚堝叏閫?*锛?

| 杈撳叆 | 甯﹀墠缂€ | @浜?| 瑙﹀彂 |
|---|---|---|---|
| `寮€鐏痐 | 鉁?| 鉁?| 鉁?|
| `/寮€鐏痐 | 鉁?| 鉁?| 鉁?|
| `@鏈哄櫒浜?寮€鐏痐 | 鉁?| 鉁?| 鉁?|
| `@鏈哄櫒浜?/寮€鐏痐 | 鉁?| 鉁?| 鉁?|

**娉ㄦ剰**锛歚require_prefix = false` 鐨勬彃浠讹紝**姣忔潯娑堟伅閮戒細缁忚繃瀹?*鐨?
`handle_message`銆傛墍浠ュ繀椤伙細

1. 寮€澶村揩閫熷垽鏂紝涓嶅尮閰嶅氨绔嬪埢 `return { handled: false }`
2. 鍒湪閲岄潰鍋氱綉缁滆姹傘€佽澶ф枃浠?

鍚﹀垯浼氭嫋鎱㈡暣鏉″垎鍙戦摼銆?

| 瀛楁 | 璇存槑 |
|---|---|
| `id` | **蹇呭～**锛孎eature ID锛屽舰濡?`weather.query` |
| `usage` | 蹇呭～锛?*绗竴涓瘝灏辨槸瑙﹀彂璇嶏紱涓嶈鍐?`/`**锛屽墠缂€鐢辨鏋剁粺涓€鍔?|
| `description` | 涓€鍙ヨ瘽 |
| `hidden` | 涓嶈繘 `/help` |
| 鈥?| **鍒拰鍐呯疆鍛戒护鎾炲悕**锛歚/help`銆乣/plugins` 鏄鏋跺鐞嗙殑锛屾彃浠跺悓鍚嶅懡浠ゆ案杩滀笉浼氳Е鍙?|
| `aliases` | 鍒悕 |
| `allow_users` / `allow_groups` / `require_role` | 鏉冮檺榛樿鍊硷紙鍙 WebUI 瑕嗙洊锛?|

鍖归厤瑙勫垯锛歚usage` 绗竴涓瘝锛堝幓鎺?`/`锛変笌 `session.text` 鍓嶇紑鍖归厤锛沗session.text` **宸茬粡鍘昏繃鍓嶇紑**銆?

---

### 4.0 瀛愬懡浠ゆ€庝箞澹版槑

涓ょ鍛戒护锛屽０鏄庢柟寮忎笉鍚岋紝**鍒贩**锛?

**鈶?鍥哄畾瀛愬懡浠?* 鈫?姣忎釜瀛愬懡浠や竴鏉?`[[commands]]`

```toml
[[commands]]
id = "bili.status"
usage = "bili"
description = "鏌ョ湅璁㈤槄姒傝"

[[commands]]
id = "bili.check"
usage = "bili check"
description = "绔嬪嵆妫€鏌ヤ竴娆?
```

WebUI 鐨勬寚浠よ〃浼氭樉绀烘垚涓夎锛屼竴鐪肩湅娓呮湁鍝簺瀛愬懡浠ゃ€?

**鈶?鑷敱鍙傛暟** 鈫?涓€鏉?`[[commands]]`锛岃鏄庨噷鍐欑敤娉?

```toml
[[commands]]
id = "ha.home"
usage = "home"
description = "涓嶅甫鍙傛暟鐪嬬姸鎬侊紱home 寮€鐏?/ home 鍏崇數鑴?/ home 娓╂箍搴?
```

鍥犱负銆屽紑鐏€嶃€屽叧鐢佃剳銆嶉噷鐨勮澶囧悕鏄换鎰忔枃鏈紝鎷嗕笉鎴愬浐瀹氬瓙鍛戒护銆?

**鍒ゆ柇鏍囧噯**锛氱浜屼釜璇嶆槸**鍥哄畾鐨勬湁闄愰泦鍚?*锛坰tatus/check/preview锛夆啋 鎷嗭紱鏄?*鑷敱鏂囨湰**锛堣澶囧悕锛夆啋 涓嶆媶銆?

### 4.0.1 `usage` 缁濆涓嶈兘甯﹀墠缂€

```toml
# 瀵?
usage = "cngal"

# 閿欙細鍔犱簡鏂滄潬
usage = "/cngal"
```

妗嗘灦鍦ㄥ尮閰嶅墠浼?*鍘绘帀涓€涓墠缂€**锛坄/cngal` 鈫?`cngal`锛夛紝鎵€浠?`usage` 閲屽啓 `/` 姘歌繙鍖归厤涓嶄笂銆?

鏄剧ず鏃舵鏋朵細鑷姩鍔犲墠缂€锛?

```
usage = "cngal"   鈫? /help 閲屾樉绀?/cngal
usage = "cngal push" 鈫?鏄剧ず /cngal push
```

鍓嶇紑鏈韩鍦?`config.toml` 閲岄厤锛屾彃浠朵笉鐢ㄥ叧蹇冿細

```toml
[command]
prefixes = ["/", "!", "#"]   # 涓変釜閮借
```

**澶氬墠缂€涔熶笉浼氬彉鎴?`//`**锛氳緭鍏?`/cngal` 鍙幓鎺変竴涓?`/`锛屽緱鍒?`cngal`銆?

### 4.1 鍒嗗彂椤哄簭

鍚屼竴鏉℃秷鎭細鎸夐『搴忛棶姣忎釜鎻掍欢锛岀涓€涓繑鍥?`handled: true` 鐨勮耽銆傞『搴忚鍒欙細

1. `priority` 澶х殑鍏堬紙榛樿 0锛?
2. `last = true` 鐨勬帓鏈€鍚?
3. 鍚屼紭鍏堢骇鎸夋彃浠?id 瀛楁瘝搴?

**AI 鑱婂ぉ鎻掍欢蹇呴』璁?`last = true`**锛屽惁鍒欏畠浼氭姠鍦ㄨ〃鎯呭寘銆佽闊崇瓑鎸囦护鎻掍欢鍓嶉潰锛屾妸"鍙戜釜琛ㄦ儏"褰撴垚鑱婂ぉ澶勭悊銆?

```toml
id = "ai-chat"
last = true          # 姘歌繙鏈€鍚庯紝鍏朵粬鎻掍欢閮戒笉璁よ瘑鎵嶈疆鍒板畠
description = "AI 鑱婂ぉ"
```

---

## 5. 宸ュ叿锛堢粰 AI 鐢級

| 瀛楁 | 璇存槑 |
|---|---|
| `name` | `^[a-z][a-z0-9_]{2,40}$`锛屽缓璁?`<鎻掍欢>_<鍔ㄨ瘝>` |
| `description` | **鍐冲畾妯″瀷鐢ㄤ笉鐢?*锛屽啓娓?浠€涔堟椂鍊欒璋? |
| `parameters` | JSON Schema |

鎵ц鍏ュ彛锛?

```js
async call_tool({ name, args }) {
  if (name !== 'weather_query') return { ok: false, error: '鏈煡宸ュ叿' }
  return { ok: true, data: { text: '鍖椾含 22掳C 鏅? } }
}
```

缁熶竴杩斿洖 `{ ok, data, error }`锛?*涓嶈鎶涘紓甯?*銆?

> 鈴?宸ュ叿宸叉敞鍐屻€佸崗璁凡閫氾紝瀹夸富杩樻病鎺?LLM 璋冪敤鏂广€?

---

## 6. 鏉冮檺澹版槑

**涓€涓彃浠朵竴濂楁帶鍒?*銆俉ebUI銆屾潈闄愩€嶉〉鎸夋彃浠堕厤缃紝涓嶆寜鍛戒护銆?

```toml
[access]
allow_users = [2849446053]
allow_groups = []
require_role = ""
require_prefix = true
require_mention = false
```

| 瀛楁 | 榛樿 | 璇存槑 |
|---|---|---|
| `allow_users` | `[]` | 鍏佽鐨?QQ锛岀┖ = 涓嶉檺 |
| `allow_groups` | `[]` | 鍏佽鐨勭兢锛岀┖ = 涓嶉檺锛堢鑱婁笉鍙楃兢闄愬埗锛?|
| `require_role` | `""` | 缇よ鑹茶姹傦細`owner` / `admin` |
| `require_prefix` | `true` | 蹇呴』甯?`/` |
| `require_mention` | `false` | 缇ら噷蹇呴』 @ 鏈哄櫒浜?|

### 瑙﹀彂鏂瑰紡

`require_prefix` / `require_mention` 鏄?*蹇呴渶鏉′欢**锛屼笉鏄姝㈡潯浠讹細

- 鍏虫帀鍓嶇紑 鈫?涓嶅姞 `/` 鑳借Е鍙戯紝**鍔犱簡 `/` 涔熻兘瑙﹀彂**
- 鍏虫帀 @ 鈫?涓?@ 鑳借Е鍙戯紝**@ 浜嗕篃鑳借Е鍙?*

鍏稿瀷鐢ㄦ硶锛?

- 绉佽亰鍏嶅墠缂€锛歚require_prefix = false`
- 缇ら噷闃插埛灞忥細`require_mention = true`

### 鍛戒护绾ц鐩栵紙楂樼骇锛?

涓埆鍛戒护闇€瑕佹洿涓ョ殑闄愬埗鏃讹紝鍐欏湪鍛戒护涓婏細

```toml
[[commands]]
id = "admin.reload"
usage = "reload"
allow_users = [2849446053]
```

鏈夊懡浠ょ骇澹版槑鐨勫懡浠ょ敤鑷繁閭ｅ锛屽叾浣欏懡浠ゆ部鐢ㄦ彃浠剁骇銆?*WebUI 鍙睍绀烘彃浠剁骇**锛屽懡浠ょ骇瑕嗙洊涓嶅湪杩欓噷缂栬緫銆?

### 鍒楄〃杈撳叆蹇呴』鏀寔 `|`锛堢‖瑙勮寖锛?

鎵€鏈夋彃浠剁殑鍒楄〃绫昏缃€斺€旂兢鍙枫€丵Q銆佸叧閿瘝銆佸埆鍚嶃€佸姩浣溿€佽澶囪瘝銆佺櫧鍚嶅崟鈥斺€?
**蹇呴』鑳借В鏋愮珫绾?`|`**锛屽叏瑙?`锝渀 涔熷彲浠ワ細

```
111111|222222|333333
缇|缇|缇
寮€鐏瘄鍏崇伅|鏌ョ姸鎬?
```

鍒嗛殧绗︿笉闄愬埗锛?*閫楀彿銆佺┖鏍笺€佹崲琛岄兘鍙互缁х画鏀寔**锛屼篃鍙互娣风敤锛?
浣嗏€滃彧鏀寔閫楀彿銆佷笉鏀寔 `|`鈥濅笉鍚堟牸銆?

鏂囨。銆佺ず渚嬪拰鏂?hint 缁熶竴鐢?`|`锛屽洜涓烘渶鐩磋锛涢€楀彿鍙互鐢紝涓嶉渶瑕佺鐢ㄣ€?

閫傜敤浣嶇疆锛?

- `[[settings]]` 閲岀殑 string 鍒楄〃椤?
- 鍛戒护鍙傛暟閲岀殑 ID 鍒楄〃
- `allow_groups` / `allow_users` / `water_groups` / `auto_groups` 绛?
- 鎻掍欢鑷繁鐨勫鍊奸厤缃?

瑙ｆ瀽鏃惰嚦灏戞帴鍙楋細

```js
String(value || '').split(/[|锝?锛孿s]+/).map(x => x.trim()).filter(Boolean)
```

纭姹傚彧鏈変竴鏉★細**`|` 蹇呴』鑳芥媶寮€**锛涘叾瀹冨垎闅旂鏄姞鍒嗛」涓嶆槸鎵ｅ垎椤广€?

### 鎻掍欢璇诲彇鏉冮檺

AI 鎻掍欢鍦ㄨ皟宸ュ叿鍓嶅彲浠ュ厛闂竴鍙ワ紝閬垮厤缁曡繃鏉冮檺椤碉細

```js
// 杩欎釜浼氳瘽鑳戒笉鑳界敤 weather 鎻掍欢
const can = await host.checkPermission('weather', session)

// 鎵€鏈夋彃浠剁殑鏉冮檺閰嶇疆
const all = await host.listAccess()
// => { weather: { require_prefix: true, allow_users: [...], ... }, ... }
```

**瀹夸富涔熶細鍏滃簳**锛歚CallTool` 甯?session 鏃惰嚜鍔ㄦ寜鎻掍欢鏉冮檺鍒ゅ畾锛屾彃浠跺繕浜嗘煡涔熺粫涓嶈繃鍘汇€?

### 鍗忚绔兘鍔?

```toml
permissions = ["onebot.write"]
```

| 绾у埆 | 浠ｈ〃 | 闇€瑕佸０鏄?|
|---|---|---|
| read | `get_group_list` | 涓嶉渶瑕?|
| write | `send_group_msg` | `onebot.write` |
| admin | `set_group_ban` | `onebot.admin` |
| dangerous | `get_cookies` | `onebot.dangerous`锛堥粯璁ょ锛?|

**鏈€灏忔潈闄愬師鍒?*锛氬彧澹版槑鐪熺殑鐢ㄥ埌鐨勭骇鍒€?

---

### 6.4 浠€涔堟椂鍊欏繀椤婚厤 `allow_users`

`require_prefix = false` 鐨勬彃浠剁瓑浜?*瀵规墍鏈変汉寮€鏀?*銆傚鏋滃畠浼氾細

- 鏀瑰閮ㄧ姸鎬侊紙寮€鍏崇伅銆佸垏鐘舵€併€佸彂 HTTP 璇锋眰锛?
- 璇诲啓鏁版嵁搴?
- 鑺遍挶锛堣皟浠樿垂 API锛?

**蹇呴』**閰?`allow_users`锛?

```toml
[access]
require_prefix = false
require_mention = false
allow_users = [2849446053]     # 鍙湁杩欎簺浜鸿兘鐢?
```

鎴栬€呭湪鎻掍欢璁剧疆閲屽姞涓€涓?`allowUsers` 椤癸紙`|` 鍒嗛殧锛夛紝浠ｇ爜閲屽垽鏂細

```js
function allowed(session) {
  const list = parseIds(settings.allowUsers)
  return !list.length || list.includes(Number(session.user_id))
}
```

**绌哄垪琛ㄧ殑璇箟瑕佹兂娓呮**锛?

| 鍐欐硶 | 鍚箟 | 寤鸿 |
|---|---|---|
| `allow_users = []` | 涓嶉檺锛堣皝閮借兘鐢級 | 鍙敤浜庣函鏌ヨ绫?|
| `allow_users = [123]` | 鍙湁 123 | 鏈夊壇浣滅敤鐨勬搷浣?|
| 璁剧疆椤?`allowUsers = ""` | 闇€鑷繁瀹氫箟 | 鎺ㄨ崘銆岀┖ = 绂佹銆嶏紙鏇村畨鍏級 |

**鍒ゆ柇鍙ｈ瘈**锛?杩欎釜鎻掍欢琚檶鐢熶汉鎷垮幓鐢紝鏈€鍧忕殑缁撴灉鏄粈涔堬紵*

- 鏃犲 鈫?涓嶉厤
- 鏈夊壇浣滅敤 鈫?閰?
- 鏈夊壇浣滅敤涓斾笉鍙€?鈫?閰?+ 浜屾纭

## 6.1 鑳藉姏锛堟彃浠朵箣闂翠簰鐩歌皟鐢級

**宸ュ叿鏄粰妯″瀷鐢ㄧ殑锛岃兘鍔涙槸缁欐彃浠剁敤鐨勩€?* 涓よ€呬笉鑳芥贩銆?

```toml
# 璇煶鎻掍欢锛氬０鏄庤嚜宸辨彁渚涗粈涔?
provides = ["tts.speak@1"]

# AI 鎻掍欢锛氬０鏄庤嚜宸变緷璧栦粈涔?
uses = ["tts.speak@^1"]
```

璋冪敤锛?

```js
const r = await host.capability('tts.speak', { text: '浣犲ソ' })
```

瑙勫垯锛?

- `call_capability` **鍙帴鍙?`provides` 閲屽０鏄庤繃鐨勫悕瀛?*锛岃皟宸ュ叿鍚嶄細琚嫆銆?
- 渚濊禆缂哄け鏃舵彃浠朵粛鍚姩锛屼絾鐘舵€佹爣 `degraded`锛學ebUI 鏄剧ず"缂哄皯鑳藉姏: xxx"銆?
- 鐗堟湰鍙?`@1` / `@^1` 鐩墠鍙敤浜庡睍绀哄拰鍖归厤鍚嶅瓧锛?*涓嶅仛璇箟鍖栫増鏈牎楠?*锛堜互鍚庡啀鍔狅級銆?

### 鑳藉姏鍙傛暟澹版槑

鍙啓 `provides` 鐨勮瘽锛屾鏋朵笉鐭ラ亾鍙傛暟闀夸粈涔堟牱锛屼袱杈瑰涓嶄笂鍙兘鍦ㄨ繍琛屾椂鐐搞€?
鐢?`[[capability]]` 澹版槑 schema锛屽涓讳細鍦ㄨ皟鐢ㄥ墠鏍￠獙锛?

```toml
provides = ["weather_query@1"]

[[capability]]
name = "weather_query"

[capability.parameters]
type = "object"
required = ["city"]

[capability.parameters.properties.city]
type = "string"
```

鏍￠獙缁撴灉锛?

```
{"city":"鍖椾含"}  鈫?姝ｅ父
{"city":123}    鈫?鍙傛暟 "city" 搴斾负 string锛屽疄闄呬紶浜?float64
{}              鈫?缂哄皯蹇呭～鍙傛暟 "city"
{"foo":"x"}     鈫?缂哄皯蹇呭～鍙傛暟 "city"
```

鏀寔鐨?schema 瀛愰泦锛歚type`锛坥bject/string/number/boolean/array锛夈€乣properties`銆乣required`銆?
**娌″０鏄?`[[capability]]` 鐨勮兘鍔涗笉鍋氭牎楠?*锛屼繚鎸佸吋瀹广€?

### 鑳藉姏濂戠害

鍚屼竴涓兘鍔涘厑璁稿涓疄鐜帮紙`db.sqlite` 鍙互鏄湰鍦?SQLite锛屼篃鍙互鏄繙绋?PG 缃戝叧锛夛紝
浣?*璇箟蹇呴』涓€鑷?*锛屽惁鍒欎笟鍔℃彃浠舵崲涓疄鐜板氨鍧忋€?

鎵€浠ユ瘡涓兘鍔涜鏈変竴浠姐€屽绾︺€嶏紝鍐欐竻妤氫笁浠朵簨锛?

**1. 鍙傛暟** 鈥斺€?鐢?`[[capability]]` 鐨?schema 澹版槑锛屽涓讳細鏍￠獙

**2. 杩斿洖鏍煎紡** 鈥斺€?缁熶竴鐢細

```json
{ "ok": true,  "data": { ... } }
{ "ok": false, "error": "浜虹被鑳界湅鎳傜殑鍘熷洜", "retryable": false }
```

`ok` 蹇呭～锛沗retryable` 琛ㄧず"閲嶈瘯鍙兘鎴愬姛"锛堣秴鏃躲€佺綉缁滐級锛屼笟鍔℃彃浠跺彲浠ユ嵁姝ゅ喅瀹氳涓嶈閲嶈瘯銆?

**鍙傛暟 schema 瑕佸啓鍏?*锛氭鏋跺湪鎶婅皟鐢ㄨ浆缁欐彃浠朵箣鍓嶄細**鎸?schema 鏍￠獙鍙傛暟**锛?
schema 閲屾病澹版槑鐨勫瓧娈典細琚洿鎺ユ嫆鎺夛細

```
閿欒: 鑳藉姏 ai.persona 鍙傛暟涓嶅悎娉曪細鏈煡鍙傛暟 "scope"锛堝厑璁? [action content name]锛?
```

鎵€浠ヨ兘鍔涙敮鎸佸摢浜涘弬鏁帮紝`[capability.parameters.properties]` 灏辫鍒楀叏
锛堝寘鎷彧鍦ㄦ煇涓?action 涓嬫墠鐢ㄧ殑 `scope` 杩欑被瀛楁锛夈€傛牎楠屾湰韬槸濂戒簨鈥斺€?
鎷奸敊瀛楁鍚嶅綋鍦哄氨鎶ワ紝鑰屼笉鏄繘浜嗘彃浠舵墠鍙戠幇娌＄敓鏁堛€?

**3. 姣忕鎿嶄綔鐨勮涔?* 鈥斺€?浠?`db.sqlite` 涓轰緥锛?

| op | data 閲屾湁浠€涔?| 璇存槑 |
|---|---|---|
| `exec` | `{affected, last_id}` | 鍐欐搷浣滐紝杩斿洖褰卞搷琛屾暟 |
| `all` | `{rows, count}` | 鏌ュ琛?|
| `get` | `{row}` 鎴?`{row: null}` | 鏌ヤ竴琛岋紝**娌℃湁瑕佽繑鍥?null 鑰屼笉鏄姤閿?* |

鏂扮殑瀹炵幇锛堟瘮濡?`postgres.anzu`锛夊繀椤荤収鐫€杩欏紶琛ㄦ潵锛屽惁鍒欎笟鍔℃彃浠朵笉鑳芥棤缂濆垏鎹€?

**濂戠害鍐欏湪鍝?*锛氭彃浠惰嚜宸辩殑 `README.md` 鎴栬缃〉鐨勮鏄庨噷銆傛鏋朵笉绠″唴瀹癸紝鍙繚璇佽皟鐢ㄩ摼銆?

### 鑳藉姏瑕嗙洊锛堥噸瑕侊級

**鍚屼竴涓兘鍔涘彲浠ユ湁澶氫釜鎻愪緵鑰咃紝priority 楂樼殑鎺ョ锛屽嵏杞藉悗鑷姩鍥為€€銆?*

鍏稿瀷鍦烘櫙锛欰I 鑱婂ぉ鎻掍欢鑷甫涓€涓緢鍩虹鐨勮〃鎯呭姛鑳斤紝鍚庢潵瑁呬簡涓姛鑳戒赴瀵岀殑琛ㄦ儏鍖呮彃浠躲€?

```toml
# AI 鑱婂ぉ鎻掍欢锛氭彁渚涘熀纭€瀹炵幇
provides = ["emoticon.send@1"]
priority = 0
```

```toml
# 琛ㄦ儏鍖呮彃浠讹細鎻愪緵楂樼骇瀹炵幇锛屾帴绠?
provides = ["emoticon.send@1"]
priority = 100
```

AI 鎻掍欢閲岀殑璋冪敤**涓嶇敤鏀?*锛?

```js
const r = await host.capability('emoticon.send', { mood: '寮€蹇? })
```

- 涓や釜鎻掍欢閮藉湪 鈫?璧拌〃鎯呭寘鎻掍欢锛坧riority 100锛?
- 琛ㄦ儏鍖呮彃浠惰绂佺敤/鍗歌浇 鈫?鑷姩鍥為€€鍒?AI 鐨勫熀纭€瀹炵幇

瀹夸富浼氳褰曪細

```
鑳藉姏宸叉敞鍐?capability=emoticon.send plugin=sticker priority=100
```

WebUI 鐨?`GET /api/capabilities` 鑳界湅鍒版瘡涓兘鍔涚殑鎻愪緵鑰呭垪琛ㄥ拰椤哄簭銆?

### 鑳藉姏 vs 宸ュ叿鎬庝箞閫?

| | 宸ュ叿 | 鑳藉姏 |
|---|---|---|
| 璋佽皟鐢?| 妯″瀷 / WebUI | 鍏朵粬鎻掍欢 |
| 澹版槑 | `[[tools]]` | `provides` |
| 鍙傛暟 | JSON Schema | 鎻掍欢闂寸害瀹?|
| 绀轰緥 | `weather_query` | `tts.speak`銆乣ai.persona` |

**妯″瀷鑳界湅鍒版墍鏈?`[[tools]]`锛屼絾鐪嬩笉鍒?`provides`銆?* 鎵€浠?鏀逛汉璁?杩欑涓嶈璁╂ā鍨嬭嚜宸辫皟鐨勪笢瑗匡紝搴旇鍋氭垚鑳藉姏銆?

---

## 6.1a 瑙傚療娑堟伅锛歚observe = true`

**闂**锛欰I 鑱婂ぉ鏄?`last = true` 鐨勫厹搴曟彃浠躲€傚墠闈㈣ `keyword-reply` 璁ら鐨勬秷鎭?
瀹冩牴鏈敹涓嶅埌鈥斺€?缇ら噷璇磋繃鐨勮瘽"灏辫繘涓嶄簡璁板繂銆?

**瑙ｆ硶**锛氬０鏄?`observe = true`锛屾鏋朵細鍦ㄥ垎鍙戠粨鏉熷悗**鎶婃瘡鏉℃秷鎭妱涓€浠?*缁欎綘锛?
涓嶇鏄皝澶勭悊鐨勩€佸鐞嗘病澶勭悊锛?

```toml
observe = true
```

```js
async observe_message({ session }) {
  // 鍙涓嶅彂锛涜繑鍥炲€艰蹇界暐锛屼笉浼氬奖鍝嶅洖澶?
  await host.storage.set('last', session.text)
  return {}
}
```

**瑙勫垯**锛?
- 鍙鍦烘櫙鐢紙璁板繂銆佺粺璁°€佸璁★級锛?*鍒湪閲岄潰鍙戞秷鎭?*鈥斺€斿畠涓嶆槸鍥炲閫氶亾
- 寮傛璋冪敤锛?*澶辫触涓嶅奖鍝嶇敤鎴锋敹鍒扮殑鍥炲**
- 甯﹀懡浠ゅ墠缂€鐨勬秷鎭篃浼氭妱杩囨潵锛岃嚜宸卞垽鏂涓嶈锛坄session.has_prefix`锛?

## 6.1b 瀹氭椂浠诲姟锛氭彃浠惰嚜宸辩鐞?

杩涚▼甯搁┗锛屽畾鏃剁敱鎻掍欢鑷繁璧凤細

```js
serve({
  async initialize() {
    setInterval(() => runCheck(), 30 * 60 * 1000) // 姣?30 鍒嗛挓
    return { api_version: '1.0' }
  },
})
```

- 璁℃椂浠庢彃浠跺惎鍔ㄦ椂鍒荤畻锛岄噸鍚細閲嶆柊璁℃椂
- 闇€瑕?姣忓ぉ鍑犵偣"杩欑澧欓挓鏃堕棿锛岀敤 `setTimeout` 绠楀埌涓嬩竴涓洰鏍囨椂闂村啀閫掑綊

## 6.1c 闈炴秷鎭簨浠惰澹版槑璁㈤槄锛歚events`

`handle_event` 涓嶅啀骞挎挱缁欐墍鏈夋彃浠垛€斺€?*鍙湁澹版槑浜嗚闃呯殑鎵嶆敹**锛?

```toml
events = ["notice"]                    # 鎵€鏈夐€氱煡
events = ["notice:group_upload", "request:friend"]   # 缁嗗垎绫诲瀷
events = ["*"]                         # 鍏ㄩ儴
```

- 娌″０鏄?= 鏀朵笉鍒颁簨浠讹紙涔熶笉浼氬洜涓轰簨浠惰鍞ら啋锛?
- 閬垮厤"涓€鏉￠€氱煡鍙啋鎵€鏈夋棤鍏虫彃浠?
- 鐜版湁瀹炵幇锛歚group-manager` 璁㈤槄 `notice`锛宍selftest` 璁㈤槄 `*`

### 璁剧疆椤硅鏄庯細`hint`

姣忎釜 `[[settings]]` 閮藉彲浠ュ啓涓€琛?`hint`锛屾樉绀哄湪杈撳叆妗嗕笅闈細

```toml
[[settings]]
key = "groupIds"
label = "鎺ㄩ€佺兢鍙?
type = "string"
hint = "澶氫釜缇ゅ彿鐢?| 鍒嗛殧锛屼緥濡?123456 | 789012"
```

**鏍煎紡銆佸彇鍊艰寖鍥淬€佺暀绌哄惈涔夐兘鍐欏湪杩?*鈥斺€斾笉鐒剁敤鎴峰彧鑳界寽銆?

### 璁剧疆鐑洿鏂帮細蹇呴』瀹炵幇 `set_settings`

淇濆瓨璁剧疆鍚庢鏋朵細璋?`set_settings({values})`锛?*涓嶅疄鐜拌繖涓洖璋冿紝鎻掍欢杩愯鏃惰鍒扮殑杩樻槸鍚姩鏃剁殑鏃ц缃?*锛堟敼缇ゅ彿銆佹敼鏃堕棿閮藉緱閲嶅惎鎵嶇敓鏁堬級銆?

```js
async set_settings({ values }) {
  settings = { ...settings, ...(values || {}) }
  return { ok: true }
}
```

JS SDK 鐨勫彂娑堟伅鏂规硶鏄?**`host.sendMessage(chat, segments)`**锛堥┘宄帮級锛屼笉鏄?`send_message`銆?

### 浜や簰绛夊緟鐨勫彇娑?

`host.ask` 鐨勭瓑寰呭湪浠ヤ笅鎯呭喌**绔嬪埢缁撴潫**锛堟彃浠朵晶浼氭嬁鍒扮┖瀛楃涓诧級锛?

- 鐢ㄦ埛鍙戜簡 鍙栨秷 / cancel / 閫€鍑?/ 绠椾簡 / 涓嶅紕浜?
- 鍚屼竴鐢ㄦ埛鍙堝彂璧蜂簡涓€娆℃柊鐨勭瓑寰咃紙鏃х瓑寰呰椤舵帀锛?
- 鎻掍欢琚鐢?鍗歌浇锛屾垨瓒呮椂

涓嶇敤绛?60 绉掕秴鏃舵墠鏀跺洖锛宍cancel()` 涔熶細涓诲姩閫氱煡銆?

### 瀹氭椂锛氭彃浠惰嚜宸辩鐞?

瀹氭椂蹇呴』鍦ㄦ彃浠惰繘绋嬮噷鑷繁璧凤細

```js
serve({
  async initialize() {
    setInterval(() => runCheck(), 30 * 60 * 1000) // 姣?30 鍒嗛挓
    return { api_version: '1.0' }
  },
})
```

娉ㄦ剰浜嬮」锛?

- 杩涚▼甯搁┗锛岃鏃跺櫒浠?*鎻掍欢鍚姩鏃跺埢**寮€濮嬬畻锛涢噸鍚細閲嶆柊璁℃椂
- 闇€瑕?姣忓ぉ鍑犵偣"杩欑被澧欓挓鏃堕棿锛岀敤 `setTimeout` 绠楀埌涓嬩竴涓洰鏍囨椂闂村啀閫掑綊

## AI 鎻掍欢璁剧疆褰掑睘绾﹀畾

AI 鐩稿叧鍔熻兘鍒嗘暎鍦ㄥ涓彃浠讹紝閰嶇疆蹇呴』**璺熺潃鎻愪緵鑳藉姏鐨勬彃浠惰蛋**锛岃皟鐢ㄦ柟涓嶅鍒跺紑鍏筹細

| 鍔熻兘 | 褰掑睘鎻掍欢 | 閰嶇疆 |
|---|---|---|
| 璇煶鍥炲 | ai-voice | `chat_enabled`銆乣chat_pct` |
| 闄勫甫琛ㄦ儏鍖?| ai-sticker | `chat_enabled`銆乣chat_pct` |
| 濂芥劅搴﹁姘?| ai-affinity | `enabled` |
| 浜鸿 | ai-persona | 鍚勪汉璁惧瓧娈?|
| 涓诲姩鍙戣█ | ai-proactive | `enabled`銆佺兢鐧藉悕鍗曠瓑 |
| LLM | ai-llm | `base_url`銆乣api_key`銆乣model`銆乣vision` |

瑙勫垯锛?

1. 鑳藉姏鎻愪緵鏂规嫢鏈夊紑鍏炽€佹鐜囥€佽祫婧愶紱璋冪敤鏂瑰彧璋冭兘鍔?
2. 鎻掍欢娌¤/绂佺敤鏃讹紝璋冪敤鏂归潤榛樿烦杩囷紝涓嶇暀"鍍靛案璁剧疆"
3. 璺ㄦ彃浠跺紑鍏崇粺涓€鐢?`chat_*` 鍛藉悕锛坄chat_enabled` / `chat_pct`锛?
4. `ai-chat` 椤甸潰鍙繚鐣欒嚜宸辩殑璁板繂銆佸垎鏉°€佹按缇ょ瓑璁剧疆锛屽苟鎻愪緵銆岀浉鍏虫彃浠惰缃€嶅叆鍙?

## 6.1d 瀹樻柟渚濊禆锛氳兘璋冨氨鍒嚜宸辨墦鍖?

涓嬮潰杩欎簺鑳藉姏鐢辨鏋舵垨瀹樻柟鎻掍欢鎻愪緵锛?*璋冪敤鍓嶅０鏄庝緷璧栵紝涓嶈鑷繁鎵撳寘瀵瑰簲鐨?SDK / 鍘熺敓妯″潡**銆?
鎺у埗鍙般€屼緷璧栥€嶉〉锛坄/deps`锛変細瀹炴椂鍒楀嚭褰撳墠鍙敤鐨勫畼鏂逛緷璧栥€?

| 渚濊禆 | 鎻愪緵鐨勮兘鍔?| 鐢ㄦ潵鍋氫粈涔?| 鍒嚜宸辨墦鍖?|
|---|---|---|---|
| `ai-llm` LLM 鏈嶅姟 | `llm.chat` / `llm.info` | 瀵硅瘽銆佽瘑鍥俱€佸伐鍏疯皟鐢?| OpenAI/DeepSeek SDK銆丄PI Key |
| `ai-life` 濂圭殑鐢熸椿 | `life.now` / `life.set` / `life.plan` | 褰撳墠鐘舵€併€佹棩绋?| 鑷繁缁存姢浣滄伅琛?|
| `db.sqlite` 鍐呯疆 | `db.sqlite` | SQLite 鎸佷箙鍖?| `better-sqlite3` 绛夊師鐢熸ā鍧?|

澹版槑鏂瑰紡锛?

```toml
[[requires]]
kind = "plugin"
name = "LLM 鏈嶅姟"
value = "ai-llm"
```

璋冪敤鏃舵案杩滄鏌ヨ繑鍥炲€硷紝渚濊禆娌¤/绂佺敤灏遍檷绾э細

```js
const r = await host.capability('llm.chat', { messages: [{ role: 'user', content: '浣犲ソ' }] })
if (!r?.ok) {
  await host.reply(chatOf(session), 'LLM 鏈嶅姟涓嶅彲鐢紝鍏堝彂鏂囧瓧鍚?)
  return { handled: true }
}
```

鍔熻兘鎻掍欢锛坅i-chat / ai-voice / ai-persona / ai-affinity / ai-sticker锛変箣闂寸殑渚濊禆**涓嶆槸瀹樻柟渚濊禆**锛?
姣斿 `ai-voice` 闇€瑕?`ai-chat`锛岀己澶辨椂鐢便€屼緷璧栥€嶉〉鐨勩€屽姛鑳芥彃浠朵緷璧栥€嶆彁绀猴紝涓嶄細娣疯繘涓婇潰鐨勫簳灞備緷璧栬〃銆?

瑙勫垯锛?

1. **鑳藉姏鎻愪緵鏂圭鑷繁鐨勯厤缃?*锛圞ey銆佺敾甯冦€佽闊炽€佽〃鎯呭簱锛夛紝璋冪敤鏂逛笉澶嶅埗
2. 渚濊禆涓嶆槸纭畨瑁咃細娌¤灏遍檷绾э紝涓嶈鎶ラ敊鍒峰睆
3. 瀹樻柟渚濊禆鐢辨鏋?瀹樻柟鎻掍欢缁存姢锛屽崌绾ф椂璋冪敤鏂逛笉鐢ㄦ敼
4. 鏂板瀹樻柟渚濊禆瑕佸悓鏃舵洿鏂?`/deps` 椤靛拰鏈妭琛ㄦ牸

## 6.1e 渚濊禆锛氬厛鐪嬭繍琛屾椂锛屽埆閲嶅鎵撳寘

渚濊禆鍒嗕笁灞傦紝鏌ユ壘椤哄簭**浠庢彃浠跺埌妗嗘灦**锛?

```
<鎻掍欢>/deps/python               鎻掍欢涓撳睘锛堟渶楂樹紭鍏堬級
data/deps/python                 绠＄悊鍛樿鐨勫叡浜緷璧?
杩愯鏃惰嚜甯︼紙Node node_modules / Python Lib/site-packages锛?
```

Node 瀵瑰簲锛?

```
<鎻掍欢>/deps/node_modules
data/deps/node/node_modules
杩愯鏃?node_modules
```

### 杩愯鏃惰嚜甯︿緷璧栵紙鍏ㄩ噺娓呭崟锛?

> 鍙垪**鐩存帴渚濊禆**锛涘畠浠嚜宸辩殑浼犻€掍緷璧栫敱 wheel/npm 鍖呭甫杩涙潵锛屼笉灞曞紑銆?
> 鐗堟湰浠ヨ繍琛屾椂鍖?manifest 涓哄噯锛涘崌绾ц繍琛屾椂浼氬悓姝ユ洿鏂拌繖寮犺〃銆?

**Node.js 24.20.0**

| 鍖?| Windows | Linux |
|---|---|---|
| `@napi-rs/canvas` | 1.0.13 | 1.0.13 |
| `axios` | 1.20.0 | 1.20.0 |
| `cheerio` | 1.2.0 | 1.2.0 |
| `undici` | 8.12.3 | 8.12.3 |
| `js-yaml` | 5.5.0 | 5.5.0 |
| `dayjs` | 1.11.23 | 1.11.23 |
| `lodash` | 4.18.1 | 4.18.1 |
| `qrcode` | 1.5.4 | 1.5.4 |
| `jimp` | 1.6.1 | 1.6.1 |

杩愯鏃惰繕甯?`npm`锛堢粰渚濊禆瀹夎鐢級鍜岄湠楣滄枃妤峰瓧浣擄紝涓嶇畻鎻掍欢鍙?import 鐨勫寘銆?

**Python 3.12锛圵indows 3.12.10 / Linux 3.12.15锛?*

| 鍖?| Windows | Linux |
|---|---|---|
| Pillow | 13.0.0 | 12.2.0 |
| numpy | 2.5.4 | 2.2.6 |
| requests | 2.34.2 | 2.34.2 |
| httpx | 0.28.1 | 0.28.1 |
| aiohttp | 3.14.5 | 3.14.5 |
| beautifulsoup4 | 4.15.0 | 4.15.0 |
| PyYAML | 6.0.3 | 6.0.3 |
| python-dateutil | 3.0.0 | 3.0.0 |
| pytz / tzdata | 2026.5 | 2026.5 |
| jinja2 | 3.1.6 | 3.1.6 |
| pydantic | 2.14.1 | 2.14.1 |
| tenacity | 9.2.1 | 9.2.1 |
| aiofiles | 25.1.0 | 25.1.0 |
| qrcode | 8.2 | 8.2 |
| imageio | 2.38.1 | 2.38.1 |
| emoji | 2.16.0 | 2.16.0 |
| psutil | 7.2.2 | 7.2.2 |
| lxml | 6.1.3 | 6.1.3 |
| cryptography | 50.0.2 | 50.0.2 |

**琛ㄩ噷鏈夌殑锛屾彃浠堕噷涓嶈鍐嶅甫涓€浠姐€?*

### 鎬庝箞璋冪敤鑷甫渚濊禆

杩愯鏃朵緷璧?*涓嶉渶瑕佸啓 `[[requires]]`**锛岀洿鎺?import / require锛?

```js
// Node 鎻掍欢
import axios from 'axios'
import { createCanvas } from '@napi-rs/canvas'
```

```python
# Python 鎻掍欢
from PIL import Image
import numpy as np
```

鐢诲浘浼樺厛鐢?SDK 灏佽锛堝瓧浣撹嚜鍔ㄦ敞鍐岋級锛?

```js
import { renderOps, probe } from '../_sdk/canvas-kit.mjs'
```

骞冲彴宸紓锛圵indows/Linux 鐨勫師鐢熶簩杩涘埗锛夌敱杩愯鏃惰濂斤紝鎻掍欢浠ｇ爜涓嶇敤鍒ゆ柇骞冲彴銆?

### 缂虹殑渚濊禆鎬庝箞澶勭悊

| 鎯呭喌 | 鍋氭硶 |
|---|---|
| 绾?Python / 绾?JS | 鎵撹繘鎻掍欢 `deps/`锛岃 7.9 |
| 骞冲彴鍘熺敓锛圥illow銆乶umpy銆乻harp銆乷pencv鈥︼級 | **涓嶈鎵撳寘**锛涜繍琛屾椂娌℃湁灏卞０鏄?`[[requires]]`锛岀鐞嗗憳瑁?|
| 鎯冲畨瑁呮椂鑷姩瑁?| `[[requires]]` + `download = true`锛岃鍒版彃浠惰嚜宸辩殑 `deps/` |

鍏蜂綋鍛戒护銆佹墦鍖呯孩绾胯 **7.9 渚濊禆鎬庝箞鎵撳寘**銆?

### 鎻掍欢鍖呭彧鍑嗘墦鍖呯函浠ｇ爜

| 绫诲瀷 | 鑳藉惁鎵撹繘鎻掍欢 | 渚嬪瓙 |
|---|---|---|
| 绾?Python `.py` / `py3-none-any` wheel | 鉁?| 鑷繁鍐欑殑灏忓伐鍏枫€佺函 Python 搴?|
| 绾?JS锛堟棤 `.node`锛?| 鉁?| 鑷繁鍐欑殑妯″潡 |
| 鍘熺敓鎵╁睍 / 骞冲彴 wheel | 鉂?| Pillow銆乶umpy銆乣@napi-rs/canvas`銆乻harp銆乥etter-sqlite3 |
| 骞冲彴浜岃繘鍒?| 鉂?| `.exe`銆乣.dll`銆乣.so`銆乣.node`銆乣deps/bin/` |

`qixinpack pack` 浼氭鏌?`deps/`锛屽彂鐜板氨鎶ラ敊锛?

```
涓嶈鎵撳寘骞冲彴鐩稿叧渚濊禆锛歞eps/python/PIL/_imaging.cp312-win_amd64.pyd
鏀规垚 [[requires]]锛岀敱杩愯鏃舵垨瀹夎鏃朵笅杞芥彁渚?
```

鎵€浠ユ彃浠跺寘**涓€浠藉氨鑳借法骞冲彴**锛屽钩鍙板樊寮傜敱杩愯鏃跺寘/渚濊禆瀹夎瑙ｅ喅銆?

### 渚濊禆澹版槑

```toml
[[requires]]
kind = "python"
name = "Pillow"
module = "PIL"       # import 鍚嶏紱Pillow 鐨勬ā鍧楀悕鏄?PIL
version = ">=10,<14"
```

```toml
[[requires]]
kind = "node"
name = "sharp"
version = "^0.34"
```

瑙ｆ瀽椤哄簭锛?

1. 鎻掍欢 `deps/` 閲屾湁 鈫?鐢ㄦ彃浠剁殑
2. 杩愯鏃?鍏变韩閲屾湁婊¤冻鐨勭増鏈?鈫?鐩存帴鐢?
3. 閮芥病鏈?鈫?鎻掍欢杩涘叆 `failed`锛岀鐞嗗憳鍦ㄣ€屼緷璧栥€嶉〉鎵嬪姩瑁?

`download = true` 琛ㄧず鍏佽妗嗘灦鑷姩瑁咃細

```toml
[[requires]]
kind = "python"
name = "opencv-python"
version = "4.10.*"
download = true
hashes = ["sha256:..."]
```

- 鎻掍欢鍚姩鏃跺彂鐜扮己杩欎釜鍖?鈫?鑷姩瑁呭埌**鎻掍欢鑷繁鐨?deps/**
- 瀹夎澶辫触 鈫?鎻掍欢杩?`failed`锛岄敊璇樉绀哄湪渚濊禆椤?
- 娌″啓 `download = true` 鈫?**涓嶈嚜鍔ㄤ笅杞?*锛岃繘銆屽畨瑁呭け璐?/ 缂轰緷璧栥€嶏紝绠＄悊鍛樻墜鍔ㄨˉ
- 渚濊禆瀹夎鍙彂鐢熷湪鍚姩/瀹夎闃舵锛岃繍琛屼腑涓嶅啀鑱旂綉瑁呭寘

### 绠＄悊鍛樺厹搴?

鎻掍欢娌″０鏄庛€佸惎鍔ㄦ姤锛?

```
ModuleNotFoundError: No module named 'xxx'
```

1. 鎻掍欢鐘舵€佸彉 `failed`锛岄敊璇樉绀哄湪銆屼緷璧栥€嶉〉
2. 绠＄悊鍛橀€?Python/Node銆佸～鍖呭悕鍜岀増鏈紝瑁呭埌**璇ユ彃浠剁洰褰?*
3. 閲嶈浇鎻掍欢鍗冲彲锛屼笉鐢ㄩ噸鏂版墦鍖?

鍏变韩渚濊禆缂哄け鏃朵篃鍙互鐩存帴瑁呭埌 `data/deps`锛屾墍鏈夋彃浠跺彈鐩娿€?

### 杩愯鏃跺寘

杩愯鏃跺寘涔熸槸 `.anzu`锛岀敤 `kind = "runtime"` 鍖哄垎锛?

```toml
id = "runtime-node-windows-x64"
name = "Node.js 24.20.0 (Windows x64)"
version = "24.20.0"
kind = "runtime"
exec = ["node.exe"]

[runtime]
kind = "node"
version = "24.20.0"
platform = "windows-x64"
```

- Node 鍖呮斁 `node.exe`銆乣node_modules/`銆乣fonts/`
- Python 鍖呮斁 `python.exe`銆乣Lib/site-packages/`銆乣fonts/`
- 涓婁紶鍒般€屾彃浠躲€嶉〉鎴栥€屼緷璧栥€嶉〉閮戒細鑷姩璇嗗埆锛岃鍒?`data/runtimes/<kind>/<version>/<platform>/`
- 褰撳墠骞冲彴鑷姩璁句负杩愯鏃讹紱**骞冲彴涓嶅尮閰嶇洿鎺ユ嫆缁濆畨瑁?*
- 鍚姩鏃朵細鑷姩娓呯悊 `data/runtimes` 閲岄潪褰撳墠骞冲彴鐨勮繍琛屾椂鍜?`.tmp` 娈嬬暀锛屽垪琛ㄥ彧鐣欐湰鏈鸿兘鐢ㄧ殑
- 涓嬭浇鎸夐挳鍙笅杞芥垜浠彂甯冪殑瀹屾暣杩愯鏃跺寘锛屼笉涓嬭浇 nodejs.org / python.org 瑁歌В閲婂櫒

褰撳墠宸叉墦鍖?4 涓細

```
runtime-node-windows-x64.anzu     Node 24.20.0     80MB
runtime-node-linux-x64.anzu       Node 24.20.0    106MB
runtime-python-windows-x64.anzu   Python 3.12.10   73MB
runtime-python-linux-x64.anzu     Python 3.12.15  155MB
```

鍙戝竷鍦板潃锛圙itea Release锛夛細

```
http://10.0.0.140:30008/anzu/QixinBot-release/releases/tag/runtimes-v1
```

鎺у埗鍙扮殑涓嬭浇鎸夐挳鏆傛湭鎺ワ紱鍙互鎵嬪姩涓嬭浇鍚庯紝鍦ㄣ€屼緷璧栥€嶉〉涓婁紶瀹夎銆傚彧鎻愪緵杩?4 涓畬鏁村寘锛屼笉涓嬭浇瀹樻柟瑁歌В閲婂櫒銆?

## 6.1f 娣峰悎渚濊禆锛氬悓鏃剁敤 Node.js 鍜?Python

鍙互銆?*涓€涓彃浠跺彧鏈変竴涓富杩涚▼**锛屾贩鍚堜緷璧?= 涓昏繘绋?+ 鍙︿竴绉嶈瑷€鐨勫瓙杩涚▼銆?

### manifest

```toml
exec = ["node", "app/index.js"]

# 涓や釜 [[requires]] 鍙互鍚屾椂瀛樺湪
[[requires]]
kind = "node"
name = "sharp"
version = "^0.34"

[[requires]]
kind = "python"
name = "opencv-python"
module = "cv2"
version = "4.10.*"
```

涓よ竟渚濊禆鐩綍涔熷悇鏀惧悇鐨勶細

```
<鎻掍欢>/deps/node_modules
<鎻掍欢>/deps/python
```

妗嗘灦浼氭妸涓や釜鐩綍鍒嗗埆鍔犺繘 `NODE_PATH` 鍜?`PYTHONPATH`锛屼簰涓嶅共鎵般€?

### 涓昏繘绋?Node锛岃皟 Python

```js
import { spawn } from 'node:child_process'

const python = process.env.QIXIN_PYTHON || 'python'

function runPython(code) {
  return new Promise((resolve, reject) => {
    const p = spawn(python, ['-c', code], {
      env: process.env,
      stdio: ['ignore', 'pipe', 'pipe'], // 涓嶈鎶婂瓙杩涚▼ stdout 鎺ュ埌鍗忚閫氶亾
    })
    let out = ''
    let err = ''
    p.stdout.on('data', (d) => { out += d })
    p.stderr.on('data', (d) => { err += d })
    p.on('error', reject)
    p.on('close', (code) => code === 0 ? resolve(out.trim()) : reject(new Error(err || `python exit ${code}`)))
  })
}
```

### 涓昏繘绋?Python锛岃皟 Node

```python
import os
import subprocess

node = os.environ.get("QIXIN_NODE") or "node"

out = subprocess.check_output(
    [node, "worker.mjs"],
    text=True,
    env=os.environ,
)
```

### 瑙勫垯

1. **涓嶆槸鍚屼竴杩涚▼鍚屾椂璺戜袱绉嶈瑷€**锛氫竴涓?`exec`锛屽彟涓€绉嶈瑷€閫氳繃瀛愯繘绋嬭皟鐢?
2. 鍘熺敓渚濊禆浠嶇劧**涓嶈鎵撹繘鎻掍欢鍖?*锛涜繍琛屾椂鎻愪緵锛屾垨 `[[requires]]` 璁╃鐞嗗憳瑁?
3. 鎻掍欢鍖呴噷鐨?`deps/node_modules`銆乣deps/python` 鍙斁绾?JS / 绾?Python
4. 瀛愯繘绋嬬殑 stdout/stderr 鑷繁鎺ワ紝涓嶈兘姹℃煋鎻掍欢鐨?JSON-RPC stdout
5. 鍒瘡鏉℃秷鎭兘璧锋柊杩涚▼锛氬父椹?worker锛岀敤 stdin/stdout JSON Lines 閫氫俊
6. 鎻掍欢鍗歌浇/閲嶈浇鏃惰鏉€鎺夊瓙杩涚▼锛岄伩鍏嶅鍎胯繘绋?

### 鎵撳寘

`qixinpack pack` 浼氬悓鏃跺甫涓婁袱涓緷璧栫洰褰曪紝浣嗗師鐢熸鏌ュ涓よ竟閮界敓鏁堬細

```
deps/node_modules/.../*.node   鈫?鎷掔粷
deps/python/.../*.pyd           鈫?鎷掔粷
```

鎵€浠ユ贩鍚堜緷璧栨彃浠朵粛鐒跺彲浠?*涓€浠藉寘璺ㄥ钩鍙?*锛屽钩鍙板樊寮傜敱涓よ竟鐨勮繍琛屾椂鍖呰礋璐ｃ€?

## 6.1g 鏁版嵁鏀惧摢銆佷粈涔堟椂鍊欎細涓?

杩欐槸鎻掍欢鏈€瀹规槗韪╃殑鍧戯細**鎶婅鎸佷箙鍖栫殑涓滆タ鏀惧湪妯″潡鍙橀噺閲岋紝閲嶅惎灏辨病浜?*銆?

| 鏁版嵁 | 瀛樺湪鍝?| 閲嶅惎 | 鍗囩骇鎻掍欢 | 绂佺敤/閲嶈浇 | 鍒犻櫎鎻掍欢 |
|---|---|---|---|---|---|
| `[[settings]]` | `data/plugins/<id>/data/settings.json` | 鉁?| 鉁?| 鉁?| 澶囦唤鍒?`removed-plugins` |
| `host.storage` | 妗嗘灦瀛樺偍锛圫QLite `data/plugins.db` / JSON锛?| 鉁?| 鉁?| 鉁?| 鉁咃紙瀛樺偍閲屼繚鐣欙級 |
| `[[shared]]` | `data/qixin.db` / `data/shared.json` | 鉁?| 鉁?| 鉁?| 鉂?|
| 鎻掍欢鑷繁鍐欑殑 `data/` 鏂囦欢 | `data/plugins/<id>/data/` | 鉁?| 鉁?| 鉁?| 澶囦唤鍒?`removed-plugins` |
| 妯″潡鍙橀噺 / `setInterval` | 杩涚▼鍐呭瓨 | 鉂?| 鉂?| 鉂?| 鉂?|

 > 鍒犻櫎鎻掍欢鏃讹紝`data/plugins/<id>/data/` 浼氱Щ鍔ㄥ埌 `data/removed-plugins/<id>-<鏃堕棿>/data/`锛屼笉浼氱洿鎺ュ垹锛?
> 閲嶈鎻掍欢涓嶄細鑷姩鎭㈠锛岄渶瑕佹墜鍔ㄦ妸澶囦唤鎷峰洖銆備唬鐮併€佷緷璧栥€乣[[shared]]` 浼氭竻鎺夈€?

### 姝ｇ‘鍒濆鍖?

```js
let settings = {}
let state = null

async function initialize({ settings: s }) {
  settings = s || {}
  state = await host.storage.get('state')      // 鍏堣
  if (!state) {                                 // 鍙湁涓嶅瓨鍦ㄦ墠鍐欓粯璁?
    state = { nextAt: 0 }
    await host.storage.set('state', state)
  }
  return { api_version: '1.0' }
}
```

**涓嶈**鍦?`initialize` 閲屾棤鏉′欢 `set` 榛樿鍊尖€斺€旈偅浼氭妸鐢ㄦ埛涓婃淇濆瓨鐨勭姸鎬佸啿鎺夈€?

### 鐢熷懡鍛ㄦ湡

- `initialize`锛氳璁剧疆銆佽鐘舵€併€佽捣瀹氭椂鍣?
- `set_settings`锛氬悎骞舵柊鍊硷紱闇€瑕佹椂閲嶆帓瀹氭椂鍣?
- `shutdown`锛氭竻 `setInterval`銆佹潃瀛愯繘绋嬨€佽惤鐩?
- 绂佺敤/閲嶈浇锛氳繘绋嬪仠姝紱`host.storage`銆乣data/`銆乣[[shared]]` 閮戒繚鐣?
- 鍒犻櫎锛氫唬鐮?渚濊禆/鍏变韩 key 娓呯悊锛沗data/` 绉诲埌 `data/removed-plugins/<id>-<鏃堕棿>/`

### 鍏变韩鏁版嵁

鍏变韩鍊煎彧鍦?*鍒犻櫎鎻掍欢**鏃舵竻锛涢噸鍚€侀噸杞姐€佺鐢ㄩ兘涓嶄細涓€?
涓嶈鎶?姣忎釜缇ょ嫭绔?鐨勪笢瑗垮杩涗竴涓叡浜瓧绗︿覆鐒跺悗瑕嗙洊鏁翠釜瀵硅薄鈥斺€旂敤甯?chat key 鐨?JSON锛屾垨鐩存帴鐢?`host.storage`銆?

## 6.2 鍏变韩鏁版嵁

鎻掍欢鍙互鎶婅嚜宸辩殑涓€閮ㄥ垎鏁版嵁鎵樼缁欐鏋讹紝鍏朵粬鎻掍欢璇汇€?

```toml
[[shared]]
key = "persona"
description = "褰撳墠浜鸿"
default = "灏忛哺楸?
```

- key 鑷姩鍔?`<鎻掍欢id>.` 鍓嶇紑 鈫?`ai-chat.persona`锛屼笉浼氭挒
- **鍙湁澹版槑鑰呰兘鍐?*锛屽叾浠栨彃浠跺彧璇?
- **娌″０鏄庡氨鍐欎笉杩涘幓**锛歚host.sharedSet` / `host.shared_set` 浼氭姤
  銆屽彧鑳藉啓鑷繁鍦?manifest 鐨?[[shared]] 閲屽０鏄庤繃鐨?key銆嶃€?
  鍐欑殑鏃跺€欑敤瀹屾暣 key锛坄<鎻掍欢id>.<key>`锛夛紝鍒彧鍐?`key`
- 瀛樺湪妗嗘灦缁熶竴瀛樺偍锛歋QLite 妯″紡鏄?`data/qixin.db`锛孞SON 妯″紡鏄?`data/shared.json`
- **閲嶅惎銆侀噸杞姐€佺鐢ㄦ彃浠堕兘涓嶄細涓?*锛涘彧鏈夊垹闄ゆ彃浠舵墠娓呮帀瀹冪殑鍏变韩 key
- 鍏变韩鍊煎啓鍏ヤ細鍚屾椂钀界洏鍒板綋鍓嶅瓨鍌ㄥ悗绔紝涓嶆槸鍙啓鍐呭瓨

```js
// AI 鎻掍欢锛氳鑷繁鐨?
const persona = await host.sharedGet('ai-chat.persona')

// 浜鸿鎻掍欢锛氳鍒汉鐨勶紙鍙锛?
const cur = await host.sharedGet('ai-chat.persona')
```

鍐欒鍥炶嚜宸辩殑鎻掍欢閲屽仛銆傚鏋滀汉璁炬彃浠惰鏀逛汉璁撅紝姝ｇ‘鍋氭硶鏄細

1. AI 鎻掍欢鎻愪緵鑳藉姏 `ai.persona`锛屾毚闇?`set` 鏂规硶
2. 浜鸿鎻掍欢 `host.capability('ai.persona', {action:'set', name:'鍌插▏'})`

**鑳藉姏璐熻矗"鏀?锛屽叡浜暟鎹礋璐?璇?銆?* 鍓嶈€呮湁閫昏緫鍜屾潈闄愶紝鍚庤€呭彧鏄€笺€?

### 鑳藉姏 vs 鍏变韩鏁版嵁

| | 鍏变韩鏁版嵁 | 鑳藉姏 |
|---|---|---|
| 璇箟 | 璇讳竴涓€?| 璋冧竴涓柟娉?|
| 鍐欏叆 | 鍙湁 owner | 鐢辨彁渚涜€呴€昏緫鍐冲畾 |
| 閫傚悎 | 浜鸿鍚嶃€佸紑鍏崇姸鎬?| 鏀逛汉璁俱€佺敓鎴愯闊?|

---

## 6.3 鍛ㄦ湡浠诲姟

**鍙戣鐗?*閲屾彃浠跺父椹伙紝鍛ㄦ湡浠诲姟鑷繁璧疯鏃跺櫒锛?

```js
serve({
  async initialize() {
    setInterval(() => checkAndPush().catch((e) => host.log('warn', e.message)), 5 * 60 * 1000)
    return { api_version: '1.0' }
  },
})
```

娉ㄦ剰锛?

- 鍒湪妯″潡椤跺眰鐩存帴 `setInterval`锛屾斁鍦?`initialize` 閲岋紝鏂逛究鎷垮埌璁剧疆
- 鍑洪敊瑕?catch锛屼笉鐒朵竴涓紓甯稿彲鑳藉甫璧板畾鏃跺櫒
- 闇€瑕侀噸鍚悗涓嶉噸缃紝灏辨妸"涓婃鎵ц鏃堕棿"瀛?`host.storage`锛屽惎鍔ㄦ椂琛ヤ竴娆?

## 6.4 杩愯鐜

妗嗘灦浼氳嚜鍔ㄦ娴嬫彃浠堕渶瑕佷粈涔堣繍琛屾椂锛?*缂轰簡涓嶄細绛夊埌 fork 鎵嶆姤閿?*锛學ebUI 涓婄洿鎺ユ樉绀猴細

```
id    : weather
state : missing_runtime
error : PATH 閲屾壘涓嶅埌 node銆傝瀹夎 Node.js锛堝缓璁?18+锛夛紝
        鎴栧湪 config.toml 鐨?[plugin.env] 閲岃缃?PATH锛?
        涔熷彲浠ユ妸 node 鏀捐繘鎻掍欢鍖呯殑 deps/ 骞舵妸 exec 鏀规垚 ["./deps/node", ...]
```

### 鑷姩鎺ㄦ柇

| `exec[0]` | 鎺ㄦ柇鐨勮繍琛屾椂 |
|---|---|
| `node` / `node.exe` | Node |
| `python` / `python3` | Python |
| `deno` / `bun` | Deno / Bun |
| 鍏朵粬 | 浜岃繘鍒讹紙鍙鏌ユ枃浠跺湪涓嶅湪锛?|

### 鏄惧紡澹版槑锛堟帹鑽愶級

```toml
[runtime]
kind = "node"
version = ">=18"
platform = "windows"   # 鍙€夛細闄愬埗鍙湪鏌愪釜绯荤粺鍔犺浇
```

`version` 鏀寔 `>=` `<=` `>` `<` `=`锛屼笉鍐欏氨鏄笉妫€鏌ョ増鏈€?

### 骞冲彴闄愬埗锛坄platform`锛?

甯?*鍘熺敓妯″潡**鐨勬彃浠讹紙`.node` / `.so` / 缂栬瘧濂界殑浜岃繘鍒讹級蹇呴』鍐?`platform`锛?
鍚﹀垯鎹㈢郴缁熶細鍚姩澶辫触锛?

```toml
[runtime]
kind = "node"
version = ">=18"
platform = "windows"        # 鍙湪 Windows 鍔犺浇
# platform = "linux"        # 鍙湪 Linux
# platform = "windows|linux" # 閮借
# platform = "darwin"       # macOS
```

涓嶅尮閰嶆椂鎻掍欢鐘舵€佹槸 `wrong_platform`锛學ebUI 鏄剧ず锛?

```
杩欎釜鎻掍欢鍙敮鎸?windows锛屽綋鍓嶆槸 linux
```

**涓轰粈涔堥渶瑕佸畠**锛歚@napi-rs/canvas` 杩欑被鍖呯殑 `.node` 鏄寜骞冲彴缂栬瘧鐨勶紝
鍖呴噷甯?Windows 鐗堝氨鍙兘 Windows 鐢ㄣ€備竴涓寘濉炰袱涓钩鍙颁細缈诲€嶏紙27MB 脳 2锛夛紝
鎵€浠ユ帹鑽?*鎸夊钩鍙板垎鍒彂鍖?*銆?

涓嶆弧瓒虫椂鍚屾牱鏄?`missing_runtime`锛?

```
妫€娴嬪埌 node 16.20.0锛屼絾鎻掍欢瑕佹眰 >=18
```

**涓轰粈涔堟帹鑽愬０鏄?*锛氳嚜鍔ㄦ帹鏂潬 `exec[0]` 鐨勫瓧闈㈠悕瀛楋紝鍝ぉ浣犳妸鍛戒护鏀逛釜鍚嶅氨澶辨晥浜嗐€傚０鏄庝簡鏇寸ǔ锛屼篃鏂逛究绠＄悊鍛樹竴鐪肩湅鍑鸿瑁呬粈涔堛€?

### 澶栭儴渚濊禆澹版槑

`[runtime]` 绠¤В閲婂櫒锛宍[[requires]]` 绠℃彃浠惰璋冪敤鐨?*绯荤粺鍛戒护**锛?

```toml
[[requires]]
name = "ffmpeg"
kind = "binary"          # binary锛堥粯璁わ級| env | file
value = "ffmpeg"
hint = "apt install ffmpeg  /  brew install ffmpeg"
```

缂哄け鏃剁姸鎬佹槸 `missing_dependency`锛屾彁绀洪噷甯︿笂 `hint`锛?

```
缂哄皯渚濊禆 ffmpeg锛歛pt install ffmpeg  /  brew install ffmpeg
```

涓夌 kind锛?

| kind | value 鏄粈涔?| 妫€鏌ユ柟寮?|
|---|---|---|
| `binary` | 鍛戒护鍚?| `PATH` 閲屾壘 |
| `env` | 鐜鍙橀噺鍚?| 鍊奸潪绌?|
| `file` | 璺緞 | 鏂囦欢瀛樺湪 |
| `plugin` | 鎻掍欢 id | 瑁呮病瑁咃紙鐪嬫竻鍗曢噷鏈夋病鏈夛級 |

**`kind = "plugin"`** 鐢ㄦ潵渚濊禆鍙︿竴涓彃浠讹紝姣斿 SQLite 鏈嶅姟锛?

```toml
[[requires]]
name = "SQLite 瀛樺偍"
kind = "plugin"
value = "sqlite"
```

瑁呬簡 `sqlite.anzu` 灏辫兘鐢紝娌¤鏃剁姸鎬佹槸 `missing_dependency`锛?

```
缂哄皯渚濊禆 SQLite 瀛樺偍锛氶渶瑕佸厛瀹夎鎻掍欢 sqlite锛堝搴旂殑 .anzu 鍖咃級锛岃濂藉悗鍚敤鏈彃浠跺嵆鍙?
```

> 杩欐槸銆岀郴缁熺粍浠躲€嶇殑瀹炵幇鏂瑰紡锛?*缁勪欢鏄彃浠讹紝浣嗚鍒殑鎻掍欢褰撴垚鍩虹璁炬柦**銆?
> 瑁呬簡灏辩敓鏁堬紝鍗镐簡灏辨姤缂轰緷璧栵紝涓嶉渶瑕佹敼妗嗘灦銆?

### 涓夌鐘舵€?

| state | 鍚箟 |
|---|---|
| `ready` | 姝ｅ父 |
| `missing_runtime` | 杩愯鐜涓嶆弧瓒筹紝**涓嶆槸鎻掍欢鐨勯棶棰?* |
| `failed` | 鎻掍欢鑷韩鍚姩澶辫触 |

`missing_runtime` 鍜?`failed` 鍒嗗紑锛屾槸涓轰簡璁╀汉涓€鐪肩湅鍑?璇ヨ鐜"杩樻槸"鎻掍欢鏈?bug"銆?

---

## 6.5 澶栭儴渚濊禆锛坒fmpeg 涔嬬被锛?

鎻掍欢瑕佺敤澶栭儴鍛戒护鏃讹紝**鎸夎繖涓『搴忔壘**锛?

1. 璁剧疆椤癸紙绠＄悊鍛樺湪璁剧疆椤靛～鐨勮矾寰勶紝鏈€楂樹紭鍏堬級
2. 鐜鍙橀噺锛坄FFMPEG_PATH`锛?
3. `PATH`

妗嗘灦浼氭妸 `[plugin] env` 娉ㄥ叆鍒版瘡涓彃浠惰繘绋嬶紝绯荤粺鐜鍙橀噺涔熼粯璁ょ户鎵匡細

```toml
# config.toml
[plugin]
env = { FFMPEG_PATH = "C:\\tools\\ffmpeg.exe" }
```

鎻掍欢閲岋細

```js
const ffmpeg = settings.ffmpegPath || process.env.FFMPEG_PATH || 'ffmpeg'
```

**缁濆涓嶈鍐欐璺緞**銆俉indows 鏄?`ffmpeg.exe`锛孡inux 鏄?`ffmpeg`锛屽啓姝诲氨璺ㄤ笉浜嗗钩鍙般€?

### ffmpeg 鏈韩鎬庝箞鍒嗗彂

| 鏂瑰紡 | 閫傚悎 | 浠ｄ环 |
|---|---|---|
| 濉炶繘 `.anzu` 鐨?`deps/` | 鎯冲仛鍒板紑绠卞嵆鐢?| 鍖呬綋 +30~80MB |
| 瑕佹眰绯荤粺瀹夎 + 璁剧疆椤垫彁绀?| 鑷敤銆佹湇鍔″櫒 | 鐢ㄦ埛瑕佹墜鍔ㄨ |
| 棣栨杩愯涓嬭浇 | 鐜颁唬鎻掍欢鐨勫父瑙佸仛娉?| 瑕佸鐞嗕笅杞藉け璐?|

涓夌閮借锛?*framework 涓嶄粙鍏?*鈥斺€旀彃浠跺湪鑷繁杩涚▼閲?spawn 浠€涔堬紝瀹夸富鏈潵灏辩涓嶇潃銆傝繘绋嬭竟鐣屽氨鏄潈闄愯竟鐣屻€?

---

## 6.6 宸ュ叿闈㈡澘锛圓I 绫绘彃浠讹級

妗嗘灦瀵艰埅閲?*娌℃湁**銆屽伐鍏枫€嶉〉銆傚伐鍏峰彧瀵?AI 绫绘彃浠舵湁鎰忎箟锛屾墍浠ュ畠鍑虹幇鍦ㄨ嚜宸辩殑璁剧疆椤甸噷銆?

鎻掍欢澹版槑锛?

```toml
use_tools = true
```

鏁堟灉锛氭彃浠惰鎯呴〉锛坄/plugin/<id>/`锛夊鍑恒€屽彲鐢ㄥ伐鍏枫€嶅尯鍧楋紝**鍙垪鏈彃浠跺０鏄庣殑宸ュ叿**鍜屽弬鏁帮紱鍏ㄩ儴鎻掍欢鐨勫伐鍏峰湪 `/tools`锛堜笉鍦ㄥ鑸噷锛岀粰 AI 绫绘彃浠舵帓鏌ョ敤锛夈€?

**浠€涔堟椂鍊欏姞**锛氳繖涓彃浠朵細璋?`host.listTools()`銆佹妸宸ュ叿鍒楄〃濉炵粰妯″瀷锛圓I 鑱婂ぉ绫伙級銆?

**浠€涔堟椂鍊欎笉鍔?*锛氭櫘閫氭寚浠ゆ彃浠躲€備笉鍔犲氨鐪嬩笉鍒板伐鍏烽潰鏉匡紝椤甸潰鏇村共鍑€銆?

---

### 鍔犺浇椤哄簭

妗嗘灦**鍒嗕袱杞?*鍔犺浇鎻掍欢锛?

1. **绗竴杞?*锛歚kind = "service"` 鐨勬彃浠?+ 琚叾浠栨彃浠?`[[requires]] kind="plugin"` 鐐瑰悕鐨勬彃浠?
2. **绗簩杞?*锛氬叾浣欐櫘閫氭彃浠?

鎵€浠ュ０鏄庝簡鎻掍欢渚濊禆鏄畨鍏ㄧ殑锛屼笉浼氬洜涓哄瓧姣嶅簭锛坄ai-chat` < `sqlite`锛夎€岃鎶ョ己渚濊禆銆?

鏃ュ織閲岃兘鐪嬪埌锛?

```
绗竴杞姞杞界郴缁熺粍浠?plugins=[sqlite llm]
```

---

## 6.7 鏈嶅姟鎻掍欢锛堝熀纭€璁炬柦锛?

濡傛灉鏌愪釜鍔熻兘**澶氫釜鎻掍欢閮借鐢?*锛圠LM 璋冪敤銆乀TS銆佺粯鍥撅級锛屼笉瑕佹瘡涓彃浠跺悇鍐欎竴閬嶏紝鍋氫竴涓湇鍔℃彃浠讹細

```toml
id = "llm"
name = "LLM 鏈嶅姟"
kind = "service"          # 涓嶆帴娑堟伅锛屽彧鎻愪緵鑳藉姏
provides = ["llm.chat@1"]

[[capability]]
name = "llm.chat"

[capability.parameters]
type = "object"
required = ["messages"]
```

鍏朵粬鎻掍欢锛?

```js
const r = await host.capability('llm.chat', { messages, model: 'fast' })
```

**`kind = "service"` 鐨勪綔鐢?*锛?

- 鍒嗗彂娑堟伅鏃剁洿鎺ヨ烦杩囷紙涓嶇敤姣忔璋?`handle_message` 杩斿洖 false锛?
- WebUI 閲屽崟鐙綊绫伙紝鍜屼笟鍔℃彃浠跺尯鍒嗗紑
- 璇箟鏄庣‘锛氳繖鏄熀纭€璁炬柦锛屼笉鏄笟鍔?

### 瀹屾暣绀轰緥

`dist/llm/` 鏄竴涓兘鐩存帴鐢ㄧ殑 LLM 鏈嶅姟鎻掍欢锛屾紨绀轰簡杩欐潯閾剧殑瀹屾暣鍐欐硶锛?

- `kind = "service"` 鈥斺€?涓嶆帴娑堟伅
- `provides` + `[[capability]]` 鈥斺€?鑳藉姏澹版槑鍜屽弬鏁?schema
- `[[settings]]` 鈥斺€?鍥涚被鎺т欢锛坰tring / password / number锛?
- 璋冨閮?API + 閿欒鍒嗙被锛坄retryable`锛?

楠岃瘉杩囩殑涓夌缁撴灉锛?

```
鏈厤 key      鈫?{"ok":false,"error":"LLM 鏈厤缃?API Key锛岃鍦ㄦ彃浠惰缃噷濉啓"}
閰嶄簡鍋?key    鈫?{"ok":false,"error":"璇锋眰澶辫触: fetch failed","retryable":true}
閰嶇湡 key      鈫?{"ok":true,"data":{"text":"...","usage":{...}}}
```

鍏朵粬鎻掍欢杩欐牱鐢細

```js
const r = await host.capability('llm.chat', {
  messages: [{ role: 'user', content: '浣犲ソ' }],
})
if (r?.ok) reply(r.data.text)
```

**杩欏氨鏄€屼竾鐗╃殕鎻掍欢銆嶇殑鏍锋澘**锛歀LM 杩欑涓滆タ涓嶅杩涙鏋讹紝鍋氭垚涓€涓湇鍔℃彃浠讹紝鍑洪棶棰樻敼瀹冨氨琛屻€?

### 浠€涔堣鍋氭垚鏈嶅姟鎻掍欢

| 璇ュ仛鎴愭湇鍔℃彃浠?| 璇ュ悇鑷疄鐜?|
|---|---|
| 闇€瑕侀泦涓厤缃紙API key锛?| 绾伐鍏峰簱锛堝瓧绗︿覆澶勭悊锛?|
| 闇€瑕侀檺娴?閲嶈瘯/缁熻 | 鏃犵姸鎬佽绠?|
| 澶氫釜鎻掍欢閮借璋?| 鍙湁鑷繁鐢?|

**涓€涓粡楠屾硶鍒?*锛氬鏋滀袱涓彃浠堕兘瑕併€岄厤缃悓涓€涓?key銆嶏紝灏辫鎶芥垚鏈嶅姟鎻掍欢銆?

---

## 6.8 鐢诲浘锛氱敤 `_sdk/canvas-kit.mjs`锛屽埆鑷繁甯﹀師鐢熸ā鍧?

`@napi-rs/canvas` 鐢?*杩愯鏃跺叡浜緷璧?*鎻愪緵锛屾彃浠跺寘涓嶆墦鍖呭師鐢熸ā鍧椼€?
SDK 閲屽甫浜嗕竴涓杽灏佽 `_sdk/canvas-kit.mjs`锛?

```js
import { renderOps, probe } from '../_sdk/canvas-kit.mjs'
```

```js
// 鐢讳竴寮?480脳480 鐨勫崱鐗?
const buffer = await renderOps({
  width: 480,
  height: 480,
  background: '#f6f5f2',
  ops: [
    { type: 'rect', x: 20, y: 20, w: 440, h: 440, fill: '#fff', radius: 16 },
    { type: 'text', text: '鍗婂悏', x: 240, y: 120, size: 56, font: 'Mamelon', align: 'center', color: '#b4453a' },
    { type: 'text', text: '鍦ㄦ椂灏氫笂鑺遍挶', x: 240, y: 200, size: 28, font: 'sakura', align: 'center' },
  ],
})
// buffer 鈫?鍙戦€佹椂 `base64://${buffer.toString('base64')}`
```

### 鏀寔鐨?op

| type | 鍙傛暟 | 璇存槑 |
|---|---|---|
| `image` | `src x y w h round?` | `src` 鏀寔 http / `base64://` / `data:` / 鏈湴缁濆璺緞 |
| `rect` | `x y w h fill? stroke? radius? lineWidth?` | |
| `text` | `x y text size font color bold? align? baseline?` | 鍩虹鏂囧瓧 |
| `text` + `wrap` | 涓婇潰鐨?+ `wrap maxLines? lineHeight?` | 鑷姩鎶樿 |
| `text` + `vertical` | 涓婇潰鐨?+ `gap` | 绔栨帓 |
| `ellipsis` | `x y text wrap size font color` | 瓒呭鎴柇鍔?`鈥 |

### 閲忓浘鐗囧昂瀵?

```js
const sizes = await probe(['https://...', 'https://...'])
// [{url, width, height}]
```

### 杩樹笉澶熺敤锛熺洿鎺ユ嬁搴曞眰鑳藉姏

`canvas-kit` 闄や簡 `renderOps` / `probe`锛岃繕瀵煎嚭
`ensureFonts()` / `createCanvas` / `loadImage` / `GlobalFonts`锛?

```js
import { ensureFonts, createCanvas, loadImage } from '../_sdk/canvas-kit.mjs'
ensureFonts()
const img = await loadImage('D:/pics/a.webp')   // 涔熸帴鍙?Buffer
const canvas = createCanvas(400, 600)
canvas.getContext('2d').drawImage(img, sx, sy, sw, sh, 0, 0, 400, 600) // 婧愮煩褰㈣鍓?
```

闇€瑕?*婧愮煩褰㈣鍓€侀€愬儚绱犲鐞?*锛堜緥濡傛极鐢荤珫鍒囨墦涔辫繕鍘熴€佺缉鐣ュ浘瑁佸垏锛夋椂鐢ㄨ繖濂楋紱
`loadImage` 鏀寔鏈湴璺緞 / http / `data:` / `base64://` / Buffer銆?

### 瀛椾綋

- 杩愯鏃跺叡浜洰褰?`data/deps/fonts/` 閲岀殑瀛椾綋鑷姩娉ㄥ唽锛堥粯璁ら湠楣滄枃妤凤級
- 鎻掍欢鑷繁鐨?`assets/fonts/` 涔熶細娉ㄥ唽锛屽埆鍚?= 鏂囦欢鍚嶅幓鎵╁睍鍚?
- 涓嶆寚瀹?`font` 鏃剁敤闇為箿鏂囨シ锛屼腑鏂囦笉浼氬彉鏂瑰潡

### 杩愯鏃朵緷璧?

`@napi-rs/canvas` 鐢辫繍琛屾椂鍖呮彁渚涳紱**涓嶈**鍦ㄦ彃浠?`deps/` 閲屾斁 `.node` 鏂囦欢锛坬ixinpack 浼氭嫤鎴級銆?
鍏变韩渚濊禆缂哄け鏃讹紝鍘绘帶鍒跺彴銆屼緷璧栥€嶉〉瀹夎锛屾垨璁╃鐞嗗憳琛ャ€?

## 6.9 骞跺彂锛堥€熸煡锛?

```toml
concurrency = "session"   # 涓嶅悓缇ゅ苟琛岋紱涓嶅啓 = 鏁翠釜鎻掍欢涓茶
```

| 鎻掍欢鍋氫粈涔?| 閫変粈涔?|
|---|---|
| 鏌ヨ绫伙紙澶╂皵銆佽繍鍔匡級 | `session` |
| 鏈夊叡浜姸鎬?| 涓嶅啓锛堥粯璁や覆琛岋級 |
| 闀夸氦浜掞紙`host.ask`锛?| `session` |

**璇︾粏璇存槑銆佸疄娴嬫暟鎹€佸拰鍐峰嵈鐨勫叧绯昏 搂6.20銆?*


## 6.10 绱犳潗鐩綍锛氱粺涓€鏀?`assets/`

### 灏变竴涓害瀹氾紝鍒悶鑺辨牱

```
<鎻掍欢>/
鈹溾攢鈹€ manifest.toml
鈹溾攢鈹€ app/
鈹?  鈹斺攢鈹€ index.js          鈫?浠ｇ爜
鈹斺攢鈹€ assets/               鈫?鎵€鏈夌礌鏉愶紝鍏ㄦ斁杩欓噷
    鈹溾攢鈹€ img/              鈫?鍥剧墖
    鈹溾攢鈹€ audio/            鈫?闊抽
    鈹溾攢鈹€ video/            鈫?瑙嗛
    鈹斺攢鈹€ fonts/            鈫?瀛椾綋
```

**娌℃湁 `app/assets`锛屾病鏈?`app/fonts`**鈥斺€斾互鍓嶇殑鍐欐硶妗嗘灦杩樿锛堝悜鍚庡吋瀹癸級锛?
浣嗘柊鎻掍欢涓€寰嬬敤鍖呮牴鐨?`assets/`銆?

### 鏍囧噯瀛愮洰褰?vs 鑷畾涔夊瓙鐩綍

**杩欏洓涓槸鏍囧噯鐩綍锛屼笉鐢ㄥ０鏄?*锛?

```
assets/img/     鍥剧墖
assets/audio/   闊抽
assets/video/   瑙嗛
assets/fonts/   瀛椾綋锛坈anvas 鑷姩娉ㄥ唽鎴愬叏灞€瀛椾綋锛?
```

**鑷繁鍙﹀紑鐨勫瓙鐩綍锛岃鍦?manifest 閲屽０鏄?*锛?

```toml
[assets]
dirs = ["templates", "data"]
```

妗嗘灦鍔犺浇鏃舵牎楠?`assets/templates` 鍜?`assets/data` 瀛樺湪锛屼笉瀛樺湪鎵撹鍛婏紙涓嶉樆姝㈠姞杞斤級銆?

**涓轰粈涔堝０鏄?*锛氳妗嗘灦鍜屽叾浠栦汉涓€鐪肩煡閬撹繖涓彃浠朵細璇诲啓鍝簺绱犳潗鐩綍锛?
涔熻鎵撳寘宸ュ叿鑳芥鏌ユ湁娌℃湁婕忔墦鏂囦欢銆?

**鏍囧噯鐩綍涓嶇敤鍐?*锛屽啓浜嗗弽鑰屼細璀﹀憡銆屾爣鍑嗙礌鏉愮洰褰曚笉鐢ㄥ０鏄庛€嶃€?

### 鎻掍欢鎬庝箞鎷垮埌璺緞

妗嗘灦娉ㄥ叆鐜鍙橀噺锛屼笉鐢ㄨ嚜宸辩畻鐩稿璺緞锛?

```js
process.env.QIXIN_ASSETS_DIR    // assets/ 鐨勭粷瀵硅矾寰?
process.env.QIXIN_PLUGIN_DIR    // 杩愯鍖烘牴鐩綍
process.env.QIXIN_DATA_DIR      // 鎸佷箙鏁版嵁鐩綍
process.env.QIXIN_PLUGIN_ID     // 鎻掍欢 id
process.env.QIXIN_OWNER         // 涓讳汉 QQ锛堝垪琛紱鎸?| 瑙ｆ瀽锛屾棫閫楀彿鍏煎锛屾潵鑷潈闄愰〉銆屼富浜?QQ銆嶏級锛涙病閰嶅氨娌℃湁杩欎釜鍙橀噺
```

```js
import path from 'node:path'
const file = path.join(process.env.QIXIN_ASSETS_DIR, 'img', 'cat.png')
await host.reply(chat, [{ type: 'image', data: { file } }])
```

### 妗嗘灦杩愯鏃剁幆澧冿紙Node / Python 璺緞锛?

绠＄悊鍛樺湪鎺у埗鍙般€岃繍琛屾椂鐜銆嶉噷鎸囧畾 Node.js / Python 璺緞锛屼繚瀛樺湪 `data/runtime.json`銆?
妗嗘灦鍚姩鎻掍欢鏃讹紝濡傛灉 `exec[0]` 鏄?`node` / `node.exe` / `python` / `python3`锛屼細鑷姩鎹㈡垚杩欎釜璺緞锛?
**涓嶄緷璧栫郴缁?PATH 閲岀殑榛樿鐗堟湰**銆傛敼瀹岃矾寰勯渶瑕侀噸杞?閲嶅惎鎻掍欢鎵嶇敓鏁堛€?

鎻掍欢杩涚▼閲屽彲浠ョ洿鎺ヨ锛?

```js
process.env.QIXIN_NODE        // 绠＄悊鍛橀厤缃殑 Node 璺緞锛堟病閰嶇疆灏辨病鏈夛級
process.env.QIXIN_PYTHON      // 绠＄悊鍛橀厤缃殑 Python 璺緞锛堟病閰嶇疆灏辨病鏈夛級
process.env.QIXIN_PLUGIN_ID   // 鎻掍欢 id
process.env.QIXIN_PLUGIN_DIR  // 杩愯鍖烘牴鐩綍
process.env.QIXIN_DATA_DIR    // 鎸佷箙鏁版嵁鐩綍
process.env.QIXIN_ASSETS_DIR  // 绱犳潗鐩綍
```

渚濊禆鐩綍涔熶細鑷姩娉ㄥ叆锛?

```
deps/node_modules 鈫?NODE_PATH
deps/python       鈫?PYTHONPATH
deps/bin          鈫?PATH 鏈熬
```

`initialize` 杩樹細鏀跺埌锛?

```js
async initialize({ plugin_id, data_dir, host_version, settings }) { ... }
```

### 鎬庝箞鐢ㄦ鏋剁殑瑙ｉ噴鍣ㄨ捣瀛愯繘绋?

涓嶈鍐欐 `node` / `python` 鎴?`C:\...`锛岀敤褰撳墠杩涚▼锛?

```js
// Node 鎻掍欢
const node = process.execPath
spawn(node, ['worker.js'])

// 鎴栬€呮鏋堕厤缃殑璺緞锛堝彲鑳戒负绌猴級
const node2 = process.env.QIXIN_NODE || process.execPath
```

```python
# Python 鎻掍欢
import sys, subprocess
subprocess.run([sys.executable, 'worker.py'])
```

鍙﹀ `config.toml` 鐨?`[plugin] env` 鍙互缁?*鎵€鏈夋彃浠?*娉ㄥ叆棰濆鐜鍙橀噺锛?

```toml
[plugin]
env = { MY_API = "xxx" }
```

### 鍙戞湰鍦扮礌鏉?

**缁濆璺緞**锛屽繀椤诲湪 `data/` 涓嬶紙瀹夊叏闄愬埗锛夛紝**鍗曟枃浠?20MB 涓婇檺**銆?

```js
// 鏂瑰紡涓€锛氱粰璺緞锛屾鏋惰鐩樿浆 base64
{ type: 'image', data: { file: '/abs/data/plugins/x/assets/img/a.png' } }

// 鏂瑰紡浜岋細鑷繁杞?base64
{ type: 'image', data: { file: `base64://${b64}` } }
```

| 鏂瑰紡 | 閫傚悎 | 浠ｄ环 |
|---|---|---|
| 缁濆璺緞 | 灏忓浘銆侀绻佸彂 | 姣忔璇荤洏 |
| base64 | 澶у浘銆佽缂撳瓨 | 鍐呭瓨澶氫竴浠?|

### 瀛椾綋锛氭鏋舵湁鍏滃簳

**鐢诲浘涓嶇敤甯﹀瓧浣撲篃琛?*鈥斺€旇繍琛屾椂鍏变韩瀛椾綋鐩綍 `data/deps/fonts/` 鑷甫**闇為箿鏂囨シ**锛圤FL-1.1 寮€婧愬崗璁級銆?

```js
// 涓嶆寚瀹?font锛屽氨鐢ㄦ鏋剁殑闇為箿鏂囨シ
{ type: 'text', text: '涓枃', x: 100, y: 100, size: 24 }
```

瑕佽嚜宸辩殑瀛椾綋锛?

```
<鎻掍欢>/assets/fonts/MyFont.ttf
```

`canvas-kit` 鍚姩鏃舵壂鎻?*鎵€鏈夋彃浠?*鐨?`assets/fonts/` 鍜屽叡浜瓧浣撶洰褰曪紝鍒悕 = 鏂囦欢鍚嶃€傜劧鍚庯細

```js
{ type: 'text', text: '涓枃', font: 'MyFont', ... }
```

**鎵弿椤哄簭**锛堝悓鍚嶆椂鍚庨潰鐨勮鐩栧墠闈㈢殑锛夛細

```
<鎻掍欢>/assets/fonts/
<鎻掍欢>/assets/font/
<鎻掍欢>/app/fonts/     鈫?鏃х殑锛屽吋瀹?
<鎻掍欢>/fonts/         鈫?鏃х殑锛屽吋瀹?
```

鐪熷疄渚嬪瓙锛?

| 鎻掍欢 | 鐢ㄤ粈涔堝瓧浣?|
|---|---|
| `cngal` | 涓嶆寚瀹?鈫?妗嗘灦鐨勯湠楣滄枃妤?|
| `fortune` | 鑷甫 `Mamelon.otf`锛堟爣棰橈級+ `sakura.ttf`锛堢鏂囷級锛屼笉鐢ㄦ鏋剁殑 |

### 鑳藉拰鍒殑鎻掍欢鍏变韩绱犳潗鍚?

**鎶€鏈笂鑳?*锛堣矾寰勫彲绠楋級锛?*浣嗕笉鎺ㄨ崘**鈥斺€旇€﹀悎澶揣銆?

涓変釜鏇寸ǔ鐨勫姙娉曪細

1. **澶嶅埗涓€浠?*鍒拌嚜宸辩殑 `assets/`锛堢礌鏉愪笉澶ф椂鏈€绠€鍗曪級
2. **鐢ㄨ兘鍔?*锛氳瀵规柟鎻愪緵 `xxx.asset` 鑳藉姏
3. **鐢ㄥ叡浜暟鎹?*锛歚host.sharedSet('my-plugin.icon', base64)`锛坘ey 瑕佸厛鍦?`[[shared]]` 澹版槑锛屽彧閫傚悎鍑犲崄 KB锛?

### 澶у皬闄愬埗

| 椤?| 闄愬埗 |
|---|---|
| 鍗曟枃浠跺彂鍑哄幓 | 20 MB |
| 鍖呭唴鍗曟枃浠?| 32 MB |
| 鍖呭唴鎬昏 | 鏃犵‖闄愬埗锛屼絾鍑犲崄 MB 閮ㄧ讲寰堟參 |

**澶х礌鏉?*锛氬浘鐗囧帇 JPEG 璐ㄩ噺 80锛涢煶棰?mp3 128kbps锛涜棰戝埆鎵撳寘锛岀敤 URL銆?

## 6.11 鐢?Python 鍐欐彃浠?

**Python SDK 鍜?Node SDK 鎺ュ彛瀵归綈**锛坄sdk/python/qixin.py`锛?8 涓柟娉曪級锛?
`qixinpack pack` 浼氳嚜鍔ㄦ妸涓や釜 SDK 娉ㄥ叆鍖呴噷鐨?`_sdk/`锛堟簮鐮佷笉鐢ㄥ甫锛?
閲嶆墦涓€娆℃棫鍖呭嵆鍙幏寰楁柊 SDK锛夛紱妗嗘灦杩愯鏃跺彧鍦?`_sdk` 缂哄け鏃舵墠澶嶅埗鑷繁鐨勫壇鏈€?
婧愮爜閲屽甫浜?`_sdk/` 鐨勮瘽浠ュ寘閲岀殑涓哄噯銆?

| 鑳藉姏 | Python | Node |
|---|---|---|
| 鍙戦€?| `host.reply(chat, segs)` | 鍚屽悕 |
| 浜や簰绛夊緟 | `host.ask(chat, text, timeout_sec=60)` | `host.ask(chat, text, opts)` |
| 鍚庡彴浠诲姟 | `host.background(session, name, fn)` | 鍚屽悕 |
| 鑳藉姏璋冪敤 | `host.capability(name, args)` | 鍚屽悕 |
| 绉佹湁瀛樺偍 | `host.storage_get/set/delete/list` | `host.storage.get/set/delete/list` |
| 鍏变韩鏁版嵁 | `host.shared_get/set/list` | `host.sharedGet/Set/List` |
| 宸ュ叿 | `host.list_tools(session)` | `host.listTools(session)` |
| 鏉冮檺 | `host.check_permission(plugin, session)` | `host.checkPermission(...)` |
| OneBot 鍘熷璋冪敤 | `host.call_onebot(action, params)` | `host.callOnebot(...)` |
| 鏃ュ織 | `host.log(msg, level)` | `host.log(level, msg)` |

**鏈€鍚庝竴琛屽弬鏁伴『搴忎笉鍚?*锛歅ython 蹇呭～鍙傛暟鍦ㄥ墠锛孨ode 鏄?`(level, message)`銆?

### 鏈€灏忎緥瀛?

```python
from qixin import serve, host, chat_of

def initialize(params):
    return {"api_version": "1.0"}

def handle_message(params):
    s = params["session"]
    text = (s.get("text") or "").strip()
    if not text.startswith("hi"):
        return {"handled": False}
    host.reply(chat_of(s), "浣犲ソ")
    return {"handled": True}

serve(initialize=initialize, handle_message=handle_message)
```

### 涓夋浜や簰锛堝拰 Node 涓€鏍风殑鍐欐硶锛?

```python
def handle_message(params):
    s = params["session"]
    if s.get("text", "").strip() != "bind":
        return {"handled": False}

    chat = chat_of(s)
    chat["user_id"] = s["user_id"]
    name = host.ask(chat, "璇疯緭鍏ュ悕瀛楋紙30 绉掑唴锛夛細", timeout_sec=30)
    if not name:
        host.reply(chat, "瓒呮椂")
        return {"handled": True}
    host.reply(chat, "缁戝畾鎴愬姛锛? + name)
    return {"handled": True}
```

### 骞跺彂娉ㄦ剰

**璇诲惊鐜湪鐙珛绾跨▼**锛屾墍浠ワ細

- `host.ask` 闃诲**褰撳墠澶勭悊绾跨▼**锛屼笉褰卞搷鍏朵粬缇わ紙妗嗘灦閭ｈ竟鏈変細璇濇睜锛?
- `host.background` 璧?*鐙珛绾跨▼**锛屼笉闃诲 `handle_message`
- **涓や釜绾跨▼鍚屾椂璋冨涓绘槸瀹夊叏鐨?*锛圫DK 鍐呴儴鏈夐攣锛?

**浣?GIL 鎰忓懗鐫€鐪熸骞惰鍙湪 I/O 涓?*鈥斺€擟PU 瀵嗛泦浠诲姟鐢?`multiprocessing` 鎴栧閮ㄨ繘绋嬨€?

**鏃х増鐨勫潙锛堝凡淇級**锛氫互鍓?`call()` 鐩存帴璇?stdin锛?
濡傛灉瀹夸富鍚屾椂鍙戞潵 `plugin.ping`锛岄偅琛屼細琚悶鎺夈€傜幇鍦ㄨ绾跨▼缁熶竴鏀躲€佹寜 id 鎶曢€掋€?

### 涓€鑷存€ф鏌?

```bash
python tools/sdk-conformance.py
```

鐢ㄥ悓涓€浠界敤渚嬮獙璇佷袱杈?SDK 鐨?RPC 甯у拰瑙ｆ瀽缁撴灉涓€鑷淬€侰I 浼氳嚜鍔ㄨ窇銆?


## 6.12 瀛樺偍锛歋QLite 鏄粯璁わ紝鎻掍欢涓嶈兘鏇挎崲瀹?

### 涓轰粈涔堥粯璁?SQLite

妗嗘灦鐨勬寔涔呭寲鎺ュ彛鏄?*鍚屾**鐨勶紙`Get` / `Set` / `List` 绔嬪嵆杩斿洖锛夈€?

JSON 鍚庣鐨勫啓璺緞鏄€屽簭鍒楀寲鍏ㄩ儴 + 鍏ㄩ噺鍐欑洏銆嶏細

```
姣忔鏀逛竴涓?key 鈫?閲嶅啓鏁翠釜鏂囦欢
10 涓兢    ~10 KB
100 涓兢   ~100 KB
1000 涓兢  ~1 MB   鈫?姣忕 10 鏉℃秷鎭氨鏄?10MB 纾佺洏鍐欏叆
```

SQLite 鏄€岀储寮曞畾浣?+ 鍙敼杩欎竴琛屻€嶏細

```sql
UPDATE kv SET value=? WHERE bucket=? AND key=?
```

鎵€浠?*榛樿 `driver = "sqlite"`**銆侸SON 鐣欏湪閭ｉ噷鍙槸缁欐湰鍦拌皟璇曠敤锛堟柟渚跨洿鎺ョ湅鏂囦欢锛夈€?

### 涓轰粈涔堜笉璁╂彃浠舵浛鎹㈡牳蹇冨瓨鍌?

**纭害鏉燂細妗嗘灦鐨勫瓨鍌ㄨ皟鐢ㄦ槸鍚屾鐨勶紝鎻掍欢璋冪敤鏄?RPC锛堝紓姝ワ級**銆?

濡傛灉妗嗘灦姣忔 `shared.get('x')` 閮借璧颁竴娆¤法杩涚▼ RPC锛?

| 鎿嶄綔 | 鏈湴 SQLite | 璧版彃浠?RPC |
|---|---|---|
| 璇讳竴涓?key | ~10碌s | ~1-3ms锛?00-300 鍊嶏級 |
| 涓€娆℃秷鎭垎鍙戦噷鐨勫娆¤鍐?| 寰绾х疮璁?| 姣绾х疮璁★紝娑堟伅涓€澶氬氨鍫?|

**娑堟伅鍒嗗彂閾捐矾涓婁笉鍏佽杩欑寤惰繜**銆?

鎵€浠ワ細

- 鉂?`driver = "plugin"` 杩欑璁捐**涓嶅仛**
- 鉁?妗嗘灦鑷繁鐨勫瓨鍌ㄥ彧鍦ㄥ唴缃殑 JSON / SQLite 涔嬮棿閫?
- 鉁?鎻掍欢涔嬮棿鍏变韩**涓氬姟鏁版嵁**鐢ㄨ兘鍔涳紙`db.sqlite` 灏辨槸骞茶繖涓殑锛?

### 閭ｆ彃浠舵兂鐢ㄨ嚜宸辩殑鏁版嵁搴撴€庝箞鍔?

**涓ょ鍦烘櫙锛屽垎寮€澶勭悊**锛?

**鈶?鎻掍欢瑕佸瓨鑷繁鐨勪笟鍔℃暟鎹?*锛堣鍗曘€佽闃呭垪琛ㄣ€佹娊绛捐褰曪級

鐢?`host.storage`锛?

```js
await host.storage.set('orders', [...])
```

**瀹冪殑瀛樺偍浣嶇疆**锛歚data/plugins/<id>/data/storage.json`锛堟瘡鎻掍欢涓€涓?JSON 鏂囦欢锛夈€?

**涓轰粈涔堜笉鏄?SQLite**锛氳繖鏄?*鎻掍欢绉佹湁鐨勫皬鏁版嵁**鈥斺€斿嚑 KB銆佸彧鍦ㄧ敤鎴锋敼璁剧疆鎴栨洿鏂颁笟鍔℃暟鎹椂鍐欍€?
鏀?JSON 鍙嶈€屾柟渚夸綘鐩存帴鎵撳紑鐪嬨€佹柟渚垮浠姐€傛鏋跺唴閮ㄧ殑楂橀鏁版嵁鍜屽叡浜暟鎹墠璧?SQLite
锛坄data/qixin.db`锛夈€?

**鈶?鎻掍欢瑕佺粰鍒汉鎻愪緵鏁版嵁搴撹兘鍔?*锛堝涓彃浠跺叡浜竴寮犺〃锛?

**`db.sqlite` 鐜板湪鏄鏋跺唴缃兘鍔?*锛屼笉鐢ㄨ鎻掍欢銆?

**瀹冩槸鐙珛鐨勬暟鎹簱**锛坄data/plugins.db`锛夛紝鍜屾鏋跺唴閮ㄧ殑 KV锛坄data/qixin.db`锛?*鐗╃悊鍒嗗紑**鈥斺€?
鎻掍欢鎵ц浠绘剰 SQL 涔熻涓嶅埌 `kv` 琛ㄣ€傝繖鏄埢鎰忕殑锛?

```js
// 鎻掍欢鑳界湅鍒扮殑绌洪棿锛堣嚜宸卞缓琛級
await host.capability('db.sqlite', { op: 'exec', sql: 'CREATE TABLE orders (...)' })

// 妗嗘灦鐨?KV 琛ㄤ笉鍦ㄨ繖閲岋紝SELECT * FROM kv 浼氭姤 "no such table"
```


```js
// 鐩存帴璋冿紝妗嗘灦鑷繁灏卞甫 SQLite
const r = await host.capability('db.sqlite', {
  op: 'all',                                    // exec | all | get
  sql: 'SELECT * FROM users WHERE id = ?',
  params: [123],
})
// r.data.rows / r.data.count锛坅ll锛?
// r.data.affected / r.data.last_id锛坋xec锛?
// r.data.row锛坓et锛屾煡涓嶅埌鏄?null锛?
```

**涓夌 op**锛?

| op | 鐢ㄩ€?| 杩斿洖 |
|---|---|---|
| `exec` | INSERT / UPDATE / DELETE / DDL | `{affected, last_id}` |
| `all` | 鏌ュ琛岋紙榛樿锛?| `{rows: [...], count}` |
| `get` | **鏌ヤ竴琛?*锛堟寜涓婚敭/鍞竴閿級 | `{row: {...}}` 鎴?`{row: null}` |

**`get` 鏌ヤ笉鍒颁笉鎶ラ敊**鈥斺€旇繑鍥?`{row: null}`銆傝繖鏍?璇婚厤缃€佹病鏈夊氨鐢ㄩ粯璁ゅ€?
涓嶇敤濂?try/catch锛?

```js
const r = await host.capability('db.sqlite', {
  op: 'get',
  sql: 'SELECT content FROM persona WHERE name = ?',
  params: ['绉佽亰'],
})
const content = r.data.row?.content || '榛樿浜鸿'
```

**杩斿洖鏍煎紡**锛?

```json
{"rows": [{"id": 1, "name": "娴嬭瘯"}], "count": 1}
```

**杩欐潯璺病鏈?RPC 寰€杩?*鈥斺€旀鏋惰嚜宸辨墽琛?SQL锛屽拰鎻掍欢鍦ㄥ悓涓€鍙版満鍣ㄤ笂銆?

**鎯虫崲鎴?MySQL/PostgreSQL**锛熼偅鎵嶉渶瑕佽嚜宸卞啓鏈嶅姟鎻掍欢鎻愪緵鑳藉姏銆?

### 杩佺Щ

浠?`json` 鍒囧埌 `sqlite` 鏃讹紝棣栨鍚姩鑷姩杩侊細

```
1. 璇?data/store.json锛堟垨 data/shared.json锛?
2. 鐩爣 bucket 涓虹┖鎵嶅啓
3. 鍐欏畬鏍囪锛屼笅娆′笉閲嶅杩?
```

**涓嶄細瑕嗙洊鏂版暟鎹?*鈥斺€斿鏋滀綘宸茬粡鐢?SQLite 璺戜簡涓€娈垫椂闂村啀鍒囧洖 JSON 鍙堝垏鍥炴潵锛屾棫鏁版嵁涓嶄細鎶婃柊鐨勫啿鎺夈€?

### 澶囦唤

```powershell
# SQLite锛氱洿鎺ユ嫹涓変釜鏂囦欢锛圵AL 妯″紡锛?
Copy-Item data\qixin.db* backup\
```

**娉ㄦ剰 `-wal` 鍜?`-shm` 涓€璧锋嫹**锛屽惁鍒欏彲鑳戒涪鏈€杩戠殑浜嬪姟銆?

## 6.13 鍦ㄨ櫄鎷熺兢閲岃皟鎻掍欢

鎺у埗鍙?`/chat` 椤甸潰宸﹁竟鏈変釜 **馃И 铏氭嫙缇?*銆傜偣杩涘幓锛屼綘灏辨槸涓櫘閫氱兢鍛橈細

```
浣狅紙铏氭嫙缇ゅ憳锛?
  /echo 浣犲ソ

鏈哄櫒浜?
  浣犲ソ
  锛堜綘宸?echo 1 娆★級

  鍒嗗彂鑰楁椂 22ms 路 鍥炲０
```

**瀹冭蛋鐨勬槸瀹屾暣鍒嗗彂閾捐矾**锛氬墠缂€鍓ョ 鈫?鏉冮檺鍒ゅ畾 鈫?鎻掍欢鍒嗗彂 鈫?鑳藉姏璋冪敤 鈫?鍥炲銆?

**鍜岀湡瀹炴秷鎭殑鍖哄埆鍙湁涓や釜**锛?

| | 鐪熷疄娑堟伅 | 铏氭嫙缇?|
|---|---|---|
| 鏉ユ簮 | OneBot 鎺ㄩ€?| 鎺у埗鍙版敞鍏?|
| 鍥炲鍘诲悜 | 鐪熷疄 QQ 缇?| 鍙樉绀哄湪缃戦〉涓?|

**涓夊眰淇濇姢纭繚涓嶅彂閿欏湴鏂?*锛?

1. 鍏ㄥ眬闈欓煶锛坄Queue.Mute`锛夆€斺€旀祴璇曟湡闂存墍鏈夊彂閫佷涪寮?
2. 鎹曡幏锛坄Queue.BeginCapture`锛夆€斺€旀妸鎯冲彂鐨勬秷鎭敹涓嬫潵娓叉煋
3. 鍋囪处鍙凤紙`__inject_test__`锛夆€斺€旀壘涓嶅埌鐪熷疄杩炴帴

**鍓綔鐢ㄦ槸鐪熷疄鐨?*锛氭彃浠跺啓鐨勬枃浠躲€佽皟鐨勫閮?API 閮戒細鐪熺殑鎵ц銆?
鍙湁"鍙戞秷鎭埌 QQ"杩欎竴姝ヨ鎷︿綇銆?

**韬唤鍙互鍒囨崲**锛氳緭鍏ユ涓婃柟鏈変笅鎷夐€夋嫨鈥斺€?

| 韬唤 | `user_id` | `role` | 鐢ㄦ潵娴?|
|---|---|---|---|
| 涓讳汉 | config 鐨?`[owner].users[0]` | `owner` | 鍛戒护鑳界敤 |
| 缇ょ鐞?| 20001 | `admin` | `require_role = "admin"` |
| 绾矾浜?| 30001 | `member` | 鐧藉悕鍗曟嫆缁濄€侀潤榛樻嫆缁?|

**涓讳汉 QQ 鍦ㄥ摢閰?*锛氭帶鍒跺彴銆屾潈闄愩€嶉〉椤堕儴鐨勩€屼富浜?QQ銆嶈〃鍗曪紝
鏀瑰畬绔嬪嵆鐢熸晥锛堥噸寤烘潈闄愬垽瀹氬櫒锛屼笉鐢ㄩ噸鍚級銆?

**鎬庝箞鐢?*锛?

1. 鏀规彃浠朵唬鐮侊紙`dist/<id>/app/index.js`锛?
2. `qixinpack pack` + 涓㈣繘 `plugins/`锛堟垨鑰呯敤鎻掍欢椤电殑"閲嶈浇"锛?
3. `/chat` 閲岀偣铏氭嫙缇わ紝閫変釜韬唤锛屽彂涓€鍙ヨ瘽
4. 鐪嬪洖澶嶅拰鑰楁椂锛屼笉婊℃剰灏卞洖鍘绘敼

**涓嶇敤杩?QQ銆佷笉鐢ㄥ埛缇ゃ€佷笉鐢ㄧ炕鏃ュ織**銆?

## 6.14 闈炴枃鏈秷鎭殑鏄剧ず

鎺у埗鍙拌亰澶╅潰鏉垮**娌℃湁鏂囧瓧鐨勬秷鎭?*浼氱敤鏂规嫭鍙锋爣绫诲瀷锛?

| 娑堟伅娈?| 鏄剧ず |
|---|---|
| `forward` | `[鑱婂ぉ璁板綍]` |
| `image` | `[鍥剧墖]` |
| `record` | `[璇煶]` |
| `video` | `[瑙嗛]` |
| `file` | `[鏂囦欢]` |
| `json` / `xml` | `[鍗＄墖娑堟伅]` |
| `reply` | `[鍥炲]` |
| `poke` | `[鎴充竴鎴砞` |
| `face` | `[琛ㄦ儏]` |
| `at` | `@QQ鍙穈 |
| 鍏跺畠 | `[娈电被鍨媇` |

**涓轰粈涔堣杩欐牱**锛歚session.raw_text` 鍙惈 `text` 娈碉紝绾浘鐗?鑱婂ぉ璁板綍鐨勬秷鎭槸绌虹殑銆?
妗嗘灦浼氬厛鐢?`segmentsText` 鍏滃簳锛屽墠绔啀鍏滀竴灞?`[娑堟伅]`锛屾墍浠ラ潰鏉夸笂涓嶄細鍑虹幇绌虹櫧琛屻€?

**鎻掍欢渚?*锛氬鏋滀綘瑕佸鐞嗚繖浜涙秷鎭紝璇?`session.segments`锛堝師濮嬫鏁扮粍锛夛紝鍒寚鏈?`session.text`銆?

### 寮曠敤/鍥炲涓婁笅鏂?

缇ら噷"鍥炲鏌愭潯娑堟伅鍐嶈璇?鏄?AI 鎻掍欢鏈€甯歌鐨勮緭鍏ュ舰鎬侊紝session 閲屾湁鐜版垚鐨勶細

```js
async handle_message({ session }) {
  if (session.reply_id) {
    // reply 鏄涓昏皟 get_msg 鎹㈠洖鐨勮寮曠敤鍐呭锛涙嬁涓嶅埌鏃跺瓧娈垫暣涓渷鐣ワ紙娑堟伅宸叉挙閿€/鍗忚绔笉鏀寔锛?
    const who = session.reply?.nickname || session.reply?.user_id || '鏌愪汉'
    console.log(`浠栧湪鍥炲 ${who} 鐨勶細${session.reply?.text || '(鎷夸笉鍒板師鏂?'}`)
  }
  // 鍙嬁鍒?ID銆佸唴瀹硅嚜宸卞洖鏌ヤ篃琛岋細
  // await host.callOnebot('get_msg', { message_id: session.reply_id })
}
```

- `session.reply_id`锛氳寮曠敤娑堟伅鐨?ID锛屽彧瑕?reply 娈靛甫浜?id 灏辫兘瑙ｆ瀽锛堝崗璁鏃犲叧锛?
- `session.reply`锛歚{user_id, nickname, text, segments}`锛屾嬁涓嶅埌鏃?*瀛楁鏁翠釜鐪佺暐**锛坲ndefined锛屼笉鏄?null锛夈€?
  `text` 鏄寮曠敤娑堟伅閲岀殑绾枃鏈嫾鎺ワ紙绾浘/琛ㄦ儏鐨勫紩鐢ㄦ病鏈?text 瀛楁锛夛紱鍥?琛ㄦ儏绛夊師濮嬫鍦?`segments` 閲?
- 瀹屾暣瀛楁璇存槑瑙?`API.md 搂4.1`

## 6.15 鍗曟娑堟伅杩借釜

铏氭嫙缇ら噷姣忔潯鍥炲涓嬮潰鏈変釜鍙互灞曞紑鐨勩€岃拷韪€嶏細

```
鍒嗗彂鑰楁椂 22ms 路 鍥炲０
鈻?杩借釜 t3-1a2b 路 澶勭悊瀹屾垚 路 22ms
    路 鏀跺埌 鈥?浠庢帶鍒跺彴娉ㄥ叆
    路 鍒嗗彂 鈥?寮€濮?
    路 鎻掍欢銆孊绔欒闃呫€嶁€?鏈棰?
    路 鎻掍欢銆屽浗 G 鍛ㄦ姤銆嶁€?鏈棰?
    路 鎻掍欢銆屽洖澹般€嶁€?璁ら
    路 瀹屾垚
    路 鍙戦€?鈥?鎹曡幏 1 鏉?
```

**琚潈闄愭嫤浣忕殑鏃跺€?*锛?

```
鈻?杩借釜 t4-3c4d 路 鏉冮檺锛堟櫤鑳藉灞咃級锛氭潈闄愪笉瓒?路 21ms
    路 鏀跺埌 鈥?浠庢帶鍒跺彴娉ㄥ叆
    路 鍒嗗彂 鈥?寮€濮?
    路 鎻掍欢銆屽洖澹般€嶁€?鏈棰?
    鉁?鏉冮檺銆屾櫤鑳藉灞呫€嶁€?鏉冮檺涓嶈冻     鈫?绾㈣壊
    路 鎻掍欢銆屽叧閿瘝鍥炲銆嶁€?鏈棰?
    路 鍙戦€?鈥?娌℃湁鍥炲
```

**涓€鐪肩湅鍑烘槸"娌″尮閰嶄笂"杩樻槸"琚潈闄愭嫤浜?**鈥斺€斾笉鐢ㄧ炕鏃ュ織銆?

**杩斿洖缁撴瀯**锛坄/api/chat/inject`锛夛細

```json
"trace": {
  "id": "t4-3c4d",
  "verdict": "鏉冮檺锛堟櫤鑳藉灞咃級锛氭潈闄愪笉瓒?,
  "total_ms": 21,
  "stages": [
    {"name": "鏉冮檺", "plugin": "home-assistant", "ok": false, "reason": "鏉冮檺涓嶈冻"}
  ]
}
```

**`verdict` 浼樺厛鎶ュ師鍥?*锛氭潈闄?鈫?鎻掍欢鎶ラ敊 鈫?鍙戦€佸け璐ワ紝浠庡墠寰€鍚庢壘绗竴涓兘瑙ｉ噴"涓轰粈涔堟病鎴?鐨勩€?

**浠ｇ爜閲屾€庝箞鐢?*锛?

```go
sess.Trace = trace.New(sess.Text)
sess.Trace.Add("鏀跺埌", "", true, "浠庢帶鍒跺彴娉ㄥ叆")
mgr.Dispatch(ctx, sess)      // 鍐呴儴鑷姩鍔?鍒嗗彂""鏉冮檺""鎻掍欢"闃舵
fmt.Println(sess.Trace.Verdict())
```

**娉ㄦ剰**锛歵race 鍙湪**鎺у埗鍙版敞鍏?*鏃剁敓鎴愩€?
鐪熷疄娑堟伅涔熻蛋 `Dispatch`锛屼絾 trace 涓嶈惤搴擄紙閬垮厤姣忔潯娑堟伅閮藉瓨涓€浠斤級銆?

## 6.16 涓ゆ浜や簰锛氱瓑鐢ㄦ埛涓嬩竴鏉℃秷鎭?

缁戝畾璐﹀彿銆佸垎姝ヨ缃€佸皬娓告垙杩欑被娴佺▼锛屼笉鐢ㄨ嚜宸卞瓨"鎴戝湪绛夎皝"锛?

```js
async handle_message({ session }) {
  const text = (session.text ?? '').trim()
  if (text !== 'bind') return { handled: false }

  const chat = chatOf(session)   // 宸插寘鍚?user_id锛屽涓绘寜"璋佸洖绛?鎶曢€?

  const name = await host.ask(chat, '璇疯緭鍏ヨ缁戝畾鐨勫悕瀛楋紙30 绉掑唴锛夛細', { timeout_sec: 30 })
  if (!name) {
    await host.reply(chat, '瓒呮椂锛屽凡鍙栨秷')
    return { handled: true }
  }
  await host.reply(chat, `缁戝畾鎴愬姛锛?{name}`)
  return { handled: true }
}
```

**娴佺▼**锛?

```
鐢ㄦ埛: /bind
鏈哄櫒浜? 璇疯緭鍏ヨ缁戝畾鐨勫悕瀛楋紙30 绉掑唴锛夛細
鐢ㄦ埛: 灏忔槑
鏈哄櫒浜? 缁戝畾鎴愬姛锛氬皬鏄?
```

**涓棿閭ｆ潯"灏忔槑"涓嶄細瑙﹀彂浠讳綍鎻掍欢**鈥斺€斿涓荤洿鎺ユ妸瀹冧氦缁欑瓑寰呬腑鐨?`ask`銆?

**鍑犱釜缁嗚妭**锛?

| 闂 | 绛旀 |
|---|---|
| 瓒呮椂鎬庝箞鍔烇紵 | 杩斿洖绌哄瓧绗︿覆锛宍if (!name)` 灏辫兘澶勭悊 |
| 鍒汉鎻掕瘽浼氭€庢牱锛?| 鍙 `user_id` 鍖归厤鐨勯偅涓汉锛屽叾瀹冩秷鎭甯稿垎鍙?|
| 澶氳处鍙蜂細涓插悧锛?| 涓嶄覆銆傜瓑寰呴敭鏄?璐﹀彿+浼氳瘽+鐢ㄦ埛锛屽悓涓€缇ゅ彿鍦ㄤ袱涓处鍙蜂笅鏄袱涓嫭绔嬬瓑寰?|
| 绛夌殑鏃跺€欒兘鏀跺埌鍒殑鍛戒护鍚楋紵 | 閭ｄ釜浜哄彂鍒殑涔熺畻"鍥炵瓟"锛堢畝鍗曠矖鏆达紝浣嗗彲棰勬湡锛?|
| 鑳界瓑鍑犺疆锛?| 鎯崇瓑鍑犺疆灏辫皟鍑犳 `host.ask` |
| 瓒呮椂涓婇檺锛?| 鍒秴杩?5 鍒嗛挓鈥斺€斿畠浼氶樆濉炶繖涓彃浠剁殑 `handle_message` |
| 浼氭嫋绱埆鐨勭兢鍚楋紵 | **鐪?`concurrency`**锛岃涓?|

### `host.ask` 鏈熼棿浼氬崰浣忎粈涔?

| `concurrency` | 绛夊洖绛旀椂锛屽埆鐨勭兢鑳界敤杩欎釜鎻掍欢鍚?|
|---|---|
| 榛樿锛坄plugin`锛?| 鉂?涓嶈兘锛屾墍鏈夌兢鎺掗槦 |
| `"session"` | 鉁?鑳斤紝鍙崰浣?*閭ｄ釜缇?* |

**鍋氶暱浜や簰鐨勬彃浠讹紙缁戝畾銆佸悜瀵笺€佸皬娓告垙锛夎閰?`session`**锛?

```toml
concurrency = "session"

[[commands]]
id = "myplugin.bind"
usage = "bind"
```

瀹炴祴锛堟彃浠剁瓑 30 绉掑洖绛旓紝涓や釜缇ゅ悓鏃惰繘鏉ワ級锛?

```
plugin 妯″紡锛? 缇 杩涘叆绛夊緟锛岀兢B 骞茬瓑 30 绉?
session 妯″紡锛?缇銆佺兢B 鍚屾椂杩涘叆绛夊緟锛屽悇绛斿悇鐨?
```

**鍚屼竴涓兢閲?*杩樻槸瑕佹帓闃熲€斺€旈槻姝㈠悓涓€缇よ繛鍙戜袱鏉℃墦涔变氦浜掓祦绋嬨€?

**瓒呮椂璁惧お闀夸細涓€鐩村崰鐫€**锛歚session` 鍙崰涓€涓兢锛宍plugin` 鍗犳暣涓彃浠躲€?
鎵€浠ヨ秴杩?5 鍒嗛挓鐨勪氦浜掑缓璁媶鎴愬杞煭绛夊緟銆?

**铏氭嫙缇ら噷娴嬭瘯**锛氱涓€姝ュ拰绗簩姝ヨ**鐢ㄥ悓涓€涓韩浠?*锛坄user_id` 瑕佷竴鑷达級銆?
榛樿鐨勩€屼富浜恒€嶈韩浠芥槸 config 閲岀殑 owner锛屼袱姝ラ兘鏄悓涓€涓?QQ锛岃兘瀵逛笂銆?

**鎺у埗鍙版樉绀?*锛氱浜屾鐨?trace 浼氭樉绀?

```
路 浜や簰 鈥?琚?host.ask 娑堣垂
```

**娉ㄦ剰**锛氳櫄鎷熺兢閲岀浜屾鐨?缁戝畾鎴愬姛"鍙兘鏄剧ず涓嶅嚭鏉モ€斺€?
鍥犱负 `ask` 璺ㄤ簡涓ゆ璇锋眰锛岀浜屾鐨勫洖澶嶅湪绗竴娆＄殑鎹曡幏绐楀彛涔嬪銆?

**鐪熷疄娑堟伅璺緞鐜板湪鏄甯哥殑**锛氭鏋跺湪娑堟伅鍏ュ彛灏辨煡 ask锛?
鍥炵瓟涓嶄細鎺掑湪绛夊緟涓殑閭ｆ潯娑堟伅鍚庨潰锛堣 `ARCHITECTURE.md` 搂3.5锛夈€?

## 6.17 闀夸换鍔★細鍒牭浣忔秷鎭鐞?

`handle_message` 鏈?30 绉掕秴鏃躲€?*鍋氶暱娲荤殑姝ｇ‘濮垮娍**锛?

```js
async handle_message({ session }) {
  if (session.text.trim() !== 'report') return { handled: false }

  host.background(session, '鐢熸垚鏃ユ姤', async () => {
    const data = await slowFetch()             // 60 绉掍篃鏃犳墍璋?
    await host.reply(chatOf(session), data)
  })

  await host.reply(chatOf(session), '鍦ㄧ敓鎴愪簡锛岀◢绛?)
  return { handled: true }                      // 绔嬪埢杩斿洖锛屼笉鍗犱細璇?
}
```

**鐢ㄦ埛鐪嬪埌**锛?

```
鐢ㄦ埛: /report
鏈哄櫒浜? 鍦ㄧ敓鎴愪簡锛岀◢绛?     鈫?绔嬪埢鍥?
锛?0 绉掑悗锛?
鏈哄櫒浜? [鏃ユ姤鍐呭]          鈫?鍚庡彴浠诲姟鍙戠殑
```

**瀵规瘮**锛?

| 鍐欐硶 | 0-30 绉?| 30 绉掑悗 |
|---|---|---|
| 鐩存帴鍦?`handle_message` 閲?await | 浼氳瘽琚崰浣?| **瓒呮椂澶辫触** |
| `host.background` | 绔嬪埢杩斿洖 | 浠诲姟缁х画璺?|

**涓変釜娉ㄦ剰鐐?*锛?

1. **瀹冧笉娲昏繃閲嶅惎**鈥斺€旀彃浠惰繘绋嬫浜嗕换鍔″氨娌′簡锛涜缁窇灏辨妸杩涘害/涓婃鏃堕棿瀛?`host.storage`锛屽惎鍔ㄦ椂琛ヤ竴娆°€?
2. **鎺у埗鍙板彲瑙?*鈥斺€斻€屽伐鍏枫€嶉〉鏈夊悗鍙颁换鍔¤〃锛岃兘鐪嬪埌鍝簺杩樺湪璺戙€?
3. **澶辫触鍙鏃ュ織**鈥斺€斿悗鍙颁换鍔＄殑寮傚父涓嶄細鍙戝埌缇ら噷锛堥伩鍏嶅埛灞忥級锛?
   鎻掍欢鑷繁鍐冲畾瑕佷笉瑕侀€氱煡鐢ㄦ埛銆?

**浠€涔堟椂鍊欒鐢ㄥ畾鏃朵换鍔¤€屼笉鏄悗鍙颁换鍔?*锛?

| 闇€姹?| 鐢ㄤ粈涔?|
|---|---|
| 鐢ㄦ埛瑙﹀彂銆佽窇涓€娆?| `host.background` |
| 姣忓ぉ 9 鐐硅窇 | 鎻掍欢鍐?`setTimeout` 绠楀埌 9 鐐?|
| 姣?20 绉掕疆璇?| 鎻掍欢鍐?`setInterval` |
| 鐢ㄦ埛瑙﹀彂浣嗗彲鑳借璺?5 鍒嗛挓 | `host.background` |
| 闇€瑕侀噸鍚悗缁х画 | 杩涘害瀛?`host.storage`锛屽惎鍔ㄦ椂缁窇 |

## 6.18 瀹氭椂浠诲姟锛堝彂琛岀増锛?

鍙戣鐗堟病鏈夋鏋惰皟搴︼紝鎻掍欢甯搁┗锛岃嚜宸辫捣璁℃椂鍣ㄣ€?

### 鍥哄畾闂撮殧

```js
serve({
  async initialize() {
    setInterval(() => checkSubscriptions().catch((e) => host.log('warn', e.message)), 20 * 1000)
    return { api_version: '1.0' }
  },
})
```

### 姣忓ぉ鍥哄畾鏃堕棿

```js
function scheduleDaily(hour, minute, fn) {
  const now = new Date()
  const next = new Date(now)
  next.setHours(hour, minute, 0, 0)
  if (next <= now) next.setDate(next.getDate() + 1)
  setTimeout(async () => {
    try { await fn() } catch (e) { host.log('warn', e.message) }
    scheduleDaily(hour, minute, fn)
  }, next - now)
}
```

### 娉ㄦ剰

1. 璁℃椂鍣ㄦ斁鍦?`initialize`锛岃兘鎷垮埌璁剧疆
2. 瀹氭椂鍣ㄥ洖璋冨繀椤?`catch`锛屽惁鍒欎竴娆″紓甯稿彲鑳戒腑鏂?
3. 閲嶅惎浼氶噸鏂拌鏃讹紱闇€瑕佷笉閲嶇疆灏辨妸涓婃鎵ц鏃堕棿/杩涘害瀛?`host.storage`
4. 瀹氭椂浠诲姟鍑洪敊鍙湪鏃ュ織閲岋紝鏄惁閫氱煡鐢ㄦ埛鐢辨彃浠跺喅瀹?

## 6.19 缁撴瀯鍖栧懡浠わ細璁╁涓诲府浣犺В鏋愬弬鏁?

浠ュ墠鎻掍欢寰楄嚜宸卞共杩欎簺锛?

```js
async handle_message({ session }) {
  const text = session.text
  if (!text.startsWith('weather ')) return { handled: false }
  const city = text.slice(8).trim()
  if (!city) {
    await host.reply(chatOf(session), '鐢ㄦ硶锛?weather <鍩庡競>')
    return { handled: true }
  }
  // 缁堜簬鎷垮埌 city 浜?
}
```

**鐜板湪鍙互鍦?manifest 閲屽０鏄庯紝瀹夸富瑙ｆ瀽濂藉缁欎綘**锛?

```toml
[[commands]]
id = "weather.current"
usage = "weather <city>"
description = "鏌ュぉ姘?
args = { city = { type = "string", required = true, help = "鍩庡競鍚? } }
```

鎻掍欢鏀跺埌鐨?`session`锛?

```json
{
  "text": "weather 涓婃捣",
  "command": {
    "id": "weather.current",
    "name": "weather",
    "args": { "city": "涓婃捣" },
    "missing": []
  }
}
```

```js
async handle_message({ session }) {
  if (!session.command) return { handled: false }   // 涓嶆槸鎴戠殑鍛戒护
  const { city } = session.command.args
  if (session.command.missing.length > 0) {
    // 缂哄繀濉弬鏁帮細鎻愮ず鐢ㄦ硶锛屽埆鎷?undefined 寰€涓嬭蛋
  }
}
```

### 鍙傛暟绫诲瀷

| `type` | 琛屼负 |
|---|---|
| `string` | 鍙栦竴涓瘝锛堥粯璁わ級 |
| `int` | 鍙栦竴涓瘝锛屾彃浠惰嚜宸?`parseInt`锛堝涓讳笉鏍￠獙锛岄伩鍏嶆柟瑷€宸紓锛?|
| `rest` | **鍚冩帀鍓╀綑鍏ㄩ儴**锛堝彲浠ュ甫绌烘牸锛夛紝閫傚悎"鍐呭""鐞嗙敱"杩欑被 |

**`rest` 鐨勪緥瀛?*锛?

```toml
[[commands]]
id = "echo.say"
usage = "echo <content>"
args = { content = { type = "rest", required = true } }
```

鍙?`/echo 浣犲ソ 涓栫晫` 鈫?`args.content = "浣犲ソ 涓栫晫"`銆?

### 蹇呭～鍜岀己澶?

```toml
args = { city = { type = "string", required = true } }
```

鍙?`/weather`锛堟病缁欏煄甯傦級鈫?

```json
"command": { "id": "weather.current", "args": {}, "missing": ["city"] }
```

**鎻掍欢鑷繁鍐冲畾鎬庝箞鍥?*锛堝洖鐢ㄦ硶銆佹垨鑰呯敤榛樿鍩庡競閮借锛夛細

```js
if (session.command.missing.length) {
  await host.reply(chatOf(session), '鐢ㄦ硶锛?weather <鍩庡競>')
  return { handled: true }
}
```

### 涓夋潯绾︽潫

**鈶?鍙傛暟鍚嶅繀椤绘槸鑻辨枃**

TOML 鐨勫唴鑱旇〃閿笉鏀寔涓枃锛?

```toml
args = { 鍩庡競 = {...} }   # 鉂?瑙ｆ瀽澶辫触
args = { city = {...} }   # 鉁?
```

涓枃鏀?`help` 閲岋細

```toml
args = { city = { type = "string", help = "鍩庡競鍚嶏紝濡?涓婃捣" } }
```

**鈶?鍗犱綅绗﹁鍜?args 鐨勯敭瀵逛笂**

```toml
usage = "weather <city>"          # 鍗犱綅绗?city
args = { city = {...} }            # 閿篃鏄?city 鉁?
```

瀵逛笉涓婃椂鎸?`type = "string"` 澶勭悊锛堜笉浼氬穿锛屼絾绫诲瀷澹版槑澶辨晥锛夈€?

**鍒悕涔熻兘瑙﹀彂缁撴瀯鍖栬В鏋?*锛?

```toml
[[commands]]
id = "weather.current"
usage = "weather <city>"
aliases = ["w", "澶╂皵"]
args = { city = { type = "string", required = true } }
```

`/w 涓婃捣` 鍜?`/澶╂皵 涓婃捣` 閮戒細寰楀埌 `command.id = "weather.current"`锛?
`command.name` 鏄?*瀹為檯鍖归厤鍒扮殑璇?*锛坄w` 鎴?`澶╂皵`锛夈€?

**鈶?鍙互涓嶅０鏄?*

**瀹屽叏鍚戝悗鍏煎**锛歮anifest 閲屾病鏈?`args`锛宍session.command` 灏卞彧鏈?`id`/`name`锛?
`args` 鏄┖鐨勨€斺€旀彃浠剁収鏃ц嚜宸辫В鏋?`session.text`銆?

**杩佺Щ鏄笎杩涚殑**锛氳€佹彃浠朵竴琛屼笉鐢ㄦ敼銆?

### 瀹夸富鎬庝箞鍖归厤

1. 鍙?`usage` 鐨勭涓€涓瘝褰撳懡浠ゅ悕锛坄weather <city>` 鈫?`weather`锛?
2. 鍜屾秷鎭枃鏈殑绗竴涓瘝姣旓紙**澶у皬鍐欎笉鏁忔劅**锛?
3. 鍖归厤涓婂氨鎸?`<鍗犱綅绗?` 鐨勯『搴忎粠鍚庨潰鍙栬瘝

**鍙敮鎸佷綅缃弬鏁?*锛屼笉鏀寔 `--flag`銆傞渶瑕佸鏉傚弬鏁板氨鑷繁瑙ｆ瀽銆?

---

## 6.19a 瓒呮椂鍙厤缃細閲嶄緷璧栫殑鏈嶅姟鎻掍欢

榛樿瓒呮椂锛?

| 闃舵 | 榛樿 | 鍙厤 |
|---|---|---|
| 鍚姩鎻℃墜锛坄initialize`锛?| 10 绉?| `[timeouts] init` |
| 鑳藉姏璋冪敤锛坄call_tool`锛?| 15 绉?| `[timeouts] capability` |
| 鍗曟潯娑堟伅锛坄handle_message`锛?| 30 绉?| `[timeouts] message` |
| **鍗曟瀹夸富璋冪敤鍏滃簳** | **30 鍒嗛挓** | `[timeouts] call` |

**`init` 鍙鍚姩鎻℃墜**锛屼笉浼氭埅鏂?`host.ask`锛堝畠鏈夎嚜宸辩殑 `timeout_sec`锛夋垨鎱㈣兘鍔涜皟鐢ㄣ€?
`call` 鍙槸闃叉鏌愪釜鏂规硶鎸傛鐨勫厹搴曪紝涓嶆槸涓氬姟瓒呮椂銆?

**閲嶄緷璧栫殑鏈嶅姟鎻掍欢**锛堝姞杞芥ā鍨嬨€佽繛鎱㈤€熷悗绔級鍙互鏀惧锛?

```toml
[timeouts]
init = "60s"          # 鍔犺浇妯″瀷瑕?40 绉?
capability = "60s"    # 鎺ㄧ悊鍙兘瑕?50 绉?
message = "120s"
```

**鍒皟澶ぇ**锛?

- `init` 澶暱 鈫?鍚姩鏃剁湅鐫€鍍忓崱姝?
- `capability` 澶暱 鈫?璋冪敤鏂癸紙鍙︿竴涓彃浠讹級涓€鐩寸瓑锛屽彲鑳借繛甯﹁秴鏃?
- `message` 澶暱 鈫?杩欎釜浼氳瘽琚崰浣忕殑鏃堕棿鍙橀暱

**鏇村ソ鐨勫仛娉曟槸鍒鍒濆鍖栧彉閲?*锛?

```js
// 鉂?鍚姩鏃跺姞杞藉叏閮ㄦā鍨?
async initialize() {
  await loadAllModels()     // 40 绉掞紝瀹规槗瓒呮椂
}

// 鉁?鎸夐渶鍔犺浇
async initialize() {
  return { api_version: '1.0' }    // 绉掑洖
}
async call_tool({ name, args }) {
  if (!cache.model) cache.model = await loadModel()   // 绗竴娆¤皟鐢ㄦ墠鍔犺浇
}
```

**绗竴娆¤皟鐢ㄤ細鎱?*锛屼絾鍙互鐢?`host.background` 棰勭儹锛?

```js
async initialize() {
  host.background(null, '棰勭儹妯″瀷', async () => {
    cache.model = await loadModel()
    host.log('info', '妯″瀷棰勭儹瀹屾垚')
  })
  return { api_version: '1.0' }
}
```

## 6.19b 鍔犺浇椤哄簭锛歚load_order`

**闂**锛氭湇鍔?B 鐨?`initialize` 瑕佽皟鏈嶅姟 A锛屼絾鎸?id 瀛楁瘝搴?B 鍙兘鍏堣捣鏉ャ€?

**瑙ｆ硶**锛氱粰 A 璁句竴涓洿灏忕殑 `load_order`銆?

```toml
# ai-llm/manifest.toml
id = "ai-llm"
kind = "service"
load_order = 10      # 鏁板瓧灏忕殑鍏堝姞杞?
provides = ["llm.chat@1"]
```

```toml
# ai-life/manifest.toml
id = "ai-life"
kind = "service"
load_order = 20      # 姣?ai-llm 鏅?
provides = ["life.now@1"]
```

**瑙勫垯**锛?

| 鎯呭喌 | 椤哄簭 |
|---|---|
| 閮芥湁 `load_order` | 灏忕殑鍏?|
| 閮芥病鍐?| 榛樿 `0`锛屾寜 id 瀛楁瘝搴?|
| 鎯虫瘮榛樿鏇存棭 | **鐢ㄨ礋鏁?* |
| 鍊肩浉鍚?| 鎸?id 瀛楁瘝搴?|

**鈿狅笍 鍧?*锛氶粯璁ゆ槸 `0`銆傛兂璁╂煇涓湇鍔?*姣旀櫘閫氭彃浠舵洿鏃?*璧锋潵锛屽緱璁?*璐熸暟**锛?

```toml
load_order = -20     # 鉁?姣旈粯璁ょ殑 0 鏃?
load_order = 10      # 鉂?姣旈粯璁ょ殑 0 鏅氾紝鍙嶈€屾洿鍚?
```

**妗嗘灦閲岀殑绾﹀畾**锛堢湅鐜版湁鎻掍欢灏辩煡閬擄級锛?

| 鍊?| 鍚箟 |
|---|---|
| `-20` | 鏈€鍩虹锛坈anvas锛氬瓧浣?+ 娓叉煋锛?|
| `-10` | 渚濊禆鍓嶈€呯殑锛坙lm锛?|
| `0` | 榛樿锛堟櫘閫氭彃浠讹級 |
| `>0` | 鏄庣‘鎯虫櫄璧风殑 |

**涓よ疆鍔犺浇浠嶇劧浼樺厛**锛歴ervice 鍜?琚?requires 鐐瑰悕鐨勬彃浠?杩樻槸绗竴鎵癸紝
鏅€氭彃浠剁浜屾壒銆俙load_order` **鍙湪鍚屼竴鎵瑰唴璧蜂綔鐢?*銆?

**浠€涔堟椂鍊欑湡鐨勯渶瑕?*锛?

```js
// B 鐨?initialize 閲屽氨瑕佽皟 A
async initialize() {
  const r = await host.capability('a.thing', {})   // 杩欐椂 A 蹇呴』宸茬粡璧锋潵浜?
}
```

濡傛灉 B 鏄?*杩愯鏃舵墠璋?*锛堝ぇ澶氭暟鎯呭喌锛夛細

```js
async handle_message() {
  const r = await host.capability('a.thing', {})   // 杩欐椂鏃╁氨閮借捣鏉ヤ簡
}
```

**灏变笉闇€瑕佽**銆?

**鍜?`[[commands]].priority` 鐨勫尯鍒?*锛?

| 閰嶇疆 | 浣滅敤 |
|---|---|
| `load_order` | **鍚姩椤哄簭**锛堣皝鍏?initialize锛?|
| `priority` | **鍒嗗彂椤哄簭**锛堟秷鎭厛缁欒皝锛?|

## 6.19c 鏈嶅姟骞跺彂闄愭祦

**闂**锛氬涓彃浠跺悓鏃惰皟鍚屼竴涓湇鍔℃椂锛岃姹傚叏鎵撹繃鍘汇€?
Python SDK 鏄?*鍚屾閫愭潯澶勭悊**鐨勶紝鎱㈣姹備細鎶婂悗闈㈢殑鍏ㄦ帓浣忥紝璋冪敤鏂?15 绉掑悗瓒呮椂鈥斺€?
鎶ョ殑鏄?瓒呮椂"锛屽疄闄呮槸"鎻愪緵鑰呭繖涓嶈繃鏉?銆?

**瑙ｆ硶**锛氭彁渚涜€呭湪 manifest 閲屽０鏄庡苟鍙戜笂闄愩€?

```toml
id = "my-service"
kind = "service"
provides = ["my.thing@1"]

[[capability]]
name = "my.thing"
max_concurrent = 2      # 鏈€澶氬悓鏃?2 涓皟鐢紝澶氱殑鎺掗槦
```

**琛屼负**锛?

| 鎯呭喌 | 缁撴灉 |
|---|---|
| 鏈夌┖浣?| 绔嬪埢杩涘叆 |
| 婊′簡 | **鎺掗槦绛夊緟**锛堝彈璋冪敤鏂硅秴鏃舵帶鍒讹級 |
| 绛夊埌瓒呮椂 | 杩斿洖 `CodeRateLimited`锛堜笉鏄?`CodeTimeout`锛?|

**閿欒鐮佸垎寮€鐨勬剰涔?*锛氳皟鐢ㄦ柟鐪嬪埌 `RateLimited` 鐭ラ亾鏄?蹇?锛屽彲浠ョ◢鍚庨噸璇曪紱
鐪嬪埌 `Timeout` 浼氫互涓烘槸"鏈嶅姟鍧忎簡"銆?

**鎬庝箞瀹氫笂闄?*锛?

| 鏈嶅姟绫诲瀷 | 寤鸿 |
|---|---|
| **Python 鏈嶅姟** | `1`锛堝畠鏄悓姝ラ€愭潯澶勭悊鐨勶級 |
| Node 鏈嶅姟锛屾棤鍏变韩鐘舵€?| `4` ~ `8` |
| Node 鏈嶅姟锛屾湁鍏变韩鐘舵€?| `1` 鎴栧姞閿佸悗鍐嶆斁寮€ |
| 璋冨閮?API 鏈夐檺閫?| 鎸夊鏂圭殑闄愬埗璁?|
| 鍔犺浇妯″瀷鎺ㄧ悊 | `1`锛堟樉瀛樻湁闄愶級 |

**涓嶅啓 `max_concurrent`** = 涓嶉檺鍒讹紙榛樿琛屼负锛屽悜鍚庡吋瀹癸級銆?

**鍚屼竴涓湇鍔＄殑涓嶅悓鑳藉姏鍚勬湁鍚勭殑鍚嶉**锛歚max_concurrent` 鎸?`鑳藉姏鍚峘 鍖哄垎锛?
涓嶆槸鏁翠釜鏈嶅姟鍏辩敤涓€鎶婇攣銆?

**鍜屾彃浠剁骇 `concurrency` 鐨勫尯鍒?*锛?

| 閰嶇疆 | 闄愬埗璋?|
|---|---|
| `concurrency = "session"` | **鍏ョ珯**锛氬嚑涓兢鐨?*娑堟伅**鑳藉悓鏃惰繘杩欎釜鎻掍欢 |
| `max_concurrent` | **鍑虹珯**锛氬嚑涓?*璋冪敤**鑳藉悓鏃舵墦鍚戣繖涓湇鍔?|

## 6.20 骞跺彂锛氳皝鍜岃皝浼氭帓闃?

### 涓€鍙ヨ瘽缁撹

**涓嶅悓鎻掍欢涔嬮棿姘歌繙涓嶆帓闃?*锛涘悓涓€鎻掍欢鍐呴儴瑕佷笉瑕佹帓闃燂紝鐪?`concurrency`銆?

### 榛樿锛氭暣涓彃浠朵覆琛?

```toml
# 涓嶅啓 concurrency 灏辨槸杩欎釜
```

**琛屼负**锛氳繖涓彃浠剁殑 `handle_message` 涓€娆″彧璺戜竴涓€?

**涓轰粈涔堥粯璁や覆琛?*锛氭彃浠朵綔鑰呴€氬父涓嶅鐞嗗苟鍙戯紝涓や釜娑堟伅鍚屾椂杩涙潵鏀瑰悓涓€涓彉閲忥紝
鐘舵€佸氨涔变簡銆備覆琛屾槸鏈€瀹夊叏鐨勯粯璁ゃ€?

**浠ｄ环**锛氫袱涓兢鍚屾椂璋冨畠锛?*绗簩涓绛夌涓€涓窇瀹?*銆?

**瀹炴祴**锛堜竴涓?`sleep 2000` 鐨勬彃浠讹紝涓や釜缇ゅ悓鏃惰皟锛夛細

```
plugin 妯″紡锛? 缇 2070ms + 缇 2730ms锛屾€?5549ms   鈫?鎺掗槦
```

### 鎸変細璇濆苟琛岋細`session`

```toml
concurrency = "session"
```

**琛屼负**锛氬悓涓€涓兢锛堟垨绉佽亰锛夊唴閮ㄤ覆琛岋紝**涓嶅悓缇や箣闂村苟琛?*銆?

**浠€涔堟椂鍊欑敤**锛氭彃浠舵槸"姣忎釜缇ょ嫭绔嬪仛浜?鐨勨€斺€旀瘮濡傛瘡缇や竴涓娊绛俱€佹瘡缇や竴涓彁閱掑垪琛ㄣ€?

**瀹炴祴**锛堝悓鏍蜂袱涓兢鍚屾椂璋冿級锛?

```
session 妯″紡锛?缇 2038ms + 缇 2039ms锛屾€?3118ms   鈫?骞惰
```

**娉ㄦ剰**锛氫笉鍚岀兢骞惰鎰忓懗鐫€**鍚屼竴涓彃浠惰繘绋嬩細鍚屾椂澶勭悊澶氭潯娑堟伅**銆?
濡傛灉鎻掍欢閲屾湁鍏变韩鐘舵€侊紙妯″潡绾у彉閲忋€佸啓鍚屼竴涓枃浠讹級锛岃涔堝姞閿侊紝瑕佷箞鍒紑杩欎釜妯″紡銆?

### 鍝妯″紡骞跺彂琛ㄧ幇鏇村ソ

**`session` 鏇村ソ**锛屽疄娴嬶紙涓や釜缇ゅ悓鏃惰皟涓€涓潯 2 绉掔殑鎻掍欢锛夛細

```
plugin 妯″紡锛? 5549ms   鈫?涓€涓瓑涓€涓?
session 妯″紡锛?3118ms   鈫?鍚屾椂璺?
```

**浣?`session` 鏈夊墠鎻?*锛氭彃浠跺繀椤?*涓嶄緷璧栬法浼氳瘽鐨勫叡浜姸鎬?*銆?
濡傛灉浣犳湁妯″潡绾у彉閲忋€佸啓鍚屼竴涓枃浠躲€佹垨鑰呰皟澶栭儴 API 鏈夐€熺巼闄愬埗锛屽氨鐢ㄩ粯璁ょ殑 `plugin`銆?

**涓€鍙ヨ瘽**锛?

| 浣犵殑鎻掍欢 | 閫変粈涔?| 骞跺彂琛ㄧ幇 |
|---|---|---|
| 绾煡璇€佹棤鍏变韩鐘舵€?| `session` | **鏈€濂?*锛堜笉鍚岀兢骞惰锛?|
| 鏈夊叡浜姸鎬?/ 鏈夊閮ㄩ檺閫?| `plugin`锛堥粯璁わ級 | 涓茶锛屼絾涓嶄細閿欎贡 |
| 闀夸氦浜掞紙`host.ask`锛?| `session` | 绛夊緟鏃朵笉鎷栫疮鍒殑缇?|

**鍒负浜嗚拷姹傚苟鍙戜贡寮€ `session`**鈥斺€旀彃浠堕噷涓や釜缇ゅ悓鏃舵敼鍚屼竴涓彉閲忚€屾病鍔犻攣锛?
浼氬嚭鐜?鏀圭潃鏀圭潃鏁版嵁鍙樹簡涓€鍗?鐨勬€棶棰橈紝寰堥毦鏌ャ€?

### 鎬庝箞閫?

| 鎻掍欢鍋氫粈涔?| 寤鸿 |
|---|---|
| 鏌ヨ绫伙紙澶╂皵銆佽繍鍔裤€佺炕璇戯級 | `session`锛堜笉鍚岀兢浜掍笉褰卞搷锛?|
| 鏈夊叡浜姸鎬侊紙璁℃暟鍣ㄣ€佸叏灞€閰嶇疆锛?| **榛樿** `plugin`锛堟渶瀹夊叏锛?|
| 姣忕兢鐙珛鐘舵€侊紙姣忕兢涓€涓娊濂栵級 | `session` |
| 璋冨閮?API 涓斿鏂规湁閫熺巼闄愬埗 | `plugin`锛堝ぉ鐒堕檺娴侊級 |

### 鍜屽喎鍗寸殑鍏崇郴

**鍐峰嵈**锛坄[cooldown]`锛夋槸"鍚屼竴涓敤鎴?缇ゅ湪 N 绉掑唴鍙鐞嗕竴娆?銆?
**骞跺彂**鏄?涓嶅悓缇よ兘涓嶈兘鍚屾椂璺?銆?

涓よ€呯嫭绔嬶細

```toml
concurrency = "session"    # 涓嶅悓缇ゅ彲骞惰

[cooldown]
per_user = "3s"            # 浣嗗悓涓€涓敤鎴?3 绉掍竴娆?
per_group = "1s"           # 鍚屼竴涓兢 1 绉掍竴娆?
```

## 6.21 鍐峰嵈銆佸彇娑堝拰澶辫触鍙嶉

杩欎笁浠朵簨閮芥槸**瀹夸富缁熶竴鍋氱殑**锛屾彃浠朵笉鐢ㄨ嚜宸卞啓銆?

### 鍐峰嵈锛氬埆璁╃敤鎴峰埛灞?

鍦?manifest 閲屽０鏄庯細

```toml
[cooldown]
per_user   = "3s"    # 鍚屼竴鐢ㄦ埛瀵瑰悓涓€鎻掍欢锛? 绉掍竴娆?
per_group  = "1s"    # 鍚屼竴缇ゅ鍚屼竴鎻掍欢锛? 绉掍竴娆?
per_plugin = "0s"    # 鏁翠釜鎻掍欢鍏ㄥ眬锛? 鎴栦笉鍐?= 涓嶉檺鍒讹級
```

**涓変釜缁村害鍙互鍙犲姞**锛屼换浣曚竴鏉℃病鍒版椂闂村氨璺宠繃銆?

**鍐峰嵈鏈熸槸闈欓粯鐨?*鈥斺€斾笉鍙?鎱㈢偣"锛屽洜涓哄埛灞忔椂姣忔潯閮藉洖涓€鍙ユ洿鍚点€?

**涓轰粈涔堟斁瀹夸富**锛?
- 姣忎釜鎻掍欢鑷繁鍐欙紝鍐欐硶涓嶇粺涓€
- 鐢ㄦ埛鍙互闈犳崲鎻掍欢缁曡繃鍗曟彃浠剁殑闄愬埗
- 瀹夸富缁熶竴鍚庯紝涓€涓厤缃鎵€鏈?

**鎺у埗鍙拌兘鐪嬪埌**锛氳櫄鎷熺兢鐨勮拷韪噷浼氭樉绀?

```
鉁?鍐峰嵈銆屽洖澹般€嶁€?杩橀渶 2 绉?
```

### 浜や簰鑳藉彇娑?

`host.ask` 绛夊緟鏃讹紝鐢ㄦ埛鍙戣繖浜涜瘝浼?*鍙栨秷绛夊緟**锛?

```
鍙栨秷 / cancel / 閫€鍑?/ 绠椾簡 / 涓嶅紕浜?
```

鍙栨秷鍚?`ask` 杩斿洖绌哄瓧绗︿覆锛屾彃浠舵寜"娌″洖绛?澶勭悊锛?

```js
const name = await host.ask(chat, '璇疯緭鍏ュ悕瀛楋細', { timeout_sec: 30 })
if (!name) {
  await host.reply(chat, '宸插彇娑?)
  return { handled: true }
}
```

**鍙栨秷浼樺厛浜庝竴鍒?*鈥斺€斿嵆浣挎湁鎻掍欢鑳藉鐞?鍙栨秷"涓や釜瀛楋紝浜や簰绛夊緟涓殑鐢ㄦ埛浼樺厛銆?

**娉ㄦ剰**锛氬彇娑堣瘝鏄?*绮剧‘鍖归厤**锛坄鍙栨秷璁㈠崟` 涓嶇畻鍙栨秷锛夈€?

### 澶辫触鏃剁粰鐢ㄦ埛涓€鍙ヤ汉璇?

浠ュ墠鎻掍欢涓嶈棰嗗氨**瀹屽叏闈欓粯**锛岀敤鎴蜂笉鐭ラ亾鏄?娌¤繖涓懡浠?杩樻槸"娌℃潈闄?杩樻槸"鏈哄櫒浜烘寕浜?銆?

鐜板湪甯﹀墠缂€鐨勫懡浠ゅけ璐ユ椂锛屽涓讳細鍥炰竴鍙ワ細

| 鎯呭喌 | 鐢ㄦ埛鐪嬪埌 |
|---|---|
| 鏉冮檺涓嶅 | `浣犳病鏈夋潈闄愪娇鐢ㄨ繖涓懡浠 |
| 鎻掍欢瓒呮椂 | `澶勭悊瓒呮椂浜嗭紝绋嶅悗鍐嶈瘯` |
| 娌℃湁杩欎釜鍛戒护 | `娌℃湁杩欎釜鍛戒护锛屽彂 /help 鏌ョ湅鍏ㄩ儴鎸囦护` |

**娌″甫鍓嶇紑鐨勬櫘閫氳亰澶╀笉浼氳鎵撴壈**鈥斺€斾笉鐒剁兢閲屾瘡鍙ラ棽鑱婇兘鍥炰竴鍙?娌℃湁杩欎釜鍛戒护"灏卞お鐑︿簡銆?

**鎻掍欢鎶ラ敊涓嶅埛鍒扮兢閲?*锛氭彃浠舵姏寮傚父鏃讹紝瀹夸富鍙鏃ュ織鍜屾帶鍒跺彴锛?*涓嶄細鎶婂紓甯稿爢鏍堝彂鍒扮兢閲?*銆?

### 涓夌鍙嶉瀵瑰簲鐨勭敤鎴峰姩浣?

| 鍙嶉 | 鐢ㄦ埛璇ュ仛浠€涔?|
|---|---|
| 浣犳病鏈夋潈闄?| 鎵剧鐞嗗憳鍔犵櫧鍚嶅崟 |
| 澶勭悊瓒呮椂 | 绛変竴浼氬効鍐嶈瘯 |
| 娌℃湁杩欎釜鍛戒护 | 鍙?`/help` 鐪嬫湁鍝簺 |

**杩欏氨鏄负浠€涔堣鍒嗗紑璇?*鈥斺€斾笁绉嶆儏鍐电敤鎴风殑涓嬩竴姝ュ畬鍏ㄤ笉鍚屻€?

---

## 6.21a 鍙戦€佽秴鏃讹細鍒洸鐩噸璇?

**妗嗘灦鑳戒繚璇佺殑**锛?

| 闃舵 | 琛屼负 |
|---|---|
| 鎺掗槦涓紙杩樻病鍙戯級 | 璋冪敤鏂硅秴鏃?鈫?**浠诲姟鍙栨秷锛屼笉浼氬彂鍑?* |
| 姝ｅ湪鍙戦€侊紙宸插紑濮嬶級 | **鏃犳硶鍙栨秷**鈥斺€斿彂鍑哄幓娌℃湁鏄笉纭畾鐨?|

**鎵€浠ユ彃浠惰璁颁綇**锛?

```js
// 鉂?鍗遍櫓锛氳秴鏃跺悗閲嶈瘯鍙兘鍙戜袱鏉?
const r = await host.reply(chat, "闀挎秷鎭?)
if (r.error) {
  await host.reply(chat, "闀挎秷鎭?)   // 鍙兘閲嶅
}

// 鉁?瀹夊叏锛氳秴鏃跺綋浣?鍙兘鍙戝嚭鍘讳簡"锛屼笉瑕佺洸鐩噸璇?
try {
  await host.reply(chat, "闀挎秷鎭?)
} catch (e) {
  // 瓒呮椂閿欒锛氬彲鑳藉凡缁忓彂鍑猴紝涔熷彲鑳芥病鏈?
  // 瑕佷箞涓嶉噸璇曪紝瑕佷箞鐢ㄥ箓绛夌殑鏂瑰紡锛堟秷鎭噷甯﹀敮涓€ ID 璁╃敤鎴峰垽鏂級
  host.log('warn', '鍙戦€佽秴鏃讹紝鍙兘閲嶅锛? + e.message)
}
```

**涓轰粈涔堟鏋朵笉鑳戒繚璇?*锛氬彂閫佹槸瀵瑰閮ㄧ郴缁熺殑璋冪敤锛?
"鍙戝嚭鍚庢病鏀跺埌鍥炴墽"鍜?鏍规湰娌″彂鍑?鍦ㄥ崗璁眰闈㈡棤娉曞尯鍒嗐€?
杩欐槸鍒嗗竷寮忕郴缁熺殑鍥烘湁闂锛屼笉鏄鏋剁己闄枫€?

**闇€瑕?鍙彂涓€娆?鐨勫満鏅?*锛?
- 娑堟伅閲屽甫鍞竴鏍囪瘑锛堝璁㈠崟鍙凤級锛岃鐢ㄦ埛鑳借瘑鍒噸澶?
- 鎴栬€呭厛鍐欐湰鍦拌褰曞啀鍙戯紝鏀跺埌鍥炴墽鍚庢爣璁?

## 6.22 鎻掍欢杩涚▼鐨勮祫婧愭竻鐞?

**妗嗘灦璐熻矗鐨?*锛?

| 璧勬簮 | 鍥炴敹鏂瑰紡 |
|---|---|
| 鎻掍欢涓昏繘绋?| 鍋滅敤鏃舵潃鎺?|
| 鎻掍欢璧风殑瀛愯繘绋?| **鏁存５杩涚▼鏍戜竴璧锋潃**锛坄taskkill /T` / 杩涚▼缁勶級 |
| 绛夊緟涓殑瀹夸富璇锋眰 | 鍋滅敤鏃跺彇娑?ctx锛屼笉绛夊畠鑷繁瓒呮椂 |
| `host.ask` 鐧昏 | 鍋滅敤鏃舵竻鎺?|

**妗嗘灦涓嶈礋璐ｇ殑**锛?

- **鎻掍欢鍐欏埌纾佺洏鐨勬枃浠?*锛堜綘鑷繁娓呯悊锛?
- **鎻掍欢杩炵殑澶栭儴杩炴帴**锛堟暟鎹簱銆乄ebSocket锛屽叧杩涚▼鏃朵細鏂紝浣嗕紭闆呭叧闂鑷繁瀹炵幇锛?

**鎻掍欢璇ュ仛鐨?*锛?

```js
serve({
  async initialize() {
    // 璧?sidecar / 杩炴暟鎹簱
    sidecar = spawn('worker')
  },
  async shutdown() {
    // 浼橀泤鍏抽棴锛氭鏋朵細绛夎繖涓繑鍥炲啀鏉€杩涚▼
    sidecar.kill()
    await db.close()
  },
})
```

**`shutdown` 鏈?5 绉掗绠?*鈥斺€旇秴鏃朵細琚己鏉€銆?

**澶栭儴杩涚▼濡傛灉涓嶇敤 `shutdown` 娓咃紝妗嗘灦涔熻兘鏀?*锛堣繘绋嬫爲鍥炴敹锛夛紝
浣嗛偅鏄?寮烘潃"锛屼笉鏄紭闆呴€€鍑恒€傞渶瑕佷繚瀛樼姸鎬佺殑鍦烘櫙鑷繁鍐?`shutdown`銆?

## 7. 浠ｇ爜瑙勮寖

### 7.0 鑳界敤鍝簺鎺ュ彛

鎻掍欢閫氳繃 `sdk/node/qixin.mjs` 鐨?`host` 瀵硅薄璋冪敤瀹夸富锛?*瀹屾暣绛惧悕瑙?[API.md](./API.md)**锛?

```js
import { serve, host, chatOf } from '../_sdk/qixin.mjs'

host.reply(chat, segments, replyTo)      // 鍥炲褰撳墠浼氳瘽
host.sendMessage(chat, segments)         // 鍙戝埌浠绘剰浼氳瘽
host.callOnebot(action, params)          // 鐩撮€氬崗璁锛堝彈 permissions 闄愬埗锛?
host.capability(name, args)              // 璋冨埆鐨勬彃浠剁殑宸ュ叿
host.checkPermission(pluginId, session)  // 闂細杩欎釜鐢ㄦ埛鑳界敤閭ｄ釜鎻掍欢鍚?
host.listAccess()                        // 鎷挎墍鏈夋彃浠剁殑鏉冮檺閰嶇疆
host.storage.get / set / delete / list   // 绉佹湁 KV
host.log(level, message, fields)         // 鏃ュ織锛堣蛋 stderr锛?
```

**涓嶈鐩存帴 require 瀹夸富鍐呴儴妯″潡锛屼篃涓嶈 require 鍒殑鎻掍欢**銆傝法杈圭晫鎿嶄綔鍙兘璧颁笂闈㈢殑鎺ュ彛锛屽惁鍒欐潈闄愩€佽秴鏃躲€佸璁″叏閮ㄥけ鏁堛€?

### 7.1 鏈€灏忔彃浠?

```js
import { serve, host, chatOf } from '../_sdk/qixin.mjs'

serve({
  async handle_message({ session }) {
    if (session.text.trim() !== 'hello') return { handled: false }
    await host.reply(chatOf(session), '浣犲ソ鍛€')
    return { handled: true }
  },
})
```

鍏朵綑鏂规硶锛坄initialize` / `ping` / `shutdown` / `handle_event` / `list_tools` / `get_settings` / `set_settings` / `call_tool`锛?*閮芥湁榛樿瀹炵幇**锛屾寜闇€瑕嗙洊銆?

### 7.2 鍥炲

**Markdown 涓嶇敤鑷繁杞?*銆傛鏋跺湪鍙戦€佸墠缁熶竴澶勭悊 text 娈碉細

| 杈撳叆 | 鍙戝嚭 |
|---|---|
| `**绮椾綋**` | `绮椾綋` |
| `*鏂滀綋*` | `鏂滀綋` |
| `# 鏍囬` | `鏍囬` |
| `- 鍒楄〃` | `鈥?鍒楄〃` |
| `` `code` `` | `code` |
| `[鏂囧瓧](url)` | `鏂囧瓧` |

淇濆畧瑙勫垯锛歚2*3*4`銆乣snake_case_name` 涓嶄細琚浼ゃ€?

鍏虫帀锛歚[command] markdown = "off"`銆?



```js
await host.reply(chatOf(session), '鏀跺埌')                     // 鏅€氭秷鎭?
await host.reply(chatOf(session), '鏀跺埌', session.message_id) // 寮曠敤鍥炲
```

**鏄惁寮曠敤鐢辨彃浠跺喅瀹?*銆傛寚浠ょ被鍥炲涓€鑸笉鐢ㄥ紩鐢ㄣ€?

杩斿洖鍊煎彧鏈?`{ handled: bool }`銆?

### 7.3 閿欒

- `handle_message` 鎶涢敊 鈫?瀹夸富璁版棩蹇楋紝缁х画涓嬩竴涓彃浠躲€?
- `host.reply` 鍙兘澶辫触锛堥檺棰戙€佺瑷€锛夛紝瑕?catch銆?
- 宸ュ叿杩斿洖 `{ ok: false, error }`锛屼笉鎶涖€?

### 7.3a 鑷甫椤甸潰锛歚web/panel.html`

鎻掍欢鐨勪笟鍔￠〉闈?*鏀惧湪鎻掍欢閲?*锛屼笉瑕佹寚鏈涙鏋剁粰浣犲崟鐙仛涓€涓〉闈€?

```
dist/my-plugin/web/panel.html    鈫?鐩存帴鍐呰仈鍒版彃浠惰鎯呴〉锛?plugin/<id>/锛?
```

**瀹冨湪椤甸潰閲岀殑浣嶇疆**锛氱揣璺熷湪銆岃缃€嶄笅闈紙鏍囬銆屾墿灞曘€嶏級鈥斺€?
鏈€杩戠殑浜や簰鏀惧墠闈紝鎸囦护鍜屽伐鍏疯〃鍦ㄥ畠涓嬮潰锛堝伐鍏烽粯璁ゆ姌鍙狅級銆?

**鑳藉共浠€涔?*锛?

- 鐢ㄥ悓婧?`fetch` 璋?*浠讳綍**宸插０鏄庤兘鍔涳細`POST /api/capabilities/call`
  锛堣〃鍗曞瓧娈?`name` + `args`锛?
- 鐢ㄩ〉闈㈤噷宸叉湁鐨?CSS 绫伙細`form-box` / `table` / `tag` / `muted` / `primary` / `danger`

**涓嶈骞蹭粈涔?*锛?

- 鍒妸涓氬姟鏁版嵁鍋氳繘妗嗘灦鐨?Go 椤甸潰閲屸€斺€旀鏋跺彧鎻愪緵閫氱敤瀹瑰櫒锛?
  鎻掍欢鎹㈠瓨鍌ㄣ€佹崲缁撴瀯鏃讹紝妗嗘灦椤甸潰灏辨垚浜嗚璺熺潃鏀圭殑姝讳唬鐮併€?
- 鍒紩鐢ㄥ閮?CDN锛堢绾块儴缃蹭細鐧藉睆锛夈€?

**鍙嶄緥**锛氭浘缁忔妸銆屼汉璁剧鐞嗐€嶅仛鎴愪簡妗嗘灦椤甸潰 `/personas`锛?
缁撴灉瀹冪洿鎺ヨ皟 `ai.persona` 鑳藉姏銆佽繕寰楄窡鐫€鎻掍欢鏀广€傜幇鍦ㄦ尓鍥?
`ai-chat/web/panel.html`锛屾鏋朵晶涓€琛屼唬鐮侀兘涓嶇暀銆?

### 7.4 鏃ュ織

```js
host.log('info', '鏌ヨ鎴愬姛', { city, ms: 120 })
```

**绂佹 `console.log`**鈥斺€攕tdout 鏄崗璁€氶亾銆傞€傞厤鍣ㄤ細閲嶅畾鍚戯紝浣嗗埆渚濊禆杩欎釜銆?

**绾у埆浼氳灏婇噸**锛歚debug` / `info` / `warn` / `error` 鍒嗗埆钀藉埌瀵瑰簲绾у埆锛?
`info` 鍙婁互涓婂啓杩?`data/bot.log`锛宍debug` 鍙湪鎺у埗鍙扮殑鏃ュ織椤靛彲瑙併€?

**`fields` 涓虹┖灏变笉杈撳嚭**鈥斺€斿埆涓轰簡"鍗犱綅"浼犱釜绌哄璞°€?

**鍒敤鏃ュ織鍒峰睆**锛?

```js
// 鉂?姣忚疆蹇冭烦閮芥墦涓€鏉?info锛?0 绉掍竴鏉★紝涓€澶?2880 鏉★紝
//    鐪熸鐨勬秷鎭棩蹇楀叏琚尋娌′簡
setInterval(() => {
  host.log('info', '瀹氭椂浠诲姟鎵ц')
}, 30 * 1000)

// 鉁?鎴愬姛涓嶅惌澹帮紝寮傚父鎵嶈璇?
setInterval(() => {
  doWork().catch((e) => host.log('error', `瀹氭椂浠诲姟澶辫触: ${e.message}`))
}, 30 * 1000)
```

**鎺掓煡鏃舵渶璇ョ湅鐨勪袱鏉℃棩蹇?*锛堟鏋舵墦鐨勶紝INFO 绾э級锛?

```
鏀跺埌娑堟伅        scope="group 123" user=10001 text="/澶╂皵 鍖椾含"
娑堟伅宸蹭氦缁欐彃浠?  plugin=weather scope="group 123" user=10001 ms=42
```

绗竴鏉¤鏄庢秷鎭繘鏉ヤ簡锛岀浜屾潯璇存槑璋佹帴鎵嬨€佽姳浜嗗涔呫€?
**鍙湁绗竴鏉℃病鏈夌浜屾潯** = 娌℃湁鎻掍欢璁ら锛堝懡浠ゅ啓閿欎簡銆佹垨琚潈闄?鍐峰嵈鎷︿簡锛夈€?

### 7.5 瓒呮椂

| 璋冪敤 | 瓒呮椂 |
|---|---|
| `handle_message` | 30s |
| `call_tool` | 8s |
| `ping` | 3s |

闀夸换鍔″厛鍥炴墽锛屽悗鍙拌窇瀹屽啀 `host.sendMessage`銆?

### 7.6 绂佹

- 鉂?`require` 鍏朵粬鎻掍欢鐨勬枃浠?
- 鉂?鑷繁鍐?`config.json` 褰撻厤缃簮
- 鉂?寰€ `app/` 鍐欐枃浠讹紙鍗囩骇浼氳鐩栵級
- 鉂?寰€ stdout 鎵撻潪鍗忚鍐呭
- 鉂?鍦?`handle_message` 閲岃窇鍑犲崄绉掔殑鍚屾浠诲姟

---

## 7.9 渚濊禆鎬庝箞鎵撳寘

**鍏堢湅 [6.1e](#61e-渚濊禆鍏堢湅杩愯鏃跺埆閲嶅鎵撳寘) 鐨勮繍琛屾椂娓呭崟銆傝〃閲屾湁鐨勶紝涓嶈鎵撳寘銆?*

### 鍐崇瓥椤哄簭

```
杩愯鏃惰嚜甯︼紵
  鈹溾攢 鏈?鈫?鐩存帴 import / require锛屾彃浠朵笉鎵撳寘
  鈹斺攢 娌℃湁
      鈹溾攢 绾?Python / 绾?JS 鈫?鍙互鏀炬彃浠?deps/
      鈹溾攢 骞冲彴鍘熺敓 鈫?涓嶈鎵撳寘锛屽０鏄?[[requires]]锛岀鐞嗗憳瑁?
      鈹斺攢 澶т簩杩涘埗锛坒fmpeg锛夆啋 [[requires]] 绯荤粺渚濊禆锛屼笉鏀惧寘
```

### 绾?Node 渚濊禆

鍙湁纭杩愯鏃舵病鏈夈€佷笖涓嶅惈 `.node` 鐨勭函 JS 鍖咃紝鎵嶆斁 `deps/node_modules/`锛?

```powershell
cd my-plugin
npm install --omit=dev --ignore-scripts <鍖呭悕>
```

鐩綍锛?

```
my-plugin/
鈹溾攢鈹€ manifest.toml
鈹溾攢鈹€ app/index.js
鈹斺攢鈹€ deps/
    鈹斺攢鈹€ node_modules/    鈫?鍙兘鏄函 JS
```

`qixinpack pack` 浼氭嫆缁濓細

```
deps/node_modules/sharp/build/Release/sharp.node
```

### 绾?Python 渚濊禆

鍙湁 `py3-none-any` 鐨勫寘鎵嶅彲浠ユ墦杩?`deps/python/`锛?

```powershell
& "<杩愯鏃?python>" -m pip install `
  --target .\deps\python --only-binary=:all: --no-cache-dir <绾?Python 鍖?
```

**涓嶈鐢ㄨ繖涓柟寮忚 Pillow / numpy / lxml**锛氬畠浠槸骞冲彴 wheel锛岃繍琛屾椂宸茬粡甯︿簡锛?
纭浼氳 qixinpack 鎷︿笅锛屼篃杩濊儗"鎻掍欢涓嶅垎骞冲彴"銆?

### 鍘熺敓渚濊禆 / 澶т緷璧?

```toml
[[requires]]
kind = "python"
name = "opencv-python"
version = "4.10.*"
```

- 杩愯鏃舵病鏈夈€佸張蹇呴』鐢ㄧ殑鍘熺敓鍖咃細澹版槑渚濊禆锛岀鐞嗗憳鍦ㄣ€屼緷璧栥€嶉〉瑁呭埌鍏变韩鎴栨彃浠剁洰褰?
- ffmpeg 杩欑被锛歚[[requires]]` 澹版槑绯荤粺瀹夎锛屼笉瑕佸杩?`deps/bin`
- 涓嶈涓轰簡鐪佷簨鎶?`.exe/.dll/.so` 鎵撹繘鎻掍欢鍖?

### 浣撶Н闄愬埗

- 鎻掍欢鍖呭崟鏂囦欢 **32MB**
- 杩愯鏃跺寘鍗曟枃浠?**256MB**
- 瓒呰繃灏辨媶渚濊禆/璧拌繍琛屾椂锛屼笉瑕佺‖濉?

### 甯歌閿欒

| 鍐欐硶 | 闂 |
|---|---|
| `deps/python/PIL/*.pyd` | 骞冲彴鍘熺敓锛宷ixinpack 鎷掔粷 |
| `deps/node_modules/sharp/*.node` | 骞冲彴鍘熺敓锛宷ixinpack 鎷掔粷 |
| `deps/node_modules/` 閲岃涓€鍫嗗紑鍙戜緷璧?| 鍖呭ぇ涓€鍊嶏紝`--omit=dev` |
| 鎶?Pillow 濉炶繘鎻掍欢 | 杩愯鏃跺凡鏈夛紝閲嶅涓旇法骞冲彴鍧?|
| `deps/bin/ffmpeg.exe` | 骞冲彴浜岃繘鍒讹紝鏀圭敤绯荤粺渚濊禆 |

## 8. 鏁版嵁涓庝緷璧?

- 鏁版嵁鍐?`data_dir`锛? 杩愯鍖虹殑 `data/`锛夈€?
- 灏?KV 鐢?`host.storage`锛堝瓨鍦?`<data_dir>/storage.json`锛夈€?
- 渚濊禆瑁呰繘 `deps/`锛孨ode 閫氳繃 `NODE_PATH` 鎵惧埌锛涗篃鍙互 `npm install` 鍒?`app/node_modules`銆?

---

## 9. 鍛藉悕瑙勮寖

| 瀵硅薄 | 瑙勫垯 | 渚嬪瓙 |
|---|---|---|
| 鍖?鎻掍欢 id | 灏忓啓鍗曟暟 | `weather` |
| 鍛戒护 id | `<plugin>.<verb>` | `weather.query` |
| 宸ュ叿 name | `<plugin>_<verb>` | `weather_query` |
| 璁剧疆 key | camelCase | `apiKey` |
| 瀛樺偍 key | 甯﹀懡鍚嶇┖闂?| `count:20000` |

鍛戒护 id 涓€鏃﹀彂甯冧笉瑕佹敼鈥斺€旀潈闄愰厤缃拰鏃ュ織閮藉紩鐢ㄥ畠銆?

---

## 10. 瀹夎銆佸惎鐢ㄣ€佸嵏杞?

鏈湴 dev 娴嬪ソ鍚庯細鎶?`.anzu` 鏀捐繘鏈嶅姟鍣ㄧ殑 `plugins\` 鐩綍锛堟垨 WebUI 涓婁紶锛夛紝
鐑噸杞借嚜鍔ㄥ畨瑁咃紝绠＄悊鍛樼偣銆屽惎鐢ㄣ€嶅嵆鍙€傛湇鍔″櫒杩愮淮瑙?[DEPLOY.md](./DEPLOY.md)銆?

- 鎶?`.anzu` 涓㈣繘 `plugins/` 鈫?鑷姩瑙ｅ帇鍒拌繍琛屽尯 鈫?**榛樿鏈惎鐢?*銆?
- 绠＄悊鍛樺湪 WebUI 鐐广€屽惎鐢ㄣ€嶆墠鐪熸鍚姩杩涚▼銆?
- 鍒犻櫎 `plugins/xxx.anzu` 鈫?鑷姩鍋滄锛岃繍琛屽尯鐩綍琚敼鍚嶅埌 `.removed-*`锛堟暟鎹繚鐣欏湪閲岄潰锛夈€?
- WebUI 鐨勩€屽交搴曞垹闄ゃ€嶄細鍚屾椂鍒犲寘鍜岃繍琛屽尯鐩綍锛歚data/` 鍏堝浠藉埌
  `data/removed-plugins/<id>-<鏃堕棿>/data/`锛堥噸瑁呬笉浼氳嚜鍔ㄦ仮澶嶏級鍐嶅垹杩愯鍖恒€?

---

## 11. 绛惧悕涓庢墦鍖?

```bash
qixinpack keygen -out mykey
qixinpack pack ./weather -out weather.anzu -key mykey.priv
qixinpack check weather.anzu -pub mykey.pub
```

妗嗘灦閰嶇疆 `[plugin] trusted_keys` 鍚庯紝鍙帴鍙楃鍚嶆湁鏁堢殑鍖呫€傝瑙?[ANZU.md](./ANZU.md)銆?

---

## 11.5 绗笁鏂规€庝箞绛惧悕

**鍏堢湅杩欏紶琛紝瀹冨喅瀹氫簡浣犺璧板摢鏉¤矾**锛?

| 浣犵殑鐩殑 | 鐢ㄨ皝鐨勫瘑閽ョ | 鐢ㄦ埛瑕佸仛浠€涔?|
|---|---|---|
| 鑷繁鐢紙涓嶅彂甯冿級 | **浣犺嚜宸辩殑** | 鎶婁綘鐨勫叕閽ュ姞杩涗粬鑷繁鐨勬鏋讹紙涓€娆★級 |
| 鍙戝埌瀹樻柟浠撳簱 | **瀹樻柟瀵嗛挜**锛堜笉鏄綘鐨勶級 | **浠€涔堥兘涓嶇敤鍋?* |
| 鑷繁鍙戝竷銆佸埆浜鸿嚜宸辫 | **浣犺嚜宸辩殑** | 姣忎釜鐢ㄦ埛鍚勮嚜鍔犱竴娆′綘鐨勫叕閽?|

**涓夋潯鍏抽敭缁撹**锛?

1. **瀹樻柟鎻掍欢鐢ㄥ畼鏂瑰瘑閽ョ锛岀敤鎴风殑妗嗘灦鍐呯疆浜嗚繖涓叕閽?*鈥斺€?
   鎵€浠ユ柊澧炲畼鏂规彃浠舵椂**鐢ㄦ埛涓嶉渶瑕佹敼浠讳綍閰嶇疆锛屼篃涓嶉渶瑕佸崌绾ф鏋?*銆?
   鎹㈠畼鏂瑰瘑閽ユ墠闇€瑕佸彂鏂扮増鏈紙杩欐槸鍒绘剰鐨勶細鎹㈠瘑閽ヨ鐣欑棔锛夈€?

2. **鑷敤瀵嗛挜涓嶄細绂诲紑浣犺嚜宸辩殑鏈哄櫒**銆備綘鎶婂畠璐磋繘鑷繁鎺у埗鍙扮殑
   銆屽彲淇＄鍚嶈€呫€嶏紝鍙奖鍝嶈繖涓€鍙伴儴缃测€斺€斾笉浼氫笂浼犮€佷笉浼氬悓姝ョ粰鍒汉銆?

3. **鎯宠繘瀹樻柟浠撳簱锛屽氨涓嶈兘鐢ㄤ綘鑷繁鐨勫瘑閽?*銆侾R 鍚堝苟鐢辩淮鎶よ€?
   **鐢ㄨ嚜宸辩殑瀹樻柟绉侀挜閲嶇**锛屽苟璺?`package.ps1 -Key` 鍋氱‖鏍￠獙锛?
   瀹樻柟浠撳簱閲屽彧瑕佹湁涓€涓寘涓嶆槸瀹樻柟绛剧殑锛屾墦鍖呯洿鎺ュけ璐ャ€?

### 鍙戝竷鍒板畼鏂逛粨搴撶殑娴佺▼

```text
1. 浣犳妸鎻掍欢婧愮爜鎻?PR锛坰rc/<id>/锛屼笉绛惧悕涔熻锛?
2. 缁存姢鑰呭鏍镐唬鐮侊紙鏉冮檺閰嶇疆銆佽秴鏃躲€佹棩蹇椼€佽祫婧愬崰鐢級
3. 鍚堝苟鏃剁敤瀹樻柟绉侀挜閲嶆柊鎵撳寘锛?
      .\tools\package.ps1 -Key plugin-signing.priv
   瀹冧細閫愪釜鏍￠獙锛?5 涓寘蹇呴』鍏ㄩ儴鏄畼鏂规寚绾圭鐨?
4. 鍙戝竷 鈫?鐢ㄦ埛鐨勬鏋跺紑绠卞氨鑳借锛岄浂閰嶇疆
```

**涓轰粈涔堜笉璁╀綘鑷繁绛句簡鐩存帴杩涗粨搴?*锛氬畼鏂逛粨搴撲唬琛?瀹樻柟鑳屼功"銆?
濡傛灉娣疯繘涓€鎶婇潪瀹樻柟瀵嗛挜锛岀敤鎴疯鐨勬椂鍊欎細琚嚜宸辩殑妗嗘灦鎷掓帀锛?
杩樺緱鎵嬪姩鍔犲叕閽モ€斺€旈偅"瀹樻柟"灏辨病鎰忎箟浜嗐€?

**绛惧悕涓嶆槸"鐢ㄥ畼鏂圭閽?**鈥斺€旀瘡涓紑鍙戣€呯敤鑷繁鐨勫瘑閽ワ紝绠＄悊鍛樺喅瀹氫俊浠昏皝銆?

### 寮€鍙戣€呰繖杈癸細涓夋

```powershell
# 1. 鐢熸垚浣犺嚜宸辩殑瀵嗛挜瀵癸紙鍙仛涓€娆★級
qixinpack keygen -out mykey
# 浜у嚭 mykey.priv锛堜繚瀵嗭級鍜?mykey.pub锛堝叕寮€锛?

# 2. 鎵撳寘鏃剁鍚?
qixinpack pack my-plugin -out my-plugin.anzu -key mykey.priv

# 3. 鎶婂叕閽ュ彂缁欑鐞嗗憳
#    mykey.pub 鐨勫唴瀹瑰氨涓€琛?base64
```

**绉侀挜缁濅笉鑳界粰鍒汉**鈥斺€旂粰鍑哄幓绛変簬璁╁埆浜鸿兘鍐掑厖浣犲彂鎻掍欢銆?

### 绠＄悊鍛樿繖杈癸細鍔犺繘淇′换鍒楄〃

**涓ょ鏂瑰紡锛屾晥鏋滀竴鏍?*锛?

**鈶?鎺у埗鍙帮紙鎺ㄨ崘锛岀珛鍒荤敓鏁堬級**

鎻掍欢椤?鈫掋€屽彲淇＄鍚嶈€呫€嶁啋 鎶婂叕閽ヨ创杩涘幓 鈫?娣诲姞銆?*涓嶇敤閲嶅惎**銆?

**鈶?閰嶇疆鏂囦欢锛堣閲嶅惎锛?*



```toml
[plugin]
trusted_keys = [
  "UkVeBEDsEKbcwm+2bsVgk1zhwj78z74x5ygnG2E7+9I=",   # 瀹樻柟
  "h7V5TLuIbMJowmWZtptlgmjwC6QICt9Cqkfdx0fl4uQ=",   # 鏌愪釜绗笁鏂?
]
```

**鏁扮粍鍙互鏀惧涓?*鈥斺€斾俊浠昏皝灏卞姞璋佺殑銆?

**鍔犲畬閲嶅惎妗嗘灦鐢熸晥**銆?

### 鍖呰嚜宸卞甫绛惧悕鑰呭叕閽?

`qixinpack pack -key` 浼氭妸**绛惧悕鑰呭叕閽?*鍐欒繘 `META-INF/signer.pub`銆?

濂藉锛氱鐞嗗憳涓嶇敤鍏堟嬁鍒?`.pub` 鏂囦欢鎵嶇煡閬撴槸璋佺鐨勩€?

```powershell
qixinpack check third-demo.anzu
# 绛惧彂鑰? 鎸囩汗 8c28e335b50afd34锛堝叕閽ュ凡闅忓寘鎼哄甫锛?
```

涓婁紶琚嫆鏃朵篃浼氬甫涓婏細

```
绛惧悕鏍￠獙澶辫触: 绛惧悕涓嶅尮閰嶄换浣曞彲淇″叕閽?
锛堢鍙戣€呮寚绾?8c28e335b50afd34锛屽叕閽?l6P62dbu...锛涗俊浠诲畠灏辨妸杩欎覆鍔犺繘 trusted_keys锛?
```

**鍏挜闅忓寘 鈮?鑷姩淇′换**銆傚寘閲屽甫鐨勬槸"鎴戝０绉版垜鏄皝"锛?
妗嗘灦鍙 `trusted_keys` 閲屾湁鐨勯偅浜涒€斺€斿惁鍒欒皝閮借兘濉炰釜鏈ㄩ┈鍖呫€?

### 淇′换鍒楄〃瀛樺湪鍝?

| 鏉ユ簮 | 浣嶇疆 | 鎬庝箞鏀?|
|---|---|---|
| 閰嶇疆鏂囦欢 | `config.toml` 鐨?`[plugin] trusted_keys` | 鏀规枃浠?+ 閲嶅惎 |
| **鎺у埗鍙扮儹鍔?* | `data/trusted-keys.json` | 鎻掍欢椤电偣涓€涓嬶紝**绔嬪埢鐢熸晥** |

**涓よ€呭悎骞剁敓鏁?*銆俢onfig 閲岀殑涓嶈兘鍦ㄦ帶鍒跺彴鍒狅紙浼氭彁绀轰綘鍘绘敼鏂囦欢锛夛紝
鐑姞鐨勫彲浠ラ殢鏃剁Щ闄ゃ€?

### 鎬庝箞鏍稿"杩欎釜鍖呮槸璋佺鐨?

```powershell
qixinpack check my-plugin.anzu -pub mykey.pub
```

```
绛惧悕: 鏈夋晥锛堢鍙戣€呮寚绾?421fdda94e09c5e2锛?
```

**鎸囩汗鏄叕閽ョ殑 SHA256 鍓?8 瀛楄妭**銆傜鐞嗗憳鎷垮埌鍖呭拰鍏挜鍚庯紝
鐢ㄨ繖鏉″懡浠ゆ牳瀵光€斺€旀寚绾瑰寰椾笂锛屾墠寰€ `trusted_keys` 閲屽姞銆?

### 绛惧悕涓嶅姞瀵嗭紝婧愮爜鏈潵灏卞叕寮€

**鎻掍欢瑁呭埌浣犳満鍣ㄤ笂灏辨槸鏄庢枃**锛?

```
data/plugins/<id>/app/index.js    鈫?甯︽敞閲婄殑 JS锛岃兘鐩存帴璇?
```

鎵€浠ョ鍚嶅彧鍥炵瓟涓や釜闂锛?*璋佸彂鐨?*銆?*鏈夋病鏈夎鏀硅繃**銆?
瀹?*涓嶈礋璐ｄ繚瀵?*銆?

鎯宠淇濆瘑鍙湁涓夋潯璺紙璇﹁ `ANZU.md` 搂6锛夛細

| 鍋氭硶 | 寮哄害 | 浠ｄ环 |
|---|---|---|
| 鐢?Go/Rust/C# 鍐欙紝`app/` 鏀句簩杩涘埗 | 楂?| 璺ㄥ钩鍙板垎鍒瀯寤恒€佸け鍘荤儹閲嶈浇渚垮埄 |
| esbuild 鎵撳寘 + 鍘嬬缉 | 浣?| 鎸′笉浣忓喅蹇冪湅浠ｇ爜鐨勪汉 |
| 鏍稿績閫昏緫鏀炬湇鍔＄锛屾彃浠跺彧鏄釜澹?| 楂?| 瑕佺淮鎶ゆ湇鍔°€佺绾夸笉鍙敤 |

**涓婃灦瀹樻柟浠撳簱绛変簬婧愮爜鍏紑**锛坄src/` 灏辨槸婧愮爜锛夈€?
濡傛灉浣犵殑鎻掍欢瑕侀棴婧愭敹璐癸紝璧拌嚜宸辩殑鍒嗗彂 + 鐢ㄦ埛鑷繁鍔犲叕閽ャ€?

### 涓轰粈涔堜笉鑳?鑷姪淇′换"

**绛惧悕鐨勪綔鐢ㄦ槸"璇佹槑鍖呮潵鑷皝"**锛屼笉鏄?璇佹槑鍖呭畨鍏?銆?

濡傛灉妗嗘灦鐪嬪埌鍖呴噷甯︾殑鍏挜灏辫嚜鍔ㄤ俊浠伙紝**鏀诲嚮鑰呴殢渚跨敓鎴愪竴涓瘑閽ョ涓湪椹紝
妗嗘灦涔熶細鎺ュ彈**鈥斺€旂鍚嶅氨瀹屽叏娌℃剰涔変簡銆?

**鎵€浠ュ繀椤荤鐞嗗憳鎵嬪姩鍔?*锛?

```
鍖?+ 鍏挜 鈫?绠＄悊鍛樻牳瀵规寚绾?鈫?鍔犺繘 trusted_keys 鈫?妗嗘灦鎵嶆帴鍙?
```

### 涓嶇鍚嶈涓嶈

**琛?*鈥斺€旂鐞嗗憳涓嶉厤 `trusted_keys` 鏃讹紝妗嗘灦涓嶆牎楠岀鍚嶏紙寮€鍙戞ā寮忥級銆?

**浣嗙敓浜х幆澧冨缓璁厤涓?*锛氳嚦灏戣兘闃叉"鎻掍欢鍖呭湪浼犺緭涓鏇挎崲"銆?

### 寮€鍙戞ā寮忥細鍏佽鏈鍚?

閰嶄簡 `trusted_keys` 涔嬪悗锛?*鑷繁鍐欑殑鎻掍欢娌＄鍚?*浼氳涓嶄笂銆傚紑鍙戞椂鎵撳紑杩欎釜寮€鍏筹細

```toml
[plugin]
trusted_keys = ["..."]
allow_unsigned = true   # 鍏佽娌＄鍚嶇殑鍖咃紙寮€鍙戠敤锛?
```

**瀹冨彧鏀捐"娌＄"锛屼笉鏀捐"绛鹃敊"**锛?

| 鎯呭喌 | `allow_unsigned=false` | `allow_unsigned=true` |
|---|---|---|
| 绛惧悕鏈夋晥 | 鉁?瑁?| 鉁?瑁?|
| **娌＄鍚?* | 鉂?鎷掔粷 | 鉁?瑁咃紙鏃ュ織璀﹀憡锛?|
| **绛惧悕鏃犳晥** | 鉂?鎷掔粷 | 鉂?**浠嶇劧鎷掔粷** |

**涓轰粈涔堢鍚嶆棤鏁堝缁堟嫆缁?*锛氶偅璇存槑鍖呰鏀硅繃锛屾垨鑰呯敤閿欎簡瀵嗛挜鈥斺€?
鏀捐瀹冪瓑浜庣鍚嶇櫧閰嶄簡銆?

**鐢熶骇鐜璁板緱鍏虫帀**锛坄false` 鎴栦笉鍐欙級锛屽惁鍒欒皝閮借兘濉炰釜鏈鍚嶆彃浠惰繘鏉ャ€?

### 甯歌闂

**Q锛氭垜鐢ㄥ畼鏂圭閽ョ琛屼笉琛岋紵**
涓嶈锛屼綘娌℃湁锛堜篃涓嶈鏈夛級銆?*鐢ㄨ嚜宸辩殑**銆?

**Q锛氱鍚嶄簡浣嗘鏋惰"绛惧悕鏍￠獙澶辫触"锛?*
璇存槑绠＄悊鍛樻病鎶婁綘鐨勫叕閽ュ姞杩涘幓銆傛妸 `mykey.pub` 鍙戠粰浠栥€?

**Q锛氬悓涓€涓彃浠舵崲浜嗗瘑閽ラ噸鏂扮鍚嶏紝浼氭€庢牱锛?*
绠＄悊鍛樿鎶婃柊鍏挜鍔犺繘鍘伙紙鏃х殑鍙互鐣欑潃锛夛紝鍚﹀垯鏂板寘浼氳鎷掋€?

**Q锛氱鍚嶈兘闃叉鎻掍欢琚鏀瑰悧锛?*
鑳解€斺€?*鏀逛簡鍖呭唴瀹圭鍚嶅氨瀵逛笉涓?*銆備絾**涓嶈兘闃叉鎭舵剰鎻掍欢**锛堝畠鏈潵灏辨槸鎭舵剰鐨勶紝
绛惧悕鍙瘉鏄?鏄皝鎻愪氦鐨?锛夈€?

## 12. 闂簮

JS/Python 婧愮爜鏀捐繘鍖呭氨鑳界湅銆傜湡姝ｇ殑淇濇姢鍙湁缂栬瘧鎴愪簩杩涘埗锛?

```toml
closed_source = true
exec = ["app/weather.exe"]
```

`closed_source` 鍙槸鏍囪锛學ebUI 浼氭樉绀恒€岄棴婧愩€嶆爣绛俱€傝瑙?[ANZU.md](./ANZU.md) 绗?6 鑺傘€?

---

## 13. 鍙嶆ā寮?

| 鍙嶆ā寮?| 鍚庢灉 | 姝ｇ‘鍋氭硶 |
|---|---|---|
| 鍦?handler 閲屼笅杞藉ぇ鏂囦欢 | 瓒呮椂 | 鍏堝洖鎵э紝鍚庡彴浠诲姟 |
| 鐢?`console.log` | 鍗忚宕?| `host.log` |
| 鐘舵€佸啓杩?`app/` | 鍗囩骇涓㈠け | `data/` 鎴?`host.storage` |
| 涓€涓彃浠舵敞鍐?20 鏉″懡浠?| help 鍒峰睆 | 鐢ㄥ瓙鍛戒护 |
| 鎵€鏈夋彃浠堕兘瑕?`onebot.admin` | 涓€鐮村叏鐮?| 鏈€灏忔潈闄?|
| 鎹曡幏寮傚父鍚庨潤榛?| 鐢ㄦ埛绛変笉鍒板洖澶?| 鎵撴棩蹇?+ 鎻愮ず |
| `usage` 閲屽啓 `/` | 閰嶄簡鍓嶇紑灏辨案杩滀笉瑙﹀彂 | 浜ょ粰妗嗘灦鍔狅紝鍔犺浇鏃朵細鑷姩鍓?|
| `require_prefix = false` 鍗翠笉閰?`allow_users` | 闄岀敓浜鸿兘鎺у鐢?| 鏈夊壇浣滅敤灏遍厤鐧藉悕鍗?|
| 鑷繁寤烘枃浠跺瓨鐘舵€?| 璺緞涔便€佸浠芥紡 | `host.storage` |
| 鎺ㄩ€佹椂浼?`account: 'main'` | 澶氳处鍙锋垨鏀瑰悕灏卞潖 | 涓嶄紶锛屾鏋剁敤榛樿璐﹀彿 |
| 甯﹀師鐢熸ā鍧楀嵈涓嶅啓 `platform` | 鎹㈢郴缁熷惎鍔ㄥ穿 | `[runtime] platform = "..."` |
| 鐣岄潰鏂囨鍐欒嫳鏂?| 缇ゅ弸鐪嬩笉鎳?| 缁欎汉鐪嬬殑鐢ㄤ腑鏂囷紝鏍囪瘑绗︾敤鑻辨枃 |
| 鍒楄〃杈撳叆鍙敮鎸侀€楀彿銆佷笉鏀寔 `|` | 鐢ㄦ埛鎸夋墜鍐岃緭鍏ヤ細鍧?| 蹇呴』鍏煎 `|`锛屽叾瀹冨垎闅旂闅忔剰 |
| 鐢?`require_prefix = false` 鑷繁瑙ｆ瀽鑷劧璇█ | 姝ｅ垯瑕嗙洊涓嶅叏 | 浜ょ粰 AI 宸ュ叿 |
| 鎻掍欢閲岃鍒汉鐨勯厤缃枃浠?| 鑰﹀悎銆佸鏄撳潖 | `host.sharedGet` 鎴栬兘鍔涜皟鐢?|

---

## 14. 鑷祴娓呭崟

### 14.1 鎵撳寘鍓?

- [ ] `manifest.toml` 鍜?`app/` 榻愬叏
- [ ] 瑁呰繘 `plugins/` 鍚?WebUI 鐘舵€佹槸銆屾湭鍚敤銆?
- [ ] 鍚敤鍚庢棩蹇楀嚭鐜般€屾彃浠跺凡灏辩华銆?
- [ ] `/help` 鑳界湅鍒板畠锛堟垨鏄庣‘ hidden锛?
- [ ] 鍛戒护鑳借Е鍙戙€佽兘姝ｅ父鍥炲
- [ ] 璁剧疆椤佃兘鎵撳紑銆佽兘淇濆瓨銆佹敼鍔ㄧ珛鍗崇敓鏁?
- [ ] 鍒犻櫎鎻掍欢鍚庢纭仠姝?
- [ ] 閲嶅惎鍚庣姸鎬佸拰鏁版嵁閮藉湪
- [ ] stdout 娌℃湁涔辫緭鍑?

### 14.2 鍛戒护涓庤Е鍙?

- [ ] `usage` **涓嶅甫鍓嶇紑**锛堝啓浜嗕篃浼氳鑷姩鍓ワ紝浣嗗埆渚濊禆锛?
- [ ] 鍥哄畾瀛愬懡浠ゆ媶鎴愬鏉?`[[commands]]`锛岃嚜鐢卞弬鏁扮敤涓€鏉?
- [ ] `require_prefix` / `require_mention` 鎯虫竻浜嗕笅闄愯涔?
- [ ] `require_prefix = false` 鐨勬彃浠讹紝`handle_message` 绗竴琛屽氨鍋氬揩閫熷垽鏂?
- [ ] 甯﹀墠缂€鍜屼笉甯﹀墠缂€閮芥祴杩?
- [ ] 缇ら噷 @ 鍜屼笉 @ 閮芥祴杩?

### 14.3 鏉冮檺

- [ ] 鏈夊壇浣滅敤鐨勬搷浣滈厤浜?`allow_users`
- [ ] 闄岀敓浜鸿Е鍙戞椂鏄?*闈欓粯鎷掔粷**锛堜笉鍥炶瘽銆佷笉鏆撮湶瑙勫垯锛?
- [ ] 鎷掔粷鏈夋棩蹇楋紙`host.log('info', ...)`锛夛紝浣嗕笉缁欑敤鎴风湅
- [ ] 鏈嶅姟鎻掍欢锛坙lm/sqlite锛変笉闇€瑕佸懡浠ゆ潈闄愶紝纭娌¤璇厤

### 14.4 鏁版嵁涓庝緷璧?

- [ ] 鐘舵€佸瓨 `host.storage` 鎴?`data/`锛屼笉鍐?`app/`
- [ ] 瀹氭椂鑷繁鐢?`setInterval` / `setTimeout`
- [ ] 鎺ㄩ€佷笉浼?`account`锛堜氦缁欐鏋讹級
- [ ] 甯﹀師鐢熸ā鍧楃殑鍖呭啓浜?`platform`
- [ ] 鍖呴噷娌℃湁 `node_modules/.cache`銆佹祴璇曟枃浠躲€乣.git`

### 14.5 鐣岄潰

- [ ] 鎻掍欢鍚嶇О銆佹弿杩般€佽缃」鏍囩鏄?*涓枃**
- [ ] 鎸囦护璇存槑璇诲緱鎳傦紙缇ゅ弸瑙嗚锛?
- [ ] 鍒楄〃绫昏緭鍏ュ繀椤绘敮鎸?`|` 鍒嗛殧锛堥€楀彿绛夊叾瀹冨垎闅旂鍙吋瀹癸級
- [ ] 閿欒鎻愮ず璇淬€屾€庝箞鍔炪€嶏紝涓嶆槸鍙銆岄敊浜嗐€?
- [ ] 闈㈡澘閲岀殑鎸夐挳鐐逛簡鏈夊弽棣堬紙鎴愬姛/澶辫触閮芥彁绀猴級

### 14.6 AI 鐩稿叧锛堝鏋滄彃浠舵彁渚涘伐鍏凤級

- [ ] `[[tools]]` 鐨?description 璇存竻銆岀敤鎴烽棶浠€涔堟椂璋冪敤銆?
- [ ] 宸ュ叿鍙傛暟鏈夌被鍨嬪拰璇存槑
- [ ] 宸ュ叿澶辫触鏃惰繑鍥?`{ ok: false, error }`锛屼笉鎶涘紓甯?
- [ ] 宸ュ叿涓嶄緷璧栦細璇濆鐨勪笢瑗匡紙AI 鍙兘鍦ㄤ换鎰忎細璇濊皟鐢級
- [ ] 鏈夊壇浣滅敤锛燂紙鍏崇伅銆佸彂娑堟伅锛夆啋 纭 `CallTool` 鐨勬潈闄愬凡鐢熸晥

## 15. 瀹屾暣绀轰緥

浠撳簱閲?`dist/echo` 鍜?`dist/weather` 鏄彲鐩存帴鎵撳寘鐨勬簮鐩綍锛?

- `dist/echo/` 鈥斺€?鏈€灏忔彃浠讹紙鍛戒护 + 瀛樺偍锛?
- `dist/weather/` 鈥斺€?鍛戒护 + 宸ュ叿 + 璁剧疆椤?

