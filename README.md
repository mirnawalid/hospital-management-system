# Hospital Management System

A full-featured desktop application for hospital administration, built with **PyQt5** and **MySQL**. Covers patient records, employee management, appointments, diseases, insurance, and lab reports — all through a clean tabbed GUI connected to a relational database.

---

## Features

- **Dashboard** — live counts of patients and employees from the database
- **Patients** — add, edit, delete, and view patient records
- **Employees** — full CRUD for hospital staff with role assignments
- **Diseases** — disease catalog management
- **Insurance** — patient insurance record tracking
- **Appointments** — schedule and manage patient appointments
- **Lab Reports** — log and retrieve lab results
- Fully normalized **MySQL** relational schema with foreign keys, ENUM constraints, and timestamps

---

## Project Structure

```
hospital-management-system/
├── main.py                        # Entry point — launches the PyQt5 app
├── hospital_app.py                # Main window — sidebar navigation + page routing
├── config.py                      # MySQL connection config (edit before running)
├── utils.py                       # DB connection helper + table styling
├── dialogs.py                     # Add/Edit dialogs for patients and employees
├── dialogs_appointments.py        # Appointment dialogs
├── dialogs_disease.py             # Disease dialogs
├── appointments_feature.py        # Appointments page builder
├── diseases_feature.py            # Diseases page builder
├── insurance_feature.py           # Insurance page builder
├── lab_reports_feature.py         # Lab reports page builder
├── HospitalManagementSystemDATABASE.sql   # Full MySQL schema + seed data
└── requirements.txt
```

---

## Database Schema

The SQL file sets up 10+ normalized tables:

| Table | Description |
|---|---|
| `Patient` | Patient registration and personal info |
| `Employee` | Staff accounts with hashed passwords |
| `EmployeeDetails` | Extended employee profile (role, phone, address) |
| `Department` | Hospital departments |
| `Role` | Staff roles (doctor, nurse, admin…) |
| `Appointment` | Patient-doctor appointment records |
| `Disease` | Disease catalog |
| `Insurance` | Patient insurance details |
| `LabReport` | Lab test results linked to patients |

---

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/mirnawalid/hospital-management-system.git
cd hospital-management-system
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up the database
Open MySQL Workbench (or your MySQL client) and run:
```sql
SOURCE HospitalManagementSystemDATABASE.sql;
```
This creates the `HospitalManagementSystem` database with all tables.

### 4. Configure the connection
Open `config.py` and update with your MySQL credentials:
```python
MYSQL_CONFIG = {
    'host': 'localhost',
    'user': 'root',
    'password': 'YOUR_PASSWORD',   # ← change this
    'database': 'HospitalManagementSystem'
}
```

### 5. Run the app
```bash
python main.py
```

---

## Tech Stack

| Category | Technology |
|---|---|
| GUI | PyQt5 |
| Database | MySQL |
| DB connector | pymysql |
| Data display | pandas (read_sql) |

---

## Requirements

```
PyQt5
pymysql
pandas
```

---

## Author

**Mirna Walid**  
AI Science Student — Galala University, Faculty of Computer Science & Engineering  
+20 109031364 | mws103561@gu.edu.eg  
[LinkedIn](https://www.linkedin.com/in/mirna-walid-145a163b5/) · [GitHub](https://github.com/mirnawalid)
