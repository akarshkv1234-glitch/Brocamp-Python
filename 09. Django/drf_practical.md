# DRF Practical — A Step-by-Step Guide (Function-Based Views)

This is the hands-on project guide for Django REST Framework. You will build a **Student API** using **function-based views only**, starting from an empty folder and adding models, serializers, CRUD endpoints, validation, filtering, search, ordering, pagination, authentication and permissions.

It accompanies [`drf_theories.md`](./drf_theories.md). Read the theory section for a concept, then build its practical step here.

## How to Study This Guide

1. **Create a fresh virtual environment and follow the steps in order.** Each step builds on the previous one.
2. **Type the code yourself** instead of pasting it. Run the server after every change and fix errors immediately.
3. **Test each endpoint as you add it.** Use the browsable API in a browser, `curl` in a terminal, or Postman.
4. **Check both the status code and the response body.** A correct status with wrong data is still a bug.
5. **Break things on purpose:** send invalid JSON, omit required fields, request a missing ID, call an unsupported method, omit the token. Read the error response.
6. **Keep a test log:** endpoint, request body, expected status/body, actual status/body. This becomes your Postman checklist and your revision notes.
7. **Do the practice tasks at the end without looking at your old code.** Then build the Employee Management mini project.

> **Request flow for every endpoint in this guide:**
> ```text
> HTTP request → URL pattern → @api_view function → serializer validation/data access
> → Response(data, status) → JSON response
> ```

---

## 1. Project Setup

Create a project folder, a virtual environment and a Django project with one app.

```bash
mkdir drf_practice && cd drf_practice
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
# source venv/bin/activate

pip install django djangorestframework
django-admin startproject drf_project .
python manage.py startapp students
```

**What each command does:**
- `python -m venv venv` creates an isolated environment in the `venv/` folder.
- Activating it makes `python` and `pip` use that environment.
- `pip install django djangorestframework` installs Django and DRF.
- `django-admin startproject drf_project .` creates the project in the current folder (note the trailing dot).
- `python manage.py startapp students` creates the `students` app.

`settings.py`:
```python
INSTALLED_APPS = [
    # ...
    "rest_framework",
    "students",
]
```

Run:
```bash
python manage.py migrate
python manage.py runserver
```

**What to observe:** `migrate` creates Django's built-in tables (auth, sessions, admin, etc.). `runserver` starts the development server at `http://127.0.0.1:8000/`. Keep it running while you work; stop it with `Ctrl+C`.

---

## 2. First API Without a Model

Start with the simplest possible endpoint: no database, just a function returning a dict.

```python
# students/views.py
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(["GET"])
def hello(request):
    return Response({"message": "Hello, DRF!"})
```

```python
# drf_project/urls.py
from django.urls import path
from students.views import hello

urlpatterns = [
    path("api/hello/", hello),
]
```

Test: open `http://127.0.0.1:8000/api/hello/`.

**How to understand it:**
- `@api_view(["GET"])` makes a DRF API view and restricts it to GET. Any other method returns `405 Method Not Allowed`.
- `Response({...})` serializes the dict to JSON (or renders the browsable API page when opened in a browser).
- This first endpoint proves the URL, view and DRF wiring work before adding a database.

**Try:** visit the URL in the browser, then run `curl http://127.0.0.1:8000/api/hello/`. Compare the browser's HTML view with the JSON response.

---

## 3. API Using a Python List

Next, return a list of students stored in memory. This is not persistent, but it teaches request methods and `request.data`.

```python
STUDENTS = [
    {"id": 1, "name": "Alice", "age": 20},
    {"id": 2, "name": "Bob", "age": 22},
]

@api_view(["GET", "POST"])
def students_list(request):
    if request.method == "GET":
        return Response(STUDENTS)
    if request.method == "POST":
        data = request.data
        new_id = max((s["id"] for s in STUDENTS), default=0) + 1
        student = {"id": new_id, "name": data.get("name"), "age": data.get("age")}
        STUDENTS.append(student)
        return Response(student, status=201)
```

**How to understand it:**
- `request.method` tells you which HTTP method was used.
- `request.data` contains the parsed request body (JSON or form data).
- `Response(STUDENTS)` returns a JSON array; `status=201` signals a new resource was created.
- **Limitation:** the list lives in memory. Restarting the server loses all data — that is why you need a model and database next.

