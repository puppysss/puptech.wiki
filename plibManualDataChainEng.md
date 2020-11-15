# plibDataChain

# 1. What is Chain
Chain is a data structure of which each node has two pointer of Left, Right and links near nodes so can be searched in a circle. you can implement a stack or a queue that takes both links.

## 1.1 Status
+ __empty__ : The entry is empty
+ __single__ : Both Left and Right point to self.

![plibManualDataHBSTStatusSingle](https://user-images.githubusercontent.com/49893731/99179465-5b2e3d00-2761-11eb-83ec-54b26498f775.JPG)
+ __more than two__ : Each node links each other with Left to a right of one node or Right to a left of one node.

![plibManualDataHBSTStatusMulti](https://user-images.githubusercontent.com/49893731/99179470-68e3c280-2761-11eb-96ab-6fd8db95e2fe.JPG)

# 2. Operations
## 2.1 push
A new node is added with Direction.
+ __adding a new node to the empty entry__ : Adding to the entry without Direction.

![plibManualDataHBSTpushSingle](https://user-images.githubusercontent.com/49893731/99179481-8c0e7200-2761-11eb-9b2e-91849ef6a8b4.JPG)

+ __adding a new node__ : Adding a new node to Left if Direction is false, Right being true from the node pointed by the entry pointer.

![plibManualDataHBSTpushMulti](https://user-images.githubusercontent.com/49893731/99179483-93358000-2761-11eb-8cf0-f1b4f0afa535.JPG)

## 2.2 pop
Deleting a node of Left if Direction is false, Right being true from the node pointed by the entry pointer.
## 2.3 lookup
Returning a node forward nodes of Index from Left if Direction is false, Right being true from the node pointed by the entry pointer.


