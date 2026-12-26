# SQL Advanced — A Readable Study Roadmap

This roadmap continues from `10. SQL Basics/sql_basics_roadmap.md`. It covers advanced SQL (sections 9–23) and connecting Python applications to databases (sections 24–35).

**Companion files:**
- **Theory and examples:** [`sql_advanced_theory.md`](./sql_advanced_theory.md)
- **Practice (Levels 9–21):** [`sql_advanced_practicals.md`](./sql_advanced_practicals.md)

## How to Study This Roadmap

1. **Finish SQL Basics first.** You need joins, grouping, aggregates and subquery thinking before window functions and transactions.
2. **Use the same `employees` database from SQL Basics** for Levels 9–21. Reuse the schema; add extra test rows when a question needs NULLs or unmatched rows.
3. **For every query, explain the shape of the result first:** one row per employee? one row per department? one row per group?
4. **Write your own query, run it, then compare with the reference solution.** When both work, ask which is clearer and which is safer.
5. **For design/normalization sections, draw tables on paper** before writing `CREATE TABLE`.
6. **For Python + SQL, type the examples and run them** against SQLite first (no server setup), then port the CRUD to PostgreSQL with `psycopg`.
7. **Use the checkpoint at the end** to check readiness for the Django ORM section.

> **Two big shifts in SQL Advanced:**
> 1. **From single queries to query composition:** subqueries, CTEs and window functions let you express multi-step questions in one SQL statement.
> 2. **From writing queries to designing and protecting databases:** indexes, transactions, normalization, security and Python integration.

---

# Part 1 — Advanced Querying (Sections 9–11, 14)

## 9. Subqueries

**Plain-language idea:** a subquery is a query nested inside another query. It can produce a single value, a list of values or a table used by the outer query.

**Topics to cover:**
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

**How to understand it:**
- **Scalar subquery:** returns one value, used where a single value is expected (`WHERE salary > (SELECT AVG(salary) FROM employees)`).
- **Single-row/multi-row:** returns one row or many rows; use `IN`, `ANY`/`ALL` or `EXISTS` for multi-row results.
- **Subquery in `FROM`:** produces a derived table that the outer query can filter (`FROM (SELECT ...) AS t`).
- **Subquery in `SELECT`:** computes a value per outer row (scalar subquery/list).
- **Non-correlated:** independent of the outer query; normally runs once.
- **Correlated:** references the outer query's row (for example `WHERE e2.department = e.department`); conceptually runs per outer row.
- **`EXISTS`:** true if the subquery returns at least one row; often used for "find parents that have children" or `NOT EXISTS` for "parents with none".

**Study task:** write "employees earning above the company average" with a scalar subquery, then rewrite it with a join to a derived table. Which is easier to read?

---

## 10. Common Table Expressions (CTE)

**Plain-language idea:** a CTE (`WITH ... AS (...)`) names a temporary result set so you can write a complex query as readable steps. It exists only for that query.

**Topics to cover:**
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

**How to understand it:**
- The CTE computes each department's average once; the main query joins it back to employees and compares each salary.
- **CTE vs subquery:** CTEs are named and can be referenced multiple times, which improves readability; a subquery is inline and anonymous. Performance is often similar (databases may inline or materialize).
- **Multiple CTEs:** separate with commas; later CTEs can reference earlier ones.
- **Recursive CTE:** starts with an anchor row and repeatedly unions derived rows until no new rows are produced (for example generating numbers or traversing a hierarchy). Must have a termination condition.
- **Data-modifying CTEs (PostgreSQL):** `WITH deleted AS (DELETE ... RETURNING *)` etc.; advanced, useful for moving/manipulating data in one statement.
- **CTE vs view:** a CTE is temporary for one query; a view is stored in the database and reusable.

**Study task:** rewrite the department-average subquery as a CTE, then add a second CTE that filters above-average employees by department and select from it.

---

## 11. Window Functions

**Plain-language idea:** a window function calculates values across a set of related rows (the "window") **without collapsing the rows**. Unlike `GROUP BY`, every original row stays in the result and gets an extra computed column.

**Topics to cover:**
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

