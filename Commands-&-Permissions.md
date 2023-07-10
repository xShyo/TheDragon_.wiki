## Introduction

***
This page contains all of the commands and permissions for TheDragon.
The commands are divided into 3 sections, basic, setup, item.

**This is the permission for you to use all commands as administrator. (thedragon.*)**


## Commands Basics

***
Basics: You can activate, stop and view information about the dragon.


| Command                                  | Description                                            | Permission Node                                 |
|------------------------------------------|--------------------------------------------------------|---------------------------------------|
| `/jdragon info`                   | Check the configuration of the generated dragon.                    | `thedragon.info`                             |
| `/jdragon help <pag>`        | Check the list of available commands.                               | `thedragon.help`                          |
| `/jdragon spawn`                 | Force the spawn of a dragon.                                               | `thedragon.spawn`                        |
| `/jdragon reload`                | Reload the plugin configuration.                                          | `thedragon.reload`                       |
| `/jdragon cancel`                 | Forcefully cancel the dragon if it is currently running.        | `thedragon.cancel`                        |

## Commands Setup

***
Setup: Used to configure the Ender Dragon, increase its attributes and more. 

| Command                                  | Description                                            | Permission Node                                 |
|------------------------------------------|--------------------------------------------------------|---------------------------------------|                                
| `/jdragon setup name`       | Set the name of the dragon without editing the .yml files. | `thedragon.setup.name`           |
| `/jdragon setup crystals <1 - 4>` | Set the number of respawn crystals for the dragon.              | `thedragon.setup.crystals`      |
| `/jdragon setup health <health>`   | Set the maximum lifetime of the dragon.                                 | `thedragon.setup.health`        |
| `/jdragon setup xp <xp>`             | Set the amount of experience dropped by the dragon.              | `thedragon.setup.xp`               |
| `/jdragon setup glow <true or false>`   | Set the dragon's glow to true or false.                                | `thedragon.setup.glow`            |
| `/jdragon setup glowcolor <value>` | Set the glow color of the dragon.                                           | `thedragon.setup.glowcolor`  |
| `/jdragon setup setloc egg` | Set the number of respawn crystals for the dragon.              | `thedragon.setup.setloc.egg`      |

Set the color of the dragon glow set "RANDOM" to choose a random color
"AQUA", "BLACK", "BLUE", "GRAY", "GREEN", "GOLD", "RED", "WHITE", "YELLOW", "DARK_AQUA", "DARK_BLUE", "DARK_GRAY", "DARK_GREEN", "DARK_PURPLE", "DARK_RED", "RANDOM"


                                                                                                                                                                                                                     
* > `glow-color: RANDOM`


## Commands items

***
Item: are used to configure custom rewards.

| Command                                  | Description                                            | Permission Node                                 |
|------------------------------------------|--------------------------------------------------------|---------------------------------------|
| `/jdragon item give <item> <player> <amount>` | Give a specific item to a player.                                           | `thedragon.item.give`               |
| `/jdragon item get <item>`              | Retrieve a saved item.                                                               | `thedragon.item.get`                  |
| `/jdragon item delete <item>`          | Delete a saved item.                                                                  | `thedragon.item.delete`              |
| `/jdragon item save <item>`             | Save the item you're currently holding.                                     | `thedragon.item.save`                 |
| `/jdragon item list`                          | View the list of saved items.                                                      | `thedragon.item.list`                   |


## How do I use this?

***

### Permission Usage
To use these commands, you are required to have the permission nodes that are associated with them. If you are /OP on your server, you are typically given all of the permissions for your plugins, so you don't have to assign them manually.

If you are not someone to give OP status to all of your members (which is definitely something that most people avoid!), you will need a permissions plugin in order to assign these permissions to your members. We suggest using [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) to set up permissions. It has an extensive wiki that explains everything you need to know in order to set it up.

### Command Usage
Aliases for RoseLoot commands include /jd, /enderdragon, /dragon, and /ed. You can use any of these to replace the /jdragon that appears before the command arguments that are listed above.

For these commands, if you ever see text within <brackets>, you will need to include them in your command arguments. Arguments are things that you need to include in the command to make them work in the way that you want. You will ignore the brackets themselves, but will write what you want in place of the listed argument.

### Additional Help
If something is confusing to use, please [visit our Discord server](https://discord.gg/4ynPWxpcVj) for more help. We can't offer support for any issues or setup for permissions plugins, but we can help you with any RoseLoot issues or questions you might have.