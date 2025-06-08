# Dictionaries

## Overview
A **dictionary** stores a collection of key-value pairs, where key and value are Python **objects**(such as strings, numbers, dictionaries, lists, etc. Almost everything in Python is an object). In other programming languages they're referred to as associative arrays or hashes.
> Quick explanation what we mean by associative arrays and hashes: Associative arrays or hashes rely on hashable keys, it means the key has a fixed identity meaning its value(i.e the key's value) is immutable and has a stable **hash code** (hash code is used under the hood to identify values). This allows the dictionary to quickly locate the associated value, even if the value itself is not hashable.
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
