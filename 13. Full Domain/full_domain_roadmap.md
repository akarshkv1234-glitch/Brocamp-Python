# Full Domain — Complete Study Roadmap

This roadmap brings every numbered section of the repository into one end-to-end learning path. Use it as the map for your studies and as the final revision hub before building an integrated project.

**Learning path:**

```text
07. Linux → 08. Python → 09. Django → 10. SQL Basics → 11. SQL Advanced → 12. ORM → 13. Full Domain
```

## How to Use This Roadmap

1. **Follow the phases in order when starting from scratch.** Each phase gives you a foundation the next phase assumes.
2. **If you already know a phase, test yourself with its checkpoint first.** If you can pass it from memory, mark it reviewed and move on; if not, study only the weak topics.
3. **Study each phase in its own files.** This roadmap tells you *what* to cover and *what evidence* proves you understand it; the linked theory, roadmaps and practicals contain the detailed explanations and exercises.
4. **Do not just read.** Every phase has a practical output: commands in a terminal, a script, a SQL query, a Django page, an API endpoint or a working project.
5. **Keep a progress list** of weak areas. Revisit a weak topic after a day and again after a week; explain it aloud without notes.
6. **Finish with one integrated project** that uses Linux, Python, Django, SQL and the ORM together.

> **Why this order?** Linux is the environment your programs run in. Python is the language. Django builds web applications with Python. SQL teaches the database model underneath Django's ORM. SQL Advanced goes deeper into querying, design, performance, transactions and Python + database integration. The ORM connects Python objects to SQL tables. Full Domain is where all the pieces meet.

---

## Phase 1 — Linux Foundations (Section 07)

**Section files:** [Linux theory](../07.%20Linux/linux_theory.md) · [Linux practical](../07.%20Linux/linux_practical.md)

**Goal:** understand how the operating system, shell, files, permissions, processes, memory and network work together, and be able to diagnose common problems from the command line.

**What to cover:**
- Operating system basics, Unix vs Linux, distributions and kernel types
- User space vs kernel space, shells, terminal, CLI vs GUI
- Filesystem hierarchy, paths, inodes, hard/soft links
- File permissions, `chmod`, `chown`, `umask`, `sudo`/`su`, root and least privilege
- Program vs process, PIDs, process states, foreground/background, signals, exit codes
- Process scheduling, file descriptors, standard streams, pipes and redirection
- Memory management, virtual memory, paging, swap and IPC
- Networking basics: IP, MAC, ports, TCP/UDP, DNS, ping, SSH, SCP, rsync, firewall
- systemd, services, logs, cron, package managers, boot process and security
- Practical commands, shell scripting and 10 troubleshooting scenarios

**How to study it:**
- Read `linux_theory.md` using the mental model **user → shell → system call → kernel → hardware**.
- Practise every command from `linux_practical.md` in a Linux terminal (WSL, VM or container is fine).
- After each command, inspect what changed with `ls -l`, `stat`, `ps`, `ss`, `df`, `du` or `journalctl`.
- Work through the 10 troubleshooting scenarios and practise this order: check the process → check the port → test locally → read logs → check permissions/disk/memory/CPU.
- Focus on the comparisons: Unix vs Linux, shell vs kernel, program vs process, hard vs soft link, `chmod` vs `chown`, `sudo` vs `su`, `SIGTERM` vs `SIGKILL`, zombie vs orphan.

**Checkpoint:** explain Unix vs Linux, kernel roles, permissions, process lifecycle, and troubleshoot a service/port/disk issue from memory.

**Evidence:** create and permission a file, find `.py` files with `find`/`grep`, find and stop a process gracefully, explain SSH/SCP and port 22, and diagnose a "port already in use" or "permission denied" problem.

---

## Phase 2 — Python Programming (Section 08)

**Section file:** [Python topics and practicals](../08.%20Python/topics.md)

**Goal:** learn Python from syntax and objects through OOP, iterators, decorators and advanced internals, including memory management, garbage collection, the GIL and concurrency choices.

**What to cover:**

1. Python fundamentals — syntax, variables, objects, identity, type annotations
2. Data types — numeric, sequence, set, mapping, binary, `None`; mutability and hashing
3. Operators and control flow
4. Collections — list, tuple, set, frozenset, dictionary; shallow/deep copy
5. Strings, functions, comprehensions, scope and namespace
6. OOP — classes, inheritance, polymorphism, abstraction, MRO, magic methods and operator overloading
7. Advanced OOP — metaclasses, descriptors, dataclasses; properties
8. Iteration — iterators, generators, lazy evaluation
9. Decorators, exception handling, file handling and context managers
10. OS interaction, modules/packages, pip and virtual environments
11. Serialization, Python internals, memory management, GC
12. GIL and concurrency — threading, multiprocessing, subprocess
13. Standards/tools, interning/caching, `lru_cache`, dates and time
14. Coding and problem-solving practice

