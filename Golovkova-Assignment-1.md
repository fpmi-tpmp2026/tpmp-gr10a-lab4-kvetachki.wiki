# Assignment 1 — UML Specification  
Author: Tanya Golovkova  
Group: 10a

This section contains the UML diagrams for the individual assignment based on Task 2 from Laboratory Work №3.

## Contents
- [Use Case Diagram](./Use-Case-Diagram-Golovkova)
- [Activity Diagrams](./Activity-Diagrams-Golovkova)
- [Class Diagrams](./Class-Diagrams-Golovkova)
- [Sequence Diagrams](./Sequence-Diagrams-Golovkova)
- [Component Diagram](./Component-Diagram-Golovkova)

---

# Task Description (from Laboratory Work №3, Task 2)

## Exercise 2.3  
The domain object for this assignment is **Product**, which includes the following attributes:

- id  
- name  
- quantity  
- net price  
- gross price  
- manufacturing date (year, month, day)  
- manufacturer name  
- manufacturer phone number  
- manufacturer address (postcode, country, region, district, city, street, house, office)

At least 10 products from different manufacturers and categories must be added.

---

## Exercise 2.4  
The following SQL queries must be implemented:

- Select all products with net price greater than 10 BYN.  
- Add additional columns using `ALTER`, including `shop_id` (integer).  
- Create table `shops` (id, shop_name, shop_city) and insert shop data.  
- Display all products in the format: product id, name, price.  
- Count products with price ≥ 5 BYN.  
- Calculate the total value of products manufactured in 2022.  
- Find maximum and minimum net price.  
- Use `INNER JOIN` to display full information about products and shops for the “Santa” chain.
