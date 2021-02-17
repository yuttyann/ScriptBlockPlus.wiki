かきかけ

## JSONクラスの作成
**引数無し、要素が一つのみ**
```java
// SingleJsonには保存するエレメントのクラスを指定する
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

    // エレメントのインスタンスを生成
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
     * JSONを取得します。
     * @param name - ファイルの名前
     */
    public static ExampleJson get(String name) {
        /**
         * JSONを取得します。
         * このメソッドは、キャッシュの保存を行います。
         * キャッシュが見つからない場合は、インスタンスの生成を行います。
         * また、キャッシュを利用する場合は基本的に"private"なコンストラクタの実装を推奨します。
         * @param name - ファイルの名前
         * @param cacheJson - キャッシュ
         * @return BaseJson - インスタンス
         */
        return newJson(name, CACHE_JSON);
    }
}

// エレメントのクラスを作成(JSONに保存される要素)
public class Example extends SingleElement {
    // シングルエレメント(引数無し、要素が一つだけ)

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
```java
```