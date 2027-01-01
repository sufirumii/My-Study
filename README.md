# My Study

<p align="center">
  <img width="800" alt="My Study" src="https://github.com/user-attachments/assets/58fee2d8-ae0d-406c-9286-35fbb8fa3495" />
</p>

This repository contains my study materials covering AI, Data Structures and Algorithms (DSA), and System Design.

## DSA

Click a topic to open it, then click a sub-topic to see the code.

<details>
<summary><b>Basics</b></summary>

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

</details>

<details>
<summary><b>Arrays</b></summary>

<blockquote>

<details>
<summary><b>Find the Lowest Value</b></summary>

```python
# Arrays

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

</blockquote>

</details>

<details>
<summary><b>Sorting</b></summary>

<blockquote>

<details>
<summary><b>Bubble Sort</b></summary>

```python
# Bubble Sort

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
<summary><b>Selection Sort</b></summary>

```python
# Selection Sort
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
<summary><b>Insertion Sort</b></summary>

```python
# Insertion Sort
# This is a method where one part of the array holds the sorted values and the other
# part of the array holds unsorted values
# Time Complexity for Insertion Sort is O(n^2)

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
<summary><b>Quicksort</b></summary>

```python
# Quicksort
# One of the fastest sorting algorithms.
# Chooses one of the values as the Pivot element and moves the other
# values so that lower values are on the left of the pivot element and the
# higher ones are on the right side of it.
# The average time complexity is O(nlogn), the worst case is O(n^2)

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
<summary><b>Counting Sort</b></summary>

```python
# Counting Sort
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
<summary><b>Radix Sort</b></summary>

```python
# Radix Sort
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
<summary><b>Merge Sort</b></summary>

```python
# Merge Sort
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

</blockquote>

</details>

<details>
<summary><b>Searching</b></summary>

<blockquote>

<details>
<summary><b>Linear Search</b></summary>

```python
# Linear Search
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
<summary><b>Binary Search</b></summary>

```python
# Binary Search
# Searches through a sorted array and returns the index of the value it searches for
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

</blockquote>

</details>

<details>
<summary><b>Linked Lists</b></summary>

<blockquote>

<details>
<summary><b>Linked Lists in Memory</b></summary>

```python
# Topic : Linked Lists

# Linked Lists in Memory
# A Linked List is, as the word implies, a list where the nodes
# are linked together. Each node contains data and a pointer.
# The way they are linked together is that each node points to
# where in the memory the next node is placed.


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
<summary><b>Singly Linked List</b></summary>

```python
# Linked Lists Types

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
<summary><b>Doubly Linked List</b></summary>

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
<summary><b>Circular Singly Linked List</b></summary>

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
<summary><b>Circular Doubly Linked List</b></summary>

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

<details>
<summary><b>Traversal</b></summary>

```python
# Linked List Operations

# Basic things we can do with a Linked List are :
# Traversal, Remove a node, Insert a node, Sort

# Traversal means going through the Linked List by following the links from
# one node to the next.

# It is usually done to search for a specific node, and read or modify the node's
# content, remove the node, or insert a node right after or before that node.

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

def traverseAndPrint(head):
    currentNode = head
    while currentNode:
        print(currentNode.data, end=" ->")
        currentNode = currentNode.next
    print("null")

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

traverseAndPrint(node1)
```

</details>

<details>
<summary><b>Find the Lowest Value</b></summary>

```python
# Finding the lowest value in a singly linked list

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

def findLowestValue(head):

    minValue = head.data
    currentNode = head.next

    while currentNode:
        if currentNode.data < minValue:
            minValue = currentNode.data
        currentNode = currentNode.next

    return minValue

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("The lowest value in the linked list is:", findLowestValue(node1))
```

</details>

<details>
<summary><b>Delete a Node</b></summary>

