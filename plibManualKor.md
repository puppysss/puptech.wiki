# plib

# 1. 코드 규칙
## 1.1 식별자 규칙
|Initial|Library 1|Library 1.1|...|
|:-:|:-:|:-:|:-:|
|plib|Mylib1|Mylib2|...|

대부분의 식별자들은 Camel Case를 따릅니다. 첫 단어의 앞글자만 소문자이고 다음 오는 모든 단어의 앞글자는 대문자입니다. 첫 단어는 프로젝트 이름이고 다음 단어들은 라이브러리의 이름을 나열합니다.
### 1.1.1 파일 이름
```
plibMylib1.h plibMylib1.c
```
식별자와 동일하게 표기합니다.
### 1.1.2 상수, 전역변수, 레이블
```
plibMylib1Constant1 plibMylib1Count
```
식별자와 의미를 나타내는 명사로 표기합니다. 전역변수의 경우 의미를 생략할 수도 있습니다.
### 1.1.3 자료형
```
struct plibMylib1Structure1 MyStructure
typedef int plibMylib1CountType
int ( *plibMylib1CountFxType )(  )
```
식별자에 의미를 나타내는 명사를 표기하되 구조체는 typedef 키워드를 사용하지 않고 선언합니다. 이를 제외하고 typedef를 사용하면 뒤에 Type을 붙여줍니다. 함수형의 경우 FxType을 붙여줍니다.
### 1.1.4 함수
```
plibMylib1_printMyVariable1(  )
```
식별자에 언더바를 붙이고 언더바 이후로는 Camel Case를 반복합니다. 이때 언더바 다음은 함수의 동작을 의미하는 동사를 표기하며 그 다음으로 동사의 목적어 또는 수식어를 나열합니다.
### 1.1.5 지역변수
```
MyLocalVariable1
```
지역변수는 식별자 규칙을 따르지 않고 Pascal Case 표기법의 명사형으로 표기합니다.
## 1.2 띄어쓰기 규칙
```
void plibLib1_printVal( int Val1 , int Val2 )
{
...
}
```
모든 중괄호는 한 줄만 차지하도록 표기하며 중괄호를 포함하는 구문은 오직 탭으로 구문의 앞글자와 간격을 맞춥니다. 하지만 함수가 아닌 경우 중괄호는 같은 줄에 놓여질 수 있습니다. 중괄호를 제외한 괄호들 및 특수문자들은 해당 문자를 기준으로 좌우 1 스페이스씩 띄어 표기합니다. 단 함수나 형변환의 경우 함수 식별자와 또는 형변환할 변수 식별자와 붙입니다.

# 2. 개요
||위에서 아래로 포함됨||
|:-:|:-:|:-:|
||plibError.h||
|공통|plibCommon.h||
|plibDataChain.h|plibDataHBST.h|plibMemory.h|
|||plibMemoryPool.h|

plibError를 plibCommon이 포함하며 plibCommon은 모든 plib 라이브러리에 포함됩니다. 또 plibCommon에 정의된 자료형 및 상수를 기본으로 사용하며 각 라이브러리에서 자체적인 자료형이나 상수를 선언하여 사용할 수도 있습니다. 이 문서는 새로운 라이브러리가 추가될 때마다 관련 내용을 추가할 예정입니다.

# 3. plibError
## 3.1 포함 헤더
|파일명||
|:-|:-:|
|stdbool.h|표준|
|stdint.h|표준|
|stddef.h|표준|

## 3.2 상수
|식별자|값|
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

plib의 오류값은 1바이트 크기의 2진수 표기를 기준으로 앞 4자리는 오류의 Type을, 뒤 4자리는 오류의 Message를 의미합니다. 전부 0인 값은 오류가 없음을 의미합니다. Type은 크게 네가지로 함수의 매개변수에 관련된 오류인 Parameter, 포인터와 주소 참조에 관련된 오류인 Reference, 다른 라이브러리의 특수한 오류인 Lib이 있습니다.
+ __plibErrorParameter__ : Message가 Null인 경우는 매개변수로 Null 포인터를 받았다는 의미로 Null을 매개변수에 입력할 수 없는 상황을 의미합니다.                 Violation의 경우 매개변수가 가질 수 있는 값의 범위나 조건을 벗어났다는 의미입니다.
+ __plibErrorReference__ : Message가 Null인 경우 어떤 지역변수가 Null 포인터를 가져서 Null 참조를 할 수 있다는 오류입니다. Index의 경우 주소 카운팅의 잘못으로 참조 불가능한 주소를 참조할 수 있다는 오류입니다. Violation의 경우 Index와 비슷하게 참조 불가능한 주소를 참조 할 수 있다는 것입니다.
## 3.3 자료형
|식별자|크기|
|:-|:-:|
|plibErrorType|unsigned 1 byte|
## 3.4 전역변수
|식별자|자료형|
|:-|:-:|
|plibError|plibErrorType|

