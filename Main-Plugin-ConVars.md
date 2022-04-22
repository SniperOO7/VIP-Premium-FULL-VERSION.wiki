# EDITING THE MAIN PLUGIN CONVARS
- **Tutorial how to edit these files: [CLICK HERE](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-edit-cfg-files)**
### Main important settings
ConVar | Description
---|---
`sm_server_code` | Your special server code
`sm_owner_of_steamid` | Steamid of the server owner (mean: steamid who bought the plugin)
`sm_consolefix` | Console fix, when your console not responding <br />`1` = enabled<br />`0` = disabled
`sm_discordlog` | Discord log <br />`1` = enabled<br />`0` = disabled
`sm_discordname` | Name of discord log
`sm_vip_system_trial` | Trial test VIP for players (using playtime vip module) <br />`1` = enabled<br />`0` = disabled
`sm_vip_system_expiration` | Expiration of vip <br />`1` = automaticly remove vip from database<br />`0` = remove vip after player join in server again
`sm_vip_menu` | Who can open VIP menu <br />`1` = everyone<br />`0` = only vip
`sm_onedatabase` | `1` = If you want to use more servers with vip plugin for one database<br />`0` = disabled

### Custom Commands Cvars
ConVar | Description
---|---
`sm_custom_command_beam` | Custom commands of the beam menu
`sm_custom_command_glow` | Custom commands of the glow menu
`sm_custom_command_gunmenu` | Custom commands of the gun menu
`sm_custom_command_marker` | Custom commands of the hitmarker menu
`sm_custom_command_removevip` | Custom commands of the removevip command
`sm_custom_command_setvip` | Custom commands of the setvip command
`sm_custom_command_tag` | Custom commands of the tag menu
`sm_custom_command_trail` | Custom commands of the trail menu
`sm_custom_command_vip` | Custom commands of the vip main menu
`sm_custom_command_vipsettings` | Custom commands of the vipsettings menu
`sm_custom_command_vipsystem` | Custom commands of the admin vip menu
`sm_custom_command_vipactivator` | Custom commands of the vip activator for players
`sm_custom_command_onlinevips` | Custom commands of the vip list (online vips on server)
`sm_custom_command_playersettings` | Custom commands for settings

### VIP Activator
ConVar | Description
---|---
`sm_vip_codeactivator` | VIP code activator for your players<br />`1` = enabled<br />`0` = disabled

