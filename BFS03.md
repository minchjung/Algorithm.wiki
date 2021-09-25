# 📁 612 BFS G4 17142 -백준(BOJ) 연구소 3 
### 🧾 문제    
>[__전체링크__](https://www.acmicpc.net/problem/17142)  
>[__연구소2__](https://github.com/minchjung/Algorithm/wiki/BFS02)
### ☝️  Setting     
[연구소2](https://github.com/minchjung/Algorithm/wiki/BFS02) 와 동일한데..      
바이러스가 퍼진 시간 계산을 할때 다른점이 존재!!  
`ref` 맵을 그때마다 퍼지는 바이러스의 시간 +1로 기록해주고  
원래 `board[i][j] = 0`, 빈칸일 때만 퍼진 시간을 체크해주고 maxTime 을 해주면 된다.    
벽인 case도 모두 `vis=True` 처리  
### :crossed_fingers: 시간 초과 
비활성 바이러스 시간 계산을 따로 해두다가 시간초과 발생    
한번에 처리 하려고 이중 for문에 활성 case를 조합이 아닌 순차적으로 담고    
q 시작 좌표를 다시 vis2처리 해주는 방식도 시간초과 발생    

결론, 연구소2와 같은 방식으로 처리해주고    
빈칸 일때만 시간 체크를 해주면 된다.  

### :love_you_gesture: : 시간초과 발생 코드 by cpp

```cpp
#include <bits/stdc++.h>
using namespace std; 

int N, M, arr[1002][1002], vis[1002][1002], vis2[1002][1002]; 
int dirX[4] = {0,0,-1,1}, dirY[4] = {1,-1,0,0}; 
vector<pair <int, pair<int, int> > > vec ; 

int DFS(){
    int ans = 0 ; 
    while(! vec.empty()){
        auto cur = vec.back(); vec.pop_back();
        for(int i = 0 ; i < 4 ; i ++){
            int nxtX = cur.second.first + dirX[i];
            int nxtY = cur.second.second + dirY[i];
            if(nxtX < 0 || nxtX >= N || nxtY < 0 || nxtY >= M) continue; 
            if(vis[nxtX][nxtY]) continue; 
            if(!arr[nxtX][nxtY]) continue;
            vec.push_back( {cur.first+1, {nxtX,nxtY} });
            vis[nxtX][nxtY] = 1 ; 
            ans = max(ans, cur.first  +1);
        } 
    }
    return ans; 
}
int main(){
    int maxANS= 0 ; 
    cin >> N >> M ; 
    for( int i = 0 ; i < N ; i++){
        for( int j = 0 ; j < M ; j++)
            cin >> arr[i][j] ; 
    }
    for( int i = 0 ; i < N ; i++){
        for(  int j = 0 ; j < M ; j++){
            if (arr[i][j] == 1){
                vis[i][j] = 1 ; 
                vec.push_back({1,{i,j}});
                break;
            } 
        }
    }
    for( int i = 0 ; i < N ; i++){
        for(  int j = 0 ; j < M ; j++){
            if (arr[i][j] == 0 && vis2[i][j] == 0){
                arr[i][j] = 1; 
                vis2[i][j] = 1; 
                maxANS = max( maxANS, DFS() );
                arr[i][j] = 0;
            } 
        }
    }
    cout << maxANS ; 
}
```
#### :+1: Source code by py
```py
from collections import deque
from itertools import combinations

N, M  = map(int, input().split())
board = [ [0]*N  for _ in range(N)]
dirX = [0,0,-1,1]
dirY = [1,-1,0,0]
virSpot = []
for i in range(N):
    for j, num in  enumerate( list( map(int, input().split()) ) ):
        if num == 2 : 
            virSpot.append([i,j, 0])
        board[i][j] = num

minAns = N*N*N 
for comb in combinations( virSpot, M) : 
    q = deque()
    vis = [[False]*N for _ in range(N)]
    ref = [[0]*N for _ in range(N)]
    maxTime = 0 

    for com in comb :q.append(com)
    for i in range(N):
        for j in range(N) :
            if board[i][j] == 1 : vis[i][j] = True
    while q : 
        row, col, sec = map(int, q.popleft())
        vis[row][col] = True
        for d in range(4) :
            nxtRow = dirX[d] + row; 
            nxtCol = dirY[d] + col
            if nxtRow < 0 or nxtCol < 0 or nxtRow >= N or nxtCol >= N : continue 
            if vis[nxtRow][nxtCol] : continue  
            ref[nxtRow][nxtCol] = sec +1
            vis[nxtRow][nxtCol] = True 
            q.append([nxtRow, nxtCol, sec+1])
    
    boolCheck = True 
    for v in vis :
        if False in v :
            boolCheck = False 
            break 
    if boolCheck : 
        for i in range(N) :
            for j in range(N) :
                if board[i][j] == 0 :
                    maxTime = max(maxTime, ref[i][j])
        minAns = min(minAns, maxTime)
if minAns == N*N*N : print(-1)
else : print(minAns)
```
