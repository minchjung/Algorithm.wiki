# 2021 카카오 신입공채 1차 Blind Test
## 1. 아이디 추천  
:apple:  조건 절차를 그대로 구현해 주면 되는 간단한 문제  
## 2. 메뉴 리뉴얼
:apple: 키-값 쌍의 python dictionary 자료형을 이용해 풀이  
:apple:  hash 형태지만 hashing에 따로 구현할 알고리즘 또는 함수를 두지 않고    
　 단순히 키-값으로만 문제 해결  
## 3. 순위 검색  
:apple: 키-값, 조합, sorting을 이용   
:apple: **문제점** : sorting 시간 초과   
:apple: **해결** : 키-값 할당을 모두 한뒤 값(배열)을 반복문으로 따로 sorting => 시간 초과 해결  
:apple: Binary_Search    
## 4. 합승 택시 
:apple: dijkstra 최단거리   
:apple: python3 우선순위 Q   
```py
from heapq import heappop, heappush
from queue import PriorityQueue #<-시간 초과!!
```
:star2: <이 부분 생각 못함 >   
:apple: 시작 부터 모든 노드 까지의 최단 거리를 검색 하면서  
　 각각 의 노드를 다시 시작 지점으로 A, B의 최단 거리를 구해서  
　 비교 해주면 된다  

```py
    ans = dijkstra(s,a) + dijkstra(s,b)
    for together in range(1, n+1) :
        if together == s : continue 
        ans = min(ans, dijkstra(s,together) + dijkstra(together,a) + dijkstra(together,b))
    return ans
```



