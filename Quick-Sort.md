### :point_up: Quick Sort by Recursion 
1. Pick the pivot value (Here we set the first element in array)  
2. Compare the all element with the pivot value    
3. The smaller one in another array(`left`), The bigger one in the other one (`right`)     
4. Recursively repeat whole process until it has a single element  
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
// That is !! very COOOOOOOOL !! 
// Has to remember the way of merging two arrays 
// after sorting array from left to right (comes back to from recursion)
```