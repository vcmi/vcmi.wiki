### Client commands are set of predefined commands that are supported by VCMI, but unlike cheats they perform utility actions that do not alter state of the gameplay.
As of release 1.1 and earlier, they work by typing them in console that is separated from game window on desktop versions of VCMI Client. Windows builds of VCMI run separate console window by default, on other platforms you can access it by running VCMI Client from command line.
### Available commands, with their arguments wrapped in <>:
* die, fool - quits game
* convert txt - saves game texts into json files
* get config - saves game objects data into json files
* crash - crashes game by doing very dumb thing in code
* get scripts - currently inactive due to scripting disabled for default builds - dumps lua script stuff into files
* get txt - saves game texts into .txt files matching original heroes 3 files
* mp - while on adventure map and hero is selected - shows current movement points, max movement points on land and on water
* bonuses - shows bonuses of currently selected adventure map object (from VCMI bonus system used in VCMI code and by modders)
* set <setting name> <on/off> - sets special temporary settings that reset on game quit. Most notable is "set showGrid on", others are fairly useless and mostly tied to command-line launch parameters, such as "headless", "autoSkip" etc.
* def2bmp <.def file name> - extracts .def animation as BMP files
* extract <relative file path> - exports file into directory used by other extraction commands
* setBattleAI <ai name> - changes battle AI used by neutral creatures to the one specified, persists through game quit
* autoskip - turn on/off autoskipping new turn (autopress end turn button for player on turn start)
* gosolo - intended to work as in original H3 but broken - currently causes AI to take over until typed again
* controlai <red/blue/tan/green/orange/purple/teal/pink (optional)> - gives you control over AI - all players if typed without argument, or specific player based on color
* save <filename> - supposed to save game but apparently doesn't work
* gui - developer command, displays tree view of currently present VCMI common GUI elements
* activate <0/1/2> - developer command with no current use, apparently broken long ago - supposed to activate game windows
* redraw - developer command - forces full graphical redraw
* screen - developer command - shows value of screenBuf variable, which prints "screen" when adventure map has current focus, "screen2" otherwise, and dumps values of both screen surfaces to .bmp files
* unlock pim - developer command - unlocks specific mutex known in vcmi code as "pim"
* not dialog - developer command - sets state indicating if dialog box is active to "no"
* tell hs <hero ID - for example 81 = Arlach from Dungeon> <artifact slot ID> - developer command, works when called during gameplay, says what artifact is present on artifact slot with specific ID for hero