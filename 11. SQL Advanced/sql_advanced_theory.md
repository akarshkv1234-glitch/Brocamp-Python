# SQL Advanced — A Readable Theory Guide

This guide explains advanced SQL (sections 9–23) in plain language with runnable examples. It continues from [`sql_basics_theory.md`](../10.%20SQL%20Basics/sql_basics_theory.md) and pairs with [`sql_advanced_roadmap.md`](./sql_advanced_roadmap.md) and [`sql_advanced_practicals.md`](./sql_advanced_practicals.md).

Examples are mostly PostgreSQL-compatible; differences for SQLite/MySQL are noted where they matter.

## How to Study This File

1. **Have the `employees` table loaded** (from SQL Basics practicals) and keep a SQL client open.
2. **For each query, describe the result in words before running it.** "One row per department with the average salary" tells you whether to use `GROUP BY` or a window function.
3. **Build complex queries in steps.** Run the inner query or CTE alone, check its output, then wrap it.
4. **Draw diagrams** for joins, transactions and table relationships.
5. **Type the Python examples** and run them; change parameters and observe errors/rollbacks.
6. **Use the practical Levels 9–21** to test yourself after each group of sections.

> **Three mental models that make advanced SQL easier:**
> - **Subquery/CTE** = a query that produces a value or table for another query. A CTE is just a named subquery that makes steps readable.
> - **Window function** = "calculate across related rows, but keep every row." `GROUP BY` collapses rows; `OVER()` does not.
> - **Transaction** = a boundary around statements: everything inside is saved or undone together, and other sessions see a consistent view based on isolation rules.

---

## 9. Subqueries

A subquery is a query inside another query. It can return a single value, a list of values or a table.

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

-- Subquery in FROM (derived table)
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

**How each one works:**
- **Scalar subquery:** `(SELECT AVG(salary) FROM employees)` computes one number and the outer `WHERE` compares each salary to it.
- **`IN` with subquery:** the inner query returns department IDs; the outer query keeps employees whose `department_id` is in that list. `NOT IN` works similarly but be careful if the subquery can return `NULL`.
- **Subquery in `FROM`:** the inner query produces a temporary table named `dept_stats`; the outer query filters and selects from it. Most databases require an alias for a derived table.
- **Correlated subquery:** it references `e.department` from the outer query, so conceptually it recomputes the department average for each outer row. Correlated subqueries are powerful but can be slower than joins/window functions on large data.
- **`EXISTS`:** returns true as soon as the subquery produces one row; `NOT EXISTS` finds parents with no matching children. `EXISTS` is usually safer and faster than `NOT IN` for "has a match" checks.

- **Non-correlated subquery:** independent of the outer query; runs once.
- **Correlated subquery:** references the outer query; may run per outer row.

**Why subqueries are useful:** they let you express questions in layers ("employees above the company average") without creating permanent tables. If a query has a subquery in `SELECT`, check that it returns exactly one row per outer row — otherwise you get an error or unexpected behavior.

---

## 10. CTEs — Common Table Expressions

A CTE gives a subquery a name using `WITH ... AS (...)`. It exists for the duration of the statement and makes complex queries readable.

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

**How it works:** the `high_earners` CTE filters employees with salary > 60000; the main query groups those rows by department. The CTE is like a temporary view that only this statement can see.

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

**How it works:** comma-separated CTEs are evaluated in order; `above_avg` can reference `dept_avg`. Reading top to bottom shows the logical steps: first compute each department's average, then join employees to it and keep those above their department average.

### Recursive CTE
```sql
WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
)
SELECT * FROM nums;
```

**How it works:** the first `SELECT 1 AS n` is the anchor row. The second part references `nums` itself (the rows produced so far) and adds `n + 1` while `n < 5`. The `WHERE n < 5` is the termination condition; without it the query would run forever. `UNION ALL` keeps generated rows; `UNION` would deduplicate. Use recursive CTEs for number series, date series, org charts and tree/graph traversal.

