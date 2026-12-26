# Django REST Framework — A Readable Theory Study Guide

This guide explains the ideas behind REST APIs and Django REST Framework (DRF): what an API is, how REST works, why JSON is used, how serializers validate data, how DRF views and authentication work, and what to say in interviews.

**How this fits the repository:** read [`django_http_notes.md`](./django_http_notes.md) first if HTTP and Django are new. Then study this theory file and build the API step by step with [`drf_practical.md`](./drf_practical.md).

## How to Study This File

1. **Read one section, then explain it out loud** as if a teammate asked you. Use the "plain-language idea" line to start.
2. **Type the code snippets** into a small DRF project and test them with `curl`, Postman or the browsable API.
3. **Draw the request flow** for a DRF endpoint: URL → view → serializer validation → model/ORM → `Response` → JSON.
4. **Do the 25 self-test questions at the end without looking.** Then check the model answers and revisit weak sections.
5. **Compare Django and DRF directly:** when would you return `render()` HTML and when would you return `Response(serializer.data)`?

> **Big picture:**
> ```text
> Client (JSON) → URL → DRF view → serializer (validate/deserialize) → Django ORM/model
> → serializer (serialize) → DRF Response (JSON) → Client
> ```
> DRF sits on top of Django and replaces HTML template plumbing with serializers, API views, authentication classes and a JSON-friendly response layer.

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
- RPC (for example gRPC)
- Library/framework-level APIs

**Plain-language idea:** an API is a contract. The client does not need to know how the server works internally; it only needs to know the endpoints, the request format and the response format. Good APIs are predictable and hide implementation details.

---

## 2. REST Fundamentals

### What is REST?
**REST = Representational State Transfer** — an architectural style for designing networked applications, defined by Roy Fielding. It uses standard HTTP methods and resources identified by URIs.

### Six REST principles
1. **Client-server separation** — UI concerns are separated from data storage.
2. **Statelessness** — each request contains all the information needed; the server stores no client session state.
3. **Cacheability** — responses indicate whether they can be cached.
4. **Uniform interface** — consistent resource identification, manipulation through representations, self-descriptive messages, HATEOAS.
5. **Layered system** — intermediaries (proxies, gateways) can exist between client and server.
6. **Code on demand (optional)** — servers can send executable code to clients (rarely used in practice).

### REST vs RESTful
- **REST** is the architectural style.
- **RESTful** describes an API that follows REST principles.

### Resource, Endpoint, URL
- **Resource:** an object/data entity exposed by the API (for example `students`).
- **Endpoint:** a URL path where the API is accessible (for example `/api/students/`).
- **URL/URI:** identifier for the resource.
- **CRUD:** Create, Read, Update, Delete mapped to `POST`, `GET`, `PUT/PATCH`, `DELETE`.

### API Request-Response Cycle
```text
Client → HTTP Request → Server/API → Processing → HTTP Response → Client
```

**How to understand REST in practice:** URLs represent *things* (nouns like `/students/`), and HTTP methods represent *actions* (verbs). So `GET /students/` lists students, `POST /students/` creates one, `GET /students/5/` reads one, `PUT /students/5/` replaces one, `PATCH /students/5/` partially updates one, and `DELETE /students/5/` removes one. Statelessness means authentication/authorization information must travel with every request (for example a token), because the server does not remember the previous request.

**HATEOAS** means responses include links to related actions/resources; many real APIs use a pragmatic subset of REST rather than every principle.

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

**How to understand it:** JSON has a small, fixed set of types and strict syntax (double quotes, no comments, no trailing commas). In DRF, *serialization* has a broader meaning: converting model instances/querysets into Python primitives that render as JSON, and converting incoming parsed JSON back into Python objects/models while validating them.

**Quick experiment:** print `json.dumps({"ok": True, "nothing": None})` and `json.dumps(("a", 1))` (notice Python tuple becomes a JSON array).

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

