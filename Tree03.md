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
`root - leaf` 이기 때문에    
전위 순회 과정의 기본과 일치 하며,     
왼쪽 leaf를 재귀(DFS)로 찾은 후,     
오른쪽 leaf를 탐색하면    
`root - left leaf - right leaf`    
완벽히 전위 순회 과정임을 알 수 있다.   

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
10만번 보다 몇배 더 작은 횟수로도 call stack size를 훌쩍 넘길 수 있을 듯 하다.    

#### :love_you_gesture: CS고찰 with NodeJS
아래 참조 글과 영상에서 많이 배우게 되었는데     
nodejs 는 비동기로 시작해서 비동기로 끝나며      
자바스크립트 single thread의 작업 처리 한계성을     
nodeJs에서 non-block 비동기 처리로 이를 구현한다고 한다.          
thread가 하나고 call stack도 하나인 거다  
추가!! 
nodejs는 싱글 스레드가 아니다 !!   

이거슨.. 그냥 컴퓨터 멀티 스레드 구축 환경과 유사하다고 할 수 있지 않을까 한다?     
메모리를 참조하고 연산함에 있어   
높은 확률로 중복 참조하는 메모리 주소 혹은 그 값은    
빠르게 참조 할 수 있게 보조 메모리 영역을 두는  
캐시와 연결해 볼 수 있을것같다.    

cpu registery 중에서 캐시에 메모리 영역의 값이 
일치하는지 확인하는 registery가 존재한다  
중앙처리장치가 시분할 처리환경에서 멀티 스레드를 구현 할 수 있는  
그런 시발점이라고 알고있다.  

즉, 내가 cpu면 지금 할일 너무 많고, 연산하기 바빠죽겠는데  
앞으로 할 연산이 얼마나 남았는지, 그걸 내가 메모리 어디주소값에서 다시 참조하고 가져와야하는지  
또 이미 계산했던 값인지 뭐 이런거를 모두 생각하면 너무 할일이 많다.    

누가 해주면 작업 효율이 올라 갈텐데..     
그런데 현재 그걸 누가 해주고있다.    
즉 연산장치가 집중해서 할당되는 테스크만 처리하게 도우는    
보조 장치가 늘어나고 또 이 녀석들 성능이 개선되면서   
작업 효율 자체가 올라갈 수 있게 되었다고 알고 있다.  
당연히 os가 할당하는 프로세스로 결정 될 수 있지만,   
Cpu내에서 작업 환경 효율성을 위해    
레지스터리와 캐시메모리를 두어 미리 앞선 작업과    
높은 확률로 다시 작업하게 될 테스크를 일시적으로 기억 하는 보조 장치를     
적절하게 두었다 (캐싱 히트가 이 적절함에 대한 답일듯)  
먼저 ! 멀티 스레드 환경을 구성하고 돌렸다   
빼박캔트요  

그리고,  
중앙 처리 장치는 여러 작업을 굳이 연결하고 동기화 시키는   
그런것들은 무시하고    
(앞에 놓인것만) 지 능력껏 처리하면 되는 상황    
이게 프로세스와 무관하게 cpu 자체내에서 
멀티 스레드를 구현하는 환경의 다이어그램이라고 이해하고있다.  

nodejs가 그 환경을 구축해주고 있기 때문에    
멀티 스레드 환경이라 볼 수 있다 한다.  
~~사실 해석의 차이에 따라 싱글 스레드라 볼수 있지도 않을까?ㅠ~~     
~~아직 납득 안됨 ㅠ~~    
~~싱글 코어는 단일 스레드만 가능하다는 명제가 참이라고 한다.       
그러면 멀티 스레드는 싱글 코어가 아니다 라는 대우 명제가 참이다.        
단일 스레드가 아닌것은 멀티 스레드니깐..~~   
~~정신이 나갔었나봐..~~   
싱글 코어가 단일 스레드일리가.. 위에 캐시두고 멀티 스레드 환경 구성한다고 했는데..    
~~몬개소리~~       
공룡책을 다시봐야겠따..  

v8엔진은 결국 싱글 코어에 귀결된다고 생각했는데.. 아닌가?;;      
그러면 대우 증명으로 node js는 싱글 스레드가 참인데..;;  
모르것다 ㅠ   

~~일단, 싱글 스레드라고 가정하고 생각해보장 ㅠ~~
가 아니라 멀티 스레드 이다.  

