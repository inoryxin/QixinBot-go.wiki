> 来源：主仓库 `SNOWLUMA.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# SnowLuma 瀵规帴鏂规

- 鐗堟湰锛?.2锛堝搴?SnowLuma 2.2.0锛?
- 鏃ユ湡锛?026-10-26
- 鐩稿叧锛歔REQUIREMENTS.md](./REQUIREMENTS.md) 鐨?P-001 / P-006 / P-008

---

## 1. 鍏堢‘璁や簨瀹?

| 椤?| 浜嬪疄 |
|---|---|
| 鍗忚 | **OneBot v11**锛堟爣鍑嗗姩浣?+ 浜嬩欢锛夛紝涓嶆槸绉佹湁鍗忚 |
| 褰㈡€?| TypeScript 杩愯鏃讹紝鎶?QQ 瀹㈡埛绔細璇濇ˉ鎺ユ垚 OneBot |
| 鎺ュ叆鏂瑰紡 | WebSocket 鏈嶅姟绔?/ 瀹㈡埛绔€丠TTP 鏈嶅姟绔?/ 涓婃姤锛屽洓绉嶉兘鏈?|
| 榛樿绔彛 | OneBot **HTTP `3000`**銆?*WS `3001`**銆乄ebUI `5099` |
| 澶氳处鍙?| 涓€涓?SnowLuma 瀹炰緥鍙窇澶氫釜 QQ 鍙凤紝鍚勮处鍙风嫭绔嬭繛鎺?|
| Action 鏁伴噺 | 绾?**73 涓?*锛屽惈鏍囧噯 OneBot 涔嬪鐨勬墿灞?|
| 璁稿彲 | 婧愮爜鍙**闈炲晢涓?*璁稿彲锛岃嚜鐢ㄦ病闂锛涘晢鐢ㄦ垨鍏紑鍙戝竷淇敼鐗堥渶鎺堟潈 |

**缁撹锛氫笉闇€瑕佷负 SnowLuma 鍐欎笓鐢ㄩ€傞厤灞傘€?* 瀹冨氨鏄爣鍑?OneBot 11锛屾垜浠殑鍗忚灞傛寜 v11 鍐欏嵆鍙€傝棰濆澶勭悊鐨勫彧鏈変簲浠朵簨锛屼笅闈㈤€愭潯璇淬€?

鍙傝€冿細[SnowLuma README](https://github.com/SnowLuma/SnowLuma)銆乕鍔ㄤ綔鍙傝€僝(https://snowluma.github.io/zh/docs/api)

---

## 2. 杩炴帴妯″紡閫夊瀷

SnowLuma 鍥涚妯″紡锛屾垜浠殑妗嗘灦鍙渶瑕佹敮鎸佸墠涓ょ锛?

| 妯″紡 | 璋佽繛璋?| 閫傜敤 | 寤鸿 |
|---|---|---|---|
| **姝ｅ悜 WS** | 妗嗘灦 鈫?`ws://host:3001` | SnowLuma 鍜屾鏋跺悓鏈?鍚屽眬鍩熺綉 | 鉁?**榛樿** |
| 鍙嶅悜 WS | SnowLuma 鈫?妗嗘灦 | 妗嗘灦鏈夊浐瀹氬湴鍧€銆丼nowLuma 鍦ㄥ唴缃?| 鍙€夛紙P2锛?|
| HTTP 涓婃姤 | SnowLuma 鈫?妗嗘灦 `/onebot/event` | 鏃?WS 闇€姹傛椂 | 涓嶅仛 |
| HTTP API | 妗嗘灦 鈫?`POST http://host:3000/{action}` | 澶ф枃浠躲€佽皟璇曘€乧url 楠岃瘉 | 浣滀负**鍏滃簳閫氶亾**淇濈暀 |

**涓轰粈涔堟鍚?WS 鏄粯璁?*锛歋nowLuma 鍜?QQ 瀹㈡埛绔繀椤诲湪鍚屼竴鍙?Windows 鏈哄櫒涓婏紝鑰屾鏋跺ぇ姒傜巼涔熷湪鍚屼竴鍙版垨鍚屼竴灞€鍩熺綉銆傛鍚?WS 鐨勮繛鎺ユ柟鍚戞渶鑷劧锛岄槻鐏涔熸渶灏戞姌鑵俱€?

**HTTP API 浠嶇劧鍊煎緱鐣欎竴鏉?*锛氳皟璇曟椂 `curl -X POST http://127.0.0.1:3000/send_group_msg -d '{...}'` 姣斿啓浠ｇ爜蹇緱澶氾紱鍙﹀澶ф枃浠朵笂浼犲湪 HTTP 涓婃洿椤烘墜銆?

