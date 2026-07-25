# ArkStation — Relic Phosphor

A dark-native design system for a productivity operating system that wears the
face of a command console. Aged metal and warm ember light on a cold, matte
field.

**Direction:** Relic Phosphor v3.3 · **Source:** pasted DESIGN.md ·
**System id:** `user:what-you-re-designing-arkstation-is-a-productivi`

```
Ground   #050607    Ember   #D99A4E   primary · warning · gates
Surface  #121212    Patina  #79C4B7   live · focus
Bone     #EFE9DB    Rust    #C25B38   error · interrupt
Plate    #E2DCC9    Moss    #8FAE8C   ok · unlit
```

Orbitron (display, reserved) · Inter (UI) · JetBrains Mono (data) · Space Grotesk (body)

---

## Start here

| If you want to… | Read |
| --- | --- |
| Understand the visual contract | **`DESIGN.md`** |
| Ship it in an app | **`BRAND.md`** |
| Have an agent design with it | **`SKILL.md`** |
| Browse everything rendered | **`system/index.html`** |
| See the components | `system/kit.html` |
| See it applied | `system/artifacts/*.html` |

---

## Files

### Documentation
| Path | What it is |
| --- | --- |
| `DESIGN.md` | The visual contract — 8 laws, palette, type, layout, patterns, voice. |
| `BRAND.md` | Implementation, wiring, themes, a11y contract, migration, provenance. |
| `SKILL.md` | Operating instructions for an agent designing in this system. |
| `guide.md` | Condensed quick reference. |
| `brand.json` | Machine-readable brand record. Drives the registered design system. |
| `system/BRAND-SYSTEM.md` | How the generated bundle is built and re-themed. |

### The token layer
| Path | What it is |
| --- | --- |
| `system/scripts/relic-phosphor.seed.mjs` | **The only authored colour surface.** |
| `system/scripts/color.mjs` | OKLab/OKLCH engine, WCAG contrast, gamut-clamped ramps. |
| `system/scripts/build-tokens.mjs` | Seed → every token file + contrast report. |
| `system/scripts/retheme.mjs` | Re-points generated HTML at the token layer. |
| `system/scripts/apply-design-tokens.mjs` | Copies `variables.css` into a consuming app. |
| `system/variables.css` | `:root` canonical + `.dark` alias + `.rp-plate` scope. |
| `system/variables.dark.css` | Standalone `:root` for dark-mounted hosts. |
| `system/tokens.default.json` | Derived token set (canonical). |
| `system/tokens.dark.json` | Alias of the above — one system, one theme. |
| `system/tokens.compact.json` | Dense, **pointer-only** variant. |
| `system/theme.json` | antd `ConfigProvider` theme. |
| `system/seed.json` | The ~20-field SeedToken. |
| `system/contrast-report.json` | 24 measured WCAG pairs. |

### Rendered
| Path | What it is |
| --- | --- |
| `system/index.html` | Gallery linking everything, with a live component preview. |
| `system/kit.html` | Component showcase. |
| `system/kit.dark.html` | Same tokens via a `.dark` root — proves the alias. |
| `system/artifacts/landing.html` | Landing page. |
| `system/artifacts/deck.html` | 9-slide 16:9 deck with keyboard nav. |
| `system/artifacts/poster.html` | 3:4 print poster. |
| `system/artifacts/email.html` | Marketing email (no `<link>`; fallback stacks). |
| `system/artifacts/newsletter.html` | Multi-story digest. |
| `system/artifacts/form.html` | Split-screen signup. |
| `brand.html` | The design-system preview page. Regenerate with `od brand preview`. |

### Source evidence
| Path | What it is |
| --- | --- |
| `context/input-DESIGN.md` | The pasted spec. Ground truth. |
| `context/source-context.md` | Capture notes. |
| `assets/ARKSTATION_DESIGN_SYSTEM.md` | Formatted mirror of the source. |

---

## Rebuild — order matters

`od brand finalize` re-runs the branding engine and **regenerates**
`system/kit*.html`, `system/index.html`, `system/artifacts/*.html`, `DESIGN.md`
and `system/BRAND-SYSTEM.md` using its own light-based antd derivation. Always
follow it with the three local steps, or the bundle ships the engine's palette
instead of Relic Phosphor:

```bash
od brand preview  what-you-re-designing-arkstation-is-a-productivi-95361b
od brand finalize what-you-re-designing-arkstation-is-a-productivi-95361b
node system/scripts/build-tokens.mjs   # overwrite the token layer from the seed
node system/scripts/retheme.mjs        # re-point the 9 HTML surfaces
node system/scripts/sync-docs.mjs      # re-attach the authored doc sections
```

Steps 3–5 are idempotent — re-run them freely. `retheme.mjs` prints
`Already converged` when there is nothing left to do, and reports any hex left
baked outside a token block.

Day to day, if you are only changing the look:

```bash
node system/scripts/build-tokens.mjs          # regenerate every token file
node system/scripts/build-tokens.mjs --check  # contrast report only, no writes
node system/scripts/retheme.mjs               # re-theme the generated HTML
```

Change **one** thing — `relic-phosphor.seed.mjs` — and re-run. Everything
downstream follows. That is Law 03, and it is enforced by the build rather than
by convention: `retheme.mjs` reports any hex left baked outside a token block.

---

## Known gaps

- **No logo.** None supplied; deliberately not generated.
- **No font binaries.** Families named and CDN-wired with fallbacks.
- **No imagery samples.** Direction only.
- Upstream `relic-phosphor.css` and the `/design-system` gallery route live
  outside this project and could not be re-measured.
