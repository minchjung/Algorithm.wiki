# 📁 820 Binary Search S3 2805-백준(BOJ) 나무 자르기
## 🧾 문제  
[__전체링크__](https://www.acmicpc.net/problem/1654)  
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS3_820_BinarySearch03_cpp/main.cpp)   
[__BOJ 1654__, __BinarySearch02 와 동일__](https://github.com/minchjung/Algorithm/wiki/BinarySearch02)  

## ☝️ 풀이 로직 
    1. 시작=0, 끝 = input 최대값       
    2. 시작~ 끝의 mid값으로 이진 트리 탐색    
    3. target 보다 클때는 오른쪽(큰쪽) 탐색   
    4. target 보다 작을때 왼쪽(작은쪽) 탐색  
    5. Loop 나오는 start end 역전 point에서 end가 최대해가 됨    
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
        cin >> arrN[i];   // arrN 나무 키 (다음번 !! getline 활용 )
    end = *max_element(arrN, arrN + N); // (나무 중 가장 높은 키를 이진 트리 end값으로 설정)

    while(start <= end){
        long long cm = 0 ; // 현재 톱 높이=mid 에서 얻을 수 있는 나무cm를 Init 
        long long mid = (start + end)/2;  // 톱 높이 

        for(int i = 0 ; i < N; i++){
            if(arrN[i] - mid >=0 ) 
                cm += (arrN[i]- mid);  // 모든 나무를 순회해서 얻을 수 있는 나무 길이를 얻고 
        }
        if(cm >= M) start = mid + 1;  // 원하는 목표 나무 길이 보다 넘거나 같으면, 더 큰 쪽으로 트리를 바꾼다
        else end = mid - 1; // 목표 길이에 못 미치면, 더 작은 쪽으로 트리를 바꾼다. 
            //(해가 없는 경우가 없기 때문에 여기에 등호를 넣으면 안된다)
    }
    cout << end; 

}
```
## 🖖 참고  
* CPP 배열내 요소의 최대값 
`*max_element(배열, 배열 + N);`  
N =배열 size   