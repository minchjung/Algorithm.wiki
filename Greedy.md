# 711[Greedy][G1]1285-백준(BOJ)1285 동전 뒤집기
## 🧾 문제 요약 
> N제곱의 정사각 행렬에 동전이 놓여져있다.  
> 동전은 앞뒤로 구분되고,
> 이를 뒤집을 수 있는 방식이 있다    
> 행을 선택해 모두 뒤집거나   
> 열을 선택해 모두 뒤집을 수 있다.    
> 행 과 열을 몇번 뒤집는 제한은 없다.   
> 어떻게든 조합해 주어진 행렬에서    
> 최소가 되는 뒷면 개수를 답으로 출력한다.     
>[__전체링크__](https://www.acmicpc.net/problem/1285)  
## 🔒 Issue1  
> 처음에 뒤집을 수 있는 모든 행렬의 조합을 생각하다가 실패    
> 조합은 할 수 있지만       
> 언제 어떤걸 뒤집고 안뒤집는지 행과 열 방향으로 모두 조회하는게    
> 거의 불가능한 것 처럼 느껴졌다.   

## 🔑 Soln1  
> 구글링을 통해 한 방향을 정해서 나머지는 반대로 계산하고    
> 최소값을 하나씩 얻고들 있었다.    
> ~~거의 모두가 비트 연산을..
[__참조 출저__](https://verybutter.tistory.com/129)

## 🖖 풀이 로직 
> 1. 행과 열 중에 하나를 정해서 바꿀 수 있는 모든 조합을 생성.     
>    (여기서 열을 조합) 
> 2. 케이스 마다 board 를 전부 순회한다.     
> 3. 바꿔야될 순서면 해당 열을 뒤집는데
> 4. 열을 먼저 뒤집지 않고 순회할 때마다 해당 지점에서 동전이  > 바뀌어야할 케이스 인지 체크하고 바꾼다 ~~아니면 그대로~~ 
> 5. T(뒷면) 카운트 
> 6. 위의 4번 값은, 하나의 행에서 열 기준으로 T 를 모두 카운트 > 한것. 
> 7. 열을 모두 다 순회 했을때,  
> 8. 행이 바뀐 케이스를 쉽게 (N-cnt)로 비교해 볼 수 있다.
> 9. 모든 조합에 대해 얻어진 최소값들을 매번 update해서 저장함.
> 10. 마지막까지 모두 돌리고 최종 답을 출력.  

## 🖖 풀이 코드

```py
for i in range(N): 
    for combination in list(combinations(numList,i+1)) : 
        ans = min(ans, goCheck(combination))
print(ans)
```
> 바꿔야할 열의 모든 조합의 케이스를 구성해서  
> 하나씩 `goCheck`으로 넘겨 준다.  
> 
```py
def goCheck(culTo_change):
    global N 
    status=[False]*(N+1)
    tot = 0 
    for row in culTo_change : 
        status[row] =True
```
> `status` 리스트를 둬서 조합으로 넘어온 열 인덱스를  
>  바꿔야 할 인덱스라고 표시해 준다. `True`
```py
    for i in range(N):
        cnt=0
        for j in range(N): 
            cur = board[i][j]
            if status[j] : 
                if cur == 'T': cur ='H'
                else : cur = 'T'
            if cur == 'T' : cnt+=1
        tot += min(cnt, N-cnt)
    return(tot)
```

> board 행렬을 모두 순회 하고  
> status를 단순 조회하여  
> 지금 동전이 뒤집어 져야 하는지 알아본다.  
> 해당 row 에서 열을 모두 순회하며  
> `T`뒷면 카운트한다.  
> 행을 바꾸는 과정을 N-cnt로 알아보고  
> 안바꿨을때와 비교해서  
>  작은값을 선택해 준다 
> 각 행마다 얻어진 최적의 cnt 값을    
> 누적으로 계산해 저장하고 `tot += min(cnt, N-cnt)`   
> 그렇게 return 된 값을 전체적으로 비교해  
> 최소값만을 계속 update해 저장해 준다.  
>`ans=min(ans, goCheck(combination))`  

## 🔒 Issue2 
> 위 과정은  
> 조합을 따로 생성. 또 이를 Check 하기 위한    
> 참조 리스트를 각각 만들어서 행렬을 탐색한다      
> 비트 연산은 참조 와 조합을 따로 생성해줄 필요 없이    
> 행 또는 열 (<-이것도 둘중 하나임)의 가능한 모든 조합을  
> 이중 for문 내에서 
> 구성할 수 있다.   
>  
## 🔑 Soln2  
> 비트연산 로직은 아래를 참조   
> [__비트연산 Working on__](https://github.com/minchjung/Algorithm/wiki/BitMask)   
> [__참조출저__](https://rebro.kr/63)  
## 
[__SourceCode__](https://github.com/minchjung/Algorithm/blob/main/DS3_711Greedy07/py2.py)  