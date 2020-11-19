# emptydb

# 1. 개요
## 1.1 emptydb란
## 1.2 코드 구성

# 2. emptydbCommon
## 2.1 포함 헤더
|파일명||
|:-|:-:|
|plibDataHBST.h|plib|
|plibMemoryPool.h|plib|

## 2.2 상수
## 2.3 자료형
|식별자|크기|
|:-|:-:|
|emptydbCommonKeyType|unsigned 8 byte|

## 2.4 함수
+ __enum plibDataHBSTStatus emptydbCommon_compareKey( plibCommonAnyType *Key1 , plibCommonAnyType *Key2 )__ : 

# 3. emptydbStream
## 2.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbCommon.h|emptydb|

## 2.2 상수
## 2.3 자료형
|식별자|크기|
|:-|:-:|
|emptydbStream|구조체|

+ __emptydbStream__ : 
## 2.4 함수
+ __truct emptydbStream* emptydbStream_create( plibCommonCountType Length , plibCommonCountType Size )__ : 
+ __bool emptydbStream_delete( struct emptydbStream **Stream )__ : 
+ __plibCommonAnyType* emptydbStream_refer( struct emptydbStream *Stream , plibCommonCountType Index )__ : 
+ __void emptydbStream_reset( struct emptydbStream *Stream )__ : 
+ __void emptydbStream_setKey( struct emptydbStream *Stream , emptydbCommonKeyType Key )__ : 
+ __void emptydbStream_setNode( struct emptydbStream *Stream , struct plibDataHBST *Node )__ : 

# 4. emptydbDB
## 4.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbStream.h|emptydb|

## 4.2 상수
## 4.3 자료형
|식별자|크기|
|:-|:-:|
|emptydbDB|구조체|
|emptydbDBPropertyValueType|구조체|

+ __emptydbDB__ : 
+ __emptydbDBPropertyValueType__ : 
## 4.4 함수
+ __struct emptydbDB* emptydbDB_create( plibCommonCountType ObjectMaxCount , plibCommonCountType PropertyMaxCount )__ : 
+ __bool emptydbDB_delete( struct emptydbDB **DB )__ : 
+ __#define emptydbDB_referNodeFromMemory( MemoryAddress ) ( struct plibDataHBST* )( MemoryAddress )__ : 
+ __#define emptydbDB_referKeyFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) )__ : 
+ __#define emptydbDB_referSubFromMemory( MemoryAddress ) ( struct plibDataHBSTSub* )( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) )__ : 
+ __#define emptydbDB_referPropertyValueFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) )__ : 

# 5. emptydbProperty
## 5.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbDB.h|emptydb|

## 5.2 상수
|식별자|값|
|:-|:-:|
|emptydbPropertySubIndex|1|

+ __emptydbPropertySubIndex__ : 
## 5.3 자료형
## 5.4 함수
+ __struct plibDataHBST* emptydbProperty_create( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbProperty_createStream( struct emptydbDB *DB , struct emptydbStream *Stream )__ : 
+ __bool emptydbProperty_delete( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbProperty_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream )__ : 
+ __struct plibDataHBST* emptydbProperty_lookup( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbProperty_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream )__ : 
# 6. emptydbObject
## 6.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbProperty.h|emptydb|

## 6.2 상수
|식별자|값|
|:-|:-:|
|emptydbObjectSubIndex|0|

+ __emptydbObjectSubIndex__ : 
## 6.3 자료형
## 6.4 함수
+ __bool emptydbObject_createRoot( struct emptydbDB *DB , emptydbCommonKeyType Key )__ : 
+ __bool emptydbObject_deleteRoot( struct emptydbDB *DB )__ : 
+ __struct plibDataHBST* emptydbObject_create( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbObject_createStream( struct emptydbDB *DB , struct emptydbStream *Stream )__ : 
+ __bool emptydbObject_delete( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbObject_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream )__ : 
+ __void emptydbObject_flushFx( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data )__ : 
+ __bool emptydbObject_pointStream( struct emptydbDB *DB , struct emptydbStream *Stream )__ : 
+ __struct plibDataHBST* emptydbObject_lookup( struct emptydbDB *DB , plibCommonAnyType *Key )__ : 
+ __void emptydbObject_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream )__ : 

# 7. emptydbFile
## 7.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbObject.h|emptydb|
|stdio.h|표준|

## 7.2 상수
## 7.3 자료형
|식별자|크기|
|:-|:-:|
|emptydbFileHeader|구조체|
|emptydbFileNode|구조체|
|emptydbFileValue|구조체|

+ __emptydbFileHeader__ : 
+ __emptydbFileNode__ : 
+ __emptydbFileValue__ : 
## 7.4 함수
+ __bool emptydbFile_write( struct emptydbDB *DB , char *FileName )__ : 
+ __void emptydbFile_writeNode( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data )__ : 
+ __struct emptydbDB* emptydbFile_read( char *FileName )__ : 

# 8. emptydb
## 8.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbFile.h|emptydb|