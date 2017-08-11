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
                //基本的にはoptionData("@sample 1"だったとしたら"1"を取得)を使います。
                //他の変数はBaseOption.javaを見てね。
                return true = 処理続行、false = 処理停止;
        }
}
</pre>

## Optionの追加
Option関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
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