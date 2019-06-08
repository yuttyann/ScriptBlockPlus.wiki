# **別の記事**
ScriptTypeの追加はこちら([ScriptTypeの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/ScriptTypeの追加方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptId)](ObjectMapの使い方(SBPlayer、ScriptId)))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))

## APIの記述ミス v1.7.0
現在の最新v1.7.0において、SBEdit.javaの記述方法に若干のミスがあります。<br>
次のバージョンで修正する予定ですが、これ関連で不具合などの問題はありません。 

## APIの取得
APIの詳しい情報はこちら([ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java))
<pre>
ScriptBlockAPI sbapi = ScriptBlock.getInstance().getAPI();
</pre>

## APIの使用(簡単な例)
**スクリプトが存在するかチェックする。**
<pre>
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType, Location location);
boolean checkPath = se.checkPath();

【SBFile】
SBFile sf = sbapi.getSBFile(ScriptType scriptType, Location location);
boolean checkPath = sf.checkPath();
</pre>

**スクリプトを実行する。**
<pre>
sbapi.scriptRead(Player player, ScriptType scriptType, Location location, int index);
</pre>

**スクリプトの作者を取得する。**
<pre>
SBFile sf = sbapi.getSBFile(ScriptType scriptType, Location location);
List&lt;String&gt; authors = sf.getAuthors(boolean isName);
</pre>

**スクリプトを作成(create)、追加する。(add)**
<pre>
SBEdit se = sbapi.getSBEdit(ScriptType scriptType, Location location);
se.create(Player player, Location location, String script);

SBEdit se = sbapi.getSBEdit(ScriptType scriptType, Location location);
se.add(Player player, Location location, String script);
</pre>

**スクリプトを削除する。**
<pre>
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType, Location location);
se.remove(Player player, Location location);

【SBFile】
SBFile sf = sbapi.getSBFile(ScriptType scriptType, Location location);
sf.remove();
</pre>

**変更を保存する。**
<pre>
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType, Location location);
se.save();

【SBFile】
SBFile sf = sbapi.getSBFile(ScriptType scriptType, Location location);
sf.save();
</pre>

## Eventの発生タイミング
[ScriptBlockInteractEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockInteractEvent.java) **(発生タイミング Interactスクリプトが実行された時)**
<br>
[ScriptBlockBreakEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockBreakEvent.java) **(発生タイミング Breakスクリプトが実行された時)**
<br>
[ScriptBlockWalkEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockWalkEvent.java) **(発生タイミング Walkスクリプトが実行された時)**
<br>
[ScriptBlockEditEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockEditEvent.java) **(発生タイミング スクリプトが編集された時。但し、ツールで編集した場合は発生しない。)**

## Eventの使用方法
説明は特になしです。
<br>
特殊な機能などは無く、ブロックや座標を取得したり。イベントをキャンセルするとスクリプトの実行がキャンセルされるぐらいです。

## おまけ
**[連携プラグインのクラス](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/hook/HookPlugins.java)を作ってあるのでそこから連携プラグインの機能を使用することが出来ます。**