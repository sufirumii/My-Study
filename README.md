# My Study

<p align="center">
  <img width="800" alt="My Study" src="https://github.com/user-attachments/assets/58fee2d8-ae0d-406c-9286-35fbb8fa3495" />
</p>

This repository contains my study materials covering AI, Data Structures and Algorithms (DSA), and System Design.

## DSA

<details>
<summary><b>Click to open the DSA code</b></summary>

### Basics

```python
# Data Structures and Algorithms

# Data Structures : It is about how Data can be stored in different structures

# Algorithms : Solving problems, often by searching through and manipulating data
# structures

# Primitive DS : These are just basic data structures to represent single values, such
# int, float, characters, and booleans.

# Abstract DS : This means to take the primitive data structures and use them
# for more complex and specialized operations. Examples include : Arrays,
# Linked Lists, Stacks, Queues, Trees, and Graphs,


# DSA is about finding efficient ways to store and retrieve data,
# to perform operations on data, and to solve specific problems.
```

### Arrays

<details>
<summary><b>DSA Arrays</b></summary>

```python
# DSA Arrays

# Data Structure to store multiple elements.
# Algorithm : Find the lowest value in an array.

array = [6,5,4,3,2,1]

LowestValue = array[0]

for x in array:
    if x < LowestValue:
        LowestValue = x
print('Lowest Value: ', LowestValue)
```

</details>

<details>
<summary><b>DSA Bubble Sort</b></summary>

```python
# DSA Bubble Sort

# Algorithm used to sort an array from the lowest value to the highest value.
# Time Complexity for Bubble Sort is O(n^2)

array =  [64,34,25,12,22,11,90,5]

n = len(array)

for x in range(n-1):
    for y in range (n-x-1):
        if array[y] > array[y+1]:
            array[y], array[y+1] = array[y+1], array[y]

print("Sorted Array: ", array)
```

</details>

<details>
<summary><b>DSA Selection Sort</b></summary>

```python
# DSA Selection Sort
# Finds the lowest value in an array and moves it to the front of array.
# Time Complexity of Selection Sort is O(n^2)

array = [64, 34, 25, 5, 22, 11, 90, 12]

n = len(array)

for x in range(n-1):
    min_index = x

    for y in range(x+1, n):
        if array[y] < array[min_index]:
            min_index = y
    min_value = array.pop(min_index)
    array.insert(x, min_value)
print("Sorted Array: ", array)
```

</details>

<details>
<summary><b>DSA Insertion Sort</b></summary>

```python
# DSA Insertion Sort
# This is a method where one part of the array holds the sorted values and the other
# part of the array holds unsorted values
# Time Complexity for DSA Insertion Sort is O(n^2)

array = [64, 34, 25, 12,22,11,90,5]

n = len(array)

for x in range(1,n):
    insert_index = x
    current_value = array.pop(x)

    for y in range(x-1, -1, -1):
        if array[y] > current_value:
            insert_index = y
    array.insert(insert_index, current_value)

print("Sorted Array: ", array)
```

</details>

<details>
<summary><b>DSA Quicksort</b></summary>

```python
# DSA Quicksort
# One of the fastest sorting algorithms.
# Chooses one of the values as the Pivot element and moves the other
# values so that lower values are on the left of the pivot element and the
# higher ones are on the right side of it.
# The time complexity involved here is O(nlogn)

def partition(array, low, high):
    pivot = array[high]
    x = low - 1

    for y in range(low, high):
        if array[y] <= pivot:
            x += 1
            array[x], array[y] = array[y], array[x]
    array[x + 1], array[high] = array[high], array[x + 1]
    return x + 1

def quicksort(array, low=0, high=None):
    if high is None:
        high = len(array) - 1

    if low < high:
        pivot_index = partition(array, low, high)
        quicksort(array, low, pivot_index-1)
        quicksort(array, pivot_index+1, high)


array = [64,34,25,12,22,11,90,5]
quicksort(array)
print("Sorted Array: ", array)
```

</details>

<details>
<summary><b>DSA Counting Sort</b></summary>

```python
# DSA Counting Sort
# The Counting Sort Algorithm sorts an array by counting the number of times
# each value occurs
# Time Complexity : O(n + k)


def countingSort(arr):
    if not arr:
        return arr

    max_val = max(arr)
    count = [0] * (max_val + 1)

    for num in arr:
        count[num] += 1

    arr[:] = []

    for num, freq in enumerate(count):
        arr.extend([num] * freq)
    return arr

unsortedArr = [4, 2, 2, 6, 3, 3, 1, 6, 5, 2, 3]
sortedArr = countingSort(unsortedArr)
print("Sorted array:", sortedArr)
```

</details>

<details>
<summary><b>DSA Radix Sort</b></summary>

```python
# DSA Radix Sort
# Sorts an array by individual digits, starting with the least significant
# digit (the rightmost one)
# The Time Complexity for Radix Sort is O(n.k)


Array = [170, 45, 75, 90, 802, 24, 2, 66]
print("Original Array:", Array)

radixArray = [[], [], [], [], [], [], [], [], [], []]

maxVal = max(Array)
exp = 1

while maxVal // exp > 0:

    while len(Array) > 0:
        val = Array.pop()
        radixIndex = (val // exp) % 10
        radixArray[radixIndex].append(val)

    for bucket in radixArray:
        while len(bucket) > 0:
            val = bucket.pop()
            Array.append(val)

    exp *= 10

print("Sorted Array:", Array)
```

