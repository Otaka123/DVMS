# DVMS — Driver & Vehicle Management System

A Windows desktop application for managing drivers, driving-license applications, and licensing tests, built with C# WinForms and SQL Server in a classic three-tier architecture.

![C#](https://img.shields.io/badge/C%23-WinForms-512BD4) ![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4) ![SQL Server](https://img.shields.io/badge/SQL%20Server-ADO.NET-CC2927)

## Overview

DVMS models the workflow of a driver-licensing department: registering people and users, opening license applications, scheduling and taking the required tests, issuing local and international licenses, and handling detained (suspended) licenses. It was built as a structured desktop project with a clear separation between presentation, business logic, and data access.

## Key Features

- **People management** — add, edit, search, and view person records with filterable person cards.
- **User management & login** — user accounts, user cards, password change, and a login screen.
- **License applications** — create and manage driving-license applications.
- **Tests workflow** — manage test types, schedule test appointments, and record test results.
- **Drivers & licenses** — driver records, international license issuing, and detained-license handling.
- **Reference data** — countries lookup used across forms.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Windows Forms (.NET Framework 4.7.2) |
| Business logic | C# class library |
| Data access | ADO.NET (hand-written data-access classes) |
| Database | Microsoft SQL Server (backup included: `DVMS_Project/Database/DVMS.bak`) |

## Project Structure

```
DVMS_Project/
├── Database/
│   └── DVMS.bak                  # SQL Server database backup
└── DVMS/
    ├── WindowsFormsApp1/         # WinForms UI (people, users, tests, licenses)
    ├── Business/                 # Business-logic layer
    └── dataAccess/               # ADO.NET data-access layer
```

## Getting Started

### Prerequisites

- Windows with Visual Studio (with the .NET desktop development workload)
- Microsoft SQL Server (Express or Developer edition is fine)

### Setup

1. Restore the database from `DVMS_Project/Database/DVMS.bak` in SQL Server Management Studio.
2. Clone the repository and open `DVMS_Project/DVMS/WindowsFormsApp1.sln` in Visual Studio.
3. Update the connection string in the data-access layer (`dataAccess/DatabaseSeittings.cs`) to point at your SQL Server instance.
4. Build and run the WinForms project.

## License

<!-- TODO: add a license -->

## Author

**Marwan Osama Ebrahim** — [LinkedIn](https://www.linkedin.com/in/marwan-osama-ebrahim) · [Portfolio](https://otaka123.github.io)
