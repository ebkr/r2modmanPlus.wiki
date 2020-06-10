## This page relates to silent errors that occur when the game fails to launch.

If you have followed the steps and nothing is happening, please raise an issue and provide a detailed explanation. 
You'll have to include the steps you have taken to try to resolve this problem.

## Game won't start

There are a few things that could cause the game to not launch.

Follow the steps below to double-check that everything is fine.

1. Make sure you own the game on Steam. r2modman **ONLY** supports legal copies of the game, and launches it through Steam directly.
2. Follow the steps [here](https://github.com/ebkr/r2modmanPlus/wiki/Clearing-the-Config). Do not re-set any directories.
3. If that still hasn't resolved it, go to the manager's **settings**, and locate the Steam and Risk of Rain 2 folders.
4. If nothing is happening at all, you may need to re-install Risk of Rain 2.

## Game is starting without any mods

1. Make sure you're starting the game through the manager's **Start modded** button in the top left of the main screen.
2. Symlink error? [Try deleting the config](https://github.com/ebkr/r2modmanPlus/wiki/Clearing-the-Config), and if that doesn't work, [try using legacy mode](https://github.com/ebkr/r2modmanPlus/wiki/Error:-Failed-to-produce-a-symlink-between-profile-and-RoR2).
3. Try running the manager as admin.
4. Still nothing? It's likely that an antivirus is causing some problems. I'd recommend adding an exception for r2modman.