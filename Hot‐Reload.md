# Hot Reload

Mallo provides two reload behaviors:

1. Server reload with `use_reloader=True`
2. Browser auto-refresh with `live_reload=True`

Enable both:

```python
app = Mallo(__name__, live_reload=True)
app.run(debug=True, use_reloader=True)
```

Disable:

```python
app = Mallo(__name__, live_reload=False)
app.run(debug=True, use_reloader=False)
```

What this means:

1. `use_reloader=False` stops automatic process restarts on file changes.
2. `live_reload=False` stops browser auto-refresh injection.
