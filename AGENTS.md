# AGENTS.md

## Cursor Cloud specific instructions

This is a static website (HTML/CSS/JS) with no build step, no package manager, and no external dependencies.

### Running the dev server

```bash
python3 -m http.server 8000 --directory /workspace
```

Then open `http://localhost:8000` in a browser. The site **must** be served over HTTP — opening `index.html` directly via `file://` will cause `fetch()` calls to fail and all content sections will show "Loading...".

### Project structure

- `index.html` — page structure and SEO meta tags
- `styles.css` — dark minimalist design with CSS variables
- `script.js` — content hydration via `fetch()` API
- `content/*.txt` — plain text content files loaded at runtime
- `CNAME` — GitHub Pages custom domain config

### Lint / test / build

There are no linters, test frameworks, or build tools configured. Validation is done by visually inspecting the site in a browser. The key check is that all content sections render actual text (not "Loading...").

### Content editing

Edit `.txt` files in `content/` directory. See `README.md` and `claude.md` for content format details (double newlines create paragraph breaks).
