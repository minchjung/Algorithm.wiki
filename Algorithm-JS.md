## [1. Matrix 90도 회전](https://github.com/minchjung/algorithm_js/blob/main/rotateMatrix.js)  

####  문제 [Toy22]
90도, 180도 270도 360도 회전을 n번 했을때  
회전된 행렬을 반환 
#### Soln1 90도 회전
규칙1 : 행-> 열, 열->행   
규칙2 : 행 처음 -> 열 끝   
규칙3 : 행 끝 -> 열 처음  
#### Soln2 n번 회전 
1번 회전 : soln1 1번 진행   
2번 회전 : soln1 2번 진행  
3번 회전 : soln1 3번 진행  
4번 회전 : 회전 필요x 그대로!  
=> 4의 나머지로 해결!  

## [2. Matrix 테두리 회전](https://github.com/minchjung/algorithm_js/blob/main/spiralTraversal.js)  
#### 문제[Toy23]
1. 바깥쪽 테두리를 순회하고   
2. 안쪽 테두리를 순회  
3. 모든 요소를 테두리 순회로 이어 붙여 return 

#### Soln1 
1. 테두리 순회    
2. 바깥 테두리 끝 => 안쪽 테두리로 변경   
3. 재귀로 진행   
#### Soln2  재귀 
1. 재귀 break : 이어 붙인 길이 == 행x열  
2. 테두리 변경 : 재귀 시작 지점으로 왔을때 변경 
3. 구현 
```js  
재귀함수(r, 시작r, 끝r, c, 시작c, 끝c){
  ans += board[r][c]
  if(이어 붙인 ans길이 === N*M) return 
  if(오른쪽 가야할때) c++;
  if(아래쪽 가야할때) r++;
  if(왼쪽 가야할때) c--;
  if(위쪽 가야할때) r--;
  if(시작지점 일때) return 재귀함수(r+1,시작r+1,끝c-1, c+1, 시작c+1, 끝c-1);
  재귀함수(r,c,시작r,끝r,c,시작c,끝c);
}
```
