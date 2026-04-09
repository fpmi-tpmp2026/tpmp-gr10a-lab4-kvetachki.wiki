# Use Case Diagram

## Description of the Use Case Diagram

The Use Case Diagram describes how different actors interact with the **“Products and Shops Database”** system.  
It illustrates:

- the functions provided by the system;
- which roles (User, Manager, Customer, System) access these functions;
- mandatory sub‑scenarios (`include`);
- extending scenarios (`extend`);
- the structure of CRUD operations and analytical queries.

This diagram represents the high‑level functional requirements of the system.

---

<img src="https://github.com/user-attachments/assets/6e3572fc-bbb5-47a5-8f1e-91245d9a9d6b" alt="use-case">

# Use Case Scenario  
## Use Case: View Product List

This scenario follows the structure from *Exercise 3.3. Writing Use Case Descriptions*.


## Brief Description
This use case describes how the user retrieves the list of products stored in the system, including related analytical queries.


## Scope
The system as a “black box”.


## Level
Subfunction (“fish level”).


# Main Flow of Events

1. **User** selects the “View Product List” function.  
2. **System** initiates the subflow “Read Product Data”.  
3. **System** retrieves product data from the database.  
4. **System** displays the product list to the user.

*(The last step represents successful completion of the main flow.)*


# Subflows

### 2A. Read Product Data
1. **System** sends a query to the database to retrieve product information.  
2. **System** includes the following subqueries:  
   - *Products with price > 10 BYN* — include  
   - *Display MIN/MAX price* — include  
   - *Count products manufactured in 2022* — include  
3. **System** returns the collected data to the main flow.


# Alternative Flows

### 2B. Data Retrieval Error
1. **System** detects that product data is unavailable or corrupted.  
2. **System** notifies the user about the error.  
3. The use case ends unsuccessfully.


## Preconditions
None.

## Postconditions

### Success Guarantees
If the use case completes successfully, the system displays a correct and complete list of products.

### Minimal Guarantees
In all cases, the system guarantees that:

- no incorrect or corrupted data will be displayed;  
- access to product viewing will not be granted if data cannot be retrieved;  
- stored data will not be modified.
