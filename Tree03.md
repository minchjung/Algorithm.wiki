## Graph - Tree BOJ[G3] 2263 [트리의 순회](https://www.acmicpc.net/problem/2263)   
#### :point_up_2: 들어가기 앞서 ... 
자바스크립트 Stack Size Exceed 
입출력 관련된 문제라 'fs' 모듈 보다 'readline'을 권장한다.      
라고 질문 공지에 올라와 있다..   
~~그것도 모르고 재귀를 수정하느라 삽질을 여간 한것이 아니다 ㅠㅠ~~     
문제는 그렇게 readline을 해도 같은 issue가 발생..
같은 로직으로 cpp는 통과 된다.  
   
#### :key: Solution   
후위 순회의 마지막이 root    
그리고 중위 순회에서는 root를 기준으로  
이진트리 좌 우로 다시 나눌 수 있다.      

후위 순회 값에서 root를 얻어  
중위 순회 값에서 그 위치를 찾는다.  
root 위치를 기반으로 트리를 다시 나누고  

각각의 좌 우 트리를 독립된 트리로 다시 root를 찾고    
위 과정을 재귀적으로 다시 수행 할 수 있다.  

결국 트리를 분할 하면서 최종 리프까지 도달 가능하고      
그 리프의 부모 (root) 또한 추적 가능한 셈이다.       
(몇 개를 직접 써보면 쉽게 규칙을 찾을 수 있다!)  
  
즉, 트리가 분리될 때마다,(재귀 호출마다),  
root(후위 순회 마지막 값)을  
저장 또는 출력하면 전위 순회가 된다.  

이때, 당연히 왼쪽 재귀 탐색부터 해주면  
자연스럽게 전위 순회 과정 그 자체가 된다.        

재귀 탐색 과정이     
root -> leaf 이기 때문에 당연한 결과이다.   

#### :lock:  배열 에서 특정 요소 index 찾기 by CPP 

자바스크립트는 `indexOf`, `includes`로   
배열의 특정 요소의 위치를 찾아낼 수 있기 때문에  
중위 순회에서 root의 위치를 알아내기가 수월하다..    
(python indexOf 동일)   

CPP는 vector로 find(시작, 끝, 찾을 요소) 형태로 찾을 수 있는데...  
내가 잘 못하겠다 ㅠ    
반환 값이 iterator라,    
int 인덱스로 바로 사용할 수 없다  

int* 포인터 형태로 vector 길이를 계산해 사용 가능하다 하는데,      
포인터와 반복자 사용이 미숙해서 ㅠ    
잘못된 값을 가져 올때가 많아..    
그냥 배열을 하나 더 두었다.      
    
#### :love_you_gesture: 잠깐만!!  
~~나중에 이불킥 할 수 있겠지만 지금 떠오르는 추측성 생각들을 적어보고자 한다~~  
백준에서 js 문제풀이가 issue가 된다.  
최근 자바스크립트 연습을 위해 문제를 풀고 있는데,  
~~이놈의~~ Call stack size exceed 때문에..ㅠ ~~미취이ㅣㄹ 지경이다~~        

그래프, 트리, 정렬, 시뮬레이션을 중점적으로 연습해 보았는데   
테스트를 돌리면 call stack size exceed를 꼬오오옥 만나게 된다.  
결국 다른 언어로 최종 제출하게 된다.ㅠ      
~~(재귀가 거의 불가능하다)~~  
#### :love_you_gesture: Maximum stack size exceed  
nodeJS stack 과 heap 영역은 v8 엔진에서 담당한다고 한다.  
v8 stack-size는 확인해본 결과  
984kb default 인듯하다   
우분투20.04 v8 stack-size 984kb   
   
3개 int변수를 재귀적으로 호출해서 값을 바꾸면,    
10만번 호출시 가볍게 stack-size를 넘기게 된다.    
4byte *3 *1e5 = 약1.2MB    

