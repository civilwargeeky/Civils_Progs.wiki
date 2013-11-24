I'm a just going to paste the help from the program here

* Welcome!: Welcome to quarry help. Below are help entries for all parameters. Examples and tips are at the bottom.
* -Default: This will force no prompts. If you use this and nothing else, only defaults will be used.
* -dim: [length] [width] [height] This sets the dimensions for the quarry
* -invert: [t/f] If true, quarry will be inverted (go up instead of down)
* -rednet: [t/f] If true and you have a wireless modem on the turtle, will attempt to make a rednet connection for sending important information to a screen
* -restore / -resume: If your quarry stopped in the middle of its run, use this to resume at the point where the turtle was. Not guarenteed to work properly. For more accurate location finding, check out the -GPS parameter
* -doRefuel: [t/f] If true, the turtle will refuel itself with coal and planks it finds on its mining run
* -doCheckFuel: [t/f] If you for some reason don't want the program to check fuel usage, set to false. This is honestly a hold-over from when the refueling algorithm was awful...
* -chest: [side] This specifies what side the chest at the end will be on. You can say "top", "bottom", "front", "left", or "right"
* -enderChest: This one is special. If you use "-enderChest true" then it will use an enderChest in the default slot. However, you can also do "-enderChest [slot]" then it will take the ender chest from whatever slot you tell it to. Like 7... or 14... or whatever.
* -GPS: [t/f] If true and there is a GPS network, then the turtle will record its first two positions to precisly calculate its position if it has to restart. This will only take two GPS readings
* -sendChannel: [number] This is what channel your turtle will send rednet messages on
* -receiveChannel: [number] This is what channel your turtle will receive rednet messages on
* -startY: [current Y coord] Randomly encountering bedrock? This is the parameter for you! Just give it what y coordinate you are at right now. If it is not within bedrock range, it will never say it found bedrock
* -logging: [t/f] If true, will record information about its mining run in a folder at the end of the mining run
* -doBackup: [t/f] If false, will not back up important information and cannot restore, but will not make an annoying file (Actually I don't really know why anyone would use this...)
* -saveFile: [word] This is what the backup file will be called
* -logFolder: [word] The folder that quarry logs will be stored in
* -logExtension: [word] The extension given to each quarry log (e.g. ".txt" or ".notepad" or whatever)
* -invCheckFreq: [number] This is how often the turtle will check if it has the proper amount of slots open
* -keepOpen: [number] This is the number of the slots the turtle will make sure are open. It will check every invCheckFreq blocks
* -careAboutResources: [t/f] Who cares about the materials! If set to false, it will just keep mining when its inventory is full
* -startDown: [number] If you set this, the turtle will go down this many blocks from the start before starting its quarry
*   =
*   C _ |
*       |
*       |
*       |
*       |_ _ _ _ >
* -manualPos: [xPos] [zPos] [yPos] [facing] This is for advanced use. If the server reset when the turtle was in the middle of a 100x100x100 quarry, fear not, you can now manually set the position of the turtle. yPos is always positive. The turtle's starting position is 0, 1, 1, 0. Facing is measured 0 - 3. 0 is forward, and it progresses clockwise. Example- "-manualPos 65 30 30 2"
* -help: Thats what this is :D
* Examples: Everything below is examples and tips for use
* Important Note:
*   None of the above parameters are necessary. They all have default values, and the above are just if you want to change them.
* Examples [1]: 
*   Want to just start a quarry from the interface, without going through menus? It's easy! Just use some parameters. Assume you called the program "quarry." To start a 10x6x3 quarry, you just type in "quarry -dim 10 6 3 -default". 
*   You just told it to start a quarry with dimensions 10x6x3, and "-default" means it won't prompt you about invert or rednet. Wasn't that easy?
* Examples [2]:
*   Okay, so you've got the basics of this now, so if you want, you can type in really long strings of stuff to make the quarry do exactly what you want. Now, say you want a 40x20x9, but you want it to go down to diamond level, and you're on the surface (at y = 64). You also want it to send rednet messages to your computer so you can see how its doing. 
* Examples [2] [cont.]:
*   Oh yeah! You also want it to use an ender chest in slot 12 and restart if the server crashes. Yeah, you can do that. You would type
*   "quarry -dim 40x20x9 -invert false -startDown 45 -rednet true -enderChest 12 -restore"
*   BAM. Now you can just let that turtle do it's thing
* Tips:
*   The order of the parameters doesn't matter. "quarry -invert false -rednet true" is the same as "quarry -rednet true -invert false"
*   
*   Capitalization doesn't matter. "quarry -iNVErt FALSe" does the same thing as "quarry -invert false"
* Tips [cont.]:
*   For [t/f] parameters, you can also use "yes" and "no" so "quarry -invert yes"
*   
*   For [t/f] parameters, it only cares about the first letter. So you can use "quarry -invert t" or "quarry -invert y"
* Tips [cont.]:
*   If you are playing with fuel turned off, the program will automatically change settings for you so you don't have to :D
*   
*   If you want, you can load this program onto a computer, and use "quarry -help" so you can have help with the parameters whenever you want.
* Internal Config:
*   At the top of this program is an internal configuration file. If there is some setup that you use all the time, you can just change the config value at the top and run "quarry -default" for a quick setup.
*   
*   You can also use this if there are settings that you don't like the default value of.