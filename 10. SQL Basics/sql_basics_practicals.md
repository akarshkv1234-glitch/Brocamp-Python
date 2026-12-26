# SQL Basics — Practical Practice Guide

This guide contains the practice table, sample data and **Levels 1–8** exercises with reference solutions. The same `employees` table is used again in `11. SQL Advanced/sql_advanced_practicals.md` for Levels 9–21.

## How to Use This File

1. **Create the table and load the data once** in PostgreSQL (or adapt minor syntax for SQLite/MySQL).
2. **Work level by level.** Do not start a level until you can solve the previous one with reasonable confidence.
3. **For each question:** read it, write your query on paper or in an editor, predict the rows you expect, then run it.
4. **Cover the reference solution** while solving. Only compare after you have a working query or have spent a few minutes genuinely stuck.
5. **When your query differs from the reference**, check whether it returns the same correct result. There are often several valid solutions.
6. **Re-solve wrong or slow questions from memory a few days later.** A filled page is not learning; recall is.

> **Tip:** run `SELECT * FROM employees;` first so you know the data. Then for every question ask: *which columns do I need? which table? which rows? do I need sorting or grouping?*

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

**How to read the schema:**
- `employee_id` is the primary key (each row has a unique ID).
- `employee_name` cannot be NULL; other columns are optional except where constrained.
- `salary` and `performance_score` are exact decimals.
- `manager_id` refers to another employee's `employee_id` (self-relationship) — useful for self joins later.
- `joining_date` is a `DATE`, so date functions work on it.

### Sample Data

```sql
INSERT INTO employees VALUES
(1, 'Alice',   'Engineering', 'Developer',  65000, '2022-01-15', 'Kochi',   3, 10, 9.0),
(2, 'Bob',     'Engineering', 'Senior Dev', 85000, '2020-06-10', 'Kochi',   6, 10, 8.5),
(3, 'Charlie', 'Sales',       'Sales Rep',  45000, '2023-03-20', 'Kochi',   2, 11, 7.0),
(4, 'David',   'Sales',       'Sales Lead', 60000, '2021-07-01', 'Kochi',   5, 11, 8.0),
(5, 'Eva',     'HR',          'HR Exec',    40000, '2024-02-12', 'Kochi',  1, 12, 6.5),
(6, 'Frank',   'Engineering', 'Intern',     25000, '2024-09-01', 'Kochi',   0, 10, 7.5),
(7, 'Grace',   'HR',          'HR Manager', 70000, '2019-11-05', 'Kochi',   7, 12, 9.0),
(8, 'Heidi',   'Sales',       'Sales Rep',  42000, '2023-01-10', 'Kochi',   2, 11, 6.8),
(9, 'Ivan',    'Engineering', 'DevOps',     72000, '2021-05-17', 'Kochi',   5, 10, 8.2),
(10, 'Judy',   'Marketing',   'Marketing Lead', 58000, '2022-08-08', 'Kochi', 4, 13, 8.0);
```

**What the data contains:** 10 employees across Engineering (4), Sales (3), HR (2) and Marketing (1). Managers are employees 10, 11, 12 and 13 — note that 11, 12 and 13 are **not** in the table (so a self join will show them as missing). This is useful for practising left joins and NULL handling.

---

# Level 1 — Basic SQL

**Goal:** write simple `SELECT` queries with `WHERE`, `AND`, `OR`, `IN` and `NOT IN`.

### Questions
1. Select all employees.
2. Select `employee_name` and `salary` only.
3. Find employees whose salary is greater than 60000.
4. Find employees in the Engineering department.
5. Find employees in Engineering with salary above 60000.
6. Find employees whose department is Engineering or Sales.
7. Find employees not in the HR department.

### Reference Solutions
```sql
SELECT * FROM employees;
SELECT employee_name, salary FROM employees;
SELECT * FROM employees WHERE salary > 60000;
SELECT * FROM employees WHERE department = 'Engineering';
SELECT * FROM employees WHERE department = 'Engineering' AND salary > 60000;
SELECT * FROM employees WHERE department IN ('Engineering', 'Sales');
SELECT * FROM employees WHERE department NOT IN ('HR');
```

