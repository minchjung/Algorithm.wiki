### :point_up: Quick Sort by Recursion 
1. Pick the pivot value (Here we set the first element in array)  
2. Compare all of the element with this pivot(key <- in Source code)    
3. The smaller one in another array(`left`), The bigger one in the other array (`right`)     
4. Recursively repeat whole of this process until it gets a single element  
5. Return Value is the sorted`left` and `right` array  
5. Eventually return all by sorting like [left array, pivot, right array]  

### ✌️ Example code 
```js
const quickSort =(arr) {
  if(arr.length <= 1) return arr; 

  const key = arr[0], left = [], right = [];
  for(let i =1 ; i < arr.length ; i++){
    if(arr[i] < key) left.push(arr[i]); 
    else right.push(arr[i]);
  }
  return [...quickSort(left, callback),key, ...quickSort(right, callback) ];
};

```