# SQL Basics — A Readable Study Roadmap

This roadmap lists what to learn in **SQL fundamentals (sections 1–8)**, in the order that builds understanding. It is the first half of the SQL material; continue with `11. SQL Advanced/sql_advanced_roadmap.md` afterwards.

**How this section fits together:**
- **Theory explanations and examples:** [`sql_basics_theory.md`](./sql_basics_theory.md)
- **Hands-on practice (Levels 1–8):** [`sql_basics_practicals.md`](./sql_basics_practicals.md)

## How to Study This Roadmap

1. **Set up a real database.** PostgreSQL is used in the examples, but SQLite or MySQL work for most basics. Install `psql` or use a GUI (pgAdmin, DBeaver, TablePlus).
2. **Read one roadmap section, then its matching theory section, then run every example.**
3. **Create the `employees` practice table early** from `sql_basics_practicals.md`. Every topic after that can be practised on the same data.
4. **Write the SQL yourself before looking at the solutions.** Predict the columns and rows first, then run and compare.
5. **Explain each concept in one sentence.** "GROUP BY makes one row per group" is more useful than memorizing syntax.
6. **Finish with the checkpoint below** before starting SQL Advanced.

> **Request flow for a query:**
> ```text
> SELECT columns → FROM table → JOIN other tables → WHERE rows → GROUP BY groups
> → HAVING groups → ORDER BY → LIMIT/OFFSET
> ```
> Remember this order: it explains why `WHERE` filters rows before grouping while `HAVING` filters groups after aggregation.

---

## 1. SQL Fundamentals

**Plain-language idea:** a relational database stores data in tables linked by relationships, and SQL is the language used to define those tables and query the data.

**Topics to cover:**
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

**How to understand it:**
- **Database:** an organized collection of data. **DBMS:** software that manages databases (PostgreSQL, MySQL, SQLite, Oracle, SQL Server). **RDBMS:** a DBMS based on the relational model (tables + relationships).
- **Table** = relation; **row** = record/tuple; **column** = attribute/field; **schema** = the structure (tables, columns, types, constraints, indexes).
- **SQL is the language; PostgreSQL/MySQL are products that understand it.** Most SQL is similar across databases, but data types, functions and advanced features vary.
- **DDL** defines structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`); **DML** changes data (`INSERT`, `UPDATE`, `DELETE`); **DQL** queries data (`SELECT`); **DCL** controls permissions (`GRANT`, `REVOKE`); **TCL** manages transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`).

**Study task:** install a database tool, create a database called `practice`, and run `SELECT version();` (PostgreSQL) or `SELECT sqlite_version();` (SQLite) to confirm the connection works.

---

## 2. SQL Data Types

**Plain-language idea:** every column has a data type that controls what values it can hold, how much space it uses and which operations make sense.

**Topics to cover:**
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

**How to understand it:**
- `CHAR(n)` is fixed-length and pads with spaces; `VARCHAR(n)` stores variable-length text up to `n`; `TEXT` stores unlimited text (in PostgreSQL there is little practical performance difference from `VARCHAR`).
- `SMALLINT`, `INT`, `BIGINT` are 2, 4 and 8 bytes; `BIGINT` holds much larger numbers.
- `SERIAL` / `BIGSERIAL` are PostgreSQL auto-incrementing integer pseudo-types (4-byte / 8-byte); modern PostgreSQL often uses `GENERATED ... AS IDENTITY` instead.
- `DECIMAL`/`NUMERIC` store exact numbers with specified precision and scale — use for money. `FLOAT`/`REAL` store approximate binary floating-point values and can show rounding errors.
- `DATE`, `TIME`, `TIMESTAMP` store date/time; `TIMESTAMPTZ` stores a timezone-aware timestamp in UTC; `INTERVAL` represents a duration.
- `JSON` stores JSON text as-is; `JSONB` stores a decomposed binary form that supports indexing and faster operators (PostgreSQL). `UUID` stores 128-bit identifiers; `ARRAY` stores arrays; `BYTEA`/`BLOB` stores binary data.

