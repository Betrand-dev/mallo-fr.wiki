# CLI

**Create a Project**

```bash
mallo create myapp
```

Custom folders:

```bash
mallo create myapp --template-folder views --static-folder assets
```

Overwrite scaffold:

```bash
mallo create myapp --force
```

---

**Run with Gunicorn**

```bash
mallo run app:app
```

Run options:

```bash
mallo run app:app --host 0.0.0.0 --port 9000 --no-debug --no-reload
```

Notes:

1. Defaults: `localhost:8000`, debug on
2. On Windows, `mallo run` warns about gunicorn support