plib 안에서 모든 함수들은 오류 발생 시 발생 지점에서 plibError 전역변수를 통해 오류값을 갱신하고 곧바로 해당 함수를 종료합니다.

## 3.5 함수
+ __매크로 plibError_getType(  )__ : plibError의 Message 비트를 0으로 마스킹한 결과
+ __매크로 plibError_getMessage(  )__ : plibError의 Type 비트를 0으로 마스킹한 결과

# 4. plibCommon
## 4.1 포함 헤더
|파일명||
|:-|:-:|
|plibError.h|plib|

## 4.2 상수
|식별자|값|
|:-|:-:|
|plibCommonNullPointer|( void* )0|

## 4.3 자료형
|식별자|크기|
|:-|:-:|
|plibCommonCountType|정책에 의존|
|plibCommonAnyType|unsigned 1 byte|

+ __plibCommonCountType__ : 카운팅을 위한 자료형입니다. unsigned 자료형이며 크기는 정책에 따라 달라지므로 plibCommon.h에서 확인하세요.
+ __plibCommonAnyType__ : void 포인터를 대신하여 어떤 자료형의 변수라도 형변환 없이 주소 계산을 1바이트 단위로 계산하도록 하기 위함입니다.

# 5. plibDataChain
## 5.1 포함 헤더
|파일명||
|:-|:-:|
|plibCommon.h|plib|

## 5.2 자료형
|식별자|크기|
|:-|:-:|
|plibDataChain|구조체|

+ __plibDataChain__ : Chain 노드가 하나인 경우 그 노드의 Left, Right 모두 자신을 가리키도록 합니다.
	+ __struct plibDataChain *Left__ : 왼쪽 노드를 가리키는 포인터
	+ __struct plibDataChain *Right__ : 오른쪽 노드를 가리키는 포인터
	+ __plibCommonAnyType *Value__ : 임의의 값을 갖는 메모리 포인터

## 5.3 함수
+ __void plibDataChain_push( bool Direction , struct plibDataChain **EntryNode , struct plibDataChain *NewNode )__ : EntryNode가 가리키는 포인터에 NewNode를 Direction에 맞게 삽입시킵니다. Direction이 false이면 Left에, true이면 Right에 삽입합니다.
+ __struct plibDataChain* plibDataChain_pop( bool Direction , struct plibDataChain **EntryNode )__ : EntryNode로부터 Direction 방향에 해당되는 노드를 인출시킵니다. Direction은 위와 동일합니다.
+ __struct plibDataChain* plibDataChain_lookup( bool Direction , plibCommonCountType Index , struct plibDataChain *ThisNode )__ : ThisNode로부터 Index 만큼 Direction에 맞게 이동한 Chain 주소를 반환합니다. Direction은 위와 동일합니다.

