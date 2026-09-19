# CSS

SCSS compiled to a single `app.css`. No CSS-in-JS, no CSS Modules, no Tailwind, no utility frameworks.

## Design tokens

CSS custom properties on `:root`, kebab-case names. Every token has a value in every supported theme. Status tokens have `-soft` siblings for muted backgrounds.

```scss
:root[data-theme="light"] {
    --bg: #f6f7f9;
    --surface: #ffffff;
    --text: #0f172a;
    --muted: #475569;
    --border: #e2e8f0;
    --accent: #1f6feb;
    --accent-soft: #dbe8ff;
    --radius: 10px;
    --shadow: rgb(16 24 40 / 6%);
    --ok: #15803d;
    --ok-soft: #dcfce7;
    --warn: #b45309;
    --fail: #b91c1c;
}
```

## Themes

- `:root[data-theme="light"]` / `:root[data-theme="dark"]`.
- Toggled from client script, persisted in `localStorage`.
- `prefers-color-scheme` drives only the initial pick on first visit, never the running theme.

## Formatting

- Opening `{` on the same line as the selector. Closing `}` on its own line.
- One property per line, each terminated with `;`.
- 4-space indent. Nesting kept to 1-2 levels.
- Multi-selector lists inline-comma.
- No column alignment of property values.

```scss
.card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 16px 20px;
    box-shadow: 0 1px 2px var(--shadow);
}
```

## Class naming

- kebab-case.
- Semantic components: `.card`, `.card-body`, `.card-summary`, `.card-actions`.
- Modifier variants: `.button`, `.button-primary`, `.button-danger`, `.button-small`.
- No utility classes. If you need one, add a semantic class instead.

## State

Attribute selectors over state classes:

- `[data-theme="dark"]`, `[data-tone="warn"]`, `[hidden]`.
- `:hover`, `:focus-visible`, `:disabled`, `:not(:disabled)`.

## Units

- `px` for sizing. Spacing scale 2 / 4 / 6 / 8 / 10 / 12 / 14 / 16 / 18 / 20.
- Layout spacing (page and section gaps): 24 / 32 / 40 / 48 / 64 / 80.
- `rem` for text sizes when accessibility demands user scaling.
- Lowercase hex for colors. Space-separated `rgb(r g b / a%)` for transparency.

## Transitions

Short and functional, 0.12s–0.15s with `ease`:

```scss
transition: background-color 0.12s ease, border-color 0.12s ease, color 0.12s ease;
```

## Media queries

Progressive enhancement using `max-width`. Breakpoints at 560, 600, 720, 900.

```scss
@media (max-width: 720px) {
    .layout {
        grid-template-columns: 1fr;
    }
}
```

## Property order

Grouped, not alphabetical. Rough order: display and positioning, layout (`flex`/`grid`), box model, typography, color, border, effects, transitions.
