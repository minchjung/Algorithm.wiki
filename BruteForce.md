# 📁 530 BruteForce S1 14225 -백준(BOJ) 부분수열의 합 
### 🧾 문제 요약   
> 수열이 주어지는데, 해당 수열의 부분 집합으로 수열의 합을 나타낼때     
> 나타낼 수 없는 가장 작은 수를 구하는 것.  
> (BackTracking)으로 풀이 하려는데  (결국 DP 와 DFS의 이상한 짬뽕 형태로..)  
>[__전체링크__](https://www.acmicpc.net/problem/14225)
### 🔒  issue1   
```python 
S = list(map(int, input().split()))
ref = [False]*(max(S)*2+1)
```
>  위와 같이 __메모 참조 리스트의 max 길이__ 설정하는데 있어 오류를 범함.  
>  주어진 수열의 최대값에 2배를 하면 넉넉하리라 생각했는데,   
>  Runtime error (index out of bounds)가 떴다.  

### 🔑 Soln1    
```python 
S = list(map(int, input().split()))
ref = [False]*(max(S)*n+1)
```
> 생각해보면, __모든 수열의 값들이 동일하게 n개 만큼__ 있을 수 있다.   
> __최대값*n__ +1 만큼 잡아주면 최대 길이를 설정하게 된다.    
> 항상 넉넉히!! 최대값*(n+1)할려다..

### 🔒 issue2 

```python 
for i in range(n+1):  backTrack(i+1)
for idx, num in enumerate(ref):
    if idx ==0 : continue 
    if num ==False : 
        print(idx)
        break
```
> __길이가 1 인 수열이__ 들어 올때,   
> 참조 리스트에서 index 0 무시하고 1부터 확인하게 되면   
> 수열 크기가 1이고 __수열 값도 1인 입력__ case에서 출력값이 없게된다.    
### 🔑 Soln2   
```python
for i in range(n): backTrack(i+1)
for idx, num in enumerate(ref):
    if num ==False : 
        print(idx+1)
        break
```
> 그냥 index +1 값이 참조 숫자라 놓고 수정해 주면 해결된다.  
> 0 무시후 +1 잡아두고, __해당 숫자와 참조 index를 동일하게 두는 버릇이__ 있는데,  
> __한번더 생각__ 할 여지가 있다는것! 명심하자    

### 🖖 참고1 
> 수열의 최대 크기가 20 이고 max 숫자는 10만.   
> ref를 최대로 조회하게 되면 빅오= O(200만) 
> 
> 20개 원소의 부분집합을 1개 부터 20개까지 조합할 경우의 수는   
> ~~모르겠고 최대 조합 경우의수가 20개의 절반인 10개를 조합할 경우이다.~~  
> ~~대충 계산하면 20만 정도고,~~  
> ~~20번 모두가 20만 경우의 수를 가진다고 가정해도 total 400만 경우의 수~~  
>  
> 바보.. 2^n임 => 2^20 = 1024 * 1024 = 대충 104만  
> 조합을 체크하고, 참조 List를 조회 하는 for문은 독립이고, O(200만 + 104만 +알파) = O(304만)   
> 오차 범위를 5배로 잡아도 1500만   
> 넉넉 잡아 2000만번 정도의 연산이 필요   
> 제한시간은 2초로 넉넉.  그냥하면 된다.  
> 라고 생각해 메모 조회로 풀어갔다.      
> 최대 시간: 620ms  
### 🖖 참고2
> 풀이를 구글해 보면 비트마스크 연산의 대표적 예제라고 하면서 다들 풀고 있다.  
> 뭔지 모르것다 ㅠ  
> 다음에 알아보자 비트마스크!    
👉 [__비트마스크__](https://github.com/minchjung/Algorithm/wiki/BitMask)       
 
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS2_530Reculsive09_py/S1_14225.py)