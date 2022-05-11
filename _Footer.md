# Tree

노드(node)들이 나무 가지처럼 연결된 비선형 계층적 자료구조

![Screen Shot 2022-05-11 at 3.18.24 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/78cce8c3-5d62-4169-bb33-f3025157125f/Screen_Shot_2022-05-11_at_3.18.24_PM.png)

# Tree 개념

---

그래프의 일종으로, 여러 노드가 한 노드를 가르킬수는 없는 구조이다. 서로 다른 두 노드를 잇는 길이 하나 뿐이다.

### node(노드)

> 트리를 구성하고 있는 기본 요소
노드에는 키 또는 값과 하위 노드에 대한 포인터를 가지고 있다.
> 

### Edge(간선)

> 노드와 노드 간의 연결선
> 

### 트리에서의 위치

- Root Node (루트 노드)
    
    :  최상위 노드, 부모가 없는 노드
    
    - A
- Leaf Node (잎 노드), Teminal Node (터미널 노드) 혹은 단말 노드
    
    :  자식 노드가 없는 노드
    
- Internal Node (내부 노드)
    
    :  Leaf Node가 아닌 노드
    

### 노드 사이의 관계 관점

- Parent Node (부모 노드)
    
    :  자식 노드를 갖는 노드
    
    - A 가 B 를 가리킬 때, A 를 B의 부모 노드 라고 한다.
- Child Node (자식 노드)
    
    :  부모 노드를 갖는 노드
    
    - A 가 B 를 가리킬 때, B 를 A의 자식 노드 라고 한다.
- Ancestor node (선조 노드)
    
    :  부모 노드에서 루트 노드까지의 모든 부모 노드
    
    - I 의 선조 노드는 E, B, A
- Descendant node (자손 노드)
    
    :  자식 노드와 그 자식들의 자식들의 자식들.......
    
    - B 의 자손 노드는 E, F, I, M
- Sibling Node, Brother Node (형제 노드)
    
    :  동일한 부모를 갖는 노드
    
    - B 와 C는 A를 부모로하는 형제 노드

### 속성 관점

- 크기(size) : 자기 자신을 포함한 모든 자손 노드의 개수
- 깊이(depth) : 루트노드로부터 어떤 노드에 도달하기 위해 거쳐야할 가지의 개수
- 레벨(level) : 트리의 특정 깊이를 가지는 노드의 집합
- 차수(degree) : 하위 트리의 개수 / 간선 수 = 어떤 노드가 가진 가지의 수
- 높이(height) : Leaf Node의 높이는 0이며, 어떠한 노드의 높이는 ‘자식 노드들의 높이 중 가장 큰 값 + 1의 값’을 가진다.
- 균형도(balance) : 이진트리에서 어떤 노드의 균형도는 ‘leftChild의 높이 - rightChild의 높이’ 이다. 균형도가 2이상인 노드가 존재하면, 불균형한 트리라고 판달할 수 있다.

![1_F78cM2sJ5Ix83EBWpPoNlw.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9fb970e2-8a50-4ce6-a710-92d9233bb8dc/1_F78cM2sJ5Ix83EBWpPoNlw.png)

출처 : [https://medium.com/quantum-ant/트리-tree-cec69cfddb14](https://medium.com/quantum-ant/%ED%8A%B8%EB%A6%AC-tree-cec69cfddb14)