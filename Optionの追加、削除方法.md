# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ScriptTypeの追加はこちら([ScriptTypeの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/ScriptTypeの追加方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptRead)](ObjectMapの使い方(SBPlayer、ScriptRead)))
<br />
EndProcessの追加、削除方法はこちら([EndProcessの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/EndProcessの追加、削除方法))
<br />
オプションの詳細はこちら([オプションの記述方法と詳細](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細))
<br />
コマンドとパーミッションはこちら([コマンドとパーミッション](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))

## Optionの概要
このプラグインのメインの要素です。
<br />
この機能を使用することで様々な事ができるようになります。
<br />
オプションの追加も簡単なので、ぜひ使って下さい。

## BaseOption継承クラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
```java
public class Sample extends BaseOption {

	public Sample() {
                super("名前(例: sample)", "構文(例: @sample:、@sample )");
		//名前はパーミッションノードに使用するため、分かりやすい名前で作成してください。
	}

	/**
	 * インスタンスを生成する
	 * @return Option
	 */
	@Override
        public boolean newInstance() {
                return new Sample(); //リフレクションを使わず生成することで安定&高速化
        }

	/**
	 * オプションの処理を実行する
	 * @return 実行が成功したかどうか
	 */
	@Override
        protected boolean isValid() throws Exception {
                // オプションの処理
                // 戻り値解説 <true = スクリプトの続行、false = スクリプトの停止>
                return true;
        }

	/**
	 * 失敗時に終了処理を無視するかどうか</br>
	 * 戻り値が true の場合は無視します
	 * @return 無視するかどうか
	 */
        // このメソッドは生成しなくても動作に問題はないよ！
	@Override
	public boolean isFailedIgnore() {
                // 戻り値解説 <true = EndProcessを無視、false = EndProcessを実行(基本これ！)>
		return false;
	}
}
```

## Option メソッドの「役割」
[コメントを追加しました。](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/Option.java)

## BaseOption メソッドの「役割」
[コメントを追加しました。](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)

## Optionの追加
addOption関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
また、追加された順にロードしていくため、一番上に登録するとクールダウン、ディレイなど動作制御処理を無視してしまいます。
<br />
<pre>
sbapi.addOption(Sample.class);
sbapi.addOption(int 順番, Sample.class);
</pre>
※config.yml内の「SortScripts」を無効にした場合は、ソート順から「読み込み順」にすることが可能。
<pre>
★実行例★
【SortScripts: true】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; [@delay:100][@actionbar:メッセージ][@command /heal] 

【SortScripts: false】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; 変化無し

つまりテンプレート内の最適な順で、オプションをソートしてくれる機能です。
ただ、柔軟性がないため無効化したい場面も見かけます。
</pre>

## Optionの削除
removeOption関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
```java
sbapi.removeOption(Sample.class);
sbapi.removeOption(int 順番);
```