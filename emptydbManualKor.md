# emptydb

# 1. 개요
## 1.1 emptydb란
## 1.2 코드 구성
![emptydbManualCode](https://user-images.githubusercontent.com/49893731/99678706-76c97880-2abe-11eb-8311-8aad2508a961.JPG)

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
+ enum plibDataHBSTStatus emptydbCommon_compareKey( plibCommonAnyType *Key1 , plibCommonAnyType *Key2 ) : 두 키값을 비교하여 plibDataHBSTStatus 열거형 상수로 반환합니다.

# 3. emptydbStream
Stream은 객체 및 속성과 관련된 모든 연산에 필요한 메타데이터, 연산의 결과 데이터를 담기 위한 저장소입니다. 한 Stream에서 모든 데이터 단위 크기가 같으며 단위 길이만큼 데이터를 저장할 수 있습니다. 데이터를 담을 때 순서대로 쌓이며 갯수가 가득 차면 갯수를 초기화 하여 다시 담을 수 있습니다.
## 2.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbCommon.h|emptydb|

## 2.2 상수
## 2.3 자료형
|식별자|크기|
|:-|:-:|
|emptydbStream|구조체|

+ emptydbStream : 
	+ plibCommonCountType Length : Stream의 길이
	+ plibCommonCountType Size : Stream의 단위 바이트수
	+ plibCommonCountType Count : Stream의 현재 단위 갯수
	+ plibCommonAnyType *Data : Stream의 데이터 메모리 포인터
## 2.4 함수
+ struct emptydbStream* emptydbStream_create( plibCommonCountType Length , plibCommonCountType Size ) : Stream 생성
+ bool emptydbStream_delete( struct emptydbStream **Stream ) : Stream 삭제
+ plibCommonAnyType* emptydbStream_refer( struct emptydbStream *Stream , plibCommonCountType Index ) : Stream 데이터의 Index번째 시작 주소
+ void emptydbStream_reset( struct emptydbStream *Stream ) : Stream Count 초기화
+ void emptydbStream_setKey( struct emptydbStream *Stream , emptydbCommonKeyType Key ) : Stream 키 데이터 추가
+ void emptydbStream_setNode( struct emptydbStream *Stream , struct plibDataHBST *Node ) : Stream 노드 데이터 추가

# 4. emptydbDB
DB는 emptydb 데이터베이스의 한 파일 단위 입니다. DB 안에서 객체와 속성을 기술합니다.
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

+ emptydbDB : 
	+ plibCommonCountType ObjectMaxCount : 총 객체 갯수
	+ plibCommonCountType ObjectCount : 생성된 객체 갯수
	+ plibCommonCountType PropertyMaxCount : 총 속성 갯수
	+ plibCommonCountType PropertyCount : 생성된 속성 갯수
	+ struct plibMemoryPool *ObjectNodePool : 객체 노드풀
	+ struct plibMemoryPool *PropertyNodePool : 속성 노드풀
	+ struct plibDataHBST *ObjectRootNode : 객체 루트 포인터
	+ struct plibDataHBST *ObjectThisNode : 객체 현재 포인터
+ emptydbDBPropertyValueType : 
	+ plibCommonCountType Type : 속성 타입
	+ plibCommonCountType Size : 속성 단위 크기
	+ plibCommonCountType Length : 속성 단위 갯수
	+ plibCommonAnyType *Data : 속성 값 메모리 포인터
## 4.4 함수
+ struct emptydbDB* emptydbDB_create( plibCommonCountType ObjectMaxCount , plibCommonCountType PropertyMaxCount ) : DB 생성
+ bool emptydbDB_delete( struct emptydbDB **DB ) : DB 삭제
+ #define emptydbDB_referNodeFromMemory( MemoryAddress ) ( struct plibDataHBST* )( MemoryAddress ) : 객체풀 메모리의 노드 주소
+ #define emptydbDB_referKeyFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) ) : 객체풀 메모리의 키값 주소
+ #define emptydbDB_referSubFromMemory( MemoryAddress ) ( struct plibDataHBSTSub* )( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) ) : 객체풀 메모리의 Sub 주소
+ #define emptydbDB_referPropertyValueFromMemory( MemoryAddress ) ( MemoryAddress + sizeof( struct plibDataHBST ) + sizeof( emptydbCommonKeyType ) ) : 속성풀 메모리의 값 주소

# 5. emptydbProperty
속성 노드는 객체를 갖지 않으므로 Sub가 없습니다.
## 5.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbDB.h|emptydb|

## 5.2 상수
|식별자|값|
|:-|:-:|
|emptydbPropertySubIndex|1|

+ emptydbPropertySubIndex : HBST에서 Sub의 속성 인덱스
## 5.3 자료형
## 5.4 함수
+ struct plibDataHBST* emptydbProperty_create( struct emptydbDB *DB , plibCommonAnyType *Key ) : 속성 하나 생성
+ void emptydbProperty_createStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : Stream으로부터 속성 생성
+ bool emptydbProperty_delete( struct emptydbDB *DB , plibCommonAnyType *Key ) : 속성 하나 삭제
+ void emptydbProperty_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : Stream으로부터 속성 삭제
+ struct plibDataHBST* emptydbProperty_lookup( struct emptydbDB *DB , plibCommonAnyType *Key ) : 속성 하나 탐색
+ void emptydbProperty_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream ) : Stream으로부터 속성 탐색
# 6. emptydbObject
객체 노드는 하위 객체 및 속성을 갖습니다.
## 6.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbProperty.h|emptydb|