**Try:** POST `{"name": "Charlie", "age": 21}` with `curl` or the browsable API's form, then GET the list again.

---

## 4. Model

Create a real database model for students.

```python
# students/models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.PositiveIntegerField()
    email = models.EmailField(unique=True)
    course = models.CharField(max_length=100, blank=True)
    joined_date = models.DateField(auto_now_add=True)

    def __str__(self):
        return self.name
```

```bash
python manage.py makemigrations
python manage.py migrate
```

**How to understand it:**
- `CharField(max_length=100)` stores short text; `PositiveIntegerField` rejects negative ages at the database level; `EmailField(unique=True)` enforces unique, valid-looking emails; `blank=True` allows an empty course in forms; `auto_now_add=True` sets the joining date once when a row is created.
- `makemigrations` creates a migration file describing the table; `migrate` applies it to the database.
- `__str__()` controls how the object prints (and how it appears in the admin and shell).

**Check:** run `python manage.py shell`, import `Student` and inspect `Student._meta.fields`. Also verify `Student.objects.count()` works.

---

## 5. ModelSerializer

Create a serializer that converts `Student` objects to/from JSON.

```python
# students/serializers.py
from rest_framework import serializers
from .models import Student

class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "age", "email", "course", "joined_date"]
        read_only_fields = ["id", "joined_date"]
```

**How to understand it:**
- `fields` lists which model fields are exposed. `"__all__"` exposes everything, but an explicit list is safer because it prevents accidentally exposing sensitive fields later.
- `id` and `joined_date` are generated automatically, so they are marked `read_only_fields` — clients cannot set or change them.
- `ModelSerializer` builds validation from the model fields (types, `max_length`, `unique` on email, etc.) and implements `create()`/`update()` for you.

**Check:** in a shell, serialize one object with `StudentSerializer(student).data` and inspect the dict.

---

## 6. GET All Records

Replace the in-memory list with a database-backed list endpoint.

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status
from .models import Student
from .serializers import StudentSerializer

@api_view(["GET"])
def student_list(request):
    students = Student.objects.all()
    serializer = StudentSerializer(students, many=True)
    return Response(serializer.data)
```

URL:
```python
path("api/students/", student_list, name="student-list"),
```

**How to understand it:**
- `Student.objects.all()` returns a QuerySet of all students (the Django ORM represents the query lazily; it runs when the serializer reads it).
- `many=True` tells the serializer it is handling multiple objects, producing a list of dicts.
- `serializer.data` is the JSON-ready Python representation.

**Try:** add a few students through the Django admin or shell, then GET `/api/students/`.

---

## 7. GET Single Record

Serve one student by primary key, returning `404` if it does not exist.

```python
from django.shortcuts import get_object_or_404

@api_view(["GET"])
def student_detail(request, pk):
    student = get_object_or_404(Student, pk=pk)
    serializer = StudentSerializer(student)
    return Response(serializer.data)
```

```python
path("api/students/<int:pk>/", student_detail, name="student-detail"),
```

**How to understand it:**
- `<int:pk>` is a path converter: only whole numbers match, and the value arrives as the `pk` argument.
- `get_object_or_404` raises `Http404` when no row matches, which DRF converts into a `404 Not Found` JSON response.
- Without `many=True`, the serializer handles a single object.

**Try:** request an existing ID and then a non-existent ID (`/api/students/999/`). Observe `200` vs `404`.

---

## 8. POST — Create a Record

Combine GET and POST on the collection URL.

```python
@api_view(["GET", "POST"])
def student_list(request):
    if request.method == "GET":
        serializer = StudentSerializer(Student.objects.all(), many=True)
        return Response(serializer.data)

    serializer = StudentSerializer(data=request.data)
    if serializer.is_valid():
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)
    return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

Test with `curl`:
```bash
curl -X POST http://127.0.0.1:8000/api/students/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","age":20,"email":"alice@example.com"}'
```

**How to understand it:**
- Passing `data=request.data` (with no instance) creates an unbound-to-instance serializer used for input validation.
- `is_valid()` runs field and object validators; if invalid, `serializer.errors` explains each problem and the API returns `400`.
- `serializer.save()` calls `create()` and returns the saved instance; `serializer.data` then contains the created object including generated `id` and `joined_date`.
- `201 Created` is the correct status for a successful creation.

**Try:** omit `name`, send `age: -1`, send an email that already exists, and read each validation error.

---

## 9. PUT — Full Update, PATCH — Partial Update, DELETE

