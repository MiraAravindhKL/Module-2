# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute and return the modulo using `a % b`.
3. Get two integer inputs from the user.
4. Call the `result` function with the user-provided values.
5. Print the returned result.

## 🧾 Program
```python
def result(a, b):
    return a % b

num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

if num2 != 0:
    print("Remainder:", result(num1, num2))
else:
    print("Modulo by zero is not allowed.")
```

## Output
```
Enter the first number: 17
Enter the second number: 5
Remainder: 2
```

## Result
Thus, the Python program to calculate the modulo of two numbers using a user-defined function was executed successfully.