**CTE with data-modifying statements (PostgreSQL):** CTEs can wrap `INSERT`, `UPDATE` or `DELETE` with `RETURNING`:
```sql
WITH deleted AS (
    DELETE FROM employees WHERE salary < 1000 RETURNING *
)
SELECT * FROM deleted;
```
This deletes rows and returns them in one statement; use carefully and know that execution semantics are advanced.

CTEs make complex queries readable and can be referenced by name. They are not always materialized; behavior depends on the database (PostgreSQL 12+ often inlines CTEs used once; `MATERIALIZED`/`NOT MATERIALIZED` hints exist).

**CTE vs subquery:** use a CTE when you need a name, reuse, or multi-step clarity; a subquery is fine for simple inline checks. Performance is usually similar, so prefer readability first and measure with `EXPLAIN ANALYZE` when needed.

---

## 11. Window Functions

Window functions perform calculations across a set of rows related to the current row **without collapsing rows** like `GROUP BY`.

```sql
SELECT name, department, salary,
       ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
       RANK()       OVER (PARTITION BY department ORDER BY salary DESC) AS rank,
       DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank,
       LAG(salary)  OVER (PARTITION BY department ORDER BY salary) AS prev_salary,
       SUM(salary)  OVER (PARTITION BY department ORDER BY salary) AS running_total
FROM employees;
```

**How to read the `OVER` clause:**
- `PARTITION BY department` splits the rows into groups (like `GROUP BY` for the window) and restarts numbering/aggregation per department.
- `ORDER BY salary DESC` defines the order inside each partition for ranking and offset functions.
- `ROW_NUMBER()` numbers rows uniquely: 1, 2, 3 even if salaries tie.
- `RANK()` gives tied rows the same rank and skips subsequent ranks: 1, 1, 3.
- `DENSE_RANK()` gives tied rows the same rank with no gaps: 1, 1, 2.
- `LAG(salary)` reads the previous row's salary in the window order; `LEAD(salary)` reads the next row's salary. The first row's `LAG` is `NULL` by default.
- `SUM(salary) OVER (PARTITION BY department ORDER BY salary)` computes a running total within each department: for each row, the sum of salaries up to that row in the order.
- `FIRST_VALUE(expr)` and `LAST_VALUE(expr)` return the first/last value in the window frame. Note: with a default running frame, `LAST_VALUE` returns the current row's value unless you specify a frame ending at `UNBOUNDED FOLLOWING`.
- `NTILE(n)` divides the window's rows into `n` roughly equal buckets.
- **Frames:** `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` defines a physical row window; `RANGE BETWEEN ...` defines a window by value. Frame clauses let you compute moving averages/sums over a fixed number of rows, for example `AVG(salary) OVER (ORDER BY employee_id ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`.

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

**Why this pattern matters:** you cannot put a window function directly in `WHERE` (it is evaluated after `WHERE`), so you compute it in a CTE/subquery and filter the result. `rn <= 2` keeps the top two per department; `rn = 2` would return only the second-highest per department. Use `DENSE_RANK()` instead of `ROW_NUMBER()` if ties should share a rank and still count as top-N.

**Window vs GROUP BY:** `GROUP BY department` returns one row per department; `OVER (PARTITION BY department)` returns every employee row with a per-department calculation attached. Both can appear in the same query at different levels (a grouped query can be a CTE feeding a window query).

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

**How to read the diagram:** one student can have many enrollments; one course can have many enrollments; each enrollment links exactly one student and one course. The junction table `enrollments` usually has its own primary key (or a composite primary key of the two foreign keys) plus relationship attributes such as `grade` or `enrolled_at`.

