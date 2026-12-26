# Complete Python — A Readable Study Guide

This is the Python roadmap for this repository: a checklist of everything to learn, plus explanations, study steps and practical exercises. It starts with syntax and objects, moves through collections, functions, OOP and modern features, and ends with internals, concurrency, caching and problem solving.

Star ratings (⭐) show priority and depth: **more stars = more important and more deeply tested.**

## How to Study This File

This file is a **roadmap and practice list**, not a novel. Do not read it in one sitting. Work in stages:

1. **Pick one numbered section at a time.** Read its explanation, then the "What to cover" list.
2. **Write a tiny script for each bullet.** Five to ten lines is enough to prove you understand it.
3. **Explain the idea out loud in your own words.** If you can only repeat the name, you do not know it yet.
4. **Break it on purpose.** Change one line, pass bad input, remove a condition, inspect the error.
5. **Solve the matching practical at the end without looking at old code.** Re-solve missed exercises after a few days.
6. **Do a recall pass** after one day, a few days and a week: close the notes and write the key points from memory.

**Suggested order:**

```text
Part 1 Foundations (1–4) → Part 2 Collections & Strings (5–6) → Part 3 Functions (7–9)
→ Part 4 OOP (10–12) → Part 5 Iteration to Context Managers (13–17)
→ Part 6 Modules, Env, Serialization (18–21) → Part 7 Internals & Concurrency (22–28)
→ Practical Section
```

> **Big picture:** a Python program is text that is compiled to bytecode and run by the Python Virtual Machine (PVM). Everything you work with is an object with an identity, a type and a value. Names are references to objects. Once you truly understand objects, references and mutability, most of the "tricky" Python behavior becomes predictable.

---

# Part 1 — Foundations

## 1. Python Fundamentals

**Plain-language idea:** Python is a high-level, readable, general-purpose programming language designed for clarity and productivity. It runs your code with an interpreter (commonly CPython), and everything in it is an object.

**What to cover:**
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

**How to understand it:**
- **Indentation** is syntax in Python: blocks are defined by consistent indentation instead of braces.
- **Dynamic typing** means a name can point to objects of different types over time. **Strong typing** means Python will not silently treat unrelated types as compatible (for example `"1" + 1` raises `TypeError`).
- **Statements** perform an action (`x = 1`, `if ...:`); **expressions** produce a value (`1 + 2`, a function call).
- A **variable** is a name that refers to an object. Assignment does not copy the object; it binds the name to it.
- `type(obj)` returns the object's type; `isinstance(obj, SomeType)` checks type including subclasses.
- `id(obj)` is the object's identity (its memory address in CPython) for its lifetime.

**Small experiment:**
```python
a = [1, 2]
b = a
b.append(3)
print(a)        # [1, 2, 3] — a and b refer to the same object
print(a is b)   # True
print(type(a), isinstance(a, list), id(a) == id(b))
```

**Study tip:** write down five values you would call "literal" (`42`, `3.14`, `"hi"`, `True`, `None`) and check `type()` on each.

---

## 2. Python Data Types ⭐⭐⭐

**Plain-language idea:** every value has a type, and the type decides what operations are allowed, whether the value can change, and whether it can be used as a dictionary key.

**What to cover:**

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

**How to understand it:**
- **Mutable** objects can be changed after creation (`list`, `dict`, `set`, `bytearray`). **Immutable** objects cannot (`int`, `float`, `str`, `tuple`, `frozenset`, `bytes`).
- **Hashable** objects have a stable hash and can be dictionary keys or set elements. Immutable built-ins are generally hashable; mutable ones are not. A tuple is hashable only if all its elements are hashable.
- **Equality (`==`)** compares values. **Identity (`is`)** asks whether two names refer to the same object. Use `is` mainly for `None`, `True`, `False` and sentinels.
- **Falsy values** include: `False`, `None`, `0`, `0.0`, `0j`, `""`, `[]`, `()`, `{}`, `set()`, `range(0)`. Everything else is truthy.
- `None` is a special singleton object meaning "no value". It is falsy, but not the same as `0`, `""` or `False`.

**Quick check:**
```python
print(1 == True, 1 is True)       # True False
print([] == [], [] is [])         # True False
print(bool(""), bool("0"), bool(None))  # False True False
```

---

## 3. Operators

**Plain-language idea:** operators are symbols or keywords that combine values into expressions. Knowing precedence and short-circuit behavior lets you read and predict expressions correctly.

