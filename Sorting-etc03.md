## Programmers 직업군 추천하기 
#### :point_up:  Solution 
문제의 sorting priority  
1. 점수가 가장 높은 직업군   
2. 점수가 같을때 직업군 알파벳 순서 

따라서, table.sort() 먼저!  
table.map loop 돌면서 language.reduce!    
map의 해당 index의 요소는 language의 모든 요소를 reduce로 탐색하면서     
point 와 preference로 계산해 누적으로 더해준 값이 된다!!    
위 계산된 배열 중 max값을 찾아서   
해당 값을 최초로 반환하는 index 가 답!!        
#### :crossed_fingers:  Source Code by JS
```js
function solution(table, languages, preference) {
  const score = 6;
  const arr = table.sort().map( (ele, idx) => 
    languages.reduce((tot,lang, idx2) => {
      let temIdx =ele.split(" ").indexOf(lang);
      return temIdx !== -1 ? tot + (score - temIdx)*preference[idx2] : tot     
    }, 0)
  )
  const maxVal = arr.reduce( (max, ele, idx) =>  max < ele ? ele : max ,0 )
  return table[arr.indexOf(maxVal)].split(" ")[0]
}

```