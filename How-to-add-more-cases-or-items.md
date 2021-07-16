# CREATING NEW CASES OR MORE ITEMS

- I will now show you example how to add more cases or items to cases.
- You have to find file "sourcemod/configs/vip_premium/modules/csgocrates_modules.cfg"
- Fist column called (`"Crate_List"`) include crate list, mean all crates that will be in menu
- Second column called (`"Crate_Items"`) include crate items list, mean all items that will be used in crates
- In example you can see I added new case named `"Chroma2 crate"`
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-nade-models#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- `"Crate_List"`
- "name" - name that will be used in menu and also in `"Crate_Items"`
- "model" - model of crate (use only csgo official models)
- "viptype" - which player can use it (VIP = 1, VIP+ = 2, PLAYER = 0)
- "coins" - price of the crate (using VIP Store module)
- `"Crate_Items"`
- **warning:** don't forget that you have to use there name of the case, that you using in `"Crate_List"`
- "item" - item that will be used in case (`coins` → store currency, `item` → weapon, nades, etc..)
- "name_of_item" - name of the item or amout of coins that will player recive

![img](https://i.imgur.com/vnzAXkf.gif)

***

# EXAMPLE
```
"Crate_List" //Crate list (don't change this!)
{
	"3"
	{
		"name"			"Chroma2 crate"
		"model"			"models/props/crates/csgo_drop_crate_chroma2.mdl"
		"viptype"		"1"
		"coins"			"30"
	}
}
"Crate_Items" //Items of crates (don't change this!)
{
	"Chroma2 crate" //Same name as in "Crate_List"
	{
		"1" //ID of item crate
		{
			"item"			"item" //coins (store currency), item (weapon, nades, etc..)
			"name_of_item"		"weapon_p90" //this can be number of name of the item
		}
		"2"
		{
			"item"			"coins"
			"name_of_item"		"20"
		}
		"3"
		{
			"item"			"coins"
			"name_of_item"		"5"
		}
		"4"
		{
			"item"			"coins"
			"name_of_item"		"35"
		}
		"5"
		{
			"item"			"coins"
			"name_of_item"		"250"
		}
		"6"
		{
			"item"			"item"
			"name_of_item"		"weapon_m4a1"
		}
		"7"
		{
			"item"			"item"
			"name_of_item"          "weapon_healthshot"
		}
	}
}
```
# RESULT
![Result](https://i.imgur.com/3aUvFTH.gif)