```python 
from collections import deque    
import sys 

board = [ [1,1,1],[0,1,0],[0,0,1] ]
N = 3 ; 
idx= 0 ; 
for k in range(N*N-1):
    for col in range(N):
        for row in range(N): 
            idx += 1 
            # print("count=", idx, (1<<row), k, (1<<row)&k)
            if (1<<row)&k : 
                print("True=[%d][%d]"%(row, col))
            else : 
                print("False=[%d][%d]"%(row, col))
        print()
```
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
# * 바뀜 표시

False=[0][0] 
False=[1][0]
False=[2][0]

False=[0][1]
False=[1][1]
False=[2][1]

False=[0][2]
False=[1][2]
False=[2][2]
# ____________

True=[0][0] #=> *
False=[1][0]
False=[2][0]
#=>0번째 row 바뀐 상태에서 
#=>0번째 col을 cnt 

True=[0][1] #=> * 
False=[1][1]
False=[2][1]
#=> 0번째 row가 바뀐 상태에서 
#=> 1번째 col cnt

True=[0][2] #=> *
False=[1][2]
False=[2][2]
#=> 0번째 row가 바뀐 상태에서 
#=> 2번째 col cnt 
# _____________ =>  0번째 row를 바꿔보고 그때의 모든 col을 검사한다.  

False=[0][0]
True=[1][0] #=> *
False=[2][0]
#=> 1번째 row가 바뀐 상태에서  
#=> 0번째 col cnt

False=[0][1]
True=[1][1] #=> *
False=[2][1]
#=> 1번째 row가 바뀐 상태에서  
#=> 1번째 col cnt

False=[0][2]
True=[1][2] #=> *
False=[2][2]
#=> 1번째 row가 바뀐 상태에서  
#=> 2번째 col cnt
# _____________ =>  1번째 row를 바꿔보고 그때의 모든 col을 검사한다.  

True=[0][0] #=>* 
True=[1][0] #=>*
False=[2][0]

True=[0][1] #=>*
True=[1][1] #=>*
False=[2][1]

True=[0][2] #=>*
True=[1][2] #=>*
False=[2][2]
# _____________ => 0번째, 1번째 row를 바꿔보고 그때의 모든 col을 검사한다. 

False=[0][0]
False=[1][0]
True=[2][0] #=>*

False=[0][1]
False=[1][1]
True=[2][1] #=>*

False=[0][2]
False=[1][2]
True=[2][2] #=>*
# _____________ => 2번째 row를 바꿔보고 그때의 모든 col을 검사한다. 

True=[0][0] #=>*
False=[1][0]
True=[2][0] #=>*

True=[0][1] #=>*
False=[1][1]
True=[2][1] #=>*

True=[0][2] #=>*
False=[1][2]
True=[2][2] #=>*
# _____________ => 0번째, 2번째 row를 바꿔보고 그때의 모든 col을 검사한다. 

False=[0][0]
True=[1][0] #=>*
True=[2][0] #=>*

False=[0][1]
True=[1][1] #=>*
True=[2][1] #=>*

False=[0][2]
True=[1][2] #=>*
True=[2][2] #=>*
# _____________ => 1번째, 2번째 row를 바꿔보고 그때의 모든 col을 검사한다. 

True=[0][0] #=>*
True=[1][0] #=>*
True=[2][0] #=>*

True=[0][1] #=>*
True=[1][1] #=>*
True=[2][1] #=>*

True=[0][2] #=>*
True=[1][2] #=>*
True=[2][2] #=>*
# _____________ => 모든 row를 바꿔보고 그때의 모든 col을 검사한다. 

# => 모든 col 을 검사할때, col을 다시 rev 뒤집은것 과 아닌것을 비교해서 가장 작은 값을 선택한다.  
# 즉 row의 바꿀 수 있는 모든 조합의 케이스를 먼저 뽑아서 바꾸고, 
# 그때 마다 col 도 같이 체크 하기 때문에 모든 조합을 다 체크하고 있다.  

```
```