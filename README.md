# Youxin Zhu's Homepage

A minimal static homepage (no build step), served by GitHub Pages.

## Where to edit

- `content/profile.md`: avatar, name, tagline and quick links in the header
- `content/main.md`: about, news, publications, experience, education, honors, teaching.
  Keep the existing HTML blocks and class names (`section-title`, `paper-card`, `intern-card`, ...).
  - In a `paper-card`, `data-selected="true"` shows the paper under "Selected"; papers without it appear only under "All".
  - Add `no-image` to a `paper-card` that has no figure.
- `images/`: avatar and paper figures
- `index.html`: layout, styles and page behavior

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://127.0.0.1:8000.

Layout adapted from [Laip11.github.io](https://github.com/Laip11/Laip11.github.io).
