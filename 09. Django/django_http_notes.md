# Django + HTTP — A Readable Study Guide

**Goal:** understand how HTTP and Django work together — from the moment a user enters a URL until the browser displays the final page.

This guide has two parts. **Part 1** explains HTTP, the language browsers and servers use to talk. **Part 2** explains how Django receives an HTTP request, processes it and sends a response. Read HTTP first: Django will make much more sense once you know what a request and response actually contain.

## How to Study This File

1. **Read Part 1 with browser developer tools open.** Open the Network tab on any website, reload, and inspect a request: method, URL, status code, request headers, response headers and body.
2. **Draw the request/response cycle from memory** after each part. If you cannot draw it, re-read the lifecycle diagram.
3. **Type the code examples yourself.** Build a tiny Django project and add one URL, view, template and form as you go.
4. **Test every example with `curl` or the browser.** Change one thing at a time and observe the status code and headers.
5. **Use the Quick Revision and Checkpoint at the end as a self-test.** If you cannot explain a term in plain language, go back to that section.

> **Big picture:**
> ```text
> Browser ── HTTP Request ──► Django (middleware → URLs → view → model/template) ── HTTP Response ──► Browser
> ```
> HTTP is **stateless**: each request stands alone. Cookies, sessions and tokens add memory on top.

---

# Part 1 — HTTP

## 1. What is HTTP?

**HTTP = HyperText Transfer Protocol.** It is an application-layer protocol used for communication between a client and a server.

```text
Client  ── HTTP Request  ──►  Server
Client  ◄── HTTP Response ──  Server
```

**Plain-language view:** HTTP is the agreed format for "please give me this page" and "here it is" (or "not found", "go here instead", and so on). It defines how requests are written, how responses are written, what methods exist and what status codes mean.

**Stateless:** each request is independent; the server does not automatically remember previous requests. State is added with cookies, sessions or tokens.

**Why stateless matters:** a server can handle requests from many users without remembering each conversation in memory. Any state you need (logged-in user, shopping cart) must be stored somewhere: client-side (cookies, tokens) or server-side (sessions keyed by a cookie).

---

## 2. Client-Server Architecture

- **Client:** browser, mobile app, `curl`, Postman — sends requests.
- **Server:** backend application (Django, Nginx, etc.) — receives requests and sends responses.

**How they interact:** the client builds an HTTP request and sends it over the network (usually TCP port 80 for HTTP or 443 for HTTPS). The server parses it, runs application logic, and returns an HTTP response. The client renders or processes the response.

---

## 3. HTTP Request

A request contains:

1. **Method** — GET, POST, PUT, PATCH, DELETE, etc.
2. **URL** — scheme, domain, port, path, query string
3. **Headers** — metadata such as `Content-Type`, `Authorization`, `Accept`, `Cookie`
4. **Body** — data sent with POST/PUT/PATCH (JSON, form data, files)
5. **Cookies** — stored by the browser and sent back automatically to the same domain

### Example

```http
POST /api/students/ HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123

{"name": "Alice", "age": 20}
```

**Reading the example:** the method is `POST`; the path is `/api/students/`; headers describe the request (who is sending it, what format the body is in, who is authorized); the body is JSON data.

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

**What "safe" and "idempotent" mean:**
- **Safe:** the method should not change server state. GET, HEAD and OPTIONS are safe.
- **Idempotent:** repeating the same request has the same effect as sending it once. GET, PUT, DELETE, HEAD and OPTIONS are idempotent. POST is not: sending POST twice may create two records.

- **GET vs POST:** GET puts data in the URL/query string and is readable/cacheable; POST sends data in the body and is used for changes/creation.
- **PUT vs PATCH:** PUT replaces the whole resource; PATCH modifies only the supplied fields.

**Plain-language examples:** GET `/students/1/` reads one student; POST `/students/` creates one; PUT `/students/1/` replaces the entire record; PATCH `/students/1/` changes only the fields you send; DELETE `/students/1/` removes it.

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
- **403 vs 404:** 403 means access denied; 404 means the resource is not found (also used to avoid leaking whether a resource exists).
- **301 vs 302:** 301 is permanent; 302 is temporary.

**Memory aid:** 2xx = worked, 3xx = look elsewhere, 4xx = you (the client) made a mistake, 5xx = the server failed.

---

## 5. HTTP Headers

**Headers are key-value metadata** sent with requests and responses. They describe the message rather than carry the main content.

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
- `Content-Type` describes the body being sent: "the data I am sending is JSON/HTML/form data."
- `Accept` tells the server what response type the client wants: "please send me JSON/HTML."

**Example:** a client sends `Content-Type: application/json` and `Accept: application/json`; the server replies with `Content-Type: application/json` if it can satisfy that.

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

**Plain-language view:** a cookie is a small note the server asks the browser to keep and show again on future visits to the same site. Because the browser sends it automatically, it is useful for session IDs and preferences — but it also means cookies must be protected carefully.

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

**Cookie vs session:** cookies store data on the client; sessions store data on the server and use a cookie (or URL) to carry the session ID. The client only holds the ID; the actual data stays on the server, which is safer for sensitive state.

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

**How validation works:** the browser already has a copy. It asks the server "has this changed?" using `If-None-Match` (with the ETag) or `If-Modified-Since`. If nothing changed, the server answers `304 Not Modified` with no body, and the browser reuses its cached copy. This saves bandwidth and time.

