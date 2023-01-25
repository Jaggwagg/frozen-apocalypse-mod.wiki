# Welcome to the official Frozen Apocalypse Mod wiki!

This is a mod which causes your Minecraft world to freeze by moving it away from the sun. Each day, the world moves farther and farther away from the sun, turning your world into a frozen, apocalyptic wasteland. Hence, the frozen apocalypse!

### [Getting Started Guide](https://github.com/Jaggwagg/frozen-apocalypse/wiki/Getting-Started)

# Gamerules

For server administrators or general tinkerers, there are gamerules which can modify the behavior of the apocalypse.

* ****frozenApocalypseDeathProtection**** - Controls whether respawning gives a player 2 minutes of Cool Resistance. Default is ****true****.
* ****frozenApocalypseLevel**** - Controls frozen apocalypse level. Must have ****frozenApocalypseLevelOverride**** set to ****true****.
* ****frozenApocalypseLevelOverride**** - Controls whether the frozen apocalypse can be manually controlled. Default is ****false****.

These can be controlled like normal vanilla gamerules with the ****/gamerule**** command.
```
/gamerule frozenApocalypseLevelOverride true
/gamerule frozenApocalypseLevel 999

Example which manually sets the apocalypse level to 999.
```
