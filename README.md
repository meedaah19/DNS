# Data Structures and Algorithms (DSA)

This repository provides a simple explanation of common **data structures and algorithms**, along with practical **JavaScript examples** for each. Ideal for learning and reference purposes.

##  Data Structures

### 1. Arrays

    Arrays store items in a single variable, in an ordered list.

        const fruits = ['apple', 'banana', 'cherry'];
        console.log(fruits[0]); // Output: 'apple'

        Arrays are useful for storing multiple values and can be accessed by their index.

 ### 2. Stack (LIFO - Last In, First Out)
    
    Used for operations like undo, backtracking, and function calls.   

        const stack = [];
        stack.push(1); // Add to top
        stack.push(2);
        console.log(stack.pop()); // Output: 2 (removes the last added item)
        
        Last added item is the first to be removed.

### Queue (FIFO - First In, First Out)
    
    Used in scheduling, printers, and messaging systems.

        const queue = [];
        queue.push(1); // Add to end
        queue.push(2);
        console.log(queue.shift()); // Output: 1 (removes first added item)
        
        First added item is the first to be removed.

### 4. Hash Table (Object/Map)
    
    Stores key-value pairs for fast data retrieval.

        const user = {
        name: 'Alice',
        age: 25
        };
        console.log(user.name); // Output: 'Alice'
        
        Provides constant time complexity for lookups and inserts.

### 5. Linked List (Basic Structure)
    
    Each node points to the next, unlike arrays.

        class Node {
        constructor(value) {
        this.value = value;
        this.next = null;
        }
        }
    
        Useful when frequent insertions and deletions are required.

## Algorithms

### 1. Linear Search
       
    Searches one by one.

        function linearSearch(arr, target) {
        for (let i = 0; i < arr.length; i++) {
            if (arr[i] === target) return i;
        }
        return -1;
        }

        console.log(linearSearch([1, 2, 3], 2)); // Output: 1
        
        Simple, but slow for large data sets (O(n)).

### 2. Binary Search (Efficient for Sorted Arrays)
    
    Divide and conquer.

        function binarySearch(arr, target) {
        let left = 0, right = arr.length - 1;
        while (left <= right) {
            const mid = Math.floor((left + right) / 2);
            if (arr[mid] === target) return mid;
            if (arr[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
        }

        console.log(binarySearch([1, 3, 5, 7], 5)); // Output: 2
        
        Much faster than linear search for sorted data (O(log n)).

### 3. Bubble Sort
    
    Compare and swap adjacent elements until sorted.

        function bubbleSort(arr) {
        for (let i = 0; i < arr.length - 1; i++) {
            for (let j = 0; j < arr.length - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
            }
            }
        }
        return arr;
        }

        console.log(bubbleSort([5, 3, 8, 1])); // Output: [1, 3, 5, 8]
        
        Easy to understand but not efficient for large data (O(n²)).

### 4. Recursion (e.g., Factorial)

    A function that calls itself.

        function factorial(n) {
        if (n === 0) return 1;
        return n * factorial(n - 1);
        }

        console.log(factorial(5)); // Output: 120
        
        Helps break down complex problems into simpler ones.