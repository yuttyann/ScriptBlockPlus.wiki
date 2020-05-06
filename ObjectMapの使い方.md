## ObjectMapの概要
[SBPlayer.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/SBPlayer.java)と[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)から取得できる。
<br />
ObjectMapは[Map](https://docs.oracle.com/javase/jp/8/docs/api/java/util/Map.html)のようにデータを保持させることができます。
<br />
<br />
詳細はこちら->[ObjectMap.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/ObjectMap.java)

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
同時にスクリプトを実行しても内部データを重複させずに保持させることができます。
<br />
<br />
[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)に継承されているため、
BaseOption内のgetScriptRead()から取得可能です。
<br>
使い方の例としてはオプション内で一時的なデータを保存して、
<br>
エンドプロセスや別のオプションで保存したデータを利用する等です。