# CREATING MORE MODELS

- I will now show you example how to add player model to your models menu.
- You have to find file "sourcemod/configs/vip_premium/modules/moremodels_modules.cfg"
- You have to always write in column "Model ID" id of the model and it have to be greater than previous number
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- Don't forget that these models are not inclued in CS:GO, so you have to put them to the [automatic download](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-files-to-automatic-download)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-player-models#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-player-models#EXAMPLE)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu
- "modelpath" - path of the model
- "side" - which side will have this model (TT - terrorist, CT - counter-terrorist, BOTH - both sides)
- "viptype" - which player can use this (0 = PLAYER, VIP = 1, VIP+ = 2)

***

# EXAMPLE
```
"11" //Model ID
{
	"name" 		"SWAT variant G"
	"modelpath"     "models/player/custom_player/legacy/ctm_swat_variantg.mdl"
	"side" 		"BOTH"
	"viptype" 	"1"
}
```