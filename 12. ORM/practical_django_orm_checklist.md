# Practical Django + ORM Checklist — Study Guide

This is **Part D** of the Django/ORM roadmap: a hands-on checklist to prove that you can actually build with Django and the ORM. Use it after studying [`orm_topics.md`](./orm_topics.md), alongside the Django/HTTP material in [`http_django_roadmap.md`](../09.%20Django/http_django_roadmap.md) and [`django_http_notes.md`](../09.%20Django/django_http_notes.md).

A checkbox is not finished just because you read the note. Tick an item only when you can **build it from memory, test it, and explain what happens**.

## How to Use This Checklist

1. **Use one small project for everything.** A simple Library or Employee Portal is enough. Keep adding to it as you work through the list.
2. **Read one item, close your notes, and implement it.** If you get stuck, note the error, review the matching section, and try again.
3. **Verify with real checks:** open the page in a browser, inspect the response, run a query in `shell`, or run a test with `python manage.py test`.
4. **Explain it in one or two sentences.** For every item ask: *What did I build? Where does the data go? What does the user see?*
5. **Revisit missed items after a few days.** Rebuilding a page or query from memory is the real test.
6. **Finish with the integration task** at the end: a small but complete app using models, forms, relationships, auth, optimization and tests.

### Suggested Practice Project

Build a **Library Management System** (or an Employee Portal if you prefer):

- Models: `Author`, `Book` (ForeignKey to `Author`), `Category` or `Tag` (ManyToMany with `Book`), maybe `Member` or use Django's built-in `User`.
- Pages: book list with search/filter/sort, book detail, create/edit/delete book with forms.
- Accounts: signup, login, logout; only logged-in users can add/edit books; staff can delete or manage admin.
- Tests: model `__str__`/relationships, view status codes/templates, form validation, and one query-count test.

Start the project if you have not already:

```bash
django-admin startproject config .
python manage.py startapp library
```

Add `"library"` to `INSTALLED_APPS`, create your models, then run:

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

---

## 1. Django Basics

**Goal:** create a working request → URL → view → template/response flow and read input from the request.

### Checklist and how to demonstrate each item

- [ ] **Create project and app**
  - Use `django-admin startproject config .` and `python manage.py startapp library`.
  - Know the roles of `manage.py`, `settings.py`, `urls.py`, `wsgi.py`/`asgi.py`, and the app's `models.py`, `views.py`, `urls.py`, `admin.py`, `apps.py`, `migrations/`.
  - *Done when:* `python manage.py runserver` works and `"library"` is listed in `INSTALLED_APPS`.

- [ ] **Create and register model**
  - Define a model in `library/models.py` (for example `Book` with `title`, `price`, `published_on`).
  - Run `makemigrations` and `migrate`.
  - Register it in the admin with `admin.site.register(Book)` or `@admin.register(Book)` and confirm it appears at `/admin/`.
  - *Done when:* you can create a `Book` in the shell and see it in the admin.

- [ ] **Create URL, view and template**
  - Add a route in the app's `urls.py` and include it from the project `urls.py` with `include()`.
  - Write a view function and a template file under `templates/library/`.
  - *Done when:* visiting the URL returns HTML rendered by your template.

- [ ] **Render HTML and pass context**
  - Use `render(request, "library/book_list.html", {"books": books})`.
  - In the template, loop with `{% for book in books %}` and output `{{ book.title }}`.
  - *Done when:* page source contains data from the database.

- [ ] **Read query and path parameters**
  - Query string: `/books/?q=django` → `request.GET.get("q")` (also `request.GET.getlist("tag")` for multiple values).
  - Path parameter: `path("books/<int:pk>/", views.book_detail)` → `def book_detail(request, pk):`.
  - *Done when:* a search page filters books by `q`, and `/books/1/` shows the correct book.

- [ ] **Return `HttpResponse`, JSON and redirects**
  - `HttpResponse("Hello")` returns plain content.
  - `JsonResponse({"status": "ok"})` returns JSON.
  - `redirect("book_list")` or `redirect(book)` redirects; `reverse("book_detail", args=[book.pk])` builds URLs safely.
  - *Done when:* each response type works and you can explain the difference between `render()` (returns HTML via a template), `HttpResponse` (raw response), and `redirect` (3xx redirect).

