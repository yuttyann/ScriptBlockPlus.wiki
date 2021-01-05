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
    <version>v2.0.4</version>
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
　　　implementation 'com.github.yuttyann:ScriptBlockPlus:v2.0.4'
　}
```
## APIの取得
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
```java
ScriptBlockAPI sbapi = ScriptBlock.getInstance().getAPI();
```

## APIの使用（簡易的な物です。）
**スクリプトが存在するかチェックする。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptType scriptType);
boolean has = se.has();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
boolean has = sf.has();
```

**スクリプトを実行する。**
```java
sbapi.scriptRead(Player player, Location location, ScriptType scriptType, int index);
```

**スクリプトの作者を取得する。**
```java
SBFile sf = sbapi.getSBFile(Location location, ScriptType scriptType);
List<UUID> author = sf.getAuthor();
```

**スクリプトを作成、追加する。**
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


**トリガーを追加する（[改善予定](https://github.com/yuttyann/ScriptBlockPlus/tree/master/src/main/java/com/github/yuttyann/scriptblockplus/listener/trigger)）**
```java
public class HogeListener implements Listener {

    public static final ScriptType HOGE = new ScriptType("hoge"); // トリガーを生成（インスタンスを作成した時点で登録される）


    // スクリプトの実行例
    @EventHandler
    public void onHoge(HogeEvent event) {
        Block block = event.getBlock();
        Location location = block.getLocation();
        if (BlockScriptJson.has(location, HOGE)) { // スクリプトが存在するのかチェックを行う。
            Player player = event.getPlayer();
            ScriptBlockHogeEvent hogeEvent = new ScriptBlockHogeEvent(player, block); // スクリプトを実行したというイベントを送る
            Bukkit.getServer().getPluginManager().callEvent(hogeEvent);
            if (hogeEvent.isCancelled()) {
                return;
            }
            if (!Permission.has(player, HOGE, false)) { // パーミッションチェック
                SBConfig.NOT_PERMISSION.send(player);
                return;
            }
            new ScriptRead(player, location, HOGE).read(0); // スクリプトを実行する
        }
    }
}

// 呼び出されるイベントの例
public class ScriptBlockHogeEvent extends TriggerEvent { // TriggerEvent というクラスを継承する

    public ScriptBlockHogeEvent(Player player, Block block) {
        super(player, block);
    }
}
```
<details>
    <summary name="place-d">トリガーを追加する(v2.0.5で追加予定)</summary>

トリガーの詳細 &lt;[TriggerListener.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/listener/TriggerListener.java)&gt;  
トリガーの実装例 &lt;[listener/trigger/****Trigger.java](https://github.com/yuttyann/ScriptBlockPlus/tree/master/src/main/java/com/github/yuttyann/scriptblockplus/listener/trigger)&gt;  
```java
// 追加
TriggerListener.register(new HogeTrigger(plugin));

// 実装
public class HogeTrigger extends TriggerListener<HogeBlockEvent> {

    public static final ScriptType HOGE = new ScriptType("hoge");

    public HogeTrigger(@NotNull Plugin plugin) {
        super(plugin, HOGE, EventPriority.NORMAL);
    }

    @Override
    @Nullable
    protected Trigger create(@NotNull HogeBlockEvent event) {
        return new Trigger(event.getPlayer(), event.getBlock(), event);
    }

    @Override
    @NotNull
    protected Result handle(@NotNull Trigger trigger) {
        switch (trigger.getProgress()) {
            case PERM:
                break;
            case EVENT:
                Optional<TriggerEvent> triggerEvent = trigger.getTriggerEvent();
                // 処理
                break;
            case READ:
                Optional<ObjectMap> tempMap = trigger.getTempMap();
                // 処理
                break;
        }
        return super.handle(trigger); // デフォルトの"Result.SUCCESS"を返す
    }
}
```

</details>