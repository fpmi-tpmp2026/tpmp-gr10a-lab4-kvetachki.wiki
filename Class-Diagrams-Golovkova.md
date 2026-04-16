# Диаграмма классов (Class Diagram)

Диаграмма классов отражает архитектуру системы **«Управление товарами и магазинами»**, реализованной на языке **C** с использованием **SQLite**.  
Система построена по принципам трёхслойной архитектуры:

- **Слой сущностей (Entity Layer)** — структуры C, соответствующие таблицам SQLite  
- **Слой репозиториев (Repository Layer)** — доступ к данным и SQL‑операции  
- **Слой сервисов (Service Layer)** — бизнес‑логика и аналитические функции  

Диаграмма показывает структуру данных, связи между сущностями, а также взаимодействие между слоями приложения.

---

# Слой сущностей (Entity Layer)

## Структура Product

Структура `Product` представляет строку таблицы `products` в SQLite.

### Поля структуры:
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

### Соответствующая схема SQLite:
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

> Структура полностью соответствует таблице в базе данных.

---

## Структура Shop

Структура `Shop` представляет строку таблицы `shops`.

### Поля структуры:
- int id  
- char shopName[100]  
- char shopCity[50]  

> Один магазин может содержать множество товаров (отношение 1 → N).

---

# Слой репозиториев (Repository Layer)

Репозитории инкапсулируют SQL‑операции и обеспечивают доступ к данным.  
Каждый репозиторий работает со своей сущностью и возвращает массив структур.

---

## ProductRepository

Отвечает за операции с таблицей `products`.

### Основные функции:
- insert(Product* p)  
- update(int id, Product* data)  
- delete(int id)  
- selectAll(int* count)  
- selectByShop(int shopId, int* count)  
- selectNetPriceAbove(double value, int* count)  
- selectManufacturedIn(int year, int* count)  

### Возвращаемые данные:
- массив структур `Product*`

---

## ShopRepository

Отвечает за операции с таблицей `shops`.

### Основные функции:
- insert(Shop* s)  
- update(int id, Shop* data)  
- delete(int id)  
- selectAll(int* count)  
- selectByCity(const char* city, int* count)  

### Возвращаемые данные:
- массив структур `Shop*`

---

# Слой сервисов (Service Layer)

Сервисы реализуют бизнес‑логику и используют репозитории для доступа к данным.  
Они объединяют данные, выполняют проверки и аналитические операции.

---

## ProductService

Реализует расширенные операции над товарами, включая аналитику и объединение данных.

### Основные функции:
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

### Поддерживаемые аналитические запросы:
- товары с ценой > 10 BYN  
- минимальная и максимальная цена  
- количество товаров по году  
- суммарная стоимость товаров по году  
- INNER JOIN с таблицей магазинов  

---

## ShopService

Реализует операции над магазинами.

### Основные функции:
- addShop(Shop* s)  
- updateShop(int id, Shop* data)  
- deleteShop(int id)  
- getShops(int* count)  

---

# Отношения между компонентами

- **Product 0..* → 1 Shop**  
  Один магазин может содержать множество товаров.

- **ProductService → ProductRepository**  
  Сервис использует репозиторий для операций с товарами.

- **ProductService → ShopRepository**  
  Используется для JOIN‑запросов и получения данных о магазинах.

- **ShopService → ShopRepository**  
  Сервис магазинов работает только со своим репозиторием.

- **Репозитории → Сущности**  
  Репозитории создают и возвращают структуры `Product` и `Shop`.

---

# Диаграмма классов

<img width="951" height="1132" alt="579037627-f205926d-84d6-44a5-a9ce-d6f559c08828" src="https://github.com/user-attachments/assets/6024923d-9bfd-43ce-94c0-05f4d26cba93" />


---

# Итог

Диаграмма классов демонстрирует:

- структуру данных (сущности Product и Shop);  
- архитектуру модулей (репозитории и сервисы);  
- связи между слоями;  
- реализацию CRUD‑операций и аналитических функций;  
- соответствие структур данным SQLite.
