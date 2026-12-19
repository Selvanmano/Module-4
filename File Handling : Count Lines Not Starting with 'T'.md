# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
# Step 1: Open the file story.txt in read mode
with open("story.txt", "r") as file:
    # Step 2: Initialize a counter count to zero
    count = 0

    # Step 3: Iterate through each line of the file
    for line in file:
        # Check if the first character of the line is not 'T'
        if not line.startswith('T'):
            count += 1

# Step 4: Print the count value
print("Number of lines not starting with 'T':", count)
```
## Output
```
The sun rises in the east.
A bird is flying in the sky.
Today is a bright day.
Python is easy to learn.
```
## Result
Thus, the Python program to count the number of lines in story.txt that do not start with 'T' was successfully executed and verified.
