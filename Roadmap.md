## Game engine features
- [Support remaining H3 features](https://github.com/vcmi/vcmi/labels/h3feature)
- GUI update to replace sdl1 stuff with SDL2 and potentially introduce shaders support and GPU acceleration

## Mobile Platforms
- [Adopt interface to touchscreen devices](https://github.com/vcmi/vcmi/labels/touchscreen)
- Closer and frequent integration with distributing platforms (google store, altstore, ideally appstore)
- Port VCMI launcher to Android

## [Online Mode](https://github.com/vcmi/vcmi/labels/multiplayer)
- [Speeding up](https://github.com/vcmi/vcmi/issues/1133)
- [Async multiplayer](https://github.com/vcmi/vcmi/issues/1220)
- Better user experience
  - [#1170](https://github.com/vcmi/vcmi/issues/1170)
  - [#1171](https://github.com/vcmi/vcmi/issues/1171)
- [Replay opponent turn](https://github.com/vcmi/vcmi/issues/818)
- Timer

## Hota/HDMod features
- [Quick battle](https://github.com/vcmi/vcmi/pull/1108)
- Simultaneous turns
- [Support Hota map format](https://github.com/vcmi/vcmi/issues/1259)

## Modding System
- Improve flexibility for configurable objects (ideally all standard objects shall be configurable), 
- [Sod as mod](https://github.com/vcmi/vcmi/milestone/3)
- [Map editor](https://github.com/vcmi/vcmi/labels/editor)
- Implement other modding tools
  - Resource viewer embedded into map editor
  - Campaign editor
  - RMG template editor
- Fundaments for scripting support is made, the scripting features just need to be gradually implemented
- Some missing WoG features like reviving commanders for money

## AI
- [Battle AI](https://github.com/vcmi/vcmi/labels/battleai)
  - Tactics ability
  - Utilize more spells
  - Proper moment for retreat/surrender
  - Use some battle tricks (surround shooters, etc)
- [Adventure AI](https://github.com/vcmi/vcmi/issues?q=is%3Aopen+is%3Aissue+label%3Anullkillerai)

## Easy of development
- Automatic test system
  - Run unit tests on GitHub actions - implement resources stub for it
- Automatic data installation
  - Installation wizard from launcher which copies necessary resources automatically
- Better documentation for code and for dodders

## Exclusive Content
- High quality mods at scale of add-ons, which should contain
  - New content (factions, units, spells, terrains whatever), 
  - Unique scenarios, campaigns, story
  - New game mechanics (random idea - add level above ground “sky” with “skyboat” transport)

## Community
- marketing and finding manpower - linux & open source enthusiast communities could be good start to find h3 fan devs