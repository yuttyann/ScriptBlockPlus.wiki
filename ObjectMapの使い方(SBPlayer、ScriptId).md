書きかけ
# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))

## ObjectMapの概要
[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/SBPlayer.java)と[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)から取得できる。
<br />
ObjectMapはMapの役割を果たしており、プレイヤー個別にデータを保持させることができます。
<br />
また、ScriptReadに継承されているObjectMapはScriptIdを内包しておりスクリプトの実行をするたびに生成され、
<br />
データが重複しない、実行終了後保存したデータを初期化等一時的なデータの使用において極めて優秀な利点が存在します。
<br />
<br />
メソッド等の詳しい情報は[ObjectMap.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/ObjectMap.java)をご覧ください。

## ObjectMapの取得(SBPlayerの場合)
<pre>
SBPlayer sbPlayer = SBPlayer.fromPlayer(Player player) or SBPlayer.fromUUID(UUID uuid);
ObjectMap objectMap = sbPlayer.getObjectMap();
</pre>

## ObjectMapの取得(ScriptIdの場合)
[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)に継承されているため、
BaseOption内のgetScriptRead()から取得可能です。