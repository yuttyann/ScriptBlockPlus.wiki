## ScriptType
<table>
<tr><th>ScriptType</th><th>Description</th></tr>
<tr><th>interact</th><th>When you click on a block.</th></tr>
<tr><th>break</th><th>When you destroy a block.</th></tr>
<tr><th>walk</th><th>When I walked on the block.</th></tr>
<tr><th>hit</th><th>When a projectile hits a block.</th></tr>
</table>

## ScriptBlockPlus Commands
See the [Language File](https://github.com/yuttyann/ScriptBlockPlus/tree/master/src/main/resources/lang) for command descriptions.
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
<tr><td>export &lt;sound | material&gt;</td><td>scriptblockplus.command.export</td><td>OP</td></tr>
<tr><td>&lt;scripttype&gt; create &lt;options&gt;</td><td>scriptblockplus.command.&lt;scripttype&gt;</td><td>OP</td></tr>
<tr><td>&lt;scripttype&gt; add &lt;options&gt;</td><td>scriptblockplus.command.&lt;scripttype&gt;</td><td>OP</td></tr>
<tr><td>&lt;scripttype&gt; remove</td><td>scriptblockplus.command.&lt;scripttype&gt;</td><td>OP</td></tr>
<tr><td>&lt;scripttype&gt; view</td><td>scriptblockplus.command.&lt;scripttype&gt;</td><td>OP</td></tr>
<tr><td>&lt;scripttype&gt; run &lt;world&gt; <br />&lt;x&gt; &lt;y&gt; &lt;z&gt;</td><td>scriptblockplus.command.&lt;scripttype&gt;</td><td>OP</td></tr>
<tr><td>selector paste &lt;pasteonair&gt; [overwrite]</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
<tr><td>selector remove</td><td>scriptblockplus.command.selector</td><td>OP</td></tr>
</table>

## ScriptBlockPlus Arguments
<table>
<tr><th>Name</th><th>Description</th></tr>
<tr><th>&lt;scripttype&gt;</th><th>ScriptType</th></tr>
<tr><th>&lt;world&gt;</th><th>World mame</th></tr>
<tr><th>&lt;x&gt; &lt;y&gt; &lt;z&gt;</th><th>X, Y, Z coordinate</th></tr>
<tr><th>&lt;pasteonair&gt;</th><th>Whether to paste the script on the air block.(true / false)</th></tr>
<tr><th>&lt;sound | material&gt;</th><th>Output Bukkit API Material or Sound information to TXT.</th></tr>
<tr><th>[overwrite]</th><th>Whether to overwrite the existing script.(true / false)</th></tr>
</table>

## Other Permissions
<table>
<tr><th>Description</th><th>Permission</th><th>Default</th></tr>
<tr><td>All permissions for options.</td><td>scriptblockplus.option.*</td><td>OP</td></tr>
<tr><td>All permissions for commands.</td><td>scriptblockplus.command.*</td><td>OP</td></tr>
<tr><td>All permissions for tools.</td><td>scriptblockplus.tool.*</td><td>OP</td></tr>
<tr><td>Script execution permission.</td><td>scriptblockplus.&lt;scripttype&gt;.use</td><td>All</td></tr>
<tr><td>Permission to use the range selection tool.</td><td>scriptblockplus.tool.blockselector</td><td>OP</td></tr>
<tr><td>Permission to use the edit tool.</td><td>scriptblockplus.tool.scripteditor</td><td>OP</td></tr>
<tr><td>Permission to use the search tool.</td><td>scriptblockplus.tool.scriptviewer</td><td>OP</td></tr>
<tr><td>Permission to use the option.</td><td>scriptblockplus.option.&lt;optionid&gt;</td><td>OP / false(config.yml)</td></tr>
</table>