# Sequence Diagrams – Hospital Management System

Two UML sequence diagrams: **LoginToSystem** (authentication) and **AddPatientTransaction** (add patient with transaction).

---

## 1. Sequence Diagram – LoginToSystem (Authentication)

<img width="801" alt="seq login" src="https://github.com/user-attachments/assets/0d9276a0-9a2a-42ae-8394-a3750f07aae3" />

### Lifelines

| Lifeline | Type |
|----------|------|
| `Hospital employee` | Actor |
| `if : LoginForm` | Boundary |
| `c : LoginController` | Control |
| `cu : User` | Entity |

### Messages

| # | From | To | Description |
|---|------|----|-------------|
| 1 | `Hospital employee` | `if : LoginForm` | `login(login, password)` |
| 2 | `if : LoginForm` | `c : LoginController` | `authenticate(login, password)` |
| 3 | `c : LoginController` | `cu : User` | `findUser(login)` |
| 4 | `cu : User` | `c : LoginController` | `userData` (return) |
| 5 | `c : LoginController` | `cu : User` | `validatePassword(password, hash)` |
| 6 | `cu : User` | `c : LoginController` | `isValid` (return) |

### Alternative Fragment (`alt`)

**`[isValid == true]` (Success)**
- `getUserType(login)` → `userType` (return) → `showMainMenu(userType)` → `displayResult()`

**`[else]` (Failure)**
- `showError("Invalid credentials")` → `displayResult()`

---

## 2. Sequence Diagram – AddPatientTransaction

<img width="1341" alt="seq patient" src="https://github.com/user-attachments/assets/b487e342-545c-43c9-8530-ca0a8689b7f3" />

### Lifelines

| Lifeline | Type |
|----------|------|
| `Hospital employee` | Actor |
| `: PatienForm` | Boundary |
| `: PatientController` | Control |
| `: DataAccess` | Entity (DAO) |
| `: Database` | Entity |
| `: Patient` | Entity |
| `: AccountingSystem` | External |

### Main Flow Messages

| # | From | To | Description |
|---|------|----|-------------|
| 1 | `Hospital employee` | `: PatienForm` | `addPatient()` |
| 2 | `: PatienForm` | `Hospital employee` | `enterPatientData()` |
| R2 | `Hospital employee` | `: PatienForm` | `patientData` (return) |
| 3 | `: PatienForm` | `: PatientController` | `addPatient(patientData)` |
| 4 | `: PatientController` | `: DataAccess` | `beginTransaction()` |
| 4a | `: DataAccess` | `: Database` | `BEGIN TRANSACTION` |
| R4a | `: Database` | `: DataAccess` | `ok` |
| 5 | `: PatientController` | `: DataAccess` | `findPatient(medicalCardNumber)` |
| 5a | `: DataAccess` | `: Database` | `SELECT ...` |
| R5a | `: Database` | `: DataAccess` | `patientExists` |
| R5 | `: DataAccess` | `: PatientController` | `exists` |

### Alternative Fragment (`alt`) – Patient Existence

**`[patient does NOT exist]`**
- `insertPatient(patientData)` → `INSERT` → `patientId` → `newPatientId` → `new(patientData)` (creation message)

**`[patient exists]`**
- `showError("Patient already exists")`

### Loop Fragment (`loop`)
- `[for each medical record field]` : `addMedicalRecord(fieldData)` → `ok`

### Commit & External System

| # | From | To | Description |
|---|------|----|-------------|
| 9 | `: PatientController` | `: DataAccess` | `commitTransaction()` |
| 9a | `: DataAccess` | `: Database` | `COMMIT` |

**`opt [transaction successful]`**
- `ref` → `ConvertToJSON`
- `sendPatientData(json)` → `ack`

### Result Display
- `showSuccess()` → `displayResult()`

---

## 3. UML Notation

| Symbol | Meaning |
|--------|---------|
| `─────▶` | Synchronous message |
| `- - - ▶` | Return message |
| `[condition]` | Guard |
| `alt` | Alternative (mutually exclusive paths) |
| `opt` | Optional (executes if condition true) |
| `loop` | Repeated execution |
| `ref` | Reference to another diagram |
| `new()` | Creation message |
| `□` | Activation box (object active) |

---

## 4. Key Points

- **LoginToSystem:** `alt` for success/failure; password validation delegated to `User` entity.
- **AddPatientTransaction:** transaction management (`BEGIN`/`COMMIT`); `alt` for existence check; `loop` for medical fields; `opt` for external system; `ref` for JSON conversion; `new()` to create `Patient` object.