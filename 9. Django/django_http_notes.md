# 📚 Notes — Django + HTTP

> Goal: understand how HTTP and Django work together — from the moment a user enters a URL until the browser displays the final page.

---

# Part 1 — HTTP

## 1. What is HTTP?

**HTTP = HyperText Transfer Protocol.** It is an application-layer protocol used for communication between a client and a server.

```text
Client  ── HTTP Request  ──►  Server
Client  ◄── HTTP Response ──  Server
```

HTTP is **stateless**: each request is independent unless state is maintained using cookies/sessions or tokens.

---

## 2. Client-Server Architecture

- **Client:** browser, mobile app, `curl`, Postman — sends requests.
- **Server:** backend application (Django, Nginx, etc.) — receives requests and sends responses.

---

## 3. HTTP Request

A request contains:

1. **Method** — GET, POST, PUT, PATCH, DELETE, etc.
2. **URL** — scheme, domain, port, path, query string
3. **Headers** — metadata such as `Content-Type`, `Authorization`, `Accept`, `Cookie`
4. **Body** — data sent with POST/PUT/PATCH (JSON, form data, files)
5. **Cookies** — stored by browser and sent back automatically to the same domain

### Example

```http
POST /api/students/ HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123

{"name": "Alice", "age": 20}
```

### HTTP Methods

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Read resource | Yes | Yes |
| POST | Create resource / process data | No | No |
| PUT | Replace resource completely | No | Yes |
| PATCH | Partially update resource | No | No (usually) |
| DELETE | Delete resource | No | Yes |
| HEAD | Same as GET but headers only | Yes | Yes |
| OPTIONS | Describe communication options | Yes | Yes |

- **GET vs POST:** GET puts data in the URL/query string and is readable/cacheable; POST sends data in the body and is used for changes/creation.
- **PUT vs PATCH:** PUT replaces the whole resource; PATCH modifies only supplied fields.

---

## 4. HTTP Response

A response contains:

1. **Status code** — result of the request
2. **Headers** — `Content-Type`, `Content-Length`, `Set-Cookie`, `Cache-Control`, etc.
3. **Body** — HTML, JSON, file, etc.

### Status Codes

**2xx — Success**
- `200 OK` — request succeeded
- `201 Created` — new resource created
- `202 Accepted` — accepted for processing
- `204 No Content` — success with no body (common for DELETE)

**3xx — Redirection**
- `301 Moved Permanently` — resource has a new permanent URL
- `302 Found` — temporary redirect
- `304 Not Modified` — cached version is still valid

**4xx — Client Errors**
- `400 Bad Request` — invalid request syntax/data
- `401 Unauthorized` — authentication required or invalid credentials
- `403 Forbidden` — authenticated but lacks permission
- `404 Not Found` — resource does not exist
- `405 Method Not Allowed` — HTTP method not supported on that URL
- `409 Conflict` — conflict with current resource state
- `422 Unprocessable Content` — validation error (semantics)
- `429 Too Many Requests` — rate limit exceeded

**5xx — Server Errors**
- `500 Internal Server Error` — unhandled server-side error
- `502 Bad Gateway` — invalid upstream response
- `503 Service Unavailable` — server temporarily unavailable
- `504 Gateway Timeout` — upstream timed out

### Important differences

- **400 vs 401:** 400 means malformed/invalid request; 401 means authentication is missing/invalid.
- **401 vs 403:** 401 means "who are you?" (not authenticated); 403 means "I know who you are, but you cannot do this" (not authorized).
- **403 vs 404:** 403 means access denied; 404 means the resource is not found (also used to avoid leaking existence).
- **301 vs 302:** 301 is permanent; 302 is temporary.

---

## 5. HTTP Headers

### Request headers
- `Host` — target host
- `User-Agent` — client software
- `Accept` — media types the client can handle
- `Content-Type` — media type of request body
- `Authorization` — credentials/token
- `Cookie` — cookies sent by browser
- `Origin` — origin of request (used by CORS)
- `Referer` — page that led to this request

### Response headers
- `Content-Type` — media type of response body
- `Set-Cookie` — instructs browser to store a cookie
- `Cache-Control` — caching directives
- `Location` — redirect target
- `Allow` — allowed methods for a resource

### Content-Type vs Accept
- `Content-Type` describes the body being sent.
- `Accept` tells the server what response type the client wants.

---

## 6. Cookies

A **cookie** is small data stored by the browser and sent back with requests to the same domain. Cookies help HTTP remember state.

- Server sends: `Set-Cookie: sessionid=abc123; HttpOnly; Secure; SameSite=Lax`
- Browser sends: `Cookie: sessionid=abc123`
- **Session cookie:** removed when browser closes.
- **Persistent cookie:** has an expiry date.
- Flags:
  - `HttpOnly` — JavaScript cannot read it (protects session cookies from XSS)
  - `Secure` — sent only over HTTPS
  - `SameSite` — restricts cross-site sending (CSRF protection)

In Django, cookies can be read/set via `request.COOKIES` and `response.set_cookie()`.

---

## 7. Sessions

HTTP is stateless, so the server stores session data and gives the client a **session ID** (usually in a cookie).

```text
Client → login → Server creates session + sends session ID cookie
Client → later request with cookie → Server finds session data
```

Django sessions:
```python
request.session["user_id"] = user.id      # write
user_id = request.session.get("user_id")  # read
request.session.flush()                   # clear/logout
```