**Key placement rules:**
- **One-to-many:** put the foreign key on the many side (`department_id` in `employees`).
- **One-to-one:** put a foreign key with a `UNIQUE` constraint on one side (often the table that must exist only optionally).
- **Many-to-many:** create a junction table with two foreign keys and a uniqueness constraint on the pair.
- **Avoid storing lists in one column** (like `course1, course2, course3`); that violates 1NF and makes querying hard.

**How to draw an ER diagram:** boxes for entities, list attributes inside or beside them (mark primary keys), lines between entities with cardinality labels (`1`, `M`, `N`). Draw it before writing `CREATE TABLE`; it exposes missing relationships and bad key placement early.

---

## 13. Normalization

Normalization reduces redundancy and anomalies.

- **Insert anomaly:** cannot insert data without unrelated data.
- **Update anomaly:** same data repeated in many places; partial update causes inconsistency.
- **Delete anomaly:** deleting one fact accidentally removes unrelated facts.

**Example of the problem:** a single table `employees(employee_id, employee_name, department, department_location)` repeats the department location for every employee in that department. Changing a department's location means updating many rows (update anomaly); the last employee leaving removes the department's location entirely (delete anomaly); a new department cannot be recorded until an employee joins (insert anomaly).

### Dependencies
- **Functional dependency:** `X → Y` means each value of X is associated with exactly one value of Y. In `employees`, `employee_id → employee_name, department`.
- **Partial dependency:** a non-key attribute depends on only part of a composite primary key (for example with key `(student_id, course_id)`, `student_name` depends only on `student_id`).
- **Transitive dependency:** a non-key attribute depends on another non-key attribute (`employee_id → department → department_location`).

### Normal forms
- **1NF:** atomic values; no repeating groups. Each column holds a single value; no `course1, course2` columns and no comma-separated lists in one column.
- **2NF:** 1NF + no partial dependency on part of a composite key. Move attributes that depend on only part of the key into their own table.
- **3NF:** 2NF + no transitive dependency (non-key attribute depending on another non-key attribute). Move `department_location` into a `departments` table keyed by `department`.
- **BCNF:** every determinant is a candidate key. (Stricter than 3NF; relevant when a table has overlapping candidate keys.)
- **4NF:** no non-trivial multivalued dependencies (independent multi-valued facts separated into separate tables).
- **5NF:** no join dependency that is not implied by candidate keys (project-join normal form; advanced).

**Practical target:** most OLTP application schemas aim for **3NF/BCNF**. Denormalization is a deliberate performance trade-off, not a default. Always explain *which dependency* each normal form removes — especially transitive dependency for 3NF.

**Study tip:** when normalizing, ask three questions: (1) Are all values atomic? (2) Does every non-key column depend on the *whole* primary key? (3) Does any non-key column depend on another non-key column?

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

**How to understand it:**
- Querying a view runs its underlying `SELECT` each time, so it always reflects current data.
- **Why use views:** reuse a complex query, hide columns (for example omit `salary` from a view exposed to some users), present a simplified interface, or ease migrations by keeping the old name.
- **Updating a view:** simple single-table views can sometimes be updated and changes pass through to the base table; views with joins, aggregates, `DISTINCT` or expressions are usually read-only.
- **Materialized view:** `CREATE MATERIALIZED VIEW name AS SELECT ...;` stores rows; `REFRESH MATERIALIZED VIEW name;` updates them. Reads are fast, but data can be stale until refreshed. Use for expensive dashboards/reports.
- **View vs table:** a table owns data; a view is a saved query over tables. **View vs materialized view:** a view computes on read; a materialized view stores a snapshot and must be refreshed.

---

## 15. Indexing

An index speeds up lookups at the cost of extra storage and slower writes.

```sql
CREATE INDEX idx_employees_department ON employees(department);
CREATE UNIQUE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_employees_lower_name ON employees(LOWER(name));
```

**How an index works:** think of a book index. Without one, the database scans every row (sequential scan) to find matches. With an index on a column, it can jump directly to matching rows. B-tree indexes keep keys sorted, so they also help range conditions and `ORDER BY`.