**How to understand it:**
- `OVER (...)` defines the window. Empty `OVER ()` means the whole result set.
- `PARTITION BY department` restarts the calculation per department.
- `ORDER BY salary DESC` inside `OVER` determines the order used by ranking/offset functions.
- **Frames:** `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` includes rows physically up to the current one; `RANGE` works by value ranges. The default frame with `ORDER BY` is a running window (`RANGE ... CURRENT ROW`); for `SUM() OVER (...)` this produces a running total.
- **`ROW_NUMBER()`** gives unique sequential numbers (1,2,3) even for ties; **`RANK()`** gives ties the same rank and leaves gaps (1,1,3); **`DENSE_RANK()`** gives ties the same rank with no gaps (1,1,2).
- **`LAG(col)` / `LEAD(col)`** get the previous/next row's value within the window; `FIRST_VALUE`/`LAST_VALUE` get the first/last in the window; `NTILE(n)` divides rows into `n` buckets.
- **Top-N per group pattern:** compute `ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC)` in a CTE, then filter `WHERE rn <= N` (or `= N` for the Nth highest).
- `GROUP BY` collapses rows; a window function preserves row count. You can use both in the same query at different stages.

**Study task:** rank employees by salary overall and within department; return the top 2 per department using a CTE; show each employee's salary and previous salary ordered by salary.

---

## 14. Views

**Plain-language idea:** a view is a stored `SELECT` query that behaves like a table. It stores the query, not the data (unless materialized).

**Topics to cover:**
- What is a view?
- Why use views?
- Creating views: `CREATE VIEW`
- Updating and dropping views: `CREATE OR REPLACE VIEW`, `DROP VIEW`
- Types of views
- Materialized views
- View vs table
- View vs materialized view

```sql
CREATE VIEW high_earners AS
SELECT id, name, salary FROM employees WHERE salary > 60000;

SELECT * FROM high_earners;
DROP VIEW high_earners;
```

**How to understand it:**
- **Why views:** simplify complex/repeated queries, present a stable interface when tables change, and restrict access to specific rows/columns.
- **Updating:** `CREATE OR REPLACE VIEW name AS ...` changes the definition (supported in PostgreSQL); `DROP VIEW` removes it.
- **Simple views** that reference one table may be automatically updatable (inserts/updates pass through); complex views with joins/aggregates usually are not.
- **View vs table:** a table stores data; a view stores a query and reads current data each time.
- **Materialized view:** physically stores the query result for fast reads; must be refreshed (`REFRESH MATERIALIZED VIEW`) when underlying data changes. Good for expensive reports; trade-off is stale data and refresh cost.

**Study task:** create a view for high earners, query it, update the underlying salary and observe the view's output change; then drop it.

---

# Part 2 — Design, Performance and Transactions (Sections 12–13, 15–17)

## 12. Database Design

**Plain-language idea:** good design decides what tables exist, what each represents and how they relate, before any data is inserted.

**Topics to cover:**
- Entity, attribute, relationship
- Cardinality
- ER diagrams
- One-to-one, one-to-many, many-to-many
- Junction / associative table for many-to-many
- Primary/foreign key placement
- Designing a normalized schema

**How to understand it:**
- **Entity:** an object/concept (Student, Course). **Attribute:** its property (name, email). **Relationship:** an association between entities.
- **Cardinality:** one-to-one (1:1), one-to-many (1:m), many-to-many (m:n).
- **Key placement:** for 1:m, put the foreign key on the "many" side (each employee has one department → `department_id` in `employees`). For 1:1, put the FK plus `UNIQUE` on one side. For m:n, create a **junction table** with foreign keys to both sides (for example `enrollments(student_id, course_id)`).
- **ER diagram:** entities as boxes, attributes as lists/ovals, relationships as lines with cardinality labels.
- **Normalized schema:** apply normalization rules (next section) to avoid redundancy and anomalies.

**Study task:** design a school system on paper: students, teachers, courses, enrollments. Identify keys, cardinalities and junction tables, then write `CREATE TABLE` statements.

---

## 13. Normalization

**Plain-language idea:** normalization organizes tables to reduce duplicate data and prevent anomalies when inserting, updating or deleting rows.

**Topics to cover:**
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

**Master the progression through 1NF → 2NF → 3NF, especially transitive dependency.**

