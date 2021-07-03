``` py
import sys 

string  = list(sys.stdin.readline().strip()) 
bomb =  sys.stdin.readline().strip() 
N = len(bomb) 
stack = [] 

for i, s in enumerate(string) :
    stack.append(s)    # 문자열을 하나씩 stack push
    if s == bomb[-1] and stack : # 마지막 글자 같을때 폭발 문자열인지 거꾸로 검사
        cnt = 0 
        tem = "" 
        while(stack ) : # stack 존재 하면 
            tem = stack.pop() +tem # 뒤로 pop해서 문자열을 tem에 저장
            cnt+=1  
            if(cnt == N ): # 폭발 문자열 길이 만큼 pop()하면 아래 체크 
                if (tem == bomb) : break  # 그게 폭발 문자열이면 그냥 break
                for t in tem : # 그게 아니면 다시 주워 담아준다 
                    stack.append(t)  
                break  # either way you have to break the loop since it meets all required length   

if not stack : print("FRULA") # 모두 pop되서 stack empty면 답으로 "FRULA" 출력
else : # 아니면 
    ans = "" 
    for s in stack : # 남아 있는 문자열 모두 다시 붙여서 출력  
        ans += s ;
    print(ans)
``` 
## 🔒 issue
시간 초과 ... ;;   
문자열을 stack에 하나씩 넣으면서     
검사시 다시 pop 하고    
폭발 문자열이 아닐때는 다시 stack push    
하기 때문에 문자열 최대길이인 100만 문자열이 주어질때,    
폭발 문자열이 하나도 없다면 (폭발 문자열 최대 길이 36)    
36번 push -> 36번 pop -> 36 push 를 대충 계산하면  
(36)^(3 * 2777)  = 무한대..   

```py
for i, s in enumerate(string) :
    stack.append(s)    
    if s == bomb[-1] and i >= N : 
        cnt = 0 
        boolCheck =False
        while (cnt <N):
            if stack[i-cnt-bombCnt] == bomb[N-cnt-1] : boolCheck = True 
            else : 
                boolCheck = False 
                break 
            cnt += 1
        if boolCheck : 
            while(cnt) : 
                stack.pop()
                cnt-=1 
            bombCnt += 1*N

```
## 🔒 issue2
그러면 날려야 될때만 pop 해서 날리자   
왜 이런 생각을 했을까.. 
그래봤자  
최장 case 는 
36^(2*27777) = 무한대  

## Soln for both
```py
string  = list(sys.stdin.readline().strip()) 
bomb =  sys.stdin.readline().strip() 
N = len(bomb) 
stack = [] 

for s in string : 
    stack.append(s) # stack 하나씩 push
    if s == bomb[-1] and ''.join(stack[-N::]) == bomb : del stack[-N::]  
     # join 과 list Slicing !!! 활용 !! 
    
if stack : print(''.join(stack))
else : print("FRULA")
```

당연히 C++로 해야겠다..  가??      
문자열 처리는 파이썬이 꾀 효율적인데   
난 뭘 하고 있나 라는 생각이 ㅠ  

  