**How to study it:**
- For each bullet in `topics.md`, write a tiny script that demonstrates it — even 5–10 lines.
- Practise every collection method and understand **when** to use each data type, not just its syntax.
- Build small OOP examples (for example `BankAccount` or `Library`) and deliberately try inheritance, MRO, dunder methods and properties.
- Write a generator, a decorator and a context manager, and explain why each is useful.
- For internals, draw diagrams and run short experiments: `id()`, `is`, `gc`, `time.perf_counter`, threads vs processes.
- Complete the practical checklist at the end of `topics.md` without copying solutions, then re-solve missed questions later.

**Checkpoint:** solve the practical checklist in `topics.md` and explain bytecode, reference counting, GC, GIL, and concurrency choices.

**Evidence:** explain mutable vs immutable types with examples; solve list/dictionary/string problems with comprehensions; design a small class hierarchy and explain MRO; write and explain a decorator, generator and context manager; handle file errors with `try`/`except` and `with`; explain source file → bytecode → execution.

---

## Phase 3 — Django & HTTP (Section 09)

**Section files:** [HTTP + Django notes](../09.%20Django/django_http_notes.md) · [HTTP + Django roadmap](../09.%20Django/http_django_roadmap.md) · [DRF theory](../09.%20Django/drf_theories.md) · [DRF practical](../09.%20Django/drf_practical.md)

**Goal:** understand HTTP, build a Django web application using MVT, and create JSON CRUD APIs with Django REST Framework.

**What to cover:**

1. HTTP fundamentals — methods, safe/idempotent methods, requests, responses, status codes and headers
2. Cookies, sessions, browser storage and HTTP caching
3. CSRF, CORS and web security basics
4. Django MVT architecture, project structure and settings
5. Request-response lifecycle
6. URLs and views — path converters, `reverse()`, `reverse_lazy()`
7. Templates, forms, ModelForms and CSRF token
8. Admin, authentication, middleware and signals
9. Static/media files, caching, testing and deployment
10. WSGI/ASGI and WebSockets
11. Django REST Framework theory — REST principles, JSON, serializers, views, auth, permissions, pagination and testing
12. DRF practical — Student API with function-based views, CRUD, validation, filtering, pagination and permissions

**How to study it:**
- Start with HTTP. Use browser developer tools or `curl` to inspect real requests and responses while reading about methods, headers, query/path parameters and status codes.
- Learn the Django request lifecycle until you can draw it from memory: browser → middleware → URL resolver → view → model/ORM → template → response → browser.
- Build one small Django project while learning URLs, views, templates, forms and models. Add admin and authentication when you reach them.
- Practise authentication, permissions, middleware, signals and testing on the same project instead of creating disconnected examples.
- Learn DRF theory after Django views and ORM basics. Then follow `drf_practical.md` step by step to build the Student API.
- Test every endpoint: check both the status code and response body, and send invalid input to see serializer validation errors.

**Checkpoint:** build a Django project with models, URLs, views, templates, forms and auth; then expose CRUD endpoints with DRF.

**Evidence:** explain HTTP status code groups and differences (`400` vs `401`, `401` vs `403`, `403` vs `404`, `GET` vs `POST`, `PUT` vs `PATCH`); explain MVT and project vs app; build a form-based CRUD page with CSRF; build and test GET/POST/PUT/PATCH/DELETE API endpoints with proper status codes and permissions; explain what a serializer does and why validation belongs there.

---

## Phase 4 — SQL Basics (Section 10)

**Section files:** [SQL Basics roadmap](../10.%20SQL%20Basics/sql_basics_roadmap.md) · [SQL Basics theory](../10.%20SQL%20Basics/sql_basics_theory.md) · [SQL Basics practicals](../10.%20SQL%20Basics/sql_basics_practicals.md)

**Goal:** understand relational data and write clear SQL queries for filtering, sorting, grouping, joining and combining results.

