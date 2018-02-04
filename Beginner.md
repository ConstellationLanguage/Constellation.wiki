# Beginner

If you are not familiar at all with unity I suggest you start with the interface [tutorials](https://unity3d.com/learn/tutorials/topics/interface-essentials) first (Less than an hour). I assume that you are at least familiar with it. 

## Overview

### What will I learn?
- How to setup constellation.
- The basics of the interface.
- How to use live editing
- How nodes works.
- How to see nodes help.
- Understanding script execution order

### What do I need?
- You need the latest version of [unity](https://unity3d.com/get-unity/download)
- When your unity is installed, you can Download or clone the repo.
- Open the project with unity 2017.3.
- Open the constellation Window (Constellation/editor).

## The interface

### The editor
![alt text](https://static.wixstatic.com/media/cbe6c9_88e6cc8d9fde4f9099d8d5f6402861c1~mv2.png/v1/fill/w_767,h_413,al_c,usm_0.66_1.00_0.01/cbe6c9_88e6cc8d9fde4f9099d8d5f6402861c1~mv2.png)
- Constellation tab:  Currently open constellation
- Node selection panel: The node list. Click one in the list to add it
- Node editor: Where you edit your scripts

### Assigning your script to a GameObject
![alt text](https://static.wixstatic.com/media/cbe6c9_c26b21b554884010ba84d41388d00526~mv2.png/v1/fill/w_267,h_75,al_c/cbe6c9_c26b21b554884010ba84d41388d00526~mv2.png)
- Add a Constellation behaviour component to your GameObject
- Add your Constellation script the script field.

### Live profiling
- Open the flappy bird example scene.
- Make sure you have the constellation editor opened (Window/Constellation editor).
![alt text](https://static.wixstatic.com/media/cbe6c9_ca78219d477d44998dd55d91d0ae68c2~mv2.png/v1/fill/w_920,h_475,al_c,usm_0.66_1.00_0.01/cbe6c9_ca78219d477d44998dd55d91d0ae68c2~mv2.png)
- Hit play.
- Click on the gameobject you want to profile (in this case I suggest selecting Pref_Bird).
- You should see live the bird values.

### Integrated documentation
![alt text](https://static.wixstatic.com/media/cbe6c9_4ae26c3bbdc34eb28a202d41c1a149f2~mv2.png/v1/crop/x_0,y_15,w_901,h_339/fill/w_932,h_354,al_c,lg_1/cbe6c9_4ae26c3bbdc34eb28a202d41c1a149f2~mv2.png)
- Click on the question mark on a node to get more informations about it and examples.

## Scripting principles

### Anatomy of a node
![alt text](https://static.wixstatic.com/media/cbe6c9_908c53aaea714a2e8c80f5515578e157~mv2.png/v1/fill/w_600,h_233,al_c,usm_0.66_1.00_0.01/cbe6c9_908c53aaea714a2e8c80f5515578e157~mv2.png)
- Inputs set variables in the node.
- Outputs are the result.
- A Variable is either a number, a string, an array, an object, or a list of variable (Very similar to the war in javascript).
- A Unity variable is an object which inherits from unity object (Example transform, GameObject, Component).
- Links allow you to connect a node output to a node input.

### Understanding warm and cold
![alt text](https://static.wixstatic.com/media/cbe6c9_22ed6088948346fc83a4b6ef837b9fc3~mv2.png/v1/fill/w_600,h_104,al_c,usm_0.66_1.00_0.01/cbe6c9_22ed6088948346fc83a4b6ef837b9fc3~mv2.png)
- A cold input is used to set a variable. It does not trigger an output.​

![alt text](https://static.wixstatic.com/media/cbe6c9_dd76f7debe734607b2807df5a50a8cfa~mv2.png/v1/fill/w_701,h_125,al_c,lg_1/cbe6c9_dd76f7debe734607b2807df5a50a8cfa~mv2.png)
- A warm input will trigger an output.
- A warm output is triggered without warm input. For example keyDown node will trigger an output because a key is pressed.
- A cold output is triggered only when a warm input receives a message.


### Understand script Execution order.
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

