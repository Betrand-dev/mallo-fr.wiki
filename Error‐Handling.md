# Error Handling

Mallo ships with default styled error pages for 404 and 500.

---

**Custom Error HTML Files**

```python
app = Mallo(
    __name__,
    error_page_404="templates/errors/404.html",
    error_page_500="templates/errors/500.html",
)
```

---

**Custom Error Handlers**

```python
@app.errorhandler(404)
def not_found(request):
    return render_template("errors/404.html")

@app.errorhandler(500)
def server_error(request):
    return render_template("errors/500.html")
```

Custom handlers take precedence over file-based error pages.

---

**Debug Error Screen**

In debug mode, Mallo shows a friendly error screen with the error type, message, and an expandable traceback.
