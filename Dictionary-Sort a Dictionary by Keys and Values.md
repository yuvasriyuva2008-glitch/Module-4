# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'b': 2, 'c': 1, 'a': 3}

key_sort = dict(sorted(d.items()))
value_sort = dict(sorted(d.items(), key=lambda x: x[1]))

print("Sorted by keys:", key_sort)
print("Sorted by values:", value_sort)
```

## Sample Output
```
Sorted by keys: {'a': 3, 'b': 2, 'c': 1}
Sorted by values: {'c': 1, 'b': 2, 'a': 3}
```
## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.

