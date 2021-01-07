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
    <version>v2.0.5</version>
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
　　　implementation 'com.github.yuttyann:ScriptBlockPlus:v2.0.5'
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
SBEdit se = sbapi.getSBEdit(ScriptKey scriptKey);
boolean has = se.has();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptKey scriptKey);
boolean has = sf.has();
```

**スクリプトを実行する。**
```java
sbapi.scriptRead(Player player, Location location, ScriptKey scriptKey, int index);
```

**スクリプトの作者を取得する。**
```java
SBFile sf = sbapi.getSBFile(Location location, ScriptKey scriptKey);
List<UUID> author = sf.getAuthor();
```

**スクリプトを作成、追加する。**
```java
SBEdit se = sbapi.getSBEdit(ScriptKey scriptKey);
se.create(Player player, Location location, String script);

SBEdit se = sbapi.getSBEdit(ScriptKey scriptKey);
se.add(Player player, Location location, String script);
```

**スクリプトを削除する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptKey scriptKey);
se.remove(Player player, Location location);

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptKey scriptKey);
sf.remove();
```

**変更を保存する。**
```java
【SBEdit】
SBEdit se = sbapi.getSBEdit(ScriptKey scriptKey);
se.save();

【SBFile】
SBFile sf = sbapi.getSBFile(Location location, ScriptKey scriptKey);
sf.save();
```


**トリガーを追加する**  
トリガーの詳細 &lt;[TriggerListener.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/listener/TriggerListener.java)&gt;  
トリガーの実装例 &lt;[listener/trigger/****Trigger.java](https://github.com/yuttyann/ScriptBlockPlus/tree/master/src/main/java/com/github/yuttyann/scriptblockplus/listener/trigger)&gt;  
```java
// 追加
TriggerListener.register(new HogeTrigger(plugin));

// 実装
public class HogeTrigger extends TriggerListener<HogeBlockEvent> {

    public static final ScriptKey HOGE = new ScriptKey("hoge");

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