# Component Diagram – Hospital Management System

## Overview

This component diagram illustrates the **physical and logical structure** of the Hospital Management System project written in C with SQLite. It shows:

- **Artifacts** – physical files (source code, libraries, database file, images, configuration files)
- **Components** – logical modules that group related artifacts
- **Interfaces** – contracts provided by components
- **Dependencies** – relationships between artifacts and components

The diagram follows **UML 2.5** notation and is organised into **three deployment nodes**:

1. **`:ApplicationServer`** – contains source code, libraries, and components
2. **`:ExternalLibraries`** – contains third-party libraries (SQLite)
3. **`:DatabaseServer`** – contains the runtime database file
4. **`:ResourceStorage`** – contains image resources

---

## Deployment Nodes (Cubes)

| Node | Description |
|------|-------------|
| **`:ApplicationServer`** | The main execution environment where the application runs. Contains all source artifacts, components, and configuration files. |
| **`:ExternalLibraries`** | External dependencies that are linked at compile time. Contains `libsqlite3.so/.dll`. |
| **`:DatabaseServer`** | Runtime data storage environment. Contains the `hospital.db` SQLite database file. |
| **`:ResourceStorage`** | Static resource storage. Contains patient images (`patient*.png`, `patient_photo.jpg`). |

---

## Artifacts (Physical Files)

Artifacts are physical files on disk. They are marked with the stereotype **`<<artifact>>`** (or **`<<deployment spec>>`** for configuration files).

| Artifact | Stereotype | Description |
|----------|------------|-------------|
| **`HospitalApp.ear`** | `<<artifact>>` | Enterprise archive container that packages the entire application. |
| **`HospitalApp (exe)`** | `<<artifact>>` | Main executable built from `main.c`. Contains the program entry point and main menu loop. |
| **`HospitalLogic (lib)`** | `<<artifact>>` | Logic library built from `menu.c` and `menu.h`. Handles user interaction and menu choices. |
| **`DatabaseLib (lib)`** | `<<artifact>>` | Database library built from `db.c` and `db.h`. Provides CRUD operations and SQLite access. |
| **`LogicConfig.xml`** | `<<deployment spec>>` | Configuration file for the logic layer (e.g., menu settings, UI parameters). |
| **`DBConfig.xml`** | `<<deployment spec>>` | Configuration file for the database layer (e.g., connection settings, query parameters). |
| **`libsqlite3.so/.dll`** | `<<artifact>>` | External SQLite shared library. Provides embedded database engine functionality. |
| **`hospital.db`** | `<<artifact>>` | SQLite database file containing patient records, medical data, and hospital information. |
| **`patient*.png, *.jpg`** | `<<artifact>>` | Image files for patients (e.g., `patient1.png`...`patient10.png`, `patient_photo.jpg`). |

---

## Components (Logical Modules)

Components are logical groupings of artifacts that provide specific functionality. They are marked with the stereotype **`«component»`**.

| Component | Realised Interface | Description |
|-----------|-------------------|-------------|
| **`:HospitalApp`** | – | Main application component. Orchestrates the program lifecycle: opens database, displays menu, closes database. |
| **`:HospitalLogic`** | `ILogic` | Business logic component. Handles user input, menu navigation, and coordinates calls between UI and database. |
| **`:DatabaseLib`** | `IDataAccess` | Data access component. Implements all database operations: INSERT, SELECT, DELETE, photo export, and transaction management. |

---

## Interfaces (Provided Interfaces)

Interfaces are represented as **circles (○)** with names. They define the operations that a component provides to other components.

| Interface | Provided By | Description |
|-----------|-------------|-------------|
| **`ILogic`** | `:HospitalLogic` | Declares business logic methods: `addPatient()`, `findPatient()`, `validatePassword()`, etc. |
| **`IDataAccess`** | `:DatabaseLib` | Declares database access methods: `beginTransaction()`, `insertPatient()`, `commitTransaction()`, `writePhotoToFile()`, etc. |

**Notation:** A **half-circle (◐)** at the component end of the connector indicates **realisation** – the component implements the interface.

---

## Connectors and Relationships

### 1. Dependencies (`<<dependency>>`)

Dependencies are shown as **dashed arrows** (`- - - - -▶`). They indicate that one artifact uses or depends on another.

| From | To | Description |
|------|----|-------------|
| `HospitalApp (exe)` | `HospitalLogic (lib)` | `main.c` calls functions from `menu.c` and `menu.h`. |
| `HospitalLogic (lib)` | `DatabaseLib (lib)` | `menu.c` calls database functions from `db.c` and `db.h`. |
| `HospitalLogic (lib)` | `LogicConfig.xml` | The logic layer reads configuration from `LogicConfig.xml`. |
| `DatabaseLib (lib)` | `DBConfig.xml` | The database layer reads configuration from `DBConfig.xml`. |
| `DatabaseLib (lib)` | `libsqlite3.so/.dll` | `db.c` links against the SQLite shared library at compile time. |
| `DatabaseLib (lib)` | `hospital.db` | `db.c` opens and reads/writes the `hospital.db` file at runtime. |
| `HospitalLogic (lib)` | `patient*.png, *.jpg` | `menu.c` reads patient images for export functionality (`write_photo_to_file`). |

### 2. Delegates (`<<delegate>>`)