**How to understand it:**
- Q1–Q2 select columns; `*` means all columns, while naming columns is clearer.
- Q3–Q5 filter rows with `WHERE` and combine conditions with `AND`.
- Q6–Q7 show that `IN ('A','B')` is cleaner than `department = 'A' OR department = 'B'`.
- **Check your answers:** Q1 has 10 rows; Q3 should return Alice (65000), Bob (85000), David (60000? no — strictly greater, so no), Grace (70000), Ivan (72000). Strict `>` excludes exactly 60000. Q5 returns Alice, Bob, Ivan (Engineering and > 60000).

**Common mistakes:** string literals need single quotes (`'Engineering'`), not double quotes (double quotes are for identifiers in standard SQL). Comparisons are case-sensitive in PostgreSQL.

---

# Level 2 — Filtering & Sorting

**Goal:** use `BETWEEN`, `LIKE`, date comparisons, multiple conditions, `ORDER BY` and `LIMIT`.

### Questions
1. Find employees with salary between 40000 and 70000.
2. Find employees whose names start with `A`.
3. Find employees whose city is Kochi and who have more than 3 years of experience.
4. List all employees sorted by salary descending.
5. Sort employees by department ascending, then salary descending.
6. Find the top 3 highest-paid employees.
7. Find employees with no manager (`manager_id IS NULL`).
8. Find employees whose joining date is after `2022-01-01`.

### Reference Solutions
```sql
SELECT * FROM employees WHERE salary BETWEEN 40000 AND 70000;
SELECT * FROM employees WHERE employee_name LIKE 'A%';
SELECT * FROM employees WHERE city = 'Kochi' AND experience_years > 3;
SELECT * FROM employees ORDER BY salary DESC;
SELECT * FROM employees ORDER BY department ASC, salary DESC;
SELECT * FROM employees ORDER BY salary DESC LIMIT 3;
SELECT * FROM employees WHERE manager_id IS NULL;
SELECT * FROM employees WHERE joining_date > '2022-01-01';
```

**How to understand it:**
- `BETWEEN 40000 AND 70000` includes both endpoints. Salaries exactly 40000 or 70000 would match.
- `LIKE 'A%'` matches names starting with uppercase A (`%` = anything after). In PostgreSQL use `ILIKE` for case-insensitive matching.
- Multiple conditions with `AND` narrow the result.
- `ORDER BY department ASC, salary DESC`: departments sort A→Z; within each department, salaries sort high→low.
- `LIMIT 3` after sorting by salary returns the top 3 rows.
- `IS NULL` is the only correct way to test for a missing value; `= NULL` never matches.
- Date literals use ISO format `'YYYY-MM-DD'`, and dates compare chronologically.

**Study tip:** for Q5, check Engineering: Bob (85000), Ivan (72000), Alice (65000), Frank (25000). For Q7, the sample data has no NULL manager, so the result is empty — write a test row with NULL if you want to see a row.

---

# Level 3 — Aggregate Functions

**Goal:** summarize columns with `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

### Questions
1. Count total employees.
2. Find the total salary paid.
3. Find the average salary.
4. Find the minimum and maximum salary.
5. Count employees in the Engineering department.
6. Find the average performance score.

### Reference Solutions
```sql
SELECT COUNT(*) FROM employees;
SELECT SUM(salary) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MIN(salary), MAX(salary) FROM employees;
SELECT COUNT(*) FROM employees WHERE department = 'Engineering';
SELECT AVG(performance_score) FROM employees;
```

**How to understand it:**
- Without `GROUP BY`, an aggregate query returns exactly one row: the summary of all matching rows.
- `COUNT(*)` counts rows; `COUNT(column)` would ignore NULLs in that column.
- Q5 filters rows first with `WHERE`, then counts the remaining rows.
- Aggregates return numeric values (often with many decimal places for `AVG`); use `ROUND(AVG(salary), 2)` if you want a tidy output.
- **Check:** average salary = (65000+85000+45000+60000+40000+25000+70000+42000+72000+58000) / 10 = 56200.

---

# Level 4 — GROUP BY

**Goal:** compute one summary row per group.

### Questions
1. Count employees per department.
2. Find the average salary per department.
3. Find the highest salary per department.
4. Find total salary per department, sorted by total descending.
5. Find average experience per department.

### Reference Solutions
```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;

SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department;

SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC;

SELECT department, AVG(experience_years) AS avg_experience
FROM employees
GROUP BY department;
```

**How to understand it:**
- `GROUP BY department` makes one group per distinct department (Engineering, Sales, HR, Marketing), so each query returns 4 rows.
- Every column in `SELECT` that is not inside an aggregate must be in `GROUP BY` — here that is `department`.
- `AS employee_count` gives the aggregate result a readable column name (alias).
- Q4 sorts by the aggregated total, showing Engineering first because its total is the highest.
- **Check:** Engineering count = 4; Sales = 3; HR = 2; Marketing = 1.

---

# Level 5 — HAVING

**Goal:** filter groups after aggregation with `HAVING`.

### Questions
1. Find departments with more than 2 employees.
2. Find departments where the average salary is greater than 55000.
3. Find departments whose total salary is above 150000.
4. Find the department with the highest average salary.

### Reference Solutions
```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;

SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000;

SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 150000;

SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 1;
```

**How to understand it:**
- `HAVING COUNT(*) > 2` keeps only groups with more than 2 rows (Engineering and Sales).
- `HAVING AVG(salary) > 55000` keeps groups whose average is above 55000 (Engineering, HR, Marketing — check: HR average = (40000+70000)/2 = 55000, which is **not** greater than 55000, so HR is excluded; result is Engineering and Marketing).
- Q3 filters on `SUM(salary)`.
- Q4 needs no `HAVING`; it orders the grouped result and takes the first row. Engineering average = 61750, Marketing = 58000, HR = 55000, Sales = 49000 — so Engineering is the highest.
- **Key rule:** `WHERE` cannot contain aggregate functions; `HAVING` is evaluated after `GROUP BY` and can.

**Study tip:** to verify any `HAVING` query, first run the same query without `HAVING` to see all groups and their aggregates, then apply the filter mentally.

---

# Level 6 — CASE

**Goal:** return different values based on conditions with `CASE`.

### Questions
1. Classify employees as High (>= 70000), Medium (50000–69999) or Low (< 50000) salary.
2. Show employee name and a `salary_status` column.
3. Count how many employees fall in each salary band.

### Reference Solutions
```sql
SELECT employee_name, salary,
       CASE
           WHEN salary >= 70000 THEN 'High'
           WHEN salary >= 50000 THEN 'Medium'
           ELSE 'Low'
       END AS salary_band
FROM employees;

SELECT
    CASE
        WHEN salary >= 70000 THEN 'High'
        WHEN salary >= 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_band,
    COUNT(*) AS count
