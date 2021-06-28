```java
# 711[Greedy][G1]동전 뒤집기_1285_py 
from collections import deque    
import sys 

N = int(sys.stdin.readline().strip())
board=[]
col = [[0]*(N) for _ in range(N)] 

for i in range(N): 
    board.append( list(sys.stdin.readline().strip())) 
    for row, coin in enumerate(board[i]): 
        if coin == 'T' :
            col[row][i] = 'T'
        else : 
            col[row][i] = 'H'

ans = N*N
for i in range(N) : 
    tot = 0 
    revTot = 0 
    for j in range(N):
        colT = col[j].count('T')
        colH = col[j].count('H')
        minTem = min(colT, colH)

        if board[i][j] == 'T' : 
            colT -= 1
            colH += 1
        else : 
            colT += 1
            colH -= 1  
        rev_minTem = min(colT, colH)
        tot += minTem 
        revTot += rev_minTem 
    ans=min(ans, min(tot,revTot))
print(ans)
```