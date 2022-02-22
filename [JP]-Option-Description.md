### プレースホルダ
プレースホルダを指定することで、特定の値と置換することができます。  
`(例えば"@player <player>(例)"を作成した場合は、"yuttyann44581(例)"という文字列が表示されます。)`  
| プレースホルダ | 説明 |
|:---:|:---:|
| **&lt;player&gt;** | `"プレイヤーの名前"`に置換します。 |
| **&lt;world&gt;** | `"ワールドの名前"`に置換します。 |
| **PlaceholderAPI** | [プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPI`](https://www.spigotmc.org/resources/placeholderapi.6245/)が必要** |

### カラーコード
`&`の後に色を指定することで、文字列に色を設定することができます。  
**一部のオプションで利用可能な機能です。**  
| カラーコード | 説明 |
|:---:|:---:|
| **&(color)** | [Wiki](https://wiki.ess3.net/mc/)を参照してください。 |
| **&rc** | ランダムなカラーコードに置換します。 |

### エスケープシーケンス
エスケープ文字を指定することで、構文との衝突を回避することができます。  
**一部のオプションで利用可能な機能です。**  
| エスケープ | 説明 |
|:---:|:---:|
| **\b** | `" "`に置換します。 |
| **\c** | `","`に置換します。 |
| **\h** | `"-"`に置換します。 |
| **\o** | `":"`に置換します。 |
| **\p** | `"%"`に置換します。 |
| **\s** | `"/"`に置換します。 |
| **\l** | `"<"`に置換します。 |
| **\g** | `">"`に置換します。 |
| **\i** | `"["`に置換します。 |
| **\j** | `"]"`に置換します。 |

## オプション 一覧（ソート順）
| 記号 | 説明 |
|:---:|:---:|
| **&lt; &gt;** | 必ず記述が必要です。 |
| **[ ]** | 必要な場合のみ記述してください。 |
| **{ }** | `true` または `false` |

| ID | 構文 | 説明 |
|:---:|:---|:---|
|**action** |@action:&lt;アクション&gt; |指定したアクションと一致する場合有効です。<br />`shift`シフト、`left`左クリック、`right`右クリック<br />**`,`で区切る事で複数指定可能** |
|**blocktype** |@blocktype:&lt;ブロック&gt; |指定したブロックと一致する場合有効です。<br />**`,`で区切る事で複数指定可能** |
|**group** |@group:[ワールド/]&lt;グループ&gt; |指定したグループと一致する場合有効です。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**permission** |@perm:[ワールド/]&lt;権限&gt; |指定した権限と一致する場合有効です。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**discordrole** |@drole:&lt;ロール&gt; |指定したロールと一致する場合有効です。<br />`ロール`には数値を指定してください。<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/)が必要** |
|**discordchannel** |@dchannel:&lt;チャンネル&gt; |指定したボイスチャンネルと一致する場合有効です。<br />`チャンネル`には数値を指定してください。<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/)が必要** |
|[**if**](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description#if-解説) | @if &lt;値1&gt; &lt;演算子&gt;<br />&lt;値2&gt; [失敗メッセージ] | 計算の条件を満たした場合有効です。<br />`%value1%` **値1**に置換します。<br />`%value2%` **値2**に置換します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**oldcooldown** |@oldcooldown:&lt;秒数&gt; |旧仕様のクールダウンを実行します。<br />クールダウン中は、スクリプトを実行出来ません。<br />保存内容は[`スクリプトキー`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)、`座標`です。 |
|**cooldown** |@cooldown:&lt;秒数&gt; |新仕様のクールダウンを実行します。<br />クールダウン中は、スクリプトを実行出来ません。<br />保存内容は[`スクリプトキー`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)、`座標`、`UUID`です。 |
|**delay** |@delay:&lt;1/20秒&gt;[/**{待機}**] |スクリプトを遅延させて実行します。<br />`待機`が`false`の場合は、連続実行が可能です。 |
|**itemhand** |@hand:&lt;アイテム&gt;<br />[:ダメージ値] &lt;個数&gt; [名前] [概要] |指定した物を持っている場合有効です。<br />**※アイテムは消費しません。**<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**itemcost** |$item:&lt;アイテム&gt;<br />[:ダメージ値] &lt;個数&gt; [名前] [概要] |指定した物を所持している場合有効です。<br />**※アイテムを消費します。**<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**moneycost** |$cost:&lt;値段&gt; |所持金が`値段`を上回っている場合有効です。<br />**※お金を消費します。**<br />**`経済系のプラグイン`が必要** |
|**groupadd** |@groupADD:[ワールド/]&lt;グループ&gt; |プレイヤーにグループを追加します。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**groupremove** |@groupREMOVE:[ワールド/]&lt;グループ&gt; |プレイヤーのグループを削除します。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**permadd** |@permADD:[ワールド/]&lt;権限&gt; |プレイヤーに権限を追加します。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**permremove** |@permREMOVE:[ワールド/]&lt;権限&gt; |プレイヤーの権限を削除します。<br />**[`エスケープ`](#エスケープシーケンス)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**discordroleadd** |@droleADD:&lt;ロール&gt; |プレイヤーにロールを追加します。<br />`ロール`には数値を指定してください。<br />**`,`で区切る事で複数指定可能**<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/)が必要** |
|**discordroleremove** |@droleREMOVE:&lt;ロール&gt; |プレイヤーのロールを削除します。<br />`ロール`には数値を指定してください。<br />**`,`で区切る事で複数指定可能**<br />**[`DiscordSRV`](https://www.spigotmc.org/resources/discordsrv.18494/)が必要** |
|**say** |@say &lt;メッセージ&gt; |プレイヤーから`/say`コマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**server** |@server &lt;メッセージ&gt; |サーバー全体にメッセージを送信します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**toplayer** |@player &lt;メッセージ&gt; |プレイヤーにメッセージを送信します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**sound** |@sound:&lt;サウンド&gt;<br />-&lt;音量&gt;-&lt;高さ&gt;[-遅延]<br />[/**{全員に送信}**] |スクリプトの座標からサウンドを再生します。 |
|**title** |@title:&lt;メイン&gt;[/サブ]<br />[/表示-待機-消滅] |プレイヤーにタイトルを表示します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**actionbar** |@actionbar:&lt;メッセージ&gt;[/秒数] |プレイヤーにアクションバーを表示します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**bypassop** |@bypass &lt;コマンド&gt; |一時的にOPを与えてコマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**bypassperm** |@bypassPERM:[ワールド/]<br />&lt;権限&gt; &lt;コマンド&gt; |一時的に権限を与えてコマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**bypassgroup** |@bypassGROUP:[ワールド/]<br />&lt;グループ&gt; &lt;コマンド&gt; |一時的にグループを与えてコマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能**<br />**`権限系のプラグイン`が必要** |
|**command** |@command &lt;コマンド&gt; |プレイヤーからコマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**console** |@console &lt;コマンド&gt; |コンソールからコマンドを実行します。<br />**[`エスケープ`](#エスケープシーケンス)と[`カラーコード`](#カラーコード)が利用可能** |
|**execute** |@execute:&lt;[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)&gt;<br />/&lt;ワールド,x,y,z&gt; |指定座標のスクリプトを実行します。 |
|**amount** |@amount:&lt;回数&gt; |実行回数に制限を設けます。<br />条件を満たすとスクリプトを`削除`します。 |
|**invalid** |@invalid |イベントの実行をキャンセルします。<br />`例えば"sbp break create @invalid"と設定した場合は、`<br />`ブロックが破壊できなくなります。` |

## If 解説
| 関係演算子 | 例 | 説明 |
|:---:|:---:|:---|
|**==** |a == b |`a`と`b`が等しい|
|**!=** |a != b |`a`と`b`が等しくない|
|**>** |a > b |`a`が`b`より大きい|
|**>=** |a >= b |`a`が`b`より大きいか等しい|
|**<** |a < b |`a`が`b`より小さい|
|**<=** |a <= b |`a`が`b`より小さいか等しい|

| 値 | 説明 |
|:---|:---|
|**数値** |小数点も使用可能 |
|**文字列** |演算子"=="、"!="のみ使用可能です。 |
|**プレースホルダ(Default)** | <a href="#place-d">下記を参照</a> |
|**プレースホルダ(PlaceholderAPI)** |[プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPI`](https://www.spigotmc.org/resources/placeholderapi.6245/)が必要** |

<br />
<details open>
    <summary name="place-d">プレースホルダ（デフォルト）</summary>

| プレースホルダ | 説明 |
|:---|:---|
|**%player_others_in_range_&lt;distance&gt;%** | 周囲のプレイヤー数 |
|**%player_count_[[scriptkey](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)/]&lt;world&gt;,&lt;x&gt;,&lt;y&gt;,&lt;z&gt;%** | 指定座標のスクリプトの実行回数 |
|**%player_ping_&lt;player&gt;%** | PING値 |
|**%server_online_&lt;world&gt;%** | ワールドのプレイヤー数 |
|**%objective_score_&lt;objectname&gt;%** | オブジェクトスコア |
|**%server_online%** | オンラインプレイヤー数 |
|**%server_offline%** | オフラインプレイヤー数 |
|**%player_count%** | スクリプトの実行回数（座標別） |
|**%player_ping%** | PING値 |
|**%player_x%** | プレイヤー X座標 |
|**%player_y%** | プレイヤー Y座標 |
|**%player_z%** | プレイヤー Z座標 |
|**%player_bed_x%** | ベッド X座標 |
|**%player_bed_y%** | ベッド Y座標 |
|**%player_bed_z%** | ベッド Z座標 |
|**%player_compass_x%** | コンパス X座標 |
|**%player_compass_y%** | コンパス Y座標 |
|**%player_compass_z%** | コンパス Z座標 |
|**%player_gamemode%** | ゲームモード |
|**%player_world_time%** | ワールド時間 |
|**%player_exp%** | 現在の経験値 |
|**%player_exp_to_level%** | 次のレベルまでに必要な経験値 |
|**%player_level%** | レベル |
|**%player_fly_speed%** | 飛行速度 |
|**%player_food_level%** | 満腹度 |
|**%player_health%** | 残量HP |
|**%player_health_scale%** | HPのスケール |
|**%player_last_damage%** | 最後のダメージ |
|**%player_max_health%** | 最大HP |
|**%player_max_air%** | 最大酸素量 |
|**%player_max_no_damage_ticks%** | 最大無敵時間 |
|**%player_no_damage_ticks%** | 無敵時間 |
|**%player_time%** | 現在のタイムスタンプ |
|**%player_time_offset%** | プレイヤー時間 |
|**%player_remaining_air%** | 現在の酸素量 |
|**%player_saturation%** | 空腹度 |
|**%player_sleep_ticks%** | 睡眠時間 |
|**%player_ticks_lived%** | エンティティの年齢 |
|**%player_seconds_lived%** | エンティティの年齢 |
|**%player_minutes_lived%** | エンティティの年齢 |
|**%player_total_exp%** | 死亡画面に表示されるスコア |
|**%player_walk_speed%** | 歩行速度 |
|**%vault_eco_balance%** | 所持金 **`経済系のプラグイン`が必要** |
</details>