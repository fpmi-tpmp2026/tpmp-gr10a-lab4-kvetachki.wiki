# Sequence Diagrams – Hospital Management System

This document describes two UML sequence diagrams for the Hospital Management System:

1. **LoginToSystem** – Authentication flow
2. **AddPatientTransaction** – Add patient with transaction management

Both diagrams follow **UML 2.5** notation and show the interaction between actors, boundary classes, control classes, entity classes, and external systems.

---

## 1. Sequence Diagram – LoginToSystem (Authentication)

### 1.1 Overview

<img width="801" height="632" alt="seq`fin drawio" src="https://github.com/user-attachments/assets/0d9276a0-9a2a-42ae-8394-a3750f07aae3" />

This diagram models the **user authentication process**. A medical staff member enters their login and password. The system validates the credentials and either displays the main menu (on success) or shows an error message (on failure).

### 1.2 Lifelines

| Lifeline | Type | Description |
|----------|------|-------------|
| `Hospital employee` | Actor | Medical staff member trying to log in |
| `if : LoginForm` | Boundary | Login form interface |
| `c : LoginController` | Control | Authentication controller |
| `cu : User` | Entity | User data storage |

### 1.3 Activation Boxes

| Lifeline | Description |
|----------|-------------|
| `Hospital employee` | Active during credential entry |
| `if : LoginForm` | Active while handling login form |
| `c : LoginController` | Active during authentication logic |
| `cu : User` | Active during user data lookup |

### 1.4 Messages

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 1 | `Hospital employee` | `if : LoginForm` | Synchronous | `login(login, password)` – User submits credentials |
| 2 | `if : LoginForm` | `c : LoginController` | Synchronous | `authenticate(login, password)` – Forward credentials to controller |
| 3 | `c : LoginController` | `cu : User` | Synchronous | `findUser(login)` – Look up user by login |
| 4 | `cu : User` | `c : LoginController` | Return (dashed) | `userData` – Return user data if found |
| 5 | `c : LoginController` | `cu : User` | Synchronous | `validatePassword(password, hash)` – Validate password against stored hash |
| 6 | `cu : User` | `c : LoginController` | Return (dashed) | `isValid` – Return validation result (true/false) |

### 1.5 Alternative Fragment (`alt`)

The `alt` fragment handles two possible outcomes after password validation.

#### Condition `[isValid == true]` (Success Path)

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 7a | `c : LoginController` | `cu : User` | Synchronous | `getUserType(login)` – Retrieve user type (DOCTOR/NURSE/ADMIN) |
| 7b | `cu : User` | `c : LoginController` | Return (dashed) | `userType` – Return user type |
| 7c | `c : LoginController` | `if : LoginForm` | Synchronous | `showMainMenu(userType)` – Display main menu based on user type |
| 8 | `if : LoginForm` | `Hospital employee` | Synchronous | `displayResult()` – Show result to user |

#### Condition `[else]` (Failure Path)

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 7d | `c : LoginController` | `if : LoginForm` | Synchronous | `showError("Invalid credentials")` – Show error message |
| 8 | `if : LoginForm` | `Hospital employee` | Synchronous | `displayResult()` – Show error to user |

### 1.6 Summary Table – All Messages

| # | From | To | Type | Stereotype | Description |
|---|------|----|------|------------|-------------|
| 1 | `Hospital employee` | `if : LoginForm` | Sync | – | Submit credentials |
| 2 | `if : LoginForm` | `c : LoginController` | Sync | – | Forward for authentication |
| 3 | `c : LoginController` | `cu : User` | Sync | – | Find user by login |
| 4 | `cu : User` | `c : LoginController` | Return | dashed | Return user data |
| 5 | `c : LoginController` | `cu : User` | Sync | – | Validate password |
| 6 | `cu : User` | `c : LoginController` | Return | dashed | Return validation result |
| 7a | `c : LoginController` | `cu : User` | Sync | – | Get user type (success) |
| 7b | `cu : User` | `c : LoginController` | Return | dashed | Return user type |
| 7c | `c : LoginController` | `if : LoginForm` | Sync | – | Show main menu |
| 7d | `c : LoginController` | `if : LoginForm` | Sync | – | Show error (failure) |
| 8 | `if : LoginForm` | `Hospital employee` | Sync | – | Display result to user |

---

