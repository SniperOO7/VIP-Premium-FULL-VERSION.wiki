# CREATING AUTOMATIC VIP

- I will now show you example how to make automatic VIP
- You will need: payment system that will allow you execute command on your server AND steamid of user
- In my example you can see that customer have to pay 99 Czech Crounds to get VIP on 30 days (it will be automaticly executed)
- Command that will be executed is: "sm_setvip"
- Or we can use PHP code to be executed after someone buy VIP, but don't forget you need payment gateway that allow you to get feedback with customer STEAMID 
- [Instructions](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#INSTRUCTIONS)
- [Example](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#EXAMPLE)
- [Result](https://github.com/SniperOO7/VIP-Premium-FULL-VERSION/wiki/How-to-add-more-particles#RESULT)

# INSTRUCTIONS
**You have to stick to the formation of the file:**
- "SteamId" - steamid of the player (in our example we will get it from payment system)
- "days" - amount of days that will player get VIP (this will be predefined and depending on how much customer payed)
- "VIP-TYPE" - type of VIP [ID from VIP_classes.cfg] (this will be predefined and depending on how much customer payed)

***

# EXAMPLE
```
sm_setvip "STEAM_0:1:60748965" "30" "1"
```
# RESULT
![Result](https://i.imgur.com/OWKA856.gif)