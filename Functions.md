Functions can be used instead of static values for multipliers and modifiers. 

Functions are read and evaluated in the same way for both. 

As I struggled to build my project with an existing equation parser, I instead built my own. It reads an equation as a string and parses it to identify values, variables, and operations. Multiple operations and variable types are supported. Parsed functions will follow traditional order of operations (PEMDAS) when evaluated. 

For now, the following operations are supported:
* addition (+)
* subtraction (-)
* multiplication (*)
* division (/)
* powers (^)
* sqrt() - square root
* exp() - exponential (e to the power of)
* abs() - absolute value

If more functions are required, please request them and let me know. Ultimately, if you intend on doing complicated functions, an SKSE plugin may be better suited. 

Functions also support the use of variables. Current variables that are recognized as options include:

*** skill** - the caster's skill level in the school associated with the casted spell
*** difficulty** - the difficulty of the casted spell
*** global variable** - a specified global variable

In addition to defining variables, you can (and should) define an alias for each variable. This allows the writing of your function to be more concise.

An example of a few multipliers utilizing a function is shown below in JSON formatting:

```
"Multipliers" : [
        //Multiplier 1
        {
            "parameter" : "time", //the parameter effected
            "valueType": "function",  //indicates that it is function instead of a static value
            "function":"a", //the function
            "variables":[
                {
                    "name":"a", //the variable name or alias
                    "source":"global", //the source of the variable
                    "definition":"testGlobal" //in the case of global variables, the editorID of the specific globalVariable
                }
            ],
            "conditions":[
              {
                "condition": "global",
                "conditionDetail":"testGlobal2",
                "operator":"==",
                "value": 19.0           
               }
            ],
            "conditionsOperator" : "and"
        },
        //Multiplier 2
        {
            "parameter" : "time",
            "valueType": "function", 
            "function":"exp(-1 * ((a-b)/100))", //this function has two variables
            "variables":[
                {
                    "name":"a",
                    "meaning":"skill"
                },
                {
                    "name":"b",
                    "meaning":"difficulty"
                }
            ],
            "conditions":[
              {
                "condition": "magicType",
                "operator":"==",
                "value": "Spell"           
               },
               {
                "condition": "difficulty",
                "operator":">=",
                "value": 15.0            
               }  
            ],
            "conditionsOperator" : "and"
        }
        
    ]
```
In the above example, two multipliers are defined. Both effect charge time. The first multiplier defines a function "a". `a` represents a global variable that is assigned to the global variable `testGlobal1`. This means that if the conditions are met, the charge time will be multiplied by the value of `testGlobal1`. 

The second multiplier defines a function "exp(-1 * ((a-b)/100))". `a` and `b` represent the caster's skill and the spell's difficulty respectively. 

With skill, difficulty, and global variables, I feel most situations are covered. If there is another value you'd like to be offered as a variable option, please let me know. 

