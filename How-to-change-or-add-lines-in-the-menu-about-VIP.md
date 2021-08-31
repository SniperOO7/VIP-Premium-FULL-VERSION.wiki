# CREATING NEW LINES IN MENU

- I will now show you example how to add new thing to the menu
- You have to find file "sourcemod/configs/vip_premium/menus.cfg"
- You have to always write in column "ID" id of the thing in menu and it have to be greater than previous number
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu

***

# EXAMPLE
```
"VIP_benefits" //VIP benefits menu (don't change this!)
{
	"VIP" //there use same name as in "VIP_Classes" (mean line "name")
	{
		"9" //number of benefit
		{
			"EN"		"Hi, this is test" //default (don't delete it)
			"CZ"		"Ahoj, tohle je test"
			"SK"		"Ahoj, tohle je test"
		}
	}
}
```
# RESULT
![Result](https://i.imgur.com/FDQOHvw.gif)