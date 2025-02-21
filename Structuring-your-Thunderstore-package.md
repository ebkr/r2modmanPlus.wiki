**Note:** The _required files_ in a Thunderstore package are: 
- A README.md
- An icon.png
- A manifest.json

Should you need to load resources from a specific folder, use `Path.Combine(Path.GetDirectoryName(Plugin.Info.Location), "MySubDirectory", "MyImage.png")`.


## BepInEx

By default all folders are ignored and the files in them are installed under `/BepInEx/plugins`. Files ending with `.mm.dll` are installed under `/BepInEx/monomod` instead.
 
The following **override folders** are a way of circumventing this and installing files in specific folders:

- config
- core
- patchers
- plugins
- monomod (`.mm.dll` will implicitly install to a subdirectory within this folder)
- Sideloader (_H3VR only. Not for Outward._)
- SlimVML (_Designed for use with Valheim._)
- Maps (_Timberborn only_)
- UMM Mods (_Ultrakill only_)
- Assets (_GTFO only_)
  - Note that this has install behaviour similar to MelonLoader. 
  - Files are tracked and are not placed under a subdirectory.
- GameData (_GTFO only_)

Every folder aside from `/config` are installed under a subfolder following the format of `Author-ModName`. This is to prevent file conflicts.

An example zip structure:
```
# mod.zip
  - <required files>
  - patchers
    - my_patcher.dll
  - random_folder
    - test.dll
    - other_random_folder
      - other_test.dll
  - plugins
    - monomod
      - example_pm.dll
  - monomod
    - my_monomod.dll
```
will resolve to the following installation:
```
# <profile>/BepInEx/
  - patchers
    - <Author-ModName>
      - my_patcher.dll
  - plugins
    - <Author-ModName>
      - <required files>
      - test.dll
      - other_test.dll
      - monomod
        - example_pm.dll
  - monomod
    - <Author-ModName>
      - my_monomod.dll
```


## MelonLoader (legacy support)

> [!IMPORTANT]
> This section applies only to the following games: Backpack Hero, BONELAB, BONEWORKS, HardBullet, Patch Quest, and RUMBLE. For other MelonLoader games, see the [next section](#MelonLoader).

Each of these games have custom installation rules tailored to their needs. Generally speaking pre-configured file extensions determine where the files are installed. Check the game specific configurations for more details:

- [Backpack Hero](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_MelonLoader.ts)
- [BONELAB](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_BONELAB.ts)
- [BONEWORKS](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_BONEWORKS.ts)
- [Hard Bullet](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_MelonLoader.ts)
  - [Custom rule for .npc files](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/InstallationRuleApplicator.ts#L59-L65)
- [Patch Quest](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_MelonLoader.ts)
- [RUMBLE](https://github.com/ebkr/r2modmanPlus/blob/master/src/r2mm/installing/default_installation_rules/game_rules/InstallRules_MelonLoader.ts)


Mod-specific subfolders aren't used: mods containing identical file names cause conflicts.


## MelonLoader

> [!IMPORTANT]
> MelonLoader v0.7.0 or higher is required.

Everything under `UserData` will be installed under `UserData/<Author-ModName>/`. Everything else will be installed under `Mods/<Author-ModName>/`. Plugins and user libs need to be placed in respective subfolders to be loaded properly by MelonLoader. Regular dlls can be placed under `Mods` or the root of the zip file.

Example:
```
# mod.zip
  - <required files>
  - Mods
    - my_first_mod.dll
  - Plugins
    - my_plugin.dll
  - UserLibs
    - helper_lib.dll
  - UserData
    - <custom folders and files>
  - my_second_mod.dll
```
will resolve to the following installation:
```
# <profile>/
  - Mods
    - <Author-ModName>
      - Mods
        - my_first_mod.dll
      - Plugins
        - my_plugin.dll
      - UserLibs
        - helper_lib.dll
      - my_second_mod.dll
      - <required files>   
  - UserData
    - <Author-ModName>
      - <custom folders and files>
```


## Other mod loaders

* [GDWeave](https://github.com/NotNite/GDWeave/blob/main/MODS.md) (e.g. _WEBFISHING_)
* [ReturnOfModding](https://github.com/xiaoxiao921/ReturnOfModdingBase?tab=readme-ov-file#creating-mods) (e.g. _Hades II_ and _Risk of Rain Returns_)
* [Shimloader](https://pwmodding.wiki/docs/mod-publishing/packaging-your-mod) (e.g. _Palworld_ and _Panicore_)
