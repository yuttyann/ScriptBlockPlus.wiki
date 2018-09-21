## EndProcessの概要
オプション実行後にオプションでプレイヤーに設定されたデータを初期化したり
<br>
失敗した場合に消費したアイテムの返却などをすることができます。

# **開発者向け EndProcessの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## EndProcess実装クラスの作成
**[EndProcess.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/endprocess/EndProcess.java)を実装してください。**
<pre>
public class Sample implements EndProcess {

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