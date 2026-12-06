# Hospital Management System — SQL Database Project

A MySQL database project that models core hospital operations and uses SQL to answer practical questions about patients, appointments, doctors, departments, rooms, and prescriptions.

The project demonstrates relational database design, data management, and analytical querying. It is intended as a portfolio project showing how SQL can turn structured operational data into useful summaries and insights.

## Project Overview

The database represents a small multi-hospital environment. It connects hospital and department information with doctors, patients, appointments, rooms, medications, and prescriptions.

The SQL script is organized into two parts:

1. **Database setup:** creates the `hospital_system` database, defines tables and relationships, and inserts sample records.
2. **Data analysis:** runs 18 SQL queries covering operational reporting, patient activity, medication trends, and data checks.

## Database Structure

The database contains **8 related tables**:

| Table | Purpose |
|---|---|
| `hospitals` | Hospital details |
| `departments` | Departments associated with hospitals |
| `doctors` | Doctor details and hospital assignments |
| `patients` | Patient demographic and contact information |
| `appointments` | Patient appointments with doctors |
| `medications` | Medication reference information |
| `prescriptions` | Prescriptions linked to patients, doctors, and medications |
| `rooms` | Room details and department capacity |

Primary keys identify records, while foreign keys connect related entities and help maintain referential integrity.

## Database Relationship Diagram

The ER diagram below shows how the tables connect through their primary and foreign keys.

```mermaid
erDiagram
    HOSPITALS ||--o{ DEPARTMENTS : contains
    HOSPITALS ||--o{ DOCTORS : employs
    DEPARTMENTS ||--o{ ROOMS : has
    PATIENTS ||--o{ APPOINTMENTS : books
    DOCTORS ||--o{ APPOINTMENTS : attends
    PATIENTS ||--o{ PRESCRIPTIONS : receives
    DOCTORS ||--o{ PRESCRIPTIONS : issues
    MEDICATIONS ||--o{ PRESCRIPTIONS : includes

    HOSPITALS {
        int hospital_id PK
        varchar name
        varchar address
        varchar phone
    }
    DEPARTMENTS {
        int department_id PK
        int hospital_id FK
        varchar name
    }
    DOCTORS {
        int doctor_id PK
        int hospital_id FK
        varchar name
        varchar specialty
        varchar email
    }
    PATIENTS {
        int patient_id PK
        varchar name
        date dob
        varchar address
        varchar phone
    }
    APPOINTMENTS {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        date appointment_date
        varchar reason
    }
    ROOMS {
        int room_id PK
        int department_id FK
        varchar room_no
        int capacity
    }
    MEDICATIONS {
        int medication_id PK
        varchar name
        varchar description
    }
    PRESCRIPTIONS {
        int prescription_id PK
        int patient_id FK
        int doctor_id FK
        int medication_id FK
        date prescribed_date
    }
```

## SQL Analysis Map

This mindmap summarizes the main business areas explored by the 18 SQL queries.

```mermaid
mindmap
  root((Hospital SQL Analysis))
    Patient and Appointment Analysis
      Patient demographics
      Monthly appointment trends
      Frequent visits
      Emergency age groups
      Latest appointments
      Cross-hospital visits
    Hospital and Resource Analysis
      Doctors per hospital
      Lowest doctor count
      Department listings
      Room capacity
      Department capacity ranking
    Medication and Data Checks
      Patient prescriptions
      Medication keyword search
      Most prescribed medications
      Patients without prescriptions
```

## What the SQL Analysis Covers

The project includes 18 queries, grouped around common hospital reporting needs.

### 1. Patient and Appointment Analysis
- Retrieve patients by date of birth.
- Review appointment activity by month.
- Find patients with more than three appointments.
- List appointments with patient and doctor details.
- Identify each patient's latest appointment.
- Group emergency visits into pediatric, adult, and geriatric categories based on age at the appointment date.
- Find patients who have appointments across multiple hospitals.

### 2. Hospital and Resource Analysis
- Count doctors at each hospital.
- Identify hospitals with the lowest doctor count.
- List departments within a selected hospital.
- Review room numbers and capacity for a selected department.
- Rank departments by total room capacity within each hospital.

### 3. Medication and Data Checks
- Retrieve prescriptions for a selected patient.
- Search medication descriptions using keywords.
- Identify the third most frequently prescribed medication.
- Find patients without a prescription record.

## SQL Concepts Demonstrated

| Concept | How it is used |
|---|---|
| DDL | Creating databases and tables |
| DML | Inserting sample records |
| Primary and foreign keys | Defining relationships between tables |
| `INNER JOIN` and `LEFT JOIN` | Combining related data and finding unmatched records |
| Aggregate functions | Counting records and calculating totals |
| `GROUP BY` and `HAVING` | Summarizing and filtering grouped results |
| `CASE` | Categorizing patients by age group |
| CTEs | Structuring multi-step analytical queries |
| Window functions | Ranking department capacity |
| Date functions | Working with appointment dates and patient ages |
| Filtering and sorting | Finding relevant records and ranking results |

## Tech Stack

- **Database:** MySQL
- **Language:** SQL
- **Tools:** MySQL Workbench or DBeaver (or another MySQL-compatible SQL client)

## Getting Started

### Prerequisites

- MySQL 8.0 or later (required for the CTE and window-function queries)
- A SQL client such as MySQL Workbench or DBeaver

### Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/duaajaved321/Hospital-Management-System-SQL-Database-Project.git
   cd Hospital-Management-System-SQL-Database-Project
   ```

2. Open **`sql project.sql`** in your SQL client.

3. Execute **Part 1 — Database Setup and Data Insertion** to create the database, tables, relationships, and sample records.

4. Execute **Part 2 — SQL Queries to Analyze Data** to run the 18 analytical queries.

5. Review each result set to explore the questions answered by the queries.

> Run the setup section before the analysis section. The setup script creates the database and tables, so use a fresh database or reset the existing project database before running it again.

## Repository Contents

```text
Hospital-Management-System-SQL-Database-Project/
├── sql project.sql   # Database setup, sample data, and analytical queries
└── README.md         # Project documentation
```

## Project Scope

This is a SQL learning and portfolio project built around sample records. It demonstrates database querying and operational analysis; it is not a deployed hospital application and is not intended for real patient data or clinical decision-making.

## Author

**Dua Javed**

- GitHub: [@duaajaved321](https://github.com/duaajaved321)
- Repository: [Hospital Management System — SQL Database Project](https://github.com/duaajaved321/Hospital-Management-System-SQL-Database-Project)
