## Programmers 조이스틱
#### :point_up_2: Solution 
1. 상하 결정 : 알파벳 순으로 앞에서 검색한 결과 와 반대로 뒤에서 검색한 결과 중 작은 값을 선택   
2. 좌우 결정   
1). A가 관건    
2). 순차적 loop 탐색시 A가 나타날때 마다 연속된 A까지 count해서    
3). 앞에서 부터 끝까지 이동한 결과 와 A를 만난 순간 뒤로 돌아가서 이동한 결과를 비교해 작은 값을 선택     
4). 좌우 이동값은 계속해서 min 값으로 update 되도록 전역 변수에 담아두고,     
5). 모두 탐색 후, 결론적으로 A를 몇번을 만나도 가장 작은 좌우 움직임을 가지게 됨.  
3. 답 = 상하 최소값 + 좌우 최소값             
#### :crossed_fingers: Source Code by JS 
```js
function solution(name){
  const forward = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("")
  const backward = forward.slice().reverse()

  let ans = 0 ;
  let minMove = name.length -1;
  for(let i = 0 ; i < name.length ; i++){
    ans += Math.min(forward.indexOf(name[i]), backward.indexOf(name[i]) + 1);
    let move = i + 1;
    while(move < name.length && name[move] === 'A') move++;
    minMove = Math.min(minMove , i*2 + name.length - move);
  }
  return ans + minMove
}

```