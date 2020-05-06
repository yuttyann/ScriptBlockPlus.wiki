## ScriptTypeの概要
このプラグインの中核となる機能です。
<br />
叩く、壊す、踏む等の発動条件の追加もScriptTypeを利用しています。
<br />
つまりスクリプトを判別する為に使用するキーです。
<br />
<br />
詳細はこちら->[ScriptType.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptType.java)

## ScriptTypeの追加
実は「ScriptBlock v1.6.0」から、ScriptTypeの追加が可能です。
<br />
インスタンスを生成した時点で追加されます。
```java
// 追加 例
public static final ScriptType HOGE = new ScriptType("hoge");
```
追加した時点で、パーミッション、コマンド、Tab保管に自動で反映されます。
<br />
イベントの作成、初期パーミッションの権限振り分け(`plugin.yml`)の設定等は各自のプラグインで行ってください。
