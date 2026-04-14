# Class Diagrams – Hospital Management System

## 1. Class Diagram – Authentication (Login)

<img width="681" height="352" alt="cl1fin drawio" src="https://github.com/user-attachments/assets/7e4826e8-36c4-412d-acdc-72eecc20dbe1" />

### Purpose
Models the authentication subsystem: user data, login logic, and user interface.

### Classes

| Class | Stereotype | Attributes | Methods |
|-------|------------|------------|---------|
| `User` | `<<entity>>` | `- login: string {id}`, `- passwordHash: long[2]`, `- type: UserType` | – |
| `UserType` | `<<enumeration>>` | `MEDICAL_STAFF`, `ADMIN` | – |
| `LoginController` | `<<control>>` | – | `+ authenticate(login, password): boolean`, `+ getUserType(login): UserType`, `+ hashPassword(password): long[2]` |
| `LoginForm` | `<<boundary>>` | – | `+ showLoginPrompt(): void`, `+ showErrorMessage(message): void`, `+ showMainMenu(userType): void` |

### Relationships

| From | To | Type | Description |
|------|----|------|-------------|
| `User` | `UserType` | Dependency (dashed) | `User` uses `UserType` enumeration |
| `LoginController` | `User` | Dependency (dashed) | `LoginController` depends on `User` |
| `LoginController` | `LoginForm` | Association (solid) | `LoginController` communicates with `LoginForm` |

---

## 2. Class Diagram – Patient Domain

<img width="601" height="585" alt="ck2 drawio" src="https://github.com/user-attachments/assets/448d0b4c-c41e-4168-b2d5-0de44d663751" />

### Purpose
Models the core domain entities: patient data, address, department, hospital, and blood type enumeration.

### Classes

| Class | Stereotype | Attributes |
|-------|------------|------------|
| `Patient` | `<<entity>>` | `id`, `lastName`, `firstName`, `middleName`, `sex`, `nationality`, `height`, `weight`, `birthDate`, `phone`, `medicalCardNumber`, `diagnosis`, `bloodType`, `department`, `hospitalId` |
| `Address` | `<<entity>>` | `postalCode`, `country`, `region`, `district`, `city`, `street`, `house`, `apartment` |
| `Department` | `<<entity>>` | `id`, `name` |
| `Hospital` | `<<entity>>` | `id`, `name`, `description` |
| `BloodType` | `<<enumeration>>` | `A_POSITIVE`, `A_NEGATIVE`, `B_POSITIVE`, `B_NEGATIVE`, `AB_POSITIVE`, `AB_NEGATIVE`, `O_POSITIVE`, `O_NEGATIVE` |

### Relationships

| From | To | Type | Multiplicity | Label |
|------|----|------|--------------|-------|
| `Patient` | `Address` | Composition (filled diamond) | 1 → 1 | `lives at` |
| `Patient` | `Department` | Association (solid) | * → 1 | – |
| `Patient` | `BloodType` | Dependency (dashed) | – | `has a` |
| `Hospital` | `Department` | Aggregation (empty diamond) | 1 → * | `has` |

### Multiplicity Notes

- One `Patient` has exactly one `Address`
- One `Department` can have many `Patient`s
- One `Hospital` can have many `Department`s
- One `Department` belongs to exactly one `Hospital`

---

## UML Notation Used

| Symbol | Meaning |
|--------|---------|
| `<<entity>>` | Entity class (stores data) |
| `<<control>>` | Control class (business logic) |
| `<<boundary>>` | Boundary class (user interface) |
| `<<enumeration>>` | Enumeration type |
| `◇` (empty diamond) | Aggregation – part can exist without whole |
| `◆` (filled diamond) | Composition – part cannot exist without whole |
| `- - - ▶` (dashed arrow) | Dependency – one class uses another |
| `─────▶` (solid arrow) | Association – structural relationship |
| `1`, `*` | Multiplicity – how many instances are linked |
