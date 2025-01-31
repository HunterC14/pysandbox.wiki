# Coding Syntax

## Undocumented learning

Many of these things can be learned from just looking at how the default elements are coded. Some of these though, are more complicated and aren't used in the default elements, so you can learn them from here!  
Be warned though, this language is hard, and requires ***strict syntax***, so always be careful. Hopefully the error messages are good enough that they help you understand it, but if you really need to, you can always look at the regex expression inside of src/elements.py:parse_behavior, so you know what to make your element script look like.

## Element Syntax

It starts with this:

`ELEMENT <id>`  
`NAME <name>`  
`COLOR <rgb color values separated by comma>`  

### Behavior Syntax

This is the real hard part. The behavior syntax. A behavior line goes like this, ***strictly***:

`BEHAVIOR <if condition> THEN <action>(<coords>) CHANCE <percent-chance-action>% AS <element> SKIP [<skips>]`
`<if condition>` can be `IF (<coords>) <id-check>`, `IFDATA EXTRA KEY:<k1> <operation> <k2>`, or simply `DO`.
The `<coords>` means strictly, `<x to add>,<y to add>`.  
The `<id-check>` means the id of the element you are trying to check if it is something.  
The `<k1>` means the first key of the extra data.
The `<k2>` means the second key of the extra data.
The `<operation>` is the boolean operation to apply. This can be `=`, `>`, `<`, `>=`, or `<=`.

The `<action>` means the action you are going to do. List of actions below.  
The `<percent-chance-action>` means the chance in percent that the action is going to happen.  
The `<element>` means the element you want to pretend to be.  
The `<skips>` means the relative commands to that to skip.  

#### List of Actions

Currently there are only two actions.  
`SWAP`, and `COPY`.  
`SWAP` swaps places with another place on the grid.  
`COPY` copies yourself to another place on the grid.  

### Data Syntax

There is another form of behavior, data management!  
A data management line goes like this:

`BEHAVIOR DATA <key> <key-values>`

The `<key>` means the thing you will change. Currently, it can be either `ORDERED` or `EXTRA`.  
If it is `ORDERED`, then you can write for `<key-values>` a 0 or a 1. If it is a 0, then that will make the entire part of the script that hasn't been run yet _unordered_. If it is a 1, then it will make the entire script _ordered_.  
If the key is `EXTRA`, then it will set an extra data key. the `<key-values>` can be one of these things: `KEY: <data-key> VAL: <data-value>`, `KEY: <data-key> MOVETO <k2>`, `KEY: <data-key> OPERATION <op> K2 <k2>`.  
The `<data-key>` means, the key that the value will be set to.  
The `<data-value>` means the value that will be put at the key.  
`<k2>` means the second data extra key.
`<op>` means the operation to apply. This can be one of these: `=`,`+`,`-`,`x`,`/`,`%`,`^`.
If it is unclear, / means division, % means mod, and ^ means exponentiation.