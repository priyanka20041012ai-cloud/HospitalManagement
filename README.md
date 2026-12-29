# 🏥 MediCare Hospital Management System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-1F6FEB?style=flat-square)

A Python desktop application for hospital management, built with Tkinter and SQLite.

## ✨ Features
- Separate Admin and Doctor logins
- Patient and doctor records
- Appointments and treatments
- Billing with PDF export
- Reports and profile settings
- Passwords stored as SHA-256 hashes

## 🧭 App Flow

```mermaid
flowchart TD
    L([Login]) --> R{Role?}
    R -- Admin --> A[Admin Dashboard]
    R -- Doctor --> D[Doctor Dashboard]
    A --> A1[Patients]
    A --> A2[Doctors]
    A --> A3[Appointments]
    A --> A4[Billing and PDF]
    A --> A5[Reports]
    D --> D1[My Patients]
    D --> D2[My Appointments]
    D --> D3[My Treatments]
```

## 🏗️ Architecture

```mermaid
flowchart TD
    G[GUI<br>Tkinter] --> S[Services<br>business logic]
    G --> R[Repositories<br>data access]
    S --> R
    R --> C[DatabaseManager]
    C --> DB[(SQLite)]
    M[Models] -.-> S
```

## 🗄️ Database Design

```mermaid
erDiagram
    PATIENTS ||--o{ APPOINTMENTS : books
    DOCTORS ||--o{ APPOINTMENTS : attends
    PATIENTS ||--o{ TREATMENTS : receives
    DOCTORS ||--o{ TREATMENTS : gives
    PATIENTS ||--o{ BILLS : pays
    TREATMENTS ||--o{ BILLS : billed_in
    DOCTORS ||--o{ BILLS : listed_on

    PATIENTS {
        text patient_id PK
        text name
        int age
        text blood_group
    }
    DOCTORS {
        text doctor_id PK
        text name
        text specialization
        real fee
    }
    APPOINTMENTS {
        text appointment_id PK
        text patient_id FK
        text doctor_id FK
        text status
    }
    TREATMENTS {
        text treatment_id PK
        text patient_id FK
        text doctor_id FK
        text diagnosis
    }
    BILLS {
        text bill_id PK
        text treatment_id FK
        real total
        text status
    }
```

## 📁 Project Structure
```
├── main.py          # Entry point
├── core/            # Constants and database
├── models/          # Data classes
├── repositories/    # Database queries
├── services/        # Business logic
├── gui/             # Windows, pages, dialogs
├── utils/           # Buttons and PDF export
└── data/            # SQLite database (auto-created)
```

## 🚀 How to Run
```bash
pip install reportlab
python main.py
```

| Role | Username | Password |
|---|---|---|
| Admin | admin | admin123 |
| Doctor | doctor | doc123 |

These are demo logins only.

## 👩‍💻 Author
[Priyanka Mathiyalakan](https://github.com/priyanka20041012ai-cloud)
