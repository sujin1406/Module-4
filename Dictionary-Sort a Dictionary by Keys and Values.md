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
```python
d = {'b': 'orange', 'a': 'apple', 'c': 'banana'}

sort_keys = dict(sorted(d.items()))
sort_values = dict(sorted(d.items(), key=lambda item: item[1]))

print(sort_keys)
print(sort_values)
```
## Sample Output

<img width="1917" height="1015" alt="M4-3" src="https://github.com/user-attachments/assets/f37fcd72-33e4-4d2f-9360-69296687fade" />

## Result
successfully solved