Handle all detail actions in one view.

```python
@api_view(["GET", "PUT", "PATCH", "DELETE"])
def student_detail(request, pk):
    student = get_object_or_404(Student, pk=pk)

    if request.method == "GET":
        return Response(StudentSerializer(student).data)

    if request.method == "PUT":
        serializer = StudentSerializer(student, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    if request.method == "PATCH":
        serializer = StudentSerializer(student, data=request.data, partial=True)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    if request.method == "DELETE":
        student.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

**How to understand it:**
- Passing both `student` (the existing instance) and `data=request.data` makes the serializer update that instance instead of creating a new one.
- **PUT** replaces the whole resource: required fields must be supplied and omitted fields are treated as missing, so validation fails.
- **PATCH** adds `partial=True`, so only the supplied fields are validated and updated. Example: `{"age": 21}` changes just the age.
- **DELETE** removes the row and returns `204 No Content` with an empty body.
- All other methods are rejected by `@api_view` with `405 Method Not Allowed` automatically.

**Try:** PUT with only `{"name": "X"}` (expect `400`), PATCH with `{"age": 21}` (expect `200`), DELETE and then GET the same ID (expect `404`).

---

## 10. Serializer Validation

Add custom validation rules.

```python
class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "age", "email", "course", "joined_date"]

    def validate_name(self, value):
        if len(value.strip()) < 2:
            raise serializers.ValidationError("Name too short")
        return value.strip()

    def validate_age(self, value):
        if value < 5 or value > 100:
            raise serializers.ValidationError("Age must be between 5 and 100")
        return value

    def validate(self, attrs):
        # Object-level validation example
        if attrs.get("age", 0) < 18 and attrs.get("course") == "Advanced Django":
            raise serializers.ValidationError("Student must be 18+ for this course")
        return attrs
```

**How to understand it:**
- **Field-level** validators (`validate_name`, `validate_age`) receive one field's value and return the cleaned value (you may transform it, for example `.strip()`).
- **Object-level** `validate(attrs)` runs after field validators and sees all fields. Use it for rules that span fields.
- Raising `serializers.ValidationError` adds the message to `serializer.errors`; DRF returns `400` with a structure like `{"age": ["Age must be between 5 and 100"]}` or `{"non_field_errors": ["..."]}`.
- On `PATCH`, `attrs` contains only supplied fields, so write object-level checks defensively with `.get()` or merge with the existing instance.

**Try:** send `{"name": " A ", "age": 4, "email": "a@b.com", "course": "Advanced Django"}` and study the exact error shape.

---

## 11. Normal Serializer Without a Model

Not every serializer needs a model. Use `serializers.Serializer` for input/output that is not saved directly.

```python
class ContactSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=100)
    email = serializers.EmailField()
    message = serializers.CharField(max_length=500)

@api_view(["POST"])
def contact(request):
    serializer = ContactSerializer(data=request.data)
    if serializer.is_valid():
        return Response({"message": "Received", "data": serializer.validated_data}, status=201)
    return Response(serializer.errors, status=400)
```

**How to understand it:**
- `Serializer` fields are declared manually; validation comes from the field types/options (`max_length`, `EmailField`).
- You do not call `save()` unless you implement `create()` yourself; here the view just uses `serializer.validated_data`.
- This pattern is useful for contact forms, login payloads, filters and actions that do not map one-to-one to a model.

---

## 12. Query Parameters

Read optional filters from the query string.

```python
@api_view(["GET"])
def student_search(request):
    age = request.query_params.get("age")
    course = request.query_params.get("course")
    qs = Student.objects.all()
    if age:
        qs = qs.filter(age=age)
    if course:
        qs = qs.filter(course__iexact=course)
    return Response(StudentSerializer(qs, many=True).data)