---

## 3. 閰嶇疆缁撴瀯

```toml
# config.toml
[[accounts]]
id            = "main"                      # 妗嗘灦鍐呴儴鏍囪瘑
ws_url        = "ws://127.0.0.1:3001"
access_token  = "xxxxxxxx"                  # SnowLuma 鐨?WS 浠ょ墝锛屾病璁惧氨鐣欑┖
http_url      = "http://127.0.0.1:3000"     # 鍙€夛紝鍏滃簳璋冪敤
http_token    = "xxxxxxxx"                  # 鍙笌 WS 浠ょ墝涓嶅悓

# 绗簩涓彿锛歋nowLuma 澶氬疄渚嬫椂绔彛浼?+100 鍋忕Щ
# [[accounts]]
# id            = "second"
# ws_url        = "ws://127.0.0.1:3101"
# access_token  = "yyyyyyyy"
```

瑕佺偣锛?

- **`id` 鐢辨垜浠嚜宸卞畾**锛屼笉瑕佺敤 QQ 鍙凤紙QQ 鍙锋槸杩愯鍚庢墠鎷垮埌鐨勶級銆?
- 涓€涓?`[[accounts]]` 瀵瑰簲涓€鏉?WS 杩炴帴銆佷竴涓?`self_id`銆?
- **鍚屼竴鍙?SnowLuma 涓嶈兘琚袱涓鏋跺疄渚嬪悓鏃惰繛**鈥斺€斾細鍚勮嚜澶勭悊涓€閬嶆秷鎭€俀Q-agent 鐨勬敞閲婇噷涓撻棬璁颁簡杩欎釜鍧戯紙澶氬疄渚嬭绔彛鍋忕Щ锛夈€?

---

## 3.1 鍏抽棴鍐呯疆 `#sl` 鐘舵€佸懡浠?

SnowLuma 2.x 榛樿鍝嶅簲 `#sl`锛涗笉鎯宠瀹冩姠娑堟伅锛屽湪璐﹀彿閰嶇疆閲屽叧鎺夛細

```json
// config/onebot_<QQ鍙?.json
"statusCommand": {
  "enabled": false,
  "swallow": false,
  "cooldownSeconds": 5,
  "trigger": "#sl"
}
```

- `enabled=false`锛氬畬鍏ㄤ笉鍝嶅簲
- `swallow=true`锛氬彧鍥炲銆佷笉杞彂缁欎笅娓搁€傞厤鍣紙杩欓噷涓嶉渶瑕侊級
- 鏀瑰畬閲嶅惎 SnowLuma

## 4. 閴存潈

OneBot 11 鏍囧噯锛?

```
Authorization: Bearer <access_token>
```

- WS 鎻℃墜鏃舵斁鍦?Header 閲屻€?
- HTTP 璋冪敤鍚岀悊锛屼絾 SnowLuma 鍏佽 **WS 鍜?HTTP 鐢ㄤ笉鍚屼护鐗?*锛坄accessToken` / `httpAccessToken`锛夛紝鎵€浠ラ厤缃噷鍒嗗紑鍐欍€?
- 浠ょ墝鐣欑┖ = 涓嶉壌鏉冿紝**鍙洃鍚?127.0.0.1**銆傝法鏈洪儴缃叉椂蹇呴』璁俱€?

---

## 5. 浜嬩欢

### 5.1 鏀跺埌鐨?`post_type`

| post_type | 瀛愮被鍨?| 鐢ㄩ€?|
|---|---|---|
| `message` | `group` / `private` | 涓婚摼璺?|
| `message_sent` | 鈥?| **蹇呴』涓㈠純**锛屽惁鍒欐満鍣ㄤ汉浼氬搷搴旇嚜宸?|
| `notice` | `group_upload` / `group_admin` / `group_decrease` / `group_increase` / `group_ban` / `friend_add` / `notify`(poke) | 鎻掍欢浜嬩欢 |
| `request` | `friend` / `group` | 鍔犲ソ鍙?鍔犵兢鐢宠 |
| `meta_event` | `lifecycle` / `heartbeat` | 鎺㈡椿 |

### 5.2 澶勭悊椤哄簭锛堥噸瑕侊級

```
WS 甯?鈫?瑙ｆ瀽 JSON
      鈫?涓㈠純 message_sent
      鈫?涓㈠純 self_id 涓庡綋鍓嶈处鍙蜂笉绗︾殑锛堝璐﹀彿鏃讹級
      鈫?鎸?message_id + self_id 鍘婚噸锛圠RU锛? 鍒嗛挓锛?
      鈫?褰掍竴鍖栨垚 Event
      鈫?鎶曢€掑埌璋冨害鍣?
