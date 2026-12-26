# SQL Advanced — Practical Practice Guide

This guide contains **Levels 9–21** of advanced SQL practice. It uses the **same `employees` table and sample data** as [`10. SQL Basics/sql_basics_practicals.md`](../10.%20SQL%20Basics/sql_basics_practicals.md), so you can load the table once and continue practising.

**Companion files:**
- **Roadmap and study tasks:** [`sql_advanced_roadmap.md`](./sql_advanced_roadmap.md)
- **Explained theory and examples:** [`sql_advanced_theory.md`](./sql_advanced_theory.md)
- **Earlier practical levels (1–8):** [`10. SQL Basics/sql_basics_practicals.md`](../10.%20SQL%20Basics/sql_basics_practicals.md)

## How to Use This File

1. **Finish SQL Basics Levels 1–8 first.** Advanced questions assume you can write `WHERE`, `GROUP BY`, `HAVING`, joins and set operations.
2. **Load the `employees` table and sample data once.** Run `SELECT COUNT(*) FROM employees;` and confirm it returns **10** rows.
3. **Work one level at a time.** Read the goal, then try the questions before looking at the reference solutions. Cover the solution block while solving.
4. **Predict the result shape first.** Ask: *How many columns? One row or many rows? One row per employee or one row per department?* Then write the query and run it.
5. **Compare results, not just query text.** Many correct solutions exist. Check whether your query returns the same rows and columns as the reference, then ask which version is clearer, safer or faster.
6. **Run on a real database.** Most examples work in PostgreSQL or SQLite. **Levels 16–18** use PostgreSQL procedures, functions and triggers, so use PostgreSQL 11+ for those levels.
7. **Do not rush through Level 19.** Run the Python script in a temporary folder; it creates a small SQLite database and deletes its test row.
8. **Re-solve missed questions from memory** after a day or a few days. If you can write the query again without notes, you have learned it.

> **About the data:** There are 10 employees: Engineering has 4 (Alice, Bob, Frank, Ivan), Sales has 3 (Charlie, David, Heidi), HR has 2 (Eva, Grace) and Marketing has 1 (Judy). The average salary is 56,200; the highest is 85,000 (Bob) and the lowest is 25,000 (Frank). Some `manager_id` values (11, 12 and 13) do not exist as employees in this sample. That is useful for practising `LEFT JOIN` and missing-manager cases.

---

## Practice Table — `employees`

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    job_role VARCHAR(50),
    salary NUMERIC(10,2),
    joining_date DATE,
    city VARCHAR(50),
    experience_years INT,
    manager_id INT,
    performance_score NUMERIC(3,1)
);
```

### Sample Data

```sql
INSERT INTO employees VALUES
(1, 'Alice',   'Engineering', 'Developer',  65000, '2022-01-15', 'Kochi',   3, 10, 9.0),
(2, 'Bob',     'Engineering', 'Senior Dev', 85000, '2020-06-10', 'Kochi',   6, 10, 8.5),
(3, 'Charlie', 'Sales',       'Sales Rep',  45000, '2023-03-20', 'Kochi',   2, 11, 7.0),
(4, 'David',   'Sales',       'Sales Lead', 60000, '2021-07-01', 'Kochi',   5, 11, 8.0),
(5, 'Eva',     'HR',          'HR Exec',    40000, '2024-02-12', 'Kochi',   1, 12, 6.5),
(6, 'Frank',   'Engineering', 'Intern',     25000, '2024-09-01', 'Kochi',   0, 10, 7.5),
(7, 'Grace',   'HR',          'HR Manager', 70000, '2019-11-05', 'Kochi',   7, 12, 9.0),
(8, 'Heidi',   'Sales',       'Sales Rep',  42000, '2023-01-10', 'Kochi',   2, 11, 6.8),
(9, 'Ivan',    'Engineering', 'DevOps',     72000, '2021-05-17', 'Kochi',   5, 10, 8.2),
(10, 'Judy',   'Marketing',   'Marketing Lead', 58000, '2022-08-08', 'Kochi', 4, 13, 8.0);
```

**How to read the table:** `employee_id` uniquely identifies each employee. `manager_id` points back to another employee's `employee_id`, which is why this table can be joined to itself. `joining_date` is a date and `salary` is an exact decimal number.

---

# Level 9 — Subqueries

**Goal:** use a query inside another query to compute a value or list before the outer query filters rows.

### Questions
1. Find employees earning above the average salary.
2. Find the employee with the second-highest salary.
3. Find employees whose salary is above the average salary of their department.
4. Find the department of the lowest-paid employee.
5. Find departments with more than 2 employees using a subquery.

### How to think about it
- A **subquery** is a complete query placed inside another query.
- A **scalar subquery** returns exactly one value, such as `AVG(salary)`.
- A **correlated subquery** references a column from the outer query (for example `e.department`), so its result can change for each outer row.
- To find a second row, sort first and then skip one row with `OFFSET 1`.
- Type the inner query by itself first, run it, confirm the value or rows, then place it inside the outer query.

### Reference Solutions

```sql
SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);

