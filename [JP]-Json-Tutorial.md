# 概要
ScriptBlockPlus v2.1.0にて、Jsonのライブラリを整えたので使い方を公開します。  
基礎となるJsonクラス、Elementクラスを実装することで簡単にJsonのデータベースを実装することが可能です。  
**(内部的に[Gson](https://github.com/google/gson)を利用しているため、仕様等に関しては各自調べてください。)**

## 参考
**[基礎クラス]** [BaseJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/BaseJson.java), [BaseElement.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/BaseElement.java)  
**[派生クラス]** [Basics](https://github.com/yuttyann/ScriptBlockPlus/tree/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic)  

## 移行
もし、v2.1.0未満のJsonライブラリを利用していた場合は、新しい形式にデータを移行する必要があります。  
(各自のプラグインのデータベース内に生成していた場合のみ。`例: plugins/Example/json/...`)  
また、移行を行った場合はフォルダ内に`format.sbp`が生成されます。

**移行方法**  
```java
// 対象のプラグインを取得します。
Plugin plugin = Bukkit.getPlugin().getPluginManager().getPlugin(...);

// 検索を行うフォルダを指定します。
// プラグインのデータベース内のパスを指定してください。
// 例: "plugins/Example/json/..."だとしたら、"json"と指定する。
String folder = "json";

// 古い形式のファイルパスを取得します。
ConvartList convartList = ConvartList.create(plugin, folder);

// Jsonの移行を行います。
LegacyFormatJson.convart(convartList);
```

## 使い方
基本的には、上記の**基礎、派生クラス**等を参照してください。  
今回は[SingleJson](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/SingleJson.java)の仕様を元に、基本的な機能について解説をしていきます。

**要素を取得する**
```java
// Jsonの取得
String name = ...;
ExampleJson json = new ExampleJson(name) or ExampleJson.xxx(name);

// 要素の取得(見つからなかった場合は、インスタンスを生成して返す)
Example element = json.load();
```
**要素が存在するのかどうか**
```java
// Jsonの取得
String name = ...;
ExampleJson json = new ExampleJson(name) or ExampleJson.xxx(name);

// 要素が存在するのか判定
json.has();
```
**要素を削除する**
```java
// Jsonの取得
String name = ...;
ExampleJson json = new ExampleJson(name) or ExampleJson.xxx(name);

// 要素の削除
json.remove();
```
**要素を保存する**
```java
// Jsonの取得
String name = ...;
ExampleJson json = new ExampleJson(name) or ExampleJson.xxx(name);

// 要素の保存
json.saveJson();
```

## Gsonの操作
```java
// GsonHolderの取得
GsonHolder gsonHolder = BaseJson.GSON_HOLDER;

// GsonBuilderの操作(ラムダ式)
gsonHolder.builder(gsonBuilder -> ...);

// Gsonの取得
Gson gson = gsonHolder.getGson();

// 実装例(アダプターの追加)
gsonHolder.builder(gsonBuilder -> gsonBuilder.registerTypeAdapter(クラス, アダプター));
```

## JsonTagについて
[JsonTag](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/annotation/JsonTag.java)は、アノテーションと呼ばれる所謂`注釈`です。  
[JsonTag](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/annotation/JsonTag.java)の情報にファイルパスやどのプラグインのデータベースにファイルを保存するのか等指定することができます。  
また、**Json**を作成する場合は必ずクラスに[JsonTag](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/annotation/JsonTag.java)を付けなければいけません。  

**実装方法**
```java
@JsonTag(....)
public class ExampleJson extends SingleJson<Example> {
    ........
}
```
**ファイルパスを指定する**  
例として`plugins/プラグイン名/(ファイルパス)`の(ファイルパス)の部分を指定します。  
下記の実装例では`plugins/ScriptBlockPlus/json/example/(ファイルの名前).json`が生成されます。
```java
@JsonTag(path = "json/example")
public class ExampleJson extends SingleJson<Example> {
    ........
}
```
**プラグインを指定する**  
どのプラグインのデータベース内で生成されるのかを指定します。  
下記の実装例では`plugins/ExamplePlugin/json/example/(ファイルの名前).json`が生成されます。  
また、デフォルトでは **ScriptBlockPlus** のファイル内で生成されるようになっています。
```java
@JsonTag(path = "json/example", plugin = "ExamplePlugin")
public class ExampleJson extends SingleJson<Example> {
    ........
}
```

## キャッシュの自動生成
[キャッシュの設定](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L21)が有効な場合は、サーバー起動時またはリロード時に自動的に全てのキャッシュが生成されます。  
但し、各自のプラグインでキャッシュを利用したJsonを実装している場合は、手動で生成を許可する必要があります。  

**実装方法**
```java
// Jsonのクラス
@JsonTag(path = "json/example")
public class ExampleJson extends SingleJson<Example> {

    // 自動生成を行う場合は、このフィールドが必要
    public static final CacheJson CACHE_JSON = new CacheJson(ExampleJson.class, ExampleJson::new);

    ........
}

// サーバーの起動処理
@Override
public void onEnable() {
    ........

    // 自動生成を許可
    ExampleJson.CACHE_JSON.setLoader();

    // また、起動時のみ手動でキャッシュを生成する必要がある
    CacheJson.loading(ExampleJson.class);
}
```

## クラスの作成
基本的には、要素の内容が保存されます。  
また、Jsonの管理は〇〇〇Jsonを継承したクラスで行います。  

**実装例**  
Json &lt;[BlockScriptJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/derived/BlockScriptJson.java)&gt;, Element &lt;[BlockScript.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/element/BlockScript.java)&gt;  
Json &lt;[PlayerTimerJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/derived/PlayerTimerJson.java)&gt;, Element &lt;[PlayerTimer.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/element/PlayerTimer.java)&gt;  
Json &lt;[PlayerCountJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/derived/PlayerCountJson.java)&gt;, Element &lt;[PlayerCount.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/element/PlayerCount.java)&gt;  

**引数無し、要素が一つのみ**  
クラスの詳細 &lt;[SingleJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/SingleJson.java)&gt;  
クラスの詳細 &lt;[SingleElement.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/SingleJson.java#L38)&gt;
```java
// SingleJsonには保存する要素を指定する
@JsonTag(path = "json/example") // Jsonクラスには必ずJsonTagを実装する
public class ExampleJson extends SingleJson<Example> {

    // キャッシュを行う場合は必ず作成する
    public static final CacheJson CACHE_JSON = new CacheJson(ExampleJson.class, ExampleJson::new);

    // 安全性を向上するためにキャッシュを行う場合は"private"なコンストラクタへ変更する   
    /**
     * コンストラクタ
     * @param name - ファイルの名前
     */
    private ExampleJson(String name) {
        super(name);
    }


    // 任意継承
    /**
     * ファイルを保存した時にキャッシュを削除するのかどうか。
     * @return boolean - 削除を行う場合はtrue
     */
    protected boolean isTemporary() {
        return false;
    }

    // 任意継承
    /**
     * ファイルが存在する時のみキャッシュを保存するのかどうか。
     * @return boolean - ファイルが存在する時のみキャッシュを保存する場合はtrue
     */
    protected boolean isCacheFileExists() {
        return true;
    }

    // 要素のインスタンスを生成
    /**
     * インスタンスを生成します。
     * @return Example - インスタンス
     */
    @Override
    protected Example newInstance() {
        return new Example();
    }

    // キャッシュを生成する(基本的にはこのメソッドで取得を行う)
    /**
     * Jsonを取得します。
     * @param name - ファイルの名前
     */
    public static ExampleJson get(String name) {
        /**
         * Jsonを取得します。
         * このメソッドは、キャッシュの保存を行います。
         * キャッシュが見つからない場合は、インスタンスの生成を行います。
         * また、キャッシュを利用する場合は基本的に"private"なコンストラクタの実装を推奨します。
         * @param name - ファイルの名前
         * @param cacheJson - キャッシュ
         * @return BaseJson - インスタンス
         */
        return newJson(name, CACHE_Json);
    }
}

// 要素のクラスを作成(Jsonに保存される要素)
public class Example extends SingleElement {
    // シングル(引数無し、要素が一つだけ)

    @SerializedName("singleFlag")
    private boolean flag;

    public boolean isFlag() {
        return flag;
    }

    public void setFlag(boolean flag) {
        this.flag = flag;
    }
}
```
**引数有り、要素が複数**  
クラスの詳細 &lt;[TwoJson.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/TwoJson.java)&gt;  
クラスの詳細 &lt;[TwoElement.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/TwoJson.java#L42)&gt;   
引数の数を変更したい場合は、[OneJson](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/OneJson.java)(引数一つ)や[ThreeJson](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/file/json/basic/ThreeJson.java)(引数三つ)を利用してください。  
また、引数の数を四つ以上にしたい場合は、クラス構造を複製して単純に引数の数を増やしてください。
```java
// 引数有りのJsonは最初に引数、一番最後に要素を指定する <..., Example>
@JsonTag(path = "json/example") // Jsonクラスには必ずJsonTagを実装する
public class ExampleJson extends TwoJson<Test1, Test2, Example> {

    // キャッシュを行う場合は必ず作成する
    public static final CacheJson CACHE_JSON = new CacheJson(ExampleJson.class, ExampleJson::new);

    // 安全性を向上するためにキャッシュを行う場合は"private"なコンストラクタへ変更する   
    /**
     * コンストラクタ
     * @param name - ファイルの名前
     */
    private ExampleJson(String name) {
        super(name);
    }

    // 任意継承
    /**
     * ファイルを保存した時にキャッシュを削除するのかどうか。
     * @return boolean - 削除を行う場合はtrue
     */
    protected boolean isTemporary() {
        return false;
    }

    // 任意継承
    /**
     * ファイルが存在する時のみキャッシュを保存するのかどうか。
     * @return boolean - ファイルが存在する時のみキャッシュを保存する場合はtrue
     */
    protected boolean isCacheFileExists() {
        return true;
    }

    // 要素のインスタンスを生成
    /**
     * インスタンスを生成します。
     * @param ... 引数
     * @return Example - インスタンス
     */
    @Override
    protected Example newInstance(Test1 test1, Test2 test2) {
        return new Example(test1, test2);
    }

    // キャッシュを生成する(基本的にはこのメソッドで取得を行う)
    /**
     * Jsonを取得します。
     * @param name - ファイルの名前
     */
    public static ExampleJson get(String name) {
        /**
         * Jsonを取得します。
         * このメソッドは、キャッシュの保存を行います。
         * キャッシュが見つからない場合は、インスタンスの生成を行います。
         * また、キャッシュを利用する場合は基本的に"private"なコンストラクタの実装を推奨します。
         * @param name - ファイルの名前
         * @param cacheJson - キャッシュ
         * @return BaseJson - インスタンス
         */
        return newJson(name, CACHE_Json);
    }
}

// 要素のクラスを作成(Jsonに保存される要素)
public class Example extends TwoElement<Test1, Test2> {
    // マルチ(引数有り、要素が複数)

    @SerializedName("test1")
    private final Test1 test1;

    @SerializedName("test2")
    private final Test2 test2;

    public Example(Test1 test1, Test2 test2) {
        this.test1 = test1;
        this.test2 = test2;
    }

    // 必ずコンストラクタの引数を返す
    @Override
    protected Test1 getA() {
        return test1;
    }

    // 必ずコンストラクタの引数を返す
    @Override
    protected Test2 getB() {
        return test2;
    }

    // 任意継承
    // 指定された引数が等しいのか比較する
    @Override
    public boolean isElement(Test1 test1, Test2 test2) {
        // 内部処理
        return compare(getA(), test1) && compare(getB(), test2);
    }
}
```