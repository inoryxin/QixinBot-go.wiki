> 来源：主仓库 `API.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 鎺ュ彛璇存槑

<!-- TOC-BEGIN -->
**鐩綍**

- [0. 鍏煎鎬ф壙璇篯(#0-鍏煎鎬ф壙璇?
- [1. 绾﹀畾](#1-绾﹀畾)
- [2. 瀹夸富 鈫?鎻掍欢](#2-瀹夸富--鎻掍欢)
- [3. 鎻掍欢 鈫?瀹夸富](#3-鎻掍欢--瀹夸富)
- [4. 鏁版嵁缁撴瀯](#4-鏁版嵁缁撴瀯)
- [5. HTTP 鎺ュ彛](#5-http-鎺ュ彛)
- [6. 閿欒鐮乚(#6-閿欒鐮?
- [7. 鏉冮檺妫€鏌ョ偣](#7-鏉冮檺妫€鏌ョ偣)
- [闄勶細[cooldown] 閰嶇疆](#闄刢ooldown-閰嶇疆)
- [闄勶細[timeouts] 閰嶇疆](#闄則imeouts-閰嶇疆)
- [闄勶細[[capability]] 鐨?max_concurrent](#闄刢apability-鐨?max_concurrent)
- [闄勶細load_order 鍔犺浇椤哄簭](#闄刲oad_order-鍔犺浇椤哄簭)

<!-- TOC-END -->


- 鐗堟湰锛?.0
- 鏃ユ湡锛?026-10-24
- 鍏宠仈锛歔PROTOCOL.md](./PROTOCOL.md)锛堜紶杈撶粏鑺傦級銆乕PLUGIN.md](./PLUGIN.md)锛堟彃浠惰鑼冿級

鏈枃鍒楀嚭**褰撳墠瀹炵幇**鐨勫叏閮ㄦ帴鍙ｃ€傛爣 鈴?鐨勬槸鍗忚閲岀暀浜嗕絾瀹夸富杩樻病鎺ャ€?

---

## 0. 鍏煎鎬ф壙璇?

**杩欎竴鑺傛槸缁欐彃浠朵綔鑰呯殑鍚堝悓**锛氫粈涔堣兘渚濊禆锛屼粈涔堥殢鏃朵細鍙樸€?

### 鐗堟湰鍙锋€庝箞璇?

`manifest.toml` 鐨?`apiVersion = "1.x"`锛?

| 瀛楁 | 鍚箟 |
|---|---|
| 涓荤増鏈紙`1`锛?| **涓嶅吋瀹?*鏃舵墠鍔犮€傛鏋跺姞杞芥椂浼氭嫆缁濅富鐗堟湰涓嶅尮閰嶇殑鎻掍欢 |
| 娆＄増鏈紙`x`锛?| 妗嗘灦**鍙涓嶆敼**銆傛棫鎻掍欢鍦ㄦ柊妗嗘灦涓婂繀椤昏繕鑳借窇 |

**浣犲啓 `1.x` 鎴?`1.0` 閮借**鈥斺€旀鏋跺彧姣旇緝涓荤増鏈€?

```toml
apiVersion = "1.x"   # 鎺ㄨ崘锛氭帴鍙?1.0 ~ 1.99 鐨勬墍鏈夋鏋?
apiVersion = "2.x"   # 涓荤増鏈?2 鐨勬鏋舵墠浼氬姞杞?
```

### 鍝簺鏄ǔ瀹?API锛堝彲浠ヤ緷璧栵級

| 绫诲埆 | 绋冲畾鎬?| 璇存槑 |
|---|---|---|
| `plugin.initialize` / `handle_message` / `handle_event` / `call_tool` / `get_settings` / `set_settings` / `shutdown` | **绋冲畾** | 绛惧悕涓嶄細鍙橈紝鍙細鍔犲彲閫夊弬鏁?|
| `host.reply` / `send_message` / `call_capability` / `call_tool` / `storage_*` / `shared_*` / `log` | **绋冲畾** | 鍚屼笂 |
| manifest 鐨?`id` / `name` / `version` / `apiVersion` / `exec` / `[[commands]]` / `[[settings]]` / `[[tools]]` / `[[requires]]` / `[runtime]` / `[access]` | **绋冲畾** | 鍙細鍔犳柊瀛楁锛屼笉鏀硅涔?|
| 娑堟伅娈垫牸寮忥紙`{type, data}`锛?| **绋冲畾** | OneBot 11 鐨勬爣鍑嗭紝涓嶄細鍔?|
| `.anzu` 鍖呯粨鏋?| **绋冲畾** | `manifest.toml` + `app/` + `deps/` + `assets/` + `web/` |
| HTTP API锛坄/api/*`锛?| **娆¤** | 鍐呴儴鎺ュ彛锛屽彲鑳介殢鐗堟湰鍙橈紱鎻掍欢涓嶈渚濊禆 |

### 鍝簺浼氬彉锛堝埆渚濊禆锛?

| 涓滆タ | 椋庨櫓 |
|---|---|
| 鏃ュ織鏍煎紡 | 闅忔椂鏀硅繘锛屾彃浠跺埆瑙ｆ瀽鑷繁鐨?`host.log` 杈撳嚭 |
| `POST /api/chat/inject` 鐨?`image` 鍙傛暟 | 浼?http(s) 鍥剧墖鍦板潃锛屽彲浠ュ彧鍙戝浘锛坱ext 鐣欑┖锛?|
| `POST /api/runtime` (kind=node\|python, path) | 鎸囧畾瑙ｉ噴鍣ㄧ粷瀵硅矾寰勶紱鐣欑┖鎭㈠鑷姩鎺㈡祴锛涘啓 data/runtime.json |
| `plugin.observe_message` | 澹版槑 `observe = true` 鍚庯紝姣忔潯娑堟伅閮戒細鎶勪竴浠斤紱杩斿洖鍊煎拷鐣?|
| `GET /api/trusted-keys` | 杩斿洖 `{keys:[{key,fingerprint,source}], allow_unsigned}`锛沗source` = `official` / `config` / `added` |
| `POST /api/trusted-keys` | 琛ㄥ崟 `key=`锛岀珛鍒荤敓鏁堬紙钀界洏 `data/trusted-keys.json`锛?|
| `POST /api/trusted-keys/delete` | 琛ㄥ崟 `key=`锛屽彧鑳藉垹鐑姞鐨勶紙config 閲岀殑浼氭姤閿欐彁绀烘敼鏂囦欢锛?|
| 鎻掍欢涓婁紶 | `POST /api/plugins/upload` **璧扮鍚嶆牎楠?*锛堝拰鎶曟斁鍖哄畨瑁呭悓涓€濂楅€昏緫锛?|
| `host.log` 鐨勭骇鍒?| 鏀寔 `debug/info/warn/error`锛屾槧灏勫埌妗嗘灦鏃ュ織绾у埆锛沗fields` 涓虹┖涓嶈緭鍑?|
| 鍐呴儴閿欒娑堟伅鏂囨湰 | 鍙繚璇侀敊璇爜绋冲畾锛宍message` 鍙兘鏀规帾杈?|
| `install.json` 鐨勫瓧娈?| 妗嗘灦鍐呴儴鐢ㄧ殑锛屾彃浠惰瀹冮殢鏃跺彲鑳藉潖 |
| WebUI 鐨?HTML 缁撴瀯 | 浼氳鏀圭増锛屽埆鍐欒剼鏈姄椤甸潰 |
| 妗嗘灦鍐呴儴鐨?Go 鍖呰矾寰?| 鍙互涓嶆墦鎷涘懠灏遍噸鏋?|

### 妗嗘灦鎵胯鐨勪簨

**娆＄増鏈崌绾ф椂**锛?

1. 鉁?鏃ф彃浠?*涓嶇敤鏀?*灏辫兘鍔犺浇
2. 鉁?宸叉湁鐨?`host.*` 鏂规硶**涓嶄細鍒?*
3. 鉁?宸叉湁鐨?manifest 瀛楁**璇箟涓嶅彉**
4. 鉁?娑堟伅娈垫牸寮?*涓嶆敼**
5. 鈿狅笍 鍙兘**鏂板**瀛楁/鏂规硶锛堜綘瑕佹槸涓嶈锛屽拷鐣ュ氨琛岋級

**鐪熺殑闇€瑕佺牬鍧忔椂**锛?

- 鍗囦富鐗堟湰锛坄1.x` 鈫?`2.x`锛?
- 鍦?`REQUIREMENTS.md` 閲屽啓杩佺Щ璇存槑
- 鏃ф彃浠跺湪 2.x 涓婁細**鏄庣‘鎶ラ敊**锛?杩欎釜鎻掍欢瑕佹眰 apiVersion 1.x锛屽綋鍓嶆鏋舵槸 2.x"锛夛紝鑰屼笉鏄潤榛樺潖鎺?

