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
    <version>v2.0.1</version>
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
　　　implementation 'com.github.yuttyann:ScriptBlockPlus:v2.0.1'
　}
```
## APIの取得
詳細はこちら->[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)
```java
ScriptBlockAPI sbapi = ScriptBlock.getInstance().getAPI();
```

## APIの使用（簡易的な物です。）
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