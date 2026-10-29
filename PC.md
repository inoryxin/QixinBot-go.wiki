> 来源：主仓库 `PC.md`（由 tools\sync-wiki.ps1 同步，改手册请改源文件）

# 鐢佃剳绠″锛圥C Agent + 鐢佃剳鎻掍欢锛?

鎶婂師鏉ョ殑 `pc-status`锛堢姸鎬?鎴浘锛夊拰 `dsh-mode`锛堝敜閱?DSH銆佹帴绠?QQ锛夊悎骞舵垚锛?

```
PC 涓婁竴涓▼搴忥細C:\Users\anzu\.dsh\bin\pc-agent.exe锛圙o锛?
妗嗘灦涓€涓彃浠讹細dist/pc
```

## PC 绔?

瀹夎/鏇存柊锛堜笉闇€瑕佺鐞嗗憳锛夛細

```powershell
powershell -ExecutionPolicy Bypass -File tools\pc-agent\install.ps1
```

瀹冧細锛?

- 缂栬瘧鍒板伐浣滃尯澶栫殑 `C:\Users\anzu\.dsh\bin\pc-agent.exe`锛堥伩鍏?Low IL锛?
- 鍐欏叆 `Startup\PCAgent.lnk`锛岀櫥褰曡嚜鍚?
- 淇濈暀/鐢熸垚 `C:\Users\anzu\.dsh\bin\token.txt`
- 鐩戝惉 `0.0.0.0:3097`

token 蹇呴』鏄惧紡鎻愪緵锛坄-token` 鍙傛暟鎴?`PC_AGENT_TOKEN` 鐜鍙橀噺锛夛紝
娌℃湁灏辨嫆缁濆惎鍔ㄢ€斺€旀簮鐮侀噷娌℃湁榛樿鍊笺€俙install.ps1` 棣栨浼氶殢鏈虹敓鎴?
`token.txt`锛涘綋鍓嶉儴缃茬殑 token 鏄?`pc-7f3a91c2`锛宍pc` 鎻掍欢璁剧疆閲屼篃鏄畠銆?
瑕佽疆鎹㈠氨鏀?`token.txt`锛屽悓鏃舵敼鎻掍欢璁剧疆閲岀殑 `agentToken`銆?

## 杩涘叆澶ц偉楸兼ā寮忕殑瀹屾暣娴佺▼

鍜屾棫 dsh-mode 涓€鑷达細

1. 鍏堟帰娴?Windows 涓婄殑 PC 绠″锛坄10.0.0.99:3097`锛?
2. 涓嶅湪绾?鈫?鐢?Home Assistant 鏌ョ數鑴戞彃搴э紱娌￠€氱數灏?`switch.turn_on`
3. 绛?Arch 鐨?`22222` 绔彛璧锋潵锛堢害 1 鍒嗛挓锛?
4. 璇锋眰 `http://10.0.0.99:22222/launch?token=111111&app=reboot` 鍒?Windows
5. 绛?Windows 鍚姩銆丳C 绠″涓婄嚎
6. Windows 璧锋潵鍚?Go 绠″鍏堟竻鐞嗘畫鐣?`--profile acp`锛屽啀鐢?`.dsh\dsh-acp-bridge.cmd` 璧?ACP 妗ワ紙甯?`DSH_PROFILE` / `DSH_PROFILE_DIR`锛?
7. 鍐嶆墽琛?`cd /d D:\deepseek\deepseek-harness` 鈫?`pnpm dsh web`锛堜細寮规祻瑙堝櫒锛?
8. 鎻掍欢杩炰笂 ACP锛屾帴绠＄鑱?
9. 濡傛灉 Windows 寮€鐫€浣嗙瀹惰璇潃锛氬厛鐪?3389/445锛岀瓑 PCAgent 蹇嵎鏂瑰紡/浠诲姟鎶婄瀹舵媺鍥炴潵锛屼笉浼氳璧?HA 閲嶅惎

