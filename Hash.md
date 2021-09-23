## Programmers 위장 
#### :point_up:  Solution  
복장의 조합 가능한 갯수만 알면 된다!  
조합을 모두 구할 필요x  

각각의 의상 항목에서 착용하지 않는 케이스를 경우의 수로 포함 시켜주고         
전체 조합의 경우에서는 모두 착용하지 않은 1개의 케이스를 빼주면 된다.  
모두 착용하지 않는 경우는 없다는 문제의 조건 때문이다!        
  
예를 들어,  
 => headgear : 3개, eyewear: 2개, face : 2개      
각 의상 항목 마다 착용 가능한 의상의 갯수가 위와 같으면,  
해당 항목을 착용하지 않는 경우의 수를 포함 시켜 +1 해준다       
 => headgear : 4개, eyewear: 3개, face : 3개      

모든 조합의 경우의 수는 `4*3*3` !!    
3개의 의상 항목 중 1개도 착용하지 않는 1가지의 예외를 빼주면,    
최종 답은 `4*3*3 -1` !!    
  
#### :crossed_fingers:  Source Code by JS 
```js
function solution(clothes) {
  const obj = clothes.reduce((tot, ele)=> {
    tot[ele[1]]  = tot[ele[1]] ? tot[ele[1]] +1  : 1
    return tot
  }, {})
  return Object.values(obj).reduce( (tot, val) => tot* (val + 1), 1 ) -1;
}

```
