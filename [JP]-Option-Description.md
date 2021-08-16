## オプション 一覧（ソート順）
| プレースホルダ | 説明 |
|:---:|:---:|
| **&lt;player&gt;** | プレイヤー名 |
| **&lt;world&gt;** | ワールド名 |
| **PlaceholderAPI** | [プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPIが必要`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

| 記号 | 説明 |
|:---:|:---:|
| **&lt; &gt;** |必須な項目|
| **[ ]** |必須ではない項目|
| **{ }** |`true` or `false`|

| ID | 構文 | 説明 |
|:---:|:---|:---|
|**scriptaction** |@scriptaction:&lt;アクション&gt;<br />`,`で区切ると複数可能 |指定した条件と一致する場合有効です。<br />`shift` シフト<br />`left` 左クリック<br />`right` 右クリック |
|**blocktype** |@blocktype:&lt;ブロックID&gt;<br />`,`で区切ると複数可能 |指定したブロックと一致する場合有効です。<br />ブロックIDは`Material`を参照してください。 |
|**group** |@group:[ワールド/]<br />&lt;グループ&gt; |指定したグループと一致する場合有効です。<br />**`パーミッション系のプラグインが必要`** |
|**permission** |@perm:[ワールド/]<br />&lt;権限&gt; |指定した権限と一致する場合有効です。<br />**`パーミッション系のプラグインが必要`** |
|**discordrole** |@drole:&lt;ロールID&gt; |指定したロールと一致する場合有効です。<br />**`ID`** には数値を指定してください。<br />**`DiscordSRVが必要`** |
|**discordchannel** |@dchannel:&lt;チャンネルID&gt; |指定したボイスチャンネルと一致する場合有効です。<br />**`ID`** には数値を指定してください。<br />**`DiscordSRVが必要`** |
|**calculation** |@calc:&lt;値1&gt; &lt;演算子&gt;<br />&lt;値2&gt; [失敗メッセージ] |計算の条件を満たした場合有効です。<br />`%value1%` 値1<br />`%value2%` 値2<br />`%operator%` 演算子<br />[`Calculation解説`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Option-Description#calculation-解説)を参照 |
|**oldcooldown** |@oldcooldown:&lt;秒数&gt; |旧仕様のクールダウンを実行します。<br />指定した秒数間は再度実行不可です。<br />保存形式は **`座標`** のみです。 |
|**cooldown** |@cooldown:&lt;秒数&gt; |新仕様のクールダウンを実行します。<br />指定した秒数間は再度実行不可です。<br />保存形式は [`ScriptKey`](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)、`UUID`、**`座標`** です。 |
|**delay** |@delay:&lt;1/20秒&gt;[/**{待機}**] |スクリプトを遅延させて実行します。<br />**待機**が`True`の場合は、<br />遅延が終了するまで実行することは出来ません。 |
|**itemhand** |@hand:&lt;アイテムID&gt;<br />[:ダメージ値] &lt;個数&gt; [名前][:概要欄] |指定した物を持っている場合有効です。<br />※アイテムは消費しません。|
|**itemcost** |$item:&lt;アイテムID&gt;<br />[:ダメージ値] &lt;個数&gt; [名前][:概要欄] |指定した物を所持している場合有効です。<br />※アイテムを消費します。|
|**moneycost** |$cost:&lt;値段&gt; |所持金が値段を上回っている場合有効です。<br />※お金を消費します。<br />**`経済系のプラグインが必要`** |
|**groupadd** |@groupADD:[ワールド/]&lt;グループ&gt; |プレイヤーにグループを追加します。<br />**`パーミッション系のプラグインが必要`** |
|**groupremove** |@groupREMOVE:[ワールド/]&lt;グループ&gt; |プレイヤーのグループを削除します。<br />**`パーミッション系のプラグインが必要`** |
|**permadd** |@permADD:[ワールド/]&lt;権限&gt; |プレイヤーに権限を追加します。<br />**`パーミッション系のプラグインが必要`** |
|**permremove** |@permREMOVE:[ワールド/]&lt;権限&gt; |プレイヤーの権限を削除します。<br />**`パーミッション系のプラグインが必要`** |
|**discordroleadd** |@droleADD:&lt;ロールID&gt;<br />`,`で区切ると複数可能 |プレイヤーにロールを追加します。<br />**`ID`** には数値を指定してください。<br />**`DiscordSRVが必要`** |
|**discordroleremove** |@droleREMOVE:&lt;ロールID&gt;<br />`,`で区切ると複数可能 |プレイヤーのロールを削除します。<br />**`ID`** には数値を指定してください。<br />**`DiscordSRVが必要`** |
|**say** |@say &lt;メッセージ&gt; |プレイヤーに`Say`コマンドを実行させます。 |
|**server** |@server &lt;メッセージ&gt; |サーバー全体にメッセージを送信します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**toplayer** |@player &lt;メッセージ&gt; |プレイヤーにメッセージを送信します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**sound** |@sound:&lt;サウンドID&gt;<br />-&lt;音量&gt;-&lt;高さ&gt;[-遅延]<br />[/**{全員に送信}**] |スクリプトの座標からサウンドを再生します。 |
|**title** |@title:&lt;メイン&gt;[/サブ]<br />[/表示-待機-消滅] |プレイヤー画面にタイトルを表示します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**actionbar** |@actionbar:&lt;メッセージ&gt;[/秒数] |プレイヤーにアクションバーを表示します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**bypassop** |@bypass [/]&lt;コマンド&gt; |一時的にOPを与えてコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**bypassperm** |@bypassPERM:[/]&lt;コマンド&gt;<br />[/ワールド]&lt;/権限&gt; |一時的に権限を与えてコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**bypassgroup** |@bypassGROUP:[/]&lt;コマンド&gt;<br />[/ワールド]&lt;/グループ&gt; |一時的にグループを与えてコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**command** |@command [/]&lt;コマンド&gt; |プレイヤーからコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**console** |@console [/]&lt;コマンド&gt; |コンソールからコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**execute** |@execute:&lt;[スクリプトキー](https://github.com/yuttyann/ScriptBlockPlus/wiki/%5BJP%5D-Command-and-Permission)&gt;<br />/&lt;ワールド,x,y,z&gt; |指定座標のスクリプトを実行します。 |
|**amount** |@amount:&lt;回数&gt; |実行回数に制限を設けます。<br />条件を満たすと設定を **`削除`** します。 |

## Calculation 解説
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
|**プレースホルダ(PlaceholderAPI)** |[プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPIが必要`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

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
|**%player_ticks_lived%** | エンティティの年齢(Tick) |
|**%player_seconds_lived%** | エンティティの年齢(秒) |
|**%player_minutes_lived%** | エンティティの年齢(分) |
|**%player_total_exp%** | 死亡画面に表示されるスコア |
|**%player_walk_speed%** | 歩行速度 |
|**%vault_eco_balance%** | 所持金 **`経済系のプラグインが必要`** |
</details>