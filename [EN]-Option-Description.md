## Option List
| Placeholder | Description |
|:---:|:---:|
| **&lt;player&gt;** | Player name |
| **&lt;world&gt;** | World name |
| **PlaceholderAPI** | [Placeholder List](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`Placeholder API is required.`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

| Symbol | Description |
|:---:|:---:|
| **&lt; &gt;** |This is an item that must be written|
| **[ ]** |Describe only when necessary|
| **{ }** |`true` or `false`|

| ID | Syntax | Description |
|:---:|:---|:---|
|**scriptaction** |@scriptaction:&lt;Action&gt;<br />Multiple specifications can be specified<br />by separating them with `,`. |Effective when the specified conditions are met.<br />`shift` Shift<br />`left` LeftClick<br />`right` RightClick |
|**blocktype** |@blocktype:&lt;BlockID&gt;<br />Multiple specifications can be specified<br />by separating them with `,`. |Effective when it matches the specified block.<br />For block ID, refer to `Material`. |
|**group** |@group:[World/]&lt;GroupID&gt; |Valid if it matches the specified group.<br />**`Permission plugin is required.`** |
|**permission** |@perm:[World/]&lt;Node&gt; |Valid if it matches the specified permissions. |]
|**discordrole** |@drole:&lt;RoleID&gt; |Valid if the role matches the specified role.<br />Please specify a numeric value for **`ID`**.<br />**`DiscordSRV is required.`** |
|**discordchannel** |@dchannel:&lt;ChannelID&gt; |Valid if it matches the specified voice channel.<br />Please specify a numeric value for **`ID`**.<br />**`DiscordSRV is required.`** |
|**calculation** |@calc:&lt;Value1&gt; &lt;Operator&gt;<br />&lt;Value2&gt; [Failure message] |Effective when the conditions are met.<br />`%value1%` Value1<br />`%value2%` Value2<br />`%operator%` Operator<br />See [`Calculation`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Option-Description#calculation). |
|**oldcooldown** |@oldcooldown:&lt;Second&gt; |Performs the old cooldown.<br />Cannot run if Cooltime is activated.<br />The save format is `Coords`. |
|**cooldown** |@cooldown:&lt;Second&gt; |Perform the new cooldown.<br />Cannot run if Cooltime is activated.<br />The save format is [`ScriptKey`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission), `UUID`, `Coords`. |
|**delay** |@delay:&lt;Tick&gt;[/**{Stay}**] |Run the script with a delay.<br />If the `Stay` is true,<br />you cannot run again if the delay is active. |
|**itemhand** |@hand:&lt;ItemID&gt;<br />[:Damage] Amount [Name][:Lore] |Valid if you have the specified item in your hand.<br />Does not consume items. |
|**itemcost** |$item:&lt;ItemID&gt;<br />[:Damage] Amount [Name][:Lore] |Valid if the specified item is in the inventory.<br />Consume the item. |
|**moneycost** |$cost:&lt;price&gt; |It is effective when the amount of money in possession exceeds the price.<br />Consume money.<br />**`Economic plugin is required.`** |
|**groupadd** |@groupADD:[World/]&lt;GroupID&gt; |Add a group to the player.<br />**`Permission plugin is required.`** |
|**groupremove** |@groupREMOVE:[World/]&lt;GroupID&gt; |Removes a group of player's.<br />**`Permission plugin is required.`** |
|**permadd** |@permADD:[World/]&lt;Node&gt; |Add permissions to the player.<br />**`Permission plugin is required.`** |
|**permremove** |@permREMOVE:[World/]&lt;Node&gt; |Removes player permissions.<br />**`Permission plugin is required.`** |
|**discordroleadd** |@droleADD:&lt;RoleID&gt;<br />Multiple specifications can be specified<br />by separating them with `,`. |Add a role to the player.<br />Please specify a numeric value for **`ID`**.<br />**`DiscordSRV is required.`** |
|**discordroleremove** |@droleREMOVE:&lt;RoleID&gt;<br />Multiple specifications can be specified<br />by separating them with `,`. |Removes a player's role.<br />Please specify a numeric value for **`ID`**.<br />**`DiscordSRV is required.`** |
|**say** |@say &lt;Message&gt; |Let the player execute the `Say` command. |
|**server** |@server &lt;Message&gt; |Send a message to the entire server.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**toplayer** |@player &lt;Message&gt; |Send a message to the player.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**sound** |@sound:&lt;SoundID&gt;<br />-&lt;Volume&gt;-&lt;Pitch&gt;[-Delay]<br />[/**{Send to all players}**] |Plays a sound from player coords. |
|**title** |@title:&lt;Main&gt;[/Sub]<br />[/FadeIn-Stay-FadeOut] |Display the title on the player's screen.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**actionbar** |@actionbar:&lt;Message&gt;[/Second] |Show the action bar to the player.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**bypassop** |@bypass [/]&lt;Command&gt; |Temp give OP and execute the command.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**bypassperm** |@bypassPERM:[/]&lt;Command&gt;<br />[/World]&lt;/Node&gt; |Temp give Permission and execute the command.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**bypassgroup** |@bypassGROUP:[/]&lt;Command&gt;<br />[/World]&lt;/GroupID&gt; |Temp give Group and execute the command.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**command** |@command [/]&lt;Command&gt; |Run commands from the player.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**console** |@console [/]&lt;Command&gt; |Run commands from the console.<br />RandomColor`&rc`, [ColorCode](https://wiki.ess3.net/mc/) |
|**execute** |@execute:&lt;[ScriptKey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BEN%5D-Command-and-Permission)&gt;<br />/&lt;World,X,Y,Z&gt; |Execute the script of the specified coords. |
|**amount** |@amount:&lt;Amount&gt; |Limit the number of executions.<br />If the conditions are met, the setting will be'Deleted'. |

## Calculation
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
|**Placeholder(PlaceholderAPI)** |[Placeholder List](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`Placeholder API is required.`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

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
|**%player_ticks_lived%** | The age of the entity.(Tick) |
|**%player_seconds_lived%** | The age of the entity.(Second) |
|**%player_minutes_lived%** | The age of the entity.(Minute) |
|**%player_total_exp%** | The score displayed on the death screen. |
|**%player_walk_speed%** | The walking speed. |
|**%vault_eco_balance%** | The money I have. **`Economic plugin is required.`** |
</details>