### 鎻掍欢璇ユ€庝箞鍋氬吋瀹?

```toml
apiVersion = "1.x"     # 鎺ュ彈鏁翠釜 1.x 绯诲垪
```

**鍒啓姝诲皬鐗堟湰**锛?

```toml
apiVersion = "1.3"     # 鉂?妗嗘灦鍗囧埌 1.4 灏卞彲鑳戒笉璁?
```

**鐢ㄨ兘鍔涘墠鍏堟鏌?*锛堣兘鍔涘彲鑳借鍗歌浇锛夛細

```js
const r = await host.capability('llm.chat', { messages })
if (!r?.ok) {
  // 鑳藉姏涓嶅彲鐢ㄦ椂鐨勯檷绾ц矾寰?
  await host.reply(chat, '褰撳墠娌￠厤 LLM锛屽厛鍥炰綘涓€鍙ワ細鏀跺埌')
  return { handled: true }
}
```

**鑳藉姏璋冪敤榛樿涓嶈嚜鍔ㄩ檷绾?*锛氳兘鍔涘彲鑳芥湁鍓綔鐢紙鍙戞秷鎭€佹墸娆俱€佹帶璁惧锛夛紝
澶辫触鐩存帴杩斿洖閿欒锛屼笉浼氭崲涓彁渚涜€呭啀鎵ц涓€閬嶃€?
manifest 閲屽０鏄?`retry = "always"` 鐨勮兘鍔涳紝瓒呮椂/涓嶅彲鐢?鍐呴儴閿欒鏃?
鎵嶄細鎸変紭鍏堢骇璇曚笅涓€涓彁渚涜€咃紱鍙傛暟閿欏拰鏉冮檺閿欐案杩滀笉閲嶈瘯锛堟崲璋侀兘涓€鏍凤級銆?
鎻愪緵鑰呮病杩愯鐨勪細鍏堟媺璧凤紝澶辫触灏辫烦鍒颁笅涓€涓€?

**`[[requires]]` 澹版槑渚濊禆**锛堟鏋跺姞杞芥椂浼氭鏌ワ紝缂轰簡缁欎綘 `missing_dependency` 鑰屼笉鏄穿婧冿級锛?

```toml
[[requires]]
kind = "plugin"
value = "llm"
```

### 鎴戠殑寤鸿

**鎻掍欢浣滆€?*锛?

1. `apiVersion` 鍐?`"1.x"`
2. 鐢?`[[requires]]` 澹版槑纭緷璧?
3. 璋冭兘鍔涙椂妫€鏌?`r.ok`
4. 鍒В鏋愭棩蹇椼€佸埆璇?`install.json`

**妗嗘灦缁存姢鑰咃紙鎴戯級**锛?

1. 浠讳綍 `host.*` 鐨勭鍚嶆敼鍔ㄩ兘绠?*鐮村潖鎬у彉鏇?*
2. 鍒犲瓧娈?= 鍗囦富鐗堟湰
3. 鍔犲瓧娈?= 娆＄増鏈紝浣?*瑕佹湁榛樿鍊?*锛岃€佹彃浠朵笉鍐欎篃鑳借窇

---

## 1. 绾﹀畾

| 椤?| 瑙勫垯 |
|---|---|
| 缂栫爜 | UTF-8锛屼竴琛屼竴涓?JSON锛圢DJSON锛?|
| 琛屼笂闄?| 16 MiB锛涜秴闀挎暣琛屼涪寮冨苟璁?warn锛?*涓嶆柇杩?*锛?|
| id | 瀹夸富鍙戣捣鐨勫甫 `h-`锛屾彃浠跺彂璧风殑甯?`p-` |
| 瓒呮椂 | 蹇冭烦 3s / 宸ュ叿 8s / 浜嬩欢 10s / 娑堟伅 30s |
| stdout | **鍙兘璧板崗璁?*锛屾棩蹇椾竴寰?stderr |

---

## 2. 瀹夸富 鈫?鎻掍欢

### 2.1 `plugin.initialize`

鎻℃墜銆傛彃浠跺繀椤昏繑鍥?`api_version`锛屽涓绘牎楠屼富鐗堟湰銆?

```json
// 鍙傛暟
{
  "plugin_id": "weather",
  "api_version": "1.0",
  "host_version": "0.1.0",
  "data_dir": "C:\\qqbot\\data\\plugins\\weather\\data",
  "settings": { "unit": "celsius" }
}

// 杩斿洖
{ "api_version": "1.0" }
```

`settings` 鏄?*宸插悎骞堕粯璁ゅ€?*鐨勯厤缃紝鎻掍欢绗竴娆℃嬁閰嶇疆灏辫杩欓噷銆?

### 2.2 `plugin.handle_message`

```json
// 鍙傛暟
{ "session": { ... } }

// 杩斿洖
{ "handled": true }
```

- `true`锛氭秷鎭綊鎴戯紝鍋滄鍒嗗彂缁欏悗缁彃浠?
- `false`锛氫笉鎺ョ锛岀户缁棶涓嬩竴涓?
- 鎶涢敊锛氬涓昏鏃ュ織骞剁户缁笅涓€涓?

鍥炲**涓嶉€氳繃杩斿洖鍊?*锛岀敤 `host.reply`锛堣 3.1锛夈€?

### 2.3 `plugin.handle_event`

閫氱煡 / 璇锋眰 / 鍏冧簨浠躲€?

