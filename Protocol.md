> 来源：主仓库 `PROTOCOL.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 鎻掍欢鍗忚瑙勬牸锛圚ost 鈫?Plugin锛?
- 鐗堟湰锛?.0
- 鏃ユ湡锛?026-10-23
- 鍏宠仈锛歔REQUIREMENTS.md](./REQUIREMENTS.md)銆乕SNOWLUMA.md](./SNOWLUMA.md)
- 鐘舵€侊細寰呰瘎瀹?
---

## 0. 璁捐鐩爣

**瑕佽В鍐崇殑闂**锛氭彃浠跺彲浠ョ敤浠讳綍璇█鍐欙紝渚濊禆鑷锛屽穿婧冧笉褰卞搷瀹夸富锛屾潈闄愬湪杈圭晫涓婂垽瀹氥€?
**闈炵洰鏍?*锛?- 涓嶅仛璺ㄦ満鍣ㄧ殑鍒嗗竷寮忔彃浠讹紙鍙窇鏈満杩涚▼锛夈€?- 涓嶅仛缁嗙矑搴︽矙绠憋紙杩涚▼杈圭晫灏辨槸杈圭晫锛屽悓杩涚▼鍐呴潬鏉冮檺 API 绾︽潫锛夈€?- 涓嶈拷姹傛瀬鑷存€ц兘锛堟湰鍦?stdio锛屾绉掔骇瀹屽叏澶燂級銆?
**涓夋潯涓嶅彲鍗忓晢鐨勭害鏉?*锛?1. **stdout 鍙蛋鍗忚**锛屾棩蹇椾竴寰?stderr銆?2. **涓€琛屼竴涓?JSON**锛圢DJSON锛夛紝涓嶅仛闀垮害鍓嶇紑鍗忚銆?3. **鎻掍欢蹇呴』鑳藉拷鐣ユ湭鐭ュ瓧娈?*锛屽惁鍒欎换浣曞瓧娈靛鍔犻兘鏄牬鍧忔€у彉鏇淬€?
---

## 1. 浼犺緭灞?
```
瀹夸富 鈹€鈹€spawn鈹€鈹€> 鎻掍欢杩涚▼锛堜换鎰忓彲鎵ц鏂囦欢锛?     <鈹€鈹€stdin鈹€鈹€  鎻掍欢璇昏姹?     鈹€鈹€stdout鈹€鈹€> 鎻掍欢鍐欏搷搴?鍙嶅悜璇锋眰
     <鈹€鈹€stderr鈹€鈹€ 鎻掍欢鏃ュ織锛堝涓诲師鏍疯浆鍙戝埌鏃ュ織绯荤粺锛?```

| 椤?| 瑙勫畾 |
|---|---|
| 缂栫爜 | UTF-8锛屾棤 BOM |
| 鍒嗗抚 | 姣忎釜 JSON 瀵硅薄涓€琛岋紝浠?`\n` 缁撳熬 |
| 琛屼笂闄?| 16 MiB锛涜秴闀挎暣琛屼涪寮冨苟璁?warn锛?*涓嶆柇杩?*锛?|
| 绌鸿 | 蹇界暐 |
| 闈?JSON 琛?| 璁?`protocol_error`锛?*涓嶆柇寮€**锛堝蹇嶆彃浠惰鎵撳嵃锛屼絾璁℃锛? 娆″悗鏉€杩涚▼锛?|
| 閫€鍑?| 瀹夸富鍏抽棴 stdin 鍚庯紝鎻掍欢搴斿湪 10s 鍐呴€€鍑?|

**涓轰粈涔堜笉鐢?Content-Length 澶?*锛歂DJSON 鍙互琚?`cat`銆乣jq`銆乣nc` 鐩存帴璋冭瘯锛屽嚭閿欐椂涓€鐪肩湅鍑洪棶棰樺湪鍝竴琛屻€侺SP 閭ｇ澶存牸寮忓闈炵紪璇戝櫒鍦烘櫙鏄函璐熸媴銆?
**涓轰粈涔堜笂闄愭槸 16MiB**锛歜ase64 鍥剧墖璧板崗璁槸搴旀€ユ柟妗堬紝姝ｅ父閮借蛋 URL/璺緞銆?瓒呴暱琛岃**鏁翠綋涓㈠純**鑰屼笉鏄柇杩炩€斺€旀彃浠剁户缁窇锛屼絾閭ｄ竴甯ф病浜嗭紝
鎵€浠ュ埆鎶婅秴澶у唴瀹瑰杩涘崟琛屻€?
---

## 2. JSON-RPC 2.0 绾﹀畾

鐢ㄦ爣鍑?JSON-RPC 2.0锛屼絾鍔犱笁鏉℃湰鍦扮害瀹氾細

**2.1 鏂规硶鍚嶅甫鏂瑰悜鍓嶇紑**

```
plugin.*   瀹夸富 鈫?鎻掍欢锛堟彃浠跺繀椤诲疄鐜帮級
host.*     鎻掍欢 鈫?瀹夸富锛堝涓诲繀椤诲疄鐜帮級
```

**2.2 id 蹇呴』甯︽柟鍚戝墠缂€**

```json
{ "jsonrpc": "2.0", "id": "h-17", "method": "plugin.handle_message", "params": {...} }
{ "jsonrpc": "2.0", "id": "p-3",  "method": "host.send_message",     "params": {...} }
```

`h-` = 瀹夸富鍙戣捣鐨勮姹傦紝`p-` = 鎻掍欢鍙戣捣鐨勮姹傘€?*涓や釜鏂瑰悜鍚勮嚜缁存姢璁℃暟鍣?*锛屼笉鍔犲墠缂€浼氬湪鍚屼竴杩炴帴涓婃挒 id锛屽搷搴斾覆绾裤€傝繖鏄渶瀹规槗韪╃殑鍧戜箣涓€銆?
JSON-RPC 2.0 涔熷厑璁告暟瀛?id锛氬涓?*鎺ュ彈**鏁板瓧 id 骞舵寜鍘熸牱鍥炴樉锛堜笉鐢ㄥ畼鏂?SDK 鐨勬彃浠跺彲浠ヨ繖涔堝彂锛夛紝
浣嗗畼鏂?SDK 涓€寰嬬敤甯﹀墠缂€鐨勫瓧绗︿覆锛屾帓闅滄椂鍙鎬ф洿濂姐€?
**鍏变韩瀹夸富锛坈ohost锛夋ā寮?*锛氬抚鍙甫鍙€?`plugin` 瀛楁锛堝璺鐢ㄦ爣锛夈€?鐙崰杩涚▼涓嶄細鍑虹幇璇ュ瓧娈碉紱鍏变韩瀹夸富閲屽涓烩啋瀛愯繘绋嬬殑璇锋眰涓庡瓙杩涚▼鈫掑涓荤殑
鍝嶅簲/閫氱煡閮藉甫瀹冿紝璺敱鎸?`(plugin, id)` 澶嶅悎閿€傝瑙?COHOST-DESIGN.md 搂4銆?
**2.3 璇锋眰蹇呴』鏈夎秴鏃?*

涓嶅甫 `id` 鐨勬槸 notification锛屼笉闇€瑕佸搷搴旓紝涔熶笉閲嶈瘯銆傛湰鍗忚閲屽彧鏈変袱绉?notification锛?
- `host.log`锛堟彃浠舵墦鏃ュ織锛屼笉鍏冲績缁撴灉锛?- `plugin.cancel`锛堝涓婚€氱煡鎻掍欢鏀惧純鏌愭鎵ц锛?
---

## 3. 鐢熷懡鍛ㄦ湡涓庢椂搴?
### 3.1 鍚姩

```
瀹夸富                                    鎻掍欢杩涚▼
 鈹? spawn(exec)
 鈹傗攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€>鈹? 鍚姩
 鈹? plugin.initialize {manifest, host}    鈹? 鈹傗攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€>鈹? 鈹?鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹? {apiVersion, tools[], settings[]}
 鈹? 锛堟牎楠?apiVersion / 娉ㄥ唽 Feature锛?     鈹? 鈹? plugin.ping                            鈹? 鈹傗攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€>鈹? 鈹?鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹? {pong: true}
 鈹? 鈹€鈹€ 灏辩华 鈹€鈹€                              鈹?```

**鎻℃墜瓒呮椂 10 绉?*銆傝秴鏃?鈫?鏉€杩涚▼ 鈫?璁?`handshake_timeout` 鈫?鎻掍欢鏍?`failed`銆?
**initialize 涔嬪悗瀹夸富鎵嶆敞鍐岃繖涓彃浠剁殑 Feature**锛岄伩鍏嶅崐鍒濆鍖栫姸鎬佹毚闇茬粰 help 鍜屾潈闄愩€?
### 3.2 娑堟伅

```
瀹夸富:
  WS 甯?鈫?褰掍竴鍖?鈫?鍘婚噸 鈫?璺敱 鈫?鏉冮檺鍒ゅ畾
       鈫?plugin.handle_message {session}
       鈫?{handled}
       鈫?(鎻掍欢鍙兘宸茬粡鍦ㄩ€斾腑璋冧簡 host.reply)
