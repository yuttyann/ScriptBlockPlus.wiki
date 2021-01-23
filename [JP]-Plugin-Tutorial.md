(編集中、プラグイン自体の使い方を書いていきます。次回アップデートまでには完成予定)

主なコマンド
-----------

### 引数
| 引数名 | 説明 |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#scriptkey-%E4%B8%80%E8%A6%A7)の一覧を参照|
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧を参照|
| **&lt;pasteonair&gt;** |空気ブロックにペーストするのかどうか(true / false)|
| **[filter]** |セレクターの結果を指定した引数で選別する|
| **[selector]** |[ターゲットセレクター](https://minecraft-ja.gamepedia.com/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)|
| **[overwrite]** |スクリプトを上書きするのかどうか(true / false)|

### スクリプトの編集、表示
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
オプションを指定する際は、`括弧([...])`で囲むことで複数指定することが可能です。  
`(例: [@player &aHEAL!!] [@bypass heal])`
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** | スクリプトを作成します。<br>`以前の設定を削除し、上書きする形で作成を行います。`|
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** | スクリプトを追加します。<br>`設定をそのままに、指定したオプションのみ追加します。`|
| **/sbp &lt;scriptkey&gt; remove** | スクリプトを削除します。<br>`クールタイム等を含めた全ての設定を削除します。`|
| **/sbp &lt;scriptkey&gt; view** | スクリプトの設定を表示します。|

### スクリプトをレッドストーン動力で動作するようにする
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; redstone &lt;needs&gt; [filter] [selector]** |スクリプトが動力で動作するか設定します。|

### 選択した範囲内のスクリプトのコピー＆ペースト
最初に、任意のブロックを対象に`Script Editor`を使用してコピーを行ってください。  
その後`Block Selector`で範囲選択を行い、ペーストを行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector paste &lt;pasteonair&gt; [overwrite]** | 選択範囲にスクリプトをペーストします。|

### 選択した範囲内のスクリプトの削除
`Block Selector`で範囲選択を行い、削除を行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp selector remove** | 選択範囲のスクリプトを削除します。|

セレクター
-----------

| プレースホルダ | 説明 |
|:---:|:---|
| **&lt;world&gt;** |ワールド名と置き換えます。|
| **&lt;online&gt;** |サーバーに存在するプレイヤーの数と置き換えます。|
| **&lt;players&gt;** |ワールドに存在するプレイヤーの数と置き換えます。|

### 概要
こちらの[サイト](https://minecraft-ja.gamepedia.com/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)を参照してください。