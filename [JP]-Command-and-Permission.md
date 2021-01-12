## ScriptKey 一覧
<table>
<tr><th>ScriptKey</th><th>説明</th></tr>
<tr><th>interact</th><th>ブロックを叩いた時</th></tr>
<tr><th>break</th><th>ブロックを破壊した時</th></tr>
<tr><th>walk</th><th>ブロックを歩いた時</th></tr>
<tr><th>hit</th><th>ブロックに物を当てた時</th></tr>
</table>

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
<tr><td>selector paste &lt;pasteonair&gt; [overwrite]</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
<tr><td>selector remove</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
</table>

## ScriptBlockPlus コマンドの引数解説
<table>
<tr><th>名前</th><th>説明</th></tr>
<tr><th>&lt;scriptkey&gt;</th><th>ScriptKeyの一覧を参照</th></tr>
<tr><th>&lt;world&gt;</th><th>ワールド名</th></tr>
<tr><th>&lt;x&gt; &lt;y&gt; &lt;z&gt;</th><th>X座標、Y座標、Z座標</th></tr>
<tr><th>&lt;pasteonair&gt;</th><th>空気ブロックに貼り付けるのかどうか(true / false)</th></tr>
<tr><th>&lt;sound | material&gt;</th><th>BukkitAPIのMaterialまたはSoundの情報をTXTに出力</th></tr>
<tr><th>[overwrite]</th><th>既存のスクリプトを上書きするのかどうか(true / false)</th></tr>
</table>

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
<tr><td>オプションの実行権限</td><td>scriptblockplus.option.&lt;optionid&gt;</td><td>OP / false([config.yml](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config.yml#L35))</td></tr>
</table>