## Programmers 모음사전 
#### :point_up: Solution 
중복순열   
python 내장 모듈 product로 쉽게 구현 가능 !!  
cpp는 combination을 do-while로 한번 더 거치는 과정이 필요 !!  
js는 해당 모듈이 없다 !!  

1~6번까지 1번, 2번, 3번, 중복 가능하게 순열을 ~ 6번까지 loop !!  
결과를 그때마다 join으로 문자열로 만들고 배열에 담는다.   
6번 중복 순열 결과를 배열로 이어서 붙여주고 마지막에 sort!!          
`pythons` 은 배열 `concat`이 `+=` 연산으로 가능       

#### :crossed_fingers: Source Code by py
```py 
from itertools import product
def solution(word) :
    ans = [];
    for i in range(1,6): ans += [''.join(comb) for comb in product('AEIOU',repeat =i)]
    ans.sort()
    return ans.index(word) + 1 
```