```json
// 鍙傛暟
{
  "event": {
    "account": "main",
    "post_type": "notice",
    "notice_type": "group_increase",
    "sub_type": "approve",
    "self_id": 1102679600,
    "user_id": 2849446053,
    "group_id": 123456,
    "operator_id": 0,
    "time": 1761200000,
    "raw": { }
  }
}

// 杩斿洖
{}
```

杩斿洖鍊艰蹇界暐锛屾彃浠跺彲浠ュ湪杩欓噷鍋氬壇浣滅敤锛堝彂娆㈣繋璇瓑锛夈€?

### 2.4 `plugin.list_tools`

鈴?瀹夸富鐩墠浠?manifest 璇诲伐鍏凤紝涓嶈皟杩欎釜鏂规硶銆備繚鐣欑粰"杩愯鏃跺姩鎬佹敞鍐屽伐鍏?銆?

```json
// 杩斿洖
{ "tools": [ { "name": "weather_query", "description": "...", "parameters": {} } ] }
```

### 2.5 `plugin.call_tool`

```json
// 鍙傛暟
{
  "name": "weather_query",
  "args": { "city": "鍖椾含" },
  "session": { ... }        // 鍙兘涓?null锛堟潵鑷?WebUI 鎴栨彃浠朵簰璋冿級
}

// 杩斿洖锛堜笁閫変竴锛?
{ "ok": true,  "data": { "text": "鍖椾含 22掳C 鏅? } }
{ "ok": false, "error": "鍩庡競涓嶅瓨鍦?, "retryable": false }
{ "ok": false, "error": "涓婃父瓒呮椂", "retryable": true }
```

宸ュ叿瓒呮椂 8 绉掋€?*涓嶈鎶涘紓甯?*锛屽け璐ヤ篃杩斿洖 `{ok:false}`銆?

### 2.6 `plugin.get_settings` 鈴?/ `plugin.set_settings`

`get_settings` 瀹夸富鐩墠涓嶈皟鐢紙閰嶇疆鐢卞涓讳粠 `settings.json` 璇伙級銆備繚鐣欑粰"鎻掍欢鑷姤閰嶇疆"鐨勫満鏅€?

```json
// get_settings 杩斿洖锛堟湭浣跨敤锛?
{ "values": { "unit": "celsius" } }

// set_settings 鍙傛暟锛堝涓讳富鍔ㄦ帹锛?
{ "values": { "unit": "fahrenheit" } }
// 杩斿洖
{ "ok": true }
```

瀹夸富淇濆瓨璁剧疆鍚庝細鎺?`set_settings`锛屾彃浠舵洿鏂板唴瀛橀噷鐨勫€煎嵆鍙€?

### 2.7 `plugin.ping` / `plugin.shutdown`

```json
// ping
{ }  鈫? { "pong": true }

// shutdown
{ "reason": "host_shutdown" }  鈫? { }
```

`shutdown` 鍚庡涓诲叧 stdin锛?0 绉掍笉閫€鍒?SIGTERM銆?

---

## 3. 鎻掍欢 鈫?瀹夸富

### 3.1 `host.reply`

鍥炲褰撳墠浼氳瘽銆?*鏄惁寮曠敤鐢辨彃浠跺喅瀹?*锛氫紶 `reply_to` 灏卞紩鐢ㄣ€?

```json
{
  "chat": { "account": "main", "chat_type": "group", "chat_id": 123456 },
  "segments": [ { "type": "text", "data": { "text": "鏀跺埌" } } ],
  "reply_to": 0
}

// 杩斿洖
{ "message_id": 10086 }
```

`segments` 涔熸帴鍙楃函瀛楃涓茬畝鍐欍€?

### 3.2 `host.send_message`

鍙戝埌浠绘剰浼氳瘽銆傚弬鏁板悓涓婏紙涓嶇敤 `reply_to`锛夈€傞渶瑕?`send` 鏉冮檺銆?

閰嶇疆浜?`[send] allow_groups` 鏃讹紝鐩爣缇ゅ繀椤诲湪鍒楄〃閲岋紝鍚﹀垯杩斿洖 `-32000 permission_denied`銆?

```json
// 杩斿洖
{ "message_id": 10086 }
```

### 3.3 `host.call_onebot`

鐩撮€氬崗璁 action銆?*鍗忚灞備笉鏋氫妇鎺ュ彛**锛屾寜绾у埆鏀捐銆?

```json
{
  "action": "set_group_ban",
  "params": { "group_id": 123, "user_id": 456, "duration": 600 }
}

// 杩斿洖
{ "data": { } }
```

| 绾у埆 | 渚嬪瓙 | 闇€瑕佺殑澹版槑 |
|---|---|---|
| read | `get_group_list` | 鏃?|
| write | `send_group_msg` | `permissions = ["onebot.write"]` |
| admin | `set_group_ban` | `onebot.admin` |

**鍙戞秷鎭被 action 棰濆鍙?`send.allow_groups` 鐧藉悕鍗曠害鏉?*鈥斺€?
鍜?`host.reply` 鍚屼竴鏉″嚭鍙ｈ鐭┿€傛兂涓嶅彈闄愬湴鍙戠兢娑堟伅锛熺敤 `host.reply`锛堣蛋褰撳墠浼氳瘽锛夈€?
| dangerous | `get_cookies` | `onebot.dangerous`锛堥粯璁ょ锛?|

鏈０鏄庤繑鍥?`-32000 permission_denied`銆?

### 3.4 `host.call_capability`

鎻掍欢浜掕皟銆?*鍙帴鍙?`provides` 閲屽０鏄庤繃鐨勮兘鍔涘悕**锛屼笉鏄伐鍏峰悕銆?
鎻愪緵鑰呭鏋滃０鏄庝簡 `[[capability]]` 鐨勫弬鏁?schema锛岃皟鐢ㄥ墠浼氭牎楠屻€?

```json
{
  "name": "weather_query",
  "args": { "city": "鍖椾含" }
}

// 杩斿洖
{ "result": { "ok": true, "data": { ... } } }
```

杩斿洖鐨?`result` 鏄彁渚涜€呯殑鍘熷杩斿洖锛氭彃浠舵彁渚涜€呭氨鏄畠 `plugin.call_tool`
鐨勮繑鍥烇紙`{ok, data, error}`锛夛紝鍐呯疆 `db.sqlite` 鏄?`{ok, data}`銆?
鎵句笉鍒版彁渚涜€呰繑鍥?`-32002 unavailable`銆?

**娉ㄦ剰**锛氳兘鍔涜皟鐢ㄤ笉鍋氳皟鐢ㄨ€呮潈闄愭牎楠岋紙`uses` 鍙湪鍔犺浇鏃舵鏌ワ紝瑙?搂7锛夛紱
鎻愪緵鑰呭０鏄庝簡鍙傛暟 schema 鏃讹紝鏈煡鍙傛暟浼氳鎷掔粷銆?

### 3.5 `host.check_permission`

闂涓伙細杩欎釜浼氳瘽鑳戒笉鑳界敤鏌愪釜鎻掍欢銆侫I 璋冨伐鍏峰墠鐢ㄣ€?

```json
{
  "plugin": "weather",
  "session": { "account": "main", "chat_type": "group", "chat_id": 123456, "user_id": 2849446053, "role": "member" }
}

// 杩斿洖
{ "allowed": true }
```

