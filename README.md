# Brocamp-Python

Personal study repository containing topic roadmaps, theory notes, and practical exercises for:

- **Python** — language fundamentals through internals and concurrency
- **SQL** — SQL fundamentals, database design, optimization, and Python database integration
- **Django + HTTP + ORM** — HTTP foundations, Django web framework, and Django ORM
- **Linux** — Unix/Linux theory and practical command-line skills

The goal of this repository is to keep learning material organised in one place, from beginner topics to advanced interview-level concepts.

## Repository Structure

```text
Brocamp-Python/
├── Full Domain/
│   ├── Python/
│   │   └── topics.md                 # Complete Python syllabus / checklist
│   ├── SQL/
│   │   └── topics.md                 # SQL + Python database roadmap
│   ├── Django-HTTP-ORM/
│   │   └── topics.md                 # HTTP, Django and ORM roadmap
│   └── Linux/
│       ├── linux_theory.md           # Unix/Linux theory notes
│       └── linux_practical.md        # Commands and practical scenarios
├── Module 09/
│   └── notes.md                      # Django + HTTP study notes
├── Module 10 and 11/
│   ├── SQL_Theory_Basic_to_Advanced.md
│   └── Practicals.md                 # SQL practice questions
├── Module 14/
│   ├── theories.md                   # Django REST Framework theory
│   └── practical.md                  # DRF Function-Based Views practice
├── LICENSE
└── README.md
```

## How to Use This Repository

1. Start with the **Full Domain** topic checklists and mark topics as you learn them.
2. Read the theory notes in the module folders.
3. Solve the practical questions without looking at the solutions first.
4. Push your own practice code and notes back to this repository.

### Suggested Learning Order

1. Python fundamentals → data types → collections → functions → OOP
2. Python advanced → decorators → generators → exceptions → files → internals → concurrency
3. SQL basics → joins → subqueries → CTEs → window functions → indexing → transactions → Python + SQL
4. HTTP fundamentals → Django basics → models/migrations → ORM → forms → auth → testing/deployment
5. Linux theory → file system → permissions → processes → networking → shell scripting → troubleshooting
6. Django REST Framework → APIs → serializers → FBV CRUD → authentication/permissions → testing

## Topics Covered

### Python

- Python fundamentals, data types, operators and control flow
- Collections: list, tuple, set, frozenset, dictionary
- Strings, functions, comprehensions, scope and namespaces
- Object-oriented programming, magic methods, MRO, properties
- Iterators, generators, decorators, exception handling
- File handling, context managers, modules and packages
- Serialization, interning/caching, Python internals and memory management
- GIL, threading, multiprocessing and concurrency
- Dates and time, coding and problem-solving practice

### SQL

- Database fundamentals, command categories and basic commands
- Data types, keys and constraints
- SELECT, filtering, sorting, aggregate/scalar/date functions
- GROUP BY, HAVING, joins, set operations
- Subqueries, CTEs and window functions
- Database design, ER diagrams and normalization
- Views, indexing, query optimization and transactions
- Stored procedures, functions, triggers and referential integrity
- SQL security and Python database connectivity (psycopg, sqlite3, MySQL)
- CRUD, parameterized queries, transactions, connection pooling and projects

### Django + HTTP + ORM

- HTTP requests, responses, methods, headers, status codes
- Cookies, sessions, caching, CSRF, CORS and security
- Django architecture, project structure and request-response lifecycle
- URLs, views, templates, forms and ModelForms
- Models, field types, Meta options and migrations
- ORM QuerySets, CRUD, lookups, Q/F objects and relationships
- select_related vs prefetch_related and the N+1 problem
- Aggregation, annotation, transforms, expressions and advanced ORM
- Transactions, select_for_update and ORM performance
- Django admin, authentication, signals, middleware and testing
- Static/media files, configuration and deployment basics
- Django REST Framework: APIs, serializers, FBVs and permissions

### Linux

- OS basics, Unix vs Linux, kernel types and Linux distributions
- Shells, terminals, CLI vs GUI and POSIX
- Filesystem hierarchy, inodes, links and permissions
- Users, groups, sudo/su and least privilege
- Processes, signals, scheduling, exit codes and jobs
- Memory management, virtual memory, paging and swap
- IPC: pipes, shared memory, message queues, semaphores and sockets
- Networking: IP, MAC, ports, TCP/UDP, DNS, SSH, SCP, rsync
- systemd, services, cron, logs, package managers and boot process
- Practical commands, shell scripting and troubleshooting scenarios

## License

This repository is licensed under the [MIT License](LICENSE).
