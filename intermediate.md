# !!!!!Work in progress incomplete yet!!!!!
## Overview
- Make a game-object object react to a user input.
- Make simple operations like a counter.
- You will be able to understand node execution order. 
- Conditional nodes.
- The notion of delta time.


## Operations
We will start with a counter that count the number of frames.
- first add a var node. We will use this to store the current count.
- Then add an Add node. 
- Plug the Add node output into the cold input of the var node. And the output of the var into the cold input of the Add.

## Conditionals
add a conditional node.
The first attribute is the condition. There are four of them: ==, <=, >=, !=
The $ sign followed by a number represent the input that is checked. For example $1 refers to the first input $3 to the last.