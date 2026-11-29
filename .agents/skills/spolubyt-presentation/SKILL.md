---
name: spolubyt-presentation
description: Build the Spolubyt UI-spec presentation from the source Markdown with Marp. Use when creating or regenerating the slide deck (PDF/PPTX/HTML) from spolubyt-docs, adding slides, restyling, or inserting images. Do not use for ordinary app code work.
---

# Spolubyt presentation (Marp)

Turn the UI specification into a slide deck with Marp CLI. The source spec is the content of record; the deck is a condensed, slide-formatted copy. Never edit the source to make slides fit.

## Paths

| Role | Path |
| --- | --- |
| Source spec (read-only content) | `spolubyt-docs/spolubyt-ui-specifikace.md` |
| Deck source (edit this) | `spolubyt-docs/presentation/spolubyt-ui-specifikace-slides.md` |
| Image assets | `spolubyt-docs/presentation/Images/` |
| Outputs | `spolubyt-docs/presentation/spolubyt-ui-specifikace-slides.{pdf,pptx,html}` |

Image paths inside the deck are relative to the deck file, e.g. `Images/Screenshot.png`.

## Prerequisites

- Marp CLI installed globally: `npm install -g @marp-team/marp-cli` (v4.x).
- Chrome present at `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` (PDF/PPTX need a browser). Set `CHROME_PATH` for every build.

## Build

Run from `spolubyt-docs/presentation`:

```bash
export CHROME_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
marp spolubyt-ui-specifikace-slides.md --pdf  -o spolubyt-ui-specifikace-slides.pdf  --allow-local-files
marp spolubyt-ui-specifikace-slides.md --pptx -o spolubyt-ui-specifikace-slides.pptx --allow-local-files
marp spolubyt-ui-specifikace-slides.md --html -o spolubyt-ui-specifikace-slides.html --allow-local-files
```

Verify page count after build:

```bash
mdls -name kMDItemNumberOfPages spolubyt-ui-specifikace-slides.pdf
```

## Deck conventions

- Frontmatter: `marp: true`, `theme: default`, `size: 16:9`, dark slate background `#020617`, emerald accents. Custom `style` block carries the palette, table, code and layout rules. Keep the app palette (slate/emerald); do not add light mode.
- Slides are separated by `---`. Each content slide starts with a `#` heading. Use `<!-- _class: ... -->` and `<!-- _paginate: false -->` directives for special slides.
- Section classes:
  - `lead` — centered title/section/thank-you slides.
  - `persona` — one persona per slide, fields: Jméno · Věk · Pohlaví, then Koníčky / Typický den / Krátká historie / Cíl / Pain points.
  - `uc` — one use case per slide, sections Uživatel and Systém.
  - `goals` — user goals as two 2-column tables side by side (`.cols` flex wrapper, raw HTML tables).
- Mermaid is not rendered by Marp. Convert diagrams to ASCII `text` blocks or simplify.
- Czech copy throughout; keep identifiers and code literals verbatim.

## Add a slide

Insert a new `---` block at the right position. For an image:

```md
# 11. Grafický návrh — Dashboard

<img src="Images/Screenshot.png" width="640" />
```

Use `<img>` for sizing; plain `![popisek](Images/x.png)` for simple inline images. Background image:

```md
<!-- _backgroundImage: url("Images/pozadi.png") -->
<!-- _backgroundSize: cover -->
```

Replace any `*[obrazek: ...]*` placeholder with a real image reference. Images must exist before building.

## Rules

- Do not modify `spolubyt-ui-specifikace.md`; it is the source. Edit only the deck.
- After any deck edit, rebuild all three formats and confirm the page count.
- Keep slide text short; move detail into speaker notes or split into more slides rather than shrinking fonts below ~14px.
- This is documentation tooling: no app version bump is required.