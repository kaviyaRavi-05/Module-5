# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
class Parent:
    def __init__(self, name: str):
        self.name = name

    def getName(self) -> str:
        return self.name


class Child(Parent):
    def __init__(self, name: str, age: int):
        super().__init__(name)
        self.age = age

    def getAge(self) -> int:
        return self.age


class Grandchild(Child):
    def __init__(self, name: str, age: int, location: str):
        super().__init__(name, age)
        self.location = location

    def getLocation(self) -> str:
        return self.location


if __name__ == "__main__":
```program
    name = input("Enter Name: ")
    age = int(input("Enter Age: "))
    location = input("Enter Location: ")
    person = Grandchild(name, age, location)
    print("\n--- Person Details ---")
    print(f"Name: {person.getName()}")
    print(f"Age: {person.getAge()}")
    print(f"Location: {person.getLocation()}")
```

## Sample Output
<img width="623" height="523" alt="Screenshot 2026-12-18 233948" src="https://github.com/user-attachments/assets/1f2f1689-5fd2-4231-a9f0-25cf617c7aec" />

## result
The program successfully implements multilevel inheritance in Python (Parent → Child → Grandchild), initializes inherited and new attributes using super(), accepts user input, and displays all details using getName(), getAge(), and getLocation()
