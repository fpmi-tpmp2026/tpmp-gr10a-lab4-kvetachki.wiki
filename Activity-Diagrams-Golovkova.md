# Activity Diagrams

Below are two activity diagrams used in the system:  
1) **User Login**  
2) **CRUD Operations for Products**

Each diagram includes a short description and a placeholder where the diagram image can be inserted.

---

## 1. Activity Diagram — User Login

### Description
This activity diagram represents the authentication workflow.  
It shows how the **User** interacts with the **System** during login, including input validation, login lookup, and password verification.

### Key Points
- The User enters credentials and sends them to the System.
- The System performs:
  - format validation,
  - login existence check,
  - password verification.
- Any failed check leads to an immediate error message.
- Only valid credentials result in a successful login.

### Diagram
<img width="812" height="762" alt="Диаграмма без названия-Activity diagram shapes drawio-2" src="https://github.com/user-attachments/assets/821348cb-7e26-49da-8e01-ad1f60b9325a" />

---

## 2. Activity Diagram — CRUD Operations for Products

### Description
This activity diagram illustrates how the **Manager** interacts with the **System** to perform CRUD operations on product records.

### Key Points
- The Manager selects one of the CRUD actions.
- The System executes the corresponding SQL command:
  - **Create** → INSERT  
  - **Read** → SELECT  
  - **Update** → UPDATE  
  - **Delete** → DELETE
- Each branch represents a complete operation flow.

### Diagram

<img width="797" height="622" alt="Диаграмма без названия-Activity diagram shapes drawio" src="https://github.com/user-attachments/assets/066ab223-3eec-4c92-abbe-9fd738cd9375" />


---