```

Example: `/api/students/search/?age=20&course=Django`

**How to understand it:**
- `request.query_params` is the parsed query string; `.get("age")` returns `None` if absent.
- Each supplied filter narrows the QuerySet; omitted filters are ignored. This is the basis of optional filtering.
- QuerySets are lazy and chainable: `qs.filter(...).filter(...)` builds one SQL query when evaluated.
- `__iexact` is a case-insensitive exact lookup.

**Try:** test with only `age`, only `course`, both, and neither. Explain what each returns.

---

## 13. Filtering, Search and Ordering

Combine multiple query parameters into one useful endpoint.

```python
@api_view(["GET"])
def student_query(request):
    qs = Student.objects.all()

    # Filter by course: ?course=Django
    course = request.query_params.get("course")
    if course:
        qs = qs.filter(course__icontains=course)

    # Search across name/email: ?search=ali
    search = request.query_params.get("search")
    if search:
        qs = qs.filter(name__icontains=search) | qs.filter(email__icontains=search)

    # Ordering: ?ordering=-age  or  ?ordering=name
    ordering = request.query_params.get("ordering")
    allowed = {"name", "age", "joined_date", "-name", "-age", "-joined_date"}
    if ordering in allowed:
        qs = qs.order_by(ordering)

    return Response(StudentSerializer(qs.distinct(), many=True).data)
```

**How to understand it:**
- `course__icontains=course` matches courses containing the text, case-insensitively.
- The `|` between two QuerySets means OR: name contains the search **or** email contains it. Note that `qs` on the right still includes earlier course filters; build more complex filters carefully or use `Q()` objects for clarity.
- **Allowlist ordering:** never pass raw user input to `order_by()`. Checking `ordering in allowed` prevents invalid field errors and injection-style abuse.
- `distinct()` removes duplicate rows that can appear when combining conditions.
- In production you can replace manual filtering with `django-filter` and DRF's `SearchFilter`/`OrderingFilter`.

**Try:** `/api/students/query/?course=dev&search=ali&ordering=-age`. Then send an invalid ordering such as `?ordering=password` and confirm it is ignored.

---

## 14. Manual Pagination

Split large result sets into pages with metadata.

```python
@api_view(["GET"])
def student_pagination(request):
    try:
        page = int(request.query_params.get("page", 1))
        size = int(request.query_params.get("size", 5))
        if page < 1 or size < 1:
            raise ValueError
    except ValueError:
        return Response({"detail": "Invalid page or size"}, status=400)

    qs = Student.objects.all()
    total = qs.count()
    start = (page - 1) * size
    end = start + size
    serializer = StudentSerializer(qs[start:end], many=True)
    return Response({
        "count": total,
        "page": page,
        "size": size,
        "total_pages": (total + size - 1) // size,
        "results": serializer.data,
    })
```

**How to understand it:**
- `page` and `size` come from query params; invalid values return `400` instead of crashing.
- `start = (page - 1) * size`, `end = start + size`; slicing a QuerySet becomes SQL `LIMIT/OFFSET`.
- `count` is the total number of records; `total_pages` uses ceiling division `(total + size - 1) // size`.
- Empty pages or pages beyond the end return an empty `results` list — decide whether that should be a `404` or an empty page in your API.
- DRF's built-in pagination classes do this automatically with `PageNumberPagination`, `LimitOffsetPagination` and `CursorPagination`.

**Try:** with 10 records, request page 1 size 3, page 4 size 3 and page 0 size 3 (expect `400`).

---

## 15. Custom Actions and Utility Endpoints

Add small endpoints that do not fit strict CRUD.

```python
@api_view(["GET"])
def students_above_age(request):
    age = int(request.query_params.get("age", 18))
    qs = Student.objects.filter(age__gt=age)
    return Response(StudentSerializer(qs, many=True).data)

@api_view(["GET"])
def student_count(request):
    return Response({"count": Student.objects.count()})

@api_view(["GET"])
def distinct_courses(request):
    courses = Student.objects.exclude(course="").values_list("course", flat=True).distinct()
    return Response({"courses": list(courses)})
```

**How to understand it:**
- `age__gt=age` means "age greater than".
- `count()` runs a `SELECT COUNT(*)` and returns an integer.
- `values_list("course", flat=True)` returns a flat list of course strings instead of dicts; `exclude(course="")` removes empty courses; `distinct()` removes duplicates.
- Be careful converting `int(request.query_params.get(...))` without error handling: invalid input like `?age=abc` will raise `ValueError` and produce a `500`. Wrap it in `try/except` like the pagination example.

**Try:** call `/api/students/above-age/?age=20`, `/api/students/count/`, `/api/students/courses/`.

---

## 16. Authentication and Permissions

Protect endpoints with authentication and permission classes.

