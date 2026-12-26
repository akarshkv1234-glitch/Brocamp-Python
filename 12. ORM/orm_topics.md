# Django ORM — A Readable Study Guide

This guide covers **Django Models and ORM (sections 26–42)**. It keeps the original topic roadmap and adds plain-language explanations, examples and study tasks so you can understand what the ORM is doing and practise it in a real Django project.

**Companion files:**
- **Practical checklist:** [`practical_django_orm_checklist.md`](./practical_django_orm_checklist.md)
- **Django HTTP and project basics:** [`http_django_roadmap.md`](../09.%20Django/http_django_roadmap.md)
- **SQL foundations behind the ORM:** [`sql_basics_roadmap.md`](../10.%20SQL%20Basics/sql_basics_roadmap.md) · [`sql_advanced_roadmap.md`](../11.%20SQL%20Advanced/sql_advanced_roadmap.md)

## The Big Idea in Plain Language

An **ORM (Object-Relational Mapper)** is a translator between Python objects and database tables.

| Python / Django idea | Database idea |
|---|---|
| Model class (`Book`) | Table (`catalog_book`) |
| Field (`title = models.CharField(...)`) | Column (`title`) |
| Model instance (`book = Book(...)`) | One row in the table |
| QuerySet (`Book.objects.filter(...)`) | A `SELECT` query waiting to run |
| `.save()` / `.create()` | `INSERT` or `UPDATE` |
| `.delete()` | `DELETE` |

The ORM writes SQL for you, but it is not a replacement for understanding SQL. Tables, keys, joins and indexes still decide whether your data model is sound and whether queries are fast.

## How to Study This File

1. **Read one numbered section at a time.** Do not try to memorise every method in one sitting.
2. **Create one small practice project** with related models such as `Author`, `Profile`, `Book` and `Tag`. Keep using the same project for all sections.
3. **Type examples in `python manage.py shell`** (or a script) and predict the result before running them.
4. **Look at the SQL** with `print(qs.query)` to connect the ORM to SQL. Remember that `str(qs.query)` shows what would run; it does not evaluate the QuerySet by itself.
5. **Count queries** when studying relationships and performance. Use Django Debug Toolbar, `CaptureQueriesContext`, or `assertNumQueries` in tests.
6. **Break things on purpose:** try saving invalid data, deleting a protected parent, accessing a missing relation, filtering on an annotation, or running `select_for_update()` outside a transaction. The errors teach you the boundaries.
7. **Finish with the practical checklist** in `practical_django_orm_checklist.md` without looking at old code.
8. **Explain each topic aloud in 2–3 sentences:** *What is it? Why does it exist? When would I use it?* If you cannot explain it, review it again.

> **Priority stars:** `⭐⭐⭐⭐⭐` means core — master it first. `⭐⭐⭐⭐` means important — understand it and practise it after the core topics.

---

# Part C — Django Models & ORM

## 26. Django Models ⭐⭐⭐⭐⭐

**Plain-language idea:** a model is a Python class that describes one database table. Each field is a column, and each object created from the class is one row.

**Topics to cover:**
- What is a model?
- Model-to-table mapping
- Model fields and field types: `CharField`, `TextField`, `IntegerField`, `FloatField`, `DecimalField`, `BooleanField`, `DateField`, `DateTimeField`, `EmailField`, `URLField`, `SlugField`, `UUIDField`, `JSONField`, `FileField`, `ImageField`
- Field options: `null`, `blank`, `default`, `unique`, `db_index`, `choices`, `primary_key`, `editable`, `verbose_name`, `db_column`
- `__str__()` and model methods
- `get_absolute_url()`

### How to understand it

A model class inherits from `models.Model`. Django uses the app name and model name to choose a default table name, for example `catalog_book` for a `Book` model in an app named `catalog`. Django also adds an auto-incrementing primary key called `id` unless you mark another field with `primary_key=True`.

```python
from django.db import models
from django.urls import reverse


class Book(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    pages = models.IntegerField(default=0)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    is_published = models.BooleanField(default=False)
    published_on = models.DateField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    email = models.EmailField(blank=True)

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse("book_detail", kwargs={"pk": self.pk})
```

**What each field type is for:**

| Field | What it stores / when to use it |
|---|---|
| `CharField` | Short-to-medium text. Requires `max_length`. |
| `TextField` | Long free-form text (descriptions, articles, HTML). No `max_length` required. |
| `IntegerField` | Whole numbers. |
| `FloatField` | Approximate floating-point numbers. Avoid for money. |
| `DecimalField` | Exact decimals. Requires `max_digits` and `decimal_places`; use for money/prices. |
| `BooleanField` | True/false values. |
| `DateField` | A calendar date. |
| `DateTimeField` | Date and time. Supports `auto_now_add` (set on create) and `auto_now` (set on every save). |
| `EmailField` | A `CharField` that validates email format. |
| `URLField` | A `CharField` that validates a URL. |
| `SlugField` | Short URL-friendly text such as `my-first-post`; useful in URLs. |
| `UUIDField` | A 128-bit UUID; often used with `default=uuid.uuid4`. |
| `JSONField` | Structured JSON data (lists/dicts); supports key lookups on supported databases. |
| `FileField` / `ImageField` | File uploads. Both store a path in the database and need `upload_to`. `ImageField` also validates image dimensions and requires Pillow. |

**Important field options:**
- `null=True` allows `NULL` in the **database**. `blank=True` allows an empty value in **forms and validation**. They are different: a `CharField` usually uses `blank=True` (with an empty string), not `null=True`.
- `default=...` supplies a value when none is given; it can be a value or a callable such as `dict` or `uuid.uuid4`.
- `unique=True` prevents duplicate values and creates a unique index in the database.
- `db_index=True` asks the database to create an index on that column for faster lookups.
- `choices` limits the displayed/validated options, for example `[("DR", "Draft"), ("AC", "Active")]` or `models.TextChoices`.
- `primary_key=True` makes this field the table's primary key instead of the automatic `id`.
- `editable=False` hides the field from model forms and the admin by default.
- `verbose_name` sets a human-readable label (for example in the admin and forms).
- `db_column` sets a custom database column name; usually you can leave it unset.

**`__str__()`, model methods and `get_absolute_url()`:**
- `__str__()` returns a readable name for the object. Django uses it in the admin, shell and debug output. Always returning something meaningful makes debugging much easier.
- Model methods are normal Python methods on the instance; put behaviour that belongs to a single model instance there (for example `mark_as_published()`).
- `get_absolute_url()` returns the object's canonical URL. Django admin and tools such as `redirect()` can use it; usually implement it with `reverse()`.

**Study task:** create a model with at least five field types, add a `choices` field, add `__str__()` and `get_absolute_url()`, run migrations, create objects in the shell and print them.

---

## 27. Model Meta & Constraints ⭐⭐⭐⭐

**Plain-language idea:** `class Meta` inside a model configures the model itself — its default ordering, table name, display name, extra constraints and indexes. It does not create a column.

**Topics to cover:**
- `class Meta`
- `ordering`, `db_table`
- `verbose_name`, `verbose_name_plural`
- `constraints`
- `indexes`
- `UniqueConstraint`, `CheckConstraint`
- Model inheritance and `Meta` in abstract models

### How to understand it

`Meta` is a nested class that tells Django how the model should behave at the database/admin level. `constraints` and `indexes` are declared inside `Meta` because they involve one or more fields, not just a single column option.

```python
from django.db import models
from django.db.models import Q


class Product(models.Model):
    name = models.CharField(max_length=100)
    sku = models.CharField(max_length=20)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField(default=0)
    is_active = models.BooleanField(default=True)

    class Meta:
        ordering = ["name"]
        db_table = "catalog_product"
        verbose_name = "product"
        verbose_name_plural = "products"
        constraints = [
            models.UniqueConstraint(fields=["sku"], name="unique_product_sku"),
            models.CheckConstraint(condition=Q(price__gte=0), name="price_non_negative"),
            models.CheckConstraint(condition=Q(stock__gte=0), name="stock_non_negative"),
            models.UniqueConstraint(
                fields=["name"],
                condition=Q(is_active=True),
                name="unique_active_product_name",
            ),
        ]
        indexes = [
            models.Index(fields=["name"], name="product_name_idx"),
        ]
```

- **`ordering`** sets the default ordering for queries such as `Product.objects.all()`. Use `"-created_at"` for descending. Be aware that default ordering adds `ORDER BY` to queries and can cost performance on large tables.
- **`db_table`** overrides the default table name. Use it when integrating with an existing database or following a naming convention.
- **`verbose_name` / `verbose_name_plural`** set human-readable singular/plural names for the admin and forms.
- **`constraints`** adds database-level rules. `UniqueConstraint` enforces uniqueness across one or more fields (optionally only for rows matching `condition=`). `CheckConstraint` ensures each row satisfies a boolean condition. In Django 5.1+ use `condition=Q(...)`; older Django versions used `check=Q(...)`.
- **`indexes`** adds composite or named indexes, for example `models.Index(fields=["department", "salary"])`. These help queries that filter or order by those columns.
- **Abstract models and inheritance:** set `class Meta: abstract = True` in a base model. Django creates no table for the abstract model; child models inherit its fields and methods. If a child does not declare its own `Meta`, it inherits the parent's `Meta`; if the child wants to extend it, subclass the parent's `Meta` (for example `class Meta(BaseModel.Meta): ordering = ["name"]`). Abstract base classes are useful for shared fields such as `created_at` and `updated_at`. Multi-table inheritance (a non-abstract model inheriting from another concrete model) creates linked tables and is a different feature; use it only when that relationship fits the data model.

**Study task:** add a `CheckConstraint` and a `UniqueConstraint`, run `makemigrations` and `migrate`, then try saving a row that violates each rule. Confirm the database raises `IntegrityError`.

---

## 28. Migrations ⭐⭐⭐⭐⭐

**Plain-language idea:** a migration is a version-controlled Python file that tells Django how to change the database schema to match your models. `makemigrations` writes the change file; `migrate` applies it.

**Topics to cover:**
- What are migrations?
- `makemigrations`, `migrate`, `showmigrations`, `sqlmigrate`
- Migration files and dependencies
- Applying and reversing migrations (`migrate app zero`)
- Migration conflicts and fake migrations (`--fake`)
- Schema migrations vs data migrations
- Best practices for migration files

### How to understand it

Migrations live in each app's `migrations/` folder. Django records which migrations have been applied in the `django_migrations` table. A migration file contains a `Migration` class with `dependencies` and `operations`.