SELECT employee_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

SELECT e.employee_name, e.salary, e.department
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) FROM employees e2 WHERE e2.department = e.department
);

SELECT department FROM employees
WHERE salary = (SELECT MIN(salary) FROM employees);

SELECT department, COUNT(*) AS cnt
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

**How the solutions work:**
- **Q1:** the inner query computes one average for the whole company. The outer query keeps employees whose salary is greater than that number.
- **Q2:** sorting highest-to-lowest puts the highest salary first. `LIMIT 1 OFFSET 1` skips the first row and returns the next row.
  - *Caveat:* if two employees tie for highest salary, this returns one of the tied employees, not a distinct second-highest amount. Using `DENSE_RANK()` is safer when ties matter.
- **Q3:** this is a correlated subquery. For each employee row, the inner query averages salaries of employees in the **same department** (`e2.department = e.department`). The employee is kept only if their salary is above that department average.
- **Q4:** the inner query finds the single minimum salary. The outer query finds the employee(s) earning exactly that amount and returns the department.
- **Q5:** the reference solution uses `GROUP BY` and `HAVING` to keep groups with a count greater than 2. All rows are grouped by department, then `HAVING COUNT(*) > 2` filters the groups.

**If Q5 must use a subquery**, wrap the grouped counts in a derived table and filter outside it:

```sql
SELECT department, cnt
FROM (
    SELECT department, COUNT(*) AS cnt
    FROM employees
    GROUP BY department
) AS dept_counts
WHERE cnt > 2;
```

**Common mistakes:** forgetting the table alias on the outer query (`e.department`) or comparing the correlated column with `=` incorrectly. Also remember `WHERE salary > AVG(salary)` is invalid because aggregate functions cannot be used directly in `WHERE`; compute the average in a subquery first.

---

# Level 10 — Self JOIN

**Goal:** join a table to itself by giving it two aliases, so you can compare related rows such as employee and manager.

### Questions
1. Show each employee and their manager's name.
2. Show employees who have no manager.
3. Show employees and manager names, ordered by department.

### How to think about it
- Treat the table as two copies: `employees e` for the employee and `employees m` for the manager.
- The join condition is `e.manager_id = m.employee_id`.
- Use `LEFT JOIN` when an employee might not have a matching manager row. In that case, manager columns become `NULL`.
- `manager_id IS NULL` means no manager ID was assigned in the data. `m.employee_id IS NULL` (after a left join) means the stored manager ID did not match any employee in the table. In this sample, managers 11, 12 and 13 are missing as employee rows.

### Reference Solutions

```sql
SELECT e.employee_name AS employee, m.employee_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;

SELECT employee_name FROM employees WHERE manager_id IS NULL;

SELECT e.employee_name, e.department, m.employee_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id
ORDER BY e.department;
```

