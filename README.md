# My First Website

A minimal static site with light/dark theme toggle.

## Getting started

- Open `index.html` directly in your browser, or
- Serve locally to avoid any CSP or file URL quirks:

```bash
cd "$HOME/my-first-website"
python3 -m http.server 5173
```

Then visit `http://localhost:5173`.

## Structure

- `index.html`: main page
- `styles.css`: basic styling and theme
- `script.js`: theme toggle + persistence
