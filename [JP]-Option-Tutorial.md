## 概要
オプションを追加することで、思い通りの動作をさせることが可能です。  
最初のステップとして、メッセージをプレイヤーに表示する簡単なプログラムから書くことを推奨します。  

## オプション
クラスの詳細 &lt;[Option.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/Option.java)&gt;
<br />
クラスの詳細 &lt;[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)&gt;

## クラスの作成(v2.0.7以降の仕様です。)
**[BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)を継承してください。**
```java
@OptionTag(name = "sample", syntax = "@sample:") //名前と構文の指定の例
public class Sample extends BaseOption {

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
        // このメソッドは必要な時のみ実装してください。
	@Override
	public boolean isFailedIgnore() {
                // 戻り値 true = 終了処理を無視、false = 終了処理を実行
		return false;
	}
}
```

## オプションの追加
クラスの詳細 &lt;[OptionIndex.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/OptionIndex.java)&gt;  
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
```java
sbapi.registerOption(OptionIndex.<任意のメソッド>, <オプションのインスタンス生成処理>);
// メソッドの仕様等は"OptionIndex"クラスを参照してください。

/**
 *【補足１】
 * 例: オプション"Cooldown"の一つ前にオプション"Simple"を追加したい場合
 **/
sbapi.registerOption(OptionIndex.before(Cooldown.class), Simple::new); // "() -> new Simple()"と記述することも可能

/**
 *【補足２】
 * 例: 先頭にオプション"Simple"を追加したい場合
 **/
sbapi.registerOption(OptionIndex.top(), Simple::new); // "() -> new Simple()"と記述することも可能
```
**（位置を考えずに適当に追加を行うと、ソートを行った際に問題が発生する可能性があります。）**  
オプションの並び順は、[オプションの一覧](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)を参照してください。