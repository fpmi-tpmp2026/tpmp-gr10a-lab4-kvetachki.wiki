# Use Case Diagram – Hospital Information System

<img width="894" height="702" alt="use-case-l4 drawio(1)" src="https://github.com/user-attachments/assets/c02c0689-0c12-4de4-8bdf-81778c160774" />

## Diagram Overview

| Element | Description |
|---------|-------------|
| **System Boundary** | `Hospital Information System` |
| **Actor** | `Hospital employee` (healthcare professional) |
| **Use Cases** | 15 functions (insert, select, delete, export, analytics, DDL, join) |
| **Relationships** | Solid lines (associations) between actor and use cases |

## Use Cases

| Category | Use Cases |
|----------|-----------|
| **Insert** | Insert patient (autocommit), Insert patient (transaction), Add 10 patients (with photos) |
| **Select** | Select patient by ID, by last name, by city, by department (=14) |
| **Delete** | Delete patient by ID |
| **Export** | Export patient photo to file |
| **Analytics** | Count patients (department=3), Average weight (height>164), max/min weight |
| **DDL** | ALTER TABLE (add hospital_id), CREATE TABLE hospital |
| **Join** | INNER JOIN (patient + hospital) |

---

## Use Case Description: Add a patient using a transaction

**Actor:** Healthcare professional

### Main Scenario

1. The user opens the patient accounting system.
2. Selects the “2. Insert data (transaction)” function.
3. The system starts a transaction in the database (BEGIN TRANSACTION).
4. The system receives the patient's data (inserted automatically) and prepares it for insertion.
5. The system generates an INSERT SQL query and executes it.
6. If the insertion is successful → COMMIT.
7. If an error occurs → ROLLBACK and a message to the user.
8. The system confirms to the user that the patient has been added.

### Alternative Scenarios

- Some fields are not filled in or there is an error in the database → the transaction is rolled back, the user receives an error message.
- Add a photo of the patient → the system includes it in the transaction.

---