## 2. Sequence Diagram – AddPatientTransaction

### 2.1 Overview

<img width="1341" height="1151" alt="s2f drawio" src="https://github.com/user-attachments/assets/b487e342-545c-43c9-8530-ca0a8689b7f3" />

This diagram models the **add patient with transaction** use case. A medical staff member enters patient data. The system begins a database transaction, checks if the patient already exists, inserts the patient if not, commits the transaction, and optionally sends data to an external accounting system.

### 2.2 Lifelines

| Lifeline | Type | Description |
|----------|------|-------------|
| `Hospital employee` | Actor | Medical staff member adding a patient |
| `: PatienForm` | Boundary | Patient data entry form |
| `: PatientController` | Control | Controller handling patient operations |
| `: DataAccess` | Entity | Data access layer (DAO) |
| `: Database` | Entity | Database engine |
| `: Patient` | Entity | Patient entity (created during execution) |
| `: AccountingSystem` | External | External accounting system |

### 2.3 Activation Boxes

| Lifeline | Description |
|----------|-------------|
| `Hospital employee`  | Active during data entry |
| `: PatienForm` | Active while handling form |
| `: PatientController`  | Active during business logic |
| `: DataAccess`  | Active during database operations |
| `: Database`  | Active while executing SQL |
| `: Patient`  | Active after creation |
| `: AccountingSystem` | Active during external communication |

### 2.4 Messages – Main Flow

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 1 | `Hospital employee` | `: PatienForm` | Synchronous | `addPatient()` – User selects add patient operation |
| 2 | `: PatienForm` | `Hospital employee` | Synchronous | `enterPatientData()` – Form requests patient data |
| R2 | `Hospital employee` | `: PatienForm` | Return (dashed) | `patientData` – User returns entered data |
| 3 | `: PatienForm` | `: PatientController` | Synchronous | `addPatient(patientData)` – Forward data to controller |
| 4 | `: PatientController` | `: DataAccess` | Synchronous | `beginTransaction()` – Start database transaction |
| 4a | `: DataAccess` | `: Database` | Synchronous | `BEGIN TRANSACTION` – Execute SQL command |
| R4a | `: Database` | `: DataAccess` | Return (dashed) | `ok` – Transaction started |
| 5 | `: PatientController` | `: DataAccess` | Synchronous | `findPatient(medicalCardNumber)` – Check if patient exists |
| 5a | `: DataAccess` | `: Database` | Synchronous | `SELECT ...` – Query database |
| R5a | `: Database` | `: DataAccess` | Return (dashed) | `patientExists` – Return existence status |
| R5 | `: DataAccess` | `: PatientController` | Return (dashed) | `exists` – Forward existence status |

### 2.5 Alternative Fragment (`alt`) – Patient Existence Check

#### Condition `[patient does NOT exist]` (Create Path)

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 6a | `: PatientController` | `: DataAccess` | Synchronous | `insertPatient(patientData)` – Insert patient record |
| 6b | `: DataAccess` | `: Database` | Synchronous | `INSERT INTO patients ...` – Execute insert |
| R6b | `: Database` | `: DataAccess` | Return (dashed) | `patientId` – Return new patient ID |
| R6a | `: DataAccess` | `: PatientController` | Return (dashed) | `newPatientId` – Forward new ID |
| 7 | `: PatientController` | `: Patient` | Creation Message | `new(patientData)` – Create new Patient object |

#### Condition `[patient exists]` (Error Path)

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 6c | `: PatientController` | `: PatienForm` | Synchronous | `showError("Patient already exists")` – Show error |

### 2.6 Loop Fragment – Medical Record Fields

| Condition | `[for each medical record field]` |
|-----------|-----------------------------------|

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 8 | `: PatientController` | `: Patient` | Synchronous | `addMedicalRecord(fieldData)` – Add each field to patient |
| R8 | `: Patient` | `: PatientController` | Return (dashed) | `ok` – Confirmation |

### 2.7 Commit Transaction

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 9 | `: PatientController` | `: DataAccess` | Synchronous | `commitTransaction()` – Commit transaction |
| 9a | `: DataAccess` | `: Database` | Synchronous | `COMMIT` – Execute commit |

### 2.8 Optional Fragment (`opt`) – External System

