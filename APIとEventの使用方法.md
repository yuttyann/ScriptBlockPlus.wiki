# **開発者向け API、Eventの使用方法**

## APIの取得
APIの詳しい情報はこちら([ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java))
<pre>
ScriptBlockAPI sbapi = ScriptBlock.instance.getAPI(Block block, ScriptType scriptType);
</pre>

## APIの使用(サンプル)
**スクリプトが存在するかチェックする。**
<pre>
boolean check = sbapi.checkPath();
</pre>

**スクリプトを実行する。**
<pre>
scriptExec(Player player);
</pre>

**スクリプトの作者を取得する。**
<pre>
List<String> authorNames = sbapi.getAuthors(boolean true);
List<String> authorUuids = sbapi.getAuthors(boolean false);
</pre>

**スクリプトを作成、追加する**
<pre>
sbapi.setAuthor(Player player);
sbapi.setLastEdit();
sbapi.setCreateScripts(String script);
sbapi.save();

sbapi.addAuthor(Player player);
sbapi.setLastEdit();
sbapi.addScripts(String script);
sbapi.save();
</pre>

**スクリプトを削除する**
<pre>
sbapi.remove();
sbapi.save();
</pre>

## Eventの発生タイミング
[ScriptBlockInteractEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockInteractEvent.java) **(発生タイミング Interactスクリプトが実行されたとき。)**
<br>
[ScriptBlockBreakEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockBreakEvent.java) **(発生タイミング Breakスクリプトが実行されたとき。)**
<br>
[ScriptBlockWalkEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockWalkEvent.java) **(発生タイミング Moveスクリプトが実行されたとき。)**

## Eventの使用方法
説明は特になしです。
<br>
特殊な機能などは無く、ブロックや座標を取得したり。イベントをキャンセルするとスクリプトの実行がキャンセルされるぐらいです。

## おまけ
**[連携プラグインのクラス](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/collplugin/CollPlugins.java)を作ってあるのでそこから連携プラグインの機能を使用することが出来ます。**