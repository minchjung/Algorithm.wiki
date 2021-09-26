## Graph - Tree BOJ[G3] 2263 트리의 순회 
#### :point_up_2: Issue 
자바스크립트 Stack Size Exceed 
입출력 관련된 문제라 'fs' 모듈 보다 'readline'을 권장한다.    
라고 질문 공지에 올라와 있었다는..  
그것도 모르고 재귀를 수정하느라 삽질을 여간 한것이 아니다 ㅠㅠ   

문제는 그렇게 readline을 해도 같은 issue가 발생하는데  
역시 게시글 공지를 보니   
아직 개선 되지 않은 것 같다.     
덕분에 오답률.. ㅠㅠ  

혹여나 참고를 위해 두 가지 입출력 조건을 모두 올려둬야겠다 

#### :key: Solution  
자바스크립 Runtime Error    
but 같은 로직의 C++을 통과 된다.    

로직은 후위 순회 특성상 마지막이 root 이다  
그리고 중위 순회 특징은  
root를 기준으로 왼쪽, 오른쪽으로  
tree를 다시 나눌 수 있다.  

이 특징을 활용해서 트리를 리프까지 계속해서 쪼개어 나갈 수 있다.  
재귀로  트리가 분리 되지 않을때 까지 반복해주고  
트리가 분리될때마다,(재귀 호출마다), root(후위 순회 마지막 값)을  
저장 또는 출력하면 전위 순회가 된다.  

자바스크립트는 `indexOf`, `includes`로   
배열의 특정 요소의 위치를 찾아낼 수 있기 때문에  
중위 순회에서 root의 위치를 알아내기가 수월하다..    
(python도 동일하다)   

CPP는 vector로 find(시작, 끝, 찾을 요소) 형태로 찾을 수 있다.  
(배열은 불가능)    
그러나, 위치 값이 iterator이기 때문에,  
int 인덱스로 바로 사용할 수 없다  

int* 포인터 형태로 vector 길이를 계산해주고 사용할 수 있는데,  
왜 그런지 모르겠지만 잘못된 값을 가져올때가 많아서.. 배열을 하나더 두었다.      
(아직 포인터와 반복자 사용이 미숙해서 그럴테지만ㅠ)  
    
#### :+1:  Source Code Cpp 
```cpp
#include <bits/stdc++.h>
using namespace std; 

int N; 
int inOrder[100001]; 
int postOrder[100001]; 
int idx[100001];

void preOrder(int is, int ie, int ps, int pe){
	if (is > ie || ps > pe) return;
	int move = idx[postOrder[pe]]; 
	cout << postOrder[pe] << " ";

	preOrder(is, move -1, ps, ps + move -is -1);
	preOrder(move + 1, ie, ps + move -is, pe - 1);
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> N;

	for (int i = 0; i < N; i++)
		cin >> inOrder[i];

	for (int i = 0; i < N; i++){
		cin >> postOrder[i];
		idx[inOrder[i]] = i; 
	}
	preOrder(0, N, 0, N);
}

```
#### :record_button: JS -fs
```js
let fs = require("fs");
let input = fs.readFileSync("/dev/stdin").toString().trim().split("\n");

const N= Number(input[0]);
const inOrder = input[1].split(" ").map(ele => Number(ele))
const postOrder = input[2].split(" ").map(ele => Number(ele))
let root = [] // <-- 배열을 안두고 문자열로 저장해서 출력 or 바로 출력해도 동일한 Runtime Error 

const preOrder = (inO, postO) => {
  if(inO.length < 1 || postO.length < 1){
    return
  }
  root.push(postO[postO.length -1]);
  const slicIdx = inO.indexOf(postO[postO.length -1]);

  preOrder( inO.slice(0, slicIdx), postO.slice(0, slicIdx) ); // slicing으로 배열을 넘겨서 그런줄 알고
  preOrder( inO.slice(slicIdx+1), postO.slice(slicIdx, -1) ); // 인덱스로 바꿔서 재귀를 해준것이 아래 코드지만, 결론은 동일 
}
preOrder(inOrder, postOrder)
console.log(root.join(" "))
```
#### :record_button:  JS - readline
```js
let input = [];
const readline = require('readline');
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.on('line', function (line) {
  input.push(line)
})
  .on('close', function () {
  const N = Number(input[0]);
  const inOrder = input[1].split(" ").map(Number);
  const postOrder = input[2].split(" ").map(Number);
    ...
    ...
    ...
  process.exit();
});

```js

let input = [];
const readline = require('readline');
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.on('line', function (line) {
  input.push(line)
})
  .on('close', function () {
  const N = Number(input[0]);
  const inOrder = input[1].split(" ").map(Number);
  const postOrder = input[2].split(" ").map(Number);

  let root = ""
  const preOrder = (is, ie, ps, pe) => {

    if( is > ie || ps > pe ) return
    root += (postOrder[pe] + " ")
    const sliceIdx = inOrder.indexOf(postOrder[pe]);

    preOrder( is, sliceIdx-1, ps, ps + sliceIdx - is-1 );
    preOrder( sliceIdx+1, ie, ps + sliceIdx - is, pe -1);
    return
  }

  preOrder(0, inOrder.length -1 , 0, postOrder.length -1);
  console.log(root)
  console.log()
  
  process.exit();
});

```