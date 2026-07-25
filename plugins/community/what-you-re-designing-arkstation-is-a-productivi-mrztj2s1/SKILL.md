---
name: "what-you-re-designing-arkstation-is-a-productivi"
category: Brands
surface: web
colors:
  ground: "#050607"
  surface: "#121212"
  bone: "#efe9db"
  dim: "#a6a398"
  line: "#262626"
  ember: "#d99a4e"
  patina: "#79c4b7"
---

# what-you-re-designing-arkstation-is-a-productivi

> Category: Brands

> Surface: web

*A productivity operating system that wears the face of a command console.*

Relic Phosphor is the canonical visual and interaction system for ArkStation — real work (bookings, agents, models, money) rendered with the gravity of a control room. The look is aged metal and warm ember light glowing on a cold, matte field: a salvaged instrument panel, not a neon arcade.

The system is dark-native and neutral-dominant. Roughly ninety percent of any screen is greyscale; hue is spent like it is expensive, because on this system it is. Four signals — ember, patina, rust, moss — each mean exactly one thing and are never reused decoratively. A single dot-wave field sits behind everything, and panels cast onto that field on a real shadow rather than dissolving into it. One cream plate per view is the single light object, like a printed label pinned to dark metal.

Glow is a reaction, not a texture: bloom appears only on interaction or a live state, and the OK light is deliberately unlit. Every AI claim ships provenance; nothing destructive executes without an explicit gate.

## Color Palette

| Role | Name | Hex | Usage |
| --- | --- | --- | --- |
| background | Ground | `#050607` | The matte field. Page background everywhere — this system has no light mode. |
| surface | Surface | `#121212` | Panels. Floats above the field on a cast shadow with an inner edge vignette; never dissolves into it. |
| foreground | Bone | `#efe9db` | Primary text. 16.75:1 on ground, 15.48:1 on surface. |
| muted | Dim | `#a6a398` | Secondary text and metadata. 8.03:1 on ground — safe for body copy. |
| border | Line | `#262626` | Panel borders. Also the dot colour of the one field. |
| accent | Ember | `#d99a4e` | The one warm primary. Primary actions, warnings, and pending approval gates — pending is a warm state. One lit primary per region. 8.38:1 on ground. |
| accent-secondary | Patina | `#79c4b7` | The one cool signal. Live state, focus ring, agent message edge. 10.04:1 on ground. |

## Typography
- **Display:** Orbitron — weights 700, 900 — fallbacks: Eurostile, Michroma, ui-sans-serif, system-ui, sans-serif
- **Body:** Space Grotesk — weights 400, 500 — fallbacks: Inter, ui-sans-serif, system-ui, sans-serif
- **Mono:** JetBrains Mono — weights 400, 500 — fallbacks: ui-monospace, SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace

## Voice & Tone

- **Adjectives:** instrumental, grave, tactile, restrained, analog, precise, salvaged
- **Tone:** We are an instrument, not an assistant. Plain, declarative, technical. Serious work made to feel alive without ever feeling like a toy. State what is true, show the number, cite the source, and stop.

### Messaging pillars
- Neutrals primary — colour is a signal, not a surface. A screen full of colour is a screen where nothing is important.
- One field — a single dot-wave sits behind everything. No grain, no grid, no second layer.
- Refactor, don't layer — replace the owner. Never stack a second palette, shell, or override.
- Warm on cool — ember and rust are warm and sit on a cold neutral ground. Patina is our one cool signal.
- Glow = alive — bloom appears only on interaction or a live state. At rest, nothing glows. OK is unlit.
- Data at edges — telemetry lives at frame edges. The centre stays content.
- Claims ship provenance — every AI statement carries a source and a verification mark.
- Nothing ungated — destructive and deploy actions are annotated and require an explicit gate.

### Vocabulary
- **Use:** operator, field, panel, plate, signal, bloom, gate, GATE REQ, provenance, telemetry, route, lens rail, content stage, continuity ribbon, degraded, interrupt, unlit, live
- **Avoid:** emoji and smileys of any kind, confidence expressed as a face, magic, effortless, seamless, supercharged, revolutionary, exclamation marks, invented metrics without a source, alert theater

## Imagery

- **Style:** Salvaged instrument panel. Aged metal and warm ember light on a cold, matte field. Photographic or rendered hardware, never illustration.
- **Subjects:** control-room and instrument-panel hardware, printed labels pinned to dark metal, the dot-wave field itself, telemetry and readouts
- **Treatment:** Neutral greyscale base with a single scarce warm light source. Real cast shadow with an inner edge vignette. Low saturation; the signal colours are the only hue in frame.
- **Avoid:** neon / cyberpunk arcade palettes, purple or violet gradients, hand-drawn SVG humans, faces or scenery, stock office photography, emoji or icon-per-heading decoration, glow at rest

## Layout

- **Radius:** 16px panels and plates (--radius-widget), 12px controls (--radius-btn)
- **Border weight:** 1px
- **Spacing:** 4px unit, 8px step — 8/12/16/20/24/32/48 scale