**How the solutions work:**
- **Q1:** `LEFT JOIN` keeps every employee, even if the manager row is missing. Employees whose manager ID is 11, 12 or 13 show `NULL` as manager.
- **Q2:** this returns no rows on the sample data because every employee has a non-NULL `manager_id`. To test the query, insert a temporary employee with `manager_id` set to `NULL`, or run a `LEFT JOIN` query and inspect where `m.employee_id IS NULL`.
- **Q3:** same as Q1, plus `ORDER BY e.department` groups departments alphabetically in the output.

**Common mistakes:** using `INNER JOIN` when you meant `LEFT JOIN` will silently drop employees who have no matching manager. Without aliases, column names such as `employee_name` are ambiguous.

---

# Level 11 — CTE

**Goal:** use a Common Table Expression (`WITH ... AS (...)`) to name a query result and make multi-step queries readable.

### Questions
1. Find employees earning more than the average salary using a CTE.
2. Show department averages using a CTE and join it with employees.
3. Find departments with an average salary above 60000 using a CTE.
4. Generate numbers 1–10 with a recursive CTE.

### How to think about it
- A CTE is like a temporary named result table that exists only for the query that follows it.
- Read a CTE from top to bottom: first compute a named result, then use it in the main query.
- Multiple CTEs are separated by commas and later CTEs can use earlier ones.
- A **recursive CTE** needs an anchor query, `UNION ALL`, a recursive query that references itself, and a stop condition. Without the stop condition, it never finishes.

### Reference Solutions

```sql
WITH avg_sal AS (SELECT AVG(salary) AS avg_salary FROM employees)
SELECT employee_name, salary FROM employees, avg_sal WHERE salary > avg_salary;

WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees GROUP BY department
)
SELECT e.employee_name, e.department, d.avg_salary
FROM employees e JOIN dept_avg d USING (department);

WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees GROUP BY department
)
SELECT department, avg_salary FROM dept_avg WHERE avg_salary > 60000;

WITH RECURSIVE nums AS (
    SELECT 1 AS n
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 10
)
SELECT * FROM nums;
```

**How the solutions work:**
- **Q1:** the CTE `avg_sal` returns one row with one value. The main query combines each employee row with that single row (a cross join with one row) and filters by salary.
- **Q2:** `dept_avg` computes one row per department. Joining it with `employees` on `department` attaches each department's average to every employee in that department.
- **Q3:** `dept_avg` computes averages first; the main query simply filters the CTE rows with `avg_salary > 60000`.
- **Q4:** `SELECT 1 AS n` is the anchor row. `UNION ALL` adds `n + 1` as long as `n < 10`, producing 1 through 10. The `WHERE n < 10` is essential to stop recursion.

**Portability note:** `WITH RECURSIVE` is PostgreSQL/SQLite/MySQL syntax. SQL Server uses a slightly different recursive CTE syntax (without the `RECURSIVE` keyword).

---

# Level 12 — Window Functions

**Goal:** calculate rankings, offsets and running totals across related rows **without collapsing** the rows the way `GROUP BY` does.

### Questions
1. Rank employees by salary descending.
2. Rank employees within each department by salary descending.
3. Find the second-highest salary in each department using `ROW_NUMBER()`.
4. Show each employee's salary and the previous employee's salary (ordered by salary).
5. Show a running total of salaries by department.

### How to think about it
- `OVER (...)` defines the "window" of rows a window function looks at.
- `PARTITION BY department` restarts the calculation for each department.
- `ORDER BY salary DESC` inside `OVER` defines the order used for ranking or offset functions.
- `ROW_NUMBER()`, `RANK()` and `DENSE_RANK()` handle ties differently.
- `LAG()` looks at the previous row in the window order; `SUM(...) OVER (...)` with an order calculates a running total.
- A window function cannot be used directly in `WHERE`, because `WHERE` runs before window calculations. Wrap it in a CTE or subquery, then filter the outer query.

### Reference Solutions

```sql
SELECT employee_name, salary,
       RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;

SELECT employee_name, department, salary,
       DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;

WITH ranked AS (
    SELECT employee_name, department, salary,
           ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn = 2;

SELECT employee_name, salary,
       LAG(salary) OVER (ORDER BY salary) AS previous_salary
FROM employees;

SELECT employee_name, department, salary,
       SUM(salary) OVER (PARTITION BY department ORDER BY employee_id) AS running_total
FROM employees;
```

