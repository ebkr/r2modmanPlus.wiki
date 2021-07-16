**Note:** The required files in a Thunderstore package are: 
 - A README.md
 - An icon.png
 - A manifest.json

# I only have one DLL file alongside the required files (and it can go in plugins)
You can structure your package however you'd like, have fun!

# I have multiple files alongside the required files

## I don't need to keep any folder structure (all my files can go in plugins and there are no sub-folders)
If you don't require any specific structure then you can define the structure however you'd like.

The default behaviour of r2modman is to unpack every file (no directories) to the root of the mod's plugin folder.

As an example:

**_MyPackage.zip_**
```
icon.png
readme.md
manifest.json
files/
  plugin.dll
  textures/
    texture.png
```
will extract to the following:
```
BepInEx/
  plugins/
    <Author-ModName>/
      plugin.dll
      texture.png
```

## I need to keep a folder structure when things are placed
In order to keep the structure of your package when installing mods you'll need to follow the BepInEx folder convention. _You do not however need a folder called BepInEx_.

If you have a folder in your package that is called `plugins` then the contents of the `plugins` folder will resolve to: `/BepInEx/plugins/<Author-ModName>/` directly.

The supported folder overrides are:
- plugins
- patchers
- core
- monomod
- config
- SlimVML
  - Specifically for Valheim mods using SlimVML rather than BepInEx.
- Sideloader
  - Intended for H3VR.

An example can be seen below:

**_MyPackage.zip_**
```
icon.png
readme.md
manifest.json
files/
  plugins/
    plugin.dll
    textures/
      texture.png
  patchers/
    patcher.dll
```
will extract to the following:
```
BepInEx/
  plugins/
    <Author-ModName>/
      plugin.dll
      textures/
        texture.png
  patchers/
    <Author-ModName>/
      patcher.dll
```

**Note:** Only the matching folder closest to the top is considered. `/folder/patchers/plugins` will place the appropriate files under `/BepInEx/patchers/<Author-ModName>/plugins`