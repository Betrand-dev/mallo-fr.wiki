# Static Files

If the static folder exists, files are served automatically.

**Default**

```text
project/
  static/
    styles.css
```

Use it in HTML:

```html
<link rel="stylesheet" href="/static/styles.css">
```

---

**Custom Folder and URL**

```python
app = Mallo(__name__, static_folder="assets", static_url_path="/assets")
```

Then:

```html
<link rel="stylesheet" href="/assets/styles.css">
```
