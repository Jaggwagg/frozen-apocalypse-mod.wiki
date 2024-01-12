![frozen_apocalypse_logo](https://github.com/Jaggwagg/frozen-apocalypse-mod/assets/33637354/0d136f19-88e3-4486-b11e-9f0fe5b043d7)

# Welcome to the official Frozen Apocalypse Mod wiki!

This is a mod which causes your Minecraft world to freeze by moving it away from the sun. Each day, the world moves farther and farther away from the sun, turning your world into a frozen, apocalyptic wasteland. Hence, the frozen apocalypse!

### [Getting Started Guide](https://github.com/Jaggwagg/frozen-apocalypse/wiki/Getting-Started)

# Gamerules

For server administrators or general tinkerers, there are gamerules which can modify the behavior of the apocalypse.

* ****frozenApocalypseDeathProtection**** - Controls whether respawning gives a player 2 minutes of Frost Resistance. Default is ****true****.
* ****frozenApocalypseDeathProtectionDuration**** - Controls the duration of Frost Resistance given to player after death. Default is ****2400****.
* ****frozenApocalypseLevel**** - Controls frozen apocalypse level. Must have ****frozenApocalypseLevelOverride**** set to ****true****. Default is ****0****.
* ****frozenApocalypseLevelOverride**** - Controls whether the frozen apocalypse can be manually controlled. Default is ****false****.
* ****frozenApocalypseWorldUpdateSpeed**** - Controls the speed of world updating due to the apocalypse. Default is ****3****.

These can be controlled like normal vanilla gamerules with the ****/gamerule**** command.
```
/gamerule frozenApocalypseLevelOverride true
/gamerule frozenApocalypseLevel 8
Example which manually sets the apocalypse level to 8.
```

# Config

The Frozen Apocalypse mod has extensive configuration options. You can change the current apocalypse level effects or even create you're own apocalypse levels!

## Examples

### Adding a new apocalypse level

Copy the below code and add it to the end of `FROZEN_APOCALYPSE_LEVELS` list. Make sure to be aware of commas.

<details><summary markdown="span">Code</summary>

```json
{
  "APOCALYPSE_LEVEL": 9,
  "STARTING_DAY": 9,
  "WORLD_UPDATE_SPEED": 9,
  "SUN_SIZE": 0.2,
  "ALL_BIOMES_CAN_SNOW": true,
  "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
  "FREEZE_ENTITIES": true,
  "FREEZING_Y_LEVEL": 10,
  "FREEZE_DAMAGE": 2.5,
  "FREEZE_DAMAGE_DELAY": 16,
  "DISABLE_WEATHER": true,
  "LEAF_DECAY": true,
  "GRASS_TO_PODZOL": true,
  "WATER_TO_ICE": true,
  "PLACE_SNOW": true,
  "ICE_TO_PACKED_ICE": true,
  "LAVA_TO_OBSIDIAN": true,
  "PLACE_SNOW_BLOCK": true
}
```

</details>

### Adding a new heat block

Copy the below code and add it to the end of `HEAT_BLOCKS` list. Replace `mod_id` with the mod id and `block_name` with the name of the mod block. Make sure to be aware of commas.

<details><summary markdown="span">Code</summary>

```json
{
  "ID": "mod_id:block_name",
  "MAX_DISTANCE": 15
}
```

</details>

### Deletion

And of course, you can delete defaults within the config file.

## Default Config

In case you may mess something up, or the mod cannot read your or create a new config file for some reason, you can copy the default config below and paste it in your config file. **Make sure to replace the version number with your Frozen Apocalypse version!**

<details><summary markdown="span">Default config</summary>

~~~json
{
  "VERSION": "1.1.4",
  "FROZEN_APOCALYPSE_ENABLED": true,
  "ALL_BIOMES_CAN_SNOW_ENABLED": true,
  "SUN_SIZE_CHANGES_ENABLED": true,
  "FROZEN_APOCALYPSE_LEVELS": [
    {
      "APOCALYPSE_LEVEL": 0,
      "STARTING_DAY": 0,
      "WORLD_UPDATE_SPEED": 0,
      "SUN_SIZE": 1.0,
      "ALL_BIOMES_CAN_SNOW": false,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": false,
      "FREEZE_ENTITIES": false,
      "FREEZING_Y_LEVEL": 0,
      "FREEZE_DAMAGE": 0.0,
      "FREEZE_DAMAGE_DELAY": 0,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": false,
      "GRASS_TO_PODZOL": false,
      "WATER_TO_ICE": false,
      "PLACE_SNOW": false,
      "ICE_TO_PACKED_ICE": false,
      "LAVA_TO_OBSIDIAN": false,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 1,
      "STARTING_DAY": 1,
      "WORLD_UPDATE_SPEED": 1,
      "SUN_SIZE": 0.9,
      "ALL_BIOMES_CAN_SNOW": false,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": false,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 150,
      "FREEZE_DAMAGE": 1.0,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": false,
      "PLACE_SNOW": false,
      "ICE_TO_PACKED_ICE": false,
      "LAVA_TO_OBSIDIAN": false,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 2,
      "STARTING_DAY": 2,
      "WORLD_UPDATE_SPEED": 2,
      "SUN_SIZE": 0.8,
      "ALL_BIOMES_CAN_SNOW": false,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 112,
      "FREEZE_DAMAGE": 1.0,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": false,
      "PLACE_SNOW": false,
      "ICE_TO_PACKED_ICE": false,
      "LAVA_TO_OBSIDIAN": false,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 3,
      "STARTING_DAY": 3,
      "WORLD_UPDATE_SPEED": 3,
      "SUN_SIZE": 0.7,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 84,
      "FREEZE_DAMAGE": 1.0,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": false,
      "LAVA_TO_OBSIDIAN": false,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 4,
      "STARTING_DAY": 4,
      "WORLD_UPDATE_SPEED": 4,
      "SUN_SIZE": 0.6,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 62,
      "FREEZE_DAMAGE": 1.0,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": false,
      "LAVA_TO_OBSIDIAN": false,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 5,
      "STARTING_DAY": 5,
      "WORLD_UPDATE_SPEED": 5,
      "SUN_SIZE": 0.5,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 45,
      "FREEZE_DAMAGE": 1.0,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": true,
      "LAVA_TO_OBSIDIAN": true,
      "PLACE_SNOW_BLOCK": false
    },
    {
      "APOCALYPSE_LEVEL": 6,
      "STARTING_DAY": 6,
      "WORLD_UPDATE_SPEED": 6,
      "SUN_SIZE": 0.4,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 30,
      "FREEZE_DAMAGE": 1.5,
      "FREEZE_DAMAGE_DELAY": 32,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": true,
      "LAVA_TO_OBSIDIAN": true,
      "PLACE_SNOW_BLOCK": true
    },
    {
      "APOCALYPSE_LEVEL": 7,
      "STARTING_DAY": 7,
      "WORLD_UPDATE_SPEED": 7,
      "SUN_SIZE": 0.3,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 20,
      "FREEZE_DAMAGE": 1.5,
      "FREEZE_DAMAGE_DELAY": 16,
      "DISABLE_WEATHER": false,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": true,
      "LAVA_TO_OBSIDIAN": true,
      "PLACE_SNOW_BLOCK": true
    },
    {
      "APOCALYPSE_LEVEL": 8,
      "STARTING_DAY": 8,
      "WORLD_UPDATE_SPEED": 8,
      "SUN_SIZE": 0.3,
      "ALL_BIOMES_CAN_SNOW": true,
      "DISABLE_MOBS_BURN_DURING_DAYLIGHT": true,
      "FREEZE_ENTITIES": true,
      "FREEZING_Y_LEVEL": 20,
      "FREEZE_DAMAGE": 2.0,
      "FREEZE_DAMAGE_DELAY": 16,
      "DISABLE_WEATHER": true,
      "LEAF_DECAY": true,
      "GRASS_TO_PODZOL": true,
      "WATER_TO_ICE": true,
      "PLACE_SNOW": true,
      "ICE_TO_PACKED_ICE": true,
      "LAVA_TO_OBSIDIAN": true,
      "PLACE_SNOW_BLOCK": true
    }
  ],
  "HEAT_BLOCKS": [
    {
      "ID": "minecraft:beacon",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:campfire",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:conduit",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:end_rod",
      "MAX_DISTANCE": 14
    },
    {
      "ID": "minecraft:fire",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:ochre_froglight",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:pearlescent_froglight",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:verdant_froglight",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:glowstone",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:jack_o_lantern",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:lantern",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:lava",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:lava_cauldron",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:magma_block",
      "MAX_DISTANCE": 3
    },
    {
      "ID": "minecraft:redstone_torch",
      "MAX_DISTANCE": 7
    },
    {
      "ID": "minecraft:sea_lantern",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:shroomlight",
      "MAX_DISTANCE": 15
    },
    {
      "ID": "minecraft:soul_campfire",
      "MAX_DISTANCE": 10
    },
    {
      "ID": "minecraft:soul_lantern",
      "MAX_DISTANCE": 10
    },
    {
      "ID": "minecraft:soul_torch",
      "MAX_DISTANCE": 10
    },
    {
      "ID": "minecraft:torch",
      "MAX_DISTANCE": 14
    },
    {
      "ID": "minecraft:wall_torch",
      "MAX_DISTANCE": 14
    },
    {
      "ID": "minecraft:soul_wall_torch",
      "MAX_DISTANCE": 10
    },
    {
      "ID": "minecraft:redstone_wall_torch",
      "MAX_DISTANCE": 7
    }
  ]
}
~~~

</details>