| Condition | `[transaction successful]` |
|-----------|---------------------------|

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 10 | `: PatientController` | `: AccountingSystem` | Synchronous | `sendPatientData(json)` – Send JSON data to accounting system |
| R10 | `: AccountingSystem` | `: PatientController` | Return (dashed) | `ack` – Acknowledgment |

### 2.9 Result Display

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 11 | `: PatientController` | `: PatienForm` | Synchronous | `showSuccess()` – Show success message on form |
| 12 | `: PatienForm` | `Hospital employee` | Synchronous | `displayResult()` – Display result to user |

### 2.10 Reference Fragment (`ref`)

| Fragment | Location | Description |
|----------|----------|-------------|
| `ref` → `ConvertToJSON` | Inside `opt` fragment | Sub-diagram that converts patient data to JSON format before sending to accounting system |

### 2.11 Summary Table – All Messages (AddPatientTransaction)

| # | From | To | Type | Description |
|---|------|----|------|-------------|
| 1 | `Hospital employee` | `: PatienForm` | Sync | Select add patient |
| 2 | `: PatienForm` | `Hospital employee` | Sync | Request patient data |
| R2 | `Hospital employee` | `: PatienForm` | Return | Return patient data |
| 3 | `: PatienForm` | `: PatientController` | Sync | Forward patient data |
| 4 | `: PatientController` | `: DataAccess` | Sync | Begin transaction |
| 4a | `: DataAccess` | `: Database` | Sync | BEGIN TRANSACTION |
| R4a | `: Database` | `: DataAccess` | Return | Transaction started |
| 5 | `: PatientController` | `: DataAccess` | Sync | Find patient |
| 5a | `: DataAccess` | `: Database` | Sync | SELECT query |
| R5a | `: Database` | `: DataAccess` | Return | Patient exists status |
| R5 | `: DataAccess` | `: PatientController` | Return | Exists status |
| 6a | `: PatientController` | `: DataAccess` | Sync | Insert patient |
| 6b | `: DataAccess` | `: Database` | Sync | INSERT query |
| R6b | `: Database` | `: DataAccess` | Return | New patient ID |
| R6a | `: DataAccess` | `: PatientController` | Return | New ID |
| 7 | `: PatientController` | `: Patient` | Creation | Create Patient object |
| 6c | `: PatientController` | `: PatienForm` | Sync | Show error (if exists) |
| 8 | `: PatientController` | `: Patient` | Sync | Add medical record (loop) |
| R8 | `: Patient` | `: PatientController` | Return | OK |
| 9 | `: PatientController` | `: DataAccess` | Sync | Commit transaction |
| 9a | `: DataAccess` | `: Database` | Sync | COMMIT |
| 10 | `: PatientController` | `: AccountingSystem` | Sync | Send JSON data |
| R10 | `: AccountingSystem` | `: PatientController` | Return | Acknowledgment |
| 11 | `: PatientController` | `: PatienForm` | Sync | Show success |
| 12 | `: PatienForm` | `Hospital employee` | Sync | Display result |

---

## 3. UML Notation Used

| Symbol | Name | Meaning |
|--------|------|---------|
| `─────▶` | Synchronous message | Caller waits for response |
| `- - - ▶` | Return message | Asynchronous response (dashed) |
| `◀─────` | Return (alternative) | Response to previous call |
| `[condition]` | Guard | Condition that must be true |
| `alt` | Alternative fragment | Multiple mutually exclusive paths |
| `opt` | Optional fragment | Path executes only if condition is true |
| `loop` | Loop fragment | Repeated execution |
| `ref` | Reference fragment | Reference to another diagram |
| `new()` | Creation message | Creates a new object instance |
| `:Name` | Lifeline | Object instance |
| `□` (activation box) | Execution occurrence | Period when object is active |

---

## 4. Key Findings

### LoginToSystem Diagram
- Uses `alt` fragment for success/failure paths
- Password validation is delegated to the `User` entity
- User type determines which main menu is shown

### AddPatientTransaction Diagram
- Uses **transaction management** (BEGIN / COMMIT)
- Uses `alt` fragment for patient existence check
- Uses `loop` fragment for multiple medical record fields
- Uses `opt` fragment for optional external system notification
- Uses `ref` fragment to reference a JSON conversion sub-diagram
- Uses **creation message** (`new()`) to instantiate a `Patient` object

---
