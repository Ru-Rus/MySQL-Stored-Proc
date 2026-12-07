# MySQL Stored Procedures & Functions

[![MySQL](https://img.shields.io/badge/MySQL-Stored%20Routines-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![SQL](https://img.shields.io/badge/Language-SQL-0EA5E9?style=flat-square)]()

A lightweight collection of reusable **MySQL** stored procedures and scalar utility functions for string sanitization, numeric validation, and controlled table cleanup.

## Included Routines

| File | Type | Purpose |
| :--- | :--- | :--- |
| [`Mysql Stored Proc/alphanum.sql`](./Mysql%20Stored%20Proc/alphanum.sql) | `FUNCTION` | Strips non-alphanumeric characters from a string, preserving letters, digits, and spaces. |
| [`Mysql Stored Proc/IsNumeric.sql`](./Mysql%20Stored%20Proc/IsNumeric.sql) | `FUNCTION` | Validates whether a string matches a signed integer or decimal pattern via `REGEXP`. |
| [`Mysql Stored Proc/clearData.sql`](./Mysql%20Stored%20Proc/clearData.sql) | `PROCEDURE` | Cursor-based transactional cleanup that truncates/clears tables in a target schema while skipping tables listed in `table_no_clear`. |

## Execution Flow (`clearData`)

```mermaid
flowchart LR
  Start["CALL clearData()"] --> Cursor["Query INFORMATION_SCHEMA.TABLES\n(exclude table_no_clear)"]
  Cursor --> Loop["Iterate target tables"]
  Loop --> Exec["Clear table inside transaction"]
  Exec -->|SQLEXCEPTION| Rollback["Set _rollback = 1 & ROLLBACK"]
  Exec -->|Success| Commit["COMMIT"]
```

## Notes on `DEFINER` & Privileges

The scripts currently include `DEFINER='root'@'%'`. Before running in production or shared environments:
1. **Recommended:** Remove the `DEFINER=\`root\`@\`%\`` clause (or replace it with a dedicated least-privilege database user) so MySQL uses the invoking account or a scoped service account.
2. **Local development only (not for production):** If you need a local `root@%` user on an isolated dev instance:

```sql
CREATE USER 'root'@'%' IDENTIFIED BY 'yourpassword';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```