```

### 5.3 浜嬩欢杩囨护鍘熷垯

**涓嶈鐢?SnowLuma 渚х殑杩囨护**锛堝畠鐨?WebUI 鏈変簨浠跺紑鍏筹紝浣嗛偅鏄粰浜虹敤鐨勶級锛屾鏋跺繀椤昏嚜宸辨寜 `post_type` 鍜?`message_type` 杩囨护锛岃繖鏍锋崲鍗忚绔涓轰竴鑷淬€?

---

## 6. Action 璋冪敤锛氶€忎紶 + 鍒嗙骇

### 6.1 鍗忚灞備笉鍋氱櫧鍚嶅崟

SnowLuma 鏈?73 涓帴鍙ｏ紝杩樹細闅忕増鏈鍔犮€?*鍗忚灞傚疄鐜版垚绾€忎紶**锛?

```go
func (c *Client) Call(ctx context.Context, action string, params map[string]any) (json.RawMessage, error)
```

- 涓嶅仛 action 鍚嶇殑鏈湴鏋氫妇锛屼笉缁存姢鎺ュ彛娓呭崟銆?
- 鍙湪鏀跺埌鍝嶅簲鍚庡垽鏂?`retcode`锛? = 鎴愬姛锛岄潪 0 = 杞垚 error 骞跺甫涓?`message`/`wording`锛夈€?
- 姣忎釜璋冪敤甯?`context.WithTimeout`锛岄粯璁?10s銆?

### 6.2 鏉冮檺灞傚仛鍒嗙骇

閫忎紶涓嶇瓑浜庢斁浠汇€?*鍦ㄦ潈闄愬眰**缁?action 鍒嗗洓绾э紝鎻掍欢澹版槑浜嗚嚜宸辫兘鐢ㄥ埌鍝竴绾э細

| 绾у埆 | 浠ｈ〃鎺ュ彛 | 璋佽兘璋?|
|---|---|---|
| `read` | `get_login_info`銆乣get_group_list`銆乣get_group_member_list` | 鎵€鏈夋彃浠讹紝榛樿鍏佽 |
| `write` | `send_group_msg`銆乣send_private_msg`銆乣delete_msg`銆乣set_group_card` | 澹版槑 `permissions = ["onebot.write"]` |
| `admin` | `set_group_ban`銆乣set_group_kick`銆乣set_group_whole_ban`銆乣set_group_admin`銆乣set_essence_msg` | 澹版槑 + owner 鎺堟潈 |
| `dangerous` | `get_cookies`銆乣send_like`銆乣_send_group_notice`銆乣set_group_add_option` | **榛樿绂佺敤**锛岄渶鏄惧紡寮€鍚?|

`get_cookies` 灏ゅ叾娉ㄦ剰锛氬畠鑳芥嬁鍒?QQ 鐧诲綍鎬侊紝绛変簬璐﹀彿鎺ョ銆傞粯璁ゅ叧姝汇€?

### 6.3 閿欒澶勭悊

```json
{ "status": "failed", "retcode": 100, "data": null, "message": "", "wording": "" }
```

- `retcode != 0` 涓€寰嬭浆 error锛屼笉瑕佹妸 `data: null` 褰撴垚鍔熴€?
- 閿欒淇℃伅鍘熸牱寰€涓婃姏锛屾柟渚挎彃浠舵棩蹇楀畾浣嶏紱瀵圭敤鎴峰彧鏆撮湶鍙嬪ソ鏂囨銆?

---

## 7. SnowLuma 鎵╁睍鎺ュ彛

杩欎簺**涓嶆槸**鏍囧噯 OneBot 11锛屽睘浜?SnowLuma 鐨勬墿灞曘€傚崗璁眰鐓у父閫忎紶锛屼絾鏂囨。閲岃鏍囧嚭鏉ワ紝閬垮厤鎹㈠崗璁鏃堕潤榛樺け鏁堬細

| 鎺ュ彛 | 鐢ㄩ€?| 澶囨敞 |
|---|---|---|
| `send_poke` / `group_poke` / `friend_poke` | 鎴充竴鎴?| 鍚勭閮芥湁锛屽懡鍚嶄笉鍚?|
| `set_group_reaction` | 琛ㄦ儏鍥炲簲 | 鎵╁睍 |
| `set_essence_msg` / `delete_essence_msg` / `get_essence_msg_list` | 缇ょ簿鍗?| 鎵╁睍 |
| `add_custom_face` / `modify_custom_face` / `delete_custom_face` | 鑷畾涔夎〃鎯?| 鎵╁睍 |
| `get_group_msg_history` / `get_friend_msg_history` | 鍘嗗彶娑堟伅 | 鎵╁睍 |
| `_send_group_notice` / `_get_group_notice` | 缇ゅ叕鍛?| 涓嬪垝绾垮墠缂€ = 闈炴爣鍑?|
| `upload_forward_msg` | 鍚堝苟杞彂 | 鎵╁睍 |
| `get_cookies` | 鎷跨櫥褰曟€?| **鍗遍櫓** |
| `fetch_ptt_text` | 璇煶杞枃瀛?| 鎵╁睍 |
| `get_qzone_*` / `send_qzone_msg` | QQ 绌洪棿 | 鎵╁睍 |
| `set_group_kick_members` | 鎵归噺韪汉 | 鎵╁睍 |

绛栫暐锛?*鑳藉姏鎺㈡祴 + 闄嶇骇**銆傛彃浠剁敤鍒版墿灞曟帴鍙ｆ椂锛屽惎鍔ㄩ樁娈电敤 `get_version_info` 妫€鏌?`app_name == "SnowLuma"`锛涗笉鏄氨鏍?degraded锛屼笉瑕佺瓑杩愯鏃舵姤閿欍€?

---

## 8. 娴佸紡鎺ュ彛锛坴1 涓嶅仛锛?

SnowLuma 鎻愪緵 `upload_file_stream` / `download_file_stream` / `download_file_image_stream` / `download_file_record_stream`锛岃繑鍥炵殑鏄?*娴佸紡甯?*鑰屼笉鏄櫘閫?JSON銆?

- 鐢ㄩ€旓細瓒呭ぇ鏂囦欢锛堝嚑鐧?MB 瑙嗛锛夊垎鍧椾紶杈擄紝閬垮厤 base64 鎾戠垎鍐呭瓨銆?
- **v1 涓嶅仛**銆傚厛鎶婃櫘閫氳矾寰勮窇閫氥€?
- v1 鐨勫ぇ鏂囦欢鏂规锛?

| 澶у皬 | 鏂规 |
|---|---|
| < 5MB | base64 鍐呰仈 |
| 5鈥?0MB | HTTP URL 璁╁崗璁鑷繁涓嬭浇 |
| > 50MB 鎴栧繀椤绘湰鍦?| `file://` 缁濆璺緞锛堣姹傛鏋朵笌 SnowLuma 鍚屾満锛?|