> 瀹夸富鍦?`CallTool` 閲屼篃浼氳嚜鍔ㄥ仛鍚屾牱鍒ゅ畾锛屾彃浠跺繕浜嗘煡涔熺粫涓嶈繃鍘汇€?

### 3.6 `host.list_access`

鎷挎墍鏈夋彃浠剁殑鏉冮檺閰嶇疆銆?

```json
// 杩斿洖
{
  "access": {
    "weather": { "allow_users": [], "allow_groups": [], "require_prefix": true, "require_mention": false },
    "echo":    { ... }
  }
}
```

### 3.6b `host.shared_*`

妗嗘灦鎵樼鐨勮法鎻掍欢鏁版嵁銆傚彧鏈夊０鏄庤€呰兘鍐欍€?

```json
// host.shared_list
{ }  鈫? { "items": [ { "key": "ai.persona", "owner": "ai-chat", "description": "褰撳墠浜鸿", "value": "灏忛哺楸? } ] }

// host.shared_get
{ "key": "ai.persona" }  鈫? { "found": true, "value": "灏忛哺楸? }

// host.shared_set锛堝彧鑳藉啓鑷繁澹版槑鐨?key锛?
{ "key": "ai.persona", "value": "鍌插▏" }  鈫? { "ok": true }
```

### 3.7 `host.list_tools`

鎷?*杩欎釜浼氳瘽鑳界敤**鐨勫伐鍏枫€侫I 鎻掍欢鍦ㄦ嫾 tools 鍒楄〃鏃剁敤锛岄伩鍏嶆妸鐢ㄦ埛鏃犳潈鐢ㄧ殑宸ュ叿鏆撮湶缁欐ā鍨嬨€?

```json
// 鍙傛暟锛坰ession 浼?null 灏辨槸鍏ㄩ儴锛?
{ "session": { "account": "main", "chat_type": "group", "chat_id": 123456, "user_id": 2849446053 } }

// 杩斿洖
{ "tools": [ { "name": "weather_query", "plugin": "weather", "description": "...", "parameters": {} } ] }
```

杩囨护渚濇嵁鏄伐鍏锋墍灞炴彃浠剁殑鏉冮檺锛堝悓 `host.check_permission`锛夈€?

### 3.7b `host.call_tool`

璋冨埆鐨勬彃浠跺０鏄庣殑 `[[tools]]`锛?*宸ュ叿锛屼笉鏄兘鍔?*锛夈€傚甫 `session` 鏃跺涓绘寜
宸ュ叿鎵€灞炴彃浠剁殑鏉冮檺杩囨护锛涗笉甯?session 涓斿鏂规彃浠堕厤浜嗚闂檺鍒跺氨鐩存帴鎷掔粷銆?

```json
{
  "name": "weather_query",
  "args": { "city": "鍖椾含" },
  "session": { "account": "main", "chat_type": "group", "chat_id": 123456, "user_id": 2849446053, "call_token": "..." }
}

// 杩斿洖
{ "result": { "ok": true, "data": { ... } } }
```

8 绉掕秴鏃讹紱`session.call_token`锛坄handle_message` 鍏ュ弬閲屽甫鐨勶級鍙崲鍒板彲淇′細璇濓紱
缁撴灉瓒呰繃 32KB 浼氳鎴柇銆?

### 3.8 `host.storage_*`

鎻掍欢绉佹湁 KV锛屽瓨鍦?`<data_dir>/storage.json`銆?

```json
// host.storage_get
{ "key": "count:20000" }        鈫? { "value": 3 }   // 涓嶅瓨鍦ㄦ椂 value 涓?null

// host.storage_set
{ "key": "count:20000", "value": 3 }  鈫? { }

// host.storage_delete
{ "key": "count:20000" }        鈫? { }

// host.storage_list
{ "prefix": "count:" }          鈫? { "keys": ["count:20000"] }
```

### 3.9 `host.log`

notification锛屾棤 id锛屾棤杩斿洖銆傚涓昏嚜鍔ㄥ姞 `plugin=<id>`銆?

```json
{ "level": "info", "message": "鏌ヨ鎴愬姛", "fields": { "ms": 120 } }
```

---

## 4. 鏁版嵁缁撴瀯

### 4.1 Session

| 瀛楁 | 绫诲瀷 | 璇存槑 |
|---|---|---|
| `account` | string | 璐﹀彿 id |
| `chat_type` | `group` / `private` | |
| `chat_id` | int64 | 缇ゅ彿鎴?QQ 鍙?|
| `user_id` | int64 | 鍙戦€佽€?|
| `message_id` | int64 | 鐢ㄤ簬 `reply_to` |
| `self_id` | int64 | 鏈哄櫒浜鸿嚜宸?|
| `nickname` | string | 缇ゅ悕鐗囦紭鍏?|
| `role` | `owner` / `admin` / `member` | 绉佽亰涓虹┖ |
| `text` | string | **宸插幓鎺夊懡浠ゅ墠缂€** |
| `raw_text` | string | 鍘熸枃 |
| `has_prefix` | bool | |
| `prefix` | string | |
| `mentioned` | bool | 鏄惁 @ 浜嗘満鍣ㄤ汉 |
| `segments` | Segment[] | OneBot 鍘熷娑堟伅娈?|
| `ts` | int64 | Unix 绉?|
| `reply_id` | int64 | 琚紩鐢ㄦ秷鎭殑 ID锛堟秷鎭甫 reply 娈典笖娈甸噷甯?id 鏃舵墠鏈夛紝鍚﹀垯鐪佺暐锛?|
| `reply` | object | 寮曠敤鍐呭 `{user_id, nickname, text, segments}`锛涘涓荤敤 get_msg 灏藉姏瑙ｆ瀽锛屾嬁涓嶅埌鏃?*瀛楁鏁翠釜鐪佺暐**锛圝S 閲屾槸 undefined锛屼笉鏄?null锛?|

**寮曠敤/鍥炲**锛氱敤鎴峰湪缇ら噷鍥炲鏌愭潯娑堟伅鍐嶈璇濇椂锛宍reply_id` 閫氬父鍙В鏋?
锛坮eply 娈垫病甯?id 鐨勬瀬灏戞暟瀹炵幇闄ゅ锛夛紝`reply` 鏄涓昏嚜鍔ㄨ皟 `get_msg`
鎹㈠洖鐨勮寮曠敤鍐呭锛圓I 鎻掍欢鐩存帴璇?`session.reply?.text` 灏辩煡閬?
"浠栧湪鍥炲鍝彞璇?锛夈€傛嬁涓嶅埌鏃讹紙鍗忚绔笉鏀寔 get_msg銆佹秷鎭凡鎾ら攢銆?
杩斿洖鍐呭涓虹┖锛夊瓧娈垫暣涓渷鐣モ€斺€斿垽鏂敤 `if (session.reply)` 鍗冲彲銆?

### 4.2 Segment

OneBot 11 鍘熺敓鏍煎紡锛屼笉閲嶆柊鍙戞槑锛?

