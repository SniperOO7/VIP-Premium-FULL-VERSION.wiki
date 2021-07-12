# CREATING OWN PETS

- I will now show you example how to add new pet to your pet menus.
- You have to find file "sourcemod/configs/vip_premium/modules/pets_modules.cfg"
- You have to always write in column "Pet id" id of the pet and it have to be greater than previous number
- Don't forget that these models are not inclued in CS:GO, so you have to put them to the [automatic download](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-files-to-automatic-download)
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu
- "model" - path of the model
- "position" - position of the pet 
- "angles" - angles of the pet 
- "run" - run animation of the pet
- "idle" - idle animation of the pet
- "idle2" - second idle animation of the pet
- "spawn" - spawn animation of the pet
- "death" - death animation of the pet
- "run_sound" - sound when pet running 
- "idle_sound" - sound of pet idle animation
- "idle2_sound" - sound of pet second idle animation
- "spawn_sound" - sound of pet spawn animation
- "death_sound" - sound of pet death animation
- "animationcooldown" - cooldown of animation in seconds
- "scale" - scale of the model
- "viptype" - type of vip, who can use it (0 = PLAYER, VIP = 1, VIP+ = 2)
- "coins" - price of the pet (0 = don't have a price)

***

# EXAMPLE
```
"9"
{
	"name" "Babyroshan elemental flying ice"
	"model" "models/courier/baby_rosh/babyroshan_elemental_flying_ice.mdl"
	"position" "50.0;0.0;70.0"
	"angles" "0.0;0.0;0.0"
	"run" "Run_flying"
	"idle" "Idle_flying"
	"idle2" "Idle_rare_flying" 
	"spawn" ""
	"death" "Death_flying"
	"run_sound" ""
	"idle_sound" "" 
	"idle2_sound" ""
	"spawn_sound" "" 
	"death_sound" ""
	"animationcooldown" "4"
	"scale" "0.0"
	"viptype" "1"
	"coins" "40"
}
```
# RESULT
![Result](https://i.imgur.com/emlwHdg.gif)