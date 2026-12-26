# SQL + Python Database — Complete Roadmap

> A complete checklist for SQL from fundamentals to advanced database concepts, plus connecting Python applications to databases.

---

## 1. SQL Fundamentals

- What is SQL?
- What is a database?
- DBMS vs RDBMS
- Relational database concepts
- Tables, rows, columns, schema
- Entity, attribute, relationship
- SQL vs PostgreSQL / MySQL (SQL as a language vs database systems)
- SQL command categories:
  - DDL — Data Definition Language
  - DML — Data Manipulation Language
  - DQL — Data Query Language
  - DCL — Data Control Language
  - TCL — Transaction Control Language
- Basic commands:
  - `CREATE`, `ALTER`, `DROP`, `TRUNCATE`
  - `INSERT`, `SELECT`, `UPDATE`, `DELETE`

---

## 2. SQL Data Types

- Numeric: `INT`, `BIGINT`, `SMALLINT`, `DECIMAL`, `NUMERIC`, `FLOAT`, `REAL`
- Character: `CHAR`, `VARCHAR`, `TEXT`
- Boolean: `BOOLEAN`
- Date/time: `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL`
- Other: `UUID`, `JSON`, `JSONB`, `ARRAY`, `BLOB` / binary data

### Important comparisons
- `CHAR` vs `VARCHAR`
- `INT` vs `BIGINT`
- `SERIAL` vs `BIGSERIAL`
- `JSON` vs `JSONB`
- `DECIMAL` vs `FLOAT`

---

## 3. Keys and Constraints

### Keys
- Primary key
- Foreign key
- Candidate key
- Alternate key
- Super key
- Composite key
- Natural key
- Surrogate key
- Unique key

### Constraints
- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `CHECK`
- `DEFAULT`

---

## 4. Basic SQL Queries

- `SELECT`
- `DISTINCT`
- `WHERE`
- `AND`, `OR`, `NOT`
- `IN`, `NOT IN`
- `BETWEEN`
- `LIKE`, `ILIKE`
- `IS NULL`, `IS NOT NULL`
- Sorting: `ORDER BY`, `ASC`, `DESC`
- Limiting rows: `LIMIT`, `OFFSET`

```sql
SELECT name, salary
FROM employees
WHERE department = 'Engineering'
  AND salary >= 50000
ORDER BY salary DESC
LIMIT 10;
```

---

## 5. SQL Functions

### Aggregate functions
- `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`

### Scalar functions
- String: `LOWER()`, `UPPER()`, `LENGTH()`, `TRIM()`, `SUBSTRING()`, `CONCAT()`, `REPLACE()`
- Numeric: `ROUND()`, `CEIL()`, `FLOOR()`, `ABS()`

### Date functions
- `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP`
- Date arithmetic (`DATE + INTERVAL`, `EXTRACT`, etc.)

### Conditional functions
- `CASE`
- `COALESCE()`
- `NULLIF()`

---

## 6. GROUP BY and HAVING

- `GROUP BY`
- `HAVING`
- Aggregation per group
- Grouping by multiple columns
- `WHERE` vs `HAVING` (row filtering vs group filtering)

### Practical problems
- Average salary by department
- Number of employees per department
- Departments with more than 2 employees
- Department with the highest average salary

---

## 7. SQL Joins

- `INNER JOIN`
- `LEFT JOIN` / `LEFT OUTER JOIN`
- `RIGHT JOIN` / `RIGHT OUTER JOIN`
- `FULL OUTER JOIN`
- `CROSS JOIN`
- `SELF JOIN`
- Joining multiple tables (3+)
- `JOIN` vs `UNION`
- Understanding join conditions and duplicate rows

---

## 8. UNION and Set Operations

- `UNION` (removes duplicates)
- `UNION ALL` (keeps duplicates)
- `INTERSECT`
- `EXCEPT`
- Column count/type compatibility rules
- JOIN vs UNION

---

## 9. Subqueries

- What is a subquery?
- Scalar subquery
- Single-row subquery
- Multi-row subquery
- Subquery in `WHERE`, `FROM`, and `SELECT`
- Correlated vs non-correlated subqueries
- `EXISTS` / `NOT EXISTS`
- `IN` with subqueries

### Practical problems
- Employees earning above average
- Second-highest salary
- Department of the least-paid employee
- Customers whose order value is above average

---

## 10. Common Table Expressions (CTE)

