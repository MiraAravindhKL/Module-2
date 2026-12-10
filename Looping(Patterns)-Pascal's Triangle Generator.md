# 🔺 Looping (Patterns) - Pascal's Triangle Generator in Python

This program generates **Pascal's Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using loops. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Import the `comb()` function from the `math` module.
4. Use an outer loop to go through each row.
5. Use an inner loop to calculate and print each value using `comb(n, k)`.
6. Print the rows in a centered triangle pattern.
7. End the program.

---

## 🧪 Program
```python
from math import comb

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        print(comb(n, k), end=" ")
    print()
```

## Sample Output
```
Enter the number of rows: 5
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

## Result

Thus, the Python program to generate Pascal's Triangle for the given number of rows was executed successfully.
