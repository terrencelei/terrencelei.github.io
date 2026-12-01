# terrencelei.github.io

Personal mechanical-engineering portfolio for Terrence Lei, served by GitHub Pages at
https://terrencelei.github.io/.

A single static page with no build step and no JavaScript libraries:

| File | What it holds |
|---|---|
| `index.html` | All content: hero with the 3D project drum, six featured project chapters with inline-SVG explainers, about, experience, skills, interests, contact |
| `styles.css` | Design tokens (apple.com-style light default + keynote-black dark theme), the drum, layout, components, explainer animations |
| `main.js` | Theme toggle (saved in localStorage), mobile menu, scroll reveals, explainers that animate only in view, counters, cart video autoplay in view, the project drum (drag/swipe with inertia, arrow keys, buttons, dots, idle auto-advance) |
| `resume.pdf` | The resume linked from the nav, hero and contact section |
| `assets/` | Cart project media (real) and `assets/placeholders/*.svg` (labeled placeholders) |
| `IMAGES-NEEDED.md` | Every image slot, what to shoot, aspect ratio, confidentiality notes |
| `.nojekyll` | Serve files as-is (no Jekyll processing) |

## Edit content

- **Text:** edit `index.html` directly. Each project is an `<article class="chapter">` with an id
  (`rocket` (HALO CAD + review images), `applied-materials` (State Dept. cleanroom photo), `northrop-grumman` (hinge diagram + NASA Cygnus photo), `begley-lab` (own test footage), `genentech` (generic MoveIt screenshot), `shopping-cart`).
- **Interests:** replace `[Interest 1]` … `[Interest 4]` and their one-line descriptions in the
  `#interests` section.
- **About me:** the bio in `#about` is a draft written from the resume; rewrite it in your own voice.
- **Resume:** replace `resume.pdf` with the new file (keep the name).
- **Colors / fonts:** change the custom properties at the top of `styles.css`. Light tokens are on
  `:root` (the default for everyone); dark tokens are under `:root[data-theme="dark"]`, set only by the toggle.
- **Project drum:** each panel is an `<a class="panel">` in `.drum-ring` (hero). Its `href` is the chapter id,
  `data-hook` is the caption shown under the drum, and `--i` is its slot (six slots, 60° apart). Panel size
  and drum radius are `--pw` / `--r` on `.drum-stage`.

## Swap a placeholder image

1. Put the photo in `assets/` (JPG or WebP, around 1600 px on the long side, under ~300 KB).
2. In `index.html`, change the `<img src>` from `assets/placeholders/<name>.svg` to your file and update
   `width`, `height` and `alt`.
3. For the social preview, save a 1200x630 `assets/og.jpg` and point the `og:image` and
   `twitter:image` meta tags at `https://terrencelei.github.io/assets/og.jpg`.

See `IMAGES-NEEDED.md` for the full list and what must not be photographed.

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000/
# ?theme=dark or ?theme=light forces a theme; ?shot shows every section and explainer in its static state
```

Animations respect `prefers-reduced-motion`; with it on, every explainer shows its resting state and
the video gets controls instead of autoplaying.

## PDF version (for application portals that want a file)

Chrome's print layout collapses the two-column chapters, so the PDF is made from a full-width
screenshot sliced one section per page:

1. `python3 -m http.server 8765` in this folder.
2. Take a 1440 px full-page screenshot of `http://localhost:8765/?shot&theme=light` (any CDP
   screenshot tool; `?shot` freezes the animations and reveals every section).
3. Read each section's `top`/`height` from `.hero, article.chapter, section.sec, footer.contact`,
   crop one image per section (skills + interests together), resize to 1200 px wide and save with Pillow:
   `first.save('Terrence_Lei_Portfolio.pdf', save_all=True, append_images=rest, resolution=144, quality=82)`.

The application agent keeps the result at `~/application-agent/private/Terrence_Lei_Portfolio.pdf`.

## Cache busting

GitHub Pages serves `styles.css` and `main.js` with a 10-minute cache. `index.html` references them
with a `?v=YYYYMMDDHHMM` query; bump it whenever either file changes so browsers fetch the new copy.
