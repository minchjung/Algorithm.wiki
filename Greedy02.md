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
  이 보물이 무게가 가장 작은 가방에 담기는지 순서대로 확인했다.  
  담기면 가방도 pop()해서 빼낸다.   
  보물을 모두 확인할때 까지 while 돌린다.     
  7% 오류 ..   

### 🔑 Soln1    
```py
```
 찾아보면 우선 순위 queue로 보물을 가격순으로 정렬   
 가방은 무게 역순   
 그러니깐 내림 차순으로 검색해서   
 하나씩 담는 Greedy 라고   
 풀이를 한다.  
 위의 내 로직과 다른게 뭘까... ;;;;  
 
### 🔒 issue2 
```py
```
### 🔑 Soln2   
```py
```
### 🖖 참고1 
> 