### How to reset player playtimes
**PlayTimes does not have an Official way to reset the time.**   
This feature is being worked on. Until then you can do it manually!

***
> Step 1:  

Turn your server off   
&nbsp;   
> Step 2:  

-> Open the **World folder**  
-> Open the **Stats folder**  
-> Then select the UUID of the player you want to change.   
&nbsp;   
> Step 3:   

To change the time you must change the playtime value.   
_If your server is running 1.11 or older use the `playOneMinute` value._  
_If the server is running 1.12 - 1.16, use the `play_one_minute` value._   
_If your server is running 1.17 or newer, use the `play_time` value._   

Set this value to `0` to completely reset the time.    
This must be done when the server is fully stopped or the changes won't apply.   
&nbsp;   
> Finally...

Before saving, make sure the file is still valid by copy-pasting it into this website https://jsonlint.com/.  
**We are not responsible if you break anything by editing these files.**  
&nbsp;   

***

**Note**: _In extreme situations_, such as server openings, you may want to consider deleting the whole JSON file inside the stats folder. Just remember this will affect many saved values. To see all statistics values in the file check out this site https://minecraft.fandom.com/wiki/Statistics  

`Soon there will be a feature inside PlayTimes to allow resets with a command. Please be patient and thank you for using PlayTimes!  ` 