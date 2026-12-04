## # TreeMap
- **Red-Black 트리** 기반의 `NavigableMap`의 구현체입니다.  
- 키의 자연 순서 또는 생성할 때 넘긴 Comparator 기준으로 항상 정렬된 상태를 유지합니다.
- `containsKey`, `get`, `put`, `remove`에 대해 $O(log N)$을 보장합니다.

<p align="center">
 <img width="100" height="220" alt="image" src="https://github.com/user-attachments/assets/16b58f21-c2cd-49b1-88a0-2a58f607b197" />  
</p>

## # 정렬이 빠른 이유
`TreeMap`은 매번 조회할 때 정렬을 하지 않고, 삽입할 때마다 **이진 탐색 트리 규칙**에 맞는 자리에 노드를 넣습니다.  

`put()`의 동작 과정
1. 루트에서 시작해 새 키와 현재 노드의 키를 비교합니다.
2. 작으면 왼쪽, 크면 오른쪽으로 내려갑니다. 같으면 값만 교체하고 끝납니다.
3. 더 내려갈 자식이 없으면, 마지막으로 방문한 부모의 왼쪽이나 오른쪽에 새 노드를 붙입니다.
4. `fixAfterInsertion`으로 Red-Black 규칙에 맞게 맞춰놓습니다.

## # Red-Black 규칙이 필요한 이유
데이터가 100,101,102.. 처럼 순서대로 데이터가 들어오는 경우, 균형을 잡지 않는 일반 이진 탐색 트리는 한쪽으로만 쏠려 높이가 5인 사실상 하나의 연결 리스트가 됩니다.  
`put()`과정을 보면 새로운 키가 현재 노드의 키보다 클 경우 오른쪽으로 내려가기 때문입니다.
<p align="center">
 <img width="320" height="359" alt="image" src="https://github.com/user-attachments/assets/43e695aa-0966-485c-b1d8-d2a9ce493c9e" />
</p>

Red-Black 트리는 노드에 빨간색과 검정색 속성을 부여해 스스로 균형을 유지하는 자가 균형 이진 탐색 트리입니다. 최악의 경우에도 탐색, 삽입, 삭제 연산에 $O(log N)$ 시간 복잡도를 보장합니다. Red-Black 트리 규칙을 적용하면 높이가 3으로 유지됩니다.
<p align="center">
 <img width="297" height="210" alt="image" src="https://github.com/user-attachments/assets/24d46628-69d5-49ac-a5c5-edf69f9c0ae9" />
</p>

## # 프로젝트 적용 - 최우선 호가 조회
호가창에서 가장 필요한 작업은 주문 시점에 가장 유리한 가격을 찾는 것입니다. 매도 호가는 가장 낮은 가격, 매수 호가는 가장 높은 가격이 최우선 호가입니다.  
`TreeMap`은 이진 탐색 트리이기 때문에 가장 작은 키는 항상 가장 왼쪽 끝에 가장 큰 키는 가장 오른쪽 끝에 있습니다. 따라서 별도의 정렬이나 탐색 없이 **한쪽 방향으로만 내려가면 됩니다.**

- `firstEntry()`: 루트에서 왼쪽 자식이 없을 때까지 왼쪽으로만 내려갑니다. → 가장 작은 키(매도 최우선 호가)
- `lastEntry()`: 루트에서 오른쪽 자식이 없을 때까지 오른쪽으로만 내려갑니다. → 가장 큰 키(매수 최우선 호가)

키를 비교할 필요 없이 트리 높이만큼 이동하므로 $O(log N)$입니다.  
앞에서 본 것처럼 Red-Black 트리가 높이를 낮게 유지해 주기 때문에 데이터가 순서대로 들어와도 최우선 호가 조회는 항상 빠릅니다.


## 출처
---

## 📎 출처

- [TreeMap - Java SE 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html)
- [NavigableMap - Java SE 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableMap.html)
- [OpenJDK 21 TreeMap.java](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/TreeMap.java)
- [dev.java - Keeping Keys Sorted with SortedMap and NavigableMap](https://dev.java/learn/api/collections-framework/sorted-maps/)