```json
{ "type": "text", "data": { "text": "浣犲ソ" } }
{ "type": "at", "data": { "qq": "1102679600" } }
{ "type": "image", "data": { "file": "https://..." } }
{ "type": "reply", "data": { "id": "10086" } }
```

### 4.3 Tool

```json
{
  "name": "weather_query",
  "description": "鏌ヨ鍩庡競澶╂皵銆傜敤鎴烽棶澶╂皵鏃惰皟鐢ㄣ€?,
  "parameters": {
    "type": "object",
    "properties": { "city": { "type": "string" } },
    "required": ["city"]
  }
}
```

### 4.4 SettingSpec

```json
{
  "key": "count",
  "label": "鏁伴噺",
  "type": "number",
  "default": 5,
  "min": 0,
  "max": 100,
  "options": ["a", "b"]
}
```

`type` 鈭?`string | text | textarea | password | number | bool | boolean | select | path`銆?

`text` / `textarea` 娓叉煋鎴愬琛屾枃鏈锛涘€间粛鐒舵槸 string銆?

---

## 5. HTTP 鎺ュ彛

鍏ㄩ儴闇€瑕佺櫥褰曪紙cookie `qb_session`锛夈€傛彃浠惰缃〉涔熺敤杩欎簺銆?

### 5.1 椤甸潰

| 璺緞 | 璇存槑 |
|---|---|
| `/login` `POST /login` | 鐧诲綍 |
| `/logout` | 閫€鍑?|
| `/overview` | 姒傝 |
| `/connect` | 杩炴帴璁剧疆 |
| `/permissions` | 鍛戒护鏉冮檺 |
| `/plugins` | 鎻掍欢绠＄悊 |
| `/cohost` | cohost 姹犵鐞嗭細鏂板缓/鍒犻櫎姹犮€佹墜鍔ㄥ垎閰嶆彃浠讹紱鍒嗛厤鍚庣珛鍗虫寜姹犻噸杞?|
| `/help-settings` | 鎸囦护鏄剧ず |
| `/tools` | 宸ュ叿 |
| `/logs` | 鏃ュ織 |
| `/audit` | 瀹¤ |
| `/chat` | 鑱婂ぉ锛堜汉宸ュ彂娑堟伅銆佺湅鏈€杩戞秷鎭級 |
| `/plugin/<id>/` | 鎻掍欢璇︽儏锛堣缃?+ 鎸囦护 + 鎵╁睍锛?|
| `/ui/qixin-form.js` | 閫氱敤琛ㄥ崟缁勪欢 |
| `/healthz` | 杩涚▼瀛樻椿妫€鏌ワ紙涓嶉渶瑕佺櫥褰曪級 |
| `/readyz` | 灏辩华鎺㈤拡锛堜笉闇€瑕佺櫥褰曪級锛氳处鍙疯繛鎺ャ€佹彃浠跺紓甯歌鏁帮紙涓嶅洖鎻掍欢鏄庣粏锛夛紱鏈氨缁繑鍥?503 |

### 5.2 鏁版嵁鎺ュ彛

| 鏂规硶 | 璺緞 | 璇存槑 |
|---|---|---|
| GET | `/api/overview` | 杩愯鏃堕暱銆佽处鍙枫€佹彃浠跺垪琛紙`plugins` 瀛楁锛夈€佸姛鑳芥暟 |
| GET | `/api/features` | 鍔熻兘娉ㄥ唽琛?|
| GET | `/api/tools` | 宸ュ叿鍒楄〃 |
| POST | `/api/tools/call` | 鎵嬪姩璋冪敤宸ュ叿锛坄name` + `args` JSON锛?|
| GET | `/api/capabilities` | 鑳藉姏鍙婂叾鎻愪緵鑰咃紙鎸変紭鍏堢骇锛?|
| GET | `/api/metrics` | 24h 鎸囨爣鏃堕棿搴忓垪锛? 鍒嗛挓涓€绐楋細娑堟伅/鍥炲/鎻掍欢寤惰繜/鍐呭瓨/闃熷垪娣卞害锛涘唴瀛樻€侊紝閲嶅惎娓呴浂锛?|
| POST | `/api/capabilities/call` | 鐩存帴璋冭兘鍔涳紙楠岃瘉瑕嗙洊鍏崇郴锛?|
| GET | `/api/chat/messages?after=N` | 澧為噺鎷夊彇鏈€杩戞秷鎭?|
| POST | `/api/chat/send` | 浠ユ満鍣ㄤ汉韬唤鍙戞秷鎭紙`chat_type`/`chat_id`/`text`锛?|
| POST | `/api/chat/inject` | **娴嬭瘯娉ㄥ叆**锛氫吉閫犱竴鏉℃敹鍒扮殑娑堟伅璧板畬鏁村垎鍙戯紝鎻掍欢鍥炲琚崟鑾枫€佷笉鐪熷彂鍒?QQ |
| GET | `/api/logs?after=N` | 澧為噺鏃ュ織 |
| GET | `/audit` | 瀹¤璁板綍锛堥〉闈紝鏃犵嫭绔?JSON 鎺ュ彛锛?|
| POST | `/api/plugins/upload` | 涓婁紶 `.anzu`锛坢ultipart锛?|
| POST | `/api/plugins/{id}/reload` | 閲嶈浇 |
| POST | `/api/plugins/{id}/enable` | 鍚敤 |
| POST | `/api/plugins/{id}/disable` | 绂佺敤 |
| POST | `/api/plugins/{id}/delete` | 鍒犻櫎锛堝寘 + 杩愯鍖猴級 |
| GET | `/api/cohost/pools` | 姹犮€佹垚鍛樸€丳ID/RSS銆佺啍鏂姸鎬?|
| POST | `/api/cohost/pools` | 鏂板缓姹狅紙`name` / `max_members`锛屼笂闄愰粯璁?12锛屾渶澶?64锛?|
| POST | `/api/cohost/pools/update` | 鏀瑰悕/鏀逛笂闄愶紙`id` / `name` / `max_members`锛涚缉瀹逛笉鑳戒綆浜庡綋鍓嶆垚鍛樻暟锛?|
| POST | `/api/cohost/pools/delete` | 鍒犻櫎绌烘睜锛坄id`锛?|
| POST | `/api/cohost/assign` | 鎻掍欢绉诲叆姹狅紙`plugin_id` / `pool_id`锛岀┖ = quarantine锛涚珛鍗抽噸杞藉苟鎸夋睜杩愯锛?|
| GET | `/api/plugin/{id}/settings` | 杩斿洖 `{schema, values}` |
| POST | `/api/plugin/{id}/settings` | 淇濆瓨骞舵帹缁欐彃浠?|
| POST | `/api/plugin/{id}/settings/restore` | 浠庤疆杞浠芥仮澶嶏紙`index` 0..3锛?|
| POST | `/api/connect` | 淇濆瓨杩炴帴閰嶇疆锛堥噸鍚敓鏁堬級 |
| POST | `/api/password` | 鏀规帶鍒跺彴鐧诲綍瀵嗙爜锛堝啓鍥?config.toml锛?|
| POST | `/api/permissions` | 淇濆瓨鎻掍欢绾ф潈闄?|
| POST | `/api/priority` | 淇濆瓨鎻掍欢鍒嗗彂浼樺厛绾э紙-100~100锛屽ぇ鐨勫厛澶勭悊锛?|
| POST | `/api/owner` | 淇濆瓨涓讳汉 QQ锛堟鏋剁骇鏈€楂樻潈闄愶紝绔嬪嵆鐢熸晥锛?|
| POST | `/api/help` | 淇濆瓨 /help 鏄剧ず閰嶇疆 |

