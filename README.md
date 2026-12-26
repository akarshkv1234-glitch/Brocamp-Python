# Brocamp-Python — Study Guide

This repository is a personal learning workspace for **Linux, Python, Django, SQL, and the Django ORM**. It contains topic roadmaps, theory notes, and practical exercises. Everything is arranged in numbered sections so you can move from one topic to the next in a clear order.

The goal is not just to read the notes. The goal is to **understand each idea, practise it, and be able to explain and use it without help**.

> **How to read this guide:** Start with [The Big Picture](#the-big-picture) and [How to Study](#how-to-study). Then go through sections 07 → 13 in order. When you reach a section that matches what you need, use its "How to study it" steps and "Checkpoint" tasks.

---

## The Big Picture

The repository follows this learning path:

```text
07. Linux → 08. Python → 09. Django → 10. SQL Basics → 11. SQL Advanced → 12. ORM → 13. Full Domain
```

| # | Section | Main idea | Start here |
|---|---|---|---|
| 07 | **Linux** | Understand the operating system and command line that run your programs | [`linux_theory.md`](./07.%20Linux/linux_theory.md) |
| 08 | **Python** | Learn the language from basics to advanced internals and concurrency | [`topics.md`](./08.%20Python/topics.md) |
| 09 | **Django** | Learn HTTP, Django web development, and Django REST Framework (DRF) | [`http_django_roadmap.md`](./09.%20Django/http_django_roadmap.md) |
| 10 | **SQL Basics** | Store data in tables and query it with SQL | [`sql_basics_roadmap.md`](./10.%20SQL%20Basics/sql_basics_roadmap.md) |
| 11 | **SQL Advanced** | Complex queries, database design, performance, transactions, and Python + SQL | [`sql_advanced_roadmap.md`](./11.%20SQL%20Advanced/sql_advanced_roadmap.md) |
| 12 | **ORM** | Use Django's Object-Relational Mapper to work with database data as Python objects | [`orm_topics.md`](./12.%20ORM/orm_topics.md) |
| 13 | **Full Domain** | Connect everything together and build an integrated project | [`full_domain_roadmap.md`](./13.%20Full%20Domain/full_domain_roadmap.md) |

### Why this order?

- **Linux** explains the system underneath your code: files, permissions, processes, memory, networking, and commands.
- **Python** gives you the programming language used by the rest of the stack.
- **Django** builds on Python to create web applications. You need basic Python before Django makes sense.
- **SQL Basics** explains how relational databases work. Django's ORM sits on top of these ideas.
- **SQL Advanced** goes deeper into complex queries, design, transactions, and connecting Python to databases.
- **ORM** connects Python objects to database tables. It is easier to understand if you already know both Python objects and SQL tables.
- **Full Domain** is the integration and revision stage: use Python, Django, ORM, SQL, and Linux together in one project.

**Helpful tip:** If Django models or the ORM feel confusing early on, study Django's HTTP, views, templates, and forms first. Then complete SQL Basics and SQL Advanced, and return to the ORM section. The ORM becomes much clearer once you understand tables, relationships, and JOINs.

---

## How to Study

Reading is not enough. Use this loop for every topic:

1. **Read a small chunk.** One topic or one section at a time. Do not try to finish a whole domain in one sitting.
2. **Explain it in your own words.** Close the notes and write 2–3 sentences: *What is it? Why does it exist? When do I use it?*
3. **Predict, then run.** Before running code or a command, predict what will happen. Then run it and compare. The difference tells you what to review.
4. **Do the practical.** Turn the idea into code, a query, or a command. If the practical file has questions, try them without looking at the answer first.
5. **Break it on purpose.** Change one thing and observe what happens: remove a constraint, pass wrong input, make a bad query, kill a process, inspect an error.
6. **Recall later.** Revisit the topic after a day, a few days, and a week. Try to explain it from memory or solve one fresh problem.
7. **Connect it to a project.** Ask: *Where would I use this in a real application?* If you cannot answer, that topic needs more practice.

### Practical study rules

- **Type every example yourself.** Do not copy-paste code or commands.
- **Write down errors and what fixed them.** Debugging notes are often the most valuable notes.
- **Use small examples first.** One concept per script or query.
- **Learn the "why", not only the syntax.** Syntax is easy to look up; understanding is what lasts.
- **Be honest at checkpoints.** If you cannot explain or solve something without notes, review it instead of moving on.
- **Build things regularly.** A small working project teaches more than ten unfinished tutorials.

A simple study session can look like this:

```text
10 min  Review previous topic from memory
20 min  Read and take short notes on one new topic
25 min  Code / run commands / write SQL for that topic
10 min  Solve one practice question without notes
5 min   Write down what was confusing for the next session
```

---

## How to Understand the Core Ideas

Here are plain-language explanations of the ideas that connect the sections. Each one is explained more deeply in its section files.

| Idea | Plain-language meaning | Learn it in |
|---|---|---|
| **Operating system** | The layer between your programs and the computer's hardware. It manages processes, memory, files, devices, and security. | 07. Linux |
| **Linux kernel vs Linux distribution** | The kernel is the core that manages hardware. A distribution is a complete OS built around that kernel (kernel + tools + package manager + apps). | 07. Linux |
| **Shell** | A program that reads your commands, interprets them, and asks the OS to run them. The terminal is the window/interface; the shell is the command interpreter. | 07. Linux |
| **File permission** | A rule saying who can read, write, or execute a file. `chmod` changes the permission; `chown` changes the owner. | 07. Linux |
| **Process** | A program that is currently running. A program is passive instructions; a process is an active instance with memory, a PID, and resources. | 07. Linux |
| **Mutable vs immutable** | A mutable object can be changed after creation (like a list). An immutable object cannot (like a string or tuple). | 08. Python |
| **`==` vs `is`** | `==` compares values. `is` checks whether two names refer to the exact same object in memory. | 08. Python |
| **Class vs object** | A class is a blueprint. An object is a real instance built from that blueprint, with its own data. | 08. Python |
| **Decorator** | A function that wraps another function to add behaviour before or after it runs. | 08. Python |
| **Generator** | A function that produces values one at a time using `yield`, instead of building the whole result in memory. | 08. Python |
| **GIL** | In CPython, the Global Interpreter Lock allows only one thread to execute Python bytecode at a time. This matters for CPU-heavy work; I/O-bound work can still benefit from threads. | 08. Python |
| **HTTP request and response** | The browser asks the server for something (request); the server sends back data and a status code (response). HTTP is stateless: each request is independent unless cookies or sessions add memory. | 09. Django |
| **Django MVT** | Model = data, View = logic that handles a request, Template = HTML presentation. | 09. Django |
| **DRF serializer** | A translator between Django objects and formats like JSON. It also validates incoming data. | 09. Django |
| **SQL JOIN** | Combines matching rows from two tables. `INNER JOIN` keeps matches; `LEFT JOIN` keeps all rows from the left table and fills missing right-side values with `NULL`. | 10. SQL Basics |
| **GROUP BY and HAVING** | `GROUP BY` collects rows into groups so you can calculate totals/averages per group. `HAVING` filters those groups after aggregation. | 10. SQL Basics |
| **Subquery / CTE** | A query inside another query. A CTE (`WITH ... AS`) gives a query a name so complex logic can be written in readable steps. | 11. SQL Advanced |
| **Window function** | Calculates values across related rows (for example a running total or rank) without collapsing those rows into one group. | 11. SQL Advanced |
| **Normalization** | Organizing tables to reduce duplicate data and avoid insert, update, and delete anomalies. | 11. SQL Advanced |
| **Index** | A data structure that makes lookups faster, like a book index. Indexes speed up reads but add cost to writes and take extra space. | 11. SQL Advanced |
| **Transaction** | A group of database operations that should succeed together or fail together. `COMMIT` saves; `ROLLBACK` undoes. ACID describes the guarantees. | 11. SQL Advanced |
| **ORM** | A translator between Python objects and database tables. A model class maps to a table; an instance maps to a row. | 12. ORM |
| **QuerySet** | Django's representation of a database query. It is lazy: the query runs only when the result is actually needed. | 12. ORM |
| **`select_related` vs `prefetch_related`** | `select_related` uses a SQL JOIN for foreign-key/one-to-one data. `prefetch_related` runs separate queries and joins results in Python for many-to-many/reverse relations. Both help fix the N+1 query problem. | 12. ORM |

---

## Section 07 — Linux

**File links:** [Linux theory](./07.%20Linux/linux_theory.md) · [Linux practical](./07.%20Linux/linux_practical.md)

### What this section is about

Linux is the operating system family your code usually runs on in servers and production. This section explains how the OS is organized, how to move around the filesystem, how permissions and processes work, how programs communicate over a network, and how to diagnose common problems from the command line.

### What you will learn

- **OS and Unix/Linux basics:** what an operating system does, Unix vs Linux, Linux distributions, kernel types (monolithic, microkernel, hybrid), user space vs kernel space, shells, terminal, CLI vs GUI, and POSIX.
- **Filesystem:** the directory hierarchy (`/`, `/home`, `/root`, `/etc`, `/var`, `/tmp`, `/proc`, `/sys`, `/dev`, `/usr`, `/bin`, `/sbin`), absolute vs relative paths, file types, inodes, hard links vs symbolic links, and important system files.
- **Permissions and users:** owner/group/others, read/write/execute, numeric permissions (`755`, `644`, etc.), `chmod`, `chown`, `chgrp`, `umask`, users, groups, `sudo`, `su`, root, and the principle of least privilege.
- **Processes:** program vs process, PID/PPID, process states, foreground vs background, signals (`SIGINT`, `SIGTERM`, `SIGKILL`, etc.), exit codes, scheduling, kernel-space vs user-space scheduling, file descriptors, stdin/stdout/stderr, pipes, and redirection.
- **Shell use:** shell variables, environment variables, `PATH`, shell scripts, and command-line arguments.
- **Memory and IPC:** memory management, virtual memory, paging, swap, and inter-process communication (pipes, shared memory, message queues, semaphores, sockets).
- **Networking:** IP and MAC addresses, ports, TCP vs UDP, DNS, ping, firewall basics, SSH authentication, SCP, and rsync.
- **System administration:** daemons, systemd, `systemctl`, logs/journal, cron jobs, package managers, boot process (BIOS/UEFI, GRUB), and Linux security.
- **Practical skills:** navigation and file commands, text search (`grep`, `find`), text processing (`sort`, `uniq`, `cut`, `tr`, `awk`, `sed`), process and service troubleshooting, archive/compression, disks, permissions, environment, and full troubleshooting scenarios.

### How to study it

1. Read `linux_theory.md` in order and build a mental model: **user → shell → system call → kernel → hardware**.
2. Open a real Linux terminal (use a VM, WSL on Windows, or a container) and run every command in `linux_practical.md` in a safe practice folder.
3. After each command, check what changed: use `ls -l`, `stat`, `ps`, `ss`, `df`, `du`, or `journalctl` as appropriate.
4. Focus on differences the notes highlight: Unix vs Linux, shell vs kernel, program vs process, hard vs soft link, `chmod` vs `chown`, `sudo` vs `su`, `SIGTERM` vs `SIGKILL`, zombie vs orphan.
5. Finish with the troubleshooting scenarios in `linux_practical.md`. Practice the workflow: check process → check port → test locally → read logs → check permissions/disk/memory/CPU.

### Checkpoint

You are ready to move on when you can:

- Explain Linux, kernel, shell, and distribution in simple words.
- Create a file, change its permissions, and explain what `755` and `644` mean.
- Find all `.py` files under a directory and search inside them for text.
- Explain what a process is, find a running process, and stop it gracefully.
- Explain what SSH and SCP are used for and why port 22 matters.
- Diagnose a "port already in use" or "permission denied" problem using commands.

---

## Section 08 — Python

**File:** [Python roadmap and practicals](./08.%20Python/topics.md)

### What this section is about

Python is a readable, general-purpose programming language. This section starts with syntax and objects, builds up through collections, functions, OOP, and modern Python features, and ends with advanced topics like memory management, garbage collection, the GIL, and concurrency.

### What you will learn

- **Fundamentals:** syntax, indentation, comments, statements, expressions, keywords, identifiers, variables, constants, literals, dynamic and strong typing, type annotations, type casting, `type()`, `isinstance()`, and Python's object model (identity, type, value, references, `None`).
- **Data types:** numeric (`int`, `float`, `complex`, `bool`), sequence (`str`, `list`, `tuple`, `range`), set (`set`, `frozenset`), mapping (`dict`), binary (`bytes`, `bytearray`, `memoryview`), and `NoneType`; mutability, hashability, truthiness, `==` vs `is`.
- **Operators and control flow:** arithmetic, comparison, assignment, logical, bitwise, membership, identity, unary, ternary, precedence, associativity, short-circuiting; `if`/`elif`/`else`, `for`, `while`, `break`, `continue`, `pass`, and loop `else`.
- **Collections:** list, tuple, set, frozenset, and dictionary — creating, indexing, slicing, adding/removing, methods, nesting, unpacking, comprehensions, shallow vs deep copy, and performance characteristics.
- **Strings:** indexing, slicing, immutability, formatting (f-strings, `.format()`, `%`), escaping, raw strings, encoding/decoding, and common string methods.
- **Functions:** positional/keyword/default arguments, `*args`, `**kwargs`, unpacking, return values, lambdas, pure functions, higher-order functions, callbacks, closures, currying, recursion, `global`/`nonlocal`, annotations, and `map`/`filter`/`reduce`/`any`/`all`.
- **Comprehensions, scope, and namespaces:** list/set/dictionary comprehensions, nested comprehensions, LEGB rule, local/global/enclosing/built-in scopes.
- **OOP:** classes, objects, instances, attributes, methods, `self`, `__new__` vs `__init__`, instance/class/static methods, encapsulation and name mangling, inheritance types, polymorphism and duck typing, overriding/overloading, abstraction with `ABC`, MRO and C3 linearization, magic/dunder methods, destructors, and operator overloading.
- **Advanced OOP and properties:** metaclasses, descriptors, dataclasses, `@property`, getters, setters, deleters, read-only properties, and validation.
- **Iteration:** iterables vs iterators, `iter()`/`next()`, custom iterators (`__iter__`/`__next__`), generators, `yield`, generator expressions, lazy evaluation, `enumerate()`, and `for-else`.
- **Decorators:** how wrappers work, decorators with arguments, multiple decorators, `functools.wraps`, and practical timing/return-value decorators.
- **Exceptions, files, and context managers:** exception hierarchy, `try`/`except`/`else`/`finally`, `raise`, `assert`, custom exceptions, tracebacks; file modes, reading/writing, `seek()`/`tell()`, `with open()`; `__enter__`/`__exit__` and custom context managers.
- **Modules, packages, and tooling:** imports, `__init__.py`, `__name__`/`__main__`, `sys.path`, circular imports, `pip`, `requirements.txt`, `venv`, PEPs/PEP 8, linters, debuggers, and `pdb`.
- **Serialization and OS interaction:** `pickle` and JSON, when serialization is useful, security risks; `os`, `pathlib`, environment variables, `.env`, and `subprocess`.
- **Internals and performance:** CPython, bytecode, `.pyc`/`__pycache__`, PVM, `dis`, memory management, reference counting, cyclic references, garbage collection, `del`; string interning, integer caching, `functools.lru_cache`, and memoization.
- **Concurrency and dates:** GIL, threads, race conditions, locks, multiprocessing, concurrency vs parallelism; `datetime`, `date`, `time`, `timedelta`, formatting/parsing, date arithmetic, and time zones.
- **Problem solving:** pseudocode, breaking problems into steps, edge cases, dry runs, complexity basics, and clean solutions.

### How to study it

1. Work through `topics.md` in order. For each bullet, write a tiny script that demonstrates it — even 5–10 lines.
2. For collections, practise every method and understand **when** to use each collection, not just its syntax.
3. For OOP, create your own examples (for example a `BankAccount` or `Library`) and deliberately try inheritance, MRO, dunder methods, and properties.
4. For advanced topics, make small experiments: write a generator, a decorator, a context manager, and a custom exception. Explain why each one is useful.
5. Do the practical checklist at the end of `topics.md` without copying solutions. Re-solve missed questions after a few days.
6. For internals (bytecode, GC, GIL, caching), draw simple diagrams and use short experiments (`id()`, `is`, `gc`, `time.perf_counter`, threads vs processes).

### Checkpoint

You are ready when you can:

- Explain mutable vs immutable types and give examples.
- Solve list/dictionary/string problems with comprehensions and functions.
- Design a small class hierarchy and explain MRO.
- Write and explain a decorator, a generator, and a context manager.
- Handle file errors safely with `try`/`except` and `with`.
- Explain what happens to Python code from source file to execution, what the GIL limits, and when to use threads vs multiprocessing.

---

## Section 09 — Django (HTTP, Django, DRF)

**Files:** [Django + HTTP notes](./09.%20Django/django_http_notes.md) · [HTTP + Django roadmap](./09.%20Django/http_django_roadmap.md) · [DRF theory](./09.%20Django/drf_theories.md) · [DRF practical](./09.%20Django/drf_practical.md)

### What this section is about

Django is a Python web framework. Before learning Django, you need to understand **HTTP**, the request-response protocol of the web. Then you learn how Django receives a request, resolves a URL, runs a view, talks to models, renders a template, and returns a response. The final part introduces **Django REST Framework (DRF)** for building JSON APIs.

### What you will learn

- **HTTP fundamentals:** client-server architecture, request-response cycle, statelessness, HTTP vs HTTPS, HTTP versions, methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`), safe and idempotent methods, and method comparisons (`GET` vs `POST`, `PUT` vs `PATCH`).
- **Requests and responses:** URL structure, query parameters vs path parameters, headers, request bodies, response bodies, headers, content types, redirects, JSON/HTML responses, and HTTP status codes (2xx, 3xx, 4xx, 5xx) plus key differences (`400` vs `401`, `401` vs `403`, `403` vs `404`, `301` vs `302`).
- **State and security basics:** cookies (`HttpOnly`, `Secure`, `SameSite`), sessions, browser storage, HTTP caching (`Cache-Control`, `ETag`, `304`), CSRF, CORS, XSS, and clickjacking basics.
- **Django fundamentals:** MVT architecture, project vs app, project files (`manage.py`, `settings.py`, `urls.py`, `views.py`, `models.py`, `admin.py`), important settings, and the full Django request-response lifecycle.
- **URLs and views:** URLconf, `path()`, `re_path()`, `include()`, named URLs, namespaces, path converters, `reverse()` vs `reverse_lazy()`, `redirect()`, function-based views, `request`, `HttpResponse`, `render()`, JSON responses, query/path parameters, and status codes.
- **Templates and forms:** Django Template Language, variables/context, tags/filters, template inheritance, `{% url %}`, `{% csrf_token %}`, static files; `Form` vs `ModelForm`, validation (`is_valid()`, `cleaned_data`, `clean()`, `clean_<field>()`), displaying errors, and form-based CRUD.
- **Models, admin, and migrations overview:** model basics, admin registration and `ModelAdmin` options, migrations (`makemigrations`, `migrate`, `showmigrations`, `sqlmigrate`). The full ORM detail is in section 12.
- **Django backend features:** authentication and authorization, login/logout/signup, permissions/groups, sessions, middleware, signals (sender/receiver, `pre_save`, `post_save`, etc.), static and media files, Django caching, testing with `TestCase`, and deployment basics.
- **Runtime and real-time:** WSGI vs ASGI, synchronous vs asynchronous handling, WebSockets vs HTTP, real-time communication, and Django Channels basics.
- **Django REST Framework:** API basics, REST principles, JSON and serialization, Django vs DRF, serializers (`Serializer` vs `ModelSerializer`), serializer fields and validation, DRF views (FBV, `APIView`, generics, viewsets), authentication, permissions, pagination, filtering/search/ordering, throttling, versioning, caching, and API testing.
- **DRF practical:** build a Student API using function-based views — project setup, model, serializer, GET/POST/PUT/PATCH/DELETE, validation, filtering, search, ordering, pagination, authentication, permissions, status codes, and practice tasks.

### How to study it

1. Start with the HTTP material. Use browser developer tools or `curl` to inspect real requests and responses while reading about methods, headers, parameters, and status codes.
2. Study the Django request lifecycle until you can draw it from memory: browser → middleware → URL resolver → view → model/ORM → template → response → browser.
3. Build one small Django project while learning views, URLs, templates, and forms. Add a model and admin page when you reach those topics.
4. Practise authentication, permissions, middleware, signals, and testing on the same project instead of creating disconnected examples.
5. Learn DRF theory after you understand Django views and ORM basics. Then follow `drf_practical.md` step by step to build the Student API.
6. Test every endpoint. Check both the status code and the response body. Try invalid input to see serializer validation errors.

### Checkpoint

You are ready when you can:

- Explain what happens from entering a URL to seeing a page in the browser, including status codes and headers.
- Explain MVT and the difference between a Django project and an app.
- Create a Django project with a model, URL, view, template, and form, including CSRF protection.
- Explain what a serializer does and why validation belongs in a serializer.
- Build CRUD API endpoints with DRF function-based views, including proper status codes and permissions.
- Explain CSRF vs CORS, authentication vs authorization, and `401` vs `403`.

---

## Section 10 — SQL Basics

**Files:** [SQL Basics roadmap](./10.%20SQL%20Basics/sql_basics_roadmap.md) · [SQL Basics theory](./10.%20SQL%20Basics/sql_basics_theory.md) · [SQL Basics practicals](./10.%20SQL%20Basics/sql_basics_practicals.md)

### What this section is about

A relational database stores data in tables made of rows and columns. SQL is the language used to create those tables, add and change data, and ask questions of the data. This section covers the foundations: tables, data types, constraints, basic queries, functions, grouping, joins, and set operations.

### What you will learn

- **SQL and database basics:** what SQL, a database, DBMS, and RDBMS are; tables, rows, columns, schema, entities, attributes, relationships; SQL command categories (DDL, DML, DQL, DCL, TCL) and basic commands (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`).
- **Data types:** numeric (`INT`, `BIGINT`, `DECIMAL`, `FLOAT`), character (`CHAR`, `VARCHAR`, `TEXT`), `BOOLEAN`, date/time (`DATE`, `TIME`, `TIMESTAMP`), `UUID`, `JSON`/`JSONB`, `ARRAY`, and binary data, including key comparisons (`CHAR` vs `VARCHAR`, `JSON` vs `JSONB`, etc.).
- **Keys and constraints:** primary, foreign, candidate, alternate, super, composite, natural, surrogate, and unique keys; `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, and `DEFAULT`.
- **Basic querying:** `SELECT`, `DISTINCT`, `WHERE`, `AND`/`OR`/`NOT`, `IN`, `BETWEEN`, `LIKE`/`ILIKE`, `IS NULL`/`IS NOT NULL`, `ORDER BY`, `LIMIT`, and `OFFSET`.
- **SQL functions:** aggregate (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), scalar/string/numeric functions, date functions, and conditional functions (`CASE`, `COALESCE`, `NULLIF`).
- **Grouping:** `GROUP BY`, `HAVING`, grouping by multiple columns, and the difference between `WHERE` (filters rows) and `HAVING` (filters groups).
- **Joins:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `CROSS JOIN`, `SELF JOIN`, joining multiple tables, and `JOIN` vs `UNION`.
- **Set operations:** `UNION`, `UNION ALL`, `INTERSECT`, and `EXCEPT`.
- **Practice:** the `employees` practice table, sample data, and Levels 1–8 covering basic SQL, filtering/sorting, aggregate functions, `GROUP BY`, `HAVING`, `CASE`, string/NULL functions, and date functions.

### How to study it

1. Read `sql_basics_theory.md` one section at a time and run every example against a real database (SQLite or PostgreSQL are both fine).
2. Create the `employees` table and sample data from `sql_basics_practicals.md`.
3. Before running each practice query, predict the columns and rows you expect. Then run it and compare.
4. For joins, draw the two tables and trace which rows match. For `LEFT JOIN`, pay attention to rows that have no match and become `NULL`.
5. For `GROUP BY` and `HAVING`, first think "what is one group?" then "what calculation do I need per group?" and finally "which groups should be kept?"
6. Solve Levels 1–8 without looking at the solutions. Re-write any query you got wrong from memory.

### Checkpoint

You are ready when you can:

- Explain what a table, row, column, primary key, and foreign key are.
- Write queries using `WHERE`, `IN`, `BETWEEN`, `LIKE`, and `IS NULL`.
- Use `GROUP BY` with aggregate functions and filter groups with `HAVING`.
- Explain and write an `INNER JOIN` and a `LEFT JOIN`.
- Explain the difference between `UNION` and `UNION ALL`.
- Solve Levels 1–8 with reasonable confidence.

---

## Section 11 — SQL Advanced

**Files:** [SQL Advanced roadmap](./11.%20SQL%20Advanced/sql_advanced_roadmap.md) · [SQL Advanced theory](./11.%20SQL%20Advanced/sql_advanced_theory.md) · [SQL Advanced practicals](./11.%20SQL%20Advanced/sql_advanced_practicals.md)

### What this section is about

This section moves from writing simple queries to solving real database problems: combining queries, analysing data with window functions, designing clean schemas, speeding up queries with indexes, protecting data with transactions, and connecting Python applications to a database safely.

### What you will learn

- **Subqueries:** scalar, single-row, multi-row, subqueries in `WHERE`/`FROM`/`SELECT`, and correlated vs non-correlated subqueries.
- **CTEs:** `WITH ... AS`, multiple CTEs, recursive CTEs, and using CTEs with `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.
- **Window functions:** `OVER()`, `PARTITION BY`, `ORDER BY`, `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`, `FIRST_VALUE()`, `LAST_VALUE()`, running totals, and top-N-per-group queries.
- **Database design:** entity-relationship modeling, cardinality (one-to-one, one-to-many, many-to-many), ER diagrams, and junction tables.
- **Normalization:** data redundancy, insert/update/delete anomalies, functional/partial/transitive dependencies, and normal forms 1NF through 5NF (especially the path 1NF → 2NF → 3NF).
- **Views:** what views are for, creating/dropping views, view vs table, and materialized views.
- **Indexing:** how indexes work, B-tree vs hash, composite/unique/partial/expression indexes, clustered vs non-clustered concepts, and when to use or avoid indexes.
- **Query optimization:** query planner/optimizer, `EXPLAIN` and `EXPLAIN ANALYZE`, sequential scan vs index scan, and query cost.
- **Transactions and concurrency:** ACID properties, `COMMIT`/`ROLLBACK`/`SAVEPOINT`, isolation levels, dirty reads, non-repeatable reads, phantom reads, lost updates, locks, and deadlocks.
- **Stored procedures, functions, and triggers:** creating/calling procedures, parameters, user-defined functions, function vs procedure, `BEFORE`/`AFTER` triggers, row vs statement triggers, and trigger functions.
- **Referential integrity and table operations:** `ON DELETE`/`ON UPDATE` actions (`CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT`, `NO ACTION`), and the differences between `DELETE`, `TRUNCATE`, and `DROP`.
- **SQL security:** SQL injection, parameterized queries/prepared statements, safe escaping, `GRANT`/`REVOKE`, roles, and least privilege.
- **Python + SQL integration:** DB-API 2.0, connection/cursor, `sqlite3`, PostgreSQL with `psycopg`, MySQL drivers, CRUD from Python, parameterized queries, transactions/rollback, error handling, context managers, connection pooling, credentials management, security, and Python + SQL projects.
- **Practice:** Levels 9–21 on the `employees` table, including subqueries, self joins, CTEs, window functions, set operations, views, mixed challenges, stored procedures, UDFs, triggers, Python + SQL integration, schema design, and final advanced challenges.

