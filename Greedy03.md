## Programmers 큰 수 만들기 
#### :point_up_2: Solution 
1. 순차적 탐색으로 숫자를 배열에 담는다    
2. 숫자를 버릴 수 있는 기회 k가 available 하면서,   
   현재 탐색하고 있는 숫자가 배열에 담긴 숫자보다 크면,   
3. k 횟수가 가능할 때까지, 더 큰 숫자가 담기도록 pop   
4. 그 외의 상황, k횟수와 무관하게 계속 배열 담는다.    
5. k 기회를 다썼다면, 그대로 배열의 숫자를 return   
6. k가 남아있다면, k만큼 뒤에서 배열을 짜르고, 앞의 숫자 조합을 return   
#### :crossed_fingers: Source Code 
```js
function solution(number, k){
  let ans = [] 
  number.split("").forEach(ele=> {
    while(ans && ans[ans.length -1] < ele && k > 0){
      ans.pop()
      k--;
    }
    ans.push(ele)
  });
  return k === 0 ? ans.join("") : ans.slice(0,-k).join("")
}
```