# HTTP + Django — Roadmap

> Covers the full backend path: how HTTP works, how Django handles a request, and how the Django ORM talks to the database.

---

# Part A — HTTP & Web Fundamentals

## 1. HTTP Fundamentals ⭐⭐⭐⭐⭐

- What is HTTP?
- Client-server architecture
- Request and response
- Request-response cycle
- HTTP protocol basics
- Stateless nature of HTTP
- HTTP vs HTTPS
- HTTP versions (basic awareness)

### HTTP Methods
- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`
- Safe methods
- Idempotent methods
- `GET` vs `POST`
- `PUT` vs `PATCH` (full replace vs partial update)
- `POST` vs `PUT`

---

## 2. HTTP Request ⭐⭐⭐⭐⭐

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

---

## 3. HTTP Response ⭐⭐⭐⭐⭐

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
- `400` vs `401`
- `401` vs `403`
- `403` vs `404`
- `301` vs `302`

---

## 4. HTTP Headers ⭐⭐⭐⭐⭐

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

---

## 5. Cookies ⭐⭐⭐⭐⭐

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

---

## 6. Sessions & Browser Storage ⭐⭐⭐⭐⭐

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

---

## 7. HTTP Caching ⭐⭐⭐⭐

- What is caching?
- Browser cache
- Why browser cache is used
- What gets cached (static resources, responses, etc.)
- `Cache-Control`, `Expires`, `ETag`, `Last-Modified`
- `304 Not Modified`
- Cache validation
- HTTP cache vs browser storage

---

## 8. CSRF, CORS & Web Security ⭐⭐⭐⭐⭐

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

---

# Part B — Django Framework

## 9. Django Fundamentals ⭐⭐⭐⭐⭐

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

---

## 11. Django URLs ⭐⭐⭐⭐⭐

- URLconf and `urlpatterns`
- `path()` and `re_path()`
- `include()` for app URLs
- Named URLs (`name=`)
- URL namespaces
- Dynamic URLs and path converters:
  - `str`, `int`, `slug`, `uuid`, `path`
- `reverse()`, `reverse_lazy()`, `redirect()`, `resolve()`
- `reverse()` vs `reverse_lazy()` and why `reverse_lazy()` is used (e.g. in CBVs, model `get_absolute_url()`)

---

## 12. Django Views ⭐⭐⭐⭐⭐

- Function-based views (FBV)
- `request` object and view arguments
- `HttpResponse`, `render()`, `redirect()`, `JsonResponse`
- Template context
- Handling GET and POST
- Reading query params and path params
- Returning HTML, JSON, redirects
- Setting status codes and headers
- Class-based views (CBV) basics and when to use them

---

## 13. Django Templates ⭐⭐⭐⭐

- Django Template Language (DTL)
- Variables and context
- Template tags and filters
- `{% if %}`, `{% for %}`
- `{% url %}`, `{% csrf_token %}`
- `{% extends %}`, `{% block %}`, `{% include %}`
- Template inheritance
- Static files in templates (`{% load static %}`)
- Template filters and built-in filters

---

## 14. Django Forms ⭐⭐⭐⭐⭐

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

---

## 15. Django Admin ⭐⭐⭐⭐⭐

- What is Django admin?
- `admin.py` and `admin.site.register()`
- `ModelAdmin` class
- `list_display`, `list_filter`, `search_fields`, `ordering`, `list_per_page`
- `readonly_fields`, `fieldsets`, `fields`
- Admin actions and customization
- Admin permissions
- Creating a superuser

---

## 16. Django Authentication ⭐⭐⭐⭐⭐

- Authentication vs authorization
- Login, logout, signup
- Password hashing and validation
- Authentication flow
- `login_required` decorator
- Permissions, groups, staff, superuser
- Custom user models: `AbstractUser`, `AbstractBaseUser`
- Custom user manager and authentication backends

---

## 17. Django Middleware ⭐⭐⭐⭐⭐

- What is middleware?
- Middleware lifecycle
- Request phase and response phase
- Middleware order
- Custom middleware (function-based and class-based)
- Authentication, session, CSRF and exception middleware
- When to use middleware

---

## 18. Django Signals ⭐⭐⭐⭐⭐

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

---

## 19. Django Static & Media Files ⭐⭐⭐⭐

- Static files vs media files
- `STATIC_URL`, `STATIC_ROOT`, `STATICFILES_DIRS`
- `MEDIA_URL`, `MEDIA_ROOT`
- `collectstatic`
- File uploads and `ImageField`
- Upload handling in views/forms
- `Pillow` requirement for images
- Serving static files in development vs production

---

## 20. Django Caching ⭐⭐⭐⭐

- Why caching?
- Per-site cache
- Per-view cache
- Template fragment caching
- Low-level cache API (`cache.get/set/delete`)
- Cache backends (Local Memory, Redis, Memcached)
- Redis basics
- Cache invalidation
- Django caching vs HTTP caching

---

## 21. Django Model Inheritance & Mixins ⭐⭐⭐⭐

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

---

## 22. Docker-deployable Configuration & Environment ⭐⭐⭐⭐

- `settings.py` and environment-specific configuration
- Environment variables
- `.env` files and python-dotenv
- Database configuration
- Static and media configuration
- `INSTALLED_APPS`, `MIDDLEWARE`, templates
- Time zone and language
- `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`
- Production vs development settings

---

## 23. Django Testing ⭐⭐⭐⭐

- Why testing?
- Django `TestCase`
- Test client
- Model, view, form, URL and authentication tests
- Assertions
- Test database creation
- Running tests with `manage.py test`

---

## 24. WSGI, ASGI & WebSockets ⭐⭐⭐⭐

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

---

## 25. Django Deployment & Production ⭐⭐⭐⭐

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

---

