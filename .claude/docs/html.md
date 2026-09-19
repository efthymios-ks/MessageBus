# HTML

## Document

- `<!doctype html>` lowercase.
- `<html lang="…">` is mandatory.
- `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- `<title>` populated per page.

```html
<!doctype html>
<html lang="en" data-theme="light">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page title</title>
    <link rel="stylesheet" href="/app.css">
</head>
<body>
    ...
</body>
</html>
```

## Tags and attributes

- All tags lowercase. All attribute names lowercase. All values double-quoted.
- Void elements written bare, no self-closing slash: `<meta charset="utf-8">`, not `<meta charset="utf-8" />`.
- Attributes inline when few. One per line only when the tag would otherwise exceed ~120 columns. Closing `>` stays on the last attribute line.
- No attribute ordering, no column alignment.

## Semantics

- Landmark elements: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<section>`, `<article>`.
- `data-*` for custom state and client-side hooks.
- `aria-*` for accessibility. `aria-label` mandatory on icon-only buttons.
- `tabindex="-1"` for programmatic focus targets, never for layout order.
- Skip link at the first interactive position.

## Scripts

- Loaded as modules: `<script type="module" src="/app.js">`. `defer` is implied.
- No inline event handlers. Attach listeners from JS.