**What to cover:**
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

**How to understand it:**
- **Logical operators** treat operands as truthy/falsy and return one of the operands; they short-circuit: `False and expensive()` never calls `expensive()`; `True or expensive()` never calls it either.
- **Bitwise operators** work on the individual bits of integers (or element-wise booleans).
- **Precedence** controls which operator runs first (for example `*` before `+`); **associativity** controls same-precedence order (most are left-to-right, `**` is right-to-left, assignment is right-to-left).
- **Ternary:** `value_if_true if condition else value_if_false`.

**Study tip:** add parentheses whenever precedence is unclear. Clarity beats cleverness.

---

## 4. Control Flow

**Plain-language idea:** control flow decides which statements run and how many times. Python uses indentation to show which block belongs to which condition or loop.

**What to cover:**
- `if`, `elif`, `else`
- Nested conditions
- `for` loop
- `while` loop
- `break`, `continue`, `pass`
- Loop `else`
- `for-else`
- `while-else`
- Iterating over sequences, strings and ranges

**How to understand it:**
- `if` chooses a branch; `elif` adds more branches; `else` is the fallback.
- `for` iterates over any iterable; `while` repeats while a condition is true.
- `break` exits the loop immediately; `continue` skips to the next iteration; `pass` is a placeholder that does nothing.
- A loop's `else` runs only if the loop finished **without** hitting `break`. This is useful for searches:
  ```python
  for item in items:
      if item == target:
          print("found")
          break
  else:
      print("not found")
  ```

**Study tip:** rewrite a `for` loop with `break` using a flag variable and `else`; then rewrite it back. This makes loop-else intuitive.

---

# Part 2 — Collections and Strings

## 5. Collections ⭐⭐⭐⭐⭐

This is one of the deepest and most important sections. Collections store multiple values, and choosing the right one changes both clarity and performance.

**What to cover:**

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

**How to understand it:**

| Collection | Ordered? | Mutable? | Duplicates? | Index access? | Typical use |
|---|---|---|---|---|---|
| `list` | Yes | Yes | Yes | Yes | Ordered sequence, modify in place |
| `tuple` | Yes | No | Yes | Yes | Fixed record, dictionary key (if contents hashable) |
| `set` | No* | Yes | No | No | Fast membership, uniqueness, set math |
| `frozenset` | No | No | No | No | Immutable set, key/frozenset element |
| `dict` | Yes (insertion order) | Yes | Keys no | By key | Key-value lookup |

\*Set iteration order is not guaranteed.

- **Indexing** starts at 0; negative indices count from the end (`-1` is the last element). Slicing `seq[start:stop:step]` returns a new object and stops before `stop`.
- **List vs tuple:** lists are for homogeneous, changing sequences; tuples are for fixed, often heterogeneous records. Tuples are hashable when their elements are.
- **Set vs list:** sets give O(1) average membership tests but do not keep order or allow duplicates.
- **Shallow vs deep copy:** `copy.copy()` (and `list[:]`, `list.copy()`, `dict.copy()`) creates a new outer container but shares nested objects. `copy.deepcopy()` recursively copies nested objects. Changing a nested list in a shallow copy affects the original.
- **`d["key"]` vs `d.get("key")`:** `d["key"]` raises `KeyError` if missing; `d.get("key")` returns `None` (or a default you pass) instead.
- **Performance:** list membership is O(n); set/dict lookup is O(1) average. Use a set when you check membership repeatedly.

**Small experiment (shallow vs deep):**
```python
import copy
a = [[1, 2], [3, 4]]
b = copy.copy(a)
c = copy.deepcopy(a)
a[0].append(99)
print(b)   # [[1, 2, 99], [3, 4]] — nested list shared
print(c)   # [[1, 2], [3, 4]] — independent
```

**Study tip:** for each collection, make a cheat sheet of create / read / update / delete / iterate / comprehend. Then solve the "Lists" and "Dictionaries" practicals without notes.

---

## 6. Strings ⭐⭐⭐

**Plain-language idea:** strings are immutable sequences of Unicode characters. Every "modification" produces a new string.

**What to cover:**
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

