# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptRead)](ObjectMapの使い方(SBPlayer、ScriptRead)))
<br />
Optionの追加、削除方法はこちら([Optionの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加方法))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加方法))
<br />
オプションの詳細はこちら([オプションの記述方法と詳細](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細))
<br />
コマンドとパーミッションはこちら([コマンドとパーミッション](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション))
<br />
言語ファイルの追加方法はこちら([新しい言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/新しい言語ファイルの追加方法))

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
イベントの作成、初期パーミッションの権限振り分け([`plugin.yml`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/plugin.yml))の設定等は各自のプラグインで行ってください。
