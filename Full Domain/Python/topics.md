# Complete Python — Theory + Practical Roadmap

> A topic checklist covering Python from fundamentals to internals, concurrency and practical problem solving.
> Star ratings (⭐) show priority/depth: more stars = more important and more deeply tested.

---

## 1. Python Fundamentals

### Python Basics
- What is Python?
- Features and design philosophy of Python
- Advantages and disadvantages
- Real-world applications
- Python versions and release cycle
- Python syntax and indentation rules
- Comments (single-line and multi-line)
- Statements vs expressions
- Keywords
- Identifiers and naming rules
- Naming conventions (PEP 8 style)
- Variables and constants
- Literals
- Dynamic typing vs strong typing
- Type annotations and how to write them
- Type casting / type conversion
- `type()` and `isinstance()`

### Python Objects
- Everything in Python is an object
- Object identity, type and value
- `id()` and object identity
- References and variables as references
- `None`, `NoneType`
- `True`, `False`, `None` as objects
- Object mutability basics

---

## 2. Python Data Types ⭐⭐⭐

### Numeric Types
- `int`
- `float`
- `complex`
- `bool` (subclass of `int`)
- Numeric operations and conversions

### Sequence Types
- `str`, `list`, `tuple`, `range`

### Set Types
- `set`, `frozenset`

### Mapping Type
- `dict`

### Binary Types
- `bytes`, `bytearray`, `memoryview`

### Special Type
- `NoneType`

### Type Concepts
- Mutable vs immutable objects
- Immutability in practice
- Hashable vs unhashable
- Equality vs identity
- `==` vs `is`
- Truthy vs falsy values
- Falsy values list
- Empty objects and their truthiness
- `None` vs other falsy values

---

## 3. Operators

- Arithmetic operators
- Comparison operators
- Assignment operators (including `+=`, `*=`, etc.)
- Logical operators (`and`, `or`, `not`)
- Bitwise operators:
  - `&` (AND), `|` (OR), `^` (XOR), `~` (NOT)
  - Left shift `<<`, right shift `>>`
- Membership operators (`in`, `not in`)
- Identity operators (`is`, `is not`)
- Unary operators
- Ternary / conditional expression
- Operator precedence
- Operator associativity
- Short-circuit evaluation

### Important Comparisons
- Logical vs bitwise operators
- `==` vs `is`

---

## 4. Control Flow

- `if`, `elif`, `else`
- Nested conditions
- `for` loop
- `while` loop
- `break`, `continue`, `pass`
- Loop `else`
- `for-else`
- `while-else`
- Iterating over sequences, strings and ranges

---

## 5. Collections ⭐⭐⭐⭐⭐

This is one of the deepest and most important sections.

### List
- Creating lists
- Indexing and negative indexing
- Slicing
- Updating elements
- Adding elements: `append()`, `extend()`, `insert()`
- Removing elements: `remove()`, `pop()`, `clear()`, `del`
- `index()`, `count()`
- `sort()`, `reverse()`, `copy()`
- Concatenation and repetition
- Membership and iteration
- Nested lists
- List unpacking
- List comprehension

### Tuple
- Creating tuples
- Single-element tuples
- Indexing and slicing
- Packing and unpacking
- Nested tuples
- Tuple methods (`count()`, `index()`)
- Tuple immutability
- Tuple as dictionary key
- Mutable elements inside tuples
- Tuple vs list

### Set
- Creating sets
- Adding: `add()`, `update()`
- Removing: `remove()`, `discard()`, `pop()`, `clear()`
- Membership checks
- Union, intersection, difference, symmetric difference
- Subset, superset, disjoint sets
- Set comprehension
- Set vs frozenset

### Frozenset
- Creating frozensets
- Immutable sets and supported operations
- Hashability
- Use cases (keys, set elements)

### Dictionary
- Creating dictionaries
- Key-value pairs
- Keys and values
- Lookup by key
- Adding and updating entries
- Deleting entries
- `get()`, `keys()`, `values()`, `items()`
- `update()`, `pop()`, `popitem()`, `setdefault()`, `clear()`
- Iterating a dictionary
- Dictionary comprehension
- Nested dictionaries
- Dictionary unpacking
- Dictionary ordering (insertion order)
- Hashable keys
- `d["key"]` vs `d.get("key")`

