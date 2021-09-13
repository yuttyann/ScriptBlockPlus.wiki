**ここでは主に、説明が必要な機能について解説しています。**

スクリプトの実行
-----------

### 概要
[API](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-API-Tutorial)や[コマンド](#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%AE%E5%AE%9F%E8%A1%8C-1)で実行することもできますが、基本的には**スクリプトキー**の条件を元に実行されます。  
`(例えば"interact"で設定されているスクリプトを実行する場合は、対象のブロックに対してクリックを行う必要があります。)`
| スクリプトキー | 説明 |
|:---:|:---|
| **interact** |対象のブロックをクリックした時|
| **break** |対象のブロックを破壊した時|
| **walk** |対象のブロックの上を歩いた時|
| **hit** |対象のブロックに発射物を当てた時|

### レッドストーンの動力で実行
[レッドストーンの動力でスクリプトを実行する設定](#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E3%83%AC%E3%83%83%E3%83%89%E3%82%B9%E3%83%88%E3%83%BC%E3%83%B3%E3%81%AE%E5%8B%95%E5%8A%9B%E3%81%A7%E5%8B%95%E4%BD%9C%E3%81%99%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)を有効にしている場合のみ実行可能です。  
**設定されているセレクターとフィルターを元に周囲のプレイヤーの検索を行います。**  
`(例えば"@p"が設定されている場合は、最も近いプレイヤー一人を検索してスクリプトを実行させることが出来ます。)`

### オプションの結果の反転
[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の頭文字に **`!`** を追加することで、結果を反転させる事ができます。  
`(例えば"[!$item:stone 1] [@command heal]"を実行した場合は、石を持っていない場合のみコマンドを実行することができます。)`

セレクター
-----------

| プレースホルダ | 説明 |
|:---:|:---|
| **&lt;world&gt;** |ワールド名と置き換えます。|
| **&lt;online&gt;** |サーバーに存在するプレイヤーの数と置き換えます。|
| **&lt;players&gt;** |ワールドに存在するプレイヤーの数と置き換えます。|

### 記述
こちらの[サイト](https://minecraft-ja.gamepedia.com/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#Java_Edition.E3.81.AB.E3.81.8A.E3.81.91.E3.82.8B.E3.82.BF.E3.83.BC.E3.82.B2.E3.83.83.E3.83.88.E3.82.BB.E3.83.AC.E3.82.AF.E3.82.BF.E3.83.BC)を参照してください。

リピート
-----------

| 引数 | 説明 |
|:---|:---|
| **tick=`tick`** |リピートの間隔を設定します。<br>`tick`には**整数**を記述してください。|
| **delay=`tick`** |リピート開始までの時間を設定します。<br>`tick`には**整数**を記述してください。|
| **limit=`number`** |実行回数を制限します。<br>`number`には**整数**を記述してください。|

### 記述
リピートを使用することで、スクリプトを繰り返し実行することができます。  
基本的には`repeat{引数=値}`といった形で記述していきます。  
また`repeat{引数=値,引数=値}`とすることで複数指定することも可能です。  
`(例えば"repeat{tick=20} @p"が設定されている場合は、最も近いプレイヤー一人を対象に、1秒毎にスクリプトを実行します。)`

フィルター
-----------

| 引数 | 説明 |
|:---|:---|
| **op=`has`** |**OP**の所持、不所持を判定します。<br>`has`には**true**または**false**を記述してください。<br>`true`は**OP**を所持しているプレイヤーが対象です。<br>`false`は**OP**を所持していないプレイヤーが対象です。|
| **perm=`node`** |指定したパーミッションが許可されているのか判定します。<br>`node`には**パーミッションノード**を記述してください。|
| **limit=`number`** |実行回数を制限します。<br>`number`には**整数**を記述してください。|

### 記述
フィルターを使用することで、セレクターの結果を限定することができます。  
基本的には`filter{引数=値}`といった形で記述していきます。  
また`filter{引数=値,引数=値}`とすることで複数指定することも可能です。  
`(例えば"filter{op=true,limit=1} @a[sort=nearest]"が設定されている場合は、OP持ちの最も近いプレイヤー一人を対象にします。)`

コマンド
-----------

### 引数
| 引数名 | 説明 |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#scriptkey)を参照|
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)を参照|
| **&lt;world&gt;** |ワールドの名前|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X座標、Y座標、Z座標|
| **&lt;needs&gt;** |レッドストーンの動力で動作するのかどうか(true / false)|
| **[pasteonair]** |空気ブロックにペーストするのかどうか(true / false)|
| **[player]** |プレイヤーネーム|
| **[repeat]** |[リピート](#リピート)を参照|
| **[filter]** |[フィルター](#フィルター)の詳細を参照|
| **[selector]** |[セレクター](#セレクター)を参照|
| **[overwrite]** |スクリプトを上書きするのかどうか(true / false)|

### スクリプトの実行
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; run [player] &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt;** | 指定した座標のスクリプトを実行します。|

### スクリプトの編集、表示
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
オプションを指定する際は、`括弧([...])`で囲むことで複数指定することが可能です。  
`(例: [@player &aHEAL!!] [@bypass /heal])`
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** | スクリプトを作成します。<br>`以前の設定を削除し、上書きする形で作成を行います。`|
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** | スクリプトを追加します。<br>`設定をそのままに、指定したオプションのみ追加します。`|
| **/sbp &lt;scriptkey&gt; remove** | スクリプトを削除します。<br>`クールタイム等を含めた全ての設定を削除します。`|
| **/sbp &lt;scriptkey&gt; view** | スクリプトの設定を表示します。|

### スクリプトをレッドストーンの動力で動作するようにする
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; redstone &lt;needs&gt; [repeat] [filter] [selector]** |スクリプトが動力で動作するか設定します。|

### 選択した範囲内にスクリプトをペースト
最初に、任意のブロックを対象に`Script Editor`を使用してコピーを行ってください。  
その後`Block Selector`で範囲選択を行い、ペーストを行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector paste [pasteonair] [overwrite]** | 選択範囲にスクリプトをペーストします。|

### 選択した範囲内のスクリプトの削除
`Block Selector`で範囲選択を行い、削除を行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector remove** | 選択範囲のスクリプトを削除します。|

補助ツール
-----------

### ツールの取得
| コマンド | 説明 |
|:---|:---|
| **/sbp tool** |実行者に補助ツールを配布します。|

### Block Selector
**[範囲選択を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/ja.yml#L23)です。**  

### Script Editor
**[スクリプトの編集を行うツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/ja.yml#L32)です。**  
[選択した範囲内にスクリプトをペースト](#%E9%81%B8%E6%8A%9E%E3%81%97%E3%81%9F%E7%AF%84%E5%9B%B2%E5%86%85%E3%81%AB%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E3%83%9A%E3%83%BC%E3%82%B9%E3%83%88)したい場合は、`Script Editor`でコピーを行ってから実行してください。

### Script Viewer
**[周囲のスクリプトを検索するツール](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/ja.yml#L41)です。**  
| [NMS](https://sodocumentation.net/bukkit/topic/9576/nms) | 説明 |
|:---|:---|
| **存在する場合** |プレイヤーを中心とした周囲`15m`以内のスクリプトを検索します。<br>`空気ブロック`は`青`、`それ以外のブロック`は`緑`に発光して表示されます。<br>**発光していないブロックを検索して表示するため、負荷はそれほど掛かりません。**|
| **存在しない場合** |プレイヤーを中心とした周囲`10m`以内のスクリプトを検索します。<br>`空気ブロック`は`水色`、`それ以外のブロック`は`黄緑`のパーティクルが発生します。<br>**0.5秒毎に、大量のパーティクルを送信しているためそれなりに負荷が掛かります。**|

コンフィグ
-----------

### SortScripts
[`SortScripts`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config/ja.yml#L32)を有効にしている場合は、
登録されているオプションの順にソートしていきます。  
**最適な順番で、オプションのソートを行ってくれる便利な機能です。**
```
------------------------------------
|   config.yml/SortScripts: true   |
------------------------------------
[@command /heal][@actionbar:メッセージ][@delay:100] --実行--> [@delay:100][@actionbar:メッセージ][@command /heal] 

-------------------------------------
|   config.yml/SortScripts: false   |
-------------------------------------
[@command /heal][@actionbar:メッセージ][@delay:100] --実行--> 変化無し
```

### OptionPermission

[`OptionPermission`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config/ja.yml#L48)を有効にしている場合は、
オプションの実行に[権限](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%83%91%E3%83%BC%E3%83%9F%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3)が要求されます。  
**要求される権限:** `scriptblockplus.option.<optionid>`
| 引数 | 説明 |
|:---:|:---|
| **&lt;optionid&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧の`ID`を参照してください。|