# Overview

Conditions allow the dynamic nature of the modifications to truly flourish. A wide variety of condition options are available and I plan to add more in the future.

When a condition is added to a modification, that modification will only take effect when the condition is met. Multiple conditions can be defined to allow for many, many different situations. 

Current condition options include:

* **Spell type** (spell vs staff vs scroll)
* **Casting type** (FF vs Concentration)
* **Caster** (player vs NPC or individual actor)
* **Casting slot** (left hand vs right hand)
* **Perk Ownership**
* **Keywords**
* **Spell School**
* **Specific Form (equipped spell)**
* **Skill Level**
* **Spell Difficulty**
* **Global Variable**
* **Is Dual Casting**
* **Is Sneaking**
* **Has Active Effect** - not fully tested

Conditions I plan to add in a near update:
* **Is Detected**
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
"value": "spell", "scroll", or "staff",
```
### Casting Type

```
"condition": "castType",
"operator": "==" or "!=",
"value": "FireForget" or "Concentration",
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

### Keyword

```
"condition": "keyword",
"operator": "==" or "!=",
"value": "insert specific keyword string",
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
"value": "insert specific perk editorID",
```

### Global Variable

```
"condition": "global",
"conditionDetail": "insert specific global variable editorID",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": "spell", "scroll", or "staff",
```
### Specific Form (equipped spell)

```
"condition": "form",
"operator": "==" or "!=", 
"value": "insert specific form editorID",
```

### Skill Level

```
"condition": "skill",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float,
```

### Spell Difficulty

```
"condition": "difficulty",
"operator": "==", "!=", "<", ">", "<=", or ">=",
"value": any valid float,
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
"operator": "==" or "!=",
"value": true or false,
```