閰嶇疆椤癸細`haUrl`銆乣haToken`銆乣haEntity`銆乣archPort`銆乣archLaunchUrl`銆乣bootTimeoutMs`銆?

## Agent 鎺ュ彛

```text
GET  /healthz
GET  /status          CPU/鍐呭瓨/纾佺洏/鐢垫睜/DSH 鐘舵€?
GET  /screen          褰撳墠灞忓箷 JPEG
GET  /dsh-url         DSH 甯?token 鐨勫湴鍧€
POST /ensure-dsh?web=1   鎸夐渶璧?ACP 妗ワ紙3099锛? pnpm dsh web锛?080锛?
POST /open?url=...       鎵撳紑娴忚鍣?
POST /action?action=shutdown|restart|sleep|hibernate|lock|logoff
POST /shell              token 淇濇姢鐨?PowerShell锛堟彃浠堕粯璁や笉璋冪敤锛?
POST /upload?name=...    涓婁紶鍥剧墖鍒?PC
GET  /file?path=...      璇诲彇 PC 鏂囦欢
```

## QQ 鍛戒护

```text
鐢佃剳                     鐘舵€?
鎴浘                     鎴睆
鐢佃剳鎿嶄綔 閲嶅惎/鐫＄湢/浼戠湢/閿佸睆/娉ㄩ攢
杩涘叆澶ц偉楸兼ā寮?          鍞ら啋 DSH锛岃繛鎺?ACP锛屾帴绠＄鑱?
閫€鍑哄ぇ鑲ラ奔妯″紡 [骞跺叧鏈篯
鏂颁細璇?/ 浼氳瘽鍒楄〃 / 鍒囨崲 n / 鍒囨崲澶ц偉楸?
```

宸ュ叿锛歚get_pc_status`銆乣pc_screenshot`銆乣pc_action`銆乣get_dsh_status`銆?

### 浼氳瘽瑙勫垯

- 榛樿浼氳瘽鍥哄畾涓恒€屽ぇ鑲ラ奔銆嶏紝瀛樺湪 `host.storage` 鐨?`defaultSessionId`
- 閫€鍑洪噸杩涖€乣鍒囨崲澶ц偉楸糮 閮藉洖鍒伴粯璁ゃ€屽ぇ鑲ラ奔銆?
- 鍙湁 `鏂颁細璇漙 鍜?`鍒囨崲 n` 浼氫复鏃跺垏鍒板埆鐨勪細璇濓紝涓嶆敼鍙橀粯璁?
- `浼氳瘽鍒楄〃` 鍙垪 `xin` 宸ヤ綔鍖猴紝鏍囬鏉ヨ嚜 DSH 浼氳瘽缂撳瓨锛屼腑鏂囨樉绀?

### AI 鑱婂ぉ涓嶆彃鍢?

杩涘叆澶ц偉楸兼ā寮忓悗锛宍pc` 浼氬啓 `pc.dsh_active=true`锛汚I 鑱婂ぉ妫€娴嬪埌鍚庯紝绉佽亰鐩存帴璁╀綅锛屼笉浼氬拰 DSH 鎶㈢潃鍥炲銆傞€€鍑烘椂娓呴櫎銆?

### 澶ц偉楸兼ā寮忎笉鍐?AI 璁板繂

杩涘叆澶ц偉楸兼ā寮忓悗锛宍ai-chat` 鐨?`observe_message` 浼氳烦杩囩鑱婏紝涓嶆妸 DSH 鎺ョ鏈熼棿鐨勮亰澶╁啓杩涜蹇嗭紱閫€鍑哄悗鎭㈠姝ｅ父銆?

`杩涘叆/閫€鍑哄ぇ鑲ラ奔妯″紡`銆乣鏂颁細璇漙銆乣浼氳瘽鍒楄〃`銆乣鍒囨崲 n`銆乣鐢佃剳`銆乣鎴浘`銆乣鐢佃剳鎿嶄綔` 杩欎簺鎺у埗鍛戒护鏈韩涔熶笉浼氬啓杩涜蹇嗐€?

### 鍥剧墖鍜屼汉璁?

- QQ 鍙戞潵鐨勫浘鐗囦細涓婁紶鍒?PC锛孌SH 鏀跺埌鐨勬秷鎭噷甯︽湰鍦拌矾寰?
- DSH 鍥炲閲屽嚭鐜?`C:\...\xxx.png` 杩欐牱鐨勬湰鍦板浘鐗囪矾寰勬椂锛屾彃浠朵細璇诲洖鏉ュ彂鍒?QQ
- 杞彂缁?DSH 鐨勬彁绀哄浐瀹氳姹傦細杩欐槸鍦?QQ 涓婂拰鑰佸叕绉佽亰锛屽彧鍥炰竴鏉＄畝鐭秷鎭紝涓嶈鍒楄〃/闀挎钀?

寮€鍏虫満涓嶅湪杩欎釜鎻掍欢閲屽仛鈥斺€旀棩甯稿紑鍏虫満鐢?`home-assistant` 鎻掍欢銆?
鍙湁 `杩涘叆澶ц偉楸兼ā寮廯 浼氬湪妫€娴嬪埌鐢佃剳娌″紑鏃讹紝鑷姩閫氳繃 HA 鎻掑骇閫氱數銆?

## 鐩稿叧鏂囨。

鐜板満璺緞銆佹棩蹇椼€佹祴璇曞懡浠ゅ拰宸茬煡闂瑙?[PC-HANDOFF.md](./PC-HANDOFF.md)銆?

## 鍜屾棫鎻掍欢鐨勫尯鍒?

- 涓嶅啀闇€瑕佸崟鐙窇 `pc-hub`銆乣pc-agent`銆乣dsh-watchdog`銆乣dsh-mode`
- 涓€涓?Go agent 璐熻矗鐘舵€併€佹埅鍥俱€丳C 鎿嶄綔銆丏SH 鍞ら啋
- 涓€涓彃浠惰礋璐?QQ 鍛戒护鍜?DSH 鎺ョ
- DSH 閲嶈繛鐘舵€佸瓨 `host.storage`锛屾鏋堕噸鍚悗鑷姩灏濊瘯鎺ュ洖

## 娉ㄦ剰

- `杩涘叆澶ц偉楸兼ā寮廯 鍙帴绠?*绉佽亰**锛岀兢鑱婁粛璧版櫘閫氭彃浠?
- `鐢佃剳鎿嶄綔` 鍜?`杩涘叆澶ц偉楸兼ā寮廯 鍙厑璁镐富浜猴紙`QIXIN_OWNER`锛変娇鐢?