```python
# Deleting a specific node in a singly Linked List

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

def traverseAndPrint(head):
    currentNode = head
    while currentNode:
        print(currentNode.data, end=" ->")
        currentNode = currentNode.next

    print("null")

def deleteSpecificNode(head, nodeToDelete):

    if head == nodeToDelete:
        return head.next

    currentNode = head
    while currentNode.next and currentNode.next != nodeToDelete:
        currentNode = currentNode.next

    if currentNode.next is None:
        return head

    currentNode.next = currentNode.next.next

    return head

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)


node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("Before deletion:")
traverseAndPrint(node1)

# Delete node4
node1 = deleteSpecificNode(node1, node4)

print("\nAfter deletion:")
traverseAndPrint(node1)
```

</details>

<details>
<summary><b>Insert a Node</b></summary>

```python
# Inserting a node in a singly Linked List
# Most of the time, the time complexity of Linked List operations is O(n)

class Node:
    def __init__(self,data):
        self.data = data
        self.next = None

def traverseAndPrint(head):
    currentNode = head

    while currentNode:
        print(currentNode.data, end=" ->")
        currentNode = currentNode.next

    print("null")


def insertNodeAtPosition(head, newNode, position):
    if position == 1:
        newNode.next = head
        return newNode

    currentNode = head

    for _ in range(position - 2 ):
        if currentNode is None:
            break
        currentNode = currentNode.next

    # Position is beyond the end of the list
    if currentNode is None:
        return head

    newNode.next = currentNode.next
    currentNode.next = newNode
    return head

node1 = Node(7)
node2 = Node(3)
node3 = Node(2)
node4 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4

print("Original list:")
traverseAndPrint(node1)

# Insert a new node with value 97 at position 2
newNode = Node(97)
node1 = insertNodeAtPosition(node1, newNode, 2)

print("\nAfter insertion:")
traverseAndPrint(node1)
```

</details>

</blockquote>

</details>

<details>
<summary><b>Stacks and Queues</b></summary>

<blockquote>

<details>
<summary><b>Stacks</b></summary>

<blockquote>

<details>
<summary><b>Introduction</b></summary>

```python
# Stack : Data Structure that can hold many elements
# LIFO : Last - In - First - Out

# Basic operations we can do on a stack are :
# Push, Pop, Peek, isEmpty, Size

# Arrays and Linked Lists can both be used to implement stacks
```

</details>

<details>
<summary><b>Stack using Arrays</b></summary>

```python
# Reasons to implement stacks using arrays:

# Memory Efficient: Array elements do not hold the next
# element's address like linked list nodes do.

# Easier to implement and understand: Using arrays to implement
# stacks requires less code than using linked lists.

# A reason for not using arrays to implement stacks:

# Fixed size: An array occupies a fixed part of the memory. This
# means that it could take up more memory than needed, or if
# the array fills up, it cannot hold more elements.
# (Python lists grow on their own, so this does not apply to the code below.)

stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Pop
element = stack.pop()
print("Pop: ", element)

# Peek
topElement = stack[-1]
print("Peek: ", topElement)

# isEmpty
isEmpty = not bool(stack)
print("isEmpty: ", isEmpty)

# Size
print("Size: ", len(stack))
```

</details>

<details>
<summary><b>Stack Class</b></summary>

```python
# Creating a Data Structure for stacks

class Stack:
    def __init__(self):
        self.stack = []

    def push(self, element):
        self.stack.append(element)

    def pop(self):
        if self.isEmpty():
            return "Stack is empty"
        return self.stack.pop()

    def peek(self):
        if self.isEmpty():
            return "Stack is empty"
        return self.stack[-1]

    def isEmpty(self):
        return len(self.stack) == 0

    def size(self):
        return len(self.stack)


# Create a stack
myStack = Stack()

myStack.push('A')
myStack.push('B')
myStack.push('C')
print("Stack: ", myStack.stack)

print("Pop: ", myStack.pop())
print("Peek: ", myStack.peek())
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.size())
```

</details>

<details>
<summary><b>Stack using Linked Lists</b></summary>

