
1. Print Next Character

Question:

s = "abc"


Output:

bcd

Answer
s = "abc"
result = ''.join(chr(ord(c) + 1) for c in s)
print(result)

2. Print Next 3 Characters

Question:

s = "abc"


Output:

def

Answer
s = "abc"
result = ''.join(chr(ord(c) + 3) for c in s)
print(result)

3. Wrap Around z → a

Question

s = "xyz"


Output

yza

Answer
s = "xyz"

result = ''.join(
    chr((ord(c) - ord('a') + 1) % 26 + ord('a'))
    for c in s
)

print(result)

4. Next Character of Each Word

Question

s = "hello world"


Output

ifmmp xpsme

Answer
s = "hello world"

result = ''.join(
    chr(ord(c)+1) if c != ' ' else ' '
    for c in s
)

print(result)

5. Count Consecutive Characters

Question

s = "aaabbcc"


Output

a3b2c2

Answer
s = "aaabbcc"

result = []
count = 1

for i in range(1, len(s)):
    if s[i] == s[i-1]:
        count += 1
    else:
        result.append(s[i-1] + str(count))
        count = 1

result.append(s[-1] + str(count))

print(''.join(result))

+++++++++++++++++++++++++++++++++++++++++++++++++++++

6. First Non-Repeating Character

Question

s = "swiss"


Output

w

Answer
from collections import Counter

s = "swiss"
freq = Counter(s)

for ch in s:
    if freq[ch] == 1:
        print(ch)
        break


s = "aabbcdde"

for ch in s:
    if s.count(ch) == 1:
        print(ch)
        break
		
+++++++++++++++++++++++++++++++++++++++++++++		

7. Most Frequent Character

s = "programming"

Answer
from collections import Counter

s = "programming"

print(Counter(s).most_common(1)[0])

s = "programming"

freq = {}

for ch in s:
    freq[ch] = freq.get(ch, 0) + 1

max_char = max(freq, key=freq.get)

print("Character:", max_char)
print("Frequency:", freq[max_char])

Character: g
Frequency: 2
Output

('g', 2)
+++++++++++++++++++++++++++++++++++++
8. Reverse Words Not String

Question

s = "I love Python"


Output

Python love I

Answer
s = "I love Python"

print(' '.join(s.split()[::-1]))
+++++++++++++++++++++++++++++++++++++
9. Check Anagram

Question

listen
silent

Answer
s1 = "listen"
s2 = "silent"

print(sorted(s1) == sorted(s2))
++++++++++++++++++++++++++++++++++
10. Longest Word

Question

s = "Python is very powerful language"


Output

powerful

Answer
s = "Python is very powerful language"

print(max(s.split(), key=len))
+++++++++++++++++++++++++++++
11. Remove Duplicate Characters Preserve Order

Question

s = "programming"


Output

progamin

Answer
s = "programming"

seen = set()
result = ''

for ch in s:
    if ch not in seen:
        seen.add(ch)
        result += ch

print(result)
+++++++++++++++++++++++++++++++++++++++
12. Find First Repeated Character

Question

s = "abcaef"


Output

a

Answer
seen = set()

for ch in s:
    if ch in seen:
        print(ch)
        break
    seen.add(ch)

13. Character Appearing Maximum Times Consecutively

Question

s = "aaabbbbbcddd"


Output

b 5

Answer
max_char = s[0]
max_count = 1

curr_char = s[0]
curr_count = 1

for i in range(1, len(s)):
    if s[i] == curr_char:
        curr_count += 1
    else:
        if curr_count > max_count:
            max_count = curr_count
            max_char = curr_char

        curr_char = s[i]
        curr_count = 1

if curr_count > max_count:
    max_count = curr_count
    max_char = curr_char

print(max_char, max_count)
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
14. Interviewer Favorite (Tricky)

Question

s = "afgerubnjiugg"


Print next 3 characters for each.

Answer
s = "afgerubnjiugg"

result = ''.join(chr(ord(c)+3) for c in s)

print(result)


Output

dijhuxeqmlxjj
+++++++++++++++++++++++++++++++++++++++++++
15. Senior-Level Follow-up

Without using:

ord()
chr()
libraries

Shift characters by 3.

Answer
import string

alphabets = string.ascii_lowercase

s = "abcxyz"

result = ''

for ch in s:
    idx = alphabets.index(ch)
    result += alphabets[(idx + 3) % 26]

print(result)

Senior Interview Twist

Question

s = "a2b3c1"


Output

aabbbc

Answer
s = "a2b3c1"

result = ''

for i in range(0, len(s), 2):
    result += s[i] * int(s[i+1])

print(result)

++++++++++++++++++++++++++++++++++++++

16. Find Duplicate Characters

Question

s = "programming"


Output

r
g
m

Answer
from collections import Counter

s = "programming"

for ch, count in Counter(s).items():
    if count > 1:
        print(ch)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
17. Find Common Characters Between Two Strings

