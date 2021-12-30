# 📁 Sorting-Binary Search S4 10816-백준(BOJ) 숫자 카드2 
### 🧾 문제    
>[__전체링크__](https://www.acmicpc.net/problem/10816)
### :point_up: Upper-bound and Lower- bound    
1. upper bound  
`arr[index] > target`  
 Find out the first index of where the element of array is just above the target   
2. lower bound   
`arr[index] == target`  
 Find out the first index of where the element of array is equal to the target   


### ✌️ Ans = Upper-bound - Lower-bound  
The difference between the index of upper and lower boundary is   
equal to the number of the target in array     

### 🤟 Binary Search 
Both upper and lower bound to be set by this Binary search     
`arr[half] > target` means that the target is on left   
thereby, the `end` should be lower down to the half    
CAUTION! as it to find the index of the bound,   
`end = half` NOT `end = half -1`   
BUT `start = half + 1`  

### 🔒 issue  
Lets say that we have this base array `arr= [-10,1,2,4,10,10,10]`    
In this case, we cant get the upper lower index  
since the last is the one we want  
we get `upper val =6`   
though we expect `upper val = 7` (out of array)    
You can see the code below to catch this case     

### Source Code
```js
var fs = require("fs");
var input = fs.readFileSync("dev/stdin").toString().trim().split("\n");

const N = Number(input[0]);
const M = Number(input[2]);

const base = input[1].split(" ").map(Number);
const search = input[3].split(" ").map(Number);
base.sort((a,b) => a - b);  // base !! needs sort !! 

const upper_binary =(arr, target, last) => {
  let start = 0 ; 
  let end = last -1; 

  while(end > start){
    const half = parseInt( (start + end)/2 )
    if(arr[half] > target) end = half; 
    else start = half + 1; 
  }
  return end; 
}

const lower_binary = (arr, target, last) => {
  let start = 0; 
  let end = last  -1;
  while(end > start){
    let half = parseInt( (start + end)/2 );
    if(arr[half] >= target) end = half; 
    else start = half + 1; 
  }
  return end;
}

let result = [] 
for(let i = 0 ; i < M ; i++){
  let upper = upper_binary(base, search[i], N);
  let lower = lower_binary(base, search[i], N);
  if(upper === N -1 && base[N -1] === search[i]) upper++; // Exception!!
  result.push(upper - lower);
}
console.log(result.join(' '))
```   
