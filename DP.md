# 📁 1000 DP G5 12865-백준(BOJ) 평범한 배낭
## 🧾 문제  
[__전체링크__](https://www.acmicpc.net/problem/12865)  
## ☝️ 시도1 

모든 조합을 검색하고, 그 중 max 해를 얻으려고 시도.    
그러면 시간 초과가 난다. 

## ✌️ 시도1 코드 C++
```cpp
#include<bits/stdc++.h>
using namespace std; 

vector<int> wei ;
vector<int> val ;
vector<int> vec ;  
int N, K , W, V, ans=0 ;  

int funcCombi(){
    int tot = 0 ; 
    do{ int tem = 0 ;
        int temW = 0 ;
        for(int i = 0 ; i < vec.size(); i++){
            if( ! vec[i] ) continue ; 
            tem += val[i] ;
            temW += wei[i] ;
            if (temW > K){
                tem = 0 ;
                temW = 0 ; 
                break;
            }
        }
        tot = max(tot, tem); 
    }while(prev_permutation(vec.begin(), vec.end())) ; 
    return tot; 
}

int main(){
    cin >> N >> K ; 
    for(int i = 0 ; i < N ; i++ ){
        cin >> W >> V ; 
        wei.push_back(W); 
        val.push_back(V); 
        vec.push_back(0) ;
    }
    for(int i = 0 ; i < N ; i++ ){
        vec[i] = 1 ;
        ans = max(ans, funcCombi()); 
    }
    cout << ans; 
    return 0 ; 
}  
```
## ☝️ 시도2
DP임을 알고 부분해가 global 해가 될 수 있는   
점화식을 생각하려 했는데,         
시간 초과를 면하지 못했다. ㅠ        
아래 코드는     

Backtracking으로!    
끝에 도달 하면 return 시키고  

가방에 넣을 수 있으면 넣는 케이스로 node+1,  
넣지 않는 케이스로 node+1 해주면서   
backTracking 인자로 (탐색노드,현재 가방무게) 를    
계속 재귀 인자로 담아준다.  

재귀에서 최종 return 해온 값들의  
max를 메모하는 방식으로 했는데.. 틀렸다가 나온다 ㅠ    

```cpp
#include<bits/stdc++.h>
using namespace std; 

vector<int> wei ;
vector<int> val ;
vector<int> vec ;  
int N, K , W, V;  

int knapsack(int node,int weight) {
	if (node == N) return 0;
	
	int res = 0;
	if (wei[node] <= weight) 
		res = knapsack(node + 1, weight - wei[W])
		+ val[node];
	res = MAX(res, knapsack(node + 1, weight)); 
	return res;
}
int main(){
    cin >> N >> K ; 
    for(int i = 0 ; i < N ; i++ ){
        cin >> W >> V ; 
        wei.push_back(W); 
        val.push_back(V); 
        vec.push_back(0) ;
    }
    cout << kapsack(0,K); 
}  

``` 
## Kanpsack !! 
이 문제는 2차원 동적 계획법을 활용하는  
전형적인 알고리즘 예제라고 한다.   
이름도 [0/1]KnapSack algorithm   


블로그, 유투브등을 계속 봤는데 이해가 잘 안됬었는데  ㅠㅠ  
자세하게 Top-down, Bottom-up 모두 칠판에 적어가며 써주는  
유투브 영상의 도움을 크게 얻었다.       
[참조 유투브](https://www.youtube.com/watch?v=xCbYmUPvc2Q)  

일명 냅색 알고리즘은 크게 2가지 유형이 있다고 한다.    

첫째로, Fraction !!  
무게 대비 가치를 계산해 가중치가 높은 순서대로 정렬    
그리고, Greedy 하게 해를 탐색하는 방법    
Fraction 의미 그대로   
===> Sack에 담을 물건이나 노드 값을 쪼갤 수 있을 때 가능하다.  

둘째로, 0/1 <- False / True   
Sack에 담을 물건이 쪼개 질 수 없는 상태  
담거나 아니면 담지 않거나  
두 가지 case로 나눠야 할 때이다.  
0/1 Knapsack은 항상 Fraction의 해에 포함된다.  
fraction 그리디의 해 보다 절대 클 수 없다고 한다.  
당연하다. Fraction으로 쪼개서 맥시멈으로 꽈아악 채운 경우가 그렇지 못한 경우가 보다 클 수 밖에없다(or 같거나)  

이 문제는 0/1 knapsack의 전형적인 유형이다.  

## ☝️ 풀이 
우선 dp 메모를 2차원으로 메모 한다는 것을 받아 들이고   
부분 해가 최적의 해가 된다면,    
부분 탐색에서 메모에 저장될 해의 값은  
그 때의 최적의 해 max value 값이어야 한다. 

그러면 1차적 탐색은 노드(물건)로 하고, 2차 탐색은 남는 탐색 조건 중 무게 밖에 없으니 무게를 탐색 해 주는데 이때 가방의 무게를 0kg ~ 주어진 max kg 까지 2차원으로 탐색해 줘야 한다는 것이 결론이다.       

느끼는 바로는 물건은 Fake 노드라는 느낌이 강하게 들고 실제로 동적으로 Memozation을 탐색하고, 그 때마다 값을 변경해야 될 트리는 가방의 무게라는  생각이 들었다.    
(Fake node라는게 물건끼리 반드시 연결 되어있지 않기 때문.)    

물건이 노드라면 1번에서 2번으로 가도 되고 안가도 되는것이며, 또, 1번에서 3번도 가도 되고 안가도 된다.    
즉, 물건 끼리는 느슨하게 연결되 있다.  
결론적으로 물건마다 가방에 넣을 지 안 넣을지를 판별해야 하는데 이를 DP로 구현하고  DP의 메모할 ~~__트리 대상은__~~ (👈  **문제의 용어**) 해당 물건에서 가방의 무게로 해주는 것이다.    

예를들어 1번 물건에서 2번으로 갈때, 2번을 Skip 할 건지, 2번을 담을건지, 둘 중의 어느 값이 최적 해 인지 선택해야 한다. 이 선택을 어떻게 할지 물어 봐야할 동적 메모 리스트 = DP 가 존재 해야 하는데, 이 DP는 1번 물건에서  모든 가방의 무게에 대한 최적의 해를 가지고 있어야 그 것이 가능하다는 결론을 내릴 수 있다. 
즉, 가방 무게가 동적으로 변할때 마다 DP에 그 값을 조회로 알아 보고 비교해서 최적의 해를 구하면 된다.  

조금 더 자세히 예를 써보면 가방 용량 7kg 가 주어지고,       
1번 물건의 무게=2kg, val=2, 이라 하면  
1번 물건에 대해 가방이 0kg, 1kg, 2kg, ... 7kg   
각각의 최적의 해를 기록해 준다.      

가방이 0 kg라면 무게 2kg인 1번 물건은  
담지 못하기 때문에 해 = 0 이 되고  
가방이 2 kg 부터 2라는 값을 가지게 된다.      

이를 dp 메모로 표현해보면  
dp[1번물건][가방의 무게case]는 ..  
dp[1][0kg] = 0   
dp[1][1kg] = 0   
dp[1][2kg] = 2    
dp[1][3kg] = 2    
..   
..  
..      
dp[1][7kg] = 2    
로 기록할 수 있다.    

여기서, 
1번 물건은 첫번째 case 이기 때문에  
(첫번째 물건을 무엇으로 할지도 중요하다. 그것은 뒤에...)    
가방 무게가 동적으로 변하는 case를 고려하지 않아도 된다.  

nxt   
2번 무게5kg , val=5 라고 가정 하면    
2번을 담을 수 있는 5kg 가방 부터 0이 아닌  
해를 가질텐데  
이때, 담을 것인지 skip 할 것인지  
둘 중 하나를 DP의 메모를 조회해서 결정 해 준다. 
이번엔 첫번째 케이스가 아니기 때문에 이전 케이스를  
고려해줘야 한다. 

만약 2번 물건을 5kg가방에 담는 Case라면  
2번 물건을 담고 남는 가방 용량은 0kg이 되고, 이때 1번 물건의 가방무게가 0kg 일때의 부분 해에다가 2번 물건의 가치를 더해 주면   
2번을 담는 케이스의 부분해가 될 수 있다.  
 
2번물건을 담고 남은 용량으로 1번 물건의 최적해 값까지 고려해 주었기 때문에 1번 물건이 실제로 담겼는지 안담겼는지는 관심 밖이라 할 수있다.  
그냥 2번 담고 남는 용량으로 1번의 최적해를 물어보고 그 값을 가져오면 되는것이다.  
이때 상황 (2번을 담는 상황)의 해는     
1번 0kg 배낭의 부분 해(0) + 2번 물건의 가치(5)= 5 가 되고    
dp로 표현하면  
dp[2번 물건][5kg 가방] = dp[1번 물건][5kg - 2번무게 5kg] + 2번 물건 가치 
가 된다.  

2번 물건을 담으면 남는 무게가 0이라서  
비교할 필요도 없지만 남는 무게로  
이전 물건의 부분 해를 조회해야 한다는 것이 중요하다.  
이것을 임시값으로 다음과 같이 두고, 이제 2번 물건을 담지 않았을때의 부분 해와 비교해 보자. 
임시VAl_01 = dp[1][0] + 2번 물건의 val = 5   

2번 물건을 담지 않을때의 CASE를 살펴본다면   
물건을 담지 않았기 때문에 남는 용량이 곧 현재 가방 무게와 같다.   
즉, 1번 물건의 조회대상은 5kg이 된다.  
복잡하지 않고 간단하기 때문에 바로 dp 코드로 보는것이 더 이해하기 쉬울 것 같다.    
dp[1번 물건][5kg] = 2   
임시 값으로 아래와 같이 나타내고 이제 2번 물건을 담을때와 담지 않는 케이스를 표현된 임시_VAL로 비교해보자.  
임시VAl_02 = dp[1][5] = 2     

임시VAl_01 > 임시VAL_02 이기 때문에    
dp[2번 물건][가방무게 5kg]의 최적의 해는  
2번 물건을 담지 않는 케이스가 아니라        
담았을 때의 케이스고 그때의 값인 5 가 바로   
Dp[2][5]지점의 최적의 해가 된다.       
dp[2][5] = 5   

이제 (물건갯수) *( 가방 최대 용량 )만큼 탐색해서  
물건을 담을때와 담지 않을때를 그 바로 전의 구해둿던 부분해를 비교하며 그때마다 최적의 해를 골라 주면 된다.   
즉, 동적으로 변하는 가방 무게를 모두 리스트화 해서  
인덱스 참조로 계속해서 비교 결정 해 주면 되는 것이다.    


## ☝️ 풀이 코드 
```py
N, K = map(int, input().split())
board = [  list(map(int, input().split()))  for _ in range(N) ]
board.sort(reverse=True) # <- issue 1

dp = [ [0]*(K+1) for _ in range(N+1) ]
for i in range(1,N+1) :
    curW = board[i-1][0]
    curV = board[i-1][1]
    for sackW in range(K+1) :
        if curW > K : dp[i]=dp[i-1]
        if curW > sackW : continue  
        dp[i][sackW] = max(dp[i-1][sackW-curW]+curV, dp[i-1][sackW])
print(dp[N][K])
```
## 🔏 트리 DP 와 knapsack 7/29
knapSack이 트리DP 이냐? 라는 부분에 대해 다시 한번 생각해볼 문제다..  (form  규현, thanks bro)  
물건을 노드라고 보고  물건을 따라 탐색 하는 과정은 (내 생각엔 완변학 ) 트리 구조다.    
그런데 나는 가방 탐색 과정을 트리 라고 언급 했으니 문제의 소지가 있을듯 하다..   

위 과정은 Top down 이라고 볼 수 있는데 Bottom up 으로 보게 되면    
하위 트리 구조의 해 중, 최적의 해가 상위 노드의 해가 되며,     
최종 root의 해가 tree 의 해가 되는 구조로서..    
트리 DP 일거다.. ~~아닌가?  맞을거다  (물론 물건이 노드임)~~  
그리고, undirected, acyclic graph로 트리 구조는 일단 맞다 ..  
그런데 이렇게 greedy 하게 탐색 하는데  
tree를 운운하는게 뭔가 맞지 않아 보이는건 확실하다.   
  
root 에서 크게 둘로 나뉘는 이진 트리라고 가정하면   
한 쪽 트리를 쭈욱 탐색하고 나머지는 하나는 그렇지 않다.    
DP로 하위 트리 중의 최적의 해를 조회(DP)로 해결 하기 때문에  
엄밀히 간선을 따라 양방향으로 이동 하고 있는 모습은 아니다.  

~~다시 오자 나중에 꼭!!~~  
탐색 과정을 어떻게 보냐에 따라 차이가 있을 수 있지만,  
결론적으로 트리 구조로 보고 문제를 풀거냐?  
하면 아니다가 결론인 것 같다.  
dp로 순차적 탐색 하는 과정이   
tree 의 계층 구조의 흐름과 맞지 않아 보인다.     
용어를 잘 파악하고 쓰자!!  