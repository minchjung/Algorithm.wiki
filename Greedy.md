```python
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
```python
False=[0][0]
False=[1][0]
False=[2][0]

False=[0][1]
False=[1][1]
False=[2][1]

False=[0][2]
False=[1][2]
False=[2][2]

True=[0][0]
False=[1][0]
False=[2][0]

True=[0][1]
False=[1][1]
False=[2][1]

True=[0][2]
False=[1][2]
False=[2][2]

False=[0][0]
True=[1][0]
False=[2][0]

False=[0][1]
True=[1][1]
False=[2][1]

False=[0][2]
True=[1][2]
False=[2][2]

True=[0][0]
True=[1][0]
False=[2][0]

True=[0][1]
True=[1][1]
False=[2][1]

True=[0][2]
True=[1][2]
False=[2][2]

False=[0][0]
False=[1][0]
True=[2][0]

False=[0][1]
False=[1][1]
True=[2][1]

False=[0][2]
False=[1][2]
True=[2][2]

True=[0][0]
False=[1][0]
True=[2][0]

True=[0][1]
False=[1][1]
True=[2][1]

True=[0][2]
False=[1][2]
True=[2][2]

False=[0][0]
True=[1][0]
True=[2][0]

False=[0][1]
True=[1][1]
True=[2][1]

False=[0][2]
True=[1][2]
True=[2][2]

True=[0][0]
True=[1][0]
True=[2][0]

True=[0][1]
True=[1][1]
True=[2][1]

True=[0][2]
True=[1][2]
True=[2][2]
```