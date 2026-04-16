# Component Diagram

The component diagram provides a high‑level view of the system’s physical structure.  
It shows how the project is organized into source code modules, services, repositories, data models, external libraries, and database files.  
This diagram complements the class and sequence diagrams by illustrating how the implementation is physically structured and how components depend on each other.

---

## Purpose of the Component Diagram

The component diagram describes:

- Source code files (`.c`, `.h`)
- Service components (business logic)
- Repository components (database access)
- Data models (structs corresponding to SQLite tables)
- External libraries (SQLite3)
- Physical database files (`product.db`, `shop.db`)
- Build artifacts (object files, executable)
- Documentation (Wiki, UML diagrams, lab report)

It helps understand how the system is built, how modules interact, and how data flows through the architecture.

---

## Main Components

### 1. Application Layer
- **Application (main.c)**  
  Entry point of the program.  
  Invokes ProductService and ShopService to perform operations.

### 2. Service Layer
- **ProductService (product_service.c)**  
  Implements business logic for product operations.  
  Uses ProductRepository and ShopService for joined queries.

- **ShopService (shop_service.c)**  
  Implements business logic for shop operations.  
  Uses ShopRepository.

### 3. Repository Layer
Repositories communicate directly with SQLite through SQL queries.

- **ProductRepository (product_repository.c)**  
  CRUD operations for products.  
  Reads/writes to `product.db`.

- **ShopRepository (shop_repository.c)**  
  CRUD operations for shops.  
  Reads/writes to `shop.db`.

### 4. Data Models
Structs that correspond exactly to SQLite tables.

- **Product Model (product.h)**  
  Matches table in `product.db`.

- **Shop Model (shop.h)**  
  Matches table in `shop.db`.

### 5. External Library
- **SQLite3 Library**  
  Provides the database engine.  
  Used by both repositories to execute SQL queries.

### 6. Database Files
- **product.db** — stores product records  
- **shop.db** — stores shop records  

Both are physical components of the system.

### 7. Documentation
- GitHub Wiki  
- UML diagrams  
- Lab report  

---

## Component Relationships

- The **Application** calls **ProductService** and **ShopService**.
- Services depend on their respective repositories.
- Repositories depend on the **SQLite3 library**.
- SQLite3 reads/writes to **product.db** and **shop.db**.
- Data models are shared between services and repositories.
- Documentation describes all components.

---

## Diagram
<img width="501" height="576" alt="Снимок экрана 2026-04-16 в 15 06 37" src="https://github.com/user-attachments/assets/b515d46e-5ddf-4814-8361-6d7a09264caf" />


---

## Summary

The component diagram provides a structural overview of the system, showing how:

- business logic (services),
- data access (repositories),
- data models (structs),
- external libraries (SQLite),
- and physical database files (`product.db`, `shop.db`)

work together to form the complete application.  
It is essential for understanding the modular architecture and for maintaining or extending the project.