재귀 호출시 각각의 변수들은 이름은 같지만  
다른 메모리에 자리 잡아   
그때 그 상황에 맞는 연산 값을 할당 하기 때문일 것   

하지만!! 여기서 문제는 call-stack-size 이다!             
~~정확히 stack 과 call stack이 구분되어 사용되는지는 모르겠지만~~  
동일하게 사용된다.  
그냥 stack이 하나다    
node runtime 환경에서는 함수가 호출될때        
호출 함수의 호출 log (주소값) call- stack 영역에 쌓이게 된다. (호출 스택)       
즉, 아무 연산 없이 함수를 재귀적으로 호출만 해도 stack overflow가 쉽게 날 수 있다.   

event-loop 와 callback 함수로 많은 내장 모듈이 구성되 있고     
심지어 if문 조차도 콜백 함수로 처리 된다고 ... 한다..   

#### :love_you_gesture: CS고찰 with NodeJS
아래 참조 글과 영상에서 많이 배우게 되었는데     
nodejs 는 비동기로 시작해서 비동기로 끝나며      
자바스크립트 single thread의 작업 처리 한계성을     
nodeJs에서 non-block 비동기 처리로 이를 구현한다고 한다.          
thread가 하나고 call stack도 하나인 거다  

다른 Runtime 환경에서도 호출스택이 쌓이겠지만  
멀티 스레드로 stack영역을 쪼개서 사용할 수 있기 때문에??      
(그럴거다 아마??;;)      
다른 함수가 처리되어 끝나기를 기다리는 blocking 상황에서  
상대적으로 더 자유롭다.~~(맞을거다??)~~     

단일 프로세스 내에서 이미 메모리 할당이 될 텐데(폰노이만)     
(동적 할당이 물론 가능 하지만)    
기본 적으로 할당된 메모리를 다중 스레드가     
나눠서 사용하는 구조가 일반적인 것이라 알고 있다.  

시분할 시스템에서 현재 프로세스가    
할당 되어야 할 메모리를   
앞으로 할당 되어야 할 프로세스들의 메모리,  
그리고 현재 가용 메모리를   
    
처리 시간과(CPU 작업 속도)       
함께 계산해서 적절히 할당하는 것이  
OS의 능력치 이다!!  
       
~~프로세스의 메모리 할당과 함께  
CPU 작업 할당 속도까지 총괄하는 것이  
OS의 작업 효율성을 따지는 지표가 된다.~~      

이는 현재 멀티 프로세스 와 프로세스 내에    
다중 쓰레드, cpu의 멀티 쓰레드의 작업 환경 속에서    
굉장히 흔하디 흔한 상황이라 생각 할 수 있지만,    

cpu 자체를 여러개 두는 쿼드코어 등의 현재 하드웨어 기술을 생각해보면   
~~개인적이지만 정말 틀림 없는 생각으로~~        

여러 중앙처리 결과를 다시 한 곳으로 return 하는 비용 계산과    
멀티 프로세스 -> 다중 스레드 -> 다중 Cpu -> CPU 멀티 스레드  
작업 환경은 작업을 시분할 하는 OS의 연산 가중을 가할것 이며  
반드시 다시 하나의 프로세스  
또는 스레드로 모여야 할 때 그만큼의 비용이 발생하기 때문에      
결코 결코 좋은 작업 환경이 아님을 알 수 있다  
(cost of context switching 은 멀티->멀티 구조에서   
지수승으로 복잡도 가 높아지는것 자명하다 )   
       
(CPU 멀티 스레드 환경과 별개로)      
결국, 다중 스레드 지원시 스택 영역을 각각의 스레드가     
따로 가지기 때문에    
하나의 과정이 사라질 때까지 blocking 되는    
상황이 적을 것이다.             
#### :love_you_gesture:  NodeJS running all with javascript
반면에 자바스크립트는 콜 스택이 하나로  
호출 스택이 비워지길 기다리는 blocking 상태가  
프로세스 자체에서 다른 과정 보다 더 자주 발생 할 수 있다.  