- [ ] **Set status codes and headers**
  - `HttpResponse("Not found", status=404)`, `JsonResponse({"error": "invalid"}, status=400)`.
  - Set a custom header: `response = HttpResponse("ok"); response["X-App-Name"] = "Library"; return response`.
  - *Done when:* browser dev tools/curl show the status code and header you set.

**Checkpoint for Django Basics:** explain the request flow from browser URL → project `urls.py` → app `urls.py` → view → model/ORM → template/response. Build a list page and a detail page without copying old code.

---

## 2. Forms

**Goal:** accept user input safely, validate it, display errors, and use forms to create/edit/delete model data.

- [ ] **Create a form**
  - Use `forms.Form` for non-model input or `forms.ModelForm` for model input.
  - Declare fields, labels/widgets, and required rules. Pass the form into the template context and render it with `{{ form.as_p }}` or field-by-field rendering.
  - *Done when:* the page shows inputs with labels, and submitting sends a POST request.

- [ ] **Validate form input and display errors**
  - In the view: bind data with `form = BookForm(request.POST or None)`.
  - Check `if form.is_valid():` and read `form.cleaned_data`.
  - Use `form.errors` and `{{ form.field.errors }}` / `{{ form.non_field_errors }}` in the template; add custom validation with `clean_<field>()` or `clean()`.
  - Always handle both GET (show empty form) and POST (validate and save/redirect).
  - *Done when:* an invalid price or empty title shows clear errors and does not save; valid input saves and redirects.

- [ ] **ModelForm CRUD**
  - Create: `form = BookForm(request.POST or None); if form.is_valid(): form.save()`.
  - Update: `form = BookForm(request.POST or None, instance=book)`; saving updates the existing row.
  - Delete: show a confirmation page on GET, delete on POST, then redirect. Do not delete on a GET request.
  - Use `form.save(commit=False)` when you need to set a field such as `owner=request.user` before saving.
  - *Done when:* you can create, edit and delete a `Book` entirely through forms.

- [ ] **CSRF protection**
  - Include `{% csrf_token %}` inside every POST form.
  - Keep `CsrfViewMiddleware` enabled (it is on by default) and verify that a POST without the token returns 403.
  - Never use `@csrf_exempt` on normal HTML forms; for JSON APIs, use the proper token/authentication approach.
  - *Done when:* your form submits successfully and you can explain what CSRF protects against.

**Checkpoint for Forms:** build a create form and an edit form for `Book`; test valid and invalid submissions; explain how `is_valid()`, `cleaned_data` and `ModelForm.save()` work.

---

## 3. ORM

**Goal:** query and modify data efficiently with Django's ORM, understand relationships, and recognize/fix N+1 performance problems.

- [ ] **Create, retrieve, update and delete objects**
  - Create with `Book.objects.create(...)` or `obj.save()`.
  - Retrieve with `Book.objects.get(pk=...)`, `filter(...)`, `all()`.
  - Update with `obj.save()`, `Book.objects.filter(...).update(...)`, or `bulk_update()`.
  - Delete with `obj.delete()` or `QuerySet.delete()`.
  - *Done when:* you can complete CRUD in the shell or a view and explain the difference between `get()` (exactly one) and `filter().first()`.

- [ ] **Search, filter and sort**
  - Filter with lookups such as `title__icontains`, `price__gte`, `published_on__year`.
  - Combine conditions and sort with `order_by("title")` / `order_by("-price")`.
  - Read `request.GET` for a search box and validate dynamic sort parameters against an allowlist.
  - *Done when:* `/books/?q=django&sort=-price` returns filtered, sorted results.

- [ ] **`values()` and `values_list()`**
  - `Book.objects.values("title", "price")` returns dictionaries.
  - `Book.objects.values_list("title", flat=True)` returns a list-like QuerySet of single values.
  - Use them for reports/dropdowns; explain why they are lighter than full model instances.
  - *Done when:* you can output a list of titles and a list of `(title, price)` pairs without loading full model objects unnecessarily.

