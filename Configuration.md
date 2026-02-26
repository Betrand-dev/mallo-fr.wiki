# Configuration

Mallo uses `MalloConfig` to resolve settings from defaults, environment variables, and constructor overrides.

**Constructor Config**

```python
from mallo import Mallo

app = Mallo(
    __name__,
    template_folder="views",
    static_folder="assets",
    static_url_path="/assets",
    debug=True,
)
```

**Environment Overrides**

```bash
MALLO_DEBUG=1
MALLO_TEMPLATE_FOLDER=views
MALLO_STATIC_FOLDER=assets
MALLO_CSRF_PROTECT=0
MALLO_SECURITY_HEADERS=1
```

**Precedence**

1. Explicit `Mallo(...)` arguments
2. Environment variables
3. Framework defaults

**Read Resolved Config**

```python
print(app.config_obj.get("template_folder"))
print(app.config_obj.as_dict())
```
