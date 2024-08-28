This page will discuss the different spell properties that can be modified with DMMF. This will be updated as additional functionality is added to the mod.

Currently the following parameters can be modified:
* Charge Time*
* Spell Cost*
* Spell Magnitude*
* Casting Resource
* Magic Item (the spell cast)

*These modifications take the form of overrides, multipliers, and modifiers **

**A modifier refers to adding some value to a numerical parameter, a modification describes an overall change to a spell

# Overrides

Overrides, as their name suggest, allow authors to _override_ a numerical spell property with a new value. 

In addition to setting an override value, it can be set to be excluded. If excluded, no other sources can modify the value. For example, if you set the charge time of the flames spell to be 0.5 seconds, if excluded, the charge time will always be 0.5 seconds regardless of if another mod adds a multiplier or modifier. 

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
		"parameter": "chargeTime",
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
```