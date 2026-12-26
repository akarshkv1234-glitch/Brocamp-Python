# DRF Practical — Function-Based Views (FBV)

> Build a Student API using Django REST Framework with function-based views only.
> Covers models, serializers, CRUD, validation, filtering, search, ordering, pagination, authentication and more.

---

## 1. Project Setup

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

---

## 2. First API Without a Model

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

---

## 3. API Using a Python List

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

---

## 4. Model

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

---

## 5. ModelSerializer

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

---

## 6. GET All Records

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

---

## 7. GET Single Record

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

---

## 8. POST — Create a Record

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

---

## 9. PUT — Full Update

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

---

## 10. Serializer Validation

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

---

## 11. Normal Serializer Without a Model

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

---

## 12. Query Parameters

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

---

## 13. Filtering, Search and Ordering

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

---

## 14. Manual Pagination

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

---

## 15. Custom Actions and Utility Endpoints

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

---

## 16. Authentication and Permissions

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

### Return only logged-in user's records
```python
@api_view(["GET"])
@permission_classes([IsAuthenticated])
def my_students(request):
    qs = Student.objects.filter(owner=request.user)
    return Response(StudentSerializer(qs, many=True).data)
```

*(Add an `owner = ForeignKey(User, ...)` field to Student for this.)*

---

## 17. Error Handling and Status Codes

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

---

## 18. Practical URL Collection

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

---

## 19. Postman Testing Checklist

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

---

## 20. Practice Without Looking at Notes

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

---

## 21. Mini Project — Employee Management API (FBV Only)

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
