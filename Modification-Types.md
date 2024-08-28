This page will discuss the different spell properties that can be modified with DMMF. This will be updated as additional functionality is added to the mod.

Currently the following parameters can be modified:
* Charge Time*
* Spell Cost*
* Spell Magnitude*
* Casting Resource
* Magic Item (the spell cast)

*These modifications take the form of [overrides](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Modification-Types#overrides), [multipliers](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Modification-Types#multipliers), and [modifiers](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Modification-Types#modifiers) **

**A modifier refers to adding some value to a numerical parameter, a modification describes an overall change to a spell

# Overrides

Overrides, as their name suggest, allow authors to _override_ a numerical spell property with a new value. 

In addition to setting an override value, it can be set to be excluded. If excluded, no other sources can modify the value. For example, if you set the charge time of the flames spell to be 0.5 seconds, if excluded, the charge time will always be 0.5 seconds regardless of if another mod adds a multiplier or modifier. 

Note: For a given casting instance, only one override will be active at a time. If multiple overrides may be valid for that particular cast, the last one to be evaluated is the one used. 

The structure of an override is as follows:
* **parameter** - the parameter to be overridden
* **value** - the new value set
* **exclusion** - whether or not the parameter can be further modified
* **conditions** - a list of conditions for when the override should be used
* **condition operator** - logical operator to be used when evaluating multiple conditions

In json formatting, this looks like:
```
"Overrides":[
	{
		"parameter": "time",
                "value": 1.0, //the value must be a float (must have a decimal point)
                "excluded": false, //if this is omitted, it will default to false
		"conditions":[
                  {
                    "condition": "school",
                    "operator":"==",
                    "value": "Conjuration"           
                  }
                ],
                "conditionsOperator": "and" //if this is omitted, it will default to "and"
	}
]
```
Note that each override object must be within an array named "Overrides". The same is true for all other object types (multipliers must be in an array "Multipliers" and so on)

# Multipliers

Multipliers are once again self-explanatory. Multipliers multiply the target parameter by their value. Multipliers (and modifiers) additionally have the ability to utilize functions rather than just static values. [Functions](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Functions) are covered in more detail later.

For a given cast instance, any number of multipliers may be applied. If 3 multipliers meet their conditions, all 3 will be applied to the parameter and the parameter will be the result of their cumulative product. 

The structure of a multiplier is as follows:
* **parameter** - the parameter to be multiplied
* **valueType** - whether the value is a static float or a function
* **value** - if valueType is float, this is the value that the parameter is multiplied by
* **function** - if valueType is a function, this is the function that will be evaluated. The parameter will be multiplied by its result.
* **conditions** - a list of conditions for when the multiplier should be used
* **condition operator** - logical operator to be used when evaluating multiple conditions

An example of a multiplier with a static multiplier in json format can be seen below:
```
"Multipliers":[
         {
            "parameter" : "time",
            "valueType": "float", 
            "value": 2.0,
            "conditions":[
              {
                "condition": "magicType",
                "operator":"==",
                "value": "Spell"           
               },
               {
                "condition": "difficulty",
                "operator":">=",
                "value": 50.0            
               }  
            ],
            "conditionsOperator" : "and"
        }
]
```
In this example, the charge time of all spells (excludes scrolls and staves) will be multiplied by 2 if their difficulty is Adept or harder. This multiplier has two conditions that must both be true for it to take effect. Again, be sure that your value is a float. If you instead use an integer, the value will not be properly read by the plugin. 

[Conditions](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Conditions) are discussed in greater detail later.

# Modifiers

Modifiers are identical to multipliers in their structure and function. The only difference is that the modifier value is _added_ to the parameter instead of being multiplied. 

The structure and formatting is the same as multipliers except that modifier objects must be within an array named "Modifiers".

An example of the JSON formatting is shown below:
```
"Modifiers":[
         {
            "parameter" : "cost",
            "valueType": "float", 
            "value": 25.0,
            "conditions":[
               {
                "condition": "caster",
                "operator": "!=",
                "value": "player"            
               }  
            ],
            "conditionsOperator" : "and"
        }
]
```
In this example, the spell cost for all NPCs (if the caster is _not_ the player) is increased by 25. 

These modification types - overrides, multipliers, and modifiers - are used for all of the numerical properties (currently charge time, cost, and magnitude). 

# Resources

If you would like to change the resource used for casting, a resource object should be made. These resource objects should be in an array named "Resources". 

Resources have the following structure:
* **resource** - the resource to be used instead
* **conditions** - the conditions that must be met for the resource to be replaced
* **conditionsOperator** - the logical operator used when multiple conditions are defined

In JSON formatting, it looks as follows:

```
"Resources":[
	{
		"resource": "health",
		"conditions":[
              {
                "condition": "school",
                "operator":"==",
                "value": "Conjuration"           
              }
            ]
	}
]
```
In this example, all conjuration spells will utilize health instead of magicka. As of now, these changes only take effect if the original spell utilized magicka to begin with. Staves and scrolls are excluded by default. In a future update, I will look into adding the ability to change staves and weapon enchantments to utilize other resources instead of their charge.

For now, the valid resources you can specify are **health**, **magicka**, and **stamina**. 

# Replacement Spell

The final parameter that can currently be modified is the magic item itself. This is the actual spell that is cast. 

By utilizing the config file, the actual spell cast can be replaced with an other existing spell. If utilizing an SKSE plugin, you could actually create a brand new spell not defined in any esp file and replace the current spell with it. 

The structure of a replacement spell is much like that of the resources. 

* **replacement** - the editor ID of the new spell
* **conditions**
* **conditionsOperator**

Like before, a spell replacement object must be within an array named "Replacements".

In JSON format it looks as follows:
```
"Resources":[
	{
		"replacement": "Frostbite",
		"conditions":[
                {
                  "condition": "form",
                  "operator":"==",
                  "value": "Flames"           
               }
              ]
	}
]
```
In this example, if the currently casted spell is Flames, Frostbite will actually be cast instead. 

For now, the replacement spell must be provided as an editorID. As a result PO3 tweaks is required. In the future, I may support formIDs as well.

Please continue on to learn more specifics about [conditions](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Conditions) and [functions](https://github.com/kcmatthe/Dynamic-Magic-Modification-Framework/wiki/Functions), respectively. 

