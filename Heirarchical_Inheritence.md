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

<img width="433" height="691" alt="Screenshot 2026-12-19 211933" src="https://github.com/user-attachments/assets/6ff204ff-4cba-41dc-9c44-5474c29e282c" />






<img width="488" height="592" alt="Screenshot 2026-12-19 211950" src="https://github.com/user-attachments/assets/bb29c5a9-0150-4a29-8b0c-ab8ef49ff400" />








<img width="503" height="365" alt="Screenshot 2026-12-19 212000" src="https://github.com/user-attachments/assets/76ba8079-cfd3-4527-8286-9c0a8e2f0f6f" />

## Sample Output
<img width="320" height="537" alt="Screenshot 2026-12-19 212114" src="https://github.com/user-attachments/assets/901279d3-7e29-4bff-8ef7-98e77fe749cd" />

### Result

A Python program was written using hierarchical inheritance with Details as the base class (name, age, getName(), getAge()) and Employee (employee_id, department, getEmployeeDetails()) and Patient (patient_id, disease, getPatientDetails()) as derived classes to input and display records for both.
