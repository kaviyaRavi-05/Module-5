# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
```program
class Student:
    def __init__(self, name):
        self.a = name
    def show(self):
        print("This is non-parameterized constructor")
        print(f"Welcome, {self.a}!")
student_name = input("Enter student name: ")
student = Student(student_name)
student.show()
```


## Output

<img width="593" height="442" alt="Screenshot 2026-12-18 232237" src="https://github.com/user-attachments/assets/4f43a800-ac0e-4dad-a7bd-1de9cc08647e" />


## Result
The program accepts the student's name from the user, stores it in the instance variable self.a via the Student class constructor (__init__), and calls show() to display the constructor message and personalized welcome string
