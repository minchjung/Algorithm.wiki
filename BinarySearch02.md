# 📁 820 Binary Search S3 1654-백준(BOJ) 랜선 자르기
## 🧾 문제  
[__전체링크__](https://www.acmicpc.net/problem/1654)  
[__Source Code__](https://github.com/minchjung/Algorithm/blob/main/DS3_820_BinarySearch02_cpp/main.cpp)   
## 🖖 풀이 로직 
    1. 시작=1, 끝 = 최대값 2^31 -1    
    2. 시작~ 끝의 mid값으로해 이진 트리로 탐색 (퀵sort) 
    3. 이진 트리 Convert 조건 
    4. N개 보다 클때는 길이가 남는 꼴이니 오른쪽(큰쪽) 
    5. N개 보다 작으면 길이를 줄여야 하니 왼쪽(작은쪽)
    6. 으로 트리를 분할 
    7. 끝. 
## 🖖 풀이 코드 C++
```cpp
#include <bits/stdc++.h>
using namespace std;

long long arrK[10001]; 
int main(){
    long long start = 1; 
    long long K, N, end; 
    cin >> K >> N ; 

    for(int i=0; i< K; i++) 
        cin >> arrK[i];
    sort(arrK,arrK + K);
    end = arrK[K-1];
    while (start <= end){ // 역전 되거나 [!!같을 때!! 중요!!]  
        long long cnt= 0 ; 
        long long mid = (start + end) / 2 ; // 중간 값 설정 

        for(int i=0; i<K; i++)
            cnt += (arrK[i]/mid);
        
        if(cnt >= N)  start = mid+1; //갯수가 목표개 N을 넘거나 [!!같을때!! 중요!!] 
        else  end = mid-1; 
    }
    cout << end; // 그 때 end값이 최대 길이 
}
```

## 🔒 Issue1  
* ans 변수를 따로 두고   
* max 없데이트를 생각했는데
* 마지막 Search 와 그 전의 해의 값에 따라 변동되게 된다.       
* 위에서 내려오는 형태로 마지막 Sorting을 하게되면 min 업데이트가 해가 된다.        
* 같다 조건을 어디에 두냐에 따라 또 답이 틀리다.     
* 조건을 계속 걸다가... 도움을 받았다 ㅠ  
* [참조](https://js1jj2sk3.tistory.com/65)  

```cpp
while (start <= end){
        long long cnt= 0 ; 
        long long mid = (start + end) / 2 ; // 중간 값 설정 

        for(int i=0; i<K; i++)
            cnt += (arrK[i]/mid);
        ans = min(ans,mid);
        if(cnt > N)  start = mid+1; // <-- 같다 조건이 없으면 떨어질때 값에서 오류가 남 
                                    
        else  end = mid-1; 
    }
    cout << end; 
```


## 🔑 Soln1
* Start 와 End 가 역전될때 Loop을 빠져 나오도록 했기에,  
* 따라서 마지막 해로 그 전 상태의 최대값을 가지는 End를 
* 답으로 설정하면 된다.
* 조건문으로 서치 조건을 바꿀때 ans라는 변수에 저장해도 되지만,  
* 위 로직을 알면 따로 변수둘 필요없이 End값을 return 해주면 됨.  
```cpp
while (start <= end){
        long long cnt= 0 ; 
        long long mid = (start + end) / 2 ; // 중간 값 설정 

        for(int i=0; i<K; i++)
            cnt += (arrK[i]/mid);
        
        if(cnt >= N)  start = mid+1; // <-- 같다 조건이 없으면 떨어질때 값에서 오류가 남 
                                    // <-- while 조건과 이 부분 조건의 일치성이 답을 고르는 핵심
        else  end = mid-1; 
    }
    cout << end; 
```
## 🖖 참고  
동일한 로직의 문제를 한번 더 풀어 봄.    
범위 와 등호에 대한 개념을 다시 살펴 볼 수 있었고,     
Quick Sort, Binary Search    
기본기를 다지기 좋은 예제로  좋은 것 같다.   
[__BOJ 나무 자르기__](https://github.com/minchjung/Algorithm/wiki/BinarySearch03)   