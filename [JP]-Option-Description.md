## オプション 一覧（ソート順）
| プレースホルダ | 説明 |
|:---:|:---:|
| **&lt;player&gt;** | プレイヤー名 |
| **&lt;world&gt;** | ワールド名 |
| **PlaceholderAPI** | [プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPIが必要`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

| 記号 | 説明 |
|:---:|:---:|
| **?** | `true` or `false`|
| **&lt; &gt;** | 必須な項目。|
| **[ ]** | 必須ではない項目。|

| ID | 構文 | 説明 |
|:---:|:---|:---|
|**scriptaction** |@scriptaction:アクション<br />`,`で区切ると複数可能 |指定した条件と一致する場合有効です。<br />`shift` シフト<br />`left` 左クリック<br />`right` 右クリック |
|**blocktype** |@blocktype:ブロックID<br />`,`で区切ると複数可能 |指定したブロックと一致する場合有効です。<br />ブロックIDは`Material`を参照してください。 |
|**group** |@group:[ワールド/]グループ |指定したグループと一致する場合有効です。<br />**`パーミッション系のプラグインが必要`** |
|**permission** |@perm:[ワールド/]権限 |指定した権限と一致する場合有効です。 |
|**calculation** |@calc:値1 演算子 値2<br />[失敗メッセージ] |計算の条件を満たした場合有効です。<br />`%value1%` 値1<br />`%value2%` 値2<br />`%operator%` 演算子<br />[`Calculation解説`](https://github.com/yuttyann/ScriptBlockPlus/wiki/オプションの記述方法と詳細#calculation-解説)を参照 |
|**oldcooldown** |@oldcooldown:秒数 |旧仕様のクールダウンを実行します。<br />指定した秒数間は再度実行不可です。<br />保存形式は **`座標`** のみです。 |
|**cooldown** |@cooldown:秒数 |新仕様のクールダウンを実行します。<br />指定した秒数間は再度実行不可です。<br />保存形式は [`ScriptType`](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション#scripttype-一覧)、`UUID`、**`座標`** です。 |
|**delay** |@delay:Tick(20Tickで1秒)<br />[/実行保持?] |スクリプトを遅延させて実行します。<br />実行保持が有効の場合、<br />遅延が終了するまで再度実行は不可です。 |
|**itemhand** |@hand:アイテムID<br />[:ダメージ値] 個数 [名前] |指定した物を持っている場合有効です。<br />※アイテムは消費しません。<br />アイテムIDは`Material`を参照してください。 |
|**itemcost** |$item:アイテムID<br />[:ダメージ値] 個数 [名前] |指定した物を所持している場合有効です。<br />※アイテムを消費します。<br />アイテムIDは`Material`を参照してください。 |
|**moneycost** |$cost:値段 |所持金が値段を上回っている場合有効です。<br />※お金を消費します。<br />**`経済系のプラグインが必要`** |
|**group_add** |@groupADD:[ワールド/]<br />グループ |プレイヤーにグループを追加します。<br />**`パーミッション系のプラグインが必要`** |
|**group_remove** |@groupREMOVE:[ワールド/]<br />グループ |プレイヤーのグループを削除します。<br />**`パーミッション系のプラグインが必要`** |
|**perm_add** |@permADD:[ワールド/]<br />権限 |プレイヤーに権限を追加します。<br />**`パーミッション系のプラグインが必要`** |
|**perm_remove** |@permREMOVE:[ワールド/]<br />権限 |プレイヤーの権限を削除します。<br />**`パーミッション系のプラグインが必要`** |
|**say** |@say メッセージ |プレイヤーに`Say`コマンドを実行します。 |
|**server** |@server メッセージ |サーバー全体にメッセージを送信します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**toplayer** |@player メッセージ |プレイヤーにメッセージを送信します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**sound** |@sound:サウンドID<br />-音量-高さ[-遅延]<br />[/ワールド再生?] |プレイヤー座標からサウンドを再生します。 |
|**title** |@title:メイン/サブ<br />[/表示-待ち-消滅(時間)] |プレイヤー画面にタイトルを表示します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**actionbar** |@actionbar:メッセージ |プレイヤーにアクションバーを表示します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**bypass** |@bypass [/]コマンド |権限を無視してコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**command** |@command [/]コマンド |プレイヤーからコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**console** |@console [/]コマンド |コンソールからコマンドを実行します。<br />`&rc`ランダムカラー、`&`[カラーコード](https://wiki.ess3.net/mc/) |
|**execute** |@execute:[ScriptType](https://github.com/yuttyann/ScriptBlockPlus/wiki/コマンドとパーミッション#scripttype-一覧)<br />/ワールド,X,Y,Z |指定座標のスクリプトを実行します。 |
|**amount** |@amount:回数 |実行回数に制限を設けます。<br />条件を満たすと設定を **`削除`** します。 |

## Calculation 解説
| 関係演算子 | 例 | 説明 |
|:---:|:---:|:---|
|**==** |a == b |`a`と`b`が等しいときTrue |
|**!=** |a != b |`a`と`b`が等しくないときTrue |
|**>** |a > b |`a`が`b`より大きいときTrue |
|**>=** |a >= b |`a`が`b`より大きいか等しいときTrue |
|**<** |a < b |`a`が`b`より小さいときTrue |
|**<=** |a <= b |`a`が`b`より小さいか等しいときTrue |

| 値 | 説明 |
|:---|:---|
|**数値** |小数点も使用可能 |
|**プレースホルダ（デフォルト）** | <a href="#place-d">下記を参照</a> |
|**プレースホルダ（PlaceholderAPI）** |[プレースホルダ一覧](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)<br />**[`PlaceholderAPIが必要`](https://www.spigotmc.org/resources/placeholderapi.6245/)** |

<br />
<details open>
    <summary name="place-d">プレースホルダ（デフォルト）</summary>

| プレースホルダ | 説明 |
|:---|:---|
|**%player_others_in_range_<distance>%** | 周囲のプレイヤー数 |
|**%player_count_[scripttype/]&lt;world&gt;,&lt;x&gt;,&lt;y&gt;,&lt;z&gt;%** | 指定座標のスクリプトの実行回数 |
|**%player_ping_<player>%** | PING値 |
|**%server_online_<world>%** | ワールドのプレイヤー数 |
|**%objective_score_<objectname>%** | オブジェクトスコア |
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