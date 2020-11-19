# emptydb

# 1. Layout
## 1.1 What is emptydb
## 1.2 The Structure of codes
![emptydbManualCode](https://user-images.githubusercontent.com/49893731/99678706-76c97880-2abe-11eb-8311-8aad2508a961.JPG)

# 2. emptydbCommon
## 2.1 Includes
|file name||
|:-|:-:|
|plibDataHBST.h|plib|
|plibMemoryPool.h|plib|

## 2.2 Constants
## 2.3 Types
|identifier|size|
|:-|:-:|
|emptydbCommonKeyType|unsigned 8 byte|

## 2.4 Functions
+ enum plibDataHBSTStatus emptydbCommon_compareKey( plibCommonAnyType *Key1 , plibCommonAnyType *Key2 ) : Returning a value of plibDataHBSTStatus enumeration after comparing two key values

# 3. emptydbStream
Stream is storage for metadata of operations about objects and properties, result data after an operation. inside of a Stream, it can store data up to unit length and all units have same size. it inputs data in order and it can store data again through initializing count if it is full.
## 2.1 Includes
|file name||
|:-|:-:|
|emptydbCommon.h|emptydb|

## 2.2 Constants
## 2.3 Types
|identifier|size|
|:-|:-:|
|emptydbStream|Structure|

+ emptydbStream : 
	+ plibCommonCountType Length : length of Stream
	+ plibCommonCountType Size : bytes of Stream
	+ plibCommonCountType Count : current unit counts of Stream
	+ plibCommonAnyType *Data : a pointer for data memory of Stream
## 2.4 Functions
+ struct emptydbStream* emptydbStream_create( plibCommonCountType Length , plibCommonCountType Size ) : creating a Stream
+ bool emptydbStream_delete( struct emptydbStream **Stream ) : deleting a Stream
+ plibCommonAnyType* emptydbStream_refer( struct emptydbStream *Stream , plibCommonCountType Index ) : a start address at the index from data of Stream
+ void emptydbStream_reset( struct emptydbStream *Stream ) : initializing counts of Stream
+ void emptydbStream_setKey( struct emptydbStream *Stream , emptydbCommonKeyType Key ) : adding a key data of Stream
+ void emptydbStream_setNode( struct emptydbStream *Stream , struct plibDataHBST *Node ) : adding a node data of Stream

# 4. emptydbDB
DB is a file unit of emptydb database. objects and properties are described on DB.
## 4.1 Includes
|file name||
|:-|:-:|
|emptydbStream.h|emptydb|

## 4.2 Constants
## 4.3 Types
|identifier|size|
|:-|:-:|
|emptydbDB|Structure|
|emptydbDBPropertyValueType|Structure|

+ emptydbDB : 
	+ plibCommonCountType ObjectMaxCount : total count of objects
	+ plibCommonCountType ObjectCount : count of created objects
	+ plibCommonCountType PropertyMaxCount : total count of properties
	+ plibCommonCountType PropertyCount : count of created properties
	+ struct plibMemoryPool *ObjectNodePool : node pool of objects
	+ struct plibMemoryPool *PropertyNodePool : node pool of properties
	+ struct plibDataHBST *ObjectRootNode : a pointer for object root
	+ struct plibDataHBST *ObjectThisNode : a pointer for current object
+ emptydbDBPropertyValueType : 
	+ plibCommonCountType Type : type of property
	+ plibCommonCountType Size : unit size of property
	+ plibCommonCountType Length : total unit count of property
	+ plibCommonAnyType *Data : a memory pointer for a value of property
## 4.4 Functions
+ struct emptydbDB* emptydbDB_create( plibCommonCountType ObjectMaxCount , plibCommonCountType PropertyMaxCount ) : creating a DB
+ bool emptydbDB_delete( struct emptydbDB **DB ) : deleting a DB
+ #define emptydbDB_referNodeFromMemory( MemoryAddress ) ( struct plibDataHBST* )( MemoryAddress ) : a node address of a memory from object pool
+ #define emptydbDB_referKeyFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) ) : a value-of-key address of a memory from object pool
+ #define emptydbDB_referSubFromMemory( MemoryAddress ) ( struct plibDataHBSTSub* )( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) ) : a sub address of a memory from object pool
+ #define emptydbDB_referPropertyValueFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) ) : a value address of a memory from property pool

# 5. emptydbProperty
A node of property has no sub as it has no objects.
## 5.1 Includes
|file name||
|:-|:-:|
|emptydbDB.h|emptydb|

## 5.2 Constants
|identifier|value|
|:-|:-:|
|emptydbPropertySubIndex|1|

+ emptydbPropertySubIndex : property index of sub in HBST
## 5.3 Types
## 5.4 Functions
+ struct plibDataHBST* emptydbProperty_create( struct emptydbDB *DB , plibCommonAnyType *Key ) : creating a property
+ void emptydbProperty_createStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : creating properties from Stream
+ bool emptydbProperty_delete( struct emptydbDB *DB , plibCommonAnyType *Key ) : deleting a property
+ void emptydbProperty_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : deleting properties from Stream
+ struct plibDataHBST* emptydbProperty_lookup( struct emptydbDB *DB , plibCommonAnyType *Key ) : looking up a property
+ void emptydbProperty_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream ) : looking up properties from Stream
# 6. emptydbObject
A node of object has subs of object and property.
## 6.1 Includes
|file name||
|:-|:-:|
|emptydbProperty.h|emptydb|