- **B-tree:** default; good for equality and ranges (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`).
- **Hash:** equality lookups only.
- **Composite index:** multiple columns; column order matters. An index on `(department, salary)` can serve filters on `department` or `(department, salary)`, but not `salary` alone.
- **Partial index:** indexes only rows matching a condition, for example `CREATE INDEX ... ON employees(department) WHERE salary > 50000;` — smaller and cheaper when only a subset is queried.
- **Expression/functional index:** index on a computed expression, for example `LOWER(name)`. Queries must use the same expression to benefit.
- **Unique index:** enforces uniqueness while providing index speed (`UNIQUE` constraints create one automatically).
- **Clustered index:** determines physical row order (implementation varies by DB; PostgreSQL uses heap tables and a manual `CLUSTER` command; SQL Server/MySQL InnoDB have clustered indexes).
- **Non-clustered index:** a separate structure with pointers to rows; a table can have many.
- Avoid indexing every column; low-selectivity columns (few distinct values) and tiny tables benefit less. Every index adds write overhead because `INSERT`/`UPDATE`/`DELETE` must maintain it.

**When to add an index:** columns used often in `WHERE`, `JOIN` conditions, `ORDER BY` or `GROUP BY`, especially on large tables; foreign key columns (for joins and cascades); columns needing uniqueness. **When to avoid:** very small tables, rarely queried columns, write-heavy tables where read gains do not outweigh write cost.

**Verify with `EXPLAIN`:** after creating an index, run `EXPLAIN ANALYZE` and check whether the plan uses an index scan/bitmap scan and whether actual time improves.

---

## 16. Query Optimization

```sql
EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';
EXPLAIN ANALYZE SELECT * FROM employees WHERE department = 'Engineering';
```

- **Sequential scan:** reads the whole table. Normal for small tables or when a large fraction of rows match.
- **Index scan:** uses an index to find matching rows. Good when few rows match and the column is indexed.
- **Bitmap heap scan** (PostgreSQL): combines index matches then fetches pages; common for medium selectivity.
- **Query planner/optimizer:** estimates the cost of different plans using table statistics (row counts, distinct values, histograms) and picks the cheapest. `EXPLAIN` shows the estimated plan and costs; `EXPLAIN ANALYZE` actually executes and shows real time and row counts.

**How to read a basic plan:** indentation shows the tree of operations; read from inside out. Look for `Seq Scan`, `Index Scan`, `Bitmap Heap Scan`, `Hash Join`, `Nested Loop`, `Sort`, and compare "rows" estimated with "actual rows" after `ANALYZE`. Cost units are arbitrary but useful for comparing plans.

**Techniques:**
- Select only needed columns; avoid `SELECT *` in production and in subqueries/joins.
- Filter rows early with `WHERE` before joins/aggregations when possible.
- Avoid unnecessary joins and repeated subqueries; a CTE can compute once and be joined.
- Use `EXISTS` instead of `IN` for existence checks on large datasets.
- Make sure indexes match predicates; avoid functions on indexed columns unless you have an expression index; avoid leading wildcards (`LIKE '%x'`).
- Keep statistics current with `ANALYZE` (runs automatically in autovacuum but can be triggered manually).
- Paginate large results (`LIMIT`/`OFFSET` or keyset pagination).
- Measure with `EXPLAIN ANALYZE`; do not optimize based on guesses.

**Caution:** with very small tables (like our 10-row `employees`), the planner correctly prefers a sequential scan over an index — that does not mean the index is useless; it means scanning 10 rows is cheaper than using an index.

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

**How to understand it:** inside the transaction, the two updates are one logical unit (a transfer). If the second update fails (for example insufficient funds enforced by a `CHECK` constraint), `ROLLBACK` undoes the first update too — no money disappears. After `COMMIT`, both changes are permanent and visible to other transactions.

### ACID
- **Atomicity:** all or nothing.
- **Consistency:** the database moves from one valid state to another; constraints are respected.
- **Isolation:** concurrent transactions do not interfere improperly; the isolation level decides how much they can see of each other.
- **Durability:** once committed, data survives crashes (usually via a write-ahead log).

### Isolation levels and anomalies
| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | No | Possible | Possible |
| REPEATABLE READ | No | No | Possible (depends on DB) |
| SERIALIZABLE | No | No | No |

- **Dirty read:** reading uncommitted data from another transaction.
- **Non-repeatable read:** reading the same row twice and getting different values because another transaction committed a change.
- **Phantom read:** running the same range query twice and seeing new rows inserted by another transaction.
- **Lost update:** two transactions read the same value, both change it and one overwrites the other's change.

**How to remember isolation:** higher levels prevent more anomalies but reduce concurrency (more locking/aborting). Most databases default to `READ COMMITTED`; use `REPEATABLE READ`/`SERIALIZABLE` when correctness requires stable reads, and be ready to retry on serialization failures.

`SAVEPOINT` allows partial rollback:
```sql
SAVEPOINT sp1;
-- statements
ROLLBACK TO SAVEPOINT sp1;
```
**How it works:** `SAVEPOINT sp1` marks a point inside the transaction. If part of the work fails, `ROLLBACK TO SAVEPOINT sp1` undoes statements after the savepoint while keeping earlier work; the outer transaction continues. `RELEASE SAVEPOINT sp1` discards the savepoint; a full `ROLLBACK` aborts the whole transaction.

**Locks and deadlocks:** writes acquire row locks; a transaction holds them until commit/rollback. If transaction A locks row 1 and waits for row 2, while B locks row 2 and waits for row 1, that is a deadlock. The database detects it and aborts one transaction with an error; the application should retry. Keep transactions short and lock rows in consistent order to reduce deadlocks.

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

**How to understand it:** `raise_salary` takes a department and percentage, builds a `plpgsql` block and updates matching rows. `CALL` runs the procedure. Procedures can contain control flow (`IF`, loops, exceptions) and may commit/rollback depending on the database. In PostgreSQL, procedure parameters can be `IN` (default, passed in), `OUT` (returned) or `INOUT` (both).

### Function
```sql
CREATE OR REPLACE FUNCTION count_employees()
RETURNS BIGINT
LANGUAGE sql AS $$
    SELECT COUNT(*) FROM employees;
$$;

SELECT count_employees();
```

- A **function** returns a value and can be used inside SQL expressions (`SELECT annual_salary(salary) FROM employees`).
- A **procedure** performs actions and is called with `CALL`.

**Function vs procedure:** functions are for computations and reusable expressions; procedures are for multi-step operations/side effects. Functions can be used in `WHERE`, `SELECT`, `ORDER BY`; procedures cannot. Choose functions for calculations and procedures for administrative/business workflows.

**Advantages:** reusable server-side logic, fewer round-trips, consistent rules for all clients. **Disadvantages:** database-specific languages, harder to test/version/debug, business logic split between app and database.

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

**How to understand it:**
- The trigger function receives `NEW` (the new row for `INSERT`/`UPDATE`) and returns `NEW` to allow the operation; `OLD` is available for `UPDATE`/`DELETE`.
- `BEFORE INSERT OR UPDATE` runs the function before the row is written, so raising an exception blocks the change.
- `FOR EACH ROW` makes it a row-level trigger; `FOR EACH STATEMENT` runs once per statement.
- `AFTER` triggers run after the change and commonly write audit rows.
- PostgreSQL 11+ requires `EXECUTE FUNCTION`; older versions use `EXECUTE PROCEDURE`.
- **Advantages:** enforce rules regardless of client, audit trails, keep derived data updated. **Disadvantages:** hidden side effects, harder debugging/performance testing, interactions between triggers can surprise you.

**Practical ideas:** salary validation, audit log on updates, automatically updating `updated_at` timestamps, syncing summary tables.

---

## 19. Referential Integrity

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**How to understand it:** `customer_id` is a foreign key referencing `customers(id)`. The database prevents inserting an order for a customer that does not exist. `ON DELETE`/`ON UPDATE` decide what happens to orders when the referenced customer is deleted or its key changes.

- `CASCADE` — delete/update related rows automatically.
- `SET NULL` — set the referencing column to `NULL` (column must be nullable).
- `SET DEFAULT` — set the referencing column to its default (default must be a valid referenced value or NULL).
- `RESTRICT` / `NO ACTION` — prevent the operation if referenced rows exist. `RESTRICT` checks immediately; `NO ACTION` can be deferred until the end of the transaction (PostgreSQL default is NO ACTION).

**Choosing an action:** `CASCADE` when child rows have no meaning without the parent (order lines for an order); `SET NULL` when the relationship is optional (employee's manager leaves); `RESTRICT` when you want to force explicit cleanup (don't delete a department with employees).

---

## 20. DELETE vs TRUNCATE vs DROP

- `DELETE FROM table WHERE ...;` — deletes selected rows, fires row triggers, can be rolled back in many DBs (including PostgreSQL), slower on large tables because each row is processed and logged.
- `TRUNCATE TABLE table;` — removes all rows, cannot use `WHERE`, faster (deallocates pages), resets identity if requested (`RESTART IDENTITY`), does not fire `DELETE` triggers. Transaction behavior varies: rollback-able in PostgreSQL, implicitly commits in MySQL.
- `DROP TABLE table;` — removes the table structure and all data, plus indexes/constraints/triggers attached to the table.

**When to use each:**
- `DELETE` for selective row removal with a condition, or when triggers/audit/rollback behavior matters.
- `TRUNCATE` to quickly empty a whole table while keeping its structure (for example resetting staging/test data).
- `DROP` when the table itself is no longer needed (schema changes, cleanup).

---

## 21. SQL Security

### SQL Injection
Unsafe:
```python
query = f"SELECT * FROM users WHERE username = '{username}'"
```

If `username` is `' OR '1'='1`, the query becomes:
```sql
SELECT * FROM users WHERE username = '' OR '1'='1'
```
which returns every user because `'1'='1'` is always true.

Safe:
```python
cur.execute("SELECT * FROM users WHERE username = %s", (username,))
```

**How to understand the fix:** the database receives the SQL with a placeholder and the value separately. The value is never parsed as SQL syntax, even if it contains quotes, `--`, `;` or `DROP TABLE`. This is called a parameterized query or prepared statement.

- Always use parameterized queries/prepared statements.
- Never concatenate or f-string user input into SQL strings.
- Placeholders differ by driver: `%s` for psycopg/MySQL Connector, `?` for sqlite3/PyMySQL, `:name` named style for some libraries.
- Parameterization is for **values**; for dynamic table/column names or sort directions, validate against an allowlist.
- Use database roles and least privilege: the app should not connect as a superuser or have `DROP`/`SUPERUSER` rights it does not need.
- `GRANT` permissions; `REVOKE` when no longer needed, for example:
  ```sql
  GRANT SELECT, INSERT, UPDATE ON employees TO app_user;
  REVOKE DELETE ON employees FROM app_user;
  ```
- **Escaping** user input manually is fragile; rely on driver parameterization. Escape only for identifiers/patterns where parameters cannot be used, and validate strictly.

**Other good practices:** hash passwords (never store plaintext), keep credentials in environment variables/secrets managers, use TLS to the database, and log/monitor failed access attempts.

---

## 22. Python + SQL (DB-API)

Python talks to databases through **DB-API 2.0** drivers. The pattern is: connect → cursor → execute → fetch/commit → close.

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

**How to understand it:**
- `sqlite3.connect("app.db")` opens (or creates) the database file.
- `conn.cursor()` returns a cursor for running statements.
- `cur.execute(sql, params)` runs one statement; `?` is the SQLite placeholder. Data-modifying statements need `conn.commit()` to persist (sqlite3 starts transactions implicitly).
- `fetchall()` returns all remaining rows as a list of tuples; `fetchone()` returns one tuple or `None`; `fetchmany(n)` returns up to `n` tuples.
- Closing the cursor and connection releases resources; with `with` contexts this happens automatically.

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

**How to understand it:** psycopg uses `%s` placeholders. The connection and cursor context managers handle closing; in psycopg3 exiting the connection `with` block normally commits if no error occurred (and rolls back on error). The explicit `conn.commit()` above is harmless/clearer for learning. Never build the connection string from untrusted input; use environment variables for credentials.

### Python transaction pattern
```python
try:
    with conn.transaction():
        cur.execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (100, 1))
        cur.execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (100, 2))