娴佸紡鐣欏埌 P2锛屾帴鍙ｅ厛鐣欏崰浣嶃€?

---

## 9. 澶氳处鍙?

SnowLuma 涓€涓疄渚嬪彲浠ユ寕澶氫釜 QQ 鍙枫€傛鏋朵晶锛?

```go
type Account struct {
    ID        string
    SelfID    int64   // 棣栨 get_login_info 鍚庡～鍏?
    Client    *Client
    Router    *Router   // 姣忎釜璐﹀彿鐙珛鐨勪細璇?鍙戦€侀槦鍒?
}
```

瑕佺偣锛?

- **鍙戦€侀槦鍒楁寜 (account, chat) 鍒嗛敭**锛屼笉鍚岃处鍙蜂笉鍏变韩闄愰銆?
- 浜嬩欢鍘婚噸鐨?key 涔熻甯?`account`锛屽惁鍒欎袱涓彿鍦ㄥ悓涓€缇や細浜掔浉鍚冩帀娑堟伅銆?
- 閰嶇疆閲?`[[accounts]]` 鐨勯『搴忎笉褰卞搷琛屼负锛屼絾鏃ュ織閲岃甯?`account=main` 鍓嶇紑銆?

---

## 10. 閲嶈繛涓庡仴搴?

```
鍚姩 鈫?杩炴帴 鈫?鎻℃墜锛坓et_login_info + get_version_info锛?
     鈫?澶辫触锛氭寚鏁伴€€閬?1s/2s/4s鈥?0s锛埪?0% 鎶栧姩锛?
     鈫?鎴愬姛锛氳褰?self_id锛屽惎鍔ㄥ績璺虫鏌?
蹇冭烦锛?5s 娌℃敹鍒颁换浣曞抚 鈫?涓诲姩 ping锛坢eta_event 鎴?get_status锛?
     鈫?涓ゆ鏃犲搷搴?鈫?鍒ゅ畾鍋囨 鈫?涓诲姩鏂紑閲嶈繛
```

