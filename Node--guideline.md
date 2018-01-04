CREATING A NEW NODE (Use the Var.cs node as a reference, it's one of the most basic ones and easy to understand)

### Structure
* Node should implement INode, IReceiver interfaces
* Node input or output should be set in the setup() function.

### Node Namespaces: 
* should be in inside one of the following namespaces: Constellation.Math, Constellation.UI, Constellation.Unity, Constellation.BasicNodes, Constellation.Physics. Those node should have examples and should be 100% functionnal before they are pushed on /master.



Stock nodes should use the node Factory to be instantiated and should be set inside the one linked to it's namespace. Ex: You create a MousePosition.cs class you should add it to Constellation.Unity namespace and instantiate it inside UnityNodeFactory.cs