**How the solutions work:**
- **Q1:** `RANK() OVER (ORDER BY salary DESC)` ranks all rows by salary. Tied salaries get the same rank and later ranks skip numbers.
- **Q2:** `PARTITION BY department` restarts the ranking for each department. Here the reference solution uses `DENSE_RANK()`, which gives ties the same rank without gaps.
- **Q3:** the CTE computes `ROW_NUMBER()` per department. Filtering `rn = 2` in the outer query returns exactly one second-row employee per department (ties are broken arbitrarily when salaries are equal).
- **Q4:** `LAG(salary) OVER (ORDER BY salary)` returns the salary from the previous row in ascending salary order. The first row gets `NULL`. If two salaries are equal, add a tie-breaking column such as `employee_id` to the `ORDER BY` to get deterministic results.
- **Q5:** `SUM(salary) OVER (PARTITION BY department ORDER BY employee_id)` keeps one output row per employee and computes a running sum of salaries in each department up to the current employee in `employee_id` order.

**Remember the differences for `[100, 100, 90]`:**
- `ROW_NUMBER()` → 1, 2, 3 (always unique)
- `RANK()` → 1, 1, 3 (ties share a rank; gap after ties)
- `DENSE_RANK()` → 1, 1, 2 (ties share a rank; no gaps)

---

# Level 13 — Set Operations

**Goal:** combine the result rows of two compatible `SELECT` queries with `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT`.

Use two queries with compatible columns (same number of columns and compatible data types) to practise set operations:

```sql
SELECT employee_name AS name FROM employees WHERE department = 'Engineering'
UNION
SELECT employee_name AS name FROM employees WHERE department = 'Sales';

SELECT employee_name AS name FROM employees WHERE salary > 60000
UNION ALL
SELECT employee_name AS name FROM employees WHERE experience_years > 5;

SELECT department FROM employees WHERE salary > 60000
INTERSECT
SELECT department FROM employees WHERE experience_years > 5;

SELECT department FROM employees
EXCEPT
SELECT department FROM employees WHERE salary > 70000;
```

**How the queries work:**
- **`UNION`** combines both results and removes duplicate rows. The first query returns Engineering and Sales names; since no employee appears in both departments, all 7 rows are distinct.
- **`UNION ALL`** keeps all rows including duplicates. An employee who satisfies both conditions (salary > 60000 and experience > 5 years) appears twice.
- **`INTERSECT`** returns only values that appear in both query results. Here both queries return departments, so you get departments that have at least one high earner and at least one highly experienced employee.
- **`EXCEPT`** returns values from the first query that are not in the second query. This returns departments that have employees but none earning more than 70000.

**Common rules:** column names come from the first `SELECT`; use `ORDER BY` once at the very end if you need sorted output. Set operations compare whole rows, so if you select two or more columns, all selected values must match for a duplicate to be removed.

---

# Level 14 — Views

**Goal:** save a query under a name with `CREATE VIEW` and query it like a table.

### Questions
1. Create a view `high_earners` for employees with salary > 60000.
2. Query the view.
3. Create a view showing department and average salary.
4. Drop the views.

### How to think about it
- A view stores a **query definition**, not a separate copy of the data. Querying the view runs its `SELECT` against the current base table.
- Use views to reuse a complex query, hide columns or present a simpler interface.
- Drop views with `DROP VIEW view_name;`. If you only want to change a view's query, PostgreSQL supports `CREATE OR REPLACE VIEW`.

### Reference Solutions

```sql
CREATE VIEW high_earners AS
SELECT employee_name, department, salary FROM employees WHERE salary > 60000;

SELECT * FROM high_earners;

CREATE VIEW dept_summary AS
SELECT department, AVG(salary) AS avg_salary FROM employees GROUP BY department;

DROP VIEW high_earners;
DROP VIEW dept_summary;
```

