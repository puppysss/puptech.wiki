# plib

# 1. Rules of the code
## 1.1 Rules of the identifiers
|Initial|Library 1|Library 1.1|...|
|:-:|:-:|:-:|:-:|
|plib|Mylib1|Mylib2|...|

Most identifiers follow Camel Case that is arranged with words of which an initial of first word is lowercase and other initials are uppercase. first word is meaning of the name of the project and other words are names of libraries.
### 1.1.1 file name
```
plibMylib1.h plibMylib1.c
```
It is named like identifiers.
### 1.1.2 constants, globals, labels
```
plibMylib1Constant1 plibMylib1Count
```
It is combined with what the name means next an identifier. it can also dropped meaning words if it is a global.
### 1.1.3 types
```
struct plibMylib1Structure1 MyStructure
typedef int plibMylib1CountType
int ( *plibMylib1CountFxType )(  )
```
It is declared by identifiers with words what the meaning of it is. typedef keyword isn't used if it is a structure or used not a structure with a word of Type. if it is a function type then it has FxType at the end of it.
### 1.1.4 functions
```
plibMylib1_printMyVariable1(  )
```
The next of an identifier has an underbar, a verb and arranged words that mean what it works like or are objectives by Camel Case.
### 1.1.5 locals
```
MyLocalVariable1
```
Globals follow not Camel case but Pascal Case as a noun.
## 1.2 Rules of spacing
```
void plibLib1_printVal( int Val1 , int Val2 )
{
...
}
```
Curly brackets take only one line also all phrases including curly brackets are aligned on a line having same count of tabs only but can be taken place at same line if the phrase are not a function. All brackets except curly brackets are arranged by one space from both left side and right side. if a phrase is a function or casting operation then each space outside the phrase are arranged closely to each outside.

# 2. Layout
||included by bottoms from tops||
|:-:|:-:|:-:|
||plibError.h||
|commons|plibCommon.h||
|plibDataChain.h|plibDataHBST.h|plibMemory.h|
|||plibMemoryPool.h|

plibCommon are included in all of plib libraries and includes plibError. based on all of types and constants in plibCommon, new things like types or constants can be declared. new contents will be added to this manual if any new library is added.

# 3. plibError
## 3.1 Includes
|file name||
|:-|:-:|
|stdbool.h|standard|
|stdint.h|standard|
|stddef.h|standard|

## 3.2 Constants
|identifier|value|
|:-|:-:|
|plibErrorNull|0000 0000|
|plibErrorParameter|0001 0000|
|plibErrorParameterNull|0001 0001|
|plibErrorParameterViolation|0001 0010|
|plibErrorReference|0010 0000|
|plibErrorReferenceNull|0010 0001|
|plibErrorReferenceIndex|0010 0010|
|plibErrorReferenceViolation|0010 0011|
|plibErrorLib|0011 0000|

The error value of plib has 1-byte size of both Message front 4 digits and Type back 4 digits from the middle. zero-value as null of error is that any error isn't happened. Type has four cases of Parameter, Reference about pointer operation, Lib from other libraries.
+ __plibErrorParameter__ : In case of Null, some parameters of a function have null value of pointers so users should not input null value.
Violation, the paramters are out of range those should be in, not matched to the condition those have.
+ __plibErrorReference__ : In case of Null, some locals have null value so could access null address.
Index, some locals could access a memory not allowed to access by os because of invalid counting of index.
Violation, like the case of Index, some locals could access a not allowed memory.
## 3.3 Types
|identifier|size|
|:-|:-:|
|plibErrorType|unsigned 1 byte|
## 3.4 Globals
|identifier|type|
|:-|:-:|
|plibError|plibErrorType|

Any function in plib are terminated at the point that occured an error as the error value is stored in the global of plibError.

## 3.5 Functions
+ __Macro plibError_getType(  )__ : A result of masking Message of plibError to zero value
+ __Macro plibError_getMessage(  )__ : A result of masking Type of plibError to zero value

# 4. plibCommon
## 4.1 Includes
|file name||
|:-|:-:|
|plibError.h|plib|

## 4.2 Constants
|identifier|value|
|:-|:-:|
|plibCommonNullPointer|( void* )0|

## 4.3 Types
|identifier|size|
|:-|:-:|
|plibCommonCountType|following the policy of plib|
|plibCommonAnyType|unsigned 1 byte|

+ __plibCommonCountType__ :	This is for counting index and unsigned type. the size of it could be changed the policy so you should check it in plibCommon.h.
+ __plibCommonAnyType__ : This is alternative to void pointer type and could be operated with calculating addresses of any type by one byte.

