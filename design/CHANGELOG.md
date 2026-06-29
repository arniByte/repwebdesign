# Changelog — atmosphere & card refinement

Drop-in CSS changes for the `repweb` frontend (`web/`). **No JS, no DOM, no new deps.**
Everything below is token-level CSS. Safe to apply, trivial to revert.

## Files

| Action | Path (in repweb) | What |
|--------|------------------|------|
| **NEW** | `web/src/styles/r-atmosphere.css` | The wallpaper layer (`body::before` ambient + `body::after` grain). |
| edit | `web/src/styles/r-tokens.css` | + atmosphere tokens, panel-shadow token, locked-card gradient token. |
| edit | `web/src/app/globals.css` | + `@import` for r-atmosphere; `body` background → token base (retire `bg-planet.svg`). |
| edit | `web/src/styles/r-panels.css` | `.repGlassPanel` gains the soft elevation shadow. |
| edit | `web/src/components/widgets/AchCard/AchCard.module.css` | `.locked` uses the depth gradient. |

## How to apply

**Option A — patch (fastest).** From the repweb repo root:

```bash
git apply design/atmosphere.patch
```

Verified with `git apply --check` against the originals: applies cleanly and **creates the new
`r-atmosphere.css`** as part of the patch (no separate copy needed).

**Option B — copy files.** Copy these verbatim over your tree (they ARE your files + the edits):

```
design/proposed/web/src/styles/r-atmosphere.css            → web/src/styles/r-atmosphere.css   (new)
design/proposed/web/src/styles/r-tokens.css                → web/src/styles/r-tokens.css
design/proposed/web/src/app/globals.css                    → web/src/app/globals.css
design/proposed/web/src/styles/r-panels.css                → web/src/styles/r-panels.css
design/proposed/web/src/components/widgets/AchCard/AchCard.module.css → (same path)
```

Then run your usual `bun run web:dev` / Biome format. No build config changes needed.

## The edits, in full

### 1. NEW `web/src/styles/r-atmosphere.css`

Full file in `design/proposed/web/src/styles/r-atmosphere.css`. Two pseudo-elements on `body`,
both `position: fixed; pointer-events: none`; the ambient at `z-index:-2`, grain at `-1`,
disabled under `.light`.

### 2. `web/src/styles/r-tokens.css`

Added in the palette (`--R-ach-*` block):

```css
--R-ach-card-locked-grad: linear-gradient(
  180deg,
  color-mix(in srgb, var(--R-ach-locked-base) 64%, var(--R-bg)) 0%,
  var(--R-ach-card-locked) 56%,
  color-mix(in srgb, var(--R-bg) 72%, var(--R-ach-card-locked)) 100%
);
```

Added before section 4 (semantic shadcn):

```css
/* 3b. Atmosphere (site wallpaper) — consumed by r-atmosphere.css. */
--R-atmo-base: #04070a;
--R-atmo-grain: url('/textures/rep-grain.svg');
--R-atmo-grain-opacity: 0.04;

--R-atmosphere:
  radial-gradient(80% 55% at 50% -8%,
    rgb(from var(--R-accent) r g b / 0.2) 0%,
    rgb(from var(--R-accent) r g b / 0.06) 38%,
    transparent 64%),
  radial-gradient(60% 50% at 8% 96%, rgb(from var(--R-chart-2) r g b / 0.12) 0%, transparent 58%),
  linear-gradient(118deg,
    transparent 0%,
    rgb(from var(--R-accent) r g b / 0.05) 32%,
    rgb(from var(--R-accent-soft) r g b / 0.04) 46%,
    transparent 64%),
  radial-gradient(circle 2400px at 50% 220%,
    transparent 0 1599px,
    rgb(from var(--R-fg) r g b / 0.05) 1601px 1634px,
    transparent 1656px),
  radial-gradient(130% 130% at 50% 40%, transparent 58%, rgb(from var(--R-bg) r g b / 0.55) 100%),
  radial-gradient(140% 90% at 50% -20%, #0a141b 0%, #05080b 46%, var(--R-atmo-base) 100%);

/* Panel elevation — lifts glass panels off the now-richer wallpaper. */
--R-shadow-panel: 0 18px 50px -28px rgb(from var(--R-bg) r g b / 0.85);
```

### 3. `web/src/app/globals.css`

```diff
 @import '../styles/r-panels.css';
 @import '../styles/r-type.css';
+@import '../styles/r-atmosphere.css';
```

```diff
   body {
     @apply bg-background text-foreground;
     font-family: var(--R-font);
-    background-image: url('/img/bg-planet.svg');
-    background-repeat: no-repeat;
-    background-position: center top;
-    background-size: 100% auto;
-    background-attachment: fixed;
-    background-color: #000;
+    /* Wallpaper now lives in r-atmosphere.css (body::before / body::after). */
+    background-color: var(--R-atmo-base);
     line-height: var(--R-lh-body);
     ...
```

### 4. `web/src/styles/r-panels.css`

```diff
   -webkit-backdrop-filter: blur(var(--R-blur));
-  box-shadow: var(--R-shadow-inset);
+  /* inset hairline + soft elevation so the panel lifts off the wallpaper */
+  box-shadow: var(--R-shadow-inset), var(--R-shadow-panel);
 }
```

### 5. `web/src/components/widgets/AchCard/AchCard.module.css`

```diff
   &.locked {
-    background: var(--R-ach-card-locked);
+    /* depth gradient (top-lit → bottom-shaded) instead of a flat fill */
+    background: var(--R-ach-card-locked-grad);
```

## Revert

Remove the `@import '../styles/r-atmosphere.css';` line, restore the original `body` background
block, and the rest are inert additive tokens (harmless if left). Or `git apply -R atmosphere.patch`.

## Tuning knobs (after applying)

- **More/less glow:** the per-layer alphas in `--R-atmosphere` (start with the `0.20` top glow).
- **More/less grain:** `--R-atmo-grain-opacity` (0.04 default; try 0.03–0.06).
- **Panel lift:** `--R-shadow-panel` (raise the blur/spread for more float).
- **Whole-site re-tint:** change `--R-accent` — the wallpaper follows.
