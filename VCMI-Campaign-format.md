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
- `"color"`