```python
from django.db import migrations, models


class Migration(migrations.Migration):
    initial = True
    dependencies = []
    operations = [
        migrations.CreateModel(
            name="Book",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name="ID")),
                ("title", models.CharField(max_length=200)),
            ],
        ),
    ]
```

**Commands to know:**

| Command | What it does |
|---|---|
| `python manage.py makemigrations` | Compares models with migration history and creates new migration files. Add an app name to limit it, or `--name descriptive_name`. |
| `python manage.py migrate` | Applies pending migrations to the database. |
| `python manage.py showmigrations` | Lists migrations; `[X]` means applied, `[ ]` means pending. `--plan` shows the order. |
| `python manage.py sqlmigrate app 0001` | Prints the SQL for a migration without running it. Useful for reviewing changes. |
| `python manage.py migrate app zero` | Reverses all migrations for that app (drops its tables/data if reversible). |
| `python manage.py migrate app 0002` | Moves the app to migration `0002`: applies up to it or reverses migrations after it. |

**How migration files work:**
- `dependencies` lists migrations that must run first, including other apps (for example `("auth", "0012_alter_user_first_name_max_length")` or `migrations.swappable_dependency(settings.AUTH_USER_MODEL)`).
- `operations` describes schema changes: `CreateModel`, `AddField`, `AlterField`, `RemoveField`, `DeleteModel`, `RenameField`, `AddIndex`, `AddConstraint`, `RunPython`, `RunSQL` and so on.
- `makemigrations` generates these operations by comparing the current model state with the migration history. Always read the generated file before applying it.

**Reversing migrations and conflicts:**
- Most schema migrations can be reversed, but reversing a `RemoveField` or `DeleteModel` may lose data; reversing a `RunPython` needs a `reverse_code` function (or `migrations.RunPython.noop` if reverse is intentionally unsupported).
- **Migration conflicts** happen when two migration files are generated from the same previous migration (often after merging branches). Django reports multiple leaf nodes. Resolve by rerunning `makemigrations` (it may create a merge migration) or `makemigrations --merge`; never delete migrations that have already been applied or shared with others.
- **`--fake`** marks a migration as applied or unapplied in the migration table **without running its SQL**: for example `migrate app 0002 --fake`. Use it only to repair a mismatch where the database schema already matches the migration state. Wrong use leaves the database and migrations out of sync. `--fake-initial` is a related option for adopting an existing schema on the first migration.

**Schema vs data migrations:**
- A **schema migration** changes structure: tables, columns, constraints, indexes. These are the normal migrations generated by `makemigrations`.
- A **data migration** changes existing rows, for example filling a new `slug` field from existing titles. Use `migrations.RunPython(forward_func, reverse_func)` (or `RunSQL` for raw SQL). Inside the function, get the historical model with `apps.get_model("app", "Model")` rather than importing the live model. Write a reverse function or `migrations.RunPython.noop` if reversal is impossible. Keep data migrations separate from schema migrations and process large tables in batches.

```python
def fill_slugs(apps, schema_editor):
    Book = apps.get_model("catalog", "Book")
    for book in Book.objects.filter(slug="").iterator():
        book.slug = f"book-{book.pk}"
        book.save(update_fields=["slug"])


class Migration(migrations.Migration):
    dependencies = [("catalog", "0002_add_slug")]
    operations = [
        migrations.RunPython(fill_slugs, migrations.RunPython.noop),
    ]
```

**Best practices:** commit migration files; give them clear names; keep each migration focused; review generated SQL with `sqlmigrate`; back up production data before destructive changes; test forward and backward migrations in development; do not edit an already-applied migration in shared history — create a new migration; avoid `--fake` except for deliberate state repair.

**Study task:** add a field, run `makemigrations`, inspect the file, run `sqlmigrate`, apply with `migrate`, check `showmigrations`, then test reversing with `migrate app <previous>` on a development database.

---

## 29. Django ORM — Core ⭐⭐⭐⭐⭐

**Plain-language idea:** a **Manager** is the entry point for queries (`Book.objects`), and a **QuerySet** represents a SQL query you can build and chain lazily before it runs.

**Topics to cover:**
- **Manager:** `objects` manager, custom managers, manager methods
- **QuerySet:** what is a QuerySet, lazy evaluation, QuerySet evaluation, QuerySet caching, query chaining, QuerySets are immutable
- **Basic queries:** `all()`, `get()`, `filter()`, `exclude()`, `first()`, `last()`, `exists()`, `count()`, `earliest()`, `latest()`, `order_by()`

### Manager

Every model gets a default manager named `objects` (unless you replace it). A manager is a class that sits between your model and the database and returns QuerySets. You can add custom managers to package common queries:

```python
from django.db import models


class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)

    def recent(self):
        return self.get_queryset().order_by("-published_on")


class Book(models.Model):
    title = models.CharField(max_length=200)
    is_published = models.BooleanField(default=False)
    published_on = models.DateField()

    objects = models.Manager()          # all books
    published = PublishedManager()      # only published books
```

- `Book.objects.all()` uses the default manager and returns all books.
- `Book.published.all()` returns only published books.
- `Book.published.recent()` chains a custom manager method.
- `objects` is the first manager declared unless you set `Meta.default_manager_name`. Related objects use the base manager, which can be controlled with `Meta.base_manager_name`.
- Keep managers thin: reusable filters and common query entry points.

### QuerySet

A **QuerySet** is a lazy, chainable representation of a database query. You can think of it as an unfinished `SELECT` statement wrapped in Python.

```python
qs = Book.objects.filter(is_published=True)   # no database query yet
qs = qs.filter(price__lt=500)                 # still no database query
books = list(qs)                              # query runs now
same_books = list(qs)                         # uses the QuerySet cache, no new query
```

- **Lazy evaluation:** creating, filtering and ordering a QuerySet does not touch the database. Django evaluates it only when you need the result. This lets you build a query piece by piece and avoid unnecessary work.
- **Evaluation triggers:** iterating (`for book in qs`), calling `list(qs)`, `bool(qs)` / `if qs`, `len(qs)`, `repr(qs)` (in debug output), indexing, slicing with a step, `pickle`, and terminal methods such as `get()`, `first()`, `exists()`, `count()` cause a query.
- **QuerySet caching:** the first time a QuerySet is evaluated, its results are stored in memory on that QuerySet. Re-iterating the same QuerySet object uses the cache instead of hitting the database again. A new QuerySet created by `.filter()` has its own cache. `iterator()` avoids caching for one-pass streaming.
- **Query chaining:** each method such as `.filter()`, `.exclude()`, `.order_by()` returns a **new** QuerySet with an updated query. You can chain them; order matters (for example filter before/after annotations can change grouping).
- **QuerySets are immutable:** you cannot change an existing QuerySet's query in place. Methods return new QuerySets, which is why the result of `.filter()` must be assigned or used directly. Calling `.update()` or `.delete()` on a QuerySet changes the database, but it does not mutate the QuerySet object into something else.

**Basic queries and what they return:**

| Method | Meaning / behaviour |
|---|---|
| `all()` | Returns a QuerySet of all rows. Lazy. |
| `get(**kwargs)` | Returns exactly one row. Raises `DoesNotExist` if none or `MultipleObjectsReturned` if more than one. Use a unique lookup such as `pk=...`. |
| `filter(**kwargs)` | Returns rows matching all conditions. Multiple keyword arguments are ANDed; `.filter(a=1).filter(b=2)` is similar for simple fields but can differ for multi-valued relations. |
| `exclude(**kwargs)` | Returns rows that do **not** match the condition. Be careful when excluding across multi-valued relationships. |
| `first()` / `last()` | Return the first/last object or `None` if empty. Respect ordering; if unordered, Django adds primary-key ordering. |
| `exists()` | Returns `True` if any row matches. Efficient: uses a query limited to one row instead of loading objects. |
| `count()` | Returns the number of matching rows using SQL `COUNT`. Does not load model instances. |
| `earliest(field)` / `latest(field)` | Return the object with the earliest/latest value of the field (or `Meta.get_latest_by` if no field is passed). Raise `DoesNotExist` on an empty QuerySet. |
| `order_by(*fields)` | Orders rows. Default is ascending; prefix with `-` for descending. Multiple fields break ties in order. |

```python
Book.objects.all()
Book.objects.get(pk=1)
Book.objects.filter(is_published=True, price__lt=500)
Book.objects.exclude(is_published=False)
Book.objects.order_by("-price", "title")
Book.objects.filter(is_published=True).exists()
Book.objects.filter(is_published=True).count()
Book.objects.latest("published_on")
```

**Study task:** in the shell, build a QuerySet step by step without evaluating it, print `qs.query`, then evaluate it with `list(qs)` and evaluate it again to confirm caching. Try `.get()` with zero and multiple matches to see both exceptions.

---

## 30. ORM CRUD ⭐⭐⭐⭐⭐

**Plain-language idea:** CRUD means Create, Read, Update and Delete. The ORM provides methods for each operation, with different trade-offs between convenience, performance and safety.

**Topics to cover:**
- **Create:** `create()`, `save()`, `get_or_create()`, `update_or_create()`, `bulk_create()`
- **Read:** `get()`, `filter()`, `all()`, `values()`, `values_list()`
- **Update:** `update()`, `save()`, `bulk_update()`
- **Delete:** `delete()`, bulk deletion, cascade deletion
- Understanding `DoesNotExist` and `MultipleObjectsReturned`

### Create

```python
book = Book.objects.create(title="Django Basics", price=450)   # creates and saves
book = Book(title="Django Basics", price=450)
book.save()                                                     # insert if no pk, update if pk exists

obj, created = Book.objects.get_or_create(
    title="Django Basics",
    defaults={"price": 450},
)

obj, created = Book.objects.update_or_create(
    title="Django Basics",
    defaults={"price": 500},
)

Book.objects.bulk_create([
    Book(title="Book A", price=300),
    Book(title="Book B", price=350),
], batch_size=500)
```

- `create()` is a convenience wrapper around constructing and saving a model.
- `save()` inserts a new row when the instance has no primary key and updates the existing row otherwise. `save(update_fields=["price"])` writes only listed fields.
- `get_or_create()` looks up by the non-default arguments; if not found, it creates a row using those arguments plus `defaults`. Returns `(object, created_bool)`. Under concurrency a unique constraint can raise `IntegrityError`; handle it and retry if needed.
- `update_or_create()` finds by the lookup arguments and updates with `defaults`, or creates a new object if none exists. Returns `(object, created_bool)`.
- `bulk_create()` inserts many objects in fewer queries. It does not call `save()` or `pre_save`/`post_save` signals for each object, and model validation is not run. Use it for imports/large batches.