Question

s1 = "python"
s2 = "typhoon"


Output

{'p', 't', 'h', 'o', 'n', 'y'}

Answer
s1 = "python"
s2 = "typhoon"

print(set(s1) & set(s2))

18. Check Rotation

Question

s1 = "abcd"
s2 = "cdab"


Output

True

Answer
s1 = "abcd"
s2 = "cdab"

print(len(s1) == len(s2) and s2 in (s1+s1))

19. Find Missing Character

Question

s = "abdef"


Output

c

Answer
import string

s = "abdef"

for ch in string.ascii_lowercase:
    if ch not in s:
        print(ch)
        break
++++++++++++++++++++++++++++++++++
20. Reverse Only Words

Question

s = "Python Java SQL"


Output

nohtyP avaJ LQS

Answer
s = "Python Java SQL"

print(' '.join(word[::-1] for word in s.split()))
++++++++++++++++++++++++++++++++++++++++
21. Reverse Only Vowels

Question

s = "hello"


Output

holle

Answer
s = "hello"

vowels = [c for c in s if c in "aeiou"]
result = ""

for ch in s:
    if ch in "aeiou":
        result += vowels.pop()
    else:
        result += ch

print(result)
+++++++++++++++++++++++++++++++++++++++++++++++
22. Maximum Occurring Word

Question

s = "python java python sql java python"


Output

python

Answer
from collections import Counter

s = "python java python sql java python"

c = Counter(s.split())

print(c.most_common(1)[0][0])
+++++++++++++++++++++++++++++++++++++++++++++++++++++
23. Character Frequency Without Counter

Question

s = "banana"


Output

b:1
a:3
n:2

Answer
s = "banana"

d = {}

for ch in s:
    d[ch] = d.get(ch, 0) + 1

print(d)
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
24. Longest Substring Without Repeating Characters

Frequently asked in Product Companies

s = "abcabcbb"

Output
3

("abc")

Answer
s = "abcabcbb"

seen = set()
left = 0
max_len = 0

for right in range(len(s)):
    while s[right] in seen:
        seen.remove(s[left])
        left += 1

    seen.add(s[right])
    max_len = max(max_len, right-left+1)

print(max_len)
++++++++++++++++++++++++++++++++++++++++++++++
25. Find All Palindromes
s = "madam"


Output

m
a
d
ada
madam

Answer
s = "madam"

for i in range(len(s)):
    for j in range(i+1, len(s)+1):
        sub = s[i:j]

        if sub == sub[::-1]:
            print(sub)

++++++++++++++++++++++++++++++++++++

27. Expand String

Question

A3B2C1


Output

AAABBC

Answer
s = "A3B2C1"

result = ""

for i in range(0, len(s), 2):
    result += s[i] * int(s[i+1])

print(result)
+++++++++++++++++++++++++++++++++++++
28. First Unique Word
s = "python java sql java python aws"


Output

sql

Answer
from collections import Counter

words = s.split()

freq = Counter(words)

for word in words:
    if freq[word] == 1:
        print(word)
        break

29. Sort String by Frequency
s = "tree"


Output

eetr

Answer
from collections import Counter

s = "tree"

freq = Counter(s)

result = ''.join(
    ch * count
    for ch, count in sorted(
        freq.items(),
        key=lambda x: x[1],
        reverse=True
    )
)

print(result)

30. Tricky Senior-Level Question

Question

s = "a1b2c3"


Output

abbccc

Answer
s = "a1b2c3"

result = ""

for i in range(0, len(s), 2):
    result += s[i] * int(s[i+1])

print(result)

31. Most Asked Follow-up

Question

s = "aaabbccccdde"


Output

c

++++++++++++++++++++++++++++++++++++

32. Interviewer Twist

Question

s = "abc123xyz"


Separate alphabets and digits.

Answer
s = "abc123xyz"

chars = ""
nums = ""

for ch in s:
    if ch.isalpha():
        chars += ch
    elif ch.isdigit():
        nums += ch

print(chars)
print(nums)


a = "gfegwxgbbvfphjnb"

ch = input("Enter character: ")

for i in range(len(a)):
    if a[i] == ch:
        print(a[i+1:i+4])
``

+++++++++++++++++++++++++

even or odd 
def reverse_alternate_rows(matrix, condition="even"):
    for i in range(len(matrix)):
        if (condition == "even" and i % 2 == 0) or \
           (condition == "odd" and i % 2 != 0):
            matrix[i].reverse()
    return matrix

matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
    [10, 11, 12]
]


Linklist code+++++++++++++++++++++++important

print(reverse_alternate_rows(matrix, "odd"))
Very Common Senior Follow-up Questions
Reverse string without slicing.
Check palindrome without [::-1].
Count characters without Counter.
Find first unique character in O(n).
Longest substring without repeating characters.
Group anagrams.
Implement atoi().
String compression.
Valid parentheses.
Generate all permutations of a string.
