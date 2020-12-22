## ScriptTypeの概要
スクリプトを実行するためのトリガーです。
<br />
叩く、壊す、踏む、当てる等の条件の追加も"`ScriptType`"を利用しています。
<br />
クラスの詳細 &lt;[ScriptType.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptType.java)&gt;

## ScriptTypeの追加
<br />
インスタンスを生成した時点で追加されます。
<br />
追加した時点で、パーミッション、コマンド、Tab保管に自動で反映されます。
<br />
<strong>イベントの作成、初期パーミッションの権限振り分け(plugin.yml)の設定等は各自のプラグインで行ってください。</strong>

```java
// HOGE というトリガーを追加
public static final ScriptType HOGE = new ScriptType("hoge");
```
