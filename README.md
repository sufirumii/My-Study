# My Study

<p align="center">
  <img width="800" alt="My Study" src="https://github.com/user-attachments/assets/58fee2d8-ae0d-406c-9286-35fbb8fa3495" />
</p>

This repository contains my study materials covering AI, Data Structures and Algorithms (DSA), and System Design.

## DSA

<details>
<summary><b>Click to open the DSA code</b></summary>

```python
# Data Structures and Algorithms

# Data Structures : It is about how Data cam be stored in different structures

# Algorithms : Solving problems, often by searching through and manipulating data
# structures

# Primitive DS : These are just basic data structures to represent single values, such
# int, float, characters, and booleans.

# Abstract DS : This means to take the primitive data structures and use them
# for more complex and specialized operations. Examples include : Arrays,
# Linked Lists, Stacks, Queues, Trees, and Graphs,


# DSA is about finding efficient ways to store and retrieve data,
# to perform operations on data, and to solve specific problems.

#--------------------------------------------------------------------------#

# Topic : Arrays :

# DSA Arrays

# Data Structure to store multiple elements.
# Algorithm : Find the lowest value in an array.

array = [6,5,4,3,2,1]

LowestValue = array[0]

for x in array:
    if x < LowestValue:
        LowestValue = x
print('Lowest Value: ', LowestValue)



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
