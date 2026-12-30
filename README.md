# HR Database Management System — MS-SQL Server Analytics

![SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-0078D4?style=for-the-badge&logo=database&logoColor=white)
![SSMS](https://img.shields.io/badge/SSMS-0F172A?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-0D9488?style=for-the-badge)

## 1. Executive Summary & Objective
This project designs and implements a normalized **7-table HR Database Management System (HRMS)** in **Microsoft SQL Server (SSMS)** and executes **90+ analytical T-SQL queries** to transform raw employee, payroll, location, and dependent records into executive workforce insights.

Beyond relational database design and referential integrity enforcement, the analysis uncovers **payroll concentration**, **managerial span-of-control bottlenecks**, **geographic footprint risk**, and **data quality gaps**.

---

## 2. Database Schema & Architecture
The database models global HR operations across **4 regions, 25 countries, 7 office locations, 11 departments, 19 job roles, 40 employees, and 30 dependents** (128 total records).

| Table Name | Rows | Primary Key | Foreign Keys & Relationships |
| :--- | :---: | :--- | :--- |
| `regions` | 4 | `region_id` | Referenced by `countries` |
| `countries` | 25 | `country_id` | `region_id` → `regions` (`ON DELETE/UPDATE CASCADE`) |
| `locations` | 7 | `location_id` | `country_id` → `countries` (`ON DELETE/UPDATE CASCADE`) |
| `departments` | 11 | `department_id` | `location_id` → `locations` (`ON DELETE/UPDATE CASCADE`) |
| `jobs` | 19 | `job_id` | Referenced by `employees` |
| `employees` | 40 | `employee_id` | `job_id` → `jobs`, `department_id` → `departments`, `manager_id` → `employees` (Self-Ref) |
| `dependents` | 30 | `dependent_id` | `employee_id` → `employees` (`ON DELETE/UPDATE CASCADE`) |

---

## 3. SQL Techniques & Analytical Workflow
1. **DDL, DML & Referential Integrity:** Schema creation with cascading PK/FK constraints, resolving parent-child insert dependencies (onboarding Employee #206 prior to Dependent #1), and synchronized multi-table `UPDATE` statements.
2. **Filtering, Sorting & Pagination:** `DISTINCT`, `ORDER BY`, `TOP N`, `OFFSET-FETCH`, comparison operators, and tie-safe 2nd-highest salary extraction.
3. **Logical & Pattern Operators:** `AND/OR/NOT`, `BETWEEN`, `IN`, `LIKE` wildcards, `IS NULL`, `ALL`, and `EXISTS` / `NOT EXISTS`.
4. **Multi-Table, Outer & Self-Joins:** 3-table joins (`regions` → `countries` → `locations` and `employees` → `jobs` → `departments`), `LEFT JOIN` anti-joins to identify unserved countries, `FULL OUTER JOIN`, and recursive **Self-Joins** for manager-employee hierarchies.
5. **Aggregations & Group Filtering:** `GROUP BY` and `HAVING` to analyze departmental payroll bands, team sizes, and manager direct-report loads.
6. **Advanced Subqueries, `CASE` & Set Operators:** Nested and scalar subqueries (salary variance vs. company average, location-based staff lookup), `CASE` salary tiering (`Low` / `Average` / `High`), `UNION`, and `INTERSECT`.

---

## 4. Key Findings & Business Insights

| Metric | Value | Business Takeaway |
| :--- | :--- | :--- |
| **Total Monthly Payroll** | **$322,400** | Top 3 departments (Executive, Sales, Finance) consume **51.9%** of total payroll with only 37.5% of headcount. |
| **Average / Median Salary** | **$8,060 / $7,750** | Salary range spans **$2,500 to $24,000**; 70% of staff fall into the High (`>$5K`) tier. |
| **Top Hub Concentration** | **Seattle HQ (Loc 1700)** | Houses **45% of staff (18)** and **49.4% of payroll ($159.2K)** across 5 departments. |
| **Span-of-Control Alert** | **14 Direct Reports** | CEO **Steven King** directly manages 35% of the company (including all 6 Oxford Sales staff). |
| **Data Quality Gap** | **6 Missing Phones (15%)** | **100%** of missing phone numbers occur exclusively in the **Sales** department. |
| **Dependent Coverage** | **75.0% (30 / 40)** | 30 employees have registered dependents on file; 10 do not. |

---

## 5. Actionable Recommendations
1. **Introduce a Sales Leadership Layer:** Appoint a VP/Director of Sales to manage the 6 Oxford Sales staff, reducing CEO direct reports from 14 to 8.
2. **Enforce Contact Data Governance:** Backfill the 6 missing Sales phone numbers and enforce onboarding validation on `employees.phone_number`.
3. **Review Entry-Level Pay Bands:** Audit compensation for Purchasing Clerks ($2,500–$3,100) and Stock Clerks ($2,700), where 100% of `Low` salary tier staff are concentrated.
4. **Automate Dependent Surname Sync:** Convert the manual parent-child `UPDATE` logic into an `AFTER UPDATE` trigger on `employees.last_name`.

---

## 6. Repository Contents
* `hr_database_management_system.sql` — Complete T-SQL script containing schema creation, data insertion, and 90+ analytical queries.
* `HR_Database_Management_System_SQL_Project.pptx` — 10-slide executive presentation deck with charts, KPIs, and recommendations.
* `README.md` — Project overview, architecture, methodology, and key findings.

---

## 7. How to Run Locally
1. Open **SQL Server Management Studio (SSMS)** and connect to your local SQL Server instance.
2. Open `hr_database_management_system.sql`.
3. Execute the DDL & DML blocks first to create `Project_1_coachx` and populate all 7 tables.
4. Run the analytical query sections sequentially to reproduce all findings.
5. Open `HR_Database_Management_System_SQL_Project.pptx` for the visual executive summary.

---

## Author
**Aadya Bharadwaj** — [GitHub Profile](https://github.com/aadyabharadwaj)
