# 📁 1200 Dijkstra Graph G5 최소비용 구하기2(11779) 
## 🧾 문제
> [**BOJ 최소비용 구하기2**](https://www.acmicpc.net/problem/11779)
## ☝️ 
**다익스트라 경로 복원 법**   
다익스트라 특징이 지금 노드에서 연결된 next노드를 모두 탐색해   
더 작은 비용으로 갈 수 있는 next 노드만 Q push 한다.       
사이클 이라면, 여러 경로로 한 정점을 방문 할 수 있는데,   
항상 작은 비용만 선택적으로 가보면서 계속 update 한다.    
그 정점이 update 될 때, 이전 정점을 같이 update 해주면서  
기록하게 되면 경로를 복원할 수 있다.    
 
## ✌️ Code  
```cpp
#include<bits/stdc++.h>
using namespace std; 

#define loop(i,a,b) for(int i=a; i< b; i++)
#define in2(a, b) cin >> a  >> b 
#define in3(a, b, c) cin >> a  >> b >> c  
#define out1(a) cout << a << " "
#define out1N(a) cout << a << "\n"
#define out2(a,b) cout << a << " " << b << "\n"
#define out3(a,b,c) cout << a << " " << b << " " << c << "\n"
#define X first
#define Y second
typedef vector<pair <int, int>> vii ; 
const int INF = 1e9; 

int N, M, a, b, c, start, target;
int dist[1005], pre[1005]; 
vii edges[1005];
vector<int> path; 

int main(void){
    in2(N,M); 
    while(M--){
        in3(a,b,c);
        edges[a].push_back({c,b}); // { cost, node }
    }
    in2(start, target); 
    loop(i,0,N+1) dist[i] = INF; 
    priority_queue<pair<int,int> > PQ ; 
    dist[start] = 0; 
    PQ.push({ dist[start], start }); // { cost, node}
    while(!PQ.empty()){
        auto cur = PQ.top(); PQ.pop();
        if(dist[cur.Y] < -cur.X) continue;
        loop(i,1,N+1){   
            for(auto nxt : edges[cur.Y]){
                if(dist[nxt.Y] <= dist[cur.Y] + nxt.X ) continue; 
                dist[nxt.Y] = dist[cur.Y] + nxt.X ; 
                pre[nxt.Y] = cur.Y;  // Memo pre node 
                PQ.push({ cur.X - nxt.X , nxt.Y}); 
            }
        } 
    }
    // path.push_back(end -> pre1 -> pre2 -> .... -> start) 
    int _end = target; 
    while(_end!=start){
        path.push_back(_end);
        _end = pre[_end]; 
    }
    path.push_back(_start);
    reverse(path.begin(), path.end()); // reverse sort 
    
    out1N(dist[target]);
    out1N(path.size());
    loop(i,0,path.size()) out1(path[i]);
}

}

```