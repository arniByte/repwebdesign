# REP design-system notes (for Claude / design work)

A compact reference so any Claude session (or person) can extend REP's UI without re-deriving
the system. Pair with `voice.md` (how REP sounds) and `positioning.md` (what REP is).
Source of truth in code: `web/src/styles/r-*.css`.

---

## 1. The one rule

**Composite values never hard-code hex.** Gradients, glows, shadows, borders are built from the
atomic palette via relative color:

```css
rgb(from var(--R-accent) r g b / 0.4)
oklch(from var(--R-accent) calc(l + 0.025) c h)
color-mix(in srgb, var(--R-fg) 12%, var(--R-bg))
```

So editing one base token (`--R-accent`, `--R-success`, `--R-bg`) re-flows everything derived.
When you add a new surface, derive it the same way — don't introduce a fresh literal.

## 2. Token map (`r-tokens.css`)

- **Accent:** `--R-accent #63c1e6`, `--R-accent-soft #bae8f4`, `--R-accent-badge`, `--R-chart-2 #6fcab1` (teal).
- **Surfaces (black→light):** `--R-bg #000`, `--R-surface-sunken`, `-overlay`, `-pressed`,
  `-elevated`, `-elevated-hover`, `-card`.
- **Status:** `--R-success #17937e` (CTA), `--R-danger #c57862`.
- **Achievements:** `--R-ach-blue`, `--R-ach-locked-base`, `--R-ach-claimed-teal`, and the
  composited `--R-ach-card-*` fills (incl. `--R-ach-card-locked-grad`, the depth gradient).
- **Text/line:** `--R-fg #fff`, `--R-text-quiet`, `--R-text-placeholder`, `--R-text-dim`, `--R-line`.
- **Geometry:** `--R-r 16` / `-r-md 20` / `-r-panel-lg 30` / `-r-lg 40`; corner
  `--R-corner-superellipse: superellipse(1.4)`; `--R-blur 8.5px`.
- **Type:** `--R-font` (Graphik), `--R-font-mono` (Inter); scale `--R-fs-micro 10` … `-subheading 28`;
  line-heights `--R-lh-tight/body/copy/prose`.
- **Effects:** `--R-glow-accent`, `--R-glow-success`, `--R-focus-ring`, `--R-shadow-inset`,
  `--R-shadow-panel` (elevation).
- **Atmosphere:** `--R-atmosphere` (the layered wallpaper), `--R-atmo-base`, `--R-atmo-grain`,
  `--R-atmo-grain-opacity`.
- **Gradients:** text (`--R-grad-text-hero/handle/stat/rep`), surfaces
  (`--R-grad-surface-glass-fill/-strong`), borders (`--R-grad-border-soft/panel/primary/...`).

Tailwind v4 surface (`@theme inline`): `text-rep-accent`, `bg-rep-accent`, `text-rep-micro`,
`rounded-rep-stat`, plus the shadcn bridge (`bg-card`, `text-muted-foreground`, …).

## 3. Recipes (copy these patterns)

**Glass panel** — `composes: repGlassPanel from global;` Gives: glass fill + backdrop blur +
gradient-border mask (`::before`) + inset hairline + elevation shadow. Variants:
`repGlassPanelStacked(Lg)`, `repSectionPanel`, `repPanelBorderRing` (neutral ring).

**Gradient text** — `class="rep-text-gradient-stat"` (or `-hero/-handle/-rep`), or the
`.repPageTitle` / `.repSectionTitle` helpers (cyan→white, uppercase, tracked).

**Superellipse corners** — `border-radius: 20px; corner-shape: var(--R-corner-superellipse);`
Use on cards, panels, chips, buttons — it's a brand signature.

**Wallpaper (atmosphere)** — owned by `r-atmosphere.css`. Don't add page backgrounds; let the
global atmosphere show through translucent surfaces. To shift mood, edit `--R-atmosphere` alphas
or `--R-accent`.

**The mono kicker** — `class="kicker"` (or the FAQ `.kicker`): mono, uppercase, tracked, a short
accent rule before it. Use to label sections.

## 4. Visual do / don't (from voice.md Appendix D)

- **Do:** dark canvas; network/mycelium textures; proof cards (title + 1–2 numbers + caption);
  badges/medals/ranks; clean editorial type; negative space; glow *sparingly*; screenshots as evidence.
- **Don't:** busy gradients; cartoon mascots; generic startup illustration packs; neon overload;
  stacked italics; the green `0,255,136` neon utilities (those are old prototype leftovers — avoid for brand UI).

## 5. UI copy quick-rules (from voice.md)

- **Lowercase by default.** Uppercase only for acronyms (REP, UCG, GI, AI) and set assets
  ("Coordinating minds", "REAL RECOGNIZE REAL").
- **Warm-identity is the default temperature**, not drop/hype: "the real you, your taste,
  connections and story, by your rules."
- **No "score".** Use context-prefixed REP (Dev REP, Travel REP) or proximity ("96 fit").
- **No "verified [person]".** Use "high-REP [person]" or "real [person]".
- **Access, not gating.** "your context just opened this room", never "you need 500 REP".
- **No crypto vocab on consumer surfaces.** Outcome language only.
- Specifics beat abstractions: "Top 5% Travel REP · 48 countries" > "elite traveler".

## 6. Prototype → screenshot workflow (how the wallpaper was chosen)

Chromium + Playwright are available in this environment. To preview a CSS idea fast:

1. Build a self-contained HTML using the real tokens (see `prototypes/atmosphere-sandbox.html`
   — it inlines the `--R-*` subset and reproduces the shell).
2. Render it:
   ```js
   import pw from 'playwright'; const { chromium } = pw;
   const b = await chromium.launch({ executablePath: '/opt/pw-browsers/chromium' });
   const p = await b.newPage({ viewport:{width:1440,height:1024}, deviceScaleFactor:2 });
   await p.goto('file://.../sandbox.html#b', { waitUntil:'networkidle' });
   await p.screenshot({ path:'out.png' }); await b.close();
   ```
3. Decide on the rendered image, not in your head. Then port the winning CSS into `r-*.css`.

This keeps design decisions grounded and reversible before any production edit.

## 7. Where things live

```
web/src/styles/   r-tokens.css · r-forms.css · r-panels.css · r-type.css · r-atmosphere.css
web/src/app/      globals.css (imports the above) + per-route *.module.css
web/src/components/ui/        Button, Modal, Select, SliderTabs, ScrollTabs …
web/src/components/widgets/   AchCard, ChatPreviewCard, GraphBackground, RankRepProgressBar …
web/public/textures/rep-grain.svg   (film grain, reused by the atmosphere)
```
