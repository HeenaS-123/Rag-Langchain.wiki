Here are some commonly asked Python Array/List interview questions with answers:

1. Reverse an Array/List
Question

Reverse a list without using reverse().

Answer
arr = [1, 2, 3, 4, 5]

1)
reversed_arr = arr[::-1]
print(reversed_arr)

2 solution 
def reverse(arr):
    left = 0
    right = len(arr) - 1

    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1

    return arr
--------------------------
for string:Convert string to list
arr = list(s)
	left = 0
	right = len(arr) - 1
	return ''.join(arr)

Output:

[5, 4, 3, 2, 1]
++++++++++++++++++++++++++
2. Find the Largest Element

Find the largest element in an array.

Answer
arr = [10, 25, 8, 40, 15]

largest = arr[0]

for num in arr:
    if num > largest:
        largest = num

print(largest)

Output:

40
+++++++++++++++++++++++++++++++++++++++++
3. Find the Second Largest Element
Answer
arr = [10, 25, 8, 40, 15]

first = second = float('-inf')

for num in arr:
    if num > first:
        second = first
        first = num
    elif num > second and num != first:
        second = num

print(second)


Output:

25
+++++++++++++++++++++++++++++++++++
4. Check if Array is Sorted
Answer
arr = [1, 2, 3, 4, 5]

is_sorted = True

for i in range(len(arr)-1):
    if arr[i] > arr[i+1]:
        is_sorted = False
        break

print(is_sorted)
Output:

True
+++++++++++++++++++++++++++++++++++++++++++++
5. Remove Duplicates from Array
Answer
arr = [1, 2, 2, 3, 4, 4, 5]

result = list(set(arr))

print(result)

2. without list

unique = []

for num in arr:
    if num not in unique:
        unique.append(num)

print(unique)
--------------------------
def removeDuplicates(arr):
    if not arr:
        return 0
    k = 1
    for i in range(1, len(arr)):
        if arr[i] != arr[i - 1]:
            arr[k] = arr[i]
            k += 1

    return k

Output:

[1, 2, 3, 4, 5]
++++++++++++++++++++++++++++++++++++
6. Find Missing Number
Question

Find the missing number from 1 to n.

Answer
arr = [1, 2, 3, 5]
n = len(arr)

expected = n * (n + 1) // 2
actual = sum(arr)

print(expected - actual)

Output:
4
+++++++++++++++++++++++++++++++++++
7. Find Duplicate Element
Answer
arr = [1, 3, 4, 2, 2]

seen = set()

for num in arr:
    if num in seen:
        print(num)
        break
    seen.add(num)

Output:
2
+++++++++++++++++++++++++++++++++++++++++++++++++
8. Find Pairs with Given Sum
Question

Find all pairs whose sum equals 10.

Answer
arr = [1, 9, 5, 5, 2, 8]
target = 10

seen = set()

for num in arr:
    if target - num in seen:
        print((num, target - num))
    seen.add(num)


Output:

(9, 1)
(5, 5)
(8, 2)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
9. Move All Zeros to End
Answer
numbers = [1,0,3,0,5,6,0]
result = []

for i in numbers:
    if i != 0:
        result.append(i)

while len(result) < len(numbers):
    result.append(0)

print(result)

Output

[1,3,5,6,0,0,0]
-----------------------------------------
2) solution
arr = [0, 1, 0, 3, 12]
def move_zeroes(arr):
    k = 0
    for i in range(len(arr)):
        if arr[i] != 0:
            arr[k], arr[i] = arr[i], arr[k]
            k += 1

    return arr

Output:

[1, 3, 12, 0, 0]
+++++++++++++++++++++++++++++++++++++++++++++++
10. Find Intersection of Two Arrays
Answer
arr1 = [1, 2, 3, 4]
arr2 = [3, 4, 5, 6]

intersection = list(set(arr1) & set(arr2))

print(intersection)


Output:

[3, 4]
+++++++++++++++++++++++++++++++++++++
11. Kadane's Algorithm (Maximum Subarray Sum)
Question

Find the maximum sum of a contiguous subarray.

Answer
arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

current = maximum = arr[0]
 
for i in range(1, len(arr)):
current = max(arr[i], current + arr[i])
maximum = max(maximum, current)

print(max_sum)

Output:
6
++++++++++++++++++++++++++++++++++++++++++++++++++
12. Rotate Array by K Positions
Answer
arr = [1, 2, 3, 4, 5]
k = 2

k = k % len(arr)

rotated = arr[-k:] + arr[:-k]

print(rotated)
Output:
[4, 5, 1, 2, 3]

+++++++++++++++++++++++++++++++++++++++
--Count Frequency

```python
def frequency(arr):
    freq = {}

    for num in arr:
        freq[num] = freq.get(num, 0) + 1

    return freq
+++++++++++++++++++++++++++++++++++++++++++++++++++++
Top Interview Theory Questions
Q1. Difference between List and Array in Python?
Answer:

List is built-in and can store mixed data types.
Array (array module or NumPy array) generally stores same data type.
+++++++++++++++++++++++++++++++++++++
Arrays are more memory efficient.
Q2. What is Time Complexity of Accessing an Element in a List?

Answer:
O(1)
++++++++++++++++++++++++++++++++++++++++++++

Q3. What is the Time Complexity of Searching in an Unsorted Array?

Answer:

O(n)
+++++++++++++++++++++++++++++++++++++++
Q4. What is Two Pointer Technique?

Answer: A technique using two indices to solve problems efficiently in sorted arrays, such as pair sum, duplicate removal, and palindrome checking.

Q5. What is Sliding Window Technique?

Answer: A technique that maintains a window over part of the array to reduce nested loops and improve performance from O(n²) to O(n).

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Rotate List Left by One

numbers = [1,2,3,4,5]

numbers = numbers[1:] + numbers[:1]

print(numbers)
Output

[2,3,4,5,1]

Right by One
numbers = numbers[-1:] + numbers[:-1]

++++++++++++++++++++++
Bubble sorted

numbers = [5,2,8,1,9]

for i in range(len(numbers)):
    for j in range(len(numbers)-i-1):
        if numbers[j] > numbers[j+1]:
            numbers[j],numbers[j+1]=numbers[j+1],numbers[j]

print(numbers)

Output:
[1,2,5,8,9]

++++++++++++++++++++++++++++++++++++++++++++++++++
Linear Search
numbers = [10,20,30,40,50]

key = 30

for i in range(len(numbers)):
    if numbers[i]==key:
        print("Found at",i)
        break
		
Output:
Found at 2


# Must-Memorize Patterns

| Pattern             | Questions                         |
| ------------------- | --------------------------------- |
| Linear Traversal    | Largest, Smallest, Second Largest |
| Two Pointers        | Reverse, Move Zeros, Merge Arrays |
| Hash Map            | Two Sum, Frequency, Duplicate     |
| Prefix/Suffix       | Product Except Self               |
| Greedy              | Stock Buy & Sell                  |
| Dynamic Programming | Kadane's Algorithm                |
| Binary Search       | Binary Search, Rotated Array      |
