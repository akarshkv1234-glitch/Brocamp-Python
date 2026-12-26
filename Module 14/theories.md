# Django REST Framework — Theory Notes

> Interview-style questions and answers covering APIs, REST, JSON, HTTP and Django REST Framework.

---

## 1. API Basics

### What is an API?
An **API (Application Programming Interface)** is a set of rules that lets two software applications communicate and exchange data.

**Example:** a mobile app sends login credentials to a Django backend; the backend validates them and returns a response.

### Advantages of APIs
- Communication between different applications
- Code/functionality reuse
- Separate frontend and backend development
- Integration with third-party services
- Easier scaling
- Different languages/platforms can communicate
- Supports mobile, web and desktop clients

### Disadvantages / challenges
- Security requirements
- Network dependency and latency
- Maintenance and versioning
- Poor design can expose sensitive data

### Types of APIs
- REST
- SOAP
- GraphQL
- WebSocket
- RPC (e.g. gRPC)
- Library/framework-level APIs

---

## 2. REST Fundamentals

### What is REST?
**REST = Representational State Transfer** — an architectural style for designing networked applications, defined by Roy Fielding. It uses standard HTTP methods and resources identified by URIs.

### Six REST principles
1. **Client-server separation** — UI concerns separated from data storage.
2. **Statelessness** — each request contains all information needed; server stores no client session state.
3. **Cacheability** — responses indicate whether they can be cached.
4. **Uniform interface** — consistent resource identification, manipulation through representations, self-descriptive messages, HATEOAS.
5. **Layered system** — intermediaries (proxies, gateways) can exist between client and server.
6. **Code on demand (optional)** — servers can send executable code to clients (rarely used in practice).

### REST vs RESTful
- **REST** is the architectural style.
- **RESTful** describes an API that follows REST principles.

### Resource, Endpoint, URL
- **Resource:** an object/data entity exposed by the API (e.g. `students`).
- **Endpoint:** a URL path where an API is accessible (e.g. `/api/students/`).
- **URL/URI:** identifier for the resource.
- **CRUD:** Create, Read, Update, Delete mapped to `POST`, `GET`, `PUT/PATCH`, `DELETE`.

### API Request-Response Cycle
```text
Client → HTTP Request → Server/API → Processing → HTTP Response → Client
```

---

## 3. JSON

### What is JSON?
**JSON (JavaScript Object Notation)** is a lightweight text format for data exchange.

```json
{
  "id": 1,
  "name": "Alice",
  "is_active": true,
  "marks": [90, 85, 88],
  "address": {"city": "Kochi"}
}
```

### JSON vs Python dictionary
| JSON | Python |
|---|---|
| `true` / `false` | `True` / `False` |
| `null` | `None` |
| Keys must be double-quoted strings | Keys can be strings (and other hashables) |
| Only double quotes for strings | Single or double quotes |
| No trailing commas | Trailing commas allowed |
| No tuples | Tuples allowed |

### JSON data types
String, number, boolean, `null`, object, array.

### Serialization / Deserialization
- **Serialization:** converting Python objects to a JSON string (`json.dumps()`).
- **Deserialization:** converting JSON text to Python objects (`json.loads()`).

```python
import json

data = {"name": "Alice", "age": 20}
text = json.dumps(data)          # serialization
obj = json.loads(text)           # deserialization
```

JSON is commonly used in REST APIs because it is lightweight, human-readable, language-independent and supported everywhere.

---

## 4. HTTP Refresher

- **HTTP** — HyperText Transfer Protocol (plain text); **HTTPS** — HTTP over TLS (encrypted).
- **Request:** method, URL, headers, body.
- **Response:** status line, headers, body.
- **Methods:** `GET` (read), `POST` (create/process), `PUT` (replace), `PATCH` (partial update), `DELETE` (remove).
- **Safe methods:** do not change server state (`GET`, `HEAD`, `OPTIONS`).
- **Idempotent methods:** repeating the same request has the same effect (`GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`).
- **Headers:** `Content-Type` (type of body sent), `Accept` (type client expects), `Authorization` (credentials).
- **Cookies:** small data stored by the browser and sent with requests; `Set-Cookie` sets them.
- **Caching:** storing responses to reduce repeated requests (`Cache-Control`, `ETag`, `Last-Modified`).
- **Session:** server-side state associated with a client via a session ID.

