## Programmers 복서 정렬하기 
###  :point_up: Issue
승률에 함정이 존재 !   
이긴 횟수만 count 하고 굳이 % 계산을 안해도 되지 않을까 ?   
했지만, `N`은 승률 계산에 포함되지 않는다.  
즉, 이긴 경기나 진 경기만 승률에 포함되는데.. 이는 당연한 상식이라  
문제에서는 따로 설명해 놓지 않았다     
그래서, 계산할 필요 없겠는데? 하고 승률 계산 없이   
tot 이긴 횟수만 카운트 하게 되면 => 절반 이상 wrong!    


### :crossed_fingers: Source Code by JS
```js 
const sortArr =(a, b) =>   
    b.totWin  - a.totWin  || b.weiWin - a.weiWin 
    || b.wei - a.wei || a.id - b.id

function solution(weights, head2head) {
  let arr = []; 
  for(let i = 0 ; i < weights.length ; i++){
    let obj = {
      wei : weights[i],
      totWin : 0,
      weiWin : 0, 
      id : i
    }
    let totWin = 0;
    let totN = 0 ; 
    for(let j = 0 ; j < head2head[i].length; j++){
      if(head2head[i][j] === 'W'){
        if(weights[i] < weights[j]) obj.weiWin ++;
        totWin ++; 
      }
      if(head2head[i][j] === 'N') totN ++; 
    }
    totN === weights.length ? totN = 0 : totN = totN 
    obj.totWin = (totWin)/(weights.length -totN);
    arr.push(obj)
  }
  return arr.sort(sortArr).map(ele => ele.id + 1)
}
```
### :love_you_gesture: Refactoring from the best one 
위 이중 for문 과정을 map reduce를 활용해서 구현     
reduce 의 첫번째 인자로 obj를 할당       
각각의 케이스에 맞게 속성값을 할당     
최종 return 된 obj가 map을 돌고있는 해당 index의 요소가 됨    

위 과정 완료 후 obj가 요소의 값으로 잡혀있는 배열을      
승률 계산을 위해 map으로 루프를 돌리고    
다시 생성된 배열을 sortArr 로직으로 sort!!       
마지막으로, index +1 을  요소로 가지는 배열을 return   
끝     

  
```js 
const sortArr =(a, b) =>   
    b.totWin  - a.totWin  || b.weiWin - a.weiWin 
    || b.wei - a.wei || a.id - b.id

function solution(weights, head2head) {
  return head2head.map( (ele,idx) => ele.split("").reduce((obj, winOrLose, idx2) => {
    obj.id = idx;
    obj.wei = weights[idx];
    obj.totWin += winOrLose === 'W' ? 1 : 0; 
    obj.totN += winOrLose === 'N' ? 1 : 0; 
    obj.weiWin += winOrLose === 'W' && obj.wei < weights[idx2] ? 1 : 0;  
    return obj;
    }, {
      totWin : 0, totN : 0, weiWin : 0, wei : 0, id : 0
    })
  )
  .map( obj => {
    obj.totN === weights.length ? obj.totN = 0 : obj.totN = obj.totN; 
    obj.totWin = obj.totWin/(weights.length - obj.totN)
    return obj
  }).sort(sortArr)
  .map( ele => ele.id + 1)
}
```