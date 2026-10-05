Great interviewers frequently ask star pattern programs to check loops, nested loops, and logic building.

1. Simple Pyramid Star Pattern
n = 5

for i in range(1, n + 1):
    print("*" * i)

Output
*
**
***
****
*****

2. Inverted Pyramid
n = 5

for i in range(n, 0, -1):
    print("*" * i)

Output
*****
****
***
**
*

3. Right-Aligned Triangle
n = 5

for i in range(1, n + 1):
    print(" " * (n - i) + "*" * i)

Output
    *
   **
  ***
 ****
*****

4. Full Pyramid
n = 5

for i in range(1, n + 1):
print(" " * (n - i) + "*" * (2 * i - 1))
Output
    *
   * *
  * * *
 * * * *
* * * * *

5. Inverted Full Pyramid
n = 5

for i in range(n, 0, -1):
    print(" " * (n - i) + "* " * i)

Output
* * * * *
 * * * *
  * * *
   * *
    *

6. Diamond Pattern
n = 5

for i in range(1, n + 1):
    print(" " * (n - i) + "* " * i)

for i in range(n - 1, 0, -1):
    print(" " * (n - i) + "* " * i)

Output
    *
   * *
  * * *
 * * * *
* * * * *
 * * * *
  * * *
   * *
    *

7. Hollow Square
n = 5

for i in range(n):
    for j in range(n):
        if i == 0 or i == n - 1 or j == 0 or j == n - 1:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()

Output
* * * * *
*       *
*       *
*       *
* * * * *

8. Hollow Pyramid
n = 5

for i in range(n):
    for j in range(2 * n - 1):
        if j == n - i - 1 or j == n + i - 1 or i == n - 1:
            print("*", end="")
        else:
            print(" ", end="")
    print()

Output
    *
   * *
  *   *
 *     *
*********

9. Half Pyramid Using Numbers
n = 5

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()

Output
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5

10. Floyd's Triangle
n = 5
num = 1

for i in range(1, n + 1):
    for j in range(i):
        print(num, end=" ")
        num += 1
    print()

Output
1
2 3
4 5 6
7 8 9 10
11 12 13 14 15

11. Pascal Triangle
n = 5

for i in range(n):
    num = 1

    print(" " * (n - i), end="")

    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()

Output
     1
    1 1
   1 2 1
  1 3 3 1
 1 4 6 4 1

12. Butterfly Pattern
n = 5

for i in range(1, n + 1):
    print("*" * i + " " * (2 * (n - i)) + "*" * i)

for i in range(n, 0, -1):
    print("*" * i + " " * (2 * (n - i)) + "*" * i)

Output
*        *
**      **
***    ***
****  ****
**********
**********
****  ****
***    ***
**      **
*        *

