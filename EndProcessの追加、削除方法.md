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
言語ファイルの追加方法はこちら([新しい言語ファイルの追加方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/新しい言語ファイルの追加方法))

## EndProcessの概要
スクリプトの実行終了後、自動的に実行される処理です。
<br />
メソッド"success"はクリプトの実行が成功した時に実行
<br />
メソッド"failed"はスクリプトの実行が失敗した時に実行
<br />

## EndProcess実装クラスの作成
**[EndProcess.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/endprocess/EndProcess.java)を実装してください。**
```java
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
```

## SBRead メソッド
詳細はこちら->[SBRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/SBRead.java)

## EndProcessの追加
詳細はこちら->[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)
<br />
```java
sbapi.addEndProcess(Sample.class);
sbapi.addEndProcess(int 順番, Sample.class);
```

## EndProcessの削除
詳細はこちら->[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)
```java
sbapi.removeEndProcess(Sample.class);
sbapi.removeEndProcess(int 順番);
```