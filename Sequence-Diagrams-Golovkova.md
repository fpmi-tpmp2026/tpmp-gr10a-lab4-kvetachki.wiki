# Sequence Diagrams

Sequence diagrams describe how system components interact over time to complete a specific use case.  
They extend use‑case diagrams by showing the exact order of messages exchanged between actors and system elements.  
In this project, two sequence diagrams are required:

1. **User Authentication — “Login to the System”**  
2. **CRUD Operations for the Main Entity — “Product”**

Both diagrams are programming‑language‑neutral and illustrate the dynamic behavior of the system.

---

## 1. Sequence Diagram — User Login

### Description
This sequence diagram models the authentication process.  
It shows how the **User**, **AuthService**, and **Database** interact to validate login credentials.

The diagram includes:
- input format validation,
- user existence check,
- password verification,
- error handling for each failure case,
- successful login flow.

### Diagram
<img width="513" height="575" alt="Снимок экрана 2026-04-16 в 14 55 26" src="https://github.com/user-attachments/assets/c538111e-7391-4f6c-9ed9-9adf909bf8c9" />

---

## 2. Sequence Diagram — CRUD Operations for Products

### Description
This sequence diagram models the interaction between the **Manager**, **ProductService**, **ProductRepository**, and the **Database** when performing CRUD operations on products.

The diagram covers four branches:
- **Create** — inserting a new product into the database  
- **Read** — retrieving all products  
- **Update** — modifying an existing product  
- **Delete** — removing a product  

Each branch shows the exact sequence of service and repository calls.

### Diagram
<img width="500" height="656" alt="Снимок экрана 2026-04-16 в 14 55 52" src="https://github.com/user-attachments/assets/a0ea1a14-0bee-4e04-adee-a2675263f167" />


---

## Notes on Interpretation

- **Actors** initiate the interaction (User, Manager).  
- **Services** contain business logic (AuthService, ProductService).  
- **Repositories** communicate directly with the database.  
- **Messages** represent method calls defined in the class diagram.  
- **alt** fragments indicate alternative paths (errors, branching logic).  
- The diagrams follow UML 2.5 notation.

---

## Relationship to Other UML Diagrams

- **Use‑Case Diagrams** define *what* the system must do.  
- **Sequence Diagrams** show *how* each use case is executed step‑by‑step.  
- **Class Diagrams** define *which components* participate in these interactions.  

Together, they provide a complete view of the system’s behavior and structure.


