Here are **50 essential JavaScript array interview questions**, covering fundamentals, tricky concepts, and real-world coding challenges — ideal for technical interviews 👇

---

### 🧩 **Basic Array Concepts**

1. What is an array in JavaScript?
2. How do you create an array in JavaScript?
3. What are the different ways to check if a value is an array?
4. What is the difference between `Array()` and `[]`?
5. How do you find the length of an array?
6. What happens when you set `array.length = 0`?
7. How do you access the first and last elements of an array?
8. What is the difference between `delete arr[index]` and `arr.splice(index, 1)`?
9. How do you check if an array includes a specific value?
10. How do you join all elements of an array into a single string?

---

### 🔁 **Array Iteration**

11. What is the difference between `for`, `for...of`, and `forEach()` loops for arrays?
12. How does `map()` differ from `forEach()`?
13. Explain how the `reduce()` method works.
14. How do you flatten a nested array (e.g., `[1, [2, [3]]]` → `[1, 2, 3]`)?
15. What is the difference between `map()` and `flatMap()`?
16. How can you filter out falsy values from an array?
17. How can you find the sum of all elements in an array?
18. How do you count the occurrences of each element in an array?
19. What is the difference between `find()` and `filter()`?
20. How do you find the index of the first element that meets a condition?

---

### 🧠 **Intermediate Level**

21. How do you remove duplicate values from an array?
22. How do you merge two arrays without duplicates?
23. What is the difference between `concat()` and the spread operator (`...`)?
24. How can you reverse an array without using `reverse()`?
25. How can you check if two arrays are equal?
26. How do you get the intersection of two arrays?
27. How do you get the difference between two arrays?
28. How do you sort numbers in ascending and descending order properly?
29. Why does `["10", "2"].sort()` return `["10", "2"]` instead of `["2", "10"]`?
30. How do you shuffle an array randomly?

---

### ⚙️ **Advanced Manipulations**

31. How can you convert an array-like object to a real array?
32. How can you remove all occurrences of a specific element from an array?
33. How do you split an array into chunks of specific size?
34. How do you find the maximum and minimum values in an array?
35. How can you check if all elements satisfy a condition?
36. How do you check if at least one element satisfies a condition?
37. What’s the difference between `slice()` and `splice()`?
38. What’s the output of `arr.slice(1, -1)`?
39. How can you clone an array without referencing the original?
40. How do you make an array immutable?

---

### 💻 **Practical Coding Questions**

41. Write a function to rotate an array by `k` positions.
42. Write a function to remove duplicate objects based on a key.
43. Write a function to flatten an array of arbitrary depth.
44. Write a function that finds the second largest number in an array.
45. Write a function that groups an array of objects by a property.
46. Write a function that finds all pairs of numbers that sum to a target.
47. Write a function that converts an array of key-value pairs into an object.
48. Write a function that returns the frequency count of array elements.
49. Write a function to find the most frequent element in an array.
50. Write a function to remove null, undefined, or empty strings from an array.

---

### **1. What is an array in JavaScript?**

An array is an ordered, zero-based collection of elements that can hold multiple values of any type (numbers, strings, objects, etc.).
Example:

```js
let arr = [1, "a", true];
```

---

### **2. How do you create an array in JavaScript?**

You can create arrays in two ways:

* **Array literal:** `const arr = [1, 2, 3];`
* **Array constructor:** `const arr = new Array(1, 2, 3);`

Access elements using index: `arr[0]` → `1`.

---

### **3. What are the different ways to check if a value is an array?**

* `Array.isArray(value)` → preferred
* `value instanceof Array`
* `Object.prototype.toString.call(value) === "[object Array]"`

---

### **4. What is the difference between `Array()` and `[]`?**

* `[]` is literal syntax; simple and recommended.
* `Array()` is a constructor; with a **single numeric argument**, it creates an empty array of that length.
  Example:

```js
Array(3); // [ , , ]  (length 3, empty slots)
[3];      // [3]      (array with one element)
```

---

### **5. How do you find the length of an array?**

Use the `length` property:

```js
let arr = [1, 2, 3];
arr.length; // 3
```

---

### **6. What happens when you set `array.length = 0`?**

