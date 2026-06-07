<p align="center">
  <a href="https://pythonbeginner.help">
    <img src="https://pythonbeginner.help/brand/logo-horizontal.png" alt="Python Beginner Help" width="440">
  </a>
</p>

# Python Cheatsheet 🐍

> A one-page quick reference for Python basics. Each section links to a full beginner tutorial on **[pythonbeginner.help](https://pythonbeginner.help)**.

Bookmark this page. When you need the *why* behind a snippet, follow the **Learn more →** link.

## Contents

- [Variables & Types](#variables--types)
- [Strings](#strings)
- [Numbers & Math](#numbers--math)
- [Lists](#lists)
- [Tuples & Sets](#tuples--sets)
- [Dictionaries](#dictionaries)
- [Conditionals](#conditionals)
- [Loops](#loops)
- [Functions](#functions)
- [Files](#files)
- [Errors](#errors)

## Variables & Types

```python
name = "Ada"        # str
age = 36            # int
height = 1.7        # float
is_admin = True     # bool
nothing = None      # NoneType

type(age)           # <class 'int'>
int("42")           # 42   (string -> int)
str(42)             # "42"
```

**Learn more →** [Variables](https://pythonbeginner.help/learn/python-variables-explained-for-beginners/) · [Data Types](https://pythonbeginner.help/learn/python-data-types-overview/)

## Strings

```python
s = "hello world"
len(s)              # 11
s.upper()           # "HELLO WORLD"
s.title()           # "Hello World"
s.replace("o","0")  # "hell0 w0rld"
s.split()           # ["hello", "world"]
"world" in s        # True
s[0]                # "h"      (indexing)
s[0:5]              # "hello"  (slicing)
f"{name} is {age}"  # f-string formatting
```

**Learn more →** [Strings](https://pythonbeginner.help/learn/python-strings-explained-basics-and-examples/) · [Check for a substring](https://pythonbeginner.help/how-to/how-to-check-if-a-string-contains-a-substring-in-python/)

## Numbers & Math

```python
7 + 2   # 9      7 - 2   # 5
7 * 2   # 14     7 / 2   # 3.5  (float)
7 // 2  # 3      (floor division)
7 % 2   # 1      (remainder)
2 ** 8  # 256    (power)
abs(-5) # 5      round(3.14159, 2)  # 3.14
```

**Learn more →** [Numbers](https://pythonbeginner.help/learn/python-numbers-explained-int-float-complex/) · [`abs()`](https://pythonbeginner.help/reference/python-abs-function-explained/)

## Lists

```python
nums = [3, 1, 2]
nums.append(4)      # [3, 1, 2, 4]
nums.insert(0, 9)   # [9, 3, 1, 2, 4]
nums.pop()          # removes & returns last
nums.sort()         # sorts in place (returns None!)
sorted(nums)        # returns a new sorted list
len(nums)           # length
nums[0], nums[-1]   # first, last
nums[1:3]           # slice
[x * 2 for x in nums]   # list comprehension
```

**Learn more →** [Lists](https://pythonbeginner.help/learn/python-lists-explained-beginner-guide/) · [Add an item](https://pythonbeginner.help/how-to/how-to-add-an-item-to-a-list-in-python/)

## Tuples & Sets

```python
point = (3, 4)      # tuple: immutable
x, y = point        # unpacking

unique = {1, 2, 2, 3}   # set -> {1, 2, 3}
unique.add(4)
2 in unique             # True
```

**Learn more →** [Tuples](https://pythonbeginner.help/learn/python-tuples-explained/) · [Sets](https://pythonbeginner.help/learn/python-sets-explained/) · [Which to use](https://pythonbeginner.help/learn/when-to-use-lists-vs-tuples-vs-sets-vs-dictionaries/)

## Dictionaries

```python
user = {"name": "Ada", "age": 36}
user["name"]            # "Ada"
user.get("email")       # None (no crash)
user.get("email", "-")  # default value
user["email"] = "a@b.c" # add / update
"age" in user           # True
for k, v in user.items():
    print(k, v)
```

**Learn more →** [Dictionaries](https://pythonbeginner.help/learn/python-dictionaries-explained/) · [`dict.get()`](https://pythonbeginner.help/reference/python-dictionary-get-method/) · [Check if a key exists](https://pythonbeginner.help/how-to/how-to-check-if-a-key-exists-in-a-dictionary-in-python/)

## Conditionals

```python
if age >= 18:
    print("adult")
elif age >= 13:
    print("teen")
else:
    print("child")

label = "even" if n % 2 == 0 else "odd"   # ternary
```

**Learn more →** [if / elif / else](https://pythonbeginner.help/learn/python-if-else-and-elif-explained/)

## Loops

```python
for i in range(5):          # 0,1,2,3,4
    print(i)

for item in ["a", "b"]:
    print(item)

for i, item in enumerate(["a", "b"]):
    print(i, item)          # 0 a / 1 b

n = 3
while n > 0:
    print(n)
    n -= 1

# break / continue control the loop
```

**Learn more →** [for loops](https://pythonbeginner.help/learn/python-for-loops-explained/) · [while loops](https://pythonbeginner.help/learn/python-while-loops-explained/) · [`enumerate()`](https://pythonbeginner.help/reference/python-enumerate-function-explained/)

## Functions

```python
def greet(name, greeting="Hi"):
    return f"{greeting}, {name}!"

greet("Ada")              # "Hi, Ada!"
greet("Ada", "Hello")     # "Hello, Ada!"
greet(name="Ada")         # keyword argument

square = lambda x: x * x  # lambda (anonymous)
```

**Learn more →** [Functions](https://pythonbeginner.help/learn/python-functions-explained/) · [Default & keyword args](https://pythonbeginner.help/learn/default-and-keyword-arguments-explained/)

## Files

```python
with open("data.txt") as f:       # read
    text = f.read()

with open("out.txt", "w") as f:   # write (overwrite)
    f.write("hello")

with open("log.txt", "a") as f:   # append
    f.write("line\n")
```

**Learn more →** [File handling](https://pythonbeginner.help/learn/python-file-handling-basics-read-and-write/) · [Append to a file](https://pythonbeginner.help/how-to/how-to-append-to-a-file-in-python/) · [Check if a file exists](https://pythonbeginner.help/how-to/how-to-check-if-a-file-exists-in-python/)

## Errors

```python
try:
    value = int(user_input)
except ValueError:
    print("Not a number")
else:
    print("Got", value)
finally:
    print("Done")
```

**Learn more →** [try / except](https://pythonbeginner.help/learn/using-try-except-else-and-finally-in-python/) · [Common errors & fixes](https://github.com/python-beginner-help/python-error-fixes)

---

📚 Full tutorials: **[pythonbeginner.help](https://pythonbeginner.help)** · 🏋️ Practice: [python-beginner-exercises](https://github.com/python-beginner-help/python-beginner-exercises)

Released under [CC0 1.0](LICENSE) by **pythonbeginner.help**.