### How to study it

1. Complete SQL Basics first. Reuse the same `employees` database and sample data for Levels 9–21.
2. For subqueries and CTEs, write the inner/step query separately first, check its result, then place it inside the larger query.
3. For window functions, compare them directly with `GROUP BY`: `GROUP BY` collapses rows to one row per group, while a window function keeps each row and adds a calculated column.
4. For normalization and ER design, draw the tables and relationships on paper before writing `CREATE TABLE`.
5. For indexes and optimization, run `EXPLAIN` before and after adding an index and compare the plans.
6. For transactions, practise a money-transfer example: debit one account, credit another, and roll back if either step fails.
7. For Python + SQL, build a small CRUD script. Then add parameterized queries, transactions, exception handling, and `with`-based resource cleanup.
8. Practise with `sql_advanced_practicals.md` Levels 9–21 and re-attempt missed questions later.

### Checkpoint

You are ready when you can:

- Write a subquery and rewrite it as a CTE.
- Find the second-highest salary and the top-N rows per group using window functions.
- Explain 1NF, 2NF, and 3NF with an example.
- Explain why an index speeds up a query and when it can hurt performance.
- Explain ACID and demonstrate `COMMIT` vs `ROLLBACK`.
- Write a parameterized query from Python and explain how it prevents SQL injection.
- Use `select_related`/`prefetch_related` as preparation for the ORM section.

