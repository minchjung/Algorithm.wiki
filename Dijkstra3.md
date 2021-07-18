# 📁 1200 Dijkstra Graph G5 최단거리(1753) 
## 🧾 문제
> [**BOJ 최단경로**](https://www.acmicpc.net/problem/1753)
## ☝️ 
  
> 2달전 python으로 짠 코드와 거의 동일 하지만      
> python으로 시간 초과로 고생을 좀했는데..    
> C++은 넉넉하다.       
> [**Dijkstra 기본 구현 참조**](https://github.com/minchjung/Algorithm/wiki/Dijkstra1) 
## ✌️ Code cpp  
```cpp
#include<bits/stdc++.h> 
using namespace std; 

#define loop(i,a,b) for(int i=a; i<b ; i++)
#define in1(a) cin >> a 
#define in2(a,b) cin >> a >> b  
#define in3(a,b,c) cin >> a >> b  >> c
#define out1(a) cout << a << "\n" 
#define out2(a,b) cout << a << " " << b << "\n" 
#define out3(a,b,c) cout << a << " " << b << " " << c << "\n" 
#define X first 
#define Y second 
const int INF = 1e9;

int N, E, u, v, w, root, dist[20005];
vector< pair<int,int> > edges[20005]; 

int main(void){
    in2(N,E);
    in1(root); // root
    while(E--){
        in3(u,v,w); // depart -> arrive, weight 
        edges[u].push_back({w,v}); //{cost, node}
    }
    loop(i,0,N+1) dist[i] = INF; // MAX  
    
    priority_queue<pair<int, int> >PQ; 
    dist[root] =0; // start root distance = 0 
    PQ.push({-dist[root], root}); //{-cost , node}

    while(!PQ.empty()){
        auto cur = PQ.top(); PQ.pop();
        if(dist[cur.Y] < -cur.X) continue;  // cost is good for now => continue 
        for(auto nxt : edges[cur.Y]){ // if its not => search next node from current 
            if(dist[nxt.Y] < dist[cur.Y] + nxt.X) continue;  // if next node is good  ==> continue
            dist[nxt.Y] = dist[cur.Y] + nxt.X;  // or update min cost to dist[nextnode]
            PQ.push({ -nxt.X + cur.X, nxt.Y }); // and push into PQ as its one partial of min path from root 
        }
    }
    loop(i,1,N+1){
        if(dist[i] == INF) out1("INF");
        else out1(dist[i]); 
    }
}
```
## 🤟 Code py
```py
import heapq 
V,E =map(int, input().split())
start =int(input())
board=[[] for _ in range(V+1)] 
isUsed=[11*E]*(V+1)
for _ in range(E):
    a,b,c=map(int, input().split())
    board[a].append([c,b])
hq=[[0,start]] 
isUsed[start]=0
heapq.heapify(hq)
while hq: 
    now = heapq.heappop(hq) #now=[가중치, 노드번호] 가중치가 작은순으로 pop 된다
    if isUsed[now[1]] < now[0]: continue # 입구컷 
    for nodePair in board[now[1]]: # now 노드에 연결된 [가중치,다른노드] 정보를 탐색
        if isUsed[nodePair[1]] <= isUsed[now[1]] + nodePair[0]: continue 
        # 만약 now노드 거쳐 탐색 노드로 갔을때, 기존의 거리보다 더 크면 입구컷
        isUsed[nodePair[1]] = isUsed[now[1]] + nodePair[0]
        # 더 작을때만 그 가중치 거리를 메모에 저장하고 탐색한 노드 정보[가중치, 노드번호]를 hq에 담아준다   
        heapq.heappush(hq, [ isUsed[nodePair[1]], nodePair[1]]) #<-- 위처럼 탐색 노드 정보를 그대로 넣어주지 않고, 바뀌면 바뀐 거리정보로 
        # 해당 노드까지의 최단거리 가중치 거리를 갱신해서 힙자료에 넣어주면 조금더 입구컷이 빨라진다  
        # 원래 코드 : heapq.heappush(hq, nodePair)
        # 힙push 돌때마다 가중치가 작은 노드 순으로 정렬되 while을 반복한다 
for i in range(1,V+1):
    if isUsed[i]==11*E: print("INF")
    else: print(isUsed[i])
# 912ms 겨우 통과..;
```