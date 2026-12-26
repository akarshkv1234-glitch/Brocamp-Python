# SQL Practical Practice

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

---

# Level 1 — Basic SQL

1. Select all employees.
2. Select `employee_name` and `salary` only.
3. Find employees whose salary is greater than 60000.
4. Find employees in the Engineering department.
5. Find employees in Engineering with salary above 60000.
6. Find employees whose department is Engineering or Sales.
7. Find employees not in the HR department.

```sql
SELECT * FROM employees;
SELECT employee_name, salary FROM employees;
SELECT * FROM employees WHERE salary > 60000;
SELECT * FROM employees WHERE department = 'Engineering';
SELECT * FROM employees WHERE department = 'Engineering' AND salary > 60000;
SELECT * FROM employees WHERE department IN ('Engineering', 'Sales');
SELECT * FROM employees WHERE department NOT IN ('HR');
```

---

# Level 2 — Filtering & Sorting

1. Find employees with salary between 40000 and 70000.
2. Find employees whose names start with `A`.
3. Find employees whose city is Kochi and who have more than 3 years of experience.
4. List all employees sorted by salary descending.
5. Sort employees by department ascending, then salary descending.
6. Find the top 3 highest-paid employees.
7. Find employees with no manager (`manager_id IS NULL`).
8. Find employees whose joining date is after `2022-01-01`.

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

---

# Level 3 — Aggregate Functions

1. Count total employees.
2. Find the total salary paid.
3. Find the average salary.
4. Find the minimum and maximum salary.
5. Count employees in the Engineering department.
6. Find the average performance score.

```sql
SELECT COUNT(*) FROM employees;
SELECT SUM(salary) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MIN(salary), MAX(salary) FROM employees;
SELECT COUNT(*) FROM employees WHERE department = 'Engineering';
SELECT AVG(performance_score) FROM employees;
```

---

# Level 4 — GROUP BY

1. Count employees per department.
2. Find the average salary per department.
3. Find the highest salary per department.
4. Find total salary per department, sorted by total descending.
5. Find average experience per department.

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

---

# Level 5 — HAVING

1. Find departments with more than 2 employees.
2. Find departments where the average salary is greater than 55000.
3. Find departments whose total salary is above 150000.
4. Find the department with the highest average salary.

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

---

# Level 6 — CASE

1. Classify employees as High (>= 70000), Medium (50000–69999) or Low (< 50000) salary.
2. Show employee name and a `salary_status` column.
3. Count how many employees fall in each salary band.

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

---

# Level 7 — String and NULL Functions

1. Show employee names in uppercase.
2. Show names and their length.
3. Show employee names with a `$` before salary.
4. Replace `Engineering` with `Tech` in the department output.
5. Use `COALESCE` to show `No Manager` when `manager_id` is NULL.

```sql
SELECT UPPER(employee_name) FROM employees;
SELECT employee_name, LENGTH(employee_name) FROM employees;
SELECT employee_name, '$' || salary AS salary_text FROM employees;
SELECT REPLACE(department, 'Engineering', 'Tech') FROM employees;
SELECT employee_name, COALESCE(manager_id::TEXT, 'No Manager') AS manager FROM employees;
```

---

# Level 8 — Date Functions

1. Show employees who joined in 2022.
2. Show the joining year for each employee.
3. Find employees who joined in the last 2 years.
4. Find the number of years each employee has worked (as of today).
5. Show the month name of each employee's joining date.

```sql
SELECT * FROM employees WHERE EXTRACT(YEAR FROM joining_date) = 2022;
SELECT employee_name, EXTRACT(YEAR FROM joining_date) AS joining_year FROM employees;
SELECT * FROM employees WHERE joining_date >= CURRENT_DATE - INTERVAL '2 years';
SELECT employee_name,
       DATE_PART('year', AGE(CURRENT_DATE, joining_date)) AS years_worked
FROM employees;
SELECT employee_name, TO_CHAR(joining_date, 'Month') AS joining_month FROM employees;
```

---

# Level 9 — Subqueries

1. Find employees earning above the average salary.
2. Find the employee with the second-highest salary.
3. Find employees whose salary is above the average salary of their department.
4. Find the department of the lowest-paid employee.
5. Find departments with more than 2 employees using a subquery.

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

---

# Level 10 — Self JOIN

1. Show each employee and their manager's name.
2. Show employees who have no manager.
3. Show employees and manager names, ordered by department.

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

---

# Level 11 — CTE

1. Find employees earning more than the average salary using a CTE.
2. Show department averages using a CTE and join it with employees.
3. Find departments with an average salary above 60000 using a CTE.
4. Generate numbers 1–10 with a recursive CTE.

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

---

# Level 12 — Window Functions

1. Rank employees by salary descending.
2. Rank employees within each department by salary descending.
3. Find the second-highest salary in each department using `ROW_NUMBER()`.
4. Show each employee's salary and the previous employee's salary (ordered by salary).
5. Show a running total of salaries by department.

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

---

# Level 13 — Set Operations

Use two queries with compatible columns to practise `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT`:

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

---

# Level 14 — Views

1. Create a view `high_earners` for employees with salary > 60000.
2. Query the view.
3. Create a view showing department and average salary.
4. Drop the views.

```sql
CREATE VIEW high_earners AS
SELECT employee_name, department, salary FROM employees WHERE salary > 60000;

SELECT * FROM high_earners;

CREATE VIEW dept_summary AS
SELECT department, AVG(salary) AS avg_salary FROM employees GROUP BY department;

DROP VIEW high_earners;
DROP VIEW dept_summary;
```

---

# Level 15 — Advanced Mixed Questions

1. Find the third-highest salary.
2. Find employees who earn more than their department average.
3. Find employees who have the same manager as Alice.
4. For each department, show the highest-paid employee.
5. Find departments where the highest salary is more than double the lowest salary.
6. Find employees who joined before their manager (use manager's joining date).
7. Find the top 2 highest-paid employees per department using a CTE.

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

---

# Level 16 — Stored Procedures

1. Create a procedure to increase salary by a percentage for a given department.
2. Call it for Engineering with 10%.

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

---

# Level 17 — User-Defined Functions

1. Create a function that returns the annual salary of an employee.
2. Use it in a query.

```sql
CREATE OR REPLACE FUNCTION annual_salary(monthly NUMERIC)
RETURNS NUMERIC LANGUAGE sql AS $$
    SELECT monthly * 12;
$$;

SELECT employee_name, annual_salary(salary) AS annual FROM employees;
```

---

# Level 18 — Triggers

1. Create a trigger that prevents inserting or updating a salary below 1000.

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

---

# Level 19 — Python + SQL Integration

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

---

# Level 20 — Database Design & ER Diagram

Design a **School Management System**:

- Students (`student_id`, name, email, date_of_birth)
- Teachers (`teacher_id`, name, email, subject)
- Courses (`course_id`, course_name, teacher_id)
- Enrollments (`enrollment_id`, student_id, course_id, grade)

Draw the ER diagram and identify:
- Primary and foreign keys
- One-to-many and many-to-many relationships
- Junction table (`enrollments`)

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

---

# Level 21 — Final Advanced SQL Challenges

1. Find the highest-paid employee in each department.
2. Find the department with the highest average salary.
3. Find employees who earn more than the average salary of their department.
4. Find the second-highest salary in the company.
5. Find employees whose salary is higher than their manager's salary.
6. Find departments with no employees.
7. Find the top 3 employees by total experience.
8. Find employees who joined in the same year as their manager.
