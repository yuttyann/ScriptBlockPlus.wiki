(編集中、プラグイン自体の使い方を書いていきます。次回アップデートまでには完成予定)

主なコマンド
-----------

### 引数
| 引数名 | 説明 |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#scriptkey-%E4%B8%80%E8%A6%A7)の一覧を参照 |
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧を参照 |

### スクリプトの編集、表示
コマンドを実行した後に任意のブロックを対象に`右クリック`を行ってください。  
オプションを指定する際は、`括弧([...])`で囲むことで複数指定することが可能です。  
`(例: [@player &aHEAL!!] [@bypass heal])`
| コマンド | 説明 |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** | スクリプトを作成します。<br>`以前の設定を削除し、上書きする形で作成を行います。` |
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** | スクリプトを追加します。<br>`設定をそのままに、指定したオプションのみ追加します。` |
| **/sbp &lt;scriptkey&gt; remove** | スクリプトを削除します。<br>`クールタイム等を含めた全ての設定を削除します。` |
| **/sbp &lt;scriptkey&gt; view** | スクリプトの設定を表示します。 |

### スクリプトのコピー＆ペースト
最初に、任意のブロックを対象に`Script Editor`を使用してコピーを行ってください。  
その後`Block Selector`で範囲選択を行い、ペーストを行うコマンドを実行してください。  
| コマンド | 説明 |
|:---|:---|
| **/sbp paste &lt;pasteonair&gt; [overwrite]** | 選択範囲にスクリプトをペーストします。|
