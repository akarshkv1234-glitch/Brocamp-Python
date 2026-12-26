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

## 9. Subqueries

A subquery is a query inside another query.

```sql
-- Scalar subquery
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- IN with subquery
SELECT name FROM employees
WHERE department_id IN (
    SELECT id FROM departments WHERE location = 'Kochi'
);

-- Subquery in FROM
SELECT department, avg_salary
FROM (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
) AS dept_stats
WHERE avg_salary > 60000;

-- Correlated subquery
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department
);

-- EXISTS
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);
```

- **Non-correlated subquery:** independent of the outer query; runs once.
- **Correlated subquery:** references the outer query; may run per outer row.

---

## 10. CTEs — Common Table Expressions

```sql
WITH high_earners AS (
    SELECT id, name, salary, department
    FROM employees
    WHERE salary > 60000
)
SELECT department, COUNT(*) AS count
FROM high_earners
GROUP BY department;
```

### Multiple CTEs
```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
),
above_avg AS (
    SELECT e.name, e.salary, d.avg_salary
    FROM employees e
    JOIN dept_avg d ON e.department = d.department
    WHERE e.salary > d.avg_salary
)
SELECT * FROM above_avg;
```

### Recursive CTE
```sql
WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT * FROM nums;
```

CTEs make complex queries readable and can be referenced by name. They are not always materialized; behavior depends on the database.

---

## 11. Window Functions

Window functions perform calculations across a set of rows related to the current row without collapsing rows like `GROUP BY`.

```sql
SELECT name, department, salary,
       ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
       RANK()       OVER (PARTITION BY department ORDER BY salary DESC) AS rank,
       DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank,
       LAG(salary)  OVER (PARTITION BY department ORDER BY salary) AS prev_salary,
       SUM(salary)  OVER (PARTITION BY department ORDER BY salary) AS running_total
FROM employees;
```

### Ranking differences
For salaries `[100, 100, 90]`:
- `ROW_NUMBER()` → 1, 2, 3 (unique)
- `RANK()` → 1, 1, 3 (ties share rank, gaps)
- `DENSE_RANK()` → 1, 1, 2 (ties share rank, no gaps)

### Top-N per group
```sql
WITH ranked AS (
    SELECT name, department, salary,
           ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn <= 2;
```

---

## 12. Database Design & ER Diagrams

- **Entity:** real-world object (Student, Course).
- **Attribute:** property of an entity (name, email).
- **Relationship:** association between entities.
- **Cardinality:** one-to-one, one-to-many, many-to-many.

Many-to-many is implemented with a **junction/associative table**:

```text
students ──< enrollments >── courses
```

---

## 13. Normalization

Normalization reduces redundancy and anomalies.

- **Insert anomaly:** cannot insert data without unrelated data.
- **Update anomaly:** same data repeated in many places; partial update causes inconsistency.
- **Delete anomaly:** deleting one fact accidentally removes unrelated facts.

### Normal forms
- **1NF:** atomic values; no repeating groups.
- **2NF:** 1NF + no partial dependency on part of a composite key.
- **3NF:** 2NF + no transitive dependency (non-key attribute depending on another non-key attribute).
- **BCNF:** every determinant is a candidate key.
- **4NF/5NF:** multivalued and join dependencies (advanced).

---

## 14. Views

```sql
CREATE VIEW high_salary_employees AS
SELECT id, name, salary FROM employees WHERE salary > 60000;

SELECT * FROM high_salary_employees;
DROP VIEW high_salary_employees;
```

- A **view** is a stored query; it does not store the data separately (unless materialized).
- **Materialized view** stores the result physically and must be refreshed.
- Views can simplify complex queries and restrict access to columns/rows.

---

## 15. Indexing

An index speeds up lookups at the cost of extra storage and slower writes.

```sql
CREATE INDEX idx_employees_department ON employees(department);
CREATE UNIQUE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_employees_lower_name ON employees(LOWER(name));
```

- **B-tree:** default; good for equality and ranges.
- **Hash:** equality lookups only.
- **Composite index:** multiple columns; column order matters.
- **Partial index:** index only rows matching a condition.
- **Expression/functional index:** index on an expression.
- **Clustered index:** determines physical row order (implementation varies by DB; PostgreSQL uses heap + CLUSTER).
- **Non-clustered index:** separate structure with pointers to rows.
- Avoid indexing every column; low-selectivity columns and tiny tables benefit less.

---

## 16. Query Optimization

```sql
EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';
EXPLAIN ANALYZE SELECT * FROM employees WHERE department = 'Engineering';
```

