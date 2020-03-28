# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ScriptTypeの追加はこちら([ScriptTypeの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/ScriptTypeの追加方法))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
オプションの詳細はこちら([オプションの記述方法と詳細](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細))
<br />
コマンドとパーミッションはこちら([コマンドとパーミッション](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション))
<br />
言語ファイルの追加方法はこちら([新しい言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/新しい言語ファイルの追加方法))

## ObjectMapの概要
[SBPlayer.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/SBPlayer.java)と[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)から取得できる。
<br />
ObjectMapは[Map](https://docs.oracle.com/javase/jp/8/docs/api/java/util/Map.html)のようにデータを保持させることができます。
<br />
メソッド等の詳しい情報は[ObjectMap.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/ObjectMap.java)をご覧ください。

## ObjectMapの取得(SBPlayerの場合)
プレイヤー個別にデータを管理することができます。
<br />
ObjectMapを使用することで、Map<UUID, xxx>等を書く必要が無くなります。
```java
SBPlayer sbPlayer = SBPlayer.fromPlayer(Player player) or SBPlayer.fromUUID(UUID uuid);
ObjectMap objectMap = sbPlayer.getObjectMap();
```

## ObjectMapの取得(ScriptReadの場合)
一時的なデータを扱います。(スクリプト実行終了後、自動的に初期化)
<br />
ScriptReadに継承されているObjectMapはUUIDを内包しておりスクリプトの実行をするたびに生成され、
<br />
同時にスクリプトを実行しても、内部データを重複させずに保持されることができます。
<br />
<br />
[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)に継承されているため、
BaseOption内のgetScriptRead()から取得可能です。
<br>
使い方の例としてはオプション内で一時的なデータを保存し、
<br>
エンドプロセスで保存したデータを利用する等です。