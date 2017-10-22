# **開発者向け Optionの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## Optionクラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
<pre>
public class Sample extends BaseOption {

	public Sample() {
		super("名称(例: sample)", "構文(例: @sample:、@sample )");
　　　　　　　　　or
                super("名称(例: sample)", "構文(例: @sample:、@sample )", 表示する順番);
	}

	@Override
        public boolean isValid() {
                //ここにOptionの処理を書いてください。
                //BaseOptionのメソッドが使用できます。
                return true = 処理続行、false = 処理停止;
        }
}
</pre>

## BaseOption メソッドの「役割」
全てprotectedです。
<pre>
Plugin getPlugin() プラグイン
Player getPlayer() プレイヤー
SBPlayer getSBPlayer() プレイヤーの管理クラス(Player を実装しているわけではない
UUID getUniqueId() UUID
String getCoords() 座標の文字列 ワールド無し
String getFullCoords()  座標の文字列 ワールド有り
String getOptionValue() オプションの値
List<String> getScripts() スクリプト一覧 編集不可
ScriptType getScriptType() スクリプトの種類
ScriptRead getScriptRead() スクリプトの実行クラス
ScriptData getScriptData() スクリプトの情報管理クラス
MapManager getMapManager() マップの管理クラス
BlockCoords getBlockCoords() 座標(Locationを継承しています。)
VaultEconomy getVaultEconomy() VaultのAPI(経済)
VaultPermission getVaultPermission() VaultのAPI(権限)
int getScriptIndex() スクリプトを何処まで読み込んだか、または実行したか

boolean callOption(ScriptRead scriptRead); 使用しないでね。
void commandExecute(Player プレイヤー, String コマンド, boolean OPを無視するかどうか); コマンドを実行します。
void dispatchCommand(CommandSender 実行者, String コマンド, Location 座標); コマンドを実行します。
</pre>

## Optionの追加
Option関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
また、追加された順にロードしていくため、一番上に登録するとクールダウン、ディレイなど動作制御処理を無視してしまいます。
<pre>
sbapi.addOption(Sample.class);
sbapi.addOption(int 順番, Sample.class);
</pre>

## Optionの削除
Option関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<pre>
sbapi.removeOption(Sample.class);
sbapi.removeOption(int 順番);
</pre>