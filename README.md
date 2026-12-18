# Jaxlyssagwen_project
Alyssa, Gwen, and Jackson's bioinformatics project for a handbook of the following: bash/linux, R/DGE, and Python. 
# Python Basics

This chapter covers basic Python concepts, common commands, and examples to help beginners understand how to write and run Python code 

# 1. Printing in Python

The 'print()' function displays information or statements in Python. You can print strings of (text), numbers, and variables.

``` 
print("Hello World!")
print(5)
print("Learning Python!")
```

# 2. Conditional Statements (If/Else)

Conditional statements allow Python to make decisions based on whether a condition is true or false.

**If statement:**

```python
x = 5

if x > 2:
    print("x is greater than 2")
```

Since the condition is true, Python executes the print statement.

**Else statement:**

An `else` statement provides another option if the original condition is false.

```python
x = 1

if x > 2:
    print("x is greater than 2")
else:
    print("x is not greater than 2")
```

# 3. Importing Modules

Modules allow you to use additional functions and tools in Python.

*Import an entire module:*

```python
import math
print(math.sqrt(25))
```

*Import a module using an alias:*

```python
import random as r
print(r.randint(1, 10))
```

*Import a specific function:*

```python
from math import sqrt
print(sqrt(25))
```

# 4. Lists

Lists allow you to store multiple values in one variable. Items are separated by commas and placed inside brackets.

```python
fruits = ["apple", "banana", "orange"]

print(fruits)
print(fruits[0])  # Prints apple
```

Python starts counting list positions at 0.

# 5. Loops

Loops allow you to repeat a section of code multiple times.

*For loop:*

```python
for i in range(5):
    print(i)
```

This prints numbers 0 through 4.

*While loop:*

```python
x = 0

while x < 3:
    print(x)
    x += 1
```

This repeats the code while the condition is true.

# 6. Functions

Functions are reusable blocks of code that perform a specific task. Use `def` to create a function.

```python
def greet():
    print("Hello!")

greet()
```

Functions can also use parameters:

```python
def greet(name):
    print("Hello", name)

greet("Alex")
```

# 7. Comments

Comments are notes written in your code that Python does not execute. They help explain what the code does.

```python
# This is a comment
print("Hello World!")
```

*Helpful reminders:*
- Python is case-sensitive.
- Indentation is important.
- Use quotation marks around strings.
- Use comments to make code easier to understand.