그나마 브라우저 환경이 아닌    
nodejs로 이 하나 뿐인 call stack 영역을  
효율적으로 관리하는 것으로 보인다.   

일단 지금 당장 처리 해야될 과정이 있는데  
스택영역이 비었는지..  
지금 이 함수를 호출해서 스택 영역에 올려도 되는지  
체크하고 관리하는 eventloop 가 존재하고  
(마치 CPU 스케쥴러)  

이 과정이 뒤에 중요한 과정을 blocking 할 수 있기 때문에    
필요마다 비동기화 처리하고   
또 다른 처리 과정을 다시 eventloop의 Que 에서     
선입 선출로 꺼내서(마치 준비 Que 와 dispatch )        

또 스택 영역에 호출 스택을 쌓아도 되는지    
체크하고 또 비동기 처리...하는     
~~무한?~~ loop 구조로 볼 수 있을 것 같다.    

그리고 각각의 비동기 과정 처리 결과를   
callback으로 부터 받아와   
최종적으로 호출 스택에서 회수하기 때문에!!  

비동기화 처리가 굉장히 많은 node runtime 환경은   
다른 곳보다 호출 스택 이라는 것 자체가  
작업 관리의 효율성에서 굉장히 중요한 측면인 것 만은 분명해 보인다!!   

#### :love_you_gesture: 백준 입력 사항 by fs and readline
어찌 되었든   
~~뭘 해도 호출 스택은 쌓이고 있다~~   
 그것도 다른 Runtime 환경 보다 더 많이!!많이!!    
~~비동기가 많이!! 많이!! callback이 난무!! 난무!!~~  

거기다..  
fs 모듈을 이용해 입력을 받으면        
입력 사항이 100만개가 넘을때  
그냥 입력만 받다가 stack size를 넘긴다.          
(100만이 넘는 입력 사항은 정말 많았던 것 같다!)  

그래서 fs로 입력 받지 않기를 권장 하나 싶지만.    
개인적인 생각으로 readline 또한 다르지 않다..     

node Runtime의 입출력(I/O) 지원은 libuv에서 이루어 진다 하는데       
둘 다 동작 방식이 (비동기= 이벤트루프-콜백함수 과정으로) 같기 때문이다.        