**HTTP cache vs browser storage:** the HTTP cache stores actual responses according to HTTP headers; localStorage/sessionStorage store application data accessible from JavaScript; cookies are small and sent automatically with requests; sessions live on the server.

---

# Part 2 — Django

## 9. What is Django?

Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It includes an ORM, URL routing, templating, forms, authentication, admin and security features out of the box.

### MVT Architecture
- **Model** — data layer (database tables via ORM)
- **View** — business logic; receives request and returns response
- **Template** — presentation layer (HTML)

Django's MVT is similar to MVC: Django's "View" is like a controller (it contains the logic), and the template is the view (the presentation).

**Plain-language view:** a request arrives, Django's URL router picks a view, the view talks to models if it needs data, renders a template (or JSON) and returns a response. Each layer has one job: data, logic, presentation.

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

**Project vs app:** a **project** is the whole Django site (settings, root URLs, deployment config). An **app** is a reusable module with a focused job (students, blog, orders), with its own models, views, URLs and templates. One project usually contains several apps.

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

**How to read it:**
1. The browser sends a request.
2. Middleware processes the request before it reaches the view (security, sessions, authentication, etc.).
3. The URL resolver matches the path against `urlpatterns` and selects a view.
4. The view runs: it may query models through the ORM, process a form or call services.
5. There is not always a template — API views can return JSON directly. If a template is rendered, Django builds HTML from context.
6. The view returns an `HttpResponse`.
7. Middleware processes the response on the way out.
8. The browser receives the status code, headers and body.

**Study tip:** be able to draw this diagram from memory, including one example of what happens at each stage.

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

**How to understand URLs:** `urlpatterns` is an ordered list of patterns. Django checks each pattern top to bottom; when a pattern matches, the captured parts (for example `student_id=10`) are passed to the view as keyword arguments. Using `name=` lets you build URLs by name instead of hardcoding paths, so changing a URL only requires changing one place.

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

**What each response helper does:**
- `HttpResponse("Hello")` — plain response, default content type text/html.
- `render(request, template, context)` — renders a template with context and returns an `HttpResponse`.
- `JsonResponse(data)` — serializes a dict to JSON and sets `Content-Type: application/json`.
- `redirect("home")` — returns a 302 redirect to a URL name or path.
- `get_object_or_404(Model, ...)` — fetches an object or raises `Http404` if missing.

**Study tip:** build a view that handles both GET (show a page) and POST (create something and redirect) and test both with the browser and `curl`.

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

**How to understand templates:**
- `{{ variable }}` outputs a value; `{% tag %}` performs logic.
- **Template inheritance** lets a `base.html` hold the shared layout and child templates fill `{% block %}` sections.
- `{% for %}...{% empty %}` handles empty lists cleanly.
- `{% url %}` reverses named URLs; `{% csrf_token %}` inserts the hidden CSRF token in a form.
- Filters transform output (`|upper`, `|date`, `|default`).
- `{% load static %}` enables `{% static 'css/style.css' %}` for static files.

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

**How forms work:**
- On GET, an unbound form renders empty fields.
- On POST, the form is bound to `request.POST`; `is_valid()` runs field validation and `clean_<field>()` methods.
- `cleaned_data` holds validated values; `form.errors` holds error messages for re-display.
- `form.save()` creates or updates the model instance for a `ModelForm`.
- If invalid, the view renders the same form with errors so the user can correct them.

**CSRF:** Cross-Site Request Forgery tricks an authenticated user's browser into sending unwanted requests. Django's CSRF middleware checks a token in POST forms. Always include `{% csrf_token %}` in POST forms and send the CSRF token with AJAX requests. Requests without a valid token are rejected with `403 Forbidden`.

**Other security connections:** XSS is prevented mainly by auto-escaping template variables (do not mark untrusted input as safe); CORS controls which origins can make cross-origin browser requests (relevant when a separate frontend calls your API).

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

---

## Practice Tasks (Do These Without Notes)

1. Using `curl -i`, request a webpage and label the status line, response headers and body.
2. Explain the difference between `Content-Type` and `Accept` using a JSON POST example.
3. For each status code, give a matching Django scenario: 200, 201, 204, 302, 400, 401, 403, 404, 405, 500.
4. Draw the Django request-response lifecycle and describe what middleware sees on the request and response phases.
5. Add a `Student` model, list view, detail view and template to a small project. Use named URLs.
6. Create a `ModelForm` to add a student. Validate that age is at least 5, show errors and include `{% csrf_token %}`.
7. Explain why POST needs a CSRF token and what a 403 response means if it is missing.

---

## Final Checkpoint

You are ready when you can:

- Explain HTTP, statelessness, client-server architecture, requests, responses, headers and cookies in plain language.
- Choose the right HTTP method and status code for a scenario, and explain `GET` vs `POST`, `PUT` vs `PATCH`, `401` vs `403` and `301` vs `302`.
- Explain cookies vs sessions and how Django handles each.
- Explain HTTP caching and the difference between browser cache, localStorage, sessionStorage, cookies and sessions.
- Describe Django MVT, a project vs an app, the key project files and the full request-response lifecycle.
- Write URL patterns with converters and named URLs, and views using `HttpResponse`, `render`, `redirect`, `JsonResponse` and `get_object_or_404`.
- Write DTL templates with inheritance, loops, conditions and URLs.
- Build and validate a `ModelForm`, display errors and explain CSRF protection.
