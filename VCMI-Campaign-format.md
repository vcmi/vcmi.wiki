# Introduction

Starting from version 1.3, VCMI supports its own campaign format.
Campaigns shall have *.vcmp file extensions, but can be open with any text editor and represented by json.

Basic structure of this file is here, each section is described in details below
```js
{
    "version" : 1, //see compatibility table

    <header properties>

    "scenarios" : [
        {
            //scenario 1
            <scenario properties>
        },
        {
            //scenario 2
            <scenario properties>
        }
    ]
}
```

# Header properties

In header are parameters describing campaign properties
```js
    ...
    "campaignId": 2,
    "name": "Campaign name",
    "description": "Campaign description",
    "allowDifficultySelection": true, 
```

- `"campaignId"` id of campaign region settings. Campaign regions are listed and described in file `campaign_regions.json`, so campaignId is an index of element from this document. See section campaign regions for more information
- `"name"` is a human readable title of campaign
- `"description"` is a human readable description of campaign
- `"allowDifficultySelection"` is a boolean field (`true`/`false`) which allows or disallows to choose difficulty before scenario start

# Scenario description

Scenario description looks like follow:
```js
{
    "map": "maps/SomeMap",
    "preconditions": [],
    "color": 0,
    "difficulty": 2,
    "regionText": "",
    "prolog": {},
    "epilog": {},
    "heroKeeps": [],
    "keepCreatures": [],
    "startOptions": "",
    "playerColor": 0,
    "bonuses": [ <see bonus description> ]
}
```

- `"map"` map name without extension but with relative path. Both *.h3m and *.vmap maps are supported
- `"preconditions"` enumerate scenarios indexes which must be completed to unlock this scenario. For example, if you want to make sequential missions, you should specify `"preconditions": []` for first scenario, but for second scenario it should be `"preconditions": [0]` and for third `"preconditions": [0, 1]`. But you can allow non-linear conquering using this parameter
- `"color"` defines color id for the region. Possible values are `0: red, 1: blue, tan: 2, green: 3, orange: 4, purple: 5, teal: 6, pink: 7`
- `"difficulty"` sets initial difficulty for this scenario. If `"allowDifficultySelection"`is defined for campaign, difficulty may be changed by player. Possible values are `0: pawn, 1: knight, 2: rook, 3: queen, 4: king`
- `"regionText"` is a text which will be shown if player holds right button over region
- `"prolog"`/`"epilog"` optional, defines prolog/epilog for scenario. See prolog/epilog section for more information
- `"heroKeeps"` defines what hero will carry to the next scenario. Can be specified one or several attributes from list `"experience", "primarySkill", "secondarySkill", "spells", "artifacts"`
- `"keepCreatures"` array of creature types which hero will carry to the next scenario. Game identifiers are used to specify creature type.
- `"startOptions"` defines what type of bonuses player may have. Possible values are `"none", "bonus", "crossover", "hero"`
  - `none`: player starts scenario without bonuses
  - `bonus`: player chooses one of the predefined bonuses
  - `crossover`: player will start with hero from previous scenario
  - `hero` : player will start scenario with specified hero
- `"playerColor"` defines color id of flag which player will play for. Possible values are `0: red, 1: blue, tan: 2, green: 3, orange: 4, purple: 5, teal: 6, pink: 7`
- "bonuses" array of possible bonus objects, format depends on `"startOptions"` parameter

## Prolog/Epilog

Prolog and epilog properties are optional
```js
{
    "video": 2, //video id to show, defined as row from file CmpMovie.txt
    "music": 4, //music id to play, defined as row from file CmpMusic.txt
    "text": "some long text" //text to be shown
}
```

## Start options and bonuses

### None

If `startOptions` is `none`, `bonuses` field will be ignored

### Bonus

If `startOptions` is `none`, bonus format may vary depending on its type.

```js
{
    "what": "",

    <attributes>
},
```

- `"what"` field defines bonus type. Possible values are: `spell, creature, building, artifact, scroll, primarySkill, secondarySkill, resource`
  - `"spell"` has following attributes (fields):
  - `"creature"` has following attributes (fields):
  - `"building"` has following attributes (fields):
  - `"artifact"` has following attributes (fields):
  - `"scroll"` has following attributes (fields):
  - `"primarySkill"` has following attributes (fields):
  - `"primarySkill"` has following attributes (fields):


## Regions description

## Compatibility table
| Version | Min VCMI | Max VCMI | Description |
|---------|----------|----------|-------------|
| 1       | 1.3      |          | Initial release |