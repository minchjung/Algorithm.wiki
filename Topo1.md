# 📁 1200 위상정렬 G2_ [BOJ] : 2252 줄 세우기 
## 🧾 문제
> [**BOJ 2252 줄 세우기**](https://www.acmicpc.net/problem/2252)
## ☝️ 
> Very Good example to learn Topological Sort   
> First and typical step is to find out the graph structure like parent -> child      
> Next, must count the ancestor nodes of each child    
> Plus, start from very top one (no parent) to put an order as the answer    
> than let all of its child nodes free -> count -1   
> Doing so find any of its child nodes that has no parents at all    
> That becomes a new top node from now on    
> Finally you put second order with that new one  
> Repeat it !!   
> Code this with BFS (Q, or PQ, and DP=> you must have indgree array to save the count value)    
   
## ✌️  Code by py
```py
# 줄세우기
from collections import deque 

N, M = map(int, input().split())
board = [ [] for _ in range(N+1)] 
indeg = [0]*(N+1)

for i in range(M): 
    a, b = map(int, input().split())
    board[a].append(b)
    indeg[b] += 1

Q = deque()
ans = []
for i in range(1,N+1):
    if indeg[i] ==0 : 
        Q.append(i)
while Q : 
    cur = Q.popleft()
    ans.append(cur)
    for nxt in board[cur] : 
        indeg[nxt] -=1 
        if indeg[nxt] == 0 : 
            Q.append(nxt)
print(*ans)
```