It **empties the array**, removing all elements:

```js
let arr = [1, 2, 3];
arr.length = 0; 
console.log(arr); // []
```

---

### **7. How do you access the first and last elements of an array?**

```js
let arr = [10, 20, 30];
let first = arr[0]; // 10
let last = arr[arr.length - 1]; // 30
```

---

### **8. What is the difference between `delete arr[index]` and `arr.splice(index, 1)`?**

* `delete arr[index]` removes the value but leaves an **empty slot** (undefined), array length remains the same.
* `arr.splice(index, 1)` **removes the element completely** and reindexes the array.
  Example:

```js
let arr = [1,2,3];
delete arr[1]; // [1, <1 empty>, 3]
arr.splice(1,1); // [1,3]
```

---

### **9. How do you check if an array includes a specific value?**

Use `includes()` which returns a boolean:

```js
let arr = [1, 2, 3];
arr.includes(2); // true
arr.includes(4); // false
```

---

### **10. How do you join all elements of an array into a single string?**

Use `join(separator)` to concatenate elements into a string:

```js
let arr = [1, 2, 3];
arr.join("-"); // "1-2-3"
```

### **11. What is the difference between `for`, `for...of`, and `forEach()` loops for arrays?**

* **`for` loop:** Classic loop with index control; allows `break`/`continue`.

```js
for(let i=0; i<arr.length; i++){ console.log(arr[i]); }
```

* **`for...of` loop:** Iterates over array values directly; cleaner syntax; supports `break`/`continue`.

```js
for(let value of arr){ console.log(value); }
```

* **`forEach()` method:** Executes a callback for each element; cannot use `break`/`continue`.

```js
arr.forEach(value => console.log(value));
```

---

### **12. How does `map()` differ from `forEach()`?**

* `forEach()` **performs actions** on each element; does **not return** a new array.
* `map()` **creates a new array** containing the results of the callback.

```js
const arr = [1,2,3];
arr.map(x => x*2); // [2,4,6]
arr.forEach(x => x*2); // undefined
```

---

### **13. Explain how the `reduce()` method works.**

* `reduce()` executes a reducer function on each array element to **produce a single value**.

```js
const arr = [1,2,3];
const sum = arr.reduce((acc, curr) => acc + curr, 0); // 6
```

* `acc` = accumulator, `curr` = current element, `0` = initial value.

---

### **14. How do you flatten a nested array (e.g., `[1, [2, [3]]]` → `[1, 2, 3]`)?**

* Use `flat()` with `Infinity` depth:

```js
const arr = [1, [2, [3]]];
arr.flat(Infinity); // [1,2,3]
```

* Or use recursion.

---

### **15. What is the difference between `map()` and `flatMap()`?**

* `map()` transforms each element and keeps the resulting array structure.
* `flatMap()` **maps and flattens one level automatically**.

```js
[1,2].map(x => [x*2]);     // [[2],[4]]
[1,2].flatMap(x => [x*2]); // [2,4]
```

---

### **16. How can you filter out falsy values from an array?**

* Falsy values: `false`, `0`, `""`, `null`, `undefined`, `NaN`.

```js
const arr = [0,1,false,2,"",3,null];
arr.filter(Boolean); // [1,2,3]
```

---

### **17. How can you find the sum of all elements in an array?**

* Use `reduce()`:

```js
const arr = [1,2,3,4];
const sum = arr.reduce((acc, curr) => acc + curr, 0); // 10
```

---

### **18. How do you count the occurrences of each element in an array?**

* Use `reduce()` or an object/map:

```js
const arr = ["a","b","a"];
const count = arr.reduce((acc, curr) => {
  acc[curr] = (acc[curr] || 0) + 1;
  return acc;
}, {});
// {a:2, b:1}
```

---

### **19. What is the difference between `find()` and `filter()`?**

* `find()` returns the **first element** that matches a condition or `undefined`.
* `filter()` returns **all elements** that match the condition in a new array.

```js
arr.find(x => x>2);  // 3
arr.filter(x => x>2); // [3,4]
```

---

### **20. How do you find the index of the first element that meets a condition?**

* Use `findIndex()` method:

```js
const arr = [1,2,3,4];
arr.findIndex(x => x>2); // 2 (index of 3)
```

### **21. How do you remove duplicate values from an array?**

* Use `Set` to store unique values:

```js
const arr = [1,2,2,3];
const unique = [...new Set(arr)]; // [1,2,3]
```

---

### **22. How do you merge two arrays without duplicates?**

* Combine with `Set` or `filter`:

```js
const arr1 = [1,2,3];
const arr2 = [2,3,4];
const merged = [...new Set([...arr1, ...arr2])]; // [1,2,3,4]
```

---

### **23. What is the difference between `concat()` and the spread operator (`...`)?**

* **`concat()`** merges arrays into a new array.
* **Spread (`...`)** spreads elements, can be used inside arrays or function arguments.

```js
[1,2].concat([3,4]); // [1,2,3,4]
[... [1,2], ...[3,4]]; // [1,2,3,4]
```

---

### **24. How can you reverse an array without using `reverse()`?**

* Use a `for` loop or `reduce()`:

```js
const arr = [1,2,3];
const reversed = arr.reduce((acc, curr) => [curr, ...acc], []); // [3,2,1]
```

---

### **25. How can you check if two arrays are equal?**

* Compare length and elements:

```js
const arr1 = [1,2,3];
const arr2 = [1,2,3];
const isEqual = arr1.length === arr2.length && arr1.every((v,i)=>v===arr2[i]); // true
```

---

### **26. How do you get the intersection of two arrays?**

* Use `filter` and `includes`:

```js
const arr1 = [1,2,3];
const arr2 = [2,3,4];
const intersection = arr1.filter(x => arr2.includes(x)); // [2,3]
```

---

### **27. How do you get the difference between two arrays?**

* Use `filter` to exclude elements in the second array:

```js
const difference = arr1.filter(x => !arr2.includes(x)); // [1]
```

---

### **28. How do you sort numbers in ascending and descending order properly?**

* Pass a compare function to `sort()`; default sorts as strings.

```js
const arr = [10,2,5];
arr.sort((a,b) => a-b); // ascending [2,5,10]
arr.sort((a,b) => b-a); // descending [10,5,2]
```

---

### **29. Why does `["10", "2"].sort()` return `["10", "2"]` instead of `["2", "10"]`?**

* Because `sort()` **converts elements to strings** and sorts **lexicographically**.
* `"10"` comes before `"2"` in string order.
* Use a numeric compare function: `arr.sort((a,b)=>a-b)`.

---

### **30. How do you shuffle an array randomly?**

* Use Fisher-Yates algorithm:

```js
const arr = [1,2,3,4];
for(let i=arr.length-1;i>0;i--){
  const j = Math.floor(Math.random()*(i+1));
  [arr[i], arr[j]] = [arr[j], arr[i]];
}
```

### **31. How can you convert an array-like object to a real array?**

* Use `Array.from()` or spread operator (`...`)

```js
const nodeList = document.querySelectorAll('div'); // array-like
const arr = Array.from(nodeList); 
// or
const arr2 = [...nodeList];
```

---

### **32. How can you remove all occurrences of a specific element from an array?**

* Use `filter()`

```js
const arr = [1,2,3,2];
const filtered = arr.filter(x => x !== 2); // [1,3]
```

---

### **33. How do you split an array into chunks of specific size?**

```js
function chunkArray(arr, size){
  const chunks = [];
  for(let i=0; i<arr.length; i+=size){
    chunks.push(arr.slice(i, i+size));
  }
  return chunks;
}
// Example: chunkArray([1,2,3,4,5],2) -> [[1,2],[3,4],[5]]
```

---

### **34. How do you find the maximum and minimum values in an array?**

* Use `Math.max` / `Math.min` with spread:

```js
const arr = [1,2,3,4];
Math.max(...arr); // 4
Math.min(...arr); // 1
```

---

### **35. How can you check if all elements satisfy a condition?**

* Use `every()` method:

```js
const arr = [2,4,6];
arr.every(x => x%2 === 0); // true
```

---

### **36. How do you check if at least one element satisfies a condition?**

* Use `some()` method:

```js
const arr = [1,2,3];
arr.some(x => x%2 === 0); // true
```

---

### **37. What’s the difference between `slice()` and `splice()`?**

| Method                                 | Modifies original array? | Returns          | Description                                         |
| -------------------------------------- | ------------------------ | ---------------- | --------------------------------------------------- |
| `slice(start, end)`                    | ❌ No                     | New array        | Extracts elements from start to end (non-inclusive) |
| `splice(start, deleteCount, items...)` | ✅ Yes                    | Removed elements | Deletes/inserts elements in place                   |

---

### **38. What’s the output of `arr.slice(1, -1)`?**

* Returns a **shallow copy** from index 1 up to **but not including** the last element.

```js
const arr = [1,2,3,4];
arr.slice(1,-1); // [2,3]
```

---

### **39. How can you clone an array without referencing the original?**

* Use spread operator or `slice()`:

```js
const arr = [1,2,3];
const clone = [...arr]; // or arr.slice()
```

---

### **40. How do you make an array immutable?**

* Use `Object.freeze()` to prevent modifications:

```js
const arr = [1,2,3];
Object.freeze(arr);
arr.push(4); // fails silently in non-strict mode
```

### **41. Rotate an array by `k` positions**

```js
function rotateArray(arr, k){
  k = k % arr.length; // handle k > length
  return arr.slice(-k).concat(arr.slice(0, arr.length - k));
}
// rotateArray([1,2,3,4,5],2) -> [4,5,1,2,3]
```

---

### **42. Remove duplicate objects based on a key**

```js
function removeDuplicates(arr, key){
  const seen = new Set();
  return arr.filter(obj => !seen.has(obj[key]) && seen.add(obj[key]));
}
// removeDuplicates([{id:1},{id:2},{id:1}],'id') -> [{id:1},{id:2}]
```

---

### **43. Flatten an array of arbitrary depth**

```js
function flatten(arr){
  return arr.reduce((acc, val) => 
    acc.concat(Array.isArray(val) ? flatten(val) : val), []);
}
// flatten([1,[2,[3]]]) -> [1,2,3]
```

---

### **44. Find the second largest number in an array**

```js
function secondLargest(arr){
  const unique = [...new Set(arr)];
  unique.sort((a,b) => b-a);
  return unique[1];
}
// secondLargest([1,3,2,3]) -> 2
```

---

### **45. Group an array of objects by a property**

```js
function groupBy(arr, prop){
  return arr.reduce((acc, obj) => {
    (acc[obj[prop]] = acc[obj[prop]] || []).push(obj);
    return acc;
  }, {});
}
// groupBy([{age:20},{age:30},{age:20}],'age') -> {20:[{age:20},{age:20}],30:[{age:30}]}
```

---

### **46. Find all pairs of numbers that sum to a target**

```js
function findPairs(arr, target){
  const pairs = [];
  const seen = new Set();
  arr.forEach(num => {
    const complement = target - num;
    if(seen.has(complement)) pairs.push([complement, num]);
    seen.add(num);
  });
  return pairs;
}
// findPairs([1,2,3,4],5) -> [[2,3],[1,4]]
```

---

### **47. Convert an array of key-value pairs into an object**

```js
function toObject(arr){
  return Object.fromEntries(arr);
}
// toObject([['a',1],['b',2]]) -> {a:1,b:2}
```

---

### **48. Return the frequency count of array elements**

```js
function frequencyCount(arr){
  return arr.reduce((acc, val) => {
    acc[val] = (acc[val] || 0) + 1;
    return acc;
  }, {});
}
// frequencyCount(['a','b','a']) -> {a:2,b:1}
```

---

### **49. Find the most frequent element in an array**

```js
function mostFrequent(arr){
  const freq = frequencyCount(arr);
  return Object.keys(freq).reduce((a,b) => freq[a] > freq[b] ? a : b);
}
// mostFrequent(['a','b','a','c','a','b']) -> 'a'
```

---

### **50. Remove null, undefined, or empty strings from an array**

```js
function cleanArray(arr){
  return arr.filter(x => x != null && x !== '');
}
// cleanArray([0,1,null,'',2,undefined]) -> [0,1,2]
```