### 5.3c `host.background`锛氶暱浠诲姟鍒牭娑堟伅

`handle_message` 榛樿鏈?30 绉掕秴鏃躲€?*闀夸换鍔★紙鐖彇銆丄I 鐢熸垚銆佹壒閲忔搷浣滐級搴旇璧峰悗鍙颁换鍔?*锛?
绔嬪埢鍥炴墽锛岃窇瀹屽啀鍙戠粨鏋溿€?

```js
async handle_message({ session }) {
  const text = (session.text ?? '').trim()
  if (text !== 'report') return { handled: false }

  host.background(session, '鐢熸垚鏃ユ姤', async () => {
    const data = await slowFetch()          // 鍙兘 60 绉?
    await host.reply(chatOf(session), data)
  })

  await host.reply(chatOf(session), '姝ｅ湪鐢熸垚锛屽ソ浜嗗彂浣?)
  return { handled: true }                   // 绔嬪埢杩斿洖
}
```

**妗嗘灦鍋氫粈涔?*锛?

| 璋冪敤 | 鍙傛暟 鈫?杩斿洖 | 浣滅敤 |
|---|---|---|
| `host.job_begin` | `{id, name, chat?}` 鈫?`{ok}` | 鐧昏浠诲姟锛沬d 鐢辨彃浠惰嚜宸辩敓鎴愬苟淇濊瘉鍞竴 |
| `host.job_end` | `{id, error?}` 鈫?`{ok}` | 鏍囪瀹屾垚/澶辫触锛涙湭鐭?id 闈欓粯蹇界暐 |

涓€鑸笉鐢ㄧ洿鎺ヨ皟锛歋DK 鐨?`host.background()` 宸茬粡鎶婁袱娆¤皟鐢ㄥ寘濂戒簡銆?

**鎺у埗鍙拌兘鐪嬪埌**锛?

```
鎻掍欢        浠诲姟        浼氳瘽            寮€濮?      鐘舵€?
my-plugin   鐢熸垚鏃ユ姤    group:123456    15:04:05   杩愯涓?
```

**闄愬埗**锛?

- **涓嶆椿杩囬噸鍚?*锛氭彃浠惰繘绋嬫浜嗭紝鍚庡彴浠诲姟涔熶竴璧锋病浜?
- **瑕佽法閲嶅惎鐨勪换鍔★細鎶婅繘搴?涓婃鏃堕棿瀛?`host.storage`**锛屽惎鍔ㄦ椂缁窇
- **鎻掍欢鍗歌浇鏃?*璁板綍琚竻鎺夛紙浠诲姟闅忚繘绋嬫秷澶憋級

**杩欐槸鏈夋剰鐨?*锛氬悗鍙颁换鍔℃椿鍦ㄦ彃浠惰繘绋嬮噷锛岃繘绋嬫病浜嗕换鍔″氨璇ユ病銆?
鐪熸闇€瑕佹寔涔呭寲鐨勪换鍔★紙姣忓ぉ鎺ㄦ棩鎶ャ€佸畾鏃舵鏌ヨ闃咃級鐢ㄦ彃浠跺唴 `setInterval`/`setTimeout`锛屽苟鎶婁笂娆℃墽琛屾椂闂村瓨 `host.storage`銆?

### 5.3a `host.ask`锛氱瓑鐢ㄦ埛涓嬩竴鏉℃秷鎭?

鍒嗘浜や簰锛堢粦瀹氳处鍙枫€佽缃悜瀵笺€佸皬娓告垙锛変笉鐢ㄨ嚜宸卞瓨鐘舵€侊細

```js
const chat = chatOf(session)   // 宸插寘鍚?user_id锛屽涓绘寜"璋佸洖绛?鎶曢€?

const name = await host.ask(chat, '璇疯緭鍏ヨ缁戝畾鐨勫悕瀛楋紙30 绉掑唴锛夛細', { timeout_sec: 30 })
if (!name) {
  await host.reply(chat, '瓒呮椂锛屽凡鍙栨秷')
  return { handled: true }
}
await host.reply(chat, `缁戝畾鎴愬姛锛?{name}`)
```

**璇锋眰**锛?

| 鍙傛暟 | 璇存槑 |
|---|---|
| `chat` | `{chat_type, chat_id, account?}`锛屽彂鎻愮ず璇敤 |
| `text` | 鎻愮ず璇紙绌哄垯涓嶅彂閫侊紝鍙瓑锛?|
| `user_id` | 绛夎皝鐨勬秷鎭紱`chatOf()` 鐨勮繑鍥炲€煎凡甯︿笂锛屽彧鏈夎嚜宸辨嫾 chat 鏃舵墠闇€瑕佹樉寮忎紶 |
| `timeout_sec` | 瓒呮椂绉掓暟锛岄粯璁?60 |

**杩斿洖**锛?

```json
{"text": "灏忔槑", "answered": true}
```

**瓒呮椂杩斿洖 `{"text": "", "answered": false}`**鈥斺€斾笉鎶ラ敊锛屾彃浠舵寜"娌″洖绛?澶勭悊銆?
锛堣蛋 SDK 鏃跺綊涓€鎴愬瓧绗︿覆锛歂ode `host.ask` / Python `host.ask` 瓒呮椂閮借繑鍥?`''`锛?
鐩磋繛鍗忚鎵嶇湅鍒拌繖涓璞°€傦級

**瀹夸富鐨勫鐞?*锛?

1. 鍙戞彁绀鸿
2. 鎶?`浼氳瘽+鐢ㄦ埛` 鐧昏杩涚瓑寰呰〃
3. 璇ョ敤鎴风殑涓嬩竴鏉℃秷鎭?*涓嶈繘鎻掍欢鍒嗗彂**锛岀洿鎺ユ姇缁欑瓑寰呰€?
4. 瓒呮椂鑷姩娓呯悊

**闄愬埗**锛?

- **涓€娆″彧鑳界瓟涓€娆?*锛堟姇閫掑悗绔嬪埢绉婚櫎锛夛紝閬垮厤娑堟伅閿欎贡
- **澶氳处鍙峰畨鍏?*锛氶敭鏄?`璐﹀彿:浼氳瘽绫诲瀷:浼氳瘽ID:鐢ㄦ埛ID`锛?
  鍚屼竴缇ゅ彿鍦ㄤ袱涓处鍙蜂笅鏄袱涓嫭绔嬬瓑寰咃紝浜掍笉瑕嗙洊

