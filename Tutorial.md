# Introduction

This is an addon to the Screaming Bedwars plugin. It's main goal is to hypixelify the gameplay elements of the plugin while making sure user effort is less. Currently it soft depends on PlaceholderAPI, Citizens, and Parties. Make sure to get all those 3 plugins to ensure smooth gameplay.

# Setup

The setup is fairly simple, just download the addon from [spigot](https://www.spigotmc.org/resources/addon-for-screaming-bedwars-1-15-2.79505/) site and put it in your plugins folder. 

## Step 1
Make sure you have 2 shop entities, namely Store and UpgradeShop. To add these entities in game you need to do the following commands

- /bw admin <mapname> store add Store shop.yml false
- /bw admin <mapname> store add TeamUpgrades upgradeShop.yml false

## Step 2
If you already have created a map before, reset the spawners by doing /bw admin <mapname> spawner reset then add in the following resources -> iron, gold, diamond, emerald spawners.

- /bw admin <mapname> spawner add iron
- /bw admin <mapname> spawner add gold
- /bw admin <mapname> spawner add diamond
- /bw admin <mapname> spawner add emerald

## Step 3
To enable party support just download parties from the [spigot](https://www.spigotmc.org/resources/parties-an-advanced-parties-manager.3709/) site (Make sure to install LastLoginAPI too or parties won't work) 

That's it, you've setup the addon. Fairly simple isn't it?

# READ THIS
**Always make sure you update SBAHypixelify to the latest version

If you're upgrading from an older version of the addon make sure to do /bwaddon upgrade each time you join the server!, this step must not be neglected.
Always use the latest version from bedwars, if possible from their [jenkins](https://ci.screamingsandals.org/job/BedWars-0.x.x/) page.

If you require help, join the [discord](https://discord.gg/4xB54Ts) page because I'm rarely active in the spigot site.


