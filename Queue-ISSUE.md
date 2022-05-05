# Queue 이슈 정리

```c
void deleteLinkedDeque(LinkedDeque* pDeque)
{
	//노드 제거 로직
	pDeque = NULL;
	printf("in == %p \n",pDeque);
}

int main (void)
{
	pQueue = createLinkedDeque();
	deleteLinkedDeque(pQueue);
	printf("out = %p \n", pQueue);

}

// in == 0x0
// out = 0x7ff7efc05a20
```

- 문제점
    
    deleteLinkedDeque 안에서 분명 pDeque에 대한 댕글링 포인터 처리를 해주었으나, 
main 에서 pDeque 변수를 찍어보면 free했던, 주소값을 가르키고 있음을 확인할 수 있다.
    
- 원인
    - main 에 선언된 LinkedDeque *pQueue 와 deleteLinkedDeque의 전달인자로 받은 *pQueue 는 같은 heap 메모리의 공간을 가르키지만 
서로 다른 스택 공간에 할당된 LinkedList *타입의 변수이다. 
    ⇒ Call By Reference 가 아닌 Call By Value가 된 상태이다.
        
        
        ![Untitled](https://user-images.githubusercontent.com/13278955/166899329-76b2e306-9c36-4636-ba22-9ef35aaa26db.png)
        
        할당 된 후
        
        ---
        
        ```c
        void deleteLinkedDeque(LinkedDeque* pDeque)
        {
        ...
        	pDeque = NULL;
        }
        
        ```
        
        ![Untitled 1](https://user-images.githubusercontent.com/13278955/166899417-d8e0c133-2fbc-4d10-9205-405435d7352b.png)

        
        해제 된 후 
        


***


- 해결 방법
    - main 에서 처리
        
        ```c
        int main (void)
        {
        	LinkedDeque* pDeque;
        	pQueue = createLinkedDeque();
        	deleteLinkedDeque(pQueue);
        	pQueue = NULL;
        }
        ```
        
    - 함수를 전달 받을때, LinkedDeque * 의 참조값을 전달
        
        ```c
        void deleteLinkedDeque(LinkedDeque** pDeque)
        {
        	//노드 제거 로직
        	pDeque = NULL;
        	printf("in == %p \n",pDeque);
        }
        
        int main (void)
        {
        	LinkedDeque* pDeque;
        	pQueue = createLinkedDeque();
        	deleteLinkedDeque(&pQueue);
        }
        ```