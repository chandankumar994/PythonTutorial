# Complete Beginner → Advanced Python Tutorial — step-by-step, example-packed, practice exercises

Below is a single, structured self-study course that takes an absolute beginner all the way through advanced Python topics. Each major section has a short explanation, runnable code examples, and practice exercises. Read linearly or jump to the sections you need.

A quick factual note: as of **Sep 27, 2025** the latest stable Python series is in the 3.13/3.14 area (3.14 had release candidates in Sept 2025). If you want the absolute newest release you can check python.org downloads. ([Python.org][1])

---

## Table of contents (click to jump mentally)

1. # Introduction & Environment Setup
2. # Basic Syntax & First Program
3. # Comments & Docstrings
4. # Variables & Data Types
5. # Type Casting & Input/Output
6. # Operators
7. # Strings
8. # Lists, Tuples, Sets, Dictionaries
9. # Control Flow (if / match-case)
10. # Loops
11. # Functions (incl. *args/**kwargs, recursion)
12. # Lambdas & Higher-Order Functions
13. # Modules & Packages
14. # Exception Handling
15. # File Handling (text, binary, CSV, JSON)
16. # Object-Oriented Programming (OOP)
17. # Iterators & Generators
18. # Decorators & Context Managers
19. # Regular Expressions (`re`)
20. # Date & Time (`datetime`)
21. # Virtual Environments & Package Management (`venv`, `pip`)
22. # Database: MySQL CRUD (mysql-connector-python)
23. # APIs: `requests` and JSON handling
24. # NumPy & Pandas Basics (data analysis)
25. # Concurrency: Threads & Processes (basics)
26. # Simple GUI with Tkinter (intro)
27. # Debugging & Logging
28. # Advanced Language Features (type hints, walrus, match-case)
29. # Best Practices & Project Structure
30. # Mini Projects (starter ideas + pointers)
31. # Next steps, resources & cheat sheet

---

# 1. Introduction & Environment Setup

**What is Python?**
Python is a high-level, interpreted programming language. It emphasizes readability, has a huge ecosystem, and is great for beginners and professionals.

**Which Python version?**
Use a modern 3.x (>= 3.10 recommended so you have `match`), but 3.13 is stable as of late-2025 and 3.14 had release candidates in Sept 2025. ([Python.org][1])

### Install Python

* **Windows**: Download the installer from python.org, run it, *check “Add Python to PATH”* during install. ([Python.org][2])
* **macOS**: Use the macOS installer from python.org or use Homebrew: `brew install python` (Homebrew recommended for advanced users).
* **Linux**: Most distros include Python. For newer versions, use your distro packaging (`apt`, `dnf`), or build from source. Example (Ubuntu):

  ```bash
  sudo apt update
  sudo apt install python3 python3-venv python3-pip
  ```

**IDEs & Tools**

* VS Code (lightweight, very popular), PyCharm (full-featured), Jupyter Notebook / JupyterLab for interactive notebooks.
* Install extensions: for VS Code — "Python" (Microsoft), "Pylance" for type-checking, and Jupyter.

---

# 2. Basic Syntax & First Program (Hello World)

**Explanation:** Python runs statements line by line. Files use `.py` extension.

**hello.py**

```python
# hello.py
print("Hello, world!")
```

Run from terminal:

```bash
python hello.py
```

**Exercise:** Create `greet.py` that asks the user for their name and prints `Hello, <name>!`.

---

# 3. Comments (single-line, multi-line, docstrings)

* Single-line: `# comment`
* Multi-line string (often used as block comments or docstrings): `"""..."""`

**Example:**

```python
# This is a comment

def add(a, b):
    """
    add(a, b) -> returns sum of a and b
    This is a docstring.
    """
    return a + b
```

**Exercise:** Write a function `square(n)` with a docstring and test `help(square)` in REPL.

---

# 4. Variables and Data Types

**Main types:** `int`, `float`, `bool`, `str`, `list`, `tuple`, `set`, `dict`, `NoneType`.

**Example:**

```python
x = 10            # int
y = 3.14          # float
is_active = True  # bool
name = "Asha"     # str
```

**Tip:** `type(variable)` shows the type.

