# CREATING OWN NADE MODELS

- I will now show you example how to add new nade model to your nades menus.
- You have to find file "sourcemod/configs/vip_premium/modules/nadesmodels_modules.cfg"
- Fist column ("He_List") in example mean type of grenade (in our example is the he grenade)
- Second column ("Bravo Crate") is name of the grenade, that will be shown in the menu (don't use the same names)
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "model" - path of the model
- "size" - size of the model
- "viptype" - which player can use it (VIP = 1, VIP+ = 2, PLAYER = 0)

***

# EXAMPLE
```
"He_List" //He grenades
{
	"Bravo Crate" //NAME THAT WILL BE DISPLAYED IN MENU
	{
		"model" "models/props/crates/csgo_drop_crate_bravo.mdl"
		"size" "1.0"
		"viptype" "1"
	}
}
```
# RESULT
![Result](https://i.imgur.com/claINx6.gif)