**How to understand it:**
- **Insert anomaly:** you cannot insert one fact without inserting unrelated data (for example a department cannot exist without an employee in an unnormalized table).
- **Update anomaly:** the same value is repeated in many rows; updating one copy leaves inconsistencies.
- **Delete anomaly:** deleting one row accidentally loses another fact.
- **Functional dependency:** `X → Y` means knowing X determines Y (student_id → student_name).
- **Partial dependency:** a non-key attribute depends on only part of a composite key (violates 2NF).
- **Transitive dependency:** a non-key attribute depends on another non-key attribute (`employee_id → department → department_location`), violating 3NF.
- **1NF:** atomic values, no repeating groups/multi-valued columns.
- **2NF:** 1NF + no partial dependency on part of a composite primary key.
- **3NF:** 2NF + no transitive dependency on non-key attributes.
- **BCNF:** every determinant is a candidate key (stricter than 3NF).
- **4NF/5NF:** handle multivalued dependencies and join dependencies (advanced; know the idea).

**Study task:** take one denormalized table (for example `student_id, student_name, course1, course2, teacher`) and normalize it step by step to 1NF, 2NF and 3NF, explaining each step.

---

## 15. Indexing

**Plain-language idea:** an index is a data structure that lets the database find rows without scanning the whole table. It speeds up reads but costs storage and slows writes.

**Topics to cover:**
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

