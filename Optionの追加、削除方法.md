# **開発者向け Optionの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## Optionクラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
<pre>
public class Sample extends BaseOption {

	public Sample(ScriptManager scriptManager) {
		super(scriptManager, "被らなければ適当でいいです(クラスの名称など)", "(@sample:、@sample )などにしてください");
	}

	@Override
        public boolean isValid() {
                //ここにOptionの処理を書いてください。
                //BaseOptionの変数、メソッドが使用できます。
                return true = 処理続行、false = 処理停止;
        }
}
</pre>

## BaseOptionの変数&メソッドと「役割」
全てprotectedです。
<br />
※動作がおかしくなる可能性が高いため、変数に値を代入しないことを推奨します。
<pre>
Plugin plugin; プラグインのインタフェース
Player player; 実行プレイヤー
UUID uuid; 実行プレイヤーのUUID
String optionData; オプションの値(例: "@sample あいうえお"⇒"あいうえお")
List<String> scripts; スクリプトの一覧(ソート済み)
ScriptType scriptType;　スクリプトの種類
ScriptRead scriptRead; スクリプトのロードclass
YamlConfig scriptFile; スクリプトの保存ファイル(YamlConfigrationを拡張したクラスなので扱いは殆んど同じです)
ScriptData scriptData; スクリプトの情報class
MapManager mapManager; マップの管理class
BlockCoords blockCoords; 座標(Locationを継承しています。)
VaultEconomy vaultEconomy; VaultのAPI(経済)
VaultPermission vaultPermission;　VaultのAPI(権限)
int scriptIndex;　スクリプトを何処まで読み込んだか、または実行したか

public boolean callOption(ScriptRead scriptRead); 使わないでください。
protected void commandExec(Player プレイヤー, String コマンド, boolean OPを無視するかどうか); コマンドを実行します。(コマブロの引数が使用可能になります。)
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
sbapi.removeOption(int 順番);
//予定 sbapi.removeOption(Sample.class);
</pre>