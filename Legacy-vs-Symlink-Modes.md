r2modman has two modes, symlink and legacy. Symlink is the preferred method, and should be used when possible.

The modes can be switched at any time, but will require a game re-launch to take effect.

### Symlink
As the preferred mode, symlink tricks BepInEx to load from the BepInEx folder under your r2modman profile.

This comes with the following advantages:
1. Any generated files are stored under your r2modman profile, keeping all data separate from other profiles.
2. There are far fewer writes to the disk.
3. The config editor can be used, as config files are generated in the local profile.
4. Faster, as larger installations won't need to be copied over.

By default, symlink is the selected method for installing mods, however should an error occur on screen regarding profiles on launch, you'll likely have to switch to legacy mode.

### Legacy
This is the method used in r2modman, prior to Plus.

Legacy works by copying the profile files over to the Risk of Rain 2 directory. Whilst you are still able to play the game, and most mods, there are a few things that may cause issues:
1. More disk writes (entire mod directory gets deleted and re-copied on every launch).
2. Some mods may be unusable (EG: SavedGames, as saves are stored in the plugins folder).
3. Config files are not synced up with the local profile.

Legacy mode exists for compatibility reasons of the following:
- ExFAT formatted disks don't support symlinks.
- Network mapped drives may lack support for symlinks.