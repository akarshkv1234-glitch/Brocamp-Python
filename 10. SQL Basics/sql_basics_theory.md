# SQL Basics — A Readable Theory Guide

This guide explains the SQL basics (sections 1–8) in plain language, with examples you can run. It pairs with [`sql_basics_roadmap.md`](./sql_basics_roadmap.md) (what to learn in order) and [`sql_basics_practicals.md`](./sql_basics_practicals.md) (Levels 1–8 practice).

Examples are mostly PostgreSQL-compatible unless noted. SQLite and MySQL differ in a few small ways (for example `ILIKE` is PostgreSQL-specific; SQLite supports `LIKE` case-insensitively for ASCII by default).

## How to Study This File

1. **Read one section, run every example**, and change one thing to see what happens.
2. **Use the `employees` table from `sql_basics_practicals.md`.** Create it once and reuse it for every section.
3. **Predict before you run.** Write down the columns and approximate number of rows you expect, then compare.
4. **Draw tables for joins and grouping.** For a join, circle matching keys; for `GROUP BY`, list the groups first, then the calculation per group.
5. **Do not memorize syntax blindly.** Ask "what is one row in the result?" — that answers most SQL questions.

> **Logical order of a SELECT query:**
> ```text
> FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT / OFFSET
> ```
> You write `SELECT` first, but the database evaluates the clauses roughly in this order. This is why `WHERE` cannot use aggregate results (use `HAVING`) and why column aliases defined in `SELECT` are often usable in `ORDER BY` but not in `WHERE`.

---

## 1. Database Basics

- **Database:** organized collection of data.
- **DBMS:** software that manages databases (for example PostgreSQL, MySQL, SQLite, Oracle, SQL Server).
- **RDBMS:** a DBMS based on the relational model — data is stored in tables with relationships.
- **SQL:** Structured Query Language — used to define, manipulate and query relational databases.

### Tables, rows, columns
- **Table** = relation (for example `employees`)
- **Row** = record/tuple
- **Column** = attribute/field with a data type
- **Schema** = structure definition of tables, columns, constraints, indexes

**How to understand it:** think of a table as a spreadsheet with strict column rules. Each row is one entity (one employee); each column is one property (name, salary). The schema is the design document the database enforces — column names, types, keys and constraints.

### SQL command categories

| Category | Full form | Commands |
|---|---|---|
| DDL | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Data Query Language | `SELECT` |
| DCL | Data Control Language | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

**Memory aid:** DDL changes the shape of the database; DML changes the data inside it; DQL asks questions; DCL controls who can do things; TCL controls whether changes are saved or undone.

**Note on SQL vs PostgreSQL/MySQL:** SQL is the standard language; PostgreSQL and MySQL are database systems that implement it with their own extensions, data types and functions. Basic `SELECT`/`JOIN`/`GROUP BY` are similar across all of them.

**Small experiment:**
```sql
CREATE TABLE demo (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO demo VALUES (1, 'Alice');
SELECT * FROM demo;
UPDATE demo SET name = 'Alicia' WHERE id = 1;
DELETE FROM demo WHERE id = 1;
DROP TABLE demo;
```

---

## 2. Data Types

Data types decide what a column can store and how the database compares/sorts it.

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

**Plain-language guidance:**
- Use `NUMERIC(10,2)` / `DECIMAL(10,2)` for money (exact to the cent). Never store money in `FLOAT` if exact totals matter.
- Use `INT` unless you expect more than about 2.1 billion rows; then `BIGINT`.
- Use `VARCHAR(n)` for bounded text like names/codes, `TEXT` for unlimited text like descriptions.
- Use `TIMESTAMPTZ` for timestamps in applications that span time zones; it stores a UTC instant.
- Use `JSONB` if you need to query/index inside JSON documents; `JSON` if you just store and retrieve the raw text.

**Small experiment:**
```sql
CREATE TABLE type_demo (
    id SERIAL PRIMARY KEY,
    label CHAR(5),
    title VARCHAR(5),
    amount NUMERIC(8,2),
    ratio REAL,
    payload JSONB,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO type_demo (label, title, amount, ratio, payload)
VALUES ('ab', 'hello', 12.50, 0.1, '{"ok": true}');
SELECT id, label, length(label), title, length(title), amount, ratio, payload->>'ok' FROM type_demo;
```
Notice `label` is padded to 5 characters while `title` keeps its actual length.

---

## 3. Keys and Constraints

**Keys identify rows and link tables; constraints are rules the database enforces automatically.**

### Keys
- **Primary key:** uniquely identifies each row; cannot be NULL.
- **Foreign key:** column(s) referencing the primary/unique key of another table.
- **Candidate key:** any column set that could be a primary key.
- **Alternate key:** candidate key not chosen as primary key.
- **Composite key:** key made of multiple columns.
- **Natural key:** key based on real-world data (for example email, SSN).
- **Surrogate key:** system-generated key (for example auto-increment `id`).
- **Super key:** any set of columns that uniquely identifies a row.

**How to understand it:** a super key is any unique identifier; a candidate key is a minimal one; the primary key is the candidate key you select. The others become alternate keys. Natural keys come from the domain; surrogate keys are generated by the database.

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

