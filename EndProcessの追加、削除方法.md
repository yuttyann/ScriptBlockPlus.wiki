# **別の記事**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIの取得方法))
<br />
ScriptTypeの追加はこちら([ScriptTypeの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/ScriptTypeの追加方法))
<br />
ObjectMapの使い方はこちら([ObjectMapの使い方(SBPlayer、ScriptRead)](ObjectMapの使い方(SBPlayer、ScriptRead)))
<br />
Optionの追加、削除方法はこちら([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))
<br />
オプションの詳細はこちら([オプションの記述方法と詳細](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細))
<br />
コマンドとパーミッションはこちら([コマンドとパーミッション](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション))
<br />
言語ファイルの追加方法はこちら([言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/言語ファイルの追加方法))

## EndProcessの概要
スクリプトの実行終了後に、実行される処理です。
<br />
successメソッドはクリプトの実行が成功した時
<br />
failedメソッドはスクリプトの実行が失敗した時
<br />
に自動的に実行されます。

## EndProcess実装クラスの作成
**[EndProcess.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/endprocess/EndProcess.java)を実装してください。**
<pre>
public class Sample implements EndProcess {

	/**
	 * インスタンスを生成する
	 * @return EndProcess
	 */
	@Override
        public boolean newInstance() {
                return new Sample(); //リフレクションを使わず生成することで安定&高速化
        }

	/**
	 * スクリプト実行成功時の処理
	 */
	@Override
	public void success(SBRead sbRead) {
		// 成功処理
	}

	/**
	 * スクリプト実行失敗時の処理
	 */
	@Override
	public void failed(SBRead sbRead) {
                // 失敗処理 
	}
}
</pre>

## SBRead メソッドの「役割」
[コメントを追加しました。](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/SBRead.java)

## EndProcessの追加
addEndProcess関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
注意点はOptionと同じです。
特殊な終了処理を追加する場合は、追加位置に注意してください。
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