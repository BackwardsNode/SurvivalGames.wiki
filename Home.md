# BackwardsNode's Survival Games

## Tested on

 - Spigot  (1.13.*)
 - Paper   (1.13.*)

## Installation
> Follow tutorial on [SpigotMC](https://www.spigotmc.org/wiki/spigot-installation/#plugins) for up-to-date information on installing plugins

## List of features

 - Multiple map configurations in the same world or server, less resource intensive
 - JSON configuration for editing and playing saved configurations, in-game or by editing files
 - 'SGEdit', a command that allows you to edit your map and the chest locations at the same time
 - Chest customization, changing contents each game to specific and random sets of items
 - Item set customization, changing the rarity or mixture of items which can appear in chests
 - Support for enchantments, names, lore information, potion types etc. on items
 - Scoreboard integration, showing the current status of the game, kill leaders, time left etc.
 - Bossbar integration, showing the time left in the current game
 - Spectator mode (WIP) for dead or non-players
 - 'Deathmatch' mode which uses Minecraft's world border and shrinks towards a configured zone at random, forcing players inside
 - Settings to customize, map name, wait time, deathmatch length, border radius and more
 - Forward-compatible, for now

## Potential features to come

 - Bossbar and Scoreboard protection (optional plugin hooks)
 - Region support (WorldEdit) for loot chest operations
 - Locale string management

## Compiling and building
> For building SurvivalGames, use Maven

```
$ mvn clean package
```

## Contributing
> If you have a new idea for a feature or an optimization, you can create a pull request for review

 - State the function and purpose of the changes or additions
 - Provide testing feedback if you have tried it out in-game
 - If there are any issues or you require assistance, contact me