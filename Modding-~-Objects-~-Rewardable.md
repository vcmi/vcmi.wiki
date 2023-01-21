```js
{
  "baseObjectName" :{
    "name": "Object name",
    "handler": "configurable", //THE KEY PROPERTY: means that object has constomizable rewards
    "types" : {
      "objectName" : 
      {
        "name": "Object Name",
        "rmg" : {
          "value"    : 2500,
          "rarity"  : 25,
          "zoneLimit" : 1
        },
        
        // List of potential rewards
        "rewards" :
        [
          { 
            // Chance for reward to be selected. 
            // When map is loaded, game will roll a random number in range 1-100 and pick
            // all awards that have appear chance within selected number
            "appearChance": 
            {
              // (Advanced) rewards with different dice number will get different dice number
              // This allows (for example) choosing two rewards randomly, independent from each other
              // For H3 objects, this is generally not needed and this field can be omitted
              "dice": 1,

              // reward will be selected only if random roll value is greater or equal than this
              "min" : 33,
              
              // reward will be selected only if random roll value is lower than this
              "max" : 66
            },

            
            /// NOTE: unless stated othervice, all number below this point can be replaced with random values, e.g.
            /// "minLevel" : { "min" : 5, "max" : 10 }
            /// In this case, actual value for minLevel will be picked randomly 
            /// Keep in mind, that all randomization is performed on map load and will not change during the game

            
            // condition to get reward
            "limiter": 
            {
              // how many times this object can be visited before becoming empty (by player/hero/etc)
              // set to 0 or omit this value for unlimited visits
              "numOfGrants": 1 
              
              // on which day of week this reward should be granted. 1 = first day of the week, 7 = last day
              "dayOfWeek" : 0 
              
              // minimal hero level needed to receive this award
              "minLevel" : 1 
              
              // resources that player must have. Note that this will NOT remove resources.
              // If object should remove resources (e.g. pay for reward) this should be done separately as part of "reward"
              "resources" : { 
                "gold" : 1000
              }
              
              // minimal primary skill level. Unused values can be omitted
              "primary": { 
                "attack" : 10,
                "defence" : 5,
                "spellpower" : 2,
                "knowledge" : 2
              },
              
              // minimal level of secondary skills. 0 = none, 3 = expert
              "secondary": { 
                "diplomacy" : 1
              },
              
              // artifacts required, either equipped or in backpack
              "artifacts": ["art1"],
              
              // NOT IMPLEMENTED creatures required to be present in army
              "creatures": [ ] 
            },
            
            // message that will be shown if this is the only available award
            "message": "{Warehouse of Crystal}" 

            // rewards that will be granted to visiting hero
            
            // gives or takes resources (if amount is negative). 
            // Note that if you want player to "pay" for visiting object, make sure to use resources limiter
            // It is possible to take more resources than player currently has, in which case amount will be set to 0
            "resources": {
              "crystal" : 6,
              "gold" : -1000,
            }, 
            
            // experience to be granted (e.g. Chest)
            "gainedExp" : 1000, 
            
            // levels to be granted (e.g. Tree of Knowledge)
            "gainedLevels" : 1,
            
            // gives or takes mana
            "manaPoints": -10, 
            
            // (NOT IMPLEMENTED) if giving mana points puts hero above mana pool, any overflow will be multiplied by specified percentage
            "manaOverflowFactor" : 50,
            
            // sets hero mana level to specified percentage value, not restricted to mana pool limit
            // this parameter ignores current mana value and will always set it to computed value
            // so, value of 100 will always replenish mana (Magic Well) and 200 will work as Mana Vortex
            "manaPercentage": 200, 
            
            // gives or takes movement points
            "movePoints": 200,
            
            // sets hero movement points to specified value, not restricted to daily move points limit
            "movePercentage": 50,
            
            // gives primary skills
            "primary": {"attack" : 1},
            
            // gives secondary skills to hero. 
            // If player does not have this skill it will be added at specific level
            // If player already has specified skill it will be leveled up specified number of times
            "secondary": {
              "wisdom" : 1
            },
            
            // NOT IMPLEMENTED
            "bonus" : {
            },

            // grants artifacts
            "artifacts": [
              // Option 1 - by directly specifying an artifact
              "ribCage",
              {
                // Option 2 - by selecting any artefact that fits parameters
                
                // Artifact class. Possible values are "TREASURE", "MINOR", "MAJOR", "RELIC"
                "class" : "TREASURE",
                
                // Minimal value of an artifact
                "minValue" : 5000,
                // Maximal value of an artifact
                "maxValue" : 10000
              }
            ],
            
            // grants spells
            "spells": [
              // Option 1 - by directly specifying a spell
              "magicArrow",
              {
                // Option 2 - by selecting any spell that fits parameters
                
                // required spell level
                "level" : 1,
                
                // NOT IMPLEMENTED required spell school
                "school" : "fire",
              }
            ],
            
            // grants creatures
            "creatures" : [
              {
                // grants specific creature
                "creature" : "archer",
                // that will be upgraded with specific probability
                "upgradeChance" : 30,
                
                // amount of troops to grant
                "amount" : 20,
              }
            ],
            
            // If true, object will be removed after accepting this reward
            "removeObject" : true,
            
            // NOT IMPLEMENTED weight to select this reward in case of "selectRandom" mode
            "selectChance": 80 
          }
        ],
        
        // Message that will be shown if there are no applicable awards
        "onEmptyMessage": "",
        
        // Message that will be shown if there are multiple selectable awards to choose from
        "onSelectMessage" : "",
        
        // Message that will be shown if this object has been already visited before
        "onVisitedMessage" : "{Warehouse of Crystal}\r\n\r\nThe owner of the storage is apologising: 'I am sorry Milord, no crystal here. Please, return next week!'",
        
        // if true, then player can refuse from reward and don't select anything
        // Note that in this case object will not become "visited" and can still be revisited later
        "canRefuse": true,
        
        // object reset period. Note that period is counted from game start and not from hero visit
        // reset duration of 7 will always reset object on new week & duration of 28 will reset on new month
        // if field is not present or set to 0 object will never reset
        // Note that object reset will only clear up list of visitors and will not reroll rewards
        "resetDuration" : 7, 
        
        // determines who can revisit object before reset
        // "once",     - object can only be visited once. First visitor takes it all.
        // "hero",     - object can be visited if this hero has not visited it before
        // "player",   - object can be visited if this player has not visited it before
        // "bonus"     - object can be visited if hero no longer has bonus from this object (including any other object of the same type)
        // "unlimited" - no restriction on revisiting. Reset duration has no effect
        "visitMode" : "unlimited", 
        
        //determines way to select granted rewards if multiple options are available
        // "selectFirst",  - first reward which passes "limiter" will be granted to player
        // "selectPlayer", - player will be allowed to choose between rewards (e.g. treasure chest)
        // "selectRandom"  - (NOT IMPLEMENTED) - reward will be selected randomly
        "selectMode" : "selectFirst", "selectPlayer", "selectRandom"
        
        // Standard definition of object templates
        "templates" : 
        {
          "avwrhscr" : 
          {
            "animation" : "warehouses/avwrhscr", 
            "visitableFrom" : [ "---", "-++", "+++" ], 
            "mask" : ["VVV","VVV","VBA"]
          }          
        }
      },
```