## 6.2 상수
|식별자|값|
|:-|:-:|
|emptydbObjectSubIndex|0|

+ emptydbObjectSubIndex : HBST에서 Sub의 객체 인덱스
## 6.3 자료형
## 6.4 함수
+ bool emptydbObject_createRoot( struct emptydbDB *DB , emptydbCommonKeyType Key ) : 객체 루트 생성
+ bool emptydbObject_deleteRoot( struct emptydbDB *DB ) : 객체 루트 삭제
+ struct plibDataHBST* emptydbObject_create( struct emptydbDB *DB , plibCommonAnyType *Key ) : 객체 하나 생성
+ void emptydbObject_createStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : Stream으로부터 객체 생성
+ bool emptydbObject_delete( struct emptydbDB *DB , plibCommonAnyType *Key ) : 객체 하나 삭제
+ void emptydbObject_deleteStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : Stream으로부터 객체 삭제
+ void emptydbObject_flushFx( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data ) : 삭제할 객제의 하위 객체 및 속성 삭제를 위한 함수
+ bool emptydbObject_pointStream( struct emptydbDB *DB , struct emptydbStream *Stream ) : 현재 객체 선택
+ struct plibDataHBST* emptydbObject_lookup( struct emptydbDB *DB , plibCommonAnyType *Key ) : 객체 하나 탐색
+ void emptydbObject_lookupStream( struct emptydbDB *DB , struct emptydbStream *InputStream , struct emptydbStream *OutputStream ) : Stream으로부터 객체 탐색

# 7. emptydbFile
DB의 모든 정보를 현재 노드만 제외하고 파일 스트림에 읽고 씁니다.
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

+ emptydbFileHeader :
	+ plibCommonCountType ObjectMaxCount : 총 객체 갯수
	+ plibCommonCountType PropertyMaxCount : 총 속성 갯수
	+ emptydbCommonKeyType ObjectRootNodeKey : 객체 루트 키값
+ emptydbFileNode : 
	+ plibCommonCountType SuperIndex : 상위 노드의 현재 Sub에 해당하는 인덱스
	+ emptydbCommonKeyType SuperKey : 상위 노드의 키값
	+ emptydbCommonKeyType Key : 현재 노드 키값
	+ bool SubFlag : 현재 노드의 Sub가 있으면 true, 없으면 false
+ emptydbFileValue : 
## 7.4 함수
+ bool emptydbFile_write( struct emptydbDB *DB , char *FileName ) : 파일 스트림에 DB의 모든 정보를 쓰기
+ void emptydbFile_writeNode( struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data ) : 파일 스트림 안에서 노드 정보 쓰기
+ struct emptydbDB* emptydbFile_read( char *FileName ) : 파일 스트림으로부터 DB 읽어서 생성

# 8. emptydb
## 8.1 포함 헤더
|파일명||
|:-|:-:|
|emptydbFile.h|emptydb|