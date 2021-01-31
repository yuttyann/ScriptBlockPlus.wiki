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

### 記述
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
| Command | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; run &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt;** | 指定した座標のスクリプトを実行します。|

### Edit and View scripts
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
オプションを指定する際は、`括弧([...])`で囲むことで複数指定することが可能です。  
`(例: [@player &aHEAL!!] [@bypass /heal])`
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** | スクリプトを作成します。<br>`以前の設定を削除し、上書きする形で作成を行います。`|
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** | スクリプトを追加します。<br>`設定をそのままに、指定したオプションのみ追加します。`|
| **/sbp &lt;scriptkey&gt; remove** | スクリプトを削除します。<br>`クールタイム等を含めた全ての設定を削除します。`|
| **/sbp &lt;scriptkey&gt; view** | スクリプトの設定を表示します。|

### Make the script work with Redstone
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; redstone &lt;needs&gt; [filter] [selector]** |スクリプトが動力で動作するか設定します。|

### Paste the script into the selected area
最初に、任意のブロックを対象に`Script Editor`を使用してコピーを行ってください。  
その後`Block Selector`で範囲選択を行い、ペーストを行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector paste &lt;pasteonair&gt; [overwrite]** | 選択範囲にスクリプトをペーストします。|

### Delete scripts in the selected range
`Block Selector`で範囲選択を行い、削除を行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector remove** | 選択範囲のスクリプトを削除します。|

Tools
-----------

### Getting the tools
| コマンド | 説明 |
|:---|:---|
| **/sbp tool** |実行者に補助ツールを配布します。|

### Block Selector
**[範囲選択を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L27)です。**  

### Script Editor
**[スクリプトの編集を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L36)です。**  
[選択した範囲内にスクリプトをペースト](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#%E9%81%B8%E6%8A%9E%E3%81%97%E3%81%9F%E7%AF%84%E5%9B%B2%E5%86%85%E3%81%AE%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%AE%E3%82%B3%E3%83%94%E3%83%BC%E3%83%9A%E3%83%BC%E3%82%B9%E3%83%88)したい場合は、`Script Editor`でコピーを行ってから実行してください。

### Script Viewer
**[周囲のスクリプトを検索するツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L45)です。**  
[**`ProtocolLib`**](https://www.spigotmc.org/resources/protocollib.1997/)を導入することで、高性能な検索機能を使用することができます。  
| 状況 | 説明 |
|:---|:---|
| **ProtocolLib導入時** |プレイヤーを中心とした周囲`20m`以内のスクリプトを検索します。<br>`空気ブロック`は`青`、`それ以外のブロック`は`緑`に発光して表示されます。<br>**発光していないブロックを検索して表示するため、負荷はそれほど掛かりません。**|
| **ProtocolLib非導入時** |プレイヤーを中心とした周囲`10m`以内のスクリプトを検索します。<br>`空気ブロック`は`水色`、`それ以外のブロック`は`黄緑`のパーティクルが発生します。<br>**0.5秒毎に、大量のパーティクルを送信しているためそれなりに負荷が掛かります。**|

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

[`config.yml`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml)の[`OptionPermission`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L38)を有効にしている場合は、
オプションの実行に[権限](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%83%91%E3%83%BC%E3%83%9F%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3)が要求されます。  
**要求される権限:** `scriptblockplus.option.<optionid>`
| 引数 | 説明 |
|:---:|:---|
| **&lt;optionid&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧の`ID`を参照してください。|