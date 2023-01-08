### Client commands are set of predefined commands that are supported by VCMI, but unlike cheats they perform utility actions that do not alter state of the gameplay.
As of release 1.1 and earlier, they work by typing them in console that is separated from game window on desktop versions of VCMI Client. Windows builds of VCMI run separate console window by default, on other platforms you can access it by running VCMI Client from command line.
### Available commands, with their arguments wrapped in <>:
#### Game Commands
* `die, fool` - quits game
* `save <filename>` - supposed to save game but apparently doesn't work
* `mp` - while on adventure map and hero is selected it shows current movement points, max movement points on land and on water
* `bonuses` - shows bonuses of currently selected adventure map object (from VCMI bonus system used in VCMI code and by modders)
#### Extract commands
* `convert txt` - saves game texts into json files
* `get config` - saves game objects data into json files
* `get scripts` - currently inactive due to scripting disabled for default builds - dumps lua script stuff into files
* `get txt` - saves game texts into .txt files matching original heroes 3 files
* `def2bmp <.def file name>` - extracts .def animation as BMP files
* `extract <relative file path>` - exports file into directory used by other extraction commands
#### AI commands
* `setBattleAI <ai name>` - changes battle AI used by neutral creatures to the one specified, persists through game quit
* `gosolo` - intended to work as in original H3 but broken - currently causes AI to take over until typed again
* `controlai <[red][blue][tan][green][orange][purple][teal][pink]>` - gives you control over specified AI. If none specified gives you control over all AI players
* `autoskip` - Toggles autoskip mode on and off. In this mode, player turns are automatically skipped and only AI moves. However, GUI is still present and allows to observe AI moves. After this option is activated, you need to end first turn manually. Press `[Shift]` before your turn starts to not skip it.
#### Settings
* `set <command> <on/off>` - sets special temporary settings that reset on game quit. Below some of the most notable commands:
* * `autoskip` - identical to `autoskip` option
* * `onlyAI` - allow to run without human player, all players will be default AI
* * `headless` - runs without GUI, implies `onlyAI`
* * `showGrid` - displays grid on adventure map
* * `showBlock` - shows blocked tiles on map. Requires image `data/blocked.png` present. (at the moment shows blocked tiles in fog of war as well)
* * `showVisit` - shows visitable tiles on map. Requires image `data/visitable.png` present. (at the moment shows visitable tiles in fog of war as well)
* * `hideSystemMessages` - suppress server messages in chat.
#### Developer Commands
* `crash` - force game crash. It is sometimes useful to generate memory dump file in certain situations, for example game freeze
* `gui` - developer command, displays tree view of currently present VCMI common GUI elements
* `activate <0/1/2>` - developer command with no current use, apparently broken long ago - supposed to activate game windows
* `redraw` - developer command - forces full graphical redraw
* `screen` - developer command - shows value of screenBuf variable, which prints "screen" when adventure map has current focus, "screen2" otherwise, and dumps values of both screen surfaces to .bmp files
* `unlock pim` - developer command - unlocks specific mutex known in vcmi code as "pim"
* `not dialog` - developer command - sets state indicating if dialog box is active to "no"
* `tell hs <hero ID> <artifact slot ID>` - developer command, works when called during gameplay, says what artifact is present on artifact slot with specified ID for hero with specified ID