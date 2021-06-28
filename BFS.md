
# 📁 611 BFS G5 9019 - 백준(BOJ)9019 DSLR 
### 🧾 문제 요약 
> 0 이상 10,000 미만의 수 A가 주어지면     
> 정해진 연산 규칙 D, S, L, R에 따라 숫자를 바꿀 수 있다.  
> 입력으로 테스트 케이스, A와B가 주어지는데  
> A는 초기 넘버    
> B는 A를 DSLR 규칙으로 변환 시켜야 할 타켓 넘버.     
> 이때, DSLR 의 최소 사용횟수로 타켓 수 B를 만들고,     
> 그때의 DSLR 수행 내역을 순서대로 출력한다.     
> [__전체링크__](https://www.acmicpc.net/problem/9019)   


  

### 🔒  issue   
```python 
T = int(input())
opList=["D","S","L","R"]
for _ in range(T):
    A,B = map(int, sys.stdin.readline().split())
    minAns=10000000
    ans=""
    for i in range(4): # <- 필요x 
        vis=[False]*10020
        q = deque()
        q.append([A,0,""])
        vis[A]=True  
        while q :
            num,cnt,op = q.popleft()
            if minAns == 0 or minAns ==1 : break 
            if cnt >= minAns : break
            if num ==  B :
                minAns = min(minAns,cnt)
                ans=op  
                break  
            for nextOP in opList: # 여기서 할텐데  
                tem = checkOP(nextOP,num)
                if vis[tem] : continue 
                vis[tem] =True  
                q.append([tem, cnt+1, op+nextOP])
```
> 바보같은 실수   
> Queue의 최초 값으로 D S L R 시작점을 각각 따로 잡아야 겠다는 생각이 들었다.      
> 그래서 위를 수행하려, __초반에 for 문을 4번 먼저 돌리고__  
> BFS 로 넘어갔는데,    
> 이미 __BFS 과정에서 초기 작업이 중복되서__ 수행된다.  
> 즉, 하나의 case 에서 BFS로 최종 답을 얻는 과정을 4번을 하고있다.  
> 당연히 __시간 초과 !!__  

### 🔑 Soln    
```python 
T = int(input())
opList=["D","S","L","R"]
for _ in range(T):
    A,B = map(int, sys.stdin.readline().split())
    minAns=10000000
    ans=""
    vis=[False]*10020
    q = deque()
    q.append([A,0,""])
    vis[A]=True  
    while q :
        num,cnt,op = q.popleft()
        if cnt >= minAns : break
        if num ==  B :
            minAns = min(minAns,cnt)
            ans=op  
            break  
        for nextOP in opList: 
            tem = checkOP(nextOP,num)
            if vis[tem] : continue 
            vis[tem] =True  
            q.append([tem, cnt+1, op+nextOP])
    print(ans)
```
> 4번 돌리는 for문을 삭제하면 간다하게 해결된다.  
> ~~당연히..~~  


### 🖖 풀이 로직 
> 1. **발상**   
> 해를 탐색하는 과정에서    
> 여러가지 탐색 방법이 존재 +     
> 이전 과정과 다음 과정의 루트의 필연성 +   
> 최소값 or 최단거리를 원한다.    
> BFS가 떠올랐다.        
> 연산 수행 횟수가 que의 prority를 결정 짓는 요소로     
> que 값에 넣고 항상 현재 노드의 상태에  
> 포함되어야 한다고 생각했다.         
> ~~그런데 하다보니 그냥 했다~~   
> (전역 선언 후 update 방식X)  
> 그리고, 최종 답인 수행과정 또한  
> 현재 노드 상태와 동기화 시켜줘야한다.    
> que에 넣고 데리고 다녀야 된다.  
>   
>2. **구성**  **및** **필요사항**  
>> a). Queue   
>> * 현재까지 노드 이동 횟수  
>> * 현재 숫자 
>> * 현재까지 수행한 누적 DSLR 연산 값   
> 
>> b). Visit 
>> * 여기서 Visit Check 노드는 변환 가능한 숫자! 0~ 9999    
>> * 연산 도중 앞에서 이미 계산한 결과가 나오게 되면   
>>       무한 Loop에 빠질것 같다는 감이 와 정할 수 있었다.    
>> * 미리 Visit 노드로 체크해 주고 방문했다면 큐 삽입 자체를 X  
>
>>c). DSLR 연산과정   
>> * 함수로 처리 


    
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS3_611_BFS15/611%5BBFS%5D%5BG5%5DDSLR_9019_py.py)