Delegates are shown as **solid arrows** (`─────▶`) between component **ports (○)**. They indicate that one component delegates calls to another component.

| From | To | Description |
|------|----|-------------|
| `:HospitalApp` (port) | `:HospitalLogic` (port) | The main component delegates UI and business logic calls to `:HospitalLogic`. |
| `:HospitalLogic` (port) | `:DatabaseLib` (port) | The logic component delegates all database operations to `:DatabaseLib`. |

### 3. Interface Realisation (`◐` – half-circle arrow)

Interface realisation is shown as a **solid line with a half-circle (◐) at the component end** and a **circle (○) at the interface end**.

| From | To | Description |
|------|----|-------------|
| `:HospitalLogic` | `ILogic` | `:HospitalLogic` **realises** the `ILogic` interface – it implements all methods declared in `ILogic`. |
| `:DatabaseLib` | `IDataAccess` | `:DatabaseLib` **realises** the `IDataAccess` interface – it implements all database access methods. |

---

## Ports (○ on Component Boundaries)

Ports are **small circles attached to component boundaries**. They define **interaction points** through which a component communicates with the outside world.

| Port | Belongs To | Connected To | Description |
|------|------------|--------------|-------------|
| Port (left) | `:HospitalApp` | `:HospitalLogic` port | Inbound communication from the main component to the logic component. |
| Port (left) | `:HospitalLogic` | `:HospitalApp` port | Inbound communication from the logic component to the main component. |
| Port (right) | `:HospitalLogic` | `:DatabaseLib` port | Outbound communication from logic to database component. |
| Port (left) | `:DatabaseLib` | `:HospitalLogic` port | Inbound communication from the database component to the logic component. |

**Note:** Ports are connected by **`<<delegate>>`** arrows, not by dependencies.

---

## Summary Table of All Connections

| # | From | To | Arrow Type | Stereotype | Description |
|---|------|----|------------|------------|-------------|
| 1 | `HospitalApp (exe)` | `HospitalLogic (lib)` | Dashed | `<<dependency>>` | Executable depends on logic library |
| 2 | `HospitalLogic (lib)` | `DatabaseLib (lib)` | Dashed | `<<dependency>>` | Logic depends on database library |
| 3 | `HospitalLogic (lib)` | `LogicConfig.xml` | Dashed | – | Logic reads config file |
| 4 | `DatabaseLib (lib)` | `DBConfig.xml` | Dashed | – | Database reads config file |
| 5 | `DatabaseLib (lib)` | `libsqlite3.so` | Dashed | `<<dependency>>` | Database library links to SQLite |
| 6 | `DatabaseLib (lib)` | `hospital.db` | Dashed | `<<dependency>>` | Database library accesses database file |
| 7 | `HospitalLogic (lib)` | `patient*.png` | Dashed | `<<dependency>>` | Logic reads image files |
| 8 | `:HospitalApp` (port) | `:HospitalLogic` (port) | Solid | `<<delegate>>` | Main delegates to logic |
| 9 | `:HospitalLogic` (port) | `:DatabaseLib` (port) | Solid | `<<delegate>>` | Logic delegates to database |
| 10 | `:HospitalLogic` | `○ ILogic` | Solid + half-circle | (realisation) | Logic realises ILogic interface |
| 11 | `:DatabaseLib` | `○ IDataAccess` | Solid + half-circle | (realisation) | Database realises IDataAccess interface |

---

## Key UML Notation Used

| Symbol | Name | Meaning |
|--------|------|---------|
| (cube) | Node | Deployment environment (server, storage) |
| (rectangle with `<<artifact>>`) | Artifact | Physical file on disk |
| (rectangle with `«component»`) | Component | Logical module |
| (circle) | Interface | Contract provided by a component |
| (half-circle on line end) | Realisation | Component implements an interface |
| (on component edge) | Port | Interaction point on a component |
| `- - - - -▶` (dashed arrow) | Dependency | One element depends on another |
| `─────▶` (solid arrow) | Delegate | One component delegates to another |
| `────◐` (solid line with half-circle) | Interface Realisation | Component → Interface |

---

## How This Maps to Your Code

| Your File | Mapped To | Type |
|-----------|-----------|------|
| `main.c` | `HospitalApp (exe)` | Artifact |
| `menu.c`, `menu.h` | `HospitalLogic (lib)` | Artifact |
| `db.c`, `db.h` | `DatabaseLib (lib)` | Artifact |
| `hospital.db` | `hospital.db` | Artifact |
| `libsqlite3.so` | `libsqlite3.so` | Artifact (external) |
| `patient1.png`…`patient10.png`, `patient_photo.jpg` | `patient*.png, *.jpg` | Artifact |
| `main()` logic | `:HospitalApp` | Component |
| Menu logic | `:HospitalLogic` + `ILogic` | Component + Interface |
| Database operations | `:DatabaseLib` + `IDataAccess` | Component + Interface |

---

## Conclusion

This component diagram provides a **complete architectural overview** of the Hospital Management System. It separates **physical files (artifacts)** from **logical modules (components)**, shows **dependencies** between them, and documents **interfaces** that components implement.

The diagram follows **UML 2.5** conventions and is suitable for:
- Technical documentation
- Code architecture review
- Onboarding new developers
- Deployment planning

---