### Read

Use `get()` for one object (unique lookup), `filter()` for matching rows, `all()` for everything, and `values()` / `values_list()` when you want dictionaries or tuples instead of model instances. `values()` and `values_list()` are covered in more detail in section 35.

### Update

```python
Book.objects.filter(is_published=False).update(is_published=True)

book = Book.objects.get(pk=1)
book.price = 475
book.save(update_fields=["price"])

Book.objects.bulk_update(books, ["price"], batch_size=500)
```

- `QuerySet.update(**kwargs)` runs a single SQL `UPDATE`, returns the number of rows changed, and does **not** call each model's `save()` or `pre_save`/`post_save` signals. It is efficient for bulk changes. It also bypasses `auto_now` fields unless those fields are included explicitly.
- `instance.save()` runs model logic and signals. Without `update_fields`, it writes all fields; with `update_fields`, only those columns are updated.
- `bulk_update()` updates many existing objects in batches. Every object must have a primary key; list the fields to update. It is much faster than calling `save()` in a loop for many rows.
- For concurrent changes, avoid read-modify-save races; use `F()` expressions (section 32) or transactions and row locks (section 41).

### Delete

```python
book.delete()                         # deletes one object
Book.objects.filter(price__lt=100).delete()   # bulk delete
```

- `obj.delete()` and `QuerySet.delete()` return a tuple: total number of objects deleted and a dictionary with counts per model type.
- **Bulk deletion** runs a `DELETE` for all matching rows in the QuerySet. `QuerySet.delete()` does not call custom `delete()` methods on the model, though `pre_delete`/`post_delete` signals are sent for affected objects.
- **Cascade deletion** follows relationship `on_delete` rules. Deleting an `Author` with `Book.author = ForeignKey(Author, on_delete=models.CASCADE)` also deletes that author's books (Django collects related rows; the database cascade may also enforce it). Be careful: deleting one parent can remove many child rows. Use `PROTECT` or `SET_NULL` when that is not desired.
- Deleting a large QuerySet can be slow and lock many rows; delete in batches when needed.

### Exceptions: `DoesNotExist` and `MultipleObjectsReturned`

```python
try:
    book = Book.objects.get(title="Django Basics")
except Book.DoesNotExist:
    book = None
except Book.MultipleObjectsReturned:
    # Data/query assumption was wrong: more than one row matched.
    book = Book.objects.filter(title="Django Basics").first()
```

- `Model.DoesNotExist` (subclass of `ObjectDoesNotExist`) is raised by `get()` when no row matches.
- `Model.MultipleObjectsReturned` is raised by `get()` when more than one row matches. Ensure the lookup is unique or use `filter().first()` if "maybe one" is acceptable.
- `get_or_create()` can also raise `MultipleObjectsReturned` if the lookup arguments match several rows.

**Study task:** write one script or shell session that performs create, read, update and delete on `Book`; test `get()` with zero and multiple matches; compare query counts for `bulk_create()` versus creating in a loop.

---

## 31. ORM Lookups ⭐⭐⭐⭐⭐

**Plain-language idea:** lookups are the conditions you use with `filter()`, `exclude()` and `get()`. The syntax is `field__lookup=value`; double underscores also follow relationships.

**Topics to cover:**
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

### Lookup reference

```python
# exact / iexact
Book.objects.filter(title__exact="Django Basics")
Book.objects.filter(title__iexact="django basics")       # case-insensitive exact

# contains / icontains
Book.objects.filter(title__contains="Django")
Book.objects.filter(title__icontains="django")           # case-insensitive substring

# starts / ends
Book.objects.filter(title__startswith="Django")
Book.objects.filter(title__istartswith="django")
Book.objects.filter(title__endswith="Basics")
Book.objects.filter(title__iendswith="basics")

# membership
Book.objects.filter(id__in=[1, 2, 3])
Book.objects.filter(author__in=Author.objects.filter(name__icontains="ali"))

# comparisons and range
Book.objects.filter(price__gt=500)
Book.objects.filter(price__gte=500)
Book.objects.filter(price__lt=500)
Book.objects.filter(price__lte=500)
Book.objects.filter(price__range=(200, 500))             # inclusive endpoints

# NULL checks
Book.objects.filter(published_on__isnull=True)
Book.objects.filter(published_on__isnull=False)

# regex awareness
Book.objects.filter(title__regex=r"^Django")
Book.objects.filter(title__iregex=r"^django")
```

- If you omit the lookup, Django assumes `exact`: `title="Django Basics"` is the same as `title__exact="Django Basics"`.
- The `i` prefix means **case-insensitive** (`iexact`, `icontains`, `istartswith`, `iendswith`, `iregex`). Case sensitivity is controlled by the database; PostgreSQL behaves differently from some MySQL collations, and SQLite `LIKE` is case-insensitive for ASCII by default while `contains` uses `LIKE`.
- `contains` / `icontains` translate to `LIKE '%value%'`; the leading `%` means a normal B-tree index usually cannot speed up the search. `startswith` (`LIKE 'value%'`) can use an index on some databases.
- `range` includes both endpoints. `in` accepts a list, tuple or another QuerySet; an empty `in` list returns no rows.
- `isnull=True` checks for database `NULL`; never use `field=None` when you mean `IS NULL`? Actually Django translates `field__isnull=True` explicitly; `field=None` is treated as `IS NULL` for exact, but `__isnull` is clearer and supports both True/False.
- `regex` / `iregex` run database-specific regular expressions. They are powerful but usually slow, vary across databases, and can be abused with expensive patterns. Use them rarely and test performance.
- **Filtering across relationships:** use `__` to traverse a relationship:
  ```python
  Book.objects.filter(author__name__icontains="ali")
  Author.objects.filter(books__price__gt=500).distinct()
  Book.objects.filter(author__profile__city="Kochi")
  ```
  The first query filters books by their author's name. The second goes in reverse from authors to books and uses `.distinct()` because one author with several matching books would otherwise appear more than once. The third traverses two levels.
- **Date lookups** on `DateField` / `DateTimeField`:
  ```python
  Book.objects.filter(published_on__year=2024)
  Book.objects.filter(published_on__month=1)
  Book.objects.filter(published_on__day=15)
  Book.objects.filter(published_on__date=date(2024, 1, 15))
  Book.objects.filter(published_on__week_day=2)   # 1=Sunday, 2=Monday, ..., 7=Saturday
  ```
  Django also provides transforms such as `__iso_year`, `__quarter` and `__week`, plus time parts such as `__hour` for `DateTimeField`. For timezone-aware `DateTimeField`, date lookups convert using the current timezone; keep `USE_TZ` and `TIME_ZONE` consistent.

**Study task:** for each lookup category, write one query and predict the SQL. Then create an author with two matching books and test reverse filtering with and without `.distinct()`.

---

## 32. `Q()` and `F()` ⭐⭐⭐⭐⭐

**Plain-language idea:** `Q()` builds complex boolean conditions (OR, NOT, combined conditions). `F()` refers to a database column so calculations and comparisons happen inside the database instead of in Python.

**Topics to cover:**
- **`Q` objects:** complex conditions, AND, OR, NOT, `Q(...) | Q(...)`, `Q(...) & Q(...)`, `~Q(...)`, combining queries
- **`F` expressions:** comparing fields on the same model, incrementing/decrementing fields in the database, avoiding race conditions with database-side updates

### `Q` objects

Normal keyword arguments in `filter()` are joined with AND. Use `Q` when you need OR, NOT, or explicit combinations.

```python
from django.db.models import Q

# OR
Book.objects.filter(Q(price__gt=500) | Q(is_published=False))

# AND
Book.objects.filter(Q(price__gt=500) & Q(is_published=True))

# NOT
Book.objects.filter(~Q(title__icontains="draft"))

# Combine with normal keyword arguments
Book.objects.filter(Q(price__gt=500) | Q(is_published=False), author__name="Alice")

# Exclude a combined condition
Book.objects.exclude(Q(price__lt=100) | Q(is_published=False))
```

- `|` means OR, `&` means AND, `~` means NOT.
- **Operator precedence:** `&` binds tighter than `|` in Python, so add parentheses when mixing them: `Q(a) | (Q(b) & Q(c))`.
- `Q` objects can be stored in variables and reused or combined, which keeps complex filters readable.
- Passing multiple positional `Q` arguments to `filter()` ANDs them together. Keyword arguments must come after positional arguments in Python syntax.
- Watch out when filtering across **multi-valued relationships**: one `filter()` call applies conditions to the same related object (for a given join), while chaining `.filter()` calls can match different related rows. Test with real data when the condition spans a reverse FK or many-to-many relation.

### `F` expressions

`F("field")` means "the value of this column in the database right now", not a Python value. It lets the database compare columns and perform arithmetic atomically.

```python
from django.db.models import F, Q

Product.objects.filter(Q(price__gt=100) | Q(stock__lt=5))
Product.objects.filter(price__gt=F("cost"))
Product.objects.filter(pk=1).update(views=F("views") + 1)
```

**Why `F()` matters:**
- **Field comparison:** `filter(price__gt=F("cost"))` checks `price > cost` on every row inside SQL. You cannot do this reliably by fetching rows and comparing in Python for a filter.
- **Atomic updates:** `views=F("views") + 1` generates `UPDATE ... SET views = views + 1 WHERE id = 1`. The database reads, increments and writes in one atomic operation. Two concurrent requests will both increment correctly.
- **Avoiding lost updates/race conditions:** doing `obj.views += 1; obj.save()` reads the value into Python, then writes it back. If two requests read the same old value, one increment is lost. `F()` avoids that read-modify-write gap.
- After a database-side update, refresh your Python object with `obj.refresh_from_db()` if you need to display the new value.
- `F()` also works inside `annotate()` and arithmetic expressions: `Book.objects.annotate(discounted=F("price") - F("discount"))`.

**Study task:** write a query with mixed `&` and `|`, then write one with and without parentheses to see the difference. Create a counter field and run concurrent increments (or inspect the SQL) to compare `F()` update with Python read-modify-save.

---

## 33. ORM Relationships ⭐⭐⭐⭐⭐

