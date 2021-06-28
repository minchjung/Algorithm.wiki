```py
import sys 

N, K = map(int, sys.stdin.readline().split())

diaStack = []
bagStack = [] 
for _ in range(N):
    a, b = map(int, sys.stdin.readline().split())
    diaStack.append([b,a])
for _ in range(K): 
    bagStack.append(int(sys.stdin.readline().strip()))

diaStack.sort()
bagStack.sort(reverse=True)
price = 0 

while diaStack :
    diaPrice,diaWeigh = diaStack.pop() 
    if not bagStack : break 
    if diaWeigh <= bagStack[-1]: 
        bagStack.pop()
        price += diaPrice
print(price)

```