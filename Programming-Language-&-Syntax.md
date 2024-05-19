# Coding Syntax

## Undocumented learning

Many of these things can be learned from just looking at how the default elements are coded. Some of these though, are more complicated and aren't used in the default elements, so you can learn them from here!  
Be warned though, this language is hard, and requires ***strict syntax***, so always be careful. Hopefully the error messages are good enough that they help you understand it, but if you really need to, you can always look at the regex expression inside of src/elements.py:parse_behavior, so you know what to make your element script look like.

## Element Syntax

It starts with this:

`ELEMENT <id>
NAME <name>
COLOR <rgb color values separated by comma>`

### Behavior Syntax

This is the real hard part. The behavior syntax. A behavior line goes like this, **strictly**:

`BEHAVIOR IF (<coords>) <id-check> THEN <action>(<coords>) CHANCE <percent-chance-action>%`

The `<coords>` means strictly, `<x to add>,<y to add>`.  
The `<id-check>` means the id of the element you are trying to check if it is something.  
The `<action>` means the action you are going to do. List of actions below.  
The `<percent-chance-action>` means the chance in percent that the action is going to happen.  

#### List of Actions

Currently there is only one action. `SWAP`.  
It swaps places with another place on the grid.