
### **1. Find the subarray with the maximum sum (Kadane’s Algorithm)**

* Example: `[−2,1,−3,4,−1,2,1,−5,4]` → maximum sum subarray `[4,−1,2,1]` = 6

---

### **2. Merge K sorted arrays into one sorted array efficiently**

* Complexity: Optimal solution uses a **min-heap** (`O(n log k)`), not just `concat().sort()`.

---

### **3. Find the missing number(s) in an array of 1…n**

* Example: `[1,2,4,5]` → missing `3`
* Can be solved using **sum formula**, **XOR**, or **hashing**.

---

### **4. Find all unique triplets in an array that sum to zero (3Sum problem)**

* Example: `[-1,0,1,2,-1,-4]` → `[[-1,-1,2],[-1,0,1]]`
* Requires sorting + two-pointer technique.

---

### **5. Rotate an NxN matrix by 90 degrees in place**

* This is array-of-arrays manipulation. Must do **in-place without extra space**.

---

### **6. Find the longest consecutive sequence in an unsorted array**

* Example: `[100,4,200,1,3,2]` → sequence `[1,2,3,4]` length = 4
* Optimal solution: **O(n) using Set**

---

### **7. Implement a custom deep clone for nested arrays/objects**

* Should handle **nested arrays, objects, and edge cases** like circular references.

---

### **8. Find the maximum product subarray**

* Example: `[2,3,-2,4]` → `6`
* Requires handling positive/negative numbers carefully.

---

### **9. Count inversions in an array**

* Number of pairs `(i,j)` where `i < j` and `arr[i] > arr[j]`
* Can be done with **modified merge sort in O(n log n)**

---

### **10. Implement a sliding window maximum**

* Example: `[1,3,-1,-3,5,3,6,7]`, window size = 3 → `[3,3,5,5,6,7]`
* Efficient solution uses a **deque**.