Chain 데이터구조에 대한 자세한 설명은 문서 [plibManualDataChainKor](https://github.com/puppysss/puptech/wiki/plibManualDataChainKor)을 참조해주세요.

# 6. plibDataHBST
## 6.1 포함 헤더
|파일명||
|:-|:-:|
|plibCommon.h|plib|

## 6.2 상수
|식별자|값|
|:-|:-:|
|plibDataHBSTErrorExistance|plibErrorDataHBST + 0000 0001|
|plibDataHBSTErrorNoExistance|plibErrorDataHBST + 0000 0010|
|plibDataHBSTErrorUnknownStatus|plibErrorDataHBST + 0000 0011|
|plibDataHBSTStatusLess|0|
|plibDataHBSTStatusGreat|1|
|plibDataHBSTStatusEqual|2|

plibErrorDataHBST는 plibErrorLib값과 동일합니다.
+ __plibDataHBSTErrorExistance__ : 노드가 이미 존재함을 의미합니다. 삽입할 노드가 이미 삽입되어있는 경우입니다.
+ __plibDataHBSTErrorNoExistance__ : 노드가 존재하지 않음을 의미합니다. 추출할 노드 또는 찾으려는 노드가 없는 경우입니다.
+ __plibDataHBSTErrorUnknownStatus__ : 노드의 키값을 비교한 결과가 Less, Great, Equal 세가지를 벗어난 경우입니다.
+ __plibDataHBSTStatusLess__ : 첫번째 키값이 두번째 키값보다 작음을 의미합니다.
+ __plibDataHBSTStatusGreat__ : 첫번째 키값이 두번째 키값보다 큼을 의미합니다.
+ __plibDataHBSTStatusEqual__ : 두 키값이 같음을 의미합니다.
## 6.3 자료형
|식별자|크기|
|:-|:-:|
|plibDataHBSTStatus|열거형|
|plibDataHBSTSub|구조체|
|plibDataHBST|구조체|
|plibDataHBSTStatusFxType|함수형|
|plibDataHBSTTraversalFxType|함수형|

+ __plibDataHBSTStatus__ : 상수 plibDataHBSTStatusLess, plibDataHBSTStatusGreat, plibDataHBSTStatusEqual를 갖는 열거형입니다.
+ __plibDataHBSTSub__ : 이 구조체는 plibDataHBST 구조체 노드 객체가 가지는 Sub 멤버 변수에 사용되며 노드가 하나의 트리를 가지도록 할 때 쓰입니다.
	+ __plibCommonCountType Count__ : 하위 노드 갯수
	+ __struct plibDataHBST *RootNode__ : 하위 노드의 루트 노드 포인터
+ __plibDataHBST__ : 
	+ __plibCommonAnyType *Key__ : 키값을 갖는 메모리 포인터
	+ __plibCommonAnyType *Value__ : 임의의 값을 갖는 메모리 포인터
	+ __struct plibDataHBST *Top__ : 부모 노드를 가리키는 포인터
	+ __struct plibDataHBST *Left__ : 왼쪽 자식 노드를 가리키는 포인터
	+ __struct plibDataHBST *Right__ : 오른쪽 자식 노드를 가리키는 포인터
	+ __struct plibCommonCountType SuperIndex__ : 현재 노드를 가리키는 상위 노드의 Sub 색인 번호
	+ __struct plibDataHBST *Super__ : 상위 노드를 가리키는 포인터
	+ __plibCommonCountType SubLength__ : 하위 트리 갯수
	+ __struct plibDataHBSTSub *Sub__ : 하위 트리 포인터
+ __enum plibDataHBSTStatus ( *plibDataHBSTStatusFxType )( plibCommonAnyType *Key1 , plibCommonAnyType *Key2 )__ : 두 키값을 비교하여 plibDataHBSTStatus 열거형의 상수값을 결과로 반환하는 함수형입니다.
+ __void ( *plibDataHBSTTraversalFxType )( plibCommonAnyType *Key1 , struct plibDataHBST *TraversedNode , plibCommonCountType Index , plibCommonAnyType *Data )__ : 방문한 노드와 그 노드를 가리키는 상위 노드의 색인 번호를 입력받아 처리하는 함수형입니다. Data는 처리에 필요한 임의의 변수를 가리키는 포인터입니다.

## 6.4 함수
+ __void plibDataHBST_initialize( struct plibDataHBST *Node )__ : 노드의 모든 멤버 변수를 Null 포인터 내지 0값으로 초기화 합니다.
+ __void plibDataHBST_push( struct plibDataHBST **EntryNode , struct plibDataHBST *NewNode , plibDataHBSTStatusFxType StatusFx )__ : EntryNode를 루트 노드로 보고 NewNode를 삽입합니다. 앞으로의 HBST 연산 함수에서 키 비교는 StatusFx가 가리키는 함수의 반환값으로 결정합니다.
+ __struct plibDataHBST* plibDataHBST_pop( struct plibDataHBST **EntryNode , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : EntryNode를 루트 노드로 보고 Key의 값과 같은 Key를 가진 노드를 인출합니다.
+ __struct plibDataHBST* plibDataHBST_lookup( struct plibDataHBST *ThisNode , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : ThisNode를 루트 노드로 보고 Key의 값과 같은 Key를 가진 노드를 찾아 반환합니다.
+ __void plibDataHBST_pushSub( struct plibDataHBST *Node , plibCommonCountType Index , struct plibDataHBST *NewNode , plibDataHBSTStatusFxType StatusFx )__ : Node의 Sub 주소 + Index의 RootNode에 NewNode를 삽입합니다. 주의사항으로 Sub에 메모리를 할당 시 반드시 초기화 후 해당 함수를 호출해야 합니다.
+ __struct plibDataHBST* plibDataHBST_popSub( struct plibDataHBST *Node , plibCommonCountType Index , plibCommonAnyType *Key , plibDataHBSTStatusFxType StatusFx )__ : Node의 Sub 주소 + Index의 RootNode에 Key의 값과 같은 Key를 가진 노드를 인출합니다.
+ __void plibDataHBST_traverse( struct plibDataHBST *EntryNode , plibDataHBSTTraversalFxType TraversalFx , plibCommonAnyType *Data )__ : EntryNode를 루트 노드로 보고 깊이 및 하위 우선으로 모든 노드를 방문합니다. 방문한 노드마다 TraversalFx가 가리키는 함수를 호출합니다.

HBST 데이터구조에 대한 자세한 설명은 문서 [plibManualDataHBSTKor](https://github.com/puppysss/puptech/wiki/plibManualDataHBSTKor)를 참조해주세요.

# 7. plibMemory
## 7.1 포함 헤더
|파일명||
|:-|:-:|
|plibCommon.h|plib|
|stdlib.h|표준|

## 7.2 상수
|식별자|값|
|:-|:-:|
|plibMemoryErrorAllocation|plibErrorMemory + 0000 0001|
|plibMemoryErrorDeallocation|plibErrorMemory + 0000 0010|
|plibMemoryErrorOutOfCount|plibErrorMemory + 0000 0011|
|plibMemoryErrorDoubleFreeing|plibErrorMemory + 0000 0011|

plibErrorMemory는 plibErrorLib + 0001 0000 값과 동일합니다.
+ __plibMemoryErrorAllocation__ : 힙 메모리 할당이 실패했음을 의미합니다.
+ __plibMemoryErrorDeallocation__ : 힙 메모리 해제가 실패했음을 의미합니다.
+ __plibMemoryErrorOutOfCount__ : 할당할 메모리가 부족함을 의미합니다.
+ __plibMemoryErrorDoubleFreeing__ : 해제된 메모리를 해제함을 의미합니다.

# 8. plibMemoryPool
## 8.1 포함 헤더
|파일명||
|:-|:-:|
|plibMemory.h|plib|

## 8.2 자료형
|식별자|값|
|:-|:-:|
|plibMemoryPool|구조체|

+ __plibMemoryPool__ : 
	+ __plibCommonCountType UnitSize__ : 메모리 단위 바이트 수
	+ __plibCommonCountType MaxCount__ : 총 메모리 갯수
	+ __plibCommonCountType Count__ : 할당한 메모리 갯수
	+ __plibCommonAnyType *AddressStart__ : 메모리풀 시작 주소
	+ __plibCommonAnyType *AddressEnd__ : 메모리풀 끝 주소
	+ __plibCommonAnyType **AddressStack__ : 할당 가능한 메모리 주소 스택 포인터

## 8.3 함수
+ __void plibMemoryPool_initialize( struct plibMemoryPool *Pool )__ : 메모리 풀의 모든 메모리를 해제하고 스택을 순서대로 초기화합니다.
+ __struct plibMemoryPool* plibMemoryPool_create( plibCommonCountType UnitSize , plibCommonCountType MaxCount )__ : 메모리 풀을 생성하여 반환합니다.
+ __void plibMemoryPool_delete( struct plibMemoryPool **Pool )__ : 메모리 풀을 삭제합니다.
+ __plibCommonAnyType* plibMemoryPool_allocate( struct plibMemoryPool *Pool )__ : 메모리 풀의 스택으로부터 할당 가능한 메모리 하나의 시작 주소를 반환합니다.
+ __void plibMemoryPool_deallocate( struct plibMemoryPool *Pool , plibCommonAnyType **UsedAddress )__ : 할당받은 메모리를 해제하고 스택에 넣습니다.

메모리 풀은 단위 크기에 1바이트를 더한 크기의 총 갯수 만큼을 생성합니다. 한 개의 메모리 구성은 플래그 비트로 사용 될 1바이트와 단위 크기 영역으로 이루어져 있으며 앞의 1바이트가 1이면 할당됨을 0이면 할당되지 않음을 의미합니다. plibMemoryPool을 사용함에 있어서 메모리 한 개의 구성을 계획한 후 가급적 매 할당마다 필요한 모든 메모리가 할당되게끔 하는 것을 권합니다.
예를 들어 메모리에 쓰일 데이터 구조가 사람 이름, 나이, 사는 곳, 연락처라고 구성된다면 네가지 모두를 한 줄의 메모리라고 보고 매 할당마다 한 줄의 주소를 반환하게끔 하면 네가지 구성에 네가지 풀로 할당을 네번 받는 것보다 훨씬 직관적이고 성능에 좋습니다.