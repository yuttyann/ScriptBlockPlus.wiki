## 概要
このプラグインの中核となる機能です。  
オプションを追加することでスクリプトに思い通りの動作をさせることが可能です。  
最初のステップとして、メッセージをプレイヤーに表示する簡単なプログラムから書くことを推奨します。  

## Option, BaseOption
クラスの詳細 &lt;[Option.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/Option.java)
<br />
クラスの詳細 &lt;[BaseOption.java]&gt;(https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)&gt;

## クラスの作成
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
```java
@OptionTag(name = "sample", syntax = "@sample:") //名前と構文の指定の例
public class Sample extends BaseOption {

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
                // 戻り値 true = スクリプトの続行、false = スクリプトの中止
                return true;
        }

	/**
	 * 失敗時に終了処理を無視するかどうか
	 * 戻り値が true の場合は無視します
	 * @return 無視するかどうか
	 */
        /* このメソッドは必要な時のみ継承してください */
	@Override
	public boolean isFailedIgnore() {
                // 戻り値 true = 終了処理を無視、false = 終了処理を実行
		return false;
	}
}
```

## オプションの追加
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
```java
sbapi.registerOption(new OptionIndex(IndexType.<追加する位置>, <検索するオプションのクラス>), <追加するオプションのクラス>);

/**
 *【補足"OptionIndex"について】
 * 例: オプション"Cooldown"の一つ前にオプション"Simple"を追加したい場合
 **/
sbapi.registerOption(new OptionIndex(IndexType.BEFORE[検索したオプションの一つ前]), Cooldown.class[検索するクラス]), Simple.class[追加するクラス]);
```
## オプションのソート
[`config.yml`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml)->[`SortScripts`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L33)を有効にしている場合は、
登録されているオプションの順にソートしていきます。
<pre>
★実行例★
【SortScripts: true】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; [@delay:100][@actionbar:メッセージ][@command /heal] 

【SortScripts: false】
[@command /heal][@actionbar:メッセージ][@delay:100] --実行-&gt; 変化無し

最適な順で、オプションをソートしてくれる便利な機能です。
</pre>