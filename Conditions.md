# Overview

Conditions allow the dynamic nature of the modifications to truly flourish. A wide variety of condition options are available and I plan to add more in the future.

When a condition is added to a modification, that modification will only take effect when the condition is met. Multiple conditions can be defined to allow for many, many different situations. 

Current condition options include:

* **Spell type** (spell vs staff vs scroll)
* **Casting type** (FF vs Concentration)
* **Caster** (player vs NPC or individual actor)
* **Casting slot** (left hand vs right hand)
* **Perk Ownership**
* **Keywords** (currently only keywords on the spell, not magic effects)
* **Targeting Actor** (if currently aimed at an actor)
* **Targeting Ref** (if currently aimed at a particular ref, meant for specific NPCs)
* **Location** (BGSLocation)
* **Key Pressed** (key pressed while casting spell)
* **Spell School**
* **Specific Form (equipped spell)**
* **Skill Level**
* **Spell Difficulty** (novice is 0, apprentice is 25, adept is 50, expert is 75, master is 100)
* **Light Level** (Scales from 0 to 255. May depend on your mods. In vanilla, outside during the day is >200. Nighttime with a clear sky is ~130)
* **Global Variable**
* **Is Dual Casting**
* **Is Sneaking**
* **Has Active Effect** (Checks if casting actor has a given active effect)
* **Has Active Effect With Keyword** (Check if casting actor has an active effect with the given keyword)

Conditions I plan to add in a near update:
* **Is Detected** - this has proven challenging
* **Is Ritual**


Current operators include:
* **== - equals to**
* **< - less than**
* **> - greater than**
* **<= - greater than or equals to**
* **>= - less than or equals to**
* **!= - not equal to**

For numerical conditions (skill level, difficulty, global variable) all operators are valid.

For categorical conditions (spell type, casting type, etc.), only == and != are valid operators.

A `conditionalOperator` can also be defined when using multiple conditions. By default, this is `and`. If the conditionalOperator is `and`, all conditions must be met for the modification to take effect. If the `conditionalOperator` is `or`, only one condition must be met for the modification to take effect. 

Each condition object is structured as follows:
* **condition type**
* **conditionDetail** (optional; needed for certain conditions)
* **operator**
* **value**

Each condition object must be within an condition array named "conditions".

In JSON formatting, this looks as follows:

```
   ...
          "conditions":[
              {
                "condition": "magicType",
                "operator":"==",
                "value": "Spell"           
               },
               {
                "condition": "difficulty",
                "operator":"<",
                "value": 15.0           
               }  
            ],
         "conditionsOperator" : "and"
   ...
```
By mixing and matching multiple condition types, you can create almost any situation that you may want to alter a spell parameter.

Of course, if you want to make really complex conditions, an SKSE plugin may ultimately be better. 

# Condition Types - Valid Inputs

### Spell Type

```
"condition": "magicType",
"operator": "==" or "!=",
"value": "spell", "scroll", or "staff"
```
### Casting Type

```
"condition": "castType",
"operator": "==" or "!=",
"value": "FireForget" or "Concentration"
```

### School

```
"condition": "school",
"operator": "==" or "!=",
"value": "alteration", "conjuration", "destruction", "illusion", or "restoration",
```

### Caster

```
"condition": "caster",
"operator": "==" or "!=",
"value": "player" or "insert specific editorID",
```

### Keyword (note, this only supports keywords on the spell currently, not magic effects)

```
"condition": "keyword",
"operator": "==" or "!=",
"value": "insert specific keyword string"
```

### Casting Slot

```
"condition": "hand",
"operator": "==" or "!=",
"value": "left" or "right"
```

### Perk Ownership

```
"condition": "perk",
"operator": "==" or "!=",
"value": "insert specific perk editorID"
```

### Global Variable

```
"condition": "global",
"conditionDetail": "insert specific global variable editorID",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float
```

### Location

```
"condition": "location",
"conditionDetail": "insert specific location editorID", //note, this should be of type BGSLocation (Location in xedit)
"operator": "==", "!=", 
"value": true or false
```

### Targeting Actor

```
"condition": "targetingActor",
"operator": "==", "!=", 
"value": true or false
```

### Targeting Actor

```
"condition": "targetingRef",
"conditionDetail": "insert specific ref editorID",
"operator": "==", "!=", 
"value": true or false
```

### Key Pressed

```
"condition": "keyPress",
"operator": "==", //operator doesn't actually matter here 
"value": a valid dxscan code (type int)
```

### Specific Form (equipped spell)

```
"condition": "form",
"operator": "==" or "!=", 
"value": "insert specific form editorID"
```

### Skill Level

```
"condition": "skill",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float
```

### Spell Difficulty

```
"condition": "difficulty",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float
```
### Light Level (experimental)

```
"condition": "lightLevel",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float //note, light level is always a value between 0 and 255
```

### Actor Value / Actor Value Percent (currently supports magicka, stamina, or health)

```
"condition": "magicka" or "magickaPercent" ...,
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float //note, percentages consider the % not decimal i.e. 0.75 is 75 (as in 75%) calculated as 100 * current actor value / actor value total
```

### Is Sneaking

```
"condition": "isSneaking",
"operator": "==" or "!=",
"value": true or false,
```

### Is Dual Casting

```
"condition": "isDualCasting",
"operator": "==" or "!=",
"value": true or false,
```

### Caster Has Active Effect

```
"condition": "casterHasEffect",
"conditionDetail": "insert specific effect editorID",
"operator": "==" or "!=",
"value": true or false,
```

### Caster Has Active Effect With Keyword

```
"condition": "casterHasEffectWithKeyword",
"conditionDetail": "insert specific keyword EditorID",
"operator": "==" or "!=",
"value": true or false,
```


