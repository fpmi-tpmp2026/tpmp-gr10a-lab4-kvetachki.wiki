# Database Design – Flower Greenhouse System (8 Tables)

## Overview

This database design supports the **Flower Greenhouse System** (Variant 8). It stores all necessary data for flower catalog, compositions, customer orders, order summaries, users, and price policies. The design follows a **normalized relational model** with appropriate foreign key constraints.

<img width="840" height="665" alt="Greenhouse-2026-04-16_00-37" src="https://github.com/user-attachments/assets/8204caf4-db4f-4c48-bdc6-d1898d6cdeb1" />

---

## List of Tables

| # | Table | Description |
|---|-------|-------------|
| 1 | `USERS` | System users (administrators, managers) |
| 2 | `CUSTOMERS` | Customers who place orders |
| 3 | `FLOWERS` | Flower catalog (name, variety, price) |
| 4 | `COMPOSITIONS` | Flower compositions (bouquets, arrangements) |
| 5 | `COMPOSITION_ITEMS` | Junction table linking compositions to flowers with quantities |
| 6 | `ORDERS` | Customer orders (references composition, customer) |
| 7 | `ORDER_SUMMARIES` | Final calculated prices per order |
| 8 | `PRICE_POLICY` | Configuration table for urgency surcharges |

---

## Table Structures

### 1. USERS

Stores system user accounts for authentication and role management.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique user identifier |
| `login` | VARCHAR(50) | NOT NULL | User login name |
| `password_hash` | VARCHAR(128) | NOT NULL | Hashed password |
| `role` | VARCHAR(20) | NOT NULL | User role (ADMIN, MANAGER) |
| `created_at` | DATETIME | NOT NULL | Account creation timestamp |

---

### 2. CUSTOMERS

Stores customer information (people who place orders).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique customer identifier |
| `name` | VARCHAR(100) | NOT NULL | Customer full name |
| `phone` | VARCHAR(20) | NOT NULL | Contact phone number |
| `email` | VARCHAR(100) | NOT NULL | Email address |
| `created_at` | DATETIME | NOT NULL | Registration date |

---

### 3. FLOWERS

Stores the flower catalog with pricing information.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique flower identifier |
| `name` | VARCHAR(100) | NOT NULL | Flower name (e.g., "Rose") |
| `variety` | VARCHAR(100) | NOT NULL | Flower variety (e.g., "Red") |
| `unit_price` | DECIMAL(10,2) | NOT NULL | Price per single flower |
| `created_at` | DATETIME | NOT NULL | When the flower was added |

---

### 4. COMPOSITIONS

Stores flower compositions (bouquets or arrangements).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique composition identifier |
| `name` | VARCHAR(100) | NOT NULL | Composition name |
| `description` | TEXT | NOT NULL | Detailed description |
| `created_at` | DATETIME | NOT NULL | Creation timestamp |

---

### 5. COMPOSITION_ITEMS

Junction table that defines which flowers (and in what quantity) compose each composition.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY | Unique item identifier |
| `composition_id` | INTEGER | NOT NULL, FOREIGN KEY → `COMPOSITIONS(id)` | References the composition |
| `flower_id` | INTEGER | NOT NULL, FOREIGN KEY → `FLOWERS(id)` | References the flower |
| `quantity` | INTEGER | NOT NULL | Number of flowers of this type in the composition |

**Foreign Keys:**
- `composition_id` → `COMPOSITIONS(id)`
- `flower_id` → `FLOWERS(id)`

---

### 6. ORDERS

Stores customer orders.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique order identifier |
| `customer_id` | INTEGER | NOT NULL, FOREIGN KEY → `CUSTOMERS(id)` | Customer who placed the order |
| `composition_id` | INTEGER | NOT NULL, FOREIGN KEY → `COMPOSITIONS(id)` | Ordered composition |
| `quantity` | INTEGER | NOT NULL | Number of compositions ordered |
| `urgency` | VARCHAR(10) | NOT NULL | Urgency level (normal, 1day, 2days) |
| `order_date` | DATE | NOT NULL | Date the order was placed |
| `delivery_date` | DATE | NOT NULL | Requested delivery date |
| `total_price` | DECIMAL(10,2) | NOT NULL | Final price (base + surcharge) |
| `created_at` | DATE | NOT NULL | Record creation date |

**Foreign Keys:**
- `customer_id` → `CUSTOMERS(id)`
- `composition_id` → `COMPOSITIONS(id)`

---

### 7. ORDER_SUMMARIES

Stores calculated summaries for each order (final price after all calculations).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique summary identifier |
| `order_id` | INTEGER | NOT NULL, FOREIGN KEY → `ORDERS(id)` | Referenced order |
| `final_price` | DECIMAL(10,2) | NOT NULL | Final calculated price |
| `calculated_at` | DATETIME | NOT NULL | When the calculation was performed |

**Foreign Keys:**
- `order_id` → `ORDERS(id)`

---

### 8. PRICE_POLICY

Configuration table for urgency-based surcharge rules.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique policy identifier |
| `urgency_type` | VARCHAR(10) | NOT NULL | Urgency type (normal, 1day, 2days) |
| `surcharge_percent` | DECIMAL(5,2) | NOT NULL | Percentage surcharge (0, 15, 25) |
| `description` | VARCHAR(255) | NOT NULL | Human-readable description |
| `updated_at` | DATETIME | NOT NULL | Last update timestamp |

---
## Foreign Key Relationships Summary

| Constraint Name | From Table | From Column | To Table | To Column |
|----------------|------------|-------------|----------|-----------|
| `COMPOSITION_ITEMS_COMPOSITIONS` | COMPOSITION_ITEMS | composition_id | COMPOSITIONS | id |
| `COMPOSITION_ITEMS_FLOWERS` | COMPOSITION_ITEMS | flower_id | FLOWERS | id |
| `ORDERS_CUSTOMERS` | ORDERS | customer_id | CUSTOMERS | id |
| `ORDERS_COMPOSITIONS` | ORDERS | composition_id | COMPOSITIONS | id |
| `ORDER_SUMMARIES_ORDERS` | ORDER_SUMMARIES | order_id | ORDERS | id |

---

## Data Types Used

| Data Type | Used For |
|-----------|----------|
| `INTEGER` | Primary keys, foreign keys, quantities, IDs |
| `VARCHAR(n)` | Names, login, role, urgency type, phone, email, password hash, description |
| `DECIMAL(p,s)` | Prices (unit_price, total_price, final_price, surcharge_percent) |
| `DATE` | Order date, delivery date, created_at (for ORDERS) |
| `DATETIME` | Timestamps for creation and updates |
| `TEXT` | Long descriptions |

