# CREATING MORE PARTICLES

- I will now show you example how to add particle to your models menu.
- You have to find file "sourcemod/configs/vip_premium/modules/particles_modules.cfg"
- Name of the particle have to be from the "invexparticles2.pcf" file, custom name will not work 
- If you don't know how to edit configs, check this: [How to edit configs](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-change-others-configs-files)
- You can find all names of particles here ([Click here](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/Particles-list))
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu
- "position" - positions of the particle
- "angles" - angles of the particle
- "viptype" - which player can use this (0 = PLAYER, VIP = 1, VIP+ = 2)
- "coins" - how much this particle will cost (0 = for free)

***

# EXAMPLE
```
"fire_trail_red" //NAME OF PARTICLE
{
	"name" "Fire Trail Red"
	"position" "0.0;0.0;0.0"
	"angles" "0.0;0.0;0.0"
	"viptype" "1"
	"coins" "0"
}
```
# RESULT
![Result](https://i.imgur.com/4NmBjCt.gif)