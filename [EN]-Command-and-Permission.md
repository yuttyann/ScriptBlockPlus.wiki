## ScriptKey
| ScriptKey | Description |
|:---:|:---|
| **interact** |When you click on a block.|
| **break** |When you destroy a block.|
| **walk** |When you walked on the block.|
| **hit** |When a projectile hits a block.|

## ScriptBlockPlus Commands
See the [Message File](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/en.yml) for command descriptions.
<table>
<tr><th>Command</th><th>Short</th><th>Description</th><th>Permission</th></tr>
<tr><th>scriptblockplus</th><th>sbp</th><td>ScriptBlockPlus Commands</td><td>Argument dependent</td></tr>
</table>
<table>
<tr><th>Argument</th><th>Permission</th><th>Default</th></tr>
<tr><td>tool</td><td>scriptblockplus.command.tool</td><td>OP</td></tr>
<tr><td>reload</td><td>scriptblockplus.command.reload</td><td>OP</td></tr>
<tr><td>backup</td><td>scriptblockplus.command.backup</td><td>OP</td></tr>
<tr><td>checkver</td><td>scriptblockplus.command.checkver</td><td>OP</td></tr>
<tr><td>datamigr</td><td>scriptblockplus.command.datamigr</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; create &lt;options&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; add &lt;options&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; remove</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; view</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; nametag [nametag]</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; redstone [filter] [selector]</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>&lt;scriptkey&gt; run [player] &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt;</td><td>scriptblockplus.command.&lt;scriptkey&gt;</td><td>OP</td></tr>
<tr><td>selector paste [pasteonair] [overwrite]</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
<tr><td>selector remove</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
</table>

## ScriptBlockPlus Arguments
| Argument | Description |
|:---:|:---|
| **&lt;scriptkey&gt;** |See the list of [ScriptKey](#scriptkey).|
| **&lt;options&gt;** |See the list of [Option](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Option-Description).|
| **&lt;world&gt;** |World name|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X, Y, Z coordinates.|
| **[pasteonair]** |Whether to paste the script on the air block(true / false).|
| **[player]** |Player name|
| **[nametag]** |Name tag|
| **[repeat]** |See the list of [Repeat](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Plugin-Tutorial#repeat).|
| **[filter]** |See the list of [Filter](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Plugin-Tutorial#filter).|
| **[selector]** |See the list of [Selector](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Plugin-Tutorial#selector).|
| **[overwrite]** |Whether to overwrite the existing script(true / false).|

## Other Permissions
<table>
<tr><th>Description</th><th>Permission</th><th>Default</th></tr>
<tr><td>All permissions for options.</td><td>scriptblockplus.option.*</td><td>OP</td></tr>
<tr><td>All permissions for commands.</td><td>scriptblockplus.command.*</td><td>OP</td></tr>
<tr><td>All permissions for tools.</td><td>scriptblockplus.tool.*</td><td>OP</td></tr>
<tr><td>Script execution permission.</td><td>scriptblockplus.&lt;scripttype&gt;.use</td><td>All</td></tr>
<tr><td>Permission to use the ScriptEditor.</td><td>scriptblockplus.tool.scripteditor</td><td>OP</td></tr>
<tr><td>Permission to use the ScriptViewer.</td><td>scriptblockplus.tool.scriptviewer</td><td>OP</td></tr>
<tr><td>Permission to use the ScriptManager.</td><td>scriptblockplus.tool.scriptmanager</td><td>OP</td></tr>
<tr><td>Permission to use the BlockSelector.</td><td>scriptblockplus.tool.blockselector</td><td>OP</td></tr>
<tr><td>Permission to use the option.</td><td>scriptblockplus.option.&lt;optionid&gt;</td><td>OP / false(config.yml)</td></tr>
</table>