![frozen_apocalypse_logo](https://github.com/Jaggwagg/frozen-apocalypse-mod/assets/33637354/0d136f19-88e3-4486-b11e-9f0fe5b043d7)

# Welcome to the official Frozen Apocalypse Mod wiki!

This is a mod which causes your Minecraft world to freeze by moving it away from the sun. Each day, the world moves farther and farther away from the sun, turning your world into a frozen, apocalyptic wasteland. Hence, the frozen apocalypse!

### [Getting Started Guide](https://github.com/Jaggwagg/frozen-apocalypse/wiki/Getting-Started)

# Gamerules

For server administrators or general tinkerers, there are gamerules which can modify the behavior of the apocalypse.

* ****frozenApocalypseDeathProtection**** - Controls whether respawning gives a player 2 minutes of Frost Resistance. Default is ****true****.
* ****frozenApocalypseDeathProtectionDuration**** - Controls the duration of Frost Resistance given to player after death. Default is ****2400****.
* ****frozenApocalypseLevel**** - Controls frozen apocalypse level. Must have ****frozenApocalypseLevelUpdatesEachDay**** set to ****false****. Default is ****0****.
* ****frozenApocalypseLevelUpdatesEachDay**** - Controls whether the frozen apocalypse updates every Minecraft day. Default is ****true****.
* ****frozenApocalypseWorldUpdateSpeed**** - Controls the speed of world updating due to the apocalypse. Default is ****3****.

These can be controlled like normal vanilla gamerules with the ****/gamerule**** command.
```
/gamerule frozenApocalypseLevelUpdatesEachDay false
/gamerule frozenApocalypseLevel 9
Example which manually sets the apocalypse level to 9.
```

# Config

The Frozen Apocalypse mod has extensive configuration options. You can change the current apocalypse level effects or even create you're own apocalypse levels! The default config file is located at `.minecraft/config/frozen_apocalypse.json`.

One is created for you after you start the game with the mod installed at least once. Below is an example of customizing the config.

## Examples

### Adding a new apocalypse level

Here is an example of adding a 10th apocalypse level. Copy the below code and add it to the end of `apocalypseLevels` array. Make sure to be aware of commas.

<details><summary markdown="span">Code</summary>

```json
{
  "apocalypseLevel": 10,
  "startingDay": 10,
  "worldUpdateSpeed": 19,
  "sunSize": 0.05,
  "canMobsSurviveDaylight": true,
  "canMobsSpawnDaylight": true,
  "canAllBiomesSnow": true,
  "freezeEntities": true,
  "freezingYLevel": 10,
  "minimumHeatSourceDistance": 7,
  "freezeDamageDelay": 8,
  "freezeDamage": 3.0,
  "leavesDecay": true,
  "grassToFrostedGrass": true,
  "waterToIce": true,
  "placeSnow": true,
  "placeIcicles": true,
  "frostedGrassToDeadGrass": true,
  "leavesToDeadLeaves": true,
  "iceToPackedIce": true,
  "lavaToObsidian": true,
  "placeSnowBlock": true,
  "deadGrassToPermafrost": true
}
```

</details>

### Adding a new affected dimension

Copy the below code and add it inside the `affectedDimensions` array. Replace `mod_id` with the mod id (or `minecraft`) and `dimension_name` with the name of the dimension. Make sure to be aware of commas.

<details><summary markdown="span">Code</summary>

```json
{
  "id": "mod_id:dimension_name"
}
```

</details>

### Deletion

And of course, you can delete defaults within the config file.

## Default Config

In case you may mess something up, or the mod cannot read your or create a new config file for some reason, you can copy the default config below and paste it in your config file.

<details><summary markdown="span">Default config</summary>

~~~json
{
  "isFrozenApocalypseEnabled": true,
  "isSunSizeChangesEnabled": true,
  "isConvertingMobsEnabled": true,
  "isPlacingCustomBlocksEnabled": true,
  "affectedDimensions": [
    {
      "id": "minecraft:overworld"
    }
  ],
  "freezingImmuneEntities": [
    {
      "id": "frozen_apocalypse:cryoboomer"
    },
    {
      "id": "frozen_apocalypse:frostbite"
    },
    {
      "id": "frozen_apocalypse:iceweaver"
    },
    {
      "id": "frozen_apocalypse:shiverstare"
    },
    {
      "id": "minecraft:creeper"
    },
    {
      "id": "minecraft:ender_dragon"
    },
    {
      "id": "minecraft:polar_bear"
    },
    {
      "id": "minecraft:skeleton"
    },
    {
      "id": "minecraft:spider"
    },
    {
      "id": "minecraft:stray"
    },
    {
      "id": "minecraft:warden"
    },
    {
      "id": "minecraft:wither"
    },
    {
      "id": "minecraft:wither_skeleton"
    },
    {
      "id": "minecraft:zombie"
    }
  ],
  "apocalypseLevels": [
    {
      "apocalypseLevel": 0,
      "startingDay": 0,
      "worldUpdateSpeed": 0,
      "sunSize": 1.0,
      "canMobsSurviveDaylight": false,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": false,
      "freezeEntities": false,
      "freezingYLevel": 0,
      "minimumHeatSourceDistance": 0,
      "freezeDamageDelay": 0,
      "freezeDamage": 0.0,
      "leavesDecay": false,
      "grassToFrostedGrass": false,
      "waterToIce": false,
      "placeSnow": false,
      "placeIcicles": false,
      "frostedGrassToDeadGrass": false,
      "leavesToDeadLeaves": false,
      "iceToPackedIce": false,
      "lavaToObsidian": false,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 1,
      "startingDay": 1,
      "worldUpdateSpeed": 1,
      "sunSize": 0.9,
      "canMobsSurviveDaylight": false,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": false,
      "freezeEntities": true,
      "freezingYLevel": 150,
      "minimumHeatSourceDistance": 0,
      "freezeDamageDelay": 0,
      "freezeDamage": 0.0,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": false,
      "placeSnow": false,
      "placeIcicles": false,
      "frostedGrassToDeadGrass": false,
      "leavesToDeadLeaves": false,
      "iceToPackedIce": false,
      "lavaToObsidian": false,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 2,
      "startingDay": 2,
      "worldUpdateSpeed": 3,
      "sunSize": 0.8,
      "canMobsSurviveDaylight": false,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": false,
      "freezeEntities": true,
      "freezingYLevel": 112,
      "minimumHeatSourceDistance": 1,
      "freezeDamageDelay": 0,
      "freezeDamage": 0.0,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": false,
      "placeSnow": false,
      "placeIcicles": false,
      "frostedGrassToDeadGrass": false,
      "leavesToDeadLeaves": false,
      "iceToPackedIce": false,
      "lavaToObsidian": false,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 3,
      "startingDay": 3,
      "worldUpdateSpeed": 5,
      "sunSize": 0.7,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 84,
      "minimumHeatSourceDistance": 2,
      "freezeDamageDelay": 0,
      "freezeDamage": 0.0,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": false,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": false,
      "lavaToObsidian": false,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 4,
      "startingDay": 4,
      "worldUpdateSpeed": 7,
      "sunSize": 0.6,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 62,
      "minimumHeatSourceDistance": 3,
      "freezeDamageDelay": 0,
      "freezeDamage": 0.0,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": false,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": false,
      "lavaToObsidian": false,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 5,
      "startingDay": 5,
      "worldUpdateSpeed": 9,
      "sunSize": 0.5,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": false,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 45,
      "minimumHeatSourceDistance": 4,
      "freezeDamageDelay": 32,
      "freezeDamage": 0.5,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": true,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": true,
      "lavaToObsidian": true,
      "placeSnowBlock": false,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 6,
      "startingDay": 6,
      "worldUpdateSpeed": 11,
      "sunSize": 0.4,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": true,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 30,
      "minimumHeatSourceDistance": 5,
      "freezeDamageDelay": 32,
      "freezeDamage": 1.0,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": true,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": true,
      "lavaToObsidian": true,
      "placeSnowBlock": true,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 7,
      "startingDay": 7,
      "worldUpdateSpeed": 13,
      "sunSize": 0.3,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": true,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 20,
      "minimumHeatSourceDistance": 6,
      "freezeDamageDelay": 16,
      "freezeDamage": 1.5,
      "leavesDecay": false,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": true,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": true,
      "lavaToObsidian": true,
      "placeSnowBlock": true,
      "deadGrassToPermafrost": false
    },
    {
      "apocalypseLevel": 8,
      "startingDay": 8,
      "worldUpdateSpeed": 15,
      "sunSize": 0.2,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": true,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 20,
      "minimumHeatSourceDistance": 7,
      "freezeDamageDelay": 16,
      "freezeDamage": 2.0,
      "leavesDecay": true,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": true,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": true,
      "lavaToObsidian": true,
      "placeSnowBlock": true,
      "deadGrassToPermafrost": true
    },
    {
      "apocalypseLevel": 9,
      "startingDay": 9,
      "worldUpdateSpeed": 17,
      "sunSize": 0.1,
      "canMobsSurviveDaylight": true,
      "canMobsSpawnDaylight": true,
      "canAllBiomesSnow": true,
      "freezeEntities": true,
      "freezingYLevel": 20,
      "minimumHeatSourceDistance": 8,
      "freezeDamageDelay": 16,
      "freezeDamage": 2.5,
      "leavesDecay": true,
      "grassToFrostedGrass": true,
      "waterToIce": true,
      "placeSnow": true,
      "placeIcicles": true,
      "frostedGrassToDeadGrass": true,
      "leavesToDeadLeaves": true,
      "iceToPackedIce": true,
      "lavaToObsidian": true,
      "placeSnowBlock": true,
      "deadGrassToPermafrost": true
    }
  ]
}
~~~

</details>