# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
text = "google"
reversed_text = text[::-1]

if text == reversed_text:
  print("The string is a palindrome.")
else:
  print("The string is not a palindrome.")
```

## Output
<img width="899" height="136" alt="image" src="https://github.com/user-attachments/assets/4cfb7421-3060-4ada-a20d-26d25b03cf79" />

## Result
The Python program successfully checked whether "google" is a palindrome by comparing it with its sliced reverse ("elgoog") and determined that it is not a palindrome.