조금 모자란 생각인가?..   
stack size를 늘리면 안되나?  
싶은데.. 해결이 잘 되지 않는 모양이다.   
[:link: ](https://www.acmicpc.net/board/view/71516)    

local cpu만 탓하면 안된다  
내꺼 아무리 늘리면 뭐하나 ??  
채점 사이트를 조금만.. 생각해보자  
~~제발..~~  

내 컴퓨터에서도 코드 동작이 되겠지만  
채점 할려면 서버에서도 같은 상황이 동작 되는건  
매한 가지 아닌가?? 
~~야이 바보야;;~~     

우선은 조금 heavy한 문제를  
js로 다루지 않아야 할 것 같다.  
문제 티어가 올라갈 수록 자바스크립트 제출 상황은  
너무 횡..하다 ㅠ    
놀라울 정도로 zero에 가깝다    

#### :love_you_gesture:  백준 vs programmers
문제 수준은 감히 내가 어찌 평가할 수 있냐만은       
내 기준에 너무 명확한 차이는  
programmers 문제들 중 ~  
쉬운말 도 어렵게 해놓은 것 같은 문제가 많았던 것 같다 ㅠㅠ  
예제 설명은 너무 좋지만 ~~(그거라도 ..)~~  
왠지 ~~언어 장애자인~~ 나는 잘 찾아지지 않게 된다는 ㅠ  
~~그 대부분이 카카오 공채 문제인데 카카오 주식 정리 정말 잘한..~~  

둘째로, 입력 조건이 명확하지 않다!?    
지금은 정말 명확해 지고 있는 것 같다. (weekly 문제 기준)     
nodejs 는 call stack을 굉장히 민감하게 생각해야 될텐데   
입력의 범위나 타입이 생략되 불편한 경우가 꾀 있었던 것 같다.    
(이 부분은 많은 사람들이 공감하는 것 같았다)

cpp나 java로 짜면 무심코 정수형을  
int로 타입 설정하고      
runtime error 떠서 좌뇌가 허공을 가르고   
시간이 공중 분해 되는 경험을 누구나 한번은 경험하지 않았을까 싶다      
~~알고나면 정말 분하다.. exponential(시간 소비)*10 정도 됨= 욕나옴~~  
~~구글링 해서 찾아보지??~~     
~~알고리즘 자체를 학습하는 mode라 그런지?~~    
~~나는 내 코드 부터 고쳐 보려 한다~~      

type error 뭐 그런거 없다  
그냥 Runtime Error 끝이다.    
아니..   

테스트 케이스는 몰라도     
에러가 나면 에러 코드를 줘야지       
뭐가 잘 못됬는지 분석이라도 하지     
그릉거 없다.. ~~이것도 정말 싫다.~~  

~~계산 범위가 없는 정수 조건에서 타입을 어쩔려고?~~  
~~아 그런것도 다 대비하고 알고 있어라??~~  
~~한다면 타입 설정이 없는 언어 와~~ 
~~형평성이 어긋 나지 않나? JS나 py를 빼던가~~  
~~아 ? 다른 핸디캡이 있나?   
~~그러면 타입 조건에 대한 명시적인 해석이나 조건이 분명해야지~~    
그냥 조금 이해가 안안간다. 나만 이런가??  

다행히 절대로 아닌것 을 알니들 조아하는 구글링으로 알 수 있다.  
 
백준도 물론 유사 상황이 있지만,   
적어도 조건을 힌트로 뭔가 계산하고 예측해서 변수 타입을 설정할 수 있다.      

장단이 있겠지만  
나는 백준 문제 풀이를 조금 더 선호하는 것 같다.   


프로그래머스는 코딩 테스트 위주로    
문제가 다뤄지는 것 같다.    
나는 여태 코딩 테스트를 겨냥해 알고리즘 문제를 다뤄 보지는 않았다  
~~그냥 재밌어서~~  
 
JS로 문제를 알고리즘 문제를 다룰 때,  
백준은 재귀를 버린다 생각하면 될 것 같고  
프로그래머스는 ~~사실 잘 안해봐서 모른다는~~  
알고리즘 학습 목적 보다 코딩 테스트 목적이라면  
조금 더 적합하다 할 수 있을 것 같다.  

 


[백준 nodejs Runtime error 상황별 주의 사항 참고 글](https://hanch-dev.tistory.com/4)  
     
[EventLoop 설명](https://www.youtube.com/watch?time_continue=658&v=8aGhZQkoFbQ&feature=emb_logo)    
[Node Runtime Env 설명](https://www.youtube.com/watch?v=XUSHH0E-7zk&t=197s)  
[Node non-blocking 설명](https://www.youtube.com/watch?v=jOupHNvDIq8&t=69s)  
[Node 동작 원리](https://medium.com/@vdongbin/node-js-%EB%8F%99%EC%9E%91%EC%9B%90%EB%A6%AC-single-thread-event-driven-non-blocking-i-o-event-loop-ce97e58a8e21)    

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
let root = [] //

const preOrder = (inO, postO) => {
  if(inO.length < 1 || postO.length < 1){
    return
  }
  root.push(postO[postO.length -1]);
  const slicIdx = inO.indexOf(postO[postO.length -1]);

  preOrder( inO.slice(0, slicIdx), postO.slice(0, slicIdx) ); 
  preOrder( inO.slice(slicIdx+1), postO.slice(slicIdx, -1) ); 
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