---

## Section 12 — ORM

**Files:** [ORM roadmap](./12.%20ORM/orm_topics.md) · [Django ORM practical checklist](./12.%20ORM/practical_django_orm_checklist.md)

### What this section is about

An ORM (Object-Relational Mapper) lets you work with database tables using Python classes and objects instead of writing raw SQL for everyday operations. Django's ORM turns model classes into tables, model instances into rows, and Python queries into SQL behind the scenes. You still need SQL knowledge to understand what the ORM is doing and to fix performance problems.

### What you will learn

- **Models and fields:** mapping a model to a table; field types (`CharField`, `TextField`, `IntegerField`, `DecimalField`, `BooleanField`, `DateField`, `DateTimeField`, `EmailField`, `UUIDField`, `JSONField`, `FileField`, `ImageField`); field options (`null`, `blank`, `default`, `unique`, `db_index`, `choices`, `primary_key`, etc.); `__str__()`.
- **Model Meta and constraints:** `Meta` options (`ordering`, `db_table`, `verbose_name`), constraints, and indexes.
- **Migrations:** `makemigrations`, `migrate`, `showmigrations`, `sqlmigrate`, schema vs data migrations, reversing migrations, and handling conflicts.
- **Managers and QuerySets:** `objects`, custom managers, QuerySet basics, lazy evaluation, QuerySet caching, and chaining.
- **CRUD and lookups:** `all()`, `get()`, `filter()`, `exclude()`, `first()`, `last()`, `exists()`, `count()`, `create()`, `save()`, `update()`, `delete()`, bulk operations, and lookups (`exact`, `contains`, `icontains`, `startswith`, `in`, `gt`, `gte`, `lt`, `lte`, `range`, `isnull`, etc.).
- **`Q()` and `F()` objects:** complex boolean conditions with `Q`, and field-based operations/updates in the database with `F`.
- **Relationships:** `OneToOneField`, `ForeignKey`, `ManyToManyField`, `related_name`, forward and reverse relationships, relationship traversal, and `on_delete` options (`CASCADE`, `PROTECT`, `SET_NULL`, `SET_DEFAULT`, `DO_NOTHING`).
- **Query performance:** `select_related()` vs `prefetch_related()`, `Prefetch()`, nested prefetching, and the N+1 query problem — how to recognise it and how to fix it.
- **Result formatting and aggregation:** `values()`, `values_list()`, `distinct()`, `aggregate()`, `annotate()`, `Count`, `Sum`, `Avg`, `Min`, `Max`, grouping with values and annotations, and filtering on annotations.
- **Ordering and expressions:** `order_by()`, ascending/descending, multiple fields, `latest()`/`earliest()`, ORM transforms (chained lookups such as date parts), `F()`, `Q()`, `Value()`, `Case`, `When`, and `ExpressionWrapper`.
- **Advanced ORM:** `Subquery`, `OuterRef`, `Exists`, correlated subqueries, window functions in ORM, and database functions.
- **Raw SQL and transactions:** when to use raw SQL, `raw()`, `connection.cursor()`, parameterized raw queries; `transaction.atomic()`, commit/rollback, savepoints, `select_for_update()`, row locking, race conditions, and concurrency-safe updates.
- **Practical checklist:** Django basics, forms, ORM CRUD, search/filter/sort, `values`/`values_list`, `Q`/`F`, relationships, `select_related`/`prefetch_related`, N+1 diagnosis, aggregation/annotation, transforms/expressions, transactions, and Django backend concepts.

