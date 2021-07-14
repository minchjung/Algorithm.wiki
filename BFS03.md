# 📁 611 G2 [BOJ] : 1202 보석 도둑 
## 🧾 문제
[BOJ 1202 보석 도둑](https://www.acmicpc.net/problem/1202)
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
```py
from collections import deque

N, M = map(int, input().split()) 
board = [ list(map(int, input().split())) for _ in range(N) ]

vis  = [ [False]*M ]* N
mark = [ [False]*M ]* N

dirX = [0,0,-1,1]  
dirY = [1,-1,0,0] 


def DFS() : 
  
  ans = 0  
  while Q : 
    cnt, curX, curY = map( lambda x: x,  Q.popleft() ) 
    vis[curX,curY] = True  
    for i in range(N) : 
      nxtX = curX + dirX[i]
      nxtY = curY + dirY[i]
      if nxtX < 0 or nxtX >= N or nxtY < 0 or nxtY >= M : continue 
      if vis[nxtX][nxtY] : continue 
      if board[nxtX][nxtY] is False : continue

      Q.append([cnt+1, nxtX, nxtY])
      vis[nxtX][nxtY] = True 
      ans = max(ans, cnt +1)
      
  return ans 

maxANS = 0  
Q = deque()
for i in range(N) : 
  for j in range(M) : 
      if board[i][j] is True and mark[i][j] is True : continue  
      board[i][j] = 1 
      mark[i][j] = True
      
      Q.append([1,i,j])
      maxANS = max( maxANS, DFS() )
      board[i][j] = 0
      vis[i][j] = False
```