```python
from rest_framework.permissions import IsAuthenticated, IsAdminUser
from rest_framework.decorators import api_view, permission_classes

@api_view(["GET"])
@permission_classes([IsAuthenticated])
def my_profile(request):
    return Response({"id": request.user.id, "username": request.user.username})

@api_view(["DELETE"])
@permission_classes([IsAdminUser])
def delete_student(request, pk):
    student = get_object_or_404(Student, pk=pk)
    student.delete()
    return Response(status=204)
```

Settings for token auth:
```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

Token flow:
```bash
python manage.py migrate
python manage.py createsuperuser
# obtain token via /api-token-auth/ or a login endpoint
# send header: Authorization: Token <token>
```

Note: to use DRF's token login endpoint, add `rest_framework.authtoken` to `INSTALLED_APPS`, run migrations, and add a URL such as:
```python
from rest_framework.authtoken.views import obtain_auth_token

urlpatterns += [path("api-token-auth/", obtain_auth_token)]
```
Then request a token with `curl -X POST http://127.0.0.1:8000/api-token-auth/ -d "username=admin&password=yourpass"`.

### Return only logged-in user's records
```python
@api_view(["GET"])
@permission_classes([IsAuthenticated])
def my_students(request):
    qs = Student.objects.filter(owner=request.user)
    return Response(StudentSerializer(qs, many=True).data)
```

*(Add an `owner = ForeignKey(User, ...)` field to Student for this. Example: `owner = models.ForeignKey("auth.User", on_delete=models.CASCADE, null=True, blank=True)` followed by `makemigrations` and `migrate`.)*

**How to understand it:**
- **Authentication classes** identify the user; **permission classes** decide if the request is allowed.
- `@permission_classes([IsAuthenticated])` rejects anonymous requests with `401 Unauthorized`.
- `IsAdminUser` checks `is_staff`; a normal logged-in user receives `403 Forbidden`.
- With `DEFAULT_PERMISSION_CLASSES = [IsAuthenticated]`, every endpoint requires auth unless overridden with `@permission_classes([AllowAny])`.
- `request.user` is the authenticated user; filtering by `owner=request.user` enforces per-user data isolation.
- Putting `@api_view` above `@permission_classes` (both decorators on the view) is the standard order shown here.

**Try:** call the protected endpoint without a token (`401`), with a user token (`200` as allowed), and an admin-only endpoint as a non-staff user (`403`).

---

## 17. Error Handling and Status Codes

Handle missing objects explicitly and let DRF handle method checks.

```python
@api_view(["GET"])
def student_detail(request, pk):
    try:
        student = Student.objects.get(pk=pk)
    except Student.DoesNotExist:
        return Response({"detail": "Student not found"}, status=404)
    return Response(StudentSerializer(student).data)
```

For unsupported methods, DRF automatically returns `405 Method Not Allowed` when using `@api_view(["GET"])`.

Use proper status codes:
- 200 OK, 201 Created, 204 No Content
- 400 Bad Request (validation errors), 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed

**How to understand it:**
- Both `try/except DoesNotExist` and `get_object_or_404` produce a 404; the explicit version lets you control the response body.
- Validation errors should return `400` with field-level details — DRF does this when you return `Response(serializer.errors, status=400)`.
- Never return `200` for an error just because the server responded; the status code is part of the API contract.

---

## 18. Practical URL Collection

Here is the full URL set for the practice endpoints.

```python
from django.urls import path
from . import views

urlpatterns = [
    path("api/hello/", views.hello),
    path("api/students/", views.student_list),
    path("api/students/<int:pk>/", views.student_detail),
    path("api/students/search/", views.student_search),
    path("api/students/query/", views.student_query),
    path("api/students/paginated/", views.student_pagination),
    path("api/students/above-age/", views.students_above_age),
    path("api/students/count/", views.student_count),
    path("api/students/courses/", views.distinct_courses),
    path("api/contact/", views.contact),
]
```

Include the app URLs in the project's `urls.py` with `path("", include("students.urls"))` (or place them directly in the project file as in the earlier steps). **URL order matters:** static paths like `api/students/search/` should appear before `<int:pk>` patterns if they could conflict; here `<int:pk>` only matches integers, so `search` does not collide. Keep the order sensible anyway.

---

## 19. Postman Testing Checklist

Test each item and tick it only when the status code **and** body match expectations.

- [ ] GET list returns 200 and an array
- [ ] GET single returns 200 or 404
- [ ] POST valid data returns 201 and created object
- [ ] POST invalid data returns 400 with field errors
- [ ] PUT replaces all fields
- [ ] PATCH updates only supplied fields
- [ ] DELETE returns 204
- [ ] Unsupported method returns 405
- [ ] Protected endpoint without token returns 401
- [ ] Non-admin deleting returns 403
- [ ] Query params filter/search/order correctly
- [ ] Pagination metadata is correct

