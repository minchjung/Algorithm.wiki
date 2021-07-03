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