# Django ORM — Complete Roadmap

> Part C (Django Models & ORM) from the combined HTTP + Django + ORM roadmap.

---

# Part C — Django Models & ORM

## 26. Django Models ⭐⭐⭐⭐⭐

- What is a model?
- Model-to-table mapping
- Model fields and field types:
  - `CharField`, `TextField`
  - `IntegerField`, `FloatField`, `DecimalField`
  - `BooleanField`
  - `DateField`, `DateTimeField`
  - `EmailField`, `URLField`, `SlugField`
  - `UUIDField`, `JSONField`
  - `FileField`, `ImageField`
- Field options:
  - `null`, `blank`, `default`, `unique`
  - `db_index`, `choices`, `primary_key`
  - `editable`, `verbose_name`, `db_column`
- `__str__()` and model methods
- `get_absolute_url()`

---

## 27. Model Meta & Constraints ⭐⭐⭐⭐

- `class Meta`
- `ordering`, `db_table`
- `verbose_name`, `verbose_name_plural`
- `constraints`
- `indexes`
- `UniqueConstraint`, `CheckConstraint`
- Model inheritance and `Meta` in abstract models

---

## 28. Migrations ⭐⭐⭐⭐⭐

- What are migrations?
- `makemigrations`
- `migrate`
- `showmigrations`
- `sqlmigrate`
- Migration files and dependencies
- Applying and reversing migrations (`migrate app zero`)
- Migration conflicts and fake migrations (`--fake`)
- Schema migrations vs data migrations
- Best practices for migration files

---

## 29. Django ORM — Core ⭐⭐⭐⭐⭐

### Manager
- `objects` manager
- Custom managers
- Manager methods

### QuerySet
- What is a QuerySet?
- Lazy evaluation
- QuerySet evaluation
- QuerySet caching
- Query chaining
- QuerySets are immutable

### Basic queries
- `all()`, `get()`, `filter()`, `exclude()`
- `first()`, `last()`, `exists()`, `count()`
- `earliest()`, `latest()`
- `order_by()`

---

## 30. ORM CRUD ⭐⭐⭐⭐⭐

- **Create:** `create()`, `save()`, `get_or_create()`, `update_or_create()`, `bulk_create()`
- **Read:** `get()`, `filter()`, `all()`, `values()`, `values_list()`
- **Update:** `update()`, `save()`, `bulk_update()`
- **Delete:** `delete()`, bulk deletion, cascade deletion
- Understanding `DoesNotExist` and `MultipleObjectsReturned`

---

## 31. ORM Lookups ⭐⭐⭐⭐⭐

- `exact`, `iexact`
- `contains`, `icontains`
- `startswith`, `istartswith`, `endswith`, `iendswith`
- `in`
- `gt`, `gte`, `lt`, `lte`
- `range`
- `isnull`
- `regex`, `iregex` (awareness)
- Filtering across relationships with `__` (double underscore)
- Date lookups: `__year`, `__month`, `__day`, `__date`, `__week_day`

---

## 32. `Q()` and `F()` ⭐⭐⭐⭐⭐

### `Q` objects
- Complex conditions
- AND, OR, NOT
- `Q(...) | Q(...)`, `Q(...) & Q(...)`, `~Q(...)`
- Combining queries

### `F` expressions
- Comparing fields on the same model
- Incrementing/decrementing fields in the database
- Avoiding race conditions with database-side updates

```python
from django.db.models import F, Q

Product.objects.filter(Q(price__gt=100) | Q(stock__lt=5))
Product.objects.filter(price__gt=F("cost"))
Product.objects.filter(pk=1).update(views=F("views") + 1)
```

---

## 33. ORM Relationships ⭐⭐⭐⭐⭐

- One-to-One (`OneToOneField`)
- ForeignKey (many-to-one)
- Many-to-Many (`ManyToManyField`)
- `related_name` and `related_query_name`
- Forward and reverse relationships
- Relationship traversal and double-underscore lookups
- `on_delete` options:
  - `CASCADE`, `PROTECT`, `SET_NULL`, `SET_DEFAULT`, `DO_NOTHING`, `RESTRICT`
- Querying related objects
- Nested relationship queries

---

## 34. `select_related()` vs `prefetch_related()` ⭐⭐⭐⭐⭐

### `select_related()`
- SQL JOIN-based optimization
- Works with ForeignKey and OneToOne
- Reduces queries
- Avoids N+1 for forward relations

### `prefetch_related()`
- Separate query + Python-level joining
- Works with ManyToMany and reverse ForeignKey
- `Prefetch()` object for custom querysets
- Nested prefetching

### N+1 Query Problem ⭐⭐⭐⭐⭐
- What is N+1?
- Why it happens
- Detecting N+1 (Django Debug Toolbar, query counts)
- Fixing N+1 with `select_related()` / `prefetch_related()`

**Master the difference between `select_related()` and `prefetch_related()`.**

---

## 35. ORM Values & Result Formatting ⭐⭐⭐⭐

- `values()`
- `values_list()`
- `flat=True`
- `distinct()`
- Converting QuerySets to dictionaries/lists
- `in_bulk()`
- `iterator()` for memory efficiency

---

## 36. Aggregation & Annotation ⭐⭐⭐⭐⭐

- `aggregate()` — whole QuerySet
- `annotate()` — per-row calculation
- Aggregation functions: `Count`, `Sum`, `Avg`, `Min`, `Max`
- Grouping with `values().annotate()`
- `Count` on related objects and `distinct=True`
- Filtering on annotations

### Practical
- Count total users
- Count related objects per row
- Average/highest/lowest price
- Annotated related counts

---

## 37. Ordering & ORM Transforms ⭐⭐⭐⭐⭐

- `order_by()`, ascending and descending (`-field`)
- Multiple ordering fields
- Dynamic ordering
- `latest()`, `earliest()`
- Finding the latest/oldest record

### ORM Transforms
- What is a transform?
- Transform vs lookup
- String transforms (`__lower`, `__upper`, `__length`)
- Date/time transforms (`__year`, `__month`, `__date`)
- Numeric transforms
- Chaining transforms
- Using transforms in filters and annotations

---

## 38. ORM Expressions ⭐⭐⭐⭐

- `F()` expressions
- `Q()` objects
- `Value()`
- `Case` and `When`
- `ExpressionWrapper`
- Conditional expressions
- Database functions (`Lower`, `Upper`, `Coalesce`, `Concat`, etc.)

---

## 39. Advanced ORM ⭐⭐⭐⭐

- `Subquery`
- `OuterRef`
- `Exists`
- Correlated subqueries
- Window functions in Django ORM
- Database functions in annotations

---

## 40. Raw SQL with Django ⭐⭐⭐⭐

- ORM vs raw SQL
- When raw SQL is useful
- `Model.objects.raw()`
- `connection.cursor()`
- Parameterized queries
- SQL injection prevention
- When ORM is preferable

---

## 41. Transactions & Concurrency ⭐⭐⭐⭐⭐

- Database transactions
- Atomicity
- `transaction.atomic()`
- Commit and rollback
- Savepoints
- `select_for_update()`
- Row locking
- Race conditions
- Concurrent updates
- `F()` expressions for safe updates

---

## 42. ORM Performance ⭐⭐⭐⭐⭐

- Lazy QuerySets and evaluation
- N+1 problem
- `select_related()` and `prefetch_related()`
- `only()`, `defer()`
- `values()`, `values_list()`
- `exists()`, `count()`
- `bulk_create()`, `bulk_update()`
- Database indexes and `db_index=True`
- `explain()`
- Query optimization checklist

---

