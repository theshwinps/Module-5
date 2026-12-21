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
class Details:

def getName(self, name):

    self.name = name

def getAge(self, age):

    self.age = age
class Employee(Details):

def getEmployeeDetails(self, name, age, employee_id, department):

    self.getName(name)
    
    self.getAge(age)
    
    self.employee_id = employee_id
    
    self.department = department

def displayEmployee(self):

    print("\n--- Employee Details ---")
    
    print("Name:", self.name)
    
    print("Age:", self.age)
    
    print("Employee ID:", self.employee_id)
    
    print("Department:", self.department)
class Patient(Details):

def getPatientDetails(self, name, age, patient_id, disease):

    self.getName(name)
    
    self.getAge(age)
    
    self.patient_id = patient_id
    
    self.disease = disease

def displayPatient(self):

    print("\n--- Patient Details ---")
    
    print("Name:", self.name)
    
    print("Age:", self.age)
    
    print("Patient ID:", self.patient_id)
    
    print("Disease:", self.disease)

    
## Sample Output
<img width="357" height="565" alt="749482680-8dd49523-fae4-46ab-a061-f1c0e65abcfb" src="https://github.com/user-attachments/assets/f30f869d-ff18-44c9-8c71-9d03fa3802fb" />

