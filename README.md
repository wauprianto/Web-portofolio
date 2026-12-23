# Perpustakaan Semester — Module Reading Portal

A vanilla HTML, CSS and JavaScript interface for browsing and reading course modules, with a separate admin page.

## Structure

- `index.html` — catalog entrypoint.
- `reader.html` — reading view.
- `admin.html` — management interface.
- `css/style.css` and `js/` — styles and application logic.

## Local preview

From the repository root, with Python installed:

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open http://127.0.0.1:8080. External API configuration may be necessary for full functionality; review `js/api.js` before deploying. This is a static frontend prototype: do not assume the admin page provides secure authentication or server-side authorization. Do not publish student records or private module documents.

## Status

Prototype • no package manifest or automated test suite currently present.
