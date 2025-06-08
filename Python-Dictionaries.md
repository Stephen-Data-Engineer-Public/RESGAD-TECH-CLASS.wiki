# Dictionaries

## Overview
A **dictionary** stores a collection of key-value pairs, where key and value are Python **objects**—this includes strings, numbers, lists, dictionaries, and more (since nearly everything in Python is an object). In other programming languages they're referred to as associative arrays or hashes. Represented as `dictionary = {key1:value, key2:values, .......}`. 
> Quick explanation what we mean by associative arrays and hashes: Associative arrays or hashes rely on hashable keys, It means the key has a fixed identity, meaning its value (the key itself) is immutable and has a stable hash code—an internal identifier under the hood used to quickly locate the associated value in the dictionary. This allows efficient lookups, even if the value itself is not hashable.
```python
key = (1, 2, 3)   # a tuple (hashable)
print(hash(key))


key = [1, 2, 3]   # a list (unhashable)
print(hash(key))  # Raises TypeError
```
What this means is that, you can use a tuple as a key in a dictionary, but you cannot use a list as a key.


---

## Dictionary Usage
Dictionaries are used to store and retrieve data efficiently using unique keys.

---

## How Are Dictionaries Used?
- Lookups by key
- Counting and aggregating
- Representing structured data
- Data transformation

---

## Different Ways of Creating Dictionaries
- Using curly braces: `{"a": 1, "b": 2}`
- Using `dict()`: `dict(a=1, b=2)`
- Dictionary comprehension: `{k: v for k, v in iterable}`

---

## Operations You Can Perform on Dictionaries
- `get()`, `keys()`, `values()`, `items()`
- Adding, updating, deleting
- Iteration and comprehension
- Nesting and merging