**What to cover:**
- SQL, DBMS/RDBMS, tables, schema and command categories
- Data types, keys and constraints
- `SELECT`, filtering, sorting, `LIMIT`/`OFFSET`
- Aggregate, scalar, date and conditional functions
- `GROUP BY`, `HAVING`, `WHERE` vs `HAVING`
- Joins: inner, left, right, full outer, cross, self
- `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`
- Practicals: Levels 1–8 on the `employees` table

**How to study it:**
- Read `sql_basics_theory.md` section by section and run every example in a real database (SQLite or PostgreSQL).
- Create the `employees` table and load the sample data from `sql_basics_practicals.md`.
- Before running each query, predict the columns and rows; after running, compare and explain any difference.
- For joins, draw the tables and trace which rows match. For `LEFT JOIN`, watch for unmatched rows becoming `NULL`.
- For `GROUP BY`/`HAVING`, ask: *What is one group? What calculation do I need per group? Which groups should remain?*
- Solve Levels 1–8 without looking at the reference solutions; rewrite wrong queries from memory afterwards.

**Checkpoint:** write queries from memory for filtering, aggregation, grouping, joins and set operations.

**Evidence:** explain table/row/column/primary key/foreign key; use `WHERE`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`; write `GROUP BY` + aggregates + `HAVING`; write an `INNER JOIN` and a `LEFT JOIN`; explain `UNION` vs `UNION ALL`; solve Levels 1–8 with reasonable confidence.

---

## Phase 5 — SQL Advanced (Section 11)

**Section files:** [SQL Advanced roadmap](../11.%20SQL%20Advanced/sql_advanced_roadmap.md) · [SQL Advanced theory](../11.%20SQL%20Advanced/sql_advanced_theory.md) · [SQL Advanced practicals](../11.%20SQL%20Advanced/sql_advanced_practicals.md)

**Goal:** move from simple queries to real database work: query composition, schema design, performance, transactions, security and integrating SQL with Python.

**What to cover:**
- Subqueries — scalar, correlated, non-correlated, `IN`, `EXISTS`
- CTEs — multiple and recursive
- Window functions — `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals
- Database design, ER diagrams and cardinality
- Normalization — 1NF, 2NF, 3NF, BCNF, anomalies and dependencies
- Views and materialized views
- Indexing and query optimization (`EXPLAIN`)
- Transactions, ACID, isolation levels and concurrency anomalies
- Stored procedures, functions, triggers and referential integrity
- `DELETE` vs `TRUNCATE` vs `DROP`; SQL security and SQL injection
- Python + SQL — DB-API, `sqlite3`, `psycopg`, CRUD, parameterized queries, transactions, error handling and connection management
- Practicals: Levels 9–21 including the final challenges

**How to study it:**
- Reuse the same `employees` practice table from SQL Basics for Levels 9–21. Add temporary rows when you need to test `NULL`s, missing managers, ties or unmatched rows.
- For subqueries and CTEs, run the inner/step query alone first, check its output, then wrap it in the larger query.
- Compare window functions directly with `GROUP BY`: `GROUP BY` collapses rows to one per group; a window function keeps every row and adds a calculated column.
- For normalization and ER design, draw tables and relationships on paper before writing `CREATE TABLE`.
- For indexes and optimization, run `EXPLAIN`/`EXPLAIN ANALYZE` before and after adding an index and compare the plans. Remember that small tables may legitimately use sequential scans.
- For transactions, practise a money transfer: debit, credit, and roll back if anything fails. Use two sessions to explore locks/savepoints if possible.
- For Python + SQL, type the `sqlite3` script and run it, then port CRUD to PostgreSQL with `psycopg`, parameterized queries, transactions and `with` cleanup.
- For procedures/functions/triggers, use PostgreSQL 11+ because the examples use PL/pgSQL syntax.

**Checkpoint:** solve advanced query problems and build a small Python + database CRUD application with transactions.

**Evidence:** write a subquery and rewrite it with a CTE; explain recursive CTE termination; use ranking functions and top-N-per-group; explain 1NF → 2NF → 3NF and anomalies; explain views vs materialized views; explain B-tree/composite/partial/expression indexes and write costs; read an `EXPLAIN` plan; explain ACID, isolation levels, savepoints, locks and deadlocks; write a procedure, function and trigger; write parameterized Python queries and explain SQL injection prevention; design a normalized ER schema; solve Levels 9–21.

---

## Phase 6 — Django ORM (Section 12)

**Section files:** [ORM roadmap and guide](../12.%20ORM/orm_topics.md) · [Practical Django + ORM checklist](../12.%20ORM/practical_django_orm_checklist.md)