- What is a CTE?
- `WITH ... AS (...)`
- CTE vs subquery
- Multiple CTEs
- Recursive CTE (`WITH RECURSIVE`)
- CTE with `SELECT`, `INSERT`, `UPDATE`, `DELETE`

```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, d.avg_salary
FROM employees e
JOIN dept_avg d ON e.department = d.department
WHERE e.salary > d.avg_salary;
```

---

## 11. Window Functions

- `OVER()`
- `PARTITION BY`
- `ORDER BY` inside `OVER`
- Frames (`ROWS BETWEEN ...`, `RANGE BETWEEN ...`)

### Functions
- `ROW_NUMBER()`
- `RANK()`
- `DENSE_RANK()`
- `LAG()`, `LEAD()`
- `FIRST_VALUE()`, `LAST_VALUE()`
- `NTILE()`, running sums with `SUM() OVER(...)`

### Practical problems
- Second-highest employee per department
- Rank employees by salary
- Highest salary per department
- Running salary total
- Previous/next employee's salary using `LAG`/`LEAD`
- Difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK`

---

## 12. Database Design

- Entity, attribute, relationship
- Cardinality
- ER diagrams
- One-to-one, one-to-many, many-to-many
- Junction / associative table for many-to-many
- Primary/foreign key placement
- Designing a normalized schema

---

## 13. Normalization

- Data redundancy
- Insert anomaly, update anomaly, delete anomaly
- Functional dependency
- Partial dependency
- Transitive dependency

### Normal forms
- 1NF
- 2NF
- 3NF
- BCNF
- 4NF
- 5NF

Master the progression through 1NF → 2NF → 3NF, especially transitive dependency.

---

## 14. Views

- What is a view?
- Why use views?
- Creating views: `CREATE VIEW`
- Updating and dropping views: `CREATE OR REPLACE VIEW`, `DROP VIEW`
- Types of views
- Materialized views
- View vs table
- View vs materialized view

---

## 15. Indexing

- What is indexing and why use it?
- How indexes work (B-tree, hash)
- Advantages and disadvantages
- B-tree index
- Hash index
- Composite index
- Unique index
- Partial index
- Functional/expression index
- Clustered vs non-clustered index concepts
- When to use and when to avoid indexes
- Indexes and write performance

---

## 16. Query Optimization

- Query execution flow
- Query planner and optimizer
- `EXPLAIN`
- `EXPLAIN ANALYZE`
- Sequential scan vs index scan
- Query cost
- Query optimization techniques
- Avoiding unnecessary columns, joins and repeated subqueries
- Using indexes effectively

---

## 17. Transactions

- What is a transaction?
- ACID properties:
  - Atomicity
  - Consistency
  - Isolation
  - Durability
- `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`
- TCL statements
- Isolation levels
- Concurrency anomalies:
  - Dirty read
  - Non-repeatable read
  - Phantom read
  - Lost update
- Locks and deadlocks

---

## 18. Stored Procedures

- What is a stored procedure?
- Creating and calling procedures
- Parameters: `IN`, `OUT`, `INOUT`
- Procedure vs function
- Advantages and disadvantages
- Practical procedural business logic

### Practicals
- Increase salary by 10%
- Increase salary for a specific department
- Exclude a department
- Generate a department salary report

---

## 19. SQL Functions / User-Defined Functions

- User-defined function (UDF)
- Scalar function
- Returning values
- Function parameters
- Function vs stored procedure
- Practical: calculate total salary of employees not assigned to a project

---

## 20. Triggers

- What is a trigger?
- Why triggers are used
- `BEFORE` / `AFTER` triggers
- `INSERT`, `UPDATE`, `DELETE` triggers
- Row-level vs statement-level triggers
- Trigger function
- Advantages and disadvantages
- Practical: prevent salary from being less than 1000

---

## 21. Referential Integrity

- Foreign key
- Parent/child tables
- `ON DELETE` and `ON UPDATE`
- Actions:
  - `CASCADE`
  - `SET NULL`
  - `SET DEFAULT`
  - `RESTRICT`
  - `NO ACTION`

---

## 22. DELETE vs TRUNCATE vs DROP

Understand deeply:

| Command | Removes | `WHERE` allowed? | Transaction / rollback | Speed |
|---|---|---|---|---|
| `DELETE` | Rows | Yes | Yes (transactional) | Slower |
| `TRUNCATE` | All rows | No | Varies by DBMS | Faster |
| `DROP` | Table structure + data | No | Varies by DBMS | Fast |

- What gets removed?
- Can `WHERE` be used?
- Transaction behavior
- When to use each

---

## 23. SQL Security

- SQL injection
- How SQL injection happens
- Parameterized queries and prepared statements
- SQL escaping
- Why string concatenation is dangerous
- Principle of least privilege
- Database users and roles
- Permissions
- `GRANT` and `REVOKE`

---

## 24. Python + SQL Connection ⭐⭐⭐⭐⭐

- Why connect Python to a database?
- Database drivers
- DB-API 2.0
- Connection, cursor
- Executing SQL
- Fetching results
- Transactions
- Closing connections

```text
Python → Database Driver → Connection → Cursor → SQL Query → Database → Result → Python
```

---

## 25. Python PostgreSQL Connection

Learn a PostgreSQL driver such as `psycopg`:

- `psycopg.connect(...)`
- Connection and cursor
- `execute()`, `fetchone()`, `fetchmany()`, `fetchall()`
- `commit()`, `rollback()`, `close()`

```python
import psycopg