**Exercise:** Create variables of each type and print their types.

---

# 5. Type Casting and Input/Output

**Input & output:**

```python
name = input("Your name: ")   # always returns str
age = int(input("Age: "))     # convert to int
print(f"Hi {name}, you are {age} years old.")
```

**Type casting:**

```python
float("3.14")   # -> 3.14
str(100)        # -> "100"
int(3.9)        # -> 3
```

**Exercise:** Read two numbers as input, cast to float, print their sum with 2 decimal places.

---

# 6. Operators (arithmetic, comparison, logical, assignment, bitwise)

* Arithmetic: `+ - * / // % **`
* Comparison: `== != > < >= <=`
* Logical: `and`, `or`, `not`
* Assignment: `=, +=, -=, *=, /=, //=, **=`
* Bitwise: `& | ^ ~ << >>` (advanced)

**Example:**

```python
a, b = 7, 3
print(a // b)  # 2 (floor division)
print(a ** b)  # 343
print(a & b)   # bitwise AND
```

**Exercise:** Implement `is_even(n)` using bitwise operator (hint: `n & 1`).

---

# 7. Strings (methods, formatting, slicing, f-strings)

**Basics & slicing**

```python
s = "Python"
print(s[0], s[-1])     # P, n
print(s[1:4])          # yth
```

**Methods**

```python
s.upper(), s.lower(), s.replace("P", "J"), s.split("t")
```

**f-strings (formatted strings)**

```python
name, age = "Rohit", 28
f"Name: {name}, Age next year: {age + 1}"
```

**Advanced formatting**

```python
value = 3.14159
f"{value:.2f}"  # '3.14'
```

**Exercise:** Given `text = "Hello world"`, produce `"World, Hello"` (capitalized swapped words).

---

# 8. Lists, Tuples, Sets, Dictionaries

**Lists (mutable, ordered)**

```python
lst = [1, 2, 3]
lst.append(4)
lst[0] = 10
```

**Tuples (immutable)**

```python
t = (1, 2)
x, y = t  # unpacking
```

**Sets (unique, unordered)**

```python
s = {1, 2, 2}  # {1,2}
```

**Dictionaries (mapping)**

```python
d = {"name": "Asha", "age": 30}
d["city"] = "Delhi"
```

**Comprehensions**

```python
squares = [x*x for x in range(1, 6)]
even_squares = {x*x for x in range(1, 6) if x % 2 == 0}
names = {p['name']: p['age'] for p in people_list}
```

**Exercise:** Create a list of prime numbers under 50 (use comprehension + helper function).

---

# 9. Control Flow: `if-elif-else` and `match-case`

**If / elif / else**

```python
x = 10
if x < 0:
    print("neg")
elif x == 0:
    print("zero")
else:
    print("pos")
```

**`match` / `case` (Python 3.10+)**

```python
def describe(x):
    match x:
        case 0:
            return "zero"
        case [a, b]:
            return f"list of two: {a}, {b}"
        case {"name": name}:
            return f"dict with name {name}"
        case _:
            return "something else"
```

`match` is structural pattern matching (added 3.10). ([Python documentation][3])

**Exercise:** Use `match` to parse a tuple `(command, value)` where `command` can be `"inc"`/`"dec"` and apply to a number.

---

# 10. Loops: `for`, `while`, nested loops, break/continue/pass

**For loop**

```python
for i in range(5):
    print(i)
```

**While loop**

```python
n = 5
while n > 0:
    print(n)
    n -= 1
```

**Loop controls**

* `break` — exit loop
* `continue` — skip to next iteration
* `pass` — noop placeholder

**Exercise:** Print multiplication table for numbers 1–5 using nested loops.

---

# 11. Functions (syntax, parameters, return, default args, recursion, *args, **kwargs)

**Function syntax**

```python
def greet(name="friend"):
    return f"Hello, {name}"
```

**Positional & keyword args**

```python
def add(a, b=10):
    return a + b

def f(*args, **kwargs):
    print(args, kwargs)
```

