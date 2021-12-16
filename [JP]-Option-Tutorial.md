## 概要
スクリプトに記述されたオプション構文から値を取得し、処理を実行する機能です。  
`(例えば"@message:text"というオプションから値"text"を取得し、その文字列をプレイヤーに送信することが可能です。`)

## 参考
**[基礎クラス]** [Option.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/Option.java)  
**[派生クラス]** [BaseOption.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/BaseOption.java)

## OptionTagの解説
[OptionTag](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/OptionTag.java)は、アノテーションと呼ばれる所謂`注釈`です。  
アノテーションにオプションの名前と構文を指定することができます。  
また、オプションを作成する場合は必ずクラスにアノテーションを付与しなければいけません。  
そして、下記の例では構文を`@example:`に設定しています。  
`(例えばスクリプト作成時に"@example:TEST"と記述した場合は、値として"TEST"が取得できます。)`
```java
// オプションの名前(ID)を example に、構文を @example: に設定。
@OptionTag(name = "example", syntax = "@example:")
public class Example extends BaseOption {
    ........
}
```

## クラスの作成
```java
@OptionTag(name = "example", syntax = "@example:")
public class Example extends BaseOption {

    /**
     * オプションの処理を実行します。
     * @throws Exception オプションの処理内で例外が発生した時にスローされます。
     * @return boolean - 有効な場合はtrue
     */
    @Override
    protected boolean isValid() throws Exception {
        return true;
    }

    // 任意継承
    /**
     * 失敗時に終了処理を無視するのかどうか。
     * @return boolean - 終了処理を無視する場合はtrue
     */
    @Override
    public boolean isFailedIgnore() {
        return false;
    }
}
```

## オプションの追加
クラスの詳細 &lt;[OptionIndex.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/OptionIndex.java)&gt;  
クラスの詳細 &lt;[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)&gt;
```java
// オプションの並び順は、ソートを行う際に重要になってきます。
// メソッドの仕様等は"OptionIndex"クラスを参照してください。
sbapi.registerOption(OptionIndex.<任意のメソッド>, <オプションのインスタンス生成処理>);

/**
 *【補足１】
 * 例: オプション"Cooldown"より先に"Example"を実行したい場合
 */
sbapi.registerOption(OptionIndex.before(Cooldown.class), Example::new); // "() -> new Example()"と記述することも可能

/**
 *【補足２】
 * 例: 一番先にオプション"Example"を実行したい場合
 */
sbapi.registerOption(OptionIndex.top(), Example::new); // "() -> new Example()"と記述することも可能
```
**（位置を考えずに適当に追加を行うと、ソートを行った際に問題が発生する可能性があります。）**  
オプションの並び順は、[オプションの一覧](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)を参照してください。