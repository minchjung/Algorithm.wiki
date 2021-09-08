# 📁 550 BruteForce G4 17406 -백준(BOJ) 배열 돌리기4 
### 🧾 문제    
>[__전체링크__](https://www.acmicpc.net/problem/17406)
### Soln☝️  경계면을 검색하면서 바꾸는 로직   
* dfs 또는 재귀 (backtracking)!!    
1. 경계를 따라 돌면서 4가지 case로 나눠서 값을 할당   
   case1.  row == 경계 첫번째 줄  &&  첫번째 열 < col <= 마지막 열 `원래 열의 왼쪽 값 (j-1)`  
   case2.  경계 첫번째 줄 <= row < 마지막 줄  &&  col == 첫번째 열 `원래 줄의 아래 값 (i+1)`        
   case3.  경계 첫번째 줄 < row <= 마지막 줄  &&  col == 마지막 열 `원래 줄의 위쪽 값 (i-1)`  
   case4.  row == 경계 마지막 줄  &&  첫번째 열 <= col < 마지막 열 `원래 열의 오른쪽 값(j+1)`  
2. 재귀로 경계면을 안쪽으로 좁혀가면서 1번을 수행    
3. 경계의 시작이 끝 지점과 같거나, 보다 커지면 재귀 break   
4. 행렬을 규칙대로 한번 다 수행 함    
### Soln✌️ 순열 !! 
1. `r,c,s` 케이스가 최대 6개 들어 오는데, 
   어떤 순서로 경계 탐색을 하느냐에 따라 값이 다르다.  
2. 가능한 순서 조합, 즉 모든 순열 케이스를 가져와  ☝️번 dfs탐색을 해줘야 한다.  
### Soln🤟 최소 해  
1. dfs 을 마치고 return 될 때마다,  
2. 바뀐 행렬의 모든 row 의 합을 얻어,  
   `ans=min(ans,sum(rowList))` 형태로 Update 해준다.   
### 🖖 참고  
1. 탐색 과정에서 행열을 좁히며 시간 복잡도를 줄일 수 있으나,  
2. 최종적으로 행렬을 모두 바꾼 후에 해를 구해야 하기 때문에,  
   중간에 `break` 조건이 없다.      
3. 즉, 완전 탐색, 구현, 브루트포스라  할 수 있다 !!    
4. 탐색 중간 로직으로 backtracking, dfs, 순열등을 활용해 풀이한 case.  
### Source Code
```py 
N, M, K = map(int, sys.stdin.readline().split())  
board =  [ list(map(int, sys.stdin.readline().split())) for _ in range(N) ]
rotate = [ list(map(int, sys.stdin.readline().split())) for _ in range(K) ]
temAns = [ ]

def dfs(r, c, s) :
    if s == 0 : return  
    start = [r-s-1, c-s-1]
    end = [r+s-1, c+s-1]
    ref = [ t[:] for t in temAns ]
    for i in range(start[0], end[0]+1) :
        for j in range(start[1],end[1]+1) : 
            if start[0] <= i < end[0] and start[1] == j : 
                temAns[i][j] = ref[i+1][j]
            elif start[0] == i and start[1] < j <= end[1] : 
                temAns[i][j] = ref[i][j-1]
            elif start[0] < i <= end[0] and end[1] == j : 
                temAns[i][j] = ref[i-1][j]
            elif end[0] == i and start[1] <= j < end[1] : 
                temAns[i][j] = ref[i][j+1]
    dfs(r,c,s-1)      

ans = 100*100 
rot_combi = list(permutations( rotate, K ))
while rot_combi : 
    temAns = [ b[:] for b in board]
    for setCombi in rot_combi.pop() : 
        row, col, sss = map(lambda x : x , setCombi)
        dfs(row, col, sss)
    for rowList in temAns : 
        ans = min(ans, sum(rowList)) 
print(ans)
```   
### 🔒 issue1   
하나의 r,c,s 케이스를 탐색 할때,    
참고가 되는 2차원 행렬이 연결 되어야 한다.      
즉, r,c,s 탐색을 2번 해야 된다면,    
첫번째 케이스로 행렬은 바뀔텐데 ..      
두번째 케이스로 탐색할땐 이 바뀐 행렬을 참조해서    
행렬을 바꾸고 최종 return 해줘야 된다.    
여기서 또 원래 행렬은 바뀌지 않아야 한다.    
### 🔒 issue2   
참조할 행렬을 그 때마다   
deep copy 또는 다른 주소 값을 가지는 list를 만들어야 함.        
문제는 `ref = [ t for t in temAns ]` 이런식으로 주면        
다른 주소 값을 가지는 행렬을 만들었다 생각했는데    
2차원 배열이라 t 값 자체가 리스트 이기 때문에    
결국 같은 주소 값을 넘겨 주는 꼴.    
### 🔑 Soln for issues
` ref = [ t[:] for t in temAns ]` 
리스트 전체를 슬라이싱으로 받아서 새로운 리스트를 넘겨주면  
다른 주소 값으로 할당 된다.  

### 유사한 문제
[Programmers 행렬 테두리 회전](https://github.com/minchjung/Algorithm/blob/main/Programmers_Bruteforce.py)   
 
     