FROM employees
GROUP BY salary_band;
```

**How to understand it:**
- Q1 and Q2 are the same query; Q2 simply names the computed column `salary_status` (use `AS salary_status` if you want that exact name).
- `CASE` checks `WHEN` conditions in order. Since `>= 70000` is checked first, Grace (70000) and Ivan (72000) are High; Bob (85000) is High; 50000–69999 is Medium; below 50000 is Low. An employee with exactly 70000 matches the first branch, so the Medium range is effectively 50000–69999.
- Q3 groups by the `CASE` expression (using the alias `salary_band` works in PostgreSQL and many databases) and counts rows per band.

**Check the counts for Q3:** High = Bob (85000), Grace (70000), Ivan (72000) → 3. Medium = Alice (65000), David (60000), Judy (58000) → 3. Low = Charlie (45000), Eva (40000), Frank (25000), Heidi (42000) → 4. Total 10.

---

# Level 7 — String and NULL Functions

**Goal:** transform text and handle NULL values in output.

### Questions
1. Show employee names in uppercase.
2. Show names and their length.
3. Show employee names with a `$` before salary.
4. Replace `Engineering` with `Tech` in the department output.
5. Use `COALESCE` to show `No Manager` when `manager_id` is NULL.

### Reference Solutions
```sql
SELECT UPPER(employee_name) FROM employees;
SELECT employee_name, LENGTH(employee_name) FROM employees;
SELECT employee_name, '$' || salary AS salary_text FROM employees;
SELECT REPLACE(department, 'Engineering', 'Tech') FROM employees;
SELECT employee_name, COALESCE(manager_id::TEXT, 'No Manager') AS manager FROM employees;
```

**How to understand it:**
- `UPPER` and `LENGTH` are scalar functions: they run once per row and return one value per row.
- `'$' || salary` concatenates text and a number in PostgreSQL (the number is cast to text automatically). In SQLite `||` works too; in MySQL use `CONCAT('$', salary)`.
- `REPLACE(department, 'Engineering', 'Tech')` returns a new value for display; it does not modify the table unless used in an `UPDATE`.
- `COALESCE(manager_id::TEXT, 'No Manager')` converts `manager_id` to text first so both arguments have the same type; if it is NULL, the fallback text is shown. In the sample data no manager_id is NULL, so every row shows a number; insert/update a test row to see `'No Manager'`. (In SQLite, `CAST(manager_id AS TEXT)` works instead of `::TEXT`.)

**Study tip:** remember that scalar functions do not change stored data; they only change the query output.

---

# Level 8 — Date Functions

**Goal:** extract parts of dates and do date arithmetic.

### Questions
1. Show employees who joined in 2022.
2. Show the joining year for each employee.
3. Find employees who joined in the last 2 years.
4. Find the number of years each employee has worked (as of today).
5. Show the month name of each employee's joining date.

### Reference Solutions
```sql
SELECT * FROM employees WHERE EXTRACT(YEAR FROM joining_date) = 2022;
SELECT employee_name, EXTRACT(YEAR FROM joining_date) AS joining_year FROM employees;
SELECT * FROM employees WHERE joining_date >= CURRENT_DATE - INTERVAL '2 years';
SELECT employee_name,
       DATE_PART('year', AGE(CURRENT_DATE, joining_date)) AS years_worked
FROM employees;
SELECT employee_name, TO_CHAR(joining_date, 'Month') AS joining_month FROM employees;
```

**How to understand it (PostgreSQL):**
- `EXTRACT(YEAR FROM joining_date)` returns the year number, so Q1 filters 2022 joiners (Alice, Judy) and Q2 shows each year.
- `CURRENT_DATE - INTERVAL '2 years'` computes the date two years ago; `joining_date >= ...` keeps employees who joined on or after that date.
- `AGE(CURRENT_DATE, joining_date)` returns an interval between two dates; `DATE_PART('year', ...)` extracts the whole years. `AGE` is PostgreSQL-specific.
- `TO_CHAR(joining_date, 'Month')` formats the date as the month's full name (for example `January`). `TO_CHAR` is PostgreSQL-specific.
- **Dialect notes:** SQLite has no `EXTRACT`/`TO_CHAR`/`AGE`; it uses `strftime('%Y', joining_date)`, `strftime('%m', joining_date)` and `date('now', '-2 years')`. MySQL uses `YEAR()`, `DATE_FORMAT()` and `DATE_SUB(CURDATE(), INTERVAL 2 YEAR)`.
- Depending on today's date, Q3's result changes — that is expected because it uses `CURRENT_DATE`.

---

## Quick Self-Check

After Levels 1–8, you should be able to answer these without notes:

- Which clause filters rows before grouping, and which filters groups after aggregation?
- Why does `SELECT name, COUNT(*) FROM employees` fail without `GROUP BY`?
- When do you use `LEFT JOIN` instead of `INNER JOIN`?
- What is the difference between `UNION` and `UNION ALL`?
- Which function turns NULL into a fallback value?
- How do you get the top N rows by a column?

---

## Final Checkpoint

You are ready for SQL Advanced (Levels 9–21) when you can:

- Solve Levels 1–8 without looking at the solutions.
- Explain why each query returns its result, not just that it runs.
- Predict row counts for filtering and grouping queries.
- Use `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY` and `LIMIT` together in the right order.
- Explain how `CASE`, `COALESCE`, `UPPER`/`LOWER` and date functions behave per row.