**Goal:** use Django's ORM confidently and efficiently: models and migrations, QuerySets, relationships, aggregation, transactions and performance optimization.

**What to cover:**
- Models, field types, field options, `Meta` and constraints
- Migrations — schema and data migrations
- Managers, QuerySets, lazy evaluation and chaining
- CRUD, lookups, `Q()` and `F()`
- Relationships and `on_delete` behavior
- `select_related()` vs `prefetch_related()` and the N+1 query problem
- `values()`/`values_list()`, aggregation and annotation
- Ordering, transforms, expressions and advanced ORM
- Raw SQL, transactions, `select_for_update()` and ORM performance
- Practical Django + ORM checklist

**How to study it:**
- Read `orm_topics.md` after you understand Django models/views and SQL basics. The ORM maps classes to tables, fields to columns and QuerySets to `SELECT` queries.
- Use one small Django project with related models (for example `Author`, `Profile`, `Book`, `Tag`, or `Department` and `Employee`).
- Practise each QuerySet method in the Django shell or a script; print the SQL with `qs.query` and count queries when relationship access is involved.
- For relationships, test both directions: forward (`book.author`) and reverse (`author.books.all()` or `book_set`). Choose `on_delete` deliberately and observe cascade/protect behavior.
- Create a deliberate N+1 problem (loop over parents and access children), count the queries, then fix it with `select_related()` or `prefetch_related()`/`Prefetch()` and verify the count stays constant.
- For aggregation, start with `aggregate()` on the whole table, then use `values().annotate()` for per-group calculations and `annotate()` for per-row values.
- Practise expressions, transforms, subqueries, `Exists`, raw SQL with parameters, and `transaction.atomic()`/`select_for_update()`/`F()` updates.
- Complete `practical_django_orm_checklist.md` without looking at old code; build the mini project and tests it describes.

**Checkpoint:** build models with relationships, query them efficiently, fix an N+1 problem, and use transactions safely.

**Evidence:** create models with field types/options, `Meta` constraints/indexes and migrations; write CRUD and complex lookups with `Q()`/`F()`; explain and use `related_name`, forward/reverse relationships and `on_delete`; demonstrate `select_related`/`prefetch_related` and fix an N+1; use `values`/`values_list`, `aggregate`/`annotate`, transforms/expressions, `Subquery`/`Exists`; explain raw SQL safety; demonstrate atomic transactions and `F()`/`select_for_update()`; complete the practical checklist.

---

## Phase 7 — Full Domain Revision (Section 13)

**Goal:** connect everything and prove you can build, explain and debug a complete application end to end.

Use this section as the final revision hub:

1. **Revisit each section checklist and mark weak areas.**
   - Go through Linux, Python, Django, SQL Basics, SQL Advanced and ORM.
   - For each checkpoint item, mark: *can explain and do from memory*, *can do with notes*, or *needs review*.
   - Review weak areas using the linked theory/practicals, then re-test yourself after a day and a week.

2. **Build one integrated project:**
   - Python backend + Django
   - Django ORM models and migrations
   - SQL schema/queries (basics + advanced)
   - Linux commands for running, debugging and deploying the app

   **Suggested capstone: an Employee or Student Management System.** Include:
   - A Linux workspace where you run the project, inspect processes/ports/logs, and debug a failing request or database connection.
   - A Python/Django project with apps, settings, URLs, views, templates, forms, authentication and permissions.
   - Related ORM models (for example Department → Employee, Student ↔ Course via enrollment) with migrations, constraints and indexes.
   - SQL queries against the same database: filtering, joins, grouping, a subquery/CTE, a window-function report (for example top-N salaries per department), and at least one transaction.
   - A DRF API exposing CRUD endpoints with serializers, validation, filtering, pagination and proper status codes.
   - Forms with validation and CSRF protection, admin customization, and automated tests (`TestCase`, including a query-count/N+1 check).
   - A performance exercise: run `EXPLAIN` on a report query, add or adjust an index, and explain the difference.

3. **Practise explaining concepts aloud in the "one-line answer" style.**
   - For every topic, answer: *What is it? Why does it exist? When do I use it? What is the difference from the similar thing?*
   - Draw the request flow: browser → HTTP → URL → middleware → view → ORM → SQL database → template/JSON → response.
   - Draw the ORM mapping and explain where SQL runs, where Python runs, and why `select_related`/`prefetch_related` reduce queries.

