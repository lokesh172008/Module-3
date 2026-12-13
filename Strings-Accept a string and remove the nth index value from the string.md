# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
def remove(s):
    n = int(input("Enter index to remove: "))
    a = ""
    
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    
    return a

s = input("Enter a string: ")
print("Modified string:", remove(s))
```

## Output
<img width="636" height="344" alt="740211565-1d491f67-c63d-4e92-a831-1cdd6c0aa721" src="https://github.com/user-attachments/assets/39a28e5f-a76e-4e13-845f-7e36a7e26e01" />


## Result
The Python program to remove the character at a specified index from a string was executed successfully and the output was verified.
