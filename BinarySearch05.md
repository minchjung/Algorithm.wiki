# 📁 820 Binary Search S1 1790-백준(BOJ) 수 이어 쓰기2
## 🧾 문제  
[__전체링크__](https://www.acmicpc.net/problem/1790)  
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS3_820_BinarySearch01_cpp/main.cpp)   

## 🖖 풀이 로직  

    1. K번째 수가 1의 자리, 10의 자리, 100의 자리 ...  
    어느 자리에 있는지 먼저 찾는다.  
    2. 예를 들어 100의 자리 안에 K번째 수가 있다면,  
    3. 100의 자리에서 어느 숫자가 K번째 수 인지 계산
    4. 몫 과 나머지 연산으로 최종 해를 구한다.  
   
## 🖖 풀이 코드 C++
```cpp
#include <bits/stdc++.h>
using namespace std;
pair <long long, long long> pairNum;
// 몇 번째 자리수 있는지 탐색  
void task01(long long k ){
  long long digit = 1;
  long long leng = 9;
  long long tot = 0;
  while(true){
    tot += digit*leng;
    if(k <=tot){
      tot -= digit*leng;
      digit--;
      break;
      }
    digit ++; 
    leng *=10;
  }
  pairNum = make_pair(digit, tot);
}
```
```cpp 
int main() {
  long long N, K, digit, startN=1 ;
  cin >> N >> K; 
  task01(K);
  if(N==1 && K==1){ // <- 이 케이스 예외 처리 필요
      cout<< 1;
      return 0;
  }

  digit = pairNum.first;
  K -= pairNum.second;

// 시작하는 숫자 및 해당 숫자 탐색
  while(digit--) startN *=10; // 백의 자리수 라면 100부터 시작 
  // 해당 숫자 = 시작 숫자 + 자리수(ex,100자리=> 3)만큼 나눈 몫만큼 증가
  startN += K/(pairNum.first+1);

  if(startN > N){ // 이미 넘어서면 -1 
    cout << -1;
    return 0 ; 
  }  // 나눠 떨어진 경우 마지막 일의 자리가 답
  if(K%(pairNum.first+1)==0){  
    startN --;
    cout << to_string(startN)[pairNum.first];
  }
  else{  // 아니면 자리수-1만큼 인덱스 수가 답
    cout << to_string(startN)[K%(pairNum.first+1)-1];
  }
```
## 🔒 Issue1  
* Binary Search 카테고리인데    
  이분탐색 하지 않고  
  그냥 단순 계산인 몫, 나머지 값들로  구는데,
  조건이 난무 한다 ㅠ   
  다음 문제에서 이를 해결해 보자  
 👉 [🔗비트마스크 활용 이진트리 검색 ](https://github.com/minchjung/Algorithm/wiki/BinarySearch02)

  