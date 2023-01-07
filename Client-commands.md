### Client commands are set of predefined commands that are supported by VCMI, but unline cheats they perform utility actions that do not alter state of the gameplay.
As of release 1.1 and earlier, they work by typing them in console that is separated from game window on desktop versions of VCMI Client. Windows builds of VCMI run separate console window by default, on other platforms you can access it by running VCMI Client from command line.
### Available commands, with their arguments wrapped in <>:
* die, fool - quits game
* activate <0/1/2> - developer command with no current use, apparently broken long ago - supposed to activate game windows
* redraw - developer command - forces full graphical redraw
* screen - developer command - shows value of screenBuf variable, which prints "screen" when adventure map has current focus, "screen2" otherwise, and dumps values of both screen surfaces to .bmp files
* save <filename> - supposed to save game but apparently doesn't work
* convert txt - saves game texts into json files
* get config - saves game objects data into json files
* crash - crashes game by doing very dumb thing in code
* get scripts - currently inactive due to scripting disabled for default builds - dumps lua script stuff into files
* get txt - saves game texts into .txt files matching original heroes 3 files
* mp - while on adventure map and hero is selected - shows current movement points, max movement points on land and on water
* bonuses - shows bonuses of currently selected adventure map object (from VCMI bonus system used in VCMI code and by modders)
* not dialog - developer command - sets state indicating if dialog box is active to "no"
* gui - TODO
* tell - TODO
* set - TODO
* unlock - TODO
* def2bmp - TODO
* extract - TODO
* setBattleAI - TODO
* autoskip - TODO
* gosolo - TODO
* controlAI - TODO