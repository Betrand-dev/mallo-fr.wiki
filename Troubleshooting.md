# Troubleshooting

**1. 404 on valid route**

Causes:

1. Missing `@` before route decorator
2. Module not imported before `app.run()`
3. Route function never executed

**2. Template folder not found**

Causes:

1. Wrong working directory
2. `template_folder` not set
3. `MALLO_TEMPLATE_FOLDER` overriding

Fix:

```python
app = Mallo(__name__, template_folder="views")
```

**3. CSRF 403 on POST**

Cause: Missing CSRF token.

Fix: Include `csrf_token` in your form or disable CSRF per route.

**4. Middleware header errors**

Cause: Returning non-response types.

Fix: Always return a response or let Mallo normalize return values.
