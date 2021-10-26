# PAPI Placeholders
`PlayTimes AUTOMATICALLY REGISTERS its placeholders into PAPI, you do not need to download anything!`  

***

Below I listed the current supported PAPI Placeholders:   
&nbsp;   
`%PlayTimes_playtime%` - returns player's playtime  
`%PlayTimes_uptime%`    - returns server uptime  
`%PlayTimes_joindate%`  - returns players joindate   
`%PlayTimes_topname1%` - returns the #1 player with the most playtime (returns their name)   
`%PlayTimes_toptime1%` - returns the #1 time (player #1's time)  

You can go from 1 - 10 with this!  
Example) If you want the 3rd top playtime name and time do:  
`%PlayTimes_topname3%` and `%PlayTimes_toptime3%`    

Complete list:  
`%PlayTimes_topname1%`  
`%PlayTimes_topname2%`  
`%PlayTimes_topname3%`   
`%PlayTimes_topname4%`   
`%PlayTimes_topname5%`   
`%PlayTimes_topname6%`   
`%PlayTimes_topname7%`   
`%PlayTimes_topname8%`   
`%PlayTimes_topname9%`   
`%PlayTimes_topname10%`   

`%PlayTimes_toptime1%`   
`%PlayTimes_toptime2%`   
`%PlayTimes_toptime3%`   
`%PlayTimes_toptime4%`   
`%PlayTimes_toptime5%`   
`%PlayTimes_toptime6%`   
`%PlayTimes_toptime7%`   
`%PlayTimes_toptime8%`   
`%PlayTimes_toptime9%`   
`%PlayTimes_toptime10%`   

***

> How do I enable PlayTimes Placeholders in other plugins?  

Luckily, PlayTimes does everything for you! Follows the steps below.

Step 1: Make sure you have [PAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) downloaded on your server  
Step 2: Download [PlayTimes](https://www.spigotmc.org/resources/playtimes-check-players-playtime-server-uptime.58858/)
Step 3: Restart the server and check if PAPI downloaded the placeholders! Use `/papi list`.  
Step 4: If you are experiencing issues, make sure you have the latest version of PAPI and PlayTimes installed. Try restarting your server once more.  
  
&nbsp;  

> How do I use *other* plugin placeholders in PlayTimes

If you are wanting to use other Placeholders from PAPI inside PlayTimes its fairly simple!

Step 1: Make sure you have [PAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) downloaded on your server    
Step 2. Download the placeholders, `/papi ecloud download (name)`  
Step 3. Reload papi, `/papi reload`  
Step 4. Make sure to have `use-papi-placeholders: true` in the PlayTimes config.yml!  
Step 5. Reload PlayTimes  
Step 6. Use the placeholders in PlayTime!  

 
&nbsp;  

> Using HolographicDisplays with PlayTimes  

To use PlaceholderAPI placeholders in HolographicDisplays holograms, you need to install [HolographicExtension](https://www.spigotmc.org/resources/holographicextension.18461/) or [Holographic Placeholders [HoloExtension]](https://www.spigotmc.org/resources/holographic-placeholders-holoextension.64535/).  

***

&nbsp;  
&nbsp;   

# Built-in Placeholders  

`%player%` - Get player's name.  

`%time%` - Get player's playtime.  

`%timesjoined%` - Get # of times player joined.  

`%joindate%` - Gets the date which the player has joined.  

`%place%` - Gets place in top leaderboard (only for /toppt)  

`%player%` - Gets player name (only for /toppt)  

`%timeleft%` - Gets time left in cooldown for /toppt  



***


`Want more Placeholders?`  
Request to have placeholders added/changed [here!](https://github.com/CodedRed-Spigot/PlayTimes/issues)