```python
# A reason for using Linked Lists to implement stacks:

# Dynamic size: The stack can grow and shrink
# dynamically, unlike with fixed-size arrays.

# Reasons for not using Linked Lists to implement stacks:

# Extra memory: Each stack element must contain the address
# to the next element (the next linked list node).

# Readability: The code might be harder to read and write
# for some because it is longer and more complex.

class Node:
    def __init__(self, value):
        self.value = value
        self.next = None


class Stack:
    def __init__(self):
        self.head = None
        self.size = 0

    def push(self, value):
        new_node = Node(value)
        if self.head:
            new_node.next = self.head
        self.head = new_node
        self.size += 1

    def pop(self):
        if self.isEmpty():
            return "Stack is empty"
        popped_node = self.head
        self.head = self.head.next
        self.size -= 1
        return popped_node.value

    def peek(self):
        if self.isEmpty():
            return "Stack is empty"
        return self.head.value

    def isEmpty(self):
        return self.size == 0

    def stackSize(self):
        return self.size


myStack = Stack()
myStack.push('A')
myStack.push('B')
myStack.push('C')

print("Pop: ", myStack.pop())
print("Peek: ", myStack.peek())
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.stackSize())
```

</details>

</blockquote>

</details>

<details>
<summary><b>Queues</b></summary>

<blockquote>

<details>
<summary><b>Introduction</b></summary>

```python
# Queue

# Data Structure that can hold many elements

# First In First Out Structure
```

</details>

<details>
<summary><b>Queue using Lists</b></summary>

```python
# Queue Implementation from Lists

queue = []

# Enqueue

queue.append("A")
queue.append("B")
queue.append("C")

print("Queue: ", queue)

# Dequeue

element = queue.pop(0)
print("Dequeue:  ", element)

# Peek

frontElement = queue[0]
print("Peek: " , frontElement)


# isEmpty
isEmpty = not bool(queue)
print("isEmpty: ", isEmpty)

# Size
print("Size: ", len(queue))
```

</details>

<details>
<summary><b>Queue Class</b></summary>

```python
# Queue Implementation with Class using Lists

class Queue:
    def __init__(self):
        self.queue = []

    def enqueue(self, element):
        self.queue.append(element)

    def dequeue(self):
        if self.isEmpty():
            return "Queue is empty"
        return self.queue.pop(0)

    def peek(self):
        if self.isEmpty():
            return "Queue is empty"
        return self.queue[0]

    def isEmpty(self):
        return len(self.queue) == 0

    def size(self):
        return len(self.queue)

# Create a queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')
print("Queue: ", myQueue.queue)

print("Dequeue: ", myQueue.dequeue())

print("Peek: ", myQueue.peek())

print("isEmpty: ", myQueue.isEmpty())

print("Size: ", myQueue.size())
```

</details>

<details>
<summary><b>Queue using Linked Lists</b></summary>

```python
# Queue Implementation using Linked Lists

class Node:

    def __init__(self, data):
        self.data = data
        self.next = None

class Queue:
    def __init__(self):
        self.front = None
        self.rear = None
        self.length = 0

    def enqueue(self, element):
        new_node = Node(element)
        if self.rear is None:
            self.front = self.rear = new_node
            self.length += 1
            return

        self.rear.next = new_node
        self.rear = new_node
        self.length += 1

    def dequeue(self):
        if self.isEmpty():
            return "Queue is empty"
        temp = self.front
        self.front = temp.next
        self.length -= 1

        if self.front is None:
            self.rear = None
        return temp.data

    def peek(self):
        if self.isEmpty():
            return "Queue is empty"
        return self.front.data


    def isEmpty(self):
        return self.length == 0

    def size(self):
        return self.length

    def printQueue(self):
        temp = self.front
        while temp:
            print(temp.data, end=" ")
            temp = temp.next
        print()


# Create a Queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')
print("Queue: ", end='')
myQueue.printQueue()


print("Dequeue: ", myQueue.dequeue())

print("Peek: ", myQueue.peek())

print("isEmpty: ", myQueue.isEmpty())

print("Size: ", myQueue.size())
```

</details>

</blockquote>

</details>

</blockquote>

</details>

<details>
<summary><b>Hash Tables</b></summary>

<blockquote>

<details>
<summary><b>Hash Tables</b></summary>

