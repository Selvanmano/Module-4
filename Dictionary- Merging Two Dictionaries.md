## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
# Step 1: Define two dictionaries
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}

# Step 2: Define the merge() function using ** unpacking
def merge(d1, d2):
    return {**d1, **d2}

# Step 3: Call merge() and print the result
merged_dict = merge(dict1, dict2)
print("Merged Dictionary:", merged_dict)
```
## Output
```
Merged Dictionary: {'a': 1, 'b': 3, 'c': 4}
```
## Result
Here are the **Program**, **Output**, and **Result** sections for merging two dictionaries, ready to paste into your Markdown file:

]