# 5. plibDataChain
## 5.1 Includes
|file name||
|:-|:-:|
|plibCommon.h|plib|

## 5.2 Types
|identifier|size|
|:-|:-:|
|plibDataChain|Structure|

+ __plibDataChain__ : If one node exists only then both Left and Right point to self node.
	+ __struct plibDataChain *Left__ : a pointer to a left node
	+ __struct plibDataChain *Right__ : a pointer to a right node
	+ __plibCommonAnyType *Value__ : a memory pointer having a value

## 5.3 Functions
+ __void plibDataChain_push( bool Direction , struct plibDataChain **EntryNode , struct plibDataChain *NewNode )__ : NewNode is inserted into the node that EntryNode points with Driection that means pointing Left if it is false or Right if true.
+ __struct plibDataChain* plibDataChain_pop( bool Direction , struct plibDataChain **EntryNode )__ : It returns a node by Direction from EntryNode.
+ __struct plibDataChain* plibDataChain_lookup( bool Direction , plibCommonCountType Index , struct plibDataChain *ThisNode )__ : This returns a node address by Index through Direction.

You can see the details of Chain structure in [plibManualDataChainEng](https://github.com/puppysss/puptech/wiki/plibManualDataChainEng).

# 6. plibDataHBST
## 6.1 Includes
|file name||
|:-|:-:|
|plibCommon.h|plib|

## 6.2 Constants
|identifier|value|
|:-|:-:|
|plibDataHBSTErrorExistance|plibErrorDataHBST + 0000 0001|
|plibDataHBSTErrorNoExistance|plibErrorDataHBST + 0000 0010|
|plibDataHBSTErrorUnknownStatus|plibErrorDataHBST + 0000 0011|
|plibDataHBSTStatusLess|0|
|plibDataHBSTStatusGreat|1|
|plibDataHBSTStatusEqual|2|

plibErrorDataHBST is equal to plibErrorLib.
+ __plibDataHBSTErrorExistance__ : A node to pop existed early.
+ __plibDataHBSTErrorNoExistance__ : A node to pop or to look up doesn't exist.
+ __plibDataHBSTErrorUnknownStatus__ : The result comparing keys of nodes is not in 3 cases of Less, Great and Equal.
+ __plibDataHBSTStatusLess__ : The value of first key is smaller than second thing.
+ __plibDataHBSTStatusGreat__ : The value of first key is bigger than second thing.
+ __plibDataHBSTStatusEqual__ : Both two values of first and second are same.
## 6.3 Type
|identifier|size|
|:-|:-:|
|plibDataHBSTStatus|Enumeration|
|plibDataHBSTSub|Structure|
|plibDataHBST|Structure|
|plibDataHBSTStatusFxType|Function Type|
|plibDataHBSTTraversalFxType|Function Type|

+ __plibDataHBSTStatus__ : This is an enumeration having constants of plibDataHBSTStatusLess, plibDataHBSTStatusGreat, plibDataHBSTStatusEqual.
+ __plibDataHBSTSub__ : This is used the member from plibDataHBST nodes called Sub for a node to be able to have a tree.
	+ __plibCommonCountType Count__ : count of sub nodes
	+ __struct plibDataHBST *RootNode__ : root entry for sub nodes
+ __plibDataHBST__ : 
	+ __plibCommonAnyType *Key__ : a memory pointer having a value of a key
	+ __plibCommonAnyType *Value__ : a memory pointer having a value
	+ __struct plibDataHBST *Top__ : a node pointer to its parent node
	+ __struct plibDataHBST *Left__ : a node pointer to its left child node
	+ __struct plibDataHBST *Right__ : a node pointer to its right child node
	+ __struct plibCommonCountType SuperIndex__ : an index number of its super node pointing it
	+ __struct plibDataHBST *Super__ : a node pointer to its super node
	+ __plibCommonCountType SubLength__ : counts of sub trees
	+ __struct plibDataHBSTSub *Sub__ : a sub tree pointer 
+ __enum plibDataHBSTStatus ( *plibDataHBSTStatusFxType )( plibCommonAnyType *Key1 , plibCommonAnyType *Key2 )__ : It returns a constant of plibDataHBSTStatus through comparing two values of keys.
+ __void ( *plibDataHBSTTraversalFxType )( plibCommonAnyType *Key1 , struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data )__ : It is called with an index of a super node and visited nodes. Data becomes a pointer for any variable necessary for processing something.

## 6.4 Functions
+ __void plibDataHBST_initialize( struct plibDataHBST *Node )__ : All members of a node are initialized to null or zero.
+ __void plibDataHBST_push( struct plibDataHBST **EntryNode , struct plibDataHBST *NewNode , plibDataHBSTStatusFxType StatusFx )__ : It inserts NewNode to the node pointed by EntryNode. StatusFx decides the return value by comparing key values on all HBST operation functions.
+ __struct plibDataHBST* plibDataHBST_pop( struct plibDataHBST **EntryNode , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : It returns a node having a key value matched the value of Key from EntryNode.
+ __struct plibDataHBST* plibDataHBST_lookup( struct plibDataHBST *ThisNode , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : It returns a node having a key value matched the value of Key from EntryNode.
+ __void plibDataHBST_pushSub( struct plibDataHBST *Node , plibCommonCountType Index , struct plibDataHBST *NewNode , plibDataHBSTStatusFxType StatusFx )__ : It inserts NewNode to RootNode by the Sub address + Index of Node. you should call this function clearly after initializing a node when allocating memory to Sub.
+ __struct plibDataHBST* plibDataHBST_popSub( struct plibDataHBST *Node , plibCommonCountType Index , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : It returns a node having a key value matched the value of Key from the node of Sub address + Index of Node.
+ __void plibDataHBST_traverse( struct plibDataHBST *EntryNode , plibDataHBSTTraversalFxType TraversalFx , plibCommonAnyType *Data )__ : It visits all nodes from EntryNode as searching by depth-first and sub-first. the function of TraversalFx is called with every visited node.
You can see the details of HBST structure in plibManualDataHBST.

You can see the details of HBST structure in [plibManualDataHBSTEng](plibManualDataHBSTEng).

# 7. plibMemory
## 7.1 Includes
|file name||
|:-|:-:|
|plibCommon.h|plib|
|stdlib.h|standard|

## 7.2 Constants
|identifier|value|
|:-|:-:|
|plibMemoryErrorAllocation|plibErrorMemory + 0000 0001|
|plibMemoryErrorDeallocation|plibErrorMemory + 0000 0010|
|plibMemoryErrorOutOfCount|plibErrorMemory + 0000 0011|
|plibMemoryErrorDoubleFreeing|plibErrorMemory + 0000 0011|

plibErrorMemory equals to plibErrorLib + 0001 0000.
+ __plibMemoryErrorAllocation__ : It means failure of allocating a memory on heap.
+ __plibMemoryErrorDeallocation__ : It means failure of de-allocating a memory on heap.
+ __plibMemoryErrorOutOfCount__ : It means there is no memory to allocate.
+ __plibMemoryErrorDoubleFreeing__ : It means freeing a de-allocated memory.

# 8. plibMemoryPool
## 8.1 Includes
|file name||
|:-|:-:|
|plibMemory.h|plib|

## 8.2 Types
|identifier|value|
|:-|:-:|
|plibMemoryPool|Structure|

+ __plibMemoryPool__ : 
	+ __plibCommonCountType UnitSize__ : count of memory units by byte
	+ __plibCommonCountType MaxCount__ : total count of memory units
	+ __plibCommonCountType Count__ : count of allocated memories
	+ __plibCommonAnyType *AddressStart__ : first address of a memory pool
	+ __plibCommonAnyType *AddressEnd__ : last address of a memory pool
	+ __plibCommonAnyType **AddressStack__ : a stack pointer of memory addresses able to allocate

## 8.3 Functions
+ __void plibMemoryPool_initialize( struct plibMemoryPool *Pool )__ : It initialize the address stack of memory pool in order.
+ __struct plibMemoryPool* plibMemoryPool_create( plibCommonCountType UnitSize , plibCommonCountType MaxCount )__ : It returns a memory pool after creating it.
+ __void plibMemoryPool_delete( struct plibMemoryPool **Pool )__ : It deletes a memory pool.
+ __plibCommonAnyType* plibMemoryPool_allocate( struct plibMemoryPool *Pool )__ : It returns a first address able to allocate from the address stack of a memory pool.
+ __void plibMemoryPool_deallocate( struct plibMemoryPool *Pool , plibCommonAnyType **UsedAddress )__ : It inserts an allocated memory into the address stack.

A memory pool creates memories by unit size plus one byte. a memory is structured by one byte for flag bit and unit space and flag means allocated if it is one or not allocated if zero. users need to plan a set of memory structure and then make a pool allocate a memory for all parts you need at one time by every allocation.
for an example that a unit has person name, age, address, contact, it is simple and better for performance that a pool allocate all of four fields at one time than that a pool allocate one fields in order.