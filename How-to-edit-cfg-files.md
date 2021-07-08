# EDITING CFG FILES

- If you want something disable/enable you have to look in cfg files
- Every thing in cfg have own instructions, so I will not write here everything
- Cfg files will be automaticly created after you will put the plugin to the server and restart server or change the map
- Some "cvars" are just 1 (on) or 0 (disabled) and some can have greated number (like how many times can player use it)
- Don't use example, it's just there for example of cvar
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
// How many times can VIP player spawn ball
// -
// Default: "3"
sm_ball_times "3"

// 2 = only VIP+ player will get it, 1 = VIP+ or VIP player will get it
// -
// Default: "1"
sm_ball_typeofvip "1"

// Infinity ammo for guns, 0 = disabled
// -
// Default: "1"
sm_infinity_ammo_status "1"
```