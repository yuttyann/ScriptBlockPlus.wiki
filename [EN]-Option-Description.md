### Placeholder
By specifying a placeholder, you can replace it with a specific value.  
`(For example, if you create "@player <player>(example)", the string "yuttyann44581(example)" will be displayed.)`  
| Placeholder | Description |
|:---:|:---:|
| **&lt;player&gt;** | Replace with `"Player name"`. |
| **&lt;world&gt;** | Replace with `"World name"`. |
| **PlaceholderAPI** | [Placeholder List](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPI`](https://www.spigotmc.org/resources/placeholderapi.6245/) is required.** |

### ColorCode
By specifying a color after `&`, you can set the color.  
**This feature is available in some options.**  
| ColorCode | Description |
|:---:|:---:|
| **&(color)** | See the [Wiki](https://wiki.ess3.net/mc/) for more information on colors. |
| **&rc** | Replace with a random colorcode. |

### Escape Sequence
By specifying escape characters, you can avoid conflicts with settings.  
**This feature is available in some options.**  
| Escape | Description |
|:---:|:---:|
| **\a** | Replace with `"&"`. |
| **\b** | Replace with `" "`. |
| **\c** | Replace with `","`. |
| **\h** | Replace with `"-"`. |
| **\o** | Replace with `":"`. |
| **\p** | Replace with `"%"`. |
| **\s** | Replace with `"/"`. |
| **\l** | Replace with `"<"`. |
| **\g** | Replace with `">"`. |
| **\i** | Replace with `"["`. |
| **\j** | Replace with `"]"`. |

## Option List
| Symbol | Description |
|:---:|:---:|
| **&lt; &gt;** | It must be written. |
| **[ ]** | Write only if necessary. |
| **{ }** | `true` or `false` |

| ID | Syntax | Description |
|:---:|:---|:---|
|**action** |@action:&lt;Action&gt; |Valid if it matches the specified action.<br />`shift`Shift, `left`LeftClick, `right`RightClick<br />You can specify more than one by separating them with `,`. |
|**blocktype** |@blocktype:&lt;BlockId&gt; |Valid if it matches the specified block.<br />You can specify more than one by separating them with `,`. |
|**group** |@group:[World/]&lt;Group&gt; |Valid if it matches the specified group.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**permission** |@perm:[World/]&lt;Node&gt; |Valid if it matches the specified permission.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**discordrole** |@drole:&lt;Role&gt; |Valid if it matches the specified role.<br />Please specify a numeric value for `Role`.<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/) is required.** |
|**discordchannel** |@dchannel:&lt;Channel&gt; |Valid if it matches the specified channel.<br />Please specify a numeric value for `Channel`.<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/) is required.** |
|[**if**](#if) |@if &lt;Value1&gt; &lt;Operator&gt;<br />&lt;Value2&gt; [FailMessage] |It is valid when the conditions of the calculation are met.<br />`%value1%` will be replaced with the **Value1**.<br />`%value2%` will be replaced with the **Value2**.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**oldcooldown** |@oldcooldown:&lt;Second&gt; |Performs the old cooldown.<br />Cannot run if Cooldown is activated.<br />The saved contents are [`ScriptKey`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission), `Location`. |
|**cooldown** |@cooldown:&lt;Second&gt; |Perform the new cooldown.<br />Cannot run if Cooldown is activated.<br />The saved contents are [`ScriptKey`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission), `Location`, `UUID`. |
|**delay** |@delay:&lt;Tick&gt;[/**{Stay}**] |Run the script with a delay.<br />If `Stay` is `false`, continuous execution is possible. |
|**itemhand** |@hand:&lt;ItemId&gt;<br />[:Damage] &lt;Amount&gt; [Name] [Lore] |Valid if you have the specified item in your hand.<br />**No items are consumed.**<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**itemcost** |$item:&lt;ItemId&gt;<br />[:Damage] &lt;Amount&gt; [Name] [Lore] |Valid if the specified item is in the inventory.<br />**Consumes an item.**<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**moneycost** |$cost:&lt;Price&gt; |It is valid if your cash on hand is greater than the `price`.<br />**Pay the money.**<br />**`Economy plugin` is required.** |
|**groupadd** |@groupADD:[World/]&lt;Group&gt; |Add a group to the player.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**groupremove** |@groupREMOVE:[World/]&lt;Group&gt; |Remove a group of player.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**permadd** |@permADD:[World/]&lt;Node&gt; |Add permission to the player.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**permremove** |@permREMOVE:[World/]&lt;Node&gt; |Remove player permission.<br />**[`Escape`](#escape-sequence) can be used.**<br />**`Permission plugin` is required.** |
|**discordroleadd** |@droleADD:&lt;Role&gt; |Add a role to the player.<br />Please specify a numeric value for `Role`.<br />You can specify more than one by separating them with `,`.<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/) is required.** |
|**discordroleremove** |@droleREMOVE:&lt;Role&gt; |Remove a player role.<br />Please specify a numeric value for `Role`.<br />You can specify more than one by separating them with `,`.<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/) is required.** |
|**say** |@say &lt;Message&gt; |Let the player execute the `/say` command.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**server** |@server &lt;Message&gt; |Send a message to the entire server.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**toplayer** |@player &lt;Message&gt; |Send a message to the player.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**sound** |@sound:&lt;SoundId&gt;<br />-&lt;Volume&gt;-&lt;Pitch&gt;[-Delay]<br />[/**{Send to all players}**] |Plays a sound from player coords. |
|**title** |@title:&lt;Main&gt;[/Sub]<br />[/FadeIn-Stay-FadeOut] |Displays the title to the player.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**actionbar** |@actionbar:&lt;Message&gt;[/Second] |Displays an actionbar on the player.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**bypassop** |@bypass &lt;Command&gt; |Temp give OP and execute the command.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**bypassperm** |@bypassPERM:[World/]<br />&lt;Node&gt; &lt;Command&gt; |Temp give Permission and execute the command.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.**<br />**`Permission plugin` is required.** |
|**bypassgroup** |@bypassGROUP:[World/]<br />&lt;Group&gt; &lt;Command&gt; |Temp give Group and execute the command.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.**<br />**`Permission plugin` is required.** |
|**command** |@command &lt;Command&gt; |Run commands from the player.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**console** |@console &lt;Command&gt; |Run commands from the console.<br />**[`Escape`](#escape-sequence) and [`ColorCode`](#colorcode) can be used.** |
|**execute** |@execute:&lt;[ScriptKey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission)&gt;<br />/&lt;World,X,Y,Z&gt; |Execute the script of the specified coords. |
|**amount** |@amount:&lt;Amount&gt; |Limit the number of executions.<br />Remove the script when the condition is met. |
|**invalid** |@invalid |Cancel execution of the event.<br />`For example, if you set "sbp break create @invalid", the block will be unbreakable.` |

## If
| Operator | Example | Description |
|:---:|:---:|:---|
|**==** |a == b |True if `a` and `b` are equal |
|**!=** |a != b |True if `a` and `b` are not equal |
|**>** |a > b |True if `a` is greater than `b` |
|**>=** |a >= b |True if `a` is greater than or equal to `b` |
|**<** |a < b |True if `a` is less than `b` |
|**<=** |a <= b |True if `a` is less than or equal to `b` |

| Value | Description |
|:---|:---|
|**Number** |Decimal point can also be used. |
|**String** |Only the operator "==", "!=" can be used. |
|**Placeholder(Default)** | <a href="#place-d">Please refer to the following.</a> |
|**Placeholder(PlaceholderAPI)** |[Placeholder List](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPI`](https://www.spigotmc.org/resources/placeholderapi.6245/) is required.** |

<br />
<details open>
    <summary name="place-d">Placeholder(Default)</summary>

| Placeholder | Description |
|:---|:---|
|**%player_others_in_range_&lt;distance&gt;%** | The number of players around you. |
|**%player_count_[[scriptkey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission)/]&lt;world&gt;,&lt;x&gt;,&lt;y&gt;,&lt;z&gt;%** | The number of times the script with the specified coords is executed. |
|**%player_ping_&lt;player&gt;%** | Ping |
|**%server_online_&lt;world&gt;%** | The number of players in the world. |
|**%objective_score_&lt;objectname&gt;%** | The score of the object. |
|**%server_online%** | The number of players online. |
|**%server_offline%** | The number of players offline. |
|**%player_count%** | The number of times the script has been executed. |
|**%player_ping%** | Ping |
|**%player_x%** | X coordinate of player |
|**%player_y%** | Y coordinate of player |
|**%player_z%** | Z coordinate of player |
|**%player_bed_x%** | X coordinate of player's bed |
|**%player_bed_y%** | Y coordinate of player's bed |
|**%player_bed_z%** | Z coordinate of player's bed |
|**%player_compass_x%** | X coordinate of player's compass |
|**%player_compass_y%** | Y coordinate of player's compass |
|**%player_compass_z%** | Z coordinate of player's compass |
|**%player_gamemode%** | The game mode of the player. |
|**%player_world_time%** | The time of the world the player is in. |
|**%player_exp%** | The experience value of the player. |
|**%player_exp_to_level%** | The experience level of the player up to the next level. |
|**%player_level%** | The level of the player. |
|**%player_fly_speed%** | The flight speed of the player. |
|**%player_food_level%** | The foodlevel of the player. |
|**%player_health%** | The HP of the player. |
|**%player_health_scale%** | The scale of the player's HP. |
|**%player_last_damage%** | The player's last damage. |
|**%player_max_health%** | The Max HP of the player. |
|**%player_max_air%** | The maximum oxygen amount for the player. |
|**%player_max_no_damage_ticks%** | The maximum invincible time for the player. |
|**%player_no_damage_ticks%** | The player's invincible time. |
|**%player_time%** | The player's current time stamp. |
|**%player_time_offset%** | The player's current time. |
|**%player_remaining_air%** | The player's current oxygen content. |
|**%player_saturation%** | The saturation of the player. |
|**%player_sleep_ticks%** | The sleep ticks of the player. |
|**%player_ticks_lived%** | The age of the entity. |
|**%player_seconds_lived%** | The age of the entity. |
|**%player_minutes_lived%** | The age of the entity. |
|**%player_total_exp%** | The score displayed on the death screen. |
|**%player_walk_speed%** | The walking speed. |
|**%vault_eco_balance%** | The money I have. **`Economy plugin` is required.** |
</details>