## 6.2 Constants
|identifier|value|
|:-|:-:|
|emptydbObjectSubIndex|0|

+ emptydbObjectSubIndex : object index of sub in HBST
## 6.3 Types
## 6.4 Functions
+ bool emptydbObject_createRoot( struct emptydbDB *DB , emptydbCommonKeyType Key ) : creating an object root
+ bool emptydbObject_deleteRoot( struct emptydbDB *DB ) : deleting an object root
+ struct plibDataHBST* emptydbObject_create( struct emptydbDB *DB , plibCommonAnyType *Key ) : creating an object
+ void emptydbObject_createStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : creating objects from Stream
+ bool emptydbObject_delete( struct emptydbDB *DB , plibCommonAnyType *Key ) : deleing an object
+ void emptydbObject_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : deleting objects from Stream
+ void emptydbObject_flushFx( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data ) : for deleting subs of object and property
+ bool emptydbObject_pointStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : selecting a working object
+ struct plibDataHBST* emptydbObject_lookup( struct emptydbDB *DB , plibCommonAnyType *Key ) : looking up an object
+ void emptydbObject_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream ) : looking up objects from Stream

# 7. emptydbFile
It reads and writes all informations without working object of a DB to a file stream.
## 7.1 Includes
|file name||
|:-|:-:|
|emptydbObject.h|emptydb|
|stdio.h|Standard|

## 7.2 Constants
## 7.3 Types
|identifier|size|
|:-|:-:|
|emptydbFileHeader|Structure|
|emptydbFileNode|Structure|
|emptydbFileValue|Structure|

+ emptydbFileHeader :
	+ plibCommonCountType ObjectMaxCount : total count of objects
	+ plibCommonCountType PropertyMaxCount : total count of properties
	+ emptydbCommonKeyType ObjectRootNodeKey : a value-of-key of object root
+ emptydbFileNode : 
	+ plibCommonCountType SuperIndex : an index pointing current node from subs of super
	+ emptydbCommonKeyType SuperKey : a value-of-key from super.
	+ emptydbCommonKeyType Key : a value-of-key of current node
	+ bool SubFlag : true if current node has any sub, false if not
+ emptydbFileValue : 
## 7.4 Functions
+ bool emptydbFile_write( struct emptydbDB *DB , char *FileName ) : writing all informations of a DB in a file stream
+ void emptydbFile_writeNode( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data ) : writing nodes in a file stream
+ struct emptydbDB* emptydbFile_read( char *FileName ) : reading and creating a DB from a file stream

# 8. emptydb
## 8.1 Includes
|file name||
|:-|:-:|
|emptydbFile.h|emptydb|