4. **Review must-know lists:**
   - **Linux:** theory comparisons and practical command checklist
   - **Python:** collections, OOP, generators, decorators, internals, GIL
   - **Django:** HTTP lifecycle, ORM, auth, forms, security, DRF
   - **SQL:** joins, subqueries, CTEs, window functions, indexes, transactions
   - **ORM:** relationships, `select_related`/`prefetch_related`, aggregation, N+1

**Suggested project build order:**
1. Write the data model and ER diagram; create the SQL schema and load sample data.
2. Create the Django project and models; run migrations and compare the ORM tables with your SQL schema.
3. Build URLs, views and templates for list/detail/create/edit/delete; add forms and validation.
4. Add authentication, permissions, admin customization and tests.
5. Add search/filter/sort, annotations, aggregation and optimized relationship loading.
6. Build the DRF API endpoints and test them with valid/invalid requests.
7. Write one advanced SQL report (join + `GROUP BY` or CTE/window function) and inspect its plan with `EXPLAIN`.
8. Practise a Linux troubleshooting drill: start the server, find its process/port, inspect logs, kill it gracefully, and restart it.

**Checkpoint:** explain the whole application from the Linux command line, through Django URLs/views/templates/forms, to ORM models and SQL queries, and back to an HTML or JSON API response. You should be able to debug a failure at any layer using the right tool (shell/process/log commands, Django traceback, SQL client, `EXPLAIN`, query counter).

---

## Full-Domain Coverage Summary

| Area | Theory | Roadmap / Checklist | Practicals |
|---|---|---|---|
| Linux | [`07. Linux/linux_theory.md`](../07.%20Linux/linux_theory.md) | — | [`07. Linux/linux_practical.md`](../07.%20Linux/linux_practical.md) |
| Python | [`08. Python/topics.md`](../08.%20Python/topics.md) | [`08. Python/topics.md`](../08.%20Python/topics.md) | Practical section inside [`08. Python/topics.md`](../08.%20Python/topics.md) |
| Django | [`09. Django/django_http_notes.md`](../09.%20Django/django_http_notes.md), [`09. Django/drf_theories.md`](../09.%20Django/drf_theories.md) | [`09. Django/http_django_roadmap.md`](../09.%20Django/http_django_roadmap.md) | [`09. Django/drf_practical.md`](../09.%20Django/drf_practical.md) |
| SQL Basics | [`10. SQL Basics/sql_basics_theory.md`](../10.%20SQL%20Basics/sql_basics_theory.md) | [`10. SQL Basics/sql_basics_roadmap.md`](../10.%20SQL%20Basics/sql_basics_roadmap.md) | [`10. SQL Basics/sql_basics_practicals.md`](../10.%20SQL%20Basics/sql_basics_practicals.md) |
| SQL Advanced | [`11. SQL Advanced/sql_advanced_theory.md`](../11.%20SQL%20Advanced/sql_advanced_theory.md) | [`11. SQL Advanced/sql_advanced_roadmap.md`](../11.%20SQL%20Advanced/sql_advanced_roadmap.md) | [`11. SQL Advanced/sql_advanced_practicals.md`](../11.%20SQL%20Advanced/sql_advanced_practicals.md) |
| ORM | [`12. ORM/orm_topics.md`](../12.%20ORM/orm_topics.md) | [`12. ORM/orm_topics.md`](../12.%20ORM/orm_topics.md) | [`12. ORM/practical_django_orm_checklist.md`](../12.%20ORM/practical_django_orm_checklist.md) |
| Full Domain | — | [`13. Full Domain/full_domain_roadmap.md`](./full_domain_roadmap.md) | Integrated project + revision |

---

## Completion Rule

You have finished the full domain when you can build, test and explain a complete application without following a tutorial step by step:

- You can work comfortably in a Linux terminal to inspect files, processes, ports and logs.
- You can write clean Python and explain objects, collections, OOP, generators, decorators, memory/GC and the GIL.
- You can build a Django app with URLs, views, templates, forms, auth, permissions, middleware, signals and tests.
- You can write SQL queries including joins, grouping, subqueries, CTEs, window functions and transactions.
- You can design a normalized schema with keys, constraints and indexes, and read an `EXPLAIN` plan.
- You can model relationships in Django ORM, run migrations, query efficiently, fix N+1 problems, use expressions/annotations, and protect concurrent updates.
- You can build and test a DRF API with proper validation, permissions and status codes.
- You can connect everything in one project and explain each layer from the Linux shell to the HTTP response.