**How to understand it:**
- **Immutability** means `s.upper()` does not change `s`; it returns a new string. For heavy concatenation in a loop, collect parts in a list and `"".join(parts)`.
- **Escape characters** start with `\` (`\n`, `\t`, `\\`, `\'`). **Raw strings** (`r"\d+"`) keep backslashes literal — useful for regex and Windows paths.
- `find()` returns `-1` when not found; `index()` raises `ValueError`.
- **f-strings** are preferred for readability: `f"Hello {name}, age {age}"`. `.format()` and `%` still appear in older code and libraries.
- **Encoding** turns a `str` into `bytes` (`"hi".encode("utf-8")`); **decoding** turns `bytes` back into text. Files and networks work in bytes; Python text is `str`.

**Study tip:** write one program that takes a sentence and prints its word count, reversed string, uppercase, and each word's length using different methods.

---

# Part 3 — Functions, Comprehensions and Scope

## 7. Functions ⭐⭐⭐

**Plain-language idea:** a function is a reusable block of code with a name. In Python, functions are also objects: you can pass them around, store them and return them.

**What to cover:**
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

**How to understand it:**
- **Positional** arguments are matched by order; **keyword** arguments by name. **Default** values are used when an argument is omitted. Avoid mutable default arguments (`def f(x=[])`) because the same list is reused across calls.
- `*args` collects extra positional arguments into a tuple; `**kwargs` collects extra keyword arguments into a dict. `*` and `**` also unpack iterables/dicts when calling a function.
- **Multiple return values** are really a tuple returned and unpacked by the caller.
- A **method** is a function defined inside a class and accessed through an instance.
- **Lambdas** are small anonymous functions: `lambda x: x * 2`.
- **Pure functions** return the same output for the same input and have no side effects — easier to test and reason about.
- **Higher-order functions** take or return functions. **Callbacks** are functions passed to be called later. **Closures** are inner functions that remember variables from their enclosing scope. **Currying** transforms `f(a, b)` into `f(a)(b)`.
- **Recursion** needs a base case to stop and a recursive case that moves toward the base case.
- `global` lets a function rebind a module-level name; `nonlocal` lets an inner function rebind a name in the nearest enclosing function scope.
- **Annotations** (`def f(x: int) -> str:`) document types; they are not enforced at runtime.

**Small experiment:**
```python
def apply(func, value):
    return func(value)

print(apply(lambda x: x * x, 5))   # 25
nums = [1, 2, 3, 4]
print(list(map(lambda x: x * 2, nums)))      # [2, 4, 6, 8]
print(list(filter(lambda x: x % 2 == 0, nums)))  # [2, 4]
```

---

## 8. Comprehensions

**Plain-language idea:** comprehensions build a new collection in one readable expression instead of a loop plus `append`.

**What to cover:**
- List comprehension
- Conditional list comprehension
- Multiple conditions
- Nested list comprehension
- Dictionary comprehension
- Set comprehension
- Nested comprehensions
- Comprehension vs normal loop / performance considerations

**How to understand it:**
```python
squares = [x * x for x in range(5)]                 # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]
pairs = {x: x * x for x in range(3)}                # {0: 0, 1: 1, 2: 4}
unique = {x % 3 for x in range(10)}                 # {0, 1, 2}
matrix = [[r * c for c in range(3)] for r in range(3)]
```
Use a normal loop when the logic needs several statements, error handling or side effects. Comprehensions are for building a collection; they should stay readable.

---

## 9. Scope & Namespace

**Plain-language idea:** scope decides where a name can be seen; a namespace is the mapping from names to objects. Python resolves names using the **LEGB** rule: **Local → Enclosing → Global → Built-in**.

**What to cover:**
- Local scope
- Global scope
- Enclosing scope
- Built-in scope
- LEGB rule
- `global` statement
- `nonlocal` statement
- Namespaces: local, global, built-in
- Name resolution rules

**How to understand it:**
- A name assigned inside a function is local unless declared `global` or `nonlocal`.
- Reading a global name inside a function works without `global`; rebinding it needs `global`.
- `nonlocal` refers to a variable in the nearest enclosing function scope (not the global scope).
- Each function call creates a new local namespace; modules have a global namespace; built-ins are always available (`len`, `print`, `ValueError`).

**Study tip:** write a nested function that increments a counter with `nonlocal`, and a separate function that modifies a module-level counter with `global`, and explain the difference.

---

# Part 4 — Object-Oriented and Advanced OOP

## 10. Object-Oriented Programming ⭐⭐⭐⭐⭐

**Plain-language idea:** OOP organizes code around objects that combine data (attributes) and behavior (methods). A class is a blueprint; an instance is a concrete object built from it.

**What to cover:**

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

