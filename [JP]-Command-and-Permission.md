## ScriptKey 一覧
| スクリプトキー | 説明 |
|:---:|:---|
| **interact** |対象のブロックをクリックした時|
| **break** |対象のブロックを破壊した時|
| **walk** |対象のブロックの上を歩いた時|
| **hit** |対象のブロックに発射物を当てた時|

## ScriptBlockPlus コマンド
コマンドの説明文は[言語ファイル](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/lang/ja.yml#L6)をご覧ください。
<table>
<tr><th>コマンド名</th><th>短縮形</th><th>説明</th><th>パーミッション</th></tr>
<tr><th>scriptblockplus</th><th>sbp</th><td>ScriptBlockPlusのコマンド</td><td>引数依存</td></tr>
</table>
<table>
<tr><th>引数名</th><th>パーミッション</th><th>デフォルト</th></tr>
<tr><td>tool</td><td>scriptblockplus.command.tool</td><td>OP</td></tr>
<tr><td>reload</td><td>scriptblockplus.command.reload</td><td>OP</td></tr>
<tr><td>backup</td><td>scriptblockplus.command.backup</td><td>OP</td></tr>
<tr><td>checkver</td><td>scriptblockplus.command.checkver</td><td>OP</td></tr>
<tr><td>datamigr</td><td>scriptblockplus.command.datamigr</td><td>OP</td></tr>
<tr><td>export &lt;sound | material&gt;</td><td>scriptblockplus.command.export</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; create &lt;options&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; add &lt;options&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; remove</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; view</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; run &lt;world&gt; <br />&lt;x&gt; &lt;y&gt; &lt;z&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; redstone &lt;needs&gt; [filter] [selector]</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>selector paste &lt;pasteonair&gt; [overwrite]</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
<tr><td>selector remove</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
</table>

## ScriptBlockPlus コマンドの引数
| 引数名 | 説明 |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission#scriptkey-%E4%B8%80%E8%A6%A7)の一覧を参照|
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧を参照|
| **&lt;world&gt;** |ワールドの名前|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X座標、Y座標、Z座標|
| **&lt;needs&gt;** |レッドストーンの動力で動作するのかどうか(true / false)|
| **&lt;pasteonair&gt;** |空気ブロックにペーストするのかどうか(true / false)|
| **[filter]** |[フィルター](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC)の詳細を参照|
| **[selector]** |[セレクター](https://minecraft-ja.gamepedia.com/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)の一覧を参照|
| **[overwrite]** |スクリプトを上書きするのかどうか(true / false)|

## その他のパーミッション
<table>
<tr><th>説明</th><th>パーミッション</th><th>デフォルト</th></tr>
<tr><td>オプションの全ての権限</td><td>scriptblockplus.option.*</td><td>OP</td></tr>
<tr><td>コマンドの全ての権限</td><td>scriptblockplus.command.*</td><td>OP</td></tr>
<tr><td>ツールの全ての権限</td><td>scriptblockplus.tool.*</td><td>OP</td></tr>
<tr><td>スクリプトの実行権限</td><td>scriptblockplus.&lt;scripttype&gt;.use</td><td>All</td></tr>
<tr><td>範囲選択ツールの使用権限</td><td>scriptblockplus.tool.blockselector</td><td>OP</td></tr>
<tr><td>編集ツールの使用権限</td><td>scriptblockplus.tool.scripteditor</td><td>OP</td></tr>
<tr><td>検索ツールの使用権限</td><td>scriptblockplus.tool.scriptviewer</td><td>OP</td></tr>
<tr><td>オプションの実行権限</td><td>scriptblockplus.option.&lt;optionid&gt;</td><td>OP / false(config.yml)</td></tr>
</table>