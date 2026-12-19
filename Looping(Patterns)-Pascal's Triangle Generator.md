# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
~~~python
import math

def pascal_triangle(rows):
    """Generate and print Pascal's Triangle with given number of rows."""
    if rows <= 0:
        print("Number of rows must be a positive integer.")
        return

    for n in range(rows):
        # Print leading spaces for triangle shape
        print(" " * (rows - n), end="")

        # Calculate and print each value in the row
        for k in range(n + 1):
            value = math.comb(n, k)  # Direct binomial coefficient
            print(f"{value} ", end="")
        print()  # Newline after each row


def main():
    try:
        # Input number of rows
        rows = int(input("Enter the number of rows for Pascal's Triangle: "))
        pascal_triangle(rows)
    except ValueError:
        print("Invalid input. Please enter an integer.")


if __name__ == "__main__":
    main()
~~~

## Sample Output
<img width="578" height="271" alt="image" src="https://github.com/user-attachments/assets/b7da1120-4000-4dc4-9f49-ef0b37b6529a" />

## Result
a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

