# plibDataHBST
# 1. Structure
![plibManualDataHBSTStructure](https://user-images.githubusercontent.com/49893731/99180651-625a4880-276b-11eb-82c0-c2bc16da928e.JPG)

A node has two child nodes of left and right, N nodes of sub. the node pointing ub is called super node.

# 2. Algorithm for pushing and popping
## 2.1 Pushing
Starting at root node, comparing between two keys of a visited node and a new node to push continues until success or failure to push.
+ __less than visited node's__ : if left not existed then a new node is pushed to left. existed then campared to left.
+ __great than visted node's__ : if right not existed then a new node is pushed to right. existed then campared to right.
+ __same to visited node's__ : it's failed to push a new node as a node of which a key is matched to a new thing is just existed.
## 2.2 Popping
All child nodes and sub nodes from a popped node is removed by traversal algorithm.
+ __popping a node having no child__ : just removing the node.
+ __popping a node having one child node__ : removing the node and replacing it to a child of the node.
+ __popping a node having two child nodes__ : removing the node and replacing it to a node having a biggest value from a left sub tree, the right-most node, of the node. through replacing it to the node, a left of the right-most node is linked to its parent.

# 3. Algorithm for traversal
## 3.1 Idea 1 - traversing nodes having children up to two.
+ __left is existed__ : moving and visiting to the left child node.

![plibManualDataHBSTTraversal1_1](https://user-images.githubusercontent.com/49893731/99185632-7d8a7f80-278e-11eb-8765-7fb87b68d2ac.JPG)
+ __right is existed,left is not__ : moving and visiting to the right child node.

![plibManualDataHBSTTraversal1_2](https://user-images.githubusercontent.com/49893731/99185638-88ddab00-278e-11eb-9a0e-7227f5f24a7f.JPG)
+ __no child__ : if a right node of parent is existed and it is different from the current then moving and visiting to the right.
if no parent or the right is same to the current then moving parent and repeating this. if no parent while repeating then terminating this and all nodes have been visited completely.

![plibManualDataHBSTTraversal1_3](https://user-images.githubusercontent.com/49893731/99185647-9135e600-278e-11eb-850b-8e4c6bff7fb2.JPG)
## 3.2 Idea 2 - traversing nodes having children up to N.
+ __child existed__ : moving and visiting to the next child node. if first visit then moving and visiting to the first node of children.

![plibManualDataHBSTTraversal2_1](https://user-images.githubusercontent.com/49893731/99186362-191def00-2793-11eb-9fcd-f57e13210295.JPG)
+ __no child__ : moving and visiting to the next child node of parent. if no child then moving to parent and repeating this. if no parent while repeating this, terminating this and all nodes have been visted completely.

![plibManualDataHBSTTraversal2_2](https://user-images.githubusercontent.com/49893731/99186367-21762a00-2793-11eb-803e-4ac298224b75.JPG)
## 3.3 Pseudo Code
if a node is visited then current node becomes the visited node. if there is no run condition then running the next condition under it.
```
!Initializing : Index to 0, Current is root

!Start : running conditions one by one below.

!Condition1 : if Index is smaller then a length of sub from Current,
if root of sub[Index] is null then increasing Index by 1 and running !Condition1.
if not, Index to 0, moving and visiting to root of sub[Index] and running !Start.

!Condition2 : 
if left of Current is existed then Index to 0, moving and visiting to left and running !Start.
if not and right is existed, Index to 0, moving and visiting to right and running !Start.
	!Condition2-1 : if right of parent is existed and it is different from Current then Index to 0, moving and visiting to right and running !Start.
	if not, moving to parent and running !Condition2-1.

!Condition3 : If super of Current is existed then Index to 1 plus Index of super from Current, moving and visiting to super and running !Condition1.

!Terminating
```
Criterion of visiting nodes is sub-first and child-first. if no sub or child, moving to other sub of super or other child of parent. if no super and parent then terminating this.