except Exception:
    print("Transaction failed and was rolled back")
```

**How to understand it:** psycopg3's `conn.transaction()` context manager begins a transaction, commits on normal exit and rolls back if an exception leaves the block. Both updates succeed together or neither applies. With DB-API drivers that lack this helper, use `try: ...; conn.commit() except: conn.rollback(); raise` and close resources in `finally`/`with`.

**Python + SQL practical checklist:**
- `sqlite3` for local practice and small scripts; `psycopg` for PostgreSQL.
- Always parameterize queries (`?` for sqlite3, `%s` for psycopg/MySQL).
- Commit after writes; rollback on error; close connections/cursors with `with` or `finally`.
- Fetch only what you need (`fetchone`/`fetchmany` for large results).
- Handle database exceptions with specific messages and logging.
- Use connection pooling in web applications and environment variables for credentials.
- Never store passwords in plaintext; hash them.

---

## 23. Quickly Remember

- `WHERE` filters rows; `HAVING` filters groups.
- `JOIN` adds columns; `UNION` adds rows.
- `ROW_NUMBER` unique; `RANK` gaps; `DENSE_RANK` no gaps.
- `DELETE` rows; `TRUNCATE` all rows; `DROP` table.
- Indexes speed reads, slow writes.
- Parameterized queries prevent SQL injection.
- `COMMIT` saves; `ROLLBACK` undoes.
- Window functions keep rows; `GROUP BY` collapses them.
- CTE = named subquery; recursive CTE needs an anchor + termination condition.
- 1NF atomic values, 2NF no partial dependency, 3NF no transitive dependency.
- ACID: Atomicity, Consistency, Isolation, Durability.
- Foreign key actions: `CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT`, `NO ACTION`.

---

## Practice and Checkpoint

Work through Levels 9–21 in [`sql_advanced_practicals.md`](./sql_advanced_practicals.md), then build at least one Python + SQL CRUD project.

You are ready to move on when you can, without notes:

- Write scalar/`IN`/`EXISTS`/correlated subqueries and rewrite them with CTEs.
- Write and explain window functions, including ranking differences, `LAG`/`LEAD`, running totals and top-N per group.
- Design an ER schema and normalize it to 3NF, explaining anomalies and dependencies.
- Create/drop views and explain views vs materialized views.
- Create indexes and explain B-tree, composite, partial and expression indexes and their write cost.
- Read `EXPLAIN`/`EXPLAIN ANALYZE` and list optimization techniques.
- Explain ACID, isolation levels, anomalies, savepoints, locks and deadlocks.
- Write a procedure, function and trigger and decide when to use each.
- Explain referential integrity actions and `DELETE` vs `TRUNCATE` vs `DROP`.
- Prevent SQL injection with parameterized queries and manage roles and permissions.
- Use `sqlite3` and `psycopg` with CRUD, transactions, exception handling and context managers.
