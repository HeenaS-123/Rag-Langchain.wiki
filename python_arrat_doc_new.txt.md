
Python Interview Coding Questions and Answers
1. Fibonacci Series

Print Fibonacci series up to N terms.

Code
n = int(input("Enter number of terms: "))

a, b = 0, 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b

Output
Enter number of terms: 7
0 1 1 2 3 5 8

Time Complexity
O(n)

++++++++++++++++++++++++++++++++++++++++++++++++++
2. Palindrome Number n reverse number
Question

Check whether a number is palindrome.

Code
num = int(input("Enter number: "))

original = num
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num //= 10

if original == reverse:
    print("Palindrome")
else:
    print("Not Palindrome")

Output
121
Palindrome

3. Palindrome String
Code
text = input("Enter string: ")

if text == text[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")

Output
madam
Palindrome
++++++++++++++++++++++++++++++++++++
4. Prime Number
Code
num = int(input("Enter number: "))

if num > 1:
    for i in range(2, num):
        if num % i == 0:
            print("Not Prime")
            break
    else:
        print("Prime")
else:
    print("Not Prime")

Output
7
Prime
+++++++++++++++++++++++++
5. Factorial
Code
num = int(input("Enter number: "))

fact = 1

for i in range(1, num + 1):
    fact *= i

print(fact)

Output
5
120
+++++++++++++++++++++++++++++++++++++
6. Armstrong Number
Code
num = int(input("Enter number: "))

original = num
power = len(str(num))
reverse = 0

while num > 0:
    digit = num % 10
    reverse += digit ** power
    num //= 10

if original == reverse:
    print("Armstrong")
else:
    print("Not Armstrong")

Output
153
Armstrong
+++++++++++++++++++++++++++++++++++++
7. Reverse String
Method 1
text = input("Enter string: ")
print(text[::-1])

Output
hello
olleh

Method 2
text = "hello"
reverse = ""

for char in text:
    reverse = char + reverse

print(reverse)


+++++++++++++++++++++++

11. Anagram Check
Code
str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

if sorted(str1) == sorted(str2):
    print("Anagram")
else:
    print("Not Anagram")


without inbulid
def is_anagram(s1, s2):
    if len(s1) != len(s2):
        return False

    freq = {}

    for ch in s1:
        if ch in freq:
            freq[ch] += 1
        else:
            freq[ch] = 1

    for ch in s2:
        if ch not in freq:
            return False

        freq[ch] -= 1

        if freq[ch] < 0:
            return False

    return True

Output
listen
silent

Anagram
++++++++++++++++++++++++++++++++++++++++++++
12. Count Character Frequency
Code
text = "programming"

freq = {}

for char in text:
    freq[char] = freq.get(char, 0) + 1

print(freq)

Output
{'p':1,'r':2,'o':1,'g':2,'a':1,'m':2,'i':1,'n':1}



Output
20 10
+++++++++++++++++++++++++++++++++++++++++++++++++++++
16. Check Leap Year
Code
year = int(input())

if (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0):
    print("Leap Year")
else:
    print("Not Leap Year")

Output
2024
Leap Year
++++++++++++++++++++++++
17. FizzBuzz
Code
class Solution:
    def fizzBuzz(self, n: int) -> list[str\]:
        result = []

        for i in range(1, n + 1):
            if i % 15 == 0:
                result.append("FizzBuzz")
            elif i % 3 == 0:
                result.append("Fizz")
            elif i % 5 == 0:
                result.append("Buzz")
            else:
                result.append(str(i))

        return result
+++++++++++++++++++++++++++
18. Find Even Numbers
Code
nums = [1,2,3,4,5,6,7,8]

even = [num for num in nums if num % 2 == 0]

print(even)

Output
[2,4,6,8]
++++++++++++++++++++++
19. Lambda Function
Code
square = lambda x: x * x

print(square(5))

Output
25
++++++++++++++++
20. Map Function
Code
nums = [1,2,3,4]

result = list(map(lambda x: x*x, nums))

print(result)

Output
[1,4,9,16]

21. Filter Function
Code
nums = [1,2,3,4,5,6]

result = list(filter(lambda x: x % 2 == 0, nums))

print(result)

Output
[2,4,6]

22. Generator Example
Code
def numbers():
    for i in range(5):
        yield i

for num in numbers():
    print(num)

Output
0
1
2
3
4

23. Iterator Example
Code
nums = [10,20,30]

it = iter(nums)

print(next(it))
print(next(it))
print(next(it))

Output
10
20
30
++++++++++++++++++++++++++++
24. String Compression
Input
aaabbccddd

Code
s = "aaabbccddd"

result = ""
count = 1

for i in range(len(s)-1):
    if s[i] == s[i+1]:
        count += 1
    else:
        result += s[i] + str(count)
        count = 1

result += s[-1] + str(count)

print(result)

Output
a3b2c2d3
++++++++++++++++++++++++++
25. Two Sum Problem
Code
nums = [2,7,11,15]
target = 9

d = {}

for i, num in enumerate(nums):
    diff = target - num

    if diff in d:
        print([d[diff], i])

    d[num] = i

Output
[0,1]
++++++++++++++++++++++++++
26. Check Vowel
Code
char = input().lower()

if char in "aeiou":
    print("Vowel")
else:
    print("Not Vowel")
++++++++++++++++++++
27. Count Words in String
Code
sentence = input()

words = len(sentence.split())

print(words)

Output
I love Python

3


4321

29. List Comprehension
Code
squares = [x*x for x in range(1,6)]

print(squares)

Output
[1,4,9,16,25]

30. Find Length Without len()
Code
text = "python"

count = 0

for _ in text:
    count += 1

print(count)

Output
6


Print Frequency One by One

sentence = "python is easy python is powerful"

freq = {}

for word in sentence.split():
    freq[word] = freq.get(word, 0) + 1

for word, count in freq.items():
    print(f"{word} -> {count}")
	
Output:
python -> 2
is -> 2
easy -> 1
powerful -> 1		

++++++++++++++++++++++++++++++
Sort a list without using sort()

def sort_list(arr):
    for i in range(len(arr)):
        for j in range(i + 1, len(arr)):
            if arr[i] > arr[j]:
                arr[i], arr[j] = arr[j], arr[i]

    return arr


numbers = [5, 2, 8, 1, 3]

print(sort_list(numbers))
Output: [1, 2, 3, 5, 8]

+++++++++++++++++++++++++++
25. Find GCD and LCM
GCD
a = 12
b = 18

while b:
    a, b = b, a % b

print(a)

Output:

6

LCM
a = 12
b = 18

x = a
y = b

while y:
    x, y = y, x % y

gcd = x
lcm = (a * b) // gcd

print(lcm)

Output:
36

++++++++++++++++++++++++++++++++++++
Best Time to Buy and Sell Stock
prices = [7, 1, 5, 3, 6, 4]

min_price = prices[0]
profit = 0

for price in prices:
    min_price = min(min_price, price)
    profit = max(profit, price - min_price)

print(profit)