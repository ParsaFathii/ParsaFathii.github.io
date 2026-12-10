# parsafathii.github.io

Source for **https://parsafathii.github.io** — a single-page portfolio.

## Stack

Vanilla HTML, CSS and JavaScript. No framework, no build step, no trackers.
Fonts are self-hosted (Archivo and IBM Plex Mono), and the page works without
JavaScript; `prefers-reduced-motion` turns the animations off.

## Layout

```
index.html      all content, one page split into numbered sections
assets/css/     design tokens, layout, animation layer
assets/js/      interactions (reveal, canvas, tilt, cursor, nav)
assets/fonts/   self-hosted woff2 subsets
assets/img/     screenshots taken from the public repositories
404.html        not-found page
robots.txt
sitemap.xml
```

## Editing

Project entries live in `index.html`. Screenshots go in `assets/img/` (WebP
preferred). The `REV` labels in the header and footer mark the current build.

## Notes on content

Every project shown is public and inspectable, and the screenshots are captures
of the running applications. Metrics and dates are taken from the repositories
rather than invented. The SPERLUS section is architecture-level only; client
identity and inspection data are not published.
