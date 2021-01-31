**The main important functions are explained in this section.**

Running the script
-----------

### Overview
It can be executed by [API](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-API-Tutorial) or [Command](), but basically it is executed based on the condition of the ScriptKey.    
`(For example, if you want to execute a script that is set to "interact", you need to click on the target block.)`
| ScriptKey | Description |
|:---:|:---|
| **interact** |When you click on a block.|
| **break** |When you destroy a block.|
| **walk** |When you walked on the block.|
| **hit** |When a projectile hits a block.|

### Redstone
This will only work if you have enabled the [setting to run script in Redstone](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Plugin-Tutorial#make-the-script-work-with-redstone).  
**Searches for players in the surrounding area based on the selector and filters that have been set.**  
`(For example, if "@p" is set, it will search for the nearest player and execute the script on them.)`

Selector
-----------

| Placeholder | Description |
|:---:|:---|
| **&lt;world&gt;** |World name|
| **&lt;online&gt;** |Number of players online|
| **&lt;players&gt;** |Number of players in the world|

### Description
[See this site for more information.](https://minecraft.gamepedia.com/Commands#Target_selectors)

Filter
-----------

| Argment | Description |
|:---|:---|
| **op=`has`** |**OP**の所持、不所持を判定します。<br>`has`には**true**または**false**を記述してください。<br>`true`は**OP**を所持しているプレイヤーが対象です。<br>`false`は**OP**を所持していないプレイヤーが対象です。|
| **perm=`node`** |指定したパーミッションが許可されているのか判定します。<br>`node`には**パーミッションノード**を記述してください。|
| **limit=`number`** |実行回数を制限します。<br>`number`には**整数**を記述してください。|

### Description
Filters can be used to narrow down the results of the selector.  
Basically, it is written in the form of `filter{argument=value}`.  
It is also possible to specify more than one filter by writing `filter{argument=value,argument=value}`.  
`(For example, if "filter{op=true,limit=1} @a[sort=nearest]" is set, it will target the closest player who has the OP.)`

Commands
-----------

### Argments
| Argment | Description |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#scriptkey-%E4%B8%80%E8%A6%A7)の一覧を参照|
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧を参照|
| **&lt;world&gt;** |ワールドの名前|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X座標、Y座標、Z座標|
| **&lt;needs&gt;** |レッドストーンの動力で動作するのかどうか(true / false)|
| **&lt;pasteonair&gt;** |空気ブロックにペーストするのかどうか(true / false)|
| **[filter]** |[フィルター](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC)の詳細を参照|
| **[selector]** |[セレクター](https://minecraft-ja.gamepedia.com/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)の一覧を参照|
| **[overwrite]** |スクリプトを上書きするのかどうか(true / false)|

### Running the script
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; run &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt;** |Executes the Script at the specified coordinates.|

### Edit and View scripts
After executing the command, `Right Click` on any block.  
You can specify multiple Options by enclosing them in parentheses `[...]`.  
`(For example, [@player &aHEAL!!] [@bypass /heal])`
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** |Create a new script to the block.<br>`The previous settings will be deleted and overwritten.`|
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** |Add a new script to the block.<br>`Adds only the specified options, leaving the settings unchanged.`|
| **/sbp &lt;scriptkey&gt; remove** |Remove the script from the block.<br>`Delete all settings, including cool time, etc.`|
| **/sbp &lt;scriptkey&gt; view** |View the script for the block.|

### Make the script work with Redstone
After executing the command, `Right Click` on any block.
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; redstone &lt;needs&gt; [filter] [selector]** |set if the scriptblock works with redstone.|

### Paste the script into the selected area
First, use the `Script Editor` to copy the Script for any block.  
Then use the `Block Selector` to select a range, and execute the command to paste.
| Command | Description |
|:---|:---|
| **/sbp selector paste &lt;pasteonair&gt; [overwrite]** |Paste the script into the selection.|

### Delete scripts in the selected range
Use the `Block Selector` to select a range, and then execute the command to delete it.  
| Command | Description |
|:---|:---|
| **/sbp selector remove** |Delete the script into the selection.|

Tools
-----------

### Getting the tools
| Command | Description |
|:---|:---|
| **/sbp tool** |get the scriptblock tools|

### Block Selector
**[範囲選択を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L27)です。**  

### Script Editor
**[スクリプトの編集を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L36)です。**  
[選択した範囲内にスクリプトをペースト](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#%E9%81%B8%E6%8A%9E%E3%81%97%E3%81%9F%E7%AF%84%E5%9B%B2%E5%86%85%E3%81%AE%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%AE%E3%82%B3%E3%83%94%E3%83%BC%E3%83%9A%E3%83%BC%E3%82%B9%E3%83%88)したい場合は、`Script Editor`でコピーを行ってから実行してください。

### Script Viewer
**[周囲のスクリプトを検索するツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L45)です。**  
[**`ProtocolLib`**](https://www.spigotmc.org/resources/protocollib.1997/)を導入することで、高性能な検索機能を使用することができます。  
| ProtocolLib | Description |
|:---|:---|
| **Enabled** |プレイヤーを中心とした周囲`20m`以内のスクリプトを検索します。<br>`空気ブロック`は`青`、`それ以外のブロック`は`緑`に発光して表示されます。<br>**発光していないブロックを検索して表示するため、負荷はそれほど掛かりません。**|
| **Disabled** |プレイヤーを中心とした周囲`10m`以内のスクリプトを検索します。<br>`空気ブロック`は`水色`、`それ以外のブロック`は`黄緑`のパーティクルが発生します。<br>**0.5秒毎に、大量のパーティクルを送信しているためそれなりに負荷が掛かります。**|

Config
-----------

### SortScripts
If you have enabled [`SortScripts`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L27), the Options will be sorted in the order in which they are registered.  
**This is a useful feature that sorts the Options in the best possible order.**
```
------------------------------------
|   config.yml/SortScripts: true   |
------------------------------------
[@command /heal][@actionbar:You have been healed.][@delay:100] ---> [@delay:100][@actionbar:You have been healed.][@command /heal]

-------------------------------------
|   config.yml/SortScripts: false   |
-------------------------------------
[@command /heal][@actionbar:You have been healed.][@delay:100] ---> No change
```

### OptionPermission

If [`OptionPermission`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L38) is enabled, [Permission](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission#other-permissions) will be required to execute the option.  
**Permission:** `scriptblockplus.option.<optionid>`
| Argment | Description |
|:---:|:---|
| **&lt;optionid&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧の`ID`を参照してください。|