**How to use status codes in an API:**
- `200` for successful GET/PUT/PATCH, `201` for successful POST creating a resource, `204` for successful DELETE with no body.
- `400` for invalid request data (serializer validation errors in DRF), `401` when credentials are missing/invalid, `403` when the user is known but lacks permission, `404` when the object does not exist, `405` for an unsupported method on that URL.
- `409` for conflicts (duplicate/state conflict), `429` when throttled.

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
- `Response(data, status=...)` — serializes data (for example JSON) and sets content type

**Plain-language idea:** Django gives you the models, ORM, URLs and admin; DRF adds the API layer. In a normal Django view you would render a template; in a DRF view you wrap data in a serializer and return a `Response`, and DRF performs content negotiation to render JSON (or the browsable HTML API).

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
- `write_only=True` — accepted in input, omitted in output (for example password)
- `required=False`, `default`, `allow_null=True`, `allow_blank=True`
- `source` — map a serializer field to a different attribute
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

**How to understand serializers:**
- **Output direction (serialization):** model instance → serializer → Python primitives → JSON response. With `many=True`, a queryset becomes a list.
- **Input direction (deserialization + validation):** JSON → serializer → validation → `validated_data` → `create()`/`update()` via `save()`.
- Field-level `validate_<field>()` validates one field and returns its cleaned value. Object-level `validate(attrs)` sees all fields together and returns `attrs` (or raises `ValidationError`).
- `read_only_fields` and `read_only=True` reject/ignore input and show values only in responses. `write_only=True` accepts input but hides the value from output.
- `SerializerMethodField` defines a computed read-only field: `def get_full_name(self, obj): ...`.

**Study tip:** make one field invalid on purpose and inspect `serializer.errors`; then fix it and inspect `serializer.validated_data`.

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

**Plain-language idea:** `@api_view` turns a Django function into an API view that receives DRF's `Request`, returns DRF's `Response` and handles method checks. `APIView` is the class-based equivalent. Generic views implement standard list/create/retrieve/update/delete patterns with minimal code. ViewSets group related actions into one class and a router generates the URL patterns. Higher-level abstractions save code, but FBV/APIView make custom logic easiest to see — start there.

**Content negotiation example:** opening `http://localhost:8000/api/students/` in a browser may show DRF's HTML page; sending `Accept: application/json` (or using `curl`) returns JSON.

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
Authentication verifies identity; authorization checks permissions. A user can be authenticated (logged in) but not authorized (for example `403 Forbidden`).

**How to understand it:** authentication runs first and attaches `request.user` (or `AnonymousUser`). Permission classes then decide whether that user may perform the request. If authentication fails, DRF returns `401`; if authentication succeeds but permission fails, it returns `403`. Custom permissions are plain classes with `has_permission(self, request, view)` for view-level checks and `has_object_permission(self, request, view, obj)` for object-level checks (for example "only the owner can edit this student").

**Token flow idea:** the client logs in → server returns a token → client sends `Authorization: Token <key>` on later requests → DRF authenticates the token and sets `request.user`.

---

## 9. Pagination, Filtering, Search and Ordering

- **PageNumberPagination:** `?page=2&page_size=10`
- **LimitOffsetPagination:** `?limit=10&offset=20`
- **CursorPagination:** cursor-based, stable for large/real-time data

Filtering options:
- Manual query-param filtering (`request.query_params.get(...)`)
- `django-filter` library
- DRF `SearchFilter` (`?search=alice`) and `OrderingFilter` (`?ordering=-age`)

**How to understand it:**
- **Pagination** splits large results into pages. Page-number pagination is intuitive; limit/offset works like SQL `LIMIT/OFFSET`; cursor pagination avoids shifting results when new rows are inserted.
- **Filtering** narrows by specific field values (`?department=Engineering`).
- **Search** looks for a term across configured fields (`?search=alice`).
- **Ordering** sorts by allowed fields; a leading `-` means descending (`?ordering=-age`).
- Filtering/search/ordering can be done manually in FBVs, or automatically through DRF filter backends and settings.

