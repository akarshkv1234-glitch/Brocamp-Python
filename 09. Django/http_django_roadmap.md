# HTTP + Django — A Readable Roadmap

This roadmap covers the full backend path in order: **how HTTP works → how a Django request is handled → how Django talks to a database and returns a response**. It is the checklist of topics to learn; use [`django_http_notes.md`](./django_http_notes.md) for the guided explanations, [`drf_theories.md`](./drf_theories.md) and [`drf_practical.md`](./drf_practical.md) for APIs, and `12. ORM/orm_topics.md` for deep ORM work.

**Star ratings** show depth/priority: more stars = more important and more deeply tested.

## How to Study This Roadmap

1. **Follow the order.** HTTP (Part A) comes before Django (Part B) because Django is a server that reads requests and writes responses.
2. **Keep one project open while reading.** Start with a `students` app and keep adding to it as you reach views, templates, forms, admin, auth, static files, caching and tests.
3. **Use browser DevTools or `curl -i` to inspect real requests and responses.** Headers and status codes become obvious when you see them.
4. **Tick a topic only when you can explain it and demonstrate it.** Reading is not enough.
5. **Finish each part with the checkpoint at the end of this file.**

> **Core mental model:**
> ```text
> HTTP request → Django middleware → URL resolver → view → models/ORM or templates → HttpResponse → middleware → HTTP response
> ```
> Everything in Part A describes the request/response message. Everything in Part B describes how Django processes that message and produces content.

---

# Part A — HTTP and Web Fundamentals

## 1. HTTP Fundamentals ⭐⭐⭐⭐⭐

**Plain-language idea:** HTTP is the set of rules a client and server use to exchange requests and responses. The client asks; the server answers. Each request is independent unless state is stored with cookies, sessions or tokens.

**Topics to cover:**
- What is HTTP?
- Client-server architecture
- Request and response
- Request-response cycle
- HTTP protocol basics
- Stateless nature of HTTP
- HTTP vs HTTPS
- HTTP versions (basic awareness: HTTP/1.1, HTTP/2, HTTP/3)

