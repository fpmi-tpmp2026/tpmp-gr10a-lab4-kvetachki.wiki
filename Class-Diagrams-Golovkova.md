# Class Diagram 

## Overview
This Class Diagram represents the architecture of the **Products and Shops Management System** implemented in **C** with **SQLite**.  
The system follows a three‑layer architecture:

- **Entity Layer** — C structs mapped to SQLite tables  
- **Repository Layer** — SQL data access  
- **Service Layer** — business logic  

---

## Entities (C Structs)

### Product (struct)

Represents a row in the SQLite table `products`.

**SQLite schema:**
```
id INTEGER PRIMARY KEY,
name TEXT NOT NULL,
quantity INTEGER,
price_netto REAL,
price_brutto REAL,
manufacture_date TEXT,
manufacturer TEXT,
phone TEXT,
postcode TEXT,
country TEXT,
region TEXT,
district TEXT,
city TEXT,
street TEXT,
house TEXT,
office TEXT,
shopId INTEGER
```

**UML fields:**
- int id  
- char name[100]  
- int quantity  
- double price_netto  
- double price_brutto  
- char manufacture_date[11]  
- char manufacturer[100]  
- char phone[30]  
- char postcode[20]  
- char country[50]  
- char region[50]  
- char district[50]  
- char city[50]  
- char street[50]  
- char house[10]  
- char office[10]  
- int shopId  

> Struct corresponds exactly to SQLite table.

---

### Shop (struct)

Represents a row in the SQLite table `shops`.

**Fields:**
- int id  
- char shopName[100]  
- char shopCity[50]  

> One shop may contain many products.

---

## Repository Layer (Data Access)

### ProductRepository (module)

Functions:
- insert(Product* p)  
- update(int id, Product* data)  
- delete(int id)  
- selectAll(int* count)  
- selectByShop(int shopId, int* count)  
- selectNetPriceAbove(double value, int* count)  
- selectManufacturedIn(int year, int* count)  

Returns → Product*

---

### ShopRepository (module)

Functions:
- insert(Shop* s)  
- update(int id, Shop* data)  
- delete(int id)  
- selectAll(int* count)  
- selectByCity(const char* city, int* count)  

Returns → Shop*

---

## Service Layer (Business Logic)

### ProductService (module)

Implements analytical queries:
- price > 10 BYN  
- MIN/MAX  
- COUNT by year  
- SUM by year  
- INNER JOIN with shops  

Functions:
- addProduct(Product* p)  
- updateProduct(int id, Product* data)  
- deleteProduct(int id)  
- getProducts(int* count)  
- getProductsNetPriceAbove(double value, int* count)  
- countProductsNetPriceGE(double value)  
- sumProductsManufacturedIn(int year)  
- getMinPrice()  
- getMaxPrice()  
- getProductsWithShops(const char* shopName, int* count)  

---

### ShopService (module)

Functions:
- addShop(Shop* s)  
- updateShop(int id, Shop* data)  
- deleteShop(int id)  
- getShops(int* count)  

---

## Relationships

- Product 0..* → 1 Shop  
- ProductService → ProductRepository  
- ProductService → ShopRepository  
- ShopService → ShopRepository  
- Repositories → Entities  

---

## Diagram
<img width="951" height="1132" alt="Диаграмма классов  drawio" src="https://github.com/user-attachments/assets/f205926d-84d6-44a5-a9ce-d6f559c08828" />