---

## 10. Throttling, Versioning and Caching

- **Throttling:** rate limiting (requests per minute/hour) — `AnonRateThrottle`, `UserRateThrottle`, custom throttles.
- **Versioning:** API version in URL (`/api/v1/`), query param, header or namespace.
- **Caching:** cache responses with `@cache_page`, low-level cache API, or HTTP cache headers.

**Plain-language idea:**
- **Throttling** protects the API from abuse and excessive load; excess requests receive `429 Too Many Requests`.
- **Versioning** lets you change the API without breaking old clients. URL-path versioning (`/api/v1/students/`) is the simplest to see and test.
- **Caching** avoids repeating expensive work. Be careful to vary caches by user/authentication when responses differ per user.

---

## 11. Status Codes in DRF

Use `rest_framework.status` constants:
- `200 OK`, `201 CREATED`, `202 ACCEPTED`, `204 NO_CONTENT`
- `400 BAD_REQUEST`, `401 UNAUTHORIZED`, `403 FORBIDDEN`, `404 NOT_FOUND`, `405 METHOD_NOT_ALLOWED`, `409 CONFLICT`, `422 UNPROCESSABLE_ENTITY`, `429 TOO_MANY_REQUESTS`
- `500 INTERNAL_SERVER_ERROR`

**Study tip:** use the constants (`status.HTTP_201_CREATED`) instead of magic numbers — the names document intent and avoid typos.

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

**How to test well:** test happy paths (valid requests return expected data/status), validation failures (invalid data returns `400` with field errors), not-found cases (`404`), authentication (`401` without credentials) and permissions (`403` when logged in without rights). `self.client` is DRF's test client; `response.data` holds the parsed response content; `response.status_code` holds the status.

---

## 13. Self-Test — 25 Questions with Model Answers

Cover the answers, answer each aloud, then check. These are the interview-style questions from the original notes, with concise model answers to help you revise.

1. **What is an API, and what are its advantages/disadvantages?**
   A set of rules letting software applications communicate. Advantages: reuse, separated frontend/backend, integration, cross-language clients, scaling. Disadvantages: security needs, latency/network dependency, versioning/maintenance, risk of exposing sensitive data.

2. **What is REST? Name the six REST principles.**
   REST (Representational State Transfer) is an architectural style using HTTP methods and resource URIs. Principles: client-server separation, statelessness, cacheability, uniform interface, layered system, optional code on demand.

3. **Difference between REST and RESTful.**
   REST is the architectural style; RESTful describes an API that follows REST principles.

4. **What is statelessness?**
   Each request contains all information needed to process it; the server does not keep client session state between requests (state is carried via tokens/cookies or stored by the client).

5. **What is CRUD and how does it map to HTTP methods?**
   Create → `POST`, Read → `GET`, Update → `PUT` (full) / `PATCH` (partial), Delete → `DELETE`.

6. **Difference between `PUT` and `PATCH`.**
   `PUT` replaces the entire resource; `PATCH` applies a partial update to supplied fields.

7. **Difference between `GET` and `POST`.**
   `GET` reads data, puts parameters in the URL/query string and is safe and idempotent. `POST` sends data in the body to create/process something and is neither safe nor idempotent.

8. **What is JSON? Difference between JSON and a Python dict?**
   JSON is a lightweight text data-interchange format. Differences: JSON uses `true/false/null` (Python `True/False/None`), requires double-quoted string keys, has no trailing commas, no tuples, and is text (a dict is an in-memory Python object).

9. **What is serialization/deserialization in DRF?**
   Serialization converts model instances/querysets into Python primitives/JSON for output. Deserialization converts incoming JSON/request data into validated Python objects/model instances.

10. **Difference between `Serializer` and `ModelSerializer`.**
    `Serializer` requires you to define fields and `create()`/`update()` manually. `ModelSerializer` auto-generates fields from a model and implements `create()`/`update()`.