### Collection Concepts
- List vs tuple
- List vs set
- Tuple vs set
- Set vs frozenset
- Dictionary vs set
- Mutable vs immutable collections
- Nested collections
- Shallow copy vs deep copy
- `copy.copy()` and `copy.deepcopy()`
- Collection membership and performance/time complexity

---

## 6. Strings ⭐⭐⭐

- Creating strings
- Indexing and negative indexing
- Slicing
- String immutability and why it matters
- Concatenation and repetition
- Membership and iteration
- Escape characters
- Raw strings
- String methods:
  - `upper()`, `lower()`, `capitalize()`, `title()`
  - `strip()`, `lstrip()`, `rstrip()`
  - `split()`, `join()`, `replace()`
  - `find()`, `index()`, `count()`
  - `startswith()`, `endswith()`
  - `isalpha()`, `isdigit()`, `isalnum()`, `isspace()`
- String formatting:
  - f-strings
  - `.format()`
  - `%` formatting
- String unpacking
- Encoding and decoding (`encode()`, `decode()`)

---

## 7. Functions ⭐⭐⭐

- Defining and calling functions
- Function parameters and arguments
- Positional and keyword arguments
- Default arguments
- Required arguments
- Variable-length arguments: `*args`, `**kwargs`
- Unpacking arguments with `*` and `**`
- Return values and multiple return values
- Function vs method
- Instance methods
- Lambda functions
- Lambda arguments and lambda with `map()`
- Pure functions
- Higher-order functions
- Callback functions
- Closures
- Currying
- Recursion: base case and recursive case
- `global` and `nonlocal`
- Global vs nonlocal
- Function annotations
- First-class functions (functions as objects)

### Functional Tools
- `map()`, `filter()`, `reduce()`, `any()`, `all()`

---

## 8. Comprehensions

- List comprehension
- Conditional list comprehension
- Multiple conditions
- Nested list comprehension
- Dictionary comprehension
- Set comprehension
- Nested comprehensions
- Comprehension vs normal loop / performance considerations

---

## 9. Scope & Namespace

- Local scope
- Global scope
- Enclosing scope
- Built-in scope
- LEGB rule
- `global` statement
- `nonlocal` statement
- Namespaces: local, global, built-in
- Name resolution rules

---

## 10. Object-Oriented Programming ⭐⭐⭐⭐⭐

### OOP Basics
- What is OOP?
- When to use OOP
- Advantages and applications
- Class, object, instance
- Attributes and methods
- `self`

### Object Creation
- `__new__()` vs `__init__()`
- Object creation vs initialization
- Constructor terminology

### Methods
- Instance methods
- Class methods (`@classmethod`)
- Static methods (`@staticmethod`)
- Instance vs class vs static method

### Encapsulation
- Encapsulation
- Public members
- Protected convention `_name`
- Private name mangling `__name`
- Access modifiers in Python

### Inheritance
- Single inheritance
- Multiple inheritance
- Multilevel inheritance
- Hierarchical inheritance
- Hybrid inheritance
- Multiple vs multilevel inheritance
- `super()`