**How to understand it:**
- `self` is the instance passed automatically to instance methods.
- `__new__` creates the object; `__init__` initializes it after creation. Most classes only define `__init__`.
- **Instance methods** take `self`; **class methods** take `cls` and can create alternative constructors; **static methods** take neither and are plain functions namespaced inside the class.
- **Encapsulation** bundles data and methods and hides internals. Python has no true private fields: `_name` means "internal by convention"; `__name` triggers name mangling (`_ClassName__name`), not real security.
- **Inheritance** lets a class reuse and extend another class. `super()` calls the next class in the MRO. **Multiple inheritance** inherits from several classes; **multilevel** is a chain (`A → B → C`); **hierarchical** is one parent with several children; **hybrid** combines forms.
- **Polymorphism** means the same call works on different types. **Duck typing:** if it has the needed method, it works. **Overriding** replaces a parent method; Python does not support classic compile-time method overloading by parameter types (use optional/default arguments or `*args` if needed).
- **Abstraction** hides implementation detail and exposes a clear interface. Use `ABC` and `@abstractmethod` to require subclasses to implement methods.
- **MRO** is the order Python searches base classes for an attribute. C3 linearization produces a consistent order for multiple inheritance; inspect with `Cls.__mro__` or `Cls.mro()`.
- **Magic/dunder methods** hook into Python syntax: `__str__` for readable `print`, `__repr__` for developer representation, `__eq__` for `==`, `__lt__` for `<`, `__add__` for `+`, `__len__` for `len()`, `__iter__`/`__next__` for iteration, `__call__` for calling an instance, `__del__` is a finalizer.
- **Operator overloading** means implementing operators through dunder methods.
- **Destructors vs GC:** `__del__` is not guaranteed to run at a predictable time (or at all during interpreter shutdown); do not rely on it for critical cleanup. Use context managers for deterministic cleanup; Garbage Collection reclaims unreachable objects.

**Study tip:** build one small `BankAccount` class and deliberately add a subclass, a dunder method, a `@classmethod` and an abstract base class. Then draw the MRO for a diamond hierarchy and verify with `Cls.mro()`.

---

## 11. Advanced OOP

**What to cover:**
- Metaclasses
- Default metaclass (`type`)
- Creating metaclasses
- Metaclass examples
- Descriptors: `__get__`, `__set__`, `__delete__`
- Data vs non-data descriptors
- Dataclasses and `@dataclass`
- Dataclass fields and defaults

**How to understand it:**
- A **metaclass** is the class of a class. The default metaclass is `type`; `class C:` is equivalent to calling `type("C", bases, namespace)`. Custom metaclasses can create or modify classes (used by frameworks and ORMs).
- A **descriptor** is an object with `__get__`, `__set__` or `__delete__` stored as a class attribute; it controls attribute access. **Data descriptors** define `__set__`/`__delete__` and take precedence over instance `__dict__`; **non-data descriptors** only define `__get__`. Functions, `@property`, `@classmethod` and `@staticmethod` all rely on descriptors.
- **Dataclasses** (`@dataclass`) generate `__init__`, `__repr__` and `__eq__` from annotated fields, reducing boilerplate. Fields can have defaults (`field(default_factory=list)` for mutable defaults).

**Study tip:** write `@dataclass class Point: x: int; y: int`, then write a tiny descriptor that logs when an attribute is read/written.

---

## 12. Properties

**What to cover:**
- `@property`
- Getter
- Setter
- Deleter
- Read-only property
- Property validation
- `@property` vs normal method
- Implementing a property

**How to understand it:** `@property` lets a method be accessed like an attribute while still running code — useful for validation, computed values and keeping the API stable when an attribute needs logic later.
```python
class Student:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Age cannot be negative")
        self._age = value
```
A property with only a getter is read-only. `@property` is a descriptor, not just a method.

---

# Part 5 — Iteration, Decorators, Exceptions, Files and Context Managers

## 13. Iteration ⭐⭐⭐

**Plain-language idea:** iteration is moving through a sequence of values one at a time. Python separates the thing you loop over (an **iterable**) from the helper that tracks the current position (an **iterator**).

**What to cover:**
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