```

**鍥炲缁熶竴璧?`host.reply`锛屼笉璧拌繑鍥炲€笺€?* 鐞嗙敱锛?- 涓€涓彃浠跺彲浠ュ彂澶氭潯锛堣繘搴︺€佸垎娈点€佸厛鏂囧瓧鍚庡浘鐗囷級锛岃繑鍥炲€艰〃杈句笉浜嗛『搴忋€?- 鎵€鏈夊彂閫侀兘杩涘涓荤殑鍙戦€侀槦鍒楋紝闄愰/鍘婚噸/瀹¤鍙湁涓€澶勩€?- 杩斿洖鍊煎彧鍥炵瓟涓€涓棶棰橈細**杩欐潯娑堟伅浣犳帴涓嶆帴**銆?
`handled: false` = 涓嶆帴绠★紝缁х画鍒嗗彂缁欎笅涓€涓彃浠躲€?
### 3.3 宸ュ叿璋冪敤

```
鍚姩鏃?  plugin.list_tools        鈫?[{name, description, parameters}]
杩愯涓?  plugin.call_tool {name, args}
         鈫?{ok, data, error}
```

宸ュ叿鍒楄〃鍦?*鍚姩鏃朵粠 manifest 璇诲彇**锛屽涓荤紦瀛橈紱鎻掍欢鍙樻洿宸ュ叿闇€閲嶅惎銆?锛坄host.register_tools` / `host.tools_changed` 鏄鐣欒璁★紝**鐩墠鏈疄鐜?*銆傦級

