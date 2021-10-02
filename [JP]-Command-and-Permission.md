## ScriptKey
| スクリプトキー | 説明 |
|:---:|:---|
| **interact** |対象のブロックをクリックした時|
| **break** |対象のブロックを破壊した時|
| **walk** |対象のブロックの上を歩いた時|
| **hit** |対象のブロックに発射物を当てた時|

## ScriptBlockPlus コマンド
| コマンド名 | 短縮形 | 説明 | パーミッション |
|:---|:---|:---|:---|
| scriptblockplus | sbp | ScriptBlockPlusのコマンド | 引数依存 |

コマンドの説明文は[メッセージファイル](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/ja.yml)をご覧ください。

| 引数名 | パーミッション | デフォルト |
|:---|:---|:---|
| tool | scriptblockplus.command.tool | OP |
| reload | scriptblockplus.command.reload | OP |
| backup | scriptblockplus.command.backup | OP |
| checkver | scriptblockplus.command.checkver | OP |
| datamigr | scriptblockplus.command.datamigr | OP |
| &lt;scriptkey&gt; create &lt;options&gt; | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; add &lt;options&gt; | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; remove | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; view | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; nametag [nametag] | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; redstone [repeat] [filter] [selector] | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| &lt;scriptkey&gt; run [player] &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; | scriptblockplus.command.&lt;scriptkey&gt; | OP |
| selector paste [pasteonair] [overwrite] | scriptblockplus.command.selector | OP |
| selector remove | scriptblockplus.command.selector | OP |

## ScriptBlockPlus コマンドの引数
| 引数名 | 説明 |
|:---:|:---|
| **&lt;scriptkey&gt;** |[スクリプトキー](#scriptkey)の一覧を参照|
| **&lt;options&gt;** |[オプション](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description)の一覧を参照|
| **&lt;world&gt;** |ワールドの名前|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X座標、Y座標、Z座標|
| **[pasteonair]** |空気ブロックにペーストするのかどうか(true / false)|
| **[player]** |プレイヤーネーム|
| **[nametag]** |ネームタグ|
| **[repeat]** |[リピート](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#リピート)を参照|
| **[filter]** |[フィルター](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#フィルター)を参照|
| **[selector]** |[セレクター](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Plugin-Tutorial#セレクター)を参照|
| **[overwrite]** |スクリプトを上書きするのかどうか(true / false)|

## その他のパーミッション
| 説明 | パーミッション | デフォルト |
|:---|:---|:---|
| オプションの全ての権限 | scriptblockplus.option.* | OP |
| コマンドの全ての権限 | scriptblockplus.command.* | OP |
| ツールの全ての権限 | scriptblockplus.tool.* | OP |
| スクリプトの実行権限 | scriptblockplus.&lt;scripttype&gt;.use | All |
| 編集ツールの使用権限 | scriptblockplus.tool.scripteditor | OP |
| 検索ツールの使用権限 | scriptblockplus.tool.scriptviewer | OP |
| 管理ツールの使用権限 | scriptblockplus.tool.scriptmanager | OP |
| 範囲選択ツールの使用権限 | scriptblockplus.tool.blockselector | OP |
| オプションの実行権限 | scriptblockplus.option.&lt;optionid&gt; | OP / false(config.yml) |