11. **What are serializer fields? What is `read_only` vs `write_only`?**
    Fields define how values are converted and validated. `read_only` fields appear only in output; `write_only` fields accept input but are omitted from output (for example passwords).

12. **What is `validate_<field>()` vs `validate()`?**
    `validate_<field>()` validates one field and returns its cleaned value. `validate()` receives all fields together for object-level/cross-field validation and returns `attrs`.

13. **What is `request.data` vs `request.query_params`?**
    `request.data` is the parsed request body (JSON/form data). `request.query_params` contains the URL query string parameters.

14. **What are the different types of DRF views (FBV, `APIView`, generics, viewsets)?**
    Function-based views with `@api_view`; class-based `APIView`; generic views (`ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`, etc.); viewSets (`ModelViewSet`) with routers that generate URLs.

15. **Difference between a Django view and a DRF `APIView`?**
    A Django view receives `HttpRequest` and returns `HttpResponse` (often rendered HTML). A DRF `APIView` receives DRF `Request`, returns DRF `Response`, uses content negotiation (JSON/browsable API), authentication/permission classes and API-specific exception handling.

16. **What is authentication vs authorization? Common auth classes?**
    Authentication identifies the user; authorization decides what the user may do. Common auth classes: `SessionAuthentication`, `TokenAuthentication`, `JWTAuthentication`, `BasicAuthentication`.

17. **Common permission classes and how to create a custom permission?**
    `AllowAny`, `IsAuthenticated`, `IsAdminUser`, `IsAuthenticatedOrReadOnly`, `DjangoModelPermissions`. Custom permission: subclass `BasePermission` and override `has_permission(request, view)` (and optionally `has_object_permission(request, view, obj)`).

18. **What is the browsable API?**
    DRF's human-friendly HTML interface for exploring and testing endpoints in a browser, selected through content negotiation based on the request's `Accept` header/format.

19. **What is content negotiation?**
    The process of selecting the response renderer/media type based on client preferences (`Accept` header, format suffix or query parameter).

20. **Pagination types in DRF?**
    `PageNumberPagination`, `LimitOffsetPagination` and `CursorPagination`.

21. **What is throttling?**
    Rate limiting requests (per minute/hour) to prevent abuse; built-in `AnonRateThrottle`, `UserRateThrottle` and custom throttles.

22. **How do you handle API versioning?**
    Put the version in the URL (`/api/v1/`), query parameter, header or namespace so old clients keep working while the API evolves.

23. **What is `select_related`/`prefetch_related` and why do they matter in APIs?**
    Query optimizations that avoid the N+1 query problem: `select_related` uses a SQL JOIN for foreign-key/one-to-one relations; `prefetch_related` runs separate queries and joins in Python for many-to-many/reverse relations. In APIs they reduce database load and response time.

24. **How do you test a DRF API?**
    Use `APITestCase`/`APIClient` to check status codes, response data, validation errors, authentication and permissions; manually test with Postman/Insomnia or the browsable API.

25. **What is CORS and why is it needed for API clients?**
    CORS (Cross-Origin Resource Sharing) lets a server explicitly allow browser-based clients from another origin to call its API. Browsers enforce the same-origin policy, so a frontend on one origin calling an API on another needs CORS headers/permission.

---

## Final Checkpoint

You are ready when you can:

- Explain API, REST, its six principles, resources/endpoints, CRUD mapping and HTTP status codes.
- Explain JSON vs Python data, serialization/deserialization and JSON's role in APIs.
- Compare Django and DRF and explain when to use each.
- Write a `ModelSerializer` with field validation, object-level validation and read-only/write-only fields.
- Build CRUD endpoints with FBV/`@api_view` and explain `APIView`, generic views and viewsets.
- Explain `request.data` vs `request.query_params`, `401` vs `403`, and authentication vs authorization.
- Add pagination, filtering, search, ordering, throttling and versioning.
- Write `APITestCase` tests for CRUD, validation, auth and permissions.
- Answer the 25 self-test questions without notes.
