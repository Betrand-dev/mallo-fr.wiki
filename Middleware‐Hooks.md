# Middleware and Hooks

**Middleware**

Middleware signature:

`middleware(request, call_next) -> Response|str|dict|list`

Decorator style:

```python
@app.middleware
def timing_middleware(request, call_next):
    response = call_next(request)
    response.headers["X-App"] = "Mallo"
    return response
```

Function style:

```python
def auth_mw(request, call_next):
    if request.path.startswith("/admin"):
        return "Unauthorized", 403
    return call_next(request)

app.use(auth_mw)
```

---

**Hooks**

```python
@app.before_request
def before(request):
    request.trace_id = "abc123"

@app.after_request
def after(request, response):
    response.headers["X-Trace-Id"] = request.trace_id
    return response
```

---

**Execution Order**

1. `before_request` hooks
2. global middleware
3. group and per-route middleware
4. route handler
5. `after_request` hooks
