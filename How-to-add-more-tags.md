# CREATING OWN TAGS

- I will now show you example how to add new tag to your tag menus.
- You can find it in the file "sourcemod/configs/vip_premium/menus.cfg"
- You have to find column with name "Tag_Menus"
- Now you can create your own tag, second column is "ID" (use greated number then previous)
- You can find all colors here ([Click here](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/Colors-list))
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-tags#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-tags#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-tags#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - name that will be displayed in menu
- "animated_tag" - tag that will be shown in the chat and the scoreboard
- "use_animated_tag" - 1 = use animated tag, 0 = don't use animated tag
- "time_animated_tag" - animation speed in sec
- "chat_color" - color in the chat
- "nametag_color" - color of the tag

***

# EXAMPLE
```
"6" //ID
{
	"name"		        "[WIKI] tag"
	"animated_tag"		"[WIKI]"
	"use_animated_tag"	"1"
	"time_animated_tag"	"1"
	"chat_color"		"{darkred}"
	"nametag_color"		"{green}"
}
```
# RESULT
![Result](https://i.imgur.com/xuV3Obk.gif)