### Infinity ammo
ConVar | Description
---|---
`sm_infinity_ammo_viptype` | Who can use infinity ammo ?
`sm_infinity_ammo_guns` | Infinity ammo for specific type of gun (don't use spacer) [max. 6 guns]
`sm_infinity_ammo_status` | Infinity ammo for guns <br />`1` = enabled<br />`0` = disabled

### Parachute
ConVar | Description
---|---
`sm_vip_parachute_viptype` | Who can use parachute ?
`sm_parachute` | Parachute for VIP players <br />`1` = enabled<br />`0` = disabled
`sm_parachute_fallspeed` | Max fall speed, maximum is `1000.0`

### Reserved slots
ConVar | Description
---|---
`sm_reserved_vip` | Reservated slots for VIP players<br />`0` = disabled
`sm_reserved_amout_server_slots` | Amout of server slots<br />`0` = automaticly find amout of slots on server (sv_visiblemaxplayers)
`sm_reserved_slots` | Amout of reserved slots (only vip players can connect on this slots)
`sm_reserved_kickway` | When is server full ?<br />`1` = kick player with highest ping<br />`0` = kick last joined player if it's possible

### Roll the dice
ConVar | Description
---|---
`sm_vip_rollthedice_viptype` | Who can use roll the dice ?
`sm_rollhp` | How much HP will player get from dice
`sm_rollmoney` | How much money will player get from dice
`sm_rollspeed` | How much speed will player get from dice
`sm_rollthedice` | Do you want use roll the dice ?<br />`1` = enabled<br />`0` = disabled
`sm_rolltimes` | How many times can VIP roll the dice per round

### Adverts
ConVar | Description
---|---
`sm_vip_adverts` | Every X sec will write message in chat<br />`X sec` = enabled<br />`0` = disabled
`sm_vip_adverts_type` | Selecting adverts<br />`1` = random adverts<br />`0` = from lower number to greatest
`sm_vip_adverts_who` | Who will get adverts<br />`1` = only players without VIP<br />`0` = everybody will get adverts
`sm_vip_adverts_endroundtext` | Text in end round advert

### Backstab protection
ConVar | Description
---|---
`sm_vip_back_stab_viptype` | Who can use back stab ?
`sm_vip_back_stab` | Protection from backstab with knife<br />`1` = enabled<br />`0` = disabled

### Beam
ConVar | Description
---|---
`sm_vip_beam_viptype` | Who can use beams ?
`sm_vip_beam` | Do you want use beam ?<br />`1` = enabled<br />`0` = disabled
`sm_vip_beam_end_range` | Ending range of the beam
`sm_vip_beam_life_of_beam` | Life of the beam
`sm_vip_beam_see` | Who can see the beam ? <br />`1` = all players<br />`0` = only the owner of the beam
`sm_vip_beam_start_range` | Starting range of the beam
`sm_vip_beam_width` | Width of the beam

### Bodycolor
ConVar | Description
---|---
`sm_vip_bodycolor_viptype` | Who can use bodycolors ?
`sm_vip_bodycolor` | Do you want use bodycolor ?<br />`1` = enabled<br />`0` = disabled

### Bonuses for the VIP players
ConVar | Description
---|---
`sm_vip_bonus_viptype` | Who can use bonuses ?
`sm_vip_bonus_armor` | Every round VIP player will get bonus armor<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_defusekit` | Every round VIP player will get defusekit<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_doublejump` | Double jump for VIP<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_doublejump_boost` | How much will boost double jump<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_gravity` | Gravity for vip<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_healthshot` | Every round VIP player will get healthshot<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_nades` | Every round VIP player will get nades<br />`1` = enabled<br />`0` = disabled
`sm_vip_bonus_speed` | Speed for vip<br />`1` = enabled<br />`0` = disabled

### Options for the VIP players
ConVar | Description
---|---
`sm_vip_choose_viptype` | Who can use choose benefits ?
`sm_vip_choose_bhop` | Bhop for VIP<br />`1` = enabled<br />`0` = disabled
`sm_vip_choose_bhop_fix` | Fixing bhop<br />`1` = enabled<br />`0` = disabled
`sm_vip_choose_deaglechoose` | VIP can on/off bonus deagle<br />`1` = enabled<br />`0` = disabled
`sm_vip_choose_grenadeschoose` | VIP can on/off bonus grenades<br />`1` = enabled<br />`0` = disabled
`sm_vip_choose_grenadespack` | Grenade pack<br />`1` = only ON/OFF premaded nade pack<br />`0` = let player choose grenade pack
`sm_vip_choose_knifewallhack` | How long will VIP have wallhack after VIP kill someone with knife<br />`1` = enabled<br />`0` = disabled
`sm_vip_choose_pistolup` | When VIP kill someone, VIP will get new better pistol with 1 bullet<br />`1` = enabled<br />`0` = disabled

### Bonus credits (zephyrus/myjailshop)
ConVar | Description
---|---
`sm_vip_creditsbonus` | How many credits player get, when player get VIP
`sm_vip_creditsshop` | Credits bonus for which shop ?<br />`2` = zephyrus<br />`1` = myjailshop<br />`0` = disabled

### NoFall Damage
ConVar | Description
---|---
`sm_vip_falldamage_viptype` | Who can use no fall damage ?
`sm_vip_falldamage` | No Fall damage for vip<br />`1` = enabled<br />`0` = disabled

### Fast reload
ConVar | Description
---|---
`sm_vip_fastreload_viptype` | Who can use fast reload ?
`sm_vip_fastreload` | Option for fast reload<br />`2` = all guns<br />`1` = only defined guns<br />`0` = disabled
`sm_vip_fastreload_type` | Fast reload for defined gun

### Glow
ConVar | Description
---|---
`sm_vip_glow_viptype` | Who can use glow ?
`sm_vip_glow` | VIP can choose color of glow<br />`1` = enabled<br />`0` = disabled
`sm_vip_glow_see` | Who can see VIP glow ?<br />`1` = only team<br />`0` = everyone

### Gun Menu
ConVar | Description
---|---
`sm_vip_guns_viptype` | Who can use gun menu ?
`sm_vip_guns_halftime` | If you want reset gun menu and respawn on halftime<br />`1` = enabled<br />`0` = disabled
`sm_vip_guns_menu` | Gun menu for VIP<br />`1` = enabled<br />`0` = disabled
`sm_vip_guns_autoget` | Automaticky will give chosen weapon to the player every round<br />`1` = enabled<br />`0` = disabled
`sm_vip_guns_rounds` | How long gun menu will not work (number have to be one number higher like: 3 + 1 = 3 rounds)
`sm_vip_guns_timer` | How long gun menu will work from round start<br />`higer than 1` = time in sec<br />`1` = only buyzone<br />`0` = disabled
`sm_vip_guns_used_gunmenu` | How many times, can VIP use gun menu<br />`higer than 0` = `X` times<br />`0` = infinity times

### Health bonuses
ConVar | Description
---|---
`sm_vip_healthbonus_viptype` | Who can use health bonuses ?
`sm_vip_health_bonus` | Bonus HP for kill<br />`higer than 0` = `X` HP<br />`0` = disabled
`sm_vip_health_maximum_hp` | Maximum HP, what VIP can have<br />`higer than 0` = `X` HP<br />`0` = infinity
`sm_vip_health_spawn` | Starting HP on round start<br />`higer than 0` = `X` HP<br />`0` = disabled
`sm_vip_healthhs_bonus` | Bonus HP for headshot kill<br />`higer than 0` = `X` HP<br />`0` = disabled

### Hit Effect
ConVar | Description
---|---
`sm_vip_hit_popeffect_viptype` | Who can use hit effects ?
`sm_vip_hit_popeffect` | Hit marker effect<br />`1` = enabled<br />`0` = disabled

### VIP Icon
ConVar | Description
---|---
`sm_vip_icon` | If you want VIP icon above head ?<br />`1` = enabled<br />`0` = disabled
`sm_vip_icon_see` | Who can see the icon ?<br />`1` = only team<br />`0` = everyone

### Join/Disconnect message
ConVar | Description
---|---
`sm_vip_join_and_disconnect_message` | Join and disconnect message for VIP players<br />`1` = enabled<br />`0` = disabled
`sm_vip_join_and_disconnect_type_of_message` | Which type you want use ?<br />`2` = chat and hud message<br />`1` = only chat message<br />`0` = only hud message

### Menu sound effects
ConVar | Description
---|---
`sm_vip_menusounds` | If you want menu/commands sounds effect ?<br />`1` = enabled<br />`0` = disabled

### VIP models (if you using More models module, turn this off!)
ConVar | Description
---|---
`sm_vip_model_viptype` | Who can use models ?
`sm_vip_model` | VIP model<br />`1` = enabled<br />`0` = disabled
`sm_vip_model_ct` | VIP model for vip players (CT side)
`sm_vip_model_t` | VIP model for vip players (T side)

### Money for VIP
ConVar | Description
---|---
`sm_vip_money_viptype` | Who can use money bonuses ?
`sm_vip_money_hitmoney` | Bonus money for VIP for hit player<br />`1` = enabled<br />`0` = disabled
`sm_vip_money_killmoney` | Money for VIP for killing players<br />`1` = enabled<br />`0` = disabled
`sm_vip_money_roundextra_money` | How much money will VIP get on every round start ?<br />`higer than 0` = `X` money<br />`0` = disabled

### More grenades
ConVar | Description
---|---
`sm_vip_nades_viptype` | Who can use nade bonuses ?
`sm_vip_nades_flash_amout` | Amout of flash grenades that can VIP carry/buy<br />`higer than 0` = `X` nades<br />`0` = disabled
`sm_vip_nades_grenades_amout` | Amout of other grenades that can player carry/buy<br />`higer than 0` = `X` nades<br />`0` = disabled
`sm_vip_nades_he_amout` | Amout of he grenades that can VIP carry/buy<br />`higer than 0` = `X` nades<br />`0` = disabled
`sm_vip_nades_smoke_amout` | Amout of smokes grenades that can VIP carry/buy<br />`higer than 0` = `X` nades<br />`0` = disabled

### He grenade power and radius
ConVar | Description
---|---
`sm_vip_nades_viptype` | Who can use nade powers ?
`sm_vip_nades_he_power` | Power of hegrenade<br />`higer than 0` = `X` power<br />`0` = disabled
`sm_vip_nades_he_radius` | Radius of hegrenade<br />`higer than 0` = `X` radius<br />`0` = disabled

### Nades protection
ConVar | Description
---|---
`sm_vip_nades_viptype` | Who can use nade protection ?
`sm_vip_nades_own_flash` | Protection from flashing him self with own flashbang<br />`1` = enabled<br />`0` = disabled
`sm_vip_nades_own_nade` | Protection from damage of his own nades<br />`1` = enabled<br />`0` = disabled

### Prices for items
ConVar | Description
---|---
`sm_vip_guns_viptype` | Who can buy this items ?
`sm_vip_price_healthshot` | Price for healthshot<br />`higer than 0` = `X` cost<br />`0` = disabled
`sm_vip_price_heavy_suit` | Price for heavy assault suit<br />`higer than 0` = `X` cost<br />`0` = disabled
`sm_vip_price_shield` | Price for shield<br />`higer than 0` = `X` cost<br />`0` = disabled

### Regeneration
ConVar | Description
---|---
`sm_vip_regeneration_viptype` | Who can use regeneration ?
`sm_vip_regeneration` | Regeneration for VIP players every X sec after VIP get damage<br />`1` = enabled<br />`0` = disabled
`sm_vip_regenhp` | How many HP will VIP get after X sec<br />`1` = enabled<br />`0` = disabled

### Shop
ConVar | Description
---|---
`sm_vip_shop_viptype` | Who can use shop ?
`sm_vip_shop` | Shop for VIP<br />`1` = enabled<br />`0` = disabled
`sm_vip_shop_deagle` | Price of Deagle<br />`0` = disabled
`sm_vip_shop_getcredit` | How much credits VIP get for kill
`sm_vip_shop_gravity` | Price of Gravity<br />`0` = disabled
`sm_vip_shop_hp` | Price of HP<br />`0` = disabled
`sm_vip_shop_maxusage` | Max usages in one round
`sm_vip_shop_nades` | Price of Nades<br />`0` = disabled
`sm_vip_shop_speed` | Price of Speed<br />`0` = disabled
`sm_vip_shop_speed_amount` | Amout of the speed from the shop<br />`0` = disabled
`sm_vip_shop_gravity_amount` | Amout of the gravity from the shop<br />`0` = disabled
`sm_vip_shop_hp_amount` | Amout of the hp from the shop<br />`0` = disabled

### Sound menu
ConVar | Description
---|---
`sm_vip_sound_viptype` | Who can use sounds ?
`sm_vip_sound` | Sounds for VIP<br />`higer than 0` = enabled and `X` sec cooldown for using<br />`0` = disabled
`sm_vip_sound_volume` | Volume of sounds

### Respawn (if you want disable the respawn feature, use `"sm_vip_spawnuses" "0"`)
ConVar | Description
---|---
`sm_vip_respawn_viptype` | Who can use respawn functions ?
`sm_vip_spawn_function` | Spawn function<br />`1` = every round can use the respawn<br />`0` = only X times in the map can use the respawn (depends on `sm_vip_spawnuses` & `sm_vip_spawnuses_plus`)
`sm_vip_spawnbodycolor` | Bodycolor respawn<br />`1` = enabled<br />`0` = disabled
`sm_vip_spawnprotection` | Spawn protection in sec<br />`higer than 0` = `X` sec<br />`0` = disabled
`sm_vip_spawnsound` | Respawn sound<br />`1` = enabled<br />`0` = disabled
`sm_vip_spawnuses` | How many times VIP can use respawn on map<br />`higer than 0` = enabled and `X` times can use it<br />`0` = disabled, can't use it
`sm_vip_spawnuses_plus` | How many times VIP+ can use respawn on map<br />`higer than 0` = enabled and `X` times can use it<br />`0` = disabled, can't use it
`sm_vip_spawnwork` | From what round should respawn work<br />`higer than 0` = `X` round<br />`0` = disabled

### Scoreboard tags and chat tags
ConVar | Description
---|---
`sm_vip_tag_viptype` | Who can use tags ?
`sm_vip_tag_chattag_color` | Chat color for the VIP players
`sm_vip_tag_chattags` | Chat tag for VIP players<br />`1` = enabled<br />`0` = disabled
`sm_vip_tag_scoreboardtags` | Tags using<br />`2` = VIP can choose tag<br />`1` = VIP will have only [VIP] before name<br />`0` = disabled

### Trails
ConVar | Description
---|---
`sm_vip_trail_viptype` | Who can use trails ?
`sm_vip_trail` | Chat color for the VIP players<br />`1` = enabled<br />`0` = disabled
`sm_vip_trail_see` | Chat tag for VIP players<br />`1` = everyone can see the trails<br />`0` = only the owner of the trail can see his own trail