**How the solutions work:**
- `high_earners` returns the name, department and salary of employees earning more than 60000 each time it is queried.
- `dept_summary` returns one row per department with its average salary.
- After dropping the views, selecting from them produces an error because the view definitions no longer exist.

**Common mistakes:** forgetting that views with aggregates or joins are usually read-only; do not try to update them as if they were tables. Also query the view after changing the base table to observe that it reflects current data.

---

# Level 15 — Advanced Mixed Questions

**Goal:** combine subqueries, joins, grouping and window functions to solve multi-step questions.

### Questions
1. Find the third-highest salary.
2. Find employees who earn more than their department average.
3. Find employees who have the same manager as Alice.
4. For each department, show the highest-paid employee.
5. Find departments where the highest salary is more than double the lowest salary.
6. Find employees who joined before their manager (use manager's joining date).
7. Find the top 2 highest-paid employees per department using a CTE.

### How to think about it
- Read each question carefully to decide whether you need **one row per employee** or **one row per department**.
- If a question says "same manager as Alice", first find Alice's manager ID in a subquery, then match other employees to it.
- If it says "per department" and asks for one winner, use `ROW_NUMBER()` in a CTE and filter `rn = 1`.
- For manager questions, remember to self-join `employees` to `employees`.

### Reference Solutions

```sql
-- 1
SELECT employee_name, salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 2;

-- 2
SELECT e.employee_name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) FROM employees e2 WHERE e2.department = e.department
);

-- 3
SELECT employee_name FROM employees
WHERE manager_id = (SELECT manager_id FROM employees WHERE employee_name = 'Alice');

-- 4
SELECT employee_name, department, salary
FROM (
    SELECT employee_name, department, salary,
           ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
    FROM employees
) t
WHERE rn = 1;

-- 5
SELECT department
FROM employees
GROUP BY department
HAVING MAX(salary) > 2 * MIN(salary);

-- 6
SELECT e.employee_name, e.joining_date, m.employee_name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id
WHERE e.joining_date < m.joining_date;

-- 7
WITH ranked AS (
    SELECT employee_name, department, salary,
           DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk <= 2;
```

**How the solutions work and what to watch for:**
1. **Third-highest salary:** `ORDER BY salary DESC LIMIT 1 OFFSET 2` skips the top two rows and returns the third row. As with Q2 of Level 9, ties are row-based, not distinct salary values. For a distinct third-highest salary amount, use `DENSE_RANK()` in a CTE and filter `rnk = 3`.
2. **Above department average:** a correlated subquery compares each employee with the average of their own department.
3. **Same manager as Alice:** the inner query returns Alice's `manager_id` (10). The outer query returns everyone with manager ID 10. **Note:** the reference query also returns Alice herself, because Alice's manager ID equals her own manager ID. To exclude Alice, add `AND employee_name <> 'Alice'`.
4. **Highest-paid employee per department:** the subquery computes `ROW_NUMBER()` partitioned by department and ordered by salary descending. Filtering `rn = 1` gives one row per department. If ties should all be shown, use `DENSE_RANK()` and filter `rnk = 1` instead.
5. **Highest more than double lowest:** `GROUP BY department` collapses each department; `HAVING MAX(salary) > 2 * MIN(salary)` keeps only departments where that is true. Here only Engineering qualifies.
6. **Joined before manager:** self-join on `manager_id = employee_id`, then compare the employee's `joining_date` with the manager's `joining_date`. Employees whose manager IDs (11, 12, 13) are missing from the table do not appear because an inner join requires a matching manager row.
7. **Top 2 per department:** `DENSE_RANK()` assigns 1, 2, ... to salary levels within each department; `rnk <= 2` returns all employees in the top two salary levels. If there are salary ties at the boundary, more than two rows can appear. Use `ROW_NUMBER()` if you need exactly two rows per department.

---

# Level 16 — Stored Procedures

**Goal:** create a reusable procedure that performs an action, then call it with `CALL`.

### Questions
1. Create a procedure to increase salary by a percentage for a given department.
2. Call it for Engineering with 10%.

### How to think about it
- A **stored procedure** is a named block of SQL and procedural logic stored in the database.
- In PostgreSQL, procedures use `CREATE OR REPLACE PROCEDURE ... LANGUAGE plpgsql AS $$ BEGIN ... END; $$;`.
- Call it with `CALL procedure_name(arguments);` — not with `SELECT`.
- Remember that this changes data permanently unless you run it inside a transaction and roll back.

### Reference Solution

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

**How it works:** the procedure takes a department name (`dept`) and a percentage (`pct`). Inside the `BEGIN ... END` block it runs an `UPDATE` affecting all employees in that department, multiplying each salary by `1 + pct / 100`. Calling `raise_salary('Engineering', 10)` increases Engineering salaries by 10%. Verify with:

```sql
SELECT employee_name, salary FROM employees WHERE department = 'Engineering';
```

**Requirements and tips:** this syntax needs **PostgreSQL 11+** and a PL/pgSQL-capable database. If you want to test safely, run the `CALL` inside `BEGIN; ... ROLLBACK;` and confirm the salaries return to their original values. Compare with functions in Level 17: procedures usually perform actions and are invoked with `CALL`.

---

# Level 17 — User-Defined Functions

**Goal:** create a reusable scalar function that returns a value and use it inside a query.

### Questions
1. Create a function that returns the annual salary of an employee.
2. Use it in a query.

### How to think about it
- A **user-defined function** packages a calculation. A scalar function returns one value.
- Define it with `RETURNS type` and call it anywhere an expression is allowed, including `SELECT`.
- Here the input is a monthly salary (`salary` column) and the output is that amount multiplied by 12.

### Reference Solution

```sql
CREATE OR REPLACE FUNCTION annual_salary(monthly NUMERIC)
RETURNS NUMERIC LANGUAGE sql AS $$
    SELECT monthly * 12;
$$;

SELECT employee_name, annual_salary(salary) AS annual FROM employees;
```

**How it works:** the function takes one numeric argument named `monthly` and returns `monthly * 12`. The `SELECT` calls `annual_salary(salary)` once per employee row and labels the result `annual`.

**Function vs procedure:** this function only computes and returns a value, so it can be used inside expressions. The procedure in Level 16 performs an `UPDATE` and is called with `CALL`.

---

# Level 18 — Triggers

**Goal:** automatically run a check whenever a row is inserted or updated.

### Question
1. Create a trigger that prevents inserting or updating a salary below 1000.

### How to think about it
- A **trigger** is database code that fires automatically in response to an event such as `INSERT`, `UPDATE` or `DELETE`.
- In PostgreSQL, you first create a **trigger function** returning `TRIGGER`, then attach it to the table with `CREATE TRIGGER`.
- A `BEFORE INSERT OR UPDATE` trigger can inspect `NEW` and raise an exception to stop the operation.
- `FOR EACH ROW` runs the trigger once per affected row.

### Reference Solution

```sql
CREATE OR REPLACE FUNCTION validate_salary()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.salary < 1000 THEN
        RAISE EXCEPTION 'Salary must be at least 1000';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_salary
BEFORE INSERT OR UPDATE ON employees
FOR EACH ROW EXECUTE FUNCTION validate_salary();
```

**How it works:** when a row is inserted or updated, the trigger function receives the proposed row as `NEW`. If `NEW.salary < 1000`, it raises an exception and the statement fails. Otherwise `RETURN NEW` allows the operation to continue.

**How to test it:**

```sql
-- This should succeed:
UPDATE employees SET salary = 5000 WHERE employee_id = 6;

-- This should fail with "Salary must be at least 1000":
UPDATE employees SET salary = 500 WHERE employee_id = 6;
```

**Notes:** `EXECUTE FUNCTION` is PostgreSQL 11+ syntax; older PostgreSQL used `EXECUTE PROCEDURE`. Use `AFTER` triggers for audit logging because they run after the row change. Remember that a trigger can add hidden behavior, so document it clearly.

---

# Level 19 — Python + SQL Integration

**Goal:** connect Python to a database, run parameterized CRUD operations, commit changes and close resources.

Using `sqlite3` (placeholders `?`):

```python
import sqlite3

conn = sqlite3.connect("employees.db")
cur = conn.cursor()

cur.execute("""
CREATE TABLE IF NOT EXISTS employees (
    id INTEGER PRIMARY KEY,
    name TEXT,
    department TEXT,
    salary REAL
)
""")

# Insert
cur.execute(
    "INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)",
    ("Alice", "Engineering", 65000),
)

# Read
cur.execute("SELECT * FROM employees WHERE salary > ?", (50000,))
print(cur.fetchall())

# Update
cur.execute("UPDATE employees SET salary = ? WHERE name = ?", (70000, "Alice"))

# Delete
cur.execute("DELETE FROM employees WHERE name = ?", ("Alice",))

conn.commit()
conn.close()
```

**Practice:** convert the same CRUD operations to PostgreSQL using `psycopg` and `%s` placeholders.

**How the script works:**
- `sqlite3.connect("employees.db")` opens a database file in the current folder (and creates it if it does not exist).
- `conn.cursor()` creates a cursor used to execute SQL.
- The `CREATE TABLE IF NOT EXISTS` statement creates the practice table.
- The `INSERT` uses `?` placeholders and a tuple of values. Parameterized queries prevent SQL injection because the driver sends the SQL structure and the values separately.
- The `SELECT` filters rows with `salary > ?` and `cur.fetchall()` returns a list of result tuples.
- The `UPDATE` changes Alice's salary; the `DELETE` removes rows named Alice.
- `conn.commit()` saves all changes. Without a commit, changes in `sqlite3` are not permanently saved in the database.
- `conn.close()` releases the connection.

**Try this next:** run the script in a temporary folder, query the database before and after each operation, then rewrite it with `psycopg`:

```python
# Skeleton for your practice — fill in your connection details
import psycopg

with psycopg.connect("dbname=yourdb user=youruser password=yourpassword host=localhost") as conn:
    with conn.cursor() as cur:
        # Use %s placeholders instead of ?
        pass
```

**Important:** never put real passwords in source files. Use environment variables or a local secrets file for connection details.

---

# Level 20 — Database Design & ER Diagram

**Goal:** design a small School Management System schema from entities, relationships and keys.

Design a **School Management System**:

- Students (`student_id`, name, email, date_of_birth)
- Teachers (`teacher_id`, name, email, subject)
- Courses (`course_id`, course_name, teacher_id)
- Enrollments (`enrollment_id`, student_id, course_id, grade)

Draw the ER diagram and identify:
- Primary and foreign keys
- One-to-many and many-to-many relationships
- Junction table (`enrollments`)

### How to think about the design
- **Students** and **Courses** have a many-to-many relationship: one student can take many courses, and one course can have many students. `enrollments` is the **junction table** that connects them.
- **Teachers** and **Courses** have a one-to-many relationship: one teacher can teach many courses, while each course has one teacher (`teacher_id` is on the `courses` side).
- Each table has a **primary key** (`student_id`, `teacher_id`, `course_id`, `enrollment_id`).
- **Foreign keys** are `courses.teacher_id`, `enrollments.student_id`, and `enrollments.course_id`.

A simple relationship sketch:

```text
teachers 1 ──── N courses 1 ──── N enrollments N ──── 1 students
```

### Reference SQL Schema

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    date_of_birth DATE
);