**Foreign key example:**
```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE staff (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id INT REFERENCES departments(id)
);
```
Trying to insert a `staff` row with a `department_id` that does not exist in `departments` fails. You also cannot delete a referenced department unless you define an `ON DELETE` action (covered in SQL Advanced).

**Study tip:** for each constraint, try to violate it and read the database's error message. That is the fastest way to understand what it enforces.

---

## 4. Basic Queries

`SELECT` retrieves data. It is the command you will use most, and it is read-only.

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

**Important:** `UPDATE` and `DELETE` without `WHERE` affect **every row**. Always test the condition with a `SELECT` first.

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

- `=` checks equality; `<>` or `!=` checks inequality.
- `AND` requires all conditions; `OR` requires at least one; `NOT` negates. Use parentheses with mixed `AND`/`OR`.
- `BETWEEN a AND b` is inclusive.
- `LIKE`/`ILIKE` match patterns: `%` = zero or more characters, `_` = exactly one character. In PostgreSQL `LIKE` is case-sensitive; `ILIKE` is case-insensitive.
- `IN (...)` matches any value in the list; `NOT IN (...)` excludes them (careful with `NULL`s).
- `IS NULL` / `IS NOT NULL` test missing values; `= NULL` never works as expected.

### Sorting and limiting
```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, name ASC
LIMIT 10 OFFSET 0;
```

- `ORDER BY` sorts by one or more columns; `ASC` is the default, `DESC` reverses.
- When values tie on the first column, the next column breaks the tie.
- `LIMIT 10 OFFSET 0` returns 10 rows after skipping 0; `OFFSET 20` skips the first 20 (useful for pagination).
- `DISTINCT` removes duplicate result rows: `SELECT DISTINCT department FROM employees;`.

**Study tip:** after writing a query with `WHERE`, first replace `SELECT *` with `SELECT COUNT(*)` and check the number of rows. Then inspect the rows.

---

## 5. SQL Functions

Functions compute values row by row or across rows. They can make queries cleaner and move simple logic into the database.

### Aggregate functions
Aggregates collapse multiple rows into one value.
```sql
SELECT COUNT(*), SUM(salary), AVG(salary), MIN(salary), MAX(salary)
FROM employees;
```
- `COUNT(*)` counts all rows; `COUNT(column)` counts non-null values in that column.
- `SUM`, `AVG`, `MIN`, `MAX` compute across all rows (or across each group when `GROUP BY` is used).
- `AVG` ignores `NULL`s; `COUNT(*)` includes rows with nulls.

### Scalar functions
Scalar functions transform each row's value.
```sql
SELECT LOWER(name), UPPER(name), LENGTH(name), TRIM(name)
FROM employees;

SELECT ROUND(salary, 1), CEIL(salary), FLOOR(salary), ABS(-10);
```
- Text: `LOWER`, `UPPER`, `LENGTH`, `TRIM`, `SUBSTRING`, `CONCAT`, `REPLACE`.
- Numeric: `ROUND`, `CEIL`, `FLOOR`, `ABS`.

### Date functions
```sql
SELECT CURRENT_DATE, CURRENT_TIME, CURRENT_TIMESTAMP;
SELECT name, EXTRACT(YEAR FROM joining_date) AS join_year FROM employees;
SELECT joining_date + INTERVAL '30 days' FROM employees;
```
- `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` give the current date/time.
- `EXTRACT(part FROM date)` gets a component (year, month, day, etc.).
- `date + INTERVAL '30 days'` does date arithmetic; subtracting dates can produce an interval.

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
- `CASE WHEN ... THEN ... ELSE ... END` chooses a value based on conditions; it can return text or numbers.
- `COALESCE(a, b, ...)` returns the first non-null argument — useful for fallback values.
- `NULLIF(a, b)` returns `NULL` when `a = b`, otherwise `a` — useful to convert empty strings or sentinel values to `NULL`.

**Study tip:** use `CASE` to create categories, `COALESCE` to replace missing values, and `NULLIF` to clean data before calculations.

---

## 6. GROUP BY and HAVING

**Plain-language idea:** `GROUP BY` puts rows into groups with the same value(s); aggregate functions then calculate one result per group. `HAVING` filters the groups after the calculation.

```sql
SELECT department, COUNT(*) AS employee_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC;
```

**How to read this query:**
1. `FROM employees` — source table.
2. `GROUP BY department` — one group per department.
3. `SELECT department, COUNT(*), AVG(salary)` — one output row per department.
4. `HAVING AVG(salary) > 50000` — keep only groups whose average salary exceeds 50000.
5. `ORDER BY avg_salary DESC` — sort the remaining groups.

**Rules to remember:**
- `WHERE` filters individual rows **before** grouping.
- `HAVING` filters groups **after** aggregation.
- Every selected non-aggregated column must normally be in `GROUP BY`. `SELECT name, department, COUNT(*) FROM employees GROUP BY department` is invalid because `name` is not grouped or aggregated.
- Grouping by multiple columns: `GROUP BY department, city` makes one group per (department, city) pair.
- Filtering in `WHERE` before grouping is usually more efficient than filtering with `HAVING` after, when the condition does not involve an aggregate.

