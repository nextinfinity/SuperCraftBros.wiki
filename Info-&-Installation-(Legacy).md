Welcome to the SuperCraftBros wiki!

# What is it?

Originally based off the classic Nintendo game, **SuperCraftBros** is a class-based PvP game where players fight to be the last one alive. Gameplay begins in a lobby where players get to choose from a variety of different classes, all with different weapons, items, and perks. After a countdown, players then spawn into an arena of your own creation where they can fight to the last breath with their kits. Players have a set number of lives before they are "out" and return to the lobby. This is a great minigame for small and large servers alike.

# Installation

1. Download and install [WorldEdit](http://builds.enginehub.org/job/worldedit).
1. Download and install [Vault](http://dev.bukkit.org/bukkit-plugins/vault/) if economy support is desired.
1. Download the SuperCraftBros plugin from [SpigotMC.org](https://www.spigotmc.org/resources/super-craft-bros-reloaded.9437/).
1. Upload the `SuperCraftBros.jar` file and dependencies into your `plugins/` folder.
1. Restart your server.
1. Begin configuring SuperCraftBros!

# Getting Started

If you're just getting started using SuperCraftBros, it's easy to have your own server up and running in no time. There's a few different steps of getting your server running that you'll need to follow.

## Arena Configuration

1. Type `/scb setgloballobby` to set the global server lobby spawn (if you have not done so already).
1. Select the entire region you would like to make an arena. with WorldEdit
1. Type `/scb create <name>` to register the arena in the plugin.
1. Type `/scb setlobby <arena>` to set the lobby for the arena.
1. Type `/scb setspawn next` to set spawnpoints in the arena you are standing in.
1. Type `/scb setmin <arena> <#>` to set the minimum players for an arena.
1. Type `/scb setmax <arena> <#>` to set the maximum players for an arena.
1. Type `/scb enable <arena>` to enable an arena.
1. You can now type `/scb join <arena>` to join an arena!

## Class Configuration

1. Teleport into one of your arena lobbies and place a sign.
1. Format the sign as follows:
 * **Line 1:** `[SCB]`
 * **Line 2:** `Class`
 * **Line 3:** `<class name here>`
1. Your class sign is now active!

More information can be found on the [Configuration](https://github.com/nextinfinity/SuperCraftBros/wiki/Configuration) page.

# Configuration

[Read more…](https://github.com/nextinfinity/SuperCraftBros/wiki/Configuration-(Legacy))

# Commands and Permissions

[Read more…](https://github.com/nextinfinity/SuperCraftBros/wiki/Commands-and-Permissions-(Legacy))

# Changelog

[Read more…](https://github.com/nextinfinity/SuperCraftBros/wiki/Changelog)

# Dependencies

**This plugin requires:**

* [Spigot 1.8.X](https://hub.spigotmc.org/jenkins/job/BuildTools/)
* [WorldEdit 6](http://builds.enginehub.org/job/worldedit)
* [Vault](http://dev.bukkit.org/bukkit-plugins/vault/) (Optional)