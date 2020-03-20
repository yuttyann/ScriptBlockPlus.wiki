# **別の記事**
ScriptTypeの追加はこちら([ScriptTypeの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/ScriptTypeの追加方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptRead)](ObjectMapの使い方(SBPlayer、ScriptRead)))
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

## プロジェクトへの追加 [![](https://jitpack.io/v/yuttyann/ScriptBlockPlus.svg)](https://jitpack.io/#yuttyann/ScriptBlockPlus)
### Maven
```xml
  <repositories>
    <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
    </repository>
  </repositories>

  <dependency>
    <groupId>com.github.yuttyann</groupId>
    <artifactId>ScriptBlockPlus</artifactId>
    <version>v1.8.6</version>
  </dependency>
```
### Gradle
```gradle
　allprojects {
　　　repositories {
　　　　　...
　　　　　maven { url 'https://jitpack.io' }
　　　}
　}

　dependencies {
　　　implementation 'com.github.yuttyann:ScriptBlockPlus:v1.8.6'
　}
```
## APIの取得
APIの詳しい情報はこちら([ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java))
```java
ScriptBlockAPI sbapi = ScriptBlock.getInstance().getAPI();
```

## APIの使用(簡単な例)
**スクリプトが存在するかチェックする。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(Location location, ScriptType scriptType);
boolean checkPath = se.checkPath();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
boolean checkPath = sf.checkPath();
```

**スクリプトを実行する。**
```java
sbapi.scriptRead(Player player, Location location, ScriptType scriptType, int index);
```

**スクリプトの作者を取得する。**
```java
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
List<String> authors = sf.getAuthors(boolean isName);
```

**スクリプトを作成(create)、追加する。(add)**
```java
SBEdit se = sbapi.getSBEdit(Location location, ScriptType scriptType);
se.create(Player player, String script);

SBEdit se = sbapi.getSBEdit(Location location, ScriptType scriptType);
se.add(Player player, String script);
```

**スクリプトを削除する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(Location location, ScriptType scriptType);
se.remove(Player player);

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
sf.remove();
```

**変更を保存する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(Location location, ScriptType scriptType);
se.save();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
sf.save();
```

## Eventの発生タイミング
[ScriptBlockInteractEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockInteractEvent.java) **(発生タイミング Interactスクリプトが実行された時)**
<br>
[ScriptBlockBreakEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockBreakEvent.java) **(発生タイミング Breakスクリプトが実行された時)**
<br>
[ScriptBlockWalkEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockWalkEvent.java) **(発生タイミング Walkスクリプトが実行された時)**
<br>
[ScriptBlockEditEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockEditEvent.java) **(発生タイミング スクリプトが編集された時。但し、ツールで編集した場合は発生しない。)**

## Eventの追加
```java
//実装例なので、適当な命名 「Hoge」
//物がブロックに当たった場合にスクリプトを実行するという処理
//ScriptListener.java を継承することが基本的な前提
public class HogeListener extends ScriptListener {

	public static final ScriptType HOGE = new ScriptType("hoge"); // ScriptType を生成

	public HogeListener(Plugin plugin) {
		super(plugin, HOGE);
	}

	@EventHandler // ブロックに物が当たった時のイベント
	public void onProjectileHitEvent(ProjectileHitEvent event) {
		Entity entity = event.getEntity();
		if (entity instanceof Player) {
			Block block = event.getHitBlock();
			Location location = block.getLocation();
			if (mapManager.containsCoords(scriptType, location)) { // 指定座標にスクリプトが存在しているのかチェック
				Player player = (Player) entity;
				HogeEvent hogeEvent = new HogeEvent(player, block);
				Bukkit.getServer().getPluginManager().callEvent(hogeEvent); //HogeEvent を呼ぶ
				if (hogeEvent.isCancelled()) {
					return;
				}
				new ScriptRead(this, player, location).read(0); // スクリプトを実行する
			}
		}
	}
}

// トリガーの実行イベントを作る場合は TriggerEvent.java を継承するとスムーズに作ることが可能
public class HogeEvent extends TriggerEvent {

	public HogeEvent(Player player, Block block) {
		super(player, block);
	}
}
```

## おまけ
**[連携プラグインのクラス](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/hook/HookPlugins.java)を作ってあるのでそこから連携プラグインの機能を使用することが出来ます。**