with psycopg.connect("dbname=testdb user=postgres password=secret") as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM employees")
        rows = cur.fetchall()
        for row in rows:
            print(row)
```

---

## 26. Python CRUD with SQL

Practice all four operations:

```python
# Create
cur.execute(
    "INSERT INTO employees (name, salary) VALUES (%s, %s)",
    ("John", 50000),
)

# Read
cur.execute("SELECT * FROM employees")
rows = cur.fetchall()

# Update
cur.execute(
    "UPDATE employees SET salary = %s WHERE id = %s",
    (60000, 1),
)

# Delete
cur.execute("DELETE FROM employees WHERE id = %s", (1,))
```

---

## 27. Parameterized Queries ⭐⭐⭐⭐⭐

Never do this:

```python
query = f"SELECT * FROM users WHERE username = '{username}'"
```

Do this instead:

```python
cur.execute(
    "SELECT * FROM users WHERE username = %s",
    (username,),
)
```

Understand:
- Parameterized query
- Prepared statement
- SQL injection
- Untrusted user input
- Safe query construction
- Driver-specific placeholders (`%s`, `?`, `:name`)

---

## 28. Python Transactions

Learn `connection.commit()` and `connection.rollback()`:

```text
BEGIN
  ↓
SQL operations
  ↓
Success?
 ├── YES → COMMIT
 └── NO  → ROLLBACK
```

Practical: transfer money from Account A to Account B — both updates must succeed or neither should.

---

## 29. Python Exception Handling with Database

```python
try:
    # database operations
    ...
except Exception as exc:
    # handle errors, rollback if needed
    ...
finally:
    # close cursor/connection
    ...
```

Understand:
- Database errors
- Connection errors
- SQL errors
- Rollback on failure
- Closing resources

---

## 30. Context Managers

- Using `with` for connections and cursors
- Why `with` is useful
- Automatic cleanup
- Connection context
- Cursor context
- Exception handling inside `with`

---

## 31. Python Database Modules / Drivers

- `sqlite3` (built into Python)
- PostgreSQL drivers: `psycopg`, `psycopg2`
- MySQL drivers: `mysql-connector-python`, `PyMySQL`
- ODBC
- DB-API 2.0
- Choose the right driver for the database

---

## 32. Python + SQL Architecture

```text
Python Application
       ↓
Database Driver
       ↓
Connection
       ↓
Cursor
       ↓
SQL
       ↓
Database
```

Understand: client, server, connection, cursor, query, result set, transaction.

---

## 33. Connection Management

- Connection pooling
- Why connection pooling is needed
- Opening and closing connections
- Reusing connections
- Connection limits
- Connection timeouts
- Database credentials
- Environment variables

---

## 34. Python + SQL Security

- Parameterized queries
- SQL injection prevention
- Password hashing
- Never store plaintext passwords
- Environment variables and secret management
- Database permissions
- Least privilege
- Secure connection credentials

---

## 35. Python + SQL Practical Projects

### Beginner
1. Student database
2. Employee database
3. Customer database
4. Library database

### Intermediate
5. Employee management system
6. Student management system
7. Bank account system
8. Inventory management system

### Advanced
9. Python + PostgreSQL CRUD application
10. Transaction-based money transfer
11. Employee salary management
12. Customer order management
13. Python reporting system using CTE/window functions
14. Python application using stored procedures
15. Python application using transactions and rollback
