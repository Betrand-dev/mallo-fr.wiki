# Sessions and CSRF

**Enable Sessions**

```python
app = Mallo(__name__, secret_key="change-me")
```

Use session:

```python
@app.get("/set")
def set_session(request):
    request.session["name"] = "Betrand"
    return "saved"
```

Clear session:

```python
@app.get("/reset")
def reset(request):
    request.session.clear()
    return "cleared"
```

---

**CSRF Protection**

CSRF protection is enabled by default when `secret_key` is set.
It applies to POST, PUT, and DELETE requests.

Add token in form:

```python
@app.get("/form")
def form(request):
    return f"""
    <form method="post" action="/form">
      <input type="hidden" name="csrf_token" value="{request.csrf_token}">
      <input name="name">
      <button type="submit">Send</button>
    </form>
    """
```

Disable CSRF on a route:

```python
@app.post("/webhook", csrf=False)
def webhook(request):
    return "ok"
```
