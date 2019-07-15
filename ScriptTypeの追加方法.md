# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptRead)](ObjectMapの使い方(SBPlayer、ScriptRead)))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
オプションの詳細はこちら([オプションの記述方法と詳細](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細))
<br />
コマンドとパーミッションはこちら([コマンドとパーミッション](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))

## ScriptTypeの概要
このプラグインの中核となる機能です。
<br />
発動条件...叩く、壊す、踏む等のアクションが追加できるのもScriptTypeのお陰です。
<br />
判別用のキー的な存在であり、Mapのキーにももちろん使うことができます。
<br />
<br />
メソッドや仕組みなどは、Enumを元に作成しています。
<br />
メソッド等の詳しい情報は[ScriptType.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/ScriptType.java)をご覧ください。

## ScriptTypeの追加
実は「ScriptBlock v1.6.0」から、ScriptTypeの追加が可能です。
<br />
メソッドが用意されているわけではなく、インスタンスを生成した時点で追加されます。
<pre>
// 追加 例
public static final ScriptType HOGE = new ScriptType("hoge");
</pre>
追加した時点で、パーミッション、コマンド、Tab保管に自動で反映されます。
<br />
イベントの作成、初期パーミッションの権限振り分け(plugin.yml)の設定などは各自のプラグインで行ってください。
