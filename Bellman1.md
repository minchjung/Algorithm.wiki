# 📁 1865 Bellman Fords[Graph] G4 웜홀(1865) 
## 🧾 문제
> [**BOJ 웜홀**](https://www.acmicpc.net/problem/1865)
## ☝️ Bellman Fords Algorithm
Bellman Fords is to find optimize of the **min distance**  
from start position to every vertex in a weighted graph          
Unlike Dijkstra algorithm, you can have an answer for the **cyclic graph**        
Thing is to init **distance[every node] = INF**, so that you can set your **start node = 0**     
and update minimum distance every time you go visit by   
comparing distance that already exists and computing one via current node       
Plus, you dont get an answer if its **negative cycle**  

For this problem, you just need to find out whether this graph has negative cycle or not    
,which also means that Bellman Fords works or not      
[Bellman Fords Reference ](https://ratsgo.github.io/data%20structure&algorithm/2017/11/27/bellmanford/)  


## ✌️ Code 
```cpp
#include<bits/stdc++.h>
using namespace std; 

typedef vector<pair<int, int> > vpii; 
#define X first 
#define Y second 
#define loop(i,a,b) for (int i=a; i<b; i++) 
#define in1(a) cin >> a 
#define in2(a,b) cin >> a >>b 
#define in3(a,b,c) cin >> a >> b >> c  
#define out1(a) cout << a << "\n" 
#define out2(a,b) cout << a << " "<< b << "\n"  

const int MAX = 1e9; 
int TC, N, M, W, a, b, c, ans ;
int main(void){
    ios::sync_with_stdio(0); cin.tie(0);
    in1(TC); 
    while(TC--){
        vpii board[505] = {}; // board[node] = { {adjcent node1, distance1}, {adj node2, dist2}, ...}
        int ans[505] = {MAX}; // All distance initialize to INF or MAX

        in3(N,M,W);
        loop(i,0,M){
            in3(a,b,c); 
            board[a].push_back({b,c}); // undirected edges 
            board[b].push_back({a,c});
        }
        loop(i,0,W){
            in3(a,b,c);
            board[a].push_back({b,-c}); // directed edges (warmhole -> negative distance)
        }
        bool check = false; 
        ans[1] = 0; // start from any node and let distance[start] = 0
        loop(nodeNum,1,N+2){ // you count a number of nodes (just over a number of total nodes ) 
            loop(cur,1,N+1){ // current node 
                for(auto nxt : board[cur]){ // Search all adjcent node from current node
                    // if distance of next node is bigger than the one via current node
                    if(ans[nxt.X] > ans[cur] + nxt.Y){ 
                        ans[nxt.X] = ans[cur] + nxt.Y;  // should be updated for minimum distance
                        if(nodeNum == N+1) check = true;  // if you can update the distance of (N+1) node 
                                                    // which is not available unless it has negative cycle
                    }
                }
            }
        }
        if(check) out1("YES"); 
        else out1("NO");
    }
}
```