**How to understand it:**
- An **iterable** implements `__iter__` and returns an iterator (lists, tuples, dicts, strings, files, generators). An **iterator** implements `__next__` and raises `StopIteration` when exhausted.
- `it = iter(obj)` gets an iterator; `next(it)` gets the next value.
- A **generator** is a function containing `yield`. Calling it returns a generator object (an iterator); the function body runs lazily as values are requested. Each `yield` pauses and saves local state.
- **Generator expressions** look like comprehensions with parentheses: `(x * x for x in range(5))`.
- **Lazy evaluation** saves memory and can process streams or infinite sequences; generators are single-use (after exhaustion, restart by calling the function again).
- `enumerate(seq)` yields `(index, value)` pairs.

**Small experiment:**
```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1

gen = count_up_to(3)
print(next(gen))   # 1
for value in gen:  # continues from 2
    print(value)
```

---

## 14. Decorators ⭐⭐⭐

**Plain-language idea:** a decorator is a function that takes a function (or class) and returns a new, wrapped callable. It lets you add behavior without editing the original function's body.

**What to cover:**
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

**How to understand it:**
```python
import functools, time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.4f}s")
        return result
    return wrapper

@timer
def slow():
    time.sleep(0.1)
```
- `@timer` is shorthand for `slow = timer(slow)`.
- A **decorator with arguments** is an extra function layer: `def repeat(n): def deco(func): ... return deco`, used as `@repeat(3)`.
- `functools.wraps` copies metadata (`__name__`, `__doc__`) from the original function to the wrapper.
- Multiple decorators apply bottom-up: the decorator closest to the function wraps first.
- `@property`, `@classmethod`, `@staticmethod` are built-in decorators.

**Study tip:** write three decorators from the practical list: measure execution time, wrap the return value in a list, and repeat a function `n` times.

---

## 15. Exception Handling ⭐⭐⭐

**Plain-language idea:** exceptions represent runtime errors as objects. Handling them lets your program recover or fail cleanly instead of crashing.

**What to cover:**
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

**How to understand it:**
- Syntax/runtime errors stop execution as exceptions; `Exception` is the base class for most normal errors. `BaseException` includes system-exiting ones like `KeyboardInterrupt`; do not catch `BaseException` casually.
- `try` contains risky code; `except` handles matching exceptions; `else` runs if no exception occurred; `finally` always runs (cleanup).
- `raise` raises an exception; `raise SomeError(...) from exc` chains it; a bare `raise` inside `except` re-raises. `assert condition, message` is for developer checks, not user validation.
- Catch the narrowest exception that you can actually handle. `except Exception as exc:` is better than a bare `except:`, which also catches `KeyboardInterrupt`/`SystemExit`.
- **Propagation:** if an exception is not caught, it moves up the call stack until handled or the program exits with a traceback.

**Study tip:** write a custom `InsufficientFundsError`, raise it in a class, catch it in `try/except/else/finally`, and print a clear message. Explain why `else` is useful.

---

## 16. File Handling

**Plain-language idea:** reading and writing files means opening a file in a mode, using the file object, then closing it. `with open(...)` does the closing automatically.

**What to cover:**
- `open()` and its arguments
- File object
- Reading: `read()`, `readline()`, `readlines()`
- Writing: `write()`, `writelines()`
- File modes: `r`, `w`, `a`, `x`, `r+`, `w+`, `a+`, `rb`, `wb`
- `seek()` and `tell()`
- `close()`
- `with open()` and context managers
- File handler vs context manager

**How to understand it:**

| Mode | Meaning |
|---|---|
| `r` | Read (default); error if file missing |
| `w` | Write; creates or truncates (erases) the file |
| `a` | Append to the end; creates if missing |
| `x` | Exclusive create; error if it already exists |
| `r+` / `w+` / `a+` | Read and write variants |
| `rb` / `wb` | Binary read/write (`bytes`, no encoding) |

- Always pass `encoding="utf-8"` for text files when you care about portability.
- `read()` returns the whole file, `readline()` one line, `readlines()` a list of lines.
- `seek(offset)` moves the file position; `tell()` reports it.
- A **file handler** is the object returned by `open()`; a **context manager** is any object supporting `with` (including files). Use `with` to guarantee closing even if an error occurs.

**Small experiment:**
```python
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("line one\nline two\n")
with open("notes.txt", encoding="utf-8") as f:
    print(f.readlines())
```

---

## 17. Context Managers

**Plain-language idea:** a context manager guarantees setup and cleanup around a block of code. `with` calls setup on entry and cleanup on exit, even if an exception happens.

