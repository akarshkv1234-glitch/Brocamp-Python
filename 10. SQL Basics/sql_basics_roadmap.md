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

