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

## 5. 광고 삽입 
```py
def solution(play_time, adv_time, logs):
    x,y,z = map(int, play_time.split(":"))
    a,b,c = map(int, adv_time.split(":"))

    play_t = x*60*60 + y*60 + z
    adv_t = a*60*60 + b*60 + c
    board = [0]*(play_t +1)

    for l in logs :
        s, e = l.split("-") 
        x,y,z =map(int, s.split(":"))
        a,b,c =map(int, e.split(":"))
        board[x*3600 +y*60 + z]+=1
        board[a*3600 +b*60 + c]-=1
    for _ in range(2) :
        for i in range(1, play_t): 
            board[i] = board[i-1] + board[i]

    view =0 
    time =0 
    for i in range(adv_t-1, play_t): 
        if i >= adv_t and view < board[i] - board[i-adv_t] : 
            view = board[i] - board[i-adv_t]
            time = i - adv_t + 1 
    
    h = time//3600; m = (time%3600)//60; s= (time%3600)%60
    h = "0" + str(h) if h < 10 else str(h)
    m = "0" + str(m) if m < 10 else str(m)
    s = "0" + str(s) if s < 10 else str(s)

    return h + ":" + m + ":" + s
```
아이디어는 몇가지 떠 올랐지만 어차피 통과 안되고   
시간만 낭비 할 것같아    
시작 부터 [카카오 공식 해설](https://tech.kakao.com/2021/01/25/2021-kakao-recruitment-round-1/)을 참고 했다.    
코드는 없어서 확인은 안되지만   
솔루션을 이해하고 구현만 했는데 테스트 케이스 2개가 통과가 안된다 ㅠㅠ    
~~왜그러니 ㅠ~~  

