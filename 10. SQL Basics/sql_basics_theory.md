# SQL Theory — Basic to Advanced

> Notes and examples for SQL from fundamentals through joins, subqueries, CTEs, window functions, transactions and Python integration. Examples are mostly PostgreSQL-compatible unless noted.

---

## 1. Database Basics

- **Database:** organized collection of data.
- **DBMS:** software that manages databases (e.g. PostgreSQL, MySQL, SQLite, Oracle, SQL Server).
- **RDBMS:** a DBMS based on the relational model — data is stored in tables with relationships.
- **SQL:** Structured Query Language — used to define, manipulate and query relational databases.

### Tables, rows, columns
- Table = relation (e.g. `employees`)
- Row = record/tuple
- Column = attribute/field with a data type
- Schema = structure definition of tables, columns, constraints, indexes

### SQL command categories

| Category | Full form | Commands |
|---|---|---|
| DDL | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Data Query Language | `SELECT` |
| DCL | Data Control Language | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

---

## 2. Data Types

- **Integer:** `SMALLINT`, `INT`, `BIGINT`
- **Decimal:** `DECIMAL(p, s)` / `NUMERIC(p, s)` — exact; good for money
- **Float:** `REAL`, `DOUBLE PRECISION` — approximate
- **Character:** `CHAR(n)` fixed length, `VARCHAR(n)` variable length, `TEXT` unlimited
- **Boolean:** `BOOLEAN`
- **Date/time:** `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL`
- **Special:** `UUID`, `JSON`/`JSONB`, `ARRAY`, `BYTEA`/`BLOB`

### Comparisons
- `CHAR` pads with spaces and has fixed length; `VARCHAR` stores variable length up to a limit.
- `INT` is 4 bytes; `BIGINT` is 8 bytes and supports a much larger range.
- `JSON` stores text; `JSONB` stores a binary representation with indexing support and faster operations (PostgreSQL).
- `DECIMAL` is exact; `FLOAT` is approximate and may have rounding errors.

---

## 3. Keys and Constraints

### Keys
- **Primary key:** uniquely identifies each row; cannot be NULL.
- **Foreign key:** column(s) referencing the primary/unique key of another table.
- **Candidate key:** any column set that could be a primary key.
- **Alternate key:** candidate key not chosen as primary key.
- **Composite key:** key made of multiple columns.
- **Natural key:** key based on real-world data (e.g. email, SSN).
- **Surrogate key:** system-generated key (e.g. auto-increment `id`).
- **Super key:** any set of columns that uniquely identifies a row.

### Constraints
```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    salary NUMERIC(10, 2) CHECK (salary >= 0),
    department VARCHAR(50) DEFAULT 'General'
);
```

- `NOT NULL` — value required
- `UNIQUE` — no duplicate values (NULLs typically allowed)
- `CHECK` — value must satisfy a condition
- `DEFAULT` — value used when not supplied
- `PRIMARY KEY` / `FOREIGN KEY` — uniqueness and referential integrity

---

## 4. Basic Queries

```sql
-- Create
INSERT INTO employees (name, department, salary)
VALUES ('Alice', 'Engineering', 65000);

-- Read
SELECT id, name, salary FROM employees;

-- Update
UPDATE employees SET salary = 70000 WHERE id = 1;

-- Delete
DELETE FROM employees WHERE id = 1;
```

### Filtering
```sql
SELECT *
FROM employees
WHERE department = 'Engineering'
  AND salary BETWEEN 50000 AND 80000
  AND name LIKE 'A%'
  AND id NOT IN (1, 2, 3)
  AND manager_id IS NOT NULL;
```

### Sorting and limiting
```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, name ASC
LIMIT 10 OFFSET 0;
```

- `DISTINCT` removes duplicate result rows.
- `LIKE` is case-sensitive in PostgreSQL; `ILIKE` is case-insensitive.
- `%` matches any sequence; `_` matches one character.

---

## 5. SQL Functions

### Aggregate functions
```sql
SELECT COUNT(*), SUM(salary), AVG(salary), MIN(salary), MAX(salary)
FROM employees;
```

### Scalar functions
```sql
SELECT LOWER(name), UPPER(name), LENGTH(name), TRIM(name)
FROM employees;

SELECT ROUND(salary, 1), CEIL(salary), FLOOR(salary), ABS(-10);
```

### Date functions
```sql
SELECT CURRENT_DATE, CURRENT_TIME, CURRENT_TIMESTAMP;
SELECT name, EXTRACT(YEAR FROM joining_date) AS join_year FROM employees;
SELECT joining_date + INTERVAL '30 days' FROM employees;
```

### Conditional functions
```sql
SELECT name,
       CASE
           WHEN salary >= 100000 THEN 'High'
           WHEN salary >= 50000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_band
FROM employees;

SELECT COALESCE(manager_id, 0), NULLIF(department, '') FROM employees;
```

---

## 6. GROUP BY and HAVING

```sql
SELECT department, COUNT(*) AS employee_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC;
```

- `WHERE` filters individual rows **before** grouping.
- `HAVING` filters groups **after** aggregation.
- Every selected non-aggregated column must normally be in `GROUP BY`.

---

## 7. Joins

```sql
-- INNER JOIN: matching rows from both tables
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- LEFT JOIN: all rows from left table + matches from right (NULL if none)
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- RIGHT JOIN: all rows from right table + matches from left
SELECT e.name, d.name AS department
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- FULL OUTER JOIN: all rows from both sides
SELECT e.name, d.name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;

-- SELF JOIN: join a table to itself
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

- `CROSS JOIN`: Cartesian product (every row of A combined with every row of B).
- Join more than 2 tables by chaining `JOIN` clauses.
- `LEFT JOIN ... WHERE right.id IS NULL` finds rows with no match (anti-join).

---

## 8. UNION and Set Operations

```sql
SELECT name FROM employees
UNION
SELECT name FROM managers;

SELECT name FROM employees
UNION ALL
SELECT name FROM managers;

SELECT name FROM employees
INTERSECT
SELECT name FROM managers;

SELECT name FROM employees
EXCEPT
SELECT name FROM managers;
```

- All queries must have the same number of columns and compatible data types.
- `UNION` removes duplicates; `UNION ALL` keeps them.
- `JOIN` combines columns horizontally; `UNION` combines rows vertically.

---