**娉ㄦ剰**锛歚host.ask` 浼?*闃诲鎻掍欢鐨?`handle_message`** 鐩村埌鐢ㄦ埛鍥炵瓟鎴栬秴鏃躲€?
瓒呮椂璁惧お闀夸細鍗犱綇杩欎釜鎻掍欢锛堝叾瀹冩秷鎭帓闃燂級锛屾墍浠ュ埆瓒呰繃 5 鍒嗛挓銆?

### 5.3b `session.command`锛堢粨鏋勫寲鍛戒护锛?

鎻掍欢鍦?manifest 閲屽０鏄庝簡 `args` 鏃讹紝瀹夸富浼氭妸瑙ｆ瀽缁撴灉鏀捐繘 `session.command`锛?

```json
{
  "command": {
    "id": "weather.current",
    "name": "weather",
    "args": { "city": "涓婃捣" },
    "missing": [],
    "raw": ""
  }
}
```

| 瀛楁 | 璇存槑 |
|---|---|
| `id` | manifest 閲岄偅鏉″懡浠ょ殑 `id` |
| `name` | 鍖归厤鍒扮殑鍛戒护璇嶏紙`usage` 鐨勭涓€涓瘝锛?|
| `args` | 鎸?`<鍗犱綅绗?` 椤哄簭瑙ｆ瀽鐨勪綅缃弬鏁?|
| `missing` | 蹇呭～浣嗘病缁欑殑鍙傛暟鍚嶏紱绌烘暟缁勮〃绀哄弬鏁伴綈浜?|
| `raw` | 鍛戒护璇嶄箣鍚庛€佹病琚崰浣嶇鍚冩帀鐨勫墿浣欐枃鏈?|

**娌″０鏄?`args` 鐨勬彃浠?*锛歚session.command` 鍙湁 `id`/`name`锛宍args` 涓虹┖锛?
鎻掍欢鐓ф棫鑷繁瑙ｆ瀽 `session.text`鈥斺€?*瀹屽叏鍚戝悗鍏煎**銆?

**鍖归厤瑙勫垯**锛?

1. `usage` 鐨勭涓€涓瘝鏄懡浠ゅ悕锛坄weather <city>` 鈫?`weather`锛?
2. 鍜屾秷鎭殑绗竴涓瘝姣旓紝**澶у皬鍐欎笉鏁忔劅**
3. 鎸?`<鍗犱綅绗?` 椤哄簭浠庡悗闈㈠彇璇嶏紱`type = "rest"` 鍚冩帀鍓╀綑鍏ㄩ儴

**鍙傛暟鍚嶅繀椤绘槸鑻辨枃**锛圱OML 鍐呰仈琛ㄧ殑閿笉鏀寔涓枃锛夛紝涓枃鏀?`help`銆?

### 5.4 娴嬭瘯娉ㄥ叆锛坄/api/chat/inject`锛?

鍦ㄦ帶鍒跺彴閲?鍋囪鏀跺埌涓€鏉℃秷鎭?锛岃蛋瀹屾暣鍒嗗彂閾捐矾锛屾妸鎻掍欢鐨勫洖澶嶆崟鑾蜂笅鏉ャ€?
**涓嶈繛鐪熷疄鍗忚绔€佷笉鍙戠湡瀹?QQ**銆?

```bash
POST /api/chat/inject
  text=/echo 浣犲ソ
  chat_type=group        # group | private锛岄粯璁?group
  chat_id=0              # 榛樿 100000
  identity=owner         # owner锛堜富浜猴級| admin锛堢兢绠＄悊锛墊 member锛堢函璺汉锛?
  user_id=               # 鐣欑┖鏃舵寜 identity 鍙栵細涓讳汉=config 閲岀殑 owner
  nickname=娴嬭瘯鐢ㄦ埛
```

杩斿洖锛?

```json
{
  "ok": true,
  "handled": true,
  "plugin": "echo",
  "plugin_name": "鍥炲０",
  "elapsed_ms": 22,
  "text": "echo 浣犲ソ",
  "has_prefix": true,
  "replies": [
    {"chat_type": "group", "chat_id": 0,
     "segments": [{"type": "text", "data": {"text": "浣犲ソ"}}]}
  ]
}
```

**杩斿洖閲屽甫 `trace`锛堝崟娆℃秷鎭拷韪級**锛?

```json
"trace": {
  "id": "t1-9a3f",
  "text": "home 鍒楄〃",
  "total_ms": 21,
  "verdict": "鏉冮檺锛坔ome-assistant锛夛細鏉冮檺涓嶈冻",
  "stages": [
    {"name": "鏀跺埌", "ok": true, "reason": "浠庢帶鍒跺彴娉ㄥ叆", "took_ms": 0},
    {"name": "鍒嗗彂", "ok": true, "reason": "寮€濮?, "took_ms": 0},
    {"name": "鎻掍欢", "plugin": "bilibili", "ok": true, "reason": "鏈棰?, "took_ms": 2},
    {"name": "鏉冮檺", "plugin": "home-assistant", "ok": false, "reason": "鏉冮檺涓嶈冻"},
    {"name": "鍙戦€?, "ok": false, "reason": "娌℃湁鍥炲"}
  ]
}
```

**`verdict` 鏄粰浜虹湅鐨勪竴鍙ヨ瘽缁撹**锛屼紭鍏堟姤鍘熷洜锛堟潈闄?鎻掍欢锛夛紝涓嶆槸缁撴灉锛堟病鏈夊洖澶嶏級銆?

**涓夊眰淇濇姢锛岀‘淇濅笉浼氳鍙?*锛?

1. `Queue.Mute()` 鍏ㄥ眬闈欓煶鈥斺€斿嵆浣挎崟鑾峰け鏁堬紝鎵€鏈?`Send` 鐩存帴涓㈠純
2. `Queue.BeginCapture()` 鎹曡幏鈥斺€旀妸鎯冲彂鐨勬秷鎭敹涓嬫潵缁欏墠绔?
3. `account = "__inject_test__"` 鍗犱綅绗︹€斺€斿氨绠楀墠涓ゅ眰閮芥紡浜嗭紝涔熸壘涓嶅埌鐪熷疄杩炴帴

**鎹曡幏鏈熼棿涓嶈鑱婂ぉ璁板綍**锛坄IsCapturing()` 鏃惰烦杩?`chatLog.Add`锛夛紝
鎵€浠ユ祴璇曟秷鎭笉浼氭薄鏌?`/chat` 鐨勫巻鍙层€?

**娉ㄦ剰**锛氭敞鍏ヤ細鐪熺殑璧颁竴閬嶆彃浠惰皟鐢ㄢ€斺€斿鏋滄彃浠舵湁鍓綔鐢紙鍐欐枃浠躲€佽皟澶栭儴 API锛夛紝
**鍓綔鐢ㄦ槸鐪熷疄鐨?*銆傚彧鏈?鍙戞秷鎭?杩欎竴姝ヨ鎷︿綇浜嗐€?

### 5.3 绀轰緥锛氫粠鎻掍欢椤甸潰璋冩帴鍙?

```js
// 璇昏缃?
const { schema, values } = await (await fetch('/api/plugin/weather/settings')).json()

// 瀛樿缃?
await fetch('/api/plugin/weather/settings', {
  method: 'POST',
  body: new URLSearchParams({ unit: 'fahrenheit' }),
})

