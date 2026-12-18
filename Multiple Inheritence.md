# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```program
class Calculation1:
    def Summation(self, a: float, b: float) -> float:
        return a + b
class Calculation2:
    def Subtraction(self, a: float, b: float) -> float:
        return a - b
class Derived(Calculation1, Calculation2):
    def Division(self, a: float, b: float):
        if b == 0:
            return "Error: Division by zero is not allowed."
        return a / b
if __name__ == "__main__":
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))
    calc = Derived()
    sum_result = calc.Summation(a, b)
    sub_result = calc.Subtraction(a, b)
    div_result = calc.Division(a, b)
    print("\n--- Calculation Results ---")
    print(f"Summation: {sum_result}")
    print(f"Subtraction: {sub_result}")
    print(f"Division: {div_result}")
```
## Output 
<img width="622" height="520" alt="Screenshot 2026-12-18 234234" src="https://github.com/user-attachments/assets/a250fb37-ad82-4a95-868c-3e95d1431150" />

## result
The program successfully demonstrates multiple inheritance in Python: Derived inherits from both Calculation1 and Calculation2, reuses Summation() and Subtraction(), defines Division() (with a zero-division guard), and displays all three results accurately.