~~node js 는 envet queue와 task que를 따로 두어서  
마치 운영체제가 cpu 프로세스 테스크 할당시  
입출력 Queue 를 따로 두는것 과 같다고 볼 수 있을것 같다.  
그냥 동작 자체가 자바스크립트 언어가 node js가 운영체제인 느낌~~   
~~다시 정리한다 반드시!!~~ 
      
다른 Runtime 환경에서도 호출스택이 쌓이겠지만  
멀티 스레드로 stack영역을 쪼개서 사용할 수 있기 때문에??      
(그럴거다 아마??;;)      
다른 함수가 처리되어 끝나기를 기다리는 blocking 상황에서  
상대적으로 더 자유롭다.~~(맞을거다??)~~     

단일 프로세스 내에서 이미 메모리 할당이 될 텐데(폰노이만)     
(동적 할당이 물론 가능 하지만)    
기본 적으로 할당된 메모리를 다중 스레드가     
나눠서 사용하는 구조가 일반적인 것이라 알고 있다.  

시분할 시스템에서 현재 프로세스가 할당 되어야 할 메모리를     
앞으로 할당 되어야 할 프로세스들의 메모리,  
그리고 현재 가용 메모리를 계산해서 메모리에 올리게 된다.     
    
그리고 작업 처리 시간과(CPU 작업 속도)       
앞으로 할당될 프로세스 시간도 함께 계산해서 적절히 할당하는 것이    
OS의 능력치 이다!!  
  
~~예전에 프로세스 작업 종료창을 수시로 켜서 강제 종료 시켰는데~~    
~~지금 어떤 OS에서도 프로세스 강제 종료를 거의 하지 않았던 것 같다??~~  
     
~~프로세스의 메모리 할당과 함께  
CPU 작업 할당 속도까지 총괄하는 것이  
OS의 작업 효율성을 따지는 지표가 된다.~~      

이는 현재 멀티 프로세스 와 프로세스 내에    
다중 쓰레드, cpu의 멀티 쓰레드의 작업 환경 속에서    
굉장히 흔하디 흔한 상황이라 생각 할 수 있지만,    

cpu 자체를 여러개 두는 쿼드 코어 이상의 현재 하드웨어 기술을 생각해보면    
~~개인적이지만 정말 틀림 없는 생각으로~~        

여러 중앙처리 결과를 다시 한 곳으로 return 하는 비용 계산과    
멀티 프로세스 -> 멀티 스레드 -> 멀티Cpu -> CPU 내 멀티(다중) 스레드    

작업 환경은 작업을 시분할 하는 OS의 연산 가중을 가할 것 이며  
반드시 다시 하나의 프로세스로 귀결 될때,   
엄청 나게 쪼개지고 분산된 작업을 하나로 모아야 할텐데  
이 과정에서 또 다른 프로세스 알고리즘 과 연산이 필요 할 거다.  

멀티 멀티 다중 다중 환경이    
결코 좋은 작업 환경은 아닐거라 본다.    
(cost of context switching 은 멀티->멀티 구조에서     
지수승으로 복잡도가 높아지는것 자명하다 )    
       
(CPU 멀티 스레드 환경과 별개로)        
결국, 하나의 프로세스에서    
멀티 스레드로 작업을 분할 하게 되면       
스택 영역을 각각의 스레드가 독립적으로 가지기 때문에      

하나의 작업 또는 하나의 함수가 완료되기 전까지     
기다려야 하는 blocking 상황이 상대적으로 적다.     
             
#### :love_you_gesture:  NodeJS running all with javascript
반면에 자바스크립트는 콜 스택이 하나로  
호출 스택이 비워지길 기다리는 blocking 상태가  
프로세스 자체 내에서 다른 과정 보다 더 자주 발생 할 수 있다.  

그나마 브라우저 환경이 아닌    
nodejs로 이 하나 뿐인 call stack 영역을  
효율적으로 관리하는 것으로 보인다.   

일단 지금 당장 처리 해야될 과정이 있는데  
스택 영역이 비었는지..  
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
~~내거 말고 ㅠ 채점 사이트꺼를..좀 늘려주면 안되나?~~      
싶은데.. 해결이 잘 되지 않는 모양이다.   
[:link: ](https://www.acmicpc.net/board/view/71516)    

~~local cpu stack을 늘려 봤자    
채점 서버에서 stack size가 작으면 뭐...~~    

문제 티어가 올라갈 수록 자바스크립트 제출 상황은  
너무 횡..하다 ㅠ    
놀라울 정도로 zero에 가깝다   
일단은..  
조금 heavy한 문제를  
js로 다루지 않아야 할 것 같다.  
  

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