# Library Insights — Data Analytics Portfolio

A library analytics portfolio project combining relational data modeling, SQL analysis, Excel reporting, and Power BI dashboards. It explores books, members, borrowing activity, fines, reviews, and staff.

> **Data status:** Two checked-in CSVs do not match their filenames or the documented SQL schema. See [Data quality and reproducibility](#data-quality-and-reproducibility) before loading the full dataset.

## Contents

- [Project overview](#project-overview)
- [Goals and questions](#goals-and-questions)
- [Repository map](#repository-map)
- [Data model and workflow](#data-model-and-workflow)
- [Analysis coverage](#analysis-coverage)
- [Tools](#tools)
- [Getting started](#getting-started)
- [Data quality and reproducibility](#data-quality-and-reproducibility)
- [Deliverables](#deliverables)
- [Author](#author)

## Project overview

The project is structured around five library subject areas:

1. **Books inventory** — titles, authors, genres, and publishers.
2. **Members** — member types, cities, and membership statuses.
3. **Transactions** — borrowing records, issue dates, and fines.
4. **Book reviews** — ratings and comments associated with books and members.
5. **Staff** — departments, designations, and monthly salaries.

The repository contains raw CSV files, a MySQL schema and analysis script, an Excel workbook, a Power BI report and DAX reference, dashboard images, and PDF and PowerPoint outputs. This README describes the intended workflow and does not claim numeric findings that are not documented in the checked-in files.

## Goals and questions

The included SQL and Power BI measures are intended to explore questions such as:

- How large is the catalog, and how are books distributed across genres?
- Which books are borrowed most often, and how does borrowing change over time?
- How many members are active or suspended, and where do they live?
- How much in fines is recorded, and which members or cities account for the most?
- Which books receive the strongest ratings, and which have not been reviewed?
- How do staff counts and salary totals vary by department?
- Which members have never borrowed a book?

## Repository map

| Path | Purpose |
| --- | --- |
| [raw dataset/](raw%20dataset/) | Source CSVs for books, members, reviews, staff, and transactions |
| [SQL_Analysis/Library_database.sql](SQL_Analysis/Library_database.sql) | MySQL database/table definitions and analysis queries |
| [Excel_Analysis/Library_Dataset_Analysis.xlsx](Excel_Analysis/Library_Dataset_Analysis.xlsx) | Excel analysis workbook |
| [powerbi_Analysis/Library_dashbroad.pbix](powerbi_Analysis/Library_dashbroad.pbix) | Power BI report |
| [powerbi_Analysis/Library_DAX_Formulas.txt](powerbi_Analysis/Library_DAX_Formulas.txt) | Reference for 14 DAX measures |
| [Assets/](Assets/) | Dashboard screenshots and visual assets |
| [result/Library_Performance_Analytics.pdf](result/Library_Performance_Analytics.pdf) | PDF report |
| [result/Library_Performance_Analytics.pptx](result/Library_Performance_Analytics.pptx) | Presentation deck |

### Source CSVs

- [Books.csv](raw%20dataset/Books.csv)
- [members.csv](raw%20dataset/members.csv)
- [review.csv](raw%20dataset/review.csv)
- [staff.csv](raw%20dataset/staff.csv)
- [transaction.csv](raw%20dataset/transaction.csv)

## Data model and workflow

The intended relational model connects transactions and reviews to books and members. Staff is analyzed independently.

```mermaid
erDiagram
    BOOKS_INVENTORY {
        string book_ID PK
        string Title
        string Author
        string Genre
        string Publisher
    }
    MEMBERS {
        string Member_ID PK
        string Member_name
        string Member_type
        string City
        string Membership_status
    }
    TRANSACTIONS {
        string Transaction_ID PK
        string Member_ID FK
        string Book_ID FK
        date Issue_Date
        int Fine_Amount_INR
    }
    STAFF {
        string Staff_ID PK
        string Staff_Name
        string Department
        string Designation
        int Monthly_Salary_INR
    }
    BOOK_REVIEWS {
        string Review_ID PK
        string Book_ID FK
        string Member_ID FK
        int Rating
        string Review_Comment
    }
    MEMBERS ||--o{ TRANSACTIONS : borrows
    BOOKS_INVENTORY ||--o{ TRANSACTIONS : is_borrowed
    MEMBERS ||--o{ BOOK_REVIEWS : writes
    BOOKS_INVENTORY ||--o{ BOOK_REVIEWS : receives
```

Intended workflow:

1. Prepare and validate the source CSVs.
2. Create the MySQL schema and tables from the SQL script.
3. Load compatible data while preserving primary and foreign key relationships.
4. Explore the SQL queries and build or refresh Excel and Power BI reports.
5. Share the dashboard visuals and presentation outputs.

The SQL script defines the schema and queries but does not contain CSV import commands. Power BI connection settings and refresh requirements are not documented.

## Analysis coverage

### SQL

[Library_database.sql](SQL_Analysis/Library_database.sql) includes queries for:

- Table previews and headline entity counts
- Books by genre and members by status or city
- Total fines and transactions with fines
- Top issued books and monthly transaction trends
- Highly rated books and books without reviews
- Staff headcount and salary by department
- Members who have never borrowed a book
- Members with the highest recorded fines
- Genre-level borrowing and rating summaries
- Most represented author and highest-fine city
- Highest-paid staff member in each department

### Power BI

[Library_DAX_Formulas.txt](powerbi_Analysis/Library_DAX_Formulas.txt) documents measures for average rating, review count, books, genres, authors, members, active and suspended members, staff salary, staff count, transactions, total fines, average fine, and fine status.

### Excel and presentation outputs

The Excel workbook, dashboard screenshots, PDF report, and PowerPoint presentation are included as portfolio deliverables. See [Deliverables](#deliverables).

## Tools

The repository indicates use of:

- **Microsoft Excel** for workbook analysis
- **MySQL** for relational schema design and SQL analysis
- **Microsoft Power BI** for dashboards and DAX measures
- **CSV** files for source data

Tool versions and detailed data-import or refresh settings are not specified.

## Getting started

### 1. Review and validate the source files

Start with the CSVs in [raw dataset/](raw%20dataset/). Compare each file's columns and key IDs with the SQL table definitions and the data-quality notes below.

### 2. Create the MySQL schema

Open [Library_database.sql](SQL_Analysis/Library_database.sql) in MySQL Workbench or another compatible MySQL client and execute the schema section. It creates a database named `Library_db` and tables for books, members, transactions, staff, and reviews.

The script does not import CSV data. Import files separately after validating their structure and mapping their columns. `Books.csv` appears to have no header row; map its columns explicitly and do not treat its first record as a header.

### 3. Run the SQL analyses

After compatible data has been loaded, execute the query sections in the SQL script. Transaction and review analyses require valid member and book IDs that match the parent tables.

### 4. Open the reporting files

- Open [Library_Dataset_Analysis.xlsx](Excel_Analysis/Library_Dataset_Analysis.xlsx) in Excel.
- Open [Library_dashbroad.pbix](powerbi_Analysis/Library_dashbroad.pbix) in Power BI Desktop.
- If prompted, verify data-source paths and refresh settings. The repository does not document those settings.

## Data quality and reproducibility

A review of the checked-in CSV contents found these mismatches:

| File | Observed contents | Expected from SQL schema | Impact |
| --- | --- | --- | --- |
| [review.csv](raw%20dataset/review.csv) | Member ID, name, type, city, membership status | Review ID, book ID, member ID, rating, review comment | Cannot populate `Book_Reviews`; rating and review analyses cannot be reproduced from this file |
| [transaction.csv](raw%20dataset/transaction.csv) | Staff ID, name, department, designation, monthly salary | Transaction ID, member ID, book ID, issue date, fine amount | Cannot populate `Transactions`; borrowing and fine analyses cannot be reproduced from this file |

[staff.csv](raw%20dataset/staff.csv) also contains staff-shaped records, so check whether its contents are duplicated in `transaction.csv` before using both. The Books CSV appears to contain data rows without a header. The SQL schema expects five book fields.

Some DAX references (for example, `Monthly Salary` and `Fine Amount`) differ from SQL column names (for example, `Monthly_Salary_INR` and `Fine_Amount_INR`). These may be renamed in the Power BI model, but the mapping is not documented.

For reproducible end-to-end analysis, correct the transaction and review source files, validate primary and foreign keys, and document any field-name transformations between SQL and Power BI. Until then, treat transaction and review metrics as intended analyses rather than verified results.

## Deliverables

### Dashboards and visuals

- [Executive overview](Assets/Executive%20overview.jpg.png)
- [Book analysis](Assets/Book%20analysis.png)
- [Transaction analysis](Assets/Transaction%20analysis.png)
- [Review and staff analysis](Assets/Review%20%26%20staff%20analysis.png)
- [Excel dashboard](Assets/excel%20dashboard.png)

### Working files and outputs

- [Excel analysis workbook](Excel_Analysis/Library_Dataset_Analysis.xlsx)
- [Power BI report](powerbi_Analysis/Library_dashbroad.pbix)
- [DAX measure reference](powerbi_Analysis/Library_DAX_Formulas.txt)
- [SQL schema and analysis](SQL_Analysis/Library_database.sql)
- [PDF report](result/Library_Performance_Analytics.pdf)
- [PowerPoint presentation](result/Library_Performance_Analytics.pptx)

## Author

**GitHub:** [@mraltafkhan322-art](https://github.com/mraltafkhan322-art)

The public GitHub profile does not show a separate name, so this README uses the repository owner's handle.