**Plain-language idea:** relationships tell the database how rows in one table connect to rows in another. Django offers one-to-one, many-to-one (`ForeignKey`), and many-to-many fields, and lets you query across them in both directions.

**Topics to cover:**
- One-to-One (`OneToOneField`)
- ForeignKey (many-to-one)
- Many-to-Many (`ManyToManyField`)
- `related_name` and `related_query_name`
- Forward and reverse relationships
- Relationship traversal and double-underscore lookups
- `on_delete` options: `CASCADE`, `PROTECT`, `SET_NULL`, `SET_DEFAULT`, `DO_NOTHING`, `RESTRICT`
- Querying related objects
- Nested relationship queries

### Relationship types

```python
from django.db import models


class Author(models.Model):
    name = models.CharField(max_length=100)


class Profile(models.Model):
    author = models.OneToOneField(Author, on_delete=models.CASCADE, related_name="profile")
    city = models.CharField(max_length=100)


class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")
    price = models.DecimalField(max_digits=8, decimal_places=2)


class Tag(models.Model):
    name = models.CharField(max_length=50)


class Article(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(Tag, related_name="articles")
```

- **`OneToOneField`:** one row matches at most one row on the other side. It is a `ForeignKey` with a `UNIQUE` constraint. Example: one `Author` has one `Profile`. Forward: `author.profile`; reverse: `profile.author`. Accessing a missing reverse one-to-one raises `RelatedObjectDoesNotExist`; check with `hasattr` or catch the exception.
- **`ForeignKey`:** many rows point to one parent row. Put the field on the "many" side: many `Book` rows point to one `Author`. Django automatically creates an index on the FK column. Forward: `book.author`; reverse manager: `author.books` (because `related_name="books"`).
- **`ManyToManyField`:** many rows match many rows. Django creates a junction table behind the scenes (or use `through=` for a custom junction model with extra fields). Both sides get managers supporting `.add()`, `.remove()`, `.clear()`, `.set()` and `.all()`.
  ```python
  article = Article.objects.get(pk=1)
  tag = Tag.objects.get(pk=2)
  article.tags.add(tag)
  article.tags.remove(tag)
  article.tags.set([tag])          # replaces the whole set
  article.tags.all()
  ```
  For a self-referential many-to-many (for example users following users), set `symmetrical=False` if the relationship is not symmetric.

### `related_name` and `related_query_name`

- **`related_name`** sets the name of the reverse accessor on the target model. With `Book.author = ForeignKey(Author, related_name="books")`, you can write `author.books.all()`. It also becomes the default name used in reverse query lookups: `Author.objects.filter(books__title__icontains="django")`.
- **`related_query_name`** sets the name used specifically in query lookups when you want it different from `related_name` (for example `related_name="books", related_query_name="book"` lets you query `Author.objects.filter(book__title="...")` while still using `author.books` in Python).
- If you do not set `related_name`, the reverse accessor defaults to `modelname_set` (for example `author.book_set`), while query lookups use the lowercase model name (`book__title`).
- Setting `related_name="+"` disables the reverse accessor.

### Forward and reverse relationships

- **Forward** means following the field you declared: `book.author`, `profile.author`, `article.tags`.
- **Reverse** means going from the target back to the source: `author.books`, `author.profile`, `tag.articles`, or `author.book_set` without a custom `related_name`.
- Forward FK/OneToOne access returns one object (or raises `DoesNotExist`/`RelatedObjectDoesNotExist` if missing). Reverse FK and M2M access returns a Manager/QuerySet you can filter, count, order and iterate.

### Relationship traversal and nested queries

```python
Book.objects.filter(author__name__icontains="ali")
Author.objects.filter(books__price__gt=500).distinct()
Book.objects.filter(author__profile__city="Kochi")
Article.objects.filter(tags__name__in=["django", "python"]).distinct()
```

Use double underscores in lookups to cross relationships. Reverse joins across multi-valued relationships can produce duplicate parent rows; add `.distinct()` when needed. Nested Python access such as `book.author.profile` also works but can cause extra queries in loops (section 34).

### `on_delete` options

`on_delete` controls what happens to child rows when the referenced parent is deleted:

| Option | Behaviour |
|---|---|
| `CASCADE` | Delete all child rows that reference the deleted parent. |
| `PROTECT` | Prevent deleting the parent and raise `ProtectedError` while children still reference it. |
| `SET_NULL` | Set the child's foreign key to `NULL`. The field must have `null=True`. |
| `SET_DEFAULT` | Set the child's foreign key to its default. The field must have a `default`. |
| `DO_NOTHING` | Django does nothing; the database may reject the delete or leave broken references if constraints are absent. Avoid unless you really mean it. |
| `RESTRICT` | Prevent deleting the parent and raise `RestrictedError`; similar to `PROTECT` but with additional nuance when related objects are deleted in the same operation. |

**Study task:** create `Author`, `Profile`, `Book` and `Tag`; test forward and reverse access for all three relationship types; query across two levels with `__`; delete an author with `CASCADE` and test `PROTECT`/`SET_NULL` in a separate model.

## 34. `select_related()` vs `prefetch_related()` ⭐⭐⭐⭐⭐

**Plain-language idea:** accessing a related object inside a loop can run one query for every row — the **N+1 query problem**. `select_related()` joins single-valued relations in the same SQL query; `prefetch_related()` runs an extra query for multi-valued relations and joins the results in Python.

**Topics to cover:**
- **`select_related()`:** SQL JOIN-based optimization, works with ForeignKey and OneToOne, reduces queries, avoids N+1 for forward relations
- **`prefetch_related()`:** separate query + Python-level joining, works with ManyToMany and reverse ForeignKey, `Prefetch()` object for custom QuerySets, nested prefetching
- **N+1 Query Problem:** what is N+1, why it happens, detecting N+1 (Django Debug Toolbar, query counts), fixing N+1 with `select_related()` / `prefetch_related()`
- Master the difference between `select_related()` and `prefetch_related()`.

### `select_related()`

`select_related()` asks Django to include related single-valued objects in the main `SELECT` using a SQL `JOIN`. It works with `ForeignKey` and `OneToOneField` (forward relations), and can follow nested relations such as `"author__profile"`.

```python
# Without select_related: one query for books, then one author query per book
for book in Book.objects.all():
    print(book.title, book.author.name)

# With select_related: usually one query total (a JOIN)
for book in Book.objects.select_related("author", "author__profile"):
    print(book.title, book.author.name, book.author.profile.city)
```

- Reduces many small queries to one join query.
- Only works for single-valued forward relationships. You cannot use it for reverse `ForeignKey` managers or `ManyToManyField` because a SQL JOIN would multiply the parent row.
- The join can make each row wider and more expensive if you include many relations or large text columns. Select only what you need.
- `select_related(None)` clears any earlier `select_related` calls on that QuerySet.

### `prefetch_related()`

`prefetch_related()` first runs the main query, then runs a separate query for each prefetch lookup and stitches the results together in Python. It works with `ManyToManyField`, reverse `ForeignKey` managers, and also single-valued relations (though `select_related()` is often better for forward FK/OneToOne).

```python
# 1 query for authors + 1 query for all their books = 2 queries total
for author in Author.objects.prefetch_related("books"):
    print(author.name, [book.title for book in author.books.all()])

# Nested prefetching
authors = Author.objects.prefetch_related("books__tags")

# Custom prefetch QuerySet and custom attribute
from django.db.models import Prefetch

authors = Author.objects.prefetch_related(
    Prefetch(
        "books",
        queryset=Book.objects.filter(is_published=True).order_by("-price"),
        to_attr="published_books",
    )
)
for author in authors:
    print(author.name, [book.title for book in author.published_books])
```

- Plain `prefetch_related("books")` uses `Book.objects.all()` for the related query. Use `Prefetch("books", queryset=...)` when you need filtering, ordering or `select_related` on the prefetched objects.
- `to_attr="published_books"` stores the prefetched result as a Python list on that attribute instead of using the related manager (useful for custom filtered lists).
- Prefetching can be nested: `"books__tags"` prefetches books, then each book's tags using additional queries.
- **Important:** filtering or ordering the parent QuerySet in a way that touches the prefetched relation after `prefetch_related()` can create a new QuerySet and bypass the prefetch cache. Put filtering for related objects inside the `Prefetch(queryset=...)`.
- Prefetching everything can be wasteful too; only prefetch data you actually use in the view/template/serializer.

### The N+1 query problem

**What it is:** suppose you load 100 authors with 1 query, then inside a loop access `author.books.all()` for each author. That runs 1 query for the authors plus 100 more queries for books = **101 queries** (N+1 where N=100). If each book accesses its author or tags, the query count can grow even further.

**Why it happens:** related objects are lazy. Django does not fetch `author.books` until you access it. A loop over parents makes that lazy access run once per parent.

**How to detect it:**
- **Django Debug Toolbar:** open a page and check the SQL panel; repeated similar queries are a strong sign.
- **Query count in tests:** `with self.assertNumQueries(2): ...` documents and enforces the expected count.
- **Manual capture:** use `CaptureQueriesContext` or enable `DEBUG=True` and inspect `connection.queries`.

```python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as ctx:
    authors = list(Author.objects.all()[:3])
    for author in authors:
        list(author.books.all())
print(len(ctx.captured_queries))   # reveals the N+1 pattern
```

**How to fix it:**
- For forward `ForeignKey` / `OneToOne` access (`book.author`, `profile.author`, nested `book.author.profile`), use `select_related(...)`.
- For reverse FK and M2M access (`author.books`, `article.tags`), use `prefetch_related(...)` (or `Prefetch(...)` for custom filtering).
- For derived pages or serializers, also consider `values()`, annotations, or customizing related querysets; the goal is that the number of queries stays constant as the number of parent rows grows.

**Master the difference:** `select_related` = one SQL JOIN for single-valued forward relations; `prefetch_related` = separate queries + Python joining for multi-valued/reverse relations (and any relation where a JOIN would duplicate rows).

**Study task:** create 5 authors with 3 books each. Loop over authors and access books while counting queries. Fix it with `prefetch_related("books")` and verify the count stays at 2 no matter how many authors you add. Do the same for `Book.objects.select_related("author")`.

---

## 35. ORM Values & Result Formatting ⭐⭐⭐⭐

**Plain-language idea:** sometimes you do not need full model objects; you just need dictionaries, tuples or plain values for a report, API response or lookup table. These methods return lighter data and let you control memory use.