**How to understand it:**
- **B-tree index:** ordered tree supporting equality and range queries (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`); the default index type in most databases.
- **Hash index:** supports equality only, not ranges; rarely needed because B-tree handles equality well.
- **Composite index:** an index on multiple columns; column order matters (an index on `(department, salary)` helps queries filtering by department, or department + salary, but not salary alone).
- **Unique index:** enforces uniqueness in addition to speeding lookups.
- **Partial index:** indexes only rows matching a condition (`WHERE active = true`) — smaller and cheaper when only some rows matter.
- **Expression/functional index:** indexes a computed value (`LOWER(email)`) so queries using the same expression can use it.
- **Clustered vs non-clustered:** a clustered index determines physical row order (in PostgreSQL, `CLUSTER` can reorder a table but it is not maintained automatically; SQL Server has true clustered indexes); non-clustered indexes are separate structures with pointers to the rows.
- **Advantages:** faster `WHERE` lookups, joins, sorting and `MIN`/`MAX` on indexed columns; uniqueness enforcement.
- **Disadvantages:** extra disk space and memory; every `INSERT`/`UPDATE`/`DELETE` must update indexes; too many indexes slow writes and can confuse the planner.
- **When to avoid:** tiny tables, columns with very low selectivity (few distinct values), columns rarely used in filters/joins, write-heavy tables without read need.

**Study task:** create an index on `department`, run `EXPLAIN` before and after, then create a composite index on `(department, salary)` and test which queries use it.

---

## 16. Query Optimization

**Plain-language idea:** the database's planner turns your SQL into an execution plan. You optimize by reading that plan and removing unnecessary work.

**Topics to cover:**
- Query execution flow
- Query planner and optimizer
- `EXPLAIN`
- `EXPLAIN ANALYZE`
- Sequential scan vs index scan
- Query cost
- Query optimization techniques
- Avoiding unnecessary columns, joins and repeated subqueries
- Using indexes effectively

**How to understand it:**
- **Execution flow:** parse → rewrite/plan → choose plan (planner/optimizer using statistics) → execute → return rows.
- **`EXPLAIN`** shows the estimated plan and cost without running the query; **`EXPLAIN ANALYZE`** runs it and shows actual time/rows (use carefully on data-modifying statements).
- **Sequential scan:** reads the whole table; normal for small tables or when most rows match. **Index scan:** uses an index to fetch only matching rows; good when few rows match.
- **Cost:** the planner's estimate of work (startup cost, total cost, rows, width). Actual time may differ; compare estimates with `ANALYZE` results.
- **Techniques:** select only needed columns, avoid `SELECT *` in production, filter early, avoid unnecessary joins, use `EXISTS` instead of `IN` for existence checks on large sets, avoid repeated subqueries, make sure indexes match query predicates, keep table statistics fresh (`ANALYZE`), paginate large results, use `LIMIT` when appropriate.
- Indexes only help if the query can use them: avoid wrapping the indexed column in a function unless you have an expression index, and avoid leading wildcards like `LIKE '%text'`.

**Study task:** run `EXPLAIN ANALYZE` on `SELECT * FROM employees WHERE department = 'Engineering'`; create an index on `department`; run it again and compare scan type and planning/execution time. Note that with 10 rows the planner may still choose a sequential scan — that is correct optimization.

---

## 17. Transactions

**Plain-language idea:** a transaction is a group of statements that must succeed together or fail together. It protects data integrity when multiple operations or users interact.

**Topics to cover:**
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

**How to understand it:**
- **ACID:** **A**tomicity = all or nothing; **C**onsistency = only valid states (constraints hold); **I**solation = concurrent transactions do not interfere improperly; **D**urability = committed data survives crashes.
- **`BEGIN`** starts a transaction; **`COMMIT`** saves all changes permanently; **`ROLLBACK`** undoes all changes since `BEGIN`; **`SAVEPOINT name`** creates a point inside a transaction and **`ROLLBACK TO SAVEPOINT name`** undoes only after that point.
- **Isolation levels:** `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE` (increasing strictness, decreasing concurrency). Higher isolation prevents more anomalies.
- **Dirty read:** reading uncommitted data from another transaction. **Non-repeatable read:** the same row returns different data when read again. **Phantom read:** a re-executed range query sees new rows. **Lost update:** two transactions read, modify and overwrite each other's changes.
- **Locks:** row/table locks prevent conflicting access; long transactions hold locks longer. **Deadlock:** two transactions wait on locks each other holds; the database detects it and aborts one (you should retry).
- Practices: keep transactions short, access rows in a consistent order, handle retry/rollback on errors.

**Study task:** in `psql`, open two sessions and demonstrate: (1) `ROLLBACK` undoes a delete; (2) a `SAVEPOINT` undoes part of a transaction; (3) a dirty read is blocked under `READ COMMITTED`.

---

# Part 3 — Procedures, Triggers, Integrity, Security (Sections 18–23)

## 18. Stored Procedures

**Plain-language idea:** a stored procedure is a named block of procedural SQL stored in the database. Calling it runs multiple statements (with control flow) on the server.

**Topics to cover:**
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

**How to understand it:** use `CREATE OR REPLACE PROCEDURE name(...) LANGUAGE plpgsql AS $$ BEGIN ... END; $$;` and call it with `CALL name(...);`. `IN` passes a value in, `OUT` sends a value back, `INOUT` does both. Procedures are called with `CALL` and used for actions; functions return a value and are called inside SQL expressions (for example `SELECT my_func();`). Advantages: centralize logic, reduce network round-trips, enforce rules for all clients. Disadvantages: database-specific syntax, harder to version/test/debug, can hide business logic in the database.

**Study task:** write a procedure that raises salaries by a percentage for one department, call it, verify the result, then roll it back inside a transaction while testing.

---

## 19. SQL Functions / User-Defined Functions

**Plain-language idea:** a user-defined function (UDF) returns a value and can be used anywhere an expression is allowed. Use it for reusable calculations.

**Topics to cover:**
- User-defined function (UDF)
- Scalar function
- Returning values
- Function parameters
- Function vs stored procedure
- Practical: calculate total salary of employees not assigned to a project

**How to understand it:** a scalar function takes parameters and returns one value with `RETURNS type`. Sample:
```sql
CREATE OR REPLACE FUNCTION annual_salary(monthly NUMERIC)
RETURNS NUMERIC LANGUAGE sql AS $$
    SELECT monthly * 12;
$$;

SELECT employee_name, annual_salary(salary) AS annual FROM employees;
```
**Function vs procedure:** a function returns a value and runs inside a query/expression; a procedure performs actions, uses transaction control, and is invoked with `CALL`. Functions are generally simpler and composable; use procedures for multi-step side effects.

**Study task:** write a scalar function that returns a formatted salary label and use it in a `SELECT`.

---

## 20. Triggers

**Plain-language idea:** a trigger automatically runs a function in response to `INSERT`, `UPDATE` or `DELETE` on a table. It is useful for auditing, enforcing complex rules and keeping derived data in sync.

**Topics to cover:**
- What is a trigger?
- Why triggers are used
- `BEFORE` / `AFTER` triggers
- `INSERT`, `UPDATE`, `DELETE` triggers
- Row-level vs statement-level triggers
- Trigger function
- Advantages and disadvantages
- Practical: prevent salary from being less than 1000

**How to understand it:** in PostgreSQL you create a trigger function returning `TRIGGER` and then `CREATE TRIGGER ... BEFORE INSERT OR UPDATE ON table FOR EACH ROW EXECUTE FUNCTION fn();`. `BEFORE` triggers can modify `NEW` or raise an exception to block the operation; `AFTER` triggers run after the row change (useful for audit logs). Row-level triggers fire once per affected row (`FOR EACH ROW`); statement-level fire once per statement (`FOR EACH STATEMENT`). Advantages: automatic enforcement, auditing, consistency. Disadvantages: hidden side effects, harder debugging, can slow bulk operations.

**Study task:** create a `BEFORE INSERT OR UPDATE` trigger that raises an exception when `NEW.salary < 1000`, then test with a valid and invalid salary.

---

## 21. Referential Integrity

**Plain-language idea:** a foreign key protects the relationship between child rows and parent rows. `ON DELETE` / `ON UPDATE` actions decide what happens to children when the parent changes or is removed.

**Topics to cover:**
- Foreign key
- Parent/child tables
- `ON DELETE` and `ON UPDATE`
- Actions:
  - `CASCADE`
  - `SET NULL`
  - `SET DEFAULT`
  - `RESTRICT`
  - `NO ACTION`

**How to understand it:**
- **CASCADE:** delete/update the parent and automatically delete/update matching child rows.
- **SET NULL:** set the child's foreign key to `NULL` (column must allow NULL).
- **SET DEFAULT:** set the child's foreign key to its default (must reference a valid row).
- **RESTRICT:** block the parent delete/update if any child rows reference it (checked immediately).
- **NO ACTION:** also blocks it, but the check can be deferred to the end of the transaction (PostgreSQL's default, effectively similar to RESTRICT unless deferred).
- Choose based on whether child rows should disappear, be detached, or prevent the parent change.

**Study task:** create `departments` and `employees` with `ON DELETE CASCADE` vs `RESTRICT` and test what happens when deleting a department with employees.

---

## 22. DELETE vs TRUNCATE vs DROP

**Plain-language idea:** all three remove data or structure, but at different levels and with different behaviour.

| Command | Removes | `WHERE` allowed? | Transaction / rollback | Speed |
|---|---|---|---|---|
| `DELETE` | Rows | Yes | Yes (transactional) | Slower |
| `TRUNCATE` | All rows | No | Varies by DBMS | Faster |
| `DROP` | Table structure + data | No | Varies by DBMS | Fast |

**Topics to cover:**
- What gets removed?
- Can `WHERE` be used?
- Transaction behavior
- When to use each

**How to understand it:**
- `DELETE FROM employees WHERE department = 'HR';` removes selected rows; triggers fire; in PostgreSQL it can be rolled back inside a transaction; it is row-by-row and slower on large tables.
- `TRUNCATE TABLE employees;` removes every row quickly (deallocates data pages); cannot use `WHERE`; does not fire `DELETE` triggers; resets identity optionally (`RESTART IDENTITY`); transaction behavior varies by database (rollback-able in PostgreSQL, not in MySQL for some cases).
- `DROP TABLE employees;` removes the entire table — structure, data, indexes, constraints. The table no longer exists.
- **When to use:** `DELETE` for selective removal; `TRUNCATE` to clear a whole table quickly (for example test data) when you want to keep the table; `DROP` when the table is no longer needed.

---

## 23. SQL Security

**Plain-language idea:** SQL injection is one of the most dangerous web vulnerabilities. It happens when user input is treated as SQL code. Parameterized queries plus least-privilege roles are the main defenses.

**Topics to cover:**
- SQL injection
- How SQL injection happens
- Parameterized queries and prepared statements
- SQL escaping
- Why string concatenation is dangerous
- Principle of least privilege
- Database users and roles
- Permissions
- `GRANT` and `REVOKE`

**How to understand it:**
- **How injection happens:** code builds SQL by concatenating untrusted input: `f"SELECT * FROM users WHERE username = '{username}'"`. If `username` is `' OR '1'='1`, the query becomes true for every row and returns all users. Worse inputs can `DROP` tables or read sensitive data.
- **Prevention:** use **parameterized queries** (placeholders like `%s`, `?`, `:name`) so input is sent separately from the SQL text and is always treated as data. Prepared statements are the database-level version (parse/plan once, execute with parameters).
- **Escaping** user input manually is error-prone; driver-provided parameterization is the correct approach.
- **Least privilege:** application database users should have only the permissions they need (`SELECT`, `INSERT` on specific tables) — not superuser, not `DROP` rights in production.
- **Roles and permissions:** create roles/users, `GRANT SELECT, INSERT ON employees TO app_user;`, `REVOKE DELETE ON employees FROM app_user;`. PostgreSQL also supports `GRANT ... ON ALL TABLES IN SCHEMA`.

**Study task:** create a read-only role, grant `SELECT` on `employees`, verify it can select but cannot insert/delete, then revoke access.

---

# Part 4 — Python + SQL Integration (Sections 24–35)

## 24. Python + SQL Connection ⭐⭐⭐⭐⭐

**Plain-language idea:** Python connects to a database through a driver that implements the DB-API 2.0 standard. You open a connection, create a cursor, execute SQL, fetch results and manage transactions.

**Topics to cover:**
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

**How to understand it:**
- **Why:** applications need persistent data; Python programs use databases for storage, queries and reporting instead of flat files.
- **Driver:** a library implementing DB-API 2.0 for a specific database (for example `sqlite3` for SQLite, `psycopg` for PostgreSQL).
- **Connection:** represents the session with the database; manages transactions.
- **Cursor:** the object that runs statements and holds the result set; created from a connection.
- **Typical flow:** `connect()` → `cursor()` → `execute(sql, params)` → `fetchone()`/`fetchmany()`/`fetchall()` → `commit()` or `rollback()` → close cursor and connection (or use `with`).

---

## 25. Python PostgreSQL Connection

**Plain-language idea:** with `psycopg`, you connect to PostgreSQL with a connection string, run SQL through a cursor with `%s` placeholders and fetch results.

**Topics to cover:** learn a PostgreSQL driver such as `psycopg`:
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

**How to understand it:** `psycopg` (version 3) is the modern package; `psycopg2` is the older widely used version. With a connection context manager, exiting normally commits (psycopg behavior) and exiting with an exception rolls back; still, explicit `commit()`/`rollback()` is clearer when learning. `fetchone()` returns one tuple or `None`; `fetchmany(n)` returns up to `n` tuples; `fetchall()` returns a list of tuples.

**Study task:** install `psycopg[binary]` (or use a local PostgreSQL), connect, run a `SELECT` and print column names with `cur.description`.

---

## 26. Python CRUD with SQL

**Plain-language idea:** practice all four operations from Python using parameterized queries.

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

**How to understand it:** `%s` is the placeholder for psycopg/psycopg2 (not Python string formatting). Always pass parameters as the second argument tuple; `execute()` handles escaping. Remember to `conn.commit()` after `INSERT`/`UPDATE`/`DELETE` if you are not using `with conn:` (psycopg3 commits on exiting `with conn` normally, but explicit commits avoid confusion).

**Study task:** build a small Python script that creates a table, inserts three rows, updates one, reads all and deletes one — using only parameterized statements.

---

## 27. Parameterized Queries ⭐⭐⭐⭐⭐

**Plain-language idea:** keep SQL text and user data separate. The SQL has placeholders; the driver substitutes values safely, so input can never become SQL code.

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

**Understand:**
- Parameterized query
- Prepared statement
- SQL injection
- Untrusted user input
- Safe query construction
- Driver-specific placeholders (`%s`, `?`, `:name`)

**How to understand it:** with f-strings, `username = "admin' --"` changes the query's meaning (injection). With parameters, the driver sends the SQL with placeholders and the values separately, so the value is compared as data. Placeholders vary by driver: `%s` (psycopg/psycopg2, MySQL Connector/Python), `?` (sqlite3, PyMySQL), `:name` (SQLAlchemy/CX_Oracle, Python sqlite3 named style). Parameterization works for **values**, not table/column names; for dynamic identifiers, validate against an allowlist (for example allowed ordering columns).

**Study task:** write a vulnerable query in a test script, show that `' OR '1'='1` logs in, then rewrite with placeholders and show it fails safely.

---

## 28. Python Transactions

**Plain-language idea:** group several SQL statements into one transaction so they all commit or all roll back. The classic example is transferring money between two accounts.

```text
BEGIN
  ↓
SQL operations
  ↓
Success?
 ├── YES → COMMIT
 └── NO  → ROLLBACK
```

**How to understand it:** with psycopg, a transaction begins automatically when you execute a statement. Call `conn.commit()` after all operations succeed; call `conn.rollback()` when an exception happens. Only after commit are changes visible to other sessions and durable.

**Practical:** transfer money from Account A to Account B — both updates must succeed or neither should.

**Study task:** create a `transactions`/accounts table with two accounts, write `transfer(from_id, to_id, amount)` that debits, credits and commits; then force an error after the debit (for example a `CHECK` violation or a division by zero) and confirm rollback leaves balances unchanged.

---

## 29. Python Exception Handling with Database

**Plain-language idea:** database operations can fail for many reasons (constraint violation, connection lost, syntax error). Catch exceptions, roll back if needed and always close resources.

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

**Understand:**
- Database errors
- Connection errors
- SQL errors
- Rollback on failure
- Closing resources

**How to understand it:** catch specific exceptions where possible (for example `psycopg.OperationalError`, `psycopg.errors.UniqueViolation` / `sqlite3.IntegrityError`), log the error, roll back any open transaction so the connection stays usable, and close the cursor/connection in `finally` or via context managers. Raise a clear application error or return a helpful message instead of letting raw tracebacks reach users.

---

## 30. Context Managers

**Plain-language idea:** using `with` for connections, cursors and transactions guarantees cleanup (closing, commit/rollback) even if an exception occurs, making code shorter and safer.

```python
import sqlite3

with sqlite3.connect("app.db") as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM users")
        print(cur.fetchall())
```

**Understand:**
- Using `with` for connections and cursors
- Why `with` is useful
- Automatic cleanup
- Connection context
- Cursor context
- Exception handling inside `with`

**How to understand it:** for `sqlite3`, the connection context manager commits/rolls back the transaction but does **not** close the connection, while the cursor context manager does not automatically close in all drivers — check your driver's behavior. In psycopg3, `with psycopg.connect(...) as conn:` commits/rolls back and closes the connection at block exit, and `with conn.cursor() as cur:` closes the cursor. Nested `with` blocks keep intent clear. On exception, `__exit__` decides commit vs rollback; do not swallow errors silently.

---

## 31. Python Database Modules / Drivers

**Topics to cover:**
- `sqlite3` (built into Python)
- PostgreSQL drivers: `psycopg`, `psycopg2`
- MySQL drivers: `mysql-connector-python`, `PyMySQL`
- ODBC
- DB-API 2.0
- Choose the right driver for the database

**How to understand it:**
- **sqlite3:** zero-setup file database, ideal for learning, scripts and small local apps; SQLite syntax differs slightly from PostgreSQL.
- **psycopg (v3):** modern PostgreSQL adapter with connection/cursor context managers and `%s` placeholders; **psycopg2** is the older stable version still found in many projects.
- **mysql-connector-python** (official Oracle MySQL driver) and **PyMySQL** (pure-Python MySQL driver) both use `%s` placeholders.
- **ODBC:** connects through system ODBC drivers (pyodbc) — useful in enterprise environments.
- All DB-API 2.0 drivers share the same broad pattern (`connect`, `cursor`, `execute`, `fetch*`, `commit`, `rollback`, `close`) with small differences in placeholders, exceptions and connection parameters.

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

**Understand:** client, server, connection, cursor, query, result set, transaction.

**Plain-language view:** your Python process is the **client**; the database server executes SQL. The driver translates Python calls into the database protocol. A connection is the session/channel; a cursor is the handle for running statements and reading results; the result set is what `fetch*()` reads; a transaction groups statements into an atomic unit.

---

## 33. Connection Management

**Plain-language idea:** opening a database connection is relatively expensive and databases limit how many connections they accept. Real applications reuse connections with pooling and configure timeouts/credentials carefully.

**Topics to cover:**
- Connection pooling
- Why connection pooling is needed
- Opening and closing connections
- Reusing connections
- Connection limits
- Connection timeouts
- Database credentials
- Environment variables

**How to understand it:**
- **Connection pooling:** keep a pool of open connections and hand one to a request, then return it — avoids repeated connection setup and respects the database's connection limit.
- **Why:** connection setup costs time; too many connections exhaust database memory/limits. Pools also help detect leaked connections.
- **Open/close:** a CLI script can open one connection, do work and close; a web app should not open a new connection per request without pooling.
- **Limits:** databases have `max_connections`; pools have min/max sizes.
- **Timeouts:** set connect/statement timeouts so a stuck query does not hang a worker forever.
- **Credentials:** read host, user, password and database name from environment variables or a secrets manager — never hardcode them or commit them to Git.

---

## 34. Python + SQL Security

**Plain-language idea:** secure database code means parameterized queries, hashed passwords, protected credentials and least-privilege database users.

**Topics to cover:**
- Parameterized queries
- SQL injection prevention
- Password hashing
- Never store plaintext passwords
- Environment variables and secret management
- Database permissions
- Least privilege
- Secure connection credentials

**How to understand it:**
- Always use parameterized queries; never concatenate or format user input into SQL.
- **Password hashing:** store a salted, slow hash (for example `bcrypt`/`argon2` via `passlib` or Django's hashers), never plaintext or reversible encryption. Verify by hashing the input and comparing hashes.
- **Secrets:** keep database passwords in environment variables or a secret manager; use `.env` only for local development and git-ignore it.
- **Database permissions:** the app user should only have the needed privileges on its own database/schema; do not use the postgres superuser for the app.
- **Secure credentials:** use strong unique passwords, rotate when leaked, and use TLS/SSL connections when the database is remote.

---

## 35. Python + SQL Practical Projects

**How to learn:** build each project with parameterized queries, error handling, context managers and a clean separation between SQL/database functions and application logic. Start with SQLite, then repeat one with PostgreSQL.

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

**Suggested scope for each project:** schema with keys/constraints → Python module with CRUD functions → input validation → transaction handling for multi-step operations → reports using joins/aggregates/CTEs/window functions → clear error messages. For projects 13–15, write the SQL query or procedure first in `psql`, then call it from Python through parameters.

---

## Final Checkpoint

You are ready for the Django ORM section when you can:

- Write subqueries (scalar, `IN`, `EXISTS`, correlated) and rewrite them as CTEs.
- Explain CTE vs subquery and write a recursive CTE for numbers or hierarchy traversal.
- Use `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`, `FIRST_VALUE`/`LAST_VALUE`, `NTILE` and running sums with `OVER`, and explain why they preserve rows.
- Design an ER schema with keys/cardinality and convert a many-to-many relationship into a junction table.
- Normalize a table to 1NF, 2NF and 3NF and explain anomalies and dependencies.
- Create and explain views vs materialized views.
- Explain B-tree/hash/composite/partial/expression indexes and when indexes help or hurt.
- Read `EXPLAIN`/`EXPLAIN ANALYZE` and name at least five optimization techniques.
- Explain ACID, isolation levels, dirty/non-repeatable/phantom reads and lost updates, and demonstrate commit/rollback/savepoint.
- Write a stored procedure, strongly typed UDF and trigger, and choose between procedures and functions.
- Configure foreign keys with `ON DELETE`/`ON UPDATE` actions and choose between `DELETE`, `TRUNCATE` and `DROP`.
- Prevent SQL injection with parameterized queries and manage permissions with `GRANT`/`REVOKE`.
- Connect Python to SQLite and PostgreSQL, run CRUD, handle transactions/exceptions, use context managers and manage connections/secrets safely.
- Solve Levels 9–21 in [`sql_advanced_practicals.md`](./sql_advanced_practicals.md) with reasonable confidence.
