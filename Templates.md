# Templates

Mallo ships with a simple template engine and two rendering functions.

---

**Render From Template Folder**

```python
from mallo import render_template

@app.get("/")
def home(request):
    return render_template("index.html", name="Mallo")
```

Default folder is `templates/`.

Change it:

```python
app = Mallo(__name__, template_folder="views")
```

Folder structure:

```text
project/
  app.py
  views/
    index.html
```

---

**Render From File Path**

```python
from mallo import render_template_file

@app.get("/about")
def about(request):
    return render_template_file("pages/about.html", title="About")
```

---

**Template Syntax**

1. Variables: `{{ name }}`
2. Safe output: `{{ html | safe }}`
3. If blocks: `{% if show %}...{% endif %}`
4. For blocks: `{% for item in items %}...{% endfor %}`
