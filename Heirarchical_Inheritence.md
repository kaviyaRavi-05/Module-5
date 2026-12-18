# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```program
class Details:
    def __init__(self, name: str = "", age: int = 0, contact: str = ""):
        self.name = name
        self.age = age
        self.contact = contact

    def getDetails(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))
        self.contact = input("Enter Contact Number: ")

    def displayDetails(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Contact: {self.contact}")


class Employee(Details):
    def __init__(
        self,
        name: str = "",
        age: int = 0,
        contact: str = "",
        emp_id: str = "",
        department: str = "",
        salary: float = 0.0,
    ):
        super().__init__(name, age, contact)
        self.emp_id = emp_id
        self.department = department
        self.salary = salary

    def getEmployeeDetails(self):
        print("\n--- Enter Employee Details ---")
        self.getDetails()
        self.emp_id = input("Enter Employee ID: ")
        self.department = input("Enter Department: ")
        self.salary = float(input("Enter Salary: "))

    def displayEmployeeDetails(self):
        print("\n--- Employee Details ---")
        self.displayDetails()
        print(f"Employee ID: {self.emp_id}")
        print(f"Department: {self.department}")
        print(f"Salary: {self.salary:.2f}")


class Patient(Details):
    def __init__(
        self,
        name: str = "",
        age: int = 0,
        contact: str = "",
        patient_id: str = "",
        illness: str = "",
        doctor: str = "",
    ):
        super().__init__(name, age, contact)
        self.patient_id = patient_id
        self.illness = illness
        self.doctor = doctor

    def getPatientDetails(self):
        print("\n--- Enter Patient Details ---")
        self.getDetails()
        self.patient_id = input("Enter Patient ID: ")
        self.illness = input("Enter Illness / Diagnosis: ")
        self.doctor = input("Enter Assigned Doctor: ")

    def displayPatientDetails(self):
        print("\n--- Patient Details ---")
        self.displayDetails()
        print(f"Patient ID: {self.patient_id}")
        print(f"Illness: {self.illness}")
        print(f"Assigned Doctor: {self.doctor}")


if __name__ == "__main__":
    emp = Employee()
    emp.getEmployeeDetails()

    patient = Patient()
    patient.getPatientDetails()

    emp.displayEmployeeDetails()
    patient.displayPatientDetails()
```
## Sample Output
<img width="405" height="546" alt="Screenshot 2026-12-18 233645" src="https://github.com/user-attachments/assets/d11caec3-f080-4213-b577-4703e71fc6d3" />

<img width="286" height="197" alt="Screenshot 2026-12-18 233658" src="https://github.com/user-attachments/assets/3c4400cf-2b94-4b46-b664-d87f5c5f1f05" />

## result
The program successfully demonstrates hierarchical inheritance in Python: Employee and Patient inherit common attributes and methods from Details, accept role-specific input via getEmployeeDetails() and getPatientDetails(), and display the formatted records accurately.