### Status codes
- `200 OK`, `201 Created`, `204 No Content`
- `301`/`302` redirects, `304 Not Modified`
- `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `429 Too Many Requests`
- `500`, `502`, `503`, `504` server errors

**401 vs 403:** 401 = not authenticated; 403 = authenticated but not allowed.

---

## 5. Django vs DRF

### What is Django REST Framework?
**DRF** is a powerful toolkit built on Django for building REST APIs.

### Django vs DRF
| Django | DRF |
|---|---|
| Full-stack web framework | Toolkit for REST APIs |
| Uses templates and forms | Uses serializers and API views |
| Returns HTML by default | Returns JSON/data by default |
| Session/auth via forms | Token/JWT/session authentication |
| Views: FBV/CBV | Views: `APIView`, generics, viewsets |
| Built-in admin and ORM | Uses Django ORM and admin alongside |

### DRF advantages
- Browsable API for testing endpoints
- Serializers for validation and conversion
- Authentication/permission classes
- Pagination, filtering, throttling and versioning
- Generic views and viewsets reduce boilerplate

### DRF Request and Response
- `request.data` — parsed request body (JSON/form)
- `request.query_params` — query parameters
- `Response(data, status=...)` — serializes data (e.g. JSON) and sets content type

---

## 6. Serializers

### What is a serializer?
A serializer converts complex data (model instances, querysets) to and from native Python/JSON data, and validates incoming data.

### What is deserialization?
Converting incoming JSON/request data back into Python objects/model instances.

### `Serializer` vs `ModelSerializer`
- `Serializer`: manually define fields and `create()`/`update()` methods.
- `ModelSerializer`: automatically generates fields from a model and implements `create()`/`update()`.

```python
from rest_framework import serializers
from .models import Student

class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "age", "email"]
```

### Serializer fields and options
- `CharField`, `IntegerField`, `EmailField`, `DateField`, `JSONField`
- `read_only_fields` — included in responses only
- `write_only=True` — accepted in input, omitted in output (e.g. password)
- `required=False`, `default`, `allow_null=True`, `allow_blank=True`
- `source` — map serializer field to a different attribute
- `method`/`SerializerMethodField` — computed fields
- Nested serializers for relations

### Validation
```python
class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = "__all__"

    def validate_age(self, value):
        if value < 5:
            raise serializers.ValidationError("Age must be at least 5")
        return value

    def validate(self, attrs):
        if attrs.get("age", 0) < 5 and not attrs.get("guardian"):
            raise serializers.ValidationError("Minor student needs a guardian")
        return attrs

    def create(self, validated_data):
        return Student.objects.create(**validated_data)
```

- `serializer.is_valid()` runs validation
- `serializer.errors` contains field errors
- `serializer.validated_data` contains cleaned data
- `serializer.save()` calls `create()` or `update()`

---

## 7. DRF Views

### Function-Based Views (FBV)
```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status

@api_view(["GET", "POST"])
def students(request):
    if request.method == "GET":
        serializer = StudentSerializer(Student.objects.all(), many=True)
        return Response(serializer.data)
    if request.method == "POST":
        serializer = StudentSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

### `APIView`
Class-based view with methods `get()`, `post()`, `put()`, `patch()`, `delete()`.

### Generic views
- `ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`
- Use `queryset`, `serializer_class`

### ViewSets and Routers
- `ModelViewSet` provides list/create/retrieve/update/partial_update/destroy.
- `DefaultRouter` generates URLs automatically.

### Choosing a style
- FBV: simple, explicit control.
- `APIView`: class-based control.
- Generics: standard CRUD quickly.
- Viewsets: large APIs with consistent routing.

### Browsable API
DRF's human-friendly HTML interface for exploring and testing endpoints in a browser based on request `Accept` header / format.

### Content negotiation
Selecting the response renderer based on client preferences (`Accept` header, format suffix, query parameter).

