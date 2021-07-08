# CREATING OWN PETS

- I will now show you example how to add new pet to your pet menus.
- You have to always write in collumm "Pet id" id of the pet and it have to be greater than previous number
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-pets#EXAMPLE)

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
	"name" "Baby Winter Wywern"
	"model" "models/courier/baby_winter_wyvern/baby_winter_wyvern_csgo.mdl"
	"position" "50.0;0.0;0.0"
	"angles" "0.0;0.0;0.0"
	"run" "run"
	"idle" "idle"
	"idle2" "idle_headshake" 
	"spawn" "spawn"
	"death" "death"
	"run_sound" ""
	"idle_sound" "" 
	"idle2_sound" "pets/baby_winter_wyvern/idle_headshake.mp3"
	"spawn_sound" "pets/baby_winter_wyvern/spawn.mp3"
	"death_sound" "pets/baby_winter_wyvern/death.mp3"
	"animationcooldown" "4"
	"scale" "0.0"
	"viptype" "1"
	"coins" "40"
}
```