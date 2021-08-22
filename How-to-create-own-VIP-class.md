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
- `"VIP_benefits"`
- first column (example "VIP") have to be same as in `VIP_Classes` ("name")
- other column are same as alwayes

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
	}
}
"VIP_benefits" //VIP benefits menu (don't change this!)
{
	"VIP" //there use same name as in "VIP_Classes" (mean line "name")
	{
		"1" //number of benefit
		{
			"name"		"[VIP] before name"
		}
		"2"
		{
			"name"		"VIP can change benefits settings"
		}
		"3"
		{
			"name"		"Special models for T and CT"
		}
		"4"
		{
			"name"		"Bonus HP, ARMOR and NADE"
		}
		"5"
		{
			"name"		"More HP for kill +5 HP"
		}
		"6"
		{
			"name"		"More health = 110 HP"
		}
		"7"
		{
			"name"		"Can turn on trail"
		}
		"8"
		{
			"name"		"And more on web: XXX"
		}
	}
}
```
# RESULT
**[Click here](https://i.imgur.com/UnzJyYb.gif)**