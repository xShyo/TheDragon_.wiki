![](https://i.ibb.co/YcM6VjX/ASd123.png)



### **Feactures**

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

***

### **Commands**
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
  
***

### **Placeholders**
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

***

### **Config.yml**

```yml
rewards:
  #If you want to give rewards only to the top 1, delete the others from the configuration
  1:
    #This is the name of the reward, which will be displayed when the dragon dies.
    reward-name: "TOP 1"
    #You can use [message] to send a message to the winner only
    #or i can use [command] to run a command in console
    #It is also possible to execute commands per player and commands using the [player] prefix.
    #you can use the <player> placeholder to get the name of the player
    sending:
      - "[message] Hola, esta fue el 1 en daño"
      - "[command] eco give <player> 1000"
      - "[player] hi, i won top 1"
  2:
    reward-name: "TOP 2"
    sending:
      - "[message] Hola, esta fue el 2 en daño"
      - "[command] eco give <player> 500"
  3:
    reward-name: "TOP 3"
    sending:
      - "[message] Hola, esta fue el 3 en daño"
      - "[command] eco give <player> 100"


dragon-data:
  #Dragon health, this can be set from the command using /jdragon setup health (value)
  health: 2048
  #put in seconds when you want to send a message as a reminder before the dragon appears
  #https://convertlive.com/es/u/convertir/minutos/a/segundos#50
  broadcast:
    time: 1;2;3;4;5;10;15;30;60;300;600;1800;3600;5400
  #Dragon name, this can be set from the command using /jdragon setup name (value)
  name: '&5&lTHE DRAGON'
  #It is not recommended to modify this option directly from the config
  #Sets the xp that the dragon should drop when it dies, this can be set from the command using /jdragon setup xp (value)
  XP-drop: 1200
  #Enable or disable the glow of the dragon once it spawns, use /jdragon setup glow true or false to configure from the game
  glow: true
  #Set the color of the dragon glow set "RANDOM" to choose a random color
  # "AQUA", "BLACK", "BLUE", "GRAY", "GREEN", "GOLD", "RED", "WHITE", "YELLOW", "DARK_AQUA", "DARK_BLUE", "DARK_GRAY", "DARK_GREEN", "DARK_PURPLE", "DARK_RED", "RANDOM"
  glow-color: RANDOM
  #Create scheduled tasks either daily or weekly to avoid problems it is recommended to restart the server.
  spawning:
    #DAILY using 06:00:00
    #WEEKLY using 06:00:00 SUNDAY
    # SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY
    time: '18:40:00'

  advanced:
    #Increases the health that an END_CRYSTAL generates on the dragon.
    end-crystal-heal-modify: 2
    #Increases the damage dealt by the dragon to the player.
    attack_damage_modify: 6.0
    #Increases the speed of the dragon
    move_speed_modify: 0.3
    #Increases the dragon's armor
    armor_modify: 20.0
    #Increases the armor toughness of the dragon
    armor_toughness_modify: 0.0
    #dragon_egg_spawn:
      #Establece la chance de que un Huevo de dragon se genere en el portal
      #chance: 60
      #Establece el delay para generar el huevo de dragon una vez esta muera.
      #delay: 410
    Spawning:
      #Use NONE on the sound to disable.
      Sound: BLOCK_NOTE_BLOCK_PLING;1;1
    Generated:
      Sound: BLOCK_NOTE_BLOCK_PLING;1;1
    HalfLife:
      Sound: BLOCK_NOTE_BLOCK_PLING;1;1
    Death:
      Sound: BLOCK_NOTE_BLOCK_PLING;1;1
    Rewards:
      Sound: BLOCK_NOTE_BLOCK_PLING;1;1

```

### **Messages.yml**

```yml
MESSAGES:
  PLACEHOLDER:
    INPROGRESS: '&cEVENTO EN CURSO'
    SECONDS: " segundos"
    MINUTES: " min, "
    HOURS: " horas, "
    DAYS: " días, "
  COMMANDS:
    VIEW: '&aThe Dragon plugin, using /jdragon help para mas info'
    NOPERMS: '&cNo tienes permisos. &4<permission>'
    NOPERMS_LOGGER: '&4<player> &cno tiene el permiso: &4<permission>'
    RELOAD: '&aTodos los archivos yml se han reiniciado con exitooo'
    CONSOLE_SENDER: '&cEste comando solo puede ser ejecutado por usuarios'
    CONSOLEHELP: |-
      &7
      &e&l COMANDOS DE CONSOLA BASICOS
      &7
      &8 » &b/jdragon spawn &8- &fForza el spawn del dragon
      &8 » &b/jdragon cancel &8- &fCancela el dragon en curso
      &8 » &b/jdragon reload &8- &frecarga la configuracion 
      &7
    HELP: |-
      &7
      &e&lCOMANDOS BASICOS
      &7
      &8 » &b/jdragon spawn &8- &fForza el spawn del dragon
      &8 » &b/jdragon cancel &8- &fCancela el dragon en curso
      &8 » &b/jdragon reload &8- &frecarga la configuracion 
      &7
      &6&lCOMANDOS DE CONFIGURACION
      &7
      &8 » &b/jdragon setup name &7<name> &8- &fconfigura el nombre del dragón sin necesidad de abrir los archivos .yml
      &8 » &b/jdragon setup crystals &7<1 - 4> &8- &fsetea los crystales de respawn para generar el dragón.
      &8 » &b/jdragon setup health &7<value> &8- &festablece la vida máx. del dragón.
      &8 » &b/jdragon setup xp &7<value> &8- &festablece la exp drop usando el comando.
      &8 » &b/jdragon setup glow &7<true or false> &8- &fEstablece en true o false el brillo del dragón.
      &8 » &b/jdragon setup color &7<color> &8- &fEstablece color del brillo del dragon.
    INPROGRESS: '&c「DRAGON」 &cYa hay un dragón en progreso..'
    NOPROGRESS: '&6&l¡ESPERA! &cno hay ningun dragon activo.'
    CANCELPROGRESS: '&c「DRAGON」 &aEl dragon fue cancelado con exito.'
    PROBLEMSFOUND:
      MAXHEALTH: |-
        &7
        &7&4&lIMPORTANTE: &fAjuste la salud max posible, en su archivo de configuración spigot.yml
        &eRuta: &7spigot.yml > settings.attribute.maxHealth.max &fo intente con un numero más pequeño.
        &7
      CRYSTALS: '&c「DRAGON」&cNo se encontro la configuracion del cristal <number>.'
      NAME: '&c「DRAGON」&cNo se encontro la configuracion del nombre.'
      HEALTH: '&c「DRAGON」&cNo se encontro la configuracion de la vida del dragon.'
    SETUP:
      HELP: '&c「DRAGON」 Usa /jdragon setup crystals (1 - 2 - 3 - 4)'
      NOTNUMBER: '&c「DRAGON」&cPor favor usa un numero.'
      INVALID_ARGUMENT: '&c「DRAGON」&cEl argumento no es valido'
      NAME: '&c「DRAGON」&fNombre cambiado a: &e<1>'
      CRYSTALS: '&c「DRAGON」&fCrystal &7[<number>] &fset: &e<x> x <y> y <z>z'
      HEALTH: '&c「DRAGON」&fVida configurada en: &e<1>'
      XP: '&c「DRAGON」&fLa XP-DROP ha sido configurado en: &e<1>'
      GLOWBOOLEAN: '&c「DRAGON」&f&cPor favor usa: true o false'
      GLOWVALUE: '&c「DRAGON」&fSe ha configurado el glow en: &e<1>'
      GLOWCOLOR: '&c「DRAGON」&fSe ha configurado el color del glow en: &e<1>'
      GLOWINVALIDCOLOR: '&c「DRAGON」&fEl color del brillo no es valido, intente con otro.'
  INTEREACTION:
    ACTIONBAR:
      ENABLED: true
      DAMAGEBARMESSAGE: '&cDaño generado al <name>&r &8- &c<damage> &4❤'
    BOSSBAR:
      TITLE: <name> &8「&7<health>&8/&7<maxhealth> &4❤ &8」
      COLOR: PURPLE
      STYLE: SOLID
  EVENTS:
    SPAWNING:
      - '[broadcast] &5&lDRAGON &8| &fUn dragón aparecerá en &5/warp end&f en &a<time> '
    DEATH:
      - '[broadcast] '
      - '[broadcast] <CENTER> &eEl <name> &eha muerto... </CENTER>'
      - '[broadcast] <CENTER> &#fbb347⚔ &#fbaf4cᴇ&#fbac51s&#fba855ᴛ&#fca55aᴀ&#fca15fᴅ&#fc9e64ɪ&#fc9a68s&#fc976dᴛ&#fc9372ɪ&#fd9077ᴄ&#fd8c7bᴀ&#fd8980s&#fd8585⚔ </CENTER>'
      - '[TopsMessage] <CENTER> &8 ▸ &c<displayname> &8- &eDaño&7: &c<damage> ❤ &8- <rewardname> </CENTER>'
      - '[broadcast] '
      - '[command] tu comando aquí'
    REGENERATED:
      - '[broadcast] &8████████'
      - '[broadcast] &8███&0██&8███ &8» &fEl <name> &facaba de aparecer.'
      - '[broadcast] &8██&0█&5█&0██&8██'
      - '[broadcast] &8█&0█&5█&0██&5█&0█&8█ &c&lBOSS'
      - '[broadcast] &8█&0███&5█&0██&8█ &8► &fVida del Dragón&7: &a<health> &4❤'
      - '[broadcast] &8█&0█&5█&0████&8█ &8► &6Gana grandes recompensas al ser '
      - '[broadcast] &8██&0██&5█&0█&8██ &8  &6el uno de los top 3 en daño. '
      - '[broadcast] &8████████'
      - '[command] tu comando aquí'
    HALFLIFE:
      - '[broadcast] &8████████'
      - '[broadcast] &8███&0██&8███ &8» &fEl <name> &festa a media vida.'
      - '[broadcast] &8██&0█&5█&0██&8██'
      - '[broadcast] &8█&0█&5█&0██&5█&0█&8█ &c&lBOSS'
      - '[broadcast] &8█&0███&5█&0██&8█ &8► &fVida del Dragón&7: &a<halflife> &4❤'
      - '[broadcast] &8█&0█&5█&0████&8█ &8► &6Ve a nuestro /warp end para asesinar'
      - '[broadcast] &8██&0██&5█&0█&8██ &8  &6al dragon y ganar recompensas.'
      - '[broadcast] &8████████'
      - '[command] tu comando aquí'
```

***
### **bStats**

![](https://bstats.org/signatures/bukkit/TheDragon.svg)

***

### **Support**

DISCORD SUPPORT:
https://discord.gg/JQrhDqhVrw

***
