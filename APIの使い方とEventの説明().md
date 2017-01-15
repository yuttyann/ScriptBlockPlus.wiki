APIのメソッドの使い方は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)に書いてあるのでそちらを参照してください。
<br>
呼び出しかたは↓こちら↓ Blockにはスクリプトが設定されているブロックを、scriptTypeはINTERACT、WALKのどちらかを選択してください。
<br>
![](http://gyazo.ingen084.net/data/19fba5fbbf0f0b5beb4b96d144356763.png)
<br>
<br>
**Eventの使用方法、発動タイミング**
<br>
メソッド自体は特殊な物では無いので見ただけでわかると思います。(元のEventより見やすいかも。)
<br>
[ScriptBlockInteractEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockInteractEvent.java)(元Event PlayerInteractEvent)
<br>
[ScriptBlockWalkEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockWalkEvent.java)(元Event PlayerMoveEvent)
<br>
get○○○Event で取得したEventもキャンセルできるはずです。(はず...出来なかったらすいません。)
<br>
発動タイミングはスクリプトが実行された瞬間です。
<br>
Eventをキャンセルすることでスクリプトの実行をキャンセルすることが出来ます。
<br>
いろいろガバガバですが以上です。(説明が面倒くさいだけです。)
<br>
<br>
**おまけ**
<br>
[連携プラグインのクラス](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/collplugin/CollPlugins.java)を作ってあるのでそこから連携プラグインの機能を使用することが出来ます。