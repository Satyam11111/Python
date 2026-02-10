## 🧠 Object-Oriented Programming (OOPS) in Python

**OOPS** is a programming paradigm based on the concept of **objects**, which bundle **data (attributes)** and **behavior (methods)** together.

Python is a **fully object-oriented language** — everything in Python is an object.

---

## 🔹 Core OOPS Concepts in Python

---

## 1️⃣ Class & Object

### Class

A class is a **blueprint** for creating objects.

```python
class User:
    def __init__(self, name):
        self.name = name
```

### Object

An object is an **instance** of a class.

```python
u = User("Satyam")
```

📌 `self` refers to the current object.

---

## 2️⃣ Encapsulation

**Encapsulation** means **binding data and methods together** and restricting direct access to some variables.

### Access Modifiers (Python-style)

| Type      | Convention               |
| --------- | ------------------------ |
| Public    | `name`                   |
| Protected | `_name`                  |
| Private   | `__name` (name mangling) |

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance
```

📌 Python uses **conventions**, not strict access control.

---

## 3️⃣ Inheritance

**Inheritance** allows a class to **reuse and extend** another class.

```python
class Animal:
    def speak(self):
        print("Animal sound")

class Dog(Animal):
    def speak(self):
        print("Bark")
```

### Types of inheritance supported:

* Single
* Multiple
* Multilevel
* Hierarchical

Python supports **multiple inheritance** using MRO.

## 🔁 What is MRO (Method Resolution Order)?

**Answer:**
MRO is the **order in which Python searches for methods** in a class hierarchy, especially when **multiple inheritance** is involved.

Python uses the **C3 linearization algorithm** to ensure:

* A consistent order
* No duplicate method calls
* Proper handling of the diamond problem

You can check it using:

```python
ClassName.mro()
```

---

## ✅ Simple Example

```python
class A:
    def show(self):
        print("A")

class B(A):
    def show(self):
        print("B")

class C(A):
    def show(self):
        print("C")

class D(B, C):
    pass

d = D()
d.show()
```

### Output:

```
B
```

### MRO:

```python
print(D.mro())
```

```
[D, B, C, A, object]
```

Python finds `show()` in **B first**, so it stops there.

---

## 🎯 One-liner for interview

> “MRO defines the order in which Python looks for methods in a class hierarchy and is especially important in multiple inheritance.”


---

## 4️⃣ Polymorphism

**Polymorphism** means **same interface, different behavior**.

### Method overriding

```python
class Bird:
    def fly(self):
        print("Flying")

class Penguin(Bird):
    def fly(self):
        print("Cannot fly")
```

### Duck typing

```python
def move(obj):
    obj.fly()
```

📌 Python follows **duck typing**: *“If it quacks like a duck…”*

---

## 5️⃣ Abstraction

**Abstraction** means exposing only essential details and hiding implementation.

### Using Abstract Base Classes (ABC)

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
```

```python
class Square(Shape):
    def area(self):
        return 4
```

📌 You **cannot instantiate** an abstract class.

---

## 6️⃣ Constructor in Python

### `__init__`

Used to initialize object state.

```python
class User:
    def __init__(self, name, age=0):
        self.name = name
        self.age = age
```

📌 Python does **not support constructor overloading** traditionally.

---

## 7️⃣ Magic (Dunder) Methods in OOPS

Special methods that define object behavior.

| Method     | Purpose               |
| ---------- | --------------------- |
| `__init__` | Initialization        |
| `__str__`  | String representation |
| `__repr__` | Debug representation  |
| `__eq__`   | Equality              |
| `__len__`  | Length                |
| `__add__`  | Operator overloading  |

```python
def __str__(self):
    return self.name
```

## 8️⃣ Method Types in Python

Python supports **three types of methods** inside a class.

---

## 1️⃣ Instance Method

```python
def show(self):
    pass
```

### What it is:

* Works on **object (instance) data**
* Takes `self` as the first parameter

### Used for:

* Accessing or modifying instance variables

### Example:

```python
obj.show()
```

---

## 2️⃣ Class Method

```python
@classmethod
def create(cls):
    return cls()
```

### What it is:

* Works on **class-level data**
* Takes `cls` as the first parameter
* Bound to the class, not the object

### Used for:

* **Factory methods**
* Alternative constructors

### Example:

```python
ClassName.create()
```

---

## 3️⃣ Static Method

```python
@staticmethod
def utility():
    pass
```

### What it is:

* **No `self`, no `cls`**
* Just a function inside a class namespace

### Used for:

* Utility/helper functions
* Logic related to the class but not dependent on class or object state

---

## ⭐ Quick Interview Comparison

| Method Type | First Param | Access      |
| ----------- | ----------- | ----------- |
| Instance    | `self`      | Object data |
| Class       | `cls`       | Class data  |
| Static      | None        | Neither   


---

## 9️⃣ `__new__` vs `__init__` (Important Interview Topic)

| `__new__`        | `__init__`         |
| ---------------- | ------------------ |
| Creates object   | Initializes object |
| Called first     | Called after       |
| Returns instance | Returns nothing    |

---

## 🔟 Composition vs Inheritance

### Composition (preferred)

```python
class Engine:
    pass

class Car:
    def __init__(self):
        self.engine = Engine()
```

📌 “Has-a” relationship
More flexible than inheritance.

---

## 🎯 OOPS Interview One-Liners

* Python supports **all OOPS principles**
* Everything in Python is an object
* Encapsulation in Python is convention-based
* Python supports multiple inheritance
* Duck typing enables runtime polymorphism

