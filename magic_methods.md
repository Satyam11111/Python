## 1️⃣ What are magic (dunder) methods in Python?

**Answer:**
Magic methods are special methods in Python with double underscores (like `__init__`, `__str__`) that allow custom objects to define behavior for built-in operations such as printing, comparison, arithmetic, iteration, etc.
They are **implicitly invoked by Python**, not called directly in normal usage.

**Example:**

```python
len(obj)  → obj.__len__()
obj + x   → obj.__add__(x)
```

---

## 2️⃣ Difference between `__str__` and `__repr__`?

**Answer:**

* `__str__` is meant for **end users** and should return a readable representation.
* `__repr__` is meant for **developers/debugging** and should return an unambiguous representation that ideally can recreate the object.

If `__str__` is not defined, Python falls back to `__repr__`.

---

## 3️⃣ How does operator overloading work in Python?

**Answer:**
Python supports operator overloading using magic methods.
Each operator maps to a specific dunder method.

**Example:**

```python
a + b  → a.__add__(b)
a == b → a.__eq__(b)
```

This allows custom objects to behave like built-in types.

---

## 4️⃣ How do you make a custom class iterable?

To make a custom class iterable, we implement the **iterator protocol**, which requires:

1. `__iter__()` – returns an iterator object
2. `__next__()` – returns the next value and raises `StopIteration` when done

Once these are implemented, the object can be used in a `for` loop, list comprehensions, and any place where iteration is expected.

---

## ✅ Simple example

```python
class Counter:
    def __init__(self, limit):
        self.limit = limit
        self.current = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.current < self.limit:
            self.current += 1
            return self.current
        raise StopIteration
```

```python
for x in Counter(3):
    print(x)
```

**Output:**

```
1
2
3
```

---

## 🧠 What’s happening internally?

```python
for x in obj:
```

Python does:

1. Calls `obj.__iter__()`
2. Repeatedly calls `__next__()`
3. Stops when `StopIteration` is raised

## ⚠️ Common interview traps

**Q: Is `__next__` always required?**
👉 No. Only when your class itself acts as the iterator.

**Q: What happens if `StopIteration` is not raised?**
👉 Infinite loop.

**Q: Can a class be iterable but not an iterator?**
👉 Yes. If `__iter__` returns a separate iterator object.


---

## 5️⃣ What does `__len__` do? What if it’s not defined?

**Answer:**
`__len__` defines the behavior of the built-in `len()` function for an object.

If `__len__` is not implemented, calling `len(obj)` raises a `TypeError`.

Also, `__len__` must return a **non-negative integer**, otherwise Python raises an error.

---

## 6️⃣ What is the use of the `__call__` magic method?

**Answer:**
`__call__` allows an object to be called like a function.

**Example use cases:**

* Function-like objects
* Callbacks
* Decorator implementations

```python
obj()  # internally calls obj.__call__()
```

---

## 7️⃣ Can magic methods be called directly? Should we?

**Answer:**
Yes, magic methods **can be called directly**, but it is **not recommended**.

Best practice is to use the corresponding built-in operation:

* Use `len(obj)` instead of `obj.__len__()`
* Use `obj + x` instead of `obj.__add__(x)`

This keeps code readable and Pythonic.

---

## 8️⃣ How are magic methods used in context managers?

**Answer:**
Context managers use:

* `__enter__()` → executed at the start of `with`
* `__exit__()` → executed at the end, even if an exception occurs

They are mainly used for **resource management** like files, locks, and database connections.

---

## 9️⃣ Which magic methods are used for object comparison?

**Answer:**
Comparison operators are implemented using:

* `__eq__` → `==`
* `__lt__` → `<`
* `__le__` → `<=`
* `__gt__` → `>`
* `__ge__` → `>=`

For sorting, Python primarily relies on `__lt__`.

---

## 🔟 How does Python use magic methods internally?

**Answer:**
Python’s data model relies heavily on magic methods to implement built-in behavior.

Examples:

* `len()` → `__len__`
* `print()` → `__str__`
* `for` loop → `__iter__` / `__next__`
* `with` → `__enter__` / `__exit__`

This design allows **custom objects to integrate seamlessly** with Python syntax.

---

## ⭐ One-line closer (use this confidently)

> “Magic methods allow custom objects to participate naturally in Python’s syntax by mapping language operations to class behavior.”

