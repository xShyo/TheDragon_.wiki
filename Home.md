![](https://i.ibb.co/YcM6VjX/ASd123.png)




### _**FEACTURES**_

* **✔** CUSTOM LIFE
* **✔** CUSTOM NAME
* **✔** BOSSBAR CUSTOM
* **✔** EXP DROP CUSTOM
* **✔** REWARDS FOR TOP 3 DAMAGE
* **✔** DAILY AND WEEKLY SCHEDULED TASKS
* **✔** PLACEHOLDER API FOR COUNTER
* **✔** CUSTOMIZABLE MESSAGES
* **✔** CUSTOMIZABLE REWARDS
* **✔** GLOW FOR THE GENERATED DRAGON
* **✔** SCHEDULED AND CONFIGURABLE ALERTS FROM SETTINGS
* **✔** SET GLOW COLOR
* **✔** INCREASES THE ARMOR TOUGHNESS OF THE DRAGON
* **✔** INCREASES THE DRAGON'S ARMOR
* **✔** INCREASES THE SPEED OF THE DRAGON
* **✔** INCREASES THE DAMAGE DEALT BY THE DRAGON TO THE PLAYER


### **COMMANDS**
Este es el permiso para que puedas usar todos los comandos como administrador.
(thedragon.*)​

**BASIC COMMANDS**

* /jdragon help - check the help command with the command list (thedragon.help)
* /jdragon spawn - force spawn of a dragon (thedragon.spawn)
* /jdragon reload - reload plugin configuration (thedragon.reload)
* /jdragon cancel - force dragon cancel if dragon is running. (thedragon.cancel)​



**SETUP COMMANDS​**

* /jdragon setup name - set the dragon name without opening the .yml files. (thedragon.setup.name)
* /jdragon setup crystals - set respawn crystals to generate the dragon. thedragon.setup.crystals
* /jdragon setup health - set max dragon lifetime. (thedragon.setup.health)
* /jdragon setup xp - set the exp drop using the command (thedragon.setup.xp)


* /jdragon setup glow - set dragon's glow to true or false (thedragon.setup.glow)
* /jdragon setup glowcolor (value) - Added new command to set glow color (thedragon.setup.glowcolor)​

Set the color of the dragon glow set "RANDOM" to choose a random color
"AQUA", "BLACK", "BLUE", "GRAY", "GREEN", "GOLD", "RED", "WHITE", "YELLOW", "DARK_AQUA", "DARK_BLUE", "DARK_GRAY", "DARK_GREEN", "DARK_PURPLE", "DARK_RED", "RANDOM"


























                                                                                                                                                                                                                                       
* > `glow-color: RANDOM`
  

### **PLACEHOLDERS**
The plugin has support with placeholder api so I can display a missing time counter for the next event I schedule
as a daily or weekly task.

In this placeholder you can get the countdown to the next event.
* `%thedragon_time%`

The next placeholder you can get the status of the dragon and the configuration of the task, whether daily, weekly or monthly.
* `%thedragon_<type>_state%`
Type = dragon or time

New placeholders if you want to get some specific time data.
* `%thedragon_time:days%`
* `%thedragon_time:hours%`
* `%thedragon_time:minutes%`
* `%thedragon_time:seconds%`

It will show Yes, if the event is active or show No if the event has not started yet
* `%thedragon_state_active%`

Placeholder to get the top 3 in damage
* `%top_[1-3]_damage%`
* `%top_[1-3]_name%`