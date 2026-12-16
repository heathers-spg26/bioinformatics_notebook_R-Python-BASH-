# Python Basics

## Introduction

Python is one of the many programming language commonly used in bioinformatics, data science, and machine learning. Its simple syntax and extensive library support make it one of the most popular programming languages in scientific research.

------------------------------------------------------------------------

## Variables and Data Types

Variable are used to store information that can be reference and manipulated throughout the program.

``` python
    x = 5
    name = "Student's Name"
    age = Student's Age
    height = Student's height
    student = True
```

Some common data types include:

| Data Types | Example     |
|------------|-------------|
| Integer    | "5"         |
| Float      | "3.14"      |
| String     | "'Hello'"   |
| Boolean    | "True"      |
| List       | "[1, 2, 3]" |

------------------------------------------------------------------------

## Print Statements

The "print()" function displays information to the screen.

``` python
    print("Hello World")
```

Output:

``` text
    Hello World
```

Variables can also be printed:

``` python
    name = "Student's name"
    print(name)
```

------------------------------------------------------------------------

## User Input

Programs such as Python can accept input from users.

``` python
  name = input("Enter your name:")
  print("Hello", name)
```

------------------------------------------------------------------------

## Lists

Lists store multiple values within a single variable.

``` python
  shopping_list = ["milk", "eggs", "cereal", "orange juice"]
```

Call on an element from this list:

``` python
    print(shopping_list[0])
```

Output:

``` text
  milk
```

We can also add items to the list:

``` python
    shopping_list.append("peanut butter")
```

------------------------------------------------------------------------

## Conditional Statements

Conditional statements allow Python to make decisions for us.

``` python
  temp = 80
  
  if temp > 75:
    print("Today's a warm day")
  else:
    print("Today's a cool day")
```

------------------------------------------------------------------------

## Loops

Loops repeat actions multiple times.

### For Loops

``` python
    for i in range(5):
      print(i)
```

Output:

``` text
  0
  1
  2
  3
  4
```

### While Loop

``` python
    count = 0
    
    while count < 3:
      print(count)
      count += 1
```

------------------------------------------------------------------------

## Functions

Functions help organize our reusable code.

``` python
    def greet():
      print("Hello")
```

Call the functions:

``` python
    greet()
```

Functions can also accept parameters:

``` python
    def greet(name):
      print("Hello", name)
      
    greet("Student's name")
```

------------------------------------------------------------------------
