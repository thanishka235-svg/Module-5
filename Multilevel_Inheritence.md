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
<img width="567" height="555" alt="Screenshot 2026-12-19 212427" src="https://github.com/user-attachments/assets/80b9e9ce-6e6d-4b9f-b38f-b7c05e962361" />


<img width="661" height="632" alt="Screenshot 2026-12-19 212455" src="https://github.com/user-attachments/assets/4ecad434-e4c6-4996-b286-0c643d0bc3c9" />


## Sample Output

<img width="281" height="352" alt="Screenshot 2026-12-19 212508" src="https://github.com/user-attachments/assets/dd9b896b-4ef1-440f-9356-3aa84d44d1a4" />

### Result 

A Python program was written using multilevel inheritance where Employee inherits from Person and Manager inherits from Employee, allowing a Manager object to access attributes and methods across all three levels.

