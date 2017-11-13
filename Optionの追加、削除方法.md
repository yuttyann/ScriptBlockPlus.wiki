# **開発者向け Optionの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## Option継承クラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
<pre>
public class Sample extends BaseOption {

	public Sample() {
		super("名称(例: sample)", "構文(例: @sample:、@sample )");
　　　　　　　　　または
                super("名称(例: sample)", "構文(例: @sample:、@sample )");
	}

	@Override
        public boolean isValid() throws Exception {
                // 実行処理
                return true = 処理続行、false = 処理停止;
        }
}
</pre>

## BaseOption メソッドの「役割」
殆んどのメソッドがpublicです。
<pre>
Plugin getPlugin(); プラグイン
Player getPlayer(); プレイヤー
SBPlayer getSBPlayer(); プレイヤーの管理クラス(Player を実装しているわけではない
UUID getUniqueId(); UUID
String getOptionValue(); オプションの値
String getCoords(); 座標の文字列 ワールド無し
String getFullCoords();  座標の文字列 ワールド有り
BlockCoords getBlockCoords(); 座標(Locationを継承しています)
MapManager getMapManager(); マップの管理クラス
List&lt;String&gt; getScripts(); スクリプト一覧 編集不可
ScriptType getScriptType(); スクリプトの種類
protected ScriptRead getScriptRead(); スクリプトの実行クラス
ScriptData getScriptData(); スクリプトの情報管理クラス 座標変更不可
int getScriptIndex(); スクリプトを何処まで読み込んだか、または実行したか

protected void commandExecute(Player プレイヤー, String コマンド, boolean OPを無視するかどうか); コマンドを実行します
</pre>

## Optionの追加
addOption関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
また、追加された順にロードしていくため、一番上に登録するとクールダウン、ディレイなど動作制御処理を無視してしまいます。
<pre>
sbapi.addOption(int 表示する順番, Sample.class);
sbapi.addOption(int 順番, int 表示する順番, Sample.class);
</pre>

## Optionの削除
removeOption関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<pre>
sbapi.removeOption(Sample.class);
sbapi.removeOption(int 順番);
</pre>