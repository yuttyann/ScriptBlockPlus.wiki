**The main important functions are explained in this section.**

Running the script
-----------

### Overview
It can be executed by [API](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-API-Tutorial) or [Command](#running-the-script), but basically it is executed based on the condition of the **ScriptKey**.  
`(For example, if you want to execute a script that is set to "interact", you need to click on the target block.)`
| ScriptKey | Description |
|:---:|:---|
| **interact** |When you click on a block.|
| **break** |When you destroy a block.|
| **walk** |When you walked on the block.|
| **hit** |When a projectile hits a block.|

### Run script in redstone
This will only work if you have enabled the [setting to run script in redstone](#make-the-script-work-with-redstone).  
**Searches for players in the surrounding area based on the selector and filters that have been set.**  
`(For example, if "@p" is set, it will search for the nearest player and execute the script on them.)`

### Inverting an Option result
You can invert the result by adding **`!`** to the first letter of the [Option](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Option-Description).  
`(For example, "[!$item:stone 1] [@command heal]" will execute the command only if you do not have the stone.)`

Selector
-----------

| Placeholder | Description |
|:---:|:---|
| **&lt;world&gt;** |World name|
| **&lt;online&gt;** |Number of players online|
| **&lt;players&gt;** |Number of players in the world|

### Description
[See this site for more information.](https://minecraft.gamepedia.com/Commands#Target_selectors)

Repeat
-----------

| Argment | Description |
|:---|:---|
| **tick=`tick`** |Sets the interval for repeats.<br>`tick` should be an **Integer**|
| **delay=`tick`** |Sets the time to start repeating.<br>`tick` should be an **Integer**|
| **limit=`number`** |Limit the number of executions.<br>`number` should be an **Integer**|

### Description
You can use repeat to run the script repeatedly.  
Basically, it is written in the form of `repeat{argument=value}`.  
It is also possible to specify more than one repeat by writing `repeat{argument=value,argument=value}`.  
`(For example, if "repeat{tick=20} @p" is set, the script will be executed every second for the nearest player.)`

Filter
-----------

| Argment | Description |
|:---|:---|
| **op=`has`** |Check if the player has the **OP**.<br>`has` must be **true** or **false**.|
| **perm=`node`** |Check if the player has the **Permisson**.<br>`node` should be a **Permission Node**.|
| **limit=`number`** |Limit the number of executions.<br>`number` should be an **Integer**.|

### Description
Filters can be used to narrow down the results of the selector.  
Basically, it is written in the form of `filter{argument=value}`.  
It is also possible to specify more than one filter by writing `filter{argument=value,argument=value}`.  
`(For example, if "filter{op=true,limit=1} @a[sort=nearest]" is set, it will target the closest player who has the OP.)`

Commands
-----------

### Arguments
| Argument | Description |
|:---:|:---|
| **&lt;scriptkey&gt;** |See the list of [ScriptKey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission#scriptkey).|
| **&lt;options&gt;** |See the list of [Option](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Option-Description).|
| **&lt;world&gt;** |World name|
| **&lt;x&gt; &lt;y&gt; &lt;z&gt;** |X, Y, Z coordinates.|
| **[pasteonair]** |Whether to paste the script on the air block(true / false).|
| **[player]** |Player name|
| **[nametag]** |Name tag|
| **[repeat]** |See the list of [Repeat](#repeat).|
| **[filter]** |See the list of [Filter](#filter).|
| **[selector]** |See the list of [Selector](#selector).|
| **[overwrite]** |Whether to overwrite the existing script(true / false).|

### Running the script
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; run [player] &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt;** |Executes the Script at the specified coordinates.|

### Edit and View scripts
After executing the command, `Right Click` on any block.  
You can specify multiple Options by enclosing them in parentheses `[...]`.  
`(For example, [@player &aHEAL!!] [@bypass /heal])`
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; create &lt;options&gt;** |Create a new script to the block.<br>`The previous settings will be deleted and overwritten.`|
| **/sbp &lt;scriptkey&gt; add &lt;options&gt;** |Add a new script to the block.<br>`Adds only the specified options, leaving the settings unchanged.`|
| **/sbp &lt;scriptkey&gt; remove** |Remove the script from the block.<br>`Delete all settings, including cool time, etc.`|
| **/sbp &lt;scriptkey&gt; view** |View the script for the block.|

### Make the script work with redstone
After executing the command, `Right Click` on any block.
| Command | Description |
|:---|:---|
| **/sbp &lt;scriptkey&gt; redstone [repeat] [filter] [selector]** |Set if the script works with Redstone.|

### Paste the script into the selected area
First, use the `Script Editor` to copy the Script for any block.  
Then use the `Block Selector` to select a range, and execute the command to paste.
| Command | Description |
|:---|:---|
| **/sbp selector paste [pasteonair] [overwrite]** |Paste the script into the selection.|

### Delete scripts in the selected range
Use the `Block Selector` to select a range, and then execute the command to delete it.  
| Command | Description |
|:---|:---|
| **/sbp selector remove** |Remove the script into the selection.|

Tools
-----------

### Getting the tools
| Command | Description |
|:---|:---|
| **/sbp tool** |Distribute the tools to the sender.|

### Script Editor
**[This tool supports script editing.](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/en.yml#L61)**  
[If you want to paste a script into the selected area](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Plugin-Tutorial#paste-the-script-into-the-selected-area), copy the script in `Script Editor` and then execute the command.

### Script Viewer
**[This tool supports script checking.](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/en.yml#L70)**  
| [NMS](https://sodocumentation.net/bukkit/topic/9576/nms) | Description |
|:---|:---|
| **Enabled** |Searches for scripts within a `15m` radius around the player.<br>Air blocks are shown in blue, other blocks in green.<br>**Since it searches and displays blocks that are not emitting light, the load is not very high.**|
| **Disabled** |Searches for scripts within a `10m` radius around the player.<br>Air blocks are shown in light blue, and other blocks in yellow-green.<br>**Every 0.5 seconds, a large number of particles are being sent, so the load is considerable.**|

### Script Manager
**[This tool supports script management.](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/ja.yml#L77)**  
**== Description of the text input window ==**  
You can use the left item to reset the text, and the right item to end the input.  
Also, if the text you're editing exceeds the maximum number of editable characters in the anvil, a warning will be displayed.  

**== Description of the search window ==**  
| Item name (default) | Description |
|:---|:---|
| **Specify script** | Open the text input window.<br>Search word`Script`<br>(Example)`@player HelloWorld`, searches for scripts with the specified script. |
| **Specify time** | Open the text input window.<br>Search words`yyyy/MM/dd` `yyyy/MM/dd~yyyy/MM/dd`<br>(Example)`2021/10/01`, search for scripts with the specified date.<br>(Example)`2021/10/01~2021/10/31`, searches for scripts between the specified dates. |
| **Specify coords** | Open the text input window.<br>Search words`world` `world:...` `x,y,z` `x,y,z~x,y,z`<br>(Example)`world`, searches for scripts with the specified world name.<br>(Example)`world:(coords)`, searches for scripts in the specified world and coords.<br>(Example)`10,10,10`, searches the script for the specified coords.<br>(Example)`10,10,10~20,20,20`, searches for scripts between the specified coords. |
| **Specify nametag** | Open the text input window.<br>Search word`NameTag`<br>(Example)`Example`, searches for scripts with the specified name tag. |
| **ScriptKey** | Switches the [ScriptKey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission#scriptkey) for searching. |
| **Next page** | Switches the page for the searched script. |
| **Prev page** | Switches the page for the searched script. |
| **Reset** | Reset the displayed information. |
| **Script** | Open the Settings window. |

**== Description of the Settings window ==**  
| Item name (default) | Description |
|:---|:---|
| **Edit target selector** | Open the text input window. |
| **Edit script** | Open the text input window.<br>Left-click to change the editing target, and right-click to edit the script. |
| **Edit nametag** | Open the text input window. |
| **Teleport** | Teleports to the script's coords. |
| **Execute** | Execute the script. |
| **Information** | Displays information about the script.<br>Click to update the information. |
| **Copy** | Copy the script.<br>Click again to cancel the copy. |
| **Paste** | Paste the script. |

### Block Selector
**[This tool supports range selection.](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/message/en.yml#L83)**  

Config
-----------

### SortScripts
If you have enabled [`SortScripts`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config/en.yml#L30), the Options will be sorted in the order in which they are registered.  
**This is a useful feature that sorts the Options in the best possible order.**
```
------------------------------------
|   config.yml/SortScripts: true   |
------------------------------------
[@command /heal][@actionbar:You have been healed.][@delay:100] ---> [@delay:100][@actionbar:You have been healed.][@command /heal]

-------------------------------------
|   config.yml/SortScripts: false   |
-------------------------------------
[@command /heal][@actionbar:You have been healed.][@delay:100] ---> No change
```

### OptionPermission

If [`OptionPermission`](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/resources/config/en.yml#L46) is enabled, [Permission](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission#other-permissions) will be required to execute the option.  
**Permission:** `scriptblockplus.option.<optionid>`
| Argment | Description |
|:---:|:---|
| **&lt;optionid&gt;** |See `ID` in the list of [Options](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Option-Description).|