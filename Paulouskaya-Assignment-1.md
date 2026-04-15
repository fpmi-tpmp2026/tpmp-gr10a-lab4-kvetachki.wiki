# Assignment 1 — UML Specification  
Author: Karalina Paulouskaya  
Group: 10a

This section contains the UML diagrams for the individual assignment based on Task 2 from Laboratory Work №3.

## Contents
- [Use Case Diagram Paulouskaya](./Use-Case-Diagram-Paulouskaya)
- [Activity Diagrams Paulouskaya](./Activity-Diagrams-Paulouskaya)
- [Class Diagrams Paulouskaya](./Class-Diagrams-Paulouskaya)
- [Sequence Diagrams Paulouskaya](./Sequence-Diagrams-Paulouskaya)
- [Component Diagram Paulouskaya](./Component-Diagram-Paulouskaya)

---

# Task Description (from Laboratory Work №3, Task 2)

## Exercise 2.3  
The domain object for this assignment is **Patient**, which includes the following attributes:

- id  
- last_name  
- first_name
- middle_name
- sex
- nationality
- height
- weight
- birth_date
- phone
- home adress (postal_code, country, region, district, city, street, house, apartment) 
- medical_card_number
- diagnosis
- blood_type
- department

At least 10 patients from different departments must be added.

---

## Exercise 2.4  
The following SQL queries must be implemented:

- display data about patients from department 14.
- using the alter statement, add additional columns, one of which is hospital_id (integer type and contains hospital IDs).
- create a hospital table ```(id, hos_name, hos_description)```.
- output patient data in the form of patient ID, last name, first name, date of birth; diagnosis, department number, hospital name.
- count the number of patients using count if department = 3
- the average weight of patients using average if height > 164 sm.
- the maximum and minimum weight of the patient using max and min.
- using the inner join instruction, output complete patient and hospital information for hospitals with IDs = 1 and 2.