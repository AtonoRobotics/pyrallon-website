# Pyrallon Website

Marketing site for [Pyrallon](https://pyrallon.ai) — autonomous agents on a real computer, inside real limits.

**Company:** Pyrallon.AI  
**Tagline:** Intelligence that evolves.  
**Brand system:** Held Amber (Saira, bone on near-black, hold amber metal)

## Structure

- `src/pages/` — page fragments
- `src/partials/` — header, footer, layout
- `src/site.json` — nav and feature catalog
- `assets/` — CSS, fonts, brand, mockup images
- `mockups/` — product UI mockup sources
- `docs/` — product-truth, voice, page-kit
- `brand/` — Held Amber philosophy, theme, canvas
- `scripts/build.mjs` — static site build

## Build

```bash
npm install   # if needed; site is mostly static
node scripts/build.mjs
```

Serves as static HTML after build. Primary entry: `index.html`.

## Brand rules (summary)

- One typeface: Saira
- Four hues only: bone, near-black, hairline, hold amber `#C4A574`
- Never purple
- Amber is metal, not decoration
- Claims must match `docs/product-truth.md`

## License

Proprietary. © 2026 Pyrallon.AI.
