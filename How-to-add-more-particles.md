# CREATING MORE PARTICLES

- I will now show you example how to add particle to your models menu.
- Name of the particle have to be from the "invexparticles2.pcf" file, custom name will not work
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-player-models#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-player-models#EXAMPLE)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "name" - it's a name that will be displayed in the menu
- "viptype" - which player can use this (0 = PLAYER, VIP = 1, VIP+ = 2)
- "coins" - how much this particle will cost (0 = for free)

***

# EXAMPLE
```
"mix_rainbow5" //NAME OF PARTICLE
{
	"name" "Mix Rainbow"
	"viptype" "1"
	"coins" "0"
}
```