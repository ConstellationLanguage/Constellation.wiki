# What will I learn?
- Basic operations and patterns (condition, make a counter...).
- A character reacting to an user input

# Setup
- Create a new scene, and add a cube gameobject (/Gameobject/3D/Cube).
- Add a ConstellationBehaviour component to the cube.
- Create a new Constellation. Give it a cool name.
- Add your script to the ConstellationBehaviour component.
- You are setted!

# Basic patterns

## Add pattern

![alt text](https://static.wixstatic.com/media/cbe6c9_b28307cdf7ab405d8abeae0462d28355~mv2.png/v1/fill/w_600,h_282,al_c,usm_0.66_1.00_0.01/cbe6c9_b28307cdf7ab405d8abeae0462d28355~mv2.png)

### What's happening?
1. Store the value to add and push it on Update.
2. Store the current count.
3. Add the current count to the incremental value.

### When could I use it?
1. To store a character life. In this example the S key simulate an event that make the character loose some life.
![alt text](https://static.wixstatic.com/media/cbe6c9_fc6bbd6675c5469990c53af0203e3a60~mv2.png/v1/fill/w_602,h_312,al_c,usm_0.66_1.00_0.01/cbe6c9_fc6bbd6675c5469990c53af0203e3a60~mv2.png)
2. Moving a character. 
![alt text](https://static.wixstatic.com/media/cbe6c9_f7b1ebf4b3a946559aaefc6f418dbe80~mv2.png/v1/fill/w_600,h_216,al_c,usm_0.66_1.00_0.01/cbe6c9_f7b1ebf4b3a946559aaefc6f418dbe80~mv2.png)

## Condition
![alt text](https://static.wixstatic.com/media/cbe6c9_d8d692ce97b646f0b33094518e6f0caf~mv2.png/v1/fill/w_600,h_246,al_c,usm_0.66_1.00_0.01/cbe6c9_d8d692ce97b646f0b33094518e6f0caf~mv2.png)
- Condition node works like a if in programming.

### attributes
- The first attribute is the condition. There are 6 of them: `==`, `<=`, `>=`, `!=`, `<`, `>`
- The $ sign followed by a number represent the input that is checked. For example `$1` refers to the first input. `$3` refers to the last one.
- The then field can output a constant number or word. For example if you enter 1 in this field the node will output one when the condition is met. If you put $1 on this field it will output the first input of the if node.
- The else field work the same as the then field but output a value if the condition aren't met.

### inputs
1. $1.
2. $2.
3. $3.

### outputs.
1. Output a variable when condition is met.
2. Output variable when condition is not met.
3. Always output a variable.

# Character movement.
## Move your character with W,A,S,D
![alt text](https://static.wixstatic.com/media/cbe6c9_007a91598f1e4ac5abd13ca08bc70887~mv2.png/v1/fill/w_600,h_252,al_c,usm_0.66_1.00_0.01/cbe6c9_007a91598f1e4ac5abd13ca08bc70887~mv2.png)
1. Character controller node will add the Unity CharacterController component on the gameobject on which the constellation is attached to.
2. You need to use Delta times if your framerate is not constant.
Keep in mind there is a lot of different ways to achieve this. You could also use a transform or rigid body node depending on what kind of movement you need.

## Make it look at your mouse position
![alt text](https://static.wixstatic.com/media/cbe6c9_0ed6498714924de0af573319e841fdca~mv2.png/v1/fill/w_1034,h_250,al_c/cbe6c9_0ed6498714924de0af573319e841fdca~mv2.png)
1. The camera ray node needs a 2d position relative to your screen. It outputs an an array of 3 floats (x,y,z).
2. The LookAtPosition node needs the position of the GameObject and the position of where it should look at. When the warm input is triggered it outputs a target rotation.
3. At the end you split the target rotation to get only the Y axis of the target rotation.
An extra step could be to smooth over time this value so your character does not rotate in one frame.

# Practice
- Make a script so the camera look at your moving character.

Hint you will need an object attribute node to track your character.