**Topics to cover:**
- `values()`
- `values_list()`
- `flat=True`
- `distinct()`
- Converting QuerySets to dictionaries/lists
- `in_bulk()`
- `iterator()` for memory efficiency

### `values()` and `values_list()`

```python
# List of dictionaries
Book.objects.values("id", "title", "price")
# [{'id': 1, 'title': 'Django Basics', 'price': Decimal('450.00')}, ...]

# List of tuples
Book.objects.values_list("title", "price")
# [('Django Basics', Decimal('450.00')), ...]

# Single column as flat values
Book.objects.values_list("title", flat=True)
# ['Django Basics', ...]
```

- `values(*fields)` returns a QuerySet of dictionaries. `values()` without arguments returns all fields. You can also pass expressions/annotations and follow relationships with `author__name`.
- `values_list(*fields)` returns a QuerySet of tuples in the order you list fields.
- `flat=True` returns single values instead of one-element tuples. It only makes sense when exactly one field is selected. `values_list("title", flat=True)` returns `['Django Basics', ...]`.
- `values_list(..., named=True)` returns named tuples, which allow attribute access while staying lightweight.
- `values()` / `values_list()` skip model instance creation and can be much faster for read-only lists. They do **not** give you model methods, `save()`, or automatic prefetch behavior; use them when the data shape fits the task.

### `distinct()`

```python
Book.objects.values_list("author__name", flat=True).distinct()
Author.objects.filter(books__price__gt=500).distinct()
```

- `distinct()` removes duplicate rows from the result, like SQL `DISTINCT`.
- Use it after joining across multi-valued relations, where one parent can appear multiple times.
- On PostgreSQL you can pass field names (`distinct("field")`, `DISTINCT ON`), but that is database-specific and interacts with ordering. For portable code, prefer `values(...).distinct()` or restructure the query.
- Calling `distinct()` on a QuerySet with `order_by()` on another field can produce surprising results on some databases; keep ordering fields consistent with what you expect.

### Converting to dictionaries and lists

```python
# List of dicts
rows = list(Book.objects.values("id", "title", "price"))

# List of names
names = list(Book.objects.values_list("title", flat=True))

# Dictionary keyed by ID
title_by_id = dict(Book.objects.values_list("id", "title"))

# in_bulk: dictionary mapping primary key -> model instance
books_by_id = Book.objects.in_bulk([1, 2, 3])
all_books_by_id = Book.objects.in_bulk()    # all objects, one query
```

- `in_bulk(id_list)` returns a dictionary mapping each primary key to the model instance. It is a single query for a set of IDs and is convenient for lookups; missing IDs are simply absent from the dictionary. It can also take a unique field name (`in_bulk(ids, field_name="slug")`) instead of the primary key.

### `iterator()` for memory efficiency

```python
for book in Book.objects.iterator(chunk_size=2000):
    process(book)
```

- Normal QuerySet iteration caches every model instance in memory. `iterator()` fetches rows in chunks from the database and does not keep the full QuerySet cache, which is important for exporting or processing very large tables.
- `iterator()` is a one-pass stream: once exhausted, you cannot re-iterate it. Use it when you only need one pass, not when you need indexing, `len()`, repeated loops, or random access.
- If you combine `iterator()` with `prefetch_related()`, provide `chunk_size` so Django can prefetch per chunk.

**Study task:** take a QuerySet of books and express the same result as model instances, `values()`, `values_list(flat=True)`, a Python `dict`, and `in_bulk()`. Use `iterator()` to print rows and explain when each form is appropriate.

---

## 36. Aggregation & Annotation ⭐⭐⭐⭐⭐

**Plain-language idea:** `aggregate()` calculates one summary value over the whole QuerySet. `annotate()` adds a calculated value to each row (or to each group when combined with `values()`).

**Topics to cover:**
- `aggregate()` — whole QuerySet
- `annotate()` — per-row calculation
- Aggregation functions: `Count`, `Sum`, `Avg`, `Min`, `Max`
- Grouping with `values().annotate()`
- `Count` on related objects and `distinct=True`
- Filtering on annotations
- **Practical:** count total users, count related objects per row, average/highest/lowest price, annotated related counts

### `aggregate()` — summary over the whole QuerySet

`aggregate()` is a terminal operation that returns a dictionary, not a QuerySet. It computes one value for all rows matching the QuerySet.

```python
from django.db.models import Count, Sum, Avg, Min, Max

Book.objects.aggregate(
    total_books=Count("id"),
    total_price=Sum("price"),
    average_price=Avg("price"),
    highest_price=Max("price"),
    lowest_price=Min("price"),
)
# {'total_books': 10, 'total_price': Decimal('...'), 'average_price': ..., ...}

# Count total users
User.objects.aggregate(total_users=Count("id"))
# Or simply:
User.objects.count()
```

- `Count("id")` counts rows; `Count("field")` ignores `NULL` values in that field; `Count("*")` is not the Django style — use `Count("id")` or `Count("pk")`.
- On an empty QuerySet, `Count` returns 0 while `Sum`, `Avg`, `Min`, `Max` return `None`.
- You can rename aliases freely; without aliases, keys look like `price__avg`, `price__max`, etc.

### `annotate()` — per-row calculations

`annotate()` returns a QuerySet where each object gets an extra attribute (or each dictionary gets an extra key when used with `values()`).

```python
# Per-row expression
Book.objects.annotate(discounted_price=F("price") * Decimal("0.9"))

# Count related books per author (one row per author)
Author.objects.annotate(book_count=Count("books"))

# Read the annotation on each object
for author in Author.objects.annotate(book_count=Count("books")):
    print(author.name, author.book_count)
```

### Grouping with `values().annotate()`

`values()` selects grouping columns, and `annotate()` computes aggregates for each group:

```python
# Average book price per author
Book.objects.values("author").annotate(
    avg_price=Avg("price"),
    highest_price=Max("price"),
    lowest_price=Min("price"),
)

# Include a readable author name by traversing the relation
Book.objects.values("author__name").annotate(avg_price=Avg("price"))

# Count books per publication year
Book.objects.values("published_on__year").annotate(total=Count("id"))
```

Think of it as SQL: `values(...)` establishes the `GROUP BY` columns, and the aggregates are calculated for each group. If you call `annotate()` without `values()`, Django groups by all fields of the model, giving one annotated row per model object.

### `Count` on related objects and `distinct=True`

Joins across multiple relationships can multiply rows, causing `Count` to overcount. Use `distinct=True` when counting related rows:

```python
Author.objects.annotate(
    num_books=Count("books", distinct=True),
    num_tags=Count("books__tags", distinct=True),
)
```

- If multiple joins are involved, each author's books may appear once per tag; `distinct=True` counts distinct related IDs instead of duplicated join rows.
- `Count("books")` on a single reverse FK without extra joins usually does not need `distinct=True`, but adding it is safe when duplicates are possible.

### Filtering on annotations

```python
# Authors with more than one book
Author.objects.annotate(book_count=Count("books")).filter(book_count__gt=1)

# Books priced above the average price book (using a subquery-style annotation is covered in section 39;
# often simpler: compute the average first or use a Subquery)
from django.db.models import Avg
avg = Book.objects.aggregate(avg=Avg("price"))["avg"]
Book.objects.filter(price__gt=avg)
```

- Filters placed **before** `annotate()` restrict the rows that go into the aggregate; filters placed **after** `annotate()` on an aggregate filter the groups/results.
- `filter(book_count__gt=1)` after `annotate(book_count=Count("books"))` becomes a `HAVING`-style condition on the group. Test the generated SQL to confirm.
- Some complex aggregate filters cannot be expressed in a single `filter()` after `annotate()`; use a subquery (`pk__in=...`) or a `Subquery` annotation if Django/DB raises an error. Keep queries simple and test against real data.

**Practical checklist from the roadmap:**
- Count total users: `User.objects.count()` or `aggregate(total=Count("id"))`.
- Count related objects per row: `Author.objects.annotate(book_count=Count("books"))`.
- Average/highest/lowest price: `Book.objects.aggregate(avg=Avg("price"), high=Max("price"), low=Min("price"))`.
- Annotated related counts: `Author.objects.annotate(book_count=Count("books", distinct=True))`.

**Study task:** create two authors where one has multiple books and books have tags; annotate book counts and tag counts, then filter to authors with at least one book. Compare with the equivalent SQL `GROUP BY` query.

---

## 37. Ordering & ORM Transforms ⭐⭐⭐⭐⭐

**Plain-language idea:** ordering controls the order of rows. A **transform** converts a field's value before a lookup runs — for example lowercasing text, extracting a year from a date, or measuring string length.

**Topics to cover:**
- `order_by()`, ascending and descending (`-field`)
- Multiple ordering fields
- Dynamic ordering
- `latest()`, `earliest()`
- Finding the latest/oldest record
- **ORM Transforms:** what is a transform, transform vs lookup, string transforms (`__lower`, `__upper`, `__length`), date/time transforms (`__year`, `__month`, `__date`), numeric transforms, chaining transforms, using transforms in filters and annotations

### Ordering

```python
Book.objects.order_by("title")                    # ascending
Book.objects.order_by("-price")                   # descending
Book.objects.order_by("author__name", "-price")   # multiple fields, left to right
Book.objects.order_by()                           # clear default ordering
Book.objects.filter(is_published=True).order_by(F("price").desc(nulls_last=True))
```

- Prefix a field with `-` for descending. Multiple fields are applied in order: first by author, then by price for ties.
- Ordering by a related field uses `__` (`author__name`).
- **Dynamic ordering from user input:** never pass a raw user string directly into `order_by()` without validation. Validate against an allowlist, for example:
  ```python
  sort = request.GET.get("sort", "title")
  allowed = {"title", "-title", "price", "-price", "published_on", "-published_on"}
  ordering = sort if sort in allowed else "title"
  books = Book.objects.order_by(ordering)
  ```
- `Meta.ordering` sets a model's default order, and `order_by()` overrides it for a query. Default ordering on every query has a small cost; remove it when not needed.

**`latest()` and `earliest()`:**

```python
Book.objects.latest("published_on")    # most recent by published_on
Book.objects.earliest("published_on")  # oldest by published_on
Book.objects.order_by("-published_on").first()  # same idea, returns None if empty
Book.objects.order_by("published_on").first()
```