**Recursion**

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n-1)
```

**Exercise:** Write a recursive `fibonacci(n)` function and compare with an iterative solution.

---

# 12. Lambda functions and Higher-order functions

**Lambda**

```python
square = lambda x: x*x
```

**Higher-order functions**

```python
nums = [1, 2, 3, 4]
squares = list(map(lambda x: x*x, nums))
evens = list(filter(lambda x: x%2==0, nums))
from functools import reduce
sum_all = reduce(lambda a,b: a+b, nums)
```

**Exercise:** Use `map` and `filter` to get squares of odd numbers from 1–20.

---

# 13. Modules and Packages (standard library & custom modules)

**Create a module `mymath.py`:**

```python
# mymath.py
def add(a,b): return a+b
def mul(a,b): return a*b
```

**Use it**

```python
import mymath
print(mymath.add(2,3))
from mymath import mul
```

**Packages** — folder with `__init__.py`.

**Standard library highlights:** `os`, `sys`, `math`, `random`, `datetime`, `json`, `re`, `itertools`.

**Exercise:** Make a small package `textutils` with functions for `word_count`, `top_n_words`.

---

# 14. Exception Handling (try, except, finally, custom exceptions)

**Example:**

```python
try:
    x = int(input("num: "))
    print(10/x)
except ValueError:
    print("Please enter a number.")
except ZeroDivisionError:
    print("No division by zero.")
finally:
    print("Cleanup or final step.")
```

**Custom exception**

```python
class MyError(Exception):
    pass

raise MyError("oops")
```

**Exercise:** Wrap file reading with exception handling that prints friendly messages.

---

# 15. File Handling (read, write, append, binary files, CSV, JSON)

**Text files**

```python
# write
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("Hello\n")

# read
with open("out.txt", "r", encoding="utf-8") as f:
    data = f.read()
```

**Binary files**

```python
with open("image.png", "rb") as f:
    data = f.read()
