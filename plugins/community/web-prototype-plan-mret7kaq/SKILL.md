# Web Prototype — Plan

> **Status:** Draft for review. This is a *plan*, not the artifact. Once you approve the open questions below, we generate `index.html` from the Web Prototype seed.

## Intent

Build a **high-fidelity, single-page web prototype** for **product evaluators** using the bundled Web Prototype skill. The plugin supplies the seed (`template.html`), the 8 paste-ready section layouts (`layouts.md`), and a P0/P1/P2 self-check (`checklist.md`). The deliverable is **one self-contained `index.html`** composed from the seed + layouts — not hand-written CSS.

The seed bakes in good defaults: serif display (`Iowan Old Style` / Charter / Georgia), system sans body, mono numerics, a single accent used ≤2× per screen, `.ph-img` placeholders (never external stock URLs), and a 920px mobile reflow that already works.

## Open questions (must resolve before generating)

- [ ] **What is the product?** No name, category, or copy exists yet. We need a real subject (a fictional-but-specific product is fine) to avoid filler.
- [ ] **Page kind / section rhythm?** Options:
  - [ ] Landing — hero → features → stats/quote → split detail → CTA
  - [ ] Marketing/editorial — hero-center → log list → CTA
  - [ ] Pricing — hero-center → comparison table → CTA
  - [ ] Docs/feature index — hero-center → log list → CTA
- [ ] **Visual direction?** Plugin says "No design system." Pick one:
  - [ ] Modern minimal (Linear/Vercel — neutral, product palette)
  - [ ] Human/approachable (Airbnb/Duolingo — friendly, generous radii)
  - [ ] Tech/utility (Datadog/GitHub — dense, mono, data-led)
  - [ ] Editoral (Monocle/FT — serif magazine)
  - [ ] Brutalist/experimental (Are.na/Yale — loud type, visible grid)
  - [ ] You pick for me.
- [ ] **Accent color?** If the product/brand implies one, name it. Otherwise the seed default terracotta `#c96442` is the starting point (we'll express it in OKLch).

## Build steps (once questions are answered)

1. **Lock direction** — bind the six `:root` tokens (bg / surface / fg / muted / border / accent) from the chosen direction; swap `<title>` + nav brand.
2. **Plan section list** — state the chosen rhythm in one sentence before writing (so you can redirect cheaply).
3. **Paste layouts** — copy `<section>` blocks from `layouts.md` into `<main id="content">`; replace every `[REPLACE]` with real, specific copy.
4. **Self-check** — run `checklist.md` top to bottom; every P0 must pass (no raw hex outside `:root`, serif display, ≤2 accents/screen, no invented metrics, no filler, `data-od-id` on every `<section>`, mobile reflow, no `scrollIntoView`).
5. **Critique** — 5-dim score (clarity / hierarchy / typography / motion / brand); converge at ≥4.
6. **Write `index.html`** and summarize.

## Acceptance checks

- [ ] Single self-contained HTML file, no external image/stock URLs.
- [ ] Every section has `data-od-id`.
- [ ] Real copy only — no "Feature One", no invented stats.
- [ ] Accent used at most twice per screen.
- [ ] No horizontal scroll at 360 / 390 / 430 / 768 / 1024 / 1440px.

## Next step

Review and answer the four open questions above (product, page kind, visual direction, accent). Reply inline or I can send a structured question card. After that, I generate `index.html` from the seed and post a summary — no more questions unless something is genuinely ambiguous.

## Provenance

Formalized by Open Design from candidate 7501cdd9-64ac-4c09-ab6b-44d3018d2a59.
