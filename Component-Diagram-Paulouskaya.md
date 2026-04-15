# Component Diagram – Hospital Management System

<img width="1101" height="642" alt="compf drawio" src="https://github.com/user-attachments/assets/d6837d51-489d-4f59-8acd-20ce2a91af6a" />

## Overview

The diagram shows the physical files (artifacts), logical modules (components), and their dependencies for the C + SQLite hospital project.

**Deployment nodes:** `:ApplicationServer`, `:ExternalLibraries`, `:DatabaseServer`, `:ResourceStorage`

---

## Artifacts (Physical Files)

| Artifact | Type | Description |
|----------|------|-------------|
| `HospitalApp (exe)` | `<<artifact>>` | `main.c` – entry point |
| `HospitalLogic (lib)` | `<<artifact>>` | `menu.c`, `menu.h` – UI logic |
| `DatabaseLib (lib)` | `<<artifact>>` | `db.c`, `db.h` – database operations |
| `libsqlite3.so/.dll` | `<<artifact>>` | External SQLite library |
| `hospital.db` | `<<artifact>>` | SQLite database file |
| `patient*.png, *.jpg` | `<<artifact>>` | Patient images |
| `LogicConfig.xml`, `DBConfig.xml` | `<<deployment spec>>` | Configuration files |

---

## Components (Logical Modules)

| Component | Realised Interface | Description |
|-----------|-------------------|-------------|
| `:HospitalApp` | – | Main program lifecycle |
| `:HospitalLogic` | `ILogic` | Business logic, menu handling |
| `:DatabaseLib` | `IDataAccess` | All database operations (CRUD, transactions, photo export) |

**Interfaces:** `ILogic` (provided by `:HospitalLogic`), `IDataAccess` (provided by `:DatabaseLib`)

---

## Connections

| From | To | Arrow | Stereotype |
|------|----|-------|------------|
| `HospitalApp (exe)` | `HospitalLogic (lib)` | Dashed | `<<dependency>>` |
| `HospitalLogic (lib)` | `DatabaseLib (lib)` | Dashed | `<<dependency>>` |
| `DatabaseLib (lib)` | `libsqlite3.so` | Dashed | `<<dependency>>` |
| `DatabaseLib (lib)` | `hospital.db` | Dashed | `<<dependency>>` |
| `HospitalLogic (lib)` | `patient*.png` | Dashed | `<<dependency>>` |
| `:HospitalApp` (port) | `:HospitalLogic` (port) | Solid | `<<delegate>>` |
| `:HospitalLogic` (port) | `:DatabaseLib` (port) | Solid | `<<delegate>>` |
| `:HospitalLogic` | `○ ILogic` | Solid + half‑circle | Realisation |
| `:DatabaseLib` | `○ IDataAccess` | Solid + half‑circle | Realisation |

---

## Key UML Notation

| Symbol | Meaning |
|--------|---------|
| `<<artifact>>` | Physical file |
| `«component»` | Logical module |
| `○` | Interface |
| `◐` (half‑circle) | Component realises interface |
| `- - - ▶` | Dependency |
| `─────▶` | Delegate |
| (cube) | Deployment node |
| (small circle on component edge) | Port |

---

## Code Mapping

| Your File | Diagram Element |
|-----------|-----------------|
| `main.c` | `HospitalApp (exe)` |
| `menu.c` / `menu.h` | `HospitalLogic (lib)` + `ILogic` |
| `db.c` / `db.h` | `DatabaseLib (lib)` + `IDataAccess` |
| `hospital.db` | `hospital.db` |
| `libsqlite3.so` | `libsqlite3.so/.dll` |
| `patient*.png` | `patient*.png, *.jpg` |