---

## 8. Authentication and Permissions

- **Authentication:** who is making the request.
- **Authorization:** what they are allowed to do.

Common authentication classes:
- `SessionAuthentication` (uses Django sessions/cookies)
- `TokenAuthentication` (token in `Authorization: Token <key>`)
- `JWTAuthentication` (simplejwt: `Authorization: Bearer <token>`)
- `BasicAuthentication` (username/password; only over HTTPS)

Common permission classes:
- `AllowAny`
- `IsAuthenticated`
- `IsAdminUser`
- `IsAuthenticatedOrReadOnly`
- `DjangoModelPermissions`
- Custom permissions by overriding `has_permission()` / `has_object_permission()`

```python
from rest_framework.permissions import IsAuthenticated
from rest_framework.decorators import api_view, permission_classes

@api_view(["GET"])
@permission_classes([IsAuthenticated])
def profile(request):
    return Response({"username": request.user.username})
```

### Authentication vs Authorization
Authentication verifies identity; authorization checks permissions. A user can be authenticated (logged in) but not authorized (e.g. 403 Forbidden).

---

## 9. Pagination, Filtering, Search and Ordering

- **PageNumberPagination:** `?page=2&page_size=10`
- **LimitOffsetPagination:** `?limit=10&offset=20`
- **CursorPagination:** cursor-based, stable for large/real-time data

Filtering options:
- Manual query-param filtering (`request.query_params.get(...)`)
- `django-filter` library
- DRF `SearchFilter` (`?search=alice`) and `OrderingFilter` (`?ordering=-age`)

---

## 10. Throttling, Versioning and Caching

- **Throttling:** rate limiting (requests per minute/hour) — `AnonRateThrottle`, `UserRateThrottle`, custom throttles.
- **Versioning:** API version in URL (`/api/v1/`), query param, header or namespace.
- **Caching:** cache responses with `@cache_page`, low-level cache API, or HTTP cache headers.

---

## 11. Status Codes in DRF

Use `rest_framework.status` constants:
- `200 OK`, `201 CREATED`, `202 ACCEPTED`, `204 NO_CONTENT`
- `400 BAD_REQUEST`, `401 UNAUTHORIZED`, `403 FORBIDDEN`, `404 NOT_FOUND`, `405 METHOD_NOT_ALLOWED`, `409 CONFLICT`, `422 UNPROCESSABLE_ENTITY`, `429 TOO_MANY_REQUESTS`
- `500 INTERNAL_SERVER_ERROR`

---

## 12. Testing DRF

- `APITestCase` / `APIClient`
- Test endpoints for status codes and response data
- Test authentication and permissions
- Test serializer validation
- Use Postman/Insomnia/browsable API for manual testing

```python
from rest_framework.test import APITestCase
from rest_framework import status

class StudentAPITest(APITestCase):
    def test_list_students(self):
        response = self.client.get("/api/students/")
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```

---

## 13. Questions to Be Ready For

1. What is an API, and what are its advantages/disadvantages?
2. What is REST? Name the six REST principles.
3. Difference between REST and RESTful.
4. What is statelessness?
5. What is CRUD and how does it map to HTTP methods?
6. Difference between `PUT` and `PATCH`.
7. Difference between `GET` and `POST`.
8. What is JSON? Difference between JSON and a Python dict?
9. What is serialization/deserialization in DRF?
10. Difference between `Serializer` and `ModelSerializer`.
11. What are serializer fields? What is `read_only` vs `write_only`?
12. What is `validate_<field>()` vs `validate()`?
13. What is `request.data` vs `request.query_params`?
14. Different types of DRF views (FBV, `APIView`, generics, viewsets)?
15. Difference between Django view and DRF `APIView`?
16. What is authentication vs authorization? Common auth classes?
17. Common permission classes and how to create a custom permission?
18. What is the browsable API?
19. What is content negotiation?
20. Pagination types in DRF?
21. What is throttling?
22. How do you handle API versioning?
23. What is `select_related`/`prefetch_related` and why do they matter in APIs?
24. How do you test a DRF API?
25. What is CORS and why is it needed for API clients?
