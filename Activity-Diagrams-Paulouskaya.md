# Activity Diagram – Login (Authentication)

<img width="922" height="702" alt="act-fin1 drawio" src="https://github.com/user-attachments/assets/08285d49-810f-46ad-adda-9467a6c4c2e3" />

## Purpose
Models the login workflow: user launches app, enters credentials, system validates them, and either shows main menu (success) or error message (failure).

## Swimlanes (Partitions)

| Swimlane | Responsibility |
|----------|----------------|
| `User` | Actions performed by the medical staff member |
| `System` | Actions performed by the application |

## Nodes

| Node | Type | Description |
|------|------|-------------|
| `●` (solid circle) | Initial Node | Start of the activity |
| `Launch application` | Action | User starts the app |
| `Prompt for username and password` | Action | System requests credentials |
| `Enter username and password` | Action | User enters login data |
| `Validate credentials` | Action | System checks credentials |
| `[Valid credentials?]` | Decision Node | Branch based on validation result |
| `Show error message` | Action | Display error (failure path) |
| `Determine user type and show main menu` | Action | Display appropriate menu (success path) |
| `◉` (double circle) | Activity Final Node | End of activity (Success / Failure) |

## Control Flow

1. **Initial Node** → `Launch application`
2. `Launch application` → `Prompt for username and password`
3. `Prompt for username and password` → `Enter username and password`
4. `Enter username and password` → `Validate credentials`
5. `Validate credentials` → `[Valid credentials?]` (decision)

### Branch `[true]` (Success Path)
6. `[Valid credentials?]` → `Determine user type and show main menu`
7. `Determine user type and show main menu` → **Success** (Activity Final Node)

### Branch `[false]` (Failure Path)
6. `[Valid credentials?]` → `Show error message`
7. `Show error message` → **Failure** (Activity Final Node)

## Key Features
- Two swimlanes (`User` / `System`) – shows who does what
- Decision node `[Valid credentials?]` – two alternative paths
- Two final nodes – one for success, one for failure

---

# Activity Diagram – Manage Patient (Add Patient)

<img width="1002" height="702" alt="activ2 drawio" src="https://github.com/user-attachments/assets/0ea0384d-4490-4d4c-a6e7-ba442b67fdcf" />

## Purpose
Models the patient management workflow: user selects an operation type (autocommit, transaction, or export photo), system executes it, checks success, and terminates with appropriate outcome.

## Swimlanes

| Swimlane | Responsibility |
|----------|----------------|
| `Medical Staff` | User actions (select operation, enter patient ID) |
| `System` | System actions (database operations, validation) |

## Nodes

| Node | Type | Description |
|------|------|-------------|
| `●` (solid circle) | Initial Node | Start of the activity |
| `Select patient operation` | Action | User chooses operation type |
| `[Operation type?]` | Decision Node | Branch based on user choice |
| `Add Patient (AutoCommit)` | Call Behavior Action | Insert patient with autocommit |
| `Add Patient (Transaction)` | Call Behavior Action | Insert patient with transaction |
| `Enter patient ID` | Action | User inputs patient ID (for export) |
| `Export Patient Photo` | Call Behavior Action | Export photo to file |
| `[Success?]` | Decision Node | Check if operation succeeded |
| `◉` (double circle) | Activity Final Node | End of activity (Success / Failure) |

## Control Flow

### Main Flow
1. **Initial Node** → `Select patient operation`
2. `Select patient operation` → `[Operation type?]` (decision)

### Branch `[autocommit]`
3. `[Operation type?]` → `Add Patient (AutoCommit)`
4. `Add Patient (AutoCommit)` → `[Success?]`
5a. `[Success?]` `[true]` → **Success** (Activity Final Node)
5b. `[Success?]` `[false]` → **Failure** (Activity Final Node)

### Branch `[transaction]`
3. `[Operation type?]` → `Add Patient (Transaction)`
4. `Add Patient (Transaction)` → `[Success?]`
5a. `[Success?]` `[true]` → **Success** (Activity Final Node)
5b. `[Success?]` `[false]` → **Failure** (Activity Final Node)

### Branch `[export photo]`
3. `[Operation type?]` → `Enter patient ID`
4. `Enter patient ID` → `Export Patient Photo`
5. `Export Patient Photo` → `[Success?]`
6a. `[Success?]` `[true]` → **Success** (Activity Final Node)
6b. `[Success?]` `[false]` → **Failure** (Activity Final Node)

## Key Features
- Three operation branches – autocommit, transaction, export photo
- Call Behavior Actions – reusable sub-activities
- Three independent success/failure paths – each operation has its own final nodes
- User input required – only for `Export Patient Photo` (user must enter patient ID)

---

## UML Notation Used

| Symbol | Name | Meaning |
|--------|------|---------|
| `●` | Initial Node | Start of activity |
| `◉` | Activity Final Node | End of activity (terminates all flows) |
| `rounded rectangle` | Action | A single step / task |
| `rounded rectangle (labeled)` | Call Behavior Action | Reference to another activity |
| `diamond` | Decision Node | Branch with conditions `[condition]` |
| `[true]` / `[false]` | Guard | Condition that determines which branch to take |
| `vertical rectangle` | Swimlane | Partition by responsibility (User / System) |

---