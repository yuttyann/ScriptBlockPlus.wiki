# **開発者向け Optionの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## BaseOption継承クラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
<pre>
public class Sample extends BaseOption {

	public Sample() {
		super("名称(例: sample)", "構文(例: @sample:、@sample )");
　　　　　　　　　または
                super("名称(例: sample)", "構文(例: @sample:、@sample )");
	}

	@Override
        protected boolean isValid() throws Exception {
                // 実行処理
                return true = 処理続行、false = 処理停止;
        }
}
</pre>

## Option メソッドの「役割」
[コメントを追加しました。](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)

## BaseOption メソッドの「役割」
[コメントを追加しました。](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)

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