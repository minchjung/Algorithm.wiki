## Programmers 베스트 앨범 
#### :point_up_2: Solution 
Hash는 자바스크립트 good!!  
1). 장르 토탈을 먼저 구해서 객체로 저장!  
2). 장르, 재생횟수, 인덱스 정보를 담는 객체 따로 저장!  
~~`reduce``map``reduce`가 난발~~  
`forEach`로 객체 key 배열을 탐색하면서   
sort를  다음과 같이 해줬다.
해당 2)번 객체는 형태는 아래와 같다.     
`{ classic: [ 재생수 : 500, 인덱스 : 0}, {},{}, ... ],`     
`   pop : [{재생수 : 900, 인덱스 :2},{},...] }`            
3). 위 객체를 key 배열로 `forEach` 순회 하며 Sort후 배열로!!      
  1. 재생수 많은 순서  
  2. 인덱스 낮은 순서  
  3. slicing(0,2) 앞에서 2개만 뽑음  
  4. `{인덱스 : -1 , tot :장르 tot 재생수}` 삽입  
 
아래와 같이 변형되서 배열-> 배열-> 객체 형태로 조금 복잡하다 ㅠ  
`[
 [{재생수 : 500, 인덱스 : 0},{},...,{토탈 : 1450, 인덱스 : -1}],`  
 `[{재생수 : 900, 인덱스 : 2},{},...,{토탈 : 3100, 인덱스 : -1}],`  
 `.. ]`    

4). 여기서 `인덱스=-1`은 `filter`하고,  
`reduce`안에 `map`을 돌려 인덱스만 순서대로 뽑아 return!!  

#### :crossed_fingers: Source Code by JS
```js
function solution(genres,plays){
  const genTot = genres.reduce( (obj, ele, idx) => {
    obj[ele] = obj[ele] 
    ? obj[ele] + plays[idx] 
    : plays[idx]   
    return obj
  }, {})
  const obj = genres.reduce( (obj,ele,idx) => {
    obj[ele] =  obj[ele] 
    ? [...obj[ele], {idx : idx, plays : plays[idx]}] 
    : [{idx : idx, plays : plays[idx]}]
    return obj
  }, {})

  let arr2= []
  Object.keys(obj).forEach(key =>{
    obj[key].sort((a,b)=> b.plays - a.plays || a.idx - b.idx)
    obj[key] = obj[key].slice(0,2)
    obj[key].push({idx : -1, tot :genTot[key]})
    arr2.push(obj[key])
  })
  return arr2.sort((a,b)=>  b[b.length-1].tot - a[a.length-1].tot)
  .map(eleArr => eleArr.filter(ele=>ele.idx !== -1))
  .reduce( (tot, eleArr) => 
    tot = [...tot, ...eleArr.map( eleObj => eleObj.idx)]
  ,[])
}

```
#### :love_you_gesture: Refactoring from better code by JS
장르 토탈 재생횟수를 따로 객체로 저장하는 것은 동일하고,  
다른점은 각각의 음악 정보를 장르로 구별해서 두지 않고 합쳐서 하나의 객체를 두는 배열로 지정!!    
`[{장르:'classic', 재생횟수: 500, 인덱스 : 0}, {장르 :'pop', 재생횟수 : 950 , 인덱스 : 2},{...}, ...]`    
`sort`를 우선순위에 맞게 해주고  
`filter`를 하면서 각 장르마다 상위 2개만 해주는 logic을 구현해 주엇다  

Sorting 순서를 구분해주는 것에서 배열 객체 hashing 정보의 차이가 굉장히 난다!!      
그리고 filter에서 한번에 로직정리를 해주는것이 더 깔끔하고 적절해 보인다!!      
순서는 다를 수 있어도 sorting 할때   
 `filter`안 `true` `false`  반환 callback 함수를   
여러가지 로직과 함께 처리해 주는 고민을 반드시 해보아야 함!!   
```js
function solution(genres,plays){
  const genTot = genres.reduce( (obj, ele, idx) => {
    obj[ele] = obj[ele] 
    ? obj[ele] + plays[idx] 
    : plays[idx]   
    return obj
  }, {})
  let cnt = {} 
  return genres.map( (ele,idx) =>  {return {genre : ele, plays : plays[idx], idx : idx} })
              .sort((a,b)=> genTot[b.genre] - genTot[a.genre] || b.plays - a.plays || a.idx - b.idx)
              .filter( eleObj =>{
                if(cnt[eleObj.genre] >= 2) return false;
                cnt[eleObj.genre] = cnt[eleObj.genre] ? cnt[eleObj.genre] +1 : 1;
                return true
              }).map(eleObj => eleObj.idx)
}
```