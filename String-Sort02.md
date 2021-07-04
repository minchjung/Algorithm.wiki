# 550 DS V1 169968 - BOJ(백준) 차량 번호판1
## 🧾 문제 
[전체 문제](https://www.acmicpc.net/problem/16968)    
 
## 🔑 Soln 전체 Source Code
```cpp
#include<bits/stdc++.h>
using namespace std; 

stack<pair <int, char> > st; 
string ss ; 
int main(){
    int ans = 1 ; 
    cin >> ss ;
    // Stack에 Pair {max경우의수, char} push 
    for(int i = 0 ; i < ss.size() ; i++){
        if(ss.at(i)=='d') st.push({10,ss.at(i)}); 
        else st.push({26, ss.at(i)});
    }

    while(!st.empty()){
        auto cur = st.top(); st.pop(); // pop 해서 꺼냄
        if(st.empty()){  // 꺼내고 stack empty 면  
            ans*= cur.first; // 마지막 값으로 ans update 후
            break;  // break
        } 
        // 현재 cur 문자와 stack.top 과 비교해 연속된 같은 문자시
        if(cur.second == st.top().second){ 
            auto tem =st.top(); st.pop(); // stack 최상단을 pop해서 max경우의수-1 해준다
            st.push({tem.first-1, tem.second}); // 그리고 다시 push
        }
        ans *= cur.first; // 현재 max 경우의수를 ans에 곱해서 update
    }
    cout << ans ; 
} 
```
4개 밖에 되지 않기 때문에 Stack을 써보기로..    
Stack을 {max 경우의 수 와 해당 문자}의 pair로 묶어서 모두 push.     
=> 만약 숫자라면 10개 (d)    
=> 만약 문자라면 26개 (s) 
그리고 dfs 형태로 ..  
pop 해서 현재 pair (ex. 26,s) 와   
stak top pair (ex, 26,s)를 비교해  
같으면 stack top을 (ex 25,s)로 바꿔주고 
현재 pair의 첫번째 값인 max 경우의 수를  
ans에 누적으로 저장해 준다.  
 