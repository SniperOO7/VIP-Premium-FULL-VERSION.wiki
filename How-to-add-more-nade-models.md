# CREATING OWN NADE MODELS

- I will now show you example how to add new nade model to your nades menus.
- Fist column ("He_List") in example mean type of grenade (in our example is the he grenade)
- Second column ("Elephant") is name of the grenade, that will be shown in the menu (don't use the same names)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#EXAMPLE)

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
	"Elephant" //NAME THAT WILL BE DISPLAYED IN MENU
	{
		"model" "models/props_fairgrounds/elephant.mdl"
		"size" "0.5"
		"viptype" "1"
	}
}
```