- `latest(field)` and `earliest(field)` return one model object and raise `DoesNotExist` if the QuerySet is empty; `first()` returns `None` instead.
- If you omit the field, Django uses `Meta.get_latest_by`; if that is not set, Django raises `ValueError` asking for fields or `get_latest_by`.
- `latest()`/`earliest()` are convenience shortcuts around ordering by the field; use `.order_by(...).first()` when you want `None` on empty results.

### ORM Transforms

**Transform vs lookup:**
- A **transform** preprocesses a field value before comparing. For example `title__lower` converts the title to lowercase, then a lookup compares it.
- A **lookup** is the final condition: `__exact`, `__icontains`, `__gt`, `__startswith`, etc.
- Syntax: `field__transform1__transform2__lookup=value`.

**String transforms:**

```python
Book.objects.filter(title__lower__startswith="django")
Book.objects.filter(title__upper="DJANGO BASICS")
Author.objects.filter(name__length__gt=5)
Book.objects.filter(title__lower__contains="python")
```

- `__lower` and `__upper` convert text case.
- `__length` measures string length; combine it with numeric lookups such as `__gt`, `__lt`, `__gte`.
- These generate database functions such as `LOWER(...)`, `UPPER(...)`, `LENGTH(...)`. If a column is indexed, wrapping it in a function usually prevents a normal index from being used unless you add an expression index.

**Date/time transforms:**

```python
Book.objects.filter(published_on__year=2024)
Book.objects.filter(published_on__month=1)
Book.objects.filter(published_on__date=date(2024, 1, 15))
Book.objects.filter(created_at__year=2024, created_at__month=1)
Event.objects.filter(starts_at__date__year=2024)
```

- `__year`, `__month`, `__day`, `__date`, `__week_day` are date-aware lookups/transforms. `__date` extracts the date part from a `DateTimeField`; `__hour`, `__minute`, `__second` extract time parts.
- Chaining transforms (for example a date transform followed by `__year`) lets you narrow a timestamp to a day or year without raw SQL.

**Numeric transforms:**

Django's built-in numeric support is mostly through expression functions such as `Abs`, `Ceil`, `Floor`, `Round` (availability depends on Django version/database) and custom `Transform` classes. Use `F()` expressions and database functions (section 38) for arithmetic, and define a custom transform only when you need a reusable field transformation that SQL can execute.

**Using transforms in filters and annotations:**

```python
# Filter with a transform
Book.objects.filter(title__lower__startswith="django")

# Annotate with equivalent expression functions
from django.db.models.functions import Lower, Length, ExtractYear
Book.objects.annotate(
    lower_title=Lower("title"),
    title_length=Length("title"),
    published_year=ExtractYear("published_on"),
)
```

In filters, lowercase transform names such as `__lower` are used inside lookups. In `annotate()`, import expression classes such as `Lower`, `Length` and `ExtractYear` to add computed columns.

**Study task:** order books by author then descending price; implement a validated dynamic sort parameter; get the latest and oldest book; filter titles by lowercase prefix and by minimum length; annotate lowercase title and year; inspect the generated SQL.

---

## 38. ORM Expressions ⭐⭐⭐⭐

**Plain-language idea:** expressions are Python objects that represent SQL calculations. They let the database compute values, comparisons and conditionals instead of pulling every row into Python.

**Topics to cover:**
- `F()` expressions
- `Q()` objects
- `Value()`
- `Case` and `When`
- `ExpressionWrapper`
- Conditional expressions
- Database functions (`Lower`, `Upper`, `Coalesce`, `Concat`, etc.)

### `F()`, `Q()` and `Value()`

- **`F("field")`** references a column: `F("price") * F("quantity")`, `price__gt=F("cost")`, `update(views=F("views") + 1)`.
- **`Q(...)`** represents a boolean condition: `Q(price__gt=100) | Q(is_featured=True)`.
- **`Value(value)`** represents a literal constant inside an SQL expression. Use it when mixing constants with fields or database functions:
  ```python
  from django.db.models import F, Value
  from django.db.models.functions import Concat, Coalesce

  Book.objects.annotate(
      label=Concat(F("title"), Value(" ("), F("author__name"), Value(")")),
      effective_price=Coalesce("discount_price", "price"),
      tax_included=F("price") + Value("18.00"),
  )
  ```
  Sometimes `Value` needs `output_field=...` when Django cannot infer the type (for example with certain `DecimalField` arithmetic).

### `Case` and `When` (conditional expressions)

`Case` / `When` is SQL's `CASE WHEN ... THEN ... ELSE ... END`. It is useful for labels, categories and conditional calculations.

```python
from django.db.models import Case, When, Value, CharField

Book.objects.annotate(
    price_category=Case(
        When(price__lt=200, then=Value("budget")),
        When(price__lt=500, then=Value("standard")),
        default=Value("premium"),
        output_field=CharField(),
    )
)
```

- `When(condition, then=value)` checks conditions in order; the first true condition wins.
- `default=` provides the fallback value. If Django cannot infer the output type from the branches, pass `output_field` (for example `CharField()` or `DecimalField(...)`).
- Conditional expressions can also use `Q` conditions, `F` fields and aggregate expressions.

### `ExpressionWrapper`

`ExpressionWrapper` wraps an expression and lets you set its `output_field` explicitly, or combine expressions whose result type Django cannot infer.

```python
from django.db.models import F, ExpressionWrapper, DecimalField

Book.objects.annotate(
    inventory_value=ExpressionWrapper(
        F("price") * F("stock"),
        output_field=DecimalField(max_digits=12, decimal_places=2),
    )
)
```

Use it when arithmetic combines different field types (for example integer quantity × decimal price) or when Django reports a `FieldError` about mixed expression types.

### Database functions

Django exposes many SQL functions under `django.db.models.functions`:

```python
from django.db.models.functions import Coalesce, Concat, Length, Lower, Upper, Trim

Book.objects.annotate(
    lower_title=Lower("title"),
    upper_title=Upper("title"),
    title_length=Length("title"),
    display_name=Concat(Upper("author__name"), Value(" — "), Trim("title")),
    display_price=Coalesce("discount_price", "price"),
)

Book.objects.filter(title__lower__contains="django")
```

Other common function families include date/time functions (`ExtractYear`, `TruncDate`, `Now`), math functions (`Abs`, `Round`, `Sqrt`, etc., depending on Django version), and aggregate functions (`Count`, `Sum`, `Avg`, `Min`, `Max`). Function availability and SQL compatibility vary slightly across databases; test on the database you use.

**How to understand the difference:**
- `F`, `Value`, `Case`/`When`, `ExpressionWrapper` and database functions are **expressions** that produce SQL values.
- `Q` objects are **boolean conditions** used for filtering, excluding or `When` conditions.
- Use `annotate()` to add an expression to every row, `filter()` to test conditions, and `aggregate()` to summarize the whole QuerySet.

**Study task:** write an annotation that computes a discounted price, a display name using `Concat` and `Upper`, a `Case`/`When` price label, and an `ExpressionWrapper` calculation with an explicit decimal output field. Run it and inspect the SQL.

## 39. Advanced ORM ⭐⭐⭐⭐

**Plain-language idea:** advanced ORM tools let you express subqueries, existence checks and window functions inside Django queries, so the database can do complex work without fetching everything into Python.

**Topics to cover:**
- `Subquery`
- `OuterRef`
- `Exists`
- Correlated subqueries
- Window functions in Django ORM
- Database functions in annotations

### `Subquery` and `OuterRef`

A **correlated subquery** references a column from the outer query. In Django, `OuterRef("pk")` points to the outer row's primary key, and `Subquery(queryset)` embeds the inner query as a single-column, single-row value.

```python
from django.db.models import OuterRef, Subquery

# For each author, get the title of their latest book
latest_book = Book.objects.filter(author=OuterRef("pk")).order_by("-published_on")
authors = Author.objects.annotate(
    latest_book_title=Subquery(latest_book.values("title")[:1]),
)

# For each author, get their highest book price
highest_price = (
    Book.objects.filter(author=OuterRef("pk"))
    .order_by("-price")
    .values("price")[:1]
)
authors = Author.objects.annotate(
    highest_book_price=Subquery(highest_price),
)
```

- The inner QuerySet must return **one column** (`values("title")`) and **at most one row** (`[:1]`). If no row matches, the annotation is `NULL`. Wrap in `Coalesce(Subquery(...), Value("none"))` when you want a default; you may need `output_field` for explicit types.
- `OuterRef("pk")` connects the inner query to the outer `Author` row. The subquery is correlated because its result depends on which outer row is being evaluated.
- Compare this with a join + `Count`: subqueries are useful when a join would duplicate rows, when you need the "latest one" per parent, or when an aggregate across multiple relations would overcount.
- `Subquery` can also be used in `filter()` with `__in` when you need IDs or values from another query.

### `Exists`

`Exists(queryset)` returns a boolean expression: true if the subquery returns at least one row. It is often clearer and faster than counting related rows or using `IN` with a large subquery.

```python
from django.db.models import Exists, OuterRef

# Annotate every author with whether they have any books
Author.objects.annotate(
    has_books=Exists(Book.objects.filter(author=OuterRef("pk")))
)

# Keep only authors who have at least one published book
Author.objects.filter(
    Exists(Book.objects.filter(author=OuterRef("pk"), is_published=True))
)

# Keep authors with no published books
Author.objects.filter(
    ~Exists(Book.objects.filter(author=OuterRef("pk"), is_published=True))
)
```

- `Exists` produces a boolean column; filtering on it avoids duplicate rows that a join can create.
- It short-circuits once a matching row is found, which is efficient for existence checks.
- `~Exists(...)` represents `NOT EXISTS`.

### Window functions in Django ORM

Django supports SQL window functions through `Window` and functions in `django.db.models.functions`. They calculate ranks, running totals, previous/next values and similar results without collapsing rows.

```python
from django.db.models import F, Window
from django.db.models.functions import RowNumber, Rank, DenseRank, Lag, Lead

Book.objects.annotate(
    row_num=Window(
        RowNumber(),
        partition_by=[F("author_id")],
        order_by=F("price").desc(),
    ),
    price_rank=Window(
        Rank(),
        partition_by=[F("author_id")],
        order_by=F("price").desc(),
    ),
    dense_price_rank=Window(
        DenseRank(),
        partition_by=[F("author_id")],
        order_by=F("price").desc(),
    ),
    previous_price=Window(
        Lag("price"),
        partition_by=[F("author_id")],
        order_by=F("published_on"),
    ),
)
```