</details>

<details>
<summary><b>DSA Merge Sort</b></summary>

```python
# DSA Merge Sort
# This is a divide and conquer algorithm that sorts an array by first breaking
# it down into smaller arrays, and then, building the array back together
# the correct way so that it is sorted
# Time Complexity : O(n.logn)


def mergeSort(arr):
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    leftHalf = arr[:mid]
    rightHalf = arr[mid:]

    sortedLeft = mergeSort(leftHalf)
    sortedRight = mergeSort(rightHalf)

    return merge(sortedLeft, sortedRight)


def merge( left, right):
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i])
            i += 1

        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result


unsortedArr = [64, 34, 25, 12, 22, 11, 90, 5]
sortedArr = mergeSort(unsortedArr)
print("Sorted array:", sortedArr)
```

</details>

<details>
<summary><b>DSA Linear Search</b></summary>

```python
# DSA Linear Search
# Searches through the array and returns the index of the value it searches for.
# Time Complexity for Linear Search is O(n)


def linearSearch(arr, targetVal):

    for i in range(len(arr)):
        if arr[i] == targetVal:
            return i
    return -1

arr = [3,7,2,9,5]
targetVal = 9

result  = linearSearch(arr, targetVal)

if result != -1:

    print("Value", targetVal, "found at  index", result)
else:
    print("Value", targetVal,"not found")
```

</details>

<details>
<summary><b>DSA Binary Search</b></summary>

```python
# DSA Binary Search
# Searches through an array and returns the index of the value it searches for
# Time Complexity here is O(log2n)


def binarySearch(arr, targetVal):
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == targetVal:
            return mid

        if arr[mid] < targetVal:
            left = mid + 1

        else:
            right = mid - 1

    return -1

Array = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
Target = 15

result = binarySearch(Array, Target)

if result != -1:
    print("Value", Target, "found at index", result)

else:
    print("Target not found in array!")
```

</details>

### Linked Lists

<details>
<summary><b>DSA Linked Lists in Memory</b></summary>

```python
# Topic : Linked Lists

# DSA Linked Lists in Memory
# A Linked List is, as the word implies, a list where the nodes
# are linked together. Each node contains data and a pointer.
# The way they are linked together is that each node points to
# where in the memory the next node is placed.


# Linked List Implementation in Python and Java
# Basic Linked List in Python

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

node1 = Node(3)
node2 = Node(5)
node3 = Node(13)
node4 = Node(2)


node1.next = node2
node2.next = node3
node3.next = node4

currentNode = node1
while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
print("null")
```

</details>

<details>
<summary><b>DSA Singly Linked List</b></summary>

```python
# DSA Linked Lists Types

# Singly , Doubly, and Circular

# Linked List Implementations

# 1 Singly Linked List Implementation


class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

node1 = Node(3)
node2 = Node(5)
node3 = Node(13)
node4 = Node(2)

node1.next = node2
node2.next = node3
node3.next = node4

currentNode = node1

while currentNode:
    print(currentNode.data, end=" ->")
    currentNode = currentNode.next
print("null")
```

</details>

<details>
<summary><b>DSA Doubly Linked List</b></summary>

```python
#2 Doubly Linked List Implementation

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None
        self.prev = None


node1 = Node(3)
node2 = Node(5)
node3 = Node(13)
node4 = Node(2)


node1.next = node2


node2.prev = node1
node2.next = node3

node3.prev = node2
node3.next = node4

node4.prev= node3


print("\n Traversing Forward:")
currentNode = node1
while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
print("null")

print("\nTraversing Backward:")
currentNode = node4
while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.prev
print("null")
```

</details>

<details>
<summary><b>DSA Circular Singly Linked List</b></summary>

```python
#3 Circular Singly Linked List Implementation

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

node1 = Node(3)
node2 = Node(5)
node3 = Node(13)
node4 = Node(2)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node1

currentNode = node1
startNode = node1
print(currentNode.data, end=" ->")
currentNode = currentNode.next

while currentNode != startNode:
    print(currentNode.data, end=" ->")
    currentNode = currentNode.next
print("...")
```

</details>

<details>
<summary><b>DSA Circular Doubly Linked List</b></summary>

```python
# Circular Doubly Linked List Implementation

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None
        self.prev = None

node1 = Node(3)
node2 = Node(5)
node3 = Node(13)
node4 = Node(2)

node1.next = node2
node1.prev = node4

node2.prev = node1
node2.next = node3

node3.prev = node2
node3.next = node4

node4.prev = node3
node4.next = node1

print("\nTraversing forward:")
currentNode = node1
startNode = node1
print(currentNode.data, end=" -> ")
currentNode = currentNode.next

while currentNode != startNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
print("...")

print("\nTraversing backward:")
currentNode = node4
startNode = node4
print(currentNode.data, end=" -> ")
currentNode = currentNode.prev

while currentNode != startNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.prev
print("...")
```

</details>

</details>
