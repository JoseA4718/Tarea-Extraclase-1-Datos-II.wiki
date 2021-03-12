# Classes and Methods

***
## Singly List

For the Singly List class, the methods that were implemented are the following:
### add(): Creates a new node on the List, using the new operator from Node.cpp
![](https://cdn.discordapp.com/attachments/329398607021342721/819983167485247539/xdp_add.png)


### delete_last(): It traverses the list until finding the last node and deletes it using the custom delete operator in Node.cpp.
![](https://cdn.discordapp.com/attachments/817802404384473108/819984516386258984/delete.png)

### show(): Prints the list, showing the data and memory address of every node.
![](https://cdn.discordapp.com/attachments/817802404384473108/819986135530078238/show.png)


***
## Node

### operator new(size_t size): Allocates a space in memory, then calls the Singleton instance of the Collector to check if there is any available recycled nodes. If there is at least one recycled node it returns it to be used in the add() method in SinglyList.cpp. If there are no available recycled nodes in Collector, then it returns a node in a new memory address.
![](https://cdn.discordapp.com/attachments/817802404384473108/819989426036932628/new.png)
### operator delete(void *deleting_node): When deleting a node, it calls the recycle_node() method of the Collector with the node that this method was applied to. 
![](https://cdn.discordapp.com/attachments/817802404384473108/819990039001956382/deleteop.png)
### Setters and Getters:
![](https://cdn.discordapp.com/attachments/817802404384473108/819991691414077500/settersgetters.png)




***
## Collector
### show(): Prints the Collector and the available memory spaces it keeps.
![](https://cdn.discordapp.com/attachments/817802404384473108/819994724567220244/showcoll.png)
### NewNode(): It gets the first node of the Collector and returns it to be recycled.
![](https://cdn.discordapp.com/attachments/817802404384473108/819995107452256256/newnode.png)
### recycle_node(Node *node): Receives a node as a parameter. This node is placed at the head of the Collector list.
![](https://cdn.discordapp.com/attachments/817802404384473108/819995193713098762/recycle.png)
### Setters and Getters:
![](https://cdn.discordapp.com/attachments/817802404384473108/819995279037169664/settergettercoll.png)