**Study task:** create a test table using each type and try inserting invalid values (for example text into an `INT` column, too-long text into `VARCHAR(3)`).

---

## 3. Keys and Constraints

**Plain-language idea:** keys identify rows and connect tables; constraints are rules the database enforces so bad data cannot enter.

**Topics to cover:**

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

**How to understand it:**
- **Super key:** any set of columns that uniquely identifies a row. **Candidate key:** a minimal super key. **Primary key:** the candidate key chosen to identify rows (unique, not null). **Alternate key:** candidate keys not chosen as primary (often enforced with `UNIQUE`).
- **Composite key:** a key made from multiple columns. **Natural key:** a real-world value like email; **surrogate key:** a generated value like `id SERIAL`.
- **Foreign key:** a column (or columns) referencing a primary/unique key in another table, enforcing referential integrity.
- `NOT NULL` requires a value; `UNIQUE` forbids duplicate values (in PostgreSQL multiple `NULL`s are allowed); `CHECK` requires a condition; `DEFAULT` supplies a value when none is given; `PRIMARY KEY` = unique + not null; `FOREIGN KEY` links tables.

**Study task:** write `CREATE TABLE` statements for `departments` and `employees` with a primary key, a foreign key, a unique email, a NOT NULL name, a CHECK on salary and a DEFAULT department/status.

---

## 4. Basic SQL Queries

**Plain-language idea:** `SELECT` asks questions of a table. `WHERE` filters rows; `ORDER BY` sorts; `LIMIT` and `OFFSET` restrict how many rows come back.

**Topics to cover:**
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

**How to understand it:**
- `SELECT *` returns every column; naming columns is clearer and often faster.
- `DISTINCT` removes duplicate result rows.
- `AND` requires both conditions; `OR` requires either; `NOT` negates (parentheses control grouping).
- `IN ('A', 'B')` checks membership; `BETWEEN a AND b` is inclusive; `LIKE` does pattern matching (`%` = any sequence, `_` = one character) and is case-sensitive in PostgreSQL, while `ILIKE` is case-insensitive.
- `IS NULL` / `IS NOT NULL` test for missing values; you cannot use `= NULL`.
- `ORDER BY salary DESC, name ASC` sorts by the first column, then breaks ties with the second. `LIMIT n OFFSET m` returns `n` rows after skipping `m`.

**Study task:** on the `employees` table, write queries for each clause above and predict the result before running.

---

## 5. SQL Functions

**Plain-language idea:** functions compute values. Aggregate functions collapse many rows into one summary; scalar functions transform individual values; date and conditional functions handle time and logic.

**Topics to cover:**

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

**How to understand it:**
- `COUNT(*)` counts rows; `COUNT(column)` counts non-null values in that column; `SUM`, `AVG`, `MIN`, `MAX` aggregate numeric values. Aggregates return one row when used without `GROUP BY`.
- Scalar functions work row by row: `UPPER('abc')`, `LENGTH(name)`, `ROUND(salary, 1)`, `ABS(-5)`.
- Date functions: `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` return the current values; `EXTRACT(YEAR FROM joining_date)` gets a part; `joining_date + INTERVAL '30 days'` adds a duration.
- `CASE WHEN ... THEN ... ELSE ... END` returns different values based on conditions; `COALESCE(a, b, c)` returns the first non-null argument; `NULLIF(a, b)` returns `NULL` if `a = b`, else `a`.

**Study task:** produce a table of employee names with uppercase names, salary rounded to 1 decimal, a high/medium/low salary band, and a fallback value for null manager IDs.

---

## 6. GROUP BY and HAVING

**Plain-language idea:** `GROUP BY` collects rows with the same value(s) into groups, then aggregate functions calculate one summary per group. `HAVING` filters those groups.

**Topics to cover:**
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

