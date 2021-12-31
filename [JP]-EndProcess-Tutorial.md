## 概要
スクリプトの実行が終了した時に呼び出される処理です。  
成功時、失敗時の処理を記述することが出来ます。  

## クラスの作成
```java
public class Example implements EndProcess {

	/**
	 * スクリプト実行成功時の処理
	 */
	@Override
	public void success(ScriptRead scriptRead) {
		// 成功処理
	}

	/**
	 * スクリプト実行失敗時の処理
	 */
	@Override
	public void failed(ScriptRead scriptRead) {
                // 失敗処理 
	}
}
```

## SBRead
クラスの詳細 &lt;[SBRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/SBRead.java)&gt;

## EndProcessの追加
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
<br />
```java
sbapi.registerEndProcess(<エンドプロセスのインスタンス生成処理>);

// 実装例
sbapi.registerEndProcess(Example::new); // "() -> new Example()"と記述することも可能
```