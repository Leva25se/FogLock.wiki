# Fog Configuration
The mod allows you to customize the fog in 5 different states:
* NONE - the usual fog in the world
* LAVA - fog when the player is in the lava
* LAVA_FIRE_RESISTANCE - fog when the player is in lava under the fire resistance potion
* POWDER_SNOW - fog when the player is in the powder snow block
* WATER - fog when the player is in the water


The mod allows you to control the color, alpha color and distance of the start and end of the fog:
`r` `g` `b` `alpha` `start` `end`

To set the time in which the values will change each other. The time is set in milliseconds. The change time will also be applied to the fogs configured with datapacks. To add a change time add "Time" to the key: `rTime` `gTime` `bTime` `alphaTime` `startTime` `endTime`

### colors and distance
Color and distance in minecraft is a float. You can use either a string or a number (float) for customization
Fog color in minecraft are color (rgb) values divided by 255. The distance in minecraft is the distance in blocks from the player.
Alpha in Minecraft takes values from 0 (completely transparent) to 1 (fog is not completely transparent).

Values can be specified using a number or a string (number) and, when using mathModule, also using placeholders (`{vieDistance}` `{thickFog}` `{underwaterVisibility}` `{value}`).

### Math modules
Math modules are distinguished by the math operations they can perform. `mathModule` can be set to the following values:
* off - does not perform mathematical operations and does not add placeholders to the string
* simple - can perform mathematical operations `+` `-` `*` `/` `x` (max) `n` (min) `>` `<`, does not support brackets performs operations from the beginning of the line to the end of the line.
* advanced - can perform mathematical operations `+` `-` `*` `/` `^` `x` (max) `n` (min) `|` `&` `>` `<`, supports brackets and performs actions in a mathematical order of execution

# Per world or biome Configuration
`worldAndBiomeEnable` allows you to customize the fog depending on the biome or dimension
`biomeTagsEnable`allows you to customize the fog depending on the biome tag

The fog for biomes is set in identifiers. To set the fog you need to set "path", "namespace" and "priority". As well as the state in which the player must be in order to receive the fog. Only the item with the highest priority is executed if several elements match.

```
  "identifiers": [
    {
      "path": "the_nether",
      "namespace": "minecraft",
      "priority": 1,
      "NONE": {},
      "LAVA": {}
    }
  ]
```

