# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
~~~python
# Function to compute modulo of two numbers
def result(a, b):
    """
    Returns the modulo of a and b using the % operator.
    Handles division by zero gracefully.
    """
    try:
        return a % b
    except ZeroDivisionError:
        print("Error: Division by zero is not allowed.")
        return None

# Main program
if __name__ == "__main__":
    try:
        # Get two integer inputs from the user
        a = int(input("Enter the first integer: "))
        b = int(input("Enter the second integer: "))

        # Call the result function
        mod_value = result(a, b)

        # Display the result if valid
        if mod_value is not None:
            print(f"The modulo of {a} % {b} is: {mod_value}")

    except ValueError:
        print("Invalid input. Please enter integers only.")
~~~

## Output
<img width="405" height="220" alt="image" src="https://github.com/user-attachments/assets/291c5841-82c0-4bbd-82df-261935a6a105" />

## Result
a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.