### 3.4 閰嶇疆

```
瀹夸富:  plugin.get_settings            鈫?{values}
       plugin.set_settings {values}   鈫?{ok}     锛堝涓绘帹閰嶇疆鍙樻洿锛?```

閰嶇疆鐨?*鏉冨▉瀛樺偍鏄涓讳晶鐨?`data/plugins/<id>/data/settings.json`**锛堟瘡涓彃浠朵竴涓?JSON 鏂囦欢锛夛紝鎻掍欢鍙銆傛彃浠惰嚜宸卞啓 `config.json` 灞炰簬杩濈害鈥斺€斾細瀵艰嚧 WebUI 鍜屾彃浠舵樉绀轰笉涓€鑷淬€?
### 3.5 鍏抽棴

```
瀹夸富                         鎻掍欢
 鈹? plugin.shutdown           鈹? 鈹傗攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€>鈹? 娓呯悊瀹氭椂鍣?杩炴帴
 鈹?鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹? {}
 鈹? 锛坰hutdown 璋冪敤鏈€澶氱瓑 10s锛? 鈹? 锛堝叧 stdin锛屽啀绛?3s锛? 鈹? 锛堜粛鏈€€鍑?鈫?寮烘潃杩涚▼鏍戯紱鏁翠綋 15s 鍏滃簳锛?```

### 3.6 閲嶈浇

```
鍋滄棫锛歱lugin.shutdown 鈫?绛夐€€鍑?鈫?鍥炴敹 Feature/宸ュ叿/鏉冮檺
璧锋柊锛歴pawn 鈫?initialize 鈫?娉ㄥ唽
```

**椤哄簭涓嶈兘鍙?*锛氬厛鍥炴敹鍐嶆敞鍐岋紝鍚﹀垯鍚屽悕 Feature 鍐茬獊銆?
---

## 4. 瀹夸富 鈫?鎻掍欢锛氭柟娉曡〃

| 鏂规硶 | 鍙傛暟 | 杩斿洖 | 瓒呮椂 | 璇存槑 |
|---|---|---|---|---|
| `plugin.initialize` | `{host_version, api_version, plugin_id, data_dir}` | `{api_version, tools[], settings[]}` | 10s | 鎻℃墜 |
| `plugin.handle_message` | `{session}` | `{handled: bool}` | 30s | 娑堟伅浜嬩欢锛涗笟鍔¤秴鏃跺彟鏈?10s 璋冨害鍣?|
| `plugin.handle_event` | `{event}` | `{}` | 10s | 閫氱煡/璇锋眰/鍏冧簨浠?|
| `plugin.list_tools` | `{}` | `{tools[]}` | 10s | 宸ュ叿瀹氫箟 |
| `plugin.call_tool` | `{name, args, session}` | `{ok, data, error}` | 8s | 鎵ц宸ュ叿 |
| `plugin.get_settings` | `{}` | `{values}` | 5s | 璇婚厤缃?|
| `plugin.set_settings` | `{values}` | `{ok}` | 5s | 鎺ㄩ厤缃彉鏇?|
| `plugin.ping` | `{}` | `{pong: true}` | 3s | 蹇冭烦锛?0s 涓€娆?|
| `plugin.shutdown` | `{reason}` | `{}` | 10s | 鍏抽棴 |
| `plugin.cancel` | `{id}` | 鈥?| 鈥?| notification锛屾斁寮冩煇璇锋眰 |

