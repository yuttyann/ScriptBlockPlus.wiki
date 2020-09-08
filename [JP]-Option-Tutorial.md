## 概要
このプラグインの中核となる機能です。  
オプションを追加することでスクリプトに思い通りの動作をさせることが可能です。  
最初のステップとして、メッセージをプレイヤーに表示する簡単なプログラムから書くことを推奨します。  

## クラスの作成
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
	 * 失敗時に終了処理を無視するかどうか
	 * 戻り値が true の場合は無視します
	 * @return 無視するかどうか
	 */
        // このメソッドは基本的には不要のため、生成しなくても大丈夫です。
	@Override
	public boolean isFailedIgnore() {
                // 戻り値解説 <true = EndProcessを無視、false = EndProcessを実行>
		return false;
	}
}
```

## Option
詳細はこちら->[Option.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/Option.java)

## BaseOption
詳細はこちら->[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)

## Optionの追加
詳細はこちら->[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)
<br />
```java
// OptionPriority - 追加位置の指定
// 〇〇〇.class - 追加するオプションのクラス 
sbapi.registerOption(OptionPriority.NORMAL, Sample.class);
```

[`config.yml`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml)->[`SortScripts`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L33)を有効にしている場合は、<br />
登録されているオプションの順にソートしていきます。
<pre>
★実行例★
【SortScripts: true】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; [@delay:100][@actionbar:メッセージ][@command /heal] 

【SortScripts: false】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; 変化無し

つまりテンプレート内の最適な順で、オプションをソートしてくれる機能です。
</pre>