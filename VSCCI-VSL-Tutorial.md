The is a tutorial on how to use the visual scripting language that comes with vscci 

# Nodes

## What is a node ?
The most basic of the basics is a node. Each node contains up to three parts
* Inputs
* Outputs
* Title  
### Inputs
Inputs represent what the node needs to do whatever it does. Each input has a type associated with it. The types are shown via the color of the nodes.
* Bright Green = int (number without decimal)
* Darker Green = float (Number with decimals)
* Blue Green = Double (Same as float but allows for more decimal places)
* Red = Boolean (represents true or false)
* Purple = string (some kind of text, like words or a sentence)
* White = executable (This is the execution pin. Without this being connected this node never does anything)
### Outputs
Outputs represent the result of the node doing whatever it does. Outputs have the same color scheme inputs do. And if you are trying to connect an input (or vice versa) you must connect to the same color. 
### Title
Titles represent what the node does in condensed word form.

these represent the result of the node doing whatever it does
There is a special type of input and output called "exec". This represents the "execution path" that the nodes will take. That basically just means that this shows the order that nodes happen from left to right. By general rule of thumb, if a node does not have an input that is called "exec" but does have an output called "exec", then it's the start of the execution path.

## Node Types
There are a bunch of different types of nodes. 
1. Event nodes
2. Basic Nodes
3. Flow Nodes
4. Action Nodes
5. Comparison Nodes
6. Constant Nodes
7. Conversion Nodes

Each type of node has a specific purpose

### Event Nodes
Event nodes represent the start of an execution path and are triggered whenever a specific event occurs. For example, the "Donation Event" node will happen when vscci receives a donation event from some service. Event nodes will only happen if you have already connected vscci to twitch or streamlabs or both. Note here is that all event nodes are agnostic to the platform that spawn them. So a "Follow Event" can be triggered from twitch or youtube etc...

### Basic Nodes
Basic nodes perform very simply tasks like adding and subtracting. The only outlier may be appending which will combine two strings together.

### Flow Nodes
Flow nodes directly effect the execution flow. Some examples would be the "For Loop" node which performs the same task multiple times depending on the inputs supplied

### Action Nodes
Action nodes are the only nodes which actually do something with the inputs given rather then just modify them The only actions nodes currently available are the "Show Chat Local" node and the "Run Server Command" node. Certain action nodes are run server side. If this is the case then they can only do something if the player has permission to have events server side. If the player does not have permission to do this a big red "x" will be on top of the server nodes. All nodes that execute server side will have the word "server" in there title somewhere. More details on how to add permissions for players is [here](https://github.com/blakdragan7/vscci/wiki/Configration-Guide)

### Comparison Nodes
Comparison nodes are pretty self explanatory. They allow comparisons between same types. i.e. check if one value is less then another etc..

### Constant Nodes
Constant nodes are a way to supply input in the form of a constant. Constant just means something that is unchanging and supplied from the beginning. 

### Conversion Nodes
Conversion nodes allows conversions between types. Note that not all types are able to be converted between but most are.

# Controls

## How to even start ???
To open the event graph just use the client command ".vscci event".

## Saving / Loading
To save your work, just press cntrl + S or close the event graph window. The save file is per world so a new world will not contain your even graph from a different world. Later on there will be a way to export and load graphs but that will happen later. Currently, on startup of your world the event graph will be loaded, running and active, so you won't have to open the event graph to start it each time

## Adding a node to the event graph
In order to add a new node to the event graph you just have to right click in an empty space in the graph. This opens a menu that has all the nodes categorized by type. Then you just mouse over a type you want and click the specific node you want to add too the graph. Note that despite there being a lack of indication right now, both the category list and node list are scroll-able. So don't forget to scroll down for more options !

## Manipulating Nodes
### Moving Nodes
Nodes can be dragged around by just left click dragging from an empty space on the node. "Empty space" meaning there is not a pin or text box where you click. 
### Selecting Nodes
Nodes can be selected by left clicking on empty space.
### Deleting Nodes
Nodes can be deleted / removed by selecting one and pressing the "delete" key. 
### Connecting Inputs To Outputs
To connect an input to an output, just left click drag from one to another. If they are compatible types they will form a connection.
### Disconnecting Connections
To disconnect any connection, just middle mouse click either the input or output associated with that connection.