**What to cover:**
- What is a context manager?
- Why use context managers?
- `with` statement
- `__enter__` and `__exit__`
- Creating custom context managers
- Context manager vs file handler
- General working flow

**How to understand it:**
```python
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc, tb):
        print(f"Elapsed: {time.perf_counter() - self.start:.4f}s")
        # Returning True suppresses the exception; returning False/None lets it propagate.

with Timer():
    ...
```
- `__enter__` runs on entering the block; its return value is bound by `as`.
- `__exit__` receives exception details and decides whether to suppress the exception.
- A file handler is a built-in context manager; context managers can manage locks, database transactions, temporary changes, network connections and more.

**Study tip:** write a context manager that temporarily changes the current working directory and restores it on exit.

---

# Part 6 — Modules, Environment and Serialization

## 18. OS & System Interaction

**What to cover:**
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

**How to understand it:**
- `os.getcwd()`, `os.chdir()`, `os.listdir()`, `os.mkdir()`, `os.remove()`, `os.rename()` interact with the filesystem.
- **`pathlib`** is the modern, object-oriented way to handle paths: `Path("data") / "file.txt"`, `.exists()`, `.read_text()`, `.write_text()`, `.glob("*.py")`, `.mkdir(parents=True, exist_ok=True)`.
- **Environment variables** are key-value strings inherited by processes; access with `os.environ.get("NAME")`. `.env` files store local configuration in a file; a library like `python-dotenv` loads them into `os.environ` for development. Real environment variables are set by the OS/shell/deployment platform and are generally safer for secrets than committed `.env` files.
- **`subprocess`** starts external programs and captures output: `subprocess.run(["ls", "-l"], capture_output=True, text=True)`. Prefer `subprocess` over `os.system()` because it is safer and gives control over arguments, exit codes and output.

**Security note:** never build shell strings with untrusted input; pass argument lists to `subprocess.run`.

---

## 19. Modules & Packages

**What to cover:**
- Module vs package
- Importing: `import`, `from ... import`, aliases
- Creating modules and packages
- `__init__.py` and its contents
- `__name__` and `__main__`
- `if __name__ == "__main__"`
- Import path and `sys.path`
- Circular imports

**How to understand it:**
- A **module** is a `.py` file; a **package** is a directory of modules (traditionally with `__init__.py`, which can initialize the package or re-export names).
- Import forms: `import math`, `import numpy as np`, `from math import sqrt`, `from . import sibling` (relative import inside a package).
- `if __name__ == "__main__":` runs code only when the file is executed directly, not when imported. When imported, `__name__` is the module name.
- Python searches `sys.path` (script directory, `PYTHONPATH`, installed packages and standard library). `sys.path` explains most "ModuleNotFoundError" issues.
- **Circular imports** happen when module A imports B and B imports A. Fix by restructuring, moving imports inside functions, or extracting shared code to a third module.

---

## 20. Package Management & Virtual Environment

**What to cover:**
- `pip` and installing packages
- Uninstalling and updating packages
- `pip list` and `pip freeze`
- `requirements.txt`
- Virtual environments and `venv`
- Creating, activating and deactivating a venv
- Listing packages in a venv
- Why virtual environments are used

**How to understand it:**
- `pip install requests` installs a package into the active Python environment; `pip uninstall`, `pip install --upgrade` manage versions.
- **Virtual environments** isolate dependencies per project so different projects can use different versions without conflicts.
- Typical workflow:
  ```bash
  python -m venv venv
  # Windows: venv\Scripts\activate
  # Linux/macOS: source venv/bin/activate
  pip install django djangorestframework
  pip freeze > requirements.txt
  deactivate
  ```
- `requirements.txt` lists exact versions (`pip freeze` output) so another machine can reproduce the environment with `pip install -r requirements.txt`.

---

## 21. Serialization

**What to cover:**
- Serialization and deserialization
- Pickling and `pickle`
- What can and cannot be pickled
- Why pickling is used
- Advantages and disadvantages
- Unpickling and security risks
- JSON vs pickle

**How to understand it:**
- **Serialization** converts in-memory objects into a storable/transmittable format; **deserialization** rebuilds them.
- **`pickle`** serializes Python objects into bytes. It supports many Python types (ints, lists, dicts, class instances, functions by reference) but is Python-specific. Some objects (locks, open files, database connections, many lambdas) cannot be pickled.
- **Pickle vs JSON:** JSON is text, human-readable, language-independent and safe to parse, but only supports basic data types (dict/list/str/number/bool/null). Pickle preserves Python types and is compact but **never unpickle data from an untrusted source** — a crafted pickle can execute arbitrary code.
- Use JSON for APIs, config files and data exchange; use pickle only for trusted local caching or multiprocessing data where both ends are controlled.

