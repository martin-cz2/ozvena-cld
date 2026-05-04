# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static single-page website for **Společnost Ozvěna z.s.** — a Czech nature conservation and landscape management non-profit. The entire site is one self-contained file: `index.html` with all CSS and JavaScript embedded.

## Running locally

```powershell
npx serve -l 8347
# then open http://localhost:8347
```

No build step, no compilation, no dependencies to install. Open `index.html` directly in a browser or serve with any static file server.

## Architecture

**Everything lives in `index.html`** — CSS custom properties, layout, JS behavior, all content. No external JS framework, no bundler.

Key structural regions inside the file (in order):

1. **CSS variables** (`--color-*`, `--font-*`, `--breakpoint-*`) — change these to restyle the whole site
2. **Dark mode overrides** — `html[data-theme="dark"]` block near end of `<style>`; theme persisted in `localStorage` key `ozvena-theme`; FOUC-prevention inline script in `<head>`
3. **Nav** — fixed top bar, transparent until scroll, collapses to hamburger on mobile; includes theme toggle button (moon/sun icon)
4. **Hero** — full-viewport slideshow (5 slides, 5.5 s interval), controlled by `hero-slides` / `hero-indicator` JS; `h1` has hover scale+rotate animation
5. **Trust bar** — static one-liner strip; green background in dark mode for contrast
6. **Services** (`#sluzby`) — 4-card grid
7. **Why Ozvěna** (`#proc-ozvena`) — dark section, 6-card grid
8. **For whom** (`#pro-koho`) — 4-card grid
9. **Gallery** (`#galerie`) — CSS Grid (4 cols desktop / 3 tablet / 2 mobile), items 1 and 9 span 2 rows (tall); click opens lightbox
10. **Lightbox** — fullscreen overlay, prev/next navigation, keyboard (←/→/Esc), touch swipe, counter, focus management
11. **References** (`#reference`) — 6-card grid with real project data
12. **Contact** (`#kontakt`) — dark section, info column + form; form submit is a demo simulation (no backend)
13. **Footer**

JavaScript IIFEs at bottom of `<body>` (no external libs):
- `hero slideshow` — `setInterval` at 5 500 ms, dot indicators
- `gallery lightbox` — opens on `.gallery-item` click, navigates via prev/next buttons, keyboard, swipe
- `theme toggle` — reads/writes `ozvena-theme` in `localStorage`, respects `prefers-color-scheme` on first visit
- `nav scroll state` — adds `.scrolled` class at 60 px scroll
- `active nav link` — scroll tracking
- `mobile menu` — hamburger toggle, ESC close, body scroll lock
- `back to top` — shows at 400 px scroll
- `fade-in` — `IntersectionObserver` on `.fade-in` elements
- `contact form` — client-side validation + simulated 1 200 ms async send

## Dark mode

- Toggle button is in the nav (moon = switch to dark, sun = switch back to light)
- Implemented via `html[data-theme="dark"]` CSS attribute selector — no JS class toggling
- Light sections get dark backgrounds (`#131d0e` body, `#182415` muted), cards get `#1a2c12`
- Dark sections (`.section--dark`, footer, trust bar in light mode) mostly unchanged; trust bar gets green bg in dark mode
- Heading colors overridden directly (can't use variable — `--color-heading-dark` is dual-use as bg color too)

## Gallery photos

14 photos used in the grid lightbox, sourced from:

| Category | Path prefix |
|---|---|
| Péče o zeleň | `fotky/pece-o-zelen/` |
| Bezobratlí | `fotky/bezobratli/` |
| Obratlovci | `fotky/obratlovci/` |
| Rostliny | `fotky/rostliny/` |

Photo filenames contain Czech characters and spaces — always quote paths in HTML attributes.

## Assets

| Directory | Contents |
|---|---|
| `logo/` | SVG-equivalent PNGs: `ozvena-logo-white.png` (dark bg), `ozvena-logo-green.png`, `ozvena-logo-dark.png` |
| `favicon/` | Full favicon set; HTML snippet in `favicon/__html_kod.txt` |
| `fotky/` | Photos for hero (`hero1–4 *`) and sections (`bezobratli/`, `obratlovci/`, `pece-o-zelen/`, `rostliny/`) |
| `fotky/background_footer.jpg` | Available but not currently used |

## Brand

Full brand manual is in `ozvena-brief-brand.md`. Key values to respect:

- **Colors:** `#8bbb07` (green), `#e85d2e` (CTA), `#4a6a1c` (dark bg), `#101f0d` (text)
- **Fonts:** Quicksand (headings), Nunito (body) — loaded from Google Fonts
- **Tone:** concrete, active verbs, no corporate jargon — see sections 5 and 9 of the brand manual
- **CTA text conventions:** "Napište nám", "Potřebuji pomoct s územím", "Poptat …" (not "Kontaktujte nás")

## Contact form

Currently a demo — the submit handler waits 1 200 ms and shows a success message. To wire a real backend, replace the `setTimeout` block inside the `contact form` IIFE with a `fetch()` call posting the `FormData` to your endpoint.
