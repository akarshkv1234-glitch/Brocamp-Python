# Brocamp-Python

Personal study repository containing topic roadmaps, theory notes, and practical exercises, organised into numbered sections:

| # | Section | Focus |
|---|---|---|
| 7 | [Linux](./07.%20Linux/README.md) | Unix/Linux theory, commands, permissions, processes, networking and troubleshooting |
| 8 | [Python](./08.%20Python/README.md) | Complete Python roadmap from fundamentals to internals and concurrency |
| 9 | [Django](./09.%20Django/README.md) | HTTP + Django notes, DRF theory and DRF practicals |
| 10 | [SQL Basics](./10.%20SQL%20Basics/README.md) | SQL fundamentals, queries, functions, grouping, joins and set operations |
| 11 | [SQL Advanced](./11.%20SQL%20Advanced/README.md) | Subqueries, CTEs, window functions, design, transactions, security and Python + SQL |
| 12 | [ORM](./12.%20ORM/README.md) | Django models, QuerySets, relationships, optimization and practical checklist |
| 13 | [Full Domain](./13.%20Full%20Domain/README.md) | Master index and end-to-end study roadmap |

## Repository Structure

```text
Brocamp-Python/
├── 07. Linux/
│   ├── README.md
│   ├── linux_theory.md
│   └── linux_practical.md
├── 08. Python/
│   ├── README.md
│   └── topics.md
├── 09. Django/
│   ├── README.md
│   ├── django_http_notes.md
│   ├── http_django_roadmap.md
│   ├── drf_theories.md
│   └── drf_practical.md
├── 10. SQL Basics/
│   ├── README.md
│   ├── sql_basics_roadmap.md
│   ├── sql_basics_theory.md
│   └── sql_basics_practicals.md
├── 11. SQL Advanced/
│   ├── README.md
│   ├── sql_advanced_roadmap.md
│   ├── sql_advanced_theory.md
│   └── sql_advanced_practicals.md
├── 12. ORM/
│   ├── README.md
│   ├── orm_topics.md
│   └── practical_django_orm_checklist.md
├── 13. Full Domain/
│   ├── README.md
│   └── full_domain_roadmap.md
├── .gitignore
├── LICENSE
└── README.md
```

## Suggested Learning Order

```text
7. Linux → 8. Python → 9. Django → 10. SQL Basics → 11. SQL Advanced → 12. ORM → 13. Full Domain
```

1. **7. Linux** — build the OS and command-line foundation.
2. **8. Python** — work through the complete Python roadmap and practical checklist.
3. **9. Django** — learn HTTP, Django, and Django REST Framework.
4. **10. SQL Basics** — master fundamental SQL and solve Levels 1–8.
5. **11. SQL Advanced** — advance to subqueries, CTEs, window functions, transactions and Python + SQL (Levels 9–21).
6. **12. ORM** — learn Django models, QuerySets, relationships and performance, and complete the practical checklist.
7. **13. Full Domain** — follow the integrated study roadmap and build a full project.

## How to Use This Repository

1. Open the section README for an overview of its files.
2. Read the theory/roadmap files and mark topics as you learn them.
3. Solve the practical exercises before looking at solutions.
4. Add your own practice code and notes as you progress.

## Topics Covered

### Linux
- OS basics, Unix vs Linux, kernel types, user/kernel space, shells, CLI vs GUI, POSIX
- Filesystem hierarchy, inodes, links, permissions, users, groups, sudo/su, umask
- Processes, signals, scheduling, exit codes, pipes, redirection, environment variables
- Memory management, IPC, networking, SSH, SCP, rsync, systemd, cron, logs, security
- Practical commands, shell scripting and troubleshooting scenarios

### Python
- Fundamentals, data types, operators, control flow
- Collections, strings, functions, comprehensions, scope and namespaces
- OOP, advanced OOP, magic methods, MRO, properties
- Iterators, generators, decorators, exceptions, files, context managers
- Modules, packages, virtual environments, serialization
- Python internals, memory management, GC, GIL and concurrency
- Interning, caching, dates and time, coding practice

### Django + HTTP + DRF
- HTTP requests/responses, methods, headers, status codes, cookies, sessions, caching
- CSRF, CORS and security basics
- Django MVT, project structure, lifecycle, URLs, views, templates and forms
- Admin, authentication, middleware, signals, static/media, caching, testing, deployment
- WSGI/ASGI, WebSockets
- DRF: REST principles, JSON, serializers, views, auth, permissions, pagination, testing and FBV practical

### SQL
- **Basics:** data types, keys, constraints, SELECT, filtering, functions, GROUP BY/HAVING, joins, UNION/set operations
- **Advanced:** subqueries, CTEs, window functions, ER design, normalization, views, indexing, optimization, transactions, stored procedures, UDFs, triggers, referential integrity, SQL security and Python + SQL integration

### ORM
- Django models, fields, Meta, migrations
- QuerySets, CRUD, lookups, `Q()`/`F()`, relationships
- `select_related()` vs `prefetch_related()`, N+1 problem
- Values, aggregation, annotation, ordering, transforms, expressions
- Advanced ORM, raw SQL, transactions, concurrency and performance

## License

This repository is licensed under the [MIT License](LICENSE).
