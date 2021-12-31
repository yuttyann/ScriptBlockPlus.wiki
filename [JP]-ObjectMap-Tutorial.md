## 概要
[SBPlayer.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/SBPlayer.java)と[ScriptRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptRead.java)から取得できる。
<br />
ObjectMapは[Map](https://docs.oracle.com/javase/jp/8/docs/api/java/util/Map.html)のように要素を格納することができます。
<br />
クラスの詳細 &lt;[ObjectMap.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/player/ObjectMap.java)&gt;

## SBPlayerによる取得
プレイヤー個別に要素を格納、取り出すことができます。  
プレイヤーがログアウトした場合に初期化されます。
```java
SBPlayer sbPlayer = ScriptBlock.getSBPlayer(Player player) または ScriptBlock.getSBPlayer(UUID uuid);
ObjectMap objectMap = sbPlayer.getObjectMap();
```

## ScriptReadによる取得
一時的なデータを扱います（保持している要素はすべてのスクリプトの実行が終了した際に初期化されます。）
```
初期化までのプロセス
ScriptRead 生成
↓
ObjectMap 生成
↓
ScriptRead.read 実行
↓
EndProcess 実行
↓
ObjectMap.clear 実行
```
メソッドの詳細 &lt;[BaseOption.java/getTempMap](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java#L91)&gt;