**Practical problems to try:**
- Average salary by department
- Number of employees per department
- Departments with more than 2 employees
- Department with the highest average salary

**Common mistake:** putting `WHERE AVG(salary) > 50000` — this fails because `WHERE` runs before aggregation. Use `HAVING`.

---

## 7. Joins

**Plain-language idea:** tables are split into related pieces; joins reconnect them by matching keys. Choose the join type based on which unmatched rows you want to keep.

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

**How to understand each join:**
- **INNER JOIN:** only rows where the join condition matches in both tables. If an employee has no matching department, it disappears from the result.
- **LEFT JOIN:** every row from `employees` appears; if there is no matching department, the department columns are `NULL`.
- **RIGHT JOIN:** every row from `departments` appears; unmatched department rows have `NULL` employee columns.
- **FULL OUTER JOIN:** every row from both sides; unmatched sides are filled with `NULL`.
- **SELF JOIN:** use two aliases of the same table (`e` for employee, `m` for manager) and join `e.manager_id = m.id`.
- **CROSS JOIN:** Cartesian product (every row of A combined with every row of B). Useful rarely; usually a mistake if you forget the join condition.
- **Aliases** (`employees e`) make queries shorter and let you join the same table twice.
- **Joining more than 2 tables:** chain `JOIN` clauses, each with its own `ON`.
- **Anti-join:** `LEFT JOIN ... WHERE right.id IS NULL` finds left rows with no match on the right.
- **Duplicate rows:** if one row on the left matches several on the right, you get several output rows. Use `DISTINCT`, grouping or filtering depending on the goal.

**Worked example (inner vs left):**
```sql
-- Suppose departments has 'Engineering' and 'Research', and no employee is in Research.
-- INNER JOIN returns only Engineering employees.
-- LEFT JOIN returns all employees, with NULL department for employees whose d.id is missing.
-- RIGHT JOIN returns all departments, including Research with NULL employee.
```

**Study tip:** draw the two tables and draw an arrow for each matching key. Then say which rows survive in each join type.

---

## 8. UNION and Set Operations

**Plain-language idea:** set operations stack rows from two queries. Unlike joins, they combine rows vertically, not columns horizontally.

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

**How to understand them:**
- `UNION` combines both results and removes duplicates.
- `UNION ALL` combines both results and keeps duplicates (faster because no deduplication).
- `INTERSECT` returns rows that appear in both results.
- `EXCEPT` returns rows in the first result that do not appear in the second.
- **Compatibility rules:** all queries must have the same number of columns with compatible data types. Column names come from the first `SELECT`. `ORDER BY` applies to the final combined result (in most databases, place it at the end).
- **JOIN vs UNION:** `JOIN` combines columns of related tables side by side (horizontal, based on a condition); `UNION` combines rows from two queries on top of each other (vertical). Use `JOIN` when each output row needs columns from multiple tables; use `UNION` when you need one list built from two similar queries.
- `UNION` removes duplicates using all selected columns; `UNION ALL` preserves them and is usually the better choice when duplicates are expected or already excluded.

**Study tip:** write two queries that return the same column (`name`) — for example employees with salary > 60000 and employees with experience > 5 years — and compare `UNION` vs `UNION ALL`. Include a row that appears in both to see the difference.

---

## Quick Revision

- `SELECT` asks; `WHERE` filters rows; `GROUP BY` groups; `HAVING` filters groups; `ORDER BY` sorts; `LIMIT`/`OFFSET` pages.
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` aggregate; `CASE`, `COALESCE`, `NULLIF` handle conditional logic.
- `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`, `SELF` joins — know which rows survive.
- `UNION` stacks rows and removes duplicates; `UNION ALL` keeps duplicates; `INTERSECT`/`EXCEPT` compare sets.
- `DECIMAL` is exact, `FLOAT` is approximate; `CHAR` is fixed length, `VARCHAR` is variable; `JSON` is text, `JSONB` is binary/indexable.
- Keys identify and connect rows; constraints enforce rules.

---

## Final Checkpoint

You are ready for SQL Advanced when you can, without notes:

- Explain database, DBMS, RDBMS, SQL, table, row, column, schema and the five command categories.
- Pick suitable data types and explain `CHAR` vs `VARCHAR`, `INT` vs `BIGINT`, `DECIMAL` vs `FLOAT`, `JSON` vs `JSONB`.
- Name and distinguish all key types and write a `CREATE TABLE` with `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, primary and foreign keys.
- Write queries using filtering, `DISTINCT`, sorting and `LIMIT`/`OFFSET`, and predict the output.
- Use aggregate, scalar, date and conditional functions.
- Explain `GROUP BY` and `HAVING`, write group summaries and explain why `WHERE` vs `HAVING` matters.
- Write and explain inner, left, right, full outer, cross and self joins, including a 3-table join.
- Use `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT`, and explain `JOIN` vs `UNION`.
- Complete Levels 1–8 in [`sql_basics_practicals.md`](./sql_basics_practicals.md).
