# Quanta Agency Website

Marketing site for Quanta Agency — websites for local businesses.

## Structure

- `index.html` — single-page site (Hero, Services, Process, Packages, FAQ, Contact)
- `css/styles.css` — styling, mobile-first with breakpoints at 1024px, 900px, 560px
- `js/main.js` — mobile nav toggle, FAQ accordion, contact form (mailto handoff)

## Run locally

No build step required.

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy

Static site — deploys as-is to Vercel or any static host.

## Editing content

- Update the contact recipient in `js/main.js` (`RECIPIENT` constant).
- Package tiers and copy live directly in `index.html` under `#packages` — add real prices there once finalized.
