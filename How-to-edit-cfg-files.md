# EDITING CFG FILES

- If you want something disable/enable you have to look in cfg files
- Every thing in cfg have own instructions, so I will not write here everything
- Cfg files will be automaticly created after you will put the plugin to the server and restart server or change the map
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/Change-others-configs-files#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/Change-others-configs-files#EXAMPLES)

# INSTRUCTIONS
**Cfg files:**
 - VIP-Premium_MainConfig.cfg
 - VIP-Premium_Module_Ball.cfg
 - VIP-Premium_Module_CosmeticEffects.cfg
 - VIP-Premium_Module_Effects.cfg
 - VIP-Premium_Module_Gadgets.cfg
 - VIP-Premium_Module_MoreModels.cfg
 - VIP-Premium_Module_Nadesmodels.cfg
 - VIP-Premium_Module_Particles.cfg
 - VIP-Premium_Module_Pets.cfg
 - VIP-Premium_Module_Playtime_VIP.cfg
 - VIP-Premium_Module_ReloadBar.cfg
 - VIP-Premium_Module_Restriction.cfg
 - VIP-Premium_Module_SpecialItems.cfg
 - VIP-Premium_Module_Store.cfg

***

# EXAMPLES
```
"255,255,255" //Color of glows (don't use spacer!)
{
	"name"			"Color of Glow [WHITE]"
}

"0" //ID of sound
{
	"name" 			"Hastala Vista Baby" //NAME OF EFFECT
	"soundpath" 	"music/VIP/sound1.mp3" //PATH OF SOUND (DON'T USE 'SOUND/' BEFORE PATH)
	"viptype" 		"1" //TYPE OF VIP (0 = PLAYER, VIP = 1, VIP+ = 2)
}

"1" //ID
{
	"name" 		"Baloons" //NAME OF EFFECT
	"viptype" 	"1" //TYPE OF VIP (0 = PLAYER, VIP = 1, VIP+ = 2)
}
```