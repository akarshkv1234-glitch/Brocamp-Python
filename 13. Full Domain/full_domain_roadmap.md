# Full Domain — Complete Study Roadmap

This roadmap brings together every numbered section of the repository into one end-to-end learning path.

```text
7. Linux → 8. Python → 9. Django → 10. SQL Basics → 11. SQL Advanced → 12. ORM → 13. Full Domain
```

---

## Phase 1 — Linux Foundations (Section 7)

**Section:** [7. Linux](../07.%20Linux/linux_theory.md)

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

**Checkpoint:** explain Unix vs Linux, kernel roles, permissions, process lifecycle, and troubleshoot a service/port/disk issue from memory.

---

## Phase 2 — Python Programming (Section 8)

**Section:** [8. Python](../08.%20Python/topics.md)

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

**Checkpoint:** solve the practical checklist in `topics.md` and explain bytecode, reference counting, GC, GIL, and concurrency choices.

---

## Phase 3 — Django & HTTP (Section 9)

**Section:** [9. Django](../09.%20Django/http_django_roadmap.md)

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
12. DRF practical — Student API with FBVs, CRUD, validation, filtering, pagination and permissions

**Checkpoint:** build a Django project with models, URLs, views, templates, forms and auth; then expose CRUD endpoints with DRF.

---

## Phase 4 — SQL Basics (Section 10)

**Section:** [10. SQL Basics](../10.%20SQL%20Basics/sql_basics_roadmap.md)

- SQL, DBMS/RDBMS, tables, schema, command categories
- Data types, keys and constraints
- `SELECT`, filtering, sorting, `LIMIT`/`OFFSET`
- Aggregate, scalar, date and conditional functions
- `GROUP BY`, `HAVING`, `WHERE` vs `HAVING`
- Joins: inner, left, right, full outer, cross, self
- `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`
- Practicals: Levels 1–8 on the `employees` table

**Checkpoint:** write queries from memory for filtering, aggregation, grouping, joins and set operations.

---

## Phase 5 — SQL Advanced (Section 11)

**Section:** [11. SQL Advanced](../11.%20SQL%20Advanced/sql_advanced_roadmap.md)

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

**Checkpoint:** solve advanced query problems and build a small Python + database CRUD application with transactions.

---

## Phase 6 — Django ORM (Section 12)

**Section:** [12. ORM](../12.%20ORM/orm_topics.md)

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

**Checkpoint:** build models with relationships, query them efficiently, fix an N+1 problem, and use transactions safely.

---

## Phase 7 — Full Domain Revision (Section 13)

Use this section as the final revision hub:

1. Revisit each section checklist and mark weak areas.
2. Build one integrated project:
   - Python backend + Django
   - Django ORM models and migrations
   - SQL schema/queries (basics + advanced)
   - Linux commands for running, debugging and deploying the app
3. Practise explaining concepts aloud in the "one-line answer" style.
4. Review must-know lists:
   - Linux: theory comparisons and practical command checklist
   - Python: collections, OOP, generators, decorators, internals, GIL
   - Django: HTTP lifecycle, ORM, auth, forms, security, DRF
   - SQL: joins, subqueries, CTEs, window functions, indexes, transactions
   - ORM: relationships, `select_related`/`prefetch_related`, aggregation, N+1

---

## Full-Domain Coverage Summary

| Area | Theory | Roadmap / Checklist | Practicals |
|---|---|---|---|
| Linux | `07. Linux/linux_theory.md` | — | `07. Linux/linux_practical.md` |
| Python | `08. Python/topics.md` | `08. Python/topics.md` | Practical section inside `08. Python/topics.md` |
| Django | `09. Django/django_http_notes.md`, `09. Django/drf_theories.md` | `09. Django/http_django_roadmap.md` | `09. Django/drf_practical.md` |
| SQL Basics | `10. SQL Basics/sql_basics_theory.md` | `10. SQL Basics/sql_basics_roadmap.md` | `10. SQL Basics/sql_basics_practicals.md` |
| SQL Advanced | `11. SQL Advanced/sql_advanced_theory.md` | `11. SQL Advanced/sql_advanced_roadmap.md` | `11. SQL Advanced/sql_advanced_practicals.md` |
| ORM | `12. ORM/orm_topics.md` | `12. ORM/orm_topics.md` | `12. ORM/practical_django_orm_checklist.md` |
| Full Domain | — | `13. Full Domain/full_domain_roadmap.md` | Integrated project + revision |