// 璋冨伐鍏?
const r = await fetch('/api/tools/call', {
  method: 'POST',
  body: new URLSearchParams({ name: 'weather_query', args: '{"city":"鍖椾含"}' }),
})
```

---

## 6. 閿欒鐮?

| code | 鍚嶇О | 鍚箟 |
|---|---|---|
| -32700 | parse_error | 甯т笉鏄悎娉?JSON |
| -32600 | invalid_request | 缂?method/id |
| -32601 | method_not_found | 鏈煡鏂规硶 |
| -32602 | invalid_params | 鍙傛暟鏍￠獙澶辫触 |
| -32603 | internal_error | 鎻掍欢鍐呴儴寮傚父 |
| -32000 | permission_denied | 鏉冮檺涓嶈冻 |
| -32001 | timeout | 瓒呮椂 |
| -32002 | unavailable | 渚濊禆缂哄け |
| -32003 | conflict | 鍚嶇О鍐茬獊 |
| -32004 | version_mismatch | apiVersion 涓嶅吋瀹?|
| -32005 | rate_limited | 瑙﹀彂闄愭祦 |

**涓嶈鐢?error 琛ㄨ揪涓氬姟澶辫触**銆傚伐鍏锋煡涓嶅埌澶╂皵鏄?`{ok:false}`锛屼笉鏄?error銆?

---

## 7. 鏉冮檺妫€鏌ョ偣

瀹夸富鍙湪鍥涗釜鍦版柟鍒ゅ畾锛?

| 妫€鏌ョ偣 | 鍐呭 |
|---|---|
| 娑堟伅鍒嗗彂 | 鐢ㄦ埛/缇よ兘鍚﹁Е鍙戣繖涓彃浠讹紙鍚墠缂€銆丂 闂ㄧ锛?|
| `host.send_message` / `host.reply` | 鎻掍欢鑳藉惁鍙戝埌杩欎釜缇?|
| `host.call_tool` / `host.list_tools` | 甯?session 鏃舵寜宸ュ叿鎵€灞炴彃浠剁殑鏉冮檺杩囨护 |
| `host.call_onebot` | action 鏄惁鍦ㄨ鎻掍欢鍏佽绾у埆鍐?|

**`host.call_capability` 涓嶅仛璋冪敤鑰呮潈闄愭牎楠?*鈥斺€旇兘鍔涙槸鎻掍欢浜掍俊璁捐锛?
`uses` 澹版槑鍙湪鍔犺浇鏃剁敤鏉ユ爣 degraded锛岃皟鐢ㄦ椂涓嶅己鍒躲€傞渶瑕佹潈闄愯竟鐣岀殑
鍦烘櫙锛圓I 鍙皟銆佽法鎻掍欢锛夌敤 `[[tools]]` + `host.call_tool`銆?

鎵€鏈夋嫆缁濋兘浼氬啓鏃ュ織锛屽甫鎻掍欢鍚嶅拰鍘熷洜銆?

## 闄勶細`[cooldown]` 閰嶇疆

```toml
[cooldown]
per_user   = "3s"
per_group  = "1s"
per_plugin = "0s"
```

| 瀛楁 | 浣滅敤 |
|---|---|
| `per_user` | 鍚屼竴鐢ㄦ埛瀵瑰悓涓€鎻掍欢鐨勬渶灏忛棿闅?|
| `per_group` | 鍚屼竴缇ゅ鍚屼竴鎻掍欢鐨勬渶灏忛棿闅?|
| `per_plugin` | 鏁翠釜鎻掍欢鐨勫叏灞€鏈€灏忛棿闅?|

**鍐峰嵈鏈熼潤榛樿烦杩?*锛堜笉鍥炲"鎱㈢偣"锛夛紝杩借釜閲屾樉绀?`鉁?鍐峰嵈 鈥?杩橀渶 N 绉抈銆?

**涓嶅啓 `[cooldown]` 灏辨槸瀹屽叏涓嶉檺鍒?*鈥斺€旀鏋舵病鏈夊唴缃粯璁ゅ€硷紝涓婇潰鐨勬暟鍊煎彧鏄ず渚嬶紝闃插埛灞忚鑷繁澹版槑銆?

## 闄勶細`[timeouts]` 閰嶇疆

```toml
[timeouts]
init = "10s"          # 鍚姩鎻℃墜銆傛敞鎰忥細鐩墠鏄崰浣嶏紝鎻℃墜鍥哄畾 10 绉掞紝姝ゅ€煎皻鏈敓鏁?
capability = "15s"    # 鑳藉姏璋冪敤锛堥粯璁?15 绉掞級
message = "30s"       # 鍗曟潯娑堟伅锛堥粯璁?30 绉掞級
call = "30m"          # 鍗曟瀹夸富璋冪敤鐨勫厹搴曪紙榛樿 30 鍒嗛挓锛?
```

**`init` 鍙鍚姩鎻℃墜**鈥斺€斾笉浼氭埅鏂?`host.ask` 鐨勭瓑寰咃紱`call` 鏄墍鏈?
鎻掍欢 鈫?瀹夸富璋冪敤鐨勫厹搴曪紙`host.ask` 闀跨瓑寰呴潬瀹冨厹浣忥級銆?

閲嶄緷璧栫殑鏈嶅姟鎻掍欢鍙互鏀惧锛涜交鎻掍欢淇濇寔榛樿銆?

## 闄勶細`[[capability]]` 鐨?`max_concurrent`

```toml
[[capability]]
name = "my.thing"
max_concurrent = 2
```

闄愬埗鍚屾椂鏈夊嚑涓皟鐢ㄦ墦鍚戣繖涓?*鑳藉姏**锛堟寜 `name` 鍖哄垎锛屽悓涓€鏈嶅姟鐨勪笉鍚岃兘鍔涘悇鑷鏁帮級銆?
婊′簡鎺掗槦锛屾帓闃熻秴鏃惰繑鍥?`CodeRateLimited`銆?

**`retry`**锛堥粯璁ゅ畨鍏級锛?

```toml
[[capability]]
name = "my.thing"
retry = "always"      # 澶辫触鍚庡垏鎹笅涓€涓彁渚涜€咃紙瑕佹眰骞傜瓑锛?
```

榛樿**涓嶉噸璇?*鈥斺€旇兘鍔涘彲鑳芥湁鍓綔鐢紝瓒呮椂鍚庡師鎻愪緵鑰呮湭蹇呭仠锛屾崲浜嗗彲鑳芥墽琛屼袱娆°€?

**Python 鏈嶅姟寤鸿璁句负 1**锛堝悓姝ラ€愭潯澶勭悊锛夈€?

## 闄勶細`load_order` 鍔犺浇椤哄簭

```toml
id = "canvas"
kind = "service"
load_order = 10      # 灏忕殑鍏堝姞杞?
```

鍙湪鍚屼竴鎵癸紙service 閭ｆ壒 / 鏅€氶偅鎵癸級鍐呯敓鏁堛€傚悓鍊兼寜 id 瀛楁瘝搴忋€?

**鐢ㄩ€?*锛氭湇鍔?B 鐨?`initialize` 瑕佽皟鏈嶅姟 A 鏃讹紝鎶?A 璁惧皬銆?

**鍜?`[[commands]].priority` 鏃犲叧**锛氶偅涓娑堟伅鍒嗗彂椤哄簭銆?