### Posture rules
- Dark-native. Ground #050607 is the page background on every surface; there is no light theme. The cream plate is a scoped object, not a mode.
- SIGNALS BEYOND THE SEVEN ROLES ABOVE — error/interrupt is Rust #C25B38, ok is Moss #8FAE8C (unlit by law), and the one light object is the cream Plate #E2DCC9 with ink #232220 and accent #C24B2A. Each signal means exactly one thing; never invent a fifth or reuse one decoratively.
- TYPOGRAPHY DISCIPLINE — four roles, not two. Orbitron (display) is RESERVED for the logotype, hero and page title only: never below an h2, never in dense UI, never lighter than 700. Inter 600/800 is the UI workhorse and carries all nav, buttons, headings and prominent labels. JetBrains Mono 400/500 carries telemetry, routes, metrics, IDs and the uppercase eyebrow. Space Grotesk 400/500 is prose only and never sits inline beside mono.
- TEXT ON COLOUR — never white on a signal fill (white on ember measures 2.42:1). Use --color-on-ember / -patina / -rust / -moss, all #050607. For error text at body size use --color-rust-text #C7603D, not raw rust; on the cream plate use --color-plate-rust-text #AD3814. Ghost #6B6A62 is a label colour at 3.73:1 and must never carry body copy.
- Panels cast onto the field on a real shadow and carry an inner edge vignette — they never dissolve into the background.
- Exactly one cream plate per view. It is the single light object.
- One lit primary per region. Bloom on hover and live states only; at rest nothing glows.
- Telemetry sits at frame edges — corner ticks, a stat strip, a mode tag. The centre stays content.
- One shared app shell wraps every surface: continuity ribbon, lens rail, content stage, collaborator panel, status bar. No per-page headers or sidebars.
- Every surface is reachable by a real link in the shell. Nothing is URL-only, and no page strands the operator on browser-back.
- Backend failures render a calm, explicit degraded state — never a stuck 'unknown' or an uncaught 500.
- Approval gates carry an ember left edge; agent messages carry a patina left edge; interrupt is rust and never primary-lit.
- Confidence is a mono number and a bar. Never a face, never an emoji.
- Focus is a 2px patina ring at 3px offset, always visible, never removed.
- One sweep animation maximum per view.

---

<!-- BEGIN hand-maintained supplement.
     Everything above this line is generated from brand.json by `od brand finalize`
     and will be rewritten on the next run. Everything below is authored and will
     be lost if that happens — the canonical copy lives in BRAND.md and SKILL.md. -->

## Supplement — what the brand record schema can't hold

### The full signal set

The palette table above carries the seven normalized roles. The system actually
has four signals plus the plate. Each means exactly one thing.

| Token | Hex | OKLCH | Means |
| --- | --- | --- | --- |
| `--color-ember` | `#D99A4E` | `oklch(73.3% 0.119 69.1)` | primary · warning · gates (warm) |
| `--color-patina` | `#79C4B7` | `oklch(76.8% 0.077 181.9)` | live · focus · agent edge (cool) |
| `--color-rust` | `#C25B38` | `oklch(59.2% 0.141 39.0)` | error · interrupt |
| `--color-moss` | `#8FAE8C` | `oklch(71.8% 0.059 142.6)` | ok · **unlit by law** |

The OK light is dark on purpose (Law 05). Healthy is the quiet default; you only
light something up when it wants a human.

**The one light object** — scope it with `.rp-plate` or `[data-surface="plate"]`,
one per view, never inverting the page:

| Token | Hex | Role |
| --- | --- | --- |
| `--color-plate` | `#E2DCC9` | cream print surface |
| `--color-plate-ink` | `#232220` | ink on plate (11.59:1) |
| `--color-plate-rust` | `#C24B2A` | accent on plate — rules and fills only |

**Deeper neutrals** beyond the seven roles: `--color-surface-2` `#161616` (inset
cells, operator bubbles, ledger rows), `--color-line-2` `#333331` (dividers,
control borders), `--color-ghost` `#6B6A62` (tertiary labels, the eyebrow).

Blooms derive from their signal hue — `--bloom-ember`, `--bloom-patina`,
`--bloom-rust` — and appear only on interaction or a live state.

### Accessible text companions

Three pairs in the source spec sit under its own stated 4.5:1 floor. The signal
hexes are canonical and unchanged — correct for LEDs, edges, borders and fills,
which are held to 3:1. For **text at body size**, use these lightness-shifted
forms of the same hue:

| Token | Hex | Replaces | Measured |
| --- | --- | --- | --- |
| `--color-rust-text` | `#C7603D` | rust as error text on surface (was 4.32:1) | **4.61:1** |
| `--color-plate-rust-text` | `#AD3814` | plate-rust as text on plate (was 3.53:1) | **4.57:1** |
| `--color-on-ember` / `-patina` / `-rust` / `-moss` | `#050607` | white on a signal fill (2.42:1 on ember) | **4.68–10.04:1** |

Full measurements: `system/contrast-report.json` — 24/24 pairs pass at their
applicable floor. Re-run with `node system/scripts/build-tokens.mjs --check`.

### Typography — the fourth role

