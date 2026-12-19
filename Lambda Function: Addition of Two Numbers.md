# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
~~~python
# Python program to define a lambda function that takes two arguments
# and returns their sum

# Step 1: Get two integer inputs from the user with validation
try:
    a = int(input("Enter the first integer: "))
    b = int(input("Enter the second integer: "))
except ValueError:
    print("Invalid input! Please enter integers only.")
    exit(1)  # Exit the program if input is invalid

# Step 2: Define the lambda function
sum_lambda = lambda x, y: x + y  # Anonymous function to add two numbers

# Step 3: Call the lambda function and print the result
result = sum_lambda(a, b)
print(f"The sum of {a} and {b} is: {result}")
~~~

## Output
<img width="442" height="272" alt="image" src="https://github.com/user-attachments/assets/3a4230ac-d37c-4002-b9d7-16eb66924ebf" />

## Result
a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.