---

# Part 7 — Internals, Concurrency, Tools, Caching and Dates

## 22. Python Internals ⭐⭐⭐⭐⭐

**Plain-language idea:** CPython compiles source code into bytecode, then a virtual machine executes it. Memory is managed mainly by reference counting plus a cyclic garbage collector.

**What to cover:**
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

**How to understand it:**
- Execution flow:
  ```text
  source.py → compile → bytecode → PVM executes → result
  ```
  CPython caches compiled bytecode in `__pycache__/module.cpython-XX.pyc`; the PVM (also called the evaluation loop) interprets the bytecode instructions, which you can inspect with `dis.dis(func)`.
- **Reference counting:** every object counts how many references point to it; when the count reaches zero it is deallocated immediately.
- **Cyclic garbage collector:** reference counting cannot free reference cycles (`a` refers to `b`, `b` refers to `a`). The cyclic GC detects unreachable cycles, using generational collections (young objects are checked more often). Control it with `gc` (`gc.collect()`, `gc.get_objects()`).
- **Memory leaks** in Python usually mean objects are still reachable from somewhere (global lists, caches, closures, lingering references) — not that GC is broken.
- `del name` removes a reference/binding; the object is freed when no references remain. `__del__` is a finalizer called during reclamation and is not dependable for resource cleanup.

**Study tip:** run `dis.dis` on a small function and list three bytecode instructions you recognize (`LOAD_FAST`, `BINARY_OP`, `RETURN_VALUE`). Create a reference cycle and show that `gc.collect()` frees it.

---

## 23. GIL & Concurrency ⭐⭐⭐⭐⭐

**Plain-language idea:** the **Global Interpreter Lock (GIL)** in CPython allows only one thread to execute Python bytecode at a time. That does not make threads useless: they still overlap I/O waits. For CPU-bound work, use multiple processes.

**What to cover:**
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

**How to understand it:**
- The GIL simplifies CPython's memory management and C-extension safety. Because of it, Python threads cannot run CPU-heavy Python code in parallel on multiple cores.
- **I/O-bound work** (network requests, file reads, database calls) releases the GIL while waiting, so threads (or asyncio) help overlap waits.
- **CPU-bound work** (number crunching, image processing, pure Python loops) is better run with `multiprocessing` so each process has its own interpreter and GIL.
- **Concurrency** means tasks make progress by interleaving (one core can be enough); **parallelism** means tasks literally run at the same time on multiple cores.
- **Race conditions** happen when threads access shared data without synchronization, producing unpredictable results. Use `threading.Lock`, queues, or avoid shared mutable state.
- **Process vs thread:** processes have separate memory spaces and PIDs; threads share memory inside one process. `subprocess` runs an external command as a child process.

**Rule of thumb:**
```text
Many I/O waits?       → threads / asyncio
Heavy CPU work?       → multiprocessing (or native extensions)
External command?     → subprocess
```

**Study tip:** run a small CPU-bound loop with threads vs processes and time both; then run an I/O-bound example (for example `time.sleep`) with threads and observe the overlap.

---

## 24. Python Standards & Tools

**What to cover:**
- PEPs and PEP 8
- Other important PEPs
- Coding and naming conventions
- Linters and Python linters
- Debuggers and debugging
- `pdb`
- IDE debugging
- Code readability