**How to understand it:** in `SELECT department, AVG(salary) FROM employees GROUP BY department`, the database first makes one group per department, then computes the average for each group. Non-aggregated columns in the `SELECT` must normally appear in `GROUP BY`. **`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation** — for example `WHERE salary > 0` then `GROUP BY department HAVING AVG(salary) > 50000`.

**Study task:** solve the four practical problems above on the `employees` table and explain which clause you used for filtering and why.

---

## 7. SQL Joins

**Plain-language idea:** joins combine columns from related tables by matching rows. The join type decides what happens to rows without a match.

**Topics to cover:**
- `INNER JOIN`
- `LEFT JOIN` / `LEFT OUTER JOIN`
- `RIGHT JOIN` / `RIGHT OUTER JOIN`
- `FULL OUTER JOIN`
- `CROSS JOIN`
- `SELF JOIN`
- Joining multiple tables (3+)
- `JOIN` vs `UNION`
- Understanding join conditions and duplicate rows

**How to understand it:**
- `INNER JOIN` returns only matching rows from both tables.
- `LEFT JOIN` returns all rows from the left table plus matches from the right; unmatched right columns become `NULL`.
- `RIGHT JOIN` is the mirror image (all rows from the right table).
- `FULL OUTER JOIN` returns all rows from both tables, with `NULL`s where there is no match.
- `CROSS JOIN` returns every combination (Cartesian product); `SELF JOIN` joins a table to itself (for example employees to their managers using `manager_id = employee_id`).
- Chain joins for 3+ tables; join conditions belong in `ON`. A `LEFT JOIN ... WHERE right.id IS NULL` finds rows in the left table with no match (anti-join).
- Duplicate output rows can come from one-to-many relationships; `DISTINCT` or proper grouping may be needed.
- `JOIN` adds columns horizontally; `UNION` stacks rows vertically.

**Study task:** create `departments` and join it with `employees` using each join type; then write a self-join to display each employee with their manager's name.

---

## 8. UNION and Set Operations

**Plain-language idea:** set operations combine the results of two `SELECT` queries that have the same number of columns with compatible types. They work on rows, not columns.

**Topics to cover:**
- `UNION` (removes duplicates)
- `UNION ALL` (keeps duplicates)
- `INTERSECT`
- `EXCEPT`
- Column count/type compatibility rules
- JOIN vs UNION

**How to understand it:**
- `UNION` combines two result sets and removes duplicate rows; `UNION ALL` keeps duplicates and is faster.
- `INTERSECT` returns rows present in both result sets; `EXCEPT` returns rows in the first result set that are not in the second.
- All participating queries must have the same number of columns with compatible data types; column names come from the first query.
- `JOIN` combines columns from two tables side by side; `UNION`/`UNION ALL` stacks rows from two queries.

**Study task:** create two simple queries over the same columns (for example employees in Engineering vs employees in Sales) and run `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` on them.

---

## Final Checkpoint

You are ready for SQL Advanced when you can:

- Explain SQL, DBMS, RDBMS, table/row/column/schema and the five SQL command categories.
- Choose appropriate data types and explain `CHAR` vs `VARCHAR`, `INT` vs `BIGINT`, `DECIMAL` vs `FLOAT`, `JSON` vs `JSONB`.
- Distinguish primary, foreign, candidate, alternate, super, composite, natural and surrogate keys, and use `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.
- Write `SELECT` queries with filtering (`WHERE`, `IN`, `BETWEEN`, `LIKE`/`ILIKE`, `IS NULL`), `DISTINCT`, sorting and `LIMIT`/`OFFSET`.
- Use aggregate, scalar, date and conditional functions.
- Explain `GROUP BY`, write `HAVING` filters and explain `WHERE` vs `HAVING`.
- Write inner, left, right, full outer, cross and self joins, and join 3+ tables.
- Use `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` and explain `JOIN` vs `UNION`.
- Solve Levels 1–8 in [`sql_basics_practicals.md`](./sql_basics_practicals.md) with reasonable confidence.