The record above holds display, body and mono. The workhorse is missing from it:

| Role | Token | Face | Weights | Used for |
| --- | --- | --- | --- | --- |
| Display | `--font-display` | Orbitron | 700 / 900 | **Reserved.** Logotype, hero and page titles only. Never below an h2. |
| **UI** | **`--font-ui`** | **Inter** | **600 / 800** | **The workhorse: nav, buttons, headings, prominent labels.** |
| Data | `--font-mono` | JetBrains Mono | 400 / 500 | Telemetry, routes, metrics, IDs, eyebrows. |
| Body | `--font-body` | Space Grotesk | 400 / 500 | Prose only. Never inline beside mono. |

**Scale:** 12 / **14** / 18 / 22 · headings 18 / 22 / 26 / 32 / 38. Line height
1.571 body, 1.25 heading. **The eyebrow** is the one consistent label pattern:
uppercase, mono, `letter-spacing: 0.16em`, ghost, 11–12px.

### Elevation, motion, targets

- `--shadow-cast` `0 14px 34px rgba(0,0,0,.6), 0 3px 10px rgba(0,0,0,.45)` plus an
  inner edge vignette. Panels cast onto the field and never dissolve into it.
- `--ease-analog` `cubic-bezier(0.45,0.05,0.35,1)`. Bloom 180ms, LED pulse 2.6s,
  telemetry sweep 3.4s, seam shimmer 4.8s. **Nothing faster than 120ms.**
- 44px minimum touch target (`--touch-min`); `controlHeight` defaults to 44.
- Focus: `2px solid var(--color-patina)`, 3px offset. Always visible.
- `prefers-reduced-motion` freezes the field, sweeps, pulses and the cursor.

### The One Field

Charcoal dots (`--color-line`) on a 30px grid, brightness driven by two crossing
sine waves, neutral grey only. Lit crests bloom and swell slightly; unlit dots
stay subtle. Reduced motion renders a single static frame. No grain, no grid, no
second layer (Law 02).

### Components

| Class | What it is |
| --- | --- |
| `.rp-panel` | Matte surface, cast shadow, inner edge vignette. The default container. |
| `.rp-plate` | Cream artifact surface for headers and hero. One per view. |
| `.rp-btn` `--primary` `--danger` | Inter, 44px min height. One lit primary per region; bloom on hover only. |
| `.rp-led` `--live` `--warn` `--err` `--ok` | Status dots. Live pulses patina at 2.6s; OK is unlit. |
| `.rp-badge` `--validated` `--proven` `--blocked` | Lifecycle badges. Proven is the only filled badge. |
| `.rp-triage` `--keep` `--integrate` `--discard` | Surface-audit verdict tags. |
| `.rp-eyebrow` | Uppercase mono label, 0.16em tracking, ghost. |

**Extraction backlog** — hand-rolled per page today, needs to become `@ark/ui`:
Card · Table · Tabs · Field/Label · Checkbox/Switch/Radio · Popover/Sheet/Drawer ·
Toast · Skeleton · Breadcrumb · Metric tile · Status pill · Provenance chip ·
Command palette · Nav rail · App shell.

### Patterns

**AI conversation.** Operator messages right-aligned on `surface-2`. Agent
messages carry a patina left edge and a mono identity label. Tool calls collapse
to mono ledger rows. The stream cursor is the only blink. Interrupt is always
visible, rust, never primary-lit.

**Trust & gates.** Approval gates carry an ember left edge — pending is a warm
state. Confidence is mono plus a bar, never a face or emoji. Every AI claim ships
provenance chips (`src`, `verified`).

**HUD.** Data at the edges only — corner ticks, a stat strip, a mode tag. One
sweep animation max. Toasts are mono cards, not alert theater.

**Command surfaces.** A persistent bottom command dock, a `Cmd/Ctrl+K` palette,
and a `Ctrl+Space` companion drawer. Destructive and deploy commands are
annotated **"GATE REQ"**. The selected row is the region's one lit element.

### Navigation & shell (non-negotiable)

1. **One shared app shell** — continuity ribbon, lens rail, content stage,
   collaborator panel, status bar. No per-page headers or sidebars.
2. **Real global navigation.** Every surface is reachable by a link. Nothing is URL-only.
3. **Always a way home.** No page strands the operator on browser-back.
4. **Graceful degraded states.** Never a stuck "unknown" or an uncaught 500.

### Working in the system

```bash
node system/scripts/build-tokens.mjs          # seed -> every token file
node system/scripts/build-tokens.mjs --check  # contrast report only
node system/scripts/retheme.mjs               # re-point generated HTML at the tokens
```

There is exactly one authored colour surface: `system/scripts/relic-phosphor.seed.mjs`.
If you are pasting a hex, stop. If you are adding a second way to do something
that already exists, stop. Refactor, don't layer.

*— Design, Ark Omnitek. Neutrals primary. Glow is alive. Nothing executes ungated.*

<!-- END hand-maintained supplement. -->

## Provenance

Formalized by Open Design from candidate ffe1f8fd-f096-488a-b646-f072d16d61d7.
