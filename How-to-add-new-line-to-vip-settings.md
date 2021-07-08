# CREATING NEW LINE IN VIP SETTINGS

- I will now show you example how to add new line to your menu.
- You can find it in the file "sourcemod/configs/vip_premium/menus.cfg"
- You have to find column with name "AddMenu"
- Now you can create your own line, second column is command (in our example it will execute command "sm_particle")
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-new-line-to-vip-settings#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-new-line-to-vip-settings#EXAMPLE)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu

***

# EXAMPLE
```
"sm_particle" //command, that will be excecuted when someone select it in menu
{
	"name"		"Particle Effects [Menu]"
}
```