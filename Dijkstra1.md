# 📁 1200 Dijkstra Graph G5 최소비용 구하기(1916) 
## 🧾 문제
> [**BOJ 최소비용 구하기**](https://www.acmicpc.net/problem/1916)
## ☝️ Basic Step  
BFS with Priority Queue    
우선순위 = cost    
visp[] 대신 dist[], or cost[]      
Q에 항상 최소 cost로 갈 수 있을때만 next node 와 그때의 cost를 push 해주는 방식   
 
1. 현재 정점에 기록된 cost 보다   
   BFS 어떤 경로를 통해 도달한 cost가 크면       
>  * 그 경로 삭제 Q.pop (continue) 
>  * 이 경로를 통해서 방문할 next 경우를 탐색하지 않고 미리 cut      
2. 1번이 아니면    
> *    연결된 next node를 모두 탐색해서 다시 next로 갈때도 최소 경로인지 check    
> *    위가 true -> Q push(next node 와 지금까지 path 의 총 cost)    
3. dist[nxt node] 값을 Q push 할때 update  
4. BFS로 모두 탐색후, dist[] <ㅡ root로 부터 모든 정점 까지의 최소 비용이 기록됨.   
        

## ✌️ Code  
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
const int MAX = 1e9;

vector<pair<int, int> > edges[1005]; 
int N, M, a, b, c, start, target, ans, dist[1005]; 
priority_queue<pair<int,int> > PQ;

int main(void){
    ios::sync_with_stdio(0); cin.tie(0); 

    in2(N,M);
    loop(i,0,N+1) dist[i]= MAX; // <--- MAX 
    while(M--){
        in3(a,b,c); 
        edges[a].push_back({c,b}); //{cost, node}    
    }
    in2(start, target); 

    PQ.push({0,start}); //{cost, node}
    dist[start] = 0; 

    while(!PQ.empty()){
        auto cur = PQ.top(); PQ.pop(); //lower cost pop out first 
        // current Cost already greater --> Dont need to go further  
        if(dist[cur.Y] < -cur.X) continue; 
        for(auto nxt : edges[cur.Y]){ // Go search what next node is available
            if(dist[nxt.Y] <= dist[cur.Y] + nxt.X) continue;  // Dont try if the cost is already big 
            dist[nxt.Y] = dist[cur.Y] + nxt.X; // Others, Update the lower cost 
            PQ.push({cur.X - nxt.X, nxt.Y}); // and push it into PQ {-cost total, nxtNode} 
            // negative cost gives the lowest one out of PQ first
        }
    }
    out1(dist[target]);
}

```