**Cookie vs session:** cookies store data on the client; sessions store data on the server and use a cookie (or URL) to carry the session ID.

---

## 8. HTTP Caching

Caching stores responses/resources to avoid repeated work and network transfer.

- **Browser cache:** stores static assets like CSS, JS, images.
- **Cache-Control:** directives such as `no-cache`, `max-age=3600`, `private`, `public`.
- **ETag:** a version identifier for a resource; client sends `If-None-Match` and server can reply `304 Not Modified`.
- **Last-Modified / If-Modified-Since:** time-based validation.
- **Expires:** older header specifying expiry time.

| Concept | What is cached |
|---|---|
| HTTP/browser cache | Responses/static resources |
| localStorage | Client-side key-value data (persistent) |
| sessionStorage | Client-side data for one tab/session |
| Cookies | Small pieces of data sent with every matching request |
| Server session | User state stored on the server |

---

# Part 2 — Django

## 9. What is Django?

Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It includes an ORM, URL routing, templating, forms, authentication, admin and security features out of the box.

### MVT Architecture
- **Model** — data layer (database tables via ORM)
- **View** — business logic; receives request and returns response
- **Template** — presentation layer (HTML)

Django's MVT is similar to MVC: Django's "View" is like a controller, and the template is the view.

---

## 10. Django Project Structure

```text
myproject/
├── manage.py
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── myapp/
    ├── migrations/
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    ├── views.py
    └── urls.py
```

Key files:
- `manage.py` — CLI utility for migrations, running server, tests, etc.
- `settings.py` — project configuration
- `urls.py` — URL routing
- `views.py` — request handlers
- `models.py` — database models
- `admin.py` — admin registration
- `apps.py` — app configuration

---

## 11. Django Request-Response Lifecycle

```text
Browser
  ↓
HTTP Request
  ↓
Middleware (request phase)
  ↓
URL Resolver (urls.py)
  ↓
View (views.py)
  ↓
Model/ORM ↔ Database
  ↓
Template rendering → HTTP Response
  ↓
Middleware (response phase)
  ↓
Browser
```

---

## 12. URLs and Views

### URLs
```python
from django.urls import path, include
from . import views

urlpatterns = [
    path("", views.home, name="home"),
    path("students/<int:student_id>/", views.student_detail, name="student_detail"),
    path("api/", include("api.urls")),
]
```

Path converters: `str`, `int`, `slug`, `uuid`, `path`.

Named URLs let you reverse paths:
```python
from django.urls import reverse, reverse_lazy

reverse("student_detail", args=[10])
# or in templates: {% url 'student_detail' student.id %}
```

`reverse_lazy()` evaluates the URL later — useful in class-based views or model methods where URLs may not be loaded yet.

### Views
```python
from django.http import HttpResponse, JsonResponse
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    return HttpResponse("Hello")

def student_list(request):
    students = Student.objects.all()
    return render(request, "students/list.html", {"students": students})

def student_detail(request, student_id):
    student = get_object_or_404(Student, pk=student_id)
    return JsonResponse({"id": student.id, "name": student.name})

def create_student(request):
    if request.method == "POST":
        # create logic
        return redirect("home")
    return render(request, "students/create.html")
```

Reading request data:
```python
request.GET.get("page")        # query parameters
request.POST.get("name")       # form data
request.headers.get("Accept")  # headers
request.COOKIES.get("sessionid")
```

---

## 13. Templates

Django Template Language (DTL):
```html
{% extends "base.html" %}
{% block content %}
  <h1>Students</h1>
  {% for student in students %}
    <p>{{ student.name }} — {{ student.age }}</p>
  {% empty %}
    <p>No students found.</p>
  {% endfor %}

  <a href="{% url 'student_detail' student.id %}">View</a>
  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
  </form>
{% endblock %}
```

Key tags: `{% if %}`, `{% for %}`, `{% url %}`, `{% csrf_token %}`, `{% extends %}`, `{% block %}`, `{% include %}`, `{% load static %}`.

Filters: `{{ name|upper }}`, `{{ date|date:"Y-m-d" }}`, `{{ value|default:"N/A" }}`.

---

## 14. Forms and CSRF

```python
from django import forms
from .models import Student

class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ["name", "age", "email"]

    def clean_age(self):
        age = self.cleaned_data["age"]
        if age < 5:
            raise forms.ValidationError("Age must be at least 5")
        return age
```

View:
```python
def create_student(request):
    form = StudentForm(request.POST or None)
    if request.method == "POST" and form.is_valid():
        form.save()
        return redirect("home")
    return render(request, "students/create.html", {"form": form})
```

**CSRF:** Cross-Site Request Forgery tricks an authenticated user's browser into sending unwanted requests. Django's CSRF middleware checks a token in POST forms. Always include `{% csrf_token %}` in POST forms and send the CSRF token with AJAX requests.

---

## 15. Quick Revision

- HTTP is stateless; cookies/sessions add state.
- Methods: GET read, POST create/process, PUT replace, PATCH partial, DELETE remove.
- 401 = not authenticated; 403 = not authorized.
- 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found, 500 Server Error.
- Django uses MVT: Model, View, Template.
- Request flow: middleware → URL resolver → view → ORM/template → response → middleware.
- CSRF token is required for POST forms.
- Use `reverse()`/`reverse_lazy()` and named URLs instead of hardcoding paths.