- `get_status` 杩斿洖 `{online, good}`锛屽彲浠ユ嬁鏉ュ仛 WebUI 涓婄殑鍋ュ悍鐏€?
- 閲嶈繛鎴愬姛鍚?*蹇呴』閲嶆柊鎷変竴娆?`get_login_info`**锛宍self_id` 鍙兘鍙樸€?

---

## 11. 鏈湴寮€鍙戜笌娴嬭瘯

**涓嶈姣忔鏀瑰姩閮藉紑鐪?QQ銆?* 鍐欎竴涓?mock OneBot 鏈嶅姟绔細

```
tools/mock-onebot/
  main.go          # 璧?WS :3001锛屾寜鑴氭湰鎺ㄤ簨浠?
  fixtures/
    group-message.json
    poke.json
    recall.json
```

鑳藉姏锛?

- 鎸夋枃浠堕『搴忔帹浜嬩欢锛屾敮鎸?sleep 闂撮殧銆?
- 璁板綍鎵€鏈?`Call` 璇锋眰鍒?`calls.jsonl`锛屾祴璇曟柇瑷€鐢ㄣ€?
- 鍙敞鍏?涓婃父鍗℃""retcode 100""鏂嚎"涓夌鏁呴殰銆?

杩欎竴涓伐鍏疯兘鐪佹帀 80% 鐨勮仈璋冩椂闂达紝**M1 灏辫鍋?*銆?

---

## 12. 鍧戞竻鍗?

1. **QQ 瀹㈡埛绔繀椤诲厛鐧诲綍**銆係nowLuma 鏄ˉ鎺ワ紝QQ 娌＄櫥褰曞氨浠€涔堥兘鏀朵笉鍒般€係nowLuma WebUI锛?099锛夎兘鐪嬪埌 QQ 杩涚▼鐘舵€併€?
2. **`message_sent` 浜嬩欢**锛氫笉涓㈠純浼氬嚭鐜?鏈哄櫒浜鸿嚜闂嚜绛?銆?
3. **澶氬疄渚嬬鍙ｅ亸绉?*锛氱浜屼釜 SnowLuma 瀹炰緥榛樿 `3001+100 = 3101`锛屼袱涓鏋堕兘杩?3001 浼氬鑷村悓涓€鏉℃秷鎭澶勭悊涓ら亶銆?
4. **浠ょ墝鍒嗕袱绉?*锛歐S 鍜?HTTP 鐨?token 鍙兘涓嶅悓锛屽埆鍙厤涓€涓€?
5. **鎵╁睍鎺ュ彛涓嶇ǔ瀹?*锛歚_` 鍓嶇紑鐨勬帴鍙ｉ殢鏃跺彲鑳藉彉锛屾彃浠堕噷鐢ㄨ try/catch + 闄嶇骇銆?
6. **`get_cookies` 绛変簬璐﹀彿鎺ョ**锛氶粯璁ょ鐢紝鏃ュ織閲屽嚭鐜拌鎶ヨ銆?
7. **璁稿彲**锛歋nowLuma 鏄潪鍟嗕笟璁稿彲锛涗綘鐨勬鏋惰嚜宸辩敤娌￠棶棰橈紝浣嗗埆鎶婂畠鐨勪簩杩涘埗鎵撳寘杩涘彂甯冪墿銆?
8. **绔彛鍐茬獊**锛?000 甯歌鏈湴寮€鍙戞湇鍔″櫒鍗犵敤锛岃瀹屽厛鍦?WebUI 閲岀‘璁ゅ疄闄呯鍙ｃ€?

---

## 13. 瀵规帴楠屾敹娓呭崟

M1 缁撴潫鍓嶉€愭潯鍕撅細

- [ ] 閰嶇疆閲屽啓 `[[accounts]]`锛岃兘杩炰笂 `ws://127.0.0.1:3001`
- [ ] 甯?token 鍜屼笉甯?token 閮借兘宸ヤ綔
- [ ] `get_login_info` 鎷垮埌 `self_id`锛屾棩蹇楅噷鎵撳嵃
- [ ] 缇ゆ秷鎭€佺鑱婃秷鎭兘鑳芥敹鍒板苟褰掍竴鍖?
- [ ] `message_sent` 琚涪寮?
- [ ] 鏂紑 SnowLuma 鍚庤嚜鍔ㄩ噸杩烇紙鎷?30 绉掑啀鎭㈠锛?
- [ ] `send_group_msg` 鑳藉彂鏂囧瓧 + 鍥剧墖
- [ ] `retcode != 0` 鏃惰繑鍥炴槑纭?error
- [ ] 鍚屼竴鏉℃秷鎭笉浼氬洖澶嶄袱娆★紙鍘婚噸鐢熸晥锛?
- [ ] mock 鏈嶅姟绔兘璺戦€氬叏娴佺▼

