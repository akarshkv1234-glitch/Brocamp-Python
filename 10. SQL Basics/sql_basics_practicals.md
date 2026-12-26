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