### How to study it

1. Read `orm_topics.md` after you understand Django models, SQL joins, and basic database design.
2. Create a small Django project with related models (for example `Author` and `Book`, or `Department` and `Employee`).
3. Practise each QuerySet method in the Django shell or a script. Print the generated SQL when useful, or inspect query counts.
4. For relationships, always test both directions: forward (`book.author`) and reverse (`author.book_set.all()` or the `related_name`).
5. Create a deliberate N+1 problem (loop over parents and access children inside the loop), count the queries, then fix it with `select_related()` or `prefetch_related()`.
6. For aggregation, start with `aggregate()` on the whole table, then use `values().annotate()` for per-group calculations.
7. Practise transactions and `select_for_update()` with a simple balance/stock example.
8. Work through `practical_django_orm_checklist.md` without looking at old code.

### Checkpoint

You are ready when you can:

- Create models with relationships and run migrations.
- Write QuerySets using filtering, `Q()`, `F()`, and relationship lookups.
- Explain `select_related()` vs `prefetch_related()` and fix an N+1 problem.
- Use `values()`, `values_list()`, `aggregate()`, and `annotate()` correctly.
- Explain what `transaction.atomic()` and `select_for_update()` do.
- Complete the practical Django + ORM checklist.

---

## Section 13 — Full Domain

