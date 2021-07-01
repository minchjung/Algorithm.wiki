# 📁 820 Binary Search S3 2805-백준(BOJ) 나무 자르기
## 🧾 문제  
[__전체링크__](https://www.acmicpc.net/problem/1654)  
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS3_820_BinarySearch03_cpp/main.cpp)   
[BOJ 1654, BinarySearch02 와 동일](https://github.com/minchjung/Algorithm/wiki/BinarySearch02)  

## ☝️ 풀이 로직 
    1. 시작=1, 끝 = input 최대값       
    2. 시작~ 끝의 mid값으로 이진 트리 탐색    
    3. target 보다 클때는 오른쪽(큰쪽) 탐색   
    4. target 보다 작을때 왼쪽(작은쪽) 탐색  
    5. Loop 나오는 start end 역전 point에서 최대값 end   
    (등호 관계 조심)     
## ✌️ 풀이 코드 C++
```cpp
#include <bits/stdc++.h>
using namespace std;

long long arrN[1000001];
int main(){
    ios::sync_with_stdio(0), cin.tie(0);
    long long N, M, end; 
    long long start = 0 ; 

    cin >> N >> M ;
    for (int i =0 ; i < N; i++)
        cin >> arrN[i];   
    end = *max_element(arrN, arrN + N);

    while(start <= end){
        long long cm = 0 ; 
        long long mid = (start + end)/2; 

        for(int i = 0 ; i < N; i++){
            if(arrN[i] - mid >=0 ) 
                cm += (arrN[i]- mid); 
        }
        if(cm >= M) start = mid + 1; 
        else end = mid - 1;
    }
    cout << end; 

}
```
## 🖖 참고  
* CPP 배열내 요소의 최대값 
`*max_element(arrN, arrN + N);`