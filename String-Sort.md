``` py
import sys 

string  = list(sys.stdin.readline().strip()) 
bomb =  sys.stdin.readline().strip() 
N = len(bomb) 
stack = [] 

for i, s in enumerate(string) :
    stack.append(s)    
    if s == bomb[-1] and stack : 
        cnt = 0 
        tem = "" 
        while(stack ) : 
            tem = stack.pop() +tem
            cnt+=1  
            if(cnt == N ):
                if (tem == bomb) : break 
                for t in tem : 
                    stack.append(t) 
                break 

if not stack : print("FRULA") 
else : 
    ans = "" 
    for s in stack : 
        ans += s ;
    print(ans)
``` 