```python
# Hash Table
# A data structure that uses a hash function to decide where each item is stored.
# The place an item goes into is called a bucket.
# When two items land in the same bucket, it is called a collision.
# Here each bucket is a list, so it can hold more than one item.
# Search, add and delete are O(1) on average and O(n) in the worst case.

my_list = [[] for _ in range(10)]


def hash_function(value):
    # Add up the character codes, then keep the result between 0 and 9
    return sum(ord(char) for char in value) % 10


def add(name):
    my_list[hash_function(name)].append(name)


def contains(name):
    return name in my_list[hash_function(name)]


add("Bob")
add("Pete")
add("Jones")
add("Lisa")
add("Siri")

print(my_list)
print("Contains Pete:", contains("Pete"))
print("Contains Adele:", contains("Adele"))
```

</details>

<details>
<summary><b>Hash Sets</b></summary>

```python
# Hash Set
# A Hash Table that stores only unique values (no duplicates).
# Used to quickly check whether something is present.

class SimpleHashSet:

    def __init__(self, size=10):
        self.size = size
        self.buckets = [[] for _ in range(size)]

    def hash_function(self, value):
        return sum(ord(char) for char in value) % self.size

    def add(self, value):
        bucket = self.buckets[self.hash_function(value)]
        if value not in bucket:
            bucket.append(value)

    def contains(self, value):
        return value in self.buckets[self.hash_function(value)]

    def remove(self, value):
        bucket = self.buckets[self.hash_function(value)]
        if value in bucket:
            bucket.remove(value)

    def print_set(self):
        print("Hash Set Contents:")
        for index, bucket in enumerate(self.buckets):
            print(f"Bucket {index}: {bucket}")


hash_set = SimpleHashSet(size=10)

hash_set.add("Charlotte")
hash_set.add("Thomas")
hash_set.add("Jens")
hash_set.add("Peter")
hash_set.add("Peter")  # Duplicate, will not be added again

hash_set.print_set()

print("\nContains 'Peter':", hash_set.contains("Peter"))
hash_set.remove("Peter")
print("Contains 'Peter':", hash_set.contains("Peter"))
```

</details>

<details>
<summary><b>Hash Maps</b></summary>

```python
# Hash Map
# A Hash Table that stores key-value pairs.
# The key decides the bucket, and the value is stored along with it.

class SimpleHashMap:

    def __init__(self, size=100):
        self.size = size
        self.buckets = [[] for _ in range(size)]  # A list of buckets, each is a list (to handle collisions)

    def hash_function(self, key):
        # Sum only the numerical values of the key, ignoring non-numeric characters
        numeric_sum = sum(int(char) for char in key if char.isdigit())
        return numeric_sum % 10  # Perform modulo 10 on the sum

    def put(self, key, value):
        # Add or update a key-value pair
        index = self.hash_function(key)
        bucket = self.buckets[index]
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)  # Update existing key
                return
        bucket.append((key, value))  # Add new key-value pair if not found

    def get(self, key):
        # Retrieve a value by key
        index = self.hash_function(key)
        bucket = self.buckets[index]
        for k, v in bucket:
            if k == key:
                return v
        return None  # Key not found

    def remove(self, key):
        # Remove a key-value pair
        index = self.hash_function(key)
        bucket = self.buckets[index]
        for i, (k, v) in enumerate(bucket):
            if k == key:
                del bucket[i]  # Remove the key-value pair
                return

    def print_map(self):
        # Print all key-value pairs in the hash map
        print("Hash Map Contents:")
        for index, bucket in enumerate(self.buckets):
            print(f"Bucket {index}: {bucket}")


# Creating the Hash Map from the simulation
hash_map = SimpleHashMap(size=10)

# Adding some entries
hash_map.put("123-4567", "Charlotte")
hash_map.put("123-4568", "Thomas")
hash_map.put("123-4569", "Jens")
hash_map.put("123-4570", "Peter")
hash_map.put("123-4571", "Lisa")
hash_map.put("123-4672", "Adele")
hash_map.put("123-4573", "Michaela")
hash_map.put("123-6574", "Bob")

hash_map.print_map()

# Demonstrating retrieval
print("\nName associated with '123-4570':", hash_map.get("123-4570"))

print("Updating the name for '123-4570' to 'James'")
hash_map.put("123-4570","James")

# Checking if Peter is still there
print("Name associated with '123-4570':", hash_map.get("123-4570"))
```

</details>

</blockquote>

</details>
