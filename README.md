# Personal Portfolio — Arham Aziz Noman

Personal portfolio site for **Arham Aziz Noman**, Business Analyst and Data Scientist,
currently reading for an M.Sc. Eng. in Business Analytics at the Technical University of
Denmark (DTU) in Copenhagen.

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Site markup, metadata and inline SVG icon sprite |
| `style.css` | Design tokens, layout and components (light and dark themes) |
| `script.js` | Theme toggle, navigation, scroll reveal and active-section tracking |
| `Arham-Aziz-Noman-CV.pdf` | Downloadable CV |

No build step, no dependencies. The only external request is the Google Fonts stylesheet.

## Running locally

Open `index.html` directly in a browser, or serve the directory:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Design notes

- **Themes** — colour is driven entirely by CSS custom properties. Dark is the default;
  the light palette is defined under `:root[data-theme="light"]`. The preference is read
  from `localStorage`, falling back to `prefers-color-scheme`, and is applied before first
  paint by a small inline script to avoid a flash of the wrong theme.
- **Icons** — a single inline `<symbol>` sprite in `index.html`, stroked with `currentColor`
  so icons inherit the surrounding text colour in both themes. No icon font, no CDN.
- **Accessibility** — skip link, landmark elements, labelled sections, `aria-expanded` on the
  mobile menu, visible focus rings, and a full `prefers-reduced-motion` fallback that disables
  animation and reveals all content immediately.
- **SEO** — descriptive title and meta description, canonical URL, Open Graph and Twitter Card
  tags, and JSON-LD `Person` structured data.
- **Progressive enhancement** — all content is present in the HTML and readable with
  JavaScript disabled; the script only layers on navigation and reveal behaviour.

## Deployment

The site is static and can be hosted anywhere. For GitHub Pages, enable Pages in the
repository settings and serve from the root of the default branch.

The site is published at <https://arhamaziznoman.github.io/My_Portfolio/> (the path is case-sensitive).

## Contact

- Email — [arham.noman.dk@gmail.com](mailto:arham.noman.dk@gmail.com)
- LinkedIn — [arham-aziz-noman](https://www.linkedin.com/in/arham-aziz-noman/)
- GitHub — [ArhamazizNoman](https://github.com/ArhamazizNoman)