- [ ] **`Q()` and `F()`**
  - Use `Q(price__lt=100) | Q(is_featured=True)` for OR conditions; use `~Q(...)` for NOT.
  - Use `F("price")` for field comparisons and atomic updates such as `update(views=F("views") + 1)`.
  - *Done when:* you can write a mixed `Q` filter and explain why `F()` avoids a read-modify-save race condition.

- [ ] **Relationships and `related_name`**
  - Create `Author` and `Book` with `author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")`.
  - Query forward (`book.author`) and reverse (`author.books.all()`); use `__` lookups (`author__name__icontains`).
  - Add one `OneToOneField` or `ManyToManyField` and test both directions.
  - *Done when:* you can display an author's books and filter books by author name; you can explain `related_name` and `on_delete`.

- [ ] **`select_related()` and `prefetch_related()`**
  - Use `Book.objects.select_related("author")` for forward FK/OneToOne relations.
  - Use `Author.objects.prefetch_related("books")` for reverse FK/M2M relations.
  - Use `Prefetch()` for a filtered related queryset if needed.
  - *Done when:* you can explain in one sentence which one uses a SQL JOIN and which one runs separate queries.

- [ ] **Diagnose and fix an N+1 problem**
  - Create a page/view that loops over authors and accesses `author.books.all()` for each one.
  - Count queries with Django Debug Toolbar or `CaptureQueriesContext` / `assertNumQueries`.
  - Fix it with `prefetch_related` (or `select_related` for forward FK) and confirm the query count stays constant when you add more authors.
  - *Done when:* you can show "before: N+1 queries, after: 2 queries" and explain why.

- [ ] **Aggregate and annotate queries**
  - `Book.objects.aggregate(total=Count("id"), avg_price=Avg("price"), highest=Max("price"), lowest=Min("price"))`.
  - `Author.objects.annotate(book_count=Count("books", distinct=True))`.
  - Group with `Book.objects.values("author__name").annotate(total=Count("id"))`.
  - *Done when:* you can display a count per author on the author list page and explain `aggregate()` vs `annotate()`.

- [ ] **Use transforms and expressions**
  - Filter with a transform: `Book.objects.filter(title__lower__startswith="django")` or `published_on__year=2024`.
  - Annotate with expressions/functions such as `Lower("title")`, `Length("title")`, `F("price") * 0.9`, `Case`/`When`.
  - *Done when:* you can show a computed label/category and explain transform vs lookup.

- [ ] **Transactions and `select_for_update()`**
  - Wrap multiple writes in `with transaction.atomic():`.
  - Use `select_for_update()` inside the transaction for a row that must be read, checked and updated without concurrent interference (for example stock or balance).
  - Compare with a guarded `F()` update for single-row atomic changes; test rollback by raising an exception inside the block.
  - *Done when:* a forced exception leaves the database unchanged, and you can explain when to use `select_for_update()` vs `F()`. Use PostgreSQL for row-lock practice if your SQLite setup does not support `select_for_update()`.

**Checkpoint for ORM:** build a books page with search, filtering, sorting, author annotation, relationships and optimized related loading. Count the queries and explain every major query on the page.

---

## 4. Backend Concepts

**Goal:** add users, sessions, permissions, middleware/signals, admin customization and automated tests to the same project.

- [ ] **Login, logout, signup and sessions**
  - Use Django's authentication views (`LoginView`, `LogoutView`) or custom views with `authenticate()`, `login()` and `logout()`.
  - Build a signup view using `UserCreationForm` or a custom form that hashes the password with `create_user()`.
  - Protect pages with `@login_required` or `LoginRequiredMixin`.
  - Explain what is stored in a session and how `request.session` works; set `SESSION_COOKIE_HTTPONLY`, `SESSION_COOKIE_SECURE` (in production) and test login/logout.
  - *Done when:* a user can sign up, log in, see a protected page, log out, and is redirected from protected pages when logged out.

