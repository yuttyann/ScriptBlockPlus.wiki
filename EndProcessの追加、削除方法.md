# **開発者向け EndProcessの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## EndProcess実装クラスの作成
**[EndProcess.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/endprocess/EndProcess.java)を実装してください。**
<pre>
public class Sample implements EndProcess {

	@Override
	public void success(SBRead sbRead) {
		// 成功処理
	}

	@Override
	public void failed(SBRead sbRead) {
                // 失敗処理 
	}
}
</pre>

## SBRead メソッドの「役割」
全てpublicです。
<pre>
Plugin getPlugin(); プラグイン
SBPlayer getSBPlayer(); プレイヤーの管理クラス(Player を実装しているわけではない)
String getOptionValue(); オプションの値
BlockCoords getBlockCoords(); 座標(Locationを継承しています 変更不可)
List&lt;String&gt; getScripts(); スクリプト一覧 変更不可
ScriptType getScriptType(); スクリプトの種類
ScriptData getScriptData(); スクリプトの情報管理クラス 座標変更不可 
int getScriptIndex(); スクリプトを何処まで読み込んだか、または実行したか
</pre>

## EndProcessの追加
addEndProcess関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
注意点はOptionと同じです。
追加する位置に注意してください。
<pre>
sbapi.addEndProcess(Sample.class);
sbapi.addEndProcess(int 順番, Sample.class);
</pre>

## EndProcessの削除
removeEndProcess関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<pre>
sbapi.removeEndProcess(Sample.class);
sbapi.removeEndProcess(int 順番);
</pre>