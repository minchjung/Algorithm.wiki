# 📁 711 Greedy G2 1202 -백준(BOJ) 보석 도둑 
### 🧾 문제 요약   

### 🔒  issue1   
```py
import sys 

N, K = map(int, sys.stdin.readline().split())

diaStack = []
bagStack = [] 
for _ in range(N):
    a, b = map(int, sys.stdin.readline().split())
    diaStack.append([b,a])
for _ in range(K): 
    bagStack.append(int(sys.stdin.readline().strip()))

diaStack.sort()
bagStack.sort(reverse=True)
price = 0 

while diaStack :
    diaPrice,diaWeigh = diaStack.pop() 
    if not bagStack : break 
    if diaWeigh <= bagStack[-1]: 
        bagStack.pop()
        price += diaPrice
print(price)
```
  오름차순 정렬하면 stack으로 뒤에서 pop()해서 쓸 수 있다.     
  그래서 보물은 가격순으로    
  가방은 무게순 내림차순으로 해서    
  보물은 가장 비싼 순서대로 뽑고   
  이 보물이 무게가 가장 작은 가방에 담겨지는지 순서대로 확인했다.    
  담기면 가방도 pop()해서 빼낸다.   
  보물을 모두 확인할때 까지 while 돌린다.     
  7% 오류 ..   

### 🔑 Soln1    
```py
while diaStack :
    diaPrice,diaWeight = diaStack.pop() 
    if not bagStack : break
    for i in range( len(bagStack) ) : 
        if vis[i] : continue  
        if bagStack[i] < diaWeight : continue 
        vis[i] = True
        price+= diaPrice 
        break
print(price)
```
 바보..  
 제일 비싼 보석이 제일 가벼운 가방   
 (__stack 최상단__)에 안들어가면      
 보물은 pop() 상태로 버려지고 있다..        
 그래서 가방 __방문__ 체크를 만들면        
 해결 되는데 __시간초과__ 뜬다.  
### 🔒 issue2 
```py

```
보석과 가방의 최대 갯수는 30만    
보석 30만개 들고 가방 30만개를 조회 하면      
__30만 제곱__ 으로  __90억__.     
__제한 시간 1초로__ 터무늬 없다ㅠ    
### 🔑 Soln2   
```py

```
우선 드는 생각은 제일 처음 했던 대로 bag에서도   
사용한 가방을 pop해서 보물 한개 검사 할때마다  
그 횟수를 점진적으로 줄여줘야 한다 생각했다.    
그럴려면 Stack은 절대 안되고 Linked-List 형태인   
큐가 당연히 필요    
게다가, 가방은 제일 작은 무게 부터 검사해야 하기 때문에  
우선 순위 Q가 그래서 필요하다.  
그런데, 우선순위 Q를 가방으로 두면 가방을 조회할때 문제가 생긴다.  
보물을 pop()해서 가방을 조회하고 가방도 pop() 하려면  
Linked List로 불가능하다 . 
  
예를 들어   
제일 값 비싼 보물의 무게가 제일 가벼운 가방에 담기지 않고      
제일 무거운 가방에 담긴다고 가정하면      
가방을 모두 pop()하고 다시 모두 주워 담아줘야 하기 때문에      
그냥 리스트 조회 하는것만 못하다  

### 🔒 issue3 
```py
N, K = map(int, sys.stdin.readline().split())
diaStack = []
bag = []
vis = [False]*(N+1)

for _ in range(N):
    a, b = map(int, sys.stdin.readline().split())
    diaStack.append([b,a])
for _ in range(K):
    # heapq.heappush(bags, int(sys.stdin.readline().strip()) )
    bag.append(int(sys.stdin.readline().strip()))

price = 0 
for bagWeight in bag : 
    bagQ = []
    for i in range(N): 
        if vis[i] : continue
        if bagWeight < diaStack[i][1] : continue   
        heapq.heappush(bagQ, [-diaStack[i][0],i])
    if bagQ : 
        diaPrice, diaIdx = heapq.heappop(bagQ) 
        price -= diaPrice
        vis[diaIdx] = True
print(price)

```
sort 내장 함수 시간 복잡도가 최대 O(Nlog(N))이라  
sort를 초기에 하지 않고..아예 쌩으로 bag 부터 뽑아서  
가방에 담을 수 있는 모든 다이아를 담는다.. 
담을때  가격 최대힙으로 넣고 인덱스 정보도 같이 넣어줘서    
그나마 vis를 걸어두고 이미 구한 최적의 해[다이아]는   
다음번에 걸러서 그나마 시간을 좀 아껴보자   
했는데..

시간 초과 진짜 어쩔거니..
늪에 빠진다..
### 🔑 Soln3   
```py

```



## 🖖 참고1 
> 