- **Sequential scan:** reads the whole table.
- **Index scan:** uses an index.
- Look for slow operations, repeated subqueries, unnecessary columns and missing indexes.
- Use `EXPLAIN ANALYZE` to see actual runtime and row estimates.
- Keep statistics updated (`ANALYZE`).

---

## 17. Transactions

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- On failure:
ROLLBACK;
```

### ACID
- **Atomicity:** all or nothing
- **Consistency:** valid states only
- **Isolation:** concurrent transactions don't interfere improperly
- **Durability:** committed data survives crashes

### Isolation levels and anomalies
| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | No | Possible | Possible |
| REPEATABLE READ | No | No | Possible (depends on DB) |
| SERIALIZABLE | No | No | No |

- **Dirty read:** reading uncommitted data.
- **Non-repeatable read:** same row gives different value on re-read.
- **Phantom read:** new rows appear in a repeated range query.
- **Lost update:** two transactions overwrite each other.

`SAVEPOINT` allows partial rollback:
```sql
SAVEPOINT sp1;
-- statements
ROLLBACK TO SAVEPOINT sp1;
```

---

## 18. Stored Procedures, Functions and Triggers

### Stored procedure (PostgreSQL example)
```sql
CREATE OR REPLACE PROCEDURE raise_salary(dept VARCHAR, pct NUMERIC)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE employees
    SET salary = salary * (1 + pct / 100)
    WHERE department = dept;
END;
$$;

CALL raise_salary('Engineering', 10);
```

### Function
```sql
CREATE OR REPLACE FUNCTION count_employees()
RETURNS BIGINT
LANGUAGE sql AS $$
    SELECT COUNT(*) FROM employees;
$$;

SELECT count_employees();
```

- Function returns a value and can be used inside SQL expressions.
- Procedure performs actions and is called with `CALL`.

### Trigger
```sql
CREATE OR REPLACE FUNCTION validate_salary()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.salary < 1000 THEN
        RAISE EXCEPTION 'Salary cannot be less than 1000';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_salary
BEFORE INSERT OR UPDATE ON employees
FOR EACH ROW EXECUTE FUNCTION validate_salary();
```

- `BEFORE`/`AFTER` triggers run before/after an operation.
- Row-level triggers run once per affected row; statement-level once per statement.

---

## 19. Referential Integrity

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

- `CASCADE` — delete/update related rows automatically
- `SET NULL` — set referencing column to NULL
- `SET DEFAULT` — set referencing column to default
- `RESTRICT` / `NO ACTION` — prevent the operation if referenced rows exist

---

## 20. DELETE vs TRUNCATE vs DROP

- `DELETE FROM table WHERE ...;` — deletes selected rows, fires triggers, can be rolled back in many DBs, slower on large tables.
- `TRUNCATE TABLE table;` — removes all rows, cannot use `WHERE`, faster, resets identity if requested (`RESTART IDENTITY`), usually cannot be rolled back in some DBs.
- `DROP TABLE table;` — removes the table structure and all data.

---

## 21. SQL Security

### SQL Injection
Unsafe:
```python
query = f"SELECT * FROM users WHERE username = '{username}'"
```

If `username` is `' OR '1'='1`, the query returns all users.

Safe:
```python
cur.execute("SELECT * FROM users WHERE username = %s", (username,))
```

- Always use parameterized queries/prepared statements.
- Never concatenate user input into SQL strings.
- Use database roles and least privilege.
- `GRANT` permissions; `REVOKE` when no longer needed.

---

## 22. Python + SQL (DB-API)

```python
import sqlite3

conn = sqlite3.connect("app.db")
cur = conn.cursor()

cur.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
)
""")

cur.execute("INSERT INTO users (name) VALUES (?)", ("Alice",))
conn.commit()

cur.execute("SELECT id, name FROM users")
rows = cur.fetchall()
for row in rows:
    print(row)

cur.close()
conn.close()
```

### PostgreSQL with psycopg
```python
import psycopg

with psycopg.connect("dbname=mydb user=postgres password=secret") as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM employees WHERE salary > %s", (50000,))
        for row in cur.fetchall():
            print(row)
    conn.commit()
```

### Python transaction pattern
```python
try:
    with conn.transaction():
        cur.execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (100, 1))
        cur.execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (100, 2))
except Exception:
    print("Transaction failed and was rolled back")
```

---

## 23. Quickly Remember

- `WHERE` filters rows; `HAVING` filters groups.
- `JOIN` adds columns; `UNION` adds rows.
- `ROW_NUMBER` unique; `RANK` gaps; `DENSE_RANK` no gaps.
- `DELETE` rows; `TRUNCATE` all rows; `DROP` table.
- Indexes speed reads, slow writes.
- Parameterized queries prevent SQL injection.
- `COMMIT` saves; `ROLLBACK` undoes.