- `partition_by` restarts the calculation per group (like `PARTITION BY` in SQL); `order_by` defines the row order inside each window.
- `RowNumber()`, `Rank()`, `DenseRank()`, `Lag()`, `Lead()`, `FirstValue()`, `LastValue()`, `Ntile()` and other window functions mirror their SQL counterparts. Aggregate expressions such as `Sum`/`Avg` can also be wrapped with `Window` to compute running or partitioned totals.
- **Filtering caution:** SQL evaluates window functions after `WHERE`. Filtering directly on a window annotation (for example `.filter(row_num=1)`) usually generates invalid SQL because the alias/window is not available in the `WHERE` clause. For top-N-per-group results, remember how SQL requires a wrapping subquery/CTE or filter the small result in Python; use `Subquery`/raw SQL if you need the database to do the wrapping. Always inspect the generated query when using window filtering.
- Window functions are powerful for rankings and running totals and often clearer than multiple self-joins or correlated subqueries.

### Database functions in annotations

Database functions are covered in section 38; combine them with annotations for reusable calculated columns:

```python
from django.db.models.functions import Lower, Length, Coalesce, Concat
from django.db.models import Value

Author.objects.annotate(
    name_length=Length("name"),
    lower_name=Lower("name"),
    display=Concat("name", Value(" (author)")),
)
```

**Study task:** annotate each author with their latest book's title and a boolean `has_books`; write a query using `Exists` instead of a join; add window ranks per author and inspect the SQL. Explain why `Subquery` needs `[:1]`.

---

## 40. Raw SQL with Django ⭐⭐⭐⭐

**Plain-language idea:** the ORM handles ordinary queries well, but sometimes you need to write SQL directly. Django lets you run raw SQL through `Model.objects.raw()` or a database cursor — as long as you use **parameterized queries** and know when the ORM is still the better choice.

**Topics to cover:**
- ORM vs raw SQL
- When raw SQL is useful
- `Model.objects.raw()`
- `connection.cursor()`
- Parameterized queries
- SQL injection prevention
- When ORM is preferable

### ORM vs raw SQL

| Use the ORM when... | Consider raw SQL when... |
|---|---|
| Doing normal CRUD, filters, relationships, migrations | Writing complex reports with CTEs, window functions, or database-specific SQL |
| You want portability across databases | You need a feature the ORM cannot express cleanly |
| You want automatic escaping/parameterization | You need a carefully tuned bulk/analytical query the ORM makes awkward or slow |
| You want model validation, signals and relationships handled for you | You are maintaining a legacy schema or doing database-specific maintenance |

Raw SQL is a tool, not a failure. The important rules are: **parameterize values**, **do not concatenate user input**, **know the actual table/column names**, and **test the query**.

### `Model.objects.raw()`

`raw()` runs a raw `SELECT` and returns a `RawQuerySet` that yields model instances.

```python
books = Book.objects.raw(
    "SELECT id, title, price FROM catalog_book WHERE price > %s",
    [500],
)
for book in books:
    print(book.title, book.price)
```

- The SQL must include the model's primary key column (usually `id`). Without it, Django raises `InvalidQuery` because it cannot map rows to model instances.
- Use `%s` placeholders and pass parameters in a list/tuple. Never use f-strings or `%` formatting with user values.
- Table names must match the real table (`catalog_book` for an app named `catalog`; check `Book._meta.db_table` if unsure).
- `raw()` returns model instances, but fields not selected are deferred: accessing a missing field may trigger an extra query. It is lazy and supports iteration/indexing, but it does not support normal QuerySet chaining like `.filter()` or `.order_by()`.
- Use `Book.objects.raw(...)` for a quick custom read; use `connection.cursor()` when you need arbitrary SQL or non-model results.

### `connection.cursor()`

```python
from django.db import connection

# Read rows
with connection.cursor() as cursor:
    cursor.execute(
        "SELECT id, title, price FROM catalog_book WHERE price > %s",
        [500],
    )
    rows = cursor.fetchall()       # list of tuples
    for row in rows:
        print(row)

# Write inside a transaction
from django.db import transaction

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "UPDATE catalog_book SET price = %s WHERE id = %s",
            [500, 1],
        )
```

- Always use `with connection.cursor() as cursor:` (or close it in `finally`) so the cursor is released.
- `cursor.fetchone()` returns one tuple or `None`; `cursor.fetchall()` returns all remaining rows; `cursor.rowcount` tells how many rows a write affected.
- Convert rows to dictionaries if you need column names:
  ```python
  with connection.cursor() as cursor:
      cursor.execute("SELECT id, title FROM catalog_book LIMIT 5")
      columns = [col[0] for col in cursor.description]
      rows = [dict(zip(columns, row)) for row in cursor.fetchall()]
  ```
- Wrap multiple writes that must succeed together in `transaction.atomic()`. Without an explicit transaction, Django's default autocommit mode commits each statement individually.
- For multiple databases, use `connections["default"]` or the configured alias.

### Parameterized queries and SQL injection prevention

Unsafe:

```python
# NEVER do this with user input
title = request.GET["title"]
cursor.execute(f"SELECT * FROM catalog_book WHERE title = '{title}'")
```

If `title` is `' OR '1'='1`, the SQL becomes `... WHERE title = '' OR '1'='1'`, returning every row. An attacker can also inject `; DROP TABLE ...` or other statements depending on the driver/database.

Safe:

```python
cursor.execute("SELECT * FROM catalog_book WHERE title = %s", [title])
```

- The driver sends the SQL template and the values separately, so the value is treated only as data, never as SQL syntax.
- Placeholders: `%s` for psycopg/PostgreSQL, `?` for sqlite3, and Django's database drivers use `%s` through `cursor.execute`; always check your driver's style. `Model.objects.raw()` also uses `%s` params on Django-supported backends.
- Values can be parameterized; **table names, column names and sort directions cannot**. For dynamic identifiers, validate against an allowlist or build from model metadata (`_meta.get_field(...)`) — never concatenate raw user input.
- Use database accounts with least privilege, keep secrets out of source control, and log errors without logging sensitive data.

### When the ORM is preferable

Prefer the ORM for ordinary model reads/writes, relationships, filters, annotations, permissions and migrations. It automatically handles quoting, parameterization, relationship traversal and database portability. Keep raw SQL isolated, reviewed and tested; add a comment explaining why the raw query is necessary.

**Study task:** compare `Book.objects.filter(price__gt=500)` with `Book.objects.raw(...)` for the same query. Then run a parameterized cursor query with a value like `"' OR '1'='1"` as a parameter and observe that it is compared as a literal string, not executed as SQL.

---

## 41. Transactions & Concurrency ⭐⭐⭐⭐⭐

**Plain-language idea:** a transaction groups several database changes so they succeed or fail together. When multiple requests change the same data at the same time, row locks and atomic `F()` updates prevent lost updates and inconsistent results.

**Topics to cover:**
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

### Transactions and `transaction.atomic()`

A transaction is a group of statements treated as one unit. If everything completes, it **commits** (saved permanently). If an error occurs, it **rolls back** (all changes since the transaction started are undone). This gives **atomicity** — all or nothing.

```python
from django.db import transaction

# As a context manager
with transaction.atomic():
    account_a.balance -= 100
    account_a.save(update_fields=["balance"])
    account_b.balance += 100
    account_b.save(update_fields=["balance"])

# As a decorator
@transaction.atomic
def transfer(...):
    ...
```

- Inside an outermost `transaction.atomic()` block, Django starts a transaction; it commits when the block exits normally and rolls back if an exception leaves the block.
- Default Django behaviour is **autocommit**: each individual query is committed immediately unless it is inside a transaction block.
- **Important:** if a database error occurs inside an `atomic()` block, the transaction is marked as needing rollback and further queries in that block fail until rollback. Catch exceptions **outside** the block whose work should be undone, or use a nested atomic block as a savepoint.
- Use transactions when multiple writes belong to one business action: money transfers, order + order items, stock decrement + order record, creating a user + profile.
- Keep transactions short so locks are not held unnecessarily. Long-running transactions can block other users and increase deadlock risk.

### Savepoints

Nested `transaction.atomic()` blocks create **savepoints**. If an inner block fails and you catch the exception outside that inner block, only the work after the savepoint is rolled back; the outer transaction can continue.

```python
with transaction.atomic():
    Order.objects.create(customer=customer)

    try:
        with transaction.atomic():
            Payment.objects.create(order=order, amount=0)
            raise ValueError("Payment failed validation")
    except ValueError:
        # The payment block was rolled back to its savepoint.
        # The order created by the outer block is still pending and can commit.
        pass
```

- Lower-level APIs `transaction.savepoint()` and `transaction.savepoint_rollback()` also exist, but nested `atomic()` is usually clearer.
- A full rollback discards the entire outer transaction; a savepoint rollback discards only the inner block.

### `select_for_update()` and row locking

`select_for_update()` locks selected rows with SQL `SELECT ... FOR UPDATE` until the end of the surrounding transaction. Other transactions that try to update or lock the same rows wait (or fail/return empty depending on options like `nowait=True` / `skip_locked=True`).

```python
from django.db import transaction

@transaction.atomic
def transfer(sender_id, receiver_id, amount):
    sender = Account.objects.select_for_update().get(pk=sender_id)
    receiver = Account.objects.select_for_update().get(pk=receiver_id)
    if sender.balance < amount:
        raise ValueError("Insufficient funds")
    sender.balance -= amount
    receiver.balance += amount
    sender.save(update_fields=["balance"])
    receiver.save(update_fields=["balance"])
```

- `select_for_update()` **must** be called inside `transaction.atomic()`; otherwise Django raises `TransactionManagementError`.
- Lock rows in a consistent order (for example ascending primary key) when transferring between two accounts. That reduces the chance of two transactions locking A then B and B then A, which causes a **deadlock**.
- Row-level `SELECT ... FOR UPDATE` is supported by PostgreSQL and MySQL (with InnoDB). SQLite uses database-level locking and does not support `select_for_update()` the same way; practise this section on PostgreSQL if you need real row locking.
- `select_for_update(nowait=True)` raises an error instead of waiting; `skip_locked=True` skips already-locked rows. Use them only when that behaviour fits the task.

### Race conditions, concurrent updates and `F()`

A **race condition** occurs when two operations depend on timing and produce the wrong result. A classic example is a lost update:

```python
# Bad: two concurrent requests can both read balance=100, subtract 10, and save 90.
account = Account.objects.get(pk=1)
if account.balance >= 10:
    account.balance -= 10
    account.save(update_fields=["balance"])
```

