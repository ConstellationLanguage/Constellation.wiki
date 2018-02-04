# !!!!!Work in progress incomplete yet!!!!!
## Overview
- Make a game-object object react to a user input.
- Make operations like a counter.
- You will be able to understand node execution order. 
- Conditional nodes.
- The notion of delta time.

## Setup
- Create a new scene, and add a cube gameobject (/Gameobject/3D/Cube).
- Add a ConstellationBehaviour component to the cube.
- Create a new Constellation. Call it intermediateExample. Hit Create.
- Add your script to the ConstellationBehaviour component.
- You are setted.

## Understand script Execution order.
- In constellation nodes are executed from top to bottom.
- To test that just add a word node and a print node. Enter in the attribute field "Word 1" and connect it to the print.
- Add an other word node, place it bellow the previous word, set the field to "Word 2" and connect it to the print node.
- Select your cube make sure your constellation editor is opened and hit play!
- You should see in the console

`Word 1`

`Word 2`

![alt text](https://static.wixstatic.com/media/cbe6c9_230efc2218f242bd9221dc0f60469003~mv2.png/v1/fill/w_600,h_518,al_c,usm_0.66_1.00_0.01/cbe6c9_230efc2218f242bd9221dc0f60469003~mv2.png)

- Stop playing.
- Now try to put the word 2 node on top of the word 1.
- You will see now that word 2 is printing before word 1. 

`Word 2`

`Word 1`

![alt text](https://static.wixstatic.com/media/cbe6c9_92983f1b2b3542ecb868f3bdbbe5c952~mv2.png/v1/fill/w_600,h_520,al_c,usm_0.66_1.00_0.01/cbe6c9_92983f1b2b3542ecb868f3bdbbe5c952~mv2.png)

## Operations: make a counter
We will start with a counter that count the number of frames.
- first add a var node. We will use this to store the current count. It will be used as a storage to keep in memory the current number of frames.
- Then add an Add node. 
- Plug the Add node output into the cold input of the var node. And the output of the var into the cold input of the Add.
- 

## Conditionals
- add a conditional node.
- The first attribute is the condition. There are four of them: `==`, `<=`, `>=`, `!=`
- The $ sign followed by a number represent the input that is checked. For example `$1` refers to the first input. `$3` refers to the last one.
- The then field can output a constant number or word. For example if you enter 1 in this field the node will output one when the condition is met. If you put $1 on this field it will output the first input of the if node.
- The else field work the same as the then field but output a value if the condition aren't met.
- I suggest you try click the question mark and see the examples attached. It some real time uses

