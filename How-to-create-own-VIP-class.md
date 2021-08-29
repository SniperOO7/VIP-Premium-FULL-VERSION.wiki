# CREATING MORE VIP CLASSES

- I will now show you example how to add more vip classes
- You have to find file "sourcemod/configs/vip_premium/classes.cfg"
- You always have to use everywhere `ID` of the VIP class (don't forget that) [check example]
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#RESULT)

# HOW TO USE VIP CLASSES IN CVARS/CONFIGS/COMMANDS

- Every VIP class have own `ID of class` (see in example) and this ID you have to use in cvars, configs and commands
- When you want use one benefit/feature for more VIP classes you have to do this like this: 
```
sm_gadgets_typeofvip "1,2,3" //VIP ID 1, VIP ID 2, VIP ID 3 (all these VIP class with these ID's can use it)
```
- If you want that only one VIP class have a certain benefit/feature, do it like this:
```
sm_gadgets_typeofvip "1" //VIP ID 1 (only VIP class with ID 1 can use it)
```
- If you want to use it in commands
```
sm_setvip "STEAM_0:1:60748965" "10" "1" //player will get VIP class with ID 1 on 10 days
```

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- `"VIP_Classes"`
- "name" - name in menu
- "flag" - flag that will player get (max is 20) [click here](https://wiki.alliedmods.net/Checking_Admin_Flags_(SourceMod_Scripting))
- `"VIP_buymenu"`
- first column will be your payment option
- second column (example "VIP") have to be same as in `VIP_Classes` ("name")
- other column are same as always
- `"VIP_benefits"`
- first column (example "VIP") have to be same as in `VIP_Classes` ("name")
- other column are same as always
- **Warning:**
- config using GeoIP 2 code (like US, PL, DE etc..)

***

# EXAMPLE
- **CREATING NEW VIP CLASS**
![Imgur](https://i.imgur.com/OipDq4P.gif)
- **EXAMPLE OF CREATING NEW VIP CLASS**
```
"VIP_Classes" //VIP classes (don't change this)
{
	"1" //ID of class (don't use 0)
	{
		"name"		"VIP" //name in menu
		"flag"		"0,15,16" //flag that will player get (max is 20) https://wiki.alliedmods.net/Checking_Admin_Flags_(SourceMod_Scripting)
                "benefits_menu" "1" //benefits menu for the class (1 = enabled, 0 = disabled)
                "buy_menu" 	"1" //buy menu for the class (1 = enabled, 0 = disabled)
	}
}
"VIP_buymenu" //VIP buy menu (don't change this!)
{
	"Paypal" //payment option (you can write here what you want)
	{
		"VIP" //there use same name as in "VIP_Classes" (mean line "name")
		{
			"1" //number of line in menu
			{
				"EN"		"VIP cost X €" //text in the menu in defined language
				"CZ"		"VIP stojí X €"
				"SK"		"VIP stojí X €"
			}
			"2"
			{
				"EN"		"More info can be find: www.website.com"
				"CZ"		"Více informací na: www.website.com"
				"SK"		"Více informací na: www.website.com"
			}
			"3"
			{
				"EN"		"Your steamid is: -steamid-" //-steamid- = will automaticly write player steamid
				"CZ"		"Tvoje steamid: -steamid-"
				"SK"		"Tvoje steamid: www.website.com"
			}
		}
		"VIP+"
		{
			"1"
			{
				"EN"		"VIP+ cost X €"
				"CZ"		"VIP+ stojí X €"
				"SK"		"VIP+ stojí X €"
			}
			"2"
			{
				"EN"		"More info can be find: www.website.com"
				"CZ"		"Více informací na: www.website.com"
				"SK"		"Více informací na: www.website.com"
			}
			"3"
			{
				"EN"		"Your steamid is: -steamid-"
				"CZ"		"Tvoje steamid: -steamid-"
				"SK"		"Tvoje steamid: www.website.com"
			}
		}
		"VIP extra"
		{
			"1"
			{
				"EN"		"VIP extra cost X €"
				"CZ"		"VIP extra stojí X €"
				"SK"		"VIP extra stojí X €"
			}
			"2"
			{
				"EN"		"More info can be find: www.website.com"
				"CZ"		"Více informací na: www.website.com"
				"SK"		"Více informací na: www.website.com"
			}
			"3"
			{
				"EN"		"Your steamid is: -steamid-"
				"CZ"		"Tvoje steamid: -steamid-"
				"SK"		"Tvoje steamid: www.website.com"
			}
		}  
	}
}
"VIP_benefits" //VIP benefits menu (don't change this!)
{
	"VIP" //there use same name as in "VIP_Classes" (mean line "name")
	{
		"1" //number of benefit
		{
			"EN"		"[VIP] before name" //default (don't delete it)
			"CZ"		"[VIP] před jménem"
			"SK"		"[VIP] před jménem"
		}
		"2"
		{
			"EN"		"VIP can change benefits settings"
			"CZ"		"VIP si může měnit výhody"
			"SK"		"VIP si může měnit výhody"
		}
		"3"
		{
			"EN"		"Special models for T and CT"
			"CZ"		"Special modely za T a CT"
			"SK"		"Special modely za T a CT"
		}
		"4"
		{
			"EN"		"Bonus HP, ARMOR and NADE"
			"CZ"		"Bonus HP, ARMOR a NADE"
			"SK"		"Bonus HP, ARMOR a NADE"
		}
		"5"
		{
			"EN"		"More HP for kill +5 HP"
			"CZ"		"Více HP za kill +5 HP"
			"SK"		"Více HP za kill +5 HP"
		}
		"6"
		{
			"EN"		"More health = 110 HP"
			"CZ"		"Má více životů = 110 HP"
			"SK"		"Má více životů = 110 HP"
		}
		"7"
		{
			"EN"		"Can turn on trail"
			"CZ"		"Může používat trail"
			"SK"		"Může používat trail"
		}
		"8"
		{
			"EN"		"And more on web: XXX"
			"CZ"		"Více na webu: XXX"
			"SK"		"Více na webu: XXX"
		}
	}
}
```
# RESULT
**[Click here](https://i.imgur.com/UnzJyYb.gif)**