# Personal website

Single-page static portfolio: everything (HTML, CSS, a little JS) is in `index.html`, images under `assets/`. No build step and no dependencies.

## Preview

```bash
python3 -m http.server 8000
```

## Things the code does not show

- This repo is public; do not add private contact details, client names or unpublished project details.
- Project screenshots live in `assets/images/projects/<slug>/main.*`; keep `alt` text descriptive and `loading="lazy"` on them.
- Check the responsive breakpoints in `index.html` (768, 640 and 480 px) after layout changes.