### 4.1 `plugin.initialize`

```json
{
  "host_version": "0.1.0",
  "api_version": "1.0",
  "plugin_id": "weather",
  "data_dir": "C:\\bot\\data\\plugins\\weather"
}
```

杩斿洖锛?
```json
{
  "api_version": "1.0",
  "tools": [
    {
      "name": "weather_query",
      "description": "鏌ヨ鍩庡競澶╂皵",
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

`settings` 涓?manifest 閲岀殑澹版槑**浠?initialize 杩斿洖涓哄噯**锛堝厑璁告彃浠跺姩鎬佸喅瀹氾級锛屼絾涓ゅ涓嶄竴鑷存椂瀹夸富璁?warning銆?
### 4.2 `plugin.handle_message`

璇锋眰锛?
```json
{
  "session": {
    "account": "main",
    "chat_type": "group",
    "chat_id": 123456789,
    "user_id": 987654321,
    "message_id": 10086,
    "nickname": "缇ゅ弸A",
    "role": "member",
    "text": "/澶╂皵 鍖椾含",
    "raw_text": "/澶╂皵 鍖椾含",
    "has_prefix": true,
    "prefix": "/",
    "mentioned": false,
    "segments": [{ "type": "text", "data": { "text": "/澶╂皵 鍖椾含" } }],
    "ts": 1761200000
  }
}
```

杩斿洖锛?
```json
{ "handled": true }
```

- `handled: true` 鈫?鍋滄鍒嗗彂锛屽悗缁彃浠朵笉鍐嶆敹鍒般€?- `handled: false` 鈫?缁х画鍒嗗彂銆?- 鎶涢敊 鈫?瀹夸富璁?`plugin_error`锛屾寜閰嶇疆鍐冲畾鏄惁缁х画鍒嗗彂锛堥粯璁ょ户缁級銆?- 瓒呮椂 鈫?瀹夸富鏀惧純绛夊緟锛岃 `timeout`锛?*涓嶆潃杩涚▼**锛堝彲鑳借繕鍦ㄨ窇锛岀粨鏋滀涪寮冿級銆?
### 4.3 `plugin.call_tool`

```json
{
  "name": "weather_query",
  "args": { "city": "鍖椾含" },
  "session": { "account": "main", "chat_type": "group", "chat_id": 123456789, "user_id": 987654321 }
}
```

杩斿洖涓夐€変竴锛?
```json
{ "ok": true,  "data": { "temp": 22, "text": "鍖椾含 22掳C 鏅? } }
{ "ok": false, "error": "鍩庡競涓嶅瓨鍦?, "retryable": false }
{ "ok": false, "error": "涓婃父瓒呮椂", "retryable": true }
```

`data` 閲屽鏋滃甫 `segments`锛屽涓讳細鎶婂畠褰撳獟浣撳彂缁欑敤鎴凤紙鍙€夛級銆傝秴澶х粨鏋滃涓绘埅鏂埌 32KB 鍐嶄氦缁欐ā鍨嬨€?
---

## 5. 鎻掍欢 鈫?瀹夸富锛氭柟娉曡〃

| 鏂规硶 | 鍙傛暟 | 杩斿洖 | 璇存槑 | 鏉冮檺 |
|---|---|---|---|---|
| `host.reply` | `{chat, segments, reply_to?}` | `{message_id}` | 鍥炲褰撳墠浼氳瘽 | `send` |
| `host.send_message` | `{chat, segments}` | `{message_id}` | 鍙戝埌鎸囧畾浼氳瘽 | `send` + 缇ょ櫧鍚嶅崟 |
| `host.call_capability` | `{name, args}` | `{result:{ok, data, error}}` | 璋冨埆鐨勬彃浠剁殑鑳藉姏 | 鏃犺皟鐢ㄨ€呮牎楠岋紙uses 浠呭姞杞芥椂妫€鏌ワ級 |
| `host.call_tool` | `{name, args, session?}` | `{result:{ok, data, error}}` | 璋冨埆鐨勬彃浠剁殑宸ュ叿 | 甯?session 鏃舵寜瀵规柟鎻掍欢鏉冮檺杩囨护 |
| `host.call_onebot` | `{action, params}` | `{data}` | 鐩撮€氬崗璁 | action 鍒嗙骇 |
| `host.storage_get` | `{key}` | `{value}` | 璇荤鏈夊瓨鍌?| 浠呮湰鎻掍欢鐩綍 |
| `host.storage_set` | `{key, value}` | `{}` | 鍐欑鏈夊瓨鍌?| 浠呮湰鎻掍欢鐩綍 |
| `host.storage_delete` | `{key}` | `{}` | 鍒?| 浠呮湰鎻掍欢鐩綍 |
| `host.storage_list` | `{prefix}` | `{keys[]}` | 鍒椾妇 | 浠呮湰鎻掍欢鐩綍 |
| `host.log` | `{level, message, fields?}` | 鈥?| notification | 鈥?|
| `host.ask` | `{chat, text?, user_id?, timeout_sec?}` | `{text, answered}` | 绛夌敤鎴蜂笅涓€鏉℃秷鎭?| 鈥?|
| `host.job_begin` | `{id, name, chat?}` | `{ok}` | 鐧昏鍚庡彴浠诲姟锛堝伐鍏烽〉灞曠ず锛?| 鈥?|
| `host.job_end` | `{id, error?}` | `{ok}` | 鏍囪浠诲姟瀹屾垚/澶辫触 | 鈥?|
| `host.list_tools` | `{session?}` | `{tools[]}` | 鍒楀嚭鍙敤宸ュ叿 | 甯?session 鏃惰繃婊?|
| `host.check_permission` | `{plugin, session}` | `{allowed}` | 鏌ヨ鏉冮檺 | 鈥?|
| `host.list_access` | `{}` | `{access}` | 鎷挎墍鏈夋彃浠剁殑鏉冮檺閰嶇疆 | 鈥?|
| `host.shared_get` | `{key}` | `{found, value}` | 璇诲叡浜暟鎹紙鍏ㄥ悕 `<plugin>.<key>`锛?| 鈥?|
| `host.shared_set` | `{key, value}` | `{ok}` | 鍐欒嚜宸卞０鏄庣殑鍏变韩 key | 椤诲湪 `[[shared]]` 閲屽０鏄?|
| `host.shared_list` | `{}` | `{items[]}` | 鍒楀嚭鍏ㄩ儴鍏变韩鏁版嵁 | 鈥?|

### 5.1 `host.reply`

```json
{
  "chat": { "account": "main", "chat_type": "group", "chat_id": 123456789 },
  "segments": [
    { "type": "text", "data": { "text": "鍖椾含 22掳C 鏅? } }
  ],
  "reply_to": 10086
}
```

- `segments` 鐢?**OneBot 11 鍘熺敓娑堟伅娈?*锛屼笉閲嶆柊鍙戞槑銆?- 涔熸帴鍙楀瓧绗︿覆绠€鍐欙細`"segments": "绾枃鏈?`銆?- 鍙戦€佸け璐ヨ繑鍥?error锛堥檺棰戙€佽绂佽█銆佺兢涓嶅瓨鍦級锛屾彃浠跺簲澶勭悊銆?- **涓嶄繚璇佺珛鍗冲彂鍑?*锛氳繘闃熷垪锛屾寜 (account, chat) 涓茶銆?
### 5.2 `host.call_onebot`

```json
{ "action": "set_group_ban", "params": { "group_id": 123, "user_id": 456, "duration": 600 } }
```

瀹夸富妫€鏌?action 鍒嗙骇锛?
| 绾у埆 | 榛樿 | 闇€瑕佺殑澹版槑 |
|---|---|---|
| read | 鍏佽 | 鏃?|
| write | 鍏佽 | `permissions = ["onebot.write"]` |
| admin | 鎷掔粷 | `permissions = ["onebot.admin"]` + owner 鎺堟潈 |
| dangerous | 鎷掔粷 | 鏄惧紡寮€鍚紝涓旇瀹¤ |

鏈０鏄?鈫?`-32000 permission_denied`锛岄敊璇俊鎭噷甯?action 鍚嶃€?
### 5.3 `host.call_capability`

```json
{ "name": "translation.translate", "args": { "text": "hello", "to": "zh" } }
```

- 鎻掍欢 manifest 鐨?`uses` 閲屽繀椤绘湁鍖归厤鐨勮兘鍔涘悕锛堝惈涓荤増鏈彿锛夈€?- 鎵句笉鍒版彁渚涜€?鈫?`-32002 unavailable`銆?- 寰幆璋冪敤 鈫?瀹夸富妫€娴嬶紙娣卞害 > 4 鎷掔粷锛夈€?
### 5.4 `host.log`

```json
{ "jsonrpc": "2.0", "method": "host.log",
  "params": { "level": "info", "message": "鏌ヨ鍖椾含鎴愬姛", "fields": { "ms": 120 } } }
```

notification锛屾棤 id銆傚涓昏浆鎴?`slog`锛岃嚜鍔ㄥ姞 `plugin=weather`銆?
---

## 6. 鏁版嵁缁撴瀯

### 6.1 Session

锛坄reply_id` / `reply`锛氭秷鎭甫 reply 娈垫椂濉厖锛沗reply` 涓哄涓荤敤 get_msg
灏藉姏瑙ｆ瀽鐨?`{user_id, nickname, text, segments}`锛屽彲绌衡€斺€旇 API.md 搂4.1銆傦級

| 瀛楁 | 绫诲瀷 | 璇存槑 |
|---|---|---|
| `account` | string | 妗嗘灦鍐呴儴璐﹀彿 id |
| `chat_type` | `group` \| `private` | |
| `chat_id` | int64 | 缇ゅ彿鎴?QQ 鍙?|
| `user_id` | int64 | 鍙戦€佽€?|
| `message_id` | int64 | 鐢ㄤ簬 `reply_to` |
| `nickname` | string | 缇ゅ悕鐗囦紭鍏?|
| `role` | `owner` \| `admin` \| `member` \| `""` | 绉佽亰涓虹┖ |
| `text` | string | 宸插幓鎺夊懡浠ゅ墠缂€ |
| `raw_text` | string | 鍘熷鏂囨湰 |
| `has_prefix` | bool | |
| `prefix` | string | |
| `mentioned` | bool | |
| `segments` | Segment[] | |
| `ts` | int64 | Unix 绉?|

### 6.2 Event锛堥潪娑堟伅锛?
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

`raw` 淇濈暀鍘熷浜嬩欢锛屾彃浠堕渶瑕佹墿灞曞瓧娈垫椂鐢ㄣ€?
### 6.3 Tool

```json
{
  "name": "weather_query",
  "description": "鏌ヨ鍩庡競澶╂皵",
  "parameters": { "type": "object", "properties": {}, "required": [] }
}
```

`name` 蹇呴』鍖归厤 `^[a-z][a-z0-9_]{2,40}$`锛屽叏灞€鍞竴锛?*寤鸿 `<plugin>_<verb>`**銆?
### 6.4 Settings Schema

```json
{
  "key": "apiKey",
  "type": "password",
  "label": "API Key",
  "default": ""
}
```

锛坄required` 鏄鐣欏瓧娈碉紝**褰撳墠瀹夸富涓嶈В鏋?*銆傦級
```

`type` 鈭?`string | number | boolean | select | password | path`銆俙select` 闇€瑕?`options[]`銆?
---

## 7. 閿欒鐮?
| code | 鍚嶇О | 鍚箟 | 鎻掍欢璇ュ仛浠€涔?|
|---|---|---|---|
| -32700 | parse_error | 甯т笉鏄悎娉?JSON | 淇?bug |
| -32600 | invalid_request | 缂?method/id | 淇?bug |
| -32601 | method_not_found | 鏈煡鏂规硶 | 鍗囩骇鎻掍欢 |
| -32602 | invalid_params | 鍙傛暟鏍￠獙澶辫触 | 淇?bug |
| -32603 | internal_error | 鎻掍欢鍐呴儴寮傚父 | 鐪嬫棩蹇?|
| -32000 | permission_denied | 鏉冮檺涓嶈冻 | 鎻愮ず鐢ㄦ埛锛屽埆閲嶈瘯 |
| -32001 | timeout | 鎵ц瓒呮椂 | 鍙互閲嶈瘯 |
| -32002 | unavailable | 渚濊禆缂哄け/鎻掍欢 degraded | 闄嶇骇 |
| -32003 | conflict | 鍚嶇О鍐茬獊 | 鏀瑰悕 |
| -32004 | version_mismatch | apiVersion 涓嶅吋瀹?| 鍗囩骇 |
| -32005 | rate_limited | 瑙﹀彂闄愭祦 | 閫€閬块噸璇?|

**瑙勫垯**锛?- `-32xxx` 鏄湰鍗忚鑷畾涔夋锛屼笉涓?JSON-RPC 鏍囧噯鍐茬獊銆?- error 瀵硅薄缁熶竴甯?`message`锛堢粰浜虹湅锛夊拰 `data`锛堢粰绋嬪簭鐪嬶級銆?- **涓嶈鐢?error 琛ㄨ揪涓氬姟澶辫触**銆傚伐鍏锋煡涓嶅埌澶╂皵涓嶆槸閿欒锛屾槸 `{ok:false, error:"..."}`銆?
---

## 8. 瓒呮椂銆佸苟鍙戙€侀檺娴?
### 8.1 瓒呮椂鍒嗗眰

| 灞?| 榛樿 | 璋佹帶鍒?|
|---|---|---|
| 鍗忚璇锋眰 | 瑙佹柟娉曡〃 | 瀹夸富 |
| 璋冨害鍣?handler | 10s | 瀹夸富锛屽彲閰?|
| 宸ュ叿璋冪敤 | 8s | 瀹夸富 |
| 鍙戦€侀槦鍒?| 鏃狅紙鎺掗槦锛?| 鈥?|

**鍗忚灞傝秴鏃?> 璋冨害灞傝秴鏃?*锛氬惁鍒欒皟搴﹀櫒鏀惧純鍚庯紝鍗忚灞傝繕鍦ㄧ瓑锛屾彃浠剁櫧骞层€?
### 8.2 骞跺彂

- **鍚屼竴鎻掍欢锛氫笟鍔¤姹備覆琛?*锛堜竴娆″彧鏈変竴涓?`handle_message` / `call_tool` 鍦ㄩ€旓級銆?- **涓嶅悓鎻掍欢锛氬苟琛?*銆?- **鎺у埗璇锋眰鍙彃闃?*锛歚plugin.ping` / `plugin.shutdown` 涓嶅彈涓氬姟闃熷垪闃诲銆?
鐞嗙敱锛氭彃浠朵綔鑰呭ぇ澶氫笉浼氬鐞嗗苟鍙戯紙灏ゅ叾 Node 閲屽叡浜姸鎬侊級锛屼覆琛屾槸鏈€鐪佸績鐨勯粯璁ゃ€傜湡闇€瑕佸苟鍙戠殑鎻掍欢鍙互鍦ㄥ唴閮ㄨ捣 worker銆?
### 8.3 蹇冭烦

```
姣?30s: plugin.ping
杩炵画 3 娆¤秴鏃讹紙3s锛夆啋 鏉€杩涚▼ 鈫?閲嶅惎锛堥€€閬?1s/2s/4s/8s/16s锛岃繛缁 6 娆″け璐ュ悗 disabled锛?绋冲畾杩愯婊?10 鍒嗛挓浼氶噸缃穿婧冭鏁帮級
```

---

## 9. 鏉冮檺妫€鏌ョ偣

瀹夸富鍙湪**鍥涗釜鍦版柟**鍋氭潈闄愬垽瀹氾紝鎻掍欢鍐呴儴涓嶅垽瀹氾細

| 妫€鏌ョ偣 | 鍒ゅ畾鍐呭 |
|---|---|
| 娑堟伅鍒嗗彂 | 褰撳墠鐢ㄦ埛/缇よ兘鍚﹁Е鍙戣繖涓?Feature |
| `host.send_message` | 鎻掍欢鑳藉惁鍙戝埌杩欎釜缇?|
| `host.call_capability` | 鎻掍欢鏄惁澹版槑浜?`uses` |
| `host.call_onebot` | action 鏄惁鍦ㄨ鎻掍欢鐨勫厑璁哥骇鍒唴 |

**鎵€鏈夋嫆缁濋兘鍐欏璁?*锛歚{ts, plugin, action, subject, result, reason}`銆?
---

## 10. 鐗堟湰鍗忓晢

- 瀹夸富鏀寔 `api_version` 鐨?`1.0` ~ `1.9`銆?- 鎻掍欢澹版槑 `1.x` = 鎺ュ彈浠绘剰 1.娆＄増鏈€?- **涓荤増鏈笉鍚?鈫?鎷掔粷鍔犺浇**锛坄-32004`锛夛紝涓嶅厑璁?灏藉姏鍏煎"銆?- 娆＄増鏈珮浜庡涓?鈫?鍔犺浇浣嗚 warning锛屽苟绂佺敤璇ョ増鏈柊澧炵殑鏂规硶銆?
婕旇繘瑙勫垯锛?
| 鍙樻洿 | 鐗堟湰 |
|---|---|
| 鍔犳柟娉?| minor |
| 鍔犲彲閫夊瓧娈?| minor锛堟彃浠跺繀椤诲拷鐣ユ湭鐭ュ瓧娈碉級 |
| 鏀瑰瓧娈佃涔?/ 鍒犳柟娉?/ 鏀归『搴?| major |

---

## 11. 鍙傝€冨疄鐜?
### 11.1 瀹夸富渚э紙Go锛屾牳蹇冮鏋讹級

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

璇诲惊鐜鐐癸細

```go
scanner := bufio.NewReaderSize(stdout, 64<<10) // 璇诲彇缂撳啿锛涘崟琛屼笂闄?16MiB锛坮eadLimitedLine锛?for {
    line, err := scanner.ReadBytes('\n')
    ...
}
```

> 鍒敤 `bufio.Scanner` 榛樿 buffer锛?4KB锛夛紝涓€寮犲浘鐨?base64 灏辫秴浜嗐€?
### 11.2 鎻掍欢渚ч€傞厤鍣紙Node.js锛岀害 50 琛岋級

```js
// qixin-adapter.mjs
import readline from 'node:readline'

// 鍏抽敭锛歝onsole.log 浼氭薄鏌?stdout锛屽繀椤婚噸瀹氬悜鍒?stderr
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

鎻掍欢鍏ュ彛锛?
```js
import { serve, host } from './qixin-adapter.mjs'

serve({
  async initialize({ data_dir }) {
    return { api_version: '1.0', tools: [], settings: [] }
  },
  async handle_message({ session }) {
    if (!session.text.startsWith('澶╂皵')) return { handled: false }
    await host.reply(
      { account: session.account, chat_type: session.chat_type, chat_id: session.chat_id },
      '鍖椾含 22掳C 鏅?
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

**鍙湁 40 琛屽氨鑳芥妸涓€涓幇鏈?JS 鎻掍欢鎺ヤ笂銆?* 杩欐槸閫夋嫨瀛愯繘绋嬫ā鍨嬬殑鏍稿績鐞嗙敱銆?
---

## 12. 娴嬭瘯鐢ㄤ緥锛坢ock 蹇呴』瑕嗙洊锛?
| 鐢ㄤ緥 | 鏈熸湜 |
|---|---|
| 姝ｅ父鎻℃墜 | 10s 鍐呭畬鎴愶紝Feature 娉ㄥ唽鎴愬姛 |
| 鎻℃墜瓒呮椂 | 鏉€杩涚▼锛屾爣 `failed`锛學ebUI 鏄剧ず鍘熷洜 |
| 鎻℃墜杩斿洖 apiVersion 2.0 | 鎷掔粷鍔犺浇锛宍-32004` |
| 鎻掍欢鍚姩鍗冲穿 | 閫€閬块噸璇曪紝杩炵画 6 娆″け璐ュ悗 disabled |
| 鎻掍欢 stdout 鎵撳嵃闈?JSON | 璁?warn 骞惰烦杩囪琛岋紙涓嶆柇杩炪€佷笉鏉€杩涚▼锛?|
| 鍗曡 >16MiB | 鏁磋涓㈠純锛岃 warn锛堜笉鏂繛锛?|
| 鎻掍欢璋?`host.call_onebot` 鏈０鏄?| `-32000` |
| 鎻掍欢璋冧笉瀛樺湪鐨勮兘鍔?| `-32002` |
| 宸ュ叿鎵ц瓒呮椂 | 8s 杩斿洖瓒呮椂锛屽璇濅笉涓柇 |
| 蹇冭烦 3 娆″け璐?| 閲嶅惎杩涚▼ |
| 鐑噸杞?| 鍏堝洖鏀?Feature 鍐嶆敞鍐岋紝鏃犲啿绐佹姤閿?|
| 涓や釜鏂瑰悜 id 浜ら敊 | 鍝嶅簲涓嶄覆绾匡紙`h-` / `p-` 鍓嶇紑鐢熸晥锛?|

---

## 13. 闄勫綍锛氫负浠€涔堜笉鐢?MCP / 涓嶇洿鎺ョ敤 HTTP

| 鏂规 | 涓轰粈涔堜笉鐢?|
|---|---|
| MCP | 涓?LLM 宸ュ叿璁捐锛屾病鏈夋秷鎭矾鐢便€佹潈闄愩€佺敓鍛藉懆鏈熻涔夛紱澶氫竴灞傛蹇?|
| HTTP + 鍥炶皟 | 鎻掍欢瑕佺洃鍚鍙ｏ紝绔彛鍐茬獊銆侀槻鐏銆佸穿婧冨悗娈嬬暀 socket |
| 鍏变韩鍐呭瓨 | 璇█鏃犲叧鎬ф病浜?|
| 鐩存帴 require/dylib | 绛変簬鍚岃繘绋嬶紝闅旂鍏ㄤ涪 |

stdio 鏄敮涓€鍚屾椂婊¤冻"璇█鏃犲叧 + 闆剁綉缁滈厤缃?+ 杩涚▼闅旂 + 鏄撹皟璇?鐨勬柟妗堛€傝繖涔熸槸 LSP / BSP 鐢ㄤ簡鍗佸勾鐨勫師鍥犮€?