**How to understand it:**
- **PEP** = Python Enhancement Proposal; PEP 1 describes the process. **PEP 8** is the style guide: four-space indentation, `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants, meaningful names, import grouping.
- Other well-known PEPs: PEP 20 (The Zen of Python), PEP 257 (docstrings), PEP 484 (type hints), PEP 621 (project metadata).
- **Linters** (Ruff, Flake8, Pylint) catch style and likely bugs without running code; **type checkers** (mypy, pyright) check annotations; **formatters** (Black, Ruff format) fix style automatically.
- **`pdb`** is the built-in debugger: `breakpoint()` or `python -m pdb script.py`; commands include `n` (next), `s` (step), `c` (continue), `p expr` (print), `l` (list), `q` (quit). IDEs provide the same idea through a graphical interface.

---

## 25. Python Interning & Caching

**What to cover:**
- String interning
- Integer caching
- Why caching happens
- Identity implications
- `==` vs `is`
- Interning vs immutability

**How to understand it:**
- CPython reuses certain immutable objects to save memory: small integers (typically -5 to 256) and many short identifier-like strings are **interned** or cached, so two variables may point to the same object.
- Because of this, `a is b` can unexpectedly be `True` for equal values in one program and `False` in another (for example strings built at runtime). **Always compare values with `==`; never rely on `is` for numbers or strings.**
- Interning is an implementation optimization. Immutability makes sharing safe; it is not a language guarantee that equal objects are identical.

---

## 26. Caching

**What to cover:**
- `functools` module
- `lru_cache`
- Memoization
- Cache behavior
- When caching is useful

**How to understand it:**
- **Memoization** stores the results of function calls so repeated calls with the same arguments return quickly.
- `@functools.lru_cache(maxsize=None)` caches calls with hashable arguments; `cache_info()` reports hits/misses, `cache_clear()` clears it.
- Caching is useful for pure, expensive, repeated calls (recursion, parsing, expensive calculations). It can increase memory use and must be avoided for functions with side effects or changing results. Note that `lru_cache` keeps references to arguments/results.

---

## 27. Dates & Time

**What to cover:**
- `datetime`, `date`, `time`, `timedelta`
- Current date/time
- Formatting and parsing dates
- Date arithmetic
- Previous/next dates
- Time differences
- Time zones basics

**How to understand it:**
- `datetime.now()` gives local time; `datetime.now(timezone.utc)` gives aware UTC time. `date.today()` gives just a date.
- `timedelta` represents a duration; adding/subtracting it does date arithmetic: `today + timedelta(days=7)`.
- `strftime()` formats a datetime to text; `strptime()` parses text into a datetime.
- Two datetimes can be subtracted to get a `timedelta`; `.total_seconds()` converts it.
- **Time zones:** naive datetimes have no timezone information; aware datetimes carry a `tzinfo`. Store timestamps in UTC and convert for display; Python 3.9+ includes `zoneinfo`.

**Small example:**
```python
from datetime import datetime, timedelta, timezone
now = datetime.now(timezone.utc)
print(now.strftime("%Y-%m-%d %H:%M"))
print((now + timedelta(days=7)).date())
```

---

## 28. Python Coding & Problem Solving

**What to cover:**
- Pseudocode and algorithms
- Structured and logical problem solving
- Breaking a problem into steps
- Input → processing → output
- Edge cases
- Dry runs and debugging
- Complexity basics
- Writing clean solutions
- Converting theory into practical code

**How to understand it:**
- Start by restating the problem in **input → processing → output** form. Write pseudocode before syntax.
- Break the problem into small functions. Test each piece.
- List **edge cases**: empty input, zero, negatives, duplicates, one element, large values, wrong types.
- **Dry run** your code on a small example by hand, tracking variables.
- **Complexity** describes how runtime or memory grows with input size (Big-O basics: O(1), O(n), O(log n), O(n²)). Use a set/dict to turn O(n²) searches into O(n) when appropriate.
- Clean solutions have clear names, small functions, consistent formatting and no unnecessary cleverness.

---

# Practical Section

These are the exercises to solve **without looking at old code**. They are grouped by topic; do not move to the next group until you can solve most of the current one. Re-attempt anything you miss after a few days.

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

---

## Final Checkpoint

You are ready to move on when you can:

- Explain mutable vs immutable types, `==` vs `is`, truthiness and hashability with examples.
- Choose the right collection for a task and solve list/dictionary/string problems using comprehensions and functions.
- Explain LEGB, closures, `*args`/`**kwargs`, decorators and generators, and write a small example of each.
- Design a small class hierarchy and explain inheritance, MRO, dunder methods, `@property`, `@classmethod`/`@staticmethod` and abstract classes.
- Handle exceptions and files safely with `try`/`except`/`finally` and `with`.
- Create a package with modules, explain `if __name__ == "__main__"`, and use a virtual environment and `requirements.txt`.
- Explain serialization, JSON vs pickle, and the security risk of unpickling untrusted data.
- Explain CPython's execution flow, reference counting, cyclic GC, and what the GIL limits.
- Choose threads vs multiprocessing vs subprocess for a given workload and justify the choice.
- Use `lru_cache`, date/time utilities and a debugger (`pdb` or IDE) confidently.
- Solve the practical section from memory and explain your solutions.
