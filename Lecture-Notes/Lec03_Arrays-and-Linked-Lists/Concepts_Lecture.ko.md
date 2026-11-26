# 3강 — 배열과 연결 리스트

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-11-27

> **학습 목표:**
> 1. 배열 기반 및 연결 리스트 자료 구조를 구현할 수 있다
> 2. 배열과 연결 리스트 연산의 시간 복잡도를 비교할 수 있다
> 3. 순차 접근을 위한 반복자 패턴을 적용할 수 있다
> 4. 선형 리스트를 배열에 저장하는 여러 매핑 공식을 적용할 수 있다
> 5. 헤드 노드와 원형 리스트가 연결 리스트의 연산을 단순하게 만드는 이유를 설명할 수 있다

---

## 목차

- [1. 선형 리스트](#1-선형-리스트)
  - [1.1 정의](#11-정의)
  - [1.2 ADT 연산](#12-adt-연산)
- [2. 배열 표현](#2-배열-표현)
  - [2.1 수식 기반 표현](#21-수식-기반-표현)
  - [2.2 여러 가지 매핑 공식](#22-여러-가지-매핑-공식)
  - [2.3 기본 표현: element와 listSize](#23-기본-표현-element와-listsize)
  - [2.4 연산 복잡도](#24-연산-복잡도)
  - [2.5 삽입 연산](#25-삽입-연산)
  - [2.6 동적 배열](#26-동적-배열)
  - [2.7 공간 복잡도](#27-공간-복잡도)
- [3. 연결 표현](#3-연결-표현)
  - [3.1 노드 구조](#31-노드-구조)
  - [3.2 배열 표현과의 차이](#32-배열-표현과의-차이)
  - [3.3 배열 대비 장점](#33-배열-대비-장점)
  - [3.4 단점](#34-단점)
- [4. 단일 연결 리스트](#4-단일-연결-리스트)
  - [4.1 구조](#41-구조)
  - [4.2 핵심 연산](#42-핵심-연산)
  - [4.3 체인 클래스와 연산](#43-체인-클래스와-연산)
  - [4.4 헤드 노드가 있는 체인](#44-헤드-노드가-있는-체인)
- [5. 이중 연결 리스트](#5-이중-연결-리스트)
  - [5.1 노드 구조](#51-노드-구조)
  - [5.2 장점](#52-장점)
  - [5.3 절충점](#53-절충점)
  - [5.4 원형 이중 연결 리스트](#54-원형-이중-연결-리스트)
- [6. 원형 리스트](#6-원형-리스트)
  - [6.1 원형 단일 연결 리스트](#61-원형-단일-연결-리스트)
  - [6.2 활용 사례](#62-활용-사례)
  - [6.3 원형 리스트와 헤드 노드](#63-원형-리스트와-헤드-노드)
  - [6.4 원형 리스트의 노드 삭제](#64-원형-리스트의-노드-삭제)
  - [6.5 원형 리스트의 맨 앞에 노드 추가](#65-원형-리스트의-맨-앞에-노드-추가)
  - [6.6 헤드 노드를 이용한 검색](#66-헤드-노드를-이용한-검색)
- [7. 연결 리스트의 응용: 다항식](#7-연결-리스트의-응용-다항식)
  - [7.1 다항식의 표현](#71-다항식의-표현)
  - [7.2 다항식의 덧셈](#72-다항식의-덧셈)
  - [7.3 원형 리스트와 헤드 노드를 이용한 표현](#73-원형-리스트와-헤드-노드를-이용한-표현)
- [8. 연결 스택과 연결 큐](#8-연결-스택과-연결-큐)
- [9. 비교: 배열 vs. 연결 리스트](#9-비교-배열-vs-연결-리스트)
- [10. 부록](#10-부록)
  - [10.1 반복자 디자인 패턴](#101-반복자-디자인-패턴)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 선형 리스트

자료구조에서 데이터를 표현하는 대표적인 방식은 **배열(array)** 을 쓰는 방식과 **링크(link)** 를 쓰는 방식이며, 선형 리스트는 두 방식으로 모두 표현할 수 있다.

### 1.1 정의

**선형 리스트**(또는 순서 리스트)는 $(e_1, e_2, \ldots, e_n)$ 형태의 데이터 객체로, 다음을 만족한다:
- $e_i$는 $i$번째 원소
- $n \geq 0$은 원소의 개수(유한)
- $e_1$은 첫 번째 원소, $e_n$은 마지막 원소

### 1.2 ADT 연산

| 연산 | 설명 |
|------|------|
| `empty()` | 리스트가 비어 있는지 확인 |
| `size()` | 원소의 개수를 반환 |
| `get(index)` | 주어진 인덱스의 원소를 반환 |
| `indexOf(element)` | 첫 번째 출현 위치의 인덱스를 반환 |
| `insert(index, element)` | 주어진 인덱스에 원소를 삽입 |
| `erase(index)` | 주어진 인덱스의 원소를 삭제 |

*표 1. 선형 리스트 ADT의 연산*

---

<br>

## 2. 배열 표현

### 2.1 수식 기반 표현

일차원 배열을 매핑 공식과 함께 사용한다:
$$\text{location}(i) = i - 1 \quad \text{(0-indexed)}$$

원소 $e_i$는 `array[i-1]`에 저장된다.

이 공식은 원소 번호를 1부터 센 경우이다. 리스트에서의 위치를 0부터 세면(0번째 원소, 1번째 원소, ...) 매핑 공식은 $\text{location}(i) = i$가 된다. 여기서 $i$는 리스트에서의 위치이고 $\text{location}(i)$는 배열의 인덱스이다. 예를 들어 길이(`arrayLength`)가 15인 일차원 배열 `element[]`에 크기가 5인 리스트 (5, 2, 4, 8, 1)을 $\text{location}(i) = i$로 저장하면 그림 1의 (a)처럼 `element[0]`부터 `element[4]`까지 차례로 들어간다.

### 2.2 여러 가지 매핑 공식

매핑 공식을 바꾸면 같은 리스트를 배열의 다른 위치에 저장할 수 있다.

- **오른쪽에서 왼쪽으로 저장하는 매핑:** $\text{location}(i) = \text{arrayLength} - i - 1$이다. 리스트 원소를 배열의 오른쪽 끝부터 거꾸로 저장한다. 그림 1의 (b)에서 $\text{location}(4) = 15 - 4 - 1 = 10$이므로 원소 1은 `element[10]`에, 원소 5는 `element[14]`에 있다.
- **순환(wrap around) 매핑:** $\text{location}(i) = (\text{location}(0) + i) \,\%\, \text{arrayLength}$이다. 배열의 임의의 위치에서 시작하여 차례로 저장하다가 배열의 끝에 이르면 배열의 앞으로 돌아간다. 그림 1의 (c)는 $\text{location}(0) = 12$인 경우로, $\text{location}(4) = (12 + 4) \,\%\, 15 = 1$이다.
- **한 칸씩 건너뛰는 매핑:** 원소를 한 칸씩 건너뛰며 인덱스 0, 2, 4, 6, 8에 저장하면(그림 1의 (d)) 매핑 공식은 $\text{location}(i) = 2i$이다.

```text
           0  1  2  3  4  5  6  7  8  9 10 11 12 13 14
(a)       [5][2][4][8][1][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
(b)       [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][1][8][4][2][5]
(c)       [8][1][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][5][2][4]
(d)       [5][ ][2][ ][4][ ][8][ ][1][ ][ ][ ][ ][ ][ ]
```

*그림 1. 리스트 (5, 2, 4, 8, 1)을 길이 15인 배열에 저장하는 네 가지 매핑*

### 2.3 기본 표현: element와 listSize

가장 단순한 표현은 다음 두 규칙을 따른다.

1. 리스트의 원소 $i$(0부터 셈)를 `element[i]`에 둔다.
2. 변수 `listSize`에 현재 원소 수를 기록한다.

이후의 배열 연산은 이 표현을 가정한다.

### 2.4 연산 복잡도

| 연산 | 시간 복잡도 |
|------|-------------|
| `get(index)` | $O(1)$ |
| `indexOf(element)` | $O(n)$ |
| `insert(index, element)` | $O(n)$ (이동 필요) |
| `erase(index)` | $O(n)$ (이동 필요) |

*표 2. 배열 표현의 연산별 시간 복잡도*

### 2.5 삽입 연산

위치 $k$에 삽입하려면 원소 $k, k+1, \ldots, n-1$을 오른쪽으로 한 칸씩 이동해야 한다:

```cpp
// Insert element at index k
for (int i = size - 1; i >= k; i--)
    arr[i + 1] = arr[i];  // Shift right
arr[k] = element;
size++;
```

최악 경우 (위치 0에 삽입): $O(n)$ 이동. 최선 경우 (끝에 삽입): $O(1)$. 코드의 `arr`와 `size`는 각각 `element`와 `listSize`에 해당한다.

```text
listSize = 5    [a][b][c][d][e][ ][ ][ ]
insert(1, g)
listSize = 6    [a][g][b][c][d][e][ ][ ]
```

*그림 2. insert(1, g) 전후의 배열과 listSize*

`insert(1, g)`는 인덱스 1부터 끝까지의 원소 b, c, d, e를 한 칸씩 오른쪽으로 옮긴 뒤 `element[1]`에 g를 넣고 `listSize`를 6으로 늘린다. 원소 삭제(`erase`)는 반대로 삭제한 위치 뒤의 원소를 한 칸씩 왼쪽으로 옮기고 `listSize`를 1 줄인다.

### 2.6 동적 배열

리스트에 원소가 몇 개 들어올지 모르면 배열의 초기 길이를 정하고 필요할 때 동적으로 늘려야 한다. 현재 배열 `element[]`의 길이는 변수 `arrayLength`에 저장한다.

배열이 가득 찼을 때 **두 배 크기의 새 배열**을 할당하고 원소를 복사한다:
- 개별 최악 경우: $O(n)$
- 삽입당 분할 상환 비용: $O(1)$

### 2.7 공간 복잡도

프로그램을 끝까지 실행하는 데 필요한 공간은 입력 크기 $n$에 따라 달라진다. 크기가 $n$인 배열 `element[n]`은 $n$에 비례하는 공간을 쓴다.

```text
int i;                  // O(1)
create B[n];            // O(n)
for i = 1 to n
    B[i] = A[i];
// Total: O(n + 1) = O(n)
```

정수 변수 `i`가 $O(1)$, 배열 `B`가 $O(n)$의 공간을 쓰므로 전체 공간은 $O(n + 1) = O(n)$이다. 반복문 자체는 추가 공간을 쓰지 않는다.

```text
int i, j;               // O(2)
create B[n, n];         // O(n^2)
for i = 1 to n
    for j = 1 to n
        B[i, j] = A[i];
// Total: O(n^2 + 2) = O(n^2)
```

이차원 배열 `B[n, n]`은 $n^2$개의 원소를 담으므로 전체 공간은 $O(n^2 + 2) = O(n^2)$이다. 원소가 4바이트 정수이면 $4n^2$바이트이다.

---

<br>

## 3. 연결 표현

### 3.1 노드 구조

연결 표현은 다음과 같이 데이터를 나타낸다.

1. 각 원소를 **셀(cell)** 또는 **노드(node)** 에 담는다.
2. 각 노드는 관련된 다른 노드의 위치를 명시적인 정보로 가진다.
3. 다른 노드의 위치를 나타내는 이 명시적인 정보를 **링크(link)** 또는 **포인터(pointer)** 라고 한다.

각 노드는 다음을 포함한다:
- **데이터 필드**: 원소를 저장
- **링크(포인터) 필드**: 다음 노드를 가리킴

```cpp
template <typename T>
struct Node {
    T data;
    Node<T>* next;
    Node(const T& d, Node<T>* n = nullptr) : data(d), next(n) {}
};
```

> **[컴퓨터프로그래밍]** C++의 템플릿(`template <typename T>`)은 자료형을 매개변수로 받아 같은 코드를 여러 자료형에 쓰게 하는 기능이고, `new`는 실행 중에 힙(자유 저장소)에 객체를 만들어 그 주소를 돌려주며 `delete`는 그 메모리를 반환한다. 연결 표현은 노드가 필요할 때마다 `new`로 만들고 더 쓰지 않는 노드를 `delete`로 반환하므로, 이 두 연산이 미리 크기를 정하지 않는 동적 구조의 바탕이 된다.

### 3.2 배열 표현과의 차이

배열 표현에서는 원소의 위치를 매핑 공식으로 계산하므로 위치 정보를 따로 저장하지 않는다. 연결 표현에서는 다음 원소의 위치를 노드마다 링크로 명시적으로 저장한다. 그래서 연결 표현은 원소를 메모리의 아무 곳에나 둘 수 있지만, $i$번째 원소에 접근하려면 첫 노드부터 링크를 따라가야 한다.

### 3.3 배열 대비 장점

- 동적 크기 (사전 할당 불필요)
- 알려진 위치(앞 노드를 알고 있는 경우)에서의 효율적인 삽입/삭제: $O(1)$
- 미사용 용량으로 인한 공간 낭비 없음

### 3.4 단점

- 임의 접근 불가: 원소 $i$에 도달하는 데 $O(n)$
- 포인터를 위한 추가 메모리
- 캐시 비친화적 (노드가 메모리에 분산)

> **[컴퓨터구조]** 캐시는 최근에 접근한 주소와 그 주변의 데이터를 블록 단위로 가져와 두는 작고 빠른 메모리이다. 연속된 주소에 놓인 배열은 한 번 가져온 블록을 이웃한 원소들이 함께 쓰지만(공간 지역성), 메모리 곳곳에 흩어진 노드는 링크를 따라갈 때마다 다른 블록을 가져와야 하므로 같은 $O(n)$ 순회라도 연결 리스트가 배열보다 느린 경우가 많다.

---

<br>

## 4. 단일 연결 리스트

### 4.1 구조

$L = (e_1, e_2, \ldots, e_n)$을 단일 연결 리스트로 표현하면 각 원소 $e_i$를 별도의 노드에 담고, 각 노드는 선형 리스트의 다음 원소를 찾는 데 쓰는 링크 필드를 정확히 하나 가진다. 마지막 노드 $e_n$은 연결할 노드가 없으므로 링크 필드가 `NULL`이다. 이 구조를 **체인(chain)** 이라고도 한다.

```mermaid
graph LR
    head --> n1["data | next"]
    n1 --> n2["data | next"]
    n2 --> n3["data | next"]
    n3 --> null["nullptr"]
```

*그림 3. 단일 연결 리스트(체인)의 구조*

### 4.2 핵심 연산

**앞에 삽입**: $O(1)$
```cpp
Node<T>* newNode = new Node<T>(value);
newNode->next = head;
head = newNode;
```

**앞에서 삭제**: $O(1)$
```cpp
Node<T>* temp = head;
head = head->next;
delete temp;
```

**검색**: $O(n)$
```cpp
Node<T>* curr = head;
while (curr != nullptr) {
    if (curr->data == target) return curr;
    curr = curr->next;
}
return nullptr;
```

**주어진 노드 뒤에 삽입**: $O(1)$
```cpp
Node<T>* newNode = new Node<T>(value);
newNode->next = prev->next;
prev->next = newNode;
```

### 4.3 체인 클래스와 연산

체인을 클래스로 구현하면 노드 클래스 `ChainNode`와 체인 클래스 `Chain`을 둔다. 노드의 링크 필드 이름은 `link`이며 3.1절 `Node`의 `next`와 같은 역할을 한다. `first`는 첫 노드를 가리키고, `listSize`는 원소 수이다.

```cpp
template <class T>
class ChainNode {
public:
    T data;               // data field
    ChainNode<T>* link;   // link field
};

template <class T>
class Chain {
public:
    Chain() { first = NULL; listSize = 0; }
    ~Chain();
    int Length() const;
    bool Find(int k, T& x) const;
    int Search(const T& x) const;
    void Insert(int k, const T& x);
    bool Delete(int k, T& x);
private:
    void checkIndex(int Index) const;
    ChainNode<T>* first;  // pointer to the first node
    int listSize;         // number of elements
};
```

**소멸자 `~Chain`.** 소멸자는 체인의 모든 노드 메모리를 반환한다. 다음은 헤드 노드(4.4절)가 없는 체인의 소멸자이다. `next`는 `first->link`가 가리키는 다음 노드의 주소를 임시로 저장하고, 첫 노드를 삭제한 뒤 다음 노드를 새 첫 노드로 삼는다. 시간 복잡도는 체인의 길이 $n$에 대해 $O(n)$이다.

```cpp
template <class T>
Chain<T>::~Chain()
{
    ChainNode<T> *next;    // holds a pointer to the next node
    while (first->link) {
        next = first->link;  // next temporarily stores the address of the node that first->link points to
        delete first;        // the first node is deleted
        first = next;        // then the next node becomes the new first node
    }
}
```

> **참고:** **반복 조건의 오류.** 위 코드의 조건 `first->link`는 첫 노드에 다음 노드가 있는 동안만 반복하므로 마지막 노드를 삭제하지 못하고, 체인이 비어 있으면(`first`가 `NULL`) 널 포인터를 역참조한다. 노드 3개인 체인에서 실행하면 2개만 삭제된다. 조건을 `first != NULL`로 고친 구현은 다음과 같다.

```cpp
// Corrected implementation: deletes up to the last node and is safe for an empty chain
template <class T>
Chain<T>::~Chain()
{
    ChainNode<T> *next;
    while (first != NULL) {
        next = first->link;
        delete first;
        first = next;
    }
}
```

**`Length`.** 첫 노드부터 `NULL`을 만날 때까지 노드 수를 센다. 시간 복잡도는 $O(n)$이다.

```cpp
template <class T>
int Chain<T>::Length() const
{
    ChainNode<T> *current = first;
    int len = 0;
    while (current) {
        len++;
        current = current->link;
    }
    return len;
}
```

**`checkIndex`.** `Index`가 0과 `listSize-1` 사이에 있는지 검사한다. 조건 `Index < 0 || Index >= listSize`가 참이면 그 인덱스는 존재하지 않고, 거짓이면 존재한다. 시간 복잡도는 $O(1)$이다.

```cpp
template <class T>
void Chain<T>::checkIndex(int Index) const
{ // Verify that Index is between 0 and listSize-1.
    if (Index < 0 || Index >= listSize)
    {
        cout << "This index does not exist";   // Print
    }
}
```

**`Find`.** 인덱스 `k`의 원소가 있으면 그 값을 `x`에 담는다. 첫 노드에서 링크를 `k`번 따라가므로 시간 복잡도는 $O(k)$이다.

```cpp
template <class T>
bool Chain<T>::Find(int k, T& x) const
{ // Set x to the element at index k in the list if it exists
  // Throw illegal index exception if no such element exists
    checkIndex(k);

    // move to desired node
    ChainNode<T>* current = first;
    for (int i = 0; i < k; i++)
        current = current->link;   // move to the next node
    x = current->data;             // save the data of the node at index k in x
    return true;                   // should return true if the element exists, false otherwise
}
```

> **참고:** **범위 검사 뒤에도 계속되는 `Find`.** `checkIndex`는 주석과 달리 예외를 던지지 않고 메시지만 출력할 뿐 `Find`를 멈추지 않으므로, 범위를 벗어난 `k`에서도 `Find`는 반복문을 계속 실행하여 `NULL`인 `current`를 역참조한다. 주석에 적힌 대로 원소가 없으면 `false`를 반환하도록 `checkIndex`가 검사 결과를 돌려주게 고친 구현은 다음과 같다.

```cpp
// Corrected implementation: returns false when out of range
template <class T>
bool Chain<T>::checkIndex(int Index) const
{
    if (Index < 0 || Index >= listSize) {
        cout << "This index does not exist" << endl;
        return false;
    }
    return true;
}

template <class T>
bool Chain<T>::Find(int k, T& x) const
{
    if (!checkIndex(k)) return false;
    ChainNode<T>* current = first;
    for (int i = 0; i < k; i++)
        current = current->link;
    x = current->data;
    return true;
}
```

이 구현을 쓰려면 클래스 선언의 `checkIndex`도 `bool checkIndex(int Index) const;`로 바꾼다.

**`Search`.** 값 `x`를 찾아 그 위치(인덱스)를 반환하고, 없으면 -1을 반환한다. 시간 복잡도는 $O(n)$이다. `Find`는 위치 `k`가 주어지면 그 원소의 값을 찾고($`O(k)`$), `Search`는 값 `x`가 주어지면 그 위치를 찾는다는 점이 다르다.

```cpp
template <class T>
int Chain<T>::Search(const T& x) const
{ // Locate x and return its position if found else return -1
  // search the chain for x
    ChainNode<T>* current = first;
    int index = 0; // index of current
    while (current != NULL && current->data != x)
    { // move to the next node
        current = current->link;
        index++;
    }
    // make sure we found matching element
    if (current == NULL)
        return -1;
    else
        return index;
}
```

**`Delete`.** 체인에서 네 번째 원소를 삭제하려면 세 번째와 네 번째 노드를 찾고, 세 번째 노드를 다섯 번째 노드에 연결한 뒤, 네 번째 노드를 해제하여 다시 쓸 수 있게 한다.

```mermaid
graph TB
    subgraph s1 ["삭제 전"]
        direction LR
        first1["first"] --> a20["20"]
        a20 --> a10["10"]
        a10 --> a30["30"]
        a30 --> a80["80"]
        a80 --> a11["11"]
        a11 --> n1["NULL"]
    end
    subgraph s2 ["삭제 후"]
        direction LR
        first2["first"] --> b20["20"]
        b20 --> b10["10"]
        b10 --> b30["30"]
        b30 --> b11["11"]
        b11 --> n2["NULL"]
        b80["80 (해제)"]
    end
    s1 ~~~ s2
```

*그림 4. 체인에서 네 번째 원소 80을 삭제하는 과정*

다음은 이 과정을 인덱스 `k`(네 번째 원소는 `k = 3`)에 대해 구현한 것이다. 첫 노드를 삭제할 때는 앞 노드가 없으므로 `first`를 바꾼다.

```cpp
template <class T>
bool Chain<T>::Delete(int k, T& x)
{ // store the element at index k in x and delete it
    if (!checkIndex(k)) return false;
    ChainNode<T>* del;
    if (k == 0) {                    // delete the first node
        del = first;
        first = first->link;
    }
    else {
        ChainNode<T>* p = first;     // locate the node before the one to delete
        for (int i = 1; i < k; i++)
            p = p->link;
        del = p->link;
        p->link = del->link;         // link the preceding node to the node after the deleted one
    }
    x = del->data;
    delete del;                      // free the node so that it becomes available for reuse
    listSize--;
    return true;
}
```

**`Insert`.** 체인의 $k$번째 원소 뒤에 새 원소를 삽입하려면 $k$번째 노드를 찾고, 새 노드의 링크가 $k$번째 노드의 링크를 가리키게 한 뒤, $k$번째 노드의 링크가 새 노드를 가리키게 한다. $k = 0$이면 새 노드가 첫 노드가 되므로 새 노드의 링크가 기존 첫 노드를 가리키고 `first`가 새 노드를 가리킨다. 새 원소는 $k$개의 원소 뒤에 놓이므로 인덱스가 $k$가 된다.

```mermaid
graph TB
    subgraph s1 ["k = 0"]
        direction LR
        first1["first"] --> new1["new"]
        new1 --> e1["e1"]
        e1 --> e2["e2"]
        e2 --> d1["..."]
    end
    subgraph s2 ["k > 0"]
        direction LR
        first2["first"] --> d2["..."]
        d2 --> kth["k번째 노드"]
        kth --> new2["new"]
        new2 --> k1["k+1번째 노드"]
        k1 --> d3["..."]
    end
    s1 ~~~ s2
```

*그림 5. 체인의 맨 앞(k = 0)과 k번째 노드 뒤(k > 0)에 삽입한 결과*

```cpp
template <class T>
void Chain<T>::Insert(int k, const T& x)
{ // insert x at index k (place it after k elements)
    if (k < 0 || k > listSize) {
        cout << "Bad insert index" << endl;
        return;
    }
    ChainNode<T>* newNode = new ChainNode<T>;
    newNode->data = x;
    if (k == 0) {                    // insert at the front
        newNode->link = first;
        first = newNode;
    }
    else {
        ChainNode<T>* p = first;     // locate the kth node (index k-1)
        for (int i = 1; i < k; i++)
            p = p->link;
        newNode->link = p->link;     // new node's link points to kth node's link
        p->link = newNode;           // kth node's link now points to the new node
    }
    listSize++;
}
```

**사용 예.** 다음 프로그램은 체인에 10, 20, 30, 40, 50을 차례로 삽입하고 길이를 출력한 뒤 인덱스 `index`의 원소를 찾는다. `Find`와 `checkIndex`는 고친 구현을 쓴다.

```cpp
int main() {
    Chain<int> chain;

    chain.Insert(0, 10); // insert element at index 0
    chain.Insert(1, 20); // insert element at index 1
    chain.Insert(2, 30); // insert element at index 2
    chain.Insert(3, 40); // insert element at index 3
    chain.Insert(4, 50); // insert element at index 4

    cout << "Chain length: " << chain.Length() << endl; // print

    int x;
    int index = 8;
    if (chain.Find(index, x)) {
        cout << "Index#" << index << " Element found: " << x << endl; // print
    }
}
```

`index = 8`처럼 체인 길이를 벗어나면 다음과 같이 출력한다.

```text
Chain length: 5
This index does not exist
```

`index = 3`처럼 체인 길이 안에 있으면 다음과 같이 출력한다.

```text
Chain length: 5
Index#3 Element found: 40
```

### 4.4 헤드 노드가 있는 체인

체인의 맨 앞에 데이터를 담지 않는 **헤드 노드(head node)** 를 두기도 한다. 포인터 `first`는 헤드 노드를 가리키고 헤드 노드의 링크가 체인의 첫 노드를 가리킨다. `first`는 항상 헤드 노드를 가리키며 헤드 노드는 삭제되지 않는다. 체인의 첫 노드가 바뀌면 헤드 노드의 링크를 새 첫 노드로 바꾸므로, 첫 노드의 삽입과 삭제를 다른 위치와 같은 방법으로 처리할 수 있다.

```mermaid
graph LR
    first --> h["0 (헤드 노드)"]
    del --> h
    h --> n3["3"]
    n3 --> n2["2"]
    n2 --> n1["1"]
    n1 --> n2b["2"]
    n2b --> n4["4"]
    n4 --> n6["6"]
    n6 --> null["NULL"]
```

*그림 6. 헤드 노드가 있는 체인과 소멸자의 포인터 del*

헤드 노드가 있는 체인의 소멸자는 다음과 같다. 헤드 노드가 없는 소멸자와 달리 포인터 `del`이 삭제할 노드를 가리키고, `first`는 끝까지 헤드 노드를 가리킨 채 남는다.

```cpp
template <class T>
Chain<T>::~Chain()
{
    ChainNode<T> *del = first->link;   // (1) select the target node to delete
    while (first->link) {
        first->link = del->link;       // (2) select a new first node before deleting the target
        delete del;                    // (3) delete the target node
        del = first->link;             // (1) select the next target node to delete
    }
}
```

그림 6에서 첫 단계는 `del`이 가리키는 노드 3을 고르고(1), 헤드 노드의 링크를 노드 2로 바꾼 뒤(2), 노드 3을 삭제한다(3). 이를 반복하여 데이터 노드 6개를 모두 삭제하면 `first->link`가 `NULL`이 되어 반복이 끝난다. 헤드 노드 자체도 반환하려면 반복이 끝난 뒤 `delete first;`를 실행한다.

---

<br>

## 5. 이중 연결 리스트

### 5.1 노드 구조

**이중 연결 리스트(doubly linked list)** 는 각 노드가 두 포인터 left와 right를 가지는 노드들의 순서 있는 수열이다. 다음 `DNode`의 `prev`와 `next`가 각각 left와 right에 해당한다.

```cpp
template <typename T>
struct DNode {
    T data;
    DNode<T>* prev;
    DNode<T>* next;
};
```

```mermaid
graph LR
    LeftEnd --> n1["1"]
    RightEnd --> n4["4"]
    n1 --> null1["NULL"]
    n1 <--> n2["2"]
    n2 <--> n3["3"]
    n3 <--> n4
    n4 --> null2["NULL"]
```

*그림 7. 이중 연결 리스트와 두 끝 노드 LeftEnd, RightEnd*

가장 왼쪽 노드(LeftEnd)는 left가 `NULL`이고 가장 오른쪽 노드(RightEnd)는 right가 `NULL`이므로, 이 값으로 두 끝 노드를 구별한다.

### 5.2 장점

- 양방향 순회 가능
- 알려진 노드의 삭제가 $O(1)$ (앞 노드를 찾을 필요 없음)
- 실행 취소 연산, 브라우저 히스토리 등에 유용

### 5.3 절충점

노드당 추가 포인터(더 많은 메모리)가 필요하지만, 양방향 순회와 더 간단한 삭제가 가능하다.

### 5.4 원형 이중 연결 리스트

**원형 이중 연결 리스트(circular doubly linked list)** 에서는 왼쪽 끝이나 오른쪽 끝, 또는 양쪽에 헤드 노드를 추가할 수 있다. 헤드 노드가 없는 비어 있지 않은 원형 이중 연결 리스트에서는 다음이 성립한다.

- `LeftEnd->left`는 가장 오른쪽 노드를 가리킨다(곧 RightEnd와 같다).
- `RightEnd->right`는 가장 왼쪽 노드를 가리킨다(곧 LeftEnd와 같다).

헤드 노드를 왼쪽 끝에만 두면 헤드 노드의 right가 첫 데이터 노드를, left가 마지막 데이터 노드를 가리키고, 첫 데이터 노드의 left와 마지막 데이터 노드의 right는 헤드 노드를 가리킨다. 빈 리스트는 헤드 노드 하나로 이루어지며, 헤드 노드의 left와 right가 모두 자기 자신을 가리킨다.

```mermaid
graph LR
    head["head"] <--> n2["2"]
    n2 <--> n7["7"]
    n7 <--> n1["1"]
    n1 <--> n8["8"]
    n8 <--> head
```

*그림 8. 왼쪽 끝에 헤드 노드가 있는 원형 이중 연결 리스트*

---

<br>

## 6. 원형 리스트

### 6.1 원형 단일 연결 리스트

마지막 노드의 `next` 포인터가 `nullptr` 대신 첫 번째 노드를 다시 가리킨다.

### 6.2 활용 사례

- 라운드 로빈 스케줄링
- 원형 버퍼
- Josephus 문제(Josephus problem)

### 6.3 원형 리스트와 헤드 노드

체인을 쓰는 프로그램은 다음 두 방법 중 하나 또는 둘을 함께 써서 더 단순하게 만들거나 더 빠르게 할 수 있다.

1. 선형 리스트를 체인 대신 **단일 연결 원형 리스트**(줄여서 **원형 리스트**)로 표현한다. 어느 노드에서 시작하든 다른 모든 노드에 도달할 수 있다.
2. 맨 앞에 **헤드 노드**라는 노드를 추가한다. 삽입과 삭제가 단순해진다.

```mermaid
graph TB
    subgraph s1 ["(a) 원형 리스트"]
        direction LR
        first1["first"] --> e1["e1"]
        e1 --> e2["e2"]
        e2 --> e3["e3"]
        e3 --> d1["..."]
        d1 --> en["en"]
        en --> e1
    end
    subgraph s2 ["(b) 헤드 노드가 있는 원형 리스트"]
        direction LR
        first2["first"] --> h2["head"]
        h2 --> f1["e1"]
        f1 --> f2["e2"]
        f2 --> d2["..."]
        d2 --> fn["en"]
        fn --> h2
    end
    subgraph s3 ["(c) 헤드 노드가 있는 빈 리스트"]
        direction LR
        first3["first"] --> h3["head"]
        h3 --> h3
    end
    s1 ~~~ s2
    s2 ~~~ s3
```

*그림 9. 원형 리스트, 헤드 노드가 있는 원형 리스트, 빈 리스트*

원형 리스트에도 단점이 있다. 리스트의 끝을 `NULL`로 알 수 없으므로 순회를 끝내는 조건을 시작 노드와 비교하여 정해야 하며, 조건을 잘못 쓰면 무한 루프에 빠진다. 또 리스트의 이름이 첫 노드를 가리키면 맨 앞에 삽입할 때 마지막 노드의 링크를 바꾸기 위해 마지막 노드까지 이동해야 한다(6.5절).

### 6.4 원형 리스트의 노드 삭제

다음은 헤드 노드가 있는 원형 리스트에서 노드를 하나씩 삭제하는 소멸자이다. 데이터 노드를 모두 삭제하면 헤드 노드의 링크가 자기 자신을 가리키므로 `del`이 `first`와 같아져 반복이 끝난다.

```cpp
template <class T>
CircularList<T>::~CircularList()
{
    ChainNode<T> *del = first->link;   // (1) select a target node to delete
    while (del != first) {             // exit when the target node becomes the head node
        first->link = del->link;       // (2) select a new first node before deleting the target
        delete del;                    // (3) delete the target node
        del = first->link;             // (1) select a next target node to delete
    }
}
```

### 6.5 원형 리스트의 맨 앞에 노드 추가

원형 리스트의 맨 앞에 새 노드를 삽입하려면 마지막 노드의 링크를 바꿔야 한다. 리스트의 이름(포인터)이 첫 노드를 가리키면 마지막 노드를 찾기 위해 리스트 전체를 따라가야 하므로, 원형 리스트의 이름이 마지막 노드를 가리키게 하는 편이 편리하다. 그러면 첫 노드는 `last->link`로 바로 얻는다.

```mermaid
graph TB
    subgraph s1 ["이름이 첫 노드를 가리킬 때"]
        direction LR
        a1["a"] --> x1["x1"]
        x1 --> x2["x2"]
        x2 --> x3["x3"]
        x3 --> x1
    end
    subgraph s2 ["이름이 마지막 노드를 가리킬 때"]
        direction LR
        a2["a"] ~~~ y1["x1"]
        y1 --> y2["x2"]
        y2 --> y3["x3"]
        y3 --> y1
        a2 --> y3
    end
    s1 ~~~ s2
```

*그림 10. 원형 리스트의 이름이 첫 노드를 가리킬 때와 마지막 노드를 가리킬 때*

```cpp
typedef struct listNode *listPointer;
struct listNode {
    int data;
    listPointer link;
};

void insertFront(listPointer *last, listPointer node)
{ // insert node at the front of a circular list (*last is the last node)
    if (!(*last)) {                 // empty list
        *last = node;
        node->link = node;
    }
    else {
        node->link = (*last)->link;   // (1) the new node points to the current first node
        (*last)->link = node;         // (2) the last node points to the new node
    }
}
```

빈 리스트이면 새 노드가 자기 자신을 가리키게 하고 `*last`가 새 노드를 가리키게 한다. 그렇지 않으면 (1) 새 노드의 링크가 현재 첫 노드(`(*last)->link`)를 가리키게 하고, (2) 마지막 노드의 링크가 새 노드를 가리키게 한다. 마지막 노드를 찾을 필요가 없으므로 시간 복잡도는 $O(1)$이다. 3, 2, 1을 차례로 맨 앞에 삽입하면 리스트는 1, 2, 3이 되고 `last`는 3을 가리킨다.

### 6.6 헤드 노드를 이용한 검색

헤드 노드가 있는 원형 리스트는 체인보다 적은 비교로 검색한다. 다음 두 함수는 위치를 1부터 세고, 찾지 못하면 0을 반환한다.

```cpp
template<class T>
int Chain<T>::Search(const T& x) const
{
    ChainNode<T> *current = first;
    int index = 1; // index of current
    while (current && current->data != x) {
        current = current->link;
        index++;
    }
    if (current) return index;
    return 0;
}
```

```cpp
template<class T>
int CircularList<T>::Search(const T& x) const
{
    ChainNode<T> *current = first->link;
    int index = 1; // index of current
    first->data = x; // put x in head node
    while (current->data != x) {
        current = current->link;
        index++;
    }
    // are we at head?
    return ((current == first) ? 0 : index);
}
```

체인의 검색은 반복마다 `current`가 `NULL`이 아닌지와 `current->data`가 `x`와 다른지 두 가지를 검사한다. 원형 리스트의 검색은 찾는 값 `x`를 헤드 노드의 `data`에 넣어 두므로(이런 값을 **감시값(sentinel)** 이라 한다) `x`가 리스트에 없어도 헤드 노드에서 반드시 멈춘다. 따라서 반복마다 검사가 하나로 줄어든다. 반복이 헤드 노드에서 멈추면 `x`가 없다는 뜻이므로 0을 반환한다. 이 두 함수는 위치를 1부터 세고 실패하면 0을 반환한다는 점에서 4.3절의 `Search`(0부터 세고 실패하면 -1 반환)와 다르다.

---

<br>

## 7. 연결 리스트의 응용: 다항식

### 7.1 다항식의 표현

다항식의 각 항을 노드 하나로 나타낸다. 노드는 계수(data field 1), 지수(data field 2), 링크(link field)의 세 필드를 가지며, 항은 지수의 내림차순으로 연결한다.

```mermaid
graph TB
    subgraph s1 ["a = 3x^14 + 2x^8 + 1"]
        direction LR
        a["a"] --> a1["3 | 14"]
        a1 --> a2["2 | 8"]
        a2 --> a3["1 | 0"]
        a3 --> na["NULL"]
    end
    subgraph s2 ["b = 8x^14 - 3x^10 + 10x^6"]
        direction LR
        b["b"] --> b1["8 | 14"]
        b1 --> b2["-3 | 10"]
        b2 --> b3["10 | 6"]
        b3 --> nb["NULL"]
    end
    s1 ~~~ s2
```

*그림 11. 다항식 a와 b의 연결 리스트 표현*

### 7.2 다항식의 덧셈

두 다항식을 더하려면 `a`와 `b`가 가리키는 노드부터 시작하여 항을 차례로 비교한다.

1. 두 항의 지수가 같으면 두 계수를 더해 결과의 새 항을 만들고, `a`와 `b`를 모두 다음 항으로 옮긴다. 계수의 합이 0이면 항을 만들지 않는다.
2. `a`의 현재 항의 지수가 `b`의 현재 항의 지수보다 작으면 `b`의 항을 복제하여 결과 `d`에 붙이고, `b`를 다음 항으로 옮긴다.
3. `a->expon > b->expon`이면 `a`에 대해 같은 동작을 한다.

한쪽 리스트가 끝나면 다른 쪽에 남은 항을 차례로 `d`에 붙인다.

| 단계 | `a`의 현재 항 | `b`의 현재 항 | 비교 | `d`에 붙는 항 |
|------|------|------|------|------|
| 1 | $3x^{14}$ | $8x^{14}$ | $14 = 14$ | $11x^{14}$ |
| 2 | $2x^8$ | $-3x^{10}$ | $8 < 10$ | $-3x^{10}$ |
| 3 | $2x^8$ | $10x^6$ | $8 > 6$ | $2x^8$ |
| 4 | $1$ | $10x^6$ | $0 < 6$ | $10x^6$ |
| 5 | $1$ | (끝) | `b`가 끝남 | $1$ |

*표 3. a와 b를 더하는 과정*

결과는 $d = 11x^{14} - 3x^{10} + 2x^8 + 10x^6 + 1$이다. 매 단계에서 `a`나 `b` 중 적어도 하나가 다음 항으로 이동하므로, `a`와 `b`의 항 수를 각각 $m$, $n$이라 하면 시간 복잡도는 $O(m + n)$이다.

> **참고:** **정렬된 두 체인의 병합.** 다항식의 덧셈은 지수의 내림차순으로 정렬된 두 리스트를 한 번씩 훑어 정렬된 리스트 하나를 만드는 병합(merge)의 한 예이다. 오름차순으로 정렬된 두 체인의 병합도 같은 방법으로 한다. 두 체인의 현재 노드에 담긴 원소를 비교하여 원소가 작은 노드를 결과 체인의 끝에 붙이고 그 체인에서 한 노드 전진하며, 한쪽 체인이 끝나면 다른 체인의 남은 노드를 그대로 잇는다. 새 노드를 만들지 않고 링크만 바꾸어 붙이면 추가 공간은 $O(1)$이고, 두 체인의 길이를 $m$, $n$이라 하면 시간은 $O(m + n)$이다.

### 7.3 원형 리스트와 헤드 노드를 이용한 표현

마지막 노드의 링크가 첫 노드를 가리키게 하면(원형 리스트) 다항식의 모든 노드를 더 효율적으로 해제할 수 있다. 다항식 $\text{ptr} = 3x^{14} + 2x^8 + 1$을 원형 리스트로 나타내면 마지막 항 1의 노드가 첫 항 $3x^{14}$의 노드를 가리킨다. 참고로 **체인(chain)** 은 마지막 노드의 링크가 `NULL`인 단일 연결 리스트이다.

더 이상 쓰지 않는 노드는 해제하여 나중에 다시 쓸 수 있게 하며, 해제된 노드들을 체인으로 모아 관리한다. 원형 리스트는 마지막 노드를 따라가지 않고도 리스트 전체를 이 해제된 노드의 체인에 상수 시간에 이어 붙일 수 있다.

영 다항식(zero polynomial)이라는 특수한 경우를 피하기 위해 각 다항식에 헤드 노드를 하나 추가하기도 한다. 헤드 노드의 `expon`과 `coef` 필드는 의미가 없으며, 아래 그림에서는 실제 항과 겹치지 않는 지수 -1을 넣었다.

```mermaid
graph TB
    subgraph s1 ["영 다항식"]
        direction LR
        a1["a"] --> h1["- | -1"]
        h1 --> h1
    end
    subgraph s2 ["a = 3x^14 + 2x^8 + 1"]
        direction LR
        a2["a"] --> h2["- | -1"]
        h2 --> p1["3 | 14"]
        p1 --> p2["2 | 8"]
        p2 --> p3["1 | 0"]
        p3 --> h2
    end
    s1 ~~~ s2
```

*그림 12. 헤드 노드가 있는 원형 리스트로 나타낸 다항식*

---

<br>

## 8. 연결 스택과 연결 큐

여러 개의 스택과 큐가 함께 존재할 때는 이들을 배열에 효율적으로 순차 표현할 방법이 없다. 연결 표현을 쓰면 각 스택과 큐가 필요한 만큼만 노드를 쓴다. 또 링크의 방향 덕분에 스택과 큐 모두 노드의 삽입과 삭제가 쉽다.

```mermaid
graph TB
    subgraph s1 ["(a) 연결 스택 (LIFO)"]
        direction LR
        top --> a1[" "]
        a1 --> a2[" "]
        a2 --> a3["..."]
        a3 --> a4[" "]
        a4 --> na["NULL"]
    end
    subgraph s2 ["(b) 연결 큐 (FIFO)"]
        direction LR
        front --> b1[" "]
        b1 --> b2[" "]
        b2 --> b3["..."]
        b3 --> b4[" "]
        b4 --> nb["NULL"]
        rear --> b4
    end
    s1 ~~~ s2
```

*그림 13. 연결 스택과 연결 큐*

연결 스택은 `top`에서 삽입과 삭제를 하므로 나중에 들어온 원소가 먼저 나가고(후입선출, LIFO), 연결 큐는 `rear`에서 삽입하고 `front`에서 삭제하므로 먼저 들어온 원소가 먼저 나간다(선입선출, FIFO). 배열과 체인 중 어느 쪽이 더 효율적인지는 사용 방식에 따라 다르다. 두 표현 모두 스택과 큐의 삽입과 삭제를 $O(1)$에 할 수 있지만(배열로 큐를 만들 때는 원형 배열을 쓴다), 배열은 연속된 메모리를 써 캐시 성능이 좋은 대신 용량을 미리 정하거나 늘려야 하고, 체인은 노드마다 링크 공간이 더 들지만 크기 제한 없이 필요한 만큼만 노드를 쓴다. 스택은 5강, 큐는 6강에서 자세히 다룬다.

---

<br>

## 9. 비교: 배열 vs. 연결 리스트

| 특성 | 배열 | 연결 리스트 |
|------|------|-------------|
| 인덱스 접근 | $O(1)$ | $O(n)$ |
| 앞에 삽입 | $O(n)$ | $O(1)$ |
| 끝에 삽입 | $O(1)$ 분할 상환 | 꼬리 포인터 있으면 $O(1)$ |
| 중간에 삽입 | $O(n)$ | 위치를 찾은 후 $O(1)$ |
| 앞에서 삭제 | $O(n)$ | $O(1)$ |
| 메모리 오버헤드 | 원소당 없음 (연속), 미사용 용량은 생길 수 있음 | 노드당 추가 포인터 |
| 캐시 성능 | 우수 | 나쁨 |
| 메모리 할당 | 연속 블록 | 분산 |

*표 4. 배열과 연결 리스트의 비교*

---

<br>

## 10. 부록

### 10.1 반복자 디자인 패턴

반복자(Iterator)는 배열과 연결 리스트 모두를 순회하는 통일된 방법을 제공한다:

```cpp
template <typename T>
class LinkedListIterator {
    Node<T>* current;
public:
    LinkedListIterator(Node<T>* node) : current(node) {}
    T& operator*() { return current->data; }
    LinkedListIterator& operator++() { current = current->next; return *this; }
    bool operator!=(const LinkedListIterator& other) { return current != other.current; }
};
```

---

<br>

## 요약

| 개념 | 핵심 요약 |
|------|------------|
| 선형 리스트 | 원소 $(e_1, \ldots, e_n)$의 순서 있는 모음이며, 배열이나 링크로 표현한다. |
| 배열 | 매핑 공식으로 위치를 계산하므로 직접 접근은 $O(1)$이지만, 삽입과 삭제는 원소 이동 때문에 $O(n)$이다. |
| 매핑 공식 | $i$, $\text{arrayLength} - i - 1$, $(\text{location}(0) + i) \,\%\, \text{arrayLength}$, $2i$처럼 리스트의 위치를 배열 인덱스로 바꾸는 여러 공식이 있다. |
| 단일 연결 리스트 | 체인이라고도 하며, 순차 접근만 가능하지만 앞 노드를 알고 있으면 그 뒤에서 $O(1)$에 삽입하고 삭제한다. |
| 헤드 노드 | 데이터를 담지 않는 맨 앞 노드로, 첫 노드의 삽입과 삭제를 다른 위치와 같은 방법으로 처리하게 한다. |
| 이중 연결 리스트 | 양방향 순회가 가능하고 알려진 노드를 $O(1)$에 삭제한다. |
| 원형 리스트 | 마지막 노드가 첫 번째 노드로 연결되어 순환 프로세스에 유용하며, 이름이 마지막 노드를 가리키면 맨 앞 삽입이 $O(1)$이다. |
| 다항식 | 항마다 계수와 지수를 담은 노드로 표현하고, 지수를 비교하며 두 리스트를 한 번 훑어 $O(m + n)$에 더한다. |
| 동적 배열 | 배가 전략을 통해 끝에 추가하는 연산의 분할 상환 비용이 $O(1)$이다. |

---

<br>

## 점검 문제

1. **매핑 공식:** 길이 15인 배열에 리스트 (5, 2, 4, 8, 1)을 저장한다. $\text{location}(0) = 12$인 순환 매핑에서 원소 8(위치 3)의 배열 인덱스는 무엇인가? 오른쪽에서 왼쪽으로 저장하는 매핑에서 원소 4(위치 2)의 배열 인덱스는 무엇인가?

   <details>
   <summary>정답</summary>

   순환 매핑에서는 $(12 + 3) \,\%\, 15 = 0$이므로 인덱스 0이다. 오른쪽에서 왼쪽으로 저장하는 매핑에서는 $15 - 2 - 1 = 12$이므로 인덱스 12이다. 그림 1의 (c)와 (b)에서 확인할 수 있다.

   </details>

2. **Find와 Search:** 체인의 `Find`와 `Search`는 무엇이 다르며, 각각의 시간 복잡도는 얼마인가?

   <details>
   <summary>정답</summary>

   `Find(k, x)`는 위치(인덱스) `k`가 주어지면 그 원소의 값을 `x`에 담으며, 첫 노드에서 링크를 `k`번 따라가므로 $O(k)$이다. `Search(x)`는 값 `x`가 주어지면 그 원소의 위치를 반환하며, 최악 경우 모든 노드를 비교하므로 $O(n)$이다.

   </details>

3. **삽입 순서:** 체인의 `Insert`에서 `newNode->link = p->link;`와 `p->link = newNode;`의 순서를 바꾸면 어떻게 되는가?

   <details>
   <summary>정답</summary>

   `p->link = newNode;`를 먼저 실행하면 `p->link`가 이미 새 노드를 가리키므로, 이어서 `newNode->link = p->link;`를 실행하면 새 노드가 자기 자신을 가리킨다. 원래 `p` 뒤에 있던 노드들에 대한 포인터를 잃어버려 그 노드들에 접근할 수 없게 되고(메모리 누수), 순회는 새 노드에서 끝나지 않고 무한히 반복된다.

   </details>

4. **감시값 검색:** 헤드 노드가 있는 원형 리스트의 `Search`가 체인의 `Search`보다 비교가 적은 이유는 무엇인가?

   <details>
   <summary>정답</summary>

   찾는 값 `x`를 헤드 노드의 `data`에 넣어 두면 `x`가 리스트에 없더라도 헤드 노드에서 반복이 반드시 멈춘다. 그래서 반복마다 `current`가 `NULL`인지 검사할 필요가 없어 검사가 두 개에서 하나로 줄어든다. 멈춘 곳이 헤드 노드이면 검색에 실패한 것이다.

   </details>

5. **다항식 덧셈:** $a = 5x^7 + 3x^2 + 1$과 $b = 4x^7 - 3x^2 + 2x$를 7.2절의 방법으로 더한 결과를 쓰라.

   <details>
   <summary>정답</summary>

   지수 7이 같으므로 $9x^7$을 만든다. 지수 2가 같고 계수의 합 $3 + (-3) = 0$이므로 항을 만들지 않는다. 다음으로 $a$의 지수 0이 $b$의 지수 1보다 작으므로 $2x$를 붙이고, $b$가 끝났으므로 남은 $1$을 붙인다. 결과는 $9x^7 + 2x + 1$이다.

   </details>

6. **체인 뒤집기:** 노드 $n$개인 체인 $(e_1, e_2, \ldots, e_n)$을 새 노드를 만들지 않고 $(e_n, \ldots, e_2, e_1)$로 뒤집는 방법을 쓰고, 시간과 추가 공간을 구하라.

   <details>
   <summary>정답</summary>

   포인터 세 개를 둔다. `prev = NULL`, `curr = first`로 시작하여, `curr`가 `NULL`이 아닌 동안 `next = curr->link`로 다음 노드를 기억하고, `curr->link = prev`로 링크를 뒤집은 뒤, `prev = curr`와 `curr = next`로 한 노드씩 전진한다. 반복이 끝나면 `prev`가 원래의 마지막 노드이므로 `first = prev`로 둔다. 각 노드의 링크를 한 번씩 바꾸므로 시간은 $O(n)$이고, 추가 공간은 포인터 세 개뿐이므로 $O(1)$이다. 다음 노드를 `next`에 먼저 기억하지 않으면 `curr->link`를 바꾸는 순간 나머지 체인에 접근할 수 없게 된다. 재귀로도 구현할 수 있지만, 호출이 체인의 길이만큼 쌓이므로 추가 공간이 $O(n)$이다.

   </details>

7. **느린 포인터와 빠른 포인터:** 체인의 길이를 미리 세지 않고 한 번의 순회로 가운데 노드를 찾는 방법을 쓰라. 같은 방법으로 단일 연결 리스트에 사이클(첫 노드부터 링크를 따라가면 `NULL`에 이르지 않고 이미 지나온 노드로 되돌아오는 구조)이 있는지 $O(1)$ 추가 공간으로 판정하는 방법도 쓰라.

   <details>
   <summary>정답</summary>

   포인터 `slow`와 `fast`를 모두 `first`에서 출발시키고, 한 단계마다 `slow`는 한 노드, `fast`는 두 노드씩 전진시킨다. `fast`가 체인의 끝에 이르면 `slow`는 그 절반만큼 이동했으므로 가운데 노드에 있다. 노드 수가 짝수이면 멈추는 조건에 따라 가운데의 두 노드 중 하나가 된다. 사이클이 없으면 `fast`가 먼저 `NULL`에 이른다. 사이클이 있으면 두 포인터가 결국 모두 사이클 안으로 들어가고, 그 뒤로는 단계마다 `fast`가 `slow`와의 거리를 한 노드씩 좁히므로 사이클의 길이보다 적은 단계 안에 두 포인터가 같은 노드에서 만난다. 이 방법을 Floyd의 사이클 검출(거북이와 토끼) 알고리즘이라 하며, 시간은 $O(n)$, 추가 공간은 $O(1)$이다.

   </details>
