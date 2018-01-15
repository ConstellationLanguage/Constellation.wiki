# !!!!!Work in progress incomplete yet!!!!!
## Overview
- Make a game-object object react to a user input.
- Make simple operations like a counter.
- You will be able to understand node execution order. 
- Conditional nodes.
- The notion of delta time.

## Setup
- Create a new scene, and add a new cube (/Gameobject/3D/Cube).
- Add a Constellation component to the cube.
- Create a new Constellation. Call it intermediateExample. Hit Create.

## Execution order.
- In constellation node are executed from top to bottom.
- To test that just add a word node and a print node. Enter in the attribute field "Word 01" and connect it to the print.
- Add an other word node, place it bellow the previous word, set the field to "Word 2" and connect it to the print node.
- Add a Constellation 

## Operations
We will start with a counter that count the number of frames.
- first add a var node. We will use this to store the current count.
- Then add an Add node. 
- Plug the Add node output into the cold input of the var node. And the output of the var into the cold input of the Add.

## Conditionals
add a conditional node.
The first attribute is the condition. There are four of them: ==, <=, >=, !=
The $ sign followed by a number represent the input that is checked. For example $1 refers to the first input $3 to the last.