### Polymorphism
- Polymorphism
- Duck typing
- Method overriding
- Method overloading (and Python's approach)
- Overloading vs overriding

### Abstraction
- Abstraction
- Abstract classes
- `ABC` and `abstractmethod`

### MRO
- Method Resolution Order
- C3 linearization
- `__mro__` and `mro()`

### Magic / Dunder Methods
- What are magic methods?
- `__init__`, `__new__`, `__str__`, `__repr__`
- `__name__`, `__len__`
- `__eq__`, `__lt__`
- `__add__`
- `__iter__`, `__next__`
- `__call__`
- `__del__`

### Destructor
- Destructor and `__del__`
- Object lifetime
- Destructor vs garbage collection
- Limitations of `__del__`

### Operator Overloading
- Operator overloading
- Magic methods for operators

---

## 11. Advanced OOP

- Metaclasses
- Default metaclass (`type`)
- Creating metaclasses
- Metaclass examples
- Descriptors: `__get__`, `__set__`, `__delete__`
- Data vs non-data descriptors
- Dataclasses and `@dataclass`
- Dataclass fields and defaults

---

## 12. Properties

- `@property`
- Getter
- Setter
- Deleter
- Read-only property
- Property validation
- `@property` vs normal method
- Implementing a property

---

## 13. Iteration ⭐⭐⭐

- Iterable vs iterator
- `iter()` and `next()`
- Creating custom iterators
- `__iter__` and `__next__`
- Generators and generator functions
- `yield`
- Generator expressions
- Generator vs iterator
- Advantages of generators
- Lazy evaluation
- `enumerate()`
- `for-else`

---

## 14. Decorators ⭐⭐⭐

- What is a decorator?
- Why decorators are used
- Decorator logic and wrapper functions
- Functions as objects
- `@decorator` syntax
- Decorators with arguments
- Multiple decorators
- `functools.wraps`
- `@property` as a decorator
- Practical: execution-time decorator, return-value decorator, decorator with arguments

---

## 15. Exception Handling ⭐⭐⭐

- Error vs exception
- Built-in exceptions and hierarchy
- `try`, `except`, `else`, `finally`
- Multiple `except` blocks
- `raise` and `assert`
- Custom exceptions and exception classes
- Proper error handling
- Stack trace and traceback
- Exception propagation
- Re-raising exceptions
- Catching specific exceptions
- Avoiding overly broad `except`

---

## 16. File Handling

- `open()` and its arguments
- File object
- Reading: `read()`, `readline()`, `readlines()`
- Writing: `write()`, `writelines()`
- File modes: `r`, `w`, `a`, `x`, `r+`, `w+`, `a+`, `rb`, `wb`
- `seek()` and `tell()`
- `close()`
- `with open()` and context managers
- File handler vs context manager

---

## 17. Context Managers

- What is a context manager?
- Why use context managers?
- `with` statement
- `__enter__` and `__exit__`
- Creating custom context managers
- Context manager vs file handler
- General working flow

---

## 18. OS & System Interaction

- `os` module
- Current working directory
- Directory and file operations
- Path handling with `os.path`
- `pathlib`
- Checking file existence
- Environment variables and `os.environ`
- Reading and setting environment variables
- `.env` files
- `.env` vs environment variables
- `subprocess`
- Running system commands
- Subprocess vs OS commands

---

## 19. Modules & Packages

- Module vs package
- Importing: `import`, `from ... import`, aliases
- Creating modules and packages
- `__init__.py` and its contents
- `__name__` and `__main__`
- `if __name__ == "__main__"`
- Import path and `sys.path`
- Circular imports

---

## 20. Package Management & Virtual Environment

- `pip` and installing packages
- Uninstalling and updating packages
- `pip list` and `pip freeze`
- `requirements.txt`
- Virtual environments and `venv`
- Creating, activating and deactivating a venv
- Listing packages in a venv
- Why virtual environments are used

---

## 21. Serialization

- Serialization and deserialization
- Pickling and `pickle`
- What can and cannot be pickled
- Why pickling is used
- Advantages and disadvantages
- Unpickling and security risks
- JSON vs pickle

---

## 22. Python Internals ⭐⭐⭐⭐⭐

- CPython and Python interpreters
- Compilation to bytecode
- `.pyc` files and `__pycache__`
- Python Virtual Machine (PVM)
- Python execution flow: source → bytecode → execution
- `dis` module
- Python memory management
- Memory allocation, object storage and references
- Reference counting
- Garbage collection and cyclic references
- `gc` module and generational GC
- Memory leaks
- `del` and object lifetime
- Destructors and GC relationship

---

## 23. GIL & Concurrency ⭐⭐⭐⭐⭐

- What is the GIL?
- Why the GIL exists
- GIL and thread safety
- GIL and CPU-bound work
- GIL and I/O-bound work
- Python concurrency
- Concurrency vs parallelism

### Threading
- Threads and multithreading
- Creating, starting and joining threads
- Thread synchronization
- Race conditions and locks

### Processes
- Process vs program
- Process vs thread
- Multiprocessing
- When to use multiprocessing
- Subprocess

### Comparisons
- Multithreading vs multiprocessing
- Thread vs process
- Concurrency vs parallelism

---

## 24. Python Standards & Tools

- PEPs and PEP 8
- Other important PEPs
- Coding and naming conventions
- Linters and Python linters
- Debuggers and debugging
- `pdb`
- IDE debugging
- Code readability

---

## 25. Python Interning & Caching

- String interning
- Integer caching
- Why caching happens
- Identity implications
- `==` vs `is`
- Interning vs immutability

---

## 26. Caching

- `functools` module
- `lru_cache`
- Memoization
- Cache behavior
- When caching is useful

---

## 27. Dates & Time

- `datetime`, `date`, `time`, `timedelta`
- Current date/time
- Formatting and parsing dates
- Date arithmetic
- Previous/next dates
- Time differences
- Time zones basics

---

## 28. Python Coding & Problem Solving

- Pseudocode and algorithms
- Structured and logical problem solving
- Breaking a problem into steps
- Input → processing → output
- Edge cases
- Dry runs and debugging
- Complexity basics
- Writing clean solutions
- Converting theory into practical code

---

# Practical Section

## Basic Python
- Reverse an integer
- Armstrong number
- Most frequent element
- Target sum
- First 10 prime numbers
- Current time
- Inverted pyramid pattern
- Floyd's triangle
- Shuffle a list
- Sort numbers
- Add elements to a list
- Add an element to a tuple

## Lists
- List workout and list comprehension practice
- Two-condition comprehension
- Extract small strings
- Extract `.html` filenames
- Flatten a nested list
- Rotate list right by `k`
- Remove string elements
- Remove elements occurring more than once
- Common elements between lists
- Find `0` in a nested list
- Sort lists and lists of dictionaries
- Sort dictionaries using a key
- Merge-sort practical
- Group dictionaries by key
- Common elements using lambda

## Dictionaries
- Dictionary workout and creation
- First/last keys and first/last values
- Keys or non-string values into a tuple
- Remove keys by condition (even/odd/non-string values)
- Return removed keys as a tuple
- Remove second/second-last keys
- Check for an empty dictionary
- Check whether all keys have the same datatype
- Replace key/value with calculated values
- Replace scores with averages
- Sum even values
- Lowest-age dictionary entry
- Group dictionaries by key
- Student names based on marks
- Sort dictionaries

## Lambda / Functional
- Lambda for random number, current time and date/time
- Lambda with `*args`
- Lambda with `map()`
- Squares with `map()` + lambda
- Common elements with lambda
- Convert a function to lambda
- `reduce()` for negative numbers

## Generators
- Fibonacci generator
- Generator up to 10
- Generator from 1 to `n`
- Generator function with `yield`

## Decorators
- Execution-time decorator
- Execution-time decorator variation
- Wrap return value in a list
- Decorator with arguments

## OOP
- Create a class
- Track the number of instances
- OOP workout
- MRO example
- Abstract class
- `@property`, setter, read-only property
- Property validation
- Class method and static method
- Magic methods and operator overloading

## Exceptions
- Raise exception when arguments are null
- Raise and handle exceptions
- `try-except-else-finally`
- Custom exception and proper error messages

## Files
- Check empty files
- Delete empty files by name patterns
- Read files from a filename list
- Remove files smaller than 6 bytes
- Compare file contents
- Remove duplicate-content files
- Get the last line of a file

## Environment
- Read environment variables
- Set environment variables
- Handle environment variables safely

## Packages
- Create a package, modules and `__init__.py`
- List packages installed in a venv

## Dates
- Current time and lambda date/time
- Date 2 days ago / 7 days ago
- Minutes passed today
- Minutes until a specific date

---

## Note on DSA

This roadmap is focused on Python programming and logic. Advanced data structures and algorithms are not a separate section, though basic complexity awareness, sorting exercises and problem-solving practice are included.
