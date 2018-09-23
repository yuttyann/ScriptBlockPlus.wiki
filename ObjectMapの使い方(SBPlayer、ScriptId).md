書きかけ
# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptId)](ObjectMapの使い方(SBPlayer、ScriptId)))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))



## 開発者向け ObjectMapの使用方法
メソッド等の詳しい情報は[ObjectMap.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/ObjectMap.java)をご覧ください。

## ObjectMapの取得（SBPlayerの場合）
<pre>
SBPlayer sbPlayer = SBPlayer.fromPlayer(Player player);、SBPlayer.fromUUID(UUID uuid);
ObjectMap objectMap = sbPlayer.getObjectMap();
</pre>

## ObjectMapの取得（ScriptIdの場合）
[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法)に継承されているため、
BaseOption内のgetScriptRead()から取得可能です。