CREATE TABLE teachers (
    teacher_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    subject VARCHAR(100)
);

CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    teacher_id INT REFERENCES teachers(teacher_id)
);

CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,
    student_id INT REFERENCES students(student_id) ON DELETE CASCADE,
    course_id INT REFERENCES courses(course_id) ON DELETE CASCADE,
    grade VARCHAR(2)
);
```

**How the schema works:**
- `SERIAL PRIMARY KEY` generates a unique integer ID for each new row.
- `email ... UNIQUE` prevents duplicate emails in students and teachers.
- `REFERENCES` creates a foreign key. In `courses`, `teacher_id` must match an existing teacher (or be `NULL`, since the column is nullable).
- In `enrollments`, `ON DELETE CASCADE` means deleting a student or course automatically removes that student's/course's enrollment rows. Think about whether you want that in a real system; sometimes `RESTRICT` is safer.
- `grade VARCHAR(2)` stores grades such as `A`, `B+` or `NC`.

**Improvement exercise:** after the basic schema works, add a `UNIQUE (student_id, course_id)` constraint to prevent duplicate enrollments and a `CHECK` constraint to restrict grades to a known list. Explain why each constraint belongs in the database as well as in application code.

---

# Level 21 — Final Advanced SQL Challenges

**Goal:** solve open-ended problems using everything from Levels 9–20. **There are no reference solutions for this level** — write your own query, test it against the sample data, and try an edge case (ties, missing managers, empty groups).

1. Find the highest-paid employee in each department.
2. Find the department with the highest average salary.
3. Find employees who earn more than the average salary of their department.
4. Find the second-highest salary in the company.
5. Find employees whose salary is higher than their manager's salary.
6. Find departments with no employees.
7. Find the top 3 employees by total experience.
8. Find employees who joined in the same year as their manager.

### Hints

1. Use `ROW_NUMBER()` or `DENSE_RANK()` partitioned by department and ordered by salary descending. Decide how ties should be handled and filter for rank 1.
2. Group by department, compute `AVG(salary)`, sort highest-first, and use `LIMIT 1` (or compare against the maximum average). If two departments tie, `LIMIT 1` picks one; use `RANK()`/`DENSE_RANK()` if you need all tied departments.
3. A correlated subquery or a join to a per-department average subquery both work. Compare the employee's salary with the average of their department.
4. Be careful with ties: `ORDER BY salary DESC LIMIT 1 OFFSET 1` returns the second row, which may equal the highest salary. For a distinct second-highest amount, use `DENSE_RANK()` and filter rank 2, or find the maximum salary below the overall maximum.
5. Self-join `employees e` to `employees m` on `e.manager_id = m.employee_id`, then add `WHERE e.salary > m.salary`. Inner join excludes employees whose manager ID has no matching employee row.
6. The `employees` table only knows departments that have employees. To find departments with no employees, you need a separate `departments` table and a `LEFT JOIN`/`NOT EXISTS` query, or a list of expected departments to compare against `SELECT DISTINCT department FROM employees`.
7. Sort by `experience_years DESC` and use `LIMIT 3`. Consider how ties affect the result; use `ROW_NUMBER()`/`DENSE_RANK()` if you want a different tie policy.
8. Self-join employee and manager, then compare the year parts of their joining dates. In PostgreSQL, `EXTRACT(YEAR FROM e.joining_date) = EXTRACT(YEAR FROM m.joining_date)` works. Again, only managers whose employee rows exist can match.

### How to check your own answers
- **Run the query** against the sample `employees` table and inspect every output column.
- **Test edge cases:** What if two employees tie for highest salary? What if a manager row is missing? What if a department has one employee?
- **Write a second version** using a different technique (for example, correlated subquery vs window function) and compare results.
- **Explain the plan:** run `EXPLAIN` on a query you found tricky and ask which operations (scan, join, sort, aggregate) are happening.

---

## Final Checkpoint

You are ready to move on to the ORM section when you can, without looking at these solutions:

- Write a scalar subquery, a correlated subquery and an `EXISTS`/`IN` subquery.
- Rewrite a subquery as a CTE and explain what a recursive CTE needs to terminate.
- Use `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()` and `SUM() OVER (...)` correctly.
- Explain the difference between `UNION` and `UNION ALL`, and when a view is better than repeating a query.
- Write a procedure, a scalar function and a `BEFORE INSERT OR UPDATE` trigger in PostgreSQL.
- Use `sqlite3` with parameterized queries, commits and proper connection cleanup; describe how to port the same script to `psycopg`.
- Design an ER schema with a junction table and explain primary keys, foreign keys and `ON DELETE` actions.
- Solve the Level 21 challenges and justify your tie-handling and missing-manager decisions.
