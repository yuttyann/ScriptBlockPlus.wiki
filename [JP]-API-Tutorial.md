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
    <version>v2.0.0</version>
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
　　　implementation 'com.github.yuttyann:ScriptBlockPlus:v2.0.0'
　}
```
## APIの取得
詳細はこちら->[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)
```java
ScriptBlockAPI sbapi = ScriptBlock.getInstance().getAPI();
```

## APIの使用(簡単な例)
**スクリプトが存在するかチェックする。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
boolean hasPath = se.hasPath();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
boolean hasPath = sf.hasPath();
```

**スクリプトを実行する。**
```java
sbapi.scriptRead(Player player, Location location, ScriptType scriptType, int index);
```

**スクリプトの作者を取得する。**
```java
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
List<String> authors = sf.getAuthors(boolean isMinecraftID);
```

**スクリプトを作成(create)、追加する。(add)**
```java
SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
se.create(Player player, Location location, String script);

SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
se.add(Player player, Location location, String script);
```

**スクリプトを削除する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
se.remove(Player player, Location location);

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
sf.remove();
```

**変更を保存する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
se.save();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
sf.save();
```

## Eventの追加
```java
// 物がブロックに当たった場合にスクリプトを実行するという処理の実装例です。
//ScriptListener.java を継承することが基本的な前提
public class ScriptHitListener extends ScriptListener {

	public static final ScriptType HIT = new ScriptType("hit"); // ScriptType を生成

	public ScriptHitListener(Plugin plugin) {
		super(plugin, HIT);
	}

	@EventHandler // 物が当たった時のイベント
	public void onProjectileHitEvent(ProjectileHitEvent event) {
		Entity entity = event.getEntity();
		if (entity instanceof Player) {
			Block block = event.getHitBlock();
			Location location = block.getLocation();
                        // 指定座標にスクリプトが存在しているのかチェック
			if (mapManager.containsCoords(scriptType, location)) { 
				Player player = (Player) entity;
				ScriptHitEvent hitEvent = new ScriptHitEvent(player, block);
				Bukkit.getServer().getPluginManager().callEvent(hitEvent); //ScriptHitEvent を呼ぶ
				if (hitEvent.isCancelled()) {
					return;
				}
				new ScriptRead(this, player, location).read(0); // スクリプトを実行する
			}
		}
	}
}

// 呼び出されるイベントのクラス
public class ScriptHitEvent extends TriggerEvent {

	public ScriptHitEvent(Player player, Block block) {
		super(player, block);
	}
}
```

## Eventの発生タイミング
[ScriptBlockInteractEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockInteractEvent.java) **(Interactスクリプトが実行された時)**
<br>
[ScriptBlockBreakEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockBreakEvent.java) **(Breakスクリプトが実行された時)**
<br>
[ScriptBlockWalkEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockWalkEvent.java) **(Walkスクリプトが実行された時)**
<br>
[ScriptBlockEditEvent.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/event/ScriptBlockEditEvent.java) **(スクリプトが編集された時。※ツールで編集した場合は発生しない。)**