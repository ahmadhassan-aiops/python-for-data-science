# Python Basics

This repository provides an introduction to Python programming, covering essential topics and concepts, from the basics to object-oriented programming.

| # | Notebook | Topics |
|---|---|---|
| 1 | [Python Basic Concepts](Python_Basic_Concepts.ipynb) | Sections 1 to 14 |
| 2 | [Strings and Container Data Types](Strings_and_Container_data_types.ipynb) | Section 15 |
| 3 | [Python Functions](Python_functions.ipynb) | Section 16 |
| 4 | [Error and Exception Handling](Error_and_exception_handling.ipynb) | Section 17 |
| 5 | [File Handling](File_handling.ipynb) | Section 18 |
| 6 | [OOP Part 1: Objects and Classes](Object-Oriented%20Programming/OOP_Part_1_Objects_and_Classes.ipynb) | Section 19 |
| 7 | [OOP Part 2: Inheritance, Polymorphism and Abstraction](Object-Oriented%20Programming/OOP_Part_2_Inheritance_Polymorphism_Abstraction.ipynb) | Section 20 |
| 8 | [OOP Part 3: Generics, Type Variance and the OOP Landscape](Object-Oriented%20Programming/OOP_Part_3_Generics_Variance_and_Landscape.ipynb) | Section 21 |

Each notebook ends with **Practice: Predict the Output** questions, with the answers hidden until you open them.

Below is an outline of the key topics covered:

## Introduction to Python
- What Python is, CPython, running scripts, `pip`, virtual environments, project structure, the Zen of Python.

## 1. Python Fundamentals concepts
- **Print Function**: How to display output in Python.

## 2. Data Types
- **Integers**
- **Floats**
- **Strings**
- **Booleans**
- **Lists**
- **Tuples**
- **Dictionaries**

## 3. Variables
- Understanding variables and how to assign values.
- Variables as labels, unpacking and swapping, everything is an object, type annotations.

## 4. Keywords
- Reserved words in Python that cannot be used as identifiers (e.g., `if`, `for`, `while`).

## 5. Identifiers
- Rules for naming variables, functions, and other entities in Python.

## 6. Taking User Input
- Using the `input()` function to get input from the user.

## 7. Type Conversion
- Converting between different data types using functions like `int()`, `float()`, `str()`, etc.

## 8. Literals
- **Numerical Literals**: Integer, float, and complex numbers.
- **String Literals**: Representing textual data.
- **Boolean Literals**: `True` and `False`.
- **Special Literals**: `None`.
- Unlimited integers, float precision, `bool` as `int`, truthy and falsy values, checking for `None`.

## 9. Operators
### Arithmetic Operators
- Addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), etc.

### Comparison Operators
- Equal to (`==`), not equal to (`!=`), greater than (`>`), less than (`<`), etc.

### Logical Operators
- AND (`and`), OR (`or`), NOT (`not`).

### Bitwise Operators
- AND (`&`), OR (`|`), XOR (`^`), shifts (`<<`, `>>`).

### Assignment Operators
- Equal to (`=`), add and assign (`+=`), subtract and assign (`-=`), etc.

### Identity Operators
- `is`, `is not`.

### Membership Operators
- `in`, `not in`.

### More on operators
- Floor division and modulo, chained comparisons, short-circuit logic, XOR and shifts, the walrus operator, `@`, precedence, equality vs identity and interning.

## 10. If-Else Statements & Indentation
- Basic conditional logic using `if`, `else`, and `elif`.
- Conditional expressions and `match` (structural pattern matching).

### Example: Build a Simple Login Portal
- Create a simple program to authenticate user credentials.

## 11. Loops
### While Loop & For Loop
- **While Loop**: Execute a block of code as long as a condition is true.
- **For Loop**: Iterate over a sequence (e.g., a list or range).

### Example Projects:
- **Table Counting Code**: Generate multiplication tables.
- **Guessing Game**: A number guessing game using loops.

## 12. Control Flow
- **Break**: Exit a loop.
- **Continue**: Skip to the next iteration of a loop.
- **Pass**: Do nothing.
- `range()`, `enumerate()`, `zip()`, loop `else` and leaving nested loops.

