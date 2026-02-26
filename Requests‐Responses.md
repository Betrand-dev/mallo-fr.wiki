# Requests and Responses

**Request Data**

Query params:

```python
@app.get("/search")
def search(request):
    q = request.get("q", "")
    return f"q={q}"
```

Form data:

```python
@app.post("/submit")
def submit(request):
    name = request.post("name", "")
    return f"name={name}"
```

JSON body:

```python
@app.post("/api")
def api(request):
    data = request.json or {}
    return {"received": data}
```

File upload:

```python
@app.post("/upload")
def upload(request):
    info = request.files.get("file")
    if not info:
        return "No file", 400
    return f"Uploaded {info['filename']}"
```

---

**Responses**

Return values:

1. `str` -> HTML
2. `dict` / `list` -> JSON
3. `(body, status)` or `(body, status, headers)`

Response classes:

```python
from mallo.response import JSONResponse, RedirectResponse, FileResponse

@app.get("/json")
def json_route(request):
    return JSONResponse({"ok": True})

@app.get("/go")
def go(request):
    return RedirectResponse("/")
```