Two safe patterns:

**1. Atomic single-statement update with `F()` (no separate lock needed):**

```python
from django.db.models import F

updated = Account.objects.filter(pk=1, balance__gte=10).update(
    balance=F("balance") - 10
)
if not updated:
    raise ValueError("Insufficient balance or account not found")
```

This runs one `UPDATE` with a `WHERE balance >= 10` condition. The database evaluates the condition and subtracts atomically; concurrent requests cannot both subtract from the same stale balance. Always check the returned row count.

**2. Lock-then-update for multi-row business rules:**

Use `transaction.atomic()` + `select_for_update()` when you need to read several rows, validate conditions in Python, and update them together (for example transferring between two accounts). While rows are locked, no other transaction can modify them until you commit or roll back.

- Choose `F()` for simple counters/increments/decrements (`views = F("views") + 1`, stock decrement with a `balance__gte`/`stock__gte` guard).
- Choose `select_for_update()` when multiple rows or complex validation must be protected as a unit.
- Add unique constraints for duplicate-prevention invariants and handle `IntegrityError` on concurrent `get_or_create()` calls.
- Test concurrency with two database sessions/shells; do not assume single-request tests prove safety.

**Study task:** write a transfer function using `transaction.atomic()` and `select_for_update()` and test an insufficient-balance error to confirm the rollback. Then write a counter/balance decrement using `F()` with a guard in `filter()` and check the row count. Explain why the Python read-modify-save version can lose an update.

---

## 42. ORM Performance ⭐⭐⭐⭐⭐

**Plain-language idea:** fast ORM code does fewer queries, fetches only needed columns/rows, and lets the database use indexes. Measure first, then remove the biggest source of wasted work — usually N+1 queries or returning too much data.

**Topics to cover:**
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

### Review of each tool

- **Lazy QuerySets and evaluation:** building a QuerySet does not query the database. It runs when iterated/called (`list()`, `len()`, `bool()`, slicing/model loading). Do not accidentally evaluate the same QuerySet repeatedly in loops; its cache helps only after evaluation of the same object, and new QuerySets do not share that cache.
- **N+1 problem:** one query for parents + one query per parent when accessing a relation. Detect repeated SQL and fix with `select_related`/`prefetch_related` or annotations. See section 34 for the full explanation and detection code.
- **`select_related()`:** one SQL JOIN for forward `ForeignKey`/`OneToOne` relations (`Book.objects.select_related("author")`). Cuts queries and avoids lazy access per row. Avoid joining huge/unneeded relations; `select_related(None)` clears it.
- **`prefetch_related()`:** separate queries joined in Python for reverse FK/M2M (`Author.objects.prefetch_related("books")`), with `Prefetch()` for custom querysets and nested prefetching. Use it when a JOIN would duplicate parent rows.
- **`only()` and `defer()`:** control which columns are fetched. `only("id", "title")` loads just those fields (plus pk); `defer("description")` skips the listed columns. Use them when a model has large text/JSON/binary columns you rarely need. Deferred fields trigger an extra query when accessed, so careless use can create new N+1 problems.
  ```python
  Book.objects.only("id", "title", "price")
  Book.objects.defer("description", "cover_image")
  ```
- **`values()` and `values_list()`:** return dictionaries/tuples instead of full model instances. Great for reports, lookups, dropdown values and API lists where you do not need model methods or saving. Add only the columns you need and avoid `values()` with all fields by default.
- **`exists()` vs `count()` vs `len()`:** use `exists()` to ask "does anything match?" (stops at first row, cheap); `count()` runs SQL `COUNT` and returns an integer without loading objects; `len(qs)` / `bool(qs)` evaluate the QuerySet and load all rows. Use `qs.exists()` for existence checks, `qs.count()` for counts, and `len(list(qs))` only when you already need the loaded rows.
- **`bulk_create()` and `bulk_update()`:** send many inserts/updates in batches instead of one query per object. Use `batch_size` to control SQL size; remember they bypass per-object `save()`, signals and validation, so validate data and call any required logic separately.
- **Database indexes and `db_index=True`:** add indexes to columns used in frequent `WHERE`, `JOIN`, `ORDER BY` or `GROUP BY` clauses. `db_index=True` on a field creates a single-column index; `Meta.indexes` creates composite/named indexes; `unique=True` creates a unique index. Indexes speed reads but cost disk space and slow `INSERT`/`UPDATE`/`DELETE`, so do not index every column. Composite index order matters: an index on `(author, price)` helps filters on author or author + price, but not price alone. Leading-wildcard searches (`icontains`, `contains`, regex) usually cannot use a standard B-tree index.
- **`explain()`:** inspect the database query plan to see whether indexes and joins are used:
  ```python
  qs = Book.objects.filter(author__name__icontains="ali").order_by("-price")
  print(qs.explain())
  ```
  `explain()` returns the plan as a string; `format="json"` or options such as `analyze=True` are supported on some databases/versions (for example PostgreSQL). Use `EXPLAIN ANALYZE` in the database when you need actual execution time.

### Query optimization checklist

1. **Measure first:** count queries with Django Debug Toolbar or `CaptureQueriesContext`; time the view with realistic data volume. Do not guess.
2. **Fix N+1 first:** find repeated queries in loops/templates/serializers; use `select_related()` for forward FK/OneToOne and `prefetch_related()`/`Prefetch()` for reverse FK/M2M.
3. **Fetch only what you need:** select specific columns with `only()`, `defer()`, `values()` or `values_list()` when full objects are unnecessary.
4. **Use the right terminal method:** `exists()` for booleans, `count()` for counts, `first()`/`latest()` for one object; avoid `len(qs)`/`bool(qs)` when they fetch everything.
5. **Use bulk operations for bulk work:** `bulk_create()`, `bulk_update()`, `QuerySet.update()` and bulk delete in sensible batches.
6. **Paginate large results:** use Django `Paginator` or slice QuerySets (`qs[offset:offset+limit]`) for list pages and APIs instead of loading whole tables.
7. **Add indexes matching real queries:** index frequent filter/join/order columns, use composite indexes in the right order, check `explain()`; avoid unnecessary indexes on write-heavy tables.
8. **Avoid functions/leading wildcards on indexed columns when possible:** search patterns like `icontains` may need trigram/full-text indexes or a different design on large data.
9. **Stream very large datasets:** use `iterator(chunk_size=...)` for one-pass exports/processing to avoid loading everything into memory.
10. **Keep transactions short and avoid queries inside loops:** batch lookups, use `in_bulk()`/`__in`, and test concurrency-sensitive operations separately.

**Study task:** create 50 authors with several books and tags. Build a page/view that lists authors and their book counts/titles; count queries and time it. Find the N+1 queries, fix them with `select_related`/`prefetch_related`/`annotate`, replace full model loads with `values_list` where appropriate, and record the before/after query count.

---

## Quick Revision Table

| Question | Short answer |
|---|---|
| `null=True` vs `blank=True` | `null` is database NULL; `blank` is form/validation empty. Often different. |
| `select_related` vs `prefetch_related` | `select_related` = SQL JOIN for forward FK/OneToOne; `prefetch_related` = separate queries + Python joining for M2M/reverse FK (and custom `Prefetch`). |
| `aggregate()` vs `annotate()` | `aggregate()` returns one summary dict for the whole QuerySet; `annotate()` adds a calculated value to each row/group. |
| `filter()` vs `exclude()` | `filter` keeps matching rows; `exclude` removes rows matching the condition. |
| `get()` vs `first()` | `get()` requires exactly one row and raises exceptions; `first()` returns one object or `None`. |
| `update()` vs `save()` | `QuerySet.update()` runs direct SQL for matched rows (no `save()`/signals); `instance.save()` runs model save logic/signals. |
| `Q()` vs `F()` | `Q` builds boolean conditions (OR/NOT/AND); `F` references a database field for comparisons/arithmetic/atomic updates. |
| `values()` vs `values_list()` | `values()` returns dicts; `values_list()` returns tuples (or flat scalars with `flat=True`). |
| `select_for_update()` vs `F()` update | `select_for_update()` locks rows inside a transaction for multi-step logic; `F()` performs an atomic database-side update in one statement. |
| `Subquery` vs `Exists` | `Subquery` returns a single value from a correlated query; `Exists` returns a boolean indicating whether the query returns any row. |

---

## Part D — Practical Checklist Reference

Use [`practical_django_orm_checklist.md`](./practical_django_orm_checklist.md) after finishing the sections above. It covers:
- Django basics: project/app, models, URLs, views, templates, parameters, responses and status codes
- Forms: forms, validation, `ModelForm` CRUD and CSRF
- ORM: CRUD, search/filter/sort, `values`/`values_list`, `Q`/`F`, relationships, `select_related`/`prefetch_related`, N+1 diagnosis, aggregation/annotations, transforms/expressions, transactions/`select_for_update()`
- Backend concepts: login/logout/signup/sessions, cookies, middleware, signals, admin customization, authentication/permissions/authorization, and Django `TestCase` testing

## Final Checkpoint

You are ready to move on when you can, without notes:

- Explain the model-to-table and QuerySet-to-SQL mapping, and list common field types and options.
- Write models with `Meta` options, constraints and indexes; create and apply migrations; explain schema vs data migrations.
- Explain lazy evaluation, QuerySet caching and immutability; write CRUD and lookups confidently.
- Use `Q()` for OR/NOT logic and `F()` for field comparisons and atomic updates.
- Define `OneToOneField`, `ForeignKey`, `ManyToManyField`; use `related_name`/`related_query_name`; query forward, reverse and nested relationships; choose appropriate `on_delete` options.
- Explain `select_related()` vs `prefetch_related()`, detect an N+1 problem with query counts, and fix it.
- Use `values()`, `values_list()`, `flat=True`, `in_bulk()` and `iterator()` appropriately.
- Use `aggregate()` and `annotate()`, group with `values().annotate()`, count related objects with `distinct=True`, and filter annotations correctly.
- Use ordering, `latest()`/`earliest()`, transforms, `Value()`, `Case`/`When`, `ExpressionWrapper` and database functions.
- Write `Subquery`/`OuterRef`/`Exists` and window-function annotations.
- Decide between ORM and raw SQL; use `raw()` and `connection.cursor()` with parameterized queries.
- Use `transaction.atomic()`, savepoints, `select_for_update()` and `F()` to prevent race conditions and lost updates.
- Complete the practical Django + ORM checklist and explain the optimizations you applied.

