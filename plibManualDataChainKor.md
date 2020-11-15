# plibDataChain

# 1. Chain이란
Chain 노드는 자기 자신을 기준으로 왼쪽 노드는 Left를, 오른쪽 노드는 Right를 가리키도록 하여 모든 노드가 인접한 노드를 가리키므로써 원형으로 탐색이 가능한 구조입니다. Chain을 이용하여 단방향 및 양방향의 Stack과 Queue 등 다양하게 응용할 수 있습니다.

## 1.1 상태
+ __없는 상태__ : Chain 노드가 없는 상태입니다.
+ __하나만 있는 상태__ : Left와 Right 모두 자기 자신을 가리킵니다.

![plibManualDataHBSTStatusSingle](https://user-images.githubusercontent.com/49893731/99179465-5b2e3d00-2761-11eb-83ec-54b26498f775.JPG)
+ __둘 이상 있는 상태__ : 서로 인접한 노드를 방향에 맞게 가리킵니다.

![plibManualDataHBSTStatusMulti](https://user-images.githubusercontent.com/49893731/99179470-68e3c280-2761-11eb-96ab-6fd8db95e2fe.JPG)

# 2. 연산
## 2.1 push
지정한 Direction에 새로운 노드를 삽입합니다.
+ __비어있는 상황에서 새로운 노드 추가__ : Direction 상관없이 Entry에 추가합니다.

![plibManualDataHBSTpushSingle](https://user-images.githubusercontent.com/49893731/99179481-8c0e7200-2761-11eb-9b2e-91849ef6a8b4.JPG)

+ __새로운 노드 추가__ : Entry로부터 Direction이 false이면 Left에, true이면 Right에 새 노드를 추가합니다.

![plibManualDataHBSTpushMulti](https://user-images.githubusercontent.com/49893731/99179483-93358000-2761-11eb-8cf0-f1b4f0afa535.JPG)

## 2.2 pop
Entry로부터 Direction이 false이면 Left가 가리키는 노드를, true이면 Right가 가리키는 노드를 제거합니다.
## 2.3 lookup
This로부터 Direction이 false이면 Left로, true이면 Right로 Index만큼 이동했을 때의 노드를 반환합니다.


