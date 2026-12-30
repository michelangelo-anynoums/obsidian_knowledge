# 🧩 Module, Package, Library & Framework

> Four concepts that help organize and build software.

## 1. 📦 Module

A **module** is a single file containing reusable code (functions, classes, variables).

```python
# calculator.py

def add(a, b):
    return a + b
```

Use it in another file:

```python
import calculator

print(calculator.add(2, 3))
```

**Think:** One file = one module.

---

## 2. 📚 Package

A **package** is a collection of related modules organized into a directory.

```text
my_app/
│
├── __init__.py
├── calculator.py
├── validator.py
└── formatter.py
```

Import a module:

```python
from my_app import calculator

calculator.add(2, 3)
```

**Think:** Multiple modules = one package.

---

## 3. 🛠️ Library

A **library** is a collection of reusable code that you can import and use in your own program.

You decide when and how to use it.

Example: `requests` (Python)

```python
import requests

response = requests.get("https://example.com")

print(response.status_code)
```

Other examples:

- `NumPy` → Numerical calculations.
- `Pandas` → Data manipulation.
- `Matplotlib` → Data visualization.

**Think:** You call the library. It helps you do things.

---

## 4. 🏗️ Framework

A **framework** provides a structure and rules for building an application.

Unlike a library, the framework usually controls the application's flow and calls your code when needed.

Example: `Flask` (Python)

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello, World!"

app.run()
```

Other examples:

- `Django` → Web development.
- `FastAPI` → APIs.
- `React` → User interfaces.

**Think:** You build inside the framework. It provides the structure.

---

## ⚡ Quick Comparison

|Concept|What is it?|
|---|---|
|📦 Module|A single code file|
|📚 Package|A collection of modules|
|🛠️ Library|Reusable code you call|
|🏗️ Framework|A structure that controls your application|

## 🧠 The Most Important Difference

**Library vs Framework**

```text
LIBRARY:
Your code ──────► Library
                 (You call it)

FRAMEWORK:
Framework ──────► Your code
                  (It calls you)
```

This is often called **Inversion of Control (IoC)**.

---

💡 **Remember:**

- Module = File
- Package = Folder of modules
- Library = Tools you use
- Framework = Structure you build with
