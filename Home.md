## Welcome to the ToolKit wiki!
### Core:
**Extends structure block/template limit from `32` to `512`**  
**Extends structure blocks bounding box from 64\*64 to 128\*128**
### Commands:
#### /tk devenv \<boolan>   
> true
> ```
> Sets GameRules "doDaylightCycle", "doMobSpawning" and "doWeatherCycle" to false  
> Sets time to 6000 and weather to clear
> ``` 
>
> false
> ```
> Sets GameRules "doDaylightCycle", "doMobSpawning" and "doWeatherCycle" back to true
> ```
#### /tk hand \<string> 
> No argument given
> ```
> Prints registry name + nbt of held items/blocks in chat and copies it to clipboard 
> ``` 
>
> nocopy
> ```
> Prints registry name + nbt of held item
> ```  
#### /tk hotbar 
> ```
> Copies registry name + nbt of all items/blocks in hotbar to clipboard 
> ``` 
#### /tk inventory
> ```
> Copies registry name + nbt of all items/blocks in inventory to clipboard 
> ``` 
#### /tk lookingat \<int>   
> 0
> ```
> Prints registry name + nbt of the blocks + position the player is looking in chat
> ``` 
>
> 1
> ```
> Prints registry name + nbt of the liquid + position the player is looking in chat
> ```
#### /tk oredist \<dimension> \<int>
> ```
> Counts ores in given radius ( 16x16 * int ) around the player in given dimensenion and prints in the chat how many of each  
> ore there was in the radius, and its percentes of all ores in the that radius 
> ``` 
#### /tk removenoneores \<int>
> ```
> Removes all vanilla blocks that isnt ores in given radius ( 16x16 * int ) around the player
> ``` 
#### /tk structure_clean \<string>
> ```
> Removes all air block in given structure file
> ``` 

