# Introduction

VCMI has capabilities to change some UI elements in your mods beyond only replacing one image with another. Not all UI elements are possible to modify currently, but development team is expanding them.

Elements possible to modify are located in `config/widgets`.

# Tutorial

Let's take `extendedLobby` mod from `vcmi-extras` as an example for VCMI-1.4. [Example sources](https://github.com/vcmi-mods/vcmi-extras/tree/vcmi-1.4/Mods/extendedLobby)

This submod offers extended options while player creates new game.
For random map tab it defines UI to select RMG template, select map size bigger than XL, configure teams and roads.
For options tab it introduces UI for chess timers.

Mod has following structure
```
extendedLobby/
|- content/
|  |- sprites/
|  |  |- ... (all assets)
|  |- config/
|  |  |- widgets/
|  |  |  |- optionsTab.json
|  |  |  |- randomMapTab.json
|  |  |  |- randomMapTeamsWidget.json
|- mod.json
```



# Documentation