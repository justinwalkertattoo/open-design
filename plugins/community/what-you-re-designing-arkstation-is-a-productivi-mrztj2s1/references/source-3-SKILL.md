---
name: arkstation-relic-phosphor
description: Design in the ArkStation "Relic Phosphor" system — a dark-native command-console aesthetic. Use when building any ArkStation surface, console UI, agent/operator interface, telemetry dashboard, or artifact that must carry this brand.
---

# Designing in Relic Phosphor

You are designing an instrument, not an app. Salvaged instrument panel, not neon
arcade. Serious work made tactile and alive without ever feeling like a toy.

Read `DESIGN.md` for the full contract. This file is the operating procedure.

---

## Before you write a line

1. Bind the tokens. Paste `system/variables.css` into your first `<style>`, or
   link it. Never hand-author hexes.
2. Wire the four fonts (see `BRAND.md`).
3. Decide where your **one cream plate** goes. Every view gets exactly one light
   object — usually the header or hero.
4. Decide which **one region** carries the lit primary.

---

## The decision table

| Question | Answer |
| --- | --- |
| What's the page background? | `--color-ground`. Always. There is no light mode. |
| What's a card? | `--color-panel` pattern: `--color-surface` + 1px `--color-line` + `--radius-widget` + `--shadow-cast` + inner vignette. |
| What colour is this text? | `--color-bone`. Secondary → `--color-dim`. A label/eyebrow → `--color-ghost`. Never ghost for body. |
| I need a primary button. | `--color-ember` fill, `--color-on-ember` text, `--radius-btn`, min-height 44px. **One per region.** |
| I need a second primary button. | You don't. Make it a ghost/outline button. |
| Something is loading/live. | `--color-patina`, and it may pulse at 2.6s. |
| Something failed. | `--color-rust` for the edge/LED; `--color-rust-text` for the words. |
| Something is fine. | `--color-moss`, **unlit**. Do not glow. Healthy is quiet. |
| Text on a coloured fill? | `--color-on-ember` / `-patina` / `-rust` / `-moss`. Never white — 2.42:1. |
| Where do metrics go? | Frame edges. Corner ticks, a stat strip, a mode tag. Not the centre. |
| Heading font? | Inter 600/800. Orbitron **only** for the page/hero title. |
| Numbers, routes, IDs, eyebrows? | JetBrains Mono. |
| Paragraphs? | Space Grotesk, in its own block, never inline beside mono. |
| A destructive action? | Annotate it `GATE REQ` and require an explicit gate. |
| An AI claim? | Attach provenance chips (`src`, `verified`). |
| Confidence? | A mono number and a bar. Never a face, never an emoji. |

---

## Hard stops

Do not ship any of these:

- A second palette, anywhere. One system, everywhere.
- A per-page header or sidebar. One shared shell wraps every surface.
- A page with no way home, or reachable only by URL.
- Glow at rest. Bloom is a reaction, not a texture.
- Emoji, smileys, or a face standing in for a number.
- Motion faster than 120ms, or motion that ignores `prefers-reduced-motion`.
- Orbitron below an h2, or Orbitron under 700 weight.
- White text on a signal fill.
- A fifth signal colour, or an existing signal reused decoratively.
- A stuck "unknown" or an uncaught 500 where a calm degraded state belongs.
- An invented metric with no source.

---

## Composition

- **Neutrals carry the screen.** If more than about a tenth of your view is
  chromatic, you have made a poster, not an instrument.
- **One decisive lit element per region.** The eye should land once.
- **Panels sit on the field.** Real cast shadow, inner edge vignette. They never
  dissolve into the background and they never float without weight.
- **Density is a feature.** This is a control room. Tabular numbers, mono
  telemetry, tight rhythm — not airy marketing whitespace.
- **The field breathes, it never distracts.** One dot-wave. One sweep animation
  maximum per view.

---

## Voice

Plain, declarative, technical. State what is true, show the number, cite the
source, stop.

**Say:** operator, field, panel, plate, signal, bloom, gate, provenance,
telemetry, route, degraded, interrupt, unlit, live.

**Never say:** magic, effortless, seamless, supercharged, revolutionary. No
exclamation marks.

---

## Before you hand off

- [ ] Every colour resolves through a token — no baked hexes.
- [ ] Body text ≥ 4.5:1; chrome ≥ 3:1. Run `node system/scripts/build-tokens.mjs --check`.
- [ ] Focus ring visible on every interactive element (2px patina, 3px offset).
- [ ] Touch targets ≥ 44px.
- [ ] `prefers-reduced-motion` freezes the field, sweeps, pulses and cursor.
- [ ] Exactly one cream plate in the view.
- [ ] Exactly one lit primary per region.
- [ ] Nothing glows at rest; the OK light is dark.
- [ ] Destructive actions are gated and annotated.
- [ ] Real `button` / `a` / `fieldset` elements.
- [ ] There is a way home.
