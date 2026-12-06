## Python 101: Your Complete Beginner's Guide from Setup to Running Programs

**Python** is a popular programming language known for its readable syntax and wide range of uses. It powers websites, automates repetitive tasks, analyzes data, supports artificial intelligence projects, and much more. One reason beginners choose Python is that its code often looks close to ordinary English. In the data world, Python is the standard programming language used to _collect_, _clean_, _analyze_, _visualize_, and _model_ information.

In this guide, we will *install* Python, prepare a *code editor*, write a *first program*, and learn the *building blocks* used in simple Python applications.

Get the complete examples:[Python_101_Github_repository](https://github.com/Gi-thua/python-101-beginners-guide)

## 1. What is Python
**Python** is a free, general-purpose programming language known for its simple, readable syntax that closely resembles everyday English. Because it is easy to learn and flexible, developers use it across many fields, including web development, software engineering and artificial intelligence.

Python is also interpreted: a Python interpreter reads and executes your program.


Why Python Dominates Data Analysis

While tools like Excel work well for small spreadsheets, they struggle or hit hard row limits when handling massive datasets. Python bridges this gap by letting you process millions of rows of data, automate repetitive reporting, and run complex math with just a few lines of code.

A Python program is usually saved in a file ending in .py, such as hello.py.


## 2. Install Python
Start by downloading Python from the official website: [python.org/downloads](python.org/downloads). Choose the current stable release offered for your operating system and follow the installer.

On Windows: 
Open the downloaded installer. On the first installation screen, select Add Python to PATH if that option is shown, then choose Install Now. This makes it easier to run Python from the terminal.

After installation, open a terminal and check the version:

```shell
python --version
```

A version number should appear.

macOS:
Download the macOS installer (`.pkg`) from [python.org/downloads](python.org/downloads) and double-click to install.
2. When it finishes, open the Applications -> Python 3.x folder and double-click Install Certificates.command. This stops SSL errors when downloading data later.
3. Open Terminal (Cmd + Space, type Terminal). On a Mac, always type `python3` and `pip3`.

Linux: 
Python is often installed already. Check your distribution's package manager if it is missing. For example, on Ubuntu or Debian-based systems, you can use sudo apt install python3. Package commands differ across Linux distributions.


## 3. Choose a code editor
You can write Python in [Visual Studio Code](https://code.visualstudio.com), commonly called VS Code. 

On Windows: run the installer. On the "Select Additional Tasks" screen, keep Add to PATH ticked and also tick Add "Open with Code" action for files and folders. 

Open VS Code.

Add the Python extensions:
Click the Extensions icon on the left bar, Search Python and install the one published by Microsoft. Search Jupyter and install the one published by Microsoft.

Create a folder for your work, such as `python101`. In VS Code, choose File → Open Folder and open that folder. Keeping your examples together makes them easier to find and submit.


## 4. Write and run your first Python program
In VS Code, create a new file named `hello.py`. Enter the following code and save the file:

```python
print("Hello, Python!")
print("I am learning to write programs.")
```

The print() function displays information in the terminal. Text must be placed inside quotation marks. Parentheses tell Python what information should be passed to the function.

Open the integrated terminal using Terminal → New Terminal. Make sure the terminal is in your project folder, then run:

```shell
python hello.py
```


## 5. Variables, identifiers, and PEP 8 style rules
A **variable** is a named reference to a value stored by a program. Variables allow you to save information and use it later. In Python, create a variable by writing its name, an equals sign (=), and a value.


```python
student_name = "Amina"
student_age = 20
course = "Python"

print(student_name)
print(student_age)
print(course)
```

An **identifier** is the name given to a _variable_, _function_, _class_ or _module_. Identifiers can contain letters, numbers, and underscores, but they cannot begin with a number or contain spaces. They are case-sensitive: `student_name` and `Student_Name` are different identifiers. Python keywords such as if, for, and class cannot be used as ordinary variable names.

Good names explain what a value represents. For example, `student_age` is clearer than x. Python programmers commonly follow **PEP 8**, the official style guide for readable Python code. It recommends lowercase words separated by underscores for variable and function names, four spaces for each indentation level, and sensible spacing around operators. For example, write `total_price = 250` rather than `TotalPrice=250`. Style rules usually do not change what a program does, but they make code easier to read and maintain.


## 6. Data types
A **data type** describes the kind of value a variable holds. The most common beginner types are _strings_, _integers_, _floats_, and _Booleans_.


```python
student_name = "Amina"   # str: text
student_age = 20         # int: whole number
course_fee = 1500.50     # float: decimal number
is_registered = True    # bool: True or False

print(type(student_name))
print(type(student_age))
print(type(course_fee))
print(type(is_registered))
```

A string (str) stores text, an integer (int) stores whole numbers, a float (float) stores numbers with decimal points, and a Boolean (bool) stores one of two values: True or False.

Python identifies a value's type when you assign it. You can inspect the type with type().Understanding types matters because different operations work with different kinds of values.


## 7. Input and output
**Input** and **output** allow a program to communicate with the person using it. Output is information a program displays, often with print(). Input is information a program receives, often with input().


```python
name = input("Enter your name: ")
print("Welcome to Python,", name)
```

Python displays the prompt and waits for the user to type a response. The response is stored in name and then displayed.


## 8. Strings
A **string** is a sequence of characters used to represent text.


```python
first_name = "Amina"
greeting = "Hello"
message = f"{greeting}, {first_name}!"

print(message)
print(first_name.upper())
print(first_name.lower())
print(len(first_name))
```

Python provides useful string methods. `upper()` returns an uppercase version, `lower()` returns a lowercase version, and `len()` gives the number of characters. An f-string makes it easy to insert variable values into text. Put the letter `f` before the opening quote and place variable names inside curly braces.


## 9. Operators
**Operators** are symbols or keywords that perform actions on values. Python includes arithmetic, comparison, assignment, and logical operators.


```python
a = 10
b = 3

# Arithmetic operators
print(a + b)   # addition
print(a - b)   # subtraction
print(a * b)   # multiplication
print(a / b)   # division
print(a % b)   # remainder

# Comparison operators
print(a > b)
print(a == b)
print(a != b)

# Logical operators
print(a > 5 and b < 5)
print(a < 5 or b < 5)
print(not (a == b))
```

Arithmetic operators include `+`, `-`, `*`, `/`, `%` (remainder), and `**` (power). Comparison operators such as `>`, `<`, `==`, and `!=` compare values and return `True` or `False`. Logical operators combine or reverse conditions: `and` is true when both conditions are true, `or` is true when at least one is true, and `not` reverses a Boolean result.

Do not confuse assignment (`=`) with equality comparison (`==`). Assignment stores a value in a variable; comparison checks whether two values are equal.


## 10. Conditionals
**Conditionals** let a program make decisions. Python uses `if`, `elif`, and `else` to run different blocks of code depending on whether conditions are true or false.


```python
score = 72

if score >= 80:
    print("Grade: A")
elif score >= 60:
    print("Grade: B")
else:
    print("Keep practising.")
```

Python evaluates conditions from top to bottom. It runs the first block whose condition is true. If the `if` and all `elif` conditions are false, the `else` block runs. The `else` part is optional.

Indentation is essential. Statements belonging to a condition must be indented consistently, usually by four spaces. A colon (`:`) is required after each `if`, `elif`, and `else` line. You can combine conditions using `and`, `or`, and `not`.


## Conclusion
We have installed Python, prepared VS Code, and run our first script. We have also learned about variables and identifiers, PEP 8 naming and formatting conventions, data types, input and output, strings, operators, and conditionals. These are essential foundations for writing useful Python programs.