```

**CSV**

```python
import csv
with open("data.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```

**JSON**

```python
import json
obj = {"name": "Asha"}
with open("data.json", "w") as f:
    json.dump(obj, f)

with open("data.json") as f:
    data = json.load(f)
```

**Exercise:** Write a program to read a CSV of users and create a JSON file mapping emails to names.

---

# 16. Object-Oriented Programming (Classes, Objects, Inheritance, Polymorphism)

**Simple class**

```python
class Person:
    def __init__(self, name, age):
        self.name = name     # public
        self._age = age      # protected hint
    def greet(self):
        print(f"Hi, I'm {self.name}")

class Student(Person):    # inheritance
    def __init__(self, name, age, sid):
        super().__init__(name, age)
        self.sid = sid
```

**Encapsulation & properties**

```python
class Bank:
    def __init__(self):
        self.__balance = 0   # private
    @property
    def balance(self):
        return self.__balance
    def deposit(self, amt):
        self.__balance += amt
```

**Polymorphism example**

```python
def describe(obj):
    obj.greet()   # works for any object with greet()
```

**Exercise:** Build a `Shape` base class and `Rectangle`, `Circle` subclasses with `area()` implemented.

---

# 17. Iterators and Generators

**Iterator protocol**

```python
it = iter([1,2,3])
next(it)  # 1
```

**Generator (lazy values)**

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i
        i += 1
```

**Exercise:** Implement generator `primes()` that yields prime numbers (Sieve or trial division).

---

# 18. Decorators and Context Managers (with statement)

**Decorator example**

```python
import time
def timer(func):
    def wrapper(*args, **kwargs):
        t0 = time.time()
        result = func(*args, **kwargs)
        print("Elapsed", time.time()-t0)
        return result
    return wrapper

@timer
def compute():
    sum(range(1000000))
```

**Context manager (with)**

```python
from contextlib import contextmanager

@contextmanager
def open_read(path):
    f = open(path)
    try:
        yield f
    finally:
        f.close()

with open_read("out.txt") as f:
    print(f.read())
```

**Exercise:** Write a decorator `memoize` for caching function results.

---

# 19. Regular Expressions (`re` module)

**Basics**

```python
import re
m = re.search(r"(\w+)@(\w+)\.(\w+)", "contact me at a@b.com")
if m:
    print(m.groups())
```

**Exercise:** Validate email address format and extract domain using `re`.

---

# 20. Date & Time Handling (`datetime`)

```python
from datetime import datetime, date, timedelta
now = datetime.now()
today = date.today()
tomorrow = today + timedelta(days=1)
print(now.isoformat())
```

**Exercise:** Parse `2025-09-27 14:30` into `datetime`, add 90 minutes, print ISO string.

---

# 21. Virtual Environments and Package Management (`pip`, `venv`, `requirements.txt`)

**Create venv**

```bash
python -m venv venv
# Activate:
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

pip install --upgrade pip
pip install requests numpy pandas
pip freeze > requirements.txt
# reinstall: pip install -r requirements.txt
```

**Exercise:** Create a venv, install `requests`, and save `requirements.txt`.

---

# 22. Database Connection with MySQL (CRUD operations with `mysql-connector-python`)

Install driver:

```bash
pip install mysql-connector-python
```

(Connector/Python official package, use PyPI package `mysql-connector-python`.) ([PyPI][4])

**Simple CRUD example**

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost", user="youruser", password="pwd", database="testdb"
)
cur = conn.cursor()

# Create table
cur.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
)
""")
conn.commit()

# Insert
cur.execute("INSERT INTO users (name,email) VALUES (%s,%s)", ("Asha","a@x.com"))
conn.commit()

# Read
cur.execute("SELECT id,name,email FROM users")
for r in cur.fetchall():
    print(r)

# Update
cur.execute("UPDATE users SET email=%s WHERE name=%s", ("a_new@x.com","Asha"))
conn.commit()

# Delete
cur.execute("DELETE FROM users WHERE name=%s", ("Asha",))
conn.commit()

cur.close()
conn.close()
```

**Exercise:** Build a simple CLI app that adds and lists contacts stored in MySQL.

---

# 23. Python and APIs (`requests`, JSON handling)

Install: `pip install requests`

**GET request example**

```python
import requests
resp = requests.get("https://api.github.com/repos/psf/requests")
data = resp.json()
print(data["description"])
```

**POST example**

```python
payload = {"name":"Asha"}
r = requests.post("https://httpbin.org/post", json=payload)
print(r.json())
```

**Exercise:** Use `requests` to get weather data from a public API and print temperature (you'll need an API key for many services).

---

# 24. Python with Pandas and NumPy basics

Install: `pip install numpy pandas`

**NumPy arrays**

```python
import numpy as np
a = np.array([1,2,3])
print(a * 2)          # vectorized operations
```

**Pandas DataFrame**

```python
import pandas as pd
df = pd.DataFrame({"name":["A","B"], "age":[24,30]})
print(df.describe())
print(df[df.age > 25])
```

**Exercise:** Load CSV into pandas, compute mean of numeric columns, and save filtered results to CSV.

---

# 25. Multithreading and Multiprocessing basics

**Threading (I/O-bound)**

```python
import threading, time

def worker(n):
    print("Start", n)
    time.sleep(1)
    print("Done", n)

threads = [threading.Thread(target=worker, args=(i,)) for i in range(5)]
for t in threads: t.start()
for t in threads: t.join()
```

**Multiprocessing (CPU-bound)**

```python
from multiprocessing import Pool

def f(x): return x*x

with Pool(4) as p:
    print(p.map(f, range(10)))
```

**Exercise:** Use threads to download multiple URLs concurrently (I/O-heavy).

---

# 26. Basic GUI with Tkinter (optional intro)

```python
import tkinter as tk

root = tk.Tk()
root.title("Simple App")
lbl = tk.Label(root, text="Hello Tkinter")
lbl.pack()
btn = tk.Button(root, text="Quit", command=root.destroy)
btn.pack()
root.mainloop()
```

**Exercise:** Make a small to-do GUI that adds tasks to a listbox.

---

# 27. Debugging and Logging in Python

**Logging**

```python
import logging
logging.basicConfig(level=logging.INFO, format="%(levelname)s:%(message)s")
logging.info("App started")
```

**Debugging tips**

* Use `print()` for quick checks.
* Use VS Code / PyCharm debuggers (breakpoints, step over).
* Use `pdb` for console debugging: `import pdb; pdb.set_trace()`.

**Exercise:** Add logging to one of your scripts and show logs in both console and file.

---

# 28. Advanced Features (type hints, walrus operator, f-strings advanced, match-case)

**Type hints**

```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```

Use `mypy` or VS Code to lint types.

**Walrus operator (`:=`)** — assignment expressions added in Python 3.8 (PEP 572). It allows assignment inside expressions. ([Python Enhancement Proposals (PEPs)][5])

```python
if (n := len(some_list)) > 10:
    print(n)
```

**Advanced f-strings**

```python
value = 10/3
f"{value:.3f}"  # 3 decimal places
```

**Exercise:** Annotate function signatures with types and run `mypy` (install `pip install mypy`).

---

# 29. Best Practices and Project Structure

**Project layout (simple)**

```
myproject/
  README.md
  requirements.txt
  src/
    __init__.py
    main.py
    utils.py
  tests/
    test_utils.py
```

**Best practices**

* Use virtual envs.
* Use `requirements.txt` or `pyproject.toml`.
* Write small functions; single responsibility.
* Add unit tests (pytest).
* Use linters (`flake8`, `pylint`) and formatters (`black`).
* Keep secrets out of repo (use env vars).

**Exercise:** Scaffold a sample project with a `README.md`, `venv`, `requirements.txt`, and a small module and test.

---

# 30. Mini Projects (starter code & hints)

Short starters and what you’ll learn:

1. **Calculator (CLI)** — functions, REPL loop, exception handling.
2. **To-Do List (file-backed or SQLite)** — file handling or DB CRUD.
3. **File Organizer** — OS module, regex for file type, move files into folders.
4. **Simple CRUD App (MySQL/SQLite)** — forms CLI, mysql-connector or `sqlite3`.
5. **API Fetcher** — requests + JSON + data display (console or Tkinter).
6. **Data Analysis** — load CSV with Pandas, compute insights, plot (matplotlib).
7. **Web Scraper** — `requests` + `bs4` (BeautifulSoup). Respect `robots.txt`.

**Exercise:** Pick one and create an MVP in 2–4 hours. Use version control (git).

---

# 31. Next steps, resources & cheat sheet

**Learn more**

* Official Python docs and what's new pages (pattern matching: PEP 634). ([Python documentation][3])
* Real Python articles for deep dives (practical examples).
* PyPI for packages.

**Cheat sheet (short):**

* Run: `python file.py`
* REPL: run `python` or `python -i file.py`
* Create venv: `python -m venv .venv`
* Install: `pip install packagename`
* Freeze: `pip freeze > requirements.txt`

---

## Quick curated examples you can copy-paste

**Hello & factorial**

```python
# hello_factorial.py
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)

if __name__ == "__main__":
    n = int(input("n: "))
    print(f"factorial({n}) = {factorial(n)}")
```

**Small Flask-like idea (if you explore web later)**

```bash
pip install flask
```

```python
from flask import Flask
app = Flask(__name__)
@app.route("/")
def index():
    return "Hello from Flask!"
if __name__ == "__main__":
    app.run(debug=True)
```

---

## Final tips

* **Practice daily**: small focused tasks beat long random sessions.
* **Read code**: look at open source projects of interest.
* **Ask targeted questions**: when stuck, show code + error — you'll get faster help.

---

If you want, I can:

* Convert this into a printable PDF or a multi-file course with numbered lessons and solutions.
* Generate a 10-week study plan (daily tasks) based on this tutorial.
* Provide starter files for any mini project (e.g., full to-do app skeleton with README, `requirements.txt`, and sample code).

Which follow-up would you like right now? (I can start one immediately.)

[1]: https://www.python.org/downloads/?utm_source=chatgpt.com "Download Python"
[2]: https://www.python.org/downloads/windows/?utm_source=chatgpt.com "Python Releases for Windows"
[3]: https://docs.python.org/3/whatsnew/3.10.html?utm_source=chatgpt.com "What's New In Python 3.10"
[4]: https://pypi.org/project/mysql-connector-python/?utm_source=chatgpt.com "mysql-connector-python"
[5]: https://peps.python.org/pep-0572/?utm_source=chatgpt.com "PEP 572 – Assignment Expressions"
