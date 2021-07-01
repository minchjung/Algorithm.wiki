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

## 🔒 Issue1  
* ans 변수를 따로 두고   
* max 없데이트를 생각했는데     
* 반대로 위에서 내려오는 형태로 마지막 Sorting을 하게되면 min 업데이트가 해가 된다.        
* 그리고, 결국 mid가 딱 떨어질때 해를 가지면 
* 같다 조건을어 디에 거냐 따라 또 답이 틀리다.     
* ans 자꾸 한끝차이로 답이 차이가 나기 때문에 계속 틀린답이 나오게 됨   

## 🔑 Soln1
* Start 와 End 가 역전될때 Loop을 빠져 나오에도록 했기에,   