- [ ] **Cookies, middleware, signals and admin customization**
  - **Cookies:** read `request.COOKIES`; set a cookie with `response.set_cookie("theme", "dark")`. Know that cookies are stored in the browser and can be inspected/modified by the user, so never store secrets there.
  - **Middleware:** understand the request → middleware chain → view → response flow; write a small custom middleware that adds a header or logs a request, and register it in `MIDDLEWARE`.
  - **Signals:** connect a receiver to `post_save` (for example create a `Profile` after a `User` is created) using `@receiver(post_save, sender=User)`; understand sender, instance, created, `pre_save` and `post_delete`.
  - **Admin customization:** register models with a `ModelAdmin`; use `list_display`, `search_fields`, `list_filter`, `readonly_fields`, `prepopulated_fields`, and a custom admin action.
  - *Done when:* admin shows useful columns/filters, a signal performs a small side effect, and middleware/cookie behavior is visible in dev tools.

- [ ] **Authentication, permissions and authorization**
  - Explain **authentication** (who you are: `authenticate()`, `request.user`) vs **authorization** (what you are allowed to do: permissions, groups, ownership checks).
  - Use `@permission_required`, `PermissionRequiredMixin`, `user.has_perm(...)`, or explicit checks such as `book.owner == request.user`.
  - Create/assign permissions and groups through the admin or code; give staff-only actions to staff users.
  - *Done when:* a normal user cannot edit another user's book or open an admin-only operation, and you can explain the difference between `401`/login redirect and `403`/denied.

- [ ] **Test models and views with Django `TestCase`**
  - Write model tests for `__str__`, field constraints and relationships.
  - Write view tests with `self.client.get/post`, checking status codes, templates, redirects, form errors and database changes.
  - Use `assertContains`, `assertRedirects`, `assertEqual`, `assertFormError` and `assertNumQueries` where appropriate.
  - Run `python manage.py test` and make every test pass.
  - *Done when:* you have passing tests for model behavior, form validation, login protection and at least one query-count/performance check.

**Checkpoint for Backend Concepts:** explain how authentication, sessions, middleware and permissions work together on one protected view, and show your tests covering it.

---

## Master Checklist (Quick Tick Sheet)

Copy this into your notes and tick items only after you have built and verified them.

### Django Basics
- [ ] Create project and app
- [ ] Create and register model
- [ ] Create URL, view and template
- [ ] Render HTML and pass context
- [ ] Read query and path parameters
- [ ] Return `HttpResponse`, JSON and redirects
- [ ] Set status codes and headers

### Forms
- [ ] Create a form
- [ ] Validate form input and display errors
- [ ] ModelForm CRUD
- [ ] CSRF protection

### ORM
- [ ] Create, retrieve, update and delete objects
- [ ] Search, filter and sort
- [ ] `values()` and `values_list()`
- [ ] `Q()` and `F()`
- [ ] Relationships and `related_name`
- [ ] `select_related()` and `prefetch_related()`
- [ ] Diagnose and fix an N+1 problem
- [ ] Aggregate and annotate queries
- [ ] Use transforms and expressions
- [ ] Transactions and `select_for_update()`

### Backend Concepts
- [ ] Login, logout, signup and sessions
- [ ] Cookies, middleware, signals and admin customization
- [ ] Authentication, permissions and authorization
- [ ] Test models and views with Django `TestCase`

---

## Final Integration Task

Build a polished mini version of your practice project that includes:

1. A model layer with at least one `ForeignKey` and one `ManyToManyField`, migrations, constraints and a `Meta` ordering.
2. List/detail/create/edit/delete pages using views and templates, with search, filtering and validated sorting.
3. Forms with validation, CSRF protection and clear error messages.
4. Login/logout/signup and a permission rule that protects editing/deleting.
5. An optimized list page using `select_related`/`prefetch_related`, `annotate`, `values`/`values_list` where appropriate, and a query-count check.
6. A transactional operation (for example updating stock/borrow records) with rollback tested on failure.
7. Automated tests covering models, forms, views, permissions and one N+1/query-count check.

If you can build this without copying the notes, explain the request/ORM flow, and show your tests passing, you have completed the practical Django + ORM checklist.