**Tip:** save your requests in a Postman collection, or write a `curl` script for each. Store example request bodies (valid and invalid) so you can re-run everything after code changes.

---

## 20. Practice Without Looking at Notes

Build a **Book API** from scratch. Try each task without copying your Student code; look things up in the theory notes only when stuck.

### Beginner
1. Create a `Book` model with title, author, price and published_date.
2. Create a serializer and list all books.
3. Retrieve one book by ID.
4. Create a book with POST.
5. Update a book with PUT and PATCH.
6. Delete a book.

### Intermediate
7. Validate that price is greater than 0 and title is at least 2 characters.
8. Filter books by author using query params.
9. Search books by title.
10. Order books by price ascending/descending.
11. Paginate books manually.
12. Count books and list distinct authors.
13. Return 404 with a custom error message if not found.
14. Allow only authenticated users to create books.

### Advanced
15. Return only the logged-in user's books.
16. Add a custom permission: only the owner can update/delete.
17. Add a custom action to get books above a given price.
18. Use `select_related`/`prefetch_related` if books belong to an author model.
19. Protect an endpoint with `IsAdminUser`.
20. Write `APITestCase` tests for list, create and detail endpoints.

**Hints:**
- For 15, add an `owner` ForeignKey to `User` and filter with `owner=request.user`; set `serializer.save(owner=request.user)` when creating.
- For 16, write `class IsOwner(BasePermission): def has_object_permission(self, request, view, obj): return obj.owner == request.user` and call `self.check_object_permissions(request, obj)` or use `get_object_or_404` then check `obj.owner`.
- For 18, a `Book` belonging to `Author` (ForeignKey) benefits from `select_related("author")` when serializing author details.
- For 20, test `200` on list, `201` on valid create, `400` on invalid create, `200`/`404` on detail, and `401`/`403` for protected endpoints.

---

## 21. Mini Project — Employee Management API (FBV Only)

Build a complete Employee Management API using only function-based views.

**Model:** Employee (`name`, `email`, `department`, `designation`, `salary`, `joined_date`)

**Endpoints:**
- `GET /api/employees/` — list
- `POST /api/employees/` — create
- `GET /api/employees/<id>/` — retrieve
- `PUT /api/employees/<id>/` — full update
- `PATCH /api/employees/<id>/` — partial update
- `DELETE /api/employees/<id>/` — delete
- `GET /api/employees/search/?department=...&search=...&ordering=...`
- `GET /api/employees/paginated/?page=1&size=10`
- `GET /api/employees/count/`

**Validation rules:**
- Salary must be positive
- Email must be unique (model handles it; return field error)
- Name at least 2 characters

**Permissions:**
- Any user can read
- Only authenticated users can create/update
- Only admin can delete

**What to deliver:** working code, a URL list, a tested Postman/curl collection, and a short README explaining how to run it. Add `APITestCase` tests for the CRUD flow and permissions.

**How to check your work:**
1. Start from an empty folder; create the project, app, model, serializers, views and URLs.
2. Test every endpoint with valid and invalid data.
3. Verify status codes: `200/201/204` for success, `400` for validation, `404` for missing IDs, `405` for wrong methods, `401` for unauthenticated writes, `403` for non-admin delete.
4. Confirm filtering, search, ordering and pagination return correct metadata.
5. Write tests and run `python manage.py test`.

---

## Final Checkpoint

You are ready when you can, without notes:

- Set up a DRF project with a custom app and `rest_framework` installed.
- Write a model, create migrations and register it (admin optional).
- Write a `ModelSerializer` with field-level and object-level validation.
- Build FBV endpoints for list/create/detail/update/delete using `@api_view` and `Response`.
- Choose the right status code for every outcome and return useful error bodies.
- Read `request.data` and `request.query_params`, and implement filtering, search, ordering and pagination.
- Configure token authentication and apply `IsAuthenticated`/`IsAdminUser` and a custom owner permission.
- Explain how `partial=True`, `read_only_fields`, `many=True` and `serializer.save()` change behavior.
- Test all endpoints with Postman/curl and `APITestCase`.
- Build the Employee Management API and the Book API practice tasks from scratch.
