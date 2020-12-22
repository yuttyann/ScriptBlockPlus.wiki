## 概要
スクリプトの実行が終了した時に呼び出される処理です。  
成功時、失敗時の処理を記述することができるので最終的な処理に役立ちます。  

## クラスの作成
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

## SBRead
クラスの詳細 &lt;[SBRead.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/SBRead.java)&gt;

## EndProcessの追加
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
<br />
```java
// 〇〇〇.class - 追加するエンドプロセスのクラス
sbapi.addEndProcess(Sample.class);
```