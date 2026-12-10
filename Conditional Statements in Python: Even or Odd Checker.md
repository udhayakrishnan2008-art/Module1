# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
# Program to check whether a number is even or odd
~~~
num = int(input("Enter a number: "))

if num % 2 == 0:
    print(num, "is an Even number")
else:
    print(num, "is an Odd number")
~~~
## Output.
~~~
Enter a number: 7
7 is an Odd number

Enter a number: 8
8 is an Even number
~~~

## Result
Thus, the Python program to check whether the given number is **even** or **odd** using `if...else` statements is executed successfully.
