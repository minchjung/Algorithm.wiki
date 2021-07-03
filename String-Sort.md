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

## 🔑  Soln for py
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

파이썬의 문자열 list화 후    
Slicing으로  뒤에서 부터 처리하면   
(del로 한방 Pop 또는 join 으로 한번에 문자열 추출 )    
if 검사 문자열 in 문자열List[슬라이싱] 등등 => 빠르다      
(파이썬 기본 List 는 Linked List 가 아니기 때문에      
 앞에서 del 같은 형태로 지우면 비효율적)    
그런데 중간에서 순차적 또는 앞->뒤 뒤->앞으로   
순차적 리스트 추출 또는 조회는  
슬라이싱으로 O(NlogN)으로 선형 복잡도로  
pop() 조회 등의 선형 복잡도 보다 빠르다     
[__참조__](https://mytodays.tistory.com/23)  

## 🔑  Soln for CPP 

```cpp
#include <stdio.h>
int idx ,st,bt,i, x, l,h,f;
char bf[1000040], b[40], s[1000005];
int main() {
	fread(bf, 1, 1000040, stdin);
	do{s[st++] = bf[idx++];} while (s[st - 1] != '\n');
	s[st - 1] = 0;
	do {b[bt++] = bf[idx++];} while (b[bt - 1] != '\n');
	l = bt - 1;
	for (; s[i]; i++, x++) {
		s[x] = s[i];
		if (s[x] == b[l - 1]) {
			h = 0, f = 1;
			for (h = 1; h < l; h++) {
				if (s[x - h] != b[l - h - 1]) {
					f = 0;
					break;
				}
			}
			if (f)x -= l;
		}
	}
	s[x] = '\0';
	printf("%s", x ? s : "FRULA");
}
```
[__참조__](https://www.acmicpc.net/source/17586206)  
  