### HTTP Methods
- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`
- Safe methods
- Idempotent methods
- `GET` vs `POST`
- `PUT` vs `PATCH` (full replace vs partial update)
- `POST` vs `PUT`

**How to understand it:**
- **HTTP vs HTTPS:** HTTPS is HTTP carried over TLS, so headers, body and cookies are encrypted in transit. Modern production sites always use HTTPS.
- **Safe** methods do not change server state (`GET`, `HEAD`, `OPTIONS`). **Idempotent** methods can be repeated with the same effect (`GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`); `POST` is not idempotent.
- **GET vs POST:** GET reads and puts parameters in the URL; POST sends data in the body and is used to create/process data.
- **PUT vs PATCH:** PUT replaces the entire resource (missing fields may be cleared or required); PATCH updates only the supplied fields.
- **POST vs PUT:** POST creates a new resource in a collection with server-assigned identity; PUT creates or replaces a resource at a client-specified URL.

**Study task:** using `curl -i` or DevTools, inspect one GET request and one POST request to a test API. Identify method, URL, headers, body and status code.

---

## 2. HTTP Request ⭐⭐⭐⭐⭐

**Plain-language idea:** an HTTP request is a message with a method, a URL, headers and an optional body. The URL itself has several parts, and parameters can travel in the path or in the query string.

**Topics to cover:**
- Request URL structure: scheme, domain, port, path
- Query string and query parameters
- Path parameters
- Request headers
- Request body
- Cookies
- Authentication information
- `Content-Type` and `Accept`

### Query Parameters vs Path Parameters ⭐⭐⭐⭐⭐

```text
/products/10/                       → 10 is a path parameter
/products/?category=books&page=2    → category and page are query parameters
```

- What each type is
- Difference between them
- When to use each
- Reading query parameters in Django (`request.GET`)
- Reading path parameters in Django (URL converters)
- Configuring dynamic URL parameters

**How to understand the difference:**
- **Path parameters** are part of the resource's location. `/products/10/` identifies product 10. Use them when the value identifies the resource itself.
- **Query parameters** come after `?` as key=value pairs and are used for optional details: filtering (`category=books`), pagination (`page=2`), sorting (`ordering=-price`) and search.
- In Django, path parameters come from the URL pattern (`path("products/<int:product_id>/", ...)`) and arrive as view arguments; query parameters are read with `request.GET.get("category")`.

**Study task:** write a URL pattern with an `int` converter; in the view, read both a path parameter and a query parameter and return them as JSON.

---

## 3. HTTP Response ⭐⭐⭐⭐⭐

**Plain-language idea:** the server answers with a status code, headers and a body. The status code tells the client what happened before it even reads the body.

**Topics to cover:**
- Response body
- Response headers
- Status code
- Cookies
- `Content-Type`
- Redirect responses
- JSON response
- HTML response

### HTTP Status Codes ⭐⭐⭐⭐⭐

- **2xx:** `200 OK`, `201 Created`, `202 Accepted`, `204 No Content`
- **3xx:** `301 Moved Permanently`, `302 Found`, `304 Not Modified`
- **4xx:** `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `422 Unprocessable Content`, `429 Too Many Requests`
- **5xx:** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`

Important differences:
- `400` vs `401`: malformed request vs missing/invalid authentication.
- `401` vs `403`: not authenticated vs authenticated but not allowed.
- `403` vs `404`: denied vs resource does not exist (404 can also hide existence).
- `301` vs `302`: permanent vs temporary redirect.

**How to understand status families:** 2xx worked, 3xx look elsewhere, 4xx the client's request has a problem, 5xx the server failed. When designing an API, choose the code that tells the client exactly what to do next.

---

## 4. HTTP Headers ⭐⭐⭐⭐⭐

**Plain-language idea:** headers are metadata attached to a request or response. They describe the body, authentication, cookies, caching and more.

**Topics to cover:**

### Request headers
- `Host`, `User-Agent`, `Accept`
- `Content-Type`, `Authorization`
- `Cookie`, `Origin`, `Referer`

### Response headers
- `Content-Type`, `Set-Cookie`
- `Cache-Control`, `Location`, `Allow`

### Concepts
- What headers are and why they are used
- Request vs response headers
- Custom headers
- Reading headers in Django (`request.headers`)
- Setting response headers in Django

**How to understand it:** `Content-Type` describes the body being sent; `Accept` says what the client wants back; `Authorization` carries credentials; `Set-Cookie` asks the browser to store a cookie; `Location` gives the redirect target; `Allow` lists allowed methods for a resource. In Django, read with `request.headers.get("Accept")` and set with `response["Header-Name"] = "value"`.

**Study task:** in a Django view, read the `User-Agent` header and return a response with a custom header `X-Student-Name`.

---

## 5. Cookies ⭐⭐⭐⭐⭐

**Plain-language idea:** a cookie is a small piece of data stored in the browser and automatically sent back to the same site. Cookies let stateless HTTP remember something about the client.

**Topics to cover:**
- What is a cookie?
- Why cookies are used
- Who creates cookies?
- How the browser sends cookies
- How the server sets cookies (`Set-Cookie`)
- Cookie expiration
- Session cookies vs persistent cookies
- `HttpOnly`, `Secure`, `SameSite`
- Cookie security
- Django: reading, setting and deleting cookies
- Cookies vs sessions

**How to understand it:**
- The server creates a cookie by sending `Set-Cookie`; the browser stores it and automatically includes it in future `Cookie` headers for that domain.
- **Session cookie:** no expiry, removed when the browser closes. **Persistent cookie:** has an expiry date and stays until then.
- `HttpOnly` blocks JavaScript access (reduces XSS damage); `Secure` sends the cookie only over HTTPS; `SameSite` limits cross-site sending (helps against CSRF).
- In Django: `request.COOKIES.get("key")`, `response.set_cookie("key", "value", httponly=True, secure=True)`, `response.delete_cookie("key")`.
- **Cookies vs sessions:** cookies hold data on the client; sessions hold data on the server and use a cookie to carry only a session ID.

---

## 6. Sessions & Browser Storage ⭐⭐⭐⭐⭐

**Plain-language idea:** a session is server-side state for one user, identified by a session ID stored in a cookie. Browser storage is client-side storage with different lifetimes and scopes.

**Topics to cover:**
- What is a session?
- Session ID
- Session storage
- `request.session` in Django
- Creating, reading, updating and deleting session data
- Session expiry and logout
- Session security
- Browser cache vs cookies vs `localStorage` vs `sessionStorage`
- Cookies vs localStorage
- Cookies vs sessions
- IndexedDB (basic awareness)

**How to understand it:**
- On login, the server creates session data and sends a session ID cookie. Later requests send the cookie, and the server loads the matching data.
- Django: `request.session["key"] = value` (create/update), `request.session.get("key")` (read), `del request.session["key"]` or `request.session.pop("key", None)` (delete), `request.session.flush()` (logout/clear).
- Set `SESSION_COOKIE_AGE`, `SESSION_EXPIRE_AT_BROWSER_CLOSE` and `SESSION_COOKIE_HTTPONLY`/`SECURE` for expiry and security.
- **Cookies** are small and sent with every matching request; **localStorage** stays in the browser per origin until cleared; **sessionStorage** lasts for one tab session; **browser cache** stores HTTP responses/assets; **IndexedDB** is a larger client-side database (useful for offline apps).
- Do not store secrets in localStorage/sessionStorage because JavaScript can read them; use `HttpOnly` cookies for session IDs.

**Study task:** store a value in a Django session, read it on the next request, then clear the session and confirm the value is gone.

---

## 7. HTTP Caching ⭐⭐⭐⭐

**Plain-language idea:** caching saves a copy of a response so the browser (or an intermediary) does not need to download it again.

**Topics to cover:**
- What is caching?
- Browser cache
- Why browser cache is used
- What gets cached (static resources, responses, etc.)
- `Cache-Control`, `Expires`, `ETag`, `Last-Modified`
- `304 Not Modified`
- Cache validation
- HTTP cache vs browser storage

**How to understand it:** `Cache-Control` gives directives (`max-age`, `no-cache`, `private`, `public`). `ETag` is a version tag; the browser sends `If-None-Match` to ask whether its copy is still valid. `Last-Modified` works with `If-Modified-Since`. If nothing changed, the server replies `304 Not Modified` and the browser reuses its copy. HTTP cache stores responses/resources, while browser storage (localStorage/cookies) stores application data.

**Study task:** inspect a static file in DevTools, note its cache headers, reload and look for `304` responses.

---

## 8. CSRF, CORS & Web Security ⭐⭐⭐⭐⭐

**Plain-language idea:** web security is about preventing other sites or attackers from making requests as your user, reading data they should not, or injecting code/data into your pages.

**Topics to cover:**

### CSRF
- What is CSRF?
- How CSRF attacks work
- CSRF token
- `{% csrf_token %}` in templates
- CSRF middleware and CSRF cookie
- CSRF protection in forms

### CORS
- What is CORS?
- Same-origin policy
- Cross-origin requests
- Preflight request (`OPTIONS`)
- CORS headers
- Allowed origins

### Security basics
- XSS
- Clickjacking
- SQL injection
- HTTPS
- Secure cookies (`HttpOnly`, `Secure`, `SameSite`)

**How to understand it:**
- **CSRF:** an attacker's page makes the user's browser submit a request to your site, relying on the browser automatically sending cookies. A CSRF token (known to your page, required in POST data/header, checked by middleware) proves the request came from your form.
- **CORS:** browsers block cross-origin JavaScript reads by default (same-origin policy). CORS is the server telling the browser which origins are allowed to call it, using headers like `Access-Control-Allow-Origin`; non-simple requests trigger a preflight `OPTIONS` request.
- **XSS:** injecting malicious JavaScript into pages. Defend by auto-escaping output (Django templates do this), avoiding `|safe` on untrusted data and sanitizing input.
- **Clickjacking:** tricking users into clicking a hidden framed page. Django's `X-Frame-Options` middleware blocks framing.
- **SQL injection:** injecting SQL through unsanitized input. Use the ORM or parameterized queries, never string concatenation.
- **HTTPS + secure cookies:** encrypts traffic and protects cookies with `Secure`, `HttpOnly` and `SameSite`.

**Study task:** create a POST form without `{% csrf_token %}` and observe Django's `403`; add the token and confirm it works.

---

# Part B — Django Framework

## 9. Django Fundamentals ⭐⭐⭐⭐⭐

**Plain-language idea:** Django is a batteries-included Python web framework. It maps URLs to views, gives you an ORM for database access, templates for HTML, forms for input, auth/admin out of the box and security middleware by default.

**Topics to cover:**
- What is Django?
- Why use Django? Features and architecture
- MVT (Model-View-Template) architecture
- Project vs application
- Django request-response lifecycle
- Django project structure:
  - `manage.py`
  - `settings.py`
  - `urls.py`
  - `views.py`
  - `models.py`
  - `admin.py`
  - `apps.py`
  - `migrations/`
  - templates and static folders

### Important settings
- `INSTALLED_APPS`, `MIDDLEWARE`, `TEMPLATES`
- `DATABASES`, `ROOT_URLCONF`
- `ALLOWED_HOSTS`, `DEBUG`, `SECRET_KEY`
- `DEFAULT_AUTO_FIELD`
- `STATIC_URL`, `STATIC_ROOT`, `STATICFILES_DIRS`
- `MEDIA_URL`, `MEDIA_ROOT`
- Time zone and language settings

**How to understand it:** a **project** is the whole site; an **app** is a self-contained feature module. `INSTALLED_APPS` activates apps; `MIDDLEWARE` defines the request/response processing chain; `DATABASES` configures the database; `TEMPLATES` configures template engines; `ROOT_URLCONF` points to the root URL file. `DEBUG` must be `False` in production; `SECRET_KEY` must be secret and environment-specific; `ALLOWED_HOSTS` restricts which hostnames are served.

**Study task:** create a project and an app, list what each generated file is for, and locate every setting above in `settings.py`.

---

## 10. Django Request-Response Lifecycle ⭐⭐⭐⭐⭐

```text
Browser
  ↓ HTTP Request