**File:** [Full Domain study roadmap](./13.%20Full%20Domain/full_domain_roadmap.md)

### What this section is about

This is the integration and revision section. It links all the numbered sections into one study path and gives checkpoints for building a complete project that uses Python, Django, the ORM, SQL, and Linux together.

### How to study it

1. Use `full_domain_roadmap.md` as a checklist of phases.
2. Revisit each section's weak areas and mark them honestly.
3. Build one integrated capstone project. For example: an employee or student management system with:
   - a Linux environment for running commands and debugging,
   - a Python/Django application,
   - Django models and migrations through the ORM,
   - SQL tables, queries, indexes, and transactions (including a complex report using joins, CTEs, or window functions),
   - a DRF API for CRUD operations,
   - authentication, permissions, forms, and tests.
4. Present your project to yourself: explain the schema, the request flow, the ORM queries, and how you would debug a failure using Linux tools.
5. Build a second small project from scratch without following the notes step by step.

### Checkpoint

You are ready when you can build and explain a full application end to end: from the Linux command line, through Django URLs/views/templates, to ORM models and SQL queries, and back to an HTTP response or JSON API response.

---

## Repository Map

| Section | Files | What each file is for |
|---|---|---|
| **07. Linux** | [`linux_theory.md`](./07.%20Linux/linux_theory.md) | Complete Unix/Linux theory: OS, kernels, shell, filesystem, permissions, processes, signals, memory, IPC, networking, systemd, cron, security. |
| | [`linux_practical.md`](./07.%20Linux/linux_practical.md) | Practical commands by category, shell scripting, troubleshooting scenarios, and commands to know by heart. |
| **08. Python** | [`topics.md`](./08.%20Python/topics.md) | 28-section Python roadmap and practical checklist, from basics to internals and concurrency. |
| **09. Django** | [`django_http_notes.md`](./09.%20Django/django_http_notes.md) | Study notes explaining HTTP and Django with examples. |
| | [`http_django_roadmap.md`](./09.%20Django/http_django_roadmap.md) | Topic roadmap for HTTP and Django (Part A and Part B of the combined roadmap). |
| | [`drf_theories.md`](./09.%20Django/drf_theories.md) | Django REST Framework theory questions and answers. |
| | [`drf_practical.md`](./09.%20Django/drf_practical.md) | Step-by-step DRF practical using function-based views: Student API + practice tasks. |
| **10. SQL Basics** | [`sql_basics_roadmap.md`](./10.%20SQL%20Basics/sql_basics_roadmap.md) | Topic roadmap for SQL sections 1–8. |
| | [`sql_basics_theory.md`](./10.%20SQL%20Basics/sql_basics_theory.md) | Explained SQL theory for sections 1–8 with examples. |
| | [`sql_basics_practicals.md`](./10.%20SQL%20Basics/sql_basics_practicals.md) | `employees` practice table, sample data, and Levels 1–8. |
| **11. SQL Advanced** | [`sql_advanced_roadmap.md`](./11.%20SQL%20Advanced/sql_advanced_roadmap.md) | Topic roadmap for SQL sections 9–35, including Python + SQL. |
| | [`sql_advanced_theory.md`](./11.%20SQL%20Advanced/sql_advanced_theory.md) | Explained advanced SQL theory for sections 9–23 with examples. |
| | [`sql_advanced_practicals.md`](./11.%20SQL%20Advanced/sql_advanced_practicals.md) | Levels 9–21, using the same `employees` practice table. |
| **12. ORM** | [`orm_topics.md`](./12.%20ORM/orm_topics.md) | Complete Django ORM roadmap: models, migrations, QuerySets, relationships, optimization, transactions. |
| | [`practical_django_orm_checklist.md`](./12.%20ORM/practical_django_orm_checklist.md) | Practical checklist for Django and ORM skills. |
| **13. Full Domain** | [`full_domain_roadmap.md`](./13.%20Full%20Domain/full_domain_roadmap.md) | End-to-end roadmap across all sections and integrated revision plan. |

---

## How to Keep Progress

Use a simple tracker in your own notes (or copy this checklist):

- [ ] **07. Linux** — theory read, practical commands practised, troubleshooting scenarios solved
- [ ] **08. Python** — roadmap covered, practical checklist solved, checkpoint explained
- [ ] **09. Django** — HTTP notes read, Django lifecycle understood, DRF theory read, DRF practical completed
- [ ] **10. SQL Basics** — theory read, Levels 1–8 solved, checkpoint passed
- [ ] **11. SQL Advanced** — theory read, Levels 9–21 solved, Python + SQL CRUD practised
- [ ] **12. ORM** — ORM roadmap read, N+1 fixed, aggregation/transactions practised, checklist completed
- [ ] **13. Full Domain** — integrated capstone project built and explained

**Rule for moving on:** if you cannot explain a topic and solve a basic problem without notes, do not treat it as finished. Review it, practise it again, and then move on.

---

## License

This repository is licensed under the [MIT License](LICENSE).
