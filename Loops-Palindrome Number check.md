## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
~~~python
# Palindrome Number Check using Loops

def is_palindrome_number(num):
    """
    Checks if the given integer is a palindrome using loops.
    Returns True if palindrome, False otherwise.
    """
    # Handle negative numbers: they are not palindromes
    if num < 0:
        return False

    temp = num  # Copy of the original number
    rev = 0     # Variable to store reversed number

    # Reverse the digits using a while loop
    while temp > 0:
        rev = (10 * rev) + (temp % 10)  # Append last digit to rev
        temp //= 10                     # Remove last digit from temp

    # Compare reversed number with original
    return rev == num


# Main program
try:
    num = int(input("Enter an integer: "))  # Input validation
except ValueError:
    print("Invalid input. Please enter an integer.")
else:
    if is_palindrome_number(num):
        print(f"{num} is a palindrome number.")
    else:
        print(f"{num} is not a palindrome number.")
~~~
## Output
<img width="321" height="230" alt="image" src="https://github.com/user-attachments/assets/e5c5b992-c75b-4cc0-a210-150bac0fa117" />

## Result
 a Python program that checks whether a given number is a **palindrome** using loops.