## 13. Built-in Functions
- **print()**: Display output.
- **input()**: Take user input.
- **type()**: Get the type of a variable.
- **type conversion**: Convert data types (`int()`, `str()`, `float()`, etc.).
- **abs()**: Get the absolute value.
- **pow()**: Calculate powers.
- **min() / max()**: Get minimum and maximum values.
- **round()**: Round off numbers.
- **divmod()**: Get quotient and remainder.
- **bin()/oct()/hex()**: Convert integers to binary, octal, and hexadecimal.
- **id()**: Get the identity of an object.
- **ord() / chr()**: Get ASCII value and character.
- **len()**: Get length of a container.
- **sum()**: Sum all elements in an iterable.
- **help()**: Get documentation.

## 14. Built-in Modules
- **Math**: Mathematical functions.
- **Random**: Functions for random number generation.
- **Os**: Operating system interfaces.
- **Time**: Time-related functions.
- **Your own modules**: ways to import, the main guard, packages, `sys.path`, and the `collections`, `datetime` and `json` modules.

## 15. Strings and Container Data Types
### Strings
- **Creation**: Define string literals.
- **Indexing and Slicing**: Access parts of a string.
- **Editing**: Modify string contents.
- **Addition**: Concatenate strings.
- **Deletion**: Remove characters from a string.
- **Operations**: Perform operations like string formatting.
- **Formatting**: raw and byte strings, f-strings, the format specification, the three formatting styles, text vs bytes.

### Lists, Tuples, Dictionaries, Sets
- **Creation**: Initialize lists, tuples, dictionaries, and sets.
- **Indexing and Slicing**: Access and modify elements.
- **Editing**: Update or delete elements.
- **Operations**: Perform list, tuple, or dictionary-specific operations.
- **Functions**: Explore built-in functions like `len()`, `append()`, `pop()`, `keys()`, and `values()`.
- Choosing a collection, aliasing and copying, tuple packing, tuples as keys, set operators, safe dictionary reading.

## 16. Functions
- **Definition and Calling**: Syntax, naming rules, built-in and user-defined functions.
- **Local and Global Variables**: Where a variable can be used, and the `global` keyword.
- **Return Statement**: Send a result back to the caller.
- **Parameters and Arguments**: Positional and default arguments.
- **Variable-Length Arguments**: `*args` and `**kwargs`.
- **Lambda Functions**: Small functions in one line.
- LEGB and closures, keyword arguments, the mutable default trap, `*` and `**` in calls, parameter order, functions as objects, type hints.

## 17. Error and Exception Handling
- **Types of Errors**: Syntax, logic and runtime errors.
- **Common Exceptions**: `NameError`, `IndexError`, `ModuleNotFoundError`, `ZeroDivisionError`, `ValueError`.
- **Handling**: `try`, multiple `except` blocks, `else` and `finally`.
- **Unit Test**: Catch a logic error with `unittest`.
- The exception hierarchy, `raise`, exception chaining, custom exceptions, EAFP vs LBYL, context managers.

## 18. File Handling
- **Modes**: Read, write, append, create, text and binary.
- **Reading**: `read()`, `readline()`, `readlines()` and looping over lines.
- **Writing**: `write()`, `writelines()` and append.
- **Managing Files**: The `with` statement, closing and deleting files.
- Encodings, file position, `print(file=...)`, `pathlib`, copying binary files in pieces.

## 19. OOP Part 1: Objects and Classes
- Classes, objects, methods and `self`, the constructor and `__new__`, docstrings and UML.
- Magic methods: `__repr__` vs `__str__`, `__eq__` and `__hash__`, ordering, the container protocol, `__call__`, `__bool__`.
- Instance and class attributes, `__dict__`, encapsulation, name mangling, getters and setters, `@property`.
- References, mutation, pass by assignment, shallow and deep copies, garbage collection.
- Class variables, static methods and class methods.

## 20. OOP Part 2: Inheritance, Polymorphism and Abstraction
- Aggregation and composition, inheritance, constructor chaining, `super()`, types of inheritance.
- Method resolution order (C3), mixins, overriding and overloading.
- Operator overloading in full (`NotImplemented`, reflected and in-place operators), duck typing, `Protocol`.
- Abstract base classes, abstract properties, `collections.abc`, `ABC` vs `Protocol`.

## 21. OOP Part 3: Generics, Type Variance and the OOP Landscape
- Generic classes and functions with `TypeVar`, `Generic` and the Python 3.12 syntax.
- Invariance, covariance, contravariance and the Liskov Substitution Principle.
- `@final`, data classes, sealed hierarchies with `assert_never`, multiple dispatch.
- Parts of the OOP notebooks use the **mypy** type checker; run `%pip install mypy` once if it is missing.

---

You can explore each section for a hands-on approach to learning Python basics!