Middleware (request phase)
  ↓
URL Resolver (urls.py)
  ↓
View (views.py)
  ↓
ORM / Database / Business logic
  ↓
Template rendering (if any)
  ↓
HTTP Response
  ↓
Middleware (response phase)
  ↓
Browser
```

Understand each stage: middleware, URL resolution, view execution, database interaction, template rendering, response creation.

**Study task:** draw the lifecycle from memory and write one sentence about what happens at each arrow. Explain where a redirect is created and where a 404 comes from.

---

## 11. Django URLs ⭐⭐⭐⭐⭐

**Plain-language idea:** the URL resolver is a map from URL patterns to view functions. Dynamic parts of the path are captured and passed to the view.

**Topics to cover:**
- URLconf and `urlpatterns`
- `path()` and `re_path()`
- `include()` for app URLs
- Named URLs (`name=`)
- URL namespaces
- Dynamic URLs and path converters: `str`, `int`, `slug`, `uuid`, `path`
- `reverse()`, `reverse_lazy()`, `redirect()`, `resolve()`
- `reverse()` vs `reverse_lazy()` and why `reverse_lazy()` is used (for example in CBVs, model `get_absolute_url()`)

**How to understand it:** `path("students/<int:pk>/", view, name="student-detail")` captures `pk` as an integer. `include()` delegates a URL prefix to an app's `urls.py`. `reverse("student-detail", args=[5])` builds `/students/5/`; `redirect("student-detail", pk=5)` sends a 302 to it. `reverse_lazy()` returns a lazy object that resolves when the URL is actually needed — necessary when URLs are not yet loaded at import time (class-based views, model methods).

**Study task:** add a named detail URL, build it in a template with `{% url %}`, reverse it in a view and test both.

---

## 12. Django Views ⭐⭐⭐⭐⭐

**Plain-language idea:** a view is a Python function or class that receives an `HttpRequest` and returns an `HttpResponse`. It is where the request is handled.

**Topics to cover:**
- Function-based views (FBV)
- `request` object and view arguments
- `HttpResponse`, `render()`, `redirect()`, `JsonResponse`
- Template context
- Handling GET and POST
- Reading query params and path params
- Returning HTML, JSON, redirects
- Setting status codes and headers
- Class-based views (CBV) basics and when to use them

**How to understand it:** `render(request, template, context)` returns HTML; `JsonResponse(data)` returns JSON; `HttpResponse` is the base response; `redirect` returns a 3xx to another URL. Check `request.method` to branch between GET and POST. Set status with `HttpResponse(status=201)` or `JsonResponse(data, status=400)`. Class-based views organize reusable view logic with methods (`get()`, `post()`), useful for CRUD pages.

**Study task:** write one FBV that returns HTML for GET and JSON for a query parameter, then convert it to a simple CBV.

---

## 13. Django Templates ⭐⭐⭐⭐

**Plain-language idea:** templates produce HTML from context data using Django Template Language (DTL). They keep presentation separate from view logic.

**Topics to cover:**
- Django Template Language (DTL)
- Variables and context
- Template tags and filters
- `{% if %}`, `{% for %}`
- `{% url %}`, `{% csrf_token %}`
- `{% extends %}`, `{% block %}`, `{% include %}`
- Template inheritance
- Static files in templates (`{% load static %}`)
- Template filters and built-in filters

**How to understand it:** `{{ variable }}` outputs a value (auto-escaped); `{% tag %}` adds logic. Inheritance (`extends`/`block`) reuses a layout; `include` embeds a partial template. `{% load static %}` + `{% static 'app/style.css' %}` links static files. Filters (`{{ name|upper }}`, `{{ value|default:"N/A" }}`) transform values.

**Study task:** create `base.html` with header/footer blocks, extend it in two child templates, and use a `for` loop with `{% empty %}`.

---

## 14. Django Forms ⭐⭐⭐⭐⭐

**Plain-language idea:** forms accept, validate and clean user input, then help save it to models. They are the safe way to handle POST data.

**Topics to cover:**
- `forms.Form` and `ModelForm`
- Form fields
- Form validation
- `is_valid()`, `cleaned_data`, `errors`
- `clean()` and `clean_<field>()`
- `add_error()`
- GET vs POST forms
- CSRF protection
- Form submission and saving
- Creating and updating objects with ModelForms
- Rendering forms manually and with `{{ form }}`

### Practical
- Create, validate and display errors
- Create/update/delete an object using a ModelForm

**How to understand it:** a `Form` defines fields manually; a `ModelForm` builds fields from a model. On POST, bind the form (`Form(request.POST)`), call `is_valid()`; if valid, use `cleaned_data` or `form.save()`. Field-specific validation goes in `clean_<field>()`; cross-field validation goes in `clean()`. Invalid forms re-render with `form.errors`. Always include `{% csrf_token %}`.

**Study task:** build a `ModelForm` for a student, validate age, render errors, create a record, then update and delete the same record using the form.

---

## 15. Django Admin ⭐⭐⭐⭐⭐

**Plain-language idea:** Django's admin is a built-in web interface for staff to view and edit model data. You register models and optionally customize how they are displayed.

**Topics to cover:**
- What is Django admin?
- `admin.py` and `admin.site.register()`
- `ModelAdmin` class
- `list_display`, `list_filter`, `search_fields`, `ordering`, `list_per_page`
- `readonly_fields`, `fieldsets`, `fields`
- Admin actions and customization
- Admin permissions
- Creating a superuser

**How to understand it:** register a model with `@admin.register(Student)` and a `StudentAdmin(admin.ModelAdmin)` class. `list_display` chooses visible columns; `list_filter` adds sidebar filters; `search_fields` enables search; `fieldsets` groups fields on the edit form; admin actions are bulk operations. Create an admin login with `python manage.py createsuperuser`.

**Study task:** register your model, customize `list_display`, `list_filter` and `search_fields`, and create a superuser.

---

## 16. Django Authentication ⭐⭐⭐⭐⭐

**Plain-language idea:** authentication answers "who are you?"; authorization answers "what are you allowed to do?" Django ships with users, groups, permissions, login/logout and password hashing.

**Topics to cover:**
- Authentication vs authorization
- Login, logout, signup
- Password hashing and validation
- Authentication flow
- `login_required` decorator
- Permissions, groups, staff, superuser
- Custom user models: `AbstractUser`, `AbstractBaseUser`
- Custom user manager and authentication backends

**How to understand it:** passwords are stored as salted hashes, never plain text. `login(request, user)` stores the user ID in the session; `logout(request)` flushes it. `@login_required` redirects anonymous users to the login page. `Permission` and `Group` control what a user can do; staff can access admin, superusers have all permissions. For a custom user model, start a new project with `AUTH_USER_MODEL` before migrations; `AbstractUser` keeps the default fields, `AbstractBaseUser` gives full control and needs a custom manager.

**Study task:** protect a view with `@login_required`, create a signup/login/logout flow and assign a custom permission to a user.

---

## 17. Django Middleware ⭐⭐⭐⭐⭐

**Plain-language idea:** middleware is a chain of hooks around every request and response. Each hook can inspect or modify the request, short-circuit it (return a response), or inspect/modify the response.

**Topics to cover:**
- What is middleware?
- Middleware lifecycle
- Request phase and response phase
- Middleware order
- Custom middleware (function-based and class-based)
- Authentication, session, CSRF and exception middleware
- When to use middleware

**How to understand it:** Django's built-in middleware handles security, sessions, authentication, CSRF and messages. Order matters: request hooks run top to bottom, response hooks run bottom to top. A custom middleware class defines `__init__(self, get_response)`, `__call__(self, request)` and optional `process_view`; a function-based middleware uses a decorator with `get_response`. Use middleware for cross-cutting concerns (logging, request IDs, maintenance mode), not business logic.

**Study task:** write middleware that records the request path and adds an `X-Elapsed-Ms` response header.

---

## 18. Django Signals ⭐⭐⭐⭐⭐

**Plain-language idea:** signals are notifications sent when something happens (for example a model is saved). Receivers subscribe to a signal and run code when it is sent. They decouple the sender from the code that reacts.

**Topics to cover:**
- What is a signal?
- Why use signals?
- Sender and receiver concepts
- `@receiver` and `connect()`
- Built-in signals:
  - `pre_save`, `post_save`
  - `pre_delete`, `post_delete`
  - `m2m_changed`
  - `request_started`, `request_finished`
- Signal flow and synchronous/asynchronous signals
- When to use signals and when not to
- Signals vs overriding `save()`

**How to understand it:** `sender` is the model/class that sends the event; `receiver` is the function that handles it. `@receiver(post_save, sender=Student)` registers a receiver; `signal.connect(receiver, sender=Student)` does the same manually. Built-in model signals include `pre_save`, `post_save`, `pre_delete`, `post_delete`, `m2m_changed`; request signals include `request_started`, `request_finished`. Signals run synchronously in the same thread unless configured otherwise. Overriding `save()` is simpler for behavior that always belongs to that model; use signals when many unrelated apps need to react or you cannot modify the sender.

**Study task:** use `post_save` on a model to log a message, and explain one situation where overriding `save()` would be better.

---

## 19. Django Static & Media Files ⭐⭐⭐⭐

**Plain-language idea:** static files are the site's own assets (CSS, JS, images); media files are assets uploaded by users. They need different settings and serving strategies.

**Topics to cover:**
- Static files vs media files
- `STATIC_URL`, `STATIC_ROOT`, `STATICFILES_DIRS`
- `MEDIA_URL`, `MEDIA_ROOT`
- `collectstatic`
- File uploads and `ImageField`
- Upload handling in views/forms
- `Pillow` requirement for images
- Serving static files in development vs production

**How to understand it:** static files live in app `static/` folders or `STATICFILES_DIRS`; `collectstatic` copies them all to `STATIC_ROOT` for production (served by Nginx or a CDN). Media files are uploaded to `MEDIA_ROOT` and referenced via `MEDIA_URL`. `ImageField` needs the `Pillow` package. In development, Django can serve static/media with `runserver` (`DEBUG=True`); in production, the web server or object storage should serve them.

**Study task:** add a CSS file using `{% static %}`, add an `ImageField` to a model and upload an image through a form.

---

## 20. Django Caching ⭐⭐⭐⭐

**Plain-language idea:** caching stores computed results or rendered pages so repeat requests are faster. Django offers several levels, from whole-site caching to tiny cache API calls.

**Topics to cover:**
- Why caching?
- Per-site cache
- Per-view cache
- Template fragment caching
- Low-level cache API (`cache.get/set/delete`)
- Cache backends (Local Memory, Redis, Memcached)
- Redis basics
- Cache invalidation
- Django caching vs HTTP caching

**How to understand it:** per-site cache uses middleware to cache whole pages; per-view cache uses `@cache_page(60)`; template fragment caching wraps expensive template parts; the low-level API caches arbitrary values (`cache.set("key", value, timeout)`, `cache.get("key")`, `cache.delete("key")`). Backends include local-memory (fast, per-process, not shared), Redis and Memcached (shared across processes). Cache invalidation means updating or deleting cached data when source data changes — the hard part of caching. Django caching stores data server-side; HTTP caching tells browsers/proxies how to cache responses.

**Study task:** cache an expensive query result for 60 seconds with the low-level API, then invalidate it when the data changes.

---

## 21. Django Model Inheritance & Mixins ⭐⭐⭐⭐

**Plain-language idea:** model inheritance reuses fields/behavior between models. Mixins are small classes that add reusable behavior to views or other classes.

**Topics to cover:**

### Model inheritance
- Abstract base models
- Multi-table inheritance
- Proxy models
- Abstract vs multi-table vs proxy
- When to use each

### Mixins
- What is a mixin?
- Why use mixins?
- Reusable behavior
- Multiple inheritance and MRO
- Mixins with class-based views
- Common Django mixins (`LoginRequiredMixin`, etc.)

**How to understand it:**
- **Abstract base model:** `Meta.abstract = True`; common fields are copied into each child table (no table for the base). Use for shared fields.
- **Multi-table inheritance:** each child has its own table linked to the parent via a one-to-one pointer. Use when child truly extends parent with extra data and you need to query parents directly.
- **Proxy model:** same table, different Python behavior/Meta (ordering, methods) without new fields. Use to change behavior or add managers.
- **Mixins** are classes with reusable methods (for example `LoginRequiredMixin` adds authentication checks to CBVs). They rely on multiple inheritance; keep them focused and mind the MRO.

**Study task:** create an abstract `TimestampedModel`, a proxy model with custom ordering, and a CBV using `LoginRequiredMixin`.

---

## 22. Docker-Deployable Configuration & Environment ⭐⭐⭐⭐

**Plain-language idea:** configuration that changes between machines or environments (secrets, database URLs, debug mode) should come from environment variables, not hardcoded values. This also makes the app easy to run in Docker or any cloud platform.

**Topics to cover:**
- `settings.py` and environment-specific configuration
- Environment variables
- `.env` files and `python-dotenv`
- Database configuration
- Static and media configuration
- `INSTALLED_APPS`, `MIDDLEWARE`, templates
- Time zone and language
- `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`
- Production vs development settings

**How to understand it:** read values with `os.environ.get("SECRET_KEY")` (or `os.getenv`); during local development, `python-dotenv` loads a `.env` file into `os.environ`. Never commit `.env` or secrets. `DEBUG=False`, `ALLOWED_HOSTS` set to real hosts, and the database configured from environment variables for production. Many projects split `settings/base.py`, `settings/dev.py`, `settings/prod.py` or use a single file with environment checks.

**Study task:** move `SECRET_KEY`, `DEBUG` and database settings to environment variables and create a `.env.example` with dummy values.

---

## 23. Django Testing ⭐⭐⭐⭐

**Plain-language idea:** tests check that your models, views, forms, URLs and authentication behave as expected, so changes do not silently break things.

**Topics to cover:**
- Why testing?
- Django `TestCase`
- Test client
- Model, view, form, URL and authentication tests
- Assertions
- Test database creation
- Running tests with `manage.py test`

**How to understand it:** Django's `TestCase` wraps each test in a transaction and creates a separate test database. `self.client` simulates requests: `response = self.client.get("/students/")`; check `response.status_code`, `response.context`, `response.content`. Test models by creating objects and asserting fields/methods; test forms with valid and invalid data; test views for status codes, templates and redirects; test auth with `force_login`. Run all tests with `python manage.py test`.

**Study task:** write one test each for a model method, a view status code, a form validation error and a login-protected view.

---

## 24. WSGI, ASGI & WebSockets ⭐⭐⭐⭐

**Plain-language idea:** WSGI and ASGI are interfaces between a Python web app and a server. WSGI is synchronous (one request at a time per worker); ASGI supports both synchronous and asynchronous code and long-lived connections like WebSockets.

**Topics to cover:**
- What is WSGI?
- What is ASGI?
- WSGI vs ASGI
- Synchronous vs asynchronous application handling
- Django development server vs WSGI/ASGI server
- Sockets vs HTTP
- WebSocket vs HTTP
- Persistent connections and real-time communication
- WebSocket lifecycle
- Django Channels basics (ASGI + WebSockets)
- Chat apps, live notifications, real-time dashboards

**How to understand it:** HTTP is request-response; a WebSocket starts as an HTTP upgrade handshake and then keeps a two-way connection open, so the server can push data in real time. A raw socket is the lower-level endpoint that protocols like HTTP and WebSocket use. WSGI servers (Gunicorn, uWSGI) handle synchronous Django; ASGI servers (Uvicorn, Daphne) handle async Django and WebSockets. **Django Channels** adds the ASGI layer, consumers and channel layers needed for WebSockets. Typical uses: chat, live notifications and dashboards. `runserver` is for development only.

**Study task:** explain the upgrade from HTTP to WebSocket and list three features where WebSockets beat polling.

---

## 25. Django Deployment & Production ⭐⭐⭐⭐

**Plain-language idea:** moving from `runserver` to production means turning off debug, serving static/media correctly, running a real WSGI/ASGI server, putting Nginx in front, using HTTPS and monitoring the application.

**Topics to cover:**
- Development vs production
- `DEBUG=False`
- `ALLOWED_HOSTS`
- Environment variables and secrets
- `collectstatic`
- Static and media files in production
- Database configuration
- `python manage.py check --deploy`
- WSGI/ASGI application servers (Gunicorn, Uvicorn, Daphne)
- Reverse proxy (Nginx) basics
- HTTPS
- Logging and monitoring
- Deployment checklist

**How to understand it:** in production, `DEBUG=False`, `ALLOWED_HOSTS` lists your domain(s), secrets come from environment variables, `collectstatic` gathers static files to `STATIC_ROOT` and Nginx serves them, and the app runs behind Gunicorn/Uvicorn/Daphne with Nginx as a reverse proxy (TLS termination, static files, buffering, header forwarding). Run `python manage.py check --deploy` for a security checklist, enable HTTPS, configure logging and monitor errors/latency. Never run `runserver` in production.

**Study task:** write your own deployment checklist explaining why each item matters, then run `python manage.py check --deploy` with production-style settings and fix warnings.

---

## Suggested Project Thread

Use one small application (for example `students`) to practise the whole roadmap:

1. Create the project and app; inspect the project structure and settings.
2. Add the `Student` model and admin; create a superuser.
3. Write URL patterns, views and templates (list, detail, create).
4. Add a `ModelForm` with validation and CSRF protection.
5. Add login/logout, `@login_required` and a permission check.
6. Add static files and an image upload.
7. Add caching and write tests.
8. Read environment-based settings, then explain how you would deploy it behind Nginx/Gunicorn.

---

## Final Checkpoint

You are ready when you can:

- Explain HTTP statelessness, methods, status codes and headers, and demonstrate them with `curl` or DevTools.
- Explain cookies, sessions, browser storage and HTTP caching, and use Django cookies/sessions correctly.
- Explain CSRF, CORS, XSS, clickjacking and SQL injection and how Django helps prevent each.
- Draw the Django request-response lifecycle from memory.
- Build a Django app with URLs, views, templates, forms, models and admin.
- Add authentication, permissions and `login_required`, and explain authentication vs authorization.
- Write custom middleware and use a signal, and explain when to prefer each.
- Configure static/media files, caching, environment variables and production-style settings.
- Explain model inheritance vs mixins and when to use each.
- Write model, view, form and auth tests and run them.
- Explain WSGI vs ASGI, HTTP vs WebSockets and when to use Django Channels.
- Describe a production deployment with Gunicorn/Uvicorn, Nginx and HTTPS.
